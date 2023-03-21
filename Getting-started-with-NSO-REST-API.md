# About the Nintendo Switch Online REST API

This article describes how to use the reverse engineered REST API that the Nintendo Switch Online mobile app uses to communicate and acquire data with. 

In this documentation there will be:
* Required parameters for headers and bodies of requests.
* Example responses from the NSO API. 
* API token descriptions

***
# Acquiring the required API tokens

Nintendo has made it quite difficult to get access to the API outside of the Nintendo Switch Online mobile app, so the process of acquiring valid tokens to use the API is quite convoluded. In this section the process of acquiring the keys will be explained.

## **1. Generate an authorization link for the NSO app.** 
The link that needs to be acquired has to have these parameters:
```json
{
   "client_id": {ClientID},
   "redirect_uri": "npf{ClientID}://auth",
   "response_type": "session_token_code",
   "scope": "openid user user.birthday user.mii user.screenName",
   "session_token_code_challenge": {SHA-256_key},
   "session_token_code_challenge_method": "S256",
   "state": {Rand_Key},
   "theme": "login_form"
}

```
### Parameter explanation:

**"client_id"** - Seems to be the identifier for the server to know that the link is being accessed from the Nintendo app. Always is `71b963c1b7b6d119` if sent from the Android app. Replace `{ClientID}` in the parameters with `71b963c1b7b6d119`\
**"redirect_uri"** - The redirect link for authorization to the API. Has to have the same `{ClientID}` as the `client_id` parameter. In the final redirect link in the parameter should look like this: `npf71b963c1b7b6d119://auth`\
**"session_token_code_challenge"** - Generated SHA-256 key that is base64 url safe encoded.\
**"state"** - Randomly generated 50 characters long key consisting of ASCII characters.\
### Final link example
```
https://accounts.nintendo.com/connect/1.0.0/authorize?
state=jJlNyeqgqyskPWKPSewCnxVgBcRcceJiFZogpzgYyLHDjbCRCH
&redirect_uri=npf71b963c1b7b6d119://auth
&client_id=71b963c1b7b6d119&scope=openid user user.birthday user.mii user.screenName
&response_type=session_token_code
&session_token_code_challenge=_Xq8kA3IkUDrr3ZFJffdtobmWlIrOtV16Np83bj1Gnc
&session_token_code_challenge_method=S256
&theme=login_form
``` 


