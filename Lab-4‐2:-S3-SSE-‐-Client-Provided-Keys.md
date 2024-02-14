# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment
**What is the goal of the assignment?**

## Steps from the process
**Walkthrough the process of the lab**

### *All of this information is covered within the screenshot*

### 1. Create a key that you can use to encrypt your files
>> `openssl enc -aes-128-cbc -k secret -P`
### 2. Copy a file from your computer to S3 bucket using Server-Side Encryption (SSE) with a Client key
>> `aws s3 cp source destination`
### 3. CLI upload of file using your client key
>> `aws s3 cp /home/cloudshell-user/DogImage.jpg s3://dt-bucket/test --sse --sse-c-key <KEY_VAL>`
### 4. CLI download of file using your client key
>> `aws s3 cp s3://dt-bucket/test /home/cloudshell-user/test --sse --sse-c-key <KEY_VAL>`

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/878e54a9-3a7d-4533-85bc-94b5cb6883ed)

## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

I didn't mean to name the file `test`, but that is a relatively easy mistake to avoid next time. 

## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A