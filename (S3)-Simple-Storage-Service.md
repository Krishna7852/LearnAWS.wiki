* List all S3 buckets: `aws s3 ls`

* Copy a file to an S3 bucket: `aws s3 cp <local-file> s3://<bucket-name>`

* Copy a file from an S3 bucket to local storage: `aws s3 cp s3://<bucket-name>/<object-key> <local-destination>`

* Sync a local directory to an S3 bucket: `aws s3 sync <local-directory> s3://<bucket-name>/`

* Delete a file from an S3 bucket: `aws s3 rm s3://<bucket-name>/<object-key>`

* Delete a bucket (bucket must be empty): `aws s3 rb s3://<bucket-name>`

* List objects in a bucket with a specific prefix: `aws s3 ls s3://<bucket-name>/<prefix>`

* Make an S3 object publicly accessible: `aws s3api put-object-acl --bucket <bucket-name> --key <object-key> --acl public-read`

* Get the ACL (Access Control List) of an S3 object: `aws s3api get-object-acl --bucket <bucket-name> --key <object-key>`

These commands allow you to perform various operations with Amazon **S3** buckets and objects using the AWS CLI. Replace `<bucket-name>, <object-key>`, and other placeholders with the actual names and values relevant to your S3 resources. Always ensure that you have the necessary permissions to perform these actions before executing the commands.