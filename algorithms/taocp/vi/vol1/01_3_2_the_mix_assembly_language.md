<!-- [Vol. 1 | Book Page 144 | PDF Page 160] -->

### 1.3.2. Hợp ngữ MIX

Một ngôn ngữ ký hiệu được sử dụng để giúp các chương trình `MIX` dễ đọc và dễ viết hơn rất nhiều, đồng thời giúp lập trình viên không phải bận tâm đến những chi tiết ghi chép tỉ mỉ vốn thường dẫn đến các lỗi không đáng có. Ngôn ngữ này, `MIXAL` ("`MIX` Assembly Language" — Hợp ngữ `MIX`), là một phần mở rộng của ký hiệu được dùng cho các lệnh trong mục trước. Các tính năng chính của nó là việc sử dụng tùy chọn các tên chữ cái để đại diện cho các con số, và một trường vị trí để gắn tên với các ô nhớ.

<!-- [Vol. 1 | Book Page 145 | PDF Page 161] -->

Ta có thể dễ dàng nắm bắt `MIXAL` nếu trước hết xét một ví dụ đơn giản. Đoạn mã sau đây là một phần của một chương trình lớn hơn; nó là một chương trình con nhằm tìm giá trị lớn nhất của $n$ phần tử $X[1], \dots, X[n]$, theo Thuật toán 1.2.10M.

**Chương trình M** (*Tìm giá trị lớn nhất*). Phân bổ thanh ghi: $\text{rA} \equiv m$, $\text{rI1} \equiv n$, $\text{rI2} \equiv j$, $\text{rI3} \equiv k$, $X[i] \equiv \texttt{CONTENTS(X} + i\texttt{)}$.

$$\begin{array}{r|c|c|c|c|c|clllcl}
\multicolumn{6}{c}{\text{Lệnh đã hợp dịch}} & \text{Dòng} & \texttt{LOC} & \texttt{OP} & \texttt{ADDRESS} & \text{Số lần} & \multicolumn{1}{c}{\text{Ghi chú}} \\[2pt]
\multicolumn{6}{c}{} & \mathit{01} & \texttt{X} & \texttt{EQU} & \texttt{1000} & & \\
\multicolumn{6}{c}{} & \mathit{02} & & \texttt{ORIG} & \texttt{3000} & & \\
\cline{2-6}
\texttt{3000:} & \texttt{+} & \texttt{3009} & \texttt{0} & \texttt{2} & \texttt{32} & \mathit{03} & \texttt{MAXIMUM} & \texttt{STJ} & \texttt{EXIT} & 1 & \text{Liên kết chương trình con} \\
\cline{2-6}
\texttt{3001:} & \texttt{+} & \texttt{0} & \texttt{1} & \texttt{2} & \texttt{51} & \mathit{04} & \texttt{INIT} & \texttt{ENT3} & \texttt{0,1} & 1 & \underline{\text{M1. Khởi tạo.}}\ k \leftarrow n. \\
\cline{2-6}
\texttt{3002:} & \texttt{+} & \texttt{3005} & \texttt{0} & \texttt{0} & \texttt{39} & \mathit{05} & & \texttt{JMP} & \texttt{CHANGEM} & 1 & j \leftarrow n,\ m \leftarrow X[n],\ k \leftarrow n - 1. \\
\cline{2-6}
\texttt{3003:} & \texttt{+} & \texttt{1000} & \texttt{3} & \texttt{5} & \texttt{56} & \mathit{06} & \texttt{LOOP} & \texttt{CMPA} & \texttt{X,3} & n - 1 & \underline{\text{M3. So sánh.}} \\
\cline{2-6}
\texttt{3004:} & \texttt{+} & \texttt{3007} & \texttt{0} & \texttt{7} & \texttt{39} & \mathit{07} & & \texttt{JGE} & \texttt{*+3} & n - 1 & \text{Tới M5 nếu } m \ge X[k]. \\
\cline{2-6}
\texttt{3005:} & \texttt{+} & \texttt{0} & \texttt{3} & \texttt{2} & \texttt{50} & \mathit{08} & \texttt{CHANGEM} & \texttt{ENT2} & \texttt{0,3} & A + 1 & \underline{\text{M4. Đổi $m$.}}\ j \leftarrow k. \\
\cline{2-6}
\texttt{3006:} & \texttt{+} & \texttt{1000} & \texttt{3} & \texttt{5} & \texttt{08} & \mathit{09} & & \texttt{LDA} & \texttt{X,3} & A + 1 & m \leftarrow X[k]. \\
\cline{2-6}
\texttt{3007:} & \texttt{+} & \texttt{1} & \texttt{0} & \texttt{1} & \texttt{51} & \mathit{10} & & \texttt{DEC3} & \texttt{1} & n & \underline{\text{M5. Giảm $k$.}} \\
\cline{2-6}
\texttt{3008:} & \texttt{+} & \texttt{3003} & \texttt{0} & \texttt{2} & \texttt{43} & \mathit{11} & & \texttt{J3P} & \texttt{LOOP} & n & \underline{\text{M2. Đã thử hết?}}\ \text{Tới M3 nếu } k > 0. \\
\cline{2-6}
\texttt{3009:} & \texttt{+} & \texttt{3009} & \texttt{0} & \texttt{0} & \texttt{39} & \mathit{12} & \texttt{EXIT} & \texttt{JMP} & \texttt{*} & 1 & \text{Trở về chương trình chính.} \quad \blacksquare \\
\cline{2-6}
\end{array}$$

Chương trình này đồng thời là ví dụ minh họa cho nhiều điều:

- a) Các cột có tiêu đề "`LOC OP ADDRESS`" là phần đáng quan tâm nhất; chúng chứa một chương trình viết bằng ngôn ngữ máy ký hiệu `MIXAL`, và chúng ta sẽ giải thích chi tiết chương trình này ở bên dưới.
- b) Cột có tiêu đề "Lệnh đã hợp dịch" ("Assembled instructions") hiển thị ngôn ngữ máy dạng số thực tế tương ứng với chương trình `MIXAL`. `MIXAL` được thiết kế sao cho mọi chương trình `MIXAL` đều có thể dễ dàng được dịch sang ngôn ngữ máy dạng số; việc dịch này thường được thực hiện bởi một chương trình máy tính khác gọi là *chương trình hợp dịch* (*assembly program*) hay *trình hợp dịch* (*assembler*). Nhờ vậy, lập trình viên có thể thực hiện toàn bộ việc lập trình ngôn ngữ máy bằng `MIXAL` mà không bao giờ phải mất công tự tính toán các mã số tương đương bằng tay. Hầu hết mọi chương trình `MIX` trong bộ sách này đều được viết bằng `MIXAL`.
- c) Cột có tiêu đề "Dòng" ("Line no.") không phải là một phần thiết yếu của chương trình `MIXAL`; nó chỉ được đưa thêm vào các ví dụ `MIXAL` trong sách này để chúng ta có thể dễ dàng tham chiếu tới các phần của chương trình.
- d) Cột có tiêu đề "Ghi chú" ("Remarks") cung cấp thông tin giải thích về chương trình, và được tham chiếu chéo với các bước của Thuật toán 1.2.10M. Độc giả nên đối chiếu thuật toán đó (trang 96) với chương trình ở trên. Lưu ý rằng một chút "quyền tự do của lập trình viên" đã được áp dụng trong quá trình chuyển sang mã `MIX`; chẳng hạn, bước M2 đã được đẩy xuống cuối cùng. Phần "phân bổ thanh ghi" nêu ở đầu Chương trình M chỉ ra những thành phần nào của `MIX` tương ứng với các biến trong thuật toán.
- e) Cột có tiêu đề "Số lần" ("Times") sẽ mang lại nhiều thông tin bổ ích trong nhiều chương trình `MIX` mà chúng ta sẽ nghiên cứu trong sách này; nó biểu thị *hồ sơ thực thi* (*profile*), tức là số lần lệnh trên dòng đó sẽ được thực thi trong suốt quá trình chạy chương trình. Do đó,

<!-- [Vol. 1 | Book Page 146 | PDF Page 162] -->

dòng 06 sẽ được thực hiện $n - 1$ lần, v.v. Từ thông tin này, ta có thể xác định được khoảng thời gian cần thiết để thực hiện chương trình con; đó là $(5 + 5n + 3A)u$, trong đó $A$ là đại lượng đã được phân tích kỹ lưỡng ở Mục 1.2.10.

Bây giờ chúng ta hãy thảo luận phần `MIXAL` của Chương trình M. Dòng 01,

$$\texttt{X EQU 1000}\,,$$

nói rằng ký hiệu `X` sẽ *tương đương* với số $1000$. Hiệu lực của việc này có thể thấy ở dòng 06, nơi dạng số tương đương của lệnh "`CMPA X,3`" xuất hiện là

$$\begin{array}{|c|c|c|c|c|}
\hline
\texttt{+} & \texttt{1000} & \texttt{3} & \texttt{5} & \texttt{56} \\
\hline
\end{array}\,,$$

tức là "`CMPA 1000,3`".

Dòng 02 nói rằng vị trí ô nhớ cho các dòng kế tiếp cần được chọn tuần tự, bắt đầu từ $3000$. Do đó ký hiệu `MAXIMUM` xuất hiện trong trường `LOC` của dòng 03 trở nên tương đương với số $3000$, `INIT` tương đương với $3001$, `LOOP` tương đương với $3003$, v.v.

Trên các dòng từ 03 đến 12, trường `OP` chứa tên ký hiệu của các lệnh `MIX`: `STJ`, `ENT3`, v.v. Nhưng các tên ký hiệu `EQU` và `ORIG` xuất hiện trong cột `OP` của dòng 01 và 02 lại hơi khác một chút; `EQU` và `ORIG` được gọi là các *giả lệnh* (*pseudo-operations*), bởi vì chúng là các toán tử của `MIXAL` chứ không phải của `MIX`. Các giả lệnh cung cấp thông tin đặc biệt về một chương trình ký hiệu, mà bản thân chúng không phải là các lệnh của chương trình đó. Vì vậy dòng

$$\texttt{X EQU 1000}$$

chỉ nói *về* Chương trình M, chứ không có nghĩa là có biến nào đó sẽ được gán bằng $1000$ khi chương trình chạy. Lưu ý rằng không có lệnh máy nào được hợp dịch ra cho dòng 01 và 02.

Dòng 03 là một lệnh "lưu J" ("store J") dùng để lưu nội dung của thanh ghi J vào trường `(0:2)` của ô nhớ `EXIT`. Nói cách khác, nó lưu rJ vào phần địa chỉ của lệnh nằm ở dòng 12.

Như đã đề cập trước đó, Chương trình M được dự định là một phần của một chương trình lớn hơn; ở một nơi khác, dãy lệnh

$$\begin{array}{ll}
\texttt{ENT1} & \texttt{100} \\
\texttt{JMP} & \texttt{MAXIMUM} \\
\texttt{STA} & \texttt{MAX}
\end{array}$$

chẳng hạn sẽ nhảy tới Chương trình M với $n$ được đặt bằng $100$. Chương trình M khi đó sẽ tìm phần tử lớn nhất trong các phần tử $X[1], \dots, X[100]$ và sẽ quay trở về lệnh "`STA MAX`" với giá trị lớn nhất nằm trong rA cùng vị trí của nó, $j$, nằm trong rI2. (Xem bài tập 3.)

Dòng 05 nhảy luồng điều khiển tới dòng 08. Các dòng 04, 05, 06 không cần giải thích gì thêm. Dòng 07 giới thiệu một ký hiệu mới: Dấu hoa thị (đọc là "chính nó" — "self") chỉ vị trí ô nhớ của chính dòng mà trên đó nó xuất hiện; do đó "`*+3`" ("chính nó cộng ba") chỉ vị trí cách dòng hiện tại ba ô nhớ về phía sau. Vì dòng 07 là một lệnh tương ứng với ô nhớ $3004$, nên "`*+3`" xuất hiện ở đó chỉ ô nhớ $3007$.

Phần còn lại của mã ký hiệu đã tự giải thích. Lưu ý sự xuất hiện một lần nữa của dấu hoa thị ở dòng 12 (xem bài tập 2).

<!-- [Vol. 1 | Book Page 147 | PDF Page 163] -->

Ví dụ tiếp theo của chúng ta giới thiệu thêm một vài tính năng nữa của hợp ngữ. Mục tiêu là tính toán và in ra một bảng gồm $500$ số nguyên tố đầu tiên, với $10$ cột, mỗi cột $50$ số. Bảng này cần xuất hiện trên máy in dòng như sau:

```text
FIRST FIVE HUNDRED PRIMES
      0002 0233 0547 0877 1229 1597 1993 2371 2749 3187
      0003 0239 0557 0881 1231 1601 1997 2377 2753 3191
      0005 0241 0563 0883 1237 1607 1999 2381 2767 3203
      0007 0251 0569 0887 1249 1609 2003 2383 2777 3209
      0011 0257 0571 0907 1259 1613 2011 2389 2789 3217
        ⋮                                             ⋮
      0229 0541 0863 1223 1583 1987 2357 2741 3181 3571
```

Chúng ta sẽ sử dụng phương pháp sau đây.

**Thuật toán P** (*In bảng 500 số nguyên tố*). Thuật toán này có hai phần tách biệt: Các bước P1–P8 chuẩn bị một bảng nội bộ gồm $500$ số nguyên tố, và các bước P9–P11 in kết quả theo định dạng được chỉ ra ở trên. Phần sau của chương trình sử dụng hai "vùng đệm" ("buffers"), trong đó các hình ảnh dòng được tạo lập; trong khi một vùng đệm đang được in ra, thì vùng đệm kia được điền dữ liệu.

- **P1.** [Bắt đầu bảng.] Đặt $\texttt{PRIME[1]} \leftarrow 2$, $\texttt{N} \leftarrow 3$, $\texttt{J} \leftarrow 1$. (Trong chương trình này, `N` chạy qua các số lẻ là ứng cử viên cho số nguyên tố; `J` theo dõi xem đã tìm được bao nhiêu số nguyên tố cho đến lúc này.)
- **P2.** [`N` là số nguyên tố.] Đặt $\texttt{J} \leftarrow \texttt{J} + 1$, $\texttt{PRIME[J]} \leftarrow \texttt{N}$.
- **P3.** [Đã tìm đủ 500 số?] Nếu $\texttt{J} = 500$, chuyển sang bước P9.
- **P4.** [Tăng `N`.] Đặt $\texttt{N} \leftarrow \texttt{N} + 2$.
- **P5.** [$\texttt{K} \leftarrow 2$.] Đặt $\texttt{K} \leftarrow 2$. ($\texttt{PRIME[K]}$ sẽ chạy qua các ước số nguyên tố khả dĩ của `N`.)
- **P6.** [$\texttt{PRIME[K]}\backslash\texttt{N}$?] Chia `N` cho $\texttt{PRIME[K]}$; gọi `Q` là thương số và `R` là số dư. Nếu $\texttt{R} = 0$ (suy ra `N` không phải là số nguyên tố), chuyển sang P4.
- **P7.** [$\texttt{PRIME[K]}$ đã lớn?] Nếu $\texttt{Q} \le \texttt{PRIME[K]}$, chuyển sang P2. (Trong trường hợp đó, `N` bắt buộc phải là số nguyên tố; phép chứng minh sự kiện này khá thú vị và hơi khác thường một chút — xem bài tập 6.)
- **P8.** [Tăng `K`.] Tăng `K` thêm $1$, và quay lại P6.
- **P9.** [In tiêu đề.] Bây giờ chúng ta đã sẵn sàng in bảng. Đẩy giấy máy in sang trang tiếp theo. Đặt $\texttt{BUFFER[0]}$ thành dòng tiêu đề và in dòng này ra. Đặt $\texttt{B} \leftarrow 1$, $\texttt{M} \leftarrow 1$.
- **P10.** [Thiết lập dòng.] Đưa $\texttt{PRIME[M]}$, $\texttt{PRIME[50} + \texttt{M]}$, $\dots$, $\texttt{PRIME[450} + \texttt{M]}$ vào $\texttt{BUFFER[B]}$ theo đúng định dạng.
- **P11.** [In dòng.] In $\texttt{BUFFER[B]}$; đặt $\texttt{B} \leftarrow 1 - \texttt{B}$ (qua đó chuyển đổi sang vùng đệm kia); và tăng `M` thêm $1$. Nếu $\texttt{M} \le 50$, quay lại P10; nếu không thuật toán kết thúc. $\blacksquare$

<!-- [Vol. 1 | Book Page 148 | PDF Page 164] -->

![Hình 14. Thuật toán P.](../../assets/vol1/fig_01_14_algorithm_p.png)

**Chương trình P** (*In bảng 500 số nguyên tố*). Chương trình này được cố tình viết theo cách hơi rườm rà một chút nhằm minh họa hầu hết các tính năng của `MIXAL` chỉ trong một chương trình duy nhất. $\text{rI1} \equiv \texttt{J} - 500$; $\text{rI2} \equiv \texttt{N}$; $\text{rI3} \equiv \texttt{K}$; $\text{rI4}$ biểu thị `B`; $\text{rI5}$ là `M` cộng với các bội số của $50$.

$$\begin{array}{cllll}
\mathit{01} & \texttt{*} & \multicolumn{3}{l}{\texttt{EXAMPLE PROGRAM ... TABLE OF PRIMES}} \\
\mathit{02} & \texttt{*} & & & \\
\mathit{03} & \texttt{L} & \texttt{EQU} & \texttt{500} & \text{Số lượng số nguyên tố cần tìm} \\
\mathit{04} & \texttt{PRINTER} & \texttt{EQU} & \texttt{18} & \text{Số hiệu thiết bị của máy in dòng} \\
\mathit{05} & \texttt{PRIME} & \texttt{EQU} & \texttt{-1} & \text{Vùng nhớ cho bảng các số nguyên tố} \\
\mathit{06} & \texttt{BUF0} & \texttt{EQU} & \texttt{2000} & \text{Vùng nhớ cho } \texttt{BUFFER[0]} \\
\mathit{07} & \texttt{BUF1} & \texttt{EQU} & \texttt{BUF0+25} & \text{Vùng nhớ cho } \texttt{BUFFER[1]} \\
\mathit{08} & & \texttt{ORIG} & \texttt{3000} & \\
\mathit{09} & \texttt{START} & \texttt{IOC} & \texttt{0(PRINTER)} & \text{Chuyển sang trang mới.} \\
\mathit{10} & & \texttt{LD1} & \texttt{=1-L=} & \underline{\text{P1. Bắt đầu bảng.}}\ \texttt{J} \leftarrow 1. \\
\mathit{11} & & \texttt{LD2} & \texttt{=3=} & \quad \texttt{N} \leftarrow 3. \\
\mathit{12} & \texttt{2H} & \texttt{INC1} & \texttt{1} & \underline{\text{P2. }\texttt{N}\text{ là số nguyên tố.}}\ \texttt{J} \leftarrow \texttt{J} + 1. \\
\mathit{13} & & \texttt{ST2} & \texttt{PRIME+L,1} & \quad \texttt{PRIME[J]} \leftarrow \texttt{N}. \\
\mathit{14} & & \texttt{J1Z} & \texttt{2F} & \underline{\text{P3. Đã tìm đủ 500 số?}} \\
\mathit{15} & \texttt{4H} & \texttt{INC2} & \texttt{2} & \underline{\text{P4. Tăng }\texttt{N}\text{.}} \\
\mathit{16} & & \texttt{ENT3} & \texttt{2} & \underline{\text{P5. }\texttt{K} \leftarrow 2\text{.}} \\
\mathit{17} & \texttt{6H} & \texttt{ENTA} & \texttt{0} & \underline{\text{P6. }\texttt{PRIME[K]}\backslash\texttt{N}\text{?}} \\
\mathit{18} & & \texttt{ENTX} & \texttt{0,2} & \quad \text{rAX} \leftarrow \texttt{N}. \\
\mathit{19} & & \texttt{DIV} & \texttt{PRIME,3} & \quad \text{rA} \leftarrow \texttt{Q},\ \text{rX} \leftarrow \texttt{R}. \\
\mathit{20} & & \texttt{JXZ} & \texttt{4B} & \quad \text{Tới P4 nếu } \texttt{R} = 0. \\
\mathit{21} & & \texttt{CMPA} & \texttt{PRIME,3} & \underline{\text{P7. }\texttt{PRIME[K]}\text{ đã lớn?}} \\
\mathit{22} & & \texttt{INC3} & \texttt{1} & \underline{\text{P8. Tăng }\texttt{K}\text{.}} \\
\mathit{23} & & \texttt{JG} & \texttt{6B} & \quad \text{Tới P6 nếu } \texttt{Q} > \texttt{PRIME[K]}. \\
\mathit{24} & & \texttt{JMP} & \texttt{2B} & \quad \text{Nếu không thì } \texttt{N} \text{ là số nguyên tố.}
\end{array}$$

<!-- [Vol. 1 | Book Page 149 | PDF Page 165] -->

$$\begin{array}{cllll}
\mathit{25} & \texttt{2H} & \texttt{OUT} & \texttt{TITLE(PRINTER)} & \underline{\text{P9. In tiêu đề.}} \\
\mathit{26} & & \texttt{ENT4} & \texttt{BUF1+10} & \quad \text{Đặt } \texttt{B} \leftarrow 1. \\
\mathit{27} & & \texttt{ENT5} & \texttt{-50} & \quad \text{Đặt } \texttt{M} \leftarrow 0. \\
\mathit{28} & \texttt{2H} & \texttt{INC5} & \texttt{L+1} & \quad \text{Tăng } \texttt{M}. \\
\mathit{29} & \texttt{4H} & \texttt{LDA} & \texttt{PRIME,5} & \underline{\text{P10. Thiết lập dòng.}}\ \text{(Từ phải sang trái)} \\
\mathit{30} & & \texttt{CHAR} & & \quad \text{Đổi } \texttt{PRIME[M]} \text{ sang hệ thập phân.} \\
\mathit{31} & & \texttt{STX} & \texttt{0,4(1:4)} & \\
\mathit{32} & & \texttt{DEC4} & \texttt{1} & \\
\mathit{33} & & \texttt{DEC5} & \texttt{50} & \quad \text{(rI5 giảm đi 50 mỗi lần cho đến khi} \\
\mathit{34} & & \texttt{J5P} & \texttt{4B} & \quad \quad \text{nó trở thành không dương)} \\
\mathit{35} & & \texttt{OUT} & \texttt{0,4(PRINTER)} & \underline{\text{P11. In dòng.}} \\
\mathit{36} & & \texttt{LD4} & \texttt{24,4} & \quad \text{Chuyển đổi vùng đệm.} \\
\mathit{37} & & \texttt{J5N} & \texttt{2B} & \quad \text{Nếu } \text{rI5} = 0\text{, ta đã hoàn tất.} \\
\mathit{38} & & \texttt{HLT} & & \\
\mathit{39} & \texttt{*} & \multicolumn{3}{l}{\texttt{INITIAL CONTENTS OF TABLES AND BUFFERS}} \\
\mathit{40} & & \texttt{ORIG} & \texttt{PRIME+1} & \\
\mathit{41} & & \texttt{CON} & \texttt{2} & \text{Số nguyên tố đầu tiên là 2.} \\
\mathit{42} & & \texttt{ORIG} & \texttt{BUF0-5} & \\
\mathit{43} & \texttt{TITLE} & \texttt{ALF} & \texttt{FIRST} & \text{Thông tin chữ cái cho} \\
\mathit{44} & & \texttt{ALF} & \texttt{\ FIVE} & \quad \text{dòng tiêu đề} \\
\mathit{45} & & \texttt{ALF} & \texttt{\ HUND} & \\
\mathit{46} & & \texttt{ALF} & \texttt{RED P} & \\
\mathit{47} & & \texttt{ALF} & \texttt{RIMES} & \\
\mathit{48} & & \texttt{ORIG} & \texttt{BUF0+24} & \\
\mathit{49} & & \texttt{CON} & \texttt{BUF1+10} & \text{Mỗi vùng đệm tham chiếu tới vùng đệm kia.} \\
\mathit{50} & & \texttt{ORIG} & \texttt{BUF1+24} & \\
\mathit{51} & & \texttt{CON} & \texttt{BUF0+10} & \\
\mathit{52} & & \texttt{END} & \texttt{START} & \text{Kết thúc thủ tục.} \quad \blacksquare
\end{array}$$

Những điểm đáng chú ý sau đây cần được ghi nhận về chương trình này:

1. Các dòng 01, 02 và 39 bắt đầu bằng một dấu hoa thị: Điều này biểu thị một dòng "chú thích" ("comment") chỉ mang tính giải thích, không có tác động thực sự nào lên chương trình được hợp dịch.

2. Giống như trong Chương trình M, giả lệnh `EQU` ở dòng 03 thiết lập giá trị tương đương của một ký hiệu; trong trường hợp này, giá trị tương đương của `L` được đặt bằng $500$. (Trong chương trình từ dòng 10 đến 24, `L` biểu diễn số lượng số nguyên tố cần tính.) Lưu ý rằng ở dòng 05, ký hiệu `PRIME` nhận một giá trị tương đương *âm*; giá trị tương đương của một ký hiệu có thể là bất kỳ số năm byte có dấu nào. Ở dòng 07, giá trị tương đương của `BUF1` được tính là `BUF0+25`, tức là $2025$. `MIXAL` cung cấp một lượng giới hạn các phép toán số học trên các con số; một ví dụ khác xuất hiện ở dòng 13, nơi giá trị của `PRIME+L` (trong trường hợp này là $499$) được tính bởi chương trình hợp dịch.

3. Ký hiệu `PRINTER` đã được sử dụng trong phần F ở dòng 25 và 35. Phần F, vốn luôn được đặt trong cặp dấu ngoặc đơn, có thể ở dạng số hoặc ký hiệu, giống hệt như các thành phần khác của trường `ADDRESS`. Dòng 31 minh họa đặc tả trường bộ phận "`(1:4)`", sử dụng dấu hai chấm.

4. `MIXAL` cung cấp một số cách để đặc tả các từ nhớ không phải là lệnh. Dòng 41 sử dụng giả lệnh `CON` để đặc tả một hằng số thông thường, "`2`"; kết quả

<!-- [Vol. 1 | Book Page 150 | PDF Page 166] -->

của dòng 41 là hợp dịch ra từ nhớ

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\texttt{+} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \texttt{2} \\
\hline
\end{array}\,.$$

Dòng 49 cho thấy một hằng số phức tạp hơn một chút, "`BUF1+10`", được hợp dịch thành từ nhớ

$$\begin{array}{|c|c|c|c|c|}
\hline
\texttt{+} & \phantom{00} & \phantom{00} & \phantom{00} & \texttt{2035} \\
\hline
\end{array}\,.$$

Một hằng số có thể được đặt giữa cặp dấu bằng, trong trường hợp đó ta gọi nó là một *hằng trực tiếp* (*literal constant*, xem dòng 10 và 11). Trình hợp dịch sẽ tự động tạo ra các tên nội bộ và chèn các dòng "`CON`" cho các hằng trực tiếp. Chẳng hạn, dòng 10 và 11 của Chương trình P về mặt hiệu lực sẽ được đổi thành

$$\begin{array}{clll}
\mathit{10} & \phantom{\texttt{START}} & \texttt{LD1} & \text{con1} \\
\mathit{11} & & \texttt{LD2} & \text{con2}
\end{array}$$

và sau đó ở cuối chương trình, giữa dòng 51 và 52, các dòng

$$\begin{array}{clll}
\mathit{51a} & \text{con1} & \texttt{CON} & \texttt{1-L} \\
\mathit{51b} & \text{con2} & \texttt{CON} & \texttt{3}
\end{array}$$

sẽ được tự động chèn vào như một phần của thủ tục hợp dịch. Dòng 51a sẽ được hợp dịch thành từ nhớ

$$\begin{array}{|c|c|c|c|c|}
\hline
\texttt{-} & \phantom{00} & \phantom{00} & \phantom{00} & \texttt{499} \\
\hline
\end{array}\,.$$

Việc sử dụng các hằng trực tiếp là một sự tiện lợi rõ rệt, bởi vì điều đó có nghĩa là lập trình viên không phải tự nghĩ ra các tên ký hiệu cho những hằng số tầm thường, cũng không phải nhớ chèn các hằng số vào cuối mỗi chương trình. Lập trình viên có thể tập trung tâm trí vào các vấn đề cốt lõi mà không phải bận tâm tới những chi tiết thủ tục như vậy. (Tuy nhiên, các hằng trực tiếp trong Chương trình P không phải là những ví dụ thực sự tốt, bởi vì chúng ta sẽ có một chương trình tốt hơn đôi chút nếu thay dòng 10 và 11 bằng các lệnh hiệu quả hơn là "`ENT1 1-L`" và "`ENT2 3`".)

5. Một hợp ngữ tốt cần mô phỏng cách thức mà người lập trình *suy nghĩ* về các chương trình máy. Một ví dụ của triết lý này là việc sử dụng các hằng trực tiếp như chúng ta vừa đề cập; một ví dụ khác là việc sử dụng dấu "`*`" đã được giải thích trong Chương trình M. Ví dụ thứ ba là ý tưởng về các *ký hiệu cục bộ* (*local symbols*) chẳng hạn như ký hiệu `2H` xuất hiện trong trường vị trí của các dòng 12, 25 và 28.

Các ký hiệu cục bộ là những ký hiệu đặc biệt mà giá trị tương đương của chúng có thể được *định nghĩa lại* bao nhiêu lần tùy ý. Một ký hiệu toàn cục như `PRIME` chỉ có duy nhất một ý nghĩa trong toàn bộ chương trình, và nếu nó xuất hiện trong trường vị trí của nhiều hơn một dòng thì trình hợp dịch sẽ báo lỗi. Nhưng các ký hiệu cục bộ lại có bản chất khác; chẳng hạn, ta viết `2H` ("2 tại đây" — "2 here") trong trường vị trí, và `2F` ("2 tiến tới" — "2 forward") hoặc `2B` ("2 lùi lại" — "2 backward") trong trường địa chỉ của một dòng `MIXAL`:

> `2B` có nghĩa là vị trí `2H` *trước đó* gần nhất;
> `2F` có nghĩa là vị trí `2H` *tiếp theo* gần nhất.

<!-- [Vol. 1 | Book Page 151 | PDF Page 167] -->

Do đó "`2F`" ở dòng 14 chỉ dòng 25; "`2B`" ở dòng 24 chỉ ngược lên dòng 12; và "`2B`" ở dòng 37 chỉ dòng 28. Một địa chỉ `2F` hay `2B` không bao giờ chỉ *chính dòng của nó*; chẳng hạn, ba dòng mã `MIXAL`

$$\begin{array}{lll}
\texttt{2H} & \texttt{EQU} & \texttt{10} \\
\texttt{2H} & \texttt{MOVE} & \texttt{2F(2B)} \\
\texttt{2H} & \texttt{EQU} & \texttt{2B-3}
\end{array}$$

hầu như tương đương với một dòng duy nhất

$$\texttt{MOVE *-3(10)}\,.$$

Các ký hiệu `2F` và `2B` không bao giờ được dùng trong trường vị trí; ký hiệu `2H` không bao giờ được dùng trong trường địa chỉ. Có mười ký hiệu cục bộ, có thể thu được bằng cách thay chữ số "`2`" trong các ví dụ trên bởi bất kỳ chữ số nào từ `0` đến `9`.

Ý tưởng về các ký hiệu cục bộ được M. E. Conway đưa ra vào năm 1958, gắn liền với một chương trình hợp dịch cho máy UNIVAC I. Ký hiệu cục bộ giải phóng lập trình viên khỏi sự cần thiết phải chọn tên ký hiệu cho mọi địa chỉ, khi tất cả những gì họ muốn làm chỉ là tham chiếu tới một lệnh cách đó vài dòng. Thường thì chẳng có cái tên nào thích hợp cho các vị trí lân cận, nên các lập trình viên hay có xu hướng đặt ra những ký hiệu vô nghĩa như `X1`, `X2`, `X3`, v.v., kèm theo nguy cơ tiềm ẩn về việc trùng lặp tên. Do đó các ký hiệu cục bộ hết sức hữu ích và tự nhiên trong một hợp ngữ.

6. Phần địa chỉ của dòng 30 và 38 được để trống. Điều này có nghĩa là địa chỉ được hợp dịch ra sẽ bằng không. Chúng ta cũng có thể để trống phần địa chỉ ở dòng 17, nhưng chương trình sẽ kém dễ đọc hơn nếu thiếu số `0` dư thừa đó.

7. Các dòng 43–47 sử dụng phép toán "`ALF`", tạo ra một hằng số năm byte theo mã ký tự chữ-số của `MIX`. Chẳng hạn, dòng 45 làm cho từ nhớ

$$\begin{array}{|c|c|c|c|c|c|}
\hline
\texttt{+} & \texttt{00} & \texttt{08} & \texttt{24} & \texttt{15} & \texttt{04} \\
\hline
\end{array}$$

được hợp dịch ra, biểu diễn "`␣HUND`" — một phần của dòng tiêu đề trong kết quả xuất của Chương trình P.

*Tất cả các ô nhớ không được đặc tả nội dung trong chương trình `MIXAL` thông thường đều được đặt bằng không* (ngoại trừ các ô nhớ được dùng bởi thủ tục nạp chương trình, thường là từ $3700$ đến $3999$). Vì thế không cần phải đặt các từ nhớ còn lại của dòng tiêu đề thành khoảng trắng sau dòng 47.

8. Các phép toán số học có thể được sử dụng cùng với `ORIG`: Xem các dòng 40, 42 và 48.

9. Dòng cuối cùng của một chương trình `MIXAL` hoàn chỉnh luôn có mã `OP` là "`END`". Địa chỉ trên dòng này là vị trí ô nhớ nơi chương trình sẽ bắt đầu chạy sau khi đã được nạp vào bộ nhớ.

10. Như một ghi nhận cuối cùng về Chương trình P, ta có thể quan sát thấy rằng các lệnh đã được tổ chức sao cho các thanh ghi chỉ số được đếm tiến về không, và được kiểm tra so với không, bất cứ khi nào có thể. Chẳng hạn, đại lượng $\texttt{J}-500$, chứ không phải `J`, được lưu giữ trong rI1. Các dòng 26–34 đặc biệt đáng chú ý, mặc dù có lẽ hơi lắt léo một chút.

<!-- [Vol. 1 | Book Page 152 | PDF Page 168] -->

![Hình 15. Các dòng đầu tiên của Chương trình P được đục lỗ lên phiếu, hoặc gõ trên thiết bị đầu cuối.](../../assets/vol1/fig_01_15_program_p_cards.png)

Có lẽ cũng thú vị khi ghi nhận một vài số liệu thống kê quan sát được khi Chương trình P được chạy thực tế. Lệnh chia ở dòng 19 được thực thi $9538$ lần; thời gian để thực hiện các dòng 10–24 là $182144u$.

Các chương trình `MIXAL` có thể được đục lỗ lên phiếu hoặc gõ trên một thiết bị đầu cuối máy tính, như thể hiện trong Hình 15. Định dạng sau đây được sử dụng trong trường hợp phiếu đục lỗ:

$$\begin{array}{ll}
\text{Cột 1–10} & \text{Trường }\texttt{LOC}\text{ (vị trí);} \\
\text{Cột 12–15} & \text{Trường }\texttt{OP}\text{;} \\
\text{Cột 17–80} & \text{Trường }\texttt{ADDRESS}\text{ và ghi chú tùy chọn;} \\
\text{Cột 11, 16} & \text{để trống.}
\end{array}$$

Tuy nhiên, nếu cột 1 chứa một dấu hoa thị, toàn bộ tấm phiếu được xem là một lời chú thích. Trường `ADDRESS` kết thúc tại cột trống đầu tiên sau cột 16; bất kỳ thông tin giải thích nào cũng có thể được đục lỗ ở bên phải cột trống đầu tiên này mà không gây ảnh hưởng gì đến chương trình được hợp dịch. (*Ngoại lệ:* Khi trường `OP` là `ALF`, phần ghi chú luôn bắt đầu từ cột 22.)

Khi dữ liệu đầu vào đến từ một thiết bị đầu cuối, một định dạng ít khắt khe hơn được sử dụng: Trường `LOC` kết thúc tại khoảng trắng đầu tiên, trong khi các trường `OP` và `ADDRESS` (nếu có) bắt đầu bằng một ký tự khác khoảng trắng và tiếp tục cho đến khoảng trắng kế tiếp; tuy nhiên, mã `OP` đặc biệt `ALF` được theo sau hoặc bởi hai khoảng trắng và năm ký tự dữ liệu chữ-số, hoặc bởi một khoảng trắng duy nhất và năm ký tự chữ-số

<!-- [Vol. 1 | Book Page 153 | PDF Page 169] -->

mà ký tự đầu tiên trong đó khác khoảng trắng. Phần còn lại của mỗi dòng chứa các ghi chú tùy chọn.

Chương trình hợp dịch `MIX` chấp nhận các tệp đầu vào được chuẩn bị theo cách thức này và chuyển đổi chúng thành các chương trình ngôn ngữ máy ở dạng có thể nạp được. Trong điều kiện thuận lợi, độc giả sẽ có quyền truy cập vào một trình hợp dịch `MIX` và trình mô phỏng `MIX`, trên đó có thể thực hành giải nhiều bài tập khác nhau trong cuốn sách này.

Đến đây chúng ta đã thấy những gì có thể làm được trong `MIXAL`. Chúng ta kết thúc mục này bằng cách mô tả các quy tắc một cách cẩn thận hơn, và đặc biệt chúng ta sẽ xem xét những gì *không* được phép trong `MIXAL`. Tương đối ít quy tắc dưới đây định nghĩa toàn bộ ngôn ngữ.

1. Một *ký hiệu* (*symbol*) là một chuỗi từ một đến mười chữ cái và/hoặc chữ số, chứa ít nhất một chữ cái. *Ví dụ:* `PRIME`, `TEMP`, `20BY20`. Các ký hiệu đặc biệt $d\texttt{H}$, $d\texttt{F}$, và $d\texttt{B}$, trong đó $d$ là một chữ số đơn lẻ, vì mục đích của định nghĩa này sẽ được thay thế bởi các ký hiệu duy nhất khác theo quy ước "ký hiệu cục bộ" đã mô tả ở trên.

2. Một *con số* (*number*) là một chuỗi từ một đến mười chữ số. *Ví dụ:* `00052`.

3. Mỗi lần xuất hiện của một ký hiệu trong chương trình `MIXAL` được gọi là một "ký hiệu đã định nghĩa" hoặc một "tham chiếu tương lai". Một *ký hiệu đã định nghĩa* (*defined symbol*) là một ký hiệu đã xuất hiện trong trường `LOC` của một dòng đứng trước trong chương trình `MIXAL` này. Một *tham chiếu tương lai* (*future reference*) là một ký hiệu chưa được định nghĩa theo cách như vậy.

4. Một *biểu thức nguyên tử* (*atomic expression*) là một trong các dạng sau:
- a) một con số, hoặc
- b) một ký hiệu đã định nghĩa (biểu thị giá trị số tương đương của ký hiệu đó, xem quy tắc 13), hoặc
- c) một dấu hoa thị (biểu thị giá trị của $\circledast$; xem quy tắc 10 và 11).

5. Một *biểu thức* (*expression*) là một trong các dạng sau:
- a) một biểu thức nguyên tử, hoặc
- b) một dấu cộng hoặc dấu trừ theo sau bởi một biểu thức nguyên tử, hoặc
- c) một biểu thức theo sau bởi một phép toán hai ngôi rồi đến một biểu thức nguyên tử.

Sáu phép toán hai ngôi được chấp nhận là `+`, `-`, `*`, `/`, `//`, và `:`. Chúng được định nghĩa trên các từ nhớ số của `MIX` như sau:

$$\begin{array}{ll}
\texttt{C = A+B} & \texttt{LDA AA; ADD BB; STA CC.} \\
\texttt{C = A-B} & \texttt{LDA AA; SUB BB; STA CC.} \\
\texttt{C = A*B} & \texttt{LDA AA; MUL BB; STX CC.} \\
\texttt{C = A/B} & \texttt{LDA AA; SRAX 5; DIV BB; STA CC.} \\
\texttt{C = A//B} & \texttt{LDA AA; ENTX 0; DIV BB; STA CC.} \\
\texttt{C = A:B} & \texttt{LDA AA; MUL =8=; SLAX 5; ADD BB; STA CC.}
\end{array}$$

Ở đây `AA`, `BB`, và `CC` biểu thị các ô nhớ chứa các giá trị tương ứng của các ký hiệu `A`, `B`, và `C`. Các phép toán bên trong một biểu thức được thực hiện từ trái

<!-- [Vol. 1 | Book Page 154 | PDF Page 170] -->

sang phải. *Ví dụ:*

$$\begin{array}{ll}
\texttt{-1+5} & \text{bằng } 4. \\
\texttt{-1+5*20/6} & \text{bằng } \texttt{4*20/6}\text{ bằng } \texttt{80/6}\text{ bằng } 13\text{ (tính từ trái sang phải).} \\
\texttt{1//3} & \text{bằng một từ nhớ }\texttt{MIX}\text{ có giá trị xấp xỉ } b^5/3\text{ trong đó} \\
& b\text{ là kích thước byte; tức là một từ nhớ biểu diễn phân số }\frac{1}{3} \\
& \text{với dấu chấm cơ số đặt ở bên trái.} \\
\texttt{1:3} & \text{bằng } 11\text{ (thường dùng trong đặc tả trường bộ phận).} \\
\texttt{*-3} & \text{bằng }\circledast\text{ trừ đi ba.} \\
\texttt{***} & \text{bằng }\circledast\text{ nhân với }\circledast.
\end{array}$$

6. Một *phần A* (*A-part*, dùng để mô tả trường địa chỉ của một lệnh `MIX`) là một trong các dạng sau:
- a) rỗng (biểu thị giá trị không), hoặc
- b) một biểu thức, hoặc
- c) một tham chiếu tương lai (biểu thị giá trị tương đương sau cùng của ký hiệu đó; xem quy tắc 13), hoặc
- d) một hằng trực tiếp (biểu thị một tham chiếu tới một ký hiệu được tạo nội bộ; xem quy tắc 12).

7. Một *phần chỉ số* (*index part*, dùng để mô tả trường chỉ số của một lệnh `MIX`) là một trong hai dạng sau:
- a) rỗng (biểu thị giá trị không), hoặc
- b) một dấu phẩy theo sau bởi một biểu thức (biểu thị giá trị của biểu thức đó).

8. Một *phần F* (*F-part*, dùng để mô tả trường F của một lệnh `MIX`) là một trong hai dạng sau:
- a) rỗng (biểu thị thiết lập F chuẩn, dựa trên trường `OP` như thể hiện trong Bảng 1.3.1–1), hoặc
- b) một dấu ngoặc đơn mở theo sau bởi một biểu thức rồi đến một dấu ngoặc đơn đóng (biểu thị giá trị của biểu thức đó).

9. Một *giá trị W* (*W-value*, dùng để mô tả một hằng số `MIX` *toàn từ*) là một trong hai dạng sau:
- a) một biểu thức theo sau bởi một phần F (trong trường hợp này một phần F rỗng biểu thị `(0:5)`), hoặc
- b) một giá trị W theo sau bởi một dấu phẩy rồi đến một giá trị W có dạng (a).

Một giá trị W biểu thị giá trị của một từ nhớ số `MIX` được xác định như sau: Giả sử giá trị W có dạng "$\texttt{E}_1(\texttt{F}_1),\texttt{E}_2(\texttt{F}_2),\dots,\texttt{E}_n(\texttt{F}_n)$", trong đó $n \ge 1$, các $\texttt{E}$ là các biểu thức, và các $\texttt{F}$ là các trường. Kết quả mong muốn là giá trị cuối cùng sẽ xuất hiện trong ô nhớ `WVAL` nếu chương trình giả định sau đây được thực thi:

$$\texttt{STZ WVAL; LDA C}_1\texttt{; STA WVAL(F}_1\texttt{); }\dots\texttt{; LDA C}_n\texttt{; STA WVAL(F}_n\texttt{).}$$

<!-- [Vol. 1 | Book Page 155 | PDF Page 171] -->

Ở đây $\texttt{C}_1, \dots, \texttt{C}_n$ biểu thị các ô nhớ chứa giá trị của các biểu thức $\texttt{E}_1, \dots, \texttt{E}_n$. Mỗi $\texttt{F}_i$ phải có dạng $8\texttt{L}_i + \texttt{R}_i$ với $0 \le \texttt{L}_i \le \texttt{R}_i \le 5$. *Ví dụ:*

$$\begin{array}{ll@{\qquad}c}
\texttt{1} & \text{là từ nhớ} &
\begin{array}{|c|c|c|c|c|c|}
\hline
\texttt{+} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \texttt{1} \\
\hline
\end{array} \\[8pt]
\texttt{1,-1000(0:2)} & \text{là từ nhớ} &
\begin{array}{|c|c|c|c|c|}
\hline
\texttt{-} & \texttt{1000} & \phantom{00} & \phantom{00} & \texttt{1} \\
\hline
\end{array} \\[8pt]
\texttt{-1000(0:2),1} & \text{là từ nhớ} &
\begin{array}{|c|c|c|c|c|c|}
\hline
\texttt{+} & \phantom{00} & \phantom{00} & \phantom{00} & \phantom{00} & \texttt{1} \\
\hline
\end{array}
\end{array}$$

10. Quá trình hợp dịch sử dụng một giá trị ký hiệu bởi $\circledast$ (được gọi là *bộ đếm vị trí* — *location counter*), ban đầu bằng không. Giá trị của $\circledast$ luôn phải là một số không âm có thể chứa vừa trong hai byte. Khi trường vị trí của một dòng không để trống, nó phải chứa một ký hiệu chưa từng được định nghĩa trước đó. Giá trị tương đương của ký hiệu đó khi ấy được định nghĩa là giá trị hiện tại của $\circledast$.

11. Sau khi xử lý trường `LOC` như mô tả trong quy tắc 10, quá trình hợp dịch phụ thuộc vào giá trị của trường `OP`. Có sáu khả năng cho `OP`:
- a) `OP` là một toán tử `MIX` ký hiệu (xem Bảng 1 ở cuối mục trước). Bảng này định nghĩa các giá trị `C` và `F` chuẩn cho mỗi toán tử `MIX`. Trong trường hợp này `ADDRESS` phải là một phần A (quy tắc 6), theo sau bởi một phần chỉ số (quy tắc 7), theo sau bởi một phần F (quy tắc 8). Qua đó ta thu được bốn giá trị: `C`, `F`, `A`, và `I`. Hiệu lực của nó là hợp dịch từ nhớ được xác định bởi dãy lệnh "`LDA C; STA WORD; LDA F; STA WORD(4:4); LDA I; STA WORD(3:3); LDA A; STA WORD(0:2)`" vào ô nhớ được chỉ định bởi $\circledast$, và tăng $\circledast$ thêm $1$.
- b) `OP` là "`EQU`". `ADDRESS` phải là một giá trị W (xem quy tắc 9). Nếu trường `LOC` khác trống, giá trị tương đương của ký hiệu xuất hiện ở đó được đặt bằng giá trị được chỉ định trong `ADDRESS`. Quy tắc này được ưu tiên hơn quy tắc 10. Giá trị của $\circledast$ không thay đổi. (Để lấy một ví dụ không tầm thường, hãy xét dòng
  $$\texttt{BYTESIZE EQU 1(4:4)}$$
  cho phép lập trình viên có một ký hiệu mà giá trị của nó phụ thuộc vào kích thước byte. Đây là một tình huống chấp nhận được miễn là chương trình thu được có ý nghĩa với mọi kích thước byte khả dĩ.)
- c) `OP` là "`ORIG`". `ADDRESS` phải là một giá trị W (xem quy tắc 9); bộ đếm vị trí, $\circledast$, được đặt bằng giá trị này. (Lưu ý rằng do quy tắc 10, một ký hiệu xuất hiện trong trường `LOC` của một dòng `ORIG` sẽ nhận giá trị tương đương là giá trị của $\circledast$ *trước khi* nó bị thay đổi. Chẳng hạn,
  $$\texttt{TABLE ORIG *+100}$$
  đặt giá trị tương đương của `TABLE` bằng ô nhớ *đầu tiên* trong $100$ ô nhớ.)
- d) `OP` là "`CON`". `ADDRESS` phải là một giá trị W; hiệu lực của nó là hợp dịch một từ nhớ mang giá trị này vào ô nhớ được chỉ định bởi $\circledast$, và tăng $\circledast$ thêm $1$.
- e) `OP` là "`ALF`". Hiệu lực của nó là hợp dịch từ nhớ gồm các mã ký tự được tạo thành bởi năm ký tự đầu tiên của trường địa chỉ, còn lại hoạt động giống như `CON`.

<!-- [Vol. 1 | Book Page 156 | PDF Page 172] -->

- f) `OP` là "`END`". `ADDRESS` phải là một giá trị W, dùng trường `(4:5)` của nó để chỉ định vị trí của lệnh mà tại đó chương trình bắt đầu chạy. Dòng `END` báo hiệu sự kết thúc của một chương trình `MIXAL`. Trình hợp dịch về mặt hiệu lực sẽ chèn thêm các dòng ngay trước dòng `END`, theo thứ tự tùy ý, tương ứng với tất cả các ký hiệu chưa được định nghĩa và các hằng trực tiếp (xem quy tắc 12 và 13). Do đó một ký hiệu nằm trong trường `LOC` của dòng `END` sẽ biểu thị ô nhớ đầu tiên ngay sau các từ nhớ được chèn thêm này.

12. Hằng trực tiếp: Một giá trị W có độ dài dưới $10$ ký tự có thể được đặt giữa cặp dấu "`=`" và được sử dụng như một tham chiếu tương lai. Hiệu lực của nó là tạo ra một ký hiệu mới ở bên trong và chèn một dòng `CON` định nghĩa ký hiệu đó ngay trước dòng `END` (xem nhận xét 4 ngay sau Chương trình P).

13. Mỗi ký hiệu có một và chỉ một giá trị tương đương; đây là một số `MIX` toàn từ thông thường được xác định bởi sự xuất hiện của ký hiệu đó trong trường `LOC` theo quy tắc 10 hoặc quy tắc 11(b). Nếu ký hiệu đó không bao giờ xuất hiện trong `LOC`, một dòng mới về mặt hiệu lực sẽ được chèn vào trước dòng `END`, có $\texttt{OP} = \text{``}\texttt{CON}\text{''}$ và $\texttt{ADDRESS} = \text{``}\texttt{0}\text{''}$ cùng tên của ký hiệu đó nằm trong `LOC`.

*Lưu ý:* Hệ quả quan trọng nhất của các quy tắc trên là sự hạn chế đối với các tham chiếu tương lai. Một ký hiệu chưa được định nghĩa trong trường `LOC` của một dòng trước đó không được phép sử dụng ngoại trừ làm phần A của một lệnh. Cụ thể, nó không được phép sử dụng (a) kết hợp với các phép toán số học; hoặc (b) trong trường `ADDRESS` của `EQU`, `ORIG`, hay `CON`. Chẳng hạn,

$$\texttt{LDA 2F+1}$$

và

$$\texttt{CON 3F}$$

đều không hợp lệ. Sự hạn chế này được đặt ra nhằm cho phép hợp dịch các chương trình hiệu quả hơn, và kinh nghiệm thu được trong quá trình viết bộ sách này cho thấy đây chỉ là một giới hạn nhẹ nhàng, hiếm khi tạo ra sự khác biệt đáng kể nào.

Thực ra `MIX` có hai ngôn ngữ ký hiệu cho việc lập trình bậc thấp: `MIXAL`,\* một ngôn ngữ hướng máy được thiết kế để tạo thuận lợi cho việc dịch một lượt (one-pass translation) bằng một chương trình hợp dịch rất đơn giản; và `PL/MIX`, ngôn ngữ phản ánh thỏa đáng hơn các cấu trúc dữ liệu và cấu trúc điều khiển, có diện mạo khá giống với trường Ghi chú (Remarks) của các chương trình `MIXAL`. `PL/MIX` sẽ được mô tả trong Chương 10.

> \* Năm 1971, tác giả đã vô cùng kinh ngạc khi biết rằng MIXAL cũng là tên của một loại bột giặt tại Nam Tư, được phát triển để dùng cho *automate* [máy giặt tự động].

---

### BÀI TẬP — Bộ thứ nhất

**1.** $[00]$ Trong bài có nhận xét rằng "`X EQU 1000`" không hợp dịch ra bất kỳ lệnh nào thiết lập giá trị của một biến. Giả sử bạn đang viết một chương trình `MIX` trong đó bạn muốn đặt giá trị chứa trong một ô nhớ nhất định (có tên ký hiệu là `X`) bằng $1000$. Bạn có thể viết điều này trong `MIXAL` như thế nào?

**► 2.** $[10]$ Dòng 12 của Chương trình M viết "`JMP *`", trong đó `*` biểu thị vị trí của chính dòng đó. Tại sao chương trình không rơi vào một vòng lặp vô hạn, lặp đi lặp lại lệnh này mãi mãi?

<!-- [Vol. 1 | Book Page 157 | PDF Page 173] -->

**► 3.** $[23]$ Tác dụng của chương trình sau đây là gì, nếu nó được sử dụng kết hợp với Chương trình M?

$$\begin{array}{lll}
\texttt{START} & \texttt{IN} & \texttt{X+1(0)} \\
& \texttt{JBUS} & \texttt{*(0)} \\
& \texttt{ENT1} & \texttt{100} \\
\texttt{1H} & \texttt{JMP} & \texttt{MAXIMUM} \\
& \texttt{LDX} & \texttt{X,1} \\
& \texttt{STA} & \texttt{X,1} \\
& \texttt{STX} & \texttt{X,2} \\
& \texttt{DEC1} & \texttt{1} \\
& \texttt{J1P} & \texttt{1B} \\
& \texttt{OUT} & \texttt{X+1(1)} \\
& \texttt{HLT} & \\
& \texttt{END} & \texttt{START} \quad \blacksquare
\end{array}$$

**► 4.** $[25]$ Hãy tự hợp dịch Chương trình P bằng tay. (Sẽ không mất nhiều thời gian như bạn nghĩ đâu.) Nội dung số thực tế của bộ nhớ tương ứng với chương trình ký hiệu đó là gì?

**5.** $[11]$ Tại sao Chương trình P không cần một lệnh `JBUS` để xác định khi nào máy in dòng sẵn sàng?

**6.** $[HM20]$ (a) Chứng minh rằng nếu $n$ không phải là số nguyên tố, thì $n$ có một ước số $d$ thỏa mãn $1 \le d \le \sqrt{n}$. (b) Sử dụng sự kiện này để chứng minh rằng phép kiểm tra ở bước P7 của Thuật toán P chứng tỏ được `N` là số nguyên tố.

**7.** $[10]$ (a) Ý nghĩa của "`4B`" ở dòng 34 của Chương trình P là gì? (b) Tác động gì (nếu có) sẽ xảy ra nếu vị trí của dòng 15 được đổi thành "`2H`" và địa chỉ của dòng 20 được đổi thành "`2B`"?

**► 8.** $[24]$ Chương trình sau đây làm gì? (Đừng chạy nó trên máy tính, hãy tự suy luận bằng tay!)

$$\begin{array}{lll}
\texttt{*} & \multicolumn{2}{l}{\texttt{MYSTERY PROGRAM}} \\
\texttt{BUF} & \texttt{ORIG} & \texttt{*+3000} \\
\texttt{1H} & \texttt{ENT1} & \texttt{1} \\
& \texttt{ENT2} & \texttt{0} \\
& \texttt{LDX} & \texttt{4F} \\
\texttt{2H} & \texttt{ENT3} & \texttt{0,1} \\
\texttt{3H} & \texttt{STZ} & \texttt{BUF,2} \\
& \texttt{INC2} & \texttt{1} \\
& \texttt{DEC3} & \texttt{1} \\
& \texttt{J3P} & \texttt{3B} \\
& \texttt{STX} & \texttt{BUF,2} \\
& \texttt{INC2} & \texttt{1} \\
& \texttt{INC1} & \texttt{1} \\
& \texttt{CMP1} & \texttt{=75=} \\
& \texttt{JL} & \texttt{2B} \\
& \texttt{ENN2} & \texttt{2400} \\
& \texttt{OUT} & \texttt{BUF+2400,2(18)} \\
& \texttt{INC2} & \texttt{24} \\
& \texttt{J2N} & \texttt{*-2} \\
& \texttt{HLT} & \\
\texttt{4H} & \texttt{ALF} & \texttt{AAAAA} \\
& \texttt{END} & \texttt{1B} \quad \blacksquare
\end{array}$$

<!-- [Vol. 1 | Book Page 158 | PDF Page 174] -->

### BÀI TẬP — Bộ thứ hai

Các bài tập này là những bài toán lập trình ngắn, đại diện cho các ứng dụng máy tính điển hình và bao quát một phạm vi rộng các kỹ thuật. Mọi độc giả đều được khuyến khích chọn làm một vài bài toán trong số này, nhằm tích lũy kinh nghiệm sử dụng `MIX` cũng như ôn tập tốt các kỹ năng lập trình cơ bản. Nếu muốn, có thể làm các bài tập này song song trong lúc đọc phần còn lại của Chương 1.

Danh sách sau đây chỉ ra các loại kỹ thuật lập trình có liên quan:
- Sử dụng bảng chuyển mạch cho các quyết định nhiều nhánh: bài tập 9, 13, và 23.
- Sử dụng thanh ghi chỉ số với mảng hai chiều: bài tập 10, 21, và 23.
- Tách các ký tự (unpacking characters): bài tập 13 và 23.
- Số học số nguyên và số thập phân có tỷ lệ (scaled decimal): bài tập 14, 16, và 18.
- Sử dụng chương trình con: bài tập 14 và 20.
- Đệm đầu vào (input buffering): bài tập 13.
- Đệm đầu ra (output buffering): bài tập 21 và 23.
- Xử lý danh sách: bài tập 22.
- Điều khiển thời gian thực: bài tập 20.
- Hiển thị đồ họa: bài tập 23.

Bất cứ khi nào một bài tập trong sách này nói, "hãy viết một chương trình `MIX`" hoặc "hãy viết một chương trình con `MIX`", bạn chỉ cần viết mã `MIXAL` ký hiệu cho những gì được yêu cầu. Đoạn mã này sẽ không tự hoàn chỉnh, mà chỉ là một mảnh của một chương trình hoàn chỉnh (giả định). Không cần thực hiện việc nhập hay xuất dữ liệu trong một mảnh mã, nếu dữ liệu được cung cấp từ bên ngoài; ta chỉ cần viết các trường `LOC`, `OP`, và `ADDRESS` của các dòng `MIXAL`, cùng với các ghi chú thích hợp. Các cột ngôn ngữ máy dạng số, số thứ tự dòng, và "số lần" (xem Chương trình M) không bắt buộc trừ khi được yêu cầu cụ thể, và cũng sẽ không có dòng `END`.

Mặt khác, nếu một bài tập nói, "hãy viết một chương trình `MIX` *hoàn chỉnh*", điều đó ngụ ý rằng cần phải viết một chương trình có thể thực thi được bằng `MIXAL`, đặc biệt bao gồm cả dòng `END` cuối cùng. Các trình hợp dịch và trình mô phỏng `MIX` dùng để kiểm nghiệm các chương trình hoàn chỉnh như vậy hiện có sẵn rất phổ biến.

**► 9.** $[25]$ Ô nhớ `INST` chứa một từ nhớ `MIX` được cho là một lệnh `MIX`. Hãy viết một chương trình `MIX` nhảy tới vị trí `GOOD` nếu từ nhớ đó có trường $\text{C}$ hợp lệ, trường $\pm\text{AA}$ hợp lệ, trường $\text{I}$ hợp lệ, và trường $\text{F}$ hợp lệ, theo Bảng 1.3.1–1; ngược lại chương trình của bạn phải nhảy tới vị trí `BAD`. Hãy nhớ rằng phép kiểm tra tính hợp lệ của trường $\text{F}$ phụ thuộc vào trường $\text{C}$; chẳng hạn, nếu $\text{C} = 7$ (`MOVE`), bất kỳ trường $\text{F}$ nào cũng đều chấp nhận được, nhưng nếu $\text{C} = 8$ (`LDA`), trường $\text{F}$ phải có dạng $8\text{L} + \text{R}$ với $0 \le \text{L} \le \text{R} \le 5$. Trường "$\pm\text{AA}$" được coi là hợp lệ *trừ khi* $\text{C}$ chỉ định một lệnh đòi hỏi địa chỉ bộ nhớ và $\text{I} = 0$ đồng thời $\pm\text{AA}$ không phải là một địa chỉ bộ nhớ hợp lệ.

*Lưu ý:* Những người lập trình thiếu kinh nghiệm thường có xu hướng giải quyết một bài toán như thế này bằng cách viết một chuỗi dài các phép kiểm tra trên trường $\text{C}$, chẳng hạn như "`LDA C; JAZ 1F; DECA 5; JAN 2F; JAZ 3F; DECA 2; JAN 4F; ...`". Đây *không* phải là cách làm tốt! Cách tốt nhất để đưa ra các quyết định nhiều nhánh là chuẩn bị một *bảng* phụ trợ chứa thông tin gói gọn logic mong muốn. Chẳng hạn, nếu có một bảng gồm $64$ mục, ta có thể viết "`LD1 C; LD1 TABLE,1; JMP 0,1`" — qua đó nhảy cực kỳ nhanh chóng tới thủ tục mong muốn. Những thông tin hữu ích khác cũng có thể được lưu giữ trong một bảng như vậy. Cách tiếp cận dùng bảng cho bài toán hiện tại chỉ làm chương trình dài hơn một chút xíu (tính cả bảng) nhưng lại làm tăng đáng kể tốc độ và tính linh hoạt của nó.

<!-- [Vol. 1 | Book Page 159 | PDF Page 175] -->

**► 10.** $[31]$ Giả sử chúng ta có một ma trận $9 \times 8$

$$\begin{pmatrix}
a_{11} & a_{12} & a_{13} & \dots & a_{18} \\
a_{21} & a_{22} & a_{23} & \dots & a_{28} \\
\vdots & & & & \vdots \\
a_{91} & a_{92} & a_{93} & \dots & a_{98}
\end{pmatrix}$$

được lưu trữ trong bộ nhớ sao cho $a_{ij}$ nằm ở ô nhớ $1000 + 8i + j$. Do đó trong bộ nhớ, ma trận này xuất hiện như sau:

$$\begin{pmatrix}
(1009) & (1010) & (1011) & \dots & (1016) \\
(1017) & (1018) & (1019) & \dots & (1024) \\
\vdots & & & & \vdots \\
(1073) & (1074) & (1075) & \dots & (1080)
\end{pmatrix}.$$

Một ma trận được gọi là có một "điểm yên ngựa" ("saddle point") nếu có một vị trí nào đó mang giá trị nhỏ nhất trên hàng của nó đồng thời mang giá trị lớn nhất trên cột của nó. Viết bằng ký hiệu, $a_{ij}$ là một điểm yên ngựa nếu

$$a_{ij} = \min_{1 \le k \le 8} a_{ik} = \max_{1 \le k \le 9} a_{kj}.$$

Hãy viết một chương trình `MIX` tính vị trí ô nhớ của một điểm yên ngựa (nếu có ít nhất một điểm như vậy) hoặc số không (nếu không có điểm yên ngựa nào), và dừng lại với giá trị này nằm trong rI1.

**11.** $[M29]$ *Xác suất* để ma trận trong bài tập trước có một điểm yên ngựa là bao nhiêu, giả sử rằng cả $72$ phần tử đều đôi một phân biệt và mọi cách sắp xếp trong số $72!$ cách đều có xác suất bằng nhau? Xác suất tương ứng là bao nhiêu nếu ta thay bằng giả thiết rằng các phần tử của ma trận chỉ gồm các số không và số một, và mọi ma trận trong số $2^{72}$ ma trận như vậy đều có xác suất bằng nhau?

**12.** $[M47]$ Hai lời giải được đưa ra cho bài tập 10 (xem trang 512), và một lời giải thứ ba được gợi ý; không rõ cách nào trong số đó là tốt hơn. Hãy phân tích các thuật toán đó, sử dụng từng giả thiết của bài tập 11, và quyết định xem phương pháp nào tốt hơn.

**13.** $[28]$ Một nhà giải mã muốn đếm tần suất xuất hiện của các chữ cái trong một bản mật mã nhất định. Bản mật mã đã được đục lỗ trên băng giấy; điểm kết thúc được báo hiệu bằng một dấu hoa thị. Hãy viết một chương trình `MIX` hoàn chỉnh đọc băng giấy vào, đếm tần suất của mỗi ký tự tính đến dấu hoa thị đầu tiên, và sau đó gõ kết quả ra theo dạng

```text
A    0010257
B    0000179
D    0794301
```

v.v., mỗi ký tự một dòng. Không đếm số lượng khoảng trắng, và cũng không in ra những ký tự có số đếm bằng không (như chữ `C` ở ví dụ trên). Để đạt hiệu quả cao, hãy "đệm" ("buffer") dữ liệu đầu vào: Trong khi đang đọc một khối vào một vùng bộ nhớ, bạn có thể đồng thời đếm các ký tự từ một vùng nhớ khác. Bạn có thể giả sử rằng có sẵn một khối phụ thêm (theo sau khối chứa dấu hoa thị kết thúc) trên băng giấy đầu vào.

**► 14.** $[31]$ Thuật toán sau đây, do nhà thiên văn học người Napoli Aloysius Lilius và nhà toán học Dòng Tên người Đức Christopher Clavius tìm ra vào cuối thế kỷ 16, được hầu hết các giáo hội phương Tây sử dụng để xác định ngày Chủ nhật Phục sinh cho bất kỳ năm nào sau năm 1582.

<!-- [Vol. 1 | Book Page 160 | PDF Page 176] -->

**Thuật toán E** (*Ngày lễ Phục sinh*). Gọi $Y$ là năm mà ta muốn tìm ngày lễ Phục sinh.

- **E1.** [Chỉ số vàng.] Đặt $G \leftarrow (Y \bmod 19) + 1$. ($G$ là cái gọi là "chỉ số vàng" — "golden number" — của năm trong chu kỳ Meton 19 năm.)
- **E2.** [Thế kỷ.] Đặt $C \leftarrow \lfloor Y/100 \rfloor + 1$. (Khi $Y$ không phải là bội số của $100$, $C$ là số thứ tự thế kỷ; chẳng hạn, năm $1984$ thuộc thế kỷ hai mươi.)
- **E3.** [Hiệu chỉnh.] Đặt $X \leftarrow \lfloor 3C/4 \rfloor - 12$, $Z \leftarrow \lfloor (8C + 5)/25 \rfloor - 5$. (Ở đây $X$ là số năm, chẳng hạn như năm $1900$, mà trong đó năm nhuận bị lược bỏ nhằm giữ đồng bộ với mặt trời; $Z$ là một số hiệu chỉnh đặc biệt được thiết kế để đồng bộ hóa lễ Phục sinh với quỹ đạo của mặt trăng.)
- **E4.** [Tìm ngày Chủ nhật.] Đặt $D \leftarrow \lfloor 5Y/4 \rfloor - X - 10$. [Ngày $\bigl((-D) \bmod 7\bigr)$ tháng Ba thực tế sẽ là một ngày Chủ nhật.]
- **E5.** [Tuổi trăng (Epact).] Đặt $E \leftarrow (11G + 20 + Z - X) \bmod 30$. Nếu $E = 25$ và chỉ số vàng $G$ lớn hơn $11$, hoặc nếu $E = 24$, thì tăng $E$ thêm $1$. (Con số $E$ này là *tuổi trăng* — *epact*, cho biết thời điểm trăng tròn xảy ra.)
- **E6.** [Tìm ngày trăng tròn.] Đặt $N \leftarrow 44 - E$. Nếu $N < 21$ thì đặt $N \leftarrow N + 30$. (Lễ Phục sinh theo quy định là ngày Chủ nhật đầu tiên ngay sau ngày trăng tròn đầu tiên xảy ra vào hoặc sau ngày 21 tháng Ba. Thực ra các nhiễu loạn trong quỹ đạo mặt trăng khiến điều này không hoàn toàn đúng tuyệt đối, nhưng ở đây chúng ta chỉ quan tâm tới "mặt trăng lịch pháp" chứ không phải mặt trăng thực tế. Ngày $N$ tháng Ba là một ngày trăng tròn theo lịch.)
- **E7.** [Tiến tới ngày Chủ nhật.] Đặt $N \leftarrow N + 7 - \bigl((D + N) \bmod 7\bigr)$.
- **E8.** [Lấy tháng.] Nếu $N > 31$, ngày lễ là $(N - 31)$ `APRIL` (tháng Tư); ngược lại ngày lễ là $N$ `MARCH` (tháng Ba). $\blacksquare$

Hãy viết một chương trình con để tính và in ra ngày lễ Phục sinh khi biết năm, giả sử rằng năm đó nhỏ hơn $100000$. Kết quả xuất ra cần có dạng "$\mathit{dd}\ \texttt{MONTH, }\mathit{yyyyy}$" trong đó $\mathit{dd}$ là ngày và $\mathit{yyyyy}$ là năm. Hãy viết một chương trình `MIX` hoàn chỉnh sử dụng chương trình con này để lập một bảng các ngày lễ Phục sinh từ năm $1950$ đến năm $2000$.

**15.** $[M30]$ Một lỗi khá phổ biến khi lập trình bài tập trước là không nhận ra rằng đại lượng $(11G + 20 + Z - X)$ ở bước E5 có thể bị âm; do đó số dư dương $\bmod 30$ có thể không được tính đúng. (Xem *CACM* **5** (1962), 556.) Chẳng hạn, vào năm $14250$ ta sẽ tìm được $G = 1$, $X = 95$, $Z = 40$; vì vậy nếu ta lấy $E = -24$ thay vì $E = +6$ thì ta sẽ nhận được kết quả nực cười là "`42 APRIL`". Hãy viết một chương trình `MIX` hoàn chỉnh tìm năm *sớm nhất* mà tại đó lỗi này thực sự dẫn đến việc tính sai ngày lễ Phục sinh.

**16.** $[31]$ Chúng ta đã chứng minh ở Mục 1.2.7 rằng tổng $1 + \frac{1}{2} + \frac{1}{3} + \cdots$ trở nên lớn vô hạn. Nhưng nếu nó được tính với độ chính xác hữu hạn bởi một máy tính, thì tổng này thực sự tồn tại theo một nghĩa nào đó, bởi vì các số hạng rốt cuộc sẽ trở nên nhỏ đến mức chúng chẳng đóng góp thêm gì vào tổng nữa nếu được cộng lần lượt từng số một. Chẳng hạn, giả sử ta tính tổng này bằng cách làm tròn tới một chữ số thập phân; khi đó ta có $1 + 0.5 + 0.3 + 0.3 + 0.2 + 0.2 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 = 3.9$.

Chính xác hơn, gọi $r_n(x)$ là số $x$ được làm tròn tới $n$ chữ số thập phân; ta định nghĩa $r_n(x) = \lfloor 10^n x + \frac{1}{2} \rfloor / 10^n$. Khi đó chúng ta muốn tìm

$$S_n = r_n(1) + r_n\bigl(\tfrac{1}{2}\bigr) + r_n\bigl(\tfrac{1}{3}\bigr) + \cdots;$$

ta đã biết $S_1 = 3.9$, và bài toán đặt ra là viết một chương trình `MIX` hoàn chỉnh tính và in ra $S_n$ với $n = 2$, $3$, $4$, và $5$.

<!-- [Vol. 1 | Book Page 161 | PDF Page 177] -->

*Lưu ý:* Có một cách làm việc này nhanh hơn rất nhiều so với thủ tục đơn giản là cộng $r_n(1/m)$ từng số một cho đến khi $r_n(1/m)$ bằng không. Chẳng hạn, ta có $r_5(1/m) = 0.00001$ với mọi giá trị của $m$ từ $66667$ đến $200000$; sẽ thật khôn ngoan nếu tránh phải tính $1/m$ đủ cả $133334$ lần! Thay vào đó, nên sử dụng một thuật toán theo hướng sau đây:
- A. Bắt đầu với $m_h = 1$, $S = 1$.
- B. Đặt $m_e = m_h + 1$ và tính $r_n(1/m_e) = r$.
- C. Tìm $m_h$, giá trị $m$ lớn nhất mà tại đó $r_n(1/m) = r$.
- D. Cộng $(m_h - m_e + 1)r$ vào $S$ và quay lại Bước B.

**17.** $[HM30]$ Sử dụng ký hiệu của bài tập trước, hãy chứng minh hoặc bác bỏ công thức

$$\lim_{n \to \infty} (S_{n+1} - S_n) = \ln 10.$$

**18.** $[25]$ Dãy tăng dần gồm tất cả các phân số tối giản nằm giữa $0$ và $1$ có mẫu số $\le n$ được gọi là "dãy Farey bậc $n$". Chẳng hạn, dãy Farey bậc $7$ là

$$\frac{0}{1},\ \frac{1}{7},\ \frac{1}{6},\ \frac{1}{5},\ \frac{1}{4},\ \frac{2}{7},\ \frac{1}{3},\ \frac{2}{5},\ \frac{3}{7},\ \frac{1}{2},\ \frac{4}{7},\ \frac{3}{5},\ \frac{2}{3},\ \frac{5}{7},\ \frac{3}{4},\ \frac{4}{5},\ \frac{5}{6},\ \frac{6}{7},\ \frac{1}{1}.$$

Nếu ta ký hiệu dãy này bởi $x_0/y_0, x_1/y_1, x_2/y_2, \dots$, bài tập 19 chứng minh rằng

$$\begin{gathered}
x_0 = 0, \quad y_0 = 1; \qquad x_1 = 1, \quad y_1 = n; \\
x_{k+2} = \lfloor (y_k + n)/y_{k+1} \rfloor x_{k+1} - x_k; \\
y_{k+2} = \lfloor (y_k + n)/y_{k+1} \rfloor y_{k+1} - y_k.
\end{gathered}$$

Hãy viết một chương trình con `MIX` tính dãy Farey bậc $n$, bằng cách lưu các giá trị của $x_k$ và $y_k$ lần lượt vào các ô nhớ $\texttt{X} + k$, $\texttt{Y} + k$. (Tổng số số hạng trong dãy xấp xỉ bằng $3n^2/\pi^2$, nên bạn có thể giả sử rằng $n$ khá nhỏ.)

**19.** $[M30]$ (a) Chứng minh rằng các số $x_k$ và $y_k$ được định nghĩa bởi hệ thức truy hồi trong bài tập trước thỏa mãn hệ thức $x_{k+1}y_k - x_k y_{k+1} = 1$. (b) Chứng minh rằng các phân số $x_k/y_k$ quả thực tạo thành dãy Farey bậc $n$, bằng cách sử dụng sự kiện đã chứng minh ở phần (a).

**► 20.** $[33]$ Giả sử rằng công tắc tràn (overflow toggle) và thanh ghi X của `MIX` đã được nối dây tới các đèn tín hiệu giao thông tại góc giao lộ Đại lộ Del Mar (Del Mar Boulevard) và Đại lộ Berkeley (Berkeley Avenue), như sau:

$$\begin{aligned}
&\left.\begin{aligned}
\text{rX}(2:2) &= \text{Đèn giao thông Del Mar} \\
\text{rX}(3:3) &= \text{Đèn giao thông Berkeley}
\end{aligned}\right\}\ 0\text{ tắt, }1\text{ xanh, }2\text{ vàng, }3\text{ đỏ;} \\[4pt]
&\left.\begin{aligned}
\text{rX}(4:4) &= \text{Đèn cho người đi bộ Del Mar} \\
\text{rX}(5:5) &= \text{Đèn cho người đi bộ Berkeley}
\end{aligned}\right\}\ 0\text{ tắt, }1\text{ ``}\texttt{WALK}\text{'', }2\text{ ``}\texttt{DON'T WALK}\text{''.}
\end{aligned}$$

Xe cộ hoặc người đi bộ trên đường Berkeley muốn băng qua đại lộ phải tác động vào một công tắc làm cho công tắc tràn của `MIX` bật lên. Nếu tình huống này không bao giờ xảy ra, đèn cho đường Del Mar phải giữ nguyên màu xanh.

Thời gian của các chu kỳ như sau:
- Đèn giao thông Del Mar xanh $\ge 30\text{ giây}$, vàng $8\text{ giây}$;
- Đèn giao thông Berkeley xanh $20\text{ giây}$, vàng $5\text{ giây}$.

Khi đèn giao thông ở một hướng là xanh hoặc vàng, thì hướng kia có đèn đỏ. Khi đèn giao thông có màu xanh, đèn `WALK` (ĐI BỘ) tương ứng sẽ bật sáng, ngoại trừ việc

<!-- [Vol. 1 | Book Page 162 | PDF Page 178] -->

![Hình 16. Một ma phương.](../../assets/vol1/fig_01_16_magic_square.png)

![Hình 17. Bài toán Josephus, n = 8, m = 4.](../../assets/vol1/fig_01_17_josephus_problem.png)

đèn `DON'T WALK` (DỪNG LẠI) sẽ nhấp nháy trong $12\text{ giây}$ ngay trước khi đèn xanh chuyển sang vàng, như sau:

$$\begin{aligned}
&\left.\begin{aligned}
\texttt{DON'T WALK} &\quad \tfrac{1}{2}\text{ giây} \\
\text{tắt} &\quad \tfrac{1}{2}\text{ giây}
\end{aligned}\right\}\ \text{lặp lại 8 lần;} \\
&\texttt{DON'T WALK} \quad 4\text{ giây (và giữ nguyên trạng thái sáng suốt các chu kỳ đèn vàng và đỏ).}
\end{aligned}$$

Nếu công tắc tràn bị kích hoạt trong lúc đèn Berkeley đang xanh, xe cộ hoặc người đi bộ sẽ đi qua ngay trong chu kỳ đó, nhưng nếu nó bị kích hoạt trong khoảng thời gian đèn vàng hoặc đỏ, sẽ cần thêm một chu kỳ nữa sau khi luồng giao thông trên đường Del Mar đã đi qua.

Giả sử rằng một đơn vị thời gian của `MIX` bằng $10\ \mu\text{giây}$. Hãy viết một chương trình `MIX` hoàn chỉnh điều khiển đèn giao thông này bằng cách thao tác trên thanh ghi rX, tùy theo tín hiệu đầu vào nhận được từ công tắc tràn. Các khoảng thời gian đã nêu phải được tuân thủ chính xác trừ khi không thể làm được điều đó. *Lưu ý:* Thiết lập của rX thay đổi chính xác tại thời điểm *hoàn tất* một lệnh `LDX` hoặc `INCX`.

**21.** $[28]$ Một *ma phương bậc $n$* (*magic square of order $n$*) là một cách sắp xếp các số từ $1$ đến $n^2$ vào một mảng vuông sao cho tổng của mỗi hàng và mỗi cột đều bằng $n(n^2 + 1)/2$, và tổng của hai đường chéo chính cũng vậy. Hình 16 cho thấy một ma phương bậc $7$. Quy tắc để sinh ra nó rất dễ nhận thấy: Bắt đầu với số $1$ ở ngay bên dưới ô chính giữa, sau đó đi chéo xuống dưới và sang phải — khi vượt ra ngoài mép bảng hãy tưởng tượng toàn bộ mặt phẳng được lát kín bởi các bảng vuông như thế — cho đến khi gặp một ô đã có số; khi đó hãy lùi thẳng xuống hai ô kể từ ô vừa mới được điền gần nhất rồi tiếp tục. Phương pháp này luôn hoạt động đúng bất cứ khi nào $n$ là số lẻ.

Sử dụng bộ nhớ được cấp phát theo kiểu giống như ở bài tập 10, hãy viết một chương trình `MIX` hoàn chỉnh để sinh ma phương $23 \times 23$ bằng phương pháp trên, và in kết quả ra. [Thuật toán này là của Manuel Moschopoulos, người sống ở Constantinople vào khoảng năm 1300. Để xem nhiều cách dựng ma phương thú vị khác, mà nhiều cách trong số đó là những bài tập lập trình rất hay, hãy tham khảo W. W. Rouse Ball, *Mathematical Recreations and Essays*, bản hiệu đính bởi H. S. M. Coxeter (New York: Macmillan, 1939), Chương 7.]

**22.** $[31]$ (*Bài toán Josephus.*) Có $n$ người đứng thành một vòng tròn. Bắt đầu từ một vị trí cụ thể, ta đếm vòng quanh vòng tròn và cứ mỗi người thứ $m$ lại bị đem ra hành quyết một cách tàn nhẫn; vòng tròn khép dần lại khi từng người chết đi. Chẳng hạn, thứ tự hành quyết khi $n = 8$ và $m = 4$ là $54613872$, như thể hiện trong Hình 17: Người thứ nhất là người thứ năm bị giết, người thứ hai là người thứ tư bị giết, v.v. Hãy viết một chương trình `MIX` hoàn chỉnh in ra thứ tự hành quyết khi $n = 24$, $m = 11$. Hãy cố gắng thiết kế một thuật toán khéo léo chạy với tốc độ cao khi $n$ và $m$ lớn (nó có thể cứu mạng bạn đấy). *Tài liệu tham khảo:* W. Ahrens, *Mathematische Unterhaltungen und Spiele* **2** (Leipzig: Teubner, 1918), Chương 15.

<!-- [Vol. 1 | Book Page 163 | PDF Page 179] -->

**23.** $[37]$ Đây là một bài tập được thiết kế nhằm mang lại một số kinh nghiệm trong nhiều ứng dụng máy tính mà kết quả đầu ra cần được hiển thị bằng đồ họa thay vì dạng bảng thông thường. Trong trường hợp này, mục tiêu là "vẽ" một sơ đồ ô chữ (crossword puzzle).

Bạn được cung cấp đầu vào là một ma trận gồm các số không và số một. Một phần tử bằng không biểu thị một ô trắng; một phần tử bằng một biểu thị một ô đen. Đầu ra phải là một sơ đồ của trò chơi ô chữ đó, với các ô thích hợp được đánh số dành cho các từ hàng ngang và hàng dọc.

Chẳng hạn, với ma trận cho trước

$$\begin{pmatrix}
1 & 0 & 0 & 0 & 0 & 1 \\
0 & 0 & 1 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 1 & 0 \\
0 & 1 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 1 & 0 & 0 \\
1 & 0 & 0 & 0 & 0 & 1
\end{pmatrix},$$

![Hình 18. Sơ đồ tương ứng với ma trận trong bài tập 23.](../../assets/vol1/fig_01_18_crossword_diagram.png)

sơ đồ ô chữ tương ứng sẽ giống như trong Hình 18. Một ô được đánh số nếu nó là một ô trắng và thỏa mãn một trong hai điều kiện: hoặc (a) ô ngay bên dưới nó là ô trắng và không có ô trắng nào nằm ngay phía trên nó, hoặc (b) ô ngay bên phải nó là ô trắng và không có ô trắng nào nằm ngay bên trái nó. Nếu các ô đen xuất hiện ở các mép ngoài, chúng phải được loại bỏ khỏi sơ đồ. Điều này được minh họa trong Hình 18, nơi các ô đen ở các góc đã được lược bỏ. Một cách đơn giản để thực hiện việc này là chèn nhân tạo các hàng và các cột gồm toàn số $-1$ vào phía trên, phía dưới và hai bên của ma trận đầu vào đã cho, sau đó đổi mọi số $+1$ nằm kề với một số $-1$ thành $-1$ cho đến khi không còn số $+1$ nào nằm cạnh bất kỳ số $-1$ nào nữa.

Phương pháp sau đây cần được sử dụng để in sơ đồ cuối cùng ra máy in dòng: Mỗi ô vuông của trò chơi ô chữ sẽ tương ứng với $5$ cột và $3$ hàng trên trang giấy in ra, trong đó $15$ vị trí được điền như sau:

$$\begin{array}{lc@{\qquad}lc@{\qquad}lc}
\text{Ô trắng} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & \text{Ô trắng} & \texttt{nn}{\sqcup}{\sqcup}\texttt{+} & \text{Ô} & \texttt{+++++} \\
\text{không đánh số:} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & \text{đánh số }\texttt{nn}\text{:} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & \text{đen:} & \texttt{+++++} \\
& \texttt{+++++} & & \texttt{+++++} & & \texttt{+++++}
\end{array}$$

Các ô "$-1$", tùy thuộc vào việc có các ô $-1$ ở bên phải hay bên dưới hay không:

$$\begin{array}{c@{\qquad}c@{\qquad}c@{\qquad}c@{\qquad}c}
{\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}{\sqcup} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}{\sqcup} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}{\sqcup} \\
{\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}{\sqcup} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}{\sqcup} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}{\sqcup} \\
\texttt{+++++} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & \texttt{+++++} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}\texttt{+} & {\sqcup}{\sqcup}{\sqcup}{\sqcup}{\sqcup}
\end{array}$$

Sơ đồ thể hiện trong Hình 18 khi đó sẽ được in ra như trong Hình 19.

Bề rộng của một dòng máy in — $120$ ký tự — là đủ để cho phép tối đa $23$ cột trong sơ đồ ô chữ. Dữ liệu được cung cấp làm đầu vào sẽ là một ma trận $23 \times 23$ gồm các số không và số một, mỗi hàng được đục lỗ trên các cột 1–23 của một tấm phiếu đầu vào. Chẳng hạn, tấm phiếu tương ứng với hàng đầu của ma trận ở trên sẽ được đục lỗ là "`10000111111111111111111`". Sơ đồ không nhất thiết phải đối xứng, và nó có thể có những dải dài các ô đen nối thông ra bên ngoài theo những cách kỳ lạ.

![Hình 19. Biểu diễn của Hình 18 trên máy in dòng.](../../assets/vol1/fig_01_19_crossword_printer.png)
