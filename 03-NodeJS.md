# Installation

If you installed Homebrew in the previous step, use it to install NodeJS:

```shell
$ brew install node
```

If not, you can click the big, green *INSTALL* button on the NodeJS web site.

## [Download NodeJS](http://nodejs.org/)

# Testing your installation

After Node is installed, test your installation by running the following command:

```shell
$ npm install -g grunt-cli
```

You should see an animated cursor for a moment or two, then something like the following:

```shell
/usr/local/bin/grunt -> /usr/local/lib/node_modules/grunt-cli/bin/grunt
grunt-cli@0.1.13 /usr/local/lib/node_modules/grunt-cli
├── resolve@0.3.1
├── nopt@1.0.10 (abbrev@1.0.5)
└── findup-sync@0.1.3 (lodash@2.4.1, glob@3.2.11)
```

If the `npm` command isn't available, open a new tab in Terminal and try again. Opening a new tab should make `node` and other related commands available to you from any directory, if they weren't already.

### [[Next: Atom|04 Atom]]