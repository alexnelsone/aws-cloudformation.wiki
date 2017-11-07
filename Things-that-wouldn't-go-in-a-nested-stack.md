**AWS::SNS::Topic**  
SNS topics will not have a base template because of the different types of subscriptions that can be created for them.  For example, some stacks may require email protocol specified in subscription and others may require sqs.  By creating these in the deployment stack we can customize the subscription protocol per project.


**AWS::CodeCommit::Repository**   
Repository resources currently do not have many options.  However, due to the variety of triggers that can be added, repositories will be built in-line with root templates.