AWS Security Groups Configuration

1. Introduction

An AWS Security Group acts as a virtual firewall that controls incoming and outgoing traffic for AWS resources such as EC2 instances.

2. Features

* Controls inbound traffic.
* Controls outbound traffic.
* Supports IP address restrictions.
* Provides instance-level network security.
* Uses allow rules to manage traffic.

3. Common Security Group Rules

Type	Protocol	Port	Purpose
SSH	TCP	22	Remote server access
HTTP	TCP	80	Website access
HTTPS	TCP	443	Secure website access

4. Steps to Configure a Security Group

1. Open AWS Management Console.
2. Search for EC2.
3. Navigate to Security Groups.
4. Click Create Security Group.
5. Enter a security group name.
6. Select the required VPC.
7. Add inbound rules.
8. Allow SSH access only from your trusted IP address.
9. Allow HTTP traffic on port 80.
10. Configure outbound rules.
11. Create the security group.
12. Associate it with an EC2 instance.

5. Security Best Practices

* Avoid allowing SSH access from all IP addresses.
* Allow only necessary ports.
* Review inbound and outbound rules regularly.
* Use HTTPS for secure website communication.
* Follow the principle of least privilege.

6. Conclusion

AWS Security Groups provide network-level protection by controlling traffic to and from EC2 instances.
