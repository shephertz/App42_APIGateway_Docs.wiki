## Getting started with API Gateway Management console.

To start with API Gateway, sign in first with the required details i.e. Organization, username and password.

![SignInAPIGateway](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/Gettingstarted.png)

After entering all the required details, click on __Sign In__. On successful authentication, you will be redirected to the dashboard. 

## Create API
To create a new API, Navigate to __APIs > Manage__. Click on __Create API__.
 
![CreateAPI](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/CreateAPI.png)

## How to create a Proxy API?

Choose API Type as Proxy and click on __Create__.
 
![ChooseAPI](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/CreateProxyAPI.png)
 
Enter all the mandatory information i.e. API name, version, Method (SET,PUT, POST, DELETE) , Content Type and Service Endpoint and Click on __Create__.

![CreateProxyAPI](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/CreateProxyAPI11.png)

Manage section will show you all your created API’s with their details.

![ManageAPI](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/ManageAPI.png)
 

## How to create a JAVA API?

Select API Type as __JAR__ and click on __Create__.
 
![ChooseAPI](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/JarAPI.png)

Enter all the mandatory information i.e. Name, Version, Add Method, Content Type and upload your jar file. To get more information on how to write Java API(jar), refer [Writing Java API section](https://github.com/shephertz/App42_APIGateway_Docs/wiki/Writing-Java-API)
 
![CreateJarAPI](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/CreateJarAPI.png)

Once you click on __Create__, your API will be created.

__Setting Authentication on API:__

Navigate to __APIs> Settings__ to edit the settings of your API as shown below:

![SettingsAPI](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/APISettings.png)
 
Select your API , enable its State (if not enabled), enable Authentication and Select Authentication Policy. (To create Policy [Refer Policy Section )] (https://github.com/shephertz/App42_APIGateway_Docs/wiki/Getting-started-with-API-Gateway-Management-console#policy)


## Policy

__Authentication Policy__:

Navigate to __Policies > Authentication__ and click on __Create Policy__.

![CreatePolicy](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/AuthPolicy.png) 

Enter all the mandatory details and click on __Create__.

![CreatePolicy](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/CreateAuthPolicy.png) 
 
*The above policy is for oAuth type and Grant Type as Client ID. Select Grant Type as Authorization to create Authentication Policy with Grant Type as Authorization. Provide the redirected url which is the location where the user will be redirected after successfully login to your app. For example to get access token for your app in facebook you need to subimt redirected uri which is nothing only the app Domain that you provide when you create your facebook app.

Similarly, Select Auth Type as __Key__ to create a __Key based authentication policy__, as shown below.

![KeyBasedPolicy](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/KeyAuthPolicy.png) 


__Traffic Policy:__

To create a Traffic Policy, navigate to __Policies > Traffic__ and click on __Create Policy__.
 
![CreateTrafficPolicy](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/TrafficPolicy.png) 

Enter all the required details and click on __Create__.
 
![CreateTrafficPolicy](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/CreateTrafficPolicy.png) 

## IAM

To create an IAM, navigate to __IAMs > Manage__ and click on __Create IAM__.

![CreateIAM](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/IAM.png) 
 
Enter the __Name__ of IAM and click on __Create__.
 
![CreateIAM](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/CreateIAM.png) 

__API Mapping:__

For API Mapping, navigate to __IAMs > API Mapping__. Select your IAM and click on __Map API__ as shown below.

![MapAPI](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/MapAPI.png) 


Select IAM, API, Traffic Policy ,Price and then Click on __Submit__.

![SubmitIAM](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/APIMap.png) 


## Rules

Before creating a rule, you need to upload jar from __Rules > Upload Jar__. Choose the jar and click on __Upload__.(To create Rules Jar [Refer Writing Rules )](https://github.com/shephertz/App42_APIGateway_Docs/wiki/Basic-Concepts#rules).

![UploadJar](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/UploadJar.png) 

Once the jar has been successfully uploaded, navigate to __Rules > Manage__ and click on __Create Rule__.
 
![CreateRule](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/CreateRule.png) 

Provide Name for the Rule, Select Method on which you want to apply Rules, Provide the condition , Select your rules jar file , select your Type i.e. Pre or Post and then select the jar executor class. Click on __Create__.

![CreateRule](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/CreateRule11.png)  

To attach rules, navigate to __Rules > Attach__. Select API and Rules (Pre/Post) and click on __Submit__.

![AttachRule](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/AttachRule.png) 

## Generate Code

If you want to generate the code, navigate to __Generate Code__. Here, select the API and required platform (Android, Java, C#, Flash etc.) and click on __Generate__.

![GenerateCode](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/GenerateCode.png)
 
## Test API & View Specs:

After performing all the above steps, to test the created API and view its specifications, navigate to __Test API & View Specs__ and choose API.

![TestAPI](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/TestAPI.png) 

## Dashboard

Navigate to __Dashboard > Summary__ and you can view all the information related to Average request time, API Calls Report etc. on filter basis.

![Dashboard](https://github.com/shephertz/App42_APIGateway_Docs/blob/master/Screenshots/DashBoard.png) 
 