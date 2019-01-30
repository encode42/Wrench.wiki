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

Here you will find step-by-step instructions for installing and running this bot on Windows and Linux. (Sorry OSX users, no wiki guide yet!)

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

  **Clone the repository**<br/>
  1\. Type "`cd C:\\..\\..\\..\\`"<br/>
      (Replace "`C`" with your drive letter, and "`..`" with where you want the bot to be.)<br/>
  2\. Type "`git clone https://github.com/Edude42/WrenchBot.git`"<br/>
  3\. Type "`cd WrenchBot`"<br/>

  **Start the bot**<br/>
  1\. Follow instructions on how to get your auth key<br/>
  2\. Type "`StartBotWindows.bat`"<br/>
  The installer will automatically install npm modules and do some configuration.<br/><br/>

  ### Second way:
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