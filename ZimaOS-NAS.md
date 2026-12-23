---
uid: ZimaOS-NAS
title: ZimaOS NAS
---

ZimaOS on the ZimaCube NAS provides a simple user interface for installing and configuring the Emby Server docker package that is available in the [ZimaOS App Store](https://www.zimaspace.com/zimaos/app-store).

**Emby Server in the App Store**

![](images/server/ZimaOS-1.png)

**Emby Server on the ZimaOS Dashboard**

![](images/server/ZimaOS-2.png)

The `...` button opens a menu giving options to view and amend the Emby docker configuration, to stop and restart, to open a shell terminal window, to access the docker container log or to uninstall. 

![](images/server/ZimaOS-3.png)

Emby Server is pre-installed on the ZimaCube. You may find on some devices, that the pre-installed Emby Server application is the linuxserver docker package rather than the official Emby Server docker package. You can switch to the official package by following the instructions provided by **IceWhale Technology** here [How to Switch Emby to the Official Docker Image on ZimaOS](https://www.zimaspace.com/docs/zimaos/app-store/switch-emby-to-official-docker-image) or you could uninstall the application and search for Emby in the ZimaOS App Store and install it. You can establish which package is installed by selecting Manage in the `...` menu button mentioned above and checking the **Image name**. The official Emby Server docker package will show as `emby/embyserver`.

You are advised to run Emby Server in `host` network mode rather than `bridge` mode. The package that is in the ZimaOS App Store is already set to use **Network type** of **host**. The Network type can be seen on the **Manage** screen.

**IceWhale Technology** have also provided a [Set Up Emby on ZimaOS](https://www.zimaspace.com/docs/zimaos/app-store/setup-emby-server) document which is linked to from the Emby App Store package by clicking on the **How to use** link at the bottom. 

There is also a tutorial on permissions that may be useful if you find that Emby does not have read/write permissions to any mounts that you add. See [How to Change Write Permissions for Emby Mounted Directories in ZimaOS](https://www.zimaspace.com/docs/zimaos/app-store/fix-emby-write-permissions) 

The configuration comes with pre-configured mounts for TV Shows and Movies on the SSD drive. If adding HDDs, it is best to add mounts for the HDDs and use for media rather than the SSD which is 256Gb on a ZimaCube 2.

The following shows a view form the Manage UI, showing 3 pre-configured mounts and 3 that were added for use for Media for Emby Server, for backups and also to have the Transcoder Temp Directory on the HDD.

![](images/server/ZimaOS-4.png) 

A desktop and mobile Zima client app is provided by **Ice Technology** for access to the ZimaCube NAS with remote access possible through a secure tunnel. The client app provides easy access to the folders on the ZimaCube NAS.

The Zima Client app is available on the ZimaOS Downloads page [here](https://www.zimaspace.com/zimaos/download?pos=nav_download_center)

The following shows the app running on a Windows PC.

![](images/server/ZimaOS-5.png)
