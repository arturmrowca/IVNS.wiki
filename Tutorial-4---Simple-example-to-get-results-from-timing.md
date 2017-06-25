Tutorial 4 - Simple example to get results from timing

# 1. Basics
We run our platform based on simpy. In our implementation each ECU is running in a seperate process (which can be conceptually be thought of as a seperate thread). Also all busses and gateways in the 
system run in seperate threads. Thus, by modifying the receive and send messages of the ECU the time needed for an operation can be specified. E.g. ECU 1 can send a message to ECU 2 and ECU 3 with ID 4. But, before
that ECU 1 needs to encrypt its message which will take e.g. 1 second. Then, ECU 2 and ECU 3 will receive this message and decrypt it which takes 2 seconds e.g.. 
Thus, each ECU process can take some time before it can send the message (e.g. hashing time, encryption and decryption time, ...). In the same way time is needed to receive the message (decryption, hashing, ...)
The code for this tutorial can be found in the folder Tutorial4_AddTiming

# 2. Example
In order to show the main functionality of our approach in this tutorial we will explain all possible features. We restrict ourselves to one type of ECU. I.e. all ECUs 
run the same security implementation (in contrast to having ECUs and a Security module e.g. which would be another type of ECU). We will start of from the implementation given in 
the folder Tutorial3_AddECU which was explained in the previous tutorial and will step by step extend this implementation to a full security protocol.

## 2.1. Adding timeouts 
The basic concept of our implementation is timeouts which are the simpy way to say how long something takes. 
The send_msg function looks like this send_msg(self, sender_id, message_id, message) - where message is the message from the
application layer that we are trying to send (which we specified in the sending action in the previous tutorial), message_id is the 
identifier of the message to be send (e.g. the CAN ID) and the sender_id is the identifier of our current ECU that is trying to send the message.
So in the first step we change the implementation to the following and then run it with python to check what it does:
```python
    def receive_msg(self):
        
        while True:
                        
            # receive from lower layer
            [message_id, message_data] = yield self.sim_env.process(self.transp_lay.receive_msg())        
        
            # receiver information    
            print("\n\nRECEIVER\nTime: "+str(self.sim_env.now)+"--Communication Layer: \nI am ECU " + self._ecu_id + "\nReceived message:\n - ID: " + str(message_id) +"\n - Content: " + message_data.get())
        
            # Assume it takes 0.5 seconds to e.g. decrypt this message
            print("\nECU "+ str(self._ecu_id) +" Time before message received: "+ str(self.sim_env.now))
            yield self.sim_env.timeout(0.5)
            print("\nECU "+ str(self._ecu_id) +" Time after message received: "+ str(self.sim_env.now))            

        # push to higher layer
        return [message_id, message_data]

    def send_msg(self, sender_id, message_id, message):
        # Sender information
        print("\n\nSENDER - \nTime: "+str(self.sim_env.now)+"--Communication Layer: \nI am ECU " + sender_id + "\nSending message:\n - ID: " + str(message_id)+"\n - Content: " + message.get())
                
        # Message to be send 
        print("\nSize of the message we want to send: "+ str(message.padded_size))
        print("\nContent of the message: "+ str(message.get()))
        
        # Assume it takes 0.2 seconds to e.g. encrypt this message
        print("\nECU "+ str(self._ecu_id) +" Time before message sent: "+ str(self.sim_env.now))
        yield self.sim_env.timeout(0.2)
        print("\nECU "+ str(self._ecu_id) +" Time after message sent: "+ str(self.sim_env.now))

        # Send message - here send your message with your message_id
        yield  self.sim_env.process(self.transp_lay.send_msg(sender_id, message_id, message))
```
            

# 2.3. Recording our result
Now that we have a specified timing behaviour we need to record what happened. In our implementation this is done using "breakpoint". This concept will become clear in the following.
To record the results the following steps are required. 
## (i) add the following imports:
```python 
	from io_processing.surveillance_handler import MonitorInput, MonitorTags
	from tools.general import General as G
	import uuid
```
## (ii) make sure that the init method of the communication module contains the following line
```python
self.monitor_list = RefList()
``` 
## (iii) set your breakpoints
At each step that you want to have recorded you need to specify a breakpoint, which is kind of a recording of the current state which will later tell us what happened.
This is done using the method G().mon() as follows: 
### (a) Create ID
to be able to track a certain message and to see when operations where performed on it we need to create a unique identifier for the steps we want to have grouped together for this we create an identifier  with uid = uuid.uuid4()
### (b) Register Tags
Next, we specify the tag of our record. E.g. "AUTH_SEND_TIME_BEFORE_ENCRYPTION", "AUTH_SEND_TIME_AFTER_ENCRYPTION", "AUTH_RECEIVE_TIME_BEFORE_DECRYPTION", "AUTH_RECEIVE_TIME_AFTER_DECRYPTION"
		i.e. monitor_tag = "AUTH_SEND_TIME_BEFORE_ENCRYPTION"; Then we specify what the current ECU is with ecu_id, we specify some data we want to have written in the table e.g. using data = [], the
		message_id of the current message, we can add the content of the message message_content = "HALLO", the size of the message (e.g. before encryption) size and the stream_id if needed. Also we can 
		set an associated identifier e.g. with asc_id
		If any field is not required we can simply leave it empty.
		An example could be 
```python
		data= ["TEST"]
		monitor_tag = "AUTH_SEND_TIME_BEFORE_ENCRYPTION"
		ecu_id = self._ecu_id
		asc_id = 123
		msg_id = message_id 
		message_content = "HALLO"
		size = size 
		stream_id =432	
		G().mon(self.monitor_list, MonitorInput(data, monitor_tag, ecu_id, self.sim_env.now, asc_id, msg_id, message_content, size, stream_id, uid))
```
		
## (iv) register all monitor tags that you use so they can be seen in the results list 
In the _init_ method write 
```python
		self._tags = ["AUTH_SEND_TIME_BEFORE_ENCRYPTION", "AUTH_SEND_TIME_AFTER_ENCRYPTION", "AUTH_RECEIVE_TIME_BEFORE_DECRYPTION", "AUTH_RECEIVE_TIME_AFTER_DECRYPTION"]    
```

		
With this implementation you should already be able to record all timing behavior of your system. However, our framework is far bigger than that as you will see in the following 
(especially in terms of encryption time and behavior).
So to track sending and receiving behavior we can use the following code. The results can then be found in the logs folder of the test project. And those breakpoint we recorded are stored
in the checkpoints.csv file. The architecture to inspect can be set in the main_test.py (so number and specifica of sent messages, number of ecus, busses, gateways and their connection).

```python
from components.base.ecu.software.abst_comm_layers import AbstractCommModule
from tools.general import RefList, General as G
from io_processing.surveillance_handler import MonitorInput, MonitorTags
from components.base.ecu.software.impl_physical_layers import StdPhysicalLayer
from components.base.ecu.software.impl_datalink_layers import StdDatalinkLayer
from components.base.ecu.software.impl_transport_layers import FakeSegmentTransportLayer,\
    SegmentTransportLayer
from tools.general import General as G
import uuid
from io_processing.surveillance_handler import MonitorInput, MonitorTags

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
        
        # add tags
        self._tags = ["AUTH_SEND_TIME_BEFORE_ENCRYPTION", "AUTH_SEND_TIME_AFTER_ENCRYPTION", "AUTH_RECEIVE_TIME_BEFORE_DECRYPTION", "AUTH_RECEIVE_TIME_AFTER_DECRYPTION"]        
    
    def receive_msg(self):
        
        while True:
                        
            # receive from lower layer
            [message_id, message_data] = yield self.sim_env.process(self.transp_lay.receive_msg())        
        
            # receiver information    
            print("\n\nRECEIVER\nTime: "+str(self.sim_env.now)+"--Communication Layer: \nI am ECU " + self._ecu_id + "\nReceived message:\n - ID: " + str(message_id) +"\n - Content: " + message_data.get())
        
            # Assume it takes 0.5 seconds to e.g. decrypt this message
            uid = uuid.uuid4()
            # BEFORE PROCESSING
            print("\nECU "+ str(self._ecu_id) +"Time before message received: "+ str(self.sim_env.now))
            G().mon(self.monitor_list, MonitorInput([], "AUTH_RECEIVE_TIME_BEFORE_DECRYPTION", self._ecu_id, self.sim_env.now, 123, message_id, message_data.get(), message_data.padded_size, 432, uid))
            
            yield self.sim_env.timeout(0.5)
            
            # AFTER PROCESSING
            print("\nECU "+ str(self._ecu_id) +"Time after message received: "+ str(self.sim_env.now))            
            G().mon(self.monitor_list, MonitorInput([], "AUTH_RECEIVE_TIME_AFTER_DECRYPTION", self._ecu_id, self.sim_env.now, 123, message_id, message_data.get(), message_data.padded_size, 432, uid))
            
        # push to higher layer
        return [message_id, message_data]

    def send_msg(self, sender_id, message_id, message):
        # Sender information
        print("\n\nSENDER - \nTime: "+str(self.sim_env.now)+"--Communication Layer: \nI am ECU " + sender_id + "\nSending message:\n - ID: " + str(message_id)+"\n - Content: " + message.get())
                
        # Message to be send 
        print("\nSize of the message we want to send: "+ str(message.padded_size))
        print("\nContent of the message: "+ str(message.get()))
        
        # Assume it takes 0.2 seconds to e.g. encrypt this message
        uid = uuid.uuid4()
        # BEFORE PROCESSING
        print("\nECU "+ str(self._ecu_id) +"Time before message sent: "+ str(self.sim_env.now))
        G().mon(self.monitor_list, MonitorInput([], "AUTH_SEND_TIME_BEFORE_ENCRYPTION", self._ecu_id, self.sim_env.now, 123, message_id, message.get(), message.padded_size, 432, uid))
        
        yield self.sim_env.timeout(0.2)
        
        # AFTER PROCESSING
        G().mon(self.monitor_list, MonitorInput([], "AUTH_SEND_TIME_AFTER_ENCRYPTION", self._ecu_id, self.sim_env.now, 123, message_id, message.get(), message.padded_size, 432, uid))
        print("\nECU "+ str(self._ecu_id) +"Time after message sent: "+ str(self.sim_env.now))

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
        # register Monitoring tags to track
        #G().register_eventline_tags(self._tags)
        
        items_1 = len(self.transp_lay.datalink_lay.controller.receive_buffer.items)
        items_2 = self.transp_lay.datalink_lay.transmit_buffer_size
        
        G().mon(self.monitor_list, MonitorInput(items_1, MonitorTags.BT_ECU_RECEIVE_BUFFER, self._ecu_id, self.sim_env.now))
        G().mon(self.monitor_list, MonitorInput(items_2, MonitorTags.BT_ECU_TRANSMIT_BUFFER, self._ecu_id, self.sim_env.now))
        
        self.monitor_list.clear_on_access()  # on the next access the list will be cleared        
        return self.monitor_list.get()
```

Based on this concept our whole implementation is performed. As of course encryption and decryption depends highly on the size of the message that we encrypt we need to take such 
further parameters into consideration which will be described in the following. Also we want to verify our concept to see if encryption and decryption performs as expected and that there 
is no conceptual error in our protocol implementation (e.g. Arbitration could go wrong in CAN if the wrong message identifiers are chosen for the messages). This will also be described in the 
following. Remark: Just a short info: you can use breakpoints in Eclipse to step by step check what 
is going on in your implementation.
The security aspect and timing based on size is discussed in the next tutorial.


 
