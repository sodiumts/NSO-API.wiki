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
   "client_id": "{ClientID}",
   "redirect_uri": "npf{ClientID}://auth",
   "response_type": "session_token_code",
   "scope": "openid user user.birthday user.mii user.screenName",
   "session_token_code_challenge": "{SHA-256_key}",
   "session_token_code_challenge_method": "S256",
   "state": "{Rand_Key}",
   "theme": "login_form"
}

```
### Parameter explanation:

**"client_id"** - Seems to be the identifier for the server to know that the link is being accessed from the Nintendo app. Always is `71b963c1b7b6d119` if sent from the Android app. Replace `{ClientID}` in the parameters with `71b963c1b7b6d119`\
 \
**"redirect_uri"** - The redirect link for authorization to the API. Has to have the same `{ClientID}` as the `client_id` parameter. In the final redirect link in the parameter should look like this: `npf71b963c1b7b6d119://auth`\
\
**"session_token_code_challenge"** - Generated SHA-256 key that is base64 url safe encoded.\
\
**"state"** - Randomly generated 50 characters long key consisting of ASCII characters.
### Final link example:
```
https://accounts.nintendo.com/connect/1.0.0/authorize?
state=jJlNyeqgqyskPWKPSewCnxVgBcRcceJiFZogpzgYyLHDjbCRCH
&redirect_uri=npf71b963c1b7b6d119://auth
&client_id=71b963c1b7b6d119&scope=openid use user.birthda user.mii user.screenName
&response_type=session_token_code
&session_token_code_challenge=_Xq8kA3IkUDrr3ZFJffdtobmWlIrOtV16Np83bj1Gnc
&session_token_code_challenge_method=S256
&theme=login_form
``` 
### What to do after acquiring the link
Open it. Once you open it, it will redirect you to the Nintendo login website and ask you to log into your Nintendo account. Once you login, right-click the select this account button and copy link address.\
![](https://i.imgur.com/2uqEBPN.png)\
### Link example:
```
npf71b963c1b7b6d119://auth#
session_state=0188e67be7965f19c932afaac348d6f4e35a727c392f9fafd119346f5aa8851f
&session_token_code=eyJhbGciOiJIUzI1NiJ9.eyJhdWQiOiI3MWI5NjNjMWI3YjZkMTE5Iiwic3ViIjoiNDFiMTZmYmQ5ZTBhMTIwMyIsImlzcyI6Imh0dHBzOi8vYWNjb3VudHMubmludGVuZG8uY29tIiwiaWF0IjoxNjc5NDE2MTU3LCJzdGM6c22A5SpbMCw4LDksMTcsMjNdLCJ0eXAiOiJzZXNzaW9uX3Rva2VuX2NvZGUiLCJzdGM6YyI6IlhERlZLT0duT2RRbzVRZUx4NDJWU2Y1d2RNbDFPZTBZUm03R0VEd3ZqeTgiLCJleHAiOjE2Nzk0MTY3NTcsImp0aSI6IjcyNzQzNDgxNTkyIiwic3RjOm0iOiJTMjU2In0.ph0I7Nj2yI7tlVR3-kUw74iVKDu69pkn7-1chmtWFhE
&state=kFxEoVGcywIHVAIXMCBkYfPcBzrDjhCjSYOVjRcfYkMNlXvXQI
```
After acquiring the link, extract the `"session_token_code"` parameter.
## **2. Generate a session_token.** 
To acquire the next few authorization tokens you will need to have the `session_token`. To acquire the token you have to send a `GET` request to https://accounts.nintendo.com/connect/1.0.0/api/session_token \
### Body of the `GET` request:
```json
{
   "client_id":"{ClientID}",
   "session_token_code":"{session_token_code}",
   "session_token_code_verifier":"{verifier}"
}
```
### Parameter explanation:
**client_id** - The same `{ClientID}` that was used in step 1. Replace `{ClientID}` with, in my case `71b963c1b7b6d119` \\
