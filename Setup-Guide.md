# Using my version of the bot
Go to [Carbon's Bot list](https://www.carbonitex.net/discord/bots.php) and invite the bot.   

# Running your own version

1. [Local](#local-windows)   
    - [Python](#download-python-27x)
    - [Visual Studio](#download-visual-studio)
    - [Node.js](#download-nodejs)
    - [Git](#download-git)
    - [RuneCord](#download-and-install-runecord)

---

## Local (Windows)
This section is for running the bot locally on Windows. If you're on Mac it should be similar. I assume Linux users can figure it out.
### Download Python 2.7.X
Go to [the downloads page](https://www.python.org/downloads/ "Download Python") on python.org and get the latest 2.7.X installer.
### Install Python 2.7.X
Open the installer that you downloaded. Make sure `Install for all users` is selected, then continue.   
Enable all of the options. Most importantly the "Add python.exe to Path" one:   
![Enable "Add python.exe to Path"](http://i.imgur.com/JOafQIM.png)   
Then install it and close the installer

### Download Visual Studio 
**This step isn't needed unless you added voice support**   
Next we need to download Visual Studio because it has a C++ compiler.   
Go to [the Microsoft Visual Studio website](https://www.visualstudio.com/en-us/visual-studio-homepage-vs.aspx "Visual Studio") and click `Download Community 2015`.
### Install Visual Studio
Open `vs_community_ENU.exe`   
Check only the `Common Tools for Visual C++ 2015` box like so:   
![](http://i.imgur.com/rTLe4Rm.png)   
Now install. This will take a long time.

### Download Node.js
Node.js is what will be used to run the bot.   
Download [Node.js 6.X from the website](https://nodejs.org/en/).
### Install Node.js
Open the Node.js Setup.   
In the options, make sure `Node.js runtime` `npm package manager` and `Add to PATH` are enabled.
After that install Node.js.

### Download Git
And install it. The website is http://git-scm.com and **make sure you choose "for command prompt"**.

### Download and Install RuneCord
Next you'll need to download the bot and configure it.  
Download the master branch and put the unzipped files in a new folder on your computer.  
Next rename `.env.example` to `.env` and enter the correct information. The config guide can be found [here](https://github.com/unlucky4ever/RuneCord/wiki/Environment-File).  
Now you can configure `bot/config.json` to your liking, for help check the configuration guide [here](https://github.com/unlucky4ever/RuneCord/wiki/Configuration-File).

Before running the bot you need to [install the dependencies](#install-dependencies).   
In the folder you put the files in, `Shift+Right click` and select `open command window here`.   
In the command prompt type `npm install`. If you finished all of the above you should be fine. You can ignore some of the errors.

The last step before running your bot is to create a folder called `db` and add 2 files in it: `servers.json` and `times.json` both of which need to have an initial value of `{}`.

The bot should now be ready!   
Open a command prompt like above and type `npm test` to test the bot and see if it works.  
If the bot passed all the checks, you may type `npm start` to start RuneCord!   
For a better experience download `cmder` and use that instead of `cmd`

---

### Install dependencies
#### Windows
`Shift-RightClick` in the folder that you downloaded and select `Open command window here`. Then type `npm install` and hit `Enter`.
#### Linux
`cd` to where you cloned the GitHub repo and type `npm install`. This will take a while.