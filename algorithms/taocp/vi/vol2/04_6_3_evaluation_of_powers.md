<!-- [Vol. 2 | Book Page 461 | PDF Page 473] -->

### 4.6.3. Tính lũy thừa

Trong mục này chúng ta sẽ nghiên cứu bài toán thú vị về việc tính $x^n$ một cách hiệu quả, khi biết $x$ và $n$, trong đó $n$ là một số nguyên dương. Chẳng hạn, giả sử chúng ta cần tính $x^{16}$; ta có thể đơn giản bắt đầu với $x$ và nhân với $x$ mười lăm lần. Thế nhưng ta có thể thu được cùng kết quả đó chỉ với bốn phép nhân, nếu ta lặp đi lặp lại việc lấy bình phương của từng kết quả từng phần, lần lượt tạo ra $x^2$, $x^4$, $x^8$, $x^{16}$.

Cùng ý tưởng đó được áp dụng, một cách tổng quát, cho bất kỳ giá trị nào của $n$, theo cách sau đây: Viết $n$ trong hệ thống số nhị phân (lược bỏ các chữ số không ở bên trái). Sau đó thay mỗi chữ số “$1$” bằng cặp chữ cái $\text{SX}$, thay mỗi chữ số “$0$” bằng chữ cái $\text{S}$, rồi gạch bỏ cặp “$\text{SX}$” hiện đang xuất hiện ở tận cùng bên trái. Kết quả là một quy tắc để tính $x^n$, nếu “$\text{S}$” được hiểu là phép *bình phương*, và nếu “$\text{X}$” được hiểu là phép *nhân với $x$*. Ví dụ, nếu $n = 23$, biểu diễn nhị phân của nó là $10111$; vì vậy ta lập dãy $\text{SX S SX SX SX}$ và loại bỏ $\text{SX}$ dẫn đầu để thu được quy tắc $\text{SSXSXSX}$. Quy tắc này phát biểu rằng chúng ta nên “bình phương, bình phương, nhân với $x$, bình phương, nhân với $x$, bình phương, và nhân với $x$”; nói cách khác, chúng ta nên lần lượt tính $x^2$, $x^4$, $x^5$, $x^{10}$, $x^{11}$, $x^{22}$, $x^{23}$.

Phương pháp nhị phân này dễ dàng được chứng minh bằng cách xét dãy các số mũ trong phép tính: Nếu ta diễn giải lại “$\text{S}$” là phép nhân với $2$ và “$\text{X}$” là phép cộng thêm $1$, và nếu ta bắt đầu với $1$ thay vì $x$, thì quy tắc sẽ dẫn đến việc tính ra $n$ nhờ các tính chất của hệ thống số nhị phân. Phương pháp này khá cổ xưa; nó đã xuất hiện trước năm 200 TCN trong tác phẩm kinh điển Ấn Độ *Chandaḥ-sûtra* của Piṅgala [xem B. Datta và A. N. Singh, *History of Hindu Mathematics* **2** (Lahore: Motilal Banarsi Das, 1935), 76]. Dường như không có tài liệu tham khảo nào khác nhắc đến phương pháp này bên ngoài Ấn Độ trong suốt 1000 năm tiếp theo, nhưng một cuộc thảo luận rõ ràng về cách tính $2^n$ hiệu quả với $n$ tùy ý đã được đưa ra bởi al-Uqlīdisī xứ Damascus vào năm 952 SCN; xem *The Arithmetic of al-Uqlīdisī* của A. S. Saidan (Dordrecht: D. Reidel, 1975), 341–342, nơi các ý tưởng tổng quát được minh họa cho $n = 51$. Xem thêm tác phẩm *Chronology of Ancient Nations* của al-Bīrūnī, do E. Sachau biên tập và dịch (London: 1879), 132–136; công trình tiếng Ả Rập thế kỷ thứ mười một này từng có ảnh hưởng rất lớn.

Phương pháp nhị phân S-và-X để thu được $x^n$ không đòi hỏi bộ nhớ tạm thời nào ngoại trừ cho $x$ và kết quả từng phần hiện tại, vì vậy nó rất thích hợp để tích hợp vào phần cứng của một máy tính nhị phân. Phương pháp này cũng có thể dễ dàng được lập trình; nhưng nó đòi hỏi biểu diễn nhị phân của $n$ phải được quét từ trái sang phải. Các chương trình máy tính nhìn chung thích đi theo chiều ngược lại hơn, bởi vì các phép toán có sẵn là chia cho $2$ và lấy số dư $\bmod 2$ sẽ suy ra biểu diễn nhị phân từ phải sang trái. Do đó thuật toán sau đây, dựa trên việc quét con số từ phải sang trái, thường thuận tiện hơn:

<!-- [Vol. 2 | Book Page 462 | PDF Page 474] -->

![Hình 13. Tính x^n, dựa trên việc quét ký hiệu nhị phân của n từ phải sang trái.](../../assets/vol2/fig_4_6_3_fig13.png)

**Thuật toán A** (*Phương pháp nhị phân từ phải sang trái để tính lũy thừa*). Thuật toán này tính giá trị $x^n$, trong đó $n$ là một số nguyên dương. (Ở đây $x$ thuộc bất kỳ hệ thống đại số nào trong đó một phép nhân có tính kết hợp, với phần tử đơn vị $1$, đã được định nghĩa.)
- **A1.** [Khởi tạo.] Đặt $N \leftarrow n$, $Y \leftarrow 1$, $Z \leftarrow x$.
- **A2.** [Chia đôi $N$.] (Tại thời điểm này, $x^n = Y Z^N$.) Đặt $N \leftarrow \lfloor N/2 \rfloor$, và đồng thời xác định xem trước đó $N$ là chẵn hay lẻ. Nếu $N$ từng là chẵn, nhảy sang bước A5.
- **A3.** [Nhân $Y$ với $Z$.] Đặt $Y \leftarrow Z$ nhân $Y$.
- **A4.** [$N = 0$?] Nếu $N = 0$, thuật toán kết thúc, với $Y$ là kết quả.
- **A5.** [Bình phương $Z$.] Đặt $Z \leftarrow Z$ nhân $Z$, và quay lại bước A2. $\blacksquare$

Để làm ví dụ cho Thuật toán A, hãy xét các bước trong quá trình tính $x^{23}$:
$$\begin{array}{lccc}
& N & Y & Z \\[2pt]
\text{Sau bước A1} & 23 & 1 & x \\
\text{Sau bước A5} & 11 & x & x^2 \\
\text{Sau bước A5} & 5 & x^3 & x^4 \\
\text{Sau bước A5} & 2 & x^7 & x^8 \\
\text{Sau bước A5} & 1 & x^7 & x^{16} \\
\text{Sau bước A4} & 0 & x^{23} & x^{16}
\end{array}$$
Một chương trình `MIX` tương ứng với Thuật toán A xuất hiện trong bài tập 2.

Nhà tính toán vĩ đại al-Kāshī đã phát biểu Thuật toán A vào năm 1427 SCN [*Istoriko-Mat. Issledovaniĭa* **7** (1954), 256–257]. Phương pháp này có liên hệ mật thiết với một thủ tục nhân đã thực sự được các nhà toán học Ai Cập sử dụng từ tận năm 2000 TCN; bởi vì nếu ta đổi bước A3 thành “$Y \leftarrow Y + Z$” và bước A5 thành “$Z \leftarrow Z + Z$”, đồng thời đặt $Y$ bằng không thay vì bằng một ở bước A1, thì thuật toán kết thúc với $Y = nx$. [Xem A. B. Chace, *The Rhind Mathematical Papyrus* (1927); W. W. Struve, *Quellen und Studien zur Geschichte der Mathematik* **A1** (1930).] Đây là một phương pháp thực tế để nhân bằng tay, vì nó chỉ bao gồm các phép toán đơn giản là nhân đôi, chia đôi, và cộng. Nó thường được gọi là “phương pháp nông dân Nga” (*Russian peasant method*) để thực hiện phép nhân, vì những du khách phương Tây đến Nga vào thế kỷ thứ mười chín đã thấy phương pháp này được sử dụng rộng rãi tại đó.

<!-- [Vol. 2 | Book Page 463 | PDF Page 475] -->

Số lượng phép nhân mà Thuật toán A đòi hỏi là
$$\lfloor \lg n \rfloor + \nu(n),$$
trong đó $\nu(n)$ là số lượng chữ số 1 trong biểu diễn nhị phân của $n$. Con số này nhiều hơn một phép nhân so với phương pháp nhị phân từ trái sang phải được đề cập ở đầu mục này, do thực tế là lần thực hiện đầu tiên của bước A3 chỉ đơn giản là một phép nhân với đơn vị $1$.

Do thời gian quản trị nội bộ (*bookkeeping time*) mà thuật toán này đòi hỏi, phương pháp nhị phân thường không quan trọng đối với các giá trị nhỏ của $n$, chẳng hạn $n \le 10$, trừ phi thời gian cho một phép nhân là tương đối lớn. Nếu giá trị của $n$ được biết trước, phương pháp nhị phân từ trái sang phải sẽ được ưa chuộng hơn. Trong một số tình huống, chẳng hạn như phép tính $x^n \bmod u(x)$ đã thảo luận ở Mục 4.6.2, việc nhân với $x$ dễ hơn nhiều so với việc thực hiện một phép nhân tổng quát hoặc bình phương một giá trị, vì vậy các phương pháp nhị phân để tính lũy thừa chủ yếu thích hợp cho các giá trị $n$ khá lớn trong những trường hợp như vậy. Nếu chúng ta muốn tính giá trị đa chính xác đúng của $x^n$, khi $x$ là một số nguyên lớn hơn kích thước từ máy tính, thì các phương pháp nhị phân không giúp ích được nhiều trừ phi $n$ khổng lồ đến mức phải dùng đến các chương trình con nhân tốc độ cao của Mục 4.3.3; và những ứng dụng như thế là rất hiếm. Tương tự, các phương pháp nhị phân thường không thích hợp để nâng một đa thức lên một lũy thừa; xem R. J. Fateman, *SICOMP* **3** (1974), 196–213, để có một cuộc thảo luận về các tài liệu phong phú bàn về việc tính lũy thừa đa thức.

Điểm cốt lõi của những nhận xét này là các phương pháp nhị phân rất hay, nhưng không phải là thuốc tiên chữa bách bệnh. Chúng thích hợp để áp dụng nhất khi thời gian nhân $x^j \cdot x^k$ về cơ bản không phụ thuộc vào $j$ và $k$ (ví dụ, khi ta thực hiện phép nhân dấu phẩy động, hoặc phép nhân theo $\bmod m$); trong những trường hợp như vậy, thời gian chạy được giảm từ cỡ $n$ xuống cỡ $\log n$.

**Ít phép nhân hơn.** Một số tác giả đã công bố các khẳng định (không kèm chứng minh) rằng phương pháp nhị phân thực sự cho số lượng phép nhân *tối thiểu* có thể. Nhưng điều đó không đúng. Phản ví dụ nhỏ nhất là $n = 15$, khi phương pháp nhị phân cần sáu phép nhân, thế nhưng ta có thể tính $y = x^3$ trong hai phép nhân và $x^{15} = y^5$ trong ba phép nhân nữa, đạt được kết quả mong muốn chỉ với năm phép nhân. Bây giờ chúng ta hãy thảo luận một số thủ tục khác để tính $x^n$, với giả thiết rằng $n$ được biết trước. Những thủ tục như vậy rất đáng quan tâm, chẳng hạn, khi một trình biên dịch tối ưu hóa đang sinh mã máy.

*Phương pháp nhân tử* (*factor method*) dựa trên sự phân tích thành nhân tử của $n$. Nếu $n = pq$, trong đó $p$ là ước nguyên tố nhỏ nhất của $n$ và $q > 1$, ta có thể tính $x^n$ bằng cách trước tiên tính $x^p$ rồi sau đó nâng đại lượng này lên lũy thừa bậc $q$. Nếu $n$ là số nguyên tố, ta có thể tính $x^{n-1}$ rồi nhân với $x$. Và tất nhiên, nếu $n = 1$, ta có ngay $x^n$ mà hoàn toàn không cần tính toán gì cả. Việc áp dụng lặp đi lặp lại các quy tắc này cho ta một thủ tục để tính $x^n$, với bất kỳ giá trị cho trước nào của $n$. Ví dụ, nếu muốn tính $x^{55}$, trước hết ta tính $y = x^5 = x^4 x = (x^2)^2 x$; sau đó ta lập $y^{11} = y^{10}y = (y^2)^5 y$. Toàn bộ quá trình mất tám phép nhân, trong khi phương pháp nhị phân sẽ đòi hỏi tới chín phép nhân. Phương pháp nhân tử trung bình tốt hơn phương pháp nhị phân, nhưng có những trường hợp ($n = 33$ là ví dụ nhỏ nhất) mà phương pháp nhị phân lại vượt trội hơn.

<!-- [Vol. 2 | Book Page 464 | PDF Page 476] -->

![Hình 14. “Cây lũy thừa.”](../../assets/vol2/fig_4_6_3_fig14.png)

Phương pháp nhị phân có thể được tổng quát hóa thành *phương pháp cơ số $m$* (*$m$-ary method*) như sau: Giả sử $n = d_0 m^t + d_1 m^{t-1} + \cdots + d_t$, trong đó $0 \le d_j < m$ với $0 \le j \le t$. Phép tính bắt đầu bằng cách lập $x, x^2, x^3, \dots, x^{m-1}$. (Thực ra, chỉ những lũy thừa $x^{d_j}$ nào có $d_j$ xuất hiện trong biểu diễn của $n$ mới cần đến, và nhận xét này thường tiết kiệm được một phần công sức.) Sau đó nâng $x^{d_0}$ lên lũy thừa bậc $m$ và nhân với $x^{d_1}$; ta đã tính được $y_1 = x^{d_0 m + d_1}$. Tiếp theo, nâng $y_1$ lên lũy thừa bậc $m$ và nhân với $x^{d_2}$, thu được $y_2 = x^{d_0 m^2 + d_1 m + d_2}$. Quá trình tiếp tục theo cách này cho đến khi $y_t = x^n$ được tính xong. Bất cứ khi nào $d_j = 0$, tất nhiên không cần phải nhân với $x^{d_j}$. Lưu ý rằng phương pháp này suy biến về phương pháp nhị phân từ trái sang phải đã thảo luận trước đó khi $m = 2$; ngoài ra còn có một phương pháp cơ số $m$ từ phải sang trái ít hiển nhiên hơn, tốn nhiều bộ nhớ hơn nhưng chỉ cần thêm một vài bước (xem bài tập 9). Nếu $m$ là một số nguyên tố nhỏ, phương pháp cơ số $m$ sẽ đặc biệt hiệu quả để tính lũy thừa của một đa thức theo modulo một đa thức khác, khi các hệ số được xử lý theo modulo $m$, nhờ công thức 4.6.2–(5).

Một phương pháp có hệ thống mang lại số lượng phép nhân tối thiểu cho tất cả các giá trị tương đối nhỏ của $n$ (đặc biệt là cho hầu hết các giá trị $n$ xuất hiện trong các ứng dụng thực tế) được chỉ ra trong Hình 14. Để tính $x^n$, hãy tìm $n$ trong cây này; khi đó đường đi từ gốc đến $n$ chỉ ra một dãy các số mũ xuất hiện trong một cách tính hiệu quả của $x^n$. Quy tắc để sinh “cây lũy thừa” (*power tree*) này xuất hiện trong bài tập 5. Các thử nghiệm trên máy tính đã chỉ ra rằng cây lũy thừa cho kết quả tối ưu đối với tất cả các giá trị $n$ được liệt kê trong hình. Thế nhưng đối với các giá trị đủ lớn của $n$, phương pháp cây lũy thừa không phải lúc nào cũng tối ưu; các ví dụ nhỏ nhất là $n = 77$, $154$, $233$. Trường hợp đầu tiên mà cây lũy thừa ưu việt hơn cả phương pháp nhị phân lẫn phương pháp nhân tử là $n = 23$. Trường hợp đầu tiên mà phương pháp nhân tử đánh bại phương pháp cây lũy thừa là $n = 19879 = 103 \cdot 193$; những trường hợp như vậy là khá hiếm. (Đối với $n \le 100{,}000$, phương pháp cây lũy thừa tốt hơn phương pháp nhân tử $88{,}803$ lần; hòa $11{,}191$ lần; và chỉ thua có $6$ lần.)

<!-- [Vol. 2 | Book Page 465 | PDF Page 477] -->

![Hình 15. Một cây cực tiểu hóa số lượng phép nhân, với n <= 100.](../../assets/vol2/fig_4_6_3_fig15.png)

**Dây chuyền cộng (Addition chains).** Cách tiết kiệm nhất để tính $x^n$ bằng phép nhân là một bài toán toán học có lịch sử thú vị. Bây giờ chúng ta sẽ khảo sát nó một cách chi tiết, không chỉ bởi vì tự thân nó đã mang tính cổ điển và hấp dẫn, mà còn bởi vì nó là một ví dụ tuyệt vời về những câu hỏi lý thuyết nảy sinh trong việc nghiên cứu các phương pháp tính toán tối ưu.

Mặc dù chúng ta đang quan tâm đến phép nhân các lũy thừa của $x$, bài toán có thể dễ dàng được quy về phép cộng, vì các số mũ có tính cộng tính. Điều này dẫn chúng ta đến cách phát biểu trừu tượng sau đây: Một *dây chuyền cộng cho $n$* là một dãy các số nguyên
$$1 = a_0,\quad a_1,\quad a_2,\quad \dots,\quad a_r = n \tag{1}$$
với tính chất là
$$a_i = a_j + a_k, \qquad \text{với } k \le j < i \text{ nào đó,} \tag{2}$$
với mọi $i = 1, 2, \dots, r$. Một cách để nhìn nhận định nghĩa này là xét một máy tính đơn giản có một thanh ghi tích lũy (*accumulator*) và có khả năng thực hiện ba phép toán `LDA`, `STA`, và `ADD`; máy bắt đầu với số $1$ trong thanh ghi tích lũy của nó, và tiến hành tính số $n$ bằng cách cộng các kết quả trước đó lại với nhau. Lưu ý rằng $a_1$ phải bằng $2$, và $a_2$ hoặc bằng $2$, $3$, hoặc bằng $4$.

Độ dài ngắn nhất, $r$, mà tồn tại một dây chuyền cộng cho $n$ được ký hiệu bởi $l(n)$. Mục tiêu của chúng ta trong phần còn lại của mục này là khám phá nhiều nhất có thể về hàm $l(n)$ này. Các giá trị của $l(n)$ đối với $n$ nhỏ được hiển thị dưới dạng cây trong Hình 15, cho thấy cách tính $x^n$ với ít phép nhân nhất có thể cho mọi $n \le 100$.

Bài toán xác định $l(n)$ dường như được đặt ra lần đầu tiên bởi H. Dellac vào năm 1894, và một lời giải một phần của E. de Jonquières đã đề cập đến phương pháp nhân tử

<!-- [Vol. 2 | Book Page 466 | PDF Page 478] -->

[xem *L’Intermédiaire des Mathématiciens* **1** (1894), 20, 162–164]. Trong lời giải của mình, de Jonquières đã liệt kê những gì ông cảm thấy là các giá trị của $l(p)$ cho tất cả các số nguyên tố $p < 200$, nhưng các mục trong bảng của ông ứng với $p = 107$, $149$, $163$, $179$ đã bị cao hơn thực tế một đơn vị.

Phương pháp nhân tử cho ta biết ngay lập tức rằng
$$l(mn) \le l(m) + l(n), \tag{3}$$
bởi vì ta có thể lấy các dây chuyền $1, a_1, \dots, a_r = m$ và $1, b_1, \dots, b_s = n$ rồi lập dây chuyền $1, a_1, \dots, a_r, a_r b_1, \dots, a_r b_s = mn$.

Ta cũng có thể diễn đạt lại phương pháp cơ số $m$ sang thuật ngữ dây chuyền cộng. Xét trường hợp $m = 2^k$, và viết $n = d_0 m^t + d_1 m^{t-1} + \cdots + d_t$ trong hệ thống số cơ số $m$; dây chuyền cộng tương ứng có dạng
$$\begin{aligned}
&1, 2, 3, \dots, m - 2, m - 1, \\
&\qquad 2d_0, 4d_0, \dots, md_0, md_0 + d_1, \\
&\qquad\qquad 2(md_0 + d_1), 4(md_0 + d_1), \dots, m(md_0 + d_1), m^2 d_0 + md_1 + d_2, \\
&\qquad\qquad\qquad \dots,\qquad\qquad m^t d_0 + m^{t-1}d_1 + \cdots + d_t.
\end{aligned} \tag{4}$$
Độ dài của dây chuyền này là $m - 2 + (k + 1)t$; và nó thường có thể được rút ngắn bằng cách xóa bỏ một số phần tử của hàng đầu tiên không xuất hiện trong số các hệ số $d_j$, cộng với các phần tử trong số $2d_0, 4d_0, \dots$ vốn đã xuất hiện ở hàng đầu tiên. Bất cứ khi nào chữ số $d_j$ bằng không, bước ở tận cùng bên phải của dòng tương ứng tất nhiên có thể được lược bỏ. Hơn nữa, như E. G. Thurber đã nhận xét [*Duke Math. J.* **40** (1973), 907–913], ta có thể bỏ qua tất cả các số chẵn (ngoại trừ $2$) ở hàng đầu tiên, nếu ta đưa các giá trị có dạng $d_j / 2^e$ vào phép tính sớm hơn $e$ bước.

Trường hợp đơn giản nhất của phương pháp cơ số $m$ là phương pháp nhị phân ($m = 2$), khi lược đồ tổng quát (4) rút gọn thành quy tắc “$\text{S}$” và “$\text{X}$” được đề cập ở đầu mục này: Dây chuyền cộng nhị phân cho $2n$ là dây chuyền nhị phân cho $n$ theo sau bởi $2n$; đối với $2n + 1$ thì đó là dây chuyền nhị phân cho $2n$ theo sau bởi $2n + 1$. Từ phương pháp nhị phân ta kết luận rằng
$$l(2^{e_0} + 2^{e_1} + \cdots + 2^{e_t}) \le e_0 + t, \qquad \text{nếu } e_0 > e_1 > \cdots > e_t \ge 0. \tag{5}$$
Bây giờ chúng ta hãy định nghĩa hai hàm phụ trợ để thuận tiện cho cuộc thảo luận tiếp theo:
$$\begin{aligned}
\lambda(n) &= \lfloor \lg n \rfloor; \tag{6} \\
\nu(n) &= \text{số chữ số 1 trong biểu diễn nhị phân của } n. \tag{7}
\end{aligned}$$
Như vậy $\lambda(17) = 4$, $\nu(17) = 2$; các hàm này có thể được định nghĩa bằng các hệ thức truy hồi
$$\begin{aligned}
\lambda(1) &= 0, \qquad \lambda(2n) = \lambda(2n + 1) = \lambda(n) + 1; \tag{8} \\
\nu(1) &= 1, \qquad \nu(2n) = \nu(n), \qquad \nu(2n + 1) = \nu(n) + 1. \tag{9}
\end{aligned}$$
Biểu diễn theo các hàm này, dây chuyền cộng nhị phân cho $n$ đòi hỏi đúng $\lambda(n) + \nu(n) - 1$ bước, và (5) trở thành
$$l(n) \le \lambda(n) + \nu(n) - 1. \tag{10}$$

<!-- [Vol. 2 | Book Page 467 | PDF Page 479] -->

**Các lớp dây chuyền đặc biệt.** Không mất tính tổng quát, ta có thể giả sử rằng một dây chuyền cộng là *tăng dần*,
$$1 = a_0 < a_1 < a_2 < \cdots < a_r = n. \tag{11}$$
Bởi vì nếu có hai số $a$ bất kỳ bằng nhau, một trong hai số đó có thể được lược bỏ; và ta cũng có thể sắp xếp lại dãy (1) theo thứ tự tăng dần đồng thời loại bỏ các số hạng $> n$ mà không làm hỏng tính chất dây chuyền cộng (2). *Từ giờ trở đi chúng ta sẽ chỉ xét các dây chuyền tăng dần*, mà không nhắc lại một cách tường minh giả thiết này nữa.

Tại thời điểm này, rất thuận tiện để định nghĩa một vài thuật ngữ đặc biệt liên quan đến dây chuyền cộng. Theo định nghĩa, với $1 \le i \le r$, ta có
$$a_i = a_j + a_k \tag{12}$$
với $j$ và $k$ nào đó, $0 \le k \le j < i$. Nếu hệ thức này nghiệm đúng với nhiều hơn một cặp $(j, k)$, ta chọn $j$ lớn nhất có thể. Ta hãy nói rằng bước $i$ của (11) là một *bước nhân đôi* (*doubling*), nếu $j = k = i - 1$; khi đó $a_i$ có giá trị lớn nhất có thể là $2a_{i-1}$ nối tiếp sau dây chuyền tăng dần $1, a_1, \dots, a_{i-1}$. Nếu $j$ (nhưng không nhất thiết cả $k$) bằng $i - 1$, ta hãy nói rằng bước $i$ là một *bước sao* (*star step*). Tầm quan trọng của các bước sao được giải thích bên dưới. Cuối cùng, ta hãy nói rằng bước $i$ là một *bước nhỏ* (*small step*) nếu $\lambda(a_i) = \lambda(a_{i-1})$. Vì $a_{i-1} < a_i \le 2a_{i-1}$, đại lượng $\lambda(a_i)$ luôn bằng hoặc $\lambda(a_{i-1})$ hoặc $\lambda(a_{i-1}) + 1$; từ đó suy ra rằng, trong bất kỳ dây chuyền (11) nào, *độ dài $r$ bằng $\lambda(n)$ cộng với số lượng các bước nhỏ*.

Có một số mối quan hệ sơ cấp nghiệm đúng giữa các loại bước này: Bước $1$ luôn luôn là một bước nhân đôi. Một bước nhân đôi hiển nhiên là một bước sao, nhưng không bao giờ là một bước nhỏ. Tiếp theo sau một bước nhân đôi bắt buộc phải là một bước sao. Hơn nữa nếu bước $i$ *không* phải là một bước nhỏ, thì bước $i + 1$ hoặc là một bước nhỏ hoặc là một bước sao, hoặc là cả hai; nói cách khác, nếu bước $i + 1$ vừa không nhỏ vừa không sao, thì bước $i$ chắc chắn phải là bước nhỏ.

Một *dây chuyền sao* (*star chain*) là một dây chuyền cộng chỉ bao gồm các bước sao. Điều này có nghĩa là mỗi số hạng $a_i$ là tổng của $a_{i-1}$ và một số hạng $a_k$ trước đó; chiếc “máy tính” đơn giản được thảo luận ở trên sau công thức (2) chỉ sử dụng hai phép toán `STA` và `ADD` (không dùng `LDA`) trong một dây chuyền sao, vì mỗi số hạng mới của dãy đều tận dụng kết quả liền trước nằm trong thanh ghi tích lũy. Hầu hết các dây chuyền cộng mà chúng ta đã thảo luận cho đến nay đều là dây chuyền sao. Độ dài tối thiểu của một dây chuyền sao cho $n$ được ký hiệu bởi $l^*(n)$; rõ ràng
$$l(n) \le l^*(n). \tag{13}$$
Bây giờ chúng ta đã sẵn sàng suy ra một số sự kiện không tầm thường về dây chuyền cộng. Trước hết ta có thể chỉ ra rằng phải có khá nhiều bước nhân đôi nếu $r$ không cách xa $\lambda(n)$.

**Định lý A.** *Nếu dây chuyền cộng (11) bao gồm $d$ bước nhân đôi và $f = r - d$ bước không nhân đôi, thì*
$$n \le 2^{d-1}F_{f+3}. \tag{14}$$

*Chứng minh.* Bằng quy nạp theo $r = d + f$, ta thấy rằng (14) chắc chắn đúng khi $r = 1$. Khi $r > 1$, có ba trường hợp: Nếu bước $r$ là một bước nhân đôi, thì $\frac{1}{2}n = a_{r-1} \le 2^{d-2}F_{f+3}$; do đó suy ra (14). Nếu cả hai bước $r$ và $r - 1$ đều là bước không nhân đôi, thì $a_{r-1} \le 2^{d-1}F_{f+2}$ và $a_{r-2} \le 2^{d-1}F_{f+1}$; do đó $n = a_r \le$

<!-- [Vol. 2 | Book Page 468 | PDF Page 480] -->

$a_{r-1} + a_{r-2} \le 2^{d-1}(F_{f+2} + F_{f+1}) = 2^{d-1}F_{f+3}$ theo định nghĩa của dãy Fibonacci. Cuối cùng, nếu bước $r$ là một bước không nhân đôi nhưng bước $r - 1$ là một bước nhân đôi, thì $a_{r-2} \le 2^{d-2}F_{f+2}$ và $n = a_r \le a_{r-1} + a_{r-2} = 3a_{r-2}$. Bây giờ $2F_{f+3} - 3F_{f+2} = F_{f+1} - F_f \ge 0$; suy ra $n \le 2^{d-1}F_{f+3}$ trong mọi trường hợp. $\blacksquare$

Phương pháp chứng minh mà chúng ta vừa sử dụng cho thấy bất đẳng thức (14) là “tốt nhất có thể” dưới các giả thiết đã nêu; dây chuyền cộng
$$1,\, 2,\, \dots,\, 2^{d-1},\, 2^{d-1}F_3,\, 2^{d-1}F_4,\, \dots,\, 2^{d-1}F_{f+3} \tag{15}$$
có đúng $d$ bước nhân đôi và $f$ bước không nhân đôi.

**Hệ quả.** *Nếu dây chuyền cộng (11) bao gồm $f$ bước không nhân đôi và $s$ bước nhỏ, thì*
$$s \le f \le 3.271s. \tag{16}$$

*Chứng minh.* Hiển nhiên $s \le f$. Ta có $2^{\lambda(n)} \le n \le 2^{d-1}F_{f+3} \le 2^d \phi^f = 2^{\lambda(n)+s}(\phi/2)^f$, vì $d + f = \lambda(n) + s$, và vì $F_{f+3} \le 2\phi^f$ khi $f \ge 0$. Suy ra $0 \le s\ln 2 + f\ln(\phi/2)$, và (16) được suy ra từ sự kiện $\ln 2/\ln(2/\phi) \approx 3.2706$. $\blacksquare$

**Giá trị của $l(n)$ đối với các số $n$ đặc biệt.** Dễ dàng chứng minh bằng quy nạp rằng $a_i \le 2^i$, và do đó $\lg n \le r$ trong bất kỳ dây chuyền cộng (11) nào. Suy ra
$$l(n) \ge \lceil \lg n \rceil. \tag{17}$$
Cận dưới này, kết hợp với cận trên (10) được cho bởi phương pháp nhị phân, mang lại cho ta các giá trị
$$\begin{aligned}
l(2^A) &= A; \tag{18} \\
l(2^A + 2^B) &= A + 1, \qquad \text{nếu } A > B. \tag{19}
\end{aligned}$$
Nói cách khác, phương pháp nhị phân là tối ưu khi $\nu(n) \le 2$. Với một chút tính toán sâu hơn, ta có thể mở rộng các công thức này cho trường hợp $\nu(n) = 3$:

**Định lý B.** $l(2^A + 2^B + 2^C) = A + 2$, *nếu* $A > B > C$. $\tag{20}$

*Chứng minh.* Trên thực tế, ta có thể chứng minh một kết quả mạnh hơn sẽ hữu ích cho chúng ta ở phần sau của mục này: *Mọi dây chuyền cộng có đúng một bước nhỏ đều thuộc một trong sáu kiểu sau đây* (trong đó tất cả các bước được biểu thị bởi “$\dots$” đều đại diện cho các bước nhân đôi):
- **Kiểu 1.** $1, \dots, 2^A, 2^A + 2^B, \dots, 2^{A+C} + 2^{B+C}$; $A > B \ge 0$, $C \ge 0$.
- **Kiểu 2.** $1, \dots, 2^A, 2^A + 2^B, 2^{A+1} + 2^B, \dots, 2^{A+C+1} + 2^{B+C}$; $A > B \ge 0$, $C \ge 0$.
- **Kiểu 3.** $1, \dots, 2^A, 2^A + 2^{A-1}, 2^{A+1} + 2^{A-1}, 2^{A+2}, \dots, 2^{A+C}$; $A > 0$, $C \ge 2$.
- **Kiểu 4.** $1, \dots, 2^A, 2^A + 2^{A-1}, 2^{A+1} + 2^A, 2^{A+2}, \dots, 2^{A+C}$; $A > 0$, $C \ge 2$.
- **Kiểu 5.** $1, \dots, 2^A, 2^A + 2^{A-1}, \dots, 2^{A+C} + 2^{A+C-1}, 2^{A+C+1} + 2^{A+C-2}, \dots, 2^{A+C+D+1} + 2^{A+C+D-2}$; $A > 0$, $C > 0$, $D \ge 0$.
- **Kiểu 6.** $1, \dots, 2^A, 2^A + 2^B, 2^{A+1}, \dots, 2^{A+C}$; $A > B \ge 0$, $C \ge 1$.

<!-- [Vol. 2 | Book Page 469 | PDF Page 481] -->

Một phép tính tay trực tiếp cho thấy sáu kiểu này đã vét cạn mọi khả năng. Theo hệ quả của Định lý A, có nhiều nhất ba bước không nhân đôi khi có một bước nhỏ; số lượng tối đa này chỉ xảy ra trong các dãy thuộc Kiểu 3. Tất cả các dây chuyền ở trên đều là dây chuyền sao, ngoại trừ Kiểu 6 khi $B < A - 1$.

Định lý bây giờ được suy ra từ nhận xét rằng
$$l(2^A + 2^B + 2^C) \le A + 2;$$
và $l(2^A + 2^B + 2^C)$ phải lớn hơn $A + 1$, vì không có kiểu nào trong sáu kiểu khả dĩ có $\nu(n) > 2$. $\blacksquare$

(E. de Jonquières đã phát biểu không kèm chứng minh vào năm 1894 rằng $l(n) \ge \lambda(n) + 2$ khi $\nu(n) > 2$. Phép chứng minh được công bố đầu tiên của Định lý B là của A. A. Gioia, M. V. Subbarao, và M. Sugunamma trong *Duke Math. J.* **29** (1962), 481–487.)

Việc tính $l(2^A + 2^B + 2^C + 2^D)$, khi $A > B > C > D$, phức tạp hơn. Theo phương pháp nhị phân, nó nhiều nhất là $A + 3$, và theo chứng minh của Định lý B, nó ít nhất là $A + 2$. Giá trị $A + 2$ hoàn toàn có thể xảy ra, vì ta biết rằng phương pháp nhị phân không tối ưu khi $n = 15$ hoặc $n = 23$. Hành vi đầy đủ khi $\nu(n) = 4$ có thể được xác định, như chúng ta sẽ thấy ngay bây giờ.

**Định lý C.** *Nếu $\nu(n) \ge 4$ thì $l(n) \ge \lambda(n) + 3$, ngoại trừ trong các tình huống sau đây khi $A > B > C > D$ và $l(2^A + 2^B + 2^C + 2^D)$ bằng $A + 2$:*
- **Trường hợp 1.** $A - B = C - D$. (Ví dụ: $n = 15$.)
- **Trường hợp 2.** $A - B = C - D + 1$. (Ví dụ: $n = 23$.)
- **Trường hợp 3.** $A - B = 3$, $C - D = 1$. (Ví dụ: $n = 39$.)
- **Trường hợp 4.** $A - B = 5$, $B - C = C - D = 1$. (Ví dụ: $n = 135$.)

*Chứng minh.* Khi $l(n) = \lambda(n) + 2$, có một dây chuyền cộng cho $n$ chỉ có đúng hai bước nhỏ; một dây chuyền cộng như vậy bắt đầu như một trong sáu kiểu trong chứng minh của Định lý B, theo sau bởi một bước nhỏ, rồi theo sau bởi một dãy các bước không nhỏ. Ta hãy nói rằng $n$ là “đặc biệt” nếu $n = 2^A + 2^B + 2^C + 2^D$ ứng với một trong bốn trường hợp được liệt kê trong định lý. Ta có thể thu được các dây chuyền cộng có dạng yêu cầu cho mỗi số $n$ đặc biệt, như được chỉ ra trong bài tập 13; do đó việc còn lại của chúng ta là chứng minh rằng không có dây chuyền nào với đúng hai bước nhỏ lại chứa bất kỳ phần tử nào có $\nu(a_i) \ge 4$ ngoại trừ khi $a_i$ là đặc biệt.

Gọi một “dây chuyền phản ví dụ” là một dây chuyền cộng có hai bước nhỏ sao cho $\nu(a_r) \ge 4$, nhưng $a_r$ không phải là đặc biệt. Nếu các dây chuyền phản ví dụ tồn tại, giả sử $1 = a_0 < a_1 < \cdots < a_r = n$ là một dây chuyền phản ví dụ có độ dài ngắn nhất có thể. Khi đó bước $r$ không phải là một bước nhỏ, vì không có kiểu nào trong sáu kiểu ở chứng minh của Định lý B có thể được nối tiếp bởi một bước nhỏ với $\nu(n) \ge 4$ ngoại trừ khi $n$ là đặc biệt. Hơn nữa, bước $r$ không phải là một bước nhân đôi, bằng không $a_0, \dots, a_{r-1}$ sẽ là một dây chuyền phản ví dụ ngắn hơn; và bước $r$ là một bước sao, bằng không $a_0, \dots, a_{r-2}, a_r$ sẽ là một dây chuyền phản ví dụ ngắn hơn. Như vậy
$$a_r = a_{r-1} + a_{r-k}, \qquad k \ge 2; \qquad \text{và }\, \lambda(a_r) = \lambda(a_{r-1}) + 1. \tag{21}$$

<!-- [Vol. 2 | Book Page 470 | PDF Page 482] -->

Gọi $c$ là số lần nhớ xảy ra khi $a_{r-1}$ được cộng với $a_{r-k}$ trong hệ thống số nhị phân bằng Thuật toán 4.3.1A. Sử dụng hệ thức cơ bản
$$\nu(a_r) = \nu(a_{r-1}) + \nu(a_{r-k}) - c, \tag{22}$$
ta có thể chứng minh rằng *bước $r - 1$ không phải là một bước nhỏ* (xem bài tập 14).

Đặt $m = \lambda(a_{r-1})$. Vì cả $r$ lẫn $r - 1$ đều không phải là bước nhỏ, nên $c \ge 2$; và $c = 2$ chỉ có thể xảy ra khi $a_{r-1} \ge 2^m + 2^{m-1}$.

Bây giờ chúng ta hãy giả sử rằng $r - 1$ không phải là một bước sao. Khi đó $r - 2$ là một bước nhỏ, và $a_0, \dots, a_{r-3}, a_{r-1}$ là một dây chuyền chỉ có một bước nhỏ; suy ra $\nu(a_{r-1}) \le 2$ và $\nu(a_{r-2}) \le 4$. Hệ thức (22) lúc này chỉ có thể nghiệm đúng nếu $\nu(a_r) = 4$, $\nu(a_{r-1}) = 2$, $k = 2$, $c = 2$, $\nu(a_{r-2}) = 4$. Từ $c = 2$ ta kết luận rằng $a_{r-1} = 2^m + 2^{m-1}$; do đó $a_0, a_1, \dots, a_{r-3} = 2^{m-1} + 2^{m-2}$ là một dây chuyền cộng chỉ có một bước nhỏ, và nó phải thuộc Kiểu 1, nên $a_r$ thuộc Trường hợp 3. Như vậy *$r - 1$ là một bước sao*.

Bây giờ giả sử rằng $a_{r-1} = 2^t a_{r-k}$ với một $t$ nào đó. Nếu $\nu(a_{r-1}) \le 3$, thì theo (22), $c = 2$, $k = 2$, và ta thấy rằng $a_r$ phải thuộc Trường hợp 3. Mặt khác, nếu $\nu(a_{r-1}) = 4$ thì $a_{r-1}$ là đặc biệt, và bằng cách xét từng trường hợp ta dễ thấy rằng $a_r$ cũng thuộc một trong bốn trường hợp đó. (Trường hợp 4 phát sinh, chẳng hạn, khi $a_{r-1} = 90$, $a_{r-k} = 45$; hoặc $a_{r-1} = 120$, $a_{r-k} = 15$.) Do đó ta có thể kết luận rằng $a_{r-1} \ne 2^t a_{r-k}$ với bất kỳ $t$ nào.

Chúng ta đã chứng minh được rằng $a_{r-1} = a_{r-2} + a_{r-q}$ với một $q \ge 2$ nào đó. Nếu $k = 2$, thì $q > 2$, và $a_0, a_1, \dots, a_{r-2}, 2a_{r-2}, 2a_{r-2} + a_{r-q} = a_r$ là một dãy phản ví dụ trong đó $k > 2$; vì vậy ta có thể giả sử rằng $k > 2$.

Bây giờ chúng ta hãy giả sử rằng $\lambda(a_{r-k}) = m - 1$; trường hợp $\lambda(a_{r-k}) < m - 1$ có thể bị loại trừ bằng các lập luận tương tự, như được chỉ ra trong bài tập 14. Nếu $k = 4$, cả $r - 2$ và $r - 3$ đều là các bước nhỏ; suy ra $a_{r-4} = 2^{m-1}$, và (22) là bất khả thi. Do đó $k = 3$; bước $r - 2$ là bước nhỏ, $\nu(a_{r-3}) = 2$, $c = 2$, $a_{r-1} \ge 2^m + 2^{m-1}$, và $\nu(a_{r-1}) = 4$. Phải có ít nhất hai lần nhớ khi $a_{r-2}$ được cộng với $a_{r-1} - a_{r-2}$; suy ra $\nu(a_{r-2}) = 4$, và $a_{r-2}$ (vì là đặc biệt và $\ge \frac{1}{2}a_{r-1}$) có dạng $2^{m-1} + 2^{m-2} + 2^{d+1} + 2^d$ với một $d$ nào đó. Bây giờ $a_{r-1}$ hoặc là $2^m + 2^{m+1} + 2^{d+1} + 2^d$ hoặc là $2^m + 2^{m-1} + 2^{d+2} + 2^{d+1}$, và trong cả hai trường hợp $a_{r-3}$ đều phải bằng $2^{m-1} + 2^{m-2}$, nên $a_r$ thuộc Trường hợp 3. $\blacksquare$

E. G. Thurber [*Pacific J. Math.* **49** (1973), 229–242] đã mở rộng Định lý C để chỉ ra rằng $l(n) \ge \lambda(n) + 4$ khi $\nu(n) > 8$. Có vẻ hợp lý khi phỏng đoán rằng $l(n) \ge \lambda(n) + \lg \nu(n)$ trong trường hợp tổng quát, vì A. Schönhage đã tiến rất gần đến việc chứng minh điều này (xem bài tập 28).

**\*Các giá trị tiệm cận.** Định lý C cho thấy có lẽ khá khó để thu được các giá trị chính xác của $l(n)$ đối với $n$ lớn, khi $\nu(n) > 4$; tuy nhiên, ta có thể xác định hành vi xấp xỉ ở giới hạn khi $n \to \infty$.

**Định lý D** (A. Brauer, *Bull. Amer. Math. Soc.* **45** (1939), 736–739).
$$\lim_{n\to\infty} l^*(n)/\lambda(n) = \lim_{n\to\infty} l(n)/\lambda(n) = 1. \tag{23}$$

*Chứng minh.* Dây chuyền cộng (4) cho phương pháp cơ số $2^k$ là một dây chuyền sao nếu ta xóa bỏ lần xuất hiện thứ hai của bất kỳ phần tử nào xuất hiện hai lần trong dây chuyền; bởi vì nếu $a_i$
<!-- [Vol. 2 | Book Page 471 | PDF Page 483] -->
là phần tử đầu tiên trong số $2d_0$, $4d_0$, $\dots$ của dòng thứ hai không có mặt ở dòng đầu tiên, ta có $a_i \le 2(m - 1)$; suy ra $a_i = (m - 1) + a_j$ với một $a_j$ nào đó ở dòng đầu tiên. Bằng cách tính tổng độ dài của dây chuyền, ta có
$$\lambda(n) \le l(n) \le l^*(n) < (1 + 1/k)\lg n + 2^k \tag{24}$$
với mọi $k \ge 1$. Định lý được suy ra nếu ta chọn, chẳng hạn, $k = \lfloor \frac{1}{2}\lg \lambda(n) \rfloor$. $\blacksquare$

Nếu ta đặt $k = \lambda\lambda(n) - 2\lambda\lambda\lambda(n)$ trong (24) đối với $n$ lớn, trong đó $\lambda\lambda(n)$ ký hiệu $\lambda(\lambda(n))$, ta thu được cận tiệm cận mạnh hơn
$$l(n) \le l^*(n) \le \lambda(n) + \lambda(n)/\lambda\lambda(n) + O\bigl(\lambda(n)\lambda\lambda\lambda(n)/\lambda\lambda(n)^2\bigr). \tag{25}$$
Số hạng thứ hai $\lambda(n)/\lambda\lambda(n)$ về bản chất là kết quả tốt nhất có thể thu được từ (24). Một phân tích sâu sắc hơn nhiều về các cận dưới có thể được thực hiện, nhằm chỉ ra rằng số hạng $\lambda(n)/\lambda\lambda(n)$ này trên thực tế là thiết yếu trong (25). Để thấy tại sao lại như vậy, chúng ta hãy xét sự kiện sau đây:

**Định lý E** (Paul Erdős, *Acta Arithmetica* **6** (1960), 77–81). *Giả sử $\epsilon$ là một số thực dương. Số lượng các dây chuyền cộng* (11) *sao cho*
$$\lambda(n) = m, \qquad r \le m + (1 - \epsilon)m/\lambda(m) \tag{26}$$
*là nhỏ hơn $\alpha^m$, với một $\alpha < 2$ nào đó, đối với mọi $m$ đủ lớn.* (Nói cách khác, số lượng các dây chuyền cộng ngắn đến mức thỏa mãn (26) là nhỏ hơn đáng kể so với số lượng các giá trị của $n$ sao cho $\lambda(n) = m$, khi $m$ lớn.)

*Chứng minh.* Chúng ta muốn ước lượng số lượng các dây chuyền cộng khả dĩ, và vì mục đích này, mục tiêu đầu tiên của chúng ta là tìm một cải tiến của Định lý A cho phép ta xử lý thỏa đáng hơn các bước không nhân đôi.

**Bổ đề P.** *Giả sử $\delta < \sqrt{2} - 1$ là một số thực dương cố định. Gọi bước $i$ của một dây chuyền cộng là một "bước cực nhỏ" ("ministep") nếu nó không phải là bước nhân đôi và nếu $a_i < a_j(1 + \delta)^{i - j}$ với một $j$ nào đó, trong đó $0 \le j < i$. Nếu dây chuyền cộng chứa $s$ bước nhỏ và $t$ bước cực nhỏ, thì*
$$t \le s/(1 - \theta), \qquad \text{trong đó } (1 + \delta)^2 = 2^\theta. \tag{27}$$

*Chứng minh.* Với mỗi bước cực nhỏ $i_k$, $1 \le k \le t$, ta có $a_{i_k} < a_{j_k}(1 + \delta)^{i_k - j_k}$ với một $j_k < i_k$ nào đó. Gọi $I_1$, $\dots$, $I_t$ là các nửa khoảng $(j_1 \mathinner{.\,.} i_1]$, $\dots$, $(j_t \mathinner{.\,.} i_t]$, trong đó ký hiệu $(j \mathinner{.\,.} i]$ đại diện cho tập hợp tất cả các số nguyên $k$ sao cho $j < k \le i$. Ta có thể (xem bài tập 17) tìm được các nửa khoảng không chồng lấp $J_1$, $\dots$, $J_h = (j'_1 \mathinner{.\,.} i'_1]$, $\dots$, $(j'_h \mathinner{.\,.} i'_h]$ sao cho
$$\begin{aligned}
I_1 \cup \dots \cup I_t &= J_1 \cup \dots \cup J_h, \\
a_{i'_k} &< a_{j'_k}(1 + \delta)^{2(i'_k - j'_k)}, \qquad \text{với } 1 \le k \le h.
\end{aligned} \tag{28}$$
Bây giờ đối với tất cả các bước $i$ nằm ngoài các nửa khoảng $J_1$, $\dots$, $J_h$, ta có $a_i \le 2a_{i-1}$; do đó nếu ta đặt
$$q = (i'_1 - j'_1) + \dots + (i'_h - j'_h),$$
ta có $2^{\lambda(n)} \le n \le 2^{r - q}(1 + \delta)^{2q} = 2^{\lambda(n) + s - (1 - \theta)q} \le 2^{\lambda(n) + s - (1 - \theta)t}$. $\blacksquare$

<!-- [Vol. 2 | Book Page 472 | PDF Page 484] -->
Quay trở lại chứng minh của Định lý E, chúng ta hãy chọn $\delta = 2^{\epsilon/4} - 1$, và chia $r$ bước của mỗi dây chuyền cộng thành ba lớp:
$$t \text{ bước cực nhỏ}, \qquad u \text{ bước nhân đôi}, \qquad v \text{ bước khác}, \qquad t + u + v = r. \tag{29}$$
Đếm theo một cách khác, ta có $s$ bước nhỏ, trong đó $s + m = r$. Theo giả thiết, Định lý A, và Bổ đề P, ta thu được các hệ thức
$$s \le (1 - \epsilon)m/\lambda(m), \qquad t + v \le 3.271s, \qquad t \le s/(1 - \epsilon/2). \tag{30}$$
Với $s$, $t$, $u$, $v$ cho trước thỏa mãn các điều kiện này, có
$$\binom{r}{t, u, v} = \binom{r}{t + v}\binom{t + v}{v} \tag{31}$$
cách để phân bổ các bước vào các lớp đã chỉ định. Với một sự phân phối các bước như vậy, chúng ta hãy xét xem các bước không phải bước cực nhỏ có thể được chọn như thế nào: Nếu bước $i$ là một trong các bước "khác" ở (29), $a_i \ge (1 + \delta)a_{i-1}$, nên $a_i = a_j + a_k$, trong đó $\delta a_{i-1} \le a_k \le a_j \le a_{i-1}$. Ngoài ra $a_j \le a_i/(1 + \delta)^{i - j} \le 2a_{i-1}/(1 + \delta)^{i - j}$, suy ra $\delta \le 2/(1 + \delta)^{i - j}$. Điều này cho nhiều nhất là $\beta$ lựa chọn cho $j$, trong đó $\beta$ là một hằng số chỉ phụ thuộc vào $\delta$. Cũng có nhiều nhất là $\beta$ lựa chọn cho $k$, vì vậy số cách để gán $j$ và $k$ cho tất cả các bước thuộc lớp "bước khác" nhiều nhất là
$$\beta^{2v}. \tag{32}$$

Cuối cùng, một khi "$j$" và "$k$" đã được chọn cho từng bước không phải bước cực nhỏ, có ít hơn
$$\binom{r^2}{t} \tag{33}$$
cách để chọn $j$ và $k$ cho các bước cực nhỏ: Ta chọn $t$ cặp chỉ số phân biệt $(j_1, k_1)$, $\dots$, $(j_t, k_t)$ trong phạm vi $0 \le k_h \le j_h < r$, theo ít hơn (33) cách. Sau đó, ứng với mỗi bước cực nhỏ $i$, lần lượt theo thứ tự, ta sử dụng một cặp chỉ số $(j_h, k_h)$ sao cho
- a) $j_h < i$;
- b) $a_{j_h} + a_{k_h}$ là nhỏ nhất có thể trong số các cặp chưa được sử dụng cho các bước cực nhỏ $i$ nhỏ hơn;
- c) $a_i = a_{j_h} + a_{k_h}$ thỏa mãn định nghĩa của bước cực nhỏ.

Nếu không tồn tại cặp $(j_h, k_h)$ nào như vậy, ta không thu được dây chuyền cộng nào; mặt khác, bất kỳ dây chuyền cộng nào có các bước cực nhỏ ở những vị trí đã chỉ định đều phải được chọn theo một trong những cách này, nên (33) là một cận trên cho số khả năng.

Như vậy tổng số dây chuyền cộng khả dĩ thỏa mãn (26) bị chặn bởi (31) nhân với (32) nhân với (33), lấy tổng trên tất cả các giá trị $s$, $t$, $u$, và $v$ có liên quan. Phép chứng minh của Định lý E bây giờ có thể được hoàn tất bằng một ước lượng khá tiêu chuẩn cho các hàm này (bài tập 18). $\blacksquare$

**Hệ quả.** *Giá trị của $l(n)$ tiệm cận với $\lambda(n) + \lambda(n)/\lambda\lambda(n)$, đối với hầu hết mọi $n$. Chính xác hơn, tồn tại một hàm $f(n)$ sao cho $f(n) \to 0$ khi $n \to \infty$, và*
$$\Pr\bigl(|l(n) - \lambda(n) - \lambda(n)/\lambda\lambda(n)| \ge f(n)\lambda(n)/\lambda\lambda(n)\bigr) = 0. \tag{34}$$
(Xem Mục 3.5 để biết định nghĩa của xác suất "Pr" này.)

<!-- [Vol. 2 | Book Page 473 | PDF Page 485] -->
*Chứng minh.* Cận trên (25) cho thấy (34) nghiệm đúng khi không có dấu giá trị tuyệt đối. Cận dưới đến từ Định lý E, nếu ta cho $f(n)$ giảm về không đủ chậm sao cho, khi $f(n) \le \epsilon$, giá trị $N$ lớn đến mức có nhiều nhất $\epsilon N$ giá trị $n \le N$ thỏa mãn $l(n) \le \lambda(n) + (1 - \epsilon)\lambda(n)/\lambda\lambda(n)$. $\blacksquare$

**\*Dây chuyền sao.** Những người lạc quan thấy thật hợp lý khi cho rằng $l(n) = l^*(n)$; với một dây chuyền cộng có độ dài tối thiểu $l(n)$, dường như thật khó tin là chúng ta lại không thể tìm được một dây chuyền có cùng độ dài thỏa mãn điều kiện sao (trông có vẻ rất nhẹ nhàng). Thế nhưng vào năm 1958, Walter Hansen đã chứng minh định lý đáng kinh ngạc rằng, đối với một số giá trị lớn nhất định của $n$, giá trị của $l(n)$ chắc chắn nhỏ hơn $l^*(n)$, và ông cũng đã chứng minh một số định lý liên quan mà chúng ta sẽ khảo sát ngay bây giờ.

Các định lý của Hansen bắt đầu bằng một cuộc khảo sát cấu trúc chi tiết của một dây chuyền sao. Giả sử $n = 2^{e_0} + 2^{e_1} + \dots + 2^{e_t}$, trong đó $e_0 > e_1 > \dots > e_t \ge 0$, và gọi $1 = a_0 < a_1 < \dots < a_r = n$ là một dây chuyền sao cho $n$. Nếu có $d$ bước nhân đôi trong dây chuyền này, ta định nghĩa dãy phụ trợ
$$0 = d_0 \le d_1 \le d_2 \le \dots \le d_r = d, \tag{35}$$
trong đó $d_i$ là số lượng bước nhân đôi trong số các bước $1$, $2$, $\dots$, $i$. Ta cũng định nghĩa một dãy các "đa tập hợp" (*multisets*) $S_0$, $S_1$, $\dots$, $S_r$, dùng để theo dõi các lũy thừa của $2$ có mặt trong dây chuyền. (Một *đa tập hợp* là một thực thể toán học giống như một tập hợp, nhưng được phép chứa các phần tử lặp lại; một đối tượng có thể là phần tử của một đa tập hợp nhiều lần, và số bội xuất hiện của nó là có ý nghĩa. Xem bài tập 19 để biết các ví dụ quen thuộc về đa tập hợp.) Các đa tập hợp $S_i$ được định nghĩa bởi các quy tắc
- a) $S_0 = \{0\}$;
- b) Nếu $a_{i+1} = 2a_i$, thì $S_{i+1} = S_i + 1 = \{x + 1 \mid x \in S_i\}$;
- c) Nếu $a_{i+1} = a_i + a_k$, $k < i$, thì $S_{i+1} = S_i \uplus S_k$.

(Ký hiệu $\uplus$ có nghĩa là các đa tập hợp được kết hợp lại, cộng các số bội với nhau.) Từ định nghĩa này suy ra rằng
$$a_i = \sum_{x \in S_i} 2^x, \tag{36}$$
trong đó các số hạng trong tổng này không nhất thiết phải phân biệt. Đặc biệt,
$$n = 2^{e_0} + 2^{e_1} + \dots + 2^{e_t} = \sum_{x \in S_r} 2^x. \tag{37}$$
Số lượng phần tử trong tổng ở vế phải nhiều nhất là $2^f$, trong đó $f = r - d$ là số bước không nhân đôi.

Vì $n$ có hai biểu diễn nhị phân khác nhau trong (37), ta có thể phân hoạch đa tập hợp $S_r$ thành các đa tập hợp $M_0$, $M_1$, $\dots$, $M_t$ sao cho
$$2^{e_j} = \sum_{x \in M_j} 2^x, \qquad 0 \le j \le t. \tag{38}$$
Việc này có thể được thực hiện bằng cách sắp xếp các phần tử của $S_r$ theo thứ tự không giảm $x_1 \le x_2 \le \dots$ và lấy $M_t = \{x_1, x_2, \dots, x_k\}$, trong đó $2^{x_1} + \dots + 2^{x_k} = 2^{e_t}$.

<!-- [Vol. 2 | Book Page 474 | PDF Page 486] -->
Điều này chắc chắn phải thực hiện được, vì $e_t$ là số nhỏ nhất trong các số $e$. Tương tự, $M_{t-1} = \{x_{k+1}, x_{k+2}, \dots, x_{k'}\}$, và cứ thế tiếp tục; quá trình này dễ dàng được hình dung trong ký hiệu nhị phân. Một ví dụ xuất hiện bên dưới.

Giả sử $M_j$ chứa $m_j$ phần tử (tính cả số bội); khi đó $m_j \le 2^f - t$, vì $S_r$ có nhiều nhất $2^f$ phần tử và nó đã được phân hoạch thành $t + 1$ đa tập hợp khác rỗng. Theo công thức (38), ta có thể thấy rằng
$$e_j \ge x > e_j - m_j, \qquad \text{với mọi } x \in M_j. \tag{39}$$

Cuộc khảo sát của chúng ta về cấu trúc của dây chuyền sao được hoàn tất bằng cách lập các đa tập hợp $M_{ij}$ ghi lại lịch sử tổ tiên của $M_j$. Đa tập hợp $S_i$ được phân hoạch thành $t + 1$ đa tập hợp như sau:
- a) $M_{rj} = M_j$;
- b) Nếu $a_{i+1} = 2a_i$, thì $M_{ij} = M_{(i+1)j} - 1 = \{x - 1 \mid x \in M_{(i+1)j}\}$;
- c) Nếu $a_{i+1} = a_i + a_k$, $k < i$, thì (vì $S_{i+1} = S_i \uplus S_k$) ta đặt $M_{ij} = M_{(i+1)j}$ trừ đi $S_k$, nghĩa là ta loại bỏ các phần tử của $S_k$ khỏi $M_{(i+1)j}$. Nếu một phần tử nào đó của $S_k$ xuất hiện trong hai hay nhiều đa tập hợp $M_{(i+1)j}$ khác nhau, ta loại bỏ nó khỏi tập hợp có giá trị $j$ lớn nhất có thể; quy tắc này xác định duy nhất $M_{ij}$ cho mỗi $j$, khi $i$ cố định.

Từ định nghĩa này suy ra rằng
$$e_j + d_i - d \ge x > e_j + d_i - d - m_j, \qquad \text{với mọi } x \in M_{ij}. \tag{40}$$

Để làm ví dụ cho phép dựng chi tiết này, chúng ta hãy xét dây chuyền sao $1$, $2$, $3$, $5$, $10$, $20$, $23$, có $t = 3$, $r = 6$, $d = 3$, $f = 3$. Ta thu được mảng các đa tập hợp sau đây:

$$\begin{array}{r|c|c|c|c|c|c|c|l}
\cline{2-8}
(d_0, d_1, \dots, d_6): & 0 & 1 & 1 & 1 & 2 & 3 & 3 & \\
\cline{2-8}
(a_0, a_1, \dots, a_6): & 1 & 2 & 3 & 5 & 10 & 20 & 23 & \\
\cline{2-8}
(M_{03}, M_{13}, \dots, M_{63}): & & & & & & & 0 & M_3 \quad e_3 = 0,\, m_3 = 1 \\
\cline{2-8}
(M_{02}, M_{12}, \dots, M_{62}): & & & & & & & 1 & M_2 \quad e_2 = 1,\, m_2 = 1 \\
\cline{2-8}
(M_{01}, M_{11}, \dots, M_{61}): & & & 0 & 0 & 1 & 2 & 2 & M_1 \quad e_1 = 2,\, m_1 = 1 \\
\cline{2-8}
\smash{\raisebox{-0.6em}{$(M_{00}, M_{10}, \dots, M_{60}):\left\{\rule{0pt}{1.3em}\right.$}} & 0 & 1 & 1 & 1 & 2 & 3 & 3 & \smash{\raisebox{-0.6em}{$\left.\rule{0pt}{1.3em}\right\} M_0 \quad e_0 = 4,\, m_0 = 2$}} \\
\cline{2-8}
 & & & & 1 & 2 & 3 & 3 & \\
\cline{2-8}
\multicolumn{1}{r}{} & \multicolumn{1}{c}{S_0} & \multicolumn{1}{c}{S_1} & \multicolumn{1}{c}{S_2} & \multicolumn{1}{c}{S_3} & \multicolumn{1}{c}{S_4} & \multicolumn{1}{c}{S_5} & \multicolumn{1}{c}{S_6} &
\end{array}$$

Như vậy $M_{40} = \{2, 2\}$, v.v. Từ phép dựng ta có thể thấy rằng $d_i$ là phần tử lớn nhất của $S_i$; suy ra
$$d_i \in M_{i0}. \tag{41}$$

Phần quan trọng nhất của cấu trúc này đến từ công thức (40); một trong những hệ quả trực tiếp của nó là

**Bổ đề K.** *Nếu $M_{ij}$ và $M_{uv}$ cùng chứa một số nguyên chung $x$, thì*
$$-m_v < (e_j - e_v) - (d_u - d_i) < m_j. \quad \blacksquare \tag{42}$$

Mặc dù Bổ đề K trông có vẻ không quá mạnh mẽ, nhưng nó nói rằng (khi $m_j$ và $m_v$ tương đối nhỏ và khi $M_{ij}$ chứa một phần tử chung

<!-- [Vol. 2 | Book Page 475 | PDF Page 487] -->
với $M_{uv}$) số lượng các bước nhân đôi giữa hai bước $u$ và $i$ xấp xỉ bằng hiệu giữa hai số mũ $e_v$ và $e_j$. Điều này áp đặt một mức độ đều đặn nhất định lên dây chuyền cộng; và nó gợi ý rằng chúng ta có thể chứng minh được một kết quả tương tự như Định lý B ở trên, rằng $l^*(n) = e_0 + t$, nếu các số mũ $e_j$ nằm cách nhau đủ xa. Định lý tiếp theo chỉ ra cách thực hiện điều này trên thực tế.

**Định lý H** (W. Hansen, *Crelle* **202** (1959), 129–136). *Giả sử $n = 2^{e_0} + 2^{e_1} + \dots + 2^{e_t}$, trong đó $e_0 > e_1 > \dots > e_t \ge 0$. Nếu*
$$e_0 > 2e_1 + 2.271(t - 1) \qquad \text{và} \qquad e_{i-1} \ge e_i + 2m \quad \text{với } 1 \le i \le t, \tag{43}$$
*trong đó $m = 2^{\lfloor 3.271(t-1) \rfloor} - t$, thì $l^*(n) = e_0 + t$.*

*Chứng minh.* Ta có thể giả sử rằng $t > 2$, vì kết quả của định lý là đúng mà không cần hạn chế nào trên các số $e$ khi $t \le 2$. Giả sử rằng ta có một dây chuyền sao $1 = a_0 < a_1 < \dots < a_r = n$ cho $n$ với $r \le e_0 + t - 1$. Gọi các số nguyên $d$, $f$, $d_0$, $\dots$, $d_r$, cùng các đa tập hợp $M_{ij}$ và $S_i$, phản ánh cấu trúc của dây chuyền này, như đã định nghĩa ở trên. Theo hệ quả của Định lý A, ta biết rằng $f \le \lfloor 3.271(t - 1) \rfloor$; do đó giá trị của $m$ là một cận trên thực thụ cho số lượng phần tử $m_j$ trong mỗi đa tập hợp $M_j$.

Trong tổng
$$a_i = \biggl(\sum_{x \in M_{i0}} 2^x\biggr) + \biggl(\sum_{x \in M_{i1}} 2^x\biggr) + \dots + \biggl(\sum_{x \in M_{it}} 2^x\biggr),$$
không có số nhớ nào lan truyền từ số hạng tương ứng với $M_{ij}$ sang số hạng tương ứng với $M_{i(j-1)}$, nếu ta hình dung tổng này đang được thực hiện trong hệ thống số nhị phân, bởi vì các số $e$ nằm cách nhau quá xa. (Xem (40).) Đặc biệt, tổng của tất cả các số hạng ứng với $j \ne 0$ sẽ không tạo ra số nhớ lan lên làm ảnh hưởng đến các số hạng ứng với $j = 0$, nên ta phải có
$$a_i \ge \sum_{x \in M_{i0}} 2^x \ge 2^{\lambda(a_i)}, \qquad 0 \le i \le r. \tag{44}$$

Để chứng minh Định lý H, chúng ta muốn chỉ ra rằng theo một nghĩa nào đó, $t$ lũy thừa phụ thêm của $n$ phải được đưa vào "từng cái một", vì vậy chúng ta muốn tìm một cách để cho biết mỗi số hạng này về bản chất đi vào dây chuyền cộng ở bước nào.

Giả sử $j$ là một số nằm giữa $1$ và $t$. Vì $M_{0j}$ rỗng và $M_{rj} = M_j$ khác rỗng, ta có thể tìm được bước $i$ *đầu tiên* mà tại đó $M_{ij}$ khác rỗng.

Từ cách định nghĩa các $M_{ij}$, ta biết rằng bước $i$ là một bước không nhân đôi: $a_i = a_{i-1} + a_u$ với một $u < i - 1$ nào đó. Ta cũng biết rằng tất cả các phần tử của $M_{ij}$ đều là phần tử của $S_u$. Chúng ta sẽ chứng minh rằng $a_u$ phải tương đối nhỏ so với $a_i$.

Gọi $x_j$ là một phần tử của $M_{ij}$. Khi đó vì $x_j \in S_u$, nên có một $v$ nào đó sao cho $x_j \in M_{uv}$. Từ đó suy ra rằng
$$d_i - d_u > m, \tag{45}$$
tức là có ít nhất $m + 1$ bước nhân đôi xảy ra giữa bước $u$ và bước $i$. Bởi vì nếu $d_i - d_u \le m$, Bổ đề K cho ta biết rằng $|e_j - e_v| < 2m$; suy ra $v = j$. Nhưng điều này là không thể, bởi vì $M_{uj}$ rỗng theo cách chọn bước $i$ của chúng ta.

<!-- [Vol. 2 | Book Page 476 | PDF Page 488] -->
Tất cả các phần tử của $S_u$ đều nhỏ hơn hoặc bằng $e_1 + d_i - d$. Bởi vì nếu $x \in S_u \subseteq S_i$ và $x > e_1 + d_i - d$, thì $x \in M_{u0}$ và $x \in M_{i0}$ theo (40); do đó Bổ đề K hàm ý rằng $|d_i - d_u| < m$, mâu thuẫn với (45). Trên thực tế, lập luận này chứng minh rằng $M_{i0}$ không có phần tử chung nào với $S_u$, nên $M_{(i-1)0} = M_{i0}$. Từ (44) ta có $a_{i-1} \ge 2^{\lambda(a_i)}$, và do đó *bước $i$ là một bước nhỏ*.

Bây giờ ta có thể suy ra điều có lẽ là sự kiện then chốt trong toàn bộ phép chứng minh này: *Tất cả các phần tử của $S_u$ đều nằm trong $M_{u0}$.* Bởi vì nếu không, hãy gọi $x$ là một phần tử của $S_u$ với $x \notin M_{u0}$. Vì $x \ge 0$, (40) hàm ý rằng $e_1 \ge d - d_u$, suy ra
$$e_0 = f + d - s \le 2.271s + d \le 2.271(t - 1) + e_1 + d_u.$$
Theo giả thiết (43), điều này hàm ý $d_u > e_1$. Thế nhưng $d_u \in S_u$ theo (41), và nó không thể nằm trong $M_{i0}$, suy ra $d_u \le e_1 + d_i - d \le e_1$, mâu thuẫn.

Quay trở lại phần tử $x_j$ của chúng ta trong $M_{ij}$, ta có $x_j \in M_{uv}$; và ta vừa chứng minh được rằng $v = 0$. Do đó, một lần nữa theo công thức (40),
$$e_0 + d_u - d \ge x_j > e_0 + d_u - d - m_0. \tag{46}$$

Với mọi $j = 1$, $2$, $\dots$, $t$, chúng ta đã xác định được một số $x_j$ thỏa mãn (46), và một bước nhỏ $i$ mà tại đó số hạng $2^{e_j}$ có thể được coi là đã đi vào dây chuyền cộng. Nếu $j \ne j'$, bước $i$ mà tại đó điều này xảy ra không thể trùng nhau cho cả $j$ và $j'$; bởi vì (46) sẽ cho ta biết rằng $|x_j - x_{j'}| < m$, trong khi các phần tử của $M_{ij}$ và $M_{ij'}$ phải lệch nhau nhiều hơn $m$, do $e_j$ và $e_{j'}$ nằm cách nhau quá xa. Chúng ta buộc phải kết luận rằng dây chuyền chứa ít nhất $t$ bước nhỏ; nhưng đây là một mâu thuẫn. $\blacksquare$

**Định lý F** (W. Hansen).
$$l(2^A + xy) \le A + \nu(x) + \nu(y) - 1, \qquad \text{nếu } \lambda(x) + \lambda(y) \le A. \tag{47}$$

*Chứng minh.* Một dây chuyền cộng (nhìn chung *không* phải là một dây chuyền sao) có thể được xây dựng bằng cách kết hợp phương pháp nhị phân và phương pháp nhân tử. Giả sử $x = 2^{x_1} + \dots + 2^{x_u}$ và $y = 2^{y_1} + \dots + 2^{y_v}$, trong đó $x_1 > \dots > x_u \ge 0$ và $y_1 > \dots > y_v \ge 0$.

Các bước đầu tiên của dây chuyền tạo thành các lũy thừa liên tiếp của $2$, cho đến khi đạt tới $2^{A - y_1}$; xen giữa các bước này, các giá trị bổ sung $2^{x_{u-1}} + 2^{x_u}$, $2^{x_{u-2}} + 2^{x_{u-1}} + 2^{x_u}$, $\dots$, và $x$ được chèn vào những vị trí thích hợp. Sau khi một dây chuyền lên tới $2^{A - y_i} + x(2^{y_1 - y_i} + \dots + 2^{y_{i-1} - y_i})$ đã được tạo thành, ta tiếp tục bằng cách cộng thêm $x$ và nhân đôi tổng thu được $y_i - y_{i+1}$ lần; việc này mang lại
$$2^{A - y_{i+1}} + x(2^{y_1 - y_{i+1}} + \dots + 2^{y_i - y_{i+1}}).$$
Nếu phép dựng này được thực hiện cho $i = 1$, $2$, $\dots$, $v$, giả sử để thuận tiện rằng $y_{v+1} = 0$, ta sẽ có một dây chuyền cộng cho $2^A + xy$ như mong muốn. $\blacksquare$

Định lý F cho phép ta tìm được các giá trị của $n$ mà đối với chúng $l(n) < l^*(n)$, vì Định lý H cho một giá trị tường minh của $l^*(n)$ trong những trường hợp nhất định. Ví dụ, đặt $x = 2^{1016} + 1$, $y = 2^{2032} + 1$, và đặt
$$n = 2^{6103} + xy = 2^{6103} + 2^{3048} + 2^{2032} + 2^{1016} + 1.$$

<!-- [Vol. 2 | Book Page 477 | PDF Page 489] -->
Theo Định lý F, ta có $l(n) \le 6106$. Thế nhưng Định lý H cũng áp dụng được, với $m = 508$, và điều này chứng minh rằng $l^*(n) = 6107$.

Các tính toán sâu rộng trên máy tính đã chỉ ra rằng $n = 12509$ là giá trị nhỏ nhất có $l(n) < l^*(n)$. Không có dây chuyền sao nào cho giá trị $n$ này lại ngắn bằng dãy $1$, $2$, $4$, $8$, $16$, $17$, $32$, $64$, $128$, $256$, $512$, $1024$, $1041$, $2082$, $4164$, $8328$, $8345$, $12509$. Số $n$ nhỏ nhất có $\nu(n) = 5$ và $l(n) \ne l^*(n)$ là $16537 = 2^{14} + 9 \cdot 17$ (xem bài tập 15).

Jan van Leeuwen đã tổng quát hóa Định lý H để chỉ ra rằng
$$l^*(k 2^{e_0}) + t \le l^*(kn) \le l^*(k 2^{e_t}) + e_0 - e_t + t$$
với mọi $k \ge 1$ cố định, nếu các số mũ $e_0 > \dots > e_t$ nằm cách nhau đủ xa [*Crelle* **295** (1977), 202–207].

**Một số phỏng đoán.** Mặc dù thoạt nhìn có vẻ hợp lý khi đoán rằng $l(n) = l^*(n)$, nhưng giờ đây chúng ta đã thấy rằng điều đó là sai. Một phỏng đoán hợp lý khác [được đưa ra lần đầu bởi A. Goulard, và được cho là đã được "chứng minh" bởi E. de Jonquières trong *L'Interméd. des math.* **2** (1895), 125–126] là $l(2n) = l(n) + 1$; một bước nhân đôi hiệu quả đến mức dường như khó có thể tồn tại bất kỳ dây chuyền nào cho $2n$ lại ngắn hơn việc thêm một bước nhân đôi vào dây chuyền ngắn nhất cho $n$. Thế nhưng các tính toán bằng máy tính cho thấy phỏng đoán này cũng sai nốt, vì $l(191) = l(382) = 11$. (Một dây chuyền sao có độ dài $11$ cho $382$ không khó để tìm ra; ví dụ, $1$, $2$, $4$, $5$, $9$, $14$, $23$, $46$, $92$, $184$, $198$, $382$. Số $191$ là số nhỏ nhất sao cho $l(n) = 11$, và có vẻ không hề tầm thường để chứng minh bằng tay rằng $l(191) > 10$. Phép chứng minh do máy tính tạo ra của tác giả cho sự kiện này, sử dụng phương pháp quay lui sẽ được phác thảo ở Mục 7.2.2, bao gồm việc kiểm tra chi tiết $948$ trường hợp.) Bốn giá trị nhỏ nhất của $n$ sao cho $l(2n) = l(n)$ là $n = 191$, $701$, $743$, $1111$; E. G. Thurber đã chứng minh trong *Pacific J. Math.* **49** (1973), 229–242, rằng số thứ ba trong số này là một thành viên của một họ vô hạn các số $n$ như vậy, cụ thể là $23 \cdot 2^k + 7$ với mọi $k \ge 5$. Có vẻ hợp lý khi phỏng đoán rằng $l(2n) \ge l(n)$, nhưng ngay cả điều này cũng có thể sai. Kevin R. Hebb đã chỉ ra rằng $l(n) - l(mn)$ có thể trở nên lớn tùy ý, đối với mọi số nguyên cố định $m$ không phải là một lũy thừa của $2$ [*Notices Amer. Math. Soc.* **21** (1974), A-294]. Trường hợp nhỏ nhất trong đó $l(mn) < l(n)$ là $l\bigl((2^{13} + 1)/3\bigr) = 15$.

Gọi $c(r)$ là giá trị nhỏ nhất của $n$ sao cho $l(n) = r$. Việc tính $l(n)$ dường như là khó nhất đối với dãy các số $n$ này, vốn bắt đầu như sau:

$$\begin{array}{rr@{\qquad\qquad}rr@{\qquad\qquad}rr}
r & c(r) & r & c(r) & r & c(r) \\[2pt]
1 & 2 & 10 & 127 & 19 & 18287 \\
2 & 3 & 11 & 191 & 20 & 34303 \\
3 & 5 & 12 & 379 & 21 & 65131 \\
4 & 7 & 13 & 607 & 22 & 110591 \\
5 & 11 & 14 & 1087 & 23 & 196591 \\
6 & 19 & 15 & 1903 & 24 & 357887 \\
7 & 29 & 16 & 3583 & 25 & 685951 \\
8 & 47 & 17 & 6271 & 26 & 1176431 \\
9 & 71 & 18 & 11231 & 27 & 2211837
\end{array}$$

<!-- [Vol. 2 | Book Page 478 | PDF Page 490] -->
Đối với $r \le 11$, giá trị của $c(r)$ xấp xỉ bằng $c(r - 1) + c(r - 2)$, và sự kiện này đã dẫn đến sự suy đoán của một số người rằng $c(r)$ tăng trưởng giống như hàm $\phi^r$; nhưng kết quả của Định lý D $\bigl($với $n = c(r)\bigr)$ hàm ý rằng $r/\lg c(r) \to 1$ khi $r \to \infty$. [Các giá trị được liệt kê ở đây cho $r > 18$ đã được tính bởi Achim Flammenkamp, ngoại trừ việc $c(24)$ được tính lần đầu tiên bởi Daniel Bleichenbacher. Flammenkamp lưu ý rằng $c(r)$ được xấp xỉ khá tốt bởi công thức $2^r \exp(-\theta r/\lg r)$ với $10 \le r \le 27$, trong đó $\theta$ gần bằng $\ln 2$; điều này phù hợp một cách tốt đẹp với cận trên (25). Một số người từng có lúc phỏng đoán rằng $c(r)$ sẽ luôn là một số nguyên tố, xét theo phương pháp nhân tử; thế nhưng $c(15)$, $c(18)$, và $c(21)$ đều chia hết cho $11$. Có lẽ chẳng có phỏng đoán nào về dây chuyền cộng là an toàn cả!

Các giá trị được lập bảng của $l(n)$ cho thấy hàm này trơn tru một cách đáng ngạc nhiên; ví dụ, $l(n) = 13$ với mọi $n$ trong phạm vi $1125 \le n \le 1148$. Các tính toán bằng máy tính cho thấy một bảng giá trị của $l(n)$ có thể được lập cho $2 \le n \le 1000$ bằng cách sử dụng công thức
$$l(n) = \min\bigl(l(n - 1) + 1, \, l_n\bigr) - \delta_n, \tag{48}$$
trong đó $l_n = \infty$ nếu $n$ là số nguyên tố, ngược lại $l_n = l(p) + l(n/p)$ nếu $p$ là ước nguyên tố nhỏ nhất của $n$; và $\delta_n = 1$ đối với $n$ có mặt trong Bảng 1, $\delta_n = 0$ trong các trường hợp còn lại.

Gọi $d(r)$ là số nghiệm $n$ của phương trình $l(n) = r$. Bảng sau đây liệt kê một vài giá trị đầu tiên của hàm này, theo Flammenkamp:

$$\begin{array}{rr@{\qquad}rr@{\qquad}rr@{\qquad}rr@{\qquad}rr}
r & d(r) & r & d(r) & r & d(r) & r & d(r) & r & d(r) \\[2pt]
1 & 1 & 6 & 15 & 11 & 246 & 16 & 4490 & 21 & 90371 \\
2 & 2 & 7 & 26 & 12 & 432 & 17 & 8170 & 22 & 165432 \\
3 & 3 & 8 & 44 & 13 & 772 & 18 & 14866 & 23 & 303475 \\
4 & 5 & 9 & 78 & 14 & 1382 & 19 & 27128 & 24 & 558275 \\
5 & 9 & 10 & 136 & 15 & 2481 & 20 & 49544 & 25 & 1028508
\end{array}$$

Chắc chắn $d(r)$ phải là một hàm tăng theo $r$, nhưng không có cách hiển nhiên nào để chứng minh khẳng định tưởng chừng như đơn giản này, chứ chưa nói đến việc xác định tốc độ tăng trưởng tiệm cận của $d(r)$ khi $r$ lớn.

Bài toán nổi tiếng nhất về dây chuyền cộng hiện vẫn còn bỏ ngỏ là *phỏng đoán Scholz–Brauer*, phát biểu rằng
$$l(2^n - 1) \le n - 1 + l(n). \tag{49}$$
Các tính toán trên máy tính trên thực tế chỉ ra rằng dấu bằng xảy ra ở (49) với $1 \le n \le 24$; và các tính toán bằng tay của E. G. Thurber [*Discrete Math.* **16** (1976), 279–289] đã chỉ ra rằng dấu bằng cũng xảy ra với $n = 32$. Phần lớn các nghiên cứu về dây chuyền cộng đã được dành cho những nỗ lực chứng minh (49); các dây chuyền cộng cho số $2^n - 1$, vốn có quá nhiều chữ số 1 trong biểu diễn nhị phân của nó, được quan tâm đặc biệt, vì đây là trường hợp xấu nhất đối với phương pháp nhị phân. Arnold Scholz đã đặt ra tên gọi "dây chuyền cộng" (bằng tiếng Đức) và nêu (49) như một bài toán vào năm 1937 [*Jahresbericht der deutschen Mathematiker-Vereinigung*, Abteilung II, **47** (1937), 41–42]; Alfred Brauer đã chứng minh vào năm 1939 rằng
$$l^*(2^n - 1) \le n - 1 + l^*(n). \tag{50}$$

<!-- [Vol. 2 | Book Page 479 | PDF Page 491] -->

**Bảng 1**
CÁC GIÁ TRỊ CỦA $n$ ĐỐI VỚI CÁC DÂY CHUYỀN CỘNG ĐẶC BIỆT

| | | | | | | | | | | | | | | |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 23 | 163 | 229 | 319 | 371 | 413 | 453 | 553 | 599 | 645 | 707 | 741 | 813 | 849 | 903 |
| 43 | 165 | 233 | 323 | 373 | 419 | 455 | 557 | 611 | 659 | 709 | 749 | 825 | 863 | 905 |
| 59 | 179 | 281 | 347 | 377 | 421 | 457 | 561 | 619 | 667 | 711 | 759 | 835 | 869 | 923 |
| 77 | 203 | 283 | 349 | 381 | 423 | 479 | 569 | 623 | 669 | 713 | 779 | 837 | 887 | 941 |
| 83 | 211 | 293 | 355 | 382 | 429 | 503 | 571 | 631 | 677 | 715 | 787 | 839 | 893 | 947 |
| 107 | 213 | 311 | 359 | 395 | 437 | 509 | 573 | 637 | 683 | 717 | 803 | 841 | 899 | 955 |
| 149 | 227 | 317 | 367 | 403 | 451 | 551 | 581 | 643 | 691 | 739 | 809 | 845 | 901 | 983 |

Các định lý của Hansen chỉ ra rằng $l(n)$ có thể nhỏ hơn $l^*(n)$, vì vậy chắc chắn cần phải có thêm nhiều công trình nghiên cứu nữa mới có thể chứng minh hoặc bác bỏ (49). Như một bước đi theo hướng này, Hansen đã định nghĩa khái niệm một *dây chuyền-$l^0$* (*$l^0$-chain*), nằm "ở giữa" các dây chuyền-$l$ và các dây chuyền-$l^*$. Trong một dây chuyền-$l^0$, một số phần tử nhất định được gạch chân; điều kiện là $a_i = a_j + a_k$, trong đó $a_j$ là phần tử được gạch chân lớn nhất nhỏ hơn $a_i$.

Để làm ví dụ về một dây chuyền-$l^0$ (chắc chắn không phải là một dây chuyền ngắn nhất), hãy xét
$$\underline{1}, \underline{2}, \underline{4}, 5, \underline{8}, 10, 12, \underline{18}; \tag{51}$$
dễ dàng kiểm tra được rằng hiệu giữa mỗi phần tử và phần tử được gạch chân liền trước nó đều nằm trong dây chuyền. Ta gọi $l^0(n)$ là độ dài tối thiểu của một dây chuyền-$l^0$ cho $n$. Rõ ràng $l(n) \le l^0(n) \le l^*(n)$.

Dây chuyền được xây dựng trong Định lý F là một dây chuyền-$l^0$ (xem bài tập 22); do đó ta có $l^0(n) < l^*(n)$ với một số giá trị $n$ nhất định. Hiện vẫn chưa rõ liệu $l(n) = l^0(n)$ có đúng trong mọi trường hợp hay không; nếu đẳng thức này là đúng, phỏng đoán Scholz–Brauer sẽ được giải quyết trọn vẹn, nhờ một định lý khác của Hansen:

**Định lý G.** $l^0(2^n - 1) \le n - 1 + l^0(n)$.

*Chứng minh.* Giả sử $1 = a_0, a_1, \dots, a_r = n$ là một dây chuyền-$l^0$ có độ dài tối thiểu cho $n$, và gọi $1 = b_0, b_1, \dots, b_t = n$ là dãy con gồm các phần tử được gạch chân. (Ta có thể giả sử rằng $n$ được gạch chân.) Khi đó ta có thể thu được một dây chuyền-$l^0$ cho $2^n - 1$ như sau:
- a) Đưa vào $l^0(n) + 1$ số $2^{a_i} - 1$, với $0 \le i \le r$, được gạch chân khi và chỉ khi $a_i$ được gạch chân.
- b) Đưa vào các số $2^i(2^{b_j} - 1)$, với $0 \le j < t$ và với $0 < i \le b_{j+1} - b_j$, tất cả đều được gạch chân. (Đây là tổng cộng $b_1 - b_0 + \dots + b_t - b_{t-1} = n - 1$ số.)
- c) Sắp xếp các số từ (a) và (b) theo thứ tự tăng dần.

Ta có thể dễ dàng kiểm tra rằng cách này mang lại một dây chuyền-$l^0$: Các số của (b) đều bằng hai lần một phần tử nào đó khác của (a) hoặc (b); hơn nữa, phần tử này chính là phần tử được gạch chân liền trước đó. Nếu $a_i = b_j + a_k$, trong đó $b_j$ là phần tử được gạch chân lớn nhất nhỏ hơn $a_i$, thì $a_k = a_i - b_j \le b_{j+1} - b_j$, nên $2^{a_k}(2^{b_j} - 1) = 2^{a_i} - 2^{a_k}$ xuất hiện kèm gạch chân trong dây chuyền, ngay trước $2^{a_i} - 1$. Vì $2^{a_i} - 1$ bằng $(2^{a_i} - 2^{a_k}) + (2^{a_k} - 1)$, trong đó cả hai giá trị này đều xuất hiện trong dây chuyền, nên ta có một dây chuyền cộng mang tính chất $l^0$. $\blacksquare$

Dây chuyền tương ứng với (51), được xây dựng trong chứng minh của Định lý G, là
$$\begin{aligned}
\underline{1}, \underline{2}, \underline{3}, \underline{6}, \underline{12}, \underline{15}, \underline{30}, 31, \underline{60}, \underline{120}, \underline{240}, \underline{255}, \underline{510}, \underline{1020}, 1023, \underline{2040}, \qquad\qquad\qquad \\
\underline{4080}, 4095, \underline{8160}, \underline{16320}, \underline{32640}, \underline{65280}, \underline{130560}, \underline{261120}, \underline{262143}.
\end{aligned}$$

<!-- [Vol. 2 | Book Page 480 | PDF Page 492] -->
**Biểu diễn bằng đồ thị.** Một dây chuyền cộng (1) tương ứng một cách tự nhiên với một đồ thị có hướng, trong đó các đỉnh được gán nhãn $a_i$ với $0 \le i \le r$, và trong đó ta vẽ các cung đi từ $a_j$ đến $a_i$ và từ $a_k$ đến $a_i$ như một biểu diễn cho mỗi bước $a_i = a_j + a_k$ trong (2). Ví dụ, dây chuyền cộng $1$, $2$, $3$, $6$, $12$, $15$, $27$, $39$, $78$, $79$ xuất hiện trong Hình 15 tương ứng với đồ thị có hướng

![Biểu diễn đồ thị có hướng của dây chuyền cộng 1, 2, 3, 6, 12, 15, 27, 39, 78, 79](../../assets/vol2/fig_4_6_3_p480_graph1.png)

Nếu $a_i = a_j + a_k$ ứng với nhiều hơn một cặp chỉ số $(j, k)$, ta chọn một cặp $j$ và $k$ xác định cho mục đích của phép dựng này.

Tổng quát, tất cả ngoại trừ đỉnh đầu tiên của một đồ thị có hướng như vậy sẽ nằm ở đầu mũi tên của đúng hai cung; tuy nhiên, đây không thực sự là một tính chất quan trọng của đồ thị, bởi vì nó che giấu sự kiện rằng nhiều dây chuyền cộng khác nhau về bản chất có thể tương đương với nhau. Nếu một đỉnh có bậc ra bằng $1$, nó chỉ được sử dụng ở đúng một bước về sau, do đó bước về sau đó thực chất là một tổng của ba đầu vào $a_j + a_k + a_m$, vốn có thể được tính dưới dạng $(a_j + a_k) + a_m$ hoặc $a_j + (a_k + a_m)$ hoặc $a_k + (a_j + a_m)$. Ba lựa chọn này không có gì khác biệt về bản chất, nhưng các quy ước của dây chuyền cộng lại buộc chúng ta phải phân biệt giữa chúng. Ta có thể tránh sự dư thừa như vậy bằng cách xóa bỏ bất kỳ đỉnh nào có bậc ra bằng $1$ và nối các cung đi từ các đỉnh tiền bối của nó sang đỉnh hậu duệ của nó. Ví dụ, đồ thị ở trên sẽ trở thành

![Đồ thị có hướng rút gọn (52) cho dây chuyền cộng](../../assets/vol2/fig_4_6_3_eq52.png)
$$\tag{52}$$

Ta cũng có thể xóa bỏ bất kỳ đỉnh nào có bậc ra bằng $0$, tất nhiên ngoại trừ đỉnh cuối cùng $a_r$, vì một đỉnh như vậy tương ứng với một bước vô dụng trong dây chuyền cộng.

Theo cách này, mọi dây chuyền cộng đều dẫn đến một đồ thị có hướng rút gọn chứa một đỉnh "nguồn" (được gán nhãn $1$) và một đỉnh "đích" (được gán nhãn $n$); mọi đỉnh trừ đỉnh nguồn đều có bậc vào $\ge 2$ và mọi đỉnh trừ đỉnh đích đều có bậc ra $\ge 2$. Ngược lại, bất kỳ đồ thị có hướng nào như vậy mà không có chu trình có hướng đều tương ứng với ít nhất một dây chuyền cộng, bởi vì ta có thể sắp xếp tôpô các đỉnh và viết ra $d - 1$ bước cộng cho mỗi đỉnh có bậc vào $d > 0$. Độ dài của dây chuyền cộng, không tính các bước vô dụng, có thể được khôi phục lại bằng cách nhìn vào đồ thị rút gọn; nó bằng
$$(\text{số lượng cung}) - (\text{số lượng đỉnh}) + 1, \tag{53}$$
bởi vì việc xóa một đỉnh có bậc ra bằng $1$ cũng đồng thời xóa đi một cung.

Ta nói rằng hai dây chuyền cộng là *tương đương* nếu chúng có cùng đồ thị có hướng rút gọn. Ví dụ, dây chuyền cộng $1$, $2$, $3$, $6$, $12$, $15$, $24$, $39$, $40$, $79$ tương đương với dây chuyền mà chúng ta đã bắt đầu, vì nó cũng dẫn đến (52). Ví dụ này cho thấy một dây chuyền không sao có thể tương đương với một dây chuyền sao. Một dây chuyền cộng tương đương với một dây chuyền sao khi và chỉ khi đồ thị có hướng rút gọn của nó chỉ có thể được sắp xếp tôpô theo một cách duy nhất.

<!-- [Vol. 2 | Book Page 481 | PDF Page 493] -->
Một tính chất quan trọng của cách biểu diễn bằng đồ thị này đã được N. Pippenger chỉ ra: Nhãn của mỗi đỉnh đúng bằng số lượng các đường đi có hướng từ đỉnh nguồn đến đỉnh đó. Như vậy, bài toán tìm một dây chuyền cộng tối ưu cho $n$ tương đương với việc cực tiểu hóa đại lượng (53) trên tất cả các đồ thị có hướng có một đỉnh nguồn và một đỉnh đích cùng đúng $n$ đường đi có hướng từ nguồn đến đích.

Đặc trưng này có một hệ quả đáng ngạc nhiên, nhờ tính đối xứng của đồ thị có hướng. Nếu ta đảo ngược chiều của tất cả các cung, đỉnh nguồn và đỉnh đích sẽ đổi vai trò cho nhau, và ta thu được một đồ thị có hướng khác tương ứng với một tập hợp các dây chuyền cộng cho cùng số $n$ đó; các dây chuyền cộng này có cùng độ dài (53) như dây chuyền mà chúng ta đã bắt đầu. Ví dụ, nếu ta cho các mũi tên trong (52) chạy từ phải sang trái, và nếu ta gán nhãn lại cho các đỉnh theo số lượng đường đi tính từ đỉnh bên phải, ta nhận được

![Đồ thị có hướng rút gọn đối ngẫu (54)](../../assets/vol2/fig_4_6_3_eq54.png)
$$\tag{54}$$

Một trong các dây chuyền sao tương ứng với đồ thị có hướng rút gọn này là
$$1, 2, 4, 6, 12, 24, 26, 52, 78, 79;$$
ta có thể gọi đây là một *đối ngẫu* (*dual*) của dây chuyền cộng ban đầu.

Các bài tập 39 và 40 thảo luận những hệ quả quan trọng của cách biểu diễn bằng đồ thị này cùng nguyên lý đối ngẫu.

### BÀI TẬP

**1.** $[15]$ Giá trị của $Z$ khi Thuật toán A kết thúc là gì?

**2.** $[24]$ Hãy viết một chương trình `MIX` cho Thuật toán A, để tính $x^n \bmod w$ khi biết các số nguyên $n$ và $x$, trong đó $w$ là kích thước từ máy. Giả sử rằng `MIX` có các phép toán nhị phân `SRB`, `JAE`, v.v., được mô tả trong Mục 4.5.2. Hãy viết một chương trình khác tính $x^n \bmod w$ theo kiểu tuần tự (nhân lặp đi lặp lại với $x$), và so sánh thời gian chạy của các chương trình này.

▶ **3.** $[22]$ $x^{975}$ được tính như thế nào bằng (a) phương pháp nhị phân? (b) phương pháp tam phân (cơ số 3)? (c) phương pháp tứ phân (cơ số 4)? (d) phương pháp nhân tử?

**4.** $[M20]$ Hãy tìm một số $n$ mà đối với nó phương pháp bát phân (cơ số $2^3$) cần ít hơn mười phép nhân so với phương pháp nhị phân.

▶ **5.** $[24]$ Hình 14 hiển thị tám mức đầu tiên của "cây lũy thừa". Mức thứ $(k + 1)$ của cây này được định nghĩa như sau, với giả thiết rằng $k$ mức đầu tiên đã được xây dựng: Lấy từng nút $n$ của mức thứ $k$, lần lượt từ trái sang phải, và gắn vào bên dưới nó các nút
$$n + 1, \; n + a_1, \; n + a_2, \; \dots, \; n + a_{k-1} = 2n$$
(theo đúng thứ tự này), trong đó $1, a_1, a_2, \dots, a_{k-1}$ là đường đi từ gốc của cây đến $n$; nhưng loại bỏ bất kỳ nút nào trùng lặp với một số đã xuất hiện trước đó trong cây.

Hãy thiết kế một thuật toán hiệu quả xây dựng $r + 1$ mức đầu tiên của cây lũy thừa. [*Gợi ý:* Tận dụng hai tập hợp biến `LINKU[j]`, `LINKR[j]` với $0 \le j \le 2^r$; các biến này trỏ tương ứng lên phía trên và sang bên phải, nếu $j$ là một số nằm trong cây.]

<!-- [Vol. 2 | Book Page 482 | PDF Page 494] -->
**6.** $[M26]$ Nếu thực hiện một thay đổi nhỏ đối với định nghĩa của cây lũy thừa được cho trong bài tập 5, sao cho các nút bên dưới $n$ được gắn theo thứ tự *giảm dần*
$$n + a_{k-1}, \; \dots, \; n + a_2, \; n + a_1, \; n + 1$$
thay vì thứ tự tăng dần, ta nhận được một cây có năm mức đầu tiên là

![Năm mức đầu tiên của cây lũy thừa sửa đổi trong Bài tập 6](../../assets/vol2/fig_4_6_3_ex6.png)

Hãy chỉ ra rằng cây này cung cấp một phương pháp tính $x^n$ đòi hỏi số lượng phép nhân đúng bằng phương pháp nhị phân; do đó nó không tốt bằng cây lũy thừa, mặc dù đã được xây dựng theo cách gần như giống hệt.

**7.** $[M21]$ Chứng minh rằng có vô số giá trị của $n$
- a) mà đối với chúng phương pháp nhân tử tốt hơn phương pháp nhị phân;
- b) mà đối với chúng phương pháp nhị phân tốt hơn phương pháp nhân tử;
- c) mà đối với chúng phương pháp cây lũy thừa tốt hơn cả phương pháp nhị phân lẫn phương pháp nhân tử.

(Ở đây phương pháp "tốt hơn" là phương pháp tính $x^n$ sử dụng ít phép nhân hơn.)

**8.** $[M21]$ Chứng minh rằng cây lũy thừa (bài tập 5) không bao giờ dùng nhiều phép nhân hơn phương pháp nhị phân để tính $x^n$.

▶ **9.** $[25]$ Hãy thiết kế một thủ tục tính lũy thừa tương tự như Thuật toán A, nhưng dựa trên cơ số $m = 2^e$. Phương pháp của bạn chỉ nên thực hiện xấp xỉ $\lg n + \nu + m$ phép nhân, trong đó $\nu$ là số lượng chữ số khác không trong biểu diễn cơ số $m$ của $n$.

**10.** $[10]$ Hình 15 hiển thị một cây chỉ ra một cách tính $x^n$ với ít phép nhân nhất có thể, cho mọi $n \le 100$. Làm thế nào để có thể biểu diễn cây này một cách thuận tiện bên trong máy tính, chỉ với đúng $100$ ô nhớ?

▶ **11.** $[M26]$ Cây ở Hình 15 mô tả các dây chuyền cộng $a_0, a_1, \dots, a_r$ có $l(a_i) = i$ với mọi $i$ trong dây chuyền. Hãy tìm tất cả các dây chuyền cộng cho $n$ có tính chất này, khi $n = 43$ và khi $n = 77$. Hãy chỉ ra rằng bất kỳ cây nào giống như Hình 15 cũng đều phải bao gồm hoặc đường đi $1, 2, 4, 8, 9, 17, 34, 43, 77$ hoặc đường đi $1, 2, 4, 8, 9, 17, 34, 68, 77$.

**12.** $[M10]$ Liệu có thể mở rộng cây trong Hình 15 thành một cây vô hạn mang lại quy tắc nhân tối thiểu để tính $x^n$, cho mọi số nguyên dương $n$ hay không?

**13.** $[M21]$ Hãy tìm một dây chuyền sao có độ dài $A + 2$ cho từng trường hợp trong bốn trường hợp được liệt kê ở Định lý C. (Hệ quả là Định lý C cũng nghiệm đúng khi thay $l$ bằng $l^*$.)

**14.** $[M29]$ Hãy hoàn tất phép chứng minh của Định lý C, bằng cách chứng minh rằng (a) bước $r - 1$ không phải là một bước nhỏ; và (b) $\lambda(a_{r-k})$ không thể nhỏ hơn $m - 1$.

**15.** $[M43]$ Hãy viết một chương trình máy tính để mở rộng Định lý C, đặc trưng hóa tất cả các số $n$ sao cho $l(n) = \lambda(n) + 3$ và đặc trưng hóa tất cả các số $n$ sao cho $l^*(n) = \lambda(n) + 3$.

**16.** $[HM15]$ Hãy chỉ ra rằng Định lý D không phải là đúng một cách tầm thường chỉ nhờ có phương pháp nhị phân; nếu $l^B(n)$ ký hiệu độ dài của dây chuyền cộng cho $n$ được tạo ra bởi phương pháp nhị phân S-và-X, thì tỉ số $l^B(n)/\lambda(n)$ không tiến tới một giới hạn khi $n \to \infty$.

<!-- [Vol. 2 | Book Page 483 | PDF Page 495] -->
**17.** $[M25]$ Hãy giải thích cách tìm các nửa khoảng $J_1, \dots, J_h$ được yêu cầu trong phép chứng minh của Bổ đề P.

**18.** $[HM24]$ Giả sử $\beta$ là một hằng số dương. Hãy chỉ ra rằng tồn tại một hằng số $\alpha < 2$ sao cho
$$\sum \binom{m + s}{t + v}\binom{t + v}{v} \beta^{2v} \binom{(m + s)^2}{t} < \alpha^m$$
với mọi $m$ lớn, trong đó tổng chạy trên tất cả các giá trị $s, t, v$ thỏa mãn (30).

**19.** $[M23]$ Một "đa tập hợp" (*multiset*) giống như một tập hợp, nhưng nó có thể chứa các phần tử giống hệt nhau được lặp lại một số hữu hạn lần. Nếu $A$ và $B$ là các đa tập hợp, ta định nghĩa các đa tập hợp mới $A \uplus B$, $A \cup B$, và $A \cap B$ theo cách sau đây: Một phần tử xuất hiện đúng $a$ lần trong $A$ và $b$ lần trong $B$ sẽ xuất hiện đúng $a + b$ lần trong $A \uplus B$, đúng $\max(a, b)$ lần trong $A \cup B$, và đúng $\min(a, b)$ lần trong $A \cap B$. (Một "tập hợp" là một đa tập hợp không chứa phần tử nào quá một lần; nếu $A$ và $B$ là các tập hợp, thì $A \cup B$ và $A \cap B$ cũng vậy, và các định nghĩa được đưa ra trong bài tập này hoàn toàn thống nhất với các định nghĩa thông thường về hợp và giao của các tập hợp.)
- a) Sự phân tích ra thừa số nguyên tố của một số nguyên dương $n$ là một đa tập hợp $N$ có các phần tử là các số nguyên tố, trong đó $\prod_{p \in N} p = n$. Sự kiện mọi số nguyên dương đều có thể được phân tích một cách duy nhất thành các số nguyên tố mang lại cho ta một tương ứng một-một giữa các số nguyên dương và các đa tập hợp hữu hạn gồm các số nguyên tố; ví dụ, nếu $n = 2^2 \cdot 3^3 \cdot 17$, đa tập hợp tương ứng là $N = \{2, 2, 3, 3, 3, 17\}$. Nếu $M$ và $N$ là các đa tập hợp tương ứng lần lượt với $m$ và $n$, thì những đa tập hợp nào tương ứng với $\gcd(m, n)$, $\operatorname{lcm}(m, n)$, và $mn$?
- b) Mọi đa thức đơn khởi $f(z)$ trên trường số phức đều tương ứng một cách tự nhiên với đa tập hợp $F$ gồm các "nghiệm" của nó; ta có $f(z) = \prod_{\zeta \in F} (z - \zeta)$. Nếu $f(z)$ và $g(z)$ là các đa thức tương ứng với các đa tập hợp hữu hạn $F$ và $G$ gồm các số phức, thì những đa thức nào tương ứng với $F \uplus G$, $F \cup G$, và $F \cap G$?
- c) Hãy tìm nhiều nhất có thể các đồng nhất thức thú vị nghiệm đúng giữa các đa tập hợp, đối với ba phép toán $\uplus$, $\cup$, $\cap$.

**20.** $[M20]$ Các dãy $S_i$ và $M_{ij}$ ($0 \le i \le r$, $0 \le j \le t$) phát sinh trong sự phân rã cấu trúc của Hansen đối với các dây chuyền sao (a) thuộc Kiểu 3 là gì? (b) thuộc Kiểu 5 là gì? (Sáu "kiểu" được định nghĩa trong chứng minh của Định lý B.)

▶ **21.** $[M26]$ (W. Hansen.) Giả sử $q$ là một số nguyên dương bất kỳ. Hãy tìm một giá trị của $n$ sao cho $l(n) \le l^*(n) - q$.

**22.** $[M20]$ Chứng minh rằng dây chuyền cộng được xây dựng trong phép chứng minh của Định lý F là một dây chuyền-$l^0$.

**23.** $[M20]$ Chứng minh bất đẳng thức Brauer (50).

▶ **24.** $[M22]$ Hãy tổng quát hóa phép chứng minh của Định lý G để chỉ ra rằng $l^0\bigl((B^n - 1)/(B - 1)\bigr) \le (n - 1)\,l^0(B) + l^0(n)$, với mọi số nguyên $B > 1$; và chứng minh rằng $l(2^{mn} - 1) \le l(2^m - 1) + mn - m + l^0(n)$.

**25.** $[20]$ Giả sử $y$ là một phân số, $0 < y < 1$, được biểu diễn trong hệ thống số nhị phân dưới dạng $y = (.d_1 \dots d_k)_2$. Hãy thiết kế một thuật toán để tính $x^y$ bằng cách sử dụng các phép toán nhân và khai căn bậc hai.

▶ **26.** $[M25]$ Hãy thiết kế một thuật toán hiệu quả tính số Fibonacci thứ $n$ là $F_n$, theo modulo $m$, khi biết các số nguyên lớn $n$ và $m$.

**27.** $[M21]$ (A. Flammenkamp.) Số $n$ nhỏ nhất mà đối với nó mọi dây chuyền cộng đều chứa ít nhất sáu bước nhỏ là số nào?

<!-- [Vol. 2 | Book Page 484 | PDF Page 496] -->
**28.** $[HM33]$ (A. Schönhage.) Mục tiêu của bài tập này là đưa ra một phép chứng minh khá ngắn gọn rằng $l(n) \ge \lambda(n) + \lg \nu(n) - O\bigl(\log\log(\nu(n) + 1)\bigr)$.
- a) Khi $x = (x_k \dots x_0 . x_{-1} \dots)_2$ và $y = (y_k \dots y_0 . y_{-1} \dots)_2$ là các số thực được viết trong ký hiệu nhị phân, ta hãy viết $x \subseteq y$ nếu $x_j \le y_j$ với mọi $j$. Hãy đưa ra một quy tắc đơn giản để xây dựng số nhỏ nhất $z$ có tính chất là $x' \subseteq x$ và $y' \subseteq y$ kéo theo $x' + y' \subseteq z$. Ký hiệu số này bởi $x \nabla y$, hãy chứng minh rằng $\nu(x \nabla y) \le \nu(x) + \nu(y)$.
- b) Với một dây chuyền cộng bất kỳ (11) có $r = l(n)$, giả sử dãy $d_0, d_1, \dots, d_r$ được định nghĩa như trong (35), và định nghĩa dãy $A_0, A_1, \dots, A_r$ theo các quy tắc sau: $A_0 = 1$; nếu $a_i = 2a_{i-1}$ thì $A_i = 2A_{i-1}$; ngược lại nếu $a_i = a_j + a_k$ với $0 \le k \le j < i$ nào đó, thì $A_i = A_{i-1} \nabla (A_{i-1}/2^{d_j - d_k})$. Hãy chứng minh rằng dãy này "phủ" dây chuyền đã cho, theo nghĩa là $a_i \subseteq A_i$ với $0 \le i \le r$.
- c) Giả sử $\delta$ là một số nguyên dương (sẽ được chọn sau). Gọi bước không nhân đôi $a_i = a_j + a_k$ là một "bước em bé" ("baby step") nếu $d_j - d_k \ge \delta$, ngược lại gọi nó là một "bước sát" ("close step"). Đặt $B_0 = 1$; $B_i = 2B_{i-1}$ nếu $a_i = 2a_{i-1}$; $B_i = B_{i-1} \nabla (B_{i-1}/2^{d_j - d_k})$ nếu $a_i = a_j + a_k$ là một bước em bé; và $B_i = \rho(2B_{i-1})$ trong trường hợp còn lại, trong đó $\rho(x)$ là số nhỏ nhất $y$ sao cho $x/2^e \subseteq y$ với $0 \le e \le \delta$. Hãy chỉ ra rằng $A_i \subseteq B_i$ và $\nu(B_i) \le (1 + \delta c_i)2^{b_i}$ với $0 \le i \le r$, trong đó $b_i$ và $c_i$ tương ứng ký hiệu số lượng bước em bé và bước sát $\le i$. [*Gợi ý:* Hãy chỉ ra rằng các chữ số $1$ trong $B_i$ xuất hiện thành các khối liên tiếp có kích thước $\ge 1 + \delta c_i$.]
- d) Bây giờ ta có $l(n) = r = b_r + c_r + d_r$ và $\nu(n) \le \nu(B_r) \le (1 + \delta c_r)2^{b_r}$. Hãy giải thích cách chọn $\delta$ để thu được bất đẳng thức đã phát biểu ở đầu bài tập này. [*Gợi ý:* Xem (16), và lưu ý rằng $n \le 2^r \alpha^{b_r}$ với một $\alpha < 1$ nào đó phụ thuộc vào $\delta$.]

**29.** $[M49]$ Bất đẳng thức $\nu(n) \le 2^{l(n) - \lambda(n)}$ có đúng với mọi số nguyên dương $n$ hay không? (Nếu đúng, ta có cận dưới $l(2^n - 1) \ge n - 1 + \lceil \lg n \rceil$; xem (17) và (49).)

**30.** $[20]$ Một *dây chuyền cộng-trừ* (*addition-subtraction chain*) có quy tắc $a_i = a_j \pm a_k$ thay cho (2); chiếc máy tính tưởng tượng được mô tả trong nội dung chính có thêm một mã lệnh mới là `SUB`. (Trong thực tế, điều này tương ứng với việc tính $x^n$ bằng cách sử dụng cả phép nhân lẫn phép chia.) Hãy tìm một dây chuyền cộng-trừ, cho một số $n$ nào đó, có ít hơn $l(n)$ bước.

**31.** $[M46]$ (D. H. Lehmer.) Hãy khám phá bài toán cực tiểu hóa $\epsilon q + (r - q)$ trong một dây chuyền cộng (1), trong đó $q$ là số lượng các bước "đơn giản" có $a_i = a_{i-1} + 1$, với một "trọng số" dương nhỏ $\epsilon$ cho trước. (Bài toán này tiến gần hơn đến thực tế đối với nhiều phép tính $x^n$, nếu phép nhân với $x$ đơn giản hơn một phép nhân tổng quát; xem các ứng dụng trong Mục 4.6.2.)

**32.** $[M30]$ (A. C. Yao, F. F. Yao, R. L. Graham.) Gắn "chi phí" $a_j a_k$ cho mỗi bước $a_i = a_j + a_k$ của một dây chuyền cộng (1). Hãy chỉ ra rằng phương pháp nhị phân từ trái sang phải tạo ra một dây chuyền có tổng chi phí nhỏ nhất, đối với mọi số nguyên dương $n$.

**33.** $[15]$ Có bao nhiêu dây chuyền cộng có độ dài $9$ nhận (52) làm đồ thị có hướng rút gọn của chúng?

**34.** $[M23]$ Dây chuyền cộng nhị phân cho $n = 2^{e_0} + \dots + 2^{e_t}$, khi $e_0 > \dots > e_t \ge 0$, là $1, 2, \dots, 2^{e_0 - e_1}, 2^{e_0 - e_1} + 1, \dots, 2^{e_0 - e_2} + 2^{e_1 - e_2}, 2^{e_0 - e_2} + 2^{e_1 - e_2} + 1, \dots, n$. Dây chuyền này tương ứng với phương pháp S-và-X được mô tả ở đầu mục này, trong khi Thuật toán A tương ứng với dây chuyền cộng thu được bằng cách sắp xếp hai dãy $(1, 2, 4, \dots, 2^{e_0})$ và $(2^{e_{t-1}} + 2^{e_t}, 2^{e_{t-2}} + 2^{e_{t-1}} + 2^{e_t}, \dots, n)$ theo thứ tự tăng dần. Chứng minh hoặc bác bỏ: Mỗi dây chuyền cộng trong hai dây chuyền này là một đối ngẫu của dây chuyền kia.

**35.** $[M27]$ Có bao nhiêu dây chuyền cộng không có bước vô dụng tương đương với mỗi dây chuyền cộng được thảo luận trong bài tập 34, khi $e_0 > e_1 + 1$?

<!-- [Vol. 2 | Book Page 485 | PDF Page 497] -->
▶ **36.** $[25]$ (E. G. Straus.) Hãy tìm một cách để tính một *đơn thức* tổng quát $x_1^{n_1} x_2^{n_2} \dots x_m^{n_m}$ trong nhiều nhất là $2\lambda\bigl(\max(n_1, n_2, \dots, n_m)\bigr) + 2^m - m - 1$ phép nhân.

**37.** $[HM30]$ (A. C. Yao.) Gọi $l(n_1, \dots, n_m)$ là độ dài của dây chuyền cộng ngắn nhất chứa $m$ số cho trước $n_1 < \dots < n_m$. Hãy chứng minh rằng $l(n_1, \dots, n_m) \le \lambda(n_m) + m\lambda(n_m)/\lambda\lambda(n_m) + O\bigl(\lambda(n_m)\lambda\lambda\lambda(n_m)/\lambda\lambda(n_m)^2\bigr)$, qua đó tổng quát hóa (25).

**38.** $[M47]$ Giá trị tiệm cận của $l(1, 4, 9, \dots, m^2) - m$, khi $m \to \infty$, theo ký hiệu của bài tập 37 là gì?

▶ **39.** $[M25]$ (J. Olivos, 1979.) Gọi $l([n_1, n_2, \dots, n_m])$ là số lượng phép nhân tối thiểu cần thiết để tính giá trị đơn thức $x_1^{n_1} x_2^{n_2} \dots x_m^{n_m}$ theo nghĩa của bài tập 36, trong đó mỗi $n_i$ là một số nguyên dương. Hãy chứng minh rằng bài toán này tương đương với bài toán của bài tập 37, bằng cách chỉ ra rằng $l([n_1, n_2, \dots, n_m]) = l(n_1, n_2, \dots, n_m) + m - 1$. [*Gợi ý:* Hãy tổng quát hóa phép dựng đồ thị có hướng bằng cách xét các đồ thị có nhiều hơn một đỉnh nguồn.]

▶ **40.** $[M21]$ (J. Olivos.) Tổng quát hóa phương pháp nhân tử và Định lý F, hãy chứng minh rằng
$$l(m_1 n_1 + \dots + m_t n_t) \le l(m_1, \dots, m_t) + l(n_1, \dots, n_t) + t - 1,$$
trong đó $l(n_1, \dots, n_t)$ được định nghĩa ở bài tập 37.

**41.** $[M40]$ (P. Downey, B. Leong, R. Sethi.) Giả sử $G$ là một đồ thị liên thông có $n$ đỉnh $\{1, \dots, n\}$ và $m$ cạnh, trong đó các cạnh nối $u_j$ với $v_j$ với $1 \le j \le m$. Hãy chứng minh rằng $l(1, 2, \dots, 2^{An}, 2^{Au_1} + 2^{Av_1} + 1, \dots, 2^{Au_m} + 2^{Av_m} + 1) = An + m + k$ với mọi $A$ đủ lớn, trong đó $k$ là số lượng đỉnh tối thiểu trong một tập phủ đỉnh (*vertex cover*) của $G$ (cụ thể là một tập hợp chứa hoặc $u_j$ hoặc $v_j$ với mọi $1 \le j \le m$).

**42.** $[M50]$ Liệu $l(2^n - 1) \le n - 1 + l(n)$ có đúng với mọi số nguyên dương $n$ hay không? Dấu bằng có luôn xảy ra không? Liệu $l(n) = l^0(n)$ có đúng không?
