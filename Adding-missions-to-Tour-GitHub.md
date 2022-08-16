# Adding a mission to the Tour organisation

Request access to the Organization from a server admin for if you have not done already (<https://github.com/Tour-of-Teamrespawn>)

- [Adding a mission to the Tour organisation](#adding-a-mission-to-the-tour-organisation)
  - [Environment config](#environment-config)
    - [Prerequisites](#prerequisites)
    - [Configure PowerShell, GIT and BUILD SCRIPT](#configure-powershell-git-and-build-script)
  - [Per mission config](#per-mission-config)
    - [Initialise Git for your mission](#initialise-git-for-your-mission)
    - [Add to GitHub organization](#add-to-github-organization)

## Environment config

ONE TIME SETUP (per Windows user) - These steps assume you are starting from scratch, and these sections only need to be done the once per Windows user profile. So unless you buy a new PC or create a new user account it is just a one-time config.

### Prerequisites

Install git for Windows (<https://git-scm.com/download/win>). During the installer, make sure to change the git editor from VIM to "Visual Studio Code" to make further editing easier.You can then just next/next all the way through the rest of the installer wizard.

(OPTIONAL, recommended) Install VS code (<https://code.visualstudio.com/download>), or other editor of your choice:

It will make it easier if you set this as your preferred program for all available extensions & file types. You can then install some useful extensions by clicking the 5th icon from the top (Extensions) on the far left hand bar/pane and searching for them.

The ones that are most useful for ARMA stuff (for me) are:

- PowerShell (for script)
- SQF formatter
- SQF Language
- Arma 3 CfgFunctions

### Configure PowerShell, GIT and BUILD SCRIPT

Once git and VSCode are installed, hit Windows, search for and open "PowerShell" as ADMINISTRATOR (assuming your current user is an admin on your local machine) then copy & paste then run (enter):

```powershell
Set-ExecutionPolicy Unrestricted -Force -Confirm:$false
```

We found some issues when using administrator level permissions for this next bit, so you can open up a NEW PowerShell window, either a normal one or inside VS Code (but not as admin this time). Then you can run the below, changing your username & email to attach to commits:

```powershell
# Configure your Git username/password to attach to commit messages
git config --global user.name "my_username"
git config --global user.email "my_email_123@gmail.com"
```

(**OPTIONAL**) And finally, you can create a PowerShell profile, which will set some variables for the build helper script to use so you don't have to type it out every time _but is not required at all for this process to work_. NOTE: You may have to run this once in the normal blue PowerShell window, and again in the VS Code integrated terminal (drag up from bottom, on the border of the blue/black) if you use that:

```powershell
# create the folder for the profile script if it doesn't exist
mkdir $profile.substring(0,($profile).LastIndexOf('\'))

# Create a new profile file, replacing below with actual values of course
New-Item $profile -Value @"
# e.g. '12.23.34.45'
$ENV:TOUR_SERVER_IP ='ENTER_TOUR_IP'
$ENV:TOUR_SERVER_PORT = 8821
# if you have single quotes (') in your password, you can swap it below for doubles (")
$env:TOUR_FTP_PASSWORD = 'MY_PASSWORD_FOR_CPDELUXE'
$env:TOUR_FTP_USERNAME = 'MY_USERNAME_FOR_CPDELUXE'
"@
```

## Per mission config

Below are the steps to initialise a mission folder with Git and add it to the Tour GitHub organisation. This process will only need to be completed ONCE PER-MISSION.

### Initialise Git for your mission

Open PowerShell (can use VS Code integrated powershell terminal or default blue one) and run the below, making sure to:

- Ensure the $MissionFolderRoot actually points to the right folder and there is no trailing "\"
- Replace mission name as appropriate for your mission
- Ensure the $MissionFolderName does not have a version in! Be sure to leave the world name as it is (otherwise the ARMA editor will break)

```powershell
$MissionFolderRoot = 'C:\Users\my_windows_username\Documents\Arma 3 - Other Profiles\my_arma_username\missions'
$MissionFolderName = "30_tour_power_surge.Enoch"
cd "$MissionFolderRoot\$MissionFolderName"
git init
git add .
git commit -m "Initial commit"
# KEEP POWERSHELL WINDOW OPEN
```

### Add to GitHub organization

Steps:

- Go to the GitHub Organization (<https://github.com/Tour-of-Teamrespawn>) in your browser
- Click the _green_ NEW button, to create a new git repository
- Set the repository NAME to be the mission folder name (e.g. with example above: 30_tour_power_surge.Enoch)
- Ensure it is PUBLIC access (open source <3)
- Finish & create

You can then either:

- Copy commands from GitHub page saying: "…or push an existing repository from the command line"

_OR_

- Run the below in your PS window from the "Initialise Git for your mission" step to push your existing mission files to GitHub.


```powershell
# IMPORTANT: If you've closed the PS window from earlier, use the commands on your repository page on GitHub from the "…or push an existing repository from the command line" section
# As the $MissionFolderName variable won't exist if you've closed & re-opened since defining it
git remote add origin https://github.com/Tour-of-Teamrespawn/$MissionFolderName.git
git branch -M main
git push -u origin main
```

If you refresh GitHub in your browser you should now see your code!
