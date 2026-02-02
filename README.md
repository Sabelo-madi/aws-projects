# Memory Metrics EC2 CloudWatch

This project sets up *CloudWatch Agent* to monitor memory and disk usage on an EC2 instance.

# Steps

1. Install CloudWatch Agent
2. Create config.json
3. Start the agent
4. Verify metrics on CloudWatch

## Step 1

ssh into already launched EC2 instance
Refresh the package index.


<image>

## Step 2

Download the CloudWatch Agent.
Install the packege

<image>

## Step 3

Manually create/Edit the config file and edit the file as the config file, save and quit
Start the Agent using the config file and varify if it's running

<image>

#### error

i then noticed that the cloudwatch agent were not showing inside the console and ran a comand to check the cloudwatch agent logs.

sudo tail -n 50 /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log

<insert>

#### solution

Added an inline policy for the role that the EC2 instance is assuming

Restart the CloudWatch Agent and wait 1-2 minutes and varify if the CloudWatch agent is working

<insert>

## Result

CloudWatch Agent setup is fully working for memory and disk metrics

<insert>


