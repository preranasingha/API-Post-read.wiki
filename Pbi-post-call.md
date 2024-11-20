
let

    headers = [#"Content-Type"="application/x-www-form-urlencoded"],
    postData="grant_type=refresh_token&client_id=ast-app&refresh_token="&#"RefreshToken",


    response = Web.Contents("https://iam.checkmarx.net",
        
        [RelativePath = "/auth/realms/cxone-humana/protocol/openid-connect/token",
            Headers = headers,
            Content = Text.ToBinary(postData)
        ]
    ),
    jsonResponse = Json.Document(response),
    AccessToken = jsonResponse[access_token]
in 
    AccessToken