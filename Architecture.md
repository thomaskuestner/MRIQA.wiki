# Components
The core of this tool gives us the possibility that every feature is a component. Every developed component is inherited by the __Component__-class. A component has one or more observer and one or more notifiers. When a component is finished it can notify all other observers which observe this specific component with this specific observer.

With this observer-based-model we have the possibility to build up a simple pipeline in which for example a procedure for component A notifies all specific observers which include Component B. Then, Component B can proceed and notify all specific observers which include Component C, and so on.

[[img/simplepipeline.png|alt=Simple pipeline]]

We can also build complex pipelines with conditioned feedbacks and multiple notifiers and observers. In the following you can see an example for multiple notifiers and observers. It's the same pipeline like above with an additional Component D which observers each component. Component D might be a log server which organize log messages from all components.

[[img/multiplenotifiersobservers.png|alt=Multiple notifiers and observer pipeline]]

You can also create a feedback loop with Components(see [Condition-Component](Components#condition)) by adding custom observers like the following. Component A gets notified by Component B and and starts again with the edited data.

[[img/feedback.png|alt=Feedback pipeline]]

And you have the possibility to start a parallel pipeline from one notifier.  A component runs in his own process and should therefore be using multiple cores of your CPU.

[[img/parallel.png|alt=Parallel pipeline]]