# Home

## Install

1. Install git and docker. Optionally install the PhpStorm IDE.
2. Clone the repository on your computer, **mediante consola**:
```text
git clone https://github.com/Kenny-Tinoco/galy-studio-web-system.back.git gsws
cd gsws
```
3. Create and initialize containers:
```text
make build 
make init
```
4. Create migrations:
```text
make migrations
```

To view the *make* help, run the following command:
```text
make
```


# Welcome to the GalyStudioWebSystem.Back wiki

Computer system developed for the Galy Studio makeup studio.



# Domain

# Architecture

[Design view](../wiki/Design-View.md)

![GSWS.Back architecture](https://raw.githubusercontent.com/Kenny-Tinoco/galy-studio-web-system.back/develop/docs/images/Architecture.png)

### Responsibilities

**ApiController**
* Defines the address of the resource
* Passes the request through the DTO's to the business layer controllers (BusinessController).

**BusinessController**
* Processes the request relying on the DAOs.
* Creates the entities from the DTOs.
* Manages the response of the entities. Delegates to the DTOs the creation from the entity.
* Delegates complex processes to BusinessService

**BusinessService**
* Services consumed by the business controllers.

**Dao**
* Manages the queries to the Database.

**Entity**
* Business logic
* Entities present in the database.

**Dto** 
* Model classes for data transfer between layers, both input and output.

# Release

- [v1. release](./v1.-Release.md)

# Workflow

- Git branching model
- Conventional commit [link](https://www.conventionalcommits.org/es/v1.0.0/)