# How to use?
1. Install node.js (For Linux user, apt, yum, etc. are best choice, unless the version is too low; For Windows user, please visit [Node.js](https://nodejs.org))
2. clone this repo, create a config file `~/.config/misakaNetInterface.conf`
3. `cd interface/`
4. run `node interface.js`
5. enjoy! :)

# How to configure?
Just edit your config file, which is in `~/.config/misakaNetInterface.conf`.

For example:
```
misaka20001position=https://example.com/misaka20001
misakaKey=example
```
The person who ask you to use this will give you these two things.
The misaka20001position is the URL of misakaNet server, and the misakaKey is your secret. **REMEMBER: DO NOT offer your misakaKey to others!**

*DO NOT forget `https://`*

# How to Enable Optional Features?
1. picture show
> This feature only works on Linux, and it depends on [FIM](https://www.nongnu.org/fbi-improved/), which you can install it by apt.
> To enable it, you should configure like this:
> ```
> misaka20001position=https://example.com/misaka20001
> misakaKey=example
> enablePicture=true
> ```
> *By the way, if you have ways to make it work on Windows or make it better, please mail to me!*
