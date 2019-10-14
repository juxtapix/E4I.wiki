# Digital Electronics

Digital electronics, like our computers and microprocessors, have only two voltage states; on or off / high or low. When we apply that to familiar circuits like an Arduino, those translate to 5V or 0V. The high or low voltage in a circuit can communicate many things like; state of switch, trigger of an event, a bit of a number, etc. Because of this binary nature, it can be represented as true or false statements, creating the basis of Boolean Logic.


## Digital circuits

There are two subcategories of digital logic circuits; combinational and sequential. Combinational logic changes the output of the signal instantly as a response to the present input change, while sequential logic is tied to a clock signal and propagates change based on present and past inputs. Sequential circuits are usually built up of a series of combinational circuits.


### Combinational
Combinational logic provides an almost immediate response to the incoming data of 0's and 1's (low or high). The response is only to the present input and has no regard for any past inputs. Combination circuits can be very simple or extremely complicated and almost any combinational circuit can be implemented with only "NAND" or "NOR" gates.

<!! images !!>


### Sequential
In a sequential logic circuit, data moves through the circuit step-by-step and the output state of each step is determined by the previous state and the input signal. Because of this, sequential logic circuits are able to store a state and therefore has memory.  A clock is responsible for driving data to the next step by providing a steady stream of pulses. The building block of sequential logic is the flip-flop.

<!! images !!>

---

## Digital Logic / Boolean Logic
Modern computers are built upon the fundamental concept of digital, or boolean, logic. Based on this system of rules, engineers have been able to create immensely complex systems based on simple true/false questions.

1 and 0 are used in boolean logic to represent true and false. This can become confusing since 1 and 0 are also used to represent high and low voltages in electronic circuits. It can be hard to determine the type of logic convention: positive true or negative true logic.

Voltage states actually vary depending on the specific logic of the IC. In general, +5 V is considered high, while 0 V (ground) is considered low. But in some cases, a voltage anywhere from +2.4 to +5 can be considered high while a voltage from +0.8 to 0 V can be considered as low. Every IC can operate with an entirely unique set of ranges for their logic.

<!! images !!>

## Logic gates
Logic gates are the physical circuits that perform boolean logic and they are the building blocks of digital electronics. There are 6 types of logic gates that each performs a different logical operation: INVERT (NOT), AND, NAND, OR, NOR, exclusive OR (XOR), and exclusive NOR (XNOR) gates. 

The inverter logic gate, or the NOT gate, are not true gates. They don't actually make any decisions. Very simply, their output is inverted from the input; the output is 1 if the input is 0, and vise versa.

<!! images !!>

The 6 digital logic gates are represented by these symbols below with inputs on the left and outputs on the right. These gates can be combined in many ways to create complex logic systems. The inputs of gates can be connected together while outputs should not. Outputs should only be connected to other inputs, they can also be connected to multiple inputs.

<!! images !!>

---
References:

https://learn.sparkfun.com/tutorials/analog-vs-digital
https://learn.sparkfun.com/tutorials/digital-logic?_ga=2.85763097.1208191500.1566415199-1684579667.1531009928

