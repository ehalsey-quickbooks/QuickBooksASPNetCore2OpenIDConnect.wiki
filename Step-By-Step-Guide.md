## Create a new .NET Core Web App Visual Studio Project
This step by step assumes you are using [Visual Studio 2017 version 15.3](https://www.visualstudio.com/en-us/news/releasenotes/vs2017-relnotes)
![Project Picker](https://user-images.githubusercontent.com/14900980/30434721-d2043ca8-991c-11e7-9289-5f4237408978.png)

## Select Web Application 
(1) Make sure to select Web Application and .NET Core and ASP.NET Core 2.0 are selected then 
(2) Click Change Authentication
![Choose Web Application](https://user-images.githubusercontent.com/14900980/30442625-d8623824-9931-11e7-9284-46fe8c2cffc4.png)

## Select Individual User Accounts.
This will add the required middleware, database tables and pages/controllers for user management
![Change auth](https://user-images.githubusercontent.com/14900980/30434742-d25d3d08-991c-11e7-91e0-475010a488b0.png)

## Edit Startup.cs
### Add using statement
```csharp
using Microsoft.IdentityModel.Protocols.OpenIdConnect;
```
### Add OpenId Connect Middleware
Add the code below to the ConfigureServices method to configure the OpenId Connect Provider so that we can use single sign-on (SSO) to the Intuit OAuth 2.0 server.  It should be placed above the services.AddMvc() line.  
```csharp
            services.AddAuthentication(sharedOptions => { })
                .AddCookie()
                .AddOpenIdConnect("QuickBooks", "QuickBooks", openIdConnectOptions =>
                {
                    openIdConnectOptions.Authority = "QuickBooks";
                    openIdConnectOptions.UseTokenLifetime = true;
                    openIdConnectOptions.ClientId = ""; //client id & client secret need to be set w/ your app keys
                    openIdConnectOptions.ClientSecret = "";
                    openIdConnectOptions.ResponseType = OpenIdConnectResponseType.Code;
                    openIdConnectOptions.MetadataAddress = "https://developer.api.intuit.com/.well-known/openid_sandbox_configuration/";    //development path
                    openIdConnectOptions.ProtocolValidator.RequireNonce = false;
                    openIdConnectOptions.SaveTokens = true;
                    openIdConnectOptions.GetClaimsFromUserInfoEndpoint = true;
                    openIdConnectOptions.Scope.Add("openid");
                    openIdConnectOptions.Scope.Add("phone");
                    openIdConnectOptions.Scope.Add("email");
                    openIdConnectOptions.Scope.Add("address");
                    openIdConnectOptions.Scope.Add("com.intuit.quickbooks.accounting");
                    openIdConnectOptions.Scope.Add("com.intuit.quickbooks.payment");
                });
```
Make sure to set openIdConnectOptions.ClientId and openIdConnectOptions.ClientSecret with your app ClientId and ClientSecret from the [Intuit Developer Portal](https://developer.intuit.com/v2/ui#/app/dashboard)
![Copy ClientId & ClientSecret](https://user-images.githubusercontent.com/14900980/30444095-a067682c-9936-11e7-9747-0f55b22063d7.png)

## Add the Redirect URI
Run the web app and copy your web apps' URL (it may be different than what you see in the screenshot).  
(2) Add your web apps URL plus /signin-oidc to the list of Redirect URI's on the developer portal
![Redirect URI](https://user-images.githubusercontent.com/14900980/30437838-7f368a64-9924-11e7-975e-e98a69576583.png)
**NOTE:** The /signin-oidc is a magic path used by the OpenId Connect middleware for the callback from Intuit.

## Test Single Sign-On
You will now be able to click the Log in link on your web app and you should see QuickBooks under the Use another service to log in.
![Use another service to log in](https://user-images.githubusercontent.com/14900980/30434740-d258e88e-991c-11e7-9ee9-f0b2eb0485d1.png)

Log in to QBO
![Log in to QuickBooks](https://user-images.githubusercontent.com/14900980/30434741-d25c2968-991c-11e7-9eca-e579e771bb50.png)

Select your company
![Select QuickBooks company](https://user-images.githubusercontent.com/14900980/30434738-d248148c-991c-11e7-9735-38ae54b1af5b.png)

Authorize your app
![Authorize app](https://user-images.githubusercontent.com/14900980/30434737-d2469b16-991c-11e7-9b5a-ee3a09fa451c.png)

**NOTE** The first time you run your web app you will need to Apply Migrations.  This creates the tables for Identity.  Click Apply Migrations and refresh the page.
![Apply migrations](https://user-images.githubusercontent.com/14900980/30434735-d24245c0-991c-11e7-8fba-d5fd91055b3f.png)

Register your new account in your web app.  This creates a user and maps the QuickBooks user to that user account
![Register your new account](https://user-images.githubusercontent.com/14900980/30434736-d245d50a-991c-11e7-8707-94cbfe5a81e9.png)

You can confirm your log in as it will show your email in the upper right hand corner (1).  Click on your email address to view your account details.
![confirm your log in](https://user-images.githubusercontent.com/14900980/30434734-d241a890-991c-11e7-9fd6-5683b62962f1.png)

Verify that the new account is mapped to QBO (1)
![Verify that the new account is mapped](https://user-images.githubusercontent.com/14900980/30434731-d22fb220-991c-11e7-909a-6cc7b536ecda.png)

## Now What?
This is great but normally you want to do something in QBO now that we have authenticated and authorized with Intuit.  Most API calls require an access token that proves we have been authenticated and authorized to call the API.  Fortunately the OpenId Connect Provider automatically provides the access token and refresh token via the OpenId Connect authorization flow.  [Details on OpenId Connect flow](https://developer.intuit.com/docs/0100_quickbooks_online/0100_essentials/000500_authentication_and_authorization/implement_single_sign-on_with_openid).

## Update External Login to Save Tokens
One line needs to be added so that the tokens received as part of the authorization flow are saved when someone logs in.

Add the following line to the OnGetCallbackAsync method in the /Pages/Account/ExternalLogin.cshtml.cs file.
```csharp
await _signInManager.UpdateExternalAuthenticationTokensAsync(info);
```
should now look like
![OnGetCallbackAsync code](https://user-images.githubusercontent.com/14900980/30439846-bcc9d598-9929-11e7-9383-d0e39fbfba36.png)

## Delete New Account from Identity Database
Since our account has already been registered, we will want to delete it so we can re-register in order to verify we are saving the tokens now.

### Find and delete the user created in the identity database AspNetUsers table
1. Open appSettings.json
2. Find the database specified in the DefaultConnection string
3. Expand the database
![Identity Database](https://user-images.githubusercontent.com/14900980/30440689-279325c6-992c-11e7-8a1a-ffe4760f2c15.png)

### Delete the account from the AspNetUsers table
![AspNetUsers table](https://user-images.githubusercontent.com/14900980/30440690-27967690-992c-11e7-9e3a-35b6e5b62b17.png)

## Register Again
1. Run your web app
2. Log in via QuickBooks option
3. Authenticate and authorize
4. Confirm you are logged in

## Review the tokens
Now that we've added the code to save your QBO tokens you'll be able to see them in the AspNetUserTokens table
![AspNetUserTokens](https://user-images.githubusercontent.com/14900980/30437844-80a649ca-9924-11e7-8ec5-572c30a486ff.png)

## Add Code to Show Customers
Now that we have saved our access token we can use them to make an QBO API call

### Add Class File for Customer Related POCO Classes
Later we'll use NewtonSoft Json library to convert the Json we get back from QBO in to C# classes so that they are easier to work with.

I like using [json2csharp](http://json2csharp.com/) to automatically generate C# classes from Json samples.  You could of course build these classes manually or extract the data you want from the Json string if you prefer.

You can get sample Json using the [QBO API Exporer](https://developer.intuit.com/v2/apiexplorer?apiname=V3QBO).  Our web app is going to query customers using the /query API endpoint.  Execute a query using the API Explorer so we can then copy and paste the query results in to [json2csharp](http://json2csharp.com/).
![API Explorer](https://user-images.githubusercontent.com/14900980/30434725-d219048a-991c-11e7-896d-1b9140da713a.png)

Paste results in json2csharp and click Generate
![json2csharp](https://user-images.githubusercontent.com/14900980/30434722-d2064caa-991c-11e7-990d-a525944d7725.png)

Copy and paste the generated C# sharp code in to a new class file in your project
![POCO Class](https://user-images.githubusercontent.com/14900980/30434726-d2194b20-991c-11e7-82f7-d1da7954991e.png)

Add a Razor Page where we'll display our QuickBook customers
![Add New Item](https://user-images.githubusercontent.com/14900980/30445825-2cf7a176-993c-11e7-9e6a-51f139f28e11.png)

[Index.cshtml](https://github.com/ehalsey-quickbooks/QuickBooksASPNetCore2OpenIDConnect/blob/master/QuickBooksASPNetCore2OpenIDConnect/Pages/QuickBooks/Customer/Index.cshtml)
```csharp
@page
@model IndexModel
@{
}
@foreach (var customer in Model.Customers)
{
    @customer.DisplayName<br />
}
```

[Index.cshtml.cs](https://github.com/ehalsey-quickbooks/QuickBooksASPNetCore2OpenIDConnect/blob/master/QuickBooksASPNetCore2OpenIDConnect/Pages/QuickBooks/Customer/Index.cshtml.cs)

The Razor page is pretty self explanatory but let's take a look at the code in the code behind.

The ```OnGetAsync(string realmId)``` method contains the code that makes an HttpWebRequest to the QBO API using the access token. [OnGetAsync](https://github.com/ehalsey-quickbooks/QuickBooksASPNetCore2OpenIDConnect/blob/c913f88d2c978951f7e41b9b269bbc9ee84c6740/QuickBooksASPNetCore2OpenIDConnect/Pages/QuickBooks/Customer/Index.cshtml.cs#L33)

Your solution should now look like
![Added Razor page](https://user-images.githubusercontent.com/14900980/30445824-2ceab7cc-993c-11e7-841e-6e53cc35b4f3.png)

## Verify API Call is Working
Now if you run your web app and navigate to /QuickBooks/Customer?RealmId=[your company/realm id] you should see a list of customers from your company
![Web App showing customers from QuickBooks](https://user-images.githubusercontent.com/14900980/30434724-d20f8202-991c-11e7-8563-677a87a76c29.png)

That's all there is to it.  Please leave comments and let me know if you have any suggestions or questions.


