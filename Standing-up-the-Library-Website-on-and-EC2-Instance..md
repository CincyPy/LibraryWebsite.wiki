0. Add the LibrarianWebsite.pem file to your `~/.ssh directory`
1. Change the permissions on the LibraryWebsite.pem file to read-only, by your account only using the command `chmod 400 ~/.ssh/LibrarianWebsite.pem`
2. SSH into the server with the command `ssh -i ~/.ssh/LibrarianWebsite.pem ubuntu@52.200.82.110`
3. Check for updates by running `sudo apt-get update` Sudo stands for "Switch User Do" by default, it will switch your user to root so that you can run commands with full system access. Apt-get is a package manager for Ubuntu and Debian, we are telling it to update to make sure all the packages are up to date.
4. Install updates by running `sudo apt-get upgrade`
5. Install the software needed for the app to run with the command `sudo apt-get install python-dev python-pip supervisor git nginx`
6. Now we'll create a directory for our application to live in. Run `sudo mkdir /var/www/` then `sudo mkdir /var/www/html`
7. Now navigate to the directory you just made `cd /var/www/html`
8. Pull down the code `git clone git@github.com:CincyPy/LibraryWebsite.git`
9. Go into the directory that git so kindly created for us `cd LibraryWebsite`
10. Since this server is basically just a container for our application only, we're not going to bother with a virtual environment. So go ahead and run `sudo pip install -r requirements.txt` That will pull down and install our python requirements.
11. Now it's time to stop being nice and start getting real. Let's set up supervisor. What supervisor does is control a running application. So, we're going to have supervisor start our flask app. Using supervisor is better than just running it because supervisor will restart the application if it crashes, and also restart the application when the server boots up in case of catastrophic failure. We'll run `sudo apt-get install supervisor` to install supervisor.
12. Now we'll configure supervisor. Supervisor knows what programs it manages by configuration files located in `/etc/supervisor/conf.d/`. So we'll create a file `/etc/supervisor/conf.d/gunicorn.conf`. We'll put in the following code:
```
[program:gunicorn]
command=gunicorn -w 2 -b 127.0.0.1:5000 library:app
autostart=true
autorestart=true
stderr_logfile=/var/www/LibraryWebsite/gunicorn.err.log
stdout_logfile=/var/www/LibraryWebsite/gunicorn.out.log
directory=/var/www/LibraryWebsite
user=www-data
```