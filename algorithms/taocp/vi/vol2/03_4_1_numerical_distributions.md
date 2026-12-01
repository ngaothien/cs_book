<!-- [Vol. 2 | Book Page 119 | PDF Page 131] -->

## 3.4. CÁC LOẠI ĐẠI LƯỢNG NGẪU NHIÊN KHÁC

CHÚNG TA ĐÃ THẤY cách làm cho máy tính sinh ra một dãy số $U_0$, $U_1$, $U_2$, $\ldots$ hành xử như thể mỗi số được chọn ngẫu nhiên một cách độc lập giữa không và một theo phân phối đều. Tuy nhiên, các ứng dụng của số ngẫu nhiên thường đòi hỏi những loại phân phối khác; chẳng hạn, nếu muốn thực hiện một lựa chọn ngẫu nhiên từ $k$ phương án, chúng ta cần một *số nguyên* ngẫu nhiên giữa $1$ và $k$. Nếu một quá trình mô phỏng nào đó đòi hỏi một thời gian chờ ngẫu nhiên giữa các lần xuất hiện của các sự kiện độc lập, ta lại mong muốn có một số ngẫu nhiên tuân theo *phân phối mũ* (*exponential distribution*). Đôi khi chúng ta thậm chí còn chẳng cần các *con số* ngẫu nhiên — mà cần một *hoán vị* ngẫu nhiên (một cách sắp xếp ngẫu nhiên $n$ đối tượng) hoặc một *tổ hợp* ngẫu nhiên (một cách chọn ngẫu nhiên $k$ đối tượng từ một tập hợp gồm $n$ đối tượng).

Về nguyên tắc, bất kỳ đại lượng ngẫu nhiên nào trong số này cũng đều có thể thu được từ các biến ngẫu nhiên phân phối đều $U_0$, $U_1$, $U_2$, $\ldots$; người ta đã nghĩ ra nhiều "mẹo ngẫu nhiên" quan trọng để biến đổi hiệu quả các biến ngẫu nhiên phân phối đều. Việc nghiên cứu những kỹ thuật này cũng giúp chúng ta hiểu sâu hơn về cách sử dụng đúng đắn các số ngẫu nhiên trong bất kỳ ứng dụng Monte Carlo nào.

Có thể hình dung rằng một ngày nào đó ai đó sẽ phát minh ra một bộ sinh số ngẫu nhiên tạo ra một trong các đại lượng ngẫu nhiên khác này *một cách trực tiếp*, thay vì thu được nó gián tiếp thông qua phân phối đều. Nhưng cho đến nay vẫn chưa có phương pháp trực tiếp nào chứng tỏ được tính thực용, ngoại trừ bộ sinh "bit ngẫu nhiên" được mô tả trong Mục 3.2.2. (Xem thêm bài tập 3.4.1–31, nơi phân phối đều chủ yếu chỉ được dùng cho việc khởi tạo, sau đó phương pháp hoạt động gần như hoàn toàn trực tiếp.)

Phần thảo luận trong mục tiếp theo giả định sự tồn tại của một dãy ngẫu nhiên gồm các số thực phân phối đều giữa không và một. Một biến ngẫu nhiên phân phối đều (uniform deviate) mới $U$ sẽ được sinh ra bất cứ khi nào chúng ta cần đến nó. Những số này thường được biểu diễn trong một từ máy tính với dấu phẩy cơ số được ngầm hiểu nằm ở bên trái.

### 3.4.1. Các phân phối số

Mục này tóm tắt những kỹ thuật tốt nhất được biết đến để tạo ra các con số tuân theo nhiều phân phối quan trọng khác nhau. Nhiều phương pháp trong số đó ban đầu được John von Neumann gợi ý vào đầu thập niên 1950, và chúng đã dần được cải tiến bởi những người khác, đáng chú ý là George Marsaglia, J. H. Ahrens, và U. Dieter.

**A. Lựa chọn ngẫu nhiên từ một tập hữu hạn.** Loại phân phối đơn giản nhất và phổ biến nhất cần đến trong thực tế là một *số nguyên* ngẫu nhiên. Một số nguyên giữa $0$ và $7$ có thể được trích ra từ ba bit của $U$ trên một máy tính nhị phân; trong trường hợp như vậy, các bit này nên được trích ra từ phần *có trọng số lớn nhất* (bên trái) của từ máy tính, bởi lẽ các bit có trọng số nhỏ nhất được tạo ra bởi nhiều bộ sinh số ngẫu nhiên thường không đủ ngẫu nhiên. (Xem phần thảo luận trong Mục 3.2.1.1.)

Tổng quát hơn, để lấy một số nguyên ngẫu nhiên $X$ giữa $0$ và $k - 1$, chúng ta có thể *nhân* với $k$, và đặt $X = \lfloor kU \rfloor$. Trên máy `MIX`, chúng ta sẽ viết
$$
\begin{aligned}
\texttt{LDA}\quad &\texttt{U} \\
\texttt{MUL}\quad &\texttt{K}
\end{aligned}
\tag{1}
$$

<!-- [Vol. 2 | Book Page 120 | PDF Page 132] -->
và sau khi hai lệnh này được thực thi, số nguyên mong muốn sẽ xuất hiện trong thanh ghi A. Nếu cần một số nguyên ngẫu nhiên giữa $1$ và $k$, chúng ta cộng thêm một vào kết quả này. (Lệnh "`INCA 1`" sẽ nối tiếp sau (1).)

Phương pháp này cho ra mỗi số nguyên với xác suất gần như bằng nhau. Có một sai số nhỏ do kích thước từ máy tính là hữu hạn (xem bài tập 2); nhưng sai số này hoàn toàn không đáng kể nếu $k$ nhỏ, chẳng hạn nếu $k/m < 1/10000$.

Trong một tình huống tổng quát hơn, chúng ta có thể muốn gán các trọng số khác nhau cho các số nguyên khác nhau. Giả sử giá trị $X = x_1$ cần đạt được với xác suất $p_1$, và $X = x_2$ với xác suất $p_2$, $\ldots$, $X = x_k$ với xác suất $p_k$. Chúng ta có thể sinh một số phân phối đều $U$ và đặt
$$
X = \begin{cases}
x_1, & \text{nếu } 0 \le U < p_1; \\
x_2, & \text{nếu } p_1 \le U < p_1 + p_2; \\
\;\vdots \\
x_k, & \text{nếu } p_1 + p_2 + \cdots + p_{k-1} \le U < 1.
\end{cases}
\tag{2}
$$
(Lưu ý rằng $p_1 + p_2 + \cdots + p_k = 1$.)

Có một cách "tốt nhất có thể" để thực hiện các phép so sánh $U$ với các giá trị khác nhau của $p_1 + p_2 + \cdots + p_s$ như hàm ý trong (2); tình huống này được thảo luận trong Mục 2.3.4.5. Các trường hợp đặc biệt có thể được xử lý bằng những phương pháp hiệu quả hơn; chẳng hạn, để thu được một trong mười một giá trị $2, 3, \ldots, 12$ với các xác suất "xúc xắc" tương ứng là $\frac{1}{36}, \frac{2}{36}, \ldots, \frac{6}{36}, \ldots, \frac{2}{36}, \frac{1}{36}$, chúng ta có thể tính hai số nguyên ngẫu nhiên độc lập giữa $1$ và $6$ rồi cộng chúng lại với nhau.

Tuy nhiên, thực tế có một cách nhanh hơn để chọn $x_1, \ldots, x_k$ với các xác suất cho trước tùy ý, dựa trên một cách tiếp cận tài tình do A. J. Walker giới thiệu [*Electronics Letters* **10**, 8 (1974), 127–128; *ACM Trans. Math. Software* **3** (1977), 253–256]. Giả sử chúng ta lập tích $kU$ và xét riêng phần nguyên $K = \lfloor kU \rfloor$ cùng phần lẻ $V = (kU) \bmod 1$; chẳng hạn, sau đoạn mã (1) chúng ta sẽ có $K$ trong thanh ghi A và $V$ trong thanh ghi X. Khi đó chúng ta luôn có thể thu được phân phối mong muốn bằng cách thực hiện thao tác
$$
\text{nếu}\quad V < P_K \quad\text{thì}\quad X \leftarrow x_{K+1} \quad\text{ngược lại}\quad X \leftarrow Y_K, \tag{3}
$$
với các bảng thích hợp $(P_0, \ldots, P_{k-1})$ và $(Y_0, \ldots, Y_{k-1})$ nào đó. Bài tập 7 chỉ ra cách tính toán những bảng như vậy trong trường hợp tổng quát. Phương pháp của Walker đôi khi được gọi là phương pháp "bí danh" ("aliases").

Trên máy tính nhị phân, việc giả sử $k$ là một lũy thừa của $2$ thường rất hữu ích, để phép nhân có thể được thay thế bằng phép dịch bit; điều này có thể thực hiện mà không làm mất tính tổng quát bằng cách đưa thêm các giá trị $x$ phụ xuất hiện với xác suất bằng không. Chẳng hạn, hãy xét lại trò gieo xúc xắc; giả sử chúng ta muốn $X = j$ xuất hiện với $16$ xác suất sau đây:
$$
\begin{array}{r@{\;=\;}cccccccccccccccc}
j & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 \\[4pt]
p_j & 0 & 0 & \frac{1}{36} & \frac{2}{36} & \frac{3}{36} & \frac{4}{36} & \frac{5}{36} & \frac{6}{36} & \frac{5}{36} & \frac{4}{36} & \frac{3}{36} & \frac{2}{36} & \frac{1}{36} & 0 & 0 & 0
\end{array}
$$

<!-- [Vol. 2 | Book Page 121 | PDF Page 133] -->
Chúng ta có thể làm điều này bằng cách dùng (3), nếu $k = 16$ và $x_{j+1} = j$ với $0 \le j < 16$, và nếu hai bảng $P$ và $Y$ được thiết lập như sau:
$$
\begin{array}{r@{\;=\;}cccccccccccccccc}
j & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 \\[4pt]
P_j & 0 & 0 & \frac{4}{9} & \frac{8}{9} & 1 & \frac{7}{9} & 1 & 1 & 1 & \frac{7}{9} & \frac{7}{9} & \frac{8}{9} & \frac{4}{9} & 0 & 0 & 0 \\[4pt]
Y_j & 5 & 9 & 7 & 4 & * & 6 & * & * & * & 8 & 4 & 7 & 10 & 6 & 7 & 8
\end{array}
$$
(Khi $P_j = 1$, $Y_j$ không được dùng đến.) Ví dụ, giá trị $7$ xuất hiện với xác suất $\frac{1}{16} \cdot ((1 - P_2) + P_7 + (1 - P_{11}) + (1 - P_{14})) = \frac{6}{36}$ đúng như yêu cầu. Đó là một cách gieo xúc xắc khá kỳ lạ, nhưng kết quả thu được thì không thể phân biệt được với xúc xắc thật.

Các xác suất $p_j$ có thể được biểu diễn ngầm thông qua các trọng số không âm $w_1$, $w_2$, $\ldots$, $w_k$; nếu ta ký hiệu tổng các trọng số là $W$, thì $p_j = w_j / W$. Trong nhiều ứng dụng, các trọng số riêng lẻ thay đổi động theo thời gian. Matias, Vitter, và Ni [*SODA* **4** (1993), 361–370] đã chỉ ra cách cập nhật một trọng số và sinh $X$ trong thời gian kỳ vọng hằng số.

**B. Các phương pháp tổng quát cho phân phối liên tục.** Phân phối nhận giá trị thực tổng quát nhất có thể được biểu diễn thông qua "hàm phân phối" $F(x)$ của nó, vốn quy định xác suất để một đại lượng ngẫu nhiên $X$ không vượt quá $x$:
$$
F(x) = \Pr(X \le x). \tag{4}
$$
Hàm này luôn tăng đơn điệu từ không đến một; nghĩa là,
$$
F(x_1) \le F(x_2), \quad \text{nếu } x_1 \le x_2; \qquad F(-\infty) = 0, \qquad F(+\infty) = 1. \tag{5}
$$
Các ví dụ về hàm phân phối đã được đưa ra trong Mục 3.3.1, Hình 3. Nếu $F(x)$ liên tục và tăng thực sự (sao cho $F(x_1) < F(x_2)$ khi $x_1 < x_2$), nó sẽ nhận mọi giá trị giữa không và một, đồng thời tồn tại một *hàm ngược* $F^{[-1]}(y)$ sao cho, với $0 < y < 1$,
$$
y = F(x) \qquad \text{khi và chỉ khi} \qquad x = F^{[-1]}(y). \tag{6}
$$
Nhìn chung, khi $F(x)$ liên tục và tăng thực sự, chúng ta có thể tính một đại lượng ngẫu nhiên $X$ có phân phối $F(x)$ bằng cách đặt
$$
X = F^{[-1]}(U), \tag{7}
$$
trong đó $U$ có phân phối đều. Cách này đúng bởi vì xác suất để $X \le x$ chính là xác suất để $F^{[-1]}(U) \le x$, tức là xác suất để $U \le F(x)$, và bằng $F(x)$.

Bài toán giờ đây quy về một bài toán giải tích số, cụ thể là tìm các phương pháp tốt để tính giá trị $F^{[-1]}(U)$ tới độ chính xác mong muốn. Giải tích số nằm ngoài phạm vi của cuốn sách bán số (seminumerical) này; tuy nhiên có một số lối tắt quan trọng giúp tăng tốc cách tiếp cận tổng quát (7), và chúng ta sẽ xem xét chúng tại đây.

Trước hết, nếu $X_1$ là một biến ngẫu nhiên có phân phối $F_1(x)$ và nếu $X_2$ là một biến ngẫu nhiên độc lập có phân phối $F_2(x)$, thì
$$
\begin{aligned}
\max(X_1, X_2) \quad &\text{có phân phối} \quad F_1(x)F_2(x), \\
\min(X_1, X_2) \quad &\text{có phân phối} \quad F_1(x) + F_2(x) - F_1(x)F_2(x).
\end{aligned}
\tag{8}
$$

<!-- [Vol. 2 | Book Page 122 | PDF Page 134] -->
(Xem bài tập 4.) Chẳng hạn, một biến ngẫu nhiên phân phối đều $U$ có phân phối $F(x) = x$, với $0 \le x \le 1$; nếu $U_1$, $U_2$, $\ldots$, $U_t$ là các biến ngẫu nhiên phân phối đều độc lập, thì $\max(U_1, U_2, \ldots, U_t)$ có hàm phân phối $F(x) = x^t$, với $0 < x \le 1$. Công thức này là cơ sở của "phép kiểm định giá trị lớn nhất của $t$ số" đã nêu trong Mục 3.3.2; hàm ngược của nó là $F^{[-1]}(y) = \sqrt[t]{y}$. Trong trường hợp đặc biệt $t = 2$, do đó chúng ta thấy rằng hai công thức
$$
X = \sqrt{U} \qquad \text{và} \qquad X = \max(U_1, U_2) \tag{9}
$$
sẽ mang lại các phân phối tương đương nhau cho biến ngẫu nhiên $X$, mặc dù thoạt nhìn điều này không hề hiển nhiên. Chúng ta không cần phải lấy căn bậc hai của một biến ngẫu nhiên phân phối đều.

Số lượng những mẹo như thế này là vô tận: *Bất kỳ* thuật toán nào sử dụng các số ngẫu nhiên làm đầu vào đều sẽ cho ra một đại lượng ngẫu nhiên tuân theo *một phân phối nào đó* ở đầu ra. Vấn đề là tìm ra các phương pháp tổng quát để xây dựng thuật toán khi biết trước hàm phân phối của đầu ra. Thay vì thảo luận các phương pháp như vậy bằng những thuật ngữ thuần túy trừu tượng, chúng ta sẽ nghiên cứu cách áp dụng chúng trong các trường hợp quan trọng.

**C. Phân phối chuẩn (The normal distribution).** Có lẽ phân phối liên tục không đều quan trọng nhất là *phân phối chuẩn với kỳ vọng bằng không và độ lệch chuẩn bằng một:*
$$
F(x) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^x e^{-t^2/2}\,dt. \tag{10}
$$
Ý nghĩa của phân phối này đã được chỉ ra trong Mục 1.2.10. Trong trường hợp này hàm ngược $F^{[-1]}$ không dễ tính toán cho lắm; nhưng chúng ta sẽ thấy rằng có sẵn một số kỹ thuật khác.

1) *Phương pháp tọa độ cực* (*The polar method*), của G. E. P. Box, M. E. Muller, và G. Marsaglia. (Xem *Annals Math. Stat.* **29** (1958), 610–611; và báo cáo D1-82-0203 của Boeing Scientific Res. Lab. (1962).)

**Thuật toán P** (*Phương pháp tọa độ cực cho các biến ngẫu nhiên chuẩn*). Thuật toán này tính hai biến có phân phối chuẩn độc lập, $X_1$ và $X_2$.

- **P1.** [Lấy các biến phân phối đều.] Sinh hai biến ngẫu nhiên độc lập, $U_1$ và $U_2$, phân phối đều giữa không và một. Đặt $V_1 \leftarrow 2U_1 - 1$, $V_2 \leftarrow 2U_2 - 1$. (Lúc này $V_1$ và $V_2$ có phân phối đều giữa $-1$ và $+1$. Trên hầu hết các máy tính, sẽ thuận tiện hơn nếu biểu diễn $V_1$ và $V_2$ ở dạng dấu phẩy động.)
- **P2.** [Tính $S$.] Đặt $S \leftarrow V_1^2 + V_2^2$.
- **P3.** [$S \ge 1$?] Nếu $S \ge 1$, quay lại bước P1. (Các bước từ P1 đến P3 được thực thi trung bình $1.27$ lần, với độ lệch chuẩn là $0.587$; xem bài tập 6.)
- **P4.** [Tính $X_1, X_2$.] Đặt $X_1, X_2$ như sau:
$$
X_1 = V_1 \sqrt{\frac{-2 \ln S}{S}}, \qquad X_2 = V_2 \sqrt{\frac{-2 \ln S}{S}}. \tag{11}
$$
Đây chính là các biến có phân phối chuẩn cần tìm. $\blacksquare$

<!-- [Vol. 2 | Book Page 123 | PDF Page 135] -->
Để chứng minh tính đúng đắn của phương pháp này, chúng ta sử dụng hình học giải tích và giải tích sơ cấp: Nếu $S < 1$ ở bước P3, thì điểm trong mặt phẳng có tọa độ Descartes $(V_1, V_2)$ là một điểm ngẫu nhiên có phân phối đều bên trong đường tròn đơn vị. Chuyển sang tọa độ cực $V_1 = R \cos \Theta$, $V_2 = R \sin \Theta$, ta tìm được
$$
S = R^2, \quad X_1 = \sqrt{-2 \ln S} \cos \Theta, \quad X_2 = \sqrt{-2 \ln S} \sin \Theta.
$$
Sử dụng tiếp tọa độ cực $X_1 = R' \cos \Theta'$, $X_2 = R' \sin \Theta'$, ta thấy rằng $\Theta' = \Theta$ và $R' = \sqrt{-2 \ln S}$. Rõ ràng $R'$ và $\Theta'$ độc lập với nhau, bởi vì $R$ và $\Theta$ độc lập bên trong đường tròn đơn vị. Ngoài ra, $\Theta'$ có phân phối đều giữa $0$ và $2\pi$; còn xác suất để $R' \le r$ chính là xác suất để $-2 \ln S \le r^2$, tức là xác suất để $S \ge e^{-r^2/2}$. Giá trị này bằng $1 - e^{-r^2/2}$, vì $S = R^2$ có phân phối đều giữa không và một. Do đó, xác suất để $R'$ nằm giữa $r$ và $r + dr$ là vi phân của $1 - e^{-r^2/2}$, tức là $r e^{-r^2/2}\,dr$. Tương tự, xác suất để $\Theta'$ nằm giữa $\theta$ và $\theta + d\theta$ là $(1/2\pi)\,d\theta$. Xác suất đồng thời để $X_1 \le x_1$ và $X_2 \le x_2$ giờ đây có thể được tính; nó bằng
$$
\begin{aligned}
\int_{\{(r,\theta) \mid r\cos\theta \le x_1,\, r\sin\theta \le x_2\}} \frac{1}{2\pi} e^{-r^2/2} r\,dr\,d\theta \\
&= \frac{1}{2\pi} \int_{\{(x,y) \mid x \le x_1,\, y \le x_2\}} e^{-(x^2+y^2)/2}\,dx\,dy \\
&= \left( \sqrt{\frac{1}{2\pi}} \int_{-\infty}^{x_1} e^{-x^2/2}\,dx \right) \left( \sqrt{\frac{1}{2\pi}} \int_{-\infty}^{x_2} e^{-y^2/2}\,dy \right).
\end{aligned}
$$
Điều này chứng minh rằng $X_1$ và $X_2$ độc lập và có phân phối chuẩn như mong muốn.

2) *Phương pháp hình chữ nhật - hình nêm - phần đuôi* (*The rectangle-wedge-tail method*), do G. Marsaglia giới thiệu. Ở đây chúng ta sử dụng hàm
$$
F(x) = \operatorname{erf}(x/\sqrt{2}\,) = \sqrt{\frac{2}{\pi}} \int_0^x e^{-t^2/2}\,dt, \qquad x \ge 0, \tag{12}
$$
vốn cho biết phân phối của *giá trị tuyệt đối* của một biến ngẫu nhiên chuẩn. Sau khi $X$ đã được tính theo phân phối (12), chúng ta sẽ gắn một dấu ngẫu nhiên vào giá trị của nó, và việc này sẽ biến nó thành một biến ngẫu nhiên chuẩn thực sự.

Cách tiếp cận hình chữ nhật - hình nêm - phần đuôi dựa trên một số kỹ thuật tổng quát quan trọng mà chúng ta sẽ khám phá trong quá trình phát triển thuật toán. Ý tưởng chủ đạo đầu tiên là xem $F(x)$ như một *hỗn hợp* (*mixture*) của nhiều hàm khác, cụ thể là viết
$$
F(x) = p_1 F_1(x) + p_2 F_2(x) + \cdots + p_n F_n(x), \tag{13}
$$
trong đó $F_1$, $F_2$, $\ldots$, $F_n$ là các phân phối thích hợp và $p_1$, $p_2$, $\ldots$, $p_n$ là các xác suất không âm có tổng bằng $1$. Nếu chúng ta sinh một biến ngẫu nhiên $X$ bằng cách chọn phân phối $F_j$ với xác suất $p_j$, thì dễ thấy rằng xét tổng thể $X$ sẽ có phân phối $F$. Một số phân phối $F_j(x)$ có thể khá khó xử lý, thậm chí còn khó hơn cả bản thân $F$, nhưng chúng ta thường có thể thu xếp sao cho

<!-- [Vol. 2 | Book Page 124 | PDF Page 136] -->

![Hình 9. Hàm mật độ được chia thành 31 phần. Diện tích của mỗi phần biểu thị số lần trung bình mà một số ngẫu nhiên có mật độ đó cần được tính.](../../assets/vol2/fig_03_09_density_31_parts.png)

**Hình 9.** Hàm mật độ được chia thành 31 phần. Diện tích của mỗi phần biểu thị số lần trung bình mà một số ngẫu nhiên có mật độ đó cần được tính.

xác suất $p_j$ trong trường hợp đó là rất nhỏ. Phần lớn các phân phối $F_j(x)$ sẽ khá dễ đáp ứng, bởi chúng chỉ là những biến thể tầm thường của phân phối đều. Phương pháp thu được mang lại một chương trình cực kỳ hiệu quả, vì thời gian chạy *trung bình* của nó rất nhỏ.

Phương pháp này sẽ dễ hiểu hơn nếu chúng ta làm việc với *đạo hàm* của các phân phối thay vì bản thân các hàm phân phối. Đặt
$$
f(x) = F'(x), \qquad f_j(x) = F_j'(x)
$$
là các *hàm mật độ* (*density functions*) của các phân phối xác suất. Phương trình (13) trở thành
$$
f(x) = p_1 f_1(x) + p_2 f_2(x) + \cdots + p_n f_n(x). \tag{14}
$$
Mỗi $f_j(x)$ đều $\ge 0$, và tổng diện tích phía dưới đồ thị của $f_j(x)$ bằng $1$; vì vậy có một cách trực quan bằng đồ thị rất thuận tiện để biểu diễn hệ thức (14): Diện tích phía dưới $f(x)$ được chia thành $n$ phần, trong đó phần tương ứng với $f_j(x)$ có diện tích bằng $p_j$. Hãy xem Hình 9, minh họa tình huống trong trường hợp mà chúng ta đang quan tâm ở đây, với $f(x) = F'(x) = \sqrt{2/\pi}\,e^{-x^2/2}$; diện tích phía dưới đường cong này đã được chia thành $n = 31$ phần. Có $15$ hình chữ nhật, biểu thị $p_1 f_1(x)$, $\ldots$, $p_{15} f_{15}(x)$; có $15$ mảnh hình nêm (wedge-shaped), biểu thị $p_{16} f_{16}(x)$, $\ldots$, $p_{30} f_{30}(x)$; và phần còn lại $p_{31} f_{31}(x)$ là "phần đuôi" ("tail"), tức là toàn bộ đồ thị của $f(x)$ với $x \ge 3$.

Các phần hình chữ nhật $f_1(x)$, $\ldots$, $f_{15}(x)$ biểu thị *các phân phối đều*. Chẳng hạn, $f_3(x)$ biểu thị một biến ngẫu nhiên phân phối đều giữa $\frac{2}{5}$ và $\frac{3}{5}$. Chiều cao của $p_j f_j(x)$ là $f(j/5)$, do đó diện tích của hình chữ nhật thứ $j$ là
$$
p_j = \frac{1}{5} f(j/5) = \sqrt{\frac{2}{25\pi}}\,e^{-j^2/50}, \qquad \text{với } 1 \le j \le 15. \tag{15}
$$
Để sinh các phần hình chữ nhật như vậy của phân phối, chúng ta chỉ việc tính
$$
X = \tfrac{1}{5}U + S, \tag{16}
$$

<!-- [Vol. 2 | Book Page 125 | PDF Page 137] -->

![Hình 10. Các hàm mật độ có thể dùng Thuật toán L để sinh số ngẫu nhiên.](../../assets/vol2/fig_03_10_nearly_linear_densities.png)

**Hình 10.** Các hàm mật độ có thể dùng Thuật toán L để sinh số ngẫu nhiên.

trong đó $U$ có phân phối đều và $S$ nhận giá trị $(j - 1)/5$ với xác suất $p_j$. Vì $p_1 + \cdots + p_{15} = .9183$, chúng ta có thể dùng các biến ngẫu nhiên phân phối đều đơn giản như thế này trong khoảng 92 phần trăm thời gian.

Trong 8 phần trăm thời gian còn lại, thông thường chúng ta sẽ phải sinh một trong các phân phối hình nêm $F_{16}$, $\ldots$, $F_{30}$. Những ví dụ điển hình về những gì chúng ta cần làm được thể hiện trong Hình 10. Khi $x < 1$, phần đường cong lõm xuống dưới, và khi $x > 1$ nó lõm lên trên (lồi), nhưng trong mỗi trường hợp phần đường cong đều khá gần với một đường thẳng, và nó có thể được kẹp giữa hai đường thẳng song song như hình vẽ.

Để xử lý các phân phối hình nêm này, chúng ta sẽ dựa vào một kỹ thuật tổng quát khác nữa, đó là *phương pháp bác bỏ* (*rejection method*) của von Neumann nhằm thu được một mật độ phức tạp từ một mật độ khác "bao quanh" nó. Phương pháp tọa độ cực mô tả ở trên là một ví dụ đơn giản của cách tiếp cận này: Các bước P1–P3 lấy một điểm ngẫu nhiên bên trong đường tròn đơn vị bằng cách trước hết sinh một điểm ngẫu nhiên trong một hình vuông lớn hơn, rồi bác bỏ nó và làm lại từ đầu nếu điểm đó rơi ra ngoài đường tròn.

Phương pháp bác bỏ tổng quát còn mạnh mẽ hơn thế này nhiều. Để sinh một biến ngẫu nhiên $X$ có mật độ $f$, gọi $g$ là một hàm mật độ xác suất khác sao cho
$$
f(t) \le c g(t) \tag{17}
$$
với mọi $t$, trong đó $c$ là một hằng số. Bây giờ hãy sinh $X$ theo mật độ $g$, đồng thời sinh một biến ngẫu nhiên phân phối đều độc lập $U$. Nếu $U \ge f(X)/c g(X)$, hãy bác bỏ $X$ và bắt đầu lại với một cặp $X$ và $U$ khác. Khi điều kiện $U < f(X)/c g(X)$ rốt cuộc xảy ra, giá trị $X$ thu được sẽ có mật độ $f$ đúng như mong muốn. [*Chứng minh:* $X \le x$ sẽ xảy ra với xác suất $p(x) = \int_{-\infty}^x \bigl(g(t)\,dt \cdot f(t)/c g(t)\bigr) + q p(x)$, trong đó đại lượng $q = \int_{-\infty}^\infty \bigl(g(t)\,dt \cdot (1 - f(t)/c g(t))\bigr) = 1 - 1/c$ là xác suất bác bỏ; do đó $p(x) = \int_{-\infty}^x f(t)\,dt$.]

Kỹ thuật bác bỏ đạt hiệu quả cao nhất khi $c$ nhỏ, bởi sẽ có trung bình $c$ lần lặp trước khi một giá trị được chấp nhận. (Xem bài tập 6.) Trong một số trường hợp $f(x)/c g(x)$ luôn bằng $0$ hoặc $1$; khi đó không cần phải sinh $U$. Trong những trường hợp khác, nếu $f(x)/c g(x)$ khó tính toán, chúng ta có thể "kẹp" ("squeeze") nó giữa hai hàm chặn
$$
r(x) \le f(x)/c g(x) \le s(x) \tag{18}
$$

<!-- [Vol. 2 | Book Page 126 | PDF Page 138] -->

![Hình 11. Miền "chấp nhận" trong Thuật toán L.](../../assets/vol2/fig_03_11_acceptance_region_alg_l.png)

**Hình 11.** Miền "chấp nhận" trong Thuật toán L.

đơn giản hơn nhiều, và giá trị chính xác của $f(x)/c g(x)$ sẽ không cần phải tính trừ phi $r(x) \le U < s(x)$. Thuật toán dưới đây giải quyết bài toán hình nêm bằng cách phát triển phương pháp bác bỏ tiến xa hơn nữa.

**Thuật toán L** (*Các mật độ gần tuyến tính*). Thuật toán này có thể được dùng để sinh một biến ngẫu nhiên $X$ cho bất kỳ phân phối nào có hàm mật độ $f(x)$ thỏa mãn các điều kiện sau (xem Hình 10):
$$
\begin{aligned}
f(x) &= 0, &&\text{với } x < s \text{ và với } x > s + h; \\
a - b(x - s)/h \le f(x) &\le b - b(x - s)/h, &&\text{với } s \le x \le s + h.
\end{aligned}
\tag{19}
$$

- **L1.** [Lấy $U \le V$.] Sinh hai biến ngẫu nhiên độc lập $U$ và $V$, phân phối đều giữa không và một. Nếu $U > V$, đổi chỗ $U \leftrightarrow V$.
- **L2.** [Trường hợp dễ?] Nếu $V \le a/b$, nhảy tới L4.
- **L3.** [Thử lại?] Nếu $V > U + (1/b)f(s + hU)$, quay lại bước L1. (Nếu $a/b$ gần bằng $1$, bước này của thuật toán sẽ rất ít khi cần phải thực hiện.)
- **L4.** [Tính $X$.] Đặt $X \leftarrow s + hU$. $\blacksquare$

Khi đi tới bước L4, điểm $(U, V)$ là một điểm ngẫu nhiên nằm trong miền tô đậm ở Hình 11, tức là $0 \le U \le V \le U + (1/b)f(s + hU)$. Các điều kiện (19) đảm bảo rằng
$$
\frac{a}{b} \le U + \frac{1}{b}f(s + hU) \le 1.
$$
Lúc này, xác suất để $X \le s + hx$, với $0 \le x \le 1$, bằng diện tích nằm bên trái đường thẳng đứng $U = x$ trong Hình 11 chia cho tổng diện tích, tức là
$$
\left. \int_0^x \frac{1}{b} f(s + hu)\,du \middle/ \int_0^1 \frac{1}{b} f(s + hu)\,du \right. = \int_s^{s+hx} f(v)\,dv;
$$
do đó $X$ có phân phối đúng.

Với các hằng số $a_j$, $b_j$, $s_j$ thích hợp, Thuật toán L sẽ xử lý trọn vẹn các mật độ hình nêm $f_{j+15}$ của Hình 9, với $1 \le j \le 15$. Phân phối cuối cùng, $F_{31}$, chỉ cần được xử lý trung bình khoảng một lần trong $370$ lần; nó được dùng bất cứ khi nào cần tính một kết quả $X \ge 3$. Bài tập 11 chỉ ra rằng có thể dùng một sơ đồ bác bỏ tiêu chuẩn cho "phần đuôi" này. Giờ đây chúng ta đã sẵn sàng xem xét toàn bộ quy trình:

<!-- [Vol. 2 | Book Page 127 | PDF Page 139] -->

![Hình 12. Thuật toán "hình chữ nhật - hình nêm - phần đuôi" để sinh các biến ngẫu nhiên chuẩn.](../../assets/vol2/fig_03_12_rectangle_wedge_tail.png)

**Hình 12.** Thuật toán "hình chữ nhật - hình nêm - phần đuôi" để sinh các biến ngẫu nhiên chuẩn.

**Thuật toán M** (*Phương pháp hình chữ nhật - hình nêm - phần đuôi cho các biến ngẫu nhiên chuẩn*). Đối với thuật toán này chúng ta sử dụng các bảng phụ $(P_0, \ldots, P_{31})$, $(Q_1, \ldots, Q_{15})$, $(Y_0, \ldots, Y_{31})$, $(Z_0, \ldots, Z_{31})$, $(S_1, \ldots, S_{16})$, $(D_{16}, \ldots, D_{30})$, $(E_{16}, \ldots, E_{30})$, được xây dựng như giải thích trong bài tập 10; các giá trị mẫu xuất hiện trong Bảng 1. Chúng ta giả sử đang sử dụng một máy tính nhị phân; một quy trình tương tự cũng có thể được thiết lập cho các máy thập phân.

- **M1.** [Lấy $U$.] Sinh một số ngẫu nhiên phân phối đều $U = (.b_0 b_1 b_2 \ldots b_t)_2$. (Ở đây các $b$ là các bit trong biểu diễn nhị phân của $U$. Để có độ chính xác hợp lý, $t$ phải bằng ít nhất là $24$.) Đặt $\psi \leftarrow b_0$. (Về sau, $\psi$ sẽ được dùng để xác định dấu của kết quả.)
- **M2.** [Hình chữ nhật?] Đặt $j \leftarrow (b_1 b_2 b_3 b_4 b_5)_2$, một số nhị phân được xác định bởi các bit đầu của $U$, và đặt $f \leftarrow (.b_6 b_7 \ldots b_t)_2$, phần phân số được xác định bởi các bit còn lại. Nếu $f \ge P_j$, đặt $X \leftarrow Y_j + f Z_j$ và nhảy tới M9. Ngược lại, nếu $j \le 15$ (tức là $b_1 = 0$), đặt $X \leftarrow S_j + f Q_j$ và nhảy tới M9. (Đây là sự điều chỉnh từ phương pháp bí danh (3) của Walker.)
- **M3.** [Hình nêm hay phần đuôi?] (Lúc này $15 \le j \le 31$, và mỗi giá trị $j$ cụ thể xuất hiện với xác suất $p_j$.) Nếu $j = 31$, nhảy tới M7.
- **M4.** [Lấy $U \le V$.] Sinh hai biến ngẫu nhiên phân phối đều mới, $U$ và $V$; nếu $U > V$, đổi chỗ $U \leftrightarrow V$. (Lúc này chúng ta đang thực hiện Thuật toán L.) Đặt $X \leftarrow S_{j-15} + \frac{1}{5}U$.
- **M5.** [Trường hợp dễ?] Nếu $V \le D_j$, nhảy tới M9.

<!-- [Vol. 2 | Book Page 128 | PDF Page 140] -->

**Bảng 1**
VÍ DỤ VỀ CÁC BẢNG ĐƯỢC DÙNG VỚI THUẬT TOÁN M*

| $j$ | $P_j$ | $P_{j+16}$ | $Q_j$ | $Y_j$ | $Y_{j+16}$ | $Z_j$ | $Z_{j+16}$ | $S_{j+1}$ | $D_{j+15}$ | $E_{j+15}$ |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | .000 | .067 | | 0.00 | 0.59 | 0.20 | 0.21 | 0.0 | | |
| 1 | .849 | .161 | .236 | $-0.92$ | 0.96 | 1.32 | 0.24 | 0.2 | .505 | 25.00 |
| 2 | .970 | .236 | .206 | $-5.86$ | $-0.06$ | 6.66 | 0.26 | 0.4 | .773 | 12.50 |
| 3 | .855 | .285 | .234 | $-0.58$ | 0.12 | 1.38 | 0.28 | 0.6 | .876 | 8.33 |
| 4 | .994 | .308 | .201 | $-33.13$ | 1.31 | 34.93 | 0.29 | 0.8 | .939 | 6.25 |
| 5 | .995 | .304 | .201 | $-39.55$ | 0.31 | 41.35 | 0.29 | 1.0 | .986 | 5.00 |
| 6 | .933 | .280 | .214 | $-2.57$ | 1.12 | 2.97 | 0.28 | 1.2 | .995 | 4.06 |
| 7 | .923 | .241 | .217 | $-1.61$ | 0.54 | 2.61 | 0.26 | 1.4 | .987 | 3.37 |
| 8 | .727 | .197 | .275 | 0.67 | 0.75 | 0.73 | 0.25 | 1.6 | .979 | 2.86 |
| 9 | 1.000 | .152 | .200 | 0.00 | 0.56 | 0.00 | 0.24 | 1.8 | .972 | 2.47 |
| 10 | .691 | .112 | .289 | 0.35 | 0.17 | 0.65 | 0.23 | 2.0 | .966 | 2.16 |
| 11 | .454 | .079 | .440 | $-0.17$ | 0.38 | 0.37 | 0.22 | 2.2 | .960 | 1.92 |
| 12 | .287 | .052 | .698 | 0.92 | $-0.01$ | 0.28 | 0.21 | 2.4 | .954 | 1.71 |
| 13 | .174 | .033 | 1.150 | 0.36 | 0.39 | 0.24 | 0.21 | 2.6 | .948 | 1.54 |
| 14 | .101 | .020 | 1.974 | $-0.02$ | 0.20 | 0.22 | 0.20 | 2.8 | .942 | 1.40 |
| 15 | .057 | .086 | 3.526 | 0.19 | 0.78 | 0.21 | 0.22 | 3.0 | .936 | 1.27 |

\*Trong thực tế, dữ liệu này sẽ được cho với độ chính xác cao hơn nhiều; bảng trên chỉ hiển thị vừa đủ số chữ số để những độc giả quan tâm có thể kiểm thử các thuật toán của riêng mình khi tính các giá trị này chính xác hơn.

- **M6.** [Thử lần nữa?] Nếu $V > U + E_j(e^{(S_{j-14}^2 - X^2)/2} - 1)$, quay lại bước M4; ngược lại nhảy tới M9. (Bước này được thực thi với xác suất thấp.)
- **M7.** [Lấy biến ngẫu nhiên siêu đuôi.] Sinh hai biến ngẫu nhiên phân phối đều độc lập mới, $U$ và $V$, và đặt $X \leftarrow \sqrt{9 - 2 \ln V}$.
- **M8.** [Bác bỏ?] Nếu $UX \ge 3$, quay lại bước M7. (Điều này chỉ xảy ra với tần suất khoảng một phần mười hai số lần chúng ta đi tới bước M8.)
- **M9.** [Gắn dấu.] Nếu $\psi = 1$, đặt $X \leftarrow -X$. $\blacksquare$

Thuật toán này là một ví dụ rất đẹp về lý thuyết toán học đan quyện mật thiết với sự khéo léo trong lập trình — một minh họa tuyệt vời cho nghệ thuật lập trình máy tính! Hầu hết thời gian ta chỉ cần thực hiện các bước M1, M2, và M9, mà các bước còn lại cũng chẳng hề chậm chạp gì. Những công bố đầu tiên về phương pháp hình chữ nhật - hình nêm - phần đuôi là của G. Marsaglia, *Annals Math. Stat.* **32** (1961), 894–899; G. Marsaglia, M. D. MacLaren, và T. A. Bray, *CACM* **7** (1964), 4–10. Các tinh chỉnh sâu hơn cho Thuật toán M đã được phát triển bởi G. Marsaglia, K. Ananthanarayanan, và N. J. Paul, *Inf. Proc. Letters* **5** (1976), 27–30.

3) *Phương pháp chẵn-lẻ* (*The odd-even method*), của G. E. Forsythe. Một kỹ thuật đơn giản đến kinh ngạc để sinh các biến ngẫu nhiên có mật độ thuộc dạng hàm mũ tổng quát
$$
f(x) = C e^{-h(x)} [a \le x < b], \tag{20}
$$
khi
$$
0 \le h(x) \le 1 \qquad \text{với } a \le x < b, \tag{21}
$$
đã được John von Neumann và G. E. Forsythe khám phá vào khoảng năm 1950. Ý tưởng này dựa trên phương pháp bác bỏ đã mô tả ở trên, bằng cách chọn $g(x)$ là phân phối

<!-- [Vol. 2 | Book Page 129 | PDF Page 141] -->
đều trên $[a\,..\,b)$: Chúng ta đặt $X \leftarrow a + (b - a)U$, trong đó $U$ là một biến ngẫu nhiên phân phối đều, và sau đó chúng ta muốn chấp nhận $X$ với xác suất $e^{-h(X)}$. Thao tác sau có thể được thực hiện bằng cách so sánh $e^{-h(X)}$ với $V$, hoặc so sánh $h(X)$ với $-\ln V$, khi $V$ là một biến ngẫu nhiên phân phối đều khác, nhưng công việc này có thể được thực hiện mà không cần áp dụng bất kỳ hàm siêu việt nào theo cách vô cùng thú vị dưới đây. Đặt $V_0 \leftarrow h(X)$, sau đó sinh các biến ngẫu nhiên phân phối đều $V_1, V_2, \ldots$ cho tới khi tìm thấy một chỉ số $K \ge 1$ nào đó thỏa mãn $V_{K-1} < V_K$. Với $X$ và $k$ cố định, xác suất để $h(X) \ge V_1 \ge \cdots \ge V_k$ bằng $1/k!$ nhân với xác suất để $\max(V_1, \ldots, V_k) \le h(X)$, tức là $h(X)^k / k!$; do đó xác suất để $K = k$ là $h(X)^{k-1}/(k-1)! - h(X)^k/k!$, và xác suất để $K$ lẻ là
$$
\sum_{k\text{ lẻ},\, k \ge 1} \left( \frac{h(X)^{k-1}}{(k-1)!} - \frac{h(X)^k}{k!} \right) = e^{-h(X)}. \tag{22}
$$
Vì vậy chúng ta bác bỏ $X$ và thử lại nếu $K$ chẵn; chúng ta chấp nhận $X$ làm biến ngẫu nhiên có mật độ (20) nếu $K$ lẻ. Thông thường chúng ta sẽ không phải sinh nhiều giá trị $V$ để xác định $K$, bởi giá trị trung bình của $K$ (khi biết $X$) là $\sum_{k \ge 0} \Pr(K > k) = \sum_{k \ge 0} h(X)^k / k! = e^{h(X)} \le e$.

Vài năm sau, Forsythe nhận ra rằng cách tiếp cận này dẫn tới một phương pháp hiệu quả để tính các biến ngẫu nhiên chuẩn mà không cần bất kỳ thủ tục phụ trợ nào để tính căn bậc hai hay lôgarit như trong các Thuật toán P và M. Quy trình của ông, cùng với cách chọn cải tiến cho các khoảng $[a\,..\,b)$ của J. H. Ahrens và U. Dieter, có thể được tóm tắt như sau.

**Thuật toán F** (*Phương pháp chẵn-lẻ cho các biến ngẫu nhiên chuẩn*). Thuật toán này sinh các biến ngẫu nhiên chuẩn trên máy tính nhị phân, giả sử độ chính xác khoảng $t + 1$ bit. Nó đòi hỏi một bảng gồm các giá trị $d_j = a_j - a_{j-1}$, với $1 \le j \le t + 1$, trong đó $a_j$ được định nghĩa bởi hệ thức
$$
\sqrt{\frac{2}{\pi}} \int_{a_j}^\infty e^{-x^2/2}\,dx = \frac{1}{2^j}. \tag{23}
$$

- **F1.** [Lấy $U$.] Sinh một số ngẫu nhiên phân phối đều $U = (.b_0 b_1 \ldots b_t)_2$, trong đó $b_0$, $b_1$, $\ldots$, $b_t$ ký hiệu các bit trong biểu diễn nhị phân. Đặt $\psi \leftarrow b_0$, $j \leftarrow 1$, và $a \leftarrow 0$.
- **F2.** [Tìm bit $b_j$ bằng 0 đầu tiên.] Nếu $b_j = 1$, đặt $a \leftarrow a + d_j$, $j \leftarrow j + 1$, và lặp lại bước này. (Nếu $j = t + 1$, coi $b_j$ bằng không.)
- **F3.** [Sinh ứng viên.] (Lúc này $a = a_{j-1}$, và giá trị hiện tại của $j$ xuất hiện với xác suất $\approx 2^{-j}$. Chúng ta sẽ sinh $X$ trong phạm vi $[a_{j-1}\,..\,a_j)$, sử dụng phương pháp bác bỏ ở trên, với $h(x) = x^2/2 - a^2/2 = y^2/2 + ay$ trong đó $y = x - a$. Bài tập 12 chứng minh rằng $h(x) \le 1$ đúng như yêu cầu trong (21).) Đặt $Y \leftarrow d_j$ nhân với $(.b_{j+1} \ldots b_t)_2$ và $V \leftarrow (\frac{1}{2}Y + a)Y$. (Vì giá trị trung bình của $j$ bằng $2$, thông thường sẽ có đủ các bit có nghĩa trong $(.b_{j+1} \ldots b_t)_2$ để mang lại độ chính xác thỏa đáng. Các phép tính có thể dễ dàng thực hiện bằng số học dấu phẩy tĩnh.)
- **F4.** [Bác bỏ?] Sinh một biến ngẫu nhiên phân phối đều $U$. Nếu $V < U$, chuyển sang bước F5. Ngược lại, đặt $V$ bằng một biến ngẫu nhiên phân phối đều mới; và nếu lúc này $U < V$ (tức là nếu $K$ chẵn, theo phần thảo luận ở trên), quay lại F3, ngược lại lặp lại bước F4.
- **F5.** [Trả về $X$.] Đặt $X \leftarrow a + Y$. Nếu $\psi = 1$, đặt $X \leftarrow -X$. $\blacksquare$

<!-- [Vol. 2 | Book Page 130 | PDF Page 142] -->

![Hình 13. Miền "chấp nhận" trong phương pháp tỷ số các biến phân phối đều cho biến ngẫu nhiên chuẩn. Độ dài của các đoạn thẳng có tỷ số tọa độ bằng x tuân theo phân phối chuẩn.](../../assets/vol2/fig_03_13_ratio_of_uniforms_acceptance.png)

**Hình 13.** Miền "chấp nhận" trong phương pháp tỷ số các biến phân phối đều cho biến ngẫu nhiên chuẩn. Độ dài của các đoạn thẳng có tỷ số tọa độ bằng $x$ tuân theo phân phối chuẩn.

Giá trị của $d_j$ với $1 \le j \le 47$ xuất hiện trong một bài báo của Ahrens và Dieter, *Math. Comp.* **27** (1973), 927–937; bài báo của họ thảo luận các tinh chỉnh của thuật toán nhằm cải thiện tốc độ với cái giá là dùng thêm nhiều bảng hơn. Thuật toán F rất hấp dẫn bởi nó nhanh gần bằng Thuật toán M mà lại dễ cài đặt hơn. Số lượng trung bình các biến ngẫu nhiên phân phối đều cần dùng cho mỗi biến ngẫu nhiên chuẩn là $2.53947$; R. P. Brent [*CACM* **17** (1974), 704–705] đã chỉ ra cách giảm con số này xuống $1.37446$ với chi phí là hai phép trừ và một phép chia cho mỗi biến ngẫu nhiên phân phối đều tiết kiệm được.

4) *Tỷ số của các biến ngẫu nhiên phân phối đều*. Còn có một cách tốt khác nữa để sinh các biến ngẫu nhiên chuẩn, do A. J. Kinderman và J. F. Monahan khám phá vào năm 1976. Ý tưởng của họ là sinh một điểm ngẫu nhiên $(U, V)$ trong miền xác định bởi
$$
0 < u \le 1, \qquad -2u\sqrt{\ln(1/u)} \le v \le 2u\sqrt{\ln(1/u)}, \tag{24}
$$
rồi xuất ra tỷ số $X \leftarrow V/U$. Phần diện tích tô đậm trong Hình 13 chính là miền kỳ diệu (24) giúp toàn bộ cơ chế này hoạt động. Trước khi nghiên cứu lý thuyết liên quan, trước hết chúng ta hãy phát biểu thuật toán để thấy rõ tính hiệu quả và sự đơn giản của nó:

**Thuật toán R** (*Phương pháp tỷ số cho các biến ngẫu nhiên chuẩn*). Thuật toán này sinh các biến ngẫu nhiên chuẩn $X$.

- **R1.** [Lấy $U, V$.] Sinh hai biến ngẫu nhiên phân phối đều độc lập $U$ và $V$, trong đó $U$ khác không, và đặt $X \leftarrow \sqrt{8/e}\,(V - \frac{1}{2})/U$. (Lúc này $X$ là tỷ số của hai tọa độ $(U, \sqrt{8/e}\,(V - \frac{1}{2}))$ của một điểm ngẫu nhiên nằm trong hình chữ nhật bao quanh miền tô đậm ở Hình 13. Chúng ta sẽ chấp nhận $X$ nếu điểm tương ứng thực sự nằm "trong bóng râm" (miền tô đậm), ngược lại chúng ta sẽ thử lại.)

<!-- [Vol. 2 | Book Page 131 | PDF Page 143] -->
- **R2.** [Kiểm tra cận trên tùy chọn.] Nếu $X^2 \le 5 - 4e^{1/4}U$, xuất $X$ và kết thúc thuật toán. (Bước này có thể được lược bỏ nếu muốn; nó kiểm tra xem điểm được chọn có nằm trong miền bên trong của Hình 13 hay không, giúp tránh phải tính lôgarit.)
- **R3.** [Kiểm tra cận dưới tùy chọn.] Nếu $X^2 \ge 4e^{-1.35}/U + 1.4$, quay lại R1. (Bước này cũng có thể được lược bỏ; nó kiểm tra xem điểm được chọn có nằm ngoài miền bên ngoài của Hình 13 hay không, giúp tránh phải tính lôgarit.)
- **R4.** [Kiểm tra cuối cùng.] Nếu $X^2 \le -4 \ln U$, xuất $X$ và kết thúc thuật toán. Ngược lại quay về R1. $\blacksquare$

Các bài tập 20 và 21 thực hiện việc phân tích thời gian chạy; bốn thuật toán khác nhau được phân tích, bởi các bước R2 và R3 có thể được đưa vào hoặc lược bỏ tùy theo sở thích của mỗi người. Bảng dưới đây cho biết số lần trung bình mỗi bước sẽ được thực hiện, tùy thuộc vào việc áp dụng phép kiểm tra tùy chọn nào:
$$
\begin{array}{ccccc}
\text{Bước} & \text{Không dùng cả hai} & \text{Chỉ dùng R2} & \text{Chỉ dùng R3} & \text{Dùng cả hai} \\[2pt]
\text{R1} & 1.369 & 1.369 & 1.369 & 1.369 \\
\text{R2} & 0 & 1.369 & 0 & 1.369 \\
\text{R3} & 0 & 0 & 1.369 & 0.467 \\
\text{R4} & 1.369 & 0.467 & 1.134 & 0.232
\end{array}
\tag{25}
$$
Như vậy, việc lược bỏ các phép kiểm tra tùy chọn sẽ có lợi nếu có sẵn phép tính lôgarit rất nhanh, nhưng nếu thủ tục tính log khá chậm thì việc đưa chúng vào sẽ có lợi hơn.

Nhưng tại sao thuật toán lại hoạt động đúng? Một lý do là chúng ta có thể tính xác suất để $X \le x$, và hóa ra nó bằng đúng giá trị (10). Tuy nhiên một phép tính như thế không dễ dàng gì trừ phi người ta tình cờ tìm trúng mẹo biến đổi, và dù sao đi nữa thì việc hiểu được làm thế nào mà người ta có thể khám phá ra thuật toán này ngay từ đầu vẫn tốt hơn. Kinderman và Monahan đã suy ra nó bằng cách xây dựng lý thuyết sau đây, vốn có thể áp dụng cho bất kỳ hàm mật độ "đủ tốt" $f(x)$ nào [xem *ACM Trans. Math. Software* **3** (1977), 257–260].

Tổng quát, giả sử một điểm $(U, V)$ được sinh theo phân phối đều trên miền thuộc mặt phẳng $(u, v)$ xác định bởi
$$
u > 0, \qquad u^2 \le g(v/u) \tag{26}
$$
với một hàm khả tích không âm $g$ nào đó. Nếu chúng ta đặt $X \leftarrow V/U$, xác suất để $X \le x$ có thể được tính bằng cách lấy tích phân $du\,dv$ trên miền xác định bởi hai hệ thức trong (26) cộng thêm điều kiện phụ $v/u \le x$, rồi chia cho cùng tích phân đó khi không có điều kiện phụ này. Đặt $v = tu$, sao cho $dv = u\,dt$, tích phân trở thành
$$
\int_{-\infty}^x dt \int_0^{\sqrt{g(t)}} u\,du = \frac{1}{2} \int_{-\infty}^x g(t)\,dt.
$$
Do đó xác suất để $X \le x$ là
$$
\left. \int_{-\infty}^x g(t)\,dt \middle/ \int_{-\infty}^{+\infty} g(t)\,dt. \right. \tag{27}
$$

<!-- [Vol. 2 | Book Page 132 | PDF Page 144] -->
Phân phối chuẩn xuất hiện khi $g(t) = e^{-t^2/2}$; và điều kiện $u^2 \le g(v/u)$ trong trường hợp này rút gọn thành $(v/u)^2 \le -4 \ln u$. Dễ thấy rằng tập hợp tất cả các điểm $(u, v)$ thỏa mãn hệ thức này nằm trọn bên trong hình chữ nhật của Hình 13.

Các cận trong bước R2 và R3 xác định các miền bên trong và bên ngoài với những phương trình biên đơn giản hơn. Bất đẳng thức quen thuộc
$$
e^x \ge 1 + x,
$$
vốn đúng với mọi số thực $x$, có thể được dùng để chỉ ra rằng
$$
1 + \ln c - cu \;\le\; -\ln u \;\le\; 1/(cu) - 1 + \ln c \tag{28}
$$
với mọi hằng số $c > 0$. Bài tập 21 chứng minh rằng $c = e^{1/4}$ là hằng số tốt nhất có thể để dùng trong bước R2. Tình huống ở bước R3 phức tạp hơn, và dường như không có biểu thức đơn giản nào cho giá trị $c$ tối ưu trong trường hợp đó, nhưng các thực nghiệm tính toán cho thấy giá trị tốt nhất cho R3 xấp xỉ bằng $e^{1.35}$. Các đường cong xấp xỉ (28) tiếp xúc với đường biên thực sự khi $u = 1/c$.

Ta có thể thu được một phương pháp nhanh hơn bằng cách phân hoạch miền thành các miền con, mà phần lớn trong số đó có thể được xử lý nhanh hơn. Tất nhiên, điều này có nghĩa là sẽ cần tới các bảng phụ, giống như trong các Thuật toán M và F. Một phương án thay thế thú vị đòi hỏi ít mục bảng phụ hơn đã được Ahrens và Dieter gợi ý trong *CACM* **31** (1988), 1330–1337.

5) *Sinh biến ngẫu nhiên chuẩn từ các biến ngẫu nhiên chuẩn*. Bài tập 31 thảo luận một cách tiếp cận thú vị giúp tiết kiệm thời gian bằng cách làm việc trực tiếp với các biến ngẫu nhiên chuẩn thay vì đặt mọi thứ dựa trên các biến ngẫu nhiên phân phối đều. Phương pháp này, do C. S. Wallace giới thiệu vào năm 1996, hiện tại có tương đối ít cơ sở lý thuyết hậu thuẫn, nhưng nó đã vượt qua thành công một số phép kiểm định thực nghiệm.

6) *Các biến thể của phân phối chuẩn*. Cho đến nay chúng ta mới xét phân phối chuẩn có kỳ vọng bằng không và độ lệch chuẩn bằng một. Nếu $X$ có phân phối này, thì
$$
Y = \mu + \sigma X \tag{29}
$$
có phân phối chuẩn với kỳ vọng $\mu$ và độ lệch chuẩn $\sigma$. Hơn nữa, nếu $X_1$ và $X_2$ là các biến ngẫu nhiên chuẩn độc lập với kỳ vọng bằng không và độ lệch chuẩn bằng một, và nếu
$$
Y_1 = \mu_1 + \sigma_1 X_1, \qquad Y_2 = \mu_2 + \sigma_2 \bigl(\rho X_1 + \sqrt{1 - \rho^2}\,X_2\bigr), \tag{30}
$$
thì $Y_1$ và $Y_2$ là các biến ngẫu nhiên *phụ thuộc*, có phân phối chuẩn với kỳ vọng $\mu_1$, $\mu_2$, độ lệch chuẩn $\sigma_1$, $\sigma_2$, và hệ số tương quan $\rho$. (Để xem sự tổng quát hóa cho $n$ biến, hãy xem bài tập 13.)

**D. Phân phối mũ (The exponential distribution).** Sau các biến ngẫu nhiên phân phối đều và biến ngẫu nhiên chuẩn, đại lượng ngẫu nhiên quan trọng tiếp theo là *biến ngẫu nhiên mũ* (*exponential deviate*). Những con số như vậy xuất hiện trong các tình huống "thời điểm đến" ("arrival time"); chẳng hạn, nếu một chất phóng xạ phát ra các hạt alpha với tốc độ trung bình cứ mỗi

<!-- [Vol. 2 | Book Page 133 | PDF Page 145] -->
$\mu$ giây có một hạt được phát ra, thì khoảng thời gian giữa hai lần phát xạ liên tiếp sẽ tuân theo phân phối mũ với kỳ vọng $\mu$. Phân phối này được định nghĩa bởi công thức
$$
F(x) = 1 - e^{-x/\mu}, \qquad x \ge 0. \tag{31}
$$

1) *Phương pháp lôgarit*. Rõ ràng, nếu $y = F(x) = 1 - e^{-x/\mu}$, thì $x = F^{[-1]}(y) = -\mu \ln(1 - y)$. Do đó $-\mu \ln(1 - U)$ có phân phối mũ theo Công thức (7). Vì $1 - U$ cũng có phân phối đều khi $U$ có phân phối đều, chúng ta kết luận rằng
$$
X = -\mu \ln U \tag{32}
$$
có phân phối mũ với kỳ vọng $\mu$. (Trường hợp $U = 0$ phải được xử lý đặc biệt; chúng ta có thể thay thế một giá trị thuận tiện $\epsilon$ nào đó cho $0$, bởi xác suất xảy ra trường hợp này là cực kỳ nhỏ.)

2) *Phương pháp cực tiểu hóa ngẫu nhiên*. Chúng ta đã thấy trong Thuật toán F rằng có những phương án thay thế đơn giản và nhanh chóng cho việc tính lôgarit của một biến ngẫu nhiên phân phối đều. Cách tiếp cận đặc biệt hiệu quả sau đây đã được phát triển bởi G. Marsaglia, M. Sibuya, và J. H. Ahrens [xem *CACM* **15** (1972), 876–877]:

**Thuật toán S** (*Phân phối mũ với kỳ vọng $\mu$*). Thuật toán này tạo ra các biến ngẫu nhiên mũ trên máy tính nhị phân, sử dụng các biến ngẫu nhiên phân phối đều có độ chính xác $(t + 1)$ bit. Các hằng số
$$
Q[k] = \frac{\ln 2}{1!} + \frac{(\ln 2)^2}{2!} + \cdots + \frac{(\ln 2)^k}{k!}, \qquad k \ge 1, \tag{33}
$$
cần được tính trước, kéo dài cho tới khi $Q[k] > 1 - 2^{-t}$.

- **S1.** [Lấy $U$ và dịch bit.] Sinh một phân số nhị phân ngẫu nhiên phân phối đều $(t + 1)$ bit $U = (.b_0 b_1 b_2 \ldots b_t)_2$; xác định vị trí bit bằng không đầu tiên $b_j$, và dịch bỏ $j + 1$ bit đầu, đặt $U \leftarrow (.b_{j+1} \ldots b_t)_2$. (Giống như trong Thuật toán F, số lượng bit bị loại bỏ trung bình là $2$.)
- **S2.** [Chấp nhận ngay?] Nếu $U < \ln 2$, đặt $X \leftarrow \mu(j \ln 2 + U)$ và kết thúc thuật toán. (Lưu ý rằng $Q[1] = \ln 2$.)
- **S3.** [Cực tiểu hóa.] Tìm số nguyên nhỏ nhất $k \ge 2$ sao cho $U < Q[k]$. Sinh $k$ biến ngẫu nhiên phân phối đều mới $U_1$, $\ldots$, $U_k$ và đặt $V \leftarrow \min(U_1, \ldots, U_k)$.
- **S4.** [Trả kết quả.] Đặt $X \leftarrow \mu(j + V) \ln 2$. $\blacksquare$

Những cách khác để sinh các biến ngẫu nhiên mũ (chẳng hạn, dùng tỷ số của các biến phân phối đều như trong Thuật toán R) cũng có thể được sử dụng.

**E. Các phân phối liên tục khác.** Bây giờ chúng ta hãy điểm qua cách xử lý một số phân phối khác cũng xuất hiện khá thường xuyên trong thực tế.

1) *Phân phối gamma* (*The gamma distribution*) bậc $a > 0$ được định nghĩa bởi
$$
F(x) = \frac{1}{\Gamma(a)} \int_0^x t^{a-1} e^{-t}\,dt, \qquad x \ge 0. \tag{34}
$$

<!-- [Vol. 2 | Book Page 134 | PDF Page 146] -->
Khi $a = 1$, đây chính là phân phối mũ với kỳ vọng $1$; khi $a = \frac{1}{2}$, đó là phân phối của $\frac{1}{2}Z^2$, trong đó $Z$ có phân phối chuẩn (kỳ vọng $0$, phương sai $1$). Nếu $X$ và $Y$ là các biến ngẫu nhiên độc lập có phân phối gamma với bậc lần lượt là $a$ và $b$, thì $X + Y$ có phân phối gamma bậc $a + b$. Như vậy, chẳng hạn, tổng của $k$ biến ngẫu nhiên mũ độc lập có kỳ vọng $1$ sẽ tuân theo phân phối gamma bậc $k$. Nếu phương pháp lôgarit (32) đang được dùng để sinh các biến ngẫu nhiên mũ này, chúng ta chỉ cần tính một lôgarit duy nhất: $X \leftarrow -\ln(U_1 \ldots U_k)$, trong đó $U_1$, $\ldots$, $U_k$ là các biến ngẫu nhiên phân phối đều khác không. Kỹ thuật này xử lý được mọi bậc nguyên $a$; để hoàn thiện bức tranh, một phương pháp thích hợp cho $0 < a < 1$ xuất hiện trong bài tập 16.

Phương pháp lôgarit đơn giản trở nên quá chậm khi $a$ lớn, bởi nó đòi hỏi $\lfloor a \rfloor$ biến ngẫu nhiên phân phối đều. Hơn nữa, có nguy cơ đáng kể là tích $U_1 \ldots U_{\lfloor a \rfloor}$ sẽ gây ra tràn dưới (underflow) dấu phẩy động. Đối với $a$ lớn, thuật toán sau đây của J. H. Ahrens khá hiệu quả và dễ viết thông qua các chương trình con tiêu chuẩn. [Xem *Ann. Inst. Stat. Math.* **13** (1962), 231–237.]

**Thuật toán A** (*Phân phối gamma bậc $a > 1$*).

- **A1.** [Sinh ứng viên.] Đặt $Y \leftarrow \tan(\pi U)$, trong đó $U$ là một biến ngẫu nhiên phân phối đều, và đặt $X \leftarrow \sqrt{2a - 1}\,Y + a - 1$. (Thay cho $\tan(\pi U)$ chúng ta có thể dùng phương pháp tọa độ cực, tính tỷ số $V_2/V_1$ như ở bước P4 của Thuật toán P.)
- **A2.** [Chấp nhận?] Nếu $X \le 0$, quay lại A1. Ngược lại, sinh một biến ngẫu nhiên phân phối đều $V$, và quay lại A1 nếu $V > (1 + Y^2) \exp\bigl((a - 1) \ln(X/(a - 1)) - \sqrt{2a - 1}\,Y\bigr)$. Ngược lại, chấp nhận $X$. $\blacksquare$

Số lần trung bình bước A1 được thực hiện là $< 1.902$ khi $a \ge 3$.

Còn có một cách tiếp cận hấp dẫn khác cho $a$ lớn dựa trên sự kiện đáng chú ý là các biến ngẫu nhiên gamma xấp xỉ bằng $aX^3$, trong đó $X$ có phân phối chuẩn với kỳ vọng $1 - 1/(9a)$ và độ lệch chuẩn $1/\sqrt{9a}$; xem E. B. Wilson và M. M. Hilferty, *Proc. Nat. Acad. Sci.* **17** (1931), 684–688; G. Marsaglia, *Computers and Math.* **3** (1977), 321–325.\*

Để biết một thuật toán hơi phức tạp hơn nhưng nhanh hơn đáng kể, có khả năng sinh một biến ngẫu nhiên gamma trong thời gian chỉ bằng khoảng hai lần thời gian sinh một biến ngẫu nhiên chuẩn, hãy xem J. H. Ahrens và U. Dieter, *CACM* **25** (1982), 47–54. Bài báo này chứa một phần thảo luận rất bổ ích về các nguyên lý thiết kế được dùng để xây dựng thuật toán.

2) *Phân phối beta* (*The beta distribution*) với các tham số dương $a$ và $b$ được định nghĩa bởi
$$
F(x) = \frac{\Gamma(a + b)}{\Gamma(a)\,\Gamma(b)} \int_0^x t^{a-1} (1 - t)^{b-1}\,dt, \qquad 0 \le x \le 1. \tag{35}
$$
Gọi $X_1$ và $X_2$ là các biến ngẫu nhiên gamma độc lập có bậc lần lượt là $a$ và $b$, và đặt $X \leftarrow X_1/(X_1 + X_2)$. Một phương pháp khác, hữu ích khi $a$ và $b$ nhỏ, là đặt
$$
Y_1 \leftarrow U_1^{1/a} \qquad \text{và} \qquad Y_2 \leftarrow U_2^{1/b}
$$
lặp đi lặp lại cho tới khi $Y_1 + Y_2 \le 1$; khi đó $X \leftarrow Y_1/(Y_1 + Y_2)$. [Xem M. D. Jöhnk, *Metrika* **8** (1964), 5–15.] Một cách tiếp cận khác nữa, nếu $a$ và $b$ là các số nguyên không

> \* Đổi "$+(3a - 1)$" thành "$-(3a - 1)$" ở Bước 3 của thuật toán tại trang 323.

<!-- [Vol. 2 | Book Page 135 | PDF Page 147] -->
quá lớn, là đặt $X$ bằng số lớn thứ $b$ trong số $a + b - 1$ biến ngẫu nhiên phân phối đều độc lập (xem bài tập 9 ở đầu Chương 5). Xem thêm phương pháp trực tiếp hơn được mô tả bởi R. C. H. Cheng, *CACM* **21** (1978), 317–322.

3) *Phân phối khi-bình phương* (*The chi-square distribution*) với $\nu$ bậc tự do (Công thức 3.3.1–(22)) thu được bằng cách đặt $X \leftarrow 2Y$, trong đó $Y$ là một biến ngẫu nhiên có phân phối gamma bậc $\nu/2$.

4) *Phân phối F* (*The F-distribution* — phân phối tỷ số phương sai) với $\nu_1$ và $\nu_2$ bậc tự do được định nghĩa bởi
$$
F(x) = \frac{\nu_1^{\nu_1/2} \nu_2^{\nu_2/2}\,\Gamma((\nu_1 + \nu_2)/2)}{\Gamma(\nu_1/2)\,\Gamma(\nu_2/2)} \int_0^x t^{\nu_1/2 - 1} (\nu_2 + \nu_1 t)^{-\nu_1/2 - \nu_2/2}\,dt, \tag{36}
$$
với $x \ge 0$. Gọi $Y_1$ và $Y_2$ là hai biến độc lập có phân phối khi-bình phương với lần lượt $\nu_1$ và $\nu_2$ bậc tự do; đặt $X \leftarrow Y_1 \nu_2 / Y_2 \nu_1$. Hoặc đặt $X \leftarrow \nu_2 Y / \nu_1 (1 - Y)$, trong đó $Y$ là một biến ngẫu nhiên beta với các tham số $\nu_1/2$ và $\nu_2/2$.

5) *Phân phối t* (*The t-distribution*) với $\nu$ bậc tự do được định nghĩa bởi
$$
F(x) = \frac{\Gamma((\nu + 1)/2)}{\sqrt{\pi\nu}\,\Gamma(\nu/2)} \int_{-\infty}^x (1 + t^2/\nu)^{-(\nu+1)/2}\,dt. \tag{37}
$$
Gọi $Y_1$ là một biến ngẫu nhiên chuẩn (kỳ vọng $0$, phương sai $1$) và gọi $Y_2$ độc lập với $Y_1$, có phân phối khi-bình phương với $\nu$ bậc tự do; đặt $X \leftarrow Y_1 / \sqrt{Y_2/\nu}$. Một cách khác, khi $\nu > 2$, gọi $Y_1$ là một biến ngẫu nhiên chuẩn và gọi $Y_2$ độc lập có phân phối mũ với kỳ vọng $2/(\nu - 2)$; đặt $Z \leftarrow Y_1^2 / (\nu - 2)$ và bác bỏ $(Y_1, Y_2)$ nếu $e^{-Y_2 - Z} \ge 1 - Z$, ngược lại đặt
$$
X \leftarrow Y_1 / \sqrt{(1 - 2\nu)(1 - Z)}.
$$
Phương pháp sau này là của George Marsaglia, *Math. Comp.* **34** (1980), 235–236. [Xem thêm A. J. Kinderman, J. F. Monahan, và J. G. Ramage, *Math. Comp.* **31** (1977), 1009–1018.]

6) *Điểm ngẫu nhiên trên mặt cầu $n$ chiều bán kính một*. Gọi $X_1$, $X_2$, $\ldots$, $X_n$ là các biến ngẫu nhiên chuẩn độc lập (kỳ vọng $0$, phương sai $1$); điểm cần tìm trên mặt cầu đơn vị là
$$
(X_1/r, X_2/r, \ldots, X_n/r), \qquad \text{trong đó } r = \sqrt{X_1^2 + X_2^2 + \cdots + X_n^2}. \tag{38}
$$
Nếu các $X$ được tính bằng phương pháp tọa độ cực, Thuật toán P, thì mỗi lần chúng ta tính được hai giá trị $X$ độc lập, và ta có sẵn $X_1^2 + X_2^2 = -2 \ln S$ theo ký hiệu của thuật toán đó; điều này giúp tiết kiệm một chút thời gian cần thiết để tính $r$. Tính đúng đắn của (38) xuất phát từ sự kiện là hàm phân phối của điểm $(X_1, \ldots, X_n)$ có mật độ chỉ phụ thuộc vào khoảng cách từ nó tới gốc tọa độ, vì vậy khi được chiếu lên mặt cầu đơn vị nó sẽ có phân phối đều. Phương pháp này được gợi ý lần đầu tiên bởi G. W. Brown, trong *Modern Mathematics for the Engineer*, First series, do E. F. Beckenbach biên tập (New York: McGraw–Hill,

<!-- [Vol. 2 | Book Page 136 | PDF Page 148] -->
1956), 302. Để lấy một điểm ngẫu nhiên *bên trong* hình cầu $n$ chiều, R. P. Brent gợi ý lấy một điểm trên bề mặt rồi nhân nó với $U^{1/n}$.

Trong không gian ba chiều, ta có thể sử dụng một phương pháp đơn giản hơn đáng kể, bởi mỗi tọa độ riêng lẻ đều có phân phối đều giữa $-1$ và $1$: Tìm $V_1$, $V_2$, và $S$ bằng các bước P1–P3 của Thuật toán P; khi đó điểm ngẫu nhiên cần tìm trên bề mặt quả địa cầu là $(\alpha V_1, \alpha V_2, 2S - 1)$, trong đó $\alpha = 2\sqrt{1 - S}$. [Robert E. Knop, *CACM* **13** (1970), 326.]

**F. Các phân phối nhận giá trị nguyên quan trọng.** Một phân phối xác suất chỉ bao gồm các giá trị nguyên về cơ bản có thể được xử lý bằng những kỹ thuật mô tả ở đầu mục này; nhưng một số phân phối trong đó quan trọng trong thực tế đến mức xứng đáng được đề cập riêng tại đây.

1) *Phân phối hình học* (*The geometric distribution*). Nếu một sự kiện nào đó xảy ra với xác suất $p$, thì số phép thử độc lập $N$ cần thiết giữa các lần xuất hiện của sự kiện đó (hoặc cho tới khi sự kiện đó xảy ra lần đầu tiên) tuân theo phân phối hình học. Ta có $N = 1$ với xác suất $p$, $N = 2$ với xác suất $(1 - p)p$, $\ldots$, $N = n$ với xác suất $(1 - p)^{n-1}p$. Về cơ bản đây chính là tình huống mà chúng ta đã xét trong phép kiểm định khoảng trống (gap test) ở Mục 3.3.2; nó cũng liên hệ trực tiếp với số lần thực thi một số vòng lặp nhất định trong các thuật toán của mục này, như các bước P1–P3 của phương pháp tọa độ cực.

Một cách thuận tiện để sinh một biến có phân phối này là đặt
$$
N \leftarrow \lceil \ln U / \ln(1 - p) \rceil. \tag{39}
$$
Để kiểm tra công thức này, ta nhận thấy rằng $\lceil \ln U / \ln(1 - p) \rceil = n$ khi và chỉ khi $n - 1 < \ln U / \ln(1 - p) \le n$, tức là $(1 - p)^{n-1} > U \ge (1 - p)^n$, và điều này xảy ra với xác suất $(1 - p)^{n-1}p$ đúng như yêu cầu. Đại lượng $\ln U$ có thể tùy chọn được thay thế bằng $-Y$, trong đó $Y$ có phân phối mũ với kỳ vọng $1$.

Trường hợp đặc biệt $p = \frac{1}{2}$ khá đơn giản trên máy tính nhị phân, bởi công thức (39) rút gọn thành việc đặt $N \leftarrow \lceil -\lg U \rceil$; nghĩa là $N$ lớn hơn một đơn vị so với số lượng bit không đứng đầu trong biểu diễn nhị phân của $U$.

2) *Phân phối nhị thức $(t, p)$* (*The binomial distribution*). Nếu một sự kiện nào đó xảy ra với xác suất $p$, và nếu chúng ta tiến hành $t$ phép thử độc lập, thì tổng số lần xuất hiện $N$ sẽ bằng $n$ với xác suất $\binom{t}{n} p^n (1 - p)^{t-n}$. (Xem Mục 1.2.10.) Nói cách khác, nếu chúng ta sinh $U_1$, $\ldots$, $U_t$, chúng ta muốn đếm xem có bao nhiêu số trong đó $< p$. Khi $t$ nhỏ, chúng ta có thể thu được $N$ theo đúng cách này.

Khi $t$ lớn, chúng ta có thể sinh một biến ngẫu nhiên beta $X$ với các tham số nguyên $a$ và $b$ sao cho $a + b - 1 = t$; việc này về thực chất mang lại cho chúng ta phần tử lớn thứ $b$ trong số $t$ phần tử mà không cần bận tâm sinh ra các phần tử còn lại. Lúc này, nếu $X \ge p$, chúng ta đặt $N \leftarrow N_1$ trong đó $N_1$ có phân phối nhị thức $(a - 1, p/X)$, vì giá trị này cho ta biết có bao nhiêu số trong $a - 1$ số ngẫu nhiên thuộc phạm vi $[0\,..\,X)$ là $< p$; còn nếu $X < p$, chúng ta đặt $N \leftarrow a + N_1$ trong đó $N_1$ có phân phối nhị thức $\bigl(b - 1, (p - X)/(1 - X)\bigr)$, vì $N_1$ cho ta biết có bao nhiêu số trong $b - 1$ số ngẫu nhiên thuộc phạm vi $[X\,..\,1)$ là $< p$. Bằng cách chọn $a = 1 + \lfloor t/2 \rfloor$, tham số $t$ sẽ giảm xuống một kích thước vừa phải sau khoảng $\lg t$ bước rút gọn kiểu này. (Cách tiếp cận này là của J. H. Ahrens, người cũng đã gợi ý một phương án thay thế cho $t$ cỡ vừa; xem bài tập 27.)

<!-- [Vol. 2 | Book Page 137 | PDF Page 149] -->
3) *Phân phối Poisson* (*The Poisson distribution*) với kỳ vọng $\mu$. Phân phối Poisson có mối quan hệ với phân phối mũ giống như mối quan hệ giữa phân phối nhị thức với phân phối hình học: Nó biểu thị số lần xuất hiện, trên một đơn vị thời gian, của một sự kiện có thể xảy ra tại bất kỳ thời điểm nào. Chẳng hạn, số hạt alpha được phát ra bởi một chất phóng xạ trong một giây tuân theo phân phối Poisson.

Theo nguyên lý này, chúng ta có thể tạo ra một biến ngẫu nhiên Poisson $N$ bằng cách sinh các biến ngẫu nhiên mũ độc lập $X_1$, $X_2$, $\ldots$ có kỳ vọng $1/\mu$, dừng lại ngay khi $X_1 + \cdots + X_m \ge 1$; khi đó $N \leftarrow m - 1$. Xác suất để $X_1 + \cdots + X_m \ge 1$ chính là xác suất để một biến ngẫu nhiên gamma bậc $m$ có giá trị $\ge \mu$, và đại lượng này bằng $\int_\mu^\infty t^{m-1} e^{-t}\,dt / (m - 1)!$; do đó xác suất để $N = n$ là
$$
\frac{1}{n!} \int_\mu^\infty t^n e^{-t}\,dt - \frac{1}{(n - 1)!} \int_\mu^\infty t^{n-1} e^{-t}\,dt = e^{-\mu} \frac{\mu^n}{n!}, \qquad n \ge 0. \tag{40}
$$
Nếu chúng ta sinh các biến ngẫu nhiên mũ bằng phương pháp lôgarit, công thức trên bảo chúng ta dừng lại khi $-(\ln U_1 + \cdots + \ln U_m)/\mu \ge 1$. Rút gọn biểu thức này, ta thấy rằng biến ngẫu nhiên Poisson mong muốn có thể thu được bằng cách tính $e^{-\mu}$, chuyển nó sang biểu diễn dấu phẩy tĩnh, rồi sinh một hoặc nhiều biến ngẫu nhiên phân phối đều $U_1$, $U_2$, $\ldots$ cho tới khi tích của chúng thỏa mãn $U_1 \ldots U_m \le e^{-\mu}$, và cuối cùng đặt $N \leftarrow m - 1$. Trung bình cách này đòi hỏi sinh $\mu + 1$ biến ngẫu nhiên phân phối đều, nên đây là một cách tiếp cận rất hữu ích khi $\mu$ không quá lớn.

Khi $\mu$ lớn, chúng ta có thể thu được một phương pháp có độ phức tạp cỡ $\log \mu$ bằng cách vận dụng việc chúng ta đã biết cách xử lý phân phối gamma và phân phối nhị thức ở bậc lớn: Trước hết hãy sinh $X$ có phân phối gamma bậc $m = \lfloor \alpha\mu \rfloor$, trong đó $\alpha$ là một hằng số thích hợp. (Vì $X$ tương đương với $-\ln(U_1 \ldots U_m)$, về thực chất chúng ta đang đi tắt qua $m$ bước của phương pháp trước.) Nếu $X < \mu$, đặt $N \leftarrow m + N_1$, trong đó $N_1$ là một biến ngẫu nhiên Poisson có kỳ vọng $\mu - X$; còn nếu $X \ge \mu$, đặt $N \leftarrow N_1$, trong đó $N_1$ có phân phối nhị thức $(m - 1, \mu/X)$. Phương pháp này là của J. H. Ahrens và U. Dieter, mà các thực nghiệm của họ gợi ý rằng $\frac{7}{8}$ là một lựa chọn tốt cho $\alpha$.

Tính đúng đắn của phép rút gọn đã nêu khi $X \ge \mu$ là hệ quả của nguyên lý quan trọng sau đây: "Gọi $X_1$, $\ldots$, $X_m$ là các biến ngẫu nhiên mũ độc lập có cùng kỳ vọng; đặt $S_j = X_1 + \cdots + X_j$ và đặt $V_j = S_j / S_m$ với $1 \le j \le m$. Khi đó phân phối của $V_1$, $V_2$, $\ldots$, $V_{m-1}$ trùng với phân phối của $m - 1$ biến ngẫu nhiên phân phối đều độc lập đã được sắp xếp theo thứ tự tăng dần." Để thiết lập nguyên lý này một cách hình thức, chúng ta tính xác suất để $V_1 \le v_1$, $\ldots$, $V_{m-1} \le v_{m-1}$, khi biết giá trị $S_m = s$, với các giá trị tùy ý $0 \le v_1 \le \cdots \le v_{m-1} \le 1$: Gọi $f(v_1, v_2, \ldots, v_{m-1})$ là tích phân $(m - 1)$ lớp
$$
\begin{aligned}
\int_0^{v_1 s} \mu e^{-t_1/\mu}\,dt_1 \int_0^{v_2 s - t_1} &\mu e^{-t_2/\mu}\,dt_2 \ldots \\
&\times \int_0^{v_{m-1} s - t_1 - \cdots - t_{m-2}} \mu e^{-t_{m-1}/\mu}\,dt_{m-1} \cdot \mu e^{-(s - t_1 - \cdots - t_{m-1})/\mu};
\end{aligned}
$$
khi đó
$$
\frac{f(v_1, v_2, \ldots, v_{m-1})}{f(1, 1, \ldots, 1)} = \frac{\int_0^{v_1} du_1 \int_{u_1}^{v_2} du_2 \ldots \int_{u_{m-2}}^{v_{m-1}} du_{m-1}}{\int_0^1 du_1 \int_{u_1}^1 du_2 \ldots \int_{u_{m-2}}^1 du_{m-1}},
$$

<!-- [Vol. 2 | Book Page 138 | PDF Page 150] -->
bằng cách thực hiện phép đổi biến $t_1 = su_1$, $t_1 + t_2 = su_2$, $\ldots$, $t_1 + \cdots + t_{m-1} = su_{m-1}$. Tỷ số ở vế phải chính là xác suất tương ứng để các biến ngẫu nhiên phân phối đều $U_1$, $\ldots$, $U_{m-1}$ thỏa mãn $U_1 \le v_1$, $\ldots$, $U_{m-1} \le v_{m-1}$, với điều kiện chúng đồng thời thỏa mãn $U_1 \le \cdots \le U_{m-1}$.

Một kỹ thuật hiệu quả hơn nhưng hơi phức tạp hơn cho các biến ngẫu nhiên nhị thức và Poisson được phác thảo trong bài tập 22.

**G. Tài liệu đọc thêm.** Bản chụp bức thư của von Neumann đề ngày 21 tháng 5 năm 1947, trong đó phương pháp bác bỏ lần đầu tiên bước ra ánh sáng, xuất hiện trong *Stanislaw Ulam 1909–1984*, một ấn phẩm đặc biệt của tạp chí *Los Alamos Science* (Los Alamos National Lab., 1987), 135–136. Cuốn sách *Non-Uniform Random Variate Generation* của L. Devroye (Springer, 1986) thảo luận thêm rất nhiều thuật toán để sinh các biến ngẫu nhiên có phân phối không đều, kèm theo sự xem xét kỹ lưỡng về tính hiệu quả của từng kỹ thuật trên các máy tính điển hình.

W. Hörmann và G. Derflinger [*ACM Trans. Math. Software* **19** (1993), 489–495] đã chỉ ra rằng việc sử dụng phương pháp bác bỏ kết hợp với các bộ sinh đồng dư tuyến tính có hệ số nhân nhỏ $a \approx \sqrt{m}$ có thể rất nguy hiểm.

Từ góc độ lý thuyết, rất thú vị khi xem xét những cách *tối ưu* để sinh các biến ngẫu nhiên có phân phối cho trước, theo nghĩa là phương pháp đó tạo ra kết quả mong muốn từ số lượng bit ngẫu nhiên ít nhất có thể. Để tìm hiểu những bước khởi đầu của một lý thuyết giải quyết các câu hỏi như vậy, hãy xem D. E. Knuth và A. C. Yao, *Algorithms and Complexity*, do J. F. Traub biên tập (New York: Academic Press, 1976), 357–428.

Bài tập 16 được khuyến nghị như một bài ôn tập cho nhiều kỹ thuật trong mục này.

### BÀI TẬP

**1.** $[10]$ Nếu $\alpha$ và $\beta$ là các số thực với $\alpha < \beta$, bạn sẽ làm thế nào để sinh một số thực ngẫu nhiên phân phối đều giữa $\alpha$ và $\beta$?

**2.** $[M16]$ Giả sử rằng $mU$ là một số nguyên ngẫu nhiên giữa $0$ và $m - 1$, hỏi xác suất *chính xác* để $\lfloor kU \rfloor = r$, nếu $0 \le r < k$, là bao nhiêu? Hãy so sánh giá trị này với xác suất mong muốn $1/k$.

**► 3.** $[14]$ Hãy thảo luận việc coi $U$ như một số nguyên rồi *chia* cho $k$ để lấy một số nguyên ngẫu nhiên giữa $0$ và $k - 1$, thay vì nhân như đã gợi ý trong bài. Khi đó (1) sẽ được đổi thành
$$
\texttt{ENTA 0;}\quad \texttt{LDX U;}\quad \texttt{DIV K,}
$$
với kết quả xuất hiện trong thanh ghi X. Đây có phải là một phương pháp tốt không?

**4.** $[M20]$ Hãy chứng minh hai hệ thức trong (8).

**► 5.** $[21]$ Hãy đề xuất một cách hiệu quả để tính một biến ngẫu nhiên có phân phối $F(x) = px + qx^2 + rx^3$, trong đó $p \ge 0$, $q \ge 0$, $r \ge 0$, và $p + q + r = 1$.

**6.** $[HM21]$ Một đại lượng $X$ được tính bằng phương pháp sau:
- **Bước 1.** Sinh hai biến ngẫu nhiên phân phối đều độc lập $U$ và $V$.
- **Bước 2.** Nếu $U^2 + V^2 \ge 1$, quay lại bước 1; ngược lại đặt $X \leftarrow U$.

<!-- [Vol. 2 | Book Page 139 | PDF Page 151] -->
Hỏi hàm phân phối của $X$ là gì? Bước 1 sẽ được thực hiện bao nhiêu lần? (Hãy cho biết kỳ vọng và độ lệch chuẩn.)

**► 7.** $[20]$ (A. J. Walker.) Giả sử chúng ta có một đống khối lập phương thuộc $k$ màu khác nhau, cụ thể là $n_j$ khối có màu $C_j$ với $1 \le j \le k$, và chúng ta cũng có $k$ chiếc hộp $\{B_1, \ldots, B_k\}$ mà mỗi hộp có thể chứa đúng $n$ khối lập phương. Hơn nữa $n_1 + \cdots + n_k = kn$, nên các khối lập phương sẽ vừa khít trong các hộp. Hãy chứng minh (một cách kiến thiết) rằng luôn có cách xếp các khối lập phương vào các hộp sao cho mỗi hộp chứa tối đa hai màu khối lập phương khác nhau; thực tế, có cách làm sao cho bất cứ khi nào hộp $B_j$ chứa hai màu, thì một trong hai màu đó chính là $C_j$. Hãy chỉ ra cách sử dụng nguyên lý này để tính các bảng $P$ và $Y$ cần dùng trong (3), khi biết một phân phối xác suất $(p_1, \ldots, p_k)$.

**8.** $[M15]$ Hãy chỉ ra rằng thao tác (3) có thể được đổi thành
$$
\text{nếu}\quad U < P_K \quad\text{thì}\quad X \leftarrow x_{K+1} \quad\text{ngược lại}\quad X \leftarrow Y_K
$$
(tức là sử dụng giá trị ban đầu của $U$ thay vì $V$) nếu điều này thuận tiện hơn, bằng cách sửa đổi thích hợp $P_0$, $P_1$, $\ldots$, $P_{k-1}$.

**9.** $[HM10]$ Tại sao đường cong $f(x)$ của Hình 9 lại lõm xuống dưới khi $x < 1$, và lõm lên trên (lồi) khi $x > 1$?

**► 10.** $[HM24]$ Hãy giải thích cách tính các hằng số phụ $P_j$, $Q_j$, $Y_j$, $Z_j$, $S_j$, $D_j$, $E_j$ sao cho Thuật toán M trả về kết quả có phân phối đúng.

**► 11.** $[HM27]$ Hãy chứng minh rằng các bước M7–M8 của Thuật toán M sinh một biến ngẫu nhiên có phân phối phần đuôi thích hợp của phân phối chuẩn; nói cách khác, xác suất để $X \le x$ phải bằng đúng
$$
\left. \int_3^x e^{-t^2/2}\,dt \middle/ \int_3^\infty e^{-t^2/2}\,dt, \right. \qquad x \ge 3.
$$
[*Gợi ý:* Hãy chỉ ra rằng đó là một trường hợp đặc biệt của phương pháp bác bỏ, với $g(t) = Ct e^{-t^2/2}$ với hằng số $C$ nào đó.]

**12.** $[HM23]$ (R. P. Brent.) Hãy chứng minh rằng các số $a_j$ được định nghĩa trong (23) thỏa mãn hệ thức
$$
a_j^2 - a_{j-1}^2 < 2 \ln 2 \qquad \text{với mọi } j \ge 1.
$$
[*Gợi ý:* Nếu $f(x) = e^{x^2/2} \int_x^\infty e^{-t^2/2}\,dt$, hãy chỉ ra rằng $f(x) < f(y)$ với $0 \le x < y$.]

**13.** $[HM25]$ Cho một tập hợp gồm $n$ biến ngẫu nhiên chuẩn độc lập, $X_1$, $X_2$, $\ldots$, $X_n$, có kỳ vọng $0$ và phương sai $1$, hãy chỉ ra cách tìm các hằng số $b_j$ và $a_{ij}$, $1 \le j \le i \le n$, sao cho nếu
$$
Y_1 = b_1 + a_{11} X_1, \quad Y_2 = b_2 + a_{21} X_1 + a_{22} X_2, \quad \ldots, \quad Y_n = b_n + a_{n1} X_1 + \cdots + a_{nn} X_n,
$$
thì $Y_1$, $Y_2$, $\ldots$, $Y_n$ là các biến phụ thuộc có phân phối chuẩn, $Y_j$ có kỳ vọng $\mu_j$, và các biến $Y$ có ma trận hiệp phương sai cho trước $(c_{ij})$. (Hiệp phương sai, $c_{ij}$, của $Y_i$ và $Y_j$ được định nghĩa là giá trị trung bình của $(Y_i - \mu_i)(Y_j - \mu_j)$. Đặc biệt, $c_{jj}$ là phương sai của $Y_j$, tức bình phương độ lệch chuẩn của nó. Không phải mọi ma trận $(c_{ij})$ đều có thể là ma trận hiệp phương sai, và tất nhiên cách dựng của bạn chỉ cần hoạt động mỗi khi tồn tại nghiệm cho các điều kiện đã cho.)

**14.** $[M21]$ Nếu $X$ là một biến ngẫu nhiên có phân phối liên tục $F(x)$, và nếu $c$ là một hằng số (có thể âm), thì phân phối của $cX$ là gì?

**15.** $[HM21]$ Nếu $X_1$ và $X_2$ là các biến ngẫu nhiên độc lập có phân phối tương ứng là $F_1(x)$ và $F_2(x)$, và có các hàm mật độ $f_1(x) = F_1'(x)$, $f_2(x) = F_2'(x)$, thì hàm phân phối và hàm mật độ của đại lượng $X_1 + X_2$ là gì?

<!-- [Vol. 2 | Book Page 140 | PDF Page 152] -->

**► 16.** $[HM22]$ (J. H. Ahrens.) Hãy phát triển một thuật toán cho các biến ngẫu nhiên gamma bậc $a$ khi $0 < a \le 1$, sử dụng phương pháp bác bỏ với $c g(t) = t^{a-1}/\Gamma(a)$ khi $0 < t < 1$, và với $c g(t) = e^{-t}/\Gamma(a)$ khi $t \ge 1$.

**► 17.** $[M24]$ *Hàm phân phối* $F(x)$ của phân phối hình học với xác suất $p$ là gì? *Hàm sinh* $G(z)$ là gì? Kỳ vọng và độ lệch chuẩn của phân phối này bằng bao nhiêu?

**18.** $[M24]$ Hãy đề xuất một phương pháp để tính một số nguyên ngẫu nhiên $N$ sao cho $N$ nhận giá trị $n$ với xác suất $np^2(1 - p)^{n-1}$, $n \ge 0$. (Trường hợp được quan tâm đặc biệt là khi $p$ khá nhỏ.)

**19.** $[22]$ *Phân phối nhị thức âm* $(t, p)$ nhận các giá trị nguyên $N = n$ với xác suất $\binom{t-1+n}{n} p^t (1 - p)^n$. (Không giống như phân phối nhị thức thông thường, $t$ không nhất thiết phải là số nguyên, bởi đại lượng này luôn không âm với mọi $n$ bất cứ khi nào $t > 0$.) Tổng quát hóa bài tập 18, hãy giải thích cách sinh các số nguyên $N$ tuân theo phân phối này khi $t$ là một số nguyên dương nhỏ. Bạn sẽ đề xuất phương pháp nào nếu $t = p = \frac{1}{2}$?

**20.** $[M20]$ Gọi $A$ là diện tích của miền tô đậm trong Hình 13, và gọi $R$ là diện tích của hình chữ nhật bao quanh. Gọi $I$ là diện tích của miền bên trong được nhận diện bởi bước R2, và gọi $E$ là diện tích nằm giữa miền bên ngoài bị bác bỏ ở bước R3 và hình chữ nhật bao ngoài. Hãy xác định số lần mỗi bước của Thuật toán R được thực hiện, cho từng biến thể trong bốn biến thể của nó như trong (25), theo $A$, $R$, $I$, và $E$.

**21.** $[HM29]$ Hãy suy ra các công thức tính các đại lượng $A$, $R$, $I$, và $E$ được định nghĩa trong bài tập 20. (Đối với $I$ và đặc biệt là $E$, bạn có thể muốn sử dụng một hệ thống đại số máy tính tương tác.) Hãy chỉ ra rằng $c = e^{1/4}$ là hằng số tốt nhất có thể ở bước R2 cho các phép kiểm tra có dạng "$X^2 \le 4(1 + \ln c) - 4cU$."

**22.** $[HM40]$ Liệu có thể thu được phân phối Poisson chính xác cho $\mu$ lớn bằng cách sinh một biến ngẫu nhiên chuẩn thích hợp, chuyển đổi nó thành số nguyên theo một cách thuận tiện nào đó, và áp dụng một phép hiệu chỉnh (có thể phức tạp) trong một tỷ lệ phần trăm nhỏ thời gian hay không?

**23.** $[HM23]$ (J. von Neumann.) Hai cách sau đây để sinh một đại lượng ngẫu nhiên $X$ có tương đương với nhau không (tức là đại lượng $X$ có cùng phân phối hay không)?
- **Phương pháp 1:** Đặt $X \leftarrow \sin((\pi/2)U)$, trong đó $U$ có phân phối đều.
- **Phương pháp 2:** Sinh hai biến ngẫu nhiên phân phối đều, $U$ và $V$; nếu $U^2 + V^2 \ge 1$, lặp lại cho tới khi $U^2 + V^2 < 1$. Sau đó đặt $X \leftarrow |U^2 - V^2|/(U^2 + V^2)$.

**24.** $[HM40]$ (S. Ulam, J. von Neumann.) Gọi $V_0$ là một số thực được chọn ngẫu nhiên giữa $0$ và $1$, và định nghĩa dãy $\langle V_n \rangle$ theo quy tắc $V_{n+1} = 4V_n(1 - V_n)$. Nếu phép tính này được thực hiện với độ chính xác tuyệt đối, kết quả sẽ là một dãy có phân phối $\sin^2 \pi U$, trong đó $U$ có phân phối đều, nghĩa là có hàm phân phối $F(x) = \int_0^x dx / \sqrt{2\pi x(1 - x)}$. Bởi lẽ nếu ta viết $V_n = \sin^2 \pi U_n$, ta tìm được $U_{n+1} = (2U_n) \bmod 1$; và do sự kiện là hầu hết các số thực đều có khai triển nhị phân ngẫu nhiên (xem Mục 3.5), dãy $U_n$ này có phân phối đều (equidistributed). Nhưng nếu việc tính $V_n$ chỉ được thực hiện với độ chính xác hữu hạn, lập luận trên sẽ đổ vỡ bởi chẳng bao lâu sau chúng ta chỉ còn làm việc với nhiễu sinh ra từ sai số làm tròn. [Xem *Collected Works* **5** của von Neumann, 768–770.]

Hãy phân tích dãy $\langle V_n \rangle$ được định nghĩa trong đoạn trên khi chỉ có độ chính xác hữu hạn, cả bằng thực nghiệm (với nhiều lựa chọn $V_0$ khác nhau) lẫn bằng lý thuyết. Liệu dãy này có phân phối giống với phân phối kỳ vọng hay không?

**25.** $[M25]$ Gọi $X_1$, $X_2$, $\ldots$, $X_5$ là các từ máy nhị phân mà mỗi bit của chúng nhận giá trị $0$ hoặc $1$ một cách độc lập với xác suất $\frac{1}{2}$. Hỏi xác suất để một vị trí bit cho trước của $X_1 \lor \bigl(X_2 \land (X_3 \lor (X_4 \land X_5))\bigr)$ chứa bit $1$ là bao nhiêu? Hãy tổng quát hóa.

<!-- [Vol. 2 | Book Page 141 | PDF Page 153] -->

**26.** $[M18]$ Gọi $N_1$ và $N_2$ là hai biến ngẫu nhiên Poisson độc lập có kỳ vọng $\mu_1$ và $\mu_2$, trong đó $\mu_1 > \mu_2 \ge 0$. Hãy chứng minh hoặc bác bỏ: (a) $N_1 + N_2$ có phân phối Poisson với kỳ vọng $\mu_1 + \mu_2$. (b) $N_1 - N_2$ có phân phối Poisson với kỳ vọng $\mu_1 - \mu_2$.

**27.** $[22]$ (J. H. Ahrens.) Trên hầu hết các máy tính nhị phân đều có một cách hiệu quả để đếm số lượng bit $1$ trong một từ máy nhị phân (xem Mục 7.1). Do đó có một cách rất đẹp để thu được phân phối nhị thức $(t, p)$ khi $p = \frac{1}{2}$, chỉ đơn giản bằng cách sinh $t$ bit ngẫu nhiên rồi đếm số lượng bit $1$.

Hãy thiết kế một thuật toán tạo ra phân phối nhị thức $(t, p)$ cho $p$ *tùy ý*, chỉ sử dụng một chương trình con cho trường hợp đặc biệt $p = \frac{1}{2}$ làm nguồn dữ liệu ngẫu nhiên. [*Gợi ý:* Hãy mô phỏng một quá trình trong đó trước tiên nhìn vào các bit có trọng số lớn nhất của $t$ biến ngẫu nhiên phân phối đều, sau đó nhìn vào bit thứ hai của những biến mà bit đầu chưa đủ để quyết định xem giá trị của chúng có $< p$ hay không, v.v.]

**28.** $[HM35]$ (R. P. Brent.) Hãy phát triển một phương pháp để sinh một điểm ngẫu nhiên trên bề mặt của hình elipxôit xác định bởi $\sum a_k x_k^2 = 1$, trong đó $a_1 \ge \cdots \ge a_n > 0$.

**29.** $[M20]$ (J. L. Bentley và J. B. Saxe.) Hãy tìm một cách đơn giản để sinh $n$ số $X_1$, $\ldots$, $X_n$ phân phối đều giữa $0$ và $1$ ngoại trừ việc chúng đã được sắp xếp theo thứ tự: $X_1 \le \cdots \le X_n$. Thuật toán của bạn chỉ được phép tốn $O(n)$ bước.

**30.** $[M30]$ Hãy giải thích cách sinh một tập hợp các điểm ngẫu nhiên $(X_j, Y_j)$ sao cho, nếu $R$ là bất kỳ hình chữ nhật nào có diện tích $\alpha$ nằm trong hình vuông đơn vị, thì số lượng điểm $(X_j, Y_j)$ nằm trong $R$ sẽ tuân theo phân phối Poisson với kỳ vọng $\alpha\mu$.

**31.** $[HM39]$ (*Sinh trực tiếp các biến ngẫu nhiên chuẩn.*)
- **a)** Hãy chứng minh rằng nếu $a_1^2 + \cdots + a_k^2 = 1$ và nếu $X_1$, $\ldots$, $X_k$ là các biến ngẫu nhiên chuẩn độc lập có kỳ vọng $0$ và phương sai $1$, thì $a_1 X_1 + \cdots + a_k X_k$ là một biến ngẫu nhiên chuẩn có kỳ vọng $0$ và phương sai $1$.
- **b)** Kết quả của câu (a) gợi ý rằng chúng ta có thể sinh các biến ngẫu nhiên chuẩn mới từ những biến cũ, giống hệt như cách chúng ta thu được các biến ngẫu nhiên phân phối đều mới từ những biến cũ. Chẳng hạn, chúng ta có thể dùng ý tưởng của 3.2.2–(7), nhưng với một hệ thức truy hồi như
$$
X_n = (X_{n-24} + X_{n-55})/\sqrt{2} \qquad \text{hoặc} \qquad X_n = \tfrac{3}{5} X_{n-24} + \tfrac{4}{5} X_{n-55},
$$
sau khi một tập hợp các biến ngẫu nhiên chuẩn $X_0$, $\ldots$, $X_{54}$ đã được tính ban đầu. Hãy giải thích tại sao đây *không* phải là một ý tưởng hay.
- **c)** Tuy nhiên, hãy chỉ ra rằng *có* một cách thích hợp để sinh nhanh các biến ngẫu nhiên chuẩn từ các biến ngẫu nhiên chuẩn khác, bằng cách sử dụng một sự tinh chỉnh của ý tưởng trong câu (a) và (b). [*Gợi ý:* Nếu $X$ và $Y$ là các biến ngẫu nhiên chuẩn độc lập, thì $X' = X \cos \theta + Y \sin \theta$ và $Y' = -X \sin \theta + Y \cos \theta$ cũng vậy, với mọi góc $\theta$.]

**32.** $[HM30]$ (C. S. Wallace.) Gọi $X$ và $Y$ là các biến ngẫu nhiên mũ độc lập có kỳ vọng $1$. Hãy chỉ ra rằng $X'$ và $Y'$ cũng là các biến ngẫu nhiên mũ độc lập có kỳ vọng $1$, nếu chúng ta thu được chúng từ $X$ và $Y$ theo bất kỳ cách nào sau đây:
- **a)** Với $0 < \lambda < 1$ cho trước,
$$
X' = (1 - \lambda)X - \lambda Y + (X + Y)[(1 - \lambda)X < \lambda Y], \qquad Y' = X + Y - X'.
$$
- **b)** $(X', Y') = \begin{cases} (2X, Y - X), & \text{nếu } X \le Y; \\ (2Y, X - Y), & \text{nếu } X > Y. \end{cases}$
- **c)** Nếu $X = (\ldots x_2 x_1 x_0 . x_{-1} x_{-2} x_{-3} \ldots)_2$ và $Y = (\ldots y_2 y_1 y_0 . y_{-1} y_{-2} y_{-3} \ldots)_2$ trong biểu diễn nhị phân, thì $X'$ và $Y'$ nhận các giá trị "trộn bài" ("shuffled")
$$
X' = (\ldots x_2 y_1 x_0 . y_{-1} x_{-2} y_{-3} \ldots)_2, \qquad Y' = (\ldots y_2 x_1 y_0 . x_{-1} y_{-2} x_{-3} \ldots)_2.
$$

<!-- [Vol. 2 | Book Page 142 | PDF Page 154] -->

**33.** $[20]$ Các Thuật toán P, M, F, và R sinh các biến ngẫu nhiên chuẩn bằng cách tiêu thụ một số lượng không biết trước các biến ngẫu nhiên phân phối đều $U_1, U_2, \ldots\,$. Làm thế nào để có thể sửa đổi chúng sao cho đầu ra chỉ là một hàm của đúng một biến $U$ duy nhất?
