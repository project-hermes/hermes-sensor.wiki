The hermes sensor is built from several components, listed bellow.
* [Particle Electron](https://docs.particle.io/datasheets/electron-(cellular)/electron-datasheet/)
* [Particle Asset Tracker V2](https://docs.particle.io/datasheets/kits-and-accessories/particle-shields/#electron-asset-tracker-v2)
* [Depth Sensor](https://www.bluerobotics.com/store/electronics/bar30-sensor-r1/)
* [Temperature Probe](https://www.adafruit.com/product/381)
* [Alternative Temperature Probe](https://www.bluerobotics.com/store/electronics/celsius-sensor-r1/)
* [Internal Temperature Sensor](https://www.adafruit.com/product/1782)

## Particle Electron
The Particle Electron is the "brain" of the hermes sensor. Its job is to read that values of the sensors, store that data and then transfer it to the cloud via its built in cellular data plan.

## Particle Asses Tracker V2
This is a prebuilt development board created by Particle. It contains a GNSS receiver, antenna and accelerometer. The GNSS receiver can gather locational data from GPS, Galileo, GLONASS and BeiDou satellite constellations. The accelerometer can detect if the diver makes sudden movements. The on board antenna has a low noise amplifier and a band pass filter that reduce the time needed to get a location lock and reduces the chance of losing that lock.

## Depth Sensor
The Bar30 depth/pressure sensor can operate up to 30bar (300m/1000ft) and has a 2mm resolution. It is waterproof, salt water resistant and has a built in temperature sensor.

## Temperature Probe
This is the DS18B20 waterproof temperature probe. It has a ±0.5°C accuracy with 12 bits of resolution.

## Alternative Temperature Probe
This is a prebuilt waterproof version of the Measurement Specialties TSYS01. It has a high accuracy of ±0.1°C. It is designed to about a 1 second response time when the diver is moving and 2 seconds if sitting still.

## Internal Temperature Sensor
This is a simple temperature sensor that is internal to hermes. It has an accuracy of ±0.25°C and will be used to prevent any thermal noise that might be created if hermes is left out in the sun and heats past the ambient temperature. 