# Mockdata.ps1 - generate SQL mockdata
>[!NOTE]
> **Description:** Create a defined amount of rows of SQL to fill user and obstacle tables with data. Script generates just numbers which won't work     > properly when using the application. The script is designed for testing the database not the application.
> 
> **Usage:**  
>```powershell
>.\mockdata.ps1
>```
>
> **Requirements**:
> - Powershell
> - Running database
>    - `db.sql` must be inserted, script expects aspnetusers and obstacle tables to exist
> - Windows, maybe (Not tested on mac or linux)

## Options / flags
| Flag   | Description                                                                                                      |
|--------|------------------------------------------------------------------------------------------------------------------|
| default| Generates sql script to with mockdata. SQL is written to same folder as script                                   |
| `-i`   | **inject**. Inject and execute script on docker container. Database must be running and `db.sq` must be executed |
| `-c`   | **clean**. Removes generated script from local machine. `-i` must also be run for this flag to work              |
| `-r`   | **rebuild**. Drops existing database, rebuilds the database, and injects and executes `db.sql`                   |                                  
| `-h`   | **helper**. Displays all available flags and their description                                                   |

## Code

[mockdata.ps1](https://github.com/Gorilla-Mode/NRL-Obstacle-Reporting/blob/main/mockdata.ps1)

