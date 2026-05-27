# 🐍 Installing Python Step-by-Step Guide

## 1. Install on Windows
### 1.1. Download Python
- Go to the official Python website: [https://www.python.org/downloads/](https://www.python.org/downloads/)
- Click on the **latest stable release** (e.g., Python 3.x.x).
- Download the **Windows installer (64-bit)**.

![Select python version](images/Screenshot-1.png)

### 1.2. Run the Installer
- Locate the downloaded file (usually in your **Downloads** folder).
- Double-click the installer to start the setup.

### 1.3. Important Installation Options
- ✅ **Check the box**: *Add Python to PATH* (very important).
- Choose **Install Now** for a quick setup, or **Customize Installation** if you want advanced options.

![Setup Windows](images/Screenshot-2.png)

### 1.4. Installation Process
- The installer will copy files and configure Python.
- Wait until the progress bar completes.
- You should see a message: **Setup was successful**.

### 1.5. Verify Installation
- Open the **Command Prompt** (press `Win + R`, type `cmd`, and hit Enter).
- Type:
  ```bash
  python --version
  ```
- Pip is usually included by default.
- Verify by typing:
  ```bash
  pip --version
  ```

## Add Python to PATH
- In case it wasn’t set during installation, here how to manually add Python to the PATH environment variable on Windows

### 1. Locate Python Installation
- By default, Python installs in:
  - `C:\Users\<YourUsername>\AppData\Local\Programs\Python\Python3x`
- Replace `<YourUsername>` with your Windows account name.
- Note the folder path (you’ll need it).

### 2. Open Environment Variables
- Press **Win + R**, type `sysdm.cpl`, and hit Enter.

![Run](images/Screenshot-3.png)
- In the **System Properties** window:
  - Go to the **Advanced** tab.
  - Click **Environment Variables**.

![Environment Variables](images/Screenshot-4.png)

### 3. Edit PATH Variable
- Under **System variables**, scroll to find **Path**.
- Select it and click **Edit**.
- In the **Edit Environment Variable** window:
  - Click **New**.
  
![Add New Environment](images/Screenshot-5.png)
  - Paste the Python installation path (e.g., `C:\Users\<YourUsername>\AppData\Local\Programs\Python\Python3x`).
  - Also add the **Scripts** folder path:
    ```
    C:\Users\<YourUsername>\AppData\Local\Programs\Python\Python3x\Scripts
    ```
![Variables Path](images/Screenshot-6.png)

## 4. Save Changes
- Click **OK** to close all windows.
- Restart Command Prompt to apply changes.

## 5. Verify PATH Setup
- Open **Command Prompt**.
- Type:
  ```bash
  python --version
---

## 2. Install on macOS

### 2.1. Check Existing Python Version
- Open **Terminal** (Applications → Utilities → Terminal).
- Type:
  ```bash
  python3 --version
- macOS often comes with Python pre-installed. If the version is outdated, continue with installation

### 2.2. Download Python
- Visit the official Python website: [https://www.python.org/downloads/](https://www.python.org/downloads/)
- Click on the latest stable release (Python 3.x.x).
- Download the macOS installer package (.pkg).

### 2.3. Run the Installer
- Locate the downloaded `.pkg` file in your Downloads folder.
- Double-click to start the installation.
- Follow the on-screen instructions to complete setup.

### 2.4. Verify Installation
- Open Terminal again.
- Type:
  ```bash
  python3 --version
- You should see the installed version (e.g., `Python 3.14.5`).

### 2.5. Install pip (Package Manager)
- Pip is usually included with Python 3.
- Verify by typing:
  ```bash
  pip3 --version

---

## 3. Install on Lunix

### 3.1. Check Existing Python Version
- Open **Terminal**.
- Type:
  ```bash
  python3 --version
- Most Linux systems already include Python. If outdated, install the latest version.

### 3.2. Update Package Manager
- Before installing, update your package list:
  ```bash
  sudo apt update        # Ubuntu/Debian
  sudo dnf update        # Fedora/Red Hat
  sudo pacman -Syu       # Arch Linux

### 3.3. Install Python
- Ubuntu/Debian
  ```bash
  sudo apt install python3
- Fedora/Red Hat
  ```bash
  sudo dnf install python3
- Arch Linux
  ```bash
  sudo pacman -S python

### 3.4. Verify Installation
- Check the installed version:
  ```bash
  python3 --version
- Example output: `Python 3.14.5`

### 3.5. Install pip (Package Manager)
- Ubuntu/Debian
  ```bash
  sudo apt install python3-pip
- Fedora/Red Hat
  ```bash
  sudo dnf install python3-pip
- Arch Linux
  ```bash
  sudo pacman -S python-pip
- Verify pip:
  ```bash
  pip3 --version
