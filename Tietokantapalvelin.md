# SQL server
Verkkoon on asennettu tietokantapalvelin **DBServer1**, joka käyttää Microsoft SQL Server Standard 2019 tietokantamoottoria.

---

asennus hakemisto/root:
C:\Program Files\Microsoft SQL Server\

Instance ID:
MSSQLSERVER


database
 C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
userdatabase
 C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
userdatabase log 
 C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
backup directory
 C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Backup


Analysis service
Data directory
C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Data
Log file directory
C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Log
Temo directory
C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Temp
Backup directory 
C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Backup

Asennuksen initialisointitiedosto
C:\Program Files\Microsoft SQL Server\150\Setup Bootstrap\Log\20220922_112536\ConfigurationFile.ini

---

[SQL server config filu txt muodossa](https://github.com/RikuLehtonen97/kyberturvallisuus/blob/main/docs/SQLServerConfiguration.txt)

---

##SQL Server palvelutilit
Tietokoantapalvelimien keskitettyä hallintaa varten luotiin seuraavat tunnukset:

| Name | Type | Description |
|---|---|---|
DBAgent | User | hallinta -agentti |
DBAnalysisServices | User | SQL server analysis |	
DBIntegrationServices | User | SQL integration services (SIS) |	
DBServer | User | SQL Server Database engine |		

Kaikkien palvelutunnusten salasana on `Q2werty`.

## Palomuuri
Tietokantapalvelimen paikalliseen palomuuriino n tehty säätö `SQL Server`, joka sallii sisääntulevan liikenteen `TCP`-porttiin `1433`.

---

[SQL palomuuri asetus](https://github.com/RikuLehtonen97/kyberturvallisuus/blob/main/docs/SQL%20palomuuri%20asetus.txt)


| Name | Group | Profile | Enabled | Action | Override | Program | Local Address | Remote Address | Protocol | Local Port | Remote Port | Authorized Users | Authorized Computers | Authorized Local | Principals | Local User | Owner | Application Package |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| SQL Server || Domain | Yes | Allow | No | Any | Any | Any | TCP | 1433 | Any | Any | Any | Any | Any | Any |

---

