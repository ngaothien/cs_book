<!-- [Vol. 2 | Book Page 319 | PDF Page 331] -->

# 4.4. CHUYỂN ĐỔI CƠ SỐ

NẾU TỔ TIÊN CHÚNG TA phát minh ra số học bằng cách đếm trên hai nắm tay hoặc tám ngón tay (không kể ngón cái), thay vì mười "ngón" (*digits*), thì chúng ta sẽ chẳng bao giờ phải bận tâm tới việc viết các thủ tục chuyển đổi nhị phân–thập phân. (Và có lẽ chúng ta cũng chẳng bao giờ học được nhiều đến thế về các hệ thống số.) Trong mục này, chúng ta sẽ thảo luận việc chuyển đổi các số từ ký hiệu theo vị trí với một cơ số này sang ký hiệu theo vị trí với một cơ số khác; dĩ nhiên, quá trình này quan trọng nhất trên các máy tính nhị phân khi chuyển đổi dữ liệu đầu vào thập phân sang dạng nhị phân, và chuyển đổi các kết quả nhị phân sang dạng thập phân.

**A. Bốn phương pháp cơ bản.** Chuyển đổi nhị phân–thập phân là một trong những thao tác phụ thuộc vào máy tính nhiều nhất trong tất cả các thao tác, bởi vì các nhà thiết kế máy tính liên tục phát minh ra những cách khác nhau để hỗ trợ nó trong phần cứng. Do đó, chúng ta sẽ chỉ thảo luận những nguyên lý tổng quát có liên quan, từ đó người lập trình có thể lựa chọn các quy trình phù hợp nhất với máy tính của mình.

Chúng ta sẽ giả sử rằng chỉ có các số không âm tham gia vào quá trình chuyển đổi, vì việc xử lý dấu có thể được tính đến một cách dễ dàng.

Giả sử rằng chúng ta đang chuyển đổi từ cơ số $b$ sang cơ số $B$. (Các tổng quát hóa cho cơ số hỗn hợp được xem xét trong bài tập 1 và bài tập 2.) Hầu hết các thủ tục chuyển đổi cơ số đều dựa trên phép nhân và phép chia, sử dụng một trong bốn phương pháp dưới đây. Hai phương pháp đầu áp dụng cho các số nguyên (dấu phẩy cơ số nằm ở bên phải), và hai phương pháp còn lại áp dụng cho các phân số (dấu phẩy cơ số nằm ở bên trái). Thường không thể biểu diễn *chính xác* một phân số cơ số $b$ hữu hạn $(0.u_{-1}u_{-2}\dots u_{-m})_b$ thành một phân số cơ số $B$ hữu hạn $(0.U_{-1}U_{-2}\dots U_{-M})_B$. Chẳng hạn, phân số $\frac{1}{10}$ có biểu diễn nhị phân vô hạn là $(0.0001100110011\dots)_2$. Vì vậy, đôi khi cần đến các phương pháp làm tròn kết quả tới $M$ chữ số.

**Phương pháp 1a** (Chia cho $B$ sử dụng số học cơ số $b$). Cho trước một số nguyên $u$, chúng ta có thể thu được biểu diễn cơ số $B$ của nó là $(\dots U_2 U_1 U_0)_B$ như sau:

$$
U_0 = u \bmod B, \qquad U_1 = \lfloor u/B \rfloor \bmod B, \qquad U_2 = \bigl\lfloor\lfloor u/B \rfloor / B\bigr\rfloor \bmod B, \qquad \dots,
$$

dừng lại khi $\bigl\lfloor\dots\lfloor\lfloor u/B \rfloor / B\rfloor\dots / B\bigr\rfloor = 0$.

**Phương pháp 1b** (Nhân với $b$ sử dụng số học cơ số $B$). Nếu $u$ có biểu diễn cơ số $b$ là $(u_m \dots u_1 u_0)_b$, chúng ta có thể sử dụng số học cơ số $B$ để tính giá trị đa thức $u_m b^m + \dots + u_1 b + u_0 = u$ dưới dạng

$$
\bigl((\dots(u_m b + u_{m-1})\,b + \dots)\,b + u_1\bigr)\,b + u_0.
$$

**Phương pháp 2a** (Nhân với $B$ sử dụng số học cơ số $b$). Cho trước một số phân số $u$, chúng ta có thể thu được các chữ số trong biểu diễn cơ số $B$ của nó là $(.U_{-1}U_{-2}\dots)_B$ như sau:

$$
U_{-1} = \lfloor uB \rfloor, \qquad U_{-2} = \lfloor\{uB\}B\rfloor, \qquad U_{-3} = \bigl\lfloor\{\{uB\}B\}B\bigr\rfloor, \qquad \dots,
$$

trong đó $\{x\}$ biểu thị $x \bmod 1 = x - \lfloor x \rfloor$. Nếu muốn làm tròn kết quả tới $M$ chữ số, việc tính toán có thể dừng lại sau khi $U_{-M}$ đã được tính xong,

<!-- [Vol. 2 | Book Page 320 | PDF Page 332] -->

và $U_{-M}$ cần được tăng thêm một đơn vị nếu $\{\dots\{\{uB\}B\}\dots B\}$ lớn hơn $\frac{1}{2}$. (Tuy nhiên, xin lưu ý rằng điều này có thể làm cho số nhớ lan truyền, và những số nhớ này phải được cộng gộp vào kết quả bằng cách sử dụng số học cơ số $B$. Sẽ đơn giản hơn nếu cộng hằng số $\frac{1}{2}B^{-M}$ vào số ban đầu $u$ trước khi bắt đầu tính toán, nhưng điều này có thể dẫn đến kết quả không chính xác khi $\frac{1}{2}B^{-M}$ không thể biểu diễn chính xác thành một số cơ số $b$ bên trong máy tính. Lưu ý thêm rằng kết quả có thể làm tròn lên thành $(1.00\dots 0)_B$, nếu $b^m \ge 2B^M$.)

Bài tập 3 chỉ ra cách mở rộng phương pháp này sao cho $M$ *thay đổi được*, vừa đủ lớn để biểu diễn số ban đầu tới một độ chính xác được chỉ định. Trong trường hợp này, vấn đề lan truyền số nhớ không xảy ra.

**Phương pháp 2b** (Chia cho $b$ sử dụng số học cơ số $B$). Nếu $u$ có biểu diễn cơ số $b$ là $(0.u_{-1}u_{-2}\dots u_{-m})_b$, chúng ta có thể sử dụng số học cơ số $B$ để tính giá trị $u_{-1}b^{-1} + u_{-2}b^{-2} + \dots + u_{-m}b^{-m}$ dưới dạng

$$
\bigl((\dots(u_{-m}/b + u_{1-m})/b + \dots + u_{-2})/b + u_{-1}\bigr)/b.
$$

Cần chú ý kiểm soát các sai số có thể xảy ra do việc cắt cụt hoặc làm tròn trong phép chia cho $b$; những sai số này thường không đáng kể, nhưng không phải lúc nào cũng vậy.

Tóm lại, các Phương pháp 1a, 1b, 2a, và 2b cung cấp cho chúng ta hai cách để chuyển đổi số nguyên và hai cách để chuyển đổi phân số; và chắc chắn ta có thể chuyển đổi qua lại giữa số nguyên và phân số bằng cách nhân hoặc chia cho một lũy thừa thích hợp của $b$ hoặc $B$. Do đó, có ít nhất bốn phương pháp để lựa chọn khi thực hiện chuyển đổi cơ số.

**B. Chuyển đổi độ chính xác đơn.** Để minh họa bốn phương pháp này, chúng ta hãy giả sử rằng `MIX` là một máy tính nhị phân, và giả sử rằng chúng ta muốn chuyển đổi một số nguyên nhị phân không âm $u$ sang một số nguyên thập phân. Như vậy $b = 2$ và $B = 10$. Phương pháp 1a có thể được lập trình như sau:

$$
\begin{array}{rll@{\qquad}l}
& \mathtt{ENT1} & \mathtt{0} & \text{Đặt } j \leftarrow 0. \\
& \mathtt{LDX} & \mathtt{U} & \\
& \mathtt{ENTA} & \mathtt{0} & \text{Đặt } \mathrm{rAX} \leftarrow u. \\
\mathtt{1H} & \mathtt{DIV} & \mathtt{=10=} & (\mathrm{rA}, \mathrm{rX}) \leftarrow (\lfloor\mathrm{rAX}/10\rfloor,\, \mathrm{rAX} \bmod 10). \\
& \mathtt{STX} & \mathtt{ANSWER,1} & U_j \leftarrow \mathrm{rX}. \\
& \mathtt{INC1} & \mathtt{1} & j \leftarrow j + 1. \\
& \mathtt{SRAX} & \mathtt{5} & \mathrm{rAX} \leftarrow \mathrm{rA}. \\
& \mathtt{JXP} & \mathtt{1B} & \text{Lặp lại cho đến khi kết quả bằng không.}\quad \blacksquare
\end{array}
\tag{1}
$$

Đoạn mã này đòi hỏi $18M + 4$ chu kỳ để thu được $M$ chữ số.

Phương pháp 1a sử dụng phép chia cho $10$; Phương pháp 2a sử dụng *phép nhân* với $10$, vì vậy nó có thể nhanh hơn một chút. Nhưng để sử dụng Phương pháp 2a, chúng ta phải làm việc với các phân số, và điều này dẫn đến một tình huống thú vị. Gọi $w$ là kích thước từ nhớ của máy tính, và giả sử rằng $u < 10^n < w$. Chỉ với một phép chia duy nhất, chúng ta có thể tìm được $q$ và $r$, trong đó

$$
wu = 10^n q + r, \qquad 0 \le r < 10^n.
\tag{2}
$$

<!-- [Vol. 2 | Book Page 321 | PDF Page 333] -->

Bây giờ nếu chúng ta áp dụng Phương pháp 2a cho phân số $(q + 1)/w$, chúng ta sẽ thu được các chữ số của $u$ từ trái sang phải, sau $n$ bước, bởi vì

$$
\left\lfloor 10^n \frac{q + 1}{w} \right\rfloor = \left\lfloor u + \frac{10^n - r}{w} \right\rfloor = u.
\tag{3}
$$

(Ý tưởng này là của P. A. Samet, *Software Practice & Experience* **1** (1971), 93–96.)

Dưới đây là chương trình `MIX` tương ứng:

$$
\begin{array}{rll@{\qquad}l}
& \mathtt{JOV} & \mathtt{OFLO} & \text{Đảm bảo rằng cờ tràn đã tắt.} \\
& \mathtt{LDA} & \mathtt{U} & \\
& \mathtt{LDX} & \mathtt{=10}^n\mathtt{=} & \mathrm{rAX} \leftarrow wu + 10^n. \\
& \mathtt{DIV} & \mathtt{=10}^n\mathtt{=} & \mathrm{rA} \leftarrow q + 1,\ \mathrm{rX} \leftarrow r. \\
& \mathtt{JOV} & \mathtt{ERROR} & \text{Nhảy nếu } u \ge 10^n. \\
& \mathtt{ENT1} & n\mathtt{-1} & \text{Đặt } j \leftarrow n - 1. \\
\mathtt{2H} & \mathtt{MUL} & \mathtt{=10=} & \text{Bây giờ hình dung dấu phẩy cơ số ở bên trái, } \mathrm{rA} = x. \\
& \mathtt{STA} & \mathtt{ANSWER,1} & \text{Đặt } U_j \leftarrow \lfloor 10x \rfloor. \\
& \mathtt{SLAX} & \mathtt{5} & x \leftarrow \{10x\}. \\
& \mathtt{DEC1} & \mathtt{1} & j \leftarrow j - 1. \\
& \mathtt{J1NN} & \mathtt{2B} & \text{Lặp lại với } n > j \ge 0.\quad \blacksquare
\end{array}
\tag{4}
$$

Thủ tục hơi dài hơn này đòi hỏi $16n + 19$ chu kỳ, vì vậy nó nhanh hơn chương trình (1) một chút nếu $n = M \ge 8$; khi có mặt các chữ số không ở đầu, (1) sẽ nhanh hơn.

Chương trình (4) ở dạng hiện tại không thể dùng để chuyển đổi các số nguyên $u \ge 10^m$ khi $10^m < w < 10^{m+1}$, vì chúng ta sẽ cần lấy $n = m + 1$. Trong trường hợp này, chúng ta có thể thu được chữ số đầu tiên của $u$ bằng cách tính $\lfloor u/10^m \rfloor$; sau đó $u \bmod 10^m$ có thể được chuyển đổi như trên với $n = m$.

Việc các chữ số kết quả được tìm ra từ trái sang phải có thể là một lợi thế trong một số ứng dụng (chẳng hạn, khi gõ kết quả ra từng chữ số một). Như vậy chúng ta thấy rằng một phương pháp phân số có thể được sử dụng để chuyển đổi các số nguyên, mặc dù việc sử dụng phép chia không chính xác khiến cho một chút phân tích số là cần thiết.

Chúng ta có thể tránh phép chia cho $10$ trong Phương pháp 1a nếu thực hiện hai phép nhân để thay thế. Phương án thay thế này có thể rất quan trọng, bởi vì việc chuyển đổi cơ số thường được thực hiện bởi các máy tính "vệ tinh" vốn không có khả năng chia tích hợp sẵn. Nếu chúng ta chọn $x$ là một xấp xỉ của $\frac{1}{10}$, sao cho

$$
\frac{1}{10} < x < \frac{1}{10} + \frac{1}{w},
$$

thì dễ dàng chứng minh được (xem bài tập 7) rằng $\lfloor ux \rfloor = \lfloor u/10 \rfloor$ hoặc $\lfloor u/10 \rfloor + 1$, miễn là $0 \le u < w$. Do đó, nếu tính $u - 10\lfloor ux \rfloor$, chúng ta sẽ có thể xác định được giá trị của $\lfloor u/10 \rfloor$:

$$
\lfloor u/10 \rfloor = \lfloor ux \rfloor - \bigl[u < 10\lfloor ux \rfloor\bigr].
\tag{5}
$$

Đồng thời chúng ta cũng sẽ xác định được $u \bmod 10$. Một chương trình `MIX` dùng để chuyển đổi bằng (5) xuất hiện trong bài tập 8; nó đòi hỏi khoảng $33$ chu kỳ cho mỗi chữ số.

<!-- [Vol. 2 | Book Page 322 | PDF Page 334] -->

Nếu máy tính không có cả phép chia lẫn phép nhân trong tập lệnh tích hợp sẵn của nó, chúng ta vẫn có thể sử dụng Phương pháp 1a để chuyển đổi bằng cách dịch bit và cộng một cách khéo léo, như được giải thích trong bài tập 9.

Một cách khác để chuyển đổi từ nhị phân sang thập phân là sử dụng Phương pháp 1b, nhưng để làm điều này chúng ta cần mô phỏng phép nhân đôi trong một hệ thống số *thập phân*. Cách tiếp cận này nhìn chung phù hợp nhất để đưa vào phần cứng máy tính; tuy nhiên, hoàn toàn có thể lập trình quá trình nhân đôi cho các số thập phân bằng cách sử dụng phép cộng nhị phân, phép dịch nhị phân, và phép trích xuất hoặc che mặt nạ nhị phân (phép `AND` theo từng bit) như được hiển thị trong Bảng 1, do Peter L. Montgomery đề xuất.

**Bảng 1**
NHÂN ĐÔI MỘT SỐ THẬP PHÂN MÃ HÓA NHỊ PHÂN (BCD)

| Thao tác | Dạng tổng quát | Ví dụ |
|:---|:---:|:---|
| 1. Số cho trước | $u_{11}\,u_{10}\,u_9\,u_8\ u_7\,u_6\,u_5\,u_4\ u_3\,u_2\,u_1\,u_0$ | $0011\,0110\,1001 = 3\,6\,9$ |
| 2. Cộng 3 vào mỗi chữ số | $v_{11}\,v_{10}\,v_9\,v_8\ v_7\,v_6\,v_5\,v_4\ v_3\,v_2\,v_1\,v_0$ | $0110\,1001\,1100$ |
| 3. Trích xuất mỗi bit cao | $v_{11}\ 0\ 0\ 0\ v_7\ 0\ 0\ 0\ v_3\ 0\ 0\ 0$ | $0000\,1000\,1000$ |
| 4. Dịch phải 2 và trừ đi | $0\ v_{11}\,v_{11}\,0\ 0\ v_7\,v_7\,0\ 0\ v_3\,v_3\,0$ | $0000\,0110\,0110$ |
| 5. Cộng số ban đầu | $w_{11}w_{10}w_9w_8\,w_7w_6w_5w_4\,w_3w_2w_1w_0$ | $0011\,1100\,1111$ |
| 6. Cộng số ban đầu | $x_{12}\,x_{11}\,x_{10}\,x_9\,x_8\ x_7\,x_6\,x_5\,x_4\ x_3\,x_2\,x_1\,x_0$ | $0\,0111\,0011\,1000 = 7\,3\,8$ |

Phương pháp này biến đổi từng chữ số riêng lẻ $d$ thành $2d$ khi $0 \le d \le 4$, và thành $6 + 2d = (2d - 10) + 2^4$ khi $5 \le d \le 9$; và đó chính xác là những gì cần thiết để nhân đôi các số thập phân được mã hóa với $4$ bit cho mỗi chữ số.

Một ý tưởng liên quan khác là lưu một bảng các lũy thừa của hai ở dạng thập phân, rồi cộng các lũy thừa thích hợp lại với nhau bằng cách mô phỏng phép cộng thập phân. Một khảo sát về các kỹ thuật thao tác bit xuất hiện trong Mục 7.1.

Cuối cùng, ngay cả Phương pháp 2b cũng có thể được dùng để chuyển đổi các số nguyên nhị phân sang các số nguyên thập phân. Chúng ta có thể tìm $q$ như trong (2), và sau đó mô phỏng phép chia thập phân của $q + 1$ cho $w$, sử dụng một quá trình "chia đôi" (bài tập 10) tương tự như quá trình nhân đôi vừa mô tả, chỉ giữ lại $n$ chữ số đầu tiên ở bên phải dấu phẩy cơ số trong kết quả. Trong tình huống này, Phương pháp 2b dường như không mang lại ưu điểm gì hơn so với ba phương pháp đã thảo luận, nhưng chúng ta đã xác nhận nhận xét đưa ra trước đó rằng có ít nhất bốn phương pháp khác biệt nhau để chuyển đổi các số nguyên từ cơ số này sang cơ số khác.

Bây giờ chúng ta hãy xét việc chuyển đổi từ thập phân sang nhị phân (sao cho $b = 10$, $B = 2$). Phương pháp 1a mô phỏng phép chia thập phân cho $2$; điều này khả thi (xem bài tập 10), nhưng nó chủ yếu phù hợp để tích hợp vào phần cứng thay vì viết chương trình.

Phương pháp 1b là phương pháp thực tế nhất để chuyển đổi thập phân sang nhị phân trong đại đa số các trường hợp. Đoạn mã `MIX` dưới đây giả sử rằng có

<!-- [Vol. 2 | Book Page 323 | PDF Page 335] -->

ít nhất hai chữ số trong số $(u_m \dots u_1 u_0)_{10}$ đang được chuyển đổi, và $10^{m+1} < w$ để hiện tượng tràn số không thành vấn đề:

$$
\begin{array}{rll@{\qquad}l}
& \mathtt{ENT1} & \mathtt{M-1} & \text{Đặt } j \leftarrow m - 1. \\
& \mathtt{LDA} & \mathtt{INPUT+M} & \text{Đặt } U \leftarrow u_m. \\
\mathtt{1H} & \mathtt{MUL} & \mathtt{=10=} & \\
& \mathtt{SLAX} & \mathtt{5} & \\
& \mathtt{ADD} & \mathtt{INPUT,1} & U \leftarrow 10U + u_j. \\
& \mathtt{DEC1} & \mathtt{1} & \\
& \mathtt{J1NN} & \mathtt{1B} & \text{Lặp lại với } m > j \ge 0.\quad \blacksquare
\end{array}
\tag{6}
$$

Phép nhân với $10$ có thể được thay thế bằng phép dịch và cộng.

Một phương pháp khéo léo hơn và có lẽ nhanh hơn, chỉ sử dụng khoảng $\lg m$ phép nhân, trích xuất và cộng thay vì $m - 1$ phép nhân và cộng, được mô tả trong bài tập 19.

Đối với việc chuyển đổi các phân số thập phân $(0.u_{-1}u_{-2}\dots u_{-m})_{10}$ sang dạng nhị phân, chúng ta có thể sử dụng Phương pháp 2b; hoặc phổ biến hơn, trước hết chúng ta có thể chuyển đổi số nguyên $(u_{-1}u_{-2}\dots u_{-m})_{10}$ bằng Phương pháp 1b rồi sau đó chia cho $10^m$.

**C. Tính toán bằng tay.** Đôi khi những người lập trình máy tính cần phải chuyển đổi các số bằng tay, và vì đây là một chủ đề vẫn chưa được dạy ở các trường tiểu học, nên có lẽ đáng để xem xét sơ qua tại đây. Có những phương pháp giấy-bút rất đơn giản để chuyển đổi qua lại giữa ký hiệu thập phân và ký hiệu bát phân (cơ số 8), và những phương pháp này rất dễ học, vì vậy chúng xứng đáng được biết đến rộng rãi hơn.

**Chuyển đổi số nguyên bát phân sang thập phân.** Phép chuyển đổi đơn giản nhất là từ bát phân sang thập phân; kỹ thuật này dường như được công bố lần đầu tiên bởi Walter Soden, *Math. Comp.* **7** (1953), 273–274. Để thực hiện chuyển đổi, hãy viết số bát phân đã cho ra giấy; sau đó ở bước thứ $k$, nhân đôi $k$ chữ số đầu tiên bằng số học thập phân, rồi lấy $k + 1$ chữ số đầu tiên trừ đi kết quả này bằng số học thập phân. Quá trình kết thúc sau $m$ bước nếu số đã cho có $m + 1$ chữ số. Một mẹo tốt là chèn thêm một dấu chấm cơ số để chỉ rõ những chữ số nào đang được nhân đôi, như minh họa trong ví dụ dưới đây, nhằm ngăn ngừa những nhầm lẫn đáng tiếc.

**Ví dụ 1.** Chuyển đổi $(5325121)_8$ sang thập phân.

$$
\begin{array}{r@{}r@{}r@{}r@{}r@{}r@{}r@{}r}
& 5. & 3\phantom{.} & 2\phantom{.} & 5\phantom{.} & 1\phantom{.} & 2\phantom{.} & 1 \\
-\; & 1\phantom{.} & 0\phantom{.} & & & & & \\ \cline{2-3}
& 4\phantom{.} & 3. & 2\phantom{.} & 5\phantom{.} & 1\phantom{.} & 2\phantom{.} & 1 \\
-\; & & 8\phantom{.} & 6\phantom{.} & & & & \\ \cline{2-4}
& 3\phantom{.} & 4\phantom{.} & 6. & 5\phantom{.} & 1\phantom{.} & 2\phantom{.} & 1 \\
-\; & & 6\phantom{.} & 9\phantom{.} & 2\phantom{.} & & & \\ \cline{2-5}
& 2\phantom{.} & 7\phantom{.} & 7\phantom{.} & 3. & 1\phantom{.} & 2\phantom{.} & 1 \\
-\; & & 5\phantom{.} & 5\phantom{.} & 4\phantom{.} & 6\phantom{.} & & \\ \cline{2-6}
& 2\phantom{.} & 2\phantom{.} & 1\phantom{.} & 8\phantom{.} & 5. & 2\phantom{.} & 1 \\
-\; & & 4\phantom{.} & 4\phantom{.} & 3\phantom{.} & 7\phantom{.} & 0\phantom{.} & \\ \cline{2-7}
& 1\phantom{.} & 7\phantom{.} & 7\phantom{.} & 4\phantom{.} & 8\phantom{.} & 2. & 1 \\
-\; & & 3\phantom{.} & 5\phantom{.} & 4\phantom{.} & 9\phantom{.} & 6\phantom{.} & 4 \\ \cline{2-8}
& 1\phantom{.} & 4\phantom{.} & 1\phantom{.} & 9\phantom{.} & 8\phantom{.} & 5\phantom{.} & 7
\end{array}
\qquad\qquad \textit{Đáp số: } (1419857)_{10}.
$$

<!-- [Vol. 2 | Book Page 324 | PDF Page 336] -->

Một phép kiểm tra khá tốt cho các tính toán có thể thực hiện bằng cách "loại bỏ các số chín" (*casting out nines*): Tổng các chữ số của số thập phân phải đồng dư theo môđun $9$ với tổng đan dấu (cộng và trừ xen kẽ) các chữ số của số bát phân, trong đó chữ số tận cùng bên phải của số bát phân mang dấu cộng. Trong ví dụ trên, ta có $1 + 4 + 1 + 9 + 8 + 5 + 7 = 35$, và $1 - 2 + 1 - 5 + 2 - 3 + 5 = -1$; hiệu của chúng là $36$ (một bội của $9$). Nếu phép thử này thất bại, có thể áp dụng nó cho $k + 1$ chữ số đầu tiên sau bước thứ $k$, và có thể khoanh vùng lỗi bằng quy trình "tìm kiếm nhị phân"; nói cách khác, chúng ta có thể định vị lỗi bằng cách trước tiên kiểm tra kết quả ở chính giữa, rồi áp dụng cùng quy trình đó trên nửa đầu hoặc nửa sau của phép tính, tùy thuộc vào việc kết quả ở giữa là sai hay đúng.

Quá trình "loại bỏ các số chín" chỉ đáng tin cậy khoảng $89$ phần trăm, bởi vì có một phần chín cơ hội là hai số nguyên *ngẫu nhiên* sẽ hơn kém nhau một bội của chín. Một phép kiểm tra còn tốt hơn nữa là chuyển đổi đáp số ngược trở lại hệ bát phân bằng phương pháp ngược, mà chúng ta sẽ xem xét ngay bây giờ.

**Chuyển đổi số nguyên thập phân sang bát phân.** Một quy trình tương tự có thể được dùng cho phép chuyển đổi ngược lại: Viết số thập phân đã cho ra giấy; sau đó ở bước thứ $k$, nhân đôi $k$ chữ số đầu tiên bằng số học *bát phân*, và *cộng* kết quả này vào $k + 1$ chữ số đầu tiên bằng số học *bát phân*. Quá trình kết thúc sau $m$ bước nếu số đã cho có $m + 1$ chữ số.

**Ví dụ 2.** Chuyển đổi $(1419857)_{10}$ sang bát phân.

$$
\begin{array}{r@{}r@{}r@{}r@{}r@{}r@{}r@{}r}
& 1. & 4\phantom{.} & 1\phantom{.} & 9\phantom{.} & 8\phantom{.} & 5\phantom{.} & 7 \\
+\; & & 2\phantom{.} & & & & & \\ \cline{2-3}
& 1\phantom{.} & 6. & 1\phantom{.} & 9\phantom{.} & 8\phantom{.} & 5\phantom{.} & 7 \\
+\; & & 3\phantom{.} & 4\phantom{.} & & & & \\ \cline{2-4}
& 2\phantom{.} & 1\phantom{.} & 5. & 9\phantom{.} & 8\phantom{.} & 5\phantom{.} & 7 \\
+\; & & 4\phantom{.} & 3\phantom{.} & 2\phantom{.} & & & \\ \cline{2-5}
& 2\phantom{.} & 6\phantom{.} & 1\phantom{.} & 3. & 8\phantom{.} & 5\phantom{.} & 7 \\
+\; & & 5\phantom{.} & 4\phantom{.} & 2\phantom{.} & 6\phantom{.} & & \\ \cline{2-6}
& 3\phantom{.} & 3\phantom{.} & 5\phantom{.} & 6\phantom{.} & 6. & 5\phantom{.} & 7 \\
+\; & & 6\phantom{.} & 7\phantom{.} & 3\phantom{.} & 5\phantom{.} & 4\phantom{.} & \\ \cline{2-7}
& 4\phantom{.} & 2\phantom{.} & 5\phantom{.} & 2\phantom{.} & 4\phantom{.} & 1. & 7 \\
+\; & 1\phantom{.} & 0\phantom{.} & 5\phantom{.} & 2\phantom{.} & 5\phantom{.} & 0\phantom{.} & 2 \\ \cline{2-8}
& 5\phantom{.} & 3\phantom{.} & 2\phantom{.} & 5\phantom{.} & 1\phantom{.} & 2\phantom{.} & 1
\end{array}
\qquad\qquad \textit{Đáp số: } (5325121)_8.
$$

(Hãy chú ý rằng các chữ số không thuộc hệ bát phân là $8$ và $9$ vẫn tham gia vào phép tính bát phân này.) Đáp số có thể được kiểm tra như đã thảo luận ở trên. Phương pháp này được công bố bởi Charles P. Rozier, *IEEE Trans.* **CE-11** (1962), 708–709.

Hai quy trình vừa nêu về bản chất chính là Phương pháp 1b của các quy trình chuyển đổi cơ số tổng quát. Nhân đôi rồi trừ đi trong ký hiệu thập phân cũng giống như nhân với $10 - 2 = 8$; nhân đôi rồi cộng vào trong ký hiệu bát phân cũng giống như nhân với $8 + 2 = 10$. Có một phương pháp tương tự để chuyển đổi giữa hệ thập lục phân (cơ số 16) và hệ thập phân, nhưng nó khó hơn một chút vì bao hàm phép nhân với $6$ thay vì nhân với $2$.

<!-- [Vol. 2 | Book Page 325 | PDF Page 337] -->

Để nhớ rõ hai phương pháp này mà không bị nhầm lẫn, không khó để ghi nhớ rằng chúng ta phải trừ khi đi từ bát phân sang thập phân, bởi vì biểu diễn thập phân của một số trông nhỏ hơn; tương tự, chúng ta phải cộng khi đi từ thập phân sang bát phân. Các phép tính được thực hiện bằng cách sử dụng cơ số của *đáp số*, chứ không phải cơ số của số đã cho, bằng không chúng ta sẽ chẳng thể thu được đáp số mong muốn.

**Chuyển đổi phân số.** Chưa có phương pháp thủ công nào nhanh tương đương được biết đến để chuyển đổi các phân số. Cách tốt nhất dường như là Phương pháp 2a, kết hợp nhân đôi và cộng hoặc trừ để đơn giản hóa các phép nhân với $10$ hoặc với $8$. Trong trường hợp này, chúng ta đảo ngược tiêu chuẩn cộng-trừ: cộng khi chuyển đổi sang thập phân và trừ khi chuyển đổi sang bát phân; chúng ta cũng sử dụng cơ số của số đầu vào đã cho, *chứ không phải* cơ số của đáp số, trong phép tính này (xem Ví dụ 3 và Ví dụ 4). Quá trình này khó gấp khoảng hai lần so với phương pháp mà chúng ta đã dùng cho các số nguyên.

**Ví dụ 3.** Chuyển đổi $(.14159)_{10}$ sang bát phân.

$$
\begin{array}{r@{}r@{}r@{}r@{}r@{}r@{}r@{}r@{}r@{}r@{}r@{}l}
& .1 & 4 & 1 & 5 & 9 & & & & & & \\
& & 2 & 8 & 3 & 1 & 8 & - & & & & \\ \cline{2-7}
& 1.1 & 3 & 2 & 7 & 2 & & & & & & \\
& & & 2 & 6 & 5 & 4 & 4 & - & & & \\ \cline{2-8}
& & 1.0 & 6 & 1 & 7 & 6 & & & & & \\
& & & & 1 & 2 & 3 & 5 & 2 & - & & \\ \cline{3-9}
& & & 0.4 & 9 & 4 & 0 & 8 & & & & \\
& & & & & 9 & 8 & 8 & 1 & 6 & - & \\ \cline{4-10}
& & & & 3.9 & 5 & 2 & 4 & 6 & & & \\
& & & & & 1 & 9 & 0 & 5 & 2 & 8 & - \\ \cline{5-11}
& & & & & 7.6 & 2 & 1 & 1 & 2 & & \\
& & & & & & 1 & 2 & 4 & 2 & 2 & 4 - \\ \cline{6-12}
& & & & & & 4.9 & 6 & 8 & 9 & 6 &
\end{array}
\qquad \textit{Đáp số: } (.110374\dots)_8.
$$

**Ví dụ 4.** Chuyển đổi $(.110374)_8$ sang thập phân.

$$
\begin{array}{r@{}r@{}r@{}r@{}r@{}r@{}r@{}r@{}r@{}r@{}r@{}l}
& .1 & 1 & 0 & 3 & 7 & 4 & & & & & \\
& & 2 & 2 & 0 & 7 & 7 & 0 & + & & & \\ \cline{2-8}
& 1.3 & 2 & 4 & 7 & 3 & 0 & & & & & \\
& & & 6 & 5 & 1 & 6 & 6 & 0 & + & & \\ \cline{2-9}
& & 4.1 & 2 & 1 & 1 & 6 & 0 & & & & \\
& & & & 2 & 4 & 2 & 3 & 4 & 0 & + & \\ \cline{3-10}
& & & 1.4 & 5 & 4 & 1 & 4 & 0 & & & \\
& & & & 1 & 1 & 3 & 0 & 3 & 0 & 0 & + \\ \cline{4-11}
& & & & 5.6 & 7 & 1 & 7 & 0 & 0 & & \\
& & & & & 1 & 5 & 6 & 3 & 6 & 0 & 0 + \\ \cline{5-12}
& & & & & 8.5 & 0 & 2 & 6 & 0 & 0 & \\
& & & & & & 1 & 2 & 0 & 5 & 4 & 0\ 0 + \\ \cline{6-12}
& & & & & & 6.2 & 3 & 3 & 4 & 0 & 0
\end{array}
\qquad \textit{Đáp số: } (.141586\dots)_{10}.
$$

<!-- [Vol. 2 | Book Page 326 | PDF Page 338] -->

**D. Chuyển đổi dấu phẩy động.** Khi cần chuyển đổi các giá trị dấu phẩy động, cần phải xử lý đồng thời cả phần số mũ lẫn phần định trị (phần phân số), bởi vì việc chuyển đổi số mũ sẽ ảnh hưởng tới phần định trị. Cho trước số $f \cdot 2^e$ cần chuyển đổi sang thập phân, chúng ta có thể biểu diễn $2^e$ dưới dạng $F \cdot 10^E$ (thông thường nhờ các bảng phụ trợ), rồi sau đó chuyển đổi $Ff$ sang thập phân. Một cách khác là chúng ta có thể nhân $e$ với $\log_{10} 2$ và làm tròn kết quả này tới số nguyên gần nhất $E$; sau đó chia $f \cdot 2^e$ cho $10^E$ và chuyển đổi kết quả. Ngược lại, cho trước số $F \cdot 10^E$ cần chuyển đổi sang nhị phân, chúng ta có thể chuyển đổi $F$ rồi nhân nó với số dấu phẩy động $10^E$ (cũng bằng cách sử dụng các bảng phụ trợ). Các kỹ thuật hiển nhiên có thể được dùng để giảm kích thước tối đa của các bảng phụ trợ bằng cách sử dụng một vài phép nhân và/hoặc phép chia, mặc dù điều này có thể khiến sai số làm tròn lan truyền. Bài tập 17 xem xét việc cực tiểu hóa sai số.

**E. Chuyển đổi độ chính xác bội.** Khi chuyển đổi những con số cực kỳ dài, thuận tiện nhất là bắt đầu bằng cách chuyển đổi từng khối chữ số có thể xử lý được bằng các kỹ thuật độ chính xác đơn, rồi sau đó kết hợp các khối này lại bằng cách sử dụng những kỹ thuật độ chính xác bội đơn giản. Chẳng hạn, giả sử rằng $10^n$ là lũy thừa cao nhất của $10$ nhỏ hơn kích thước từ nhớ máy tính. Khi đó:

- **a)** Để chuyển đổi một *số nguyên* độ chính xác bội từ nhị phân sang thập phân, hãy chia nó liên tiếp cho $10^n$ (như vậy là chuyển đổi từ nhị phân sang cơ số $10^n$ bằng Phương pháp 1a). Các phép toán độ chính xác đơn sẽ cho ra $n$ chữ số thập phân ứng với mỗi hàng của biểu diễn cơ số $10^n$.
- **b)** Để chuyển đổi một *phân số* độ chính xác bội từ nhị phân sang thập phân, hãy tiến hành tương tự bằng cách nhân với $10^n$ (tức là sử dụng Phương pháp 2a với $B = 10^n$).
- **c)** Để chuyển đổi một số nguyên độ chính xác bội từ thập phân sang nhị phân, trước hết hãy chuyển đổi từng khối $n$ chữ số; sau đó sử dụng Phương pháp 1b để chuyển đổi từ cơ số $10^n$ sang nhị phân.
- **d)** Để chuyển đổi một phân số độ chính xác bội từ thập phân sang nhị phân, trước hết hãy chuyển đổi sang cơ số $10^n$ như trong (c), rồi sau đó sử dụng Phương pháp 2b.

**F. Lịch sử và Tài liệu tham khảo.** Các kỹ thuật chuyển đổi cơ số đã ngầm khởi nguồn từ những bài toán cổ xưa liên quan đến cân đo đong đếm và tiền tệ, nơi thường xuyên có sự tham gia của các hệ cơ số hỗn hợp. Các bảng phụ trợ thường được lập sẵn để giúp mọi người thực hiện việc chuyển đổi. Trong suốt thế kỷ mười bảy, khi các phân số lục thập phân (cơ số 60) dần bị thay thế bởi các phân số thập phân, người ta cần phải chuyển đổi qua lại giữa hai hệ thống để sử dụng các cuốn sách bảng thiên văn hiện có; một phương pháp có hệ thống nhằm biến đổi các phân số từ cơ số $60$ sang cơ số $10$ và ngược lại đã được đưa ra trong ấn bản năm 1667 của cuốn *Clavis Mathematicæ* của William Oughtred, Chương 6, Mục 18. (Tài liệu này chưa có mặt trong ấn bản gốc năm 1631 của cuốn sách của Oughtred.) Các quy tắc chuyển đổi thực ra đã được al-Kāshī xứ Samarkand đưa ra từ trước trong cuốn *Chìa khóa Số học* (*Key to Arithmetic*, 1427) của ông, nơi các Phương pháp 1a, 1b, và 2a được giải thích rất rõ ràng [*Istoriko-Mat. Issled.* **7** (1954), 126–135], nhưng công trình của ông không được biết đến ở châu Âu. Nhà toán học người Mỹ thế kỷ 18 Hugh Jones đã dùng hai từ "octavation" (bát phân hóa) và "decimation" (thập phân hóa) để mô tả các phép chuyển đổi bát phân/thập phân, nhưng các phương pháp của ông không sắc sảo được như thuật ngữ của ông. A. M. Legendre [*Théorie des Nombres* (Paris: 1798), 229] đã nhận xét

<!-- [Vol. 2 | Book Page 327 | PDF Page 339] -->

rằng các số nguyên dương có thể được chuyển đổi thuận tiện sang dạng nhị phân nếu chia chúng liên tiếp cho $64$.

Năm 1946, H. H. Goldstine và J. von Neumann đã dành sự quan tâm đặc biệt cho việc chuyển đổi cơ số trong chuyên khảo kinh điển của họ, *Planning and Coding Problems for an Electronic Computing Instrument*, bởi vì lúc đó cần phải biện minh cho việc sử dụng số học nhị phân; xem John von Neumann, *Collected Works* **5** (New York: Macmillan, 1963), 127–142. Một cuộc thảo luận sớm khác về chuyển đổi cơ số trên máy tính nhị phân được công bố bởi F. Koons và S. Lubkin, *Math. Comp.* **3** (1949), 427–431, những người đã đề xuất một phương pháp khá lạ thường. Cuộc thảo luận đầu tiên về chuyển đổi dấu phẩy động được đưa ra muộn hơn một chút bởi F. L. Bauer và K. Samelson [*Zeit. für angewandte Math. und Physik* **4** (1953), 312–316].

Các bài báo sau đây, tương tự, cũng có giá trị lịch sử: Một bài ghi chú của G. T. Lake [*CACM* **5** (1962), 468–469] đã đề cập tới một số kỹ thuật phần cứng cho việc chuyển đổi và đưa ra những ví dụ rõ ràng. A. H. Stroud và D. Secrest [*Comp. J.* **6** (1963), 62–66] đã thảo luận việc chuyển đổi các số dấu phẩy động độ chính xác bội. Việc chuyển đổi các số dấu phẩy động *chưa chuẩn hóa* (*unnormalized*), bảo toàn độ "có nghĩa" hàm chứa trong biểu diễn, đã được thảo luận bởi H. Kanner [*JACM* **12** (1965), 242–246] và bởi N. Metropolis cùng R. L. Ashenhurst [*Math. Comp.* **19** (1965), 435–441]. Xem thêm K. Sikdar, *Sankhyā* **B30** (1968), 315–334, và các tài liệu tham khảo được trích dẫn trong bài báo của ông.

Các chương trình con chi tiết cho việc nhập và xuất có định dạng đối với các số nguyên và số dấu phẩy động trong ngôn ngữ lập trình C đã được P. J. Plauger đưa ra trong cuốn *The Standard C Library* (Prentice–Hall, 1992), 301–331.

## BÀI TẬP

**► 1.** $[25]$ Hãy tổng quát hóa Phương pháp 1b sao cho nó hoạt động với các ký hiệu cơ số hỗn hợp tùy ý, chuyển đổi

$$
a_m b_{m-1}\dots b_1 b_0 + \dots + a_1 b_0 + a_0 \quad \text{thành} \quad A_M B_{M-1}\dots B_1 B_0 + \dots + A_1 B_0 + A_0,
$$

trong đó $0 \le a_j < b_j$ và $0 \le A_J < B_J$ với $0 \le j < m$ và $0 \le J < M$.

Hãy đưa ra một ví dụ cho sự tổng quát hóa của bạn bằng cách chuyển đổi thủ công "3 ngày, 9 giờ, 12 phút, và 37 giây" sang tấn dài (*long tons*), tạ Anh (*hundredweights*), yến Anh (*stones*), bảng Anh (*pounds*), và lạng Anh (*ounces*). (Quy ước một giây bằng một ounce. Hệ thống đo khối lượng của Anh có $\text{1 stone} = \text{14 pounds}$, $\text{1 hundredweight} = \text{8 stone}$, $\text{1 long ton} = \text{20 hundredweight}$.) Nói cách khác, đặt $b_0 = 60$, $b_1 = 60$, $b_2 = 24$, $m = 3$, $B_0 = 16$, $B_1 = 14$, $B_2 = 8$, $B_3 = 20$, $M = 4$; bài toán đặt ra là tìm $A_4, \dots, A_0$ trong các phạm vi thích hợp sao cho $3b_2 b_1 b_0 + 9b_1 b_0 + 12b_0 + 37 = A_4 B_3 B_2 B_1 B_0 + A_3 B_2 B_1 B_0 + A_2 B_1 B_0 + A_1 B_0 + A_0$, sử dụng một phương pháp có hệ thống tổng quát hóa Phương pháp 1b. (Mọi phép tính số học đều phải được thực hiện trong hệ cơ số hỗn hợp.)

**2.** $[25]$ Hãy tổng quát hóa Phương pháp 1a sao cho nó hoạt động với các ký hiệu cơ số hỗn hợp, giống như trong bài tập 1, và đưa ra một ví dụ cho sự tổng quát hóa của bạn bằng cách giải thủ công cùng bài toán chuyển đổi đã nêu trong bài tập 1.

**► 3.** $[25]$ (D. Taranto.) Khi các phân số được chuyển đổi, không có cách hiển nhiên nào để quyết định xem nên đưa ra bao nhiêu chữ số trong đáp số. Hãy thiết kế một sự tổng quát hóa đơn giản của Phương pháp 2a sao cho, khi cho trước hai phân số cơ số $b$ dương $u$ và $\epsilon$ nằm giữa $0$ và $1$, nó chuyển đổi $u$ thành một giá trị tương đương cơ số $B$ đã làm tròn là $U$ có vừa đủ $M$ chữ số ở bên phải dấu phẩy cơ số

<!-- [Vol. 2 | Book Page 328 | PDF Page 340] -->

để đảm bảo rằng $|U - u| < \epsilon$. (Đặc biệt, nếu $u$ là một bội của $b^{-m}$ và $\epsilon = b^{-m}/2$, giá trị của $U$ sẽ có vừa đủ số chữ số sao cho $u$ có thể được tính lại chính xác khi biết $U$ và $m$. Lưu ý rằng $M$ có thể bằng không; chẳng hạn, nếu $\epsilon \le \frac{1}{2}$ và $u > 1 - \epsilon$, đáp số đúng là $U = 1$.)

**4.** $[M21]$ (a) Hãy chứng minh rằng mọi số thực có biểu diễn *nhị phân* hữu hạn thì cũng có biểu diễn *thập phân* hữu hạn. (b) Hãy tìm một điều kiện đơn giản trên hai số nguyên dương $b$ và $B$ sao cho điều kiện đó thỏa mãn khi và chỉ khi mọi số thực có biểu diễn cơ số $b$ hữu hạn đều có biểu diễn cơ số $B$ hữu hạn.

**5.** $[M20]$ Hãy chứng minh rằng chương trình (4) vẫn hoạt động đúng nếu lệnh "`LDX =10^n=`" được thay bằng "`LDX =c=`" với một số hằng số $c$ khác.

**6.** $[30]$ Hãy thảo luận việc sử dụng các Phương pháp 1a, 1b, 2a, và 2b khi $b$ hoặc $B$ bằng $-2$.

**7.** $[M18]$ Cho biết $0 < \alpha \le x \le \alpha + 1/w$ và $0 \le u \le w$, trong đó $u$ là một số nguyên, hãy chứng minh rằng $\lfloor ux \rfloor$ bằng $\lfloor \alpha u \rfloor$ hoặc $\lfloor \alpha u \rfloor + 1$. Hơn nữa $\lfloor ux \rfloor = \lfloor \alpha u \rfloor$ một cách chính xác, nếu $u < \alpha w$ và $\alpha^{-1}$ là một số nguyên.

**8.** $[24]$ Hãy viết một chương trình `MIX` tương tự như (1) sử dụng (5) và không chứa lệnh chia nào.

**► 9.** $[M29]$ Mục đích của bài tập này là tính $\lfloor u/10 \rfloor$ và $u \bmod 10$ chỉ bằng các phép dịch bit nhị phân, che mặt nạ và cộng, khi $u$ là một số nguyên không âm. Gọi $k$ là một số nguyên cố định $\ge 2$, và xét phép tính

$$
\begin{gathered}
v \leftarrow u + 1,\ v \leftarrow v + \left\lfloor\frac{v}{2}\right\rfloor,\ v \leftarrow v + \left\lfloor\frac{v}{16}\right\rfloor,\ v \leftarrow v + \left\lfloor\frac{v}{256}\right\rfloor,\ v \leftarrow v + \left\lfloor\frac{v}{2^{2^k}}\right\rfloor; \\[4pt]
q \leftarrow \left\lfloor\frac{v}{16}\right\rfloor,\ r \leftarrow v \bmod 16,\ r \leftarrow r + \left\lfloor\frac{r}{4}\right\rfloor,\ r \leftarrow \left\lfloor\frac{r}{2}\right\rfloor.
\end{gathered}
$$

Số nguyên dương $u$ nhỏ nhất sao cho $q \ne \lfloor u/10 \rfloor$ hoặc $r \ne u \bmod 10$ là bao nhiêu?

**10.** $[22]$ Bảng 1 chỉ ra cách nhân đôi một số thập phân mã hóa nhị phân (BCD) bằng cách sử dụng các phép dịch bit, trích xuất và cộng khác nhau trên một máy tính nhị phân. Hãy đưa ra một phương pháp tương tự để tính *một nửa* của một số thập phân mã hóa nhị phân (vứt bỏ số dư nếu số đó là số lẻ).

**11.** $[16]$ Hãy chuyển đổi $(57721)_8$ sang thập phân.

**► 12.** $[22]$ Hãy phát minh ra một phương pháp giấy-bút nhanh chóng để chuyển đổi các số nguyên từ ký hiệu tam phân (cơ số 3) sang thập phân, và minh họa phương pháp của bạn bằng cách chuyển đổi $(1212011210210)_3$ sang thập phân. Bạn sẽ đi từ thập phân sang tam phân như thế nào?

**► 13.** $[25]$ Giả sử rằng các vị trí $\mathtt{U} + 1, \mathtt{U} + 2, \dots, \mathtt{U} + m$ chứa một phân số độ chính xác bội $(.u_{-1}u_{-2}\dots u_{-m})_b$, trong đó $b$ là kích thước từ nhớ của `MIX`. Hãy viết một thủ tục `MIX` chuyển đổi phân số này sang ký hiệu thập phân, cắt cụt nó ở $180$ chữ số thập phân. Đáp số phải được in trên hai dòng, với các chữ số được nhóm thành $20$ khối, mỗi khối chín chữ số cách nhau bởi các khoảng trắng. (Hãy sử dụng lệnh `CHAR`.)

**► 14.** $[M27]$ (A. Schönhage.) Phương pháp chuyển đổi các số nguyên độ chính xác bội trong bài học đòi hỏi thời gian thực thi cỡ $n^2$ để chuyển đổi một số nguyên $n$ chữ số, khi $n$ lớn. Hãy chứng minh rằng có thể chuyển đổi các số nguyên thập phân $n$ chữ số sang ký hiệu nhị phân trong $O(M(n)\log n)$ bước, trong đó $M(n)$ là một cận trên cho số bước cần thiết để nhân các số nhị phân $n$ bit thỏa mãn "điều kiện trơn" $M(2n) \ge 2M(n)$.

**15.** $[M47]$ Liệu cận trên cho thời gian chuyển đổi các số nguyên lớn được đưa ra trong bài tập trước có thể được hạ thấp đáng kể hơn nữa hay không? (Xem bài tập 4.3.3–12.)

<!-- [Vol. 2 | Book Page 329 | PDF Page 341] -->

**16.** $[41]$ Hãy xây dựng một mảng lặp tuyến tính nhanh để chuyển đổi cơ số từ thập phân sang nhị phân (xem Mục 4.3.3E).

**17.** $[M40]$ Hãy thiết kế các chương trình con chuyển đổi dấu phẩy động "lý tưởng", biến các số thập phân $p$ chữ số thành các số nhị phân $P$ chữ số và ngược lại, trong cả hai trường hợp đều tạo ra kết quả làm tròn chuẩn xác theo nghĩa của Mục 4.2.2.

**18.** $[HM34]$ (David W. Matula.) Gọi $\operatorname{round}_b(u, p)$ là hàm của $b$, $u$, và $p$ biểu diễn xấp xỉ dấu phẩy động cơ số $b$ có $p$ chữ số tốt nhất của $u$, theo nghĩa của Mục 4.2.2. Dưới giả định rằng $\log_B b$ là số vô tỷ và phạm vi của số mũ là không giới hạn, hãy chứng minh rằng

$$
u = \operatorname{round}_b(\operatorname{round}_B(u, P), p)
$$

đúng với mọi số dấu phẩy động cơ số $b$ có $p$ chữ số $u$ khi và chỉ khi $B^{P-1} \ge b^p$. (Nói cách khác, một phép chuyển đổi đầu vào "lý tưởng" của $u$ sang một cơ số độc lập $B$, theo sau bởi một phép chuyển đổi đầu ra "lý tưởng" của kết quả này, sẽ luôn trả lại chính $u$ khi và chỉ khi độ chính xác trung gian $P$ đủ lớn, như được chỉ định bởi công thức trên.)

**19.** $[M23]$ Giả sử số thập phân $u = (u_7 \dots u_1 u_0)_{10}$ được biểu diễn dưới dạng số thập phân mã hóa nhị phân $U = (u_7 \dots u_1 u_0)_{16}$. Hãy tìm các hằng số $c_i$ và các mặt nạ $m_i$ thích hợp sao cho phép toán $U \leftarrow U - c_i(U \wedge m_i)$, lặp lại với $i = 1, 2, 3$, sẽ chuyển đổi $U$ sang biểu diễn nhị phân của $u$, trong đó "$\wedge$" biểu thị phép trích xuất (phép `AND` theo từng bit).
