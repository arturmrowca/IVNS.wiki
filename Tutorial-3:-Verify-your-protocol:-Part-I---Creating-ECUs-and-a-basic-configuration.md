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
Thus, in the first step we implement our own ECU - also as Application layer we will use the SecureApplicationLayer as this implementation allows to specify via the API when and which messages are sent by which ECUs. Thus, this is a good starting point.
Thus, following steps are required:
# 2.1. Setup files
Create a new PyDev project in Eclipse e.g. testProject.

Then, right click on this project and select Properties - Project References and select the ECUSimulation and ECUInteraction project.

Next, create two new folders, we name those "ecus" and "layers".

Create a python module named impl_ecu_my_protocol.py and save it in the created ecus folder
Within this module create the class MyProtocolECU as follows.

```python
from components.base.ecu.types.impl_ecu_simple import SimpleECU
from components.base.ecu.software.ecu_software import ECUSoftware
from components.security.ecu.software.impl_app_layer_secure import SecureApplicationLayer
from layers.impl_comm_module_my_protocol import MyProtocolCommModule

class MyProtocolECU(SimpleECU):

    def __init__(self, sim_env=None, ecu_id=None, data_rate=None, size_sending_buffer=None, size_receive_buffer=None):
        ''' Constructor
        
            Input:  sim_env                simpy.Environment        environment in which this ECU lives
                    ecu_id                 string                   id of this ECU component 
                    data_rate              integer                  data_rate of the connected bus
                    size_sending_buffer    float                    size of the sending buffer of this ECU
                    size_receive_buffer    float                    size of the receiving buffer of this ECU   
            Output: -
        '''
        
        # set settings
        self.set_settings()
        if sim_env == None: return  
        
        # set SW and HW
        SimpleECU.__init__(self, sim_env, ecu_id, data_rate, size_sending_buffer, size_receive_buffer)                
        self.ecuSW = ECUSoftware(sim_env, MyProtocolCommModule(sim_env, ecu_id), SecureApplicationLayer(sim_env, ecu_id))
        
        # connect
        self._connect_hw_sw()                
       
     
    def add_sending(self, start_time, interval, message_id, data, data_len):
        ''' this method adds a new sending action to the application layer of this 
            ECU. Then the message will start sending messages in the defined interval
            starting at the specified start_time
            
            Input:  start_time    float            time at which the first message is sent
                    interval      float            period within which the messages are sent
                    message_id    integer          message identifier of the messages that are sent
                    data          object/..        content of the messages that are sent
                    data_length   float            size of one message
            Output: -        
        '''
        self.ecuSW.app_lay.add_sending(start_time, interval, message_id, data, data_len)
        
    
    def get_type_id(self):
        ''' returns the id of this ECU type
        
            Input:    -
            Output:   ecu_type    string    type of this ECU; e.g.'TLSECU'
        '''
        return "MyProtocolECU"
    
    
    def add_stream(self, new_stream):
        ''' this method adds a new stream that is allowed to the TESLA environment.
            This stream will then be legal and the ECUs will send according to those
            streams.
            
            Input:    new_stream    MessageStream    message stream that is added to the environment
            Output:   -
        '''
        # push to communication module
        self.ecuSW.comm_mod.add_stream(new_stream)

        # add HW filter
        if self.ecu_id in new_stream.receivers and \
           new_stream.message_id not in self._allowed_streams:
            self._allowed_streams += [new_stream.message_id]
            self.ecuHW.transceiver.install_filter(self._allowed_streams)

    def set_max_message_number(self, nr_messages):
        ''' sets the number of messages that are sent by this ecu per
            stream

            Input:    nr_messages    int    number of messages sent
            Output:    -
        '''
        self.ecuSW.app_lay.set_max_message_number(nr_messages)
    
    def set_settings(self):
        ''' sets the initial setting association between the settings variables
            and the actual parameter
        
            Input:   -
            Output:  -
        '''
        self.settings = {}
        
        return self.settings
        
    
    def monitor_update(self):
        ''' returns a list of monitor inputs
            
            Input:    -
            Output:   list    list    list of MonitorInput objects
        '''
        return self.ecuSW.comm_mod.monitor_update()
```