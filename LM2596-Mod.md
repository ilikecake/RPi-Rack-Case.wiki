### How to modify the LM2596 voltage regulator for fixed voltage operation

To regulate the 12V supply down to the 5V needed by the Raspberry Pi, I purchased a bunch of [LM2596 DC-DC regulator modules](https://www.amazon.com/LM2596-Converter-3-0-40V-1-5-35V-Supply/dp/B08NV3JCBC?th=1). These modules have a small potentiometer that you can dial to set the voltage. While you could easily set this to 5V using the pot and move on, I decided to make it more complicated:

Since I am only using the module at 5V, I wanted to remove the possibility of the module to be set to a different voltage accidentally and damage the Raspberry Pi. As it turns out, doing this is pretty easy. From the [datasheet](https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/lm2596%20mod/lm2596.pdf), you can see the reference schematic for the regulator.

[<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/lm2596%20mod/reg-schematic.JPG" height="300">](https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/lm2596%20mod/reg-schematic.JPG)

The part we are interested in is the R1 and R2 resistors at the top of the schematic. On the regulator, these are located here.

[<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/lm2596%20mod/reg-resistors-original.JPG" height="300">](https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/lm2596%20mod/reg-resistors-original.JPG)

The potentiometer is the R2 resistor. That is the one we want to replace. To start with we need to remove the potentiometer. I used a heat gun to heat up all three leads at the same time, but some fancy work with a soldering iron would probably also work.

[<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/lm2596%20mod/reg-pot-removed.JPG" height="300">](https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/lm2596%20mod/reg-pot-removed.JPG)

Here on the close up view, we can see two things:
* The R1 resistor is 330 ohms (verified with my multimeter, but the 331 on the case is a good clue)
* There is another pad for a fixed R2 resistor. This is a size 603 surface mount pad.

Going back to the schematic or page 17, the equation for the output voltage is 

`Vout = 1.23*(1+(R2/R1))`

Skipping the math, the conclusion is we want a resistor right around 1KOhm at R2 for 5V output. I chose a [1.05K Resistor](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT1K05/1761106) to bump the output up slightly. This results in an output around 5.15V. Max input voltage on the Raspberry pi is 5.25V, so we should be good.

[<img src="https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/lm2596%20mod/Reg-resistor-replaced.JPG" height="300">](https://github.com/ilikecake/RPi-Rack-Case/blob/main/assembly/lm2596%20mod/Reg-resistor-replaced.JPG)

If you don't fancy surface mount soldering, you could also take a thru hole resistor between the two holes from the potentiometer shown above.

Dont forget to test the regulator to make sure you got it right before plugging it into anything you care about.
