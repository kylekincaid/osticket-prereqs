<p align="center">
  <img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

# osTicket: Prerequisites and Installation

This repository documents, **step-by-step**, the prerequisites and installation of **osTicket** (an open-source help desk ticketing system) on a **Windows 10 Azure Virtual Machine** using **IIS + PHP + MySQL**.

This is **Part 1** of a three-part osTicket project series:

- **osTicket: Prerequisites and Installation** (this repo)
- osTicket: Post-Installation Configuration
- osTicket: Ticket Lifecycle Examples

---

## Video Demonstration

Coming soon (screenshots and video tutorial will be added later).

---

## Environments and Technologies Used

- Microsoft Azure (Virtual Machines / Compute)
- Windows 10
- Remote Desktop (RDP)
- Internet Information Services (IIS) with CGI
- PHP 7.3.8 (NTS)
- MySQL 5.5.62
- HeidiSQL

---

## Required Downloads

The following files are required to complete this lab. In this project, installation assets are hosted externally for convenience.


- [Download osTicket Installation Files (ZIP)](https://drive.google.com/uc?export=download&id=1b3RBkXTLNGXbibeMuAynkfzdBC1NnqaD)
- [Microsoft Visual C++ Redistributable (x86)](https://drive.google.com/file/d/1s1OsGF3-ioO0_9LYizPRiVuIkb3lFJgH/view?usp=share_link)
- [MySQL Server 5.5.62 (Windows)](https://drive.google.com/file/d/1_OWh9p7VQLcrB0q_V7qT8yHl0xo5gv7z/view?usp=share_link)
- [HeidiSQL Database Client](https://docs.google.com/document/d/1WovrX2DaS9xkfaSr4LXyB4YnnWpXIgPCMMbbfgHmGVw/edit)

> Note: Large installation files may be hosted externally (e.g., Google Drive) to keep the GitHub repository lightweight.

---

## Security Note (Read This)

**Do not store passwords in plain text in real-world documentation.**  
This lab includes credentials for ease of use and repeatability, but in production environments you should store credentials in a password manager (e.g., KeePass, LastPass, NordPass) and follow your organization’s credential handling policies.

---

# Installation Steps (Do Not Skip / In Order)

Follow **each step below in order**. This is written to be reproducible by someone following along for the first time.

---

## 1) Create an Azure Virtual Machine (Windows 10, 4 vCPUs)

Create a Windows 10 VM in Microsoft Azure with the following settings:

- VM Name: `osticket-vm`
- Size: **4 vCPUs**
- Username: `labuser`
- Password: `osTicketPassword1!`

---

## 2) Log into the VM with Remote Desktop

Connect to the VM using **Remote Desktop (RDP)** and log in with:

- Username: `labuser`
- Password: `osTicketPassword1!`

---

## 3) Download and unzip the osTicket installation bundle

Inside the VM (`osticket-vm`):

1. Download [`osTicket-Installation-Files.zip`](https://drive.google.com/uc?export=download&id=1b3RBkXTLNGXbibeMuAynkfzdBC1NnqaD) 
2. Unzip it onto your **Desktop**
3. Confirm the extracted folder is named:

    osTicket-Installation-Files

You will use the contents of this folder to install osTicket and the required dependencies.

---

## 4) Install / Enable IIS in Windows (WITH CGI)

Enable IIS and CGI support:

- Install/Enable **Internet Information Services (IIS)** in Windows Features
- Ensure **CGI** is enabled at:

    World Wide Web Services  
    -> Application Development Features  
    -> [X] CGI

---

## 5) Install PHP Manager for IIS

From the `osTicket-Installation-Files` folder, install:

- `PHPManagerForIIS_V1.5.0.msi`

---

## 6) Install IIS Rewrite Module

From the `osTicket-Installation-Files` folder, install:

- `rewrite_amd64_en-US.msi`

---

## 7) Create the PHP directory

Create the following directory on the VM:

- `C:\PHP`

---

## 8) Install PHP 7.3.8 (NTS)

From the `osTicket-Installation-Files` folder:

1. Unzip PHP 7.3.8:

   - `php-7.3.8-nts-Win32-VC15-x86.zip`

2. Extract the contents into:

   - `C:\PHP`

---

## 9) Install Visual C++ Redistributable (x86)

From the `osTicket-Installation-Files` folder, install:

- `VC_redist.x86.exe`

---

## 10) Install MySQL 5.5.62

From the `osTicket-Installation-Files` folder, install:

- `mysql-5.5.62-win32.msi`

During setup, use these selections:

- Typical Setup  
- Launch Configuration Wizard (after install)  
- Standard Configuration  
- Username: `root`  
- Password: `root`

---

## 11) Open IIS as Administrator

Open **Internet Information Services (IIS) Manager** with administrative privileges:

- Right-click IIS Manager  
- Run as Administrator

---

## 12) Register PHP in IIS

Inside IIS:

1. Open **PHP Manager**
2. Register the PHP executable by pointing it to:

    C:\PHP\php-cgi.exe

---

## 13) Reload IIS (Stop / Start)

Reload IIS:

- Open IIS
- **Stop** the server
- **Start** the server

(You are intentionally cycling IIS to ensure the PHP registration and modules load correctly.)

---

## 14) Install osTicket v1.15.8

From the `osTicket-Installation-Files` folder:

1. Unzip:

   - `osTicket-v1.15.8.zip`

2. Copy the `upload` folder into:

    c:\inetpub\wwwroot

3. Inside `c:\inetpub\wwwroot`, rename:

- `upload` → `osTicket`

---

## 15) Reload IIS (Stop / Start) again

Reload IIS again:

- Open IIS
- **Stop** the server
- **Start** the server

---

## 16) Browse to the osTicket site in IIS

In IIS:

1. Go to:

- Sites → Default Web Site → osTicket

2. On the right side, click:

- **Browse \*:80**

This opens osTicket in your browser.

---

## 17) Enable required PHP extensions for osTicket

At this point, you should see that some extensions are **not enabled**.

Go back to IIS:

1. Sites → Default Web Site → osTicket  
2. Double-click **PHP Manager**  
3. Click **Enable or disable an extension**  
4. Enable these extensions:

- `php_imap.dll`
- `php_intl.dll`
- `php_opcache.dll`

Now refresh the osTicket page in your browser and observe that the requirement checks change.

---

## 18) Rename ost-config.php

Rename the osTicket configuration file:

- From:

    C:\inetpub\wwwroot\osTicket\include\ost-sampleconfig.php

- To:

    C:\inetpub\wwwroot\osTicket\include\ost-config.php

---

## 19) Assign permissions to ost-config.php

Set permissions on:

- `C:\inetpub\wwwroot\osTicket\include\ost-config.php`

Steps:

1. Disable inheritance → **Remove All**
2. Add new permissions:
   - **Everyone** → **All** (Full Control)

This is required so the web installer can write configuration values.

---

## 20) Continue osTicket setup in the browser

Return to the browser setup page and click **Continue**.

Enter:

- Helpdesk Name: `Helpdesk`
- Default email: (this receives email from customers)

---

## 21) Install and use HeidiSQL to create the database

From the `osTicket-Installation-Files` folder:

1. Install **HeidiSQL**
2. Open HeidiSQL
3. Create a new session using:
   - Username: `root`
   - Password: `root`
4. Connect to the session
5. Create a database named:

    osTicket

---

## 22) Continue osTicket setup in the browser (database settings)

Return to the osTicket installer in the browser and enter:

- MySQL Database: `osTicket`
- MySQL Username: `root`
- MySQL Password: `root`

Click:

- **Install Now!**

---

## 23) Confirm installation success

If successful, you should see a completion message.

Congratulations — osTicket should now be installed.

Admin login page:

- http://localhost/osTicket/scp/login.php

End user portal:

- http://localhost/osTicket/

---

## 24) Clean up (Required)

After installation:

1. Delete the setup directory:

    C:\inetpub\wwwroot\osTicket\setup

2. Set permissions to **Read only** on:

    C:\inetpub\wwwroot\osTicket\include\ost-config.php

This reduces risk by preventing the installer directory from being reused and by locking the config file.

---

## Outcome

At this point, osTicket is installed and accessible locally within the VM via:

- Admin (SCP): http://localhost/osTicket/scp/login.php  
- End Users: http://localhost/osTicket/

Next repository in this series: **osTicket: Post-Installation Configuration**
