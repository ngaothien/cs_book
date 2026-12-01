<!-- [Vol. 2 | Book Page 10 | PDF Page 22] -->

# 3.2. SINH SỐ NGẪU NHIÊN PHÂN PHỐI ĐỀU (GENERATING UNIFORM RANDOM NUMBERS)

TRONG MỤC NÀY chúng ta sẽ xem xét các phương pháp để sinh một dãy các phân số ngẫu nhiên — tức là các *số thực ngẫu nhiên $U_n$, có phân phối đều giữa không và một*. Vì máy tính chỉ có thể biểu diễn một số thực với độ chính xác hữu hạn, trên thực tế chúng ta sẽ sinh các số nguyên $X_n$ nằm giữa không và một số $m$ nào đó; khi ấy phân số

$$
U_n = X_n / m
$$

sẽ nằm giữa không và một. Thông thường $m$ là kích thước từ máy (*word size*) của máy tính, vì vậy $X_n$ có thể được xem (một cách thận trọng) là nội dung số nguyên của một từ máy với dấu tách cơ số (*radix point*) được giả định nằm ở tận cùng bên phải, còn $U_n$ có thể được xem (một cách phóng khoáng) là nội dung của cùng từ máy đó với dấu tách cơ số được giả định nằm ở tận cùng bên trái.

## 3.2.1. Phương pháp Đồng dư Tuyến tính (The Linear Congruential Method)

 Cho đến nay, các bộ sinh số ngẫu nhiên phổ biến nhất đang được sử dụng hiện nay đều là những trường hợp đặc biệt của lược đồ sau đây, được D. H. Lehmer giới thiệu vào năm 1949. [Xem *Proc. 2nd Symp. on Large-Scale Digital Calculating Machinery* (Cambridge, Mass.: Harvard University Press, 1951), 141–146.] Chúng ta chọn bốn số nguyên kỳ diệu:

$$
\begin{array}{r@{\quad}l@{\quad}l}
m, & \text{mô-đun (the modulus);} & 0 < m. \\
a, & \text{hệ số nhân (the multiplier);} & 0 \le a < m. \\
c, & \text{số gia (the increment);} & 0 \le c < m. \\
X_0, & \text{giá trị khởi đầu (the starting value);} & 0 \le X_0 < m.
\end{array}
\tag{1}
$$

Khi đó dãy số ngẫu nhiên mong muốn $\langle X_n \rangle$ sẽ thu được bằng cách đặt

$$
X_{n+1} = (aX_n + c) \bmod m, \qquad n \ge 0.
\tag{2}
$$

Dãy này được gọi là một *dãy đồng dư tuyến tính* (*linear congruential sequence*). Việc lấy số dư $\bmod m$ có phần giống như việc xác định xem quả bóng sẽ rơi vào ô nào trên một bánh xe roulette đang quay.

Ví dụ, dãy thu được khi $m = 10$ và $X_0 = a = c = 7$ là

$$
7,\ 6,\ 9,\ 0,\ 7,\ 6,\ 9,\ 0,\ \dots\,.
\tag{3}
$$

Như ví dụ này cho thấy, dãy không phải lúc nào cũng "ngẫu nhiên" đối với mọi cách chọn $m$, $a$, $c$, và $X_0$; các nguyên lý để chọn những con số kỳ diệu này một cách thích hợp sẽ được khảo sát kỹ lưỡng trong các phần sau của chương này.

Ví dụ (3) minh họa một thực tế là các dãy đồng dư luôn đi vào một vòng lặp: Cuối cùng luôn có một chu trình các số được lặp đi lặp lại vô tận. Tính chất này là điểm chung của tất cả các dãy có dạng tổng quát $X_{n+1} = f(X_n)$, khi $f$ biến đổi một tập hợp hữu hạn vào chính nó; xem bài tập 3.1–6. Chu trình lặp lại được gọi là *chu kỳ* (*period*); dãy (3) có chu kỳ với độ dài bằng 4. Tất nhiên một dãy hữu ích sẽ phải có chu kỳ tương đối dài.

Trường hợp đặc biệt $c = 0$ xứng đáng được nhắc tới một cách tường minh, bởi vì quá trình sinh số khi $c = 0$ nhanh hơn một chút so với khi $c \ne 0$. Lát nữa chúng ta sẽ thấy rằng ràng buộc $c = 0$ làm giảm độ dài chu kỳ của dãy, nhưng người ta vẫn có thể làm cho chu kỳ đủ dài ở mức hợp lý. Phương pháp sinh ban đầu của Lehmer

<!-- [Vol. 2 | Book Page 11 | PDF Page 23] -->

có $c = 0$, mặc dù ông có đề cập tới $c \ne 0$ như một khả năng; việc $c \ne 0$ có thể dẫn đến các chu kỳ dài hơn là nhờ kết quả của Thomson [*Comp. J.* **1** (1958), 83, 86] và, một cách độc lập, của Rotenberg [*JACM* **7** (1960), 75–77]. Các thuật ngữ *phương pháp đồng dư nhân tính* (*multiplicative congruential method*) và *phương pháp đồng dư hỗn hợp* (*mixed congruential method*) được nhiều tác giả sử dụng để chỉ các dãy đồng dư tuyến tính tương ứng với $c = 0$ và $c \ne 0$.

Các chữ cái $m$, $a$, $c$, và $X_0$ sẽ được sử dụng xuyên suốt chương này theo đúng nghĩa vừa mô tả ở trên. Hơn nữa, chúng ta sẽ thấy rất hữu ích khi định nghĩa

$$
b = a - 1,
\tag{4}
$$

nhằm làm đơn giản hóa nhiều công thức của chúng ta.

Chúng ta có thể loại bỏ ngay lập tức trường hợp $a = 1$, vì điều này có nghĩa là $X_n = (X_0 + nc) \bmod m$, và dãy chắc chắn sẽ không hành xử như một dãy ngẫu nhiên. Trường hợp $a = 0$ thậm chí còn tệ hơn. Do đó, vì mục đích thực tế chúng ta có thể giả sử rằng

$$
a \ge 2, \qquad b \ge 1.
\tag{5}
$$

Bây giờ chúng ta có thể chứng minh một dạng tổng quát hóa của Phương trình (2),

$$
X_{n+k} = \bigl(a^k X_n + (a^k - 1)c/b\bigr) \bmod m, \qquad k \ge 0, \quad n \ge 0,
\tag{6}
$$

biểu diễn số hạng thứ $(n+k)$ trực tiếp theo số hạng thứ $n$. (Trường hợp đặc biệt $n = 0$ trong phương trình này rất đáng lưu ý.) Từ đó suy ra rằng dãy con gồm cứ mỗi số hạng thứ $k$ của $\langle X_n \rangle$ lại là một dãy đồng dư tuyến tính khác, có hệ số nhân là $a^k \bmod m$ và số gia là $\bigl((a^k - 1)c/b\bigr) \bmod m$.

Một hệ quả quan trọng của (6) là dãy tổng quát được xác định bởi $m$, $a$, $c$, và $X_0$ có thể được biểu diễn rất đơn giản theo trường hợp đặc biệt khi $c = 1$ và $X_0 = 0$. Đặt

$$
Y_0 = 0, \qquad Y_{n+1} = (aY_n + 1) \bmod m.
\tag{7}
$$

Theo Phương trình (6) chúng ta sẽ có $Y_k \equiv (a^k - 1)/b \pmod m$, do đó dãy tổng quát được định nghĩa trong (2) thỏa mãn

$$
X_n = (AY_n + X_0) \bmod m, \qquad \text{trong đó } A = (X_0 b + c) \bmod m.
\tag{8}
$$

### BÀI TẬP (EXERCISES)

**1.** $[10]$ Ví dụ (3) cho thấy một tình huống mà trong đó $X_4 = X_0$, nên dãy bắt đầu lặp lại từ đầu. Hãy đưa ra một ví dụ về một dãy đồng dư tuyến tính với $m = 10$ mà trong đó $X_0$ không bao giờ xuất hiện lại trong dãy nữa.

**► 2.** $[M20]$ Chứng minh rằng nếu $a$ và $m$ nguyên tố cùng nhau, thì số $X_0$ sẽ luôn luôn xuất hiện trong chu kỳ.

**3.** $[M10]$ Nếu $a$ và $m$ không nguyên tố cùng nhau, hãy giải thích tại sao dãy sẽ bị khiếm khuyết phần nào và có lẽ không được ngẫu nhiên cho lắm; do đó nhìn chung chúng ta sẽ muốn hệ số nhân $a$ nguyên tố cùng nhau với mô-đun $m$.

**4.** $[11]$ Chứng minh Phương trình (6).

**5.** $[M20]$ Phương trình (6) đúng với $k \ge 0$. Nếu có thể, hãy đưa ra một công thức biểu diễn $X_{n+k}$ theo $X_n$ đối với các giá trị *âm* của $k$.

<!-- [Vol. 2 | Book Page 12 | PDF Page 24] -->

### 3.2.1.1. Lựa chọn mô-đun (Choice of modulus).

Mục tiêu hiện tại của chúng ta là tìm những giá trị tốt cho các tham số xác định một dãy đồng dư tuyến tính. Trước hết hãy xét cách chọn số $m$ sao cho hợp lý. Chúng ta muốn $m$ khá lớn, bởi vì chu kỳ không thể có nhiều hơn $m$ phần tử. (Ngay cả khi chúng ta chỉ định sinh các số không và một ngẫu nhiên, chúng ta cũng *không* nên lấy $m = 2$, vì khi đó dãy tốt nhất cũng chỉ có dạng $\dots, 0, 1, 0, 1, 0, 1, \dots$! Các phương pháp để thu được các số không và một ngẫu nhiên từ các dãy đồng dư tuyến tính được thảo luận trong Mục 3.4.)

Một nhân tố khác ảnh hưởng đến việc lựa chọn $m$ của chúng ta là tốc độ sinh số: Chúng ta muốn chọn một giá trị sao cho việc tính $(aX_n + c) \bmod m$ diễn ra nhanh chóng.

Hãy xét máy `MIX` làm ví dụ. Chúng ta có thể tính $y \bmod m$ bằng cách đặt $y$ vào các thanh ghi A và X rồi chia cho $m$; giả sử rằng $y$ và $m$ đều dương, ta thấy rằng $y \bmod m$ khi đó sẽ xuất hiện trong thanh ghi X. Nhưng phép chia là một phép toán tương đối chậm, và có thể tránh được nó nếu chúng ta lấy $m$ là một giá trị đặc biệt thuận tiện, chẳng hạn như *kích thước từ máy* (*word size*) của máy tính.

Gọi $w$ là kích thước từ máy của máy tính, cụ thể là $2^e$ trên máy tính nhị phân $e$-bit hoặc $10^e$ trên máy thập phân $e$-chữ số. (Trong cuốn sách này chúng ta sẽ thường dùng chữ cái $e$ để ký hiệu một số mũ nguyên tùy ý, thay vì cơ số của logarit tự nhiên, với hy vọng rằng ngữ cảnh sẽ làm cho ký hiệu của chúng ta không bị nhập nhằng. Các nhà vật lý cũng gặp một vấn đề tương tự khi họ dùng $e$ để chỉ điện tích của một electron.) Kết quả của một phép toán cộng thường được cho theo mô-đun $w$, ngoại trừ trên các máy bù một (*ones'-complement machines*); và phép nhân $\bmod w$ cũng khá đơn giản, vì kết quả mong muốn chính là nửa thấp của tích. Do đó, chương trình sau đây tính đại lượng $(aX + c) \bmod w$ một cách hiệu quả:

$$
\begin{array}{ll@{\qquad}l}
\mathtt{LDA} & \mathtt{A} & \mathrm{rA} \leftarrow a. \\
\mathtt{MUL} & \mathtt{X} & \mathrm{rAX} \leftarrow (\mathrm{rA}) \cdot X. \\
\mathtt{SLAX} & \mathtt{5} & \mathrm{rA} \leftarrow \mathrm{rAX} \bmod w. \\
\mathtt{ADD} & \mathtt{C} & \mathrm{rA} \leftarrow (\mathrm{rA} + c) \bmod w.\quad \blacksquare
\end{array}
\tag{1}
$$

Kết quả xuất hiện trong thanh ghi A. Cờ tràn (*overflow toggle*) có thể đang bật khi kết thúc các lệnh này; nếu điều đó là không mong muốn, đoạn mã nên được nối tiếp bởi, chẳng hạn, "`JOV *+1`" để tắt nó đi.

Một kỹ thuật khéo léo ít được biết đến hơn có thể được sử dụng để thực hiện các phép tính theo mô-đun $w + 1$. Vì những lý do sẽ được giải thích sau, nhìn chung chúng ta sẽ muốn $c = 0$ khi $m = w + 1$, nên ta chỉ cần tính $(aX) \bmod (w + 1)$. Chương trình sau đây thực hiện việc đó:

$$
\begin{array}{rll@{\qquad}l}
\textit{01} & \mathtt{LDAN} & \mathtt{X} & \mathrm{rA} \leftarrow -X. \\
\textit{02} & \mathtt{MUL} & \mathtt{A} & \mathrm{rAX} \leftarrow (\mathrm{rA}) \cdot a. \\
\textit{03} & \mathtt{STX} & \mathtt{TEMP} & \\
\textit{04} & \mathtt{SUB} & \mathtt{TEMP} & \mathrm{rA} \leftarrow \mathrm{rA} - \mathrm{rX}. \\
\textit{05} & \mathtt{JANN} & \mathtt{*+3} & \text{Thoát nếu } \mathrm{rA} \ge 0. \\
\textit{06} & \mathtt{INCA} & \mathtt{2} & \mathrm{rA} \leftarrow \mathrm{rA} + 2. \\
\textit{07} & \mathtt{ADD} & \mathtt{=}w-1\mathtt{=} & \mathrm{rA} \leftarrow \mathrm{rA} + w - 1.\ \text{(Xem bài tập 3.)}\quad \blacksquare
\end{array}
\tag{2}
$$

Thanh ghi A bây giờ chứa giá trị $(aX) \bmod (w + 1)$. Tất nhiên, giá trị này có thể nằm ở bất kỳ đâu từ $0$ đến $w$ (bao gồm cả hai đầu mút), nên người đọc hoàn toàn có lý khi thắc mắc làm thế nào chúng ta có thể biểu diễn nhiều giá trị như vậy trong thanh ghi A! (Thanh ghi hiển nhiên

<!-- [Vol. 2 | Book Page 13 | PDF Page 25] -->

không thể chứa một số lớn hơn $w - 1$.) Câu trả lời là cờ tràn sẽ bật sau chương trình (2) khi và chỉ khi kết quả bằng $w$, giả sử rằng ban đầu cờ tràn đang tắt. Chúng ta có thể biểu diễn $w$ bằng $0$, vì (2) thông thường sẽ không được sử dụng khi $X = 0$; nhưng thuận tiện nhất là đơn giản loại bỏ giá trị $w$ nếu nó xuất hiện trong dãy đồng dư theo mô-đun $w + 1$. Khi đó chúng ta cũng có thể tránh được hiện tượng tràn số, chỉ bằng cách đổi dòng 05 và 06 của (2) thành "`JANN *+4; INCA 2; JAP *-5`".

Để chứng minh rằng đoạn mã (2) thực sự xác định đúng $(aX) \bmod (w + 1)$, hãy lưu ý rằng ở dòng 04 chúng ta đang lấy nửa cao của tích trừ đi nửa thấp. Không thể xảy ra tràn số ở bước này; và nếu $aX = qw + r$, với $0 \le r < w$, chúng ta sẽ có đại lượng $r - q$ trong thanh ghi A sau dòng 04. Bây giờ

$$
aX = q(w + 1) + (r - q),
$$

và ta có $-w < r - q < w$ vì $q < w$; do đó $(aX) \bmod (w + 1)$ bằng $r - q$ hoặc $r - q + (w + 1)$, tùy thuộc vào việc $r - q \ge 0$ hay $r - q < 0$.

Một kỹ thuật tương tự có thể được sử dụng để lấy tích của hai số theo mô-đun $(w - 1)$; xem bài tập 8.

Trong các mục sau chúng ta sẽ cần biết các thừa số nguyên tố của $m$ để chọn hệ số nhân $a$ một cách chính xác. Bảng 1 liệt kê phân tích hoàn chỉnh của $w \pm 1$ ra thừa số nguyên tố cho hầu như mọi kích thước từ máy đã biết của máy tính; các phương pháp ở Mục 4.5.4 có thể được dùng để mở rộng bảng này nếu muốn.

Người đọc hẳn sẽ hỏi tại sao chúng ta lại phải bận tâm xem xét việc sử dụng $m = w \pm 1$, khi mà lựa chọn $m = w$ rõ ràng thuận tiện đến vậy. Lý do là vì *khi $m = w$, các chữ số bên phải của $X_n$ kém ngẫu nhiên hơn rất nhiều so với các chữ số bên trái*. Nếu $d$ là một ước số của $m$, và nếu

$$
Y_n = X_n \bmod d,
\tag{3}
$$

chúng ta có thể dễ dàng chỉ ra rằng

$$
Y_{n+1} = (aY_n + c) \bmod d.
\tag{4}
$$

(Vì $X_{n+1} = aX_n + c - qm$ với một số nguyên $q$ nào đó, và việc lấy $\bmod d$ ở cả hai vế làm cho đại lượng $qm$ triệt tiêu mất khi $d$ là một ước của $m$.)

Để minh họa ý nghĩa của Phương trình (4), chẳng hạn hãy giả sử rằng chúng ta có một máy tính nhị phân. Nếu $m = w = 2^e$, thì bốn bit bậc thấp của $X_n$ chính là các số $Y_n = X_n \bmod 2^4$. Ý chính của Phương trình (4) là bốn bit bậc thấp của $\langle X_n \rangle$ tạo thành một dãy đồng dư có chu kỳ với độ dài từ 16 trở xuống. Tương tự, năm bit bậc thấp tuần hoàn với chu kỳ tối đa là 32; còn bit có trọng số nhỏ nhất của $X_n$ thì hoặc là hằng số hoặc luân phiên thay đổi một cách cứng nhắc.

Tình huống này không xảy ra khi $m = w \pm 1$; trong trường hợp đó, các bit bậc thấp của $X_n$ sẽ hành xử ngẫu nhiên chẳng kém gì các bit bậc cao. Ví dụ, nếu $w = 2^{35}$ và $m = 2^{35} - 1$, các số của dãy sẽ không ngẫu nhiên lắm nếu ta chỉ xét số dư của chúng $\bmod 31$, $71$, $127$, hoặc $122921$ (xem Bảng 1); nhưng bit bậc thấp nhất, vốn biểu diễn các số của dãy lấy $\bmod 2$, sẽ ngẫu nhiên một cách thỏa đáng.

Một phương án thay thế khác là chọn $m$ làm số nguyên tố lớn nhất nhỏ hơn $w$. Số nguyên tố này có thể tìm được bằng cách sử dụng các kỹ thuật của Mục 4.5.4, và một bảng gồm các số nguyên tố đủ lớn cũng xuất hiện trong mục đó.

<!-- [Vol. 2 | Book Page 14 | PDF Page 26] -->

**Bảng 1**
PHÂN TÍCH RA THỪA SỐ NGUYÊN TỐ CỦA $w \pm 1$ (PRIME FACTORIZATIONS OF $w \pm 1$)

| $2^e - 1$ | $e$ | $2^e + 1$ |
|---:|:---:|:---|
| $7 \cdot 31 \cdot 151$ | 15 | $3^2 \cdot 11 \cdot 331$ |
| $3 \cdot 5 \cdot 17 \cdot 257$ | 16 | $65537$ |
| $131071$ | 17 | $3 \cdot 43691$ |
| $3^3 \cdot 7 \cdot 19 \cdot 73$ | 18 | $5 \cdot 13 \cdot 37 \cdot 109$ |
| $524287$ | 19 | $3 \cdot 174763$ |
| $3 \cdot 5^2 \cdot 11 \cdot 31 \cdot 41$ | 20 | $17 \cdot 61681$ |
| $7^2 \cdot 127 \cdot 337$ | 21 | $3^2 \cdot 43 \cdot 5419$ |
| $3 \cdot 23 \cdot 89 \cdot 683$ | 22 | $5 \cdot 397 \cdot 2113$ |
| $47 \cdot 178481$ | 23 | $3 \cdot 2796203$ |
| $3^2 \cdot 5 \cdot 7 \cdot 13 \cdot 17 \cdot 241$ | 24 | $97 \cdot 257 \cdot 673$ |
| $31 \cdot 601 \cdot 1801$ | 25 | $3 \cdot 11 \cdot 251 \cdot 4051$ |
| $3 \cdot 2731 \cdot 8191$ | 26 | $5 \cdot 53 \cdot 157 \cdot 1613$ |
| $7 \cdot 73 \cdot 262657$ | 27 | $3^4 \cdot 19 \cdot 87211$ |
| $3 \cdot 5 \cdot 29 \cdot 43 \cdot 113 \cdot 127$ | 28 | $17 \cdot 15790321$ |
| $233 \cdot 1103 \cdot 2089$ | 29 | $3 \cdot 59 \cdot 3033169$ |
| $3^2 \cdot 7 \cdot 11 \cdot 31 \cdot 151 \cdot 331$ | 30 | $5^2 \cdot 13 \cdot 41 \cdot 61 \cdot 1321$ |
| $2147483647$ | 31 | $3 \cdot 715827883$ |
| $3 \cdot 5 \cdot 17 \cdot 257 \cdot 65537$ | 32 | $641 \cdot 6700417$ |
| $7 \cdot 23 \cdot 89 \cdot 599479$ | 33 | $3^2 \cdot 67 \cdot 683 \cdot 20857$ |
| $3 \cdot 43691 \cdot 131071$ | 34 | $5 \cdot 137 \cdot 953 \cdot 26317$ |
| $31 \cdot 71 \cdot 127 \cdot 122921$ | 35 | $3 \cdot 11 \cdot 43 \cdot 281 \cdot 86171$ |
| $3^3 \cdot 5 \cdot 7 \cdot 13 \cdot 19 \cdot 37 \cdot 73 \cdot 109$ | 36 | $17 \cdot 241 \cdot 433 \cdot 38737$ |
| $223 \cdot 616318177$ | 37 | $3 \cdot 1777 \cdot 25781083$ |
| $3 \cdot 174763 \cdot 524287$ | 38 | $5 \cdot 229 \cdot 457 \cdot 525313$ |
| $7 \cdot 79 \cdot 8191 \cdot 121369$ | 39 | $3^2 \cdot 2731 \cdot 22366891$ |
| $3 \cdot 5^2 \cdot 11 \cdot 17 \cdot 31 \cdot 41 \cdot 61681$ | 40 | $257 \cdot 4278255361$ |
| $13367 \cdot 164511353$ | 41 | $3 \cdot 83 \cdot 8831418697$ |
| $3^2 \cdot 7^2 \cdot 43 \cdot 127 \cdot 337 \cdot 5419$ | 42 | $5 \cdot 13 \cdot 29 \cdot 113 \cdot 1429 \cdot 14449$ |
| $431 \cdot 9719 \cdot 2099863$ | 43 | $3 \cdot 2932031007403$ |
| $3 \cdot 5 \cdot 23 \cdot 89 \cdot 397 \cdot 683 \cdot 2113$ | 44 | $17 \cdot 353 \cdot 2931542417$ |
| $7 \cdot 31 \cdot 73 \cdot 151 \cdot 631 \cdot 23311$ | 45 | $3^3 \cdot 11 \cdot 19 \cdot 331 \cdot 18837001$ |
| $3 \cdot 47 \cdot 178481 \cdot 2796203$ | 46 | $5 \cdot 277 \cdot 1013 \cdot 1657 \cdot 30269$ |
| $2351 \cdot 4513 \cdot 13264529$ | 47 | $3 \cdot 283 \cdot 165768537521$ |
| $3^2 \cdot 5 \cdot 7 \cdot 13 \cdot 17 \cdot 97 \cdot 241 \cdot 257 \cdot 673$ | 48 | $193 \cdot 65537 \cdot 22253377$ |
| $179951 \cdot 3203431780337$ | 59 | $3 \cdot 2833 \cdot 37171 \cdot 1824726041$ |
| $3^2 \cdot 5^2 \cdot 7 \cdot 11 \cdot 13 \cdot 31 \cdot 41 \cdot 61 \cdot 151 \cdot 331 \cdot 1321$ | 60 | $17 \cdot 241 \cdot 61681 \cdot 4562284561$ |
| $7^2 \cdot 73 \cdot 127 \cdot 337 \cdot 92737 \cdot 649657$ | 63 | $3^3 \cdot 19 \cdot 43 \cdot 5419 \cdot 77158673929$ |
| $3 \cdot 5 \cdot 17 \cdot 257 \cdot 641 \cdot 65537 \cdot 6700417$ | 64 | $274177 \cdot 67280421310721$ |

| $10^e - 1$ | $e$ | $10^e + 1$ |
|---:|:---:|:---|
| $3^3 \cdot 7 \cdot 11 \cdot 13 \cdot 37$ | 6 | $101 \cdot 9901$ |
| $3^2 \cdot 239 \cdot 4649$ | 7 | $11 \cdot 909091$ |
| $3^2 \cdot 11 \cdot 73 \cdot 101 \cdot 137$ | 8 | $17 \cdot 5882353$ |
| $3^4 \cdot 37 \cdot 333667$ | 9 | $7 \cdot 11 \cdot 13 \cdot 19 \cdot 52579$ |
| $3^2 \cdot 11 \cdot 41 \cdot 271 \cdot 9091$ | 10 | $101 \cdot 3541 \cdot 27961$ |
| $3^2 \cdot 21649 \cdot 513239$ | 11 | $11^2 \cdot 23 \cdot 4093 \cdot 8779$ |
| $3^3 \cdot 7 \cdot 11 \cdot 13 \cdot 37 \cdot 101 \cdot 9901$ | 12 | $73 \cdot 137 \cdot 99990001$ |
| $3^2 \cdot 11 \cdot 17 \cdot 73 \cdot 101 \cdot 137 \cdot 5882353$ | 16 | $353 \cdot 449 \cdot 641 \cdot 1409 \cdot 69857$ |

<!-- [Vol. 2 | Book Page 15 | PDF Page 27] -->

Trong hầu hết các ứng dụng, các bit bậc thấp không đóng vai trò quan trọng, và cách chọn $m = w$ là hoàn toàn thỏa đáng — miễn là lập trình viên sử dụng các số ngẫu nhiên đó một cách khôn ngoan.

Cuộc thảo luận của chúng ta từ đầu đến giờ dựa trên một máy tính biểu diễn số theo kiểu "dấu và độ lớn" (*signed magnitude*) như `MIX`. Những ý tưởng tương tự cũng áp dụng cho các máy sử dụng ký hiệu bù, mặc dù có một số biến thể rất bổ ích. Ví dụ, máy tính DECsystem 20 có 36 bit với số học bù hai (*two's complement*); khi nó tính tích của hai số nguyên không âm, nửa thấp chứa 35 bit có trọng số nhỏ nhất kèm theo dấu cộng. Do đó trên máy này chúng ta nên lấy $w = 2^{35}$, chứ không phải $2^{36}$. Số học bù hai 32-bit trên các máy tính IBM System/370 lại khác: Nửa thấp của một tích chứa trọn vẹn 32 bit. Một số lập trình viên cảm thấy rằng đây là một nhược điểm, vì nửa thấp có thể mang giá trị âm khi các toán hạng đều dương, và việc hiệu chỉnh điều này khá phiền phức; nhưng trên thực tế đó lại là một *ưu điểm* rõ rệt dưới góc độ sinh số ngẫu nhiên, bởi vì chúng ta có thể lấy $m = 2^{32}$ thay vì $2^{31}$ (xem bài tập 4).

### BÀI TẬP (EXERCISES)

**1.** $[M12]$ Trong bài tập 3.2.1–3 chúng ta đã kết luận rằng các bộ sinh đồng dư tốt nhất sẽ có hệ số nhân $a$ nguyên tố cùng nhau với $m$. Hãy chỉ ra rằng khi $m = w$ trong trường hợp này, ta có thể tính $(aX + c) \bmod w$ chỉ bằng *ba* lệnh `MIX`, thay vì bốn lệnh như trong (1), với kết quả xuất hiện trong thanh ghi X.

**2.** $[16]$ Hãy viết một chương trình con `MIX` có các đặc tính sau đây:

$$
\begin{array}{ll}
\text{Trình tự gọi (Calling sequence):} & \mathtt{JMP\ RANDM} \\[4pt]
\text{Điều kiện vào (Entry conditions):} & \text{Ô nhớ }\mathtt{XRAND}\text{ chứa một số nguyên }X. \\[4pt]
\text{Điều kiện ra (Exit conditions):} & X \leftarrow \mathrm{rA} \leftarrow (aX + c) \bmod w,\ \mathrm{rX} \leftarrow 0,\ \text{cờ tràn tắt.}
\end{array}
$$

(Như vậy một lời gọi tới chương trình con này sẽ tạo ra số ngẫu nhiên tiếp theo của một dãy đồng dư tuyến tính.)

**► 3.** $[M25]$ Nhiều máy tính không cung cấp khả năng chia một số dài hai từ máy cho một số dài một từ máy; chúng chỉ cung cấp các phép toán trên các số đơn từ máy, chẳng hạn như $\operatorname{himult}(x, y) = \lfloor xy/w \rfloor$ và $\operatorname{lomult}(x, y) = xy \bmod w$, khi $x$ và $y$ là các số nguyên không âm nhỏ hơn kích thước từ máy $w$. Hãy giải thích cách tính $ax \bmod m$ thông qua $\operatorname{himult}$ và $\operatorname{lomult}$, giả sử rằng $0 \le a, x < m < w$ và $m \perp w$. Bạn có thể sử dụng các hằng số được tính trước phụ thuộc vào $a$, $m$, và $w$.

**► 4.** $[21]$ Thảo luận việc tính toán các dãy đồng dư tuyến tính với $m = 2^{32}$ trên các máy bù hai như dòng máy System/370.

**5.** $[20]$ Cho biết $m$ nhỏ hơn kích thước từ máy, và $x$ cùng $y$ là các số nguyên không âm nhỏ hơn $m$, hãy chỉ ra rằng hiệu $(x - y) \bmod m$ có thể được tính chỉ trong bốn lệnh `MIX` mà không cần bất kỳ phép chia nào. Đoạn mã tốt nhất cho tổng $(x + y) \bmod m$ là gì?

**► 6.** $[20]$ Bài tập liền trước gợi ý rằng phép trừ $\bmod m$ dễ thực hiện hơn phép cộng $\bmod m$. Hãy thảo luận các dãy được sinh bởi quy tắc

$$
X_{n+1} = (aX_n - c) \bmod m.
$$

Những dãy này về bản chất có khác với các dãy đồng dư tuyến tính như được định nghĩa trong văn bản chính hay không? Chúng có phù hợp hơn cho việc tính toán hiệu quả trên máy tính hay không?

<!-- [Vol. 2 | Book Page 16 | PDF Page 28] -->

**7.** $[M24]$ Bạn có thể nhận ra những quy luật nào trong Bảng 1?

**► 8.** $[20]$ Hãy viết một chương trình `MIX` tương tự như (2) để tính $(aX) \bmod (w - 1)$. Hai giá trị $0$ và $w - 1$ được xem là tương đương nhau trong đầu vào và đầu ra của chương trình của bạn.

**► 9.** $[M25]$ Hầu hết các ngôn ngữ lập trình bậc cao không cung cấp một cách tốt để chia một số nguyên hai từ máy cho một số nguyên một từ máy, và cũng không cung cấp phép toán $\operatorname{himult}$ của bài tập 3. Mục đích của bài tập này là tìm một cách hợp lý để khắc phục những hạn chế đó khi chúng ta muốn tính $ax \bmod m$ với biến $x$ và với các hằng số $0 < a < m$.
- **a)** Chứng minh rằng nếu $q = \lfloor m/a \rfloor$, ta có $a(x - (x \bmod q)) = \lfloor x/q \rfloor(m - (m \bmod a))$.
- **b)** Sử dụng đồng nhất thức ở phần (a) để tính $ax \bmod m$ mà không phải tính bất kỳ số nào có giá trị tuyệt đối vượt quá $m$, giả sử rằng $a^2 \le m$.

**10.** $[M26]$ Lời giải cho bài tập 9(b) đôi khi cũng hoạt động ngay cả khi $a^2 > m$. Có chính xác bao nhiêu hệ số nhân $a$ mà với chúng các kết quả trung gian trong phương pháp đó không bao giờ vượt quá $m$, với mọi $x$ nằm giữa $0$ và $m$?

**11.** $[M30]$ Tiếp nối bài tập 9, hãy chứng minh rằng có thể tính $ax \bmod m$ chỉ bằng cách sử dụng các phép toán cơ bản sau đây:
- **i)** $u \times v$, trong đó $u \ge 0$, $v \ge 0$, và $uv < m$;
- **ii)** $\lfloor u/v \rfloor$, trong đó $0 < v \le u < m$;
- **iii)** $(u - v) \bmod m$, trong đó $0 \le u, v < m$.

Trên thực tế, luôn có thể thực hiện việc này với tối đa 12 phép toán thuộc loại (i) và (ii), cùng một số lượng bị chặn các phép toán thuộc loại (iii), không tính việc tính trước các hằng số phụ thuộc vào $a$ và $m$. Ví dụ, hãy giải thích cách tiến hành khi $a$ là $62089911$ và $m$ là $2^{31} - 1$. (Những hằng số này xuất hiện trong Bảng 3.3.4–1.)

**► 12.** $[M28]$ Xét các phép tính bằng giấy bút hoặc bằng bàn tính.
- **a)** Đâu là cách tốt để nhân một số có 10 chữ số cho trước với $10$, theo mô-đun $9999998999$?
- **b)** Cùng câu hỏi trên, nhưng thay vào đó hãy nhân với $999999900$ (theo mô-đun $9999998999$).
- **c)** Giải thích cách tính các lũy thừa $999999900^n \bmod 9999998999$, với $n = 1, 2, 3, \dots\,$.
- **d)** Hãy liên hệ những phép tính như vậy với khai triển thập phân của $1/9999998999$.
- **e)** Chỉ ra rằng những ý tưởng này giúp ta có thể cài đặt một số loại bộ sinh đồng dư tuyến tính có mô-đun cực lớn mà chỉ dùng một vài phép toán cho mỗi số được sinh ra.

**13.** $[M24]$ Lặp lại bài tập liền trước, nhưng với mô-đun $9999999001$ và với các hệ số nhân $10$ và $8999999101$.

**14.** $[M25]$ Tổng quát hóa các ý tưởng của hai bài tập liền trước, qua đó thu được một họ lớn các bộ sinh đồng dư tuyến tính với mô-đun cực lớn.

### 3.2.1.2. Lựa chọn hệ số nhân (Choice of multiplier).

Trong mục này chúng ta sẽ xem xét cách chọn hệ số nhân $a$ sao cho tạo ra được một *chu kỳ có độ dài cực đại* (*period of maximum length*). Một chu kỳ dài là điều thiết yếu đối với bất kỳ dãy nào được dùng làm nguồn sinh số ngẫu nhiên; thật vậy, chúng ta hy vọng rằng chu kỳ chứa nhiều số hơn đáng kể so với lượng số sẽ từng được sử dụng trong một ứng dụng đơn lẻ. Do đó trong mục này chúng ta sẽ quan tâm đến bài toán về độ dài chu kỳ. Tuy nhiên, người đọc cần ghi nhớ rằng chu kỳ dài chỉ là một tiêu chuẩn đáng mong đợi đối với tính ngẫu nhiên của

<!-- [Vol. 2 | Book Page 17 | PDF Page 29] -->

một dãy đồng dư tuyến tính. Ví dụ, khi $a = c = 1$, dãy đơn giản là $X_{n+1} = (X_n + 1) \bmod m$, và dãy này hiển nhiên có chu kỳ với độ dài $m$, nhưng nó lại hoàn toàn chẳng ngẫu nhiên chút nào. Những cân nhắc khác ảnh hưởng đến việc lựa chọn hệ số nhân sẽ được trình bày ở phần sau của chương này.

Vì chỉ có $m$ giá trị khác nhau là khả dĩ, chu kỳ chắc chắn không thể dài hơn $m$. Liệu chúng ta có thể đạt được độ dài cực đại $m$ hay không? Ví dụ ở trên cho thấy rằng điều đó luôn khả thi, mặc dù lựa chọn $a = c = 1$ không mang lại một dãy đáng mong đợi. Hãy khảo sát *tất cả* các cách chọn khả dĩ của $a$, $c$, và $X_0$ mang lại chu kỳ có độ dài $m$. Hóa ra tất cả các giá trị tham số như vậy có thể được đặc trưng hóa hết sức đơn giản; khi $m$ là tích của các số nguyên tố phân biệt, chỉ có $a = 1$ mới tạo ra được chu kỳ đầy đủ, nhưng khi $m$ chia hết cho một lũy thừa bậc cao của một số nguyên tố nào đó thì có một khoảng tự do đáng kể trong việc chọn $a$. Định lý sau đây giúp ta dễ dàng nhận biết liệu chu kỳ cực đại có đạt được hay không.

**Định lý A.** *Dãy đồng dư tuyến tính được xác định bởi $m$, $a$, $c$, và $X_0$ có độ dài chu kỳ bằng $m$ khi và chỉ khi*
- **i)** *$c$ nguyên tố cùng nhau với $m$;*
- **ii)** *$b = a - 1$ là bội của $p$, với mọi số nguyên tố $p$ là ước của $m$;*
- **iii)** *$b$ là bội của $4$, nếu $m$ là bội của $4$.*

Những ý tưởng được sử dụng trong phép chứng minh định lý này đã có từ ít nhất một trăm năm trước. Nhưng phép chứng minh đầu tiên của định lý dưới dạng cụ thể này được đưa ra bởi M. Greenberger trong trường hợp đặc biệt $m = 2^e$ [xem *JACM* **8** (1961), 383–389], và tính đủ của các điều kiện (i), (ii), và (iii) trong trường hợp tổng quát được chứng minh bởi Hull và Dobell [xem *SIAM Review* **4** (1962), 230–254]. Để chứng minh định lý này, trước hết chúng ta sẽ xét một số kết quả bổ trợ thuộc lý thuyết số mà bản thân chúng cũng rất thú vị.

**Bổ đề P.** *Cho $p$ là một số nguyên tố, và $e$ là một số nguyên dương, trong đó $p^e > 2$. Nếu*

$$
x \equiv 1 \pmod{p^e}, \qquad x \not\equiv 1 \pmod{p^{e+1}},
\tag{1}
$$

*thì*

$$
x^p \equiv 1 \pmod{p^{e+1}}, \qquad x^p \not\equiv 1 \pmod{p^{e+2}}.
\tag{2}
$$

*Chứng minh.* Ta có $x = 1 + qp^e$ với một số nguyên $q$ nào đó không phải là bội của $p$. Theo công thức nhị thức

$$
\begin{aligned}
x^p &= 1 + \binom{p}{1}qp^e + \dots + \binom{p}{p-1}q^{p-1}p^{(p-1)e} + q^p p^{pe} \\
&= 1 + qp^{e+1}\left(1 + \frac{1}{p}\binom{p}{2}qp^e + \frac{1}{p}\binom{p}{3}q^2p^{2e} + \dots + \frac{1}{p}\binom{p}{p}q^{p-1}p^{(p-1)e}\right).
\end{aligned}
$$

Đại lượng trong dấu ngoặc đơn là một số nguyên, và trên thực tế, mọi số hạng bên trong dấu ngoặc đơn đều là bội của $p$ ngoại trừ số hạng đầu tiên. Bởi lẽ nếu $1 < k < p$, hệ số nhị thức $\binom{p}{k}$ chia hết cho $p$ (xem bài tập 1.2.6–10); do đó

$$
\frac{1}{p}\binom{p}{k}q^{k-1}p^{(k-1)e}
$$

<!-- [Vol. 2 | Book Page 18 | PDF Page 30] -->

chia hết cho $p^{(k-1)e}$. Còn số hạng cuối cùng là $q^{p-1}p^{(p-1)e-1}$, số này chia hết cho $p$ vì $(p - 1)e > 1$ khi $p^e > 2$. Vậy $x^p \equiv 1 + qp^{e+1} \pmod{p^{e+2}}$, và điều này hoàn tất phép chứng minh. (*Lưu ý:* Một dạng tổng quát hóa của kết quả này xuất hiện trong bài tập 3.2.2–11(a).) $\blacksquare$

**Bổ đề Q.** *Giả sử khai triển của $m$ thành các thừa số nguyên tố là*

$$
m = p_1^{e_1} \dots p_t^{e_t}.
\tag{3}
$$

*Độ dài $\lambda$ của chu kỳ của dãy đồng dư tuyến tính được xác định bởi $(X_0, a, c, m)$ là bội chung nhỏ nhất của các độ dài $\lambda_j$ của chu kỳ của các dãy đồng dư tuyến tính $(X_0 \bmod p_j^{e_j},\, a \bmod p_j^{e_j},\, c \bmod p_j^{e_j},\, p_j^{e_j})$, $1 \le j \le t$.*

*Chứng minh.* Bằng quy nạp theo $t$, chỉ cần chứng minh rằng nếu $m_1$ và $m_2$ nguyên tố cùng nhau, thì độ dài $\lambda$ của dãy đồng dư tuyến tính được xác định bởi các tham số $(X_0, a, c, m_1 m_2)$ là bội chung nhỏ nhất của các độ dài $\lambda_1$ và $\lambda_2$ của chu kỳ của các dãy được xác định bởi $(X_0 \bmod m_1,\, a \bmod m_1,\, c \bmod m_1,\, m_1)$ và $(X_0 \bmod m_2,\, a \bmod m_2,\, c \bmod m_2,\, m_2)$. Chúng ta đã nhận xét ở mục trước, Phương trình (4), rằng nếu các phần tử của ba dãy này lần lượt được ký hiệu là $X_n$, $Y_n$, và $Z_n$, thì ta sẽ có

$$
Y_n = X_n \bmod m_1 \qquad \text{và} \qquad Z_n = X_n \bmod m_2, \qquad \text{với mọi } n \ge 0.
$$

Do đó, theo Luật D của Mục 1.2.4, ta thấy rằng

$$
X_n = X_k \qquad \text{khi và chỉ khi} \qquad Y_n = Y_k \quad \text{và} \quad Z_n = Z_k.
\tag{4}
$$

Gọi $\lambda'$ là bội chung nhỏ nhất của $\lambda_1$ và $\lambda_2$; chúng ta muốn chứng minh rằng $\lambda' = \lambda$. Vì $X_n = X_{n+\lambda}$ với mọi $n$ đủ lớn, ta có $Y_n = Y_{n+\lambda}$ (do đó $\lambda$ là bội của $\lambda_1$) và $Z_n = Z_{n+\lambda}$ (do đó $\lambda$ là bội của $\lambda_2$), suy ra ta phải có $\lambda \ge \lambda'$. Hơn nữa, ta biết rằng $Y_n = Y_{n+\lambda'}$ và $Z_n = Z_{n+\lambda'}$ với mọi $n$ đủ lớn; vì vậy, theo (4), $X_n = X_{n+\lambda'}$. Điều này chứng tỏ $\lambda \le \lambda'$. $\blacksquare$

Bây giờ chúng ta đã sẵn sàng để chứng minh Định lý A. Bổ đề Q cho chúng ta biết rằng chỉ cần chứng minh định lý khi $m$ là lũy thừa của một số nguyên tố, bởi vì

$$
p_1^{e_1} \dots p_t^{e_t} = \lambda = \operatorname{lcm}(\lambda_1, \dots, \lambda_t) \le \lambda_1 \dots \lambda_t \le p_1^{e_1} \dots p_t^{e_t}
$$

sẽ đúng khi và chỉ khi $\lambda_j = p_j^{e_j}$ với $1 \le j \le t$.

Do đó, hãy giả sử rằng $m = p^e$, trong đó $p$ là số nguyên tố và $e$ là một số nguyên dương. Định lý hiển nhiên đúng khi $a = 1$, nên ta có thể lấy $a > 1$. Chu kỳ có thể có độ dài $m$ khi và chỉ khi mỗi số nguyên khả dĩ $0 \le x < m$ đều xuất hiện trong chu kỳ, vì không có giá trị nào xuất hiện trong chu kỳ quá một lần. Do đó chu kỳ có độ dài $m$ khi và chỉ khi chu kỳ của dãy với $X_0 = 0$ có độ dài $m$, và ta hoàn toàn có quyền giả sử rằng $X_0 = 0$. Theo công thức 3.2.1–(6) ta có

$$
X_n = \left(\frac{a^n - 1}{a - 1}\right) c \bmod m.
\tag{5}
$$

Nếu $c$ không nguyên tố cùng nhau với $m$, giá trị $X_n$ này không bao giờ có thể bằng $1$, nên điều kiện (i) của định lý là điều kiện cần. Chu kỳ có độ dài $m$ khi và chỉ

<!-- [Vol. 2 | Book Page 19 | PDF Page 31] -->

khi giá trị dương nhỏ nhất của $n$ mà tại đó $X_n = X_0 = 0$ là $n = m$. Theo (5) và điều kiện (i), định lý của chúng ta bây giờ quy về việc chứng minh sự kiện sau đây:

**Bổ đề R.** *Giả sử rằng $1 < a < p^e$, trong đó $p$ là số nguyên tố. Nếu $\lambda$ là số nguyên dương nhỏ nhất sao cho $(a^\lambda - 1)/(a - 1) \equiv 0 \pmod{p^e}$, thì*

$$
\lambda = p^e \qquad \text{*khi và chỉ khi*} \qquad
\begin{cases}
a \equiv 1 \pmod p & \text{*khi* } p > 2, \\
a \equiv 1 \pmod 4 & \text{*khi* } p = 2.
\end{cases}
$$

*Chứng minh.* Giả sử rằng $\lambda = p^e$. Nếu $a \not\equiv 1 \pmod p$, thì $(a^n - 1)/(a - 1) \equiv 0 \pmod{p^e}$ khi và chỉ khi $a^n - 1 \equiv 0 \pmod{p^e}$. Khi đó điều kiện $a^{p^e} - 1 \equiv 0 \pmod{p^e}$ kéo theo $a^{p^e} \equiv 1 \pmod p$; nhưng theo Định lý 1.2.4F ta có $a^{p^e} \equiv a \pmod p$, do đó $a \not\equiv 1 \pmod p$ dẫn đến mâu thuẫn. Còn nếu $p = 2$ và $a \equiv 3 \pmod 4$, ta có

$$
(a^{2^{e-1}} - 1)/(a - 1) \equiv 0 \pmod{2^e}
$$

theo bài tập 8. Những lập luận này chỉ ra rằng nhìn chung điều kiện cần là phải có $a = 1 + qp^f$, trong đó $p^f > 2$ và $q$ không phải là bội của $p$, bất cứ khi nào $\lambda = p^e$.

Chỉ còn phải chứng minh rằng điều kiện này là *đủ* để làm cho $\lambda = p^e$. Bằng cách áp dụng lặp đi lặp lại Bổ đề P, ta thấy rằng

$$
a^{p^g} \equiv 1 \pmod{p^{f+g}}, \qquad a^{p^g} \not\equiv 1 \pmod{p^{f+g+1}},
$$

với mọi $g \ge 0$, và do đó

$$
\begin{aligned}
(a^{p^g} - 1)/(a - 1) &\equiv 0 \pmod{p^g}, \\
(a^{p^g} - 1)/(a - 1) &\not\equiv 0 \pmod{p^{g+1}}.
\end{aligned}
\tag{6}
$$

Nói riêng, $(a^{p^e} - 1)/(a - 1) \equiv 0 \pmod{p^e}$. Bây giờ dãy đồng dư $(0, a, 1, p^e)$ có $X_n = (a^n - 1)/(a - 1) \bmod p^e$; vì vậy nó có chu kỳ với độ dài $\lambda$, nghĩa là, $X_n = 0$ khi và chỉ khi $n$ là bội của $\lambda$. Suy ra $p^e$ là bội của $\lambda$. Điều này chỉ có thể xảy ra nếu $\lambda = p^g$ với một $g$ nào đó, và các hệ thức trong (6) kéo theo $\lambda = p^e$, hoàn tất phép chứng minh. $\blacksquare$

Phép chứng minh Định lý A đến đây đã hoàn tất. $\blacksquare$

Chúng ta sẽ khép lại mục này bằng cách xem xét trường hợp đặc biệt của các bộ sinh nhân tính thuần túy, khi $c = 0$. Mặc dù quá trình sinh số ngẫu nhiên nhanh hơn một chút trong trường hợp này, Định lý A cho chúng ta thấy rằng không thể đạt được độ dài chu kỳ cực đại. Trên thực tế, điều này khá hiển nhiên, vì lúc này dãy thỏa mãn hệ thức

$$
X_{n+1} = aX_n \bmod m,
\tag{7}
$$

và giá trị $X_n = 0$ không bao giờ được phép xuất hiện, kẻo dãy sẽ suy biến về không. Tổng quát hơn, nếu $d$ là một ước số bất kỳ của $m$ và nếu $X_n$ là bội của $d$, thì tất cả các phần tử kế tiếp $X_{n+1}, X_{n+2}, \dots$ của dãy nhân tính đều sẽ là bội của $d$. Vì vậy khi $c = 0$, chúng ta sẽ muốn $X_n$ nguyên tố cùng nhau với $m$ với mọi $n$, và điều này giới hạn độ dài của chu kỳ ở mức tối đa là $\varphi(m)$, tức số lượng các số nguyên nằm giữa $0$ và $m$ mà nguyên tố cùng nhau với $m$.

<!-- [Vol. 2 | Book Page 20 | PDF Page 32] -->

Vẫn có thể đạt được một chu kỳ đủ dài ở mức chấp nhận được ngay cả khi chúng ta quy định rằng $c = 0$. Bây giờ hãy thử tìm các điều kiện trên hệ số nhân để chu kỳ dài nhất có thể trong trường hợp đặc biệt này.

Theo Bổ đề Q, chu kỳ của dãy phụ thuộc hoàn toàn vào chu kỳ của các dãy khi $m = p^e$, vì vậy hãy xét tình huống đó. Ta có $X_n = a^n X_0 \bmod p^e$, và rõ ràng là chu kỳ sẽ có độ dài bằng $1$ nếu $a$ là bội của $p$, nên ta lấy $a$ nguyên tố cùng nhau với $p$. Khi đó chu kỳ là số nguyên nhỏ nhất $\lambda$ sao cho $X_0 = a^\lambda X_0 \bmod p^e$. Nếu ước số chung lớn nhất của $X_0$ và $p^e$ là $p^f$, điều kiện này tương đương với

$$
a^\lambda \equiv 1 \pmod{p^{e-f}}.
\tag{8}
$$

Theo định lý Euler (bài tập 1.2.4–28), $a^{\varphi(p^{e-f})} \equiv 1 \pmod{p^{e-f}}$; do đó $\lambda$ là một ước của

$$
\varphi(p^{e-f}) = p^{e-f-1}(p - 1).
$$

Khi $a$ nguyên tố cùng nhau với $m$, số nguyên nhỏ nhất $\lambda$ sao cho $a^\lambda \equiv 1 \pmod m$ theo quy ước được gọi là *cấp của $a$ theo mô-đun $m$* (*the order of $a$ modulo $m$*). Bất kỳ giá trị nào như vậy của $a$ có cấp *lớn nhất* có thể theo mô-đun $m$ được gọi là một *phần tử nguyên thủy* (*primitive element*) theo mô-đun $m$.

Gọi $\lambda(m)$ là cấp của một phần tử nguyên thủy, cụ thể là cấp lớn nhất có thể, theo mô-đun $m$. Những nhận xét ở trên chỉ ra rằng $\lambda(p^e)$ là một ước của $p^{e-1}(p - 1)$; với một chút cẩn thận (xem các bài tập từ 11 đến 16 dưới đây) chúng ta có thể đưa ra giá trị chính xác của $\lambda(m)$ trong mọi trường hợp như sau:

$$
\begin{gathered}
\lambda(2) = 1, \qquad \lambda(4) = 2, \qquad \lambda(2^e) = 2^{e-2} \quad \text{nếu } e \ge 3; \\
\lambda(p^e) = p^{e-1}(p - 1), \qquad \text{nếu } p > 2; \\
\lambda(p_1^{e_1} \dots p_t^{e_t}) = \operatorname{lcm}\bigl(\lambda(p_1^{e_1}), \dots, \lambda(p_t^{e_t})\bigr).
\end{gathered}
\tag{9}
$$

Những nhận xét của chúng ta có thể được tóm tắt trong định lý sau đây:

**Định lý B.** [C. F. Gauss, *Disquisitiones Arithmeticæ* (1801), §90–92.] *Chu kỳ cực đại khả dĩ khi $c = 0$ là $\lambda(m)$, trong đó $\lambda(m)$ được định nghĩa ở (9). Chu kỳ này đạt được nếu*
- **i)** *$X_0$ nguyên tố cùng nhau với $m$;*
- **ii)** *$a$ là một phần tử nguyên thủy theo mô-đun $m$.* $\blacksquare$

Lưu ý rằng chúng ta có thể thu được chu kỳ có độ dài $m - 1$ nếu $m$ là số nguyên tố; độ dài này chỉ kém độ dài cực đại đúng một đơn vị, nên xét trên mọi phương diện thực tế thì một chu kỳ như vậy đã dài đúng như chúng ta mong muốn.

Câu hỏi đặt ra bây giờ là, làm thế nào chúng ta có thể tìm được các phần tử nguyên thủy theo mô-đun $m$? Các bài tập ở cuối mục này cho chúng ta biết rằng có một câu trả lời khá đơn giản khi $m$ là số nguyên tố hoặc lũy thừa của một số nguyên tố, cụ thể là các kết quả được phát biểu trong định lý tiếp theo của chúng ta.

**Định lý C.** *Số $a$ là một phần tử nguyên thủy theo mô-đun $p^e$ khi và chỉ khi một trong các trường hợp sau đây được thỏa mãn:*
- **i)** *$p = 2$, $e = 1$, và $a$ là số lẻ;*

<!-- [Vol. 2 | Book Page 21 | PDF Page 33] -->

- **ii)** *$p = 2$, $e = 2$, và $a \bmod 4 = 3$;*
- **iii)** *$p = 2$, $e = 3$, và $a \bmod 8 = 3, 5,$ hoặc $7$;*
- **iv)** *$p = 2$, $e \ge 4$, và $a \bmod 8 = 3$ hoặc $5$;*
- **v)** *$p$ là số lẻ, $e = 1$, $a \not\equiv 0 \pmod p$, và $a^{(p-1)/q} \not\equiv 1 \pmod p$ với mọi ước nguyên tố $q$ của $p - 1$;*
- **vi)** *$p$ là số lẻ, $e > 1$, $a$ thỏa mãn các điều kiện của (v), và $a^{p-1} \not\equiv 1 \pmod{p^2}$.* $\blacksquare$

Các điều kiện (v) và (vi) của định lý này có thể dễ dàng kiểm tra trên máy tính đối với các giá trị lớn của $p$, bằng cách sử dụng những phương pháp hiệu quả để tính lũy thừa được thảo luận trong Mục 4.6.3, nếu chúng ta biết các ước số của $p - 1$.

Định lý C chỉ áp dụng cho các lũy thừa của số nguyên tố. Nhưng nếu chúng ta được cho các giá trị $a_j$ nguyên thủy theo mô-đun $p_j^{e_j}$, ta có thể tìm một giá trị duy nhất $a$ sao cho $a \equiv a_j \pmod{p_j^{e_j}}$, với $1 \le j \le t$, bằng cách sử dụng thuật toán phần dư Trung Hoa (*Chinese remainder algorithm*) được thảo luận trong Mục 4.3.2; số $a$ này sẽ là một phần tử nguyên thủy theo mô-đun $p_1^{e_1} \dots p_t^{e_t}$. Do đó có một cách tương đối hiệu quả để kiến thiết các hệ số nhân thỏa mãn điều kiện của Định lý B, đối với bất kỳ mô-đun $m$ có kích thước vừa phải nào, mặc dù các phép tính có thể hơi dài dòng trong trường hợp tổng quát.

Trong trường hợp phổ biến $m = 2^e$, với $e \ge 4$, các điều kiện ở trên rút gọn thành một yêu cầu duy nhất là $a \equiv 3$ hoặc $5 \pmod 8$. Trong trường hợp này, một phần tư trong tổng số tất cả các hệ số nhân khả dĩ sẽ làm cho độ dài chu kỳ bằng $m/4$, và $m/4$ là mức cực đại khả dĩ khi $c = 0$.

Trường hợp phổ biến thứ hai là khi $m = 10^e$. Sử dụng Bổ đề P và Q, không khó để thu được các điều kiện cần và đủ nhằm đạt được chu kỳ cực đại trong trường hợp máy tính thập phân (xem bài tập 18):

**Định lý D.** *Nếu $m = 10^e$, $e \ge 5$, $c = 0$, và $X_0$ không phải là bội của $2$ hoặc $5$, thì chu kỳ của dãy đồng dư tuyến tính bằng $5 \times 10^{e-2}$ khi và chỉ khi $a \bmod 200$ bằng một trong $32$ giá trị sau đây:*

$$
\begin{array}{r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r@{\ }r}
3, & 11, & 13, & 19, & 21, & 27, & 29, & 37, & 53, & 59, & 61, & 67, & 69, & 77, & 83, & 91, \ 109, \ 117, \\
123, & 131, & 133, & 139, & 141, & 147, & 163, & 171, & 173, & 179, & 181, & 187, & 189, & 197.\quad \blacksquare
\end{array}
\tag{10}
$$

### BÀI TẬP (EXERCISES)

**1.** $[10]$ Độ dài chu kỳ của dãy đồng dư tuyến tính với $X_0 = 5772156648$, $a = 3141592621$, $c = 2718281829$, và $m = 10000000000$ là bao nhiêu?

**2.** $[10]$ Hai điều kiện sau đây có đủ để đảm bảo chu kỳ đạt độ dài cực đại khi $m$ là một lũy thừa của $2$ hay không? "(i) $c$ là số lẻ; (ii) $a \bmod 4 = 1$."

**3.** $[13]$ Giả sử rằng $m = 10^e$, trong đó $e \ge 2$, và giả sử thêm rằng $c$ là số lẻ và không phải là bội của $5$. Chứng minh rằng dãy đồng dư tuyến tính sẽ có chu kỳ đạt độ dài cực đại khi và chỉ khi $a \bmod 20 = 1$.

**4.** $[M20]$ Giả sử rằng $m = 2^e$ và $X_0 = 0$. Nếu hai số $a$ và $c$ thỏa mãn các điều kiện của Định lý A, thì giá trị của $X_{2^{e-1}}$ là bao nhiêu?

**5.** $[14]$ Tìm tất cả các hệ số nhân $a$ thỏa mãn các điều kiện của Định lý A khi $m = 2^{35} + 1$. (Các thừa số nguyên tố của $m$ có thể tìm thấy trong Bảng 3.2.1.1–1.)

<!-- [Vol. 2 | Book Page 22 | PDF Page 34] -->

**► 6.** $[20]$ Tìm tất cả các hệ số nhân $a$ thỏa mãn các điều kiện của Định lý A khi $m = 10^6 - 1$. (Xem Bảng 3.2.1.1–1.)

**► 7.** $[M23]$ Chu kỳ của một dãy đồng dư không nhất thiết phải bắt đầu từ $X_0$, nhưng chúng ta luôn có thể tìm được các chỉ số $\mu \ge 0$ và $\lambda > 0$ sao cho $X_{n+\lambda} = X_n$ bất cứ khi nào $n \ge \mu$, và $\mu$ cùng $\lambda$ là các giá trị nhỏ nhất có thể có tính chất này. (Xem bài tập 3.1–6 và 3.2.1–1.) Nếu $\mu_j$ và $\lambda_j$ là các chỉ số tương ứng với các dãy

$$
(X_0 \bmod p_j^{e_j},\, a \bmod p_j^{e_j},\, c \bmod p_j^{e_j},\, p_j^{e_j}),
$$

và nếu $\mu$ cùng $\lambda$ tương ứng với dãy hợp thành $(X_0, a, c, p_1^{e_1} \dots p_t^{e_t})$, thì Bổ đề Q phát biểu rằng $\lambda$ là bội chung nhỏ nhất của $\lambda_1, \dots, \lambda_t$. Giá trị của $\mu$ tính theo các giá trị của $\mu_1, \dots, \mu_t$ là gì? Giá trị lớn nhất có thể của $\mu$ thu được bằng cách thay đổi $X_0$, $a$, và $c$, khi $m = p_1^{e_1} \dots p_t^{e_t}$ cố định, là bao nhiêu?

**8.** $[M20]$ Chứng minh rằng nếu $a \bmod 4 = 3$, ta có $(a^{2^{e-1}} - 1)/(a - 1) \equiv 0 \pmod{2^e}$ khi $e > 1$. (Sử dụng Bổ đề P.)

**► 9.** $[M22]$ (W. E. Thomson.) Khi $c = 0$ và $m = 2^e \ge 16$, Định lý B và C nói rằng chu kỳ có độ dài $2^{e-2}$ khi và chỉ khi hệ số nhân $a$ thỏa mãn $a \bmod 8 = 3$ hoặc $a \bmod 8 = 5$. Hãy chỉ ra rằng mọi dãy như vậy về thực chất là một dãy đồng dư tuyến tính với $m = 2^{e-2}$, có chu kỳ *đầy đủ*, theo nghĩa sau đây:
- **a)** Nếu $X_{n+1} = (4c + 1)X_n \bmod 2^e$, và $X_n = 4Y_n + 1$, thì

$$
Y_{n+1} = \bigl((4c + 1)Y_n + c\bigr) \bmod 2^{e-2}.
$$

- **b)** Nếu $X_{n+1} = (4c - 1)X_n \bmod 2^e$, và $X_n = \bigl((-1)^n(4Y_n + 1)\bigr) \bmod 2^e$, thì

$$
Y_{n+1} = \bigl((1 - 4c)Y_n - c\bigr) \bmod 2^{e-2}.
$$

[*Lưu ý:* Trong các công thức này, $c$ là một số nguyên lẻ. Trong các tài liệu chuyên ngành có một số phát biểu cho rằng các dãy với $c = 0$ thỏa mãn Định lý B bằng cách nào đó ngẫu nhiên hơn các dãy thỏa mãn Định lý A, bất chấp thực tế là chu kỳ trong trường hợp Định lý B chỉ dài bằng một phần tư. Bài tập này bác bỏ những phát biểu như vậy; về bản chất, chúng ta phải hy sinh hai bit của độ dài từ máy để tiết kiệm phép cộng thêm $c$, khi $m$ là một lũy thừa của $2$.]

**10.** $[M21]$ Với những giá trị nào của $m$ thì $\lambda(m) = \varphi(m)$?

**► 11.** $[M28]$ Cho $x$ là một số nguyên lẻ lớn hơn $1$. (a) Chứng minh rằng tồn tại duy nhất một số nguyên $f > 1$ sao cho $x \equiv 2^f \pm 1 \pmod{2^{f+1}}$. (b) Cho biết $1 < x < 2^e - 1$ và $f$ là số nguyên tương ứng từ phần (a), hãy chứng minh rằng cấp của $x$ theo mô-đun $2^e$ là $2^{e-f}$. (c) Nói riêng, kết quả này chứng minh các phần (i)–(iv) của Định lý C.

**12.** $[M26]$ Cho $p$ là một số nguyên tố lẻ. Nếu $e > 1$, hãy chứng minh rằng $a$ là một phần tử nguyên thủy theo mô-đun $p^e$ khi và chỉ khi $a$ là một phần tử nguyên thủy theo mô-đun $p$ và $a^{p-1} \not\equiv 1 \pmod{p^2}$. (Vì mục đích của bài tập này, hãy giả sử rằng $\lambda(p^e) = p^{e-1}(p - 1)$. Sự kiện này được chứng minh trong bài tập 14 và 16 dưới đây.)

**13.** $[M22]$ Cho $p$ là số nguyên tố. Cho biết $a$ không phải là một phần tử nguyên thủy theo mô-đun $p$, hãy chứng minh rằng hoặc $a$ là bội của $p$ hoặc $a^{(p-1)/q} \equiv 1 \pmod p$ với một số nguyên tố $q$ nào đó là ước của $p - 1$.

**14.** $[M18]$ Nếu $e > 1$ và $p$ là một số nguyên tố lẻ, và nếu $a$ là một phần tử nguyên thủy theo mô-đun $p$, hãy chứng minh rằng hoặc $a$ hoặc $a + p$ là một phần tử nguyên thủy theo mô-đun $p^e$. [*Gợi ý:* Xem bài tập 12.]

<!-- [Vol. 2 | Book Page 23 | PDF Page 35] -->

**15.** $[M29]$ (a) Cho $a_1$ và $a_2$ nguyên tố cùng nhau với $m$, và gọi cấp của chúng theo mô-đun $m$ lần lượt là $\lambda_1$ và $\lambda_2$. Nếu $\lambda$ là bội chung nhỏ nhất của $\lambda_1$ và $\lambda_2$, hãy chứng minh rằng $a_1^{\kappa_1} a_2^{\kappa_2}$ có cấp $\lambda$ theo mô-đun $m$, với các số nguyên thích hợp $\kappa_1$ và $\kappa_2$. [*Gợi ý:* Trước hết hãy xét trường hợp $\lambda_1$ nguyên tố cùng nhau với $\lambda_2$.] (b) Gọi $\lambda(m)$ là cấp lớn nhất của một phần tử bất kỳ theo mô-đun $m$. Chứng minh rằng $\lambda(m)$ là bội của cấp của mỗi phần tử theo mô-đun $m$; nghĩa là, chứng minh rằng $a^{\lambda(m)} \equiv 1 \pmod m$ bất cứ khi nào $a$ nguyên tố cùng nhau với $m$. (Không sử dụng Định lý B.)

**► 16.** $[M24]$ (*Sự tồn tại của căn nguyên thủy — Existence of primitive roots.*) Cho $p$ là một số nguyên tố.
- **a)** Xét đa thức $f(x) = x^n + c_1 x^{n-1} + \dots + c_n$, trong đó các hệ số $c$ là các số nguyên. Cho biết $a$ là một số nguyên sao cho $f(a) \equiv 0 \pmod p$, hãy chứng minh rằng tồn tại một đa thức

$$
q(x) = x^{n-1} + q_1 x^{n-2} + \dots + q_{n-1}
$$

với các hệ số nguyên sao cho $f(x) \equiv (x - a)q(x) \pmod p$ với mọi số nguyên $x$.
- **b)** Cho $f(x)$ là một đa thức như trong (a). Chứng minh rằng $f(x)$ có tối đa $n$ "nghiệm" phân biệt theo mô-đun $p$; nghĩa là, có tối đa $n$ số nguyên $a$, với $0 \le a < p$, sao cho $f(a) \equiv 0 \pmod p$.
- **c)** Do kết quả của bài tập 15(b), đa thức $f(x) = x^{\lambda(p)} - 1$ có $p - 1$ nghiệm phân biệt; suy ra tồn tại một số nguyên $a$ có cấp bằng $p - 1$.

**17.** $[M26]$ Không phải tất cả các giá trị được liệt kê trong Định lý D đều sẽ được tìm thấy bằng phép dựng trong văn bản chính; chẳng hạn, $11$ không phải là phần tử nguyên thủy theo mô-đun $5^e$. Làm sao điều này có thể xảy ra được, khi mà $11$ *là* phần tử nguyên thủy theo mô-đun $10^e$, theo Định lý D? Những giá trị nào được liệt kê trong Định lý D là các phần tử nguyên thủy theo *cả hai* mô-đun $2^e$ và $5^e$?

**18.** $[M25]$ Chứng minh Định lý D. (Xem bài tập liền trước.)

**19.** $[40]$ Lập một bảng gồm một số hệ số nhân phù hợp, $a$, cho mỗi giá trị của $m$ được liệt kê trong Bảng 3.2.1.1–1, giả sử rằng $c = 0$.

**► 20.** $[M24]$ (G. Marsaglia.) Mục đích của bài tập này là nghiên cứu độ dài chu kỳ của một dãy đồng dư tuyến tính *tùy ý*. Đặt $Y_n = 1 + a + \dots + a^{n-1}$, sao cho $X_n = (AY_n + X_0) \bmod m$ với một hằng số $A$ nào đó theo Phương trình 3.2.1–(8).
- **a)** Chứng minh rằng độ dài chu kỳ của $\langle X_n \rangle$ chính là độ dài chu kỳ của $\langle Y_n \bmod m' \rangle$, trong đó $m' = m/\gcd(A, m)$.
- **b)** Chứng minh rằng độ dài chu kỳ của $\langle Y_n \bmod p^e \rangle$ thỏa mãn các tính chất sau đây khi $p$ là số nguyên tố: (i) Nếu $a \bmod p = 0$, độ dài đó bằng $1$. (ii) Nếu $a \bmod p = 1$, độ dài đó bằng $p^e$, ngoại trừ khi $p = 2$ và $e \ge 2$ và $a \bmod 4 = 3$. (iii) Nếu $p = 2$, $e \ge 2$, và $a \bmod 4 = 3$, độ dài đó bằng hai lần cấp của $a$ theo mô-đun $p^e$ (xem bài tập 11), trừ phi $a \equiv -1 \pmod{2^e}$ thì khi đó nó bằng $2$. (iv) Nếu $a \bmod p > 1$, độ dài đó bằng cấp của $a$ theo mô-đun $p^e$.

**21.** $[M25]$ Trong một dãy đồng dư tuyến tính có chu kỳ cực đại, đặt $X_0 = 0$ và gọi $s$ là số nguyên dương nhỏ nhất sao cho $a^s \equiv 1 \pmod m$. Chứng minh rằng $\gcd(X_s, m) = s$.

**► 22.** $[M25]$ Thảo luận bài toán tìm các mô-đun $m = b^k \pm b^l \pm 1$ sao cho các bộ sinh trừ-có-mượn (*subtract-with-borrow*) và cộng-có-nhớ (*add-with-carry*) của bài tập 3.2.1.1–14 sẽ có chu kỳ rất dài.

### 3.2.1.3. Độ mạnh (Potency).

Trong mục liền trước, chúng ta đã chỉ ra rằng chu kỳ cực đại có thể đạt được khi $b = a - 1$ là bội của mỗi số nguyên tố là ước của $m$; và $b$ cũng phải là bội của $4$ nếu $m$ là bội của $4$. Nếu $z$ là cơ số của cỗ máy đang được sử dụng — sao cho $z = 2$ đối với máy tính nhị phân, và $z = 10$ đối với

<!-- [Vol. 2 | Book Page 24 | PDF Page 36] -->

máy tính thập phân — và nếu $m$ là kích thước từ máy $z^e$, thì hệ số nhân

$$
a = z^k + 1, \qquad 2 \le k < e
\tag{1}
$$

thỏa mãn các điều kiện này. Định lý 3.2.1.2A cũng nói rằng chúng ta có thể lấy $c = 1$. Hệ thức truy hồi lúc này có dạng

$$
X_{n+1} = \bigl((z^k + 1)X_n + 1\bigr) \bmod z^e,
\tag{2}
$$

và phương trình này gợi ý rằng chúng ta có thể tránh được phép nhân; chỉ cần dịch bit/chữ số và cộng là đủ.

Ví dụ, giả sử chúng ta chọn $a = B^2 + 1$, trong đó $B$ là kích thước byte của máy `MIX`. Đoạn mã

$$
\mathtt{LDA\ X;\quad SLA\ 2;\quad ADD\ X;\quad INCA\ 1}
\tag{3}
$$

có thể được dùng thay cho các lệnh đã cho trong Mục 3.2.1.1, và thời gian thực thi giảm từ $16u$ xuống còn $7u$.

Vì lý do này, các hệ số nhân có dạng (1) đã được thảo luận rộng rãi trong các tài liệu chuyên ngành, và thực tế chúng đã được nhiều tác giả khuyên dùng. Tuy nhiên, những năm đầu thử nghiệm với phương pháp này đã cho thấy một cách dứt khoát rằng *cần phải tránh các hệ số nhân có dạng đơn giản như trong (1)*. Các con số được sinh ra đơn giản là không đủ ngẫu nhiên.

Ở phần sau của chương này chúng ta sẽ thảo luận một số lý thuyết khá tinh vi giúp lý giải sự yếu kém của tất cả các bộ sinh số ngẫu nhiên đồng dư tuyến tính vốn được biết là tệ. Tuy nhiên, một số bộ sinh (chẳng hạn như (2)) tệ đến mức có thể dùng một lý thuyết tương đối đơn giản để loại bỏ chúng. Lý thuyết đơn giản này gắn liền với khái niệm "độ mạnh" (*potency*), mà chúng ta sẽ thảo luận ngay bây giờ.

*Độ mạnh* (*potency*) của một dãy đồng dư tuyến tính có chu kỳ cực đại được định nghĩa là số nguyên nhỏ nhất $s$ sao cho

$$
b^s \equiv 0 \pmod m.
\tag{4}
$$

(Một số nguyên $s$ như vậy sẽ luôn tồn tại khi hệ số nhân thỏa mãn các điều kiện của Định lý 3.2.1.2A, vì $b$ là bội của mọi số nguyên tố là ước của $m$.)

Chúng ta có thể phân tích tính ngẫu nhiên của dãy bằng cách lấy $X_0 = 0$, vì $0$ xuất hiện ở đâu đó trong chu kỳ. Với giả thiết này, Phương trình 3.2.1–(6) rút gọn thành

$$
X_n = \bigl((a^n - 1)c/b\bigr) \bmod m;
$$

và nếu chúng ta khai triển $a^n - 1 = (b + 1)^n - 1$ theo định lý nhị thức, ta thấy rằng

$$
X_n = c\left(n + \binom{n}{2}b + \dots + \binom{n}{s}b^{s-1}\right) \bmod m.
\tag{5}
$$

Tất cả các số hạng chứa $b^s$, $b^{s+1}$, v.v., đều có thể bỏ qua, vì chúng là bội của $m$.

Phương trình (5) mang lại nhiều điều bổ ích, nên chúng ta sẽ xét một số trường hợp đặc biệt. Nếu $a = 1$, độ mạnh bằng $1$; và $X_n \equiv cn \pmod m$, như chúng ta đã nhận xét, nên dãy chắc chắn không ngẫu nhiên. Nếu độ mạnh bằng $2$, ta có $X_n \equiv cn + cb\binom{n}{2}$, và một lần nữa dãy lại không ngẫu nhiên lắm; thật vậy,

$$
X_{n+1} - X_n \equiv c + cbn
$$

<!-- [Vol. 2 | Book Page 25 | PDF Page 37] -->

trong trường hợp này, nên hiệu giữa các số được sinh liên tiếp thay đổi theo một quy luật đơn giản từ giá trị này của $n$ sang giá trị tiếp theo. Điểm $(X_n, X_{n+1}, X_{n+2})$ luôn nằm trên một trong bốn mặt phẳng

$$
\begin{aligned}
x - 2y + z &= d + m, &\qquad x - 2y + z &= d - m, \\
x - 2y + z &= d, &\qquad x - 2y + z &= d - 2m,
\end{aligned}
$$

trong không gian ba chiều, trong đó $d = cb \bmod m$.

Nếu độ mạnh bằng $3$, dãy bắt đầu trông có vẻ ngẫu nhiên hơn đôi chút, nhưng vẫn có mức độ phụ thuộc cao giữa $X_n$, $X_{n+1}$, và $X_{n+2}$; các phép thử cho thấy những dãy có độ mạnh bằng $3$ vẫn chưa đủ tốt. Những kết quả hợp lý đã được ghi nhận khi độ mạnh từ $4$ trở lên, nhưng chúng đã bị những người khác phản bác. Độ mạnh ít nhất bằng $5$ dường như là cần thiết để có các giá trị đủ ngẫu nhiên.

Ví dụ, giả sử rằng $m = 2^{35}$ và $a = 2^k + 1$. Khi đó $b = 2^k$, nên ta thấy rằng giá trị $b^2 = 2^{2k}$ là bội của $m$ khi $k \ge 18$: Độ mạnh bằng $2$. Nếu $k = 17, 16, \dots, 12$, độ mạnh bằng $3$, và độ mạnh bằng $4$ đạt được với $k = 11, 10, 9$. Do đó, các hệ số nhân duy nhất có thể chấp nhận được dưới góc độ độ mạnh phải có $k \le 8$. Điều này có nghĩa là $a \le 257$, mà lát nữa chúng ta sẽ thấy rằng các hệ số nhân *nhỏ* cũng cần phải tránh. Như vậy hiện giờ chúng ta đã loại bỏ toàn bộ các hệ số nhân có dạng $2^k + 1$ khi $m = 2^{35}$.

Khi $m$ bằng $w \pm 1$, trong đó $w$ là kích thước từ máy, $m$ nhìn chung không chia hết cho các lũy thừa bậc cao của các số nguyên tố, và không thể có độ mạnh cao (xem bài tập 6). Vì vậy trong trường hợp này, *không* nên sử dụng phương pháp chu kỳ cực đại; thay vào đó nên áp dụng phương pháp nhân thuần túy với $c = 0$.

Cần phải nhấn mạnh rằng độ mạnh cao là điều kiện cần nhưng chưa đủ cho tính ngẫu nhiên; chúng ta chỉ sử dụng khái niệm độ mạnh để loại bỏ các bộ sinh yếu kém (*impotent generators*), chứ không phải để chấp nhận các bộ sinh có độ mạnh cao. Các dãy đồng dư tuyến tính cần phải vượt qua "phép kiểm định phổ" (*spectral test*) được thảo luận trong Mục 3.3.4 trước khi chúng được xem là ngẫu nhiên ở mức chấp nhận được.

### BÀI TẬP (EXERCISES)

**1.** $[M10]$ Chứng minh rằng, bất kể kích thước byte $B$ của máy `MIX` bằng bao nhiêu, đoạn mã (3) luôn cho một bộ sinh số ngẫu nhiên có chu kỳ cực đại.

**2.** $[10]$ Độ mạnh của bộ sinh được biểu diễn bởi đoạn mã `MIX` (3) là bao nhiêu?

**3.** $[11]$ Khi $m = 2^{35}$, độ mạnh của dãy đồng dư tuyến tính với $a = 3141592621$ là bao nhiêu? Độ mạnh là bao nhiêu nếu hệ số nhân là $a = 2^{23} + 2^{13} + 2^2 + 1$?

**4.** $[15]$ Chứng minh rằng nếu $m = 2^e \ge 8$, độ mạnh cực đại đạt được khi $a \bmod 8 = 5$.

**5.** $[M20]$ Cho biết $m = p_1^{e_1} \dots p_t^{e_t}$ và $a = 1 + kp_1^{f_1} \dots p_t^{f_t}$, trong đó $a$ thỏa mãn các điều kiện của Định lý 3.2.1.2A và $k$ nguyên tố cùng nhau với $m$, hãy chứng minh rằng độ mạnh bằng $\max\bigl(\lceil e_1/f_1 \rceil, \dots, \lceil e_t/f_t \rceil\bigr)$.

**► 6.** $[20]$ Những giá trị nào của $m = w \pm 1$ trong Bảng 3.2.1.1–1 có thể được sử dụng trong một dãy đồng dư tuyến tính có chu kỳ cực đại mà độ mạnh của nó từ $4$ trở lên? (Sử dụng kết quả của bài tập 5.)

<!-- [Vol. 2 | Book Page 26 | PDF Page 38] -->

**7.** $[M20]$ Khi $a$ thỏa mãn các điều kiện của Định lý 3.2.1.2A, nó nguyên tố cùng nhau với $m$; do đó tồn tại một số $a'$ sao cho $aa' \equiv 1 \pmod m$. Hãy chỉ ra rằng $a'$ có thể được biểu diễn đơn giản theo $b$.

**► 8.** $[M26]$ Một bộ sinh số ngẫu nhiên được định nghĩa bởi $X_{n+1} = (2^{17} + 3)X_n \bmod 2^{35}$ và $X_0 = 1$ đã được đưa vào phép thử sau đây: Đặt $Y_n = \lfloor 10X_n/2^{35} \rfloor$; khi đó $Y_n$ lẽ ra phải là một chữ số ngẫu nhiên giữa $0$ và $9$, và các bộ ba $(Y_{3n}, Y_{3n+1}, Y_{3n+2})$ lẽ ra phải nhận mỗi giá trị trong số $1000$ giá trị khả dĩ từ $(0, 0, 0)$ đến $(9, 9, 9)$ với tần suất gần như bằng nhau. Nhưng với $30000$ giá trị của $n$ được thử nghiệm, một số bộ ba hầu như không bao giờ xuất hiện, còn những bộ ba khác lại xuất hiện thường xuyên hơn rất nhiều so với mức đáng lẽ phải có. Bạn có thể lý giải nguyên nhân của sự thất bại này không?
