This page describes the development environment being used at Diamond Light Source to work on web projects.
Therefore, some details may need to be changed depending on the sytem setup you are using.

# node.js and NPM

[Node](https://nodejs.org/en/) is one of the most popular server runtime environments as it is built with Javascript and is entirely free. Node Package Manager (npm) is a mechanism for installing libraries both for client and server code and is used by cs-web-proto.

## Manual installation

Download the right version for your system here: https://nodejs.org/en/download/

It may be necessary to extract the binary into /scratch or a similar local folder you have installation rights over.
In this case, you will also have to manually add the node commands to your path, or add an alias to use the full path each time.

If installed in scratch, add the commands to your path like this:

```bash
PATH="$PATH:/scratch/node-v10.16.1-linux-x64/bin/"
```

## Debian-based systems

```
apt install npm
```

This brings node in as a dependency.

## Using npm

You can then install packages to your node installation with:

```bash
npm install package-name
```

For example, clone the cs-web-proto this wiki is linked to, install the packages it requires and run an instance:

```bash
git clone https://github.com/dls-controls/cs-web-proto.git
cd cs-web-proto
npm install
npm start
```

# Debugging in Firefox

Here are extensions you may wish to add to Firefox to make it easier to debug during development:

- React Developer Tools: https://addons.mozilla.org/en-US/firefox/addon/react-devtools/
  - If you are using an older version of Firefox, it may be necessary to install this extension beforehand: https://addons.mozilla.org/en-US/firefox/addon/disabled-add-on-fix-57-60/
- Redux Devtools - https://addons.mozilla.org/en-US/firefox/addon/reduxdevtools/
- Browser Console - https://developer.mozilla.org/en-US/docs/Tools/Browser_Console
- Remote Debugging - https://www.jetbrains.com/help/webstorm/debugging-javascript-in-firefox.html

# VSCode setup

[VSCode](https://code.visualstudio.com/) is a free IDE developed by Microsoft which has become very popular for web development.
It also has a number of useful extensions which make life a bit easier and will be discussed shortly.

## Installation

From the [downloads page](https://code.visualstudio.com/#alt-downloads) you can download the VSCode binary as a .ar.gz file and extract this to /scratch or a similar local directory you have installation rights over.

You should then be able to start VSCode with:

```bash
/scratch/VSCode-linux-x64/bin/code
```

## Extensions

If you have had to put VSCode in a /scratch type directory, you will also need to take some steps to install your extensions properly.

Go to the VSCode directory and create a folder called data:

```bash
cd /scratch/VSCode-linux-x64
mkdir data
```

You should now be able to use the extensions tab in VSCode to install extensions.

Here are the extensions we have installed in our VSCode installations:

- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) - formats your JS code for you to keep it looking nice and readable, used fairly widely and useful for collaboration
  - We also found it useful to automatically perform formatting on save, set this in the preferences by going to **File > Preferences > Settings** and search for _editor format_ then tick the box entitled _editor: Format On Save_
- [Jest](https://marketplace.visualstudio.com/items?itemName=Orta.vscode-jest) - testing framework which is used in many React projects including cs-web-proto

# Continuous Integration

Our project uses bot [Travis] and [Coveralls] on pushes to evalues commits based on tests and coverage.
Travis will fail if there are any linting errors in JS or TypeScript files or if any of the unit tests fail.
You can test this locally with:

```bash
npm run lint
npm run test
```

Coveralls provides an approximate measure of how much of the code was run from unit tests, although it is far from a perfect metric.
If you are contributing, please try to add some unit tests for the changes you make and fix any linting errors or testing errors.
