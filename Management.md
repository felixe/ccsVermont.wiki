# Management 

A common scenario in networks is the installation of monitoring systems at multiple points inside the network infrastructure. Here multiple Vermont instances need to be managed simultaneously. In this section, we will describe remote Vermont management tools that are able to supervise and edit the configuration of multiple Vermont instances, and to stop and to start them. Sensors inside Vermont can be read out and displayed in time-line graphs.

[[vermont_manager_topo.png|align=center|width=350px]]

The Vermont Management infrastructure consists of two central components: The web interface for controlling all available components and the manager which manages registration of all Vermont instances and controls them. The web interface only communicates with the management component and executes all tasks through it. Communication with single Vermont instances is performed by controllers which execute requests coming from the manager and relay them to each Vermont instance. Communication between web interface, manager and controller is performed using network-based RPC, so these components may be deployed on different hosts. The only restriction is the controller: it must be executed on the same host as Vermont, as communication between these components is performed by reading and writing files, as well as sending process signals. All commands initiated on the webinterface are forwarded to the manager which processes them directly, or forwards them to the addressed controller.

[[vermont_feedback.png|align=center|width=250px]]

The Vermont management system is able to change configuration parameters of running Vermont instances on-the-fly based on observed sensor values. We created a closed loop that analyzes sensors values coming from specific Vermont instances and based on this data, we changed configuration parameters of running Vermont instances. The above figure displays the process.

Vermont's dynamic reconfiguration is realized using the so-called sensor actor concept. Sensors monitor input values from Vermont and are parametrized with a condition. If this condition is met, they will be triggered. Furthermore, the sensors are connection with one or more actors which execute an action when triggered. It is possible within Vermont to assign multiple actors to a sensor. All sensors and actors are directly parametrized inside the XML-based configuration of the Vermont instance. Corresponding entries in these configuration files are ignored by Vermont and are only interpreted by the controller and manager components of the management infrastructure. Detailed description of the sensor-actor configuration can be found [[here|ManagementConfiguration]].

