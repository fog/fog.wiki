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

### Versioning/discovery of Services

As the fog project continues to grow, versioning and discovery will be come much more critical as a core component of the project. Discuss common versioning/discovery approach for services, with the goal being to not require the typical fog user to know about versions in play, yet allow access to a specific version if necessary. We have a clean, working example in the new OpenStack client that can be used as a source for discussion.
Facilitator: Chris Johnson

### Authentication and service interaction

Where/how should authentication take place and how should that play with interaction across services? Currently, you have to authenticate within the context of a specific service. Ideally, you would:
* auth against an Identity endpoint irrespective of version (of Identity)
* attempt discovery of available services and their endpoints
* Interact across services without having to re-auth against each service

Consider separate initialize/action of a new service (ex: Aviator). Clearly a deviation from historical fog approach but worth considering.

### Caching within collections

Entertain discussion around if/when to use cached local copies of collections vs hitting the service each time? How do we build the collection models with this in mind? Is this something that is always done, or just where we have the potential for huge collections of objects (object storage?)

How do we want to manage the interaction at the model layer between the user and these collections? Specifically, how do we handle caching, cache invalidation/freshening, and operations against members of the collection.

Do we want to see Fog standardize which methods in Models and Collections are lazy and which perform an HTTP query?

### Model CRUD semantics/patterns

How should we approach the building of models? new/update/save? Explicit creates and updates? public or private creates/updates? What should be returned from create/update/destroy/save? object, or true/false?

We should discuss what types of methods should be on the model. Do we provide "syntactic sugar" or not? ex: "update_password", "update_tenant", etc.

Should we add the same methods to multiple models for ease for developer? ex: "add_role_to_user_on_tenant" -> tenant, role, user.

Consider using "persisted? ? update : create" approach as a general approach within models. Discourage pattern of SAVE throwing an error when potential to re-save an existing object, thereby creating a new object. Avoid chance of getting error altogether. Make save more intelligent.

Consider use of a generator for models to propogate best practices in the creation of models. Would make the above easier to propogate. Would also allow coments to warn against gotchas like attr_accessor killing the ability to update based on the model's attributes (ex: tenant).

Review ActiveModel for re-use or application of approaches taken from that effort.

### Services abstraction

Organization of requests in the context of larger discussion of how to simplify/refactor the fog::model
* need to be able to organize actual request classes into folders
* need to be able to organize the references to each request via the "request" macro within the service class
* consider simplifying the "magic" within the model.rb to be more rubyish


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
* Handle all Excon status codes correctly within the request layer.
* Include the ability to log any HTTP calls.
* Wrap response, status code and return as a bare hash, or intelligent object to caller.
* Catch any exceptions and raise an exception that the caller understands.
* Allow folks to hit the request layer directly, but properly isolate the abstratcion and not allow leakage across the boundry.

### Higher level clients

Discuss the need for a higher level of abstraction within the fog project, including the ability to authenticate once and hit multiple services simply and easily.


### Structure

Discuss the structure of fog and its ecosystem of providers:
* Same repo?
* Same gem or different gems?
* fog needs to be more curated (by core team?)
* Conformant providers only in fog?
* Non-conformant providers get pulled out and need a separate gem install?
* File and directory names conforming consistently to module and class names?
  * Now, for instance, we have fog/rackspace/compute_v2.rb contains Fog::Compute::RackspaceV2. My brain is hurting as I type this; it cannot handle the inconsistency.
  * Fog module contains too many disparate constants
    * Providers
    * Services
    * Built-ins/utilities, e.g. JSON, UUID, etc.
  * Could these be broken into 3 top level modules instead? I realize we have the `Fog::services` and `Fog::providers` helpers but I would rather use plain old Ruby to introspect than rely on library-specific helpers.
### Other

* Licensing. Review. Rules for provider modules so customers' closed source apps using `fog` aren't caught out by a GPL license through dependency chain.
* Semantic versioning guidelines.
* Generators for services/providers?
* Do we need to refine the current docs?
* How can we improve documentation/getting started/etc?
* Running CI against live clouds?
* Debugging/logging. (EXCON_DEBUG can be hard to read, we could also update EXCON)
* Instrumentation
* Code style guidelines
* CLI wrapper to make `fog` a standalone tool for shell usage rather than a REPL
* Should fog be thread safe?
* Async HTTP?
* Should we allow indifferent access to hashes?
* [Fog::Collection violates Array contract](https://github.com/fog/fog/issues/1973)
* Documentation - for most providers it's somewhere between non-existent and outdated. Fog is really not user-friendly as a result.