# Understand Git branch, pull/merge request
I learned about git branches,created a few branches on my GitHub,and also merged the code of the newly created branch to the main branch.

## 1.What is Git Branch:
In Git, branches are a part of your everyday development process. Git branches are effectively a pointer to a snapshot of your changes.
In Git, a branch is a pointer to one specific commit.
![image](https://github.com/Gayatri4857/conventional_commits/assets/146978849/a72f5093-8218-4de9-9cc0-b00c480be621)

## 2.For creating branches on GitHub Here are few comments used:
### Commands for creating branch on GitHub:
1. Git branch branch_name : 
By using this command we can create a new branch.
2. Git checkout branch_name:
By using this command we can switch to the first branch which can be said as the main branch.
3. git checkout -b new_branch:
By using this command we can create the second branch needed.
4. git push -u origin new_branch: 
By using this command we can push this branch to our repository
By this we can create a new branch and also we can add the code in that branch.
### Commands for creating merging new branch into main branch : 
1. git pull origin main: 
It pulls the latest changes from git.
2. git merge new_branch:
Merge a new branch in the main branch.
3. git push origin main:
Push the changes into the repository.
## 3.Naming conventions in Git branches :
1. Lowercase and Hyphen-separated: Stick to lowercase for branch names and use hyphens to separate words. For instance, feature/new-login or bugfix/header-styling.
2. Alphanumeric Characters: Use only alphanumeric characters (a-z, 0–9) and hyphens. Avoid punctuation, spaces, underscores, or any non-alphanumeric character.
3. No Continuous Hyphens: Do not use continuous hyphens. feature--new-login can be confusing and hard to read.
4. No Trailing Hyphens: Do not end your branch name with a hyphen. For example, feature-new-login- is not a good practice.
Descriptive: The name should be descriptive and concise, ideally reflecting the work done on the branch
## 4. Feature branch concepts:
In Git, a feature is an attribute or characteristic that adds value to the product. It could be a new feature, an improvement of existing features, bug fixes, or any other changes. A feature branch is a type of branch in Git typically used to develop new features for the software.
![image](https://github.com/Gayatri4857/conventional_commits/assets/146978849/bf506a3f-d3d3-4eda-a1e5-948949c53748)

## 5. Questions asked in Interview on the above concepts are : 
### a. Git Commit Conventions:
 1. What are the seven rules of a great Git commit message?

Ans :  1.Separate Subject from body with a blank line.
       2. Limit the subject line to 50 characters.
       3. Capitalise the subject line
       4. Do not end the subject line with a period
       5. Use the imperative mood in the subject line.
       6. Wrap the body at 72 characters
       7. Use the body to explain what and why vs. how.
### b.Git Conventions:
1. Explain the importance of Git conventions in a collaborative development environment.

 Ans : The Git version control system is a collaborative development of code management that uses the elements of a distributed source code repository. 
       It enhances the tracking mechanism and upholds the integrity of the source code in its original form.
### c. Git Branching:
1. Describe the purpose of branches in Git and why they are essential.

 Ans : In Git, branches are a part of your everyday development process. Git branches are effectively a pointer to a snapshot of your changes. When you 
       want to add a new feature or fix a bug—no matter how big or how small—you spawn a new branch to encapsulate your changes.

2. How do you create a new branch in Git?

Ans : The git branch command can be used to create a new branch. When you want to start a new feature, you create a new branch off main using git 
      branch new_branch . Once created you can then use git checkout new_branch to switch to that branch.
### d. Git Merging:
1. What is a merge conflict, and how do you resolve it in Git?

Ans : Conflicts generally arise when two people have changed the same lines in a file, or if one developer deleted a file while another developer was 
      modifying it. In these cases, If there are conflicting changes between the branches, Git will prompt you to resolve the conflicts manually. After 
      resolving conflicts, you need to add the changes and complete the merge.
