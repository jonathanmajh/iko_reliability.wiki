# Introduction
Instructions on how to set up your computer to work on the source code. If you have experience with Git and Flutter, just look at the [overview](https://github.com/jonathanmajh/iko_reliability/wiki/Setup-Project-Repository-Guide/Overview). To work on the project, you will require git, Flutter SDK v3.10.6, Visual Studio Build Tools, and a Dart/Flutter compatible IDE.

# Prerequisites
- Valid GitHub account
- Windows computer
- Basic computer knowledge (i.e. file/folder paths, file extensions, Windows Search, etc.)

# Installations
 - [Flutter v3.10.6 SDK](https://docs.flutter.dev/release/archive?tab=windows)<br />
 - [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/?q=build+tools+for+visual+studio#build-tools-for-visual-studio-2022)<br />
 - [Git (portable)](https://git-scm.com/download/win)<br />
 - [Visual Studio Code](https://code.visualstudio.com/download) (or another IDE)<br />

# Overview
 - Install VSCode
 - Install Visual Studio Build Tools
 - Install and setup git
 - Install and setup Flutter SDK version 3.10.6
 - Turn on developer mode

# Setting Up Visual Studio Code (VSCode)
1. Download the x64 .zip version of [VSCode](https://code.visualstudio.com/download).<br />
2. Unzip the compressed file into a local directory (e.g. Documents folder).<br />
3. Click on the "Extensions" tab on the left bar.<br />
![Setup Project Repository Guide Image 01](https://github.com/jonathanmajh/iko_reliability/assets/93680593/7e219a64-c643-45fb-970d-7f45037e9387)<br />
4. Search and install the Dart and Flutter extensions by Dart Code.<br />
![Setup Project Repository Guide Image 02](https://github.com/jonathanmajh/iko_reliability/assets/93680593/6ab1068c-abd0-4399-811b-76d425de2468)

# Setting Up Git
1. Download [64-bit Git for Windows Portable](https://git-scm.com/download/win). Use portable version to bypass admin requirements.<br />
2. Run the installer and choose to install in a local directory (e.g. Documents folder).<br />
3. Open the installed "git" folder and copy the path to the "bin" folder. The path should look like `C:\PATH\TO\git\bin`.<br />
4. [Add the path to environment variables](https://github.com/jonathanmajh/iko_reliability/wiki/Setup-Project-Repository-Guide#adding-paths-to-environment-variables).<br />
5. Open a command prompt. You can find it by searching up "cmd" on Windows Search.<br />
6. Enter the command `git --version`. If git was properly installed the console should then display the git version. Try restarting the computer if it doesn't work.<br />
![Setup Project Repository Guide Image 06](https://github.com/jonathanmajh/iko_reliability/assets/93680593/51b848c3-479a-4e5f-b290-50f2183666c3)<br />
7. Configure your github username using `git config --global user.name "yourUsername"`<br />
8. Configure your github email using `git config --global user.email yourGitHubEmail@example.com`<br />
9. Run `git config --list` to check the settings.<br />

# Setting Up Flutter SDK
1. Download Flutter SDK version 3.10.6 from the [official archive](https://docs.flutter.dev/release/archive?tab=windows).<br />
2. Unzip the compressed file into a local directory.<br />
3. Open the "flutter" folder and copy the path to the "bin" folder. The path should look like `C:\PATH\TO\flutter\bin`.<br />
4. [Add the path to environment variables](https://github.com/jonathanmajh/iko_reliability/wiki/Setup-Project-Repository-Guide#adding-paths-to-environment-variables).<br />
5. Open up a command prompt and run `flutter doctor --version`. If working properly, it should do some installations and then show the flutter version. Ensure that the version is 3.10.6.<br />

# Setting Up Visual Studio Build Tools
1. Go to the [Visual Studio download website](https://visualstudio.microsoft.com/downloads/?q=build+tools+for+visual+studio)<br />
2. Find and download the latest version of "Build Tools for Visual Studio"<br />
![Setup Project Repository Guide Image 12](https://github.com/jonathanmajh/iko_reliability/assets/93680593/9d4570c1-5290-4dbc-9e5f-5b49e2b57941)
3. Run the downloaded installer. This will require admin rights (contact IT).<br />
4. Install the build tools. Make sure to include the "Desktop Development with C++" package.<br />
![Setup Project Repository Guide Image 11](https://github.com/jonathanmajh/iko_reliability/assets/93680593/873e1e47-b83c-407a-a7b2-ea4fa7611193)

# Turn on Developer Mode
1. Search and select "Developer Settings" on Windows Search.<br />
2. Turn on Developer Mode (requires admin rights).<br />
![Setup Project Repository Guide Image 13](https://github.com/jonathanmajh/iko_reliability/assets/93680593/898de02a-6d99-442d-ac8b-0673df387833)


# Forking Repository and Cloning to Local
1. On GitHub go to the [Code](https://github.com/jonathanmajh/iko_reliability) page of the repository.
2. On the top right-hand corner of the page, click "Fork" => "Create a New Fork".<br />
![Setup Project Repository Guide Image 07](https://github.com/jonathanmajh/iko_reliability/assets/93680593/31ae2434-fa28-4515-90d6-a26228b7f2fa)
3. Keep the fork's name the same as the original and set yourself as the owner. Copy the master branch only. Create the fork.<br />
4. Open your fork and copy the HTTPS link. The link should look like `https://github.com/YOUR_USERNAME/YOUR_FORK_NAME.git` <br />
![Setup Project Repository Guide Image 08](https://github.com/jonathanmajh/iko_reliability/assets/93680593/242928c5-24d7-471e-8d3a-c4b99986863a)
5. Select a folder on your computer to contain the local project directory.<br />
6. Open the folder in VSCode.<br />
7. Open a terminal in VSCode. You can do this by pressing `CTRL + SHIFT + ~`.<br />
8. In the terminal, run `git clone HTTPS_LINK`. The project should download into the folder<br />
![Setup Project Repository Guide Image 09](https://github.com/jonathanmajh/iko_reliability/assets/93680593/92d3eea6-3cbd-4221-a269-d181387a6cf9)
9. Open the new downloaded folder in VSCode.<br />
10. Ensure that the device used (written in bottom right corner) is "Windows(windos-x64)".<br />
11. Open a new terminal and run `flutter pub get`. Setup is complete.<br />
![Setup Project Repository Guide Image 10](https://github.com/jonathanmajh/iko_reliability/assets/93680593/b60c7059-b319-41b6-84f8-c36d81738ec8)

# Adding Paths to Environment Variables
1. On Windows Search, search up "path". Select the option "Edit environment variables for your account".<br />
![Setup Project Repository Guide Image 03](https://github.com/jonathanmajh/iko_reliability/assets/93680593/9b8d6f05-6775-454e-9ba0-1110bce5e39d)<br />
2. Edit the "Path" variable.<br />
![Setup Project Repository Guide Image 04](https://github.com/jonathanmajh/iko_reliability/assets/93680593/91148f2d-efa2-4677-9e4e-5692e226ee60)<br />
3. Click "New" and paste your path to a new line.<br />
![Setup Project Repository Guide Image 05](https://github.com/jonathanmajh/iko_reliability/assets/93680593/1b5e1d6c-c5fb-47f8-9be6-cadda6afcfc0)<br />
4. Click "OK" to close window and save changes.