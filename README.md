# deploy-mkdocs-with-github-actions
.yml to deploy an mkdocs site to Pages with Actions

## Instructions

I assume you're using a virtual environment.

Create/update `requirements.txt` with this terminal command:
```
pip freeze > requirements.txt
```

To deploy your mkdocs repo:

- Turn on Pages for your repo
- Turn on GitHub Actions for Pages
- Create a workflow
- Erase it and paste odd.yml to your `.yml`
