## Overview

In the first portion of SELT, you will be responsible for the completion of six homeworks. These assignments will give you an introduction to Ruby, the Rails framework, and SaaS concepts in order to prepare you for your end of term group project. A git repository where you may turn in your homeworks will be created and shared with you.

To work on and submit your SELT homework, follow these steps:
  * Clone your repository
  * Make a branch to work on, make commits and pushes here
  * When finished with the assignment, create a pull request for your branch

There is a full tutorial on using branches below.

_Committing and pushing to your branch as you are working will allow for more opportunity to get feedback before submitting, so commit early and commit often. Your final pull request for each homework will be what is graded._

## Branching Tutorial
Branching is a way to keep your work on a project separated until it is ready to be reviewed and added to the code base. This helps to minimize merge conflicts and simplify review of new code.

### Creating a Branch
To begin working on a new branch, open the terminal of your choice and navigate to your project head. Make sure you are on the branch intended to be the base of your new branch. In many cases, this will be the master branch. To check your active branch enter _**git branch**_. This will be the branch that is affected by all your changes and commits. To switch to the master branch enter _**git checkout master**_.  Ensure you have the most up to date version of your project by entering  _**git pull**_. 

From here you can create a new branch that has a base of the current master branch. It will start off as an exact copy of the branch it was created from. To create a new local branch called my-branch enter the command _**git checkout -b my-branch**_. If you check your active branch again you should see that you are now on your new branch.

![](https://github.com/GregMalicki/tempSELT2019/blob/master/images/create.PNG)

### Remote Branches
Creating a new branch locally can be useful, but in most cases you will want to keep a remote copy of your work. To create a remote copy of my-branch, enter the command _**git push --set-upstream origin my-branch**_ this will create a remote copy of my-branch in your repository. After doing this, you may use commit and push changes to your branch. 

![](https://github.com/GregMalicki/tempSELT2019/blob/master/images/remote.PNG)


When making changes be sure to check your active branch using _**git branch**_ as any commits you make will affect only your active branch. 


### Pull Requests
When all desired code for a branch is completed, it can be merged into the code base. GitHub provides a convenient interface for doing this through the creation of a pull request. Navigate to your GitHub repository on your favorite browser and select the "Pull Requests" tab. From here you can create a new pull request using the button in the top right.

This will take you to a page which allows you to compare branches using two drop down menus at the top of the page. The base branch which will be affected by your merge is on the left, and the branch you wish to merge in is on the right. In this example, we will be merging my-branch into master. This window also displays if any merge conflicts are present in the chosen merge, as well as a list of changes made at the bottom of the page. If everything looks good, hit the create pull request button to proceed. 

![](https://github.com/GregMalicki/tempSELT2019/blob/master/images/remote.PNG)

The next window will allow you to add a comment detailing what you have done on your branch and how it should be reviewed. You may also leave comments on specific lines of code or files below. These features are very useful for communicating with your team when you begin your group project. A pull request can be reviewed and merged after its creation by selecting it from the list on the Pull Requests tab.


### Managing Branches
Having unnecessary branches build up can make code reviews and local work more cumbersome. It can be helpful to delete branches after they have been safely merged or their content is no longer needed. The commands below can be used to delete the tutorial branch, my-branch.

To delete a local branch use _**git branch -d my-branch**_. This will not affect the remote branch. To delete a remote branch use _**git push origin --delete my-branch**_.

If you prefer, GitHub also offers an interface for deleting remote branches. You can navigate to your repository's home page and click the "# branches" link in the tool bar seen below. This will bring up a menu for managing your remote branches. 

![](https://github.com/GregMalicki/tempSELT2019/blob/master/images/delete.PNG)