# How to use?
1. Install [Node.js](https://nodejs.org) (For Linux user, package manager are best choice, unless the Node.js version is too low; For Windows user, please visit [Node.js](https://nodejs.org))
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

If you want be a sisters without a guide, please mail [@Misaka19465](https://github.com/misaka19465), and you will get a misakaKey of our public server.

**REMEMBER: DO NOT offer your misakaKey to others!**

*DO NOT forget `https://`*

# How to Enable Optional Features?
1. Picture Show
> This feature only works on Linux, and it depends on [FIM](https://www.nongnu.org/fbi-improved/), which you can install it by apt.  
> To enable it, you should add a config `enablePicture=true`.  
> *By the way, if you have ways to make it work on Windows or make it better, please mail to me!*

2. Message Log
> This feature will log every message you received.  
> To enable it, you should add a config `enableLog=true`.

3. Multi-language
> If you want to change the language which the misakaNet interface is displaying, please add a config`language=(one of supported language)`.
> 
> Supported language:  
> en    (English)  
> zh-CN (Simplified Chinese)
> 
> If you want to translate, please copy the `en.js` at `interface/res/strings/` and rename to `language code + .js`
> then translate sentences in the file. Finally, create a pull request.