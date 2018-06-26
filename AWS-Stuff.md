# Web Server Stuff
### Add a Username/Password (for the temporary nginx http_basic auth)
- SSH to the webserver
- Run `sudo htpasswd -c /etc/apache2/.htpasswd user1` where user1 is the username you want to add
- Enter the password
- Run `sudo service nginx reload`

If adding new user do not include "-c"