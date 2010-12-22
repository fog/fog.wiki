## To get info from one snapshots:

```ruby
snapshot = compute.snapshots.get('snap-b3cd20de')
```

## To get a array of one or more snapshots:

```ruby
snapshots = compute.snapshots.all('volume-id' => 'vol-b4e6c6dd')
```

or

```ruby
snapshots = compute.snapshots.all({'tag-key' => 'db_backup_date', 'tag-value' => '2010-12-25'})
```

The available parameters for the snapshots filters:

* description
* owner-alias
* owner-id
* progress
* snapshot-id
* start-time
* status
* tag-key
* tag-value
* tag:key
* volume-id
* volume-size

snapshotes filters come from the [[ec2-describe-snapshots|http://docs.amazonwebservices.com/AWSEC2/latest/CommandLineReference/index.html?ApiReference-cmd-DescribeSnapshots.html]]

## To verify the status of a snapshot:

```ruby
snapshot = compute.snapshots.get('snap-b3cd20de')
snapshot.ready? #True If the snapshot is available 

# or

if snapshot.state == 'completed' 
  # Do something 
end
```

## Creating a volume from a snapshot

If you used the amazon ec2 console, you might be thinking:
Right click volume, create volume and done. 
But the right way here is to create a volume using the snapshot:

```ruby
volume = compute.volumes.create(:availability_zone => 'us-east-1b', :size => 15, :snapshot_id => snapshot.id)
```
See more of how to attach and use volumes on the volume page.

## To snapshot a volume:

```ruby
volume = compute.volumes.get("vol-5e2bfa36")
snapshot = compute.snapshots.create('volumeId' => volume.id)
```

## To destroy a snapshot:
```ruby
snapshot = compute.snapshots.get('snap-b3cd20de')
snapshot.destroy
```
