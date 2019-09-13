# Set up development environment

In this section you will see **How to set up UNCode on your localhost** to start developing.

### Supported platforms

UNCode is intended to run on Linux (kernel 3.10+). For this guide we will show the steps for Ubuntu and I recommend to use Ubuntu 16.04.

### Steps

1. Install the following dependencies:

   - [docker 1.13.0+](https://docs.docker.com/install/)

   - [docker-compose 1.13.0+](https://docs.docker.com/compose/install/)

   - [mongodb v3.2 or greater](https://docs.mongodb.com/manual/installation/)

   - ```bash
     apt-get install git gcc tidy python3 python3-pip python3-dev libzmq-dev
     ```

2. Install node, this is used for some plugins

```bash
curl --silent --location https://rpm.nodesource.com/setup_8.x | sudo bash -
sudo apt-get install -y nodejs
```

1. Install the Python modules for UNCode:

   Use  a python virtual environment to isolate the modules from python and access to the python compiler easier:

   - Install `virtualenv`:

     ```bash
     apt-get install python-virtualenv
     ```

   - Create a *virtualenv* with `virtualenv -p python3 env_name` in a different folder from the cloned repository.

   - Activate the virtualenv with `source env_name/bin/activate`

   - Install the modules having active the virtual environment:

     ```bash
     pip3 install --upgrade git+https://github.com/JuezUN/INGInious.git
     ```

2. Clone the UNCode repository in a separate folder of the environment:

   ```bash
   git clone https://github.com/JuezUN/INGInious.git
   ```

3. Create a *task* and *backup* folder: 

   ```bash
   mkdir tasks
   mkdir backup
   ```

4. Create a *configuration.yaml* file in the previously cloned folder. You can all see the the *configuration.example.yaml* file. This file specifies which plugins will run when the UNCode deploys, the location where the task files are stored plus several configurations.

   In case this folder is called *INGInious*, the folder should be located in *INGInious/configuration.yaml*. Follow the next template:

   ```yaml
   backend: local
   backup_directory: ../backup # Location of backup directory
   local-config: {}

   mongo_opt:
       database: INGInious
       host: localhost
   superadmins: # List of superadmins for UNCode
     - superadmin 
   tasks_directory: ../tasks # Location of tasks directory
   use_minified_js: true
   plugins:
     - plugin_module: inginious.frontend.plugins.statistics
       use_minified: false # Value to whether use or not minified static files 
     - plugin_module: inginious.frontend.plugins.multilang
       show_tools: true
       use_minified: false 
     - plugin_module: inginious.frontend.plugins.task_cache
     - plugin_module: inginious.frontend.plugins.problem_bank
     - plugin_module: inginious.frontend.plugins.grader_generator
     - plugin_module: inginious.frontend.plugins.custom_input
     - plugin_module: inginious.frontend.plugins.UN_template
       use_minified: false
     - plugin_module: inginious.frontend.plugins.UNCode
     - plugin_module: inginious.frontend.plugins.register_students
   ```

5. Insert a superadmin in the database, you are free to insert the superadmin you want, just remember to update the *configuration.yaml* file:

   ```bash
   mongo # Start the mongo shell
   use INGInious
   db.users.insert({
       "username" : "superadmin",
       "realname" : "superadmin",
       "language" : "en",
       "password" : "964a5502faec7a27f63ab5f7bddbe1bd8a685616a90ffcba633b5ad404569bd8fed4693cc00474a4881f636f3831a3e5a36bda049c568a89cfe54b1285b0c13e",
       "email"    : "superadmin@inginous.org",
       "bindings" : {
       }
   }) # Insert a superadmin called 'superadmin' and 'superadmin' as username and password. The password is coded in sha-512.
   ```

6. Build grader containers to be able to grade the student submissions, run the next commands:

   ```bash
   sudo docker pull unjudge/inginious-c-base
   sudo docker pull unjudge/inginious-c-default
   sudo docker pull unjudge/uncode-c-base
   sudo docker pull unjudge/inginious-c-multilang
   sudo docker pull unjudge/hdl-uncode

   sudo docker tag unjudge/inginious-c-base ingi/inginious-c-base
   sudo docker tag unjudge/inginious-c-default ingi/inginious-c-default
   sudo docker tag unjudge/inginious-c-multilang ingi/inginious-c-multilang
   sudo docker tag unjudge/hdl-uncode ingi/hdl-uncode
   ```

7. Run UNCode. Having the `virtualenv` active, run the next command in the cloned repository:

   ```bash
   ./inginious-webapp
   ```

   After that, if everything went right, you should be able to open UNCode in http://localhost:8080

   Now you should be able to login with the superadmin you registered.