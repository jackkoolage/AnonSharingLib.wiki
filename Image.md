```vb.net
Dim imgConfig = New AnonSharingLib.ImgClient.ImageUploadConfig
With imgConfig
    .ImgObject = "c:\\photo.jpg"
    .ImgObjectType = AnonSharingLib.ImgClient.ImageSentType.file
    .FileName = "photo.jpg"
    .ReportCls = New Progress(Of AnonSharingLib.ReportStatus)(Sub(ReportClass As AnonSharingLib.ReportStatus) Console.WriteLine(String.Format("{0} - {1}% - {2}", String.Format("{0}/{1}", (ReportClass.BytesTransferred), (ReportClass.TotalBytes)), CInt(ReportClass.ProgressPercentage), ReportClass.TextStatus)))
    .cToken = (New Threading.CancellationTokenSource()).Token
End With

Await CLNT.Img(imgConfig).BoringHostUpload
Await CLNT.Img(imgConfig).CasImagesUpload
Await CLNT.Img(imgConfig).CheveretoUpload(AnonSharingLib.ImgClient.CheveretoServersEnum.Corgi)
Await CLNT.Img(imgConfig).DirectUploadUpload
Await CLNT.Img(imgConfig).FiveCMUpload
Await CLNT.Img(imgConfig).FramaPicUploadLocal
Await CLNT.Img(Nothing).FramaPicUploadRemote("https://www.domain.com/web.png")
Await CLNT.Img(imgConfig).FunkyImgUpload
Await CLNT.Img(imgConfig).GameRuUpload
Await CLNT.Img(imgConfig).GeekPicUpload
Await CLNT.Img(imgConfig).GyazoUpload
Await CLNT.Img(imgConfig).IfotkiUpload
Await CLNT.Img(imgConfig).ImageBanUpload
Await CLNT.Img(imgConfig).ImgaaUpload
Await CLNT.Img(imgConfig).ImgBBUpload("apikeyxxxx")
Await CLNT.Img(Nothing).ImggmiRemoteUpload("https://www.domain.com/web.png")
Await CLNT.Img(imgConfig).ImggmiUpload
Await CLNT.Img(imgConfig).ImgSafeUpload
Await CLNT.Img(imgConfig).ImgurUpload
Await CLNT.Img(imgConfig).JuploadUpload
Await CLNT.Img(imgConfig).NoelShackUpload()
Await CLNT.Img(Nothing).NoelShackUploadRemote("https://www.domain.com/web.png")
Await CLNT.Img(imgConfig).PasteBoardUpload
Await CLNT.Img(imgConfig).PicABoxUpload
Await CLNT.Img(imgConfig).PicIjoUpload
Await CLNT.Img(imgConfig).PicImageUpload
Await CLNT.Img(imgConfig).PicPlusUpload
Await CLNT.Img(imgConfig).PostImagesUpload
Await CLNT.Img(Nothing).PostImagesUploadRemote("https://www.domain.com/web.png")
Await CLNT.Img(imgConfig).PrntScrUpload
Await CLNT.Img(imgConfig).PutreUpload
Await CLNT.Img(Nothing).ResmimRemoteUpload("https://www.domain.com/web.png")
Await CLNT.Img(imgConfig).ResmimUpload
Await CLNT.Img(imgConfig).SafeFieryMeUploadLocal
Await CLNT.Img(Nothing).SafeFieryMeUploadRemote(New List(Of String) From {{"https://www.domain.com/web.png"}})
Await CLNT.Img(imgConfig).SavePhotoUpload
Await CLNT.Img(Nothing).SavePiceUploadRemote("https://www.domain.com/web.png")
Await CLNT.Img(imgConfig).SubefotosUpload
Await CLNT.Img(imgConfig).TechPowerUpUpload
Await CLNT.Img(Nothing).TechPowerUpUploadRemote("https://www.domain.com/web.png")
Await CLNT.Img(imgConfig).UploadVaaRedUpload
Await CLNT.Img(imgConfig).VGYUpload
Await CLNT.Img(imgConfig).ZupImagesUpload
```