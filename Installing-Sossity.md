Sossity is an open source stream processing system that makes writing business logic for data streams in a scalable environment easy.  
# Pre-Flight Configuration
  Sossity leverages several cloud service providers to provide raw components.  As a user, you will need accounts with the following services.  Services marked with a * are available for free on a permanent if restricted basis:
google cloud
github.com*
circleci.com*
atlas.hashicorp.com*

## Google Cloud configuration
  Google Cloud provides the compute and storage infrastructure for everything that Sossity does.  Sossity uses their PaaS (appengine), Container Manager (kubernetes), Data Stream Processor (Cloud Dataflow) and more.  Configuring the google cloud account should take under 20 minutes. The google cloud account must have Billing Enabled and the following APIs enabled:
* App Engine Admin API
* BigQuery API
* Cloud Debugger API
* Debuglet Controller API
* Google Cloud Dataflow API
* Google Cloud Dataproc API
* Google Cloud Datastore API
* Google Cloud Deployment Manager API
* Google Cloud Deployment Manager V2 API
* Google Cloud Logging API
* Google Cloud Monitoring API
* Google Cloud Pub/Sub
* Google Cloud SQL
* Google Cloud SQL API
* Google Cloud Storage
* Google Cloud Storage JSON API
* Google Cloud User Accounts
* Google Compute Engine
* Google Compute Engine Autoscaler API
* Google Compute Engine Instance Group Manager API
* Google Compute Engine Instance Group Updater API
* Google Compute Engine Instance Groups API
* Google Container Engine API


These apis can be enabled by browsing to the google developer console and going to API ->Overview and searching for each of the above APIs and selecting ‘Enable’ on the following page.  Some of the APIs will come in bulk, simply follow the list in order.
  Sossity needs a google cloud Service Account file.  This can be generated from the google console under API -> Credentials and creating a json formatted credential file.  Save the credential file when prompted.  We suggest using ‘sossity-circleci’ in the name of this account so its purpose is clear.

## Github.com
  Sossity uses CircleCi for continuous integration, testing and deployment.  CircleCi uses github.com for authorization, account management and is the only supported source for source code.  This means that all code that will be running as part of Sossity must be checked into github.com.  This code does not have to be publicly readable.  CircleCi will create a read only ssh key in each project that it builds.  Make sure that the user who enables CircleCi builds has at least read only access.

## CircleCi
  Sossity uses CircleCi.com for all build and deployment processes.  There are two types of artifacts, those you must build yourselves and those you can acquire from 22acacia.  Those that you must build yourselves are your domain or business logic implementations and the controller project. The business or domain projects will either implement angled-dream and be streaming applications or will implement the yellow-submarine interface and be deployed as a docker image that handles exiting the streaming flow. Typically this will be targeting non-sossity controlled locations such as db2, redshift or similar. 
  The controller project is a GitHub/Circle project that only exists to collect the artifacts of prior jobs, hold the project configuration file and to deploy everything via Sossity and terraform.  

## Atlas
  Atlas is the enterprise software offering of Hashicorp who makes Terraform.  Sossity uses Terraform for managing resources.  Terraform uses Atlas for maintaining state about what resources are under management.  Terraform requires an Atlas token for this.  To acquire one, create an account at https://atlas.hashicorp.com/account/new and follow the prompts.  Then go to https://atlas.hashicorp.com/settings, also reachable by clicking on your user name in the upper right hand corner.  Then click on ‘Tokens’ in the pane on the left of the screen.  We suggest using ‘sossity-circleci’ in the name of this account so its purpose is clear.  Save the token generated to someplace secure.  

# Deploy
  As mentioned before there are two types of projects in Sossity:  Sossity general that are provided by 22acacia and business domain logic that is provided by the user.  The default of Sossity is to acquire all artifacts from 22acaia that it can.  To that end this documentation will focus on the domain specific projects first and in detail before moving on to the 22acaia projects.  The controller project will be pre-configured to pull from 22acacia locations.  

##Domain Specific Projects:
![Domain specifiy projects workflow](https://github.com/22Acacia/sossity/blob/master/doc/pipeline-code-check-in.png)
[Chart](https://www.lucidchart.com/documents/view/8e58d736-be1c-494e-9287-ff4ed46b9622)

* pipeline projects: these are java and python projects that implement angled-dream and execute as cloud dataflow processes.  These are streaming business logic applications.  The full list of these projects is evolving as the business moves.  They have one required circle environment variable and three suggested ones.  Required environment variable:
 *  GOOGLE_CREDENTIALS, json file saved from creating the service account
 *  GSTORAGE_DEST_BUCKET, google storage bucket to save artifacts in

  Suggested environment variables:
 *  CIRCLE_TOKEN, generate at:  circleci.com/account/api
 *  GITHUB_ORG, name of the github organization
 *  NEXT_PROJECT, the name of the repository in github that is next in the CI chain

  The circle job for these projects will deploy all created jars to <bucket>/<app>/<jarfile name>.

* pipeline-controller: the controller project that deploys the HX pipeline.  Its goals are to download all required artifacts, prepare the local CircleCi environment for deploy, execute Sossity to create and validate the infrastructure description file and then execute terraform to create or modify the infrastructure to match the desired state.  This project has several required environment variables:
 * ATLAS_TOKEN: used by terraform to save its state remotely in atlas between runs.  
 * ATLAS_USER: used by terraform to save its state remotely in atlas between runs, one of two parts that identify a specific terraform state
 * ATLAS_PROJECT: used by terraform to save its state remotely in atlas between runs, one of two parts that identify a specific terraform state
 * GOOGLE_CREDENTIALS:  json object containing details of a google service account.  This is used by all command line google products.  
 * GOOGLE_APPLICATION_CREDENTIALS: a file location on disk that contains the same value as GOOGLE_CREDENTIALS.  This file is populated by configure_host.sh and should be set to the literal value: $HOME/$CIRCLE_PROJECT_REPONAME/account.json.  If its not, please update configure_host.sh.  This is used by Google’s cloud dataflow SDK.
 * GSTORAGE_22ACACIA_BUCKET: google storage bucket to fetch 22acacia artifacts from.  
 * GSTORAGE_DEST_BUCKET: google storage bucket to save rendered terraform configuration file to

##Example pipeline projects
  22acacia has provided several example projects as aids to development.  These projects are not required for system functionality but it is recommended that they are understood.
* sossity-pipeline-python-sample: An example project for how to write python pipeline processing code.  This is a trivial functional example but critical for demonstrating the mechanics of this type of project.  Please see its README for further details. Required:
 * GOOGLE_CREDENTIALS, which is the json file saved from the creation of the service account
 * GSTORAGE_DEST_BUCKET, google storage bucket to save artifacts in

* sossity-identity-pipeline-java: An example project for how to write java pipeline code.  It is a no-op.  
 * GOOGLE_CREDENTIALS, which is the json file saved from the creation of the service account
 * GSTORAGE_DEST_BUCKET, google storage bucket to save artifacts in

* sossity-pipeline-java-sample: An example project for how to write java pipeline code.  This is a trivial functional example.  Please see its README for further details.  Required:  
 * GOOGLE_CREDENTIALS, which is the json file saved from the creation of the service account
 * GSTORAGE_DEST_BUCKET, google storage bucket to save artifacts in


##22Acacia owned projects (optional):
  These projects are core to the open source efforts of 22acacia.  These applications and SDKs are available in both source and binary form under the Apache license.  We recommend that you use 22acacia provided binary artifacts but suggest that you also have backups of production critical artifacts on a separate site.
   If you plan to use 22acaia provided resources for these projects the provided pipeline-controller project is configured to use these and it is not required that the user go through these steps
* Sossity:  the namesake of the project is the pipeline orchestrator.  It converts a DAG of sources, sinks and pipelines into a terraform configuration that describes the entire data processing flow including built in health checks, error processing and all of the business logic.  The current version of this artifact can be downloaded at https://storage.googleapis.com/build-artifacts-public-eu/sossity/sossity-0.1.0-SNAPSHOT-standalone.jar. If you chose to build this yourself, the repository is at github.com/22Acacia/sossity and has a circle.yml file to direct circleci.  It has one required and three suggested environment variables be set in circleci.  Required:
 * GOOGLE_CREDENTIALS, which is the json file saved from the creation of the service account
 * GSTORAGE_DEST_BUCKET, google storage bucket to save artifacts in
  Suggested:
 * CIRCLE_TOKEN, which you can generate for your account at:  circleci.com/account/api
 * GITHUB_ORG, name of your github organization, probably holidayextras
 * NEXT_PROJECT, the name of the repository in github that is next in the CI chain

* AngledDream: a Google Cloud Dataflow SDK made to interoperate with Sossity.  This project provides a simple interface to write stream processing functions in Java.  The current version of this artifact can be added to your project using maven with the following pom file entries:
>     <repositories>
>       <repository>
>         <id>jitpack.io</id>
>         <url>https://jitpack.io</url>
>       </repository>
>     </repositories>
>     <dependencies>   
>       <dependency>
>         <groupId>com.github.22Acacia</groupId>
>         <artifactId>angled-dream</artifactId>
>         <version>-SNAPSHOT</version>
>       </dependency>
>     </dependencies>
  
  If you chose to build this yourself, the repository is at github.com/22Acacia/angled-dream and has a circle.yml file to direct circleci.  It has one required and three suggested environment variables be set in circleci.  Required:
 * GOOGLE_CREDENTIALS, which is the json file saved from the creation of the service account
 * GSTORAGE_DEST_BUCKET, google storage bucket to save artifacts in
 Suggested:
 * CIRCLE_TOKEN, which you can generate for your account at:  circleci.com/account/api
 * GITHUB_ORG, name of your github organization, probably holidayextras
 * NEXT_PROJECT, the name of the repository in github that is next in the CI chain


* terraform components:  terraform is an open source infrastructure as a service management application.  Sossity uses this to manage all cloud resources.  We require at least version 0.6.9.  There are three custom plugins that are needed:  
terraform-provider-googlecli:  you can use the 22acacia provided artifact at gs://build-artifacts-public-eu/terraform-provider-googlecli.  This is an unversioned resource and will change as the underlying google cli changes.  This CLI tends to not have backwards compatibility so there will only be one version.  If you want to build this yourself, the code is available at: github.com/22Acacia/terraform-provider-googlecli and it contains a circle.yml to direct circleci to operate correctly.  This project requires two env variables:
 * GOOGLE_CREDENTIALS, which is the json file saved from creation the service account
 * GSTORAGE_DEST_BUCKET, google storage bucket to save artifacts in

* terraform-provider-googlebigquery:  you can use the 22acacia provided artifact at gs://build-artifacts-public-eu/terraform-provider-googlebigquery.  This is an unversioned resource because we intend to roll this into upstream terraform as time permits.  If you want to build this yourself, the code is available at: github.com/22Acacia/terraform-provider-googlebigquery and it contains a circle.yml to direct circleci to operate correctly.  This project requires two env variables:
 * GOOGLE_CREDENTIALS, which is the json file saved from creation the service account
 * GSTORAGE_DEST_BUCKET, google storage bucket to save artifacts in

* terraform-provider-googleappengine:  you can use the 22acacia provided artifact at gs://build-artifacts-public-eu/terraform-provider-googleappengine.  This is an unversioned resource because we intend to roll this into upstream terraform as time permits.  If you want to build this yourself, the code is available at: github.com/22Acacia/terraform-provider-googleappengine and it contains a circle.yml to direct circleci to operate correctly.  This project requires two env variables:
 * GOOGLE_CREDENTIALS, which is the json file saved from creation the service account
 * GSTORAGE_DEST_BUCKET, google storage bucket to save artifacts in


* cowbox:  this is a java project built to run in appengine, google’s PaaS, and is a generic API that accepts a POST with a json body and writes it into a pubsub topic.  This is the first step for getting data into Sossity.  The current version of this artifact can be found in appengine ready format at: 

  gs://build-artifacts-public-eu/source-1.0-ALPHA/

  If you chose to build this yourself, the repository is at github.com/22Acacia/cowbox and has a circle.yml file to direct circleci to operate correclty.  It requires that two environment variables be set in circleci:
 * GOOGLE_CREDENTIALS, which is the json file saved from creation the service account
 * GSTORAGE_DEST_BUCKET, google storage bucket to save artifacts in

* dreamboat:  this is a docker image that contains a heartbeat application for any listed input API, usually a headspring image.  This heart beat should be used to verify overall health of the system and can be used for performance analysis.  This image is provided by 22acacia and can be pulled from the google cloud image repository (GCR) at gcr.io/hx-test/dreamboat or you can find the source for this at github.com/22Acacia/dreamboat-multi.  This project contains a circle.yml for building in circleci and it requires two environment variables:
 * GOOGLE_CREDENTIALS, which is the json file saved from creation the service account
 * GOOGLE_PROJECT, which is a namespace to use in gcr, google cloud’s container registry

* yellow-submarine:  this is a docker image that allows for dropping in an arbitrary function that will accept messages from the PubSub and then the input function, or “lambda function”, is responsible for forming the output message in the desired format for the downstream sink.  The writing of the message to its final storage location is handled by this image.  This image is provided by 22acacia and can be pulled from the google cloud image repository (GCR) at gcr.io/hx-test/yellow-submarine or you can find the source for this at https://github.com/22Acacia/yellow-submarine.  This project contains a circle.yml for building in circleci and it requires two environment variables:
 * GOOGLE_CREDENTIALS, which is the json file saved from creation the service account
 * GOOGLE_PROJECT, which is a namespace to use in gcr, google cloud’s container registry
 
  
#Maintenance
  Beyond standard version flipping and pipeline additions, both of which will happen in the pipeline-controller project, this is designed as a CI/CD system.  This is effected by calling CircleCi’s REST API at the end of a deploy step to trigger the next step.  This call requires CIRCLE_TOKEN, GITHUB_ORG and NEXT_PROJECT.  This is tied to the master branch but it is straightforward to add other environments (dev, stage, etc) on named branches that target different infras.  

##Domain Specific Projects  
pipeline-projects: these will need to maintain lists of which downstream projects to trigger after each successful build, the correct version of angled dream and any key rotation through their environment variables

* pipeline-controller: maintain the correct version and location of all artifacts that need to be deployed and any key rotation through their environment variables.  The exact details for upkeep of the configuration file to feed sossity are contained in the sossity section of this wiki.

##Example Pipeline Projects
none.    These projects are for learning.

##22Acacia Owned Projects
  If the user plans to maintain their own copy of the source of these projects and use that version for production, the user takes on a the burden of keeping their copy up to date with 22acacia’s copy.  22acacia does not have the means to maintain any copy of their source.  github makes this a straightforward process.
  If the user plans to use 22acacia owned artifacts then the user need only keep up on changes to each component and chose when to upgrade.  Some artifacts are unversioned, this is mentioned in their description.  This is either due to our expectation that they will be absorbed by another open source project or because the underlying API changes quickly and globally that a forced update is the best and only functional answer.  For these projects no user work is required.  