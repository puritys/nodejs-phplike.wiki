Curl in Node.js
===============

Phplike support the curl function of PHP, you can easily use curl to make a GET,POST request, also get the header and cookie in response.

The following is a example to show how to use curl in Node.js .
<pre>
var php = require("phplike/module.js");
var url = "http://localhost:8080/";
var param = {"type": "xxxx"}; // Send parameter
var header = {"Cookie": "xxx"}; // Send cookie
var c = php.curl_init();
php.curl_setopt(c, 'CURLOPT_URL', url);
php.curl_setopt(c, 'CURLOPT_POST', 1);
php.curl_setopt(c, 'CURLOPT_POSTFIELDS', "a=bbb&c=eee");
php.curl_setopt(c, 'CURLOPT_HTTPHEADER', header);
var res = php.curl_exec(c);
var responseHeader = php.getResponseHeader(); // Get header
</pre>

Be more easy to use curl. 
-------------------------

The name "request" is a more easier method to make a request. 

<pre>
var phplikeMod = require('phplike/module.js');

var url = "http://localhost:8080/";
var param = {"q": "x"};
var header = {"Cookie": "xxx"};
var res = phplikeMod.request("GET", url, param, header);
</pre>


