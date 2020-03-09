```VB.NET
Dim fileConfig = New AnonSharingLib.FileClient.FileUploadConfig
With fileConfig
    .FileObject = "c:\\temp.zip"
    .FileObjectType = AnonSharingLib.FileClient.FileSentType.file
    .FileName = "temp.zip"
    .ReportCls = New Progress(Of AnonSharingLib.ReportStatus)(Sub(ReportClass As AnonSharingLib.ReportStatus) Console.WriteLine(String.Format("{0} - {1}% - {2}", String.Format("{0}/{1}", (ReportClass.BytesTransferred), (ReportClass.TotalBytes)), CInt(ReportClass.ProgressPercentage), ReportClass.TextStatus)))
    .cToken = (New Threading.CancellationTokenSource()).Token
End With

Await CLNT.File(fileConfig).AnonFilesUpload
Await CLNT.File(fileConfig).AnonymousFilesUpload
Await CLNT.File(fileConfig).DataFileHostUpload
Await CLNT.File(fileConfig).EasyUploadUpload
Await CLNT.File(fileConfig).FileBinUpload
Await CLNT.File(fileConfig).FileCargoUpload
Await CLNT.File(fileConfig).FileConvoyUpload
Await CLNT.File(fileConfig).FileDropperUpload
Await CLNT.File(fileConfig).FileIOUpload
Await CLNT.File(fileConfig).FileMailUpload
Await CLNT.File(fileConfig).FileTransferUpload
Await CLNT.File(fileConfig).GoFileIOUpload
Await CLNT.File(fileConfig).HostrUpload("user", "pass")
Await CLNT.File(fileConfig).OneFichierUpload
Await CLNT.File(fileConfig).RacatyUpload
Await CLNT.File(fileConfig).SendFileUpload(True)
Await CLNT.File(fileConfig).SendItUpload
Dim ss_token = CLNT.GetTokens.SendSpace()
Await CLNT.File(fileConfig).SendSpaceUpload("ss_tokenxxx")
Await CLNT.File(fileConfig).SolidFilesUpload
Await CLNT.File(fileConfig).SwissTransferUpload
Await CLNT.File(fileConfig).UploadEEUpload
Await CLNT.File(fileConfig).UppItUpload
Await CLNT.File(fileConfig).UptoboxUpload
Dim wf_token = Await CLNT.GetTokens.WeTransfer()
Await CLNT.File(fileConfig).WeTransferUpload(wf_token.token)
Await CLNT.File(fileConfig).WikiSendUpload
Await CLNT.File(fileConfig).YourFileLinkUpload
Await CLNT.File(fileConfig).ZippyShareUpload
```