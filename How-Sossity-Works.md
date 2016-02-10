# Sossity Overview

Sossity is the link between application code, stream processing, and cloud resources. Given a set of data sources, sinks, and pipelines in a config file, Sossity determines the dependencies and cloud resources necessary to execute the pipelines. It then creates a Terraform resource file that describes the individual cloud services to create. 

Sossity is written in Clojure, because the language has succinct ways to transform and apply data structures -- especially graphs. 

Sossity follows several steps: 

(diagram here)

1. Check config file for errors
1. Build dependency graph
1. Verify dependency graph
1. Output Terraform file

See [Sossity Readme](https://github.com/22Acacia/sossity/blob/master/README.md) for command-line args.

## Check Config File

Sossity uses [Plumatic Schema](https://github.com/plumatic/schema) to define data structures for the config files (`config.clj` and `test_config.clj`). It applies the schema to the file, and notifies the user of any missing/misspelled/different fields. 


## Build Dependency Graph

(dependency graph example here)

There are 4 main resources in Sossity:

1. Sources
1. Pipelines
1. Sinks
1. Edges

Sources are data ingestion points -- currently, only REST endpoints managed by App Engine. Pipelines are Cloud Dataflow jobs. Sinks are Kubernetes images which consume PubSub messages and write to an external source (files, external APIs, or BigQuery). Edges are PubSub queues. 

(workflow on how each resource is built and dependencies here).

The steps that Sossity takes to create an entire Flow:

1. Create graph nodes from `sources`, `sinks`, and `pipelines`. A node is an operation on data.
1. Create graph edges from `targets` in `edges` in config file. An edge is a communication channel for data between nodes. 
1. Annotate nodes with metadata from config file, such as `name`, `bucket`, `transform-jar`. 
1. Calculate dependencies of each node based on its ancestor edges (incoming data) and descendant edges (outgoing data)
1. Name resources based on dependencies, for example, an edge might be named `pipeline1-to-pipeline2`. 
1. Using metadata and connectivity, create Terraform resources in `terraform.tf.json` file. 


