# About the Nintendo Switch Online REST API

This article describes how to use the reverse engineered REST API that the Nintendo Switch Online mobile app uses to communicate and acquire data with. 

This documentation will include the following:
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

**"client_id"** - Seems to be the identifier for the server to know that the link is being accessed from the Nintendo app. The `{ClientID}` always is `71b963c1b7b6d119` if sent from the Android app. Replace `{ClientID}` in the parameters with `71b963c1b7b6d119`\
 \
**"redirect_uri"** - The redirect link for authorization to the API. Has to have the same `{ClientID}` as the `client_id` parameter. In the final redirect link in the parameter should look like this: `npf71b963c1b7b6d119://auth`\
\
**"session_token_code_challenge"** - Generated SHA-256 key that is base64 url safe encoded. **Save the randomized key that was used to generate the SHA-256 key, since it will be used in step 2.**\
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
To acquire the next few authorization tokens you will need to have the `session_token`. To acquire the token you have to send a `GET` request to https://accounts.nintendo.com/connect/1.0.0/api/session_token 
### Body of the `GET` request:
```json
{
   "client_id":"{ClientID}",
   "session_token_code":"{session_token_code}",
   "session_token_code_verifier":"{verifier}"
}
```
### Parameter explanation:
**"client_id"** - The same `{ClientID}` that was used in step 1. Replace `{ClientID}` with , in my case `71b963c1b7b6d119`  
\
**"session_token_code"** - The `"session_token_code"` acquired from step 1. at the very end. Replace `{session_token_code}` with `"session_token_code"`  
\
**"session_token_code_verifier"** - The randomized key that was used to generate the SHA-256 key in step 1. Replace `{verifier}` with the key.

### Example response:
```json
{
    "code": "eyJhbGciOiJIUzI1NiJ9.eyJpYXQiOjE2NzkzMzkyMDYsImF1ZCI6IjcxYjk2M2MxYjdiNmQxMTkiLCJleHAiOjE2NzkzNDI4MDYsInN1YiI6IjQxYjE2ZmJkOWUwYTEyMDMiLCJhYzpzY3AiOlswLDgsOSwxNywyM10sImp0aSI6IjcyNjk0NDQ3NzgwIiwidHlwIjoiY29kZSIsImlzc5Y2iSh0dHBzOi8vYWNjb3VudHMubmludGVuZG8uY29tIn0.zK-L2xcDiOZRuriT2FEmo2BWS-GcU7i5YLhytoJyiVU",
    "session_token": "eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwczovL2FjY291bnRzLm5pbnRlbmRvLmNvbSIsInN12S45cCI6WzAsOCw5LDE3LDIzXSwidHlwIjoic2Vzc2lvbl90b2tlbiIsImp0aSI6MTE3MjI4ODc0OTEsInN1YiI6IjQxYjE2ZmJkOWUwYTEyMDMiLCJhdWQiOiI3MWI5NjNjMWI3YjZkMTE5IiwiZXhwIjoxNzQyNDExMjA2LCJpY52G2SE2NzkzMzkyMDZ9.sLevP_1vL6lsyIC-UdWJZxDXplnUlrvs79hQhxjYx5M"
}
```
The important parameter in the response is `"session_token"`. This will be used in the next steps to acquire further keys for authorization.\
**The session_token is valid for 63072000 seconds (2 years) so you don't have to go through this process every time you wish to use the NSO API.**
## **3. Acquire the access_token**
 In order to be able to use the API further nintendo requires the `access_token`. In order to acquire the `access_token` by sending a `POST` request to https://accounts.nintendo.com/connect/1.0.0/api/token
### Header of the `POST` request:
```json
{
   "Headers Host":"accounts.nintendo.com",
   "Content-Type":"application/json; charset=utf-8",
   "Accept":"application/json",
   "Accept-Language":"en-US",
   "Accept-Encoding":"gzip, deflate"
}
```
### Body of the `POST` request:
```json
{
    "client_id": "{ClientID}",
    "grant_type": "urn:ietf:params:oauth:grant-type:jwt-bearer-session-token",
    "session_token": "{session_token}"
}
```
### Parameter explanation:
**"client_id"** - The same `{ClientID}` that was used in step 1. and 2. Replace `{ClientID}` with, in my case `71b963c1b7b6d119`  
\
**"session_token"** - The `session_token` acquired in step 2. Replace `{session_token}` with the `session_token` 
### Example response:
```json
{
   "access_token":"eyJhbGciOiJSUzI1NiIsImtpZCI6ImI4ODk1YTc2LWIyMWQtNDkzNi1iM2M4LTI2ODUyYTBiYTUyZSIsImprdSI6Imh0dHBzOi8vYWNjb3VudHMubmludGVuZG8uY29tLzEuMC4wL2NlcnRpZmljYXRlcyJ9.eyJzdWIiOiI0MWIxNmZiZDllMGExMjAzIiwiaWF0IjoxNjc5MzM5MjA2LCJleHAiOjE2NzkzNDAxMDYsImFjOnNjcCI6WzAsOCw5LDE3LDIzXSwiYWM6Z3J0Ijo2NCwiaXNzIjoiaHR0cHM6Ly9hY2NvdW50cy5uaW50ZW5kby5jb20iLCJhdWQiOiI3MWI5NjNjMWI3YjZkMTE5IiwianRpIjoiY2QzMmEyMmMtOTI3NS00YmY4LThjMmUtNzUyNTJhNGVmOGRiIiwidHlwIjoidG9rZW4ifQ.D1tUDg23B_L3sPaxOOdZOBxb9SN8j1Tc7gMvbdTDclCATg4o2ezhWm__CQd9QLKjLZXi_w6bxQiY4ooILB_StuM7Z8cREdbfOlzk54NopPxn81lViLFNzwQJ1UYg4mLO7Icm3epuKTJvW9YwzNVVJ3OZ1vUmA2fv_-8-BpyEYI3T0vFaOJwuKYb0FKgjtJhyCsiuA-3yqtV76HnLF2aHtQc_XPBIxjR7zgB3jpWNWs7sxGbZckiBug10vMCieE6nqAPxq0FmIo0WmjRBRe3fEXknukgjxzsrfURX-7lecFj8mwsYyh0yG9yfEmjqvRsujuKUO4YhrUSdcLcCKjEtuA",
   "expires_in":900,
   "id_token":"eyJraWQiOiI4OWM5YWE2NS05YTVhLTRlODItOGMzMS1lNmFmNDE3MDBhMDUiLCJhbGciOiJSUzI1NiIsImprdSI6Imh0dHBzOi8vYWNjb3VudHMubmludGVuZG8uY29tLzEuMC4wL2NlcnRpZmljYXRlcyJ9.eyJzdWIiOiI0MWIxNmZiZDllMGExMjAzIiwiaWF0IjoxNjc5MzM5MjA2LCJleHAiOjE2NzkzNDAxMDYsImNvdW50cnkiOiJMViIsImlzcyI6Imh0dHBzOi8vYWNjb3VudHMubmludGVuZG8uY29tIiwianRpIjoiNDQxNTU0NmYtMTU5Mi00YjI4LThmN2UtMzJjMzhlYjEzYTgwIiwiYXRfaGFzaCI6IllTeS1XN3lLeVRaRmNBSzFZOURnekEiLCJhdWQiOiI3MWI5NjNjMWI3YjZkMTE5IiwidHlwIjoiaWRfdG9rZW4ifQ.RzgZUY-AiGQ8axCwEePhooui2CZCX4GwBQorQyob3y4A5YZwex8InXj3l_wK5or8VlpWIaADn1Wh1ItEylqF68k7H8z9SB9d3D_vqjbonUdh4FsakkZTQahF-uHbVnfeiUMbcyBAQcOAhzlsAaqkrNrUJ-IV2nEgK6ccGQ81XXurPGaixhpfkuMTmZBPfYA1ORYeQJD_183kPO50j1t8YpIWXKFwnpTiDII66zBJJmPStYdc4BbKSqNLhtR_mnAU6K2mEONEIP0dJNgOmUFU7L1K4JhS1khdRq9ygDMHN8eXI1431JOErUTwp7OQEXZ86w4BLpVDEJYnhDniJB5TuQ",
   "scope":[
      "openid",
      "user",
      "user.birthday",
      "user.mii",
      "user.screenName"
   ],
   "token_type":"Bearer"
}
```
Both the `"access_token"` and `"id_token"` are used in the API later on, so be sure to save them. \
**The access_token is valid for 900 seconds (15 minutes)**
## **4. Acquire account information for login.** 
To login and acquire the last required key for accessing most parts of the API, nintendo requires a few parameters about the users account. To acquire these parameters a `GET` request has to be sent to https://api.accounts.nintendo.com/2.0.0/users/me
### Header of the `GET` request:
