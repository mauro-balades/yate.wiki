Welcome to the yate wiki!

## Initialization

To create a new template instance, import YateTemplate and fill it out with the template as the first argument. The source code can be both a file object or a string.

```py
from yate import YateTemplate

YateTemplate("<h1>hello</h1>")
# or...
YateTemplate(open("path/to/template.html"))
```

## Render a template

Once you have the new instance of a template, you get access to the render function. Just call it. Arguments to the `render` function will be added to the context map.

```py
template = YateTemplate("<h1>hello</h1>")
tmp = template.render() # returns rendered template (str)
```

## Variables

Variables are defined in the context provided as arguments to the `render` function. To access the value of these variables, you will need to surrender the variable's name with `{{` and `}}`.

```py
template = YateTemplate("<h1>hello, {{name}}</h1>")
tmp = template.render(name="yate")

print(tmp) # <h1>hello, yate</h1>
```

## Blocks

There are 3 types of blocks `if`, `each`, and `call`. These blocks can contain other blocks inside them.

### Loops

A for loop is a control flow statement for specifying iteration, which allows code to be executed repeatedly. You can assign a variable wich is updated for every iteration. By default, that variable is called `it`.

loop a variable and a list.

```html
{% each items %}
    <div>{{it}}</div>
{% end %}

{% each [1,2,3] %}
    <div>{{it}}</div>
{% end %}
```

to declare a different name for the variable, you need to introduce the `as` keyword and the name following the keyword.
```html
{% each [1,2,3] as x %}
    <div>{{x}}</div>
{% end %}
```

### If and else statements

The IF statement is a decision-making statement that guides the template to make decisions based on specified criteria. You can also use the `else` statement which means that if the condition is not true, run the `else` statement block.

```html
{% if num > 5 %}
    <div>more</div>
{% else %}
    <div>less or equal</div>
{% end %}

{% if items %}
    <div>we have items</div>
{% end %}
```

Supported operators are: `>`, `>=`, `<`, `<=`, `==`, `!=`. You can also use conditionals with things that evaluate the truth.

### Callables

This keyword is used to call a function and display its return content. You can pass arguments and argument assignments.

```html
{% call my_func       %}
{% call my_func 2 3 4 %}
{% call my_func arg1=2 arg2=3 arg3=4 %}
{% call my_func arg1=2 4 arg2=3 %}
```

main.py

```py
def my_func(arg1=0, arg2=0, arg3=0):
    return arg1 + arg2 + arg3

template = YateTemplate(open("main.html"))
tmp = template.render(my_func=my_func)

print(tmp) # <h1>hello, yate</h1>
```

