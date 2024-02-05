# **First Day Learning of Internship**
***

# **Conventional Commit**

I Learn about Commit conventions provide a structured and standardised way to document changes that also contain the structural elements like fix, feat etc. and also seven rules.

# **Why these rules and conventions important to follows : **
## **Importance of Conventions : **
1. Helps Conventional commit to Automatically generate CHANGELOGs.
2. Communicating the nature of changes to teammates, the public, and other stakeholders.
3. Triggering build and publish processes.
4. Making it easier for people to contribute to your projects, by allowing them to explore a more structured commit history.

## **Importance of Rules Conventions:**
1. Facilitates the code review process, helps team members understand the purpose and make changes.
2. Provides detailed history.
3. Enhanced readability and consistency.
4. Group related changes about tasks in a single comment.
5. Provides a structured approach to development.

# **What I Learn Through this Task:**


The commit message should be structured as follows:

<type>[optional scope]: <description>
[optional body]
[optional footer(s)]

Here's a brief explanation of each part:
<type>: Describes the purpose of the commit (e.g., feat, fix, docs, style).
[optional scope]: Specifies the module, component, or area of the project affected
<description>: A concise and clear description of the change.
[optional body]: Additional details about the commit. It's optional and can provide more context.
[optional footer(s)]: Additional information, such as references to issues, breaking changes, or any other relevant notes. Multiple footers can be used.

The commit contains the following structural elements: 

Fix:  a commit of the type fix patches a bug in your codebase.
feat :  a commit of the type feat introduces a new feature to the codebase.
It also contains other than that i.e build:, chore:, ci:, docs:, style:, refactor:, perf:, test: and others.
BREAKING CHANGE: a commit that has a footer BREAKING CHANGE:, or appends a ! after the type/scope.

The seven of Git commit Message : 

Separate Subject from body with a blank line.
[Limit the subject line to 50 characters](https://cbea.ms/git-commit/#limit-50)
[Capitalise the subject line](https://cbea.ms/git-commit/#capitalize)
[Do not end the subject line with a period](https://cbea.ms/git-commit/#end)
[Use the imperative mood in the subject line](https://cbea.ms/git-commit/#imperative)
[Wrap the body at 72 characters](https://cbea.ms/git-commit/#wrap-72)
[Use the body to explain what and why vs. how](https://cbea.ms/git-commit/#why-not-how)