To learn and understand the performance of Custos, I started by requesting the tenant from https://dev.portal.usecustos.org/. Using Custos python SDK and set up custos clients.

The following are some scenarios I would like to share:
* Create Group

Performed load testing the create group endpoint of custos using three different loads -
1. 200 concurrent requests (threads)

Graph results for 200 connection requests –

![Create group 200](https://user-images.githubusercontent.com/23609304/167047528-36e81cb8-e8b6-49da-8380-622655ef4020.jpeg)
The average response time was around 51.9ms for each request with an overall throughput of 118.94 requests/min.


2. 400 concurrent requests (threads)

Graph results for 400 connection requests –

![Create group 400](https://user-images.githubusercontent.com/23609304/167047730-f7ba7eba-59c0-47ac-8dd9-6eddd76d0348.jpeg)
The average response time was around 55.04ms for each request with an overall throughput of 245.50 requests/min.



3. 600 concurrent requests (threads)

Graph results for 600 connection requests –
![create group 600](https://user-images.githubusercontent.com/23609304/167047739-99e7378d-0bb7-4359-a0da-23bd0390870c.jpeg)
The average response time was around 74.33ms for each request with an overall throughput of 276.47 requests/min.



* Register User

Performed load testing the create group endpoint of custos using three different loads -

1. 200 concurrent requests (threads)

Graph results for 200 connection requests –

![register user200](https://user-images.githubusercontent.com/23609304/167049176-9de6d854-0d62-485e-91f2-baa3ffa0ef4f.jpeg)
The average response time was around 41.08ms for each request with an overall throughput of 136.49 requests/min.



2. 400 concurrent requests (threads)

Graph results for 400 connection requests –

![register user 400](https://user-images.githubusercontent.com/23609304/167049184-75102b6a-f435-4269-a7fd-c2e5f5206448.jpeg)
The average response time was around 68.55ms for each request with an overall throughput of 178.72 requests/min.



3. 600 concurrent requests (threads)

Graph results for 600 connection requests –

![register user 600](https://user-images.githubusercontent.com/23609304/167049190-2da3c4e7-163a-48e9-97b2-46b367017e99.jpeg)
The average response time was around 75.62ms for each request with an overall throughput of 270.97 requests/min.

The different number of threads shows how response time and overall throughput is getting affected due to load. But can handle min 600 requests and can extend beyond but response time will be compromised.







