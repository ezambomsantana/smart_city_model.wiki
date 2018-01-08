## InterSCSimulator Scenarios

To create a simulation scenario, it is necessary to create the following input files:




To install Sim-Diasca on Linux follow these steps:

1) Install Erlang VM running the script install-erlang.sh that is in the /common/conf folder of the Sim-Diasca files.

2) Compile Sim-Diasca running the command make all in the root of Sim-Diasca folder.

3) Copy the files in the src folder of this repository in the folder /mock-simulators/smart-city.

4) Compile the SCSimulator sources running the command make all.

5) To run an example simulation run the command make smart_city_run

## Using Docker

Maybe it is easier to use a docker container using the simulator. We always maintain the last version of the simulator already working on DockerHub, to get this image use the command:

docker pull ezambomsantana/interscsimulator-latest

Dockerfile - https://github.com/ezambomsantana/smart_city_model/blob/master/Dockerfile

