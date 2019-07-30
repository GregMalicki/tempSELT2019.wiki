## Overview

In the first portion of SELT, you will be responsible for the completion of six homeworks. These assignments will give you an introduction to Ruby, the Rails framework, and SaaS concepts in order to prepare you for your end of term group project. A git repository where you may turn in your homeworks will be created and shared with you.

To work on and submit your SELT homework, follow these steps:
  * Clone your repository
  * Make a branch to work on, make commits and pushes here
  * When finished with the assignment, create a pull request for your branch

There is a tutorial on using branches below.

_Committing and pushing to your branch as you are working will allow for more opportunity to get feedback before submitting, so commit early and commit often. Your final pull request for each homework will be what is graded._

## Branching Tutorial
Branching is a way to keep your work on a project separated until it is ready to be reviewed and added to the code base. This helps to minimize merge conflicts and simplify review of new code.

### Creating a Branch
To begin working on a new branch, open the terminal of your choice and navigate to your project head. Ensure you have the most up to date version of your project by entering  _**git pull**_. Make sure you are on the branch you wish to be the head of your new branch. In many cases, this will be master. To check your active branch enter _**git branch**_. This will be the branch that is affected by all your changes and commits. To switch to the master branch enter _**git checkout master**_. 

From here you can create a new branch that has a base of the current master branch. It will start off as an exact copy of the branch it was created from. To create a new local branch called my-branch enter the command _**git checkout -b my-branch**_. If you check your active branch again you should see that you are now on your new branch.

### Remote Branches