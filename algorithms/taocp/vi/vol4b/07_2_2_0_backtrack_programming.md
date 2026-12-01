<!-- [Vol. 4B | Book Page 30 | PDF Page 50] -->
<a id="page-30"></a>

> *Chẳng có nơi nào để đi ngoài việc bước ra,*
> *Chẳng có nơi nào để đến ngoài việc quay lại.*
> — BEN KING, trong *The Sum of Life* (khoảng 1893)
>
> *Lewis đã lần ngược lại (back-tracked) lộ trình ban đầu ngược dòng Missouri.*
> — LEWIS R. FREEMAN, trong *National Geographic Magazine* (1928)
>
> *Khi bạn đi tới một con đường hợp pháp nhưng bị chặn,*
> *bạn lùi lại và thử một con đường khác.*
> — PERRY MASON, trong *The Case of the Black-Eyed Blonde* (1944)

## 7.2.2. Lập trình Quay lui (Backtrack Programming)

Giờ đây khi đã biết cách sinh các mẫu tổ hợp đơn giản như các bộ $n$ phần tử ($n$-tuples), hoán vị, tổ hợp, phân hoạch, và cây, chúng ta đã sẵn sàng bắt tay vào giải quyết những mẫu kỳ lạ hơn có cấu trúc tinh tế hơn và kém đồng đều hơn. Các thực thể của hầu như *bất kỳ* mẫu mong muốn nào cũng đều có thể được sinh một cách có hệ thống, ít nhất là về mặt nguyên lý, nếu chúng ta tổ chức việc tìm kiếm một cách cẩn thận. Một phương pháp như vậy đã được R. J. Walker đặt tên là “quay lui” (backtrack) vào những năm 1950, bởi vì về cơ bản nó là một cách thức để khảo sát tất cả các khả năng hứa hẹn mang lại kết quả trong khi rút lui một cách êm thấm khỏi những tình huống đã được khám phá trọn vẹn.

Phần lớn các mẫu mà chúng ta sẽ làm việc đều có thể được đặt vào một khuôn khổ đơn giản, tổng quát: Ta tìm kiếm tất cả các dãy $x_1 x_2 \dots x_n$ sao cho một tính chất $P_n(x_1, x_2, \dots, x_n)$ nào đó được thỏa mãn, trong đó mỗi mục $x_k$ thuộc về một miền giá trị nguyên $D_k$ cho trước nào đó. Phương pháp quay lui, ở dạng sơ đẳng nhất của nó, bao gồm việc phát minh ra các tính chất “cắt tỉa” (cutoff) trung gian $P_l(x_1, \dots, x_l)$ với $1 \le l < n$, sao cho
$$\begin{align}
P_l(x_1, \dots, x_l) &\text{ đúng bất cứ khi nào } P_{l+1}(x_1, \dots, x_{l+1}) \text{ đúng;} \tag{1} \\
P_l(x_1, \dots, x_l) &\text{ khá dễ kiểm tra, nếu } P_{l-1}(x_1, \dots, x_{l-1}) \text{ đã thỏa mãn.} \tag{2}
\end{align}$$
(Ta giả sử rằng $P_0()$ luôn đúng. Bài tập 1 chỉ ra rằng tất cả các mẫu cơ bản đã nghiên cứu trong Mục 7.2.1 đều có thể dễ dàng được phát biểu theo các miền $D_k$ và các tính chất cắt tỉa $P_l$.) Khi đó chúng ta có thể tiến hành theo thứ tự từ điển như sau:

**Thuật toán B** (*Quay lui cơ bản — Basic backtrack*). Cho trước các miền $D_k$ và các tính chất $P_l$ như trên, thuật toán này thăm tất cả các dãy $x_1 x_2 \dots x_n$ thỏa mãn $P_n(x_1, x_2, \dots, x_n)$.

- **B1.** [Khởi tạo.] Đặt $l \leftarrow 1$, và khởi tạo các cấu trúc dữ liệu cần dùng về sau.
- **B2.** [Đi vào mức $l$.] (Lúc này $P_{l-1}(x_1, \dots, x_{l-1})$ đang thỏa mãn.) Nếu $l > n$, thăm $x_1 x_2 \dots x_n$ và chuyển sang bước B5. Ngược lại đặt $x_l \leftarrow \min D_l$, phần tử nhỏ nhất của $D_l$.
- **B3.** [Thử $x_l$.] Nếu $P_l(x_1, \dots, x_l)$ thỏa mãn, cập nhật các cấu trúc dữ liệu để tạo thuận lợi cho việc kiểm tra $P_{l+1}$, đặt $l \leftarrow l + 1$, và chuyển sang bước B2.
- **B4.** [Thử lại.] Nếu $x_l \ne \max D_l$, đặt $x_l$ thành phần tử lớn hơn kế tiếp của $D_l$ và quay lại bước B3.
- **B5.** [Quay lui.] Đặt $l \leftarrow l - 1$. Nếu $l > 0$, hoàn tác cập nhật (downdate) các cấu trúc dữ liệu bằng cách hủy bỏ những thay đổi vừa mới thực hiện ở bước B3, và quay lại bước B4. (Ngược lại thì dừng.) $\blacksquare$

Điểm mấu chốt là nếu $P_l(x_1, \dots, x_l)$ sai ở bước B3, chúng ta không cần lãng phí thời gian cố gắng nối thêm bất kỳ giá trị $x_{l+1} \dots x_n$ nào nữa. Do đó ta thường có thể loại trừ những vùng khổng lồ trong không gian của tất cả các lời giải tiềm năng. Điểm quan trọng thứ hai là cần rất ít bộ nhớ, mặc dù có thể có rất, rất nhiều lời giải.

<!-- [Vol. 4B | Book Page 31 | PDF Page 51] -->
<a id="page-31"></a>

Ví dụ, chúng ta hãy xét *bài toán $n$ quân hậu* kinh điển: Có bao nhiêu cách đặt $n$ quân hậu trên một bàn cờ $n \times n$ sao cho không có hai quân hậu nào nằm trên cùng một hàng, cùng một cột, hoặc cùng một đường chéo? Ta có thể giả sử rằng mỗi hàng có một quân hậu, và quân hậu ở hàng $k$ nằm tại cột $x_k$, với $1 \le k \le n$. Khi đó mỗi miền $D_k$ là $\{1, 2, \dots, n\}$; và $P_n(x_1, \dots, x_n)$ là điều kiện
$$x_j \ne x_k \quad \text{và} \quad |x_k - x_j| \ne k - j, \qquad \text{với } 1 \le j < k \le n. \tag{3}$$
(Nếu $x_j = x_k$ và $j < k$, hai quân hậu nằm cùng cột; nếu $|x_k - x_j| = k - j$, chúng nằm cùng đường chéo.)

Bài toán này rất dễ thiết lập cho Thuật toán B, bởi vì ta có thể đặt tính chất $P_l(x_1, \dots, x_l)$ giống hệt như (3) nhưng giới hạn trong phạm vi $1 \le j < k \le l$. Điều kiện (1) là hiển nhiên; và điều kiện (2) cũng vậy, bởi vì $P_l$ chỉ đòi hỏi kiểm tra (3) đối với $k = l$ khi $P_{l-1}$ đã biết. Lưu ý rằng $P_1(x_1)$ luôn đúng trong ví dụ này.

Một trong những cách tốt nhất để tìm hiểu về quay lui là thực thi bằng tay Thuật toán B trong trường hợp đặc biệt $n = 4$ của bài toán $n$ quân hậu: Đầu tiên ta đặt $x_1 \leftarrow 1$. Sau đó khi $l = 2$ ta thấy $P_2(1, 1)$ và $P_2(1, 2)$ đều sai; do đó ta không tiến tới được $l = 3$ cho đến khi thử $x_2 \leftarrow 3$. Tuy nhiên, lúc này ta bị kẹt, bởi vì $P_3(1, 3, x)$ sai với mọi $1 \le x \le 4$. Quay lui về mức $2$, bây giờ ta thử $x_2 \leftarrow 4$; và lựa chọn này cho phép ta đặt $x_3 \leftarrow 2$. Tuy nhiên, ta lại bị kẹt một lần nữa, ở mức $4$; và lần này ta phải lùi một mạch về tận mức $1$, bởi vì không còn lựa chọn hợp lệ nào nữa ở các mức $3$ và $2$. Lựa chọn kế tiếp $x_1 \leftarrow 2$, thật may mắn, dẫn tới một lời giải mà không gặp thêm mấy rắc rối, cụ thể là $x_1 x_2 x_3 x_4 = 2413$. Và thêm một lời giải nữa ($3142$) xuất hiện trước khi thuật toán kết thúc.

Hành vi của Thuật toán B được hình dung rất đẹp dưới dạng một cấu trúc cây, được gọi là cây tìm kiếm (search tree) hay *cây quay lui* (backtrack tree). Ví dụ, cây quay lui cho bài toán bốn quân hậu chỉ có đúng $17$ nút,

![Phương trình (4): Cây quay lui cho bài toán bốn quân hậu](../../assets/vol4b/eq_7_2_2_4_tree.png)

$$\tag{4}$$

tương ứng với $17$ lần bước B2 được thực hiện. Ở đây $x_l$ được hiển thị dưới dạng nhãn của một cạnh nối từ mức $l - 1$ xuống mức $l$ của cây. (Mức $l$ của thuật toán thực chất tương ứng với mức $l - 1$ của cây, bởi vì ta đã chọn cách biểu diễn các mẫu sử dụng chỉ số dưới từ $1$ đến $n$ thay vì từ $0$ đến $n - 1$ trong phần thảo luận này.) *Biên dạng* (profile) $(p_0, p_1, \dots, p_n)$ của cái cây cụ thể này — tức số lượng nút tại mỗi mức — là $(1, 4, 6, 4, 2)$; và ta thấy rằng số lượng lời giải, $p_n = p_4$, bằng $2$.

Hình 68 hiển thị cây tương ứng khi $n = 8$. Cây này có $2057$ nút, phân bố theo biên dạng $(1, 8, 42, 140, 344, 568, 550, 312, 92)$. Như vậy những phép cắt tỉa sớm do kỹ thuật quay lui mang lại đã cho phép chúng ta tìm ra toàn bộ $92$ lời giải bằng cách chỉ khảo sát có $0.01\%$ trong số $8^8 = 16,777,216$ dãy khả dĩ $x_1 \dots x_8$. (Và $8^8$ cũng chỉ chiếm có $0.38\%$ trong số $\binom{64}{8} = 4,426,165,368$ cách đặt tám quân hậu lên bàn cờ.)

<!-- [Vol. 4B | Book Page 32 | PDF Page 52] -->
<a id="page-32"></a>

![Hình 68. Bài toán đặt tám quân hậu không ăn nhau có cây quay lui này.](../../assets/vol4b/fig_68_eight_queens_tree.png)

**Hình 68.** Bài toán đặt tám quân hậu không ăn nhau có cây quay lui này.

Lưu ý rằng, trong trường hợp này, Thuật toán B dành phần lớn thời gian của nó ở vùng lân cận mức $5$ bên dưới nút gốc. Hành vi như vậy rất điển hình: Cây cho $n = 16$ quân hậu có $1,141,190,303$ nút, và biên dạng của nó là $(1, 16, 210, 2236, 19688, 141812, 838816, 3998456, 15324708, 46358876, 108478966, 193892860, 260303408, 253897632, 171158018, 72002088, 14772512)$, tập trung gần mức $12$.

### Cấu trúc dữ liệu

Lập trình quay lui thường được sử dụng khi cần phải khảo sát một cây khả năng *khổng lồ*. Do đó chúng ta muốn có thể kiểm tra tính chất $P_l$ nhanh nhất có thể ở bước B3.

Một cách để cài đặt Thuật toán B cho bài toán $n$ quân hậu là tránh dùng các cấu trúc dữ liệu phụ trợ và chỉ đơn giản thực hiện một loạt các phép so sánh tuần tự trong bước đó: “Liệu $x_l - x_j \in \{j - l, 0, l - j\}$ với một $j < l$ nào đó hay không?” Giả sử rằng ta phải truy cập bộ nhớ mỗi khi tham chiếu tới $x_j$, cho trước một giá trị thử $x_l$ nằm trong thanh ghi, một bản cài đặt như vậy thực hiện xấp xỉ $112$ tỷ lần truy cập bộ nhớ khi $n = 16$; tức là khoảng $98$ mem trên mỗi nút.

Chúng ta có thể làm tốt hơn bằng cách đưa vào ba mảng đơn giản. Tính chất $P_l$ trong (3) về bản chất nói rằng các số $x_k$ đôi một phân biệt, các số $x_k + k$ đôi một phân biệt, và các số $x_k - k$ cũng đôi một phân biệt. Do đó ta có thể sử dụng các mảng Boole phụ trợ $a_1 \dots a_n$, $b_1 \dots b_{2n-1}$, và $c_1 \dots c_{2n-1}$, trong đó $a_j$ có nghĩa là ‘có một $x_k = j$ nào đó’, $b_j$ có nghĩa là ‘có một $x_k + k - 1 = j$ nào đó’, và $c_j$ có nghĩa là ‘có một $x_k - k + n = j$ nào đó’. Các mảng đó có thể dễ dàng được cập nhật và hoàn tác cập nhật nếu ta tùy biến Thuật toán B như sau:

- **B1\*.** [Khởi tạo.] Đặt $a_1 \dots a_n \leftarrow 0 \dots 0$, $b_1 \dots b_{2n-1} \leftarrow 0 \dots 0$, $c_1 \dots c_{2n-1} \leftarrow 0 \dots 0$, và $l \leftarrow 1$.
- **B2\*.** [Đi vào mức $l$.] (Lúc này $P_{l-1}(x_1, \dots, x_{l-1})$ đang thỏa mãn.) Nếu $l > n$, thăm $x_1 x_2 \dots x_n$ và chuyển sang bước B5\*. Ngược lại đặt $t \leftarrow 1$.
- **B3\*.** [Thử $t$.] Nếu $a_t = 1$ hoặc $b_{t+l-1} = 1$ hoặc $c_{t-l+n} = 1$, chuyển sang bước B4\*. Ngược lại đặt $a_t \leftarrow 1$, $b_{t+l-1} \leftarrow 1$, $c_{t-l+n} \leftarrow 1$, $x_l \leftarrow t$, $l \leftarrow l + 1$, và chuyển sang bước B2\*.
- **B4\*.** [Thử lại.] Nếu $t < n$, đặt $t \leftarrow t + 1$ và quay lại bước B3\*.
- **B5\*.** [Quay lui.] Đặt $l \leftarrow l - 1$. Nếu $l > 0$, đặt $t \leftarrow x_l$, $c_{t-l+n} \leftarrow 0$, $b_{t+l-1} \leftarrow 0$, $a_t \leftarrow 0$, và quay lại bước B4\*. (Ngược lại thì dừng.) $\blacksquare$

Hãy chú ý cách bước B5\* hoàn tác một cách gọn gàng các phép cập nhật mà bước B3\* đã thực hiện, theo thứ tự ngược lại. Thứ tự ngược lại khi hoàn tác cập nhật là nét đặc trưng của các thuật toán quay lui,

<!-- [Vol. 4B | Book Page 33 | PDF Page 53] -->
<a id="page-33"></a>

mặc dù vẫn có một sự linh hoạt nhất định; chẳng hạn, ta có thể khôi phục $a_t$ trước $b_{t+l-1}$ và $c_{t-l+n}$, bởi vì các mảng đó độc lập với nhau.

Các mảng phụ trợ $a$, $b$, $c$ giúp việc kiểm tra tính chất $P_l$ ở đầu bước B3\* trở nên dễ dàng, nhưng ta cũng phải truy cập bộ nhớ khi cập nhật và hoàn tác cập nhật chúng. Liệu điều đó có làm ta tốn kém nhiều hơn lượng mà nó tiết kiệm được hay không? May mắn thay, câu trả lời là không: Thời gian chạy với $n = 16$ giảm xuống còn khoảng $34$ tỷ mem, xấp xỉ $30$ mem trên mỗi nút.

Hơn nữa, chúng ta có thể lưu giữ các vectơ bit $a$, $b$, $c$ hoàn toàn trong các thanh ghi, trên một máy tính có các thanh ghi 64-bit, giả sử rằng $n \le 32$. Khi đó sẽ chỉ có đúng hai lần truy cập bộ nhớ trên mỗi nút, cụ thể là để lưu $x_l \leftarrow t$ và sau đó để nạp lại $t \leftarrow x_l$. Tuy nhiên, sẽ cần đến khá nhiều phép tính toán bên trong thanh ghi.

### Phương pháp của Walker

Các chương trình từ thập niên 1950 của R. J. Walker đã tổ chức việc quay lui theo một cách hơi khác một chút. Thay vì để $x_l$ chạy qua tất cả các phần tử của $D_l$, ông tính toán và lưu trữ tập hợp
$$S_l \leftarrow \bigl\{ x \in D_l \bigm| P_l(x_1, \dots, x_{l-1}, x) \text{ thỏa mãn} \bigr\} \tag{5}$$
ngay khi đi vào mỗi nút tại mức $l$. Phép tính này thường có thể được thực hiện hiệu quả cùng một lúc cho tất cả các phần tử, thay vì làm từng phần tử một, bởi vì một số tính chất cắt tỉa cho phép kết hợp các bước mà nếu không sẽ phải lặp đi lặp lại cho từng $x \in D_l$. Về bản chất, ông đã sử dụng biến thể sau đây của Thuật toán B:

**Thuật toán W** (*Quay lui của Walker — Walker’s backtrack*). Cho trước các miền $D_k$ và các tính chất cắt tỉa $P_l$ như trên, thuật toán này thăm tất cả các dãy $x_1 x_2 \dots x_n$ thỏa mãn $P_n(x_1, x_2, \dots, x_n)$.

- **W1.** [Khởi tạo.] Đặt $l \leftarrow 1$, và khởi tạo các cấu trúc dữ liệu cần dùng về sau.
- **W2.** [Đi vào mức $l$.] (Lúc này $P_{l-1}(x_1, \dots, x_{l-1})$ đang thỏa mãn.) Nếu $l > n$, thăm $x_1 x_2 \dots x_n$ và chuyển sang bước W4. Ngược lại xác định tập hợp $S_l$ như trong (5).
- **W3.** [Thử tiến lên.] Nếu $S_l$ khác rỗng, đặt $x_l \leftarrow \min S_l$, cập nhật các cấu trúc dữ liệu để tạo thuận lợi cho việc tính $S_{l+1}$, đặt $l \leftarrow l + 1$, và chuyển sang bước W2.
- **W4.** [Quay lui.] Đặt $l \leftarrow l - 1$. Nếu $l > 0$, hoàn tác cập nhật các cấu trúc dữ liệu bằng cách hủy bỏ những thay đổi đã thực hiện ở bước W3, đặt $S_l \leftarrow S_l \setminus x_l$, và lùi về bước W3. $\blacksquare$

Walker đã áp dụng phương pháp này cho bài toán $n$ quân hậu bằng cách tính $S_l = U \setminus A_l \setminus B_l \setminus C_l$, trong đó $U = D_l = \{1, \dots, n\}$ và
$$A_l = \{x_j \mid 1 \le j < l\}, \quad B_l = \{x_j + j - l \mid 1 \le j < l\}, \quad C_l = \{x_j - j + l \mid 1 \le j < l\}. \tag{6}$$
Ông biểu diễn các tập hợp phụ trợ này bằng các vectơ bit $a$, $b$, $c$, tương tự như (nhưng khác với) các vectơ bit của Thuật toán B\* ở trên. Bài tập 10 chỉ ra rằng việc cập nhật ở bước W3 rất dễ dàng, bằng cách sử dụng các phép toán thao tác bit trên các số $n$-bit; hơn nữa, không cần phải hoàn tác cập nhật ở bước W4. Thời gian chạy tương ứng khi $n = 16$ hóa ra chỉ còn $9.1$ gigamem, hay $8$ mem trên mỗi nút.

Gọi $Q(n)$ là số lượng lời giải cho bài toán $n$ quân hậu. Khi đó ta có
$$\begin{array}{rccccccccccccccccc}
n = & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 \\
Q(n) = & 1 & 1 & 0 & 0 & 2 & 10 & 4 & 40 & 92 & 352 & 724 & 2680 & 14200 & 73712 & 365596 & 2279184 & 14772512
\end{array}$$
và các giá trị cho $n \le 11$ đã được tính toán một cách độc lập bởi nhiều người trong suốt thế kỷ mười chín. Các trường hợp nhỏ thì tương đối dễ; nhưng khi T. B. Sprague

<!-- [Vol. 4B | Book Page 34 | PDF Page 54] -->
<a id="page-34"></a>

hoàn tất việc tính toán $Q(11)$, ông đã nhận xét rằng “Đây là một công việc vô cùng nặng nhọc, và đã ngốn hết phần lớn thời gian rảnh rỗi của tôi trong suốt nhiều tháng trời. . . . Tôi hình dung rằng hầu như sẽ không thể nào thu được kết quả cho các bàn cờ lớn hơn, trừ phi có một số người cùng hợp tác trong công việc này.” [Xem *Proc. Edinburgh Math. Soc.* **17** (1899), 43–68; Sprague là chuyên gia tính toán bảo hiểm hàng đầu vào thời của ông.] Tuy nhiên, H. Onnen vẫn tiếp tục tính ra $Q(12) = 14,200$ — một kỳ tích tính tay đáng kinh ngạc — vào năm 1910. [Xem W. Ahrens, *Math. Unterhaltungen und Spiele* **2**, ấn bản thứ hai (1918), 344.]

Tất cả những kết quả gian khổ mới giành được này đã được xác nhận vào năm 1960 bởi R. J. Walker, sử dụng máy tính SWAC tại UCLA và phương pháp của bài tập 10. Walker cũng đã tính được $Q(13)$; nhưng ông không thể tiến xa hơn nữa với cỗ máy hiện có vào thời điểm đó. Bước tiếp theo, $Q(14)$, đã được tính bởi Michael D. Kennedy tại Đại học Tennessee vào năm 1963, sau khi trưng dụng một chiếc máy IBM 1620 trong suốt $120$ giờ đồng hồ. S. R. Bunch tính được $Q(15)$ vào năm 1974 tại Đại học Illinois, sử dụng khoảng hai giờ chạy máy trên hệ thống IBM System 360-75; sau đó J. R. Bitner tìm ra $Q(16)$ sau khoảng ba giờ trên cùng chiếc máy tính đó, nhưng với một phương pháp cải tiến.

Máy tính và các thuật toán tất nhiên vẫn tiếp tục trở nên tốt hơn, và những kết quả như vậy giờ đây thu được gần như tức thì. Do đó những giá trị ngày càng lớn hơn của $n$ nằm ở biên giới khám phá. Giá trị khổng lồ $Q(27) = 234,907,967,154,122,528$, được tìm thấy vào năm 2016 bởi Thomas B. Preußer và Matthias R. Engelhardt, có lẽ sẽ chưa bị vượt qua trong một thời gian khá dài! [Xem *J. Signal Processing Systems* **88** (2017), 185–201. Phép tính toán phân tán này đã chiếm dụng một cụm động gồm các thiết bị FPGA đa dạng trong suốt $383$ ngày; các thiết bị đó đã cung cấp tổng công suất đỉnh lên tới hơn $7000$ bộ giải phần cứng được thiết kế chuyên biệt để xử lý $2,024,110,796$ bài toán con độc lập.]

### Hoán vị và các cặp Langford

Mỗi lời giải $x_1 \dots x_n$ cho bài toán $n$ quân hậu đều là một hoán vị của $\{1, \dots, n\}$, và nhiều bài toán khác cũng dựa trên hoán vị. Quả thực, chúng ta đã từng thấy Thuật toán 7.2.1.2X, vốn là một thủ tục quay lui thanh lịch được thiết kế chuyên biệt cho những loại hoán vị đặc biệt. Khi thuật toán đó bắt đầu chọn giá trị của $x_l$, nó làm cho tất cả các phần tử thích hợp $\{1, 2, \dots, n\} \setminus \{x_1, \dots, x_{l-1}\}$ có thể được truy cập một cách thuận tiện trong một danh sách liên kết.

Chúng ta có thể hiểu sâu sắc hơn nữa về những cấu trúc dữ liệu như vậy bằng cách quay trở lại bài toán các cặp Langford, vốn đã được thảo luận ngay ở phần mở đầu Chương 7. Bài toán đó có thể được phát biểu lại thành tác vụ tìm tất cả các hoán vị của $\{1, 2, \dots, n\} \cup \{-1, -2, \dots, -n\}$ có tính chất là
$$x_j = k \quad \text{kéo theo} \quad x_{j+k+1} = -k, \qquad \text{với } 1 \le j \le 2n \text{ và } 1 \le k \le n. \tag{7}$$
Ví dụ, khi $n = 4$ có hai lời giải, cụ thể là $234\bar{2}1\bar{3}\bar{1}\bar{4}$ và $413\bar{1}2\bar{4}\bar{3}\bar{2}$. (Như thường lệ, ta thấy thuận tiện khi viết $\bar{1}$ thay cho $-1$, $\bar{2}$ thay cho $-2$, v.v.) Lưu ý rằng nếu $x = x_1 x_2 \dots x_{2n}$ là một lời giải, thì “đối ngẫu” của nó là $-x^R = (-x_{2n})\dots(-x_2)(-x_1)$ cũng là một lời giải.

Dưới đây là một bản điều chỉnh lấy cảm hứng từ bài toán Langford của Thuật toán 7.2.1.2X, với ký hiệu trước đây được sửa đổi đôi chút cho khớp với các Thuật toán B và W: Ta muốn duy trì các con trỏ $p_0 p_1 \dots p_n$ sao cho, nếu các số nguyên dương chưa xuất hiện trong $x_1 \dots x_{l-1}$ là $k_1 < k_2 < \cdots < k_t$ khi ta đang chọn $x_l$, thì ta có danh sách liên kết
$$p_0 = k_1, \quad p_{k_1} = k_2, \quad \dots, \quad p_{k_{t-1}} = k_t, \quad p_{k_t} = 0. \tag{8}$$
Một điều kiện như vậy hóa ra rất dễ duy trì.

<!-- [Vol. 4B | Book Page 35 | PDF Page 55] -->
<a id="page-35"></a>

**Thuật toán L** (*Các cặp Langford — Langford pairs*). Thuật toán này thăm tất cả các lời giải $x_1 \dots x_{2n}$ của (7) theo thứ tự từ điển, sử dụng các con trỏ $p_0 p_1 \dots p_n$ thỏa mãn (8), và đồng thời sử dụng một mảng phụ trợ $y_1 \dots y_{2n}$ cho việc quay lui.

- **L1.** [Khởi tạo.] Đặt $x_1 \dots x_{2n} \leftarrow 0 \dots 0$, $p_k \leftarrow k + 1$ với $0 \le k < n$, $p_n \leftarrow 0$, $l \leftarrow 1$.
- **L2.** [Đi vào mức $l$.] Đặt $k \leftarrow p_0$. Nếu $k = 0$, thăm $x_1 x_2 \dots x_{2n}$ và chuyển sang bước L5. Ngược lại đặt $j \leftarrow 0$, và trong khi $x_l < 0$ đặt $l \leftarrow l + 1$.
- **L3.** [Thử $x_l = k$.] (Tại thời điểm này ta có $k = p_j$.) Nếu $l + k + 1 > 2n$, chuyển sang bước L5. Ngược lại, nếu $x_{l+k+1} = 0$, đặt $x_l \leftarrow k$, $x_{l+k+1} \leftarrow -k$, $y_l \leftarrow j$, $p_j \leftarrow p_k$, $l \leftarrow l + 1$, và quay lại bước L2.
- **L4.** [Thử lại.] (Ta đã tìm thấy tất cả các lời giải bắt đầu bằng $x_1 \dots x_{l-1} k$ hoặc một thứ gì đó nhỏ hơn.) Đặt $j \leftarrow k$ và $k \leftarrow p_j$, sau đó chuyển sang bước L3 nếu $k \ne 0$.
- **L5.** [Quay lui.] Đặt $l \leftarrow l - 1$. Nếu $l > 0$ thực hiện như sau: Trong khi $x_l < 0$, đặt $l \leftarrow l - 1$. Sau đó đặt $k \leftarrow x_l$, $x_l \leftarrow 0$, $x_{l+k+1} \leftarrow 0$, $j \leftarrow y_l$, $p_j \leftarrow k$, và quay lại bước L4. Ngược lại thì kết thúc thuật toán. $\blacksquare$

Nghiên cứu kỹ lưỡng các bước này sẽ làm sáng tỏ cách mọi thứ ăn khớp với nhau một cách tuyệt đẹp. Lưu ý rằng, chẳng hạn, bước L3 loại bỏ $k$ khỏi danh sách liên kết (8) chỉ đơn giản bằng cách đặt $p_j \leftarrow p_k$. Bước đó cũng đồng thời đặt $x_{l+k+1} \leftarrow -k$, chiếu theo (7), để chúng ta có thể nhảy qua vị trí $l + k + 1$ khi gặp nó về sau ở bước L2.

Điểm mấu chốt của Thuật toán L là cách thức khá tinh tế mà qua đó bước L5 hoàn tác phép xóa bằng cách đặt $p_j \leftarrow k$. Con trỏ $p_k$ vẫn giữ nguyên liên kết thích hợp trỏ tới phần tử kế tiếp trong danh sách, *bởi vì $p_k$ không hề bị thay đổi bởi bất kỳ phép cập nhật nào diễn ra ở giữa*. (Hãy suy ngẫm về điều đó.) Đây chính là mầm mống của một ý tưởng có tên là “các liên kết nhảy múa” (dancing links) mà chúng ta sẽ khám phá trong Mục 7.2.2.1.

Để vẽ cây tìm kiếm tương ứng với một lần chạy Thuật toán L, ta có thể gán nhãn các cạnh bằng các lựa chọn dương của $x_l$ giống như đã làm trong (4), đồng thời gán nhãn các nút bằng bất kỳ giá trị âm nào đã được thiết lập từ trước mà bị bỏ qua ở bước L2. Chẳng hạn, cây cho $n = 4$ là

![Phương trình (9): Cây tìm kiếm cho các cặp Langford n=4](../../assets/vol4b/eq_7_2_2_9_langford_tree.png)

$$\tag{9}$$

Các lời giải xuất hiện ở độ sâu $n$ trong cây này, mặc dù chúng liên quan đến $2n$ giá trị $x_1 x_2 \dots x_{2n}$.

Thuật toán L đôi khi thực hiện những khởi đầu sai lầm và không nhận ra vấn đề cho đến khi đã thăm dò sâu hơn mức cần thiết. Lưu ý rằng giá trị $x_l = k$ chỉ có thể xuất hiện khi $l + k + 1 \le 2n$; do đó nếu ta vẫn chưa thấy $k$ vào lúc $l$ chạm tới $2n - k - 1$, ta *bắt buộc* phải chọn $x_l = k$. Ví dụ, nhánh $12\bar{1}$ trong (9) không cần phải theo đuổi nữa, bởi vì $4$ buộc phải xuất hiện trong $\{x_1, x_2, x_3\}$. Bài tập 20 giải thích cách tích hợp nguyên lý cắt tỉa này vào Thuật toán L. Khi $n = 17$, nó làm giảm số lượng nút trong cây tìm kiếm từ $1.29$ nghìn tỷ xuống còn $330$ tỷ,

<!-- [Vol. 4B | Book Page 36 | PDF Page 56] -->
<a id="page-36"></a>

và làm giảm thời gian chạy từ $25.0$ teramem xuống còn $8.1$ teramem. (Khối lượng công việc đã tăng từ $19.4$ mem mỗi nút lên $24.4$ mem mỗi nút, do các phép kiểm tra bổ sung để cắt tỉa, nhưng tổng thể vẫn giảm đi đáng kể.)

Hơn nữa, chúng ta có thể “phá vỡ tính đối xứng” bằng cách đảm bảo rằng ta không xem xét cả một lời giải lẫn đối ngẫu của nó. Ý tưởng này, được khai thác trong bài tập 21, làm giảm cây tìm kiếm xuống chỉ còn $160$ tỷ nút và chỉ tốn $3.94$ teramem — tức là $24.6$ mem mỗi nút.

### Các hình chữ nhật từ (Word rectangles)

Tiếp theo chúng ta hãy xem xét một bài toán nơi các miền tìm kiếm $D_l$ lớn hơn rất nhiều. Một *hình chữ nhật từ* $m \times n$ là một mảng gồm các từ có $n$ chữ cái\* mà các cột của nó là các từ có $m$ chữ cái. Ví dụ,
$$\begin{matrix}
\texttt{S} & \texttt{T} & \texttt{A} & \texttt{T} & \texttt{U} & \texttt{S} \\
\texttt{L} & \texttt{O} & \texttt{W} & \texttt{E} & \texttt{S} & \texttt{T} \\
\texttt{U} & \texttt{T} & \texttt{O} & \texttt{P} & \texttt{I} & \texttt{A} \\
\texttt{M} & \texttt{A} & \texttt{K} & \texttt{I} & \texttt{N} & \texttt{G} \\
\texttt{S} & \texttt{L} & \texttt{E} & \texttt{D} & \texttt{G} & \texttt{E}
\end{matrix} \tag{10}$$
là một hình chữ nhật từ $5 \times 6$ mà các cột của nó đều thuộc về $\texttt{WORDS}(5757)$, bộ sưu tập các từ có $5$ chữ cái trong Stanford GraphBase. Để tìm những mẫu như vậy, ta có thể giả sử rằng cột $l$ chứa từ có $5$ chữ cái phổ biến thứ $x_l$, trong đó $1 \le x_l \le 5757$ với $1 \le l \le 6$; do đó có $5757^6 = 36,406,369,848,837,732,146,649$ cách để chọn các cột. Trong (10) ta có $x_1 \dots x_6 = 1446\ 185\ 1021\ 2537\ 66\ 255$. Tất nhiên rất ít lựa chọn trong số đó mang lại các hàng phù hợp; nhưng hy vọng kỹ thuật quay lui sẽ giúp chúng ta tìm ra tất cả các lời giải trong một khoảng thời gian hợp lý.

Ta có thể thiết lập bài toán này cho Thuật toán B bằng cách lưu trữ các từ có $n$ chữ cái trong một cây tiền tố (trie — xem Mục 6.3), với một nút trie kích thước $26$ cho mỗi tiền tố dài $l$ chữ cái của một từ hợp lệ, $0 \le l \le n$.

Ví dụ, một cây trie như vậy cho $n = 6$ biểu diễn $15727$ từ bằng $23667$ nút. Tiền tố $\texttt{ST}$ tương ứng với nút số $260$, có $26$ mục là
$$(484, 0, 0, 0, 1589, 0, 0, 0, 2609, 0, 0, 0, 0, 0, 1280, 0, 0, 251, 0, 0, 563, 0, 0, 0, 1621, 0); \tag{11}$$
điều này có nghĩa là $\texttt{STA}$ là nút $484$, $\texttt{STE}$ là nút $1589$, $\dots$, $\texttt{STY}$ là nút $1621$, và không có từ $6$ chữ cái nào bắt đầu bằng $\texttt{STB}$, $\texttt{STC}$, $\dots$, $\texttt{STX}$, $\texttt{STZ}$. Một quy ước hơi khác một chút được sử dụng cho các tiền tố có độ dài $n - 1$; ví dụ, các mục cho nút $580$, ‘$\texttt{CORNE}$’, là
$$(3879, 0, 0, 3878, 0, 0, 0, 0, 0, 0, 0, 9602, 0, 0, 0, 0, 0, 171, 0, 5013, 0, 0, 0, 0, 0, 0), \tag{12}$$
nghĩa là $\texttt{CORNEA}$, $\texttt{CORNED}$, $\texttt{CORNEL}$, $\texttt{CORNER}$, và $\texttt{CORNET}$ được xếp hạng $3879$, $3878$, $9602$, $171$, và $5013$ trong danh sách các từ có $6$ chữ cái.

> \* Bất cứ khi nào các từ có năm chữ cái được sử dụng trong các ví dụ của cuốn sách này, chúng đều được lấy từ 5757 từ của Stanford GraphBase như đã giải thích ở đầu Chương 7. Các từ có độ dài khác được lấy từ *The Official SCRABBLE$^\circledR$ Players Dictionary*, ấn bản thứ tư (Hasbro, 2005), bởi vì những từ đó đã được đưa vào nhiều trò chơi máy tính phổ biến rộng rãi. Những từ như vậy đã được xếp hạng theo Kho ngữ liệu Quốc gia Anh (British National Corpus) năm 2007 — nơi từ ‘$\texttt{the}$’ xuất hiện $5,405,633$ lần và từ phổ biến kế tiếp, ‘$\texttt{of}$’, xuất hiện với tần suất bằng khoảng một nửa ($3,021,525$). Danh sách OSPD4 bao gồm lần lượt ($101$, $1004$, $4002$, $8887$, $15727$, $23958$, $29718$, $29130$, $22314$, $16161$, $11412$) từ có độ dài ($2$, $3$, $\dots$, $12$), trong đó có ($97$, $771$, $2451$, $4474$, $6910$, $8852$, $9205$, $8225$, $6626$, $4642$, $3061$) từ xuất hiện ít nhất sáu lần trong Kho ngữ liệu Quốc gia Anh.

<!-- [Vol. 4B | Book Page 37 | PDF Page 57] -->
<a id="page-37"></a>

Giả sử $x_1$ và $x_2$ xác định các từ-cột có $5$ chữ cái là $\texttt{SLUMS}$ và $\texttt{TOTAL}$ giống như trong (10). Khi đó cây trie cho ta biết rằng từ-cột kế tiếp $x_3$ phải có dạng $c_1 c_2 c_3 c_4 c_5$ trong đó $c_1 \in \{\texttt{A}, \texttt{E}, \texttt{I}, \texttt{O}, \texttt{R}, \texttt{U}, \texttt{Y}\}$, $c_2 \notin \{\texttt{E}, \texttt{H}, \texttt{J}, \texttt{K}, \texttt{Y}, \texttt{Z}\}$, $c_3 \in \{\texttt{E}, \texttt{M}, \texttt{O}, \texttt{T}\}$, $c_4 \notin \{\texttt{A}, \texttt{B}, \texttt{O}\}$, và $c_5 \in \{\texttt{A}, \texttt{E}, \texttt{I}, \texttt{O}, \texttt{U}, \texttt{Y}\}$. (Có $221$ từ như vậy.)

Gọi $a_{l1} \dots a_{lm}$ là các nút trie tương ứng với các tiền tố của $l$ cột đầu tiên của một lời giải bộ phận cho bài toán hình chữ nhật từ. Mảng phụ trợ này cho phép Thuật toán B tìm ra tất cả các lời giải, như được giải thích trong bài tập 24. Hóa ra có đúng $625,415$ hình chữ nhật từ $5 \times 6$ hợp lệ, chiếu theo quy ước của chúng ta; và phương pháp của bài tập 24 cần khoảng $19$ teramem tính toán để tìm ra tất cả chúng. Trên thực tế, biên dạng của cây tìm kiếm là
$$(1,\ 5757,\ 2458830,\ 360728099,\ 579940198,\ 29621728,\ 625415), \tag{13}$$
chỉ ra rằng, chẳng hạn, chỉ có $360,728,099$ trong số $5757^3 = 190,804,533,093$ lựa chọn cho $x_1 x_2 x_3$ sẽ dẫn tới các tiền tố hợp lệ của những từ có $6$ chữ cái.

Nếu khéo léo, thời gian chạy của bài tập 24 có thể được giảm đi đáng kể, một khi ta nhận ra rằng mỗi nút của cây tìm kiếm với $1 \le l \le n$ đều đòi hỏi phải kiểm tra $5757$ khả năng cho $x_l$ ở bước B3. Nếu ta xây dựng một cấu trúc dữ liệu tinh vi hơn cho các từ có $5$ chữ cái, sao cho việc duyệt qua tất cả các từ có một chữ cái cụ thể nằm ở một vị trí cụ thể trở nên dễ dàng, thì ta có thể tinh chỉnh thuật toán để số lượng khả năng trung bình trên mỗi mức cần phải khảo sát chỉ còn lại là
$$(5757.0,\ 1697.9,\ 844.1,\ 273.5,\ 153.5,\ 100.8); \tag{14}$$
tổng thời gian chạy khi đó tụt xuống chỉ còn $1.15$ teramem. Bài tập 25 trình bày chi tiết. Và bài tập 28 thảo luận một phương pháp thậm chí còn nhanh hơn nữa.

### Mã không dấu phẩy (Commafree codes)

Ví dụ tiếp theo của chúng ta hoàn toàn làm việc với các từ có *bốn* chữ cái. Nhưng nó không hề tục tĩu; đó là một câu hỏi đầy lôi cuốn của lý thuyết mã hóa. Bài toán đặt ra là tìm một tập hợp các từ mã có bốn chữ cái sao cho chúng có thể được giải mã ngay cả khi ta không đặt khoảng trắng hay các dấu phân cách khác ở giữa chúng. Nếu ta lấy bất kỳ thông điệp nào được tạo thành từ các xâu trong tập hợp đó bằng cách chỉ đơn giản ghép nối chúng lại với nhau, $\texttt{likethis}$, và nếu ta nhìn vào bảy chữ cái liên tiếp bất kỳ $\dots x_1 x_2 x_3 x_4 x_5 x_6 x_7 \dots$, thì có đúng một trong bốn xâu con bốn chữ cái $x_1 x_2 x_3 x_4$, $x_2 x_3 x_4 x_5$, $x_3 x_4 x_5 x_6$, $x_4 x_5 x_6 x_7$ sẽ là một từ mã. Một cách tương đương, nếu $x_1 x_2 x_3 x_4$ và $x_5 x_6 x_7 x_8$ là các từ mã, thì $x_2 x_3 x_4 x_5$ và $x_3 x_4 x_5 x_6$ và $x_4 x_5 x_6 x_7$ không phải là từ mã. (Ví dụ, $\texttt{iket}$ không phải là từ mã.) Một tập hợp như vậy được gọi là một “mã không dấu phẩy” (commafree code) hay một “mã khối tự đồng bộ” (self-synchronizing block code) có độ dài bốn.

Mã không dấu phẩy đã được giới thiệu bởi F. H. C. Crick, J. S. Griffith, và L. E. Orgel [*Proc. National Acad. Sci.* **43** (1957), 416–421], và được nghiên cứu sâu hơn bởi S. W. Golomb, B. Gordon, và L. R. Welch [*Canadian Journal of Mathematics* **10** (1958), 202–209], những người đã xem xét trường hợp tổng quát của bảng chữ cái gồm $m$ chữ cái và các từ có $n$ chữ cái. Họ đã xây dựng được các mã không dấu phẩy tối ưu cho mọi $m$ khi $n = 2$, $3$, $5$, $7$, $9$, $11$, $13$, và $15$; và các mã tối ưu cho mọi $m$ sau đó cũng đã được tìm thấy cho $n = 17$, $19$, $21$, $\dots$ (xem bài tập 37). Chúng ta sẽ tập trung sự chú ý vào trường hợp bốn chữ cái tại đây ($n = 4$), một phần vì trường hợp đó vẫn còn rất xa mới được giải quyết trọn vẹn, nhưng chủ yếu là vì tác vụ tìm kiếm những mã như vậy mang tính giáo dục đặc biệt cao. Quả thực, phần thảo luận của chúng ta sẽ dẫn dắt ta một cách tự nhiên tới việc thấu hiểu một số kỹ thuật có ý nghĩa quan trọng đối với lập trình quay lui nói chung.

<!-- [Vol. 4B | Book Page 38 | PDF Page 58] -->
<a id="page-38"></a>

Để bắt đầu, ta có thể thấy ngay lập tức rằng một từ mã không dấu phẩy không thể có tính “tuần hoàn”, giống như $\texttt{dodo}$ hay $\texttt{gaga}$. Một xâu như vậy đã tự xuất hiện bên trong hai bản sao liền kề của chính nó. Do đó chúng ta bị giới hạn ở các xâu *không tuần hoàn* (aperiodic) giống như $\texttt{item}$, mà số lượng của chúng là $m^4 - m^2$. Lưu ý thêm rằng nếu $\texttt{item}$ đã được chọn, ta không được phép đưa vào bất kỳ phép dịch vòng quanh nào của nó là $\texttt{temi}$, $\texttt{emit}$, hay $\texttt{mite}$, bởi vì tất cả chúng đều xuất hiện bên trong $\texttt{itemitem}$. Do đó số lượng từ mã tối đa trong mã không dấu phẩy của chúng ta không thể vượt quá $(m^4 - m^2)/4$.

Ví dụ, hãy xét trường hợp nhị phân, $m = 2$, khi giá trị tối đa này bằng $3$. Liệu chúng ta có thể chọn ra ba “từ” bốn-bit, mỗi từ lấy từ một trong các lớp dịch vòng
$$\begin{aligned}
[0001] &= \{0001, 0010, 0100, 1000\}, \\
[0011] &= \{0011, 0110, 1100, 1001\}, \\
[0111] &= \{0111, 1110, 1101, 1011\},
\end{aligned} \tag{15}$$
sao cho mã thu được là không dấu phẩy hay không? Có: Một lời giải trong trường hợp này đơn giản là chọn từ nhỏ nhất trong mỗi lớp, cụ thể là $0001$, $0011$, và $0111$. (Những độc giả tinh ý sẽ nhớ lại rằng chúng ta đã nghiên cứu từ nhỏ nhất trong lớp dịch vòng của *bất kỳ* xâu không tuần hoàn nào trong Mục 7.2.1.1, nơi những từ như vậy được gọi là *các xâu nguyên tố* (prime strings) và nơi một số tính chất đáng kinh ngạc của các xâu nguyên tố đã được chứng minh.)

Tuy nhiên, mẹo đó không hoạt động khi $m = 3$, khi có $(81 - 9)/4 = 18$ lớp dịch vòng. Khi ấy ta không thể đưa vào $1112$ sau khi đã chọn $0001$ và $0011$. Quả thực, một bộ mã chứa $0001$ và $1112$ không thể chứa $0011$ maupun $0111$.

Chúng ta có thể quay lui một cách có hệ thống qua $18$ mức, chọn $x_1$ trong $[0001]$ và $x_2$ trong $[0011]$, v.v., và loại bỏ mỗi $x_l$ giống như trong Thuật toán B bất cứ khi nào ta phát hiện ra rằng $\{x_1, x_2, \dots, x_l\}$ không phải là mã không dấu phẩy. Ví dụ, nếu $x_1 = 0010$ và ta thử $x_2 = 1001$, cách tiếp cận này sẽ quay lui bởi vì $x_1$ xuất hiện bên trong $x_2 x_1$.

Nhưng một chiến lược ngây thơ thuộc kiểu đó, vốn chỉ nhận ra thất bại sau khi một lựa chọn tồi đã được thực hiện, có thể được cải thiện rất nhiều. Nếu đủ khéo léo, lẽ ra chúng ta đã có thể nhìn trước một chút, và ngay từ đầu thậm chí chẳng bao giờ thèm xét đến lựa chọn $x_2 = 1001$. Quả thực, sau khi chọn $x_1 = 0010$, ta có thể tự động loại trừ *tất cả* các từ tiếp theo có dạng $\ast 001$, chẳng hạn như $2001$ khi $m \ge 3$ và $3001$ khi $m \ge 4$.

Việc cắt tỉa thậm chí còn tốt hơn nữa nếu, chẳng hạn, ta đã chọn $x_1 = 0001$ và $x_2 = 0011$. Khi đó ta có thể ngay lập tức loại bỏ tất cả các từ có dạng $1\ast\ast\ast$ hoặc $\ast\ast\ast 0$, bởi vì $x_1 1\ast\ast\ast$ chứa $x_2$ và $\ast\ast\ast 0 x_2$ chứa $x_1$. Ngay lúc đó ta đã có thể suy ra, trong trường hợp $m \ge 3$, rằng các lớp $[0002]$, $[0021]$, $[0111]$, $[0211]$, và $[1112]$ *bắt buộc* phải được đại diện bởi $0002$, $0021$, $0111$, $0211$, và $2111$ tương ứng; từng khả năng trong số ba khả năng còn lại ở những lớp đó đều đã bị xóa sổ!

Như vậy chúng ta thấy được sự đáng giá của một cơ chế nhìn trước (lookahead mechanism).

### Sắp thứ tự động các lựa chọn (Dynamic ordering of choices)

Hơn nữa, chúng ta có thể thấy từ ví dụ này rằng không phải lúc nào cũng tốt nếu cứ chọn $x_1$, rồi $x_2$, rồi $x_3$, và cứ thế tiếp tục khi cố gắng thỏa mãn một tính chất tổng quát $P_n(x_1, x_2, \dots, x_n)$ trong bối cảnh của Thuật toán B. Có thể cây tìm kiếm sẽ nhỏ hơn rất nhiều nếu đầu tiên ta chọn $x_5$, chẳng hạn, và sau đó chuyển sang một biến $x_j$ nào khác, tùy thuộc vào giá trị cụ thể của $x_5$ vừa được chọn. Một số thứ tự có thể có tính chất cắt tỉa tốt hơn hẳn so với những thứ tự khác, và mỗi nhánh của cây đều tự do chọn các biến của nó theo bất kỳ thứ tự mong muốn nào.

<!-- [Vol. 4B | Book Page 39 | PDF Page 59] -->
<a id="page-39"></a>

Quả thực, bài toán mã hóa không dấu phẩy cho các bộ $4$ tam phân của chúng ta không hề áp đặt bất kỳ thứ tự cụ thể nào cho $18$ lớp để có khả năng giữ cho cây tìm kiếm nhỏ. Do đó, thay vì gọi những lựa chọn đó là $x_1$, $x_2$, $\dots$, $x_{18}$, sẽ tốt hơn nếu định danh chúng bằng tên của các lớp khác nhau, cụ thể là $x_{0001}$, $x_{0002}$, $x_{0011}$, $x_{0012}$, $x_{0021}$, $x_{0022}$, $x_{0102}$, $x_{0111}$, $x_{0112}$, $x_{0121}$, $x_{0122}$, $x_{0211}$, $x_{0212}$, $x_{0221}$, $x_{0222}$, $x_{1112}$, $x_{1122}$, $x_{1222}$. (Thuật toán 7.2.1.1F là một cách tốt để sinh ra những cái tên đó.) Tại mỗi nút của cây tìm kiếm, khi đó ta có thể chọn một biến thuận tiện để phân nhánh, dựa trên các lựa chọn trước đó. Sau khi bắt đầu với $x_{0001} \leftarrow 0001$ ở mức $1$, ta có thể quyết định thử $x_{0011} \leftarrow 0011$ ở mức $2$; và sau đó, như chúng ta đã thấy, các lựa chọn $x_{0002} \leftarrow 0002$, $x_{0021} \leftarrow 0021$, $x_{0111} \leftarrow 0111$, $x_{0211} \leftarrow 0211$, và $x_{1112} \leftarrow 2111$ là bắt buộc (forced), nên ta cần thực hiện chúng ở các mức từ $3$ đến $7$.

Hơn nữa, sau khi những nước đi bắt buộc đó được thực hiện, hóa ra chúng không ép buộc thêm bất kỳ nước đi nào khác nữa. Nhưng sẽ chỉ còn lại hai lựa chọn cho $x_{0012}$, trong khi $x_{0122}$ có tới ba lựa chọn. Do đó có lẽ sẽ khôn ngoan hơn nếu phân nhánh trên $x_{0012}$ thay vì trên $x_{0122}$ tại mức $8$. (Nhân tiện, cũng hóa ra là *không* tồn tại mã không dấu phẩy nào có độ dài $(m^4 - m^2)/4$ với $x_{0001} = 0001$ và $x_{0011} = 0011$, *ngoại trừ* khi $m = 2$.)

Rất dễ để điều chỉnh các Thuật toán B và W nhằm cho phép sắp thứ tự động. Mỗi nút của cây tìm kiếm có thể được cấp một “khung” (frame) trong đó ta ghi lại biến đang được thiết lập và lựa chọn đã được thực hiện. Lựa chọn biến và giá trị này có thể được gọi là một “nước đi” (move) được thực hiện bởi thủ tục quay lui.

Việc sắp thứ tự động cũng có thể hữu ích cả sau khi quá trình quay lui đã diễn ra. Nếu ta tiếp tục ví dụ ở trên, nơi $x_{0001} = 0001$ và ta đã khám phá hết mọi trường hợp trong đó $x_{0011} = 0011$, ta không hề có nghĩa vụ phải tiếp tục bằng cách thử một giá trị khác cho $x_{0011}$. Ta thực sự muốn ghi nhớ rằng $0011$ không còn được coi là hợp lệ nữa, cho đến khi $x_{0001}$ thay đổi; nhưng ta có thể quyết định khám phá tiếp một trường hợp chẳng hạn như $x_{0002} \leftarrow 2000$ tại mức $2$. Trên thực tế, $x_{0002} = 2000$ nhanh chóng được thấy là bất khả thi khi có mặt $0001$ (xem bài tập 39). Một lựa chọn thậm chí còn hiệu quả hơn ở mức $2$ hóa ra là $x_{0012} \leftarrow 0012$, bởi vì nhánh đó ngay lập tức ép buộc $x_{0002} \leftarrow 0002$, $x_{0022} \leftarrow 0022$, $x_{0122} \leftarrow 0122$, $x_{0222} \leftarrow 0222$, $x_{1222} \leftarrow 1222$, và $x_{0011} \leftarrow 1001$.

### Cấp phát tuần tự tái luận (Sequential allocation redux)

Việc lựa chọn một biến và giá trị để phân nhánh là một sự đánh đổi tinh tế. Chúng ta không muốn dành nhiều thời gian cho việc lập kế hoạch hơn lượng thời gian mà ta sẽ tiết kiệm được nhờ có một kế hoạch tốt.

Nếu muốn hưởng lợi từ việc sắp thứ tự động, chúng ta sẽ cần những cấu trúc dữ liệu hiệu quả giúp dẫn tới các quyết định tốt mà không cần phải cân nhắc quá nhiều. Mặt khác, các cấu trúc dữ liệu tinh vi cần phải được cập nhật mỗi khi ta phân nhánh sang một mức mới, và chúng cần phải được hoàn tác cập nhật mỗi khi ta quay trở về từ mức đó. Thuật toán L minh họa một cơ chế hiệu quả dựa trên danh sách liên kết; nhưng các danh sách được cấp phát tuần tự thường thậm chí còn hấp dẫn hơn, bởi vì chúng thân thiện với bộ nhớ đệm (cache-friendly) và đòi hỏi ít lần truy cập bộ nhớ hơn.

Vậy hãy giả sử rằng chúng ta muốn biểu diễn một tập hợp các mục dưới dạng một danh sách tuần tự không có thứ tự. Danh sách bắt đầu tại một ô nhớ được trỏ tới bởi $\texttt{HEAD}$, và $\texttt{TAIL}$ trỏ tới ngay sau phần tử cuối cùng của danh sách. Ví dụ,

![Phương trình (16): Danh sách tuần tự không thứ tự với HEAD và TAIL](../../assets/vol4b/eq_7_2_2_16_seq_list.png)

$$\tag{16}$$

<!-- [Vol. 4B | Book Page 40 | PDF Page 60] -->
<a id="page-40"></a>

là một cách để biểu diễn tập hợp $\{1, 3, 4, 9\}$. Số lượng mục hiện có trong tập hợp là $\texttt{TAIL} - \texttt{HEAD}$; như vậy $\texttt{TAIL} = \texttt{HEAD}$ khi và chỉ khi danh sách rỗng. Nếu muốn chèn một mục mới $x$, khi đã biết rằng $x$ chưa có mặt trong danh sách, ta chỉ việc đặt
$$\texttt{MEM}[\texttt{TAIL}] \leftarrow x, \qquad \texttt{TAIL} \leftarrow \texttt{TAIL} + 1. \tag{17}$$
Ngược lại, nếu $\texttt{HEAD} \le \texttt{P} < \texttt{TAIL}$, ta có thể dễ dàng xóa $\texttt{MEM}[\texttt{P}]$:
$$\texttt{TAIL} \leftarrow \texttt{TAIL} - 1; \qquad \text{nếu } \texttt{P} \ne \texttt{TAIL}, \text{ đặt } \texttt{MEM}[\texttt{P}] \leftarrow \texttt{MEM}[\texttt{TAIL}]. \tag{18}$$
(Chúng ta đã ngầm giả sử trong (17) rằng $\texttt{MEM}[\texttt{TAIL}]$ luôn sẵn sàng để sử dụng bất cứ khi nào một mục mới được chèn vào. Bằng không ta sẽ phải kiểm tra hiện tượng tràn bộ nhớ.)

Chúng ta không thể xóa một mục khỏi một danh sách mà không biết vị trí $\texttt{MEM}$ của nó. Do đó ta sẽ thường muốn duy trì một “danh sách ngược” (inverse list), giả sử rằng mọi mục $x$ đều nằm trong phạm vi $0 \le x < M$. Ví dụ, (16) trở thành như sau, nếu $M = 10$:

![Phương trình (19): Danh sách tuần tự với danh sách ngược IHEAD](../../assets/vol4b/eq_7_2_2_19_inv_list.png)

$$\tag{19}$$

(Các ô tô xám có nội dung không xác định.) Với cách thiết lập này, phép chèn (17) trở thành
$$\texttt{MEM}[\texttt{TAIL}] \leftarrow x, \qquad \texttt{MEM}[\texttt{IHEAD} + x] \leftarrow \texttt{TAIL}, \qquad \texttt{TAIL} \leftarrow \texttt{TAIL} + 1, \tag{20}$$
và $\texttt{TAIL}$ sẽ không bao giờ vượt quá $\texttt{HEAD} + M$. Tương tự, phép xóa $x$ trở thành
$$\begin{aligned}
\texttt{P} &\leftarrow \texttt{MEM}[\texttt{IHEAD} + x], \qquad \texttt{TAIL} \leftarrow \texttt{TAIL} - 1; \\
&\text{nếu } \texttt{P} \ne \texttt{TAIL}, \text{ đặt } y \leftarrow \texttt{MEM}[\texttt{TAIL}],\ \texttt{MEM}[\texttt{P}] \leftarrow y,\ \texttt{MEM}[\texttt{IHEAD} + y] \leftarrow \texttt{P}.
\end{aligned} \tag{21}$$
Ví dụ, sau khi xóa ‘$9$’ khỏi (19) ta sẽ thu được kết quả này:

![Phương trình (22): Danh sách tuần tự sau khi xóa 9](../../assets/vol4b/eq_7_2_2_22_del9.png)

$$\tag{22}$$

Trong những tình huống phức tạp hơn, chúng ta còn muốn kiểm tra xem một mục $x$ cho trước có đang hiện diện hay không. Nếu vậy, ta có thể lưu giữ thêm thông tin trong danh sách ngược. Một biến thể đặc biệt hữu ích nảy sinh khi danh sách bắt đầu tại $\texttt{IHEAD}$ chứa một hoán vị *đầy đủ* của các giá trị $\{\texttt{HEAD}, \texttt{HEAD} + 1, \dots, \texttt{HEAD} + M - 1\}$, và các ô nhớ bắt đầu tại $\texttt{HEAD}$ chứa hoán vị ngược của nó — mặc dù chỉ có $\texttt{TAIL} - \texttt{HEAD}$ phần tử đầu tiên của danh sách đó được coi là “đang hoạt động” (active).

Ví dụ, trong bài toán mã không dấu phẩy của chúng ta với $m = 3$, ta có thể bắt đầu bằng cách đặt các mục đại diện cho $M = 18$ lớp dịch vòng $[0001]$, $[0002]$, $\dots$, $[1222]$ vào các ô nhớ từ $\texttt{HEAD}$ đến $\texttt{HEAD} + 17$. Ban đầu tất cả chúng đều đang hoạt động, với $\texttt{TAIL} = \texttt{HEAD} + 18$ và $\texttt{MEM}[\texttt{IHEAD} + c] = \texttt{HEAD} + c$ cho $0 \le c < 18$. Sau đó bất cứ khi nào ta quyết định chọn một từ mã cho lớp $c$, ta xóa $c$ khỏi danh sách đang hoạt động

<!-- [Vol. 4B | Book Page 41 | PDF Page 61] -->
<a id="page-41"></a>

bằng cách sử dụng một phiên bản nâng cấp của (21) có khả năng duy trì các hoán vị đầy đủ:
$$\begin{aligned}
\texttt{P} &\leftarrow \texttt{MEM}[\texttt{IHEAD} + c], \qquad \texttt{TAIL} \leftarrow \texttt{TAIL} - 1; \\
&\text{nếu } \texttt{P} \ne \texttt{TAIL}, \text{ đặt } y \leftarrow \texttt{MEM}[\texttt{TAIL}], \quad \texttt{MEM}[\texttt{TAIL}] \leftarrow c, \quad \texttt{MEM}[\texttt{P}] \leftarrow y, \\
&\phantom{\text{nếu } \texttt{P} \ne \texttt{TAIL}, \text{ đặt }} \texttt{MEM}[\texttt{IHEAD} + c] \leftarrow \texttt{TAIL}, \quad \texttt{MEM}[\texttt{IHEAD} + y] \leftarrow \texttt{P}.
\end{aligned} \tag{23}$$
Về sau, sau khi quay lui về một trạng thái mà tại đó ta một lần nữa muốn $c$ được coi là đang hoạt động, ta chỉ việc đặt $\texttt{TAIL} \leftarrow \texttt{TAIL} + 1$, bởi vì $c$ đã nằm sẵn đúng vị trí rồi! (Kỹ thuật cấu trúc dữ liệu này được gọi là *biểu diễn tập thưa* — sparse-set representation; xem P. Briggs và L. Torczon, *ACM Letters Prog. Lang. and Syst.* **2** (1993), 59–69.)

### Các danh sách cho bài toán không dấu phẩy

Tác vụ tìm tất cả các mã không dấu phẩy bốn chữ cái có độ dài cực đại không hề khó khi $m = 3$ và chỉ liên quan đến $18$ lớp dịch vòng. Nhưng nó đã trở nên đầy thách thức ngay khi $m = 4$, bởi vì lúc đó chúng ta phải xử lý tới $(4^4 - 4^2)/4 = 60$ lớp. Do đó ta sẽ muốn suy nghĩ thật kỹ lưỡng khi cố gắng thiết lập nó cho việc quay lui.

Các kịch bản ví dụ cho $m = 3$ đã xét ở trên gợi ý rằng chúng ta sẽ lặp đi lặp lại việc muốn biết câu trả lời cho những câu hỏi đại loại như, “Có bao nhiêu từ có dạng $02\ast\ast$ hiện vẫn còn khả dụng để lựa chọn làm từ mã?” Các cấu trúc dữ liệu dư thừa, được định hướng cho các truy vấn thuộc kiểu đó, dường như là điều cần thiết. May mắn thay, chúng ta sẽ thấy rằng có một cách rất đẹp để cung cấp chúng, sử dụng các danh sách tuần tự như trong (19)–(23).

Trong Thuật toán C dưới đây, mỗi từ trong số $m^4$ từ bốn chữ cái được gán một trong ba trạng thái khả dĩ trong suốt quá trình tìm kiếm các mã không dấu phẩy. Một từ có màu *xanh lá* (green) nếu nó là một phần của tập hợp các từ mã dự kiến hiện tại. Nó có màu *đỏ* (red) nếu hiện tại nó không còn là ứng cử viên cho vị trí đó nữa, hoặc bởi vì nó không tương thích với các từ màu xanh lá hiện có, hoặc bởi vì thuật toán đã khảo sát xong tất cả các kịch bản mà trong đó nó có màu xanh lá khi có mặt các từ kia. Mọi từ khác đều có màu *xanh lam* (blue), và ở trạng thái lấp lửng chờ định đoạt; thuật toán có thể quyết định hoặc không quyết định biến nó thành màu đỏ hay màu xanh lá. Tất cả các từ ban đầu đều có màu xanh lam — ngoại trừ $m^2$ từ tuần hoàn, vốn mang màu đỏ vĩnh viễn.

Chúng ta sẽ sử dụng chữ cái Hy Lạp $\alpha$ để đại diện cho giá trị nguyên của một từ bốn chữ cái $x$ trong hệ cơ số $m$. Ví dụ, nếu $m = 3$ và nếu $x$ là từ $0102$, thì $\alpha = (0102)_3 = 11$. Trạng thái hiện tại của từ $x$ được lưu giữ trong $\texttt{MEM}[\alpha]$, sử dụng một trong các mã nội bộ tùy ý là $2$ ($\texttt{GREEN}$), $0$ ($\texttt{RED}$), hoặc $1$ ($\texttt{BLUE}$).

Đặc điểm quan trọng nhất của thuật toán là *mọi từ màu xanh lam $x = x_1 x_2 x_3 x_4$ đều có tiềm năng hiện diện trong bảy danh sách khác nhau*, được gọi là $\texttt{P1}(x)$, $\texttt{P2}(x)$, $\texttt{P3}(x)$, $\texttt{S1}(x)$, $\texttt{S2}(x)$, $\texttt{S3}(x)$, và $\texttt{CL}(x)$, trong đó

- $\texttt{P1}(x)$, $\texttt{P2}(x)$, $\texttt{P3}(x)$ là các từ màu xanh lam khớp với mẫu $x_1\ast\ast\ast$, $x_1 x_2\ast\ast$, $x_1 x_2 x_3\ast$;
- $\texttt{S1}(x)$, $\texttt{S2}(x)$, $\texttt{S3}(x)$ là các từ màu xanh lam khớp với mẫu $\ast\ast\ast x_4$, $\ast\ast x_3 x_4$, $\ast x_2 x_3 x_4$;
- $\texttt{CL}(x)$ chứa các từ màu xanh lam trong $\{x_1 x_2 x_3 x_4, x_2 x_3 x_4 x_1, x_3 x_4 x_1 x_2, x_4 x_1 x_2 x_3\}$.

Bảy danh sách này bắt đầu lần lượt tại các vị trí $\texttt{MEM}$ là $\texttt{P1OFF} + p_1(\alpha)$, $\texttt{P2OFF} + p_2(\alpha)$, $\texttt{P3OFF} + p_3(\alpha)$, $\texttt{S1OFF} + s_1(\alpha)$, $\texttt{S2OFF} + s_2(\alpha)$, $\texttt{S3OFF} + s_3(\alpha)$, và $\texttt{CLOFF} + 4\mathit{cl}(\alpha)$; ở đây $(\texttt{P1OFF}, \texttt{P2OFF}, \texttt{P3OFF}, \texttt{S1OFF}, \texttt{S2OFF}, \texttt{S3OFF}, \texttt{CLOFF})$ lần lượt bằng $(2m^4, 5m^4, 8m^4, 11m^4, 14m^4, 17m^4, 20m^4)$. Ta định nghĩa $p_1((x_1 x_2 x_3 x_4)_m) = (x_1 000)_m$, $p_2((x_1 x_2 x_3 x_4)_m) = (x_1 x_2 00)_m$, $p_3((x_1 x_2 x_3 x_4)_m) = (x_1 x_2 x_3 0)_m$; và $s_1((x_1 x_2 x_3 x_4)_m) = (x_4 000)_m$, $s_2((x_1 x_2 x_3 x_4)_m) = (x_3 x_4 00)_m$, $s_3((x_1 x_2 x_3 x_4)_m) = (x_2 x_3 x_4 0)_m$; và cuối cùng $\mathit{cl}((x_1 x_2 x_3 x_4)_m)$ là một con số nội bộ, nằm giữa $0$ và

<!-- [Vol. 4B | Book Page 42 | PDF Page 62] -->
<a id="page-42"></a>

**Bảng 1**
CÁC DANH SÁCH ĐƯỢC SỬ DỤNG BỞI THUẬT TOÁN C ($m = 2$), KHI ĐI VÀO MỨC 1
$$\scriptsize\begin{array}{r|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|l}
\multicolumn{1}{r}{} & \multicolumn{1}{c}{\texttt{0}} & \multicolumn{1}{c}{\texttt{1}} & \multicolumn{1}{c}{\texttt{2}} & \multicolumn{1}{c}{\texttt{3}} & \multicolumn{1}{c}{\texttt{4}} & \multicolumn{1}{c}{\texttt{5}} & \multicolumn{1}{c}{\texttt{6}} & \multicolumn{1}{c}{\texttt{7}} & \multicolumn{1}{c}{\texttt{8}} & \multicolumn{1}{c}{\texttt{9}} & \multicolumn{1}{c}{\texttt{a}} & \multicolumn{1}{c}{\texttt{b}} & \multicolumn{1}{c}{\texttt{c}} & \multicolumn{1}{c}{\texttt{d}} & \multicolumn{1}{c}{\texttt{e}} & \multicolumn{1}{c}{\texttt{f}} & \\ \cline{2-17}
\texttt{0} & \texttt{RED} & \texttt{BLUE} & \texttt{BLUE} & \texttt{BLUE} & \texttt{RED} & \texttt{RED} & \texttt{BLUE} & \texttt{BLUE} & \texttt{RED} & \texttt{BLUE} & \texttt{RED} & \texttt{BLUE} & \texttt{BLUE} & \texttt{BLUE} & \texttt{BLUE} & \texttt{RED} & \\ \cline{2-17}
\texttt{10} & & \texttt{20} & \texttt{21} & \texttt{22} & & & \texttt{23} & \texttt{24} & & \texttt{29} & & \texttt{2c} & \texttt{28} & \texttt{2b} & \texttt{2a} & & \\
\texttt{20} & 0001 & 0010 & 0011 & 0110 & 0111 & & & & 1100 & 1001 & 1110 & 1101 & 1011 & & & & \texttt{P1} \\
\texttt{30} & \texttt{25} & & & & & & & & \texttt{2d} & & & & & & & & \\ \cline{2-17}
\texttt{40} & & \texttt{50} & \texttt{51} & \texttt{52} & & & \texttt{54} & \texttt{55} & & \texttt{58} & & \texttt{59} & \texttt{5c} & \texttt{5e} & \texttt{5d} & & \\
\texttt{50} & 0001 & 0010 & 0011 & & 0110 & 0111 & & & 1001 & 1011 & & & 1100 & 1110 & 1101 & & \texttt{P2} \\
\texttt{60} & \texttt{53} & & & & \texttt{56} & & & & \texttt{5a} & & & & \texttt{5f} & & & & \\ \cline{2-17}
\texttt{70} & & \texttt{80} & \texttt{82} & \texttt{83} & & & \texttt{86} & \texttt{87} & & \texttt{88} & & \texttt{8a} & \texttt{8c} & \texttt{8d} & \texttt{8e} & & \\
\texttt{80} & 0001 & & 0010 & 0011 & & & 0110 & 0111 & 1001 & & 1011 & & 1100 & 1101 & 1110 & & \texttt{P3} \\
\texttt{90} & \texttt{81} & & \texttt{84} & & \texttt{84} & & \texttt{88} & & \texttt{89} & & \texttt{8b} & & \texttt{8e} & & \texttt{8f} & & \\ \cline{2-17}
\texttt{a0} & & \texttt{b8} & \texttt{b0} & \texttt{b9} & & & \texttt{b1} & \texttt{bb} & & \texttt{ba} & & \texttt{bd} & \texttt{b2} & \texttt{bc} & \texttt{b3} & & \\
\texttt{b0} & 0010 & 0110 & 1100 & 1110 & & & & & 0001 & 0011 & 1001 & 0111 & 1101 & 1011 & & & \texttt{S1} \\
\texttt{c0} & \texttt{b4} & & & & & & & & \texttt{be} & & & & & & & & \\ \cline{2-17}
\texttt{d0} & & \texttt{e4} & \texttt{e8} & \texttt{ec} & & & \texttt{e9} & \texttt{ed} & & \texttt{e5} & & \texttt{ee} & \texttt{e0} & \texttt{e6} & \texttt{ea} & & \\
\texttt{e0} & 1100 & & & & 0001 & 1001 & 1101 & & 0010 & 0110 & 1110 & & 0011 & 0111 & 1011 & & \texttt{S2} \\
\texttt{f0} & \texttt{e1} & & & & \texttt{e7} & & & & \texttt{eb} & & & & \texttt{ef} & & & & \\ \cline{2-17}
\texttt{100} & & \texttt{112} & \texttt{114} & \texttt{116} & & & \texttt{11c} & \texttt{11e} & & \texttt{113} & & \texttt{117} & \texttt{118} & \texttt{11a} & \texttt{11d} & & \\
\texttt{110} & & & 0001 & 1001 & 0010 & & 0011 & 1011 & 1100 & & 1101 & & 0110 & 1110 & 0111 & & \texttt{S3} \\
\texttt{120} & \texttt{110} & & \texttt{114} & & \texttt{115} & & \texttt{118} & & \texttt{119} & & \texttt{11b} & & \texttt{11e} & & \texttt{11f} & & \\ \cline{2-17}
\texttt{130} & & \texttt{140} & \texttt{141} & \texttt{144} & & & \texttt{145} & \texttt{148} & & \texttt{147} & & \texttt{14b} & \texttt{146} & \texttt{14a} & \texttt{149} & & \\
\texttt{140} & 0001 & 0010 & & & 0011 & 0110 & 1100 & 1001 & 0111 & 1110 & 1101 & 1011 & & & & & \texttt{CL} \\
\texttt{150} & \texttt{142} & & & & \texttt{148} & & & & \texttt{14c} & & & & & & & & \\ \cline{2-17}
\end{array}$$
Bảng này hiển thị các vị trí $\texttt{MEM}$ từ $\texttt{0000}$ đến $\texttt{150f}$, sử dụng ký hiệu thập lục phân. (Ví dụ, $\texttt{MEM[40d]=5e}$; xem bài tập 41.) Các ô để trống không được thuật toán sử dụng.

$(m^4 - m^2)/4 - 1$, được gán cho mỗi lớp. Bảy vị trí $\texttt{MEM}$ nơi $x$ xuất hiện trong bảy danh sách này lần lượt được lưu giữ trong các danh sách ngược bắt đầu tại các vị trí $\texttt{MEM}$ là $\texttt{P1OFF} - m^4 + \alpha$, $\texttt{P2OFF} - m^4 + \alpha$, $\dots$, $\texttt{CLOFF} - m^4 + \alpha$. Và các con trỏ $\texttt{TAIL}$, vốn biểu thị kích thước danh sách hiện tại như trong (19)–(23), lần lượt được lưu giữ tại các vị trí $\texttt{MEM}$ là $\texttt{P1OFF} + m^4 + p_1(\alpha)$, $\texttt{P2OFF} + m^4 + p_2(\alpha)$, $\dots$, $\texttt{S3OFF} + m^4 + s_3(\alpha)$, $\texttt{CLOFF} + m^4 + 4\mathit{cl}(\alpha)$. (Phù; bạn nắm được chỗ đó rồi chứ?)

Bộ máy đồ sộ này, vốn chiếm $22m^4$ ô nhớ của $\texttt{MEM}$, được minh họa trong Bảng 1, tại thời điểm bắt đầu tính toán cho trường hợp $m = 2$. May mắn thay, thực chất nó không hề phức tạp như vẻ bề ngoài thoạt nhìn. Mà nó cũng chẳng quá đỗi đồ sộ: Xét cho cùng, $22m^4$ cũng chỉ bằng $13,750$ khi $m = 5$.

(Nhân tiện, nếu quan sát kỹ Bảng 1 ta sẽ thấy rằng các từ $0100$ và $1000$ đã được tô màu đỏ, chứ không phải màu xanh lam. Đó là bởi vì ta có thể giả sử không mất tính tổng quát rằng lớp $[0001]$ được đại diện bởi $0001$ hoặc bởi $0010$. Hai trường hợp còn lại được bao quát nhờ phép phản xạ trái-phải của tất cả các từ mã.)

Thuật toán C thấy những danh sách này vô giá khi nó quyết định xem tiếp theo nên phân nhánh ở đâu. Nhưng nó không còn nhu cầu sử dụng một danh sách mà trong đó một trong các mục đã trở thành màu xanh lá. Do đó nó tuyên bố những danh sách như vậy là “đã đóng” (closed); và nó tiết kiệm được phần lớn công việc bảo trì danh sách bằng cách *chỉ* cập nhật những danh sách nào vẫn còn đang mở. Một danh sách đã đóng được biểu diễn nội bộ bằng cách đặt con trỏ $\texttt{TAIL}$ của nó thành $\texttt{HEAD} - 1$.

Ví dụ, Bảng 2 chỉ ra cách các danh sách trong $\texttt{MEM}$ sẽ thay đổi ngay sau khi $x = 0010$ được chọn làm một từ mã dự kiến. Các phần tử $\{0001, 0010, 0011, 0110, 0111\}$ của $\texttt{P1}(x)$ về mặt hiệu lực đã bị ẩn đi, bởi vì con trỏ đuôi

<!-- [Vol. 4B | Book Page 43 | PDF Page 63] -->
<a id="page-43"></a>

**Bảng 2**
CÁC DANH SÁCH ĐƯỢC SỬ DỤNG BỞI THUẬT TOÁN C ($m = 2$), KHI ĐI VÀO MỨC 2
$$\scriptsize\begin{array}{r|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|c|l}
\multicolumn{1}{r}{} & \multicolumn{1}{c}{\texttt{0}} & \multicolumn{1}{c}{\texttt{1}} & \multicolumn{1}{c}{\texttt{2}} & \multicolumn{1}{c}{\texttt{3}} & \multicolumn{1}{c}{\texttt{4}} & \multicolumn{1}{c}{\texttt{5}} & \multicolumn{1}{c}{\texttt{6}} & \multicolumn{1}{c}{\texttt{7}} & \multicolumn{1}{c}{\texttt{8}} & \multicolumn{1}{c}{\texttt{9}} & \multicolumn{1}{c}{\texttt{a}} & \multicolumn{1}{c}{\texttt{b}} & \multicolumn{1}{c}{\texttt{c}} & \multicolumn{1}{c}{\texttt{d}} & \multicolumn{1}{c}{\texttt{e}} & \multicolumn{1}{c}{\texttt{f}} & \\ \cline{2-17}
\texttt{0} & \texttt{RED} & \texttt{RED} & \texttt{GREEN} & \texttt{BLUE} & \texttt{RED} & \texttt{RED} & \texttt{BLUE} & \texttt{BLUE} & \texttt{RED} & \texttt{RED} & \texttt{RED} & \texttt{BLUE} & \texttt{BLUE} & \texttt{BLUE} & \texttt{BLUE} & \texttt{RED} & \\ \cline{2-17}
\texttt{10} & & & & & & & & & & & & \texttt{29} & \texttt{28} & \texttt{2b} & \texttt{2a} & & \\
\texttt{20} & & & & & & & & & 1100 & 1011 & 1110 & 1101 & & & & & \texttt{P1} \\
\texttt{30} & \texttt{1f} & & & & & & & & \texttt{2c} & & & & & & & & \\ \cline{2-17}
\texttt{40} & & & & & & & \texttt{54} & \texttt{55} & & & & \texttt{58} & \texttt{5c} & \texttt{5e} & \texttt{5d} & & \\
\texttt{50} & & & & & 0110 & 0111 & & & 1011 & & & & 1100 & 1110 & 1101 & & \texttt{P2} \\
\texttt{60} & \texttt{4f} & & & & \texttt{56} & & & & \texttt{59} & & & & \texttt{5f} & & & & \\ \cline{2-17}
\texttt{70} & & & & & & & \texttt{86} & \texttt{87} & & & & \texttt{8a} & \texttt{8c} & \texttt{8d} & \texttt{8e} & & \\
\texttt{80} & & & & & & & 0110 & 0111 & & & 1011 & & 1100 & 1101 & 1110 & & \texttt{P3} \\
\texttt{90} & \texttt{80} & & \texttt{81} & & \texttt{84} & & \texttt{88} & & \texttt{88} & & \texttt{8b} & & \texttt{8e} & & \texttt{8f} & & \\ \cline{2-17}
\texttt{a0} & & & & \texttt{b9} & & & & \texttt{bb} & & & & \texttt{b8} & & \texttt{ba} & & & \\
\texttt{b0} & & & & & & & & & 1011 & 0011 & 1101 & 0111 & & & & & \texttt{S1} \\
\texttt{c0} & \texttt{af} & & & & & & & & \texttt{bc} & & & & & & & & \\ \cline{2-17}
\texttt{d0} & & & & \texttt{ec} & & & & \texttt{ed} & & & & \texttt{ee} & \texttt{e0} & \texttt{e4} & & & \\
\texttt{e0} & 1100 & & & & 1101 & & & & & & & & 0011 & 0111 & 1011 & & \texttt{S2} \\
\texttt{f0} & \texttt{e1} & & & & \texttt{e5} & & & & \texttt{e7} & & & & \texttt{ef} & & & & \\ \cline{2-17}
\texttt{100} & & & & \texttt{116} & & & \texttt{11c} & \texttt{11e} & & & & \texttt{117} & \texttt{118} & \texttt{11a} & \texttt{11d} & & \\
\texttt{110} & & & & & & & 0011 & 1011 & 1100 & & 1101 & & 0110 & 1110 & 0111 & & \texttt{S3} \\
\texttt{120} & \texttt{110} & & \texttt{112} & & \texttt{113} & & \texttt{118} & & \texttt{119} & & \texttt{11b} & & \texttt{11e} & & \texttt{11f} & & \\ \cline{2-17}
\texttt{130} & & & & \texttt{144} & & & \texttt{145} & \texttt{148} & & & & \texttt{14b} & \texttt{146} & \texttt{14a} & \texttt{149} & & \\
\texttt{140} & & & & & 0011 & 0110 & 1100 & & 0111 & 1110 & 1101 & 1011 & & & & & \texttt{CL} \\
\texttt{150} & \texttt{13f} & & & & \texttt{147} & & & & \texttt{14c} & & & & & & & & \\ \cline{2-17}
\end{array}$$
Từ $0010$ đã trở thành màu xanh lá, do đó đóng lại bảy danh sách của nó và biến $0001$ thành màu đỏ. Logic của Thuật toán C cũng đã biến $1001$ thành màu đỏ. Vì thế $0001$ và $1001$ đã bị xóa khỏi các danh sách đang mở mà trước đây chúng từng xuất hiện (xem bài tập 42).

$\texttt{MEM[30]} = \texttt{1f} = \texttt{20} - 1$ đánh dấu danh sách đó là đã đóng. (Các phần tử danh sách đó thực chất vẫn còn xuất hiện tại các vị trí $\texttt{MEM}$ từ $\texttt{200}$ đến $\texttt{204}$, giống hệt như trong Bảng 1. Nhưng không còn cần phải nhìn vào danh sách đó nữa chừng nào một từ bất kỳ có dạng $0\ast\ast\ast$ đang có màu xanh lá.)

### Một cơ chế tổng quát để thực hiện và hoàn tác

Chúng ta đã gần như sẵn sàng chốt lại các chi tiết của Thuật toán C và tiếp tục công việc tìm kiếm các mã không dấu phẩy, nhưng vẫn còn tồn tại một vấn đề lớn: Trạng thái tính toán tại mỗi mức của quá trình tìm kiếm liên quan đến tất cả những danh sách kỳ diệu mà ta vừa mới đặc tả, và những danh sách đó không hề nhỏ bé. Chúng chiếm hơn $5000$ ô nhớ của $\texttt{MEM}$ khi $m = 4$, và chúng có thể thay đổi đáng kể từ mức này sang mức khác.

Ta có thể tạo một bản sao mới cho toàn bộ trạng thái, mỗi khi tiến tới một nút mới của cây tìm kiếm. Nhưng đó là một ý tưởng tồi, bởi vì ta không muốn thực hiện hàng nghìn lần truy cập bộ nhớ trên mỗi nút. Một chiến lược tốt hơn nhiều sẽ là gắn bó với một thực thể duy nhất của $\texttt{MEM}$, và cập nhật cũng như hoàn tác cập nhật các danh sách khi quá trình tìm kiếm tiến triển, giá như ta có thể nghĩ ra một cách đơn giản để làm điều đó.

Và chúng ta gặp may: *Thực sự có* một cách như vậy, lần đầu tiên được công thức hóa bởi R. W. Floyd trong bài báo kinh điển “Nondeterministic algorithms” (Các thuật toán đơn định) [*JACM* **14** (1967), 636–644] của ông. Ý tưởng ban đầu của Floyd, vốn đòi hỏi một trình biên dịch đặc biệt để sinh ra các phiên bản tiến và lùi cho mỗi bước chương trình, trên thực tế có thể được đơn giản hóa đi rất nhiều khi tất cả các thay đổi về trạng thái đều được gói gọn trong một mảng $\texttt{MEM}$ duy nhất. Tất cả những gì ta cần làm là thay thế mọi phép toán gán có dạng ‘$\texttt{MEM}[a] \leftarrow v$’ bằng

<!-- [Vol. 4B | Book Page 44 | PDF Page 64] -->
<a id="page-44"></a>

phép toán hơi cồng kềnh hơn một chút là
$$\operatorname{store}(a, v):\ \text{Đặt } \texttt{UNDO}[u] \leftarrow \bigl(a, \texttt{MEM}[a]\bigr),\ \texttt{MEM}[a] \leftarrow v,\ \text{và } u \leftarrow u + 1. \tag{24}$$
Ở đây $\texttt{UNDO}$ là một ngăn xếp tuần tự lưu giữ các cặp (địa chỉ, giá trị); trong ứng dụng của chúng ta, ta có thể viết ‘$\texttt{UNDO}[u] \leftarrow (a \ll 16) + \texttt{MEM}[a]$’, bởi vì địa chỉ và giá trị của các ô nhớ không bao giờ vượt quá $16$ bit. Tất nhiên chúng ta cũng sẽ cần kiểm tra để đảm bảo con trỏ ngăn xếp $u$ không trở nên quá lớn, nếu số lượng các phép gán không có giới hạn biết trước.

Về sau, khi muốn hoàn tác tất cả những thay đổi đối với $\texttt{MEM}$ đã được thực hiện sau thời điểm mà $u$ đạt tới một giá trị cụ thể $u_0$, ta chỉ việc làm như sau:
$$\begin{aligned}
\operatorname{unstore}(u_0):\ \text{Trong khi } u > u_0,\ \text{đặt } u &\leftarrow u - 1, \\
(a, v) &\leftarrow \texttt{UNDO}[u],\ \text{và } \texttt{MEM}[a] \leftarrow v.
\end{aligned} \tag{25}$$
Trong ứng dụng của chúng ta, phép lấy ra khỏi ngăn xếp ‘$(a, v) \leftarrow \texttt{UNDO}[u]$’ ở đây có thể được cài đặt bằng cách viết ‘$a \leftarrow \texttt{UNDO}[u] \gg 16$, $v \leftarrow \texttt{UNDO}[u] \mathbin{\&} \texttt{^\#ffff}$’.

Một sự tinh chỉnh hữu ích cho kỹ thuật bộ nhớ khả nghịch (reversible-memory) này thường mang lại nhiều lợi thế, dựa trên ý tưởng “đóng dấu” (stamping) vốn là một phần trong kho tàng kinh nghiệm truyền miệng của giới lập trình. Nó chỉ đưa đúng một mục vào ngăn xếp $\texttt{UNDO}$ khi cùng một địa chỉ bộ nhớ bị cập nhật nhiều hơn một lần trong cùng một vòng.
$$\begin{aligned}
\operatorname{store}(a, v):\ \text{Nếu } \texttt{STAMP}[a] \ne \sigma,\ \text{đặt } \texttt{STAMP}[a] &\leftarrow \sigma, \\
\texttt{UNDO}[u] \leftarrow \bigl(a, \texttt{MEM}[a]\bigr),\ \text{và } u &\leftarrow u + 1. \\
\text{Sau đó đặt } \texttt{MEM}[a] \leftarrow v.\phantom{\text{và } u \leftarrow u + 1.}
\end{aligned} \tag{26}$$
Ở đây $\texttt{STAMP}$ là một mảng có một mục cho mỗi địa chỉ trong $\texttt{MEM}$. Ban đầu toàn bộ mảng này bằng không, và $\sigma$ ban đầu bằng $1$. Bất cứ khi nào đi tới một điểm dự phòng (fallback point), nơi con trỏ ngăn xếp hiện tại sẽ được ghi nhớ làm giá trị $u_0$ cho một lần hoàn tác nào đó trong tương lai, ta “tăng” con dấu hiện tại lên bằng cách đặt $\sigma \leftarrow \sigma + 1$. Khi đó (26) sẽ tiếp tục thực hiện đúng công việc của mình. (Trong những chương trình chạy trong thời gian dài, ta phải cẩn thận khi hiện tượng tràn số nguyên khiến $\sigma$ bị tăng vòng về không; xem bài tập 43.)

Lưu ý rằng sự kết hợp của (24) và (25) sẽ thực hiện năm lần truy cập bộ nhớ cho mỗi phép gán và việc hoàn tác nó. Sự kết hợp của (26) và (25) sẽ tốn bảy mem cho phép gán đầu tiên vào $\texttt{MEM}[a]$, nhưng chỉ tốn hai mem cho mỗi phép gán tiếp theo vào cùng địa chỉ đó. Vì vậy (26) giành phần thắng, nếu các phép gán lặp lại nhiều lần chiếm ưu thế so với các phép gán chỉ diễn ra một lần duy nhất.

### Quay lui duyệt qua các mã không dấu phẩy

Được rồi, giờ đây chúng ta đã được trang bị đủ bí quyết cơ bản để viết một chương trình quay lui khá tốt cho bài toán sinh tất cả các mã không dấu phẩy bốn chữ cái.

Thuật toán C dưới đây kết hợp thêm một ý tưởng then chốt nữa, đó là một cơ chế nhìn trước đặc thù cho việc quay lui tìm mã không dấu phẩy; ta sẽ gọi nó là “danh sách độc” (poison list). Mỗi mục trong danh sách độc là một cặp, bao gồm một hậu tố và một tiền tố mà quy tắc không dấu phẩy cấm không cho xuất hiện cùng nhau. Mỗi từ màu xanh lá $x_1 x_2 x_3 x_4$ — tức là, mỗi từ sẽ trở thành một từ mã cuối cùng trong nhánh hiện tại của quá trình tìm kiếm quay lui của chúng ta — đóng góp ba mục vào danh sách độc, cụ thể là
$$(\ast x_1 x_2 x_3, x_4\ast\ast\ast), \quad (\ast\ast x_1 x_2, x_3 x_4\ast\ast), \quad \text{và} \quad (\ast\ast\ast x_1, x_2 x_3 x_4\ast). \tag{27}$$

<!-- [Vol. 4B | Book Page 45 | PDF Page 65] -->
<a id="page-45"></a>

Nếu có một từ màu xanh lá ở cả hai vế của một mục trong danh sách độc, ta tiêu đời: Điều kiện không dấu phẩy thất bại, và ta không được phép đi tiếp. Nếu có một từ màu xanh lá ở một vế nhưng không có ở vế kia, ta có thể tiêu diệt toàn bộ các từ màu xanh lam ở vế kia bằng cách biến chúng thành màu đỏ. Và nếu một trong hai vế của một mục trong danh sách độc tương ứng với một danh sách *rỗng*, ta có thể loại bỏ mục này khỏi danh sách độc bởi vì nó sẽ không bao giờ ảnh hưởng đến kết cục. (Các từ màu xanh lam trở thành đỏ hoặc xanh lá, nhưng các từ màu đỏ thì vẫn giữ nguyên màu đỏ.)

Ví dụ, hãy xét sự chuyển tiếp từ Bảng 1 sang Bảng 2. Khi từ $0010$ trở thành màu xanh lá, danh sách độc nhận vào ba mục đầu tiên của nó:
$$(\ast 001, 0\ast\ast\ast), \quad (\ast\ast 00, 10\ast\ast), \quad (\ast\ast\ast 0, 010\ast).$$
Mục đầu tiên trong số này tiêu diệt danh sách $\ast 001$, bởi vì $0\ast\ast\ast$ chứa từ màu xanh lá $0010$. Điều đó biến $1001$ thành màu đỏ. Mục cuối cùng, tương tự như vậy, tiêu diệt danh sách $010\ast$; nhưng danh sách đó vốn đã rỗng khi $m = 2$. Danh sách độc giờ đây rút gọn lại chỉ còn một mục duy nhất, $(\ast\ast 00, 10\ast\ast)$, mục này vẫn còn độc tính bởi vì danh sách $\ast\ast 00$ chứa từ màu xanh lam $1100$ và $10\ast\ast$ chứa từ màu xanh lam $1011$.

Chúng ta sẽ duy trì danh sách độc ở cuối mảng $\texttt{MEM}$, nối tiếp sau các danh sách $\texttt{CL}$. Hiển nhiên nó sẽ chứa tối đa $3(m^4 - m^2)/4$ mục, và trên thực tế nó thường hóa ra khá nhỏ. Không cần đến danh sách ngược; vì vậy ta sẽ áp dụng phương pháp đơn giản của (17) và (18), nhưng với hai ô nhớ cho mỗi mục sao cho $\texttt{TAIL}$ sẽ thay đổi một lượng là $\pm 2$ thay vì $\pm 1$. Giá trị của $\texttt{TAIL}$ sẽ được lưu trữ trong $\texttt{MEM}$ tại những thời điểm then chốt để những thay đổi tạm thời đối với nó có thể được hoàn tác.

Trường hợp $m = 4$, trong đó mỗi từ mã bao gồm bốn chữ số *tứ phân* $\{0, 1, 2, 3\}$, đặc biệt thú vị, bởi vì một chương trình quay lui thời kỳ đầu của Lee Laxdal đã phát hiện ra rằng không một mã không dấu phẩy nào như vậy có thể sử dụng hết toàn bộ $60$ lớp dịch vòng $[0001]$, $[0002]$, $\dots$, $[2333]$. [Xem B. H. Jiggs, *Canadian Journal of Math.* **15** (1963), 178–187.] Chương trình của Laxdal theo báo cáo cũng đã chỉ ra rằng ít nhất ba trong số các lớp đó phải bị lược bỏ; và nó đã tìm thấy một số tập hợp hợp lệ gồm $57$ từ. Các chi tiết sâu hơn chưa bao giờ được công bố, bởi vì phép chứng minh rằng $58$ từ mã là bất khả thi phụ thuộc vào một phép tính mà Jiggs gọi là “khá tốn thời gian”.

Bởi vì kích thước $60$ là bất khả thi, thuật toán của chúng ta không thể đơn giản giả sử rằng một nước đi chẳng hạn như $1001$ là bắt buộc khi các từ còn lại $0011$, $0110$, $1100$ trong lớp của nó đã bị loại trừ. Ta còn phải xét đến khả năng toàn bộ lớp $[0011]$ vắng mặt hoàn toàn khỏi bộ mã. Những cân nhắc như vậy bổ sung thêm một nét lắt léo thú vị nữa cho bài toán, và Thuật toán C mô tả một cách thức để đương đầu với nó.

**Thuật toán C** (*Các mã không dấu phẩy bốn chữ cái — Four-letter commafree codes*). Cho trước kích thước bảng chữ cái $m \le 7$ và một mục tiêu $g$ nằm trong phạm vi $L - m(m - 1) \le g \le L$, trong đó $L = (m^4 - m^2)/4$, thuật toán này tìm tất cả các tập hợp gồm $g$ từ bốn chữ cái thỏa mãn tính chất không dấu phẩy và chứa $0001$ hoặc $0010$. Nó sử dụng một mảng $\texttt{MEM}$ gồm $M = \lfloor 23.5 m^4 \rfloor$ số 16-bit, cũng như một số mảng phụ trợ khác: $\texttt{ALF}$ có kích thước $16^3 m$; $\texttt{STAMP}$ có kích thước $M$; $\texttt{X}$, $\texttt{C}$, $\texttt{S}$, và $\texttt{U}$ có kích thước $L + 1$; $\texttt{FREE}$ và $\texttt{IFREE}$ có kích thước $L$; cùng một mảng đủ lớn có tên là $\texttt{UNDO}$ mà kích thước tối đa của nó rất khó đoán trước.

- **C1.** [Khởi tạo.] Đặt $\texttt{ALF}[(abcd)_{16}] \leftarrow (abcd)_m$ với $0 \le a, b, c, d < m$. Đặt $\texttt{STAMP}[k] \leftarrow 0$ với $0 \le k < M$ và $\sigma \leftarrow 0$. Đưa các danh sách tiền tố, hậu tố, và lớp ban đầu vào $\texttt{MEM}$, giống như trong Bảng 1. Đồng thời tạo một danh sách độc rỗng bằng cách

<!-- [Vol. 4B | Book Page 46 | PDF Page 66] -->
<a id="page-46"></a>

  đặt $\texttt{MEM}[\texttt{PP}] \leftarrow \texttt{POISON}$, trong đó $\texttt{POISON} = 22m^4$ và $\texttt{PP} = \texttt{POISON} - 1$. Đặt $\texttt{FREE}[k] \leftarrow \texttt{IFREE}[k] \leftarrow k$ với $0 \le k < L$. Sau đó đặt $l \leftarrow 1$, $x \leftarrow \texttt{^\#0001}$, $c \leftarrow 0$, $s \leftarrow L - g$, $f \leftarrow L$, $u \leftarrow 0$, và chuyển sang bước C3. (Biến $l$ là mức, $x$ là một từ thử nghiệm, $c$ là lớp của nó, $s$ là “độ chùng” (slack), $f$ là số lượng các lớp tự do, và $u$ là kích thước của ngăn xếp $\texttt{UNDO}$.)
- **C2.** [Đi vào mức $l$.] Nếu $l > L$, thăm lời giải $x_1 \dots x_L$ và chuyển sang bước C6. Ngược lại chọn một từ ứng cử viên $x$ và lớp $c$ như được mô tả trong bài tập 44.
- **C3.** [Thử ứng cử viên.] Đặt $\texttt{U}[l] \leftarrow u$ và $\sigma \leftarrow \sigma + 1$. Nếu $x < 0$, chuyển sang bước C6 nếu $s = 0$ hoặc $l = 1$, ngược lại đặt $s \leftarrow s - 1$. Nếu $x \ge 0$, cập nhật các cấu trúc dữ liệu để biến $x$ thành màu xanh lá, như được mô tả trong bài tập 45, thoát sang bước C5 nếu có rắc rối nảy sinh.
- **C4.** [Thực hiện nước đi.] Đặt $\texttt{X}[l] \leftarrow x$, $\texttt{C}[l] \leftarrow c$, $\texttt{S}[l] \leftarrow s$, $p \leftarrow \texttt{IFREE}[c]$, $f \leftarrow f - 1$. Nếu $p \ne f$, đặt $y \leftarrow \texttt{FREE}[f]$, $\texttt{FREE}[p] \leftarrow y$, $\texttt{IFREE}[y] \leftarrow p$, $\texttt{FREE}[f] \leftarrow c$, $\texttt{IFREE}[c] \leftarrow f$. (Đây chính là (23).) Sau đó đặt $l \leftarrow l + 1$ và chuyển sang bước C2.
- **C5.** [Thử lại.] Trong khi $u > \texttt{U}[l]$, đặt $u \leftarrow u - 1$ và $\texttt{MEM}[\texttt{UNDO}[u] \gg 16] \leftarrow \texttt{UNDO}[u] \mathbin{\&} \texttt{^\#ffff}$. (Các phép toán đó khôi phục lại trạng thái trước đó, như trong (25).) Sau đó $\sigma \leftarrow \sigma + 1$ và tô đỏ $x$ (xem bài tập 45). Chuyển sang bước C2.
- **C6.** [Quay lui.] Đặt $l \leftarrow l - 1$, và kết thúc nếu $l = 0$. Ngược lại đặt $x \leftarrow \texttt{X}[l]$, $c \leftarrow \texttt{C}[l]$, $f \leftarrow f + 1$. Nếu $x < 0$, lặp lại bước này (lớp $c$ đã bị lược bỏ khỏi bộ mã). Ngược lại đặt $s \leftarrow \texttt{S}[l]$ và quay lại bước C5. $\blacksquare$

Các bài tập 44 và 45 cung cấp những chi tiết giàu tính chỉ dẫn nhằm đắp đầy phần khung sườn này.

Thuật toán C chỉ cần $13$, $177$, và $2380$ megamem để chứng minh rằng không tồn tại lời giải nào cho $m = 4$ khi $g$ bằng $60$, $59$, và $58$. Nó cần khoảng $22800$ megamem để tìm ra $1152$ lời giải cho $g = 57$; xem bài tập 47. Có xấp xỉ $(14, 240, 3700, 38000)$ nghìn nút trong các cây tìm kiếm tương ứng, với phần lớn hoạt động diễn ra ở các mức $30 \pm 10$. Chiều cao của ngăn xếp $\texttt{UNDO}$ không bao giờ vượt quá $2804$, và danh sách độc không bao giờ chứa quá $12$ mục tại cùng một thời điểm.

### Ước lượng thời gian chạy

Các chương trình quay lui chứa đầy những điều bất ngờ. Đôi khi chúng đưa ra câu trả lời tức thì cho một bài toán được cho là khó. Nhưng đôi khi chúng lại quay bánh xe tại chỗ một cách bất tận, cố gắng duyệt qua một cây tìm kiếm lớn đến mức thiên văn. Và đôi khi chúng mang lại kết quả với tốc độ đúng như những gì chúng ta có thể kỳ vọng.

May mắn thay, chúng ta không cần phải ngồi mò mẫm trong bóng tối. Có một thuật toán Monte Carlo đơn giản mà nhờ đó ta thường có thể biết trước liệu một chiến lược quay lui cho trước có khả thi hay không. Phương pháp này, dựa trên việc lấy mẫu ngẫu nhiên, thực chất có thể được thực hiện bằng tay *trước khi* viết chương trình, nhằm giúp quyết định xem có nên đầu tư thêm thời gian theo đuổi một hướng tiếp cận cụ thể hay không. Trên thực tế, chính hành động thực hiện phương pháp giấy-và-bút thú vị này thường gợi mở ra những chiến lược cắt tỉa và/hoặc những cấu trúc dữ liệu hữu ích sẽ rất có giá trị về sau khi chương trình được viết. Ví dụ, tác giả đã phát triển Thuật toán C ở trên sau khi thực hiện một số thí nghiệm trên giấy với những lựa chọn ngẫu nhiên các từ mã không dấu phẩy tiềm năng; những lần chạy thử này đã tiết lộ rằng một họ các danh sách giống như trong Bảng 1 và Bảng 2 sẽ hết sức hữu ích khi đưa ra các lựa chọn tiếp theo.

Để minh họa phương pháp này, chúng ta hãy xét lại bài toán $n$ quân hậu, như được biểu diễn trong Thuật toán B\* ở trên. Khi $n = 8$, ta có thể thu được một “ước lượng

<!-- [Vol. 4B | Book Page 47 | PDF Page 67] -->
<a id="page-47"></a>

![Hình 69. Bốn lần thử ngẫu nhiên nhằm giải bài toán 8 quân hậu.](../../assets/vol4b/fig_69_random_eight_queens.png)

**Hình 69.** Bốn lần thử ngẫu nhiên nhằm giải bài toán $8$ quân hậu. Những thí nghiệm như vậy giúp ước lượng kích thước của cây quay lui trong Hình 68. Các bậc phân nhánh được hiển thị ở bên phải mỗi sơ đồ, trong khi các bit ngẫu nhiên dùng để lấy mẫu xuất hiện ở bên dưới. Các ô đã được tô bóng màu xám nếu chúng bị tấn công bởi một hoặc nhiều quân hậu ở các hàng trước đó.

phỏng chừng” khá ổn cho kích thước của Hình 68 bằng cách chỉ khảo sát một vài đường đi ngẫu nhiên trong cây tìm kiếm đó. Ta bắt đầu bằng cách viết ra con số $D_1 \leftarrow 8$, bởi vì có tám cách để đặt quân hậu vào hàng $1$. (Nói cách khác, nút gốc của cây tìm kiếm có bậc bằng $8$.) Sau đó ta sử dụng một nguồn số ngẫu nhiên — chẳng hạn các chữ số nhị phân của $\pi \bmod 1 = (.001001000011\dots)_2$ — để chọn một trong các cách đặt đó. Có tám lựa chọn khả dĩ, nên ta nhìn vào ba bit trong số đó; ta sẽ đặt $X_1 \leftarrow 2$, bởi vì $001$ là khả năng thứ hai trong tám khả năng ($000$, $001$, $\dots$, $111$).

Cho trước $X_1 = 2$, quân hậu ở hàng $2$ không thể đi vào các cột $1$, $2$, hoặc $3$. Do đó còn lại năm khả năng cho $X_2$, và ta viết ra $D_2 \leftarrow 5$. Ba bit tiếp theo của $\pi$ dẫn ta tới việc đặt $X_2 \leftarrow 5$, vì $5$ là cột thứ hai trong số các cột khả dụng ($4$, $5$, $6$, $7$, $8$) và $001$ là giá trị thứ hai của ($000$, $001$, $\dots$, $100$). Nhân tiện, nếu $\pi$ tiếp tục bằng $101$ hoặc $110$ hoặc $111$ thay vì $001$, thì ta sẽ sử dụng “phương pháp loại bỏ” (rejection method) của Mục 3.4.1 và chuyển sang ba bit kế tiếp; xem bài tập 49.

Tiếp tục theo cách này dẫn tới $D_3 \leftarrow 4$, $X_3 \leftarrow 1$; sau đó $D_4 \leftarrow 3$, $X_4 \leftarrow 4$. (Ở đây ta đã dùng hai bit $00$ để chọn $X_3$, và hai bit tiếp theo $00$ để chọn $X_4$.) Các nhánh còn lại đều là bắt buộc: $D_5 \leftarrow 1$, $X_5 \leftarrow 7$; $D_6 \leftarrow 1$, $X_6 \leftarrow 3$; $D_7 \leftarrow 1$, $X_7 \leftarrow 6$; và ta bị kẹt khi chạm tới mức $8$ và thấy $D_8 \leftarrow 0$.

Những lựa chọn ngẫu nhiên tuần tự này được minh họa trong Hình 69(a), nơi chúng ta đã sử dụng chúng để đặt lần lượt từng quân hậu vào một ô không bị tô xám. Các phần (b), (c), và (d) của Hình 69 tương ứng theo cùng một cách với các lựa chọn dựa trên các chữ số nhị phân của $e \bmod 1$, $\phi \bmod 1$, và $\gamma \bmod 1$. Đúng $10$ bit của $\pi$, $20$ bit của $e$, $13$ bit của $\phi$, và $13$ bit của $\gamma$ đã được sử dụng để sinh ra những ví dụ này.

Trong phần thảo luận này, ký hiệu $D_k$ đại diện cho bậc phân nhánh, chứ không phải cho một miền giá trị. Chúng ta đã sử dụng các chữ cái in hoa cho các số $D_1$, $X_1$, $D_2$, v.v., bởi vì những đại lượng đó là các biến ngẫu nhiên. Một khi đã chạm tới $D_l = 0$ ở một mức nào đó, chúng ta đã sẵn sàng ước lượng tổng chi phí, bằng cách ngầm giả sử rằng đường đi mà ta vừa thực hiện mang tính đại diện cho *tất cả* các đường đi từ gốc tới lá trong cây.

Chi phí của một chương trình quay lui có thể được đánh giá bằng cách lấy tổng các khoảng thời gian riêng lẻ tiêu tốn tại mỗi nút của cây tìm kiếm. Lưu ý rằng mỗi nút ở mức $l$ của cây đó đều có thể được gán nhãn duy nhất bởi một dãy $x_1 \dots x_{l-1}$, vốn xác định đường đi từ nút gốc tới nút đó. Do đó mục tiêu của chúng ta là ước lượng tổng của tất cả các $c(x_1 \dots x_{l-1})$, trong đó $c(x_1 \dots x_{l-1})$ là chi phí gắn liền với nút $x_1 \dots x_{l-1}$.

<!-- [Vol. 4B | Book Page 48 | PDF Page 68] -->
<a id="page-48"></a>

Ví dụ, bài toán bốn quân hậu được biểu diễn bởi cây tìm kiếm (4), và chi phí của nó là tổng của $17$ chi phí riêng lẻ
$$c() + c(1) + c(13) + c(14) + c(142) + c(2) + c(24) + \cdots + c(413) + c(42). \tag{28}$$
Nếu $C(x_1 \dots x_l)$ biểu thị tổng chi phí của cây con có gốc tại $x_1 \dots x_l$, thì
$$C(x_1 \dots x_l) = c(x_1 \dots x_l) + C(x_1 \dots x_l x_{l+1}^{(1)}) + \cdots + C(x_1 \dots x_l x_{l+1}^{(d)}) \tag{29}$$
khi các lựa chọn cho $x_{l+1}$ tại nút $x_1 \dots x_l$ là $\{x_{l+1}^{(1)}, \dots, x_{l+1}^{(d)}\}$. Chẳng hạn trong (4) ta có $C(1) = c(1) + C(13) + C(14)$; $C(13) = c(13)$; và $C() = c() + C(1) + C(2) + C(3) + C(4)$ là tổng chi phí (28).

Theo các thuật ngữ này, một ước lượng Monte Carlo cho $C()$ cực kỳ dễ tính:

**Định lý E.** *Cho trước $D_1$, $X_1$, $D_2$, $X_2$, $\dots$ như trên, chi phí của việc quay lui là*
$$C() = \operatorname{E}\Bigl(c() + D_1\bigl(c(X_1) + D_2\bigl(c(X_1 X_2) + D_3\bigl(c(X_1 X_2 X_3) + \cdots\bigr)\bigr)\bigr)\Bigr). \tag{30}$$

*Chứng minh.* Nút $x_1 \dots x_l$, với các bậc phân nhánh $d_1$, $\dots$, $d_l$ nằm phía trên nó, đạt tới với xác suất $1/d_1 \dots d_l$; vì vậy nó đóng góp $d_1 \dots d_l c(x_1 \dots x_l)/d_1 \dots d_l = c(x_1 \dots x_l)$ vào giá trị kỳ vọng trong công thức này. $\blacksquare$

Ví dụ, cây (4) có sáu đường đi từ gốc tới lá, và chúng xảy ra với các xác suất tương ứng là $1/8$, $1/8$, $1/4$, $1/4$, $1/8$, $1/8$. Đường đi đầu tiên đóng góp $1/8$ nhân với $c() + 4(c(1) + 2(c(13)))$, cụ thể là $c()/8 + c(1)/2 + c(13)$, vào giá trị kỳ vọng. Đường đi thứ hai đóng góp $c()/8 + c(1)/2 + c(14) + c(142)$; và cứ thế tiếp tục.

Một trường hợp đặc biệt của Định lý E, với tất cả các $c(x_1 \dots x_l) = 1$, cho ta biết cách ước lượng tổng kích thước của cây, vốn thường là một đại lượng mang tính sống còn:

**Hệ quả E.** *Số lượng nút trong cây tìm kiếm, cho trước $D_1$, $D_2$, $\dots$, là*
$$\operatorname{E}(1 + D_1 + D_1 D_2 + \cdots) = \operatorname{E}\Bigl(1 + D_1\bigl(1 + D_2\bigl(1 + D_3(1 + \cdots)\bigr)\bigr)\Bigr). \tag{31}$$

Ví dụ, Hình 69 mang lại cho chúng ta bốn ước lượng cho kích thước của cây trong Hình 68, sử dụng các số $D_j$ ở bên phải của mỗi sơ đồ $8 \times 8$. Ước lượng từ Hình 69(a) là $1 + 8(1 + 5(1 + 4(1 + 3(1 + 1(1 + 1(1 + 1)))))) = 2129$; và ba ước lượng còn lại lần lượt là $2689$, $1489$, $2609$. Không có ước lượng nào trong số đó lệch quá xa so với con số thực sự là $2057$, mặc dù ta không thể kỳ vọng lúc nào cũng gặp may như vậy.

Nghiên cứu chi tiết trong bài tập 53 chỉ ra rằng ước lượng (31) trong trường hợp $8$ quân hậu hóa ra hoạt động khá ngoan ngoãn:
$$\bigl(\text{min } 489,\quad \text{trung bình } 2057,\quad \text{max } 7409,\quad \text{độ lệch chuẩn } \sqrt{1146640} \approx 1071\bigr). \tag{32}$$
Bài toán tương tự cho $16$ quân hậu có một cây tìm kiếm kém đồng nhất hơn rất nhiều:
$$\bigl(\text{min } 2597105,\ \text{trung bình } 1141190303,\ \text{max } 131048318769,\ \text{độ lệch chuẩn } \approx 1234000000\bigr). \tag{33}$$
Tuy vậy, độ lệch chuẩn này vẫn xấp xỉ ngang với giá trị trung bình, nên thông thường ta vẫn sẽ đoán đúng bậc độ lớn. (Ví dụ, mười thí nghiệm độc lập đã dự đoán lần lượt $.632$, $.866$, $.237$, $1.027$, $4.006$, $.982$, $.143$, $.140$, $3.402$, và $.510$ tỷ nút. Trung bình cộng của các giá trị này là $1.195$.) Một nghìn lần thử với $n = 64$ gợi ý rằng bài toán $64$ quân hậu sẽ có khoảng $3 \times 10^{65}$ nút trong cây của nó.

<!-- [Vol. 4B | Book Page 49 | PDF Page 69] -->
<a id="page-49"></a>

Chúng ta hãy phát biểu quy trình ước lượng này một cách chính xác, để nó có thể được thực hiện thuận tiện bằng máy tính cũng như bằng tay:

**Thuật toán E** (*Chi phí ước lượng của quay lui — Estimated cost of backtrack*). Cho trước các miền $D_k$ và các tính chất $P_l$ như trong Thuật toán B, cùng với chi phí tại các nút $c(x_1 \dots x_l)$ như trên, thuật toán này tính đại lượng $S$ mà giá trị kỳ vọng của nó bằng tổng chi phí $C()$ trong (30). Nó sử dụng một mảng phụ trợ $y_0 y_1 \dots$ có kích thước phải $\ge \max(|D_1|, \dots, |D_n|)$.

- **E1.** [Khởi tạo.] Đặt $l \leftarrow D \leftarrow 1$, $S \leftarrow 0$, và khởi tạo bất kỳ cấu trúc dữ liệu nào cần thiết.
- **E2.** [Đi vào mức $l$.] (Tại thời điểm này $P_{l-1}(X_1, \dots, X_{l-1})$ đang thỏa mãn.) Đặt $S \leftarrow S + D \cdot c(X_1 \dots X_{l-1})$. Nếu $l > n$, kết thúc thuật toán. Ngược lại đặt $d \leftarrow 0$ và đặt $x \leftarrow \min D_l$, phần tử nhỏ nhất của $D_l$.
- **E3.** [Kiểm tra $x$.] Nếu $P_l(X_1, \dots, X_{l-1}, x)$ thỏa mãn, đặt $y_d \leftarrow x$ và $d \leftarrow d + 1$.
- **E4.** [Thử lại.] Nếu $x \ne \max D_l$, đặt $x$ thành phần tử lớn hơn kế tiếp của $D_l$ và quay lại bước E3.
- **E5.** [Chọn và thử.] Nếu $d = 0$, kết thúc. Ngược lại đặt $D \leftarrow D \cdot d$ và $X_l \leftarrow y_I$, trong đó $I$ là một số nguyên ngẫu nhiên đều trong $\{0, \dots, d - 1\}$. Cập nhật các cấu trúc dữ liệu để tạo thuận lợi cho việc kiểm tra $P_{l+1}$, đặt $l \leftarrow l + 1$, và quay lại bước E2. $\blacksquare$

Mặc dù Thuật toán E trông khá giống Thuật toán B, nó không bao giờ quay lui.

Tất nhiên chúng ta không thể kỳ vọng thuật toán này đưa ra những ước lượng tốt trong những trường hợp mà cây quay lui biến động thất thường một cách dữ dội. Giá trị *kỳ vọng* của $S$, cụ thể là $\operatorname{E} S$, quả thực bằng đúng chi phí thực sự; nhưng các giá trị *có khả năng xảy ra cao* của $S$ lại có thể rất khác biệt.

Một ví dụ cực đoan về hành vi tồi tệ xảy ra nếu tính chất $P_l$ là điều kiện đơn giản ‘$x_1 > \cdots > x_l$’, và tất cả các miền đều là $\{1, \dots, n\}$. Khi đó chỉ có duy nhất một lời giải, $x_1 \dots x_n = n \dots 1$; và quay lui là một cách đặc biệt ngốc nghếch để tìm ra nó!

Tuy nhiên, cây tìm kiếm cho bài toán hơi nực cười này lại khá thú vị. Nó không phải cái gì khác mà chính là cây nhị thức $T_n$ của Phương trình 7.2.1.3–(21), vốn có $\binom{n}{l}$ nút ở mức $l + 1$ và tổng cộng $2^n$ nút. Nếu ta đặt tất cả các chi phí bằng $1$, giá trị kỳ vọng của $S$ do đó sẽ bằng $2^n = e^{n\ln 2}$. Nhưng bài tập 52 chứng minh rằng $S$ hầu như luôn luôn nhỏ hơn rất nhiều, nhỏ hơn $e^{(\ln n)^2 \ln\ln n}$. Hơn nữa giá trị trung bình của $l$ khi Thuật toán E kết thúc đối với $T_n$ chỉ là $H_n + 1$. Chẳng hạn khi $n = 100$, xác suất để $l \ge 20$ khi kết thúc chỉ là $0.0000000027$, trong khi đại đa số các nút lại nằm gần mức $51$.

Có thể thực hiện nhiều sự tinh chỉnh cho Thuật toán E. Ví dụ, bài tập 54 chỉ ra rằng các lựa chọn ở bước E5 không nhất thiết phải có phân phối đều. Chúng ta sẽ thảo luận các kỹ thuật ước lượng cải tiến trong Mục 7.2.2.9, sau khi đã chứng kiến vô số ví dụ về quay lui trong thực tế.

### \*Ước lượng số lượng nghiệm

Đôi khi chúng ta biết rằng một bài toán có nhiều lời giải hơn mức mà ta có thể hy vọng sinh ra hết được, nhưng ta vẫn muốn biết đại khái có bao nhiêu lời giải như thế. Thuật toán E sẽ cho ta biết con số xấp xỉ, trong những trường hợp mà quá trình quay lui không bao giờ đi vào ngõ cụt — tức là, nếu nó không bao giờ kết thúc với $d = 0$ ở bước E5. Có thể có một tiêu chuẩn khác để kết thúc thành công ở bước E2 ngay cả khi $l$ có thể vẫn $\le n$. Giá trị cuối cùng theo kỳ vọng của $D$ bằng đúng tổng số lượng lời giải, bởi vì mỗi lời giải $X_1 \dots X_l$ được xây dựng bởi thuật toán đều thu được với xác suất $1/D$.

<!-- [Vol. 4B | Book Page 50 | PDF Page 70] -->
<a id="page-50"></a>

Ví dụ, giả sử chúng ta muốn biết số lượng các đường đi khác nhau mà theo đó một quân Vua có thể đi từ một góc của bàn cờ vua tới góc đối diện, mà không đi lại vào bất kỳ ô nào quá một lần. Một đường đi như vậy, được chọn ngẫu nhiên bằng cách sử dụng các bit của $\pi$ để dẫn đường giống như ta đã làm trong Hình 69(a), được hiển thị ở đây. Bắt đầu từ góc trên bên trái, ta có $3$ lựa chọn cho nước đi đầu tiên. Sau đó, sau khi di chuyển sang phải, có $4$ lựa chọn cho nước đi thứ hai. Và cứ thế tiếp tục. Ta không bao giờ thực hiện một nước đi làm mất kết nối với đích đến; nói riêng, hai trong số các nước đi thực chất là bắt buộc. (Bài tập 58 giải thích một cách để tránh những sai lầm chí mạng.)

![Đường đi ngẫu nhiên của quân Vua trên bàn cờ vua](../../assets/vol4b/p050_king_path.png)

Xác suất thu được đường đi cụ thể này đúng bằng $\frac{1}{3} \frac{1}{4} \frac{1}{6} \frac{1}{6} \frac{1}{2} \frac{1}{6} \frac{1}{7} \cdots \frac{1}{2} = 1/D$, trong đó $D = 3 \times 4 \times 6 \times 6 \times 2 \times 6 \times 7 \times \cdots \times 2 = 1^2 \cdot 2^4 \cdot 3^4 \cdot 4^{10} \cdot 5^9 \cdot 6^6 \cdot 7^1 \approx 8.7 \times 10^{20}$. Do đó ta có thể phỏng đoán một cách hợp lý, ít nhất là tạm thời, rằng có khoảng $10^{21}$ đường đi như vậy, xê xích đôi chút.

Tất nhiên sự phỏng đoán đó, vốn chỉ dựa trên một mẫu ngẫu nhiên duy nhất, đứng trên một nền tảng hết sức bấp bênh. Nhưng chúng ta biết rằng giá trị trung bình $M_N = (D^{(1)} + \cdots + D^{(N)})/N$ của $N$ lần phỏng đoán, trong $N$ thí nghiệm độc lập, hầu như chắc chắn sẽ tiến tới con số đúng.

$N$ phải lớn đến mức nào trước khi chúng ta có thể đặt chút niềm tin vào các kết quả? Các giá trị thực tế của $D$ thu được từ những đường đi ngẫu nhiên của quân Vua có xu hướng biến thiên nhảy múa khắp nơi. Hình 70 vẽ đồ thị các kết quả điển hình, khi $N$ biến thiên từ $1$ đến $10000$. Đối với mỗi giá trị của $N$, ta có thể làm theo lời khuyên của các sách giáo khoa thống kê và tính phương sai mẫu $V_N = S_N/(N - 1)$ như trong Phương trình 4.2.2–(16); khi đó $M_N \pm \sqrt{V_N/N}$ là ước lượng theo sách giáo khoa. Sơ đồ trên cùng trong Hình 70 hiển thị các “thanh sai số” (error bars) này bằng màu xám, bao quanh các chấm đen biểu diễn $M_N$. Dãy $M_N$ này quả thực dường như ổn định lại sau khi $N$ đạt tới khoảng $3000$ hoặc cỡ đó, và tiến tới một giá trị gần $5 \times 10^{25}$. Con số đó cao hơn rất nhiều so với phỏng đoán đầu tiên của chúng ta, nhưng nó có rất nhiều bằng chứng hậu thuẫn.

Mặt khác, biểu đồ dưới cùng trong Hình 70 hiển thị phân phối của *logarit* của $10000$ giá trị $D$ đã được sử dụng để tạo nên biểu đồ trên cùng. Gần một nửa số giá trị đó là hoàn toàn không đáng kể — nhỏ hơn $10^{20}$. Khoảng $75\%$ trong số chúng nhỏ hơn $10^{24}$. Nhưng một vài giá trị trong số đó\* lại vượt quá $10^{28}$. Liệu chúng ta có thể thực sự tin cậy vào một kết quả dựa trên hành vi hỗn loạn đến mức ấy hay không? Liệu có thực sự đúng đắn không khi vứt bỏ phần lớn dữ liệu của mình và gần như hoàn toàn đặt trọn niềm tin vào những quan sát thu được từ tương đối ít các biến cố hiếm gặp?

Vâng, chúng ta vẫn ổn! Một phần cơ sở biện minh xuất hiện trong bài tập MPR–124, vốn dựa trên công trình lý thuyết của S. Chatterjee và P. Diaconis. Trong bài báo được trích dẫn cùng bài tập đó, họ bảo vệ một thước đo chất lượng đơn giản,
$$\widehat{\chi}_N = \max(D^{(1)}, \dots, D^{(N)})/(N M_N) = \frac{\max(D^{(1)}, \dots, D^{(N)})}{D^{(1)} + \cdots + D^{(N)}}, \tag{34}$$

> \* Bốn trong số các giá trị thực tế dẫn tới Hình 70 lớn hơn $10^{28}$; giá trị lớn nhất, $\approx 2.1 \times 10^{28}$, đến từ một đường đi có độ dài $57$. Ước lượng nhỏ nhất, $19361664$, đến từ một đường đi có độ dài $10$.

<!-- [Vol. 4B | Book Page 51 | PDF Page 71] -->
<a id="page-51"></a>

![Hình 70. Các ước lượng về số lượng đường đi của quân Vua, dựa trên tối đa 10000 lần thử ngẫu nhiên.](../../assets/vol4b/fig_70_king_path_estimates.png)

**Hình 70.** Các ước lượng về số lượng đường đi của quân Vua, dựa trên tối đa $10000$ lần thử ngẫu nhiên. Đồ thị ở giữa hiển thị các thước đo chất lượng tương ứng của Phương trình (34). Đồ thị dưới cùng hiển thị *logarit* của các ước lượng riêng lẻ $D^{(k)}$, sau khi chúng đã được sắp xếp.

lập luận rằng một chính sách hợp lý trong phần lớn các thí nghiệm kiểu như thế này là dừng lấy mẫu khi $\widehat{\chi}_N$ trở nên nhỏ. (Các giá trị của thống kê $\widehat{\chi}_N$ này đã được vẽ ở phần giữa của Hình 70.)

Hơn nữa, chúng ta có thể ước lượng các tính chất khác của những lời giải cho một bài toán quay lui, thay vì chỉ đơn thuần đếm số lượng các lời giải đó. Ví dụ, giá trị kỳ vọng của $lD$ khi kết thúc thuật toán đường đi ngẫu nhiên của quân Vua chính là tổng *độ dài* của những đường đi như vậy. Dữ liệu làm cơ sở cho Hình 70 gợi ý rằng tổng này là $(2.66 \pm .14) \times 10^{27}$; do đó độ dài đường đi trung bình dường như vào khoảng $53$. Các mẫu cũng chỉ ra rằng khoảng $34\%$ số đường đi đi qua tâm bàn cờ; khoảng $46\%$ chạm vào góc trên bên phải; khoảng $22\%$ chạm vào cả hai góc; và khoảng $7\%$ đi qua cả tâm lẫn hai góc.

Đối với bài toán cụ thể này, chúng ta thực chất không cần phải dựa vào các ước lượng, bởi vì công nghệ ZDD của Mục 7.1.4 cho phép ta tính ra các giá trị *thực sự*. (Xem bài tập 59.) Tổng số lượng các đường đi đơn từ góc tới góc của quân Vua trên bàn cờ vua đúng bằng $50,819,542,770,311,581,606,906,543$; giá trị này nằm gần như gọn trong các thanh sai số của Hình 70 với mọi $N \ge 250$, ngoại trừ một khoảng ngắn gần $N = 1400$. Và tổng độ dài của tất cả những đường đi này hóa ra đúng bằng $2,700,911,171,651,251,701,712,099,831$, cao hơn một chút so với ước lượng của chúng ta. Do đó độ dài trung bình thực sự là $\approx 53.15$. Xác suất thực sự của việc đi qua tâm, một góc cho trước, cả hai góc, và cả ba vị trí đó lần lượt là khoảng $38.96\%$, $50.32\%$, $25.32\%$, và $9.86\%$.

Tổng số lượng các đường đi từ góc tới góc của quân Vua có độ dài cực đại, $63$, là $2,811,002,302,704,446,996,926$. Đây là một con số *không* thể được ước lượng tốt bằng một phương pháp như Thuật toán E nếu không có thêm các heuristic bổ sung.

Bài toán tương tự cho các đường đi từ góc tới góc của *quân Mã*, với độ dài bất kỳ, nằm vượt quá tầm với của công nghệ ZDD một chút bởi vì cần đến nhiều nút ZDD hơn gấp bội. Sử dụng Thuật toán E ta có thể ước lượng rằng có khoảng $(8.6 \pm 1.2) \times 10^{19}$ đường đi như vậy.

<!-- [Vol. 4B | Book Page 52 | PDF Page 72] -->
<a id="page-52"></a>

### Phân tích bài toán thành nhân tử (Factoring the problem)

Hãy tưởng tượng một thực thể của quay lui tương đương với việc giải hai bài toán con *độc lập*. Ví dụ, có thể chúng ta đang tìm kiếm tất cả các dãy $x = x_1 x_2 \dots x_n$ thỏa mãn $P_n(x_1, x_2, \dots, x_n) = F(x_1, x_2, \dots, x_n)$, trong đó
$$F(x_1, x_2, \dots, x_n) = G(x_1, \dots, x_k) \land H(x_{k+1}, \dots, x_n). \tag{35}$$
Khi đó kích thước của cây quay lui về bản chất bằng *tích* của kích thước cây cho $G$ và cho $H$, ngay cả khi ta sử dụng cách sắp thứ tự động. Do đó hiển nhiên sẽ thật ngốc nghếch nếu áp dụng cách thiết lập tổng quát của (1) và (2). Chúng ta có thể làm tốt hơn rất nhiều bằng cách tìm tất cả các lời giải cho $G$ trước, sau đó tìm tất cả các lời giải cho $H$, qua đó làm giảm khối lượng tính toán xuống chỉ còn bằng *tổng* kích thước của hai cây. Một lần nữa chúng ta lại chia để trị, bằng cách phân tích bài toán phức hợp (35) thành các bài toán con riêng biệt.

Chúng ta đã thảo luận một ứng dụng ít hiển nhiên hơn của việc phân tích bài toán thành nhân tử ở gần đầu Chương 7, liên quan đến các hình vuông Latin: Hãy nhớ lại rằng E. T. Parker đã tăng tốc việc giải bài toán 7–(6) lên hơn một tá bậc độ lớn, khi ông khám phá ra 7–(7) bằng cách về bản chất phân tích 7–(6) thành mười bài toán con mà lời giải của chúng có thể dễ dàng kết hợp lại với nhau.

Nhìn chung, mỗi lời giải $x$ cho một bài toán $F$ nào đó thường kéo theo sự tồn tại của các lời giải $x^{(p)} = \phi_p(x)$ cho nhiều bài toán đơn giản hơn $F_p$ vốn là những “ảnh đồng cấu” (homomorphic images) của $F$. Và nếu gặp may, các lời giải cho những bài toán đơn giản hơn đó có thể được kết hợp lại và “nâng” (lifted) lên thành một lời giải của bài toán tổng thể. Do đó rất đáng công để luôn để mắt tìm kiếm những sự đơn giản hóa như vậy.

Chúng ta hãy xem xét một ví dụ khác. F. A. Schossow đã phát minh ra một câu đố đầy cám dỗ [*Bằng sáng chế Hoa Kỳ 646463* (ngày 3 tháng 4 năm 1900)] và câu đố này đã lan truyền chóng mặt vào năm 1967 khi một thiên tài tiếp thị quyết định đổi tên nó thành “Instant Insanity” (Điên rồ Tức thì). Bài toán yêu cầu lấy bốn khối lập phương chẳng hạn như

![Phương trình (36): Bốn khối lập phương cho trò chơi Instant Insanity](../../assets/vol4b/eq_7_2_2_36_four_cubes.png)

$$\tag{36}$$

trong đó mỗi mặt đã được đánh dấu theo một trong bốn cách, và xếp chúng thành một hàng sao cho cả bốn ký hiệu đánh dấu đều xuất hiện trên các mặt trên, dưới, trước, và sau. Cách đặt trong (36) là không đúng, bởi vì có hai hình $\clubsuit$ (và không có hình $\spadesuit$ nào) ở mặt trên. Nhưng ta sẽ nhận được một lời giải nếu xoay mỗi khối lập phương đi một góc $90^\circ$.

Có $24$ cách để đặt mỗi khối lập phương, bởi vì bất kỳ mặt nào trong sáu mặt cũng có thể nằm ở phía trên và ta có thể xoay theo bốn cách trong khi vẫn giữ nguyên mặt trên. Vì vậy tổng số cách đặt là $24^4 = 331776$. Nhưng bài toán này có thể được phân tích thành nhân tử theo một cách vô cùng tài tình, sao cho tất cả các lời giải đều có thể được tìm thấy nhanh chóng bằng tay! [Xem F. de Carteblanche, *Eureka* **9** (1947), 9–11.] Ý tưởng là bất kỳ lời giải nào cho câu đố cũng đều mang lại cho ta mỗi loại hai ký hiệu từ tập $\{\clubsuit, \diamondsuit, \heartsuit, \spadesuit\}$, nếu ta chỉ nhìn vào mặt trên và mặt dưới hoặc chỉ nhìn vào mặt trước và mặt sau. Đó là một bài toán dễ giải hơn rất nhiều.

Vì mục đích này, một khối lập phương có thể được đặc trưng bởi ba cặp ký hiệu trên các mặt đối diện nhau của nó; trong (36) các cặp mặt này lần lượt là
$$\{\clubsuit\spadesuit, \clubsuit\diamondsuit, \spadesuit\heartsuit\}, \quad \{\clubsuit\clubsuit, \clubsuit\heartsuit, \spadesuit\diamondsuit\}, \quad \{\heartsuit\heartsuit, \spadesuit\diamondsuit, \clubsuit\diamondsuit\}, \quad \{\spadesuit\diamondsuit, \spadesuit\heartsuit, \clubsuit\heartsuit\}. \tag{37}$$

<!-- [Vol. 4B | Book Page 53 | PDF Page 73] -->
<a id="page-53"></a>

Cách nào trong số $3^4 = 81$ cách chọn ra một cặp mặt từ mỗi khối lập phương sẽ mang lại cho chúng ta $\{\clubsuit, \clubsuit, \diamondsuit, \diamondsuit, \heartsuit, \heartsuit, \spadesuit, \spadesuit\}$? Tất cả chúng đều có thể được tìm ra chỉ trong một hoặc hai phút, bằng cách liệt kê chín khả năng cho hai khối lập phương $(1, 2)$ và chín khả năng cho $(3, 4)$. Ta chỉ thu được đúng ba cách,
$$(\clubsuit\diamondsuit, \clubsuit\heartsuit, \spadesuit\diamondsuit, \spadesuit\heartsuit), \quad (\spadesuit\heartsuit, \clubsuit\heartsuit, \clubsuit\diamondsuit, \spadesuit\diamondsuit), \quad (\spadesuit\heartsuit, \spadesuit\diamondsuit, \clubsuit\diamondsuit, \clubsuit\heartsuit). \tag{38}$$
Lưu ý thêm rằng mỗi lời giải đều có thể được “chia đôi” để mỗi ký hiệu trong $\{\clubsuit, \diamondsuit, \heartsuit, \spadesuit\}$ xuất hiện đúng một lần ở cả hai phía, bằng cách tráo đổi thứ tự trong các cặp mặt; ta có thể đổi (38) thành
$$(\diamondsuit\clubsuit, \clubsuit\heartsuit, \spadesuit\diamondsuit, \heartsuit\spadesuit), \quad (\heartsuit\spadesuit, \clubsuit\heartsuit, \diamondsuit\clubsuit, \spadesuit\diamondsuit), \quad (\heartsuit\spadesuit, \spadesuit\diamondsuit, \diamondsuit\clubsuit, \clubsuit\heartsuit). \tag{39}$$
Mỗi lời giải này của bài toán con hai-mặt-đối-diện có thể được xem như một đồ thị $2$-chính quy ($2$-regular graph), bởi vì mỗi đỉnh của đa đồ thị có các cạnh là (chẳng hạn) $\diamondsuit \mathrel{\text{---}} \clubsuit$, $\clubsuit \mathrel{\text{---}} \heartsuit$, $\spadesuit \mathrel{\text{---}} \diamondsuit$, $\heartsuit \mathrel{\text{---}} \spadesuit$ đều có đúng hai đỉnh kề.

Một lời giải cho “Instant Insanity” sẽ mang lại cho chúng ta *hai* nhân tử $2$-chính quy như vậy, một cho mặt trên-và-dưới và một cho mặt trước-và-sau. Hơn nữa hai nhân tử đó sẽ có các cạnh rời nhau: Ta không thể sử dụng cùng một cặp mặt ở cả hai nơi. Do đó bài toán (36) chỉ có thể được giải bằng cách sử dụng nhân tử thứ nhất và nhân tử thứ ba trong (39).

Ngược lại, bất cứ khi nào có hai đồ thị $2$-chính quy rời nhau về cạnh, ta đều luôn có thể sử dụng chúng để định vị các khối lập phương theo đúng ý muốn, qua đó “nâng” các nhân tử lên thành một lời giải của bài toán đầy đủ.

Bài tập 67 minh họa một kiểu phân tích bài toán thành nhân tử khác. Ta có thể nghĩ một cách thuận tiện về mỗi bài toán con như một “sự nới lỏng” (relaxation) các ràng buộc.

### Ghi chú lịch sử

Nguồn gốc của lập trình quay lui khá mờ mịt. Những ý tưởng tương đương ắt hẳn đã nảy ra với nhiều người, nhưng hầu như chẳng có lý do gì để viết chúng ra giấy cho đến khi máy tính xuất hiện. Chúng ta có thể tương đối chắc chắn rằng James Bernoulli đã sử dụng những nguyên lý như vậy vào thế kỷ 17, khi ông giải quyết thành công bài toán “Tot tibi sunt dotes” vốn đã làm bó tay biết bao người khác (xem Mục 7.2.1.7), bởi vì dấu vết của phương pháp này vẫn còn tồn tại trong danh sách vét cạn các lời giải của ông.

Các chương trình quay lui thường duyệt qua cây khả năng bằng cách sử dụng kỹ thuật mà ngày nay được gọi là tìm kiếm ưu tiên chiều sâu (depth-first search), một thủ tục khám phá đồ thị tổng quát mà Édouard Lucas đã ghi công cho một kỹ sư điện báo tên là Trémaux [*Récréations Mathématiques* **1** (Paris: Gauthier-Villars, 1882), 47–50].

Bài toán tám quân hậu lần đầu tiên được đề xuất bởi Max Bezzel [*Schachzeitung* **3** (1848), 363; **4** (1849), 40] và bởi Franz Nauck [*Illustrirte Zeitung* **14**, 361 (ngày 1 tháng 6 năm 1850), 352; **15**, 377 (ngày 21 tháng 9 năm 1850), 182], có lẽ là độc lập với nhau. C. F. Gauss đã nhìn thấy ấn phẩm thứ hai, và đã viết một số bức thư bàn về nó cho người bạn H. C. Schumacher của ông. Bức thư ngày 27 tháng 9 năm 1850 của Gauss đặc biệt thú vị, bởi vì nó giải thích cách tìm ra tất cả các lời giải bằng kỹ thuật quay lui — mà ông gọi là ‘Tatonniren’, bắt nguồn từ một thuật ngữ tiếng Pháp có nghĩa là “dò dẫm tìm đường”. Ông cũng đã liệt kê các lời giải đầu tiên theo thứ tự từ điển của mỗi lớp tương đương dưới phép phản xạ và phép quay: $15863724$, $16837425$, $24683175$, $25713864$, $25741863$, $26174835$, $26831475$, $27368514$, $27581463$, $35281746$, $35841726$, và $36258174$.

Máy tính xuất hiện một trăm năm sau đó, và người ta bắt đầu sử dụng chúng cho các bài toán tổ hợp. Do đó thời cơ đã chín muồi để quay lui được mô tả như một kỹ thuật tổng quát, và Robert J. Walker đã nắm bắt cơ hội đó [*Proc. Symposia in Applied Math.* **10** (1960), 91–94]. Bài ghi chú ngắn gọn của ông đã giới thiệu

<!-- [Vol. 4B | Book Page 54 | PDF Page 74] -->
<a id="page-54"></a>

Thuật toán W dưới dạng định hướng máy, và đề cập rằng thủ tục này có thể dễ dàng được mở rộng để tìm các mẫu có độ dài biến thiên $x_1 \dots x_n$ trong đó $n$ không cố định.

Cột mốc tiếp theo là một bài báo của Solomon W. Golomb và Leonard D. Baumert [*JACM* **12** (1965), 516–524], những người đã phát biểu bài toán tổng quát một cách cẩn thận và trình bày hàng loạt ví dụ đa dạng. Nói riêng, họ đã thảo luận việc tìm kiếm các mã không dấu phẩy cực đại, và lưu ý rằng quay lui có thể được sử dụng để tìm ra những lời giải ngày càng tốt hơn cho các bài toán tối ưu hóa tổ hợp. Họ đã giới thiệu một số kiểu nhìn trước nhất định, cũng như ý tưởng quan trọng về việc sắp thứ tự động bằng cách phân nhánh trên các biến có ít lựa chọn còn lại nhất.

Các phương pháp quay lui cho phép những phép cắt tỉa đặc biệt khi được áp dụng vào các bài toán quy hoạch nguyên [xem E. Balas, *Operations Research* **13** (1965), 517–546]. A. M. Geoffrion đã đơn giản hóa và mở rộng công trình đó, gọi nó là “liệt kê ngầm” (implicit enumeration) bởi vì nhiều trường hợp không được liệt kê một cách tường minh [*SIAM Rev.* **9** (1967), 178–190].

Các cuộc thảo luận đáng chú ý khác thời kỳ đầu về lập trình quay lui xuất hiện trong cuốn sách *Elements of Combinatorial Computing* (1971), Chương 4 của Mark Wells; trong một bài khảo sát của J. R. Bitner và E. M. Reingold, *CACM* **18** (1975), 651–656; và trong luận án Tiến sĩ của John Gaschnig [Báo cáo CMU-CS-79-124 (Đại học Carnegie Mellon, 1979), Chương 4]. Gaschnig đã giới thiệu các kỹ thuật “đánh dấu lùi” (backmarking) và “nhảy lùi” (backjumping) mà chúng ta sẽ thảo luận về sau.

Các ước lượng Monte Carlo cho chi phí của việc quay lui lần đầu tiên được mô tả ngắn gọn bởi M. Hall, Jr., và D. E. Knuth trong *Computers and Computing*, *AMM* **72**, 2, phần 2, Slaught Memorial Papers No. 10 (tháng 2 năm 1965), 21–28. Knuth đã đưa ra một bản trình bày chi tiết hơn rất nhiều vào một thập kỷ sau đó, trong *Math. Comp.* **29** (1975), 121–136. Những phương pháp như vậy có thể được coi là các trường hợp đặc biệt của kỹ thuật được gọi là “lấy mẫu theo tầm quan trọng” (importance sampling); xem J. M. Hammersley và D. C. Handscomb, *Monte Carlo Methods* (London: Methuen, 1964), 57–59. Việc nghiên cứu các bước đi ngẫu nhiên tự tránh (self-avoiding walks) chẳng hạn như các đường đi của quân Vua được thảo luận ở trên đã được khởi xướng bởi M. N. Rosenbluth và A. W. Rosenbluth, *J. Chemical Physics* **23** (1955), 356–359.

Các ứng dụng quay lui rất dễ thích nghi với lập trình song song, bởi vì những phần khác nhau của cây tìm kiếm thường hoàn toàn độc lập với nhau; do đó các cây con rời nhau có thể được khám phá trên các máy khác nhau, với mức độ giao tiếp liên tiến trình tối thiểu. Ngay từ năm 1964, D. H. Lehmer đã giải thích cách chia nhỏ một bài toán để hai máy tính có tốc độ khác nhau có thể cùng làm việc trên đó đồng thời và hoàn thành vào cùng một thời điểm. Bài toán mà ông xem xét có một cây tìm kiếm với hình dạng đã biết trước (xem Định lý 7.2.1.3L); nhưng chúng ta có thể thực hiện việc cân bằng tải về bản chất tương tự ngay cả trong những tình huống phức tạp hơn rất nhiều, bằng cách sử dụng các ước lượng Monte Carlo cho kích thước của các cây con. Mặc dù nhiều ý tưởng nhằm song song hóa các phép tìm kiếm tổ hợp đã được phát triển qua năm tháng, những kỹ thuật như vậy nằm ngoài phạm vi của cuốn sách này. Độc giả có thể tìm thấy phần giới thiệu rất hay về một hướng tiếp cận khá tổng quát trong bài báo của R. Finkel và U. Manber, *ACM Transactions on Programming Languages and Systems* **9** (1987), 235–256.

M. Alekhnovich, A. Borodin, J. Buresh-Oppenheim, R. Impagliazzo, A. Magen, và T. Pitassi đã định nghĩa *các cây phân nhánh có độ ưu tiên* (priority branching trees), một mô hình tính toán tổng quát mà với nó họ đã có thể chứng minh những cận chặt chẽ về những gì các chương trình quay lui có thể làm được, trong *Computational Complexity* **20** (2011), 679–740.

<!-- [Vol. 4B | Book Page 55 | PDF Page 75] -->
<a id="page-55"></a>

## BÀI TẬP

- **► 1.** \[22\] Giải thích cách thức mà các tác vụ sinh (i) các bộ $n$ phần tử ($n$-tuples), (ii) các hoán vị của các phần tử phân biệt, (iii) các tổ hợp, (iv) các phân hoạch số nguyên, (v) các phân hoạch tập hợp, và (vi) các dấu ngoặc lồng nhau đều có thể được xem là những trường hợp đặc biệt của lập trình quay lui, bằng cách trình bày các miền $D_k$ và các tính chất cắt tỉa $P_l(x_1, \dots, x_l)$ thích hợp thỏa mãn (1) và (2).

- **2.** \[10\] Đúng hay sai: Ta có thể chọn $D_1$ sao cho $P_1(x_1)$ luôn đúng.

- **3.** \[20\] Giả sử $T$ là một cây bất kỳ. Liệu có thể định nghĩa các miền $D_k$ và các tính chất cắt tỉa $P_l(x_1, \dots, x_l)$ sao cho $T$ chính là cây quay lui được duyệt bởi Thuật toán B hay không?

- **4.** \[16\] Sử dụng một bàn cờ vua và tám đồng xu để biểu diễn các quân hậu, người ta có thể làm theo các bước của Thuật toán B và về bản chất duyệt qua cây của Hình 68 bằng tay trong khoảng ba giờ đồng hồ. Hãy phát minh ra một mẹo giúp tiết kiệm một nửa công sức đó.

- **► 5.** \[20\] Phát biểu lại Thuật toán B dưới dạng một thủ tục *đệ quy* có tên là $\operatorname{try}(l)$, có các biến toàn cục $n$ và $x_1 \dots x_n$, được gọi bằng lệnh ‘$\operatorname{try}(1)$’. Bạn có thể hình dung tại sao tác giả của cuốn sách này lại quyết định *không* trình bày thuật toán dưới dạng đệ quy như vậy hay không?

- **6.** \[20\] Cho trước $r$, với $1 \le r \le 8$, có bao nhiêu cách đặt $7$ quân hậu không ăn nhau lên một bàn cờ vua $8 \times 8$, nếu không có quân hậu nào được đặt vào hàng $r$?

- **7.** \[20\] (T. B. Sprague, 1890.) Có tồn tại giá trị $n > 5$ nào mà bài toán $n$ quân hậu có một lời giải “được đóng khung” (framed) với $x_1 = 2$, $x_2 = n$, $x_{n-1} = 1$, và $x_n = n - 1$ hay không?

- **8.** \[20\] Có tồn tại hai cách đặt $8$ quân hậu có cùng $x_1 x_2 x_3 x_4 x_5 x_6$ hay không?

- **9.** \[21\] Một cách đặt $4m$ quân hậu có thể có $3m$ quân hậu nằm trên các ô “trắng” được không?

- **► 10.** \[22\] Điều chỉnh Thuật toán W cho bài toán $n$ quân hậu, sử dụng các phép toán thao tác bit trên các số $n$-bit như đã gợi ý trong văn bản.

- **11.** \[*M25*\] (W. Ahrens, 1910.) Cả hai lời giải của bài toán $n$ quân hậu khi $n = 4$ đều có *tính đối xứng góc phần tư* (quarterturn symmetry): Phép quay một góc $90^\circ$ giữ nguyên chúng, nhưng phép phản xạ thì không.

  - **a)** Bài toán $n$ quân hậu có thể có một lời giải mang tính đối xứng phản xạ hay không?
  - **b)** Chứng minh rằng tính đối xứng góc phần tư là bất khả thi nếu $n \bmod 4 \in \{2, 3\}$.
  - **c)** Đôi khi lời giải cho một bài toán $n$ quân hậu chứa bốn quân hậu tạo thành bốn góc của một hình vuông nghiêng, như được hiển thị ở đây. Chứng minh rằng ta luôn có thể thu được một lời giải khác bằng cách nghiêng hình vuông đó theo chiều ngược lại (nhưng giữ nguyên vị trí của $n - 4$ quân hậu còn lại).
  - **d)** Gọi $C_n$ là số lượng lời giải có tính đối xứng $90^\circ$, và giả sử có $c_n$ lời giải trong số đó thỏa mãn $x_k > k$ với $1 \le k \le n/2$. Chứng minh rằng $C_n = 2^{\lfloor n/4 \rfloor} c_n$.

![Bài tập 7.2.2–11: Các hình vuông nghiêng tạo bởi bốn quân hậu](../../assets/vol4b/ex_7_2_2_11_boards.png)

- **12.** \[*M28*\] (*Các quân hậu cuộn vòng — Wraparound queens.*) Thay thế (3) bằng các điều kiện mạnh hơn là ‘$x_j \ne x_k$, $(x_k - x_j) \bmod n \ne k - j$, $(x_j - x_k) \bmod n \ne k - j$’. (Lưới $n \times n$ trở thành một mặt xuyến.) Chứng minh rằng bài toán thu được có lời giải khi và chỉ khi $n$ không chia hết cho $2$ hoặc $3$.

- **13.** \[*M30*\] Với những giá trị $n \ge 0$ nào thì bài toán $n$ quân hậu có ít nhất một lời giải?

- **14.** \[*M25*\] Nếu bài tập 12 có $T(n)$ lời giải trên mặt xuyến, hãy chỉ ra rằng $Q(mn) \ge Q(m)^n T(n)$.

- **15.** \[*HM42*\] (M. Simkin, 2021.) Chứng minh rằng $Q(n) \approx \sigma^n n!$ khi $n \to \infty$, trong đó $\sigma \approx 0.389068$.

- **16.** \[21\] Gọi $H(n)$ là số cách để $n$ con ong chúa có thể chiếm giữ một tổ ong $n \times n$ sao cho không có hai con nào nằm trên cùng một đường thẳng. (Ví dụ, một trong $H(4) = 7$ cách được hiển thị ở đây.) Hãy tính $H(n)$ cho các giá trị $n$ nhỏ.

![Bài tập 7.2.2–16: Ong chúa trên tổ ong n x n](../../assets/vol4b/ex_7_2_2_16_honeycomb.png)

- **17.** \[15\] J. H. Quick (một sinh viên) nhận thấy rằng vòng lặp ở bước L2 của Thuật toán L có thể được đổi từ ‘trong khi $x_l < 0$’ thành ‘trong khi $x_l \ne 0$’, bởi vì $x_l$ không thể dương tại

<!-- [Vol. 4B | Book Page 56 | PDF Page 76] -->
<a id="page-56"></a>

  thời điểm đó của thuật toán. Vì vậy anh quyết định loại bỏ các dấu trừ và chỉ việc đặt $x_{l+k+1} \leftarrow k$ ở bước L3. Đó có phải là một ý tưởng hay không?

- **18.** \[17\] Giả sử rằng $n = 4$ và Thuật toán L đã đi tới bước L2 với $l = 4$ và $x_1 x_2 x_3 = 241$. Các giá trị hiện tại của $x_4 x_5 x_6 x_7 x_8$, $p_0 p_1 p_2 p_3 p_4$, và $y_1 y_2 y_3$ là bao nhiêu?

- **19.** \[*M10*\] Các miền $D_l$ trong bài toán Langford (7) là gì?

- **► 20.** \[21\] Mở rộng Thuật toán L sao cho nó ép buộc $x_l \leftarrow k$ bất cứ khi nào $k \notin \{x_1, \dots, x_{l-1}\}$ và $l \ge 2n - k - 1$.

- **► 21.** \[*M25*\] Nếu $x = x_1 x_2 \dots x_{2n}$, đặt $x^D = (-x_{2n})\dots(-x_2)(-x_1) = -x^R$ là đối ngẫu của nó.

  - **a)** Chứng minh rằng nếu $n$ lẻ và $x$ giải bài toán Langford (7), ta có $x_k = n$ với một $k \le \lfloor n/2 \rfloor$ nào đó khi và chỉ khi $x_k^D = n$ với một $k > \lfloor n/2 \rfloor$ nào đó.
  - **b)** Tìm một quy tắc tương tự giúp phân biệt $x$ với $x^D$ khi $n$ chẵn.
  - **c)** Hệ quả là thuật toán của bài tập 20 có thể được sửa đổi để có đúng một lời giải trong mỗi cặp lời giải đối ngẫu $\{x, x^D\}$ được thăm.

- **22.** \[*M26*\] Khảo sát “các cặp Langford lỏng” (loose Langford pairs): Thay thế ‘$j + k + 1$’ trong (7) bằng ‘$j + \lfloor 3k/2 \rfloor$’.

- **23.** \[17\] Chúng ta thường có thể thu được một hình chữ nhật từ từ một hình chữ nhật từ khác bằng cách chỉ thay đổi một hoặc hai chữ cái. Bạn có thể nghĩ ra bất kỳ hình chữ nhật từ $5 \times 6$ nào gần khớp với (10) hay không?

- **24.** \[20\] Tùy biến Thuật toán B để nó tìm ra tất cả các hình chữ nhật từ $5 \times 6$.

- **► 25.** \[25\] Giải thích cách sử dụng *các danh sách trực giao* (orthogonal lists), giống như trong Hình 13 của Mục 2.2.6, sao cho việc thăm tất cả các từ có $5$ chữ cái mà ký tự thứ $k$ của chúng là $c$ trở nên dễ dàng, cho trước $1 \le k \le 5$ và $\texttt{a} \le c \le \texttt{z}$. Hãy sử dụng các danh sách con đó để tăng tốc thuật toán của bài tập 24.

- **26.** \[21\] Bạn có thể tìm được những hình chữ nhật từ đẹp mắt có kích thước $5 \times 7$, $5 \times 8$, $5 \times 9$, $5 \times 10$ hay không?

- **27.** \[22\] Biên dạng và chi phí nút trung bình nào sẽ thay thế cho (13) và (14) khi ta yêu cầu thuật toán của bài tập 25 tìm các hình chữ nhật từ $6 \times 5$ thay vì $5 \times 6$?

- **► 28.** \[23\] Phương pháp của các bài tập 24 và 25 thực hiện $n$ mức quay lui để điền vào các ô của một hình chữ nhật $m \times n$ theo từng cột một, sử dụng một cây trie để phát hiện các tiền tố không hợp lệ ở các hàng. Hãy thiết kế một phương pháp thực hiện $mn$ mức quay lui và chỉ điền *một* ô tại mỗi mức, sử dụng các cây trie cho *cả* hàng lẫn cột.

- **29.** \[20\] Có hình chữ nhật từ $5 \times 6$ nào chứa ít hơn $11$ từ khác nhau hay không?

- **30.** \[22\] Các hình vuông từ *đối xứng* (symmetric word squares), vốn có các cột giống hệt các hàng của chúng, rất phổ biến ở Anh trong suốt những năm 1850. Ví dụ, A. De Morgan đã ca ngợi hình vuông
  $$\begin{matrix}
  \texttt{L} & \texttt{E} & \texttt{A} & \texttt{V} & \texttt{E} \\
  \texttt{E} & \texttt{L} & \texttt{L} & \texttt{E} & \texttt{N} \\
  \texttt{A} & \texttt{L} & \texttt{O} & \texttt{N} & \texttt{E} \\
  \texttt{V} & \texttt{E} & \texttt{N} & \texttt{O} & \texttt{M} \\
  \texttt{E} & \texttt{N} & \texttt{E} & \texttt{M} & \texttt{Y}
  \end{matrix}$$
  bởi vì nó thực sự “có ý nghĩa”! Hãy xác định tổng số lượng các hình vuông từ đối xứng $5 \times 5$, bằng cách điều chỉnh phương pháp của bài tập 28. Có bao nhiêu hình vuông trong số đó thuộc về $\texttt{WORDS}(500)$?

- **31.** \[20\] (Charles Babbage, 1864.) Có hình vuông từ đối xứng $5 \times 5$ nào đồng thời có các từ hợp lệ trên cả hai đường chéo hay không?

- **32.** \[22\] Có bao nhiêu hình vuông từ đối xứng kích thước $2 \times 2$, $3 \times 3$, $\dots$, được hỗ trợ bởi từ điển *The Official SCRABBLE$^\circledR$ Players Dictionary*, ấn bản thứ tư (Hasbro, 2005)?

- **33.** \[21\] Những người giải đố từng cố gắng xây dựng các hình vuông từ bằng tay từ lâu đã nhận thấy rằng làm việc từ dưới lên trên là dễ nhất. Do đó họ đã sử dụng “các từ điển ngược”, mà các từ trong đó xuất hiện theo thứ tự từ điển ngược (colex order). Liệu ý tưởng này có giúp tăng tốc các thí nghiệm trên máy tính hay không?

<!-- [Vol. 4B | Book Page 57 | PDF Page 77] -->
<a id="page-57"></a>

- **34.** \[15\] Tập con không dấu phẩy lớn nhất của các từ sau đây là gì?
  $$\texttt{aced}\ \ \texttt{babe}\ \ \texttt{bade}\ \ \texttt{bead}\ \ \texttt{beef}\ \ \texttt{cafe}\ \ \texttt{cede}\ \ \texttt{dada}\ \ \texttt{dead}\ \ \texttt{deaf}\ \ \texttt{face}\ \ \texttt{fade}\ \ \texttt{feed}$$

- **► 35.** \[22\] Giả sử $w_1$, $w_2$, $\dots$, $w_n$ là các từ bốn chữ cái trên một bảng chữ cái gồm $m$ chữ cái. Hãy thiết kế một thuật toán chấp nhận hoặc loại bỏ mỗi $w_j$, tùy theo việc $w_j$ có thỏa mãn tính không dấu phẩy hay không đối với các từ đã được chấp nhận trong $\{w_1, \dots, w_{j-1}\}$.

- **36.** \[*M22*\] Một mã khối hai chữ cái trên bảng chữ cái gồm $m$ chữ cái có thể được biểu diễn dưới dạng một đồ thị có hướng $D$ trên $m$ đỉnh, với $a \to b$ khi và chỉ khi $ab$ là một từ mã.

  - **a)** Chứng minh rằng bộ mã là không dấu phẩy $\iff D$ không có đường đi có hướng nào có độ dài $3$.
  - **b)** Có thể có tối đa bao nhiêu cung trong một đồ thị có hướng gồm $m$ đỉnh mà không có đường đi có hướng nào có độ dài $r$?

- **► 37.** \[*M30*\] (W. L. Eastman, 1965.) Cách xây dựng thanh lịch sau đây mang lại một mã không dấu phẩy có kích thước cực đại cho bất kỳ độ dài khối *lẻ* $n$ nào, trên bất kỳ bảng chữ cái nào. Cho trước một dãy $x = x_0 x_1 \dots x_{n-1}$ gồm các số nguyên không âm, trong đó $x$ khác với từng phép dịch vòng còn lại của nó là $x_k \dots x_{n-1} x_0 \dots x_{k-1}$ với $0 < k < n$, thủ tục xuất ra một phép dịch vòng $\sigma x$ có tính chất là tập hợp tất cả các $\sigma x$ như vậy tạo thành một mã không dấu phẩy.

  Ta xem $x$ như một dãy tuần hoàn vô hạn $\langle x_n \rangle$ với $x_k = x_{k-n}$ cho mọi $k \ge n$. Mỗi phép dịch vòng khi đó có dạng $x_k x_{k+1} \dots x_{k+n-1}$. Ví dụ không tầm thường đơn giản nhất xảy ra khi $n = 3$, trong đó $x = x_0 x_1 x_2 x_0 x_1 x_2 x_0 \dots$ và ta không có $x_0 = x_1 = x_2$. Trong trường hợp này thuật toán xuất ra $x_k x_{k+1} x_{k+2}$ trong đó $x_k \ge x_{k+1} < x_{k+2}$; và tập hợp tất cả các bộ ba như vậy hiển nhiên thỏa mãn điều kiện không dấu phẩy.

  Một ý tưởng then chốt là hình dung $x$ được phân hoạch thành $t$ xâu con bởi các mốc ranh giới $b_j$, trong đó $0 \le b_0 < b_1 < \cdots < b_{t-1} < n$ và $b_j = b_{j-t} + n$ với $j \ge t$. Khi đó xâu con $y_j$ là $x_{b_j} x_{b_j+1} \dots x_{b_{j+1}-1}$. Số lượng $t$ các xâu con luôn là số lẻ. Ban đầu $t = n$ và $b_j = j$ với mọi $j$; rốt cuộc $t = 1$, và $\sigma x = y_0$ là đầu ra mong muốn.

  Thuật toán của Eastman dựa trên việc so sánh các xâu con liền kề $y_{j-1}$ và $y_j$. Nếu các xâu con đó có cùng độ dài, ta sử dụng phép so sánh theo thứ tự từ điển; ngược lại ta tuyên bố rằng xâu con nào dài hơn thì lớn hơn.

  Ý tưởng then chốt thứ hai là khái niệm “chỗ trũng” (dips), vốn là các xâu con có dạng $z = z_1 \dots z_k$ trong đó $k \ge 2$ và $z_1 \ge \cdots \ge z_{k-1} < z_k$. Dễ thấy rằng bất kỳ xâu $y = y_0 y_1 \dots$ nào mà trong đó ta có $y_i < y_{i+1}$ với vô hạn chỉ số $i$ đều có thể được phân tích thành một dãy các chỗ trũng, $y = z^{(0)} z^{(1)} \dots$, và phép phân tích này là duy nhất. Ví dụ,
  $$3141592653589793238462643383\dots = 314\ 15\ 926\ 535\ 89\ 79\ 323\ 846\ 26\ 4338\ 3\dots\,.$$
  Hơn nữa, nếu $y$ là một dãy tuần hoàn, thì phép phân tích của nó thành các chỗ trũng rốt cuộc cũng tuần hoàn, mặc dù một vài nhân tử đầu tiên có thể không xuất hiện trong chu kỳ. Ví dụ,
  $$123443550123443550123443550\dots = 12\ 34\ 435\ 501\ 23\ 4435\ 501\ 23\ 4435\ \dots\,.$$
  Cho trước một dãy tuần hoàn, khác hằng $y$ được mô tả bởi các mốc ranh giới như trên, trong đó độ dài chu kỳ $t$ là lẻ, phép phân tích tuần hoàn của nó sẽ chứa một số lẻ các chỗ trũng có độ dài lẻ. Mỗi vòng của thuật toán Eastman chỉ đơn giản giữ lại các điểm ranh giới ở phía bên trái của những chỗ trũng có độ dài lẻ đó. Sau đó $t$ được đặt lại bằng số lượng các điểm ranh giới được giữ lại, và một vòng khác lại bắt đầu nếu $t > 1$.

  - **a)** Hãy chạy thử thuật toán bằng tay khi $n = 19$ và $x = 3141592653589793238$.
  - **b)** Chứng minh rằng số vòng tối đa là $\lfloor \log_3 n \rfloor$.
  - **c)** Chỉ ra một xâu nhị phân $x$ đạt tới cận trường hợp xấu nhất này khi $n = 3^e$.
  - **d)** Cài đặt thuật toán với đầy đủ chi tiết. (Nó ngắn một cách đáng ngạc nhiên!)
  - **e)** Giải thích tại sao thuật toán lại mang lại một mã không dấu phẩy.

<!-- [Vol. 4B | Book Page 58 | PDF Page 78] -->
<a id="page-58"></a>

- **38.** \[*HM28*\] Xác suất để thuật toán của Eastman kết thúc ngay trong một vòng là bao nhiêu? (Giả sử rằng $x$ là một xâu $m$-phân ngẫu nhiên có độ dài lẻ $n > 1$, không bằng bất kỳ phép dịch vòng nào khác của chính nó. Hãy sử dụng một hàm sinh để biểu diễn câu trả lời.)

- **39.** \[18\] Tại sao một mã không dấu phẩy có độ dài $(m^4 - m^2)/4$ lại không thể chứa cả $0001$ lẫn $2000$?

- **► 40.** \[15\] Theo bạn tại sao các cấu trúc dữ liệu tuần tự chẳng hạn như (16)–(23) lại không được làm nổi bật trong Mục 2.2.2 của bộ sách này (có tựa đề “Cấp phát Tuần tự”)?

- **41.** \[17\] Ý nghĩa của (a) $\texttt{MEM[40d]=5e}$ và (b) $\texttt{MEM[904]=84}$ trong Bảng 1 là gì?

- **42.** \[18\] Tại sao Bảng 2 lại có (a) $\texttt{MEM[f8] = e7}$ và (b) $\texttt{MEM[a0d] = ba}$?

- **43.** \[20\] Giả sử bạn đang sử dụng sơ đồ hoàn tác (26) và phép toán $\sigma \leftarrow \sigma + 1$ vừa mới làm tăng vòng con dấu hiện tại $\sigma$ về không. Bạn nên làm gì?

- **► 44.** \[25\] Hãy trình bày rõ các chi tiết cài đặt cấp thấp của quá trình lựa chọn ứng cử viên ở bước C2 của Thuật toán C. Sử dụng thủ tục $\operatorname{store}(a, v)$ của (26) mỗi khi làm thay đổi nội dung của $\texttt{MEM}$, và sử dụng chiến lược lựa chọn sau đây:

  - **a)** Tìm một lớp $c$ có số lượng $r$ các từ màu xanh lam là ít nhất.
  - **b)** Nếu $r = 0$, đặt $x \leftarrow -1$; ngược lại đặt $x$ thành một từ trong lớp $c$.
  - **c)** Nếu $r > 1$, sử dụng danh sách độc để tìm một từ $x$ làm cực đại hóa số lượng các từ màu xanh lam có thể bị tiêu diệt ở vế bên kia của danh sách tiền tố hoặc hậu tố có chứa $x$.

- **► 45.** \[28\] Tiếp tục bài tập 44, hãy trình bày rõ các chi tiết của bước C3 khi $x \ge 0$.

  - **a)** Cần thực hiện những cập nhật nào đối với $\texttt{MEM}$ khi một từ màu xanh lam $x$ trở thành màu đỏ?
  - **b)** Cần thực hiện những cập nhật nào đối với $\texttt{MEM}$ khi một từ màu xanh lam $x$ trở thành màu xanh lá?
  - **c)** Bước C3 bắt đầu công việc của nó bằng cách biến $x$ thành màu xanh lá như trong phần (b). Hãy giải thích cách nó nên hoàn tất công việc bằng cách cập nhật danh sách độc.

- **46.** \[*M35*\] Liệu có tồn tại một mã không dấu phẩy *nhị phân* ($m = 2$) có một từ mã trong mỗi lớp thuộc $\bigl(\sum_{d \backslash n} \mu(d) 2^{n/d}\bigr)/n$ lớp dịch vòng, cho mọi độ dài từ $n$ hay không?

- **47.** \[*HM29*\] Một mã không dấu phẩy trên $m$ chữ cái tương đương với tối đa $2m!$ mã như vậy nếu ta hoán vị các chữ cái và/hoặc thay thế mỗi từ mã bằng ảnh phản xạ trái-phải của nó.

  Hãy xác định tất cả các mã không dấu phẩy không đẳng cấu có độ dài $4$ trên $m$ chữ cái khi $m$ bằng (a) $2$ (b) $3$ (c) $4$ và có (a) $3$ (b) $18$ (c) $57$ từ mã.

- **48.** \[*M42*\] Tìm một mã không dấu phẩy có kích thước cực đại với độ dài $4$ trên $m = 5$ chữ cái.

- **49.** \[20\] Giải thích cách thức các lựa chọn trong Hình 69 được xác định từ các bit “ngẫu nhiên” được hiển thị. Chẳng hạn, tại sao $X_2$ lại được đặt bằng $1$ trong Hình 69(b)?

- **50.** \[*M15*\] Hãy giải thích ý nghĩa của giá trị $\operatorname{E}(D_1 \dots D_l)$, trong thuật toán Monte Carlo của văn bản.

- **51.** \[*M22*\] Đâu là một martingale đơn giản tương ứng với Định lý E?

- **► 52.** \[*HM25*\] Elmo sử dụng Thuật toán E với $D_k = \{1, \dots, n\}$, $P_l = [x_1 > \cdots > x_l]$, $c = 1$.

  - **a)** Alice tung $n$ đồng xu một cách độc lập, trong đó đồng xu thứ $k$ cho ra “mặt ngửa” với xác suất $1/k$. Đúng hay sai: Cô thu được đúng $l$ mặt ngửa với xác suất $\left[\begin{matrix} n \\ l \end{matrix}\right]/n!$.
  - **b)** Gọi $Y_1$, $Y_2$, $\dots$, $Y_l$ là các con số trên những đồng xu xuất hiện mặt ngửa. (Như vậy $Y_1 = 1$, và $Y_2 = 2$ với xác suất $1/2$.) Chứng minh rằng $\Pr(\text{Alice thu được } Y_1, Y_2, \dots, Y_l) = \Pr(\text{Elmo thu được } X_1 = Y_l, X_2 = Y_{l-1}, \dots, X_l = Y_1)$.
  - **c)** Chứng minh rằng Alice hoàn toàn chắc chắn (q.s.) thu được tối đa $(\ln n)(\ln\ln n)$ mặt ngửa.
  - **d)** Hệ quả là giá trị $S$ của Elmo hoàn toàn chắc chắn (q.s.) nhỏ hơn $\exp((\ln n)^2(\ln\ln n))$.

- **► 53.** \[*M30*\] Mở rộng Thuật toán B để nó đồng thời tính cả giá trị nhỏ nhất, giá trị lớn nhất, kỳ vọng, và phương sai của các ước lượng Monte Carlo $S$ được tạo ra bởi Thuật toán E.

<!-- [Vol. 4B | Book Page 59 | PDF Page 79] -->
<a id="page-59"></a>

- **54.** \[*M21*\] Thay vì chọn mỗi $y_i$ ở bước E5 với xác suất $1/d$, ta có thể sử dụng một phân phối thiên lệch trong đó $\Pr(I = i \mid X_1, \dots, X_{l-1}) = p_{X_1 \dots X_{l-1}}(y_i) > 0$. Ước lượng $S$ cần được sửa đổi như thế nào để giá trị kỳ vọng của nó trong sơ đồ tổng quát này vẫn bằng $C()$?

- **55.** \[*M20*\] Nếu tất cả các chi phí $c(x_1, \dots, x_l)$ đều dương, hãy chỉ ra rằng các xác suất thiên lệch của bài tập 54 có thể được chọn theo một cách sao cho ước lượng $S$ luôn luôn chính xác tuyệt đối.

- **► 56.** \[*M25*\] Thủ tục tìm kiếm mã không dấu phẩy trong Thuật toán C thực chất không vừa khớp với khuôn mẫu của Thuật toán E, bởi vì nó tích hợp cơ chế nhìn trước, sắp thứ tự động, bộ nhớ khả nghịch, và những cải tiến khác cho các mô hình quay lui cơ bản. Làm thế nào có thể ước lượng đáng tin cậy thời gian chạy của nó bằng các phương pháp Monte Carlo?

- **57.** \[*HM21*\] Thuật toán E về mặt tiềm năng có thể đi theo $M$ đường đi khác nhau $X_1 \dots X_{l-1}$ trước khi kết thúc, trong đó $M$ là số lượng nút lá của cây quay lui. Giả sử các giá trị cuối cùng của $D$ tại các nút lá đó là $D^{(1)}$, $\dots$, $D^{(M)}$. Chứng minh rằng $(D^{(1)} \dots D^{(M)})^{1/M} \ge M$.

- **58.** \[27\] Bài toán đường đi của quân Vua trong văn bản là một trường hợp đặc biệt của bài toán tổng quát đếm các đường đi đơn từ đỉnh $s$ tới đỉnh $t$ trong một đồ thị cho trước.

  Ta có thể sinh ra những đường đi như vậy bằng các bước đi ngẫu nhiên xuất phát từ $s$ mà không bị mắc kẹt, nếu ta duy trì một bảng gồm các giá trị $\texttt{DIST}(v)$ cho tất cả các đỉnh $v$ chưa nằm trong đường đi, biểu diễn khoảng cách ngắn nhất từ $v$ tới $t$ đi qua các đỉnh chưa được sử dụng. Bởi vì với một bảng như vậy, tại mỗi bước ta chỉ việc di chuyển tới một đỉnh thỏa mãn $\texttt{DIST}(v) < \infty$.

  Hãy thiết kế một cách để cập nhật bảng $\texttt{DIST}$ một cách linh hoạt mà không phải làm những công việc dư thừa không cần thiết.

- **59.** \[26\] Một ZDD gồm $3,174,197$ nút có thể được xây dựng cho họ tất cả các đường đi đơn từ góc tới góc của quân Vua trên bàn cờ vua, bằng cách sử dụng phương pháp của bài tập 7.1.4–225. Hãy giải thích cách sử dụng ZDD này để tính (a) tổng độ dài của tất cả các đường đi; (b) số lượng đường đi chạm vào một tập con cho trước bất kỳ của các điểm tâm và/hoặc góc.

- **► 60.** \[20\] Hãy thử nghiệm với các bước đi ngẫu nhiên thiên lệch (xem bài tập 54), đánh trọng số cho mỗi nước đi không cụt đường của quân Vua tới một đỉnh mới $v$ bằng $1 + \texttt{DIST}(v)^2$ thay vì chọn mọi nước đi như vậy với cùng xác suất. Chiến lược này có cải thiện được kết quả so với Hình 70 hay không?

- **61.** \[*HM26*\] Gọi $P_n$ là số lượng các dãy số nguyên $x_1 \dots x_n$ sao cho $x_1 = 1$ và $1 \le x_{k+1} \le 2x_k$ với $1 \le k < n$. (Một vài giá trị đầu tiên là $1$, $2$, $6$, $26$, $166$, $1626$, $\dots$; dãy số này đã được giới thiệu bởi A. Cayley trong *Philosophical Magazine* (4) **13** (1857), 245–248, người đã chỉ ra rằng $P_n$ liệt kê số phân hoạch của $2^n - 1$ thành các lũy thừa của $2$.)

  - **a)** Chứng minh rằng $P_n$ là số lượng các biên dạng (profiles) khác nhau có thể có đối với một cây nhị phân có chiều cao $n$.
  - **b)** Tìm một cách hiệu quả để tính $P_n$ cho $n$ lớn. *Gợi ý:* Hãy xét dãy tổng quát hơn $P_n^{(m)}$, được định nghĩa tương tự nhưng với $x_1 = m$.
  - **c)** Sử dụng quy trình ước lượng của Định lý E để chứng minh rằng $P_n \ge 2^{\binom{n}{2}}/(n - 1)!$.

- **► 62.** \[22\] Khi các mặt của bốn khối lập phương được tô màu ngẫu nhiên bằng bốn màu, hãy ước lượng xác suất để câu đố “Instant Insanity” tương ứng có nghiệm duy nhất. Có bao nhiêu đồ thị $2$-chính quy có xu hướng xuất hiện trong suốt quá trình giải “phân tích nhân tử”?

- **63.** \[20\] Hãy tìm *năm* khối lập phương, mỗi mặt của chúng có một trong *năm* màu, và trong đó mỗi màu xuất hiện ít nhất năm lần, sao cho câu đố tương ứng có nghiệm duy nhất.

- **64.** \[24\] Lắp ghép năm khối lập phương có các chữ cái in hoa trên mỗi mặt, sử dụng các mẫu trải

![Bài tập 7.2.2–64: Năm mẫu trải khối lập phương](../../assets/vol4b/ex_7_2_2_64_cubes.png)

  Bằng cách mở rộng các nguyên lý của trò chơi “Instant Insanity”, hãy chỉ ra rằng các khối lập phương này có thể được đặt thành một hàng sao cho nhìn thấy được bốn từ có $5$ chữ cái. (Các chữ cái của mỗi từ phải có hướng nhất quán. Các chữ cái $\mathsf{C}$ và $\mathsf{U}$, $\mathsf{H}$ và $\mathsf{I}$, $\mathsf{N}$ và $\mathsf{Z}$ liên hệ với nhau qua phép quay $90^\circ$.)

<!-- [Vol. 4B | Book Page 60 | PDF Page 80] -->
<a id="page-60"></a>

- **65.** \[25\] Chứng minh rằng bài toán “Instant Insanity” suy rộng, với $n$ khối lập phương và $n$ màu trên các mặt của chúng, là NP-đầy đủ, mặc dù các trường hợp với $n$ nhỏ thì khá dễ.

- **► 66.** \[23\] (*Đĩa của Kẻ Ngốc — The Fool’s Disk.*) “Hãy xoay bốn chiếc đĩa của hình minh họa bên trái dưới đây sao cho bốn con số trên mỗi tia có tổng bằng $12$.” (Các tổng hiện tại là $4 + 3 + 2 + 4 = 13$, v.v.) Chứng minh rằng bài toán này phân tích thành nhân tử rất đẹp, nhờ đó có thể dễ dàng giải bằng tay.

![Các bài tập 7.2.2–66 và 67: Đĩa của Kẻ Ngốc và Câu đố Mười Ba của Thủy cung Hoàng gia](../../assets/vol4b/ex_7_2_2_66_67_puzzles.png)

- **► 67.** \[26\] (*Câu đố Mười Ba của Thủy cung Hoàng gia — The Royal Aquarium Thirteen Puzzle.*) “Hãy sắp xếp lại chín tấm thẻ của hình minh họa bên phải ở trên, có thể tùy ý xoay một số tấm đi một góc $180^\circ$, sao cho sáu tổng ngang của các chữ số màu xám và sáu tổng dọc của các chữ số màu đen đều bằng $13$.” (Các tổng hiện tại là $1 + 5 + 4 = 10$, $\dots$, $7 + 5 + 7 = 19$.) Tác giả của cuốn *Hoffmann’s Puzzles Old and New* (1893) đã tuyên bố rằng “Không có con đường hoàng gia nào dẫn tới lời giải. Thứ tự đúng đắn phải đạt tới thông qua các phép đổi chỗ liên tiếp cho đến khi các điều kiện được thỏa mãn.” Hãy chứng minh rằng ông ấy đã sai: Hãy “phân tích nhân tử” bài toán này và giải nó bằng tay.

- **► 68.** \[28\] (Johan de Ruiter, ngày 14 tháng 3 năm 2018.) Hãy điền một chữ số vào mỗi ô trống, sao cho mỗi ô đều nêu đúng số lượng các chữ số phân biệt mà nó trỏ tới.

![Bài tập 7.2.2–68: Câu đố chữ số ô trỏ mũi tên](../../assets/vol4b/ex_7_2_2_68_boxes.png)

- **69.** \[41\] Liệu có tồn tại một câu đố giống như bài tập 68 mà các gợi ý của nó chứa *nhiều hơn* $32$ chữ số của $\pi$ hay không?

- **70.** \[*HM40*\] (M. Bousquet-Mélou.) Xét các đường đi tự tránh từ góc trên bên trái của một lưới $m \times n$ tới góc dưới bên phải, trong đó mỗi bước chỉ đi lên, đi xuống, hoặc đi sang phải. Nếu ta sinh ngẫu nhiên những đường đi như vậy, thực hiện $1$ hoặc $2$ hoặc $3$ lựa chọn tại mỗi bước giống như trong Thuật toán E, thì giá trị kỳ vọng $\operatorname{E} D_{mn}$ chính là tổng số lượng các đường đi như vậy, $m^{n-1}$. Nhưng phương sai lại lớn hơn đáng kể: Hãy xây dựng các đa thức $P_m(z)$ và $Q_m(z)$ sao cho ta có $G_m(z) = \sum_{n=1}^\infty (\operatorname{E} D_{mn}^2) z^n = z P_m(z)/Q_m(z)$ với $m \ge 2$. Ví dụ, $G_3(z) = (z + z^2)/(1 - 9z - 6z^2) = z + 10z^2 + 96z^3 + 924z^4 + 8892z^5 + \cdots\,$. Hãy chứng minh thêm rằng $\operatorname{E} D_{mn}^2 = \Theta(\rho_m^n)$, trong đó $\rho_m = 2^m + O(1)$.

<!-- [Vol. 4B | Book Page 61 | PDF Page 81] -->
<a id="page-61"></a>

**Bảng 666**
HAI MƯƠI CÂU HỎI (XEM BÀI TẬP 71)

---

**1.** Câu hỏi đầu tiên có đáp án A là:
(A) $1$ $\qquad$ (B) $2$ $\qquad$ (C) $3$ $\qquad$ (D) $4$ $\qquad$ (E) $5$

**2.** Câu hỏi tiếp theo có cùng đáp án với câu hỏi này là:
(A) $4$ $\qquad$ (B) $6$ $\qquad$ (C) $8$ $\qquad$ (D) $10$ $\qquad$ (E) $12$

**3.** Hai câu hỏi liên tiếp duy nhất có đáp án giống hệt nhau là các câu hỏi:
(A) $15$ và $16$ $\quad$ (B) $16$ và $17$ $\quad$ (C) $17$ và $18$ $\quad$ (D) $18$ và $19$ $\quad$ (E) $19$ và $20$

**4.** Đáp án của câu hỏi này giống với đáp án của các câu hỏi:
(A) $10$ và $13$ $\quad$ (B) $14$ và $16$ $\quad$ (C) $7$ và $20$ $\quad$ (D) $1$ và $15$ $\quad$ (E) $8$ và $12$

**5.** Đáp án của câu hỏi $14$ là:
(A) B $\qquad$ (B) E $\qquad$ (C) C $\qquad$ (D) A $\qquad$ (E) D

**6.** Đáp án của câu hỏi này là:
(A) A $\qquad$ (B) B $\qquad$ (C) C $\qquad$ (D) D $\qquad$ (E) không phải các đáp án trên

**7.** Một đáp án xuất hiện nhiều lần nhất là:
(A) A $\qquad$ (B) B $\qquad$ (C) C $\qquad$ (D) D $\qquad$ (E) E

**8.** Bỏ qua những đáp án có số lần xuất hiện bằng nhau, đáp án ít phổ biến nhất là:
(A) A $\qquad$ (B) B $\qquad$ (C) C $\qquad$ (D) D $\qquad$ (E) E

**9.** Tổng số thứ tự của tất cả các câu hỏi có đáp án đúng và trùng với đáp án của câu hỏi này là:
(A) $\in [59\mathinner{..}62]$ $\quad$ (B) $\in [52\mathinner{..}55]$ $\quad$ (C) $\in [44\mathinner{..}49]$ $\quad$ (D) $\in [59\mathinner{..}67]$ $\quad$ (E) $\in [44\mathinner{..}53]$

**10.** Đáp án của câu hỏi $17$ là:
(A) D $\qquad$ (B) B $\qquad$ (C) A $\qquad$ (D) E $\qquad$ (E) sai

**11.** Số lượng câu hỏi có đáp án D là:
(A) $2$ $\qquad$ (B) $3$ $\qquad$ (C) $4$ $\qquad$ (D) $5$ $\qquad$ (E) $6$

**12.** Số lượng các câu hỏi *khác* có cùng đáp án với câu hỏi này bằng đúng số lượng các câu hỏi có đáp án là:
(A) B $\qquad$ (B) C $\qquad$ (C) D $\qquad$ (D) E $\qquad$ (E) không phải các đáp án trên

**13.** Số lượng câu hỏi có đáp án E là:
(A) $5$ $\qquad$ (B) $4$ $\qquad$ (C) $3$ $\qquad$ (D) $2$ $\qquad$ (E) $1$

**14.** Không có đáp án nào xuất hiện đúng bấy nhiêu lần:
(A) $2$ $\qquad$ (B) $3$ $\qquad$ (C) $4$ $\qquad$ (D) $5$ $\qquad$ (E) không phải các đáp án trên

**15.** Tập hợp các câu hỏi mang số thứ tự lẻ có đáp án A là:
(A) $\{7\}$ $\qquad$ (B) $\{9\}$ $\qquad$ (C) không phải $\{11\}$ $\qquad$ (D) $\{13\}$ $\qquad$ (E) $\{15\}$

**16.** Đáp án của câu hỏi $8$ giống với đáp án của câu hỏi:
(A) $3$ $\qquad$ (B) $2$ $\qquad$ (C) $13$ $\qquad$ (D) $18$ $\qquad$ (E) $20$

**17.** Đáp án của câu hỏi $10$ là:
(A) C $\qquad$ (B) D $\qquad$ (C) B $\qquad$ (D) A $\qquad$ (E) đúng

**18.** Số lượng các câu hỏi mang số thứ tự nguyên tố có đáp án là nguyên âm (A hoặc E) là:
(A) số nguyên tố $\qquad$ (B) số chính phương $\qquad$ (C) số lẻ $\qquad$ (D) số chẵn $\qquad$ (E) không

**19.** Câu hỏi cuối cùng có đáp án B là:
(A) $14$ $\qquad$ (B) $15$ $\qquad$ (C) $16$ $\qquad$ (D) $17$ $\qquad$ (E) $18$

**20.** Điểm số tối đa có thể đạt được trong bài kiểm tra này là:
(A) $18$ $\qquad$ (B) $19$ $\qquad$ (C) $20$ $\qquad$ (D) không xác định được
$\phantom{\text{(A) } 18 \qquad \text{(B) } 19 \qquad \text{(C) } 20}\quad$ (E) chỉ có thể đạt được bằng cách làm sai câu hỏi này

---

- **► 71.** \[*M29*\] (Donald R. Woods, 2000.) Hãy tìm tất cả các cách làm cực đại hóa số lượng câu trả lời đúng cho bảng câu hỏi trong Bảng 666. Mỗi câu hỏi phải được trả lời bằng một chữ cái từ A đến E. *Gợi ý:* Hãy bắt đầu bằng cách làm rõ ý nghĩa chính xác của bài tập này. Những câu trả lời nào là tốt nhất cho “bài toán khởi động” gồm hai câu hỏi, hai chữ cái sau đây?

  **1.** (A) Đáp án câu 2 là B. $\qquad\qquad$ (B) Đáp án câu 1 là A.
  **2.** (A) Đáp án câu 1 là đúng. $\qquad$ (B) Hoặc đáp án câu 2 sai hoặc đáp án câu 1 là A, nhưng không đồng thời cả hai.

- **72.** \[*HM28*\] Chứng minh rằng bài tập 71 có một câu trả lời đầy bất ngờ, hơi mang tính nghịch lý nếu thực hiện hai thay đổi đối với Bảng 666: 9(E) đổi thành ‘$\in [39\mathinner{..}43]$’; 15(C) đổi thành ‘$\{11\}$’.

<!-- [Vol. 4B | Book Page 62 | PDF Page 82] -->
<a id="page-62"></a>

- **► 73.** \[30\] (*Một câu đố chữ anacrostic không lời gợi ý.*) Các chữ cái của $29$ từ có năm chữ cái
  $$\underset{1}{\underline{\phantom{00}}}\,\underset{2}{\underline{\phantom{00}}}\,\underset{3}{\underline{\phantom{00}}}\,\underset{4}{\underline{\phantom{00}}}\,\underset{5}{\underline{\phantom{00}}},\quad \underset{6}{\underline{\phantom{00}}}\,\underset{7}{\underline{\phantom{00}}}\,\underset{8}{\underline{\phantom{00}}}\,\underset{9}{\underline{\phantom{00}}}\,\underset{10}{\underline{\phantom{00}}},\quad \underset{11}{\underline{\phantom{00}}}\,\underset{12}{\underline{\phantom{00}}}\,\underset{13}{\underline{\phantom{00}}}\,\underset{14}{\underline{\phantom{00}}}\,\underset{15}{\underline{\phantom{00}}},\quad \underset{16}{\underline{\phantom{00}}}\,\underset{17}{\underline{\phantom{00}}}\,\underset{18}{\underline{\phantom{00}}}\,\underset{19}{\underline{\phantom{00}}}\,\underset{20}{\underline{\phantom{00}}},\quad \dots,\quad \underset{141}{\underline{\phantom{00}}}\,\underset{142}{\underline{\phantom{00}}}\,\underset{143}{\underline{\phantom{00}}}\,\underset{144}{\underline{\phantom{00}}}\,\underset{145}{\underline{\phantom{00}}},$$
  tất cả đều thuộc về $\texttt{WORDS}(1000)$, đã được xáo trộn để tạo thành đoạn văn bản bí ẩn sau đây:
  $$\begin{aligned}
  &\underset{30}{\underline{\phantom{00}}}\,\underset{29}{\underline{\phantom{00}}}\,\underset{9}{\underline{\phantom{00}}}\quad \underset{140}{\underline{\phantom{00}}}\,\underset{12}{\underline{\phantom{00}}}\,\underset{13}{\underline{\phantom{00}}}\,\underset{145}{\underline{\phantom{00}}}\,\underset{90}{\underline{\phantom{00}}}\,\underset{45}{\underline{\phantom{00}}}\,\underset{99}{\underline{\phantom{00}}}\quad \underset{26}{\underline{\phantom{00}}}\,\underset{107}{\underline{\phantom{00}}}\quad \underset{47}{\underline{\phantom{00}}}\,\underset{84}{\underline{\phantom{00}}}\,\underset{53}{\underline{\phantom{00}}}\,\underset{51}{\underline{\phantom{00}}}\,\underset{27}{\underline{\phantom{00}}}\,\underset{133}{\underline{\phantom{00}}}\,\underset{39}{\underline{\phantom{00}}}\quad \underset{137}{\underline{\phantom{00}}}\,\underset{139}{\underline{\phantom{00}}}\quad \underset{66}{\underline{\phantom{00}}}\,\underset{112}{\underline{\phantom{00}}}\,\underset{69}{\underline{\phantom{00}}}\,\underset{14}{\underline{\phantom{00}}}\,\underset{8}{\underline{\phantom{00}}}\,\underset{20}{\underline{\phantom{00}}}\,\underset{91}{\underline{\phantom{00}}}\,\underset{129}{\underline{\phantom{00}}}\,\underset{70}{\underline{\phantom{00}}} \\[4pt]
  &\underset{16}{\underline{\phantom{00}}}\,\underset{7}{\underline{\phantom{00}}}\,\underset{93}{\underline{\phantom{00}}}\,\underset{19}{\underline{\phantom{00}}}\,\underset{85}{\underline{\phantom{00}}}\quad \underset{101}{\underline{\phantom{00}}}\,\underset{76}{\underline{\phantom{00}}}\,\underset{78}{\underline{\phantom{00}}}\,\underset{44}{\underline{\phantom{00}}}\,\underset{10}{\underline{\phantom{00}}}\,\underset{106}{\underline{\phantom{00}}}\,\underset{60}{\underline{\phantom{00}}}\quad \underset{118}{\underline{\phantom{00}}}\,\underset{119}{\underline{\phantom{00}}}\quad \underset{24}{\underline{\phantom{00}}}\,\underset{25}{\underline{\phantom{00}}}\,\underset{100}{\underline{\phantom{00}}}\quad \underset{1}{\underline{\phantom{00}}}\,\underset{5}{\underline{\phantom{00}}}\,\underset{64}{\underline{\phantom{00}}}\,\underset{11}{\underline{\phantom{00}}}\,\underset{71}{\underline{\phantom{00}}}\quad \underset{42}{\underline{\phantom{00}}}\,\underset{122}{\underline{\phantom{00}}}\,\underset{123}{\underline{\phantom{00}}} \\[4pt]
  &\underset{103}{\underline{\phantom{00}}}\,\underset{104}{\underline{\phantom{00}}}\,\underset{63}{\underline{\phantom{00}}}\,\underset{49}{\underline{\phantom{00}}}\,\underset{31}{\underline{\phantom{00}}}\,\underset{121}{\underline{\phantom{00}}}\,\underset{98}{\underline{\phantom{00}}}\,\underset{79}{\underline{\phantom{00}}}\,\underset{80}{\underline{\phantom{00}}}\quad \underset{46}{\underline{\phantom{00}}}\,\underset{48}{\underline{\phantom{00}}}\quad \underset{134}{\underline{\phantom{00}}}\,\underset{135}{\underline{\phantom{00}}}\,\underset{131}{\underline{\phantom{00}}}\quad \underset{143}{\underline{\phantom{00}}}\,\underset{96}{\underline{\phantom{00}}}\,\underset{142}{\underline{\phantom{00}}}\,\underset{120}{\underline{\phantom{00}}}\,\underset{50}{\underline{\phantom{00}}}\,\underset{132}{\underline{\phantom{00}}}\,\underset{33}{\underline{\phantom{00}}}\,\underset{43}{\underline{\phantom{00}}}\,\underset{34}{\underline{\phantom{00}}}\,\underset{40}{\underline{\phantom{00}}}.\quad \dots \\[4pt]
  &\underset{111}{\underline{\phantom{00}}}\,\underset{97}{\underline{\phantom{00}}}\,\underset{113}{\underline{\phantom{00}}}\,\underset{105}{\underline{\phantom{00}}}\,\underset{38}{\underline{\phantom{00}}}\,\underset{102}{\underline{\phantom{00}}}\,\underset{62}{\underline{\phantom{00}}}\,\underset{65}{\underline{\phantom{00}}}\,\underset{114}{\underline{\phantom{00}}}\quad \underset{74}{\underline{\phantom{00}}}\,\underset{82}{\underline{\phantom{00}}}\,\underset{81}{\underline{\phantom{00}}}\,\underset{83}{\underline{\phantom{00}}}\,\underset{136}{\underline{\phantom{00}}}\,\underset{37}{\underline{\phantom{00}}}\,\underset{21}{\underline{\phantom{00}}}\,\underset{61}{\underline{\phantom{00}}}\,\underset{88}{\underline{\phantom{00}}}\,\underset{86}{\underline{\phantom{00}}}\,\underset{55}{\underline{\phantom{00}}}\quad \bigl(\underset{32}{\underline{\phantom{00}}}\,\underset{35}{\underline{\phantom{00}}}\quad \underset{117}{\underline{\phantom{00}}}\,\underset{116}{\underline{\phantom{00}}}\,\underset{23}{\underline{\phantom{00}}}\,\underset{52}{\underline{\phantom{00}}} \\[4pt]
  &\underset{56}{\underline{\phantom{00}}}\,\underset{17}{\underline{\phantom{00}}}\,\underset{18}{\underline{\phantom{00}}}\,\underset{94}{\underline{\phantom{00}}}\,\underset{67}{\underline{\phantom{00}}}\quad \underset{128}{\underline{\phantom{00}}}\,\underset{15}{\underline{\phantom{00}}}\,\underset{57}{\underline{\phantom{00}}}\,\underset{58}{\underline{\phantom{00}}}\,\underset{89}{\underline{\phantom{00}}}\quad \underset{87}{\underline{\phantom{00}}}\,\underset{109}{\underline{\phantom{00}}}\quad \underset{2}{\underline{\phantom{00}}}\,\underset{4}{\underline{\phantom{00}}}\,\underset{6}{\underline{\phantom{00}}}\,\underset{28}{\underline{\phantom{00}}}\,\underset{95}{\underline{\phantom{00}}}\,\underset{3}{\underline{\phantom{00}}}\,\underset{126}{\underline{\phantom{00}}}\,\underset{77}{\underline{\phantom{00}}}\,\underset{144}{\underline{\phantom{00}}}\,\underset{54}{\underline{\phantom{00}}}\,\underset{41}{\underline{\phantom{00}}}\bigr)\quad \underset{68}{\underline{\phantom{00}}}\,\underset{115}{\underline{\phantom{00}}} \\[4pt]
  &\underset{75}{\underline{\phantom{00}}}\,\underset{138}{\underline{\phantom{00}}}\,\underset{73}{\underline{\phantom{00}}}\,\underset{124}{\underline{\phantom{00}}}\,\underset{36}{\underline{\phantom{00}}}\,\underset{130}{\underline{\phantom{00}}}\,\underset{127}{\underline{\phantom{00}}}\,\underset{141}{\underline{\phantom{00}}}\quad \underset{22}{\underline{\phantom{00}}}\,\underset{92}{\underline{\phantom{00}}}\quad \underset{72}{\underline{\phantom{00}}}\,\underset{59}{\underline{\phantom{00}}}\quad \underset{108}{\underline{\phantom{00}}}\,\underset{125}{\underline{\phantom{00}}}\,\underset{110}{\underline{\phantom{00}}}.
  \end{aligned}$$
  Hơn nữa, các chữ cái đầu tiên của chúng là $\underset{1}{\underline{\phantom{00}}}$, $\underset{6}{\underline{\phantom{00}}}$, $\underset{11}{\underline{\phantom{00}}}$, $\underset{16}{\underline{\phantom{00}}}$, $\dots$, $\underset{141}{\underline{\phantom{00}}}$ cho biết nguồn gốc của câu trích dẫn đó, vốn hoàn toàn bao gồm các từ tiếng Anh thông dụng. Câu trích dẫn đó nói gì?

- **74.** \[21\] Từ bí ẩn thứ mười lăm trong bài tập 73 là ‘$\underset{134}{\underline{\phantom{00}}}\,\underset{135}{\underline{\phantom{00}}}\,\underset{131}{\underline{\phantom{00}}}$’. Tại sao dạng đặc biệt của nó lại dẫn tới một *phép phân tích nhân tử* bộ phận cho bài toán đó?

- **► 75.** \[30\] (*Các tập con liên thông.*) Giả sử $v$ là một đỉnh của một đồ thị $G$ nào đó, và gọi $H$ là một tập con liên thông của $G$ có chứa $v$. Các đỉnh của $H$ có thể được liệt kê theo một cách chính tắc bằng cách bắt đầu với $v_0 \leftarrow v$ và sau đó đặt $v_1$, $v_2$, $\dots$ là các đỉnh kề của $v_0$ nằm trong $H$, tiếp theo là các đỉnh kề của $v_1$ nằm trong $H$ mà chưa được liệt kê, và cứ thế tiếp tục. (Ta giả sử rằng các đỉnh kề của mỗi đỉnh được liệt kê theo một thứ tự cố định nào đó.)

  Ví dụ, nếu $G$ là lưới $3 \times 3$ $P_3 \mathbin{\square} P_3$, có đúng $21$ tập con năm phần tử liên thông của nó chứa phần tử góc trên bên trái $v$. Các thứ tự chính tắc của chúng là

![Bài tập 7.2.2–75: 21 thứ tự chính tắc của các tập con năm phần tử liên thông của P_3 box P_3](../../assets/vol4b/ex_7_2_2_75_grids.png)

  nếu ta sắp thứ tự các đỉnh từ trên xuống dưới, từ trái sang phải khi liệt kê các đỉnh kề của chúng. (Các đỉnh được gán nhãn $\textcircled{\scriptsize 0}$, $\textcircled{\scriptsize 1}$, $\textcircled{\scriptsize 2}$, $\textcircled{\scriptsize 3}$, $\textcircled{\scriptsize 4}$ biểu thị $v_0$, $v_1$, $v_2$, $v_3$, $v_4$. Các đỉnh khác không nằm trong $H$.)

  Hãy thiết kế một thuật toán quay lui để sinh tất cả các tập con liên thông gồm $n$ phần tử có chứa một đỉnh xác định $v$, cho trước một đồ thị được biểu diễn theo định dạng SGB (vốn có các trường $\texttt{ARCS}$, $\texttt{TIP}$, và $\texttt{NEXT}$, như đã mô tả ở gần đầu Chương 7).

- **76.** \[23\] Sử dụng thuật toán của bài tập 75 để sinh *tất cả* các tập con liên thông gồm $n$ phần tử của một đồ thị $G$ cho trước. Đồ thị $P_n \mathbin{\square} P_n$ có bao nhiêu tập con như vậy, với $1 \le n \le 9$?

- **77.** \[*M22*\] Một tập con đạt tới được từ $v$ ($v$-reachable subset) của một đồ thị có hướng $G$ là một tập hợp đỉnh khác rỗng $H$ có tính chất là mọi $u \in H$ đều có thể đi tới được từ $v$ qua ít nhất một đường đi có hướng trong $G|H$. (Nói riêng, bản thân $v$ phải nằm trong $H$.)

  - **a)** Đồ thị có hướng $\vec{P}_3 \mathbin{\square} \vec{P}_3$ giống như $P_3 \mathbin{\square} P_3$, ngoại trừ việc tất cả các cung giữa các đỉnh đều có hướng đi xuống dưới hoặc sang phải. Những tập con nào trong số $21$ tập con liên thông ở bài tập 75 cũng đồng thời đạt tới được từ phần tử góc trên bên trái $v$ của $\vec{P}_3 \mathbin{\square} \vec{P}_3$?

<!-- [Vol. 4B | Book Page 63 | PDF Page 83] -->
<a id="page-63"></a>

  - **b)** Đúng hay sai: $H$ đạt tới được từ $v$ khi và chỉ khi $G|H$ chứa một cây khung có hướng đối ngẫu có gốc tại $v$. (Một cây có hướng có các cung $u \longrightarrow p_u$, trong đó $p_u$ là nút cha của nút không phải gốc $u$; trong một cây có hướng *đối ngẫu*, các cung có chiều ngược lại: $p_u \longrightarrow u$.)
  - **c)** Đúng hay sai: Nếu $G$ là đồ thị vô hướng, nghĩa là $w \longrightarrow u$ bất cứ khi nào $u \longrightarrow w$, thì các tập con đạt tới được từ $v$ của nó trùng với các tập con liên thông có chứa $v$.
  - **d)** Hãy sửa đổi thuật toán của bài tập 75 để nó sinh tất cả các tập con đạt tới được từ $v$ gồm $n$ phần tử của một đồ thị có hướng $G$, cho trước $n$, $v$, và $G$.

- **78.** \[22\] Mở rộng thuật toán của bài tập 77 cho các đồ thị có trọng số, trong đó mỗi đỉnh có một trọng số không âm: Hãy sinh tất cả các đồ thị con cảm sinh liên thông có tổng trọng số $w$ thỏa mãn $L \le w < U$.

- **► 79.** \[*M30*\] Tác giả và vợ sở hữu một cây đàn đại phong cầm (pipe organ) chứa $812$ ống sáo, mỗi ống ở trạng thái đang phát ra âm thanh hoặc im lặng. Do đó về mặt tiềm năng có thể tạo ra $2^{812}$ âm thanh khác nhau (bao gồm cả sự im lặng). Tuy nhiên, các ống sáo được điều khiển bởi một bàn điều khiển đàn organ truyền thống, vốn chỉ có $56 + 56 + 32 = 144$ phím đàn và bàn đạp có thể được chơi bằng tay và chân, cùng với $20$ công tắc bật-tắt để xác định các kết nối giữa phím đàn và ống sáo. Do đó thực chất chỉ có tối đa $2^{164}$ âm thanh khác nhau là có thể chơi được! Mục đích của bài tập này là xác định con số chính xác các âm thanh chơi được gồm $n$ ống sáo, với $n$ nhỏ.

  Các phím đàn là các vectơ nhị phân $s = s_0 s_1 \dots s_{55}$ và $g = g_0 g_1 \dots g_{55}$; các bàn đạp là $p = p_0 p_1 \dots p_{31}$; các công tắc điều khiển trên bàn đàn là $c = c_0 c_1 \dots c_{19}$; và các ống sáo là $r_{i,j}$ với $0 \le i < 16$ và $0 \le j < 56$. Dưới đây là các quy tắc chính xác xác định hoạt động của ống sáo $r_{i,j}$ theo các vectơ đầu vào $s$, $g$, $p$, và $c$ do người nghệ sĩ đàn organ điều khiển:
  $$\begin{aligned}
  r_{i,j} &= \begin{cases}
  c_i p_j \lor c_{i+15} p_{j-12}, & i \in \{0, 1\}; \\
  c_i p_j, & i \in \{2\};
  \end{cases} \\
  r_{i,j} &= \begin{cases}
  (c_i \lor c_{i+1}[j < 12]) s_j^*, & i \in \{3\}; \\
  c_i [j \ge 12] s_j^*, & i \in \{4, 8\}; \\
  c_i s_j^*, & i \in \{5, 6, 7\};
  \end{cases}
  \end{aligned}
  \qquad
  r_{i,j} = \begin{cases}
  (c_i \lor c_{i+1}[j < 12]) g_j^*, & i \in \{9\}; \\
  c_i [j \ge 12] g_j^*, & i \in \{10\}; \\
  c_i g_j^*, & i \in \{11, 12\}; \\
  (c_{13} \lor c_{14}) g_j^*, & i \in \{13\}; \\
  c_{14} g_j^*, & i \in \{14, 15\}.
  \end{cases}$$
  Ở đây $p_j = 0$ nếu $j < 0$ hoặc $j \ge 32$; $s_j^* = s_j \lor c_{17} g_j \lor c_{18} p_j$; $g_j^* = g_j \lor c_{19} p_j$. \[Theo thuật ngữ chuyên ngành đàn organ, mảng các ống sáo có $16$ “hàng ống” (ranks); các hàng ống $\{0, 1, 2\}$, $\{3, \dots, 8\}$, $\{9, \dots, 15\}$ tạo thành các bộ phận Pedal (Bàn đạp), Swell (Biểu cảm), và Great (Chính). Hàng ống $3$ và $4$ dùng chung $12$ ống trầm bên dưới của chúng, giống như hàng ống $9$ và $10$. Các hàng ống $13$, $14$, và $15$ tạo thành một “hỗn hợp” (mixture), $c_{14}$. Các hàng ống đơn vị $c_{15}$ và $c_{16}$ mở rộng hàng ống $0$ và $1$ lên cao hơn mười hai nốt. Các công tắc bàn đàn $c_{17}$, $c_{18}$, $c_{19}$ là các “bộ ghép” (couplers) Swell $\to$ Great, Swell $\to$ Pedal, Great $\to$ Pedal, giúp giải thích công thức cho $s_j^*$ và $g_j^*$.\]

  Một *âm thanh chơi được* (playable sound) $S$ là một tập hợp các cặp $(i, j)$ sao cho ta có $r_{i,j} = [(i, j) \in S]$ đối với ít nhất một cách chọn các vectơ đầu vào $s$, $g$, $p$, $c$. Ví dụ, hợp âm đầu tiên trong bản *Toccata cung Rê thứ* của Bach là âm thanh gồm $8$ ống sáo $\{(3, 33), (3, 45), (4, 33), (4, 45), (5, 33), (5, 45), (6, 33), (6, 45)\}$, có thể đạt được khi $s_{33} = s_{45} = c_3 = c_4 = c_5 = c_6 = 1$ và tất cả các đầu vào khác đều bằng $0$. Chúng ta muốn tìm số lượng $Q_n$ các âm thanh chơi được có $\|S\| = n$.

  - **a)** Có $16 \times 56$ biến $r_{i,j}$ nhưng chỉ có $812$ ống sáo thực tế, bởi vì một số hàng ống không đầy đủ. Với những cặp $(i, j)$ nào thì $r_{i,j}$ luôn luôn sai?
  - **b)** Đúng hay sai: Nếu $s \subseteq s'$, $g \subseteq g'$, $p \subseteq p'$, và $c \subseteq c'$, thì $r \subseteq r'$.
  - **c)** Chứng minh rằng mọi âm thanh chơi được đều có thể đạt được với $c_{17} = c_{18} = c_{19} = 0$.
  - **d)** Tìm một âm thanh chơi được gồm $5$ ống sáo mà trong đó chỉ có đúng năm giá trị thuộc các biến $s_j$, $g_j$, $p_j$, $c_j$ là khác không.
  - **e)** Với những $i$ và $i'$ nào thì các âm thanh gồm $2$ ống sáo $\{(i, 40), (i', 50)\}$ là chơi được?
  - **f)** Xác định $Q_1$ bằng tay, và giải thích tại sao nó lại nhỏ hơn $812$.
  - **g)** Xác định $Q_{811}$ bằng tay.
  - **h)** Xác định $Q_2$, $\dots$, $Q_{10}$ bằng máy tính, và so sánh chúng với $\binom{812}{2}$, $\dots$, $\binom{812}{10}$.

<!-- [Vol. 4B | Book Page 64 | PDF Page 84] -->
<a id="page-64"></a>

> *Chúng ta đang nắm giữ nhiều đầu mối trong tay,*
> *và rất có khả năng một trong số chúng sẽ dẫn lối chúng ta tới sự thật.*
> *Chúng ta có thể lãng phí thời gian khi lần theo một đầu mối sai,*
> *nhưng sớm hay muộn chúng ta ắt phải tìm ra đầu mối đúng.*
> — SHERLOCK HOLMES, trong *Con chó săn của dòng họ Baskerville* (1901)
>
> *Các Công thức nấu ăn sau đây không phải là một bộ sưu tập khô khan vô hồn gồm toàn*
> *những mảnh vụn, những miếng chắp vá, và những đoạn cắt dán từ các tác phẩm lỗi thời,*
> *mà là một sổ cái chân thực ghi chép các sự kiện thực hành . . .*
> *tác giả đã tự mình gánh vác một công việc lao nhọc mà có lẽ chưa một người viết sách dạy nấu ăn nào trước đây*
> *từng thử đương đầu; và không những đã tự tay chế biến, mà còn ăn thử*
> *từng Công thức một trước khi đặt bút ghi nó vào cuốn sách của mình.*
> — WILLIAM KITCHINER, *Apicius Redivivus; Or, The Cook’s Oracle* (1817)
>
> *Cũng giống như chúng tôi hy vọng bạn sẽ học hỏi được từ chúng tôi, chúng tôi đã học hỏi được từ bạn,*
> *từ những công thức nấu ăn và những lối tắt cùng những mẹo nhỏ và truyền thống*
> *mà bạn đã tử tế kể cho chúng tôi nghe.*
> *Không có sự giúp đỡ của bạn, quả thực, cuốn sách này đã không thể nào được viết nên.*
> — *McCall’s Cook Book* (1963)
