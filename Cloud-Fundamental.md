# What is cloud
On Premises IT provides Servers, Storage, Database, Application, Security etc. Same services is moved outside of company boundaries to internet and uses connect to internet for accessing those services.

1. cloud computing - on demand delivery of compute power storage or IT resources. you pay as you use resources
1. Agility, easy access to broad technologies, quickly create new resource as new server
1. elasticity - no need to over provision resources. flexible to scale in and out
1. cost saving - save over expense for getting infra and maintenance
1. deployed globally - you have global reach, app deployed can be replicated across globe.

AWS offer broad products globally, they are hosted multiple location called region. region are isolated. when you use resource you only see the are available in that region. Each region has further geographical separated zone also called AZ - availability zone. Each AZ is separated physically(many KM apart) to provide fault tolerance. each AZ is connected with each other.
if you host a resource in a region then that will be hosted at least to 2 AZ which are sufficient enough to provide HA(High Availability) in wide variety of failure scenarios
Local Zone - are closed to large population
Wavelength Zone - 5g enabled
Direct Connect Location - cloud service that link your enterprise directly to the AWS network
Cloud Front - speed up content delivery

## Services
There are many core technologies of AWS in areas of compute, storage, database, security, management, and networking categories.
Compute : develop, deploy, run and scale workload in cloud. EC2(resizable compute capacity), Auto scaling, Elastic load balancing, Elastic Container service, Elastic Kubernetes Service, AWS Lambda
Elastic : ability to handle increased or decreased demand.
Flexibility : multiple range of hardware choices and processor to pick from
cost effective and easy to get start

EC2 instance type
5 types. general purpose, compute optimized, memory optimized, accelerated and storage optimized
each type has different family types like GP has MAC, T, M. then each family has different generations. within each generation there are different sizes like nano, micro, small, medium, large ,  xlarge. wit each type there is a difference of CPU, memory and storage.

AMI - while instance type refers to the hardware configuration , AMI  refers to the initial software configuration. before launching the instance you need to select the Source Image. multiple instance can be launched using same AMI. AMI types are linux , macOs, Windows Server etc. you can use your own image
you can launch new EC2 instance when there is a peek. deploy monitoring tools to automatically scale in when not enough demand. pay for resource as you use them


## Storage
1. reliable scalable and secure place for data storage.
1. elastic block store(persistent block -level store, like a harddrive), customer can create partitions 
network attached to EC2 instance, replicated, 1 volume to one EC2, 1 EC2 many volume, data is retained even when EC2 is terminated, allow point in time snapshot to S3, 1 GB to 16TB

1. S3 - store data through API 
object store service
obj can be 5TB, no limit on the storage of how many objects, high scalable with 4 9 availability,
standard- frequently access data, replicated
Standard - infrequent access, replicated
infrequent access  - not replicated and single AZ storage, long term storage back copies
S3 glacier - archive
 
1. S3 Glacier, Storage Gateway(connectivity to on premise data storage), 
1. Elastic File System, 
1. FSx- file storage widely used file system like windows file system




















