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
\\Code 
#include <stdio.h>

// Returns 1 if access is granted, 0 if denied
int checkAccess(int A, int B)
{
    if (A && B)
        return 1;
    else
        return 0;
}

int main()
{
    int A, B, ACCESS;
    printf("Digital Security Access System\n");
    printf("Boolean Expression: ACCESS = A . B\n\n");
    printf("A  B  ACCESS  Result\n");
    // Test all four input combinations
    for (A = 0; A <= 1; A++)
    {
    for (B = 0; B <= 1; B++)
        {
        ACCESS = checkAccess(A, B);
     if (ACCESS == 1)
                printf("%d  %d    %d     ACCESS GRANTED\n", A, B, ACCESS);
            else
                printf("%d  %d    %d     ACCESS DENIED\n", A, B, ACCESS);
  }
  }
 return 0;
}
\\ Comparison
The circuit and the C program gave the same result for all four inputs.

\\ Screenshots
![LED OFF]
![LED ON]
![Program output]
