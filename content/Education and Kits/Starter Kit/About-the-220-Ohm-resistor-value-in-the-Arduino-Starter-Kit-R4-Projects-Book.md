---
title: About the 220 Ohm resistor value in the Arduino Starter Kit R4 Projects Book
---

The **Arduino Starter Kit R4** Projects Book specifies a 220 Ω resistor in series with LEDs connected to a digital pin, which draws more current than the recommended limit for the Arduino UNO R4. Even so, you can build these circuits exactly as shown—they will not damage your board.

The 220 Ω value was originally chosen for the **Arduino UNO R3**, which allows up to 20 mA per pin. The UNO R4 uses a different microcontroller with a recommended limit of 8 mA per pin.

Because a digital pin has its own internal resistance, its output voltage drops when a circuit tries to draw too much current. This keeps the actual current lower than a simple calculation would suggest.

When designing your own circuits for the UNO R4, use the 8 mA limit as your reference instead of the UNO R3's 20 mA.

We will update the resistor values in the next edition of the book.
