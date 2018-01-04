!!For new developer: Understanding the project structure, you should review the ticket https://github.com/CACSPC/operr-v3-core/issues/281

How to start the project locally:
## 1. Checkout code: 
The following repos required to run application locally.

- `git clone https://github.com/CACSPC/operr-v3-discovery.git`
- `git clone https://github.com/CACSPC/operr-v3-config.git`
- `git clone https://github.com/CACSPC/operr-v3-auth.git`
- `git clone https://github.com/CACSPC/operr-v3-gateway.git`

Optional: checkout other services

`git clone https://github.com/CACSPC/operr-v3-<service>.git`

service: base,core,driver,message,customer, ...


## 2. Configuring IntelliJ IDEA:

Follow this ticket https://github.com/CACSPC/operr-v3-core/issues/397 to setup projects with IntelliJ IDEA
![](https://user-images.githubusercontent.com/1841367/34555845-7c494b12-f166-11e7-908e-607d6091d132.png)

## 3. Application configuration
By default, operr-v3-* uses the “dev” profile, so you don’t have to configure anything.

If you want to change the config, please go the section titled ["How to change the config?"](https://github.com/minhhoptech/restful-doc/wiki/How-to-setup-local-development-env-about-operr3#5-how-to-change-the-config).


## 4. Sequence to start application

### 4.1 Discovery Service: Eureka server
```linux
:operr-v3-discovery thuangiang$ mvn spring-boot:run
15:51:33.231 [main] INFO com.operr.OperrDiscoveryApplication - Start discovery application ...
2018-01-04 15:51:34.515 DEBUG 73493 --- [kground-preinit] org.jboss.logging                        : Logging Provider: org.jboss.logging.Slf4jLoggerProvider found via system property

   ____                         ____   ___                 _ _
  / __ \                       |___ \ / _ \               | (_)
 | |  | |_ __   ___ _ __ _ __    __) | | | |  ______    __| |_ ___  ___ _____   _____ _ __ _   _
 | |  | | '_ \ / _ \ '__| '__|  |__ <| | | | |______|  / _` | / __|/ __/ _ \ \ / / _ \ '__| | | |
 | |__| | |_) |  __/ |  | |     ___) | |_| |          | (_| | \__ \ (_| (_) \ V /  __/ |  | |_| |
  \____/| .__/ \___|_|  |_|    |____(_)___/            \__,_|_|___/\___\___/ \_/ \___|_|   \__, |
        | |                                                                                 __/ |
        |_|                                                                                |___/

2018-01-04 15:51:34.932  INFO 73493 --- [           main] com.operr.OperrDiscoveryApplication      : The following profiles are active: dev
2018-01-04 15:51:39.855  INFO 73493 --- [           main] com.operr.OperrDiscoveryApplication      : Started OperrDiscoveryApplication in 6.374 seconds (JVM running for 10.021)
```

Access http://localhost:8761/ to make sure application started
![](https://user-images.githubusercontent.com/1841367/34556054-6d062836-f167-11e7-9bab-2c3465b7da5d.png)

### 4.2 Config Server: setup external configuration
```
operr-v3-config thuangiang$ mvn spring-boot:run

2018-01-04 15:54:33.756 DEBUG 74105 --- [kground-preinit] org.jboss.logging                        : Logging Provider: org.jboss.logging.Slf4jLoggerProvider found via system property

   ____                         ____   ___                              __ _
  / __ \                       |___ \ / _ \                            / _(_)
 | |  | |_ __   ___ _ __ _ __    __) | | | |  ______    ___ ___  _ __ | |_ _  __ _
 | |  | | '_ \ / _ \ '__| '__|  |__ <| | | | |______|  / __/ _ \| '_ \|  _| |/ _` |
 | |__| | |_) |  __/ |  | |     ___) | |_| |          | (_| (_) | | | | | | | (_| |
  \____/| .__/ \___|_|  |_|    |____(_)___/            \___\___/|_| |_|_| |_|\__, |
        | |                                                                   __/ |
        |_|                                                                  |___/

2018-01-04 15:54:34.399  INFO 74105 --- [           main] com.homecare.OperrConfigApplication      : The following profiles are active: dev
2018-01-04 15:54:39.234  INFO 74105 --- [           main] com.netflix.discovery.DiscoveryClient    : Starting heartbeat executor: renew interval is: 30
2018-01-04 15:54:39.237  INFO 74105 --- [           main] c.n.discovery.InstanceInfoReplicator     : InstanceInfoReplicator onDemand update allowed rate per min is 4
2018-01-04 15:54:39.239  INFO 74105 --- [           main] com.netflix.discovery.DiscoveryClient    : Discovery Client initialized at timestamp 1515056079239 with initial instances count: 0
2018-01-04 15:54:39.246  INFO 74105 --- [           main] com.netflix.discovery.DiscoveryClient    : Saw local status change event StatusChangeEvent [timestamp=1515056079245, current=UP, previous=STARTING]
2018-01-04 15:54:39.248  INFO 74105 --- [nfoReplicator-0] com.netflix.discovery.DiscoveryClient    : DiscoveryClient_OPERR-V3-CONFIG/192.168.1.55:operr-v3-config:8888: registering service...
2018-01-04 15:54:39.421  INFO 74105 --- [           main] com.homecare.OperrConfigApplication      : Started OperrConfigApplication in 6.796 seconds (JVM running for 10.274)
2018-01-04 15:54:39.437  INFO 74105 --- [nfoReplicator-0] com.netflix.discovery.DiscoveryClient    : DiscoveryClient_OPERR-V3-CONFIG/192.168.1.55:operr-v3-config:8888 - registration status: 204
```
**Test the application**
- The eureka-client will take about a minute to register itself in the registry and to refresh its own list of registered instances from the registry
![](https://user-images.githubusercontent.com/1841367/34556165-d72a9f1c-f167-11e7-8ea5-f7d37bd11b7a.png)

- Visit the eureka-client in the browser: http://localhost:8761/eureka/apps/OPERR-V3-CONFIG

- Visit config server: http://localhost:8888/operr-v3-message/dev/
![](https://user-images.githubusercontent.com/1841367/34556261-402a8bee-f168-11e7-9c52-1b33ac0686a1.png)

### 4.4 Auth: Using SSO to validate the authentication of the logged in user

```
operr-v3-auth thuangiang$ mvn spring-boot:run
16:09:44.448 [main] INFO com.operr.OperrAuthApplication - Start auth application ...
2018-01-04 16:09:45.750 DEBUG 77125 --- [kground-preinit] org.jboss.logging                        : Logging Provider: org.jboss.logging.Slf4jLoggerProvider found via system property

   ____                         ____   ___                         _   _
  / __ \                       |___ \ / _ \                       | | | |
 | |  | |_ __   ___ _ __ _ __    __) | | | |  ______    __ _ _   _| |_| |__
 | |  | | '_ \ / _ \ '__| '__|  |__ <| | | | |______|  / _` | | | | __| '_ \
 | |__| | |_) |  __/ |  | |     ___) | |_| |          | (_| | |_| | |_| | | |
  \____/| .__/ \___|_|  |_|    |____(_)___/            \__,_|\__,_|\__|_| |_|
        | |
        |_|

2018-01-04 16:09:49.629  INFO 77125 --- [           main] com.operr.OperrAuthApplication           : The following profiles are active: dev
2018-01-04 16:09:53.321 DEBUG 77125 --- [           main] o.s.s.a.i.a.MethodSecurityInterceptor    : Validated configuration attributes
2018-01-04 16:09:54.353  INFO 77125 --- [           main] com.operr.OperrAuthApplication           : Started OperrAuthApplication in 9.807 seconds (JVM running for 13.196)

```
### 4.5 Gateway: API gateway that proxies all the micro-services
```
operr-v3-gateway thuangiang$ mvn spring-boot:run
[INFO] Scanning for projects...
16:11:12.366 [restartedMain] INFO com.operr.OperrGatewayApplication - Start gateway application ...
2018-01-04 16:11:13.407 DEBUG 77485 --- [kground-preinit] org.jboss.logging                        : Logging Provider: org.jboss.logging.Slf4jLoggerProvider found via system property

   ____                         ____   ___                         _                           
  / __ \                       |___ \ / _ \                       | |                          
 | |  | |_ __   ___ _ __ _ __    __) | | | |  ______    __ _  __ _| |_ _____      ____ _ _   _ 
 | |  | | '_ \ / _ \ '__| '__|  |__ <| | | | |______|  / _` |/ _` | __/ _ \ \ /\ / / _` | | | |
 | |__| | |_) |  __/ |  | |     ___) | |_| |          | (_| | (_| | ||  __/\ V  V / (_| | |_| |
  \____/| .__/ \___|_|  |_|    |____(_)___/            \__, |\__,_|\__\___| \_/\_/ \__,_|\__, |
        | |                                             __/ |                             __/ |
        |_|                                            |___/                             |___/ 

2018-01-04 16:11:18.761  INFO 77485 --- [  restartedMain] com.operr.OperrGatewayApplication        : The following profiles are active: dev,swagger
2018-01-04 16:11:27.142  INFO 77485 --- [nfoReplicator-0] com.netflix.discovery.DiscoveryClient    : DiscoveryClient_OPERR-V3-GATEWAY/192.168.1.55:operr-v3-gateway:8080 - registration status: 204
2018-01-04 16:11:27.390  INFO 77485 --- [  restartedMain] com.operr.OperrGatewayApplication        : Started OperrGatewayApplication in 15.008 seconds (JVM running for 15.682)
2018-01-04 16:11:27.392  INFO 77485 --- [  restartedMain] com.operr.OperrGatewayApplication        : 
----------------------------------------------------------
	Application 'operr-v3-gateway' is running! Access URLs:
	Local: 		http://localhost:8080
	External: 	http://192.168.1.55:8080
	Profile(s): 	[dev, swagger]
----------------------------------------------------------
```

**Test the application**

Gateway will start with port 8080, access http://localhost:8080/swagger-ui.html to check the result.

![](https://user-images.githubusercontent.com/1841367/34556737-2f90de94-f16a-11e7-85f7-73b95911678c.png)

### (Optional) 4.6 Start base service (operr-v3-base)
```
operr-v3-base thuangiang$ mvn spring-boot:run
[INFO] Scanning for projects...
16:16:27.615 [main] INFO com.operr.OperrBaseApplication - Start base application ...
2018-01-04 16:16:29.403 DEBUG [operr-v3-base,,,] 78486 --- [kground-preinit] org.jboss.logging                        : Logging Provider: org.jboss.logging.Slf4jLoggerProvider found via system property

   ____                         ____   ___             _                    
  / __ \                       |___ \ / _ \           | |                   
 | |  | |_ __   ___ _ __ _ __    __) | | | |  ______  | |__   __ _ ___  ___ 
 | |  | | '_ \ / _ \ '__| '__|  |__ <| | | | |______| | '_ \ / _` / __|/ _ \
 | |__| | |_) |  __/ |  | |     ___) | |_| |          | |_) | (_| \__ \  __/
  \____/| .__/ \___|_|  |_|    |____(_)___/           |_.__/ \__,_|___/\___|
        | |                                                                 
        |_|                                                                 

2018-01-04 16:17:24.359  INFO [operr-v3-base,,,] 78486 --- [           main] com.operr.OperrBaseApplication           : Started OperrBaseApplication in 56.631 seconds (JVM running for 65.639)
```

### 5. How to change the config?
- Step 1: Clone https://github.com/CACSPC/operr-v3-configure.git, you can find all available config for operr-v3-*

- Step 2: Open ```application.yml``` in operr-v3-config, update spring.cloud.config.server.git.uri point to ```operr-v3-configure```

```
spring:
    application:
        name: operr-v3-config
    profiles:
        active: dev
    cloud:
        config:
            server:
                git:
                    uri: /Volumes/Working/CNMH/2017/operr/operr-v3-workspace/operr-v3-configure
```

