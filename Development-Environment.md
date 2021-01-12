# Required Software
* Node Version Manager [Windows Downloads](https://github.com/coreybutler/nvm-windows/releases) running node v12.18.3 currently
   * `nvm install 12.18.3` to install node then `node -v` to verify node installed successfully.
* Once node is installed and the project cloned, run `npm install` to install all the packages in `package.json`
* This project is currently using `Angular 8`

# Running Development Env.

When doing local development, you will need to run two local servers; one to serve the angular development server on port `localhost:4200` (started by running `ng serve`), and the other will run the Node.js Express.js API server on `localhost:8080` (started by running `npm start`)

Any changes to the angular files under `/src/` will cause the Angular development server to quickly recompile and serve the updated files.

And changes to the API files under `/backend/` will cause `nodemon` to react and restart the API server so that the changes will be applied.

I use Visual Studio Code and then split the terminal to have them both running. During development you will get front-end errors in the browser console + this angular terminal. Any calls to the API will show up under the Node.js API terminal started with `npm start`.

> If you get an error at the start of the angular terminal about version mismatch - its okay, this project is currently Angular 8. 



And then once both servers have started up you should be good to start working on the code.



I think the easiest way to start out with this project is to create testing branches, `user-testing` for everyone. These branches will be where you can experiment, then we will have goal specific branches for main development work. 

# What does the Development Environment look like vs. the Production Environment?

See [Production Environment](production-env) 