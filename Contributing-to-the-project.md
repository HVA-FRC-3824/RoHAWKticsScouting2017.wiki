#Contributing to the project

First thing is to make sure you have a solid understanding of git and the git workflow that will be used with this project. Explanations are linked down below. If you are new to android programming then there is a developer site that explains and demonstrates how to do many things when creating an android app [here](http://developer.android.com/guide/index.html). I would also recommend working through the Android Learning Projects set up for the team: https://github.com/HVA-FRC-3824/AndroidLearning.

## What is git?

Git is a distributed version control system. Git uses a concept of repositories, branches, and commits to keep track of the history of a collection of files.

For more information about git look at the following:

* http://juristr.com/blog/2013/04/git-explained/

* http://git-scm.com/book/en/v2/Getting-Started-Git-Basics

## Our git workflow

At this time, we are planning to use a branch/pull request workflow. There is a nice guide to the flow [here](https://guides.github.com/introduction/flow/).

When implementing a new feature, you should create a branch off of master. Once you have implemented the new feature, you should create a pull request. At this point, the code will enter an informal review process prior to merging into master.

## Issue Tracking/Task board

We will be using Github's issue tracking to keep track of bugs, improvements, and tasks that need to be worked on. Any time you find a bug it needs to be added with an adequate description to the list so that we can make sure to fix it. New improvement ideas should also be added, so we can remember them.

# External Libraries

Currently, this project uses 7 external libraries:

[Firebase Database](https://firebase.google.com/docs/database/android/start/)

[Firebase Cloud Storage](https://firebase.google.com/docs/storage/android/start) (Google Cloud Storage)

[Firebase Authentication](https://firebase.google.com/docs/auth/android/manage-users) (Used for the database and storage. Currently turned off, but will at some point be added)

[Google GSON](https://github.com/google/gson)

[Apache Commons Math 3](http://commons.apache.org/proper/commons-math/)

[MPAndroidChart](https://github.com/PhilJay/MPAndroidChart)

[Drag Sort Listview](https://github.com/JayH5/drag-sort-listview)

