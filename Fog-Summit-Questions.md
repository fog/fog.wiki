Topics for discussion!

### Core team

Much of the purpose of having a summit meeting is to develop a shared vision. As a large project with several active contributors, Fog would likely benefit from having a "core team" as the only contributors with commit privileges. Core team membership would confer responsibility for triaging PRs, engaging with PR submitters, and steering them toward conventions.

 * Would they own fog-core?
 * Future of fog repository?
 * Do we have owners for all sub-projects?
 * Reducing area of responsibility per member (especially for @geemus) would be great.

### The BIG 2.0 (and 3.0)

Drawing a line in the sand as to when we are creating a backwards incompatible version of fog.

* Remove 1.8.7 support requirement
* Remove unsupported providers (and do we kill them, move them, add warnings, all/none/other)
                                                                                                                                                                                                                                                                                                        
### Side effects in initialize

Fog providers tend to maintain the following sorts of information in instance variables:                                                                                                                                                                                                                                                                                                            

* User-identifying information, e.g. access keys, tokens, user names, etc.
* Service-specific information, e.g. URLs, regions, etc.
                                                                                                                                                                                                                                                                                                                                           
These are unrelated ideas and, as such, should probably be maintained in separate objects.

For example, identifying information and tokens returned from services could be stored in a returned "context" or "session" object that is used as currency between Fog Service objects.

### Service Abstractions

Some of our Fog abstractions are starting to degrade. For example, most compute providers have key pair functionality, but the names of the collections, models, and their attributes all seem to differ. In order to address this propose the following goals:

* Audit existing collections, models, and attributes for commonalities
* Define fog interface contracts
* Identify mandatory collections, models, and attributes for different services
* Develop tests to help alert maintainers of divergent providers
* Do we need a way to identity vendor extensions to models/collections? If so, do we need a process to get them promoted to something that's mandatory
* Should we hide requests by default? So encourage use of the abstractions (ActiveRecord) without resorting to API specific calls (DB SQL).

### Reference Projects

If we focus on Fog as a library should we work with a number of projects that rely on fog to get master/major releases integrated into their test suites?

It may help basing service abstractions on real use cases like `vagrant` (compute) or `carrierwave` (storage) when deciding what is the the minimum viable interfaces. This legwork has been rather valuable historically.

### Release Process

* Cleaner Rakefile
* Move to Scheduled releases? Every month, within a scheduled week. (like Docker recently announced - http://blog.docker.io/category/docker-releases/)
* Remove dependency on Wes (and his personal accounts and credit card details!)

### HTTP abstraction layer

Fog providers should never be exposed to Excon directly or to Exceptions raised from Excon.  There should be a layer of separation between Fog and its HTTP Provider.

#### Misc TODOs for HTTP layer

* URL encode all URLs on every request before they go out. Doing this anywhere else in Fog is a leak of the HTTP abstraction.

### Other

* Generators for services/providers?
* Do we need to refine the current docs?
* How can we improve documentation/getting started/etc?
* Running CI against live clouds?
* Debugging/logging. (EXCON_DEBUG can be hard to read, we could also update EXCON)
* Instrumentation
* Code style guidelines
* CLI wrapper to make `fog` a standalone tool for shell usage rather than a REPL
* Should fog be thread safe?
