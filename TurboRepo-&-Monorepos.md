## Anatomy 
A very common JS/TS Turborepo layout looks like:

apps/
web/ (Next.js frontend)
api/ (Node/Express backend)

packages/
ui/ (shared React components)
types/ (shared TypeScript types)
utils/ (shared helpers)

Root: package.json, turbo.json, tsconfig.base.json, .gitignore

Workspaces (pnpm/yarn/npm) are configured in the root package.json (e.g. "workspaces": ["apps/*", "packages/*"]), and Turborepo uses that workspace graph to know how apps depend on packages

single package workspace
multi package workspace

## Creating a new turbo repo
npx create-turbo@latest

## package.json
- dependencies
- devDependencies
- scripts
- workspaces

## package folder strucutre 
- package.json : include package `name` which will be exported further
also `exports:` define the entry point of the package

## turbo CLI
- for building fast and remotly connection and caching

## .turbo folder 
it is automatically created by turbo to contain cache and logs of build and test and tasks so that next time it can run tasks faster

## How turbo repo caching works
It hashes the input of any tasks and for any new task check the fingerprint of previous hashed task if it matched then cache hit other cache miss
for build process input like : dependencies, files, env, config

## what does tasks mean in turbo repo
Tasks are the commands that are run on the packages in the monorepo
for example : build, test, lint, dev, etc

## what is mono repo
mono repo is a single repository that contains multiple packages/apps sharing code each other

## what is turborepo 
turbo repo build system for monorepo which is high performance and fast

## why turbo repo over other tools
- fast and efficient caching
- remote caching
- incremental builds
- dependency graph
- task orchestration
- remote caching
- incremental builds
- dependency graph
- task orchestration

## remote caching??
turbo repo can store the cache online like in vercel and if needed versal can build it from there faster instead of building from scratch

## task graph
it is a directed acyclic graph which shows the dependencies between tasks, 
node shows the task and edge shows the depends on relation which is defined in `package.json` `dependsOn` field

## topological order
turborepo uses topological order for running task in DAG

## task pruning
reducing task for a specific task like if a web build need two other packages to build then why run others
either by using filter in turbo run build command or by using turbo prune command line

