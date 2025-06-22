Welcome to the Billing wiki!
Deployment guidelines

To deploy a project on GitHub, you first need to initialize a local Git repository, add and commit your project files, and then push them to a new or existing GitHub repository. For web projects, GitHub Pages can be used to host the site directly from your repository. You can also leverage GitHub Actions for more complex deployment workflows. 
Steps to deploy a project on GitHub:
1. Create a GitHub Repository:
Navigate to your GitHub account and create a new repository. You can choose to make it public or private. 
If you're deploying a website, consider naming the repository your-username.github.io for GitHub Pages to work seamlessly. 
2. Initialize a Local Git Repository:
Open your terminal or command prompt. 
Navigate to the root directory of your project. 
Run git init to initialize a local Git repository. 
3. Add and Commit Project Files:
Use git add . to stage all the files in your project. 
Run git commit -m "Initial commit" or a similar message to commit the changes. 
4. Connect Local Repository to GitHub: 
If you created a new repository on GitHub, copy the remote repository URL. 
Run git remote add origin <repository URL> to link your local repository with the remote one. 
If you already have a remote repository, skip this step. 
5. Push to GitHub:
Run git push -u origin main (or git push -u origin master depending on your branch name) to push your local changes to the remote GitHub repository. 
For GitHub Pages:
1. Enable GitHub Pages:
Go to your repository's settings on GitHub.
Scroll down to the "GitHub Pages" section.
Select the branch (usually main or master) and a folder (usually / or /docs) from which to serve the website.
Click "Save".
2. Access Your Website:
Your website will be accessible at http://<your-username>.github.io/<your-repository-name> or http://<your-username>.github.io if it's the your-username.github.io repository. 
For more advanced deployments: 
GitHub Actions:
You can create workflows using GitHub Actions to automate tasks like building, testing, and deploying your project upon pushes to specific branches. 
Third-party services:
Services like Netlify, Vercel, or Porter.run offer more streamlined deployment workflows from GitHub repositories. 
This video demonstrates how to deploy a static website using GitHub Pages:

https://www.youtube.com/watch?v=OltY8JIaP-4&t=134
