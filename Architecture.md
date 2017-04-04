# Components
The core of this tool give use the possibility that every feature is a component. Every developed component inheritance from the __Component__-class. A component is an observer, which can react on other observers.

With this observer-based-model we have the possibility to build up a simple pipeline, as well as a complex pipeline with conditioned backloops.

![Simple Pipeline](img/simplepipeline.svg)