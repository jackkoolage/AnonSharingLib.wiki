```vb.net
Dim htmlConfig = New AnonSharingLib.FileClient.FileUploadConfig
With htmlConfig
    .FileObject = "c:\\page.html"
    .FileObjectType = AnonSharingLib.FileClient.FileSentType.file
    .FileName = "page.html"
    .ReportCls = New Progress(Of AnonSharingLib.ReportStatus)(Sub(ReportClass As AnonSharingLib.ReportStatus) Console.WriteLine(String.Format("{0} - {1}% - {2}", String.Format("{0}/{1}", (ReportClass.BytesTransferred), (ReportClass.TotalBytes)), CInt(ReportClass.ProgressPercentage), ReportClass.TextStatus)))
    .cToken = (New Threading.CancellationTokenSource()).Token
End With

Await CLNT.Webpage(htmlConfig).FileTownUpload
Await CLNT.Webpage(htmlConfig).HostHtml5Upload
Await CLNT.Webpage(htmlConfig).HtputUpload
Dim Pb_Token = CLNT.GetTokens.Rebrandly
Await CLNT.Webpage(htmlConfig).PushbulletUpload("Pb_TokenXXXXX")
Await CLNT.Webpage(htmlConfig).SimpleSiloUpload
```