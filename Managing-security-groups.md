Following docs are relevant to using Fog with Amazon EC2.

Fog will use the 'default' security group unless you specify otherwise using the :groups attribute.

Note that this attribute is called :groups (not :security_groups) and takes an array.

For example, here's how to use a custom security group called 'web':

`
server = compute.servers.create(
  :image_id => YOUR_IMAGE_ID,
  :groups => ['web'] # Using the 'web' security group
)
`

