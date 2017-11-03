### 1) create a cloudformation key in root s3 bucket

![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/deploy_initial_cloudformation_1.png?raw=true)


Make sure that you select to use Amazon S3 Master Key when you upload the CloudFormation file. Otherwise the upload will fail. Remember: our policy only allows encrypted uploads.

![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/deploy_initial_cloudformation_2.png?raw=true)