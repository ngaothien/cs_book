<!-- [Vol. 3 | Book Page 180 | PDF Page 191] -->

## 5.3. SẮP XẾP TỐI ƯU (OPTIMUM SORTING)

GIỜ ĐÂY KHI CHÚNG TA đã phân tích rất nhiều phương pháp sắp xếp nội bộ, đã đến lúc chuyển sang một câu hỏi rộng hơn: *Đâu là cách tốt nhất có thể để sắp xếp?* Liệu ta có thể đặt ra các giới hạn cho tốc độ sắp xếp tối đa có thể đạt được, bất kể người lập trình có thông minh đến mức nào hay không?

Tất nhiên *không có* cách tốt nhất có thể nào để sắp xếp; ta phải định nghĩa chính xác thế nào là "tốt nhất", và cũng chẳng có cách tốt nhất có thể nào để định nghĩa "tốt nhất". Chúng ta đã thảo luận những câu hỏi tương tự về tính tối ưu lý thuyết của các thuật toán trong các Mục 4.3.3, 4.6.3, và 4.6.4, nơi phép nhân độ chính xác cao và việc tính giá trị đa thức được xem xét. Trong mỗi trường hợp, cần phải xây dựng một định nghĩa khá đơn giản về một thuật toán "tốt nhất có thể", nhằm tạo đủ cấu trúc cho bài toán để có thể giải quyết được. Và trong mỗi trường hợp, chúng ta đều vấp phải những bài toán thú vị khó đến mức chúng vẫn chưa được giải quyết hoàn toàn. Tình huống tương tự cũng diễn ra đối với việc sắp xếp; một số khám phá rất thú vị đã được thực hiện, nhưng nhiều câu hỏi hấp dẫn vẫn còn bỏ ngỏ.

Các nghiên cứu về độ phức tạp bản chất của việc sắp xếp thường hướng tới việc tối thiểu hóa số lần ta thực hiện các phép so sánh giữa các khóa trong khi sắp xếp $n$ phần tử, hoặc trộn $m$ phần tử với $n$ phần tử, hoặc chọn phần tử lớn thứ $t$ từ một tập hợp không có thứ tự gồm $n$ phần tử. Các Mục 5.3.1, 5.3.2, và 5.3.3 thảo luận những câu hỏi này một cách tổng quát, và Mục 5.3.4 giải quyết các vấn đề tương tự dưới một ràng buộc thú vị là khuôn mẫu của các phép so sánh về cơ bản phải được cố định trước. Một số loại câu hỏi lý thuyết thú vị khác liên quan đến sắp xếp tối ưu xuất hiện trong phần bài tập của Mục 5.3.4, và trong phần thảo luận về sắp xếp ngoài (các Mục 5.4.4, 5.4.8, và 5.4.9).

> *Ngay khi Máy Phân tích (Analytical Engine) tồn tại,*
> *nó tất yếu sẽ định hướng tiến trình tương lai của khoa học.*
> *Bất cứ khi nào một kết quả nào đó được tìm kiếm nhờ sự trợ giúp của nó,*
> *câu hỏi sau đây sẽ nảy sinh —*
> *Bằng tiến trình tính toán nào mà những*
> *kết quả này có thể được cỗ máy tìm ra*
> *trong khoảng thời gian ngắn nhất?*
>
> — CHARLES BABBAGE (1864)

### 5.3.1. Sắp xếp với số phép so sánh tối thiểu (Minimum-Comparison Sorting)

Số phép so sánh khóa tối thiểu cần thiết để sắp xếp $n$ phần tử hiển nhiên là *bằng không*, bởi vì ta đã thấy các phương pháp cơ số hoàn toàn không thực hiện phép so sánh nào cả. Trên thực tế, ta có thể viết các chương trình $\text{MIX}$ có khả năng sắp xếp dù chúng không hề chứa một lệnh nhảy có điều kiện nào! (Xem bài tập 5–8 ở đầu chương này.) Ta cũng đã thấy một số phương pháp sắp xếp về cơ bản dựa trên việc so sánh các khóa, nhưng thời gian chạy của chúng trong thực tế lại bị chi phối bởi các yếu tố khác như di chuyển dữ liệu, các thao tác quản lý sổ sách, v.v.

Do đó, rõ ràng việc đếm số phép so sánh không phải là cách duy nhất để đo lường mức độ hiệu quả của một phương pháp sắp xếp. Nhưng dù sao thì việc xem xét kỹ lưỡng số lượng phép so sánh cũng rất thú vị, bởi vì một nghiên cứu lý thuyết về chủ đề này mang lại cho chúng ta rất

<!-- [Vol. 3 | Book Page 181 | PDF Page 192] -->

![Hình 34. Một cây so sánh để sắp xếp ba phần tử.](../../assets/vol3/fig_05_34_comparison_tree_3.png)

**Hình 34.** Một cây so sánh để sắp xếp ba phần tử.

nhiều hiểu biết sâu sắc hữu ích về bản chất của các quá trình sắp xếp, đồng thời nó cũng giúp chúng ta mài sắc trí tuệ cho những bài toán đời thường hơn mà ta phải đối mặt vào những lúc khác.

Để loại trừ các phương pháp sắp xếp theo cơ số vốn không thực hiện phép so sánh nào, chúng ta sẽ giới hạn thảo luận của mình trong phạm vi các kỹ thuật sắp xếp chỉ dựa thuần túy trên một quan hệ thứ tự tuyến tính trừu tượng "$<$" giữa các khóa, như đã thảo luận ở đầu chương này. Để đơn giản, ta cũng sẽ giới hạn thảo luận trong trường hợp các khóa *phân biệt*, sao cho chỉ có hai kết quả khả dĩ cho bất kỳ phép so sánh nào giữa $K_i$ với $K_j$: hoặc $K_i < K_j$ hoặc $K_i > K_j$. (Về việc mở rộng lý thuyết sang trường hợp tổng quát nơi cho phép các khóa bằng nhau, xem các bài tập từ 3 đến 12. Về các cận cho thời gian chạy trong trường hợp xấu nhất cần thiết để sắp xếp các số nguyên mà không bị giới hạn vào các phương pháp dựa trên so sánh, xem Fredman và Willard, *J. Computer and Syst. Sci.* **47** (1993), 424–436; Ben-Amram và Galil, *J. Comp. Syst. Sci.* **54** (1997), 345–370; Thorup, *SODA* **9** (1998), 550–555.)

Bài toán sắp xếp bằng các phép so sánh cũng có thể được diễn đạt theo những cách tương đương khác. Cho một tập hợp gồm $n$ quả cân có trọng lượng phân biệt và một chiếc cân đĩa thăng bằng, ta có thể hỏi số lần cân ít nhất cần thiết là bao nhiêu để xếp hạng hoàn toàn các quả cân theo thứ tự độ lớn, khi mỗi đĩa của chiếc cân chỉ có thể chứa một quả cân. Hoặc theo một cách khác, cho một tập hợp gồm $n$ đấu thủ trong một giải đấu, ta có thể hỏi số trận đấu ít nhất đủ để xếp hạng tất cả các thí sinh là bao nhiêu, giả sử rằng thực lực của các đấu thủ có thể được sắp thứ tự tuyến tính (không có kết quả hòa).

Tất cả các phương pháp sắp xếp $n$ phần tử thỏa mãn các ràng buộc ở trên đều có thể được biểu diễn dưới dạng một cấu trúc cây nhị phân mở rộng như minh họa trong Hình 34. Mỗi *nút trong* (được vẽ bằng hình tròn) chứa hai chỉ số "$i:j$" biểu thị một phép so sánh giữa $K_i$ và $K_j$. Cây con bên trái của nút này biểu diễn các phép so sánh tiếp theo sẽ được thực hiện nếu $K_i < K_j$, và cây con bên phải biểu diễn các hành động sẽ được thực hiện khi $K_i > K_j$. Mỗi *nút ngoài* của cây (được vẽ bằng hình hộp chữ nhật) chứa một hoán vị $a_1 a_2 \dots a_n$ của $\{1, 2, \dots, n\}$, biểu thị sự kiện là thứ tự

$$K_{a_1} < K_{a_2} < \dots < K_{a_n}$$

đã được xác lập. (Nếu ta nhìn vào đường đi từ gốc tới nút ngoài này, mỗi quan hệ trong số $n - 1$ quan hệ $K_{a_i} < K_{a_{i+1}}$ với $1 \le i < n$ sẽ là kết quả của một phép so sánh $a_i:a_{i+1}$ hoặc $a_{i+1}:a_i$ nào đó trên đường đi này.)

<!-- [Vol. 3 | Book Page 182 | PDF Page 193] -->

![Hình 35. Ví dụ về một phép so sánh dư thừa.](../../assets/vol3/fig_05_35_redundant_comparison.png)

**Hình 35.** Ví dụ về một phép so sánh dư thừa.

Như vậy Hình 34 biểu diễn một phương pháp sắp xếp đầu tiên so sánh $K_1$ với $K_2$; nếu $K_1 > K_2$, nó tiếp tục (qua cây con bên phải) so sánh $K_2$ với $K_3$, rồi sau đó nếu $K_2 < K_3$ nó so sánh $K_1$ với $K_3$; cuối cùng nếu $K_1 > K_3$ nó biết rằng $K_2 < K_3 < K_1$. Một thuật toán sắp xếp thực tế thường sẽ di chuyển cả các khóa quanh quẩn trong tệp, nhưng ở đây ta chỉ quan tâm đến các phép so sánh, nên ta bỏ qua mọi sự di chuyển dữ liệu. Một phép so sánh giữa $K_i$ với $K_j$ trong cây này luôn có nghĩa là các khóa *ban đầu* $K_i$ và $K_j$, chứ không phải các khóa hiện có thể đang chiếm giữ vị trí thứ $i$ và thứ $j$ của tệp sau khi các bản ghi đã bị xáo trộn.

Ta có thể thực hiện các phép so sánh dư thừa; ví dụ, trong Hình 35 không có lý do gì để so sánh $3:1$, vì $K_1 < K_2$ và $K_2 < K_3$ đã hàm ý rằng $K_1 < K_3$. Không có hoán vị nào có thể tương ứng với cây con bên trái của nút $3:1$ trong Hình 35; do đó phần đó của thuật toán sẽ không bao giờ được thực hiện! Vì ta đang quan tâm đến việc tối thiểu hóa số phép so sánh, ta có thể giả sử rằng không có phép so sánh dư thừa nào được thực hiện. Do đó ta có một cấu trúc cây nhị phân mở rộng mà trong đó mọi nút ngoài đều tương ứng với một hoán vị. Tất cả các hoán vị của các khóa đầu vào đều có thể xảy ra, và mỗi hoán vị xác định một đường đi duy nhất từ gốc tới một nút ngoài; suy ra rằng *có đúng $n!$ nút ngoài trong một cây so sánh sắp xếp $n$ phần tử mà không có phép so sánh dư thừa nào.*

**Trường hợp xấu nhất tốt nhất (The best worst case).** Bài toán đầu tiên nảy sinh một cách tự nhiên là tìm các cây so sánh tối thiểu hóa số phép so sánh *tối đa* được thực hiện. (Sau đó chúng ta sẽ xét số phép so sánh *trung bình*.)

Gọi $S(n)$ là số phép so sánh tối thiểu đủ để sắp xếp $n$ phần tử. Nếu tất cả các nút trong của một cây so sánh đều nằm ở các mức $< k$, thì hiển nhiên có thể có nhiều nhất $2^k$ nút ngoài trong cây. Do đó, đặt $k = S(n)$, ta có

$$n! \le 2^{S(n)}.$$

Vì $S(n)$ là một số nguyên, ta có thể viết lại công thức này để thu được cận dưới

$$S(n) \ge \lceil \lg n! \rceil. \tag{1}$$

Công thức xấp xỉ Stirling cho ta biết rằng

$$\lceil \lg n! \rceil = n \lg n - n / \ln 2 + \tfrac{1}{2} \lg n + O(1), \tag{2}$$

do đó cần xấp xỉ khoảng $n \lg n$ phép so sánh.

<!-- [Vol. 3 | Book Page 183 | PDF Page 194] -->

Hệ thức $(1)$ thường được gọi là *cận dưới lý thuyết thông tin* (information-theoretic lower bound), bởi vì những người am hiểu lý thuyết thông tin sẽ nói rằng có $\lg n!$ "bit thông tin" được thu thập trong một quá trình sắp xếp; mỗi phép so sánh mang lại nhiều nhất một bit thông tin. Những cây như Hình 34 cũng từng được gọi là "bảng câu hỏi" (questionnaires); các tính chất toán học của chúng lần đầu tiên được khám phá một cách có hệ thống trong cuốn sách *Théorie des Questionnaires* của Claude Picard (Paris: Gauthier-Villars, 1965).

Trong tất cả các phương pháp sắp xếp mà ta đã gặp, ba phương pháp đòi hỏi ít phép so sánh nhất là chèn nhị phân (xem Mục 5.2.1), chọn bằng cây (xem Mục 5.2.3), và trộn hai đường trực tiếp (xem Thuật toán 5.2.4L). Số phép so sánh tối đa đối với chèn nhị phân dễ dàng thấy là bằng

$$B(n) = \sum_{k=1}^{n} \lceil \lg k \rceil = n \lceil \lg n \rceil - 2^{\lceil \lg n \rceil} + 1, \tag{3}$$

theo bài tập 1.2.4–42, và số phép so sánh tối đa trong trộn hai đường được cho trong bài tập 5.2.4–14. Chúng ta sẽ thấy trong Mục 5.3.3 rằng chọn bằng cây có cùng cận cho số phép so sánh của nó giống như chèn nhị phân hoặc trộn hai đường, tùy thuộc vào cách cây được thiết lập. Trong cả ba trường hợp, ta đều đạt được giá trị tiệm cận là $n \lg n$; kết hợp các cận dưới và cận trên này cho $S(n)$ chứng minh rằng

$$\lim_{n\to\infty} \frac{S(n)}{n \lg n} = 1. \tag{4}$$

Như vậy ta đã có một công thức xấp xỉ cho $S(n)$, nhưng ta mong muốn thu được thông tin chính xác hơn nữa. Bảng dưới đây đưa ra các giá trị chính xác của cận dưới và cận trên vừa thảo luận ở trên, đối với các giá trị $n$ nhỏ:

$$\begin{array}{r@{\;=\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r}
n & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 \\
\lceil \ln n! \rceil & 0 & 1 & 3 & 5 & 7 & 10 & 13 & 16 & 19 & 22 & 26 & 29 & 33 & 37 & 41 & 45 & 49 \\
B(n) & 0 & 1 & 3 & 5 & 8 & 11 & 14 & 17 & 21 & 25 & 29 & 33 & 37 & 41 & 45 & 49 & 54 \\
L(n) & 0 & 1 & 3 & 5 & 9 & 11 & 14 & 17 & 25 & 27 & 30 & 33 & 38 & 41 & 45 & 49 & 65
\end{array}$$

*(Lưu ý: $\lceil \ln n! \rceil$ trong bảng trên là ký hiệu viết thay cho $\lceil \lg n! \rceil$.)*

Ở đây $B(n)$ và $L(n)$ lần lượt chỉ chèn nhị phân và trộn danh sách hai đường. Có thể chứng minh rằng $B(n) \le L(n)$ với mọi $n$ (xem bài tập 2).

Từ bảng trên, ta có thể thấy rằng $S(4) = 5$, nhưng $S(5)$ có thể là $7$ hoặc $8$. Điều này đưa chúng ta quay trở lại một bài toán đã nêu ở đầu Mục 5.2: Đâu là cách tốt nhất để sắp xếp năm phần tử? Liệu năm phần tử có thể được sắp xếp chỉ bằng bảy phép so sánh hay không?

Câu trả lời là có, nhưng một thủ tục bảy bước không phải là điều dễ dàng khám phá ra. Ta bắt đầu giống như thể đang sắp xếp bốn phần tử bằng cách trộn, đầu tiên so sánh $K_1:K_2$, sau đó $K_3:K_4$, rồi đến các phần tử lớn hơn của các cặp này. Việc này tạo ra một cấu hình có thể được biểu diễn bằng sơ đồ như sau

![Sơ đồ tập có thứ tự một phần ở Phương trình (5)](../../assets/vol3/eq_05_3_1_05_poset.png)

$$\tag{5}$$

<!-- [Vol. 3 | Book Page 184 | PDF Page 195] -->

chỉ ra rằng $a < b < d$ và $c < d$. (Rất thuận tiện để biểu diễn các quan hệ thứ tự đã biết giữa các phần tử bằng cách vẽ các đồ thị có hướng như thế này, trong đó $x$ được biết là nhỏ hơn $y$ khi và chỉ khi có một đường đi từ $x$ tới $y$ trong đồ thị.) Tại thời điểm này, ta chèn phần tử thứ năm $K_5 = e$ vào vị trí thích hợp của nó trong $\{a, b, d\}$; chỉ cần hai phép so sánh, vì ta có thể so sánh nó trước tiên với $b$ và sau đó với $a$ hoặc $d$. Việc này để lại một trong bốn khả năng,

![Các sơ đồ tập có thứ tự một phần ở Phương trình (6)](../../assets/vol3/eq_05_3_1_06_posets.png)

$$\tag{6}$$

và trong mỗi trường hợp ta có thể chèn $c$ vào giữa các phần tử còn lại nhỏ hơn $d$ bằng hai phép so sánh nữa. Phương pháp sắp xếp năm phần tử này được tìm ra lần đầu tiên bởi H. B. Demuth [Luận án Tiến sĩ, Stanford University (1956), 41–43].

**Trộn-chèn (Merge insertion).** Một sự tổng quát hóa đẹp đẽ của phương pháp trên đã được khám phá bởi Lester Ford, Jr. và Selmer Johnson. Vì nó bao hàm một số khía cạnh của phép trộn và một số khía cạnh của phép chèn, ta sẽ gọi nó là *trộn-chèn* (merge insertion). Ví dụ, hãy xét bài toán sắp xếp 21 phần tử. Ta bắt đầu bằng cách so sánh mười cặp $K_1:K_2, K_3:K_4, \dots, K_{19}:K_{20}$; sau đó ta sắp xếp mười phần tử lớn hơn của các cặp đó, bằng phương pháp trộn-chèn. Kết quả là ta thu được cấu hình

![Sơ đồ tập có thứ tự một phần ở Phương trình (7)](../../assets/vol3/eq_05_3_1_07_poset_21.png)

$$\tag{7}$$

tương tự như $(5)$. Bước tiếp theo là chèn $b_3$ vào trong $\{b_1, a_1, a_2\}$, rồi chèn $b_2$ vào giữa các phần tử khác nhỏ hơn $a_2$; ta đi đến cấu hình

![Sơ đồ tập có thứ tự một phần ở Phương trình (8)](../../assets/vol3/eq_05_3_1_08_poset_step1.png)

$$\tag{8}$$

Hãy gọi các phần tử ở dòng trên là *chuỗi chính* (main chain). Ta có thể chèn $b_5$ vào vị trí thích hợp của nó trong chuỗi chính bằng ba phép so sánh (đầu tiên so sánh nó với $c_4$, sau đó với $c_2$ hoặc $c_6$, v.v.); tiếp theo $b_4$ có thể được đưa vào chuỗi chính trong ba bước nữa, dẫn đến

![Sơ đồ tập có thứ tự một phần ở Phương trình (9)](../../assets/vol3/eq_05_3_1_09_poset_step2.png)

$$\tag{9}$$

Bước tiếp theo mang tính quyết định; đã rõ cần phải làm gì chưa? Ta chèn $b_{11}$ (*chứ không phải* $b_7$) vào chuỗi chính, chỉ sử dụng bốn phép so sánh. Sau đó $b_{10}, b_9, b_8, b_7, b_6$ (theo đúng thứ tự này) cũng có thể được chèn vào các vị trí thích hợp của chúng trong chuỗi chính, mỗi phần tử sử dụng nhiều nhất bốn phép so sánh.

Đếm cẩn thận các phép so sánh liên quan ở đây cho thấy 21 phần tử đã được sắp xếp trong nhiều nhất là $10 + S(10) + 2 + 2 + 3 + 3 + 4 + 4 + 4 + 4 + 4 + 4 = 66$

<!-- [Vol. 3 | Book Page 185 | PDF Page 196] -->

bước. Vì

$$2^{65} < 21! < 2^{66},$$

ta cũng biết rằng trong mọi trường hợp không thể có ít hơn 66 bước; do đó

$$S(21) = 66. \tag{10}$$

(Chèn nhị phân sẽ đòi hỏi tới 74 phép so sánh.)

Tổng quát, phương pháp trộn-chèn tiến hành như sau đối với $n$ phần tử:

- **i)** Thực hiện so sánh từng đôi trên $\lfloor n/2 \rfloor$ cặp phần tử rời nhau. (Nếu $n$ lẻ, để dư ra một phần tử.)
- **ii)** Sắp xếp $\lfloor n/2 \rfloor$ số lớn hơn tìm được ở bước (i) bằng phương pháp trộn-chèn.
- **iii)** Đặt tên cho các phần tử là $a_1, a_2, \dots, a_{\lfloor n/2 \rfloor}$, $b_1, b_2, \dots, b_{\lceil n/2 \rceil}$ như trong $(7)$, trong đó $a_1 \le a_2 \le \dots \le a_{\lfloor n/2 \rfloor}$ và $b_i \le a_i$ với $1 \le i \le \lfloor n/2 \rfloor$; gọi $b_1$ và các phần tử $a$ là "chuỗi chính". Chèn các phần tử $b$ còn lại vào chuỗi chính, sử dụng chèn nhị phân, theo thứ tự dưới đây, bỏ qua tất cả các $b_j$ có $j > \lceil n/2 \rceil$:

$$b_3, b_2;\; b_5, b_4;\; b_{11}, b_{10}, \dots, b_6;\; \dots;\; b_{t_k}, b_{t_k - 1}, \dots, b_{t_{k-1} + 1};\; \dots. \tag{11}$$

Ta muốn định nghĩa dãy $(t_1, t_2, t_3, t_4, \dots) = (1, 3, 5, 11, \dots)$, xuất hiện trong $(11)$, theo cách sao cho mỗi phần tử trong $b_{t_k}, b_{t_k - 1}, \dots, b_{t_{k-1} + 1}$ đều có thể được chèn vào chuỗi chính với nhiều nhất $k$ phép so sánh. Tổng quát hóa $(7)$, $(8)$, và $(9)$, ta thu được sơ đồ

![Sơ đồ tập có thứ tự một phần tổng quát của trộn-chèn](../../assets/vol3/fig_05_3_1_p185_general_poset.png)

trong đó chuỗi chính tính đến và bao gồm cả $a_{t_k - 1}$ chứa $2t_{k-1} + (t_k - t_{k-1} - 1)$ phần tử. Con số này phải nhỏ hơn $2^k$; lựa chọn tốt nhất của chúng ta là đặt nó bằng $2^k - 1$, sao cho

$$t_{k-1} + t_k = 2^k. \tag{12}$$

Vì $t_1 = 1$, ta có thể đặt $t_0 = 1$ cho thuận tiện, và ta tìm được

$$\begin{aligned}
t_k = 2^k - t_{k-1} = 2^k - 2^{k-1} + t_{k-2} = \dots &= 2^k - 2^{k-1} + \dots + (-1)^k 2^0 \\
&= \bigl(2^{k+1} + (-1)^k\bigr)/3
\end{aligned} \tag{13}$$

bằng cách tính tổng một cấp số nhân. (Thật kỳ lạ, chính dãy số này cũng đã xuất hiện trong nghiên cứu của chúng ta về một thuật toán tính ước số chung lớn nhất của hai số nguyên; xem bài tập 4.5.2–36.)

Gọi $F(n)$ là số phép so sánh cần thiết để sắp xếp $n$ phần tử bằng phương pháp trộn-chèn. Rõ ràng

$$F(n) = \lfloor n/2 \rfloor + F(\lfloor n/2 \rfloor) + G(\lceil n/2 \rceil), \tag{14}$$

trong đó $G$ biểu diễn khối lượng công việc liên quan ở bước (iii). Nếu $t_{k-1} \le m \le t_k$, ta có

$$G(m) = \sum_{j=1}^{k-1} j(t_j - t_{j-1}) + k(m - t_{k-1}) = km - (t_0 + t_1 + \dots + t_{k-1}), \tag{15}$$

<!-- [Vol. 3 | Book Page 186 | PDF Page 197] -->

bằng cách lấy tổng từng phần. Hãy đặt

$$w_k = t_0 + t_1 + \dots + t_{k-1} = \lfloor 2^{k+1}/3 \rfloor, \tag{16}$$

sao cho $(w_0, w_1, w_2, w_3, w_4, \dots) = (0, 1, 2, 5, 10, 21, \dots)$. Bài tập 13 chỉ ra rằng

$$F(n) - F(n - 1) = k \qquad \text{khi và chỉ khi} \qquad w_k < n \le w_{k+1}, \tag{17}$$

và điều kiện vế sau tương đương với

$$\frac{2^{k+1}}{3} < n \le \frac{2^{k+2}}{3},$$

hay $k + 1 < \lg 3n \le k + 2$; do đó

$$F(n) - F(n - 1) = \bigl\lceil \lg \tfrac{3}{4} n \bigr\rceil. \tag{18}$$

(Công thức này là của A. Hadian [Luận án Tiến sĩ, Univ. of Minnesota (1969), 38–42].) Suy ra rằng $F(n)$ có một biểu thức đơn giản đáng kinh ngạc,

$$F(n) = \sum_{k=1}^{n} \bigl\lceil \lg \tfrac{3}{4} k \bigr\rceil, \tag{19}$$

khá giống với công thức tương ứng $(3)$ của chèn nhị phân. Một dạng đóng cho tổng này xuất hiện trong bài tập 14.

Phương trình $(19)$ giúp ta dễ dàng lập một bảng giá trị của $F(n)$; ta có

$$\begin{array}{r@{\;=\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r}
n & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & 17 \\
\lceil \lg n! \rceil & 0 & 1 & 3 & 5 & 7 & 10 & 13 & 16 & 19 & 22 & 26 & 29 & 33 & 37 & 41 & 45 & 49 \\
F(n) & 0 & 1 & 3 & 5 & 7 & 10 & 13 & 16 & 19 & 22 & 26 & 30 & 34 & 38 & 42 & 46 & 50
\end{array}$$

$$\begin{array}{r@{\;=\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r}
n & 18 & 19 & 20 & 21 & 22 & 23 & 24 & 25 & 26 & 27 & 28 & 29 & 30 & 31 & 32 & 33 \\
\lceil \lg n! \rceil & 53 & 57 & 62 & 66 & 70 & 75 & 80 & 84 & 89 & 94 & 98 & 103 & 108 & 113 & 118 & 123 \\
F(n) & 54 & 58 & 62 & 66 & 71 & 76 & 81 & 86 & 91 & 96 & 101 & 106 & 111 & 116 & 121 & 126
\end{array}$$

Lưu ý rằng $F(n) = \lceil \lg n! \rceil$ với $1 \le n \le 11$ và với $20 \le n \le 21$, nên ta biết rằng trộn-chèn là tối ưu đối với những giá trị $n$ đó:

$$S(n) = \lceil \lg n! \rceil = F(n) \qquad \text{với } n = 1, \dots, 11, 20, \text{ và } 21. \tag{20}$$

Hugo Steinhaus đã đặt ra bài toán tìm $S(n)$ trong ấn bản thứ hai của cuốn sách kinh điển *Mathematical Snapshots* của ông (Oxford University Press, 1950), 38–39. Ông đã mô tả phương pháp chèn nhị phân, vốn là cách tốt nhất có thể để sắp xếp $n$ đối tượng nếu ta bắt đầu bằng việc sắp xếp $n - 1$ đối tượng trong số chúng trước khi đối tượng thứ $n$ được xem xét; và ông đã phỏng đoán rằng chèn nhị phân sẽ là tối ưu trong trường hợp tổng quát. Vài năm sau [*Calcutta Math. Soc. Golden Jubilee Commemoration* **2** (1959), 323–327], ông báo cáo rằng hai đồng nghiệp của mình, S. Trybuła và P. Czen, "gần đây" đã bác bỏ phỏng đoán của ông, và họ đã xác định được $S(n)$ với $n \le 11$. Trybuła và Czen có thể đã độc lập khám phá ra phương pháp trộn-chèn, phương pháp được công bố ngay sau đó bởi Ford và Johnson [*AMM* **66** (1959), 387–389].

Sau khi khám phá ra phương pháp trộn-chèn, giá trị chưa biết đầu tiên của $S(n)$ là $S(12)$. Bảng 1 cho thấy $12!$ khá gần với $2^{29}$, do đó sự tồn tại của một

<!-- [Vol. 3 | Book Page 187 | PDF Page 198] -->

**Bảng 1**
GIÁ TRỊ CỦA CÁC GIAI THỪA TRONG KÝ HIỆU NHỊ PHÂN

$$\begin{aligned}
(1)_2 &= 1! \\
(10)_2 &= 2! \\
(110)_2 &= 3! \\
(11000)_2 &= 4! \\
(1111000)_2 &= 5! \\
(1011010000)_2 &= 6! \\
(1001110110000)_2 &= 7! \\
(1001110110000000)_2 &= 8! \\
(1011000100110000000)_2 &= 9! \\
(1101110101111100000000)_2 &= 10! \\
(10011000010001010100000000)_2 &= 11! \\
(11100100011001111110000000000)_2 &= 12! \\
(101110011001010001100110000000000)_2 &= 13! \\
(1010001001100001110110010100000000000)_2 &= 14! \\
(10011000001110111011101110101100000000000)_2 &= 15! \\
(100110000011101110111011101011000000000000000)_2 &= 16! \\
(1010000110111111011101110110011011000000000000000)_2 &= 17! \\
(10110101111101110110011001010011100110000000000000000)_2 &= 18! \\
(1101100000010101110010011000001101000100100000000000000000)_2 &= 19! \\
(100001110000110110011101111100100000101011010000000000000000000)_2 &= 20!
\end{aligned}$$

thủ tục sắp xếp 29 bước cho 12 phần tử là điều hơi khó xảy ra. Vì vậy một cuộc tìm kiếm vét cạn (mất khoảng 60 giờ trên máy tính Maniac II) đã được thực hiện bởi Mark Wells, người đã khám phá ra rằng $S(12) = 30$ [*Proc. IFIP Congress 65* **2** (1965), 497–498; *Elements of Combinatorial Computing* (Pergamon, 1971), 213–215]. Như vậy thủ tục trộn-chèn hóa ra cũng tối ưu cho cả $n = 12$.

**\*Phân tích sâu hơn một chút.** Để nghiên cứu $S(n)$ kỹ lưỡng hơn, chúng ta hãy nhìn gần hơn vào các sơ đồ thứ tự một phần chẳng hạn như $(5)$. Sau khi một số phép so sánh đã được thực hiện, ta có thể biểu diễn tri thức đã thu được dưới dạng một đồ thị có hướng. Đồ thị có hướng này không chứa chu trình, do tính bắc cầu của quan hệ $<$, nên ta có thể vẽ nó sao cho tất cả các cung đều đi từ trái sang phải; vì vậy rất thuận tiện để lược bỏ các mũi tên khỏi sơ đồ. Theo cách này, $(5)$ trở thành

![Sơ đồ tập có thứ tự một phần ở Phương trình (21)](../../assets/vol3/eq_05_3_1_21_poset.png)

$$\tag{21}$$

Nếu $G$ là một đồ thị có hướng như vậy, gọi $T(G)$ là số lượng hoán vị tương thích (consistent) với $G$, nghĩa là số cách gán các số nguyên $\{1, 2, \dots, n\}$ cho các đỉnh của $G$ sao cho con số trên đỉnh $x$ nhỏ hơn con số trên đỉnh $y$ bất cứ khi nào $x \to y$ trong $G$. Ví dụ, một trong các hoán vị tương thích với $(21)$ có $a = 1$, $b = 4$, $c = 2$, $d = 5$, $e = 3$. Chúng ta đã nghiên cứu $T(G)$ cho nhiều đồ thị $G$ khác nhau trong Mục 5.1.4, nơi ta nhận thấy rằng $T(G)$ chính là số cách mà $G$ có thể được sắp xếp tôpô (sorted topologically).

<!-- [Vol. 3 | Book Page 188 | PDF Page 199] -->

Nếu $G$ là một đồ thị trên $n$ phần tử có thể thu được sau $k$ phép so sánh, ta định nghĩa *hiệu suất* (efficiency) của $G$ là

$$E(G) = \frac{n!}{2^k T(G)}. \tag{22}$$

(Ý tưởng này là của Frank Hwang và Shen Lin.) Nói một cách chặt chẽ, hiệu suất không phải là một hàm của riêng đồ thị $G$, mà nó phụ thuộc vào cách ta đi đến $G$ trong quá trình sắp xếp, nhưng sẽ thuận tiện hơn nếu ta hơi xuề xòa một chút trong ngôn ngữ diễn đạt. Sau khi thực hiện thêm một phép so sánh nữa, giữa hai phần tử $i$ và $j$, ta thu được hai đồ thị $G_1$ và $G_2$, một cho trường hợp $K_i < K_j$ và một cho trường hợp $K_i > K_j$. Rõ ràng

$$T(G) = T(G_1) + T(G_2).$$

Nếu $T(G_1) \ge T(G_2)$, ta có

$$\begin{aligned}
T(G) &\le 2 T(G_1), \\[4pt]
E(G_1) = \frac{n!}{2^{k+1} T(G_1)} &= \frac{E(G) T(G)}{2 T(G_1)} \le E(G).
\end{aligned} \tag{23}$$

Do đó mỗi phép so sánh đều dẫn tới ít nhất một đồ thị có hiệu suất nhỏ hơn hoặc bằng; ta không thể cải thiện hiệu suất bằng cách thực hiện thêm các phép so sánh.

Khi $G$ hoàn toàn không có cung nào, ta có $k = 0$ và $T(G) = n!$, nên hiệu suất ban đầu bằng $1$. Ở thái cực kia, khi $G$ là đồ thị biểu diễn kết quả cuối cùng của việc sắp xếp, $G$ trông giống như một đường thẳng và $T(G) = 1$. Như vậy, chẳng hạn, nếu ta muốn tìm một thủ tục sắp xếp để sắp xếp năm phần tử trong nhiều nhất bảy bước, ta phải thu được đồ thị tuyến tính $\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet$, có hiệu suất là $5! / (2^7 \times 1) = 120 / 128 = 15/16$. Suy ra rằng tất cả các đồ thị nảy sinh trong thủ tục sắp xếp đều phải có hiệu suất $\ge \frac{15}{16}$; nếu bất kỳ đồ thị kém hiệu quả hơn nào xuất hiện, ít nhất một trong các hậu duệ của nó cũng sẽ kém hiệu quả hơn, và cuối cùng ta sẽ đi đến một đồ thị tuyến tính có hiệu suất $< \frac{15}{16}$. Tổng quát, lập luận này chứng minh rằng tất cả các đồ thị tương ứng với các nút cây của một thủ tục sắp xếp cho $n$ phần tử đều phải có hiệu suất $\ge n! / 2^l$, trong đó $l$ là số mức của cây (không tính các nút ngoài). Đây là một cách khác để chứng minh rằng $S(n) \ge \lceil \lg n! \rceil$, mặc dù lập luận này thực sự không khác nhiều so với những gì ta đã nói trước đó.

Đồ thị $(21)$ có hiệu suất bằng $1$, vì $T(G) = 15$ và vì $G$ đã thu được sau ba phép so sánh. Để xem những đỉnh nào nên được so sánh tiếp theo, ta có thể lập *ma trận so sánh* (comparison matrix)

$$C(G) = \begin{array}{c@{\;\;}c}
& \begin{array}{ccccc} a & b & c & d & e \end{array} \\
\begin{array}{c} a \\ b \\ c \\ d \\ e \end{array} &
\left(\begin{array}{ccccc}
0 & 15 & 10 & 15 & 11 \\
0 & 0 & 5 & 15 & 9 \\
5 & 10 & 0 & 15 & 9 \\
0 & 0 & 0 & 0 & 3 \\
4 & 8 & 6 & 12 & 0
\end{array}\right)
\end{array}, \tag{24}$$

trong đó $C_{ij}$ là $T(G_1)$ đối với đồ thị $G_1$ thu được bằng cách thêm cung $i \to j$ vào $G$. Ví dụ, nếu ta so sánh $K_c$ với $K_e$, thì $15$ hoán vị tương thích với $G$

<!-- [Vol. 3 | Book Page 189 | PDF Page 200] -->

sẽ tách thành $C_{ec} = 6$ hoán vị có $K_e < K_c$ và $C_{ce} = 9$ hoán vị có $K_c < K_e$. Đồ thị thứ hai sẽ có hiệu suất $15 / (2 \times 9) = \frac{5}{6} < \frac{15}{16}$, nên nó không thể dẫn đến một thủ tục sắp xếp bảy bước. Phép so sánh tiếp theo *bắt buộc phải* là $K_b:K_e$ để giữ cho hiệu suất $\ge \frac{15}{16}$.

Khái niệm hiệu suất đặc biệt hữu ích khi ta xét các thành phần liên thông của đồ thị. Chẳng hạn hãy xét đồ thị

![Đồ thị G ở trang 189](../../assets/vol3/fig_05_3_1_p189_g.png)

nó có hai thành phần

![Các thành phần G' và G'' ở trang 189](../../assets/vol3/fig_05_3_1_p189_g1_g2.png)

không có cung nào nối $G'$ với $G''$, nên nó đã được hình thành bằng cách thực hiện một số phép so sánh hoàn toàn bên trong $G'$ và các phép so sánh khác hoàn toàn bên trong $G''$. Tổng quát, giả sử rằng $G = G' \oplus G''$ không có cung nào giữa $G'$ và $G''$, trong đó $G'$ và $G''$ lần lượt có $n'$ và $n''$ đỉnh; dễ thấy rằng

$$T(G) = \binom{n' + n''}{n'} T(G') T(G''), \tag{25}$$

bởi vì mỗi hoán vị tương thích của $G$ đều thu được bằng cách chọn $n'$ phần tử để gán cho $G'$ rồi thực hiện các hoán vị tương thích bên trong $G'$ và $G''$ một cách độc lập. Nếu $k'$ phép so sánh đã được thực hiện bên trong $G'$ và $k''$ bên trong $G''$, ta có kết quả cơ bản

$$E(G) = \frac{(n' + n'')!}{2^{k' + k''} T(G)} = \frac{n'!}{2^{k'} T(G')} \frac{n''!}{2^{k''} T(G'')} = E(G') E(G''), \tag{26}$$

chỉ ra rằng hiệu suất của một đồ thị có liên hệ theo một cách đơn giản với hiệu suất của các thành phần của nó. Do đó ta có thể giới hạn việc xem xét vào các đồ thị chỉ có một thành phần liên thông.

Bây giờ giả sử rằng $G'$ và $G''$ là các đồ thị một thành phần, và giả sử rằng ta muốn móc nối chúng lại với nhau bằng cách so sánh một đỉnh $x$ của $G'$ với một đỉnh $y$ của $G''$. Ta muốn biết việc này sẽ hiệu quả đến mức nào. Vì mục đích này, ta cần một hàm có thể được ký hiệu bởi

$$\left(\!\begin{array}{c@{\;}c@{\;}c} p & & q \\[-4pt] & < & \\[-4pt] m & & n \end{array}\!\right), \tag{27}$$

được định nghĩa là số lượng hoán vị tương thích với đồ thị

![Sơ đồ tập có thứ tự một phần ở Phương trình (28)](../../assets/vol3/eq_05_3_1_28_poset_hook.png)

$$\tag{28}$$

<!-- [Vol. 3 | Book Page 190 | PDF Page 201] -->

Như vậy $\bigl(\begin{smallmatrix} p & & q \\[-2pt] & < & \\[-2pt] m & & n \end{smallmatrix}\bigr)$ bằng $\binom{m+n}{m}$ nhân với xác suất để phần tử nhỏ thứ $p$ của một tập hợp gồm $m$ số nhỏ hơn phần tử nhỏ thứ $q$ của một tập hợp gồm $n$ số được chọn độc lập. Bài tập 17 chỉ ra rằng ta có thể biểu diễn $\bigl(\begin{smallmatrix} p & & q \\[-2pt] & < & \\[-2pt] m & & n \end{smallmatrix}\bigr)$ theo hai cách qua các hệ số nhị thức,

$$\begin{aligned}
\left(\!\begin{array}{c@{\;}c@{\;}c} p & & q \\[-4pt] & < & \\[-4pt] m & & n \end{array}\!\right) &= \sum_{0 \le k < q} \binom{m - p + n - k}{m - p} \binom{p - 1 + k}{p - 1} \\[4pt]
&= \sum_{p \le j \le m} \binom{n - q + m - j}{n - q} \binom{q - 1 + j}{q - 1}.
\end{aligned} \tag{29}$$

(Nhân tiện, xét trên cơ sở đại số thuần túy thì hoàn toàn không hề hiển nhiên tại sao hai tổng của các tích hệ số nhị thức này lại có kết quả bằng nhau.) Ta cũng có các công thức

$$\left(\!\begin{array}{c@{\;}c@{\;}c} p & & q \\[-4pt] & < & \\[-4pt] m & & n \end{array}\!\right) + \left(\!\begin{array}{c@{\;}c@{\;}c} q & & p \\[-4pt] & < & \\[-4pt] n & & m \end{array}\!\right) = \binom{m + n}{m}; \tag{30}$$

$$\left(\!\begin{array}{c@{\;}c@{\;}c} q & & p \\[-4pt] & < & \\[-4pt] n & & m \end{array}\!\right) = \left(\!\begin{array}{c@{\;}c@{\;}c} m + 1 - p & & n + 1 - q \\[-4pt] & < & \\[-4pt] m & & n \end{array}\!\right); \tag{31}$$

$$\left(\!\begin{array}{c@{\;}c@{\;}c} p & & q \\[-4pt] & < & \\[-4pt] m & & n \end{array}\!\right) = \left(\!\begin{array}{c@{\;}c@{\;}c} p & & q \\[-4pt] & < & \\[-4pt] m - 1 & & n \end{array}\!\right) + \left(\!\begin{array}{c@{\;}c@{\;}c} p & & q \\[-4pt] & < & \\[-4pt] m & & n - 1 \end{array}\!\right) + [p \le m][q = n] \binom{m + n - 1}{m}. \tag{32}$$

Để cụ thể, bây giờ chúng ta hãy xét hai đồ thị

![Các đồ thị G' và G'' ở Phương trình (33)](../../assets/vol3/eq_05_3_1_33_posets_g1_g2.png)

$$\tag{33}$$

Không khó để chỉ ra bằng cách liệt kê trực tiếp rằng $T(G') = 42$ và $T(G'') = 5$; vì vậy nếu $G$ là đồ thị 11 đỉnh có hai thành phần là $G'$ và $G''$, ta có $T(G) = \binom{11}{4} \cdot 42 \cdot 5 = 69300$ theo Phương trình $(25)$. Đây là một con số hoán vị khổng lồ nếu phải liệt kê ra khi ta muốn biết có bao nhiêu hoán vị trong số chúng thỏa mãn $x_i < y_j$ ứng với mỗi $i$ và $j$. Nhưng phép tính này có thể được thực hiện bằng tay trong chưa đầy một giờ đồng hồ như sau. Ta lập các ma trận $A(G')$ và $A(G'')$, trong đó $A_{ik}$ là số lượng hoán vị tương thích của $G'$ (hoặc $G''$) mà trong đó $x_i$ (hoặc $y_i$) bằng $k$. Như vậy số lượng hoán vị của $G$ mà trong đó $x_i$ nhỏ hơn $y_j$ chính là phần tử $(i, p)$ của $A(G')$ nhân với $\bigl(\begin{smallmatrix} p & & q \\[-2pt] & < & \\[-2pt] 7 & & 4 \end{smallmatrix}\bigr)$ nhân với phần tử $(j, q)$ của $A(G'')$, lấy tổng trên $1 \le p \le 7$ và $1 \le q \le 4$. Nói cách khác, ta muốn lập tích ma trận $A(G') \cdot L \cdot A(G'')^T$, trong đó $L_{pq} = \bigl(\begin{smallmatrix} p & & q \\[-2pt] & < & \\[-2pt] 7 & & 4 \end{smallmatrix}\bigr)$. Kết quả tính ra bằng

$$\left(\!\begin{array}{rrrrrrr}
21 & 16 & 5 & 0 & 0 & 0 & 0 \\
0 & 5 & 10 & 12 & 10 & 5 & 0 \\
21 & 16 & 5 & 0 & 0 & 0 & 0 \\
0 & 0 & 12 & 18 & 12 & 0 & 0 \\
0 & 0 & 0 & 0 & 5 & 16 & 21 \\
0 & 5 & 10 & 12 & 10 & 5 & 0 \\
0 & 0 & 0 & 0 & 5 & 16 & 21
\end{array}\!\right)
\left(\!\begin{array}{rrrr}
210 & 294 & 322 & 329 \\
126 & 238 & 301 & 325 \\
70 & 175 & 265 & 315 \\
35 & 115 & 215 & 295 \\
15 & 65 & 155 & 260 \\
5 & 29 & 92 & 204 \\
1 & 8 & 36 & 120
\end{array}\!\right)
\left(\!\begin{array}{rrrr}
2 & 3 & 0 & 0 \\
2 & 2 & 0 & 1 \\
1 & 0 & 2 & 2 \\
0 & 0 & 3 & 2
\end{array}\!\right) =
\left(\!\begin{array}{rrrr}
48169 & 42042 & 66858 & 64031 \\
22825 & 16005 & 53295 & 46475 \\
48169 & 42042 & 66858 & 64031 \\
22110 & 14850 & 54450 & 47190 \\
5269 & 2442 & 27258 & 21131 \\
22825 & 16005 & 53295 & 46475 \\
5269 & 2442 & 27258 & 21131
\end{array}\!\right).$$

<!-- [Vol. 3 | Book Page 191 | PDF Page 202] -->

![Hình 36. Một số đồ thị và hiệu suất của chúng, thu được ở phần đầu của một chứng minh dài rằng S(12) > 29.](../../assets/vol3/fig_05_36_graphs_s12.png)

**Hình 36.** Một số đồ thị và hiệu suất của chúng, thu được ở phần đầu của một chứng minh dài rằng $S(12) > 29$.

Như vậy cách "tốt nhất" để móc nối $G'$ và $G''$ là so sánh $x_1$ với $y_2$; việc này cho ra $42042$ trường hợp có $x_1 < y_2$ và $69300 - 42042 = 27258$ trường hợp có $x_1 > y_2$. (Do tính đối xứng, ta cũng có thể so sánh $x_3$ với $y_2$, $x_5$ với $y_3$, hoặc $x_7$ với $y_3$, đều dẫn đến các kết quả về cơ bản là giống nhau.) Hiệu suất của đồ thị thu được ứng với $x_1 < y_2$ là

$$\frac{69300}{84084} E(G') E(G''),$$

một con số chẳng tốt đẹp gì cho lắm; do đó có lẽ là một ý tồi nếu móc nối $G'$ với $G''$ trong bất kỳ phương pháp sắp xếp nào! Điểm mấu chốt của ví dụ này là ta có khả năng đưa ra một quyết định như vậy mà không cần tính toán quá nhiều.

Những ý tưởng này có thể được sử dụng để cung cấp sự xác nhận độc lập cho chứng minh của Mark Wells rằng $S(12) = 30$. Bắt đầu với một đồ thị chứa một đỉnh, ta có thể lặp đi lặp lại việc thử thêm một phép so sánh vào một trong các đồ thị $G$ của chúng ta hoặc vào $G' \oplus G''$ (một cặp thành phần đồ thị $G'$ và $G''$) theo cách sao cho hai đồ thị thu được có từ 12 đỉnh trở xuống và có hiệu suất $\ge 12! / 2^{29} \approx 0.89221$. Bất cứ khi nào việc này khả thi, ta lấy đồ thị thu được có hiệu suất thấp hơn và thêm nó vào tập hợp của chúng ta, trừ khi một trong hai đồ thị đẳng cấu với một đồ thị mà ta đã đưa vào từ trước. Nếu cả hai đồ thị thu được có cùng hiệu suất, ta chọn tùy ý một trong hai. Một đồ thị có thể được đồng nhất với đối ngẫu của nó (thu được bằng cách đảo ngược thứ tự), miễn là ta xét việc thêm các phép so sánh vào $G' \oplus \text{dual}(G'')$ cũng như vào $G' \oplus G''$. Một vài đồ thị nhỏ nhất thu được theo cách này được hiển thị trong Hình 36 cùng với hiệu suất của chúng.

Có đúng 1649 đồ thị đã được sinh ra bằng máy tính trước khi quá trình này kết thúc. Vì đồ thị $\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet$ không thu được, ta có thể kết luận rằng $S(12) > 29$. Rất hợp lý khi cho rằng một thử nghiệm tương tự có thể được thực hiện để suy ra rằng $S(22) > 70$ trong một khoảng thời gian khá hợp lý, bởi vì

<!-- [Vol. 3 | Book Page 192 | PDF Page 203] -->

$22! / 2^{70} \approx 0.952$ đòi hỏi hiệu suất cực kỳ cao để sắp xếp trong 70 bước. (Chỉ có 91 trong số 1649 đồ thị tìm thấy trên 12 đỉnh trở xuống có hiệu suất cao đến như vậy.)

Các kết quả trung gian gợi ý mạnh mẽ rằng $S(13) = 33$, nghĩa là trộn-chèn sẽ không tối ưu khi $n = 13$. Chắc chắn ta có thể chứng minh được rằng $S(16) < F(16)$, vì $F(16)$ tốn số phép so sánh không ít hơn việc sắp xếp mười phần tử bằng $S(10)$ phép so sánh rồi chèn sáu phần tử còn lại bằng chèn nhị phân, từng phần tử một. Ắt hẳn phải có cách cải thiện điều này! Nhưng ở thời điểm hiện tại, trường hợp nhỏ nhất mà $F(n)$ được biết chắc chắn là không tối ưu là $n = 47$: Sau khi sắp xếp 5 và 42 phần tử với $F(5) + F(42) = 178$ phép so sánh, ta có thể trộn các kết quả bằng 22 phép so sánh nữa, sử dụng một phương pháp của J. Schulte Mönting, *Theoretical Comp. Sci.* **14** (1981), 19–37; cách này đánh bại mức $F(47) = 201$. (Trước đó Glenn K. Manacher [*JACM* **26** (1979), 441–456] đã chứng minh rằng tồn tại vô hạn giá trị $n$ thỏa mãn $S(n) < F(n)$, bắt đầu từ $n = 189$.)

**Số phép so sánh trung bình.** Cho đến nay chúng ta đã xem xét các thủ tục tốt nhất có thể theo nghĩa là trường hợp xấu nhất của chúng không tệ; nói cách khác, ta đã tìm kiếm các thủ tục "minimax" nhằm tối thiểu hóa số phép so sánh *tối đa*. Bây giờ chúng ta hãy tìm kiếm một thủ tục "minimean" nhằm tối thiểu hóa số phép so sánh *trung bình*, giả sử rằng đầu vào là ngẫu nhiên sao cho mỗi hoán vị đều có khả năng xảy ra như nhau.

Hãy xét lại một lần nữa biểu diễn cây của một thủ tục sắp xếp, như minh họa trong Hình 34. Số phép so sánh trung bình trong cây đó là

$$\frac{2 + 3 + 3 + 3 + 3 + 2}{6} = 2\tfrac{2}{3},$$

lấy trung bình trên tất cả các hoán vị. Tổng quát, số phép so sánh trung bình trong một phương pháp sắp xếp bằng *độ dài đường đi ngoài* (external path length) của cây chia cho $n!$. (Hãy nhớ lại rằng độ dài đường đi ngoài là tổng các khoảng cách từ gốc tới từng nút ngoài; xem Mục 2.3.4.5.) Dễ thấy từ các xem xét ở Mục 2.3.4.5 rằng độ dài đường đi ngoài tối thiểu xảy ra trong một cây nhị phân có $N$ nút ngoài nếu có $2^q - N$ nút ngoài ở mức $q - 1$ và $2N - 2^q$ nút ngoài ở mức $q$, trong đó $q = \lceil \lg N \rceil$. (Gốc nằm ở mức $0$.) Do đó độ dài đường đi ngoài tối thiểu là

$$(q - 1)(2^q - N) + q(2N - 2^q) = (q + 1)N - 2^q. \tag{34}$$

Độ dài đường đi tối thiểu cũng có thể được đặc trưng theo một cách thú vị khác: *Một cây nhị phân mở rộng có độ dài đường đi ngoài tối thiểu đối với một số lượng nút ngoài cho trước khi và chỉ khi tồn tại một số $l$ sao cho tất cả các nút ngoài đều xuất hiện ở các mức $l$ và $l + 1$.* (Xem bài tập 20.)

Nếu ta đặt $q = \lg N + \theta$, trong đó $0 \le \theta < 1$, thì công thức cho độ dài đường đi ngoài tối thiểu trở thành

$$N(\lg N + 1 + \theta - 2^\theta). \tag{35}$$

Hàm số $1 + \theta - 2^\theta$ được hiển thị trong Hình 37; với $0 < \theta < 1$ nó nhận giá trị dương nhưng rất nhỏ, không bao giờ vượt quá

$$1 - (1 + \ln \ln 2) / \ln 2 = 0.08607\ 13320\ 55934+. \tag{36}$$

<!-- [Vol. 3 | Book Page 193 | PDF Page 204] -->

![Hình 37. Hàm số 1 + \theta - 2^\theta.](../../assets/vol3/fig_05_37_function_theta.png)

**Hình 37.** Hàm số $1 + \theta - 2^\theta$.

Như vậy số phép so sánh trung bình tối thiểu có thể có, thu được bằng cách chia $(35)$ cho $N$, không bao giờ nhỏ hơn $\lg N$ và không bao giờ lớn hơn $\lg N + 0.0861$. (Kết quả này lần đầu tiên thu được bởi A. Gleason vào năm 1956.)

Bây giờ nếu ta đặt $N = n!$, ta nhận được một cận dưới cho số phép so sánh trung bình trong bất kỳ lược đồ sắp xếp nào. Nói một cách tiệm cận, cận dưới này là

$$\lg n! + O(1) = n \lg n - n / \ln 2 + O(\log n). \tag{37}$$

Gọi $\bar{F}(n)$ là số phép so sánh trung bình được thực hiện bởi thuật toán trộn-chèn; ta có

$$\begin{array}{r@{\;=\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r@{\;\;}r}
n & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 \\
\text{cận dưới }(34) & 0 & 2 & 16 & 112 & 832 & 6896 & 62368 & 619904 \\
n!\,\bar{F}(n) & 0 & 2 & 16 & 112 & 832 & 6912 & 62784 & 623232
\end{array}$$

Như vậy trộn-chèn là tối ưu theo cả hai nghĩa đối với $n \le 5$, nhưng đối với $n = 6$ nó tốn trung bình $6912 / 720 = 9.6$ phép so sánh trong khi cận dưới của chúng ta cho biết mức trung bình $6896 / 720 = 9.57777\dots$ phép so sánh có thể là khả thi. Suy ngẫm một lát sẽ thấy tại sao điều này lại đúng: Một số hoán vị "may mắn" của sáu phần tử được sắp xếp bởi trộn-chèn chỉ sau tám phép so sánh, nên cây so sánh có các nút ngoài xuất hiện trên ba mức thay vì hai mức. Điều này buộc độ dài đường đi tổng thể phải cao hơn. Bài tập 24 chỉ ra rằng ta có thể xây dựng một thủ tục sắp xếp sáu phần tử đòi hỏi chín hoặc mười phép so sánh trong mỗi trường hợp; suy ra rằng phương pháp này vượt trội hơn trộn-chèn xét về mặt trung bình, và không tệ hơn trộn-chèn trong trường hợp xấu nhất của nó.

Khi $n = 7$, Y. Césari [Luận án (Univ. of Paris, 1968), trang 37] đã chỉ ra rằng không có phương pháp sắp xếp nào có thể đạt tới cận dưới $62368$ cho độ dài đường đi ngoài. (Ta có thể chứng minh sự kiện này mà không cần máy tính, bằng cách sử dụng các kết quả của bài tập 22.) Mặt khác, ông đã xây dựng được các thủ tục thực sự đạt tới cận dưới $(34)$ khi $n = 9$ hoặc $10$. Nhìn chung, bài toán tối thiểu hóa số phép so sánh trung bình hóa ra khó hơn đáng kể so với bài toán xác định $S(n)$. Thậm chí có thể đúng là, đối với một số giá trị $n$, tất cả các phương pháp tối thiểu hóa số phép so sánh *trung bình* đều đòi hỏi *nhiều hơn* $S(n)$ phép so sánh trong trường hợp xấu nhất của chúng.

### BÀI TẬP (EXERCISES)

**1.** $[20]$ Vẽ các cây so sánh để sắp xếp bốn phần tử bằng phương pháp (a) chèn nhị phân; (b) trộn hai đường trực tiếp. Độ dài đường đi ngoài của các cây này là bao nhiêu?

**2.** $[M24]$ Chứng minh rằng $B(n) \le L(n)$, và tìm tất cả các giá trị $n$ để đẳng thức xảy ra.

<!-- [Vol. 3 | Book Page 194 | PDF Page 205] -->

**3.** $[M22]$ Khi cho phép sự bằng nhau giữa các khóa, có 13 kết quả khả dĩ khi sắp xếp ba phần tử:

$$\begin{array}{cccc}
& K_1 = K_2 = K_3, & K_1 = K_2 < K_3, & K_1 = K_3 < K_2, \\
& K_2 = K_3 < K_1, & K_1 < K_2 = K_3, & K_2 < K_1 = K_3, \\
& K_3 < K_1 = K_2, & K_1 < K_2 < K_3, & K_1 < K_3 < K_2, \\
K_2 < K_1 < K_3, & K_2 < K_3 < K_1, & K_3 < K_1 < K_2, & K_3 < K_2 < K_1.
\end{array}$$

Gọi $P_n$ là số kết quả khả dĩ khi $n$ phần tử được sắp xếp có cho phép đồng hạng (ties allowed), sao cho $(P_0, P_1, P_2, P_3, P_4, P_5, \dots) = (1, 1, 3, 13, 75, 541, \dots)$. Chứng minh rằng hàm sinh $P(z) = \sum_{n \ge 0} P_n z^n / n!$ bằng $1 / (2 - e^z)$. *Gợi ý:* Chỉ ra rằng

$$P_n = \sum_{k > 0} \binom{n}{k} P_{n-k} \qquad \text{khi } n > 0.$$

**4.** $[HM27]$ (O. A. Gross.) Xác định giá trị tiệm cận của các số $P_n$ ở bài tập 3, khi $n \to \infty$. [*Gợi ý khả dĩ:* Xét khai triển phân thức tối giản của $\cot z$.]

**5.** $[16]$ Khi các khóa có thể bằng nhau, mỗi phép so sánh có thể có ba kết quả thay vì hai: $K_i < K_j$, $K_i = K_j$, $K_i > K_j$. Các thuật toán sắp xếp cho tình huống tổng quát này có thể được biểu diễn dưới dạng các cây *tam phân* (ternary trees) mở rộng, trong đó mỗi nút trong $i:j$ có ba cây con; cây con trái, giữa, và phải tương ứng lần lượt với ba kết quả khả dĩ của phép so sánh.

Hãy vẽ một cây tam phân mở rộng xác định một thuật toán sắp xếp cho $n = 3$, khi cho phép các khóa bằng nhau. Phải có 13 nút ngoài, tương ứng với 13 kết quả khả dĩ được liệt kê trong bài tập 3.

**► 6.** $[M22]$ Gọi $S'(n)$ là số phép so sánh tối thiểu cần thiết để sắp xếp $n$ phần tử và xác định tất cả các quan hệ bằng nhau giữa các khóa, khi mỗi phép so sánh có ba kết quả như trong bài tập 5. Lập luận lý thuyết thông tin trong bài có thể dễ dàng được tổng quát hóa để chỉ ra rằng $S'(n) \ge \lceil \log_3 P_n \rceil$, trong đó $P_n$ là hàm số được nghiên cứu trong các bài tập 3 và 4; nhưng hãy chứng minh rằng, trên thực tế, $S'(n) = S(n)$.

**7.** $[20]$ Vẽ một cây tam phân mở rộng theo nghĩa của bài tập 5 để sắp xếp bốn phần tử, khi biết rằng tất cả các khóa đều bằng $0$ hoặc $1$. (Như vậy nếu $K_1 < K_2$ và $K_3 < K_4$, ta biết rằng $K_1 = K_3$ và $K_2 = K_4$!) Hãy sử dụng số phép so sánh trung bình tối thiểu, giả sử rằng $2^4$ đầu vào khả dĩ đều có khả năng xảy ra như nhau. Hãy chắc chắn xác định tất cả các quan hệ bằng nhau hiện có; ví dụ, đừng dừng việc sắp xếp khi bạn mới chỉ biết rằng $K_1 \le K_2 \le K_3 \le K_4$.

**8.** $[26]$ Vẽ một cây tam phân mở rộng như trong bài tập 7 để sắp xếp bốn phần tử, khi biết rằng tất cả các khóa đều bằng $-1$, $0$, hoặc $+1$. Hãy sử dụng số phép so sánh trung bình tối thiểu, giả sử rằng $3^4$ đầu vào khả dĩ đều có khả năng xảy ra như nhau.

**9.** $[M20]$ Khi sắp xếp $n$ phần tử như trong bài tập 7, biết rằng tất cả các khóa đều bằng $0$ hoặc $1$, số phép so sánh tối thiểu trong trường hợp xấu nhất là bao nhiêu?

**► 10.** $[M25]$ Khi sắp xếp $n$ phần tử như trong bài tập 7, biết rằng tất cả các khóa đều bằng $0$ hoặc $1$, số phép so sánh *trung bình* tối thiểu như một hàm theo $n$ là bao nhiêu?

**11.** $[HM27]$ Khi sắp xếp $n$ phần tử như trong bài tập 5, và biết rằng tất cả các khóa đều là phần tử của tập hợp $\{1, 2, \dots, m\}$, gọi $S_m(n)$ là số phép so sánh tối thiểu cần thiết trong trường hợp xấu nhất. [Như vậy theo bài tập 6, $S_n(n) = S(n)$.] Chứng minh rằng, với $m$ cố định, $S_m(n)$ tiệm cận với $n \lg m + O(1)$ khi $n \to \infty$.

<!-- [Vol. 3 | Book Page 195 | PDF Page 206] -->

**► 12.** $[M25]$ (W. G. Bouricius, khoảng năm 1954.) Giả sử rằng các khóa bằng nhau có thể xuất hiện, nhưng ta chỉ đơn thuần muốn sắp xếp các phần tử $\{K_1, K_2, \dots, K_n\}$ sao cho xác định được một hoán vị $a_1 a_2 \dots a_n$ thỏa mãn $K_{a_1} \le K_{a_2} \le \dots \le K_{a_n}$; ta không cần biết liệu dấu bằng có xảy ra giữa $K_{a_i}$ và $K_{a_{i+1}}$ hay không.

Ta nói rằng một cây so sánh sắp xếp *mạnh* (strongly) một dãy khóa nếu nó sắp xếp được dãy đó theo nghĩa vừa nêu bất kể nhánh nào được đi theo bên dưới các nút $i:j$ mà tại đó $K_i = K_j$. (Cây này là cây nhị phân, không phải tam phân.)

- **a)** Chứng minh rằng một cây so sánh không có các phép so sánh dư thừa sắp xếp mạnh mọi dãy khóa khi và chỉ khi nó sắp xếp được mọi dãy gồm các khóa phân biệt.
- **b)** Chứng minh rằng một cây so sánh sắp xếp mạnh mọi dãy khóa khi và chỉ khi nó sắp xếp mạnh mọi dãy gồm các số $0$ và $1$.

**13.** $[M28]$ Chứng minh $(17)$.

**14.** $[M24]$ Tìm một dạng đóng cho tổng $(19)$.

**15.** $[M21]$ Xác định hành vi tiệm cận của $B(n)$ và $F(n)$ tới sai số $O(\log n)$. [*Gợi ý:* Chỉ ra rằng trong cả hai trường hợp, hệ số của $n$ đều liên quan đến hàm số được hiển thị trong Hình 37.]

**16.** $[HM26]$ (F. Hwang và S. Lin.) Chứng minh rằng $F(n) > \lceil \lg n! \rceil$ với $n \ge 22$.

**17.** $[M20]$ Chứng minh $(29)$.

**18.** $[20]$ Nếu thủ tục có những bước đầu tiên được hiển thị trong Hình 36 sinh ra được đồ thị tuyến tính $\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet\mkern-6mu\relbar\mkern-6mu\bullet$ với hiệu suất $12! / 2^{29}$, thì điều này có chứng minh được rằng $S(12) = 29$ hay không?

**19.** $[40]$ Thử nghiệm với quy tắc heuristic sau đây để quyết định xem cặp phần tử nào sẽ được so sánh tiếp theo khi thiết kế một cây so sánh: Ở mỗi giai đoạn sắp xếp $\{K_1, \dots, K_n\}$, gọi $u_i$ là số lượng khóa được biết là $\le K_i$ từ kết quả của các phép so sánh đã thực hiện cho đến lúc đó, và gọi $v_i$ là số lượng khóa được biết là $\ge K_i$, với $1 \le i \le n$. Đánh số lại các khóa theo thứ tự tăng dần của $u_i / v_i$, sao cho $u_1 / v_1 \le u_2 / v_2 \le \dots \le u_n / v_n$. Bây giờ hãy so sánh $K_i:K_{i+1}$ với một chỉ số $i$ nào đó làm tối thiểu hóa $|u_i v_{i+1} - u_{i+1} v_i|$. (Mặc dù phương pháp này dựa trên ít thông tin hơn rất nhiều so với một ma trận so sánh đầy đủ như trong $(24)$, nhưng nó dường như mang lại kết quả tối ưu trong nhiều trường hợp.)

**► 20.** $[M26]$ Chứng minh rằng một cây nhị phân mở rộng có độ dài đường đi ngoài tối thiểu khi và chỉ khi tồn tại một số $l$ sao cho tất cả các nút ngoài đều xuất hiện ở các mức $l$ và $l + 1$ (hoặc có thể tất cả đều nằm trên một mức duy nhất $l$).

**21.** $[M21]$ *Chiều cao* (height) của một cây nhị phân mở rộng là số hiệu mức lớn nhất của các nút ngoài của nó. Nếu $x$ là một nút trong của một cây nhị phân mở rộng, gọi $t(x)$ là số lượng nút ngoài nằm bên dưới $x$, và gọi $l(x)$ ký hiệu cho gốc của cây con bên trái của $x$. Nếu $x$ là một nút ngoài, đặt $t(x) = 1$. Chứng minh rằng một cây nhị phân mở rộng có chiều cao tối thiểu trong số tất cả các cây nhị phân có cùng số lượng nút nếu

$$|t(x) - 2 t(l(x))| \le 2^{\lceil \lg t(x) \rceil} - t(x)$$

với mọi nút trong $x$.

**22.** $[M24]$ Tiếp tục bài tập 21, chứng minh rằng một cây nhị phân có độ dài đường đi ngoài tối thiểu trong số tất cả các cây nhị phân có cùng số lượng nút khi và chỉ khi

$$|t(x) - 2 t(l(x))| \le 2^{\lceil \lg t(x) \rceil} - t(x) \qquad \text{và} \qquad |t(x) - 2 t(l(x))| \le t(x) - 2^{\lfloor \lg t(x) \rfloor}$$

với mọi nút trong $x$. [Như vậy, chẳng hạn, nếu $t(x) = 67$, ta phải có $t(l(x)) = 32$, $33$, $34$, hoặc $35$. Nếu ta chỉ đơn thuần muốn tối thiểu hóa chiều cao của cây thì ta có thể có $3 \le t(l(x)) \le 64$, theo bài tập trước đó.]

<!-- [Vol. 3 | Book Page 196 | PDF Page 207] -->

**23.** $[10]$ Nội dung bài học chứng minh rằng số phép so sánh trung bình được thực hiện bởi bất kỳ phương pháp sắp xếp nào cho $n$ phần tử phải ít nhất là $\lceil \lg n! \rceil \approx n \lg n$. Nhưng chèn nhiều danh sách (Chương trình 5.2.1M) chỉ mất trung bình $O(n)$ đơn vị thời gian. Làm sao điều này có thể xảy ra được?

**24.** $[27]$ (C. Picard.) Tìm một cây sắp xếp cho sáu phần tử sao cho tất cả các nút ngoài đều xuất hiện ở các mức 10 và 11.

**25.** $[11]$ Nếu có một thủ tục sắp xếp cho bảy phần tử đạt được số phép so sánh trung bình tối thiểu được dự đoán bởi việc sử dụng Phương trình $(34)$, thì sẽ có bao nhiêu nút ngoài ở mức 13?

**26.** $[M42]$ Tìm một thủ tục sắp xếp cho bảy phần tử làm tối thiểu hóa số phép so sánh trung bình được thực hiện.

**► 27.** $[20]$ Giả sử biết rằng các cấu hình $K_1 < K_2 < K_3$, $K_1 < K_3 < K_2$, $K_2 < K_1 < K_3$, $K_2 < K_3 < K_1$, $K_3 < K_1 < K_2$, $K_3 < K_2 < K_1$ xảy ra với xác suất tương ứng là $.01$, $.25$, $.01$, $.24$, $.25$, $.24$. Hãy tìm một cây so sánh sắp xếp ba phần tử này với số phép so sánh trung bình nhỏ nhất.

**28.** $[40]$ Viết một chương trình $\text{MIX}$ sắp xếp năm khóa dài một từ máy trong lượng thời gian tối thiểu có thể, rồi dừng lại. (Xem phần đầu của Mục 5.2 về các quy tắc cơ bản.)

**29.** $[M25]$ (S. M. Chase.) Giả sử $a_1 a_2 \dots a_n$ là một hoán vị của $\{1, 2, \dots, n\}$. Chứng minh rằng bất kỳ thuật toán nào quyết định xem hoán vị này là chẵn hay lẻ (tức là nó có một số chẵn hay một số lẻ các nghịch thế), chỉ dựa thuần túy trên các phép so sánh giữa các phần tử $a$, đều phải thực hiện ít nhất $n \lg n$ phép so sánh, mặc dù thuật toán chỉ có hai kết quả đầu ra khả dĩ.

**30.** $[M23]$ (*Sắp xếp đổi chỗ tối ưu — Optimum exchange sorting.*) Mọi thuật toán sắp xếp đổi chỗ như được định nghĩa trong Mục 5.2.2 đều có thể được biểu diễn dưới dạng một *cây so-sánh-đổi-chỗ* (comparison-exchange tree), cụ thể là một cấu trúc cây nhị phân mà các nút trong của nó có dạng $i:j$ với $i < j$, được hiểu là thao tác sau đây: "Nếu $K_i \le K_j$, tiếp tục bằng cách đi theo nhánh trái của cây; nếu $K_i > K_j$, tiếp tục bằng cách hoán đổi hai bản ghi $i$ và $j$ rồi đi theo nhánh phải của cây." Khi gặp một nút ngoài, điều kiện $K_1 \le K_2 \le \dots \le K_n$ bắt buộc phải đúng. Như vậy, một cây so-sánh-đổi-chỗ khác với một cây so sánh ở chỗ nó quy định cả việc di chuyển dữ liệu lẫn các phép toán so sánh.

Gọi $S_e(n)$ là số phép so-sánh-đổi-chỗ tối thiểu cần thiết, trong trường hợp xấu nhất, để sắp xếp $n$ phần tử bằng một cây so-sánh-đổi-chỗ. Chứng minh rằng $S_e(n) \le S(n) + n - 1$.

**31.** $[M38]$ Tiếp tục bài tập 30, chứng minh rằng $S_e(5) = 8$.

**32.** $[M42]$ Tiếp tục bài tập 31, khảo sát $S_e(n)$ đối với các giá trị nhỏ của $n > 5$.

**33.** $[M30]$ (T. N. Hibbard.) Một *cây tìm kiếm giá trị thực* (real-valued search tree) bậc $x$ và độ phân giải $\delta$ là một cây nhị phân mở rộng mà trong đó tất cả các nút đều chứa một giá trị thực không âm sao cho (i) giá trị trong mỗi nút ngoài $\le \delta$, (ii) giá trị trong mỗi nút trong lớn nhất là bằng tổng các giá trị trong hai nút con của nó, và (iii) giá trị ở nút gốc là $x$. *Độ dài đường đi có trọng số* (weighted path length) của một cây như vậy được định nghĩa là tổng, lấy trên tất cả các nút ngoài, của mức của nút đó nhân với giá trị mà nó chứa.

Chứng minh rằng một cây tìm kiếm giá trị thực bậc $x$ và độ phân giải $1$ có độ dài đường đi có trọng số tối thiểu, lấy trên tất cả các cây như vậy có cùng bậc và độ phân giải, khi và chỉ khi đẳng thức xảy ra ở (ii) và các điều kiện bổ sung sau đây thỏa mãn đối với mọi cặp giá trị $x_0$ và $x_1$ được chứa trong hai nút anh em ruột (sibling nodes): (iv) Không tồn tại số nguyên $k \ge 0$ nào sao cho $x_0 < 2^k < x_1$ hoặc $x_1 < 2^k < x_0$. (v) $\lceil x_0 \rceil - x_0 + \lceil x_1 \rceil - x_1 < 1$. (Nói riêng nếu $x$ là một số nguyên, điều kiện (v) hàm ý rằng tất cả các giá trị trong cây đều là số nguyên, và điều kiện (iv) tương đương với kết quả của bài tập 22.)

<!-- [Vol. 3 | Book Page 197 | PDF Page 208] -->

Đồng thời hãy chứng minh rằng độ dài đường đi có trọng số tối thiểu tương ứng là $x \lceil \lg x \rceil + \lceil x \rceil - 2^{\lceil \lg x \rceil}$.

**34.** $[M50]$ Xác định giá trị chính xác của $S(n)$ cho vô hạn giá trị $n$.

**35.** $[49]$ Xác định giá trị chính xác của $S(13)$.

**36.** $[M50]$ (S. S. Kislitsyn, 1968.) Chứng minh hoặc bác bỏ: Mọi đồ thị có hướng không chu trình (DAG) $G$ với $T(G) > 1$ đều có hai đỉnh $u$ và $v$ sao cho các đồ thị có hướng $G_1$ và $G_2$ thu được từ $G$ bằng cách thêm các cung $u \leftarrow v$ và $u \to v$ là không có chu trình và thỏa mãn $1 \le T(G_1) / T(G_2) \le 2$. (Như vậy $T(G_1) / T(G)$ luôn nằm giữa $\frac{1}{3}$ và $\frac{2}{3}$, đối với $u$ và $v$ nào đó.)
