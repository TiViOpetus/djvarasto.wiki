# Esimerkkitietokannan taulujen luontiskriptit

Käsitemalli on seuraava: 

![image](https://github.com/user-attachments/assets/9b20b622-7be6-4fca-999c-863173b74d07)

## Nimike

```sql
-- Table: public.nimike

-- DROP TABLE IF EXISTS public.nimike;

CREATE TABLE IF NOT EXISTS public.nimike
(
    tuotekoodi character varying(50) NOT NULL,
    nimi character varying(50) C NOT NULL,
    kuvaus character varying(255) ,
    CONSTRAINT nimike_pk PRIMARY KEY (tuotekoodi)
);
```

## Varasto

```sql
-- Table: public.varasto

-- DROP TABLE IF EXISTS public.varasto;

CREATE TABLE IF NOT EXISTS public.varasto
(
    nimi character varying(50) NOT NULL,
    lisatieto character varying(255) ,
    CONSTRAINT varasto_pk PRIMARY KEY (nimi)
);
```
## Varastotapahtuma

```sql
-- Table: public.varastotapahtuma

-- DROP TABLE IF EXISTS public.varastotapahtuma;

CREATE TABLE IF NOT EXISTS public.varastotapahtuma
(
    tapahtuma_id integer NOT NULL DEFAULT nextval('varastotapahtuma_tapahtuma_id_seq'::regclass),
    aikaleima timestamp without time zone NOT NULL DEFAULT CURRENT_TIMESTAMP,
    tuotekoodi character varying(50) NOT NULL,
    maara real NOT NULL,
    mista character varying(50) NOT NULL,
    mihin character varying(50) NOT NULL,
    CONSTRAINT varastotapahtuma_pk PRIMARY KEY (tapahtuma_id),
    CONSTRAINT nimike_varastotapahtuma_fk FOREIGN KEY (tuotekoodi)
        REFERENCES public.nimike (tuotekoodi) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT varasto_varastotapahtuma_fk FOREIGN KEY (mista)
        REFERENCES public.varasto (nimi) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT varasto_varastotapahtuma_fk1 FOREIGN KEY (mihin)
        REFERENCES public.varasto (nimi) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
);
```

Esimerkin varastotapahtumat:

![image](https://github.com/user-attachments/assets/ffc0ce97-48a8-40db-bc9e-89d125e1d5aa)

Tavaravarastossa pitäisi esimerkin tapauksessa olla tuotetta T1 50 yksikköä ja tuotetta T2 200 yksikköä.

Varastossa olevien tuotteiden määrät saa selvitettyä kyselyillä, joista voi tehdä näkymät.

## Kysely Tavaravarastoon saapuneista tuotteista
```sql
SELECT tuotekoodi, sum(maara) AS saapunut
FROM public.varastotapahtuma
WHERE mihin = 'Tavaravarasto'
GROUP BY tuotekoodi;
```
![image](https://github.com/user-attachments/assets/f697e65e-dea3-49f1-90b1-d87325a16d29)


## Kysely Tavaravarastosta lähteneistä tuotteista
```sql
SELECT tuotekoodi, sum(maara) AS otettu
FROM public.varastotapahtuma
WHERE mista = 'Tavaravarasto'
GROUP BY tuotekoodi;
```

![image](https://github.com/user-attachments/assets/0fc4bce3-b2c5-472f-956c-f33b0351017f)

## Varastosaldokysely

Kun edelliset kyselyt tallennetaan näkymäksi `saapunut_tavara` ja `lahtenyt_tavara`, voidaan tehdä kysely, jolla selvitetään varastosaldot:

```sql
-- Valitaan ne rivit näkymistä, joissa tuotetta on sekä saapunut että otettu
SELECT saapunut_tavara.tuotekoodi, saapunut - otettu AS saldo
FROM public.saapunut_tavara INNER JOIN public.lahtenyt_tavara 
	ON public.saapunut_tavara.tuotekoodi = public.lahtenyt_tavara.tuotekoodi

-- Yhdistetään niihin riveihin, joiden tuotteita on vain saapunut
UNION
SELECT saapunut_tavara.tuotekoodi, saapunut AS saldo
FROM public.saapunut_tavara LEFT OUTER JOIN public.lahtenyt_tavara 
	ON public.saapunut_tavara.tuotekoodi = public.lahtenyt_tavara.tuotekoodi
WHERE otettu IS NULL
```
![image](https://github.com/user-attachments/assets/329acda2-550a-4e98-ba3e-3a30c60d8b16)

Varastosaldot pitää laskea joukko-opillisella unionilla, koska ne tuotteet, joita ei ole otettu varastosta, otettu-sarakkeen arvo on NULL, jolla ei voi laskea. Jos yrittää laskea, saadaan 200 - NULL = NULL.