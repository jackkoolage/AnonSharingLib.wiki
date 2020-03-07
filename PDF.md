```vb.net
Dim pdfConfig = New AnonSharingLib.FileClient.FileUploadConfig With { _
    .FileObject = "c:\\book.pdf",
    .FileObjectType = AnonSharingLib.FileClient.FileSentType.file,
    .FileName = "book.pdf",
    .ReportCls = New Progress(Of AnonSharingLib.ReportStatus)(Sub(ReportClass As AnonSharingLib.ReportStatus) Console.WriteLine(String.Format("{0} - {1}% - {2}", String.Format("{0}/{1}", (ReportClass.BytesTransferred), (ReportClass.TotalBytes)), CInt(ReportClass.ProgressPercentage), ReportClass.TextStatus))),
    .cToken = (New Threading.CancellationTokenSource()).Token}

Await CLNT.Pdf(pdfConfig).DocDroidUpload
Await CLNT.Pdf(pdfConfig).PDFHostUpload
```