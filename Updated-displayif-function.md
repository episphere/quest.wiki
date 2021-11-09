In order to simplify using the displayif logic, we have started using [math.js](https://mathjs.org/) the evaluate the display if logic.  In order to use the new functionality, you must start your displayif with one of the new functions.  Here is a list of the new functions:

<dl>
<dt>exists("elementid")</dt>
<dd>the exist function looks for a response with id=elementid and returns true if the user selected the response or the response is longer than 0 characters (javascript "truthy"). If the element does not exist, the function return false.  Expert note: false/0 responses are strings so they are not falsy in this case</dd>

<dt>doesNotExist("elementid")</dt>
<dd>The doesNotExist function looks for a response with id=elementid and returns true if the element does not exist or if the element is not selected or has the response has a length of 0 characters</dd>

<dt>noneExist("elementid1","elementid2",...)</dt>
<dd>The noneExist function returns true if all of the provided ids exists (see doesNotExist("elementid"))</dd>

<dt>someExist("elementid1","elementid2",...)</dt>
<dd>The someExist function returns true if at least one of the elements exist (see exists("elementid"))</dd>


<dt>allExist("elementid1","elementid2",...)</dt>
<dd>The allExist function returns true if every of the elements exist (see exists("elementid"))</dd>

<dt>valueEquals("elementid","value")</dt>
<dd>Returns true if the value of the element with id=elementid equals value.  If no value is provided, the function returns false</dd>

<dt>valueIsOneOf("elementid","value1","value2",... )</dt>
<dd>Returns true if the value of the element with id=elementid is one of the values provided.  See valueEquals</dd>



</dl>

