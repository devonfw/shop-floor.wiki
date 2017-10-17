The purpose of the present document is to provide a high level description _(comparision vs. Kubernetes)_ of Spring Cloud Kubernetes, the solution implemented by Spring to integrate/deploy into a Kubernetes cluster a Spring Cloud Netflix microservices-based application/architecture.
***

# Introduction

## Additional documentation

# Main concerns

# High level technology mapping
|CONCERN|Spring Cloud & Netflix OSS|Kubernetes|
|-|-|-|
||||
|**Confi. Management**|Config. Server, Consul, Archaius|ConfigMap & Secrets|
|**Service Discovery**|Eureka, Consul|Service & Ingress |
|**Load Balancing**|Ribbon|Service|
|**API Gateway**|Zuul|Service & Ingress|
|**Service Security**|Spring Cloud Security||
|**Centralized Logging**|ELK Stack (Log Stash)|EFK Stack (Fluentd)|
|**Centralized Metrics**|Spectator & Atlas|Heapster, Prometheus, Grafana|
|**Distributed Tracing**|Spring Cloud Sleuth, Zipkin|OpenTracing, Zipkin|
|**Resilience & Fault Tolerance**|Hystrix, Turbine & Ribbon|Heakth Checks & resource isolation|
|**Auto Scaling & Self Healing**||Heal Checks, Self Healing, Autoscaling|
|**Packaging, Dep., & Scheduling**|Spring Boot|Docker/Rkt, Scheduler & Deployment|
|**Job Management**|Spring batch|Jobs & Scheduled Jobs|
|**Singleton Application**|Spring Cloud Cluster|Pods|