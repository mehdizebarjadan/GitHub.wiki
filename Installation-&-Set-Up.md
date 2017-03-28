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