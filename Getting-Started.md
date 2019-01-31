[newwinlogo]: http://i.stack.imgur.com/B8Zit.png

# WrenchBot
**Welcome to the WrenchBot experience!**
***

This isn't meant for ****real**** public use so there won't be too much information on this wiki.

The bot's features:
* Commands
* Command logging
* I mean, what else is a bot supposed to do?
***

Here you will find step-by-step instructions for installing and running this bot on Windows, Linux, and OSX.

# Windows

**Here's what we will be doing.**

_1\. Install node.js from [here](https://nodejs.org/en/download/)._<br/>
_2\. Clone the github repository or download from the releases page._<br/>
_3\. Launch the bot._<br/>
  ### First way:
  **Open cmd.exe**<br/>
  1\. Press <kbd>![Windows Key][newwinlogo]</kbd>+<kbd>r</kbd><br/>
  2\. Type in "`cmd.exe`" and press <kbd>CTRL</kbd>+<kbd>SHIFT</kbd>+<kbd>ETNER</kbd>.<br/>

  **Install Chocolatey**<br/>
  1\. Type in "<sub>`@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"`</sub>"<br/>

  **Install Node.js**<br/>
  1\. Type in "`cinst nodejs.install`"<br/>

  **Setup git**<br/>
  1\. Type "`git config --global user.name "USERNAME"`"<br/>
  2\. Type "`git config --global user.email EMAIL`"<br/>

  **Clone the repository**<br/>
  1\. Type "`cd C:\..\..\..\`"<br/>
      (Replace "`C`" with your drive letter, and "`..`" with where you want the bot to be.)<br/>
  2\. Type "`git clone https://github.com/Edude42/WrenchBot.git`"<br/>
  3\. Type "`cd WrenchBot`"<br/>

  **Start the bot**<br/>
  1\. Follow instructions on how to get your auth key<br/>
  2\. Type "`StartBotWindows.bat`"<br/>
  The installer will automatically install npm modules and do some configuration.<br/><br/>

  ### Second way:
  **Install Node.js**<br/>
  1\. Download [Node.js](https://nodejs.org/) for Windows.<br/>
  2\. Install and follow the directions.<br/>

  **Make a folder**<br/>
  1\. Create a folder where you want the folder to be.<br/>
  2\. Name it "WrenchBot"<br/>
  3\. Enter the folder.<br/>

  **Clone the repository**<br/>
  1\. Open your web browser.<br/>
  2\. Go to "`https://github.com/Edude42/WrenchBot/releases`".<br/>
  3\. Click on "`Wrenchbot.zip`" (or "`7z`") to download.<br/>
  4\. Extract to the WrenchBot folder from earlier.<br/>

  **Start the bot**<br/>
  1\. Follow instructions on how to get your auth key<br/>
  2\. Double-click "`StartBotWindows.bat`"<br/>
  The installer will automatically install npm modules and do some configuration.<br/><br/>

# Linux

**Here's what we will be doing.**

_1\. Install node.js from [here](https://nodejs.org/en/download/)._<br/>
_2\. Install npm from [here](https://www.npmjs.com/get-npm/)._<br/
_3\. Clone the github repository or download from the releases page._<br/>
_4\. Launch the bot._<br/><br/>

  **Open a terminal**<br/>
  1\. Press <kbd>CTRL</kbd>+<kbd>ALT</kbd>+<kbd>T</kbd><br/>
      The way to open a terminal may differ depending on distro.

  **Install Node.js**<br/>
  _Android_: 1\. Install "[Termux](https://termux.com/)" 2\. Type "`pkg install nodejs`"<br/>
  _Arch Linux_: Type "`pacman -S nodejs npm`"<br/>
  _CentOS_: 1\. Type "`curl -sL https://rpm.nodesource.com/setup_10.x | sudo bash -`" 2\. Type "`yum install nodejs`"<br/>
  _Debian based_: Type "`apt install node`"<br/>
  _FreeBSD_: Type "`pkg install node`"<br/>
  _openSUSE_: Type "`zypper install nodejs4`"<br/>

  If your distro isn't there, go [here](https://nodejs.org/en/download/package-manager/).<br/>
  
  Note: Some users may need to type "`sudo`" before the command.<br/>

  **Install npm**<br/>
  _All distros_: Type "`curl -L https://npmjs.org/install.sh | sudo sh`"<br/>
  _Debian Based_: Type "`apt install npm`"<br/>

  If that doesn't work, go [here](https://git-scm.com/book/en/v1/Getting-Started-Installing-Git).<br/>

  Note: Some users may need to type "`sudo`" before the command.<br/>

  **Update npm**<br/>
  1\. Type "`npm install npm@latest -g`"<br/>

  **Install git**<br/>
  _Android_: 1\. Install "[Termux](https://termux.com/)" 2\. Type "`pkg install git`"<br/>
  _Arch Linux_: Type "`pacman -Syu git`"<br/>
  _CentOS_: Type "`dnf install git-all`"<br/>
  _Debian based_: Type "`apt install git-all`"<br/>
  _FreeBSD_: Type "`pkg install git`"<br/>
  _openSUSE_: Type "`zypper in git-core`"<br/>

  If your distro isn't there, go [here](https://git-scm.com/book/en/v1/Getting-Started-Installing-Git).<br/>

  Note: Some users may need to type "`sudo`" before the command.<br/>

  **Setup git**<br/>
  1\. Type "`git config --global user.name "USERNAME"`"<br/>
  2\. Type "`git config --global user.email EMAIL`"<br/>

  **Clone the repository**<br/>
  1\. Type "`cd /../../../`"<br/>
      (Replace "`/`" with your mount point, and "`..`" with where you want the bot to be.)<br/>
  2\. Type "`git clone https://github.com/Edude42/WrenchBot.git`"<br/>
  3\. Type "`cd WrenchBot`"<br/>

  **Start the bot**<br/>
  1\. Follow instructions on how to get your auth key<br/>
  2\. Type "`chmod +x ./StartBotUnix.sh`"<br/>
  3\. Type "`./StartBotUnix.sh`"<br/>
  The installer will automatically install npm modules and do some configuration.<br/><br/>