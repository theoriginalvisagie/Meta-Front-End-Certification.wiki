# Intro To Version Control:
## What is Version Control:

Version Control is a way from programmers to collaborate on the same project and keep track of what code has been changed when and by who. It helps users manage file and version conflict issues. Source Control is just another way we can refer to Version Control.

A couple of the benefits to using VC is the following:
 - Revision History
 - Identity
 - Collaboration
 - Automation
 - Efficiency

Another important thing to do with VC is a peer review. A peer review is when you have built a block of code or functionality, you commit it to your repo and your collogues/seniors review your code before it goes to the live environment.

Here is a [cheat sheet](https://d3c33hcgiwev3.cloudfront.net/SspDywPOSySKQ8sDzrskYA_e4f25a0bc3f44a89a282db515ce821e1_github-git-cheat-sheet.pdf?Expires=1671062400&Signature=dy4oEb-P5nt1SWnRAbZ8CJMavibfq~ZGiesOh6Rx2Yw4aKl8JdcK2oGkq1~a356-XNMb7CcW-M6W0QwvxRazSM8XVm6WWL~n~L6Dbez-lSOWnlYq7OtnidnXcXrzetdoJEShrZvI~apWS6zAYhfXl3OiUx8VLa3avQqjMRvFIBI_&Key-Pair-Id=APKAJLTNE6QMUY6HBC5A) to GIT terminology.

## Version Control Systems:

There are a bunch of version control systems available, to name a few:
 - Subversion
 - Perforce
 - AWS Cloud Commit
 - Mercurial
 - GIT

We can categorize vc systems into Centralized and Distributed version control systems.

![Screenshot 2022-12-13 120607](https://user-images.githubusercontent.com/67701001/207288575-1cd8014d-54c9-4a5a-a00f-479c2b611332.jpg)

### Centralized Version Control Systems:
Centralized Version Control Systems or CVCS contain a server and a client. The server has the main repo that house the history of the code base. Devs working on this system needs to pull down the code to there machine. This gives the user their own local working copy. After making changes to the code the developer needs to commit their changes to the server so that other developers can see the changes.

### Distributed Version Control Systems:
Distributed Version Control Systems or DVCS are similar to CVCS, you still need to pull down the code to your system. The difference coms in where every user is a server and not a client. This means every time you pull code you have the entire history of the system on your machine.