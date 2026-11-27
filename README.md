# deploy-mkdocs-with-github-actions
The .yml file to deploy an mkdocs site to Pages with Actions

## Why

This is useful, because of the following:

- can have multiple repos like this
- can have any repo name
- can publish from main branch which means the following:
    - can edit `.md` files from Github itself
    - can update your docs with one commit

## Instructions

Do the following to deploy your mkdocs repo to Pages using GitHub Actions:

- Turn on Pages for your repo
- Turn on GitHub Actions for Pages
- Create a new workflow
- Erase it and copy everything from odd.yml to your `.yml`
