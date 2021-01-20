`Leapp::Device` is a wrapper over [`LEAP_DEVICE`](https://developer.leapmotion.com/documentation/v4/group___structs.html#struct_l_e_a_p___d_e_v_i_c_e).

A device represents a physical Leap Motion. Creating a device is entirely optional: it is not required to actually use the Leap Motion.

To open a device, a [connection](https://github.com/Razakhel/Leapp/wiki/Connection) is necessary. You can simply create a device by giving the current connection: it will open the first found device. However, since several devices can be detected while some may not, it is recommended to call `Leapp::Device::recoverDevices()`, which will give you a list of every detected devices. You can afterwards check that at least one has been found, and pass any of those to the device creation.

After a device has been opened, its information can be recovered. This includes:
- The current device status: streaming, paused, specific mode, failure, etc;
- The baseline, which represents the distance between each camera lens;
- The serial number string;
- The horizontal & vertical field of view;
- The maximum range.

**NB:** As of now, on my own computer, not a single device is detected whether the Leap Motion is plugged or unplugged, idle or working on another application, or whatnot. If it is also your case, fear not, you're not alone! Since it is optional, it is not much of an issue anyway (although I can't test it on my own).