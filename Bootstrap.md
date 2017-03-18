
### rpiomega-bootstrap
- Expand the root file system on the Raspberry Pi. Normally, this is handled using the `raspi-config` script. We use that in headless mode to do preliminary, basic setup steps for the Raspberry Pi.
- Update networking configuration files using pre-defined templates. Here, we set up the static IP address of the device and connect it to the network. There is absolutely no checking done with this step, so it is important to know exactly which IP address you want to use to avoid conflicts.
- Update the device's hostname. This allows us to reach the device by a more human-friendly name.
