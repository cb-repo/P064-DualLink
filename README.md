# DUAL LINK v1.0

<img src="assets/DualLink.JPG" width="300">

Dual Link is a compact device that adds redundancy to your radio control system. It accepts signals from two independent receivers and automatically switches between them whenever one loses connection, making it ideal for use in noisy or signal-challenged environments.

Developed, assembled, and tested in [Christchurch, New Zealand ](https://www.google.co.nz/maps/place/Christchurch+New+Zealand) by Connor Benton.

## FEATURES

 - Seamless failover and switching between two independent radio inputs.
 - Instant recovery on radio reconnection of either radio input.
 - All three 5V pads are connected, allowing Dual Link to sit inline between the upstream radio and downstream ESC without requiring a secondary power source.

 

## SPECIFICATIONS

- **Dimensions:** 12x16x3 mm
- **Weight:** 1g *excluding wires*
- **Voltage Input:** 4-10V
- **Signal Input:** Servo PWM
- **Signal Output:** Servo PWM

## BEHAVOUR

On power-up:
 - Dual Link monitors inputs I1 and I2 for a valid radio signal.
 - As soon as a valid signal is detected, it latches onto that input and begins forwarding it to output O1.
 - If both inputs are valid at startup, I1 is selected by default.

When the latched input loses signal while the other remains valid:
 - Dual Link immediately switches to the active input and continues outputting without interruption.
 - It will not switch back if the original input recovers. It only changes again once the currently latched input is lost.

When neither input has a valid signal:
 - The output is disabled.
 - Both inputs continue to be monitored, and Dual Link will latch onto whichever input recovers first.

## DISCLIAMER

This product, and all other cb-technology products, are intended for use in hobby projects, and for educational and experimental uses. These devices are not suitable for any application where human life or health or significant property value depend on their proper operation. cb-technology ltd are not responsible for any loss or damage incurred by the operation or failure of this product or any others. The specifications listed are accurate to the best of our knowledge but are not guaranteed in any way. The buyer assumes all responsibility for proper use, testing, and verification of this unit in any application. cb-technology ltd liability is limited to replacement of defective DOA units. By installing and using this unit you are agreeing to these terms. If you do not agree you may return any unused units for a refund.