# Contributing to the Mergington High Extra-Curricular Activities Website

Thank you for your interest in contributing to the Mergington High Extra-Curricular Activities Website! Whether you want to add your club's activities, fix a bug, or suggest new features, this guide will help you get started. 🎉

## Getting Started

### What You'll Need

- A GitHub account (free to create at github.com)
- Basic familiarity with Git and GitHub
- Python 3.8+ installed on your computer (for local testing)
- A text editor like VS Code

### Setting Up Your Local Environment

1. **Fork this repository** by clicking the "Fork" button at the top of this page
2. **Clone your fork** to your computer:
   ```bash
   git clone https://github.com/YOUR-USERNAME/skills-introduction-to-repository-management.git
   cd skills-introduction-to-repository-management
   ```
3. **Install dependencies** (if any):
   ```bash
   pip install -r requirements.txt
   ```
4. **Test the website locally**:
   ```bash
   python app.py
   ```
   Then visit http://localhost:5000 in your browser

## How to Contribute

### 🐛 Reporting Bugs

Found something broken? Help us fix it!

1. Check if the bug has already been reported in [Issues](../../issues)
2. If not, create a new issue with:
   - A clear title describing the problem
   - Steps to reproduce the bug
   - What you expected to happen vs. what actually happened
   - Screenshots if helpful

### 💡 Suggesting Enhancements

Have ideas for new features?

1. Open an issue to discuss your idea first
2. Explain why this feature would help students/teachers
3. Provide examples of how it would work

### 🔧 Making Changes

1. **Create a new branch** for your changes:
   ```bash
   git checkout -b your-feature-name
   ```
   Use descriptive names like `add-chess-club` or `fix-login-bug`

2. **Make your changes** following our style guidelines below

3. **Test your changes** thoroughly:
   - Make sure the website still loads
   - Check that existing features still work
   - Test on different screen sizes if you changed the UI

4. **Commit your changes** with a clear message:
   ```bash
   git commit -m "Add chess club to activities list"
   ```

5. **Push to your fork**:
   ```bash
   git push origin your-feature-name
   ```

6. **Create a Pull Request**:
   - Go to the original repository
   - Click "New Pull Request"
   - Select your branch
   - Fill out the PR template completely
   - Wait for review from a teacher or maintainer

## Style Guidelines

### Python Code
- Follow PEP 8 style guidelines
- Use descriptive variable names
- Add comments for complex logic
- Keep functions small and focused

### HTML/CSS
- Use semantic HTML tags
- Keep CSS organized and commented
- Ensure mobile responsiveness
- Test accessibility with screen readers

### Club Activity Information
When adding new club activities, include:
- Club name and description
- Meeting times and location
- Faculty advisor name
- Contact information
- Any prerequisites or materials needed

## Review Process

All contributions go through review to ensure quality:

1. **Automated checks** run when you create a PR
2. **Teacher review** - At least one faculty member must approve
3. **Student maintainer review** - For major changes
4. **Testing** - Changes are tested in a staging environment

Reviews typically take 2-3 school days. Please be patient!

## Getting Help

- **Questions?** Open an issue with the "question" label
- **Stuck on setup?** Ask in the Computer Science classroom (Room 204)
- **Need a mentor?** Contact Ms. Rodriguez or Mr. Chen

## Recognition

Contributors will be:
- Listed in our Contributors section
- Recognized in school announcements for major contributions
- Eligible for community service hours (see Ms. Rodriguez)

Thank you for helping make our school's website better! 🏫✨
