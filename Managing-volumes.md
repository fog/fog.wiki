## To get info from one volume:

```ruby
volume =  compute.volumes.get("vol-5e2bfa36")
```

## To get a array of one or more volumes:

```ruby
compute.volumes.all('volume-type'=>"m2.xlarge", 'image-id'=>"ami-555610bf")
```

or

```ruby
compute.volumes.all('reservation-id' => 'r-95423eff')
```

The available parameters for the volume filters:

* attachement.attach-time
* attachment.delete-on-termination
* attachement.device
* attachment.instance-id
* attachment.status
* availability-zone
* create-time
* size
* snapshot-id
* status
* tag-key
* tag-value
* tag:key
* volume-id

Amazon filters come from the [[ec2-describe-volumes|http://docs.amazonwebservices.com/AWSEC2/latest/CommandLineReference/index.html?ApiReference-cmd-DescribeVolumes.html]]

## To create a volume:

```ruby
snapshot = compute.snapshots.get('snap-b3cd20de')
volume = compute.volumes.create(:availability_zone => 'us-east-1b', :size => 15, :snapshot_id => snapshot.id)
```

## To tag a volume:

```ruby
compute.tags.create(:key => 'Name'          , :value => "db_bkp-2010-12-25", :resource_id => volume.id, :resource_type => 'volume')
compute.tags.create(:key => 'db_backup_date', :value => "2010-12-25        , :resource_id => volume.id, :resource_type => 'volume')
```

## To snapshot a volume:

```ruby
volume = compute.volumes.get("vol-5e2bfa36")
snapshot = compute.snapshots.create('volumeId' => volume.id)
```

## To verify the status of a volume:

```ruby
volume =  compute.volumes.get("<volume-id>")
volume.ready? #True If the volume is available 

# or

if volume.state == 'available' 
  volume.destroy
end
```

## To attach a volume:

```ruby
server = compute.servers.get("<instance-id>")
volume = compute.volumes.get("<volume-id>")
volume.server = server
```

## To dettach a volume:

* Don't forget to umount the volume first

```ruby
volume =  compute.volumes.get("<volume-id>")
volume.server = nil
```


## To destroy a volume:

```ruby
volume =  compute.volumes.get("<volume-id>")
volume.destroy
```
