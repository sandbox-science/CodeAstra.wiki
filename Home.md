## Welcome to the CodeAstra wiki!

This wiki is designed for old and new contributors and CodeAstra developers, who wish to learn everything necessary to easily install and contribute to CodeAstra.

# Installation Guide

> [!IMPORTANT]
>
> CodeAstra officially support **MacOS** only. Although it should work on **Windows** using **WSL**, it could have unexpected behavior or errors. Consequentially, this guide has been constructed around MacOS.

## For Mac Users

The installation on macOS is quite straightforward. Open your **terminal**, and follow these steps:

1. Clone the repository:

   ```bash
   git clone https://github.com/sandbox-science/CodeAstra.git
   ```

2. Change into the project directory:

   ```bash
   cd CodeAstra
   ```

3. Run `make` to install all necessary dependencies and build the software:

   ```bash
   make
   ```
4. Run the following in your terminal to open the app:

   ```bash
   open CodeAstra.app
   ```
> [!NOTE]
>
> You will also be asked if you want to create a Desktop shortcut. If you enter 'y' or 'Y', a shortcut will be created on your computer's desktop.

This will compile the software and install everything you need to get started.

---

## For Windows Users (Recommended: Use WSL)

The software was not tested on Windows directly, but you can use **Windows Subsystem for Linux (WSL)** to install and run the software on Windows. Follow these steps:

### Step 1: Install WSL

1. Open **PowerShell** as Administrator and run the following command to install WSL (Ubuntu):

   ```bash
   wsl --install
   ```

2. Restart your computer when prompted.

### Step 2: Install Required Packages on WSL

Once you have WSL installed and running, open **WSL (Ubuntu) terminal** and follow these steps to install the necessary packages:

1. Update the package list:

   ```bash
   sudo apt update
   ```

2. Install `make`:

   ```bash
   sudo apt install make
   ```

3. Install `cmake`:

   ```bash
   sudo apt install cmake
   ```

4. Install the C++ compiler (`g++`):

   ```bash
   sudo apt install g++ -y
   ```

5. Install essential build tools and dependencies:

   ```bash
   sudo apt-get install build-essential libgl1-mesa-dev
   ```

6. Install Qt development libraries:

   ```bash
   sudo apt install qt6-base-dev
   ```

### Step 3: Clone the Repository and Build the Software

After installing the required packages, you can now clone the repository and build the software:

1. Clone the repository:

   ```bash
   git clone https://github.com/sandbox-science/CodeAstra.git
   ```

2. Change into the project directory:

   ```bash
   cd CodeAstra
   ```

3. Run `make` to build and install the software:

   ```bash
   make
   ```

This will compile the software inside WSL, and you should be able to use it as you would on a native Linux system.