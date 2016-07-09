# Docker

There exists a docker build for the SISO application which makes using the application very easy. The docker build can be found at the [[docker hub|https://hub.docker.com/r/rkokkelk/siso/]]. Use the following steps to build and run the docker instance.

1. Pull the docker build
  - `docker pull rkokkelk/siso`
2. Run the docker instance
  - `docker run -e RAILS_ENV=production -p 3000:3000 -it --name siso rkokkelk/siso`

The SISO application is located in the docker instance at:
`/usr/src/siso`