## How to have the development envirnoment

First of all install [NodeJs](https://nodejs.dev/en/download/) **version 14**

If you have other nodejs version installed in your machine you can use [nvm](https://github.com/coreybutler/nvm-windows) to select the right version using the command: `nvm use 14`

(to install node from cli `nvm install node14` command can also be used)

### Run the web application

#### 1 Server start

First of all you have to start the server, go in server folder and install the dependencies using:
`npm install`

Then start the server with
`npm start`

(the server will use an existing db with some users and surveys, more info in the README.md file)

#### 2 Client start
When the server is ready (by default on localhost:3001), go in client folder and install the dependencies using:
`npm install`

Then start the client with
`npm start`

The client will start by default on localhsot:3000

## Homepage

![image](https://user-images.githubusercontent.com/62254235/209872441-8332164f-3360-4433-9f86-21cd7b8f615a.png)
