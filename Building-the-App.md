
If you get an error while building for development or production you likely don't have yarn installed. Run `npm i yarn -g` to install yarn globally. Check out the [Yarn's website](https://yarnpkg.com/en/) for more info.

# Development Build
You can run the development build with the following command.

`npm run electron-dev`
or
`yarn electron-dev`

This will start both the react server on localhost:3000 and the electron shell.

# Production Build
You can run a production build with the following command. 

`npm run electron-pack`
or
`yarn electron-pack`

The app is output to the dist folder in the root of the project. Depending on how you set up the build you can either run the EXE under dist or the one under win-unpacked if you want to quickly test.

Currently, the portable build is not able to execute the PS script needed to pack/extract solutions. Use the install build instead.
