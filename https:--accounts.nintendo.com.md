# `https://accounts.nintendo.com` endpoints
This page for the documentation will describe the behavior of the endpoints for `https://accounts.nintendo.com/`\
At the end of this page there is also a single endpoint for `https://api.accounts.nintendo.com/2.0.0/users/me` since its still an account api, but is a newer version and the link is a bit different from `https://accounts.nintendo.com/`

***
## `/connect/1.0.0/api/session_token`
This endpoint is necessary for the login process to get access to the full API and is used to get the `session_token`. This endpoint requires a `POST` request with a `session_token_code` from the link generated on the "Select this account" button after logging in as described in [Getting started with NSO REST API](https://github.com/sodiumts/NSO-API/wiki/Getting-started-with-NSO-REST-API) step #1. The `verifier` is a seed that was used to generate the `session_token_code_challenge` as described in the same section of the document. 'client_id' stays always the same: `71b963c1b7b6d119` \
The `POST` request response is a `session_token` that is used further in the login process.  

### Example body of `POST` request:
```json
{
   "client_id":"{ClientID}",
   "session_token_code":"{session_token_code}",
   "session_token_code_verifier":"{verifier}"
}
``` 
### Example response of `POST` request:
```json
{
    "code": "eyJhbGciOiJIUzI1NiJ9.eyJpYXQiOjE2NzkzMzkyMDYsImF1ZCI6IjcxYjk2M2MxYjdiNmQxMTkiLCJleHAiOjE2NzkzNDI4MDYsInN1YiI6IjQxYjE2ZmJkOWUwYTEyMDMiLCJhYzpzY3AiOlswLDgsOSwxNywyM10sImp0aSI6IjcyNjk0NDQ3NzgwIiwidHlwIjoiY29kZSIsImlzc5Y2iSh0dHBzOi8vYWNjb3VudHMubmludGVuZG8uY29tIn0.zK-L2xcDiOZRuriT2FEmo2BWS-GcU7i5YLhytoJyiVU",
    "session_token": "eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwczovL2FjY291bnRzLm5pbnRlbmRvLmNvbSIsInN12S45cCI6WzAsOCw5LDE3LDIzXSwidHlwIjoic2Vzc2lvbl90b2tlbiIsImp0aSI6MTE3MjI4ODc0OTEsInN1YiI6IjQxYjE2ZmJkOWUwYTEyMDMiLCJhdWQiOiI3MWI5NjNjMWI3YjZkMTE5IiwiZXhwIjoxNzQyNDExMjA2LCJpY52G2SE2NzkzMzkyMDZ9.sLevP_1vL6lsyIC-UdWJZxDXplnUlrvs79hQhxjYx5M"
}
```
**The session_token is valid for 63072000 seconds (2 years)**

***
## `/connect/1.0.0/api/token`
This endpoint is used to generate an `access_token` and an `id_token` that is used for the login process and to access the information of the user that the token was acquired from. This endpoint also returns the time the tokens are valid for. \
The request requires a `POST` type request with a client id that can stay as `71b963c1b7b6d119` and a `s ession_token` acquired from the [/connect/1.0.0/api/session_token](https://github.com/sodiumts/NSO-API/wiki/https:--accounts.nintendo.com#connect100apisession_token) endpoint.
### Example body of `POST` request:
```json
{
    "client_id": "71b963c1b7b6d119",
    "grant_type": "urn:ietf:params:oauth:grant-type:jwt-bearer-session-token",
    "session_token": "eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwczovL2FjY291bnRzLm5pbnRlbmRvLmNvbSIsInN0OnNjcCI6WzAsOCw5LDE3LDIzXSwidHlwIjoic2Vzc2lvbl90b2tlbiIsImp0aSI6MTE3MjI4ODc0OTEsInN1YiI6IjQxYjE2ZmJkOWUwYTEyMDMiLCJhdWQiOiI3MWI5NjNjMWI3YjZkMTE5IiwiZXhwIjoxNzQyNDExMjA2LCJpYXQiOjE2NzkzMzkyMDZ9.sLevP_1vL6lsyIC-UdWJZxDXplnUlrvs79hQhxjYx5M"
}
```
### Example response of `POST` request:
```json
{
    "access_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6ImI4ODk1YTc2LWIyMWQtNDkzNi1iM2M4LTI2ODUyYTBiYTUyZSIsImprdSI6Imh0dHBzOi8vYWNjb3VudHMubmludGVuZG8uY29tLzEuMC4wL2NlcnRpZmljYXRlcyJ9.eyJzdWIiOiI0MWIxNmZiZDllMGExMjAzIiwiaWF0IjoxNjc5MzM5MjAs1S2HAiOjE2NzkzNDAxMDYsImFjOnNjcCI6WzAsOCw5LDE3LDIzXSwiYWM6Z3J0Ijo2NCwiaXNzIjoiaHR0cHM6Ly9hY2NvdW50cy5uaW50ZW5kby5jb20iLCJhdWQiOiI3MWI5NjNjMWI3YjZkMTE5IiwianRpIjoiY2QzMmEyMmMtOTI3NS00YmY4LThjMmUtNzUyNTJhNGVmOGRiIiwidHlwIjoidG9rZW4ifQ.D1tUDg23B_L3sPaxOOdZOBxb9SN8j1Tc7gMvbdTDclCATg4o2ezhWm__CQd9QLKjLZXi_w6bxQiY4ooILB_StuM7Z8cREdbfOlzk54NopPxn81lViLFNzwQJ1UYg4mLO7Icm3epuKTJvW9YwzNVVJ3OZ1vUmA2fv_-8-BpyEYI3T0vFaOJwuKYb0FKgjtJhyCsiuA-3yqtV76HnLF2aHtQc_XPBIxjR7zgB3jpWNWs7sxGbZckiBug10vMCieE6nqAPxq0FmIo0WmjRBRe3fEXknukgjxzsrfURX-7lecFj8mwsYyh0yG9yfEmjqvRsujuKUO4YhrUSdcLcCKjEtuA",
    "expires_in": 900,
    "id_token": "eyJraWQiOiI4OWM5YWE2NS05YTVhLTRlODItOGMzMS1lNmFmNDE3MDBhMDUiLCJhbGciOiJSUzI1NiIsImprdSI6ImhaUs88vYWNjb3VudHMubmludGVuZG8uY29tLzEuMC4wL2NlcnRpZmljYXRlcyJ9.eyJzdWIiOiI0MWIxNmZiZDllMGExMjAzIiwiaWF0IjoxNjc5MzM5MjA2LCJleHAiOjE2NzkzNDAxMDYsImNvdW50cnkiOiJMViIsImlzcyI6Imh0dHBzOi8vYWNjb3VudHMubmludGVuZG8uY29tIiwianRpIjoiNDQxNTU0NmYtMTU5Mi00YjI4LThmN2UtMAnaUMzhlYjEzYTgwIiwiYXRfaGFzaCI6IllTeS1XN3lLeVRaRmNBSzFZOURnekEiLCJhdWQiOiI3MWI5NjNjMWI3YjZkMTE5IiwidHlwIjoiaWRfdG9rZW4ifQ.RzgZUY-AiGQ8axCwEePhooui2CZCX4GwBQorQyob3y4A5YZwex8InXj3l_wK5or8VlpWIaADn1Wh1ItEylqF68k7H8z9SB9d3D_vqjbonUdh4FsakkZTQahF-uHbVnfeiUMbcyBAQcOAhzlsAaqkrNrUJ-IV2nEgK6ccGQ81XXurPGaixhpfkuMTmZBPfYA1ORYeQJD_183kPO50j1t8YpIWXKFwnpTiDII66zBJJmPStYdc4BbKSqNLhtR_mnAU6K2mEONEIP0dJNgOmUFU7L1K4JhS1khdRq9ygDMHN8eXI1431JOErUTwp7OQEXZ86w4BLpVDEJYnhDniJB5TuQ",
    "scope": [
        "openid",
        "user",
        "user.birthday",
        "user.mii",
        "user.screenName"
    ],
    "token_type": "Bearer"
}
```
**The access_token is valid for 900 seconds (15 minutes)**
***
## `https://api.accounts.nintendo.com/2.0.0/users/me`
This request returns a json object that has the information of the user that was used to generate the `access_token`. To acquire the user information of the current user of the session, a `POST` request needs to be sent to `https://api.accounts.nintendo.com/2.0.0/users/me` with the `access_token` acquired from the [/connect/1.0.0/api/token](https://github.com/sodiumts/NSO-API/wiki/https:--accounts.nintendo.com#connect100apitoken) endpoint as the Authorization Bearer and a specified host in the header for the request.
### Example header of `POST` request:
```json
{
  "Authorization": "Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6ImI4ODk1YTc2LWIyMWQtNDkzNi1iM2M4LTI2ODUyYTBiYTUyZSIsImprdSI6Imh0dHBzOi8vYWNjb3VudHMubmludGVuZG8uY29tLzEuMC4wL2NlcnRpZmljYXRlcyJ9.eyJzdWIiOiI0MWIxNmZiZDllMGExMjAzIiwiaAis90aAIjoxNjc5MzM5MjA2LCJleHAiOjE2NzkzNDAxMDYsImFjOnNjcCI6WzAsOCw5LDE3LDIzXSwiYWM6Z3J0Ijo2NCwiaXNzIjoiaHR0cHM6Ly9hY2NvdW50cy5uaW50ZW5kby5jb20iLCJhdWQiOiI3MWI5NjNjMWI3aaw2TE5IiwianRpIjoiY2QzMmEyMmMtOTI3NS00YmY4LThjMmUtNzUyNTJhNGVmOGRiIiwidHlwIjoidG9rZW4ifQ.D1tUDg23B_L3sPaxOOdZOBxb9SN8j1Tc7gMvbdTDclCATg4o2ezhWm__CQd9QLKjLZXi_w6bxQiY4ooILB_StuM7Z8cREdbfOlzk54NopPxn81lViLFNzwQJ1UYg4mLO7Icm3epuKTJvW9YwzNVVJ3OZ1vUmA2fv_-8-BpyEYI3T0vFaOJwuKYb0FKgjtJhyCsiuA-3yqtV76HnLF2aHtQc_XPBIxjR7zgB3jpWNWs7sxGbZckiBug10vMCieE6nqAPxq0FmIo0WmjRBRe3fEXknukgjxzsrfURX-7lecFj8mwsYyh0yG9yfEmjqvRsujuKUO4YhrUSdcLcCKjEtuA",
  "Host": "api.accounts.nintendo.com"
}
```
### Example response of `POST` request:
```json
{
    "analyticsOptedIn": true,
    "analyticsOptedInUpdatedAt": 1592808656,
    "analyticsPermissions": {
        "internalAnalysis": {
            "permitted": true,
            "updatedAt": 1592808656
        },
        "targetMarketing": {
            "permitted": true,
            "updatedAt": 1592808656
        }
    },
    "birthday": "2000-03-30",
    "candidateMiis": [],
    "clientFriendsOptedIn": true,
    "clientFriendsOptedInUpdatedAt": 0,
    "country": "LV",
    "createdAt": 1459870741,
    "eachEmailOptedIn": {
        "deals": {
            "optedIn": true,
            "updatedAt": 1494401089
        },
        "survey": {
            "optedIn": true,
            "updatedAt": 1494401089
        }
    },
    "emailOptedIn": true,
    "emailOptedInUpdatedAt": 1459870741,
    "emailVerified": true,
    "gender": "male",
    "id": "41b16fbd9e0a1203",
    "isChild": false,
    "language": "en-US",
    "mii": {
        "clientId": "1cfe3a55ed8924d9",
        "coreData": {
            "4": "H18VCAgAEwgIAgyMBgFpbYpqghQDCwAgZHJERE0AaQBpAAAAAAAAAAAAAAAAAAAA"
        },
        "etag": "7c8d06c2d60ea22f377524c541299240fb7962cf",
        "favoriteColor": "black",
        "id": "96166c38919ae156",
        "imageOrigin": "cdn-mii.accounts.nintendo.com",
        "imageUriTemplate": "https://{imageOrigin}/2.0.0/mii_images{/id}{/etag}.{format}{?type,expression,width,bgColor,clothesColor,cameraXRotate,cameraYRotate,cameraZRotate,characterXRotate,characterYRotate,characterZRotate,lightXDirection,lightYDirection,lightZDirection,lightDirectionMode,splitDepthOffset,splitMode,instanceCount,instanceRotationMode}",
        "storeData": {
            "3": "AwAAQBwbGe8hNjEki8lc2doNUKLA0QAAACxNAGkAaQAAAAAAAAAAAAAAAAAAAF8VAAAfAAJoRBgGNEYUgRIMaA0AACkDUkhQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAI06"
        },
        "type": "profile",
        "updatedAt": 1592808586
    },
    "nickname": "ポルクス",
    "region": null,
    "screenName": "er•••@g••••",
    "timezone": {
        "id": "Europe/Riga",
        "name": "Europe/Riga",
        "utcOffset": "+02:00",
        "utcOffsetSeconds": 7200
    },
    "updatedAt": 1673971594
}
```




