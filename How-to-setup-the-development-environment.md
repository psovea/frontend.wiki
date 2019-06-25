1. Make sure you have _nodejs_ and _npm_ installed on your system. To do this on Ubuntu installations and its derivatives type the command ``sudo apt install nodejs npm``.

2. Clone the repository.

3. Download all dependencies, to do this run command `npm install` in your repository folder. This command will pull all dependencies listed in the _package.json_ file.

4. Now to start the development environment run `npm start` in the repository folder. This will start a local development server on port 8080. The server is capable of _hot reloading_ so making local chances will trigger a reload on the server.

5. To see if the server is working visit [localhost:8080](http://localhost:8080).