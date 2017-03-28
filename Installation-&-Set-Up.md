###  [Home](https://github.com/mehdizebarjadan/GitHub/wiki)   > Installation & Set Up   
[🔙](https://github.com/mehdizebarjadan/GitHub) 

To get started, we need to install Git on your console.

Visit this link and follow the directions for your operating system:   http://git-scm.com/book/en/v2/Getting-Started-Installing-Git

To verify if your installation worked, open your terminal and type 'git' at the command line. If you see a bunch of options and list of git commands, your installation was successful!

The first thing you should do after installing Git is to set your username and e-mail address. This is important because every Git commit uses this information.

Enter your shell (Terminal or Git Bash) and enter the following:
```
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
```
You can verify that Git stored your settings by passing git config the --list parameter:
```
git config --global --list
```
These are the only two required configuration values, but Git allows you to configure more than 130 different settings. Most of these you’ll never need to tweak, but there is one extra change that is useful if you like color-coded output.

The setting color.ui is used to control colors in the user interface of Git. Setting it to "auto" adds color codes around the various output of Git whenever you’re viewing the output in the terminal.

You can turn this setting on with the following command:
```
git config --global color.ui "auto"
```
## Git Commands

* **git init** - initialize the repository.
* **git add .** - add all the files that were changed since the last back up to the staging area.
* **git status** - shows you all the files that were changed since the last backup and which ones are already added to the staging area.
* **git commit -m "..."** - commits the changes to the repository.
* **git checkout ____**- switches to the branch name provided in your git repository. This will create a new branch if the name provided doesn't exist.
* **git branch** - shows all your git branches and marks the one you are currently on.
* **git log** - shows all the backups created in the repository.
* **git blame ____** - shows who wrote which line of code or in other words who is to be blamed for that particular line of code.
* **git remote add origin ____** - tells git to add a remote place called 'origin' to a remote URL ___.
* **git push** - pushes the changes in your local repository to the remote repository.
* **git pull** - pulls the changes in a remote repository to your own local repository.
* **git clone ___** - clones a remote repository in ___ to your own local folder.