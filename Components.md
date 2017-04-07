# Component
Every component consists of a __name__, which is typically the python-modul in the _components_-directory of __MRIQA__ and a __class__, which is the class inside the modul. So it is possible to create modules with multiple classes. To make a component paramatarizable their can also be properties, which always need a __name__ and a depending __value__. Without any __type__-Attribute the __value__ will always be a string.

A component looks like the following XML-File.
```xml
<component>
    <name>rotate</name>
    <class>Rotate</class>
    <property>
        <name>angle</name>
        <value type="float">90</value>
    </property>
</component>
```
