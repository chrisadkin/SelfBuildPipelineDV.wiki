This repository demonstrates the following:

* How to implement a multi-branch pipeline using Jenkins
* How to detect the branch being built and spin up a "Side car" container **with a docker volume** for that branch and ensure that the host port the container maps to is not already in use

The build pipeline in the Jenkins file carries out the following:

1. Checks a SSDT project out of GitHub
2. Creates a DACPAC using msbuild from the SSDT project
3. Spins up a docker container using Microsofts Linux image (microsoft/mssql-server-linux:2017-GA) using the name of branch as part of the contain name in order to ensure that it is unique, it also uses the branch name in order to map port 1433 to a unique port on the host.
4. Deploys the DACPAC to the container
5. Removes the container
