Launch VcXsrv
Command Prompt (Not PowerShell)
C:\> set DISPLAY=localhost:0.0
C:\> ssh -Y user@remote_host
$ xclock

clear .XAuthority for bad magic cookie

SSH Tunneling
ssh -L 8888:localhost:8888 user@remote_host
