## Service-Oriented Architecture
SOA provides principles to guide developers to break down the functionality of their monolithic enterprises into smaller more manageable, modular services. These services are loosely coupled and strictly encapsulated.

Characteristics
- encourage for users to add/remove services
- refined to better support application scale systems
- Microservices as a variation of SOA on an application scale (rather than an enterprise scale)

### 
Microservices Architectural Style
- Microservice is a process to perform a single independent task. (e.g. searching feature, recommending feature, rating, etc)
- loose scaling, loose coupling
- RESTful communication between microservices
- parallel replication (asynchronous)
- ideal for promoting and facilitating code reuse
- easily composed and recomposed to suit the needs of the application

Cons:
- some centralized management of all microservices will be required to coordinate all the microservices
- integrated testing system might be complex, and difficult to handle errors.
- more data transaction, and more communication cost

## Best Practices of a well-designed API
- use only nouns on URI
- don't change a state of your sources on Get method
- use plural nouns on URI
- use sub-resources for relationships between resources
- use header to specify the i/o format (content type / accept)
- use filtering/paging for collections (e.g. ?= on uri)
- do versioning API
- provide proper HTTP StatusCode