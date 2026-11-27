# deploy-mkdocs-with-github-actions
The .yml file to deploy an mkdocs site to Pages with Actions

## Why

I choose to do this because it's simple.

## Instructions

Let's assume you're working in a virtual environment.

Create/update `requirements.txt` by running this command in the terminal:
```
pip freeze > requirements.txt
```

Then the following to deploy your mkdocs repo to Pages using GitHub Actions:
- Turn on Pages for your repo
- Turn on GitHub Actions for Pages
- Create a new workflow
- Erase it and copy everything from odd.yml to your `.yml`
