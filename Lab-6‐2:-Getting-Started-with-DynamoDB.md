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

# Lab Outline: Creating a Music Table on DynamoDB

## Step 1 - Create a Table
- Sign in to the AWS Educate Learner Lab and launch Management Console
- Open the DynamoDB console
- Choose Dashboard in the navigation pane
- Choose Create Table
  - Enter table name as Music
  - Partition key: Artist
  - Sort key: SongTitle
  - Leave Default settings selected
  - Choose Create to create the table

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/ae8a35ec-763d-4982-ac54-c261e56a6b52)

## Step 2: Write Data to the Table
- Choose Tables in the navigation pane
- Select the Music table
- Choose Explore Table Items
- Choose Create item
  - Add new attribute: Awards (Number)
  - Add new attribute: AlbumTitle (String)
  - Enter values for Artist, SongTitle, AlbumTitle, and Awards
  - Choose Create item
- Repeat for 7 more items, ensuring consistency in case for AlbumTitle and Artist
- Submit: Screenshot of 8 entries in the table

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/5daf1e00-e907-45a0-b53c-4b118c212c95)


## Step 3: Query Data
- Choose the Music table from the table list
- Choose View items
- Choose Query
  - For Partition key, enter an artist in your table, then choose Run
  - Play around with filters
- Submit: Screenshot of a successful query

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/11257ba9-ba95-497b-8019-5463cd65ac40)

## Step 4: Create a Global Secondary Index
- Choose Tables in the navigation pane
- Choose the Music table
- Choose the Indexes tab
- Choose Create index
  - Partition key: AlbumTitle
  - Index name: AlbumTitle-index
  - Leave other settings default
  - Choose Create index
- Wait for the index to become "Active"
- Perform a query using the AlbumTitle index
- Submit: Screenshot of a successful query using the AlbumTitle index

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/cb5f3170-3cbc-45fa-b2db-d66d40a96b64)

## Step 5: Importing Logs and other Files into DynamoDB
- Create a new S3 bucket
- Upload .json files from DynamoDB_S3_Import_SampleData.zip
- Use Import from S3 feature in DynamoDB
  - Select the bucket, choose DynamoDB JSON format, and compression as NONE
  - Name the new table using PK and SK as the Primary Key and Sort Key (both strings)
- Wait for table creation and run a query
- Submit: Screenshot of a successful query of the new table

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/ca9f89fd-2727-49f3-a5bd-e207893f212b)


## Step 6: Troubleshooting Import
- Follow the Validation Error in DynamoDB to access error logs in CloudWatch
- Submit: Screenshot showing specifics of why the 2 items failed import

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/2e4b6981-2584-447f-865a-f9bdea77570e)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/15eb930a-9d8f-46c8-ba22-80c3d7230cd5)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/d9c1ae38-2cb2-4ca0-8420-0667213c17b8)


## Step 7: Clean Up
- Delete both Tables from DynamoDB
- Delete the S3 Bucket

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/2d7e66ec-41e7-4ad3-8861-a17ac2e5acb3)

![image](https://github.com/dthomsen116/SYS-360/assets/71229951/9812c80a-a97b-4253-8f87-af1dc42d702b)


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A