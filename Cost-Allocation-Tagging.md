So that we can properly see our spend on projects, we want to setup Cost Allocation Tagging on the resources that are created via CloudFormation.  So we need to make sure that our tagging is configured in template.

In order to enable Cost Allocation Tags, we create a tag with a Key of 'CostCenter' and once, Cost Tag Allocation is enabled in our target account, enable that tag for CAT.

Cost Allocation Tags must be enabled in an account. However, if an account is a member of consolidated billing, only the Payee account can configure it.

To enable Cost Allocation Tagging:

1) login to the AWS Console
2) Go to the Billing Dashboard
3) Select Cost Allocation Tags from the left menu
4) Click the Activate button
5) Select the Tag to use to allocate costs and select Activate

![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/Cost_Alllocation_Tags.png?raw=true)