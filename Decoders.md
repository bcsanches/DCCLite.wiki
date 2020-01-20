On DCCLite context a decoder is an entity on a [device](https://github.com/bcsanches/DCCLite/wiki/Devices) (Arduino node) that talk with physical devices.

For example, if you have a LED on your layout and would like to use DCCLite to turn it on / off, you should configure an (OutputDevice)[output_dev.md] on any device for controlling the LED.

This means that decoders for DCCLite are like physical decoders on an DCC system, but represented as virtual decoder on a device.

The supported decoders are:
* [Sensor Decoder](SensorDecoder)
* [Output Decoder](OutputDecoder)
* [Servo Turnout] (ServoTurnoutDecoder)