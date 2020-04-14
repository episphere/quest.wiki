The quest tool allows the questionnaire provider to ask fairly complicated questions with follow-up question based on the responses.  First let's discuss simple question.

The simplest question type asks the participant for some information.  

## For a simple numeric response
```
   [Q1] How old are you? |__|__|participantAge|
```
would by default rendered as

![](https://github.com/episphere/docs/blob/master/QuestScreenshots/howOldAreYou.png)

## For a simple text response
```
[Q2] What your father's first name?  |__|dadFirstName|
```
![](https://github.com/episphere/docs/blob/master/QuestScreenshots/dadsname.png)


## For a simple multiple choice question
```
[Q3] Do you own a cell phone?
(0) no
(1) yes
```
![](https://github.com/episphere/docs/blob/master/QuestScreenshots/cellphone.png)

## For a question where you want to allow multiple simple responses (a set of checkbox)
```   [Q4] Which pets do you have?   
    [1] cats
    [2] dogs
    [3] fish 
```

![](https://github.com/episphere/docs/blob/master/QuestScreenshots/pets.png)


In this case, the first question, Q1, appears followed by the second question, Q2.

## Simple skips

Some times you may want to skip a question depending on the response you have.

    [Q1] Do you like chocolate?
    (1) Yes -> Q3
    (0) No

    [Q2] You said you don't like chocolate.  Do you a medical condition that 
    prevents you from enjoying chocolate to the fullest?
    (1) Yes
    (0) No

    [Q3] Do you like pets
    (1) Yes
    (0) No

In this set of questions if the participant select "yes" to question Q1, they skip directly to question Q3.  This allows the questionnaire to ask a follow up question for participants who answer no to Question Q2.

## More complicated skips
The simple skip question may not handle more complicated skip patterns that you may need in your questionnaire. Here is an example where one question may have multiple sets of follow up questions based on the responses.  In this example, the first question, Q1, asks a multiple choice question that sets up different follow-up question based on the responses.   If nothing is selected in question Q1, Q9 is the next question.  If the participant selects one or more responses, questions are queued up for follow up.  For example, if Red and Blue are selected, the questions Q2, Q7, and Q9 are queued as follow up questions.  Note that Q9 is still added to the queue.  Q2 is the next question.  No matter what the user response to Q2, Q3 will be asked next because none of the responses have -> and there is a < -> > following the question.   If the user response "yes" to question Q3,  the next question would be Q4.  If the user selects "no" to Q3, No addition question is added to the queue, and the next question in the queue is presented to the participant.  Going back to the responses from Q1, Q7 is the next question in the queue. No matter the response to Q7, Q8 is added to the queue as the next question.  No matter the response to Q8, nothing is added to the queue, so Q9 is the next question, and we have finished this complicated skip pattern.

![complexQuestion](https://github.com/episphere/docs/blob/master/ComplexQuestion.svg) 

    [Q1] I like the following colors.
    [1] Red -> Q2
    [2] Yellow -> Q5
    [3] Blue -> Q7
    < -> Q9 >

    [Q2] Do you prefer
    (1) Dark Red
    (0) Light Red
    < -> Q3 >

    [Q3] In addition to Red, do you like pinks?
    (1) Yes -> Q4
    (0) No

    [Q4] Do you prefer 
    (1) Hot Pink
    (0) Dark Pink

    [Q5] Do you prefer
    (1) Bright Yellows
    (0) Pale Yellows
    < -> Q6 >

    [Q6] In addition to Yellow, do you like orange?
    (1) Yes
    (0) No

    [Q7] Do you prefer
    (1) Bright Blue
    (0) Dark Blue
    < -> Q8 >

    [Q8] In addition to blue, do you like purple?
    (1) Yes
    (0) No

    [Q9] Do you eat fruit?
    (1) Yes
    (0) No

