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

