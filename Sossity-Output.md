# Sossity Terraform Output

Sossity creates a .tf.json (Terraform) file of all the necessary cloud resources, *and*, essential, which resources depend on each other. This guarantees that a cluster will always have end-to-end paths when built, and not lose messages. This file is then read by `terraform apply` on the CircleCI node. 

