The SISO application can be deployed using multiple methods. It is possible to deploy it very easily using the Heroku or Docker services and application. It is also possible to deploy the application using the source code located on Github. 

- [[Docker|Deployment:docker]]
- [[Heroku|Deployment:heroku]]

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
 - `bin/setup`
3. Configure the SISO application by changing `config/config.yml`, see the [[configuration page|Configuration]] for more information.
4. Run the run script which starts the SISO application on port 3000.
 - `bin/run` 

To use the SISO application as a systemd service on the system, look at the following [[page|Deployment:systemd]].