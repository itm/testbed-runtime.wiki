The WISEBED iWSN API contains an optional method to configure message preprocessing in the testbed backend. The method ```WSN.setChannelPipeline()``` allows to configure a completely custom protocol stack (the "channel pipeline") at runtime of an experiment. This allows several use cases of which some shall be outlined here.

## Receiving Plain Data
By setting an empty channel pipeline no preprocessing is done in the testbeds backend. All data that is being written to the serial connection by the sensor node is directly sent to the testbed client application (i.e. the user) as is.

## Deframing of Packets
The default of behaviour of Testbed Runtime at the time of writing this is to have deframing of packets activated for the iSense framing (```DLE STX ... DLE ETX```) for every sensor node. In a future version it is planned to have it deactivated (i.e. start with an empty channel pipeline) for every node by default.

### Example (iSense OS)
If a sensor node application writes a sequence of bytes (say ```0x27 0x48 0x58```) to the serial connection the sensor nodes operating system will typically wrap these bytes with a framing. In case of an iSense node for example it will wrap the bytes with ```DLE STX ... DLE ETX``` (where ```...``` is the actual packet, ```DLE``` is actually ```0x10```, ```STX``` is ```0x02``` and ```ETX``` is ```0x03```, see [this](https://github.com/itm/netty-handlerstack/wiki/DLESTXETX-Framing-Decoder-Encoder) for a more detailed explanation) before writing it to the serial connection. The testbed backend now will read the following byte sequence from the devices' input stream:

```
DLE STX 0x27 0x48 0x58 DLE ETX
```

The testbed backend can now be configured to preprocess this data by so that the framing is being removed. Without the framing the data received by the client application corresponds to one packet that was being written by the sensor node application. So, if you want to configure packet preprocessing you can call the ```WSN.setChannelPipeline()``` method to configure the channel pipeline. E.g., to add a decoder that unwraps packets (wrapped with ```DLE STX ... DLE ETX```) you can run the ```set-channel-pipeline``` script from the [[Experimentation Scripts]] as follows:

```
./set-channel-pipeline testbed.properties urn:wisebed:uzl1:,93594FEB096BD755777ED960DDEA1A0A dlestxetx.xml
```

where the file dlestxetx.xml contains the following:

```
<itm-netty-handlerstack>
    <handler factory="dlestxetx-framing" />
</itm-netty-handlerstack>
```
