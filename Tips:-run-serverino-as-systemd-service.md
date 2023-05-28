On project root there's a file named [serverino.example.service](https://github.com/trikko/serverino/blob/master/serverino.example.service)

 - Update ```Description```, ```WorkingDirectory``` and ```ExecStart``` inside the file
 - Copy it into ```/etc/systemd/system/yourserverino.service```
 - Enable and start your service

```bash
$> sudo systemd daemon-reload
$> sudo systemd enable yourserverino
$> sudo systemd start yourserverino
```