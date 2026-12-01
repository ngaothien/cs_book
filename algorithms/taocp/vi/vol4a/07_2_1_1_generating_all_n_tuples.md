<!-- [Vol. 4A | Book Page 281 | PDF Page 298] -->
<a id="page-281"></a>

# 7.2. SINH TẤT CẢ CÁC KHẢ NĂNG

> *Tất cả đều có mặt hoặc đã rõ lý do vắng mặt, thưa ngài.*  
> — Câu báo cáo quân sự truyền thống của Mỹ

> *Tất cả đều có mặt và chỉnh tề, thưa ngài.*  
> — Câu báo cáo quân sự truyền thống của Anh

## 7.2.1. Sinh các mẫu tổ hợp cơ bản

MỤC TIÊU CỦA CHÚNG TA trong mục này là nghiên cứu các phương pháp duyệt qua tất cả các khả năng trong một vũ trụ tổ hợp nào đó, bởi vì ta thường đối mặt với những bài toán mà việc kiểm tra vét cạn mọi trường hợp là cần thiết hoặc đáng mong muốn. Ví dụ, ta có thể muốn xem xét tất cả các hoán vị của một tập hợp cho trước.

Một số tác giả gọi đây là nhiệm vụ *liệt kê đếm* (enumerating) tất cả các khả năng; nhưng đó chưa hẳn là từ chính xác, bởi vì "liệt kê đếm" (enumeration) thường có nghĩa là ta chỉ đơn thuần muốn *đếm* tổng số trường hợp, chứ không phải thực sự muốn nhìn qua tất cả chúng. Nếu ai đó yêu cầu bạn đếm số hoán vị của $\{1, 2, 3\}$, bạn hoàn toàn có lý khi trả lời rằng đáp số là $3! = 6$; bạn không cần phải đưa ra câu trả lời đầy đủ hơn là $\{123, 132, 213, 231, 312, 321\}$.

Các tác giả khác lại nói về việc *lập danh sách* (listing) tất cả các khả năng; nhưng đó cũng không phải là một từ hay. Không một người tỉnh táo nào lại muốn lập một danh sách gồm $10! = 3{,}628{,}800$ hoán vị của $\{0, 1, 2, 3, 4, 5, 6, 7, 8, 9\}$ bằng cách in chúng ra hàng ngàn tờ giấy, hay thậm chí bằng cách ghi tất cả chúng vào một tệp máy tính. Tất cả những gì ta thực sự muốn là làm cho chúng hiện diện chốc lát trong một cấu trúc dữ liệu nào đó, để một chương trình có thể kiểm tra từng hoán vị một tại mỗi thời điểm.

Vì vậy chúng ta sẽ nói về việc *sinh* (generating) tất cả các đối tượng tổ hợp mà ta cần, và *thăm* (visiting) lần lượt từng đối tượng. Cũng giống như ta đã nghiên cứu các thuật toán duyệt cây trong Mục 2.3.1, nơi mục tiêu là thăm mọi nút của một cây, giờ đây ta chuyển sang các thuật toán duyệt một cách có hệ thống qua một không gian tổ hợp của các khả năng.

> *Hắn đã ghi chúng vào danh sách —*  
> *hắn đã ghi chúng vào danh sách;*  
> *Và sẽ chẳng kẻ nào trong bọn chúng bị bỏ sót —*  
> *sẽ chẳng kẻ nào trong bọn chúng bị bỏ sót.*  
> — WILLIAM S. GILBERT, *The Mikado* (1885)

### 7.2.1.1. Sinh tất cả các bộ $n$

Hãy bắt đầu từ những thứ nhỏ bé, bằng cách xem xét làm thế nào để duyệt qua tất cả $2^n$ xâu bao gồm $n$ chữ số nhị phân. Một cách tương đương, ta muốn thăm tất cả các bộ $n$ phần tử (hay bộ $n$, $n$-tuples) $(a_1, \ldots, a_n)$ trong đó mỗi $a_j$ hoặc bằng $0$ hoặc bằng $1$. Nhiệm vụ này, về bản chất, cũng tương đương với việc kiểm tra tất cả các tập con của một tập hợp cho trước $\{x_1, \ldots, x_n\}$, bởi vì ta có thể nói rằng $x_j$ nằm trong tập con khi và chỉ khi $a_j = 1$.

Tất nhiên một bài toán như vậy có một lời giải đơn giản đến mức nực cười. Tất cả những gì ta cần làm là bắt đầu với số nhị phân $(0\ldots 00)_2 = 0$ và cộng $1$ lặp đi lặp lại cho đến khi đạt tới $(1\ldots 11)_2 = 2^n - 1$. Tuy nhiên, ta sẽ thấy rằng ngay cả bài toán cực kỳ tầm thường này cũng có những điểm thú vị đáng kinh ngạc khi ta đi sâu tìm hiểu nó. Và nghiên cứu của chúng ta về các bộ $n$ sẽ đơm hoa kết trái về sau khi ta chuyển sang việc sinh những kiểu mẫu khó hơn.

<!-- [Vol. 4A | Book Page 282 | PDF Page 299] -->
<a id="page-282"></a>

Trước hết, ta có thể thấy rằng thủ thuật ký hiệu nhị phân mở rộng được sang các kiểu bộ $n$ khác. Chẳng hạn, nếu ta muốn sinh tất cả các bộ $(a_1, \ldots, a_n)$ trong đó mỗi $a_j$ là một trong các chữ số thập phân $\{0, 1, 2, 3, 4, 5, 6, 7, 8, 9\}$, ta có thể chỉ cần đếm từ $(0\ldots 00)_{10} = 0$ đến $(9\ldots 99)_{10} = 10^n - 1$ trong hệ đếm thập phân. Và tổng quát hơn, nếu ta muốn duyệt qua tất cả các trường hợp trong đó

$$0 \le a_j < m_j \qquad \text{với } 1 \le j \le n, \tag{1}$$

nơi các cận trên $m_j$ có thể khác nhau ở các thành phần khác nhau của véc-tơ $(a_1, \ldots, a_n)$, thì nhiệm vụ về cơ bản cũng giống như việc cộng đơn vị lặp đi lặp lại vào số

$$\left[\begin{matrix} a_1, & a_2, & \ldots, & a_n \\ m_1, & m_2, & \ldots, & m_n \end{matrix}\right] \tag{2}$$

trong một hệ đếm cơ số hỗn hợp (mixed-radix number system); xem Phương trình 4.1–(9) và bài tập 4.3.1–9.

Ta cũng nên dừng lại một chút để mô tả quá trình này một cách hình thức hơn:

**Thuật toán M** (*Sinh theo cơ số hỗn hợp*). Thuật toán này thăm tất cả các bộ $n$ thỏa mãn (1), bằng cách cộng $1$ lặp đi lặp lại vào số cơ số hỗn hợp trong (2) cho đến khi xảy ra tràn số. Các biến phụ $a_0$ và $m_0$ được đưa vào để thuận tiện.

- **M1.** [Khởi tạo.] Đặt $a_j \leftarrow 0$ với $0 \le j \le n$, và đặt $m_0 \leftarrow 2$.
- **M2.** [Thăm.] Thăm bộ $n$ $(a_1, \ldots, a_n)$. (Chương trình muốn kiểm tra tất cả các bộ $n$ bây giờ sẽ thực hiện công việc của nó.)
- **M3.** [Chuẩn bị cộng một.] Đặt $j \leftarrow n$.
- **M4.** [Nhớ sang hàng bên nếu cần.] Nếu $a_j = m_j - 1$, đặt $a_j \leftarrow 0$, $j \leftarrow j - 1$, và lặp lại bước này.
- **M5.** [Tăng, trừ khi đã xong.] Nếu $j = 0$, kết thúc thuật toán. Ngược lại đặt $a_j \leftarrow a_j + 1$ và quay lại bước M2. $\blacksquare$

Thuật toán M rất đơn giản và trực tiếp, nhưng ta không nên quên rằng các vòng lặp lồng nhau thậm chí còn đơn giản hơn nữa, khi $n$ là một hằng số khá nhỏ. Khi $n = 4$, chẳng hạn ta có thể viết ra các chỉ thị sau:

$$\begin{aligned}
&\text{Với } a_1 = 0, 1, \ldots, m_1 - 1 \text{ (theo thứ tự này) thực hiện như sau:} \\
&\quad\text{Với } a_2 = 0, 1, \ldots, m_2 - 1 \text{ (theo thứ tự này) thực hiện như sau:} \\
&\quad\quad\text{Với } a_3 = 0, 1, \ldots, m_3 - 1 \text{ (theo thứ tự này) thực hiện như sau:} \\
&\quad\quad\quad\text{Với } a_4 = 0, 1, \ldots, m_4 - 1 \text{ (theo thứ tự này) thực hiện như sau:} \\
&\quad\quad\quad\quad\text{Thăm } (a_1, a_2, a_3, a_4).
\end{aligned} \tag{3}$$

Các chỉ thị này tương đương với Thuật toán M, và chúng dễ dàng được diễn đạt trong bất kỳ ngôn ngữ lập trình nào.

#### Mã nhị phân Gray

Thuật toán M duyệt qua tất cả các bộ $(a_1, \ldots, a_n)$ theo thứ tự từ điển, giống như trong một cuốn từ điển. Nhưng có nhiều tình huống trong đó ta thích thăm các bộ $n$ đó theo một thứ tự nào khác. Cách sắp xếp thay thế nổi tiếng nhất là cái gọi là mã nhị phân Gray (Gray binary code), liệt kê tất cả $2^n$ xâu gồm $n$ bit theo cách sao cho

<!-- [Vol. 4A | Book Page 283 | PDF Page 300] -->
<a id="page-283"></a>

![Hình 30. (a) Mã nhị phân từ điển. (b) Mã nhị phân Gray.](../../assets/vol4a/fig_07_2_1_1_30.png)

chỉ có đúng một bit thay đổi sau mỗi lần, theo một quy luật đơn giản và đều đặn. Ví dụ, mã nhị phân Gray cho $n = 4$ là

$$\begin{gathered}
0000, 0001, 0011, 0010, 0110, 0111, 0101, 0100, \\
1100, 1101, 1111, 1110, 1010, 1011, 1001, 1000.
\end{gathered} \tag{4}$$

Những mã như vậy đặc biệt quan trọng trong các ứng dụng nơi thông tin tương tự (analog) đang được chuyển đổi sang dạng số (digital) hoặc ngược lại. Ví dụ, giả sử ta muốn xác định vị trí hiện tại của mình trên một đĩa quay đã được chia thành 16 hình quạt, sử dụng bốn cảm biến mà mỗi cảm biến phân biệt màu đen với màu trắng. Nếu ta sử dụng thứ tự từ điển để đánh dấu các rãnh từ $0000$ đến $1111$, như trong Hình 30(a), các phép đo sai lệch nghiêm trọng có thể xảy ra tại ranh giới giữa các hình quạt; nhưng mã trong Hình 30(b) không bao giờ cho kết quả đọc tệ.

Mã nhị phân Gray có thể được định nghĩa theo nhiều cách tương đương. Ví dụ, nếu $\Gamma_n$ ký hiệu cho dãy nhị phân Gray gồm các xâu $n$ bit, ta có thể định nghĩa $\Gamma_n$ một cách đệ quy bằng hai quy tắc

$$\begin{aligned}
\Gamma_0 &= \epsilon; \\
\Gamma_{n+1} &= 0\Gamma_n,\;\; 1\Gamma_n^R.
\end{aligned} \tag{5}$$

Ở đây $\epsilon$ ký hiệu xâu rỗng, $0\Gamma_n$ ký hiệu dãy $\Gamma_n$ với chữ số $0$ được ghép thêm vào đầu mỗi xâu, và $1\Gamma_n^R$ ký hiệu dãy $\Gamma_n$ theo *thứ tự ngược lại* với chữ số $1$ được ghép thêm vào đầu mỗi xâu. Vì xâu cuối cùng của $\Gamma_n$ bằng xâu đầu tiên của $\Gamma_n^R$, nên nhìn vào (5) ta thấy rõ ràng rằng có đúng một bit thay đổi ở mỗi bước của $\Gamma_{n+1}$ nếu $\Gamma_n$ có cùng tính chất đó.

Một cách khác để định nghĩa dãy $\Gamma_n = g(0), g(1), \ldots, g(2^n - 1)$ là đưa ra một công thức tường minh cho các phần tử riêng lẻ $g(k)$ của nó. Thật vậy, vì $\Gamma_{n+1}$ bắt đầu bằng $0\Gamma_n$, nên dãy vô hạn

$$\begin{aligned}
\Gamma_\infty &= g(0), g(1), g(2), g(3), g(4), \ldots \\
&= (0)_2, (1)_2, (11)_2, (10)_2, (110)_2, \ldots
\end{aligned} \tag{6}$$

là một hoán vị của tất cả các số nguyên không âm, nếu ta coi mỗi xâu gồm các số $0$ và $1$ như một số nguyên nhị phân với các số $0$ tùy ý ở đầu. Khi đó $\Gamma_n$ bao gồm $2^n$ phần tử đầu tiên của (6), được chuyển đổi thành các xâu $n$ bit bằng cách chèn thêm các số $0$ vào bên trái nếu cần.

<!-- [Vol. 4A | Book Page 284 | PDF Page 301] -->
<a id="page-284"></a>

Khi $k = 2^n + r$, trong đó $0 \le r < 2^n$, hệ thức (5) cho ta biết rằng $g(k)$ bằng $2^n + g(2^n - 1 - r)$. Do đó ta có thể chứng minh bằng quy nạp theo $n$ rằng số nguyên $k$ có biểu diễn nhị phân $(\ldots b_2 b_1 b_0)_2$ có số nhị phân Gray tương đương $g(k)$ với biểu diễn $(\ldots a_2 a_1 a_0)_2$, trong đó

$$a_j = b_j \oplus b_{j+1}, \qquad \text{với } j \ge 0. \tag{7}$$

(Xem bài tập 6.) Ví dụ, $g\bigl((111001000011)_2\bigr) = (100101100010)_2$. Ngược lại, nếu biết $g(k) = (\ldots a_2 a_1 a_0)_2$, ta có thể tìm $k = (\ldots b_2 b_1 b_0)_2$ bằng cách giải ngược hệ phương trình (7), thu được

$$b_j = a_j \oplus a_{j+1} \oplus a_{j+2} \oplus \cdots, \qquad \text{với } j \ge 0; \tag{8}$$

tổng vô hạn này thực ra là hữu hạn bởi vì $a_{j+t} = 0$ với mọi $t$ đủ lớn.

Một trong nhiều hệ quả dễ chịu của Phương trình (7) là $g(k)$ có thể được tính rất dễ dàng bằng số học thao tác bit:

$$g(k) = k \oplus \lfloor k/2 \rfloor. \tag{9}$$

Tương tự, hàm ngược trong (8) thỏa mãn

$$g^{[-1]}(l) = l \oplus \lfloor l/2 \rfloor \oplus \lfloor l/4 \rfloor \oplus \cdots; \tag{10}$$

tuy nhiên, hàm này đòi hỏi nhiều tính toán hơn (xem bài tập 7.1.3–117). Ta cũng có thể suy ra từ (7) rằng, nếu $k$ và $k'$ là hai số nguyên không âm bất kỳ, thì

$$g(k \oplus k') = g(k) \oplus g(k'). \tag{11}$$

Một hệ quả nữa là mã nhị phân Gray $(n+1)$ bit có thể được viết dưới dạng

$$\Gamma_{n+1} = 0\Gamma_n,\;\; (0\Gamma_n) \oplus 110\ldots 0;$$

quy luật này hiện rõ, chẳng hạn, trong (4). So sánh với (5), ta thấy rằng việc đảo ngược thứ tự của mã nhị phân Gray tương đương với việc lấy bù bit đầu tiên:

$$\Gamma_n^R = \Gamma_n \oplus 1\overbrace{0\ldots 0}^{n-1}, \quad\text{cũng được viết là } \Gamma_n \oplus 10^{n-1}. \tag{12}$$

Các bài tập dưới đây chỉ ra rằng hàm $g(k)$ được định nghĩa trong (7), và hàm ngược $g^{[-1]}$ của nó được định nghĩa trong (8), có nhiều tính chất và ứng dụng thú vị hơn nữa. Đôi khi ta coi chúng là các hàm biến các xâu nhị phân thành các xâu nhị phân; vào những lúc khác ta lại coi chúng là các hàm từ các số nguyên sang các số nguyên, thông qua ký hiệu nhị phân, với các số không ở đầu không quan trọng.

Mã nhị phân Gray được đặt theo tên của Frank Gray, một nhà vật lý nổi tiếng nhờ việc giúp phát minh ra phương pháp được sử dụng suốt một thời gian dài cho truyền hình màu tương thích [*Bell System Tech. J.* **13** (1934), 464–515]. Ông đã phát minh ra $\Gamma_n$ cho các ứng dụng điều chế xung mã (pulse code modulation), một phương pháp truyền tương tự cho tín hiệu số [xem *Bell System Tech. J.* **30** (1951), 38–40; *U.S. Patent 2632058* (17/3/1953); W. R. Bennett, *Introduction to Signal Transmission* (1971), 238–240]. Nhưng ý tưởng về "mã nhị phân Gray" đã được biết đến từ lâu trước khi ông làm việc về nó; ví dụ, nó đã xuất hiện trong *U.S. Patent 2307868* của George Stibitz (12/1/1943). Đáng chú ý hơn, $\Gamma_5$ đã được sử dụng trong một cỗ máy điện báo được trình diễn vào năm 1878 bởi Émile Baudot, người mà tên tuổi về sau được đặt cho thuật ngữ "baud". Vào

<!-- [Vol. 4A | Book Page 285 | PDF Page 302] -->
<a id="page-285"></a>

khoảng cùng thời gian đó, một mã tương tự nhưng ít tính hệ thống hơn cho điện báo đã được phát minh độc lập bởi Otto Schäffler [xem *Journal Télégraphique* **4** (1878), 252–253; *Annales Télégraphiques* **6** (1879), 361, 382–383].\*

Trên thực tế, mã nhị phân Gray đã hiện diện ngầm trong một trò chơi kinh điển làm say mê con người qua nhiều thế kỷ, ngày nay thường được biết đến với tên gọi "trò chơi tháo vòng Trung Hoa" (Chinese ring puzzle) trong tiếng Anh (ở Việt Nam thường gọi là trò chơi Cửu liên hoàn), mặc dù người Anh trước đây từng gọi nó là "tiring irons." Hình 31 cho thấy một ví dụ gồm bảy vòng. Thử thách đặt ra là tháo các vòng ra khỏi thanh sắt, và các vòng được móc nối đan vào nhau theo cách sao cho chỉ có hai kiểu nước đi cơ bản là khả dĩ (mặc dù điều này có thể không nhận ra ngay lập tức từ hình minh họa):

- a) Vòng ngoài cùng bên phải có thể được tháo ra hoặc lắp vào bất cứ lúc nào;
- b) Bất kỳ vòng nào khác có thể được tháo ra hoặc lắp vào khi và chỉ khi vòng ngay bên phải nó đang nằm trên thanh sắt và tất cả các vòng ở bên phải vòng đó đều đã được tháo ra khỏi thanh.

Ta có thể biểu diễn trạng thái hiện tại của trò chơi bằng ký hiệu nhị phân, viết $1$ nếu một vòng đang nằm trên thanh sắt và $0$ nếu nó đã được tháo khỏi thanh; như vậy Hình 31 cho thấy các vòng đang ở trạng thái $1011000$. (Vòng thứ hai tính từ bên trái được mã hóa là $0$, bởi vì nó nằm hoàn toàn phía trên thanh sắt.)

![Hình 31. Trò chơi tháo vòng Trung Hoa (Cửu liên hoàn).](../../assets/vol4a/fig_07_2_1_1_31.png)

Một vị thẩm phán người Pháp tên là Louis Gros đã chứng minh một mối liên hệ tường minh giữa trò chơi tháo vòng Trung Hoa và các số nhị phân, trong một cuốn sách nhỏ có tựa đề *Théorie du Baguenodier* [nguyên văn] (Lyon: Aimé Vingtrinier, 1872) được xuất bản ẩn danh. Nếu các vòng đang ở trạng thái $a_{n-1}\ldots a_0$, và nếu ta định nghĩa số nhị phân $k = (b_{n-1}\ldots b_0)_2$ bằng Phương trình (8), ông đã chỉ ra rằng cần và đủ đúng $k$ bước nữa để giải xong trò chơi. Như vậy Gros mới là người phát minh thực sự của mã nhị phân Gray.

> *Chắc chắn không một ngôi nhà nào nên thiếu vắng*  
> *trò chơi trí tuệ hấp dẫn, giàu tính lịch sử và bổ ích này.*  
> — HENRY E. DUDENEY (1901)

Khi các vòng ở bất kỳ trạng thái nào khác ngoài $00\ldots 0$ hoặc $10\ldots 0$, có đúng hai nước đi là khả dĩ, một nước thuộc kiểu (a) và một nước thuộc kiểu (b). Chỉ một trong hai nước đi này tiến về phía đích mong muốn; nước đi kia là một bước lùi sẽ cần phải được hoàn tác. Một nước đi kiểu (a) làm thay đổi $k$ thành $k \oplus 1$; do đó ta muốn thực hiện nó khi $k$ lẻ, vì điều này sẽ làm giảm $k$. Một nước đi kiểu (b) từ một vị trí kết thúc bằng $(10^{j-1})_2$ với $1 \le j < n$ làm thay đổi $k$ thành $k \oplus (1^{j+1})_2 = k \oplus (2^{j+1} - 1)$. [Trong công thức này '$1^{j+1}$' biểu thị $j+1$ lần lặp lại chữ số '$1$', nhưng '$2^{j+1}$' ký hiệu một lũy thừa của $2$.] Khi

---
\* Một số tác giả đã khẳng định rằng mã Gray được phát minh bởi Elisha Gray, người đã phát triển một máy điện báo in cùng thời điểm với Baudot và Schäffler. Những khẳng định như vậy là không đúng sự thật, mặc dù Elisha quả thực đã chịu thiệt thòi bất công liên quan đến quyền ưu tiên phát minh ra điện thoại [xem L. W. Taylor, *Amer. Physics Teacher* **5** (1937), 243–251].

<!-- [Vol. 4A | Book Page 286 | PDF Page 303] -->
<a id="page-286"></a>

$k$ chẵn, ta muốn $k \oplus (2^{j+1} - 1)$ bằng $k - 1$, điều đó có nghĩa là $k$ phải là bội số của $2^j$ nhưng không phải là bội số của $2^{j+1}$; nói cách khác,

$$j = \rho(k), \tag{13}$$

trong đó $\rho$ là "hàm thước kẻ" (ruler function) của Phương trình 7.1.3–(44). Do đó các vòng tuân theo một quy luật đẹp đẽ khi trò chơi được giải đúng cách: Nếu ta đánh số chúng là $0, 1, \ldots, n - 1$ (bắt đầu từ đầu tự do), thì dãy các nước đi lắp vòng vào hoặc tháo vòng ra khỏi thanh sắt là dãy các số kết thúc bằng $\ldots, \rho(4), \rho(3), \rho(2), \rho(1)$.

Đi ngược lại, lần lượt lắp các vòng vào hoặc tháo ra cho đến khi đạt tới trạng thái cuối cùng $10\ldots 0$ (mà như John Wallis đã nhận xét vào năm 1693, còn khó đạt tới hơn cả trạng thái tưởng chừng khó hơn là $11\ldots 1$), mang lại cho ta một thuật toán đếm trong mã nhị phân Gray:

**Thuật toán G** (*Sinh nhị phân Gray*). Thuật toán này thăm tất cả các bộ $n$ nhị phân $(a_{n-1}, \ldots, a_1, a_0)$ bằng cách bắt đầu với $(0, \ldots, 0, 0)$ và chỉ thay đổi một bit tại mỗi thời điểm, đồng thời duy trì một bit chẵn lẻ $a_\infty$ sao cho

$$a_\infty = a_{n-1} \oplus \cdots \oplus a_1 \oplus a_0. \tag{14}$$

Nó lần lượt lấy bù các bit $\rho(1), \rho(2), \rho(3), \ldots, \rho(2^n - 1)$ rồi dừng lại.

- **G1.** [Khởi tạo.] Đặt $a_j \leftarrow 0$ với $0 \le j < n$; đồng thời đặt $a_\infty \leftarrow 0$.
- **G2.** [Thăm.] Thăm bộ $n$ $(a_{n-1}, \ldots, a_1, a_0)$.
- **G3.** [Đổi tính chẵn lẻ.] Đặt $a_\infty \leftarrow 1 - a_\infty$.
- **G4.** [Chọn $j$.] Nếu $a_\infty = 1$, đặt $j \leftarrow 0$. Ngược lại lấy $j \ge 1$ là giá trị nhỏ nhất sao cho $a_{j-1} = 1$. (Sau lần thứ $k$ ta thực hiện bước này, $j = \rho(k)$.)
- **G5.** [Lấy bù tọa độ $j$.] Kết thúc nếu $j = n$; ngược lại đặt $a_j \leftarrow 1 - a_j$ và quay lại G2. $\blacksquare$

Bit chẵn lẻ $a_\infty$ trở nên rất tiện dụng nếu ta đang tính một tổng như

$$\begin{gathered}
X_{000} - X_{001} - X_{010} + X_{011} - X_{100} + X_{101} + X_{110} - X_{111} \\
\text{hoặc} \qquad X_\emptyset - X_a - X_b + X_{ab} - X_c + X_{ac} + X_{bc} - X_{abc},
\end{gathered}$$

trong đó dấu phụ thuộc vào tính chẵn lẻ của một xâu nhị phân hoặc số phần tử trong một tập con. Những tổng như vậy xuất hiện thường xuyên trong các công thức "bao hàm-loại trừ" chẳng hạn như Phương trình 1.3.3–(29). Bit chẵn lẻ cũng cần thiết vì lý do hiệu năng: Nếu không có nó, ta không thể dễ dàng chọn giữa hai cách xác định $j$, vốn tương ứng với việc thực hiện nước đi kiểu (a) hoặc kiểu (b) trong trò chơi tháo vòng Trung Hoa. Nhưng đặc điểm quan trọng nhất của Thuật toán G là bước G5 chỉ thực hiện một thay đổi tọa độ duy nhất. Do đó thường chỉ cần một thay đổi đơn giản đối với các số hạng $X$ mà ta đang lấy tổng, hoặc đối với bất kỳ cấu trúc nào khác mà ta quan tâm khi thăm mỗi bộ $n$.

> *Tất nhiên, không thể loại bỏ hoàn toàn sự nhập nhằng ở chữ số có trọng số thấp nhất*  
> *ngoại trừ bằng một kế hoạch giống như kế hoạch mà người ta đồn rằng ngành đường sắt Ireland từng áp dụng*  
> *là tháo bỏ toa cuối cùng của mọi đoàn tàu*  
> *vì nó quá dễ bị hư hại khi va chạm.*  
> — G. R. STIBITZ và J. A. LARRIVEE, *Mathematics and Computers* (1957)

<!-- [Vol. 4A | Book Page 287 | PDF Page 304] -->
<a id="page-287"></a>

![Hình 32. Các hàm Walsh w_k(x) với 0 <= k < 8, cùng các hàm lượng giác tương tự sqrt(2) cos(k pi x) được hiển thị màu xám để so sánh.](../../assets/vol4a/fig_07_2_1_1_32.png)

Một tính chất then chốt khác của mã nhị phân Gray đã được khám phá bởi J. L. Walsh trong mối liên hệ với một dãy hàm quan trọng ngày nay được gọi là *các hàm Walsh* [xem *Amer. J. Math.* **45** (1923), 5–24]. Đặt $w_0(x) = 1$ với mọi số thực $x$, và

$$w_k(x) = (-1)^{\lfloor 2x \rfloor \lceil k/2 \rceil} w_{\lfloor k/2 \rfloor}(2x), \qquad \text{với } k > 0. \tag{15}$$

Ví dụ, $w_1(x) = (-1)^{\lfloor 2x \rfloor}$ đổi dấu bất cứ khi nào $x$ là một số nguyên hoặc một số nguyên cộng với $\frac{1}{2}$. Từ đó suy ra rằng $w_k(x) = w_k(x + 1)$ với mọi $k$, và $w_k(x) = \pm 1$ với mọi $x$. Đáng chú ý hơn, $w_k(0) = 1$ và $w_k(x)$ *có đúng $k$ lần đổi dấu trong khoảng $(0 \mathinner{.\,.} 1)$*, sao cho nó tiến tới $(-1)^k$ khi $x$ tiến tới $1$ từ bên trái. Do đó $w_k(x)$ có hành vi khá giống với một hàm lượng giác $\cos k\pi x$ hoặc $\sin k\pi x$, và ta có thể biểu diễn các hàm khác như một tổ hợp tuyến tính của các hàm Walsh theo cách rất giống như khi chúng được biểu diễn truyền thống dưới dạng chuỗi Fourier. Sự kiện này, cùng với bản chất rời rạc đơn giản của $w_k(x)$, làm cho các hàm Walsh cực kỳ hữu ích trong các tính toán máy tính liên quan đến truyền thông tin, xử lý ảnh, và nhiều ứng dụng khác.

Hình 32 hiển thị tám hàm Walsh đầu tiên cùng với những người anh em họ lượng giác của chúng. Các kỹ sư thường gọi $w_k(x)$ là hàm Walsh có *tần thứ* (sequency) $k$, tương tự với sự kiện $\cos k\pi x$ và $\sin k\pi x$ có *tần số* (frequency) $k/2$. [Xem, ví dụ, cuốn sách *Sequency Theory: Foundations and Applications* (New York: Academic Press, 1977), của H. F. Harmuth.]

<!-- [Vol. 4A | Book Page 288 | PDF Page 305] -->
<a id="page-288"></a>

Mặc dù Phương trình (15) thoạt nhìn có vẻ đáng gờm, nó thực chất lại cung cấp một cách dễ dàng để thấy bằng quy nạp lý do tại sao $w_k(x)$ có đúng $k$ lần đổi dấu như đã khẳng định. Nếu $k$ chẵn, giả sử $k = 2l$, ta có $w_{2l}(x) = w_l(2x)$ với $0 \le x < \frac{1}{2}$; hiệu ứng chỉ đơn giản là nén hàm $w_l(x)$ vào một nửa không gian, do đó $w_{2l}(x)$ đã tích lũy được $l$ lần đổi dấu tính đến lúc này. Sau đó $w_{2l}(x) = (-1)^l w_l(2x) = (-1)^l w_l(2x - 1)$ trong khoảng $\frac{1}{2} \le x < 1$; điều này nối thêm một bản sao nữa của $w_l(2x)$, lật dấu nếu cần để tránh sự đổi dấu tại $x = \frac{1}{2}$. Hàm $w_{2l+1}(x)$ cũng tương tự, nhưng nó *ép buộc* phải có một lần đổi dấu khi $x = \frac{1}{2}$.

Điều này có liên quan gì đến mã nhị phân Gray? Walsh đã khám phá ra rằng tất cả các hàm của ông đều có thể được biểu diễn gọn gàng theo các hàm đơn giản hơn được gọi là *các hàm Rademacher* [Hans Rademacher, *Math. Annalen* **87** (1922), 112–138],

$$r_k(x) = (-1)^{\lfloor 2^k x \rfloor}, \tag{16}$$

nhận giá trị $(-1)^{c_{-k}}$ khi $(\ldots c_2 c_1 c_0 . c_{-1} c_{-2}\ldots)_2$ là biểu diễn nhị phân của $x$. Thật vậy, ta có $w_1(x) = r_1(x)$, $w_2(x) = r_1(x)r_2(x)$, $w_3(x) = r_2(x)$, và tổng quát

$$w_k(x) = \prod_{j\ge 0} r_{j+1}(x)^{b_j \oplus b_{j+1}} \qquad \text{khi } k = (\ldots b_2 b_1 b_0)_2. \tag{17}$$

(Xem bài tập 33.) Như vậy số mũ của $r_{j+1}(x)$ trong $w_k(x)$ là bit thứ $j$ của số nhị phân Gray $g(k)$, theo (7), và ta có

$$w_k(x) = r_{\rho(k)+1}(x)\, w_{k-1}(x), \qquad \text{với } k > 0. \tag{18}$$

Phương trình (17) kéo theo công thức tiện lợi

$$w_k(x) w_{k'}(x) = w_{k \oplus k'}(x), \tag{19}$$

đơn giản hơn nhiều so với các công thức tích tương ứng cho sin và cosin. Đẳng thức này suy ra dễ dàng bởi vì $r_j(x)^2 = 1$ với mọi $j$ và $x$, do đó $r_j(x)^{a \oplus b} = r_j(x)^{a+b}$. Đặc biệt, nó hàm ý rằng $w_k(x)$ *trực giao* với $w_{k'}(x)$ khi $k \ne k'$, theo nghĩa là giá trị trung bình của $w_k(x) w_{k'}(x)$ bằng không. Ta cũng có thể sử dụng (17) để định nghĩa $w_k(x)$ cho các giá trị phân số của $k$ như $1/2$ hoặc $13/8$.

*Biến đổi Walsh* (Walsh transform) của $2^n$ số $(X_0, \ldots, X_{2^n-1})$ là véc-tơ được xác định bởi phương trình $(x_0, \ldots, x_{2^n-1})^T = W_n(X_0, \ldots, X_{2^n-1})^T$, trong đó $W_n$ là ma trận $2^n \times 2^n$ có phần tử $w_j(k/2^n)$ ở hàng $j$ và cột $k$, với $0 \le j, k < 2^n$. Ví dụ, Hình 32 cho ta biết rằng biến đổi Walsh khi $n = 3$ là

$$\begin{pmatrix}
x_{000} \\ x_{001} \\ x_{010} \\ x_{011} \\ x_{100} \\ x_{101} \\ x_{110} \\ x_{111}
\end{pmatrix} = \begin{pmatrix}
1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 \\
1 & 1 & 1 & 1 & \bar{1} & \bar{1} & \bar{1} & \bar{1} \\
1 & 1 & \bar{1} & \bar{1} & \bar{1} & \bar{1} & 1 & 1 \\
1 & 1 & \bar{1} & \bar{1} & 1 & 1 & \bar{1} & \bar{1} \\
1 & \bar{1} & \bar{1} & 1 & 1 & \bar{1} & \bar{1} & 1 \\
1 & \bar{1} & \bar{1} & 1 & \bar{1} & 1 & 1 & \bar{1} \\
1 & \bar{1} & 1 & \bar{1} & \bar{1} & 1 & \bar{1} & 1 \\
1 & \bar{1} & 1 & \bar{1} & 1 & \bar{1} & 1 & \bar{1}
\end{pmatrix} \begin{pmatrix}
X_{000} \\ X_{001} \\ X_{010} \\ X_{011} \\ X_{100} \\ X_{101} \\ X_{110} \\ X_{111}
\end{pmatrix}. \tag{20}$$

<!-- [Vol. 4A | Book Page 289 | PDF Page 306] -->
<a id="page-289"></a>

(Ở đây $\bar{1}$ viết thay cho $-1$, và các chỉ số dưới được coi một cách thuận tiện như các xâu nhị phân $000$–$111$ thay vì các số nguyên $0$–$7$.) *Biến đổi Hadamard* (Hadamard transform) được định nghĩa tương tự, nhưng với ma trận $H_n$ thay cho $W_n$, trong đó $H_n$ có $(-1)^{j\cdot k}$ ở hàng $j$ và cột $k$; ở đây '$j \cdot k$' ký hiệu tích vô hướng $a_{n-1}b_{n-1} + \cdots + a_0 b_0$ của các biểu diễn nhị phân $j = (a_{n-1}\ldots a_0)_2$ và $k = (b_{n-1}\ldots b_0)_2$. Ví dụ, biến đổi Hadamard với $n = 3$ là

$$\begin{pmatrix}
x'_{000} \\ x'_{001} \\ x'_{010} \\ x'_{011} \\ x'_{100} \\ x'_{101} \\ x'_{110} \\ x'_{111}
\end{pmatrix} = \begin{pmatrix}
1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 \\
1 & \bar{1} & 1 & \bar{1} & 1 & \bar{1} & 1 & \bar{1} \\
1 & 1 & \bar{1} & \bar{1} & 1 & 1 & \bar{1} & \bar{1} \\
1 & \bar{1} & \bar{1} & 1 & 1 & \bar{1} & \bar{1} & 1 \\
1 & 1 & 1 & 1 & \bar{1} & \bar{1} & \bar{1} & \bar{1} \\
1 & \bar{1} & 1 & \bar{1} & \bar{1} & 1 & \bar{1} & 1 \\
1 & 1 & \bar{1} & \bar{1} & \bar{1} & \bar{1} & 1 & 1 \\
1 & \bar{1} & \bar{1} & 1 & \bar{1} & 1 & 1 & \bar{1}
\end{pmatrix} \begin{pmatrix}
X_{000} \\ X_{001} \\ X_{010} \\ X_{011} \\ X_{100} \\ X_{101} \\ X_{110} \\ X_{111}
\end{pmatrix}. \tag{21}$$

Đây chính là biến đổi Fourier rời rạc trên một khối lập phương $n$ chiều, Phương trình 4.6.4–(38), và ta có thể tính nó một cách nhanh chóng "tại chỗ" bằng cách điều chỉnh phương pháp của Yates đã được thảo luận trong Mục 4.6.4:

| Đã cho | Bước một | Bước hai | Bước ba |
|:---:|:---:|:---:|:---:|
| $X_{000}$ | $X_{000}+X_{001}$ | $X_{000}+X_{001}+X_{010}+X_{011}$ | $X_{000}+X_{001}+X_{010}+X_{011}+X_{100}+X_{101}+X_{110}+X_{111}$ |
| $X_{001}$ | $X_{000}-X_{001}$ | $X_{000}-X_{001}+X_{010}-X_{011}$ | $X_{000}-X_{001}+X_{010}-X_{011}+X_{100}-X_{101}+X_{110}-X_{111}$ |
| $X_{010}$ | $X_{010}+X_{011}$ | $X_{000}+X_{001}-X_{010}-X_{011}$ | $X_{000}+X_{001}-X_{010}-X_{011}+X_{100}+X_{101}-X_{110}-X_{111}$ |
| $X_{011}$ | $X_{010}-X_{011}$ | $X_{000}-X_{001}-X_{010}+X_{011}$ | $X_{000}-X_{001}-X_{010}+X_{011}+X_{100}-X_{101}-X_{110}+X_{111}$ |
| $X_{100}$ | $X_{100}+X_{101}$ | $X_{100}+X_{101}+X_{110}+X_{111}$ | $X_{000}+X_{001}+X_{010}+X_{011}-X_{100}-X_{101}-X_{110}-X_{111}$ |
| $X_{101}$ | $X_{100}-X_{101}$ | $X_{100}-X_{101}+X_{110}-X_{111}$ | $X_{000}-X_{001}+X_{010}-X_{011}-X_{100}+X_{101}-X_{110}+X_{111}$ |
| $X_{110}$ | $X_{110}+X_{111}$ | $X_{100}+X_{101}-X_{110}-X_{111}$ | $X_{000}+X_{001}-X_{010}-X_{011}-X_{100}-X_{101}+X_{110}+X_{111}$ |
| $X_{111}$ | $X_{110}-X_{111}$ | $X_{100}-X_{101}-X_{110}+X_{111}$ | $X_{000}-X_{001}-X_{010}+X_{011}-X_{100}+X_{101}+X_{110}-X_{111}$ |

Lưu ý rằng các hàng của $H_3$ là một hoán vị của các hàng của $W_3$. Điều này đúng trong trường hợp tổng quát, do đó ta có thể thu được biến đổi Walsh bằng cách hoán vị các phần tử của biến đổi Hadamard. Bài tập 36 thảo luận chi tiết vấn đề này.

#### Chạy nhanh hơn

Khi duyệt qua $2^n$ khả năng, ta thường muốn giảm thời gian tính toán càng nhiều càng tốt. Thuật toán G chỉ cần lấy bù một bit $a_j$ cho mỗi lần thăm $(a_{n-1}, \ldots, a_0)$, nhưng nó lại lặp trong bước G4 khi chọn một giá trị thích hợp của $j$. Một cách tiếp cận khác đã được đề xuất bởi Gideon Ehrlich [*JACM* **20** (1973), 500–513], người đã đưa ra khái niệm sinh tổ hợp *phi vòng lặp* (loopless): Với một thuật toán phi vòng lặp, số lượng phép toán được thực hiện giữa các lần thăm liên tiếp bắt buộc phải bị chặn trước, để không bao giờ có sự chờ đợi lâu trước khi một mẫu mới được sinh ra.

Ta đã học một số thủ thuật trong Mục 7.1.3 về những cách nhanh chóng để xác định số lượng chữ số $0$ ở đầu hoặc ở cuối trong một số nhị phân. Các phương pháp đó có thể được sử dụng trong bước G4 để biến Thuật toán G thành phi vòng lặp, giả sử rằng $n$ không lớn một cách vô lý. Nhưng phương pháp của Ehrlich lại khá khác biệt, và linh hoạt hơn nhiều, vì vậy nó cung cấp cho chúng ta một vũ khí mới trong kho kỹ thuật tính toán hiệu quả. Dưới đây là cách áp dụng phương pháp của ông để sinh các bộ $n$ nhị phân [xem Bitner, Ehrlich, và Reingold, *CACM* **19** (1976), 517–521]:

<!-- [Vol. 4A | Book Page 290 | PDF Page 307] -->
<a id="page-290"></a>

**Thuật toán L** (*Sinh nhị phân Gray phi vòng lặp*). Thuật toán này, giống như Thuật toán G, thăm tất cả các bộ $n$ nhị phân $(a_{n-1}, \ldots, a_0)$ theo thứ tự của mã nhị phân Gray. Nhưng thay vì duy trì một bit chẵn lẻ, nó sử dụng một mảng gồm "các con trỏ tiêu điểm" (focus pointers) $(f_n, \ldots, f_0)$, có ý nghĩa được thảo luận dưới đây.

- **L1.** [Khởi tạo.] Đặt $a_j \leftarrow 0$ và $f_j \leftarrow j$ với $0 \le j < n$; đồng thời đặt $f_n \leftarrow n$. (Một thuật toán phi vòng lặp được phép có các vòng lặp trong bước khởi tạo của nó, miễn là việc thiết lập ban đầu đủ hiệu quả; suy cho cùng, mọi chương trình đều cần được nạp và khởi chạy.)
- **L2.** [Thăm.] Thăm bộ $n$ $(a_{n-1}, \ldots, a_1, a_0)$.
- **L3.** [Chọn $j$.] Đặt $j \leftarrow f_0$, $f_0 \leftarrow 0$. (Nếu đây là lần thứ $k$ ta thực hiện bước hiện tại, thì bây giờ $j$ bằng $\rho(k)$.) Kết thúc nếu $j = n$; ngược lại đặt $f_j \leftarrow f_{j+1}$ và $f_{j+1} \leftarrow j + 1$.
- **L4.** [Lấy bù tọa độ $j$.] Đặt $a_j \leftarrow 1 - a_j$ và quay lại L2. $\blacksquare$

Ví dụ, quá trình tính toán diễn ra như sau khi $n = 4$. Các phần tử $a_j$ được gạch chân trong bảng này nếu bit tương ứng $b_j$ bằng $1$ trong xâu nhị phân $b_3 b_2 b_1 b_0$ sao cho $a_3 a_2 a_1 a_0 = g(b_3 b_2 b_1 b_0)$:

$$\begin{array}{rcccccccccccccccc}
a_3 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \underline{1} & \underline{1} & \underline{1} & \underline{1} & \underline{1} & \underline{1} & \underline{1} & \underline{1} \\
a_2 & 0 & 0 & 0 & 0 & \underline{1} & \underline{1} & \underline{1} & \underline{1} & 1 & 1 & 1 & 1 & \underline{0} & \underline{0} & \underline{0} & \underline{0} \\
a_1 & 0 & 0 & \underline{1} & \underline{1} & 1 & 1 & \underline{0} & \underline{0} & 0 & 0 & \underline{1} & \underline{1} & 1 & 1 & \underline{0} & \underline{0} \\
a_0 & 0 & \underline{1} & 1 & \underline{0} & 0 & \underline{1} & 1 & \underline{0} & 0 & \underline{1} & 1 & \underline{0} & 0 & \underline{1} & 1 & \underline{0} \\[3pt]
f_3 & 3 & 3 & 3 & 3 & 3 & 3 & 3 & 3 & 4 & 4 & 4 & 4 & 3 & 3 & 3 & 3 \\
f_2 & 2 & 2 & 2 & 2 & 3 & 3 & 2 & 2 & 2 & 2 & 2 & 2 & 4 & 4 & 2 & 2 \\
f_1 & 1 & 1 & 2 & 1 & 1 & 1 & 3 & 1 & 1 & 1 & 2 & 1 & 1 & 1 & 4 & 1 \\
f_0 & 0 & 1 & 0 & 2 & 0 & 1 & 0 & 3 & 0 & 1 & 0 & 2 & 0 & 1 & 0 & 4
\end{array}$$

Mặc dù số nhị phân $k = (b_{n-1}\ldots b_0)_2$ không bao giờ xuất hiện tường minh trong Thuật toán L, các con trỏ tiêu điểm $f_j$ biểu diễn ngầm nó theo một cách khéo léo, để ta có thể liên tục tạo ra $g(k) = (a_{n-1}\ldots a_0)_2$ bằng cách lấy bù bit $a_{\rho(k)}$ đúng như cần thiết. Ta hãy nói rằng $a_j$ là *thụ động* (passive) khi nó được gạch chân, và *tích cực* (active) trong trường hợp ngược lại. Khi đó các con trỏ tiêu điểm thỏa mãn các hệ thức bất biến sau đây:

1. Nếu $a_j$ thụ động và $a_{j-1}$ tích cực, thì $f_j$ là chỉ số nhỏ nhất $j' > j$ sao cho $a_{j'}$ tích cực. (Các bit $a_n$ và $a_{-1}$ được coi là tích cực đối với quy tắc này, mặc dù chúng không thực sự hiện diện trong thuật toán.)
2. Ngược lại $f_j = j$.

Như vậy, phần tử ngoài cùng bên phải $a_j$ của một khối các phần tử thụ động $a_{i-1}\ldots a_{j+1} a_j$, với các chỉ số giảm dần, có tiêu điểm $f_j$ trỏ tới phần tử $a_i$ nằm ngay bên trái của khối đó. Tất cả các phần tử $a_j$ khác đều có $f_j$ trỏ tới chính chúng.

Theo các thuật ngữ này, hai phép toán đầu tiên '$j \leftarrow f_0$, $f_0 \leftarrow 0$' trong bước L3 tương đương với việc nói, "Đặt $j$ bằng chỉ số của phần tử tích cực ngoài cùng bên phải, và kích hoạt tất cả các phần tử nằm bên phải $a_j$." Lưu ý rằng nếu $f_0 = 0$, phép toán $f_0 \leftarrow 0$ là dư thừa; nhưng nó không gây hại gì. Hai phép toán còn lại của L3, '$f_j \leftarrow f_{j+1}$, $f_{j+1} \leftarrow j + 1$', tương đương với việc nói, "Làm cho $a_j$ trở nên thụ động," bởi vì ta biết rằng cả $a_j$ và $a_{j-1}$ đều đang tích cực tại thời điểm này trong quá trình tính toán.

<!-- [Vol. 4A | Book Page 291 | PDF Page 308] -->
<a id="page-291"></a>

(Một lần nữa phép toán $f_{j+1} \leftarrow j + 1$ có thể dư thừa một cách vô hại.) Do đó hiệu ứng tổng hợp của việc kích hoạt và thụ động hóa tương đương với việc đếm trong ký hiệu nhị phân, giống như trong Thuật toán M, với các bit $1$ là thụ động và các bit $0$ là tích cực.

Thuật toán L nhanh đến mức gần như chớp nhoáng, bởi vì nó chỉ thực hiện năm phép gán và một phép kiểm tra kết thúc giữa mỗi lần thăm một bộ $n$ được sinh ra. Nhưng ta thậm chí còn có thể làm tốt hơn nữa. Để thấy làm thế nào, hãy xét một ứng dụng vào ngôn ngữ học giải trí: Rudolph Castown, trong *Word Ways* **1** (1968), 165–169, đã lưu ý rằng cả $16$ cách trộn lẫn các chữ cái của từ $\texttt{sins}$ với các chữ cái tương ứng của từ $\texttt{fate}$ đều tạo ra những từ có trong một cuốn từ điển tiếng Anh đủ lớn: $\texttt{sine}$, $\texttt{sits}$, $\texttt{site}$, v.v.; và tất cả trừ ba từ trong số đó (cụ thể là $\texttt{fane}$, $\texttt{fite}$, và $\texttt{sats}$) đều đủ phổ biến để không còn nghi ngờ gì nữa là một phần của tiếng Anh chuẩn. Do đó rất tự nhiên khi đặt ra câu hỏi tương tự cho các từ năm chữ cái: Hai xâu năm chữ cái nào sẽ tạo ra số lượng từ lớn nhất trong Stanford GraphBase, khi các chữ cái ở các vị trí tương ứng được hoán đổi theo tất cả $32$ cách khả dĩ?

Để trả lời câu hỏi này, ta không cần kiểm tra tất cả $\binom{26}{2}^5 = 3{,}625{,}908{,}203{,}125$ cặp xâu khác nhau về bản chất; chỉ cần xem xét tất cả $\binom{5757}{2} = 16{,}568{,}646$ cặp từ trong GraphBase là đủ, miễn là ít nhất một trong các cặp đó tạo ra ít nhất $17$ từ, bởi vì mọi tập hợp gồm $17$ từ năm chữ cái trở lên có thể thu được từ hai xâu năm chữ cái đều phải chứa hai từ "đối tâm" (antipodal — không có chữ cái tương ứng nào chung). Với mỗi cặp đối tâm, ta muốn xác định càng nhanh càng tốt xem liệu $32$ phép hoán đổi tập con khả dĩ có tạo ra một số lượng đáng kể các từ tiếng Anh hay không.

Mỗi từ 5 chữ cái có thể được biểu diễn như một số 25 bit sử dụng 5 bit cho mỗi chữ cái, từ $\texttt{"a"} = 00000$ đến $\texttt{"z"} = 11001$. Một bảng gồm $2^{25}$ bit hoặc byte khi đó sẽ xác định nhanh chóng xem một xâu năm chữ cái cho trước có phải là một từ hay không. Vì vậy bài toán được quy về việc sinh các mẫu bit của $32$ từ tiềm năng có thể thu được bằng cách trộn các chữ cái của hai từ cho trước, và tra cứu các mẫu đó trong bảng. Ta có thể tiến hành như sau, đối với mỗi cặp từ 25 bit $w$ và $w'$:

- **W1.** [Kiểm tra sự khác biệt.] Đặt $z \leftarrow w \oplus w'$. Loại bỏ cặp từ $(w, w')$ nếu $m' \mathbin{\&} (z - m) \mathbin{\&} \bar{m} \ne 0$, trong đó $m = 2^{20} + 2^{15} + 2^{10} + 2^5 + 1$ và $m' = 2^5 m$; phép kiểm tra này loại bỏ các trường hợp trong đó $w$ và $w'$ có chung một chữ cái ở vị trí nào đó. (Xem 7.1.3–(90). Hóa ra có $10{,}614{,}085$ trong số $16{,}568{,}646$ cặp từ không có các chữ cái chung như vậy.)
- **W2.** [Tạo các mặt nạ riêng lẻ.] Đặt $m_0 \leftarrow z \mathbin{\&} (2^5 - 1)$, $m_1 \leftarrow z \mathbin{\&} (2^{10} - 2^5)$, $m_2 \leftarrow z \mathbin{\&} (2^{15} - 2^{10})$, $m_3 \leftarrow z \mathbin{\&} (2^{20} - 2^{15})$, và $m_4 \leftarrow z \mathbin{\&} (2^{25} - 2^{20})$, để chuẩn bị cho bước tiếp theo.
- **W3.** [Đếm từ.] Đặt $l \leftarrow 1$ và $A_0 \leftarrow w$; biến $l$ sẽ đếm xem ta đã tìm được bao nhiêu từ bắt đầu bằng $w$ cho đến nay. Sau đó thực hiện chuỗi phép toán $\textit{swap}(4)$ được định nghĩa dưới đây.
- **W4.** [In ra nghiệm lập kỷ lục.] Nếu $l$ vượt quá hoặc bằng giá trị lớn nhất hiện tại, in ra $A_j$ với $0 \le j < l$. $\blacksquare$

Trái tim của phương pháp tốc độ cao này là dãy các phép toán $\textit{swap}(4)$, cần được khai triển nội tuyến (inline — ví dụ bằng một bộ tiền xử lý macro) để loại bỏ mọi

<!-- [Vol. 4A | Book Page 292 | PDF Page 309] -->
<a id="page-292"></a>

chi phí phụ không cần thiết. Nó được định nghĩa theo phép toán cơ bản

$$\textit{sw}(j)\text{: Đặt } w \leftarrow w \oplus m_j.\text{ Sau đó nếu } w \text{ là một từ, đặt } A_l \leftarrow w \text{ và } l \leftarrow l + 1.$$

Khi có $\textit{sw}(j)$, vốn lật các chữ cái ở vị trí $j$, ta định nghĩa

$$\begin{aligned}
\textit{swap}(0) &= \textit{sw}(0); \\
\textit{swap}(1) &= \textit{swap}(0), \textit{sw}(1), \textit{swap}(0); \\
\textit{swap}(2) &= \textit{swap}(1), \textit{sw}(2), \textit{swap}(1); \\
\textit{swap}(3) &= \textit{swap}(2), \textit{sw}(3), \textit{swap}(2); \\
\textit{swap}(4) &= \textit{swap}(3), \textit{sw}(4), \textit{swap}(3).
\end{aligned} \tag{22}$$

Như vậy $\textit{swap}(4)$ khai triển thành một dãy gồm $31$ bước $\textit{sw}(0), \textit{sw}(1), \textit{sw}(0), \textit{sw}(2), \ldots, \textit{sw}(0) = \textit{sw}(\rho(1)), \textit{sw}(\rho(2)), \ldots, \textit{sw}(\rho(31))$; các bước này sẽ được sử dụng $10$ triệu lần. Rõ ràng ta tăng được tốc độ bằng cách nhúng trực tiếp các giá trị hàm thước kẻ $\rho(k)$ vào chương trình của mình, thay vì tính lại chúng lặp đi lặp lại cho mỗi cặp từ thông qua Thuật toán M, G, hoặc L.

Cặp từ chiến thắng sinh ra một tập hợp gồm $21$ từ, cụ thể là

$$\begin{matrix}
\texttt{ducks,} & \texttt{ducky,} & \texttt{duces,} & \texttt{dunes,} & \texttt{dunks,} & \texttt{dinks,} & \texttt{dinky,} \\
\texttt{dines,} & \texttt{dices,} & \texttt{dicey,} & \texttt{dicky,} & \texttt{dicks,} & \texttt{picks,} & \texttt{picky,} \\
\texttt{pines,} & \texttt{piney,} & \texttt{pinky,} & \texttt{pinks,} & \texttt{punks,} & \texttt{punky,} & \texttt{pucks.}
\end{matrix} \tag{23}$$

Ví dụ, nếu $w = \texttt{ducks}$ và $w' = \texttt{piney}$, thì $m_0 = \texttt{s} \oplus \texttt{y}$, do đó phép toán đầu tiên $\textit{sw}(0)$ đổi $\texttt{ducks}$ thành $\texttt{ducky}$, được nhận diện là một từ. Phép toán tiếp theo $\textit{sw}(1)$ áp dụng $m_1$, tức là $\texttt{k} \oplus \texttt{e}$ ở vị trí chữ cái áp chót, nên tạo ra chuỗi không phải là từ $\texttt{ducey}$. Áp dụng $\textit{sw}(0)$ một lần nữa đổi $\texttt{ducey}$ thành $\texttt{duces}$ (một thuật ngữ pháp lý thường được theo sau bởi từ $\texttt{tecum}$). Và cứ tiếp tục như vậy. Tất cả các cặp từ có thể được xử lý bằng phương pháp này trong tối đa vài giây.

Việc tinh giản hơn nữa cũng hoàn toàn khả thi. Ví dụ, một khi ta đã tìm thấy một cặp mang lại $k$ từ, ta có thể loại bỏ các cặp về sau ngay khi chúng sinh ra $33 - k$ chuỗi không phải là từ. Nhưng phương pháp ta vừa thảo luận đã khá nhanh rồi, và nó chứng minh một thực tế rằng ngay cả Thuật toán L phi vòng lặp cũng có thể bị đánh bại.

Tất nhiên, những người hâm mộ Thuật toán L có thể phàn nàn rằng ta mới chỉ tăng tốc quá trình trong trường hợp đặc biệt nhỏ $n = 5$, trong khi Thuật toán L giải quyết bài toán sinh cho $n$ tổng quát. Tuy nhiên, một ý tưởng tương tự cũng hoạt động tốt cho các giá trị tổng quát của $n > 5$: Ta có thể khai triển một chương trình sao cho nó nhanh chóng sinh tất cả $32$ cách thiết lập của các bit ngoài cùng bên phải $a_4 a_3 a_2 a_1 a_0$, như ở trên; sau đó ta có thể áp dụng Thuật toán L sau mỗi $32$ bước, dùng nó để sinh các thay đổi liên tiếp cho các bit còn lại $a_{n-1}\ldots a_5$. Cách tiếp cận này làm giảm khối lượng công việc không cần thiết do Thuật toán L thực hiện đi gần $32$ lần.

#### Các mã Gray nhị phân khác

Mã nhị phân Gray $g(0), g(1), \ldots, g(2^n - 1)$ chỉ là một trong nhiều cách duyệt qua tất cả các xâu $n$ bit khả dĩ trong khi chỉ thay đổi một bit duy nhất ở mỗi bước. Ta hãy nói rằng, nhìn chung, một "chu trình Gray" (Gray cycle) trên các bộ $n$ nhị phân là *bất kỳ* dãy $(v_0, v_1, \ldots, v_{2^n-1})$ nào bao gồm mọi bộ $n$ và có tính chất là $v_k$ chỉ khác $v_{(k+1) \bmod 2^n}$ ở đúng một vị trí bit. Như vậy, theo thuật ngữ của lý thuyết đồ thị, một chu trình Gray là một chu trình Hamilton có hướng

<!-- [Vol. 4A | Book Page 293 | PDF Page 310] -->
<a id="page-293"></a>

![Hình 33. (a) Mã Gray bù. (b) Mã Gray cân bằng.](../../assets/vol4a/fig_07_2_1_1_33.png)

trên khối lập phương $n$ chiều. Ta có thể giả sử rằng các chỉ số dưới đã được chọn sao cho $v_0 = 0\ldots 0$.

Nếu ta coi các $v$ là các số nhị phân, thì tồn tại các số nguyên $\delta_0\ldots \delta_{2^n-1}$ sao cho

$$v_{(k+1) \bmod 2^n} = v_k \oplus 2^{\delta_k}, \qquad \text{với } 0 \le k < 2^n; \tag{24}$$

cái gọi là "dãy delta" (delta sequence) này là một cách khác để mô tả một chu trình Gray. Ví dụ, dãy delta cho mã nhị phân Gray tiêu chuẩn khi $n = 3$ là $01020102$; về bản chất nó là hàm thước kẻ $\delta_k = \rho(k + 1)$ của (13), nhưng giá trị cuối cùng $\delta_{2^n-1}$ là $n - 1$ thay vì $n$, để cho chu trình khép kín. Các phần tử riêng lẻ $\delta_k$ luôn nằm trong khoảng $0 \le \delta_k < n$, và chúng được gọi là "các tọa độ."

Gọi $d(n)$ là số lượng dãy delta khác nhau xác định một chu trình Gray $n$ bit, và gọi $c(n)$ là số lượng dãy delta "chính tắc" (canonical) trong đó mỗi tọa độ $k$ đều xuất hiện trước lần xuất hiện đầu tiên của $k + 1$. Khi đó $d(n) = n!\, c(n)$, bởi vì mọi hoán vị của các số tọa độ trong một dãy delta hiển nhiên đều tạo ra một dãy delta khác. Các dãy delta chính tắc khả dĩ duy nhất cho $n \le 3$ dễ dàng thấy được là

$$00;\qquad 0101;\qquad 01020102 \quad\text{và}\quad 01210121. \tag{25}$$

Do đó $c(1) = c(2) = 1$, $c(3) = 2$; $d(1) = 1$, $d(2) = 2$, và $d(3) = 12$. Một phép tính máy tính trực tiếp, sử dụng các kỹ thuật đếm chu trình Hamilton mà ta sẽ nghiên cứu sau, thiết lập các giá trị tiếp theo,

$$\begin{aligned}
c(4) &= 112; & d(4) &= 2688; \\
c(5) &= 15{,}109{,}096; \qquad & d(5) &= 1{,}813{,}091{,}520.
\end{aligned} \tag{26}$$

Không có quy luật đơn giản nào lộ diện, và các con số tăng lên khá nhanh (xem bài tập 47); do đó có thể đặt cược khá an toàn rằng sẽ chẳng bao giờ có ai biết được giá trị chính xác của $c(8)$ và $d(8)$.

Vì số lượng khả năng là quá khổng lồ, người ta được khích lệ đi tìm các chu trình Gray có thêm những tính chất hữu ích bổ sung. Ví dụ, Hình 33(a) cho thấy một chu trình Gray 4 bit trong đó mỗi xâu $a_3 a_2 a_1 a_0$ đều nằm đối xứng qua tâm với phần bù $\bar{a}_3 \bar{a}_2 \bar{a}_1 \bar{a}_0$ của nó. Những lược đồ mã hóa như vậy đều khả thi bất cứ khi nào số lượng bit là số chẵn (xem bài tập 49).

<!-- [Vol. 4A | Book Page 294 | PDF Page 311] -->
<a id="page-294"></a>

Một chu trình Gray còn thú vị hơn nữa, được tìm ra bởi G. C. Tootill [*Proc. IEE* **103**, Part B Supplement (1956), 435], được hiển thị trong Hình 33(b). Chu trình này có cùng số lần thay đổi ở mỗi rãnh trong bốn rãnh tọa độ, do đó mọi tọa độ đều chia sẻ đồng đều các hoạt động. Các chu trình Gray cân bằng theo cách tương tự thực tế có thể được xây dựng cho mọi giá trị lớn hơn của $n$, bằng cách sử dụng phương pháp đa năng sau đây để mở rộng một chu trình từ $n$ bit lên $n + 2$ bit:

**Định lý D.** *Cho $\alpha_1 j_1 \alpha_2 j_2 \ldots \alpha_l j_l$ là một dãy delta cho một chu trình Gray $n$ bit, trong đó mỗi $j_k$ là một tọa độ đơn lẻ, mỗi $\alpha_k$ là một dãy tọa độ có thể rỗng, và $l$ là số lẻ. Khi đó*

$$\begin{aligned}
&\alpha_1(n{+}1)\alpha_1^R n \alpha_1 \\
&\qquad j_1 \alpha_2 n \alpha_2^R (n{+}1)\alpha_2\; j_2 \alpha_3(n{+}1)\alpha_3^R n \alpha_3 \;\ldots\; j_{l-1}\alpha_l(n{+}1)\alpha_l^R n \alpha_l \\
&\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad (n{+}1)\alpha_l^R j_{l-1}\alpha_{l-1}^R \ldots \alpha_2^R j_1 \alpha_1^R n
\end{aligned} \tag{27}$$

*là dãy delta của một chu trình Gray $(n + 2)$ bit.*

Ví dụ, nếu ta bắt đầu với dãy $01\underline{0}201\underline{0}\underline{2}$ cho $n = 3$ và lấy ba phần tử được gạch chân làm $j_1, j_2, j_3$, thì dãy mới (27) cho một chu trình 5 bit là

$$01410301020131024201043401020103. \tag{28}$$

*Chứng minh.* Gọi $\alpha_k$ có độ dài $m_k$ và gọi $v_{kt}$ là đỉnh đạt tới nếu ta bắt đầu tại $0\ldots 0$ rồi áp dụng các thay đổi tọa độ $\alpha_1 j_1 \ldots \alpha_{k-1} j_{k-1}$ cùng $t$ phần tử đầu tiên của $\alpha_k$. Ta cần chứng minh rằng tất cả các đỉnh $00v_{kt}$, $01v_{kt}$, $10v_{kt}$, và $11v_{kt}$ đều xuất hiện khi (27) được sử dụng, với $1 \le k \le l$ và $0 \le t \le m_k$. (Tọa độ ngoài cùng bên trái là $n + 1$.)

Bắt đầu với $000\ldots 0 = 00v_{10}$, ta tiến hành để thu được các đỉnh

$$00v_{11}, \ldots, 00v_{1m_1}, 10v_{1m_1}, \ldots, 10v_{10}, 11v_{10}, \ldots, 11v_{1m_1};$$

sau đó $j_1$ mang lại $11v_{20}$, được theo sau bởi

$$11v_{21}, \ldots, 11v_{2m_2}, 10v_{2m_2}, \ldots, 10v_{20}, 00v_{20}, \ldots, 00v_{2m_2};$$

tiếp đến là $00v_{30}$, v.v., và cuối cùng ta đạt tới $11v_{lm_l}$. Màn kết thúc huy hoàng sau đó sử dụng dòng thứ ba của (27) để sinh tất cả các đỉnh còn thiếu $01v_{lm_l}, \ldots, 01v_{10}$ và đưa ta quay trở về $000\ldots 0$. $\blacksquare$

*Các số đếm chuyển tiếp* (transition counts) $(c_0, \ldots, c_{n-1})$ của một dãy delta được định nghĩa bằng cách gọi $c_j$ là số lần $\delta_k = j$. Ví dụ, (28) có các số đếm chuyển tiếp là $(12, 8, 4, 4, 4)$, và nó phát sinh từ một dãy có các số đếm chuyển tiếp là $(4, 2, 2)$. Nếu ta chọn dãy delta ban đầu một cách cẩn thận và gạch chân các phần tử $j_k$ thích hợp, ta có thể thu được các số đếm chuyển tiếp bằng nhau nhất có thể:

**Hệ quả B.** *Với mọi $n \ge 1$, tồn tại một chu trình Gray $n$ bit có các số đếm chuyển tiếp $(c_0, c_1, \ldots, c_{n-1})$ thỏa mãn điều kiện*

$$\lvert c_j - c_k \rvert \le 2 \qquad \text{với } 0 \le j < k < n. \tag{29}$$

(Đây là điều kiện cân bằng tốt nhất có thể, bởi vì mỗi $c_j$ phải là một số chẵn, và ta phải có $c_0 + c_1 + \cdots + c_{n-1} = 2^n$. Thật vậy, điều kiện (29)

<!-- [Vol. 4A | Book Page 295 | PDF Page 312] -->
<a id="page-295"></a>

đúng khi và chỉ khi $n - r$ số đếm bằng $2q$ và $r$ số đếm bằng $2q + 2$, trong đó $q = \lfloor 2^{n-1}/n \rfloor$ và $r = 2^{n-1} \bmod n$.)

*Chứng minh.* Cho một dãy delta của một chu trình Gray $n$ bit với các số đếm chuyển tiếp $(c_0, \ldots, c_{n-1})$, các số đếm cho chu trình (27) thu được bằng cách bắt đầu với các giá trị $(c'_0, \ldots, c'_{n-1}, c'_n, c'_{n+1}) = (4c_0, \ldots, 4c_{n-1}, l+1, l+1)$, sau đó trừ $2$ khỏi $c'_{j_k}$ với $1 \le k < l$ và trừ $4$ khỏi $c'_{j_l}$. Ví dụ, khi $n = 3$ ta có thể thu được một chu trình Gray 5 bit cân bằng có các số đếm chuyển tiếp là $(8 - 2, 16 - 10, 8, 6, 6) = (6, 6, 8, 6, 6)$ nếu ta áp dụng Định lý D cho dãy delta $\underline{0}1\underline{2}1\underline{0}1\underline{2}\underline{1}$. Bài tập 51 giải quyết chi tiết cho các giá trị khác của $n$. $\blacksquare$

Một lớp quan trọng khác của các chu trình Gray $n$ bit trong đó mỗi rãnh tọa độ có trách nhiệm ngang nhau nảy sinh khi ta xét *độ dài các mạch* (run lengths), cụ thể là khoảng cách giữa các lần xuất hiện liên tiếp của cùng một giá trị $\delta$. Mã nhị phân Gray tiêu chuẩn có độ dài mạch bằng $2$ ở vị trí có trọng số thấp nhất, và điều này có thể dẫn đến mất độ chính xác khi cần thực hiện các phép đo chuẩn xác [xem, ví dụ, thảo luận của G. M. Lawrence và W. E. McClintock, *Proc. SPIE* **2831** (1996), 104–111]. Nhưng tất cả các mạch đều có độ dài từ $4$ trở lên trong chu trình Gray 5 bit đáng kinh ngạc có dãy delta là

$$(0123042103210423)^2. \tag{30}$$

Gọi $r(n)$ là giá trị lớn nhất $r$ sao cho có thể tìm được một chu trình Gray $n$ bit trong đó mọi mạch đều có độ dài $\ge r$. Hiển nhiên $r(1) = 1$, và $r(2) = r(3) = r(4) = 2$; và dễ thấy rằng $r(n)$ phải nhỏ hơn $n$ khi $n > 2$, do đó (30) chứng minh rằng $r(5) = 4$. Các tìm kiếm máy tính vét cạn thiết lập các giá trị $r(6) = 4$ và $r(7) = 5$. Thật vậy, một phép tính quay lui khá trực tiếp cho trường hợp $n = 7$ chỉ cần một cây khoảng 60 triệu nút để xác định rằng $r(7) < 6$, và bài tập 61(a) xây dựng một chu trình 7 bit không có mạch nào ngắn hơn $5$. Các giá trị chính xác của $r(n)$ vẫn chưa được biết đối với $n \ge 8$; nhưng $r(10)$ gần như chắc chắn bằng $8$, và những phép dựng thú vị đã được biết mà nhờ đó ta có thể chứng minh rằng $r(n) = n - O(\log n)$ khi $n \to \infty$. (Xem các bài tập 60–64.)

#### \*Các đường đi Gray nhị phân

Ta đã định nghĩa một chu trình Gray $n$ bit như một cách sắp xếp tất cả các bộ $n$ nhị phân thành một dãy $(v_0, v_1, \ldots, v_{2^n-1})$ có tính chất là $v_k$ kề với $v_{k+1}$ trong khối lập phương $n$ chiều với $0 \le k < 2^n - 1$, và sao cho $v_{2^n-1}$ cũng kề với $v_0$. Tính chất chu trình rất đẹp, nhưng không phải lúc nào cũng thiết yếu; đôi khi ta có thể làm tốt hơn mà không cần đến nó. Do đó ta nói rằng một *đường đi Gray* (Gray path) $n$ bit, cũng thường được gọi là một *mã Gray*, là bất kỳ dãy nào thỏa mãn các điều kiện của một chu trình Gray ngoại trừ việc phần tử cuối cùng không nhất thiết phải kề với phần tử đầu tiên. Nói cách khác, một chu trình Gray là một *chu trình* Hamilton trên các đỉnh của khối lập phương $n$ chiều, nhưng một mã Gray chỉ đơn giản là một *đường đi* Hamilton trên đồ thị đó.

Các đường đi Gray nhị phân quan trọng nhất mà không đồng thời là chu trình Gray là các dãy $n$ bit $(v_0, v_1, \ldots, v_{2^n-1})$ có tính *đơn điệu* (monotonic), theo nghĩa là

$$\nu(v_k) \le \nu(v_{k+2}) \qquad \text{với } 0 \le k < 2^n - 2. \tag{31}$$

(Ở đây, cũng như ở những nơi khác, ta dùng $\nu$ để ký hiệu "trọng số" hay "tổng ngang" của một xâu nhị phân, cụ thể là số lượng chữ số $1$ mà nó có.) Phép thử và sai chỉ ra rằng

<!-- [Vol. 4A | Book Page 296 | PDF Page 313] -->
<a id="page-296"></a>

![Hình 34. Các ví dụ về mã Gray 8 bit: a) tiêu chuẩn; b) cân bằng; c) bù; d) mạch dài; e) phi cục bộ; f) đơn điệu; g) phi xu hướng.](../../assets/vol4a/fig_07_2_1_1_34.png)

<!-- [Vol. 4A | Book Page 297 | PDF Page 314] -->
<a id="page-297"></a>

về bản chất chỉ có hai mã Gray $n$ bit đơn điệu cho mỗi $n \le 4$, một mã bắt đầu bằng $0^n$ và mã kia bắt đầu bằng $0^{n-1}1$. Hai mã ứng với $n = 3$ là

$$\begin{aligned}
&000, 001, 011, 010, 110, 100, 101, 111; \tag{32} \\
&001, 000, 010, 110, 100, 101, 111, 011. \tag{33}
\end{aligned}$$

Hai mã ứng với $n = 4$ ít hiển nhiên hơn một chút, nhưng không thực sự khó khám phá.

Vì $\nu(v_{k+1}) = \nu(v_k) \pm 1$ bất cứ khi nào $v_k$ kề với $v_{k+1}$, hiển nhiên ta không thể làm mạnh (31) thành yêu cầu tất cả các bộ $n$ phải được sắp xếp ngặt theo trọng số. Nhưng hệ thức (31) đủ mạnh để xác định trọng số của mỗi $v_k$, khi biết $k$ và trọng số của $v_0$, bởi vì ta biết rằng có đúng $\binom{n}{j}$ bộ $n$ có trọng số $j$.

Hình 34 tóm tắt các thảo luận của chúng ta từ đầu đến giờ, bằng cách minh họa bảy trong số vô vàn mã Gray thực hiện một chuyến du hành lớn qua tất cả $256$ byte 8 bit khả dĩ. Các ô vuông màu đen biểu diễn các số một và các ô vuông màu trắng biểu diễn các số không. Hình 34(a) là mã nhị phân Gray tiêu chuẩn, trong khi Hình 34(b) cân bằng với đúng $256/8 = 32$ chuyển tiếp ở mỗi vị trí tọa độ. Hình 34(c) là một mã Gray tương tự như Hình 33(a), trong đó $128$ mã ở nửa dưới là phần bù của $128$ mã ở nửa trên. Trong Hình 34(d), các chuyển tiếp ở mỗi vị trí tọa độ không bao giờ xảy ra gần nhau hơn năm bước; nói cách khác, mọi độ dài mạch đều ít nhất bằng $5$. Chu trình trong Hình 34(e) là *phi cục bộ* (nonlocal) theo nghĩa của bài tập 59. Một đường đi đơn điệu cho $n = 8$ xuất hiện trong Hình 34(f); hãy chú ý xem nó trở nên đen đặc như thế nào ở gần đáy. Cuối cùng, Hình 34(g) minh họa một mã Gray hoàn toàn phi đơn điệu, theo nghĩa là trọng tâm của các ô vuông màu đen nằm chính xác tại điểm giữa của mỗi cột. Mã nhị phân Gray tiêu chuẩn có tính chất này ở bảy vị trí tọa độ, nhưng Hình 34(g) đạt được sự cân bằng trọng lượng đen-trắng hoàn hảo ở cả tám vị trí. Những mã như vậy được gọi là *phi xu hướng* (trend-free); chúng rất quan trọng trong việc thiết kế các thí nghiệm nông nghiệp và các thí nghiệm khác (xem các bài tập 75 và 76).

Carla Savage và Peter Winkler [*J. Combinatorial Theory* **A70** (1995), 230–248] đã tìm ra một cách thanh lịch để xây dựng các mã Gray nhị phân đơn điệu cho mọi $n > 0$. Những đường đi như vậy nhất thiết phải được xây dựng từ các đường đi con $P_{nj}$ trong đó mọi chuyển tiếp đều diễn ra giữa các bộ $n$ có trọng số $j$ và $j + 1$. Savage và Winkler đã định nghĩa các đường đi con thích hợp một cách đệ quy bằng cách đặt $P_{10} = 0, 1$ và, với mọi $n > 0$,

$$\begin{aligned}
P_{(n+1)j} &= 1P_{n(j-1)}^{\pi_n},\;\; 0P_{nj}; \tag{34} \\
P_{nj} &= \emptyset \quad\text{nếu } j < 0 \text{ hoặc } j \ge n. \tag{35}
\end{aligned}$$

Ở đây $\pi_n$ là một hoán vị của các tọa độ mà ta sẽ chỉ định sau, và ký hiệu $P^\pi$ có nghĩa là mỗi phần tử $a_{n-1}\ldots a_1 a_0$ của dãy $P$ được thay bằng $b_{n-1}\ldots b_1 b_0$, trong đó $b_{j\pi} = a_j$. (Ta không định nghĩa $P^\pi$ bằng cách đặt $b_j = a_{j\pi}$, bởi vì ta muốn $(2^j)^\pi$ bằng $2^{j\pi}$.) Chẳng hạn, từ đó suy ra rằng

$$P_{20} = 0P_{10} = 00,\;\; 01 \tag{36}$$

bởi vì $P_{1(-1)}$ rỗng; ngoài ra

$$P_{21} = 1P_{10}^{\pi_1} = 10,\;\; 11 \tag{37}$$

<!-- [Vol. 4A | Book Page 298 | PDF Page 315] -->
<a id="page-298"></a>

bởi vì $P_{11}$ rỗng và $\pi_1$ phải là hoán vị đồng nhất. Tổng quát, $P_{nj}$ là một dãy các xâu $n$ bit chứa đúng $\binom{n-1}{j}$ xâu có trọng số $j$ đan xen với $\binom{n-1}{j}$ xâu có trọng số $j + 1$.

Gọi $\alpha_{nj}$ và $\omega_{nj}$ là phần tử đầu tiên và cuối cùng của $P_{nj}$. Khi đó ta dễ dàng tìm được

$$\begin{aligned}
\omega_{nj} &= 0^{n-j-1} 1^{j+1}, \qquad &&\text{với } 0 \le j < n; \tag{38} \\
\alpha_{n0} &= 0^n, &&\text{với } n > 0; \tag{39} \\
\alpha_{nj} &= 1\alpha_{(n-1)(j-1)}^{\pi_{n-1}}, &&\text{với } 1 \le j < n. \tag{40}
\end{aligned}$$

Đặc biệt, $\alpha_{nj}$ luôn có trọng số $j$, và $\omega_{nj}$ luôn có trọng số $j + 1$. Ta sẽ định nghĩa các hoán vị $\pi_n$ của $\{0, 1, \ldots, n - 1\}$ sao cho cả hai dãy

$$\begin{aligned}
&P_{n0},\; P_{n1}^R,\; P_{n2},\; P_{n3}^R,\; \ldots \tag{41} \\
\text{và}\quad &P_{n0}^R,\; P_{n1},\; P_{n2}^R,\; P_{n3},\; \ldots \tag{42}
\end{aligned}$$

đều là các đường đi Gray nhị phân đơn điệu với $n = 1, 2, 3, \ldots\,$. Trên thực tế, tính đơn điệu đã rõ ràng, nên chỉ còn tính chất Gray là cần kiểm chứng; và các dãy (41), (42) nối khớp với nhau một cách đẹp đẽ bởi vì các quan hệ kề

$$\alpha_{n0} \mathrel{\text{---}} \alpha_{n1} \mathrel{\text{---}} \cdots \mathrel{\text{---}} \alpha_{n(n-1)}, \qquad \omega_{n0} \mathrel{\text{---}} \omega_{n1} \mathrel{\text{---}} \cdots \mathrel{\text{---}} \omega_{n(n-1)} \tag{43}$$

suy ra ngay lập tức từ (34), bất kể các hoán vị $\pi_n$ là gì. Do đó điểm mấu chốt là bước chuyển tiếp tại dấu phẩy trong công thức (34), vốn làm cho $P_{(n+1)j}$ trở thành một đường đi con Gray khi và chỉ khi

$$\omega_{n(j-1)}^{\pi_n} = \alpha_{nj} \qquad \text{với } 0 < j < n. \tag{44}$$

Ví dụ, khi $n = 2$ và $j = 1$ ta cần $(01)^{\pi_2} = \alpha_{21} = 10$, theo (38)–(40); do đó $\pi_2$ phải đổi chỗ hai tọa độ $0$ và $1$. Công thức tổng quát (xem bài tập 71) hóa ra là

$$\pi_n = \sigma_n \pi_{n-1}^2, \tag{45}$$

trong đó $\sigma_n$ là chu trình độ dài $n$ $(n{-}1\;\ldots\; 1\; 0)$. Do đó một vài trường hợp đầu tiên là

$$\begin{aligned}
\pi_1 &= (0), \qquad & \pi_4 &= (0\, 3), \\
\pi_2 &= (0\, 1), & \pi_5 &= (0\, 4\, 3\, 2\, 1), \\
\pi_3 &= (0\, 2\, 1), & \pi_6 &= (0\, 5\, 2\, 4\, 1\, 3);
\end{aligned}$$

không có "dạng đóng" đơn giản nào cho các hoán vị kỳ diệu $\pi_n$ là hiển hiện rõ ràng. Bài tập 73 chỉ ra rằng các mã Savage–Winkler có thể được sinh một cách hiệu quả.

#### Các mã Gray không nhị phân

Ta đã nghiên cứu trường hợp các bộ $n$ nhị phân hết sức chi tiết, bởi vì đó là phần đơn giản nhất, cổ điển nhất, giàu tính ứng dụng nhất, và được khám phá kỹ lưỡng nhất của chủ đề này. Nhưng tất nhiên có rất nhiều ứng dụng trong đó ta muốn sinh $(a_1, \ldots, a_n)$ với các thành phần nguyên nằm trong các khoảng tổng quát hơn $0 \le a_j < m_j$, giống như trong Thuật toán M. Các mã Gray cũng áp dụng một cách tốt đẹp cho trường hợp này.

Xét, ví dụ, các chữ số thập phân, nơi ta muốn $0 \le a_j < 10$ với mỗi $j$. Có cách đếm thập phân nào tương tự như mã nhị phân Gray, chỉ thay đổi một chữ số tại mỗi thời điểm không? Có; trên thực tế, có sẵn *hai* lược đồ tự nhiên.

<!-- [Vol. 4A | Book Page 299 | PDF Page 316] -->
<a id="page-299"></a>

Trong lược đồ thứ nhất, được gọi là *mã thập phân Gray phản xạ* (reflected Gray decimal), dãy đếm đến một ngàn bằng các xâu 3 chữ số có dạng

$$000, 001, \ldots, 009, 019, 018, \ldots, 011, 010, 020, 021, \ldots, 091, 090, 190, 191, \ldots, 900,$$

với mỗi thành phần di chuyển luân phiên từ $0$ lên đến $9$ rồi lùi từ $9$ về lại $0$. Trong lược đồ thứ hai, được gọi là *mã thập phân Gray mô-đun* (modular Gray decimal), các chữ số luôn tăng thêm $1 \bmod 10$, do đó chúng "cuộn vòng" từ $9$ về $0$:

$$000, 001, \ldots, 009, 019, 010, \ldots, 017, 018, 028, 029, \ldots, 099, 090, 190, 191, \ldots, 900.$$

Trong cả hai trường hợp, chữ số thay đổi ở bước $k$ đều được xác định bởi hàm thước kẻ cơ số mười $\rho_{10}(k)$, tức là lũy thừa lớn nhất của $10$ là ước của $k$. Do đó mỗi bộ $n$ chữ số xuất hiện đúng một lần: Ta sinh $10^j$ cách thiết lập khác nhau của $j$ chữ số ngoài cùng bên phải trước khi thay đổi bất kỳ chữ số nào khác, với $1 \le j \le n$.

Tổng quát, mã Gray phản xạ trong bất kỳ hệ đếm cơ số hỗn hợp nào đều có thể được coi là một hoán vị của các số nguyên không âm, một hàm ánh xạ một số cơ số hỗn hợp thông thường

$$k = \left[\begin{matrix} b_{n-1}, & \ldots, & b_1, & b_0 \\ m_{n-1}, & \ldots, & m_1, & m_0 \end{matrix}\right] = b_{n-1} m_{n-2}\ldots m_1 m_0 + \cdots + b_1 m_0 + b_0 \tag{46}$$

thành số tương đương Gray phản xạ của nó

$$\hat{g}(k) = \left[\begin{matrix} a_{n-1}, & \ldots, & a_1, & a_0 \\ m_{n-1}, & \ldots, & m_1, & m_0 \end{matrix}\right] = a_{n-1} m_{n-2}\ldots m_1 m_0 + \cdots + a_1 m_0 + a_0, \tag{47}$$

giống hệt như (7) thực hiện điều này trong trường hợp đặc biệt của các số nhị phân. Đặt

$$A_j = \left[\begin{matrix} a_{n-1}, & \ldots, & a_j \\ m_{n-1}, & \ldots, & m_j \end{matrix}\right], \qquad B_j = \left[\begin{matrix} b_{n-1}, & \ldots, & b_j \\ m_{n-1}, & \ldots, & m_j \end{matrix}\right], \tag{48}$$

với $A_n = B_n = 0$, sao cho khi $0 \le j < n$ ta có

$$A_j = m_j A_{j+1} + a_j \qquad\text{và}\qquad B_j = m_j B_{j+1} + b_j. \tag{49}$$

Quy tắc liên hệ các $a$ và các $b$ không khó để suy ra bằng quy nạp theo $n - j$:

$$a_j = \begin{cases} b_j, & \text{nếu } B_{j+1} \text{ chẵn;} \\ m_j - 1 - b_j, & \text{nếu } B_{j+1} \text{ lẻ.} \end{cases} \tag{50}$$

(Ở đây ta đánh số các tọa độ của các bộ $n$ $(a_{n-1}, \ldots, a_1, a_0)$ và $(b_{n-1}, \ldots, b_1, b_0)$ từ phải sang trái, để nhất quán với (7) và các quy ước của ký hiệu cơ số hỗn hợp trong Phương trình 4.1–(9). Bạn đọc nào thích các ký hiệu như $(a_1, \ldots, a_n)$ hơn có thể đổi $j$ thành $n - j$ trong tất cả các công thức nếu muốn.) Đi theo chiều ngược lại, ta có

$$b_j = \begin{cases} a_j, & \text{nếu } a_{j+1} + a_{j+2} + \cdots \text{ chẵn;} \\ m_j - 1 - a_j, & \text{nếu } a_{j+1} + a_{j+2} + \cdots \text{ lẻ.} \end{cases} \tag{51}$$

Kỳ lạ thay, quy tắc (50) và quy tắc ngược của nó trong (51) lại giống hệt nhau khi tất cả các cơ số $m_j$ đều lẻ. Ví dụ, trong mã tam phân Gray, khi $m_0 = m_1 = \cdots = 3$, ta có $\hat{g}\bigl((10010211012)_3\bigr) = (12210211010)_3$ và đồng thời $\hat{g}\bigl((12210211010)_3\bigr) =$

<!-- [Vol. 4A | Book Page 300 | PDF Page 317] -->
<a id="page-300"></a>

$(10010211012)_3$. Bài tập 78 chứng minh (50) và (51), đồng thời thảo luận các công thức tương tự đúng trong trường hợp mô-đun.

Trên thực tế ta có thể sinh các dãy Gray như vậy một cách phi vòng lặp, tổng quát hóa các Thuật toán M và L:

**Thuật toán H** (*Sinh Gray cơ số hỗn hợp phản xạ phi vòng lặp*). Thuật toán này thăm tất cả các bộ $n$ $(a_{n-1}, \ldots, a_0)$ sao cho $0 \le a_j < m_j$ với $0 \le j < n$, chỉ thay đổi một thành phần một lượng $\pm 1$ ở mỗi bước. Nó duy trì một mảng các con trỏ tiêu điểm $(f_n, \ldots, f_0)$ để điều khiển các hoạt động giống như trong Thuật toán L, cùng với một mảng các hướng $(o_{n-1}, \ldots, o_0)$. Ta giả sử rằng mỗi cơ số $m_j$ đều $\ge 2$.

- **H1.** [Khởi tạo.] Đặt $a_j \leftarrow 0$, $f_j \leftarrow j$, và $o_j \leftarrow 1$, với $0 \le j < n$; đồng thời đặt $f_n \leftarrow n$.
- **H2.** [Thăm.] Thăm bộ $n$ $(a_{n-1}, \ldots, a_1, a_0)$.
- **H3.** [Chọn $j$.] Đặt $j \leftarrow f_0$ và $f_0 \leftarrow 0$. (Giống như trong Thuật toán L, $j$ là tọa độ tích cực ngoài cùng bên phải; tất cả các phần tử ở bên phải nó giờ đã được tái kích hoạt.)
- **H4.** [Thay đổi tọa độ $j$.] Kết thúc nếu $j = n$; ngược lại đặt $a_j \leftarrow a_j + o_j$.
- **H5.** [Phản xạ?] Nếu $a_j = 0$ hoặc $a_j = m_j - 1$, đặt $o_j \leftarrow -o_j$, $f_j \leftarrow f_{j+1}$, và $f_{j+1} \leftarrow j + 1$. (Tọa độ $j$ do đó đã trở nên thụ động.) Quay lại H2. $\blacksquare$

Một thuật toán tương tự sinh biến thể mô-đun (xem bài tập 77).

#### \*Các rừng con

Một sự tổng quát hóa thú vị và giàu tính gợi mở của Thuật toán H, được khám phá bởi Y. Koda và F. Ruskey [*J. Algorithms* **15** (1993), 324–340], làm sáng tỏ thêm chủ đề về mã Gray và việc sinh phi vòng lặp. Giả sử ta có một rừng gồm $n$ nút, và ta muốn thăm tất cả "các rừng con chính" (principal subforests) của nó, cụ thể là tất cả các tập con gồm các nút $S$ sao cho nếu $x$ nằm trong $S$ và $x$ không phải là gốc, thì nút cha của $x$ cũng nằm trong $S$. Ví dụ, rừng 7 nút có 33 tập con như vậy, tương ứng với các nút màu đen trong 33 sơ đồ sau đây:

![Phương trình (52): 33 rừng con chính của một rừng 7 nút.](../../assets/vol4a/fig_07_2_1_1_eq52_subforests.png)

Lưu ý rằng nếu ta đọc hàng trên cùng từ trái sang phải, hàng giữa từ phải sang trái, và hàng dưới cùng từ trái sang phải, thì trạng thái của đúng một nút thay đổi ở mỗi bước.

Nếu rừng đã cho bao gồm các cây suy biến không phân nhánh, thì các rừng con chính tương đương với các số cơ số hỗn hợp. Ví dụ, một rừng như

![Rừng suy biến không phân nhánh tương ứng với các cơ số (3, 2, 4, 2).](../../assets/vol4a/fig_07_2_1_1_p300_degenerate_forest.png)

có $3 \times 2 \times 4 \times 2$ rừng con chính, tương ứng với các bộ 4 $(x_1, x_2, x_3, x_4)$ sao cho $0 \le x_1 < 3$, $0 \le x_2 < 2$, $0 \le x_3 < 4$, và $0 \le x_4 < 2$; giá trị của $x_j$ là số lượng nút được chọn trong cây thứ $j$. Khi thuật toán của Koda và

<!-- [Vol. 4A | Book Page 301 | PDF Page 318] -->
<a id="page-301"></a>

Ruskey được áp dụng cho một rừng như vậy, nó sẽ thăm các rừng con theo cùng thứ tự như mã Gray phản xạ trên các cơ số $(3, 2, 4, 2)$.

**Thuật toán K** (*Sinh rừng con phản xạ phi vòng lặp*). Cho một rừng có các nút là $(1, \ldots, n)$ khi được sắp xếp theo thứ tự sau (postorder), thuật toán này thăm tất cả các bộ $n$ nhị phân $(a_1, \ldots, a_n)$ sao cho $a_p \ge a_q$ bất cứ khi nào $p$ là nút cha của $q$. (Như vậy, $a_p = 1$ có nghĩa là $p$ là một nút trong rừng con hiện tại.) Có đúng một bit $a_j$ thay đổi giữa một lần thăm và lần thăm tiếp theo. Các con trỏ tiêu điểm $(f_0, f_1, \ldots, f_n)$ tương tự như các con trỏ của Thuật toán L được sử dụng cùng với các mảng con trỏ bổ sung $(l_0, l_1, \ldots, l_n)$ và $(r_0, r_1, \ldots, r_n)$, biểu diễn một danh sách liên kết kép được gọi là "diềm hiện tại" (current fringe). Diềm hiện tại chứa tất cả các nút của rừng con hiện tại và các nút con của chúng; $r_0$ trỏ tới nút ngoài cùng bên trái của nó và $l_0$ trỏ tới nút ngoài cùng bên phải của nó.

Một mảng phụ $(c_0, c_1, \ldots, c_n)$ xác định rừng như sau: Nếu $p$ không có nút con nào, $c_p = 0$; ngược lại $c_p$ là nút con ngoài cùng bên trái (nhỏ nhất) của $p$. Ngoài ra $c_0$ là gốc ngoài cùng bên trái của chính rừng đó. Khi thuật toán bắt đầu, ta giả sử rằng $r_p = q$ và $l_q = p$ bất cứ khi nào $p$ và $q$ là các nút con liên tiếp trong cùng một gia đình. Như vậy, ví dụ, rừng trong (52) có cách đánh số theo thứ tự sau là

![Đánh số theo thứ tự sau của rừng 7 nút trong (52).](../../assets/vol4a/fig_07_2_1_1_p301_postorder_forest.png)

do đó ta phải có $(c_0, \ldots, c_7) = (2, 0, 1, 0, 0, 0, 4, 3)$ và $r_2 = 7$, $l_7 = 2$, $r_3 = 6$, $l_6 = 3$, $r_4 = 5$, và $l_5 = 4$ ở đầu bước K1 trong trường hợp này.

- **K1.** [Khởi tạo.] Đặt $a_j \leftarrow 0$ và $f_j \leftarrow j$ với $1 \le j \le n$, qua đó làm cho rừng con ban đầu rỗng và mọi nút đều tích cực. Đặt $f_0 \leftarrow 0$, $l_0 \leftarrow n$, $r_n \leftarrow 0$, $r_0 \leftarrow c_0$, và $l_{c_0} \leftarrow 0$, qua đó đưa tất cả các gốc vào diềm hiện tại.
- **K2.** [Thăm.] Thăm rừng con được xác định bởi $(a_1, \ldots, a_n)$.
- **K3.** [Chọn $p$.] Đặt $q \leftarrow l_0$, $p \leftarrow f_q$. (Bây giờ $p$ là nút tích cực ngoài cùng bên phải của diềm.) Đồng thời đặt $f_q \leftarrow q$ (qua đó kích hoạt tất cả các nút ở bên phải của $p$).
- **K4.** [Kiểm tra $a_p$.] Kết thúc thuật toán nếu $p = 0$. Ngược lại chuyển sang K6 nếu $a_p = 1$.
- **K5.** [Chèn các nút con của $p$.] Đặt $a_p \leftarrow 1$. Sau đó, nếu $c_p \ne 0$, đặt $q \leftarrow r_p$, $l_q \leftarrow p - 1$, $r_{p-1} \leftarrow q$, $r_p \leftarrow c_p$, $l_{c_p} \leftarrow p$ (qua đó đưa các nút con của $p$ vào bên phải của $p$ trong diềm). Chuyển sang K7.
- **K6.** [Xóa các nút con của $p$.] Đặt $a_p \leftarrow 0$. Sau đó, nếu $c_p \ne 0$, đặt $q \leftarrow r_{p-1}$, $r_p \leftarrow q$, $l_q \leftarrow p$ (qua đó xóa các nút con của $p$ khỏi diềm).
- **K7.** [Làm cho $p$ thụ động.] (Tại thời điểm này ta biết rằng $p$ đang tích cực.) Đặt $f_p \leftarrow f_{l_p}$ và $f_{l_p} \leftarrow l_p$. Quay lại K2. $\blacksquare$

Bạn đọc được khuyến khích chạy thử thuật toán này trên các ví dụ như (52), để hiểu cơ chế tuyệt đẹp mà nhờ đó diềm nở ra và co lại vào đúng những thời điểm thích hợp.

<!-- [Vol. 4A | Book Page 302 | PDF Page 319] -->
<a id="page-302"></a>

#### \*Các dãy thanh ghi dịch

Một cách hoàn toàn khác để sinh tất cả các bộ $n$ gồm các chữ số cơ số $m$ cũng khả thi: Ta có thể sinh từng chữ số một, và liên tục làm việc với $n$ chữ số vừa được sinh gần nhất, nhờ đó chuyển từ một bộ $n$ $(x_0, x_1, \ldots, x_{n-1})$ sang một bộ $n$ khác $(x_1, \ldots, x_{n-1}, x_n)$ bằng cách dịch một chữ số mới thích hợp vào ở phía bên phải. Ví dụ, Hình 35 chỉ ra cách tất cả các số 5 bit có thể thu được dưới dạng các khối gồm $5$ bit liên tiếp trong một mẫu vòng tròn nhất định có độ dài $32$. Ý tưởng tổng quát này đã được thảo luận trong một số bài tập của các Mục 2.3.4.2 và 3.2.2, và giờ đây chúng ta đã sẵn sàng khám phá nó sâu hơn.

![Hình 35. Một chu trình de Bruijn cho các số 5 bit.](../../assets/vol4a/fig_07_2_1_1_35.png)

**Thuật toán S** (*Sinh thanh ghi dịch tổng quát*). Thuật toán này thăm tất cả các bộ $n$ $(a_1, \ldots, a_n)$ sao cho $0 \le a_j < m$ với $1 \le j \le n$, miễn là một hàm $f$ thích hợp được sử dụng trong bước S3.

- **S1.** [Khởi tạo.] Đặt $a_j \leftarrow 0$ với $-n < j \le 0$ và $k \leftarrow 1$.
- **S2.** [Thăm.] Thăm bộ $n$ $(a_{k-n}, \ldots, a_{k-1})$. Kết thúc nếu $k = m^n$.
- **S3.** [Tiến lên.] Đặt $a_k \leftarrow f(a_{k-n}, \ldots, a_{k-1})$, $k \leftarrow k + 1$, và quay lại S2. $\blacksquare$

Mọi hàm $f$ làm cho Thuật toán S hợp lệ đều tương ứng với một chu trình gồm $m^n$ chữ số cơ số $m$ sao cho mọi tổ hợp gồm $n$ chữ số đều xuất hiện liên tiếp trong chu trình đó. Ví dụ, trường hợp $m = 2$ và $n = 5$ được minh họa trong Hình 35 tương ứng với chu trình nhị phân

$$00000100011001010011101011011111; \tag{53}$$

và $m^2$ chữ số đầu tiên của dãy vô hạn

$$0011021220313233041424344\ldots \tag{54}$$

mang lại một chu trình thích hợp cho $n = 2$ và $m$ tùy ý. Những chu trình như vậy thường được gọi là *các chu trình de Bruijn cơ số $m$*, bởi vì N. G. de Bruijn đã khảo sát trường hợp nhị phân cho $n$ tùy ý trong *Indagationes Mathematicæ* **8** (1946), 461–467.

Bài tập 2.3.4.2–23 chứng minh rằng có đúng $m!^{m^{n-1}}/m^n$ hàm $f$ có các tính chất được yêu cầu. Đó là một con số khổng lồ, nhưng chỉ một vài hàm trong số đó được biết là có thể tính được một cách hiệu quả. Chúng ta sẽ thảo luận ba kiểu hàm $f$ tỏ ra hữu ích nhất.

<!-- [Vol. 4A | Book Page 303 | PDF Page 320] -->
<a id="page-303"></a>

**Bảng 1**  
CÁC THAM SỐ CHO THUẬT TOÁN A

| | | | | | |
|:---|:---|:---|:---|:---|:---|
| $3: 1$ | $8: 1, 5$ | $13: 1, 3$ | $18: 7$ | $23: 5$ | $28: 3$ |
| $4: 1$ | $9: 4$ | $14: 1, 11$ | $19: 1, 5$ | $24: 1, 3$ | $29: 2$ |
| $5: 2$ | $10: 3$ | $15: 1$ | $20: 3$ | $25: 3$ | $30: 1, 15$ |
| $6: 1$ | $11: 2$ | $16: 2, 3$ | $21: 2$ | $26: 1, 7$ | $31: 3$ |
| $7: 1$ | $12: 3, 4$ | $17: 3$ | $22: 1$ | $27: 1, 7$ | $32: 1, 27$ |

Các mục '$n : s$' hoặc '$n : s, t$' có nghĩa là các đa thức $x^n + x^s + 1$ hoặc $x^n + (x^s + 1)(x^t + 1)$ là nguyên thủy modulo $2$. Các giá trị bổ sung lên đến $n = 168$ đã được lập bảng bởi W. Stahnke, *Math. Comp.* **27** (1973), 977–980.

Trường hợp quan trọng đầu tiên xảy ra khi $m$ là một số nguyên tố, và $f$ là hệ thức truy hồi hầu tuyến tính

$$f(x_1, \ldots, x_n) = \begin{cases}
c_1, & \text{nếu } (x_1, x_2, \ldots, x_n) = (0, 0, \ldots, 0); \\
0, & \text{nếu } (x_1, x_2, \ldots, x_n) = (1, 0, \ldots, 0); \\
(c_1 x_1 + c_2 x_2 + \cdots + c_n x_n) \bmod m, & \text{trong trường hợp ngược lại.}
\end{cases} \tag{55}$$

Ở đây các hệ số $(c_1, \ldots, c_n)$ phải sao cho

$$x^n - c_n x^{n-1} - \cdots - c_2 x - c_1 \tag{56}$$

là một đa thức nguyên thủy modulo $m$, theo nghĩa đã được thảo luận ngay sau Phương trình 3.2.2–(9). Số lượng các đa thức như vậy là $\varphi(m^n - 1)/n$, đủ lớn để cho phép ta tìm được một đa thức trong đó chỉ có một vài hệ số $c$ là khác không. [Phép dựng này bắt nguồn từ một bài báo tiên phong của Willem Mantel, *Nieuw Archief voor Wiskunde* (2) **1** (1897), 172–184.]

Ví dụ, giả sử $m = 2$. Ta có thể sinh các bộ $n$ nhị phân bằng một thủ tục phi vòng lặp rất đơn giản:

**Thuật toán A** (*Sinh dịch bit hầu tuyến tính*). Thuật toán này thăm tất cả các véc-tơ $n$ bit, bằng cách sử dụng hoặc một độ lệch đặc biệt $s$ [Trường hợp 1] hoặc hai độ lệch đặc biệt $s$ và $t$ [Trường hợp 2], như được tìm thấy trong Bảng 1.

- **A1.** [Khởi tạo.] Đặt $(x_0, x_1, \ldots, x_{n-1}) \leftarrow (1, 0, \ldots, 0)$ và $k \leftarrow 0$, $j \leftarrow s$. Trong Trường hợp 2, đặt thêm $i \leftarrow t$ và $h \leftarrow s + t$.
- **A2.** [Thăm.] Thăm bộ $n$ $(x_{k-1}, \ldots, x_0, x_{n-1}, \ldots, x_{k+1}, x_k)$.
- **A3.** [Kiểm tra kết thúc.] Nếu $x_k \ne 0$, đặt $r \leftarrow 0$; ngược lại đặt $r \leftarrow r + 1$, và chuyển sang A6 nếu $r = n - 1$. (Ta vừa thấy $r$ số không liên tiếp.)
- **A4.** [Dịch.] Đặt $k \leftarrow (k - 1) \bmod n$ và $j \leftarrow (j - 1) \bmod n$. Trong Trường hợp 2 đặt thêm $i \leftarrow (i - 1) \bmod n$ và $h \leftarrow (h - 1) \bmod n$.
- **A5.** [Tính một bit mới.] Đặt $x_k \leftarrow x_k \oplus x_j$ [Trường hợp 1] hoặc $x_k \leftarrow x_k \oplus x_j \oplus x_i \oplus x_h$ [Trường hợp 2]. Quay lại A2.
- **A6.** [Hoàn tất.] Thăm $(0, \ldots, 0)$ và kết thúc. $\blacksquare$

Các tham số độ lệch thích hợp $s$ và có thể cả $t$ gần như chắc chắn tồn tại với mọi $n$, bởi vì các đa thức nguyên thủy rất dồi dào; ví dụ, tám lựa chọn khác nhau của $(s, t)$ đều hoạt động được khi $n = 32$, và Bảng 1 chỉ đơn thuần liệt kê lựa chọn nhỏ nhất.

<!-- [Vol. 4A | Book Page 304 | PDF Page 321] -->
<a id="page-304"></a>

Tuy nhiên, một chứng minh chặt chẽ về sự tồn tại trong mọi trường hợp vẫn vượt quá xa trình độ tri thức toán học hiện tại.

Phép dựng đầu tiên của chúng ta cho các chu trình de Bruijn, trong (55), mang tính đại số, dựa vào lý thuyết trường hữu hạn để đảm bảo tính đúng đắn. Một phương pháp tương tự hoạt động khi $m$ không phải là số nguyên tố xuất hiện trong bài tập 3.2.2–21. Ngược lại, phép dựng tiếp theo của chúng ta sẽ thuần túy mang tính tổ hợp. Trên thực tế, nó có liên hệ mật thiết với ý tưởng về các mã Gray mô-đun cơ số $m$.

**Thuật toán R** (*Sinh chu trình de Bruijn đệ quy*). Giả sử $f()$ là một đồng thường trình (coroutine) sẽ xuất ra các chữ số liên tiếp của một chu trình de Bruijn cơ số $m$ có độ dài $m^n$, bắt đầu bằng $n$ số không, khi nó được gọi lặp đi lặp lại. Thuật toán này là một đồng thường trình tương tự xuất ra một chu trình có độ dài $m^{n+1}$, miễn là $n \ge 2$. Nó duy trì ba biến cục bộ riêng $x$, $y$, và $t$; biến $x$ ban đầu phải bằng không.

- **R1.** [Xuất.] Xuất $x$. Chuyển sang R3 nếu $x \ne 0$ và $t \ge n$.
- **R2.** [Gọi $f$.] Đặt $y \leftarrow f()$.
- **R3.** [Đếm các số một.] Nếu $y = 1$, đặt $t \leftarrow t + 1$; ngược lại đặt $t \leftarrow 0$.
- **R4.** [Bỏ qua một bước?] Nếu $t = n$ và $x \ne 0$, quay lại R2.
- **R5.** [Điều chỉnh $x$.] Đặt $x \leftarrow (x + y) \bmod m$ và quay lại R1. $\blacksquare$

Ví dụ, cho $m = 3$ và $n = 2$. Nếu $f()$ tạo ra chu trình độ dài 9 vô hạn

$$001102122\;\;001102122\;\;0\ldots, \tag{57}$$

thì Thuật toán R sẽ tạo ra chu trình độ dài 27 vô hạn sau đây tại bước R1:

$$\begin{aligned}
y &= \phantom{0}001021220011110212200102122\;\;001\ldots \\
t &= \phantom{0}001001000012340010000100100\;\;001\ldots \\
x &= 000110102220120020211122121\;\;0001\ldots
\end{aligned}$$

Chứng minh rằng Thuật toán R hoạt động chính xác rất thú vị và giàu tính gợi mở (xem bài tập 93). Và chứng minh của thuật toán tiếp theo, vốn *nhân đôi* kích thước cửa sổ $n$, lại càng thú vị hơn nữa (xem bài tập 95).

**Thuật toán D** (*Sinh chu trình de Bruijn đệ quy kép*). Giả sử $f()$ và $f'()$ là các đồng thường trình mà mỗi đồng thường trình sẽ xuất ra các chữ số liên tiếp của một chu trình de Bruijn cơ số $m$ có độ dài $m^n$ khi được gọi lặp đi lặp lại, bắt đầu bằng $n$ số không. (Hai chu trình có thể giống hệt nhau, nhưng chúng phải được sinh bởi các đồng thường trình độc lập, bởi vì ta sẽ tiêu thụ các giá trị của chúng với tốc độ khác nhau.) Thuật toán này là một đồng thường trình tương tự xuất ra một chu trình có độ dài $m^{2n}$. Nó duy trì sáu biến cục bộ riêng $x$, $y$, $t$, $x'$, $y'$, và $t'$; các biến $x$ và $x'$ ban đầu phải bằng $m$.

Tham số đặc biệt $r$ phải được đặt bằng một giá trị hằng sao cho

$$0 \le r \le m \qquad\text{và}\qquad \gcd(m^n - r,\; m^n + r) = 2. \tag{58}$$

Lựa chọn tốt nhất thường là $r = 1$ khi $m$ lẻ và $r = 2$ khi $m$ chẵn.

- **D1.** [Có thể gọi $f$.] Nếu $t \ne n$ hoặc $x \ge r$, đặt $y \leftarrow f()$.
- **D2.** [Đếm số lần lặp.] Nếu $x \ne y$, đặt $x \leftarrow y$ và $t \leftarrow 1$. Ngược lại đặt $t \leftarrow t + 1$.
- **D3.** [Xuất từ $f$.] Xuất giá trị hiện tại của $x$.

<!-- [Vol. 4A | Book Page 305 | PDF Page 322] -->
<a id="page-305"></a>

- **D4.** [Gọi $f'$.] Đặt $y' \leftarrow f'()$.
- **D5.** [Đếm số lần lặp.] Nếu $x' \ne y'$, đặt $x' \leftarrow y'$ và $t' \leftarrow 1$. Ngược lại đặt $t' \leftarrow t' + 1$.
- **D6.** [Có thể từ chối $f'$.] Nếu $t' = n$ và $x' < r$ và hoặc $t < n$ hoặc $x' < x$, chuyển sang D4. Nếu $t' = n$ và $x' < r$ và $x' = x$, chuyển sang D3.
- **D7.** [Xuất từ $f'$.] Xuất giá trị hiện tại của $x'$. Quay lại D3 nếu $t' = n$ và $x' < r$; ngược lại quay lại D1. $\blacksquare$

Ý tưởng cơ bản của Thuật toán D là xuất luân phiên từ $f()$ và $f'()$, thực hiện các điều chỉnh đặc biệt khi một trong hai dãy sinh ra $n$ giá trị $x$ liên tiếp với $x < r$. Ví dụ, khi $f()$ và $f'()$ tạo ra chu trình độ dài 9 (57), ta lấy $r = 1$ và thu được

$$\begin{aligned}
t \text{ ở bước D2:} &\;\; 12\;\; 31211112\;\; 12312111\;\; 12123121\;\; 11121231\;\; 21111212\;\; \ldots \\
x \text{ ở bước D3:} &\;\; 00001102122\;\; 00011021\;\; 22000110\;\; 21220001\;\; 102122000\;\; \ldots \\
\boldsymbol{t'} \textbf{ ở bước D5:} &\;\; \mathbf{121211112121211112121211112121211112121211112121}\;\; \ldots \\
\boldsymbol{x'} \textbf{ ở bước D7:} &\;\; \mathbf{0\;\; 11021220\;\; 11021220\;\; 11021220\;\; 11021220\;\; 11021220\;\; 1}\;\; \ldots;
\end{aligned}$$

do đó chu trình độ dài 81 được tạo ra ở các bước D3 và **D7** là $0\mathbf{0}001\mathbf{1}0\mathbf{0}1\mathbf{2}1\mathbf{1}0\mathbf{2}2\mathbf{2}1\mathbf{0}\ldots 2\mathbf{2}2\mathbf{2}\,0000\mathbf{1}\ldots\,$.

Trường hợp $m = 2$ của Thuật toán R được khám phá bởi Abraham Lempel [*IEEE Trans.* **C-19** (1970), 1204–1209]; Thuật toán D mãi hơn 25 năm sau mới được khám phá ra [C. J. Mitchell, T. Etzion, và K. G. Paterson, *IEEE Trans.* **IT-42** (1996), 1472–1478]. Bằng cách sử dụng kết hợp chúng, bắt đầu với các đồng thường trình đơn giản cho $n = 2$ dựa trên (54), ta có thể xây dựng một họ thú vị gồm các đồng thường trình phối hợp nhau để sinh một chu trình de Bruijn có độ dài $m^n$ cho bất kỳ $m \ge 2$ và $n \ge 2$ mong muốn nào, chỉ sử dụng $O(\log n)$ phép tính đơn giản cho mỗi chữ số đầu ra. (Xem bài tập 96.) Hơn nữa, trong trường hợp đơn giản nhất $m = 2$, "phương pháp R&D" kết hợp này có tính chất là đầu ra thứ $k$ của nó có thể được tính trực tiếp, như một hàm của $k$, bằng cách thực hiện $O(n\log n)$ phép toán đơn giản trên các số $n$ bit. Ngược lại, với bất kỳ mẫu $n$ bit $\beta$ cho trước nào, vị trí của $\beta$ trong chu trình cũng có thể được tính trong $O(n\log n)$ bước. (Xem các bài tập 97–99.) Hiện chưa có họ chu trình de Bruijn nhị phân nào khác được biết là có tính chất sau này.

Phép dựng thứ ba của chúng ta cho các chu trình de Bruijn dựa trên lý thuyết về các xâu nguyên tố (prime strings), vốn sẽ có tầm quan trọng to lớn đối với chúng ta khi nghiên cứu đối sánh mẫu trong Chương 9. Giả sử $\gamma = \alpha\beta$ là phép ghép nối của hai xâu; ta nói rằng $\alpha$ là một *tiền tố* (prefix) của $\gamma$ và $\beta$ là một *hậu tố* (suffix). Một tiền tố hoặc hậu tố của $\gamma$ được gọi là *thực sự* (proper) nếu độ dài của nó dương nhưng nhỏ hơn độ dài của $\gamma$. Như vậy $\beta$ là một hậu tố thực sự của $\alpha\beta$ khi và chỉ khi $\alpha \ne \epsilon$ và $\beta \ne \epsilon$.

**Định nghĩa P.** *Một xâu là* nguyên tố (prime) *nếu nó khác rỗng và nhỏ hơn (theo thứ tự từ điển) tất cả các hậu tố thực sự của nó.* $\blacksquare$

Ví dụ, $01101$ không phải là nguyên tố, bởi vì nó lớn hơn $01$; nhưng $01102$ là nguyên tố, bởi vì nó nhỏ hơn $1102$, $102$, $02$, và $2$. (Ta giả sử rằng các xâu được cấu thành từ các chữ cái, chữ số, hoặc các ký hiệu khác từ một bảng chữ cái được sắp thứ tự tuyến tính. Thứ tự từ điển là cách thông thường để so sánh các xâu, nên ta viết $\alpha < \beta$ và nói rằng $\alpha$ nhỏ hơn $\beta$ khi $\alpha$ nhỏ hơn $\beta$ theo thứ tự từ điển. Đặc biệt, ta luôn có $\alpha \le \alpha\beta$, và $\alpha < \alpha\beta$ khi và chỉ khi $\beta \ne \epsilon$.)

<!-- [Vol. 4A | Book Page 306 | PDF Page 323] -->
<a id="page-306"></a>

Các xâu nguyên tố thường được gọi là *các từ Lyndon* (Lyndon words), bởi vì chúng được giới thiệu bởi R. C. Lyndon [*Trans. Amer. Math. Soc.* **77** (1954), 202–215]; Lyndon gọi chúng là "các dãy tiêu chuẩn" (standard sequences). Thuật ngữ đơn giản hơn "nguyên tố" là hoàn toàn xác đáng nhờ định lý phân tích thành nhân tử cơ bản trong bài tập 101. Tuy nhiên, chúng ta sẽ tiếp tục ngầm bày tỏ sự kính trọng đối với Lyndon bằng cách thường xuyên sử dụng chữ cái $\lambda$ để ký hiệu các xâu nguyên tố.

Một số tính chất quan trọng nhất của các xâu nguyên tố đã được suy ra bởi Chen, Fox, và Lyndon trong một bài báo quan trọng về lý thuyết nhóm [*Annals of Math.* (2) **68** (1958), 81–95], bao gồm kết quả dễ nhưng cơ bản sau đây:

**Định lý P.** *Một xâu khác rỗng nhỏ hơn tất cả các phép dịch vòng quanh của nó là xâu nguyên tố.*

(Các phép dịch vòng quanh của $a_1\ldots a_n$ là $a_2\ldots a_n a_1$, $a_3\ldots a_n a_1 a_2$, $\ldots$, $a_n a_1\ldots a_{n-1}$.)

*Chứng minh.* Giả sử $\gamma = \alpha\beta$ không nguyên tố, bởi vì $\alpha \ne \epsilon$ và $\gamma \ge \beta \ne \epsilon$; nhưng giả sử $\gamma$ lại nhỏ hơn phép dịch vòng quanh $\beta\alpha$ của nó. Khi đó các điều kiện $\beta \le \gamma < \beta\alpha$ kéo theo rằng $\gamma = \beta\theta$ với một xâu $\theta < \alpha$ nào đó. Do đó, nếu $\gamma$ cũng nhỏ hơn phép dịch vòng quanh $\theta\beta$ của nó, ta có $\theta < \alpha < \alpha\beta < \theta\beta$. Nhưng điều đó là không thể, bởi vì $\alpha$ và $\theta$ có cùng độ dài. $\blacksquare$

Gọi $L_m(n)$ là số lượng xâu nguyên tố cơ số $m$ có độ dài $n$. Mọi xâu $a_1\ldots a_n$, cùng với các phép dịch vòng quanh của nó, mang lại $d$ xâu phân biệt ứng với một ước số $d$ nào đó của $n$, tương ứng với đúng một xâu nguyên tố có độ dài $d$. Ví dụ, từ $010010$ ta cũng thu được $100100$ và $001001$ bằng phép dịch vòng quanh, và phần nhỏ nhất trong các phần tuần hoàn $\{010, 100, 001\}$ là xâu nguyên tố $001$. Do đó ta phải có

$$\sum_{d \backslash n} d L_m(d) = m^n, \qquad \text{với mọi } m, n \ge 1. \tag{59}$$

Họ phương trình này có thể giải được để tìm $L_m(n)$ bằng cách sử dụng bài tập 4.5.3–28(a), và ta thu được

$$L_m(n) = \frac{1}{n} \sum_{d \backslash n} \mu(d) m^{n/d}. \tag{60}$$

Trong thập niên 1970, Harold Fredricksen và James Maiorana đã khám phá ra một cách đơn giản tuyệt đẹp để sinh tất cả các xâu nguyên tố cơ số $m$ có độ dài bằng $n$ hoặc nhỏ hơn, theo thứ tự tăng dần [*Discrete Math.* **23** (1978), 207–210]. Trước khi sẵn sàng để hiểu thuật toán của họ, ta cần xét *mở rộng bậc $n$* ($n$-extension) của một xâu khác rỗng $\lambda$, cụ thể là $n$ ký tự đầu tiên của xâu vô hạn $\lambda\lambda\lambda\ldots\,$. Ví dụ, mở rộng bậc $10$ của $123$ là $1231231231$. Tổng quát nếu $\lvert\lambda\rvert = k$, mở rộng bậc $n$ của nó là $\lambda^{\lfloor n/k \rfloor}\lambda'$, trong đó $\lambda'$ là tiền tố của $\lambda$ có độ dài là $n \bmod k$.

**Định nghĩa Q.** *Một xâu là* tiền nguyên tố (preprime) *nếu nó là một tiền tố khác rỗng của một xâu nguyên tố, trên một bảng chữ cái nào đó.* $\blacksquare$

**Định lý Q.** *Một xâu có độ dài $n > 0$ là tiền nguyên tố khi và chỉ khi nó là mở rộng bậc $n$ của một xâu nguyên tố $\lambda$ có độ dài $k \le n$. Xâu nguyên tố này được xác định duy nhất.*

*Chứng minh.* Xem bài tập 105. $\blacksquare$

<!-- [Vol. 4A | Book Page 307 | PDF Page 324] -->
<a id="page-307"></a>

Định lý Q phát biểu rằng, về bản chất, có một tương ứng một-một giữa các xâu nguyên tố có độ dài $\le n$ và các xâu tiền nguyên tố có độ dài $n$. Thuật toán sau đây sinh tất cả các trường hợp cơ số $m$, theo thứ tự tăng dần.

**Thuật toán F** (*Sinh xâu nguyên tố và tiền nguyên tố*). Thuật toán này thăm tất cả các bộ $n$ cơ số $m$ $(a_1, \ldots, a_n)$ sao cho xâu $a_1\ldots a_n$ là tiền nguyên tố. Nó cũng xác định chỉ số $j$ sao cho $a_1\ldots a_n$ là mở rộng bậc $n$ của xâu nguyên tố $a_1\ldots a_j$.

- **F1.** [Khởi tạo.] Đặt $a_1 \leftarrow \cdots \leftarrow a_n \leftarrow 0$ và $j \leftarrow 1$; đồng thời đặt $a_0 \leftarrow -1$.
- **F2.** [Thăm.] Thăm $(a_1, \ldots, a_n)$ với chỉ số $j$.
- **F3.** [Chuẩn bị tăng.] Đặt $j \leftarrow n$. Sau đó nếu $a_j = m - 1$, giảm $j$ cho đến khi tìm thấy $a_j < m - 1$.
- **F4.** [Cộng một.] Kết thúc nếu $j = 0$. Ngược lại đặt $a_j \leftarrow a_j + 1$. (Bây giờ $a_1\ldots a_j$ là nguyên tố, theo bài tập 105(a).)
- **F5.** [Tạo mở rộng bậc $n$.] Với $k \leftarrow j + 1, \ldots, n$ (theo thứ tự này) đặt $a_k \leftarrow a_{k-j}$. Quay lại F2. $\blacksquare$

Ví dụ, Thuật toán F thăm $32$ xâu tiền nguyên tố tam phân khi $m = 3$ và $n = 4$:

$$\begin{matrix}
0_{\wedge}000 & 0011_{\wedge} & 0022_{\wedge} & 0111_{\wedge} & 0122_{\wedge} & 0212_{\wedge} & 1_{\wedge}111 & 12_{\wedge}12 \\
0001_{\wedge} & 0012_{\wedge} & 01_{\wedge}01 & 0112_{\wedge} & 02_{\wedge}02 & 022_{\wedge}0 & 1112_{\wedge} & 122_{\wedge}1 \\
0002_{\wedge} & 002_{\wedge}0 & 0102_{\wedge} & 012_{\wedge}0 & 021_{\wedge}0 & 0221_{\wedge} & 112_{\wedge}1 & 1222_{\wedge} \\
001_{\wedge}0 & 0021_{\wedge} & 011_{\wedge}0 & 0121_{\wedge} & 0211_{\wedge} & 0222_{\wedge} & 1122_{\wedge} & 2_{\wedge}222
\end{matrix} \tag{61}$$

(Các chữ số đứng trước '$_{\wedge}$' là các xâu nguyên tố $0, 0001, 0002, 001, 0011, \ldots, 2$.)

Định lý Q giải thích tại sao thuật toán này đúng, bởi vì các bước F3 và F4 hiển nhiên tìm ra xâu nguyên tố cơ số $m$ nhỏ nhất có độ dài $\le n$ lớn hơn xâu tiền nguyên tố trước đó $a_1\ldots a_n$. Lưu ý rằng sau khi $a_1$ tăng từ $0$ lên $1$, thuật toán tiếp tục thăm tất cả các xâu nguyên tố và tiền nguyên tố cơ số $(m - 1)$, được cộng tăng thêm bởi $1\ldots 1$.

Thuật toán F khá đẹp, nhưng nó có liên quan gì đến các chu trình de Bruijn? Bây giờ là lúc tiết lộ điểm đắt giá nhất: Nếu ta xuất ra các chữ số $a_1, \ldots, a_j$ ở bước F2 bất cứ khi nào $j$ là một ước số của $n$, thì dãy gồm tất cả các chữ số như vậy tạo thành một chu trình de Bruijn! Ví dụ, trong trường hợp $m = 3$ và $n = 4$, $81$ chữ số sau đây được xuất ra:

$$\begin{gathered}
0\, 0001\, 0002\, 0011\, 0012\, 0021\, 0022\, 01\, 0102\, 0111\, 0112 \\
\qquad\qquad\qquad 0121\, 0122\, 02\, 0211\, 0212\, 0221\, 0222\, 1\, 1112\, 1122\, 12\, 1222\, 2.
\end{gathered} \tag{62}$$

(Ta bỏ qua các xâu nguyên tố $001, 002, 011, \ldots, 122$ của (61) bởi vì độ dài của chúng không phải là ước của $4$.) Những lý do ẩn đằng sau tính chất gần như kỳ diệu này được khám phá trong bài tập 108. Lưu ý rằng chu trình có độ dài chính xác, theo (59).

Có một khía cạnh mà theo đó các đầu ra của thủ tục này thực sự tương đương với "ông tổ" của tất cả các phép dựng chu trình de Bruijn hoạt động được cho mọi $m$ và $n$, cụ thể là phép dựng được công bố lần đầu tiên bởi M. H. Martin trong *Bull. Amer. Math. Soc.* **40** (1934), 859–864: Chu trình gốc của Martin cho $m = 3$ và $n = 4$ là $2222122202211\ldots 10000$, tức là phần bù hai của (62). Trên thực tế, Fredricksen và Maiorana đã khám phá ra Thuật toán F gần như tình cờ trong khi đang tìm kiếm một

<!-- [Vol. 4A | Book Page 308 | PDF Page 325] -->
<a id="page-308"></a>

cách đơn giản để sinh dãy của Martin. Mối liên hệ tường minh giữa thuật toán của họ và các xâu tiền nguyên tố đã không được nhận ra cho đến nhiều năm sau, khi Ruskey, Savage, và Wang thực hiện một phân tích cẩn thận về thời gian chạy [*J. Algorithms* **13** (1992), 414–430]. Các kết quả chính của phân tích đó xuất hiện trong bài tập 107, cụ thể là

- i) Giá trị trung bình của $n - j$ trong các bước F3 và F5 xấp xỉ bằng $1/(m - 1)$.
- ii) Tổng thời gian chạy để tạo ra một chu trình de Bruijn như (62) là $O(m^n)$.

### BÀI TẬP

**1.** *[10]* Hãy giải thích cách sinh tất cả các bộ $n$ $(a_1, \ldots, a_n)$ trong đó $l_j \le a_j \le u_j$, khi biết các cận dưới $l_j$ và các cận trên $u_j$ cho mỗi thành phần. (Giả sử rằng $l_j \le u_j$.)

**2.** *[15]* Bộ $n$ thứ $1000000$ được thăm bởi Thuật toán M là gì nếu $n = 10$ và $m_j = j$ với $1 \le j \le n$? *Gợi ý:* $\left[\begin{smallmatrix} 0, & 0, & 1, & 2, & 3, & 0, & 2, & 7, & 1, & 0 \\ 1, & 2, & 3, & 4, & 5, & 6, & 7, & 8, & 9, & 10 \end{smallmatrix}\right] = 1000000$.

▶ **3.** *[M20]* Thuật toán M thực hiện bước M4 bao nhiêu lần?

▶ **4.** *[18]* Trên hầu hết các máy tính, việc đếm lùi về $0$ nhanh hơn là đếm tiến lên $m$. Hãy sửa lại Thuật toán M sao cho nó thăm tất cả các bộ $n$ theo thứ tự ngược lại, bắt đầu với $(m_1 - 1, \ldots, m_n - 1)$ và kết thúc với $(0, \ldots, 0)$.

▶ **5.** *[20]* Các thuật toán chẳng hạn như "biến đổi Fourier nhanh" (bài tập 4.6.4–14) thường kết thúc với một mảng các câu trả lời theo thứ tự đảo ngược bit, có $A[(b_0\ldots b_{n-1})_2]$ ở vị trí lẽ ra cần có $A[(b_{n-1}\ldots b_0)_2]$. Đâu là một cách tốt để sắp xếp lại các câu trả lời về đúng thứ tự? [*Gợi ý:* Phản xạ Thuật toán M.]

**6.** *[M17]* Chứng minh (7), công thức cơ bản cho mã nhị phân Gray.

**7.** *[20]* Hình 30(b) cho thấy mã nhị phân Gray cho một đĩa được chia thành $16$ hình quạt. Đâu sẽ là một mã kiểu Gray tốt để sử dụng nếu số lượng hình quạt là $12$ hoặc $60$ (cho giờ hoặc phút trên mặt đồng hồ), hoặc $360$ (cho số độ trong một đường tròn)?

**8.** *[15]* Đâu là một cách dễ dàng để duyệt qua tất cả các xâu $n$ bit có tính chẵn lẻ chẵn, chỉ thay đổi hai bit ở mỗi bước?

**9.** *[16]* Nước đi nào nên tiếp nối Hình 31, khi giải trò chơi tháo vòng Trung Hoa?

▶ **10.** *[M21]* Hãy tìm một công thức đơn giản cho tổng số bước $A_n$ hoặc $B_n$ trong đó một vòng được (a) tháo ra hoặc (b) lắp vào, trong thủ tục ngắn nhất để tháo $n$ vòng Trung Hoa. Ví dụ, $A_3 = 4$ và $B_3 = 1$.

**11.** *[M22]* (H. J. Purkiss, 1865.) Hai vòng nhỏ nhất của trò chơi tháo vòng Trung Hoa thực ra có thể được lắp vào hoặc tháo ra khỏi thanh sắt đồng thời. Trò chơi đòi hỏi bao nhiêu bước khi những nước đi tăng tốc như vậy được cho phép?

▶ **12.** *[25]* *Các phân tích có thứ tự* (compositions) của $n$ là các dãy số nguyên dương có tổng bằng $n$. Ví dụ, các phân tích có thứ tự của $4$ là $1111, 112, 121, 13, 211, 22, 31$, và $4$. Một số nguyên $n$ có đúng $2^{n-1}$ phân tích có thứ tự, tương ứng với tất cả các tập con của các điểm $\{1, \ldots, n - 1\}$ có thể được dùng để chia khoảng $(0 \mathinner{.\,.} n)$ thành các khoảng con có kích thước nguyên.
- **a)** Hãy thiết kế một thuật toán phi vòng lặp để sinh tất cả các phân tích có thứ tự của $n$, biểu diễn mỗi phân tích như một mảng tuần tự gồm các số nguyên $s_1 s_2\ldots s_j$.
- **b)** Tương tự, hãy thiết kế một thuật toán phi vòng lặp biểu diễn ngầm các phân tích có thứ tự trong một mảng các con trỏ $q_0 q_1\ldots q_t$, trong đó các phần tử của phân tích là $(q_0 - q_1)(q_1 - q_2)\ldots(q_{t-1} - q_t)$ và ta có $q_0 = n$, $q_t = 0$. Ví dụ, phân tích có thứ tự $211$ sẽ được biểu diễn theo lược đồ này bởi các con trỏ $q_0 = 4$, $q_1 = 2$, $q_2 = 1$, $q_3 = 0$, và với $t = 3$.

<!-- [Vol. 4A | Book Page 309 | PDF Page 326] -->
<a id="page-309"></a>

**13.** *[21]* Tiếp tục bài tập trước, hãy tính thêm hệ số đa thức $C = \binom{n}{s_1, \ldots, s_j}$ để sử dụng khi phân tích có thứ tự $s_1\ldots s_j$ đang được thăm.

**14.** *[20]* Hãy thiết kế một thuật toán để sinh tất cả các xâu $a_1\ldots a_j$ sao cho $0 \le j \le n$ và $0 \le a_i < m_i$ với $1 \le i \le j$, theo thứ tự từ điển. Ví dụ, nếu $m_1 = m_2 = n = 2$, thuật toán của bạn phải lần lượt thăm $\epsilon, 0, 00, 01, 1, 10, 11$.

▶ **15.** *[25]* Hãy thiết kế một thuật toán *phi vòng lặp* để sinh các xâu của bài tập trước. Tất cả các xâu có cùng độ dài phải được thăm theo thứ tự từ điển như trước, nhưng các xâu có độ dài khác nhau có thể được trộn lẫn theo bất kỳ cách thuận tiện nào. Ví dụ, $0, 00, 01, \epsilon, 10, 11, 1$ là một thứ tự chấp nhận được khi $m_1 = m_2 = n = 2$.

**16.** *[23]* Một thuật toán phi vòng lặp hiển nhiên không thể sinh tất cả các véc-tơ nhị phân $(a_1, \ldots, a_n)$ theo thứ tự từ điển, bởi vì số lượng thành phần $a_j$ cần thay đổi giữa các lần thăm liên tiếp không bị chặn. Tuy nhiên, hãy chỉ ra rằng việc sinh theo thứ tự từ điển phi vòng lặp thực sự trở nên khả thi nếu sử dụng biểu diễn *liên kết* thay vì biểu diễn tuần tự: Giả sử có $2n + 1$ nút $\{0, 1, \ldots, 2n\}$, mỗi nút chứa một trường $\text{LINK}$. Bộ $n$ nhị phân $(a_1, \ldots, a_n)$ được biểu diễn bằng cách đặt

$$\begin{aligned}
\text{LINK}(0) &= 1 + na_1; \\
\text{LINK}(j - 1 + na_{j-1}) &= j + na_j, \qquad \text{với } 1 < j \le n; \\
\text{LINK}(n + na_n) &= 0;
\end{aligned}$$

$n$ trường $\text{LINK}$ còn lại có thể nhận bất kỳ giá trị thuận tiện nào.

**17.** *[20]* Một phép dựng nổi tiếng được gọi là *bản đồ Karnaugh* [M. Karnaugh, *Amer. Inst. Elect. Eng. Trans.* **72**, part I (1953), 593–599] sử dụng mã nhị phân Gray trong hai chiều để hiển thị tất cả các số 4 bit trên một mặt xuyến $4 \times 4$:

$$\begin{array}{|cccc|}
\hline
0000 & 0001 & 0011 & 0010 \\
0100 & 0101 & 0111 & 0110 \\
1100 & 1101 & 1111 & 1110 \\
1000 & 1001 & 1011 & 1010 \\
\hline
\end{array}$$

(Các phần tử của một mặt xuyến "cuộn vòng" ở bên trái và bên phải đồng thời cả ở phía trên và phía dưới — giống hệt như thể chúng là các viên gạch lát, được nhân bản vô hạn lần trên một mặt phẳng.) Hãy chỉ ra rằng, tương tự, tất cả các số 6 bit có thể được sắp xếp trên một mặt xuyến $8 \times 8$ sao cho chỉ có một vị trí tọa độ thay đổi khi ta di chuyển theo hướng bắc, nam, đông, hoặc tây từ bất kỳ điểm nào.

▶ **18.** *[20]* *Trọng số Lee* (Lee weight) của một véc-tơ $u = (u_1, \ldots, u_n)$, trong đó mỗi thành phần thỏa mãn $0 \le u_j < m_j$, được định nghĩa là

$$\nu_L(u) = \sum_{j=1}^n \min(u_j, m_j - u_j);$$

và *khoảng cách Lee* (Lee distance) giữa hai véc-tơ như vậy $u$ và $v$ là

$$d_L(u, v) = \nu_L(u - v), \qquad \text{trong đó } u - v = \bigl((u_1 - v_1) \bmod m_1, \ldots, (u_n - v_n) \bmod m_n\bigr).$$

(Đây là số bước tối thiểu cần thiết để biến đổi $u$ thành $v$ nếu ta điều chỉnh một thành phần $u_j$ nào đó một lượng $\pm 1$ (modulo $m_j$) ở mỗi bước.)

Một véc-tơ tứ phân có $m_j = 4$ với $1 \le j \le n$, và một véc-tơ nhị phân có mọi $m_j = 2$. Hãy tìm một tương ứng một-một đơn giản giữa các véc-tơ tứ phân $u = (u_1, \ldots, u_n)$ và các véc-tơ nhị phân $u' = (u'_1, \ldots, u'_{2n})$, có tính chất là $\nu_L(u) = \nu(u')$ và $d_L(u, v) = \nu(u' \oplus v')$.

<!-- [Vol. 4A | Book Page 310 | PDF Page 327] -->
<a id="page-310"></a>

**19.** *[23]* (*Mã bát phân — The octacode.*) Đặt $g(x) = x^3 + 2x^2 + x - 1$.
- **a)** Hãy sử dụng một trong các thuật toán ở mục này để tính giá trị $\sum z_{u_0} z_{u_1} z_{u_2} z_{u_3} z_{u_4} z_{u_5} z_{u_6} z_{u_\infty}$, một đa thức theo các biến $z_0$, $z_1$, $z_2$, và $z_3$, lấy tổng trên tất cả $256$ đa thức

$$(v_0 + v_1 x + v_2 x^2 + v_3 x^3)g(x) \bmod 4 = u_0 + u_1 x + u_2 x^2 + u_3 x^3 + u_4 x^4 + u_5 x^5 + u_6 x^6$$

với $0 \le v_0, v_1, v_2, v_3 < 4$, trong đó $u_\infty$ được chọn sao cho $0 \le u_\infty < 4$ và $(u_0 + u_1 + u_2 + u_3 + u_4 + u_5 + u_6 + u_\infty) \bmod 4 = 0$.
- **b)** Hãy xây dựng một tập hợp gồm $256$ số 16 bit khác nhau ở ít nhất sáu vị trí bit khác nhau. (Một tập hợp như vậy, được khám phá lần đầu bởi Nordstrom và Robinson [*Information and Control* **11** (1967), 613–616], về bản chất là duy nhất.)

**20.** *[M36]* Các từ mã 16 bit trong bài tập trước có thể được sử dụng để truyền $8$ bit thông tin, cho phép sửa lỗi truyền tin nếu bất kỳ một hoặc hai bit nào bị hỏng; hơn nữa, các lỗi sẽ được phát hiện (nhưng không nhất thiết sửa được) nếu bất kỳ ba bit nào bị nhận sai. Hãy nghĩ ra một thuật toán hoặc tìm ra từ mã gần nhất với một số 16 bit cho trước $u'$ hoặc xác định rằng ít nhất ba bit của $u'$ bị lỗi. Thuật toán của bạn giải mã số $(1100100100001111)_2$ như thế nào? [*Gợi ý:* Sử dụng các sự kiện là $x^7 \equiv 1$ (modulo $g(x)$ và $4$), và mọi đa thức tứ phân có bậc $< 3$ đều đồng dư với $x^j + 2x^k$ (modulo $g(x)$ và $4$) với $j, k \in \{0, 1, 2, 3, 4, 5, 6, \infty\}$ nào đó, trong đó $x^\infty = 0$.]

**21.** *[M30]* Một khối lập phương con $t$ chiều của một khối lập phương $n$ chiều có thể được biểu diễn bởi một xâu như $\ast\ast 10\ast\ast 0\ast$, chứa $t$ dấu hoa thị và $n - t$ bit được chỉ định. Nếu tất cả $2^n$ bộ $n$ nhị phân được viết theo thứ tự từ điển, các phần tử thuộc về một khối lập phương con như vậy xuất hiện thành $2^{t'}$ cụm gồm các mục liên tiếp, trong đó $t'$ là số lượng dấu hoa thị nằm ở bên trái của bit được chỉ định ngoài cùng bên phải. (Trong ví dụ đã cho, $n = 8$, $t = 5$, và $t' = 4$.) Nhưng nếu các bộ $n$ được viết theo thứ tự nhị phân Gray, số lượng cụm có thể giảm xuống. Ví dụ, các khối lập phương con $(n - 1)$ chiều $\ast\ldots\ast 0$ và $\ast\ldots\ast 1$ chỉ xuất hiện trong tương ứng $2^{n-2} + 1$ và $2^{n-2}$ cụm, khi sử dụng thứ tự nhị phân Gray, chứ không phải trong $2^{n-1}$ cụm.
- **a)** Hãy giải thích cách tính $C(\alpha)$, số lượng cụm nhị phân Gray của khối lập phương con được xác định bởi một xâu $\alpha$ cho trước gồm các dấu hoa thị, các số $0$, và các số $1$. $C(\ast\ast 10\ast\ast 0\ast)$ bằng bao nhiêu?
- **b)** Chứng minh rằng $C(\alpha)$ luôn nằm giữa $2^{t'-1}$ và $2^{t'}$, tính cả hai đầu mút.
- **c)** Giá trị trung bình của $C(\alpha)$, lấy trên tất cả $2^{n-t}\binom{n}{t}$ khối lập phương con $t$ chiều khả dĩ, là bao nhiêu?

▶ **22.** *[22]* Một "khối lập phương con phải" là một khối lập phương con chẳng hạn như $0110\ast\ast$ trong đó tất cả các dấu hoa thị đều xuất hiện sau tất cả các chữ số được chỉ định. Bất kỳ trie nhị phân nào (Mục 6.3) cũng có thể được coi là một cách phân hoạch một khối lập phương thành các khối lập phương con phải rời nhau, như trong Hình 36(a). Nếu ta đổi chỗ các trie con trái và phải của mọi trie con phải, tiến hành từ gốc đi xuống, ta thu được một *trie nhị phân Gray*, như trong Hình 36(b).

Hãy chứng minh rằng nếu các "nút lá" (lieves) của một trie nhị phân Gray được duyệt theo thứ tự, từ trái sang phải, thì các nút lá liên tiếp tương ứng với các khối lập phương con kề nhau. (Các khối lập phương con là kề nhau nếu chúng chứa các đỉnh kề nhau. Ví dụ, $00\ast\ast$ kề với $011\ast$ bởi vì cái thứ nhất chứa $0010$ và cái thứ hai chứa $0110$; nhưng $011\ast$ không kề với $10\ast\ast$.)

![Hình 36. (a) Trie nhị phân thông thường. (b) Trie nhị phân Gray.](../../assets/vol4a/fig_07_2_1_1_36.png)

<!-- [Vol. 4A | Book Page 311 | PDF Page 328] -->
<a id="page-311"></a>

**23.** *[20]* Giả sử $g(k) \oplus 2^j = g(l)$. Đâu là một cách đơn giản để tìm $l$, khi biết $j$ và $k$?

**24.** *[M21]* Xét việc mở rộng hàm nhị phân Gray $g$ sang tất cả các số nguyên 2-adic (xem Mục 7.1.3). Hàm ngược tương ứng $g^{[-1]}$ là gì?

▶ **25.** *[M25]* Chứng minh rằng nếu $g(k)$ và $g(l)$ khác nhau ở $t > 0$ bit, và nếu $0 \le k, l < 2^n$, thì $\lceil 2^t/3 \rceil \le \lvert k - l \rvert \le 2^n - \lceil 2^t/3 \rceil$.

**26.** *[25]* (Frank Ruskey.) Với những số nguyên $N$ nào thì ta có thể sinh tất cả các số nguyên không âm nhỏ hơn $N$ theo cách sao cho chỉ có một bit của biểu diễn nhị phân thay đổi ở mỗi bước?

▶ **27.** *[20]* Đặt $S_0 = \{1\}$ và $S_{n+1} = 1/(2 + S_n) \cup 1/(2 - S_n)$; như vậy, ví dụ,

$$S_2 = \left\{\frac{1}{2 + \cfrac{1}{2 + 1}},\, \frac{1}{2 + \cfrac{1}{2 - 1}},\, \frac{1}{2 - \cfrac{1}{2 + 1}},\, \frac{1}{2 - \cfrac{1}{2 - 1}}\right\} = \left\{\frac{3}{7},\, \frac{1}{3},\, \frac{3}{5},\, 1\right\},$$

và $S_n$ có $2^n$ phần tử nằm giữa $\frac{1}{3}$ và $1$. Hãy tính phần tử nhỏ thứ $10^{10}$ của $S_{100}$.

**28.** *[M27]* Một *trung vị* (median) của các xâu $n$ bit $\{\alpha_1, \ldots, \alpha_t\}$, trong đó $\alpha_k$ có biểu diễn nhị phân $\alpha_k = a_{k(n-1)}\ldots a_{k0}$, là một xâu $\hat{\alpha} = a_{n-1}\ldots a_0$ có các bit $a_j$ với $0 \le j < n$ trùng với đa số của các bit $a_{kj}$ với $1 \le k \le t$. (Nếu $t$ chẵn và các bit $\alpha_{kj}$ có một nửa là $0$ và một nửa là $1$, thì bit trung vị $a_j$ có thể là $0$ hoặc $1$.) Ví dụ, các xâu $\{0010, 0100, 0101, 1110\}$ có hai trung vị, $0100$ và $0110$, mà ta có thể ký hiệu là $01\ast 0$.
- **a)** Hãy tìm một cách đơn giản để mô tả các trung vị của $G_t = \{g(0), \ldots, g(t - 1)\}$, tức là $t$ xâu nhị phân Gray đầu tiên, khi $0 < t \le 2^n$.
- **b)** Chứng minh rằng nếu $\alpha = a_{n-1}\ldots a_0$ là một trung vị như vậy, và nếu $2^{n-1} < t < 2^n$, thì xâu $\beta$ thu được từ $\alpha$ bằng cách lấy bù một bit $a_j$ bất kỳ cũng là một phần tử của $G_t$.

**29.** *[M24]* Nếu các giá trị nguyên $k$ được truyền đi dưới dạng các mã nhị phân Gray $n$ bit $g(k)$ và nhận được kèm theo các lỗi được mô tả bởi một mẫu bit $p = (p_{n-1}\ldots p_0)_2$, thì sai số số học trung bình là

$$\frac{1}{2^n} \sum_{k=0}^{2^n-1} \left\lvert g^{[-1]}\bigl(g(k) \oplus p\bigr) - k \right\rvert,$$

giả sử rằng mọi giá trị của $k$ đều có khả năng xảy ra ngang nhau. Hãy chỉ ra rằng tổng này bằng $\sum_{k=0}^{2^n-1} \lvert(k \oplus p) - k\rvert / 2^n$, giống hệt như khi không sử dụng mã nhị phân Gray, và hãy tính giá trị của nó một cách tường minh.

▶ **30.** *[M27]* (*Hoán vị Gray.*) Hãy thiết kế một thuật toán duyệt một lượt (one-pass) để thay thế các phần tử mảng $(X_0, X_1, X_2, \ldots, X_{2^n-1})$ bằng $(X_{g(0)}, X_{g(1)}, X_{g(2)}, \ldots, X_{g(2^n-1)})$, chỉ sử dụng một lượng bộ nhớ phụ hằng số. *Gợi ý:* Coi hàm $g(n)$ như một hoán vị của tất cả các số nguyên không âm, hãy chỉ ra rằng tập hợp

$$L = \bigl\{0, 1, (10)_2, (100)_2, (100\ast)_2, (100\ast 0)_2, (100\ast 0\ast)_2, \ldots\bigr\}$$

là tập hợp *các phần tử dẫn đầu chu trình* (cycle leaders — các phần tử nhỏ nhất của các chu trình).

**31.** *[HM35]* (*Các trường Gray.*) Gọi $f_n(x) = g(r_n(x))$ ký hiệu phép toán phản xạ các bit của một xâu nhị phân $n$ bit như trong bài tập 5 rồi sau đó chuyển đổi sang mã nhị phân Gray. Ví dụ, phép toán $f_3(x)$ biến $(001)_2 \mapsto (110)_2 \mapsto (010)_2 \mapsto (011)_2 \mapsto (101)_2 \mapsto (111)_2 \mapsto (100)_2 \mapsto (001)_2$, do đó tất cả các khả năng khác không đều xuất hiện trong một chu trình duy nhất. Vì vậy ta có thể sử dụng $f_3$ để định nghĩa một trường gồm $8$ phần tử, với $\oplus$ làm

<!-- [Vol. 4A | Book Page 312 | PDF Page 329] -->
<a id="page-312"></a>

toán tử cộng và với phép nhân được định nghĩa bởi quy tắc

$$f_3^{[j]}(1) \times f_3^{[k]}(1) = f_3^{[j+k]}(1) = f_3^{[j]}\bigl(f_3^{[k]}(1)\bigr).$$

Các hàm $f_2$, $f_5$, và $f_6$ cũng có tính chất đẹp đẽ tương tự. Nhưng $f_4$ thì không, bởi vì $f_4\bigl((1011)_2\bigr) = (1011)_2$.

Hãy tìm tất cả các $n \le 100$ mà $f_n$ định nghĩa một trường gồm $2^n$ phần tử.

**32.** *[M20]* Đúng hay sai: Các hàm Walsh thỏa mãn $w_k(-x) = (-1)^k w_k(x)$.

▶ **33.** *[M20]* Chứng minh quy luật từ Rademacher sang Walsh (17).

**34.** *[M21]* *Các hàm Paley* $p_k(x)$ được định nghĩa bởi

$$p_0(x) = 1 \qquad\text{và}\qquad p_k(x) = (-1)^{\lfloor 2x \rfloor k} p_{\lfloor k/2 \rfloor}(2x).$$

Hãy chỉ ra rằng $p_k(x)$ có một biểu thức đơn giản theo các hàm Rademacher, tương tự như (17), và hãy liên hệ các hàm Paley với các hàm Walsh.

**35.** *[HM23]* Ma trận Paley $2^n \times 2^n$ $P_n$ thu được từ các hàm Paley giống hệt như cách ma trận Walsh $W_n$ thu được từ các hàm Walsh. (Xem (20).) Hãy tìm những mối quan hệ thú vị giữa $P_n$, $W_n$, và ma trận Hadamard $H_n$. Chứng minh rằng cả ba ma trận đều đối xứng.

**36.** *[21]* Hãy trình bày chi tiết một thuật toán hiệu quả để tính biến đổi Walsh $(x_0, \ldots, x_{2^n-1})$ của một véc-tơ cho trước $(X_0, \ldots, X_{2^n-1})$.

**37.** *[HM23]* Gọi $z_{kl}$ là vị trí của lần đổi dấu thứ $l$ trong $w_k(x)$, với $1 \le l \le k$ và $0 < z_{kl} < 1$. Hãy chứng minh rằng $\lvert z_{kl} - l/(k + 1) \rvert = O\bigl((\log k)/k\bigr)$.

▶ **38.** *[M25]* Hãy nghĩ ra một sự tổng quát hóa tam phân của các hàm Walsh.

▶ **39.** *[HM30]* (J. J. Sylvester.) Các hàng của $\left(\begin{smallmatrix} a & b \\ b & -a \end{smallmatrix}\right)$ trực giao với nhau và có cùng độ lớn; do đó đẳng thức ma trận

$$\begin{aligned}
\begin{pmatrix} A & B \end{pmatrix} \begin{pmatrix} a^2+b^2 & 0 \\ 0 & a^2+b^2 \end{pmatrix} \begin{pmatrix} A \\ B \end{pmatrix} &= \begin{pmatrix} A & B \end{pmatrix} \begin{pmatrix} a & b \\ b & -a \end{pmatrix} \begin{pmatrix} a & b \\ b & -a \end{pmatrix} \begin{pmatrix} A \\ B \end{pmatrix} \\
&= \begin{pmatrix} Aa+Bb & Ab-Ba \end{pmatrix} \begin{pmatrix} aA+bB \\ bA-aB \end{pmatrix}
\end{aligned}$$

kéo theo đẳng thức tổng hai bình phương $(a^2 + b^2)(A^2 + B^2) = (aA + bB)^2 + (bA - aB)^2$. Tương tự, ma trận

$$\begin{pmatrix}
a & b & c & d \\
b & -a & d & -c \\
d & c & -b & -a \\
c & -d & -a & b
\end{pmatrix}$$

dẫn đến đẳng thức tổng bốn bình phương

$$\begin{aligned}
(a^2 + b^2 + c^2 + d^2)(A^2 + B^2 + C^2 + D^2) &= (aA + bB + cC + dD)^2 + (bA - aB + dC - cD)^2 \\
&\quad + (dA + cB - bC - aD)^2 + (cA - dB - aC + bD)^2.
\end{aligned}$$

- **a)** Hãy gắn dấu của ma trận $H_3$ trong (21) vào các ký hiệu $\{a, b, c, d, e, f, g, h\}$, thu được một ma trận có các hàng trực giao và một đẳng thức tổng tám bình phương.
- **b)** Hãy tổng quát hóa cho $H_4$ và các ma trận cấp cao hơn.

▶ **40.** *[21]* Liệu lược đồ tính toán từ năm chữ cái trong bài có tạo ra các câu trả lời đúng không nếu các mặt nạ ở bước W2 được tính bằng $m_j = z \mathbin{\&} (2^{5j} - 1)$ với $0 \le j < 5$?

**41.** *[25]* Nếu ta chỉ sử dụng $3000$ từ năm chữ cái phổ biến nhất — qua đó loại bỏ $\texttt{ducky}$, $\texttt{duces}$, $\texttt{dunks}$, $\texttt{dinks}$, $\texttt{dinky}$, $\texttt{dices}$, $\texttt{dicey}$, $\texttt{dicky}$, $\texttt{dicks}$, $\texttt{picky}$, $\texttt{pinky}$, $\texttt{punky}$, và $\texttt{pucks}$ khỏi (23) — thì vẫn có thể sinh được bao nhiêu từ hợp lệ từ một cặp duy nhất?

<!-- [Vol. 4A | Book Page 313 | PDF Page 330] -->
<a id="page-313"></a>

**42.** *[35]* (M. L. Fredman.) Thuật toán L sử dụng $\Theta(n\log n)$ bit bộ nhớ phụ cho các con trỏ tiêu điểm khi nó chọn bit nhị phân Gray $a_j$ để lấy bù tiếp theo. Bước L3 kiểm tra $\Theta(\log n)$ bit phụ, và đôi khi nó làm thay đổi $\Omega(\log n)$ bit trong số đó.

Hãy chỉ ra rằng, dưới góc độ lý thuyết, ta có thể làm tốt hơn: Mã nhị phân Gray $n$ bit có thể được sinh bằng cách thay đổi tối đa $2$ bit phụ giữa các lần thăm. (Ta vẫn tự cho phép mình kiểm tra $O(\log n)$ bit phụ ở mỗi bước, để biết bit nào trong số chúng cần được thay đổi.)

**43.** *[47]* Hãy xác định $d(6)$, số lượng chu trình Gray 6 bit. (Xem (26).)

**44.** *[M20]* Hãy chỉ ra rằng $d(n) \le \binom{M(n)}{2}$, nếu khối lập phương $n$ chiều có $M(n)$ cặp ghép hoàn hảo.

**45.** *[M40]* (T. Feder và C. Subi, 2009.) Bài tập này xây dựng một số lượng lớn các chu trình Gray trong khối lập phương $(4r + 2)$ chiều $G = G_4 \mathbin{\square} G_3 \mathbin{\square} G_2 \mathbin{\square} G_1 \mathbin{\square} G_0 \mathbin{\square} G_{-1}$, trong đó $G_i$ là một khối lập phương $r$ chiều với $i > 0$ và $G_0 = G_{-1} = P_2$. Các đỉnh $v$ là các xâu $(4r + 2)$ bit $v_4\ldots v_0 v_{-1}$, trong đó $v_i$ có $r$ bit với $i > 0$ và $1$ bit với $i \le 0$. "Chữ ký" (signature) của $v$ là xâu 4 bit $\sigma(v) = s_4 s_3 s_2(s_1 \oplus v_0)$, trong đó $s_i$ là tính chẵn lẻ của $v_i$. Ta coi các xâu bit như các số nhị phân.

Với $1 \le l \le 4$, gọi $\mathcal{M}_l(v)$ là một cặp ghép hoàn hảo trong $G$ với $v \mathrel{\text{---}} v' = v'_4\ldots v'_0 v'_{-1}$ và $v'_i = v_i$ với $i \ne l$. (Lưu ý rằng $\mathcal{M}_l(v') = v$.) Đồng thời định nghĩa $\mathcal{M}_0(v) = v \oplus 2$. Xét các chu trình được tạo bởi các cạnh $v \mathrel{\text{---}} \mathcal{M}_{l(v)}(v)$, trong đó $l(v)$ phụ thuộc vào chữ ký của $v$:

$$\begin{array}{rcccccccccccccccc}
\sigma(v) = & \scriptstyle 0000 & \scriptstyle 0001 & \scriptstyle 0011 & \scriptstyle 0010 & \scriptstyle 0110 & \scriptstyle 0111 & \scriptstyle 0101 & \scriptstyle 0100 & \scriptstyle 1100 & \scriptstyle 1101 & \scriptstyle 1111 & \scriptstyle 1110 & \scriptstyle 1010 & \scriptstyle 1011 & \scriptstyle 1001 & \scriptstyle 1000 \\
l(v) = & 0 & 2 & 0 & 3 & 1 & 2 & 0 & 4 & 1 & 2 & 1 & 3 & 1 & 2 & 0 & 4
\end{array}$$

- **a)** Giả sử $r = 2$ và $\mathcal{M}_l(v) = v \oplus 2^{2l+s_{l-1}}$ với $l > 1$ và $\mathcal{M}_1(v) = v \oplus 2^{2+(v_0 \oplus v_{-1})}$. Chu trình nào chứa đỉnh $0\ldots 0$ trong trường hợp này?
- **b)** Một đỉnh có chữ ký là một lũy thừa của $2$ được gọi là một "đỉnh nền" (ground vertex). Bốn đỉnh có cùng $v_4\ldots v_1$ được gọi là "anh chị em ruột" (siblings). Định nghĩa $u \equiv v$ nếu $u$ và $v$ nằm trong cùng một chu trình, hoặc nếu $u$ và $v$ là các đỉnh nền anh chị em ruột, hoặc nếu một chuỗi các tương đương như vậy dẫn từ $u$ tới $v$. Hãy giải thích cách xây dựng các chu trình trong $G$ cho mỗi lớp tương đương.
- **c)** Hơn nữa, nếu $u$ và $v$ là các đỉnh nền anh chị em ruột, thì tồn tại một chu trình như vậy giữ lại các cạnh $\{u \oplus 2 \mathrel{\text{---}} u,\, v \oplus 2 \mathrel{\text{---}} v\}$ của các chu trình ban đầu.
- **d)** Cuối cùng, hãy chỉ ra cách chuyển đổi các chu trình của (b) và (c) thành một chu trình duy nhất.
- **e)** Khi $\mathcal{M}_1, \ldots, \mathcal{M}_4$ thay đổi, ta thu được bao nhiêu chu trình Hamilton khác nhau?

**46.** *[M23]* Hãy mở rộng bài tập 45 cho khối lập phương $(kr + 2)$ chiều, với $k$ chẵn.

**47.** *[HM24]* Các bài tập 44 và 46 đưa ra những ước lượng tiệm cận nào cho $d(n)^{1/2^n}$?

**48.** *[HM48]* Hãy xác định dáng điệu tiệm cận của $d(n)^{1/2^n}$ khi $n \to \infty$.

**49.** *[20]* Chứng minh rằng với mọi $n \ge 1$ đều tồn tại một chu trình Gray $2n$ bit trong đó $v_{k+2^{2n-1}}$ là phần bù của $v_k$, với mọi $k \ge 0$.

▶ **50.** *[21]* Hãy tìm một phép dựng giống như phép dựng của Định lý D nhưng với $l$ chẵn.

**51.** *[M24]* (*Các chu trình Gray cân bằng.*) Hãy hoàn tất chứng minh Hệ quả B của Định lý D.

**52.** *[M20]* Chứng minh rằng nếu các số đếm chuyển tiếp của một chu trình Gray $n$ bit thỏa mãn $c_0 \le c_1 \le \cdots \le c_{n-1}$, thì ta phải có $c_0 + \cdots + c_{j-1} \ge 2^j$, với dấu bằng xảy ra khi $j = n$.

**53.** *[M46]* Nếu các số $(c_0, \ldots, c_{n-1})$ là số chẵn và thỏa mãn điều kiện của bài tập trước, thì liệu có luôn tồn tại một chu trình Gray $n$ bit với các số đếm chuyển tiếp này không?

**54.** *[M20]* (H. S. Shapiro, 1953.) Hãy chỉ ra rằng nếu một dãy các số nguyên $(a_1, \ldots, a_{2^n})$ chỉ chứa $n$ giá trị phân biệt, thì tồn tại một dãy con có tích $a_{k+1} a_{k+2}\ldots a_l$ là một số chính phương, với $0 \le k < l \le 2^n$ nào đó. Tuy nhiên, kết luận này có thể không đúng nếu ta không cho phép trường hợp $l = 2^n$.

▶ **55.** *[35]* (F. Ruskey và C. Savage, 1993.) Nếu $(v_0, \ldots, v_{2^n-1})$ là một chu trình Gray $n$ bit, các cặp $\bigl\{\{v_{2k}, v_{2k+1}\} \bigm| 0 \le k < 2^{n-1}\bigr\}$ tạo thành một cặp ghép hoàn hảo giữa các đỉnh

<!-- [Vol. 4A | Book Page 314 | PDF Page 331] -->
<a id="page-314"></a>

có tính chẵn lẻ chẵn và lẻ trong khối lập phương $n$ chiều. Ngược lại, có phải mọi cặp ghép hoàn hảo như vậy đều phát sinh như "một nửa" của một chu trình Gray $n$ bit nào đó không?

**56.** *[M30]* (E. N. Gilbert, 1958.) Ta nói rằng hai chu trình Gray là tương đương nếu các dãy delta của chúng có thể được làm cho bằng nhau bằng cách hoán vị tên các tọa độ, hoặc bằng cách đảo ngược chu trình và/hoặc bắt đầu chu trình tại một vị trí khác. Hãy chỉ ra rằng $2688$ chu trình Gray 4 bit khác nhau rơi vào chỉ $9$ lớp tương đương.

**57.** *[32]* Xét một đồ thị có các đỉnh là $2688$ chu trình Gray 4 bit khả dĩ, trong đó hai chu trình như vậy kề nhau nếu chúng có liên hệ với nhau qua một trong các phép biến đổi đơn giản sau đây:

![Các phép biến đổi của chu trình Hamilton: Trước, Sau Kiểu 1, Sau Kiểu 2, Sau Kiểu 3, Sau Kiểu 4.](../../assets/vol4a/fig_07_2_1_1_ex57_transformations.png)

(Các thay đổi Kiểu 1 phát sinh khi chu trình có thể được cắt thành hai phần rồi lắp ghép lại với một phần bị đảo ngược. Các Kiểu 2, 3, và 4 phát sinh khi chu trình có thể được cắt thành ba phần rồi lắp ghép lại sau khi đảo ngược $0$, $1$, hoặc $2$ phần. Các phần không nhất thiết phải có kích thước bằng nhau. Những phép biến đổi chu trình Hamilton như vậy thường có thể thực hiện được.)

Hãy viết một chương trình để khám phá xem những chu trình Gray 4 bit nào có thể biến đổi được thành nhau, bằng cách tìm các thành phần liên thông của đồ thị; tại mỗi thời điểm chỉ giới hạn xem xét một trong bốn kiểu.

▶ **58.** *[21]* Cho $\alpha$ là dãy delta của một chu trình Gray $n$ bit, và thu được $\beta$ từ $\alpha$ bằng cách đổi $q$ lần xuất hiện của $0$ thành $n$, trong đó $q$ là số lẻ. Hãy chứng minh rằng $\beta\beta$ là dãy delta của một chu trình Gray $(n + 1)$ bit.

**59.** *[22]* Chu trình Gray 5 bit của (30) là *phi cục bộ* theo nghĩa là không có $2^t$ phần tử liên tiếp nào thuộc cùng một khối lập phương con $t$ chiều, với $1 < t < n$. Hãy chứng minh rằng các chu trình Gray $n$ bit phi cục bộ tồn tại với mọi $n \ge 5$. [*Gợi ý:* Xem bài tập trước.]

**60.** *[20]* Hãy chỉ ra rằng hàm chặn độ dài mạch thỏa mãn $r(n + 1) \ge r(n)$.

**61.** *[M30]* Hãy chỉ ra rằng $r(m + n) \ge r(m) + r(n) - 1$ nếu (a) $m = 2$ và $2 < r(n) < 8$; hoặc (b) $m \le n$ và $r(n) \le 2^{m-3}$.

**62.** *[46]* Liệu $r(8) = 6$ có đúng không?

**63.** *[30]* (Luis Goddyn.) Chứng minh rằng $r(10) \ge 8$.

▶ **64.** *[HM35]* (L. Goddyn và P. Gvozdjak.) Một *dòng chảy Gray* (Gray stream) $n$ bit là một dãy các hoán vị $(\sigma_0, \sigma_1, \ldots, \sigma_{l-1})$ trong đó mỗi $\sigma_k$ là một hoán vị của các đỉnh của khối lập phương $n$ chiều, đưa mỗi đỉnh tới một trong các láng giềng của nó.
- **a)** Giả sử $(u_0, \ldots, u_{2^m-1})$ là một chu trình Gray $m$ bit và $(\sigma_0, \sigma_1, \ldots, \sigma_{2^m-1})$ là một dòng chảy Gray $n$ bit. Đặt $v_0 = 0\ldots 0$ và $v_{k+1} = v_k \sigma_k$, trong đó $\sigma_k = \sigma_{k \bmod 2^m}$ nếu $k \ge 2^m$. Dưới những điều kiện nào thì dãy

$$W = (u_0 v_0,\, u_0 v_1,\, u_1 v_1,\, u_1 v_2,\, \ldots,\, u_{2^{m+n-1}-1} v_{2^{m+n-1}-1},\, u_{2^{m+n-1}-1} v_{2^{m+n-1}})$$

là một chu trình Gray $(m + n)$ bit?
- **b)** Hãy chỉ ra rằng nếu $m$ đủ lớn, tồn tại một dòng chảy Gray $n$ bit thỏa mãn các điều kiện của (a) sao cho mọi độ dài mạch của dãy $(v_0, v_1, \ldots)$ đều $\ge n - 2$.
- **c)** Hãy áp dụng các kết quả này để chứng minh rằng $r(n) \ge n - O(\log n)$.

**65.** *[30]* (Brett Stevens.) Trong vở kịch *Quad* của Samuel Beckett, sân khấu lúc bắt đầu và lúc kết thúc đều trống không; $n$ diễn viên đi vào và đi ra từng người một, duyệt qua tất cả $2^n$ tập con khả dĩ, và người diễn viên rời sân khấu luôn là người có lần đi vào trước đó sớm nhất. Khi

<!-- [Vol. 4A | Book Page 315 | PDF Page 332] -->
<a id="page-315"></a>

$n = 4$, giống như trong vở kịch thực tế, một số tập con nhất thiết phải bị lặp lại. Tuy nhiên, hãy chỉ ra rằng tồn tại một quy luật hoàn hảo với đúng $2^n$ lượt đi vào và đi ra khi $n = 5$.

**66.** *[40]* Có tồn tại một quy luật Beckett–Gray hoàn hảo cho $8$ diễn viên không?

**67.** *[20]* Đôi khi người ta mong muốn duyệt qua tất cả các xâu nhị phân $n$ bit bằng cách thay đổi *càng nhiều* bit càng tốt từ bước này sang bước tiếp theo, chẳng hạn khi kiểm thử một mạch vật lý để đảm bảo hoạt động đáng tin cậy trong những điều kiện trường hợp xấu nhất. Hãy giải thích cách duyệt qua tất cả các bộ $n$ nhị phân sao cho mỗi bước làm thay đổi $n$ hoặc $n - 1$ bit, một cách luân phiên.

**68.** *[21]* Rufus Q. Perverse quyết định xây dựng một mã tam phân *phản Gray* (anti-Gray), trong đó mỗi số $n$ trit khác với các số láng giềng của nó ở *mọi* vị trí chữ số. Một mã như vậy có khả thi cho mọi $n$ không?

▶ **69.** *[M25]* Hãy sửa đổi định nghĩa của mã nhị phân Gray (7) bằng cách đặt

$$h(k) = \bigl(\ldots(b_6 \oplus b_5)(b_5 \oplus b_4)(b_4 \oplus b_3 \oplus b_2 \oplus b_0)(b_3 \oplus b_0)(b_2 \oplus b_1 \oplus b_0)b_1\bigr)_2,$$

khi $k = (\ldots b_5 b_4 b_3 b_2 b_1 b_0)_2$.
- **a)** Hãy chỉ ra rằng dãy $h(0), h(1), \ldots, h(2^n - 1)$ duyệt qua tất cả các số $n$ bit theo cách sao cho có đúng $3$ bit thay đổi sau mỗi lần, khi $n > 3$.
- **b)** Hãy tổng quát hóa quy tắc này để thu được các dãy trong đó có đúng $t$ bit thay đổi ở mỗi bước, khi $t$ lẻ và $n > t$.

**70.** *[21]* Có bao nhiêu mã Gray $n$ bit đơn điệu tồn tại ứng với $n = 5$ và $n = 6$?

**71.** *[M22]* Hãy suy ra (45), hệ thức truy hồi định nghĩa các hoán vị Savage–Winkler.

**72.** *[20]* Mã Savage–Winkler từ $00000$ đến $11111$ là gì?

▶ **73.** *[32]* Hãy thiết kế một thuật toán hiệu quả để xây dựng dãy delta của một mã Gray đơn điệu $n$ bit.

**74.** *[M25]* (Savage và Winkler.) Các đỉnh kề nhau của khối lập phương $n$ chiều có thể nằm cách xa nhau đến mức nào, trong một mã Gray đơn điệu?

**75.** *[32]* Hãy tìm tất cả các đường đi Gray 5 bit $v_0, \ldots, v_{31}$ *phi xu hướng*, theo nghĩa là $\sum_{k=0}^{31} k(-1)^{v_{kj}} = 0$ ở mỗi vị trí tọa độ $j$.

**76.** *[M25]* Chứng minh rằng các mã Gray $n$ bit phi xu hướng tồn tại với mọi $n \ge 5$.

**77.** *[21]* Hãy sửa đổi Thuật toán H để thăm các bộ $n$ cơ số hỗn hợp theo thứ tự Gray *mô-đun*.

**78.** *[M26]* Chứng minh các công thức chuyển đổi (50) và (51) cho các mã Gray cơ số hỗn hợp phản xạ, và suy ra các công thức tương tự cho trường hợp mô-đun.

▶ **79.** *[M22]* Khi nào thì bộ $n$ cuối cùng của mã Gray cơ số hỗn hợp (a) phản xạ (b) mô-đun kề với bộ $n$ đầu tiên?

**80.** *[M20]* Hãy giải thích cách duyệt qua tất cả các ước số của một số, khi biết phân tích thừa số nguyên tố $p_1^{e_1}\ldots p_t^{e_t}$ của nó, bằng cách liên tục nhân hoặc chia cho một số nguyên tố duy nhất ở mỗi bước.

**81.** *[M21]* Gọi $(a_0, b_0), (a_1, b_1), \ldots, (a_{m^2-1}, b_{m^2-1})$ là mã Gray mô-đun cơ số $m$ gồm 2 chữ số. Hãy chỉ ra rằng, nếu $m > 2$, mọi cạnh $(x, y) \mathrel{\text{---}} (x, (y + 1) \bmod m)$ và $(x, y) \mathrel{\text{---}} ((x + 1) \bmod m, y)$ đều xuất hiện trong một trong hai chu trình

$$\begin{aligned}
(a_0, b_0) \mathrel{\text{---}} (a_1, b_1) \mathrel{\text{---}} \cdots \mathrel{\text{---}} (a_{m^2-1}, b_{m^2-1}) \mathrel{\text{---}} (a_0, b_0), \\
(b_0, a_0) \mathrel{\text{---}} (b_1, a_1) \mathrel{\text{---}} \cdots \mathrel{\text{---}} (b_{m^2-1}, a_{m^2-1}) \mathrel{\text{---}} (b_0, a_0).
\end{aligned}$$

▶ **82.** *[M25]* (G. Ringel, 1956.) Hãy sử dụng bài tập trước để suy ra rằng tồn tại bốn chu trình Gray 8 bit mà khi hợp lại sẽ phủ tất cả các cạnh của khối lập phương 8 chiều.

**83.** *[41]* Liệu bốn chu trình Gray 8 bit *cân bằng* có thể phủ tất cả các cạnh của khối lập phương 8 chiều không?

<!-- [Vol. 4A | Book Page 316 | PDF Page 333] -->
<a id="page-316"></a>

▶ **84.** *[25]* (Howard L. Dyckman.) Hình 37 cho thấy một trò chơi hấp dẫn có tên là Loony Loop hay Nút thắt Gordian (Gordian Knot), trong đó mục tiêu là tháo một sợi dây mềm ra khỏi các vòng cứng bao quanh nó. Hãy chỉ ra rằng lời giải cho trò chơi này về bản chất có liên hệ với mã tam phân Gray phản xạ.

![Hình 37. Trò chơi Loony Loop.](../../assets/vol4a/fig_07_2_1_1_37.png)

▶ **85.** *[M25]* (Dana Richards.) Nếu $\Gamma = (\alpha_0, \ldots, \alpha_{t-1})$ là một dãy bất kỳ gồm $t$ xâu và $\Gamma' = (\alpha'_0, \ldots, \alpha'_{t'-1})$ là một dãy bất kỳ gồm $t'$ xâu, thì *tích luống cày* (boustrophedon product) $\Gamma \wr \Gamma'$ là dãy gồm $tt'$ xâu bắt đầu bằng

$$(\alpha_0\alpha'_0, \ldots, \alpha_0\alpha'_{t'-1}, \alpha_1\alpha'_{t'-1}, \ldots, \alpha_1\alpha'_0, \alpha_2\alpha'_0, \ldots, \alpha_2\alpha'_{t'-1}, \alpha_3\alpha'_{t'-1}, \ldots)$$

và kết thúc bằng $\alpha_{t-1}\alpha'_0$ nếu $t$ chẵn, $\alpha_{t-1}\alpha'_{t'-1}$ nếu $t$ lẻ. Ví dụ, định nghĩa cơ bản của mã nhị phân Gray trong (5) có thể được biểu diễn theo ký hiệu này là $\Gamma_n = (0, 1) \wr \Gamma_{n-1}$ khi $n > 0$. Hãy chứng minh rằng phép toán $\wr$ có tính kết hợp, do đó $\Gamma_{m+n} = \Gamma_m \wr \Gamma_n$.

▶ **86.** *[26]* Hãy định nghĩa một mã Gray vô hạn duyệt qua tất cả các bộ $n$ nguyên không âm khả dĩ $(a_1, \ldots, a_n)$ theo cách sao cho $\max(a_1, \ldots, a_n) \le \max(a'_1, \ldots, a'_n)$ khi $(a_1, \ldots, a_n)$ được theo sau bởi $(a'_1, \ldots, a'_n)$.

**87.** *[27]* Tiếp tục bài tập trước, hãy định nghĩa một mã Gray vô hạn duyệt qua *tất cả* các bộ $n$ nguyên $(a_1, \ldots, a_n)$, theo cách sao cho $\max(\lvert a_1 \rvert, \ldots, \lvert a_n \rvert) \le \max(\lvert a'_1 \rvert, \ldots, \lvert a'_n \rvert)$ khi $(a_1, \ldots, a_n)$ được theo sau bởi $(a'_1, \ldots, a'_n)$.

▶ **88.** *[25]* Sau khi Thuật toán K đã kết thúc ở bước K4, chuyện gì sẽ xảy ra nếu ta ngay lập tức khởi động lại nó ở bước K2?

▶ **89.** *[25]* (*Mã Gray cho mã Morse.*) Các từ mã Morse có độ dài $n$ (bài tập 4.5.3–32) là các xâu gồm các dấu chấm và dấu gạch ngang, trong đó $n$ là số dấu chấm cộng với hai lần số dấu gạch ngang.
- **a)** Hãy chỉ ra rằng có thể sinh tất cả các từ mã Morse có độ dài $n$ bằng cách lần lượt đổi một dấu gạch ngang thành hai dấu chấm hoặc ngược lại. Ví dụ, đường đi ứng với $n = 3$ phải là $\,\begin{smallmatrix}\bullet\end{smallmatrix}\!\text{---},\, \begin{smallmatrix}\bullet\,\bullet\,\bullet\end{smallmatrix},\, \text{---}\!\begin{smallmatrix}\bullet\end{smallmatrix}\,$ hoặc đảo ngược của nó.
- **b)** Xâu nào tiếp nối $\,\begin{smallmatrix}\bullet\end{smallmatrix}\!\text{---}\,\text{---}\,\begin{smallmatrix}\bullet\,\bullet\end{smallmatrix}\,\text{---}\,\text{---}\,\begin{smallmatrix}\bullet\end{smallmatrix}\,\text{---}\!\begin{smallmatrix}\bullet\end{smallmatrix}\,$ trong dãy của bạn ứng với $n = 15$?

**90.** *[26]* Với những giá trị nào của $n$ thì các từ mã Morse có thể được sắp xếp thành một *chu trình*, theo các quy tắc cơ bản của bài tập 89? [*Gợi ý:* Số lượng từ mã là $F_{n+1}$.]

▶ **91.** *[34]* Hãy thiết kế một thuật toán phi vòng lặp để thăm tất cả các bộ $n$ nhị phân $(a_1, \ldots, a_n)$ sao cho $a_1 \le a_2 \ge a_3 \le a_4 \ge \cdots\,$. [Số lượng bộ $n$ như vậy là $F_{n+2}$.]

**92.** *[M30]* Có tồn tại một dãy vô hạn $\Phi_n$ mà $m^n$ phần tử đầu tiên của nó tạo thành một chu trình de Bruijn cơ số $m$, với mọi $m$ không? [Trường hợp $n = 2$ đã được giải trong (54).]

▶ **93.** *[M28]* Chứng minh rằng Thuật toán R xuất ra một chu trình de Bruijn đúng như đã quảng cáo.

**94.** *[22]* Đầu ra của Thuật toán D là gì khi $m = 5$, $n = 1$, và $r = 3$, nếu các đồng thường trình $f()$ và $f'()$ sinh các chu trình tầm thường $01234\;01234\;01\ldots$?

<!-- [Vol. 4A | Book Page 317 | PDF Page 334] -->
<a id="page-317"></a>

▶ **95.** *[M23]* Giả sử một dãy vô hạn $a_0 a_1 a_2\ldots$ có chu kỳ $p$ được đan xen với một dãy vô hạn $b_0 b_1 b_2\ldots$ có chu kỳ $q$ để tạo thành dãy tuần hoàn vô hạn

$$c_0 c_1 c_2 c_3 c_4 c_5\ldots = a_0 b_0 a_1 b_1 a_2 b_2\ldots\,.$$

- **a)** Trong những hoàn cảnh nào thì $c_0 c_1 c_2\ldots$ có chu kỳ $pq$? ("Chu kỳ" của một dãy $a_0 a_1 a_2\ldots\,$, đối với mục đích của bài tập này, là số nguyên nhỏ nhất $p > 0$ sao cho $a_k = a_{k+p}$ với mọi $k \ge 0$.)
- **b)** Những bộ $2n$ nào sẽ xuất hiện như các đầu ra liên tiếp của Thuật toán D nếu bước D6 được đổi thành chỉ đơn giản nói "Nếu $t' = n$ và $x' < r$, chuyển sang D4"?
- **c)** Chứng minh rằng Thuật toán D xuất ra một chu trình de Bruijn đúng như đã quảng cáo.

▶ **96.** *[M28]* Giả sử một họ các đồng thường trình đã được thiết lập để sinh một chu trình de Bruijn có độ dài $m^n$ bằng cách sử dụng các Thuật toán R và D, dựa đệ quy trên các đồng thường trình đơn giản như Thuật toán S cho trường hợp cơ sở $n = 2$, và sử dụng Thuật toán D khi $n > 2$ là số chẵn.
- **a)** Sẽ có bao nhiêu đồng thường trình $(R_n, D_n, S_n)$ thuộc mỗi kiểu?
- **b)** Số lần kích hoạt đồng thường trình tối đa cần thiết để thu được một chữ số đầu ra ở mức cao nhất là bao nhiêu?

**97.** *[M29]* Mục đích của bài tập này là phân tích các chu trình de Bruijn được xây dựng bởi các Thuật toán R và D trong trường hợp đặc biệt quan trọng $m = 2$. Gọi $f_n(k)$ là bit thứ $(k + 1)$ của chu trình độ dài $2^n$, sao cho $f_n(k) = 0$ với $0 \le k < n$. Đồng thời gọi $j_n$ là chỉ số sao cho $0 \le j_n < 2^n$ và $f_n(k) = 1$ với $j_n \le k < j_n + n$.
- **a)** Hãy viết ra các chu trình $\bigl(f_n(0)\ldots f_n(2^n - 1)\bigr)$ ứng với $n = 2$, $3$, $4$, và $5$.
- **b)** Chứng minh rằng, với mọi giá trị chẵn của $n$, tồn tại một số $\delta_n = \pm 1$ sao cho ta có

$$f_{n+1}(k) \equiv \begin{cases}
\Sigma f_n(k), & \text{nếu } 0 < k \le j_n \text{ hoặc } 2^n + j_n < k \le 2^{n+1}, \\
1 + \Sigma f_n(k + \delta_n), & \text{nếu } j_n < k \le 2^n + j_n,
\end{cases}$$

trong đó phép đồng dư lấy theo modulo $2$. (Trong công thức này $\Sigma f$ ký hiệu cho hàm lấy tổng $\Sigma f(k) = \sum_{j=0}^{k-1} f(j)$.) Do đó $j_{n+1} = 2^n - \delta_n$ khi $n$ chẵn.
- **c)** Gọi $\bigl(c_n(0) c_n(1)\ldots c_n(2^{2n} - 5)\bigr)$ là chu trình được tạo ra khi phiên bản đơn giản hóa của Thuật toán D trong bài tập 95(b) được áp dụng cho $f_n()$. Các bộ $(2n - 1)$ phần tử $1^{2n-1}$ và $(01)^{n-1}0$ xuất hiện ở đâu trong chu trình này?
- **d)** Hãy sử dụng các kết quả của (c) để biểu diễn $f_{2n}(k)$ theo $f_n()$.
- **e)** Hãy tìm một công thức (khá) đơn giản cho $j_n$ như một hàm của $n$.

**98.** *[M34]* Tiếp tục bài tập trước, hãy thiết kế một thuật toán hiệu quả để tính $f_n(k)$, khi biết $n \ge 2$ và $k \ge 0$.

▶ **99.** *[M23]* Hãy khai thác công nghệ của các bài tập trước để thiết kế một thuật toán hiệu quả định vị bất kỳ xâu $n$ bit cho trước nào trong chu trình $\bigl(f_n(0) f_n(1)\ldots f_n(2^n - 1)\bigr)$.

**100.** *[40]* Liệu các chu trình de Bruijn của bài tập 97 có cung cấp một nguồn bit giả ngẫu nhiên hữu ích khi $n$ lớn không?

▶ **101.** *[M30]* (*Phân tích duy nhất các xâu thành các xâu nguyên tố không tăng.*)
- **a)** Chứng minh rằng nếu $\lambda$ và $\lambda'$ là nguyên tố, thì $\lambda\lambda'$ là nguyên tố nếu $\lambda < \lambda'$.
- **b)** Do đó mọi xâu $\alpha$ đều có thể được viết dưới dạng

$$\alpha = \lambda_1 \lambda_2 \ldots \lambda_t, \qquad \lambda_1 \ge \lambda_2 \ge \cdots \ge \lambda_t, \qquad \text{trong đó mỗi } \lambda_j \text{ đều là nguyên tố.}$$

- **c)** Trên thực tế, chỉ có một cách phân tích như vậy là khả dĩ. *Gợi ý:* Hãy chỉ ra rằng $\lambda_t$ phải là hậu tố khác rỗng nhỏ nhất theo thứ tự từ điển của $\alpha$.
- **d)** Đúng hay sai: $\lambda_1$ là tiền tố nguyên tố dài nhất của $\alpha$.
- **e)** Các nhân tử nguyên tố của $3141592653589793238462643383279502884197$ là gì?

<!-- [Vol. 4A | Book Page 318 | PDF Page 335] -->
<a id="page-318"></a>

**102.** *[HM28]* Hãy suy ra số lượng xâu nguyên tố cơ số $m$ có độ dài $n$ từ định lý phân tích duy nhất trong bài tập trước.

**103.** *[M20]* Hãy sử dụng Phương trình (59) để chứng minh định lý Fermat rằng $m^p \equiv m \pmod{p}$.

**104.** *[17]* Theo công thức (60), khoảng $1/n$ trong số tất cả các từ $n$ chữ cái là nguyên tố. Có bao nhiêu từ trong số $5757$ từ năm chữ cái của GraphBase là nguyên tố? Từ nào trong số chúng là từ không nguyên tố nhỏ nhất? Từ nguyên tố lớn nhất?

**105.** *[M31]* Cho $\alpha$ là một xâu tiền nguyên tố có độ dài $n$ trên một bảng chữ cái vô hạn.
- **a)** Hãy chỉ ra rằng nếu chữ cái cuối cùng của $\alpha$ được tăng lên, thì xâu thu được là nguyên tố.
- **b)** Nếu $\alpha$ đã được phân tích thành nhân tử như trong bài tập 101, hãy chỉ ra rằng nó là mở rộng bậc $n$ của $\lambda_1$.
- **c)** Hơn nữa $\alpha$ không thể là mở rộng bậc $n$ của hai xâu nguyên tố khác nhau.

▶ **106.** *[M30]* Bằng cách dịch ngược thiết kế của Thuật toán F, hãy thiết kế một thuật toán thăm tất cả các xâu nguyên tố và tiền nguyên tố cơ số $m$ theo thứ tự *giảm dần*.

**107.** *[HM30]* Hãy phân tích thời gian chạy của Thuật toán F, với $m$ cố định khi $n \to \infty$.

**108.** *[M35]* Gọi $\lambda_1 < \cdots < \lambda_t$ là các xâu nguyên tố cơ số $m$ có độ dài là ước của $n$, và gọi $a_1\ldots a_n$ là một xâu cơ số $m$ bất kỳ. Mục tiêu của bài tập này là chứng minh rằng $a_1\ldots a_n$ xuất hiện trong $\lambda_1\ldots \lambda_t \lambda_1 \lambda_2$; do đó $\lambda_1\ldots \lambda_t$ là một chu trình de Bruijn (vì nó có độ dài $m^n$). Để thuận tiện ta có thể giả sử rằng $m = 10$ và các xâu tương ứng với các số thập phân; những lập luận tương tự sẽ áp dụng cho $m \ge 2$ tùy ý.
- **a)** Hãy chỉ ra rằng nếu $a_1\ldots a_n = \alpha\beta$ phân biệt với tất cả các phép dịch vòng quanh của nó, và nếu $\beta\alpha = \lambda_k$ là nguyên tố, thì $\alpha\beta$ là một xâu con của $\lambda_k \lambda_{k+1}$, trừ khi $\alpha = 9^j$ với một $j \ge 1$ nào đó.
- **b)** $\alpha\beta$ xuất hiện ở đâu trong $\lambda_1\ldots \lambda_t$ nếu $\beta\alpha$ là nguyên tố và $\alpha$ bao gồm toàn các chữ số $9$? *Gợi ý:* Hãy chỉ ra rằng nếu $a_{n+1-l}\ldots a_n = 9^l$ ở bước F2 với một $l > 0$ nào đó, và nếu $j$ không phải là ước của $n$, thì bước F2 trước đó có $a_{n-l}\ldots a_n = 9^{l+1}$.
- **c)** Bây giờ hãy xét các bộ $n$ có dạng $(\alpha\beta)^d$, trong đó $d > 1$ là một ước số của $n$ và $\beta\alpha = \lambda_k$ là nguyên tố.
- **d)** $899135$, $997879$, $913131$, $090909$, $909090$, và $911911$ xuất hiện ở đâu khi $n = 6$?
- **e)** Liệu $\lambda_1\ldots \lambda_t$ có phải là chu trình de Bruijn cơ số $m$ có độ dài $m^n$ nhỏ nhất theo thứ tự từ điển không?

**109.** *[M22]* Một mặt xuyến de Bruijn cơ số $m$ có kích thước $m^2 \times m^2$ cho các cửa sổ $2 \times 2$ là một ma trận gồm các chữ số cơ số $m$ $d_{ij}$ sao cho mỗi ma trận con trong số $m^4$ ma trận con

$$\begin{pmatrix} d_{ij} & d_{i(j+1)} \\ d_{(i+1)j} & d_{(i+1)(j+1)} \end{pmatrix}, \qquad 0 \le i, j < m^2$$

đều khác nhau, trong đó các chỉ số dưới cuộn vòng modulo $m^2$. Như vậy mọi ma trận con $2 \times 2$ cơ số $m$ khả dĩ đều xuất hiện đúng một lần; Ian Stewart [*Game, Set, and Math* (Oxford: Blackwell, 1989), Chương 4] do đó đã gọi nó là một *mặt xuyến nuốt đuôi* (ourotorus) cơ số $m$. Ví dụ,

$$\begin{pmatrix}
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
0 & 1 & 1 & 1 \\
1 & 0 & 1 & 1
\end{pmatrix}$$

là một mặt xuyến nuốt đuôi nhị phân; thật vậy, về bản chất nó là ma trận duy nhất như vậy khi $m = 2$, sai khác phép dịch và/hoặc phép chuyển vị.

Xét ma trận vô hạn $D$ có phần tử ở hàng $i = (\ldots a_2 a_1 a_0)_2$ và cột $j = (\ldots b_2 b_1 b_0)_2$ là $d_{ij} = (\ldots c_2 c_1 c_0)_2$, trong đó

$$\begin{aligned}
c_0 &= (a_0 \oplus b_0)(a_1 \oplus b_1) \oplus b_1; \\
c_k &= (a_{2k} a_0 \oplus b_{2k})b_0 \oplus (a_{2k+1} a_0 \oplus b_{2k+1})(b_0 \oplus 1), \quad \text{với } k > 0.
\end{aligned}$$

Hãy chỉ ra rằng ma trận con $2^{2n} \times 2^{2n}$ ở góc trên bên trái của $D$ là một mặt xuyến nuốt đuôi cơ số $2^n$ với mọi $n \ge 0$.

<!-- [Vol. 4A | Book Page 319 | PDF Page 336] -->
<a id="page-319"></a>

**110.** *[M25]* Tiếp tục bài tập trước, hãy xây dựng các mặt xuyến nuốt đuôi cơ số $m$ cho mọi $m$.

**111.** *[20]* Ta có thể thu được số $100$ theo mười hai cách bằng cách chèn các dấu $+$ và $-$ vào dãy $123456789$; ví dụ, $100 = 1 + 23 - 4 + 5 + 6 + 78 - 9 = 123 - 45 - 67 + 89 = -1 + 2 - 3 + 4 + 5 + 6 + 78 + 9$.
- **a)** Số nguyên dương nhỏ nhất không thể biểu diễn được theo cách như vậy là số nào?
- **b)** Hãy xét cả việc chèn các dấu vào dãy 10 chữ số $9876543210$.

▶ **112.** *[25]* Tiếp tục bài tập trước, ta có thể đi xa đến đâu bằng cách chèn các dấu vào $12345678987654321$? Ví dụ, $100 = -1234 - 5 - 6 + 7898 - 7 - 6543 - 2 - 1$.
