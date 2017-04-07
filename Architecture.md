# Components
The core of this tool give use the possibility that every feature is a component. Every developed component inheritance from the __Component__-class. A component has one or more observer and one or more notifiers. When an component is finished it can notify all other oberservs which are observe this specific component with this specific observer.

With this observer-based-model we have the possibility to build up a simple pipeline, where for example Component A does his procedure and notify all specific observers, which include Component B. Than Compnent B can proceed and notify all specific oberserver, wicht include Component C and so on.

![Simple Pipeline](img/simplepipeline.svg)

We also can build a complex pipeline with conditioned backloops and multiple notfiers and observers. In this example Component D listen to a notifier of each component and do his work. And Component B observe his own notifier. In the case of a backloop, there has to be a breakup-__condition__ otherwise it is a infinite loop. Additionally their can be added a __break__ between components, this is useful for backloops because otherwise every loop also the next component gets notified or if a pipeline needs user input before continue.

![Complex Pipeline](img/complexpipeline.svg)