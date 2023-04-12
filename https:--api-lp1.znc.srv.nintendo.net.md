# `https://api-lp1.znc.srv.nintendo.net` endpoints
This page of the documentation will describe the behaviour of the endpoints for `https://api-lp1.znc.srv.nintendo.net`.\
 The endpoints for this API path all require a `webApiServerCredential` except the [/v3/Account/Login](https://github.com/sodiumts/NSO-API/wiki/#v3accountlogin) endpoint, which is used to acquire the `webApiServerCredential`

***
## `/v3/Account/Login`
This endpoint is neccesary to acquire the `webApiServerCredential` which will be used in all of the endpoints described in this page as the Authorization Bearer. \
To acquire data from the endpoint a body and a header has to be sent using the `POST` method specifying the current version of the mobile app **(The current latest version is 2.5.0)** and the `id_token` acquired from the [/connect/1.0.0/api/token](https://github.com/sodiumts/NSO-API/wiki/https:--accounts.nintendo.com#connect100apisession_token)