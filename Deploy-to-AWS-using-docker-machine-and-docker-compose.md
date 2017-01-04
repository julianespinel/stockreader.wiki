# Deploy to AWS using docker-machine and docker-compose

## 1. Prepare your machine

Please follow this steps:

1. Install docker in your localhost. [Installation link](https://docs.docker.com/engine/installation/)
1. Install docker-machine in your localhost. [Installation link](https://docs.docker.com/compose/install/)
1. Install docker-compose in your localhost. [Installation link](https://docs.docker.com/machine/install-machine/)
1. Create an account in AWS (skip this step if you already have one). [AWS](https://aws.amazon.com/)
1. Create the AWS credentials file in your localhost. [docker-machine + aws](https://docs.docker.com/machine/drivers/aws/)
1. Log into aws and get your VPC ID
   1. Go to: https://console.aws.amazon.com/vpc/
   1. Click on the VPC link
   1. Copy your VPC ID

## 2. Deploy to AWS

Please write this commands in your terminal:

1. `docker-machine create -d amazonec2 --amazonec2-vpc-id <your-vpc-id> --amazonec2-ami ami-b7a114d7 stockreader`
1. `docker-machine env stockreader`
1. `eval $(docker-machine env stockreader)`<br>
   **(From now on all docker, docker-machine and docker-compose commands will point to the AWS EC2 instance)**
1. `git clone https://github.com/julianespinel/stockreader.git` (clone the project in your localhost)
1. `cd stockreader`
1. `docker-compose build`
1. `docker-compose up -d`

## 3. Check Stockreader is up and running

Please follow this steps:

1. Go to your [AWS EC2](https://console.aws.amazon.com/ec2)
1. Click on the "running instances" link
1. Copy the public IP of the stockreader instance
1. Check the security group applied to the instance allows inbound TCP traffic to the port 5000
1. On your browser go to:<br>
   `http://<stockreader-instance-public-ip>:5000/stockreader/admin/ping`

If you get the following JSON, congratulations! You just deployed Stockreader to AWS using docker-machine and docker compose: 

```json
{
    "message": "pong"
}
```
