# Lab 05 - Combinatorial Logic

In this lab, you’ve learned real world applications of digital logic, as well
as how to assemble your own Verilog modules. In addition, you’ve learned how
the constraints file maps your inputs and outputs to real pins on the FPGA.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Lab Questions

### 1 - Explain the role of the Top Level file.
The top level file assigns the switches and the LEDs to the inputs and the outputs of our boolean equations.

### 2 - Explain the function of the Constraints file.
The constraints file controls what switches and leds are available to use on the board.

### 3 - Was the selection of Minterm and Maxterm correct for each circuit? What would you have chosen?
Yes they were both correct. As for circuit A, we discovered that the minterm and the maxterm resulted in the same equation,
A & !D. As for circuit B, it appears as though there would be the same amount of groups for minterms as maxterms, thus the resulting
equations will have the same amount of terms.

