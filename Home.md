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

* **(Optional Step)** To disable authentication for HTTP we need to do two things :- 
  1. Disable authentication in Environment variables by putting value of **HTTP_AUTH_ENABLED=false**
  2. Open the stack.worker_cf.karaf.war downloaded from the build pipeline and then open com.sap.it.rt.adapter.https.http.component jar in it.
Open web.xml present inside WEB-INF folder. Comment the authentication filters from the web.xml. Remove both the tags filter and filter-mapping from web.xml.
  3. Your web.xml should look like this :- 
    ![](https://github.com/Rishab102/DocumentationWorkerNode/blob/main/webXml.PNG)


## Setting up Docker in your Local
* Download docker from docker official website-> https://docs.docker.com/docker-for-windows/install
* Install docker with all the default options in place.
* In case docker for windows is failing to start or hanging even after restart of your system , check if MVISION EDR is not getting installed in your machine automatically.
* Uninstall MVISION EDR from your system and then restart your system. Due to some compatible issues we need to perform this step. 

## Running Docker image
* open cmd
* Navigate to the folder where your docker image is present `cd ****/worker-cell`
* Enter `docker build -t worker-icell .` command in your cmd  to build your docker image.
* Once your docker build is finished successfully , run your docker image using `docker run -p 8085:8080 --name worker-icell --env-file "<path to enviornment Variable file>" worker-icell:latest` command .
* Open another cmd tab and navigate into your docker container you have just started using `docker -it worker-icell bash` command.
* If you want to ssh into your karaf runtime enter `opt/karaf/bin/client` command inside your docker container . This will start your karaf runtime .
* If you want to list out the bundles in Karaf runtime , Enter `list` command inside your karaf runtime. 

## To Invoke iflow end point using Postman.
* Since we have disabled HTTP_AUTH_ENABLED inside environment variables , we dont need any authentication to invoke HTTP endpoint in postman. 
* Download iflow from https://github.com/Rishab102/DocumentationWorkerNode or create a simple HTTP based integration flow and try invoking the endpoint from your postman using the localhost .
* For eg:- `http://localhost:8085/http/icellhttp` Hit this endpoint in your postman and test the response. 










 


