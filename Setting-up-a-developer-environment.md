Obojobo uses javascript on both the client and server.  The upside is this streamlines things a little (same testing framework, same language, same tooling for frontend and backend).

The UCF team behind Obojobo exclusively develops on MacOS, so we suggest doing the same yourself.  It is possible to use other platforms, but we haven't smoothed out any bumps for them (we welcome any PR's that address issues developing on other platforms, but don't currently plan on seeking them out so we can focus on features).

You're going to need node and yarn.  We highly suggest using nvm to manage node versions, as we keep supported node versions pretty narrow, and update to newer versions fairly often.  You may find yourself having to switch node versions between branches.  NVM is perfect for this (as are these types of tools for all languages, if you have any experience with rvm or pyenv, you already understand how these work).

Internally we:

1. Install nvm using [homebrew](https://brew.sh/) (highly suggest not installing node or yarn directly via homebrew)
2. Install the version of node used by obojobo (check `engines` directive in [package.json](https://github.com/ucfopen/Obojobo/blob/master/package.json))
3. Install [yarn](https://classic.yarnpkg.com/en/) using npm `npm install -g yarn`
4. Install [Docker for Mac](https://www.docker.com/get-started) (to run a [PostgreSQL](https://www.postgresql.org/) [container](https://hub.docker.com/_/postgres))
5. [Fork](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) obojobo on github and clone to your machine using git
6. Run `yarn install` (or just yarn) to install all the dependencies
7. Run `yarn db:rebuild` to create your PostgreSQL container and run db migrations
8. Run `yarn dev` to start a development server! (watch console output for the address to open in your browser)
9. Visit `https://<yourlocalhost>:<port>/dev` to find the developer dashboard