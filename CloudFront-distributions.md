* List all CloudFront distributions: `aws cloudfront list-distributions`

* Create a new CloudFront distribution: `aws cloudfront create-distribution --distribution-config file://<distribution-config-file.json>`

The <distribution-config-file.json> should contain the configuration details for your CloudFront distribution. It includes settings like origin details, cache behavior, and other options.

* Get information about a specific CloudFront distribution: `aws cloudfront get-distribution --id <distribution-id>`

Replace <distribution-id> with the ID of the CloudFront distribution you want to retrieve information about.

* Update a CloudFront distribution: `aws cloudfront update-distribution --id <distribution-id> --distribution-config file://<updated-config.json>`

Use this command to modify the configuration settings of an existing CloudFront distribution. The <updated-config.json> file should contain the updated configuration details.

* Delete a CloudFront distribution: `aws cloudfront delete-distribution --id <distribution-id>`

Replace <distribution-id> with the ID of the CloudFront distribution you want to delete.

* Get CloudFront distribution configuration: `aws cloudfront get-distribution-config --id <distribution-id>`

Retrieve the configuration details of a specific CloudFront distribution, such as cache behaviors and origins.

* List all invalidations for a CloudFront distribution:`aws cloudfront list-invalidations --distribution-id <distribution-id>`

Replace <distribution-id> with the ID of the CloudFront distribution you want to list invalidations for.

* Create a new invalidation for a CloudFront distribution:`aws cloudfront create-invalidation --distribution-id <distribution-id> --invalidation-batch file://<invalidation-batch.json>`

The <invalidation-batch.json> file should contain the list of paths to invalidate.

Please note that some of these commands might require specific permissions to be executed. Always ensure that you have the necessary permissions to perform these actions before executing the commands. Additionally, replace `<distribution-id>, <distribution-config-file.json>, <updated-config.json>, and <invalidation-batch.json>` with the actual values relevant to your CloudFront distributions and configurations.