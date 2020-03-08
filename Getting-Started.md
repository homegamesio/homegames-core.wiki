# Run the app
To run Homegames, you'll need:
 - The core Homegames game server (from the [homegames repo](https://github.com/homegamesio/homegames))
 - The Homegames web server (from the [homegames-web repo](https://github.com/homegamesio/homegames-web))

If you're unfamiliar with [Git](https://en.wikipedia.org/wiki/Git), here's a pretty good [tutorial from GitHub](https://try.github.io/).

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

The web app uses `webpack` to bundle `app.js` and dependencies in `squishjs` into a single `bundle.js` file. We haven't figured out a good way to add webpack as a dependency in `package.json` because we don't really know what we're doing. My personal method for doing this is installing `webpack` globally via `npm`, eg. 

`npm install -g webpack`.

Once webpack is installed, run it in the same directory as `webpack.config.js`, simply by running the command `webpack`. This will create a file called `bundle.js` in the `web` directory, which is then served by the app server.

## Running the applications
Once you've got the code and installed dependencies, you're ready to run the application(s). 

To run the Homegames game server, navigate to the `homegames` directory and run:

`node game_server.js`

To run the Homegames app server, navigate to the `homegames-web` directory and run:

`node app_server.js`

You should now be able to navigate to `localhost` in your web browser (or `homegames.link`) and see the Homegames dashboard.

# Make a game

To make a new game, you'll need a class that extends the base Homegames `Game` class and add it to the `games` directory. You'll also need to add a reference to your new game in `games/index.js`

The following instructions will show you how to create a new "game" that shows the text "Hello, world!" on a colored background.

## Create a new game file

Create a file called `my-new-game.js` under the `src/games` directory (`homegames/src/games/my-new-game.js`)
```
const Game = require('./Game');
const { GameNode, Colors } = require('squishjs');

class MyNewGame extends Game {
    constructor() {
        super();
        this.root = GameNode(
            Colors.BLUE, 
            null, 
            {x: 0, y: 0}, 
            {x: 100, y: 100},
            {x: 50, y: 50, text: 'Hello, world!'}
        );
    }

    getRoot() {
        return this.root;
    }
}

module.exports = MyNewGame;
```

This code imports the base `Game` class from the same directory as well as `GameNode` and `Colors` from `squishjs`, which is essentially the Homegames "engine". A `Game` is a [tree](https://en.wikipedia.org/wiki/Tree_(data_structure)) consisting of `GameNodes`, and the Homegames `squisher` will send a [serialized](https://en.wikipedia.org/wiki/Serialization) version of
the tree over the network to clients. 

A game simply has to tell the squisher which game node is the root, and the squisher handles the rest.

The game above consists of a single `GameNode` that has a blue background with "Hello, world!" in the center.

## Add it to games/index.js

In `src/games/index.js`, add the following line at the top of the file:

`const MyNewGame = require('./my-new-game');`

Then at the bottom in the `module.exports` object, add the module you just imported, eg.:
```
module.exports = {
    NameTest,
    TextTest,
    ...,
    MyNewGame
};
```

## Restart the game server
Once you've added your new game and referenced it in `src/games/index.js`, simply restart the game server:
`node game_server.js`

Now when you navigate to `homegames.link` in your browser, you should see your new game in the dashboard.

# Contributing

## Issues
If you encounter any issues with any of this stuff, please don't hesitate to reach out to us. We're always willing to help and feedback of any kind is always appreciated. You can create a [GitHub issue](http://github.com/homegamesio/homegames/issues), [send us an email](http://homegames.io), post on [our subreddit](http://reddit.com/r/homegames), or [tweet at us](http://twitter.com/homegamesio).

## Adding a game to the repo
Once you've created your game, [create a pull request](https://github.com/homegamesio/homegames/pulls) to merge your branch into the master Homegames branch. We don't really have any rules or restrictions quite yet since we haven't had any community contributions yet. But basically, don't steal content from others and don't make anything super offensive. If you're unsure about whether your idea would be approved, please don't hesitate to reach out to us. 

If you're unfamiliar with pull requests, you can learn more [with this info from GitHub](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests)