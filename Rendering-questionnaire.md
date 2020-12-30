Quest can be rendered on your web application by calling the transform.render method from replace2.js file.
The render function takes 3 parameters **obj, divId** and **previousResults**

**obj** is a Javascript object that has the fields of <br>
**url**:  URL of questionnaire markup <br>
**activate**: boolean value of questionnaire markup logic and styles <br>
**store**: method that stores the data after each question <br>
**retrieve**: method that retrieves the data to fill the form again <br>

**divId** is the html element Id where the questionnaire will be mouunted <br>

**data** is the input data seen here https://github.com/episphere/quest/wiki/Input-data <br>

Sample render statement:
```
       data = {"firstName":"Alaina","age":"55","SEX":["3"],"SEX2":["6"]};
       transform.render({
            url: url,
            activate: true,
            store: storeResponse,
            retrieve: getMyData
        }, 'root', data);
```