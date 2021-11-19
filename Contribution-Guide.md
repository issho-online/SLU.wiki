# Initial Setup

If you don't already have a GitHub account, you can create a free one [here](https://github.com/join). 
If you haven't already, you should download GitHub for Desktops. For Windows users, you can find it by going to [desktop.github.com](https://desktop.github.com/). Download it and follow the installation instructions.

# Part 1: Sign in to GitHub

Sign in to your GitHub account on both your web browser and on GitHub Desktop.

# Part 2: Fork the Project Repository

Next, you need to create a copy of the project's repository in your GitHub account in your web browser.

Go to [Issho-online's repository](https://github.com/issho-online/issho), then "fork" it by clicking the Fork button in the upper right corner.

![How to Fork](https://drive.google.com/uc?id=1M4r3mDCuPxpZYdsb5YxPQMvX47r7dAEc)

# Part 3: Cloning the Repository 

In the upper left corner, you will see that you are now looking at a repository in your account:

![How to Clone](https://drive.google.com/uc?id=1IPOwXkQNIVGAFQZ5rEDzK8s53-sdnf7I)

While you are still in your copy of the project's repository, click on the green "Code" button, then copy the URL.

Next, go to GitHub Desktop on your local machine. Go to "File," then click "Clone a repository." 

This will bring up a dialog box that gives you the option to Clone a repository from GitHub.com, GitHub Enterprise, or URL. Click the "URL" tab.
Where it says "Repository URL or GitHub username and repository," you will paste the URL you copied in Part 2 in the input field immediately below it.

Where it says "Local Path," you can choose where you would like GitHub to clone Issho-online's repository to your desktop. If you're new to this, a word of caution: you should *not* create a repository on your desktop (in other words - do not make a Desktop shortcut for convenience). Try to place it somewhere else that will allow you to find it easily.

Once you've selected a path, click "clone." Cloning will copy the repository's files for Issho-online (and its commit history) from GitHub to your device and it will have the same name as the main repository.

# Important 

From here, it's crucial that you have an understanding of how git works to understand the rest of the tutorial. If you are a complete beginner, I highly recommend Colt Steele's beginner-friendly video on [git](https://www.youtube.com/watch?v=USjZcfj8yxE).

Once you understand some basic commands, you can proceed with the rest of the tutorial.

# Part 4: Next Steps

![Next Steps](https://drive.google.com/uc?id=15UorOGbTNmcrwmJi2gdcAdrJuQVGRaNo)

1. Navigate into project directory(This is where you did git clone)
2. Check if your fork is pointing at your origin (It should be automatically)
3. Add upstream that connects to the actual repository (Not the one you cloned, just copy what is typed in image)
4. Pull updates from upstream (Should be updated if you just cloned)
5. Create new branch (Name it what you want e.g new-resource)
6. Make sure you are on the branch you just created

# Part 5: Edit Code
Make changes to the code

![Edit Code](https://drive.google.com/uc?id=1kZGcTIOiPGuLtR_PT81edSxJuuk3coCC)

# Part 6: Push Code
![Push Changes](https://drive.google.com/uc?id=10XAK3P89M0C5c9pvmU2TDp3rMsY1g1KK)

1. Check `git status` to see what changed
2. Add changed files to git
3. Use `git commit -m "Message"`to add a commit message
4. Push to the origin of the branch you made (e.g `git push origin new-branch`)

# Part 7: Begin Pull request

Return to your fork on GitHub, and refresh the page. You may see a highlighted area that displays your recently pushed branch:
Click the green Compare & pull request button to begin the pull request.
(Alternatively, if you don't see this highlighted area, you can switch to your branch using the Branch button and then click the New pull request button.)

![Pull Request](https://drive.google.com/uc?id=1qPuSg_DcgLlSQ_dh_A3I4ODudPcmImka)

# Part 8: Create the pull request
![Submit Pull Request](https://drive.google.com/uc?id=163rnw16-XzItztL1KjguYuxgrCuak-nQ)

1. Make sure base is pointed to Main Repository
2. Make sure head is pointed at the branch you just made
3. Is your commit message
4. Is where you will describe what you have changed
5. Make sure this is checked so Maintainers can edit your code if needed
6. Submit your request

# Part 9: Congratulations!

![You Contributed](https://drive.google.com/uc?id=1-1lMWLs0R7FpJtCSSjsryUfmaIVMPhBB)

You have now contributed to an Open Source Project! Thank you for helping grow our community! You are helping build a community that will empower people on their journey to learning!! :heart:

# Part 10: Repeat

Next time you want to contribute all you have to do is start from step 4.4 (`git pull upstream main`)