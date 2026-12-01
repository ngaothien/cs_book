<!-- [Vol. 2 | Book Page 26 | PDF Page 38] -->

## 3.2.2. Các Phương pháp Khác (Other Methods)

Tất nhiên, các dãy đồng dư tuyến tính không phải là nguồn sinh số ngẫu nhiên duy nhất từng được đề xuất để sử dụng trên máy tính. Trong mục này chúng ta sẽ điểm lại những phương pháp thay thế quan trọng nhất. Một số phương pháp trong đó khá quan trọng, trong khi những phương pháp khác thú vị chủ yếu bởi vì chúng không tốt như người ta tưởng.

Một trong những ngộ nhận phổ biến thường gặp liên quan đến việc sinh số ngẫu nhiên là ý nghĩ cho rằng chúng ta có thể lấy một bộ sinh tốt rồi sửa đổi nó một chút nhằm thu được một dãy "thậm chí còn ngẫu nhiên hơn". Điều này thường là sai lầm. Ví dụ, chúng ta biết rằng

$$
X_{n+1} = (aX_n + c) \bmod m
\tag{1}
$$

dẫn đến các số ngẫu nhiên tương đối tốt; thế thì chẳng phải dãy được tạo bởi

$$
X_{n+1} = \bigl((aX_n) \bmod (m + 1) + c\bigr) \bmod m
\tag{2}
$$

sẽ còn ngẫu nhiên *hơn nữa* sao? Câu trả lời là, dãy mới nhiều khả năng sẽ *kém* ngẫu nhiên hơn rất nhiều. Bởi lẽ toàn bộ lý thuyết đã sụp đổ, và khi không có bất kỳ lý thuyết nào về hành vi của dãy (2), chúng ta lại rơi vào vùng của các bộ sinh thuộc dạng $X_{n+1} = f(X_n)$ với hàm $f$ được chọn ngẫu nhiên; các bài tập từ 3.1–11 đến 3.1–15 chỉ ra rằng những dãy này nhiều khả năng hành xử tệ hơn rất nhiều so với các dãy thu được từ hàm có kỷ luật hơn ở (1).

Hãy xét một hướng tiếp cận khác, trong nỗ lực nhằm đạt được một sự cải tiến thực sự cho dãy (1). Phương pháp đồng dư tuyến tính có thể được tổng quát hóa thành, chẳng hạn, một *phương pháp đồng dư bậc hai* (*quadratic congruential method*):

$$
X_{n+1} = (dX_n^2 + aX_n + c) \bmod m.
\tag{3}
$$

Bài tập 8 tổng quát hóa Định lý 3.2.1.2A để thu được các điều kiện cần và đủ trên $a$, $c$, và $d$ sao cho dãy được định nghĩa bởi (3) có chu kỳ đạt độ dài cực đại $m$; các ràng buộc không khắt khe hơn bao nhiêu so với trong phương pháp tuyến tính.

Một phương pháp bậc hai thú vị đã được R. R. Coveyou đề xuất khi $m$ là một lũy thừa của hai: Đặt

$$
X_0 \bmod 4 = 2, \qquad X_{n+1} = X_n(X_n + 1) \bmod 2^e, \qquad n \ge 0.
\tag{4}
$$

Dãy này có thể được tính với hiệu năng xấp xỉ như (1), mà không phải lo lắng gì về hiện tượng tràn số. Nó có một mối liên hệ thú vị với phương pháp bình phương lấy giữa

<!-- [Vol. 2 | Book Page 27 | PDF Page 39] -->

nguyên thủy của von Neumann: Nếu chúng ta đặt $Y_n$ là $2^e X_n$, sao cho $Y_n$ là một số có độ chính xác kép thu được bằng cách đặt $e$ chữ số không vào bên phải biểu diễn nhị phân của $X_n$, thì $Y_{n+1}$ bao gồm chính xác $2e$ chữ số ở giữa của $Y_n^2 + 2^e Y_n$! Nói cách khác, phương pháp của Coveyou gần như giống hệt với một phương pháp bình phương lấy giữa độ chính xác kép có phần suy biến, nhưng nó lại được đảm bảo có chu kỳ dài; bằng chứng sâu hơn về tính ngẫu nhiên của nó được chứng minh trong bài báo của Coveyou được trích dẫn ở phần lời giải cho bài tập 8.

Những cách tổng quát hóa khác của Phương trình (1) cũng tự nhiên gợi mở; chẳng hạn, chúng ta có thể thử kéo dài độ dài chu kỳ của dãy. Chu kỳ của một dãy đồng dư tuyến tính vốn đã khá dài; khi $m$ xấp xỉ kích thước từ máy của máy tính, chúng ta thường thu được các chu kỳ cỡ $10^9$ trở lên, và các phép tính điển hình sẽ chỉ sử dụng một phần rất nhỏ của dãy. Mặt khác, khi chúng ta thảo luận ý niệm về "độ chính xác" (*accuracy*) trong Mục 3.3.4, chúng ta sẽ thấy rằng độ dài chu kỳ có ảnh hưởng đến mức độ ngẫu nhiên có thể đạt được trong một dãy. Do đó việc tìm kiếm một chu kỳ dài hơn có thể là điều đáng mong muốn, và có một số phương pháp khả dụng cho mục đích này. Một kỹ thuật là làm cho $X_{n+1}$ phụ thuộc vào cả $X_n$ lẫn $X_{n-1}$, thay vì chỉ phụ thuộc vào $X_n$; khi đó độ dài chu kỳ có thể lên tới $m^2$, bởi vì dãy sẽ chưa bắt đầu lặp lại cho đến khi chúng ta có $(X_{n+\lambda}, X_{n+\lambda+1}) = (X_n, X_{n+1})$. John Mauchly, trong một bài báo chưa công bố trình bày tại một hội nghị thống kê năm 1949, đã mở rộng phương pháp bình phương lấy giữa bằng cách sử dụng hệ thức truy hồi $X_n = \operatorname{middle}(X_{n-1} \cdot X_{n-6})$.

Dãy đơn giản nhất trong đó $X_{n+1}$ phụ thuộc vào nhiều hơn một giá trị đứng trước là dãy Fibonacci,

$$
X_{n+1} = (X_n + X_{n-1}) \bmod m.
\tag{5}
$$

Bộ sinh này đã được xem xét vào đầu những năm 1950, và nó thường cho độ dài chu kỳ lớn hơn $m$. Nhưng các phép thử đã chỉ ra rằng những con số được tạo bởi hệ thức truy hồi Fibonacci chắc chắn *không* ngẫu nhiên một cách thỏa đáng, và vì thế mối quan tâm chính của chúng ta đối với (5) với tư cách là một nguồn sinh số ngẫu nhiên nằm ở chỗ nó tạo thành một "ví dụ tồi" rất đẹp. Chúng ta cũng có thể xét các bộ sinh có dạng

$$
X_{n+1} = (X_n + X_{n-k}) \bmod m,
\tag{6}
$$

khi $k$ là một giá trị tương đối lớn. Hệ thức truy hồi này được giới thiệu bởi Green, Smith, và Klem [*JACM* **6** (1959), 527–537], những người đã báo cáo rằng khi $k \le 15$, dãy không vượt qua được "phép kiểm định khoảng cách" (*gap test*) được mô tả trong Mục 3.3.2, mặc dù khi $k = 16$ thì kết quả kiểm định lại thỏa đáng.

Một loại bộ sinh cộng tính (*additive generator*) tốt hơn nhiều đã được phát minh vào năm 1958 bởi G. J. Mitchell và D. P. Moore [chưa công bố], những người đã đề xuất dãy hơi khác thường được định nghĩa bởi

$$
X_n = (X_{n-24} + X_{n-55}) \bmod m, \qquad n \ge 55,
\tag{7}
$$

trong đó $m$ là số chẵn, và $X_0, \dots, X_{54}$ là các số nguyên tùy ý không đồng thời chẵn. Hai hằng số $24$ và $55$ trong định nghĩa này không phải được chọn ngẫu nhiên; chúng là những giá trị đặc biệt tình cờ xác định một dãy mà các bit có trọng số nhỏ nhất của nó, $\langle X_n \bmod 2 \rangle$, sẽ có chu kỳ dài $2^{55} - 1$. Do đó dãy $\langle X_n \rangle$ phải có

<!-- [Vol. 2 | Book Page 28 | PDF Page 40] -->

một chu kỳ ít nhất dài bằng ngần ấy. Bài tập 30 chứng minh rằng (7) có chu kỳ với độ dài chính xác bằng $2^{e-1}(2^{55} - 1)$ khi $m = 2^e$.

Thoạt nhìn Phương trình (7) có vẻ không mấy phù hợp để cài đặt trên máy, nhưng trên thực tế có một cách rất hiệu quả để sinh dãy này bằng cách sử dụng một danh sách vòng (*cyclic list*):

**Thuật toán A** (*Bộ sinh số cộng tính — Additive number generator*). Các ô nhớ $Y[1], Y[2], \dots, Y[55]$ ban đầu được đặt lần lượt bằng các giá trị $X_{54}, X_{53}, \dots, X_0$; ban đầu $j$ bằng $24$ và $k$ bằng $55$. Các lần thực hiện liên tiếp của thuật toán này sẽ tạo ra các số $X_{55}, X_{56}, \dots$ ở đầu ra.

- **A1.** [Cộng.] (Nếu chúng ta sắp xuất ra $X_n$ tại thời điểm này, thì hiện tại $Y[j]$ bằng $X_{n-24}$ và $Y[k]$ bằng $X_{n-55}$.) Đặt $Y[k] \leftarrow (Y[k] + Y[j]) \bmod 2^e$, và xuất ra $Y[k]$.
- **A2.** [Tiến lên.] Giảm $j$ và $k$ đi $1$. Nếu lúc này $j = 0$, đặt $j \leftarrow 55$; ngược lại nếu $k = 0$, đặt $k \leftarrow 55$. $\blacksquare$

Thuật toán này viết bằng ngôn ngữ `MIX` đơn giản như sau:

**Chương trình A** (*Bộ sinh số cộng tính — Additive number generator*). Giả sử rằng các thanh ghi chỉ mục 5 và 6, biểu diễn $j$ và $k$, không bị tác động tới bởi phần còn lại của chương trình mà thường trình này được nhúng vào, đoạn mã sau đây thực hiện Thuật toán A và để lại kết quả trong thanh ghi A.

$$
\begin{array}{ll@{\qquad}l}
\mathtt{LDA} & \mathtt{Y,6} & \underline{\text{A1. Cộng.}} \\
\mathtt{ADD} & \mathtt{Y,5} & Y_k + Y_j\ \text{(có thể tràn số)} \\
\mathtt{STA} & \mathtt{Y,6} & \qquad \rightarrow Y_k. \\
\mathtt{DEC5} & \mathtt{1} & \underline{\text{A2. Tiến lên.}}\ j \leftarrow j - 1. \\
\mathtt{DEC6} & \mathtt{1} & k \leftarrow k - 1. \\
\mathtt{J5P} & \mathtt{*+2} & \\
\mathtt{ENT5} & \mathtt{55} & \text{Nếu } j = 0,\ \text{đặt } j \leftarrow 55. \\
\mathtt{J6P} & \mathtt{*+2} & \\
\mathtt{ENT6} & \mathtt{55} & \text{Nếu } k = 0,\ \text{đặt } k \leftarrow 55.\quad \blacksquare
\end{array}
$$

Bộ sinh này thường nhanh hơn các phương pháp khác mà chúng ta vừa thảo luận, vì nó không đòi hỏi bất kỳ phép nhân nào. Bên cạnh tốc độ, nó còn có chu kỳ dài nhất mà chúng ta từng thấy cho đến nay, ngoại trừ trong bài tập 3.2.1.2–22. Hơn nữa, như Richard Brent đã nhận xét, có thể làm cho nó hoạt động chính xác với các số dấu phẩy động, tránh được nhu cầu chuyển đổi qua lại giữa số nguyên và phân số (xem bài tập 23). Do đó nó rất có thể sẽ tỏ ra là nguồn sinh số ngẫu nhiên *tốt nhất* cho các mục đích thực tế. Lý do chính khiến người ta khó có thể khuyên dùng các dãy như (7) một cách hoàn toàn yên tâm là vì vẫn còn quá ít cơ sở lý thuyết để chứng minh rằng chúng có hay không có các tính chất ngẫu nhiên đáng mong đợi; về cơ bản tất cả những gì chúng ta biết chắc chắn là chu kỳ của nó rất dài, mà điều này thì chưa đủ. Tuy nhiên, John Reiser (Luận án Tiến sĩ, Đại học Stanford, 1977) đã chỉ ra rằng một dãy cộng tính như (7) sẽ có phân phối tốt trong không gian nhiều chiều, miễn là một phỏng đoán hợp lý nhất định là đúng (xem bài tập 26).

Hai con số $24$ và $55$ trong (7) thường được gọi là các *độ trễ* (*lags*), và các số $X_n$ được định nghĩa bởi (7) được gọi là tạo thành một *dãy Fibonacci có trễ* (*lagged Fibonacci sequence*). Những cặp độ trễ như $(24, 55)$ hoạt động tốt nhờ các kết quả lý thuyết được xây dựng trong một số bài tập

<!-- [Vol. 2 | Book Page 29 | PDF Page 41] -->

**Bảng 1**
CÁC CẶP ĐỘ TRỄ MANG LẠI CHU KỲ DÀI THEO MÔ-ĐUN 2 (LAGS THAT YIELD LONG PERIODS MOD 2)

| | | | | | |
|:---:|:---:|:---:|:---:|:---:|:---:|
| $(24, 55)$ | $(37, 100)$ | $(83, 258)$ | $(273, 607)$ | $(576, 3217)$ | $(7083, 19937)$ |
| $(38, 89)$ | $(30, 127)$ | $(107, 378)$ | $(1029, 2281)$ | $(4187, 9689)$ | $(9739, 23209)$ |

Để xem các phần mở rộng của bảng này, hãy xem N. Zierler và J. Brillhart, *Information and Control* **13** (1968), 541–554, **14** (1969), 566–569, **15** (1969), 67–69; Y. Kurita và M. Matsumoto, *Math. Comp.* **56** (1991), 817–821; Heringa, Blöte, và Compagner, *Int. J. Mod. Phys.* **C3** (1992), 561–564.

dưới đây. Tất nhiên sẽ tốt hơn nếu sử dụng các độ trễ lớn hơn đôi chút khi một ứng dụng tình cờ sử dụng, chẳng hạn, từng nhóm $55$ giá trị cùng một lúc; các con số được sinh bởi (7) sẽ không bao giờ có $X_n$ nằm ngặt giữa $X_{n-24}$ và $X_{n-55}$ (xem bài tập 2). J.-M. Normand, H. J. Herrmann, và M. Hajjar đã phát hiện ra những độ chệch (*biases*) nhỏ trong các số được sinh bởi (7) khi họ thực hiện các nghiên cứu Monte Carlo độ chính xác cao quy mô lớn đòi hỏi tới $10^{11}$ số ngẫu nhiên [*J. Statistical Physics* **52** (1988), 441–446]; nhưng các giá trị lớn hơn của $k$ đã làm giảm những hiệu ứng xấu đó. Bảng 1 liệt kê một số cặp hữu ích $(l, k)$ mà với chúng dãy $X_n = (X_{n-l} + X_{n-k}) \bmod 2^e$ có độ dài chu kỳ bằng $2^{e-1}(2^k - 1)$. Trường hợp $(l, k) = (30, 127)$ hẳn là đủ lớn cho hầu hết các ứng dụng, đặc biệt là khi kết hợp với các kỹ thuật tăng cường tính ngẫu nhiên khác mà chúng ta sẽ thảo luận sau.

George Marsaglia [*Comp. Sci. and Statistics: Symposium on the Interface* **16** (1984), 3–10] đã đề xuất thay thế (7) bằng

$$
X_n = (X_{n-24} \cdot X_{n-55}) \bmod m, \qquad n \ge 55,
\tag{7$'$}
$$

trong đó $m$ là bội của $4$ và các số từ $X_0$ đến $X_{54}$ đều lẻ, không đồng thời đồng dư với $1 \pmod 4$. Khi đó các bit có trọng số nhỏ thứ hai có chu kỳ là $2^{55} - 1$, trong khi các bit có trọng số lớn nhất được trộn kỹ lưỡng hơn trước bởi vì chúng phụ thuộc vào tất cả các bit của $X_{n-24}$ và $X_{n-55}$ một cách thực chất. Bài tập 31 chỉ ra rằng độ dài chu kỳ của dãy (7$'$) chỉ ngắn hơn một chút so với của (7).

Các bộ sinh Fibonacci có trễ đã được sử dụng thành công trong nhiều tình huống kể từ năm 1958, nên thật chấn động khi vào thập niên 1990 người ta phát hiện ra rằng trên thực tế chúng lại thất bại trước một phép kiểm định tính ngẫu nhiên cực kỳ đơn giản, hoàn toàn tự nhiên chứ không hề gượng gạo (xem bài tập 3.3.2–31). Một giải pháp khắc phục nhằm tránh những vấn đề như vậy bằng cách loại bỏ các phần tử thích hợp của dãy được mô tả ở gần cuối mục này.

Thay vì xét các dãy cộng tính thuần túy hoặc nhân tính thuần túy, chúng ta có thể xây dựng các bộ sinh số ngẫu nhiên hữu ích bằng cách lấy các tổ hợp tuyến tính tổng quát của $X_{n-1}, \dots, X_{n-k}$ với $k$ nhỏ. Trong trường hợp này, kết quả tốt nhất xảy ra khi mô-đun $m$ là một *số nguyên tố* lớn; chẳng hạn, $m$ có thể được chọn là số nguyên tố lớn nhất nằm vừa trong một từ máy đơn (xem Bảng 4.5.4–2). Khi $m = p$ là số nguyên tố, lý thuyết trường hữu hạn (*finite fields*) cho chúng ta biết rằng có thể tìm được các hệ số nhân $a_1, \dots, a_k$ sao cho dãy được định nghĩa bởi

$$
X_n = (a_1 X_{n-1} + \dots + a_k X_{n-k}) \bmod p
\tag{8}
$$

có độ dài chu kỳ bằng $p^k - 1$; ở đây $X_0, \dots, X_{k-1}$ có thể được chọn tùy ý nhưng không đồng thời bằng không. (Trường hợp đặc biệt $k = 1$ tương ứng với một dãy đồng dư nhân tính có mô-đun nguyên tố, mà chúng ta đã quen thuộc.) Các hằng số

<!-- [Vol. 2 | Book Page 30 | PDF Page 42] -->

$a_1, \dots, a_k$ trong (8) có tính chất mong muốn khi và chỉ khi đa thức

$$
f(x) = x^k - a_1 x^{k-1} - \dots - a_k
\tag{9}
$$

là một "đa thức nguyên thủy theo mô-đun $p$" (*primitive polynomial modulo $p$*), nghĩa là, khi và chỉ khi đa thức này có một nghiệm là phần tử nguyên thủy của trường gồm $p^k$ phần tử (xem bài tập 4.6.2–16).

Tất nhiên, việc các hằng số phù hợp $a_1, \dots, a_k$ mang lại chu kỳ có độ dài $p^k - 1$ đơn thuần *tồn tại* vẫn chưa đủ cho các mục đích thực tế; chúng ta phải có khả năng *tìm* ra chúng, và ta không thể đơn giản thử hết tất cả $p^k$ khả năng, vì $p$ có cỡ bằng kích thước từ máy của máy tính. May mắn thay, có chính xác $\varphi(p^k - 1)/k$ cách chọn phù hợp cho bộ $(a_1, \dots, a_k)$, nên có cơ hội khá tốt để bắt trúng một bộ sau khi thực hiện một vài lần thử ngẫu nhiên. Nhưng chúng ta cũng cần một cách để nhận biết nhanh chóng xem (9) có phải là một đa thức nguyên thủy theo mô-đun $p$ hay không; chắc chắn không thể tưởng tượng nổi việc sinh tới $p^k - 1$ phần tử của dãy rồi ngồi đợi một sự lặp lại! Các phương pháp kiểm tra tính nguyên thủy theo mô-đun $p$ được thảo luận bởi Alanen và Knuth trong *Sankhyā* **A26** (1964), 305–328. Các tiêu chuẩn sau đây có thể được sử dụng: Đặt $r = (p^k - 1)/(p - 1)$.

- **i)** $(-1)^{k-1}a_k$ phải là một căn nguyên thủy theo mô-đun $p$. (Xem Mục 3.2.1.2.)
- **ii)** Đa thức $x^r$ phải đồng dư với $(-1)^{k-1}a_k$, theo mô-đun $f(x)$ và $p$.
- **iii)** Bậc của $x^{r/q} \bmod f(x)$, khi dùng số học đa thức theo mô-đun $p$, phải dương, đối với mỗi ước nguyên tố $q$ của $r$.

Những cách hiệu quả để tính đa thức $x^n \bmod f(x)$, bằng cách sử dụng số học đa thức theo mô-đun một số nguyên tố $p$ cho trước, được thảo luận trong Mục 4.6.2.

Để thực hiện phép kiểm tra này, chúng ta cần biết phân tích ra thừa số nguyên tố của $r = (p^k - 1)/(p - 1)$, và đây chính là nhân tố giới hạn trong phép tính; $r$ có thể được phân tích ra thừa số nguyên tố trong khoảng thời gian hợp lý khi $k = 2$, $3$, và có lẽ cả $4$, nhưng các giá trị cao hơn của $k$ rất khó xử lý khi $p$ lớn. Ngay cả $k = 2$ về thực chất đã làm tăng gấp đôi số lượng "chữ số ngẫu nhiên có nghĩa" so với những gì có thể đạt được với $k = 1$, nên các giá trị lớn hơn của $k$ sẽ hiếm khi cần tới.

Một dạng thích nghi của phép kiểm định phổ (Mục 3.3.4) có thể được dùng để đánh giá dãy các số được sinh bởi (8); xem bài tập 3.3.4–24. Các cân nhắc của mục đó chỉ ra rằng chúng ta *không* nên đưa ra lựa chọn hiển nhiên $a_1 = +1$ hoặc $-1$ khi tồn tại một đa thức nguyên thủy có dạng đó; tốt hơn hết là nên chọn các giá trị lớn, về bản chất là "ngẫu nhiên" của $a_1, \dots, a_k$ thỏa mãn các điều kiện, và kiểm chứng lựa chọn đó bằng cách áp dụng phép kiểm định phổ. Một khối lượng tính toán đáng kể được dùng vào việc tìm $a_1, \dots, a_k$, nhưng tất cả những bằng chứng đã biết đều cho thấy kết quả thu được sẽ là một nguồn sinh số ngẫu nhiên hết sức thỏa đáng. Về bản chất, chúng ta đạt được tính ngẫu nhiên của một bộ sinh đồng dư tuyến tính có độ chính xác bội $k$ (*$k$-tuple precision*), mà chỉ sử dụng các phép toán có độ chính xác đơn.

Trường hợp đặc biệt $p = 2$ có sự thú vị độc lập của riêng nó. Đôi khi người ta mong muốn một bộ sinh số ngẫu nhiên chỉ đơn thuần tạo ra một dãy ngẫu nhiên gồm các *bit* — các số không và một — thay vì các phân số nằm giữa không và một. Có một cách đơn giản để sinh một dãy bit có tính ngẫu nhiên cao trên máy tính nhị phân, thao tác trên các từ máy $k$-bit: Bắt đầu với một từ nhị phân khác không tùy ý `X`. Để lấy bit ngẫu nhiên tiếp theo của dãy, hãy thực hiện các phép toán sau đây, được trình bày bằng ngôn ngữ của máy `MIX`

<!-- [Vol. 2 | Book Page 31 | PDF Page 43] -->

(xem bài tập 16):

$$
\begin{array}{ll@{\qquad}l}
\mathtt{LDA} & \mathtt{X} & \text{(Giả sử rằng cờ tràn hiện đang ``tắt.'')} \\
\mathtt{ADD} & \mathtt{X} & \text{Dịch trái một bit.} \\
\mathtt{JNOV} & \mathtt{*+2} & \text{Nhảy nếu bit cao ban đầu bằng không.} \\
\mathtt{XOR} & \mathtt{A} & \text{Ngược lại hiệu chỉnh số bằng phép ``hoặc loại trừ'' (exclusive or).} \\
\mathtt{STA} & \mathtt{X} & \blacksquare
\end{array}
\tag{10}
$$

Lệnh thứ tư ở đây là phép toán "hoặc loại trừ" (*exclusive or*) có mặt trên hầu như tất cả các máy tính nhị phân (xem bài tập 2.5–28 và Mục 7.1); nó làm đảo giá trị mỗi vị trí bit của `rA` tại những nơi mà ô nhớ `A` có bit "$1$". Giá trị trong ô nhớ `A` là hằng số nhị phân $(a_1 \dots a_k)_2$, trong đó $x^k - a_1 x^{k-1} - \dots - a_k$ là một đa thức nguyên thủy theo mô-đun $2$ như ở trên. Sau khi đoạn mã (10) được thực thi, bit tiếp theo của dãy được sinh có thể được lấy là bit có trọng số nhỏ nhất của từ máy `X`. Ngoài ra, chúng ta cũng có thể nhất quán sử dụng bit có trọng số lớn nhất của `X`, nếu bit có trọng số lớn nhất thuận tiện hơn.

![Hình 1. Nội dung liên tiếp của từ máy X trong phương pháp nhị phân.](../../assets/vol2/fig_03_01_binary_method_word_x.png)

$$
\begin{array}{l@{\qquad\qquad}l}
\begin{array}{c}
\mathtt{1011} \\
\mathtt{0101} \\
\mathtt{1010} \\
\mathtt{0111} \\
\mathtt{1110} \\
\mathtt{1111} \\
\mathtt{1101} \\
\mathtt{1001} \\
\mathtt{0001} \\
\mathtt{0010} \\
\mathtt{0100} \\
\mathtt{1000} \\
\mathtt{0011} \\
\mathtt{0110} \\
\mathtt{1100} \\
\mathtt{1011}
\end{array}
&
\begin{array}{l}
\\[110pt]
\textbf{Hình 1.}\ \text{Nội dung liên tiếp của từ máy }\mathtt{X}\text{ trong phương pháp} \\
\text{nhị phân, giả sử rằng }k = 4\text{ và }\mathtt{CONTENTS(A)} = (0011)_2.
\end{array}
\end{array}
$$

Ví dụ, hãy xét Hình 1, minh họa dãy được sinh ra ứng với $k = 4$ và $\mathtt{CONTENTS(A)} = (0011)_2$. Tất nhiên đây là một giá trị nhỏ bất thường đối với $k$. Cột bên phải cho thấy dãy các bit của dãy, cụ thể là $1101011110001001\dots$, lặp lại trong một chu kỳ có độ dài $2^k - 1 = 15$. Dãy này khá ngẫu nhiên, xét tới việc nó chỉ được sinh ra với bốn bit bộ nhớ; để thấy điều này, hãy xét các bộ bốn bit liền kề xuất hiện trong chu kỳ, cụ thể là $1101$, $1010$, $0101$, $1011$, $0111$, $1111$, $1110$, $1100$, $1000$, $0001$, $0010$, $0100$, $1001$, $0011$, $0110$. Nhìn chung, mọi bộ $k$ bit liền kề khả dĩ đều xuất hiện đúng một lần trong chu kỳ, ngoại trừ bộ gồm toàn số không, vì độ dài chu kỳ là $2^k - 1$; do đó, các bộ $k$ bit liền kề về bản chất là độc lập với nhau. Chúng ta sẽ thấy trong Mục 3.5 rằng đây là một tiêu chuẩn rất mạnh cho tính ngẫu nhiên khi $k$ bằng, chẳng hạn, $30$ trở lên. Các kết quả lý thuyết minh họa tính ngẫu nhiên của dãy này được đưa ra trong một bài báo của R. C. Tausworthe, *Math. Comp.* **19** (1965), 201–209.

Các đa thức nguyên thủy theo mô-đun $2$ có bậc $\le 168$ đã được lập bảng bởi W. Stahnke, *Math. Comp.* **27** (1973), 977–980. Khi $k = 35$, chúng ta có thể lấy

$$
\mathtt{CONTENTS(A)} = (00000000000000000000000000000000101)_2,
$$

nhưng những cân nhắc trong bài tập 18 và 3.3.4–24 hàm ý rằng sẽ tốt hơn nếu tìm các hằng số "ngẫu nhiên" xác định các đa thức nguyên thủy theo mô-đun $2$.

<!-- [Vol. 2 | Book Page 32 | PDF Page 44] -->

*Cảnh báo:* Một số người đã mắc bẫy khi tin rằng kỹ thuật sinh bit ngẫu nhiên này có thể được dùng để sinh các phân số ngẫu nhiên toàn từ máy $(.X_0 X_1 \dots X_{k-1})_2$, $(.X_k X_{k+1} \dots X_{2k-1})_2$, $\dots$; nhưng trên thực tế nó lại là một nguồn sinh phân số ngẫu nhiên rất tồi, mặc dù từng bit riêng lẻ thì khá ngẫu nhiên. Bài tập 18 giải thích tại sao.

Bộ sinh cộng tính (7) của Mitchell và Moore về bản chất dựa trên khái niệm đa thức nguyên thủy: Đa thức $x^{55} + x^{24} + 1$ là nguyên thủy, và Bảng 1 về thực chất là danh sách một số tam thức nguyên thủy (*primitive trinomials*) theo mô-đun $2$. Một bộ sinh gần như giống hệt với bộ sinh của Mitchell và Moore đã được tìm ra một cách độc lập vào năm 1971 bởi T. G. Lewis và W. H. Payne [*JACM* **20** (1973), 456–468], nhưng sử dụng phép "hoặc loại trừ" thay vì phép cộng; điều này làm cho độ dài chu kỳ bằng đúng $2^{55} - 1$. Mỗi vị trí bit trong dãy của Lewis và Payne chạy qua cùng một dãy tuần hoàn đó, nhưng có điểm xuất phát riêng của mình. Kinh nghiệm thực tế đã chỉ ra rằng (7) mang lại kết quả tốt hơn.

Đến đây chúng ta đã thấy rằng các dãy với $0 \le X_n < m$ và chu kỳ $m^k - 1$ có thể được xây dựng mà không gặp nhiều khó khăn, khi $X_n$ là một hàm thích hợp của $X_{n-1}, \dots, X_{n-k}$ và khi $m$ là số nguyên tố. Chu kỳ cao nhất có thể hình dung được đối với *bất kỳ* dãy nào được định nghĩa bởi một hệ thức có dạng

$$
X_n = f(X_{n-1}, \dots, X_{n-k}), \qquad 0 \le X_n < m,
\tag{11}
$$

dễ thấy là bằng $m^k$. M. H. Martin [*Bull. Amer. Math. Soc.* **40** (1934), 859–864] là người đầu tiên chỉ ra rằng các hàm đạt được chu kỳ cực đại này đều tồn tại với mọi $m$ và $k$. Phương pháp của ông rất dễ phát biểu (bài tập 17) và lập trình tương đối hiệu quả (bài tập 29), nhưng lại không phù hợp để sinh số ngẫu nhiên bởi vì nó làm thay đổi giá trị của $X_{n-1} + \dots + X_{n-k}$ rất chậm: Tất cả các bộ $k$ phần tử đều xuất hiện, nhưng không theo một thứ tự ngẫu nhiên cho lắm. Một lớp tốt hơn gồm các hàm $f$ mang lại chu kỳ cực đại $m^k$ được xem xét trong bài tập 21. Các chương trình tương ứng, nhìn chung, không hiệu quả bằng các phương pháp khác mà chúng ta đã mô tả cho việc sinh số ngẫu nhiên, nhưng chúng thực sự mang lại tính ngẫu nhiên có thể chứng minh được khi xét toàn bộ chu kỳ.

Nhiều lược đồ khác đã được đề xuất để sinh số ngẫu nhiên. Phương pháp thú vị nhất trong số các phương pháp thay thế này rất có thể là các *dãy đồng dư nghịch đảo* (*inversive congruential sequences*) được đề xuất bởi Eichenauer và Lehn [*Statistische Hefte* **27** (1986), 315–326]:

$$
X_{n+1} = (aX_n^{-1} + c) \bmod p.
\tag{12}
$$

Ở đây $p$ là số nguyên tố, $X_n$ biến thiên trên tập hợp $\{0, 1, \dots, p - 1, \infty\}$, và các phần tử nghịch đảo được định nghĩa bởi $0^{-1} = \infty$, $\infty^{-1} = 0$, còn trong các trường hợp khác thì $X^{-1}X \equiv 1 \pmod p$. Vì $0$ luôn được nối tiếp bởi $\infty$ và sau đó là bởi $c$ trong dãy này, chúng ta có thể định nghĩa đơn giản $0^{-1} = 0$ cho mục đích cài đặt; nhưng lý thuyết sẽ gọn gàng và dễ phát triển hơn khi $0^{-1} = \infty$. Các thuật toán hiệu quả phù hợp để cài đặt bằng phần cứng hiện đã có sẵn để tính $X^{-1}$ theo mô-đun $p$; xem, chẳng hạn, bài tập 4.5.2–39. Tuy nhiên, thật không may là phép toán này lại không nằm trong tập lệnh của hầu hết các máy tính. Bài tập 35 chỉ ra rằng nhiều cách chọn $a$ và $c$ mang lại độ dài chu kỳ cực đại $p + 1$. Bài tập 37 chứng minh tính chất quan trọng nhất:

<!-- [Vol. 2 | Book Page 33 | PDF Page 45] -->

Các dãy đồng dư nghịch đảo hoàn toàn thoát khỏi cấu trúc dàn (*lattice structure*) vốn là đặc trưng của các dãy đồng dư tuyến tính.

Một lớp kỹ thuật quan trọng khác giải quyết việc *kết hợp* (*combination*) các bộ sinh số ngẫu nhiên. Sẽ luôn có những người cảm thấy rằng các phương pháp đồng dư tuyến tính, phương pháp cộng tính, v.v., đều quá đơn giản để có thể cho ra những dãy đủ ngẫu nhiên; và có lẽ sẽ chẳng bao giờ có thể *chứng minh* rằng sự hoài nghi của họ là vô căn cứ — thật vậy, biết đâu họ lại đúng — nên việc tranh cãi về điểm này là khá vô ích. Có những cách tương đối hiệu quả để kết hợp hai dãy thành một dãy thứ ba có tính ngẫu nhiên hỗn độn đủ để làm hài lòng tất cả mọi người trừ những kẻ hoài nghi ngoan cố nhất.

Giả sử chúng ta có hai dãy $X_0, X_1, \dots$ và $Y_0, Y_1, \dots$ gồm các số ngẫu nhiên nằm giữa $0$ và $m - 1$, tốt nhất là được sinh bởi hai phương pháp không liên quan với nhau. Khi đó, chẳng hạn, chúng ta có thể dùng một dãy ngẫu nhiên để hoán vị các phần tử của dãy kia, như được đề xuất bởi M. D. MacLaren và G. Marsaglia [*JACM* **12** (1965), 83–89; xem thêm Marsaglia và Bray, *CACM* **11** (1968), 757–759]:

**Thuật toán M** (*Ngẫu nhiên hóa bằng cách tráo — Randomizing by shuffling*). Cho trước các phương pháp để sinh hai dãy $\langle X_n \rangle$ và $\langle Y_n \rangle$, thuật toán này sẽ lần lượt xuất ra các số hạng của một dãy "ngẫu nhiên hơn đáng kể". Chúng ta sử dụng một bảng phụ $V[0], V[1], \dots, V[k - 1]$, trong đó $k$ là một số nào đó được chọn sao cho thuận tiện, thường nằm vào khoảng lân cận $100$. Ban đầu, bảng $V$ được lấp đầy bởi $k$ giá trị đầu tiên của dãy $X$.

- **M1.** [Sinh $X, Y$.] Đặt $X$ và $Y$ lần lượt bằng các phần tử tiếp theo của hai dãy $\langle X_n \rangle$ và $\langle Y_n \rangle$.
- **M2.** [Trích xuất $j$.] Đặt $j \leftarrow \lfloor kY/m \rfloor$, trong đó $m$ là mô-đun được sử dụng trong dãy $\langle Y_n \rangle$; nghĩa là, $j$ là một giá trị ngẫu nhiên, $0 \le j < k$, được xác định bởi $Y$.
- **M3.** [Tráo đổi.] Xuất ra $V[j]$ và sau đó đặt $V[j] \leftarrow X$. $\blacksquare$

Làm ví dụ, giả sử rằng Thuật toán M được áp dụng cho hai dãy sau đây, với $k = 64$:

$$
\begin{aligned}
X_0 &= 5772156649, &\qquad X_{n+1} &= (3141592653X_n + 2718281829) \bmod 2^{35}; \\
Y_0 &= 1781072418, &\qquad Y_{n+1} &= (2718281829Y_n + 3141592653) \bmod 2^{35}.
\end{aligned}
\tag{13}
$$

Dựa trên cơ sở trực giác, có vẻ an toàn khi dự đoán rằng dãy thu được bằng cách áp dụng Thuật toán M cho (13) sẽ thỏa mãn yêu cầu của hầu như *bất kỳ ai* về tính ngẫu nhiên trong một dãy do máy tính sinh ra, bởi vì mối quan hệ giữa các số hạng đứng gần nhau của đầu ra gần như đã bị xóa nhòa hoàn toàn. Hơn nữa, thời gian cần thiết để sinh dãy này chỉ dài hơn một chút so với gấp đôi thời gian cần để sinh một mình dãy $\langle X_n \rangle$.

Bài tập 15 chứng minh rằng độ dài chu kỳ của đầu ra từ Thuật toán M sẽ là bội chung nhỏ nhất của độ dài chu kỳ của $\langle X_n \rangle$ và $\langle Y_n \rangle$, trong hầu hết các tình huống được quan tâm trong thực tế. Nói riêng, nếu chúng ta loại bỏ giá trị $0$ khi nó xuất hiện trong dãy $Y$, sao cho $\langle Y_n \rangle$ có độ dài chu kỳ là $2^{35} - 1$, thì các con số được sinh bởi Thuật toán M từ (12) [*(13)*] sẽ có chu kỳ dài $2^{70} - 2^{35}$. [Xem J. Arthur Greenwood, *Comp. Sci. and Statistics: Symp. on the Interface* **9** (1976), 222.]

<!-- [Vol. 2 | Book Page 34 | PDF Page 46] -->

Tuy nhiên, có một cách thậm chí còn tốt hơn để tráo các phần tử của một dãy, được khám phá bởi Carter Bays và S. D. Durham [*ACM Trans. Math. Software* **2** (1976), 59–64]. Hướng tiếp cận của họ, mặc dù nhìn bề ngoài có vẻ tương tự như Thuật toán M, lại có thể mang lại hiệu năng tốt hơn đáng ngạc nhiên dù chỉ đòi hỏi một dãy đầu vào $\langle X_n \rangle$ thay vì hai dãy:

**Thuật toán B** (*Ngẫu nhiên hóa bằng cách tráo — Randomizing by shuffling*). Cho trước một phương pháp để sinh một dãy $\langle X_n \rangle$, thuật toán này sẽ lần lượt xuất ra các số hạng của một dãy "ngẫu nhiên hơn đáng kể", bằng cách sử dụng một bảng phụ $V[0], V[1], \dots, V[k - 1]$ giống như trong Thuật toán M. Ban đầu bảng $V$ được lấp đầy bởi $k$ giá trị đầu tiên của dãy $X$, và một biến phụ $Y$ được đặt bằng giá trị thứ $(k + 1)$.

- **B1.** [Trích xuất $j$.] Đặt $j \leftarrow \lfloor kY/m \rfloor$, trong đó $m$ là mô-đun được sử dụng trong dãy $\langle X_n \rangle$; nghĩa là, $j$ là một giá trị ngẫu nhiên, $0 \le j < k$, được xác định bởi $Y$.
- **B2.** [Tráo đổi.] Đặt $Y \leftarrow V[j]$, xuất ra $Y$, và sau đó đặt $V[j]$ bằng phần tử tiếp theo của dãy $\langle X_n \rangle$. $\blacksquare$

Người đọc được khuyến khích làm bài tập 3 và 5, nhằm cảm nhận được sự khác biệt giữa Thuật toán M và B.

Trên máy `MIX`, chúng ta có thể cài đặt Thuật toán B bằng cách lấy $k$ bằng kích thước byte, thu được lược đồ sinh đơn giản sau đây một khi bước khởi tạo đã hoàn tất:

$$
\begin{array}{ll@{\qquad}l}
\mathtt{LD6} & \mathtt{Y(1:1)} & j \leftarrow \text{byte bậc cao của }Y. \\
\mathtt{LDA} & \mathtt{X} & \mathrm{rA} \leftarrow X_n. \\
\mathtt{INCA} & \mathtt{1} & \text{(xem bài tập 3.2.1.1–1)} \\
\mathtt{MUL} & \mathtt{A} & \mathrm{rX} \leftarrow X_{n+1}. \\
\mathtt{STX} & \mathtt{X} & \text{``}n \leftarrow n + 1.\text{''} \\
\mathtt{LDA} & \mathtt{V,6} & \\
\mathtt{STA} & \mathtt{Y} & Y \leftarrow V[j]. \\
\mathtt{STX} & \mathtt{V,6} & V[j] \leftarrow X_n.\quad \blacksquare
\end{array}
\tag{14}
$$

Đầu ra xuất hiện trong thanh ghi A. Lưu ý rằng Thuật toán B chỉ đòi hỏi thêm bốn lệnh phụ trội cho mỗi con số được sinh ra.

F. Gebhardt [*Math. Comp.* **21** (1967), 708–709] nhận thấy rằng những dãy ngẫu nhiên thỏa đáng vẫn được tạo ra bởi Thuật toán M ngay cả khi nó được áp dụng cho một dãy phi ngẫu nhiên như dãy Fibonacci, với $X_n = F_{2n} \bmod m$ và $Y_n = F_{2n+1} \bmod m$. Tuy nhiên, Thuật toán M cũng có thể tạo ra một dãy *kém* ngẫu nhiên hơn các dãy ban đầu, nếu $\langle X_n \rangle$ và $\langle Y_n \rangle$ có mối liên hệ chặt chẽ với nhau, như được chỉ ra trong bài tập 3. Những vấn đề như vậy dường như không nảy sinh với Thuật toán B. Vì Thuật toán B sẽ không làm cho bất kỳ dãy nào trở nên kém ngẫu nhiên hơn, và vì nó làm tăng cường tính ngẫu nhiên với chi phí phụ thêm rất nhỏ, nên nó có thể được khuyên dùng kết hợp với bất kỳ bộ sinh số ngẫu nhiên nào khác.

Tuy nhiên, các phương pháp tráo có một nhược điểm cố hữu: Chúng chỉ làm thay đổi thứ tự của các số được sinh ra, chứ không làm thay đổi bản thân các con số đó. Đối với hầu hết các mục đích thì thứ tự là yếu tố quyết định, nhưng nếu một bộ sinh số ngẫu nhiên thất bại trước phép kiểm định "khoảng cách ngày sinh" (*birthday spacings test*) được thảo luận trong Mục 3.3.2 hoặc phép kiểm định bước ngẫu nhiên (*random-walk test*) ở bài tập 3.3.2–31, thì nó cũng sẽ chẳng khá hơn được bao nhiêu sau khi được tráo. Việc tráo

<!-- [Vol. 2 | Book Page 35 | PDF Page 47] -->

cũng có một nhược điểm tương đối là nó không cho phép chúng ta bắt đầu tại một vị trí cho trước trong chu kỳ, hoặc nhảy nhanh từ $X_n$ tới $X_{n+k}$ với $k$ lớn.

Do đó, nhiều người đã đề xuất việc kết hợp hai dãy $\langle X_n \rangle$ và $\langle Y_n \rangle$ theo một cách đơn giản hơn nhiều, giúp tránh được cả hai nhược điểm của phương pháp tráo: Chúng ta có thể sử dụng một phép kết hợp như

$$
Z_n = (X_n - Y_n) \bmod m
\tag{15}
$$

khi $0 \le X_n < m$ và $0 \le Y_n < m' \le m$. Bài tập 13 và 14 thảo luận độ dài chu kỳ của những dãy như vậy; bài tập 3.3.2–23 chỉ ra rằng (15) có xu hướng tăng cường tính ngẫu nhiên khi các hạt giống (*seeds*) $X_0$ và $Y_0$ được chọn độc lập với nhau.

Một cách thậm chí còn đơn giản hơn để loại bỏ các độ chệch cấu trúc của những con số được sinh bằng số học đã được đề xuất ngay từ những ngày đầu của ngành máy tính bởi J. Todd và O. Taussky Todd [*Symp. on Monte Carlo Methods* (Wiley, 1956), 15–28]: Chúng ta chỉ việc vứt bỏ đi một số phần tử của dãy. Đề xuất của họ ít có tác dụng với các bộ sinh đồng dư tuyến tính, nhưng ngày nay nó lại trở nên khá thích hợp khi gắn với các bộ sinh như (7) vốn có chu kỳ cực kỳ dài, bởi vì chúng ta có dư dả các con số để loại bỏ.

Cách đơn giản nhất để cải thiện tính ngẫu nhiên của (7) là chỉ sử dụng mỗi số hạng thứ $j$, với một số $j$ nhỏ nào đó. Nhưng một lược đồ tốt hơn, mà có lẽ thậm chí còn đơn giản hơn, là sử dụng (7) để tạo ra, chẳng hạn, $500$ số ngẫu nhiên trong một mảng rồi chỉ sử dụng $55$ số đầu tiên trong số chúng. Sau khi $55$ số đó đã được dùng hết, chúng ta lại sinh thêm $500$ số nữa theo cùng cách đó. Ý tưởng này được đề xuất bởi Martin Lüscher [*Computer Physics Communications* **79** (1994), 100–110], được thúc đẩy bởi lý thuyết hỗn loạn trong các hệ động lực (*theory of chaos in dynamical systems*): Chúng ta có thể xem (7) là một quá trình ánh xạ $55$ giá trị $(X_{n-55}, \dots, X_{n-1})$ thành một vectơ khác gồm $55$ giá trị $(X_{n+t-55}, \dots, X_{n+t-1})$. Giả sử chúng ta sinh $t \ge 55$ giá trị và sử dụng $55$ giá trị đầu tiên trong số chúng. Khi đó nếu $t = 55$ thì vectơ giá trị mới khá gần với vectơ cũ; nhưng nếu $t \approx 500$ thì hầu như không còn tương quan nào giữa cũ và mới (xem bài tập 33). Đối với trường hợp tương tự của các bộ sinh cộng-có-nhớ hoặc trừ-có-mượn (bài tập 3.2.1.1–14), các vectơ trên thực tế được biết chính là biểu diễn cơ số $b$ của các con số trong một bộ sinh đồng dư tuyến tính, và hệ số nhân liên quan khi chúng ta sinh $t$ số mỗi lần là $b^{-t}$. Do đó, lý thuyết của Lüscher cho trường hợp này có thể được xác nhận bằng phép kiểm định phổ ở Mục 3.3.4. Một bộ sinh số ngẫu nhiên khả chuyển, dựa trên dãy Fibonacci có trễ được tăng cường bằng hướng tiếp cận của Lüscher, xuất hiện trong Mục 3.6, cùng với những bình luận sâu hơn.

Các bộ sinh số ngẫu nhiên điển hình chỉ thực hiện một vài phép nhân và/hoặc phép cộng để đi từ một phần tử của dãy sang phần tử tiếp theo. Khi những bộ sinh như vậy được kết hợp như gợi ý ở trên, lương tri thông thường mách bảo chúng ta rằng các dãy thu được hẳn phải không thể phân biệt được với các số ngẫu nhiên thực sự. Nhưng những linh cảm trực giác không thể thay thế cho phép chứng minh toán học chặt chẽ. Nếu chúng ta sẵn lòng thực hiện nhiều công việc tính toán hơn — chẳng hạn gấp $1000$ hoặc $1000000$ lần — chúng ta có thể thu được những dãy mà đối với chúng có sẵn những đảm bảo lý thuyết tốt hơn hẳn về tính ngẫu nhiên.

Ví dụ, hãy xét dãy các bit $B_1, B_2, \dots$ được sinh bởi

$$
X_{n+1} = X_n^2 \bmod M, \qquad B_n = X_n \bmod 2,
\tag{16}
$$

<!-- [Vol. 2 | Book Page 36 | PDF Page 48] -->

[Blum, Blum, và Shub, *SICOMP* **15** (1986), 364–383], hoặc dãy tinh vi hơn được sinh bởi

$$
X_{n+1} = X_n^2 \bmod M, \qquad B_n = X_n \cdot Z \bmod 2,
\tag{17}
$$

trong đó tích vô hướng của hai số nhị phân $r$-bit $(x_{r-1} \dots x_0)_2$ và $(z_{r-1} \dots z_0)_2$ là $x_{r-1}z_{r-1} + \dots + x_0z_0$; ở đây $Z$ là một "mặt nạ" (*mask*) $r$-bit, và $r$ là số lượng bit trong $M$. Mô-đun $M$ nên là tích của hai số nguyên tố lớn có dạng $4k + 3$, và giá trị khởi đầu $X_0$ nên nguyên tố cùng nhau với $M$. Quy tắc (17), do Leonid Levin đề xuất, là một biến tấu phóng tác từ phương pháp bình phương lấy giữa (*middle-square method*) nguyên thủy của von Neumann; chúng ta sẽ gọi nó là *phương pháp bình phương xáo trộn* (*muddle-square method*), bởi vì nó xáo trộn các bit của các bình phương. Tất nhiên, quy tắc (16) là trường hợp đặc biệt khi $Z = 1$.

Mục 3.5F chứa một phép chứng minh cho thấy, khi $X_0$, $Z$, và $M$ được chọn ngẫu nhiên, các dãy được sinh bởi (16) và (17) vượt qua tất cả các phép kiểm định thống kê về tính ngẫu nhiên vốn đòi hỏi khối lượng công việc không vượt quá việc phân tích các số lớn ra thừa số nguyên tố. Nói cách khác, các bit này không thể bị phân biệt với các số ngẫu nhiên thực sự bởi bất kỳ phép tính nào kéo dài dưới $100$ năm trên những siêu máy tính nhanh nhất hiện nay, khi $M$ đủ lớn, trừ phi người ta có thể tìm ra các thừa số của một tỷ lệ không tầm thường những con số như vậy nhanh hơn rất nhiều so với những gì được biết hiện nay. Công thức (16) đơn giản hơn (17), nhưng mô-đun $M$ trong (16) phải lớn hơn đôi chút so với trong (17) nếu chúng ta muốn đạt được cùng những đảm bảo thống kê như nhau.

### BÀI TẬP (EXERCISES)

**► 1.** $[12]$ Trong thực tế, chúng ta tạo các số ngẫu nhiên bằng cách sử dụng $X_{n+1} = (aX_n + c) \bmod m$, trong đó các $X$ là *số nguyên*, rồi sau đó xem chúng như các *phân số* $U_n = X_n/m$. Hệ thức truy hồi cho $U_n$ thực chất là

$$
U_{n+1} = (aU_n + c/m) \bmod 1.
$$

Hãy thảo luận việc sinh các dãy ngẫu nhiên bằng cách sử dụng *trực tiếp* hệ thức này, thông qua việc sử dụng số học dấu phẩy động trên máy tính.

**► 2.** $[M20]$ Một nguồn sinh số ngẫu nhiên tốt sẽ có $X_{n-1} < X_{n+1} < X_n$ khoảng một phần sáu số lần, bởi vì mỗi thứ tự tương đối trong sáu thứ tự khả dĩ của $X_{n-1}$, $X_n$, và $X_{n+1}$ đều phải có xác suất ngang nhau. Tuy nhiên, hãy chỉ ra rằng thứ tự nói trên *không bao giờ* xảy ra nếu sử dụng dãy Fibonacci (5).

**3.** $[23]$ (a) Dãy nào sẽ xuất hiện từ Thuật toán M nếu

$$
X_0 = 0,\quad X_{n+1} = (5X_n + 3) \bmod 8,\qquad Y_0 = 0,\quad Y_{n+1} = (5Y_n + 1) \bmod 8,
$$

và $k = 4$? (Lưu ý rằng độ mạnh bằng hai, nên ngay từ đầu $\langle X_n \rangle$ và $\langle Y_n \rangle$ đã không ngẫu nhiên lắm.) (b) Điều gì xảy ra nếu áp dụng Thuật toán B cho cùng dãy $\langle X_n \rangle$ này với $k = 4$?

**4.** $[00]$ Tại sao byte có trọng số lớn nhất lại được sử dụng ở dòng đầu tiên của chương trình (14), thay vì một byte nào khác?

**► 5.** $[20]$ Thảo luận việc sử dụng $X_n = Y_n$ trong Thuật toán M nhằm cải thiện tốc độ sinh số. Kết quả có tương tự với Thuật toán B hay không?

**6.** $[10]$ Trong phương pháp nhị phân (10), văn bản chính phát biểu rằng bit bậc thấp của `X` là ngẫu nhiên, nếu đoạn mã được thực hiện lặp đi lặp lại. Tại sao toàn bộ *từ máy* `X` lại không ngẫu nhiên?

<!-- [Vol. 2 | Book Page 37 | PDF Page 49] -->

**7.** $[20]$ Chứng minh rằng một dãy đầy đủ có độ dài $2^e$ (nghĩa là một dãy mà trong đó mỗi bộ trong số $2^e$ bộ khả dĩ gồm $e$ bit liền kề xuất hiện đúng một lần trong chu kỳ) có thể thu được nếu chương trình (10) được đổi thành như sau:

$$
\begin{array}{ll@{\qquad}ll@{\qquad}ll@{\qquad}ll}
\mathtt{LDA} & \mathtt{X} & \mathtt{LDA} & \mathtt{A} & \mathtt{JNOV} & \mathtt{*+3} & \mathtt{XOR} & \mathtt{A} \\
\mathtt{JANZ} & \mathtt{*+2} & \mathtt{ADD} & \mathtt{X} & \mathtt{JAZ} & \mathtt{*+2} & \mathtt{STA} & \mathtt{X} \quad \blacksquare
\end{array}
$$

**8.** $[M39]$ Chứng minh rằng dãy đồng dư bậc hai (3) có độ dài chu kỳ bằng $m$ khi và chỉ khi các điều kiện sau đây được thỏa mãn:
- **i)** $c$ nguyên tố cùng nhau với $m$;
- **ii)** $d$ và $a - 1$ đều là bội của $p$, với mọi số nguyên tố lẻ $p$ là ước của $m$;
- **iii)** $d$ là số chẵn, và $d \equiv a - 1 \pmod 4$, nếu $m$ là bội của $4$;
  $d \equiv a - 1 \pmod 2$, nếu $m$ là bội của $2$;
- **iv)** $d \not\equiv 3c \pmod 9$, nếu $m$ là bội của $9$.

[*Gợi ý:* Dãy được định nghĩa bởi $X_0 = 0$, $X_{n+1} = dX_n^2 + aX_n + c$ theo mô-đun $m$ có chu kỳ dài $m$ chỉ khi cùng dãy đó xét theo mô-đun một ước số bất kỳ $r$ của $m$ có độ dài chu kỳ bằng $r$.]

**► 9.** $[M24]$ (R. R. Coveyou.) Sử dụng kết quả của bài tập 8 để chứng minh rằng phương pháp bình phương lấy giữa có cải biên (4) có độ dài chu kỳ bằng $2^{e-2}$.

**10.** $[M29]$ Chứng minh rằng nếu $X_0$ và $X_1$ không đồng thời chẵn và nếu $m = 2^e$, thì chu kỳ của dãy Fibonacci (5) là $3 \cdot 2^{e-1}$.

**11.** $[M36]$ Mục đích của bài tập này là phân tích một số tính chất của các dãy số nguyên thỏa mãn hệ thức truy hồi

$$
X_n = a_1 X_{n-1} + \dots + a_k X_{n-k}, \qquad n \ge k.
$$

Nếu chúng ta có thể tính độ dài chu kỳ của dãy này theo mô-đun $m = p^e$, khi $p$ là số nguyên tố, thì độ dài chu kỳ đối với một mô-đun tùy ý $m$ sẽ là bội chung nhỏ nhất của các độ dài chu kỳ ứng với các thừa số lũy thừa nguyên tố của $m$.
- **a)** Nếu $f(z)$, $a(z)$, $b(z)$ là các đa thức với hệ số nguyên, ta hãy viết $a(z) \equiv b(z) \pmod{f(z)\text{ và }m}$ nếu $a(z) = b(z) + f(z)u(z) + mv(z)$ với các đa thức $u(z)$ và $v(z)$ nào đó có hệ số nguyên. Hãy chứng minh rằng mệnh đề sau đây đúng khi $f(0) = 1$ và $p^e > 2$: Nếu $z^\lambda \equiv 1 \pmod{f(z)\text{ và }p^e}$ và $z^\lambda \not\equiv 1 \pmod{f(z)\text{ và }p^{e+1}}$, thì $z^{p\lambda} \equiv 1 \pmod{f(z)\text{ và }p^{e+1}}$ và $z^{p\lambda} \not\equiv 1 \pmod{f(z)\text{ và }p^{e+2}}$.
- **b)** Đặt $f(z) = 1 - a_1 z - \dots - a_k z^k$, và đặt

$$
G(z) = 1/f(z) = A_0 + A_1 z + A_2 z^2 + \dots\,.
$$

Gọi $\lambda(m)$ là độ dài chu kỳ của $\langle A_n \bmod m \rangle$. Chứng minh rằng $\lambda(m)$ là số nguyên dương nhỏ nhất $\lambda$ sao cho $z^\lambda \equiv 1 \pmod{f(z)\text{ và }m}$.
- **c)** Cho biết $p$ là số nguyên tố, $p^e > 2$, và $\lambda(p^e) \ne \lambda(p^{e+1})$, hãy chứng minh rằng $\lambda(p^{e+r}) = p^r \lambda(p^e)$ với mọi $r \ge 0$. (Như vậy, để tìm độ dài chu kỳ của dãy $\langle A_n \bmod 2^e \rangle$, chúng ta có thể tính $\lambda(4)$, $\lambda(8)$, $\lambda(16)$, $\dots$ cho đến khi tìm được số $e \ge 3$ nhỏ nhất sao cho $\lambda(2^e) \ne \lambda(4)$; khi đó độ dài chu kỳ sẽ được xác định $\bmod 2^e$ với mọi $e$. Bài tập 4.6.3–26 giải thích cách tính $X_n$ với $n$ lớn trong $O(\log n)$ phép toán.)
- **d)** Chỉ ra rằng bất kỳ dãy số nguyên nào thỏa mãn hệ thức truy hồi nêu ở đầu bài tập này đều có hàm sinh $g(z)/f(z)$, với một đa thức $g(z)$ nào đó có hệ số nguyên.
- **e)** Cho biết hai đa thức $f(z)$ và $g(z)$ ở phần (d) nguyên tố cùng nhau theo mô-đun $p$ (xem Mục 4.6.1), hãy chứng minh rằng dãy $\langle X_n \bmod p^e \rangle$ có chính xác cùng

<!-- [Vol. 2 | Book Page 38 | PDF Page 50] -->

độ dài chu kỳ như dãy đặc biệt $\langle A_n \bmod p^e \rangle$ trong (b). (Không thể thu được chu kỳ dài hơn bởi *bất kỳ* cách chọn nào của $X_0, \dots, X_{k-1}$, vì dãy tổng quát là một tổ hợp tuyến tính của các "phép dịch" của dãy đặc biệt.) [*Gợi ý:* Theo bài tập 4.6.2–22 (bổ đề Hensel), tồn tại các đa thức sao cho $a(z)f(z) + b(z)g(z) \equiv 1 \pmod{p^e}$.]

**► 12.** $[M28]$ Tìm các số nguyên $X_0$, $X_1$, $a$, $b$, và $c$ sao cho dãy

$$
X_{n+1} = (aX_n + bX_{n-1} + c) \bmod 2^e, \qquad n \ge 1,
$$

có độ dài chu kỳ lớn nhất trong tất cả các dãy thuộc loại này. [*Gợi ý:* Từ đó suy ra rằng $X_{n+2} = \bigl((a + 1)X_{n+1} + (b - a)X_n - bX_{n-1}\bigr) \bmod 2^e$; xem bài tập 11(c).]

**13.** $[M20]$ Cho $\langle X_n \rangle$ và $\langle Y_n \rangle$ là các dãy số nguyên $\bmod m$ có chu kỳ với độ dài $\lambda_1$ và $\lambda_2$, và kết hợp chúng bằng cách đặt $Z_n = (X_n + Y_n) \bmod m$. Chứng minh rằng nếu $\lambda_1$ và $\lambda_2$ nguyên tố cùng nhau, thì dãy $\langle Z_n \rangle$ có chu kỳ với độ dài $\lambda_1\lambda_2$.

**14.** $[M24]$ Cho $X_n$, $Y_n$, $Z_n$, $\lambda_1$, $\lambda_2$ như trong bài tập liền trước. Giả sử rằng phân tích ra thừa số nguyên tố của $\lambda_1$ là $2^{e_2}3^{e_3}5^{e_5}\dots$, và tương tự giả sử rằng $\lambda_2 = 2^{f_2}3^{f_3}5^{f_5}\dots\,$. Đặt $g_p = (\max(e_p, f_p)$ nếu $e_p \ne f_p$, ngược lại bằng $0)$, và đặt $\lambda_0 = 2^{g_2}3^{g_3}5^{g_5}\dots\,$. Chứng minh rằng độ dài chu kỳ $\lambda'$ của dãy $\langle Z_n \rangle$ là bội của $\lambda_0$, và là ước của $\lambda = \operatorname{lcm}(\lambda_1, \lambda_2)$. Nói riêng, $\lambda' = \lambda$ nếu $(e_p \ne f_p$ hoặc $e_p = f_p = 0)$ với mỗi số nguyên tố $p$.

**15.** $[M27]$ Giả sử dãy $\langle X_n \rangle$ trong Thuật toán M có độ dài chu kỳ $\lambda_1$, và giả sử rằng tất cả các phần tử trong chu kỳ của nó đều đôi một phân biệt. Đặt $q_n = \min\{r \mid r > 0\text{ và }\lfloor kY_{n-r}/m \rfloor = \lfloor kY_n/m \rfloor\}$. Giả sử rằng $q_n < \frac{1}{2}\lambda_1$ với mọi $n \ge n_0$, và dãy $\langle q_n \rangle$ có độ dài chu kỳ $\lambda_2$. Gọi $\lambda$ là bội chung nhỏ nhất của $\lambda_1$ và $\lambda_2$. Chứng minh rằng dãy đầu ra $\langle Z_n \rangle$ được tạo bởi Thuật toán M có chu kỳ với độ dài $\lambda$.

**► 16.** $[M28]$ Giả sử $\mathtt{CONTENTS(A)}$ trong phương pháp (10) là $(a_1 a_2 \dots a_k)_2$ theo ký hiệu nhị phân. Chứng minh rằng dãy các bit bậc thấp được sinh ra $X_0, X_1, \dots$ thỏa mãn hệ thức

$$
X_n = (a_1 X_{n-1} + a_2 X_{n-2} + \dots + a_k X_{n-k}) \bmod 2.
$$

[Hệ thức này có thể được xem là một cách khác để định nghĩa dãy, mặc dù mối liên hệ giữa hệ thức này và đoạn mã hiệu quả (10) thoạt nhìn không hề hiển nhiên!]

**17.** $[M33]$ (M. H. Martin, 1934.) Cho $m$ và $k$ là các số nguyên dương, và đặt $X_1 = X_2 = \dots = X_k = 0$. Với mọi $n > 0$, đặt $X_{n+k}$ bằng giá trị không âm lớn nhất $y < m$ sao cho bộ $k$ phần tử $(X_{n+1}, \dots, X_{n+k-1}, y)$ chưa từng xuất hiện trước đó trong dãy; nói cách khác, $(X_{n+1}, \dots, X_{n+k-1}, y)$ phải khác $(X_{r+1}, \dots, X_{r+k})$ với mọi $0 \le r < n$. Bằng cách này, mỗi bộ $k$ phần tử khả dĩ sẽ xuất hiện tối đa một lần trong dãy. Cuối cùng quá trình sẽ dừng lại, khi chúng ta đi tới một giá trị của $n$ sao cho $(X_{n+1}, \dots, X_{n+k-1}, y)$ đã xuất hiện trong dãy với mọi số không âm $y < m$. Ví dụ, nếu $m = k = 3$ thì dãy là $00022212202112102012001110100$, và quá trình dừng lại tại điểm này. (a) Chứng minh rằng khi dãy dừng lại, ta có $X_{n+1} = \dots = X_{n+k-1} = 0$. (b) Chứng minh rằng *mọi* bộ $k$ phần tử $(a_1, a_2, \dots, a_k)$ gồm các phần tử với $0 \le a_j < m$ đều xuất hiện trong dãy; do đó dãy dừng lại khi $n = m^k$. [*Gợi ý:* Chứng minh rằng bộ $k$ phần tử $(a_1, \dots, a_s, 0, \dots, 0)$ xuất hiện, khi $a_s \ne 0$, bằng quy nạp theo $s$.] Lưu ý rằng nếu bây giờ chúng ta định nghĩa $f(X_n, \dots, X_{n+k-1}) = X_{n+k}$ với $1 \le n \le m^k$, và đặt $X_{m^k+k} = 0$, ta sẽ thu được một hàm có chu kỳ cực đại khả dĩ.

**18.** $[M22]$ Cho $\langle X_n \rangle$ là dãy các bit được sinh bởi phương pháp (10), với $k = 35$ và $\mathtt{CONTENTS(A)} = (00000000000000000000000000000000101)_2$. Gọi $U_n$ là phân số nhị phân $(.X_{nk} X_{nk+1} \dots X_{nk+k-1})_2$; hãy chỉ ra rằng dãy $\langle U_n \rangle$ này thất bại trước phép kiểm định nối tiếp trên các cặp (*serial test on pairs*, Mục 3.3.2B) khi $d = 8$.

<!-- [Vol. 2 | Book Page 39 | PDF Page 51] -->

**19.** $[M41]$ Với mỗi số nguyên tố $p$ được cho trong cột đầu tiên của Bảng 2 trong Mục 4.5.4, hãy tìm các hằng số phù hợp $a_1$ và $a_2$ như gợi ý trong văn bản chính, sao cho độ dài chu kỳ của (8), khi $k = 2$, là $p^2 - 1$. (Xem Phương trình 3.3.4–(39) để biết một ví dụ.)

**20.** $[M40]$ Hãy tính các hằng số phù hợp để sử dụng làm $\mathtt{CONTENTS(A)}$ trong phương pháp (10), có số lượng chữ số không xấp xỉ bằng số lượng chữ số một, với $2 \le k \le 64$.

**21.** $[M35]$ (D. Rees.) Văn bản chính giải thích cách tìm các hàm $f$ sao cho dãy (11) có độ dài chu kỳ $m^k - 1$, miễn là $m$ là số nguyên tố và $X_0, \dots, X_{k-1}$ không đồng thời bằng không. Hãy chỉ ra rằng những hàm như vậy có thể được sửa đổi để thu được các dãy thuộc dạng (11) với độ dài chu kỳ $m^k$, cho *mọi* số nguyên $m$. [*Gợi ý:* Xét Bổ đề 3.2.1.2Q, thủ thuật của bài tập 7, và những dãy như $\langle pX_{2n} + X_{2n+1} \rangle$.]

**► 22.** $[M24]$ Văn bản chính giới hạn việc thảo luận các dãy tuyến tính mở rộng (8) trong trường hợp $m$ là số nguyên tố. Hãy chứng minh rằng những chu kỳ tương đối dài cũng có thể thu được khi $m$ là số "không chính phương" (*squarefree*), tức là tích của các số nguyên tố phân biệt. (Khảo sát Bảng 3.2.1.1–1 cho thấy rằng $m = w \pm 1$ thường thỏa mãn giả thiết này; do đó nhiều kết quả của văn bản chính có thể được chuyển sang cho trường hợp đó, vốn thuận tiện hơn đôi chút cho việc tính toán.)

**► 23.** $[20]$ Thảo luận dãy được định nghĩa bởi $X_n = (X_{n-55} - X_{n-24}) \bmod m$ như một phương án thay thế cho (7).

**24.** $[M20]$ Cho $0 < l < k$. Chứng minh rằng dãy các bit được định nghĩa bởi hệ thức truy hồi $X_n = (X_{n-k+l} + X_{n-k}) \bmod 2$ có độ dài chu kỳ bằng $2^k - 1$ bất cứ khi nào dãy được định nghĩa bởi $Y_n = (Y_{n-l} + Y_{n-k}) \bmod 2$ có độ dài chu kỳ đó.

**25.** $[26]$ Thảo luận phương án thay thế cho Chương trình A làm thay đổi tất cả $55$ mục của bảng $Y$ cứ mỗi lần thứ $55$ khi một số ngẫu nhiên được yêu cầu.

**26.** $[M48]$ (J. F. Reiser.) Cho $p$ là số nguyên tố và $k$ là một số nguyên dương. Cho trước các số nguyên $a_1, \dots, a_k$ và $x_1, \dots, x_k$, gọi $\lambda_\alpha$ là chu kỳ của dãy $\langle X_n \rangle$ được sinh bởi hệ thức truy hồi

$$
X_n = x_n \bmod p^\alpha,\quad 0 \le n < k;\qquad X_n = (a_1 X_{n-1} + \dots + a_k X_{n-k}) \bmod p^\alpha,\quad n \ge k;
$$

và gọi $N_\alpha$ là số lượng các số $0$ xuất hiện trong chu kỳ (tức số lượng các chỉ số $j$ sao cho $\mu_\alpha \le j < \mu_\alpha + \lambda_\alpha$ và $X_j = 0$). Hãy chứng minh hoặc bác bỏ phỏng đoán sau đây: Tồn tại một hằng số $c$ (có thể phụ thuộc vào $p$, $k$ và $a_1, \dots, a_k$) sao cho $N_\alpha \le c p^{\alpha(k-2)/(k-1)}$ với mọi $\alpha$ và mọi $x_1, \dots, x_k$.

[*Ghi chú:* Reiser đã chứng minh rằng nếu hệ thức truy hồi có độ dài chu kỳ cực đại $\bmod p$ (nghĩa là, nếu $\lambda_1 = p^k - 1$), và nếu phỏng đoán trên đúng, thì độ lệch $k$-chiều (*$k$-dimensional discrepancy*) của $\langle X_n \rangle$ sẽ là $O(\alpha^k p^{-\alpha/(k-1)})$ khi $\alpha \to \infty$; như vậy một bộ sinh cộng tính như (7) sẽ có phân phối tốt trong không gian $55$ chiều, khi $m = 2^e$ và xét toàn bộ chu kỳ. (Xem Mục 3.3.4 để biết định nghĩa về độ lệch trong không gian $k$ chiều.) Phỏng đoán này là một điều kiện rất yếu, bởi vì nếu $\langle X_n \rangle$ nhận mỗi giá trị với tần suất xấp xỉ ngang nhau và nếu $\lambda_\alpha = p^{\alpha-1}(p^k - 1)$, thì đại lượng $N_\alpha \approx (p^k - 1)/p$ hoàn toàn không tăng lên chút nào khi $\alpha$ tăng. Reiser đã kiểm chứng phỏng đoán này cho $k = 3$. Mặt khác, ông đã chỉ ra rằng có thể tìm được những giá trị khởi đầu tệ bất thường $x_1, \dots, x_k$ (phụ thuộc vào $\alpha$) sao cho $N_{2\alpha} \ge p^\alpha$, miễn là $\lambda_\alpha = p^{\alpha-1}(p^k - 1)$ và $k \ge 3$ và $\alpha$ đủ lớn.]

**27.** $[M30]$ Giả sử Thuật toán B đang được áp dụng cho một dãy $\langle X_n \rangle$ có độ dài chu kỳ là $\lambda$, trong đó $\lambda \gg k$. Hãy chỉ ra rằng với $k$ cố định và mọi $\lambda$ đủ lớn, đầu ra của dãy cuối cùng sẽ tuần hoàn với cùng độ dài chu kỳ $\lambda$, trừ phi ngay từ đầu $\langle X_n \rangle$ đã không ngẫu nhiên cho lắm. [*Gợi ý:* Tìm một mẫu các giá trị liên tiếp của $\lfloor kX_n/m \rfloor$ làm cho Thuật toán B "đồng bộ hóa" hành vi tiếp theo của nó.]

<!-- [Vol. 2 | Book Page 40 | PDF Page 52] -->

**28.** $[40]$ (A. G. Waterman.) Hãy thử nghiệm với các dãy đồng dư tuyến tính có $m$ là bình phương hoặc lập phương của kích thước từ máy tính, trong khi $a$ và $c$ là các số có độ chính xác đơn.

**► 29.** $[40]$ Tìm một cách tốt để tính hàm $f(x_1, \dots, x_k)$ được xác định bởi dãy của Martin trong bài tập 17, khi chỉ biết bộ $k$ phần tử $(x_1, \dots, x_k)$.

**30.** $[M37]$ (R. P. Brent.) Cho $f(x) = x^k - a_1 x^{k-1} - \dots - a_k$ là một đa thức nguyên thủy theo mô-đun $2$, và giả sử rằng $X_0, \dots, X_{k-1}$ là các số nguyên không đồng thời chẵn.
- **a)** Chứng minh rằng chu kỳ của hệ thức truy hồi $X_n = (a_1 X_{n-1} + \dots + a_k X_{n-k}) \bmod 2^e$ bằng $2^{e-1}(2^k - 1)$ với mọi $e \ge 1$ khi và chỉ khi $f(x)^2 + f(-x)^2 \not\equiv 2f(x^2)$ và $f(x)^2 + f(-x)^2 \not\equiv 2(-1)^k f(-x^2) \pmod 8$. [*Gợi ý:* Ta có $x^{2^k} \equiv -x \pmod{4\text{ và }f(x)}$ khi và chỉ khi $f(x)^2 + f(-x)^2 \equiv 2f(x^2) \pmod 8$.]
- **b)** Chứng minh rằng điều kiện này luôn đúng khi đa thức $f(x) = x^k \pm x^l \pm 1$ nguyên thủy theo mô-đun $2$ và $k > 2$.

**31.** $[M30]$ (G. Marsaglia.) Độ dài chu kỳ của dãy (7$'$) khi $m = 2^e \ge 8$ là bao nhiêu? Giả sử rằng $X_0, \dots, X_{54}$ không đồng thời $\equiv \pm 1 \pmod 8$.

**32.** $[M21]$ Các phần tử của hai dãy con $\langle X_{2n} \rangle$ và $\langle X_{3n} \rangle$ thỏa mãn những hệ thức truy hồi nào, khi $X_n = (X_{n-24} + X_{n-55}) \bmod m$?

**► 33.** $[M23]$ (a) Đặt $g_n(z) = X_{n+30} + X_{n+29}z + \dots + X_n z^{30} + X_{n+54}z^{31} + \dots + X_{n+31}z^{54}$, trong đó các $X$ thỏa mãn hệ thức truy hồi Fibonacci có trễ (7). Hãy tìm một hệ thức đơn giản giữa $g_n(z)$ và $g_{n+t}(z)$. (b) Biểu diễn $X_{500}$ theo $X_0, \dots, X_{54}$.

**34.** $[M25]$ Chứng minh rằng dãy đồng dư nghịch đảo (12) có chu kỳ $p + 1$ khi và chỉ khi đa thức $f(x) = x^2 - cx - a$ có hai tính chất sau đây: (i) $x^{p+1} \bmod f(x)$ là một hằng số khác không, khi được tính bằng số học đa thức theo mô-đun $p$; (ii) $x^{(p+1)/q} \bmod f(x)$ có bậc bằng $1$ với mọi số nguyên tố $q$ là ước của $p + 1$. [*Gợi ý:* Xét các lũy thừa của ma trận $\bigl(\begin{smallmatrix} 0 & 1 \\ a & c \end{smallmatrix}\bigr)$.]

**35.** $[HM35]$ Có bao nhiêu cặp $(a, c)$ thỏa mãn các điều kiện của bài tập 34?

**36.** $[M25]$ Chứng minh rằng dãy đồng dư nghịch đảo $X_{n+1} = (aX_n^{-1} + c) \bmod 2^e$, $X_0 = 1$, $e \ge 3$, có độ dài chu kỳ $2^{e-1}$ bất cứ khi nào $a \bmod 4 = 1$ và $c \bmod 4 = 2$.

**► 37.** $[HM32]$ Cho $p$ là số nguyên tố và giả sử rằng $X_{n+1} = (aX_n^{-1} + c) \bmod p$ xác định một dãy đồng dư nghịch đảo có chu kỳ $p + 1$. Đồng thời cho $0 \le b_1 < \dots < b_d \le p$, và xét tập hợp

$$
V = \{(X_{n+b_1}, X_{n+b_2}, \dots, X_{n+b_d}) \mid 0 \le n \le p\text{ và }X_{n+b_j} \ne \infty\text{ với }1 \le j \le d\}.
$$

Tập hợp này chứa $p + 1 - d$ vectơ, mà bất kỳ $d$ vectơ nào trong đó đều nằm trên một siêu phẳng $(d - 1)$-chiều nào đó $H = \{(v_1, \dots, v_d) \mid r_1 v_1 + \dots + r_d v_d \equiv r_0 \pmod p\}$, trong đó $(r_1, \dots, r_d) \not\equiv (0, \dots, 0)$. Hãy chứng minh rằng không có $d + 1$ vectơ nào của $V$ cùng nằm trên một siêu phẳng.
