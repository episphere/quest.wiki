# Known Functions
This displayif has many known functions. They include:

* and(x,y)
* or(x,y)
* equals(x,y)
* lessThan(x,y)
* lessThanOrEqual(x,y)
* greaterThan(x,y)
* greaterThanOrEqual(x,y)
* difference(x,y)
* percentDiff(x,y)
* isDefined(x,y)
* isNotDefined(x,y)
* numberOfChoicesSelected(x)

The methods in displayif only accept 2 input values, however they can be nested.
So while you **cannot** do
<pre><code>
and(a,b,c)
</code></pre>
where a b c are predicates, you can do:
<pre><code>
and(and(a,b),c)
</code></pre>


# Example 1:
Given requirement:
<pre><code>
> DISPLAY IF:
> 1) SEX=02 OR
> 2) SEX=03 AND SEX = 06 OR 07
</code></pre>
displayif implementation
<pre><code>
displayif=or(equals(SEX,2),and(equals(SEX,3),or(equals(SEX2,6),equals(SEX2,7)))
</code></pre>
