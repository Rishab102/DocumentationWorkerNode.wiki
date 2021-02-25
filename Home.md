# Worker Setup in Local

* To provision an integration suite tenant in our internal Canary landscape click on :-https://wiki.wdf.sap.corp/wiki/display/Avatar/Integration+Suite+for+Content+Development+by+Internal+Stakeholders
This will help you create your own tenant and generate client id and secret key for your tenant.

## Steps to be followed to create local project structure :- 
* Download Dockerfile, logback.xml from the repo.
* Download the latest worker war from CICD Pipeline http://nexus.wdf.sap.corp:8081/nexus/content/repositories/build.milestones/com/sap/it/node/stack.worker_cf.karaf

* Rename the downloaded war to stack.worker_cf.karaf.war.
* Donwload the env variables doc worker-icell-noauth.env
* Create a project Structure as follows:-

![](https://github.com/Rishab102/DocumentationWorkerNode/blob/main/FolderStructure.PNG)


## Setting enviornment variables 
* Go to Environment Variables Tab and find your System-Provided variables here :-
* Select VCAP_APPLICATION value from the System Variables. Minify it with https://jsonformatter.org  and replace the content with the value of VCAP_APPLICATION in worker-icell-noauth.env.
* Select VCAP_SERVICES value from the System Variables. Minify it with https://jsonformatter.org  and replace the content with the value of VCAP_SERVICES in worker-icell-noauth.env.


 


