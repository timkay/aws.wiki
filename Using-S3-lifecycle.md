
### Set the lifecycle for a bucket:

First create an XML control file (lifecycle.xml):

```XML
<?xml version="1.0" encoding="UTF-8"?>
<LifecycleConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
   <Rule>
      <ID>1-day-rule</ID>
      <Prefix>doomed</Prefix>
      <Status>Enabled</Status>
      <Expiration>
         <Days>1</Days>
      </Expiration>
   </Rule>
</LifecycleConfiguration>
```

Then set the configuration:

```text
$ aws put --md5 1day?lifecycle lifecycle.xml
```

### Get the lifecycle for a bucket:

```XML
$ aws get 1day?lifecycle
<LifecycleConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
        <Rule>
                <ID>1-day-rule</ID>
                <Prefix>doomed</Prefix>
                <Status>Enabled</Status>
                <Expiration>
                        <Days>1</Days>
                </Expiration>
        </Rule>
</LifecycleConfiguration>
```

