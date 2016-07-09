# Deployement

The SISO application can be deployed using multiple methods. It is possible to deploy it very easily using the Heroku or Docker services and application. It is also possible to deploy the application using the source code located on Github. 

## Installation

It is possible to build the SISO application using the source code, see the following steps in order to do so. 

### Requirements

The following software is required in order to run SISO successfully on a local system.

- git
- nodejs
- sqlite3
- Ruby >= 2.1.4

The software is publicly available and could probably be installed by using repositories of your specific distro. However, it might be that your distro does not provide the necessary ruby version, it might be interesting to look into [[RVM |https://rvm.io/]]. 

### Installation steps

The following steps expect that the required software, mentioned above, is already installed on the system.

1. Copy the source code to the local system. 
  - `git clone https://github.com/rkokkelk/siso`
2. Run the build script, which will install the necessary software.
 - `bin/build`
3. Configure the SISO application by changing `config/config.yml`, see the [[configuration page|Configuration]] for more information.
4. Run the run script which starts the SISO application on port 3000.
 - `bin/run` 

## Deployement Services

### Docker

There exists a docker build for the SISO application which makes using the application very easy. Use the following steps to build and run the docker instance.

1. Pull the docker build
  - `docker pull rkokkelk/siso`
2. Run the docker instance
  - `docker run -e RAILS_ENV=production -p 3000:3000 -it --name siso rkokkelk/siso`

The SISO application is located in the docker instance at:
`/usr/src/siso`

### Heroku

It is also possible to deploy the SISO application to Heroku. This can easily be done by click the following Heroku deploy button.

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?env[RAILS_ENV]=heroku)