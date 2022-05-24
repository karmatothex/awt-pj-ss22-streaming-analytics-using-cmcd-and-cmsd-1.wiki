## Install Requirements
- Node.js: 
	- `sudo apt install nodejs`
	- `node -v`
	- `sudo apt install npm`
	- `npm -v`
- Grunt:
	- `sudo npm install -g grunt`
	- `grunt --version`
- Google Chrome;
	- `wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb`
	- `sudo apt install ./google-chrome-table_current_amd64.deb`
- dash.js:
	- `git clone https://github.com/Dash-Industry-Forum/dash.js.git`
- NGINX:
	- https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-20-04-de
	- `sudo apt install nginx`
	- test: localhost
	- `sudo systemctl start/stop/restart nginx`
- tc-NetEm: https://wiki.linuxfoundation.org/networking/netem
	- already installed on ubuntu
- FFmpeg: https://www.ffmpeg.org/download.html
	- `sudo apt install ffmpeg`
- jq: https://stedolan.github.io/jq/
	- `sudo apt install jq`

***
## Fix nginx error
- if `sudo apt install nginx-module-njs` leads to "E: Unable to locate package nginx-module-njs"
- follow those steps to get the newer nginx version: https://nginx.org/en/linux_packages.html#Ubuntu
- try `sudo apt install nginx-module-njs` again
