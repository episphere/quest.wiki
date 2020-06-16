## creating a grid
The syntax for a grid consists of the 5 parts separated by the pipe character "|".  The first part specifies that we are working with a grid.  The second is general text that is over the grid. The third part is the id of the grid, just like a question id. The fourth part is an array of questions, and the fifth part is the set of responses.  The response can either be a radio button or a checkbox.

Here is an example of the grid markdown.

`
|grid|Directions for the page and a general introduction to the question|id=gridid|[ [ROW1QUESTIONID]  row one question text ;[ROW2QUESTIONID] row two question text; [ROW3QUESTIONID] row three question text;]|(1:response 1 text) (2:response 2 text) (3:repsonse 3 text)|
`

which on a large screen would look like

![](https://episphere.github.io/docs/QuestScreenshots/testgrid1_large_factor.png)

or on a small screen

![](https://episphere.github.io/docs/QuestScreenshots/testgrid1_small_factor.png)

for the responses, you could use square bracket to signify that multiple responses make be seletected.

|grid|Directions for the page and a general introduction to the question|id=gridid|[ [ROW1QUESTIONID]  row one question text ;[ROW2QUESTIONID] row two question text; [ROW3QUESTIONID] row three question text;]|[1:response 1 text] [2:response 2 text] [3:repsonse 3 text]|

![](https://episphere.github.io/docs/QuestScreenshots/testgrid2_large_factor.png)