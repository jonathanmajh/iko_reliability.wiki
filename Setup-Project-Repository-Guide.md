# Introduction
Instructions on how to set up your computer to work on the source code. If you have experience with Git and Flutter, skip this guide. To work on the project, you will require git, Flutter SDK v3.10.6, Visual Studio Build Tools, and a Dart/Flutter compatible IDE.

# Prerequisites
- Valid GitHub account
- Windows computer
- Basic computer knowledge (i.e. file/folder paths, file extensions, Windows Search, etc.)

# Installations
[Flutter v3.10.6 SDK](https://docs.flutter.dev/release/archive?tab=windows)<br />
[Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/?q=build+tools+for+visual+studio#build-tools-for-visual-studio-2022)<br />
[Git (portable)](https://git-scm.com/download/win)<br />
[Visual Studio Code](https://code.visualstudio.com/download) (or another IDE)<br />

# Setting Up Visual Studio Code (VSCode)
1. Download the x64 .zip version of [VSCode](https://code.visualstudio.com/download).<br />
2. Unzip the compressed file to your computer.<br />
3. Click on the "Extensions" tab on the left bar.<br />
![Setup Project Repository Guide Image 01](https://github.com/jonathanmajh/iko_reliability/assets/93680593/7e219a64-c643-45fb-970d-7f45037e9387)<br />
4. Search and install the Dart and Flutter extensions by Dart Code.<br />
![Setup Project Repository Guide Image 02](https://github.com/jonathanmajh/iko_reliability/assets/93680593/6ab1068c-abd0-4399-811b-76d425de2468)

# Adding Path to Environment Variables
1. On Windows Search, search up "path". Select the option "Edit environment variables for your account".<br />
![Setup Project Repository Guide Image 03](https://github.com/jonathanmajh/iko_reliability/assets/93680593/9b8d6f05-6775-454e-9ba0-1110bce5e39d)<br />
2. Edit the "Path" variable.<br />
![Setup Project Repository Guide Image 04](https://github.com/jonathanmajh/iko_reliability/assets/93680593/91148f2d-efa2-4677-9e4e-5692e226ee60)<br />
3. Click "New" and paste your path to a new line.<br />
![Setup Project Repository Guide Image 05](https://github.com/jonathanmajh/iko_reliability/assets/93680593/1b5e1d6c-c5fb-47f8-9be6-cadda6afcfc0)<br />
4. Click "Ok" to close window and save changes.

# Setting Up Git
1. Download [64-bit Git for Windows Portable](https://git-scm.com/download/win). Use portable version to bypass admin requirements.<br />
2. Run the installer.<br />
3. Open the installed "git" folder and copy the path to the "bin" folder. The path should look like `C:\path\to\git\bin`<br />
4. Add the path to environment variables<br />
5. Open a command prompt. You can find it by searching up "cmd" on Windows Search.<br />
6. Enter the command `git --version`. If git was properly installed the console should then display the git version. Try restarting the computer if it doesn't work.<br />
![Setup Project Repository Guide Image 06](https://github.com/jonathanmajh/iko_reliability/assets/93680593/51b848c3-479a-4e5f-b290-50f2183666c3)<br />
7. Configure your github username using `git config --global user.name "yourUsername"`<br />
8. Configure your github email using `git config --global user.email yourGitHubEmail@example.com`<br />
9. Run `git config --list` to check the settings.<br />

# Setting Up Flutter SDK