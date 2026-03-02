**pnpm is package manager to manage multiple packages in a monorepo.**

- share dependencies and node modules across differnt packages in a repo
- link local packages together inside workspace.

## File pnpm-workspace.yaml
- pnpm workspace contain this file in the root of the repo
- this tells pnpm which folders are packages in the workspace using packages list

## why pnpm over npm
- pnpm uses hard links to share dependencies and node modules across packages
- speed and mono repo feature 

## pnpm commands 
pnpm install
Installs dependencies for all workspace packages (web, api, and packages).

pnpm --filter web dev
Runs pnpm dev only in the web app

pnpm --filter api dev
Runs the dev server for the API app.

pnpm --filter @mirfa/crypto build
Builds just the @mirfa/crypto package (your shared crypto library).

pnpm --filter web build
Builds the web app; in your scripts you even chain building @mirfa/crypto before Next build:

