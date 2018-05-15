#### ( 1 ) What is the name and description of the component ?  (i.e APIc, ODM, Elastic Search, IIB, DB2, React/Node, VendorTool)

The documentation below is for the frontend/ui component of online bind.  It primarily uses Javascript, React and Flux.  It runs on Node Server v6.9.2.  This version should be consistent with Enterprise Payments 3, as their module is running on the same application server.

#### ( 2 ) Where is the source code ?

https://github.com/clublabs/OnlineBind (main)

https://github.com/guyo714/onlinebind-mockservice-v1 (optional for local workstation setup)

#### ( 3 ) How do I get access to the source code ?

KeiTai Chan (aaa-keitaichan)

#### ( 4 ) What are your workstation IDEs/Tools for development ?  (Include installation instructions if applicable, i.e mac/win)

[Visual Source Code](https://code.visualstudio.com/)

[NodeJS](https://nodejs.org/en/)

[Node Version Manager](https://github.com/creationix/nvm)

#### ( 5 ) Do I need a license and if so, how do I get one ?

No

#### ( 6 ) How do I build the source code on my local machine (or vm if applicable) ?

1. git clone git@github.com:clublabs/OnlineBind.git
1. cd OnlineBind
1. nvm use 6.9.2
1. npm install
1. npm start

#### ( 7 ) How do I run the unit test on my local machine ?

npm run test

#### ( 8 ) How do I run the source code on my local machine (or vm if applicable) ?

The front end component has a runtime dependency on APIc.  In order to start the front end application, you must be on a machine on the ace network.  You can use Remote Desktop Connection, and connect to a VM or Self Provisioning Lab machine.

#### ( 9 ) Are there additional tools that I should know of (i.e. linting, local application server setup) ?

npm run lint

#### ( 10 ) Is there Continuous Integration setup for this component ?

Yes.  Jenkins

#### ( 11 ) What is the build artifact for this component and where is it archived ?

Zipped up build package archived to the nexus repository.

#### ( 12 ) What additional steps are executed after the build ?  (i.e. automated tests, scanning tools, etc)

A security scan (Nexus IQ) is run on the nexus server.

#### ( 13 ) What are the deployment/installation instructions for this component on a server ?

[PM2](http://pm2.keymetrics.io/) is used to start the server remotely from jenkins

#### ( 14 ) What are the environments for this component ?

#### ( 15 ) What are the credentials (if applicable) for each environment ?

#### ( 16 ) What are some tools used for testing this component on a server ? (i.e. postman for apis)

#### ( 17 ) What does the runtime workflow look like ?  (Provide architecture/sequence diagrams)

#### ( 18 ) Who are the subject matter experts or points of contact ?

Bill S and Samy

#### ( 19 ) Are there any additional documentation ?  (i.e. javadocs, tutorials, vendor pdfs, etc)



