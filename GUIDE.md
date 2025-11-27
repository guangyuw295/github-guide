# GitHub Guide

Welcome to the GitHub Guide! This document will help you understand how to use GitHub for version control, collaboration, and project management.

---

## 1. What is GitHub?

GitHub is a web-based platform for version control using Git. It helps individuals and teams collaborate on code, track changes, and manage software projects.

---

## 2. Creating a Repository

A repository (repo) is a storage space for your project.

**To create a new repo:**
1. Log in to GitHub.
2. Click the "+" in the top right and select "New repository."
3. Name your repository and choose visibility (public/private).
4. (Optional) Add a README for project info.

---

## 3. Setting Up Git Locally

1. Install [Git](https://git-scm.com/).
2. Configure your name and email:
    ```sh
    git config --global user.name "Your Name"
    git config --global user.email "you@example.com"
    ```

---

## 4. Cloning a Repository

To download a repository to your local machine:
```sh
git clone https://github.com/your-username/your-repo.git
```

---

## 5. Making Changes & Pushing

1. Add or change files in your local repo.
2. Stage changes:
    ```sh
    git add .
    ```
3. Commit your work:
    ```sh
    git commit -m "Describe your changes"
    ```
4. Push changes to GitHub:
    ```sh
    git push
    ```

---

## 6. Branches

- Use branches to work on features or fixes separately from the main codebase.
- Create a new branch:
    ```sh
    git checkout -b feature-branch
    ```
- After making changes, push your branch and open a pull request (PR) on GitHub.

---

## 7. Pull Requests (PRs)

- PRs let you propose changes to a repository.
- Reviewers can comment, approve, or request changes.
- Once approved, the PR can be merged.

---

## 8. Collaboration & Issues

- Use **Issues** to report bugs or request features.
- Assign issues and add labels for organization.
- Comment, close, or reference issues in commits/PRs.

---

## 9. Useful Tips

- Sync your forked repo with the original:
    ```sh
    git remote add upstream https://github.com/original/repo.git
    git fetch upstream
    git merge upstream/main
    ```
- Use `.gitignore` to exclude files from version control.
- Protect branches to require approval before merging.

---

## 10. Resources

- [GitHub Docs](https://docs.github.com/)
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)

---

Happy coding!