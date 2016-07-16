# Install the server
We need Node.js for the server. With node we can run a javascript server which is handy, because we need some real time action! Therefore we also need Socket.io. A library for node.js to use web sockets for a real-time connection between the client and the server. We use express as our framework for node.js. With express we get a few handy things. Next we are using several other modules which i'm not going to explain here. You can view all the modules or 'dependencies' in the package.json. 

Now, let's get started!

Start by installing Node.js. The package manager is super easy to use. I'd recommend to use that.
https://nodejs.org/

Next we'll copy the github files to the directory where you want to store the server files.
https://help.github.com/articles/cloning-a-repository/

Now, that was easy, right? Let's go make it even simpler!
Browse to the server directory:

    // on Mac:
    cd the/path/to/your/directory

    // on Windows:
    ??? the/path/to/your/directory
Then we need to install all the dependencies. Luckily it's super easy with the cloned repository from github ;)

    npm install
Now we can run the Node.js server with the following command:

    node app.js