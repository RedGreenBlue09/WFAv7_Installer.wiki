# Create a partition for Windows 10 ARM
On your PC, press `Windows + R` at the same time. The run dialog will open.  
Type in: `diskmgmt.msc`. Press `enter`.

Now, find your phone's disk in Disk Management. It will be a disk with many partitions (parts).  
Find the `Data` partition, then right click on it. Select `Shrink Volume...`

<img src="https://user-images.githubusercontent.com/59783856/180158043-1d5a5715-8b44-4d8c-8458-46bd53bbeff4.png" alt="Shrink" width="640"/>

***
Enter the space you wish for your Windows 10 ARM partition. I suggests at least 6 GB minimum, 8 GB for more space.

<img src="https://user-images.githubusercontent.com/59783856/180164715-59db6299-f4d4-4a06-b8dc-eeccb8f39bd1.png" alt="Shrink2" width="512"/>

Click `Shrink`.
* If it say something like `Cannot shrink a partition containing errors.`, open Command prompt as Administrator.  
Type this: `Chkdsk /f <MainOS>:\Data`  
Where `<MainOS>` is your MainOS's drive letter. Wait for the command to finish and retry the above steps.

***
Right click the new `Unallocated` block, select `New Simple Volume`. A new dialog will open.  
`Next`, `Next`, `Next`, then you meet this screen:

<img src="https://user-images.githubusercontent.com/59783856/180167405-a5a7b547-ecb1-4deb-90f4-e7c9bbaf348d.png" alt="Shrink3" width="512"/>

`File system` must be NTFS. Tick `Perform a quick format` if unticked.  
Then `Next`, `Finish`.

***
# Expand Windows 10 ARM to the phone.
Use [7-Zip](https://www.7-zip.org/) or any tool to extract the Windows 10 ARM file downloaded.  
Navigate to the folder which you extracted the files to. Go to `Sources`. Click on the address bar, copy the text inside.

<img src="https://user-images.githubusercontent.com/59783856/180172247-50ed6ad7-94c0-4f18-bdaa-5e2c8d0b5ba2.png" alt="AddressBar" width="640"/>

***
Now, open Command prompt as Administrator. Type:  
```
cd "<CopiedText>"
%Windir%\System32\dism /Apply-Image /ImageFile:".\install.wim" /Index:1 /ApplyDir:<Windows10Volume>:\
```  
Where `<CopiedText>` is the text copied in the previous step. `<Windows10Volume>` is the drive letter of the Windows 10 ARM partition created in the previous step.

For example:
```
cd "C:\Users\HomePC\Downloads\10.0.15035.0.armfre.rs2_release.170209-1535\sources"
%Windir%\System32\dism /Apply-Image /ImageFile:".\install.wim" /Index:1 /ApplyDir:F:\
```  

Press `enter`. Wait for the command to complete. If nothing went wrong, the command will write `The operation completed successfully.`

***
At this point, you are ready to move on to the next part.
# The next part: 