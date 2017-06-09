In the next tutorials I will describe how our simulator can be used to verify your protocol on a CAN and CAN FD bus architecture. In this tutorial we will start by implementing an ECU that can simply send and receive messages.

# 1. Basics
The simulator is based on the Software architecture as described here: http://wrap.warwick.ac.uk/80839/7/WRAP_sigbedr2016-mundhenk.pdf 

The whole system consists of ECUs, Gateways and Busses. Each ECU consists of four main layers. The application layer, the security layer (called communication module in this project), the datalink layer and the physical layer. Per ECU, Messages that are sent, start on the application layer, are communicated to the communication module, then to the transport layer, then to the data link layer and then to the physical layer. On the physical layer the message is put on the bus as defined in CAN (incl. arbitration and all other CAN specifics) and all ECUs that are connected to this bus receive the message at the physical layer, pass it up to the datalink layer, then up to the transport layer, then up to the communication module and then up to the application layer.
Thus, once specified the architecture, authentication or timing information,  etc. of the system are configured and then the simulation can be started. This simulator is a discrete event simulator, which means that when started uses processes and timeouts defined in the simulation to determine the behavior of the system. Our simulation is based on simpy (https://simpy.readthedocs.io/en/latest/). Each ECU runs in an own process and waits until it receives a message and pushes a message when available. This will become clear throughout the next tutorials.
At each layer communication can be performed. I.e. at the security layer e.g. security messages could be exchanged until the authentication is complete and once set up, the Ecus could forward messages.
As we are interested in the temporal behavior of this system, at each layer delays can be defined. Those delays can be either fixed or computed based on parameters (e.g. message size - depending on the size encryption time can vary).
Then, points of interest can be specified, custom handlers, custom GUI Plugins, custom information that is read out. This will be covered step by step in the following tutorials.

# 2. Create custom ECU
The integral part of our system are ECUs. Depending on the ECU class used all layers are specified. E.g. in the TLSECU  the application layer class SecureApplicationLayer is used and the communication layer TLSCommModule is used. Also the class TLSCommModule is the security layer and in this class the used transport, datalink and physical layer is defined.




