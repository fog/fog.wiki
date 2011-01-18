To create a new Instance of an existing AMI, connect to Amazon and then request the instance as follows,
``` 
connection = Fog::Compute.new(provider: "AWS") 
server = connection.servers.create(image_id: ami) 
```

AMI image is mandatory, other parameters/attributes include key_name (as it is in EC2). 
The full list of attributes could be seen in the server file:
<https://github.com/geemus/fog/blob/master/lib/fog/compute/models/aws/server.rb>