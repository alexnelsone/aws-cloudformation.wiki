When editing Cloudformation on my Mac, I use Eclipse.  AWS provides a [CLI](http://docs.aws.amazon.com/cli/latest/reference/index.html#cli-aws) that you can install locally to access their various APIs.  One service you can access is CloudFormation.  The [CloudFormation](http://docs.aws.amazon.com/cli/latest/reference/cloudformation/index.html) service contains a '[validate-template](http://docs.aws.amazon.com/cli/latest/reference/cloudformation/validate-template.html)' command that you can use to validate templates for syntax and validation errors (although, it doesn't pay attention to case!)
[CLI](http://docs.aws.amazon.com/cli/latest/reference/index.html#cli-aws)
In order to validate a CloudFormation template, you would enter the command:

`aws cloudformation validate-template file://_filename.yml_ --region _aws-region-1_ `

where _filename.yml_ would be your template file and, if you work in multiple regions, _aws-region-1_ would be your region.

For example, if you created a CloudFormation template called _codepipeline.yml_, you would run the command:

`aws cloudformation validate-template --template-body file://codepipeline.yml --region us-east-1 `

If all is good with your template, you will get json output showing your Description and any parameters you may have configured.

![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/validate_template_example_1.png?raw=true)

If validate-template detects an error, it will provide some clues as to where the error is.  In the case below, I changed AWSTemplateFormatVersion in my example template to AWSTemplateVersion:

![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/validate_template_err_example_1.png)


Rather than run all this through a terminal window, we can run this through Eclipse by defining a custom build process.

![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/setup_eclipse_1.png?raw=true)

![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/setup_eclipse_2.png?raw=true)

![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/setup_eclipse_3.png?raw=true)

![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/setup_eclipse_4.png?raw=true)

Now we can run validate-template from within Eclipse by pressing cmd+b.  The output of the command will appear in the console.

![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/eclipse_validate_template_error.png?raw=true)

If the template validates successfully, the json output will appear.

![](https://github.com/alexnelsone/aws-cloudformation/blob/master/images/eclipse_validate_template_success.png?raw=true)