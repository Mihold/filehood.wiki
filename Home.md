# Filehood

Filehood is a simple application that sends a file between two devices within one segment of a network. The main purpose of the application is to send an image file to someone who is on the same wireless network without using clouds or messengers and save all meta data in the file.


## Protocol

Filehood protocol is based on TFTP protocol.

Receiver: UDP 1069

1. Discover peers.
1. Send the file to the selected peer.


### Discovering peers

```
Sender                      Receiver
     Broadcast info request
   ---------------------------->

     Receive all info files
   <----------------------------
```

### Sending the file

Upload the file by using TFTP to the receiver
