Welcome to the Solution Assistant wiki!

If you get an error while building for development or production you likely don't have yarn installed. Run `npm i yarn -g` to install yarn globally. Check out the [Yarn's website](https://yarnpkg.com/en/) for more info.

# Development Build
You can run the development build with the following command.

`npm run electron-dev`

This will start both the react server on localhost:3000 and the electron shell.

# Production Build
You can run a production build with the following command. 

`npm run electron-pack`

The app is output to the dist folder in the root of the project. Depending on how you setup the build you can either run the EXE under dist or the one under win-unpacked if you want to quickly test.

**Please note** that a portable build type may take 30+ seconds to load initially you will just see a blank shell.

