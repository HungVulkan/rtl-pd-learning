[English](01_combinational_logic.md) | **Tiếng Việt**
# Mạch tổ hợp

## assign và always @(*)

- **Mạch tổ hợp là gì?** (viết theo cách hiểu của mình)

Mạch tổ hợp là loại mạch logic số mà phụ thuộc mà đầu ra chỉ phụ thuộc vào tổ hợp hiện tại của các đầu vào của nó. Không giống như mạch tuần tự (như flip-flops), nó không có bộ nhớ, không có trạng thái nội, và không yêu cầu tín hiệu clock để điều khiển - bất cứ khi nào đầu vào thay đổi, đầu ra sẽ cập nhật sau một khoảng trễ ngắn khi đi qua các cổng.

  **Những đặc điểm chính**
  - **Stateless:** Giá trị đầu vào giống nhau luôn luôn tạo ra chính xác cùng một đầu ra, bất kể trước đó đầu vào là gì.
  - **No clock required:** Đầu ra thay đổi liên tục theo sự thay đổi của đầu vào.
  - **Building blocks:** Tạo từ các cổng logic cơ bản (AND, OR, NOT, NAND, NOR, XOR, XNOR), multiplexers, adders, and decoders.

<br>

- **Khi nào dùng `assign`?**

Dùng `assign` (gán liên tục - continuous assignment) để mô tả **mạch tổ hợp đơn giản** bên ngoài các khối `always` và `initial`. Tín hiệu bên phía tay trái (LHS) bắt buộc phải là `wire`.

-**Dùng khi nào:** kết nối dây giữa các module, ghép bit, viết các biểu thức logic cơ bản, hoặc chọn tín hiệu đơn giản bằng toán tử điều kiện `?:`.
  - **Ưu điểm:** ngắn gọn, dễ đọc và sát với sơ đồ logic ở mức cổng (gate-level).

```verilog
wire y;
assign y = sel ? a : b; // MUX 2-to-1 đơn giản
```

<br>

- **Khi nào dùng `always @(*)`?**

Dùng `always @(*)` (khối lệnh tuần tự mô tả tổ hợp - *procedural combinational block*) cho **mạch tổ hợp phức tạp hơn** khi cần các câu lệnh điều khiển luồng. Tín hiệu ở vế trái (LHS) bắt buộc phải khai báo là `reg`.

- **Dùng khi:** cần dùng `if` / `else if` / `else`, `case`, hoặc vòng lặp `for` (ví dụ: bộ giải mã, ALU, MUX nhiều ngõ vào, hoặc logic tính trạng thái kế tiếp *next-state* trong FSM).
  - **Lưu ý thực hành tốt:**
    - Luôn dùng phép gán blocking (`=`) bên trong `always @(*)`.
    - Luôn phủ **mọi nhánh điều kiện** (có `else` / `default`) hoặc gán một giá trị mặc định ngay đầu khối để tránh tổng hợp nhầm ra **latch** ngoài ý muốn.

  ```verilog
  reg [3:0] y;
  always @(*) begin
      case (sel)
          2'b00:   y = a;
          2'b01:   y = b;
          default: y = 4'b0000; // Tránh suy luận ra latch
      endcase
  end
  ```

<br>

- **`wire` vs `reg`: `reg` có luôn là thanh ghi (register) không?**

  | Đặc điểm | `wire` | `reg` |
  | :--- | :--- | :--- |
  | **Bản chất** | Đường dây kết nối vật lý (net) | Biến lưu giữ giá trị trong lúc mô phỏng |
  | **Nơi được gán giá trị** | Vế trái của `assign`, hoặc ngõ ra của module con / cổng logic | Vế trái bên trong khối `always` hoặc `initial` |
  | **Tự giữ giá trị khi không được gán?** | Không (phải luôn có nguồn lái liên tục) | Có (giữ giá trị trước đó cho đến khi được gán lại) |

  **`reg` không phải lúc nào cũng tổng hợp ra thanh ghi (Flip-Flop).**

  Trong Verilog, `reg` chỉ là **quy tắc cú pháp** cho các biến được gán bên trong khối `always` hoặc `initial`. Phần cứng thực tế sau khi tổng hợp (synthesis) phụ thuộc vào **danh sách nhạy (sensitivity list)** và cách viết code:

  - **`always @(posedge clk)`** → tổng hợp ra **Flip-Flop (thanh ghi)**.
  - **`always @(*)`** (phủ đủ tất cả các nhánh) → tổng hợp ra **mạch tổ hợp thuần túy** (cổng logic / MUX, không có Flip-Flop).
  - **`always @(*)`** (thiếu `else` / `default`) → tổng hợp ra **Latch** (thường là lỗi ngoài ý muốn trong RTL đồng bộ).

  *(Mẹo: Trong SystemVerilog, `logic` thay thế cho cả `reg` và `wire`, đi kèm `always_comb` và `always_ff`, để tránh sự nhầm lẫn này.)*

<br>

### Ví dụ: Cùng một bộ MUX 2-to-1 viết theo 2 cách

**1. Dùng `assign` (gán liên tục với `wire`)**

```verilog
module mux2to1_assign (
    input  wire a,
    input  wire b,
    input  wire sel,
    output wire y
);
    assign y = sel ? b : a;
endmodule
```

**2. Dùng `always @(*)` (khối lệnh tuần tự với `reg`)**

```verilog
module mux2to1_always (
    input  wire a,
    input  wire b,
    input  wire sel,
    output reg  y
);
    always @(*) begin
        if (sel)
            y = b;
        else
            y = a;
    end
endmodule
```

<br>

## Latch ngoài ý muốn

- **Latch là gì, vì sao nó gây vấn đề?**

**Latch** là 1 phần tử lưu trữ **nhạy theo mức** (**level-sensitive**): trong khi điều kiện bật của nó ở mức tích cực, ngõ ra thay đổi liên tục theo ngõ vào (mở trong suốt); ngược lại, nó sẽ giữ nguyên giá trị cũ.

  Trong thiết kế RTL đồng bộ, 1 latch xuất hiện *ngoài ý muốn* (unintended, *inferred latch*) thường là 1 lỗi và gây ra nhiều vấn đề khi synthesis và PD:
  - **Phân tích timing (STA) khó hơn:** Khác với Filp-Flop kích hoạt theo cạnh mức, latch có khoảng mở trong suốt và cơ chế *time borrowing*, làm cho phân tích Setup/Hold phức tạp hơn nhiều.
  - **Gây khó cho CTS và DFT:** Khó cân bằng xung (clock skew/pulsw width) khi dựng cây clock (Clock Tree Synthesis) và khó chèn chuỗi quét (*Scan Chains*) khi kiểm tra lỗi sản xuất (DFT).
  - **Truyền xung nhiễu (glitch):** Bất kỳ nhiễu tổ hợp nào cũng có thể lọt vào thẳng qua ngõ ra khi latch đang ở trạng thái mở.

<br>

- **Viết code thế nào thì vô tình sinh ra latch?**

Trong khối `always @(*)`, nếu 1 tín hiệu **không được gán 1 giá trị ở tất cả các nhánh điều kiện** (*possible execution path*) (VD: có `if` nhưng thiếu `else`, hoặc lệnh `case` liệt kê thiếu trường hợp và không có 'default`), công cụ synthesis sẽ hiểu rằng tín hiệu đó phải *nhớ giá trị cũ* - từ đó tự động tạo ra latch.

<br>

- **Hai cách để ngăn chặn latch:**

  1. **Gán giá trị mặc định ngay đầu khối** `always @(*)` trước mọi câu lệnh `if` hoặc `case`.
  2. **Bao phủ tất cả các nhánh điều kiện** (*branch explicitly*) bằng cách luôn thêm `else` cho `if` và `default` cho `case`.

```verilog
// bản sai - vô tình tạo ra latch cho `y` khi `sel == 0`
module mux_latch_bad (
     input wire a,
     input wire sel,
     output reg y
);
     always @(*) begin
         if (sel)
            y = a;
         // Thiếu `else`: `y` phải giữ giá trị cũ khi `sel == 0` -> LATCH!
     end
endmodule
```

```verilog
// bản đã sửa - mạch tổ hợp logic thuần túy (không có latch)
module mux_latch_fixed (
    input wire a,
    input wire sel,
    output reg y
);
    alway @(*) begin
    y = 1'b0; // Cách 1: gán giá trị mặc định ở đầu khối
    if (sel)
        y = a;
    else
        y = 1'b0; // Cách 2: viết tường minh nhánh nhánh 'else' (phủ đủ các nhánh)
    end
endmodule
```

## Thực hành: mux, decoder, adder

### Mux 2-1 và 4-1
- Bảng chân trị:
- Code của mình:
- Lỗi mình đã mắc:

### Decoder 2-4
- Bảng chân trị:
- Code của mình:
- Lỗi mình đã mắc:

### Half adder, full adder, bộ cộng 4 bit
- Phương trình của sum và carry:
- Code của mình:
- Lỗi mình đã mắc:

## Câu hỏi còn thắc mắc

-
