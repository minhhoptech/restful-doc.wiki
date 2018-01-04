!!For new developer: Understanding the project structure, you should review the ticket first https://github.com/CACSPC/operr-v3-core/issues/281

How to start the project locally:
1. Checkout code: 
The following repos required to run application locally.

- `git clone https://github.com/CACSPC/operr-v3-discovery.git`
- `git clone https://github.com/CACSPC/operr-v3-config.git`
- `git clone https://github.com/CACSPC/operr-v3-auth.git`
- `git clone https://github.com/CACSPC/operr-v3-gateway.git`

Optional: checkout other services

`git clone https://github.com/CACSPC/operr-v3-<service>.git`

service: base,core,driver,message,customer, ...

2. Configuring IntelliJ IDEA:

3. Sequence start services
3.1 Discovery Service: Eureka server
3.2 Config Server: setup external configuration
3.4 Auth: Using SSO to validate the authentication of the logged in user
3.5 Gateway: API gateway that proxies all the micro-services

