# Run the app
To run Homegames, you'll need:
 - The core Homegames game server (from the [homegames repo](https://github.com/homegamesio/homegames))
 - The Homegames web server (from the [homegames-web repo](https://github.com/homegamesio/homegames-web))

If you're unfamiliar with using Git, here's a pretty good [tutorial from GitHub](https://try.github.io/).

The Homegames game server is a [NodeJS](https://nodejs.org/) application that hosts games for clients to access over a local network.

The Homegames web server is also built in Node. It's responsible for serving the Homegames web client, which makes requests to the local Homegames game server to get game data and display it in a web browser.   

## Cloning the repositories
Once you've installed git on your machine, you'll need to get the code from these repositories by running `git clone`, eg.

`git clone https://github.com/homegamesio/homegames`

`git clone https://github.com/homegamesio/homegames-web`

Once you have the code, you'll need to install dependencies and actually run the Homegames servers.

## Installing Dependencies

Dependencies are managed via [NPM](https://www.npmjs.com/) - Node Package Manager. Each repository has a `package.json` file that contains dependency info as well as other metadata about the package. NPM will look for this file when running `npm install` to figure out what it needs to download for the app to run. 

So basically, make sure you have npm installed, navigate to each directory you want to install dependencies for (eg. `homegames`, `homegames-web`), and run `npm install`. This will create a local directory called `node_modules` which will contain the external code needed to run the app.

## Running the applications
Once you've got the code and installed dependencies, you're ready to run the application(s). 

To run the Homegames game server, navigate to the `homegames` directory and run:

`node game_server.js`

To run the Homegames app server, navigate to the `homegames-web` directory and run:

`node app_server.js`

You should now be able to navigate to `localhost` in your web browser (or `homegames.link`) and see the Homegames dashboard.

# Make a game

# Contributing