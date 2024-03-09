The frame and device sleds are designed to be 3D printed on reasonably sized FDM printers. The minimum build volume you will need is 4.5 X 2 X 5.25 inches. Most printers these days are larger than this and will let you print multiple parts on the build plate.

I will not go into too much detail on the specific details of printing, but in general they do not require anything too complex. I used standard PLA for these parts. The parts are designed to be printed with minimal support, but in some cases support will be required. A few of the parts will also require embedded nuts. The STL files are exported aligned in the suggested orientation for printing.

## Case

The case contains the power supply and has slots for three devices. You will want to print all of the parts below. You can get all of these parts [here](https://github.com/ilikecake/RPi-Rack-Case/blob/main/3D%20models/Case_Parts.zip).

| Part File Name | Quantity | Support Required? | Embedded Nuts? |
| --- | --- | --- | --- |
| [Power Module Top Cover](https://github.com/ilikecake/RPi-Rack-Case/blob/main/3D%20models/Power%20Module%20Top%20Cover.STL) | 1 | No | No |
| [Power Module v2](https://github.com/ilikecake/RPi-Rack-Case/blob/main/3D%20models/Power%20Module%20v2.STL) | 1 | Yes, From build plate only | No |
| [Power Module Front Cover](https://github.com/ilikecake/RPi-Rack-Case/blob/main/3D%20models/Power%20Module%20Front%20Cover.STL) | 1 | No | No |
| [Rack Ear, Left](https://github.com/ilikecake/RPi-Rack-Case/blob/main/3D%20models/Rack%20Ear%2C%20Left.STL) | 1 | No | No |
| [Rack Ear, Right](https://github.com/ilikecake/RPi-Rack-Case/blob/main/3D%20models/Rack%20Ear%2C%20Right.STL) | 1 | No | No |
| [Device Module Case v2.1](https://github.com/ilikecake/RPi-Rack-Case/blob/main/3D%20models/Device%20Module%20Case%20v2.1.STL) | 3 | Yes, From build plate only | No |
| [Wire Cover](https://github.com/ilikecake/RPi-Rack-Case/blob/main/3D%20models/Wire%20Cover.STL) | 3 | No | No |






### Power Module
The power module case should have support (shown in red below) from the build plate to the fan surface only. The other parts do not require support.

[<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/3dp/3dp-power-module-print.JPG" height="300">](https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/3dp/3dp-power-module-print.JPG)

### Rack Ears
Print the rack ears without support.

[<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/3dp/3dp-rack-ears-print.JPG" height="300">](https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/3dp/3dp-rack-ears-print.JPG)

### Device Module Case
You will need three device module cases for a standard width rack. Print these in the indicated orientation with support from the build plate only.

[<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/3dp/3dp-device-module-case-print.JPG" height="300">](https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/3dp/3dp-device-module-case-print.JPG)

## Device Sleds

The device sleds hold the actual devices you are powering. In my case, they are Raspberry Pi computers. Print whichever of these suits your applications.

### Blank Sled

Use this to close off a unused device port. Print the parts in the orientation below.

[<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/3dp/3dp-blank-sled-print.JPG" height="300">](https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/3dp/3dp-blank-sled-print.JPG)

### RPi Sleds

Since the various versions of the Raspberry Pi has moved the port around, there are different front panels for the different versions of the Pi. The handles and sled base are the same. Shown below is the print for a Raspberry Pi 3 sled. There is also a model for a Pi 4 sled. I haven't tried with other versions of the Pi.

[<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/3dp/3dp-rpi3-sled-print.JPG" height="300">](https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/3dp/3dp-rpi3-sled-print.JPG)

These parts must be printed without support. The RPi sleds have embedded nuts. This means that you have to pause the print and put hex nuts into the four hex sockets before telling the printer to resume. The printer should pause .1" (2.54mm) off the build plate to allow you to install the nuts. The way to make this happen will depend on the slicer you are using, so refer to the documentation for your chosen slicer for details.

Pause the print at the layer shown below to install nuts:

[<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/3dp/3dp-rpi-sled-pause.JPG" height="300">](https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/3dp/3dp-rpi-sled-pause.JPG)




### Case
| Part Name | Quantity | Support Required? | Embedded Nuts? |
| --- | --- | --- | --- |
| Device Module Case | 3 | Yes | No |
| Wire Cover | 3 | No | No |
| Power Module Case | 1 | Yes | No |
| Rack Ear Left | 1 | No | No |
| Rack Ear Right | 1 | No | No |

### Sled
You will need three sleds. Different devices require different sled designs. In general, each sled will require
* Base
* Front Panel
* Handles (2x)

| Part Name | Quantity |
| --- | --- |
| Sled Base | 1 |
| Sled Front Panel | 1 |
| Handle | 2 |

## Post Processing

Most of the parts will not require any special post processing, other than general cleanup and removal of supports. A few parts will require a few extra steps before they can be used.

### Power Module
Install eight heat set inserts into the indicated holes in the power module. Set the heat set inserts into the holes and push them into the plastic with a hot soldering iron. Make sure the heat set inserts end up vertical and not at an angle to the holes.

[<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/3dp/3dp-power-module-inserts.JPG" height="300">](https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/3dp/3dp-power-module-inserts.JPG)

After the plastic is fully cooled, clean up any plastic that bulges around the sides of the inserts.

### Device Modules
Install Four heat set inserts into the indicated holes in the back of the device modules. Set the heat set inserts into the holes and push them into the plastic with a hot soldering iron. Make sure the heat set inserts end up vertical and not at an angle to the holes.

[<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/3dp/3dp-device-module-inserts.JPG" height="300">](https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/3dp/3dp-device-module-inserts.JPG)

After the plastic is fully cooled, clean up any plastic that bulges around the sides of the inserts.