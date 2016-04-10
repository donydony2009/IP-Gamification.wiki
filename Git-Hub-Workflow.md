
First of all you will have to create a branch for yourself. This branch will serve as your own work environment without affecting the **main brach**. All you will have to do is to either submit changes from your branch to the **main branch** or to get the code from the **main branch** into your branch in order to be up to date on what's on the main.
We shouldn't submit directly to the main branch. If something breaks contact donydony2009@gmail.com.

## Creating your own branch

You have to press this button:

![](http://i.imgur.com/I4smvMO.png)

Then create it from there.

## Submitting you code

First of all make sure you saved everything including the project. In Visual Studio the shortcut is CTRL + SHIFT + S. Also I think we should all use the same Visual Studio. (I use VS2012)

Then make sure you are on your branch:

![](http://i.imgur.com/tALs971.png)

After that you want to Commit your code by pressing the **Commit to [insert branch name here]** button. After that your commit is in a state of unsynced. Press the **sync** button in order to sync it.

Now that you have submitted your code on your branch you want to merge it in the **main branch**. To do this normally you could use the UI but after some tests I realized that is really buggy so if you are more lucky you can try yourself but here I will explain the Git Shell method.
To open the Git Shell right click the project and select Open Git Shell like in the image below:

![](http://i.imgur.com/bcLZQxr.png)

Then in Git Shell you will want to type the following commands one by one.

`git checkout master`

`git pull origin master`

`git merge [put_branch_name_here]`

`git push origin master`

Now there might be some conflicts between your code and the **Main code**. To solve them look in the files with conflicts for something like:

<code> <<<<<<< HEAD </code>

<code> nine </code>

<code> ======= </code>

<code> eight </code>

<code> >>>>>>> branch-a </code>


This means Main branch code vs your code. Here you should do what do you think it's best in order to merge the code. And remove the <<<<<<< Head  ====== and >>>>>>>>>> branch-a. In this case you would probably want to put the eight before the nine and remove the Git Marks. 
Once you are done you are ready to submit your code to master by executing the commands in Git Shell.

## Renewing your code from Main

You do it from the Git Shell with the following commands

`git checkout master`

`git pull`

`git checkout test`

`git log master.. # if you're curious`

`git merge origin/test # to update your local test from the fetch in the pull earlier`

I learned the commands for Git Shell from [StackOverflow](http://stackoverflow.com/questions/5601931/best-and-safest-way-to-merge-a-git-branch-into-master)