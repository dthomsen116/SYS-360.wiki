# Thomsen Tech Journal

# Worked with:
  - [Abijah B.](https://github.com/T20A026)
  - [Alex B.](https://github.com/alexander4333)

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

Together, will do the following:

Using a full AWS account (not AWS Educate/Vocareum) - complete the lab with the account assigned by instructor

## Steps from the process
**Walkthrough the process of the lab**

### Step 1 - Creating an IAM Role

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/17ab3c0a-5c6b-486d-a31c-a20c61866924)

### Step 2 - Launch a Windows 2k19 Server-Base Instance

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/7f308102-eb9c-471b-989b-f3fc80c02784)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/a7ebae5b-3a72-4f66-8bab-94dca353e407)

### Step 3 - Attach the IAM Role your created to Instance

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/bdab0591-4136-4ef7-91d7-dff88d8ade11)

### Step 4 - Download the CloudWatch Agent

```bash
#Launch the amazon-cloudwatch-agent-config-wizard.exe executable
 & $env:ProgramFiles\Amazon\AmazonCloudWatchAgent\amazon-cloudwatch-agent-config-wizard.exe
```
![image](https://github.com/dthomsen116/SYS-360/assets/71229951/d7092a89-548c-4f9e-85b4-3c79b254740f)


### Step 5 - Configuring and Activating the CloudWatch Agent

```yaml

On which OS are you planning to use the agent? (Default: Windows)
Are you using EC2 or On-Premises hosts? (Default: EC2)
Do you want to turn on StatsD daemon? (Default: yes)
Which port do you want StatsD daemon to listen to? (Default: 8125)
What is the collect interval for StatsD daemon? (Default: 10s)
What is the aggregation interval for metrics collected by StatsD daemon? (Default: 60s)
Do you have any existing CloudWatch Log Agent configuration file to import for migration? (Default: no)
Do you want to monitor any host metrics? e.g. CPU, memory, etc. (Default: yes)
Do you want to monitor cpu metrics per core? Additional CloudWatch charges may apply. (Default: yes)
Do you want to add ec2 dimensions (ImageId, InstanceId, InstanceType, AutoScalingGroupName) into all of your metrics if the info is available? (Default: yes)
Would you like to collect your metrics at high resolution? This enables sub-minute resolution for all metrics, but you can customize for specific metrics in the output json file. (Default 60s)
Which default metrics config do you want? (Default: Basic)
Are you satisfied with the above config? Note: it can be manually customized after the wizard
completes to add additional items. (Default: yes)
Do you want to monitor any customized log files? (Customized: 2 (no))
Do you want to monitor any Windows event log? (Default: yes)
Windows event log name: (Customized: Security)
Do you want to monitor VERBOSE level events for Windows event log Security? (Default: yes)
Do you want to monitor INFORMATION level events for Windows event log Security? (Default: yes)
Do you want to monitor WARNING level events for Windows event log Security? (Default: yes)
Do you want to monitor ERROR level events for Windows event log Security? (Default: yes)
Do you want to monitor CRITICAL level events for Windows event log Security? (Default: yes)
Log group name: (Default: Security)
Log stream name: (Default: [{instance_id}])
In which format do you want to store windows event to CloudWatch Logs?
(Default: XML: XML format in Windows Event Viewer)
Do you want to specify any additional Windows event log to monitor? (Customized: 2 (no)
Do you want to store the config in the SSM parameter store? (Customized: 2 (no))
```

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/5923bab3-ea9f-4c5e-a468-0eb2869b76d1)

```bash
#Apply CloudWatch Agent Configuration
 & $env:ProgramFiles\Amazon\AmazonCloudWatchAgent\amazon-cloudwatch-agent-ctl.ps1 -a fetch-config -m ec2 -c file:$env:ProgramFiles\Amazon\AmazonCloudWatchAgent\config.json -s
```
![image](https://github.com/dthomsen116/SYS-360/assets/71229951/7bc4cd40-d5c7-4f1f-9134-01399516393b)

### Step 6 - Viewing Windows Logs and Metrics in Cloudwatch

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/f358b5f2-2ec5-446b-9a29-825c47367adf)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/cda89592-219a-4b11-b322-3f909853490b)


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

N/A

## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A