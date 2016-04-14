The following procedures are necessary for the project to work on the deployment server and your local machine:

**Prerequisited**
* Node.js installed
* MySQL installed

**Build commands**
* Git clone the repository to the local machine/server (This is only necessary once per machine)
* Run npm install in the root of the project
* Run npm run build in the root of the project 
* Inside your Mysql cli/workbench run all the commands stored in **hikingworld\project_files\sql.txt** (These files will create the required database tables)

**Run commands**
* npm start (This will boot the http server)
* Inside your desired browser navigate to localhost:3000
* Now the website is running. If anything is not working try to re-run all the build steps. You can watch the errors and messages from the command line during execution.