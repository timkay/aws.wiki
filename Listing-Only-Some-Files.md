S3 buckets can have millions of files. S3 returns at most 1,000 objects per query. However,

    aws ls

automatically issues multiple calls to retrieve the entire list. If the bucket contains many keys, the command can take a long time and use lots of memory. Instead, you can reduce the size of the result several ways.

### Use a Prefix

The command is

    aws ls BUCKET/PREFIX

You can specify a prefix after the bucket. Only objects that match the prefix will be listed. For example

    $ aws ls -1 test682
    %gconf.xml
    1GBfile
    MEDVADEV0_09.DMP.tgz
    Sabin Backfiles/hello.txt
    US TEXT_DATA_1976_2000_Bills_BLue_Book/hello.txt
    US TEXT_DATA_2000-2010_Grants_and_Apps_(for_Cloud)/hello.txt
    a b/hello.txt
    aws
    big
    h.txt
    hello.txt
    hello2.txt
    m
    mputest
    test/big
    x/y/hello.txt
    $ aws ls -1 test682/he
    hello.txt
    hello2.txt
    $ aws ls -1 test682/x/y
    x/y/hello.txt

Keep in mind that S3 does not have subdirectories, so slash (/) is just another character, and the last example shows result x/y/hello.txt because it starts with x/y, not because x/y is interpreted in any special way.

### Use a Delimiter

You can specify a delimiter to tell S3 to parse the file names _as though_ there were subdirectories. The most common usage is --delimiter=/, which can also be abbreviated -d.

    $ aws ls -1d test682
    %gconf.xml
    1GBfile
    MEDVADEV0_09.DMP.tgz
    aws
    big
    h.txt
    hello.txt
    hello2.txt
    m
    mputest
    Sabin Backfiles/
    US TEXT_DATA_1976_2000_Bills_BLue_Book/
    US TEXT_DATA_2000-2010_Grants_and_Apps_(for_Cloud)/
    a b/
    test/
    x/

With -d (which sets the delimiter to slash), S3 lists keys up to the next occurrence of the delimiter.

You can combine the use of delimiter and prefix:

    $ aws ls -1d test682/x/
    y/
    $ aws ls -1d test682/x/y/
    hello.txt
    $ aws ls -1 --delimiter=e test682/h
    .txt
    e

The last example is included to reinforce the point that S3 does not have subdirectories.

### Use Multiple Calls

S3 returns at most 1,000 objects at a time, so "aws ls" makes multiple calls to retrieve a list of all objects in the bucket. You can disable the automatic iteration with --batch=X, which causes "aws" to return the results from a single call to S3. Because S3 returns at most 1,000 results in a call, --batch=X causes "aws" to return at most 1,000 results.

The value X is the "marker", used to define where the list should start. S3 will choose the first object whose key is larger than X. If you want to start with the first key in the bucket, use "--batch=" with an empty string for X. (The equal sign is required. Do not use "--batch", because it will set X to 1.)

You can combine --batch=X with --max