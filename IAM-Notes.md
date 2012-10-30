"aws" supports IAM.

Temporary credentials are not supported yet. The problem is that an additional parameter needs to be provided, which isn't supported yet.

If you like, you can pass key pairs in environment variables. You can use either pair of variables

 EC2_ACCESS_KEY / EC2_SECRET_KEY

or

 AWS_ACCESS_KEY/AWS_SECRET_ACCESS_KEY.

Both are supported to be compatible with other packages. You might take a look at the code.... Even if you don't know Perl, you should be able to understand the logic.

