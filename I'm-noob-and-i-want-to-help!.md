This is a stub documentation targeted on users/developers who are unable or not confident to make a contribution up-to-standard with attempt to educate the community.

---

This guide is targeted on users/developers who are unable or not confident to make a contribution up-to-standard and who wants to contribute in winetricks.

**Don't be afraid to contribute! We are happy to teach you!**

### List of mentors
This is a list of contributors willing to teach new commers, feel free to contact them and ask questions and/or mension them on your **Draft** merge requests
- Kreyren (https://github.com/Kreyren)

#### 1. Fork winetricks
Since you don't have write access to winetricks you need to fork the repository.

Navigate to winetricks repository (https://github.com/Winetricks/winetricks) and fork it:
![image](https://user-images.githubusercontent.com/11302521/68093743-e09cc300-fe66-11e9-9af9-7e30c2d03334.png)

This is going to create a new repository 'winetricks' with content of current upstream winetricks on your github profile to which you have full access.

#### 2. Clone winetricks

Note that you may need to set up SSH keys to be able to use `git@github.com:owner/repository` format - https://help.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh

Using `git` clone the repository in your system:

```sh
# SYNOPSIS: git clone url/to/repository path/to/clone/repository (https://git-scm.com/docs/git-clone)
git clone git@github.com:Winetricks/winetricks.git /usr/src

# or using HTML format in case you don not have SSH set-up
git clone https://github.com/Winetricks/winetricks.git /usr/src
```

Note that `git` should be available on all linux distributions.

Note that you can get the url on the repository from:
![image](https://user-images.githubusercontent.com/11302521/68093799-6b7dbd80-fe67-11e9-85b0-3fd6b5df72bc.png)


#### 3. Make a new side-branch from master
Change directory in your cloned repository and make a new side-branch:

```bash
# make sure that you are on `master` branch
git checkout master
# Make a new side-branch from `master` branch
git checkout -b my_cool_branch
```

This is used to differentiate changes in between revisions where using `master` branch for merge requests is considered as malpractice since it tracks all changes in your fork.

#### 4. Make the changes
Now that you've made a new branch make the changes that you want to submit in winetricks.

Once you made all the changes make a "commit" (commits are used for indexing of file changes):

```bash
# Add all files in git's tracking
git add *
# Make a commit for all changes performed in the repository directory
git commit -a
```

Please follow these format for commits:
```
component: summary

description (optional)

Signed-off-by: Name Surname <e-mail> (optional)
```

Don't be afraid to make a pseudo-code with your expected function in case you don't know how to implement it.

#### 5. Push changes

```bash
# SYNOPSIS: git push remote branch
git push origin my_cool_branch`
```

#### 6. Submit draft merge request
Go on github and make a new Merge Request (or as github calls it 'Pull request'):
![image](https://user-images.githubusercontent.com/11302521/68093860-332aaf00-fe68-11e9-87a3-ac4dc79cd573.png)

If you are not confident that your merge request is up to standard then make a **DRAFT** merge request:
![image](https://user-images.githubusercontent.com/11302521/68093873-69682e80-fe68-11e9-9db5-f0a79a2831d9.png)
