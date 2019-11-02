This is stub documentation proceed with care

---

Sometimes there are proposed merge requests in winetricks that you may need for your wineapp to work that are not yet available in winetricks source.

This is a guide how to grab required commits into your side-fork. Note that these proposed merge requests in https://github.com/Winetricks/winetricks/pulls are usually experimental so use them on your own risk and make sure to read the code to see what is it doing. 

Don't be afraid to ask and make a review, any feedback is appreciated as long as it's relevant.

## TL;DR
1) fork winetricks
2) clone in your system
3) make a new branch from master (git checkout -b my_cool_branch) 
4) fetch references (git fetch) 
5) git cherry-pick \<commit\>

Note that you need a `git` (https://git-scm.com/) for this process which should be available in all linux distributions.

1. **Fork winetricks**<br>
Since you probably don't have write access to winetricks you need to fork it in your own repository:
<img width="705" alt="image" src="https://user-images.githubusercontent.com/11302521/67543454-b83bf880-f6f1-11e9-8a93-494590606d53.png">

2. **Clone your repository on your system**<br>
Navigate on your forked repository (which will be present on your profile) and clone it in your local system:
<img width="1063" alt="image" src="https://user-images.githubusercontent.com/11302521/67543412-92165880-f6f1-11e9-8399-4aa9c6192a12.png">

Note that for SSH method you need to set up SSH keys: https://help.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh

We recommend cloning in `/usr/src/<your_repository>` which is defined by File System Hierarchy 3.0 (https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch04s12.html) as optional directory for source code

Example: `git clone <url_here> /usr/src`

3. **Make a new branch with your commit aside of master**<br>
We will be 'cherry-picking' commits that are made for master branch on winetricks for this you need to make a new branch using `git checkout -b my_cool_branch` (replace `my_cool_branch` with your preferred name) and switch on it using `git checkout my_cool_branch`.

Note that you should be invoking git commands inside your repository directory or by using `git worktree=path checkout -b my_cool_branch` (where path is path to your git repository in your system)

4. **Cherrypicking commits**<br>
For this example we are referencing: https://github.com/Winetricks/winetricks/issues/1280 and assuming that you need a commit from https://github.com/Winetricks/winetricks/pull/1393 which has hotfix for a uninmplemented feature in wine (https://bugs.winehq.org/show_bug.cgi?id=47565)

Navigate on provided merge request and grab commit number from a commit that you want:
<img width="1064" alt="image" src="https://user-images.githubusercontent.com/11302521/67543813-5a101500-f6f3-11e9-92fb-175764717424.png">

invoke `git fetch` in case your branch is out of sync with references and followup with `git cherry-pick <commit_number_here>` which should fetch the required commit in your branch.

You can verify this using `git log`

---

### Side-notes
Feel free to use https://webchat.freenode.net/#git and ask questions in case you need a help with this process.

If you find something that is missing in this documentation then we encourage you to update it. 