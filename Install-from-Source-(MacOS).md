# MacOS

1. Open your favorite terminal app
2. Change to your home folder by running `cd ~`
3. Install FFMPEG `brew install ffmpeg --with-libvpx --with-opus --with-x265 --with-webp`
4. Install libmagic `brew install libmagic`
5. Install optional dependencies if you want to enable the metadata scraper: `brew install chromedriver && brew install aria2`
6. Make a folder for the stash app and change to that folder by running `mkdir Stash && cd Stash`
7. Run the following command to download the server `git clone https://github.com/stashapp/stashserver.git`
8. Run the following command to download the frontend `git clone https://github.com/stashapp/stashfrontend.git`
9. `brew install nginx` and follow the instructions
10. Stop nginx by running `systemctl stop nginx`
11. Remove the default nginx site by running `sudo rm /etc/nginx/sites-enabled/default`
12. Copy the server nginx config by running `sudo cp stashserver/docker/nginx_proxy.conf /usr/local/etc/nginx/servers/stash.conf`
13. Modify the server nginx config by running the following command:
```
sudo sed -i 's#/home/app/stash/public#'`pwd`'/stashserver/public#' /etc/nginx/sites-enabled/stash.conf
```
14. Copy the frontend nginx config by running `sudo cp stashserver/docker/nginx_frontend.conf usr/local/etc/nginx/servers/stash_frontend.conf`
15. Modify the frontend nginx config by running:
```
sudo sed -i 's#/home/app/frontend#'`pwd`'/stashfrontend/dist#' /etc/nginx/sites-enabled/stash_frontend.conf
```
16. Change to the server directory: `cd stashserver`
17. Install the gems with: `bundle install`
18. Make a file called `application.yml` located in the `stashserver/config` folder and edit the paths as necessary.  Here is an example (change the paths where it makes sense for you)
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
19. Set up the database with `rails db:migrate`.  Test that the server runs correctly by typing `rails s`.  If there are no errors then you have set it up correctly.  Push `Ctrl+C` to quit the server.
20. Run this command to change over to the frontend folder: `cd ../stashfrontend`
21. Install Gulp CLI globally: `sudo npm install gulp-cli -g`
22. Install Angular CLI globally: `sudo npm install @angular/cli -g`
23. Install the frontend dependencies: `npm install`
24. Change into the CSS directory and install gulp: `cd semantic && npm install gulp`
25. Build the CSS: `gulp build`
26. Change back to the frontend folder: `cd ..`
27. Build the frontend with `ng build --prod`
28. Start nginx again with: `systemctl start nginx`
29. Change back to the server directory: `cd ../stashserver`
30. Run the back end stashserver with `puma -t 8:32`

You should now be able to access the app from http://your_ip_here:8008 as long as the server is running in the terminal.

