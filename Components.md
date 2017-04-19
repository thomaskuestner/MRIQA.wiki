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

    is needed to add custom components

* __additional_component__

    is a list of _ids_ which add additional components to a component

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
You have multiple properties which create different scenarios
* __counter__

    With _counter_ you make sure that a component runs __N__ times within a feedback loop before it runs through with the default pipeline.
    ```xml
    <property>
        <name>counter</name>
        <value type="int">N</value>
    </property>
    ```