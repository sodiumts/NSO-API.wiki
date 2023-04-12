# `https://accounts.nintendo.com` endpoints
This page for the documentation will describe the behavior of the endpoints for `https://accounts.nintendo.com/`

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
The request requires a `POST` type request with a client id that can stay as `71b963c1b7b6d119` and a `session_token` acquired from the [/connect/1.0.0/api/session_token](https://github.com/sodiumts/NSO-API/wiki/accounts.nintendo.com/#connect100apisession_token) endpoint.


