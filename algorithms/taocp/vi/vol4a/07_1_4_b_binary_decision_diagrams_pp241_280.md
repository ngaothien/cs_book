<!-- [Vol. 4A | Book Page 241 | PDF Page 258] -->
<a id="page-241"></a>

![Hình 26. Hoán đổi hai mức trên cùng của một cơ sở BDD.](../../assets/vol4a/fig_07_26.png)

**Hình 26.** Hoán đổi hai mức trên cùng của một cơ sở BDD. Ở đây $(s_1, s_2, s_3, s_4)$ là các hàm nguồn; $(t_1, t_2, t_3, t_4)$ là các nút đích, biểu diễn các hàm con ở các mức thấp hơn.

Tất nhiên, phép nghịch đảo của một phép hoán đổi cũng giống như một phép hoán đổi, nhưng với vai trò của $\textcircled{1}$ và $\textcircled{2}$ được đổi chỗ cho nhau. Nếu ta bắt đầu với sơ đồ bên phải của Hình 26, ta thấy nó có ba nút rối (được gán nhãn $\textcircled{2}$) và một nút lộ diện (được gán nhãn $\textcircled{1}$); hai nút của nó bị ẩn, không có nút nào cô độc. Quá trình hoán đổi nhìn chung biến các nút (rối, cô độc, lộ diện, ẩn) tương ứng thành các nút (rối, lộ diện, cô độc, mới sinh) — sau đó các nút mới sinh sẽ trở thành nút ẩn trong một phép hoán đổi ngược, còn các nút vốn bị ẩn ban đầu sẽ xuất hiện trở lại dưới dạng các nút mới sinh.

Phép biến hình (transmogrification) dễ hiểu nhất nếu ta coi mọi nút bên dưới hai mức trên cùng như thể chúng là các nút thu có giá trị hằng. Khi đó mỗi hàm nguồn $f(x_1, x_2)$ chỉ phụ thuộc vào $x_1$ và $x_2$; do đó nó nhận bốn giá trị $a = f(0, 0)$, $b = f(0, 1)$, $c = f(1, 0)$, và $d = f(1, 1)$, trong đó $a$, $b$, $c$, và $d$ biểu diễn các nút thu. Ta có thể giả sử rằng có $q$ nút thu, $\boxed{1}$, $\boxed{2}$, $\dots$, $\boxed{q}$, và $1 \le a, b, c, d \le q$. Khi đó $f(x_1, x_2)$ được mô tả đầy đủ bởi *bảng chân trị mở rộng* của nó, $f(0, 0)f(0, 1)f(1, 0)f(1, 1) = abcd$. Và sau khi hoán đổi, ta thu được $f(x_2, x_1)$, có bảng chân trị mở rộng là $acbd$. Ví dụ, Hình 26 có thể được vẽ lại như sau, sử dụng các bảng chân trị mở rộng để gán nhãn cho các nút của nó:

![Hình 27. Một cách khác để biểu diễn các phép biến đổi trong Hình 26.](../../assets/vol4a/fig_07_27.png)

**Hình 27.** Một cách khác để biểu diễn các phép biến đổi trong Hình 26.

Theo các thuật ngữ này, hàm nguồn $abcd$ trỏ tới một nút cô độc khi $a = b \ne c = d$, và trỏ tới một nút lộ diện khi $a = c \ne b = d$; ngược lại nó trỏ tới một nút rối (trừ khi $a = b = c = d$, khi đó nó trỏ trực tiếp tới một nút thu). Nút rối $abcd$ thường có $\text{LO} = ab$ và $\text{HI} = cd$, trừ khi $a = b$ hoặc $c = d$; trong các trường hợp ngoại lệ đó, $\text{LO}$ hoặc $\text{HI}$ là một nút thu. Sau phép biến hình, nó sẽ có $\text{LO} = ac$ và $\text{HI} = bd$ theo cách tương tự, trong đó các nút sau này sẽ là các nút mới sinh hoặc các nút lộ diện hoặc các nút thu (nhưng không thể cả hai cùng là nút thu). Một trường hợp thú vị là $1224$, có các nút con $12$ và $24$ ở bên trái là các nút ẩn, trong khi $12$ và $24$ ở bên phải là các nút mới sinh.

Bài tập 147 thảo luận về một cách cài đặt hiệu quả phép biến đổi này, được giới thiệu bởi Richard Rudell trong *IEEE/ACM International Conf. Computer-Aided Design* **CAD-93** (1993), 42–47. Nó có tính chất quan trọng là không có con trỏ nào cần phải thay đổi, ngoại trừ bên trong các nút ở hai mức trên cùng:

<!-- [Vol. 4A | Book Page 242 | PDF Page 259] -->
<a id="page-242"></a>

Mọi nút nguồn $s_j$ vẫn trỏ tới cùng một vị trí trong bộ nhớ máy tính, và mọi nút thu vẫn giữ nguyên định danh trước đó của chúng. Ta đã mô tả nó như một phép hoán đổi giữa các nút $\textcircled{1}$ và $\textcircled{2}$, nhưng thực tế cùng một phép biến đổi đó sẽ hoán đổi các nút $\textcircled{j}$ và $\textcircled{k}$ bất cứ khi nào các biến $x_j$ và $x_k$ tương ứng với việc rẽ nhánh ở các mức kề nhau. Lý do là các mức phía trên của bất kỳ cơ sở BDD nào về bản chất đều xác định các hàm nguồn cho các mức phía dưới, vốn tự thân chúng đã tạo thành một cơ sở BDD.

Ta đã biết từ nghiên cứu về sắp xếp rằng *bất kỳ* sự sắp xếp lại nào của các biến trong một cơ sở BDD đều có thể được tạo ra bởi một dãy các phép hoán đổi giữa các mức kề nhau. Đặc biệt, ta có thể sử dụng các phép hoán đổi kề nhau để thực hiện phép biến đổi "nhảy lên" (jump-up), đưa một biến cho trước $x_k$ lên mức trên cùng mà không làm xáo trộn thứ tự tương đối của các biến khác. Chẳng hạn, rất dễ để đưa $x_4$ nhảy lên đỉnh: Ta chỉ việc hoán đổi $\textcircled{4} \leftrightarrow \textcircled{3}$, rồi $\textcircled{4} \leftrightarrow \textcircled{2}$, rồi $\textcircled{4} \leftrightarrow \textcircled{1}$, bởi vì $x_4$ sẽ kề với $x_1$ sau khi nó đã nhảy qua $x_2$.

Vì các phép hoán đổi lặp đi lặp lại có thể tạo ra bất kỳ thứ tự nào, đôi khi chúng có thể làm cho một cơ sở BDD phình to ra cho đến khi quá lớn không thể xử lý nổi. Một phép hoán đổi đơn lẻ có thể tệ đến mức nào? Nếu có đúng $(s, t, v, h, \nu)$ nút tương ứng là cô độc, rối, lộ diện, ẩn, và mới sinh, thì hai mức trên cùng sẽ kết thúc với $s + t + v + \nu$ nút; và con số này tối đa là $m + \nu \le m + 2t$ khi có $m$ hàm nguồn, bởi vì $m \ge s + t + v$. Do đó kích thước mới của các mức đó không thể vượt quá hai lần kích thước ban đầu, cộng với số lượng nguồn.

Nếu một phép hoán đổi đơn lẻ có thể làm tăng gấp đôi kích thước, thì một phép nhảy lên đối với $x_k$ có nguy cơ làm tăng kích thước theo hàm mũ, bởi vì nó thực hiện $k - 1$ phép hoán đổi. Tuy nhiên, thật may mắn là các phép nhảy lên không hề tệ hơn các phép hoán đổi đơn lẻ về mặt này:

**Định lý $\text{J}^+$.** $B(f_1^\pi, \dots, f_m^\pi) < m + 2B(f_1, \dots, f_m)$ *sau một phép toán nhảy lên.*

*Chứng minh.* Gọi $a_1a_2\dots a_{2^k-1}a_{2^k}$ là bảng chân trị mở rộng cho một hàm nguồn $f(x_1, \dots, x_k)$, với các nút ở mức thấp hơn được coi là các nút thu. Sau phép nhảy lên, bảng chân trị mở rộng cho $f^\pi(x_1, \dots, x_k) = f(x_{1\pi}, \dots, x_{k\pi}) = f(x_2, \dots, x_k, x_1)$ là $a_1a_3\dots a_{2^k-1}a_2a_4\dots a_{2^k}$. Như vậy ta có thể thấy rằng mỗi hạt cườm (bead) ở mức $j$ của $f^\pi$ được dẫn xuất từ một hạt cườm nào đó ở mức $j - 1$ của $f$, với $1 \le j < k$; nhưng mỗi hạt cườm ở mức $j - 1$ của $f$ sinh ra tối đa hai hạt cườm, có kích thước bằng một nửa, trong $f^\pi$. Do đó, nếu các hồ sơ (profiles) tương ứng của $\{f_1, \dots, f_m\}$ và $\{f_1^\pi, \dots, f_m^\pi\}$ là $(b_0, \dots, b_n)$ và $(b_0', \dots, b_n')$, ta phải có $b_0' \le m$, $b_1' \le 2b_0$, $\dots$, $b_{k-1}' \le 2b_{k-2}$, $b_k' = b_k$, $\dots$, $b_n' = b_n$. Vì vậy tổng số là $\le m + B(f_1, \dots, f_m) + b_0 + \dots + b_{k-2} - b_{k-1}$. $\blacksquare$

Ngược lại với phép nhảy lên là phép "nhảy xuống" (jump-down), hạ cấp biến ở trên cùng xuống $k - 1$ mức. Như trước, phép toán này có thể được cài đặt bằng $k - 1$ phép hoán đổi. Nhưng ta phải chấp nhận một cận trên yếu hơn nhiều cho kích thước thu được:

**Định lý $\text{J}^-$.** $B(f_1^\pi, \dots, f_m^\pi) < B(f_1, \dots, f_m)^2$ *sau một phép toán nhảy xuống.*

*Chứng minh.* Bây giờ bảng chân trị mở rộng trong chứng minh trước đổi từ $a_1\dots a_{2^k}$ thành $a_1\dots a_{2^{k-1}} \ddagger a_{2^{k-1}+1}\dots a_{2^k} = a_1a_{2^{k-1}+1}\dots a_{2^{k-1}}a_{2^k}$, tức là "hàm dây kéo" (zipper function) 7.1.3–(76). Trong trường hợp này ta có thể đồng nhất mỗi hạt cườm sau cú nhảy với một cặp có thứ tự gồm các hàm con ban đầu, giống như trong phép toán dung hợp (melding) (37) và (38). Ví dụ, khi $k = 3$ bảng chân trị $12345678$ trở thành $15263748$, có hạt cườm $1526$ có thể được coi là kết quả dung hợp $12 \diamond 56$. $\blacksquare$

<!-- [Vol. 4A | Book Page 243 | PDF Page 260] -->
<a id="page-243"></a>

Chứng minh này chỉ ra lý do tại sao sự tăng trưởng bậc hai có thể xảy ra. Ví dụ, nếu
$$
\begin{aligned}
f(x_1, \dots, x_n) = x_1?\; & M_m(x_2, \dots, x_{m+1}; x_{2m+2}, \dots, x_n) : \\
& M_m(x_{m+2}, \dots, x_{2m+1}; \bar{x}_{2m+2}, \dots, \bar{x}_n),
\end{aligned}
\tag{103}
$$
trong đó $n = 1 + 2m + 2^m$, một phép nhảy xuống $2m$ mức sẽ làm thay đổi $B(f) = 4n - 8m - 3$ thành $B(f^\pi) = 2n^2 - 8m(n - m) - 2(n - 2m) + 1 \approx \frac{1}{2}B(f)^2$.

Vì nhảy lên và nhảy xuống là hai phép toán ngược nhau, ta cũng có thể sử dụng Định lý $\text{J}^+$ và $\text{J}^-$ theo chiều ngược lại: *Một phép toán nhảy lên về mặt lý thuyết có thể làm giảm kích thước BDD xuống cỡ căn bậc hai của nó, nhưng một phép nhảy xuống không thể làm giảm kích thước xuống dưới khoảng một nửa.* Đó là tin xấu cho những người hâm mộ phép nhảy xuống, mặc dù họ có thể tự an ủi bằng việc biết rằng các phép nhảy xuống đôi khi là cách tử tế duy nhất để đi từ một thứ tự cho trước tới một thứ tự tối ưu.

Các định lý $\text{J}^+$ và $\text{J}^-$ là của B. Bollig, M. Löbbing, và I. Wegener, *Inf. Processing Letters* **59** (1996), 233–239. (Xem thêm bài tập 149.)

***Sắp xếp lại động.** Trong thực tế, một cách tự nhiên để sắp thứ tự các biến thường tự gợi mở, dựa trên góc nhìn các-mô-đun-xếp-thành-hàng của Hình 23 và Định lý M. Nhưng đôi khi không có thứ tự phù hợp nào hiển hiện rõ ràng, và ta chỉ có thể hy vọng vào sự may mắn; biết đâu máy tính sẽ đến giải cứu chúng ta và tìm ra một thứ tự. Hơn nữa, ngay cả khi ta biết một cách tốt để bắt đầu tính toán, thứ tự các biến hoạt động tốt nhất trong các giai đoạn đầu của công việc có thể lại tỏ ra không thỏa đáng ở các giai đoạn sau. Do đó ta có thể thu được kết quả tốt hơn nếu không khăng khăng giữ một thứ tự cố định. Thay vào đó, ta có thể thử tinh chỉnh lại thứ tự rẽ nhánh hiện tại bất cứ khi nào một cơ sở BDD trở nên cồng kềnh.

Ví dụ, ta có thể thử hoán đổi $x_{j-1} \leftrightarrow x_j$ trong thứ tự, với $1 < j \le n$, hoàn tác phép hoán đổi nếu nó làm tăng tổng số nút nhưng giữ nguyên nếu ngược lại; ta có thể tiếp tục làm như vậy cho đến khi không còn phép hoán đổi nào mang lại sự cải thiện. Phương pháp đó dễ cài đặt, nhưng tiếc là quá yếu; nó không giảm được bao nhiêu. Một kỹ thuật sắp xếp lại tốt hơn nhiều đã được đề xuất bởi Richard Rudell cùng lúc ông giới thiệu thuật toán hoán đổi tại chỗ của bài tập 147. Phương pháp của ông, được gọi là "sàng" (sifting), đã chứng tỏ rất thành công. Ý tưởng đơn giản là lấy một biến $x_k$ và thử cho nó nhảy lên hoặc nhảy xuống tới mọi mức khác — nghĩa là, về bản chất xóa $x_k$ khỏi thứ tự rồi chèn nó lại, chọn một vị trí chèn sao cho giữ kích thước BDD nhỏ nhất có thể. Toàn bộ công việc cần thiết có thể được thực hiện bằng một dãy các phép hoán đổi sơ cấp:

**Thuật toán J** (*Sàng một biến*). Thuật toán này di chuyển biến $x_k$ vào một vị trí tối ưu đối với thứ tự hiện tại của các biến khác $\{x_1, \dots, x_{k-1}, x_{k+1}, \dots, x_n\}$ trong một cơ sở BDD cho trước. Nó hoạt động bằng cách gọi lặp đi lặp lại thủ tục của bài tập 147 để hoán đổi các biến kề nhau $x_{j-1} \leftrightarrow x_j$. Xuyên suốt thuật toán này, $S$ ký hiệu kích thước hiện tại của cơ sở BDD (tổng số nút); phép toán hoán đổi thường làm thay đổi $S$.

- **J1.** [Khởi tạo.] Đặt $p \leftarrow 0$, $j \leftarrow k$, và $s \leftarrow S$. Nếu $k > n/2$, chuyển sang J5.
- **J2.** [Sàng lên.] Trong khi $j > 1$, hoán đổi $x_{j-1} \leftrightarrow x_j$ và đặt $j \leftarrow j - 1$, $s \leftarrow \min(S, s)$.

<!-- [Vol. 4A | Book Page 244 | PDF Page 261] -->
<a id="page-244"></a>

- **J3.** [Kết thúc lượt.] Nếu $p = 1$, chuyển sang J4. Ngược lại, trong khi $j \ne k$, đặt $j \leftarrow j + 1$ và hoán đổi $x_{j-1} \leftrightarrow x_j$; sau đó đặt $p \leftarrow 1$ và chuyển sang J5.
- **J4.** [Hoàn tất đi xuống.] Trong khi $s \ne S$, đặt $j \leftarrow j + 1$ và hoán đổi $x_{j-1} \leftrightarrow x_j$. Dừng.
- **J5.** [Sàng xuống.] Trong khi $j < n$, đặt $j \leftarrow j + 1$, hoán đổi $x_{j-1} \leftrightarrow x_j$, và đặt $s \leftarrow \min(S, s)$.
- **J6.** [Kết thúc lượt.] Nếu $p = 1$, chuyển sang J7. Ngược lại, trong khi $j \ne k$, hoán đổi $x_{j-1} \leftrightarrow x_j$ và đặt $j \leftarrow j - 1$; sau đó đặt $p \leftarrow 1$ và chuyển sang J2.
- **J7.** [Hoàn tất đi lên.] Trong khi $s \ne S$, hoán đổi $x_{j-1} \leftrightarrow x_j$ và đặt $j \leftarrow j - 1$. Dừng. $\blacksquare$

Bất cứ khi nào Thuật toán J hoán đổi $x_{j-1} \leftrightarrow x_j$, biến ban đầu $x_k$ hiện đang được gọi là $x_{j-1}$ hoặc $x_j$. Tổng số phép hoán đổi biến thiên từ khoảng $n$ đến khoảng $2.5n$, tùy thuộc vào $k$ và vị trí cuối cùng tối ưu của $x_k$. Nhưng ta có thể cải thiện đáng kể thời gian chạy, mà không làm ảnh hưởng nghiêm trọng đến kết quả đầu ra, nếu các bước J2 và J5 được sửa đổi để chuyển ngay sang J3 và J6, tương ứng, bất cứ khi nào $S$ trở nên lớn hơn, chẳng hạn, $1.2s$ hoặc thậm chí $1.1s$ hay $1.05s$. Trong những trường hợp như vậy, việc tiếp tục sàng theo cùng hướng rất khó có khả năng làm giảm $s$.

Thủ tục sàng của Rudell bao gồm việc áp dụng Thuật toán J đúng $n$ lần, mỗi lần cho một biến có mặt; xem bài tập 151. Ta có thể tiếp tục sàng đi sàng lại cho đến khi không còn cải thiện được nữa; nhưng phần lợi thu thêm thường không bõ công sức bỏ ra.

Hãy xem xét một ví dụ chi tiết, để làm cho những ý tưởng này trở nên cụ thể. Ta đã nhận xét rằng khi các bang liền kề của Hoa Kỳ được sắp xếp theo thứ tự
$$
\begin{array}{c}
\texttt{ME NH VT MA RI CT NY NJ PA DE MD DC VA NC SC GA FL AL TN KY WV OH MI IN} \\
\texttt{IL WI MN IA MO AR MS LA TX OK KS NE SD ND MT WY CO NM AZ UT ID WA OR NV CA}
\end{array}
\tag{104}
$$
như trong (17), chúng dẫn đến một BDD có kích thước 428 cho hàm tập độc lập
$$
\neg\bigl((x_{\texttt{AL}} \wedge x_{\texttt{FL}}) \vee (x_{\texttt{AL}} \wedge x_{\texttt{GA}}) \vee (x_{\texttt{AL}} \wedge x_{\texttt{MS}}) \vee \dots \vee (x_{\texttt{UT}} \wedge x_{\texttt{WY}}) \vee (x_{\texttt{VA}} \wedge x_{\texttt{WV}})\bigr). \tag{105}
$$
Tác giả đã chọn thứ tự (104) bằng tay, bắt đầu với danh sách lịch sử/địa lý của các bang mà ông đã được dạy khi còn nhỏ, sau đó cố gắng cực tiểu hóa kích thước của ranh giới giữa các-bang-đã-liệt-kê và các-bang-sắp-tới, sao cho BDD cho (105) sẽ không cần phải "ghi nhớ" quá nhiều kết quả từng phần ở bất kỳ mức nào. Kích thước thu được, 428, là khá tốt đối với một hàm 49 biến; nhưng phép sàng có thể làm cho nó tốt hơn nữa. Ví dụ, xét $\texttt{WV}$: Một số khả năng để thay đổi vị trí của nó, với các kích thước $S$ thay đổi tương ứng, là
$$
\underset{424}{\big|}\texttt{RI}\underset{422}{\big|}\texttt{CT}\underset{417}{\big|}\texttt{NY}\underset{415}{\big|}\texttt{NJ}\underset{414}{\big|}\texttt{PA}\underset{412}{\big|}\texttt{DE}\underset{411}{\big|}\texttt{MD}\underset{410}{\big|}\texttt{DC}\underset{412}{\big|}\texttt{VA}\underset{412}{\big|}\texttt{NC}\underset{415}{\big|}\texttt{SC}\underset{420}{\big|}\texttt{GA}\underset{421}{\big|}\texttt{FL}\underset{426}{\big|}\texttt{AL}\underset{425}{\big|}\texttt{TN}\underset{427}{\big|}\texttt{KY}\underset{428}{\big|}\texttt{OH}\underset{428}{\big|}\texttt{MI}\underset{436}{\big|}\texttt{IN}\underset{442}{\big|}\texttt{IL}\underset{453}{\big|}
$$
vì vậy ta có thể tiết kiệm được $428 - 410 = 18$ nút bằng cách cho $\texttt{WV}$ nhảy lên vị trí giữa $\texttt{MD}$ và $\texttt{DC}$. Bằng cách sử dụng Thuật toán J để sàng trên tất cả các biến — đầu tiên trên $\texttt{ME}$, rồi trên $\texttt{NH}$, rồi $\dots$, rồi trên $\texttt{CA}$ — ta kết thúc với thứ tự
$$
\begin{array}{c}
\texttt{VT MA ME NH CT RI NY NJ DE PA MD WV VA DC KY OH NC GA SC AL FL MS TN IN} \\
\texttt{IL MI AR TX LA OK MO IA WI MN CO NE KS MT ND WY SD UT AZ NM ID CA OR WA NV}
\end{array}
\tag{106}
$$
và kích thước BDD đã giảm xuống còn $345(!)$. Quá trình sàng đó bao gồm tổng cộng 4663 phép hoán đổi, đòi hỏi tổng cộng chưa đến 4 megamem tính toán.

<!-- [Vol. 4A | Book Page 245 | PDF Page 262] -->
<a id="page-245"></a>

Thay vì chọn một thứ tự một cách cẩn thận, hãy xét một phương án lười biếng hơn: Ta có thể bắt đầu với các bang theo thứ tự bảng chữ cái
$$
\begin{array}{c}
\texttt{AL AR AZ CA CO CT DC DE FL GA IA ID IL IN KS KY LA MA MD ME MI MN MO MS} \\
\texttt{MT NC ND NE NH NJ NM NV NY OH OK OR PA RI SC SD TN TX UT VA VT WA WI WV WY}
\end{array}
\tag{107}
$$
và tiến hành từ đó. Khi ấy BDD cho (105) hóa ra có 306,214 nút; nó có thể được tính hoặc thông qua Thuật toán S (với khoảng 380 megamem thời gian máy) hoặc thông qua (55) và Thuật toán U (với khoảng 565 megamem). Trong trường hợp này phép sàng tạo ra sự khác biệt ngoạn mục: 306,214 nút đó chỉ còn lại 2871 nút, với chi phí 430 megamem bổ sung. Hơn nữa, chi phí sàng giảm từ $430\text{ M}\mu$ xuống $210\text{ M}\mu$ nếu các vòng lặp của Thuật toán J bị hủy bỏ khi $S > 1.1s$. (Lựa chọn quyết liệt hơn là hủy bỏ khi $S > 1.05s$ sẽ làm giảm chi phí sàng xuống $155\text{ M}\mu$; nhưng kích thước BDD khi đó sẽ chỉ giảm xuống còn 2946.)

Và thực ra ta có thể làm tốt hơn rất, rất nhiều, nếu ta sàng các biến *trong khi* đang tính giá trị (105), thay vì đợi cho đến khi toàn bộ chuỗi dài các phép tuyển đó được tính xong hoàn toàn. Ví dụ, giả sử ta tự động gọi phép sàng bất cứ khi nào kích thước BDD vượt quá hai lần số nút hiện có sau lần sàng trước đó. Khi đó việc tính giá trị (105), xuất phát từ thứ tự bảng chữ cái (107), chạy nhẹ như gió: Nó tự động cho ra lò một BDD chỉ có 419 nút, sau chỉ khoảng 60 megamem tính toán! Chẳng cần đến sự tài tình của con người hay "sự thấu hiểu hình học" nào để khám phá ra thứ tự
$$
\begin{array}{c}
\texttt{NV OR ID WA AZ CA UT NM WY CO MT OK TX NE MO KS LA AR MS TN IA ND MN SD} \\
\texttt{GA FL AL NC SC KY WI MI IL OH IN WV MD VA DC PA NJ DE NY CT RI NH ME VT MA}
\end{array}
\tag{108}
$$
vốn đánh bại cả thứ tự (104) của tác giả. Đối với thứ tự này, máy tính chỉ việc quyết định gọi tự động sàng (autosifting) 39 lần, trên các BDD nhỏ hơn.

Đâu là thứ tự *tốt nhất* của các bang đối với hàm (105)? Câu trả lời cho câu hỏi đó có lẽ sẽ không bao giờ được biết chắc chắn, nhưng ta có thể đưa ra một dự đoán khá tốt. Trước hết, thêm một vài lần sàng nữa trên (108) sẽ mang lại một thứ tự còn tốt hơn nữa
$$
\begin{array}{c}
\texttt{OR ID NV WA AZ CA UT NM WY CO MT SD MN ND IA NE OK KS TX MO LA AR MS TN} \\
\texttt{GA FL AL NC SC KY WI MI IL OH IN WV MD DC VA PA NJ DE NY CT RI NH ME VT MA}
\end{array}
\tag{109}
$$
với kích thước BDD là 354. Phép sàng sẽ không cải thiện được (109) thêm nữa; nhưng phép sàng chỉ có sức mạnh hạn chế, bởi vì nó chỉ khảo sát $(n - 1)^2$ thứ tự thay thế, trong tổng số $n!$ khả năng. (Thật vậy, bài tập 134 chỉ ra một hàm chỉ có bốn biến mà BDD của nó không thể cải thiện được bằng phép sàng, mặc dù thứ tự các biến của nó chưa phải là tối ưu.) Tuy nhiên, vẫn còn một mũi tên khác trong ống tên của chúng ta: Ta có thể sử dụng *các biểu đồ hồ sơ tổng thể* (master profile charts) để tối ưu hóa mọi cửa sổ gồm, chẳng hạn, 16 mức liên tiếp trong BDD. Có 34 cửa sổ như vậy; và thuật toán của bài tập 139 tối ưu hóa từng cửa sổ trong số đó khá nhanh chóng. Sau khoảng 9.6 gigamem tính toán, thuật toán đó khám phá ra một nhà vô địch mới
$$
\begin{array}{c}
\texttt{OR ID NV WA AZ CA UT NM WY CO MT SD MN ND IA NE OK KS TX MO LA AR MS WI} \\
\texttt{KY MI IN IL AL TN FL NC SC GA WV OH MD DC VA PA NJ DE NY CT RI NH ME VT MA}
\end{array}
\tag{110}
$$
bằng cách sắp xếp lại một cách khéo léo 16 bang bên trong (109). Thứ tự này, với kích thước BDD chỉ là 339, rất có thể là tối ưu, bởi vì nó không thể được cải thiện thêm dù bằng phép sàng hay bằng việc tối ưu hóa bất kỳ cửa sổ nào có độ rộng 25. Tuy nhiên, một giả thuyết như vậy

<!-- [Vol. 4A | Book Page 246 | PDF Page 263] -->
<a id="page-246"></a>

đứng trên một nền tảng khá mong manh: Thứ tự
$$
\begin{array}{c}
\texttt{AL GA FL TN NC SC VA MS AR TX LA OK KY MO NM WV MD DC PA NJ DE OH IL MI} \\
\texttt{IN IA NE KS WI SD WY ND MN MT UT CO ID CA AZ OR WA NV NY CT RI NH ME VT MA}
\end{array}
\tag{111}
$$
cũng tình cờ không thể cải thiện được bằng phép sàng và bằng việc tối ưu hóa cửa sổ độ rộng 25, thế nhưng BDD của nó có tới 606 nút và còn lâu mới đạt tối ưu.

Với thứ tự cải tiến (110), hàm $\text{COLOR}$ 98 biến của (73) chỉ cần 22037 nút BDD, thay vì 25579. Phép sàng làm giảm nó xuống còn 16098.

***Các hàm đọc một lần.** Các hàm Boole chẳng hạn như $(x_1 \supset x_2) \oplus ((x_3 \equiv x_4) \wedge x_5)$, vốn có thể được biểu diễn dưới dạng các công thức trong đó mỗi biến xuất hiện đúng một lần, tạo thành một lớp quan trọng mà thứ tự tối ưu của các biến có thể dễ dàng tính được. Một cách hình thức, ta hãy nói rằng $f(x_1, \dots, x_n)$ là một *hàm đọc một lần* (read-once function) nếu hoặc (i) $n = 1$ và $f(x_1) = x_1$; hoặc (ii) $f(x_1, \dots, x_n) = g(x_1, \dots, x_k) \circ h(x_{k+1}, \dots, x_n)$, trong đó $\circ$ là một trong các toán tử hai ngôi $\{\wedge, \vee, \overline{\wedge}, \overline{\vee}, \supset, \subset, \overline{\supset}, \overline{\subset}, \oplus, \equiv\}$ và trong đó cả $g$ lẫn $h$ đều là các hàm đọc một lần. Trong trường hợp (i) hiển nhiên ta có $B(f) = 3$. Còn trong trường hợp (ii), bài tập 163 chứng minh rằng
$$
B(f) = \begin{cases}
B(g) + B(h) - 2, & \text{nếu } \circ \in \{\wedge, \vee, \overline{\wedge}, \overline{\vee}, \supset, \subset, \overline{\supset}, \overline{\subset}\}; \\
B(g) + B(h, \bar{h}) - 2, & \text{nếu } \circ \in \{\oplus, \equiv\}.
\end{cases} \tag{112}
$$
Để có được một hệ thức truy hồi, ta cũng cần các công thức tương tự
$$
B(f, \bar{f}) = \begin{cases}
4, & \text{nếu } n = 1; \\
2B(g) + B(h, \bar{h}) - 4, & \text{nếu } \circ \in \{\wedge, \vee, \overline{\wedge}, \overline{\vee}, \supset, \subset, \overline{\supset}, \overline{\subset}\}; \\
B(g, \bar{g}) + B(h, \bar{h}) - 2, & \text{nếu } \circ \in \{\oplus, \equiv\}.
\end{cases} \tag{113}
$$

Một họ các hàm đọc một lần đặc biệt thú vị nảy sinh khi ta định nghĩa
$$
\begin{aligned}
u_{m+1}(x_1, \dots, x_{2^{m+1}}) &= v_m(x_1, \dots, x_{2^m}) \wedge v_m(x_{2^m+1}, \dots, x_{2^{m+1}}), \\
v_{m+1}(x_1, \dots, x_{2^{m+1}}) &= u_m(x_1, \dots, x_{2^m}) \oplus u_m(x_{2^m+1}, \dots, x_{2^{m+1}}),
\end{aligned} \tag{114}
$$
và $u_0(x_1) = v_0(x_1) = x_1$; ví dụ, $u_3(x_1, \dots, x_8) = ((x_1 \wedge x_2) \oplus (x_3 \wedge x_4)) \wedge ((x_5 \wedge x_6) \oplus (x_7 \wedge x_8))$. Bài tập 165 chỉ ra rằng kích thước BDD cho các hàm này, được tính thông qua (112) và (113), có liên quan đến các số Fibonacci:
$$
\begin{aligned}
B(u_{2m}) &= 2^m F_{2m+2} + 2, &\qquad B(u_{2m+1}) &= 2^{m+1} F_{2m+2} + 2; \\
B(v_{2m}) &= 2^m F_{2m+2} + 2, &\qquad B(v_{2m+1}) &= 2^m F_{2m+4} + 2.
\end{aligned} \tag{115}
$$
Như vậy $u_m$ và $v_m$ là các hàm của $n = 2^m$ biến có kích thước BDD tăng trưởng theo
$$
\Theta(2^{m/2} \phi^m) = \Theta(n^\beta), \qquad \text{trong đó } \beta = 1/2 + \lg \phi \approx 1.19424. \tag{116}
$$

Trên thực tế, các kích thước BDD trong (115) là tối ưu cho các hàm $u$ và $v$, dưới mọi hoán vị của các biến, nhờ một kết quả cơ bản của M. Sauerhoff, I. Wegener, và R. Werchner:

**Định lý W.** *Nếu $f(x_1, \dots, x_n) = g(x_1, \dots, x_k) \circ h(x_{k+1}, \dots, x_n)$ là một hàm đọc một lần, thì tồn tại một hoán vị $\pi$ làm cực tiểu hóa đồng thời $B(f^\pi)$ và $B(f^\pi, \bar{f}^\pi)$, và trong đó các biến $\{x_1, \dots, x_k\}$ xuất hiện hoặc ở đầu tiên hoặc ở cuối cùng.*

<!-- [Vol. 4A | Book Page 247 | PDF Page 264] -->
<a id="page-247"></a>

*Chứng minh.* Bất kỳ hoán vị $(1\pi, \dots, n\pi)$ nào cũng dẫn một cách tự nhiên đến một hoán vị "gỡ trộn" (unshuffled) $(1\sigma, \dots, n\sigma)$ trong đó $k$ phần tử đầu tiên là $\{1, \dots, k\}$ và $n - k$ phần tử cuối cùng là $\{k + 1, \dots, n\}$, giữ nguyên thứ tự $\pi$ bên trong mỗi nhóm. Ví dụ, nếu $k = 7$, $n = 9$, và $(1\pi, \dots, 9\pi) = (3, 1, 4, 5, 9, 2, 6, 8, 7)$, ta có $(1\sigma, \dots, 9\sigma) = (3, 1, 4, 5, 2, 6, 7, 9, 8)$. Bài tập 166 chứng minh rằng, trong những hoàn cảnh thích hợp, ta có $B(f^\sigma) \le B(f^\pi)$ và $B(f^\sigma, \bar{f}^\sigma) \le B(f^\pi, \bar{f}^\pi)$. $\blacksquare$

Sử dụng định lý này cùng với (112) và (113), ta có thể dễ dàng tối ưu hóa thứ tự các biến cho BDD của bất kỳ hàm đọc một lần cho trước nào. Xét, ví dụ, $(x_1 \vee x_2) \oplus (x_3 \wedge x_4 \wedge x_5) = g(x_1, x_2) \oplus h(x_3, x_4, x_5)$. Ta có $B(g) = 4$ và $B(g, \bar{g}) = 6$; $B(h) = 5$ và $B(h, \bar{h}) = 8$. Đối với công thức tổng thể $f = g \oplus h$, Định lý W nói rằng có hai ứng cử viên cho thứ tự tốt nhất $(1\pi, \dots, 5\pi)$, cụ thể là $(1, 2, 3, 4, 5)$ và $(4, 5, 1, 2, 3)$. Ứng cử viên thứ nhất cho $B(f^\pi) = B(g) + B(h, \bar{h}) - 2 = 10$; ứng cử viên kia vượt trội hơn, với $B(f^\pi) = B(h) + B(g, \bar{g}) - 2 = 9$.

Thuật toán trong bài tập 167 tìm một $\pi$ tối ưu cho bất kỳ hàm đọc một lần $f(x_1, \dots, x_n)$ nào trong $O(n)$ bước. Hơn nữa, một phân tích cẩn thận chứng minh rằng $B(f^\pi) = O(n^\beta)$ trong thứ tự tốt nhất, trong đó $\beta$ là hằng số ở (116). (Xem bài tập 168.)

***Phép nhân.** Một số hàm Boole thú vị nhất, dưới góc độ toán học, là $m + n$ bit nảy sinh khi một số $m$ bit được nhân với một số $n$ bit:
$$
(x_m \dots x_2 x_1)_2 \times (y_n \dots y_2 y_1)_2 = (z_{m+n} \dots z_2 z_1)_2. \tag{117}
$$
Đặc biệt, "bit dẫn đầu" $z_{m+n}$, và "bit chính giữa" $z_n$ khi $m = n$, là cực kỳ đáng chú ý. Để loại bỏ sự phụ thuộc của ký hiệu này vào $m$ và $n$, ta có thể hình dung rằng $m = n = \infty$ bằng cách cho $x_i = y_j = 0$ với mọi $i > m$ và $j > n$; khi đó mỗi $z_k$ là một hàm của $2k$ biến, $z_k = Z_k(x_1, \dots, x_k; y_1, \dots, y_k)$, cụ thể là bit chính giữa của tích $(x_k \dots x_1)_2 \times (y_k \dots y_1)_2$.

Bit chính giữa hóa ra rất khó nhằn, xét về mặt BDD, ngay cả khi $y$ là hằng số. Đặt $Z_{n,a}(x_1, \dots, x_n) = Z_n(x_1, \dots, x_n; a_1, \dots, a_n)$, trong đó $a = (a_n \dots a_1)_2$.

**Định lý X.** *Tồn tại một hằng số $a$ sao cho $B_{\min}(Z_{n,a}) > \frac{5}{288} \cdot 2^{\lfloor n/2 \rfloor} - 2$.*

*Chứng minh.* [P. Woelfel, *J. Computer and System Sci.* **71** (2005), 520–534.] Ta có thể giả sử rằng $n = 2t$ là số chẵn, vì $Z_{2t+1, 2a} = Z_{2t, a}$. Đặt $x = (x_n \dots x_1)_2$ và $m = ([n\pi \le t] \dots [1\pi \le t])_2$. Khi đó $x = p + q$, trong đó $q = x \mathbin{\&} m$ biểu diễn các bit "đã biết" của $x$ sau khi $t$ nhánh đã được đi qua trong một BDD cho $Z_{n,a}$ với thứ tự $\pi$, và $p = x \mathbin{\&} \bar{m}$ biểu diễn các bit chưa biết. Đặt
$$
P = \{x \mathbin{\&} \bar{m} \mid 0 \le x < 2^n\} \quad \text{và} \quad Q = \{x \mathbin{\&} m \mid 0 \le x < 2^n\}. \tag{118}
$$
Với bất kỳ $a$ cố định nào, hàm $Z_{n,a}$ có $2^t$ hàm con
$$
f_q(p) = \bigl((pa + qa) \gg (n - 1)\bigr) \mathbin{\&} 1, \qquad q \in Q. \tag{119}
$$
Ta muốn chỉ ra rằng một số $a$ gồm $n$ bit nào đó sẽ làm cho nhiều hàm con trong số này khác nhau; nói cách khác ta muốn tìm một tập con lớn $Q^* \subseteq Q$ sao cho
$$
q \in Q^* \text{ và } q' \in Q^* \text{ và } q \ne q' \text{ kéo theo } f_q(p) \ne f_{q'}(p) \text{ với một } p \in P \text{ nào đó.} \tag{120}
$$
Bài tập 176 trình bày chi tiết cách thực hiện điều này. $\blacksquare$

<!-- [Vol. 4A | Book Page 248 | PDF Page 265] -->
<a id="page-248"></a>

**Bảng 1**
CÁC THỨ TỰ TỐT NHẤT VÀ TỆ NHẤT CHO BIT CHÍNH GIỮA $z_n$ CỦA PHÉP NHÂN

$$
\begin{array}{c@{\qquad\qquad}c}
x_{11}x_{10}x_9x_7x_8x_6x_{13}x_{15} & x_{10}x_{11}x_9x_8x_7x_{16}x_6x_{15} \\
\times\; x_{16}x_{14}x_{12}x_5x_4x_3x_2x_1 & \times\; x_5x_4x_3x_{12}x_{13}x_2x_1x_{14} \\
B_{\min}(Z_8) = 756 & B_{\max}(Z_8) = 6791 \\[10pt]
x_{24}x_{20}x_{18}x_{16}x_9x_8x_{10}x_{11}x_7x_{12}x_{14}x_{21} & x_{16}x_{17}x_{15}x_{14}x_{24}x_{13}x_{12}x_{11}x_{20}x_{10}x_9x_{23} \\
\times\; x_{22}x_{19}x_{17}x_{15}x_6x_5x_4x_3x_2x_1x_{13}x_{23} & \times\; x_8x_7x_6x_5x_{18}x_4x_{22}x_3x_2x_{19}x_1x_{21} \\
B_{\min}(Z_{12}) = 21931 & B_{\max}(Z_{12}) = 866283
\end{array}
$$

**Bảng 2**
CÁC THỨ TỰ TỐT NHẤT VÀ TỆ NHẤT CHO TẤT CẢ CÁC BIT $\{z_1, \dots, z_{m+n}\}$ CỦA PHÉP NHÂN

$$
\begin{array}{c@{\qquad\qquad}c}
x_{11}x_{16}x_{15}x_{14}x_{13}x_{12}x_{10}x_9 & x_{10}x_8x_9x_{13}x_2x_1x_{11}x_7 \\
\times\; x_8x_7x_6x_5x_4x_3x_2x_1 & \times\; x_{16}x_5x_{15}x_6x_4x_{14}x_3x_{12} \\
B_{\min}(Z_{8,8}^{(1)}, \dots, Z_{8,8}^{(16)}) = 9700 & B_{\max}(Z_{8,8}^{(1)}, \dots, Z_{8,8}^{(16)}) = 28678 \\[10pt]
x_{15}x_{17}x_{24}x_{23}x_{22}x_{21}x_{20}x_{19}x_{18}x_{16}x_{14}x_{13} & x_{17}x_{22}x_{14}x_{13}x_{16}x_{10}x_{20}x_3x_2x_1x_{19}x_{12} \\
\times\; x_1x_2x_3x_4x_5x_6x_7x_8x_9x_{10}x_{11}x_{12} & \times\; x_{24}x_{15}x_9x_8x_{21}x_7x_6x_{11}x_{23}x_5x_4x_{18} \\
B_{\min}(Z_{12,12}^{(1)}, \dots, Z_{12,12}^{(24)}) = 648957 & B_{\max}(Z_{12,12}^{(1)}, \dots, Z_{12,12}^{(24)}) = 4224195 \\[10pt]
x_{17}x_{16}x_{10}x_9x_{11}x_{12}\dots x_{15}x_{18}x_{19}x_{24}x_{23}\dots x_{20} & x_{13}x_{14}x_{12}x_{15}x_{16}x_{17}x_{22}x_{10}x_8x_7x_{18}x_9x_2x_1x_{19}x_6 \\
\qquad\qquad\qquad\quad \times\; x_1x_2x_3x_4x_5x_6x_7x_8 & \qquad\qquad\qquad\quad \times\; x_{24}x_{11}x_{21}x_5x_4x_{23}x_3x_{20} \\
B_{\min}(Z_{16,8}^{(1)}, \dots, Z_{16,8}^{(24)}) = 157061 & B_{\max}(Z_{16,8}^{(1)}, \dots, Z_{16,8}^{(24)}) = 1236251
\end{array}
$$

Một cận trên tốt cho kích thước BDD của hàm bit chính giữa khi không có toán hạng nào là hằng số đã được tìm ra bởi K. Amano và A. Maruoka, *Discrete Applied Math.* **155** (2007), 1224–1232:

**Định lý A.** *Đặt $f(x_1, \dots, x_{2n}) = Z_n(x_1, x_3, \dots, x_{2n-1}; x_2, x_4, \dots, x_{2n})$. Khi đó*
$$
B(f) \le Q(f) < \frac{19}{7} 2^{\lceil 6n/5 \rceil}. \tag{121}
$$

*Chứng minh.* Xét hai số $n$ bit $x = 2^k x_h + x_l$ và $y = 2^k y_h + y_l$, với $n - k$ bit chưa biết trong mỗi phần cao $(x_h, y_h)$ của chúng, trong khi các phần thấp $k$ bit $(x_l, y_l)$ của chúng đều đã biết. Khi đó bit chính giữa của $xy$ được xác định bằng cách cộng ba đại lượng $(n - k)$ bit lại với nhau khi $k \ge n/2$, cụ thể là $x_h y_l \bmod 2^{n-k}$, $x_l y_h \bmod 2^{n-k}$, và $(x_l y_l \gg k) \bmod 2^{n-k}$. Do đó mức $2k$ của QDD chỉ cần "ghi nhớ" $n - k$ bit có trọng số thấp nhất của mỗi đại lượng trước đó là $x_l$, $y_l$, và $x_l y_l \gg k$, tổng cộng là $3n - 3k$ bit, và ta có $q_{2k} \le 2^{3n-3k}$ trong tựa hồ sơ (quasi-profile) của $f$. Bài tập 177 hoàn tất chứng minh. $\blacksquare$

Amano và Maruoka cũng đã khám phá ra một cận trên quan trọng khác. Gọi $Z_{m,n}^{(p)}(x_1, \dots, x_m; y_1, \dots, y_n)$ là bit thứ $p$, tức $z_p$, của tích (117).

**Định lý Y.** *Với mọi hằng số $(a_m \dots a_1)_2$ và với mọi $p$, BDD và QDD cho hàm $Z_{m,n}^{(p)}(a_1, \dots, a_m; x_1, \dots, x_n)$ có ít hơn $3 \cdot 2^{n/2}$ nút.*

*Chứng minh.* Bài tập 180 chứng minh rằng $q_k \le 2^{n+1-k}$ đối với hàm này. Định lý được suy ra khi ta kết hợp kết quả đó với cận trên hiển nhiên $q_k \le 2^k$. $\blacksquare$

<!-- [Vol. 4A | Book Page 249 | PDF Page 266] -->
<a id="page-249"></a>

Định lý Y chỉ ra rằng cận dưới của Định lý X là tốt nhất có thể, sai khác một thừa số hằng. Nó cũng chỉ ra rằng cơ sở BDD cho tất cả $m + n$ hàm tích $Z_{m,n}^{(p)}(x_1, \dots, x_m; x_{m+1}, \dots, x_{m+n})$ không hề lớn đến mức $\Theta(2^{m+n})$, vốn là mức ta gặp ở hầu hết các trường hợp của $m + n$ hàm theo $m + n$ biến:

**Hệ quả Y.** *Nếu $m \le n$, $B(Z_{m,n}^{(1)}, \dots, Z_{m,n}^{(m+n)}) < 3(m + n)2^{m+(n+1)/2}$.* $\blacksquare$

Các thứ tự biến tốt nhất cho hàm bit chính giữa $Z_n$ và cho toàn bộ cơ sở BDD vẫn còn là điều bí ẩn, nhưng các kết quả thực nghiệm cho $m$ và $n$ nhỏ cho ta lý do để phỏng đoán rằng các cận trên của Định lý A và Hệ quả Y không cách xa sự thật là bao; xem Bảng 1 và 2. Chẳng hạn, dưới đây là các kết quả tối ưu của $Z_n$ khi $n \le 12$:
$$
\begin{array}{r@{\;=\;}cccccccccccc}
n & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 \\
B_{\min}(Z_n) & 4 & 8 & 14 & 31 & 63 & 136 & 315 & 756 & 1717 & 4026 & 9654 & 21931 \\
2^{6n/5} \approx & 2 & 5 & 12 & 28 & 64 & 147 & 338 & 776 & 1783 & 4096 & 9410 & 21619
\end{array}
$$
Các tỷ số $B_{\max}/B_{\min}$ đối với toàn bộ cơ sở BDD $\{Z_{m,n}^{(1)}, \dots, Z_{m,n}^{(m+n)}\}$ nhỏ một cách đáng ngạc nhiên trong Bảng 2. Do đó mọi thứ tự cho bài toán đó hóa ra có thể xấp xỉ tương đương nhau.

**BDD triệt không: Một phương án thay thế tổ hợp.** Khi BDD được áp dụng cho các bài toán tổ hợp, chỉ cần nhìn lướt qua dữ liệu trong bộ nhớ ta thường thấy rằng hầu hết các trường $\text{HI}$ chỉ đơn giản trỏ tới $\boxed{\perp}$. Trong những trường hợp như vậy, ta nên sử dụng một cấu trúc dữ liệu biến thể được gọi là *sơ đồ quyết định nhị phân triệt không* (zero-suppressed binary decision diagram), hay gọi tắt là "ZDD", được giới thiệu bởi Shin-ichi Minato [*ACM/IEEE Design Automation Conf.* **30** (1993), 272–277]. Một ZDD có các nút giống như một BDD, nhưng các nút của nó được diễn giải khác đi: Khi một nút $\textcircled{i}$ rẽ nhánh tới một nút $\textcircled{j}$ với $j > i + 1$, điều đó có nghĩa là hàm Boole nhận giá trị sai trừ khi $x_{i+1} = \dots = x_{j-1} = 0$.

Ví dụ, các BDD cho các tập độc lập và các hạt nhân (kernels) trong (12) có nhiều nút với $\text{HI} = \boxed{\perp}$. Những nút đó biến mất trong các ZDD tương ứng, mặc dù một vài nút mới cũng phải được thêm vào:

![Phương trình (122): Các ZDD cho các tập độc lập và các hạt nhân của chu trình C6](../../assets/vol4a/eq_07_1_4_122.png)
$$
\text{Các tập độc lập} \qquad\qquad \text{Chu trình } C_6 \qquad\qquad \text{Các hạt nhân} \tag{122}
$$

Lưu ý rằng ta có thể có $\text{LO} = \text{HI}$ trong một ZDD, do các quy ước mới. Hơn nữa, ví dụ ở bên trái chỉ ra rằng một ZDD hoàn toàn không nhất thiết phải chứa $\boxed{\perp}$! Khoảng 40% số nút trong (12) đã được loại bỏ khỏi mỗi sơ đồ.

<!-- [Vol. 4A | Book Page 250 | PDF Page 267] -->
<a id="page-250"></a>

Một cách tốt để hiểu ZDD là coi nó như một biểu diễn cô đọng của một *họ các tập hợp*. Thật vậy, các ZDD trong (122) biểu diễn tương ứng các họ gồm tất cả các tập độc lập và tất cả các hạt nhân của $C_6$. Nút gốc của một ZDD gọi tên phần tử nhỏ nhất xuất hiện trong ít nhất một trong các tập hợp; các nhánh $\text{HI}$ và $\text{LO}$ của nó biểu diễn các họ con phần dư có chứa và không chứa phần tử đó; và cứ tiếp tục như vậy. Ở dưới đáy, $\boxed{\perp}$ biểu diễn họ rỗng '$\emptyset$', và $\boxed{\top}$ biểu diễn '$\{\emptyset\}$'. Ví dụ, ZDD ngoài cùng bên phải trong (122) biểu diễn họ $\bigl\{\{1, 3, 5\}, \{1, 4\}, \{2, 4, 6\}, \{2, 5\}, \{3, 6\}\bigr\}$, bởi vì nhánh $\text{HI}$ của gốc biểu diễn $\bigl\{\{3, 5\}, \{4\}\bigr\}$ và nhánh $\text{LO}$ biểu diễn $\bigl\{\{2, 4, 6\}, \{2, 5\}, \{3, 6\}\bigr\}$.

Tất nhiên, mỗi hàm Boole $f(x_1, \dots, x_n)$ đều tương đương với một họ các tập con của $\{1, \dots, n\}$, và ngược lại. Nhưng khái niệm họ tập hợp mang lại cho ta một góc nhìn khác với khái niệm hàm. Ví dụ, họ $\bigl\{\{1, 3\}, \{2\}, \{2, 5\}\bigr\}$ có cùng một ZDD với mọi $n \ge 5$; nhưng nếu, chẳng hạn, $n = 7$, thì BDD cho hàm $f(x_1, \dots, x_7)$ xác định họ này lại cần thêm các nút bổ sung để đảm bảo rằng $x_4 = x_6 = x_7 = 0$ khi $f(x) = 1$.

Hầu như mọi khái niệm mà ta đã thảo luận cho BDD đều có một đối trọng trong lý thuyết ZDD, mặc dù các cấu trúc dữ liệu thực tế thường khác nhau một cách đáng kinh ngạc. Chẳng hạn, ta có thể lấy bảng chân trị cho bất kỳ hàm $f(x_1, \dots, x_n)$ cho trước nào và xây dựng ZDD duy nhất của nó theo một cách trực tiếp, tương tự như cách xây dựng BDD của nó được minh họa trong (5). Ta biết rằng các nút BDD cho $f$ tương ứng với các "hạt cườm" (beads) của bảng chân trị của $f$; tương tự, các nút ZDD tương ứng với các *hạt cườm z* (zeads), là các xâu nhị phân có dạng $\alpha\beta$ với $|\alpha| = |\beta|$ và $\beta \ne 0\dots 0$, hoặc với $|\alpha| = |\beta| - 1$. Bất kỳ xâu nhị phân nào cũng tương ứng với một hạt cườm z duy nhất, thu được bằng cách cắt bỏ nửa bên phải lặp đi lặp lại, nếu cần, cho đến khi xâu hoặc có độ dài lẻ hoặc nửa bên phải của nó khác không.

Bạn đọc thân mến, xin hãy dành một chút thời gian ngay bây giờ để làm bài tập 187. (Thật đấy.)

*Hồ sơ $z$* ($z$-profile) của $f(x_1, \dots, x_n)$ là $(z_0, \dots, z_n)$, trong đó $z_k$ là số hạt cườm z cấp $n - k$ trong bảng chân trị của $f$, với $0 \le k < n$, cụ thể là số lượng nút $\textcircled{$k{+}1$}$ trong ZDD; ngoài ra $z_n$ là số lượng nút thu. Ta viết $Z(f) = z_0 + \dots + z_n$ cho tổng số nút. Ví dụ, các hàm trong (122) có các hồ sơ $z$ tương ứng là $(1, 1, 2, 2, 2, 1, 1)$ và $(1, 1, 2, 2, 1, 1, 2)$, do đó $Z(f) = 10$ trong mỗi trường hợp.

Các hệ thức cơ bản (83)–(85) giữa các hồ sơ và tựa hồ sơ vẫn đúng đối với các hồ sơ $z$, nhưng với $q_k'$ chỉ đếm các bảng con *khác không* cấp $n - k$:
$$
\begin{align}
q_k' &\ge z_k, \qquad \text{với } 0 \le k < n; \tag{123} \\
q_k' \le 1 + z_0 + \dots + z_{k-1} \;\; &\text{và} \;\; q_k' \le z_k + \dots + z_n, \quad \text{với } 0 \le k \le n; \tag{124} \\
Z(f) &\ge 2q_k' - 1, \qquad \text{với } 0 \le k \le n. \tag{125}
\end{align}
$$
Do đó kích thước BDD và kích thước ZDD không bao giờ có thể khác biệt quá xa:
$$
Z(f) \le \frac{n}{2}\bigl(B(f) + 1\bigr) + 1 \qquad \text{và} \qquad B(f) \le \frac{n}{2}\bigl(Z(f) + 1\bigr) + 2. \tag{126}
$$
Mặt khác, một hệ số gấp 50 lần khi $n = 100$ chẳng phải là chuyện nhỏ có thể xem nhẹ.

Khi ZDD được sử dụng để tìm các tập độc lập và các hạt nhân của lục địa Hoa Kỳ, sử dụng thứ tự ban đầu của (17), các kích thước BDD từ 428 và 780 giảm xuống tương ứng còn 177 và 385. Phép sàng làm giảm các kích thước ZDD này xuống còn 160 và 335. Có ai dám xem nhẹ không? Kết quả đó tốt một cách đáng kinh ngạc, đối với những hàm phức tạp có tới 49 biến.

<!-- [Vol. 4A | Book Page 251 | PDF Page 268] -->
<a id="page-251"></a>

Khi biết các ZDD cho $f$ và $g$, ta có thể tổng hợp chúng để thu được các ZDD cho $f \wedge g$, $f \vee g$, $f \oplus g$, v.v., sử dụng các thuật toán rất giống với các phương pháp ta đã dùng cho BDD. Hơn nữa ta có thể đếm và/hoặc tối ưu hóa các nghiệm của $f$, bằng các thuật toán tương tự như Thuật toán C và B; trên thực tế, các kỹ thuật dựa trên ZDD để đếm và tối ưu hóa hóa ra lại có phần dễ hơn so với các thuật toán dựa trên BDD tương ứng. Với những sửa đổi nhỏ trong các phương pháp BDD, ta cũng có thể thực hiện sắp xếp lại biến động thông qua phép sàng. Các bài tập 197–209 thảo luận chi tiết tường tận về tất cả các thủ tục ZDD cơ bản.

Nhìn chung, một ZDD có xu hướng tốt hơn một BDD khi ta xử lý các hàm có nghiệm *thưa*, theo nghĩa là $\nu x$ có xu hướng nhỏ khi $f(x) = 1$. Và nếu bản thân $f(x)$ cũng thưa, theo nghĩa là nó có tương đối ít nghiệm, thì lại càng tốt hơn nữa.

Ví dụ, ZDD rất thích hợp cho *các bài toán phủ chính xác* (exact cover problems), được xác định bởi một ma trận $m \times n$ gồm các số $0$ và $1$: Ta muốn tìm mọi cách chọn các hàng sao cho tổng của chúng bằng $(1, 1, \dots, 1)$. Mục tiêu của ta có thể là, chẳng hạn, phủ một bàn cờ vua bằng 32 quân đô-mi-nô, giống như

![Phương trình (127): Ba cách phủ đô-mi-nô của một bàn cờ vua](../../assets/vol4a/eq_07_1_4_127.png)
$$
\tag{127}
$$

Đây là một bài toán phủ chính xác có ma trận gồm $8 \times 8 = 64$ cột, mỗi cột cho một ô; có $2 \times 7 \times 8 = 112$ hàng, mỗi hàng cho một cặp ô kề nhau:
$$
\left(\begin{array}{c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c}
1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & \dots & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
& & & & & & \vdots & & & & & & & & & & & & \vdots & & & & & & \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \dots & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 1
\end{array}\right). \tag{128}
$$
Gọi biến $x_j$ biểu diễn việc chọn (hoặc không chọn) hàng $j$. Như vậy ba nghiệm trong (127) có $(x_1, x_2, x_3, x_4, \dots, x_{110}, x_{111}, x_{112}) = (1, 0, 0, 0, \dots, 1, 0, 1)$, $(1, 0, 0, 0, \dots, 1, 0, 1)$, và $(0, 1, 0, 1, \dots, 1, 0, 0)$, tương ứng. Nhìn chung, các nghiệm của một bài toán phủ chính xác được biểu diễn bởi hàm
$$
f(x_1, \dots, x_m) = \bigwedge_{j=1}^n S_1(X_j) = \bigwedge_{j=1}^n \bigl[\nu X_j = 1\bigr], \tag{129}
$$
trong đó $X_j = \{x_i \mid a_{ij} = 1\}$ và $(a_{ij})$ là ma trận đã cho.

ZDD cho bài toán xếp đô-mi-nô trên bàn cờ vua hóa ra chỉ có $Z(f) = 2300$ nút, mặc dù $f$ có tới $m = 112$ biến trong trường hợp này. Ta có thể dùng nó để chứng minh rằng có đúng 12,988,816 cách phủ như (127).

<!-- [Vol. 4A | Book Page 252 | PDF Page 269] -->
<a id="page-252"></a>

Tương tự, ta có thể khảo sát những kiểu phủ kỳ lạ hơn. Chẳng hạn, trong

![Phương trình (130): Bàn cờ vua được phủ bằng các quân mô-nô-mi-nô, đô-mi-nô và trô-mi-nô](../../assets/vol4a/eq_07_1_4_130.png)
$$
\tag{130}
$$

một bàn cờ vua đã được phủ bằng các quân mô-nô-mi-nô, đô-mi-nô, và/hoặc trô-mi-nô — nghĩa là, bằng các mảnh liên thông theo nước đi quân xe mà mỗi mảnh có một, hai, hoặc ba ô. Có đúng 92,109,458,286,284,989,468,604 cách để làm điều này(!); và ta có thể tính con số đó gần như tức thì, chỉ thực hiện khoảng 75 megamem tính toán, bằng cách lập một ZDD có kích thước 512,227 trên 468 biến.

Một thuật toán đặc biệt có thể được thiết kế để tìm ZDD cho bất kỳ bài toán phủ chính xác cho trước nào; hoặc ta có thể tổng hợp kết quả bằng cách sử dụng (129). Xem bài tập 212.

Nhân tiện, bài toán phủ đô-mi-nô như trong (127) tương đương với việc tìm các cặp ghép hoàn hảo (perfect matchings) của đồ thị lưới $P_8 \mathbin{\square} P_8$, vốn là đồ thị hai phía. Ta sẽ thấy trong Mục 7.5.1 rằng có sẵn các thuật toán hiệu quả giúp nghiên cứu các cặp ghép hoàn hảo trên những đồ thị quá lớn không thể xử lý bằng các kỹ thuật BDD/ZDD. Trên thực tế, thậm chí còn có một công thức tường minh cho số cách phủ đô-mi-nô của một lưới $m \times n$. Ngược lại, các phép phủ tổng quát như (130) rơi vào một phạm trù rộng hơn gồm các bài toán siêu đồ thị mà các phương pháp thời gian đa thức khó có thể tồn tại khi $m, n \to \infty$.

![Bàn cờ vua bị cắt góc được phủ bằng 30 quân đô-mi-nô](../../assets/vol4a/fig_07_1_4_mutilated_chessboard.png)

Một biến thể thú vị của việc phủ đô-mi-nô được gọi là "bàn cờ vua bị cắt góc" (mutilated chessboard) đã được xem xét bởi Max Black trong cuốn sách *Critical Thinking* (1946) của ông, trang 142 và 394: Giả sử ta cắt bỏ hai góc đối diện của bàn cờ vua, và cố gắng phủ các ô còn lại bằng 31 quân đô-mi-nô. Rất dễ đặt được 30 quân, ví dụ như hình minh họa ở đây; nhưng rồi ta bị kẹt. Thật vậy, nếu ta xét bài toán phủ chính xác $108 \times 62$ tương ứng, nhưng bỏ qua hai ràng buộc cuối cùng của (129), ta thu được một ZDD với 1224 nút mà từ đó ta có thể suy ra rằng có 324,480 cách chọn các hàng có tổng bằng $(1, 1, \dots, 1, 1, *, *)$. Nhưng mỗi nghiệm trong số đó đều có ít nhất hai số $1$ ở cột 61; do đó ZDD suy biến thành $\boxed{\perp}$ sau khi ta thực hiện phép hội (AND) thêm ràng buộc $[\nu X_{61} = 1]$. ("Tư duy phản biện" giải thích lý do tại sao; xem bài tập 213.) Ví dụ này nhắc nhở chúng ta rằng (i) kích thước của ZDD hoặc BDD cuối cùng trong một phép tính có thể nhỏ hơn rất nhiều so với thời gian cần thiết để tính ra nó; và (ii) sử dụng bộ não của chúng ta có thể tiết kiệm được hàng đống chu kỳ máy tính.

**ZDD làm từ điển.** Bây giờ hãy chuyển hướng, để lưu ý rằng ZDD cũng mang lại lợi thế trong các ứng dụng có sắc thái hoàn toàn khác. Chẳng hạn, ta có thể dùng chúng để biểu diễn *các từ tiếng Anh gồm năm chữ cái*, tập hợp $\text{WORDS}(5757)$ từ Stanford GraphBase được thảo luận ở gần đầu chương này. Một cách để làm điều này là xét hàm $f(x_1, \dots, x_{25})$ được định nghĩa bằng $1$ khi và chỉ khi năm số $(x_1\dots x_5)_2$, $(x_6\dots x_{10})_2$, $\dots$, $(x_{21}\dots x_{25})_2$ mã hóa các chữ cái của một từ tiếng Anh, trong đó $\texttt{a} = (00001)_2$, $\dots$, $\texttt{z} = (11010)_2$.

<!-- [Vol. 4A | Book Page 253 | PDF Page 270] -->
<a id="page-253"></a>

Ví dụ, $f(0, 0, 1, 1, 1, 0, 1, 1, 1, 1, 0, 1, 1, 1, 1, 0, 0, 1, 1, 0, 1, 1, 0, 0, x_{25}) = x_{25}$. Hàm 25 biến này có $Z(f) = 6233$ nút — không tệ chút nào, vì nó biểu diễn 5757 từ.

Tất nhiên ta đã nghiên cứu nhiều cách khác để biểu diễn 5757 từ trong Chương 6. Cách tiếp cận ZDD không phải là đối thủ của cây nhị phân hay trie hay bảng băm, khi ta chỉ đơn thuần muốn thực hiện các tìm kiếm đơn giản. Nhưng với ZDD ta còn có thể truy xuất dữ liệu chỉ được chỉ định một phần, hoặc dữ liệu chỉ cần khớp xấp xỉ với một khóa; nhiều truy vấn phức tạp có thể được xử lý một cách dễ dàng.

Hơn nữa, ta không cần phải lo lắng quá nhiều về việc có rất nhiều biến khi sử dụng ZDD. Thay vì làm việc với 25 biến $x_j$ được xét ở trên, ta cũng có thể biểu diễn những từ năm chữ cái đó như một hàm thưa $F(a_1, \dots, z_1, a_2, \dots, z_2, \dots, a_5, \dots, z_5)$ có $26 \times 5 = 130$ biến, trong đó biến $a_2$ (chẳng hạn) kiểm soát việc chữ cái thứ hai có phải là '$\texttt{a}$' hay không. Để chỉ ra rằng $\texttt{crazy}$ là một từ, ta cho $F$ nhận giá trị đúng khi $c_1 = r_2 = a_3 = z_4 = y_5 = 1$ và tất cả các biến khác bằng $0$. Một cách tương đương, ta coi $F$ là một họ bao gồm 5757 tập con $\{\texttt{w}_1, \texttt{h}_2, \texttt{i}_3, \texttt{c}_4, \texttt{h}_5\}$, $\{\texttt{t}_1, \texttt{h}_2, \texttt{e}_3, \texttt{r}_4, \texttt{e}_5\}$, v.v. Với 130 biến này, kích thước ZDD $Z(F)$ hóa ra chỉ là 5020 thay vì 6233.

Nhân tiện, $B(F)$ là 46,189 — lớn hơn chín lần so với $Z(F)$. Nhưng $B(f)/Z(f)$ chỉ là $8870/6233 \approx 1.4$ trong trường hợp 25 biến. Thế giới ZDD khác với thế giới BDD theo nhiều cách, mặc dù có các thuật toán tương tự và lý thuyết tương tự.

Một hệ quả của sự khác biệt này là nhu cầu về các phép toán nguyên thủy mới mà nhờ đó các họ tập con phức tạp có thể dễ dàng được xây dựng từ các họ sơ cấp. Lưu ý rằng tập con đơn giản $\{\texttt{f}_1, \texttt{u}_2, \texttt{n}_3, \texttt{n}_4, \texttt{y}_5\}$ thực chất là một hàm Boole cực kỳ dài dòng:
$$
\bar{a}_1 \wedge \dots \wedge \bar{e}_1 \wedge f_1 \wedge \bar{g}_1 \wedge \dots \wedge \bar{t}_2 \wedge u_2 \wedge \bar{v}_2 \wedge \dots \wedge \bar{x}_5 \wedge y_5 \wedge \bar{z}_5, \tag{131}
$$
một minterm gồm 130 biến Boole. Bài tập 203 thảo luận về một *đại số họ* (family algebra) quan trọng, qua đó tập con đó được biểu diễn tự nhiên hơn nhiều dưới dạng '$\texttt{f}_1 \sqcup \texttt{u}_2 \sqcup \texttt{n}_3 \sqcup \texttt{n}_4 \sqcup \texttt{y}_5$'. Với đại số họ, ta có thể dễ dàng mô tả và tính toán nhiều bộ sưu tập thú vị gồm các từ và các mảnh từ (xem bài tập 222).

**ZDD để biểu diễn các đường đi đơn.** Một mối liên hệ quan trọng giữa các đồ thị có hướng, không có chu trình (dag) tùy ý và một lớp ZDD đặc biệt được minh họa trong Hình 28. Khi mọi đỉnh nguồn của dag có bậc ra bằng 1 và mọi đỉnh thu có bậc vào bằng 1, thì ZDD cho tất cả các đường đi có hướng từ một đỉnh nguồn tới một đỉnh thu về cơ bản có cùng "hình dạng" với dag ban đầu. Các biến trong ZDD này là *các cung* của dag, theo một thứ tự tô-pô thích hợp. (Xem bài tập 224.)

![Hình 28. Một dag, và ZDD cho các đường đi từ nguồn tới đích của nó.](../../assets/vol4a/fig_07_28.png)

**Hình 28.** Một dag, và ZDD cho các đường đi từ nguồn tới đích của nó. Các cung của dag tương ứng với các đỉnh của ZDD. Tất cả các nhánh đi tới $\boxed{\perp}$ đã được lược bỏ khỏi ZDD để thể hiện rõ hơn những nét tương đồng về cấu trúc.

<!-- [Vol. 4A | Book Page 254 | PDF Page 271] -->
<a id="page-254"></a>

Ta cũng có thể sử dụng ZDD để biểu diễn các đường đi đơn trong một đồ thị *vô hướng*. Ví dụ, có 12 cách để đi từ góc trên bên trái của một lưới $3 \times 3$ tới góc dưới bên phải, mà không đi qua bất kỳ điểm nào hai lần:

![Đồ thị lưới 3x3](../../assets/vol4a/fig_07_1_4_grid3x3.png)

![Phương trình (132): 12 đường đi đơn trên lưới 3x3](../../assets/vol4a/eq_07_1_4_132.png)
$$
\tag{132}
$$

![ZDD cho các đường đi đơn của (132)](../../assets/vol4a/fig_07_1_4_paths_zdd.png)

Các đường đi này có thể được biểu diễn bởi ZDD hiển thị ở bên phải, vốn đặc trưng hóa mọi tập hợp gồm các cạnh thích hợp. Ví dụ, ta thu được đường đi đầu tiên bằng cách đi theo các nhánh $\text{HI}$ tại $\textcircled{13}$, $\textcircled{36}$, $\textcircled{68}$, và $\textcircled{89}$ của ZDD. (Giống như trong Hình 28, sơ đồ này đã được đơn giản hóa bằng cách lược bỏ tất cả các nhánh $\text{LO}$ không thú vị chỉ đơn thuần đi tới $\boxed{\perp}$.) Tất nhiên ZDD này không phải là một cách thực sự tuyệt vời để biểu diễn (132), bởi vì họ đường đi đó chỉ có 12 phần tử. Nhưng trên lưới lớn hơn $P_8 \mathbin{\square} P_8$, số lượng đường đi đơn từ góc này sang góc kia hóa ra lên tới 789,360,053,252; và tất cả chúng có thể được biểu diễn bởi một ZDD có tối đa 33580 nút. Bài tập 225 giải thích cách xây dựng một ZDD như vậy một cách nhanh chóng.

Một thuật toán tương tự, được thảo luận trong bài tập 226, xây dựng một ZDD biểu diễn tất cả *các chu trình* của một đồ thị cho trước. Với một ZDD có kích thước 22275, ta có thể suy ra rằng $P_8 \mathbin{\square} P_8$ có đúng 603,841,648,931 chu trình đơn. ZDD này rất có thể cung cấp cách tốt nhất để biểu diễn tất cả các chu trình đó bên trong máy tính, và là cách tốt nhất để sinh chúng một cách có hệ thống nếu muốn.

Cùng những ý tưởng đó hoạt động tốt với các đồ thị từ "thế giới thực" vốn không có cấu trúc toán học gọn gàng. Ví dụ, ta có thể dùng chúng để trả lời một câu hỏi được Randal Bryant đặt ra cho tác giả vào năm 2008: "Giả sử tôi muốn thực hiện một chuyến lái xe du lịch vòng quanh Lục địa Hoa Kỳ, ghé thăm tất cả các tòa nhà quốc hội tiểu bang (state capitols), và chỉ đi qua mỗi bang đúng một lần. Tôi nên đi theo lộ trình nào để cực tiểu hóa tổng quãng đường?" Sơ đồ dưới đây cho thấy khoảng cách ngắn nhất giữa các thành phố thủ phủ láng giềng, khi giới hạn ở các hành trình cục bộ mà mỗi hành trình chỉ đi qua đúng một ranh giới tiểu bang:

![Phương trình (133): Khoảng cách ngắn nhất giữa các thủ phủ tiểu bang Hoa Kỳ láng giềng](../../assets/vol4a/eq_07_1_4_133.png)
$$
\tag{133}
$$

Bài toán đặt ra là chọn một tập con của các cạnh này sao cho tạo thành một đường đi Hamilton có tổng độ dài nhỏ nhất.

<!-- [Vol. 4A | Book Page 255 | PDF Page 272] -->
<a id="page-255"></a>

Mọi đường đi Hamilton trong đồ thị này rõ ràng phải bắt đầu hoặc kết thúc tại Augusta, Maine ($\texttt{ME}$). Giả sử ta bắt đầu ở Sacramento, California ($\texttt{CA}$). Tiến hành như trên, ta có thể tìm một ZDD đặc trưng hóa tất cả các đường đi từ $\texttt{CA}$ tới $\texttt{ME}$; ZDD này hóa ra chỉ có 7850 nút, và nó nhanh chóng cho ta biết rằng có đúng 437,525,772,584 đường đi đơn khả dĩ từ $\texttt{CA}$ tới $\texttt{ME}$. Trên thực tế, hàm sinh theo số cạnh hóa ra là
$$
4z^{11} + 124z^{12} + 1539z^{13} + \dots + 33385461z^{46} + 2707075z^{47}; \tag{134}
$$
do đó những đường đi dài nhất như vậy là đường đi Hamilton, và có đúng 2,707,075 đường đi như thế. Hơn nữa, bài tập 227 chỉ ra cách xây dựng một ZDD nhỏ hơn, có kích thước 4726, chỉ mô tả riêng các đường đi Hamilton từ $\texttt{CA}$ tới $\texttt{ME}$.

Ta có thể lặp lại thí nghiệm này cho từng bang khác thay cho California. (À, điểm xuất phát tốt hơn hết nên nằm ngoài vùng New England, nếu ta muốn đi qua được New York, vốn là một điểm khớp của đồ thị này.) Ví dụ, có 483,194 đường đi Hamilton từ $\texttt{NJ}$ tới $\texttt{ME}$. Nhưng bài tập 228 chỉ ra cách xây dựng một ZDD *duy nhất* có kích thước 28808 cho họ tất cả các đường đi Hamilton từ $\texttt{ME}$ tới *bất kỳ* bang kết thúc nào khác — trong đó có tổng cộng 68,656,026 đường đi. Câu trả lời cho bài toán của Bryant giờ đây bật ra ngay lập tức, thông qua Thuật toán B. (Bạn đọc có thể thử tự tìm một lộ trình ngắn nhất bằng tay, trước khi lật sang bài tập 230 và khám phá ra câu trả lời tối ưu tuyệt đối.)

***ZDD và các nguyên nhân nguyên tố (prime implicants).** Cuối cùng, hãy xem xét một ứng dụng giàu tính gợi mở trong đó cả BDD và ZDD đều được sử dụng đồng thời.

Theo Định lý 7.1.1Q, mọi hàm Boole đơn điệu $f$ đều có một biểu diễn hai mức ngắn nhất duy nhất dưới dạng OR của các AND, được gọi là "dạng tuyển nguyên tố" (disjunctive prime form) của nó — tức là phép tuyển của tất cả các nguyên nhân nguyên tố của nó. Các nguyên nhân nguyên tố tương ứng với các điểm cực tiểu nơi $f(x) = 1$, cụ thể là các véc-tơ nhị phân $x$ mà tại đó ta có $f(x') = 1$ và $x' \subseteq x$ khi và chỉ khi $x' = x$. Chẳng hạn, nếu
$$
f(x_1, x_2, x_3) = x_1 \vee (x_2 \wedge x_3), \tag{135}
$$
thì các nguyên nhân nguyên tố của $f$ là $x_1$ và $x_2 \wedge x_3$, trong khi các nghiệm cực tiểu là $x_1 x_2 x_3 = 100$ và $011$. Các nghiệm cực tiểu này cũng có thể được biểu diễn thuận tiện dưới dạng $e_1$ và $e_2 \sqcup e_3$, sử dụng đại số họ (xem bài tập 203).

Tổng quát, $x_{i_1} \wedge \dots \wedge x_{i_s}$ là một nguyên nhân nguyên tố của một hàm đơn điệu $f$ khi và chỉ khi $e_{i_1} \sqcup \dots \sqcup e_{i_s}$ là một nghiệm cực tiểu của $f$. Do đó ta có thể coi các nguyên nhân nguyên tố $\text{PI}(f)$ của $f$ là họ các nghiệm cực tiểu của nó. Tuy nhiên, lưu ý rằng $x_{i_1} \wedge \dots \wedge x_{i_s} \subseteq x_{j_1} \wedge \dots \wedge x_{j_t}$ khi và chỉ khi $e_{i_1} \sqcup \dots \sqcup e_{i_s} \supseteq e_{j_1} \sqcup \dots \sqcup e_{j_t}$; vì vậy sẽ rất dễ gây nhầm lẫn nếu nói rằng một nguyên nhân nguyên tố này "chứa" một nguyên nhân nguyên tố khác. Thay vào đó, ta nói rằng cái ngắn hơn "hấp thụ" (absorbs) cái dài hơn.

Một hiện tượng kỳ lạ xuất hiện trong ví dụ (135): Sơ đồ ![BDD cho f và ZDD cho PI(f)](../../assets/vol4a/fig_07_1_4_p255_1.png) không chỉ là BDD cho $f$, mà nó còn là ZDD cho $\text{PI}(f)$! Tương tự, Hình 21 ở đầu mục này minh họa không chỉ BDD cho $\langle x_1 x_2 x_3 \rangle$ mà còn cả ZDD cho $\text{PI}(\langle x_1 x_2 x_3 \rangle)$. Mặt khác, đặt $g = (x_1 \wedge x_3) \vee x_2$. Khi đó BDD cho $g$ là ![BDD cho g](../../assets/vol4a/fig_07_1_4_p255_2.png) nhưng ZDD cho $\text{PI}(g)$ lại là ![ZDD cho PI(g)](../../assets/vol4a/fig_07_1_4_p255_3.png). Chuyện gì đang xảy ra ở đây vậy?

<!-- [Vol. 4A | Book Page 256 | PDF Page 273] -->
<a id="page-256"></a>

Chìa khóa để giải quyết bí ẩn này nằm ở cấu trúc đệ quy mà trên đó BDD và ZDD được xây dựng. Mọi hàm Boole đều có thể được biểu diễn dưới dạng
$$
f(x_1, \dots, x_n) = (\bar{x}_1?\; f_0 : f_1) = (\bar{x}_1 \wedge f_0) \vee (x_1 \wedge f_1), \tag{136}
$$
trong đó $f_c$ là giá trị của $f$ khi $x_1$ được thay bằng $c$. Khi $f$ đơn điệu ta cũng có $f = f_0 \vee (x_1 \wedge f_1)$, bởi vì $f_0 \subseteq f_1$. Nếu $f_0 \ne f_1$, BDD cho $f$ thu được bằng cách tạo một nút $\textcircled{1}$ có các nhánh $\text{LO}$ và $\text{HI}$ trỏ tới các BDD cho $f_0$ và $f_1$. Tương tự, không khó để thấy rằng các nguyên nhân nguyên tố của $f$ là
$$
\text{PI}(f) = \text{PI}(f_0) \cup \bigl(e_1 \sqcup (\text{PI}(f_1) \setminus \text{PI}(f_0))\bigr). \tag{137}
$$
(Xem bài tập 253.) Đây là hệ thức đệ quy định nghĩa ZDD cho $\text{PI}(f)$, khi ta thêm các điều kiện dừng cho các hàm hằng: Các ZDD cho $\text{PI}(0)$ và $\text{PI}(1)$ là $\boxed{\perp}$ và $\boxed{\top}$.

Ta hãy nói rằng một hàm Boole $f$ là *ngọt* (sweet) nếu nó đơn điệu và nếu ZDD cho $\text{PI}(f)$ giống hệt như BDD cho $f$. Các hàm hằng rõ ràng là ngọt. Và tính ngọt khác hằng được đặc trưng hóa một cách dễ dàng:

**Định lý S.** *Một hàm Boole phụ thuộc vào $x_1$ là ngọt khi và chỉ khi các nguyên nhân nguyên tố của nó là $P \cup (x_1 \sqcup Q)$, trong đó $P$ và $Q$ là ngọt và độc lập với $x_1$, đồng thời mọi phần tử của $P$ đều bị hấp thụ bởi một phần tử nào đó của $Q$.*

*Chứng minh.* Xem bài tập 246. (Nói rằng "$P$ và $Q$ là ngọt" có nghĩa là mỗi họ trong chúng là một họ các nguyên nhân nguyên tố xác định một hàm Boole ngọt.) $\blacksquare$

**Hệ quả S.** *Hàm liên thông của bất kỳ đồ thị nào cũng là hàm ngọt.*

*Chứng minh.* Các nguyên nhân nguyên tố của hàm liên thông $f$ là các cây khung của đồ thị. Mọi cây khung không chứa cung $x_1$ đều có ít nhất một cây con sẽ trở thành cây khung khi cung $x_1$ được thêm vào nó. Hơn nữa, tất cả các hàm con của $f$ đều là các hàm liên thông của các đồ thị nhỏ hơn. $\blacksquare$

Như vậy, ví dụ, BDD trong Hình 22, vốn xác định tất cả 431 đồ thị con liên thông của $P_3 \mathbin{\square} P_3$, cũng chính là ZDD xác định tất cả 192 cây khung của nó.

Dù $f$ có ngọt hay không, ta đều có thể sử dụng (137) để tính ZDD cho $\text{PI}(f)$ bất cứ khi nào $f$ đơn điệu. Khi làm điều này, thực tế ta có thể cho các nút BDD và các nút ZDD *cùng tồn tại* trong cùng một cơ sở dữ liệu lớn: Hai nút có các trường $(\text{V}, \text{LO}, \text{HI})$ giống hệt nhau hoàn toàn có thể chỉ xuất hiện một lần trong bộ nhớ, mặc dù chúng có thể mang ý nghĩa hoàn toàn khác nhau trong các ngữ cảnh khác nhau. Ta sử dụng một thủ tục để tổng hợp $f \wedge \bar{g}$ khi $f$ và $g$ trỏ tới các BDD, và một thủ tục khác để tạo $f \setminus g$ khi $f$ và $g$ trỏ tới các ZDD; sẽ không có rắc rối nào nảy sinh nếu các thủ tục này tình cờ dùng chung các nút, miễn là các biến không bị sắp xếp lại. (Tất nhiên các bản ghi nhớ cache phải phân biệt các dữ kiện BDD với các dữ kiện ZDD khi ta làm điều này.)

Ví dụ, bài tập 7.1.1–67 định nghĩa một lớp thú vị gồm các hàm tự đối ngẫu được gọi là các hàm $Y$, và BDD cho $Y_{12}$ (vốn là một hàm của 91 biến) có 748,416 nút. Hàm này có 2,178,889,774 nguyên nhân nguyên tố; thế nhưng $Z(\text{PI}(Y_{12}))$ chỉ là 217,388. (Ta có thể tìm ZDD này với chi phí tính toán khoảng 13 gigamem và 660 megabyte.)

<!-- [Vol. 4A | Book Page 257 | PDF Page 274] -->
<a id="page-257"></a>

**Sơ lược lịch sử.** Những hạt giống của sơ đồ quyết định nhị phân đã được gieo một cách ngầm định bởi Claude Shannon [*Trans. Amer. Inst. Electrical Engineers* **57** (1938), 713–723], trong các hình minh họa của ông về mạng tiếp điểm rơ-le. Mục 4 của bài báo đó đã chỉ ra rằng bất kỳ hàm Boole đối xứng nào của $n$ biến đều có một BDD với tối đa $\binom{n+1}{2}$ nút nhánh. Shannon thích làm việc với đại số Boole hơn; nhưng C. Y. Lee, trong *Bell System Tech. J.* **38** (1959), 985–999, đã chỉ ra một số ưu điểm của thứ mà ông gọi là "các chương trình quyết định nhị phân" (binary-decision programs), bởi vì bất kỳ hàm $n$ biến nào cũng có thể được tính giá trị bằng cách thực thi tối đa $n$ lệnh rẽ nhánh trong một chương trình như vậy.

S. Akers đã đặt ra thuật ngữ "sơ đồ quyết định nhị phân" (binary decision diagrams) và theo đuổi các ý tưởng này xa hơn trong *IEEE Trans.* **C-27** (1978), 509–516. Ông đã chỉ ra cách thu được một BDD từ một bảng chân trị bằng cách làm việc từ dưới lên, hoặc từ các hàm con đại số bằng cách làm việc từ trên xuống. Ông đã giải thích cách đếm các đường đi từ một gốc tới $\boxed{\top}$ hoặc $\boxed{\perp}$, và nhận xét rằng các đường đi này phân hoạch khối lập phương $n$ chiều thành các khối lập phương con rời nhau.

Trong khi đó, một mô hình tính toán Boole rất giống như vậy đã nảy sinh trong các nghiên cứu lý thuyết về ô-tô-mát. Ví dụ, A. Cobham [*FOCS* **7** (1966), 78–87] đã liên hệ kích thước tối thiểu của các chương trình rẽ nhánh cho một dãy hàm $f_n(x_1, \dots, x_n)$ với độ phức tạp không gian của các máy Turing không đồng nhất tính toán dãy này. Đáng kể hơn, S. Fortune, J. Hopcroft, và E. M. Schmidt [*Lecture Notes in Comp. Sci.* **62** (1978), 227–240] đã xem xét "các lược đồ $B$ tự do" (free $B$-schemes), ngày nay được gọi là FBDD, trong đó không có biến Boole nào được kiểm tra hai lần trên bất kỳ đường đi nào (xem bài tập 35). Trong số các kết quả khác, họ đã đưa ra một thuật toán thời gian đa thức để kiểm tra xem $f = g$ hay không, khi biết các FBDD cho $f$ và $g$, miễn là ít nhất một trong các FBDD đó được sắp thứ tự nhất quán như trong một BDD. Lý thuyết về ô-tô-mát hữu hạn trạng thái, vốn có mối liên hệ mật thiết với cấu trúc BDD, cũng đang được phát triển; do đó một số nhà nghiên cứu đã làm việc trên các bài toán tương đương với việc phân tích kích thước, $B(f)$, cho các hàm $f$ khác nhau. (Xem bài tập 261.)

Toàn bộ công trình này đều mang tính khái niệm, chưa được cài đặt trong các chương trình máy tính, mặc dù các lập trình viên đã tìm ra những ứng dụng tốt cho các trie nhị phân và cây Patricia — vốn tương tự như BDD ngoại trừ việc chúng là cây thay vì là dag (xem Mục 6.3). Nhưng sau đó Randal E. Bryant đã khám phá ra rằng các sơ đồ quyết định nhị phân có tầm quan trọng to lớn trong thực tiễn khi chúng được yêu cầu phải vừa *rút gọn* (reduced) vừa *có thứ tự* (ordered). Bài báo giới thiệu chủ đề này của ông [*IEEE Trans.* **C-35** (1986), 677–691] trong nhiều năm đã trở thành bài báo được trích dẫn nhiều nhất trong toàn bộ ngành khoa học máy tính, bởi vì nó đã cách mạng hóa các cấu trúc dữ liệu được sử dụng để biểu diễn các hàm Boole.

Trong bài báo của mình, Bryant đã chỉ ra rằng BDD cho bất kỳ hàm nào về bản chất là duy nhất dưới các quy ước của ông, và hầu hết các hàm gặp phải trong thực tế đều có BDD với kích thước hợp lý. Ông đã trình bày các thuật toán hiệu quả để tổng hợp các BDD cho $f \wedge g$ và $f \oplus g$, v.v., từ các BDD cho $f$ và $g$. Ông cũng chỉ ra cách tính $x$ nhỏ nhất theo thứ tự từ điển sao cho $f(x) = 1$, v.v.

Lee, Akers, và Bryant đều lưu ý rằng nhiều hàm có thể cùng tồn tại một cách có lợi trong một cơ sở BDD, chia sẻ các hàm con chung của chúng. Một "gói phần mềm" hiệu năng cao cho các phép toán trên cơ sở BDD, được phát triển bởi K. S. Brace, R. L. Rudell, và R. E. Bryant [*ACM/IEEE Design Automation Conf.* **27** (1990), 40–45], đã ảnh hưởng mạnh mẽ đến tất cả các bản cài đặt bộ công cụ BDD về sau. Bryant đã tóm tắt những ứng dụng ban đầu của BDD trong *Computing Surveys* **24** (1992), 293–318.

<!-- [Vol. 4A | Book Page 258 | PDF Page 275] -->
<a id="page-258"></a>

Shin-ichi Minato đã giới thiệu ZDD vào năm 1993, như đã nêu ở trên, nhằm cải thiện hiệu năng trong các bài toán tổ hợp. Ông đã đưa ra một bài tổng kết nhìn lại các ứng dụng ZDD thời kỳ đầu trong *Software Tools for Technology Transfer* **3** (2001), 156–170.

Việc sử dụng các phương pháp Boole trong lý thuyết đồ thị được tiên phong bởi K. Maghout [*Comptes Rendus Acad. Sci.* **248** (Paris, 1959), 3522–3523], người đã chỉ ra cách biểu diễn các tập độc lập cực đại và các tập chi phối cực tiểu của bất kỳ đồ thị hay đồ thị có hướng nào dưới dạng các nguyên nhân nguyên tố của một hàm đơn điệu. Sau đó R. Fortet [*Cahiers du Centre d'Etudes Recherche Operationelle* **1**, 4 (1959), 5–36] đã xem xét các cách tiếp cận Boole cho hàng loạt bài toán khác; ví dụ, ông đã giới thiệu ý tưởng tô 4 màu một đồ thị bằng cách gán hai biến Boole cho mỗi đỉnh, như ta đã làm trong (73). P. Camion, cũng trên tạp chí đó [**2** (1960), 234–289], đã biến đổi các bài toán quy hoạch nguyên thành các bài toán tương đương trong đại số Boole, với hy vọng giải quyết chúng thông qua các kỹ thuật của logic ký hiệu. Công trình này đã được mở rộng bởi những người khác, đáng chú ý là P. L. Hammer và S. Rudeanu, mà cuốn sách *Boolean Methods in Operations Research* (Springer, 1968) của họ đã tóm tắt các ý tưởng đó. Tuy nhiên, thật không may, cách tiếp cận của họ đã lâm vào bế tắc, bởi vì không có kỹ thuật tốt nào cho tính toán Boole vào thời điểm đó. Những người ủng hộ các phương pháp Boole đã phải đợi cho đến khi BDD ra đời thì bài toán quy hoạch Boole tổng quát (7) mới có thể được giải quyết, nhờ Thuật toán B. Trường hợp đặc biệt của Thuật toán B trong đó mọi trọng số đều không âm đã được giới thiệu bởi B. Lin và F. Somenzi [*International Conf. Computer-Aided Design* **CAD-90** (IEEE, 1990), 88–91]. S. Minato [*Formal Methods in System Design* **10** (1997), 221–242] đã phát triển phần mềm tự động chuyển đổi các bất đẳng thức tuyến tính giữa các biến nguyên thành các BDD có thể thao tác thuận tiện, phần nào giống như những gì các nhà nghiên cứu của thập niên 1960 từng hy vọng sẽ làm được.

Bài toán kinh điển về việc tìm một DNF có kích thước tối thiểu cho một hàm cho trước cũng trở nên đơn giản hơn một cách ngoạn mục khi các phương pháp BDD được thấu hiểu. Các kỹ thuật mới nhất cho bài toán đó nằm ngoài phạm vi của cuốn sách này, nhưng Olivier Coudert đã đưa ra một bài tổng quan xuất sắc trong *Integration* **17** (1994), 97–140.

Một cuốn sách hay của Ingo Wegener, *Branching Programs and Binary Decision Diagrams* (SIAM, 2000), khảo sát kho tài liệu đồ sộ của chủ đề này, phát triển các nền tảng toán học một cách cẩn thận, và thảo luận nhiều cách thức mà theo đó các ý tưởng cơ bản đã được tổng quát hóa và mở rộng.

**Lời cảnh báo.** Ta đã thấy hàng tá ví dụ trong đó việc sử dụng BDD và/hoặc ZDD đã giúp giải quyết hàng loạt bài toán tổ hợp với hiệu quả đáng kinh ngạc, và các bài tập dưới đây chứa hàng tá ví dụ bổ sung nơi các phương pháp như vậy tỏa sáng. Nhưng cấu trúc BDD và ZDD hoàn toàn không phải là liều thuốc vạn năng; chúng chỉ là hai trong số các vũ khí trong kho khí giới của chúng ta. Chúng chủ yếu áp dụng cho các bài toán có nhiều nghiệm hơn mức có thể dễ dàng kiểm tra từng nghiệm một, những bài toán mà nghiệm của chúng có cấu trúc cục bộ cho phép các thuật toán của chúng ta chỉ phải xử lý tương đối ít bài toán con tại một thời điểm. Trong các mục sau của bộ sách *The Art of Computer Programming*, chúng ta sẽ nghiên cứu thêm các kỹ thuật bổ sung giúp chế ngự những kiểu bài toán tổ hợp khác.

<!-- [Vol. 4A | Book Page 259 | PDF Page 276] -->
<a id="page-259"></a>

### BÀI TẬP

- **► 1.** $[20]$ Hãy vẽ các BDD cho tất cả 16 hàm Boole $f(x_1, x_2)$. Kích thước của chúng là bao nhiêu?
- **► 2.** $[21]$ Hãy vẽ một dag phẳng có mười sáu đỉnh, mỗi đỉnh là gốc của một trong 16 BDD ở bài tập 1.
- **3.** $[16]$ Có bao nhiêu hàm Boole $f(x_1, \dots, x_n)$ có kích thước BDD bằng 3 hoặc nhỏ hơn?
- **4.** $[21]$ Giả sử ba trường $\begin{array}{|c|c|c|}\hline \texttt{V} & \texttt{LO} & \texttt{HI} \\\hline\end{array}$ đã được đóng gói vào một từ máy 64 bit $x$, trong đó $\texttt{V}$ chiếm 8 bit và hai trường còn lại mỗi trường chiếm 28 bit. Hãy chỉ ra rằng năm lệnh thao tác bit sẽ biến đổi $x \mapsto x'$, trong đó $x'$ bằng $x$ ngoại trừ việc giá trị $\texttt{LO}$ hoặc $\texttt{HI}$ bằng $0$ được đổi thành $1$ và ngược lại. (Lặp lại phép toán này trên mọi nút nhánh $x$ của một BDD cho $f$ sẽ tạo ra BDD cho hàm bù, $\bar{f}$.)
- **5.** $[20]$ Nếu bạn lấy BDD cho $f(x_1, \dots, x_n)$ và hoán đổi các con trỏ $\text{LO}$ và $\text{HI}$ của mọi nút, đồng thời hoán đổi hai nút thu $\boxed{\perp} \leftrightarrow \boxed{\top}$, thì bạn thu được gì?
- **6.** $[10]$ Đặt $g(x_1, x_2, x_3, x_4) = f(x_4, x_3, x_2, x_1)$, trong đó $f$ có BDD trong (6). Bảng chân trị của $g$ là gì, và các hạt cườm của nó là gì?
- **7.** $[21]$ Cho một hàm Boole $f(x_1, \dots, x_n)$, đặt
  $$
  g_k(x_0, x_1, \dots, x_n) = f(x_0, \dots, x_{k-2}, x_{k-1} \vee x_k, x_{k+1}, \dots, x_n) \qquad \text{với } 1 \le k \le n.
  $$
  Hãy tìm một mối quan hệ đơn giản giữa (a) các bảng chân trị và (b) các BDD của $f$ và $g_k$.
- **8.** $[22]$ Giải bài tập 7 với $x_{k-1} \oplus x_k$ thay cho $x_{k-1} \vee x_k$.
- **9.** $[16]$ Cho BDD của một hàm $f(x) = f(x_1, \dots, x_n)$, được biểu diễn tuần tự như trong (8), hãy giải thích cách xác định $x$ lớn nhất theo thứ tự từ điển sao cho $f(x) = 0$.
- **► 10.** $[21]$ Cho hai BDD xác định các hàm Boole $f$ và $f'$, được biểu diễn tuần tự như trong (8) và (10), hãy thiết kế một thuật toán kiểm tra $f = f'$.
- **11.** $[20]$ Thuật toán C có cho câu trả lời đúng không nếu nó được áp dụng cho một sơ đồ quyết định nhị phân (a) có thứ tự nhưng không rút gọn? (b) rút gọn nhưng không có thứ tự?
- **► 12.** $[M21]$ Một *hạt nhân* (kernel) của một đồ thị có hướng là một tập hợp các đỉnh $K$ sao cho
  $$
  \begin{aligned}
  v \in K \quad &\text{kéo theo} \quad v \not\longrightarrow u \text{ với mọi } u \in K; \\
  v \notin K \quad &\text{kéo theo} \quad v \longrightarrow u \text{ với một } u \in K \text{ nào đó.}
  \end{aligned}
  $$
  - **a)** Hãy chỉ ra rằng khi đồ thị có hướng là một đồ thị thông thường (nghĩa là, khi $u \longrightarrow v$ khi và chỉ khi $v \longrightarrow u$), một hạt nhân cũng chính là một tập độc lập cực đại.
  - **b)** Hãy mô tả các hạt nhân của chu trình *có hướng* $C_n^{\rightarrow}$.
  - **c)** Chứng minh rằng một đồ thị có hướng không có chu trình có một hạt nhân *duy nhất*.
- **13.** $[M15]$ Khái niệm hạt nhân của đồ thị có liên hệ như thế nào với khái niệm (a) một clique cực đại? (b) một phủ đỉnh cực tiểu?
- **14.** $[M24]$ Các BDD cho (a) tất cả các tập độc lập của đồ thị chu trình $C_n$, và (b) tất cả các hạt nhân của $C_n$, khi $n \ge 3$, có kích thước chính xác là bao nhiêu? (Đánh số các đỉnh như trong (12).)
- **15.** $[M23]$ $C_n$ có bao nhiêu (a) tập độc lập và (b) hạt nhân, khi $n \ge 3$?
- **► 16.** $[22]$ Hãy thiết kế một thuật toán lần lượt sinh tất cả các véc-tơ $x_1\dots x_n$ sao cho $f(x_1, \dots, x_n) = 1$, khi biết một BDD cho $f$.
- **17.** $[32]$ Nếu có thể, hãy cải tiến thuật toán của bài tập 16 sao cho thời gian chạy của nó là $O(B(f)) + O(N)$ khi có $N$ nghiệm.
- **18.** $[13]$ Hãy chạy thử Thuật toán B với BDD (8) và $(w_1, \dots, w_4) = (1, -2, -3, 4)$.

<!-- [Vol. 4A | Book Page 260 | PDF Page 277] -->
<a id="page-260"></a>

- **19.** $[20]$ Các giá trị lớn nhất và nhỏ nhất khả dĩ của biến $m_k$ trong Thuật toán B là bao nhiêu, chỉ dựa trên các trọng số $(w_1, \dots, w_n)$ chứ không dựa trên bất kỳ chi tiết nào của hàm $f$?
- **20.** $[15]$ Hãy nghĩ ra một cách nhanh chóng để tính các trọng số Thue–Morse (15) với $1 \le j \le n$.
- **21.** $[05]$ Thuật toán B có thể *cực tiểu hóa* $w_1 x_1 + \dots + w_n x_n$, thay vì cực đại hóa nó không?
- **► 22.** $[M21]$ Giả sử bước B3 đã được đơn giản hóa sao cho '$W_{v+1} - W_{v_l}$' và '$W_{v+1} - W_{v_h}$' bị loại bỏ khỏi các công thức. Hãy chứng minh rằng thuật toán sẽ vẫn hoạt động đúng, khi được áp dụng cho các BDD biểu diễn các hạt nhân của đồ thị.
- **► 23.** $[M20]$ Tất cả các đường đi từ gốc của BDD trong Hình 22 tới $\boxed{\top}$ đều có đúng tám cung nét liền. Tại sao điều này không phải là một sự trùng hợp ngẫu nhiên?
- **24.** $[M22]$ Giả sử mười hai trọng số $(w_{12}, w_{13}, \dots, w_{89})$ đã được gán cho các cạnh của lưới trong Hình 22. Hãy giải thích cách tìm một cây khung nhỏ nhất trong đồ thị đó (cụ thể là, một cây khung mà các cạnh của nó có tổng trọng số nhỏ nhất), bằng cách áp dụng Thuật toán B cho BDD được hiển thị ở đó.
- **25.** $[M20]$ Hãy sửa đổi Thuật toán C sao cho nó tính hàm sinh cho các nghiệm của $f(x_1, \dots, x_n) = 1$, cụ thể là $G(z) = \sum_{x_1=0}^1 \dots \sum_{x_n=0}^1 z^{x_1 + \dots + x_n} f(x_1, \dots, x_n)$.
- **26.** $[M20]$ Hãy sửa đổi Thuật toán C sao cho nó tính đa thức độ tin cậy (reliability polynomial) ứng với các xác suất cho trước, cụ thể là
  $$
  F(p_1, \dots, p_n) = \sum_{x_1=0}^1 \dots \sum_{x_n=0}^1 (1 - p_1)^{1-x_1} p_1^{x_1} \dots (1 - p_n)^{1-x_n} p_n^{x_n} f(x_1, \dots, x_n).
  $$
- **► 27.** $[M26]$ Giả sử $F(p_1, \dots, p_n)$ và $G(p_1, \dots, p_n)$ là các đa thức độ tin cậy cho các hàm Boole $f(x_1, \dots, x_n)$ và $g(x_1, \dots, x_n)$, trong đó $f \ne g$. Gọi $q$ là một số nguyên tố, và chọn các số nguyên ngẫu nhiên độc lập $q_1, \dots, q_n$, phân phối đều trong khoảng $0 \le q_k < q$. Hãy chứng minh rằng $F(q_1, \dots, q_n) \bmod q \ne G(q_1, \dots, q_n) \bmod q$ với xác suất $\ge (1 - 1/q)^n$. (Đặc biệt, nếu $n = 1000$ và $q = 2^{31} - 1$, các hàm khác nhau dẫn đến các "giá trị băm" khác nhau theo lược đồ này với xác suất ít nhất là $0.9999995$.)
- **28.** $[M16]$ Gọi $F(p)$ là giá trị của đa thức độ tin cậy $F(p_1, \dots, p_n)$ khi $p_1 = \dots = p_n = p$. Hãy chỉ ra rằng rất dễ tính $F(p)$ từ hàm sinh $G(z)$.
- **29.** $[HM20]$ Hãy sửa đổi Thuật toán C sao cho nó tính đa thức độ tin cậy $F(p)$ của bài tập 28 và cả đạo hàm $F'(p)$ của nó, khi biết $p$ và BDD cho $f$.
- **► 30.** $[M21]$ Đa thức độ tin cậy là tổng, lấy trên tất cả các nghiệm của $f(x_1, \dots, x_n) = 1$, của các đóng góp từ mọi "minterm" $(1 - p_1)^{1-x_1} p_1^{x_1} \dots (1 - p_n)^{1-x_n} p_n^{x_n}$. Hãy giải thích cách tìm một nghiệm $x_1\dots x_n$ có đóng góp vào tổng độ tin cậy là lớn nhất, khi biết một BDD cho $f$ và một dãy các xác suất $(p_1, \dots, p_n)$.
- **31.** $[M21]$ Hãy sửa đổi Thuật toán C sao cho nó tính bảng chân trị khai triển đầy đủ (fully elaborated truth table) của $f$, hình thức hóa thủ tục mà nhờ đó (24) đã thu được từ Hình 21.
- **► 32.** $[M20]$ Những cách diễn giải nào của '$\circ$', '$\bullet$', '$\perp$', '$\top$', '$\bar{x}_j$', và '$x_j$' sẽ làm cho thuật toán tổng quát của bài tập 31 chuyên biệt hóa thành các thuật toán của các bài tập 25, 26, 29, và 30?
- **► 33.** $[M22]$ Hãy chuyên biệt hóa bài tập 31 sao cho ta có thể tính hiệu quả
  $$
  \sum_{f(x)=1} (w_1 x_1 + \dots + w_n x_n) \qquad \text{và} \qquad \sum_{f(x)=1} (w_1 x_1 + \dots + w_n x_n)^2
  $$
  từ BDD của một hàm Boole $f(x) = f(x_1, \dots, x_n)$.

<!-- [Vol. 4A | Book Page 261 | PDF Page 278] -->
<a id="page-261"></a>

- **34.** $[M25]$ Hãy chuyên biệt hóa bài tập 31 sao cho ta có thể tính hiệu quả
  $$
  \max\bigl\{\max_{1\le k\le n} (w_1 x_1 + \dots + w_{k-1} x_{k-1} + w_k' x_k + w_{k+1} x_{k+1} + \dots + w_n x_n + w_k'') \;\big|\; f(x) = 1\bigr\}
  $$
  từ BDD của $f$, khi biết $3n$ trọng số tùy ý $(w_1, \dots, w_n, w_1', \dots, w_n', w_1'', \dots, w_n'')$.
- **► 35.** $[22]$ Một *sơ đồ quyết định nhị phân tự do* (free binary decision diagram - FBDD) là một sơ đồ quyết định nhị phân chẳng hạn như

  ![Ví dụ FBDD trong bài tập 35](../../assets/vol4a/fig_07_1_4_ex35.png)

  trong đó các biến rẽ nhánh không nhất thiết phải xuất hiện theo bất kỳ thứ tự cụ thể nào, nhưng không có biến nào được phép xuất hiện quá một lần trên bất kỳ đường đi xuống nào từ gốc. (Một FBDD là "tự do" theo nghĩa mọi đường đi trong dag đều khả dĩ: Không có nhánh nào ràng buộc nhánh khác.)
  - **a)** Hãy thiết kế một thuật toán để kiểm chứng xem một sơ đồ được cho là FBDD có thực sự tự do hay không.
  - **b)** Hãy chỉ ra rằng rất dễ tính đa thức độ tin cậy $F(p_1, \dots, p_n)$ của một hàm Boole $f(x_1, \dots, x_n)$, khi biết $(p_1, \dots, p_n)$ và một FBDD xác định $f$, đồng thời tính số nghiệm của $f(x_1, \dots, x_n) = 1$.
- **36.** $[25]$ Bằng cách mở rộng bài tập 31, hãy giải thích cách tính bảng chân trị khai triển cho bất kỳ FBDD cho trước nào, nếu các toán tử trừu tượng $\circ$ và $\bullet$ có tính giao hoán cũng như phân phối và kết hợp. (Như vậy ta có thể tìm các nghiệm tối ưu giống như trong Thuật toán B, hoặc giải các bài toán như trong các bài tập 30 và 33, với FBDD cũng như với BDD.)
- **37.** $[M20]$ (R. L. Rivest và J. Vuillemin, 1976.) Một hàm Boole $f(x_1, \dots, x_n)$ được gọi là *lẩn tránh* (evasive) nếu mọi FBDD cho $f$ đều chứa một đường đi xuống có độ dài $n$. Gọi $G(z)$ là hàm sinh cho $f$, như trong bài tập 25. Hãy chứng minh rằng $f$ là lẩn tránh nếu $G(-1) \ne 0$.
- **► 38.** $[27]$ Gọi $I_{s-1}, \dots, I_0$ là các lệnh rẽ nhánh xác định một hàm Boole khác hằng $f(x_1, \dots, x_n)$ như trong (8) và (10). Hãy thiết kế một thuật toán tính các biến trạng thái $t_1\dots t_n$, trong đó
  $$
  t_j = \begin{cases}
  +1, & \text{nếu } f(x_1, \dots, x_n) = 1 \text{ bất cứ khi nào } x_j = 1; \\
  -1, & \text{nếu } f(x_1, \dots, x_n) = 1 \text{ bất cứ khi nào } x_j = 0; \\
  0, & \text{trong trường hợp ngược lại.}
  \end{cases}
  $$
  (Nếu $t_1\dots t_n \ne 0\dots 0$, hàm $f$ do đó có tính *dẫn kênh* (canalizing) như được định nghĩa trong Mục 7.1.1.) Thời gian chạy của thuật toán của bạn phải là $O(n + s)$.
- **39.** $[M20]$ Kích thước của BDD cho hàm ngưỡng $[x_1 + \dots + x_n \ge k]$ là bao nhiêu?
- **► 40.** $[22]$ Gọi $g$ là "sự ngưng tụ" (condensation) của $f$ thu được bằng cách đặt $x_{k+1} \leftarrow x_k$ như trong (27).
  - **a)** Chứng minh rằng $B(g) \le B(f)$. [*Gợi ý:* Xét các bảng con và các hạt cườm.]
  - **b)** Giả sử $h$ thu được từ $f$ bằng cách đặt $x_{k+2} \leftarrow x_k$. Liệu $B(h) \le B(f)$ có đúng không?
- **41.** $[M25]$ Giả sử $n \ge 4$, hãy tìm kích thước BDD của các hàm ngưỡng Fibonacci (a) $\langle x_1^{F_1} x_2^{F_2} \dots x_{n-2}^{F_{n-2}} x_{n-1}^{F_{n-1}} x_n^{F_{n-2}} \rangle$ và (b) $\langle x_n^{F_1} x_{n-1}^{F_2} \dots x_3^{F_{n-2}} x_2^{F_{n-1}} x_1^{F_{n-2}} \rangle$.
- **42.** $[22]$ Hãy vẽ cơ sở BDD cho tất cả các hàm Boole đối xứng của 3 biến.
- **► 43.** $[22]$ $B(f)$ bằng bao nhiêu khi (a) $f(x_1, \dots, x_{2n}) = [x_1 + \dots + x_n = x_{n+1} + \dots + x_{2n}]$? (b) $f(x_1, \dots, x_{2n}) = [x_1 + x_3 + \dots + x_{2n-1} = x_2 + x_4 + \dots + x_{2n}]$?
- **► 44.** $[M32]$ Hãy xác định kích thước lớn nhất khả dĩ, $\Sigma_n$, của $B(f)$ khi $f$ là một hàm Boole đối xứng của $n$ biến.

<!-- [Vol. 4A | Book Page 262 | PDF Page 279] -->
<a id="page-262"></a>

- **45.** $[22]$ Hãy đưa ra các đặc tả chính xác cho các mô-đun Boole tính hàm ba-số-liên-tiếp (three-in-a-row) như trong (33) và (34), đồng thời chỉ ra rằng mạng được xác định tốt.
- **46.** $[M23]$ Kích thước BDD thực sự của hàm ba-số-liên-tiếp là bao nhiêu?
- **47.** $[M21]$ Hãy xây dựng và chứng minh một *mệnh đề đảo* của Định lý M: Mọi hàm Boole $f$ có BDD nhỏ đều có thể được cài đặt bởi một mạng các mô-đun hiệu quả.
- **48.** $[M22]$ Hãy cài đặt hàm bit trọng số ẩn (hidden weighted bit function) bằng một mạng các mô-đun giống như Hình 23, sử dụng $a_k = 2 + \lambda k$ và $b_k = 1 + \lambda(n - k)$ dây nối cho $1 \le k < n$. Từ Định lý B hãy kết luận rằng cận trên trong Định lý M không thể được cải thiện thành $\sum_{k=0}^n 2^{p(a_k, b_k)}$ với bất kỳ đa thức $p$ nào.
- **49.** $[20]$ Hãy vẽ cơ sở BDD cho các tập hợp hàm Boole đối xứng sau đây: (a) $\{S_{\ge k}(x_1, x_2, x_3, x_4) \mid 1 \le k \le 4\}$; (b) $\{S_k(x_1, x_2, x_3, x_4) \mid 0 \le k \le 4\}$.
- **50.** $[22]$ Hãy vẽ cơ sở BDD cho các hàm của màn hình hiển thị 7 thanh (7.1.2–(42)).
- **51.** $[22]$ Hãy mô tả cơ sở BDD cho phép cộng nhị phân khi các bit đầu vào được đánh số từ phải sang trái, cụ thể là $(f_{n+1} f_n f_{n-1}\dots f_1)_2 = (x_{2n-1}\dots x_3 x_1)_2 + (x_{2n}\dots x_4 x_2)_2$, thay vì từ trái sang phải như trong (35) và (36).
- **52.** $[20]$ Có một khía cạnh mà theo đó cơ sở BDD cho $m$ hàm $\{f_1, \dots, f_m\}$ thực sự không khác mấy so với một BDD chỉ có một gốc: Xét *hàm nối* (junction function) $J(u_1, \dots, u_n; v_1, \dots, v_n) = (u_1?\; v_1 : u_2?\; v_2 : \dots : u_n?\; v_n : 0)$, và đặt
  $$
  f(t_1, \dots, t_{m+1}, x_1, \dots, x_n) = J\bigl(t_1, \dots, t_{m+1}; f_1(x_1, \dots, x_n), \dots, f_m(x_1, \dots, x_n), 1\bigr),
  $$
  trong đó $(t_1, \dots, t_{m+1})$ là các biến "giả" mới, được đặt lên trước $(x_1, \dots, x_n)$ trong thứ tự. Hãy chỉ ra rằng $B(f)$ gần như bằng với kích thước của cơ sở BDD cho $\{f_1, \dots, f_m\}$.
- **► 53.** $[23]$ Hãy chạy thử Thuật toán R, khi nó được áp dụng cho sơ đồ quyết định nhị phân có bảy nút nhánh trong (2).
- **54.** $[17]$ Hãy xây dựng BDD của $f(x_1, \dots, x_n)$ từ bảng chân trị của $f$, trong $O(2^n)$ bước.
- **55.** $[M30]$ Hãy giải thích cách xây dựng "BDD tính liên thông" của một đồ thị (như Hình 22).
- **56.** $[20]$ Hãy sửa đổi Thuật toán R sao cho, thay vì đẩy các nút không cần thiết vào ngăn xếp $\texttt{AVAIL}$, nó tạo ra một BDD hoàn toàn mới, bao gồm các lệnh liên tiếp $I_{s-1}, \dots, I_1, I_0$ có dạng gọn $(\bar{v}_k?\; l_k : h_k)$ được giả định trong các Thuật toán B và C. (Các nút ban đầu đưa vào thuật toán sau đó có thể được tái chế đồng loạt.)
- **57.** $[25]$ Hãy chỉ định các hành động bổ sung cần thực hiện giữa bước R1 và R2 khi Thuật toán R được mở rộng để tính thu hẹp (restriction) của một hàm. Giả sử rằng $\texttt{FIX}[v] = t \in \{0, 1\}$ nếu biến $v$ được gán giá trị cố định $t$; ngược lại $\texttt{FIX}[v] < 0$.
- **58.** $[20]$ Chứng minh rằng sơ đồ "dung hợp" (melded) được xác định bằng cách sử dụng đệ quy (37) là rút gọn.
- **► 59.** $[M28]$ Cho $h(x_1, \dots, x_n)$ là một hàm Boole. Hãy mô tả BDD dung hợp $f \diamond g$ theo BDD cho $h$, khi (a) $f(x_1, \dots, x_{2n}) = h(x_1, \dots, x_n)$ và $g(x_1, \dots, x_{2n}) = h(x_{n+1}, \dots, x_{2n})$; (b) $f(x_1, x_2, \dots, x_{2n}) = h(x_1, x_3, \dots, x_{2n-1})$ và $g(x_1, x_2, \dots, x_{2n}) = h(x_2, x_4, \dots, x_{2n})$. [Trong cả hai trường hợp hiển nhiên ta có $B(f) = B(g) = B(h)$.]
- **60.** $[M22]$ Giả sử $f(x_1, \dots, x_n)$ và $g(x_1, \dots, x_n)$ có các hồ sơ tương ứng là $(b_0, \dots, b_n)$ và $(b_0', \dots, b_n')$, đồng thời gọi các tựa hồ sơ tương ứng của chúng là $(q_0, \dots, q_n)$ và $(q_0', \dots, q_n')$. Hãy chỉ ra rằng dung hợp $f \diamond g$ của chúng có $B(f \diamond g) \le \sum_{j=0}^n (q_j b_j' + b_j q_j' - b_j b_j')$ nút.
- **► 61.** $[M27]$ Nếu $\alpha$ và $\beta$ là các nút của các BDD tương ứng cho $f$ và $g$, hãy chứng minh rằng
  $$
  \text{bậc-vào}(\alpha \diamond \beta) \le \text{bậc-vào}(\alpha)\,\text{bậc-vào}(\beta)
  $$
  trong BDD dung hợp $f \diamond g$. (Hãy hình dung rằng gốc của một BDD có bậc vào bằng 1.)

<!-- [Vol. 4A | Book Page 263 | PDF Page 280] -->
<a id="page-263"></a>

- **► 62.** $[M21]$ Nếu $f(x) = \bigvee_{j=1}^{\lfloor n/2 \rfloor} (x_{2j-1} \wedge x_{2j})$ và $g(x) = (x_1 \wedge x_n) \vee \bigvee_{j=1}^{\lceil n/2 \rceil - 1} (x_{2j} \wedge x_{2j+1})$, thì các giá trị tiệm cận của $B(f)$, $B(g)$, $B(f \diamond g)$, và $B(f \vee g)$ khi $n \to \infty$ là bao nhiêu?
- **63.** $[M27]$ Đặt $f(x_1, \dots, x_n) = M_m(x_1 \oplus x_2, x_3 \oplus x_4, \dots, x_{2m-1} \oplus x_{2m}; x_{2m+1}, \dots, x_n)$ và $g(x_1, \dots, x_n) = M_m(x_2 \oplus x_3, \dots, x_{2m-2} \oplus x_{2m-1}, x_{2m}; \bar{x}_{2m+1}, \dots, \bar{x}_n)$, trong đó $n = 2m + 2^m$. $B(f)$, $B(g)$, và $B(f \wedge g)$ bằng bao nhiêu?
- **64.** $[M21]$ Ta có thể tính trung vị $\langle f_1 f_2 f_3 \rangle$ của ba hàm Boole bằng cách lập
  $$
  f_4 = f_1 \vee f_2, \qquad f_5 = f_1 \wedge f_2, \qquad f_6 = f_3 \wedge f_4, \qquad f_7 = f_5 \vee f_6.
  $$
  Khi đó $B(f_4) = O(B(f_1)B(f_2))$, $B(f_5) = O(B(f_1)B(f_2))$, $B(f_6) = O(B(f_3)B(f_4)) = O(B(f_1)B(f_2)B(f_3))$; do đó $B(f_7) = O(B(f_5)B(f_6)) = O(B(f_1)^2 B(f_2)^2 B(f_3))$. Tuy nhiên, hãy chứng minh rằng $B(f_7)$ thực chất chỉ là $O(B(f_1)B(f_2)B(f_3))$, và thời gian chạy để tính nó từ $f_5$ và $f_6$ cũng là $O(B(f_1)B(f_2)B(f_3))$.
- **► 65.** $[M25]$ Nếu $h(x_1, \dots, x_n) = f(x_1, \dots, x_{j-1}, g(x_1, \dots, x_n), x_{j+1}, \dots, x_n)$, hãy chứng minh rằng $B(h) = O(B(f)^2 B(g))$. Cận trên này có thể được cải thiện thành $O(B(f)B(g))$ trong trường hợp tổng quát không?
- **66.** $[20]$ Hãy hoàn thiện Thuật toán S bằng cách giải thích phải làm gì trong bước S1 nếu $f \circ g$ hóa ra là hằng số một cách tầm thường.
- **67.** $[24]$ Hãy phác thảo các hành động của Thuật toán S khi (41) định nghĩa $f$ và $g$, và $\mathit{op} = 1$.
- **68.** $[20]$ Hãy tăng tốc bước S10 bằng cách tinh giản trường hợp phổ biến khi $\texttt{LEFT}(t) < 0$.
- **69.** $[21]$ Thuật toán S lẽ ra phải có một hoặc nhiều lệnh phòng ngừa chẳng hạn như "nếu $\texttt{NTOP} > \texttt{TBOT}$, kết thúc thuật toán không thành công," phòng trường hợp nó hết chỗ chứa. Đâu là những vị trí tốt nhất để chèn chúng vào?
- **70.** $[21]$ Hãy thảo luận việc đặt $b$ bằng $\lfloor \lg \texttt{LCOUNT}[l] \rfloor$ thay vì $\lceil \lg \texttt{LCOUNT}[l] \rceil$ trong bước S4.
- **71.** $[20]$ Hãy thảo luận cách mở rộng Thuật toán S cho các toán tử ba ngôi.
- **72.** $[25]$ Hãy giải thích cách loại bỏ phép băm khỏi Thuật toán S.
- **► 73.** $[25]$ Hãy thảo luận việc sử dụng "các địa chỉ ảo" thay vì các địa chỉ thực tế làm các liên kết của một BDD: Mỗi con trỏ $p$ có dạng $\pi(p)2^e + \sigma(p)$, trong đó $\pi(p) = p \gg e$ là "trang" (page) của $p$ và $\sigma(p) = p \bmod 2^e$ là "khe" (slot) của $p$; tham số $e$ có thể được chọn sao cho thuận tiện. Hãy chỉ ra rằng, với cách tiếp cận này, chỉ cần hai trường $(\texttt{LO}, \texttt{HI})$ trong các nút BDD, bởi vì định danh biến $V(p)$ có thể được suy ra từ chính địa chỉ ảo $p$.
- **► 74.** $[M23]$ Hãy giải thích cách đếm số lượng hàm Boole đơn điệu *tự đối ngẫu* của $n$ biến, bằng cách sửa đổi (49).
- **75.** $[M20]$ Gọi $\rho_n(x_1, \dots, x_{2^n})$ là hàm Boole nhận giá trị đúng khi và chỉ khi $x_1\dots x_{2^n}$ là bảng chân trị của một hàm *chính quy* (regular function - xem bài tập 7.1.1–110). Hãy chỉ ra rằng BDD cho $\rho_n$ có thể được tính bằng một thủ tục tương tự như thủ tục của $\mu_n$ trong (49).
- **► 76.** $[M22]$ Một "tập rối" (clutter) là một họ $\mathcal{S}$ gồm các tập hợp đôi một không so sánh được với nhau; nói cách khác, $S \not\subseteq S'$ bất cứ khi nào $S$ và $S'$ là các phần tử phân biệt của $\mathcal{S}$. Mọi tập hợp $S \subseteq \{0, 1, \dots, n - 1\}$ đều có thể được biểu diễn như một số nguyên $n$ bit $s = \sum \{2^e \mid e \in S\}$; do đó mỗi họ gồm các tập như vậy tương ứng với một véc-tơ nhị phân $x_0 x_1\dots x_{2^n-1}$, với $x_s = 1$ khi và chỉ khi $s$ biểu diễn một tập hợp của họ.
  
  Hãy chỉ ra rằng BDD cho hàm '$[x_0 x_1\dots x_{2^n-1} \text{ tương ứng với một tập rối}]$' có một mối quan hệ đơn giản với BDD cho hàm kiểm tra hàm đơn điệu $\mu_n(x_1, \dots, x_{2^n})$.
- **► 77.** $[M30]$ Hãy chỉ ra rằng tồn tại một dãy vô hạn $(b_0, b_1, b_2, \dots) = (1, 2, 3, 5, 6, \dots)$ sao cho hồ sơ của BDD cho $\mu_n$ là $(b_0, b_1, \dots, b_{2^{n-1}-1}, b_{2^{n-1}-1}, \dots, b_1, b_0, 2)$. (Xem Hình 25.) Có bao nhiêu nút nhánh của BDD đó có $\text{LO} = \boxed{\perp}$?

<!-- [Vol. 4A | Book Page 264 | PDF Page 281] -->
<a id="page-264"></a>

- **► 78.** $[25]$ Hãy sử dụng BDD để xác định số lượng đồ thị trên 12 đỉnh có nhãn mà bậc đỉnh lớn nhất bằng $d$, với $0 \le d \le 11$.
- **79.** $[20]$ Với $0 \le d \le 11$, hãy tính xác suất để một đồ thị trên các đỉnh $\{1, \dots, 12\}$ có bậc lớn nhất bằng $d$, nếu mỗi cạnh xuất hiện với xác suất $1/3$.
- **80.** $[23]$ Thuật toán đệ quy (55) tính $f \wedge g$ theo kiểu tìm kiếm theo chiều sâu, trong khi Thuật toán S thực hiện tính toán theo chiều rộng. Liệu cả hai thuật toán có gặp cùng các bài toán con $f' \wedge g'$ khi chúng tiến hành (nhưng theo thứ tự khác nhau) không, hay một thuật toán xét ít trường hợp hơn thuật toán kia?
- **► 81.** $[20]$ Bằng cách sửa đổi (55), hãy giải thích cách tính $f \oplus g$ trong một cơ sở BDD.
- **► 82.** $[25]$ Khi các nút của một cơ sở BDD được trang bị các trường $\texttt{REF}$, hãy giải thích cách điều chỉnh các trường đó bên trong (55) và bên trong Thuật toán U.
- **83.** $[M20]$ Chứng minh rằng nếu cả $f$ và $g$ đều có số đếm tham chiếu bằng 1, ta không cần tra cứu bộ nhớ đệm ghi nhớ (memo cache) khi tính $\text{AND}(f, g)$ theo (55).
- **84.** $[24]$ Hãy đề xuất các chiến lược để chọn kích thước của bộ nhớ đệm ghi nhớ và kích thước của các bảng duy nhất (unique tables), khi cài đặt các thuật toán cho cơ sở BDD. Đâu là một cách tốt để lên lịch thu gom rác định kỳ?
- **85.** $[16]$ Hãy so sánh kích thước của một cơ sở BDD cho 32 hàm của phép nhân nhị phân $16 \times 16$ bit với phương án thay thế là chỉ lưu trữ một bảng đầy đủ gồm tất cả các tích khả dĩ.
- **► 86.** $[21]$ Thủ tục $\text{MUX}$ trong (62) nhắc đến các giá trị "hiển nhiên". Chúng là gì?
- **87.** $[20]$ Nếu toán tử trung vị $\langle fgh \rangle$ được cài đặt bằng một chương trình con đệ quy tương tự như (62), thì các giá trị "hiển nhiên" của nó là gì?
- **► 88.** $[M25]$ Hãy tìm các hàm $f$, $g$, và $h$ mà đối với chúng phép tính đệ quy ba ngôi của $f \wedge g \wedge h$ vượt trội hơn bất kỳ phép tính hai ngôi nào trong số $(f \wedge g) \wedge h$, $(g \wedge h) \wedge f$, $(h \wedge f) \wedge g$.
- **89.** $[15]$ Các công thức có lượng từ sau đây là đúng hay sai? (a) $\exists x_1 \exists x_2 f = \exists x_2 \exists x_1 f$. (b) $\forall x_1 \forall x_2 f = \forall x_2 \forall x_1 f$. (c) $\forall x_1 \exists x_2 f \le \exists x_2 \forall x_1 f$. (d) $\forall x_1 \exists x_2 f \ge \exists x_2 \forall x_1 f$.
- **90.** $[M20]$ Khi $l = m = n = 3$, Phương trình (64) tương ứng với phép toán $\texttt{MOR}$ của $\text{MMIX}$. Có công thức tương tự nào tương ứng với $\texttt{MXOR}$ (nhân ma trận mod 2) không?
- **► 91.** $[26]$ Trong thực tế ta thường muốn đơn giản hóa một hàm Boole $f$ đối với một "tập quan tâm" (care set) $g$, bằng cách tìm một hàm $\hat{f}$ có $B(\hat{f})$ nhỏ sao cho
  $$
  f(x) \wedge g(x) \le \hat{f}(x) \le f(x) \vee \bar{g}(x) \qquad \text{với mọi } x.
  $$
  Nói cách khác, $\hat{f}(x)$ phải trùng với $f(x)$ bất cứ khi nào $x$ thỏa mãn $g(x) = 1$, nhưng ta không quan tâm $\hat{f}(x)$ nhận giá trị nào khi $g(x) = 0$. Một ứng cử viên hấp dẫn cho một hàm $\hat{f}$ như vậy được cung cấp bởi hàm $f \downarrow g$, "$f$ bị ràng buộc bởi $g$," được định nghĩa như sau: Nếu $g(x)$ đồng nhất bằng $0$, $f \downarrow g = 0$. Ngược lại $(f \downarrow g)(x) = f(y)$, trong đó $y$ là phần tử đầu tiên của dãy $x$, $x \oplus 1$, $x \oplus 2$, $\dots$, sao cho $g(y) = 1$. (Ở đây ta coi $x$ và $y$ là các số $n$ bit $(x_1\dots x_n)_2$ và $(y_1\dots y_n)_2$. Như vậy $x \oplus 1 = x \oplus 0\dots 01 = x_1\dots x_{n-1}\bar{x}_n$; $x \oplus 2 = x \oplus 0\dots 010 = x_1\dots x_{n-2}\bar{x}_{n-1}x_n$; v.v.)
  - **a)** $f \downarrow 1$, $f \downarrow x_j$, và $f \downarrow \bar{x}_j$ là gì?
  - **b)** Chứng minh rằng $(f \wedge f') \downarrow g = (f \downarrow g) \wedge (f' \downarrow g)$.
  - **c)** Đúng hay sai: $\bar{f} \downarrow g = \overline{f \downarrow g}$.
  - **d)** Hãy rút gọn công thức $f(x_1, \dots, x_n) \downarrow (x_2 \wedge \bar{x}_3 \wedge \bar{x}_5 \wedge x_6)$.
  - **e)** Hãy rút gọn công thức $f(x_1, \dots, x_n) \downarrow (x_1 \oplus x_2 \oplus \dots \oplus x_n)$.
  - **f)** Hãy rút gọn công thức $f(x_1, \dots, x_n) \downarrow ((x_1 \wedge \dots \wedge x_n) \vee (\bar{x}_1 \wedge \dots \wedge \bar{x}_n))$.
  - **g)** Hãy rút gọn công thức $f(x_1, \dots, x_n) \downarrow (x_1 \wedge g(x_2, \dots, x_n))$.

<!-- [Vol. 4A | Book Page 265 | PDF Page 282] -->
<a id="page-265"></a>

  - **h)** Hãy tìm các hàm $f(x_1, x_2)$ và $g(x_1, x_2)$ sao cho $B(f \downarrow g) > B(f)$.
  - **i)** Hãy nghĩ ra một cách đệ quy để tính $f \downarrow g$, tương tự như (55).
- **92.** $[M27]$ Phép toán $f \downarrow g$ trong bài tập 91 đôi khi phụ thuộc vào thứ tự của các biến. Cho $g = g(x_1, \dots, x_n)$, hãy chứng minh rằng $(f^\pi \downarrow g^\pi) = (f \downarrow g)^\pi$ với mọi hoán vị $\pi$ của $\{1, \dots, n\}$ và với mọi hàm $f = f(x_1, \dots, x_n)$ khi và chỉ khi $g = 0$ hoặc $g$ là một khối lập phương con (một phép hội của các literal).
- **93.** $[36]$ Cho một đồ thị $G$ trên các đỉnh $\{1, \dots, n\}$, hãy xây dựng các hàm Boole $f$ và $g$ có tính chất là tồn tại một hàm xấp xỉ $\hat{f}$ như trong bài tập 91 với $B(\hat{f})$ nhỏ khi và chỉ khi $G$ có thể tô được bằng 3 màu. (Do đó nhiệm vụ cực tiểu hóa $B(\hat{f})$ là NP-đầy đủ.)
- **94.** $[21]$ Hãy giải thích tại sao (65) thực hiện lượng từ hóa tồn tại một cách chính xác.
- **► 95.** $[20]$ Hãy cải tiến (65) bằng cách kiểm tra xem $r_l = 1$ trước khi tính $r_h$.
- **96.** $[20]$ Hãy chỉ ra cách đạt được (a) lượng từ hóa phổ dụng $\forall x_{j_1}\dots \forall x_{j_m} f = f \mathbin{\text{A}} g$, và (b) lượng từ hóa vi sai $\operatorname{D} x_{j_1}\dots \operatorname{D} x_{j_m} f = f \mathbin{\text{D}} g$, bằng cách sửa đổi (65).
- **97.** $[M20]$ Chứng minh rằng có thể tính các lượng từ hóa tùy ý ở đáy BDD chẳng hạn như $\exists x_{n-5} \forall x_{n-4} \operatorname{D} x_{n-3} \exists x_{n-2} \operatorname{\curlywedge} x_{n-1} \forall x_n f(x_1, \dots, x_n)$ trong $O(B(f))$ bước.
- **► 98.** $[22]$ Ngoài (70), hãy giải thích cách định nghĩa các đỉnh $\text{ENDPT}(x)$ của $\mathcal{G}$ có bậc $\le 1$. Đồng thời hãy đặc trưng hóa $\text{PAIR}(x, y)$, các thành phần liên thông có kích thước 2.
- **99.** $[20]$ (R. E. Bryant, 1984.) Mỗi cách tô 4 màu cho bản đồ Hoa Kỳ được xét trong bài tương ứng với 24 nghiệm của hàm $\text{COLOR}$ (73), dưới phép hoán vị các màu. Đâu là một cách tốt để loại bỏ sự dư thừa này?
- **► 100.** $[24]$ Có bao nhiêu cách tô 4 màu cho lục địa Hoa Kỳ với đúng 12 bang cho mỗi màu? (Loại bỏ $\texttt{DC}$ khỏi đồ thị.)
- **101.** $[20]$ Tiếp tục bài tập 100, với các màu $\{1, 2, 3, 4\}$, hãy tìm một cách tô màu như vậy làm cực đại hóa $\sum (\text{trọng số bang}) \times (\text{màu bang})$, trong đó các bang được gán trọng số như trong (18).
- **102.** $[23]$ Hãy thiết kế một phương pháp lưu đệm (cache) kết quả của phép hợp thành hàm sử dụng các quy ước sau: Hệ thống luôn duy trì một mảng các hàm $[g_1, \dots, g_n]$, mỗi hàm cho một biến $x_j$. Ban đầu $g_j$ chỉ đơn giản là hàm chiếu $x_j$, với $1 \le j \le n$. Mảng này chỉ có thể được thay đổi bởi chương trình con $\text{NEWG}(j, g)$, vốn thay thế $g_j$ bằng $g$. Chương trình con $\text{COMPOSE}(f)$ luôn thực hiện phép hợp thành hàm đối với mảng hiện tại của các hàm thay thế.
- **► 103.** $[20]$ Anh B. C. Dull muốn tính giá trị công thức
  $$
  \exists y_1 \dots \exists y_m \bigl((y_1 = f_1(x_1, \dots, x_n)) \wedge \dots \wedge (y_m = f_m(x_1, \dots, x_n)) \wedge g(y_1, \dots, y_m)\bigr),
  $$
  cho các hàm $f_1, \dots, f_m$, và $g$ nào đó. Nhưng người bạn đồng môn của anh, J. H. Quick, đã tìm ra một công thức đơn giản hơn nhiều cho cùng bài toán đó. Ý tưởng của Quick là gì?
- **► 104.** $[21]$ Hãy nghĩ ra một cách hiệu quả để quyết định xem $f \le g$ hay $f \ge g$ hay $f \parallel g$, trong đó $f \parallel g$ có nghĩa là $f$ và $g$ không so sánh được với nhau, khi biết các BDD cho $f$ và $g$.
- **105.** $[25]$ Một hàm Boole $f(x_1, \dots, x_n)$ được gọi là *đơn hướng* (unate) với các cực tính $(y_1, \dots, y_n)$ nếu hàm $h(x_1, \dots, x_n) = f(x_1 \oplus y_1, \dots, x_n \oplus y_n)$ là đơn điệu.
  - **a)** Hãy chỉ ra rằng $f$ có thể được kiểm tra tính đơn hướng bằng cách sử dụng các lượng từ $\operatorname{\curlywedge}$ và $\operatorname{N}$.
  - **b)** Hãy thiết kế một thuật toán đệ quy để kiểm tra tính đơn hướng trong tối đa $O(B(f)^2)$ bước, khi biết BDD cho $f$. Nếu $f$ đơn hướng, thuật toán của bạn cũng phải tìm ra các cực tính thích hợp.

<!-- [Vol. 4A | Book Page 266 | PDF Page 283] -->
<a id="page-266"></a>

- **106.** $[25]$ Gọi $f \mathbin{\$} g \mathbin{\$} h$ ký hiệu quan hệ "$f(x) = g(y) = 1$ kéo theo $h(x \wedge y) = 1$, với mọi $x$ và $y$." Hãy chỉ ra rằng quan hệ này có thể được tính giá trị trong tối đa $O(B(f)B(g)B(h))$ bước. [*Động lực:* Định lý 7.1.1H phát biểu rằng $f$ là một hàm Horn khi và chỉ khi $f \mathbin{\$} f \mathbin{\$} f$; do đó ta có thể kiểm tra tính Horn trong $O(B(f)^3)$ bước.]
- **107.** $[26]$ Tiếp tục bài tập 106, hãy chỉ ra rằng có thể xác định xem $f$ có phải là một hàm Krom hay không trong $O(B(f)^4)$ bước. [*Gợi ý:* Xem Định lý 7.1.1S.]
- **108.** $[HM24]$ Gọi $b(n, s)$ là số lượng hàm Boole $n$ biến có $B(f) \le s$. Hãy chứng minh rằng $(s - 3)!\, b(n, s) \le (n(s - 1)^2)^{s-2}$ khi $s \ge 3$, và khảo sát các hệ lụy của bất đẳng thức này khi $s = \lfloor 2^n / (n + 1/\ln 2) \rfloor$. *Gợi ý:* Xem chứng minh của Định lý 7.1.2S.
- **► 109.** $[HM17]$ Tiếp tục bài tập 108, hãy chỉ ra rằng hầu hết các hàm Boole của $n$ biến đều có $B(f^\pi) > 2^n / (n + 1/\ln 2)$, với mọi hoán vị $\pi$ của $\{1, \dots, n\}$, khi $n \to \infty$.
- **110.** $[25]$ Hãy xây dựng các hàm trường hợp xấu nhất tường minh $f_n$ có $B(f_n) = U_n$ trong Định lý U.
- **111.** $[M21]$ Hãy kiểm chứng công thức tính tổng (79) trong Định lý U.
- **112.** $[HM23]$ Chứng minh rằng $\min(2^k, 2^{2^{n-k}} - 2^{2^{n-k-1}}) - \hat{b}_k$ là rất nhỏ, trong đó $\hat{b}_k$ là con số được định nghĩa trong (80), ngoại trừ khi $n - \lg n - 1 < k < n - \lg n + 1$.
- **113.** $[20]$ Thay vì có hai nút thu, mỗi nút cho một hằng số Boole, ta có thể có $2^{16}$ nút thu, mỗi nút cho một hàm Boole của bốn biến. Khi đó một BDD có thể dừng sớm hơn bốn mức, sau khi rẽ nhánh trên $x_{n-4}$. Đây có phải là một ý tưởng hay không?
- **114.** $[20]$ Có tồn tại một hàm với hồ sơ $(1, 1, 1, 1, 1, 2)$ và tựa hồ sơ $(1, 2, 3, 4, 3, 2)$ không?
- **► 115.** $[M22]$ Chứng minh các bất đẳng thức tựa hồ sơ (84) và (124).
- **116.** $[M21]$ (a) Trường hợp xấu nhất (b) trường hợp trung bình của một tựa hồ sơ ngẫu nhiên là gì?
- **117.** $[M20]$ Hãy so sánh $Q(f)$ với $B(f)$ khi $f = M_m(x_1, \dots, x_m; x_{m+1}, \dots, x_{m+2^m})$.
- **118.** $[M23]$ Hãy chỉ ra rằng, dưới góc nhìn của Mục 7.1.2, hàm bit trọng số ẩn có chi phí $C(h_n) = O(n)$. Giá trị chính xác của $C(h_4)$ là bao nhiêu?
- **119.** $[20]$ Đúng hay sai: Mọi hàm Boole đối xứng của $n$ biến đều là một trường hợp đặc biệt của $h_{2n+1}$. (Ví dụ, $x_1 \oplus x_2 = h_5(0, 1, 0, x_1, x_2)$.)
- **120.** $[18]$ Hãy giải thích công thức bit-trọng-số-hoán-vị-ẩn (94).
- **► 121.** $[M22]$ Nếu $f(x_1, \dots, x_n)$ là một hàm Boole bất kỳ, *đối ngẫu* $f^D$ của nó là $\bar{f}(\bar{x}_1, \dots, \bar{x}_n)$, và *phản xạ* $f^R$ của nó là $f(x_n, \dots, x_1)$. Lưu ý rằng $f^{DD} = f^{RR} = f$ và $f^{DR} = f^{RD}$.
  - **a)** Hãy chỉ ra rằng $h_n^{DR}(x_1, \dots, x_n) = h_n(x_2, \dots, x_n, x_1)$.
  - **b)** Hơn nữa, hàm bit trọng số ẩn thỏa mãn hệ thức truy hồi
    $$
    h_1(x_1) = x_1, \qquad h_{n+1}(x_1, \dots, x_{n+1}) = \bigl(x_{n+1}?\; h_n(x_2, \dots, x_n, x_1) : h_n(x_1, \dots, x_n)\bigr).
    $$
  - **c)** Định nghĩa $x\psi$, một phép hoán vị trên tập hợp tất cả các xâu nhị phân $x$, bằng các quy tắc đệ quy
    $$
    \epsilon\psi = \epsilon, \qquad (x_1\dots x_n 0)\psi = (x_1\dots x_n\psi)0, \qquad (x_1\dots x_n 1)\psi = (x_2\dots x_n x_1)\psi 1.
    $$
    Ví dụ, $1101\psi = (101\psi)1 = (01\psi)11 = (0\psi)111 = (\psi)0111 = 0111$; và ta cũng có $0111\psi = 1101$. Liệu $\psi$ có phải là một phép đối hợp (involution) không?
  - **d)** Hãy chỉ ra rằng $h_n(x) = \hat{h}_n(x\psi)$, trong đó hàm $\hat{h}_n$ có một BDD rất nhỏ.
- **122.** $[27]$ Hãy xây dựng một FBDD cho $h_n$ có ít hơn $n^2$ nút, khi $n > 1$.
- **123.** $[M20]$ Chứng minh công thức (97), vốn liệt kê tất cả các bảng đá (slates) có độ lệch $s$.
- **► 124.** $[27]$ Hãy thiết kế một thuật toán hiệu quả để tính hồ sơ và tựa hồ sơ của $h_n^\pi$, khi biết một hoán vị $\pi$. *Gợi ý:* Khi nào thì bảng đá $[r_0, \dots, r_{n-k}]$ tương ứng với một hạt cườm?

<!-- [Vol. 4A | Book Page 267 | PDF Page 284] -->
<a id="page-267"></a>

- **► 125.** $[HM34]$ Chứng minh rằng $B(h_n)$ có thể được biểu diễn chính xác theo các dãy
  $$
  A_n = \sum_{k=0}^n \binom{n - k}{2k}, \qquad B_n = \sum_{k=0}^n \binom{n - k}{2k + 1}.
  $$
- **126.** $[HM42]$ Hãy phân tích $B(h_n^\pi)$ đối với hoán vị ống đàn đại phong cầm (organ-pipe permutation) $\pi = (2, 4, \dots, n, \dots, 3, 1)$.
- **127.** $[46]$ Hãy tìm một hoán vị $\pi$ làm cực tiểu hóa $B(h_{100}^\pi)$.
- **► 128.** $[25]$ Cho một hoán vị $\pi$ của $\{1, \dots, m + 2^m\}$, hãy giải thích cách tính hồ sơ và tựa hồ sơ của bộ ghép kênh $2^m$ đường đã hoán vị
  $$
  M_m^\pi(x_1, \dots, x_m; x_{m+1}, \dots, x_{m+2^m}) = M_m(x_{1\pi}, \dots, x_{m\pi}; x_{(m+1)\pi}, \dots, x_{(m+2^m)\pi}).
  $$
- **129.** $[M25]$ Định nghĩa $Q_m(x_1, \dots, x_{m^2})$ bằng $1$ khi và chỉ khi ma trận $0\text{--}1$ $(x_{(i-1)m+j})$ không có hàng nào toàn không và không có cột nào toàn không. Hãy chứng minh rằng $B(Q_m^\pi) = \Omega(2^m / m^2)$ với mọi $\pi$.
- **130.** $[HM31]$ Ma trận kề của một đồ thị vô hướng $G$ trên các đỉnh $\{1, \dots, m\}$ bao gồm $\binom{m}{2}$ phần tử biến $x_{uv} = [u \mathrel{\text{---}} v \text{ trong } G]$, với $1 \le u < v \le m$. Gọi $C_{m,k}$ là hàm Boole $[G \text{ có một } k\text{-clique}]$, ứng với một thứ tự nào đó của $\binom{m}{2}$ biến đó.
  - **a)** Nếu $1 < k \le \sqrt{m}$, hãy chứng minh rằng $B(C_{m,k}) \ge \binom{s+t}{s}$, trong đó $s = \binom{k}{2} - 1$ và $t = m + 2 - k^2$.
  - **b)** Do đó $B(C_{m,\lceil m/2 \rceil}) = \Omega(2^{m/3} / \sqrt{m})$, bất kể thứ tự các biến là gì.
- **131.** $[M28]$ (*Hàm phủ.*) Hàm Boole
  $$
  \begin{aligned}
  C(x_1, x_2, \dots, x_p; y_{11}, y_{12}, \dots, y_{1q}, y_{21}, \dots, y_{2q}, \dots, y_{p1}, y_{p2}, \dots, y_{pq}) \\
  = \bigl((x_1 \wedge y_{11}) \vee (x_2 \wedge y_{21}) \vee \dots \vee (x_p \wedge y_{p1})\bigr) \wedge \dots \wedge \bigl((x_1 \wedge y_{1q}) \vee (x_2 \wedge y_{2q}) \vee \dots \vee (x_p \wedge y_{pq})\bigr)
  \end{aligned}
  $$
  nhận giá trị đúng khi và chỉ khi tất cả các cột của tích ma trận
  $$
  x \cdot Y = (x_1 x_2 \dots x_p) \begin{pmatrix}
  y_{11} & y_{12} & \dots & y_{1q} \\
  y_{21} & y_{22} & \dots & y_{2q} \\
  \vdots & \vdots & \ddots & \vdots \\
  y_{p1} & y_{p2} & \dots & y_{pq}
  \end{pmatrix}
  $$
  đều dương, tức là khi các hàng của $Y$ được chọn bởi $x$ "phủ" mọi cột của ma trận đó. Đa thức độ tin cậy của $C$ rất quan trọng trong việc phân tích các hệ thống chịu lỗi.
  - **a)** Khi một BDD cho $C$ kiểm tra các biến theo thứ tự
    $$
    x_1, y_{11}, y_{12}, \dots, y_{1q}, x_2, y_{21}, y_{22}, \dots, y_{2q}, \dots, x_p, y_{p1}, y_{p2}, \dots, y_{pq},
    $$
    hãy chỉ ra rằng số lượng nút tiệm cận với $pq 2^{q-1}$ với $q$ cố định khi $p \to \infty$.
  - **b)** Hãy tìm một thứ tự mà kích thước tiệm cận với $pq 2^{p-1}$ với $p$ cố định khi $q \to \infty$.
  - **c)** Tuy nhiên, hãy chứng minh rằng $B_{\min}(C) = \Omega(2^{\min(p, q)/2})$ trong trường hợp tổng quát.
- **132.** $[32]$ Những hàm Boole $f(x_1, x_2, x_3, x_4, x_5)$ nào có $B_{\min}(f)$ lớn nhất?
- **133.** $[20]$ Hãy giải thích cách tính $B_{\min}(f)$ và $B_{\max}(f)$ từ biểu đồ hồ sơ tổng thể của $f$.
- **134.** $[24]$ Hãy xây dựng biểu đồ hồ sơ tổng thể, tương tự như (102), cho hàm Boole $x_1 \oplus \bigl((x_2 \oplus (x_1 \vee (\bar{x}_2 \wedge x_3))) \wedge (x_3 \oplus x_4)\bigr)$. $B_{\min}(f)$ và $B_{\max}(f)$ bằng bao nhiêu? *Gợi ý:* Đẳng thức $f(x_1, x_2, x_3, x_4) = f(x_1, x_2, \bar{x}_4, \bar{x}_3)$ giúp tiết kiệm khoảng một nửa công sức.
- **135.** $[M27]$ Với mọi $n \ge 4$, hãy tìm một hàm Boole $\theta_n(x_1, \dots, x_n)$ *mảnh duy nhất* (uniquely thin), theo nghĩa là $B(\theta_n^\pi) = n + 2$ với đúng một hoán vị $\pi$. (Xem (93) và (102).)

<!-- [Vol. 4A | Book Page 268 | PDF Page 285] -->
<a id="page-268"></a>

- **► 136.** $[M34]$ Biểu đồ hồ sơ tổng thể của hàm trung-vị-của-các-trung-vị (median-of-medians)
  $$
  \bigl\langle \langle x_{11} x_{12}\dots x_{1n} \rangle \langle x_{21} x_{22}\dots x_{2n} \rangle \dots \langle x_{m1} x_{m2}\dots x_{mn} \rangle \bigr\rangle,
  $$
  khi $m$ và $n$ là các số nguyên lẻ, là gì? Thứ tự tốt nhất là gì? (Có $mn$ biến.)
- **137.** $[M38]$ Cho một đồ thị, *bài toán sắp xếp tuyến tính tối ưu* (optimum linear arrangement problem) yêu cầu tìm một hoán vị $\pi$ của các đỉnh sao cho cực tiểu hóa $\sum_{u \mathrel{\text{---}} v} |u\pi - v\pi|$. Hãy xây dựng một hàm Boole $f$ mà giá trị cực tiểu này được đặc trưng bởi kích thước BDD tối ưu $B_{\min}(f)$.
- **► 138.** $[M36]$ Mục đích của bài tập này là phát triển một thuật toán hấp dẫn để tính biểu đồ hồ sơ tổng thể cho một hàm $f$, khi biết QDD (chứ không phải BDD) của $f$.
  - **a)** Hãy giải thích cách tìm $\binom{n+1}{2}$ trọng số của biểu đồ hồ sơ tổng thể từ một QDD đơn lẻ.
  - **b)** Hãy chỉ ra rằng phép toán nhảy lên có thể được thực hiện dễ dàng trong một QDD, mà không cần thu gom rác hay băm. *Gợi ý:* Xem "sắp xếp theo thùng" trong Thuật toán R.
  - **c)** Xét $2^{n-1}$ thứ tự của các biến trong đó thứ tự thứ $(i + 1)$ thu được từ thứ tự thứ $i$ bằng một phép nhảy lên từ độ sâu $\rho i + \nu i$ lên độ sâu $\nu i - 1$. Ví dụ, ta thu được
    $$
    12345\; 21345\; 32145\; 31245\; 43125\; 41325\; 42135\; 42315\; 54231\; 52431\; 53241\; 53421\; 51342\; 51432\; 51243\; 51234
    $$
    khi $n = 5$. Hãy chỉ ra rằng mọi tập con $k$ phần tử của $\{1, \dots, n\}$ đều xuất hiện ở $k$ mức trên cùng của một trong các thứ tự này.
  - **d)** Hãy kết hợp các ý tưởng này để thiết kế thuật toán xây dựng biểu đồ mong muốn.
  - **e)** Hãy phân tích yêu cầu về không gian và thời gian của thuật toán của bạn.
- **139.** $[22]$ Hãy tổng quát hóa thuật toán của bài tập 138 sao cho (i) nó tính một biểu đồ hồ sơ chung cho tất cả các hàm của một cơ sở BDD, thay vì một hàm đơn lẻ; và (ii) nó giới hạn biểu đồ trong các biến $\{x_a, x_{a+1}, \dots, x_b\}$, giữ nguyên $\{x_1, \dots, x_{a-1}\}$ ở trên đỉnh và $\{x_{b+1}, \dots, x_n\}$ ở dưới đáy.
- **140.** $[27]$ Hãy giải thích cách tìm $B_{\min}(f)$ mà không cần biết toàn bộ biểu đồ hồ sơ tổng thể của $f$.
- **141.** $[30]$ Đúng hay sai: Nếu $X_1, X_2, \dots, X_m$ là các tập hợp biến rời nhau, thì một thứ tự BDD tối ưu cho các biến của $g(h_1(X_1), h_2(X_2), \dots, h_m(X_m))$ có thể được tìm thấy bằng cách chỉ giới hạn xem xét các trường hợp trong đó các biến của mỗi $X_j$ đứng liên tiếp nhau.
- **► 142.** $[HM32]$ Việc biểu diễn các hàm ngưỡng bằng BDD ẩn chứa những điều bí ẩn đáng ngạc nhiên. Xét hàm tự đối ngẫu $f(x) = \langle x_1^{w_1}\dots x_n^{w_n} \rangle$, trong đó mỗi $w_j$ là một số nguyên dương và $w_1 + \dots + w_n$ là số lẻ. Ta đã nhận xét trong (28) rằng $B(f) = O(w_1 + \dots + w_n)^2$; và $B(f)$ thường là $O(n)$ ngay cả khi các trọng số tăng theo hàm mũ, như trong (29) hoặc bài tập 41.
  - **a)** Chứng minh rằng khi $w_1 = 1$, $w_k = 2^{k-2}$ với $1 < k \le m$, và $w_k = 2^m - 2^{n-k}$ với $m < k \le 2m = n$, $B(f)$ tăng theo hàm mũ khi $n \to \infty$, nhưng $B_{\min}(f) = O(n^2)$.
  - **b)** Hãy tìm các trọng số $\{w_1, \dots, w_n\}$ sao cho $B_{\min}(f) = \Omega(2^{\sqrt{n}/2})$.
- **143.** $[24]$ Tiếp tục bài tập 142(a), hãy tìm một thứ tự biến tối ưu cho hàm $\langle x_1 x_2 x_3^2 x_4^4 x_5^8 x_6^{16} x_7^{32} x_8^{64} x_9^{128} x_{10}^{256} x_{11}^{512} x_{12}^{768} x_{13}^{896} x_{14}^{960} x_{15}^{992} x_{16}^{1008} x_{17}^{1016} x_{18}^{1020} x_{19}^{1022} x_{20}^{1023} \rangle$.
- **144.** $[16]$ Tựa hồ sơ của các hàm cộng $\{f_1, f_2, f_3, f_4, f_5\}$ trong (36) là gì?
- **145.** $[24]$ Hãy tìm $B_{\min}(f_1, f_2, f_3, f_4, f_5)$ và $B_{\max}(f_1, f_2, f_3, f_4, f_5)$ của các hàm đó.
- **► 146.** $[M22]$ Gọi $(b_0, \dots, b_n)$ và $(q_0, \dots, q_n)$ là một hồ sơ và tựa hồ sơ của cơ sở BDD.
  - **a)** Chứng minh rằng $b_0 \le \min(q_0, (b_1 + q_2)(b_1 + q_2 - 1))$, $b_1 \le \min(b_0 + q_0, q_2(q_2 - 1))$, và $b_0 + b_1 \ge q_0 - q_2$.
  - **b)** Ngược lại, nếu $b_0$, $b_1$, $q_0$, và $q_2$ là các số nguyên không âm thỏa mãn các bất đẳng thức đó, thì tồn tại một cơ sở BDD có hồ sơ và tựa hồ sơ như vậy.
- **► 147.** $[27]$ Hãy triển khai chi tiết thuật toán hoán đổi tại chỗ của Rudell, sử dụng các quy ước của Thuật toán U và các bộ đếm tham chiếu của bài tập 82.

<!-- [Vol. 4A | Book Page 269 | PDF Page 286] -->
<a id="page-269"></a>

- **148.** $[M21]$ Đúng hay sai: $B(f_1^\pi, \dots, f_m^\pi) \le 2B(f_1, \dots, f_m)$, sau khi hoán đổi $\textcircled{1} \leftrightarrow \textcircled{2}$.
- **149.** $[M20]$ (Bollig, Löbbing, và Wegener.) Hãy chỉ ra rằng, ngoài Định lý $\text{J}^-$, ta còn có $B(f_1^\pi, \dots, f_m^\pi) \le (2^k - 2)b_0 + B(f_1, \dots, f_m)$ sau một phép toán nhảy xuống $k - 1$ mức, khi $(b_0, \dots, b_n)$ là hồ sơ của $\{f_1, \dots, f_m\}$.
- **150.** $[30]$ Khi các phép hoán đổi lặp đi lặp lại được dùng để cài đặt phép nhảy lên hoặc nhảy xuống, các kết quả trung gian có thể lớn hơn rất nhiều so với BDD ban đầu hoặc cuối cùng. Hãy chỉ ra rằng việc nhảy biến thực ra có thể được thực hiện trực tiếp hơn, bằng một phương pháp có thời gian chạy trường hợp xấu nhất là $O(B(f_1, \dots, f_m) + B(f_1^\pi, \dots, f_m^\pi))$.
- **151.** $[20]$ Hãy đề xuất một cách gọi Thuật toán J sao cho mỗi biến chỉ được sàng đúng một lần.
- **152.** $[25]$ Hàm bit trọng số ẩn $h_{100}$ có hơn 17.5 nghìn tỷ nút trong BDD của nó. Phép sàng làm giảm con số này đi bao nhiêu? *Gợi ý:* Sử dụng bài tập 124, thay vì thực sự xây dựng các sơ đồ.
- **153.** $[30]$ Hãy đưa các hàm cờ ca-rô (tic-tac-toe) $\{y_1, \dots, y_9\}$ của bài tập 7.1.2–65 vào một cơ sở BDD. Có bao nhiêu nút hiện diện khi các biến được kiểm tra theo thứ tự $x_1, x_2, \dots, x_9$, $o_1, o_2, \dots, o_9$, từ trên xuống dưới? $B_{\min}(y_1, \dots, y_9)$ bằng bao nhiêu?
- **154.** $[20]$ Bằng cách so sánh (104) với (106), bạn có thể cho biết mỗi bang đã được dịch chuyển đi bao xa khi nó được sàng không?
- **► 155.** $[25]$ Gọi $f_1$ là hàm tập độc lập (105) của lục địa Hoa Kỳ, và gọi $f_2$ là hàm hạt nhân tương ứng (xem (68)). Hãy tìm các thứ tự $\pi$ của các bang sao cho (a) $B(f_2^\pi)$ và (b) $B(f_1^\pi, f_2^\pi)$ nhỏ nhất có thể trong khả năng của bạn. (Lưu ý rằng thứ tự (110) cho $B(f_1^\pi) = 339$, $B(f_2^\pi) = 795$, và $B(f_1^\pi, f_2^\pi) = 1129$.)
- **156.** $[30]$ Các định lý $\text{J}^+$ và $\text{J}^-$ gợi ý rằng ta có thể tiết kiệm thời gian sắp xếp lại bằng cách chỉ nhảy lên khi sàng, mà không bận tâm đến việc nhảy xuống. Khi đó ta có thể loại bỏ các bước J3, J5, J6, và J7 của Thuật toán J. Làm vậy có khôn ngoan không?
- **157.** $[M24]$ Hãy chỉ ra rằng nếu $m + 2^m$ biến của bộ ghép kênh $2^m$ đường $M_m$ được sắp xếp theo bất kỳ thứ tự nào sao cho $B(M_m^\pi) > 2^{m+1} + 1$, thì phép sàng sẽ làm giảm kích thước BDD.
- **158.** $[M24]$ Khi một hàm Boole $f(x_1, \dots, x_n)$ đối xứng theo các biến $\{x_1, \dots, x_p\}$, lẽ tự nhiên ta kỳ vọng rằng các biến đó sẽ xuất hiện liên tiếp nhau trong ít nhất một trong các cách sắp xếp lại $f^\pi(x_1, \dots, x_n)$ làm cực tiểu hóa $B(f^\pi)$. Tuy nhiên, hãy chỉ ra rằng nếu
  $$
  f(x_1, \dots, x_n) = \bigl[x_1 + \dots + x_p = \lfloor p/3 \rfloor\bigr] + \bigl[x_1 + \dots + x_p = \lceil 2p/3 \rceil\bigr]\, g(x_{p+1}, \dots, x_{p+m}),
  $$
  trong đó $p = n - m$ và $g(y_1, \dots, y_m)$ là một hàm Boole khác hằng bất kỳ, thì $B(f^\pi) = \frac{1}{3}n^2 + O(n)$ khi $n \to \infty$ nếu $\{x_1, \dots, x_p\}$ đứng liên tiếp nhau trong $\pi$, nhưng $B(f^\pi) = \frac{1}{4}n^2 + O(n)$ khi $\pi$ đặt khoảng một nửa số biến đó ở đầu và một nửa ở cuối.
- **159.** $[20]$ Quy tắc cơ bản của John Conway cho trò chơi Life, bài tập 7.1.3–167, là một hàm Boole $L(x_{\text{NW}}, x_{\text{N}}, x_{\text{NE}}, x_{\text{W}}, x, x_{\text{E}}, x_{\text{SW}}, x_{\text{S}}, x_{\text{SE}})$. Thứ tự nào của chín biến đó sẽ làm cho BDD nhỏ nhất có thể?
- **► 160.** $[24]$ (*Trò chơi Life trên bàn cờ.*) Xét một ma trận $8 \times 8$ $X = (x_{ij})$ gồm các số $0$ và $1$, được bao quanh bởi vô hạn các số $0$ ở mọi phía. Gọi $L_{ij}(X) = L(x_{(i-1)(j-1)}, \dots, x_{ij}, \dots, x_{(i+1)(j+1)})$ là quy tắc cơ bản của Conway tại vị trí $(i, j)$. Gọi $X$ là "thuần" (tame) nếu $L_{ij}(X) = 0$ bất cứ khi nào $i \notin [1\,..\,8]$ hoặc $j \notin [1\,..\,8]$; ngược lại $X$ là "hoang" (wild), bởi vì nó kích hoạt các ô bên ngoài ma trận.
  - **a)** Có bao nhiêu cấu hình thuần $X$ biến mất sau một bước Life, làm cho mọi $L_{ij}(X) = 0$?
  - **b)** Trọng số lớn nhất $\sum_{i=1}^8 \sum_{j=1}^8 x_{ij}$ trong số tất cả các nghiệm như vậy là bao nhiêu?
  - **c)** Có bao nhiêu cấu hình hoang biến mất *bên trong* ma trận sau một bước Life?
  - **d)** Trọng số nhỏ nhất và lớn nhất, trong số tất cả các nghiệm như vậy, là bao nhiêu?
  - **e)** Có bao nhiêu cấu hình $X$ làm cho $L_{ij}(X) = 1$ với $1 \le i, j \le 8$?

<!-- [Vol. 4A | Book Page 270 | PDF Page 287] -->
<a id="page-270"></a>

  - **f)** Hãy khảo sát các tiền bối (predecessors) $8 \times 8$ thuần của các mẫu sau đây:

    ![Các mẫu (1)-(5) cho Bài tập 160(f)](../../assets/vol4a/fig_07_1_4_ex160f.png)

    (Ở đây, giống như trong Mục 7.1.3, các ô màu đen biểu thị các số $1$ trong ma trận.)
- **161.** $[28]$ Tiếp tục bài tập 160, viết $L(X) = Y = (y_{ij})$ nếu $X$ là một ma trận thuần sao cho $L_{ij}(X) = y_{ij}$ với $1 \le i, j \le 8$.
  - **a)** Có bao nhiêu $X$ thỏa mãn $L(X) = X$ ("Life tĩnh" - still Life)?
  - **b)** Hãy tìm một cấu hình Life tĩnh $8 \times 8$ có trọng số 35.
  - **c)** Một "bập bênh" (flip-flop) là một cặp ma trận phân biệt có $L(X) = Y$, $L(Y) = X$. Hãy đếm chúng.
  - **d)** Hãy tìm một cặp bập bênh trong đó cả $X$ và $Y$ đều có trọng số 28.
- **► 162.** $[30]$ (*Life đóng lồng.*) Nếu $X$ và $L(X)$ đều thuần nhưng $L(L(X))$ là hoang, ta nói rằng $X$ "thoát khỏi" lồng của nó sau ba bước. Có bao nhiêu ma trận $6 \times 6$ thoát khỏi lồng $6 \times 6$ của chúng sau đúng $k$ bước, với $k = 1, 2, \dots$?
- **163.** $[23]$ Chứng minh các công thức (112) và (113) cho kích thước BDD của các hàm đọc một lần.
- **► 164.** $[M27]$ Giá trị lớn nhất của $B(f)$, lấy trên mọi hàm đọc một lần $f(x_1, \dots, x_n)$, là bao nhiêu?
- **165.** $[M21]$ Hãy kiểm chứng các công thức dựa trên số Fibonacci (115) cho $B(u_m)$ và $B(v_m)$.
- **166.** $[M29]$ Hãy hoàn tất chứng minh của Định lý W.
- **167.** $[21]$ Hãy thiết kế một thuật toán hiệu quả tính một hoán vị $\pi$ sao cho cả $B(f^\pi)$ và $B(f^\pi, \bar{f}^\pi)$ đều đạt cực tiểu, khi biết một hàm đọc một lần bất kỳ $f(x_1, \dots, x_n)$.
- **► 168.** $[HM40]$ Xét các phép toán hai ngôi sau đây trên các cặp có thứ tự $z = (x, y)$:
  $$
  \begin{aligned}
  z \circ z' = (x, y) \circ (x', y') &= \bigl(x + x', \min(x + y', x' + y)\bigr); \\
  z \bullet z' = (x, y) \bullet (x', y') &= \bigl(x + x' + \min(y, y'), \max(y, y')\bigr).
  \end{aligned}
  $$
  (Các phép toán này có tính kết hợp và giao hoán.) Đặt $S_1 = \{(1, 0)\}$, và
  $$
  S_n = \bigcup_{k=1}^{n-1} \{z \circ z' \mid z \in S_k,\; z' \in S_{n-k}\} \cup \bigcup_{k=1}^{n-1} \{z \bullet z' \mid z \in S_k,\; z' \in S_{n-k}\} \quad \text{với } n > 1.
  $$
  Như vậy $S_2 = \{(2, 0), (2, 1)\}$; $S_3 = \{(3, 0), (3, 1), (3, 2)\}$; $S_4 = \{(4, 0), \dots, (4, 3), (5, 1)\}$; v.v.
  - **a)** Chứng minh rằng tồn tại một hàm đọc một lần $f(x_1, \dots, x_n)$ mà đối với nó ta có $\min_\pi B(f^\pi) = c$ và $\min_\pi B(f^\pi, \bar{f}^\pi) = c'$ khi và chỉ khi $(\frac{1}{2}c' - 1, c - \frac{1}{2}c' - 1) \in S_n$.
  - **b)** Đúng hay sai: $0 \le y < x$ với mọi $(x, y) \in S_n$.
  - **c)** Nếu $z^T = (x + y, x - y)/\sqrt{2}$, hãy chỉ ra rằng $z^T \circ {z'}^T = (z \bullet z')^T$ và $z^T \bullet {z'}^T = (z \circ z')^T$.
  - **d)** Chứng minh rằng $x^2 + y^2 \le n^{2\beta}$ với mọi $(x, y) \in S_n$, nếu $\beta$ là hằng số trong (116). *Gợi ý:* Đặt $|z|^2 = x^2 + y^2$; chỉ cần chứng minh rằng $|z \bullet z'| \le 2^\beta = \sqrt{2}\phi$ bất cứ khi nào $0 \le y \le x$, $0 \le y' \le x'$, $|z| = r = (1 - \delta)^\beta$, $|z'| = r' = (1 + \delta)^\beta$, và $0 \le \delta \le 1$. Nếu có thêm $y = y'$, $z \bullet z'$ nằm bên trong hình elip $(a \cos\theta + b \sin\theta, b \sin\theta)$, trong đó $a = r + r'$ và $b = \sqrt{rr'}$.
- **169.** $[M46]$ Liệu $\min_\pi B(f^\pi) \le B(v_{2m+1})$ có đúng với mọi hàm đọc một lần $f$ của $2^{2m+1}$ biến không?
- **► 170.** $[M25]$ Ta hãy nói rằng một hàm Boole là "gầy" (skinny) nếu BDD của nó chứa tất cả các biến theo cách đơn giản nhất có thể: Một BDD gầy có đúng một nút nhánh $\textcircled{j}$ cho mỗi biến $x_j$, và hoặc $\text{LO}$ hoặc $\text{HI}$ là một nút thu tại mọi nhánh.
  - **a)** Có bao nhiêu hàm Boole $f(x_1, \dots, x_n)$ là gầy theo nghĩa này?
  - **b)** Có bao nhiêu hàm trong số đó là đơn điệu?
  - **c)** Hãy chỉ ra rằng $f_t(x_1, \dots, x_n) = [(x_1\dots x_n)_2 \ge t]$ là gầy khi $0 < t < 2^n$ và $t$ là số lẻ.

<!-- [Vol. 4A | Book Page 271 | PDF Page 288] -->
<a id="page-271"></a>

  - **d)** *Đối ngẫu* của hàm $f_t$ trong phần (c) là gì?
  - **e)** Hãy giải thích cách tìm các công thức CNF và DNF ngắn nhất cho $f_t$, khi biết $t$.
- **171.** $[M26]$ Tiếp tục bài tập 170, hãy chỉ ra rằng một hàm là *đọc một lần* và *chính quy* khi và chỉ khi nó gầy và đơn điệu.
- **172.** $[M27]$ Có bao nhiêu hàm gầy $f(x_1, \dots, x_n)$ đồng thời là các hàm Horn? Có bao nhiêu hàm trong số đó có tính chất là *cả* $f$ lẫn $\bar{f}$ đều thỏa mãn điều kiện của Horn?
- **► 173.** $[HM28]$ Có chính xác bao nhiêu hàm Boole $f(x_1, \dots, x_n)$ trở nên gầy sau một phép sắp xếp lại nào đó của các biến, $f(x_{1\pi}, \dots, x_{n\pi})$?
- **► 174.** $[M39]$ Gọi $S_n$ là số lượng hàm Boole $f(x_1, \dots, x_n)$ có BDD "mảnh" (thin) theo nghĩa là nó có đúng một nút mang nhãn $\textcircled{j}$ với $1 \le j \le n$. Hãy chỉ ra rằng $S_n$ cũng là số lượng các đối tượng tổ hợp thuộc các kiểu sau đây:
  - **a)** *Các hoán vị Dellac bậc $2n$* (cụ thể là, các hoán vị $p_1 p_2\dots p_{2n}$ sao cho $\lceil k/2 \rceil \le p_k \le n + \lceil k/2 \rceil$ với $1 \le k \le 2n$).
  - **b)** *Các hoán vị không điểm bất động Genocchi bậc $2n + 2$* (cụ thể là, các hoán vị $q_1 q_2\dots q_{2n+2}$ sao cho $q_k > k$ khi và chỉ khi $k$ lẻ, với $1 \le k \le 2n + 2$; ngoài ra $q_k \ne k$ trong một hoán vị không điểm bất động).
  - **c)** *Các khẩu súng lục Dumont bất khả quy bậc $2n + 2$* (cụ thể là, các dãy $r_1 r_2\dots r_{2n+2}$ sao cho $k \le r_k \le 2n + 2$ với $1 \le k \le 2n + 2$ và $\{r_1, r_2, \dots, r_{2n+2}\} = \{2, 4, 6, \dots, 2n, 2n + 2\}$, với tính chất đặc biệt là $2k \in \{r_1, \dots, r_{2k-1}\}$ với $1 \le k \le n$).
  - **d)** Các đường đi từ $(1, 0)$ tới $(2n + 2, 0)$ trong đồ thị có hướng
    $$
    \begin{array}{r@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}c@{\;}l}
    & & & & & & & & & & (7,3) & \longrightarrow & (8,3) & \longrightarrow & \cdots \\
    & & & & & & & & & & \uparrow & & \downarrow & & \\
    & & & & & & (5,2) & \longrightarrow & (6,2) & \longrightarrow & (7,2) & \longrightarrow & (8,2) & \longrightarrow & \cdots \\
    & & & & & & \uparrow & & \downarrow & & \uparrow & & \downarrow & & \\
    & & (3,1) & \longrightarrow & (4,1) & \longrightarrow & (5,1) & \longrightarrow & (6,1) & \longrightarrow & (7,1) & \longrightarrow & (8,1) & \longrightarrow & \cdots \\
    & & \uparrow & & \downarrow & & \uparrow & & \downarrow & & \uparrow & & \downarrow & & \\
    (1,0) & \longrightarrow & (2,0) & \longrightarrow & (3,0) & \longrightarrow & (4,0) & \longrightarrow & (5,0) & \longrightarrow & (6,0) & \longrightarrow & (7,0) & \longrightarrow & (8,0) & \longrightarrow & \cdots & .
    \end{array}
    $$
  (Lưu ý rằng các đối tượng thuộc kiểu (d) rất dễ đếm.)
- **175.** $[M30]$ Tiếp tục bài tập 174, hãy tìm một cách liệt kê các hàm Boole mà BDD của chúng chứa đúng $b_{j-1}$ nút mang nhãn $\textcircled{j}$, khi biết một hồ sơ $(b_0, \dots, b_{n-1}, b_n)$.
- **176.** $[M35]$ Để hoàn tất chứng minh của Định lý X, ta sẽ sử dụng bài tập 6.4–78, vốn phát biểu rằng $\{h_{a,b} \mid a \in A \text{ và } b \in B\}$ là một họ phổ dụng gồm các hàm băm từ $n$ bit sang $l$ bit, khi $h_{a,b}(x) = ((ax + b) \gg (n - l)) \bmod 2^l$, $A = \{a \mid 0 < a < 2^n, a \text{ lẻ}\}$, $B = \{b \mid 0 \le b < 2^{n-l}\}$, và $0 \le l \le n$. Đặt $I = \{h_{a,b}(p) \mid p \in P\}$ và $J = \{h_{a,b}(q) \mid q \in Q\}$.
  - **a)** Hãy chỉ ra rằng nếu $2^l - 1 \le 2^{t-1}\epsilon / (1 - \epsilon)$, thì tồn tại các hằng số $a \in A$ và $b \in B$ sao cho $|I| \ge (1 - \epsilon)2^l$ và $|J| \ge (1 - \epsilon)2^l$.
  - **b)** Với một $a$ như vậy, đặt $J = \{j_1, \dots, j_{|J|}\}$ trong đó $0 = j_1 < \dots < j_{|J|}$, và chọn $Q' = \{q_1, \dots, q_{|J|}\} \subseteq Q$ sao cho $h_{a,b}(q_k) = j_k$ với $1 \le k \le |J|$. Gọi $g(q)$ là $l - 1$ bit ở giữa của $aq$, cụ thể là $(aq \gg (n - l + 1)) \bmod 2^{l-1}$. Hãy chứng minh rằng $g(q) \ne g(q')$ bất cứ khi nào $q$ và $q'$ là các phần tử phân biệt của tập hợp $Q'' = \{q_1, q_3, \dots, q_{2\lceil |J|/2 \rceil - 1}\}$.
  - **c)** Chứng minh rằng tập hợp $Q^*$ sau đây thỏa mãn điều kiện (120), khi $l \ge 3$ và $y = a$:
    $$
    Q^* = \{q \mid q \in Q'',\; g(q) \text{ chẵn, và } g(p) + g(q) = 2^{l-1} \text{ với một } p \in P \text{ nào đó}\}.
    $$
  - **d)** Cuối cùng, hãy chỉ ra rằng $|Q^*|$ đủ lớn để chứng minh Định lý X.
- **177.** $[M22]$ Hãy hoàn tất chứng minh của Định lý A bằng cách chặn toàn bộ tựa hồ sơ.
- **178.** $[M24]$ (Amano và Maruoka.) Hãy cải thiện hằng số trong (121) bằng cách sử dụng một thứ tự biến tốt hơn: $Z_n(x_{2n-1}, x_1, x_3, \dots, x_{2n-3}; x_{2n}, x_2, x_4, \dots, x_{2n-2})$.

<!-- [Vol. 4A | Book Page 272 | PDF Page 289] -->
<a id="page-272"></a>

- **179.** $[M47]$ Bit chính giữa của phép nhân có thỏa mãn $B_{\min}(Z_n) = \Theta(2^{6n/5})$ không?
- **180.** $[M27]$ Chứng minh Định lý Y, sử dụng gợi ý được nêu trong bài.
- **181.** $[M21]$ Gọi $L_{m,n}$ là *hàm bit dẫn đầu* $Z_{m,n}^{(m+n)}(x_1, \dots, x_m; y_1, \dots, y_n)$. Hãy chứng minh rằng $B_{\min}(L_{m,n}) = O(2^m n)$ khi $m \le n$.
- **182.** $[M38]$ (I. Wegener.) Liệu $B_{\min}(L_{n,n})$ có tăng theo hàm mũ khi $n \to \infty$ không?
- **► 183.** $[M25]$ Hãy vẽ một vài mức đầu tiên của BDD cho "hàm bit dẫn đầu giới hạn"
  $$
  \bigl[(.x_1 x_3 x_5\dots)_2 + (.x_2 x_4 x_6\dots)_2 \ge \tfrac{1}{2}\bigr],
  $$
  vốn có vô hạn biến Boole. Có bao nhiêu nút $b_k$ ở mức $k$? (Ta không cho phép $(.x_1 x_3 x_5\dots)_2$ hoặc $(.x_2 x_4 x_6\dots)_2$ kết thúc bằng vô hạn các số $1$.)
- **184.** $[M23]$ Các hồ sơ BDD và ZDD của hàm hoán vị $P_m$ là gì?
- **185.** $[M25]$ $Z(f)$ có thể lớn đến mức nào, khi $f$ là một hàm Boole đối xứng của $n$ biến? (Xem bài tập 44.)
- **186.** $[10]$ Hàm Boole nào của $\{x_1, x_2, x_3, x_4, x_5, x_6\}$ có ZDD là '![ZDD trong bài tập 186](../../assets/vol4a/fig_07_1_4_ex186.png)'?
- **► 187.** $[20]$ Hãy vẽ các ZDD cho tất cả 16 hàm Boole $f(x_1, x_2)$ của hai biến.
- **188.** $[16]$ Hãy biểu diễn 16 hàm Boole $f(x_1, x_2)$ dưới dạng các họ tập con của $\{1, 2\}$.
- **189.** $[18]$ Những hàm $f(x_1, \dots, x_n)$ nào có ZDD trùng với BDD của chúng?
- **190.** $[20]$ Hãy mô tả tất cả các hàm $f$ mà đối với chúng (a) $Q(f) = B(f)$; (b) $Q(f) = Z(f)$.
- **► 191.** $[HM25]$ Có bao nhiêu hàm $f(x_1, \dots, x_n)$ không có $\boxed{\perp}$ trong ZDD của chúng?
- **192.** $[M20]$ Định nghĩa biến đổi $Z$ của các xâu nhị phân như sau: $\epsilon^Z = \epsilon$, $0^Z = 0$, $1^Z = 1$, và
  $$
  (\alpha\beta)^Z = \begin{cases}
  \alpha^Z \alpha^Z, & \text{nếu } |\alpha| = n \text{ và } \beta = 0^n; \\
  \alpha^Z 0^n, & \text{nếu } |\alpha| = n \text{ và } \beta = \alpha; \\
  \alpha^Z \beta^Z, & \text{nếu } |\alpha| = |\beta| - 1, \text{ hoặc nếu } |\alpha| = |\beta| = n \text{ và } \alpha \ne \beta \ne 0^n.
  \end{cases}
  $$
  - **a)** $11001001000011111^Z$ là gì?
  - **b)** Đúng hay sai: $(\tau^Z)^Z = \tau$ với mọi xâu nhị phân $\tau$.
  - **c)** Nếu $f(x_1, \dots, x_n)$ là một hàm Boole có bảng chân trị $\tau$, gọi $f^Z(x_1, \dots, x_n)$ là hàm Boole có bảng chân trị $\tau^Z$. Hãy chỉ ra rằng hồ sơ của $f$ gần như giống hệt với hồ sơ $z$ của $f^Z$, và ngược lại. (Do đó Định lý U đúng cho cả ZDD lẫn BDD, và các thống kê như (80) cũng có hiệu lực đối với các hồ sơ $z$.)
- **193.** $[M21]$ Tiếp tục bài tập 192, $S_k^Z(x_1, \dots, x_n)$ là gì khi $0 \le k \le n$?
- **194.** $[M25]$ Có bao nhiêu hàm $f(x_1, \dots, x_n)$ có hồ sơ $z$ là $(1, \dots, 1)$? (Xem bài tập 174.)
- **195.** $[24]$ Hãy tìm $Z(M_2)$, $Z_{\min}(M_2)$, và $Z_{\max}(M_2)$, trong đó $M_2$ là bộ ghép kênh 4 đường.
- **196.** $[M21]$ Hãy tìm một hàm $f(x_1, \dots, x_n)$ sao cho $Z(f) = O(n)$ và $Z(\bar{f}) = \Omega(n^2)$.
- **197.** $[25]$ Hãy sửa đổi thuật toán của bài tập 138 sao cho nó tính "biểu đồ hồ sơ $z$ tổng thể" của $f$. (Khi đó $Z_{\min}(f)$ và $Z_{\max}(f)$ có thể được tìm thấy như trong bài tập 133.)
- **► 198.** $[23]$ Hãy giải thích cách tính $\text{AND}(f, g)$ bằng ZDD thay vì BDD (xem (55)).
- **199.** $[21]$ Tương tự, hãy cài đặt (a) $\text{OR}(f, g)$, (b) $\text{XOR}(f, g)$, (c) $\text{BUTNOT}(f, g)$.
- **200.** $[21]$ Và tương tự, hãy cài đặt $\text{MUX}(f, g, h)$ cho các ZDD (xem (62)).
- **201.** $[22]$ Các hàm chiếu $x_j$ mỗi hàm đều có một BDD 3 nút đơn giản, nhưng biểu diễn ZDD của chúng lại phức tạp hơn. Đâu là một cách tốt để cài đặt các hàm này trong một bộ công cụ ZDD đa dụng?

<!-- [Vol. 4A | Book Page 273 | PDF Page 290] -->
<a id="page-273"></a>

- **202.** $[24]$ Cần có những thay đổi gì đối với thuật toán hoán đổi tại chỗ của bài tập 147, khi các mức $\textcircled{u} \leftrightarrow \textcircled{v}$ được đổi chỗ cho nhau trong một cơ sở ZDD thay vì một cơ sở BDD?
- **► 203.** $[M24]$ (*Đại số họ.*) Các quy ước đại số sau đây rất hữu ích khi làm việc với các họ hữu hạn gồm các tập con hữu hạn của các số nguyên dương, và với biểu diễn của chúng dưới dạng ZDD. Những họ đơn giản nhất như vậy là *họ rỗng*, được ký hiệu bởi $\emptyset$ và biểu diễn bởi $\boxed{\perp}$; *họ đơn vị* $\{\emptyset\}$, được ký hiệu bởi $\epsilon$ và biểu diễn bởi $\boxed{\top}$; và *các họ sơ cấp* $\{\{j\}\}$ với $j \ge 1$, được ký hiệu bởi $e_j$ và biểu diễn bởi một nút nhánh $\textcircled{j}$ với $\text{LO} = \boxed{\perp}$ và $\text{HI} = \boxed{\top}$. (Bài tập 186 minh họa ZDD cho $e_3$.)
  
  Hai họ $f$ và $g$ có thể được kết hợp bằng các phép toán tập hợp thông thường:
  - *Hợp* $f \cup g = \{\alpha \mid \alpha \in f \text{ hoặc } \alpha \in g\}$ được cài đặt bởi $\text{OR}(f, g)$;
  - *Giao* $f \cap g = \{\alpha \mid \alpha \in f \text{ và } \alpha \in g\}$ được cài đặt bởi $\text{AND}(f, g)$;
  - *Hiệu* $f \setminus g = \{\alpha \mid \alpha \in f \text{ và } \alpha \notin g\}$ được cài đặt bởi $\text{BUTNOT}(f, g)$;
  - *Hiệu đối xứng* $f \oplus g = (f \setminus g) \cup (g \setminus f)$ được cài đặt bởi $\text{XOR}(f, g)$.
  
  Và ta cũng định nghĩa ba cách mới để xây dựng các họ tập con:
  - *Nối* (join) $f \sqcup g = \{\alpha \cup \beta \mid \alpha \in f \text{ và } \beta \in g\}$, đôi khi chỉ viết là $fg$;
  - *Gặp* (meet) $f \sqcap g = \{\alpha \cap \beta \mid \alpha \in f \text{ và } \beta \in g\}$;
  - *Delta* $f \boxplus g = \{\alpha \oplus \beta \mid \alpha \in f \text{ và } \beta \in g\}$.
  
  Cả ba phép toán đều có tính giao hoán và kết hợp: $f \sqcup g = g \sqcup f$, $f \sqcup (g \sqcup h) = (f \sqcup g) \sqcup h$, v.v.
  - **a)** Giả sử $f = \bigl\{\emptyset, \{1, 2\}, \{1, 3\}\bigr\} = \epsilon \cup \bigl(e_1 \sqcup (e_2 \cup e_3)\bigr)$ và $g = \bigl\{\{1, 2\}, \{3\}\bigr\} = (e_1 \sqcup e_2) \cup e_3$. $f \sqcup g$ và $(f \sqcap g) \setminus (f \boxplus e_1)$ là gì?
  - **b)** Bất kỳ họ $f$ nào cũng có thể được coi là một hàm Boole $f(x_1, x_2, \dots)$, trong đó $\alpha \in f \iff f([1 \in \alpha], [2 \in \alpha], \dots) = 1$. Hãy mô tả các phép toán $\sqcup$, $\sqcap$, và $\boxplus$ theo các công thức logic Boole.
  - **c)** Những công thức nào sau đây đúng với mọi họ $f$, $g$, và $h$? (i) $f \sqcup (g \cup h) = (f \sqcup g) \cup (f \sqcup h)$; (ii) $f \sqcap (g \cup h) = (f \sqcap g) \cup (f \sqcap h)$; (iii) $f \sqcup (g \sqcap h) = (f \sqcup g) \sqcap (f \sqcup h)$; (iv) $f \cup (g \sqcup h) = (f \cup g) \sqcup (f \cup h)$; (v) $f \boxplus \emptyset = \emptyset \sqcap g = h \sqcup \emptyset$; (vi) $f \sqcap \epsilon = \epsilon$.
  - **d)** Ta nói rằng $f$ và $g$ *trực giao*, viết là $f \perp g$, nếu $\alpha \cap \beta = \emptyset$ với mọi $\alpha \in f$ và mọi $\beta \in g$. Khẳng định nào sau đây là đúng với mọi họ $f$ và $g$? (i) $f \perp g \iff f \sqcap g = \epsilon$; (ii) $f \perp g \implies |f \sqcup g| = |f||g|$; (iii) $|f \sqcup g| = |f||g| \implies f \perp g$; (iv) $f \perp g \iff f \sqcup g = f \boxplus g$.
  - **e)** Hãy mô tả tất cả các họ $f$ mà các khẳng định sau đây đúng: (i) $f \cup g = g$ với mọi $g$; (ii) $f \sqcup g = g$ với mọi $g$; (iii) $f \sqcap g = g$ với mọi $g$; (iv) $f \sqcup (e_1 \sqcup e_2) = f$; (v) $f \sqcup (e_1 \cup e_2) = f$; (vi) $f \boxplus ((e_1 \sqcup e_2) \cup e_3) = f$; (vii) $f \boxplus f = \epsilon$; (viii) $f \sqcap f = f$.
- **► 204.** $[M25]$ Tiếp tục bài tập 203, hai phép toán nữa cũng rất quan trọng:
  - *thương* $f / g = \{\alpha \mid \alpha \cup \beta \in f \text{ và } \alpha \cap \beta = \emptyset, \text{ với mọi } \beta \in g\}$.
  - *phần dư* $f \bmod g = f \setminus \bigl(g \sqcup (f / g)\bigr)$.
  
  Thương đôi khi còn được gọi là "phần bù đại số" (cofactor) của $f$ đối với $g$.
  - **a)** Chứng minh rằng $f / (g \cup h) = (f / g) \cap (f / h)$.
  - **b)** Giả sử $f = \bigl\{\{1, 2\}, \{1, 3\}, \{2\}, \{3\}, \{4\}\bigr\}$. $f / e_2$ và $f / (f / e_2)$ là gì?
  - **c)** Hãy rút gọn các biểu thức $f / \emptyset$, $f / \epsilon$, $f / f$, và $(f \bmod g) / g$, với $f$ và $g$ tùy ý.
  - **d)** Hãy chỉ ra rằng $f / g = f / (f / (f / g))$. *Gợi ý:* Bắt đầu với quan hệ $g \subseteq f / (f / g)$.
  - **e)** Chứng minh rằng $f / g$ cũng có thể được định nghĩa là $\bigcup \{h \mid g \sqcup h \subseteq f \text{ và } g \perp h\}$.
  - **f)** Cho $f$ và $j$, hãy chỉ ra rằng $f$ có một biểu diễn duy nhất $(e_j \sqcup g) \cup h$ với $e_j \perp (g \cup h)$.
  - **g)** Đúng hay sai: $(f \sqcup g) \bmod e_j = (f \bmod e_j) \sqcup (g \bmod e_j)$; $(f \sqcap g) / e_j = (f / e_j) \sqcap (g / e_j)$.
- **205.** $[M25]$ Hãy cài đặt năm phép toán cơ bản của đại số họ, cụ thể là (a) $f \sqcup g$, (b) $f \sqcap g$, (c) $f \boxplus g$, (d) $f / g$, và (e) $f \bmod g$, sử dụng các quy ước của bài tập 198.

<!-- [Vol. 4A | Book Page 274 | PDF Page 291] -->
<a id="page-274"></a>

- **206.** $[M46]$ Thời gian chạy trường hợp xấu nhất của các thuật toán trong bài tập 205 là bao nhiêu?
- **► 207.** $[M25]$ Khi cần một hoặc nhiều hàm chiếu $x_j$ trong các ứng dụng, như trong bài tập 201, phép toán "đối xứng hóa" sau đây hóa ra lại rất tiện lợi:
  $$
  (e_{i_1} \cup e_{i_2} \cup \dots \cup e_{i_l}) \mathbin{\S} k = S_k(x_{i_1}, x_{i_2}, \dots, x_{i_l}), \qquad \text{số nguyên } k \ge 0.
  $$
  Ví dụ, $e_j \mathbin{\S} 1 = x_j$; $e_j \mathbin{\S} 0 = \bar{x}_j$; $(e_i \cup e_j) \mathbin{\S} 1 = x_i \oplus x_j$; $(e_2 \cup e_3 \cup e_5) \mathbin{\S} 2 = (x_2 \wedge x_3 \wedge \bar{x}_5) \vee (x_2 \wedge \bar{x}_3 \wedge x_5) \vee (\bar{x}_2 \wedge x_3 \wedge x_5)$. Hãy chỉ ra rằng rất dễ cài đặt phép toán này. (Lưu ý rằng $e_{i_1} \cup \dots \cup e_{i_l}$ có một ZDD rất đơn giản có kích thước $l + 2$, khi $l > 0$.)
- **► 208.** $[16]$ Bằng cách sửa đổi Thuật toán C, hãy chỉ ra rằng tất cả các nghiệm của một hàm Boole có thể dễ dàng được đếm khi biết ZDD của nó thay vì BDD của nó.
- **209.** $[M21]$ Hãy giải thích cách tính bảng chân trị khai triển đầy đủ của một hàm Boole từ biểu diễn ZDD của nó. (Xem bài tập 31.)
- **► 210.** $[23]$ Cho ZDD của $f$, hãy chỉ ra cách xây dựng ZDD cho hàm
  $$
  g(x) = \bigl[f(x) = 1 \text{ và } \nu x = \max\{\nu y \mid f(y) = 1\}\bigr].
  $$
- **211.** $[M20]$ Khi $f$ mô tả các nghiệm của một bài toán phủ chính xác, liệu $Z(f) \le B(f)$ có đúng không?
- **► 212.** $[25]$ Đâu là một cách tốt để tính ZDD cho một bài toán phủ chính xác?
- **213.** $[16]$ Tại sao bàn cờ vua bị cắt góc không thể được phủ hoàn hảo bằng các quân đô-mi-nô?
- **► 214.** $[21]$ Khi một hình nào đó được phủ bởi các quân đô-mi-nô, ta nói rằng cách phủ đó là *không có đường đứt gãy* (faultfree) nếu mọi đường thẳng đi qua phần trong của hình cũng đi qua phần trong của một quân đô-mi-nô nào đó. Ví dụ, cách phủ bên phải trong (127) là không có đường đứt gãy, nhưng cách phủ ở giữa thì không phải vậy; còn cách phủ bên trái thì có vô số đường đứt gãy.
  
  Có bao nhiêu cách phủ đô-mi-nô của một bàn cờ vua là không có đường đứt gãy?
- **215.** $[21]$ Các tấm chiếu tatami của Nhật Bản là các hình chữ nhật $1 \times 2$ theo truyền thống được dùng để trải kín sàn nhà hình chữ nhật sao cho không có bốn tấm chiếu nào gặp nhau tại bất kỳ góc nào. Ví dụ, Hình 29(a) cho thấy một mẫu $6 \times 5$ từ ấn bản năm 1641 của cuốn sách *Jinkōki* của Mitsuyoshi Yoshida, xuất bản lần đầu năm 1627.
  
  Hãy tìm tất cả các cách phủ đô-mi-nô của một bàn cờ vua đồng thời cũng là các cách lát chiếu tatami.

![Hình 29. Hai ví dụ đẹp: (a) Một cách lát chiếu tatami thế kỷ 17; (b) một cách phủ đô-mi-nô ba màu.](../../assets/vol4a/fig_07_29.png)

**Hình 29.** Hai ví dụ đẹp: (a) Một cách lát chiếu tatami thế kỷ 17; (b) một cách phủ đô-mi-nô ba màu.

- **► 216.** $[30]$ Hình 29(b) cho thấy một bàn cờ vua được phủ bằng các quân đô-mi-nô màu đỏ, trắng, và xanh lam, theo cách sao cho không có hai quân đô-mi-nô cùng màu nào nằm cạnh nhau.
  - **a)** Có bao nhiêu cách thực hiện điều này?
  - **b)** Có bao nhiêu cách phủ trong số 12,988,816 cách phủ đô-mi-nô là tô được bằng 3 màu?
- **217.** $[29]$ Cách phủ mô-nô-mi-nô/đô-mi-nô/trô-mi-nô được minh họa trong (130) tình cờ thỏa mãn thêm một ràng buộc bổ sung: *Không có hai mảnh đồng dạng nào nằm kề nhau.* Có bao nhiêu cách phủ trong số 92 nghìn tỷ tỷ cách phủ được nhắc đến trong bài là "tách biệt", theo nghĩa này?
- **► 218.** $[24]$ Hãy áp dụng các kỹ thuật BDD và ZDD cho bài toán các cặp Langford, được thảo luận ở đầu chương này.

<!-- [Vol. 4A | Book Page 275 | PDF Page 292] -->
<a id="page-275"></a>

- **219.** $[20]$ $Z(F)$ bằng bao nhiêu khi $F$ là họ (a) $\texttt{WORDS}(1000)$; $\dots$; (e) $\texttt{WORDS}(5000)$?
- **► 220.** $[21]$ Hồ sơ $z$ của 5757 từ SGB, được biểu diễn bằng 130 biến $a_1\,..\,z_5$ như đã thảo luận trong (131), là $(1, 1, 1, \dots, 1, 1, 1, 23, 3, \dots, 6, 2, 0, 3, 2, 1, 1, 2)$.
  - **a)** Hãy giải thích các phần tử 23 và 3, tương ứng với các biến $a_2$ và $b_2$.
  - **b)** Hãy giải thích các phần tử cuối cùng $0, 3, 2, 1, 1, 2$, tương ứng với $v_5, w_5, x_5$, v.v.
- **► 221.** $[M27]$ Chỉ cần 5020 nút để biểu diễn 5757 từ năm chữ cái phổ biến nhất của tiếng Anh, khi sử dụng cách biểu diễn 130 biến, nhờ các tính chất ngôn ngữ học đặc biệt. Nhưng có tới $26^5 = 11{,}881{,}376$ từ năm chữ cái khả dĩ. Giả sử ta chọn ngẫu nhiên 5757 từ trong số đó; khi ấy trung bình ZDD sẽ lớn cỡ nào?
- **► 222.** $[27]$ Khi đại số họ được áp dụng cho các từ năm chữ cái như trong (131), 130 biến được gọi là $a_1, b_1, \dots, z_5$ thay vì $x_1, x_2, \dots, x_{130}$; và các họ sơ cấp tương ứng được ký hiệu bởi các ký hiệu $\texttt{a}_1, \texttt{b}_1, \dots, \texttt{z}_5$ thay vì $e_1, e_2, \dots, e_{130}$. Như vậy họ $F = \texttt{WORDS}(5757)$ có thể được xây dựng bằng cách tổng hợp công thức
  $$
  F = (\texttt{w}_1 \sqcup \texttt{h}_2 \sqcup \texttt{i}_3 \sqcup \texttt{c}_4 \sqcup \texttt{h}_5) \cup \dots \cup (\texttt{f}_1 \sqcup \texttt{u}_2 \sqcup \texttt{n}_3 \sqcup \texttt{n}_4 \sqcup \texttt{y}_5) \cup \dots \cup (\texttt{p}_1 \sqcup \texttt{u}_2 \sqcup \texttt{p}_3 \sqcup \texttt{a}_4 \sqcup \texttt{l}_5).
  $$
  - **a)** Gọi $\wp$ là *họ vũ trụ* (universal family) gồm tất cả các tập con của $\{a_1, \dots, z_5\}$, còn được gọi là "tập lũy thừa" (power set). Công thức $F \sqcap \wp$ có ý nghĩa gì?
  - **b)** Đặt $X = X_1 \sqcup \dots \sqcup X_5$, trong đó $X_j = \{\texttt{a}_j, \texttt{b}_j, \dots, \texttt{z}_j\}$. Hãy diễn giải công thức $F \sqcap X$.
  - **c)** Hãy tìm một công thức đơn giản cho tất cả các từ của $F$ khớp với mẫu $\texttt{t*u*h}$.
  - **d)** Hãy tìm một công thức cho tất cả các từ SGB chứa đúng $k$ nguyên âm, với $0 \le k \le 5$ (chỉ coi $\texttt{a}$, $\texttt{e}$, $\texttt{i}$, $\texttt{o}$, và $\texttt{u}$ là các nguyên âm). Đặt $V_j = \texttt{a}_j \cup \texttt{e}_j \cup \texttt{i}_j \cup \texttt{o}_j \cup \texttt{u}_j$.
  - **e)** Có bao nhiêu mẫu trong đó đúng ba chữ cái được chỉ định mà khớp với ít nhất một từ SGB? (Ví dụ, $\texttt{m*tc*}$ là một mẫu như vậy.) Hãy đưa ra một công thức.
  - **f)** Có bao nhiêu mẫu trong số đó khớp ít nhất hai lần (ví dụ, $\texttt{*atc*}$)?
  - **g)** Hãy biểu diễn tất cả các từ vẫn là từ hợp lệ khi một chữ '$\texttt{b}$' được đổi thành '$\texttt{o}$'.
  - **h)** Ý nghĩa của công thức $F / V_2$ là gì?
  - **i)** Hãy đối chiếu $(X_1 \sqcup V_2 \sqcup V_3 \sqcup V_4 \sqcup X_5) \cap F$ với $(X_1 \sqcup X_5) \setminus \bigl((\wp \setminus F) / (V_2 \sqcup V_3 \sqcup V_4)\bigr)$.
- **223.** $[28]$ Một "từ trung vị" (median word) là một từ năm chữ cái $\mu = \mu_1\dots \mu_5$ có thể thu được từ ba từ $\alpha = \alpha_1\dots \alpha_5$, $\beta = \beta_1\dots \beta_5$, $\gamma = \gamma_1\dots \gamma_5$ theo quy tắc $[\alpha_i = \mu_i] + [\beta_i = \mu_i] + [\gamma_i = \mu_i] = 2$ với $1 \le i \le 5$. Ví dụ, $\texttt{mixed}$ là một từ trung vị của các từ $\{\texttt{fixed}, \texttt{mixer}, \texttt{mound}\}$, và cũng là của $\{\texttt{mated}, \texttt{mixup}, \texttt{nixed}\}$. Nhưng $\texttt{noted}$ không phải là một từ trung vị của $\{\texttt{notes}, \texttt{voted}, \texttt{naked}\}$, bởi vì mỗi từ đó đều có chữ $\texttt{e}$ ở vị trí 4.
  - **a)** Hãy chỉ ra rằng $\{d(\alpha, \mu), d(\beta, \mu), d(\gamma, \mu)\}$ hoặc bằng $\{1, 1, 3\}$ hoặc bằng $\{1, 2, 2\}$ bất cứ khi nào $\mu$ là một từ trung vị của $\{\alpha, \beta, \gamma\}$. (Ở đây $d$ ký hiệu khoảng cách Hamming.)
  - **b)** Có thể thu được bao nhiêu từ trung vị từ $\texttt{WORDS}(n)$, khi $n = 100$? $1000$? $5757$?
  - **c)** Có bao nhiêu từ trung vị trong số đó thuộc về $\texttt{WORDS}(m)$, khi $m = 100$? $1000$? $5757$?
- **► 224.** $[20]$ Giả sử ta lập ZDD cho tất cả các đường đi từ nguồn tới đích trong một dag, như trong Hình 28, khi dag đó tình cờ là một rừng; nghĩa là, giả sử rằng mọi đỉnh không phải đỉnh nguồn của dag đều có bậc vào bằng 1. Hãy chỉ ra rằng ZDD tương ứng về bản chất giống hệt như cây nhị phân biểu diễn rừng đó dưới "tương ứng tự nhiên giữa rừng và cây nhị phân," các Phương trình 2.3.2–(1) đến 2.3.2–(3).
- **► 225.** $[30]$ Hãy thiết kế một thuật toán tạo ra một ZDD cho tất cả các tập hợp cạnh tạo thành một đường đi đơn từ $s$ tới $t$, khi biết một đồ thị và hai đỉnh phân biệt $\{s, t\}$ của đồ thị đó.
- **► 226.** $[20]$ Hãy sửa đổi thuật toán của bài tập 225 sao cho nó mang lại một ZDD cho tất cả *các chu trình* đơn trong một đồ thị cho trước.
- **227.** $[20]$ Tương tự, hãy sửa đổi nó sao cho nó chỉ xét *các đường đi Hamilton* từ $s$ tới $t$.

<!-- [Vol. 4A | Book Page 276 | PDF Page 293] -->
<a id="page-276"></a>

- **228.** $[21]$ Và biến đổi nó thêm một lần nữa, cho các đường đi Hamilton từ $s$ tới *bất kỳ* đỉnh nào khác.
- **229.** $[15]$ Có 587,218,421,488 đường đi từ $\texttt{CA}$ tới $\texttt{ME}$ trong đồ thị (18), nhưng chỉ có 437,525,772,584 đường đi như vậy trong (133). Hãy giải thích sự chênh lệch này.
- **230.** $[25]$ Hãy tìm các đường đi Hamilton của (133) có tổng độ dài nhỏ nhất và lớn nhất. Độ dài *trung bình* là bao nhiêu, nếu mọi đường đi Hamilton đều có khả năng xảy ra ngang nhau?
- **231.** $[23]$ Một quân vua có thể đi từ một góc của bàn cờ vua tới góc đối diện theo bao nhiêu cách, mà không bao giờ đi vào cùng một ô hai lần? (Đây là các đường đi đơn từ góc này sang góc kia của đồ thị $P_8 \mathbin{\boxtimes} P_8$.)
- **► 232.** $[23]$ Tiếp tục bài tập 231, một *hành trình của quân vua* (king's tour) trên bàn cờ vua là một chu trình Hamilton có hướng của $P_8 \mathbin{\boxtimes} P_8$. Hãy xác định số lượng chính xác các hành trình của quân vua. Hành trình của quân vua dài nhất khả dĩ là bao nhiêu, tính theo khoảng cách Euclid đã đi qua?
- **► 233.** $[25]$ Hãy thiết kế một thuật toán xây dựng một ZDD cho họ tất cả *các chu trình có hướng* của một đồ thị có hướng cho trước. (Xem bài tập 226.)
- **234.** $[22]$ Hãy áp dụng thuật toán của bài tập 233 cho đồ thị có hướng trên 49 mã bưu điện $\texttt{AL}, \texttt{AR}, \dots, \texttt{WY}$ của (18), với $\texttt{XY} \longrightarrow \texttt{YZ}$ như trong bài tập 7–54(b). Ví dụ, một chu trình có hướng như vậy là $\texttt{NC} \longrightarrow \texttt{CT} \longrightarrow \texttt{TN} \longrightarrow \texttt{NC}$. Có bao nhiêu chu trình có hướng khả dĩ? Độ dài chu trình nhỏ nhất và lớn nhất là bao nhiêu?
- **235.** $[22]$ Hãy lập một đồ thị có hướng trên các từ năm chữ cái của tiếng Anh bằng cách nói rằng $x \longrightarrow y$ khi ba chữ cái cuối của $x$ khớp với ba chữ cái đầu của $y$ (ví dụ, $\texttt{crown} \longrightarrow \texttt{owner}$). Đồ thị có hướng này có bao nhiêu chu trình có hướng? Chu trình dài nhất và ngắn nhất là gì?
- **► 236.** $[M25]$ Nhiều mở rộng cho đại số họ của bài tập 203 tự gợi mở khi ZDD được áp dụng cho các bài toán tổ hợp, bao gồm năm phép toán sau đây trên các họ tập hợp:
  - *Các phần tử cực đại* $f^\uparrow = \{\alpha \in f \mid \beta \in f \text{ và } \alpha \subseteq \beta \text{ kéo theo } \alpha = \beta\}$;
  - *Các phần tử cực tiểu* $f^\downarrow = \{\alpha \in f \mid \beta \in f \text{ và } \alpha \supseteq \beta \text{ kéo theo } \alpha = \beta\}$;
  - *Các phi tập con* (nonsubsets) $f \mathbin{\nearrow} g = \{\alpha \in f \mid \beta \in g \text{ kéo theo } \alpha \not\subseteq \beta\}$;
  - *Các phi tập bao* (nonsupersets) $f \mathbin{\searrow} g = \{\alpha \in f \mid \beta \in g \text{ kéo theo } \alpha \not\supseteq \beta\}$;
  - *Các tập đụng cực tiểu* (minimal hitting sets) $f^\sharp = \{\alpha \mid \beta \in f \text{ kéo theo } \alpha \cap \beta \ne \emptyset\}^\downarrow$.
  
  Ví dụ, khi $f$ và $g$ là các họ của bài tập 203(a) ta có $f^\uparrow = e_1 \sqcup (e_2 \cup e_3)$, $f^\downarrow = \epsilon$, $f^\sharp = \emptyset$, $g^\uparrow = g^\downarrow = g$, $g^\sharp = (e_1 \cup e_2) \sqcup e_3$, $f \mathbin{\nearrow} g = e_1 \sqcup e_3$, $f \mathbin{\searrow} g = \epsilon$, $g \mathbin{\nearrow} f = g \mathbin{\searrow} f = \emptyset$.
  - **a)** Chứng minh rằng $f \mathbin{\nearrow} g = f \setminus (f \sqcap g)$, và đưa ra một công thức tương tự cho $f \mathbin{\searrow} g$.
  - **b)** Đặt $f^C = \{\bar{\alpha} \mid \alpha \in f\} = f \boxplus U$, trong đó $U = e_1 \sqcup e_2 \sqcup \dots$ là "tập vũ trụ". Hiển nhiên $f^{CC} = f$, $(f \cup g)^C = f^C \cup g^C$, $(f \cap g)^C = f^C \cap g^C$, $(f \setminus g)^C = f^C \setminus g^C$. Hãy chỉ ra rằng ta cũng có các luật đối ngẫu $f^{\uparrow C} = f^{C\downarrow}$, $f^{\downarrow C} = f^{C\uparrow}$; $(f \sqcup g)^C = f^C \sqcap g^C$, $(f \sqcap g)^C = f^C \sqcup g^C$; $(f \mathbin{\nearrow} g)^C = f^C \mathbin{\searrow} g^C$, $(f \mathbin{\searrow} g)^C = f^C \mathbin{\nearrow} g^C$; $f^\sharp = (\wp \mathbin{\nearrow} f^C)^\downarrow$.
  - **c)** Đúng hay sai? (i) $x_1^\downarrow = e_1$; (ii) $x_1^\uparrow = e_1$; (iii) $x_1^\sharp = e_1$; (iv) $(x_1 \vee x_2)^\downarrow = e_1 \cup e_2$; (v) $(x_1 \wedge x_2)^\downarrow = e_1 \sqcup e_2$.
  - **d)** Những công thức nào sau đây đúng với mọi họ $f$, $g$, và $h$? (i) $f^{\uparrow\uparrow} = f^\uparrow$; (ii) $f^{\uparrow\downarrow} = f^\downarrow$; (iii) $f^{\downarrow\uparrow} = f^\uparrow$; (iv) $f^{\downarrow\downarrow} = f^\downarrow$; (v) $f^{\sharp\downarrow} = f^\sharp$; (vi) $f^{\sharp\uparrow} = f^\sharp$; (vii) $f^{\downarrow\sharp} = f^\sharp$; (viii) $f^{\uparrow\sharp} = f^\sharp$; (ix) $f^{\sharp\sharp} = f^\sharp$; (x) $f \mathbin{\nearrow} (g \cup h) = (f \mathbin{\nearrow} g) \cap (f \mathbin{\nearrow} h)$; (xi) $f \mathbin{\searrow} (g \cup h) = (f \mathbin{\searrow} g) \cap (f \mathbin{\searrow} h)$; (xii) $f \mathbin{\searrow} (g \cup h) = (f \mathbin{\searrow} g) \mathbin{\searrow} h$; (xiii) $f \mathbin{\nearrow} g^\uparrow = f \mathbin{\nearrow} g$; (xiv) $f \mathbin{\searrow} g^\uparrow = f \mathbin{\searrow} g$; (xv) $(f \sqcup g)^\sharp = (f^\sharp \cup g^\sharp)^\downarrow$; (xvi) $(f \cup g)^\sharp = (f^\sharp \sqcup g^\sharp)^\downarrow$.
  - **e)** Giả sử $g = \bigcup_{u \mathrel{\text{---}} v} (e_u \sqcup e_v)$ là họ tất cả các cạnh trong một đồ thị, và gọi $f$ là họ tất cả các tập độc lập. Sử dụng các phép toán của đại số họ mở rộng, hãy tìm các công thức đơn giản biểu diễn (i) $f$ theo $g$; (ii) $g$ theo $f$.

<!-- [Vol. 4A | Book Page 277 | PDF Page 294] -->
<a id="page-277"></a>

- **237.** $[25]$ Hãy cài đặt năm phép toán của bài tập 236, theo phong cách của bài tập 205.
- **► 238.** $[22]$ Hãy sử dụng ZDD để tính *các đồ thị con hai phía cảm sinh cực đại* (maximal induced bipartite subgraphs) của đồ thị lục địa Hoa Kỳ $G$ trong (18), cụ thể là các tập con cực đại $U$ sao cho $G \mid U$ không có chu trình độ dài lẻ. Có bao nhiêu tập $U$ như vậy tồn tại? Hãy đưa ra các ví dụ về tập nhỏ nhất và lớn nhất. Hãy xét cả các đồ thị con *ba phía* (tô được bằng 3 màu) cảm sinh cực đại.
- **► 239.** $[21]$ Hãy giải thích cách tính *các clique cực đại* của một đồ thị $G$ bằng cách sử dụng đại số họ, khi $G$ được chỉ định bởi các cạnh $g$ của nó như trong bài tập 236(e). Hãy tìm các tập đỉnh cực đại có thể được phủ bởi $k$ clique, với $k = 1, 2, \dots$, khi $G$ là đồ thị (18).
- **► 240.** $[22]$ Một tập hợp các đỉnh $U$ được gọi là một *tập chi phối* (dominating set) của một đồ thị nếu mọi đỉnh đều cách $U$ tối đa một bước.
  - **a)** Chứng minh rằng mọi hạt nhân của một đồ thị đều là một tập chi phối cực tiểu.
  - **b)** Đồ thị Hoa Kỳ (18) có bao nhiêu tập chi phối cực tiểu?
  - **c)** Hãy tìm bảy đỉnh của (18) chi phối 36 đỉnh trong số các đỉnh còn lại.
- **► 241.** $[28]$ *Đồ thị quân hậu* (queen graph) $Q_8$ bao gồm 64 ô vuông của một bàn cờ vua, với $u \mathrel{\text{---}} v$ khi các ô $u$ và $v$ nằm trên cùng một hàng, cột, hoặc đường chéo. Các ZDD cho (a) các hạt nhân? (b) các clique cực đại? (c) các tập chi phối cực tiểu? (d) các tập chi phối cực tiểu đồng thời là clique? (e) các đồ thị con hai phía cảm sinh cực đại của nó có kích thước bao nhiêu?
  
  Hãy minh họa từng hạng mục trong năm hạng mục này bằng cách chỉ ra các ví dụ nhỏ nhất và lớn nhất.
- **242.** $[24]$ Hãy tìm tất cả các cách cực đại để chọn các điểm trên một lưới $8 \times 8$ sao cho không có ba điểm nào thẳng hàng theo bất kỳ hệ số góc nào.
- **243.** $[M23]$ *Bao đóng* $f^\cap$ của một họ tập hợp $f$ là họ gồm tất cả các tập hợp có thể thu được bằng cách lấy giao của một hoặc nhiều phần tử của $f$.
  - **a)** Chứng minh rằng $f^\cap = \bigl\{\alpha \;\big|\; \alpha = \bigcap \{\beta \mid \beta \in f \text{ và } \beta \supseteq \alpha\}\bigr\}$.
  - **b)** Đâu là một cách tốt để tính ZDD cho $f^\cap$, khi biết ZDD cho $f$?
  - **c)** Hãy tìm hàm sinh cho $F^\cap$ khi $F = \texttt{WORDS}(5757)$ như trong bài tập 222.
- **244.** $[25]$ ZDD cho hàm liên thông của $P_3 \mathbin{\square} P_3$ (Hình 22) là gì? BDD cho hàm cây khung của cùng đồ thị đó là gì? (Xem Hệ quả S.)
- **► 245.** $[M22]$ Hãy chỉ ra rằng *các mệnh đề nguyên tố* (prime clauses) của một hàm đơn điệu $f$ là $\text{PI}(f)^\sharp$.
- **246.** $[M21]$ Chứng minh Định lý S, giả sử rằng (137) là đúng.
- **► 247.** $[M27]$ Hãy xác định số lượng hàm Boole ngọt của $n$ biến với $n \le 7$.
- **248.** $[M22]$ Đúng hay sai: Nếu $f$ và $g$ là các hàm ngọt, thì $f(x_1, \dots, x_n) \wedge g(x_1, \dots, x_n)$ cũng vậy.
- **249.** $[HM31]$ Hàm liên thông của một đồ thị là "siêu ngọt" (ultrasweet), theo nghĩa là nó ngọt dưới mọi phép hoán vị các biến của nó. Có cách đẹp đẽ nào để đặc trưng hóa các hàm Boole siêu ngọt không?
- **250.** $[28]$ Có 7581 hàm Boole đơn điệu $f(x_1, x_2, x_3, x_4, x_5)$. Các giá trị trung bình của $B(f)$ và $Z(\text{PI}(f))$ khi chọn ngẫu nhiên một hàm trong số chúng là bao nhiêu? Xác suất để $Z(\text{PI}(f)) > B(f)$ là bao nhiêu? Giá trị lớn nhất của $Z(\text{PI}(f)) / B(f)$ là bao nhiêu?
- **251.** $[M46]$ Liệu $Z(\text{PI}(f)) = O(B(f))$ có đúng với mọi hàm Boole đơn điệu $f$ không?
- **252.** $[M30]$ Khi một hàm Boole không đơn điệu, các nguyên nhân nguyên tố của nó có chứa các literal âm; ví dụ, các nguyên nhân nguyên tố của $(x_1?\; x_2 : x_3)$ là $x_1 \wedge x_2$, $\bar{x}_1 \wedge x_3$, và $x_2 \wedge x_3$. Trong những trường hợp như vậy ta có thể biểu diễn chúng một cách thuận tiện bằng các ZDD nếu ta coi chúng là các từ trong bảng chữ cái $2n$ chữ cái $\{e_1, e_1', \dots, e_n, e_n'\}$. Một "khối lập phương con" chẳng hạn như $01*0*$ khi đó là $e_1' \sqcup e_2 \sqcup e_4'$ trong đại số họ (xem 7.1.1–(29)); và $\text{PI}(x_1?\; x_2 : x_3) = (e_1 \sqcup e_2) \cup (e_1' \sqcup e_3) \cup (e_2 \sqcup e_3)$.

<!-- [Vol. 4A | Book Page 278 | PDF Page 295] -->
<a id="page-278"></a>

  Bài tập 7.1.1–116 chỉ ra rằng các hàm đối xứng của $n$ biến có thể có tới $\Omega(3^n / n)$ nguyên nhân nguyên tố. $Z(\text{PI}(f))$ có thể lớn đến mức nào khi $f$ đối xứng?
- **► 253.** $[M26]$ Tiếp tục bài tập 252, hãy chứng minh rằng nếu $f = (\bar{x}_1 \wedge f_0) \vee (x_1 \wedge f_1)$ thì ta có $\text{PI}(f) = A \cup (e_1' \sqcup B) \cup (e_1 \sqcup C)$, trong đó $A = \text{PI}(f_0 \wedge f_1)$, $B = \text{PI}(f_0) \setminus A$, và $C = \text{PI}(f_1) \setminus A$. (Phương trình (137) là trường hợp đặc biệt khi $f$ đơn điệu.)
- **► 254.** $[M23]$ Cho các hàm $f$ và $g$ của (52) là đơn điệu, với $f \subseteq g$. Hãy chứng minh rằng
  $$
  \text{PI}(g) \setminus \text{PI}(f) = \bigl(\text{PI}(g_l) \setminus \text{PI}(f_l)\bigr) \cup \bigl(\text{PI}(g_h) \setminus \text{PI}(f_h \cup g_l)\bigr).
  $$
- **► 255.** $[25]$ Một *đa họ* (multifamily) gồm các tập hợp, trong đó các phần tử của $f$ được phép xuất hiện nhiều hơn một lần, có thể được biểu diễn dưới dạng một dãy các ZDD $(f_0, f_1, f_2, \dots)$ trong đó $f_k$ là họ các tập hợp xuất hiện $(\dots a_2 a_1 a_0)_2$ lần trong $f$ với $a_k = 1$. Ví dụ, nếu $\alpha$ xuất hiện đúng $9 = (1001)_2$ lần trong đa họ, thì $\alpha$ sẽ nằm trong $f_3$ và $f_0$.
  - **a)** Hãy giải thích cách chèn và xóa các phần tử khỏi biểu diễn này của một đa họ.
  - **b)** Hãy cài đặt phép hợp đa tập hợp $h = f \uplus g$ cho các đa họ.
- **256.** $[M32]$ Bất kỳ số nguyên không âm $x$ nào cũng có thể được biểu diễn dưới dạng một họ các tập con của các lũy thừa nhị phân $U = \{2^{2^k} \mid k \ge 0\} = \{2^1, 2^2, 2^4, 2^8, \dots\}$, theo cách sau đây: Nếu $x = 2^{e_1} + \dots + 2^{e_t}$, trong đó $e_1 > \dots > e_t \ge 0$ và $t \ge 0$, thì họ tương ứng có $t$ tập hợp $E_j \subseteq U$, trong đó $2^{e_j} = \prod \{u \mid u \in E_j\}$. Ngược lại, mọi họ hữu hạn gồm các tập con hữu hạn của $U$ đều tương ứng theo cách này với một số nguyên không âm $x$. Ví dụ, số $41 = 2^5 + 2^3 + 1$ tương ứng với họ $\bigl\{\{2^1, 2^4\}, \{2^1, 2^2\}, \emptyset\bigr\}$.
  - **a)** Hãy tìm một mối liên hệ đơn giản giữa biểu diễn nhị phân của $x$ và bảng chân trị của hàm Boole tương ứng với họ của $x$.
  - **b)** Gọi $Z(x)$ là kích thước của ZDD cho họ biểu diễn $x$, khi các phần tử của $U$ được kiểm tra theo thứ tự ngược $\dots, 2^4, 2^2, 2^1$ (với các số mũ cao nhất nằm gần gốc nhất); ví dụ, $Z(41) = 5$. Hãy chỉ ra rằng $Z(x) = O(\log x / \log\log x)$.
  - **c)** Số nguyên $x$ được gọi là "thưa" nếu $Z(x)$ nhỏ hơn đáng kể so với cận trên trong (b). Hãy chứng minh rằng tổng của các số nguyên thưa là thưa, theo nghĩa là $Z(x + y) = O(Z(x)Z(y))$.
  - **d)** Hiệu bão hòa của các số nguyên thưa, $x \mathbin{\dot{-}} y$, có luôn luôn thưa không?
  - **e)** Tích của các số nguyên thưa có luôn luôn thưa không?
- **257.** $[40]$ (S. Minato.) Hãy khám phá việc sử dụng ZDD để biểu diễn các đa thức với hệ số nguyên không âm. *Gợi ý:* Bất kỳ đa thức nào như vậy theo $x$, $y$, và $z$ đều có thể được coi là một họ các tập con của $\{2, 2^2, 2^4, \dots, x, x^2, x^4, \dots, y, y^2, y^4, \dots, z, z^2, z^4, \dots\}$; ví dụ, $x^3 + 3xy + 2z$ tương ứng một cách tự nhiên với họ $\bigl\{\{x, x^2\}, \{x, y\}, \{2, x, y\}, \{2, z\}\bigr\}$.
- **► 258.** $[25]$ Cho một số nguyên dương $n$, kích thước nhỏ nhất của một BDD có đúng $n$ nghiệm là bao nhiêu? Hãy trả lời câu hỏi này cả cho một ZDD có kích thước nhỏ nhất.
- **► 259.** $[25]$ Một dãy *các dấu ngoặc đơn* có thể được mã hóa thành một xâu nhị phân bằng cách cho $0$ biểu diễn '$($' và $1$ biểu diễn '$)$'. Ví dụ, $()(())$ được mã hóa thành $011001$.
  
  Mọi rừng gồm $n$ nút đều tương ứng với một dãy gồm $2n$ dấu ngoặc đơn được *lồng nhau* đúng quy cách, theo nghĩa là các dấu ngoặc mở và đóng khớp với nhau theo cách thông thường. (Xem, ví dụ, 2.3.3–(1) hoặc 7.2.1.6–(1).) Đặt
  $$
  N_n(x_1, \dots, x_{2n}) = \bigl[x_1\dots x_{2n} \text{ biểu diễn các dấu ngoặc đơn lồng nhau đúng quy cách}\bigr].
  $$
  Ví dụ, $N_3(0, 1, 1, 0, 0, 1) = 0$ và $N_3(0, 0, 1, 0, 1, 1) = 1$; tổng quát, $N_n$ có $C_n \approx 4^n / (\sqrt{\pi}\, n^{3/2})$ nghiệm, trong đó $C_n$ là số Catalan. $B(N_n)$ và $Z(N_n)$ bằng bao nhiêu?

<!-- [Vol. 4A | Book Page 279 | PDF Page 296] -->
<a id="page-279"></a>

- **► 260.** $[M27]$ Ta sẽ thấy trong Mục 7.2.1.5 rằng mọi phân hoạch của $\{1, \dots, n\}$ thành các tập con rời nhau đều tương ứng với một "xâu tăng trưởng hạn chế" (restricted growth string) $a_1\dots a_n$, vốn là một dãy các số nguyên không âm với
  $$
  a_1 = 0 \quad \text{và} \quad a_{j+1} \le 1 + \max(a_1, \dots, a_j) \text{ với } 1 \le j < n.
  $$
  Các phần tử $j$ và $k$ thuộc cùng một tập con của phân hoạch khi và chỉ khi $a_j = a_k$.
  - **a)** Đặt $x_{j,k} = [a_j = k]$ với $0 \le k < j \le n$, và gọi $R_n$ là hàm của $\binom{n+1}{2}$ biến này nhận giá trị đúng khi và chỉ khi $a_1\dots a_n$ là một xâu tăng trưởng hạn chế. (Bằng cách nghiên cứu hàm Boole này ta có thể nghiên cứu họ tất cả các phân hoạch tập hợp, và bằng cách đặt thêm các hạn chế lên $R_n$ ta có thể nghiên cứu các phân hoạch tập hợp có những tính chất đặc biệt. Có $\varpi_{100} \approx 5 \times 10^{115}$ phân hoạch tập hợp khi $n = 100$.) Hãy tính $B(R_{100})$ và $Z(R_{100})$. $B(R_n)$ và $Z(R_n)$ xấp xỉ lớn cỡ nào khi $n \to \infty$?
  - **b)** Hãy chỉ ra rằng, với một thứ tự thích hợp của các biến $x_{j,k}$, cơ sở BDD cho $\{R_1, \dots, R_n\}$ có cùng số lượng nút như BDD cho riêng một mình $R_n$.
  - **c)** Ta cũng có thể sử dụng ít biến hơn, xấp xỉ $n \lg n$ thay vì $\binom{n+1}{2}$, nếu ta biểu diễn mỗi $a_k$ như một số nguyên nhị phân với $\lceil \lg k \rceil$ bit. Các cơ sở BDD và ZDD trong cách biểu diễn *này* của các phân hoạch tập hợp lớn cỡ nào?
- **261.** $[HM21]$ *"Ô-tô-mát hữu hạn trạng thái tất định có ít trạng thái nhất chấp nhận một ngôn ngữ chính quy cho trước bất kỳ là duy nhất."* Mối liên hệ giữa định lý nổi tiếng này của lý thuyết ô-tô-mát và lý thuyết sơ đồ quyết định nhị phân là gì?
- **262.** $[M26]$ Việc xác định các chuỗi Boole tối ưu trong Mục 7.1.2 đã được tăng tốc rất nhiều bằng cách chỉ giới hạn xem xét các hàm Boole *chuẩn tắc* (normal), theo nghĩa là $f(0, \dots, 0) = 0$. (Xem Phương trình 7.1.2–(10).) Tương tự, ta có thể giới hạn các BDD sao cho mỗi nút của chúng biểu thị một hàm chuẩn tắc.
  - **a)** Hãy giải thích cách thực hiện điều này bằng cách đưa vào "các liên kết bù" (complement links), trỏ tới phần bù của một hàm con thay vì trỏ tới chính hàm con đó.
  - **b)** Hãy chỉ ra rằng mọi hàm Boole đều có một BDD chuẩn hóa duy nhất.
  - **c)** Hãy vẽ các BDD chuẩn hóa cho 16 hàm trong bài tập 1.
  - **d)** Gọi $B^0(f)$ là kích thước của BDD chuẩn hóa cho $f$. Hãy tìm trường hợp trung bình và trường hợp xấu nhất của $B^0(f)$, đồng thời so sánh $B^0(f)$ với $B(f)$. (Xem (80) và Định lý U.)
  - **e)** Cơ sở BDD cho phép nhân $3 \times 3$ trong (58) có $B(F_1, \dots, F_6) = 52$ nút. $B^0(F_1, \dots, F_6)$ bằng bao nhiêu?
  - **f)** (54) và (55) thay đổi như thế nào, khi $\text{AND}$ được cài đặt với các liên kết bù?
- **263.** $[HM25]$ Một *mã khối tuyến tính* (linear block code) là tập hợp các véc-tơ cột nhị phân $x = (x_1, \dots, x_n)^T$ sao cho $Hx = 0$, trong đó $H$ là một "ma trận kiểm tra chẵn lẻ" $m \times n$ cho trước.
  - **a)** Mã khối tuyến tính với $n = 2^m - 1$, có các cột là các bộ $m$ nhị phân khác không từ $(0, \dots, 0, 1)^T$ đến $(1, \dots, 1, 1)^T$, được gọi là *mã Hamming*. Hãy chứng minh rằng mã Hamming sửa được 1 lỗi theo nghĩa của bài tập 7–23.
  - **b)** Đặt $f(x) = [Hx = 0]$, trong đó $H$ là một ma trận $m \times n$ không có cột nào toàn không. Hãy chỉ ra rằng hồ sơ BDD của $f$ có một mối quan hệ đơn giản với hạng của các ma trận con của $H$ mod 2, và tính $B(f)$ cho mã Hamming.
  - **c)** Tổng quát ta có thể cho $f(x) = [x \text{ là một từ mã}]$ xác định *bất kỳ* mã khối nào. Giả sử một từ mã $x = x_1\dots x_n$ nào đó đã được truyền qua một kênh có thể có nhiễu, và ta đã nhận được các bit $y = y_1\dots y_n$, trong đó kênh phân phối $y_k = x_k$ với xác suất $p_k$ cho mỗi $k$ một cách độc lập. Hãy giải thích cách xác định từ mã có khả năng xảy ra cao nhất $x$, khi biết $y$, $p_1, \dots, p_n$, và BDD cho $f$.

<!-- [Vol. 4A | Book Page 280 | PDF Page 297] -->
<a id="page-280"></a>

- **264.** $[M46]$ "Sự tổng quát hóa sâu rộng" trong bài của các Thuật toán B và C, dựa trên (22), bao hàm nhiều ứng dụng quan trọng; nhưng nó dường như không bao gồm các đại lượng chẳng hạn như
  $$
  \max_{f(x)=1} \Biggl(\sum_{k=1}^n w_k x_k + \sum_{k=1}^{n-1} w_k' x_k x_{k+1}\Biggr) \qquad \text{hoặc} \qquad \max_{f(x)=1} \sum_{j=0}^{n-1} \Biggl(w_j \sum_{k=1}^{n-j} x_k\dots x_{k+j}\Biggr),
  $$
  vốn cũng có thể được tính một cách hiệu quả từ BDD hoặc ZDD cho $f$.
  
  Hãy phát triển một sự tổng quát hóa còn sâu rộng hơn nữa.
- **► 265.** $[21]$ Hãy nghĩ ra một thuật toán tìm nghiệm nhỏ thứ $m$ của $f(x) = 1$ theo thứ tự từ điển của $x_1\dots x_n$, khi biết $m$ và BDD cho một hàm Boole $f$ của $n$ biến. Thuật toán của bạn chỉ nên tốn $O(n B(f) + n^2)$ bước.
- **► 266.** $[20]$ Mọi rừng $F$ có các nút được đánh số $\{1, \dots, n\}$ theo thứ tự trước đều xác định hai họ tập hợp
  $$
  a(F) = \{\text{anc}(1), \dots, \text{anc}(n)\} \quad \text{và} \quad d(F) = \{\text{dec}(1), \dots, \text{dec}(n)\},
  $$
  trong đó $\text{anc}(k)$ và $\text{dec}(k)$ là các tổ tiên và hậu duệ (tính cả chính nó) của nút $k$. Ví dụ, nếu $F$ là

  ![Rừng F trong bài tập 266](../../assets/vol4a/fig_07_1_4_ex266.png)

  thì $a(F) = \bigl\{\{1\}, \{1, 2\}, \{3\}, \{3, 4\}, \{3, 5\}\bigr\}$ và $d(F) = \bigl\{\{1, 2\}, \{2\}, \{3, 4, 5\}, \{4\}, \{5\}\bigr\}$. Ngược lại, $F$ có thể được khôi phục từ $a(F)$ hoặc $d(F)$.
  
  Hãy chứng minh rằng ZDD cho họ $a(F)$ có đúng $n + 2$ nút.
- **267.** $[HM32]$ Tiếp tục bài tập 266, hãy tìm kích thước nhỏ nhất, lớn nhất, và trung bình của ZDD cho họ $d(F)$, khi $F$ chạy khắp tất cả các rừng trên $n$ nút.

> *Chúng tôi không dám kéo dài cuốn sách này thêm nhiều nữa,*
> *kẻo nó vượt quá tỷ lệ cân xứng,*
> *và làm người ta chùn bước vì kích thước của nó.*
> — ÆLFRIC, *Catholic Homilies II* (khoảng năm 1000)

> *Có hàng ngàn người đang chặt vào những cành cây của cái ác*
> *so với chỉ một người đang giáng đòn vào tận gốc rễ.*
> — HENRY D. THOREAU, *Walden; or, Life in the Woods* (1854)
