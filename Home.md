## Sossity Overview

Sossity is a system for composing and collaborating on data pipelines. 

There are several major components: 

1. angled-dream, a simplified Cloud Dataflow SDK for building Pipelines
1. Sossity, for pipeline linking and dependency management
1. Sources (App Engine REST Endpoints)
1. Sinks (an SDK for data outputs), including File and Bigquery outputs, usually running in docker containers
1. Containers (microservices), including `responsys-resource`

There are also several cloud platforms:

1. Google Cloud, including Cloud Dataflow (Stream processing), Kubernetes (Docker management), Pubsub (queues), and App Engine (REST Endpoints). 
1. Github, where business code is stored.
1. CircleCI, where all Github code is built and then deployed using Sossity and Terraform.
1. Terraform, for cloud resource management. 


## Lifecycle

[Chart Link](https://www.lucidchart.com/invitations/accept/3b6fc594-db03-436f-bed5-1fe85e1ef320)

![Overview Workflow](https://github.com/22Acacia/sossity/blob/master/doc/sossity-overview.png)