# FULL_ADDER_SUBTRACTOR

## Implementation-of-Full-Adder-and-Full-subtractor-circuit
## NAME: Mithun kumar V
## REG.NO:212225040236

**AIM:**

To design a Full Adder and Full Subtractor circuit and verify its truth table in Quartus using Verilog programming.

**Equipments Required:**

Hardware – PCs, Cyclone II , USB flasher

Software – Quartus prime

**Full Adder and Full Subtractor**

**Full Adder**

Full adder is a digital circuit used to calculate the sum of three binary bits. It consists of three inputs and two outputs. Two of the input variables, denoted by A and B, represent the two significant bits to be added. The third input, Cin, represents the carry from the previous lower significant position. Two outputs are necessary because the arithmetic sum of three binary digits ranges in value from 0 to 3, and binary 2 or 3 needs two digits. The two outputs are sum and carry.

Sum =A’B’Cin + A’BCin’ + ABCin + AB’Cin’ = A ⊕ B ⊕ Cin 

Carry = AB + ACin + BCin

![image](https://github.com/naavaneetha/FULL_ADDER_SUBTRACTOR/assets/154305477/0f30ba51-5ffb-4198-845f-18e054f675e7)

**Figure -1 FULL ADDER**

**Full Subtractor**

A full subtractor is a combinational circuit that performs subtraction involving three bits, namely minuend, subtrahend, and borrow-in . It accepts three inputs: minuend, subtrahend and a borrow bit and it produces two outputs: difference and borrow.

![image](https://github.com/naavaneetha/FULL_ADDER_SUBTRACTOR/assets/154305477/02b24f51-ab51-4304-9ad6-7b81ffc1ead5)

Diff = A ⊕ B ⊕ Bin 

Borrow out = A'Bin + A'B + BBin

**Truthtable**
## FULL ADDER:


![Full adder EXP 4 (3)](https://github.com/user-attachments/assets/a8fa1a11-bf57-449d-8e36-ddcef46bd61d)


## FULL SUBTRACTOR:


![Full subtractor EXP 4 (3)](https://github.com/user-attachments/assets/6f6e3352-31be-4fc8-97b3-76c39a9e097a)

**Procedure**


1) Type the program in Quartus software
2) Compile and run the program
3) Generate the RTL schematic and save the logic diagram
4) Create nodes for inputs and outputs to generate the timing diagram
5) For different inputs combinations generate the timing diagram

**Program:**
~~~
module expde4 (
    input a, b, cin,
    output sum, cout,
    output diff, bout
);

wire w1, w2, w3;

// Full Adder
assign w1 = a ^ b;
assign w2 = a & b;
assign w3 = w1 & cin;

assign sum = w1 ^ cin;
assign cout = w2 | w3;

// Full Subtractor
assign diff = a ^ b ^ cin;
assign bout = (~a & b) | (~(a ^ b) & cin);

endmodule
~~~

/* Program to design a half subtractor and full subtractor circuit and verify its truth table in quartus using Verilog programming. Developed by: RegisterNumber:
*/

**RTL Schematic**
<img width="1920" height="1080" alt="Screenshot 2026-11-22 124923" src="https://github.com/user-attachments/assets/9e010bd8-fc4d-42a1-8cba-444d9bc899fd" />


**Output Timing Waveform**
<img width="1920" height="1080" alt="Screenshot 2026-11-22 130554" src="https://github.com/user-attachments/assets/992d2526-0227-4b70-bede-8eb3dd4722b7" />


**Result:**

Thus the Full Adder and Full Subtractor circuits are designed and the truth tables is verified using Quartus software.



