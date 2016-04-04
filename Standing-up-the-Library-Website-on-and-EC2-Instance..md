1. Add the LibrarianWebsite.pem file to your ~/.ssh directory
2. Change the permissions on the LibraryWebsite.pem file to read-only, by your account only using the command 'chmod 400 ~/.ssh/LibrarianWebsite.pem'
3. SSH into the server with the command     ssh -i ~/.ssh/LibrarianWebsite.pem ubuntu@52.200.82.110
4. Update your packages by running 'sudo