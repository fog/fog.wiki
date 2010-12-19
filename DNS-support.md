Fog allows you to manage DNS zones/records as well as servers. This means that once you create a server, you can also setup the DNS records associated with it.   Fog currently support 4 different DNS providers:  AWS Route 53, Zerigo, Slicehost and Linode. 

You can find complete sample code on how to use each of the providers by looking at dns_methods.rb in the /examples subdirectory.  The samples include details on both manages zones as well as the records associated with them.  To run the sample, make sure you have added the credentials for the cloud you want to us, in the .fog file.  

