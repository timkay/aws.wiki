I am writing this page now... stay tuned

Multipart uploads can be used two ways:

1. You can specify all the parameters explicitely, or
2. You can let "aws" fill in the parameters for you.

For the record, the first way looks like this. It's complicated, and you probably should skip to the second method below.

    $ aws post test682/mputest?uploads
    <InitiateMultipartUploadResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
        <Bucket>test682</Bucket>
        <Key>mputest</Key>
        <UploadId>KQxiZ9rr8_eGZx_...</UploadId>
    </InitiateMultipartUploadResult>
    $ aws put 'test682/mputest?partNumber=1&uploadId=KQxiZ9rr8_eGZx_...' 1.part
    $ aws put 'test682/mputest?partNumber=2&uploadId=KQxiZ9rr8_eGZx_...' 2.part
    $ cat >mputest.xml
    <CompleteMultipartUpload>
      <Part>
        <PartNumber>1</PartNumber>
        <ETag>&quot;b026324c6904b2a9cb4b88d6d61c81d1&quot;</ETag>
      </Part>
      <Part>
        <PartNumber>2</PartNumber>
        <ETag>&quot;bcb4b88d624c6904b2a9d61c81d10263&quot;</ETag>
      </Part>
    </CompleteMultipartUpload>
    ^D
    $ aws post test682/mputest?uploadId=KQxiZ9rr8_eGZx_... mputest.xml
    <CompleteMultipartUploadResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
        <Location>https://test682.s3.amazonaws.com/mputest</Location>
        <Bucket>test682</Bucket>
        <Key>mputest</Key>
        <ETag>&quot;80ec144fdfd47f7f32e96fc58b2e01ee-1&quot;</ETag>
    </CompleteMultipartUploadResult>

The second method is much easier. "aws" fills in all the blanks.

    $ aws post test682/mputest?uploads
    <InitiateMultipartUploadResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
        <Bucket>test682</Bucket>
        <Key>mputest</Key>
        <UploadId>ggfgZUNWlfiypsxCe1NAd...</UploadId>
    </InitiateMultipartUploadResult>
    $ aws put test682/mputest?part 1.part
    $ aws put test682/mputest?part 2.part
    $ aws post test682/mputest?upload
    <CompleteMultipartUploadResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
        <Location>https://test682.s3.amazonaws.com/mputest</Location>
        <Bucket>test682</Bucket>
        <Key>mputest</Key>
        <ETag>&quot;80ec144fdfd47f7f32e96fc58b2e01ee-1&quot;</ETag>
    </CompleteMultipartUploadResult>

You can upload a part again (perhaps it failed).

    aws put test682/mputest?partNumber=2 2.part

You can list all multipart uploads that are active for a given bucket.

    aws get test682?uploads

You can list the details of a particular upload, including all parts.

    aws get test682/mputest?upload

You can abort a multipart upload.

    aws delete test682/mputest?upload
