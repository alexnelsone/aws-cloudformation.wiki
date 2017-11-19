## Step 1

One small caveat to automation is that it has to begin with something manual. So the first thing we need to do is create a bucket that will house our initial CloudFormation templates. We setup a bucket to upload our cloudformation and when we deploy it, point to the template file uploaded to that bucket.

## Step 2

Upload the codepipeline cloudformation template to the newly created bucket.

## Step 3

Go to the CloudFormation console and create a new stack and specify the URL of the template. For the stack name, I usually put the _uid-deployment-pipeline_ where uid is the uniqueIdentifier to use for the stacks.

