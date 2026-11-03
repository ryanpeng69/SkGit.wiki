Authentication is needed for actions such as fetch, pull, and push. 

Table of contents:
- [GitHub](#GitHub)
- [GitLab](#GitLab)

# GitHub

## 1. How to get your token:
1. Navigate to [Personal Access Tokens](https://github.com/settings/personal-access-tokens).
2. Click on `Generate new token`.
<img width="921" height="316" alt="Personal Access Tokens" src="https://github.com/user-attachments/assets/ac2ccef7-0550-475c-aca2-f3d9fc06b1d9" />

3. Choose a name for it and select the permission you want.
4. Click on `Generate token`.

## 2. How to use your token:
1. Open `plugins/SkGit/credentials.yml`.
2. Paste your token to the **name** field.
3. Run command `/skgit reload`.

# GitLab
1. Open `plugins/SkGit/credentials.yml`.
2. Type your username in the **name** field.
3. Type your password in the **password** field.
4. Run command `/skgit reload`.