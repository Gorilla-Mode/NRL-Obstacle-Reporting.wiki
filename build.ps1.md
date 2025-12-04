# Build.ps1 - build script using PowerShell
>[!NOTE]
> **Description:** Prompts user to create necessary environment variables, and generates a .env file. The application is then deployed
> 
> **Usage:**  
>```powershell
>.\build.ps1
>```
>
> **Requirements**:
> - Powershell
> - Windows, maybe (Not tested on mac or linux)

## Options / flags
| Flag   | Description                                                                                                     |
|--------|-----------------------------------------------------------------------------------------------------------------|
| default| Creates .env file, and runs docker-compose up                                                                   |
| `-c`   | **clean**. Cleans up previous any compose. Removes any containers, images and volumes defined in docker-compose |
| `-f`   | **force**. Forces creation of .env file, overwriting current file if it already exists                          |
| `-nc`  | **no compose**. Stops docker-compose up from running, script then only generates .env file                      |
| `-r`  | **rebuild**. Rebuilds docker container without generating a new .env file                                        |
| `-d`  | **detach**. Composes container in detached mode                                                                  |                                    
| `-h`   | **helper**. Displays all available flags and their description                                                  |

Most flags can be combined, but some are incompatible such as `-nc` and `-c` (don't make any sense do a clean compose and no compose💀💀)

## Code

[Build.ps1](https://github.com/Gorilla-Mode/NRL-Obstacle-Reporting/blob/main/build.ps1)
