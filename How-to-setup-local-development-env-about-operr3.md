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

## 3. Sequence to start application

### 3.1 Discovery Service: Eureka server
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

### 3.2 Config Server: setup external configuration

### 3.4 Auth: Using SSO to validate the authentication of the logged in user

### 3.5 Gateway: API gateway that proxies all the micro-services

