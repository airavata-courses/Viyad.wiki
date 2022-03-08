# Introduction
Here we are taking only 5 instance for each microservice and running the whole application. We are accessing all microservices by api-gateway only. We are using jetstream2 instance named as "Instance Viyad". It has CPU total 16 cores and 60 GB RAM.

# Load testing
## Number of users : 350 * 12 (12 requests per user)
These numbers were causing failure with replica 3, but able to handled with replica 5
* Expected throughput at each microservice
![summaryreport](https://user-images.githubusercontent.com/23609304/157156996-d2bdc566-09c3-474f-9373-e8c1adcc3106.jpeg)
* Active threads over time
![ActiveThreadsOverTime](https://user-images.githubusercontent.com/23609304/157156206-817a5175-1802-4aba-b804-3bf2ea30d45c.png)
* Response Times Over Time
![ResponseTimesOverTime](https://user-images.githubusercontent.com/23609304/157156238-ac574dfa-be92-49c3-8512-cd4fe3504c31.png)
* Transactions Per Second
![TransactionsPerSecond](https://user-images.githubusercontent.com/23609304/157156251-6a7539d4-e7d0-42cc-be57-261d1625faa0.png)

## Number of users : 450 * 15 (15 requests per user)
* Expected throughput at each microservice
![summary](https://user-images.githubusercontent.com/23609304/157156613-f723d7c8-4124-48e8-8989-49ce0fd19b67.jpeg)
* Active threads over time
![active](https://user-images.githubusercontent.com/23609304/157156633-54c2aad1-00bb-41ba-8c70-c53c3301d8eb.jpeg)
* Response Times Over Time
![response](https://user-images.githubusercontent.com/23609304/157156657-855db0c9-7648-4b50-a3f5-fb4cf260f198.jpeg)
* Transactions Per Second
![tps](https://user-images.githubusercontent.com/23609304/157156710-cd84efd0-e97f-4b15-89bb-d20c78744757.jpeg)

# Spike Testing
## Number of users : 370
* Thread Schedule
![5](https://user-images.githubusercontent.com/23609304/157165380-b22972ba-c865-40de-a661-d62f6d2a0527.jpeg)
* Expected throughput at each microservice
![1](https://user-images.githubusercontent.com/23609304/157165209-cd922e62-2568-444a-b936-6b7f4cbb8ec3.jpeg)
* Active threads over time
![active2](https://user-images.githubusercontent.com/23609304/157165230-ff0d53ac-e95e-4976-85cf-a940f05a48cc.jpeg)
* Response Times Over Time
![response3](https://user-images.githubusercontent.com/23609304/157165245-04117532-988f-4373-bee8-e18425dfa51a.jpeg)
* Transactions Per Second
![transactions4](https://user-images.githubusercontent.com/23609304/157165266-66e794f1-aca1-4519-968b-ad07d70ed600.jpeg)

## Number of users : 470
* Thread Schedule
![thread](https://user-images.githubusercontent.com/23609304/157165587-89787caa-2c2b-436f-a984-7940dd177700.jpeg)
* Expected throughput at each microservice
![summ3](https://user-images.githubusercontent.com/23609304/157165603-71a402d0-d408-43a7-980b-0b39594c7f82.jpeg)
* Active threads over time
![active](https://user-images.githubusercontent.com/23609304/157165619-369d06fd-9577-486e-8659-bfec42c59195.jpeg)
* Response Times Over Time
![response](https://user-images.githubusercontent.com/23609304/157165638-5e23b18b-baf7-402a-9116-9ae04a9e013c.jpeg)
* Transactions Per Second
![transac](https://user-images.githubusercontent.com/23609304/157165649-b65ab055-478b-4648-8a03-afc5d9e94d96.jpeg)

* System’s capacity limits (at what load do you get significant failure rates).
If we increase the number of users and requests per user and found out that system is failing at 6750 request that is 15 requests per user for 450 users.
If we talk about spike testing, system started failing after 2000 threads.
* Improvements that can demonstrate increased capacity.

# Understand fault tolerance
* Why system continues to run even with injected failures.
Right now system was able to handle such number of requests due to kubernetes loadbalancer feature with such number of replicas. But to support at large scale, we need to implement, auto scaling which can live other instance if no one is available or all dead.
* What is the impact on performance, compared to your previous load tests?
We need to work to support more number of users, need to use message service so api-gateway does have much load and application can work much better.

# User experience and client-side performance
User can get frustrated if lots of user access at the same time. As it does not support good number of users. It should show proper message while services are are down and redirect to customer support.
