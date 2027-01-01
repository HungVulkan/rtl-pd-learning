**English** | [Tiếng Việt](01_combinational_logic.vi.md)
# Combinational logic

## assign vs always @(*)

- **What is combinational logic?** (in my own words)

  Combinational logic is a type of digital logic circuit whose output depends solely on the current combination of its inputs. Unlike sequential logic (such as flip-flops), it has no memory, no internal state, and does not require a clock signal to operate - whenever an input changes, the output updates after a brief propagation delay through the gates.

  **Key Characteristics**
  - **Stateless:** The same input values always produce the exact same output, regardless of what the inputs were previously.
  - **No clock required:** Outputs change continuously in response to input changes.
  - **Building blocks:** Built from basic logic gates (AND, OR, NOT, NAND, NOR, XOR, XNOR), multiplexers, adders, and decoders.

<br>

- **When do I use `assign`?**

Use `assign` (continuous assignment) to describe **simple combinational logic** outside of `always` or `initial` blocks. The signal on the left-hand side (LHS) must be a `wire`.

  - **Use when:** connecting wires between modules, concatenating bits, writing basic logic expressions, or implementing simple selection with the ternary operator `?:`.
  - **Advantage:** concise, readable, and maps closely to gate-level logic.

  ```verilog
  wire y;
  assign y = sel ? a : b; // Simple 2-to-1 MUX
  ```

<br>

- **When do I use `always @(*)`?**

Use `always @(*)` (procedural combinational block) for **more complex combinational logic** that requires control-flow statements. The signal on the left-hand side (LHS) must be declared as `reg`.

  - **Use when:** you need `if` / `else if` / `else`, `case`, or `for` loops (e.g., decoders, ALUs, wide MUXes, or next-state logic in an FSM).
  - **Best practices:**
    - Always use blocking assignments (`=`) inside `always @(*)`.
    - Always cover **every branch** (include `else` / `default`) or assign a default value at the top of the block to prevent inferring unintended **latches**.

  ```verilog
  reg [3:0] y;
  always @(*) begin
      case (sel)
          2'b00:   y = a;
          2'b01:   y = b;
          default: y = 4'b0000; // Prevents latch inference
      endcase
  end
  ```

<br>

- **`wire` vs `reg`: does `reg` always mean a register?**

  | Feature | `wire` | `reg` |
  | :--- | :--- | :--- |
  | **Nature** | Physical connection (net) | Variable that holds a value during simulation |
  | **Where it is driven** | LHS of `assign`, or output of a submodule / gate | LHS inside an `always` or `initial` block |
  | **Holds value when unassigned?** | No (must always be continuously driven) | Yes (retains its previous value until reassigned) |

  **Short answer: NO - `reg` does not always synthesize to a register (Flip-Flop).**

  In Verilog, `reg` is only a **syntax rule** for variables assigned inside `always` or `initial` blocks. The actual synthesized hardware depends on the **sensitivity list** and coding style:

  - **`always @(posedge clk)`** → synthesizes to a **Flip-Flop (register)**.
  - **`always @(*)`** (all branches covered) → synthesizes to **pure combinational logic** (gates / MUXes, no Flip-Flops).
  - **`always @(*)`** (missing `else` / `default`) → synthesizes to a **Latch** (usually an unintended bug in synchronous RTL).

  *(Tip: In SystemVerilog, `logic` replaces both `reg` and `wire`, paired with `always_comb` and `always_ff`, to avoid this confusion.)*

<br>

### My Example: the same 2-to-1 mux written both ways

**1. Using `assign` (continuous assignment with `wire`)**

```verilog
module mux2to1_assign (
    input wire a,
    input wire b,
    input wire sel,
    output wire y
);
assign y = sel ? b : a;
endmodule
```

**2. Using `always @(*)` (procedural block with `reg`)**

```verilog
module mux2to1_always (
    input wire a,
    input wire b,
    input sel,
    output reg y
);
    always @(*) beign
        if (sel)
            y = b;
        else
            y = a;
        end
endmodule
```

<br>

## Unintended latches

- **What is a latch, and why is it a problem?**

  A **latch** is a **level-sensitive** storage element: while its enable condition is active, the output transparently follows the input; otherwise, it holds its previous value.

  In synchronous RTL design, an *unintended* (inferred) latch is usually a bug and causes several issues in synthesis and Physical Design:
  - **Harder timing analysis (STA):** Unlike edge-triggered Flip-Flops, latches have a transparent window and allow *time borrowing*, making Setup/Hold analysis much more complex.
  - **CTS & DFT headaches:** They are harder to balance in Clock Tree Synthesis (clock skew/pulse width) and difficult to integrate into Scan Chains for manufacturing tests (DFT).
  - **Glitch propagation:** Any combinational glitch arriving while the latch is open can pass straight through to the output.

<br>

- **Which code creates one by accident?**

  Inside an `always @(*)` block, if a signal is **not assigned a value on every possible execution path** (for example, an `if` without an `else`, or a `case` statement missing some cases and without a `default`), the synthesis tool assumes the signal must *remember its previous value* - so it infers a latch.

<br>

- **Two ways to prevent it:**

  1. **Assign a default value at the top** of the `always @(*)` block before any `if` or `case` statements.
  2. **Cover every branch explicitly** by always including an `else` for every `if` and a `default` for every `case`.

```verilog
// wrong version - infers a latch for `y` when `sel == 0`
module mux_latch_bad (
    input  wire a,
    input  wire sel,
    output reg  y
);
    always @(*) begin
        if (sel)
            y = a;
        // Missing `else`: `y` must hold its old value when `sel == 0` -> LATCH!
    end
endmodule
```

```verilog
// fixed version - pure combinational logic (no latch)
module mux_latch_fixed (
    input  wire a,
    input  wire sel,
    output reg  y
);
    always @(*) begin
        y = 1'b0;   // Way 1: default assignment at the top
        if (sel)
            y = a;
        else
            y = 1'b0; // Way 2: explicit `else` branch (covers all paths)
    end
endmodule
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
