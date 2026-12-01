<!-- [Vol. 4A | Book Page 440 | PDF Page 457] -->
<a id="page-440"></a>

> *Giống như trong một cơ thể duy nhất có những cặp bộ phận riêng lẻ,*
> *được gọi bằng cùng một tên nhưng được phân biệt là phải và trái,*
> *cũng vậy khi những bài diễn thuyết của tôi đã đặt tiền đề về khái niệm sự điên rồ,*
> *như một khía cạnh chung duy nhất của bản tính con người,*
> *bài diễn thuyết phân chia phần bên trái*
> *đã lặp đi lặp lại việc bẻ nhỏ nó thành những phần ngày càng nhỏ hơn.*
> — SOCRATES, *Phædrus* 266A (khoảng 370 TCN)

### 7.2.1.6. Sinh tất cả các cây.

Đến đây chúng ta đã hoàn thành việc nghiên cứu các khái niệm cổ điển của giải tích tổ hợp: các bộ, các hoán vị, các tổ hợp, và các phân hoạch. Thế nhưng các nhà khoa học máy tính đã bổ sung thêm một lớp các cấu hình cơ bản khác vào kho tàng truyền thống, cụ thể là các cách sắp xếp phân cấp được biết đến với tên gọi là cây. Cây đâm chồi nảy lộc ở hầu khắp mọi nơi trong khoa học máy tính, như chúng ta đã thấy trong Mục 2.3 và trong gần như mọi mục tiếp theo của bộ sách *The Art of Computer Programming*. Do đó, bây giờ chúng ta chuyển sang nghiên cứu các thuật toán đơn giản giúp duyệt vét cạn các cây thuộc nhiều chủng loại khác nhau.

Trước hết chúng ta hãy ôn lại mối liên hệ cơ bản giữa các dấu ngoặc lồng nhau và các rừng cây. Ví dụ,

![Phương trình (1): Các dấu ngoặc lồng nhau với các đường nối cặp](../../assets/vol4a/eq_7_2_1_6_1.png)

$$\begin{array}{c}
\mathtt{1\ 2\ \ \ \ \ 3\ 4\ 5\ \ \ \ \ 6\ 7\ 8\ \ \ 9\ a\ \ \ \ \ \ \ b\ \ \ \ \ c\ d\ \ \ e\ f\ \ \ \ \ \ \ \ } \\
\mathtt{(\ (\ )\ )\ (\ (\ (\ )\ )\ (\ (\ (\ )\ (\ (\ )\ )\ )\ (\ )\ )\ (\ (\ )\ (\ (\ )\ )\ )\ )} \\
\mathtt{\ \ \ \ 1\ 2\ \ \ \ \ \ \ 3\ 4\ \ \ \ \ \ \ 5\ \ \ \ \ 6\ 7\ 8\ \ \ 9\ a\ \ \ \ \ b\ \ \ \ \ c\ d\ e\ f}
\end{array} \tag{1}$$

<!-- [Vol. 4A | Book Page 441 | PDF Page 458] -->
<a id="page-441"></a>

minh họa một xâu chứa mười lăm dấu ngoặc trái '$\mathtt{(}$' được gán nhãn $\mathtt{1}, \mathtt{2}, \dots, \mathtt{f}$, và mười lăm dấu ngoặc phải '$\mathtt{)}$' cũng được gán nhãn từ $\mathtt{1}$ đến $\mathtt{f}$; các đường màu xám bên dưới xâu cho thấy cách các dấu ngoặc ghép cặp với nhau để tạo thành mười lăm cặp $\mathtt{12}$, $\mathtt{21}$, $\mathtt{3f}$, $\mathtt{44}$, $\mathtt{53}$, $\mathtt{6a}$, $\mathtt{78}$, $\mathtt{85}$, $\mathtt{97}$, $\mathtt{a6}$, $\mathtt{b9}$, $\mathtt{ce}$, $\mathtt{db}$, $\mathtt{ed}$, và $\mathtt{fc}$. Xâu này tương ứng với rừng

![Phương trình (2): Rừng tương ứng với các dấu ngoặc lồng nhau](../../assets/vol4a/eq_7_2_1_6_2.png)

$$\text{[Rừng gồm hai cây có gốc }\textcircled{\scriptsize\texttt{12}}\text{ và }\textcircled{\scriptsize\texttt{3f}}\text{]} \tag{2}$$

trong đó các nút là $\textcircled{\scriptsize\texttt{12}}$, $\textcircled{\scriptsize\texttt{21}}$, $\textcircled{\scriptsize\texttt{3f}}, \dots, \textcircled{\scriptsize\texttt{fc}}$ theo thứ tự trước (*preorder* — được sắp theo tọa độ thứ nhất) và $\textcircled{\scriptsize\texttt{21}}$, $\textcircled{\scriptsize\texttt{12}}$, $\textcircled{\scriptsize\texttt{53}}, \dots, \textcircled{\scriptsize\texttt{3f}}$ theo thứ tự sau (*postorder* — được sắp theo tọa độ thứ hai). Nếu ta hình dung một con sâu bò quanh chu vi của rừng,

![Phương trình (3): Con sâu bò quanh chu vi của rừng](../../assets/vol4a/eq_7_2_1_6_3.png)

$$\text{[Phép duyệt chu vi của rừng trong (2)]} \tag{3}$$

nhìn thấy một dấu '$\mathtt{(}$' mỗi khi nó đi qua mép trái của một nút và một dấu '$\mathtt{)}$' mỗi khi nó đi qua mép phải của một nút, thì con sâu đó sẽ khôi phục lại được xâu ban đầu $(1)$.

Đến lượt mình, rừng trong $(2)$ lại tương ứng với cây nhị phân

![Phương trình (4): Cây nhị phân tương ứng với rừng trong (2)](../../assets/vol4a/eq_7_2_1_6_4.png)

$$\text{[Cây nhị phân có gốc }\textcircled{\scriptsize\texttt{12}}\text{ tương ứng với (2)]} \tag{4}$$

thông qua "tương ứng tự nhiên" đã thảo luận trong Mục 2.3.2; ở đây các nút là $\textcircled{\scriptsize\texttt{21}}$, $\textcircled{\scriptsize\texttt{12}}$, $\textcircled{\scriptsize\texttt{53}}, \dots, \textcircled{\scriptsize\texttt{3f}}$ theo thứ tự *đối xứng* (*symmetric order*), còn được gọi là thứ tự giữa (*inorder*). Cây con trái của nút $\textcircled{\scriptsize$x$}$ trong cây nhị phân là nút con trái nhất của $\textcircled{\scriptsize$x$}$ trong rừng, hoặc là một "nút ngoài" $\square$ nếu $\textcircled{\scriptsize$x$}$ không có con. Cây con phải của $\textcircled{\scriptsize$x$}$ trong cây nhị phân là anh em ruột bên phải của nó trong rừng, hoặc là $\square$ nếu $\textcircled{\scriptsize$x$}$ là nút con phải nhất trong gia đình của nó. Gốc của các cây trong rừng được xem là anh em ruột của nhau, và gốc trái nhất của rừng là gốc của cây nhị phân.

<!-- [Vol. 4A | Book Page 442 | PDF Page 459] -->
<a id="page-442"></a>

#### Bảng 1
CÁC DẤU NGOẶC LỒNG NHAU VÀ CÁC ĐỐI TƯỢNG LIÊN QUAN KHI $n = 4$

![Bảng 1: Các dấu ngoặc lồng nhau và các đối tượng liên quan khi n = 4](../../assets/vol4a/table_7_2_1_6_1.png)

| $a_1 a_2 \dots a_8$ | rừng | cây nhị phân | $d_1 d_2 d_3 d_4$ | $z_1 z_2 z_3 z_4$ | $p_1 p_2 p_3 p_4$ | $c_1 c_2 c_3 c_4$ | ghép cặp |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $\mathtt{()()()()}$ | $\circ\ \circ\ \circ\ \circ$ | *(xem Hình)* | $1111$ | $1357$ | $1234$ | $0000$ | $(1,2)(3,4)(5,6)(7,8)$ |
| $\mathtt{()()(())}$ | $\circ\ \circ\ \text{I}$ | *(xem Hình)* | $1102$ | $1356$ | $1243$ | $0001$ | $(1,2)(3,4)(5,8)(6,7)$ |
| $\mathtt{()(())()}$ | $\circ\ \text{I}\ \circ$ | *(xem Hình)* | $1021$ | $1347$ | $1324$ | $0010$ | $(1,2)(3,6)(4,5)(7,8)$ |
| $\mathtt{()(()())}$ | $\circ\ \wedge$ | *(xem Hình)* | $1012$ | $1346$ | $1342$ | $0011$ | $(1,2)(3,8)(4,5)(6,7)$ |
| $\mathtt{()((()))}$ | $\circ\ \text{I}_3$ | *(xem Hình)* | $1003$ | $1345$ | $1432$ | $0012$ | $(1,2)(3,8)(4,7)(5,6)$ |
| $\mathtt{(())()()}$ | $\text{I}\ \circ\ \circ$ | *(xem Hình)* | $0211$ | $1257$ | $2134$ | $0100$ | $(1,4)(2,3)(5,6)(7,8)$ |
| $\mathtt{(())(())}$ | $\text{I}\ \text{I}$ | *(xem Hình)* | $0202$ | $1256$ | $2143$ | $0101$ | $(1,4)(2,3)(5,8)(6,7)$ |
| $\mathtt{(()())()}$ | $\wedge\ \circ$ | *(xem Hình)* | $0121$ | $1247$ | $2314$ | $0110$ | $(1,6)(2,3)(4,5)(7,8)$ |
| $\mathtt{(()()())}$ | $\text{3-sao}$ | *(xem Hình)* | $0112$ | $1246$ | $2341$ | $0111$ | $(1,8)(2,3)(4,5)(6,7)$ |
| $\mathtt{(()(()))}$ | $\text{móc-trái}$ | *(xem Hình)* | $0103$ | $1245$ | $2431$ | $0112$ | $(1,8)(2,3)(4,7)(5,6)$ |
| $\mathtt{((()))()}$ | $\text{I}_3\ \circ$ | *(xem Hình)* | $0031$ | $1237$ | $3214$ | $0120$ | $(1,6)(2,5)(3,4)(7,8)$ |
| $\mathtt{((())())}$ | $\text{móc-phải}$ | *(xem Hình)* | $0022$ | $1236$ | $3241$ | $0121$ | $(1,8)(2,5)(3,4)(6,7)$ |
| $\mathtt{((()()))}$ | $\text{cây-Y}$ | *(xem Hình)* | $0013$ | $1235$ | $3421$ | $0122$ | $(1,8)(2,7)(3,4)(5,6)$ |
| $\mathtt{(((())))}$ | $\text{I}_4$ | *(xem Hình)* | $0004$ | $1234$ | $4321$ | $0123$ | $(1,8)(2,7)(3,6)(4,5)$ |

Một xâu $a_1 a_2 \dots a_{2n}$ gồm các dấu ngoặc là được lồng nhau hợp lệ khi và chỉ khi nó chứa $n$ lần xuất hiện của '$\mathtt{(}$' và $n$ lần xuất hiện của '$\mathtt{)}$', trong đó dấu '$\mathtt{(}$' thứ $k$ đứng trước dấu '$\mathtt{)}$' thứ $k$ với $1 \le k \le n$. Cách dễ nhất để duyệt tất cả các xâu ngoặc lồng nhau là thăm chúng theo thứ tự từ điển. Thuật toán sau đây, vốn coi '$\mathtt{)}$' là nhỏ hơn '$\mathtt{(}$' theo thứ tự từ điển, bao gồm một số tinh chỉnh nhằm tăng hiệu quả do I. Semba đề xuất [*Inf. Processing Letters* **12** (1981), 188–192]:

<!-- [Vol. 4A | Book Page 443 | PDF Page 460] -->
<a id="page-443"></a>

**Thuật toán P** (*Các dấu ngoặc lồng nhau theo thứ tự từ điển*). Cho một số nguyên $n \ge 2$, thuật toán này sinh tất cả các xâu $a_1 a_2 \dots a_{2n}$ gồm các dấu ngoặc lồng nhau.
- **P1.** [Khởi tạo.] Đặt $a_{2k-1} \leftarrow \text{'}\mathtt{(}\text{'}$ và $a_{2k} \leftarrow \text{'}\mathtt{)}\text{'}$ với $1 \le k \le n$; đồng thời đặt $a_0 \leftarrow \text{'}\mathtt{)}\text{'}$ và $m \leftarrow 2n - 1$. (Ta sử dụng $a_0$ làm lính canh ở bước P4.)
- **P2.** [Thăm.] Thăm xâu lồng nhau $a_1 a_2 \dots a_{2n}$. (Tại thời điểm này $a_m = \text{'}\mathtt{(}\text{'}$, và $a_k = \text{'}\mathtt{)}\text{'}$ với $m < k \le 2n$.)
- **P3.** [Trường hợp dễ?] Đặt $a_m \leftarrow \text{'}\mathtt{)}\text{'}$. Sau đó nếu $a_{m-1} = \text{'}\mathtt{)}\text{'}$, đặt $a_{m-1} \leftarrow \text{'}\mathtt{(}\text{'}$, $m \leftarrow m - 1$, và quay lại bước P2.
- **P4.** [Tìm $j$.] Đặt $j \leftarrow m - 1$ và $k \leftarrow 2n - 1$. Trong khi $a_j = \text{'}\mathtt{(}\text{'}$, đặt $a_j \leftarrow \text{'}\mathtt{)}\text{'}$, $a_k \leftarrow \text{'}\mathtt{(}\text{'}$, $j \leftarrow j - 1$, và $k \leftarrow k - 2$.
- **P5.** [Tăng $a_j$.] Kết thúc thuật toán nếu $j = 0$. Ngược lại, đặt $a_j \leftarrow \text{'}\mathtt{(}\text{'}$, $m \leftarrow 2n - 1$, và quay lại bước P2. $\blacksquare$

Chúng ta sẽ thấy ở phần sau rằng vòng lặp trong bước P4 hầu như luôn rất ngắn: Thao tác $a_j \leftarrow \text{'}\mathtt{)}\text{'}$ trung bình chỉ được thực hiện khoảng $\frac{1}{3}$ lần trên mỗi xâu lồng nhau được thăm.

Tại sao Thuật toán P hoạt động đúng? Gọi $A_{pq}$ là dãy tất cả các xâu $\alpha$ chứa $p$ dấu ngoặc trái và $q \ge p$ dấu ngoặc phải, trong đó $\mathtt{(}^{q-p}\alpha$ được lồng nhau hợp lệ, được liệt kê theo thứ tự từ điển. Khi đó Thuật toán P có nhiệm vụ sinh ra $A_{nn}$, trong đó dễ thấy rằng $A_{pq}$ tuân theo các quy tắc đệ quy

$$A_{pq} = \mathtt{)}\,A_{p(q-1)},\ \mathtt{(}\,A_{(p-1)q}, \quad \text{nếu } 0 \le p \le q \ne 0; \qquad A_{00} = \epsilon; \tag{5}$$

ngoài ra $A_{pq}$ rỗng nếu $p < 0$ hoặc $p > q$. Phần tử đầu tiên của $A_{pq}$ là $\mathtt{)}^{q-p}\mathtt{()}\dots\mathtt{()}$, trong đó có $p$ cặp '$\mathtt{()}$'; phần tử cuối cùng là $\mathtt{(}^p\mathtt{)}^q$. Như vậy quá trình sinh theo thứ tự từ điển bao gồm việc quét từ bên phải sang cho đến khi tìm thấy một xâu hậu tố có dạng $a_j \dots a_{2n} = \mathtt{)\,(}^{p+1}\mathtt{)}^q$ rồi thay thế nó bằng $\mathtt{()}^{q+1-p}\mathtt{()}\dots\mathtt{()}$. Các bước P4 và P5 thực hiện việc này một cách hiệu quả, trong khi bước P3 xử lý trường hợp đơn giản $p = 0$.

Bảng 1 minh họa kết quả đầu ra của Thuật toán P khi $n = 4$, cùng với rừng và cây nhị phân tương ứng như trong $(2)$ và $(4)$. Một số đối tượng tổ hợp tương đương khác cũng xuất hiện trong Bảng 1: Ví dụ, một xâu gồm các dấu ngoặc lồng nhau có thể được mã hóa độ dài loạt (*run-length encoded*) dưới dạng

$$\mathtt{(}\,\mathtt{)}^{d_1}\mathtt{(}\,\mathtt{)}^{d_2}\dots\mathtt{(}\,\mathtt{)}^{d_n}, \tag{6}$$

trong đó các số nguyên không âm $d_1 d_2 \dots d_n$ được đặc trưng bởi các ràng buộc

$$d_1 + d_2 + \dots + d_k \le k \quad \text{với } 1 \le k < n; \qquad d_1 + d_2 + \dots + d_n = n. \tag{7}$$

Ta cũng có thể biểu diễn các dấu ngoặc lồng nhau bằng dãy $z_1 z_2 \dots z_n$, dùng để chỉ định các chỉ số nơi các dấu ngoặc trái xuất hiện. Về bản chất, $z_1 z_2 \dots z_n$ là một trong số $\binom{2n}{n}$ tổ hợp chập $n$ phần tử từ tập hợp $\{1, 2, \dots, 2n\}$, chịu các ràng buộc đặc biệt

$$z_{k-1} < z_k < 2k \qquad \text{với } 1 \le k \le n, \tag{8}$$

nếu ta giả sử rằng $z_0 = 0$. Các số $z$ tất nhiên có liên hệ với các số $d$:

$$d_k = z_{k+1} - z_k - 1 \qquad \text{với } 1 \le k < n. \tag{9}$$

Thuật toán P trở nên đặc biệt đơn giản khi nó được viết lại để sinh các tổ hợp $z_1 z_2 \dots z_n$ thay vì các xâu $a_1 a_2 \dots a_{2n}$. (Xem bài tập 2.)

<!-- [Vol. 4A | Book Page 444 | PDF Page 461] -->
<a id="page-444"></a>

Một xâu ngoặc cũng có thể được biểu diễn bằng hoán vị $p_1 p_2 \dots p_n$, trong đó dấu ngoặc phải thứ $k$ khớp với dấu ngoặc trái thứ $p_k$; nói cách khác, nút thứ $k$ của rừng liên kết xét theo thứ tự sau chính là nút thứ $p_k$ xét theo thứ tự trước. Theo bài tập 2.3.2–20, nút $j$ là một hậu duệ (thực sự) của nút $k$ trong rừng khi và chỉ khi $j < k$ và $p_j > p_k$, khi ta gán nhãn các nút theo thứ tự sau. Bảng nghịch thế $c_1 c_2 \dots c_n$ đặc trưng hóa hoán vị này theo quy tắc có đúng $c_k$ phần tử nằm bên phải $k$ mà nhỏ hơn $k$ (xem bài tập 5.1.1–7); các bảng nghịch thế hợp lệ có $c_1 = 0$ và

$$0 \le c_{k+1} \le c_k + 1 \qquad \text{với } 1 \le k < n. \tag{10}$$

Hơn nữa, bài tập 3 chứng minh rằng $c_k$ là mức (*level*) của nút thứ $k$ theo thứ tự trước của rừng (tức là độ sâu của dấu ngoặc trái thứ $k$), một sự kiện tương đương với công thức

$$c_k = 2k - 1 - z_k. \tag{11}$$

Bảng 1 và bài tập 6 cũng minh họa một kiểu *ghép cặp* (*matching*) đặc biệt, qua đó $2n$ người ngồi quanh một bàn tròn có thể đồng thời bắt tay nhau mà không bị giao cắt.

Như vậy Thuật toán P quả thực rất hữu ích. Thế nhưng nếu mục tiêu của chúng ta là sinh tất cả các cây nhị phân, được biểu diễn bởi các liên kết trái $l_1 l_2 \dots l_n$ và các liên kết phải $r_1 r_2 \dots r_n$, thì dãy thứ tự từ điển trong Bảng 1 lại khá bất tiện; dữ liệu mà ta cần để đi từ một cây sang cây kế tiếp của nó không có sẵn một cách dễ dàng. May mắn thay, cũng có sẵn một lược đồ thay thế tài tình để sinh trực tiếp tất cả các cây nhị phân liên kết:

**Thuật toán B** (*Cây nhị phân*). Cho $n \ge 1$, thuật toán này sinh tất cả các cây nhị phân có $n$ nút trong, biểu diễn chúng thông qua các liên kết trái $l_1 l_2 \dots l_n$ và các liên kết phải $r_1 r_2 \dots r_n$, với các nút được gán nhãn theo thứ tự trước. (Như vậy, chẳng hạn, nút 1 luôn là gốc, và $l_k$ hoặc bằng $k + 1$ hoặc bằng 0; nếu $l_1 = 0$ và $n > 1$ thì $r_1 = 2$.)
- **B1.** [Khởi tạo.] Đặt $l_k \leftarrow k + 1$ và $r_k \leftarrow 0$ với $1 \le k < n$; đồng thời đặt $l_n \leftarrow r_n \leftarrow 0$, và đặt $l_{n+1} \leftarrow 1$ (để thuận tiện trong bước B3).
- **B2.** [Thăm.] Thăm cây nhị phân được biểu diễn bởi $l_1 l_2 \dots l_n$ và $r_1 r_2 \dots r_n$.
- **B3.** [Tìm $j$.] Đặt $j \leftarrow 1$. Trong khi $l_j = 0$, đặt $r_j \leftarrow 0$, $l_j \leftarrow j + 1$, và $j \leftarrow j + 1$. Sau đó kết thúc thuật toán nếu $j > n$.
- **B4.** [Tìm $k$ và $y$.] Đặt $y \leftarrow l_j$ và $k \leftarrow 0$. Trong khi $r_y > 0$, đặt $k \leftarrow y$ và $y \leftarrow r_y$.
- **B5.** [Thăng cấp $y$.] Nếu $k > 0$, đặt $r_k \leftarrow 0$; ngược lại đặt $l_j \leftarrow 0$. Sau đó đặt $r_y \leftarrow r_j$, $r_j \leftarrow y$, và quay lại bước B2. $\blacksquare$

[Xem W. Skarbek, *Theoretical Computer Science* **57** (1988), 153–159; bước B3 sử dụng một ý tưởng của J. Korsh.] Bài tập 44 chứng minh rằng các vòng lặp ở bước B3 và B4 đều có xu hướng rất ngắn. Thực vậy, trung bình chỉ cần chưa tới 9 lần tham chiếu bộ nhớ để biến đổi một cây nhị phân liên kết thành cây kế tiếp của nó.

Bảng 2 hiển thị mười bốn cây nhị phân được sinh ra khi $n = 4$, cùng với các rừng tương ứng của chúng và hai dãy có liên quan: Các mảng $e_1 e_2 \dots e_n$ và $s_1 s_2 \dots s_n$ được định nghĩa bởi tính chất là nút $k$ theo thứ tự trước có $e_k$ nút con và $s_k$ hậu duệ trong rừng liên kết. (Như vậy $s_k$ là kích thước của cây con trái của $k$ trong cây nhị phân; ngoài ra, $s_k + 1$ là độ dài của liên kết $\mathtt{SCOPE}$ theo nghĩa của 2.3.3–(5).) Cột tiếp theo lặp lại mười bốn rừng của Bảng 1 theo thứ tự từ điển của Thuật toán P, nhưng được phản chiếu gương từ trái sang phải.

<!-- [Vol. 4A | Book Page 445 | PDF Page 462] -->
<a id="page-445"></a>

#### Bảng 2
CÁC CÂY NHỊ PHÂN LIÊN KẾT VÀ CÁC ĐỐI TƯỢNG LIÊN QUAN KHI $n = 4$

![Bảng 2: Các cây nhị phân liên kết và các đối tượng liên quan khi n = 4](../../assets/vol4a/table_7_2_1_6_2.png)

| $l_1 l_2 l_3 l_4$ | $r_1 r_2 r_3 r_4$ | cây nhị phân | rừng | $e_1 e_2 e_3 e_4$ | $s_1 s_2 s_3 s_4$ | rừng đối từ điển | em trái/con phải |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $2340$ | $0000$ | *(xem Hình)* | $\text{I}_4$ | $1110$ | $3210$ | $\circ\ \circ\ \circ\ \circ$ | *(xem Hình)* |
| $0340$ | $2000$ | *(xem Hình)* | $\circ\ \text{I}_3$ | $0110$ | $0210$ | $\text{I}\ \circ\ \circ$ | *(xem Hình)* |
| $2040$ | $0300$ | *(xem Hình)* | $\text{móc-trái}$ | $2010$ | $3010$ | $\circ\ \text{I}\ \circ$ | *(xem Hình)* |
| $2040$ | $3000$ | *(xem Hình)* | $\text{I}\ \text{I}$ | $1010$ | $1010$ | $\wedge\ \circ$ | *(xem Hình)* |
| $0040$ | $2300$ | *(xem Hình)* | $\circ\ \circ\ \text{I}$ | $0010$ | $0010$ | $\text{I}_3\ \circ$ | *(xem Hình)* |
| $2300$ | $0040$ | *(xem Hình)* | $\text{cây-Y}$ | $1200$ | $3200$ | $\circ\ \circ\ \text{I}$ | *(xem Hình)* |
| $0300$ | $2040$ | *(xem Hình)* | $\circ\ \wedge$ | $0200$ | $0200$ | $\text{I}\ \text{I}$ | *(xem Hình)* |
| $2300$ | $0400$ | *(xem Hình)* | $\text{móc-phải}$ | $2100$ | $3100$ | $\circ\ \wedge$ | *(xem Hình)* |
| $2300$ | $4000$ | *(xem Hình)* | $\text{I}_3\ \circ$ | $1100$ | $2100$ | $\text{3-sao}$ | *(xem Hình)* |
| $0300$ | $2400$ | *(xem Hình)* | $\circ\ \text{I}\ \circ$ | $0100$ | $0100$ | $\text{móc-phải}$ | *(xem Hình)* |
| $2000$ | $0340$ | *(xem Hình)* | $\text{3-sao}$ | $3000$ | $3000$ | $\circ\ \text{I}_3$ | *(xem Hình)* |
| $2000$ | $4300$ | *(xem Hình)* | $\wedge\ \circ$ | $2000$ | $2000$ | $\text{móc-trái}$ | *(xem Hình)* |
| $2000$ | $3040$ | *(xem Hình)* | $\text{I}\ \circ\ \circ$ | $1000$ | $1000$ | $\text{cây-Y}$ | *(xem Hình)* |
| $0000$ | $2340$ | *(xem Hình)* | $\circ\ \circ\ \circ\ \circ$ | $0000$ | $0000$ | $\text{I}_4$ | *(xem Hình)* |

Và cột cuối cùng hiển thị cây nhị phân biểu diễn rừng đối từ điển (*colex forest*); tình cờ nó cũng biểu diễn chính rừng ở cột 4, nhưng bằng các liên kết trỏ tới anh em ruột bên trái và nút con bên phải thay vì trỏ tới nút con bên trái và anh em ruột bên phải. Cột cuối cùng này cung cấp một mối liên hệ thú vị giữa các dấu ngoặc lồng nhau và các cây nhị phân, qua đó cho chúng ta một cái nhìn sâu sắc về lý do tại sao Thuật toán B lại đúng đắn (xem bài tập 19).

<!-- [Vol. 4A | Book Page 446 | PDF Page 463] -->
<a id="page-446"></a>

#### \*Mã Gray cho cây.

Những kinh nghiệm trước đây của chúng ta với các cấu hình tổ hợp khác gợi ý rằng có lẽ ta có thể sinh các dấu ngoặc và các cây bằng cách chỉ thực hiện những nhiễu loạn nhỏ để đi từ một thực thể này sang một thực thể khác. Và quả thực, có ít nhất ba cách rất đẹp để đạt được mục tiêu này.

Trước hết hãy xét trường hợp các dấu ngoặc lồng nhau, mà ta có thể biểu diễn bằng các dãy $z_1 z_2 \dots z_n$ thỏa mãn điều kiện $(8)$. Một cách "gần hoàn hảo" để sinh tất cả các tổ hợp như vậy, theo nghĩa của Mục 7.2.1.3, là một cách trong đó ta duyệt qua mọi khả năng sao cho có một thành phần $z_j$ nào đó thay đổi một lượng $\pm 1$ hoặc $\pm 2$ ở mỗi bước; điều này có nghĩa là ta đi từ mỗi xâu ngoặc sang xâu kế tiếp của nó bằng cách đơn giản đổi chỗ hoặc $\mathtt{()} \leftrightarrow \mathtt{)(}$ hoặc $\mathtt{())} \leftrightarrow \mathtt{))(}$ ở lân cận của dấu ngoặc trái thứ $j$. Dưới đây là một cách để thực hiện công việc này khi $n = 4$:

$$1357, 1356, 1346, 1345, 1347, 1247, 1245, 1246, 1236, 1234, 1235, 1237, 1257, 1256.$$

Và ta có thể mở rộng bất kỳ lời giải nào cho $n - 1$ thành một lời giải cho $n$, bằng cách lấy mỗi cấu hình $z_1 z_2 \dots z_{n-1}$ rồi cho $z_n$ chạy qua tất cả các giá trị hợp lệ của nó bằng *thứ tự hướng tâm* (*endo-order*) hoặc thứ tự đảo ngược của nó như trong 7.2.1.3–(45), tiến xuống dưới bắt đầu từ $2n - 2$ rồi quay ngược lên đến $2n - 1$ hoặc ngược lại, đồng thời bỏ qua tất cả các phần tử $\le z_{n-1}$.

**Thuật toán N** (*Các dấu ngoặc lồng nhau gần hoàn hảo*). Thuật toán này thăm tất cả các $n$-tổ hợp $z_1 \dots z_n$ của $\{1, \dots, 2n\}$ biểu diễn các chỉ số của các dấu ngoặc trái trong một xâu lồng nhau, mỗi lần chỉ thay đổi một chỉ số. Quá trình được điều khiển bởi một mảng phụ trợ $g_1 \dots g_n$ biểu diễn các đích tạm thời.
- **N1.** [Khởi tạo.] Đặt $z_j \leftarrow 2j - 1$ và $g_j \leftarrow 2j - 2$ với $1 \le j \le n$.
- **N2.** [Thăm.] Thăm $n$-tổ hợp $z_1 \dots z_n$. Sau đó đặt $j \leftarrow n$.
- **N3.** [Tìm $j$.] Nếu $z_j = g_j$, đặt $g_j \leftarrow g_j \oplus 1$ (qua đó lấy phần bù của bit có trọng số nhỏ nhất), $j \leftarrow j - 1$, và lặp lại bước này.
- **N4.** [Chặng nước rút?] Nếu $g_j - z_j$ là chẵn, đặt $z_j \leftarrow z_j + 2$ và quay lại bước N2.
- **N5.** [Giảm hoặc quay đầu.] Đặt $t \leftarrow z_j - 2$. Nếu $t < 0$, kết thúc thuật toán. Ngược lại, nếu $t \le z_{j-1}$, đặt $t \leftarrow t + 2[t < z_{j-1}] + 1$. Cuối cùng đặt $z_j \leftarrow t$ và quay lại bước N2. $\blacksquare$

[Một thuật toán có phần tương tự đã được giới thiệu bởi D. Roelants van Baronaigien trong *J. Algorithms* **35** (2000), 100–107; xem thêm Xiang, Ushijima, và Tang, *Inf. Proc. Letters* **76** (2000), 169–174. F. Ruskey và A. Proskurowski, trong *J. Algorithms* **11** (1990), 68–84, trước đó đã chỉ ra cách xây dựng các mã Gray *hoàn hảo* cho tất cả các bảng $z_1 \dots z_n$ khi $n \ge 4$ là số chẵn, nhờ đó chỉ làm thay đổi một $z_j$ nào đó một lượng $\pm 1$ ở mọi bước; nhưng phép dựng của họ khá phức tạp, và chưa có lược đồ hoàn hảo đã biết nào đủ đơn giản để có thể sử dụng trong thực tế. Bài tập 48 chỉ ra rằng sự hoàn hảo là bất khả thi khi $n \ge 5$ là số lẻ.]

Nếu mục tiêu của chúng ta là sinh các cấu trúc cây liên kết thay vì các xâu dấu ngoặc, thì sự hoàn hảo của các thay đổi trên chỉ số $z$ là chưa đủ tốt, bởi vì các phép hoán đổi đơn giản như $\mathtt{()} \leftrightarrow \mathtt{)(}$ không nhất thiết tương ứng với các thao tác liên kết đơn giản. Một cách tiếp cận tốt hơn nhiều có thể dựa trên các thuật toán "xoay" (*rotation*) mà nhờ chúng ta đã

<!-- [Vol. 4A | Book Page 447 | PDF Page 464] -->
<a id="page-447"></a>

có thể giữ cho các cây tìm kiếm luôn cân bằng trong Mục 6.2.3. *Phép xoay sang trái* làm thay đổi một cây nhị phân

![Phương trình (12): Phép xoay sang trái trong một cây nhị phân](../../assets/vol4a/eq_7_2_1_6_12.png)

$$\text{từ }\quad \bigl(\alpha,\, A,\, (\mu, B, \omega)\bigr) \quad\text{thành}\quad \bigl((\alpha, A, \mu),\, B,\, \omega\bigr)\,; \tag{12}$$

như vậy rừng tương ứng được thay đổi

![Phương trình (13): Phép xoay sang trái trong một rừng](../../assets/vol4a/eq_7_2_1_6_13.png)

$$\text{từ }\quad \dots\ \textcircled{\scriptsize$A$}(\alpha)\ \textcircled{\scriptsize$B$}(\mu)\ \omega \quad\text{thành}\quad \dots\ \textcircled{\scriptsize$B$}\bigl(\textcircled{\scriptsize$A$}(\alpha), \mu\bigr)\ \omega\,. \tag{13}$$

"Nút $\textcircled{\scriptsize$A$}$ trở thành nút con trái nhất của anh em ruột bên phải của nó." *Phép xoay sang phải*, tất nhiên, là phép biến đổi ngược lại: "Nút con trái nhất của $\textcircled{\scriptsize$B$}$ trở thành anh em ruột bên trái của nó." Đường thẳng đứng trong $(12)$ đại diện cho một kết nối tới ngữ cảnh tổng thể, hoặc là một liên kết trái hoặc là một liên kết phải hoặc là con trỏ trỏ tới gốc. Bất kỳ hoặc tất cả các cây con $\alpha$, $\mu$, hay $\omega$ đều có thể rỗng. Dấu '$\cdots$' trong $(13)$, vốn biểu diễn các anh em ruột bổ sung ở bên trái của gia đình chứa $\textcircled{\scriptsize$B$}$, cũng có thể rỗng.

Điều tuyệt vời về các phép xoay là chỉ có ba liên kết thay đổi: Liên kết phải xuất phát từ $\textcircled{\scriptsize$A$}$, liên kết trái xuất phát từ $\textcircled{\scriptsize$B$}$, và con trỏ đi từ phía trên xuống. Các phép xoay bảo toàn thứ tự giữa của cây nhị phân và thứ tự sau của rừng. (Cũng xin lưu ý rằng dạng cây nhị phân của một phép xoay tương ứng một cách tự nhiên với một lần áp dụng *luật kết hợp*

$$(\alpha\mu)\omega = \alpha(\mu\omega) \tag{14}$$

ở ngay giữa một công thức đại số.)

Một lược đồ đơn giản rất giống với mã Gray phản xạ cổ điển cho các bộ $n$ phần tử (Thuật toán 7.2.1.1H) và phương pháp đổi chỗ giản đơn cho các hoán vị (Thuật toán 7.2.1.2P) có thể được sử dụng để sinh tất cả các cây nhị phân hoặc các rừng thông qua các phép xoay. Xét bất kỳ rừng nào trên $n - 1$ nút, với $k$ gốc $\textcircled{\scriptsize$A_1$}, \dots, \textcircled{\scriptsize$A_k$}$. Khi đó có $k + 1$ rừng trên $n$ nút có cùng dãy thứ tự sau trên $n - 1$ nút đầu tiên nhưng có nút $\textcircled{\scriptsize$n$}$ đứng cuối cùng; ví dụ, khi $k = 3$ chúng là

![Bốn rừng thu được bằng cách xoay các gốc vào nút n](../../assets/vol4a/fig_7_2_1_6_p447_forests.png)

thu được bằng cách lần lượt xoay $\textcircled{\scriptsize$A_3$}$, $\textcircled{\scriptsize$A_2$}$, và $\textcircled{\scriptsize$A_1$}$ sang trái. Hơn nữa, tại các vị trí cực trị khi $\textcircled{\scriptsize$n$}$ nằm ở tận cùng bên phải hoặc ở trên đỉnh, ta có thể thực hiện bất kỳ phép xoay mong muốn nào trên $n - 1$ nút còn lại, bởi vì nút $\textcircled{\scriptsize$n$}$ không nằm ngáng đường. Do đó, như đã được nhận xét bởi J. M. Lucas, D. Roelants van Baronaigien, và F. Ruskey [*J. Algorithms* **15** (1993), 343–366], ta có thể mở rộng bất kỳ danh sách nào gồm các cây $(n - 1)$-nút thành một danh sách gồm tất cả các cây $n$-nút bằng cách đơn giản cho nút $\textcircled{\scriptsize$n$}$ di chuyển

<!-- [Vol. 4A | Book Page 448 | PDF Page 465] -->
<a id="page-448"></a>

qua lại. Sự chú ý cẩn thận đến các chi tiết mức thấp trên thực tế giúp ta có thể thực hiện công việc này với hiệu quả đáng kinh ngạc:

**Thuật toán L** (*Các cây nhị phân liên kết bằng các phép xoay*). Thuật toán này sinh tất cả các cặp mảng $l_0 l_1 \dots l_n$ và $r_1 \dots r_n$ biểu diễn các liên kết trái và liên kết phải của các cây nhị phân $n$-nút, trong đó $l_0$ là gốc của cây và các liên kết $(l_k, r_k)$ trỏ tương ứng tới cây con trái và cây con phải của nút thứ $k$ theo thứ tự đối xứng. Một cách tương đương, nó sinh tất cả các rừng $n$-nút, trong đó $l_k$ và $r_k$ ký hiệu nút con trái và anh em ruột bên phải của nút thứ $k$ theo thứ tự sau. Mỗi cây thu được từ cây liền trước nó bằng cách thực hiện một phép xoay duy nhất. Hai mảng phụ trợ $k_1 \dots k_n$ và $o_0 o_1 \dots o_n$, biểu diễn các con trỏ ngược và các hướng đi, được sử dụng để điều khiển quá trình.
- **L1.** [Khởi tạo.] Đặt $l_j \leftarrow 0$, $r_j \leftarrow j + 1$, $k_j \leftarrow j - 1$, và $o_j \leftarrow -1$ với $1 \le j < n$; đồng thời đặt $l_0 \leftarrow o_0 \leftarrow 1$, $l_n \leftarrow r_n \leftarrow 0$, $k_n \leftarrow n - 1$, và $o_n \leftarrow -1$.
- **L2.** [Thăm.] Thăm cây nhị phân hoặc rừng được biểu diễn bởi $l_0 l_1 \dots l_n$ và $r_1 \dots r_n$. Sau đó đặt $j \leftarrow n$ và $p \leftarrow 0$.
- **L3.** [Tìm $j$.] Nếu $o_j > 0$, đặt $m \leftarrow l_j$ và chuyển sang bước L5 nếu $m \ne 0$. Nếu $o_j < 0$, đặt $m \leftarrow k_j$; sau đó chuyển sang bước L4 nếu $m \ne 0$, ngược lại đặt $p \leftarrow j$. Nếu $m = 0$ ở một trong hai trường hợp, đặt $o_j \leftarrow -o_j$, $j \leftarrow j - 1$, và lặp lại bước này.
- **L4.** [Xoay trái.] Đặt $r_m \leftarrow l_j$, $l_j \leftarrow m$, $x \leftarrow k_m$, và $k_j \leftarrow x$. Nếu $x = 0$, đặt $l_p \leftarrow j$, ngược lại đặt $r_x \leftarrow j$. Quay lại bước L2.
- **L5.** [Xoay phải.] Kết thúc nếu $j = 0$. Ngược lại, đặt $l_j \leftarrow r_m$, $r_m \leftarrow j$, $k_j \leftarrow m$, $x \leftarrow k_m$. Nếu $x = 0$, đặt $l_p \leftarrow m$, ngược lại đặt $r_x \leftarrow m$. Quay lại bước L2. $\blacksquare$

Bài tập 38 chứng minh rằng Thuật toán L chỉ cần khoảng 9 lần tham chiếu bộ nhớ trên mỗi cây được sinh ra; như vậy nó nhanh gần bằng Thuật toán B. (Trên thực tế, có thể tiết kiệm được hai lần tham chiếu bộ nhớ mỗi bước bằng cách giữ ba đại lượng $o_n$, $l_n$, và $k_n$ trong các thanh ghi. Nhưng tất nhiên Thuật toán B cũng có thể được tăng tốc thêm.)

Bảng 3 hiển thị dãy các cây nhị phân và các rừng được thăm bởi Thuật toán L khi $n = 4$, cùng với một số bảng phụ trợ giúp làm sáng tỏ thêm quá trình này. Hoán vị $q_1 q_2 q_3 q_4$ liệt kê các nút theo thứ tự trước, khi chúng đã được đánh số theo thứ tự sau của rừng (tức thứ tự đối xứng của cây nhị phân); nó là hoán vị ngược của hoán vị $p_1 p_2 p_3 p_4$ trong Bảng 1. "Đối rừng" (*coforest*) là ảnh liên hợp (phép phản chiếu từ phải sang trái) của rừng; và các số $u_1 u_2 u_3 u_4$ là các tọa độ phạm vi (*scope coordinates*) của nó, tương tự như $s_1 s_2 s_3 s_4$ trong Bảng 2. Một cột cuối cùng hiển thị cái gọi là "rừng đối ngẫu" (*dual forest*). Ý nghĩa của các đại lượng liên kết này được khám phá trong các bài tập 11–13, 19, 24, 26, và 27.

Các liên kết $l_0 l_1 \dots l_n$ và $r_1 \dots r_n$ trong Thuật toán L và Bảng 3 *không* thể đem so sánh trực tiếp với các liên kết $l_1 \dots l_n$ và $r_1 \dots r_n$ trong Thuật toán B và Bảng 2, bởi vì Thuật toán L bảo toàn thứ tự giữa/thứ tự sau trong khi Thuật toán B bảo toàn thứ tự trước. Nút $k$ trong Thuật toán L là nút thứ $k$ tính từ trái sang phải trong cây nhị phân, vì vậy cần có $l_0$ để nhận diện gốc; nhưng nút $k$ trong Thuật toán B là nút thứ $k$ theo thứ tự trước, nên gốc luôn luôn là nút 1 trong trường hợp đó.

Thuật toán L có tính chất đáng mong đợi là chỉ có ba liên kết thay đổi ở mỗi bước; nhưng thực ra ta thậm chí còn có thể làm tốt hơn nữa về phương diện này nếu bám sát quy ước thứ tự trước của Thuật toán B. Bài tập 25 trình bày một thuật toán sinh

<!-- [Vol. 4A | Book Page 449 | PDF Page 466] -->
<a id="page-449"></a>

#### Bảng 3
CÁC CÂY NHỊ PHÂN VÀ RỪNG ĐƯỢC SINH BẰNG CÁC PHÉP XOAY KHI $n = 4$

![Bảng 3: Các cây nhị phân và rừng được sinh bằng các phép xoay khi n = 4](../../assets/vol4a/table_7_2_1_6_3.png)

| $l_0 l_1 l_2 l_3 l_4$ | $r_1 r_2 r_3 r_4$ | $k_1 k_2 k_3 k_4$ | cây nhị phân | rừng | $q_1 q_2 q_3 q_4$ | đối rừng | $u_1 u_2 u_3 u_4$ | đối ngẫu |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $10000$ | $2340$ | $0123$ | *(xem Hình)* | $\circ\ \circ\ \circ\ \circ$ | $1234$ | $\circ\ \circ\ \circ\ \circ$ | $0000$ | $\text{I}_4$ |
| $10003$ | $2400$ | $0122$ | *(xem Hình)* | $\circ\ \circ\ \text{I}$ | $1243$ | $\text{I}\ \circ\ \circ$ | $1000$ | $\text{cây-Y}$ |
| $10002$ | $4300$ | $0121$ | *(xem Hình)* | $\circ\ \wedge$ | $1423$ | $\wedge\ \circ$ | $2000$ | $\text{móc-trái}$ |
| $40001$ | $2300$ | $0120$ | *(xem Hình)* | $\text{3-sao}$ | $4123$ | $\text{3-sao}$ | $3000$ | $\circ\ \text{I}_3$ |
| $40021$ | $3000$ | $0110$ | *(xem Hình)* | $\text{móc-trái}$ | $4132$ | $\text{móc-phải}$ | $3100$ | $\circ\ \wedge$ |
| $10023$ | $4000$ | $0111$ | *(xem Hình)* | $\circ\ \text{I}_3$ | $1432$ | $\text{I}_3\ \circ$ | $2100$ | $\text{3-sao}$ |
| $10020$ | $3040$ | $0113$ | *(xem Hình)* | $\circ\ \text{I}\ \circ$ | $1324$ | $\circ\ \text{I}\ \circ$ | $0100$ | $\text{móc-phải}$ |
| $30010$ | $2040$ | $0103$ | *(xem Hình)* | $\wedge\ \circ$ | $3124$ | $\circ\ \wedge$ | $0200$ | $\text{I}\ \text{I}$ |
| $40013$ | $2000$ | $0100$ | *(xem Hình)* | $\text{cây-Y}$ | $4312$ | $\text{cây-Y}$ | $3200$ | $\circ\ \circ\ \text{I}$ |
| $40123$ | $0000$ | $0000$ | *(xem Hình)* | $\text{I}_4$ | $4321$ | $\text{I}_4$ | $3210$ | $\circ\ \circ\ \circ\ \circ$ |
| $30120$ | $0040$ | $0003$ | *(xem Hình)* | $\text{I}_3\ \circ$ | $3214$ | $\circ\ \text{I}_3$ | $0210$ | $\text{I}\ \circ\ \circ$ |
| $20100$ | $0340$ | $0023$ | *(xem Hình)* | $\text{I}\ \circ\ \circ$ | $2134$ | $\circ\ \circ\ \text{I}$ | $0010$ | $\text{I}_3\ \circ$ |
| $20103$ | $0400$ | $0022$ | *(xem Hình)* | $\text{I}\ \text{I}$ | $2143$ | $\text{I}\ \text{I}$ | $1010$ | $\wedge\ \circ$ |
| $40102$ | $0300$ | $0020$ | *(xem Hình)* | $\text{móc-phải}$ | $4213$ | $\text{móc-trái}$ | $3010$ | $\circ\ \text{I}\ \circ$ |

tất cả các cây nhị phân hoặc rừng liên kết bằng cách chỉ thay đổi đúng hai liên kết mỗi bước, đồng thời bảo toàn thứ tự trước. Một liên kết trở thành bằng không trong khi một liên kết khác trở thành khác không. Thuật toán cắt-và-ghép (*prune-and-graft*) này, vốn là mã thứ ba trong số ba "mã Gray rất đẹp cho cây" đã hứa hẹn ở trên, chỉ có một nhược điểm duy nhất: Cơ chế điều khiển của nó hơi lắt léo hơn một chút so với của Thuật toán L, nên nó cần nhiều hơn khoảng 40% thời gian để thực hiện các phép tính khi ta tính cả chi phí quyết định xem phải thay đổi những liên kết nào ở mỗi bước.

<!-- [Vol. 4A | Book Page 450 | PDF Page 467] -->
<a id="page-450"></a>

#### Số lượng các cây.

Có một công thức đơn giản cho tổng số kết quả đầu ra được sinh bởi các Thuật toán P, B, N, và L, cụ thể là

$$C_n = \frac{1}{n + 1}\binom{2n}{n} = \binom{2n}{n} - \binom{2n}{n - 1}; \tag{15}$$

chúng ta đã chứng minh sự kiện này ở công thức 2.3.4.4–(14). Một vài giá trị đầu tiên là

$$\begin{array}{c@{\ \,}c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c}
n = & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 \\
C_n = & 1 & 1 & 2 & 5 & 14 & 42 & 132 & 429 & 1430 & 4862 & 16796 & 58786 & 208012 & 742900
\end{array}$$

và chúng được gọi là các *số Catalan* do một số bài báo có tầm ảnh hưởng được viết bởi Eugene Catalan [*Journal de math.* **3** (1838), 508–516; **4** (1839), 95–99]. Xấp xỉ Stirling cho ta biết giá trị tiệm cận,

$$C_n = \frac{4^n}{\sqrt{\pi}\,n^{3/2}}\biggl(1 - \frac{9}{8n} + \frac{145}{128n^2} - \frac{1155}{1024n^3} + \frac{36939}{32768n^4} + O(n^{-5})\biggr); \tag{16}$$

đặc biệt ta có thể kết luận rằng

$$\frac{C_{n-k}}{C_n} = \frac{1}{4^k}\biggl(1 + \frac{3k}{2n} + O\Bigl(\frac{k^2}{n^2}\Bigr)\biggr) \qquad \text{khi } |k| \le \frac{n}{2}. \tag{17}$$

(Và tất nhiên $C_{n-1}/C_n$ bằng đúng $(n + 1)/(4n - 2)$, một cách chính xác, theo $(15)$.) Trong Mục 2.3.4.4 chúng ta cũng đã suy ra hàm sinh

$$C(z) = C_0 + C_1 z + C_2 z^2 + C_3 z^3 + \dots = \frac{1 - \sqrt{1 - 4z}}{2z} \tag{18}$$

và chứng minh công thức quan trọng

$$[z^n]\,C(z)^r = \frac{r}{n + r}\binom{2n + r - 1}{n} = \binom{2n + r - 1}{n} - \binom{2n + r - 1}{n - 1}; \tag{19}$$

xem lời giải bài tập 2.3.4.4–33, và phương trình (5.70) của *CMath*.

Những sự kiện này cung cấp cho ta quá đủ thông tin để phân tích Thuật toán P, thuật toán của chúng ta dùng để sinh các dấu ngoặc lồng nhau theo thứ tự từ điển. Bước P2 hiển nhiên được thực hiện $C_n$ lần; sau đó P3 thường thực hiện một thay đổi đơn giản rồi quay lại P2. Tần suất chúng ta cần đi tiếp sang bước P4 là bao nhiêu? Rất dễ: Đó là số lần mà bước P2 thấy $m = 2n - 1$. Mà $m$ là vị trí của dấu '$\mathtt{(}$' nằm tận cùng bên phải, nên ta có $m = 2n - 1$ trong đúng $C_{n-1}$ trường hợp. Như vậy xác suất để P3 đặt $m \leftarrow m - 1$ và quay lại ngay P2 là $(C_n - C_{n-1})/C_n \approx 3/4$, theo $(17)$. Mặt khác, khi ta thực sự đi đến bước P4, giả sử ta cần đặt $a_j \leftarrow \text{'}\mathtt{)}\text{'}$ và $a_k \leftarrow \text{'}\mathtt{(}\text{'}$ đúng $h - 1$ lần trong bước đó. Số trường hợp có $h > x$ là số lượng các xâu lồng nhau có độ dài $2n$ kết thúc bằng $x$ cặp tầm thường $\mathtt{()}\dots\mathtt{()}$, cụ thể là $C_{n-x}$. Do đó tổng số lần thuật toán thay đổi $a_j$ và $a_k$ ở bước P4 là

$$\begin{aligned}
C_{n-1} + C_{n-2} + \dots + C_1 &= C_n\biggl(\frac{C_{n-1}}{C_n} + \frac{C_{n-2}}{C_n} + \dots + \frac{C_1}{C_n}\biggr) \\
&= \frac{1}{3}C_n\biggl(1 + \frac{2}{n} + O\Bigl(\frac{1}{n^2}\Bigr)\biggr),
\end{aligned} \tag{20}$$

theo $(17)$; chúng ta đã chứng minh được khẳng định về tính hiệu quả đã nêu trước đó.

<!-- [Vol. 4A | Book Page 451 | PDF Page 468] -->
<a id="page-451"></a>

Để hiểu sâu hơn, sẽ rất hữu ích nếu nghiên cứu cấu trúc đệ quy nằm bên dưới Thuật toán P, như được biểu diễn trong $(5)$. Các dãy $A_{pq}$ trong công thức đó có $C_{pq}$ phần tử, trong đó

$$C_{pq} = C_{p(q-1)} + C_{(p-1)q}, \quad \text{nếu } 0 \le p \le q \ne 0; \qquad C_{00} = 1; \tag{21}$$

và $C_{pq} = 0$ nếu $p < 0$ hoặc $p > q$. Như vậy ta có thể lập mảng tam giác

$$\begin{array}{ccccccc@{\qquad}c@{\qquad}ccccccc}
C_{00} & & & & & & & & 1 & & & & & & \\
C_{01} & C_{11} & & & & & & & 1 & 1 & & & & & \\
C_{02} & C_{12} & C_{22} & & & & & & 1 & 2 & 2 & & & & \\
C_{03} & C_{13} & C_{23} & C_{33} & & & & = & 1 & 3 & 5 & 5 & & & \\
C_{04} & C_{14} & C_{24} & C_{34} & C_{44} & & & & 1 & 4 & 9 & 14 & 14 & & \\
C_{05} & C_{15} & C_{25} & C_{35} & C_{45} & C_{55} & & & 1 & 5 & 14 & 28 & 42 & 42 & \\
C_{06} & C_{16} & C_{26} & C_{36} & C_{46} & C_{56} & C_{66} & & 1 & 6 & 20 & 48 & 90 & 132 & 132
\end{array} \tag{22}$$

trong đó mỗi phần tử là tổng của các phần tử lân cận gần nhất ở ngay phía trên và ở ngay bên trái của nó; các số Catalan $C_n = C_{nn}$ xuất hiện trên đường chéo. Các phần tử của tam giác này, mà tự thân chúng đã có một phả hệ đáng kính quay ngược về thời de Moivre vào năm 1711, được gọi là các "số kiểm phiếu" (*ballot numbers*), bởi vì chúng biểu diễn các dãy gồm $p + q$ lá phiếu mà quá trình kiểm phiếu liên tục không bao giờ nghiêng phần thắng về cho ứng cử viên nhận được $p$ phiếu trước đối thủ nhận được $q$ phiếu. Công thức tổng quát

$$C_{pq} = \frac{q - p + 1}{q + 1}\binom{p + q}{p} = \binom{p + q}{p} - \binom{p + q}{p - 1} \tag{23}$$

có thể được chứng minh bằng quy nạp hoặc theo nhiều cách thú vị hơn; xem bài tập 39 và lời giải bài tập 2.2.1–4. Lưu ý rằng, do $(19)$, ta có

$$C_{pq} = [z^p]\,C(z)^{q-p+1}. \tag{24}$$

Khi $n = 4$, Thuật toán P về bản chất mô tả cây đệ quy

![Phương trình (25): Cây đệ quy của Thuật toán P khi n = 4](../../assets/vol4a/eq_7_2_1_6_25.png)

$$\text{[Cây đệ quy có gốc tại }\textcircled{\scriptsize 34}\text{ với 14 lá }\textcircled{\scriptsize 01}, \textcircled{\scriptsize 02}, \dots, \textcircled{\scriptsize 04}\text{]} \tag{25}$$

bởi vì đặc tả $(5)$ hàm ý rằng $A_{nn} = \mathtt{(}\,A_{(n-1)n}$ và

$$\begin{aligned}
A_{pq} = \mathtt{)}^{q-p}\mathtt{(}\,A_{(p-1)p},\ \mathtt{)}^{q-p-1}\mathtt{(}\,A_{(p-1)(p+1)},\ &\mathtt{)}^{q-p-2}\mathtt{(}\,A_{(p-1)(p+2)}, \\
&\dots,\ \mathtt{(}\,A_{(p-1)q} \qquad \text{khi } 0 \le p < q.
\end{aligned} \tag{26}$$

Số lượng lá bên dưới nút $\textcircled{\scriptsize$pq$}$ trong cây đệ quy này là $C_{pq}$, và nút $\textcircled{\scriptsize$pq$}$ xuất hiện đúng $C_{(n-q)(n-1-p)}$ lần ở mức $n - 1 - p$; do đó ta phải có

$$\sum_q C_{(n-q)(n-1-p)} C_{pq} = C_n, \qquad \text{với } 0 \le p < n. \tag{27}$$

Mười bốn lá của $(25)$, từ trái sang phải, tương ứng với mười bốn hàng của Bảng 1, từ trên xuống dưới. Lưu ý rằng các phần tử ở cột $c_1 c_2 c_3 c_4$ của bảng đó gán các số tương ứng $0000$, $0001$, $0010, \dots, 0123$ cho các lá

<!-- [Vol. 4A | Book Page 452 | PDF Page 469] -->
<a id="page-452"></a>

của $(25)$, hoàn toàn phù hợp với "ký hiệu thập phân Dewey" cho các nút cây (nhưng với các chỉ số bắt đầu từ 0 thay vì 1, và có đính kèm thêm một số 0 ở đầu).

Một con sâu bò từ lá này sang lá kế tiếp, dọc theo đáy của cây đệ quy, sẽ leo lên và tụt xuống $h$ mức khi có $h$ tọa độ trong số $c_1 \dots c_n$ bị thay đổi, cụ thể là khi Thuật toán P đặt lại giá trị của $h$ dấu $\mathtt{(}$ và $h$ dấu $\mathtt{)}$. Nhận xét này giúp ta dễ dàng hiểu được kết luận trước đó rằng điều kiện $h > x$ xảy ra đúng $C_{n-x}$ lần trong suốt một chuyến bò trọn vẹn.

Một cách khác nữa để hiểu Thuật toán P nảy sinh khi chúng ta chiêm nghiệm một đồ thị có hướng vô hạn được gợi ý bởi hệ thức đệ quy $(21)$:

![Phương trình (28): Đồ thị có hướng vô hạn của các số kiểm phiếu Catalan](../../assets/vol4a/eq_7_2_1_6_28.png)

$$\begin{array}{ccccccccc}
\textcircled{\scriptsize 00} & & & & & & & & \\
\uparrow & & & & & & & & \\
\textcircled{\scriptsize 01} & \leftarrow & \textcircled{\scriptsize 11} & & & & & & \\
\uparrow & & \uparrow & & & & & & \\
\textcircled{\scriptsize 02} & \leftarrow & \textcircled{\scriptsize 12} & \leftarrow & \textcircled{\scriptsize 22} & & & & \\
\uparrow & & \uparrow & & \uparrow & & & & \\
\textcircled{\scriptsize 03} & \leftarrow & \textcircled{\scriptsize 13} & \leftarrow & \textcircled{\scriptsize 23} & \leftarrow & \textcircled{\scriptsize 33} & & \\
\uparrow & & \uparrow & & \uparrow & & \uparrow & & \\
\textcircled{\scriptsize 04} & \leftarrow & \textcircled{\scriptsize 14} & \leftarrow & \textcircled{\scriptsize 24} & \leftarrow & \textcircled{\scriptsize 34} & \leftarrow & \textcircled{\scriptsize 44} \\
\uparrow & & \uparrow & & \uparrow & & \uparrow & & \uparrow
\end{array} \tag{28}$$

Rõ ràng $C_{pq}$ là số lượng đường đi từ $\textcircled{\scriptsize$pq$}$ đến $\textcircled{\scriptsize 00}$ trong đồ thị có hướng này, do $(21)$. Và quả thực, mọi xâu dấu ngoặc trong $A_{pq}$ đều tương ứng trực tiếp với một đường đi như vậy, với '$\mathtt{(}$' biểu thị một bước sang trái và '$\mathtt{)}$' biểu thị một bước đi lên. Thuật toán P duyệt qua tất cả các đường đi như vậy một cách có hệ thống bằng cách ưu tiên thử đi lên trước khi mở rộng một đường đi từng phần.

Do đó, thật dễ dàng xác định xâu dấu ngoặc lồng nhau thứ $N$ được thăm bởi Thuật toán P, bằng cách xuất phát tại nút $\textcircled{\scriptsize$nn$}$ và thực hiện phép tính sau đây khi đang ở nút $\textcircled{\scriptsize$pq$}$: Nếu $p = q = 0$, dừng lại; ngược lại, nếu $N \le C_{p(q-1)}$, phát ra '$\mathtt{)}$', đặt $q \leftarrow q - 1$, và tiếp tục; ngược lại đặt $N \leftarrow N - C_{p(q-1)}$, phát ra '$\mathtt{(}$', đặt $p \leftarrow p - 1$, và tiếp tục. Thuật toán sau đây [Frank Ruskey, luận án Tiến sĩ (Đại học California tại San Diego, 1978), 16–24] tránh được việc phải tính trước tam giác Catalan bằng cách tính trực tiếp $C_{pq}$ ngay trong lúc di chuyển:

**Thuật toán U** (*Giải hạng một xâu dấu ngoặc lồng nhau*). Cho $n$ và $N$, trong đó $1 \le N \le C_n$, thuật toán này tính kết quả đầu ra thứ $N$ là $a_1 \dots a_{2n}$ của Thuật toán P.
- **U1.** [Khởi tạo.] Đặt $q \leftarrow n$ và $m \leftarrow p \leftarrow c \leftarrow 1$. Trong khi $p < n$, đặt $p \leftarrow p + 1$ và $c \leftarrow ((4p - 2)c)/(p + 1)$.
- **U2.** [Xong chưa?] Kết thúc thuật toán nếu $q = 0$.
- **U3.** [Đi lên?] Đặt $c' \leftarrow ((q + 1)(q - p)c)/((q + p)(q - p + 1))$. (Tại thời điểm này ta có $1 \le N \le c = C_{pq}$ và $c' = C_{p(q-1)}$.) Nếu $N \le c'$, đặt $q \leftarrow q - 1$, $c \leftarrow c'$, $a_m \leftarrow \text{'}\mathtt{)}\text{'}$, $m \leftarrow m + 1$, và quay lại bước U2.
- **U4.** [Đi sang trái.] Đặt $p \leftarrow p - 1$, $c \leftarrow c - c'$, $N \leftarrow N - c'$, $a_m \leftarrow \text{'}\mathtt{(}\text{'}$, $m \leftarrow m + 1$, và quay lại bước U3. $\blacksquare$

#### Cây ngẫu nhiên.

Ta có thể chọn ngẫu nhiên một xâu dấu ngoặc lồng nhau $a_1 a_2 \dots a_{2n}$ bằng cách đơn giản áp dụng Thuật toán U cho một số nguyên ngẫu nhiên $N$ nằm giữa $1$

<!-- [Vol. 4A | Book Page 453 | PDF Page 470] -->
<a id="page-453"></a>

và $C_n$. Thế nhưng ý tưởng đó thực sự không tốt lắm, khi $n$ lớn hơn khoảng 32, bởi vì $C_n$ có thể khá lớn. Một cách đơn giản hơn và tốt hơn, được đề xuất bởi D. B. Arnold và M. R. Sleep [*ACM Trans. Prog. Languages and Systems* **2** (1980), 122–128], là sinh một "chuyến dạo bước của sâu" (*worm walk*) ngẫu nhiên bằng cách xuất phát tại $\textcircled{\scriptsize$nn$}$ trong $(28)$ và lặp đi lặp lại việc rẽ nhánh sang trái hoặc đi lên với các xác suất thích hợp. Thuật toán thu được gần như giống hệt với Thuật toán U, nhưng nó chỉ làm việc với các số nguyên không âm nhỏ hơn $n^2 + n + 1$:

**Thuật toán W** (*Các xâu dấu ngoặc lồng nhau ngẫu nhiên đều*). Thuật toán này sinh một xâu ngẫu nhiên $a_1 a_2 \dots a_{2n}$ gồm các dấu $\mathtt{(}$ và $\mathtt{)}$ được lồng nhau hợp lệ.
- **W1.** [Khởi tạo.] Đặt $p \leftarrow q \leftarrow n$ và $m \leftarrow 1$.
- **W2.** [Xong chưa?] Kết thúc thuật toán nếu $q = 0$.
- **W3.** [Đi lên?] Gọi $X$ là một số nguyên ngẫu nhiên trong phạm vi $0 \le X < (q + p)(q - p + 1)$. Nếu $X < (q + 1)(q - p)$, đặt $q \leftarrow q - 1$, $a_m \leftarrow \text{'}\mathtt{)}\text{'}$, $m \leftarrow m + 1$, và quay lại bước W2.
- **W4.** [Đi sang trái.] Đặt $p \leftarrow p - 1$, $a_m \leftarrow \text{'}\mathtt{(}\text{'}$, $m \leftarrow m + 1$, và quay lại bước W3. $\blacksquare$

Chuyến dạo bước của một con sâu có thể được xem như một dãy $w_0 w_1 \dots w_{2n}$, trong đó $w_m$ là độ sâu hiện tại của con sâu sau $m$ bước. Như vậy, $w_0 = 0$; $w_m = w_{m-1} + 1$ khi $a_m = \text{'}\mathtt{(}\text{'}$; $w_m = w_{m-1} - 1$ khi $a_m = \text{'}\mathtt{)}\text{'}$; và ta có $w_m \ge 0$, $w_{2n} = 0$. Dãy $w_0 w_1 \dots w_{30}$ tương ứng với $(1)$ và $(2)$ là $0121012321234345432321232343210$. Tại bước W3 của Thuật toán W ta có $q + p = 2n + 1 - m$ và $q - p = w_{m-1}$.

Ta hãy nói rằng *đường bao* (*outline*) của một rừng là đường gấp khúc đi qua các điểm $(m, -w_m)$ trong mặt phẳng, với $0 \le m \le 2n$, trong đó $w_0 w_1 \dots w_{2n}$ là chuyến dạo bước của sâu tương ứng với xâu dấu ngoặc lồng nhau liên kết $a_1 \dots a_{2n}$. Hình 57 cho thấy điều gì xảy ra nếu ta vẽ đường bao của tất cả các rừng 50-nút và tô đậm từng điểm tùy theo số lượng rừng nằm phía trên nó. Ví dụ, $w_1$ luôn bằng 1, nên miền tam giác ở phía trên bên trái của Hình 57 có màu đen đặc. Nhưng $w_2$ hoặc bằng 0 hoặc bằng 2, và 0 xảy ra trong $C_{49} \approx C_{50}/4$ trường hợp; vì vậy vùng hình thoi liền kề có sắc xám 75%. Như vậy Hình 57 minh họa hình dáng của một rừng ngẫu nhiên, tương tự như hình dáng của các phân hoạch ngẫu nhiên mà chúng ta đã thấy trong các Hình 50, 51, và 55 của các Mục 7.2.1.4 và 7.2.1.5.

![Hình 57. Hình dáng của một rừng 50-nút ngẫu nhiên.](../../assets/vol4a/fig_7_2_1_6_57.png)

Tất nhiên chúng ta không thể thực sự vẽ hết đường bao của tất cả những rừng đó, vì có tới $C_{50} = 1{,}978{,}261{,}657{,}756{,}160{,}653{,}623{,}774{,}456$ rừng như vậy. Thế nhưng với sự trợ giúp của toán học, ta có thể giả vờ như mình đã làm điều đó. Xác suất để $w_{2m} = 2k$ là $C_{(m-k)(m+k)} C_{(n-m-k)(n-m+k)}/C_n$, bởi vì có $C_{(m-k)(m+k)}$ cách để bắt đầu với $m + k$ dấu $\mathtt{(}$ và $m - k$ dấu $\mathtt{)}$, và $C_{(n-m-k)(n-m+k)}$ cách để kết thúc với

<!-- [Vol. 4A | Book Page 454 | PDF Page 471] -->
<a id="page-454"></a>

![Hình 58. Vị trí của các nút trong ở một cây nhị phân 50-nút ngẫu nhiên.](../../assets/vol4a/fig_7_2_1_6_58.png)

$n - (m + k)$ dấu $\mathtt{(}$ và $n - (m - k)$ dấu $\mathtt{)}$. Theo $(23)$ và xấp xỉ Stirling, xác suất này bằng

$$\begin{aligned}
&\frac{(2k + 1)^2(n + 1)}{(m + k + 1)(n - m + k + 1)}\binom{2m}{m - k}\binom{2n - 2m}{n - m + k}\bigg/\binom{2n}{n} \\
&\qquad = \frac{(2k + 1)^2}{\sqrt{\pi}\,(\theta(1 - \theta)n)^{3/2}}\,e^{-k^2/(\theta(1-\theta)n)}\biggl(1 + O\Bigl(\frac{k + 1}{n}\Bigr) + O\Bigl(\frac{k^3}{n^2}\Bigr)\biggr)
\end{aligned} \tag{29}$$

khi $m = \theta n$ và $n \to \infty$, với $0 < \theta < 1$. Giá trị trung bình của $w_{2m}$ được tính ra trong bài tập 57; nó bằng

$$\frac{(4m(n - m) + n)\dbinom{2m}{m}\dbinom{2n - 2m}{n - m}}{n\dbinom{2n}{n}} - 1 = 4\sqrt{\frac{\theta(1 - \theta)n}{\pi}} - 1 + O\Bigl(\frac{1}{\sqrt{n}}\Bigr), \tag{30}$$

và nó được minh họa cho $n = 50$ dưới dạng một đường cong trong Hình 57.

Khi $n$ lớn, các chuyến dạo bước của sâu tiến tới cái gọi là "chuyến du hành Brown" (*Brownian excursion*), vốn là một khái niệm quan trọng trong lý thuyết xác suất. Xem, chẳng hạn, Paul Lévy, *Processus Stochastiques et Mouvement Brownien* (1948), 225–237; Guy Louchard, *J. Applied Prob.* **21** (1984), 479–499, và *BIT* **26** (1986), 17–34; David Aldous, *Electronic Communications in Probability* **3** (1998), 79–90; Jon Warren, *Electronic Communications in Probability* **4** (1999), 25–29; J.-F. Marckert, *Random Structures & Algorithms* **24** (2004), 118–132.

Hình dáng của một cây *nhị phân* ngẫu nhiên là gì? Câu hỏi này đã được khảo sát bởi Frank Ruskey trong *SIAM J. Algebraic and Discrete Methods* **1** (1980), 43–50, và câu trả lời hóa ra lại khá thú vị. Giả sử ta vẽ một cây nhị phân

<!-- [Vol. 4A | Book Page 455 | PDF Page 472] -->
<a id="page-455"></a>

![Hình 59. Vị trí của các nút ngoài ở một cây nhị phân 50-nút ngẫu nhiên.](../../assets/vol4a/fig_7_2_1_6_59.png)

như trong $(4)$, với nút trong thứ $m$ nằm ở vị trí ngang $m$ khi các nút được đánh số theo thứ tự đối xứng. Nếu tất cả các cây nhị phân 50-nút đều được vẽ theo cách này và chồng lên nhau, ta nhận được phân phối vị trí các nút như hiển thị trong Hình 58. Tương tự, nếu ta đánh số các nút *ngoài* từ $0$ đến $n$ theo thứ tự đối xứng và đặt chúng ở các vị trí ngang $.5$, $1.5, \dots, n + .5$, thì "diềm" (*fringes*) của tất cả các cây nhị phân 50-nút tạo thành phân phối hiển thị trong Hình 59. Lưu ý rằng nút gốc có nhiều khả năng nhất là nút số 1 hoặc nút số $n$, nằm ở cực trái hoặc cực phải; nó ít có khả năng nhất là $\lfloor(n + 1)/2\rfloor$ hoặc $\lceil(n + 1)/2\rceil$, nằm ở chính giữa.

Giống như trong Hình 57, các đường cong trơn tru trong các Hình 58 và 59 biểu thị độ sâu trung bình của các nút; các công thức chính xác được suy ra trong các bài tập 58 và 59. Về mặt tiệm cận, độ sâu trung bình của nút ngoài $m$ là

$$8\sqrt{\frac{\theta(1 - \theta)n}{\pi}} - 1 + O\Bigl(\frac{1}{\sqrt{n}}\Bigr), \qquad \text{khi } m = \theta n \text{ và } n \to \infty, \tag{31}$$

đối với mọi tỉ số cố định $\theta$ thỏa mãn $0 < \theta < 1$, giống với $(30)$ một cách kỳ lạ; và độ sâu trung bình của nút *trong* $m$ về mặt tiệm cận cũng giống hệt như vậy, nhưng với '$-1$' được thay bằng '$-3$'. Như vậy ta có thể nói rằng *hình dáng trung bình của một cây nhị phân ngẫu nhiên xấp xỉ là nửa dưới của một hình elip, rộng $n$ đơn vị và sâu $4\sqrt{n/\pi}$ mức.*

Ba cách đáng chú ý khác để sinh các mã hóa ngẫu nhiên của rừng được thảo luận trong các bài tập 60, 61, và 62. Chúng ít trực tiếp hơn Thuật toán W, nhưng lại mang ý nghĩa tổ hợp đáng kể. Cách thứ nhất bắt đầu với một xâu ngẫu nhiên tùy ý chứa $n$ dấu $\mathtt{(}$ và $n$ dấu $\mathtt{)}$, không nhất thiết phải lồng nhau; mỗi khả năng trong số $\binom{2n}{n}$ khả năng đều có xác suất xảy ra như nhau. Sau đó nó tiến hành chuyển đổi mọi xâu như vậy thành một dãy được lồng nhau hợp lệ, theo một cách sao cho có đúng $n + 1$

<!-- [Vol. 4A | Book Page 456 | PDF Page 473] -->
<a id="page-456"></a>

xâu ánh xạ vào mỗi kết quả cuối cùng. Phương pháp thứ hai tương tự, nhưng bắt đầu với một dãy gồm $n + 1$ số $0$ và $n$ số $2$, ánh xạ chúng theo cách sao cho có đúng $2n + 1$ xâu ban đầu tạo ra mỗi kết quả khả dĩ. Và phương pháp thứ ba tạo ra mỗi đầu ra từ đúng $n$ xâu bit trong số các xâu bit chứa đúng $n - 1$ số $1$ và $n + 1$ số $0$. Nói cách khác, ba phương pháp này cung cấp các chứng minh tổ hợp cho sự kiện rằng $C_n$ đồng thời bằng $\binom{2n}{n}/(n + 1)$, $\binom{2n+1}{n}/(2n + 1)$, và $\binom{2n}{n-1}/n$. Ví dụ, khi $n = 4$ ta có $14 = 70/5 = 126/9 = 56/4$.

Nếu chúng ta muốn sinh trực tiếp các cây nhị phân ngẫu nhiên ở dạng liên kết, ta có thể sử dụng một phương pháp tuyệt đẹp được đề xuất bởi J. L. Rémy [*RAIRO Informatique Théorique* **19** (1985), 179–195]. Cách tiếp cận của ông đặc biệt giàu tính khai sáng bởi vì nó cho thấy các cây Catalan ngẫu nhiên có thể thực sự xuất hiện "trong tự nhiên" như thế nào, sử dụng một cơ chế đơn giản đầy thú vị dựa trên một ý tưởng cổ điển của Olinde Rodrigues [*J. de Math.* **3** (1838), 549]. Chúng ta hãy giả sử rằng mục tiêu của mình là thu được không chỉ một cây nhị phân $n$-nút thông thường, mà là một cây nhị phân *được trang trí* (*decorated binary tree*), cụ thể là một cây nhị phân mở rộng trong đó các nút ngoài đã được gán nhãn bằng các số từ $0$ đến $n$ theo một thứ tự nào đó. Có $(n + 1)!$ cách để trang trí bất kỳ cây nhị phân cho trước nào; vì vậy tổng số cây nhị phân được trang trí có $n$ nút trong là

$$D_n = (n + 1)!\,C_n = \frac{(2n)!}{n!} = (4n - 2)D_{n-1}. \tag{32}$$

Rémy nhận thấy rằng có $4n - 2$ cách dễ dàng để xây dựng một cây được trang trí cấp $n$ từ một cây được trang trí cho trước cấp $n - 1$: Ta đơn giản chọn bất kỳ một nút nào trong số $2n - 1$ nút (nút trong hoặc nút ngoài) của cây đã cho, gọi là $x$, rồi thay thế nó bằng hoặc

![Phương trình (33): Thay thế nút x bằng một nút trong mới và lá n](../../assets/vol4a/eq_7_2_1_6_33.png)

$$\bigl(\,\boxed{n},\ \bigcirc,\ x\,\bigr) \qquad\text{hoặc}\qquad \bigl(\,x,\ \bigcirc,\ \boxed{n}\,\bigr)\,, \tag{33}$$

nhờ đó chèn thêm một nút trong mới và một lá mới đồng thời đẩy $x$ cùng các hậu duệ của nó (nếu có) xuống một mức.

Ví dụ, dưới đây là một cách để xây dựng một cây được trang trí cấp 6:

![Phương trình (34): Xây dựng một cây được trang trí cấp 6 từng bước một](../../assets/vol4a/eq_7_2_1_6_34.png)

$$\text{[Dãy các cây được trang trí có cấp }0, 1, 2, 3, 4, 5, 6\text{]} \tag{34}$$

Lưu ý rằng mọi cây được trang trí đều thu được bằng quá trình này theo đúng một cách duy nhất, bởi vì cây tiền bối của mỗi cây bắt buộc phải là cây mà ta nhận được bằng cách gạch bỏ chiếc lá có số hiệu cao nhất. Do đó phép dựng của Rémy tạo ra các cây được trang trí ngẫu nhiên đều; và nếu ta phớt lờ các nút ngoài, ta sẽ nhận được các cây nhị phân ngẫu nhiên thuộc loại thông thường, không trang trí.

Một cách hấp dẫn để cài đặt thủ tục của Rémy là duy trì một bảng các liên kết $L_0 L_1 \dots L_{2n}$ trong đó các nút ngoài (lá) mang số chẵn và các nút trong (nhánh) mang số lẻ. Gốc là nút $L_0$; nút con trái và nút con phải của nút nhánh $2k - 1$ lần lượt là $L_{2k-1}$ và $L_{2k}$, với $1 \le k \le n$. Khi đó chương trình thật ngắn gọn và ngọt ngào:

<!-- [Vol. 4A | Book Page 457 | PDF Page 474] -->
<a id="page-457"></a>

**Thuật toán R** (*Ươm mọc một cây nhị phân ngẫu nhiên*). Thuật toán này xây dựng biểu diễn liên kết $L_0 L_1 \dots L_{2N}$ của một cây nhị phân ngẫu nhiên đều có $N$ nút trong, sử dụng các quy ước đã giải thích ở trên.
- **R1.** [Khởi tạo.] Đặt $n \leftarrow 0$ và $L_0 \leftarrow 0$.
- **R2.** [Xong chưa?] (Tại thời điểm này các liên kết $L_0 L_1 \dots L_{2n}$ biểu diễn một cây nhị phân $n$-nút ngẫu nhiên.) Kết thúc thuật toán nếu $n = N$.
- **R3.** [Tăng $n$.] Gọi $X$ là một số nguyên ngẫu nhiên nằm giữa $0$ và $4n + 1$ (bao gồm cả hai đầu mút). Đặt $n \leftarrow n + 1$, $b \leftarrow X \bmod 2$, $k \leftarrow \lfloor X/2 \rfloor$, $L_{2n-b} \leftarrow 2n$, $L_{2n-1+b} \leftarrow L_k$, $L_k \leftarrow 2n - 1$, và quay lại bước R2. $\blacksquare$

#### \*Các dây chuyền tập hợp con.

Giờ đây khi chúng ta đã nắm vững các cây và các dấu ngoặc trong tâm trí, đây là thời điểm tốt để thảo luận về *mẫu hình cây thông Giáng sinh* (*Christmas tree pattern*),* vốn là một cách đáng kinh ngạc để sắp xếp tập hợp tất cả $2^n$ xâu bit có độ dài $n$ thành $\binom{n}{\lfloor n/2 \rfloor}$ hàng và $n + 1$ cột, được khám phá bởi de Bruijn, van Ebbenhorst Tengbergen, và Kruyswijk [*Nieuw Archief voor Wiskunde* (2) **23** (1951), 191–193].

Mẫu hình cây thông Giáng sinh cấp 1 là một hàng duy nhất '$0\ 1$'; và mẫu hình cấp 2 là

$$\begin{array}{ccc}
 & 10 & \\
00 & 01 & 11
\end{array}\,. \tag{35}$$

Tổng quát, ta nhận được mẫu hình cây thông Giáng sinh cấp $n + 1$ bằng cách lấy mọi hàng '$\sigma_1\ \sigma_2\ \dots\ \sigma_s$' của mẫu hình cấp $n$ và thay thế nó bằng hai hàng

$$\begin{array}{ccccccc}
 & \sigma_2 0 & \dots & \sigma_s 0 & \\
\sigma_1 0 & \sigma_1 1 & \dots & \sigma_{s-1} 1 & \sigma_s 1
\end{array}\,. \tag{36}$$

(Hàng đầu tiên trong hai hàng này được bỏ qua khi $s = 1$.)

Tiến hành theo cách này, chẳng hạn ta thu được mẫu hình cấp 8 xuất hiện trong Bảng 4 ở trang tiếp theo. Dễ dàng kiểm chứng bằng quy nạp rằng
- i) Mỗi xâu trong số $2^n$ xâu bit xuất hiện đúng một lần trong mẫu hình.
- ii) Các xâu bit có $k$ chữ số $1$ đều xuất hiện trong cùng một cột.
- iii) Bên trong mỗi hàng, các xâu bit liên tiếp khác nhau bởi việc đổi một chữ số $0$ thành một chữ số $1$.

Nếu ta hình dung các xâu bit biểu diễn các tập hợp con của $\{1, \dots, n\}$, với các bit $1$ chỉ ra các phần tử của một tập hợp, thì tính chất (iii) nói rằng mỗi hàng biểu diễn một *dây chuyền* (*chain*) trong đó mỗi tập hợp con đều bị phủ bởi tập hợp kế tiếp nó. Viết bằng ký hiệu, sử dụng ký hiệu của Mục 7.1.3, mọi hàng $\sigma_1\ \sigma_2\ \dots\ \sigma_s$ đều có tính chất là $\sigma_j \subseteq \sigma_{j+1}$ và $\nu(\sigma_{j+1}) = \nu(\sigma_j) + 1$ với $1 \le j < s$.

Các tính chất (i) và (ii) cho ta biết rằng có đúng $\binom{n}{k}$ phần tử ở cột $k$, nếu ta đánh số các cột từ $0$ đến $n$. Nhận xét này, kết hợp với sự kiện mỗi hàng đều được căn giữa theo các cột, chứng minh rằng tổng số hàng là $\max_{0 \le k \le n} \binom{n}{k} = \binom{n}{\lfloor n/2 \rfloor}$, đúng như đã khẳng định. Chúng ta hãy gọi con số này là $M_n$.

> \* Tên gọi này được chọn vì lý do tình cảm, bởi vì mẫu hình có hình dáng tổng thể khá giống với một cây thông lễ hội, và bởi vì nó là chủ đề của "Bài giảng Cây thông Giáng sinh" thường niên lần thứ chín của tác giả tại Đại học Stanford vào tháng 12 năm 2002.

<!-- [Vol. 4A | Book Page 458 | PDF Page 475] -->
<a id="page-458"></a>

#### Bảng 4
MẪU HÌNH CÂY THÔNG GIÁNG SINH CẤP 8

```text
                                    10101010
                           10101000 10101001 10101011
                                    10101100
                           10100100 10100101 10101101
                           10100010 10100110 10101110
                  10100000 10100001 10100011 10100111 10101111
                                    10110010
                           10110000 10110001 10110011
                                    10110100
                           10010100 10010101 10110101
                           10010010 10010110 10110110
                  10010000 10010001 10010011 10010111 10110111
                                    10111000
                           10011000 10011001 10111001
                           10001010 10011010 10111010
                  10001000 10001001 10001011 10011011 10111011
                           10001100 10011100 10111100
                  10000100 10000101 10001101 10011101 10111101
                  10000010 10000110 10001110 10011110 10111110
         10000000 10000001 10000011 10000111 10001111 10011111 10111111
                                    11001010
                           11001000 11001001 11001011
                                    11001100
                           11000100 11000101 11001101
                           11000010 11000110 11001110
                  11000000 11000001 11000011 11000111 11001111
                                    11010010
                           11010000 11010001 11010011
                                    11010100
                           01010100 01010101 11010101
                           01010010 01010110 11010110
                  01010000 01010001 01010011 01010111 11010111
                                    11011000
                           01011000 01011001 11011001
                           01001010 01011010 11011010
                  01001000 01001001 01001011 01011011 11011011
                           01001100 01011100 11011100
                  01000100 01000101 01001101 01011101 11011101
                  01000010 01000110 01001110 01011110 11011110
         01000000 01000001 01000011 01000111 01001111 01011111 11011111
                                    11100010
                           11100000 11100001 11100011
                                    11100100
                           01100100 01100101 11100101
                           01100010 01100110 11100110
                  01100000 01100001 01100011 01100111 11100111
                                    11101000
                           01101000 01101001 11101001
                           00101010 01101010 11101010
                  00101000 00101001 00101011 01101011 11101011
                           00101100 01101100 11101100
                  00100100 00100101 00101101 01101101 11101101
                  00100010 00100110 00101110 01101110 11101110
         00100000 00100001 00100011 00100111 00101111 01101111 11101111
                                    11110000
                           01110000 01110001 11110001
                           00110010 01110010 11110010
                  00110000 00110001 00110011 01110011 11110011
                           00110100 01110100 11110100
                  00010100 00010101 00110101 01110101 11110101
                  00010010 00010110 00110110 01110110 11110110
         00010000 00010001 00010011 00010111 00110111 01110111 11110111
                           00111000 01111000 11111000
                  00011000 00011001 00111001 01111001 11111001
                  00001010 00011010 00111010 01111010 11111010
         00001000 00001001 00001011 00011011 00111011 01111011 11111011
                           00001100 00011100 00111100 01111100 11111100
         00000100 00000101 00001101 00011101 00111101 01111101 11111101
         00000010 00000110 00001110 00011110 00111110 01111110 11111110
00000000 00000001 00000011 00000111 00001111 00011111 00111111 01111111 11111111
```

<!-- [Vol. 4A | Book Page 459 | PDF Page 476] -->
<a id="page-459"></a>

Một tập hợp $C$ gồm các xâu bit được gọi là một *họ rời rạc* (*clutter*), hay một "phản dây chuyền các tập hợp con" (*antichain of subsets*), nếu các xâu bit của nó là không thể so sánh được theo nghĩa $\sigma \not\subseteq \tau$ bất cứ khi nào $\sigma$ và $\tau$ là các phần tử phân biệt của $C$. Một định lý nổi tiếng của Emanuel Sperner [*Math. Zeitschrift* **27** (1928), 544–548] khẳng định rằng không có họ rời rạc nào trên $\{1, \dots, n\}$ có thể có nhiều hơn $M_n$ phần tử; và mẫu hình cây thông Giáng sinh cung cấp một phép chứng minh đơn giản, bởi vì không có họ rời rạc nào có thể chứa nhiều hơn một phần tử của mỗi hàng.

Thực vậy, mẫu hình cây thông Giáng sinh có thể được sử dụng để chỉ ra rằng còn có nhiều điều hơn thế nữa là đúng. Trước hết chúng ta hãy lưu ý rằng có đúng $\binom{n}{k} - \binom{n}{k-1}$ hàng có độ dài $n + 1 - 2k$ hiện diện, với $0 \le k \le n/2$, bởi vì có đúng $\binom{n}{k}$ phần tử ở cột $k$. Ví dụ, Bảng 4 có một hàng có độ dài 9, cụ thể là hàng dưới cùng; nó cũng có $\binom{8}{1} - \binom{8}{0} = 7$ hàng có độ dài 7, $\binom{8}{2} - \binom{8}{1} = 20$ hàng có độ dài 5, $\binom{8}{3} - \binom{8}{2} = 28$ hàng có độ dài 3, và $\binom{8}{4} - \binom{8}{3} = 14$ hàng có độ dài 1. Hơn nữa, những con số $\binom{n}{k} - \binom{n}{k-1}$ này xuất hiện trong tam giác Catalan $(22)$, bởi vì chúng bằng $C_{k(n-k)}$ theo công thức $(23)$.

Nghiên cứu sâu hơn cho thấy mối liên hệ với số Catalan này không đơn thuần là một sự trùng hợp ngẫu nhiên; trên thực tế, các dấu ngoặc lồng nhau chính là chìa khóa để hiểu sâu hơn về mẫu hình cây thông Giáng sinh, bởi vì lý thuyết về các dấu ngoặc cho ta biết một xâu bit tùy ý nằm khớp vào vị trí nào trong mảng. Giả sử ta sử dụng các ký hiệu $\mathtt{(}$ và $\mathtt{)}$ thay cho $1$ và $0$, tương ứng. Bất kỳ xâu dấu ngoặc nào, dù có lồng nhau hay không, đều có thể được viết một cách duy nhất dưới dạng

$$\alpha_0\,\mathtt{)}\,\dots\,\alpha_{p-1}\,\mathtt{)}\,\alpha_p\,\mathtt{(}\,\alpha_{p+1}\,\dots\,\mathtt{(}\,\alpha_q \tag{37}$$

với $p$ và $q$ nào đó thỏa mãn $0 \le p \le q$, trong đó các xâu con $\alpha_0, \dots, \alpha_q$ được lồng nhau hợp lệ và có thể rỗng; một cách tường minh, $p$ dấu ngoặc phải và $q - p$ dấu ngoặc trái là "tự do" theo nghĩa chúng không có bạn ghép cặp. Ví dụ, xâu

$$\mathtt{)\,\underbrace{((\,)\,)\,(\,)}}\,\mathtt{)\,\underbrace{(\,)}}\,\mathtt{)\,\,\,)\,\,\,)\,\,\,(\,\,\,(\,\,\,(\,\,\,(\,\,\,(\,\,\,\underbrace{(\,)}}\,\mathtt{(\,\underbrace{(\,)\,(\,)}}\,\mathtt{(\,\underbrace{((\,))}} \tag{38}$$

có $p = 5$, $q = 12$, $\alpha_0 = \epsilon$, $\alpha_1 = \mathtt{(())()}$, $\alpha_2 = \mathtt{()}$, $\alpha_3 = \epsilon, \dots, \alpha_{12} = \mathtt{(())}$. Tổng quát, xâu $(37)$ là một phần của một dây chuyền có độ dài $q + 1$,

$$\alpha_0\,\mathtt{)}\,\dots\,\alpha_{q-1}\,\mathtt{)}\,\alpha_q,\quad \alpha_0\,\mathtt{)}\,\dots\,\alpha_{q-2}\,\mathtt{)}\,\alpha_{q-1}\,\mathtt{(}\,\alpha_q,\quad \dots,\quad \alpha_0\,\mathtt{(}\,\alpha_1\,\dots\,\mathtt{(}\,\alpha_q, \tag{39}$$

trong đó ta bắt đầu với $q$ dấu $\mathtt{)}$ tự do và đổi chúng từng cái một thành các dấu $\mathtt{(}$ tự do. Mọi hàng của mẫu hình cây thông Giáng sinh đều thu được theo đúng cách này, nhưng sử dụng $1$ và $0$ thay vì $\mathtt{(}$ và $\mathtt{)}$; bởi vì nếu dây chuyền $\sigma_1\ \dots\ \sigma_s$ tương ứng với các xâu lồng nhau $\alpha_0, \dots, \alpha_{s-1}$, thì các dây chuyền hậu duệ của nó trong $(36)$ tương ứng lần lượt với $\alpha_0, \dots, \alpha_{s-3}, \alpha_{s-2}\mathtt{(}\alpha_{s-1}\mathtt{)}$ và với $\alpha_0, \dots, \alpha_{s-3}, \alpha_{s-2}, \alpha_{s-1}, \epsilon$. [Xem Curtis Greene và Daniel J. Kleitman, *J. Combinatorial Theory* **A20** (1976), 80–88.]

Hơn nữa, hãy lưu ý rằng các phần tử tận cùng bên phải trong mỗi hàng của mẫu hình—chẳng hạn như $10101010$, $10101011$, $10101100$, $10101101, \dots, 11111110$, $11111111$ trong trường hợp $n = 8$—nằm theo thứ tự từ điển. Như vậy, ví dụ, mười bốn hàng có độ dài 1 trong Bảng 4 tương ứng chính xác với mười bốn xâu dấu ngoặc lồng nhau trong Bảng 1. Nhận xét này giúp ta dễ dàng sinh tuần tự các hàng của Bảng 4 từ dưới lên trên, bằng một phương pháp tương tự như Thuật toán P; xem bài tập 77.

<!-- [Vol. 4A | Book Page 460 | PDF Page 477] -->
<a id="page-460"></a>

Giả sử $f(x_1, \dots, x_n)$ là một hàm Boole đơn điệu bất kỳ của $n$ biến. Nếu $\sigma = a_1 \dots a_n$ là một xâu bit bất kỳ có độ dài $n$, ta có thể viết $f(\sigma) = f(a_1, \dots, a_n)$ cho thuận tiện. Bất kỳ hàng $\sigma_1\ \dots\ \sigma_s$ nào của mẫu hình cây thông Giáng sinh cũng tạo thành một dây chuyền, nên ta có

$$0 \le f(\sigma_1) \le \dots \le f(\sigma_s) \le 1. \tag{40}$$

Nói cách khác, có một chỉ số $t$ sao cho $f(\sigma_j) = 0$ với $j < t$ và $f(\sigma_j) = 1$ với $j \ge t$; ta sẽ biết giá trị của $f(\sigma)$ cho tất cả $2^n$ xâu bit $\sigma$ nếu ta biết các chỉ số $t$ cho từng hàng của mẫu hình.

Georges Hansel [*Comptes Rendus Acad. Sci.* (A) **262** (Paris, 1966), 1088–1090] đã nhận thấy rằng mẫu hình cây thông Giáng sinh có một tính chất quan trọng khác: Nếu $\sigma_{j-1}$, $\sigma_j$, và $\sigma_{j+1}$ là ba phần tử liên tiếp của bất kỳ hàng nào, thì xâu bit

$$\sigma'_j = \sigma_{j-1} \oplus \sigma_j \oplus \sigma_{j+1} \tag{41}$$

nằm ở một hàng *phía trước*. Trên thực tế, $\sigma'_j$ nằm ở cùng cột với $\sigma_j$, và nó thỏa mãn

$$\sigma_{j-1} \subseteq \sigma'_j \subseteq \sigma_{j+1}; \tag{42}$$

nó được gọi là phần bù tương đối của $\sigma_j$ trong khoảng $(\sigma_{j-1} \mathrel{..} \sigma_{j+1})$. Nhận xét của Hansel rất dễ chứng minh bằng quy nạp, nhờ quy tắc đệ quy $(36)$ định nghĩa mẫu hình cây thông Giáng sinh. Ông đã sử dụng nó để chỉ ra rằng ta có thể suy ra giá trị của $f(\sigma)$ cho mọi $\sigma$ bằng cách thực sự tính giá trị của hàm tại tương đối ít vị trí được chọn khéo léo; bởi vì nếu ta biết giá trị của $f(\sigma'_j)$, ta sẽ biết được hoặc $f(\sigma_{j-1})$ hoặc $f(\sigma_{j+1})$ nhờ hệ thức $(42)$.

**Thuật toán H** (*Học một hàm Boole đơn điệu*). Giả sử $f(x_1, \dots, x_n)$ là một hàm Boole không giảm theo từng biến Boole, nhưng ngoài ra thì chưa biết. Cho một xâu bit $\sigma$ có độ dài $n$, gọi $r(\sigma)$ là số hiệu của hàng mà trong đó $\sigma$ xuất hiện ở mẫu hình cây thông Giáng sinh, với $1 \le r(\sigma) \le M_n$. Nếu $1 \le m \le M_n$, gọi $s(m)$ là số lượng xâu bit trong hàng $m$; đồng thời gọi $\chi(m, k)$ là xâu bit ở cột $k$ của hàng đó, với $(n + 1 - s(m))/2 \le k \le (n - 1 + s(m))/2$. Thuật toán này xác định dãy các giá trị ngưỡng $t(1), t(2), \dots, t(M_n)$ sao cho

$$f(\sigma) = 1 \quad\Longleftrightarrow\quad \nu(\sigma) \ge t(r(\sigma)), \tag{43}$$

bằng cách tính giá trị của $f$ tại không quá hai điểm trên mỗi hàng.
- **H1.** [Lặp theo $m$.] Thực hiện các bước từ H2 đến H4 với $m = 1, \dots, M_n$; sau đó dừng lại.
- **H2.** [Bắt đầu hàng $m$.] Đặt $a \leftarrow (n + 1 - s(m))/2$ và $z \leftarrow (n - 1 + s(m))/2$.
- **H3.** [Thực hiện tìm kiếm nhị phân.] Nếu $z \le a + 1$, chuyển sang bước H4. Ngược lại đặt $k \leftarrow \lfloor(a + z)/2\rfloor$, và

$$\sigma \leftarrow \chi(m, k - 1) \oplus \chi(m, k) \oplus \chi(m, k + 1). \tag{44}$$

  Nếu $k \ge t(r(\sigma))$, đặt $z \leftarrow k$; ngược lại đặt $a \leftarrow k$. Lặp lại bước H3.
- **H4.** [Tính giá trị.] Nếu $f(\chi(m, a)) = 1$, đặt $t(m) \leftarrow a$; ngược lại, nếu $a = z$, đặt $t(m) \leftarrow a + 1$; trong trường hợp còn lại đặt $t(m) \leftarrow z + 1 - f(\chi(m, z))$. $\blacksquare$

<!-- [Vol. 4A | Book Page 461 | PDF Page 478] -->
<a id="page-461"></a>

Thuật toán của Hansel là *tối ưu*, theo nghĩa nó tính giá trị của $f$ tại ít điểm nhất có thể trong trường hợp xấu nhất. Bởi vì nếu $f$ tình cờ là hàm ngưỡng

$$f(\sigma) = [\nu(\sigma) > n/2], \tag{45}$$

thì *bất kỳ* thuật toán hợp lệ nào học được $f$ trên $m$ hàng đầu tiên của mẫu hình cây thông Giáng sinh đều phải tính $f(\sigma)$ ở cột $\lfloor n/2 \rfloor$ của mỗi hàng, và ở cột $\lfloor n/2 \rfloor + 1$ của mỗi hàng có kích thước lớn hơn 1. Bằng không, ta sẽ không thể phân biệt được $f$ với một hàm chỉ khác nó tại một điểm chưa được kiểm tra. [Xem V. K. Korobkov, *Problemy Kibernetiki* **13** (1965), 5–28, Định lý 5.]

#### Cây và rừng có hướng.

Bây giờ chúng ta hãy chuyển sang một loại cây khác, trong đó mối quan hệ cha-con là quan trọng nhưng thứ tự của các nút con trong mỗi gia đình thì không. Một *rừng có hướng* (*oriented forest*) gồm $n$ nút có thể được định nghĩa bởi một dãy các con trỏ $p_1 \dots p_n$, trong đó $p_j$ là cha của nút $j$ (hoặc $p_j = 0$ nếu $j$ là một gốc); đồ thị có hướng trên tập đỉnh $\{0, 1, \dots, n\}$ với các cung $\{j \to p_j \mid 1 \le j \le n\}$ sẽ không có chu trình có hướng nào. Một *cây có hướng* (*oriented tree*) là một rừng có hướng có đúng một gốc. (Xem Mục 2.3.4.2.) Mọi rừng có hướng $n$-nút đều tương đương với một cây có hướng $(n + 1)$-nút, bởi vì gốc của cây đó có thể được xem là cha của tất cả các gốc của rừng. Chúng ta đã thấy trong Mục 2.3.4.4 rằng có $A_n$ cây có hướng với $n$ nút, trong đó một vài giá trị đầu tiên là

$$\begin{array}{c@{\ \,}c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c}
n = & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 \\
A_n = & 1 & 1 & 2 & 4 & 9 & 20 & 48 & 115 & 286 & 719 & 1842 & 4766 & 12486 & 32973
\end{array}\,; \tag{46}$$

về mặt tiệm cận, $A_n = c\alpha^n n^{-3/2} + O(\alpha^n n^{-5/2})$ trong đó $\alpha \approx 2.9558$ và $c \approx 0.4399$. Như vậy, chẳng hạn, chỉ có 9 trong số 14 rừng ở Bảng 1 là phân biệt khi ta phớt lờ thứ tự ngang từ trái sang phải và chỉ xét định hướng dọc.

Mọi rừng có hướng đều tương ứng với một rừng có thứ tự duy nhất nếu ta sắp xếp các thành viên của mỗi gia đình một cách thích hợp, sử dụng một thứ tự trên các cây được giới thiệu bởi H. I. Scoins [*Machine Intelligence* **3** (1968), 43–60]: Hãy nhớ lại từ $(11)$ rằng các rừng có thứ tự có thể được đặc trưng bởi các mã mức (*level codes*) $c_1 \dots c_n$ của chúng, trong đó nút $j$ theo thứ tự trước xuất hiện ở mức $c_j$. Một rừng có thứ tự được gọi là *chính tắc* (*canonical*) nếu các dãy mã mức cho các cây con trong mỗi gia đình nằm theo thứ tự từ điển không tăng. Ví dụ, các rừng chính tắc trong Bảng 1 là những rừng có mã mức $c_1 c_2 c_3 c_4$ là $0000$, $0100$, $0101$, $0110$, $0111$, $0120$, $0121$, $0122$, và $0123$. Dãy mức $0112$ không phải là chính tắc, bởi vì các cây con của gốc có các mã mức tương ứng là $1$ và $12$; xâu $1$ nhỏ hơn $12$ theo thứ tự từ điển. Ta có thể dễ dàng kiểm chứng bằng quy nạp rằng *các mã mức chính tắc là lớn nhất theo thứ tự từ điển, trong tất cả các cách sắp xếp lại các cây con của một rừng có hướng cho trước.*

T. Beyer và S. M. Hedetniemi [*SICOMP* **9** (1980), 706–712] đã nhận thấy rằng có một cách đơn giản đáng kinh ngạc để sinh các rừng có hướng nếu ta thăm chúng theo thứ tự từ điển *giảm dần* của các mã mức chính tắc. Giả sử $c_1 \dots c_n$ là chính tắc, trong đó $c_k > 0$ và $c_{k+1} = \dots = c_n = 0$. Dãy nhỏ hơn kế tiếp thu được bằng cách giảm $c_k$, rồi tăng $c_{k+1} \dots c_n$ lên các mức lớn nhất nhất quán với tính chính tắc; và những mức đó rất dễ tính. Bởi vì nếu $j = p_k$ là cha của nút $k$, ta có $c_j = c_k - 1 < c_l$ với $j < l \le k$, do đó các mức $c_j \dots c_k$

<!-- [Vol. 4A | Book Page 462 | PDF Page 479] -->
<a id="page-462"></a>

biểu diễn cây con hiện đang có gốc tại nút $j$. Vì vậy, để nhận được dãy mức lớn nhất nhỏ hơn $c_1 \dots c_n$, ta thay thế $c_k \dots c_n$ bằng $n + 1 - k$ phần tử đầu tiên của dãy vô hạn $(c_j \dots c_{k-1})^\infty = c_j \dots c_{k-1} c_j \dots c_{k-1} c_j \dots\,$. (Hiệu ứng đạt được là loại bỏ $k$ khỏi vị trí hiện tại của nó với tư cách là nút con phải nhất của $j$, rồi nối thêm các cây con mới là anh em ruột của $j$, bằng cách nhân bản $j$ cùng các hậu duệ của nó nhiều lần nhất có thể. Quá trình nhân bản này có thể kết thúc ngay giữa chừng của dãy $c_j \dots c_{k-1}$, nhưng điều đó không gây ra khó khăn gì bởi vì mọi tiền tố của một dãy mức chính tắc đều là chính tắc.) Ví dụ, để thu được dãy kế tiếp của bất kỳ dãy mã chính tắc nào kết thúc bằng $2344343300000000$, ta thay thế phần cuối $300000000$ bằng $2344343234$.

**Thuật toán O** (*Rừng có hướng*). Thuật toán này sinh tất cả các rừng có hướng trên $n$ nút, bằng cách thăm tất cả các rừng $n$-nút chính tắc theo thứ tự từ điển giảm dần của các mã mức $c_1 \dots c_n$ của chúng. Tuy nhiên, các mã mức không được tính một cách tường minh; mỗi rừng chính tắc được biểu diễn trực tiếp bằng dãy các con trỏ cha $p_1 \dots p_n$ của nó, theo thứ tự trước của các nút. Để sinh tất cả các cây có hướng trên $n + 1$ nút, ta có thể hình dung nút 0 là gốc.
- **O1.** [Khởi tạo.] Đặt $p_k \leftarrow k - 1$ với $0 \le k \le n$. (Đặc biệt, bước này làm cho $p_0$ khác không, để dùng trong việc kiểm tra kết thúc; xem bước O4.)
- **O2.** [Thăm.] Thăm rừng được biểu diễn bởi các con trỏ cha $p_1 \dots p_n$.
- **O3.** [Trường hợp dễ?] Nếu $p_n > 0$, đặt $p_n \leftarrow p_{p_n}$ và quay lại bước O2.
- **O4.** [Tìm $j$ và $k$.] Tìm $k < n$ lớn nhất sao cho $p_k \ne 0$. Kết thúc thuật toán nếu $k = 0$; ngược lại đặt $j \leftarrow p_k$ và $d \leftarrow k - j$.
- **O5.** [Nhân bản.] Nếu $p_{k-d} = p_j$, đặt $p_k \leftarrow p_j$; ngược lại đặt $p_k \leftarrow p_{k-d} + d$. Quay lại bước O2 nếu $k = n$; ngược lại đặt $k \leftarrow k + 1$ và lặp lại bước này. $\blacksquare$

Giống như trong các thuật toán khác mà chúng ta đã thấy, các vòng lặp ở các bước O4 và O5 có xu hướng khá ngắn; xem bài tập 88. Bài tập 90 chứng minh rằng những thay đổi nhỏ đối với thuật toán này là đủ để sinh tất cả các cách sắp xếp cạnh tạo thành các cây *tự do* (*free trees*).

#### Cây khung.

Bây giờ chúng ta hãy xét các đồ thị con tối thiểu "trải rộng" (*span*) trên một đồ thị cho trước. Nếu $G$ là một đồ thị liên thông trên $n$ đỉnh, các *cây khung* (*spanning trees*) của $G$ là các tập hợp con gồm $n - 1$ cạnh không chứa chu trình nào; một cách tương đương, chúng là các tập hợp con gồm các cạnh tạo thành một cây tự do kết nối tất cả các đỉnh. Cây khung rất quan trọng trong nhiều ứng dụng, đặc biệt là trong việc nghiên cứu mạng, vì vậy bài toán sinh tất cả các cây khung đã được khảo sát bởi nhiều tác giả. Trên thực tế, những cách có hệ thống để liệt kê tất cả chúng đã được phát triển từ đầu thế kỷ 20 bởi Wilhelm Feussner [*Annalen der Physik* (4) **9** (1902), 1304–1329], rất lâu trước khi có bất kỳ ai nghĩ đến việc sinh các loại cây khác.

Trong cuộc thảo luận dưới đây, chúng ta sẽ cho phép các đồ thị có số lượng cạnh tùy ý nối giữa hai đỉnh; nhưng ta không cho phép các khuyên đi từ một đỉnh tới chính nó, bởi vì các khuyên tự thân không thể là một phần của một cây. Ý tưởng cơ bản của Feussner rất đơn giản, nhưng lại cực kỳ thích hợp cho việc tính toán: Nếu $e$ là một cạnh bất kỳ của $G$, một cây khung hoặc chứa $e$ hoặc không chứa nó. Giả sử $e$ nối đỉnh $u$ với đỉnh $v$, và giả sử nó là một phần của một cây khung; khi đó $n - 2$ cạnh còn lại của cây đó tạo thành khung của đồ thị

<!-- [Vol. 4A | Book Page 463 | PDF Page 480] -->
<a id="page-463"></a>

$G \mathbin{/} e$ mà ta thu được bằng cách coi $u$ và $v$ là đồng nhất với nhau. Nói cách khác, các cây khung chứa $e$ về bản chất giống hệt với các cây khung của đồ thị co rút $G \mathbin{/} e$ thu được khi ta co $e$ lại thành một điểm duy nhất. Mặt khác, các cây khung *không* chứa $e$ là các cây khung của đồ thị rút gọn $G \setminus e$ thu được khi ta loại bỏ cạnh $e$. Do đó, viết bằng ký hiệu, tập hợp $S(G)$ gồm tất cả các cây khung của $G$ thỏa mãn

$$S(G) = e\,S(G \mathbin{/} e) \cup S(G \setminus e). \tag{47}$$

Malcolm J. Smith, trong luận văn Thạc sĩ của mình tại Đại học Victoria (1997), đã giới thiệu một cách rất đẹp để thực hiện hệ thức đệ quy $(47)$ bằng cách tìm tất cả các cây khung theo một thứ tự "mã Gray cửa xoay": Mỗi cây trong lược đồ của ông thu được từ cây liền trước nó bằng cách đơn giản loại bỏ một cạnh và thay thế bằng một cạnh khác. Những thứ tự như vậy không khó để tìm ra, nhưng bí quyết nằm ở chỗ thực hiện công việc đó một cách hiệu quả.

Ý tưởng cơ bản trong thuật toán của Smith là sinh $S(G)$ theo một cách sao cho cây khung đầu tiên bao hàm một *cây gần hoàn chỉnh* (*near tree*) cho trước, cụ thể là một tập hợp gồm $n - 2$ cạnh không chứa chu trình nào. Nhiệm vụ này là tầm thường nếu $n = 2$; ta đơn giản liệt kê tất cả các cạnh. Nếu $n > 2$ và nếu cây gần hoàn chỉnh đã cho là $\{e_1, \dots, e_{n-2}\}$, ta tiến hành như sau: Giả sử rằng $G$ liên thông; bằng không sẽ chẳng có cây khung nào cả. Lập $G \mathbin{/} e_1$ và nối thêm $e_1$ vào mỗi cây khung của nó, bắt đầu bằng một cây khung chứa $\{e_2, \dots, e_{n-2}\}$; lưu ý rằng $\{e_2, \dots, e_{n-2}\}$ là một cây gần hoàn chỉnh của $G \mathbin{/} e_1$, nên phép đệ quy này hoàn toàn có nghĩa. Nếu cây khung cuối cùng tìm được theo cách này cho $G \mathbin{/} e_1$ là $f_1 \dots f_{n-2}$, hãy hoàn tất nhiệm vụ bằng cách liệt kê tất cả các cây khung cho $G \setminus e_1$, bắt đầu bằng một cây khung chứa cây gần hoàn chỉnh $\{f_1, \dots, f_{n-2}\}$.

Ví dụ, giả sử $G$ là đồ thị

![Phương trình (48): Đồ thị G với 4 đỉnh và 5 cạnh](../../assets/vol4a/eq_7_2_1_6_48.png)

$$G = \text{[Đồ thị trên các đỉnh }1,2,3,4\text{ với các cạnh }p,q,r,s,t\text{]} \tag{48}$$

với bốn đỉnh và năm cạnh $\{p, q, r, s, t\}$. Bắt đầu với cây gần hoàn chỉnh $\{p, q\}$, thủ tục của Smith trước tiên lập đồ thị co rút

![Phương trình (49): Đồ thị co rút G / p](../../assets/vol4a/eq_7_2_1_6_49.png)

$$G \mathbin{/} p = \text{[Đồ thị trên các đỉnh }(1,2), 3, 4\text{ với các cạnh }q,r,s,t\text{]} \tag{49}$$

và liệt kê các cây khung của nó, bắt đầu bằng một cây khung chứa $\{q\}$. Danh sách này có thể là $qs, qt, ts, tr, rs$; như vậy các cây $pqs, pqt, pts, ptr$, và $prs$ trải rộng trên $G$. Nhiệm vụ còn lại là liệt kê các cây khung của

![Phương trình (50): Đồ thị rút gọn G \ p](../../assets/vol4a/eq_7_2_1_6_50.png)

$$G \setminus p = \text{[Đồ thị trên các đỉnh }1,2,3,4\text{ với các cạnh }q,r,s,t\text{]}\,, \tag{50}$$

bắt đầu bằng một cây khung chứa $\{r, s\}$; chúng là $rsq, rqt, qts$.

Một cài đặt chi tiết cho thuật toán của Smith hóa ra lại khá giàu tính khai sáng. Như thường lệ, ta biểu diễn đồ thị bằng cách cho hai cung $u \longrightarrow v$ và $v \longrightarrow u$ tương ứng với mỗi cạnh $u \relbar v$, và ta duy trì các danh sách gồm các "nút cung" (*arc nodes*) để biểu diễn các cung đi ra khỏi mỗi đỉnh. Chúng ta sẽ cần co rút và hoàn tác co rút các

<!-- [Vol. 4A | Book Page 464 | PDF Page 481] -->
<a id="page-464"></a>

cạnh của đồ thị, vì vậy ta sẽ làm cho các danh sách này được liên kết kép. Nếu $a$ trỏ tới một nút cung biểu diễn $u \longrightarrow v$, thì

$$\begin{aligned}
a \oplus 1 &\text{ trỏ tới "bạn ghép cặp" của } a, \text{ vốn biểu diễn } v \longrightarrow u; \\
t_a &\text{ là "đầu mút" của } a, \text{ cụ thể là } v \text{ (do đó } t_{a \oplus 1} = u\text{)}; \\
i_a &\text{ là một tên gọi tùy chọn dùng để nhận diện cạnh này (và bằng } i_{a \oplus 1}\text{)}; \\
n_a &\text{ trỏ tới phần tử kế tiếp trong danh sách cung của } u; \\
p_a &\text{ trỏ tới phần tử liền trước trong danh sách cung của } u; \\
\text{và } l_a &\text{ là một liên kết được dùng để khôi phục các cung bị xóa như giải thích bên dưới.}
\end{aligned}$$


Các đỉnh được biểu diễn bởi các số nguyên $\{1, \dots, n\}$; và cung số $v - 1$ là một nút tiêu đề (header node) cho danh sách cung liên kết kép của đỉnh $v$. Một nút tiêu đề $a$ có thể nhận diện được nhờ thực tế là đầu mút của nó, $t_a$, bằng 0. Ta đặt $d_v$ là bậc của đỉnh $v$. Do đó, chẳng hạn, đồ thị $(48)$ có thể được biểu diễn bởi $(d_1, d_2, d_3, d_4) = (2, 3, 3, 2)$ và bởi mười bốn nút dữ liệu cung sau đây:

$$\begin{array}{c@{\ \,}c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c}
a = & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 \\
t_a = & 0 & 0 & 0 & 0 & 1 & 2 & 1 & 3 & 2 & 3 & 2 & 4 & 3 & 4 \\
i_a = & & & & & p & p & q & q & r & r & s & s & t & t \\
n_a = & 5 & 4 & 6 & 10 & 9 & 7 & 8 & 0 & 13 & 11 & 12 & 1 & 3 & 2 \\
p_a = & 7 & 11 & 13 & 12 & 1 & 0 & 2 & 5 & 6 & 4 & 3 & 9 & 10 & 8
\end{array}$$

Đệ quy ngầm định trong thuật toán của Smith có thể được điều khiển một cách thuận tiện bằng cách sử dụng một mảng các con trỏ cung $a_1 \dots a_{n-1}$. Ở mức $l$ của quá trình, các cung $a_1 \dots a_{l-1}$ biểu thị các cạnh đã được đưa vào cây khung hiện tại; $a_l$ bị bỏ qua; và các cung $a_{l+1} \dots a_{n-1}$ biểu thị các cạnh của một cận cây trên đồ thị co rút $(\dots(G \mathbin{/} a_1)\dots) \mathbin{/} a_{l-1}$ sẽ là một phần của cây khung tiếp theo được thăm.

Ngoài ra còn có một mảng các con trỏ cung khác $s_1 \dots s_{n-2}$, biểu diễn các ngăn xếp chứa các cung đã bị loại bỏ tạm thời khỏi đồ thị hiện tại. Phần tử trên cùng của ngăn xếp cho mức $l$ là $s_l$, và mỗi cung $a$ liên kết tới phần tử kế tiếp của nó, $l_a$ (bằng 0 ở đáy ngăn xếp).

Một cạnh mà việc loại bỏ nó sẽ làm mất tính liên thông của một đồ thị liên thông được gọi là một *cầu* (bridge). Một trong những điểm mấu chốt của thuật toán dưới đây là thực tế rằng chúng ta muốn giữ cho đồ thị hiện tại luôn liên thông; do đó ta không gán $G \leftarrow G \setminus e$ khi $e$ là một cầu.

**Thuật toán S** (*Tất cả các cây khung*). Cho một đồ thị liên thông được biểu diễn bằng các cấu trúc dữ liệu giải thích ở trên, thuật toán này thăm tất cả các cây khung của nó.

Một kỹ thuật gọi là "liên kết nhảy múa" (dancing links), mà chúng ta sẽ thảo luận sâu rộng trong Mục 7.2.2.1, được sử dụng ở đây để loại bỏ và khôi phục các phần tử khỏi và vào các danh sách liên kết kép. Ký hiệu viết tắt "$\operatorname{delete}(a)$" trong các bước bên dưới là cách viết gọn cho cặp phép toán

$$n_{p_a} \leftarrow n_a, \quad p_{n_a} \leftarrow p_a; \tag{51}$$

tương tự, "$\operatorname{undelete}(a)$" viết tắt cho

$$p_{n_a} \leftarrow a, \quad n_{p_a} \leftarrow a. \tag{52}$$

<!-- [Vol. 4A | Book Page 465 | PDF Page 482] -->
<a id="page-465"></a>

- **S1.** [Khởi tạo.] Đặt $a_1 \dots a_{n-1}$ thành một cây khung của đồ thị. (Xem bài tập 94.) Đồng thời đặt $x \leftarrow 0$, $l \leftarrow 1$, và $s_1 \leftarrow 0$. Nếu $n = 2$, đặt $v \leftarrow 1$, $e \leftarrow n_0$, và chuyển sang S5.
- **S2.** [Vào mức $l$.] Đặt $e \leftarrow a_{l+1}$, $u \leftarrow t_e$, và $v \leftarrow t_{e \oplus 1}$. Nếu $d_u > d_v$, hoán đổi $v \leftrightarrow u$ và đặt $e \leftarrow e \oplus 1$.
- **S3.** [Co rút $e$.] (Bây giờ ta sẽ làm cho $u$ đồng nhất với $v$ bằng cách chèn danh sách kề của $u$ vào danh sách kề của $v$. Ta cũng phải xóa tất cả các cạnh trước đó giữa $u$ và $v$, bao gồm cả chính $e$, bởi vì nếu không các cạnh đó sẽ trở thành các khuyên. Các cạnh bị xóa được liên kết với nhau để ta có thể khôi phục chúng sau này ở bước S7.) Đặt $k \leftarrow d_u + d_v$, $f \leftarrow n_{u-1}$, và $g \leftarrow 0$. Trong khi $t_f \ne 0$, thực hiện như sau: Nếu $t_f = v$, $\operatorname{delete}(f)$, $\operatorname{delete}(f \oplus 1)$, và đặt $k \leftarrow k - 2$, $l_f \leftarrow g$, $g \leftarrow f$; ngược lại đặt $t_{f \oplus 1} \leftarrow v$. Sau đó đặt $f \leftarrow n_f$ và lặp lại các phép toán này cho đến khi $t_f = 0$. Cuối cùng đặt $l_e \leftarrow g$, $d_v \leftarrow k$, $g \leftarrow v - 1$, $n_{p_f} \leftarrow n_g$, $p_{n_g} \leftarrow p_f$, $p_{n_f} \leftarrow g$, $n_g \leftarrow n_f$, và $a_l \leftarrow e$.
- **S4.** [Tăng $l$.] Đặt $l \leftarrow l + 1$. Nếu $l < n - 1$, đặt $s_l \leftarrow 0$ và quay lại S2. Ngược lại đặt $e \leftarrow n_{v-1}$.
- **S5.** [Thăm.] (Đồ thị hiện tại bây giờ chỉ còn hai đỉnh, một trong số đó là $v$.) Đặt $a_{n-1} \leftarrow e$ và thăm cây khung $a_1 \dots a_{n-1}$. (Nếu $x = 0$, đây là cây khung đầu tiên được thăm; ngược lại nó khác với cây đứng trước nó ở chỗ xóa $x$ và chèn $e$.) Đặt $x \leftarrow e$ và $e \leftarrow n_e$. Lặp lại bước S5 nếu $t_e \ne 0$.
- **S6.** [Giảm $l$.] Đặt $l \leftarrow l - 1$. Kết thúc thuật toán nếu $l = 0$; ngược lại đặt $e \leftarrow a_l$, $u \leftarrow t_e$, và $v \leftarrow t_{e \oplus 1}$.
- **S7.** [Bỏ co rút $e$.] Đặt $f \leftarrow u - 1$, $g \leftarrow v - 1$, $n_g \leftarrow n_{p_f}$, $p_{n_g} \leftarrow g$, $n_{p_f} \leftarrow f$, $p_{n_f} \leftarrow f$, và $f \leftarrow p_f$. Trong khi $t_f \ne 0$, đặt $t_{f \oplus 1} \leftarrow u$ và $f \leftarrow p_f$. Sau đó đặt $f \leftarrow l_e$, $k \leftarrow d_v$; trong khi $f \ne 0$ đặt $k \leftarrow k + 2$, $\operatorname{undelete}(f \oplus 1)$, $\operatorname{undelete}(f)$, và đặt $f \leftarrow l_f$. Cuối cùng đặt $d_v \leftarrow k - d_u$.
- **S8.** [Kiểm tra cầu.] Nếu $e$ là một cầu, chuyển sang S9. (Xem bài tập 95 về một cách thực hiện phép kiểm tra này.) Ngược lại đặt $x \leftarrow e$, $l_e \leftarrow s_l$, $s_l \leftarrow e$; $\operatorname{delete}(e)$ và $\operatorname{delete}(e \oplus 1)$. Đặt $d_u \leftarrow d_u - 1$, $d_v \leftarrow d_v - 1$, và chuyển sang S2.
- **S9.** [Hoàn tác các phép xóa ở mức $l$.] Đặt $e \leftarrow s_l$. Trong khi $e \ne 0$, đặt $u \leftarrow t_e$, $v \leftarrow t_{e \oplus 1}$, $d_u \leftarrow d_u + 1$, $d_v \leftarrow d_v + 1$, $\operatorname{undelete}(e \oplus 1)$, $\operatorname{undelete}(e)$, và $e \leftarrow l_e$. Quay lại S6. $\blacksquare$

Độc giả được khuyến khích chạy thử qua các bước của thuật toán này trên một đồ thị nhỏ chẳng hạn như $(48)$. Lưu ý rằng một trường hợp tinh tế phát sinh trong các bước S3 và S7, nếu danh sách kề của $u$ tình cờ trở nên rỗng. Cũng lưu ý rằng có thể thực hiện một số lối tắt, với cái giá là một thuật toán phức tạp hơn; chúng ta sẽ thảo luận về những cải tiến như vậy ở phần sau của mục này.

#### \*Đồ thị nối tiếp - song song.

Nhiệm vụ tìm tất cả các cây khung trở nên đặc biệt đơn giản khi đồ thị đã cho có một phân rã nối tiếp và/hoặc song song. Một *đồ thị nối tiếp - song song (series-parallel graph) giữa $s$ và $t$* là một đồ thị $G$ với hai đỉnh được chỉ định, $s$ và $t$, mà các cạnh của nó có thể được xây dựng đệ quy như sau: Hoặc $G$ chỉ gồm một cạnh duy nhất, $s \relbar t$; hoặc $G$ là một *siêu cạnh nối tiếp* (serial superedge) gồm $k \ge 2$ đồ thị con nối tiếp - song song $G_j$ giữa $s_j$ và $t_j$, được nối tiếp với nhau sao cho $s = s_1$ và $t_j = s_{j+1}$ với

<!-- [Vol. 4A | Book Page 466 | PDF Page 483] -->
<a id="page-466"></a>

$1 \le j < k$ và $t_k = t$; hoặc $G$ là một *siêu cạnh song song* (parallel superedge) gồm $k \ge 2$ đồ thị con nối tiếp - song song $G_j$ giữa $s$ và $t$ được nối song song với nhau. Phân rã này về cơ bản là duy nhất, khi biết $s$ và $t$, nếu ta yêu cầu các đồ thị con $G_j$ của các siêu cạnh nối tiếp bản thân chúng không phải là các siêu cạnh nối tiếp, và các đồ thị con $G_j$ của các siêu cạnh song song bản thân chúng không phải là song song.

Bất kỳ đồ thị nối tiếp - song song nào cũng có thể được biểu diễn thuận tiện dưới dạng một cây không có nút nào có bậc bằng 1. Các nút lá của cây này biểu diễn các cạnh, và các nút nhánh biểu diễn các siêu cạnh, luân phiên giữa nối tiếp và song song từ mức này sang mức khác. Chẳng hạn, cây

![Equation (53): Decomposition tree of a series-parallel graph](../../assets/vol4a/eq_7_2_1_6_53.png)

$$\text{[Cây có gốc }A\text{, các con }a, B(b, C(c, d), e), D(f, g)\text{]} \tag{53}$$

tương ứng với các đồ thị và đồ thị con nối tiếp - song song

![Equation (54): Series-parallel graphs and subgraphs A, B, C, D](../../assets/vol4a/eq_7_2_1_6_54.png)

$$A = \text{[song song: }a, B, D\text{]}, \quad B = \text{[nối tiếp: }b, C, e\text{]}, \quad C = \text{[song song: }c, d\text{]}, \quad D = \text{[nối tiếp: }f, g\text{]}, \tag{54}$$

nếu nút trên cùng $A$ được coi là song song. Các cạnh được đặt tên trong $(54)$, nhưng các đỉnh thì không, bởi vì các cạnh có tầm quan trọng hàng đầu đối với các cây khung.

Ta hãy gọi một *cận cây* (near tree) của một đồ thị nối tiếp - song song giữa $s$ và $t$ là một tập hợp gồm $n - 2$ cạnh không chứa chu trình và không nối $s$ với $t$. Các cây khung và cận cây của một đồ thị nối tiếp - song song rất dễ mô tả một cách đệ quy như sau: (1) Một cây khung của một siêu cạnh nối tiếp tương ứng với các cây khung của tất cả các đồ thị con chính $G_j$ của nó; một cận cây tương ứng với các cây khung trong tất cả ngoại trừ một trong các $G_j$, và một cận cây trong đồ thị con còn lại. (2) Một cận cây của một siêu cạnh song song tương ứng với các cận cây của tất cả các đồ thị con chính $G_j$ của nó; một cây khung tương ứng với các cận cây trong tất cả ngoại trừ một trong các $G_j$, và một cây khung trong đồ thị con còn lại.

Quy tắc (1) và (2) gợi ý các cấu trúc dữ liệu sau đây để liệt kê các cây khung và/hoặc các cận cây của các đồ thị nối tiếp - song song. Giả sử $p$ trỏ tới một nút trong một cây như $(53)$. Khi đó ta định nghĩa

$$\begin{aligned}
t_p &= 1 \text{ đối với các siêu cạnh nối tiếp, } 0 \text{ trong trường hợp ngược lại ("kiểu" của } p\text{)}; \\
v_p &= 1 \text{ nếu ta có một cây khung cho } p, \ 0 \text{ nếu ta có một cận cây}; \\
l_p &= \text{con trỏ tới con ngoài cùng bên trái của } p\text{, hoặc } 0 \text{ nếu } p \text{ là một lá}; \\
r_p &= \text{con trỏ tới anh em bên phải của } p\text{, quay vòng theo chu kỳ}; \\
d_p &= \text{con trỏ tới một con được chỉ định của } p, \text{ hoặc } 0 \text{ nếu } p \text{ là một lá.}
\end{aligned}$$

Nếu $q$ trỏ tới con ngoài cùng bên phải của $p$, thì "anh em bên phải" $r_q$ của nó bằng $l_p$. Và nếu $q$ trỏ tới *bất kỳ* con nào của $p$, các quy tắc (1) và (2) phát biểu rằng

$$v_q = \begin{cases}
v_p, & \text{nếu } q = d_p; \\
t_p, & \text{nếu } q \ne d_p.
\end{cases} \tag{55}$$

<!-- [Vol. 4A | Book Page 467 | PDF Page 484] -->
<a id="page-467"></a>

(Ví dụ, nếu $p$ là một nút nhánh biểu diễn một siêu cạnh nối tiếp, ta phải có $v_q = 1$ đối với tất cả ngoại trừ một trong các con của $p$; ngoại lệ duy nhất là con được chỉ định $d_p$. Như vậy ta phải có một cây khung cho tất cả các đồ thị con được ghép nối tiếp để tạo thành $p$, ngoại trừ một đồ thị con được chỉ định trong trường hợp ta có một cận cây cho $p$.)

Với bất kỳ cách thiết lập nào của các con trỏ con được chỉ định $d_p$, và với bất kỳ giá trị $0$ hoặc $1$ nào cho $v_p$ tại gốc của cây, Phương trình $(55)$ cho ta biết cách lan truyền các giá trị xuống tất cả các lá. Chẳng hạn, nếu ta đặt $v_A \leftarrow 1$ trong cây $(53)$, và nếu ta chỉ định con ngoài cùng bên trái của mỗi nút nhánh (sao cho $d_A = a$, $d_B = b$, $d_C = c$, và $d_D = f$), ta tìm được lần lượt

$$v_a = 1,\ v_B = 0,\ v_b = 0,\ v_C = 1,\ v_c = 1,\ v_d = 0,\ v_e = 1,\ v_D = 0,\ v_f = 0,\ v_g = 1. \tag{56}$$

Một nút lá $q$ có mặt trong cây khung khi và chỉ khi $v_q = 1$; do đó $(56)$ xác định cây khung $aceg$ của đồ thị nối tiếp - song song $A$ trong $(54)$.

Để thuận tiện, ta hãy gọi các *cấu hình* (configs) của $p$ là các cây khung của nó nếu $v_p = 1$, và là các cận cây của nó nếu $v_p = 0$. Chúng ta muốn sinh tất cả các cấu hình của gốc. Một nút nhánh $p$ được gọi là "dễ" (easy) nếu $v_p = t_p$; nghĩa là, một nút nối tiếp là dễ nếu các cấu hình của nó là các cây khung, và một nút song song là dễ nếu các cấu hình của nó là các cận cây. Nếu $p$ là dễ, các cấu hình của nó là tích Descartes của các cấu hình của các con của nó, cụ thể là tất cả các bộ $k$ phần tử gồm các cấu hình của các con, biến thiên độc lập nhau; con được chỉ định $d_p$ không đóng vai trò gì trong trường hợp dễ. Nhưng nếu $p$ là không dễ (uneasy), các cấu hình của nó là hợp của các bộ $k$ phần tử Descartes như vậy, lấy trên mọi cách chọn khả dĩ của $d_p$.

Trớ trêu thay, các nút dễ lại tương đối hiếm: Nhiều nhất một con của một nút không dễ (cụ thể là con được chỉ định) có thể là dễ, và tất cả các con của một nút dễ đều là không dễ trừ khi chúng là các lá.

Dù vậy, biểu diễn cây của một đồ thị nối tiếp - song song làm cho việc sinh đệ quy tất cả các cây khung và/hoặc cận cây của nó trở nên khá trực tiếp và hiệu quả. Các phép toán của Thuật toán S — co rút và bỏ co rút, xóa và khôi phục, phát hiện cầu — là không cần thiết khi ta làm việc với các đồ thị nối tiếp - song song. Hơn nữa, bài tập 99 chỉ ra rằng có một cách thú vị để thu được các cây khung hoặc cận cây theo thứ tự mã Gray cửa xoay, bằng cách sử dụng các con trỏ tiêu điểm như trong một số thuật toán mà ta đã thấy trước đây.

#### \*Các tinh chỉnh của Thuật toán S.

Mặc dù Thuật toán S cung cấp cho chúng ta một cách đơn giản và tương đối hiệu quả để thăm tất cả các cây khung của một đồ thị tổng quát, tác giả của nó là Malcolm Smith đã nhận ra rằng các tính chất của đồ thị nối tiếp - song song có thể được sử dụng để làm cho nó thậm chí còn tốt hơn nữa. Chẳng hạn, nếu một đồ thị có hai hay nhiều cạnh cùng nối giữa hai đỉnh $u$ và $v$, ta có thể gộp chúng lại thành một siêu cạnh; khi đó các cây khung của đồ thị ban đầu có thể thu được dễ dàng từ các cây khung của đồ thị rút gọn đơn giản hơn. Và nếu một đồ thị có một đỉnh $v$ bậc 2, sao cho các cạnh duy nhất chạm vào $v$ là $u \relbar v$ và $v \relbar w$, ta có thể khử $v$ và thay thế các cạnh đó bằng một siêu cạnh duy nhất giữa $u$ và $w$. Hơn nữa, bất kỳ đỉnh nào có bậc 1 đều có thể được khử một cách hiệu quả, cùng với cạnh kề của nó, bằng cách đơn giản là đưa cạnh đó vào mọi cây khung.

Sau khi các phép rút gọn trong đoạn văn trên đã được áp dụng cho một đồ thị $G$ đã cho, ta thu được một đồ thị rút gọn $\hat{G}$ không có các cạnh song song và không có các đỉnh

<!-- [Vol. 4A | Book Page 468 | PDF Page 485] -->
<a id="page-468"></a>

bậc 1 hoặc 2, cùng với một tập hợp gồm $m \ge 0$ đồ thị nối tiếp - song song $S_1, \dots, S_m$, biểu diễn các cạnh (hoặc siêu cạnh) bắt buộc phải được đưa vào tất cả các cây khung của $G$. Mọi cạnh còn lại $u \relbar v$ của $\hat{G}$, trên thực tế, tương ứng với một đồ thị nối tiếp - song song $S_{uv}$ giữa hai đỉnh $u$ và $v$. *Khi đó các cây khung của $G$ thu được dưới dạng hợp, lấy trên tất cả các cây khung $T$ của $\hat{G}$, của tích Descartes của các cây khung của $S_1, \dots, S_m$ và các cây khung của tất cả các $S_{uv}$ ứng với các cạnh $u \relbar v$ trong $T$, cùng với các cận cây của tất cả các $S_{uv}$ ứng với các cạnh $u \relbar v$ nằm trong $\hat{G}$ nhưng không nằm trong $T$.* Và tất cả các cây khung $T$ của $\hat{G}$ có thể thu được bằng cách sử dụng chiến lược của Thuật toán S.

Thực vậy, khi Thuật toán S được mở rộng theo cách này, các phép toán thay thế đồ thị hiện tại $G$ bằng $G \mathbin{/} e$ hoặc $G \setminus e$ của nó thường kích hoạt thêm các phép rút gọn nữa, khi các cạnh song song mới xuất hiện hoặc khi bậc của một đỉnh giảm xuống dưới 3. Do đó hóa ra là "trạng thái dừng" của đệ quy ngầm định trong Thuật toán S, cụ thể là trường hợp khi chỉ còn lại hai đỉnh (bước S5), không bao giờ thực sự xảy ra: Một đồ thị rút gọn $\hat{G}$ hoặc chỉ có một đỉnh duy nhất và không có cạnh nào, hoặc có ít nhất bốn đỉnh và sáu cạnh.

Thuật toán thu được vẫn giữ được tính chất cửa xoay đáng mong muốn của Thuật toán S, và nó khá đẹp mắt (mặc dù dài gấp khoảng bốn lần so với bản gốc); xem bài tập 100. Smith đã chứng minh rằng nó có thời gian chạy tiệm cận tốt nhất có thể: Nếu $G$ có $n$ đỉnh, $m$ cạnh, và $N$ cây khung, thuật toán thăm tất cả chúng trong $O(m + n + N)$ bước.

Hiệu năng của Thuật toán S và phiên bản nâng cấp của nó là Thuật toán $\text{S}'$ có thể được đánh giá rõ nhất bằng cách xem xét số lần truy cập bộ nhớ mà các thuật toán đó thực sự thực hiện khi chúng sinh các cây khung của các đồ thị điển hình, như được hiển thị trong Bảng 5. Dòng cuối cùng của bảng đó tương ứng với đồ thị $\textit{plane\_miles}(16, 0, 0, 1, 0, 0, 0)$ từ Stanford GraphBase, đóng vai trò như một liều thuốc giải "hữu cơ" cho các ví dụ thuần túy toán học ở các dòng trước đó. Đa đồ thị ngẫu nhiên ở dòng áp chót, cũng từ Stanford GraphBase, có thể được mô tả chính xác hơn bằng tên chính thức của nó là $\textit{random\_graph}(16, 37, 1, 0, 0, 0, 0, 0, 0)$. Mặc dù hình xuyến $4 \times 4$ đẳng cấu với khối lập phương 4 chiều (xem bài tập 7.2.1.1–17), hai đồ thị đẳng cấu đó mang lại thời gian chạy hơi khác nhau bởi vì các đỉnh và các cạnh của chúng được bắt gặp theo cách khác nhau khi các thuật toán chạy.

Nhìn chung ta có thể nói rằng Thuật toán S không quá tệ trên các ví dụ nhỏ, ngoại trừ khi đồ thị khá thưa; nhưng Thuật toán $\text{S}'$ bắt đầu tỏa sáng khi có nhiều cây khung. Một khi Thuật toán $\text{S}'$ đã chạy ổn định, nó có xu hướng cho ra đời một cây mới sau mỗi 18 hoặc 19 mem trôi qua.

Bảng 5 cũng chỉ ra rằng một đồ thị được định nghĩa bằng toán học thường có số lượng cây khung "tròn trịa" một cách đáng ngạc nhiên. Chẳng hạn, D. M. Cvetković [*Srpska Akademija Nauka, Matematicheski Institut* **11** (Belgrade: 1971), 135–141] đã khám phá ra, cùng với những điều khác, rằng khối lập phương $n$ chiều có chính xác

$$2^{2^n - n - 1}\,1^{\binom{n}{1}}\,2^{\binom{n}{2}}\dots n^{\binom{n}{n}} \tag{57}$$

cây khung. Các bài tập 104–109 khám phá một số lý do tại sao điều đó lại xảy ra.

<!-- [Vol. 4A | Book Page 469 | PDF Page 486] -->
<a id="page-469"></a>

#### Bảng 5
THỜI GIAN CHẠY TÍNH BẰNG MEM CẦN THIẾT ĐỂ SINH TẤT CẢ CÁC CÂY KHUNG

| | $m$ | $n$ | $N$ | Thuật toán S | Thuật toán $\text{S}'$ | $\mu$ mỗi cây (S) | $\mu$ mỗi cây ($\text{S}'$) |
| :--- | :---: | :---: | ---: | ---: | ---: | ---: | ---: |
| đường đi $P_{10}$ | 9 | 10 | 1 | $794\,\mu$ | $473\,\mu$ | $794.0$ | $473.0$ |
| đường đi $P_{100}$ | 99 | 100 | 1 | $9{,}974\,\mu$ | $5{,}063\,\mu$ | $9974.0$ | $5063.0$ |
| chu trình $C_{10}$ | 10 | 10 | 10 | $3{,}480\,\mu$ | $998\,\mu$ | $348.0$ | $99.8$ |
| chu trình $C_{100}$ | 100 | 100 | 100 | $355{,}605\,\mu$ | $10{,}538\,\mu$ | $3556.1$ | $105.4$ |
| đồ thị đầy đủ $K_4$ | 6 | 4 | 16 | $1{,}213\,\mu$ | $1{,}336\,\mu$ | $75.8$ | $83.5$ |
| đồ thị đầy đủ $K_{10}$ | 45 | 10 | $100{,}000{,}000$ | $3{,}759.58\,\text{M}\mu$ | $1{,}860.95\,\text{M}\mu$ | $37.6$ | $18.6$ |
| đồ thị hai phía đầy đủ $K_{5,5}$ | 25 | 10 | $390{,}625$ | $23.43\,\text{M}\mu$ | $8.88\,\text{M}\mu$ | $60.0$ | $22.7$ |
| lưới $4 \times 4$ $P_4 \mathbin{\square} P_4$ | 24 | 16 | $100{,}352$ | $12.01\,\text{M}\mu$ | $1.87\,\text{M}\mu$ | $119.7$ | $18.7$ |
| lưới $5 \times 5$ $P_5 \mathbin{\square} P_5$ | 40 | 25 | $557{,}568{,}000$ | $54.68\,\text{G}\mu$ | $10.20\,\text{G}\mu$ | $98.1$ | $18.3$ |
| hình trụ $4 \times 4$ $P_4 \mathbin{\square} C_4$ | 28 | 16 | $2{,}558{,}976$ | $230.96\,\text{M}\mu$ | $49.09\,\text{M}\mu$ | $90.3$ | $19.2$ |
| hình trụ $5 \times 5$ $P_5 \mathbin{\square} C_5$ | 45 | 25 | $38{,}720{,}000{,}000$ | $3{,}165.31\,\text{G}\mu$ | $711.69\,\text{G}\mu$ | $81.7$ | $18.4$ |
| hình xuyến $4 \times 4$ $C_4 \mathbin{\square} C_4$ | 32 | 16 | $42{,}467{,}328$ | $3{,}168.15\,\text{M}\mu$ | $823.08\,\text{M}\mu$ | $74.6$ | $19.4$ |
| khối lập phương 4 chiều $P_2 \mathbin{\square} P_2 \mathbin{\square} P_2 \mathbin{\square} P_2$ | 32 | 16 | $42{,}467{,}328$ | $3{,}172.19\,\text{M}\mu$ | $823.38\,\text{M}\mu$ | $74.7$ | $19.4$ |
| đa đồ thị ngẫu nhiên | 37 | 16 | $59{,}933{,}756$ | $3{,}818.19\,\text{M}\mu$ | $995.91\,\text{M}\mu$ | $63.7$ | $16.6$ |
| 16 thành phố | 37 | 16 | $179{,}678{,}881$ | $11{,}772.11\,\text{M}\mu$ | $3{,}267.43\,\text{M}\mu$ | $65.5$ | $18.2$ |

#### Một mã tựa Gray tổng quát.

Chúng ta hãy khép lại mục này bằng cách thảo luận về một điều hoàn toàn khác biệt, nhưng vẫn liên quan đến cây. Hãy xét các biến thể lai sau đây của hai cách tiêu chuẩn để duyệt một rừng khác rỗng:

| Duyệt theo thứ tự trước-sau (Prepostorder) | Duyệt theo thứ tự sau-trước (Postpreorder) |
| :--- | :--- |
| Thăm gốc của cây đầu tiên | Duyệt các cây con của cây đầu tiên,<br>$\quad$ theo thứ tự trước-sau |
| Duyệt các cây con của cây đầu tiên,<br>$\quad$ theo thứ tự sau-trước | Thăm gốc của cây đầu tiên |
| Duyệt các cây còn lại,<br>$\quad$ theo thứ tự trước-sau | Duyệt các cây còn lại,<br>$\quad$ theo thứ tự sau-trước |

Trong trường hợp đầu tiên, mỗi cây của rừng được duyệt theo thứ tự trước-sau (prepostorder), với gốc của nó đi trước; nhưng các cây con của các gốc đó được duyệt theo thứ tự sau-trước (postpreorder), với các gốc đi sau cùng. Biến thể thứ hai tương tự nhưng đổi chỗ 'trước' (pre) và 'sau' (post). Và tổng quát, thứ tự trước-sau thăm các gốc trước tiên trên mọi mức đánh số chẵn của rừng, nhưng thăm chúng sau cùng trên các mức đánh số lẻ. Chẳng hạn, rừng trong $(2)$ trở thành

![Equation (58): Forest in (2) labeled in prepostorder](../../assets/vol4a/eq_7_2_1_6_58.png)

$$\text{[Rừng gồm hai cây có gốc }\textcircled{\scriptsize\texttt{1}}\text{ và }\textcircled{\scriptsize\texttt{3}}\text{ được gán nhãn }1, \dots, 15\text{ theo thứ tự trước-sau]} \tag{58}$$

khi ta gán nhãn các nút của nó theo thứ tự trước-sau.

<!-- [Vol. 4A | Book Page 470 | PDF Page 487] -->
<a id="page-470"></a>

Thứ tự trước-sau và thứ tự sau-trước không chỉ đơn thuần là những điều kỳ lạ thú vị; chúng thực sự hữu ích. Lý do là các nút kế cận nhau, theo một trong hai thứ tự này, luôn nằm gần nhau trong rừng. Chẳng hạn, các nút $k$ và $k + 1$ kề nhau trong $(58)$ với $k = 1, 4, 6, 8, 10, 13$; chúng chỉ cách nhau bởi một nút khi $k = 3, 12, 14$; và chúng cách nhau ba bước khi $k = 2, 5, 7, 9, 11$ (nếu ta tưởng tượng có một siêu nút cha vô hình ở đỉnh của rừng). Suy ngẫm một chút sẽ chứng minh được bằng quy nạp rằng có nhiều nhất hai nút có thể xen vào giữa các nút láng giềng theo thứ tự trước-sau hoặc các nút láng giềng theo thứ tự sau-trước — bởi vì $\operatorname{postpreorder}(F)$ luôn bắt đầu với gốc của cây đầu tiên hoặc con ngoài cùng bên trái của nó, và $\operatorname{prepostorder}(F)$ luôn kết thúc với gốc của cây cuối cùng hoặc con ngoài cùng bên phải của nó.

Giả sử chúng ta muốn sinh tất cả các mẫu tổ hợp thuộc một loại nào đó, và chúng ta muốn thăm chúng theo kiểu giống như mã Gray sao cho các mẫu liên tiếp luôn "gần" nhau. Ta có thể lập, ít nhất là về mặt khái niệm, đồ thị của tất cả các mẫu khả dĩ $p$, với các cạnh $p \relbar q$ cho mọi cặp mẫu gần nhau. Định lý sau đây, của Milan Sekanina [*Spisy Přírodovědecké Fakulty University v Brně*, Số 412 (1960), 137–140], chứng minh rằng một mã Gray khá tốt là luôn khả thi, miễn là ta có thể đi từ bất kỳ mẫu nào sang bất kỳ mẫu nào khác qua một dãy các bước ngắn:

**Định lý S.** *Các đỉnh của bất kỳ đồ thị liên thông nào cũng có thể được liệt kê theo một thứ tự vòng $(v_0, v_1, \dots, v_{n-1})$ sao cho khoảng cách giữa $v_k$ và $v_{(k+1) \bmod n}$ tối đa là $3$, với $0 \le k < n$.*

*Chứng minh.* Tìm một cây khung trong đồ thị, và duyệt nó theo thứ tự trước-sau. $\blacksquare$

Các nhà lý thuyết đồ thị theo truyền thống thường nói rằng lũy thừa bậc $k$ của một đồ thị $G$ là đồ thị $G^k$ có các đỉnh là các đỉnh của $G$, với $u \relbar v$ trong $G^k$ khi và chỉ khi có một đường đi độ dài $k$ hoặc nhỏ hơn từ $u$ đến $v$ trong $G$. Do đó họ có thể phát biểu Định lý S ngắn gọn hơn nhiều, khi $n > 2$: *Lập phương của một đồ thị liên thông là đồ thị Hamilton.*

Duyệt theo thứ tự trước-sau cũng hữu ích khi chúng ta muốn thăm các nút của một cây theo kiểu không vòng lặp (loopless), với một số bước bị chặn giữa các lần dừng:

**Thuật toán Q** (*Phần tử kế tiếp theo thứ tự trước-sau trong một rừng liên kết ba*). Nếu $\mathtt{P}$ trỏ tới một nút trong một rừng được biểu diễn bởi các liên kết $\mathtt{PARENT}$, $\mathtt{CHILD}$, và $\mathtt{SIB}$, tương ứng với nút cha, con ngoài cùng bên trái, và anh em bên phải của mỗi nút, thuật toán này tính nút kế tiếp của $\mathtt{P}$, là $\mathtt{Q}$, theo thứ tự trước-sau. Ta giả sử rằng ta biết mức $\mathtt{L}$ mà tại đó $\mathtt{P}$ xuất hiện trong rừng; giá trị của $\mathtt{L}$ được cập nhật thành mức của $\mathtt{Q}$. Nếu $\mathtt{P}$ tình cờ là nút cuối cùng theo thứ tự trước-sau, thuật toán đặt $\mathtt{Q} \leftarrow \Lambda$ và $\mathtt{L} \leftarrow -1$.
- **Q1.** [Trước hay sau?] Nếu $\mathtt{L}$ chẵn, chuyển sang bước Q4.
- **Q2.** [Tiếp tục thứ tự sau-trước.] Đặt $\mathtt{Q} \leftarrow \mathtt{SIB(P)}$. Chuyển sang Q6 nếu $\mathtt{Q} \ne \Lambda$.
- **Q3.** [Đi lên.] Đặt $\mathtt{P} \leftarrow \mathtt{PARENT(P)}$ và $\mathtt{L} \leftarrow \mathtt{L} - 1$. Chuyển sang Q7.
- **Q4.** [Tiếp tục thứ tự trước-sau.] Nếu $\mathtt{CHILD(P)} = \Lambda$, chuyển sang Q7.
- **Q5.** [Đi xuống.] Đặt $\mathtt{Q} \leftarrow \mathtt{CHILD(P)}$ và $\mathtt{L} \leftarrow \mathtt{L} + 1$.
- **Q6.** [Đi xuống nếu có thể.] Nếu $\mathtt{CHILD(Q)} \ne \Lambda$, đặt $\mathtt{Q} \leftarrow \mathtt{CHILD(Q)}$ và $\mathtt{L} \leftarrow \mathtt{L} + 1$. Kết thúc thuật toán.

<!-- [Vol. 4A | Book Page 471 | PDF Page 488] -->
<a id="page-471"></a>

- **Q7.** [Đi sang phải hoặc đi lên.] Nếu $\mathtt{SIB(P)} \ne \Lambda$, đặt $\mathtt{Q} \leftarrow \mathtt{SIB(P)}$; ngược lại đặt $\mathtt{Q} \leftarrow \mathtt{PARENT(P)}$ và $\mathtt{L} \leftarrow \mathtt{L} - 1$. Kết thúc thuật toán. $\blacksquare$

Lưu ý rằng, giống như trong Thuật toán 2.4C, liên kết $\mathtt{PARENT(P)}$ chỉ được kiểm tra nếu $\mathtt{SIB(P)} = \Lambda$. Một phép duyệt hoàn chỉnh thực chất là một hành trình của sâu (worm walk) xung quanh rừng, giống như $(3)$: Con sâu "nhìn thấy" các nút ở các mức đánh số chẵn khi nó đi qua chúng ở phía bên trái, và nó nhìn thấy các nút ở mức lẻ khi nó đi qua chúng ở phía bên phải.

### BÀI TẬP

**1.** [*15*] Nếu một con sâu bò xung quanh cây nhị phân $(4)$, làm thế nào nó có thể dễ dàng khôi phục lại các dấu ngoặc của $(1)$?

**2.** [*20*] (S. Zaks, 1980.) Hãy sửa đổi Thuật toán P sao cho nó tạo ra các tổ hợp $z_1 z_2 \dots z_n$ của $(8)$ thay vì các xâu dấu ngoặc $a_1 a_2 \dots a_{2n}$.

▶ **3.** [*23*] Chứng minh rằng $(11)$ chuyển đổi $z_1 z_2 \dots z_n$ thành bảng nghịch thế $c_1 c_2 \dots c_n$.

**4.** [*20*] Đúng hay sai: Nếu các xâu $a_1 \dots a_{2n}$ được sinh theo thứ tự từ điển, thì các xâu tương ứng $d_1 \dots d_n$, $z_1 \dots z_n$, $p_1 \dots p_n$, và $c_1 \dots c_n$ cũng vậy.

**5.** [*15*] Các bảng $d_1 \dots d_n$, $z_1 \dots z_n$, $p_1 \dots p_n$, và $c_1 \dots c_n$ nào tương ứng với xâu dấu ngoặc lồng nhau $(1)$?

▶ **6.** [*20*] *Cặp ghép* (matching) nào tương ứng với $(1)$? (Xem cột cuối cùng của Bảng 1.)

**7.** [*16*] (a) Trạng thái của xâu $a_1 a_2 \dots a_{2n}$ khi Thuật toán P kết thúc là gì? (b) Các mảng $l_1 l_2 \dots l_n$ và $r_1 r_2 \dots r_n$ chứa gì khi Thuật toán B kết thúc?

**8.** [*15*] Các bảng $l_1 \dots l_n$, $r_1 \dots r_n$, $e_1 \dots e_n$, và $s_1 \dots s_n$ nào tương ứng với rừng ví dụ $(2)$?

**9.** [*M20*] Chỉ ra rằng các bảng $c_1 \dots c_n$ và $s_1 \dots s_n$ liên hệ với nhau bởi quy luật

$$c_k = [s_1 \ge k - 1] + [s_2 \ge k - 2] + \dots + [s_{k-1} \ge 1].$$

**10.** [*M20*] (*Hành trình của sâu.*) Cho một xâu dấu ngoặc lồng nhau $a_1 a_2 \dots a_{2n}$, gọi $w_j$ là số lượng dấu ngoặc trái vượt trội so với dấu ngoặc phải trong $a_1 a_2 \dots a_j$, với $0 \le j \le 2n$. Chứng minh rằng $w_0 + w_1 + \dots + w_{2n} = 2(c_1 + \dots + c_n) + n$.

**11.** [*11*] Nếu $F$ là một rừng, *liên hợp* (conjugate) $F^R$ của nó thu được bằng phép phản xạ gương từ trái sang phải. Chẳng hạn, mười bốn rừng trong Bảng 1 là

![Exercise 11(a): Fourteen forests in Table 1](../../assets/vol4a/ex_7_2_1_6_11a.png)

và các liên hợp của chúng lần lượt là

![Exercise 11(b): Conjugates of the fourteen forests in Table 1](../../assets/vol4a/ex_7_2_1_6_11b.png)

như trong các rừng thứ tự ngược từ điển (colex) của Bảng 2. Nếu $F$ tương ứng với các dấu ngoặc lồng nhau $a_1 a_2 \dots a_{2n}$, xâu dấu ngoặc nào tương ứng với $F^R$?

**12.** [*15*] Nếu $F$ là một rừng, *chuyển vị* (transpose) $F^T$ của nó là rừng có cây nhị phân thu được bằng cách hoán đổi các liên kết trái và phải trong cây nhị phân biểu diễn $F$. Chẳng hạn, các chuyển vị của mười bốn rừng trong Bảng 1 lần lượt là

![Exercise 12: Transposes of the fourteen forests in Table 1](../../assets/vol4a/ex_7_2_1_6_12.png)

Chuyển vị của rừng $(2)$ là gì?

**13.** [*20*] Tiếp tục bài tập 11 và 12, thứ tự trước và thứ tự sau của một rừng có nhãn $F$ liên hệ như thế nào với thứ tự trước và thứ tự sau của (a) $F^R$? (b) $F^T$?

<!-- [Vol. 4A | Book Page 472 | PDF Page 489] -->
<a id="page-472"></a>

▶ **14.** [*21*] Tìm tất cả các rừng có nhãn $F$ sao cho $F^{RT} = F^{TR}$.

**15.** [*20*] Giả sử $B$ là cây nhị phân thu được từ một rừng $F$ bằng cách liên kết mỗi nút với anh em bên trái và con ngoài cùng bên phải của nó, như trong bài tập 2.3.2–5 và cột cuối cùng của Bảng 2. Gọi $F'$ là rừng tương ứng với $B$ theo cách thông thường, thông qua các liên kết con-trái và anh-em-phải. Chứng minh rằng $F' = F^{RT}$, theo ký hiệu của bài tập 11 và 12.

**16.** [*20*] Nếu $F$ và $G$ là các rừng, gọi $FG$ là rừng thu được bằng cách đặt các cây của $F$ ở bên trái các cây của $G$; đồng thời đặt $F \mid G = (G^T F^T)^T$. Hãy đưa ra một giải thích trực giác cho toán tử $\mid$, và chứng minh rằng nó có tính kết hợp.

**17.** [*M46*] Đặc trưng hóa tất cả các rừng *không nhãn* $F$ sao cho $F^{RT} = F^{TR}$. (Xem bài tập 14.)

**18.** [*30*] Hai rừng được gọi là *cùng họ* (cognate) nếu rừng này có thể thu được từ rừng kia bằng cách lặp lại các phép toán lấy liên hợp và/hoặc chuyển vị. Các ví dụ trong bài tập 11 và 12 chỉ ra rằng tất cả các rừng trên 4 nút đều thuộc về một trong ba lớp cùng họ:

![Exercise 18: Three cognate classes of forests on 4 nodes](../../assets/vol4a/ex_7_2_1_6_18.png)

Hãy nghiên cứu tập hợp tất cả các rừng có 15 nút. Chúng tạo thành bao nhiêu lớp tương đương các rừng cùng họ? Lớp lớn nhất là gì? Lớp nhỏ nhất là gì? Kích thước của lớp chứa $(2)$ là bao nhiêu?

**19.** [*28*] Gọi $F_1, F_2, \dots, F_N$ là dãy các rừng không nhãn tương ứng với các dấu ngoặc lồng nhau được sinh bởi Thuật toán P, và gọi $G_1, G_2, \dots, G_N$ là dãy các rừng không nhãn tương ứng với các cây nhị phân được sinh bởi Thuật toán B. Chứng minh rằng $G_k = F_k^{RTR}$, theo ký hiệu của bài tập 11 và 12. (Rừng $F^{RTR}$ được gọi là *đối ngẫu* (dual) của $F$; nó được ký hiệu bởi $F^D$ trong một số bài tập bên dưới.)

**20.** [*25*] Nhắc lại từ Mục 2.3 rằng *bậc* của một nút trong một cây là số con mà nó có, và một cây nhị phân mở rộng được đặc trưng bởi tính chất là mọi nút đều có bậc bằng 0 hoặc 2. Trong cây nhị phân mở rộng $(4)$, dãy bậc của các nút là $2200222002220220002002202200000$ theo thứ tự trước; xâu gồm các số $0$ và $2$ này giống hệt với dãy các dấu ngoặc trong $(1)$, ngoại trừ việc mỗi dấu '$\mathtt{(}$' đã được thay bằng $2$, mỗi dấu '$\mathtt{)}$' đã được thay bằng $0$, và một số $0$ bổ sung đã được nối thêm vào cuối.
- a) Chứng minh rằng một dãy các số nguyên không âm $b_1 b_2 \dots b_N$ là dãy bậc theo thứ tự trước của một rừng khi và chỉ khi nó thỏa mãn tính chất sau đây với $1 \le k \le N$:

$$b_1 + b_2 + \dots + b_k + f > k \qquad \text{khi và chỉ khi} \qquad k < N.$$

  Ở đây $f = N - b_1 - b_2 - \dots - b_N$ là số cây trong rừng.
- b) Nhắc lại từ bài tập 2.3.4.5–6 rằng một *cây tam phân mở rộng* được đặc trưng bởi tính chất là mọi nút đều có bậc bằng 0 hoặc 3; một cây tam phân mở rộng với $n$ nút trong có $2n + 1$ nút ngoài, do đó có tổng cộng $N = 3n + 1$ nút. Hãy thiết kế một thuật toán để sinh tất cả các cây tam phân có $n$ nút trong, bằng cách sinh các dãy liên kết $b_1 b_2 \dots b_N$ theo thứ tự từ điển.

▶ **21.** [*26*] (S. Zaks và D. Richards, 1979.) Tiếp tục bài tập 20, hãy giải thích cách sinh các dãy bậc theo thứ tự trước của tất cả các rừng có $N = n_0 + \dots + n_t$ nút, với đúng $n_j$ nút bậc $j$. *Ví dụ:* Khi $n_0 = 4$, $n_1 = n_2 = n_3 = 1$, và $t = 3$, các dãy hợp lệ $b_1 b_2 b_3 b_4 b_5 b_6 b_7$ là

$$\begin{aligned}
&1203000, 1230000, 1300200, 1302000, 1320000, 2013000, 2030010, 2030100, 2031000, 2103000, \\
&2130000, 2300010, 2300100, 2301000, 2310000, 3001200, 3002010, 3002100, 3010200, 3012000, \\
&3020010, 3020100, 3021000, 3100200, 3102000, 3120000, 3200010, 3200100, 3201000, 3210000.
\end{aligned}$$

<!-- [Vol. 4A | Book Page 473 | PDF Page 490] -->
<a id="page-473"></a>

▶ **22.** [*30*] (J. Korsh, 2004.) Như một giải pháp thay thế cho Thuật toán B, hãy chỉ ra rằng các cây nhị phân cũng có thể được sinh trực tiếp và hiệu quả ở dạng liên kết nếu ta tạo ra chúng theo thứ tự *ngược từ điển* (colex) của các số $d_1 \dots d_{n-1}$ được định nghĩa trong $(9)$. (Các giá trị thực sự của $d_1 \dots d_{n-1}$ không nên được tính toán một cách tường minh; nhưng các liên kết $l_1 \dots l_n$ và $r_1 \dots r_n$ cần được thao tác sao cho ta thu được các cây nhị phân tương ứng lần lượt với $d_1 d_2 \dots d_{n-1} = 000\dots 0$, $100\dots 0$, $010\dots 0$, $110\dots 0$, $020\dots 0$, $001\dots 0, \dots, 000\dots(n-1)$.)

▶ **23.** [*25*] (a) Xâu cuối cùng được thăm bởi Thuật toán N là gì? (b) Cây nhị phân hoặc rừng cuối cùng được thăm bởi Thuật toán L là gì? *Gợi ý:* Xem bài tập 40 bên dưới.

**24.** [*22*] Sử dụng ký hiệu của Bảng 3, các dãy $l_0 l_1 \dots l_{15}$, $r_1 \dots r_{15}$, $k_1 \dots k_{15}$, $q_1 \dots q_{15}$, và $u_1 \dots u_{15}$ nào tương ứng với cây nhị phân $(4)$ và rừng $(2)$?

▶ **25.** [*30*] (*Tỉa cành và ghép cành.*) Biểu diễn các cây nhị phân như trong Thuật toán B, hãy thiết kế một thuật toán thăm tất cả các bảng liên kết $l_1 \dots l_n$ và $r_1 \dots r_n$ theo cách sao cho, giữa các lần thăm, có đúng một liên kết thay đổi từ $j$ thành $0$ và một liên kết khác từ $0$ thành $j$, với một chỉ số $j$ nào đó. (Nói cách khác, mỗi bước loại bỏ một cây con $j$ nào đó khỏi cây nhị phân và đặt nó vào một nơi khác, bảo toàn thứ tự trước.)

**26.** [*M31*] (*Dàn Kreweras.*) Cho $F$ và $F'$ là các rừng $n$ nút với các nút của chúng được đánh số từ $1$ đến $n$ theo thứ tự trước. Ta viết $F \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} F'$ ("$F$ hợp nhất $F'$") nếu $j$ và $k$ là anh em trong $F$ bất cứ khi nào chúng là anh em trong $F'$, với $1 \le j < k \le n$. Hình 60 minh họa thứ tự bộ phận này trong trường hợp $n = 4$; mỗi rừng được mã hóa bởi dãy $c_1 \dots c_n$ của $(10)$ và $(11)$, xác định độ sâu của mỗi nút. (Với cách mã hóa này, $j$ và $k$ là anh em khi và chỉ khi $c_j = c_k \le c_{j+1}, \dots, c_{k-1}$.)

![Fig. 60. The Kreweras lattice of order 4. Each forest is represented by its sequence of node depths c_1 c_2 c_3 c_4 in preorder. (See exercises 26–28.)](../../assets/vol4a/fig_7_2_1_6_60.png)

- a) Cho $\Pi$ là một phân hoạch của $\{1, \dots, n\}$. Chỉ ra rằng tồn tại một rừng $F$, với các nút được gán nhãn $(1, \dots, n)$ theo thứ tự trước và với

$$j \equiv k \text{ (modulo }\Pi\text{)} \iff j \text{ là anh em của } k \text{ trong } F,$$

  khi và chỉ khi $\Pi$ thỏa mãn tính chất *không giao nhau* (noncrossing)

$$i < j < k < l \text{ và } i \equiv k \text{ và } j \equiv l \text{ (modulo }\Pi\text{)} \quad\text{suy ra}\quad i \equiv j \equiv k \equiv l \text{ (modulo }\Pi\text{)}.$$

- b) Cho hai rừng $n$ nút bất kỳ $F$ và $F'$, hãy giải thích cách tính cận trên đúng nhỏ nhất $F \mathbin{\underline{\vee}} F'$ của chúng, tức là phần tử sao cho $F \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} G$ và $F' \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} G$ khi và chỉ khi $F \mathbin{\underline{\vee}} F' \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} G$.
- c) Khi nào thì $F'$ phủ (cover) $F$ đối với quan hệ $\mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}}$? (Xem bài tập 7.2.1.4–55.)
- d) Chỉ ra rằng nếu $F'$ phủ $F$, nó có ít hơn $F$ đúng một lá.
- e) Có bao nhiêu rừng phủ $F$, khi nút $k$ có $e_k$ con với $1 \le k \le n$?
- f) Sử dụng định nghĩa về tính đối ngẫu trong bài tập 19, đối ngẫu của rừng $(2)$ là gì?

<!-- [Vol. 4A | Book Page 474 | PDF Page 491] -->
<a id="page-474"></a>

- g) Chứng minh rằng $F \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} F'$ xảy ra khi và chỉ khi $F'^D \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} F^D$. (Nhờ tính chất này, các phần tử đối ngẫu đã được đặt đối xứng qua tâm của Hình 60.)
- h) Cho hai rừng $n$ nút bất kỳ $F$ và $F'$, hãy giải thích cách tính cận dưới đúng lớn nhất $F \mathbin{\overline{\wedge}} F'$ của chúng; nghĩa là, $G \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} F$ và $G \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} F'$ khi và chỉ khi $G \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} F \mathbin{\overline{\wedge}} F'$.
- i) Dàn này có thỏa mãn luật nửa môđun (semimodular law) tương tự như bài tập 7.2.1.5–12(f) hay không?

▶ **27.** [*M33*] (*Dàn Tamari.*) Tiếp tục bài tập 26, ta hãy viết $F \dashv F'$ nếu nút thứ $j$ theo thứ tự trước có số hậu duệ trong $F'$ ít nhất bằng số hậu duệ của nó trong $F$, với mọi $j$. Nói cách khác, nếu $F$ và $F'$ được đặc trưng bởi các dãy phạm vi $s_1 \dots s_n$ và $s'_1 \dots s'_n$ của chúng như trong Bảng 2, ta có $F \dashv F'$ khi và chỉ khi $s_j \le s'_j$ với $1 \le j \le n$. (Xem Hình 61.)

![Fig. 61. The Tamari lattice of order 4. Each forest is represented by its sequences of (a) node depths and (b) descendant counts, in preorder. (See exercises 26–28.)](../../assets/vol4a/fig_7_2_1_6_61.png)

- a) Chỉ ra rằng các tọa độ phạm vi $\min(s_1, s'_1)\min(s_2, s'_2)\dots\min(s_n, s'_n)$ xác định một rừng là cận dưới đúng lớn nhất của $F$ và $F'$. (Ta ký hiệu nó bởi $F \perp F'$.) *Gợi ý:* Chứng minh rằng $s_1 \dots s_n$ tương ứng với một rừng khi và chỉ khi $0 \le k \le s_j$ suy ra $s_{j+k} + k \le s_j$, với $0 \le j \le n$, nếu ta định nghĩa $s_0 = n$.
- b) Khi nào thì $F'$ phủ $F$ trong thứ tự bộ phận này?
- c) Chứng minh rằng $F \dashv F'$ khi và chỉ khi $F'^D \dashv F^D$. (So sánh với bài tập 26(g).)
- d) Giải thích cách tính cận trên đúng nhỏ nhất, $F \top F'$, khi biết $F$ và $F'$.
- e) Chứng minh rằng $F \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} F'$ trong dàn Kreweras suy ra $F \dashv F'$ trong dàn Tamari.
- f) Đúng hay sai: $F \mathbin{\overline{\wedge}} F' \dashv F \perp F'$.
- g) Đúng hay sai: $F \mathbin{\underline{\vee}} F' \mathrel{\raisebox{0.1ex}{$\scriptstyle|\!\prec$}} F \top F'$.
- h) Các đường đi dài nhất và ngắn nhất từ đỉnh của dàn Tamari xuống đáy, khi mỗi rừng của đường đi phủ phần tử kế tiếp của nó, là gì? (Các đường đi như vậy được gọi là các *xích cực đại* (maximal chains) trong dàn; so sánh với bài tập 7.2.1.4–55(h).)

**28.** [*M26*] (*Dàn Stanley.*) Tiếp tục bài tập 26 và 27, ta hãy định nghĩa thêm một thứ tự bộ phận nữa trên các rừng $n$ nút, bằng cách nói rằng $F \subseteq F'$ bất cứ khi nào các tọa độ độ sâu $c_1 \dots c_n$ và $c'_1 \dots c'_n$ thỏa mãn $c_j \le c'_j$ với $1 \le j \le n$. (Xem Hình 62.)
- a) Chứng minh rằng thứ tự bộ phận này là một dàn, bằng cách giải thích cách tính cận dưới đúng lớn nhất $F \cap F'$ và cận trên đúng nhỏ nhất $F \cup F'$ của hai rừng bất kỳ đã cho.
- b) Chỉ ra rằng dàn của Stanley thỏa mãn luật phân phối

$$F \cap (G \cup H) = (F \cap G) \cup (F \cap H), \qquad F \cup (G \cap H) = (F \cup G) \cap (F \cup H).$$

<!-- [Vol. 4A | Book Page 475 | PDF Page 492] -->
<a id="page-475"></a>

![Fig. 62. The Stanley lattice of order 4. Each forest is represented by its sequence of node depths in preorder. (See exercises 26–28.)](../../assets/vol4a/fig_7_2_1_6_62.png)

- c) Khi nào thì $F'$ phủ $F$ trong dàn này?
- d) Đúng hay sai: $F \subseteq G$ khi và chỉ khi $F^R \subseteq G^R$.
- e) Chứng minh rằng $F \subseteq F'$ trong dàn Stanley bất cứ khi nào $F \dashv F'$ trong dàn Tamari.

**29.** [*HM31*] Đồ thị phủ của một dàn Tamari đôi khi được gọi là một "khối đa diện kết hợp" (associahedron), vì mối liên hệ của nó với luật kết hợp $(14)$, được chứng minh trong bài tập 27(b). Khối đa diện kết hợp bậc 4, được mô tả trong Hình 61, trông giống như có ba mặt hình vuông và sáu mặt là các ngũ giác đều. (So sánh với Hình 43 trong bài tập 7.2.1.2–60, biểu diễn "khối đa diện hoán vị" (permutahedron) bậc 4, một khối đa diện Archimedes nổi tiếng.) Tại sao Hình 61 không xuất hiện trong các danh sách cổ điển về các khối đa diện đều (uniform polyhedra)?

**30.** [*M26*] *Dấu chân* (footprint) của một rừng là xâu bit $f_1 \dots f_n$ được định nghĩa bởi

$$f_j = [\text{nút } j \text{ theo thứ tự trước không phải là một lá}].$$

- a) Nếu $F$ có dấu chân $f_1 \dots f_n$, dấu chân của $F^D$ là gì? (Xem bài tập 27.)
- b) Có bao nhiêu rừng có dấu chân $10101101111110000101010001011000$?
- c) Chứng minh rằng $f_j = [d_j = 0]$, với $1 \le j < n$, theo ký hiệu của $(6)$.
- d) Hai phần tử của một dàn được gọi là *bù nhau* (complementary) nếu cận dưới đúng lớn nhất của chúng là phần tử đáy trong khi cận trên đúng nhỏ nhất của chúng là phần tử đỉnh. Chỉ ra rằng $F$ và $F'$ là bù nhau trong dàn Tamari khi và chỉ khi các dấu chân của chúng bù nhau, theo nghĩa là $f'_1 \dots f'_{n-1} = \bar{f}_1 \dots \bar{f}_{n-1}$.

▶ **31.** [*M28*] Một cây nhị phân có $n$ nút trong được gọi là *suy biến* (degenerate) nếu nó có chiều cao $n - 1$.
- a) Có bao nhiêu cây nhị phân $n$ nút là suy biến?
- b) Chúng ta đã thấy trong các Bảng 1, 2, và 3 rằng các cây nhị phân và các rừng có thể được mã hóa bởi nhiều bộ $n$ số khác nhau. Đối với mỗi cách mã hóa $c_1 \dots c_n$, $d_1 \dots d_n$, $e_1 \dots e_n$, $k_1 \dots k_n$, $p_1 \dots p_n$, $s_1 \dots s_n$, $u_1 \dots u_n$, và $z_1 \dots z_n$, hãy giải thích cách nhận biết ngay lập tức xem cây nhị phân tương ứng có suy biến hay không.
- c) Đúng hay sai: Nếu $F$ suy biến, thì $F^D$ cũng vậy.
- d) Chứng minh rằng nếu $F$ và $F'$ suy biến, thì $F \mathbin{\overline{\wedge}} F' = F \perp F'$ và $F \mathbin{\underline{\vee}} F' = F \top F'$ cũng vậy.

▶ **32.** [*M30*] Chứng minh rằng nếu $F \dashv F'$, tồn tại một rừng $F''$ sao cho với mọi $G$ ta có

$$F' \perp G = F \quad\text{khi và chỉ khi}\quad F \dashv G \dashv F''.$$

Hệ quả là các *luật nửa phân phối* (semidistributive laws) nghiệm đúng trong dàn Tamari:

$$\begin{aligned}
F \perp G &= F \perp H \quad\text{suy ra}\quad F \perp (G \top H) = F \perp G; \\
F \top G &= F \top H \quad\text{suy ra}\quad F \top (G \perp H) = F \top G.
\end{aligned}$$

<!-- [Vol. 4A | Book Page 476 | PDF Page 493] -->
<a id="page-476"></a>

▶ **33.** [*M27*] (*Biểu diễn hoán vị của cây.*) Gọi $\sigma$ là chu trình $(1\ 2\ \dots\ n)$.
- a) Cho bất kỳ cây nhị phân nào có các nút được đánh số từ $1$ đến $n$ theo thứ tự đối xứng, hãy chứng minh rằng có duy nhất một hoán vị $\lambda$ của $\{1, \dots, n\}$ sao cho, với $1 \le k \le n$,

$$\mathtt{LLINK}[k] = \begin{cases}
k\lambda, & \text{nếu } k\lambda < k; \\
0, & \text{ngược lại};
\end{cases} \qquad \mathtt{RLINK}[k] = \begin{cases}
k\sigma\lambda, & \text{nếu } k\sigma\lambda > k; \\
0, & \text{ngược lại}.
\end{cases}$$

  Như vậy $\lambda$ đóng gói gọn gàng $2n$ trường liên kết vào một mảng duy nhất gồm $n$ phần tử.
- b) Chỉ ra rằng hoán vị $\lambda$ này đặc biệt dễ mô tả ở dạng chu trình khi cây nhị phân là biểu diễn anh-em-trái/con-phải của một rừng $F$. Dạng chu trình của $\lambda(F)$ khi $F$ là rừng trong $(2)$ là gì?
- c) Tìm một mối quan hệ đơn giản giữa $\lambda(F)$ và hoán vị đối ngẫu $\lambda(F^D)$.
- d) Chứng minh rằng, trong bài tập 26, $F'$ phủ $F$ khi và chỉ khi $\lambda(F') = (j\ k)\,\lambda(F)$, trong đó $j$ và $k$ là hai anh em trong $F$.
- e) Hệ quả là số lượng các xích cực đại trong dàn Kreweras bậc $n$ bằng số cách phân tích một chu trình độ dài $n$ thành tích của $n - 1$ phép chuyển vị (transposition). Hãy tính số lượng này. *Gợi ý:* Xem Phương trình 1.2.6–(16).

**34.** [*M25*] (R. P. Stanley.) Chỉ ra rằng số lượng xích cực đại trong dàn Stanley bậc $n$ là $(n(n - 1)/2)! / (1^{n-1} 3^{n-2} \dots (2n - 5)^2 (2n - 3)^1)$.

**35.** [*HM37*] (D. B. Tyler và D. R. Hickerson.) Giải thích tại sao các mẫu số của công thức tiệm cận $(16)$ đều là các lũy thừa của 2.

▶ **36.** [*M25*] Phân tích thuật toán sinh cây tam phân của bài tập 20(b). *Gợi ý:* Có $(2n + 1)^{-1}\binom{3n}{n}$ cây tam phân với $n$ nút trong, theo bài tập 2.3.4.4–11.

▶ **37.** [*M40*] Phân tích thuật toán Zaks–Richards để sinh tất cả các cây có một phân phối bậc $n_0, n_1, n_2, \dots, n_t$ cho trước (bài tập 21). *Gợi ý:* Xem bài tập 2.3.4.4–32.

**38.** [*M22*] Tổng số lần tham chiếu bộ nhớ được thực hiện bởi Thuật toán L, như một hàm của $n$, là bao nhiêu?

**39.** [*22*] Chứng minh công thức $(23)$ bằng cách chỉ ra rằng các phần tử của $A_{pq}$ trong $(5)$ tương ứng với các bảng Young có hai hàng.

**40.** [*M22*] (a) Chứng minh rằng $C_{pq}$ lẻ khi và chỉ khi $p \mathbin{\&} (q + 1) = 0$, theo nghĩa là biểu diễn nhị phân của $p$ và $q + 1$ không có bit 1 nào chung. (b) Do đó $C_n$ lẻ khi và chỉ khi $n + 1$ là một lũy thừa của 2.

**41.** [*M21*] Chỉ ra rằng các số bỏ phiếu (ballot numbers) có một hàm sinh đơn giản $\sum C_{pq} w^p z^q$.

▶ **42.** [*M22*] Có bao nhiêu rừng không nhãn với $n$ nút là (a) tự liên hợp (self-conjugate)? (b) tự chuyển vị (self-transpose)? (c) tự đối ngẫu (self-dual)? (Xem các bài tập 11, 12, 19, và 26.)

**43.** [*M21*] Biểu diễn $C_{pq}$ theo các số Catalan $\langle C_0, C_1, C_2, \dots \rangle$, hướng tới một công thức đơn giản khi $q - p$ nhỏ. (Chẳng hạn, $C_{(q-2)q} = C_q - C_{q-1}$.)

▶ **44.** [*M27*] Chứng minh rằng Thuật toán B chỉ thực hiện $8\frac{2}{3} + O(n^{-1})$ lần tham chiếu bộ nhớ cho mỗi cây nhị phân được thăm.

**45.** [*M26*] Phân tích số lần tham chiếu bộ nhớ được thực hiện bởi thuật toán trong bài tập 22. Nó so sánh như thế nào với Thuật toán B?

**46.** [*M30*] (*Các số Catalan tổng quát.*) Tổng quát hóa $(21)$ bằng cách định nghĩa

$$C_{pq}(x) = C_{p(q-1)}(x) + x^{q-p} C_{(p-1)q}(x), \quad \text{nếu } 0 \le p \le q \ne 0; \qquad C_{00}(x) = 1;$$

và $C_{pq}(x) = 0$ nếu $p < 0$ hoặc $p > q$; do đó $C_{pq} = C_{pq}(1)$. Đồng thời đặt $C_n(x) = C_{nn}(x)$, sao cho

$$\langle C_0(x), C_1(x), \dots \rangle = \langle 1, 1, 1 + x, 1 + 2x + x^2 + x^3, 1 + 3x + 3x^2 + 3x^3 + 2x^4 + x^5 + x^6, \dots \rangle.$$

<!-- [Vol. 4A | Book Page 477 | PDF Page 494] -->
<a id="page-477"></a>

- a) Chỉ ra rằng $[x^k]\,C_{pq}(x)$ là số đường đi từ $\textcircled{\scriptsize$pq$}$ đến $\textcircled{\scriptsize 00}$ trong $(28)$ có diện tích $k$, trong đó "diện tích" của một đường đi là số ô hình chữ nhật nằm phía trên nó. (Như vậy một đường đi hình chữ L có diện tích lớn nhất có thể, là $p(q - p) + \binom{p}{2}$.)
- b) Chứng minh rằng $C_n(x) = \sum_F x^{c_1 + \dots + c_n} = \sum_F x^{\text{độ dài đường đi trong}(F)}$, lấy tổng trên tất cả các rừng $n$ nút $F$.
- c) Nếu $C(x, z) = \sum_{n=0}^\infty C_n(x) z^n$, chỉ ra rằng $C(x, z) = 1 + zC(x, z)C(x, xz)$.
- d) Hơn nữa, $C(x, z)C(x, xz)\dots C(x, x^r z) = \sum_{p=0}^\infty C_{p(p+r)}(x) z^p$.

**47.** [*M27*] Tiếp tục bài tập trước, hãy tổng quát hóa đồng nhất thức $(27)$.

**48.** [*M28*] (F. Ruskey và A. Proskurowski.) Tính $C_{pq}(x)$ khi $x = -1$, và sử dụng kết quả này để chỉ ra rằng không thể có một mã Gray "hoàn hảo" cho các dấu ngoặc lồng nhau khi $n \ge 5$ là số lẻ.

**49.** [*17*] Xâu thứ một triệu theo thứ tự từ điển của 15 cặp dấu ngoặc lồng nhau là gì?

**50.** [*20*] Thiết kế nghịch đảo của Thuật toán U: Cho một xâu $a_1 \dots a_{2n}$ gồm các dấu ngoặc lồng nhau, hãy xác định hạng $N - 1$ của nó theo thứ tự từ điển. Hạng của $(1)$ là bao nhiêu?

**51.** [*M22*] Gọi $\bar{z}_1 \bar{z}_2 \dots \bar{z}_n$ là phần bù của $z_1 z_2 \dots z_n$ đối với $2n$; nói cách khác, $\bar{z}_j = 2n - z_j$, trong đó $z_j$ được định nghĩa trong $(8)$. Chỉ ra rằng nếu $\bar{z}_1 \bar{z}_2 \dots \bar{z}_n$ là tổ hợp chập $n$ thứ $(N + 1)$ của $\{0, 1, \dots, 2n - 1\}$ được sinh bởi Thuật toán 7.2.1.3L, thì $z_1 z_2 \dots z_n$ là tổ hợp chập $n$ thứ $(N - \kappa_n N + 1)$ của $\{1, 2, \dots, 2n\}$ được sinh bởi thuật toán của bài tập 2. (Ở đây $\kappa_n$ ký hiệu hàm Kruskal thứ $n$, được định nghĩa trong 7.2.1.3–(60).)

**52.** [*M23*] Tìm kỳ vọng và phương sai của đại lượng $d_n$ trong Bảng 1, khi các dấu ngoặc lồng nhau $a_1 \dots a_{2n}$ được chọn ngẫu nhiên.

**53.** [*M28*] Gọi $X$ là khoảng cách từ gốc của một cây nhị phân mở rộng đến nút ngoài nằm ngoài cùng bên trái. (a) Giá trị kỳ vọng của $X$ là bao nhiêu, khi tất cả các cây nhị phân có $n$ nút đều đồng khả năng? (b) Giá trị kỳ vọng của $X$ trong một *cây tìm kiếm nhị phân* ngẫu nhiên, được xây dựng bởi Thuật toán 6.2.2T từ một hoán vị ngẫu nhiên $K_1 \dots K_n$, là bao nhiêu? (c) Giá trị kỳ vọng của $X$ trong một cây nhị phân *suy biến* ngẫu nhiên, theo nghĩa của bài tập 31, là bao nhiêu? (d) Giá trị kỳ vọng của $2^X$ trong cả ba trường hợp là bao nhiêu?

**54.** [*HM29*] Kỳ vọng và phương sai của $c_1 + \dots + c_n$ là bao nhiêu? (Xem bài tập 46.)

**55.** [*HM33*] Tính $C'_{pq}(1)$, tổng diện tích của tất cả các đường đi trong bài tập 46(a).

**56.** [*M23*] (Renzo Sprugnoli, 1990.) Chứng minh công thức lấy tổng

$$\sum_{k=0}^{m-1} C_k C_{n-1-k} = \frac{1}{2}C_n + \frac{2m - n}{2n(n + 1)}\binom{2m}{m}\binom{2n - 2m}{n - m}, \qquad \text{với } 0 \le m \le n.$$

**57.** [*M28*] Biểu diễn các tổng $S_p(a, b) = \sum_{k \ge 0} \binom{2a}{a-k}\binom{2b}{b-k} k^p$ dưới dạng đóng với $p = 0$, $1$, $2$, $3$, và sử dụng các công thức này để chứng minh $(30)$.

**58.** [*HM34*] Gọi $t_{lmn}$ là số cây nhị phân $n$ nút trong đó nút ngoài $m$ xuất hiện ở mức $l$ khi các nút ngoài được đánh số từ $0$ đến $n$ theo thứ tự đối xứng. Đồng thời đặt $t_{mn} = \sum_{l=1}^n l t_{lmn}$, sao cho $t_{mn}/C_n$ là mức trung bình của nút ngoài $m$; và gọi $t(w, z)$ là siêu hàm sinh

$$\sum_{m,n} t_{mn} w^m z^n = (1 + w)z + (3 + 4w + 3w^2)z^2 + (9 + 13w + 13w^2 + 9w^3)z^3 + \dots\,.$$

Chứng minh rằng $t(w, z) = (C(z) - wC(wz))/(1 - w) - 1 + zC(z)t(w, z) + wzC(wz)t(w, z)$, và suy ra một công thức đơn giản cho các số $t_{mn}$.

<!-- [Vol. 4A | Book Page 478 | PDF Page 495] -->
<a id="page-478"></a>

**59.** [*HM29*] Tương tự, gọi $T_{lmn}$ đếm tất cả các cây nhị phân $n$ nút trong đó nút *trong* $m$ xuất hiện ở mức $l$. Tìm một công thức đơn giản cho $T_{mn} = \sum_{l=1}^n l T_{lmn}$.

▶ **60.** [*M26*] (*Các xâu cân bằng.*) Một xâu $\alpha$ gồm các dấu ngoặc lồng nhau là *nguyên tử* (atomic) nếu nó có dạng $\mathtt{(}\alpha'\mathtt{)}$ trong đó $\alpha'$ là lồng nhau; mọi xâu lồng nhau đều có thể được biểu diễn duy nhất dưới dạng tích của các nguyên tử $\alpha_1 \dots \alpha_r$. Một xâu có số lượng dấu ngoặc trái và dấu ngoặc phải bằng nhau được gọi là *cân bằng* (balanced); mọi xâu cân bằng đều có thể được biểu diễn duy nhất dưới dạng $\beta_1 \dots \beta_r$ trong đó mỗi $\beta_j$ hoặc là một nguyên tử hoặc là một *đối nguyên tử* (co-atom — đảo ngược của một nguyên tử). *Độ khiếm khuyết* (defect) của một xâu cân bằng bằng một nửa tổng độ dài của các đối nguyên tử của nó. Chẳng hạn, xâu cân bằng

$$\mathtt{\underbrace{((\,)\,)}_{\alpha_1}\,\underbrace{)\,((\,)\,)\,(\,}_{\alpha_2^R}\,\underbrace{)\,)\,(\,(}_{\alpha_3^R}\,\underbrace{)\,(\,((\,)\,)}_{\alpha_4^R}\,\underbrace{)\,((\,)\,)}_{\alpha_5^R}\,\underbrace{(\,)\,}_{\alpha_6}\,\underbrace{)\,(\,}_{\alpha_7^R}\,\underbrace{(\,)\,}_{\alpha_8}}$$

có dạng phân tích $\beta_1 \beta_2 \beta_3 \beta_4 \beta_5 \beta_6 \beta_7 \beta_8 = \alpha_1 \alpha_2^R \alpha_3 \alpha_4^R \alpha_5^R \alpha_6 \alpha_7^R \alpha_8$, với bốn nguyên tử và bốn đối nguyên tử; độ khiếm khuyết của nó là $|\alpha_2 \alpha_4 \alpha_5 \alpha_7|/2 = 9$.
- a) Chứng minh rằng độ khiếm khuyết của một xâu cân bằng là số lượng các chỉ số $k$ mà tại đó dấu ngoặc phải thứ $k$ *đứng trước* dấu ngoặc trái thứ $k$.
- b) Nếu $\beta_1 \dots \beta_r$ cân bằng, ta có thể ánh xạ nó thành một xâu lồng nhau bằng cách đơn giản là đảo ngược các đối nguyên tử của nó. Nhưng ánh xạ sau đây thú vị hơn, bởi vì nó tạo ra các xâu lồng nhau không chệch (ngẫu nhiên đều) từ các xâu cân bằng không chệch: Giả sử có $s$ đối nguyên tử $\beta_{i_1} = \alpha_{i_1}^R, \dots, \beta_{i_s} = \alpha_{i_s}^R$. Hãy thay thế mỗi đối nguyên tử bằng $\mathtt{(}$; sau đó nối thêm vào cuối xâu $\mathtt{)}\alpha'_{i_s}\dots\mathtt{)}\alpha'_{i_1}$, trong đó $\alpha_j = \mathtt{(}\alpha'_j\mathtt{)}$. Chẳng hạn, xâu ở trên được ánh xạ thành $\alpha_1\mathtt{(}\alpha_3\mathtt{((}\alpha_6\mathtt{(}\alpha_8\mathtt{)}\alpha'_7\mathtt{)}\alpha'_5\mathtt{)}\alpha'_4\mathtt{)}\alpha'_2$, tình cờ lại bằng đúng xâu $(1)$ được minh họa ở đầu mục này.
  Hãy thiết kế một thuật toán áp dụng ánh xạ này cho một xâu cân bằng $b_1 \dots b_{2n}$ đã cho.
- c) Đồng thời hãy thiết kế một thuật toán cho ánh xạ ngược: Cho một xâu lồng nhau $\alpha = a_1 \dots a_{2n}$ và một số nguyên $l$ với $0 \le l \le n$, hãy tính một xâu cân bằng $\beta = b_1 \dots b_{2n}$ có độ khiếm khuyết $l$ sao cho $\beta \mapsto \alpha$. Xâu cân bằng có độ khiếm khuyết 11 nào ánh xạ thành $(1)$?

▶ **61.** [*M26*] (*Bổ đề chu trình của Raney.*) Cho $b_1 b_2 \dots b_N$ là một xâu các số nguyên không âm sao cho $f = N - b_1 - b_2 - \dots - b_N > 0$.
- a) Chứng minh rằng có đúng $f$ trong số các phép dịch vòng $b_{j+1} \dots b_N b_1 \dots b_j$ với $1 \le j \le N$ thỏa mãn tính chất dãy bậc theo thứ tự trước trong bài tập 20.
- b) Thiết kế một thuật toán hiệu quả để xác định tất cả các chỉ số $j$ như vậy, khi biết $b_1 b_2 \dots b_N$.
- c) Giải thích cách sinh một rừng ngẫu nhiên có $N = n_0 + \dots + n_t$ nút, với đúng $n_j$ nút bậc $j$. (Chẳng hạn, ta thu được các cây $t$-phân $n$ nút ngẫu nhiên như một trường hợp đặc biệt của thủ tục tổng quát này khi $N = tn + 1$, $n_0 = (t - 1)n + 1$, $n_1 = \dots = n_{t-1} = 0$, và $n_t = n$.)

**62.** [*22*] Một cây nhị phân cũng có thể được biểu diễn bởi các xâu bit $(l_1 \dots l_n, r_1 \dots r_n)$, trong đó $l_j$ và $r_j$ cho biết các cây con trái và phải của nút $j$ theo thứ tự trước có khác rỗng hay không. (Xem Định lý 2.3.1A.) Chứng minh rằng nếu $l_1 \dots l_n$ và $r_1 \dots r_n$ là các xâu bit tùy ý với $l_1 + \dots + l_n + r_1 + \dots + r_n = n - 1$, thì có đúng một phép dịch vòng $(l_{j+1} \dots l_n l_1 \dots l_j$, $r_{j+1} \dots r_n r_1 \dots r_j)$ mang lại một biểu diễn cây nhị phân hợp lệ, và hãy giải thích cách tìm nó.

**63.** [*16*] Nếu hai vòng lặp đầu tiên của thuật toán Rémy đã tạo ra

![Exercise 63: Decorated binary tree with leaves 1, 2, 0](../../assets/vol4a/ex_7_2_1_6_63.png)

thì những cây nhị phân trang trí nào có thể xuất hiện sau vòng lặp tiếp theo?

**64.** [*20*] Dãy các giá trị $X$ nào trong Thuật toán R tương ứng với các cây trang trí của $(34)$, và các giá trị cuối cùng của $L_0 L_1 \dots L_{12}$ là gì?

**65.** [*38*] Tổng quát hóa thuật toán của Rémy (Thuật toán R) cho các cây $t$-phân.

<!-- [Vol. 4A | Book Page 479 | PDF Page 496] -->
<a id="page-479"></a>

**66.** [*21*] Một *cây Schröder* là một cây nhị phân trong đó mọi liên kết phải khác rỗng đều được tô màu trắng hoặc đen. Số lượng $S_n$ các cây Schröder $n$ nút là

$$\begin{array}{c@{\ \,}c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c@{\ \ }c}
n = & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 \\
S_n = & 1 & 1 & 3 & 11 & 45 & 197 & 903 & 4279 & 20793 & 103049 & 518859 & 2646723 & 13648869
\end{array}$$

với $n$ nhỏ. Chẳng hạn, $S_3 = 11$ bởi vì các khả năng là

![Exercise 66: The 11 Schröder trees with 3 internal nodes](../../assets/vol4a/ex_7_2_1_6_66.png)

(Các liên kết trắng là "rỗng ruột"; các nút ngoài cũng đã được gắn vào.)
- a) Tìm một tương ứng đơn giản giữa các cây Schröder có $n$ nút trong và các cây thông thường có $n + 1$ lá và không có nút nào bậc một.
- b) Hãy nghĩ ra một mã Gray cho các cây Schröder.

**67.** [*M22*] Hàm sinh $S(z) = \sum_n S_n z^n$ cho các số Schröder là gì?

**68.** [*10*] Mẫu cây thông Giáng sinh bậc 0 là gì?

**69.** [*20*] Các mẫu cây thông Giáng sinh bậc 6 và 7 có thể nhìn thấy được trong Bảng 4 hay không, có thể dưới dạng ngụy trang đôi chút?

▶ **70.** [*20*] Tìm một quy tắc đơn giản định nghĩa, cho mỗi xâu bit $\sigma$, một xâu bit khác $\sigma'$ gọi là *bạn đời* (mate) của nó, với các tính chất sau: (i) $\sigma'' = \sigma$; (ii) $|\sigma'| = |\sigma|$; (iii) hoặc $\sigma \subseteq \sigma'$ hoặc $\sigma' \subseteq \sigma$; (iv) $\nu(\sigma) + \nu(\sigma') = |\sigma|$.

**71.** [*M21*] Gọi $M_{tn}$ là kích thước của tập hợp lớn nhất có thể $S$ gồm các xâu $n$ bit có tính chất là, nếu $\sigma$ và $\tau$ là các phần tử của $S$ với $\sigma \subseteq \tau$, thì $\nu(\tau) < \nu(\sigma) + t$. (Do đó, chẳng hạn, $M_{1n} = M_n$ theo định lý Sperner.) Tìm một công thức cho $M_{tn}$.

▶ **72.** [*M28*] Nếu bạn bắt đầu với một hàng duy nhất $\sigma_1\ \sigma_2\ \dots\ \sigma_s$ có độ dài $s$ và áp dụng quy tắc tăng trưởng $(36)$ lặp đi lặp lại $n$ lần, bạn thu được bao nhiêu hàng?

**73.** [*15*] Trong mẫu cây thông Giáng sinh bậc 30, phần tử đầu tiên và phần tử cuối cùng của hàng chứa xâu bit $011001001000011111101101011100$ là gì?

**74.** [*M26*] Tiếp tục bài tập trước, có bao nhiêu hàng đứng trước hàng đó?

▶ **75.** [*HM23*] Gọi $(r_1^{(n)}, r_2^{(n)}, \dots, r_{n-1}^{(n)})$ là các số thứ tự hàng mà trong đó mẫu cây thông Giáng sinh bậc $n$ có $n - 1$ phần tử; chẳng hạn, Bảng 4 cho ta biết rằng $(r_1^{(8)}, \dots, r_7^{(8)}) = (20, 40, 54, 62, 66, 68, 69)$. Tìm các công thức cho $r_{j+1}^{(n)} - r_j^{(n)}$ và cho $\lim_{n \to \infty} r_j^{(n)}/M_n$.

**76.** [*HM46*] Nghiên cứu hình dạng giới hạn của các mẫu cây thông Giáng sinh khi $n \to \infty$. Chẳng hạn, nó có số chiều fractal dưới một phép co giãn thích hợp nào đó hay không?

**77.** [*21*] Thiết kế một thuật toán để sinh dãy các phần tử ngoài cùng bên phải $a_1 \dots a_n$ trong các hàng của mẫu cây thông Giáng sinh, khi biết $n$. *Gợi ý:* Các xâu bit này được đặc trưng bởi tính chất $a_1 + \dots + a_k \ge k/2$ với $0 \le k \le n$.

**78.** [*20*] Đúng hay sai: Nếu $\sigma_1\ \dots\ \sigma_s$ là một hàng của mẫu cây thông Giáng sinh, thì $\bar{\sigma}_s^R\ \dots\ \bar{\sigma}_1^R$ (dãy đảo ngược của các phần bù đảo ngược) cũng là một hàng.

**79.** [*M26*] Số lượng các hoán vị $p_1 \dots p_n$ có đúng một "điểm giảm" (descent) nơi $p_k > p_{k+1}$ là số Euler $\left\langle\begin{matrix} n \\ 1 \end{matrix}\right\rangle = 2^n - n - 1$, theo Phương trình 5.1.3–(12). Số lượng các phần tử trong mẫu cây thông Giáng sinh, phía trên hàng dưới cùng, cũng bằng đúng số đó.
- a) Tìm một giải thích tổ hợp cho sự trùng hợp này, bằng cách đưa ra một tương ứng một-một giữa các hoán vị có một điểm giảm và các xâu bit chưa được sắp xếp.
- b) Chỉ ra rằng hai xâu bit chưa được sắp xếp thuộc cùng một hàng của mẫu cây thông Giáng sinh khi và chỉ khi chúng tương ứng với các hoán vị xác định cùng một bảng $P$ dưới tương ứng Robinson–Schensted (Định lý 5.1.4A).

<!-- [Vol. 4A | Book Page 480 | PDF Page 497] -->
<a id="page-480"></a>

**80.** [*30*] Ta nói rằng hai xâu bit là *hòa hợp* (concordant) nếu ta có thể thu được xâu này từ xâu kia thông qua các phép biến đổi $010 \leftrightarrow 100$ hoặc $101 \leftrightarrow 110$ trên các xâu con. Chẳng hạn, các xâu

$$\begin{array}{ccccccc}
011100 & \leftrightarrow & 011010 & \leftrightarrow & 010110 & \leftrightarrow & 010101 & \leftrightarrow & 011001 \\
 & & & & \updownarrow & & \updownarrow & & \\
 & & & & 100110 & \leftrightarrow & 100101 & \leftrightarrow & 101001 & \leftrightarrow & 110001
\end{array}$$

là hòa hợp lẫn nhau, nhưng không có xâu nào khác hòa hợp với bất kỳ xâu nào trong số chúng.

Chứng minh rằng các xâu là hòa hợp khi và chỉ khi chúng thuộc cùng một cột của mẫu cây thông Giáng sinh và thuộc các hàng có cùng độ dài trong mẫu đó.

**81.** [*M30*] Một *hệ phản chuỗi kép* (biclutter) bậc $(n, n')$ là một họ $S$ gồm các cặp xâu bit $(\sigma, \sigma')$, trong đó $|\sigma| = n$ và $|\sigma'| = n'$, với tính chất là các phần tử phân biệt $(\sigma, \sigma')$ và $(\tau, \tau')$ của $S$ chỉ được phép thỏa mãn $\sigma \subseteq \tau$ và $\sigma' \subseteq \tau'$ nếu $\sigma \ne \tau$ và $\sigma' \ne \tau'$.

Sử dụng các mẫu cây thông Giáng sinh để chứng minh rằng $S$ chứa nhiều nhất $M_{n+n'}$ cặp xâu.

▶ **82.** [*M26*] Gọi $E(f)$ là số lần Thuật toán H tính giá trị của hàm $f$.
- a) Chỉ ra rằng $M_n \le E(f) \le M_{n+1}$, với dấu bằng xảy ra khi $f$ là hàm hằng.
- b) Trong số tất cả các hàm $f$ sao cho $E(f) = M_n$, hàm nào làm cực tiểu hóa $\sum_\sigma f(\sigma)$?
- c) Trong số tất cả các hàm $f$ sao cho $E(f) = M_{n+1}$, hàm nào làm cực đại hóa $\sum_\sigma f(\sigma)$?

**83.** [*M20*] (G. Hansel.) Chỉ ra rằng có nhiều nhất $3^{M_n}$ hàm Boole đơn điệu $f(x_1, \dots, x_n)$ của $n$ biến Boole.

▶ **84.** [*HM27*] (D. Kleitman.) Cho $A$ là một ma trận $m \times n$ gồm các số thực trong đó mọi cột $v$ đều có độ dài $\|v\| \ge 1$, và cho $b$ là một vectơ cột $m$ chiều. Chứng minh rằng có nhiều nhất $M_n$ vectơ cột $x = (a_1, \dots, a_n)^T$, với các thành phần $a_j = 0$ hoặc $1$, thỏa mãn $\|Ax - b\| < \frac{1}{2}$. *Gợi ý:* Sử dụng một cách xây dựng tương tự như mẫu cây thông Giáng sinh.

**85.** [*HM35*] (Philippe Golle.) Cho $V$ là một không gian vectơ bất kỳ nằm trong tập hợp tất cả các vectơ thực $n$ chiều, nhưng không chứa bất kỳ vectơ đơn vị nào trong số $(1, 0, \dots, 0)$, $(0, 1, 0, \dots, 0), \dots, (0, \dots, 0, 1)$. Chứng minh rằng $V$ chứa nhiều nhất $M_n$ vectơ mà các thành phần của chúng đều bằng $0$ hoặc $1$; hơn nữa cận trên $M_n$ là có thể đạt được.

**86.** [*15*] Nếu $(2)$ được coi là một *rừng định hướng* thay vì một rừng có thứ tự, thì rừng chính tắc nào tương ứng với nó? Hãy xác định rừng đó bằng cả các mã mức $c_1 \dots c_{15}$ lẫn các con trỏ cha $p_1 \dots p_{15}$ của nó.

**87.** [*M20*] Cho $F$ là một rừng có thứ tự trong đó nút thứ $k$ theo thứ tự trước xuất hiện ở mức $c_k$ và có nút cha $p_k$, trong đó $p_k = 0$ nếu nút đó là một gốc.
- a) Có bao nhiêu rừng thỏa mãn điều kiện $c_k = p_k$ với $1 \le k \le n$?
- b) Giả sử $F$ và $F'$ có các mã mức lần lượt là $c_1 \dots c_n$ và $c'_1 \dots c'_n$, cũng như các liên kết cha $p_1 \dots p_n$ và $p'_1 \dots p'_n$. Chứng minh rằng, theo thứ tự từ điển, $c_1 \dots c_n \le c'_1 \dots c'_n$ khi và chỉ khi $p_1 \dots p_n \le p'_1 \dots p'_n$.

**88.** [*M20*] Phân tích Thuật toán O: Bước O4 được thực hiện bao nhiêu lần? Tổng số lần $p_k$ bị thay đổi trong bước O5 là bao nhiêu?

**89.** [*M46*] Bước O5 đặt $p_k \leftarrow p_j$ bao nhiêu lần?

▶ **90.** [*M27*] Nếu $p_1 \dots p_n$ là một dãy chính tắc các con trỏ cha cho một rừng định hướng, thì đồ thị với các đỉnh $\{0, 1, \dots, n\}$ và các cạnh $\{k \relbar p_k \mid 1 \le k \le n\}$ là một *cây tự do* (free tree), cụ thể là một đồ thị liên thông không có chu trình. (Xem Định lý 2.3.4.1A.) Ngược lại, mọi cây tự do đều tương ứng với ít nhất một rừng định hướng theo cách này. Nhưng các con trỏ cha $011$ và $000$ đều cùng mang lại một cây tự do $\succ\!\!\!\bullet\,$; tương tự, $012$ và $010$ đều mang lại $\bullet\!-\!\bullet\!-\!\bullet\!-\!\bullet\,$.

<!-- [Vol. 4A | Book Page 481 | PDF Page 498] -->
<a id="page-481"></a>

Mục đích của bài tập này là hạn chế các dãy $p_1 \dots p_n$ chặt hơn nữa sao cho mỗi cây tự do thu được đúng một lần. Chúng ta đã chứng minh trong 2.3.4.4–(9) rằng số lượng các cây tự do khác nhau về mặt cấu trúc trên $n + 1$ đỉnh có một hàm sinh khá đơn giản, bằng cách chỉ ra rằng một cây tự do luôn có ít nhất một *trọng tâm* (centroid).
- a) Chỉ ra rằng một rừng $n$ nút chính tắc tương ứng với một cây tự do có một trọng tâm duy nhất khi và chỉ khi không có cây nào trong rừng có nhiều hơn $\lfloor n/2 \rfloor$ nút.
- b) Sửa đổi Thuật toán O sao cho nó sinh tất cả các dãy $p_1 \dots p_n$ thỏa mãn (a).
- c) Giải thích cách tìm tất cả các $p_1 \dots p_n$ cho các cây tự do có *hai* trọng tâm.

**91.** [*M37*] (Nijenhuis và Wilf.) Chỉ ra rằng một cây định hướng ngẫu nhiên có thể được sinh bằng một thủ tục tương tự như thuật toán phân hoạch ngẫu nhiên của bài tập 7.2.1.4–47.

**92.** [*15*] Cây khung đầu tiên và cây khung cuối cùng được thăm bởi Thuật toán S có kề nhau, theo nghĩa là chúng có chung $n - 2$ cạnh hay không?

**93.** [*20*] Khi Thuật toán S kết thúc, nó đã khôi phục đồ thị về trạng thái ban đầu hay chưa?

**94.** [*22*] Thuật toán S cần phải "mồi nước" bằng cách tìm một cây khung ban đầu trong bước S1. Hãy giải thích cách thực hiện công việc đó.

**95.** [*26*] Hoàn thiện Thuật toán S bằng cách cài đặt phép kiểm tra cầu trong bước S8.

▶ **96.** [*28*] Phân tích thời gian chạy xấp xỉ của Thuật toán S khi đồ thị đã cho đơn giản là (a) một đường đi $P_n$ độ dài $n - 1$; (b) một chu trình $C_n$ độ dài $n$.

**97.** [*15*] Đồ thị $(48)$ có phải là một đồ thị nối tiếp - song song hay không?

**98.** [*16*] Đồ thị nối tiếp - song song nào tương ứng với $(53)$ nếu $A$ được coi là *nối tiếp*?

▶ **99.** [*30*] Xét một đồ thị nối tiếp - song song được biểu diễn bởi một cây như trong $(53)$, cùng với các giá trị nút thỏa mãn $(55)$. Các giá trị này xác định một cây khung hoặc một cận cây, tùy theo $v_p$ bằng $1$ hay $0$ tại gốc $p$. Chỉ ra rằng phương pháp sau đây sẽ sinh tất cả các cấu hình khác của gốc:
- i) Bắt đầu với tất cả các nút không dễ ở trạng thái tích cực (active), các nút khác ở trạng thái thụ động (passive).
- ii) Chọn nút tích cực ngoài cùng bên phải, $p$, theo thứ tự trước; nhưng kết thúc nếu tất cả các nút đều thụ động.
- iii) Thay đổi $d_p \leftarrow r_{d_p}$, cập nhật tất cả các giá trị trong cây, và thăm cấu hình mới.
- iv) Kích hoạt tất cả các nút không dễ ở bên phải $p$.
- v) Nếu $d_p$ đã chạy qua tất cả các con của $p$ kể từ lần gần nhất $p$ trở nên tích cực, hãy chuyển nút $p$ sang trạng thái thụ động. Quay lại (ii).

Đồng thời hãy giải thích cách thực hiện các bước này một cách hiệu quả. *Gợi ý:* Để cài đặt bước (v), hãy đưa vào một con trỏ $z_p$; chuyển nút $p$ sang thụ động khi $d_p$ trở nên bằng $z_p$, và vào những lúc như vậy cũng đặt lại $z_p$ thành giá trị trước đó của $d_p$. Để cài đặt các bước (ii) và (iv), hãy sử dụng các con trỏ tiêu điểm $f_p$ tương tự như các con trỏ trong Thuật toán 7.2.1.1L và 7.2.1.1K.

**100.** [*40*] Cài đặt "Thuật toán $\text{S}'$" trong bài học để sinh theo kiểu cửa xoay tất cả các cây khung, bằng cách kết hợp Thuật toán S với các ý tưởng của bài tập 99.

**101.** [*46*] Có một cách kiểu cửa xoay đơn giản nào để liệt kê tất cả $n^{n-2}$ cây khung của đồ thị đầy đủ $K_n$ hay không? (Thứ tự được tạo ra bởi Thuật toán S khá phức tạp.)

**102.** [*46*] Một *cây khung định hướng* của một đồ thị có hướng $D$ trên $n$ đỉnh, còn được gọi là một "cây phân nhánh khung" (spanning arborescence), là một cây con định hướng của $D$ chứa $n - 1$ cung. Định lý cây ma trận (bài tập 2.3.4.2–19) cho ta biết rằng các cây con định hướng có một gốc cho trước có thể dễ dàng được đếm bằng cách tính một định thức cấp $(n - 1) \times (n - 1)$.

Liệu các cây con định hướng đó có thể được liệt kê theo một thứ tự cửa xoay, luôn loại bỏ một cung và thay thế nó bằng một cung khác hay không?

<!-- [Vol. 4A | Book Page 482 | PDF Page 499] -->
<a id="page-482"></a>

▶ **103.** [*HM39*] (*Đống cát.*) Xét một đồ thị có hướng $D$ bất kỳ trên các đỉnh $V_0, V_1, \dots, V_n$ với $e_{ij}$ cung đi từ $V_i$ đến $V_j$, trong đó $e_{ii} = 0$. Giả sử rằng $D$ có ít nhất một cây khung định hướng có gốc tại $V_0$; giả thiết này có nghĩa là, nếu ta đánh số các đỉnh một cách thích hợp, ta có $e_{i0} + \dots + e_{i(i-1)} > 0$ với $1 \le i \le n$. Gọi $d_i = e_{i0} + \dots + e_{in}$ là tổng bán bậc ra của $V_i$. Đặt $x_i$ hạt cát lên đỉnh $V_i$ với $0 \le i \le n$, và chơi trò chơi sau: Nếu $x_i \ge d_i$ với một $i \ge 1$ nào đó, giảm $x_i$ đi $d_i$ và đặt $x_j \leftarrow x_j + e_{ij}$ với mọi $j \ne i$. (Nói cách khác, chuyển một hạt cát từ $V_i$ qua mỗi cung đi ra của nó, bất cứ khi nào có thể, ngoại trừ khi $i = 0$. Phép toán này được gọi là "làm đổ" (toppling) $V_i$, và một dãy các phép làm đổ được gọi là một "trận lở cát" (avalanche). Đỉnh $V_0$ là đặc biệt; thay vì bị đổ, nó thu gom các hạt cát thực chất là rời khỏi hệ thống.) Tiếp tục cho đến khi $x_i < d_i$ với $1 \le i \le n$. Một trạng thái $x = (x_1, \dots, x_n)$ như vậy được gọi là *ổn định* (stable).
- a) Chứng minh rằng mọi trận lở cát đều kết thúc ở một trạng thái ổn định sau một số hữu hạn lần làm đổ. Hơn nữa, trạng thái cuối cùng chỉ phụ thuộc vào trạng thái ban đầu, chứ không phụ thuộc vào thứ tự thực hiện các phép làm đổ.
- b) Gọi $\sigma(x)$ là trạng thái ổn định thu được từ trạng thái ban đầu $x$. Một trạng thái ổn định được gọi là *lặp lại* (recurrent) nếu nó là $\sigma(x)$ đối với một $x$ nào đó có $x_i \ge d_i$ với $1 \le i \le n$. (Các trạng thái lặp lại tương ứng với các đống cát đã tiến hóa qua một khoảng thời gian dài, sau khi các hạt cát mới liên tục được đưa thêm vào một cách ngẫu nhiên.) Hãy tìm các trạng thái lặp lại trong trường hợp đặc biệt khi $n = 4$ và khi các cung duy nhất của $D$ là

$$V_1 \to V_0,\ V_1 \to V_2,\ V_2 \to V_0,\ V_2 \to V_1,\ V_3 \to V_0,\ V_3 \to V_4,\ V_4 \to V_0,\ V_4 \to V_3.$$

- c) Đặt $d = (d_1, \dots, d_n)$. Chứng minh rằng $x$ là lặp lại khi và chỉ khi $x = \sigma(x + t)$, trong đó $t$ là vectơ $d - \sigma(d)$.
- d) Gọi $a_i$ là vectơ $(-e_{i1}, \dots, -e_{i(i-1)}, d_i, -e_{i(i+1)}, \dots, -e_{in})$, với $1 \le i \le n$; như vậy, việc làm đổ $V_i$ tương ứng với việc thay đổi vectơ trạng thái $x = (x_1, \dots, x_n)$ thành $x - a_i$. Ta nói rằng hai trạng thái $x$ và $x'$ là *đồng dư* (congruent), viết là $x \equiv x'$, nếu $x - x' = m_1 a_1 + \dots + m_n a_n$ với các số nguyên $m_1, \dots, m_n$ nào đó. Chứng minh rằng số lượng các lớp tương đương của các trạng thái đồng dư bằng đúng số lượng các cây khung định hướng trong $D$, có gốc tại $V_0$. *Gợi ý:* Xem định lý cây ma trận, bài tập 2.3.4.2–19.
- e) Nếu $x \equiv x'$ và nếu cả $x$ lẫn $x'$ đều lặp lại, hãy chứng minh rằng $x = x'$.
- f) Chứng minh rằng mỗi lớp đồng dư chứa một trạng thái lặp lại duy nhất.
- g) Nếu $D$ là *cân bằng*, theo nghĩa là bán bậc vào của mỗi đỉnh bằng bán bậc ra của nó, hãy chứng minh rằng $x$ là lặp lại khi và chỉ khi $x = \sigma(x + a)$, trong đó $a = (e_{01}, \dots, e_{0n})$.
- h) Minh họa các khái niệm này khi $D$ là một "bánh xe" có $n$ nan hoa: Giả sử có $3n$ cung, $V_j \to V_0$ và $V_j \leftrightarrow V_{j+1}$ với $1 \le j \le n$, coi $V_{n+1}$ đồng nhất với $V_1$. Tìm một tương ứng một-một giữa các cây khung định hướng của đồ thị có hướng này và các trạng thái lặp lại của các đống cát của nó.
- i) Tương tự, hãy phân tích các đống cát lặp lại khi $D$ là đồ thị *đầy đủ* trên $n + 1$ đỉnh, cụ thể là khi $e_{ij} = [i \ne j]$ với $0 \le i, j \le n$. *Gợi ý:* Xem bài tập 6.4–31.

▶ **104.** [*HM21*] Nếu $G$ là một đồ thị trên $n$ đỉnh $\{V_1, \dots, V_n\}$, với $e_{ij}$ cạnh giữa $V_i$ và $V_j$, gọi $C(G)$ là ma trận có các phần tử $c_{ij} = -e_{ij} + \delta_{ij} d_i$, trong đó $d_i = e_{i1} + \dots + e_{in}$ là bậc của $V_i$. Ta hãy gọi các *diện mạo* (aspects) của $G$ là các giá trị riêng của $C(G)$, cụ thể là các nghiệm $\alpha_0, \dots, \alpha_{n-1}$ của phương trình $\det(\alpha I - C(G)) = 0$. Vì $C(G)$ là một ma trận đối xứng, các giá trị riêng của nó là các số thực, và ta có thể giả sử rằng $\alpha_0 \le \alpha_1 \le \dots \le \alpha_{n-1}$.
- a) Chứng minh rằng $\alpha_0 = 0$.
- b) Chứng minh rằng $G$ có chính xác $c(G) = \alpha_1 \dots \alpha_{n-1} / n$ cây khung.
- c) Các diện mạo của đồ thị đầy đủ $K_n$ là gì?

<!-- [Vol. 4A | Book Page 483 | PDF Page 500] -->
<a id="page-483"></a>

**105.** [*HM38*] Tiếp tục bài tập 104, chúng ta muốn chứng minh rằng thường có một cách dễ dàng để xác định các diện mạo của $G$ khi $G$ được xây dựng từ các đồ thị khác mà các diện mạo của chúng đã biết. Giả sử $G'$ có các diện mạo $\alpha'_0, \dots, \alpha'_{n'-1}$ và $G''$ có các diện mạo $\alpha''_0, \dots, \alpha''_{n''-1}$; các diện mạo của $G$ trong các trường hợp sau đây là gì?
- a) $G = \overline{G'}$ là phần bù của $G'$. (Giả sử rằng $e'_{ij} \le [i \ne j]$ trong trường hợp này.)
- b) $G = G' \oplus G''$ là tổng trực tiếp ( sự đặt cạnh nhau) của $G'$ và $G''$.
- c) $G = G' \relbar\joinrel\relbar G''$ là phép nối (join) của $G'$ và $G''$.
- d) $G = G' \mathbin{\square} G''$ là tích Descartes của $G'$ và $G''$.
- e) $G = L(G')$ là đồ thị đường (line graph) của $G'$, khi $G'$ là một đồ thị chính quy bậc $d'$ (cụ thể là khi tất cả các đỉnh của $G'$ đều có đúng $d'$ đỉnh láng giềng, và không có khuyên).
- f) $G = G' \otimes G''$ là tích trực tiếp (phép hội — conjunction) của $G'$ và $G''$, khi $G'$ là chính quy bậc $d'$ và $G''$ là chính quy bậc $d''$.
- g) $G = G' \boxtimes G''$ là tích mạnh (strong product) của hai đồ thị chính quy $G'$ và $G''$.
- h) $G = G' \mathbin{\triangle} G''$ là tích lẻ (odd product) của hai đồ thị chính quy $G'$ và $G''$.
- i) $G = G' \circ G''$ là tích từ điển (lexicographic product) của hai đồ thị chính quy $G'$ và $G''$.

▶ **106.** [*HM37*] Tìm tổng số cây khung trong (a) một lưới $m \times n$ $P_m \mathbin{\square} P_n$; (b) một hình trụ $m \times n$ $P_m \mathbin{\square} C_n$; (c) một hình xuyến $m \times n$ $C_m \mathbin{\square} C_n$. Tại sao các số này có xu hướng chỉ có các ước nguyên tố nhỏ? *Gợi ý:* Chỉ ra rằng các diện mạo của $P_n$ và $C_n$ có thể được biểu diễn theo các số $\sigma_{kn} = 4\sin^2 \frac{k\pi}{2n}$.

**107.** [*M24*] Xác định các diện mạo của tất cả các đồ thị liên thông có $n \le 5$ đỉnh và không có khuyên hay cạnh song song.

**108.** [*HM40*] Mở rộng các kết quả của các bài tập 104–106 cho đồ thị có hướng.

**109.** [*M46*] Tìm một giải thích tổ hợp cho thực tế rằng $(57)$ là số lượng cây khung trong khối lập phương $n$ chiều.

▶ **110.** [*M27*] Chứng minh rằng nếu $G$ là một đa đồ thị liên thông bất kỳ không có khuyên, nó có

$$c(G) > \sqrt{(d_1 - 1)\dots(d_n - 1)}$$

cây khung, trong đó $d_j$ là bậc của đỉnh $j$.

**111.** [*05*] Liệt kê các nút của cây $(58)$ theo thứ tự sau-trước.

**112.** [*15*] Nếu nút $p$ của một rừng đứng trước nút $q$ theo thứ tự trước-sau và đứng sau nó theo thứ tự sau-trước, bạn có thể nói gì về $p$ và $q$?

▶ **113.** [*20*] Thứ tự trước-sau và thứ tự sau-trước của một rừng $F$ liên hệ như thế nào với thứ tự trước-sau và thứ tự sau-trước của rừng liên hợp $F^R$? (Xem bài tập 13.)

**114.** [*15*] Nếu chúng ta muốn duyệt toàn bộ một rừng theo thứ tự trước-sau bằng Thuật toán Q, chúng ta nên bắt đầu quá trình như thế nào?

**115.** [*20*] Phân tích Thuật toán Q: Mỗi bước được thực hiện bao nhiêu lần, trong suốt quá trình duyệt hoàn chỉnh một rừng?

▶ **116.** [*28*] Nếu các nút của một rừng $F$ được gán nhãn từ $1$ đến $n$ theo thứ tự trước-sau, ta nói rằng nút $k$ là *may mắn* (lucky) nếu nó kề với nút $k + 1$ trong $F$, *không may* (unlucky) nếu nó cách ba bước, và *bình thường* (ordinary) trong trường hợp còn lại, với $1 \le k \le n$; trong định nghĩa này, nút $n + 1$ là một siêu gốc tưởng tượng được coi là cha của mỗi gốc.
- a) Chứng minh rằng các nút may mắn chỉ xuất hiện ở các mức đánh số chẵn; các nút không may chỉ xuất hiện ở các mức đánh số lẻ.
- b) Chỉ ra rằng số lượng nút may mắn lớn hơn số lượng nút không may đúng một đơn vị, trừ khi $n = 0$.

<!-- [Vol. 4A | Book Page 484 | PDF Page 501] -->
<a id="page-484"></a>

**117.** [*21*] Tiếp tục bài tập 116, có bao nhiêu rừng $n$ nút không chứa nút không may nào?

**118.** [*M28*] Có bao nhiêu nút may mắn hiện diện trong (a) cây $t$-phân đầy đủ với $(t^k - 1)/(t - 1)$ nút trong? (b) cây Fibonacci bậc $k$, với $F_{k+1} - 1$ nút trong? (Xem 2.3.4.5–(6) và Hình 8 trong Mục 6.2.1.)

**119.** [*21*] *Cây nhị thức xoắn* (twisted binomial tree) $\tilde{T}_n$ bậc $n$ được định nghĩa đệ quy bởi các quy tắc

![Exercise 119: Recursive definition of the twisted binomial tree \tilde{T}_n](../../assets/vol4a/ex_7_2_1_6_119.png)

$$\tilde{T}_0 = \bullet\,, \qquad \tilde{T}_n = \text{root}(\tilde{T}_0^R, \tilde{T}_1^R, \dots, \tilde{T}_{n-1}^R) \quad \text{với } n > 0.$$

(So sánh với 7.2.1.3–(21); ta đảo ngược thứ tự của các con ở các mức xen kẽ nhau.) Chỉ ra rằng việc duyệt theo thứ tự trước-sau của $\tilde{T}_n$ có một mối liên hệ đơn giản với mã nhị phân Gray.

**120.** [*22*] Đúng hay sai: Bình phương của một đồ thị là đồ thị Hamilton nếu đồ thị đó liên thông và không có cầu.

**121.** [*M34*] (F. Neuman, 1964.) *Đạo hàm* của một đồ thị $G$ là đồ thị $G^{(\prime)}$ thu được bằng cách loại bỏ tất cả các đỉnh bậc 1 và các cạnh chạm vào chúng. Chứng minh rằng, khi $T$ là một cây tự do, bình phương $T^2$ của nó chứa một đường đi Hamilton khi và chỉ khi đạo hàm của nó không có đỉnh nào có bậc lớn hơn 4 và hai điều kiện bổ sung sau đây nghiệm đúng:
- i) Tất cả các đỉnh bậc 3 hoặc 4 trong $T^{(\prime)}$ đều nằm trên một đường đi duy nhất.
- ii) Giữa hai đỉnh bất kỳ bậc 4 trong $T^{(\prime)}$, có ít nhất một đỉnh có bậc 2 trong $T$.

▶ **122.** [*31*] (*Câu đố Thế kỷ Số của Dudeney.*) Có nhiều cách kỳ lạ để thu được số 100 bằng cách chèn các toán tử số học và có thể cả các dấu ngoặc vào dãy $123456789$. Chẳng hạn,

$$\begin{aligned}
100 = 1 + 2 \times 3 + 4 \times 5 - 6 + 7 + 8 \times 9 &= (1 + 2 - 3 - 4) \times (5 - 6 - 7 - 8 - 9) \\
&= ((1/((2 + 3)/4 - 5 + 6)) \times 7 + 8) \times 9\,.
\end{aligned}$$

- a) Có bao nhiêu cách biểu diễn số 100 như vậy? Để làm cho câu hỏi này trở nên chính xác, xét đến luật kết hợp và các tính chất đại số khác, hãy giả sử rằng các biểu thức được viết ở dạng chính tắc theo cú pháp sau đây:

$$\begin{aligned}
\langle\text{expression}\rangle &\to \langle\text{number}\rangle \mid \langle\text{sum}\rangle \mid \langle\text{product}\rangle \mid \langle\text{quotient}\rangle \\
\langle\text{sum}\rangle &\to \langle\text{term}\rangle + \langle\text{term}\rangle \mid \langle\text{term}\rangle - \langle\text{term}\rangle \mid \langle\text{sum}\rangle + \langle\text{term}\rangle \mid \langle\text{sum}\rangle - \langle\text{term}\rangle \\
\langle\text{term}\rangle &\to \langle\text{number}\rangle \mid \langle\text{product}\rangle \mid \langle\text{quotient}\rangle \\
\langle\text{product}\rangle &\to \langle\text{factor}\rangle \times \langle\text{factor}\rangle \mid \langle\text{product}\rangle \times \langle\text{factor}\rangle \mid (\langle\text{quotient}\rangle) \times \langle\text{factor}\rangle \\
\langle\text{quotient}\rangle &\to \langle\text{factor}\rangle / \langle\text{factor}\rangle \mid \langle\text{product}\rangle / \langle\text{factor}\rangle \mid (\langle\text{quotient}\rangle) / \langle\text{factor}\rangle \\
\langle\text{factor}\rangle &\to \langle\text{number}\rangle \mid (\langle\text{sum}\rangle) \\
\langle\text{number}\rangle &\to \langle\text{digit}\rangle
\end{aligned}$$

  Các chữ số được sử dụng phải từ 1 đến 9, theo đúng thứ tự đó.
- b) Mở rộng bài toán (a) bằng cách cho phép các số có nhiều chữ số, với cú pháp

$$\langle\text{number}\rangle \to \langle\text{digit}\rangle \mid \langle\text{number}\rangle\langle\text{digit}\rangle$$

  Chẳng hạn, $100 = (1/(2 - 3 + 4)) \times 567 - 89$. Biểu diễn ngắn nhất như vậy là gì? Biểu diễn dài nhất là gì?
- c) Mở rộng bài toán (b) bằng cách cho phép thêm cả dấu chấm thập phân:

$$\begin{aligned}
\langle\text{number}\rangle &\to \langle\text{digit string}\rangle \mid .\langle\text{digit string}\rangle \\
\langle\text{digit string}\rangle &\to \langle\text{digit}\rangle \mid \langle\text{digit string}\rangle\langle\text{digit}\rangle
\end{aligned}$$

  Chẳng hạn, $100 = (.1 - 2 - 34 \times .5)/(.6 - .789)$, thật đáng kinh ngạc.

<!-- [Vol. 4A | Book Page 485 | PDF Page 502] -->
<a id="page-485"></a>

**123.** [*21*] Tiếp tục bài tập trước, các số nguyên dương nhỏ nhất *không thể* biểu diễn được khi sử dụng các quy ước (a), (b), (c) là gì?

![Fig. 63. “Organic” illustrations of binary trees.](../../assets/vol4a/fig_7_2_1_6_63.png)

▶ **124.** [*40*] Hãy thử nghiệm các phương pháp vẽ cây nhị phân mở rộng lấy cảm hứng từ các mô hình đơn giản trong tự nhiên. Chẳng hạn, ta có thể gán một giá trị $v(x)$ cho mỗi nút $x$, gọi là *số Horton–Strahler* của nó, như sau: Mỗi nút ngoài (lá) có $v(x) = 0$; một nút trong với các con $(l, r)$ có $v(x) = \max(v(l), v(r)) + [v(l) = v(r)]$. Cạnh nối từ nút trong $x$ đến nút cha của nó có thể được vẽ như một hình chữ nhật với chiều cao $h(v(x))$ và chiều rộng $w(v(x))$, và các hình chữ nhật cạnh ứng với các con $(l, r)$ có thể được lệch đi những góc $\theta(v(l(x)), v(r(x)))$, $-\theta(v(r(x)), v(l(x)))$, đối với các hàm $h$, $w$, và $\theta$ nào đó. Các ví dụ trong Hình 63 cho thấy các kết quả điển hình khi ta chọn $w(k) = 3 + k$, $h(k) = 18k$, $\theta(k, k) = 30^\circ$, $\theta(j, k) = ((k + 1)/j) \times 20^\circ$ với $0 \le k < j$, và $\theta(j, k) = ((k - j)/k) \times 30^\circ$ với $0 \le j < k$; các gốc xuất hiện ở phía dưới cùng. Phần (a) của Hình 63 là cây nhị phân $(4)$; phần (b) là một cây 100 nút ngẫu nhiên được sinh bởi Thuật toán R; phần (c) là cây Fibonacci bậc 11, có 143 nút; và phần (d) là một cây tìm kiếm nhị phân 100 nút ngẫu nhiên. (Các cây trong các phần (b), (c), và (d) rõ ràng thuộc về các loài khác nhau.)
