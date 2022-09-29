# SQL server
Verkkoon on asennettu tietokantapalvelin **DBServer1** , joka käyttää Microsoft SQL Server Standard 2019 tietokantamoottoria.

```
Asennus: C:\Program Files\Microsoft SQL Server\
Instanssi : MSQLSERVER
Järjestelmätietokannat: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
Tavalliset tietokannat: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
Käyttäjä tietokannat: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
Backup: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Backup
Analysis services
Datahakemisto: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Data
Lokihakemisto: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Log
Väliaikaishakemisto: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Temp
Backup: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Backup

Konfiguraatio: C:\Program Files\Microsoft SQL Server\150\Setup Bootstrap\Log\20220922_112533\ConfigurationFile.ini
```
Täydellinen konfiguraatio löytyy [[Tästä](https://github.com/Raision-seudun-koulutuskuntayhtyma/Kyberturva2/blob/main/SQLServerConfiguration.txt)]https://github.com/Raision-seudun-koulutuskuntayhtyma/Kyberturva2/blob/main/SQLServerConfiguration.txt

## SQL Server -palvelutilit
Tietokantapalvelimen keskitettyä hallintaa varten luotiin seuraavat tunnukset:

| Name | Type | Description |
|---|---|---|
DBagent | User | Hallinta-agentti
DBAnalysis | User | SQL Server Analysis service
DBIntegration | User | SQL Intergration services (SIS)
DBServer | User | SQL Database engine

Kaikkien palvelutunnusten salasana on : `Q2werty`.

## Palomuuri
Tietokantapalvelimen paikalliseen palomuuriin on tehty sääntö `SQL Server`, joka sallii sisääntulevan liikenteen `TCP`-porttiin `1433`.
| Name | Group | Profile | Enabled | Action | Override | Program | Local Address | Remote Address | Protocol | Local Port | Remote Port | Authorized Users | Authorized Computers | Authorized Local Principals | Local User Owner | Application Package |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SQL Server | | Domain | Yes |    Allow | No | Any | Any | Any | TCP | 1433 | Any | Any | Any | Any | Any | Any |    

## SQL Server Protokollat
Palvelimella on käytössä seuraavat protokollat:

| Protocol name | Status |
|---|---|
Shared memory | Enabled
Name Pipes | Enabled
TCP/IP | Enabled

Management Studio ja muut asiakasohjelmistot käyttävät seuraavia protokollia:

| Name | Order | Enabled |
|---|---|---|
Shared Memory | 1 | Enabled
TCP/IP | 2 | Enabled
Name Pipes | 3 | Enabled