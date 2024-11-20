## Welcome Docker Swarm provisioning on AWS wiki!

![Migration](https://github.com/Skorekaj/DockerSwarm_On_Aws_Provisioned_With_Terraform/blob/main/awsdockerswarm.JPG?raw=true)

### Description:
In this project i am provisioning 5 EC2 aws instances using Terraform to provision/de-provision the cloud resources and a combination of BASH and Python to automate the process.<br>

### Technologies used:
* Docker
* AWS
* Linux
* BASH
* Python
* Terraform
<br>

### How it works:
1. run the **up.sh** bash script to kick off the provisioning and installation of software on resources in AWS using terraform and setup the swarm on master1.<br>
1. run the **nodeJoinSwarm.sh** bash script to join the 2 Nodes to the Docker swarm, this will automatically proceed to the **MasterJoinSwarm.sh** bash script that will join the 2 masters nodes to the swarm, setup the nginx service, scale it to 3 nodes and drain all the master nodes of any services.<br>
1. If/when the resources needs to be decommissioned from AWS, everything can be removed by running the **down.sh** bash script.<br>

### Visualizer:
![Migration](https://github.com/Skorekaj/DockerSwarm_On_Aws_Provisioned_With_Terraform/blob/main/visualiser.JPG?raw=true)