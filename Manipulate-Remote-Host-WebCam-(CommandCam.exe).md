<br />

### Description
This Module allows attackers to Remote Control Target WebCam (Laptop|PC|Pads) to take a screenshot OR to list all webcam devices Available. This module will upload **[@tedburke/CommandCam.exe](https://github.com/tedburke/CommandCam)** binary to target **'`$env:tmp`'** folder, before silent execute it in background (cmd child process).<br />

**'CommandCam'** is a simple and easy to use command line webcam image grabber for Windows. It captures a single image from a webcam and stores it in a bitmap file (bmp). CommandCam uses Microsoft’s DirectShow API to access webcams, so it should work with most USB cameras. CommandCam.exe (meterpeter) have been modified **[(digital signed)](https://user-images.githubusercontent.com/23490060/76265926-bf594280-625d-11ea-804b-b49bae2414f4.png)** to evade signature detection.<br /><br />


**Remark**<br />
- Remote-Host WebCam will turn **'on'** the **'green'** ligth while taking screenshots<br />
- CommandCam.exe binary (Manipulate WebCam) will be **'`auto-deleted`'** after each action<br />
- **'`PS Downgrade attack`'** its used to exec CommandCam.exe If the Client its exec as Administrator<br />
- ALL the Modules in this article does **'not'** require the Client to be executed with **'Admin Privs'**<br /><br />

**Article Quick Jump List**<br />
- [meterpeter - List All Remote-Host Webcams (devices) Available](https://github.com/r00t-3xp10it/meterpeter/wiki/Manipulate-Remote-Host-WebCam-(CommandCam.exe)#list-all-remote-host-webcams-devices-available)
- [meterpeter - Use Default Target WebCam to take a screenshot](https://github.com/r00t-3xp10it/meterpeter/wiki/Manipulate-Remote-Host-WebCam-(CommandCam.exe)#use-target-webcam-to-take-a-screenshot)
- [meterpeter - Manual sellect webcam device name to use](https://github.com/r00t-3xp10it/meterpeter/wiki/Manipulate-Remote-Host-WebCam-(CommandCam.exe)#manual-sellect-webcam-device-name-to-use)

---

<br />

### List All Remote-Host Webcams (devices) Available

1º - Sellect meterpeter **'`PostExploit`'** Module
![1](https://user-images.githubusercontent.com/23490060/76253234-38e33780-6242-11ea-930c-590c5bf86487.png)

2º - Sellect meterpeter **'`CamSnap`'** Module
![2](https://user-images.githubusercontent.com/23490060/76253325-64feb880-6242-11ea-8f64-bd1962e65f0a.png)

3º - Sellect meterpeter **'`Device`'** Module
![3](https://user-images.githubusercontent.com/23490060/76253458-a68f6380-6242-11ea-9136-89fcb706dc53.png)


- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Manipulate-Remote-Host-WebCam-(CommandCam.exe)#description)**<br />
---

<br />

### Use Target WebCam to take a screenshot

1º - Sellect meterpeter **'`PostExploit`'** Module
![1](https://user-images.githubusercontent.com/23490060/76253234-38e33780-6242-11ea-930c-590c5bf86487.png)

2º - Sellect meterpeter **'`CamSnap`'** Module
![2](https://user-images.githubusercontent.com/23490060/76253325-64feb880-6242-11ea-8f64-bd1962e65f0a.png)

3º - Sellect meterpeter **'`Snap`'** Module<br />
This Module will take target screenshot using default webcam and store it on remote **'`$env:tmp`'** dir.
![4](https://user-images.githubusercontent.com/23490060/76253580-db031f80-6242-11ea-8e61-55abedc5b463.png)

- **Remark:**<br />
- Take a remote screenshot using target webcam updated to use PSV2 (**'`PS downgrade attack`'**) to evade AMSI string suspicious (amsistream), This setting its only available if target user have executed the Client with **'`Administrator`'** Privileges or if meterpeter **'`Privilege Escalation`'** Module its used to elevate session Privileges before running the CamSnap Module ..<br /><br />

4º - Sellect meterpeter **'`Download`'** Module<br />
Use meterpeter **'Download'** Module to download remote-host screenshot
![5](https://user-images.githubusercontent.com/23490060/76253739-21f11500-6243-11ea-9a5d-cd42ecf64ac7.png)

---

<br />

### Manual sellect webcam device name to use

1º - Sellect meterpeter **'`PostExploit`'** Module
![1](https://user-images.githubusercontent.com/23490060/76253234-38e33780-6242-11ea-930c-590c5bf86487.png)

2º - Sellect meterpeter **'`CamSnap`'** Module
![2](https://user-images.githubusercontent.com/23490060/76253325-64feb880-6242-11ea-8f64-bd1962e65f0a.png)

3º - Sellect meterpeter **'`Device`'** Module
![3](https://user-images.githubusercontent.com/23490060/76253458-a68f6380-6242-11ea-9136-89fcb706dc53.png)

4º - Sellect meterpeter **'`Manual`'** Module
![nm](https://user-images.githubusercontent.com/23490060/82727416-558bf900-9ce2-11ea-8467-33249f8fb352.png)


- [@tedburke/CommandCam.exe](https://github.com/tedburke/CommandCam)<br />
- **[Jump To Top](https://github.com/r00t-3xp10it/meterpeter/wiki/Manipulate-Remote-Host-WebCam-(CommandCam.exe)#description)**<br />

---