The Phoebus Display Builder (see [Github](https://github.com/shroffk/phoebus/)) has a clean xml-based file format (`.bob`), improved from the CS-Studio format. It should be possible to load this file format by converting to our json-based format on the fly.


### Notes

* Bob files are pixel-positioned so we will use absolute positioning.
* We will need a one-to-one mapping between widgets.
* We should define a top-level `Display` widget as used in CS-Studio and Display Builder.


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