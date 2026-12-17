# System-Design-Netflix

## Functional Requirements

- Users should be able to stream and share videos
- The managing team should be able to upload videos
- Users should be able to search for videos using titles or tags
- Users should be able to leave reviews via comments

## Non-Functional Requirements

- High availability with minimal latency
- High reliability: no uploads should be lost
- This system should be scalable and efficient

## Estimations and Constraints (Traffic)

- Read-heavy system with 1 Billion total users
- And 200 Million daily active users

- Assuming each user watches on average 5 videos a day
- 1 Billion videos watched per day

-  Assuming a 200:1 read/write Ratio
- 5 Million videos will be uploaded every day

- Assume each video is 100 MBs on average
- 500 TBs of storage every day

- 500 TBs of Ingres every day
- Around 5.8 GBps

## Database Tables

<img width="1680" height="1050" alt="Pasted Graphic 38" src="https://github.com/user-attachments/assets/f8a060b0-cb5b-4b42-980e-d1454313cf9c" />

- The users table will contain user-specific information
- The videos table will store videos and their properties
- The comments table stores all the comments received on a video
- Reduces the load on the videos table and isolate this information
- By separating the comments, we ease the process of adding new features

## Database

- While our data model seems quite relational, we don’t necessarily need to store everything in a single database, as this can limit our scalability and quickly become a bottleneck
- One solution is to split the data between different services, each having ownership over a particular table

## System APIs

upload(title: string, description: string, data: stream<byte>, tags?: string[]) : boolean
stream(videoId: UUID, codec: Enum<String>, resolution: Pair<int>)
search(title: string, tags?: string) : Video[]
comment(videoId: UUID, comment: string) : boolean

## High Level Design

- One way to approach this is by doing a micro services architecture since it will be easier to horizontally scale and decouple our services
- Each service will have ownership of its own data model

User Service: This service handles user related concerns such as authentication and user information
Stream Service: The stream service will handle video streaming related functionality
Search Service: The service is responsible for handling search-related functionality 
Media Service: This service will handle video uploads and processing
Analytics Service: This service will be used for metrics and analytics use case

## Inter Service Communication

- REST or HTTP perform well, but we can further improve the performance using gRPC which is more lightweight and efficient
- We can also use service mesh that enables managed, observable, and secure communication between individual services

## Video Processing (Media Service)

- An average data size of two-hour raw 8K footage from a high-end camera can easily be up to 4TB, thus we need to have some kind of processing to reduce both storage and delivery costs
- If you don’t produce this exact solution during the interview, don’t worry about it

<img width="1680" height="1050" alt="Pasted Graphic 37" src="https://github.com/user-attachments/assets/a3e0eb8f-0a7f-4b26-97d3-b7ab018a45c7" />

## Video Streaming (Stream Service)

- This is challenging task from both the client and server perspectives, as internet connection speeds vary quite a lot between different users.
- To make sure users don’t re-fetch the same content we can use a Content Delivery Network or CDN

## What is a CDN?

- It is a geographically distributed group of servers that caches content close to end users
- Allows for the quick transfer of assets needed for loading Internet Content
- The popularity of CDN services continues to grow and today most web traffic is served through CDNs

## Caching

- We must be able to cache as much static media content as possible to improve user experience
- Best eviction policy in this case?
- Least Recently Used or LRU is a good policy for our system as it allows us to prioritise videos that are being streamed the most

## Search Functionality (Search Service)

- Sometimes traditional DBMS are not performant enough
- We need something which allows us to store, search and analyse huge volumes of data in near real-time and give results within milliseconds

## Elastic search

- Distributed, free, RESTful search and analytics engine for all types of data
- It enables extremely fast search, fine-tuned relevancy and powerful analytics that scale with ease.

## User Management (User Service)

- Authentication: We can use a robust authentication mechanism alongside a strong hashing algorithm for password storage
- Authorisation: We can implement a role-based access control to manage user permissions, giving users and moderators access to specific resources
- User Profile Management: Updating user profiles and storing users’ information in a dedicated database
- Security Measures: Rotate secret keys to enhance security, implement HTTPS for secure data transmission use security headers to mitigate common web application vulnerabilities etc.

## Analytics and Recommendation Service

- Data collection and Storage: We’ll need a scalable and high-performance data storage solution such as MongoDB
- Data Processing and Analysis: Implement a data processing pipeline to aggregate and transform raw data into meaningful metrics
- User Reviews and Comments: implement sentiment analysis tools to analyse the sentiment of reviews and comments by utilising natural language processing techniques
- Recommendation Engine: develop a recommendation engine that leverages machine learning algorithms for personalised video and series recommendations

## Identifying and Resolving Bottlenecks

Q. What if one of our services crashes?
Q. How will we distribute the traffic between our components?
Q. How can we reduce the load on our databases?
Q. How to improve the availability of our cache?
Q. How can we further reduce storage costs?
Q. Does any service have too much responsibility?

- Ran multiple instances of each of our services
- Introduce load balancers between clients, servers, databases and cache servers
- Use multiple read replicas for our database and/or distributed caches
- Horizontally scale the most loaded services of the system
- Make sure each service is handling a single domain in our system
