# Goals (in descending order of importance)
- Deploy as little as possible
- Have "watch" functionality for dev env
- When there is an error in the build, it should fail as soon as possible
- Set up new dev machine as easy as possible
- When there is no error in the build, it should not do redundant/duplicate actions
- Have "watch" functionality for tests

# Option 1: passwordkeeper-way

## Goals

- [x] Deploy as little as possible
- [x] Have "watch" functionality for dev env
- [ ] When there is an error in the build, it should fail as soon as possible
- [x] (not ideal) Set up new dev machine as easy as possible
- [ ] When there is no error in the build, it should not do redundant/duplicate actions
- [x] (possible but not implemented yet) Have "watch" functionality for tests

## How

Separated Docker images for frontend, backend, e2e.

***

In order to run lint checks, we need:
- build frontend
- build backend

What should we actually need: 
- just eslint

***

In order to run Karma unit tests, we need:
- build frontend
- build e2e
- pull selenium image

What should we actually need: 
- build frontend 
- pull headless chrome

***

In order to run backend unit tests (which we currently don't have), we need:
- build frontend
- build backend

What should we actually need: 
- build backend

***

In order to run e2e tests, we need:
- build frontend
- build backend
- build e2e
- pull selenium image
- pull postgres image

What should we actually need: 
- exactly that

***

In order to run REST API tests, we need:
- build frontend
- build backend
- build e2e
- pull selenium image
- pull postgres image

What should we actually need:
- build backend
- mocha, axios
- pull postgres image

## Other Issues

- Adding/removing any npm module from subproject requires complete redownload of all npm modules for that subproject
- If 2 or more subprojects require same npm module, it gets downloaded 2 or more times (for each subproject separately)
- Webpack build in frontend image gets completely ignored in the frontend container and has to be built separately - can often lead to frustrating behavior in dev environment
