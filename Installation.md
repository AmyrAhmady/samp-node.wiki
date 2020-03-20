# Plugin installation
## sampctl users
You know what to do if you're already a sampctl user
```
sampctl package install AmyrAhmady/samp-node
```

## non-sampctl users
Just navigate to [Release](https://github.com/AmyrAhmady/samp-node/releases) tab and download release package related to operating system of your environment, copy `samp-node.so` or `samp-node.dll` to `plugins` folder, add them to your `server.cfg`.
now there should be a file names `node.dll` (for windows package) or `libnode.so.64` (for linux package), copy them to your server root directory, where `samp03svr` or `samp-server.exe` is.


# How to set it up for development
1. install [Node.js](https://nodejs.org/en/download/) so you can use `npm`, it's  a package manager made for nodejs modules/packages. (only if you want to use nodejs modules/packages, if not, you can just *require* files from your `index.js` script.)
2. create a file named `index.js` in your server root directory, that is your entry script, it all starts from here and **samp-node** runs that
3. For using `npm` and nodejs packages, open your terminal and run `npm init`, it's going to ask you some questions for setup, and for entry file, enter index.js if it's not set to that by default
4. Good, now you're done! just open your samp server and **samp-node** plugin will automatically run your code with nodejs

# What you need to do for production
You don't need to install NPM or Node.js on your production server at all, it is all done and managed by **samp-node**
The only thing you need to do is moving your files (`index.js`, `package.json`, `node_modules` folder, or any related other files for running your code) with you server package, just like how it is and how I explained above for development set up