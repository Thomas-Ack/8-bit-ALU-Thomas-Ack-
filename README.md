# 8-Bit ALU in Logisim Evolution

This project is an 8-bit arithmetic logic unit (ALU) designed and
simulated in Logisim Evolution. The arithmetic, logic, and control
circuits were built from standard logic gates and organized into
reusable subcircuits.

The ALU is part of a larger system that uses ROMs to supply operands
and operation codes, a counter to sequence calculations, and RAM to
store the results. Binary-to-decimal conversion and seven-segment
display circuits make the current calculation visible.

## System Overview

![Annotated overview of the ALU, memory, and display circuits](AnnotatedMainCircuit.png)

The system has three main sections:

1. **Memory and addressing:** ROMs hold the operands, operation codes,
   and RAM write-enable values. A 5-bit counter steps through the
   addresses, and RAM stores the results.
2. **ALU:** An operation decoder selects an arithmetic or bitwise
   operation. A multiplexer selects the result from the arithmetic
   or logic unit.
3. **Display logic:** Binary-to-decimal conversion and seven-segment
   decoding circuits display the inputs, operation code, and result.

## Supported Operations

| Operation Code | Operation |
|---|---|
| 0 | Addition: A + B |
| 1 | Subtraction: A − B |
| 2 | Increment A |
| 3 | Increment B |
| 4 | Decrement A |
| 5 | Decrement B |
| 6 | Bitwise AND |
| 7 | Bitwise OR |

## ALU Design

The ALU is divided into an arithmetic unit and a logic unit. An
operation decoder takes the 3-bit operation code and activates the
corresponding operation. A final multiplexer selects the arithmetic
or logic result.

The arithmetic unit supports addition, subtraction, and incrementing
or decrementing either operand. The logic unit supports bitwise AND
and OR.

### 8-Bit Adder/Subtractor

![8-bit adder/subtractor built from eight one-bit full adders](AdderSubtractor.png)

The 8-bit adder/subtractor combines eight one-bit full adders. Each
adder handles one bit position and passes its carry-out to the next
stage.

XOR gates conditionally invert the B input for subtraction. The
carry input supplies the additional 1 needed to perform subtraction
using two's complement.

### One-Bit Full Adder

![Gate-level design of the one-bit full adder](FullAdder.png)

The one-bit full adder was built from standard logic gates. It takes
two input bits, A and B, along with a carry-in, and produces a sum
bit and carry-out. Eight instances are connected to form the 8-bit
adder/subtractor.

## Memory and Sequencing

The system uses separate ROMs to store input A, input B, the operation
code, and a RAM write-enable value for each address.

A 5-bit counter steps through the addresses. At each address, the
ROMs provide the inputs and operation code to the ALU. The resulting
8-bit value can then be written to the corresponding address in
output RAM.

The included ROM program contains 32 entries. After reaching the
last address, the counter wraps around and repeats the sequence.
The included write-enable ROM is set to enable a RAM write for each
of those entries.

## Display Logic

The current values of input A, input B, the operation code, and the
ALU result are shown on seven-segment displays.

The 8-bit inputs and result pass through binary-to-decimal conversion
circuits before being decoded for display. The displayed result comes
directly from the ALU output; results are also stored in RAM.

## Running the Simulation

1. Download the repository and open the `.circ` file in
   Logisim Evolution.
2. Open the `main` circuit.
3. Assert `CLR_Counter`, then release it to initialize the counter.
4. Enable clock ticks to step through the stored calculations.
5. Observe the inputs, operation code, and result on the displays.
   The output RAM stores enabled results at their corresponding
   addresses.

## Testing

Testing included:

- All input combinations of the one-bit full adder
- All eight operation codes in the operation decoder
- Additional arithmetic and bitwise logic test cases, including
  boundary values
- Counter operation through a complete cycle and rollover
- All 256 inputs to the binary-to-decimal converter
- All 32 calculations in the included ROM program, with their
  results checked in output RAM

## Design Notes

- Arithmetic results are limited to 8 bits and wrap around modulo
  256. For example, 255 + 1 produces 0, and 0 − 1 produces the
  8-bit value displayed as 255.
- The final ALU output does not expose carry or overflow flags.
- The ALU and supporting logic were built from standard logic gates.
  ROM, RAM, clock, and display components were provided by
  Logisim Evolution.
- This project was simulated in Logisim Evolution and was not
  implemented as a physical circuit.

## Skills Practiced

- Combinational and sequential logic design
- Full adders and two's-complement arithmetic
- Multiplexers and operation decoding
- JK flip-flops and counters
- ROM and RAM integration
- Binary-to-decimal conversion
- Circuit simulation and testing
