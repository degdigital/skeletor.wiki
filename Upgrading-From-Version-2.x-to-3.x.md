# Pre-upgrade Steps
1. Backup your `grunt/` directory and `Gruntfile.js` file
2. Backup any polyfill test definitions that you may have added to the `bundleHelper.js` file
3. Make note of any node packages that you may have added to the stock packages included with Skeletor

# Upgrade Steps
1. Download version 3.x of Skeletor
2. Copy and replace the following from version 3.x into your project:
    * Gruntfile.js
    * project-config.js
    * package.json
    * grunt/
    * source/js/bundleHelper.js
    * source/js/polyfillTests.js
3. Using your backup of `Gruntfile.js`, manually copy over your theme configuration settings into `project-config.js`
4. Confirm that any new options in `project-config.js` are configured properly
4. If you modified any files in your `grunt/` directory, manually copy over those modifications from your `grunt`/ directory backup
5. Run `npm install` from the command line
6. If using JSPM, run `jspm install` from the command line
7. Run `grunt` from the command line to build your project
8. Run `export` from the command line to export your project

