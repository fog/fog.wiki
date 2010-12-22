## To get info from one server:

```ruby
server = compute.servers.get("<instance-id>")
```

## To get a array of one or more servers:

```ruby
compute.servers.all('instance-type'=>"m2.xlarge", 'image-id'=>"ami-555610bf")
```

or

```ruby
compute.servers.all('reservation-id' => 'r-95423eff')
```

The available parameters for the amazon filters:

* architecture
* availability-zone
* block-device-mapping.attach-time
* block-device-mapping.delete-on-termination
* block-device-mapping.device-name
* block-device-mapping.status
* block-device-mapping.volume-id
* client-token
* dns-name
* group-id
* hypervisor
* image-id
* instance-id
* instance-lifecycle
* instance-state-code
* instance-state-name
* instance-type
* ip-address
* kernel-id
* key-name
* launch-index
* launch-time
* monitoring-state
* owner-id
* placement-group-name
* platform
* private-dns-name
* private-ip-address
* product-code
* ramdisk-id
* reason
* requester-id
* reservation-id
* root-device-name
* root-device-type
* spot-instance-request-id
* state-reason-code
* state-reason-message
* subnet-id
* tag-key
* tag-value
* tag:key
* virtualization-type
* vpc-id

Amazon filters come from the [[ec2-describe-instances|http://docs.amazonwebservices.com/AWSEC2/latest/CommandLineReference/index.html?ApiReference-cmd-DescribeImages.html]]

## To verify the status of a server:

```ruby
server =  compute.servers.get("<instance-id>")
server.ready? #True If the server is running 

# or

if server.state == 'running' 
  server.destroy
end
```

## To reboot a server:

```ruby
server =  compute.servers.get("<instance-id>")
server.reboot
```

## To destroy a server:

```ruby
server =  compute.servers.get("<instance-id>")
server.destroy
```

## To stop a server:

```ruby
server =  compute.servers.get("<instance-id>")
server.stop
```

## To start a server:

```ruby
server =  compute.servers.get("<instance-id>")
server.start
```

