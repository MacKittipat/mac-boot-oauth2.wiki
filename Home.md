# Oauth2

## Definitions
* **Resource Owner** : User who own resource
* **Resource Server** : Server which store protected resource
* **Authorization Server** : Server which managing authorization and create token
* **Client** : Web, Mobile Application that require protected resource

![](https://github.com/MacKittipat/macoauth2/blob/master/resource/Overview.png)

## Grant Type
* **authorization_code** : Redirect to Facebook, Google to authorize and then redirect back with authorization code.
* **implicit** : Similar to `authorization_code` but for client app that cannot store client secret such as JS app.
* **password** : Require user credential to authorize in Authorization server.
* **client_credentials** : For server to server authorization. Not require user credential.
* **refresh_token**

## Reference 
* https://www.slideshare.net/aaronpk/an-introduction-to-oauth-2/48-aaronpkoauth2_aaronpk
* https://www.slideshare.net/prabathsiriwardena/api-security-patterns-and-practices
