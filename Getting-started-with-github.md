Welcome to the lowerbounds-survey wiki!

# Getting started with github

There are several tutorials for github that you can find online, but I am going to tailor this specifically towards contributing to this survey. 

## Setting up ssh keys

Follow the instructions on https://help.github.com/articles/generating-ssh-keys/ to generate your keys, and set it up so that you can talk to github via the keys.  

Whether you work in Windows or Linux, you normally run your git commands via a terminal. (I recall even for Windows, you do this on `Git Bash'. All the commands that are there in the above link could be done that.)

## Contributing to the repository

### Creating a fork

Once you have set-up your ssh keys, you can start contributing to the repository. To do this, you first create your own copy of the repository. Go to the main page of the repository (https://github.com/dasarpmar/lowerbounds-survey/ ) and you would find a button on the top right called 'Fork':

![Forking the repository](http://i.imgur.com/VhAMnAC.png?1)

Once you click on that link, you should have your own fork of the repository. 

### Working on the fork

Now that you have your own copy, you can start working on your fork of the repository. I am assuming that you have 'git' installed on your computer. If this is your first time with git, you probably need to give it your name and email address (so that all changes that you make would have your name and email tagged with it). To do this, run the following two commands (after making appropriate changes of course!)

    $ git config --global user.name "Arthur Vandaley"
    $ git config --global user.email artvandaley@marinebiologist.com

Next, you *clone* the repository on your computer. You would be making the changes in your favourite editor, and you can keep *pushing* changes to github. When you go to your github fork, you should find a link that you use to clone. 

![Cloning the repository](http://i.imgur.com/ej83PVv.png?1)

Copy that url, and then go to your terminal and type:

    $ git clone https://github.com/dasarpmar-test/lowerbounds-survey.git

This should create a folder on your computer with all the files in it. Now you can go ahead and start making edits. 

### Tracking changes via git

Let us not get very fancy with branches and all (but you should, eventually). For now, let us stick to the default master branch. General work flow is: Make a change -> *git add* the change -> *git commit* the change. Let me give you a working example with a silly change. 

Let us assume that you changed the introduction a little. If you run the command

    $ git status

you see that it tells you a file has been modified:

    On branch master
    Your branch is up-to-date with 'origin/master'.
    
    Changes not staged for commit:
      (use "git add <file>..." to update what will be committed)
      (use "git checkout -- <file>..." to discard changes in working directory)
    
    	modified:   chap_intro.tex
    
    no changes added to commit (use "git add" and/or "git commit -a")

You can now add all the listed changes with 

    $ git add .

and finally commit the changes with 

    $ git commit -m "Made some changes in the introduction"

Sometimes it is useful to slowly keep adding changes, and commit once you have a natural block of changes that you would like to commit. (Say you are adding a proof of a theorem, you keep *git add*-ing your changes, and once you are done with the proof completely you can say `git commit -m "Finished proof of blah theorem"`, which would be more meaningful than adding a commit message for every single sentence you add). Or if you really insist that you want to do both in one step, then you can use `git commit -a -m "Commit message"` but I generally prefer to add frequently and commit large sensible blocks of changes. 

Now your local copy on your computer has the changes you just made. Whenever you are ready to push this to your fork on github.com, you can *push* the changes:

    $ git push

It would probably ask you for your github username and password, but you need to enter that just once. You can now see the change added in your github home. 

![After a push](http://i.imgur.com/PZiBVmf.png?1)

It even tells you that your fork is ahead of the main repository by one commit. 

### Submitting your changes to me

Now suppose you think this is a good change and want me to update my repository to include this change, you can send me a 'pull request' (notice the link right next to the marked region in the screenshot above). You can also compare between your fork and mine using the 'compare' link to see what all has changed between them. 

Click on the 'pull request' link and on 'Create pull request' on the resulting page. This give you a form where you can summarize the changes you made and you can submit the pull request. 

![Submitting a pull request](http://i.imgur.com/EeAJTmf.png?1)

Once you submit your pull request, I will get a notification that you have made these changes on your fork. After reviewing your change, I can update my repository with these changes. If I have any other queries, I shall contact you for clarifications etc. Once I accept the pull request, you would get notified too. 

### When the main repository gets other changes

TODO
