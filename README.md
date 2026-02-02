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

<img width="1920" height="775" alt="Screenshot (295)" src="https://github.com/user-attachments/assets/130399dc-2382-4bad-b504-6d542a706645" />

## Step 2

Download the CloudWatch Agent.
Install the packege

<img width="1916" height="808" alt="Screenshot (296)" src="https://github.com/user-attachments/assets/9913e92f-48ef-46a7-bbe1-963472dba4a3" />


## Step 3

Manually create/Edit the config file and edit the file as the config file, save and quit
Start the Agent using the config file and varify if it's running

<img width="1915" height="445" alt="Screenshot (310)" src="https://github.com/user-attachments/assets/ce8c0605-76ee-4358-8b14-b7be4870c713" />
<img width="1917" height="787" alt="Screenshot (313)" src="https://github.com/user-attachments/assets/826fbe21-f5bd-4d3c-9f49-f304aada15ce" />

#### error

i then noticed that the cloudwatch agent were not showing inside the console and ran a comand to check the cloudwatch agent logs.

sudo tail -n 50 /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log

<img width="1917" height="796" alt="Screenshot (314)" src="https://github.com/user-attachments/assets/9da37ad7-d373-432f-915f-5b26c418ae26" />

#### solution

Added an inline policy for the role that the EC2 instance is assuming

Restart the CloudWatch Agent and wait 1-2 minutes and varify if the CloudWatch agent is working

<img width="1914" height="896" alt="Screenshot (315)" src="https://github.com/user-attachments/assets/aef43010-9181-4acc-8bf3-df400bfd4083" />
<img width="1879" height="253" alt="Screenshot (317)" src="https://github.com/user-attachments/assets/ee200af2-abc0-4a1d-803a-80f148d8a10b" />

## Result

CloudWatch Agent setup is fully working for memory and disk metrics

<img width="1920" height="850" alt="Screenshot (319)" src="https://github.com/user-attachments/assets/8f62ea15-2dff-4fc8-9751-71a9302ad7d7" />

<img width="1917" height="890" alt="Screenshot (320)" src="https://github.com/user-attachments/assets/afc3ad83-132c-439a-bbc7-2f814506143d" />
