Git is a version control system that is used to manage changes to a project over time. It is a distributed version control system, meaning that there is not one central repository, but rather each user has their own copy of the repository. This allows for collaboration and merging of changes from multiple contributors.

## Authentication setup with GitHub

HTTPS is easier to use than SSH, but SSH is more secure but involves generating a public & private key pair in order to authenticate. Let’s focus on HTTPS. Note that if you are using a Git GUI, you also might have more authentication methods available to you - the app will probably also remember your credentials for future requests!

1. Generate a personal access token (save this somewhere safe, such as your password manager). Go to your GitHub account settings, select "Developer settings", then "Personal access tokens", and click "Generate new token".
2. When cloning the repo, select the HTTPS link (this might already default for you)
3. When cloning, pushing, pulling, etc. you may be asked for your credentials. Enter your GitHub username but use the personal access token as your password. 

## Creating a New Branch

It is best practice to create a new branch for each feature or bug fix that you're working on. This can be done using the "git checkout" command, followed by the "-b" flag and the name of the new branch.

`git checkout -b new-feature`

This will create a new branch called "new-feature" and switch to it. You can then make changes to the files in your local repository without affecting the main branch of the project.

## Making Changes and Committing Them
Once you've made changes to the files in your local repository, you'll want to stage and commit them. Staging means selecting the files that you want to include in the next commit, and this is done using the "git add" command, followed by the name of the file(s) you want to stage.

`git add file1.txt file2.txt`

Once you've staged your changes, you can commit them using the "git commit" command, followed by a commit message that describes the changes you've made.

`git commit -m "Added new feature"`

### Quick note on good commits

A commit, ideally, should be about one idea/thing/feature/fix, etc. For example if you coded a feature but then also ran the spotless linter, commit the code for the feature and the linter changes separately.

A good commit message has a short description in its title, and the more lengthy description following that after a blank line. That more lengthly description should contain the what and why of the commit. For bugfixes, this includes why and when the bug occurred plus what the effect was, and how it was fixed. For example:

```
Fixed incorrect port # in Robot.java

Fixed an issue in Robot.java where the wrong port was specified, leading to 
PathPlanner not working at all. We now use the correct port number.
```

For new feature commits or refactoring, we don’t need a lengthy description unless there are some other circumstances such as it being an incomplete or inaccessible feature.

## Pushing Changes to the Remote Repository

After you've committed your changes, you'll want to push them to the remote repository, so that other contributors can review and merge them. This can be done using the "git push" command, followed by the name of the remote repository and the name of the branch you want to push.

`git push origin new-feature`

This will push your changes to the "new-feature" branch of the remote repository.

## Creating a Pull Request

If you're working on an open source project, you'll need to create a pull request to have your changes reviewed and merged. This can be done from the remote repository's website, by clicking the "New pull request" button and following the prompts. Once a pull request has been merged, you can delete your local branch - after all your changes are now in the main branch and your local branch is redundant.

## Fetching and Pulling Changes

While you're waiting for your changes to be reviewed and merged, you'll want to fetch and pull changes from the remote repository to keep your local repository up to date. This can be done using the "git fetch" and "git pull" commands.

```
git fetch
git pull
```

This will fetch and pull any changes from the remote repository to your local repository.

## Merging Changes

If your changes are approved, they will be merged into the main branch of the repository. You can merge these changes into your local branch using the "git merge" command.

`git merge main`

This will merge the changes from the "main" branch into your local branch, so that you have the most up-to-date version of the code.

## Git GUIs

While Git can be used from the command line, some users prefer to use a graphical user interface (GUI) to make working with Git more intuitive. Here are two popular Git GUIs for Windows and Mac:

### [SourceTree](https://www.sourcetreeapp.com)

Powerful Git GUI with support for advanced git features. Has a learning curve - knowing the basics of git is essential. Requires a (free) BitBucket account. Made by Atlassian.

### [GitHub Desktop](https://desktop.github.com)

Simpler Git GUI with less features but an easier to use interface than SourceTree. Integrates well with GitHub (but of course so does SourceTree)