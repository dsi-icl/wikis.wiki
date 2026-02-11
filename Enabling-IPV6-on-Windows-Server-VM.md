While creating the machine, Openstack gives the machine an IPV6. Windows sees that and randomise its own ip according to the given ip. Hence, we need to actively disable that behaviour and let the machine just use the given ip. 
```powershell
Set-NetIPv6Protocol -RandomizeIdentifiers Disabled
Set-NetIPv6Protocol -UseTemporaryAddresses Disabled
netsh interface ipv6 set global randomizeidentifiers=disabled store=active
netsh interface ipv6 set global randomizeidentifiers=disabled store=persistent
netsh interface ipv6 set privacy state=disabled store=active
netsh interface ipv6 set privacy state=disabled store=persistent
netsh int ipv6 reset
```

Just for the sake of documenting, here is the step to inject administrator keys. 
```powershell
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH*'
Add-WindowsCapability -Online -Name OpenSSH.client~~~~0.0.1.0 (optional)
Add-WindowsCapability -Online -Name OpenSSH.server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
# 4. Create the specific Firewall Rule
New-NetFirewallRule -Name sshd `
    -DisplayName "Open SSH Server" `
    -Enabled True `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 22 `
    -Action Allow

New-Item -Path "C:\ProgramData\ssh\administrators_authorized_keys" -ItemType File -Force

# Then add keys into this file

$file = "C:\ProgramData\ssh\administrators_authorized_keys"
icacls $file /inheritance:r
icacls $file /grant "SYSTEM:(F)"
icacls $file /grant "Administrator:(F)"

# 8. Restart service to apply all changes
Restart-Service sshd
```
