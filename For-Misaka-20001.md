**If you don't know how to receive a meesage or send a meesage, please visit [this](https://github.com/OlddoctorDevTeam/misakaNet/wiki/For-Common-Sisters) and [this](https://github.com/OlddoctorDevTeam/misakaNet/wiki/For-Advanced-Sisters)**

# What do you need?
You need a server. Both the personal computer with public IP and the VPS are good choice. 

# What to do then?
1. Install [node.js](https://nodejs.org) on your server.
2. Clone this repo
3. `cd` into server/
4. Run `npm install` and wait
5. Run `node misaka20001.js`
6. If you need, you can create a file misaka20001.service in /etc/systemd/system/ to create a service:
```
[Unit]
Description=Misaka 20001
After=network.target

[Service]
Type=simple
ExecStart=node misaka20001.js
WorkingDirectory=***(Write down where your misaka20001.js is)***

[Install]
WantedBy=multi-user.target
```
7. Create a reverse proxy to http://127.0.0.1:20001 in nginx or apache. **You should enable HTTPS with a SSL trusted by clients**
8. Enjoy!
