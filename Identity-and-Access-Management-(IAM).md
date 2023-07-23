**AWS CLI commands** - Identity and Access Management (IAM)

**IAM Users:**
* List all IAM users: `aws iam list-users`
* Create a new IAM user: `aws iam create-user --user-name <user-name>`
* Delete an IAM user: `aws iam delete-user --user-name <user-name>`
* Get information about an IAM user: `aws iam get-user --user-name <user-name>`

**IAM Groups:**
* List all IAM groups: `aws iam list-groups`
* Create a new IAM group: `aws iam create-group --group-name <group-name>`
* Delete an IAM group: `aws iam delete-group --group-name <group-name>`
* Get information about an IAM group: `aws iam get-group --group-name <group-name>`

**IAM Roles:**
* List all IAM roles: `aws iam list-roles`
* Create a new IAM role: `aws iam create-role --role-name <role-name> --assume-role-policy-document <policy-json>`
* Delete an IAM role: `aws iam delete-role --role-name <role-name>`
* Get information about an IAM role: `aws iam get-role --role-name <role-name>`

**IAM Policies:**
* List all IAM policies: `aws iam list-policies`
* Create a new IAM policy: `aws iam create-policy --policy-name <policy-name> --policy-document <policy-json>`
* Delete an IAM policy: `aws iam delete-policy --policy-arn <policy-arn>`
* Get information about an IAM policy: `aws iam get-policy --policy-arn <policy-arn>`

**IAM Attach/Detach Policies:**
* Attach a policy to a user/group/role: `aws iam attach-user/group/role-policy --user-name/<group-name>/<role-name> --policy-arn <policy-arn>`
* Detach a policy from a user/group/role: `aws iam detach-user/group/role-policy --user-name/<group-name>/<role-name> --policy-arn <policy-arn>`

**IAM Access Keys (for IAM users):**
* List all access keys for a user: `aws iam list-access-keys --user-name <user-name>`
* Create a new access key for a user: `aws iam create-access-key --user-name <user-name>`
* Delete an access key for a user: `aws iam delete-access-key --user-name <user-name> --access-key-id <access-key-id>`

Remember to replace `<user-name>`, `<group-name>`, `<role-name>`, `<policy-name>`, and other placeholders with actual names and values according to your specific use case. Always ensure that you have the necessary permissions to perform these actions before executing IAM-related CLI commands.