Everytime there is a modification, this following line should be runned
`service apache2 restart`

If the IP address should be changed, type the following and change the ServerName
`sudo nano /etc/apache2/sites-available/FlaskApp.conf`

Finally, the script should run like so
`sudo python3 /var/www/FlaskApp/FlaskApp/__init__.py`