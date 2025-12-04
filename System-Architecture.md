## System Architecture

### Tools we used to construct the application:
- .NET 9.0
- Docker Compose
- Xunit tests
- Nsubstitute
- Tailwindcss
- MariaDB
- Dapper
- SQLite
- ASP.NET
- MVC : Model View Controller framework

### .NET 9.0
.NET is the free open-source application platform created by Microsoft we used to develop our application.

**Source**: https://dotnet.microsoft.com/en-us/learn/dotnet/what-is-dotnet

### Docker Compose
Docker Compose is a tool for defining and running multi-container applications. It is the key to unlocking a streamlined and efficient development and deployment experience.

Compose simplifies the control of your entire application stack, making it easy to manage services, networks, and volumes in a single YAML configuration file. Then, with a single command, you create and start all the services from your configuration file.

**Source**: https://docs.docker.com/compose/

### Xunit tests
Xunit tests are used as an in code tool to facilitate error handling and function control

**Source**: https://xunit.net/?tabs=cs

### MariaDB
MariaDB is the database we choose to use for this application

**Source**: https://mariadb.org/

### Dapper
The ORM used for this application is dapper, due to its speed and simplicity.

**Source**: https://github.com/DapperLib/Dapper

### SQLite
Due to dapper being difficult to test properly we decided to use SQLite to run tests on, due it's portability and ease of use.
This way we're able to test the queries against a real database.

**Source**: https://sqlite.org/index.html

### ASP.NET MVC : Model View Controller framework
MVC is the design framework we chose to structure our application after
![img.png](img.png) 

**Source**: https://www.geeksforgeeks.org/software-engineering/mvc-framework-introduction/

<!-- Hvis vi trenger kilde til bildet finnes det i PowerPoint uke 39, forelesning 4 page 7  -->