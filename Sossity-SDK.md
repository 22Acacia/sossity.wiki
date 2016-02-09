## Purpose

Angled-Dream is the Sossity SDK. It serves several primary purposes:

  * Serve as an abstraction on top of Cloud Dataflow stream processing
  * Manage PubSub inputs, outputs, and error handling. 
  * Provide a way to load Pipelines (a Cloud Dataflow task connected to PubSubs) at run-time. 
  * Provide a universal interface for Pipelines, so they can be run outside CDF (e.g., for the Simulator)

(workflow diagram)

Note: all this information applies for both Java and Python -- because the Python example is still run inside the JVM using Jython. 

### Main.java

AD does this by heavy command line configuration in `Main.java` (see README). All arguments necessary for inputs and outputs of data, as well as machine configuration and more, are handled by the CLI. These arguments are implemented as interfaces, automatically parsed by Google's internal dependency injection handler. An example is `PipelineComposerOptions.java`. 

After parsing options, `Main.java` then constructs a `Pipeline`, configures its input, applies the data transformations, and configures the one-or-more outputs. You can think of a Pipeline as performing `f(x) -> y`.

A Pipeline describes a workflow -- it does not execute the workflow. This makes local JVM-attached debugging difficult for complex workflows and pipelines, because you need to then execute the pipeline locally. This is partially why Angled-Dream encourages a simpler way of constructing pipelines, and why we built the Sossity simulator. For more information on low-level testing of pipelines, see https://cloud.google.com/dataflow/pipelines/testing-your-pipeline.


The important line of code is `PCollectionTuple t = pipeline.apply(PubsubIO.Read.topic(options.getPubsubTopic())).apply(new MultiTransform());` A PCollectionTuple is a set of data, separated by `Tags`. 

Cloud Dataflow uses `Tags` as a way to categorize output. See https://cloud.google.com/dataflow/model/multiple-pcollections. Most output is consumed using the `mainOutput` tag, and then written to the all the `outputTopics`. Errors are consumed with the `errorOutput` tag, and written to the error queue. See *Errors* section for more information. 

If the output is a BigQuery table instead of another PubSub, Angled-Dream processes the options (like the table schema) to make a Cloud Dataflow task writing to BigQuery. Even though a BigQuery output is a `sink` in Sossity, internally it is a Cloud Dataflow task. 

Finally, the pipeline is pushed off to Google for processing with `pipeline.run`. 


### SDK

Angled-Dream simplifies Cloud Dataflow development by using only two primary classes for pipeline transforms: `AbstractTransform` and `AbstractTransformComposer`. 

(diagram here)

`AbstractTransform` extends the CDF class `DoFn<String,String>`, which describes a single transformation on a String, which then outputs a String.  Inside `processElement`, the `transform` is applied and 

### Implementing a Transformation

It is simple to implement a transformation and build a pipeline: 

1. Include Angled-Dream in your maven `pom.xml`.
1. Create a class which extends `AbstractTransform`. Annotate with `@AutoService(AbstractTransform.class)` -- this is extremely important, because Sossity works by searching jar files for `AbstractTransform` services. 
1. Implement required method `transform`. This takes input and produces output for the next stage of the pipeline. 
1. Create a class which extends `AbstractTransformComposer`. If you have multiple transformation for a single pipeline (from external libraries or internal code), this is where you determine the order in which `AbstractTransform`s are applied. 
1. Annotate with `@AutoService(AbstractTransformComposer.class)` -- this is so Sossity and Angled-Dream can find it at run-time. 
1. Implement `getOrderedTransforms` and return a `List<AbstractTransform>`, which is an in-order list of the transformations to be applied. 
1. Make sure the above classes are in a unique package (like `com.22acacia.clickstreamtransform`).
1. Edit `pom.xml` to have the desired `artifactID`, `groupID`, and `version`, along with any other maven dependencies or plugins. 


### Input and Outputs

_Angled-Dream expects Strings (usually JSON) as inputs and outputs._ This is because many tools and APIs could subscribe to a pipeline, and they need a standardized form of communication. A possible future improvement is a schema registry. 


### Error Handling

Angled-Dream treats errors as first-class data: they are output to queues like any other data in the system, and can be processed by pipelines themselves. 

### Package

### Deployment


### Execution

AD and Cloud Dataflow finds all dependencies using Java Classpaths -- this is how transformations are handled at run-time. All depdencies are bundled in .jar files and provided on the command line (internally, using `java -cp`). See the AD `README` for more information. 

AD can also run in standalone mode, for error repair or testing. You'll need to run it from the CLI, and then cancel the job using the Google Console or `gcloud` CLI tool. For more information, see the Angled-Dream README. 