# Asetukset
Palvelimella on seuraavat asetukset

```Installation Directory: D:\postgresql
Server Installation Directory: D:\postgresql
Data Directory: D:\postgresql\data
Database Port: 5432
Database Superuser: postgres
Operating System Account: NT AUTHORITY\NetworkService
Database Service: postgresql-x64-17
Command Line Tools Installation Directory: D:\postgresql
pgAdmin4 Installation Directory: D:\postgresql\pgAdmin 4
Stack Builder Installation Directory: D:\postgresql
Installation Log: C:\Users\jonna\AppData\Local\Temp\install-postgresql.log```


pgAdmin4 scripti


```-- Database: testaus

-- DROP DATABASE IF EXISTS testaus;

CREATE DATABASE testaus
    WITH
    OWNER = postgres
	TEMPLATE = template0
    ENCODING = 'WIN1252'
    LC_COLLATE = 'Finnish_Finland.1252'
    LC_CTYPE = 'Finnish_Finland.1252'
    LOCALE_PROVIDER = 'libc'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;

COMMENT ON DATABASE testaus
    IS 'Python-testauksen tietokanta';```
