Since most things in AWS start with an S3 bucket, we're going to create a bucket to use as our root repository for deployment stuff.  Initially, it will just house cloudformation templates.  If we don't do this and start by deploying a CloudFormation template first, AWS will create a bucket for us similar to the one below.  We don't want this as it won't be easily identifiable by name.  We want to quickly associate resources with the owner.

![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/s3_bucket_cloudformation.png?raw=true)


We'll create a bucket using the format _resourceID_-dev-root-_region_.  This way as we create more buckets, they can be sorted by name, keeping any other buckets owned by that resource together.

We're going to want to add the usual policies and such to it that we would be with CloudFormation such as:

1) Deny unencrypted upload of objects
2) Restrict to IPs within subnet or Company subnets
3) Log API events to CloudTrail

Eventually, we're only going to want programmatic access to this bucket.  Meaning, when we check a CloudFormation to our repository, we want the file to automatically be dropped in this bucket.

## Step 1) Create CloudTrail Trail

![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/create_cloudtrail_trail_1.png?raw=true)

## Step 2) Create Root Bucket

![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/create_root_s3_1.png?raw=true)
![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/create_root_s3_2.png?raw=true)
![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/create_root_s3_3.png?raw=true)
![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/create_root_s3_4.png?raw=true)
![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/create_root_s3_5.png?raw=true)
![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/create_root_s3_6.png?raw=true)
### Apply the following policy to the bucket:
{
    "Version": "2012-10-17",
    "Id": "Policy1509670667426",
    "Statement": [
        {
            "Sid": "Deny any action with no ssl",
            "Effect": "Deny",
            "Principal": "*",
            "Action": "s3:*",
            "Resource": "arn:aws:s3:::nelsone-dev-root-us-west-2/*",
            "Condition": {
                "Bool": {
                    "aws:SecureTransport": "false"
                }
            }
        },
        {
            "Sid": "Deny unencrypted upload",
            "Effect": "Deny",
            "Principal": "*",
            "Action": "s3:PutObject",
            "Resource": "arn:aws:s3:::nelsone-dev-root-us-west-2/*",
            "Condition": {
                "StringNotEquals": {
                    "s3:x-amz-server-side-encryption": "AES256"
                }
            }
        }
    ]
}
![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/create_root_s3_7.png?raw=true)
![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/create_root_s3_8.png?raw=true)

