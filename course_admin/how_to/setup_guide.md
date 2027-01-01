# Setup guide

Every computer is different, so setup problems vary from student to student, and you should expect to troubleshoot. **Budget about 5 hours for technical setup in week 1, in addition to the problem set itself.**

If you get stuck, ask at lab or post on Ed.

# Before your first class

## 1. Install git and create a GitHub account

1. Follow the instructions to [install git](https://github.com/git-guides/install-git) on your computer.
2. Create an account at [github.com](https://github.com), or use the one you have. 

## 2. Join the class on GitHub

You need this to get your problem sets and create your final project repository.

1. Fill out [this form](https://docs.google.com/forms/d/e/1FAIpQLSdGAo9rWhvVvJN_mzyD0d2u3HjYe_ntsyFD2XfkBPghyBOzAQ/viewform) with your CNetID and GitHub username.
2. Within a day, GitHub will email you an invitation to `2027-mpp-30538`. Accept it within 7 days. If you can't find the email, sign in to GitHub and open <https://github.com/orgs/2027-mpp-30538/invitation>.

![GitHub invitation, with the Join button circled](images/1_invitation.png)

# In first lab

In these steps you will make your own copy of the course repository, then bring it and your first problem set onto your computer. We will go over steps 3 to 6 in the week 1 lab. You can also follow them on your own if you would like to get ahead.

## 3. Fork the course repo

A fork is your own copy of the course materials -- the repository that this document is in -- on GitHub. We will cover what fork, repository, and Github are in more detail in lecture 2.

1. Go to <https://github.com/2027-mpp-30538/student> and click **Fork**, at the top right.

   ![Course repo page, with the Fork button circled](images/2_fork_button.png)

2. Under **Owner**, choose your own username. Then click **Create fork**.

   ![Create a new fork page, with the Create fork button circled](images/3_create_fork.png)

3. You are now on your "fork" -- your copy of the class repository on your online Github account. Check that it says "forked from 2027-mpp-30538/student" under the name. In steps 4 and 5 you will bring it onto your own computer.

   ![Your fork, with the forked from line circled](images/4_your_fork.png)

## 4. Link your computer to your GitHub account

1. Follow the instructions to install [GitHub CLI](https://cli.github.com/).
2. Open Terminal (Mac) or PowerShell (Windows), type `gh auth login`, and follow the steps.
3. Tell git who you are, so that your name is attached to your commits. You only need to do this once per computer. Run these with your own name and the email address on your GitHub account:

   ```
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```

## 5. Clone your fork to your computer

Cloning copies your fork from GitHub to your computer. In Terminal or PowerShell, go to the folder where you want to keep the course materials. Then run this with your own username:

```
git clone https://github.com/YOUR-USERNAME/student.git
cd student
```

## 6. Clone your first problem set

Each problem set has its own template repository, which you will clone to your computer. You record your answers in the copy on your computer, then submit by merging your work into `main`.

1. Open the accept link in Problem Set 1 and accept the assignment. See [Accepting and submitting assignments](accept_assignments.md).
2. Click **Open repository**. On that page, click the green **Code** button, choose **HTTPS**, and copy the address.
3. In Terminal or PowerShell, go back to the folder where you keep your course materials. If you just finished step 5, you are inside the `student` folder, so run `cd ..` first. Don't clone one repo inside another.
4. Type `git clone`, then a space, then paste the address. It will look like this:

   ```
   git clone https://github.com/2027-mpp-30538/ppha-30538-2027-ps1-YOUR-USERNAME.git
   ```

5. Check that you have a new folder with `ps1.qmd` in it.


# After lab

## 7. Getting new materials during the quarter

We add materials to the course repo throughout the quarter. Your fork does not update by itself -- instead you will have to `git pull` to get the latest materials on your computer.

1. On your fork's GitHub page, click **Sync fork**, then **Update branch**.

   ![Your fork, with the Sync fork button circled](images/5_sync_fork.png)

2. In your `student` folder, run `git pull`.

To avoid merge conflicts, don't edit the files directly. If you are taking notes, you should make a copy with a different name to take notes on.

## 8. Install the Python packages

You need these to render your problem sets to PDF.

1. From inside the `student` folder, run:

   ```
   conda env create -f environment.yml
   conda activate dap
   python -m ipykernel install --user --name dap --display-name "dap"
   ```

2. Run `conda activate dap` each time you open a new terminal to work on this course.

# Next

When you are ready to submit a problem set, follow [Accepting and submitting assignments](accept_assignments.md).
