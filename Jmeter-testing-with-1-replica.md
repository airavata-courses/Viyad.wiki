# Introduction
Here we are taking only 1 instance for each microservice and running the whole application. We are accessing all microservices by api-gateway only. We are using jetstream2 instance named as "Instance Viyad". It has CPU total 16 cores and 60 GB RAM.

# Load testing
## Number of users : 10 * 10 (10 requests per user, so 100 requests)
* Expected throughput at each microservice
![summary](https://user-images.githubusercontent.com/23609304/157163676-f45c2122-889e-4828-a72e-c51725598c2b.jpeg)
* Active threads over time
![active threads](https://user-images.githubusercontent.com/23609304/157163690-afbbc445-38fc-4138-91c3-5703b3dc2ba9.jpeg)
* Response Times Over Time
![response](https://user-images.githubusercontent.com/23609304/157163717-c075ae8b-a1cf-48f6-b290-8f8e0c9233b0.jpeg)
* Transactions Per Second
![transactions](https://user-images.githubusercontent.com/23609304/157163731-f26f4d40-89f4-4a4e-8404-f6c1bd668f28.jpeg)

## Number of users : 100 * 20 (20 requests per user, so 2000 requests)
* Expected throughput at each microservice
![summaryerror](https://user-images.githubusercontent.com/23609304/157163876-1c561f1f-8c38-4b1a-b75e-f2ab42644bd8.jpeg)
* Active threads over time
![activethreaderror](https://user-images.githubusercontent.com/23609304/157163938-57fd77fb-2fc2-4e30-8a56-b42821b9ad62.jpeg)
* Response Times Over Time
![responsetimeerror](https://user-images.githubusercontent.com/23609304/157163949-3288fbfc-01fb-49b7-91da-842d79cef448.jpeg)
* Transactions Per Second
![transactionerror](https://user-images.githubusercontent.com/23609304/157163971-e662a66a-2591-4ed7-b134-3b181e5256c7.jpeg)

# Spike Testing
## Number of users : 130
* Thread Schedule
![threadschedulespike](https://user-images.githubusercontent.com/23609304/157164183-bbcc54a9-5225-465f-88ec-e35279b03b7c.jpeg)
* Expected throughput at each microservice
![summaryspie](https://user-images.githubusercontent.com/23609304/157164198-c729e994-af41-4a36-a94c-a5f0ab5f8036.jpeg)
* Active threads over time
![acrivethreadsspike](https://user-images.githubusercontent.com/23609304/157164215-31bb964b-2499-4a55-bfbd-7b820d3af81d.jpeg)
* Response Times Over Time
![responsespike](https://user-images.githubusercontent.com/23609304/157164234-ca44382f-fad0-4363-a639-033e1e3b661b.jpeg)
* Transactions Per Second
![transactions](https://user-images.githubusercontent.com/23609304/157164244-f34f8790-090d-4b3d-89cd-dc84b118319d.jpeg)

## Number of users : 260
* Thread Schedule
![threadsch](https://user-images.githubusercontent.com/23609304/157164398-7c435f47-a9d2-4d6d-b03c-d7e08c6b34ee.jpeg)
* Expected throughput at each microservice
![summ](https://user-images.githubusercontent.com/23609304/157164407-43b74c7f-8b95-4207-b8b6-f05482b1919e.jpeg)
* Active threads over time
![activethreadspsikefail](https://user-images.githubusercontent.com/23609304/157164427-7404f830-0705-4fcb-9121-b96ee736097b.jpeg)
* Response Times Over Time
![responseover](https://user-images.githubusercontent.com/23609304/157164462-8ea9586f-e5e8-4165-b134-0b84fa4e5a68.jpeg)

* System’s capacity limits (at what load do you get significant failure rates).
If we increase the number of users and requests per user and found out that system is failing at 2000 request that is 10 requests per user for 350 users.
If we talk about spike testing, system started failing at 260 threads.
* Improvements that can demonstrate increased capacity.

# Understand fault tolerance
* Why system continues to run even with injected failures.
Right now system was able to handle such number of requests due to less number of users. But to support at large scale, we need to implement, auto scaling which can live other instance if no one is available or all dead.
* What is the impact on performance, compared to your previous load tests?
We need to work to support more number of users, need to use message service so api-gateway does have much load and application can work much better.

# User experience and client-side performance
User can get frustrated if lots of user access at the same time. As it does not support good number of users. It should show proper message while services are are down and redirect to customer support.
