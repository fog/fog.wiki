## Design Considerations
                                                                                                                                                                                                                                                                                                                                                                            
### Side effects in initialize

Fog providers tend to maintain the following sorts of information in instance variables:                                                                                                                                                                                                                                                                                                            

* User-identifying information, e.g. access keys, tokens, user names, etc.
* Service-speciic information, e.g. URLs, regions, etc.
                                                                                                                                                                                                                                                                                                                                           
These are unrelated ideas and, as such, should probably be maintained in separate objects.

For example, identifying information and tokens returned from services could be stored in a returned "context" or "session" object that is used as currency between Fog Service objects.