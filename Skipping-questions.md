# Simple skip
Sometimes based on the response of a question, you may want to skip several questions.

```
[Q1!] Do you like chocolate?
(1) yes
(0) no -> Q2

[Q1A] Which type of chocolate do you prefer?
(0) dark chocolate
(1) milk chocolate
(2) white chocolate

[Q2] Do you wear socks at work?
(1) yes
(0) no
```

In this set of questions, the user is first presented with the `Do you like chocolate` question.  If the user selects no, they are send to question Q2, `Do you wear socks at work?`.  Had the user selected yes, they would have gone on to question Q1A.  The exclamation point after the question id [Q1!] means the user must select an answer. But what if we want to allow the user not to respond.  The previous set of question would first display Q1, then display Q1A if no response is given.  If you want to skip to question Q2 with no response add the special #NR label to mark this.

```
[Q1!] Do you like chocolate?
(1) yes
(0) no -> Q2
< #NR -> Q2 >

[Q1A] Which type of chocolate do you prefer?
(0) dark chocolate
(1) milk chocolate
(2) white chocolate

[Q2] Do you wear socks at work?
(1) yes
(0) no
```
# Multiple choice skipping
Sometimes the you may have a multiple choice question where the user can choose multiple options, and each response has a set of follow-up questions.  If you tried you question like this,

```
[Q1] Select from the following list any activity you performed at work yesterday
[1] wrote -> Q1A
[2] read -> Q1B
[3] played a game (including sports) -> Q1C
[4] went to a meeting -> Q1D
< #NR -> Q2>

[Q1A] How many pages did you write? |__|__|

[Q1B] How many pages did you read? |__|__| 

[Q1C] What game did you play |__|

[Q1D] How did that work our for you? |__|

[Q2] Do you have any children
(1) yes
(0) no
```

you would notice what appears to be strange results.  Let's say you choose "wrote" and "played a game".  The order of the questions would be: [Q1] -> [Q1A] -> [Q1C] -> [Q1D] -> [Q2].  This might seem weird, but it makes sense when you think about how the questions should be ordered.  First, from [Q1] both [Q1A] and [Q1C] need to be asked.  So, in those are dropped in a queue. After answering [Q1A], [Q1C] is in the next question queue. So, it is displayed.  After [Q1C], the queue is empty.  The next question is Q1D, so you see that question next.  To handle this case we use the following syntax:

```
[Q1!] Do you like chocolate?
(1) yes
(0) no -> Q2
< -> Q2 >

[Q1A] Which type of chocolate do you prefer?
(0) dark chocolate
(1) milk chocolate
(2) white chocolate

[Q2] Do you wear socks at work?
(1) yes
(0) no
```
# Multiple choice skipping
Sometimes the you may have a multiple choice question where the user can choose multiple options, and each response has a set of follow-up questions.  If you tried you question like this,

```
[Q1] Select from the following list any activity you performed at work yesterday
[1] wrote -> Q1A
[2] read -> Q1B
[3] played a game (including sports) -> Q1C
[4] went to a meeting -> Q1D
< -> Q2>

[Q1A] How many pages did you write? |__|__|

[Q1B] How many pages did you read? |__|__| 

[Q1C] What game did you play |__|

[Q1D] How did that work our for you? |__|

[Q2] Do you have any children
(1) yes
(0) no
```
Now, when the user chooses "wrote" and "played a game" for [Q1], the queue is filled with [Q1A],[Q1C], and [Q2]. The order is [Q1] -> [Q1A] -> [Q1C] -> [Q2].  This does continue to become more complicated for cases where you have multiple follow up questions.  In this case, your question MUST contain skip logic to continue, as an example:

```
[Q1] Select from the following list any activity you performed at work yesterday
[1] wrote -> Q1A
[2] read -> Q1B
[3] played a game (including sports) -> Q1C
[4] went to a meeting -> Q1D
< -> Q2>

[Q1A] How many pages did you write? |__|__|
< -> Q1E >

[Q1E] What writing utensils did you use
[0] pencil
[1] pen
[2] typewriter (whatever that is)
[3] computer

[Q1B] How many pages did you read? |__|__| 

[Q1C] What game did you play |__|

[Q1D] How did that work our for you? |__|

[Q2] Do you have any children
(1) yes
(0) no
```

This more complicated case is easily viewed as a tree.  Starting with [Q1] as the parent node, all the selected responses are add as children to [Q1].  The < -> > (always add) element adds a child to parent node as well.  In this case, a no response (#NR) is not needed because it is handled by the always add element.  The tree for the case when "wrote" and "played can be viewed as

![](https://github.com/episphere/docs/blob/master/QuestScreenshots/tree.svg)