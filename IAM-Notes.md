"aws" supports IAM.

Temporary credentials are not supported yet except for IAM/EC2 roles (see below). The problem is that an additional parameter needs to be provided, which isn't supported yet.

If you like, you can pass key pairs in environment variables. You can use either pair of variables

    EC2_ACCESS_KEY=xxx EC2_SECRET_KEY=yyy aws blah blah

or

    AWS_ACCESS_KEYxxx AWS_SECRET_ACCESS_KEY=yyy blah blah

Many sh-like shells lets you set environment variables just like that. Otherwise, use the env command:

    env AWS_ACCESS_KEYxxx AWS_SECRET_ACCESS_KEY=yyy blah blah

Both are supported to be compatible with other packages. You might take a look at the code.... Even if you don't know Perl, you should be able to understand the logic.

## IAM/EC2 Roles ##

Define an IAM role, start an EC2 instance with that role, and then credentials become magically available. On such a server, you no longer need to create a ~/.awssecret file nor provide credentials at all. "aws" will use the credentials that are provided automatically, and you will have access to whatever resources the role allows.

For now, you must provide --role to use this feature.