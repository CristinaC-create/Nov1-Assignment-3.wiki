# Welcome to my Nov1-Assignment-3 wiki!

Welcome to my NoteKeep wiki! This page serves as a central hub where I organize notes, projects, and resources from my journey in web development. It’s a space for documenting my progress, experiments, and insights as I work through various projects. Here, you’ll find all the essential information needed to get started, use, and contribute to the project.


What’s Included

* **Projects**: Overviews and documentation for my projects, including apps and websites I'm building.
* **Tech notes**: Tips, tricks, and code snippets for HTML, CSS, JavaScript, GitHub and other tools I explore
* **Resources**: A collection of useful links, articles, and references that have helped me along the way.


## Why This Wiki?

This wiki is both a personal reference and a space where I can share what I’m working on. By keeping everything organized here, I can easily track my growth as a developer and keep evolving my skills and knowledge base.

Feel free to explore, and don’t hesitate to check out my other repositories on GitHub!

## Table of Contents
<a href="#installation">Installation</a><br>
<a href="#usage">Usage</a><br>
<a href="#contributing">Contributing</a><br>
<a href="#credits">Credit</a><br>
<a href="#license">License</a><br>

## Installation
1. Install Git

	•	Download Git:
	•	Visit the Git official website and download the installer for your operating system (Windows, macOS, or Linux).
	•	Install Git:
	•	Run the installer and follow the instructions. You can usually go with the default settings 
    unless you have specific preferences.

2. Configure Git with GitHub

	•	Open a terminal (or Command Prompt on Windows) and configure Git with your GitHub username and email:
  git config --global user.name "YourGitHubUsername"
  git config --global user.email "youremail@example.com" 

  •	This associates your commits with your GitHub account.

3. Set Up GitHub Account (if you haven’t already)

	•	Go to GitHub and sign up if you don’t already have an account.
	•	Verify your email if prompted, then log into your GitHub account.

  4. Generate an SSH Key (Optional but Recommended)

	•	To avoid entering your username and password each time you interact with GitHub, set up an SSH key:
	•	Generate SSH Key: 
    ssh-keygen -t ed25519 -C "youremail@example.com"
  •	When prompted, press Enter to save the key in the default location.

	•	Add SSH Key to GitHub:
	•	Copy your SSH key to the clipboard: 
    cat ~/.ssh/id_ed25519.pub

  •	Go to GitHub > Settings > SSH and GPG keys > New SSH key.
	•	Paste the key in the “Key” field, give it a name, and save.

5. Clone or Create a Repository

	•	Clone a Repository:
	•	If you want to download an existing GitHub repository, copy the repository’s SSH URL from GitHub and run:
    git clone git@github.com:username/repository-name.git

  •	Create a New Repository Locally:

	•	To start a new project, initialize Git in the project folder and add your GitHub repository as the remote:
    git init
    git remote add origin git@github.com:username/new-repository.git

  6. Push Code to GitHub

	•	Make changes, commit them, and push your code to GitHub:
    git add .
    git commit -m "Initial commit"
    git push -u origin main 

  
## Usage

**Issues**: Track bugs, enhancements, and tasks

**Projects**: Use project boards to organize and prioritize your work.

**Actions**: Automate workfllows, like testing or deployment of your projects.


## Contributing

Jaxon Lee<br>
Natalie Silva<br>
Layla Khan<br>
Lucas Reed<br>
Maya Brooks<br>
Sophia Patel<br>
Mason Nguyen 

## Resources

### HTML, CSS, and JavaScript
   * Tips, tricks, and tutorials specifically for CSS. [CSS-Tricks](https://css-tricks.com/)
   * In-depth JavaScript tutorials, from basics to advanced topics. [JavaScript](https://javascript.info/)
   * Comprehensive documentation for HTML, CSS, and JavaScript. [MDN Web Docs](https://developer.mozilla.org/)

### Design and UI/UX
 * Powerful tool for designing and prototyping user interfaces collaboratively. [Figma](https://www.figma.com/)

### Learning Platforms and Courses
 * For version control, collaboration, and hosting your repositories. [GitHub](https://www.github.com)
 * Popular and customizable code editor with plugins and extensions. [Visual Studio Code](https://code.visualstudio)


## Credits

### Team Members

	•	CristinaC-create – Project lead, primary developer, and documentation.
	•	Ava Thompson – Frontend design and user experience improvements.
	•	Ethan Martinez – Backend development and API integration.
	•	Sophia Patel – QA testing and feedback.
	•	Lucas Reed – Documentation support and tutorials.

Resources and Libraries 

  •	[JavaScript](https://javascript.info/)<br>
  •	[MDN Web Docs](https://developer.mozilla.org/)<br>
  •	[CSS-Tricks](https://css-tricks.com/)<br>
  •	[Figma](https://www.figma.com/)<br>
  • [GitHub](https://www.github.com)<br>
  • [Visual Studio Code](https://code.visualstudio)
  
## License

Apache 2.0
Read more [**here**](https://www.apache.org)
