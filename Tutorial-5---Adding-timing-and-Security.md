# 1. Add security
Our framework offers several security implementations that can be used to verify (a) the correct 
encryption/decryption and authentication behaviour and (b) the correct temporal behavior of your security 
protocol.

# 1.1. Perform private and public encryption
A common way of authentication is to use public and private keys. This is done as follows.
Open, the project of the last Tutorial and add the following code to your communication module.
First, the following imports:
from enums.sec_cfg_enum import AsymAuthMechEnum, AuKeyLengthEnum, SymAuthMechEnum, HashMechEnum
from components.base.message.abst_bus_message import SegData
from components.security.encryption.encryption_tools import HashedMessage

Next, as an example we want to give each ECU a public key. (This is just an example on how to use the 
implementation. You can use the implementation as required for your protocol).
For this we create a pair of public and private keys which is done by adding the following line of 
code to the _init_ function. For this we choose RSA with an exponent of 65537 and a 512 bit key
as encryption algorithm. This is done here:
		# NEW: Add key pair - public and private
        assymetric_encryption_algorithm = AsymAuthMechEnum.RSA
        assymetric_encryption_key_length = AuKeyLengthEnum.bit_512
        assymetric_encryption_option = 65537
        self.priv_key, self.pub_key = encryption_tools.asy_get_key_pair(assymetric_encryption_algorithm, assymetric_encryption_key_length, assymetric_encryption_option)
        PublicKeyManager().add_key(self._ecu_id, self.pub_key)

self.priv_key now contains the private key that is able to encrypt data that can only be decrypted 
with the key stored in self.pub_key. (Note: This can also be used vice-versa: So decrypt with private 
key and encrypt with public key, by just using swaped keys in the following example). Also as 
public keys are available in the whole network using PublicKeyManager().add_key(self._ecu_id, self.pub_key) 
the current key is stored. Next, we want to send an encrypted message 
(coming from the application layer) at one ECU and decrypt this message at another ECU. Also we add 
a timestamp to verify when it was sent and add a time how long the key is valid. if the validity is not 
set, it is assumed to be always valid.
 For this we add the following to the send_msg function:
 
''' Perform asymmetric encryption: Encrypt my private key which takes e.g. 0.2 seconds'''
        timestamp =  self.sim_env.now  
        encrypted_size = 50 # byte - usualy calculated from the size of the original message and the encryption algorithm
        clear_text_of_message = [timestamp, message.get()]
        cipher_message = encryption_tools.asy_encrypt(clear_text_of_message, self.priv_key)
        cipher_message.valid_till = timestamp + 5 # add optional validity (e.g. 5 seconds)
        wrapped_cipher_message = SegData(cipher_message, encrypted_size)  
        yield self.sim_env.timeout(0.2)
 
and within this function we change the last line to: 
 
yield  self.sim_env.process(self.transp_lay.send_msg(sender_id, message_id, wrapped_cipher_message))
 
Now, that we send this message at one ECU we want to receive and decrypt it at another. For this we
first get the public key of the sender of the message and use it to decrypt the message. Note 
that using any other key would not allow to decrypt the message. Our decryption function 
will then return None (i.e. if any message cannot be decrypted because of a faulty key or a 
violation of the validity of the key ). Implementationvise add the following code 
to the receive_msg function:

''' Perform asymmetric decryption of the incoming message using its public key, e.g. lasting 0.5 seconds'''
            # get the public key of the sender
            senders_public_key = PublicKeyManager().get_key(message_data.sender_id)
            # use this key for decryption - also checks if this key is still valid
            received_cipher_message = message_data.get()
            clear_message = encryption_tools.asy_decrypt(received_cipher_message, senders_public_key, self.sim_env.now)            
            [received_timestamp, received_message] = clear_message
            yield self.sim_env.timeout(0.5)
			
and then return it 
 return [message_id, received_message]

Note, that each key object carries information about which algorithm, algorithm option and key length it has.
Remark: To store multiple keys are needed per ECU and if they were sent in messages 
and received by an ECU it is best to use a dictionary with the ecu_id and the key for this ECU.
Note: You can implement different ECUs with different Communication Layers and let them interact. However,
for our implementation (if no Security Module was present) one layer type was mostly enough.

# 1.2. Symmetric encryption
Symmetric encryption and decryption works very similar to the asymmetric one. In this example we will 
create a symmetric key in the sender ECU and send it to the receiver together with the 
encrypted message. (This is just an example: e.g. one could send a session key once and store it 
to use it for all further decryption operations). The receiver then can use the received key to 
decrypt the received message.
Thus, the sender creates a symmetric key , and sends it in the first message. Thus, add the following 
line to send_msg:

''' Perform symmetric encryption (and key generation): send the message encrypted with a created key
        which e.g. takes 0.01 second'''
        algorithm = SymAuthMechEnum.AES
        key_length = AuKeyLengthEnum.bit_128
        algorithm_mode = SymAuthMechEnum.CBC
        sym_key = encryption_tools.sym_get_key(algorithm, key_length, algorithm_mode)
        # encrypt the message with the symmetric key we just created
        clear_message = message.get()
		cipher = encryption_tools.sym_encrypt(clear_message, sym_key)
        sym_cipher_message = [sym_key, cipher]
        yield self.sim_env.timeout(0.01)

This message is then sent and can be decrypted at the receiver side by adding the following to the
receive_msg function:
''' Perform symmetric decryption, e.g. takes 0.02 seconds'''
	[received_symmetric_key, received_symmetrically_encrypted_message] = received_message
	received_clear_message = encryption_tools.sym_decrypt(received_symmetrically_encrypted_message, received_symmetric_key)
	yield self.sim_env.timeout(0.02)
			
			
# 1.3. Use and verify hashes
Apart from doing encryption we want to use and verify hashes. For this we can create hashes 
of something in the send function and verify this hash at the receiver.
As an example we hash the message we want to send and add it for verification. For this add the 
following to the send_Msg function:

''' Hash the message we want to send and send the hash with the message, e.g. takes 0.01 second '''
        hashed_message = HashedMessage(str(sym_cipher_message), HashMechEnum.MD5) 
        yield self.sim_env.timeout(0.01)
		
Next we want to verify the hash at the receiver. For this add the following to receive_msg: 

''' Verify received hash of the message, e.g. takes 0.01 second '''
            hashed_message = HashedMessage(str(received_message), HashMechEnum.MD5) 
            is_same_hash = hashed_message.same_hash(received_hashed_message)
            yield self.sim_env.timeout(0.01)

The code of this tutorial can be found in Tutorial5AddSecurity
