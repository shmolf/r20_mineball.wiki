Setting up for Git + VSCode

Download and install
- [Git for Windows](https://gitforwindows.org/)
- [Visual Studio Code - Code Editing. Redefined](https://code.visualstudio.com/)

---
#### Setting up SSH Keys with Github

After installing, you'll need to create an SSH Key on your machine, then add the public key to your Github profile.

Use the `Git Bash` program, create the new key files. They should be stored under your home directory under `.ssh/`.  
[Here's some official documentation](https://help.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh). I suggest not making the key password protected, unless you want to.
```bash
ssh-keygen
```

Now, under your Github's Settings->"SSH and GPG keys", you'll want to add the Public key you've just created. Direct link: https://github.com/settings/keys

Open the Public SSH key you've created. You'll know it's the public file, because it'll have the `pub` extension. `.ssh/id_rsa.pub`

Copy all the text within that file, and paste it into the Github's textbox, where it explains what the beginins of the string of text will look like.

---
#### Setting up some global Git configurations
```bash
git config --global user.name "[name]"
- Example: git config --global user.name "Nicholas Browning"

git config --global user.email "[email address]"
- Example: git config --global user.email "shmolf@gmail.com"

# To help perpetuate linux-style line endings
git config --global core.autocrlf false

# To reference the current branch when pushing to the repo
git config --global push.default current
```

---
#### Cloning the Repo to you local box

Continue using `Git Bash`, and **C**hange **D**irectory to where you want the program repo to be copied. For me, I have a folder under my Home directory called `Prog_Projects`, where all my repos are cloned. The `~` means: "From my home directory..."
```bash
cd ~/Prog_Projects
```

Now, we'll want to clone the Repo. This'll create a new folder under `Prog_Projects`, with the name of that repo. Resembling something like `~/Prog_Projects/r20_mineball/`

```bash
git clone git@github.com:shmolf/r20_mineball.git
```

---
#### Setting up VSCode

After opening VSCode, go to File->"Open Folder", and select the Repo folder you've cloned to your machine.

VSCode has a terminal towards the bottom of the window. This can be collapsed/expanded by pressing `CTRL+BackTick`. The first time, you'll probably need to press that combination twice.  
_It's not important to collapse it. Just a suggestion if you need more screen-realestate for coding._

In the terminal, you can run your various git commands. [Github's Cheat Sheet](https://github.github.com/training-kit/downloads/github-git-cheat-sheet/)
```
git status
- This'll tell you what branch your on (initially master), and any files that may have changed.

git branch
- This'll list all the branches you have, and which one you're currently working with.

git checkout -b <your-branch-name
- example: git checkout -b unicorn-farts
- This create a new branch, from whatever branch you're currently on.
- Below is an example of how branches can look

git checkout master
- This will change the focus from whatever branch you're currently on, to the `master` branch (or whatever branch you specify).
- It's best to not change branches until you've committed any outstanding changes. Explained below

git add .
- This'll "stage" all changes you've made, so the next time you commit, the changes will be included in that.

git commit -m "the message string that summarizes your changes"
- This'll create a checkpoint, or changeset, into the history. It'll clear the list of any outstanding changes.
- Before you commit, you'll want to stage all the files you want part of the changeset.
```

That's how to use the commands for git. However, VSCode has made the user interface so that several actions can be taken from within the window itself.

![commiting](images/commiting.png)

By clicking the Source Control tab, you can see a list of files that have changed. By clicking the `+` next to a file that has changed, I've moved it to the "Staged" list.

I've also added a message in the text box, with a summary of what my changes are.

If I were to click the Checkmark, then a new changeset would be created, that would only include `main.js`, and would have a message of `My summary of changes`. When that happens, this list will update to only show the 1 file that wasn't included in the commit, being `MineBall.js`.

When I want to push my branch, and all it's changesets up to the Github Repo, I can click the ellipsis next to the checkmark, and click "Push to...". This'll trigger a popup in the top-middle of your window. And from that popup, you can select `origin`.

![push-to-origin](images/push-to-origin.png)

You don't need to push the changesets all the time. I usually will make several commits before pushing to origin.

---

#### Example of how branches can stem from another, and how they're merged back in.  
![tree-branches](images/tree-branches.png)

---
#### VSCode Plugins

Here are some plugins I suggest to install from the VSCode marketplace, all free.

- [ESLint - Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- [GitLens — Git supercharged - Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)
- [Prettier - Code formatter - Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

If you ever need to get into the VSCode or any Plugin settings, press F1, and in the popup, type "settings". Then click "Open User Settings".

![open-user-settings](images/open-user-settings.png)

From within the settings, you can search for a specific setting you're wanting to alter.
