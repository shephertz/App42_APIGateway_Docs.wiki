## Getting started with API Gateway Management console.

To start with API Gateway, sign in first with the required details i.e. Organization, username and password.

![SignInAPIGateway](image )

After entering all the required details, click on __Sign In__. On successful authentication, you will be redirected to the dashboard. 

## Create API
To create a new API, Navigate to __APIs > Manage__. Click on __Create API__.
 
![CreateAPI](image )

__How to create a Proxy API?__

Choose API Type as Proxy and click on __Create__.
 
![ChooseAPI](image )
 
Enter all the mandatory information i.e. API name, version, Method (SET,PUT, POST, DELETE) , Content Type and Service Endpoint and Click on __Create__.

![CreateProxyAPI](image )


Manage section will show you all your created API’s with their details.

![ManageAPI](image )
 

__How to create a Jar API?__

Select API Type as __JAR__ and click on __Create__.
 
![ChooseAPI](image )

Enter all the mandatory information i.e. Name, Version, Add Method, Content Type and upload your jar file. To get more information on how to write Java API(jar), refer Writing Java API section.
 
![CreateJarAPI](image )

Once you click on __Create__, your API will be created.

__Setting Authentication on API:__

Navigate to __APIs> Settings__ to edit the settings of your API as shown below:

![SettingsAPI](image )
 
Select your API , enable its State (if not enabled), enable Authentication and Select Authentication Policy. (To create Policy Refer Policy Section)


## Policy

__Authentication Policy__:

Navigate to __Policies > Authentication__ and click on __Create Policy__.

![CreatePolicy](image ) 

Enter all the mandatory details and click on __Create__.

![CreatePolicy](image ) 
 
*The above policy is for oAuth type and Grant Type as Client ID. Select Grant Type as Authorization to create Authentication Policy with Grant Type as Authorization. Provide the redirected url which is the location where the user will be redirected after successfully login to your app. For example to get access token for your app in facebook you need to subimt redirected uri which is nothing only the app Domain that you provide when you create your facebook app.

Similarly, Select Auth Type as __Key__ to create a __Key based authentication policy__, as shown below.

![KeyBasedPolicy](image ) 


__Traffic Policy:__

To create a Traffic Policy, navigate to __Policies > Traffic__ and click on __Create Policy__.
 
![CreateTrafficPolicy](image ) 

Enter all the required details and click on __Create__.
 
![CreateTrafficPolicy](image ) 

## IAM

To create an IAM, navigate to __IAMs > Manage__ and click on __Create IAM__.

![CreateIAM](image ) 
 
Enter the __Name__ of IAM and click on __Create__.
 
![CreateIAM](image ) 

__API Mapping:__

For API Mapping, navigate to __IAMs > API Mapping__. Select your IAM and click on __Map API__ as shown below.

![MapAPI](image ) 


Select IAM, API, Traffic Policy ,Price and then Click on __Submit__.

![SubmitIAM](image ) 


## Rules

Before creating a rule, you need to upload jar from __Rules > Upload Jar__. Choose the jar and click on __Upload__.(To create Rules Jar Refer Writing Rules ).

![UploadJar](image ) 

Once the jar has been successfully uploaded, navigate to __Rules > Manage__ and click on __Create Rule__.
 
![CreateRule](image ) 

Provide Name for the Rule, Select Method on which you want to apply Rules, Provide the condition , Select your rules jar file , select your Type i.e. Pre or Post and then select the jar executor class.

![CreateRule](image )  

To attach rules, navigate to __Rules > Attach__. Select API and Rules (Pre/Post) and click on __Submit__.

![AttachRule](image ) 

## Generate Code

If you want to generate the code, navigate to __Generate Code__. Here, select the API and required platform (Android, Java, C#, Flash etc.) and click on __Generate__.

![GenerateCode](image )
 
## Test API & View Specs:

After performing all the above steps, to test the created API and view its specifications, navigate to __Test API & View Specs__ and choose API.

![TestAPI](image ) 

## Dashboard

Navigate to __Dashboard > Summary__ and you can view all the information related to Average request time, API Calls Report etc. on filter basis.

![Dashboard](image ) 
 
