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