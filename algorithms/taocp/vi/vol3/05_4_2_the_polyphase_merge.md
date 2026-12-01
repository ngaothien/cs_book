<!-- [Vol. 3 | Book Page 267 | PDF Page 278] -->

## \*5.4.2. Phép trộn đa pha (The Polyphase Merge)

Bây giờ, sau khi đã thấy cách thức tạo dựng các mạch ban đầu, chúng ta sẽ xem xét các mẫu khác nhau có thể được sử dụng để phân phối chúng lên các băng từ và trộn chúng lại với nhau cho đến khi chỉ còn lại một mạch duy nhất.

Hãy bắt đầu bằng cách giả sử rằng có ba ổ băng từ, T1, T2, và T3, sẵn dùng; kỹ thuật "trộn cân bằng", được mô tả ở gần đầu Mục 5.4, có thể được sử dụng với $P = 2$ và $T = 3$, khi đó nó có dạng như sau:

- **B1.** Phân phối các mạch ban đầu luân phiên lên hai băng T1 và T2.
- **B2.** Trộn các mạch từ T1 và T2 sang T3; sau đó dừng lại nếu T3 chỉ chứa một mạch duy nhất.
- **B3.** Sao chép các mạch của T3 luân phiên sang T1 và T2, rồi quay lại B2. $\blacksquare$

Nếu lượt phân phối ban đầu tạo ra $S$ mạch, thì lượt trộn thứ nhất sẽ tạo ra $\lceil S/2 \rceil$ mạch trên T3, lượt thứ hai sẽ tạo ra $\lceil S/4 \rceil$, v.v. Như vậy nếu, chẳng hạn, $17 \le S \le 32$, ta sẽ có $1$ lượt phân phối, $5$ lượt trộn, và $4$ lượt sao chép; tổng quát hơn, nếu $S > 1$, số lượt đi qua toàn bộ dữ liệu là $2\lceil \lg S \rceil$.

Các lượt sao chép trong thủ tục này là điều không mong muốn, bởi vì chúng không làm giảm số lượng các mạch. Một nửa khối lượng sao chép có thể được tránh khỏi nếu chúng ta sử dụng một thủ tục *hai pha* (two-phase procedure):

- **A1.** Phân phối các mạch ban đầu luân phiên lên hai băng T1 và T2.
- **A2.** Trộn các mạch từ T1 và T2 sang T3; sau đó dừng lại nếu T3 chỉ chứa một mạch duy nhất.
- **A3.** Sao chép *một nửa* số mạch từ T3 sang T1.
- **A4.** Trộn các mạch từ T1 và T3 sang T2; sau đó dừng lại nếu T2 chỉ chứa một mạch duy nhất.
- **A5.** Sao chép *một nửa* số mạch từ T2 sang T1. Quay lại A2. $\blacksquare$

<!-- [Vol. 3 | Book Page 268 | PDF Page 279] -->
Số lượt đi qua dữ liệu đã được giảm xuống còn $\frac{3}{2}\lceil \lg S \rceil + \frac{1}{2}$, bởi vì các bước A3 và A5 chỉ thực hiện "nửa lượt"; do đó khoảng $25$ phần trăm thời gian đã được tiết kiệm.

Việc sao chép thực ra có thể được loại bỏ *hoàn toàn*, nếu ta bắt đầu với $F_n$ mạch trên T1 và $F_{n-1}$ mạch trên T2, trong đó $F_n$ và $F_{n-1}$ là hai số Fibonacci liên tiếp. Chẳng hạn, hãy xét trường hợp $n = 7$, $S = F_n + F_{n-1} = 13 + 8 = 21$:

| Pha | Nội dung của T1 | Nội dung của T2 | Nội dung của T3 | Ghi chú |
|:---:|---:|---:|---:|:---|
| 1 | `1,1,1,1,1,1,1,1,1,1,1,1,1` | `1,1,1,1,1,1,1,1` | — | Phân phối ban đầu |
| 2 | `1,1,1,1,1` | — | `2,2,2,2,2,2,2,2` | Trộn $8$ mạch sang T3 |
| 3 | — | `3,3,3,3,3` | `2,2,2` | Trộn $5$ mạch sang T2 |
| 4 | `5,5,5` | `3,3` | — | Trộn $3$ mạch sang T1 |
| 5 | `5` | — | `8,8` | Trộn $2$ mạch sang T3 |
| 6 | — | `13` | `8` | Trộn $1$ mạch sang T2 |
| 7 | `21` | — | — | Trộn $1$ mạch sang T1 |

Ở đây, chẳng hạn, "`2,2,2,2,2,2,2,2`" ký hiệu tám mạch có độ dài tương đối bằng $2$, nếu coi mỗi mạch ban đầu có độ dài tương đối bằng $1$. Các số Fibonacci hiện diện ở khắp mọi nơi trong bảng này!

Chỉ có pha 1 và pha 7 là các lượt hoàn chỉnh đi qua toàn bộ dữ liệu; pha 2 chỉ xử lý $16/21$ số mạch ban đầu, pha 3 chỉ xử lý $15/21$, v.v., và vì thế tổng số "lượt" tính ra chỉ là $(21 + 16 + 15 + 15 + 16 + 13 + 21)/21 = 5\frac{4}{7}$ nếu ta giả sử rằng các mạch ban đầu có độ dài xấp xỉ bằng nhau. Để so sánh, thủ tục hai pha ở trên sẽ đòi hỏi tới $8$ lượt để sắp xếp $21$ mạch ban đầu này. Chúng ta sẽ thấy rằng trong trường hợp tổng quát, mẫu "Fibonacci" này đòi hỏi xấp xỉ $1.04\lg S + 0.99$ lượt, giúp nó cạnh tranh sòng phẳng với phép trộn cân bằng *bốn* băng mặc dù nó chỉ cần ba băng.

Cùng ý tưởng này có thể được tổng quát hóa cho $T$ băng, với $T \ge 3$ bất kỳ, sử dụng phép trộn $(T - 1)$ đường. Chẳng hạn, chúng ta sẽ thấy rằng trường hợp bốn băng chỉ đòi hỏi khoảng $.703\lg S + 0.96$ lượt đi qua dữ liệu. Mẫu tổng quát hóa có liên quan đến các số Fibonacci suy rộng. Hãy xét ví dụ sáu băng sau đây:

| Pha | T1 | T2 | T3 | T4 | T5 | T6 | Số mạch ban đầu được xử lý |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|---:|
| 1 | $1^{31}$ | $1^{30}$ | $1^{28}$ | $1^{24}$ | $1^{16}$ | — | $31 + 30 + 28 + 24 + 16 = 129$ |
| 2 | $1^{15}$ | $1^{14}$ | $1^{12}$ | $1^8$ | — | $5^{16}$ | $16 \times 5 = \phantom{1}80$ |
| 3 | $1^7$ | $1^6$ | $1^4$ | — | $9^8$ | $5^8$ | $8 \times 9 = \phantom{1}72$ |
| 4 | $1^3$ | $1^2$ | — | $17^4$ | $9^4$ | $5^4$ | $4 \times 17 = \phantom{1}68$ |
| 5 | $1^1$ | — | $33^2$ | $17^2$ | $9^2$ | $5^2$ | $2 \times 33 = \phantom{1}66$ |
| 6 | — | $65^1$ | $33^1$ | $17^1$ | $9^1$ | $5^1$ | $1 \times 65 = \phantom{1}65$ |
| 7 | $129^1$ | — | — | — | — | — | $1 \times 129 = 129$ |

Ở đây $1^{31}$ biểu thị $31$ mạch có độ dài tương đối bằng $1$, v.v.; các phép trộn năm đường đã được sử dụng xuyên suốt. Mẫu tổng quát này được phát triển bởi R. L. Gilstad [*Proc. Eastern Joint Computer Conf.* **18** (1960), 143–148], người đã gọi nó là *phép trộn đa pha* (polyphase merge). Trường hợp ba băng đã được khám phá sớm hơn bởi B. K. Betz [bản ghi nhớ chưa công bố, Minneapolis–Honeywell Regulator Co. (1956)].

Để làm cho phép trộn đa pha hoạt động như trong các ví dụ ở trên, ta cần phải có một "phân phối Fibonacci hoàn hảo" của các mạch trên các băng sau mỗi

<!-- [Vol. 3 | Book Page 269 | PDF Page 280] -->
pha. Bằng cách đọc bảng ở trên từ dưới lên trên, ta có thể thấy rằng bảy phân phối Fibonacci hoàn hảo đầu tiên khi $T = 6$ là $\{1, 0, 0, 0, 0\}$, $\{1, 1, 1, 1, 1\}$, $\{2, 2, 2, 2, 1\}$, $\{4, 4, 4, 3, 2\}$, $\{8, 8, 7, 6, 4\}$, $\{16, 15, 14, 12, 8\}$, và $\{31, 30, 28, 24, 16\}$. Những câu hỏi lớn đang đặt ra trước mắt chúng ta lúc này là:
1. Quy luật ẩn đằng sau các phân phối Fibonacci hoàn hảo này là gì?
2. Chúng ta phải làm gì nếu $S$ không tương ứng với một phân phối Fibonacci hoàn hảo?
3. Chúng ta nên thiết kế lượt phân phối ban đầu như thế nào để nó tạo ra cấu hình mong muốn trên các băng?
4. Một phép trộn đa pha $T$ băng sẽ đòi hỏi bao nhiêu "lượt" đi qua dữ liệu, như một hàm của $S$ (số lượng mạch ban đầu)?

Chúng ta sẽ lần lượt thảo luận bốn câu hỏi này, trước tiên đưa ra "những câu trả lời dễ" và sau đó thực hiện một phân tích chuyên sâu hơn.

Các phân phối Fibonacci hoàn hảo có thể thu được bằng cách cho mẫu chạy ngược lại, xoay vòng nội dung của các băng. Ví dụ, khi $T = 6$ ta có phân phối các mạch như sau:

$$\begin{array}{cccccccc}
\text{Mức} & \text{T1} & \text{T2} & \text{T3} & \text{T4} & \text{T5} & \text{Tổng} & \begin{matrix} \text{Đầu ra cuối cùng} \\ \text{sẽ nằm trên} \end{matrix} \\[4pt]
0 & 1 & 0 & 0 & 0 & 0 & 1 & \text{T1} \\
1 & 1 & 1 & 1 & 1 & 1 & 5 & \text{T6} \\
2 & 2 & 2 & 2 & 2 & 1 & 9 & \text{T5} \\
3 & 4 & 4 & 4 & 3 & 2 & 17 & \text{T4} \\
4 & 8 & 8 & 7 & 6 & 4 & 33 & \text{T3} \\
5 & 16 & 15 & 14 & 12 & 8 & 65 & \text{T2} \\
6 & 31 & 30 & 28 & 24 & 16 & 129 & \text{T1} \\
7 & 61 & 59 & 55 & 47 & 31 & 253 & \text{T6} \\
8 & 120 & 116 & 108 & 92 & 61 & 497 & \text{T5} \\
\multicolumn{8}{c}{\dotfill} \\
n & a_n & b_n & c_n & d_n & e_n & t_n & \text{T}(k) \\
n + 1 & a_n + b_n & a_n + c_n & a_n + d_n & a_n + e_n & a_n & t_n + 4a_n & \text{T}(k - 1) \\
\multicolumn{8}{c}{\dotfill}
\end{array} \tag{1}$$

(Băng T6 sẽ luôn luôn trống sau lần phân phối ban đầu.)

Quy tắc để đi từ mức $n$ lên mức $n + 1$ chỉ ra rằng điều kiện
$$a_n \ge b_n \ge c_n \ge d_n \ge e_n \tag{2}$$
sẽ nghiệm đúng ở mọi mức. Thực tế, dễ thấy từ (1) rằng
$$\begin{aligned}
e_n &= a_{n-1}, \\
d_n &= a_{n-1} + e_{n-1} = a_{n-1} + a_{n-2}, \\
c_n &= a_{n-1} + d_{n-1} = a_{n-1} + a_{n-2} + a_{n-3}, \\
b_n &= a_{n-1} + c_{n-1} = a_{n-1} + a_{n-2} + a_{n-3} + a_{n-4}, \\
a_n &= a_{n-1} + b_{n-1} = a_{n-1} + a_{n-2} + a_{n-3} + a_{n-4} + a_{n-5},
\end{aligned} \tag{3}$$
trong đó $a_0 = 1$ và ta đặt $a_n = 0$ với $n = -1$, $-2$, $-3$, $-4$.

<!-- [Vol. 3 | Book Page 270 | PDF Page 281] -->
*Các số Fibonacci bậc $p$* ($p$th-order Fibonacci numbers) $F_n^{(p)}$ được định nghĩa bởi các quy tắc
$$\begin{aligned}
F_n^{(p)} &= F_{n-1}^{(p)} + F_{n-2}^{(p)} + \dots + F_{n-p}^{(p)}, && \text{với } n \ge p; \\
F_n^{(p)} &= 0, \quad \text{với } 0 \le n \le p - 2; & F_{p-1}^{(p)} &= 1.
\end{aligned} \tag{4}$$
Nói cách khác, ta bắt đầu với $p - 1$ số $0$, tiếp đến là $1$, và sau đó mỗi số bằng tổng của $p$ giá trị đứng ngay trước nó. Khi $p = 2$, đây là dãy Fibonacci thông thường; đối với các giá trị lớn hơn của $p$, dãy này dường như đã được nghiên cứu lần đầu tiên bởi V. Schlegel trên tờ *El Progreso Matemático* **4** (1894), 173–174. Schlegel đã suy ra hàm sinh
$$\sum_{n \ge 0} F_n^{(p)} z^n = \frac{z^{p-1}}{1 - z - z^2 - \dots - z^p} = \frac{z^{p-1} - z^p}{1 - 2z + z^{p+1}}. \tag{5}$$
Phương trình cuối cùng của (3) chỉ ra rằng số lượng mạch trên T1 trong một phép trộn đa pha sáu băng là một số Fibonacci bậc năm: $a_n = F_{n+4}^{(5)}$.

Tổng quát hơn, nếu ta đặt $P = T - 1$, các phân phối trộn đa pha cho $T$ băng sẽ tương ứng với các số Fibonacci bậc $P$ theo cùng cách như vậy. Băng thứ $k$ nhận được
$$F_{n+P-2}^{(P)} + F_{n+P-3}^{(P)} + \dots + F_{n+k-2}^{(P)}$$
mạch ban đầu trong phân phối hoàn hảo ở mức thứ $n$, với $1 \le k \le P$, và do đó tổng số mạch ban đầu trên tất cả các băng là
$$t_n = P F_{n+P-2}^{(P)} + (P - 1)F_{n+P-3}^{(P)} + \dots + F_{n-1}^{(P)}. \tag{6}$$

Điều này giải quyết xong vấn đề về "các phân phối Fibonacci hoàn hảo". Nhưng chúng ta nên làm gì nếu $S$ không bằng chính xác $t_n$, với bất kỳ $n$ nào? Và ngay từ đầu làm thế nào để chúng ta đưa được các mạch lên trên các băng?

Khi $S$ không hoàn hảo (và thực tế có rất ít giá trị là hoàn hảo), chúng ta có thể làm giống hệt như những gì đã làm trong phép trộn $P$ đường cân bằng, tức là thêm vào các "mạch giả" (dummy runs) nhân tạo để rốt cuộc ta có thể giả vờ rằng $S$ là hoàn hảo. Có nhiều cách để thêm các mạch giả, và hiện tại chúng ta chưa sẵn sàng để phân tích cách "tốt nhất" để thực hiện việc này. Trước hết chúng ta sẽ thảo luận một phương pháp phân phối và gán mạch giả tuy không hoàn toàn tối ưu một cách chặt chẽ, nhưng lại có ưu điểm là đơn giản và dường như tốt hơn tất cả các phương pháp có cùng độ đơn giản khác.

**Thuật toán D** (*Sắp xếp trộn đa pha với phân phối "ngang"*). Thuật toán này lấy các mạch ban đầu và phân tán chúng lên các băng, mỗi lần một mạch, cho đến khi nguồn cung cấp các mạch ban đầu bị cạn. Sau đó nó chỉ định cách thức trộn các băng, giả sử rằng có $T = P + 1 \ge 3$ ổ băng sẵn dùng, sử dụng phép trộn $P$ đường. Băng $T$ có thể được dùng để chứa dữ liệu đầu vào, bởi vì nó không nhận bất kỳ mạch ban đầu nào. Các bảng sau đây được duy trì:
$$\begin{aligned}
\texttt{A}[j], \; 1 \le j \le T\text{:} \quad &\text{Phân phối Fibonacci hoàn hảo mà ta đang phấn đấu đạt tới.} \\
\texttt{D}[j], \; 1 \le j \le T\text{:} \quad &\text{Số lượng mạch giả được giả sử là đang có mặt ở} \\
&\text{đầu ổ băng logic số $j$.} \\
\texttt{TAPE}[j], \; 1 \le j \le T\text{:} \quad &\text{Số thứ tự của ổ băng vật lý tương ứng với} \\
&\text{ổ băng logic số $j$.}
\end{aligned}$$

<!-- [Vol. 3 | Book Page 271 | PDF Page 282] -->

![Hình 68. Sắp xếp trộn đa pha](../../assets/vol3/fig_5_4_2_fig68.png)

**Hình 68.** Sắp xếp trộn đa pha.

(Sẽ rất thuận tiện nếu làm việc với "các số thứ tự ổ băng logic" mà sự gán ghép của chúng với các ổ băng vật lý thay đổi khi thuật toán tiến triển.)

- **D1.** [Khởi tạo.] Đặt $\texttt{A}[j] \leftarrow \texttt{D}[j] \leftarrow 1$ và $\texttt{TAPE}[k] \leftarrow j$, với $1 \le j < T$. Đặt $\texttt{A}[T] \leftarrow \texttt{D}[T] \leftarrow 0$ và $\texttt{TAPE}[T] \leftarrow T$. Sau đó đặt $l \leftarrow 1$, $j \leftarrow 1$.
- **D2.** [Đưa đầu vào lên băng $j$.] Ghi một mạch lên băng số $j$, và giảm $\texttt{D}[j]$ đi $1$. Sau đó nếu dữ liệu đầu vào đã cạn, tua lại tất cả các băng và chuyển sang bước D5.
- **D3.** [Tăng $j$.] Nếu $\texttt{D}[j] < \texttt{D}[j + 1]$, tăng $j$ thêm $1$ và quay lại D2. Ngược lại nếu $\texttt{D}[j] = 0$, chuyển sang D4. Ngược lại đặt $j \leftarrow 1$ và quay lại D2.
- **D4.** [Tăng lên một mức.] Đặt $l \leftarrow l + 1$, $a \leftarrow \texttt{A}[1]$, và sau đó với $j = 1, 2, \dots, P$ (theo đúng thứ tự này) đặt $\texttt{D}[j] \leftarrow a + \texttt{A}[j + 1] - \texttt{A}[j]$ và $\texttt{A}[j] \leftarrow a + \texttt{A}[j + 1]$. (Xem (1) và lưu ý rằng $\texttt{A}[P + 1]$ luôn bằng không. Tại thời điểm này ta sẽ có $\texttt{D}[1] \ge \texttt{D}[2] \ge \dots \ge \texttt{D}[T]$.) Bây giờ đặt $j \leftarrow 1$ và quay lại D2.
- **D5.** [Trộn.] Nếu $l = 0$, việc sắp xếp đã hoàn tất và đầu ra nằm trên $\texttt{TAPE}[1]$. Ngược lại, trộn các mạch từ $\texttt{TAPE}[1], \dots, \texttt{TAPE}[P]$ sang $\texttt{TAPE}[T]$ cho đến khi $\texttt{TAPE}[P]$ rỗng và $\texttt{D}[P] = 0$. Quá trình trộn cần hoạt động như sau, đối với mỗi mạch được trộn: Nếu $\texttt{D}[j] > 0$ với mọi $j$, $1 \le j \le P$, thì tăng $\texttt{D}[T]$ thêm $1$ và giảm mỗi $\texttt{D}[j]$ đi $1$ với $1 \le j \le P$; ngược lại trộn một mạch từ mỗi $\texttt{TAPE}[j]$ nào có $\texttt{D}[j] = 0$, và giảm $\texttt{D}[j]$ đi $1$ đối với mỗi chỉ số $j$ còn lại. (Như vậy các mạch giả được hình dung là nằm ở *đầu* băng thay vì ở cuối băng.)
- **D6.** [Hạ xuống một mức.] Đặt $l \leftarrow l - 1$. Tua lại $\texttt{TAPE}[P]$ và $\texttt{TAPE}[T]$. (Thực ra việc tua lại $\texttt{TAPE}[P]$ có thể được khởi phát ngay trong bước D5, vừa ngay sau khi khối cuối cùng của nó được đọc vào.) Sau đó đặt $(\texttt{TAPE}[1], \texttt{TAPE}[2], \dots, \texttt{TAPE}[T]) \leftarrow (\texttt{TAPE}[T], \texttt{TAPE}[1], \dots, \texttt{TAPE}[T - 1])$, $(\texttt{D}[1], \texttt{D}[2], \dots, \texttt{D}[T]) \leftarrow (\texttt{D}[T], \texttt{D}[1], \dots, \texttt{D}[T - 1])$, rồi quay lại bước D5. $\blacksquare$

Quy tắc phân phối được phát biểu hết sức ngắn gọn ở bước D3 của thuật toán này nhằm mục đích san bằng số lượng mạch giả trên mỗi băng một cách đồng đều nhất có thể.

<!-- [Vol. 3 | Book Page 272 | PDF Page 283] -->

![Hình 69. Thứ tự mà các mạch từ 34 đến 65 được phân phối lên các băng, khi tiến từ mức 4 lên mức 5](../../assets/vol3/fig_5_4_2_fig69.png)

**Hình 69.** Thứ tự mà các mạch từ $34$ đến $65$ được phân phối lên các băng, khi tiến từ mức $4$ lên mức $5$. (Xem bảng các phân phối hoàn hảo, phương trình (1).) Các vùng tô đậm biểu diễn $33$ mạch đầu tiên đã được phân phối khi đạt tới mức $4$. Hàng dưới cùng tương ứng với phần đầu của mỗi băng.

Hình 69 minh họa thứ tự phân phối khi ta đi từ mức $4$ ($33$ mạch) lên mức $5$ ($65$ mạch) trong một phép sắp xếp sáu băng; nếu chỉ có, chẳng hạn, $53$ mạch ban đầu, thì tất cả các mạch mang số từ $54$ trở lên sẽ được đối xử như các mạch giả. (Trên thực tế các mạch đang được ghi vào phần cuối của băng, nhưng tốt nhất là nên hình dung chúng đang được ghi vào phần đầu, bởi vì các mạch giả được giả định là nằm ở phần đầu.)

Chúng ta vừa thảo luận xong ba câu hỏi đầu tiên được liệt kê ở trên, và bây giờ chỉ còn phải xem xét số "lượt" đi qua dữ liệu. So sánh ví dụ sáu băng của chúng ta với bảng (1), ta thấy rằng tổng số mạch ban đầu được xử lý khi $S = t_6$ là $a_5 t_1 + a_4 t_2 + a_3 t_3 + a_2 t_4 + a_1 t_5 + a_0 t_6$, không kể lượt phân phối ban đầu. Bài tập 4 suy ra các hàm sinh
$$\begin{aligned}
a(z) &= \sum_{n \ge 0} a_n z^n = \frac{1}{1 - z - z^2 - z^3 - z^4 - z^5}, \\
t(z) &= \sum_{n \ge 1} t_n z^n = \frac{5z + 4z^2 + 3z^3 + 2z^4 + z^5}{1 - z - z^2 - z^3 - z^4 - z^5}.
\end{aligned} \tag{7}$$
Từ đó suy ra rằng, trong trường hợp tổng quát, số mạch ban đầu được xử lý khi $S = t_n$ bằng đúng hệ số của $z^n$ trong $a(z)t(z)$, cộng thêm $t_n$ (cho lượt phân phối ban đầu). Điều này cho phép tính toán dáng điệu tiệm cận của phép trộn đa pha, như được chỉ ra trong các bài tập từ 5 đến 7, và ta thu được các kết quả sau:

**Bảng 1**
HÀNH VI XẤP XỈ CỦA SẮP XẾP TRỘN ĐA PHA

| Số băng | Số pha | Số lượt | Lượt/pha | Tỷ số tăng trưởng |
|---:|:---|:---|:---:|:---:|
| 3 | $2.078\ln S + 0.672$ | $1.504\ln S + 0.992$ | 72% | $1.6180340$ |
| 4 | $1.641\ln S + 0.364$ | $1.015\ln S + 0.965$ | 62% | $1.8392868$ |
| 5 | $1.524\ln S + 0.078$ | $0.863\ln S + 0.921$ | 57% | $1.9275620$ |
| 6 | $1.479\ln S - 0.185$ | $0.795\ln S + 0.864$ | 54% | $1.9659482$ |
| 7 | $1.460\ln S - 0.424$ | $0.762\ln S + 0.797$ | 52% | $1.9835828$ |
| 8 | $1.451\ln S - 0.642$ | $0.744\ln S + 0.723$ | 51% | $1.9919642$ |
| 9 | $1.447\ln S - 0.838$ | $0.734\ln S + 0.646$ | 51% | $1.9960312$ |
| 10 | $1.445\ln S - 1.017$ | $0.728\ln S + 0.568$ | 50% | $1.9980295$ |
| 20 | $1.443\ln S - 2.170$ | $0.721\ln S - 0.030$ | 50% | $1.9999981$ |

<!-- [Vol. 3 | Book Page 273 | PDF Page 284] -->
Trong Bảng 1, "tỷ số tăng trưởng" là $\lim_{n\to\infty} t_{n+1}/t_n$, tức hệ số xấp xỉ mà số lượng mạch tăng lên ở mỗi mức. "Số lượt" (Passes) ký hiệu số lần trung bình mà mỗi bản ghi được xử lý, cụ thể là bằng $1/S$ nhân với tổng số mạch ban đầu được xử lý trong suốt pha phân phối và các pha trộn. Số lượt và số pha được nêu ở đây là chính xác trong từng trường hợp đến bậc $O(S^{-\epsilon})$, với một $\epsilon > 0$ nào đó, đối với các phân phối hoàn hảo khi $S \to \infty$.

Hình 70 cho thấy số lần trung bình mà mỗi bản ghi được trộn, như một hàm của $S$, khi Thuật toán D được sử dụng để xử lý trường hợp các số lượng không hoàn hảo. Lưu ý rằng với ba băng có những "đỉnh" kém hiệu quả tương đối xuất hiện ngay sau các phân phối hoàn hảo, nhưng hiện tượng này phần lớn biến mất khi có từ bốn băng trở lên. Việc sử dụng tám băng trở lên mang lại sự cải thiện tương đối ít so với sáu hoặc bảy băng.

![Hình 70. Hiệu suất của phép trộn đa pha sử dụng Thuật toán D](../../assets/vol3/fig_5_4_2_fig70.png)

**Hình 70.** Hiệu suất của phép trộn đa pha sử dụng Thuật toán D.

**Cái nhìn cận cảnh hơn.** Trong một phép trộn cân bằng đòi hỏi $k$ lượt, mọi bản ghi đều được xử lý đúng $k$ lần trong suốt quá trình sắp xếp. Nhưng thủ tục đa pha không có sự không thiên vị này; một số bản ghi có thể bị xử lý nhiều lần hơn hẳn những bản ghi khác, và chúng ta có thể tăng tốc độ nếu thu xếp đặt các mạch giả vào những vị trí bị xử lý thường xuyên đó.

<!-- [Vol. 3 | Book Page 274 | PDF Page 285] -->
Do đó, chúng ta hãy nghiên cứu phân phối đa pha kỹ lưỡng hơn; thay vì chỉ nhìn vào số lượng mạch trên mỗi băng như trong (1), hãy gắn với mỗi mạch *số lần trộn* (merge number) của nó, tức số lần mà nó sẽ được xử lý trong suốt quá trình sắp xếp đa pha hoàn chỉnh. Ta thu được bảng sau đây thay cho (1):

$$\begin{array}{cccccc}
\text{Mức} & \text{T1} & \text{T2} & \text{T3} & \text{T4} & \text{T5} \\[4pt]
0 & \texttt{0} & \text{---} & \text{---} & \text{---} & \text{---} \\
1 & \texttt{1} & \texttt{1} & \texttt{1} & \texttt{1} & \texttt{1} \\
2 & \texttt{21} & \texttt{21} & \texttt{21} & \texttt{21} & \texttt{2} \\
3 & \texttt{3221} & \texttt{3221} & \texttt{3221} & \texttt{322} & \texttt{32} \\
4 & \texttt{43323221} & \texttt{43323221} & \texttt{4332322} & \texttt{433232} & \texttt{4332} \\
5 & \texttt{5443433243323221} & \texttt{544343324332322} & \texttt{54434332433232} & \texttt{544343324332} & \texttt{54434332} \\
\multicolumn{6}{c}{\dotfill} \\
n & A_n & B_n & C_n & D_n & E_n \\
n + 1 & (A_n + 1)B_n & (A_n + 1)C_n & (A_n + 1)D_n & (A_n + 1)E_n & A_n + 1 \\
\multicolumn{6}{c}{\dotfill}
\end{array} \tag{8}$$

Ở đây $A_n$ là một xâu gồm $a_n$ giá trị biểu diễn các số lần trộn cho từng mạch trên T1, nếu ta bắt đầu với phân phối mức $n$; $B_n$ là xâu tương ứng cho T2; v.v. Ký hiệu "$(A_n + 1)B_n$" có nghĩa là "$A_n$ với tất cả các giá trị đều được tăng thêm $1$, nối tiếp theo sau bởi $B_n$."

Hình 71(a) biểu diễn $A_5$, $B_5$, $C_5$, $D_5$, $E_5$ được dựng đứng lên, cho thấy cách các số lần trộn của từng mạch xuất hiện trên băng; chẳng hạn, hãy lưu ý rằng mạch ở đầu mỗi băng sẽ bị xử lý năm lần, trong khi mạch ở cuối T1 sẽ chỉ được xử lý một lần duy nhất. Tính chất phân biệt đối xử này của phép trộn đa pha khiến cho việc đặt một mạch giả ở đầu băng tốt hơn rất nhiều so với đặt ở cuối băng. Hình 71(b) cho thấy một thứ tự tối ưu để phân phối các mạch cho phép trộn đa pha năm mức, bằng cách đặt mỗi mạch mới vào một vị trí có số lần trộn khả dụng nhỏ nhất. Thuật toán D chưa thực sự tốt bằng (xem Hình 69), bởi vì nó lấp đầy một số vị trí "4" trước khi tất cả các vị trí "3" được sử dụng hết.

![Hình 71. Phân tích phân phối đa pha mức năm cho sáu băng: (a) các số lần trộn, (b) thứ tự phân phối tối ưu](../../assets/vol3/fig_5_4_2_fig71.png)

**Hình 71.** Phân tích phân phối đa pha mức năm cho sáu băng: (a) các số lần trộn, (b) thứ tự phân phối tối ưu.

<!-- [Vol. 3 | Book Page 275 | PDF Page 286] -->
Các hệ thức truy hồi (8) chỉ ra rằng mỗi xâu $B_n$, $C_n$, $D_n$, và $E_n$ đều là những xâu con đầu (tiền tố) của $A_n$. Thực tế, ta có thể sử dụng (8) để suy ra các công thức
$$\begin{aligned}
E_n &= (A_{n-1}) + 1, \\
D_n &= (A_{n-1}A_{n-2}) + 1, \\
C_n &= (A_{n-1}A_{n-2}A_{n-3}) + 1, \\
B_n &= (A_{n-1}A_{n-2}A_{n-3}A_{n-4}) + 1, \\
A_n &= (A_{n-1}A_{n-2}A_{n-3}A_{n-4}A_{n-5}) + 1,
\end{aligned} \tag{9}$$
tổng quát hóa các phương trình (3) vốn chỉ xét đến độ dài của những xâu này. Hơn nữa, quy tắc định nghĩa các xâu $A$ kéo theo rằng về bản chất cùng một cấu trúc luôn hiện diện ở phần đầu của mọi mức; ta có
$$A_n = n - Q_n, \tag{10}$$
trong đó $Q_n$ là một xâu gồm $a_n$ giá trị được định nghĩa bởi quy luật
$$\begin{aligned}
Q_n &= Q_{n-1}(Q_{n-2} + 1)(Q_{n-3} + 2)(Q_{n-4} + 3)(Q_{n-5} + 4), \qquad \text{với } n \ge 1; \\
Q_0 &= \texttt{0}; \qquad\qquad Q_n = \epsilon \quad \text{(xâu rỗng)} \quad \text{với } n < 0.
\end{aligned} \tag{11}$$
Vì $Q_n$ bắt đầu bằng $Q_{n-1}$, ta có thể xét xâu *vô hạn* $Q_\infty$, mà $a_n$ phần tử đầu tiên của nó bằng $Q_n$; xâu $Q_\infty$ này về cơ bản đặc trưng hóa tất cả các số lần trộn trong phân phối đa pha. Trong trường hợp sáu băng,
$$Q_\infty = \texttt{011212231223233412232334233434412232334233434452334344534454512232}\dots\,. \tag{12}$$
Bài tập 11 chứa đựng một cách giải thích thú vị về xâu này.

Cho biết $A_n$ là xâu $m_1 m_2 \dots m_{a_n}$, gọi
$$A_n(x) = x^{m_1} + x^{m_2} + \dots + x^{m_{a_n}}$$
là hàm sinh tương ứng đếm số lần xuất hiện của mỗi số lần trộn; và định nghĩa $B_n(x)$, $C_n(x)$, $D_n(x)$, $E_n(x)$ một cách tương tự. Ví dụ, $A_4(x) = x^4 + x^3 + x^3 + x^2 + x^3 + x^2 + x^2 + x = x^4 + 3x^3 + 3x^2 + x$. Các hệ thức (9) cho ta biết rằng
$$\begin{aligned}
E_n(x) &= x\bigl(A_{n-1}(x)\bigr), \\
D_n(x) &= x\bigl(A_{n-1}(x) + A_{n-2}(x)\bigr), \\
C_n(x) &= x\bigl(A_{n-1}(x) + A_{n-2}(x) + A_{n-3}(x)\bigr), \\
B_n(x) &= x\bigl(A_{n-1}(x) + A_{n-2}(x) + A_{n-3}(x) + A_{n-4}(x)\bigr), \\
A_n(x) &= x\bigl(A_{n-1}(x) + A_{n-2}(x) + A_{n-3}(x) + A_{n-4}(x) + A_{n-5}(x)\bigr),
\end{aligned} \tag{13}$$
với $n \ge 1$, trong đó $A_0(x) = 1$ và $A_n(x) = 0$ với $n = -1$, $-2$, $-3$, $-4$. Do đó
$$\sum_{n \ge 0} A_n(x) z^n = \frac{1}{1 - x(z + z^2 + z^3 + z^4 + z^5)} = \sum_{k \ge 0} x^k (z + z^2 + z^3 + z^4 + z^5)^k. \tag{14}$$

<!-- [Vol. 3 | Book Page 276 | PDF Page 287] -->
Xét các mạch trên tất cả các băng, ta đặt
$$T_n(x) = A_n(x) + B_n(x) + C_n(x) + D_n(x) + E_n(x), \qquad n \ge 1; \tag{15}$$
từ (13) ta có ngay lập tức
$$T_n(x) = 5A_{n-1}(x) + 4A_{n-2}(x) + 3A_{n-3}(x) + 2A_{n-4}(x) + A_{n-5}(x),$$
do đó
$$\sum_{n \ge 1} T_n(x) z^n = \frac{x(5z + 4z^2 + 3z^3 + 2z^4 + z^5)}{1 - x(z + z^2 + z^3 + z^4 + z^5)}. \tag{16}$$

Dạng của (16) chỉ ra rằng việc tính các hệ số của $T_n(x)$ là rất dễ dàng:
$$\begin{array}{lrrrrrrrrrrrrrr}
 & z & z^2 & z^3 & z^4 & z^5 & z^6 & z^7 & z^8 & z^9 & z^{10} & z^{11} & z^{12} & z^{13} & z^{14} \\[4pt]
x & 5 & 4 & 3 & 2 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
x^2 & 0 & 5 & 9 & 12 & 14 & 15 & 10 & 6 & 3 & 1 & 0 & 0 & 0 & 0 \\
x^3 & 0 & 0 & 5 & 14 & 26 & 40 & 55 & 60 & 57 & 48 & 35 & 20 & 10 & 4 \\
x^4 & 0 & 0 & 0 & 5 & 19 & 45 & 85 & 140 & 195 & 238 & 260 & 255 & 220 & 170 \\
x^5 & 0 & 0 & 0 & 0 & 5 & 24 & 69 & 154 & 294 & 484 & 703 & 918 & 1088 & 1168
\end{array} \tag{17}$$
Các cột của bảng này cho ta $T_n(x)$; chẳng hạn, $T_4(x) = 2x + 12x^2 + 14x^3 + 5x^4$. Sau hàng đầu tiên, mỗi mục trong bảng bằng tổng của năm mục nằm ngay phía trên và lệch về bên trái ở hàng liền trước.

Số lượng mạch trong một phân phối "hoàn hảo" ở mức thứ $n$ là $T_n(1)$, và tổng khối lượng xử lý khi các mạch này được trộn lại là đạo hàm, $T'_n(1)$. Bây giờ
$$\sum_{n \ge 1} T'_n(x) z^n = \frac{5z + 4z^2 + 3z^3 + 2z^4 + z^5}{\bigl(1 - x(z + z^2 + z^3 + z^4 + z^5)\bigr)^2}; \tag{18}$$
thay $x = 1$ vào (16) và (18) sẽ mang lại kết quả hoàn toàn thống nhất với chứng minh trước đó của chúng ta rằng khối lượng xử lý trộn cho một phân phối hoàn hảo ở mức thứ $n$ bằng hệ số của $z^n$ trong $a(z)t(z)$; xem (7).

Chúng ta có thể sử dụng các hàm $T_n(x)$ để xác định khối lượng công việc liên quan khi các mạch giả được thêm vào theo cách tối ưu. Gọi $\Sigma_n(m)$ là tổng của $m$ số lần trộn nhỏ nhất trong một phân phối ở mức thứ $n$. Các giá trị này dễ dàng được tính toán bằng cách nhìn vào các cột của (17), và ta thấy rằng $\Sigma_n(m)$ được cho bởi
$$\begin{array}{r@{\;=\;}rrrrrrrrrrrrrrrrrrrrr}
m & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 & 18 & 19 & 20 & 21 \\[2pt]
\cline{2-22}
\rule{0pt}{1.1em} n = 1 & 1 & 2 & 3 & 4 & 5 & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty \\
n = 2 & 1 & 2 & 3 & 4 & 6 & 8 & 10 & 12 & 14 & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty & \infty \\
n = 3 & 1 & 2 & 3 & 5 & 7 & 9 & 11 & 13 & 15 & 17 & 19 & 21 & 24 & 27 & 30 & 33 & 36 & \infty & \infty & \infty & \infty \\
n = 4 & 1 & 2 & 4 & 6 & 8 & 10 & 12 & 14 & 16 & 18 & 20 & 22 & 24 & 26 & 29 & 32 & 35 & 38 & 41 & 44 & 47 \\
n = 5 & 1 & 3 & 5 & 7 & 9 & 11 & 13 & 15 & 17 & 19 & 21 & 23 & 25 & 27 & 29 & 32 & 35 & 38 & 41 & 44 & 47 \\
n = 6 & 2 & 4 & 6 & 8 & 10 & 12 & 14 & 16 & 18 & 20 & 22 & 24 & 26 & 28 & 30 & 33 & 36 & 39 & 42 & 45 & 48 \\
n = 7 & 2 & 4 & 6 & 8 & 10 & 12 & 14 & 16 & 18 & 20 & 23 & 26 & 29 & 32 & 35 & 38 & 41 & 44 & 47 & 50 & 53
\end{array} \tag{19}$$
Ví dụ, nếu ta muốn sắp xếp $17$ mạch bằng cách sử dụng phân phối mức $3$, tổng khối lượng xử lý là $\Sigma_3(17) = 36$; nhưng nếu ta sử dụng phân phối mức $4$ hoặc mức $5$

<!-- [Vol. 3 | Book Page 277 | PDF Page 288] -->

**Bảng 2**
SỐ LƯỢNG MẠCH MÀ TẠI ĐÓ MỘT MỨC CHO TRƯỚC LÀ TỐI ƯU

| Mức | $T = 3$ | $T = 4$ | $T = 5$ | $T = 6$ | $T = 7$ | $T = 8$ | $T = 9$ | $T = 10$ | |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | $M_1$ |
| 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | $M_2$ |
| 3 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | $M_3$ |
| 4 | 6 | 10 | 14 | 14 | 17 | 20 | 23 | 26 | $M_4$ |
| 5 | 9 | 18 | 23 | 29 | 20 | 24 | 28 | 32 | $M_5$ |
| 6 | 14 | 32 | 35 | 43 | 53 | 27 | 32 | 37 | $M_6$ |
| 7 | 22 | 55 | 76 | 61 | 73 | 88 | 35 | 41 | $M_7$ |
| 8 | 35 | 96 | 109 | 154 | 98 | 115 | 136 | 44 | $M_8$ |
| 9 | 56 | 173 | 244 | 216 | 283 | 148 | 171 | 199 | $M_9$ |
| 10 | 90 | 280 | 359 | 269 | 386 | 168 | 213 | 243 | $M_{10}$ |
| 11 | 145 | 535 | 456 | 779 | 481 | 640 | 240 | 295 | $M_{11}$ |
| 12 | 234 | 820 | 1197 | 1034 | 555 | 792 | 1002 | 330 | $M_{12}$ |
| 13 | 378 | 1635 | 1563 | 1249 | 1996 | 922 | 1228 | 1499 | $M_{13}$ |
| 14 | 611 | 2401 | 4034 | 3910 | 2486 | 1017 | 1432 | 1818 | $M_{14}$ |
| 15 | 988 | 4959 | 5379 | 4970 | 2901 | 4397 | 1598 | 2116 | $M_{15}$ |
| 16 | 1598 | 7029 | 6456 | 5841 | 10578 | 5251 | 1713 | 2374 | $M_{16}$ |
| 17 | 2574 | 14953 | 18561 | 19409 | 13097 | 5979 | 8683 | 2576 | $M_{17}$ |
| 18 | 3955 | 20583 | 22876 | 23918 | 15336 | 6499 | 10069 | 2709 | $M_{18}$ |
| 19 | 6528 | 44899 | 64189 | 27557 | 17029 | 30164 | 11259 | 15787 | $M_{19}$ |

và đặt các mạch giả vào vị trí tối ưu, thì tổng khối lượng xử lý trong suốt các pha trộn chỉ là $\Sigma_4(17) = \Sigma_5(17) = 35$. Sử dụng mức $4$ tốt hơn, mặc dù $17$ tương ứng với một phân phối mức $3$ "hoàn hảo"! Thật vậy, khi $S$ lớn lên, hóa ra số lượng mức tối ưu lớn hơn rất nhiều so với số mức được sử dụng trong Thuật toán D.

Bài tập 14 chứng minh rằng tồn tại một dãy không giảm các số $M_n$ sao cho mức $n$ là tối ưu đối với $M_n \le S < M_{n+1}$, nhưng không còn tối ưu đối với $S \ge M_{n+1}$. Trong trường hợp sáu băng, bảng $\Sigma_n(m)$ mà chúng ta vừa tính toán cho thấy
$$M_0 = 0, \qquad M_1 = 2, \qquad M_2 = 6, \qquad M_3 = 10, \qquad M_4 = 14.$$

Cuộc thảo luận ở trên chỉ xét trường hợp sáu băng, nhưng rõ ràng là cùng những ý tưởng đó cũng áp dụng được cho phép trộn đa pha với $T$ băng đối với bất kỳ $T \ge 3$ nào; ta chỉ đơn giản thay $5$ bằng $P = T - 1$ ở tất cả những chỗ thích hợp. Bảng 2 cho thấy các dãy $M_n$ thu được ứng với các giá trị khác nhau của $T$. Bảng 3 và Hình 72 chỉ ra tổng số mạch ban đầu được xử lý sau khi thực hiện phân phối tối ưu các mạch giả. (Các công thức xuất hiện ở đáy Bảng 3 nên được đón nhận với một sự dè dặt nhất định, bởi vì chúng là các đường khớp bình phương tối thiểu trên miền $1 \le S \le 5000$, hoặc $1 \le S \le 10000$ đối với $T = 3$; điều này dẫn đến hành vi hơi thất thường một chút vì miền giá trị đã cho của $S$ không thuận lợi ngang nhau đối với mọi $T$. Khi $S \to \infty$, số lượng mạch ban đầu được xử lý sau một phân phối đa pha tối ưu tiệm cận với $S \log_P S$, nhưng tốc độ hội tụ về giới hạn tiệm cận này là cực kỳ chậm.)

<!-- [Vol. 3 | Book Page 278 | PDF Page 289] -->

![Hình 72. Hiệu suất của phép trộn đa pha với phân phối ban đầu tối ưu, sử dụng cùng các giả định như Hình 70](../../assets/vol3/fig_5_4_2_fig72.png)

**Hình 72.** Hiệu suất của phép trộn đa pha với phân phối ban đầu tối ưu, sử dụng cùng các giả định như Hình 70.

**Bảng 3**
SỐ MẠCH BAN ĐẦU ĐƯỢC XỬ LÝ TRONG MỘT PHÉP TRỘN ĐA PHA TỐI ƯU

$$\begin{array}{r@{\quad}rrrrrrrrl}
S & T = 3 & T = 4 & T = 5 & T = 6 & T = 7 & T = 8 & T = 9 & T = 10 & \\[4pt]
10 & 36 & 24 & 19 & 17 & 15 & 14 & 13 & 12 & \\
20 & 90 & 60 & 49 & 44 & 38 & 36 & 34 & 33 & \\
50 & 294 & 194 & 158 & 135 & 128 & 121 & 113 & 104 & \\
100 & 702 & 454 & 362 & 325 & 285 & 271 & 263 & 254 & \\
500 & 4641 & 3041 & 2430 & 2163 & 1904 & 1816 & 1734 & 1632 & \\
1000 & 10371 & 6680 & 5430 & 4672 & 4347 & 3872 & 3739 & 3632 & \\
5000 & 63578 & 41286 & 32905 & 28620 & 26426 & 23880 & 23114 & 22073 & \\[3pt]
S & \!\left\{\begin{array}{r} (1.51 \\ (-.11 \end{array}\right.\! & \begin{array}{r} 0.951 \\ +.14 \end{array} & \begin{array}{r} 0.761 \\ +.16 \end{array} & \begin{array}{r} 0.656 \\ +.19 \end{array} & \begin{array}{r} 0.589 \\ +.21 \end{array} & \begin{array}{r} 0.548 \\ +.20 \end{array} & \begin{array}{r} 0.539 \\ +.02 \end{array} & \begin{array}{r} 0.488) \\ +.18) \end{array} & \!\!\!\begin{array}{l} \times\, S\ln S + {} \\ \times\, S \end{array}
\end{array}$$

Bảng 4 cho thấy phương pháp phân phối của Thuật toán D so sánh như thế nào với các kết quả của phân phối tối ưu trong Bảng 3. Rõ ràng là Thuật toán D không tiến sát lắm với mức tối ưu khi $S$ và $T$ trở nên lớn; nhưng cũng chưa rõ

<!-- [Vol. 3 | Book Page 279 | PDF Page 290] -->

**Bảng 4**
SỐ MẠCH BAN ĐẦU ĐƯỢC XỬ LÝ TRONG PHÉP TRỘN ĐA PHA TIÊU CHUẨN

| $S$ | $T = 3$ | $T = 4$ | $T = 5$ | $T = 6$ | $T = 7$ | $T = 8$ | $T = 9$ | $T = 10$ |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 10 | 36 | 24 | 19 | 17 | 15 | 14 | 13 | 12 |
| 20 | 90 | 62 | 49 | 44 | 41 | 37 | 34 | 33 |
| 50 | 294 | 194 | 167 | 143 | 134 | 131 | 120 | 114 |
| 100 | 714 | 459 | 393 | 339 | 319 | 312 | 292 | 277 |
| 500 | 4708 | 3114 | 2599 | 2416 | 2191 | 2100 | 2047 | 2025 |
| 1000 | 10730 | 6920 | 5774 | 5370 | 4913 | 4716 | 4597 | 4552 |
| 5000 | 64740 | 43210 | 36497 | 32781 | 31442 | 29533 | 28817 | 28080 |

làm thế nào để đạt kết quả tốt hơn đáng kể so với Thuật toán D mà không gây ra sự phức tạp lớn trong những trường hợp như vậy, đặc biệt là nếu ta không biết trước $S$. May mắn thay, chúng ta hiếm khi phải bận tâm đến $S$ lớn (xem Mục 5.4.6), nên Thuật toán D không quá tệ trong thực tế; thực ra, nó khá là tốt.

Sắp xếp đa pha được phân tích toán học lần đầu tiên bởi W. C. Carter [*Proc. IFIP Congress* (1962), 62–66]. Nhiều kết quả được phát biểu ở trên về việc đặt mạch giả tối ưu bắt nguồn từ B. Sackman và T. Singer ["A vector model for merge sort analysis", một bài báo chưa xuất bản được trình bày tại Hội nghị chuyên đề Sắp xếp ACM (tháng 11 năm 1962), 21 trang]. Sau đó Sackman đã gợi ý phương pháp phân phối ngang được sử dụng trong Thuật toán D. Donald Shell [*CACM* **14** (1971), 713–719; **15** (1972), 28] đã phát triển lý thuyết này một cách độc lập, lưu ý đến hệ thức (10), và thực hiện một nghiên cứu chi tiết về một số thuật toán phân phối khác nhau. Những phát triển và tinh chỉnh mang tính giáo dục sâu sắc hơn nữa đã được thực hiện bởi Derek A. Zave [*SICOMP* **6** (1977), 1–39]; một số kết quả của Zave được thảo luận trong các bài tập từ 15 đến 17. Hàm sinh (16) được khảo sát lần đầu tiên bởi W. Burge [*Proc. IFIP Congress* (1971), **1**, 454–459].

**Thế còn thời gian tua lại thì sao?** Cho đến nay chúng ta mới chỉ lấy "số mạch ban đầu được xử lý" làm thước đo hiệu suất duy nhất để so sánh các chiến lược trộn băng từ. Nhưng sau mỗi pha từ pha 2 đến pha 6, trong các ví dụ ở đầu mục này, máy tính buộc phải chờ hai băng tua lại; cả băng đầu ra của pha trước lẫn băng đầu ra hiện tại mới đều phải được định vị lại về đầu băng, trước khi pha tiếp theo có thể tiến hành. Điều này có thể gây ra một sự chậm trễ đáng kể, bởi vì băng đầu ra trước đó nhìn chung chứa một tỷ lệ phần trăm lớn các bản ghi đang được sắp xếp (xem cột "Lượt/pha" trong Bảng 1). Thật đáng tiếc nếu để máy tính ngồi quay ngón tay chờ đợi trong suốt các thao tác tua lại này, bởi vì những công việc hữu ích hoàn toàn có thể được thực hiện với các băng còn lại nếu ta sử dụng một mẫu trộn khác.

Một sửa đổi đơn giản đối với thủ tục đa pha sẽ khắc phục được vấn đề này, mặc dù nó đòi hỏi ít nhất năm băng [xem Y. Césari, Luận án, U. of Paris (1968), 25–27, nơi ý tưởng này được ghi công cho J. Caron]. Mỗi pha trong sơ đồ của Caron trộn các mạch từ $T - 3$ băng sang một băng khác, trong khi hai băng còn lại đang tua về đầu.

<!-- [Vol. 3 | Book Page 280 | PDF Page 291] -->
Ví dụ, hãy xét trường hợp có sáu băng và $49$ mạch ban đầu. Trong bảng dưới đây, $\text{R}$ ký hiệu việc tua lại trong suốt pha đó, và T5 được giả sử là chứa dữ liệu đầu vào gốc:

| Pha | T1 | T2 | T3 | T4 | T5 | T6 | Thời gian ghi | Thời gian tua lại |
|---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | $1^{11}$ | $1^{17}$ | $1^{13}$ | $1^8$ | — | (R) | $49$ | $17$ |
| 2 | (R) | $1^9$ | $1^5$ | — | R | $3^8$ | $8 \times 3 = 24$ | $49 - 17 = 32$ |
| 3 | $1^6$ | $1^4$ | — | R | $3^5$ | R | $5 \times 3 = 15$ | $\max(8, 24)$ |
| 4 | $1^2$ | — | R | $5^4$ | R | $3^4$ | $4 \times 5 = 20$ | $\max(13, 15)$ |
| 5 | — | R | $7^2$ | R | $3^3$ | $3^2$ | $2 \times 7 = 14$ | $\max(17, 20)$ |
| 6 | R | $11^2$ | R | $5^2$ | $3^1$ | — | $2 \times 11 = 22$ | $\max(11, 14)$ |
| 7 | $15^1$ | R | $7^1$ | $5^1$ | — | R | $1 \times 15 = 15$ | $\max(22, 24)$ |
| 8 | R | $11^1$ | $7^0$ | — | R | $23^1$ | $1 \times 23 = 23$ | $\max(15, 15)$ |
| 9 | $15^1$ | $11^1$ | — | R | $33^0$ | R | $0 \times 33 = \phantom{0}0$ | $\max(20, 23)$ |
| 10 | ($15^0$) | — | R | $49^1$ | (R) | ($23^0$) | $1 \times 49 = 49$ | $14$ |

Ở đây toàn bộ thời gian tua lại về cơ bản đều được gối đầu, ngoại trừ ở pha 9 (một "pha giả" chuẩn bị cho lần trộn cuối cùng), và sau pha phân phối ban đầu (khi tất cả các băng đều được tua lại). Nếu $t$ là thời gian để trộn số lượng bản ghi trong một mạch ban đầu, và nếu $r$ là thời gian để tua qua một mạch ban đầu, thì quá trình này mất khoảng $182t + 40r$ cộng với thời gian cho việc phân phối ban đầu và tua lại lần cuối. Các con số tương ứng đối với trộn đa pha tiêu chuẩn sử dụng Thuật toán D là $140t + 104r$, hơi tệ hơn một chút khi $r = \frac{3}{4}t$, và hơi tốt hơn một chút khi $r = \frac{1}{2}t$.

Mọi điều chúng ta đã nói về trộn đa pha tiêu chuẩn đều có thể được điều chỉnh cho phù hợp với trộn đa pha của Caron; chẳng hạn, dãy $a_n$ bây giờ thỏa mãn hệ thức truy hồi
$$a_n = a_{n-2} + a_{n-3} + a_{n-4} \tag{20}$$
thay vì (3). Độc giả sẽ thấy rất bổ ích nếu phân tích phương pháp này theo cùng cách mà chúng ta đã phân tích trộn đa pha tiêu chuẩn, bởi vì việc đó sẽ làm sâu sắc thêm sự hiểu biết về cả hai phương pháp. (Xem, chẳng hạn, các bài tập 19 và 20.)

Bảng 5 đưa ra các số liệu thống kê về Đa pha Caron (Polyphase Caron) tương tự như các dữ kiện về Đa pha Thông thường (Polyphase Ordinaire) trong Bảng 1. Hãy lưu ý rằng phương pháp của Caron thực sự trở nên *ưu việt hơn* so với đa pha tiêu chuẩn khi có từ tám băng trở lên, xét về số lượng mạch được xử lý cũng như thời gian tua lại, mặc dù nó chỉ thực hiện trộn $(T - 3)$ đường thay vì trộn $(T - 1)$ đường!

**Bảng 5**
HÀNH VI XẤP XỈ CỦA SẮP XẾP TRỘN ĐA PHA CARON

| Số băng | Số pha | Số lượt | Lượt/pha | Tỷ số tăng trưởng |
|---:|:---|:---|:---:|:---:|
| 5 | $3.556\ln S + 0.158$ | $1.463\ln S + 1.016$ | 41% | $1.3247180$ |
| 6 | $2.616\ln S - 0.166$ | $0.951\ln S + 1.014$ | 36% | $1.4655712$ |
| 7 | $2.337\ln S - 0.472$ | $0.781\ln S + 1.001$ | 33% | $1.5341577$ |
| 8 | $2.216\ln S - 0.762$ | $0.699\ln S + 0.980$ | 32% | $1.5701473$ |
| 9 | $2.156\ln S - 1.034$ | $0.654\ln S + 0.954$ | 30% | $1.5900054$ |
| 10 | $2.124\ln S - 1.290$ | $0.626\ln S + 0.922$ | 29% | $1.6013473$ |
| 20 | $2.078\ln S - 3.093$ | $0.575\ln S + 0.524$ | 28% | $1.6179086$ |

<!-- [Vol. 3 | Book Page 281 | PDF Page 292] -->
Điều này có vẻ nghịch lý cho đến khi chúng ta nhận ra rằng *bậc trộn cao không nhất thiết đồng nghĩa với một phép sắp xếp hiệu quả.* Như một ví dụ cực đoan, hãy xét việc đặt một mạch lên T1 và $n$ mạch lên mỗi băng T2, T3, T4, T5; nếu ta luân phiên thực hiện trộn năm đường sang T6 và T1 cho đến khi T2, T3, T4, T5 đều rỗng, thì thời gian xử lý là $(2n^2 + 3n)$ lần độ dài mạch ban đầu, về bản chất tỷ lệ với $S^2$ thay vì $S\log S$, mặc dù phép trộn năm đường đã được thực hiện xuyên suốt từ đầu đến cuối.

**Tách băng (Tape splitting).** Việc gối đầu hiệu quả thời gian tua lại là một bài toán phát sinh trong nhiều ứng dụng chứ không riêng gì sắp xếp, và có một cách tiếp cận tổng quát thường có thể được sử dụng. Hãy xét một quá trình lặp sử dụng hai băng theo cách sau đây:

| | T1 | T2 |
|:---|:---|:---|
| Pha 1 | Xuất 1<br>Tua lại | —<br>— |
| Pha 2 | Nhập 1<br>Tua lại | Xuất 2<br>Tua lại |
| Pha 3 | Xuất 3<br>Tua lại | Nhập 2<br>Tua lại |
| Pha 4 | Nhập 3<br>Tua lại | Xuất 4<br>Tua lại |

và cứ thế tiếp tục, trong đó "Xuất $k$" có nghĩa là ghi tệp đầu ra thứ $k$ và "Nhập $k$" có nghĩa là đọc nó. Thời gian tua lại có thể tránh được khi sử dụng ba băng, như đã được gợi ý bởi C. Weisert [*CACM* **5** (1962), 102]:

| | T1 | T2 | T3 |
|:---|:---|:---|:---|
| Pha 1 | Xuất 1.1<br>Xuất 1.2<br>Tua lại | —<br>—<br>Xuất 1.3 | —<br>—<br>— |
| Pha 2 | Nhập 1.1<br>Nhập 1.2<br>Tua lại | Xuất 2.1<br>Tua lại<br>Nhập 1.3 | —<br>Xuất 2.2<br>Xuất 2.3 |
| Pha 3 | Xuất 3.1<br>Xuất 3.2<br>Tua lại | Nhập 2.1<br>Tua lại<br>Xuất 3.3 | Tua lại<br>Nhập 2.2<br>Nhập 2.3 |
| Pha 4 | Nhập 3.1<br>Nhập 3.2<br>Tua lại | Xuất 4.1<br>Tua lại<br>Nhập 3.3 | Tua lại<br>Xuất 4.2<br>Xuất 4.3 |

và cứ thế tiếp tục. Ở đây "Xuất $k.j$" có nghĩa là ghi một phần ba thứ $j$ của tệp đầu ra thứ $k$, và "Nhập $k.j$" có nghĩa là đọc nó. Hầu như toàn bộ thời gian tua lại sẽ được triệt tiêu nếu việc tua lại nhanh gấp ít nhất hai lần tốc độ đọc/ghi. Một thủ tục như vậy, trong đó đầu ra của mỗi pha được chia nhỏ ra giữa các băng, được gọi là "tách băng" (tape splitting).

<!-- [Vol. 3 | Book Page 282 | PDF Page 293] -->
R. L. McAllester [*CACM* **7** (1964), 158–159] đã chỉ ra rằng việc tách băng dẫn đến một cách thức hiệu quả để gối đầu thời gian tua lại trong một phép trộn đa pha. Phương pháp của ông có thể được sử dụng với từ bốn băng trở lên, và nó thực hiện phép trộn $(T - 2)$ đường.

Giả sử một lần nữa rằng chúng ta có sáu băng, hãy thử thiết kế một mẫu trộn hoạt động như sau, tách đầu ra ở mỗi mức, trong đó "I", "O", và "R" lần lượt ký hiệu việc nhập (input), xuất (output), và tua lại (rewinding):

$$\begin{array}{cccccccc}
\text{Mức} & \text{T1} & \text{T2} & \text{T3} & \text{T4} & \text{T5} & \text{T6} & \text{Số lượng mạch xuất ra} \\[4pt]
7 & \text{I} & \text{I} & \text{I} & \text{I} & \text{R} & \text{O} & u_7 \\
  & \text{I} & \text{I} & \text{I} & \text{I} & \text{O} & \text{R} & v_7 \\
6 & \text{I} & \text{I} & \text{I} & \text{R} & \text{O} & \text{I} & u_6 \\
  & \text{I} & \text{I} & \text{I} & \text{O} & \text{R} & \text{I} & v_6 \\
5 & \text{I} & \text{I} & \text{R} & \text{O} & \text{I} & \text{I} & u_5 \\
  & \text{I} & \text{I} & \text{O} & \text{R} & \text{I} & \text{I} & v_5 \\
4 & \text{I} & \text{R} & \text{O} & \text{I} & \text{I} & \text{I} & u_4 \\
  & \text{I} & \text{O} & \text{R} & \text{I} & \text{I} & \text{I} & v_4 \\
3 & \text{R} & \text{O} & \text{I} & \text{I} & \text{I} & \text{I} & u_3 \\
  & \text{O} & \text{R} & \text{I} & \text{I} & \text{I} & \text{I} & v_3 \\
2 & \text{O} & \text{I} & \text{I} & \text{I} & \text{I} & \text{R} & u_2 \\
  & \text{R} & \text{I} & \text{I} & \text{I} & \text{I} & \text{O} & v_2 \\
1 & \text{I} & \text{I} & \text{I} & \text{I} & \text{R} & \text{O} & u_1 \\
  & \text{I} & \text{I} & \text{I} & \text{I} & \text{O} & \text{R} & v_1 \\
0 & \text{I} & \text{I} & \text{I} & \text{R} & \text{O} & \text{I} & u_0 \\
  & \text{I} & \text{I} & \text{I} & \text{O} & \text{R} & \text{I} & v_0
\end{array} \tag{21}$$

Để kết thúc với một mạch trên T4 và tất cả các băng khác đều trống, ta cần có
$$\begin{aligned}
v_0 &= 1, \\
u_0 + v_1 &= 0, \\
u_1 + v_2 &= u_0 + v_0, \\
u_2 + v_3 &= u_1 + v_1 + u_0 + v_0, \\
u_3 + v_4 &= u_2 + v_2 + u_1 + v_1 + u_0 + v_0, \\
u_4 + v_5 &= u_3 + v_3 + u_2 + v_2 + u_1 + v_1 + u_0 + v_0, \\
u_5 + v_6 &= u_4 + v_4 + u_3 + v_3 + u_2 + v_2 + u_1 + v_1 + u_0 + v_0,
\end{aligned}$$
v.v.; tổng quát hơn, yêu cầu đặt ra là
$$u_n + v_{n+1} = u_{n-1} + v_{n-1} + u_{n-2} + v_{n-2} + u_{n-3} + v_{n-3} + u_{n-4} + v_{n-4} \tag{22}$$
với mọi $n \ge 0$, nếu ta coi $u_j = v_j = 0$ với mọi $j < 0$.

Không có nghiệm duy nhất cho các phương trình này; thật vậy, nếu ta cho tất cả các $u$ bằng không, ta sẽ thu lại được phép trộn đa pha thông thường với một băng bị lãng phí! Nhưng nếu ta chọn $u_n \approx v_{n+1}$, thời gian tua lại sẽ được gối đầu một cách thỏa đáng.

McAllester đã gợi ý lấy
$$\begin{aligned}
u_n &= v_{n-1} + v_{n-2} + v_{n-3} + v_{n-4}, \\
v_{n+1} &= u_{n-1} + u_{n-2} + u_{n-3} + u_{n-4},
\end{aligned}$$

<!-- [Vol. 3 | Book Page 283 | PDF Page 294] -->
sao cho dãy
$$\langle x_0, x_1, x_2, x_3, x_4, x_5, \dots \rangle = \langle v_0, u_0, v_1, u_1, v_2, u_2, \dots \rangle$$
thỏa mãn hệ thức truy hồi đồng nhất $x_n = x_{n-3} + x_{n-5} + x_{n-7} + x_{n-9}$. Tuy nhiên, hóa ra sẽ tốt hơn nếu đặt
$$\begin{aligned}
v_{n+1} &= u_{n-1} + v_{n-1} + u_{n-2} + v_{n-2}, \\
u_n &= u_{n-3} + v_{n-3} + u_{n-4} + v_{n-4};
\end{aligned} \tag{23}$$
dãy này không những dẫn đến thời gian trộn tốt hơn một chút, mà nó còn có một ưu điểm tuyệt vời là thời gian trộn của nó có thể được phân tích bằng toán học. Lựa chọn của McAllester cực kỳ khó phân tích bởi vì các mạch có độ dài khác nhau có thể xuất hiện trong cùng một pha đơn lẻ; chúng ta sẽ thấy rằng điều này không xảy ra đối với (23).

Ta có thể suy ra số lượng mạch trên mỗi băng ở mỗi mức bằng cách tính ngược lại trong mẫu (21), và ta thu được sơ đồ sắp xếp sau đây:

$$\begin{array}{ccccccccr}
\text{Mức} & \text{T1} & \text{T2} & \text{T3} & \text{T4} & \text{T5} & \text{T6} & \text{Thời gian ghi} & \text{Thời gian tua lại} \\[4pt]
  & 1^{23} & 1^{21} & 1^{17} & 1^{10} & \text{---} & 1^{11} & 82 & \multicolumn{1}{c}{23} \\
7 & 1^{19} & 1^{17} & 1^{13} & 1^6 & \text{R} & 1^{11}4^4 & 4 \times 4 = 16 & \multicolumn{1}{c}{82 - 23} \\
  & 1^{13} & 1^{11} & 1^7 & \text{---} & 4^6 & \text{R} & 6 \times 4 = 24 & \multicolumn{1}{c}{27} \\
6 & 1^{10} & 1^8 & 1^4 & \text{R} & 4^9 & 1^8 4^4 & 3 \times 4 = 12 & \multicolumn{1}{c}{10} \\
  & 1^6 & 1^4 & \text{---} & 4^4 & \text{R} & 1^4 4^4 & 4 \times 4 = 16 & \multicolumn{1}{c}{36} \\
5 & 1^5 & 1^3 & \text{R} & 4^4 7^1 & 4^8 & 1^3 4^4 & 1 \times 7 = 7\phantom{0} & \multicolumn{1}{c}{17} \\
  & 1^2 & \text{---} & 7^3 & \text{R} & 4^5 & 4^4 & 3 \times 7 = 21 & \multicolumn{1}{c}{23} \\
4 & 1^1 & \text{R} & 7^3 13^1 & 4^3 7^1 & 4^4 & 4^3 & 1 \times 13 = 13 & \multicolumn{1}{c}{21} \\
  & \text{---} & 13^1 & \text{R} & 4^2 7^1 & 4^3 & 4^2 & 1 \times 13 = 13 & \multicolumn{1}{c}{34} \\
3 & \text{R} & 13^1 19^1 & 7^2 13^1 & 4^1 7^1 & 4^2 & 4^1 & 1 \times 19 = 19 & \multicolumn{1}{c}{23} \\
  & 19^1 & \text{R} & 7^1 13^1 & 7^1 & 4^1 & \text{---} & 1 \times 19 = 19 & \multicolumn{1}{c}{32} \\
2 & 19^1 31^0 & 13^1 19^1 & 7^1 13^1 & 7^1 & 4^1 & \text{R} & 0 \times 31 = 0\phantom{0} & \multicolumn{1}{c}{27} \\
  & \text{R} & 19^1 & 13^1 & 7^0 & \text{---} & 31^1 & 1 \times 31 = 31 & \multicolumn{1}{c}{19} \\
1 & 19^1 31^0 & 19^1 & 13^1 & 7^0 & \text{R} & 31^1 52^0 & 0 \times 52 = 0\phantom{0} & \smash{\raisebox{-1.1em}{$\left.\rule{0pt}{1.8em}\right\}\max(36, 31, 23)$}} \\
  & 19^1 31^0 & 19^1 & 13^1 & \text{---} & 52^0 & \text{R} & 0 \times 52 = 0\phantom{0} & \\
0 & 19^1 31^0 & 19^1 & 13^1 & \text{R} & 52^0 82^0 & 31^1 52^0 & 0 \times 82 = 0\phantom{0} & \\
  & (31^0) & (19^0) & \text{---} & 82^1 & \text{(R)} & (52^0) & 1 \times 82 = 82 & \multicolumn{1}{c}{0}
\end{array}$$

Việc tua lại không được gối đầu xảy ra ở ba nơi: khi băng đầu vào T5 đang được tua lại ($82$ đơn vị), trong nửa đầu của pha mức $2$ ($27$ đơn vị), và trong các pha "trộn giả" cuối cùng ở các mức $1$ và $0$ ($36$ đơn vị). Do đó ta có thể ước lượng thời gian là $273t + 145r$; con số tương ứng của Thuật toán D, $268t + 208r$, hầu như luôn luôn kém hơn.

Bài tập 23 chứng minh rằng độ dài các mạch được xuất ra trong mỗi pha lần lượt là
$$4, 4, 7, 13, 19, 31, 52, 82, 133, \dots, \tag{24}$$
một dãy $\langle t_1, t_2, t_3, \dots \rangle$ thỏa mãn quy luật
$$t_n = t_{n-2} + 2t_{n-3} + t_{n-4} \tag{25}$$
nếu ta coi $t_n = 1$ với $n \le 0$. Chúng ta cũng có thể phân tích cách đặt tối ưu của các mạch giả, bằng cách nhìn vào các xâu số lần trộn giống như đã làm đối với đa pha tiêu chuẩn

<!-- [Vol. 3 | Book Page 284 | PDF Page 295] -->
trong phương trình (8):
$$\begin{array}{ccccccc}
\text{Mức} & \text{T1} & \text{T2} & \text{T3} & \text{T4} & \text{T6} & \begin{matrix} \text{Đầu ra cuối} \\ \text{nằm trên} \end{matrix} \\[4pt]
1 & \texttt{1} & \texttt{1} & \texttt{1} & \texttt{1} & \text{---} & \text{T5} \\
2 & \texttt{1} & \texttt{1} & \texttt{1} & \text{---} & \texttt{1} & \text{T4} \\
3 & \texttt{21} & \texttt{21} & \texttt{2} & \texttt{2} & \texttt{1} & \text{T3} \\
4 & \texttt{2221} & \texttt{222} & \texttt{222} & \texttt{22} & \texttt{2} & \text{T2} \\
5 & \texttt{23222} & \texttt{23222} & \texttt{2322} & \texttt{23} & \texttt{222} & \text{T1} \\
6 & \texttt{333323222} & \texttt{33332322} & \texttt{333323} & \texttt{3333} & \texttt{2322} & \text{T6} \\
\multicolumn{7}{c}{\dotfill} \\
n & A_n & B_n & C_n & D_n & E_n & \text{T}(k) \\
n + 1 & (A''_n E_n + 1)B_n & (A''_n E_n + 1)C_n & (A''_n E_n + 1)D_n & A''_n E_n + 1 & A'_n & \text{T}(k - 1) \\
\multicolumn{7}{c}{\dotfill}
\end{array} \tag{26}$$
trong đó $A_n = A'_n A''_n$, và $A''_n$ bao gồm $u_n$ số lần trộn cuối cùng của $A_n$. Quy tắc ở trên để đi từ mức $n$ lên mức $n + 1$ hợp lệ đối với *bất kỳ* sơ đồ nào thỏa mãn (22). Khi ta định nghĩa các $u$ và $v$ theo (23), các xâu $A_n, \dots, E_n$ có thể được biểu diễn theo cách khá đơn giản dưới đây, tương tự như (9):
$$\begin{aligned}
A_n &= (W_{n-1}W_{n-2}W_{n-3}W_{n-4}) + 1, \\
B_n &= (W_{n-1}W_{n-2}W_{n-3}) + 1, \\
C_n &= (W_{n-1}W_{n-2}) + 1, \\
D_n &= (W_{n-1}) + 1, \\
E_n &= (W_{n-2}W_{n-3}) + 1,
\end{aligned} \tag{27}$$
trong đó
$$\begin{aligned}
W_n &= (W_{n-3}W_{n-4}W_{n-2}W_{n-3}) + 1 \qquad \text{với } n > 0, \\
W_0 &= \texttt{0}, \qquad \text{và} \qquad W_n = \epsilon \quad \text{với } n < 0.
\end{aligned} \tag{28}$$
Từ các hệ thức này, có thể dễ dàng thực hiện một phân tích chi tiết cho trường hợp sáu băng.

Tổng quát hơn, khi có $T \ge 5$ băng, ta đặt $P = T - 2$, và định nghĩa các dãy $\langle u_n \rangle$, $\langle v_n \rangle$ theo các quy tắc
$$\begin{aligned}
v_{n+1} &= u_{n-1} + v_{n-1} + \dots + u_{n-r} + v_{n-r}, \\
u_n &= u_{n-r-1} + v_{n-r-1} + \dots + u_{n-P} + v_{n-P}, \qquad \text{với } n \ge 0,
\end{aligned} \tag{29}$$
trong đó $r = \lfloor P/2 \rfloor$; $v_0 = 1$, và $u_n = v_n = 0$ với $n < 0$. Do đó nếu đặt $w_n = u_n + v_n$, ta có
$$w_n = w_{n-2} + \dots + w_{n-r} + 2w_{n-r-1} + w_{n-r-2} + \dots + w_{n-P}, \qquad \text{với } n > 0; \tag{30}$$
$w_0 = 1$; và $w_n = 0$ với $n < 0$. Phân phối ban đầu trên các băng cho mức $n + 1$ sẽ đặt $w_n + w_{n-1} + \dots + w_{n-P+k}$ mạch lên băng $k$, với $1 \le k \le P$, và đặt $w_{n-1} + \dots + w_{n-r}$ mạch lên băng $T$; băng $T - 1$ được dùng cho đầu vào. Sau đó $u_n$ mạch được trộn sang băng $T$ trong khi $T - 1$ đang được tua lại; $v_n$ mạch được trộn sang $T - 1$ trong khi $T$ đang tua lại; $u_{n-1}$ mạch được trộn sang $T - 1$ trong khi $T - 2$ đang tua lại; v.v.

Bảng 6 cho thấy hành vi xấp xỉ của thủ tục này khi $S$ không quá nhỏ. Cột "Lượt/pha" chỉ ra xấp xỉ bao nhiêu phần của toàn bộ tệp đang được tua lại trong mỗi nửa pha, và xấp xỉ bao nhiêu phần của tệp đang được ghi trong mỗi pha đầy đủ. *Phương pháp tách băng ưu việt hơn so với đa pha tiêu chuẩn khi có từ sáu băng trở lên,* và có lẽ cả khi có năm băng, ít nhất là đối với $S$ lớn.

<!-- [Vol. 3 | Book Page 285 | PDF Page 296] -->

**Bảng 6**
HÀNH VI XẤP XỈ CỦA PHÉP TRỘN ĐA PHA CÓ TÁCH BĂNG

| Số băng | Số pha | Số lượt | Lượt/pha | Tỷ số tăng trưởng |
|---:|:---|:---|:---:|:---:|
| 4 | $2.885\ln S + 0.000$ | $1.443\ln S + 1.000$ | 50% | $1.4142136$ |
| 5 | $2.078\ln S + 0.232$ | $0.929\ln S + 1.022$ | 45% | $1.6180340$ |
| 6 | $2.078\ln S - 0.170$ | $0.752\ln S + 1.024$ | 36% | $1.6180340$ |
| 7 | $1.958\ln S - 0.408$ | $0.670\ln S + 1.007$ | 34% | $1.6663019$ |
| 8 | $2.008\ln S - 0.762$ | $0.624\ln S + 0.994$ | 31% | $1.6454116$ |
| 9 | $1.972\ln S - 0.987$ | $0.595\ln S + 0.967$ | 30% | $1.6604077$ |
| 10 | $2.013\ln S - 1.300$ | $0.580\ln S + 0.941$ | 29% | $1.6433803$ |
| 20 | $2.069\ln S - 3.164$ | $0.566\ln S + 0.536$ | 27% | $1.6214947$ |

Khi $T = 4$, thủ tục ở trên về bản chất sẽ trở nên tương đương với phép trộn hai đường cân bằng, *không có* sự gối đầu thời gian tua lại, bởi vì $w_{2n+1}$ sẽ bằng $0$ với mọi $n$. Vì vậy, các mục trong Bảng 6 ứng với $T = 4$ đã thu được bằng cách thực hiện một sửa đổi nhỏ, đặt $v_2 = 0$, $u_1 = 1$, $v_1 = 0$, $u_0 = 0$, $v_0 = 1$, và $v_{n+1} = u_{n-1} + v_{n-1}$, $u_n = u_{n-2} + v_{n-2}$ với $n \ge 2$. Điều này dẫn đến một sơ đồ sắp xếp rất thú vị (xem các bài tập 25 và 26).

### BÀI TẬP

**1.** $[16]$ Hình 69 cho thấy thứ tự mà các mạch từ $34$ đến $65$ được phân phối lên năm băng bằng Thuật toán D; hỏi các mạch từ $1$ đến $33$ được phân phối theo thứ tự nào?

▶ **2.** $[21]$ Đúng hay sai: Sau hai pha trộn trong Thuật toán D (tức là ở lần thứ hai ta đi tới bước D6), tất cả các mạch giả đều đã biến mất.

▶ **3.** $[22]$ Chứng minh rằng điều kiện $\texttt{D}[1] \ge \texttt{D}[2] \ge \dots \ge \texttt{D}[T]$ luôn luôn được thỏa mãn khi kết thúc bước D4. Hãy giải thích tại sao điều kiện này lại quan trọng, theo nghĩa là cơ chế của các bước D2 và D3 sẽ không hoạt động đúng đắn nếu không có nó.

**4.** $[M20]$ Thiết lập các hàm sinh (7).

**5.** $[HM26]$ (E. P. Miles, Jr., 1960.) Với mọi $p \ge 2$, hãy chứng minh rằng đa thức $f_p(z) = z^p - z^{p-1} - \dots - z - 1$ có $p$ nghiệm phân biệt, trong đó có đúng một nghiệm có môđun lớn hơn $1$. [*Gợi ý:* Xét đa thức $z^{p+1} - 2z^p + 1$.]

**6.** $[HM24]$ Mục đích của bài tập này là xem xét cách thức mà các Bảng 1, 5, và 6 đã được lập nên. Giả sử rằng ta có một mẫu trộn mà các tính chất của nó được đặc trưng bởi các đa thức $p(z)$ và $q(z)$ theo cách sau đây: (i) Số lượng mạch ban đầu có mặt trong một "phân phối hoàn hảo" đòi hỏi $n$ pha trộn là $[z^n]\,p(z)/q(z)$. (ii) Số lượng mạch ban đầu được xử lý trong suốt $n$ pha trộn này là $[z^n]\,p(z)/q(z)^2$. (iii) Tồn tại một "nghiệm trội" (dominant root) $\alpha$ của $q(z^{-1})$ sao cho $q(\alpha^{-1}) = 0$, $q'(\alpha^{-1}) \ne 0$, $p(\alpha^{-1}) \ne 0$, và $q(\beta^{-1}) = 0$ kéo theo $\beta = \alpha$ hoặc $|\beta| < |\alpha|$.

Chứng minh rằng tồn tại một số $\epsilon > 0$ sao cho, nếu $S$ là số lượng mạch trong một phân phối hoàn hảo đòi hỏi $n$ pha trộn, và nếu có $\rho S$ mạch ban đầu được xử lý trong suốt các pha đó, thì ta có $n = a\ln S + b + O(S^{-\epsilon})$ và $\rho = c\ln S + d + O(S^{-\epsilon})$, trong đó
$$\begin{gathered}
a = (\ln \alpha)^{-1}, \qquad b = -a\ln\left(\frac{p(\alpha^{-1})}{-q'(\alpha^{-1})}\right) - 1, \qquad c = a\,\frac{\alpha}{-q'(\alpha^{-1})}, \\
d = \frac{(b + 1)\alpha - p'(\alpha^{-1})/p(\alpha^{-1}) + q''(\alpha^{-1})/q'(\alpha^{-1})}{-q'(\alpha^{-1})}.
\end{gathered}$$

<!-- [Vol. 3 | Book Page 286 | PDF Page 297] -->
**7.** $[HM22]$ Gọi $\alpha_p$ là nghiệm trội của đa thức $f_p(z)$ trong bài tập 5. Dáng điệu tiệm cận của $\alpha_p$ khi $p \to \infty$ là gì?

**8.** $[M20]$ (E. Netto, 1901.) Gọi $N_m^{(p)}$ là số cách biểu diễn $m$ thành một tổng có thứ tự của các số nguyên thuộc $\{1, 2, \dots, p\}$. Ví dụ, khi $p = 3$ và $m = 5$, có $13$ cách, cụ thể là $1 + 1 + 1 + 1 + 1 = 1 + 1 + 1 + 2 = 1 + 1 + 2 + 1 = 1 + 1 + 3 = 1 + 2 + 1 + 1 = 1 + 2 + 2 = 1 + 3 + 1 = 2 + 1 + 1 + 1 = 2 + 1 + 2 = 2 + 2 + 1 = 2 + 3 = 3 + 1 + 1 = 3 + 2$. Chỉ ra rằng $N_m^{(p)}$ là một số Fibonacci suy rộng.

**9.** $[M20]$ Gọi $K_m^{(p)}$ là số lượng dãy gồm $m$ chữ số $0$ và $1$ sao cho không có $p$ chữ số $1$ liên tiếp nào. Ví dụ, khi $p = 3$ và $m = 5$ có $24$ dãy như vậy: `00000`, `00001`, `00010`, `00011`, `00100`, `00101`, `00110`, `01000`, `01001`, $\dots$, `11011`. Chỉ ra rằng $K_m^{(p)}$ là một số Fibonacci suy rộng.

**10.** $[M27]$ (*Hệ thống số Fibonacci suy rộng.*) Chứng minh rằng mọi số nguyên không âm $n$ đều có một biểu diễn duy nhất dưới dạng tổng của các số Fibonacci bậc $p$ phân biệt $F_j^{(p)}$, với $j \ge p$, thỏa mãn điều kiện là không có $p$ số Fibonacci liên tiếp nào cùng được sử dụng.

**11.** $[M24]$ Chứng minh rằng phần tử thứ $n$ của xâu $Q_\infty$ trong (12) bằng số lượng các số Fibonacci phân biệt trong biểu diễn Fibonacci bậc năm của $n - 1$. [Xem bài tập 10.]

▶ **12.** $[M18]$ Tìm mối liên hệ giữa các lũy thừa của ma trận
$$\begin{pmatrix}
0 & 1 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 0 \\
0 & 0 & 0 & 1 & 0 \\
0 & 0 & 0 & 0 & 1 \\
1 & 1 & 1 & 1 & 1
\end{pmatrix}$$
và các phân phối Fibonacci hoàn hảo trong (1).

▶ **13.** $[22]$ Chứng minh tính chất khá kỳ lạ sau đây của các phân phối Fibonacci hoàn hảo: Khi đầu ra cuối cùng sẽ nằm trên băng số $T$, thì số lượng mạch trên mỗi băng còn lại đều là *số lẻ*; khi đầu ra cuối cùng sẽ nằm trên một băng nào đó khác $T$, thì số lượng mạch sẽ là *số lẻ* trên băng đó, và sẽ là *số chẵn* trên tất cả các băng khác. [Xem (1).]

**14.** $[M35]$ Đặt $T_n(x) = \sum_{k \ge 0} T_{nk} x^k$, trong đó $T_n(x)$ là đa thức được định nghĩa trong (16).
- a) Chỉ ra rằng với mỗi $k$ đều tồn tại một số $n(k)$ sao cho $T_{1k} \le T_{2k} \le \dots \le T_{n(k)k} > T_{(n(k)+1), k} \ge \dots\,$.
- b) Cho biết $T_{n'k'} < T_{nk'}$ và $n' < n$, hãy chứng minh rằng $T_{n'k} \le T_{nk}$ với mọi $k \ge k'$.
- c) Chứng minh rằng tồn tại một dãy không giảm $\langle M_n \rangle$ sao cho $\Sigma_n(S) = \min_{j \ge 1} \Sigma_j(S)$ khi $M_n \le S < M_{n+1}$, nhưng $\Sigma_n(S) > \min_{j \ge 1} \Sigma_j(S)$ khi $S \ge M_{n+1}$. [Xem (19).]

**15.** $[M43]$ Chứng minh hoặc bác bỏ: $\Sigma_{n-1}(m) < \Sigma_n(m)$ kéo theo $\Sigma_n(m) \le \Sigma_{n+1}(m) \le \Sigma_{n+2}(m) \le \dots\,$. [Một kết quả như vậy sẽ làm đơn giản hóa rất nhiều việc tính toán Bảng 2.]

**16.** $[HM43]$ Xác định dáng điệu tiệm cận của phép trộn đa pha với sự phân phối tối ưu của các mạch giả.

**17.** $[32]$ Chứng minh hoặc bác bỏ: Có một cách phân tán các mạch cho một phân phối đa pha tối ưu sao cho phân phối dành cho $S + 1$ mạch ban đầu được hình thành bằng cách thêm một mạch (lên một băng thích hợp) vào phân phối dành cho $S$ mạch ban đầu.

**18.** $[30]$ Liệu phân phối đa pha tối ưu có tạo ra mẫu trộn tốt nhất có thể hay không, theo nghĩa là tổng số mạch ban đầu được xử lý đạt giá trị cực tiểu, nếu ta đòi hỏi rằng các mạch ban đầu chỉ được đặt trên nhiều nhất $T - 1$ băng? (Bỏ qua thời gian tua lại.)

**19.** $[21]$ Hãy lập một bảng tương tự như (1), cho phép sắp xếp đa pha của Caron trên sáu băng.

<!-- [Vol. 3 | Book Page 287 | PDF Page 298] -->
**20.** $[M24]$ Những hàm sinh nào cho phép sắp xếp đa pha của Caron trên sáu băng tương ứng với (7) và (16)? Những hệ thức nào, tương tự như (9) và (27), xác định các xâu số lần trộn?

**21.** $[11]$ Nội dung gì sẽ xuất hiện ở mức $7$ trong (26)?

**22.** $[M21]$ Mỗi số hạng của dãy (24) xấp xỉ bằng tổng của hai số hạng đứng ngay trước nó. Hiện tượng này có còn đúng đối với các số còn lại của dãy hay không? Hãy phát biểu và chứng minh một định lý về $t_n - t_{n-1} - t_{n-2}$.

▶ **23.** $[29]$ Những thay đổi nào sẽ cần thực hiện đối với (25), (27), và (28), nếu (23) được đổi thành $v_{n+1} = u_{n-1} + v_{n-1} + u_{n-2}$, $u_n = v_{n-2} + u_{n-3} + v_{n-3} + u_{n-4} + v_{n-4}$?

**24.** $[HM41]$ Tính dáng điệu tiệm cận của thủ tục đa pha tách băng, khi $v_{n+1}$ được định nghĩa là tổng của $q$ số hạng đầu tiên của $u_{n-1} + v_{n-1} + \dots + u_{n-P} + v_{n-P}$, với các giá trị khác nhau của $P = T - 2$ và với $0 \le q \le 2P$. (Chính văn chỉ xét trường hợp $q = 2\lfloor P/2\rfloor$; xem bài tập 23.)

**25.** $[19]$ Chỉ ra cách mà phép trộn đa pha tách băng trên bốn băng, được đề cập ở cuối mục này, sẽ sắp xếp $32$ mạch ban đầu. (Đưa ra một phân tích theo từng pha giống như ví dụ $82$ mạch trên sáu băng trong chính văn.)

**26.** $[M21]$ Phân tích hành vi của phép trộn đa pha tách băng trên bốn băng, khi $S = 2^n$ và khi $S = 2^n + 2^{n-1}$. (Xem bài tập 25.)

**27.** $[23]$ Một khi các mạch ban đầu đã được phân phối lên các băng theo một phân phối hoàn hảo, chiến lược đa pha đơn giản là "trộn cho đến khi rỗng" (merge until empty): Ta trộn các mạch từ tất cả các băng đầu vào khác rỗng cho đến khi một băng trong số đó được đọc hết hoàn toàn; sau đó ta sử dụng băng đó làm băng đầu ra tiếp theo, và để băng đầu ra trước đó đóng vai trò làm một băng đầu vào.

Liệu chiến lược trộn-cho-đến-khi-rỗng này có luôn luôn sắp xếp xong hay không, bất kể các mạch ban đầu được phân phối như thế nào, miễn là ta phân phối chúng lên ít nhất hai băng? (Tất nhiên, một băng sẽ được để trống nhằm làm băng đầu ra đầu tiên.)

**28.** $[M26]$ Bài tập vừa rồi định nghĩa một họ khá lớn các mẫu trộn. Hãy chỉ ra rằng trộn đa pha là mẫu *tốt nhất* trong số đó, theo nghĩa sau đây: Nếu có sáu băng, và nếu ta xét lớp tất cả các phân phối ban đầu $(a, b, c, d, e)$ sao cho chiến lược trộn-cho-đến-khi-rỗng đòi hỏi nhiều nhất $n$ pha để sắp xếp, thì $a + b + c + d + e \le t_n$, trong đó $t_n$ là giá trị tương ứng của sắp xếp đa pha (1).

**29.** $[M47]$ Bài tập 28 chỉ ra rằng phân phối đa pha là tối ưu trong số tất cả các mẫu trộn-cho-đến-khi-rỗng theo nghĩa tối thiểu hóa số pha. Nhưng liệu nó có tối ưu cả theo nghĩa tối thiểu hóa số lượt hay không?

Giả sử $a$ nguyên tố cùng nhau với $b$, và giả sử rằng $a + b$ là số Fibonacci $F_n$. Hãy chứng minh hoặc bác bỏ phỏng đoán sau đây của R. M. Karp: Số lượng mạch ban đầu được xử lý trong suốt mẫu trộn-cho-đến-khi-rỗng bắt đầu với phân phối $(a, b)$ lớn hơn hoặc bằng $\bigl((n - 5)F_{n+1} + (2n + 2)F_n\bigr)/5$. (Con số sau đạt được khi $a = F_{n-1}$, $b = F_{n-2}$.)

**30.** $[42]$ Hãy lập một bảng tương tự như Bảng 2, cho phép trộn đa pha tách băng.

**31.** $[M22]$ (R. Kemp.) Gọi $K_d(n)$ là số lượng cây có thứ tự $n$ nút mà trong đó mọi nút lá đều nằm cách gốc một khoảng cách bằng $d$. Ví dụ, $K_3(8) = 7$ vì có bảy cây sau:

![Bảy cây có thứ tự 8 nút với mọi nút lá đều cách gốc khoảng cách 3 trong Bài tập 31](../../assets/vol3/fig_5_4_2_ex31.png)

Chỉ ra rằng $K_d(n)$ là một số Fibonacci suy rộng, và tìm một tương ứng một-một giữa các cây như vậy với các phân hoạch có thứ tự được xét trong bài tập 8.
