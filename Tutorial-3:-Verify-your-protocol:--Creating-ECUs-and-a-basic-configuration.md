In the next tutorials I will describe how our simulator can be used to verify your protocol on a CAN and CAN FD bus architecture. In this tutorial we will start by implementing an ECU that can simply send and receive messages.

# 1. Basics
The simulator is based on the Software architecture as described here: http://wrap.warwick.ac.uk/80839/7/WRAP_sigbedr2016-mundhenk.pdf 

The whole system consists of ECUs, Gateways and Busses. Each ECU consists of four main layers. The application layer, the security layer (called communication module in this project), the datalink layer and the physical layer. Per ECU, Messages that are sent, start on the application layer, are communicated to the communication module, then to the transport layer, then to the data link layer and then to the physical layer. On the physical layer the message is put on the bus as defined in CAN (incl. arbitration and all other CAN specifics) and all ECUs that are connected to this bus receive the message at the physical layer, pass it up to the datalink layer, then up to the transport layer, then up to the communication module and then up to the application layer.
Thus, once specified the architecture, authentication or timing information,  etc. of the system are configured and then the simulation can be started. This simulator is a discrete event simulator, which means that when started uses processes and timeouts defined in the simulation to determine the behavior of the system. Our simulation is based on simpy (https://simpy.readthedocs.io/en/latest/). Each ECU runs in an own process and waits until it receives a message and pushes a message when available. This will become clear throughout the next tutorials.
At each layer communication can be performed. I.e. at the security layer e.g. security messages could be exchanged until the authentication is complete and once set up, the Ecus could forward messages.
As we are interested in the temporal behavior of this system, at each layer delays can be defined. Those delays can be either fixed or computed based on parameters (e.g. message size - depending on the size encryption time can vary).
Then, points of interest can be specified, custom handlers, custom GUI Plugins, custom information that is read out. This will be covered step by step in the following tutorials.

# 2. Steps 
The integral part of our system are ECUs. Depending on the ECU class used all layers are specified. E.g. in the TLSECU  the application layer class SecureApplicationLayer is used and the communication layer TLSCommModule is used. Also the class TLSCommModule is the security layer and in this class the used transport, datalink and physical layer is defined.
Thus, in the first step we implement our own ECU - also as Application layer we will use the SecureApplicationLayer as this implementation allows to specify via the API when and which messages are sent by which ECUs. Thus, this is a good starting point.
Thus, following steps are required:
# 2.1. Create ECUs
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
# 2.2. Create Communication module/Security layer
Within the above ECU you probably noticed that we added a class called MyProtocolCommModule . This is the implementation of the security layer of our protocol.
Therefore, next we create a python module impl_comm_module_my_protocol.py in the folder "layers". Within this module we create the following class: 
```python
from components.base.ecu.software.abst_comm_layers import AbstractCommModule
from tools.general import RefList, General as G
from io_processing.surveillance_handler import MonitorInput, MonitorTags
from components.base.ecu.software.impl_physical_layers import StdPhysicalLayer
from components.base.ecu.software.impl_datalink_layers import StdDatalinkLayer
from components.base.ecu.software.impl_transport_layers import SegmentTransportLayer


class MyProtocolCommModule(AbstractCommModule):
    
    def __init__(self, sim_env, ecu_id):
        ''' Constructor
            
            Input:  ecu_id         string                   id of the corresponding AbstractECU
                    sim_env        simpy.Environment        environment of this component
            Output:  -
        '''
        AbstractCommModule.__init__(self, sim_env)

        # local parameters
        self._ecu_id = ecu_id
        self._jitter_in = 1
        self.monitor_list = RefList()
        
        # initialize
        self._init_layers(self.sim_env, self.MessageClass)
    
    def receive_msg(self):
        ''' receives messages via the tesla mechanism after
            they where authenticated. Then messages that were 
            authenticated are buffered in _messages_to_return
            and returned to higher layers sequentially on each 
            call of this method
            
            Input:     -
            Output:    message_data    object/string/...    message that was received
                       message_id      integer              id of received message
                       
            NOTE: 
                Accessing sender of a message 
                    -> USE: message_data.sender_id
                Accessing message_id of the received message 
                    -> USE: message_id
                Accessing message content
                    -> USE: message_data.get()
                
                message_data is of type SegData                
        '''

        while True:
                        
            # receive from lower layer
            [message_id, message_data] = yield self.sim_env.process(self.transp_lay.receive_msg())        
            
            # do something here e.g. if message_id = Handshake request received here, 
            # -> send something as response e.g. 
            # PLACE CODE HERE
            print("\n\nRECEIVER\nTime: "+str(self.sim_env.now)+"--Communication Layer: \nI am ECU " + self._ecu_id + "\nReceived message:\n - ID: " + str(message_id) +"\n - Content: " + message_data.get())
        
        
        # push to higher layer
        return [message_id, message_data]

    def send_msg(self, sender_id, message_id, message):
        ''' this  method receives the message from the application
            layer and transmits it further to the transport layer
            or if required handles the security communication

            Input:  sender_id    string        ID of the ECU that wants to send the message
                    message_id   integer       identifier of the message that is to be sent
                    message      object        message that will be sent
            Output: -
        '''        
        # do something with received messageforwards it 
        # PLACE CODE HERE        
        print("\n\nSENDER - \nTime: "+str(self.sim_env.now)+"--Communication Layer: \nI am ECU " + sender_id + "\nSending message:\n - ID: " + str(message_id)+"\n - Content: " + message.get())
                
        # Send message - here send your message with your message_id
        yield  self.sim_env.process(self.transp_lay.send_msg(sender_id, message_id, message))

            
    def _init_layers(self, sim_env, MessageClass):
        ''' Initializes the software layers 
            
            Input:  sim_env                        simpy.Environment        environment of this component                      
                    MessageClass                   AbstractBusMessage       class of the messages  how they are sent on the CAN Bus
            Output: -                   
        '''
        
        # create layers
        self.physical_lay = StdPhysicalLayer(sim_env)         
        self.datalink_lay = StdDatalinkLayer(sim_env) 
        self.transp_lay = SegmentTransportLayer(sim_env, MessageClass)
   
        # interconnect layers             
        self.datalink_lay.physical_lay = self.physical_lay        
        self.transp_lay.datalink_lay = self.datalink_lay           
        
        
    @property
    def ecu_id(self):
        return self._ecu_id
               
    @ecu_id.setter    
    def ecu_id(self, value):
        self._ecu_id = value          

    def monitor_update(self):
        ''' updates the monitor connected to this ecu
            
            Input:    -
            Output:   monitor_list    RefList    list of MonitorInputs
        '''
        items_1 = len(self.transp_lay.datalink_lay.controller.receive_buffer.items)
        items_2 = self.transp_lay.datalink_lay.transmit_buffer_size
        
        G().mon(self.monitor_list, MonitorInput(items_1, MonitorTags.BT_ECU_RECEIVE_BUFFER, self._ecu_id, self.sim_env.now))
        G().mon(self.monitor_list, MonitorInput(items_2, MonitorTags.BT_ECU_TRANSMIT_BUFFER, self._ecu_id, self.sim_env.now))
        
        self.monitor_list.clear_on_access()  # on the next access the list will be cleared        
        return self.monitor_list.get()

```
As you can see the communication module contains a method called receive_msg and a method send_msg. The method send_msg received the message that an ECU wants to send from the application layer, does something with this message and then forwards it to the transport layer. Similarily the receive_msg Methode receives a method from the transport layer and forwards it to the application layer using the return command. 
Also we can see that we used the standard implementation of the datalink and the physical layer and a segmentation class called SegmentTransportLayer which segments CAN messages according to the ISO standard for segmentation on both the sending and receiving side. Also note that the method get_type_id returns the identifier of our ECU which we use in the API to create the ECU.

# 3. Running our Implementation
Now that we have setup our ECUs we can run it. For this we create a method main_test.py and use the API to create our new ECU. Using the command api.register_ecu_classes(os.path.join(os.path.dirname(__file__), "ecus")) we define the folder location at which our newly implemented ecu can be found.
Thus, we put the following code in the main_test.py module: 
```python
#!/usr/bin/env python
import logging
import os
import api.ecu_sim_api as api
from components.base.gateways.impl_can_gateway import CANGateway  # @UnusedImport
from api.core.component_specs import RegularECUSpec, SimpleBusCouplerSpec, SimpleBusSpec
from io_processing.surveillance import Monitor
from io_processing.result_reader import ResultReader
from io_processing.result_interpreter.abst_result_interpreter import InterpreterOptions
from io_processing.result_interpreter.can_bus_interpreter import CanBusInterpreter
from io_processing.result_interpreter.eventline_interpreter import EventlineInterpreter
from io_processing.result_interpreter.checkpoint_interpreter import CheckpointInterpreter
from io_processing.result_interpreter.buffer_interpreter import BufferInterpreter
from io_processing.surveillance_handler import InputHandlerChain, EventlineHandler  # @UnusedImport


#===============================================================================
#     -> Register folder with our new ECU
#     -> Setup logging
#     -> Create Environment
#===============================================================================
api.register_ecu_classes(os.path.join(os.path.dirname(__file__), "ecus"))

# setup the logging
api_log_path = os.path.join(os.path.dirname(__file__), "logs/api.log")
api.show_logging(logging.INFO, api_log_path, True)

# create an empty environment specification for the environment
sim_env = api.create_environment(200) # lifetime of the application set to 200 seconds here!

#===============================================================================
#     Creating multiple instances of our new implemented ECU
#=============================================================================== 
# create ECU with specification A - has a sending action (can have multiple once) that defines
# when and which messages are sent by the application layer of this ECU
ecu_spec = RegularECUSpec(["My_Test_ECU_1"], 20000, 20000)
ecu_spec.add_sending_actions(2, 0.5, 16, "TEST STRING B", 50)  # sends a at time 10, 10.5, 11... message id 16, content test string b and size 50
ecu_group_1 = api.set_ecus(sim_env, 1, 'MyProtocolECU', ecu_spec)
 
# create 2 ECUs with specification B (here: same as A)
ecu_spec = RegularECUSpec(["My_Test_ECU_2", "My_Test_ECU_3"], 20000, 20000)
ecu_group_3 = api.set_ecus(sim_env, 2, 'MyProtocolECU', ecu_spec)

# create 3 ECUs with specification C (here: same as A)
ecu_spec = RegularECUSpec(["My_Test_ECU_4", "My_Test_ECU_5", "My_Test_ECU_6"], 20000, 20000)
ecu_group_4 = api.set_ecus(sim_env, 3, 'MyProtocolECU', ecu_spec)
 
#===============================================================================
#     Creating Gateways - to connect multiple busses
#===============================================================================

# create the Gateway specification
ecu_spec = SimpleBusCouplerSpec([])

# set gateway delay to 0.000002 seconds
ecu_spec.set_ecu_setting('t_transition_process', 0.000002)

# create the gateway
gateway_group_1 = api.set_ecus(sim_env, 1, 'CANGateway', ecu_spec)

# create another gateway with same specification
gateway_group_2 = api.set_ecus(sim_env, 1, 'CANGateway', ecu_spec)

 
#===============================================================================
#     Create Architecture
#===============================================================================
 
# create the bus specifications
bus_spec = SimpleBusSpec(['CAN_0', 'CAN_1', 'CAN_2'])
bus_group = api.set_busses(sim_env, 3, 'StdCANBus', bus_spec)
 
# Connect ECUs and Gateways to the busses
# Connect CAN 0 via GW1 to CAN 1 // Connect CAN 1 via GW 2 to CAN 2
api.connect_bus_by_obj(sim_env, 'CAN_0', ecu_group_1  + gateway_group_1) 
api.connect_bus_by_obj(sim_env, 'CAN_1', gateway_group_1 + ecu_group_3 + gateway_group_2)
api.connect_bus_by_obj(sim_env, 'CAN_2', ecu_group_4 + gateway_group_2)
 
#===========================================================================
#     Monitoring and Export of Results - 
#===========================================================================

# create a Monitor and connect it to the environment
monitor = Monitor()
monitor.set_sample_time(0.48)
api.connect_monitor(sim_env, monitor, 0.5)  

# create a Result Reader that is used to export the 
# simulation results to the GUI or to a file
result_reader = ResultReader()
save_path_cp = os.path.join(os.path.dirname(__file__), "logs/checkpoints.csv")
save_path_buf = os.path.join(os.path.dirname(__file__), "logs/buffer.csv")
save_path_can = os.path.join(os.path.dirname(__file__), "logs/can_bus.csv")

# enable certain handlers to define which export has to be made
# a result reader receives the interpreter to be used and the InterpreterOptions enum
# defining how the export should be performed
result_reader.enable_handler(BufferInterpreter, [InterpreterOptions.CONNECTION, InterpreterOptions.CSV_FILE], save_path_buf) 
result_reader.enable_handler(CheckpointInterpreter, [ InterpreterOptions.TIMING_FILE], save_path_cp)
result_reader.enable_handler(EventlineInterpreter, [InterpreterOptions.CSV_FILE], save_path_cp)  # CSV Live Tracking
result_reader.enable_handler(CanBusInterpreter, [InterpreterOptions.CSV_MSG_FILE, InterpreterOptions.CSV_DR_FILE], save_path_can)

# connect the result reader to the monitor
api.connect_result_reader(sim_env, monitor, result_reader)


#===========================================================================
#     Build and run simulation
#===========================================================================

# run the simulation
api.build_simulation(sim_env)
api.run_simulation(sim_env)

```
If you run the main_test.py using python you can see in the console that ECU My_Test_ECU_1 sends its data according to the defined sending actions at the application layer and we can see the send message at the send_msg function of this ECU. Also this message is received by all ECUs that are connected to the same bus as My_Test_ECU_1 and thus, we see that those ECUs´s receive_msg function is called after a little delay.
This is the first step towards our protocol. More is to come in the next tutorial...


