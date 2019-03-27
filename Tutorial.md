[[Home]] | [GoBottom](#footer)

---

# Tutorial for using Git
### Installation
- [Windows system](https://www.atlassian.com/git/tutorials/install-git#windows)
- [Mac OS X system](https://www.atlassian.com/git/tutorials/install-git)

### Steps after installing Git
1. Find a folder you wanna clone Github repository in.
2. Open your terminal and type the command `cd XXX` which the XXX is the path of your folder.
3. When you are in the folder you chose at the beginning, type the command `git clone https://github.com/WolfeLeee/comp5703project.git`.
4. Now you will see there should be a folder called "comp5703project".
5. Using the command `cd comp5703project` to get inside the folder in your terminal.
6. In this folder, we gonna write code here, I may create a folder called "source" later depending on our progress afterwards.
7. When you wanna use the command `git push`, you will need to contact the owner - **Wolfe** to receive the permission. Then you can push to remote repository.

### Steps to delete the local repository after you clone
1. Open your terminal and go to the folder you have cloned in by the command `cd XXX`.
2. Type the command `rm -rf .git`.
3. Now the local repository has been removed.

### Important command in Git
1. The command `git pull` to pull down the latest version online to your local repository.
2. The command `git add FILE_NAME` to update the file you have modified or newly added.
3. The command `git add -A` to update all the files you have modified or newly added.
4. The command `git commit -m "MESSAGE"` to commit the changes you have made and post some message to let the other members know what you have changed.
5. The command `git push` to push all the changes to online repository. **So the command order will be pull > add > commit > push.**
6. The command `git status` to check if any change occurred in your local repository.

---

[[Home]] | [GoTop](#header)
