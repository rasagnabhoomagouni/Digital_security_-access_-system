# Digital_security_-access_-system
Two-factor digital access control using AND logic, simulated in Tinkercad with a 74HC08 and verified with a C program.
He user is authorized (A) and the PIN is valid (B).
\\Boolean Expression
ACCESS = A AND B

\\ Truth Table
| A | B | ACCESS | Result  |
|---|---|--------|---------|
| 0 | 0 | 0      | Denied  |
| 0 | 1 | 0      | Denied  |
| 1 | 0 | 0      | Denied  |
| 1 | 1 | 1      | Granted |

\\ Components
74HC08 AND gate, 2 slide switches, LED, resistor, 5 V supply

\\ Observation
If either input is switched OFF, the output becomes 0 and the LED turns OFF.

\\ Comparison
The circuit and the C program gave the same result for all four inputs.

\\ Screenshots
![LED OFF]
![LED ON]
![Program output]
