**English** | [Tiếng Việt](01_combinational_logic.vi.md)
# Combinational logic

## assign vs always @(*)

- **What is combinational logic?** (in my own words)

  Combinational logic is a type of digital logic circuit whose output depends solely on the current combination of its inputs. Unlike sequential logic (such as flip-flops), it has no memory, no internal state, and does not require a clock signal to operate — whenever an input changes, the output updates after a brief propagation delay through the gates.

  **Key Characteristics**
  - **Stateless:** The same input values always produce the exact same output, regardless of what the inputs were previously.
  - **No clock required:** Outputs change continuously in response to input changes.
  - **Building blocks:** Built from basic logic gates (AND, OR, NOT, NAND, NOR, XOR, XNOR), multiplexers, adders, and decoders.

- **When do I use `assign`?**
- **When do I use `always @(*)`?**
- **`wire` vs `reg`: does `reg` always mean a register?**

```verilog
// my example: the same 2-to-1 mux written both ways
```

## Unintended latches

- **What is a latch, and why is it a problem?**
- **Which code creates one by accident?**
- **Two ways to prevent it:**

```verilog
// wrong version
```

```verilog
// fixed version
```

## Practice: mux, decoder, adder

### 2-to-1 and 4-to-1 mux
- Truth table:
- My code:
- Mistakes I made:

### 2-to-4 decoder
- Truth table:
- My code:
- Mistakes I made:

### Half adder, full adder, 4-bit adder
- Equations for sum and carry:
- My code:
- Mistakes I made:

## Questions I still have

-
