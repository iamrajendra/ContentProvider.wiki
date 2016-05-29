

ContentProvider provide data from one app to another app thorugh request that request is provided by ContentResolver. A ContentProvider can be used into many ways 1. To Store Data in database 2. To Store Data in file 3. To Store Data in Network. and viceversa

                Content URI <prefix>:<authority>/<data-type>/<id> 

                prefix is always same a content
                authority it is the name of the content provider
                data-type it indicate the type of data that application provides
                id this specify the specific record

How to create your own content provider

1. Create your own content provider class 2. You need to define your own content uri which will use to access the content 3. You need to create your own database When your application will launched on create method of content provider will call and new data base will made to store your records. 4. implement content provider queries to perform different database specific operation. methods for database operations 1. onCreate 2. query 3. insert 4. delete 5.update 6.gettype 5. Register your content provider to manifest with tag <Provider>
