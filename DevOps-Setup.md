**CICD Pipeline Guide**

*Assumptions: The DevOps engineer within the batch has access Jenkins as well as at least partial access to the EC2 Jenkins instance (primarily for the front-end pipeline)

Table of Contents:



1. Architecture Diagram
2. Back-end Setup
3. Front-end Setup
4. Possible Enhancements/Future Implementations

Architecture Diagram:

This diagram is to illustrate how the CICD pipeline is currently architectured. At the end of this document there are some recommendations for possible improvements that our batch was unable to complete in time.



<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image1.png "image_tooltip")


In its current state, both the front-end and back-end are deployed leveraging Jenkins and each are within separate docker containers. It is quite possible to use Docker compose to orchestrate both of these; however, to get a functioning CICD pipeline, it isn’t completely necessary.

Since it is highly likely that your batch will have a fresh repository, first ensure that the GitHub repositories associated with the back-end have webhooks setup. When setting up webhooks, remember to append “/github-webhook/” to the end of the Jenkins URL. You can use the settings in the image below for a basic, working example:


    

<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image2.png "image_tooltip")


* Note: Our batch didn’t have admin access to either repository and so we had to have our trainer set this up.

If your batch doesn’t have access to the current Jenkins instance then you’ll need to follow the steps below to get the CICD setup. Additionally, use the steps below in the event that you’ll need to troubleshoot the CICD pipeline.

Back-end Setup:

Note: Since the application is a Spring Boot application, you do **_not _**need the “Deploy to Container” plugin. Additionally, our batch did not have to download any additional plugins as the Center of Excellence set up Jenkins into their EC2 instance. 

Steps to Create CICD pipeline for the back-end API:



1. Create a new Item. You can give the item any name you’d like as the webhooks will not point to specific jobs. Additionally, please make sure to use “Maven project”.
2. Make sure that the “GitHub Project” is selected:

    

<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image3.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image3.png "image_tooltip")


3. Under “Source Management” make sure to have the proper repository URL as well as the branch you’d like to build in the CICD pipeline:

    

<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image4.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image4.png "image_tooltip")


4. Finally, we only need to set the “Build Trigger” before we configure any pre-build steps:

    

<p id="gdcalert5" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image5.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert6">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image5.png "image_tooltip")


5. For the back-end API, we need to have two pre-build steps and both steps are related to necessary credentials. Optionally, you can set these credentials into a jenkins global file and pass it into the build. We opted not to do that for the sake of just getting the CICD pipeline in place and running in a timely manner.

    

<p id="gdcalert6" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image6.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert7">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image6.png "image_tooltip")



    * If credentials change for your batch, this is the place to ensure that the latest build is using that.

6. For the actual build step, we only really need to point Jenkins towards the Pom.xml which will be at the root of the repository. Finally, the only goals and options our batch used was “clean” and “package”:

    

<p id="gdcalert7" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image7.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert8">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image7.png "image_tooltip")


7. In the Post-build steps is where all of our Docker commands will go. We placed a Dockerfile at the root of the project and that is what is being used to create the docker image and subsequent docker container. Additionally, since we are leveraging docker containers for the builds, we don’t need to worry about running the JAR file within Jenkins as we do that within the container:

    

<p id="gdcalert8" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image8.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert9">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image8.png "image_tooltip")


8. The final step is completely optional. During our batch, we heavily utilized Discord for communication and so we used the Discord plugin inside of Jenkins. In order to setup the Discord plug for your batch, first create and obtain a webhook from the Discord server. You’ll have to have elevated permissions in your Discord server for that. Then simply add a new Post-build action with the following:

    

<p id="gdcalert9" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image9.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert10">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image9.png "image_tooltip")



Front-end Setup:

The front-end CI/CD pipeline was built using [this](https://amlanscloud.com/jenkinsdeploys3/) documentation which demonstrates how to use Nginx with a docker container to deploy an Angular application. See the steps below for exact configuration as well as the scripts required.

Steps to Create CICD pipeline for the front-end Angular application:



1. All steps for creating the Front-end pipeline are the same as above but differ when we get to the “Build Environment” section:

    

<p id="gdcalert10" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image10.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert11">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image10.png "image_tooltip")


2. For the front-end pipeline, there are no necessary pre-build or post-build scripts. Much like in the back-end repository, there is a Dockerfile at the root of the Angular application as well. In addition, there is an nginx.config file that is necessary for the deployment and reverse proxy (more on that later). Simply use the following scripts in the “Build” section:

    

<p id="gdcalert11" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image11.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert12">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image11.png "image_tooltip")


3. Much like with the back-end pipeline, if you wish to use the Discord Plugin, you can do so for the front-end as well under “Post-build Actions”.

Possible Enhancements:



*   Use Docker Compose to orchestrate building both. This has some pros and cons to it so be warned! The front-end tends to build much slower and will slow down the build result of the back-end API.
*   Originally, we didn’t use docker at all for either build but ran into CORS issues. The current architecture alleviates any CORS issues by eliminating it completely as Nginx uses a reverse proxy and tricks the server into thinking the origin is the same (which, technically it does but browsers disagree). There are a few other benefits of the current architecture including having docker images dynamically being created (a simple additional script can send/update the images to a docker hub repository).