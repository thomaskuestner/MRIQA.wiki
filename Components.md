# Component
Every __component__ consists of a __name__, which is typically the python-module in the _components_-directory and a __class__, which is the class inside the module. So it is possible to create modules with multiple classes. For a better useability you can set multiple __property__-elements with a __name__ and a depending __value__. Additionally, you can add a __type__-attribute to the __value__-element to specify a type different from string, like _float_, _int_ and so on.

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

For creating feedback loops and more complex pipelines you can set additional properties within the component-node.
* __id__

    is needed to add custom components and for referencing in the GUI

* __additional_component__

    has two child nodes. __id__ to specify which additional component should be added and an optional child node __notifier__ when you want to add not the default (output_notifier) notifier. 

    For example the following will add the component with __id__ _parameter_component_ and __notifier__ _condition_ and a component with __id__ _gray_scale_ and default __notifier__ _output_.
    ```xml
    <additional_component>
        <id>parameter_condition</id>
        <notifier>condition</notifier>
    </additional_component>
    <additional_component>
        <id>gray_scale</id>
    </additional_component>
    ```

* __autoglue__

    the default value value for __autoglue__ is _true_ and gives you the possibility to create a default/straight pipeline. If you want to add additional parallel pipelines you can set autoglue to _false_ and you're component will not be part of your default/straight pipeline.

# Methods
Every __component__ has a few methods to improve the useability.
## get_description()
Returns a string in markdown syntax for describing the user how to use this component
## get_parameters()
Returns a parameter dictionary of a component. At least when there is no description maybe the parameters will give the user an idea of what can be done with this method.
## start()
Every component has a start-method, but only when a component overrides this method the component can be at the beginning of a pipeline.

Just start a pipeline to proceed.

# Core-Components
## Condition
The __Condition__-component has the possibility to create multiple scenarios within your pipeline. Its behavior is quite simple because it just gets the input data and pipes it through depending on a condition. If the condition is __true__ it will take the default way, otherwise it will notify all components which observe the other way.

[[img/condition_component.png|alt=Condition component]]

### Properties
You have multiple condition types which create different scenarios.
* __counter__

    With _counter_ you make sure that a component runs __N__ times within a feedback loop before it runs through with the default pipeline.
    ```xml
    <property>
        <name>type</name>
        <value>counter</value>
    </property>
    <property>
        <name>value</name>
        <value type="int">N</value>
    </property>
    ```
* __parameter__

    With __parameter__ you can react on a specific parameter from the previous component. You have to define three properties: __name__, __operator__ and __value__. __name__ defines the parameter from the previous component, which we want to check. __operator__ defines how we want to compare(_gt_: greater than, _lt_: lower than, _ge_: greater or equal, _le_: lower or equal, _eq_: equal, _ne_: not equal). __value__ defines our value which we want out parameter to be compared to.
    ```xml
    <property>
        <name>type</name>
        <value>parameter</value>
    </property>
    <property>
        <name>name</name>
        <value>angle</value>
    </property>
    <property>
        <name>operator</name>
        <value>ge</value>
    </property>
    <property>
        <name>value</name>
        <value type="int">90</value>
    </property>
    ```
## Combine
The __Combine__-component can gather information of multiple parallel components to one data package. It will combine all package dictionaries together, so it is important, that every component adds a unique key to the package dictionary, otherwise you can't be sure which information you'll get.

# Visualization-Component
For the graphical user interface we implemented a few components which will be opened on a separate tab.
## Table
The __Table__-component has the possibility to open a table with your defined data in it. An easy usage is to just append the component to another and visualize all it's data. The default is that new entries will be appended to the list.
```xml
<component>
    <id>table_visu</id>
    <name>table</name>
    <class>Table</class>
    <autoglue>false</autoglue>
    <additional_component>
        <id>rotate</id>
    </additional_component>
</component>
```
### Properties
* __type__
    With _type_ you can define if a table entry should be __append__ or __update__ (default: append) to the existing table.

    ```xml
    <property>
        <name>type</name>
        <value>append</value>
    </property>
    ```
* __parameter_list__
    With _parameter_list_ you can define which parameters should be visualized in the table. If you like to add multiple parameters, you just have to comma-separate it. In the following example there will only be the values from angle visualized.

    ```xml
    <property>
        <name>parameter_list</name>
        <value>angle</value>
    </property>
    ```