```vb.net
        Await CLNT.Shorten(New Uri("https://www.youtube.com/watch")).ISGD
        Await CLNT.Shorten(New Uri("https://www.youtube.com/watch")).SooGD
        Await CLNT.Shorten(New Uri("https://www.youtube.com/watch")).Teknik
        Await CLNT.Shorten(New Uri("https://www.youtube.com/watch")).BitLy
        Dim RebrandlyToken = CLNT.GetTokens.Rebrandly
        Await CLNT.Shorten(New Uri("https://www.youtube.com/watch")).Rebrandly(RebrandlyToken)
        Await CLNT.Shorten(New Uri("https://www.youtube.com/watch")).TinyUrl
        Dim TinyCCToken = CLNT.GetTokens.Rebrandly
        Await CLNT.Shorten(New Uri("https://www.youtube.com/watch")).TinyCC(TinyCCToken, "username")
        Await CLNT.Shorten(New Uri("https://www.youtube.com/watch")).TurlCa
        Await CLNT.Shorten(New Uri("https://www.youtube.com/watch")).VGD
```