# Esimerkkitietokannan taulujen luontiskriptit

Käsitmalli on seuraava: 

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