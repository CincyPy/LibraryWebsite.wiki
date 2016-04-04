1. Add the LibrarianWebsite.pem file to your `~/.ssh directory`
2. Change the permissions on the LibraryWebsite.pem file to read-only, by your account only using the command `chmod 400 ~/.ssh/LibrarianWebsite.pem`
3. SSH into the server with the command `ssh -i ~/.ssh/LibrarianWebsite.pem ubuntu@52.200.82.110`
4. Check for updates by running `sudo apt-get update` Sudo stands for "Switch User Do" by default, it will switch your user to root so that you can run commands with full system access. Apt-get is a package manager for Ubuntu and Debian, we are telling it to update to make sure all the packages are up to date.
5. Install updates by running `sudo apt-get upgrade`