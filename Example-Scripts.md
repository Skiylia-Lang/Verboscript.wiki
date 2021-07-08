The following is a collection of example scripts that showcase how Verboscript works:

Note: As verboscript is still a W.I.P, these are subject to change.

<table>
  <tr>
    <td>
      Explanation
    </td>
    <td>
      Python
    </td>
    <td>
      Verboscript
    </td>
  </tr>
  <tr>
    <td>
      The classic "hello world" to demonstrate how to write to the screen.
    </td>
    <td>
<pre lang=verboscript>
print("hello world")
</pre>
    </td>
    <td>
<pre lang=verboscript>
show hello world.
</pre>
    </td>
  </tr>
  <tr>
    <td>
      Fetch and display user input.
    </td>
    <td>
<pre lang=python>
x = input("What is your name?\n> ")
print("your name is", x)
</pre>
    </td>
    <td>
<pre lang=verboscript>
ask "What is your name?" and store the response in x.
show your name is x.
</pre>
    </td>
  </tr>
  <tr>
    <td>
      Compare two values using an if-elif-else block
    </td>
    <td>
<pre lang=python>
a = 30
b = 40
<br>
if a > b:
    print("a is larger than b")
elif a == b:
    print("a is equal to b")
else:
    print("a is smaller than b")
</pre>
    </td>
    <td>
<pre lang=verboscript>
set a to 30. set b to 40.
<br>
if a is greater than b, then:
    show "a" is larger than "b".
alternatively, if a is equal to b:
    show "a" is equal to "b".
otherwise, do the following:
    show "a" is smaller than "b".
</pre>
    </td>
  </tr>
</table>