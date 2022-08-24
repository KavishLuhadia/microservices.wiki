MONOLITH PROBLEMS
SINGLE COCE BASE OR MULTIPE CODE BASE DEPLOYED AS ONE ENTITY
DEPLOYED ON ONE SERVER, SCALE AT SINGLE ENTITY

CREATING MCROSERVICES AND HAVING THEM COMMUNICATE ==> SO AS TO BUILD A COHESIVE SYSTEM

SO MANY TECHNOLOGIES - 
LOTS OF TECHNOLOGY - SPRING CLOUD - ONE WAY TO CREATE MICROSERVICES
LOTS OF PATTERNS - MAKE THIS TECHNOLOGY WORK IN A OPTIMAL WAY
INTERDEPENDENT CONCEPTS-
WHY ? SCALABLITY (ALL INSTANCES SHOULD WORK FINE), MODULARIBLITY (MAKE SURE RELEASE PROCESS WORK FINE)

BENEFITS OF MICROSERVICES
MAKE PROBLEM GENERIC LIKE LOAD BALANCING IS A COMMON PROBLEM- THE PROBLEMS ARE COMMON AND FOR COMMON PROBLEM WE HAVE FRAMEWORK/TECHNOLOGY AVAILABLE - PROVEN PATTERN, PROVEN TECHNOLOGY

PATTERN -> MAKE MICROSERVICES WORK WELL TOGETHER -- SERVICE DISCOVERY
TECHNOLOGIES -> LIBRARIES AND FRAMEWORK TO SOLVE COMMON PROBLEM  -- EUREKA

100 DEVELOPERS ARE GOING TO RUN INTO PROBLEM OF SERVICE DISCOVERY SO LETS CREATE TECHNOLOGY CALLED EUREKA

MICROSERVICES VS WEBSERVICES (SERVICE ORIENTED ARCH.)
IP LOCATOR SERVICE -- DONT KNOW WHERE IT IS GOING TO USE, WHICH APPLICATION IS GOING TO USE IT, EXPLICIT CONTRACT AS WE DONT KNOW WHO ID GOING TO USE IT 
THERE ARE SERVICE BUSES AS WE DONT KNOW WHAT CAN BREAK (LOAD BALANCING, ROUTING ETC.)
MICROSERVICES - CAN BE REUSED BUT NOT A REQUIREMENT, WE KNOW WHICH APPLICATION IS GOING TO USE IT, WE CAN BE LESS STRICT WITH CONTRACT

@BEAN
Annotate methods with @bean annotation. Spring going to call it only once. Return type of method matters. for example there will be only one rest template instance that gets created. The method should be a part of class which is in classpath.
(Annotated with @Component etc). And then we can inject it via Autowired.

Bean is the producer 
Autowire is the consumer

Should return object not list from API - Lets say we need to enhance the object it is not going to break. lets say we need to add the user full name, when the enhancement is not the particualt object in array but it is global then it is going to break the contract
Just to ensure API is backward compatiable

Rest Template is Thread safe.

restTmplate.getForObject(uri, List.class) ==> cant do it as list will be generic List<Rating> say. We need to use ParameterizedTypeRefernce<List<Rating>> and then we need to create instance



 
 SPRING BOOT MICROSERVICES CONFIGURATION ==> WHAT AND WHY ? REQUIRED FOR ANY DECENT SIZE PROD APPLICATION LIKE DB CONNECTION STRING ..THEY ARE NOT PART OF BUSINESS LOGIC ... NEEDS TO BE EXTERNALIZED.. DONT n ODE IT IN CODE.
 MOVE THEM TO SOME CONFIG FILE. SO THAT THEY CAN BE EASILY CHANGABLE WITHOUT CHANGING THE CODE
 
 ==> CREDENTIALS
 ==> DB CONNECTION STRING
`==> FEATURE FLAG - ROLE OUT A FEATURE AT A PARTICUALAR TIME OR TO SOME USERS ONLY.
`==> BUSINESS LOGIC CONFIG PARAM -- DISCOUNT OF 15%, BASED ON USERS REACTION IT CAN BE 20% -- RARELY USED
 ==> SCENARIO TESTING -- A/B Testing , gradually increase the traffic from 10% to 20%
 ==> FOR SPRING BOOT CONFIGURATION -- PORT PARAM, HYSTRIX, NO. OF CONNCURREANT CONNECTION, TIMEOUT
 
 CONFIG CHNAGES SHOULDNOT REQUIRED ALL THE CEREMONY TO GO TO PROD LIKE BUILD/ TESTING . IT SHOULD BE FAST AND REAL TIME.
 NOW FOR CONFIGURATION PEOPLE USE YML,JSON AND PROPERTIES FILE.
 
 WITH MICROSERVICES WE HAVE MULTIPLE APPLICATION TALK TO EACH OTHER AND WE CAN HAVE MULTIPLE INSTANCES OF SAME APPLICATION THATS WHY WE NEED ->
 1. CONFIG SHOULD BE EXTERNALIZED
 2. ENVIRONMENT SPECIFIC (EX. DB CONNECTION STRING DEV.QA)
 3. CONSISTENT (10 DIFF COPY AND 9 LOOK AT ONE PROPERTY AND OTHER LOOK AT DIFF PROPERTY..WE DONT WANT IT)
 4. REAL TIME MANAGEMENT - INCREASES NUMBER OF CONCURRENT THRAD, WE DONT WANT TO STOP THE SERVER, WE WANT CHANGE TO HAPPEN REAL TIME.
 5. VERSION HISTORY - GOOD THING ABOUT CHECKING PROPERTY FILE IN SOURCE CODE IS VERSIONING ..WHEN WE GO FOR EXTERNALIZING THE PROPERTY FILE WE LOST THIS CAPABLITY .. WE DONT WANT TO LOSSE THE VERSION HISTORY.
 
 ${<PROPERTY>} -- READ FROM PROPERTY FILE, WE WILL USE ANNOTATION @VALUE, WE CAN USE THIS IN PROPERTY FILE ALSO EX -- > APP.NAME = SPRING-BOOT-KAVISH, APP.DESC-- WELCOME TO ${APP.NAME} 
 
 how to externalize -> 1. we can have application.properties at the same path as that of jar file and then we can run java -jar <jarfilename> 
					   2. we can override  external property file value also by specifying command line argument java -jar <jarfilename> --app.nanme=linux
					    we can also acess syste properties via @value annotation
 
 1.
 @Value -- to get value from property file.
 @Value("${myName}") == look at property file
  1. @Value("myName") ==> this will assign the value to the member variable - without $ and curly braces
 2.
 default value to variable @Value("{myName : default value}")

3. 
 List of values to be used in code (for list)
 
 application.properties = hello,world,there
 @Value("{my.list.value}")
 List<String> dummyList;  ==> spring container initialize the list
 
 4. Key Value Pair (For MAP)
 
 application.properties dbValues={connectionString:'',userName:'',password: ''}
 @Value("#{dbValues}") ==> # will make it as spring expression, that needs to be evaluated
 private Map<String,String> conectiuoDB;
 
 To run from differentr file apart from appliation.properties
 java -jar {jar-file-name}.jar 
--spring.config.location=file:///C:/{file-path}/{file-name}.properties

 
 @ConfigurationProperties - to pull group of properties from properties file. ==> get to group value together,
 ex db.host = ....
	db.user
	db.PASSWORD
	db.port
 
 @Configuration -- also annotate class like this so that spring will consider it as bean
 Create POJO say DBDetails and @ConfigurationProperties("db")== lookup alll properties from property file strating from prefix db and lookup the class properties and inject the values hsving same variable name. 
 We also get type safety in configuration for ex. we have port as int in class and we specify port=foo in property file then it will get error out.
 
 @Autowired
 DBDetails dbDetails;
 
 
 	<dependency>
    		<groupId>org.springframework.boot</groupId>
    		<artifactId>spring-boot-starter-actuator</artifactId>
		</dependency>
		
		Exposes management endpoint at http://localhost:8089/actuator/configprops  where spring exposes all the existing properties and the properties we have configured. We can ovveride any of them.

YML
		
		yml has suupport for data types, we dont have to put quotes like "", if the value is string it will consider the parameter as string, if we need the property to be string use quotes "
 yml supports nesting.

Spring Profiles ==> for env specific configuration
		
		- Manual Management across different env
		consider profile as preset of configuration values put togther in a group and form a profile.
		
		By default - default profile is always active
		put this in application.yml ==> spring.profile.active: test as default will always active and create a new file application-<profile>.yml (application-test)
		
		application.yml.... application-test.yml ==> application-test-qa1.yml
		then we can use profile as command line argument while running jar  java -jar <jarfilename> spring.profiles.active=test
		
		USE CAREFULLY -- TOO MANY VARIATION OF BUSINESS LOGIC
		@Profile("dev") ==> chossing bean based on profile, this bean will get intiatined
		piublic class {}
		
		@Profile("prod") ==> chossing bean based on profile
		piublic class {}
		
		
Using env object

@Value help us inject the value but we arent looking up value from property files. We can use environment object to look up properties from file WE GET api access to the properties. for eg. env.getProperty("app.name") or env.toString(); env.getProfile

How it does it ? env type extends propertyresolver, 

Bad idea to lookup profiles and properties? because it affects testablity if env profile is test do this else do that. Value injection is correct way to do 


Spring cloud config server ?  ==> maintains consistency
Consistency is important in microservices. we want all instances of  microservices refer to same values. Take the config out and all the microservices will talk to same source of truth. We are looking at config as microservice.
basically config as a service. example apache zookeper, etcd, hashicorp consul, spring cloud config server.

Where does config service store the data ? in db yes we can but we can do better.  how about in the source code but then we make a change , it needs a redeploy. we want the changes to happen be done w/o build ..here is the model that spring  clooud config server uses -- spring cloud can talk to many data sources, it can talk to git repo also. it can directly lookup value of properties in file sitting in a git repo. so we chackin  the changes in repo and spring cloud config sever can read the repo. because repo is just a config file we dont need to build and test anything.
Add the dependency
		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-config-server</artifactId>
		</dependency>



to create local git repo
create a directory fro git bash 
go to that directory ==> vi application.yml ..add the entries
save the file :wq

git init ==> initialize local git repo
git add. -- add the untracked files
git commit -m 'add the config files'
git status
if we want to provide git url (which is most of the cases)
we need to provide below in appliation.properties
spring.cloud.config.server.git.uri=https://github.com/spring-cloud-samples/config-repo




For local windows/linux (file system) we need to use below property in application 

If you want to use file system as a backend, simply try this settings:

spring.profiles.active=native
spring.cloud.config.server.native.searchLocations: file:///full/path/to/resources

But what if we want to change something for ex we want every microservice will have different server.port -->we want diff config for diff microservice
convention to do that is creating <microservice-name>.yml for microservice specific configuration 



to access spring cloud config server
localhost:8888/<filenamwithoutextension>/<profile>
eg. localhost:8888/application/profile


Spring Cloud config client
We need to connect to config server now 
Add the dependency 	<dependency>
    		<groupId>org.springframework.cloud</groupId>
    		<artifactId>spring-cloud-starter-config</artifactId>
		</dependency>
		
		
Dynamic loading for properties
We can make changes to property file and since config server is always listnening to git server ..it will always be updated. That is config server only job.
But what about client ?? It will not get updated automatically and it is by design as it is resource intensive and it is not often when we update the property files atleast not every second. 

Spring actuator provides a hook that we can call to update the configuration in microservice..
1. hey microservice there is an update in the config ..go and fetch the updated config ..
2. We need to mark the beans as spring beans. @RefreshScope needed. 
when we update the property file in git and fire that hook then it will take the updates from git repo and update the spring beans. It wont update all the spring beans... it will update only beans annoted with @RefreshScope  

If we have actuator dependency in the client and fire a POST request to /actuator/health ..	it will do the update on all the beans marked with refreshed scope	


Microservices config best practices:-

1. How likely will it be changed and it is specfic to microservice , if require change it is likely that we need deployment => property file and not in config server.  		
2. Specific to microservice but will be changed often - config server.  not 100 differnet property meant to be changed at runtime. this is an implicit understanding
3. There are few properties which are env specifix like path and sysem variable (especially in case of deploying to cloud provider) - it is good to provide aliases example {host.port} == it is a system var and will be changed provider to provider. So good way to do this is using ==> env.port = {host.port}	and use this alias. This helps There is only one place where we need to update the property value. 	We also need to use intelligent defaults as when we take the code out and want to run on local machine then not everyone needs to set the  system variables. {host.port : 8080}

4. How about security ? 2 way to achieve 

Spring security is used to secure the spring cloud config server. But what about git ? the sensitive info will be stored in plain in git ? we need to save the encryped value in git repo and spring cloud server will decrypt it. 
this is the job og spring cloud config server it has the ability to encrypt and decrypt keys. stored as {cipher} and sprig cloud see this {cipher} and decrypt it. It works with JCE -> JAVA CRYPTOGRAPHY EXTENSION. SO TH SERVER IN WHICH SPRING CLOUD APP RUN IT NEEDS ACCESS TO THIS EXTENSION.		
we can also use symmetric and asymmetric key(via public and public certicates) for encryption

Symmetric (shared) key Mechanism
We should add encrypt.key = some key value in application.properties/yml file. This is must to enable encryption feature in spring-cloud-config
Use one of the strong generated keys
encrypt.key=foM}kcGHmxB7[C9
Once you have added the encryption key to a application.properties file of your Spring Cloud Config server, run the server. To encrypt a property send HTTP POST request to a /encrypt URL endpoint. Below is an example of CURL localhost:8888/encrypt 
localhost:8888/decrypt

For asymmetric
#encrypt.key-store.location: "classpath:ssl_keystore.jks"
#encrypt.key-store.password: Web@dmin@jks
#encrypt.key-store.alias: a5dvap1023


Read the 12factorapp website for more info on microservice

Logging in Spring Boot app

why we need logging ..we dont want system.out.println because logging gives you 
1. configuable 
2. logging levels
3. log destinations
Spring boot uses SLF4J as interface
Logger log = LoggerFactory.getLogger(ABC.class);

under the hood it uses logback for doing the actual logging.
By default log level is info but we can change it to anything we want.
Logging.level.root
logging.level.<package-name>=TRACE

ONE MORE THING THAT WE CAN SO IS WE CAN REMOVE THE LOGGING PROPERTIES  FROM APPLICATION.PROPERTIES AS WE DONT WANT TO PUT A LOT OF THINGS THERE AND WE CAN SPECIFY LOGBACK.XML OR LOGBACK-SPRING.XML IN THE CLASSPATH
ans spring boot will look at up. \\we dont want to specify lots of things in xml file as xml is verbose ..what we can do is use as a shortcut is to <include > loback/base.xml property in logback.xml and  then specify only what we need  

ZUUL (API Gateway) -> JVM Based router and server side load balancer. JVM based router -> we have multiple microservices, based om url pattern request will go to corresponding microservice
Instrad of letting UI know about all microservice details we provide them  unified proxy interface, that will fwd request to microservice based on url pattern.
ZZUL GATEWAY ALSO has prefilter/route-filter/post-filter/error-filter to trace request flow ..



How MICROSERVICES talk to each other
Lets take an example of monolithic appliation..consider order processing scenario
In monolithic we have differnet functions 
placeorder(), generateBill(), updateOrderTable(), notifyMerchant() ..It is simple

With MICROSERVICES it will be different
we have order processing service , then billing service, then notify service ..these communication happen va rest or rpc call.
we can have synchronous call and aysnch call.

Sync 
advantage 
1 Easy --
2 Realtime -- we know all the service are in the same state...like we know when we return the response from order service that billing and merchnat services are completed. We also get to know the error in real time if there is any

disadvantage
1 Service availabliy -- we are always dependent on  ms2 to be available.
2 response time -- since it is sync call we need to wait for all the services to compete before returning response.

How can we implement async ..suppose we have a microservice that client will call and other microservice depends upon the value updated in the database
of that microservice... we cant have a shared database as every microservice will have its own database. 
we can have a shared queue where ms1 will place the message and other ms's will read the messages and they will do whatever they want to do after that.
In this case even when ms2 is down ..ms1 and other service will coninue to work adn when ms2 comes bak up it will read all te message from queue and do its processing.
  
Async 
Advantages
1 decoupled services
2 faster apis -- as we dont need to dpend upon other services
3 no need for service discovery -- ms1 will only need to know the queue address.
4 works evenwhen service is down

Disadvantages
1 complex design - as extra system (queue) is involved. We also need to consider scaling the queue as it can be a single point of failure or it can be overloaded at times.
2 process latency - if the service is overloaded then it will take sometime to it to read the msgs from queue and we dont know when it will read it ..it mght not be real time.
3 monitoring costs -- we need to monitor all the communication happening through queue.


Monolith --every service packed  in it ..it has everything that the application needs.
advantages
1. simple to deploy
2. simple to develop
3. simple to scale -- add one more server and put the same package. keep adding servers.

disadvantage
1. technology dependency
2.engineering focus -- there is one team working on order processing..they cant work on their own
3. Scaling data layer - adding read replica is still possible but write replica is still a problem
4. Overloaded VM/Containers -- application will take time to be up ..some thake 15 mins
5. CI/CD tests, builds (will take time) and conflicts in repo -
6.understaing of code to new developer is difficult


Functional decomposiion
breaking down system into smaller modular services.
for ecommerce app we can divide like below :-

search, 
ratings and reviews
users
payments and billing
shipping
notification

Above services will interact with each-other to form a cohesive application
very service will have its own database. for search we can use elastic search, for rating we can use nosql, for others we can use RDBMS
LOAD is distributed among database.

advantages of microservice
1. scaling is easier--smaller code base ..it will deploy fast..we can chose which service to scale instaed of whole application
2. deploy --
3. technology usage --
4. faster to develop, understand ..code base is small and we know what we are dealing with.... we wont accidently break other functionality
5. lossely coupled --payment not working ..it wont effect search service, review service etc..


disadvatges
1. interservice communicaion -- what if ther other service is slow or not working..for example payment service calling fraud detection service and it is not working  , we need to consider lots of use cases like circuit breaker etc..
2. distributed transactions -- in monolith we can commit the transactions or f there is error we can rollback the transaction but in microservice it is difficult as every service is using its own db. we need to consider 2 phase commit or saga --it is complicated
3. More resources - services are deployed individually
4. debugging issues -- earlier it was just about function call, but now we have rest calls we need to trace the calls. there are few tools like Jipkins, jaeger ..elk stack
5. Maintaing/Monitoring and deployment..we need to know about api gateway, distributed logging, tracing...  also we might end up with data duplication as every service has its wn db


So ther reason why we are doung this is High availablity. if our service has lots of requests then we need to take this risk.


scale cube

different strategies for scaling 
we can scale in 3 axis ..X,Y and Z axis
X-- Horizontal scaling -- add more server and deploy service
Y -- functional decomposition --we have already done that ... converting monolith to microservice. 
z -- data partiotioning -- IF THERE IS LOTS OF REQUESTS ON ONE SERVER THEN WE CAN SAY USERS WITH NAME [A-J] /USER ID RANGE WILL BE SERVED IN SERVER 1 AND REST ARE SERVED BY OTHER SERVERS

THERE IS VERTICAL SCALING AS WELL BUT THERE IS LIMIT TO IT.

ZUUL replaced by spring cloud gateway

Using Predicates Spring Cloud Gateway determines which route should get called. Once decided the request is the routed to the intended microservice. Before routing this request we can apply some filters to the request. These filters are known as pre filters. After applying the filters the intended micoservice call is made and the response is returned back to the Spring Cloud Gateway which returns this response back to the caller. Before returning the response we can again apply some filters to this response. Such filters are called post filters.


As specified in the Spring Cloud Gateway Documentation, Spring Cloud provides a number of built in filters. Also we can create our own custom filter to suit our business requirement. In this tutorial we will be looking at the various Filters that can be used with Spring Cloud Gateway. 

Implementing Spring Cloud Gateway Filters
Spring Cloud Gateway filters can be classified as
Spring Cloud Gateway Pre Filters
Spring Cloud Gateway Post Filters

Spring Cloud Filters can be implemented in following two ways-
Spring Cloud Gateway Filters using Java Configuration
Spring Cloud Gateway Filters using Property Configuration


@Bean
	public RouteLocator gatewayRoutes(RouteLocatorBuilder builder) {
		return builder.routes()
				.route(r -> r.path("/employee/**")
				//Pre and Post Filters provided by Spring Cloud Gateway
						.filters(f -> f.addRequestHeader("first-request", "first-request-header")
								.addResponseHeader("first-response", "first-response-header"))
						.uri("http://localhost:8081/")
						.id("employeeModule"))

				.route(r -> r.path("/consumer/**")
				//Pre and Post Filters provided by Spring Cloud Gateway
						.filters(f -> f.addRequestHeader("second-request", "second-request-header")
								.addResponseHeader("second-response", "second-response-header"))
						.uri("http://localhost:8082/")
						.id("consumerModule"))
				.build();
	}
	
	
	using yml file 
	spring:
  cloud:
    gateway:
      routes:
      - id: employeeModule
        uri: http://localhost:8081/
        predicates:
        - Path=/employee/**
        filters:
        - AddRequestHeader=first-request, first-request-header
        - AddResponseHeader=first-response, first-response-header
      - id: consumerModule
        uri: http://localhost:8082/
        predicates:
        - Path=/consumer/**
        filters:
        - AddRequestHeader=second-request, second-request-header
        - AddResponseHeader=second-response, second-response-header
		
		Spring Cloud DiscoveryClient Support
Spring Cloud Gateway can be easily integrated with Service Discovery and Registry libraries, such as Eureka Server and Consul:

@Configuration
@EnableDiscoveryClient
public class GatewayDiscoveryConfiguration {
 
    @Bean
    public DiscoveryClientRouteDefinitionLocator 
      discoveryClientRouteLocator(DiscoveryClient discoveryClient) {
 
        return new DiscoveryClientRouteDefinitionLocator(discoveryClient);
    }
}
 Monitoring
Spring Cloud Gateway makes use of the Actuator API, a well-known Spring-Boot library that provides several out-of-the-box services for monitoring the application.

Once the Actuator API is installed and configured, the gateway monitoring features can be visualized by accessing /gateway/ endpoint.

Let us write a simple configuration for the Gateway for our Restaurant and Customer service.

spring:
   application:
      name: restaurant-gateway-service
   cloud:
      gateway:
      discovery:
         locator:
            enabled: true
      routes:
         - id: customers
            uri: lb://customer-service
            predicates:
            - Path=/customer/**
         - id: restaurants
            uri: lb://restaurant-service
            predicates:
            - Path=/restaurant/**
server:
   port: ${app_port}
eureka:
   client:
      serviceURL:
         defaultZone: http://localhost:8900/eureka
Points to note about the above configuration −

We have enabled the discovery.locator to ensure that the gateway can read from the Eureka server.

We have used Path predicated here to route the request. What this means is that any request which begins with /customer would be routed to Customer Service and for /restaurant, we will forward that request to Restaurant Service.
LB is for loadbanced

Now let us setup other services prior to the Gateway service −

Start the Eureka Server

Start the Customer Service

Start the Restaurant Service


API GATEWAY

/home                                     /mycart/get, /mycard/add ==> authentication
/products  								  /product/add ==> authorization

we also need SSL to be enabled and we need to rotate it every 30 days or so.
we want to separate out these thigs whch are not business ogic related into a separate componient and ot is called API GATEWAY
API gateway-- entry point of webapplication

Feature 1 ==authenticate,authorization,ssl termination,ddos protection
Feature 2 - Routing
/mycart will go to ms1
/product will go to ms2

Feature 3
Caching static content
cached response


lets say our app become popular and below are the microservices it has to provide various features to users
Personalized recommendation to uses, trending products, discout offers static files
We can have user call 4 ms to render home page, instaed client will send a single call and api gateway will act as adapter and will send requests to all ms and consolidate the response and send back to client. also since there is one service which is having static files then we can decommission that ms and api gatewa will strore the static files.  lelts say trending product is refreshed every one hr then api gateway has a feature called response cache whiech will cache the response ..we will give it a url and hreshold to call the api again after an hr.

Feature 4
Lod balancing
A/B testing
canaru releases


/mobile ==> route to fast service low quality
/desktop ==> high qualilty

also it has feature of load balancer, wher it can oute request to multiple copies ofsevice

Feature 5

/product -- HTTP2 ...LETS SAY CLIENT USES HTTP2 BUT OR BACKED SERVICES ARE NOT COMPATAIBLE THE API GATEWAY AN TAKE THE RESPONSIBLIY TO CONVERT NEW PROTOCOL TO OLD PROTOCOL

fEATURE 6 => MONITORING, BILLING
mONITORING SINCE ALL THE REQUEST PASSING THRU SAME API GATEWAy

Drawbacks of API gateway

Like every coin has two sides API gateway is no exception.It has some drawbacks as it adds additional hop in calls to service which might degrade performance. Also with a lot happening at the gateway it can be a single point of failure.Managing and adding routes can also be an overhead. Thus to implement a gateway or not, should be considered weighing all pros and cons.


It is built on Spring Framework 5, Project Reactor and Spring Boot 2.0. It is different form Zuul(another popular api gateway service) because Zuul is built on servlet 2.5 (works with 3.x), using blocking APIs. It doesn't support any long lived connections, like websockets.

Spring Cloud Gateway provides a library for building API gateways on top of Spring and Java. It provides a flexible way of routing requests based on a number of criteria, as well as focuses on cross-cutting concerns such as security, resiliency, and monitoring.

Why Is It Important?
An API gateway can help simplify the communication between a client and a service, whether that be between a user’s web browser and a server miles away, or between a frontend application and the backend services that it relies on.

Consider a scenario in which you have a web application that relies on three backend services. As each of those services are updated, experience instability, or have the network between them become unstable, your web application will need to know where all three services are and what to do if those services move or go down.

An API gateway allows you to implement the complexity separately from the client, moving that responsibility from user side to server side. All the client needs to know is how to talk to the gateway. It doesn’t matter if the backend services move, go offline, or become unstable so long as the gateway knows how to handle these situations.

As luck would have it, Spring Cloud Gateway benefits from the entirety of the Spring ecosystem. Even better, the Spring ecosystem has done a lot of work to handle this sort of complexity. From security to stability to monitoring, the Spring ecosystem can do a lot for you and your API gateway.

How Does It Work?
Spring Cloud Gateway is a library for building an API gateway, so it looks like any another Spring Boot application. If you’re a Spring developer, you’ll find it’s very easy to get started with Spring Cloud Gateway with just a few lines of code.

Spring Cloud Gateway is intended to sit between a requester and a resource that’s being requested, where it intercepts, analyzes, and modifies every request. That means you can route requests based on their context. Did a developer include a header indicating an API version? We can route that request to the appropriately versioned backend. Does the request require sticky sessions? The gateway can keep track of each user’s session, even if your backend can’t.

Since every request is going through your gateway, you get a few extras on top of simple routing. In fact, since your gateway is just another Spring Boot application, you have access to the entire Spring ecosystem.

Spring Cloud allows developers to implement things such as distributed configuration, service registration, load balancing, the circuit breaker pattern, and more. It provides these tools to implement many common patterns in distributed systems.

Spring Cloud Security allows you to lock down access to your backend services. Since all requests are going through your gateway, that security propagates to all of your services that are sitting behind that gateway. For example, you can enable single sign-on (SSO) with your gateway and then control which role each route requires a user to have. This can be as granular as it needs to be, including requiring different roles for different scenarios such as GET vs POST requests, different paths, or even different parameters within the request itself.

Spring Boot Actuator allows developers to easily emit metrics to their monitoring platform of choice. Out of the box, Spring ships with a variety of actuators that you can use to monitor any Java application. Additionally, it’s easy to create your own metrics to keep an eye on specific cases as needed. For example, you could record each time a route is hit to see trends over time, or measure the latency of each request.


SERVIEC DISCOVERY -- SERVICES DISCOVER THE TARGET..THATS HOW THEY KNOW WHOM TO TALK TO
WHY HARD CODED URL ARE BAD
1.CHANGES REQUIRE CODE CHABGE
2. DYNAMIC URL IN CLOUD
3. LOAD BALANCING
4.MULTIPLE ENVIRONMENT -> IN QA AND PROD URL ARE DIFFRENT


WE WILL PROVIDE AN ABSTRACTION LAYER --SAY DISCOVERY SERVER ..WHERE ALL THE SERVICES REGISTER THEMSELF. NOW WHEVER NEEDS IT AND TELLS WHAT SERVICE IT NEEDS ..DISCOVERY SERVER PROVIDES THE ADDRESS (LIKE A PHONE BOOK)

DISADVANTAGE -- LITTLE BIT CHATTY -- EXTRA HOP.

CLIENT SIDE DISCORY --ALL THE WORK DONE BY CLIENT SIDE TO LOCATE THE SERVER
SERVER SIDE DISCIVERY -(THIS IS NOT DISCOVERY SERVER ACTUALLY AS IT IS NOT DISCOVERY ANYTHING ..) CLIENT SAYS TELLS SERVICE 2 ..THIS IS MY MESSAGE..AND DISCOVERY SERVER DOES THE WORK. ADVANTAGE NO EXTRA HOP.


SPRING CLOUD USES -- CLIENT SIDE Discovery

TECHNOLOGY -- EUREKA


EUREKA CLIENT -- EUREKA SERVER -- CLIENT (END SERVICES)

START EUREKA SERVER
HAVE MS REGISTER TO SERVER USING CLIENT
HAVE MS LOCATE THE SERVER USING CLIENT


to consume eureka services va service discovery 
call the service discovery everytime
@loadbalanced --for resttemplate in a load balanced way

for load balancing client(rest template ) will  do load balancing.it gets 2 instances of service and do lado balance in round robin way.


we call service like this http://COMMERCIALCARDWS/fv/getCardDetails

@Autowired
DiscoveryClient ds ==>ds.getInstances and we can give sevice name to get all the instances of service and do load balancing in our n way, if we know what we are doing.

eureka client ping the server (heart beats) to say i am still alive and eureka server has functionality that ensure if it doesnt receive ping in sometime it is going to end the connection.

how eureka client discover eureka server-- they bydefault look at port 8761 and regster themselves.

#we can have multiple instances of eureka server .. so that if one server gonna fail other sevrer will still be running
#so every server also acts as a client.
#here we are telling server to stop behaving as a client
#dont fetch registry as it only has registry ..it is the only server
eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false



what if eureka server goes down ?
 cache come into place automatically managed by rest template.
 
 
  hysterix is used when something errors out  not for communication.


Fault tolerance and resilence

What is fault
howmuch a system tolerate a single fault

Resilence
 
how many fault a system can tolerate.

issues with ms
1. instance goes down -- solution --create multiple instances
2. instance slow ?  if a service is slow then it can potentially slow down other services also (even if they are unrelated) ,, as all the threads can get exhausted. we cant create infinite number of threads as it can creash the system as we wont remain the hardware resources.

how to solve the problem --Increase thread pool ? bigger servers ? if a web app is slow ..user click refresh imagine 100 of users clicking refresh then number of threads will multiply and things can quickly go downhill.

solution - timeout. but will it solve all the problems ? It partly solve the issue.
lets say timeout os of 3 sec, what if number of request are coming fast lets say request coming per second then that means thread still exist on webserver and we run out of resources.

solution --circuit breaker ... lets not send req to problemtic service and give it time to recover. and check once in a while if things are ok with that service.

-- detect something wrong
-- take temp steps to avoid the situation going worse
-- deactivate the problemtic componient so that it doesnt effect the downstream system


especially  used when one service is calling 2 services,,, so that slowness in once service dont slow down other service.

we need to add a fallback in the calling ms ..so that we can return some resonse to user.

wht is the trigger for circuit to break ? it shd be smart enough to cater lots of scenarions for example last 3 request failed ..sshould i break the circuit ? but what f there are alternate success and failure ? 


circuit breaker parameters
-- last n request to consider for decision 
-- how many of those n requests are failing
-- timeout duration --when we will consider something is timeout
-- when does circuit get back to normal 

what to do when circuit tripped ? use fallback

throw an error ? 
return a fallback default response ? --hardcoded response ..
save previous responses in cache and use when possible

why circuit breaker 
--fail fast  
--fallback functionality
--automatic recovery

imagine gazillion ms calling gazillion ms and anyone of it can fail ..then this means every ms needs to handle gazillion errors and it is not  good palce to be in ..so we shpuld avoid throwing error...fallback is still a happy path scenario.

ELK Stack..Centralized logging

Elastic Search -- NOSQL DB based on lucense search engine, which helps us to store logs.....Storing data
Logstash -  Log pipeline tool that inputs logs from various sources and export data to various targets...processing data
Kibana - Visualize application logs from UI ...visualizing data

to give our log file to logstash  we need to creae a logstash.conf file where we need to mention
 input { 
	file{ 
	path => "C:/Users/f9huanb/vscode_exp/logs/elk-stack.log"
	start_position => "beginning"
	} 
}
output {
  elasticsearch {
 hosts => ["localhost:9200"] 
 index => "microservicelog-%{+yyyy.MM.dd}"

}
  stdout { 
codec => rubydebug
}
}

and then we can run logstash like logstash.bat -f logstash.config

it will give data to elastic serevr runnning on port 9200. to see index we can localhost:9200/_cat/indices...we can also create custom index in kibana and hen we can see those here .

In the Kibana we need to inform where elastic search is running so we need to mention  localhost:9200 in kibana yml file also.


Sleuth and Zipkin ..
used for distributed tracing 

Order Service -> payment -> google pay -> bank servie --> user detail serice --> ntification service
if one service is down we can easily identify which service is down using hystrix dashboard. But if there are multiple instances of bank service running we need to identify which particular insance is down. we need to trace entire request flow. it will be difficult. we can make use of sleth and zipkin

sleth consist of 4 parts
service name, trace id, span id , export flag.

trace id --> unique id that remains same thoughout the microservice for particular req
span id --> unique per microservice


down loa zipkin server and run it ..it will start on port 9411. put the  starter dependencyin pom.xml for sleuth and zipkin.
thats it we can see the entire flow.

=====================MS Arch==========

may be some application cant be migrated as they dont want latency ,,latency because of distributed env.
design time coupling ---it should be loosely coupled... modularity and encapsulation.
anti-pattern ==> shared library and every ms needs same version of that library.

service a --> service b --> service c ==> high latency and also risk of lower availablity ---if one breaks

application shd be large/complex, team is large ..application critical to business. raplidly interative (devops ci/cd)

hardest problem with ms 

1. services are lossely coupled (create service boundary)
2. each table in database should be assessible by one ms only. if we have shared table then design time coupling ,...defeat purpose of ms arch.
3. splitting code ..splitting database.
4. differnet database server ...is preferred (got away from infrastructure coupling) ..
5. Transaction management issue --- solving distributed data managememt problem ...  2 phase commit (command cant succeed unless all the parcipants are available)... saga pattern (sequence of local transaction that are corrdinated by exchange of messages)..

event sourcing (mannage shared data ?).. each service persisting entiy into db using event sourcing as a series of event... in order to implement saga (series of local trans. coordinated thru exchange of messages) ..a service needs to be able to updte the db ..create a order and publish the order ..event sourcing help us do that.
problems with event sourcing --> radically different way to structure databse. entities arent queriable. 
istead of using event sourcing to publish the event when databse changes we can use transaction outbox pattern.(we can use JPA)


