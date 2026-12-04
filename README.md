Problem Scenior 
GLA university wants to develop a cloude based student content portal on aws.
the universsity need to store student document, maintain application data,and provide shared storage for its cloude based application.
you are requried to configure aws compute and storage service using amzone ec2 amzone ebs and amzone s3.


your task every aws resource should start Gla-Yashansh
Q1.Amzone ec2 instance cretion
GLA university requires a linux-based virtual server to host its student content portal
requrement:
a.launch an amzone ec2 instance using suitable linux-based ami
b.slect an instance type according to you 
c.configre a key pair
d.create and configure a security group with approprite ssh and https inbound rules.
e.launch the instance and connect to it.

Q2.Amzone EBS-block storage configurtation
the student content portal requries block storage for maintaining application data.
requremnt:
a.create an amzone ebs volume .
b.slect an apporite volume type and size.
c.ensure that the volume is created  in the same availablity zone as the ec2 instance.
d.attach the ebs volume to the ec2 intance.
e.connect to the ec2 instance and idenify the attached storage device.
f.demonstrate the volume attachment through the aws consol.


Q3.EC2 AND WEB application deployment 
Gla university to prepare the attached ebs volume for storing application files 
requriment:
a.idenify the attached ebs device using sutiabel linux commonadn.
b.create a filesystem on the volume.
c.create mount directory.
d.mount the ebs volume  to the directory.
e.create a test file in the mounted directory.



Q4.Amzone efs-shared file storage configuration.
Gla university want to provide shared file storage that can be accessed by multipal ec2 instance.
requremnt:
a.create an amzone  elastic file system.
b.configure the efs file system in the approprite VPC.
c.create mount target.
d.cofigue the requred security group for nfs acces(tcp port 2049).
e.connect a linux ec2 instance to the efs file.













