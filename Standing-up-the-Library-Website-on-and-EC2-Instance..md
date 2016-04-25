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
10. Now change the permission on the directory so that the www-data account can view and change all the things in the directory. `csudo chown -R www-data:www-data ./`
11. Now it's time to stop being nice and start getting real. Let's set up supervisor. What supervisor does is control a running application. So, we're going to have supervisor start our flask app. Using supervisor is better than just running it because supervisor will restart the application if it crashes, and also restart the application when the server boots up in case of catastrophic failure. We'll run `sudo apt-get install supervisor` to install supervisor.

17. Since Joe is dumb, gunicorn is not included in the requirements.txt. So run `sudo pip install gunicorn` to get it installed.

12. Now we'll configure supervisor. Supervisor knows what programs it manages by configuration files located in `/etc/supervisor/conf.d/`. So we'll create a file `/etc/supervisor/conf.d/gunicorn.conf`. We'll put in the following code:
    ```
    [program:gunicorn]
    command=gunicorn -w 2 -b 127.0.0.1:5000 library:app
    autostart=true
    autorestart=true
    stderr_logfile=/var/www/html/LibraryWebsite/gunicorn.err.log
    stdout_logfile=/var/www/html/LibraryWebsite/gunicorn.out.log
    directory=/var/www/html/LibraryWebsite
    user=www-data
    ```
Going through this line by we see that the first line names the program. The second is the command to run. In this case we're running `gunicorn` with 2 workers (-w 2) at location 127.0.0.01:5000, loading up the application "app" in the module "library". We're using 127.0.0.1 so that the server will only respond to requests from localhost. This will make all traffic to our app go through nginx, it won't allow direct access to the application. We have set autostart to true, so that when the server boots, the app boots too. Autorestart is set so that if the app fails, it will restart. We set the error and standard log locations. The directory variable is set to the directory our apps code lives in. We're going to have gunicorn running as the same user that nginx runs as, which is www-data.

14. The we'll have supervisor read in the new config file. `sudo supervisorctl reload` then `sudo supervisorctl reread` Reload restarts supervisor, while reread tells it to look for configuration changes.

15. Next we'll have to configure nginx, since nginx doesn't do everything for you. It's not your butler. So we'll create a file in /etc/nginx/sites-available/ called library. In the library file we'll place the following configuration.
    ```
    server {
        client_body_buffer_size 128K;
        server_name library.cincypy.com; 
        root /var/www/LibraryWebsite;
        index index.html index.htm;

        access_log /var/log/nginx/LibraryWebsite.access.log;

        location /static/ {
                alias /var/www/LibraryWebsite/static/;
        }   

        location / { 
                proxy_pass http://127.0.0.1:5000;
                proxy_set_header X-Forwarded-Host $server_name;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header Host $http_host;
                add_header P3P 'CP="ALL DSP COR PSAa OUR NOR ONL UNI COM NAV"';
        }   
}
    ```
Let's take a moment, and look at what this file is telling us. The "server_name" variable tells us what domain names to listen to for this site. So, if you hit this server with "library.cincypy.com" it will respond with our app. If you get here with any other name, such as the ip address, it will serve something else (probably the default website.) The root variable tell nginx where the website code lives. The first location section (/static) tells nginx to server any url that starts with /static/ to be served directly by nginx. This speeds up the serving of the apps static assets quite a bit. The next location tag (/) tells nginx to pass everything else on to our app, which is listening at 127.0.0.1:5000. The rest of the block is telling nginx to pass those headers when communicating with our application, so our application doesn't know it's behind a proxy, it will work just like it did in your development environment.

16. Now, to enable the website we'll link the file in the available directory to the enabled directory. So run the following command `sudo ln /etc/nginx/sites-available/library /etc/nginx/sites-enabled/` This shows nginx that the site is enabled, and any changes you make to the available file, will also be in the enabled file.

17. To get nginx to see the new changes run `sudo service nginx restart`

18. Then to get he database set up, go to the library webiste directory `cd /var/www/html/LibraryWebsite` then run `python models.py`

9001. Now our application is running on the server!

20. Next, we'll set up the deployment key for pulling changes from the repo.

21. I was going to write how to set up a deploy key, but Github already did. So follow the directions found [Here.](https://developer.github.com/guides/managing-deploy-keys/#deploy-keys)

22. Now the ubuntu account has the power to talk to the repo and update the app. So, here's how you do it if there are no database changes.
    ```
    cd /var/www/html/LibraryWebsite/
    sudo chown ubuntu:ubuntu -R .
    git pull origin master
    sudo supervisorctl restart gunicorn
    sudo chown www-data:www-data -R .
    ```
23. If there are database changes, we currently need to completely rebuild it until there is some sort of database migration strategy. So if you do this you will wipe out the database. So don't do this. You're better off running your own SQL scripts to modify the database.
   
    ```
    cd /var/www/html/LibraryWebsite/
    sudo chown ubuntu:ubuntu -R .
    git pull origin master
    python models.py
    sudo supervisorctl restart gunicorn
    sudo chown www-data:www-data -R .
    ```