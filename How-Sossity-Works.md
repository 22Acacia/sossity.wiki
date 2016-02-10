# Sossity Overview

Sossity is the link between application code, stream processing, and cloud resources. Given a set of data sources, sinks, and pipelines in a config file, Sossity determines the dependences and cloud resources necessary to execute the pipelines. It then creates a Terraform resource file that describes the individual cloud services to create. 