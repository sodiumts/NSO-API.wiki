# `https://api-lp1.znc.srv.nintendo.net` endpoints
This page of the documentation will describe the behaviour of the endpoints for `https://api-lp1.znc.srv.nintendo.net`.\
 The endpoints for this API path all require a `webApiServerCredential` except the [/v3/Account/Login](https://github.com/sodiumts/NSO-API/wiki/#v3accountlogin) endpoint, which is used to acquire the `webApiServerCredential`

***
## `/v3/Account/Login`
This endpoint is neccesary to acquire the `webApiServerCredential` which will be used in all of the endpoints described in this page as the Authorization Bearer. \
To acquire data from the endpoint a body and a header has to be sent using the `POST` method specifying the current version of the mobile app **(The current latest version is 2.5.0)**, the `id_token` acquired from the [/connect/1.0.0/api/token](https://github.com/sodiumts/NSO-API/wiki/https:--accounts.nintendo.com#connect100apisession_token) and used info acquired from the [https://api.accounts.nintendo.com/2.0.0/users/me
](https://github.com/sodiumts/NSO-API/wiki/https:--accounts.nintendo.com#httpsapiaccountsnintendocom200usersme) \
In our case we used an android so the device information will be all android related. It should work on any environment. The `"x-productversion"` is the version of the mobile app and also the, currently 2.5.0 , parameter in "user-agent" has to be changed if the mobile app updates. The app version can be checked in the NSO app details on the PlayStore.

### Example header of `POST` request:
```json
{
  "x-platform" : "Android",
  "x-productversion" : "2.5.0",
  "user-agent" : "com.nintendo.znca/2.5.0(Android/12)"
}
```
### Example body of `POST` request:
```json
{
    "parameter": {
        "f": "10057a2c5275d56500b8d3614aa095f61867eb6616e1374f560353b964ac4a6b82a14941b44026fa711601c9f2afa428f196a189e5540e4416ffda3f4025914ffebd4834ef1711dae7",
        "language": "en-US",
        "naBirthday": "2000-03-30",
        "naCountry": "LV",
        "naIdToken": "eyJraWQiOiI4OWM5YWE2NS05YTVhLTRlODItOGMzMS1lNmFmNDE3MDBhMDUiLCJhbGciOiJSUzI1NiIsImprdSI6Imh0dHBzOi8vYWNjb3VudHMubmludGVuZG8uY29tLzEuMC4wL2NlcnRpZmljYXRlcyJ9.eyJzdWIiOiI0MWIxNmZiZDllASDGASDGjAzIiwiaWF0IjoxNjc5MzM5MjA2LCJleHAiOjE2NzkzNDAxMDYsImNvdW50cnkiOiJMViIsImlzcyI6Imh0dHBzOi8vYWNjb3VudHMubmludGVuZG8uY29tIiwianRpIjoiNDQxNTU0NmYtMTU5Mi00YjI4LThasfgASDGASDYjEzYTgwIiwiYXRfaGFzaCI6IllTeS1XN3lLeVRaRmNBSzFZOURnekEiLCJhdWQiOiI3MWI5NjNjMWI3YjZkMTE5IiwidHlwIjoiaWRfdG9rZW4ifQ.RzgZUY-AiGQ8axCwEePhooui2CZCX4GwBQorQyob3y4A5YZwex8InXj3l_wK5or8VlpWIaADn1Wh1ItEylqF68k7H8z9SB9d3D_vqjbonUdh4FsakkZTQahF-uHbVnfeiUMbcyBAQcOAhzlsAaqkrNrUJ-IV2nEgK6ccGQ81XXurPGaixhpfkuMTmZBPAQJD_183SDGASDGkPO50j1t8YpIWXKFwnpTiDII66zBJJmPStYdc4BbKSqNLhtR_mnAU6K2mEONEIP0dJNgOmUFU7L1K4JhS1khdRq9ygDMHN8eXI1431JOErUTwp7OQEXZ86w4BLpVDEJYnhDniJB5TuQ",
        "requestId": "577a5375-54ce-4836-a57f-a2fe84e76669",
        "timestamp": 1679339202658
    }
}
```
`"language", "naBirthday", "naCountry"` parameters are all acquired from the [https://api.accounts.nintendo.com/2.0.0/users/me
](https://github.com/sodiumts/NSO-API/wiki/https:--accounts.nintendo.com#httpsapiaccountsnintendocom200usersme) uri.\
`"f", "requestID", "timestamp"` parameters in the body have to be acquired from the API described in https://github.com/imink-app/f-API \
`"naIdToken"` is acquired from [/connect/1.0.0/api/token](https://github.com/sodiumts/NSO-API/wiki/https:--accounts.nintendo.com#connect100apisession_token) as the `id_token`
### Example response of `POST` request:
```json
{
    "correlationId": "8e51d11c-0986415e",
    "result": {
        "firebaseCredential": {
            "accessToken": "",
            "expiresIn": 3600
        },
        "user": {
            "etag": "\"44439b277fd74761\"",
            "id": 6433111839604736,
            "imageUri": "https://cdn-image-e0d67c509fb203858ebcb2fe3f88c2aa.baas.nintendo.com/1/4c2cca3cb32744cb",
            "isChildRestricted": false,
            "links": {
                "friendCode": {
                    "id": "1469-4571-0219",
                    "regenerable": true,
                    "regenerableAt": 1491503239
                },
                "nintendoAccount": {
                    "membership": {
                        "active": false
                    }
                }
            },
            "name": "ポルクス",
            "nsaId": "af852e51b34af34a",
            "permissions": {
                "presence": "FRIENDS"
            },
            "presence": {
                "game": {},
                "logoutAt": 0,
                "state": "OFFLINE",
                "updatedAt": 0
            },
            "supportId": "1264-7566-0569-7516-8330-0"
        },
        "webApiServerCredential": {
            "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc0NoaWxkUmaasdasASRlZCI6ZmFsc2UsIm1lbWJlcnNoaXAiOnsiYWN0aXZlIjpmYWxzZX0sImF1ZCI6ImY0MTdlMXRpYmpxZDkxY2g5OXU0OWl3ejVzbjljaHkzIiwiZXhwIjoxNjc5MzQ2NDA4LCAS2waQiOjE2NzkzMzkyMDgsImlzcyI6ImFasWazsAem5jLnNydi5uaW50ZW5kby5uZXQiLCJzdWIiOjY0MzMxMTE4Mzk2MDQ3MzYsInR5cCI6ImlkX3Rva2VuIn0.R4cwYV2V9ZGDSDIqIpwogClFb6--m4inHu0qjb2wbvo",
            "expiresIn": 7200
        }
    },
    "status": 0
}
```
**The `webApiServerCredential` is valid for 7200 seconds (2 hours).**
***
## `/v1/Announcement/List`
The endpoint returns a list of mobile app announcements that inform the user about any potential mobile application updates. It requires the `webApiServerCredential` acquired from [/v3/Account/Login](https://github.com/sodiumts/NSO-API/wiki/https%3A--api-lp1.znc.srv.nintendo.net/_edit#v3accountlogin) as the Authorization Bearer and also requires the same **"x-platform", "x-productversion", "user-agent"** parameters in the header as mentioned in the description for [/v3/Account/Login](https://github.com/sodiumts/NSO-API/wiki/https%3A--api-lp1.znc.srv.nintendo.net/_edit#v3accountlogin)
### Example header of `POST` request:
```json
{
  "x-platform" : "Android",
  "x-productversion" : "2.5.0",
  "user-agent" : "com.nintendo.znca/2.5.0(Android/12)",
  "authorization" : "Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc0NoaWxkUmVzdHJpY3RlZCI6ZmFsc2UsIm1lbWJlcnNoaXAiOnsiYWN0aXZlIjpmYWxzZX0sImF1ZCI6ImY0MTdlMXRpYmpxZDkxY2g5OXU0OWl3ejVzbjljaHkzIiwiZXhwIjoxNjc5MzQ2NDA4LCJpYXQiOjE2NzkzMzkyMDgsImlzcyI6ImFwaS1scDEuem5jLnNydi5uaW50ZW5kby5uZXQiLCJzdWIiOjY0MzMxMTE4Mzk2MDQ3MzYsInR5cCI6ImlkX3Rva2VuIn0.R4cwYV2V9ZGDSDIqIpwogClFb6--m4inHu0qjb2wbvo"
}
```
### Example response of `POST` request:
```json
{
    "correlationId": "0d5cf418-c56a3f49",
    "result": [
        {
            "announcementId": 152,
            "description": "Thank you for using the Nintendo Switch Online app.\r\n\r\nA new version of the app, Ver. 2.5.0, is now available!\r\n\r\nSee the list of updates below:\r\n\r\n・ Content that appears on the Splatoon™ 3 widgets has been updated.\r\n・ Other minor changes have been implemented.\r\n\r\n---\r\n\r\nWe hope you continue to enjoy the Nintendo Switch Online app!",
            "distributionDate": 1677722400,
            "forceDisplayEndDate": 253402300799,
            "priority": 0,
            "title": "Ver. 2.5.0 Update Available"
        },
        {
            "announcementId": 142,
            "description": "Thank you for using the Nintendo Switch Online app.\r\n\r\nA new version of the app, Ver. 2.4.0, is now available!\r\n\r\nSee the list of updates below:\r\n\r\n・ The Splatoon 3 widget now supports X Battle.\r\n・ The app now supports the per-app language preferences in Android 13.\r\n・ Other minor changes have been implemented.\r\n\r\n---\r\n\r\nWe hope you continue to enjoy the Nintendo Switch Online app!",
            "distributionDate": 1669946400,
            "forceDisplayEndDate": 253402300799,
            "priority": 0,
            "title": "Ver. 2.4.0 Update Available"
        },
        {
            "announcementId": 132,
            "description": "Thank you for using the Nintendo Switch Online smartphone app.\r\n\r\nIn order to use the SplatNet 3 service for Splatoon 3, you may need to update your browser to the latest version, depending on your Android device. If SplatNet 3 does not display in the app, try updating Android System WebView or the Google Chrome app on your device via the Play Store.\r\n\r\nFor detailed instructions on how to update the software, please look up information about your specific device.\r\n\r\n---\r\n\r\nWe hope you continue to enjoy the Nintendo Switch Online smartphone app!",
            "distributionDate": 1665712800,
            "forceDisplayEndDate": 253402300799,
            "priority": 0,
            "title": "SplatNet 3 Software Support"
        },
        {
            "announcementId": 122,
            "description": "Thank you for using the Nintendo Switch Online app.\r\n\r\nA new version of the app, Ver. 2.3.0, is now available!\r\n\r\nHere's what's changed:\r\n・ You can now use the Splatoon 3 widget within the app, allowing you to check Battle Logs, Stage Schedule, Current Gear, and Album from your device's home screen. (Note: Widget support not available on all devices.)\r\n・ Other minor changes have been implemented.\r\n\r\n---\r\n\r\nWe hope you continue to enjoy the Nintendo Switch Online app!",
            "distributionDate": 1664330400,
            "forceDisplayEndDate": 253402300799,
            "priority": 0,
            "title": "Ver. 2.3.0 Update Available"
        },
        {
            "announcementId": 112,
            "description": "Thank you for using the Nintendo Switch Online app.\r\n\r\nA new version of the app, Ver. 2.2.0, is now available!\r\n\r\nHere's what's changed:\r\n・ You can now send friend requests using your friend code. (Accepting a friend request requires a Nintendo Switch console.)\r\n・ You are now able to copy your friend code as a URL and/or save it as a QR code, which others can then use to send you friend requests.\r\n・ Other minor changes have also been implemented.\r\n\r\n---\r\n\r\nWe hope you continue to enjoy the Nintendo Switch Online app!",
            "distributionDate": 1658887200,
            "forceDisplayEndDate": 253402300799,
            "priority": 0,
            "title": "Ver. 2.2.0 Update Available"
        },
        {
            "announcementId": 92,
            "description": "Thank you for using the Nintendo Switch Online app.\r\n\r\nA new version of the app, Ver. 2.1.1, is now available!\r\n\r\nHere's what's changed:\r\n・ Fixed an issue that kept Game-Specific Services from displaying on certain devices.\r\n\r\n---\r\n\r\nWe hope you continue to enjoy the Nintendo Switch Online app!",
            "distributionDate": 1653271200,
            "forceDisplayEndDate": 253402300799,
            "priority": 0,
            "title": "Ver. 2.1.1 Update Available"
        },
        {
            "announcementId": 82,
            "description": "Thank you for using the Nintendo Switch Online app.\r\n\r\nA new version of the app, Ver. 2.1.0, is now available!\r\n\r\nHere's what's changed:\r\n・ Support for Dark Mode has been added to the app's Settings. (Requires Android OS 10 or later.)\r\n・ Other minor changes have also been implemented.\r\n\r\n---\r\n\r\nWe hope you continue to enjoy the Nintendo Switch Online app!",
            "distributionDate": 1652234400,
            "forceDisplayEndDate": 253402300799,
            "priority": 0,
            "title": "Ver. 2.1.0 Update Available"
        },
        {
            "announcementId": 70,
            "description": "Thank you for using the Nintendo Switch Online app.\r\n\r\nA new version of the app, Ver. 2.0.0, is now available!\r\n\r\nHere's what's changed:\r\n・ The app's overall design has been updated.\r\n・ You can now see which of your friends are online.\r\n・ You can change your online-status settings.\r\n・ You can view your friend code.\r\n・ Other minor changes have also been implemented.\r\n\r\n---\r\n\r\nWe hope you continue to enjoy the Nintendo Switch Online app!",
            "distributionDate": 1646704800,
            "forceDisplayEndDate": 253402300799,
            "priority": 0,
            "title": "Ver. 2.0.0 Update Available"
        },
        {
            "announcementId": 60,
            "description": "Thank you for using the Nintendo Switch Online smartphone app.\r\n\r\nA new version of the app, Ver. 1.14.0, is now available!\r\n\r\nDetails:\r\n・ A technical issue with About Data Usage settings has been resolved.\r\n・ Other minor changes have been implemented.\r\n\r\n---\r\n\r\nWe hope you continue to enjoy the Nintendo Switch Online app!",
            "distributionDate": 1638496800,
            "forceDisplayEndDate": 253402300799,
            "priority": 0,
            "title": "Ver. 1.14.0 Update Available"
        },
        {
            "announcementId": 50,
            "description": "Thank you for using the Nintendo Switch Online smartphone app.\r\n\r\nWe recently found out about a technical issue that affects those who have been using the Nintendo Switch Online app since Ver. 1.10.1 or before. Under certain conditions, the setting under About Data Usage may have been unintentionally changed to Send Data after updating to Ver. 1.12.0 (which was distributed Aug 3, 2021). Please be assured that any data that was inadvertently collected was anonymous statistical data and did not include any personal information.\r\n\r\nIf you used the app in one of the following ways, please check your settings under About Data Usage.\r\n\r\n■ If you used the app starting with Ver. 1.10.1 or earlier, and you updated to Ver. 1.12.0 or later without updating to Ver. 1.11.0:\r\n・ You were automatically logged out when updating the app and logged in after that.\r\n\r\n■ If you used the app starting with Ver. 1.10.1 or earlier, updated to Ver. 1.11.0, and you have done either of the following:\r\n・ You logged out of the app and then logged back in.\r\n・ You checked the About Data Usage settings screen and navigated away without making changes.\r\n\r\nTo address the issue, we plan to do the following:\r\n・ We have begun the process of distributing the latest update (Ver. 1.13.2), which will stop the collection of data. We ask that you please update the app to Ver. 1.13.2 and relaunch it. Once you have done so, data collection will stop regardless of setting.\r\n・ Data unintentionally sent to our servers as a result of the technical malfunction will be deleted.\r\n・ In the update that follows Ver. 1.13.2, we will implement a fix so that About Data Usage settings are accurately reflected.\r\n\r\nWe apologize for the inconvenience and appreciate your understanding and cooperation.",
            "distributionDate": 1634803200,
            "forceDisplayEndDate": 253402300799,
            "priority": 0,
            "title": "Technical Issue with About Data Usage Settings"
        },
        {
            "announcementId": 40,
            "description": "Thank you for using the Nintendo Switch Online app.\r\n\r\nNintendo Switch Online app Ver. 1.12.0 is now available.\r\n\r\nSee the list of updates below:\r\n\r\n・ Changes to the display during voice chat have been applied.\r\n・ Minor issues have been resolved.\r\n\r\n---\r\n\r\nWe hope you continue to enjoy the Nintendo Switch Online app!",
            "distributionDate": 1628128800,
            "forceDisplayEndDate": 253402300799,
            "priority": 0,
            "title": "Ver. 1.12.0 Update Available"
        },
        {
            "announcementId": 32,
            "description": "Thank you for using the Nintendo Switch Online app.\r\n\r\nAs part of the upcoming summer 2021 update, there will be changes to the operating systems the app supports.\r\n\r\nIf your device does not meet the new system requirements, you will not be able to continue using the Nintendo Switch Online app.\r\n\r\n\r\n■ Updated system requirements\r\n\r\nAndroid devices using Android OS 6.0 or later\r\n\r\nNotes:\r\n- For details about your specific device, please visit the manufacturer's official website.\r\n- Some devices may not be able to run the app despite meeting the system requirements.\r\n- New OS versions may not always be supported immediately.\r\n\r\n\r\n■ How to check your OS version\r\n\r\nYou can check your operating system on your device by going to Settings > Device Information > Android Version.\r\n\r\nNote: The menu labels and options may differ by device.\r\n\r\n---\r\n\r\nWe hope you continue to enjoy the Nintendo Switch Online app!",
            "distributionDate": 1625536800,
            "forceDisplayEndDate": 253402300799,
            "priority": 0,
            "title": "[Important] Changes to System Requirements"
        },
        {
            "announcementId": 20,
            "description": "Thank you for using the Nintendo Switch Online app!\r\n\r\nNintendo Switch Online app's Online Lounge feature will no longer be supported as of July 29, 2021.\r\n\r\nNote: Only the Splatoon™ 2 game was actively supporting the Online Lounge feature. The voice-chat feature and the software that supports it are not affected.\r\n\r\n---\r\n\r\nAfter the Online Lounge service ends, you can still use the voice-chat feature in Splatoon 2 by doing the following:\r\n\r\n\r\n■ Regular Battles\r\n\r\n1. Start your Splatoon 2 game, and go to the Lobby.\r\n\r\n2. Select either Private Battle or League Battle.\r\n\r\n3. Create a room with voice chat set to ON.\r\n\r\n4. Voice chat will be enabled in the Nintendo Switch Online app.\r\n\r\n\r\n■ Salmon Run\r\n\r\n1. Start your Splatoon 2 game, and go to Grizzco.\r\n\r\n2. Select the With Friends option.\r\n\r\n3. Create a room with voice chat set to ON.\r\n\r\n4. Voice chat will be enabled in the Nintendo Switch Online app.\r\n\r\n---\r\n\r\nThank you for your patience and continued support of the Nintendo Switch Online app.",
            "distributionDate": 1624338000,
            "forceDisplayEndDate": 253402300799,
            "link": "",
            "linkText": "Tap here for details",
            "priority": 0,
            "title": "[Important] Online Lounge Service Ending"
        },
        {
            "announcementId": 10,
            "description": "Thank you for using the Nintendo Switch Online app.\r\n\r\nA new version of the app, Ver. 1.11.0, is now available!\r\n\r\nHere is what's changed:\r\n\r\n・ Game-specific services now available to all Nintendo Accounts (some restrictions for features like voice chat still apply).\r\n・ An option for voice-chat alerts has been added to the in-app settings, under Voice-Chat Settings.\r\n・ Bug fixes have been implemented.\r\n\r\n---\r\n\r\nWe hope you continue to enjoy the Nintendo Switch Online app!",
            "distributionDate": 1622685600,
            "forceDisplayEndDate": 253402300799,
            "priority": 0,
            "title": "Ver. 1.11.0 Update Available"
        }
    ],
    "status": 0
}
```




