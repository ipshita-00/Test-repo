Git to GitHub — Complete Workflow

1. Configure your Git identity

git config --global user.name "Ipshita"

git config --global user.email "your-github-email"

2. Verify
git config --global --list


(In Vs code:)

3. Initialize Git

git init

4. Add your GitHub repository as a remote

git remote add origin YOUR_REPOSITORY_URL

5. Rename your branch

git branch -M main

6. Stage your files

git add .

7. Commit your changes

git commit -m "Initial commit"

8. Push to GitHub

git push -u origin main

9. Check changes

git status
