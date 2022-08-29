# Using Git for ARMA content creation

This page is to briefly cover why we should use Git for Tour missions and what normal usage looks like.

- [Using Git for ARMA content creation](#using-git-for-arma-content-creation)
  - [Why use Git?](#why-use-git)
  - [How to use Git](#how-to-use-git)
    - [Example 1 - Making a change to your mission](#example-1---making-a-change-to-your-mission)
      - [Example 1 - With VS Code](#example-1---with-vs-code)
      - [Example 1 - At the command line / terminal](#example-1---at-the-command-line--terminal)
    - [Example 2 - Cloning someone else's repository](#example-2---cloning-someone-elses-repository)
      - [Example 2 - With VS Code](#example-2---with-vs-code)
      - [Example 2 - At the command line / terminal](#example-2---at-the-command-line--terminal)
    - [Example 3 - Making a pull request](#example-3---making-a-pull-request)
      - [Example 3 - With VS Code](#example-3---with-vs-code)
      - [Example 3 - At the command line / terminal](#example-3---at-the-command-line--terminal)
      - [Example 3 - Repository owner steps](#example-3---repository-owner-steps)
  - [References](#references)

## Why use Git?

Git is the gold standard for managing and maintaining versions of code, which ARMA 3 missions heavily lean on (even if just using the editor modules). It allows you to keep a track of all changes to files in a project and undo or revert them easily. It also helps multiple people when working together on a project as it means they no longer have to send zip files to each other with their latest changes, and can just push and merge their changes as they go.

The easier it is for someone to contribute to your project, the more likely you are to get help, advice or ideas which will in turn lead to a better quality mission or script for us all to use. It could also help people who do not yet have experience with scripting or ARMA 3 content creation, get into it as they can see complete examples of how we do things.

Git with GitHub also allows us to have public code for the above benefits, but still restrict who can merge changes in. Someone can then raise pull requests if they have a change they think will help, and the repository / mission owner will be able to review and either merge or reject the changes as they see fit.

Git can be a bit intimidating at first, especially if ARMA stuff is your first experience with coding but it really isn't too bad and boils down to a handful of steps to perform. Hopefully this wiki and these guides can help get you started, and of course do not be afraid to ask us any questions or try something you found on Google!

## How to use Git

These are some example Git workflows, if you think something is missing then please let me know!

### Example 1 - Making a change to your mission

This is the standard "workflow" that you will use once you have initialised your mission as a Git repository & added to the Tour GitHub organisation (as per as the [Per-Mission Config](Adding-missions-to-Tour-GitHub.md#per-mission-config) instructions). It may look like these steps are a lot, but I have been _extra_ verbose with the writing and so only takes me about 10 seconds using VS Code (knowing where the buttons I need to click are located).

#### Example 1 - With VS Code

So you've got your mission set up with Git on the Tour, and what now? Well, let's go through the process by editing a file and pushing the changes up to GitHub.

1. Open VS Code.
2. File -> Open Folder (or Ctrl + K, Ctrl + O).
3. Select your mission folder itself, e.g. `30_tour_operation_github.altis`.
   1. You will then see your mission files open on the Explorer tab on the left pane in VS Code.
4. Ensure you have the latest commits to the repository.
   1. There is a small circle icon in the bottom left on the blue bar which should have Up/Down arrows with the available commits to push/pull. Click that to force a sync.
5. Open a file and make any change (you can just add a comment to test), then save the file.
6. On the left hand bar, select the third icon down for "Source control".
   1. There should be a small blue circle with the number of changed files overlayed on it's bottom right corner.
   2. You should now see the name of the file(s) that you changed. If you do not, make sure that the file was saved and that you are actually initialised the git repository.
   3. To check git status open a terminal and navigate to your mission folder, then run `git status`.
7. Add the file(s) to the "staging area" / index by clicking the little `+` symbol next to the file or the `+` next to the "Changes" drop down to add ALL changed files.
   1. If you have made a lot of local changes at once, you don't _need_ to add them all in one commit, you can just add the ones you feel are ready.
8. Enter a short but relevant commit message to describe your change (you can do multiple lines if required).
9. Click the big blue "Commit" button to commit the change to your _local_ git repository.
10. The button should have now changed to say "Sync", click it again to push the changes to GitHub.
    1. If the buttom does not change to "Sync", there is a small circle icon in the bottom left on the blue bar which should have Up/Down arrows with the commits to push/pull. Click that to force a sync.

#### Example 1 - At the command line / terminal

This is the same as above but at the command line instead, also assumes you have already initialised your repository as in the [Per-Mission Config](Adding-missions-to-Tour-GitHub.md#per-mission-config) instructions.

1. Open a file in your mission folder and make a change (can just be a comment to test). Save the file.
2. Open your terminal of choice, CMD, PowerShell or Bash, it is all largely the same for these steps.
3. Change directory to your mission folder. (Change the `my_windows_username` below to your actual Windows username and `my_arma_username` to your ARMA profile name)
   1. `cd "C:\Users\my_windows_username\Documents\Arma 3 - Other Profiles\my_arma_username\missions\30_tour_power_surge.Enoch"`
4. Ensure you have the latest commits to the repository.
   1. `git fetch` to get all other branches.
   2. `git pull` to pull changes in from remote copy of your current branch (if any exist).
5. Add your files to the Git staging area (index).
   1. `git add .` to add ALL changed files
   2. `git add init.sqf` to just add the changes in your `init.sqf`
6. Commit the changes to your local Git repository with a relevant message.
   1. `git commit -m "Added a test comment"`
7. Push the changes to GitHub.
   1. `git push`

Author note: I don't actually do it like this very often, even though I am using Git daily at work since the Git integration with VS Code is plenty good enough for me

### Example 2 - Cloning someone else's repository

This example is get (download) a repository where we do not already have the files on our machine, so we need to pull the code down from GitHub.

We need to get the git link to allow us to clone the repository down to our machine, to do this we can:

1. Go to the GitHub page for that repository (e.g. [shared-functions](https://github.com/Tour-of-Teamrespawn/shared-functions))
2. Near the top right of the middle pane, there should be a bright green `Code` button. Click that.
3. Select the `HTTPS` tab and copy/save the link for later user. (You can click the button to the right of the link to copy it.)
   1. It should be the same as the repository URL above, but ending in `.git`

#### Example 2 - With VS Code

1. Open VS Code (or a new window if you already have it open).
2. View -> Command Palette (or Ctrl + Shift + P).
3. Type "Git" & select `Git: Clone`.
4. Paste the git link you got earlier into the box at the top.
5. Once pasted, there should now be the option to `Clone from URL`. Click that.
6. A file explorer window should now appear, choose the __PARENT__ folder for your repository folder.
   1. Mission repositories should live in their default ARMA location, so that they can be loaded in the editor e.g. `C:\Users\  WINDOWS USERNAME  \Documents\Arma 3 - Other Profiles\  ARMA USERNAME  \missions\`.
   2. For non-editor repositories, it doesn't really matter so I personally create a folder at `C:\git` that has all my repositories in.
   3. If I choose `C:\git`, then it would clone the repository files under `C:\git\REPOSITORY_NAME` (so for the example above it would be `C:\git\shared-functions`).
7. If successful, a pop-up (toast) notification in the bottom right should give you the option to open the folder directly.
   1. If you missed the pop up, you can instead go to File -> Open Folder and then navigate to the cloned location.
8. Done, you can now commit changes to main (assuming you have been granted write permissions at the repository by the owner).

NOTE: If you are comfortable, I would recommend that you get the GitHub extension for VS Code, so you can choose the `Clone from GitHub` option to browse through your available personal and organisation repositories instead of getting the link manually and pasting that URL for step 5.

#### Example 2 - At the command line / terminal

1. Open PowerShell or CMD etc
2. Create the desired __PARENT__ directory for your repository.
   1. `mkdir c:\git`
3. Navigate to parent directory.
   1. `cd c:\git`
      1. NOTE: Mission repositories should live in their default ARMA location, so that they can be loaded in the editor e.g. `C:\Users\  WINDOWS USERNAME  \Documents\Arma 3 - Other Profiles\  ARMA USERNAME  \missions\`.
      2. NOTE: For non-editor repositories, it doesn't really matter so I personally create a folder at `C:\git` that has all my repositories in.
      3. NOTE: If I choose `C:\git`, then it will clone the repository files under `C:\git\REPOSITORY_NAME` (so for the example above it would be `C:\git\shared-functions`).
4. Clone the repository files. This will create a sub-folder with the repository name and all the repository files in that folder.
   1. `git clone URL` where URL is the git URL from the GitHub page.
   2. e.g. `git clone https://github.com/Tour-of-Teamrespawn/shared-functions.git`
5. Done, you can now commit changes to main (assuming you have been granted write permissions at the repository by the owner).

### Example 3 - Making a pull request

If you want to contribute to another repo but as you aren't the owner* you want to give them the option to review your changes easily, you can do what is called a pull request.
This is basically making a copy (branch) of the repo, making your changes to this copy and then requesting your copy be merged with main/master. This is very helpful for the repo owner as they can then easily see the exact changes to each line on GitHub (or in VS Code).

*YOU MAY STILL NEED WRITE ACCESS TO THE REPOSITORY. ASK THE REPO OWNER.

#### Example 3 - With VS Code

1. First, ensure the repository is cloned as per [Example 2](#example-2---with-vs-code).
2. View -> Command Palette (or Ctrl + Shift + P).
3. Search for "Git Branch" & select `Git: Create Branch`.
4. In the box, choose a short but descriptive branch name (no spaces) and hit enter.
   1. e.g. `updating-respawn-control`
   2. Once complete, you should see your chosen branch name in the bottom left corner on the blue bar.
5. Make your changes to the repository, then push using steps 6-10 in [Example 1](#example-1---with-vs-code).
6. Open your web browser (e.g. Chrome), and naviate to the repository page.
7. On the `Pull requests` page, click the big green `New pull request` button.
8. Change the right hand `compare` drop down to say `compare: your-branch-name`.
9. You should now see a list of the commits, changed files contributors, once you are sure this is the right branch click `Create pull request`.
10. Enter a descriptive title and comment if it is a larger change, then click the big green `Create pull request` button.
11. If you have any merge conflicts, you need to fix these first.
    1. This is a big topic on its own, so feel free to ask for help from myself or Google if you get any conflicts.
12. You can now let the repository owner know that there is a PR waiting on Discord or Steam etc and send them a link.

#### Example 3 - At the command line / terminal

NOTE: Not all these steps can be performed at the terminal (without installing additional CLI tools)

1. First, ensure the repository is cloned as per [Example 2](#example-2---at-the-command-line--terminal).
2. Navigate to the repository folder.
   1. `cd c:\path\to\repo`
3. Create a new branch with relevant name and then swap to it.
   1. `git checkout -b "new-branch-name"`
4. Make your changes as per [Example 2](#example-2---at-the-command-line--terminal).
5. Open your web browser (e.g. Chrome), and naviate to the repository page.
6. On the `Pull requests` page, click the big green `New pull request` button.
7. Change the right hand `compare` drop down to say `compare: new-branch-name`.
8. You should now see a list of the commits, changed files contributors, once you are sure this is the right branch click `Create pull request`.
9.  Enter a descriptive title and comment if it is a larger change, then click the big green `Create pull request` button.
10. If you have any merge conflicts, you need to fix these first.
    1. This is a big topic on its own, so feel free to ask for help from myself or Google if you get any conflicts.
11. You can now let the repository owner know that there is a PR waiting on Discord or Steam etc and send them a link.

#### Example 3 - Repository owner steps

1. Go to the pull request on the GitHub page for your repository.
2. Review the `Files changed` tab and ensure it looks OK.
   1. Green = Lines added
   2. Red = Lines removed
3. If all is OK, then click the big green `Merge pull request` button on the Convervsation tab.
4. Done, the changes have been merged to main!

## References

- [Guide to GitHub - By Mattias](https://docs.google.com/document/d/1S7GyupV7vlMHFopDwL1-lJchKGrO5U-9JOfUqtHAMbI/edit#heading=h.gr91h4sjmg4m)
- [What is Git](https://www.atlassian.com/git/tutorials/what-is-git)
- [Git Cheat Sheet](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet)
