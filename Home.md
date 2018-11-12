**Creating a channel**

**Step 1: Log in to the console**

[Log in to console](https://developers.line.me/console/register/line-login/provider/)

**Step 2: Register as a developer (only on first login)**

Enter your name and email address to create a developer account on the LINE Developers console.

**Step 3: Create a new provider**

Enter a name for the provider. The provider is the entity that offers your app. For example, you can use your own name or the name of your company.

**Step 4: Create a channel**

Enter the required information for your channel. "LINE" or a similar string cannot be included in the channel name.

**Step 5: Confirm**

Confirm that your channel was created.

## [Integrating LINE Login with your web app](https://developers.line.me/en/docs/line-login/web/integrate-line-login/)

**Login flow**

![](https://developers.line.me/media/line-login/integrate-login-web/login-flow-web-0bc4c99d.png)

**Configuring your channel**

Setting redirection URLs

**Making an authorization request**

Example authorization request
>https://access.line.me/oauth2/v2.1/authorize?response_type=code&client_id=1234567890&redirect_uri=https%3A%2F%2Fexample.com%2Fauth&state=12345abcde&scope=openid%20profile&nonce=09876xyz


**Receiving the authorization code**

**code** : Authorization code used to get an access token. Valid for 10 minutes. This authorization code can only be used once.

**state**: `state` parameter included in the authorization URL of original request. Your application should verify that this value matches the one in the original request.


**Getting an access token**

Using function `lineToken(String pCode, String pState)`