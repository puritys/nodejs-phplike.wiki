If you have a file, it's name is "test.xml" and content is like the following,

<pre>
 &lt;root>
   &lt;user>
    &lt;age>13&lt;/age>
   &lt/user>
 &lt;/root>
</pre>

<pre>
var php = require('phplike/module');
var dom = new php.DOMDocument();
var json = dom.load('test.xml');
// or you could use:  json = dom.json;
</pre>

json will be:

<pre>
/*
{
  "name": "root",
  "value": "",
  "childNodes": [
    {
       "name": "user",
       "value": "",
       "childNodes": [
         {
           "name": "age",
           "value": 13
         }
       ]
    }
  ]
}
*/
</pre>
