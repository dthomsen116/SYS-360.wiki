# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

AWS Simple Storage Service (S3) is Amazon's cloud based object storage service.  S3 allows AWS customers to create a storage "bucket" in which they can store objects (typically we think of objects as files).  

In this lab, you will create an S3 bucket - and then explore different options for encrypting data that is stored in that bucket.

## Steps from the process
**Walkthrough the process of the lab**
### 1. Step 1 - Create an S3 Bucket
![image](https://github.com/dthomsen116/SYS-360/assets/71229951/88787c8c-befe-490a-a933-d36ff5fc2d96)
### 2. Step 2 - Create a Customer Managed Key in KMS (Symmetric Key)
![image](https://github.com/dthomsen116/SYS-360/assets/71229951/4284f858-bc20-466b-b344-ca71c299d149)
### 3. Step 3 - Use native S3 SSE  (S3 Master Key) to protect a file in S3 Bucket
![image](https://github.com/dthomsen116/SYS-360/assets/71229951/bc2332ed-2dfe-49f2-93b6-d48d3f9f8c4d)
### 4. Step 4 - Use native AWS KMS SSE  (KMS Master Key) to protect a file in S3 Bucket
![image](https://github.com/dthomsen116/SYS-360/assets/71229951/0ade9b8b-f7e1-48d3-88f1-f5b13a163d2e)


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

N/A

## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A