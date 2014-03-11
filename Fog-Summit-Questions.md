Ok, really, topics for discussion...

### Core team

Much of the purpose of having a summit meeting is to develop a shared vision. As a large project with several active contributors, Fog would likely benefit from having a  "core team" as the only contributors with commit privileges. Core team membership would confer responsibility for triaging PRs, engaging with PR submitters, and steering them toward conventions.
                                                                                                                                                                                                                                                                                                                                                                            
### Side effects in initialize

Fog providers tend to maintain the following sorts of information in instance variables:                                                                                                                                                                                                                                                                                                            

* User-identifying information, e.g. access keys, tokens, user names, etc.
* Service-speciic information, e.g. URLs, regions, etc.
                                                                                                                                                                                                                                                                                                                                           
These are unrelated ideas and, as such, should probably be maintained in separate objects.

For example, identifying information and tokens returned from services could be stored in a returned "context" or "session" object that is used as currency between Fog Service objects.