# initdb.ps1 - container sql injector script
>[!NOTE]
> **Description:** Copies sql file from same dir as script to container and executes the script in the container
> 
> **Usage:**  
>```powershell
>.\initdb.ps1
>```
> **Requirements**:
> - Powershell
> - Database container
>   - **Container must be named `db`**
>   - must be running
> - SQL Script
>    - **Script must be named `db.slq`**
>    - Valid sql script 
> - Valid .env file, check [.env setup](https://github.com/Gorilla-Mode/NRL-Obstacle-Reporting/wiki/env-setup)
> - Windows, maybe (Not tested on mac or linux)

## Options / flags
| Flag    | Description                                                                                      |
|-------- |--------------------------------------------------------------------------------------------------|
| default | Injects sql script from same dir to container, and executes the script inside the container      |
| `-ni`   | **no inject**. Stops script from injecting sql into container                                    |
| `-ne`   | **no execute**. Stops script from executing sql script inside container                          | 
| `-r`    | **rebuild**. Rebuilds database clearing all data, resulting in an empty database.                |
| `-rc`    | **Restart container**. Restarts docker containers                                               | 
| `-l`    | **logger**. Attached logger to command line, useful for confirming integration tests. `-rc` required|                              
| `-h`    | **helper**. Displays all available flags and their description                                   |

## Code
[initdb.ps1](https://github.com/Gorilla-Mode/NRL-Obstacle-Reporting/blob/main/initdb.ps1)

[main sql](https://github.com/Gorilla-Mode/NRL-Obstacle-Reporting/blob/main/db.sql)

