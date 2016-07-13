# Install the server for OS X
We need Node.js for the server. With node we can run a javascript server which is handy, because we need some real time action! Therefore we also need Socket.io. A library for node.js to use web sockets for a real-time connection between the client and the server. At last we use express as our framework for node.js. I'm using Homebrew on Mac to install node.js and then I use the Node Package Manager (NPM) to install express and socket.io.

Let's see how it's done!

Start by install Homebrew via the terminal:
http://brew.sh

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
Install Node.js via brew:
https://nodejs.org/en/download/package-manager/#osx

    brew install node
Or install Node.js via it's package. Which is easier.    
    
Next we'll add express to our directory.
https://expressjs.com/en/starter/installing.html

Make a new directory for the app:

    mkdir RTS
    cd RTS
Then start installing express into the new directory:

    npm init
Follow the steps in the terminal. Use app.js as the name and use the correct github repository.
And finish with installing express in the directory:

    npm install express --save
Install Socket.io

    npm install socket.io
Happa that was another dependency! Now we need Passport.

    npm install passport
    npm install passport-local
Now we can run the Node.js server with the following command:

    node app.js