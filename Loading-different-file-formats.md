# Loading OPI screens

All existing display managers (EDM, MEDM, CS-Studio, Phoebus, etc) define absolute layouts by pixel. In principle it should be possible to load each of these formats with a generic parser, assuming that each widget in an existing format must map to a widget in cs-web-proto. Meanwhile, we have our own json-based file format that we also need to parse.

Widgets are defined in terms of key-value pairs, where the key is a string and the value may be one of a [a number of different types](https://github.com/dls-controls/cs-web-proto/wiki/Widget-Property-Types), such as string, number, action or rule. Within a file format, values must be somehow encoded as strings and the parser needs to know how to turn those strings into the appropriate type.

Some widgets have child widgets, making the parsed file into a tree structure.

When parsing foreign file formats, there are possible incompatibilities:

* the widget may not have an equivalent in cs-web-proto
* a property in the source file may map on to multiple properties in cs-web-proto
* multiple properties in the source file may map on to one property in cs-web-proto

## Generic parsing algorithm

The following mechanism is generic:

* parse the file format into a tree of JavaScript objects
* for each widget:
  * select the corresponding widget
  * a 'simple' property maps on to one property on the target widget. Parse these
  * a 'complex' property consumes one or more properties and creates one or more properties on the target widget. Parse these
  * 'patch functions' ensure that the resulting widget is consistent. Run each patch function on the widget
  * recursively apply this logic to all child widgets

## Writing a parser

All the file parsers are currently in `src/ui/widgets/EmbeddedDisplay`. `opiParser.ts` contains the `.opi` file parser.

* define a function to parse the file e.g. `parseOpi`
* parse the file into a tree of javascript objects such that each widget is an object and parent widgets have a property that contains an array of child widgets
* provide a function that returns the target widget given the widget ID
* provide an object containing 'simple' parsers
* provide an object containing 'complex' parsers
* provide an array of 'patch functions'
* call `parseWidget()` passing the parsed files and function objects
* 'register' this file parser in `embeddedDisplay.ts`

## .opi files

The CS-Studio display manager BOY uses an xml format (`.opi`). We can load opi files with a few difficulties.

Since rules act on named properties, and we do not necessarily use the same property names as the original widgets, we need to edit the content of each rule to ensure the property names are correct. Additionally, we sometimes need to convert the value from a rule into the appropriate object. We use a 'patch function' for this. 

## .bob files

The Phoebus Display Builder (see [Github](https://github.com/shroffk/phoebus/)) has a clean xml-based file format (`.bob`), improved from the CS-Studio format. Parsing `.bob` files is similar but slightly different to parsing `.opi` files.

### Example

A screen containing only one Label widget looks like this:

```
<?xml version="1.0" encoding="UTF-8"?>                                          
<display version="2.0.0">                                                       
  <name>Display</name>                                                          
  <width>100</width>                                                            
  <height>100</height>                                                          
  <widget type="label" version="2.0.0">                                         
    <name>Label</name>                                                          
    <text>Hello</text>                                                          
    <x>30</x>                                                                   
    <y>20</y>                                                                   
    <width>120</width>                                                          
    <height>40</height>                                                         
  </widget>                                                                     
</display> 
```

Each widget has default values that are not included in the xml if they are not changed.