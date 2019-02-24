# How to set up automatic backups
In order to set up the automatic backup and set some crons, we should set up the ssh keys and put them in the remote repository.

1. Configure the ssh on the remote. Follow the instructions on this page: https://docs.gitlab.com/ee/ssh/ (If your remote repository is not on GitLab, these instructions work for almost all of them, as the process to generate the ssh key is the same).
2. The previous process must be done also for the **root user**. That means you must run the command to generate the ssh key as sudo: `sudo ssh-keygen ...` and also copy this key on GitLab.
3. Go to your local repository an check the remote url is a ssh url. Run command `git config --list` to see the url is correct. To change the url run the next command: `git remote set-url origin <ssh_url>`.
4. Check ssh connection for both users running `ssh -T git@gitlab.com` and `sudo ssh -T git@gitlab.com` for the case you are using GitLab.

After these steps you are all set. Now you can push/pull to/from the repository the backups and is not necessary to set the username and password every time you run those commands.

Now in order to do automatic backups, you must set cron jobs for each backup (tasks and database).

First check the [documentation](https://github.com/JuezUN/Deployment/tree/master/uncode_scripts) of uncode scripts to make the backups.

### Cron for tasks backup

We consider that tasks are not changing very often, therefore a constant backup is not necessary. We consider a weekly backup is fair enough (every Sunday at 00:00:00). However, you are free to create your own backup policy.

1. `sudo crontab -e` to edit or add a cron.

2. As it was described before, this example creates an automatic backup every Sunday at 00:00:00. Add the next cron.

   ```bash
   0 0 * * 0 /usr/bin/uncode_tasks_backup create && /usr/bin/uncode_tasks_backup push
   ```

3. Save the file and the cron will be installed.

### Cron for database backup

As backing up the database is crucial we consider having a backup 2 days, 7 days and every month. This works for us, but you can create your own backup policy for the database.

1.  Check [documentation about uncode_database_backups](https://github.com/JuezUN/Deployment/tree/master/uncode_scripts) to see how to use the script. Check the origin url is configured with the ssh one. If it is not the case, update that information.

2. Add the next crons:

   ```
   0 2 */2 * * cd /your/backup/local/repo/ && /usr/bin/uncode_database_backup create && /usr/bin/uncode_database_backup push
   ```

   ```
   0 2 * * 0 cd /your/backup/local/repo/ && /usr/bin/uncode_database_backup create && /usr/bin/uncode_database_backup push
   ```

   ```
   0 2 1 * * cd /your/backup/local/repo/ && /usr/bin/uncode_database_backup create && /usr/bin/uncode_database_backup push
   ```

   For this case, you should edit them with the location of your local repository in order to create the backup and push it to the remote repository.

   The first cron, runs every 2 days at 2 am.

   Second crons, runs every Sunday at 2 am.

   Third one, runs the day 1 of every month at 2 am.

   ​