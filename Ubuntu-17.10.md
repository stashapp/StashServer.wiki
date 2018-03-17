# Ubuntu 17.10

1. Open the `Terminal` app
2. Change to your home folder by running `cd ~`
3. Update packages by running `sudo apt-get update`
4. Install required dependencies by running `sudo apt-get install -y ffmpeg imagemagick libmagic-dev aria2 nodejs npm ruby ruby-dev ruby-bundler sqlite3 libsqlite3-dev nginx git`
5. Make a folder for the stash app and change to that folder by running `mkdir Stash && cd Stash`
6. Run the following command to download the server `git clone https://github.com/stashapp/stashserver.git`
7. Run the following command to download the frontend `git clone https://github.com/stashapp/stashfrontend.git`
8. Stop nginx by running `systemctl stop nginx`
9. Remove the default nginx site by running `sudo rm /etc/nginx/sites-enabled/default`
10. Copy the server nginx config by running `sudo cp stashserver/docker/nginx_proxy.conf /etc/nginx/sites-enabled/stash.conf`
11. Modify the server nginx config by running the following command:
```
sudo sed -i 's#/home/app/stash/public#'`pwd`'/stashserver/public#' /etc/nginx/sites-enabled/stash.conf
```
12. Copy the frontend nginx config by running `sudo cp stashserver/docker/nginx_frontend.conf /etc/nginx/sites-enabled/stash_frontend.conf`
13. Modify the frontend nginx config by running:
```
sudo sed -i 's#/home/app/frontend#'`pwd`'/stashfrontend/dist#' /etc/nginx/sites-enabled/stash_frontend.conf
```
14. Change to the server directory: `cd stashserver`
15. Install the gems with: `bundle install`
16. Make a file called `application.yml` located in the `stashserver/config` folder and edit the paths as necessary.  Here is an example (change the paths where it makes sense for you)
```
# The location of the stash
stash_directory: '/home/stash/Stash/content'

# The location metadata should be exported to
stash_metadata_directory: '/home/stash/Stash/metadata'

# The location to store cache files
stash_cache_directory: '/home/stash/Stash/cache'

# The location to store scraped downloads
stash_downloads_directory: '/home/stash/Stash/downloads'
```
17. Set up the database with `rails db:migrate`.  Test that the server runs correctly by typing `rails s`.  If there are no errors then you have set it up correctly.  Push `Ctrl+C` to quit the server.
18. Run this command to change over to the frontend folder: `cd ../stashfrontend`
19. Install Gulp CLI globally: `sudo npm install gulp-cli -g`
20. Install Angular CLI globally: `sudo npm install @angular/cli -g`
21. Install the frontend dependencies: `npm install`
22. Change into the CSS directory and install gulp: `cd semantic && npm install gulp`
23. Build the CSS: `gulp build`
24. Change back to the frontend folder: `cd ..`
25. Build the frontend with `ng build --prod`
26. Start nginx again with: `systemctl start nginx`
27. Change back to the server directory: `cd ../stashserver`
28. Run the server with `puma -t 8:32`

You should now be able to access the app from http://your_ip_here:8008 as long as the server is running in the terminal.