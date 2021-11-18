# Step 1: Sign into GitHub
Sign into your GitHub account, or create a free [GitHub account](www.github.com) if you don't have one.

# Step 2: Fork the project repository
Find the project's repository on GitHub, and then "fork" it by clicking the Fork button in the upper right corner:
This creates a copy of the project repository in your GitHub account. In the upper left corner, you will see that you are now looking at a repository in your account:
![How to Fork](https://drive.google.com/uc?id=1M4r3mDCuPxpZYdsb5YxPQMvX47r7dAEc)

# Step 3: Clone your fork
While still in your repository, click the green Clone or download button and then copy the HTTPS URL:
Using Git on your local machine, clone your fork using the URL you just copied: git clone URL_OF_FORK.
Cloning copies the repository files (and commit history) from GitHub to your local machine. The repository will be downloaded into a subdirectory of your working directory, and the subdirectory will have the same name as the repository.
![How to Clone](https://drive.google.com/uc?id=1IPOwXkQNIVGAFQZ5rEDzK8s53-sdnf7I)

# Step 4: Next Steps
![Next Steps](https://drive.google.com/uc?id=15UorOGbTNmcrwmJi2gdcAdrJuQVGRaNo)

1. Navigate into project directory(This is where you did got clone)
2. Check if your fork is pointing at your origin (It should be automatically)
3. Add upstream that connects to the actual repository (Not the one you cloned, just copy what is typed in image)
4. Pull updates from upstream (Should be updated if you just cloned)
5. Create new branch (Name it what you want e.g new-resource)
6. Make sure you are on the branch you just created

# Step 5: Edit Code
Make changes to the code

![Edit Code](https://drive.google.com/uc?id=1kZGcTIOiPGuLtR_PT81edSxJuuk3coCC)

# Step 6: Push Code
![Push Changes](https://drive.google.com/uc?id=10XAK3P89M0C5c9pvmU2TDp3rMsY1g1KK)

1. Check `git status` to see what changed
2. Add changed files to git
3. Use `git commit -m "Message"`to add a commit message
4. Push to the origin of the branch you made (e.g `git push origin new-branch`)

# Step 7: Begin Pull request
Return to your fork on GitHub, and refresh the page. You may see a highlighted area that displays your recently pushed branch:
Click the green Compare & pull request button to begin the pull request.
(Alternatively, if you don't see this highlighted area, you can switch to your branch using the Branch button and then click the New pull request button.)

![Pull Request](https://drive.google.com/uc?id=1qPuSg_DcgLlSQ_dh_A3I4ODudPcmImka)

# Step 8: Create the pull request
![Submit Pull Request](https://drive.google.com/uc?id=163rnw16-XzItztL1KjguYuxgrCuak-nQ)

1. Make sure base is pointed to Main Repository
2. Make sure head is pointed at the branch you just made
3. Is your commit message
4. Is where you will describe what you have changed
5. Make sure this is checked so Maintainers can edit your code if needed
6. Submit your request

# Step 9: Congratulations!

![You Contributed](https://drive.google.com/uc?id=1-1lMWLs0R7FpJtCSSjsryUfmaIVMPhBB)

You have now contributed to an Open Source Project! Thank you for helping grow our community! You are helping build a community that will empower people on their journey to learning!! :heart:

# Step 10: Repeat

Next time you want to contribute all you have to do is start from step 4.4 (`git pull upstream main`)