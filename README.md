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

<img width="1920" height="775" alt="Screenshot (295)" src="https://github.com/user-attachments/assets/b07d1cbe-6b59-4d8d-a137-8604ff27553b" />

## Step 2

Download the CloudWatch Agent.
Install the packege

<img width="1916" height="808" alt="Screenshot (296)" src="https://github.com/user-attachments/assets/cd096b3a-d905-4363-ac34-e22873244e3f" />

## Step 3

Manually create/Edit the config file and edit the file as the config file, save and quit
Start the Agent using the config file and varify if it's running

<img width="1915" height="445" alt="Screenshot (310)" src="https://github.com/user-attachments/assets/3dfda936-9719-4e39-99ce-10fc89d1b6ab" />
<img width="1917" height="787" alt="Screenshot (313)" src="https://github.com/user-attachments/assets/58d7961f-9350-4f3b-9e9d-6913f23ee99f" />


#### error

i then noticed that the cloudwatch agent were not showing inside the console and ran a comand to check the cloudwatch agent logs.

sudo tail -n 50 /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log

<img width="1917" height="796" alt="Screenshot (314)" src="https://github.com/user-attachments/assets/f1b37f80-8694-45fe-940a-6a1f26f61a7b" />

#### solution

Added an inline policy for the role that the EC2 instance is assuming

Restart the CloudWatch Agent and wait 1-2 minutes and varify if the CloudWatch agent is working

<img width="1914" height="896" alt="Screenshot (315)" src="https://github.com/user-attachments/assets/aef43010-9181-4acc-8bf3-df400bfd4083" />
<img width="1879" height="253" alt="Screenshot (317)" src="https://github.com/user-attachments/assets/e1f503ed-e9bf-47f8-9ba3-07f7f19482e9" />

## Result

CloudWatch Agent setup is fully working for memory and disk metrics

<img width="1920" height="850" alt="Screenshot (319)" src="https://github.com/user-attachments/assets/33da1d12-48f7-4a9d-bbd9-939675239c27" />

<img width="1917" height="890" alt="Screenshot (320)" src="https://github.com/user-attachments/assets/3c3b4315-0299-4040-815b-62e7f2e74dab" />



