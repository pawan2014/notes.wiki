## Metric

### API Consumption
Request per min - Measure application throughput

### Response Time
a slow service will  take more time to respond and result in slow user experience

### Latency - Response Time
Average and max latency. higher latency need investigating on identify service which may contribute to overall latency
is it possible to get separate report the network latency and the API response time ?
pinging an endpoint or calling a health-check endpoint - best way to receive an accurate latency estimate

### Error Rate
How many error you see per min/sec. what kind of error status are most reported.

### API Growth
Unique API Consumers. Tell overall growth. Unexpected drop or increase in the user volume at peak time tell a different story


### Uptime
Measure the SLA

### CPU Usage

### Memory Usage

### API call by Business Transaction
looking at the group of api calls can help to identify which are the api that are called most to accomplish a particular usecae. help to understand how customers use the API


### What else
telemetry instrumentation
synthetic monitoring

### Synthetic monitoring
emulate real users accessing the API. While emulator runs , monitor the API and understand how to infer the report to access the situation
able to generate traffic, on behalf of one ore more users
able to dynamically create more scenarios by organizing the existing scenarios in a change
able to simulate regions
able to induce errors
able to visualize the reports



