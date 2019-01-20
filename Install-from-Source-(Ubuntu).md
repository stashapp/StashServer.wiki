# Ubuntu (18.04)

1. Open your favorite terminal app
1. Run the `cd` command to where you want to install stash.
1. Update your system by running `sudo apt-get update && apt-get dist-upgrade`
1. Install an LTS release of Nodejs using the install instructions at https://nodejs.org/en/
1. Install yarn (a node package manager) by using Yarn's install instructions at https://yarnpkg.com/lang/en/docs/install/#debian-stable
1. Install stash's required dependencies by running `sudo apt-get install -y ffmpeg imagemagick libmagic-dev aria2 ruby ruby-dev ruby-bundler sqlite3 libsqlite3-dev nginx git dialog zlib1g-dev patch liblzma-dev`
1. Install optional dependencies if you want to enable the metadata scraper: `sudo apt-get install -y chromium-chromedriver aria2 curl`
1. Make a folder for the stash app and change to that folder by running `mkdir -p /home/app/stash && cd /home/app/stash` (or whatever you want to call it).
1. Run the following command to download the server `git clone https://github.com/stashapp/stashserver.git`
1. Run the following command to download the frontend `git clone https://github.com/stashapp/stashfrontend.git`
1. Stop nginx by running `systemctl stop nginx`
1. Remove the default nginx site by running `sudo rm /etc/nginx/sites-enabled/default`
1. Copy the server nginx config by running `sudo cp stashserver/docker/nginx_proxy.conf /etc/nginx/sites-available/stash.conf`
1. Enable the stashserver site in nginx `sudo ln -s /etc/nginx/sites-available/stash.conf /etc/nginx/sites-enabled/stash.conf`
1. Modify the server nginx config by running `sudo sed -i 's#/home/app/stash/public#'`pwd`'/stashserver/public#' /etc/nginx/sites-enabled/stash.conf`
1. Copy the frontend nginx config by running `sudo cp stashserver/docker/nginx_frontend.conf /etc/nginx/sites-enabled/stash_frontend.conf`
1. Enable the frontend site in nginx `sudo ln -s /etc/nginx/sites-available/stash_frontend.conf /etc/nginx/sites-enabled/stash_frontend.conf`
1. Modify the frontend nginx config by running:`sudo sed -i 's#/home/app/frontend#'`pwd`'/stashfrontend/dist#' /etc/nginx/sites-enabled/stash_frontend.conf`
1. Change to the server directory: `cd stashserver`
1. Make sure your gem installer works ok `gem install bundler`
1. Install the gems with: `bundle install`
1. Make a file called `application.yml` located in the `stashserver/config` folder and edit the paths as necessary.  Here is an example (change the paths where it makes sense for you)
```
# The location of your videos and zipped pics (galleries).
stash_directory: '/path/to/your/videos/and/pics'

# The location metadata should be exported to, previews, etc.
stash_metadata_directory: '/home/app/stash/metadata'

# The location to store cache files
stash_cache_directory: '/home/app/stash/cache'

# The location to store scraped downloads
stash_downloads_directory: '/home/app/stash/downloads'
```
20. Set up the database with `rails db:migrate`.  Test that the server runs correctly by typing `rails s`.  If there are no errors then you have set it up correctly.  Push `Ctrl+C` to quit the server.
1. Run this command to change over to the frontend folder: `cd ../stashfrontend`
1. Install Gulp CLI globally: `sudo yarn global add gulp`
1. Install Angular CLI globally: `sudo yarn global add @angular/cli`
1. Build the frontend with `ng build --prod`
1. Start nginx again with: `systemctl restart nginx`
1. Change back to the stashserver directory: `cd ../stashserver`
1. Run the back end stashserver with `rails s`
1. Open a new terminal, Change back to the stashfront end directory: `cd /home/app/stash/stashfrontend` and run the `update_schema.sh` in the stashfrontend directory. You might have to run this periodically after updating your git repos.

You should now be able to access the app from http://your_ip_here:8008 as long as the server is running in the terminal.

