```VB.NET
Dim txtConfig = New AnonSharingLib.TxtClient.TextUploadConfig
With txtConfig
    .TextObject = "c:\\class.cs"
    .TextObjectType = AnonSharingLib.TxtClient.TextSentType.file
    .FileName = "class.cs"
    .ReportCls = New Progress(Of AnonSharingLib.ReportStatus)(Sub(ReportClass As AnonSharingLib.ReportStatus) Console.WriteLine(String.Format("{0} - {1}% - {2}", String.Format("{0}/{1}", (ReportClass.BytesTransferred), (ReportClass.TotalBytes)), CInt(ReportClass.ProgressPercentage), ReportClass.TextStatus)))
    .cToken = (New Threading.CancellationTokenSource()).Token
End With

Await CLNT.Txt(txtConfig).DumpzUpload
Await CLNT.Txt(txtConfig).FedoraProjectUpload
Await CLNT.Txt(txtConfig).HasteBinUpload
Dim Pe_Token = CLNT.GetTokens.Pasteee
Await CLNT.Txt(txtConfig).PasteeeUpload("Pe_Tokenxxxxx")
Await CLNT.Txt(txtConfig).PasteUbuntuUpload
```