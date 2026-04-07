AWS-Auto-Scaling-Manual-Dynamic


To configure Amazon EC2 Auto Scaling to manage the availability and capacity of your application. 
To create an Auto Scaling Group (ASG) using a launch template and how to manually attach existing EC2 instances to a group 
to ensure your desired instance count is maintained.

Architecture Components

**Auto Scaling Group (ASG): A collection of EC2 instances treated as a logical unit for scaling and management.

**Launch Template: A pre-configured template (AMI, instance type, key pair) used by the ASG to launch new instances.

**Desired Capacity: The number of instances the ASG attempts to maintain at all times.

**Load Balancer (Optional integration): Used to distribute traffic across the instances managed by the ASG
