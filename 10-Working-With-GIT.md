# Git and GitHub:
## What is GIT and GitHub:

We use software to track changes between versions, popular technologies include Git and GitHub. Git is a version control system that helps us keep track of all the changes in our files. 

Github is a client based hosting service that let's you manage repositories. A repository is a directory that contains all the files for a particular project, as well as a history of all the changes that have been made to those files. It is used to track changes to a project over time, allowing multiple people to collaborate on a project and making it easy to roll back to an earlier version of the project if necessary.

## Installing GIT:

Click [here](https://gitforwindows.org/ ) to download the latest version of git. Follow the instructions on screen when the download is finished.
To confirm that GIT has installed correctly type the following command in Git Bash:
```git
git version
```

## Creating A Repo:

Once you have signed up for Github, click on the button that says "Create Repository". Once at this screen you can fill in the details and then either choose to set the repo to public or private.

![Screenshot 2022-12-14 095823](https://user-images.githubusercontent.com/67701001/207538675-36d3831a-d96a-4588-bfb7-fbac7b544729.jpg)

Since this wiki is hosted on GitHub, all the necessary knowledge is contained in GitHub. Click [here](https://docs.github.com/en/repositories).

## Git Workflow:

When we work with GIT there are mainly three states that a file goes through:
 - Modified
 - Staged
 - Committed

When you make changes to a file it is considered **modified**, Git pick this up and shoes you what the changes are. However the file is not yet tracked, so if you choose to change the changes, Git will not know what the first changes where.

When you **stage** a file, Git now keeps track of those changes and the next step is to commit it.

After you have staged your file and you commit the file to the repo, your file is now **committed** and git will provide you with the details surrounding the changes, i.e.
 - What changed
 - Who changed it.
 - Date and time of the change
 - Reason for the change

![Screenshot 2022-12-14 100734](https://user-images.githubusercontent.com/67701001/207540495-bb1579e5-3db4-4e2e-9e87-527a73860a17.jpg)

Once you commit a file, it does not mean that your files are on the server just yet. In order for us to get the files to the server we need to run the `git push` command after we ran `git commit`.

## Branches:

In Git, branches are used to create a separate line of development for your code. This allows you to work on new features or bug fixes without affecting the main branch of your code, which is typically the "master" branch. This way, you can work on multiple features at the same time and merge them into the main branch when they are ready. Branches also make it easier to collaborate with other developers, as you can each work on your own branch and then merge your changes together when they are ready.

To create a new branch in Git, you can use the "git branch" command, followed by the name of the new branch. For example, to create a new branch called "my-feature", you would run the following command:

```
git checkout my-feature
```

You can then start making changes to your code and committing them to the new branch, using the usual Git commands. When you're ready to merge your changes into the main branch, you can use the "git merge" command to combine the changes from your branch with the main branch.

When you are done making changes and commit the file(s) to the new branch, you can create a pull request so that your teem/peers can review your changes and either accept or decline them.

## Blame:

Git blame is used to see the specifics of a change on a file. It shows the date, time, person and reason for the change.

```
git blame feature.js
```

Below is an explanation of the data that come back after running the command.

![Screenshot 2022-12-17 171818](https://user-images.githubusercontent.com/67701001/208248883-8441848b-7820-46ac-8a7a-5ed35e42c385.png)


## Forking:

he key difference between branching and forking is that the workflow for forking creates a new repository entirely. Branching cuts a new branch from the same repository each time and each member of the team works on the single repository.

In the diagram below the coolgame repo has been forked by Joe. The entire contents and the history of the repository are now stored in Joe's account on GitHub. Joe is now free to make edits and changes to the repository at his own will. You, the owner of the coolgame repository can continue to work as normal and not know about Joe's edits or changes.

![Screenshot 2022-12-17 172235](https://user-images.githubusercontent.com/67701001/208249032-1775eb80-6f45-464c-bd98-fca570c03c80.png)
