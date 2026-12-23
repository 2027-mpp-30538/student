# Accepting and submitting assignments

We use [Classroom50](https://classroom50.org), which gives you your own GitHub repo for each assignment.

## Before the first assignment

1. Give us your GitHub username, so we can add you to the class roster.
2. Watch for an email from GitHub inviting you to `2027-mpp-30538`, and accept it.

## Each assignment

1. Open the accept link in the assignment, sign in with GitHub, and click **Accept assignment**.
2. Click **Open repository**, then clone that repo to your computer.
3. Do your work on a branch, open a pull request, and merge it into `main` before the deadline.
4. Check on GitHub.com that your files are on `main`. We only grade what is on `main` at the deadline.

If the link says **Not a member yet**, post on Ed so we can add you to the roster.

## Optional: accept from the command line

```bash
gh extension install foundation50/gh-student
gh student accept 2027-mpp-30538 <classroom> <assignment>
```

This needs the [GitHub CLI](https://cli.github.com) (on a Mac, `brew install gh`).
