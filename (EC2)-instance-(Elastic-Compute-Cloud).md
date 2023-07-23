* List all EC2 instances: `aws ec2 describe-instances`

* Start an EC2 instance: `aws ec2 start-instances --instance-ids <instance-id>`

* Stop an EC2 instance: `aws ec2 stop-instances --instance-ids <instance-id>`

* Reboot an EC2 instance: `aws ec2 reboot-instances --instance-ids <instance-id>`

* Terminate an EC2 instance: `aws ec2 terminate-instances --instance-ids <instance-id>`

* Create a new EC2 instance: `aws ec2 run-instances --image-id <ami-id> --instance-type <instance-type> --key-name <key-pair-name>`

* Describe an EC2 instance: `aws ec2 describe-instances --instance-ids <instance-id>`

* List EC2 key pairs: `aws ec2 describe-key-pairs`

* Create a new EC2 key pair: `aws ec2 create-key-pair --key-name <key-pair-name> --query 'KeyMaterial' --output text > <key-pair-name>.pem`

* Delete an EC2 key pair: `aws ec2 delete-key-pair --key-name <key-pair-name>`

* List EC2 security groups: `aws ec2 describe-security-groups`

* Create a new EC2 security group: `aws ec2 create-security-group --group-name <group-name> --description "<group-description>"`

* Authorize inbound traffic for an EC2 security group: `aws ec2 authorize-security-group-ingress --group-id <group-id> --protocol <protocol> --port <port> --cidr <cidr-ip-range>`

* Revoke inbound traffic for an EC2 security group: `aws ec2 revoke-security-group-ingress --group-id <group-id> --protocol <protocol> --port <port> --cidr <cidr-ip-range>`

* Describe an EC2 security group: `aws ec2 describe-security-groups --group-ids <group-id>`

* Attach an Elastic IP address to an EC2 instance: `aws ec2 associate-address --instance-id <instance-id> --public-ip <elastic-ip>`

* Detach an Elastic IP address from an EC2 instance: `aws ec2 disassociate-address --public-ip <elastic-ip>`


Please note that some of these commands might require specific permissions to be executed. Always ensure that you have the necessary permissions to perform these actions before executing the commands. Additionally, replace `<instance-id>, <ami-id>, <instance-type>, <key-pair-name>, <group-name>, <group-id>, <protocol>, <port>, <cidr-ip-range>, and <elastic-ip>` with the actual values relevant to your EC2 instances and resources.