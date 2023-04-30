Wiring can be a deceptively difficult part of projects. Before starting assembly, make the various wire harnesses as shown below. In general, the length of the wires is not super critical. That being said, try to get close to what is shown below. Too much wire and you won't be able to find a place to stuff it, too little and things won't fit.

For most of the wires, I used heatshrink to cover exposed metal. This is more critical on the high voltage wires, but good general practice for all wires.

You don't technically need a crimp tool, but it will help a lot with getting the crimps right. If you don't have one, [this one](https://www.digikey.com/en/products/detail/molex/0638111000/243789) is pretty decent.

### Wire
You will need a few sizes of wire. I used 18 gage wire for the high voltage and DC transfer wires. I used smaller 24 gage wires for the DC power to the individual device modules. You will want a few different colors of wire.
* 18 gage wire in white, black, yellow, and green.
* 24 gage wire in yellow, black, and some third color (I used blue)

### Connectors
| Connector | Quantity |
| --- | --- |
| [Spade terminals, .25"](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/42743-1/288392) | - |
| [Spade terminals, .18"](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/63347-1/2284470) | - |
| [Ring Terminals, #4, flat](https://www.digikey.com/en/products/detail/keystone-electronics/7325/316694) | - |
| [Ring Terminals, #4, crimp](https://www.digikey.com/en/products/detail/molex/0190440064/3185521) | - |
| [Connector, 3pin](https://www.digikey.com/en/products/detail/jst-sales-america-inc/VHR-3M/9385575) | - |
| [Connector, 2pin](https://www.digikey.com/en/products/detail/jst-sales-america-inc/VHR-2M/9924200) | - |
| [JST-VH Crimp Contacts](https://www.digikey.com/en/products/detail/jst-sales-america-inc/SVH-21GH-P1-1/1851257) | - |

The JST VH connectors are sometimes out-of-stock. There are other compatible connectors you can use like the [TE 'Economy Power'](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/1-1123722-3/686667) connectors.

### Power Module
| Wire Name | Description | Wire Length | End 1 | End 2 | Wire Gage | QTY | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AC Inlet Hot Wire | [<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/wires/Wires-AC_inlet_hot.JPG" height="50">](https://raw.githubusercontent.com/ilikecake/RPi-Rack-Case/main/assembly/wires/Wires-AC_inlet_hot.JPG) | 6.75 in | Spade Terminal, .25" | Spade Terminal, .187" | 18 | 1 | Cover all exposed metal on the contacts with heat shrink |
| AC Inlet Switch Cable | [<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/wires/Wires-AC_inlet_switch.JPG" height="50">](https://raw.githubusercontent.com/ilikecake/RPi-Rack-Case/main/assembly/wires/Wires-AC_inlet_switch.JPG) | 5 in | Connector, 3 pin | White: Spade Terminal: .25" <br> Black: Spade Terminal: .187" | 18 | 1 | Cover all exposed metal on the contacts with heat shrink. Make sure to match wire colors to the correct locations in the connector. |
| AC Inlet Earth Wire | [<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/wires/Wires-AC_inlet_earth.JPG" height="50">](https://raw.githubusercontent.com/ilikecake/RPi-Rack-Case/main/assembly/wires/Wires-AC_inlet_earth.JPG) | 3.25in | Spade Terminal, .25" | Ring Terminal, flat | 18 | 1 | Heat shrink optional |
| DC Output Cable | [<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/wires/Wires-DC_out.JPG" height="50">](https://raw.githubusercontent.com/ilikecake/RPi-Rack-Case/main/assembly/wires/Wires-DC_out.JPG) | 3.75in | Connector, 2 pin | Ring Terminal, crimp (2X) | 18 | 1 | Make sure to match wire colors to the correct locations in the connector. |
| Fan | [<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/wires/Wires-pwr_fan.JPG" height="50">](https://raw.githubusercontent.com/ilikecake/RPi-Rack-Case/main/assembly/wires/Wires-pwr_fan.JPG) | 3 in | Fan | Ring Terminal, flat (2X) | - | 1 | Make sure to verify the wire colors. You want terminals on the power (generally red or yellow) and ground (generally black). The pictured fan uses red for power and yellow for the tachometer signal. The tachometer signal is unused. |
| DC Transfer Wires, Long | [<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/wires/Wires-DC_transfer_1.JPG" height="50">](https://raw.githubusercontent.com/ilikecake/RPi-Rack-Case/main/assembly/wires/Wires-DC_transfer_1.JPG) | 6.5 in | Ring Terminal, Crimp | Ring Terminal, Crimp | 18 | Yellow: 1X<br>Black: 1X | - |

### Device modules
| Wire Name | Description | Wire Length | End 1 | End 2 | Wire Gage | QTY | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DC Transfer Wires, Short | [<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/wires/Wires-DC_transfer_2.JPG" height="50">](https://raw.githubusercontent.com/ilikecake/RPi-Rack-Case/main/assembly/wires/Wires-DC_transfer_2.JPG) | 5 in | Ring Terminal, Crimp | Ring Terminal, Crimp | 18 | Yellow: 2X<br>Black: 2X | - |
| Switch | [<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/wires/Wires-device_switch.JPG" height="50">](https://raw.githubusercontent.com/ilikecake/RPi-Rack-Case/main/assembly/wires/Wires-device_switch.JPG) | 2 in | Switch | Ring Terminal, Crimp | 24 | 3 | Make sure to match the wire colors to the NO and C terminals on the switch. There should be no continuity between the two wires when the switch is open. |
| DC Plug | [<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/wires/Wires-DC_plug.JPG" height="50">](https://raw.githubusercontent.com/ilikecake/RPi-Rack-Case/main/assembly/wires/Wires-DC_plug.JPG) | 2 in | DC plug | Ring Terminal, Crimp | 24 | 3 | Make sure to match the colors to the proper locations on the the DC plug. The yellow should be the center. Trim the metal contacts near the wire holes. If the contacts are too long, it won't fit in the back of the case. |
| Fan | [<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/wires/Wires-dev_fan.JPG" height="50">](https://raw.githubusercontent.com/ilikecake/RPi-Rack-Case/main/assembly/wires/Wires-dev_fan.JPG) | 2 in | Fan | Ring Terminal, Crimp | - | 3 | Make sure to verify the wire colors. You want terminals on the power (generally red or yellow) and ground (generally black). The pictured fan also has green (tachometer) and blue (PWM). The other wires are unused. |
