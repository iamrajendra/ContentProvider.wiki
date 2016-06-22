## Brief introduction
Content Provider is  a module in android which provide content to  the application. It works as a middle man in between the  content and application.
Content Provider can provide  content from own and other  android app in mobile ecosystem. For  example face book social login provide login credential through content provider  form Face book  app.
content provider  is use to get content with  sqlite database and  web services. 
  

$19 Billion Dollar acquisition of whatsapp with facebook is happened because of content provider. Because a developer can allow/disallow other app to share data in mobile ecosystem with the help of content provider.  Let us see , this picture how content provider works.

![](http://3.bp.blogspot.com/-yPOqDn6OFwo/UqSelwb6R8I/AAAAAAAAAhw/P42bDFaffjg/s1600/cp.png)

Above picture represent that content provider is using to  connect with the database from activity. It is use to update, insert,delete and query the value from table of database.
  <provider
            android:authorities="com.example.provider.College"
android:name=".StudentProvider"/>
