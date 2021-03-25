
## Best Practices of a well-designed API
- use only nouns on URI
- don't change a state of your sources on Get method
- use plural nouns on URI
- use sub-resources for relationships between resources
- use header to specify the i/o format (content type / accept)
- use filtering/paging for collections (e.g. ?= on uri)
- do versioning API
- provide proper HTTP StatusCode