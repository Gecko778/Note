# Designing data-intensive applications

This book is a guide to help you make decisions about which technologies to use and how to combine them.

To explain that term: for web applications, the client-side code (which runs in a web browser) is called the frontend, and the server-side code that handles user requests is known as the backend.

A frontend needs to handle only one user’s data, whereas the backend manages data on behalf of all the users.



*A backend service is often reachable via HTTP (or sometimes WebSocket); it usually*

*consists of application code that reads and writes data in one or more databases and*

*sometimes interfaces with additional data systems, such as caches or message queues*

*(which we might collectively call data infrastructure).*



Operational systems (OLTP): 对独立数据的处理; Not allowed to construct custom queries.

Analytical systems (OLAP): 对数据进行总结性的处理(sum, average); Free to write arbitrary SQL queries



HTAP *hybrid **transactional**/**analytical** processing*

*enable **OLTP** and **analytics** in a single system*

*It is useful when the same application needs to both perform analytical queries that scan a large number of rows and read and update individual records with low latency*



##### Data lake for data scientists

数据工程师在处理ML, NLP时，relational data model往往不适用。会用*Python data analysis libraries such as Pandas and scikit-learn, statistical analysis languages such as R, and distributed analytics frameworks such as Spark*

The difference from a data warehouse is that a data lake simply contains files, without imposing any particular file format, data model, or schema. 没有特定的文件格式、数据模型和数据模式，比如text, videos, images, sensor readings, sparse matrices.



Cloud Services

*Cloud services are particularly valuable if the load on your systems varies a lot over time.*







virtual disk -> 专门充当disk的云服务，比local disk更容易迁移

“Such a virtual disk is not a physical disk, but rather a
cloud service provided by a separate set of machines that emulates the behavior of a disk (a
block device, where each block is typically 4 KiB in size).”





##### Distributed System

“When combined with **single-node databases** such as <u>DuckDB, SQLite, and KùzuDB</u>, many workloads can now run on a single node.”

Microservices and Serverless



监听

Spring Boot 里面会启动一个内置 Web 服务器，通常是 Tomcat。它会监听配置好的端口，比如项目里常见是



Spring Boot 的监听逻辑是：

```
SpringApplication.run() 
-> 启动 Web 服务器 
-> 监听端口 
-> 扫描 @RestController 
-> 根据 @RequestMapping / @PostMapping 注册 URL 
-> 请求来了以后调用对应 Java 方法
```

127.0.0.1 只允许本机访问

0.0.0.0 允许外部机器访问