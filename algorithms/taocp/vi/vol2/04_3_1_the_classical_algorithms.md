<!-- [Vol. 2 | Book Page 265 | PDF Page 277] -->

## 4.3. SỐ HỌC ĐA ĐỘ CHÍNH XÁC

BÂY GIỜ CHÚNG TA HÃY xem xét các phép toán trên các số có độ chính xác cao tùy ý. Để đơn giản trong cách trình bày, chúng ta sẽ giả sử rằng chúng ta đang làm việc với các số nguyên, thay vì với các số có dấu tách phần phân (radix point) nằm bên trong.

### 4.3.1. Các thuật toán cổ điển

Trong phần này chúng ta sẽ thảo luận các thuật toán cho
- a) phép cộng hoặc phép trừ các số nguyên $n$ chữ số (hay $n$ hàng — $n$-place integers), cho kết quả $n$ chữ số và một số nhớ (carry);
- b) phép nhân một số nguyên $m$ chữ số với một số nguyên $n$ chữ số, cho kết quả $(m + n)$ chữ số;
- c) phép chia một số nguyên $(m + n)$ chữ số cho một số nguyên $n$ chữ số, cho thương $(m + 1)$ chữ số và số dư $n$ chữ số.

Những thuật toán này có thể được gọi là *các thuật toán cổ điển*, vì thuật ngữ "thuật toán" (algorithm) chỉ được sử dụng gắn liền với các quá trình này trong suốt nhiều thế kỷ. Thuật ngữ "số nguyên $n$ chữ số" ($n$-place integer) có nghĩa là bất kỳ số nguyên không âm nào nhỏ hơn $b^n$, trong đó $b$ là cơ số của hệ ký hiệu theo vị trí thông thường mà các số được biểu diễn; các số như vậy có thể được viết bằng cách sử dụng nhiều nhất $n$ "chữ số" (hay "hàng" — places) trong ký hiệu này.

Việc áp dụng các thuật toán cổ điển cho các số nguyên vào các số có dấu tách phần phân nằm bên trong hoặc vào các số dấu phẩy động độ chính xác mở rộng là một vấn đề rất trực tiếp, theo cùng cách mà các phép toán số học định nghĩa cho các số nguyên trong `MIX` được áp dụng cho những bài toán tổng quát hơn này.

Trong phần này chúng ta sẽ nghiên cứu các thuật toán thực hiện các phép toán (a), (b), và (c) ở trên cho các số nguyên được biểu diễn trong ký hiệu cơ số $b$, trong đó $b$ là một số nguyên cho trước bất kỳ từ $2$ trở lên. Như vậy các thuật toán là những định nghĩa khá tổng quát của các quá trình số học, và do đó chúng không phụ thuộc vào bất kỳ máy tính cụ thể nào. Nhưng cuộc thảo luận trong phần này cũng sẽ mang tính định hướng máy ở một mức độ nào đó, vì chúng ta chủ yếu quan tâm đến các phương pháp hiệu quả để thực hiện các phép tính độ chính xác cao bằng máy tính. Mặc dù các ví dụ của chúng ta dựa trên máy tính giả tưởng `MIX`, về cơ bản các cân nhắc tương tự cũng áp dụng cho hầu hết mọi máy tính khác.

Sự kiện quan trọng nhất cần hiểu về các số có độ chính xác mở rộng là chúng có thể được coi như các số được viết trong ký hiệu cơ số $w$, trong đó $w$ là kích thước từ (word size) của máy tính. Ví dụ, một số nguyên lấp đầy $10$ từ trên một máy tính có kích thước từ là $w = 10^{10}$ có $100$ chữ số thập phân; nhưng chúng ta sẽ coi nó là một số có $10$ chữ số trong hệ cơ số $10^{10}$. Quan điểm này là hợp lý vì cùng lý do mà chúng ta có thể chuyển đổi, chẳng hạn, từ ký hiệu nhị phân sang ký hiệu thập lục phân, chỉ đơn giản bằng cách nhóm các bit lại với nhau. (Xem Phương trình 4.1–(5).)

Theo các thuật ngữ này, chúng ta được cho trước các phép toán nguyên thủy sau đây để làm việc:
- $\text{a}_0$) cộng hoặc trừ các số nguyên một chữ số, cho kết quả một chữ số và một số nhớ;
- $\text{b}_0$) nhân một số nguyên một chữ số với một số nguyên một chữ số khác, cho kết quả hai chữ số;
- $\text{c}_0$) chia một số nguyên hai chữ số cho một số nguyên một chữ số, miễn là thương là một số nguyên một chữ số, và đồng thời cho một số dư một chữ số.

<!-- [Vol. 2 | Book Page 266 | PDF Page 278] -->

Bằng cách điều chỉnh kích thước từ, nếu cần thiết, hầu hết mọi máy tính sẽ có sẵn ba phép toán này; vì vậy chúng ta sẽ xây dựng các thuật toán (a), (b), và (c) đã đề cập ở trên theo các phép toán nguyên thủy ($\text{a}_0$), ($\text{b}_0$), và ($\text{c}_0$).

Vì chúng ta đang hình dung các số nguyên độ chính xác mở rộng như các số cơ số $b$, đôi khi sẽ hữu ích nếu nghĩ đến tình huống khi $b = 10$, và tưởng tượng rằng chúng ta đang làm tính bằng tay. Khi đó phép toán ($\text{a}_0$) tương tự như việc học thuộc bảng cộng; ($\text{b}_0$) tương tự như việc học thuộc bảng cửu chương; và ($\text{c}_0$) về cơ bản là học thuộc bảng cửu chương theo chiều ngược lại. Các phép toán phức tạp hơn (a), (b), (c) trên các số có độ chính xác cao bây giờ có thể được thực hiện bằng cách sử dụng các thủ tục cộng, trừ, nhân và chia dài đơn giản mà trẻ em được dạy ở trường tiểu học. Trên thực tế, hầu hết các thuật toán mà chúng ta sẽ thảo luận trong phần này về cơ bản không gì khác hơn là sự cơ giới hóa các phép toán quen thuộc trên giấy và bút chì. Tất nhiên, chúng ta phải phát biểu các thuật toán chính xác hơn nhiều so với những gì từng được phát biểu ở lớp năm, và chúng ta cũng nên cố gắng giảm thiểu các yêu cầu về bộ nhớ máy tính và thời gian chạy.

Để tránh một cuộc thảo luận tẻ nhạt và các ký hiệu rườm rà, trước hết chúng ta sẽ giả sử rằng tất cả các số mà chúng ta xử lý đều là *không âm*. Công việc bổ sung để tính dấu, v.v., là khá trực tiếp, mặc dù cần phải cẩn thận đôi chút khi làm việc với các số bù trên các máy tính không sử dụng biểu diễn dấu-độ lớn (signed-magnitude). Những vấn đề như vậy sẽ được thảo luận ở gần cuối phần này.

Trước tiên là phép cộng, tất nhiên là rất đơn giản, nhưng đáng để nghiên cứu kỹ lưỡng vì những ý tưởng tương tự cũng xuất hiện trong các thuật toán khác.

**Thuật toán A** (*Cộng các số nguyên không âm*). Cho trước các số nguyên không âm $n$ chữ số $(u_{n-1} \dots u_1 u_0)_b$ và $(v_{n-1} \dots v_1 v_0)_b$, thuật toán này tạo ra tổng cơ số $b$ của chúng, $(w_n w_{n-1} \dots w_1 w_0)_b$. Ở đây $w_n$ là số nhớ, và nó sẽ luôn bằng $0$ hoặc $1$.
- **A1.** [Khởi tạo.] Đặt $j \leftarrow 0$, $k \leftarrow 0$. (Biến $j$ sẽ chạy qua các vị trí chữ số khác nhau, và biến $k$ sẽ theo dõi số nhớ tại mỗi bước.)
- **A2.** [Cộng các chữ số.] Đặt $w_j \leftarrow (u_j + v_j + k) \bmod b$, và $k \leftarrow \lfloor (u_j + v_j + k)/b \rfloor$. (Bằng quy nạp trên quá trình tính toán, chúng ta sẽ luôn có

$$u_j + v_j + k \le (b - 1) + (b - 1) + 1 < 2b.$$

  Như vậy $k$ được đặt thành $1$ hoặc $0$, tùy thuộc vào việc có xảy ra nhớ hay không; tương đương, $k \leftarrow [u_j + v_j + k \ge b]$.)
- **A3.** [Lặp theo $j$.] Tăng $j$ lên một. Bây giờ nếu $j < n$, quay lại bước A2; nếu không thì đặt $w_n \leftarrow k$ và kết thúc thuật toán. $\blacksquare$

Để xem chứng minh hình thức rằng Thuật toán A là đúng đắn, xem bài tập 4.

Một chương trình `MIX` cho quá trình cộng này có thể có dạng như sau:

**Chương trình A** (*Cộng các số nguyên không âm*). Đặt $\operatorname{LOC}(u_j) \equiv \text{U} + j$, $\operatorname{LOC}(v_j) \equiv \text{V} + j$, $\operatorname{LOC}(w_j) \equiv \text{W} + j$, $\text{rI1} \equiv j - n$, $\text{rA} \equiv k$, $\text{kích thước từ} \equiv b$, $\text{N} \equiv n$.

<!-- [Vol. 2 | Book Page 267 | PDF Page 279] -->

| Dòng | LOC | OP | ADDRESS | Số lần | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | | `ENN1` | `N` | $1$ | **A1. Khởi tạo.** $j \leftarrow 0$. |
| *02* | | `JOV` | `OFLO` | $1$ | Đảm bảo cờ tràn đã tắt. |
| *03* | `1H` | `ENTA` | `0` | $N + 1 - K$ | $k \leftarrow 0$. |
| *04* | | `J1Z` | `3F` | $N + 1 - K$ | Tới A3 nếu $j = n$. |
| *05* | `2H` | `ADD` | `U+N,1` | $N$ | **A2. Cộng các chữ số.** |
| *06* | | `ADD` | `V+N,1` | $N$ | |
| *07* | | `STA` | `W+N,1` | $N$ | |
| *08* | | `INC1` | `1` | $N$ | **A3. Lặp theo $j$.** $j \leftarrow j + 1$. |
| *09* | | `JNOV` | `1B` | $N$ | Nếu không tràn, đặt $k \leftarrow 0$. |
| *10* | | `ENTA` | `1` | $K$ | Ngược lại, đặt $k \leftarrow 1$. |
| *11* | | `J1N` | `2B` | $K$ | Tới A2 nếu $j < n$. |
| *12* | `3H` | `STA` | `W+N` | $1$ | Lưu số nhớ cuối cùng vào $w_n$. $\blacksquare$ |

Thời gian chạy của chương trình này là $10N + 6$ chu kỳ, không phụ thuộc vào số lần nhớ $K$. Đại lượng $K$ được phân tích chi tiết ở cuối phần này.

Có thể thực hiện nhiều sửa đổi đối với Thuật toán A, và chỉ một vài trong số đó được đề cập trong các bài tập bên dưới. Một chương viết về các tổng quát hóa của thuật toán này có thể mang tựa đề "Làm thế nào để thiết kế các mạch cộng cho một máy tính số."

Bài toán trừ tương tự như phép cộng, nhưng những điểm khác biệt rất đáng lưu ý:

**Thuật toán S** (*Trừ các số nguyên không âm*). Cho trước các số nguyên không âm $n$ chữ số $(u_{n-1} \dots u_1 u_0)_b \ge (v_{n-1} \dots v_1 v_0)_b$, thuật toán này tạo ra hiệu không âm cơ số $b$ của chúng, $(w_{n-1} \dots w_1 w_0)_b$.
- **S1.** [Khởi tạo.] Đặt $j \leftarrow 0$, $k \leftarrow 0$.
- **S2.** [Trừ các chữ số.] Đặt $w_j \leftarrow (u_j - v_j + k) \bmod b$, và $k \leftarrow \lfloor (u_j - v_j + k)/b \rfloor$. (Nói cách khác, $k$ được đặt thành $-1$ hoặc $0$, tùy thuộc vào việc có xảy ra mượn (borrow) hay không, cụ thể là liệu $u_j - v_j + k < 0$ hay không. Trong phép tính $w_j$, chúng ta phải có $-b = 0 - (b - 1) + (-1) \le u_j - v_j + k \le (b - 1) - 0 + 0 < b$; do đó $0 \le u_j - v_j + k + b < 2b$, và điều này gợi ý phương pháp cài đặt trên máy tính được giải thích dưới đây.)
- **S3.** [Lặp theo $j$.] Tăng $j$ lên một. Bây giờ nếu $j < n$, quay lại bước S2; nếu không thì kết thúc thuật toán. (Khi thuật toán kết thúc, chúng ta phải có $k = 0$; điều kiện $k = -1$ sẽ xảy ra khi và chỉ khi $(v_{n-1} \dots v_1 v_0)_b > (u_{n-1} \dots u_1 u_0)_b$, trái với các giả thiết đã cho. Xem bài tập 12.) $\blacksquare$

Trong một chương trình `MIX` để cài đặt phép trừ, thuận tiện nhất là giữ lại giá trị $1 + k$ thay vì $k$ trong suốt thuật toán, sao cho chúng ta có thể tính $u_j - v_j + (1 + k) + (b - 1)$ ở bước S2. (Hãy nhớ rằng $b$ là kích thước từ.) Điều này được minh họa trong đoạn mã sau đây.

**Chương trình S** (*Trừ các số nguyên không âm*). Chương trình này tương tự như mã trong Chương trình A, nhưng với $\text{rA} \equiv 1 + k$. Ở đây, cũng như trong các chương trình khác của phần này, ô nhớ `WM1` chứa hằng số $b - 1$, giá trị lớn nhất có thể lưu trữ được trong một từ `MIX`; xem Chương trình 4.2.3D, dòng 38–39.

| Dòng | LOC | OP | ADDRESS | Số lần | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | | `ENN1` | `N` | $1$ | **S1. Khởi tạo.** $j \leftarrow 0$. |
| *02* | | `JOV` | `OFLO` | $1$ | Đảm bảo cờ tràn đã tắt. |

<!-- [Vol. 2 | Book Page 268 | PDF Page 280] -->

| Dòng | LOC | OP | ADDRESS | Số lần | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *03* | `1H` | `J1Z` | `DONE` | $K + 1$ | Kết thúc nếu $j = n$. |
| *04* | | `ENTA` | `1` | $K$ | Đặt $k \leftarrow 0$. |
| *05* | `2H` | `ADD` | `U+N,1` | $N$ | **S2. Trừ các chữ số.** |
| *06* | | `SUB` | `V+N,1` | $N$ | Tính $u_j - v_j + k + b$. |
| *07* | | `ADD` | `WM1` | $N$ | |
| *08* | | `STA` | `W,1` | $N$ | (Có thể là không âm — minus zero) |
| *09* | | `INC1` | `1` | $N$ | **S3. Lặp theo $j$.** $j \leftarrow j + 1$. |
| *10* | | `JOV` | `1B` | $N$ | Nếu tràn, đặt $k \leftarrow 0$. |
| *11* | | `ENTA` | `0` | $N - K$ | Ngược lại đặt $k \leftarrow -1$. |
| *12* | | `J1N` | `2B` | $N - K$ | Quay lại S2 nếu $j < n$. |
| *13* | | `HLT` | `5` | | (Lỗi, $v > u$) $\blacksquare$ |

Thời gian chạy của chương trình này là $12N + 3$ chu kỳ, dài hơn một chút so với lượng thời gian tương ứng của Chương trình A.

Độc giả có thể tự hỏi liệu có đáng để có một chương trình con cộng-trừ kết hợp thay cho hai thuật toán A và S hay không. Nhưng việc kiểm tra mã cho thấy rằng nhìn chung tốt hơn là sử dụng hai chương trình con khác nhau, để các vòng lặp bên trong của các phép tính có thể được thực hiện nhanh nhất có thể, vì các chương trình này rất ngắn.

Bài toán tiếp theo của chúng ta là phép nhân, và ở đây chúng ta phát triển các ý tưởng đã sử dụng trong Thuật toán A xa hơn một chút:

**Thuật toán M** (*Nhân các số nguyên không âm*). Cho trước các số nguyên không âm $(u_{m-1} \dots u_1 u_0)_b$ và $(v_{n-1} \dots v_1 v_0)_b$, thuật toán này tạo ra tích cơ số $b$ của chúng $(w_{m+n-1} \dots w_1 w_0)_b$. (Phương pháp giấy và bút chì thông thường dựa trên việc tạo các tích riêng phần $(u_{m-1} \dots u_1 u_0) \times v_j$ trước, với $0 \le j < n$, rồi cộng các tích này lại với nhau cùng với các hệ số tỷ lệ thích hợp; nhưng trong máy tính, tốt nhất là thực hiện phép cộng đồng thời với phép nhân, như được mô tả trong thuật toán này.)
- **M1.** [Khởi tạo.] Đặt tất cả $w_{m-1}, w_{m-2}, \dots, w_0$ bằng không. Đặt $j \leftarrow 0$. (Nếu $w_{m-1}, \dots, w_0$ không được xóa về không trong bước này, hóa ra các bước dưới đây sẽ đặt

$$(w_{m+n-1} \dots w_0)_b \leftarrow (u_{m-1} \dots u_0)_b \times (v_{n-1} \dots v_0)_b + (w_{m-1} \dots w_0)_b.$$

  Phép toán nhân-và-cộng tổng quát hơn này thường rất hữu ích.)
- **M2.** [Số nhân bằng không?] Nếu $v_j = 0$, đặt $w_{j+m} \leftarrow 0$ và chuyển đến bước M6. (Phép kiểm tra này có thể tiết kiệm thời gian nếu có một cơ hội hợp lý là $v_j$ bằng không, nhưng nó có thể được bỏ qua mà không làm ảnh hưởng đến tính đúng đắn của thuật toán.)
- **M3.** [Khởi tạo $i$.] Đặt $i \leftarrow 0$, $k \leftarrow 0$.
- **M4.** [Nhân và cộng.] Đặt $t \leftarrow u_i \times v_j + w_{i+j} + k$; sau đó đặt $w_{i+j} \leftarrow t \bmod b$ và $k \leftarrow \lfloor t/b \rfloor$. (Ở đây số nhớ $k$ sẽ luôn nằm trong phạm vi $0 \le k < b$; xem bên dưới.)
- **M5.** [Lặp theo $i$.] Tăng $i$ lên một. Bây giờ nếu $i < m$, quay lại bước M4; nếu không thì đặt $w_{j+m} \leftarrow k$.
- **M6.** [Lặp theo $j$.] Tăng $j$ lên một. Bây giờ nếu $j < n$, quay lại bước M2; nếu không thì thuật toán kết thúc. $\blacksquare$

<!-- [Vol. 2 | Book Page 269 | PDF Page 281] -->

**Bảng 1**
PHÉP NHÂN $914$ VỚI $84$.

| Bước | $i$ | $j$ | $u_i$ | $v_j$ | $t$ | $w_4$ | $w_3$ | $w_2$ | $w_1$ | $w_0$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| M5 | $0$ | $0$ | $4$ | $4$ | $16$ | $.$ | $.$ | $0$ | $0$ | $6$ |
| M5 | $1$ | $0$ | $1$ | $4$ | $05$ | $.$ | $.$ | $0$ | $5$ | $6$ |
| M5 | $2$ | $0$ | $9$ | $4$ | $36$ | $.$ | $.$ | $6$ | $5$ | $6$ |
| M6 | $3$ | $0$ | $.$ | $4$ | $36$ | $.$ | $3$ | $6$ | $5$ | $6$ |
| M5 | $0$ | $1$ | $4$ | $8$ | $37$ | $.$ | $3$ | $6$ | $7$ | $6$ |
| M5 | $1$ | $1$ | $1$ | $8$ | $17$ | $.$ | $3$ | $7$ | $7$ | $6$ |
| M5 | $2$ | $1$ | $9$ | $8$ | $76$ | $.$ | $6$ | $7$ | $7$ | $6$ |
| M6 | $3$ | $1$ | $.$ | $8$ | $76$ | $7$ | $6$ | $7$ | $7$ | $6$ |

Thuật toán M được minh họa trong Bảng 1, giả sử rằng $b = 10$, bằng cách chỉ ra các trạng thái của phép tính khi bắt đầu các bước M5 và M6. Một chứng minh của Thuật toán M xuất hiện trong lời giải bài tập 14.

Hai bất đẳng thức

$$0 \le t < b^2, \qquad 0 \le k < b \tag{1}$$

là tối quan trọng để cài đặt hiệu quả thuật toán này, vì chúng chỉ ra thanh ghi cần lớn đến mức nào cho các phép tính. Các bất đẳng thức này có thể được chứng minh bằng quy nạp khi thuật toán tiến hành, vì nếu chúng ta có $k < b$ khi bắt đầu bước M4, chúng ta có

$$u_i \times v_j + w_{i+j} + k \le (b - 1) \times (b - 1) + (b - 1) + (b - 1) = b^2 - 1 < b^2.$$

Chương trình `MIX` sau đây cho thấy những cân nhắc cần thiết khi Thuật toán M được cài đặt trên máy tính. Việc lập mã cho bước M4 sẽ đơn giản hơn một chút nếu máy tính của chúng ta có một lệnh "nhân-và-cộng", hoặc nếu nó có một thanh ghi tích lũy độ dài gấp đôi cho phép cộng.

**Chương trình M** (*Nhân các số nguyên không âm*). Chương trình này tương tự như Chương trình A. $\text{rI1} \equiv i - m$, $\text{rI2} \equiv j - n$, $\text{rI3} \equiv i + j$, $\text{CONTENTS(CARRY)} \equiv k$.

| Dòng | LOC | OP | ADDRESS | Số lần | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | | `ENT1` | `M-1` | $1$ | **M1. Khởi tạo.** |
| *02* | | `JOV` | `OFLO` | $1$ | Đảm bảo cờ tràn đã tắt. |
| *03* | | `STZ` | `W,1` | $M$ | $w_{\text{rI1}} \leftarrow 0$. |
| *04* | | `DEC1` | `1` | $M$ | |
| *05* | | `J1NN` | `*-2` | $M$ | Lặp lại với $m > \text{rI1} \ge 0$. |
| *06* | | `ENN2` | `N` | $1$ | $j \leftarrow 0$. |
| *07* | `1H` | `LDX` | `V+N,2` | $N$ | **M2. Số nhân bằng không?** |
| *08* | | `JXZ` | `8F` | $N$ | Nếu $v_j = 0$, đặt $w_{j+m} \leftarrow 0$ và tới M6. |
| *09* | | `ENN1` | `M` | $N - Z$ | **M3. Khởi tạo $i$.** $i \leftarrow 0$. |
| *10* | | `ENT3` | `N,2` | $N - Z$ | $(i + j) \leftarrow j$. |
| *11* | | `ENTX` | `0` | $N - Z$ | $k \leftarrow 0$. |
| *12* | `2H` | `STX` | `CARRY` | $(N - Z)M$ | **M4. Nhân và cộng.** |
| *13* | | `LDA` | `U+M,1` | $(N - Z)M$ | |
| *14* | | `MUL` | `V+N,2` | $(N - Z)M$ | $\text{rAX} \leftarrow u_i \times v_j$. |
| *15* | | `SLC` | `5` | $(N - Z)M$ | Hoán đổi $\text{rA} \leftrightarrow \text{rX}$. |
| *16* | | `ADD` | `W,3` | $(N - Z)M$ | Cộng $w_{i+j}$ vào nửa dưới. |

<!-- [Vol. 2 | Book Page 270 | PDF Page 282] -->

| Dòng | LOC | OP | ADDRESS | Số lần | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *17* | | `JNOV` | `*+2` | $(N - Z)M$ | Có xảy ra tràn không? |
| *18* | | `INCX` | `1` | $K$ | Nếu có, nhớ $1$ vào nửa trên. |
| *19* | | `ADD` | `CARRY` | $(N - Z)M$ | Cộng $k$ vào nửa dưới. |
| *20* | | `JNOV` | `*+2` | $(N - Z)M$ | Có xảy ra tràn không? |
| *21* | | `INCX` | `1` | $K'$ | Nếu có, nhớ $1$ vào nửa trên. |
| *22* | | `STA` | `W,3` | $(N - Z)M$ | $w_{i+j} \leftarrow t \bmod b$. |
| *23* | | `INC1` | `1` | $(N - Z)M$ | **M5. Lặp theo $i$.** $i \leftarrow i + 1$. |
| *24* | | `INC3` | `1` | $(N - Z)M$ | $(i + j) \leftarrow (i + j) + 1$. |
| *25* | | `J1N` | `2B` | $(N - Z)M$ | Quay lại M4 với $\text{rX} = \lfloor t/b \rfloor$ nếu $i < m$. |
| *26* | `8H` | `STX` | `W+M+N,2` | $N$ | Đặt $w_{j+m} \leftarrow k$. |
| *27* | | `INC2` | `1` | $N$ | **M6. Lặp theo $j$.** $j \leftarrow j + 1$. |
| *28* | | `J2N` | `1B` | $N$ | Lặp lại cho đến khi $j = n$. $\blacksquare$ |

Thời gian thực thi của Chương trình M phụ thuộc vào số chữ số $M$ trong số bị nhân $u$; số chữ số $N$ trong số nhân $v$; số lượng chữ số không $Z$ trong số nhân; và số lần nhớ $K$ và $K'$ xảy ra trong quá trình cộng vào nửa dưới của tích khi tính $t$. Nếu chúng ta xấp xỉ cả $K$ và $K'$ bằng các giá trị hợp lý (mặc dù hơi bi quan) là $\frac{1}{2}(N - Z)M$, chúng ta thấy rằng tổng thời gian chạy lên tới $28MN + 4M + 10N + 3 - Z(28M + 3)$ chu kỳ. Nếu bước M2 bị xóa bỏ, thời gian chạy sẽ là $28MN + 4M + 7N + 3$ chu kỳ, vì vậy bước đó chỉ có lợi nếu mật độ các vị trí bằng không bên trong số nhân là $Z/N > 3/(28M + 3)$. Nếu số nhân được chọn hoàn toàn ngẫu nhiên, tỷ số $Z/N$ được kỳ vọng chỉ vào khoảng $1/b$, tức là cực kỳ nhỏ. Chúng ta kết luận rằng bước M2 thường *không* đáng giá, trừ khi $b$ nhỏ.

Thuật toán M không phải là cách nhanh nhất để nhân khi $m$ và $n$ lớn, mặc dù nó có ưu điểm là đơn giản. Các phương pháp nhanh hơn nhưng phức tạp hơn được thảo luận trong Mục 4.3.3; người ta có thể nhân các số nhanh hơn Thuật toán M ngay cả khi $m = n = 4$.

Thuật toán cuối cùng mà chúng ta quan tâm trong phần này là phép chia dài (long division), trong đó chúng ta muốn chia các số nguyên $(m + n)$ chữ số cho các số nguyên $n$ chữ số. Ở đây phương pháp giấy và bút chì thông thường bao hàm một mức độ phỏng đoán và sự khéo léo nhất định từ phía người thực hiện phép chia; chúng ta phải hoặc loại bỏ sự phỏng đoán này khỏi thuật toán hoặc phát triển một lý thuyết nào đó để giải thích nó cẩn thận hơn.

Suy ngẫm một chút về quá trình chia dài thông thường sẽ thấy rằng bài toán tổng quát phân rã thành các bước đơn giản hơn, mỗi bước là phép chia một số bị chia $(n + 1)$ chữ số $u$ cho số chia $n$ chữ số $v$, trong đó $0 \le u/v < b$; số dư $r$ sau mỗi bước nhỏ hơn $v$, vì vậy chúng ta có thể sử dụng đại lượng $rb + (\text{chữ số tiếp theo của số bị chia})$ làm $u$ mới trong bước kế tiếp. Ví dụ, nếu chúng ta được yêu cầu chia $3142$ cho $53$, trước hết chúng ta chia $314$ cho $53$, được $5$ và số dư là $49$; sau đó chúng ta chia $492$ cho $53$, được $9$ và số dư là $15$; như vậy chúng ta có thương là $59$ và số dư là $15$. Rõ ràng là cùng ý tưởng này hoạt động trong trường hợp tổng quát, và vì vậy việc tìm kiếm một thuật toán chia thích hợp của chúng ta quy về bài toán sau đây (Hình 6):

> *Cho $u = (u_n u_{n-1} \dots u_1 u_0)_b$ và $v = (v_{n-1} \dots v_1 v_0)_b$ là các số nguyên không âm trong ký hiệu cơ số $b$, trong đó $u/v < b$. Hãy tìm một thuật toán để xác định $q = \lfloor u/v \rfloor$.*

<!-- [Vol. 2 | Book Page 271 | PDF Page 283] -->

![Hình 6. Cần tìm: một cách để xác định q nhanh chóng.](../../assets/vol2/fig_04_06_wanted_q_rapidly.png)

Chúng ta có thể nhận xét rằng điều kiện $u/v < b$ tương đương với điều kiện $u/b < v$, vốn giống như $\lfloor u/b \rfloor < v$. Đây chỉ đơn giản là điều kiện $(u_n u_{n-1} \dots u_1)_b < (v_{n-1} v_{n-2} \dots v_0)_b$. Hơn nữa, nếu chúng ta viết $r = u - qv$, thì $q$ là số nguyên duy nhất sao cho $0 \le r < v$.

Cách tiếp cận hiển nhiên nhất cho bài toán này là đưa ra một phỏng đoán về $q$, dựa trên các chữ số có nghĩa nhất của $u$ và $v$. Không hiển nhiên rằng một phương pháp như vậy sẽ đủ tin cậy, nhưng nó rất đáng để khảo sát; do đó chúng ta hãy đặt

$$\hat{q} = \min\left(\left\lfloor \frac{u_n b + u_{n-1}}{v_{n-1}} \right\rfloor,\, b - 1\right). \tag{2}$$

Công thức này nói rằng $\hat{q}$ thu được bằng cách chia hai chữ số đầu tiên của $u$ cho chữ số đầu tiên của $v$; và nếu kết quả từ $b$ trở lên thì chúng ta có thể thay thế nó bằng $(b - 1)$.

Có một sự kiện đáng chú ý, mà bây giờ chúng ta sẽ khảo sát, đó là giá trị $\hat{q}$ này luôn là một xấp xỉ rất tốt cho câu trả lời mong muốn $q$, miễn là $v_{n-1}$ đủ lớn một cách hợp lý. Để phân tích xem $\hat{q}$ gần với $q$ đến mức nào, trước hết chúng ta sẽ chứng minh rằng $\hat{q}$ không bao giờ quá nhỏ.

**Định lý A.** *Theo ký hiệu ở trên, $\hat{q} \ge q$.*

*Chứng minh.* Vì $q \le b - 1$, định lý chắc chắn đúng nếu $\hat{q} = b - 1$. Ngược lại chúng ta có $\hat{q} = \lfloor (u_n b + u_{n-1})/v_{n-1} \rfloor$, do đó $\hat{q} v_{n-1} \ge u_n b + u_{n-1} - v_{n-1} + 1$. Suy ra rằng

$$\begin{aligned}
u - \hat{q}v &\le u - \hat{q}v_{n-1} b^{n-1} \\
&\le u_n b^n + \dots + u_0 - (u_n b^n + u_{n-1} b^{n-1} - v_{n-1} b^{n-1} + b^{n-1}) \\
&= u_{n-2} b^{n-2} + \dots + u_0 - b^{n-1} + v_{n-1} b^{n-1} < v_{n-1} b^{n-1} \le v.
\end{aligned}$$

Vì $u - \hat{q}v < v$, chúng ta phải có $\hat{q} \ge q$. $\blacksquare$

Bây giờ chúng ta sẽ chứng minh rằng $\hat{q}$ không thể lớn hơn $q$ nhiều trong các tình huống thực tế. Giả sử rằng $\hat{q} \ge q + 3$. Chúng ta có

$$\hat{q} \le \frac{u_n b + u_{n-1}}{v_{n-1}} = \frac{u_n b^n + u_{n-1} b^{n-1}}{v_{n-1} b^{n-1}} \le \frac{u}{v_{n-1} b^{n-1}} < \frac{u}{v - b^{n-1}}.$$

(Trường hợp $v = b^{n-1}$ là không thể, vì nếu $v = (100 \dots 0)_b$ thì $q = \hat{q}$.) Hơn nữa, hệ thức $q > (u/v) - 1$ kéo theo rằng

$$3 \le \hat{q} - q < \frac{u}{v - b^{n-1}} - \frac{u}{v} + 1 = \frac{u}{v}\left(\frac{b^{n-1}}{v - b^{n-1}}\right) + 1.$$

Do đó

$$\frac{u}{v} > 2\left(\frac{v - b^{n-1}}{b^{n-1}}\right) \ge 2(v_{n-1} - 1).$$

<!-- [Vol. 2 | Book Page 272 | PDF Page 284] -->

Cuối cùng, vì $b - 4 \ge \hat{q} - 3 \ge q = \lfloor u/v \rfloor \ge 2(v_{n-1} - 1)$, chúng ta có $v_{n-1} < \lfloor b/2 \rfloor$. Điều này chứng minh kết quả mà chúng ta tìm kiếm:

**Định lý B.** *Nếu $v_{n-1} \ge \lfloor b/2 \rfloor$, thì $\hat{q} - 2 \le q \le \hat{q}$.* $\blacksquare$

Phần quan trọng nhất của định lý này là *kết luận độc lập với $b$*; bất kể cơ số lớn đến đâu, thương thử $\hat{q}$ sẽ không bao giờ sai lệch quá $2$.

Điều kiện $v_{n-1} \ge \lfloor b/2 \rfloor$ rất giống với một yêu cầu chuẩn hóa; trên thực tế, nó chính xác là điều kiện chuẩn hóa nhị phân dấu phẩy động trong một máy tính nhị phân. Một cách đơn giản để đảm bảo rằng $v_{n-1}$ đủ lớn là nhân cả $u$ và $v$ với $\lfloor (b - 1)/v_{n-1} \rfloor$; việc này không làm thay đổi giá trị của $u/v$, cũng không làm tăng số chữ số trong $v$, và bài tập 23 chứng minh rằng nó sẽ luôn làm cho giá trị mới của $v_{n-1}$ đủ lớn. (Một cách khác để chuẩn hóa số chia được thảo luận trong bài tập 28.)

Bây giờ khi chúng ta đã trang bị cho mình tất cả những sự kiện này, chúng ta đã ở vào vị thế có thể viết thuật toán chia dài mong muốn. Thuật toán này sử dụng một lựa chọn $\hat{q}$ được cải tiến đôi chút trong bước D3, đảm bảo rằng $q = \hat{q}$ hoặc $\hat{q} - 1$; trên thực tế, lựa chọn $\hat{q}$ cải tiến được thực hiện ở đây hầu như luôn luôn chính xác.

**Thuật toán D** (*Chia các số nguyên không âm*). Cho trước các số nguyên không âm $u = (u_{m+n-1} \dots u_1 u_0)_b$ và $v = (v_{n-1} \dots v_1 v_0)_b$, trong đó $v_{n-1} \ne 0$ và $n > 1$, chúng ta tạo ra thương cơ số $b$ là $\lfloor u/v \rfloor = (q_m q_{m-1} \dots q_0)_b$ và số dư $u \bmod v = (r_{n-1} \dots r_1 r_0)_b$. (Khi $n = 1$, nên sử dụng thuật toán đơn giản hơn của bài tập 16.)
- **D1.** [Chuẩn hóa.] Đặt $d \leftarrow \lfloor (b - 1)/v_{n-1} \rfloor$. Sau đó đặt $(u_{m+n} u_{m+n-1} \dots u_1 u_0)_b$ bằng $(u_{m+n-1} \dots u_1 u_0)_b$ nhân với $d$; tương tự, đặt $(v_{n-1} \dots v_1 v_0)_b$ bằng $(v_{n-1} \dots v_1 v_0)_b$ nhân với $d$. (Hãy chú ý việc đưa thêm một vị trí chữ số mới $u_{m+n}$ vào bên trái của $u_{m+n-1}$; nếu $d = 1$, tất cả những gì chúng ta cần làm trong bước này là đặt $u_{m+n} \leftarrow 0$. Trên một máy tính nhị phân, có thể thích hợp hơn nếu chọn $d$ là một lũy thừa của $2$ thay vì sử dụng giá trị được gợi ý ở đây; bất kỳ giá trị nào của $d$ dẫn đến $v_{n-1} \ge \lfloor b/2 \rfloor$ đều sẽ đủ. Xem thêm bài tập 37.)
- **D2.** [Khởi tạo $j$.] Đặt $j \leftarrow m$. (Vòng lặp theo $j$, từ bước D2 đến D7, về cơ bản sẽ là một phép chia $(u_{j+n} \dots u_{j+1} u_j)_b$ cho $(v_{n-1} \dots v_1 v_0)_b$ để thu được một chữ số thương đơn lẻ $q_j$; xem Hình 6.)
- **D3.** [Tính $\hat{q}$.] Đặt $\hat{q} \leftarrow \lfloor (u_{j+n} b + u_{j+n-1})/v_{n-1} \rfloor$ và gọi $\hat{r}$ là số dư, $(u_{j+n} b + u_{j+n-1}) \bmod v_{n-1}$. Bây giờ kiểm tra xem $\hat{q} = b$ hoặc $\hat{q} v_{n-2} > b\hat{r} + u_{j+n-2}$ hay không; nếu đúng, giảm $\hat{q}$ đi $1$, tăng $\hat{r}$ thêm $v_{n-1}$, và lặp lại phép kiểm tra này nếu $\hat{r} < b$. (Phép kiểm tra trên $v_{n-2}$ xác định ở tốc độ cao hầu hết các trường hợp trong đó giá trị thử $\hat{q}$ lớn hơn một đơn vị so với mức cần thiết, và nó loại bỏ *tất cả* các trường hợp mà $\hat{q}$ lớn hơn hai đơn vị; xem các bài tập 19, 20, 21.)
- **D4.** [Nhân và trừ.] Thay thế $(u_{j+n} u_{j+n-1} \dots u_j)_b$ bằng

$$(u_{j+n} u_{j+n-1} \dots u_j)_b \;-\; \hat{q}\,(v_{n-1} \dots v_1 v_0)_b.$$

  Phép tính này (tương tự như các bước M3, M4, và M5 của Thuật toán M) bao gồm một phép nhân đơn giản với một số một chữ số, kết hợp với

<!-- [Vol. 2 | Book Page 273 | PDF Page 285] -->

![Hình 7. Phép chia dài.](../../assets/vol2/fig_04_07_long_division.png)

  một phép trừ. Các chữ số $(u_{j+n}, u_{j+n-1}, \dots, u_j)$ cần được giữ dương; nếu kết quả của bước này thực sự âm, $(u_{j+n} u_{j+n-1} \dots u_j)_b$ cần được để lại dưới dạng giá trị thực cộng với $b^{n+1}$, cụ thể là phần bù $b$ của giá trị thực, và một "số mượn" (borrow) sang bên trái cần được ghi nhớ.
- **D5.** [Kiểm tra số dư.] Đặt $q_j \leftarrow \hat{q}$. Nếu kết quả của bước D4 là âm, chuyển đến bước D6; nếu không thì tiếp tục đến bước D7.
- **D6.** [Cộng trả lại.] (Xác suất để bước này cần thiết là rất nhỏ, chỉ cỡ $2/b$, như được chỉ ra trong bài tập 21; do đó dữ liệu kiểm thử để kích hoạt bước này cần được thiết kế riêng khi gỡ lỗi.) Giảm $q_j$ đi $1$, và cộng $(0 v_{n-1} \dots v_1 v_0)_b$ vào $(u_{j+n} u_{j+n-1} \dots u_{j+1} u_j)_b$. (Một số nhớ sẽ xảy ra ở bên trái của $u_{j+n}$, và nó cần được bỏ qua vì nó triệt tiêu với số mượn đã xảy ra trong D4.)
- **D7.** [Lặp theo $j$.] Giảm $j$ đi một. Bây giờ nếu $j \ge 0$, quay lại D3.
- **D8.** [Phi chuẩn hóa.] Bây giờ $(q_m \dots q_1 q_0)_b$ là thương mong muốn, và số dư mong muốn có thể thu được bằng cách chia $(u_{n-1} \dots u_1 u_0)_b$ cho $d$. $\blacksquare$

Biểu diễn của Thuật toán D dưới dạng một chương trình `MIX` có một số điểm thú vị:

**Chương trình D** (*Chia các số nguyên không âm*). Các quy ước của chương trình này tương tự như Chương trình A; $\text{rI1} \equiv i - n$, $\text{rI2} \equiv j$, $\text{rI3} \equiv i + j$.

| Dòng | LOC | OP | ADDRESS | Số lần | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *001* | `D1` | `JOV` | `OFLO` | $1$ | **D1. Chuẩn hóa.** |
| $\dots$ | | | | | (Xem bài tập 25) |
| *035* | `D2` | `ENT2` | `M` | $1$ | **D2. Khởi tạo $j$.** $j \leftarrow m$. |
| *036* | | `STZ` | `V+N` | $1$ | Đặt $v_n \leftarrow 0$, để thuận tiện trong D4. |
| *037* | `D3` | `LDA` | `U+N,2(1:5)` | $M + 1$ | **D3. Tính $\hat{q}$.** |
| *038* | | `LDX` | `U+N-1,2` | $M + 1$ | $\text{rAX} \leftarrow u_{j+n} b + u_{j+n-1}$. |
| *039* | | `DIV` | `V+N-1` | $M + 1$ | $\text{rA} \leftarrow \lfloor \text{rAX} / v_{n-1} \rfloor$. |
| *040* | | `JOV` | `1F` | $M + 1$ | Nhảy nếu $\text{thương} = b$. |
| *041* | | `STA` | `QHAT` | $M + 1$ | $\hat{q} \leftarrow \text{rA}$. |
| *042* | | `STX` | `RHAT` | $M + 1$ | $\hat{r} \leftarrow u_{j+n} b + u_{j+n-1} - \hat{q} v_{n-1}$ |
| *043* | | `JMP` | `2F` | $M + 1$ | $\quad = (u_{j+n} b + u_{j+n-1}) \bmod v_{n-1}$. |

<!-- [Vol. 2 | Book Page 274 | PDF Page 286] -->

| Dòng | LOC | OP | ADDRESS | Số lần | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *044* | `1H` | `LDX` | `WM1` | | $\text{rX} \leftarrow b - 1$. |
| *045* | | `LDA` | `U+B-1,2` | | $\text{rA} \leftarrow u_{j+n-1}$. (Ở đây $u_{j+n} = v_{n-1}$.) |
| *046* | | `JMP` | `4F` | | |
| *047* | `3H` | `LDX` | `QHAT` | $E$ | |
| *048* | | `DECX` | `1` | $E$ | Giảm $\hat{q}$ đi một. |
| *049* | | `LDA` | `RHAT` | $E$ | Điều chỉnh $\hat{r}$ tương ứng: |
| *050* | `4H` | `STX` | `QHAT` | $E$ | $\hat{q} \leftarrow \text{rX}$. |
| *051* | | `ADD` | `V+N-1` | $E$ | $\text{rA} \leftarrow \hat{r} + v_{n-1}$. |
| *052* | | `JOV` | `D4` | $E$ | (Nếu $\hat{r}$ sẽ $\ge b$, $\hat{q} v_{n-2}$ sẽ $< \hat{r} b$.) |
| *053* | | `STA` | `RHAT` | $E$ | $\hat{r} \leftarrow \text{rA}$. |
| *054* | | `LDA` | `QHAT` | $E$ | |
| *055* | `2H` | `MUL` | `V+N-2` | $M + E + 1$ | |
| *056* | | `CMPA` | `RHAT` | $M + E + 1$ | Kiểm tra xem $\hat{q} v_{n-2} \le \hat{r} b + u_{j+n-2}$. |
| *057* | | `JL` | `D4` | $M + E + 1$ | |
| *058* | | `JG` | `3B` | $E$ | |
| *059* | | `CMPX` | `U+N-2,2` | | |
| *060* | | `JG` | `3B` | | Nếu không, $\hat{q}$ quá lớn. |
| *061* | `D4` | `ENTX` | `1` | $M + 1$ | **D4. Nhân và trừ.** |
| *062* | | `ENN1` | `N` | $M + 1$ | $i \leftarrow 0$. |
| *063* | | `ENT3` | `0,2` | $M + 1$ | $(i + j) \leftarrow j$. |
| *064* | `2H` | `STX` | `CARRY` | $(M + 1)(N + 1)$ | (Ở đây $1 - b < \text{rX} \le +1$.) |
| *065* | | `LDAN` | `V+N,1` | $(M + 1)(N + 1)$ | |
| *066* | | `MUL` | `QHAT` | $(M + 1)(N + 1)$ | $\text{rAX} \leftarrow -\hat{q} v_i$. |
| *067* | | `SLC` | `5` | $(M + 1)(N + 1)$ | Hoán đổi $\text{rA} \leftrightarrow \text{rX}$. |
| *068* | | `ADD` | `CARRY` | $(M + 1)(N + 1)$ | Cộng phần đóng góp từ |
| *069* | | `JNOV` | `*+2` | $(M + 1)(N + 1)$ | $\quad$ chữ số bên phải, cộng $1$. |
| *070* | | `DECX` | `1` | $K$ | Nếu tổng $\le -b$, nhớ $-1$. |
| *071* | | `ADD` | `U,3` | $(M + 1)(N + 1)$ | Cộng $u_{i+j}$. |
| *072* | | `ADD` | `WM1` | $(M + 1)(N + 1)$ | Cộng $b - 1$ để ép dấu $+$. |
| *073* | | `JNOV` | `*+2` | $(M + 1)(N + 1)$ | Nếu không tràn, nhớ $-1$. |
| *074* | | `INCX` | `1` | $K'$ | $\text{rX} \equiv \text{số nhớ} + 1$. |
| *075* | | `STA` | `U,3` | $(M + 1)(N + 1)$ | $u_{i+j} \leftarrow \text{rA}$ (có thể là không âm). |
| *076* | | `INC1` | `1` | $(M + 1)(N + 1)$ | |
| *077* | | `INC3` | `1` | $(M + 1)(N + 1)$ | |
| *078* | | `J1NP` | `2B` | $(M + 1)(N + 1)$ | Lặp lại với $0 \le i \le n$. |
| *079* | `D5` | `LDA` | `QHAT` | $M + 1$ | **D5. Kiểm tra số dư.** |
| *080* | | `STA` | `Q,2` | $M + 1$ | Đặt $q_j \leftarrow \hat{q}$. |
| *081* | | `JXP` | `D7` | $M + 1$ | (Ở đây $\text{rX} = 0$ hoặc $1$, vì $v_n = 0$.) |
| *082* | `D6` | `DECA` | `1` | | **D6. Cộng trả lại.** |
| *083* | | `STA` | `Q,2` | | Đặt $q_j \leftarrow \hat{q} - 1$. |
| *084* | | `ENN1` | `N` | | $i \leftarrow 0$. |
| *085* | | `ENT3` | `0,2` | | $(i + j) \leftarrow j$. |
| *086* | `1H` | `ENTA` | `0` | | (Về cơ bản đây là Chương trình A.) |
| *087* | `2H` | `ADD` | `U,3` | | |
| *088* | | `ADD` | `V+N,1` | | |
| *089* | | `STA` | `U,3` | | |
| *090* | | `INC1` | `1` | | |
| *091* | | `INC3` | `1` | | |
| *092* | | `JNOV` | `1B` | | |

<!-- [Vol. 2 | Book Page 275 | PDF Page 287] -->

| Dòng | LOC | OP | ADDRESS | Số lần | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *093* | | `ENTA` | `1` | | |
| *094* | | `J1NP` | `2B` | | |
| *095* | `D7` | `DEC2` | `1` | $M + 1$ | **D7. Lặp theo $j$.** |
| *096* | | `J2NN` | `D3` | $M + 1$ | Lặp lại với $m \ge j \ge 0$. |
| *097* | `D8` | $\dots$ | | | (Xem bài tập 26) $\blacksquare$ |

Hãy lưu ý các phép tính và quyết định trông có vẻ khá phức tạp của bước D3 có thể được xử lý dễ dàng như thế nào bên trong máy. Cũng hãy chú ý rằng chương trình cho bước D4 tương tự như Chương trình M, ngoại trừ việc các ý tưởng của Chương trình S cũng đã được kết hợp vào.

Thời gian chạy của Chương trình D có thể được ước lượng bằng cách xem xét các đại lượng $M$, $N$, $E$, $K$, và $K'$ được hiển thị trong chương trình. (Các đại lượng này bỏ qua một số tình huống chỉ xảy ra với xác suất rất thấp; ví dụ, chúng ta có thể giả sử rằng các dòng 044–046, 059–060, và bước D6 không bao giờ được thực thi.) Ở đây $M + 1$ là số từ trong thương; $N$ là số từ trong số chia; $E$ là số lần $\hat{q}$ được điều chỉnh giảm xuống ở bước D3; $K$ và $K'$ là số lần một số điều chỉnh số nhớ nhất định được thực hiện trong vòng lặp nhân-trừ. Nếu chúng ta giả sử rằng $K + K'$ xấp xỉ $(N + 1)(M + 1)$, và $E$ xấp xỉ $\frac{1}{2}M$, chúng ta thu được tổng thời gian chạy xấp xỉ $30MN + 30N + 89M + 106$ chu kỳ, cộng thêm $67N + 235M + 4$ nữa nếu $d > 1$. (Các đoạn chương trình của bài tập 25 và 26 được tính gộp vào các tổng này.) Khi $M$ và $N$ lớn, thời gian này chỉ dài hơn khoảng bảy phần trăm so với thời gian mà Chương trình M cần để nhân thương với số chia.

Khi cơ số $b$ tương đối nhỏ, sao cho $b^2$ nhỏ hơn kích thước từ của máy tính, phép chia đa độ chính xác có thể được tăng tốc bằng cách không rút gọn các chữ số riêng lẻ của các kết quả trung gian về phạm vi $[0 \mathinner{\ldotp\ldotp} b)$; xem D. M. Smith, *Math. Comp.* **65** (1996), 157–163. Bình luận sâu hơn về Thuật toán D xuất hiện trong các bài tập ở cuối phần này.

Người ta có thể gỡ lỗi các chương trình cho số học đa độ chính xác bằng cách sử dụng các chương trình con nhân và cộng để kiểm tra kết quả của chương trình con chia, v.v. Loại dữ liệu kiểm thử sau đây đôi khi rất hữu ích:

$$(t^m - 1)(t^n - 1) = t^{m+n} - t^n - t^m + 1.$$

Nếu $m < n$, số này có khai triển cơ số $t$ là

$$\underbrace{(t - 1) \quad \dots \quad (t - 1)}_{m - 1 \text{ chữ số}} \quad (t - 2) \quad \underbrace{(t - 1) \quad \dots \quad (t - 1)}_{n - m \text{ chữ số}} \quad \underbrace{0 \quad \dots \quad 0}_{m - 1 \text{ chữ số}} \quad 1;$$

ví dụ, $(10^3 - 1)(10^8 - 1) = 99899999001$. Trong trường hợp của Chương trình D, cũng cần phải tìm một số ca kiểm thử làm cho các phần hiếm khi được thực thi của chương trình được chạy thử; một số phần của chương trình đó có lẽ sẽ không bao giờ được kiểm thử ngay cả khi thử một triệu ca kiểm thử ngẫu nhiên. (Xem bài tập 22.)

Bây giờ khi chúng ta đã thấy cách thao tác với các số biểu diễn theo dấu-độ lớn, chúng ta hãy xem xét cách tiếp cận nào nên được thực hiện đối với cùng các bài toán đó khi một máy tính với ký hiệu bù đang được sử dụng. Đối với ký hiệu bù hai và bù một, thường tốt nhất là chọn cơ số $b$ bằng *một nửa*

<!-- [Vol. 2 | Book Page 276 | PDF Page 288] -->

kích thước từ; như vậy đối với một từ máy tính $32$-bit chúng ta sẽ sử dụng $b = 2^{31}$ trong các thuật toán ở trên. Bit dấu của tất cả các từ ngoại trừ từ có nghĩa nhất của một số đa độ chính xác sẽ bằng không, để không có sự hiệu chỉnh dấu bất thường nào diễn ra trong các phép toán nhân và chia của máy tính. Trên thực tế, ý nghĩa cơ bản của ký hiệu bù đòi hỏi chúng ta phải coi tất cả các từ ngoại trừ từ có nghĩa nhất là không âm. Ví dụ, giả sử một từ $8$-bit, số bù hai

$$11011111 \quad 11111110 \quad 11010111$$

(trong đó bit dấu chỉ được hiển thị ở từ có nghĩa nhất) được hiểu đúng đắn là

$$-2^{21} + (1011111)_2 \cdot 2^{14} + (1111110)_2 \cdot 2^7 + (1101011)_2.$$

Mặt khác, một số máy tính nhị phân làm việc với ký hiệu bù hai cũng cung cấp cả số học không dấu thực sự. Ví dụ, gọi $x$ và $y$ là các toán hạng $32$-bit. Một máy tính có thể coi chúng là các số bù hai trong phạm vi $-2^{31} \le x, y < 2^{31}$, hoặc là các số không dấu trong phạm vi $0 \le x, y < 2^{32}$. Nếu chúng ta bỏ qua tràn số, tổng $32$-bit $(x + y) \bmod 2^{32}$ là như nhau dưới cả hai cách diễn giải; nhưng tràn số xảy ra trong các hoàn cảnh khác nhau khi chúng ta thay đổi phạm vi giả định. Nếu máy tính cho phép tính dễ dàng bit nhớ $\lfloor (x + y)/2^{32} \rfloor$ trong cách diễn giải không dấu, và nếu nó cung cấp tích $64$-bit đầy đủ của các số nguyên không dấu $32$-bit, chúng ta có thể sử dụng $b = 2^{32}$ thay vì $b = 2^{31}$ trong các thuật toán độ chính xác cao của mình.

Phép cộng các số có dấu dễ hơn một chút khi các ký hiệu bù được sử dụng, vì chương trình con để cộng các số nguyên không âm $n$ chữ số có thể được sử dụng cho các số nguyên $n$ chữ số tùy ý; dấu chỉ xuất hiện ở từ đầu tiên, vì vậy các từ ít có nghĩa hơn có thể được cộng lại với nhau bất kể dấu thực tế là gì. (Tuy nhiên, cần phải chú ý đặc biệt đến số nhớ ngoài cùng bên trái khi sử dụng ký hiệu bù một; nó phải được cộng vào từ ít có nghĩa nhất, và có thể được lan truyền tiếp sang bên trái.) Tương tự, chúng ta thấy rằng phép trừ các số có dấu đơn giản hơn một chút với ký hiệu bù. Mặt khác, phép nhân và phép chia dường như được thực hiện dễ dàng nhất bằng cách làm việc với các đại lượng không âm và thực hiện các phép lấy bù thích hợp trước đó để đảm bảo rằng cả hai toán hạng đều không âm. Có thể tránh được việc lấy bù này bằng cách nghĩ ra một số mẹo để làm việc trực tiếp với các số âm trong ký hiệu bù, và không khó để thấy điều này có thể được thực hiện như thế nào trong phép nhân độ chính xác kép; nhưng cần cẩn thận để không làm chậm các vòng lặp bên trong của các chương trình con khi đòi hỏi độ chính xác cao.

Bây giờ chúng ta hãy chuyển sang phân tích đại lượng $K$ nảy sinh trong Chương trình A, cụ thể là số lần nhớ xảy ra khi hai số $n$ chữ số được cộng với nhau. Mặc dù $K$ không có ảnh hưởng đến tổng thời gian chạy của Chương trình A, nó có ảnh hưởng đến thời gian chạy của các chương trình tương ứng với Chương trình A xử lý các ký hiệu bù, và bản thân việc phân tích nó rất thú vị như một ứng dụng quan trọng của các hàm sinh.

Giả sử rằng $u$ và $v$ là các số nguyên ngẫu nhiên độc lập $n$ chữ số, được phân phối đều trong phạm vi $0 \le u, v < b^n$. Gọi $p_{nk}$ là xác suất để có đúng $k$ lần nhớ xảy ra trong phép cộng $u$ với $v$, *và* một trong những lần nhớ này xảy ra

<!-- [Vol. 2 | Book Page 277 | PDF Page 289] -->

ở vị trí có nghĩa nhất (sao cho $u + v \ge b^n$). Tương tự, gọi $q_{nk}$ là xác suất để có đúng $k$ lần nhớ xảy ra, nhưng không có lần nhớ nào ở vị trí có nghĩa nhất. Khi đó không khó để thấy rằng, với mọi $k$ và $n$,

$$\begin{aligned}
p_{0k} &= 0, & p_{(n+1)(k+1)} &= \frac{b + 1}{2b} p_{nk} + \frac{b - 1}{2b} q_{nk}, \\
q_{0k} &= \delta_{0k}, & q_{(n+1)k} &= \frac{b - 1}{2b} p_{nk} + \frac{b + 1}{2b} q_{nk};
\end{aligned} \tag{3}$$

điều này xảy ra bởi vì $(b - 1)/2b$ là xác suất để $u_{n-1} + v_{n-1} \ge b$ và $(b + 1)/2b$ là xác suất để $u_{n-1} + v_{n-1} + 1 \ge b$, khi $u_{n-1}$ và $v_{n-1}$ là các số nguyên được phân phối độc lập và đều trong phạm vi $0 \le u_{n-1}, v_{n-1} < b$.

Để thu được thêm thông tin về các đại lượng $p_{nk}$ và $q_{nk}$ này, chúng ta thiết lập các hàm sinh

$$P(z, t) = \sum_{k, n} p_{nk} z^k t^n, \qquad Q(z, t) = \sum_{k, n} q_{nk} z^k t^n. \tag{4}$$

Từ $(3)$ chúng ta có các hệ thức cơ bản

$$\begin{aligned}
P(z, t) &= zt \left(\frac{b + 1}{2b} P(z, t) + \frac{b - 1}{2b} Q(z, t)\right), \\
Q(z, t) &= 1 + t \left(\frac{b - 1}{2b} P(z, t) + \frac{b + 1}{2b} Q(z, t)\right).
\end{aligned}$$

Hai phương trình này dễ dàng giải được đối với $P(z, t)$ và $Q(z, t)$; và nếu chúng ta đặt

$$G(z, t) = P(z, t) + Q(z, t) = \sum_n G_n(z) t^n,$$

trong đó $G_n(z)$ là hàm sinh cho tổng số lần nhớ khi các số $n$ chữ số được cộng với nhau, chúng ta tìm được

$$G(z, t) = (b - zt) / p(z, t), \qquad \text{trong đó } p(z, t) = b - \frac{1}{2}(1 + b)(1 + z)t + zt^2. \tag{5}$$

Lưu ý rằng $G(1, t) = 1/(1 - t)$, và điều này khớp với sự kiện là $G_n(1)$ phải bằng $1$ (nó là tổng của tất cả các xác suất khả dĩ). Lấy đạo hàm riêng của $(5)$ theo $z$, chúng ta tìm được

$$\begin{aligned}
\frac{\partial G}{\partial z} &= \sum_n G'_n(z) t^n = \frac{-t}{p(z, t)} + \frac{t(b - zt)(b + 1 - 2t)}{2 p(z, t)^2}; \\
\frac{\partial^2 G}{\partial z^2} &= \sum_n G''_n(z) t^n = \frac{-t^2(b + 1 - 2t)}{p(z, t)^2} + \frac{t^2(b - zt)(b + 1 - 2t)^2}{2 p(z, t)^3}.
\end{aligned}$$

Bây giờ chúng ta hãy đặt $z = 1$ và khai triển thành các phân thức đơn giản:

$$\begin{aligned}
\sum_n G'_n(1) t^n &= \frac{t}{2} \left(\frac{1}{(1 - t)^2} - \frac{1}{(b - 1)(1 - t)} + \frac{1}{(b - 1)(b - t)}\right), \\
\sum_n G''_n(1) t^n &= \frac{t^2}{2} \left(\frac{1}{(1 - t)^3} - \frac{1}{(b - 1)^2(1 - t)} + \frac{1}{(b - 1)^2(b - t)} + \frac{1}{(b - 1)(b - t)^2}\right).
\end{aligned}$$

<!-- [Vol. 2 | Book Page 278 | PDF Page 290] -->

Suy ra rằng số lần nhớ trung bình, tức giá trị kỳ vọng của $K$, là

$$G'_n(1) = \frac{1}{2}\left(n - \frac{1}{b - 1}\left(1 - \left(\frac{1}{b}\right)^n\right)\right); \tag{6}$$

phương sai là

$$\begin{aligned}
G''_n(1) &+ G'_n(1) - G'_n(1)^2 \\
&= \frac{1}{4}\left(n + \frac{2n}{b - 1} - \frac{2b + 1}{(b - 1)^2} + \frac{2b + 2}{(b - 1)^2}\left(\frac{1}{b}\right)^n - \frac{1}{(b - 1)^2}\left(\frac{1}{b}\right)^{2n}\right).
\end{aligned} \tag{7}$$

Vì vậy số lần nhớ chỉ nhỏ hơn $\frac{1}{2}n$ một chút dưới các giả định này.

#### Lịch sử và thư mục tài liệu

Lịch sử ban đầu của các thuật toán cổ điển được mô tả trong phần này được để lại như một dự án thú vị cho độc giả, và chỉ có lịch sử cài đặt chúng trên máy tính mới được điểm lại ở đây.

Việc sử dụng $10^n$ làm một cơ số giả định khi nhân các số lớn trên một máy tính để bàn đã được thảo luận bởi D. N. Lehmer và J. P. Ballantine, *AMM* **30** (1923), 67–69.

Số học độ chính xác kép trên các máy tính số lần đầu tiên được khảo sát bởi J. von Neumann và H. H. Goldstine trong các ghi chú nhập môn về lập trình của họ, được xuất bản lần đầu vào năm 1947 [J. von Neumann, *Collected Works* **5**, 142–151]. Các Định lý A và B ở trên là của D. A. Pope và M. L. Stein [*CACM* **3** (1960), 652–654], bài báo của họ cũng chứa một thư mục tài liệu về các công trình trước đó liên quan đến các chương trình con độ chính xác kép. Những cách khác để chọn thương thử $\hat{q}$ đã được thảo luận bởi A. G. Cox và H. A. Luther, *CACM* **4** (1961), 353 [chia cho $v_{n-1} + 1$ thay vì $v_{n-1}$], và bởi M. L. Stein, *CACM* **7** (1964), 472–474 [chia cho $v_{n-1}$ hoặc $v_{n-1} + 1$ tùy theo độ lớn của $v_{n-2}$]; E. V. Krishnamurthy [*CACM* **8** (1965), 179–181] đã chỉ ra rằng việc kiểm tra số dư độ chính xác đơn trong phương pháp sau dẫn đến một cải tiến so với Định lý B. Krishnamurthy và Nandi [*CACM* **10** (1967), 809–813] đã đề xuất một cách để thay thế các phép toán chuẩn hóa và phi chuẩn hóa của Thuật toán D bằng một phép tính $\hat{q}$ dựa trên một vài chữ số đứng đầu của các toán hạng. G. E. Collins và D. R. Musser đã thực hiện một phân tích thú vị về thuật toán Pope và Stein nguyên thủy [*Information Processing Letters* **6** (1977), 151–155].

Một số cách tiếp cận thay thế cho phép chia cũng đã được đề xuất:
- 1) "Phép chia Fourier" [J. Fourier, *Analyse des Équations Déterminées* (Paris: 1831), §2.21]. Phương pháp này, vốn thường được sử dụng trên các máy tính để bàn, về cơ bản thu được mỗi chữ số thương mới bằng cách tăng độ chính xác của số chia và số bị chia tại mỗi bước. Một số thử nghiệm khá sâu rộng của tác giả đã chỉ ra rằng một phương pháp như vậy kém hơn so với kỹ thuật chia-và-hiệu-chỉnh ở trên, nhưng có thể có một số ứng dụng trong đó phép chia Fourier là thiết thực. Xem D. H. Lehmer, *AMM* **33** (1926), 198–206; J. V. Uspensky, *Theory of Equations* (New York: McGraw–Hill, 1948), 159–164.
- 2) "Phương pháp Newton" để tính nghịch đảo của một số đã được sử dụng rộng rãi trong các máy tính thời kỳ đầu khi chưa có lệnh chia độ chính xác đơn. Ý tưởng là tìm một xấp xỉ ban đầu $x_0$ nào đó cho số $1/v$, sau đó đặt

<!-- [Vol. 2 | Book Page 279 | PDF Page 291] -->

  $x_{n+1} = 2x_n - v x_n^2$. Phương pháp này hội tụ nhanh chóng về $1/v$, vì $x_n = (1 - \epsilon)/v$ kéo theo rằng $x_{n+1} = (1 - \epsilon^2)/v$. Sự hội tụ bậc ba, với $\epsilon$ được thay bằng $O(\epsilon^3)$ tại mỗi bước, có thể thu được bằng cách sử dụng công thức

$$\begin{aligned}
x_{n+1} &= x_n + x_n(1 - vx_n) + x_n(1 - vx_n)^2 \\
&= x_n\bigl(1 + (1 - vx_n)\bigl(1 + (1 - vx_n)\bigr)\bigr),
\end{aligned}$$

  và các công thức tương tự cũng đúng cho sự hội tụ bậc bốn, v.v.; xem P. Rabinowitz, *CACM* **4** (1961), 98. Đối với các phép tính trên những con số cực kỳ lớn, phương pháp bậc hai của Newton và phép nhân tiếp theo với $u$ thực sự có thể nhanh hơn đáng kể so với Thuật toán D, nếu chúng ta tăng độ chính xác của $x_n$ tại mỗi bước và nếu chúng ta cũng sử dụng các chương trình con nhân nhanh của Mục 4.3.3. (Xem Thuật toán 4.3.3R để biết chi tiết.) Một số lược đồ lặp liên quan đã được thảo luận bởi E. V. Krishnamurthy, *IEEE Trans.* **C-19** (1970), 227–231.
- 3) Các phương pháp chia cũng đã được dựa trên việc tính giá trị của

$$\frac{u}{v + \epsilon} = \frac{u}{v}\left(1 - \left(\frac{\epsilon}{v}\right) + \left(\frac{\epsilon}{v}\right)^2 - \left(\frac{\epsilon}{v}\right)^3 + \dots\right).$$

  Xem H. H. Laughlin, *AMM* **37** (1930), 287–293. Chúng ta đã sử dụng ý tưởng này trong trường hợp độ chính xác kép (Phương trình 4.2.3–(2)).

Bên cạnh các tài liệu tham khảo vừa trích dẫn, các bài báo thời kỳ đầu sau đây liên quan đến số học đa độ chính xác cũng rất đáng quan tâm: Các chương trình con độ chính xác cao cho các phép tính dấu phẩy động sử dụng số học bù một đã được mô tả bởi A. H. Stroud và D. Secrest, *Comp. J.* **6** (1963), 62–66. Các chương trình con độ chính xác mở rộng để sử dụng trong các chương trình FORTRAN đã được mô tả bởi B. I. Blum, *CACM* **8** (1965), 318–320, và để sử dụng trong ALGOL bởi M. Tienari và V. Suokonautio, *BIT* **6** (1966), 332–338. Số học trên các số nguyên với độ chính xác *không giới hạn*, tận dụng các kỹ thuật cấp phát bộ nhớ liên kết, đã được giới thiệu một cách thanh lịch bởi G. E. Collins, *CACM* **9** (1966), 578–589. Đối với một tập hợp lớn hơn nhiều các phép toán đa độ chính xác, bao gồm cả các hàm lôgarit và lượng giác, xem R. P. Brent, *ACM Trans. Math. Software* **4** (1978), 57–81; D. M. Smith, *ACM Trans. Math. Software* **17** (1991), 273–283.

Sự tiến bộ của nhân loại trong tính toán theo truyền thống thường được đo bằng số chữ số thập phân của số $\pi$ được biết đến tại một thời điểm nhất định trong lịch sử. Mục 4.1 có đề cập đến một số phát triển ban đầu; đến năm 1719, Thomas Fantet de Lagny đã tính được $\pi$ đến $127$ chữ số thập phân [*Mémoires Acad. Sci. Paris* (1719), 135–145; một lỗi in ấn đã làm ảnh hưởng đến chữ số thứ $113$]. Sau khi các công thức tốt hơn được khám phá, một người tính nhẩm nổi tiếng đến từ Hamburg tên là Zacharias Dase chỉ cần chưa đầy hai tháng để tính chính xác $200$ chữ số thập phân vào năm 1844 [*Crelle* **27** (1844), 198]. Sau đó William Shanks đã công bố $607$ chữ số thập phân của $\pi$ vào năm 1853, và tiếp tục mở rộng các phép tính của mình cho đến khi ông thu được $707$ chữ số vào năm 1873. [Xem W. Shanks, *Contributions to Mathematics* (London: 1853); *Proc. Royal Soc. London* **21** (1873), 318–319; **22** (1873), 45–46; J. C. V. Hoffmann, *Zeit. für math. und naturwiss. Unterricht* **26** (1895), 261–264.] Giá trị $707$ chữ số của Shanks đã được trích dẫn rộng rãi trong các sách tham khảo toán học trong suốt nhiều năm,

<!-- [Vol. 2 | Book Page 280 | PDF Page 292] -->

nhưng D. F. Ferguson đã nhận thấy vào năm 1945 rằng nó chứa một số sai sót bắt đầu từ chữ số thập phân thứ $528$ [*Math. Gazette* **30** (1946), 89–90]. G. Reitwiesner và các đồng nghiệp của ông đã sử dụng $70$ giờ thời gian tính toán trên máy ENIAC trong kỳ nghỉ cuối tuần Lễ Lao động năm 1949 để thu được $2037$ chữ số thập phân chính xác [*Math. Tables and Other Aids to Comp.* **4** (1950), 11–15]. F. Genuys đã đạt tới $10.000$ chữ số vào năm 1958, sau $100$ phút trên máy IBM 704 [*Chiffres* **1** (1958), 17–22]; ngay sau đó, $100.000$ chữ số đầu tiên đã được công bố bởi D. Shanks [không có họ hàng với William] và J. W. Wrench, Jr. [*Math. Comp.* **16** (1962), 76–99], sau khoảng $8$ giờ trên máy IBM 7090 và thêm $4.5$ giờ để kiểm tra. Việc kiểm tra của họ thực sự đã phát hiện ra một lỗi phần cứng thoáng qua, lỗi này đã biến mất khi phép tính được lặp lại. Một triệu chữ số của $\pi$ đã được tính bởi Jean Guilloud và Martine Bouyer thuộc Ủy ban Năng lượng Nguyên tử Pháp vào năm 1973, sau gần $24$ giờ thời gian máy tính trên máy CDC 7600 [xem A. Shibata, *Surikagaku* **20** (1982), 65–73]. Đáng kinh ngạc thay, Tiến sĩ I. J. Matrix đã dự đoán chính xác bảy năm trước đó rằng chữ số thứ một triệu sẽ hóa ra là "$5$" [Martin Gardner, *New Mathematical Diversions* (Simon and Schuster, 1966), phụ lục cho Chương 8]. Rào cản một tỷ chữ số đã bị vượt qua vào năm 1989 bởi Gregory V. Chudnovsky và David V. Chudnovsky, và một cách độc lập bởi Yasumasa Kanada và Yoshiaki Tamura; anh em nhà Chudnovsky đã mở rộng phép tính của họ lên hai tỷ chữ số vào năm 1991, sau $250$ giờ tính toán trên một cỗ máy song song tự chế. [Xem Richard Preston, *The New Yorker* **68**, 2 (2 March 1992), 36–67. Công thức mới lạ được sử dụng bởi anh em nhà Chudnovsky được mô tả trong *Proc. Nat. Acad. Sci.* **86** (1989), 8178–8182.] Yasumasa Kanada và Daisuke Takahashi đã thu được hơn $51.5$ tỷ chữ số vào tháng 7 năm 1997, sử dụng hai phương pháp độc lập đòi hỏi tương ứng $29.0$ và $37.1$ giờ trên một máy tính HITACHI SR2201 với $1024$ phần tử xử lý. Hãy đón chờ những kỷ lục mới khi chúng ta bước vào một thiên niên kỷ mới.

Chúng ta đã giới hạn cuộc thảo luận của mình trong phần này ở các kỹ thuật số học để sử dụng trong lập trình máy tính. Nhiều thuật toán để cài đặt *phần cứng* cho các phép toán số học cũng khá thú vị, nhưng chúng dường như không thể áp dụng cho các chương trình con phần mềm độ chính xác cao; xem, ví dụ, G. W. Reitwiesner, "Binary Arithmetic," *Advances in Computers* **1** (New York: Academic Press, 1960), 231–308; O. L. MacSorley, *Proc. IRE* **49** (1961), 67–91; G. Metze, *IRE Trans.* **EC-11** (1962), 761–764; H. L. Garner, "Number Systems and Arithmetic," *Advances in Computers* **6** (New York: Academic Press, 1965), 131–194. Một lỗi khét tiếng nhưng rất mang tính giáo dục trong chương trình con chia của chip Pentium năm 1994 được thảo luận bởi A. Edelman trong *SIAM Review* **39** (1997), 54–67. Thời gian thực thi tối thiểu có thể đạt được đối với các phép toán cộng và nhân bằng phần cứng đã được khảo sát bởi S. Winograd, *JACM* **12** (1965), 277–285, **14** (1967), 793–802; bởi R. P. Brent, *IEEE Trans.* **C-19** (1970), 758–759; và bởi R. W. Floyd, *FOCS* **16** (1975), 3–5. Xem thêm Mục 4.3.3E.

#### BÀI TẬP

**1.** $[42]$ Nghiên cứu lịch sử ban đầu của các thuật toán cổ điển cho số học bằng cách tra cứu các tác phẩm của, chẳng hạn, Tôn Tử (Sun Tsŭ), al-Khwārizmī, al-Uqlīdisī, Fibonacci, và Robert

<!-- [Vol. 2 | Book Page 281 | PDF Page 293] -->

Recorde, và bằng cách dịch các phương pháp của họ một cách trung thực nhất có thể sang ký hiệu thuật toán chính xác.

**2.** $[15]$ Tổng quát hóa Thuật toán A sao cho nó thực hiện "cộng theo cột", thu được tổng của $m$ số nguyên không âm $n$ chữ số. (Giả sử rằng $m \le b$.)

**3.** $[21]$ Viết một chương trình `MIX` cho thuật toán của bài tập 2, và ước lượng thời gian chạy của nó như một hàm của $m$ và $n$.

**4.** $[M21]$ Đưa ra một chứng minh hình thức cho tính đúng đắn của Thuật toán A, sử dụng phương pháp khẳng định quy nạp được giải thích trong Mục 1.2.1.

**5.** $[21]$ Thuật toán A cộng hai đầu vào bằng cách đi từ phải sang trái, nhưng đôi khi dữ liệu lại dễ truy cập hơn theo chiều từ trái sang phải. Hãy thiết kế một thuật toán tạo ra cùng câu trả lời như Thuật toán A, nhưng sinh các chữ số của câu trả lời từ trái sang phải, quay lui để thay đổi các giá trị trước đó nếu có một số nhớ xảy ra làm cho một giá trị trước đó trở nên không chính xác. [*Lưu ý:* Các bản thảo Ấn Độ và Ả Rập thời kỳ đầu đã xử lý phép cộng từ trái sang phải theo cách này, có lẽ vì theo phong tục người ta thường làm việc từ trái sang phải trên bàn tính; thuật toán cộng từ phải sang trái là một sự tinh chỉnh của al-Uqlīdisī, có lẽ vì chữ Ả Rập được viết từ phải sang trái.]

**► 6.** $[22]$ Thiết kế một thuật toán cộng từ trái sang phải (như trong bài tập 5), nhưng không bao giờ lưu trữ một chữ số của câu trả lời cho đến khi chữ số này không thể bị ảnh hưởng bởi các số nhớ trong tương lai; sẽ không có việc thay đổi bất kỳ chữ số kết quả nào một khi nó đã được lưu trữ. [*Gợi ý:* Theo dõi số lượng các chữ số $(b - 1)$ liên tiếp chưa được lưu trữ vào kết quả.] Loại thuật toán này sẽ thích hợp, chẳng hạn, trong một tình huống mà các số đầu vào và đầu ra cần được đọc và ghi từ trái sang phải trên băng từ, hoặc nếu chúng xuất hiện trong các danh sách tuyến tính thẳng.

**7.** $[M26]$ Xác định số lần trung bình mà thuật toán của bài tập 5 sẽ thấy rằng một số nhớ làm cho việc quay lui và thay đổi $k$ chữ số của kết quả từng phần trở nên cần thiết, với $k = 1, 2, \dots, n$. (Giả sử rằng cả hai đầu vào được phân phối độc lập và đều giữa $0$ và $b^n - 1$.)

**8.** $[M26]$ Viết một chương trình `MIX` cho thuật toán của bài tập 5, và xác định thời gian chạy trung bình của nó dựa trên số lần nhớ kỳ vọng như đã được tính trong văn bản.

**► 9.** $[21]$ Tổng quát hóa Thuật toán A để thu được một thuật toán cộng hai số $n$ chữ số trong một hệ thống số *cơ số hỗn hợp*, với các cơ số $b_0, b_1, \dots$ (từ phải sang trái). Như vậy các chữ số ít có nghĩa nhất nằm giữa $0$ và $b_0 - 1$, các chữ số tiếp theo nằm giữa $0$ và $b_1 - 1$, v.v.; xem Phương trình 4.1–(9).

**10.** $[18]$ Chương trình S có hoạt động đúng đắn không nếu các lệnh ở dòng 06 và 07 được hoán đổi cho nhau? Nếu các lệnh ở dòng 05 và 06 được hoán đổi cho nhau?

**11.** $[10]$ Thiết kế một thuật toán so sánh hai số nguyên không âm $n$ chữ số $u = (u_{n-1} \dots u_1 u_0)_b$ và $v = (v_{n-1} \dots v_1 v_0)_b$, để xác định xem $u < v$, $u = v$, hay $u > v$.

**12.** $[16]$ Thuật toán S giả sử rằng chúng ta biết toán hạng nào trong hai toán hạng đầu vào là lớn hơn; nếu thông tin này không được biết, chúng ta vẫn có thể cứ tiến hành thực hiện phép trừ, và chúng ta sẽ thấy rằng một số mượn dư ra vẫn còn hiện diện ở cuối thuật toán. Hãy thiết kế một thuật toán khác có thể được sử dụng (nếu có một số mượn hiện diện ở cuối Thuật toán S) để lấy bù $(w_{n-1} \dots w_1 w_0)_b$ và do đó thu được giá trị tuyệt đối của hiệu giữa $u$ và $v$.

**13.** $[21]$ Viết một chương trình `MIX` nhân $(u_{n-1} \dots u_1 u_0)_b$ với $v$, trong đó $v$ là một số độ chính xác đơn (nghĩa là, $0 \le v < b$), tạo ra kết quả $(w_n \dots w_1 w_0)_b$. Cần bao nhiêu thời gian chạy?

<!-- [Vol. 2 | Book Page 282 | PDF Page 294] -->

**► 14.** $[M22]$ Đưa ra một chứng minh hình thức cho tính đúng đắn của Thuật toán M, sử dụng phương pháp khẳng định quy nạp được giải thích trong Mục 1.2.1. (Xem bài tập 4.)

**15.** $[M20]$ Nếu chúng ta muốn tạo tích của hai phân số $n$ chữ số, $(.u_1 u_2 \dots u_n)_b \times (.v_1 v_2 \dots v_n)_b$, và chỉ cần thu được một xấp xỉ $n$ chữ số $(.w_1 w_2 \dots w_n)_b$ cho kết quả, Thuật toán M có thể được sử dụng để thu được một kết quả $2n$ chữ số rồi sau đó làm tròn thành xấp xỉ mong muốn. Nhưng việc này đòi hỏi khối lượng công việc gấp khoảng hai lần mức cần thiết để có độ chính xác hợp lý, vì các tích $u_i v_j$ với $i + j > n + 2$ đóng góp rất ít vào kết quả.

Hãy đưa ra một ước lượng về sai số cực đại có thể xảy ra, nếu các tích $u_i v_j$ này với $i + j > n + 2$ không được tính trong quá trình nhân, mà được giả sử là bằng không.

**► 16.** $[20]$ (*Phép chia ngắn.*) Thiết kế một thuật toán chia một số nguyên không âm $n$ chữ số $(u_{n-1} \dots u_1 u_0)_b$ cho $v$, trong đó $v$ là một số độ chính xác đơn (nghĩa là, $0 < v < b$), tạo ra thương $(w_{n-1} \dots w_1 w_0)_b$ và số dư $r$.

**17.** $[M20]$ Theo ký hiệu của Hình 6, giả sử rằng $v_{n-1} \ge \lfloor b/2 \rfloor$; hãy chỉ ra rằng nếu $u_n = v_{n-1}$, chúng ta phải có $q = b - 1$ hoặc $b - 2$.

**18.** $[M20]$ Theo ký hiệu của Hình 6, hãy chỉ ra rằng nếu $q' = \lfloor (u_n b + u_{n-1})/(v_{n-1} + 1) \rfloor$, thì $q' \le q$.

**► 19.** $[M21]$ Theo ký hiệu của Hình 6, gọi $\hat{q}$ là một xấp xỉ của $q$, và đặt $\hat{r} = u_n b + u_{n-1} - \hat{q} v_{n-1}$. Giả sử rằng $v_{n-1} > 0$. Hãy chỉ ra rằng nếu $\hat{q} v_{n-2} > b\hat{r} + u_{n-2}$, thì $q < \hat{q}$. [*Gợi ý:* Làm mạnh hơn chứng minh của Định lý A bằng cách xem xét ảnh hưởng của $v_{n-2}$.]

**20.** $[M22]$ Sử dụng ký hiệu và các giả định của bài tập 19, hãy chỉ ra rằng nếu $\hat{q} v_{n-2} \le b\hat{r} + u_{n-2}$, thì $\hat{q} = q$ hoặc $q = \hat{q} - 1$.

**► 21.** $[M23]$ Chỉ ra rằng nếu $v_{n-1} \ge \lfloor b/2 \rfloor$, và nếu $\hat{q} v_{n-2} \le b\hat{r} + u_{n-2}$ nhưng $\hat{q} \ne q$ theo ký hiệu của bài tập 19 và 20, thì $u \bmod v \ge (1 - 2/b)v$. (Sự kiện sau xảy ra với xác suất xấp xỉ $2/b$, sao cho khi $b$ là kích thước từ của một máy tính thì chúng ta phải có $q_j = \hat{q}$ trong Thuật toán D ngoại trừ trong những hoàn cảnh rất hiếm hoi.)

**► 22.** $[24]$ Tìm một ví dụ về một số bốn chữ số chia cho một số ba chữ số mà bước D6 là cần thiết trong Thuật toán D, khi cơ số $b$ là $10$.

**23.** $[M23]$ Cho trước $v$ và $b$ là các số nguyên, và $1 \le v < b$, hãy chứng minh rằng chúng ta luôn có $\lceil b/2 \rceil \le v \lfloor (b - 1)/v \rfloor < b$.

**24.** $[M20]$ Sử dụng quy luật phân phối của các chữ số đầu tiên được giải thích trong Mục 4.2.4, hãy đưa ra một công thức xấp xỉ cho xác suất để $d = 1$ trong Thuật toán D. (Khi $d = 1$, chúng ta có thể bỏ qua hầu hết các phép tính trong bước D1 và D8.)

**25.** $[26]$ Viết một chương trình con `MIX` cho bước D1, vốn cần thiết để hoàn chỉnh Chương trình D.

**26.** $[21]$ Viết một chương trình con `MIX` cho bước D8, vốn cần thiết để hoàn chỉnh Chương trình D.

**27.** $[M20]$ Chứng minh rằng khi bắt đầu bước D8 trong Thuật toán D, số dư chưa phi chuẩn hóa $(u_{n-1} \dots u_1 u_0)_b$ luôn là một bội số chính xác của $d$.

**28.** $[M30]$ (A. Svoboda, *Stroje na Zpracování Informací* **9** (1963), 25–32.) Gọi $v = (v_{n-1} \dots v_1 v_0)_b$ là một số nguyên cơ số $b$ bất kỳ, trong đó $v_{n-1} \ne 0$. Thực hiện các phép toán sau đây:
- **N1.** Nếu $v_{n-1} < b/2$, nhân $v$ với $\lfloor (b + 1)/(v_{n-1} + 1) \rfloor$. Gọi kết quả của bước này là $(v_n v_{n-1} \dots v_1 v_0)_b$.
- **N2.** Nếu $v_n = 0$, đặt $v \leftarrow v + (1/b)\lfloor b(b - v_{n-1})/(v_{n-1} + 1) \rfloor v$; gọi kết quả của bước này là $(v_n v_{n-1} \dots v_0 . v_{-1} \dots)_b$. Lặp lại bước N2 cho đến khi $v_n \ne 0$.

<!-- [Vol. 2 | Book Page 283 | PDF Page 295] -->

Chứng minh rằng bước N2 sẽ được thực hiện nhiều nhất ba lần, và chúng ta phải luôn có $v_n = 1$, $v_{n-1} = 0$ ở cuối các phép tính.

[*Lưu ý:* Nếu $u$ và $v$ đều được nhân với các hằng số ở trên, chúng ta không làm thay đổi giá trị của thương $u/v$, và số chia đã được chuyển đổi sang dạng $(1 0 v_{n-2} \dots v_0 . v_{-1} v_{-2} v_{-3})_b$. Dạng này của số chia rất thuận tiện bởi vì, theo ký hiệu của Thuật toán D, chúng ta có thể chỉ cần lấy $\hat{q} = u_{j+n}$ làm thương thử khi bắt đầu bước D3, hoặc $\hat{q} = b - 1$ khi $(u_{j+n+1}, u_{j+n}) = (1, 0)$.]

**29.** $[15]$ Chứng minh hoặc bác bỏ: Khi bắt đầu bước D7 của Thuật toán D, chúng ta luôn có $u_{j+n} = 0$.

**► 30.** $[22]$ Nếu không gian bộ nhớ bị hạn chế, có thể sẽ đáng mong muốn nếu sử dụng cùng các ô nhớ cho cả đầu vào và đầu ra trong quá trình thực hiện một số thuật toán trong phần này. Có thể để $w_0, w_1, \dots, w_{n-1}$ được lưu trữ trong cùng các ô nhớ tương ứng như $u_0, \dots, u_{n-1}$ hoặc $v_0, \dots, v_{n-1}$ trong suốt Thuật toán A hoặc S hay không? Có thể để thương $q_0, \dots, q_m$ chiếm cùng các ô nhớ như $u_n, \dots, u_{m+n}$ trong Thuật toán D hay không? Có sự chồng lấp cho phép nào của các ô nhớ giữa đầu vào và đầu ra trong Thuật toán M hay không?

**31.** $[28]$ Giả sử rằng $b = 3$ và $u = (u_{m+n-1} \dots u_1 u_0)_3$, $v = (v_{n-1} \dots v_1 v_0)_3$ là các số nguyên trong ký hiệu *tam phân cân bằng* (balanced ternary — xem Mục 4.1), $v_{n-1} \ne 0$. Hãy thiết kế một thuật toán chia dài chia $u$ cho $v$, thu được một số dư có giá trị tuyệt đối không vượt quá $\frac{1}{2}|v|$. Hãy cố gắng tìm một thuật toán sẽ hoạt động hiệu quả nếu được tích hợp vào mạch số học của một máy tính tam phân cân bằng.

**32.** $[M40]$ Giả sử rằng $b = 2i$ và $u$ cùng $v$ là các số phức được biểu diễn trong hệ thống số tứ phân ảo (quater-imaginary). Hãy thiết kế các thuật toán chia $u$ cho $v$, có thể thu được một số dư thích hợp thuộc loại nào đó, và so sánh hiệu quả của chúng.

**33.** $[M40]$ Thiết kế một thuật toán lấy căn bậc hai, tương tự như Thuật toán D và phương pháp giấy và bút chì truyền thống để khai căn bậc hai.

**34.** $[40]$ Phát triển một tập hợp các chương trình con máy tính để thực hiện bốn phép toán số học trên các số nguyên tùy ý, không đặt bất kỳ ràng buộc nào lên kích thước của các số nguyên ngoại trừ giả định ngầm rằng tổng dung lượng bộ nhớ của máy tính không được vượt quá. (Sử dụng cấp phát bộ nhớ liên kết, để không lãng phí thời gian vào việc tìm chỗ đặt kết quả.)

**35.** $[40]$ Phát triển một tập hợp các chương trình con máy tính cho số học "dấu phẩy động độ chính xác gấp mười" (decuple-precision floating point), sử dụng biểu diễn số dấu phẩy động chín chữ số, cơ số $b$, số mũ lệch $0$ (excess $0$), trong đó $b$ là kích thước từ máy tính, và cho phép một từ đầy đủ cho số mũ. (Như vậy mỗi số dấu phẩy động được biểu diễn trong $10$ từ bộ nhớ, và mọi phép dịch tỷ lệ đều được thực hiện bằng cách di chuyển các từ đầy đủ thay vì dịch bên trong các từ.)

**36.** $[M25]$ Giải thích cách tính $\ln \phi$ đến độ chính xác cao, cho trước một xấp xỉ đủ chính xác cho $\phi$, chỉ sử dụng phép cộng, phép trừ đa độ chính xác và phép chia cho các số nhỏ.

**► 37.** $[20]$ (E. Salamin.) Giải thích cách tránh các bước chuẩn hóa và phi chuẩn hóa của Thuật toán D, khi $d$ là một lũy thừa của $2$ trên một máy tính nhị phân, mà không làm thay đổi dãy các chữ số thương thử được tính bởi thuật toán đó. (Làm thế nào có thể tính được $\hat{q}$ ở bước D3 nếu việc chuẩn hóa của bước D1 chưa được thực hiện?)

**38.** $[M35]$ Giả sử $u$ và $v$ là các số nguyên trong phạm vi $0 \le u, v < 2^n$. Hãy nghĩ ra một cách để tính trung bình nhân $\lfloor \sqrt{uv} + \frac{1}{2} \rfloor$ bằng cách thực hiện $O(n)$ phép toán cộng, trừ và so sánh các số $(n + 2)$-bit. [*Gợi ý:* Sử dụng một "đường ống" (pipeline) để kết hợp các phương pháp cổ điển của phép nhân và phép khai căn bậc hai.]

<!-- [Vol. 2 | Book Page 284 | PDF Page 296] -->

**39.** $[25]$ (D. Bailey, P. Borwein, và S. Plouffe, 1996.) Giải thích cách tính bit thứ $n$ của biểu diễn nhị phân của $\pi$ mà không cần biết $n - 1$ bit trước đó, bằng cách sử dụng đồng nhất thức

$$\pi = \sum_{k \ge 0} \frac{1}{16^k} \left(\frac{4}{8k + 1} - \frac{2}{8k + 4} - \frac{1}{8k + 5} - \frac{1}{8k + 6}\right)$$

và thực hiện $O(n \log n)$ phép toán số học trên các số nguyên $O(\log n)$-bit. (Giả sử rằng các chữ số nhị phân của $\pi$ không có những đoạn dài đáng ngạc nhiên gồm các chữ số $0$ hoặc $1$ liên tiếp.)

**40.** $[M24]$ Đôi khi chúng ta muốn chia $u$ cho $v$ khi chúng ta biết rằng số dư sẽ bằng không. Hãy chỉ ra rằng nếu $u$ là một số $2n$ chữ số và $v$ là một số $n$ chữ số với $u \bmod v = 0$, chúng ta có thể tiết kiệm khoảng $75\%$ công việc của Thuật toán D nếu chúng ta tính một nửa thương từ trái sang phải và nửa còn lại từ phải sang trái.

**► 41.** $[M26]$ Nhiều ứng dụng của số học độ chính xác cao đòi hỏi các phép tính lặp đi lặp lại theo môđun một số cố định $n$ chữ số $w$, trong đó $w$ nguyên tố cùng nhau với cơ số $b$. Chúng ta có thể tăng tốc các phép tính như vậy bằng cách sử dụng một mẹo của Peter L. Montgomery [*Math. Comp.* **44** (1985), 519–521], giúp hợp lý hóa quá trình lấy số dư bằng cách về cơ bản làm việc từ phải sang trái thay vì từ trái sang phải.
- **a)** Cho trước $u = \pm(u_{m+n-1} \dots u_1 u_0)_b$, $w = (w_{n-1} \dots w_1 w_0)_b$, và một số $w'$ sao cho $w_0 w' \bmod b = 1$, hãy chỉ ra cách tính $v = \pm(v_{n-1} \dots v_1 v_0)_b$ sao cho $b^m v \bmod w = u \bmod w$.
- **b)** Cho trước các số nguyên có dấu $n$ chữ số $u$, $v$, $w$ với $|u|, |v| < w$, và cho trước $w'$ như trong (a), hãy chỉ ra cách tính một số nguyên $n$ chữ số $t$ sao cho $|t| < w$ và $b^n t \equiv uv$ (theo môđun $w$).
- **c)** Các thuật toán của (a) và (b) tạo điều kiện thuận lợi cho số học $\bmod w$ như thế nào?

**42.** $[HM35]$ Cho trước $m$ và $b$, gọi $P_{nk}$ là xác suất để $\lfloor (u_1 + \dots + u_m)/b^n \rfloor = k$, khi $u_1, \dots, u_m$ là các số nguyên ngẫu nhiên $n$ chữ số trong cơ số $b$. (Đây là phân phối của $w_n$ trong thuật toán cộng theo cột của bài tập 2.) Hãy chỉ ra rằng $P_{nk} = \frac{1}{m!} \left\langle \begin{matrix} m \\ k \end{matrix} \right\rangle + O(b^{-n})$, trong đó $\left\langle \begin{matrix} m \\ k \end{matrix} \right\rangle$ là một số Euler (xem Mục 5.1.3).

**► 43.** $[22]$ Các sắc thái xám hoặc các thành phần của giá trị màu trong các hình ảnh số hóa thường được biểu diễn dưới dạng các số $8$-bit $u$ trong phạm vi $[0 \mathinner{\ldotp\ldotp} 255]$, biểu thị phân số $u/255$. Cho trước hai phân số như vậy $u/255$ và $v/255$, các thuật toán đồ họa thường cần tính tích xấp xỉ của chúng $w/255$, trong đó $w$ là số nguyên gần nhất với $uv/255$. Hãy chứng minh rằng $w$ có thể thu được từ công thức hiệu quả

$$t = uv + 128, \qquad w = \lfloor (\lfloor t/256 \rfloor + t)/256 \rfloor.$$
