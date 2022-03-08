# Introduction
Here we are taking only 3 instance for each microservice and running the whole application. We are accessing all microservices by api-gateway only. We are using jetstream2 instance named as "Instance Viyad". It has CPU total 16 cores and 60 GB RAM.

# Load testing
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
## Number of users : 330
* Thread Schedule
![ThreadsDetails](https://user-images.githubusercontent.com/23609304/157152421-2067881b-cc19-4713-b8fc-b24cd609f8c0.png)
* Expected throughput at each microservice
![SummaryReport](https://user-images.githubusercontent.com/23609304/157152338-702ffb64-3c73-4077-8245-3a89af101dbd.png)
* Active threads over time
![ActiveThreadsOverTime](https://user-images.githubusercontent.com/23609304/157152355-f41c6cf4-4ec3-4cd4-8071-ced0b9d98ebe.png)
* Response Times Over Time
![ResponseTimesOverTime](https://user-images.githubusercontent.com/23609304/157152374-ff3d5e8e-2d40-46d7-aac3-08a9906cef7e.png)
* Transactions Per Second
![TransactionsPerSecond](https://user-images.githubusercontent.com/23609304/157152389-b98e281f-dd80-49b1-b14e-caf99079a606.png)


## Number of users : 1800
* Thread Schedule
![ThreadsDetails](https://user-images.githubusercontent.com/23609304/157154186-ffa3dbbe-2804-46e9-a684-a78bd9696b21.png)
* Expected throughput at each microservice
![SummaryReport](https://user-images.githubusercontent.com/23609304/157154221-e89c5038-902f-4cc2-9515-11f90aaf5a69.png)
* Active threads over time
![ActiveThreadsOverTime](https://user-images.githubusercontent.com/23609304/157154231-9e4c34c2-c600-4d51-a635-b2477464ae51.png)
* Response Times Over Time
![ResponseTimesOverTime](https://user-images.githubusercontent.com/23609304/157154244-fabfcdcc-f221-4da6-a378-88bad872f7b0.png)
* Transactions Per Second
![ResponseTimesOverTime](https://user-images.githubusercontent.com/23609304/157154261-178efcb1-c911-4e50-a0c0-f9d1efcc04e6.png)

* System’s capacity limits (at what load do you get significant failure rates).
If we increase the number of users and requests per user and found out that system is failing at 4200 request that is 12 requests per user for 350 users.
If we talk about spike testing, system started failing at 1800 threads.
* Improvements that can demonstrate increased capacity.

# Understand fault tolerance
* Why system continues to run even with injected failures.
Right now system was able to handle such number of requests due to kubernetes loadbalancer feature with such number of replicas. But to support at large scale, we need to implement, auto scaling which can live other instance if no one is available or all dead.
* What is the impact on performance, compared to your previous load tests?
We need to work to support more number of users, need to use message service so api-gateway does have much load and application can work much better.

# User experience and client-side performance
User can get frustrated if lots of user access at the same time. As it does not support good number of users. It should show proper message while services are are down and redirect to customer support.
