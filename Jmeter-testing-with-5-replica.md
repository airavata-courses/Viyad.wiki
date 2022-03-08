# Introduction
Here we are taking only 3 instance for each microservice and running the whole application. We are accessing all microservices by api-gateway only. We are using jetstream2 instance named as "Instance Viyad". It has CPU total 16 cores and 60 GB RAM.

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
If we increase the number of users and requests per user and found out that system is failing at 6750 request that is 15 requests per user for 450 users.
If we talk about spike testing, system started failing at 1800 threads.
* Improvements that can demonstrate increased capacity.

# Understand fault tolerance
* Why system continues to run even with injected failures.
* What is the impact on performance, compared to your previous load tests?

# User experience and client-side performance
