
`Public Class MainForm`

`Public Property MyClient As DeQma.WebDav.IClient = New DeQma.WebDav.WClient("https://app.koofr.net/", "dav", _username, _password)`

`Private Async Sub Button8_Click(sender As Object, e As EventArgs) Handles Button8.Click`
`Dim filefoldercopid = Await MyClient.CopyAndRename("https://dav.box.com/dav/001/uqgm6e/", "https://dav.box.com/dav/002/", NewFileName, True, Token)`
 `End Sub`

`End Class`