Follow this guide [here](https://developers.google.com/adwords/api/docs/guides/authentication) to acquire Google client id and secret key.

Then run the following command from terminal:
`curl -d "client_id=<client_id>&scope=https://www.googleapis.com/auth/drive.file" https://oauth2.googleapis.com/device/code`

Doing so will give you the response
```
{"device_code": "<long string>",
"user_code": "xxx-xxx-xxx",
"expires_in": 1800,
"interval": 5,
"verification_url": "https://www.google.com/device"}
```

Then you need to visit this URL [here](https://www.google.com/device) and provide the user_code to complete your verification. Then grant the relevant permissions. Please also take note of the device code.

To get the refresh token, run the following command:
`curl -d client_id=<client id> -d client_secret=<client secret> -d device_code=<device code> -d grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Adevice_code https://accounts.google.com/o/oauth2/token`