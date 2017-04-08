# Pipeline
The pipeline combines multiple [components](Components) in the order that they are listed. With the start of a pipeline the tool will execute a _start_-method from the first component and then the total pipeline is proceeded in, if not defined otherwise, in one sequence.
Every Pipeline is defined in an XML-File which looks like the following and is checked against an XSD-file during runtime.
```xml
<?xml version="1.0"?>
<pipeline>
    <component>
        <name>jpeg_input</name>
        <class>JpegInput</class>
        <property>
            <name>file_path</name>
            <value>tmp/IMG_5946_b.JPG</value>
        </property>
    </component>
    <component>
        <name>gray_scale</name>
        <class>GrayScale</class>
    </component>
    <component>
        <name>rotate</name>
        <class>Rotate</class>
        <property>
            <name>angle</name>
            <value type="float">90</value>
        </property>
    </component>
    <component>
        <name>jpeg_output</name>
        <class>JpegOutput</class>
        <property>
            <name>file_path</name>
            <value>tmp/test.png</value>
        </property>
    </component>
</pipeline>
```
As soon as your component is placed in the _components_-directory the process will dynamically load the needed components.