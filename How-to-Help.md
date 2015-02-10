# How to Help

* Fork the project and add some words editing the file `grammars/renpy.cson`.

Exemple:

```coffeescript
{
    'comment': 'keyword operators that evaluate to True or False'
    'match': '\\b(and|in|is|not|or)\\b'
    'name': 'keyword.operator.logical.python'
}
```

* Create a issue to send some reserved words, organizing categories, for example: screen statements, game script statements, config statements, methods etc.
