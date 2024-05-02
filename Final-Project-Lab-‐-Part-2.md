# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

Enhance monitoring, auditing, and security in your environment with CloudWatch, CloudTrail and TLS

## Steps from the process
**Walkthrough the process of the lab**

### Enable CloudWatch Monitoring

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/159a4a5b-6425-4e67-bd5f-f4b8045bf0b1)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/55fe76e4-8d52-493b-93fe-7ceb1ca78108)


### Continue CloudWatch for Instance Monitoring

Enable Alarm Recs:
![image](https://github.com/dthomsen116/SYS-360/assets/71229951/46180513-0af5-4bb8-b176-7a1dde870dbc)

Make CPU Utilization alarms for MySQL as well as WEB to ensure CPU usage is under 50%

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/678b8403-d260-48df-b2df-707e9a5a3926)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/d4d1f7a0-5bda-48f5-b490-e4a05fe9e4ac)

Create a Trail and wait for the Logs to come in.

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/08c3c8d0-694d-43d7-95a6-e23996579bdd)

Navigate to the s3 bucket and read the files

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/32bd5722-cb65-4ce9-a3c4-da594355177e)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/a2595aa2-2cdb-447f-ae08-87e952844135)

This is a Trail showing Bucket access from UserIdentity David_Thomsen, as well as much additional information such as date/time, event source, the name of the event, the region and source IP, and lastly, the bucket name and address. Ideally, there would be some form of parsing script for these files, but even reading the raw information, there is plenty of data to gather. 



## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

I was unable to find Cloudtrails for the Cloudwatch events specifically and I am unsure if it is due to a missed step or simply looking in the wrong places. I did this whole section multiple times (as seen by the bucket name) but I was not able to capture an active alarm without just navigating to Cloudwatch.

I have documented these attempts below as well.

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/532a7166-f7e5-4894-8899-5604b085c7ef)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/fcf795f0-44ed-4c34-9160-d9332774b7ea)



## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A