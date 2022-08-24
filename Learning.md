How to use Spring WebClient to make synchronous call?



java.lang.IllegalStateException: block()/blockFirst()/blockLast() are blocking, which is not supported in thread reactor-http-epoll-2
    at reactor.core.publisher.BlockingSingleSubscriber.blockingGet(BlockingSingleSubscriber.java:83) ~[reactor-core-3.4.0.jar:3.4.0]
    Suppressed: reactor.core.publisher.FluxOnAssembly$OnAssemblyException: 
	
Because on the class path was only webflux the application started on Netty web server. The request in this configuration are handled on reactor-http-epoll-2 thread which is not instance of reactor.core.scheduler.NonBlocking. It caused IllegalStateException.	
	
	
	
	
	<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
The application now is started on Tomcat by default and where the thread on which request is handled http-nio-8081-exec-1 is instance of the NonBlocking.

================================================================================================================
In the spring jar package, I use new ClassPathResource(filename).getFile(), which throws the exception:

cannot be resolved to absolute file path because it does not reside in the file system: jar

But using new ClassPathResource(filename).getInputStream() will solve this problem. The reason is that the configuration file in the jar does not exist in the operating system's file tree,so must use getInputStream().
However, the resourceLoader.getResource("classpath:file.txt").getFile(); was causing this problem and sbk's comment:

That's it. A java.io.File represents a file on the file system, in a directory structure. The Jar is a java.io.File. But anything within that file is beyond the reach of java.io.File. As far as java is concerned, until it is uncompressed, a class in jar file is no different than a word in a word document.

helped me understand why to use getInputStream() instead. It works for me now!


Beyond Java 8

Execute from target folder
jdeps --class-path 'dependency/*' --jdk-internals -recursive .\Util.jar
jdeps --class-path 'dependency/*' --jdk-internals --multi-release 11 -recursive .\Util.jar

We need to use the plugin ..So as to get the details about dependencies also on what id dependent upon jdk internal APIS
 <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-dependency-plugin</artifactId>
        <version>3.3.0</version>
        <executions>
          <execution>
            <id>copy-dependencies</id>
            <phase>package</phase>
            <goals>
              <goal>copy-dependencies</goal>
            </goals>
			
			
			IBM Application Migration Toolkit can also be used.
			
			
			docker build -t <imagename>:1 .
			docker run -p 8080:8080 <image-name>:1 (mapping port to container )
			
			Spring configuration
			docker run -p 3000:3000 <image-name>:1 --server.port=3000
			
			
			
ThreadLocal

Example 1

1000 threads --> 1000 dateformat objects ==> not memory efficient, we can use executor service to create 10 threads and tsubmit 1000 tasks to them.
1000 threads --> 1 date format object -- not thread safe --sync issue--need to use lock --perf issue--need
thread local --each thread will have its own object, so 10 threds will have 10 date format object. 

Example 2

request --> service 1 --> service 2 --> service 3 -> service 4, we need to pass user details from service 1 till service 4.
One way to do this is we can create a user map where we can store the user details, but then it will create sync issues.
Other way to do is crate a thread local. now every time a thread call the theard local map it is going to return the result for that thread.

Learning -->
clean the request after work is done via threadlocal.remove
use local var to avoid thread local
let framework handle this for example spring has requestcontextholder,securitycontextholder etc
========================= De[endency Injection Spring =======================
Injection types
Although current documentation for spring framework (5.0.3) only defines two major types of injection, in reality there are three;

Constructor-based dependency injection
Setter-based dependency injection
Field-based dependency injection

Constructor-based dependency injection
In constructor-based dependency injection, the class constructor is annotated with @Autowired and includes a variable number of arguments with the objects to be injected.
The main advantage of constructor-based injection is that you can declare your injected fields final, as they will be initiated during class instantiation. This is convenient for required dependencies.


Setter-based dependency injection
In setter-based dependency injection, setter methods are annotated with @Autowired. Spring container will call these setter methods once the Bean is instantiated using a no-argument constructor or a no-argument static factory method in order to inject the Bean’s dependencies.

Field-based dependency injection
In field-based dependency injection, fields/properties are annotated with @Autowired. Spring container will set these fields once the class is instantiated.



Field-based dependency injection drawbacks
Disallows immutable field declaration
Field-based dependency injection won’t work on fields that are declared final/immutable as this fields must be instantiated at class instantiation. The only way to declare immutable dependencies is by using constructor-based dependency injection.

Eases single responsibility principle violation
As you know, in object-oriented computer programming, the SOLID acronym defines five design principles that will make your code understandable, flexible and maintainable.

The S in SOLID stands for single responsibility principle, meaning that a class should only be responsible for a single part of the functionality of the software application and all its services should be aligned narrowly with that responsibility.

With field-based dependency injection, it’s really easy to have lots of dependencies in your class and everything will look just fine. If constructor-based dependency injection is used instead, as more dependencies are added to your class, the constructor grows bigger and bigger and code starts to smell, sending clear signals that something is wrong.

Having a constructor with more than ten arguments is a clear sign that the class has too many collaborators and that maybe is a good time to start splitting the class into smaller and more maintainable pieces.

So although field-injection is not directly responsible for breaking the single responsibility principle it surely enough helps by hiding signals that otherwise would be really clear.

Tightly coupled with dependency injection container
The main reason to use field-based injection is to avoid the boilerplate code for getters and setters or creating constructors for your class. In the end, this means that the only way these fields can be set are by Spring container instantiating the class and injecting them using reflection, otherwise the fields will remain null and your class will be broken/useless.

The dependency injection design pattern separates the creation of class dependencies from the class itself transferring this responsibility to a class injector allowing the program design to be loosely coupled and to follow the Single responsibility and Dependency inversion principles (again SOLID). So in the end the decoupling achieved for the class by autowiring its fields is lost by getting coupled again with the class injector (in this case Spring) making the class useless outside of a Spring container.

This means that if you want to use your class outside the application container, for example for unit testing, you are forced to use a Spring container to instantiate your class as there is no other possible way (but reflection) to set the autowired fields.

Hidden dependencies
When using a dependency injection pattern, affected classes should clearly expose these dependencies using a public interface either by exposing the the required dependencies in the constructor or the optional ones using methods (setters). When using field-based dependency injection, the class is inherently hiding these dependencies to the outside world.

Conclusion
We’ve seen that field-based injection should be avoided whenever possible due to its many drawbacks however elegant it may seem. The recommended approach is then to use constructor-based and setter-based dependency injection. Constructor-based injection is recommended for required dependencies allowing them to be immutable and preventing them to be null. Setter-based injection is recommended for optional dependencies.


Transactions
2 firends want to purchase something from amazon ...they are using same account. they want to purchase at same time. 
lets say wallet has 100$ 
person A purchase 10$
person B purchase 10$

what will happen ? ..what will be the balance in wallet ? it should be 80$..it achieved because of transaction.  person A will lock the database row.
transaction is a unit of work that should happen as one (all or nothing)

withdraw(),deposit() ==> should happen as one unit. if they dont act as one unit then amount can be withdraw and of there is error while deposit then money is gone.
transaction should be atomic and isolated.


Bcoz of transaction feature we got 2 advantages
data consistency
reliable infrastructure ..recover from any potential error
isolation 

how transaction feature implemented==> write ahead lock

when we submit all the queries to database ..those queries will end up in WAL file (which has redo,undo,commit).and then it will be flushed to database. then lock will be there on all the table rows which needs update.



Optimistic and Pessimistic locks

pessimistic --> lock the row
optimistic --> multiple write possible --it works on hash,updatetags,version etc.   select the row , get the updatetag value , prepare update queries,, do elect once again tio check the updatetag value, if value is same do teh update ,,of updatetag value differs ,,do the select again ..get the updated value and then do the update.
benefits of pessimistsic -- database , when updates are frequent 
optimistic -- fast





