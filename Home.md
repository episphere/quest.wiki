Welcome to the quest wiki!
<br>
QUEST – Questionnaire App – Documentation
v0.1
12-13-19

```javascript
var s = "JavaScript syntax highlighting";
alert(s);
```

Inline `code` has `back-ticks around` it.

#### Default Settings
1.	Categorical response options are numbered beginning at 0 unless otherwise specified.
2.	The following response codes correspond with the following options:
<br>a.	77 = Don’t Know
<br>b.	88 = NA
<br>c.	99 = Prefer not to answer
<br>      The length of these response codes is increased as needed to avoid confusion with codes for other
possible responses or the limits for integer responses. For example, if there are 10 other 
response categories, 777 = Don’t know.  If age is requested as an integer and the maximum age
allowed is 150, then 7777 = Don’t know. 

3.	#YN following a question indicates binary, 0 = No, 1 = Yes, response options.
4.	#YNP following a question indicates 0 = No, 1 = Yes, 99 = Prefer not to answer, response options.
5.	#Clear following a response indicates that if selected all other previously selected responses will be cleared.
Syntax
Text or question
[TEXT] – Brackets enclosing all upper-case text indicates the beginning of a text section (e.g. background information, directions) or a question.  Numbers and underscores may be included, but there can be no spaces and the string must be started with a capitalized character (e.g. A1, BQBCK_AGE_V1R0, INTRO).  Text sections that are followed by response options will be read by the QUEST app as questions.  Text included in the brackets will be used as the name for that question should it be referred to in other questions (i.e. for applying skip logic or piping an answer given for one question into the text of another question) and for the variable name for that question in the output.

#### Skip logic
-> TEXT – Skip logic is indicated with an arrow after the response variable to which the skip logic is applied.  The text following the arrow is the name of the question displayed if the indicated response variable is selected. 

Piped response
(QUESTION_NAME) – To pipe a response from one question (e.g. A1) into the text of another question (e.g. A2) insert the name of the first question in prentices (e.g. (A1)) into the text of the other question (e.g. A2) where the response should appear.


#### Categorical responses

**Select One**
(#) - Parenthesis preceding response options indicate that only one option may be selected.  In the absence of information between the brackets, default numbering will be applied.

**Select Many**
[#], [Text], [Text#] – Brackets preceding response options indicate multiple options may be selected (i.e. Select All That Apply questions).  Numbers, text, and underscores may be used in between the brackets in any combination as long as it’s a single string.  Strings included between brackets will be used as the variable name for the output indicating selection of individual response options.  Selection of an option will be recorded as a binary (1 = Selected, 0 = Not Selected) in the output for that question. In the absence of information between the brackets, default numbering will be applied.

**Categorical Free text responses**
[textbox: VARIABLE_NAME] – Added at the end of a response option will display a follow-up text box if that response option is selected (e.g. Other: Specify, None of these fully describe me: Please describe).  The text box will only be displayed to the participant if that response option is selected.  The variable name indicated will be the text response variable name in the output. Note, length of response is indeterminate unless otherwise specified.

#### Numeric and free text responses:

**Numeric**
|\_\_|\_\_| - Pipe, underscore, underscore, pipe, underscore, underscore, pipe indicates a numeric response.  Repeat combination to indicate the number of digits required for response (e.g. |\_\_|\_\_| = Age with maximum of 99, Date of a month; |\_\_|\_\_|\_\_|\_\_| = year) 

**Free text**
|\_\_| - Pipe, underscore, underscore, pipe, indicates a free text response that is limited to a single line.  **Note**, length of line is indeterminate unless otherwise specified.
|\_\_\_| - Pipe, underscore, underscore, underscore, pipe, indicates a free text response that may wrap around to multiple lines.  Note, length of response is indeterminate unless otherwise specified.
For all numeric and free text responses that are not part of a categorical response, the variable name for the response in the output is the same as the question name.

## Example
<pre>
[NAME] What is your name?
[FST_NAME] First name |__|
[LST_NAME] Last name |__|
[AGE] ${FST_NAME}, how old are you?
|__|__|
[OWNER] Do you own a pet?
#YN
[PETS] Select from below all the animals you think make good pets.  Select as many as apply.
[1] Dogs -> BREED
[2] Cats
[3] Fish
[4] Birds
[5] Other: Specify [textbox:otherpets]
[BREED] List your favorite breed of dog
|__|
[WALK] How many times per day should a dog be walked?
() Once per day
() Two times per day
() Three or more times per day
() Prefer not to answer

Output for Sam Smith, a 38-year-old pet owner who selected Dogs, Fish, and Other, whose favorite breed of dog is a lab, and would prefer not to answer how many times per day a dog should be walked.
NAME	FST_NAME	LST_NAME	AGE	OWNER	PETS	1	2	3	4	5	otherpets	BREED	WALK
1	Sam	Smith	38	1	1	1	0	1	0	1	rabbits	lab	99
<pre>