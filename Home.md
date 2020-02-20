# Filehood

Filehood is a simple application that sends a file between two devices within one segment of a network. The main purpose of the application is to send an image file to someone who is on the same wireless network without using clouds or messengers and save all meta data in the file.


## Protocol

Filehood protocol is based on TFTP protocol.

Receiver: UDP 1069

1. Discover peers.
2. Send the file to the selected peer.


### Discovering peers

**Sender** is a filehood host that sends a file to another host. In terms of TFTP, it is a client. **Receiver** is a filehood host that receives the file sent by the sender, and it is a TFTP server.

To send a file, the network should have at least one receiver on it in the discovery mode. In this mode, the TFTP server has only one file "filehood.info" in the root directory. A sender reads all the files that it can find on the network by broadcasting info request as it is shown on the diagram bellow.

```
Sender                      Receiver
     Broadcast info request
   ---------------------------->

     Receive all info files
   <----------------------------
```

The info request packet is a TFTP RRQ packet, and it has next format that is described in RFC 1350

```
            2 bytes     string    1 byte     string   1 byte
            ------------------------------------------------
           | Opcode |  Filename  |   0  |    Mode    |   0  |
            ------------------------------------------------
```

The info request packet has fixed values that you can find in the table bellow. It has to be RRQ TFTP packet which is requesting to download the filehood.info file in octet mode. Any other requests should be ignored by the receiver without returning any error codes.

|  Field |Bytes|       Description       |
|:-------|----:|-------------------------|
|OpCode  |   2 | =1 for RRQ              |
|FileName|  14 | String "filehood.info\0"|
|Mode    |   6 | String "octet\0"        |

In this case the info request packet length is 22 bytes and looks like this

```
 ---------------------------------------
|0x00|0x01|filehood.info|0x00|octet|0x00|
 ---------------------------------------
```


### Sending the file

Upload the file by using TFTP to the receiver
