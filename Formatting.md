# Formatting

### 2 spaces for indentation

Use 2 spaces for indenting your code and swear an oath to never mix tabs and spaces

### Use semicolons

According to [scientific research](https://news.ycombinator.com/item?id=1547647), the usage of semicolons is a core value of our community. Consider the points of [the opposition](https://blog.izs.me/2010/12/an-open-letter-to-javascript-leaders-regarding/), but be a traditionalist when it comes to abusing error correction mechanisms for cheap syntactic pleasures.

### 80 characters per line

Limit your lines to 80 characters. Yes, screens have gotten much bigger over the last few years, but your brain has not. Use the additional room for split screen, your editor supports that, right?

### Use single quotes

Use single quotes, unless you are writing JSON. This helps you separate your objects’ strings from normal strings.

Right:
<pre>
<code>
var foo = ‘bar’;
</code>
</pre>

Wrong:
<pre>
<code>
var foo = “bar”;
</pre>
</code>

### Opening braces go on the same line

Your opening braces go on the same line as the statement.

Right:
<pre>
<code>
if (true) {
  console.log(‘winning’);
}
</code>
</pre>

Wrong:
<pre>
<code>
if (true)
{
  console.log(‘losing’);
}
</code>
</pre>

Also, notice the use of white space before and after the condition statement. What if you want to write ‘else’ or ‘else if’ along with your ‘if’…

Right:
<pre>
<code>
if (true) {
  console.log(‘winning’);
} else if (false) {
  console.log(‘this is good’);
} else {
  console.log(‘finally’);
}
</code>
</pre>

Wrong:
<pre>
<code>
if (true)
{
  console.log(‘losing’);
}
else if (false)
{
  console.log(‘this is bad’);
}
else
{
  console.log(‘not good’);
}
</code>
</pre>

### Declare one variable per var statement

Declare one variable per var statement, it makes it easier to re-order the lines.

Right:
<pre>
<code>
var keys = [‘foo’, ‘bar’];
var values = [23, 42];
var object = {};
</code>
</pre>

Wrong:
<pre>
<code>
var keys = [‘foo’, ‘bar’],
values = [23, 42],
object = {},
key;
</code>
</pre>
