# Welcome to the Git-Tutorial wiki!

This tutorial is designed to help walk you through creating, using, and managing a Git repository that your team can use to collaborate on your Unity projects. These are the topics that will be covered:
1. Creating a repository
2. Creating a .gitignore file
3. Importing your Unity project
4. How to clone a repository
5. Branches
6. Project hierarchy
7. Good practice when committing work
8. How to merge branches
9. Merge conflicts
10. Different Git interfaces

Let's get started!
***

# Creating a repository
The first step to being able to collaborate with your team through Git is to make a repository (hereafter referred to as "repo") that will store all your work. Sign into your Github account and go to your profile. Along the top of your profile you should see a toolbar that has a tab called "Repositories". Clicking that tab will take you to a page that lists all of the repos that you have made under your account. Under the toolbar, click on the green button that says "New".

***Insert picture of new repo screen here***

On this screen, you'll be prompted to enter a name for your repo. As the text underneath the name box says, a good repo name is short and memorable. It should be meaningful as well. If you already have a name for your game, consider using that as the repo name! You can also (optionally) enter a short description of the repo, which will be shown under the repo name when viewing your repositories tab.

Next, you'll choose whether to make your repo public or private. Previously on Github you had to pay in order to have the ability to create a private repo, but as of early 2019 all users can now create private repositories that they can share with up to 3 other people for free. If you needed to add more than 3 people, you would have to pay. However, since we're working on these as a club, we'll be making our repos public so that anyone can see it. Don't worry, you can still choose who is allowed to commit to a public repo.

Last but not least, you can choose to initialize your repo with a README.md file if you so choose, and add a .gitignore file. The next section will go a little more in depth on what a .gitignore file is and what it does, but for now simply select "Unity" from the .gitignore drop down menu. You're now ready to officially create your repo! Click the "Create Repository" button and the first step is now complete.
***
# Creating a .gitignore file
In this section we'll talk about .gitignore files. The main topics we'll talk about will be:
- What is a .gitignore file?
- How does it work?
- Why do we need it?

### What is a .gitignore file?
A .gitignore file is a file that Git uses to (as the name implies) ignore certain files when committing to 