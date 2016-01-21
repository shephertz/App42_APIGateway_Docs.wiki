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