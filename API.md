
## API Design

## RESTful API on ASP.NET Core3
> REST (Representational State Transfer) is intended to evoke an image of how a well-designed web application behaves
 - a network of web pages
 - where a user progresses via an app
 - being transferred and rendered with a response
(* by Roy Fielding)

Definition and characteristics of REST
 - an architectural style (not a standard)
 - use a standard to implement this style
 - protocol agnostic

### 6 Constraints
1) Uniform Interface - a single and technical interface only can be shared (e.g. uri, method, media type, etc)
   - Manipulation of resources via representations - URIs have to construct with resource id to update/delete
   - Self-descriptive Message - message must include enough info of how to handle the message (e.g. content-type: application/json, etc)
   - Hypermedia/Hypertext as the Engine of Application State - driven by a spec of how to consume and use API -> allow a self-documents of API
2) Client-Server - Separated client and server design (it can evolve independently)
3) Statelessness - a request contains all the necessary info to serve
4) Layered system - REST restricts knowledge to a single layer of a next one (cannot directly link to beyond layers) -> to reduce complexity
5) Cacheable - response message must explicitly say a cached or not info (e.g. ETAG, Cache-Expired, etc)
6) Code-on-demand (optional) - server can extend client functionality

### Level-3 API (aka. Richardson Maturity)
Level 3 API can meet a minimum requirement of RESTful-ness.
- Level 0 (The Swamp of POX) - HTTP Protocol, RPC-style implementation
- Level 1 (Resources) - each resource mapping with a URI, simpler response
- Level 2 (Verbs) - HTTP Method (GET, POST, PUT, PATCH, DELETE), correct status code according to a method
- Level 3 (Hypermedia) - Hypermedia(HATEOAS) supported, discoverability -> response (resource + link to drive application state) : self-documentation