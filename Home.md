Deploying Makerspace@NYP project

Prerequisites:
- A server running Ubuntu 15.10
- A non-root user named vinova with sudo privileges
- Working Makerspace@NYP app hosted in a remote git repository

<> Step 1 - Installing Apache & Passenger
To install Apache, type this command:
$ sudo apt-get install apache2

## # Install Passenger
First, intstall the PGP key for the repository server
$ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 561F9B9CAC40B2F7

Create an APT source file:
$ sudo nano /etc/apt/sources.list.d/passenger.list

Insert the following line to add the Passenger repository to the file:
$ deb https://oss-binaries.phusionpassenger.com/apt/passenger trusty main

Change the permissions for this file to restrict access to root:
$ sudo chown root: /etc/apt/sources.list.d/passenger.list
$ sudo chmod 600 /etc/apt/sources.list.d/passenger.list

Finally, install Passenger:
$ sudo apt-get install libapache2-mod-passenger

<> Step 2 - Installing Databases
$ sudo apt-get update
$ sudo apt-get install postgresql postgresql-contrib

# Create the user
$ sudo -u postgres psql
$ create user nyp_user with password ‘nyp_2016';
$ create database makerspace_nyp_staging owner nyp_user;
$ ALTER ROLE vto_user SUPERUSER;

# Type '\q'+Enter to exit postgres

# Change PG login
$ vi /var/lib/pgsql/data/pg_hba.conf

/-------------------------------------------------------------/
# Change the bottom lines from Ident to md5
# TYPE  DATABASE    USER        CIDR-ADDRESS          METHOD

# "local" is for Unix domain socket connections only
local   all         all                               md5
# IPv4 local connections:
host    all         all         127.0.0.1/32          md5
# IPv6 local connections:
host    all         all         ::1/128               md5
/-------------------------------------------------------------/

# Restart the service
$ service postgresql restart

<> Step 3 - Installing RVM and Ruby
Before installing RVM, you need to import the RVM GPG Key:
$ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
$ curl -sSL https://get.rvm.io | bash -s stable

We need to load the RVM script so we can start using it.
$ source ~/.rvm/scripts/rvm

We'll be installing the Ruby 2.2.4
$ rvm install ruby-2.2.4

<> Step 4 - Installing Git & Setting up SSH keys
To install Git:
$ sudo apt-get install git

To Set up SSH keys
$ ssh-keygen -t rsa

Add the newly created public key (~/.ssh/id_rsa.pub) to your repository's deployment keys
If all the steps were completed correctly, you should now be able to clone your git repository without entering your password.
$ git clone git@vinova.unfuddle.com:vinova/nyp-backend.git

<> Step 5 - Deploying your Makerspace@NYP application
From your local machine, make your first deployment:
$ cap staging deploy:initial

This will push your app to the server, install all required gems for your app.
If everything goes smothly, we're now ready to connect your Passenger web server to the Apache reverse proxy.

Create a virtual host file for project:
$ sudo nano /etc/apache2/sites-available/nyp-makerspace.conf

Add the contents below to the file.

<VirtualHost *:80>
    ServerName makerspace.vinova.sg
    ServerAlias www.makerspace.vinova.sg
    ServerAdmin webmaster@localhost
    DocumentRoot /home/vinova/nyp-makerspace/current/public
    RailsEnv staging
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
    <Directory "/home/vinova/nyp-makerspace/current/public">
        Options FollowSymLinks
        Require all granted
    </Directory>
</VirtualHost>

Enable your new site, and restart Apache:
$ sudo a2ensite nyp-makerspace
$ sudo service apache2 restart

Now your app's website should be accessible. http://makerspace.vinova.sg

* Normal deployments
Whenever you make changes to your app and want to deploy a new release to the server, commit the changes, push to your git remote, run the deploy command:
$ cap staging deploy
