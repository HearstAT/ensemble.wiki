# Requirements
<!-- TOC -->

- [Requirements](#requirements)
    - [Base](#base)
    - [Optional](#optional)
    - [Installation Pre-Requisites](#installation-pre-requisites)
        - [Ruby](#ruby)
        - [Postgres](#postgres)
            - [Windows](#windows)
            - [OSX](#osx)
            - [Linux](#linux)
        - [SQLite](#sqlite)
            - [Windows](#windows-1)
            - [OSX](#osx-1)
            - [Linux](#linux-1)

<!-- /TOC -->

## Base
- [Ruby](#ruby) - Version 2.3+
- Database (Choose One):
  - [Postgres](#postgres) (Recommended for Production; tested with 9.5 and 9.6)
  - [sqlite](#sqlite) (Recommended only for Testing/Development)

## Optional
- [Docker](#docker)
- [Docker Compose](#docker-compose)

## Installation Pre-Requisites
### Ruby
There are several ways to install Ruby for each OS

- Here are the different options:
  - [System](https://www.ruby-lang.org/en/documentation/installation/)
  - [RBENV](https://github.com/rbenv/rbenv#installation)
  - [RVM](https://rvm.io/rvm/install)

### Postgres

If wanting to use a dockerized postgres or using an external postges go ahead and skip to [Ensemble Install](#ensemble-install)

For basic Postgres commands go to <https://www.postgresql.org/docs/9.6/static/tutorial-createdb.html>
#### Windows
- Install Options
  - Manual [Windows Install Instructions](https://wiki.postgresql.org/wiki/Detailed_installation_guides#Windows)
  - [Chocolatey](https://chocolatey.org/)
    - `choco install postgresql`
- Commands Below need to be confirmed
- Manual Commands (Skip to [Ensemble Install](#ensemble-install) if wanting to use auto setup)
  - Check if Running: `pg_ctl status`
    - **NOTE**: the user you create will need to match what is in config/database.yml, default is railstest1/railstest
  - Useful Commands (For most Distros)
    - Start: `pg_ctl start`
    - Stop: `pg_ctl stop`
    - Restart: `pg_ctl restart`
#### OSX
To run development or production you will want to install Postgres in some way.  A simple way to do this on a Mac is Homebrew.

- Install Options
  - Manual [OSX Install Instructions](https://wiki.postgresql.org/wiki/Detailed_installation_guides#MacOS)
  - [Brew](https://brew.sh/)
    - `brew update && brew upgrade && brew install postgresql`
- Manual Commands (Skip to [Ensemble Install](#ensemble-install) if waiting to use auto setup)
  - Create a User `createuser -P -d -e railstest1`
    - **NOTE**: the user you create will need to match what is in config/database.yml, default is railstest1/railstest
  - Useful Commands
    - Check if Running: `ps auxwww | grep postgres`
    - Brew Installed
      - Check Service List: `brew services list`
      - Restart: `brew services restart postgresql`
      - Start: `brew services start postgresql`
      
#### Linux
- Install Options
  - [Linux Install Instructions](https://wiki.postgresql.org/wiki/Detailed_installation_guides#General_Linux)
- Manual Commands (Skip to [Ensemble Install](#ensemble-install) if waiting to use auto setup)
  - Check if Running: `ps ef | grep postgres`
    - **NOTE**: the user you create will need to match what is in config/database.yml, default is railstest1/railstest
  - Useful Commands (For most Distros)
    - Start: `sudo service postgresql start`
    - Stop: `sudo service postgresql stop`
    - Restart: `sudo service postgresql restart`

### SQLite
Recommended only for testing and development

#### Windows
- Manual <https://www.tutorialspoint.com/sqlite/sqlite_installation.htm>
- [Chocolatey](https://chocolatey.org/)
  - `choco install sqlite`
#### OSX
SQLite that comes with OSX Should be sufficient
- Manual <https://www.tutorialspoint.com/sqlite/sqlite_installation.htm>
- [Brew](https://brew.sh/)
  - `brew install sqlite`
#### Linux
- Manual <https://www.tutorialspoint.com/sqlite/sqlite_installation.htm>
