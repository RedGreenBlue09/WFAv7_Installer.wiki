# Create a partition for Windows 10 ARM
On your PC, press `Windows + R` at the same time. The run dialog will open.  
Type in: `diskmgmt.msc`. Press `enter`.

Now, find your phone's disk in Disk Management. It will be a disk with many partitions (parts).  
Find the `Data` partition, then right click on it. Select `Shrink Volume...`

<img src="https://user-images.githubusercontent.com/59783856/180158043-1d5a5715-8b44-4d8c-8458-46bd53bbeff4.png" alt="Shrink" width="640"/>

***
Enter the space you wish for your Windows 10 ARM partition. I suggests at least 6 GB minimum, 8 GB for more space.

<img src="https://user-images.githubusercontent.com/59783856/180164715-59db6299-f4d4-4a06-b8dc-eeccb8f39bd1.png" alt="Shrink2" width="512"/>

Choose `Shrink`.
* If it say something like `Cannot shrink a partition containing errors.`, open Command prompt as Administrator.  
Type this: `Chkdsk /f <MainOS>:\Data`  
Where `<MainOS>` is your MainOS's drive letter. Wait for the command to finish and retry the above steps.

***
Right click the new `Unallocated` block, select `New Simple Volume`. A new dialog will open.  
`Next`, `Next`, then you meet this screen:

<img src="https://user-images.githubusercontent.com/59783856/180178775-632ba3c8-6251-454d-a226-17555795993a.png" alt="Shrink3" width="512"/>

Choose `Next`.

<img src="https://user-images.githubusercontent.com/59783856/180167405-a5a7b547-ecb1-4deb-90f4-e7c9bbaf348d.png" alt="Shrink3" width="512"/>

`File system` must be NTFS. Tick `Perform a quick format` if unticked.  
Then `Next`, `Finish`.

***
At this point, you are ready to move on to the next part.
# The next part: [Install Windows 10 ARM to the Lumia](https://github.com/RedGreenBlue09/WFAv7_Installer/wiki/Install-Windows-10-ARM-to-the-Lumia)