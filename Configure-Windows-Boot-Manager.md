# Add it to Windows Boot Manager
Open Command prompt as Administrator. Type:
```batch
set "MainOS=<MainOSLetter>:"
set "WinArm=<Windows10Letter>:"
set "id={703c511b-98f3-4630-b752-6d177cbfb89c}"
set "bcdLoc=%MainOS%\EFIESP\EFI\Microsoft\Boot\BCD"
```

Where `<MainOSLetter>` is the drive letter of MainOS. `<Windows10Letter>` is the letter of Windows 10 ARM partition.

For example:

```batch
set "MainOS=E:"
set "WinArm=F:"
set "id={703c511b-98f3-4630-b752-6d177cbfb89c}"
set "bcdLoc=%MainOS%\EFIESP\EFI\Microsoft\Boot\BCD"
```

Press `enter`. Then type:

```batch
bcdedit /store "%bcdLoc%" /set %id% "device" "partition=%WinArm%" %SevLogger%
bcdedit /store "%bcdLoc%" /set %id% "osdevice" "partition=%WinArm%" %SevLogger%
bcdedit /store "%bcdLoc%" /set %id% "path" "\Windows\System32\winload.efi" %SevLogger%
bcdedit /store "%bcdLoc%" /set %id% "systemroot" "\Windows" %SevLogger%

bcdedit /store "%bcdLoc%" /set "{default}" description "Windows Phone" %Logger%
bcdedit /store "%bcdLoc%" /set "{bootmgr}" custom:0x54000001 %id% %SevLogger%
bcdedit /store "%bcdLoc%" /displayorder %id% {default} %Logger%

bcdedit /store "%bcdLoc%" /set %id% "bootmenupolicy" "Legacy" %Logger%
bcdedit /store "%bcdLoc%" /set %id% "detecthal" Yes %Logger%
bcdedit /store "%bcdLoc%" /set %id% "winpe" No %Logger%
bcdedit /store "%bcdLoc%" /set %id% "ems" No %Logger%
bcdedit /store "%bcdLoc%" /set %id% "bootdebug" No %Logger%
bcdedit /store "%bcdLoc%" /set "{bootmgr}" "nointegritychecks" Yes %Logger%
bcdedit /store "%bcdLoc%" /set "{bootmgr}" "testsigning" Yes %Logger%
bcdedit /store "%bcdLoc%" /set "{bootmgr}" "timeout" 5 %Logger%
bcdedit /store "%bcdLoc%" /set "{bootmgr}" "displaybootmenu" Yes %SevLogger%
```
Press `enter`.
