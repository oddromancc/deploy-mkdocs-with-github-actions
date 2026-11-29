# deploy-mkdocs-with-github-actions
The .yml file to deploy an mkdocs site to Pages with Actions

## Instructions

I assume you're using a virtual environment.

Create/update `requirements.txt` by running this command in the terminal:
```
pip freeze > requirements.txt
```

Then do this to deploy your mkdocs repo:

- Turn on Pages for your repo
- Turn on GitHub Actions for Pages
- Create a new workflow
- Erase it and copy everything from odd.yml to your `.yml`
