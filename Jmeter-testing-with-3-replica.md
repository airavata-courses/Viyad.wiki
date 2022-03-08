# Introduction
Here we are taking only 3 instance for each microservice and running the whole application. We are accessing all microservices by api-gateway only. We are using jetstream2 instance named as "Instance Viyad". It has CPU total 16 cores and 60 GB RAM.

# Load test plan
## Number of users : 250 * 10 (10 requests per user, so 2500 requests)
* Expected throughput at each microservice
![SummaryReport](https://user-images.githubusercontent.com/23609304/157146834-01fe3001-ab16-40a2-80ab-21768199a7c4.png)
* Active threads over time
![ActiveThreadsOverTime](https://user-images.githubusercontent.com/23609304/157147522-fa5b9f1c-59f6-4830-bcb9-ff25a4afd89e.png)
* Response Times Over Time
![ResponseTimesOverTime](https://user-images.githubusercontent.com/23609304/157148020-4d26be27-7864-40e3-b039-6c362d5047e6.png)
* Transactions Per Second
![TransactionsPerSecond](https://user-images.githubusercontent.com/23609304/157148423-af56138b-9438-4324-b471-2d649855aa6d.png)

## Number of users : 350 * 12 (12 requests per user, so 4200 requests)
* Expected throughput at each microservice
![Summary Report](https://user-images.githubusercontent.com/23609304/157150056-e29b9879-397f-4dcd-b9dc-d6bd761fedaf.png)
* Active threads over time
![ActiveThreadsOverTime](https://user-images.githubusercontent.com/23609304/157150069-26f10569-af79-4c98-9de6-ad121af98a9c.png)
* Response Times Over Time
![ResponseTimesOverTime](https://user-images.githubusercontent.com/23609304/157150088-5d38ae35-6904-4fd3-b7f7-91f236528bc8.png)
* Transactions Per Second
![TransactionsPerSecond](https://user-images.githubusercontent.com/23609304/157150117-234f93d1-fd0c-47a6-9668-a4a26f97fe7d.png)

# Spike Testing
* System’s capacity limits (at what load do you get significant failure rates).
* Improvements that can demonstrate increased capacity.
* Increase service instances from 3 per service to 5 instances per service for above two measurements for throughput and for failure rates.

# Understanding load testing
* How many requests can you process per second
* Improve the throughput

# Understand fault tolerance
* Why system continues to run even with injected failures.
* What is the impact on performance, compared to your previous load tests?

# User experience and client-side performance