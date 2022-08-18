# Using Git for ARMA content creation

This page is to briefly cover why we should use Git for Tour missions and what normal usage looks like.

- [Using Git for ARMA content creation](#using-git-for-arma-content-creation)
  - [Why use Git?](#why-use-git)
  - [How to use Git](#how-to-use-git)
    - [With VS Code (Recommended)](#with-vs-code-recommended)
    - [At the command line / terminal](#at-the-command-line--terminal)
  - [References](#references)

## Why use Git?

Git is the gold standard for managing and maintaining versions of code, which ARMA 3 missions heavily lean on (even if just using the editor modules). It allows you to keep a track of all changes to files in a project and undo or revert them easily. It also helps multiple people when working together on a project as it means they no longer have to send zip files to each other with their latest changes, and can just push and merge their changes as they go.

The easier it is for someone to contribute to your project, the more likely you are to get help, advice or ideas which will in turn lead to a better quality mission or script for us all to use. It could also help people who do not yet have experience with scripting or ARMA 3 content creation, get into it as they can see complete examples of how we do things.

Git with GitHub also allows us to have public code for the above benefits, but still restrict who can merge changes in. Someone can then raise pull requests if they have a change they think will help, and the repository / mission owner will be able to review and either merge or reject the changes as they see fit.

Git can be a bit intimidating at first, especially if ARMA stuff is your first experience with coding but it really isn't too bad and boils down to a handful of steps to perform. Hopefully this wiki and these guides can help get you started, and of course do not be afraid to ask us any questions or try something you found on Google!

## How to use Git

This assumes you have already initialised your repository as in the [Per-Mission Config](Adding-missions-to-Tour-GitHub.md#per-mission-config) instructions.

### With VS Code (Recommended)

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

### At the command line / terminal

This is the same as above but at the command line instead, also assumes you have already initialised your repository as in the [Per-Mission Config](Adding-missions-to-Tour-GitHub.md#per-mission-config) instructions.

1. Open a file in your mission folder and make a change (can just be a comment to test). Save the file.
2. Open your terminal of choice, CMD, PowerShell or Bash, it is all largely the same for these steps.
3. Change directory to your mission folder.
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

## References

- [Guide to GitHub - By Mattias](https://docs.google.com/document/d/1S7GyupV7vlMHFopDwL1-lJchKGrO5U-9JOfUqtHAMbI/edit#heading=h.gr91h4sjmg4m)
- [What is Git](https://www.atlassian.com/git/tutorials/what-is-git)
- [Git Cheat Sheet](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet)
