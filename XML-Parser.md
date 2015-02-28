If you have a XML file, it's name is the "test.xml" and the content is like the following,

<pre>
 &lt;root>
   &lt;user>
    &lt;age>13&lt;/age>
   &lt;/user>
 &lt;/root>
</pre>


How to parse a XML Content.
--------------------------
<pre>
var php = require('phplike/module');
var dom = new php.DOMDocument();
var json = dom.load('test.xml');
// or you could use:  json = dom.json;
</pre>

After parse the XML content, phplike will convert the xml to be a json format. This format will be the following,
<pre>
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
</pre>


Phplike also support method getElementsByTagName, you could find elements by tag name. The return value will be a array inlcude many DOMElement, it is like the php object http://php.net/manual/en/class.domelement.php.

For example:
<pre>
var php = require('phplike/module');
var dom = new php.DOMDocument();
dom.load('test.xml');
var userList = dom.getElementsByTagName("user");
var user = userList[0];
var value = user.nodeValue;
</pre>

