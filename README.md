<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Query Data with DynamoDB

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-databases-query)

**Author:** siddharthpk nextwork  
**Email:** siddharthpknextwork@gmail.com

---

## Query Data with DynamoDB

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-databases-query_733d9399)

---

## Introducing Today's Project!

### What is Amazon DynamoDB?

Amazon DynamoDB is a fully managed NoSQL database service that provides fast, scalable, and reliable performance. It's serverless, handles large amounts of data, and is ideal for apps that need low-latency access and automatic scaling.


### How I used Amazon DynamoDB in this project

In today’s project, I used Amazon DynamoDB to create tables, load and query data using partition and sort keys, perform transactions across two tables, and manage data using AWS CLI in CloudShell.


### One thing I didn't expect in this project was...

One thing I didn't expect in this project was that DynamoDB would return an error if I didn’t include both the partition key and sort key in certain queries. It highlighted how strict DynamoDB is about using keys correctly when querying data.


### This project took me...

This project took me about 1 hour to complete.


---

## Querying DynamoDB Tables

A partition key is a unique attribute used in DynamoDB to determine the partition (or physical storage location) where an item is stored. It’s the primary key used to group and retrieve related data efficiently.


A sort key is a secondary attribute used in combination with the partition key to organize and sort multiple items that share the same partition key in DynamoDB. It helps retrieve items in a specific order or filter them further.


![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-databases-query_d105b0b0)

---

## Limits of Using DynamoDB

I ran into an error when I queried for data. This was because we did not include the required partition key and sort key in the query, which are necessary for DynamoDB to locate and return the correct items.


Insights we could extract from our Comment table include the number of comments per question, who commented, and when each comment was made. Insights we can't easily extract from the Comment table include overall sentiment of comments or relationship

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-databases-query_cb3e260c)

---

## Running Queries with CLI

A query I ran in CloudShell was to get item ID 202 from the ContentCatalog table, showing Title, ContentType, and Services. It returned the Title “Don’t miss out!” and ContentType “Video,” but no Services attribute was found in the item.


Query options I could add to my query are `--projection-expression` to choose specific attributes to return, `--consistent-read` for strong read consistency, and `--return-consumed-capacity` to see how much read capacity the query used.


![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-databases-query_733d9399)

---

## Transactions

A transaction is a set of one or more operations in DynamoDB that are performed together atomically—meaning either all of them succeed, or none are applied—ensuring data consistency across multiple items or tables.


I ran a transaction using the `aws dynamodb transact-write-items` command. This transaction did two things: it added a new comment to the Comment table and updated the Forum table by incrementing the Comments count for the "Events" item.


![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-databases-query_2f65f83e)

---

---
