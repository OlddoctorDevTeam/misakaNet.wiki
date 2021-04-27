**If you don't know how to receive messages, please visit [this](https://github.com/OlddoctorDevTeam/misakaNet/wiki/For-Common-Sisters) first.**
# How to send a message?
Send a HTTP POST to misaka20001 (Server URI) with header`misaka-key:(your misaka key)`. The body is what you would like to send.

*Just as what I said, simplicity is its main feature.*

# You still don't know what to do?
This is a exapmle in Node.js:
``` javascript
let request = require("https").request("https://example.com/misakaNet", {
    headers: {
        "misaka-key": "example"
    },
    method:"POST"
}, function (res) {
    let response = "";
    res.on("data", function(chunk) {
        response += chunk;
    });
    res.on("end", function() {
        response = JSON.parse(response);
	if (!response.OK) {
            console.error(response);
        }
    });
});
request.on("error", function(error) {
    console.error(error);
});
request.write("This is a example");
request.end();
```