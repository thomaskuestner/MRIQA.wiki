# Components
The core of this tool gives us the possibility that every feature is a component. Every developed component is inherited by the __Component__-class. A component has one or more observer and one or more notifiers. When a component is finished it can notify all other observers which observe this specific component with this specific observer.

With this observer-based-model we have the possibility to build up a simple pipeline in which for example a procedure for component A notifies all specific observers which include Component B. Then, Component B can proceed and notify all specific observers which include Component C, and so on.

[[img/simplepipeline.png|alt=Simple Pipeline]]

We can also build a complex pipeline with conditioned feedbacks and multiple notifiers and observers. In this example, Component A follows a notifier of each component and functions on its own while Component B observes its own notifier. In the case of a feedback, there has to be a breakup-__condition__ . Otherwise, it is an infinite loop. Additionally, a __break__ can be added  between components, which is useful for feedbacks because otherwise every loop (and also the next component) gets notified or if a pipeline needs user input before continuing.

[[img/complexpipeline.png|alt=Complex Pipeline]]