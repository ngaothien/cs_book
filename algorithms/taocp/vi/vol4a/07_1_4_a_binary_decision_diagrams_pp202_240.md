<!-- [Vol. 4A | Book Page 202 | PDF Page 219] -->
<a id="page-202"></a>

> *Theo cách dùng phổ biến, thuật ngữ BDD hầu như luôn nói tới*
> *Biểu đồ Quyết định Nhị phân Có Thứ tự Rút gọn (ROBDD trong các tài liệu khoa học,*
> *được dùng khi các khía cạnh thứ tự và rút gọn cần được nhấn mạnh).*
> — WIKIPEDIA, *Bách khoa toàn thư mở* (7 tháng 7 năm 2007)

## 7.1.4. Biểu đồ Quyết định Nhị phân (Binary Decision Diagrams)

Giờ đây chúng ta hãy chuyển sang một họ cấu trúc dữ liệu quan trọng đã nhanh chóng trở thành phương pháp được lựa chọn hàng đầu để biểu diễn và thao tác các hàm Boole bên trong máy tính. Ý tưởng cơ bản là một sơ đồ chia-để-trị phần nào giống với các cây trie nhị phân của Mục 6.3, nhưng có thêm một số biến tấu mới mẻ.

Hình 21 cho thấy biểu đồ quyết định nhị phân của một hàm Boole đơn giản của ba biến, hàm trung vị $\langle x_1 x_2 x_3 \rangle$ của công thức 7.1.1–(43). Ta có thể hiểu nó như sau: Nút ở trên cùng được gọi là *gốc* (*root*). Mọi nút trong $\textcircled{$j$}$, còn được gọi là một *nút nhánh* (*branch node*), được gán nhãn bằng một tên hoặc chỉ số $j = V(\textcircled{$j$})$ chỉ định một biến; chẳng hạn, nút gốc $\textcircled{1}$ trong Hình 21 chỉ định biến $x_1$. Các nút nhánh có hai nút kế tiếp (successor), được biểu thị bằng các đường đi xuống. Một trong hai nhánh đi tới nút kế tiếp được vẽ bằng nét đứt và gọi là $\text{LO}$; nhánh kia được vẽ bằng nét liền và gọi là $\text{HI}$. Các nút nhánh này xác định một đường đi trong biểu đồ đối với bất kỳ bộ giá trị nào của các biến Boole, nếu ta bắt đầu tại gốc và đi theo nhánh $\text{LO}$ từ nút $\textcircled{$j$}$ khi $x_j = 0$, đi theo nhánh $\text{HI}$ khi $x_j = 1$. Cuối cùng đường đi này dẫn tới một *nút đích* (*sink node* — nút thu), là $\boxed{\bot}$ (biểu thị $\text{FALSE}$) hoặc $\boxed{\top}$ (biểu thị $\text{TRUE}$).

<!-- [Vol. 4A | Book Page 203 | PDF Page 220] -->
<a id="page-203"></a>

![Hình 21. Biểu đồ quyết định nhị phân (BDD) cho hàm đa số hay hàm trung vị \langle x_1 x_2 x_3 \rangle.](../../assets/vol4a/fig_7_1_4_21.png)

**Hình 21.** Biểu đồ quyết định nhị phân (BDD) cho hàm đa số hay hàm trung vị $\langle x_1 x_2 x_3 \rangle$.

Trong Hình 21, rất dễ kiểm chứng rằng quy trình này mang lại giá trị hàm $\text{FALSE}$ khi ít nhất hai trong số các biến $\{x_1, x_2, x_3\}$ bằng $0$, ngược lại nó mang lại $\text{TRUE}$.

Nhiều tác giả sử dụng $\boxed{0}$ và $\boxed{1}$ để ký hiệu các nút đích. Thay vào đó chúng ta sử dụng $\boxed{\bot}$ và $\boxed{\top}$, với hy vọng tránh được mọi sự nhầm lẫn với các nút nhánh $\textcircled{0}$ và $\textcircled{1}$.

Bên trong máy tính, Hình 21 sẽ được biểu diễn dưới dạng một tập hợp gồm bốn nút tại các vị trí bộ nhớ tùy ý, trong đó mỗi nút có ba trường $\begin{array}{|c|c|c|}\hline \mathtt{V} & \mathtt{LO} & \mathtt{HI} \\\hline\end{array}\,$. Trường $\mathtt{V}$ lưu giữ chỉ số của một biến, trong khi hai trường $\mathtt{LO}$ và $\mathtt{HI}$ mỗi trường trỏ tới một nút khác hoặc trỏ tới một nút đích:

![Công thức (1): Biểu diễn bộ nhớ của Hình 21](../../assets/vol4a/eq_7_1_4_1.png)
$$
\begin{array}{r@{\ }l}
\mathtt{ROOT} \longrightarrow & \begin{array}{|c|c|c|}\hline 1 & \bullet & \bullet \\\hline\end{array} \\[6pt]
& \begin{array}{|c|c|c|}\hline 2 & \bot & \bullet \\\hline\end{array} \qquad \begin{array}{|c|c|c|}\hline 2 & \bullet & \top \\\hline\end{array} \\[6pt]
& \qquad\quad \begin{array}{|c|c|c|}\hline 3 & \bot & \top \\\hline\end{array}
\end{array}
\tag{1}
$$

Với các từ $64$-bit, chẳng hạn ta có thể dùng $8$ bit cho $\mathtt{V}$, sau đó dùng $28$ bit cho $\mathtt{LO}$ và $28$ bit còn lại cho $\mathtt{HI}$.

Một cấu trúc như vậy được gọi là một "biểu đồ quyết định nhị phân" ("binary decision diagram"), hay viết tắt là BDD. Các BDD nhỏ có thể dễ dàng được vẽ ra thành những biểu đồ thực sự trên một tờ giấy hoặc trên màn hình máy tính. Nhưng về bản chất, mỗi BDD thực ra là một tập hợp trừu tượng gồm các nút được liên kết với nhau, mà gọi chính xác hơn có lẽ phải là một "dag quyết định nhị phân" ("binary decision dag") — một cây nhị phân có các cây con dùng chung, một đồ thị có hướng không chu trình (dag) trong đó có đúng hai cung phân biệt xuất phát từ mỗi nút không phải nút đích.

Ta sẽ giả sử rằng mọi BDD đều tuân theo hai ràng buộc quan trọng. Thứ nhất, nó phải *có thứ tự* (*ordered*): Bất cứ khi nào một cung $\text{LO}$ hoặc $\text{HI}$ đi từ nút nhánh $\textcircled{$i$}$ tới nút nhánh $\textcircled{$j$}$, ta đều phải có $i < j$. Do đó, nói riêng, không có biến $x_j$ nào từng bị truy vấn tới hai lần khi tính giá trị của hàm. Thứ hai, một BDD phải *rút gọn* (*reduced*), theo nghĩa là nó không lãng phí không gian. Điều này có nghĩa là hai con trỏ $\text{LO}$ và $\text{HI}$ của một nút nhánh không bao giờ được phép bằng nhau, và không có hai nút nào được phép có cùng bộ ba giá trị $(\mathtt{V}, \mathtt{LO}, \mathtt{HI})$. Mọi nút cũng phải đi tới được từ nút gốc. Ví dụ, các biểu đồ

![Công thức (2): Biểu đồ không có thứ tự và cây quyết định chưa rút gọn](../../assets/vol4a/eq_7_1_4_2.png)
$$
\text{[biểu đồ không có thứ tự và cây quyết định chưa rút gọn]} \tag{2}
$$
không phải là các BDD, bởi vì biểu đồ thứ nhất không có thứ tự còn biểu đồ thứ hai chưa được rút gọn.

Nhiều biến thể khác của biểu đồ quyết định đã được phát minh, và tài liệu khoa học máy tính hiện nay chứa cả một món súp bảng chữ cái phong phú gồm những từ viết tắt như

<!-- [Vol. 4A | Book Page 204 | PDF Page 221] -->
<a id="page-204"></a>

EVBDD, FBDD, IBDD, OBDD, OFDD, OKFDD, PBDD, $\dots$, ZDD. Trong cuốn sách này, chúng ta sẽ luôn sử dụng tên mã ngắn gọn không rườm rà "BDD" để chỉ một biểu đồ quyết định nhị phân có thứ tự và rút gọn như đã mô tả ở trên, giống hệt như khi ta thường dùng từ "cây" để chỉ một cây có thứ tự (cây phẳng), bởi vì những BDD như vậy và những cây như vậy là phổ biến nhất trong thực tế.

Hãy nhớ lại từ Mục 7.1.1 rằng mọi hàm Boole $f(x_1, \dots, x_n)$ đều tương ứng với một *bảng chân trị* (*truth table*), là xâu nhị phân $2^n$-bit bắt đầu bằng giá trị hàm $f(0, \dots, 0)$ và tiếp tục với $f(0, \dots, 0, 1)$, $f(0, \dots, 0, 1, 0)$, $f(0, \dots, 0, 1, 1)$, $\dots$, $f(1, \dots, 1, 1, 1)$. Ví dụ, bảng chân trị của hàm trung vị $\langle x_1 x_2 x_3 \rangle$ là $00010111$. Lưu ý rằng bảng chân trị này giống hệt như dãy các nút lá trong cây quyết định chưa rút gọn của (2), với $0 \mapsto \boxed{\bot}$ và $1 \mapsto \boxed{\top}$. Thực vậy, có một mối quan hệ quan trọng giữa các bảng chân trị và các BDD, được hiểu rõ nhất thông qua một lớp các xâu nhị phân được gọi là các "hạt chuỗi" ("beads").

Một bảng chân trị cấp $n$ là một xâu nhị phân có độ dài $2^n$. Một *hạt chuỗi* (*bead*) cấp $n$ là một bảng chân trị $\beta$ cấp $n$ không phải là một bình phương; nghĩa là, $\beta$ không có dạng $\alpha\alpha$ với bất kỳ xâu $\alpha$ nào có độ dài $2^{n-1}$. (Các nhà toán học sẽ nói rằng một hạt chuỗi là một "xâu nguyên thủy có độ dài $2^n$".) Có hai hạt chuỗi cấp $0$, cụ thể là $0$ và $1$; và có hai hạt chuỗi cấp $1$, cụ thể là $01$ và $10$. Tổng quát có $2^{2^n} - 2^{2^{n-1}}$ hạt chuỗi cấp $n$ khi $n > 0$, bởi vì có $2^{2^n}$ xâu nhị phân có độ dài $2^n$ và $2^{2^{n-1}}$ xâu trong số đó là các bình phương. $16 - 4 = 12$ hạt chuỗi cấp $2$ là
$$
0001,\, 0010,\, 0011,\, 0100,\, 0110,\, 0111,\, 1000,\, 1001,\, 1011,\, 1100,\, 1101,\, 1110; \tag{3}
$$
đây cũng là các bảng chân trị của tất cả các hàm $f(x_1, x_2)$ phụ thuộc vào $x_1$, theo nghĩa là $f(0, x_2)$ không phải là cùng một hàm với $f(1, x_2)$.

Mọi bảng chân trị $\tau$ đều là một lũy thừa của một hạt chuỗi duy nhất, được gọi là căn (root) của nó. Bởi lẽ nếu $\tau$ có độ dài $2^n$ và bản thân nó chưa phải là một hạt chuỗi, thì nó là bình phương của một bảng chân trị khác $\tau'$; và bằng quy nạp theo độ dài của $\tau$, ta phải có $\tau' = \beta^k$ với một căn $\beta$ nào đó. Do đó $\tau = \beta^{2k}$, và $\beta$ là căn của $\tau$ cũng như của $\tau'$. (Tất nhiên $k$ là một lũy thừa của $2$.)

Một bảng chân trị $\tau$ cấp $n > 0$ luôn có dạng $\tau_0 \tau_1$, trong đó $\tau_0$ và $\tau_1$ là các bảng chân trị cấp $n - 1$. Rõ ràng $\tau$ biểu diễn hàm $f(x_1, x_2, \dots, x_n)$ khi và chỉ khi $\tau_0$ biểu diễn $f(0, x_2, \dots, x_n)$ và $\tau_1$ biểu diễn $f(1, x_2, \dots, x_n)$. Các hàm $f(0, x_2, \dots, x_n)$ và $f(1, x_2, \dots, x_n)$ này được gọi là các *hàm con* (*subfunctions*) của $f$; và các bảng chân trị của chúng, $\tau_0$ và $\tau_1$, được gọi là các *bảng con* (*subtables*) của $\tau$.

Các bảng con của một bảng con cũng được coi là các bảng con, và một bảng được coi là một bảng con của chính nó. Như vậy, tổng quát, một bảng chân trị cấp $n$ có $2^k$ bảng con cấp $n - k$, với $0 \le k \le n$, tương ứng với $2^k$ cách thiết lập giá trị khả dĩ của $k$ biến đầu tiên $(x_1, \dots, x_k)$. Nhiều bảng con trong số này thường hóa ra lại giống hệt nhau; trong những trường hợp như vậy ta có thể biểu diễn $\tau$ dưới dạng nén gọn.

Các *hạt chuỗi* của một hàm Boole là các bảng con của bảng chân trị của nó mà bản thân chúng tình cờ là các hạt chuỗi. Ví dụ, hãy xét lại hàm trung vị $\langle x_1 x_2 x_3 \rangle$, với bảng chân trị của nó là $00010111$. Các bảng con phân biệt của bảng chân trị này là $\{00010111, 0001, 0111, 00, 01, 11, 0, 1\}$; và tất cả chúng ngoại trừ $00$ và $11$ đều là các hạt chuỗi. Do đó các hạt chuỗi của $\langle x_1 x_2 x_3 \rangle$ là
$$
\{00010111, 0001, 0111, 01, 0, 1\}. \tag{4}
$$

<!-- [Vol. 4A | Book Page 205 | PDF Page 222] -->
<a id="page-205"></a>

Và giờ đây ta đi tới điểm mấu chốt: *Các nút trong BDD của một hàm Boole có tương ứng một-một với các hạt chuỗi của nó.* Ví dụ, ta có thể vẽ lại Hình 21 bằng cách đặt hạt chuỗi tương ứng vào bên trong mỗi nút:

![Công thức (5): BDD với các hạt chuỗi bên trong mỗi nút](../../assets/vol4a/eq_7_1_4_5.png)
$$
\text{[BDD của }\langle x_1 x_2 x_3 \rangle\text{ với các hạt chuỗi } 00010111,\, 0001,\, 0111,\, 01,\, 0,\, 1\text{]} \tag{5}
$$

Tổng quát, các bảng chân trị cấp $n + 1 - k$ của một hàm tương ứng với các hàm con $f(c_1, \dots, c_{k-1}, x_k, \dots, x_n)$ thuộc cấp đó của nó; vì vậy các hạt chuỗi cấp $n + 1 - k$ của nó tương ứng với những hàm con phụ thuộc vào biến đầu tiên của chúng, là $x_k$. Do đó mọi hạt chuỗi như vậy đều tương ứng với một nút nhánh $\textcircled{$k$}$ trong BDD. Và nếu $\textcircled{$k$}$ là một nút nhánh tương ứng với bảng chân trị $\tau' = \tau'_0 \tau'_1$, thì hai nhánh $\text{LO}$ và $\text{HI}$ của nó lần lượt trỏ tới các nút tương ứng với căn của $\tau'_0$ và $\tau'_1$.

Sự tương ứng này giữa các hạt chuỗi và các nút chứng minh rằng *mọi hàm Boole có một và chỉ một biểu diễn dưới dạng một BDD.* Tất nhiên, các nút riêng lẻ của BDD đó có thể được đặt tại những vị trí khác nhau bên trong máy tính.

Nếu $f$ là một hàm Boole bất kỳ, gọi $B(f)$ là số lượng hạt chuỗi mà nó có. Đây là kích thước của BDD của nó — tổng số nút, tính cả các nút đích. Ví dụ, $B(f) = 6$ khi $f$ là hàm trung vị của ba biến, bởi vì (5) có kích thước bằng $6$.

Để nắm vững ý tưởng này, hãy cùng giải thêm một ví dụ nữa, hàm "đại khái ngẫu nhiên" của 7.1.1–(22) và 7.1.2–(6). Bảng chân trị của nó, $1100100100001111$, là một hạt chuỗi, và hai bảng con $11001001$ cùng $00001111$ cũng vậy. Do đó ta biết rằng gốc của BDD của nó sẽ là một nút nhánh $\textcircled{1}$, và hai nút $\text{LO}$ cùng $\text{HI}$ nằm ngay dưới gốc đều sẽ là các nút $\textcircled{2}$. Các bảng con có độ dài $4$ là $\{1100, 1001, 0000, 1111\}$; ở đây hai bảng đầu là các hạt chuỗi, nhưng hai bảng còn lại là các bình phương. Để đi tới mức tiếp theo, ta cắt đôi các hạt chuỗi và mang theo căn bậc hai của các bảng không phải hạt chuỗi xuống, đồng thời gộp các bảng trùng nhau; việc này để lại cho ta $\{11, 00, 10, 01\}$. Một lần nữa lại có hai hạt chuỗi, và bước cuối cùng tạo ra BDD cần tìm:

![Công thức (6): BDD cho 1100100100001111](../../assets/vol4a/eq_7_1_4_6.png)
$$
\text{[BDD kích thước 9 cho } 1100100100001111\text{]} \tag{6}
$$

(Trong biểu đồ này và các biểu đồ khác ở dưới, để thuận tiện ta vẽ lặp lại các nút đích $\boxed{\bot}$ và $\boxed{\top}$ nhằm tránh các đường nối quá dài. Thực tế chỉ có một nút $\boxed{\bot}$ và một nút $\boxed{\top}$ hiện diện; vì vậy kích thước của (6) là $9$, chứ không phải $13$.)

Một độc giả tinh ý lúc này hẳn đang nghĩ, "Hay lắm, nhưng nhỡ BDD khổng lồ thì sao?" Quả thực, ta có thể dễ dàng xây dựng những hàm mà BDD của chúng lớn đến mức bất khả thi; ta sẽ nghiên cứu những trường hợp như vậy ở phần sau. Nhưng điều tuyệt vời là có rất nhiều hàm Boole mang tầm quan trọng thực tiễn lại hóa ra có giá trị $B(f)$ tương đối nhỏ. Vì vậy chúng ta sẽ tập trung vào các tin

<!-- [Vol. 4A | Book Page 206 | PDF Page 223] -->
<a id="page-206"></a>

tốt trước, tạm gác lại các tin xấu cho đến khi ta đã thấy rõ tại sao các BDD lại trở nên phổ biến đến vậy.

**Những ưu điểm của BDD.** Nếu $f(x) = f(x_1, \dots, x_n)$ là một hàm Boole có BDD tương đối nhỏ, ta có thể thực hiện nhiều việc một cách nhanh chóng và dễ dàng. Chẳng hạn:
- Ta có thể *tính giá trị* $f(x)$ trong nhiều nhất $n$ bước, với bất kỳ véctơ đầu vào cho trước nào $x = x_1 \dots x_n$, chỉ đơn giản bằng cách bắt đầu tại nút gốc và rẽ nhánh cho đến khi đi tới một nút đích.
- Ta có thể *tìm $x$ nhỏ nhất theo thứ tự từ điển* sao cho $f(x) = 1$, bằng cách bắt đầu tại gốc và lặp đi lặp lại việc đi theo nhánh $\text{LO}$ trừ phi nhánh đó dẫn trực tiếp tới $\boxed{\bot}$. Nghiệm tìm được chỉ có $x_j = 1$ khi nhánh $\text{HI}$ là bắt buộc phải đi tại nút $\textcircled{$j$}$. Ví dụ, thủ tục này cho ra $x_1 x_2 x_3 = 011$ trong BDD ở Hình 21, và $x_1 x_2 x_3 x_4 = 0000$ trong (6). (Nó định vị giá trị của $x$ tương ứng với chữ số $1$ ngoài cùng bên trái trong bảng chân trị của $f$.) Chỉ cần đến $n$ bước, bởi vì mọi nút nhánh đều tương ứng với một hạt chuỗi khác không; ta luôn có thể tìm được một đường đi xuống tới $\boxed{\top}$ mà không cần phải quay lui. Tất nhiên phương pháp này thất bại khi bản thân nút gốc là $\boxed{\bot}$. Nhưng điều đó chỉ xảy ra khi $f$ đồng nhất bằng không.
- Ta có thể *đếm số lượng nghiệm* của phương trình $f(x) = 1$, sử dụng Thuật toán C dưới đây. Thuật toán đó thực hiện $B(f)$ phép toán trên các số $n$-bit; vì vậy thời gian chạy của nó là $O(n B(f))$ trong trường hợp xấu nhất.
- Sau khi Thuật toán C đã thực hiện xong, ta có thể nhanh chóng *sinh các nghiệm ngẫu nhiên* của phương trình $f(x) = 1$, sao cho mọi nghiệm đều có xác suất được chọn bằng nhau.
- Ta cũng có thể *sinh tất cả các nghiệm $x$* của phương trình $f(x) = 1$. Thuật toán trong bài tập 16 thực hiện việc này trong $O(nN)$ bước khi có $N$ nghiệm.
- Ta có thể *giải bài toán quy hoạch tuyến tính Boole*: Tìm $x$ sao cho
$$
w_1 x_1 + \cdots + w_n x_n \text{ đạt cực đại,} \quad \text{với điều kiện } f(x_1, \dots, x_n) = 1, \tag{7}
$$
khi biết các hằng số $(w_1, \dots, w_n)$. Thuật toán B (dưới đây) thực hiện việc này trong $O(n + B(f))$ bước.
- Ta có thể *tính hàm sinh* $a_0 + a_1 z + \cdots + a_n z^n$, trong đó có $a_j$ nghiệm của $f(x_1, \dots, x_n) = 1$ thỏa mãn $x_1 + \cdots + x_n = j$. (Xem bài tập 25.)
- Ta có thể *tính đa thức độ tin cậy* (*reliability polynomial*) $F(p_1, \dots, p_n)$, tức là xác suất để $f(x_1, \dots, x_n) = 1$ khi mỗi $x_j$ được gán độc lập giá trị bằng $1$ với một xác suất cho trước $p_j$. Bài tập 26 thực hiện việc này trong $O(B(f))$ bước.

Hơn nữa, chúng ta sẽ thấy rằng các BDD có thể được kết hợp và sửa đổi một cách hiệu quả. Chẳng hạn, không khó để tạo lập các BDD cho $f(x_1, \dots, x_n) \wedge g(x_1, \dots, x_n)$ và $f(x_1, \dots, x_{j-1}, g(x_1, \dots, x_n), x_{j+1}, \dots, x_n)$ từ các BDD của $f$ và $g$.

Các thuật toán giải những bài toán cơ bản với BDD thường được mô tả dễ dàng nhất nếu ta giả sử rằng BDD được cho dưới dạng một danh sách tuần tự các lệnh rẽ nhánh $I_{s-1}, I_{s-2}, \dots, I_1, I_0$, trong đó mỗi $I_k$ có dạng $(\bar{v}_k?\, l_k \mathbin{:} h_k)$. Ví dụ, (6) có thể được biểu diễn dưới dạng một danh sách gồm $s = 9$ lệnh
$$
\begin{aligned}
I_8 &= (\bar{1}?\, 7 \mathbin{:} 6), &\qquad I_5 &= (\bar{3}?\, 1 \mathbin{:} 0), &\qquad I_2 &= (\bar{4}?\, 0 \mathbin{:} 1), \\
I_7 &= (\bar{2}?\, 5 \mathbin{:} 4), &\qquad I_4 &= (\bar{3}?\, 3 \mathbin{:} 2), &\qquad I_1 &= (\bar{5}?\, 1 \mathbin{:} 1), \\
I_6 &= (\bar{2}?\, 0 \mathbin{:} 1), &\qquad I_3 &= (\bar{4}?\, 1 \mathbin{:} 0), &\qquad I_0 &= (\bar{5}?\, 0 \mathbin{:} 0),
\end{aligned}
\tag{8}
$$
với $v_8 = 1$, $l_8 = 7$, $h_8 = 6$, $v_7 = 2$, $l_7 = 5$, $h_7 = 4$, $\dots$, $v_0 = 5$, $l_0 = h_0 = 0$. Tổng quát, lệnh ‘$(\bar{v}?\, l \mathbin{:} h)$’ có nghĩa là, "Nếu $x_v = 0$, chuyển tới $I_l$, ngược lại chuyển tới $I_h$,"

<!-- [Vol. 4A | Book Page 207 | PDF Page 224] -->
<a id="page-207"></a>

ngoại trừ hai trường hợp cuối $I_1$ và $I_0$ là đặc biệt. Ta đòi hỏi rằng các nhánh $\text{LO}$ và $\text{HI}$ là $l_k$ và $h_k$ phải thỏa mãn
$$
l_k < k, \qquad h_k < k, \qquad v_{l_k} > v_k, \quad \text{và} \quad v_{h_k} > v_k, \qquad \text{với } s > k \ge 2; \tag{9}
$$
nói cách khác, tất cả các nhánh đều đi xuống dưới, tới các biến có chỉ số lớn hơn. Nhưng các nút đích $\boxed{\top}$ và $\boxed{\bot}$ được biểu diễn bởi các lệnh giả $I_1$ và $I_0$, trong đó $l_k = h_k = k$ và "chỉ số biến" $v_k$ nhận giá trị bất khả thi là $n + 1$.

Các lệnh này có thể được đánh số theo bất kỳ cách nào tôn trọng thứ tự tôpô của BDD, như đòi hỏi bởi (9). Nút gốc phải tương ứng với $I_{s-1}$, và các nút đích phải tương ứng với $I_1$ và $I_0$, nhưng các số chỉ số khác không bị quy định cứng nhắc như vậy. Ví dụ, (6) cũng có thể được biểu diễn thành
$$
\begin{aligned}
I'_8 &= (\bar{1}?\, 7 \mathbin{:} 2), &\qquad I'_5 &= (\bar{4}?\, 0 \mathbin{:} 1), &\qquad I'_2 &= (\bar{2}?\, 0 \mathbin{:} 1), \\
I'_7 &= (\bar{2}?\, 4 \mathbin{:} 6), &\qquad I'_4 &= (\bar{3}?\, 1 \mathbin{:} 0), &\qquad I'_1 &= (\bar{5}?\, 1 \mathbin{:} 1), \\
I'_6 &= (\bar{3}?\, 3 \mathbin{:} 5), &\qquad I'_3 &= (\bar{4}?\, 1 \mathbin{:} 0), &\qquad I'_0 &= (\bar{5}?\, 0 \mathbin{:} 0),
\end{aligned}
\tag{10}
$$
và theo $46$ cách đẳng cấu khác nữa. Bên trong máy tính, BDD không nhất thiết phải thực sự xuất hiện ở các ô nhớ liên tiếp; ta có thể dễ dàng duyệt qua các nút của bất kỳ đồ thị có hướng không chu trình nào theo thứ tự tôpô, khi các nút được liên kết như trong (1). Nhưng ta sẽ hình dung rằng chúng đã được sắp xếp tuần tự như trong (8), để các thuật toán khác nhau trở nên dễ hiểu hơn.

Có một chi tiết kỹ thuật đáng lưu ý: Nếu $f(x) = 1$ với mọi $x$, sao cho BDD chỉ đơn giản là nút đích $\boxed{\top}$, ta đặt $s = 2$ trong cách biểu diễn tuần tự này. Ngược lại $s$ là kích thước của BDD. Khi đó nút gốc luôn được biểu diễn bởi $I_{s-1}$.

**Thuật toán C** (*Đếm số nghiệm*). Cho BDD của một hàm Boole $f(x) = f(x_1, \dots, x_n)$, được biểu diễn dưới dạng một dãy $I_{s-1}, \dots, I_0$ như đã mô tả ở trên, thuật toán này xác định $|f|$, số lượng véctơ nhị phân $x = x_1 \dots x_n$ sao cho $f(x) = 1$. Nó cũng tính bảng $c_0, c_1, \dots, c_{s-1}$, trong đó $c_k$ là số lượng chữ số $1$ trong hạt chuỗi tương ứng với $I_k$.

- **C1.** [Lặp theo $k$.] Đặt $c_0 \leftarrow 0$, $c_1 \leftarrow 1$, và thực hiện bước C2 với $k = 2, 3, \dots, s - 1$. Sau đó trả về kết quả $2^{v_{s-1}-1} c_{s-1}$.
- **C2.** [Tính $c_k$.] Đặt $l \leftarrow l_k$, $h \leftarrow h_k$, và $c_k \leftarrow 2^{v_l - v_k - 1} c_l + 2^{v_h - v_k - 1} c_h$. $\blacksquare$

Ví dụ, khi đầu vào là (8), thuật toán này tính
$$
c_2 \leftarrow 1,\ c_3 \leftarrow 1,\ c_4 \leftarrow 2,\ c_5 \leftarrow 2,\ c_6 \leftarrow 4,\ c_7 \leftarrow 4,\ c_8 \leftarrow 8;
$$
tổng số nghiệm của $f(x_1, x_2, x_3, x_4) = 1$ là $8$.

Các số nguyên $c_k$ trong Thuật toán C thỏa mãn
$$
0 \le c_k < 2^{n+1-v_k}, \qquad \text{với } 2 \le k < s, \tag{11}
$$
và cận trên này là tốt nhất có thể. Do đó số học đa độ chính xác (multiprecision arithmetic) có thể sẽ cần đến khi $n$ lớn. Nếu việc tốn thêm không gian lưu trữ cho độ chính xác cao gây khó khăn, ta có thể sử dụng số học modulo để thay thế, chạy thuật toán vài lần và tính $c_k \bmod p$ với các số nguyên tố độ chính xác đơn $p$ khác nhau; khi đó kết quả cuối cùng sẽ suy ra được nhờ thuật toán phần dư Trung Hoa, công thức 4.3.2–(24). Mặt khác, số học dấu phẩy động thường là đủ dùng trong thực tế.

<!-- [Vol. 4A | Book Page 208 | PDF Page 225] -->
<a id="page-208"></a>

Hãy xem xét một số ví dụ thú vị hơn (6). Các BDD

![Công thức (12): Các BDD cho Tập độc lập và Hạt nhân của chu trình C_6](../../assets/vol4a/eq_7_1_4_12.png)
$$
\text{[Các tập độc lập \qquad Chu trình } C_6 \text{ \qquad Các hạt nhân]} \tag{12}
$$
biểu diễn các hàm của sáu biến tương ứng với các tập con gồm các đỉnh trong đồ thị chu trình $C_6$. Trong cách thiết lập này, một véctơ như $x_1 \dots x_6 = 100110$ đại diện cho tập con $\{1, 4, 5\}$; véctơ $000000$ đại diện cho tập con rỗng; và cứ thế tiếp tục. Ở bên trái là BDD mà với nó ta có $f(x) = 1$ khi $x$ là *tập độc lập* (*independent*) trong $C_6$; ở bên phải là BDD cho các tập con độc lập *cực đại* (*maximal*), còn được gọi là các *hạt nhân* (*kernels*) của $C_6$ (xem bài tập 12). Tổng quát, các tập con độc lập của $C_n$ tương ứng với các cách sắp xếp các số $0$ và $1$ trên một vòng tròn có độ dài $n$, sao cho không có hai số $1$ nào đứng liền nhau; các hạt nhân tương ứng với những cách sắp xếp như vậy mà trong đó cũng không có ba số $0$ liên tiếp nào.

Thuật toán C trang trí một BDD bằng các số đếm $c_k$, tính từ dưới lên trên, trong đó $c_k$ là số cách đi từ nút $k$ tới $\boxed{\top}$ bằng cách chọn giá trị cho $x_l \dots x_n$, nếu $l$ là nhãn của nút $k$. Khi áp dụng thuật toán đó cho các BDD trong (12) ta thu được

![Công thức (13): Các BDD đã được trang trí bằng số đếm nghiệm](../../assets/vol4a/eq_7_1_4_13.png)
$$
\text{[Các BDD đã được trang trí cho các tập độc lập (18) và các hạt nhân (5) của } C_6\text{]}; \tag{13}
$$
do đó $C_6$ có $18$ tập độc lập và $5$ hạt nhân.

Những số đếm này giúp ta dễ dàng sinh các nghiệm *ngẫu nhiên* phân bố đều. Ví dụ, để lấy một véctơ tập độc lập ngẫu nhiên $x_1 \dots x_6$, ta biết rằng $13$ trong số các nghiệm ở BDD bên trái có $x_1 = 0$, trong khi $5$ nghiệm còn lại có $x_1 = 1$. Vì vậy ta đặt $x_1 \leftarrow 0$ với xác suất $13/18$, và đi theo nhánh $\text{LO}$; ngược lại ta đặt $x_1 \leftarrow 1$ và đi theo nhánh $\text{HI}$. Trong trường hợp sau, $x_1 = 1$ buộc $x_2 \leftarrow 0$, nhưng sau đó $x_3$ có thể đi theo nhánh nào cũng được.

Giả sử ta đã chọn đặt $x_1 \leftarrow 1$, $x_2 \leftarrow 0$, $x_3 \leftarrow 0$, và $x_4 \leftarrow 0$; trường hợp này xảy ra với xác suất $\frac{5}{18} \cdot \frac{5}{5} \cdot \frac{3}{5} \cdot \frac{2}{3} = \frac{2}{18}$. Khi đó có một nhánh đi từ $\textcircled{4}$ tới $\textcircled{6}$,

<!-- [Vol. 4A | Book Page 209 | PDF Page 226] -->
<a id="page-209"></a>

nên ta tung một đồng xu và gán cho $x_5$ một giá trị hoàn toàn ngẫu nhiên. Tổng quát, một nhánh đi từ $\textcircled{$i$}$ tới $\textcircled{$j$}$ có nghĩa là $j - i - 1$ bit trung gian $x_{i+1} \dots x_{j-1}$ cần nhận giá trị $0$ hoặc $1$ một cách độc lập với xác suất bằng nhau. Tương tự, một nhánh đi từ $\textcircled{$i$}$ tới $\boxed{\top}$ sẽ gán các giá trị ngẫu nhiên cho $x_{i+1} \dots x_n$.

Tất nhiên có những cách đơn giản hơn để thực hiện một phép chọn ngẫu nhiên giữa $18$ nghiệm của một bài toán tổ hợp. Hơn nữa, BDD ở bên phải trong (13) là một cách phức tạp đến ngượng ngùng chỉ để biểu diễn năm hạt nhân của $C_6$: Lẽ ra ta chỉ việc liệt kê thẳng chúng ra, $001001$, $010010$, $010101$, $100100$, $101010$! Nhưng vấn đề cốt lõi ở đây là cùng phương pháp này sẽ mang lại các tập độc lập và các hạt nhân của $C_n$ khi $n$ lớn hơn rất nhiều. Chẳng hạn, chu trình $100$ đỉnh $C_{100}$ có tới $1{,}630{,}580{,}875{,}002$ hạt nhân, thế nhưng BDD mô tả chúng chỉ có $855$ nút. Do đó chỉ cần một trăm bước đơn giản là sẽ sinh được một hạt nhân hoàn toàn ngẫu nhiên từ bộ sưu tập khổng lồ này.

**Quy hoạch Boole và xa hơn nữa.** Một thuật toán tính từ dưới lên tương tự như Thuật toán C cũng có khả năng tìm các nghiệm *có trọng số* tối ưu (7) cho phương trình Boole $f(x) = 1$. Ý tưởng cơ bản là ta dễ dàng suy ra được một nghiệm tối ưu cho bất kỳ hạt chuỗi nào của $f$, một khi ta đã biết các nghiệm tối ưu cho các hạt chuỗi $\text{LO}$ và $\text{HI}$ nằm ngay bên dưới nó.

**Thuật toán B** (*Các nghiệm có trọng số lớn nhất*). Giả sử $I_{s-1}, \dots, I_0$ là một dãy các lệnh rẽ nhánh biểu diễn BDD cho một hàm Boole $f$, giống như trong Thuật toán C, và giả sử $(w_1, \dots, w_n)$ là một dãy tùy ý gồm các trọng số nguyên. Thuật toán này tìm một véctơ nhị phân $x = x_1 \dots x_n$ sao cho $w_1 x_1 + \cdots + w_n x_n$ đạt cực đại, trên tất cả các $x$ thỏa mãn $f(x) = 1$. Ta giả sử rằng $s > 1$; nếu không thì $f(x)$ đồng nhất bằng $0$. Các véctơ nguyên phụ trợ $m_1 \dots m_{s-1}$ và $W_1 \dots W_{n+1}$ được sử dụng trong tính toán, cùng với một véctơ bit phụ trợ $t_2 \dots t_{s-1}$.

- **B1.** [Khởi tạo.] Đặt $W_{n+1} \leftarrow 0$ và $W_j \leftarrow W_{j+1} + \max(w_j, 0)$ với $n \ge j \ge 1$.
- **B2.** [Lặp theo $k$.] Đặt $m_1 \leftarrow 0$ và thực hiện bước B3 với $2 \le k < s$. Sau đó thực hiện bước B4.
- **B3.** [Xử lý $I_k$.] Đặt $v \leftarrow v_k$, $l \leftarrow l_k$, $h \leftarrow h_k$, $t_k \leftarrow 0$. Nếu $l \ne 0$, đặt $m_k \leftarrow m_l + W_{v+1} - W_{v_l}$. Sau đó nếu $h \ne 0$, tính $m \leftarrow m_h + W_{v+1} - W_{v_h} + w_v$; và nếu $l = 0$ hoặc $m > m_k$, đặt $m_k \leftarrow m$ và $t_k \leftarrow 1$.
- **B4.** [Tính các giá trị $x$.] Đặt $j \leftarrow 0$, $k \leftarrow s - 1$, và thực hiện các thao tác sau đây cho đến khi $j = n$: Trong khi $j < v_k - 1$, đặt $j \leftarrow j + 1$ và $x_j \leftarrow [w_j > 0]$; nếu $k > 1$, đặt $j \leftarrow j + 1$ và $x_j \leftarrow t_k$ và $k \leftarrow (t_k = 0?\, l_k \mathbin{:} h_k)$. $\blacksquare$

Một trường hợp đơn giản của thuật toán này được giải chi tiết trong bài tập 18. Bước B3 thực hiện các thao tác kỹ thuật trông có vẻ hơi đáng sợ, nhưng hiệu quả ròng của chúng chỉ đơn giản là tính
$$
m_k \leftarrow \max(m_l + W_{v+1} - W_{v_l},\, m_h + W_{v+1} - W_{v_h} + w_v), \tag{14}
$$
và ghi nhận vào $t_k$ xem $l$ hay $h$ tốt hơn. Thực tế, $v_l$ và $v_h$ thường đều bằng $v + 1$; khi đó phép tính chỉ đơn giản là đặt $m_k \leftarrow \max(m_l, m_h + w_v)$, tương ứng với hai trường hợp $x_v = 0$ và $x_v = 1$. Các chi tiết kỹ thuật phát sinh chỉ bởi vì ta muốn tránh truy xuất $m_0$, vốn bằng $-\infty$, và bởi vì $v_l$ hoặc $v_h$ có thể lớn hơn $v + 1$.

Với thuật toán này, chẳng hạn ta có thể nhanh chóng tìm được một tập hợp tối ưu gồm các đỉnh hạt nhân trong một chu trình $n$ đỉnh $C_n$, sử dụng các trọng số dựa trên dãy "Thue–Morse",
$$
w_j = (-1)^{\nu j}; \tag{15}
$$

<!-- [Vol. 4A | Book Page 210 | PDF Page 227] -->
<a id="page-210"></a>

ở đây $\nu j$ ký hiệu phép cộng ngang, công thức 7.1.3–(59). Nói cách khác, $w_j$ bằng $-1$ hoặc $+1$, tùy thuộc vào việc $j$ có tính chẵn lẻ là lẻ hay chẵn khi được biểu diễn dưới dạng số nhị phân. Giá trị cực đại của $w_1 x_1 + \cdots + w_n x_n$ đạt được khi số lượng các đỉnh chẵn $3, 5, 6, 9, 10, 12, 15, \dots$ vượt trội mạnh mẽ nhất so với số lượng các đỉnh lẻ $1, 2, 4, 7, 8, 11, 13, \dots$ xuất hiện trong một hạt nhân. Hóa ra là
$$
\begin{gathered}
\{1, 3, 6, 9, 12, 15, 18, 20, 23, 25, 27, 30, 33, 36, 39, 41, 43, 46, 48, \qquad \\
\qquad 51, 54, 57, 60, 63, 66, 68, 71, 73, 75, 78, 80, 83, 86, 89, 92, 95, 97, 99\}
\end{gathered}
\tag{16}
$$
là một hạt nhân tối ưu theo nghĩa này khi $n = 100$; chỉ có năm đỉnh mang tính lẻ, cụ thể là $\{1, 25, 41, 73, 97\}$, cần được đưa vào tập hợp gồm $38$ đỉnh này để thỏa mãn các điều kiện của hạt nhân, do đó $\max(w_1 x_1 + \cdots + w_{100} x_{100}) = 28$. Nhờ có Thuật toán B, chỉ vài nghìn lệnh máy tính là đủ để chọn ra (16) từ hơn một nghìn tỷ hạt nhân khả dĩ, bởi vì BDD cho tất cả các hạt nhân đó tình cờ lại rất nhỏ.

Những bài toán thuần khiết về mặt toán học liên quan đến các đối tượng tổ hợp như hạt nhân của chu trình cũng có thể được giải quyết hiệu quả bằng các kỹ thuật truyền thống hơn, dựa trên hệ thức truy hồi và quy nạp. Nhưng vẻ đẹp của các phương pháp BDD nằm ở chỗ chúng cũng áp dụng được cho những bài toán thực tế vốn không có bất kỳ cấu trúc thanh lịch nào. Ví dụ, hãy xét đồ thị gồm $49$ "bang hợp nhất" của Hoa Kỳ đã xuất hiện trong 7–(17) và 7–(61). Hàm Boole biểu diễn tất cả các tập độc lập cực đại của đồ thị đó (tất cả các hạt nhân) có một BDD kích thước $780$ bắt đầu như sau:

![Công thức (17): Phần trên của BDD cho các hạt nhân của đồ thị 49 bang Hoa Kỳ](../../assets/vol4a/eq_7_1_4_17.png)
$$
\text{[Các mức trên cùng của BDD 780 nút cho các hạt nhân của 49 bang Hoa Kỳ]} \tag{17}
$$

Thuật toán B nhanh chóng khám phá ra các hạt nhân có trọng số nhỏ nhất và lớn nhất sau đây, khi mỗi đỉnh bang chỉ đơn giản được gán trọng số theo tổng vị trí các chữ cái trong mã bưu chính của nó ($w_{\mathtt{CA}} = 3 + 1$, $w_{\mathtt{DC}} = 4 + 3$, $\dots$, $w_{\mathtt{WY}} = 23 + 25$):

![Công thức (18): Hạt nhân trọng số nhỏ nhất = 155 và Trọng số lớn nhất = 492](../../assets/vol4a/eq_7_1_4_18.png)
$$
\text{Trọng số nhỏ nhất} = 155 \qquad\qquad\qquad \text{Trọng số lớn nhất} = 492 \tag{18}
$$

Đồ thị này có $266{,}137$ hạt nhân; nhưng với Thuật toán B, ta không cần phải sinh ra tất cả chúng. Thực tế, ví dụ ở bên phải trong (18) cũng có thể thu được bằng một BDD nhỏ hơn có kích thước $428$, đặc trưng cho các *tập độc lập*, bởi vì tất cả các trọng số

<!-- [Vol. 4A | Book Page 211 | PDF Page 228] -->
<a id="page-211"></a>

đều dương. (Trong những trường hợp như vậy, một hạt nhân có trọng số lớn nhất cũng chính là một tập độc lập có trọng số lớn nhất.) Có tới $211{,}954{,}906$ tập độc lập trong đồ thị này, nhiều hơn rất nhiều so với số lượng hạt nhân; thế nhưng ta lại có thể tìm được một tập độc lập có trọng số lớn nhất nhanh hơn so với việc tìm một hạt nhân có trọng số lớn nhất, bởi vì BDD của nó nhỏ hơn.

![Hình 22a. Lưới P_3 \Box P_3.](../../assets/vol4a/fig_7_1_4_22a.png)
![Hình 22b. Một BDD cho các đồ thị con liên thông của P_3 \Box P_3.](../../assets/vol4a/fig_7_1_4_22b.png)

**Hình 22.** Lưới $P_3 \mathbin{\Box} P_3$, và một BDD cho các đồ thị con liên thông của nó.

Một loại BDD liên quan đến đồ thị hoàn toàn khác được thể hiện trong Hình 22. BDD này dựa trên lưới $3 \times 3$ là $P_3 \mathbin{\Box} P_3$; nó đặc trưng cho các tập hợp cạnh kết nối tất cả các đỉnh của lưới lại với nhau. Như vậy, nó là một hàm $f(x_{12}, x_{13}, \dots, x_{89})$ của mười hai cạnh $1\frac{\quad}{}2$, $1\frac{\quad}{}3$, $\dots$, $8\frac{\quad}{}9$ thay vì của chín đỉnh $\{1, \dots, 9\}$. Bài tập 55 mô tả một cách để xây dựng nó. Khi áp dụng Thuật toán C cho BDD này, thuật toán cho ta biết rằng có đúng $431$ trong số $2^{12} = 4096$ đồ thị con khung (spanning subgraphs) của $P_3 \mathbin{\Box} P_3$ là liên thông.

Một mở rộng trực tiếp của Thuật toán C (xem bài tập 25) sẽ làm mịn tổng số này và tính *hàm sinh* của các nghiệm đó, cụ thể là
$$
G(z) = \sum_x z^{\nu x} f(x) = 192 z^8 + 164 z^9 + 62 z^{10} + 12 z^{11} + z^{12}. \tag{19}
$$
Như vậy $P_3 \mathbin{\Box} P_3$ có $192$ cây khung, cộng thêm $164$ đồ thị con khung liên thông có chín cạnh, v.v. Bài tập 7.2.1.6–106(a) đưa ra một công thức cho số lượng cây khung trong $P_m \mathbin{\Box} P_n$ với $m$ và $n$ tổng quát; nhưng hàm sinh đầy đủ $G(z)$ chứa nhiều thông tin hơn đáng kể, và có lẽ nó không có công thức đơn giản nào trừ phi $\min(m, n)$ nhỏ.

Giả sử mỗi cạnh $u\frac{\quad}{}v$ có mặt với xác suất $p_{uv}$, độc lập với tất cả các cạnh khác của $P_3 \mathbin{\Box} P_3$. Xác suất để đồ thị con thu được liên thông là bao nhiêu? Đây chính là *đa thức độ tin cậy* (*reliability polynomial*), vốn còn được gọi bằng nhiều cái tên khác nhau bởi vì nó nảy sinh trong nhiều ứng dụng khác nhau. Tổng quát, như đã thảo luận trong bài tập 7.1.1–12, mọi hàm Boole $f(x_1, \dots, x_n)$ đều có một biểu diễn duy nhất dưới dạng một đa thức $F(x_1, \dots, x_n)$ với các tính chất:
- **i)** $F(x_1, \dots, x_n) = f(x_1, \dots, x_n)$ bất cứ khi nào mỗi $x_j$ bằng $0$ hoặc $1$;
- **ii)** $F(x_1, \dots, x_n)$ là đa tuyến tính (multilinear): Bậc của nó theo $x_j$ là $\le 1$ với mọi $j$.

Đa thức $F$ này có các hệ số nguyên và thỏa mãn hệ thức truy hồi cơ bản
$$
F(x_1, \dots, x_n) = (1 - x_1) F_0(x_2, \dots, x_n) + x_1 F_1(x_2, \dots, x_n), \tag{20}
$$
trong đó $F_0$ và $F_1$ là các biểu diễn đa tuyến tính nguyên của $f(0, x_2, \dots, x_n)$ và $f(1, x_2, \dots, x_n)$. Thật vậy, (20) chính là "quy luật khai triển" ("law of development") của George Boole.

Có hai điều quan trọng suy ra từ hệ thức truy hồi (20). Thứ nhất, $F$ chính xác là đa thức độ tin cậy $F(p_1, \dots, p_n)$ đã nhắc tới ở trên, bởi vì đa thức độ tin cậy

<!-- [Vol. 4A | Book Page 212 | PDF Page 229] -->
<a id="page-212"></a>

hiển nhiên thỏa mãn cùng hệ thức truy hồi đó. Thứ hai, $F$ dễ dàng được tính từ BDD của $f$, đi ngược từ dưới đáy lên trên và sử dụng (20) để tính độ tin cậy của từng hạt chuỗi. (Xem bài tập 26.)

Hàm liên thông cho một lưới $8 \times 8$ là $P_8 \mathbin{\Box} P_8$, tất nhiên, phức tạp hơn nhiều so với hàm cho $P_3 \mathbin{\Box} P_3$; nó là một hàm Boole của $112$ biến và BDD của nó có tới $43790$ nút, so với chỉ $37$ nút trong Hình 22. Tuy vậy, các tính toán với BDD này vẫn hoàn toàn khả thi, và chỉ trong một hoặc hai giây ta có thể tính được
$$
\begin{aligned}
G(z) &= 126231322912498539682594816 z^{63} \\
&\quad + 1006611140035411062600761344 z^{64} \\
&\quad + \cdots + 6212 z^{110} + 112 z^{111} + z^{112},
\end{aligned}
$$
cũng như xác suất liên thông $F(p)$ và đạo hàm $F'(p)$ của nó, khi mỗi cạnh có mặt với xác suất $p$ (xem bài tập 29):

![Công thức (21): Đồ thị của F(p) và F'(p) đối với P_8 \Box P_8](../../assets/vol4a/eq_7_1_4_21.png)
$$
F(p)\text{ và } F'(p) \text{ với } 0 \le p \le 1. \tag{21}
$$

**\*Một sự tổng quát hóa toàn diện.** Các Thuật toán B và C cùng những thuật toán quét BDD từ dưới lên mà ta vừa thảo luận thực chất là các trường hợp đặc biệt của một sơ đồ tổng quát hơn nhiều, có thể được khai thác theo nhiều cách bổ sung khác. Xét một đại số trừu tượng với hai toán tử hai ngôi có tính chất kết hợp $\circ$ và $\bullet$, thỏa mãn các luật phân phối
$$
\alpha \bullet (\beta \circ \gamma) = (\alpha \bullet \beta) \circ (\alpha \bullet \gamma), \qquad (\beta \circ \gamma) \bullet \alpha = (\beta \bullet \alpha) \circ (\gamma \bullet \alpha). \tag{22}
$$
Mọi hàm Boole $f(x_1, \dots, x_n)$ đều tương ứng với một *bảng chân trị khai triển đầy đủ* (*fully elaborated truth table*) liên quan đến các ký hiệu $\circ$, $\bullet$, $\bot$, và $\top$, cùng với $\bar{x}_j$ và $x_j$ với $1 \le j \le n$, theo một cách được hiểu rõ nhất bằng việc xét một ví dụ nhỏ: Khi $n = 2$ và khi bảng chân trị thông thường của $f$ là $0010$, bảng chân trị khai triển đầy đủ là
$$
(\bar{x}_1 \bullet \bar{x}_2 \bullet \bot) \circ (\bar{x}_1 \bullet x_2 \bullet \bot) \circ (x_1 \bullet \bar{x}_2 \bullet \top) \circ (x_1 \bullet x_2 \bullet \bot). \tag{23}
$$
Ý nghĩa của một biểu thức như vậy phụ thuộc vào ý nghĩa mà ta gán cho các ký hiệu $\circ$, $\bullet$, $\bot$, $\top$, và cho các literal $\bar{x}_j$ cùng $x_j$; nhưng bất kể biểu thức đó có ý nghĩa là gì, ta đều có thể tính nó trực tiếp từ BDD của $f$.

Ví dụ, hãy quay trở lại Hình 21, BDD của $\langle x_1 x_2 x_3 \rangle$. Dạng khai triển của các nút $\boxed{\bot}$ và $\boxed{\top}$ lần lượt là $\alpha_\bot = \bot$ và $\alpha_\top = \top$. Tiếp theo, dạng khai triển của $\textcircled{3}$ là $\alpha_3 = (\bar{x}_3 \bullet \alpha_\bot) \circ (x_3 \bullet \alpha_\top)$; dạng khai triển của các nút có nhãn $\textcircled{2}$ là $\alpha_2^l = (\bar{x}_2 \bullet (\bar{x}_3 \circ x_3) \bullet \alpha_\bot) \circ (x_2 \bullet \alpha_3)$ ở bên trái và $\alpha_2^r = (\bar{x}_2 \bullet \alpha_3) \circ (x_2 \bullet (\bar{x}_3 \circ x_3) \bullet \alpha_\top)$ ở bên phải; và dạng khai triển của nút $\textcircled{1}$ là $\alpha_1 = (\bar{x}_1 \bullet \alpha_2^l) \circ (x_1 \bullet \alpha_2^r)$. (Bài tập 31 thảo luận thủ tục tổng quát.) Khai triển các công thức này thông qua các luật phân phối (22) dẫn tới một dạng khai triển đầy đủ với $2^n = 8$ "số hạng":
$$
\begin{aligned}
\alpha_1 &= (\bar{x}_1 \bullet \bar{x}_2 \bullet \bar{x}_3 \bullet \bot) \circ (\bar{x}_1 \bullet \bar{x}_2 \bullet x_3 \bullet \bot) \circ (\bar{x}_1 \bullet x_2 \bullet \bar{x}_3 \bullet \bot) \circ (\bar{x}_1 \bullet x_2 \bullet x_3 \bullet \top) \\
&\quad \circ (x_1 \bullet \bar{x}_2 \bullet \bar{x}_3 \bullet \bot) \circ (x_1 \bullet \bar{x}_2 \bullet x_3 \bullet \top) \circ (x_1 \bullet x_2 \bullet \bar{x}_3 \bullet \top) \circ (x_1 \bullet x_2 \bullet x_3 \bullet \top).
\end{aligned}
\tag{24}
$$

<!-- [Vol. 4A | Book Page 213 | PDF Page 230] -->
<a id="page-213"></a>

Thuật toán C là trường hợp đặc biệt trong đó ‘$\circ$’ là phép cộng, ‘$\bullet$’ là phép nhân, ‘$\bot$’ là $0$, ‘$\top$’ là $1$, ‘$\bar{x}_j$’ là $1$, và ‘$x_j$’ cũng là $1$. Thuật toán B nảy sinh khi ‘$\circ$’ là *toán tử lấy cực đại* ($\max$) và ‘$\bullet$’ là phép cộng; các luật phân phối
$$
\alpha + \max(\beta, \gamma) = \max(\alpha + \beta, \alpha + \gamma), \quad \max(\beta, \gamma) + \alpha = \max(\beta + \alpha, \gamma + \alpha) \tag{25}
$$
dễ dàng được kiểm chứng. Ta diễn giải ‘$\bot$’ là $-\infty$, ‘$\top$’ là $0$, ‘$\bar{x}_j$’ là $0$, và ‘$x_j$’ là $w_j$. Khi đó, chẳng hạn, (24) trở thành
$$
\max(-\infty, -\infty, -\infty, w_2 + w_3, -\infty, w_1 + w_3, w_1 + w_2, w_1 + w_2 + w_3);
$$
và tổng quát, dạng khai triển đầy đủ dưới cách diễn giải này tương đương với biểu thức $\max\{w_1 x_1 + \cdots + w_n x_n \mid f(x_1, \dots, x_n) = 1\}$.

**Các hàm thân thiện.** Nhiều họ hàm số được biết là có BDD với kích thước vừa phải. Ví dụ, nếu $f$ là một hàm đối xứng của $n$ biến, rất dễ thấy rằng $B(f) = O(n^2)$. Thật vậy, khi $n = 5$ ta có thể bắt đầu với mẫu hình tam giác

![Công thức (26): Mẫu hình tam giác cho hàm đối xứng của 5 biến](../../assets/vol4a/eq_7_1_4_26.png)
$$
\text{[Đồ thị dag hình tam giác cho hàm đối xứng của } n = 5 \text{ biến, } \nu = 0, 1, 2, 3, 4, 5\text{]} \tag{26}
$$
và gán các nút lá thành $\boxed{\bot}$ hoặc $\boxed{\top}$ tùy thuộc vào các giá trị tương ứng của $f$ khi giá trị của $\nu x = x_1 + \cdots + x_5$ bằng $0, 1, 2, 3, 4,$ hoặc $5$. Sau đó ta có thể loại bỏ các nút dư thừa hoặc tương đương, luôn thu được một BDD có kích thước bằng $\binom{n+1}{2} + 2$ hoặc nhỏ hơn.

Giả sử ta lấy một hàm bất kỳ $f(x_1, \dots, x_n)$ và cho hai biến kề nhau bằng nhau:
$$
g(x_1, \dots, x_n) = f(x_1, \dots, x_{k-1}, x_k, x_k, x_{k+2}, \dots, x_n). \tag{27}
$$
Bài tập 40 chứng minh rằng $B(g) \le B(f)$. Và bằng cách lặp lại quá trình cô đọng (condensation) này, ta thấy rằng một hàm như $f(x_1, x_1, x_3, x_3, x_3, x_6)$ có BDD nhỏ bất cứ khi nào $B(f)$ nhỏ. Nói riêng, hàm ngưỡng $[2x_1 + 3x_3 + x_6 \ge t]$ ắt phải có một BDD nhỏ với mọi giá trị của $t$, bởi vì nó là một phiên bản cô đọng của hàm đối xứng $f(x_1, \dots, x_6) = [x_1 + \cdots + x_6 \ge t]$. Lập luận này chỉ ra rằng *bất kỳ* hàm ngưỡng nào có các trọng số nguyên không âm,
$$
f(x_1, x_2, \dots, x_n) = [w_1 x_1 + w_2 x_2 + \cdots + w_n x_n \ge t], \tag{28}
$$
đều có thể thu được bằng cách cô đọng một hàm đối xứng của $w_1 + w_2 + \cdots + w_n$ biến, vì vậy kích thước BDD của nó là $O(w_1 + w_2 + \cdots + w_n)^2$.

Các hàm ngưỡng thường hóa ra vẫn dễ xử lý ngay cả khi các trọng số tăng theo hàm mũ. Ví dụ, giả sử $t = (t_1 t_2 \dots t_n)_2$ và xét
$$
f_t(x_1, x_2, \dots, x_n) = [2^{n-1} x_1 + 2^{n-2} x_2 + \cdots + x_n \ge t]. \tag{29}
$$

<!-- [Vol. 4A | Book Page 214 | PDF Page 231] -->
<a id="page-214"></a>

Hàm này đúng khi và chỉ khi xâu nhị phân $x_1 x_2 \dots x_n$ lớn hơn hoặc bằng $t_1 t_2 \dots t_n$ theo thứ tự từ điển, và BDD của nó luôn có đúng $n + 2$ nút khi $t_n = 1$. (Xem bài tập 170.)

Một loại hàm khác có BDD nhỏ là bộ dồn kênh (multiplexer) $2^m$-đường của công thức 7.1.2–(31), một hàm của $n = m + 2^m$ biến:
$$
M_m(x_1, \dots, x_m; x_{m+1}, \dots, x_n) = x_{m+1+(x_1 \dots x_m)_2}. \tag{30}
$$
BDD của nó bắt đầu với $2^{k-1}$ nút nhánh $\textcircled{$k$}$ với $1 \le k \le m$. Nhưng bên dưới cây nhị phân đầy đủ đó, chỉ có đúng một nút $\textcircled{$k$}$ cho mỗi biến $x_k$ nằm trong khối biến chính với $m < k \le n$. Do đó $B(M_m) = 1 + 2 + \cdots + 2^{m-1} + 2^m + 2 = 2^{m+1} + 1 < 2n$.

Một mô hình tính toán mạng tuyến tính, được minh họa trong Hình 23, giúp làm sáng tỏ những trường hợp mà ở đó BDD đặc biệt hiệu quả. Xét một cách bố trí gồm các mô-đun tính toán $M_1, M_2, \dots, M_n$, trong đó biến Boole $x_k$ là đầu vào của mô-đun $M_k$; ngoài ra còn có các dây dẫn nối giữa các mô-đun kề nhau, mỗi dây mang một tín hiệu Boole, với $a_k$ dây đi từ $M_k$ sang $M_{k+1}$ và $b_k$ dây đi từ $M_{k+1}$ sang $M_k$ với $1 \le k \le n$. Một dây đặc biệt đi ra từ $M_n$ chứa đầu ra của hàm, $f(x_1, \dots, x_n)$. Ta định nghĩa $a_0 = b_0 = b_n = 0$ và $a_n = 1$, sao cho mô-đun $M_k$ có đúng $c_k = 1 + a_{k-1} + b_k$ cổng vào và đúng $d_k = a_k + b_{k-1}$ cổng ra với mỗi $k$. Nó tính $d_k$ hàm Boole từ $c_k$ đầu vào của nó.

Các hàm riêng lẻ được tính bởi mỗi mô-đun có thể phức tạp tùy ý, nhưng chúng phải *xác định tốt* (*well defined*) theo nghĩa là các giá trị chung của chúng hoàn toàn được xác định bởi các biến $x$: Mọi cách chọn $(x_1, \dots, x_n)$ phải dẫn tới đúng một cách thiết lập các tín hiệu trên tất cả các dây dẫn, nhất quán với tất cả các hàm đã cho.

**Định lý M.** *Nếu $f$ có thể được tính bởi một mạng như vậy, thì $B(f) \le \sum_{k=0}^n 2^{a_k 2^{b_k}}$.*

*Chứng minh.* Ta sẽ chỉ ra rằng BDD của $f$ có nhiều nhất $2^{a_{k-1} 2^{b_{k-1}}}$ nút nhánh $\textcircled{$k$}$, với $1 \le k \le n$. Điều này là hiển nhiên nếu $b_{k-1} = 0$, bởi vì có nhiều nhất $2^{a_{k-1}}$ hàm con khả dĩ khi $x_1$ đến $x_{k-1}$ nhận bất kỳ bộ giá trị cho trước nào. Vì vậy ta sẽ chỉ ra rằng mọi mạng có $a_{k-1}$ dây đi xuôi và $b_{k-1}$ dây đi ngược giữa $M_{k-1}$ và $M_k$ đều có thể được thay thế bằng một mạng tương đương có $a_{k-1} 2^{b_{k-1}}$ dây đi xuôi và không có dây nào chạy ngược.

Để thuận tiện, hãy xét trường hợp $k = 4$ trong Hình 23, với $a_3 = 4$ và $b_3 = 2$; ta muốn thay thế $6$ dây đó bằng $16$ dây chỉ chạy xuôi. Giả sử Alice phụ trách $M_3$ còn Bob phụ trách $M_4$. Alice gửi một tín hiệu $4$-bit, $a$, cho Bob trong khi anh gửi một tín hiệu $2$-bit, $b$, cho cô. Chính xác hơn, với bất kỳ bộ giá trị cố định nào của $(x_1, \dots, x_n)$, Alice tính một hàm $A$ nào đó và Bob tính một hàm $B$, trong đó
$$
A(b) = a \qquad \text{và} \qquad B(a) = b. \tag{31}
$$
Hàm $A$ của Alice phụ thuộc vào $(x_1, x_2, x_3)$, nên Bob không biết nó là gì; hàm $B$ của Bob, tương tự, không được Alice biết, vì nó phụ thuộc vào $(x_4, \dots, x_n)$. Nhưng những hàm chưa biết đó có tính chất then chốt là, với mọi cách chọn $(x_1, \dots, x_n)$, luôn có đúng một nghiệm $(a, b)$ cho hệ phương trình (31).

<!-- [Vol. 4A | Book Page 215 | PDF Page 232] -->
<a id="page-215"></a>

![Hình 23. Một mạng tổng quát gồm các mô-đun Boole mà Định lý M nghiệm đúng.](../../assets/vol4a/fig_7_1_4_23.png)

**Hình 23.** Một mạng tổng quát gồm các mô-đun Boole mà Định lý M nghiệm đúng.

Vì vậy Alice thay đổi hành vi của mô-đun $M_3$: Cô gửi cho Bob *bốn* giá trị $4$-bit, $A(00)$, $A(01)$, $A(10)$, và $A(11)$, qua đó tiết lộ hàm $A$ của mình. Và Bob thay đổi hành vi của $M_4$: Thay vì gửi lại bất kỳ tín hiệu phản hồi nào, anh nhìn vào bốn giá trị đó, cùng với các đầu vào khác của mình (cụ thể là $x_4$ và $b_4$ bit nhận được từ $M_5$), rồi tìm ra cặp $a$ và $b$ duy nhất giải được (31). Mô-đun mới của anh sử dụng giá trị $a$ này để tính $a_4$ bit mà anh xuất sang cho $M_5$. $\blacksquare$

Định lý M nói rằng kích thước BDD sẽ tương đối nhỏ nếu ta có thể xây dựng được một mạng như vậy với các giá trị $a_k$ và $b_k$ nhỏ. Thật vậy, $B(f)$ sẽ là $O(n)$ nếu các $a$ và $b$ bị chặn, mặc dù hằng số tỷ lệ có thể rất lớn. Hãy làm một ví dụ bằng cách xét *hàm ba-số-1-liên-tiếp* (*three-in-a-row function*),
$$
f(x_1, \dots, x_n) = x_1 x_2 x_3 \vee x_2 x_3 x_4 \vee \cdots \vee x_{n-2} x_{n-1} x_n \vee x_{n-1} x_n x_1 \vee x_n x_1 x_2, \tag{32}
$$
nhận giá trị đúng khi và chỉ khi một vòng cổ hình tròn được gán nhãn bằng các bit $x_1, \dots, x_n$ có ba chữ số $1$ liên tiếp. Một cách để cài đặt nó thông qua các mô-đun Boole là cung cấp cho $M_k$ ba đầu vào $(u_k, v_k, w_k)$ từ $M_{k-1}$ và hai đầu vào $(y_k, z_k)$ từ $M_{k+1}$, trong đó
$$
\begin{gathered}
u_k = x_{k-1}, \quad v_k = x_{k-2} x_{k-1}, \quad w_k = x_{n-1} x_n x_1 \vee \cdots \vee x_{k-3} x_{k-2} x_{k-1}; \\
y_k = x_n, \quad z_k = x_{n-1} x_n.
\end{gathered}
\tag{33}
$$
Ở đây các chỉ số dưới được lấy theo modulo $n$, và những điều chỉnh thích hợp được thực hiện ở đầu bên trái hoặc đầu bên phải khi $k = 1$ hoặc $k \ge n - 1$. Khi đó $M_k$ tính các hàm
$$
u_{k+1} = x_k, \quad v_{k+1} = u_k x_k, \quad w_{k+1} = w_k \vee v_k x_k, \quad y_{k-1} = y_k, \quad z_{k-1} = z_k \tag{34}
$$
với hầu hết các giá trị của $k$; bài tập 45 trình bày chi tiết. Với cách xây dựng này ta có $a_k \le 3$ và $b_k \le 2$ với mọi $k$, do đó Định lý M cho ta biết rằng $B(f) \le 2^{12} n = 4096n$. Trên thực tế, sự thật còn ngọt ngào hơn nhiều: $B(f)$ thực ra $< 9n$ (xem bài tập 46).

**Các BDD dùng chung (Shared BDDs).** Ta thường muốn xử lý nhiều hàm Boole cùng một lúc, và các hàm có liên quan với nhau thường có chung các hàm con. Trong những trường hợp như vậy ta có thể làm việc với "cơ sở BDD" ("BDD base") cho $\{f_1(x_1, \dots, x_n), \dots, f_m(x_1, \dots, x_n)\}$, là một đồ thị có hướng không chu trình chứa một nút cho mỗi hạt chuỗi xuất hiện bên trong bảng chân trị của bất kỳ hàm nào trong số đó. Cơ sở BDD cũng có $m$ "con trỏ gốc", $F_j$, mỗi con trỏ ứng với một hàm $f_j$; khi đó BDD của $f_j$ là tập hợp tất cả các nút đi tới được từ nút $F_j$. Lưu ý rằng bản thân nút $F_j$ đi tới được từ nút $F_i$ khi và chỉ khi $f_j$ là một hàm con của $f_i$.

Ví dụ, xét bài toán tính $n + 1$ bit của tổng hai số $n$-bit,
$$
(f_{n+1} f_n f_{n-1} \dots f_1)_2 = (x_1 x_3 \dots x_{2n-1})_2 + (x_2 x_4 \dots x_{2n})_2. \tag{35}
$$

<!-- [Vol. 4A | Book Page 216 | PDF Page 233] -->
<a id="page-216"></a>

Cơ sở BDD cho $n + 1$ bit đó trông như thế này khi $n = 4$:

![Công thức (36): Cơ sở BDD cho phép cộng nhị phân 4-bit](../../assets/vol4a/eq_7_1_4_36.png)
$$
\begin{array}{r}
x_1 x_3 x_5 x_7 \\
+\ x_2 x_4 x_6 x_8 \\
\hline
f_5 f_4 f_3 f_2 f_1
\end{array}
\qquad \text{[Cơ sở BDD với các con trỏ gốc } F_5, F_4, F_3, F_2, F_1\text{]} \tag{36}
$$

Cách ta đánh số các biến $x$ trong (35) đóng vai trò rất quan trọng ở đây (xem bài tập 51). Tổng quát có đúng $B(f_1, \dots, f_{n+1}) = 9n - 5$ nút, khi $n > 1$. Nút nằm ngay bên trái của $F_j$, với $1 \le j \le n$, biểu diễn hàm con cho *bit nhớ* (*carry*) $c_j$ đi ra từ vị trí bit thứ $j$ tính từ bên phải; nút nằm ngay bên phải của $F_j$ biểu diễn phần bù của bit nhớ đó, $\bar{c}_j$; và nút $F_{n+1}$ biểu diễn bit nhớ cuối cùng $c_n$.

**Các phép toán trên BDD.** Nãy giờ chúng ta đã bàn về rất nhiều việc có thể làm khi một BDD được cho trước. Nhưng ngay từ đầu làm thế nào để ta đưa được một BDD vào trong máy tính?

Một cách là bắt đầu với một biểu đồ quyết định nhị phân có thứ tự chẳng hạn như (26) hoặc ví dụ ở bên phải trong (2), rồi rút gọn nó để nó trở thành một BDD thực thụ. Thuật toán sau đây, dựa trên ý tưởng của D. Sieling và I. Wegener [*Information Processing Letters* **48** (1993), 139–144], chỉ ra rằng một biểu đồ quyết định nhị phân $N$ nút tùy ý có các nhánh đã được sắp thứ tự đúng đắn có thể được rút gọn thành một BDD trong $O(N + n)$ bước khi có $n$ biến.

Tất nhiên ta cần thêm một chút không gian bộ nhớ để quyết định xem hai nút có tương đương với nhau hay không, khi thực hiện một phép rút gọn như vậy. Việc chỉ có ba trường $(\mathtt{V}, \mathtt{LO}, \mathtt{HI})$ trong mỗi nút, như ở (1), sẽ không cho ta chút không gian nào để xoay xở. May mắn thay, chỉ cần thêm một trường có kích thước bằng con trỏ, gọi là $\mathtt{AUX}$, cùng với hai bit trạng thái bổ sung. Để thuận tiện, ta sẽ giả sử rằng các bit trạng thái hiện diện ngầm định trong *dấu* của hai trường $\mathtt{LO}$ và $\mathtt{AUX}$, sao cho thuật toán chỉ cần làm việc với bốn trường: $(\mathtt{V}, \mathtt{LO}, \mathtt{HI}, \mathtt{AUX})$. Việc bit dấu bị trưng dụng đồng nghĩa với việc một trường $\mathtt{LO}$ $28$-bit sẽ chỉ chứa được tối đa $2^{27}$ nút — khoảng $134$ triệu — thay vì $2^{28}$. (Trên một máy tính như MMIX, ta có thể muốn giả sử rằng mọi địa chỉ nút đều là số chẵn, và cộng thêm $1$ vào một trường thay vì lấy phần bù bit của nó như cách làm ở đây.)

**Thuật toán R** (*Rút gọn thành một BDD*). Cho một biểu đồ quyết định nhị phân có thứ tự nhưng không nhất thiết đã rút gọn, thuật toán này biến đổi nó thành một BDD hợp lệ bằng cách loại bỏ các nút không cần thiết và định tuyến lại tất cả các con trỏ một cách thích hợp. Mỗi nút được giả sử là có bốn trường $(\mathtt{V}, \mathtt{LO}, \mathtt{HI}, \mathtt{AUX})$ như đã mô tả ở trên, và $\mathtt{ROOT}$ trỏ tới nút trên cùng của biểu đồ. Các trường $\mathtt{AUX}$ ban đầu không quan trọng, ngoại trừ việc chúng phải không âm; chúng sẽ lại không âm khi kết thúc quy trình. Tất cả các nút bị xóa đều được đẩy vào một ngăn xếp có địa chỉ tại $\mathtt{AVAIL}$, được liên kết với nhau qua các trường $\mathtt{HI}$ của các nút trong đó. (Các trường $\mathtt{LO}$ của những nút này sẽ mang dấu âm; phần bù của chúng trỏ tới các nút tương đương *không* bị xóa.)

<!-- [Vol. 4A | Book Page 217 | PDF Page 234] -->
<a id="page-217"></a>

Các trường $\mathtt{V}$ của các nút nhánh được giả sử là chạy từ $\mathtt{V(ROOT)}$ lên tới $v_{\max}$, theo thứ tự tăng dần từ trên xuống dưới trong đồ thị dag đã cho. Các nút đích $\boxed{\bot}$ và $\boxed{\top}$ được giả sử lần lượt là nút $0$ và nút $1$, với các trường $\mathtt{LO}$ và $\mathtt{HI}$ không âm. Chúng không bao giờ bị xóa; thực tế, chúng được giữ nguyên không đụng chạm tới ngoại trừ trường $\mathtt{AUX}$ của chúng. Một mảng phụ trợ gồm các con trỏ, $\mathtt{HEAD}[v]$ với $\mathtt{V(ROOT)} \le v \le v_{\max}$, được sử dụng để tạo các danh sách tạm thời chứa tất cả các nút có cùng một giá trị $\mathtt{V}$ cho trước.

- **R1.** [Khởi tạo.] Kết thúc ngay lập tức nếu $\mathtt{ROOT} \le 1$. Ngược lại, đặt $\mathtt{AUX}(0) \leftarrow \mathtt{AUX}(1) \leftarrow \mathtt{AUX(ROOT)} \leftarrow -1$, và $\mathtt{HEAD}[v] \leftarrow -1$ với $\mathtt{V(ROOT)} \le v \le v_{\max}$. (Ta sử dụng sự kiện $-1 = {\sim}0$ là phần bù theo bit của $0$.) Sau đó đặt $s \leftarrow \mathtt{ROOT}$ và thực hiện các thao tác sau đây trong khi $s \ne 0$:
  > Đặt $p \leftarrow s$, $s \leftarrow {\sim}\mathtt{AUX}(p)$, $\mathtt{AUX}(p) \leftarrow \mathtt{HEAD}[\mathtt{V}(p)]$, $\mathtt{HEAD}[\mathtt{V}(p)] \leftarrow {\sim}p$.
  > Nếu $\mathtt{AUX}(\mathtt{LO}(p)) \ge 0$, đặt $\mathtt{AUX}(\mathtt{LO}(p)) \leftarrow {\sim}s$ và $s \leftarrow \mathtt{LO}(p)$.
  > Nếu $\mathtt{AUX}(\mathtt{HI}(p)) \ge 0$, đặt $\mathtt{AUX}(\mathtt{HI}(p)) \leftarrow {\sim}s$ và $s \leftarrow \mathtt{HI}(p)$.

  (Về bản chất ta vừa thực hiện một phép tìm kiếm theo chiều sâu trên dag, đánh dấu tạm thời tất cả các nút đi tới được từ $\mathtt{ROOT}$ bằng cách làm cho trường $\mathtt{AUX}$ của chúng mang dấu âm.)
- **R2.** [Lặp theo $v$.] Đặt $\mathtt{AUX}(0) \leftarrow \mathtt{AUX}(1) \leftarrow 0$, và $v \leftarrow v_{\max}$.
- **R3.** [Sắp xếp theo thùng (Bucket sort).] (Tại thời điểm này tất cả các nút còn lại có trường $\mathtt{V}$ lớn hơn $v$ đã được rút gọn đúng đắn, và các trường $\mathtt{AUX}$ của chúng đều không âm.) Đặt $p \leftarrow {\sim}\mathtt{HEAD}[v]$, $s \leftarrow 0$, và thực hiện các bước sau đây trong khi $p \ne 0$:
  > Đặt $p' \leftarrow {\sim}\mathtt{AUX}(p)$.
  > Đặt $q \leftarrow \mathtt{HI}(p)$; nếu $\mathtt{LO}(q) < 0$, đặt $\mathtt{HI}(p) \leftarrow {\sim}\mathtt{LO}(q)$.
  > Đặt $q \leftarrow \mathtt{LO}(p)$; nếu $\mathtt{LO}(q) < 0$, đặt $\mathtt{LO}(p) \leftarrow {\sim}\mathtt{LO}(q)$ và $q \leftarrow \mathtt{LO}(p)$.
  > Nếu $q = \mathtt{HI}(p)$, đặt $\mathtt{LO}(p) \leftarrow {\sim}q$, $\mathtt{HI}(p) \leftarrow \mathtt{AVAIL}$, $\mathtt{AUX}(p) \leftarrow 0$, $\mathtt{AVAIL} \leftarrow p$;
  > ngược lại nếu $\mathtt{AUX}(q) \ge 0$, đặt $\mathtt{AUX}(p) \leftarrow s$, $s \leftarrow {\sim}q$, và $\mathtt{AUX}(q) \leftarrow {\sim}p$;
  > ngược lại đặt $\mathtt{AUX}(p) \leftarrow \mathtt{AUX}({\sim}\mathtt{AUX}(q))$ và $\mathtt{AUX}({\sim}\mathtt{AUX}(q)) \leftarrow p$.
  > Sau đó đặt $p \leftarrow p'$.
- **R4.** [Dọn dẹp.] (Các nút có $\mathtt{LO} = x \ne \mathtt{HI}$ giờ đây đã được liên kết với nhau thông qua các trường $\mathtt{AUX}$ của chúng, bắt đầu bằng ${\sim}\mathtt{AUX}(x)$.) Đặt $r \leftarrow {\sim}s$, $s \leftarrow 0$, và thực hiện các thao tác sau trong khi $r \ge 0$:
  > Đặt $q \leftarrow {\sim}\mathtt{AUX}(r)$ và $\mathtt{AUX}(r) \leftarrow 0$.
  > Nếu $s = 0$ đặt $s \leftarrow q$; ngược lại đặt $\mathtt{AUX}(p) \leftarrow q$.
  > Đặt $p \leftarrow q$; sau đó trong khi $\mathtt{AUX}(p) > 0$, đặt $p \leftarrow \mathtt{AUX}(p)$.
  > Đặt $r \leftarrow {\sim}\mathtt{AUX}(p)$.
- **R5.** [Lặp theo $p$.] Đặt $p \leftarrow s$. Chuyển sang bước R9 nếu $p = 0$. Ngược lại đặt $q \leftarrow p$.
- **R6.** [Kiểm tra một thùng.] Đặt $s \leftarrow \mathtt{LO}(p)$. (Tại thời điểm này $p = q$.)
- **R7.** [Loại bỏ các bản trùng lặp.] Đặt $r \leftarrow \mathtt{HI}(q)$. Nếu $\mathtt{AUX}(r) \ge 0$, đặt $\mathtt{AUX}(r) \leftarrow {\sim}q$; ngược lại đặt $\mathtt{LO}(q) \leftarrow \mathtt{AUX}(r)$, $\mathtt{HI}(q) \leftarrow \mathtt{AVAIL}$, và $\mathtt{AVAIL} \leftarrow q$. Sau đó đặt $q \leftarrow \mathtt{AUX}(q)$. Nếu $q \ne 0$ và $\mathtt{LO}(q) = s$, lặp lại bước R7.
- **R8.** [Dọn dẹp lần nữa.] Nếu $\mathtt{LO}(p) \ge 0$, đặt $\mathtt{AUX}(\mathtt{HI}(p)) \leftarrow 0$. Sau đó đặt $p \leftarrow \mathtt{AUX}(p)$, và lặp lại bước R8 cho đến khi $p = q$.
- **R9.** [Hoàn tất?] Nếu $p \ne 0$, quay lại bước R6. Ngược lại, nếu $v > \mathtt{V(ROOT)}$, đặt $v \leftarrow v - 1$ và quay lại bước R3. Ngược lại, nếu $\mathtt{LO(ROOT)} < 0$, đặt $\mathtt{ROOT} \leftarrow {\sim}\mathtt{LO(ROOT)}$. $\blacksquare$


<!-- [Vol. 4A | Book Page 218 | PDF Page 235] -->
<a id="page-218"></a>

Các thao tác liên kết tinh vi của Thuật toán R dễ lập trình hơn là giải thích bằng lời, nhưng chúng rất giàu tính gợi mở và thực sự không khó. Độc giả được khuyến khích tự mình chạy thử qua ví dụ trong bài tập 53.

Thuật toán R cũng có thể được sử dụng để tính BDD cho bất kỳ *thu hẹp* (*restriction*) nào của một hàm cho trước, cụ thể là cho bất kỳ hàm nào thu được bằng cách "hàn cứng" ("hardwiring") một hoặc nhiều biến vào một giá trị hằng. Ý tưởng là thực hiện thêm một chút công việc giữa hai bước R1 và R2, đặt $\mathtt{HI}(p) \leftarrow \mathtt{LO}(p)$ nếu biến $\mathtt{V}(p)$ được ấn định cố định bằng $0$, hoặc $\mathtt{LO}(p) \leftarrow \mathtt{HI}(p)$ nếu $\mathtt{V}(p)$ được cố định bằng $1$. Ta cũng cần thu hồi tái sử dụng tất cả các nút trở nên không thể đi tới được sau khi thu hẹp. Bài tập 57 trình bày chi tiết quy trình này.

**Tổng hợp các BDD (Synthesis of BDDs).** Giờ đây chúng ta đã sẵn sàng cho thuật toán quan trọng nhất trên các biểu đồ quyết định nhị phân, lấy BDD của một hàm, $f$, và kết hợp nó với BDD của một hàm khác, $g$, nhằm thu được BDD cho những hàm tiếp theo chẳng hạn như $f \wedge g$ hoặc $f \oplus g$. Các phép toán tổng hợp thuộc loại này là phương thức chủ yếu để xây dựng các BDD cho những hàm phức tạp, và việc chúng có thể được thực hiện một cách hiệu quả chính là lý do chính khiến cấu trúc dữ liệu BDD trở nên phổ biến. Chúng ta sẽ thảo luận một vài cách tiếp cận cho bài toán tổng hợp, bắt đầu bằng một phương pháp đơn giản rồi sau đó tăng tốc nó theo nhiều cách khác nhau.

Khái niệm cơ bản nằm dưới phép tổng hợp là một phép toán tích trên các cấu trúc BDD mà ta sẽ gọi là *phép hòa trộn* (*melding*). Giả sử $\alpha = (v, l, h)$ và $\alpha' = (v', l', h')$ là các nút BDD, mỗi nút chứa chỉ số của một biến cùng với các con trỏ $\text{LO}$ và $\text{HI}$. "Hòa trộn" của $\alpha$ và $\alpha'$, viết là $\alpha \diamond \alpha'$, được định nghĩa như sau khi $\alpha$ và $\alpha'$ không đồng thời là nút đích:
$$
\alpha \diamond \alpha' = \begin{cases}
(v,\, l \diamond l',\, h \diamond h'), & \text{nếu } v = v'; \\
(v,\, l \diamond \alpha',\, h \diamond \alpha'), & \text{nếu } v < v'; \\
(v',\, \alpha \diamond l',\, \alpha \diamond h'), & \text{nếu } v > v'.
\end{cases}
\tag{37}
$$
Ví dụ, Hình 24 cho thấy hai BDD nhỏ nhưng điển hình được hòa trộn với nhau như thế nào. BDD ở bên trái, với các nút nhánh $(\alpha, \beta, \gamma, \delta)$, biểu diễn $f(x_1, x_2, x_3, x_4) = (x_1 \vee x_2) \wedge (x_3 \vee x_4)$; BDD ở chính giữa, với các nút nhánh $(\omega, \psi, \chi, \varphi, \upsilon, \tau)$, biểu diễn $g(x_1, x_2, x_3, x_4) = (x_1 \oplus x_2) \vee (x_3 \oplus x_4)$. Hai nút $\delta$ và $\tau$ về bản chất là giống nhau, vì vậy ta sẽ có $\delta = \tau$ nếu $f$ và $g$ là một phần của cùng một cơ sở BDD; nhưng phép hòa trộn cũng có thể áp dụng cho các BDD không có nút chung nào. Ở bên phải của Hình 24, $\alpha \diamond \omega$ là nút gốc của một biểu đồ quyết định có mười một nút nhánh, và về bản chất nó biểu diễn *cặp có thứ tự* $(f, g)$.

![Hình 24. Hai BDD có thể được hòa trộn với nhau bằng phép toán \diamond (37).](../../assets/vol4a/fig_7_1_4_24.png)

**Hình 24.** Hai BDD có thể được hòa trộn với nhau bằng phép toán $\diamond$ (37).

<!-- [Vol. 4A | Book Page 219 | PDF Page 236] -->
<a id="page-219"></a>

Một cặp có thứ tự gồm hai hàm Boole có thể được hình dung một cách trực quan bằng cách đặt bảng chân trị của hàm này ngay phía trên bảng chân trị của hàm kia. Với cách diễn giải này, $\alpha \diamond \omega$ đại diện cho cặp có thứ tự $\begin{smallmatrix} 0000011101110111 \\ 0110111111110110 \end{smallmatrix}$, và $\beta \diamond \chi$ đại diện cho $\begin{smallmatrix} 00000111 \\ 01101111 \end{smallmatrix}$, v.v. BDD đã hòa trộn ở Hình 24 tương ứng với biểu đồ

![Công thức (38): BDD đã hòa trộn của Hình 24 với các cặp hạt chuỗi](../../assets/vol4a/eq_7_1_4_38.png)
$$
\text{[BDD đã hòa trộn của Hình 24 với các cặp có thứ tự gồm các hạt chuỗi bảng chân trị]} \tag{38}
$$
tương tự như (5) ngoại trừ việc mỗi nút biểu thị một cặp có thứ tự gồm hai hàm thay vì một hàm đơn lẻ. Các hạt chuỗi và các bảng con được định nghĩa trên các cặp có thứ tự giống hệt như trước. Nhưng giờ đây ta có bốn nút đích khả dĩ thay vì hai, cụ thể là
$$
\bot \diamond \bot, \qquad \bot \diamond \top, \qquad \top \diamond \bot, \qquad \text{và} \qquad \top \diamond \top, \tag{39}
$$
tương ứng với các cặp có thứ tự $\begin{smallmatrix} 0 \\ 0 \end{smallmatrix}$, $\begin{smallmatrix} 0 \\ 1 \end{smallmatrix}$, $\begin{smallmatrix} 1 \\ 0 \end{smallmatrix}$, và $\begin{smallmatrix} 1 \\ 1 \end{smallmatrix}$.

Để tính hội $f \wedge g$, ta thực hiện phép $\text{AND}$ giữa hai bảng chân trị của $f$ và $g$. Phép toán này tương ứng với việc thay thế $\begin{smallmatrix} 0 \\ 0 \end{smallmatrix}$, $\begin{smallmatrix} 0 \\ 1 \end{smallmatrix}$, $\begin{smallmatrix} 1 \\ 0 \end{smallmatrix}$, và $\begin{smallmatrix} 1 \\ 1 \end{smallmatrix}$ lần lượt bằng $0$, $0$, $0$, và $1$; vì vậy ta thu được BDD cho $f \wedge g$ từ $f \diamond g$ bằng cách thay các nút đích tương ứng của (39) bằng $\boxed{\bot}$, $\boxed{\bot}$, $\boxed{\bot}$, và $\boxed{\top}$, rồi sau đó rút gọn kết quả. Tương tự, BDD cho $f \oplus g$ thu được nếu ta thay các nút đích (39) bằng $\boxed{\bot}$, $\boxed{\top}$, $\boxed{\top}$, và $\boxed{\bot}$. (Trong trường hợp cụ thể này, $f \oplus g$ hóa ra lại là hàm đối xứng $S_{1,4}(x_1, x_2, x_3, x_4)$, như đã được tính trong Hình 9 của Mục 7.1.2.) Biểu đồ hòa trộn $f \diamond g$ chứa toàn bộ thông tin cần thiết để tính *bất kỳ* tổ hợp Boole nào của $f$ và $g$; và BDD của mọi tổ hợp như vậy đều có nhiều nhất $B(f \diamond g)$ nút.

Rõ ràng $B(f \diamond g) \le B(f) B(g)$, bởi vì mỗi nút của $f \diamond g$ tương ứng với một nút của $f$ và một nút của $g$. Do đó bản hòa trộn của các BDD nhỏ không thể trở nên quá lớn. Thực tế, thông thường phép hòa trộn tạo ra một kết quả nhỏ hơn đáng kể so với cận trên trường hợp xấu nhất này, với khoảng chừng $B(f) + B(g)$ nút thay vì $B(f) B(g)$. Bài tập 60 thảo luận một cận sắc nét hơn giúp làm sáng tỏ phần nào lý do tại sao các bản hòa trộn thường lại nhỏ. Nhưng các bài tập 59(b) và 63 trình bày những ví dụ thú vị nơi sự tăng trưởng bậc hai thực sự xảy ra.

Phép hòa trộn gợi ý một thuật toán đơn giản cho việc tổng hợp: Ta có thể lập một mảng gồm $B(f) B(g)$ nút, với nút $\alpha \diamond \alpha'$ ở hàng $\alpha$ và cột $\alpha'$ ứng với mọi $\alpha$ trong BDD của $f$ và mọi $\alpha'$ trong BDD của $g$. Sau đó ta có thể chuyển đổi bốn nút đích (39) thành $\boxed{\bot}$ hoặc $\boxed{\top}$ theo ý muốn, rồi áp dụng Thuật toán R cho nút gốc $f \diamond g$. Thế là xong — ta đã có được BDD cho $f \wedge g$ hoặc $f \oplus g$ hoặc $f \vee \bar{g}$ hay bất kỳ tổ hợp nào khác.

Thời gian chạy của thuật toán này rõ ràng có cỡ $B(f) B(g)$. Ta có thể giảm nó xuống cỡ $B(f \diamond g)$, bởi vì không cần thiết phải điền toàn bộ các phần tử ma trận $\alpha \diamond \alpha'$; chỉ những nút đi tới được từ $f \diamond g$ mới có liên quan, và ta có thể sinh chúng ngay trong lúc chạy khi cần thiết. Nhưng ngay cả với cải tiến này về mặt

<!-- [Vol. 4A | Book Page 220 | PDF Page 237] -->
<a id="page-220"></a>

thời gian chạy, thuật toán đơn giản vẫn chưa thỏa đáng vì đòi hỏi tới $B(f) B(g)$ nút trong bộ nhớ. Khi làm việc với các BDD, thời gian thì rẻ nhưng không gian lại đắt đỏ: Các nỗ lực giải những bài toán lớn thường thất bại vì "hết bộ nhớ" ("spaceout") nhiều hơn là vì "hết thời gian" ("timeout"). Đó là lý do tại sao Thuật toán R đã hết sức cẩn trọng để thực hiện các thao tác phức tạp của nó chỉ với một trường liên kết phụ trợ duy nhất trên mỗi nút.

Thuật toán sau đây giải bài toán tổng hợp với không gian làm việc có cỡ $B(f \diamond g)$; thực tế, nó chỉ cần khoảng mười sáu byte cho mỗi phần tử trong BDD của $f \diamond g$. Thuật toán được thiết kế để sử dụng làm bộ máy chính của một "máy tính bỏ túi hàm Boole" ("Boolean function calculator"), biểu diễn các hàm dưới dạng các BDD ở dạng nén trên một ngăn xếp tuần tự. Ngăn xếp được duy trì ở đầu dưới của một mảng lớn được gọi là *vùng nhớ chung* (*pool*). Mỗi BDD trên ngăn xếp là một dãy các *nút* (*nodes*), mỗi nút có ba trường $(\mathtt{V}, \mathtt{LO}, \mathtt{HI})$. Phần còn lại của vùng nhớ chung luôn sẵn sàng để lưu giữ các kết quả tạm thời được gọi là các *khuôn mẫu* (*templates*), mỗi khuôn mẫu có bốn trường $(\mathtt{L}, \mathtt{H}, \mathtt{LEFT}, \mathtt{RIGHT})$. Một nút thông thường chiếm một octabyte bộ nhớ, trong khi một khuôn mẫu chiếm hai octabyte.

Mục đích của Thuật toán S là kiểm tra hai hàm Boole nằm trên đỉnh ngăn xếp, $f$ và $g$, rồi thay thế chúng bằng tổ hợp Boole $f \circ g$, trong đó $\circ$ là một trong $16$ toán tử hai ngôi khả dĩ. Toán tử này được xác định bởi bảng chân trị $4$-bit của nó, $\mathit{op}$. Ví dụ, Thuật toán S sẽ tạo lập BDD cho $f \oplus g$ khi $\mathit{op}$ là $(0110)_2 = 6$; nó sẽ mang lại $f \wedge g$ khi $\mathit{op} = 1$.

Khi thuật toán bắt đầu, toán hạng $f$ xuất hiện tại các vị trí $[f_0\,.\,.\,g_0)$ của vùng nhớ chung, và toán hạng $g$ xuất hiện tại các vị trí $[g_0\,.\,.\,\mathtt{NTOP})$. Tất cả các vị trí cao hơn $[\mathtt{NTOP}\,.\,.\,\mathtt{POOLSIZE})$ đều sẵn có để lưu trữ các khuôn mẫu mà thuật toán cần dùng. Những khuôn mẫu đó sẽ xuất hiện tại các vị trí $[\mathtt{TBOT}\,.\,.\,\mathtt{POOLSIZE})$ ở đầu cao của vùng nhớ chung; các mốc ranh giới $\mathtt{NTOP}$ và $\mathtt{TBOT}$ sẽ thay đổi động khi thuật toán tiến triển. BDD kết quả cho $f \circ g$ cuối cùng sẽ được đặt vào các vị trí $[f_0\,.\,.\,\mathtt{NTOP})$, tiếp quản không gian trước đó được chiếm giữ bởi $f$ và $g$. Ta giả sử rằng một khuôn mẫu chiếm không gian bằng hai nút. Như vậy, các phép gán "$t \leftarrow \mathtt{TBOT} - 2$, $\mathtt{TBOT} \leftarrow t$" cấp phát không gian cho một khuôn mẫu mới, được trỏ tới bởi $t$; các phép gán "$p \leftarrow \mathtt{NTOP}$, $\mathtt{NTOP} \leftarrow p + 1$" cấp phát một nút mới $p$. Để đơn giản hóa việc trình bày, Thuật toán S không kiểm tra xem điều kiện $\mathtt{NTOP} \le \mathtt{TBOT}$ có luôn được duy trì hợp lệ trong suốt quy trình hay không; nhưng tất nhiên những phép kiểm tra như vậy là thiết yếu trong thực tế. Bài tập 69 khắc phục thiếu sót này.

Các hàm đầu vào $f$ và $g$ được chỉ định cho Thuật toán S dưới dạng các dãy lệnh $(I_{s-1}, \dots, I_1, I_0)$ và $(I'_{s'-1}, \dots, I'_1, I'_0)$, giống như trong các Thuật toán B và C ở trên. Độ dài của các dãy này là $s = B^+(f)$ và $s' = B^+(g)$, trong đó
$$
B^+(f) = B(f) + [f \text{ đồng nhất bằng } 1] \tag{40}
$$
là số lượng nút BDD khi nút đích $\boxed{\bot}$ bắt buộc phải có mặt. Ví dụ, hai BDD ở bên trái của Hình 24 có thể được chỉ định bởi các lệnh
$$
\begin{aligned}
I_5 &= (\bar{1}?\, 4 \mathbin{:} 3), &\quad I_3 &= (\bar{3}?\, 2 \mathbin{:} 1), \\
I_4 &= (\bar{2}?\, 0 \mathbin{:} 3), &\quad I_2 &= (\bar{4}?\, 0 \mathbin{:} 1);
\end{aligned}
\qquad\quad
\begin{aligned}
I'_7 &= (\bar{1}?\, 5 \mathbin{:} 6), &\quad I'_4 &= (\bar{3}?\, 2 \mathbin{:} 3), \\
I'_6 &= (\bar{2}?\, 1 \mathbin{:} 4), &\quad I'_3 &= (\bar{4}?\, 1 \mathbin{:} 0), \\
I'_5 &= (\bar{2}?\, 4 \mathbin{:} 1), &\quad I'_2 &= (\bar{4}?\, 0 \mathbin{:} 1);
\end{aligned}
\tag{41}
$$
như thường lệ, $I_1$, $I_0$, $I'_1$, và $I'_0$ là các nút đích. Các lệnh này được đóng gói vào các nút, sao cho nếu $I_k = (\bar{v}_k?\, l_k \mathbin{:} h_k)$ thì ta có $\mathtt{V}(f_0 + k) = v_k$, $\mathtt{LO}(f_0 + k) = l_k$, và

<!-- [Vol. 4A | Book Page 221 | PDF Page 238] -->
<a id="page-221"></a>

$\mathtt{HI}(f_0 + k) = h_k$ với $2 \le k < s$ khi Thuật toán S bắt đầu. Các quy ước tương tự áp dụng cho các lệnh $I'_k$ xác định $g$. Hơn nữa
$$
\mathtt{V}(f_0) = \mathtt{V}(f_0 + 1) = \mathtt{V}(g_0) = \mathtt{V}(g_0 + 1) = v_{\max} + 1, \tag{42}
$$
trong đó ta giả sử rằng $f$ và $g$ chỉ phụ thuộc vào các biến $x_v$ với $1 \le v \le v_{\max}$.

Giống như thuật toán đơn giản nhưng ngốn bộ nhớ đã mô tả ở trên, Thuật toán S tiến hành qua hai pha: Trước hết nó xây dựng BDD cho $f \diamond g$, tạo lập các khuôn mẫu sao cho mọi bản hòa trộn quan trọng $\alpha \diamond \alpha'$ đều được biểu diễn dưới dạng một khuôn mẫu $t$ thỏa mãn
$$
\mathtt{LEFT}(t) = \alpha,\ \mathtt{RIGHT}(t) = \alpha',\ \mathtt{L}(t) = \text{LO}(\alpha \diamond \alpha'),\ \mathtt{H}(t) = \text{HI}(\alpha \diamond \alpha'). \tag{43}
$$
(Hai trường $\mathtt{L}$ và $\mathtt{H}$ trỏ tới các khuôn mẫu, chứ không phải các nút.) Sau đó pha thứ hai rút gọn các khuôn mẫu này, sử dụng một thủ tục tương tự như Thuật toán R; nó biến đổi khuôn mẫu $t$ từ dạng (43) sang
$$
\begin{gathered}
\mathtt{LEFT}(t) = {\sim}\kappa(t), \quad \mathtt{RIGHT}(t) = \tau(t), \\
\qquad\qquad \mathtt{L}(t) = \tau(\text{LO}(\alpha \diamond \alpha')), \quad \mathtt{H}(t) = \tau(\text{HI}(\alpha \diamond \alpha')),
\end{gathered}
\tag{44}
$$
trong đó $\tau(t)$ là khuôn mẫu duy nhất mà $t$ được rút gọn về, và trong đó $\kappa(t)$ là "bản sao" ("clone") của $t$ nếu $\tau(t) = t$. Mọi khuôn mẫu đã rút gọn $t$ đều tương ứng với một nút lệnh trong BDD của $f \circ g$, và $\kappa(t)$ là chỉ số của nút này tính tương đối so với vị trí $f_0$ trong ngăn xếp. (Việc đặt $\mathtt{LEFT}(t)$ bằng ${\sim}\kappa(t)$ thay vì $\kappa(t)$ là một mẹo khéo léo giúp các bước S7–S10 chạy nhanh hơn.) Các khuôn mẫu đặc biệt gối lên nhau được dành riêng vĩnh viễn cho các nút đích ở *đáy* của vùng nhớ chung, sao cho ta luôn có
$$
\mathtt{LEFT}(0) = {\sim}0,\ \ \mathtt{RIGHT}(0) = 0,\ \ \mathtt{LEFT}(1) = {\sim}1,\ \ \mathtt{RIGHT}(1) = 1, \tag{45}
$$
phù hợp với các quy ước của (42) và (44).

Ta không cần tạo một khuôn mẫu cho $\alpha \diamond \alpha'$ khi giá trị của $\alpha \circ \alpha'$ hiển nhiên là hằng số. Ví dụ, nếu ta đang tính $f \wedge g$, ta biết rằng $\alpha \diamond \alpha'$ rốt cuộc sẽ rút gọn về $\boxed{\bot}$ nếu $\alpha = 0$ hoặc $\alpha' = 0$. Những sự đơn giản hóa như vậy được phát hiện bởi một chương trình con có tên là $\mathit{find\_level}(f, g)$, trả về số nguyên dương $j$ nếu gốc của $f \diamond g$ bắt đầu bằng nhánh $\textcircled{$j$}$, trừ phi $f \circ g$ rõ ràng có giá trị hằng; trong trường hợp sau, $\mathit{find\_level}(f, g)$ trả về giá trị $-(f \circ g)$, tức là $0$ hoặc $-1$. Thủ tục này hơi mang tính kỹ thuật một chút, nhưng đơn giản, sử dụng bảng chân trị toàn cục $\mathit{op}$:
$$
\begin{aligned}
&\text{Chương trình con } \mathit{find\_level}(f, g)\text{, với biến cục bộ } t\text{:} \\
&\text{Nếu } f \le 1 \text{ và } g \le 1\text{, trả về } -((\mathit{op} \gg (3 - 2f - g)) \mathbin{\&} 1)\text{, chính là } -(f \circ g)\text{.} \\
&\text{Nếu } f \le 1 \text{ và } g > 1\text{, đặt } t \leftarrow (f?\, \mathit{op} \mathbin{\&} 3 \mathbin{:} \mathit{op} \gg 2)\text{; trả về } 0 \text{ nếu } t = 0,\ -1 \text{ nếu } t = 3\text{.} \\
&\text{Nếu } f > 1 \text{ và } g \le 1\text{, đặt } t \leftarrow (g?\, \mathit{op} \mathbin{:} \mathit{op} \gg 1) \mathbin{\&} 5\text{; trả về } 0 \text{ nếu } t = 0,\ -1 \text{ nếu } t = 5\text{.} \\
&\text{Ngược lại trả về } \min(\mathtt{V}(f_0 + f), \mathtt{V}(g_0 + g))\text{.}
\end{aligned}
\tag{46}
$$

Khó khăn chính mà ta phải đối mặt, khi sinh một khuôn mẫu cho một hậu duệ của $\alpha \diamond \alpha'$ theo (37), là quyết định xem một khuôn mẫu như vậy đã tồn tại hay chưa — và nếu có rồi, thì liên kết tới nó. Cách tốt nhất để giải quyết những vấn đề như vậy thường là sử dụng một bảng băm; nhưng khi đó ta phải quyết định xem nên đặt bảng băm đó ở đâu, và dành thêm bao nhiêu không gian cho nó. Các phương án thay thế như cây tìm kiếm nhị phân sẽ dễ điều chỉnh cho phù hợp với mục đích của ta hơn nhiều, nhưng chúng lại làm tăng thời gian chạy lên một thừa số không mong muốn là $\log B(f \diamond g)$. Bài toán tổng hợp thực ra

<!-- [Vol. 4A | Book Page 222 | PDF Page 239] -->
<a id="page-222"></a>

có thể giải được trong thời gian và không gian trường hợp xấu nhất là $O(B(f \diamond g))$ bằng cách sử dụng một phương pháp sắp xếp theo thùng tương tự như Thuật toán R (xem bài tập 72); nhưng lời giải đó phức tạp và có phần cồng kềnh.

May mắn thay, có một lối thoát rất đẹp cho tình thế tiến thoái lưỡng nan này, hầu như không đòi hỏi thêm bộ nhớ và chỉ cần mã lệnh có độ phức tạp vừa phải, nếu ta sinh các khuôn mẫu theo từng mức một. Trước khi sinh các khuôn mẫu cho mức $l$, ta sẽ biết trước số lượng $N_l$ các khuôn mẫu được yêu cầu ở mức đó. Vì vậy ta có thể tạm thời cấp phát không gian cho $2^b$ khuôn mẫu ở đỉnh của vùng nhớ tự do hiện hành, với $b = \lceil \lg N_l \rceil$, rồi đặt các khuôn mẫu mới vào đó đồng thời băm thẳng vào ngay cùng vùng nhớ ấy. Ý tưởng là sử dụng phương pháp nối chuỗi với các danh sách tách biệt (chaining with separate lists), giống như trong Hình 38 của Mục 6.4; các trường $\mathtt{H}$ và $\mathtt{L}$ của các khuôn mẫu và các khuôn mẫu tiềm năng của ta đóng vai trò làm đầu danh sách (heads) và liên kết (links) trong hình minh họa đó, trong khi các khóa xuất hiện trong $(\mathtt{LEFT}, \mathtt{RIGHT})$. Dưới đây là logic chi tiết:
$$
\begin{aligned}
&\text{Chương trình con } \mathit{make\_template}(f, g)\text{, với biến cục bộ } t\text{:} \\
&\text{Đặt } h \leftarrow \mathtt{HBASE} + 2\bigl(((314159257f + 271828171g) \bmod 2^d) \gg (d - b)\bigr)\text{, trong đó } d \\
&\text{là một cận trên thuận tiện cho kích thước của một con trỏ (thường là } d = 32\text{). Sau đó} \\
&\text{đặt } t \leftarrow \mathtt{H}(h)\text{. Trong khi } t \ne \Lambda \text{ và hoặc } \mathtt{LEFT}(t) \ne f \text{ hoặc } \mathtt{RIGHT}(t) \ne g\text{, đặt} \\
&t \leftarrow \mathtt{L}(t)\text{. Nếu } t = \Lambda\text{, đặt } t \leftarrow \mathtt{TBOT} - 2,\ \mathtt{TBOT} \leftarrow t,\ \mathtt{LEFT}(t) \leftarrow f,\ \mathtt{RIGHT}(t) \leftarrow g, \\
&\mathtt{L}(t) \leftarrow \mathtt{H}(h)\text{, và } \mathtt{H}(h) \leftarrow t\text{. Cuối cùng, trả về giá trị } t\text{.}
\end{aligned}
\tag{47}
$$
Thủ tục gọi ở các bước S4 và S5 đảm bảo rằng $\mathtt{NTOP} \le \mathtt{HBASE} \le \mathtt{TBOT}$.

Chiến lược duyệt theo chiều rộng, từng mức một này để xây dựng các khuôn mẫu còn mang lại một lợi ích bổ sung, bởi vì nó thúc đẩy "tính cục bộ của tham chiếu" ("locality of reference"): Các truy cập bộ nhớ có xu hướng gói gọn trong những vị trí lân cận vừa mới được xem qua gần đây, do đó được kiểm soát sao cho số lần trượt bộ nhớ đệm (cache misses) và lỗi trang (page faults) giảm đi đáng kể. Hơn nữa, các nút BDD cuối cùng được đặt lên ngăn xếp cũng sẽ xuất hiện theo đúng thứ tự, sao cho tất cả các nhánh cùng xét trên một biến đều nằm liên tiếp nhau.

**Thuật toán S** (*Tổng hợp các BDD theo chiều rộng*). Thuật toán này tính BDD cho $f \circ g$ như đã mô tả ở trên, sử dụng các chương trình con (46) và (47). Các mảng phụ trợ $\mathtt{LSTART}[l]$, $\mathtt{LCOUNT}[l]$, $\mathtt{LLIST}[l]$, và $\mathtt{HLIST}[l]$ được sử dụng với $0 \le l \le v_{\max}$.

- **S1.** [Khởi tạo.] Đặt $f \leftarrow g_0 - 1 - f_0$, $g \leftarrow \mathtt{NTOP} - 1 - g_0$, và $l \leftarrow \mathit{find\_level}(f, g)$. Xem bài tập 66 nếu $l \le 0$. Ngược lại đặt $\mathtt{LSTART}[l - 1] \leftarrow \mathtt{POOLSIZE}$, và $\mathtt{LLIST}[k] \leftarrow \mathtt{HLIST}[k] \leftarrow \Lambda$, $\mathtt{LCOUNT}[k] \leftarrow 0$ với $l < k \le v_{\max}$. Đặt $\mathtt{TBOT} \leftarrow \mathtt{POOLSIZE} - 2$, $\mathtt{LEFT}(\mathtt{TBOT}) \leftarrow f$, và $\mathtt{RIGHT}(\mathtt{TBOT}) \leftarrow g$.
- **S2.** [Quét các khuôn mẫu mức $l$.] Đặt $\mathtt{LSTART}[l] \leftarrow \mathtt{TBOT}$ và $t \leftarrow \mathtt{LSTART}[l - 1]$. Trong khi $t > \mathtt{TBOT}$, lập lịch các yêu cầu cho các mức tương lai bằng cách thực hiện các thao tác sau:
  > Đặt $t \leftarrow t - 2$, $f \leftarrow \mathtt{LEFT}(t)$, $g \leftarrow \mathtt{RIGHT}(t)$, $\mathit{vf} \leftarrow \mathtt{V}(f_0 + f)$, $\mathit{vg} \leftarrow \mathtt{V}(g_0 + g)$,
  > $\quad \mathit{ll} \leftarrow \mathit{find\_level}\bigl((\mathit{vf} \le \mathit{vg}?\, \mathtt{LO}(f_0 + f) \mathbin{:} f), (\mathit{vf} \ge \mathit{vg}?\, \mathtt{LO}(g_0 + g) \mathbin{:} g)\bigr)$,
  > $\quad \mathit{lh} \leftarrow \mathit{find\_level}\bigl((\mathit{vf} \le \mathit{vg}?\, \mathtt{HI}(f_0 + f) \mathbin{:} f), (\mathit{vf} \ge \mathit{vg}?\, \mathtt{HI}(g_0 + g) \mathbin{:} g)\bigr)$.
  > Nếu $\mathit{ll} \le 0$, đặt $\mathtt{L}(t) \leftarrow -\mathit{ll}$; ngược lại đặt $\mathtt{L}(t) \leftarrow \mathtt{LLIST}[\mathit{ll}]$, $\mathtt{LLIST}[\mathit{ll}] \leftarrow t$, $\mathtt{LCOUNT}[\mathit{ll}] \leftarrow \mathtt{LCOUNT}[\mathit{ll}] + 1$. Nếu $\mathit{lh} \le 0$, đặt $\mathtt{H}(t) \leftarrow -\mathit{lh}$; ngược lại đặt $\mathtt{H}(t) \leftarrow \mathtt{HLIST}[\mathit{lh}]$, $\mathtt{HLIST}[\mathit{lh}] \leftarrow t$, $\mathtt{LCOUNT}[\mathit{lh}] \leftarrow \mathtt{LCOUNT}[\mathit{lh}] + 1$.
- **S3.** [Hoàn tất pha một?] Chuyển sang bước S6 nếu $l = v_{\max}$. Ngược lại đặt $l \leftarrow l + 1$, và quay lại bước S2 nếu $\mathtt{LCOUNT}[l] = 0$.

<!-- [Vol. 4A | Book Page 223 | PDF Page 240] -->
<a id="page-223"></a>

- **S4.** [Khởi tạo cho việc băm.] Đặt $b \leftarrow \lceil \lg \mathtt{LCOUNT}[l] \rceil$, $\mathtt{HBASE} \leftarrow \mathtt{TBOT} - 2^{b+1}$, và $\mathtt{H}(\mathtt{HBASE} + 2k) \leftarrow \Lambda$ với $0 \le k < 2^b$.
- **S5.** [Tạo các khuôn mẫu mức $l$.] Đặt $t \leftarrow \mathtt{LLIST}[l]$. Trong khi $t \ne \Lambda$, đặt $s \leftarrow \mathtt{L}(t)$, $f \leftarrow \mathtt{LEFT}(t)$, $g \leftarrow \mathtt{RIGHT}(t)$, $\mathit{vf} \leftarrow \mathtt{V}(f_0 + f)$, $\mathit{vg} \leftarrow \mathtt{V}(g_0 + g)$, $\mathtt{L}(t) \leftarrow \mathit{make\_template}\bigl((\mathit{vf} \le \mathit{vg}?\, \mathtt{LO}(f_0 + f) \mathbin{:} f), (\mathit{vf} \ge \mathit{vg}?\, \mathtt{LO}(g_0 + g) \mathbin{:} g)\bigr)$, $t \leftarrow s$. (Ta đã xong một nửa.) Sau đó đặt $t \leftarrow \mathtt{HLIST}[l]$. Trong khi $t \ne \Lambda$, đặt $s \leftarrow \mathtt{H}(t)$, $f \leftarrow \mathtt{LEFT}(t)$, $g \leftarrow \mathtt{RIGHT}(t)$, $\mathit{vf} \leftarrow \mathtt{V}(f_0 + f)$, $\mathit{vg} \leftarrow \mathtt{V}(g_0 + g)$, $\mathtt{H}(t) \leftarrow \mathit{make\_template}\bigl((\mathit{vf} \le \mathit{vg}?\, \mathtt{HI}(f_0 + f) \mathbin{:} f), (\mathit{vf} \ge \mathit{vg}?\, \mathtt{HI}(g_0 + g) \mathbin{:} g)\bigr)$, $t \leftarrow s$. (Giờ thì nửa còn lại đã xong.) Quay lại bước S2.
- **S6.** [Chuẩn bị cho pha hai.] (Tại thời điểm này việc xóa đè lên các nút của $f$ và $g$ là hoàn toàn an toàn, bởi vì ta đã xây dựng xong toàn bộ các khuôn mẫu (43). Bây giờ ta sẽ chuyển đổi chúng sang dạng (44). Lưu ý rằng $\mathtt{V}(f_0) = \mathtt{V}(f_0 + 1) = v_{\max} + 1$.) Đặt $\mathtt{NTOP} \leftarrow f_0 + 2$.
- **S7.** [Sắp xếp theo thùng.] Đặt $t \leftarrow \mathtt{LSTART}[l - 1]$. Thực hiện các bước sau trong khi $t > \mathtt{LSTART}[l]$:
  > Đặt $t \leftarrow t - 2$, $\mathtt{L}(t) \leftarrow \mathtt{RIGHT}(\mathtt{L}(t))$, và $\mathtt{H}(t) \leftarrow \mathtt{RIGHT}(\mathtt{H}(t))$.
  > Nếu $\mathtt{L}(t) = \mathtt{H}(t)$, đặt $\mathtt{RIGHT}(t) \leftarrow \mathtt{L}(t)$. (Nhánh này là dư thừa.)
  > Ngược lại đặt $\mathtt{RIGHT}(t) \leftarrow -1$, $\mathtt{LEFT}(t) \leftarrow \mathtt{LEFT}(\mathtt{L}(t))$, $\mathtt{LEFT}(\mathtt{L}(t)) \leftarrow t$.
- **S8.** [Khôi phục địa chỉ các bản sao.] Nếu $t = \mathtt{LSTART}[l - 1]$, đặt $t \leftarrow \mathtt{LSTART}[l] - 2$ và chuyển sang bước S9. Ngược lại, nếu $\mathtt{LEFT}(t) < 0$, đặt $\mathtt{LEFT}(\mathtt{L}(t)) \leftarrow \mathtt{LEFT}(t)$. Đặt $t \leftarrow t + 2$ và lặp lại bước S8.
- **S9.** [Xong mức hiện tại?] Đặt $t \leftarrow t + 2$. Nếu $t = \mathtt{LSTART}[l - 1]$, chuyển sang bước S12. Ngược lại, nếu $\mathtt{RIGHT}(t) \ge 0$ thì lặp lại bước S9.
- **S10.** [Kiểm tra một thùng.] (Giả sử $\mathtt{L}(t_1) = \mathtt{L}(t_2) = \mathtt{L}(t_3)$, trong đó $t_1 > t_2 > t_3 = t$ và không có khuôn mẫu nào khác trên mức $l$ có cùng giá trị $\mathtt{L}$ này. Khi đó tại thời điểm này ta có $\mathtt{LEFT}(t_3) = t_2$, $\mathtt{LEFT}(t_2) = t_1$, $\mathtt{LEFT}(t_1) < 0$, và $\mathtt{RIGHT}(t_1) = \mathtt{RIGHT}(t_2) = \mathtt{RIGHT}(t_3) = -1$.) Đặt $s \leftarrow t$. Trong khi $s > 0$, thực hiện các bước sau: Đặt $r \leftarrow \mathtt{H}(s)$, $\mathtt{RIGHT}(s) \leftarrow \mathtt{LEFT}(r)$; nếu $\mathtt{LEFT}(r) < 0$, đặt $\mathtt{LEFT}(r) \leftarrow s$; và đặt $s \leftarrow \mathtt{LEFT}(s)$. Cuối cùng đặt lại $s \leftarrow t$.
- **S11.** [Tạo các bản sao.] Nếu $s < 0$, quay lại bước S9. Ngược lại nếu $\mathtt{RIGHT}(s) \ge 0$, đặt $s \leftarrow \mathtt{LEFT}(s)$. Ngược lại đặt $r \leftarrow \mathtt{LEFT}(s)$, $\mathtt{LEFT}(\mathtt{H}(s)) \leftarrow \mathtt{RIGHT}(s)$, $\mathtt{RIGHT}(s) \leftarrow s$, $q \leftarrow \mathtt{NTOP}$, $\mathtt{NTOP} \leftarrow q + 1$, $\mathtt{LEFT}(s) \leftarrow {\sim}(q - f_0)$, $\mathtt{LO}(q) \leftarrow {\sim}\mathtt{LEFT}(\mathtt{L}(s))$, $\mathtt{HI}(q) \leftarrow {\sim}\mathtt{LEFT}(\mathtt{H}(s))$, $\mathtt{V}(q) \leftarrow l$, $s \leftarrow r$. Lặp lại bước S11.
- **S12.** [Lặp theo $l$.] Đặt $l \leftarrow l - 1$. Quay lại bước S7 nếu $\mathtt{LSTART}[l] < \mathtt{POOLSIZE}$. Ngược lại, nếu $\mathtt{RIGHT}(\mathtt{POOLSIZE} - 2) = 0$, đặt $\mathtt{NTOP} \leftarrow \mathtt{NTOP} - 1$ (bởi vì $f \circ g$ đồng nhất bằng $0$). $\blacksquare$

Như thường lệ, cách tốt nhất để hiểu một thuật toán như thế này là lần theo từng bước qua một ví dụ cụ thể. Bài tập 67 thảo luận những gì Thuật toán S thực hiện khi nó được yêu cầu tính $f \wedge g$, với đầu vào là các BDD trong (41).

Chẳng hạn, Thuật toán S có thể được sử dụng để xây dựng các BDD cho những hàm thú vị như "hàm kiểm tra hàm đơn điệu" ("monotone-function function") $\mu_n(x_1, \dots, x_{2^n})$, nhận giá trị đúng khi và chỉ khi $x_1 \dots x_{2^n}$ là bảng chân trị của một hàm đơn điệu:
$$
\mu_n(x_1, \dots, x_{2^n}) = \bigwedge_{0 \le i \subseteq j < 2^n} [x_{i+1} \le x_{j+1}]. \tag{48}
$$

<!-- [Vol. 4A | Book Page 224 | PDF Page 241] -->
<a id="page-224"></a>

![Hình 25. \mu_2(x_1, x_3, x_5, x_7) \wedge \mu_2(x_2, x_4, x_6, x_8) \wedge G_8(x_1, \dots, x_8) = \mu_3(x_1, \dots, x_8), khi được tính bởi Thuật toán S.](../../assets/vol4a/fig_7_1_4_25.png)

**Hình 25.** $\mu_2(x_1, x_3, x_5, x_7) \wedge \mu_2(x_2, x_4, x_6, x_8) \wedge G_8(x_1, \dots, x_8) = \mu_3(x_1, \dots, x_8)$, khi được tính bởi Thuật toán S.

Bắt đầu với $\mu_0(x_1) = 1$, hàm này thỏa mãn hệ thức đệ quy
$$
\begin{aligned}
\mu_n(x_1, \dots, x_{2^n}) &= \\
&\mkern-50mu \mu_{n-1}(x_1, x_3, \dots, x_{2^n-1}) \wedge \mu_{n-1}(x_2, x_4, \dots, x_{2^n}) \wedge G_{2^n}(x_1, \dots, x_{2^n}),
\end{aligned}
\tag{49}
$$
trong đó $G_{2^n}(x_1, \dots, x_{2^n}) = [x_1 \le x_2] \wedge [x_3 \le x_4] \wedge \cdots \wedge [x_{2^n-1} \le x_{2^n}]$. Vì vậy BDD của nó dễ dàng thu được bằng một máy tính BDD như Thuật toán S: Các BDD của $\mu_{n-1}(x_1, x_3, \dots, x_{2^n-1})$ và $\mu_{n-1}(x_2, x_4, \dots, x_{2^n})$ là những biến thể đơn giản từ BDD của $\mu_{n-1}(x_1, x_2, \dots, x_{2^{n-1}})$, còn $G_{2^n}$ có một BDD cực kỳ đơn giản (xem Hình 25).

Lặp lại quy trình này sáu lần sẽ tạo ra BDD cho $\mu_6$, có $103{,}924$ nút. Có đúng $7{,}828{,}354$ hàm Boole đơn điệu của sáu biến (xem bài tập 5.3.4–31); BDD này đặc trưng gọn đẹp tất cả các hàm đó, và ta chỉ cần khoảng $4.8$ triệu lần truy cập bộ nhớ để tính nó bằng Thuật toán S. Hơn nữa, $6.7$ tỷ mem là đủ để tính BDD cho $\mu_7$, có $155{,}207{,}320$ nút và đặc trưng cho $2{,}414{,}682{,}040{,}998$ hàm đơn điệu.

Tuy nhiên, ta phải dừng lại ở đó; kích thước của trường hợp tiếp theo, $B(\mu_8)$, hóa ra lên tới con số khổng lồ là $69{,}258{,}301{,}585{,}604$ (xem bài tập 77).

**Tổng hợp trong một cơ sở BDD.** Một cách tiếp cận khác là cần thiết khi ta làm việc với nhiều hàm cùng một lúc thay vì chỉ tính một BDD đơn lẻ ngay trong lúc chạy. Các hàm của một cơ sở BDD thường dùng chung các hàm con, giống như trong (36). Thuật toán S được thiết kế để lấy các BDD rời nhau và kết hợp chúng một cách hiệu quả, rồi sau đó phá hủy các bản gốc; nhưng trong nhiều trường hợp ta lại muốn lập tổ hợp của những hàm có các BDD gối lên nhau. Hơn nữa, sau khi tạo lập một hàm mới $f \wedge g$, chẳng hạn, ta có thể muốn giữ lại cả $f$ lẫn $g$ để dùng tiếp về sau; thực vậy, hàm mới rất có thể sẽ dùng chung các nút với $f$ hoặc $g$ hoặc cả hai.

Do đó hãy xem xét việc thiết kế một bộ công cụ đa năng để thao tác trên một bộ sưu tập các hàm Boole. Các BDD đặc biệt hấp dẫn cho

<!-- [Vol. 4A | Book Page 225 | PDF Page 242] -->
<a id="page-225"></a>

mục đích này bởi vì hầu hết các phép toán cần thiết đều có công thức đệ quy đơn giản. Ta biết rằng mọi hàm Boole khác hằng đều có thể được viết dưới dạng
$$
f(x_1, x_2, \dots, x_n) = (\bar{x}_v?\, f_l \mathbin{:} f_h), \tag{50}
$$
trong đó $v = f_v$ đánh chỉ số biến đầu tiên mà $f$ phụ thuộc vào, và trong đó ta có
$$
f_l = f(0, \dots, 0, x_{v+1}, \dots, x_n); \qquad f_h = f(1, \dots, 1, x_{v+1}, \dots, x_n). \tag{51}
$$
Quy tắc này tương ứng với nút nhánh $\textcircled{$v$}$ ở đỉnh BDD của $f$; và phần còn lại của BDD thu được bằng cách áp dụng đệ quy (50) và (51), cho đến khi ta chạm tới các hàm hằng tương ứng với $\boxed{\bot}$ hoặc $\boxed{\top}$. Một công thức đệ quy tương tự xác định bất kỳ tổ hợp nào của hai hàm, $f \circ g$: Bởi lẽ nếu $f$ và $g$ không đồng thời là hằng số, ta có
$$
f(x_1, \dots, x_n) = (\bar{x}_v?\, f_l \mathbin{:} f_h) \quad \text{và} \quad g(x_1, \dots, x_n) = (\bar{x}_v?\, g_l \mathbin{:} g_h), \tag{52}
$$
trong đó $v = \min(f_v, g_v)$ và trong đó $f_l, f_h, g_l, g_h$ được cho bởi (51). Khi đó, chỉ trong nháy mắt,
$$
f \circ g = (\bar{x}_v?\, f_l \circ g_l \mathbin{:} f_h \circ g_h). \tag{53}
$$
Công thức quan trọng này là một cách phát biểu khác của quy tắc mà ta đã dùng để định nghĩa phép hòa trộn, công thức (37).

*Lưu ý cẩn thận:* Các ký hiệu ở trên cần được hiểu một cách cẩn trọng, bởi vì các hàm con $f_l$ và $f_h$ trong (50) có thể không giống với các hàm con $f_l$ và $f_h$ trong (52). Giả sử, chẳng hạn, rằng $f = x_2 \vee x_3$ trong khi $g = x_1 \oplus x_3$. Khi đó công thức (50) đúng với $f_v = 2$ và $f = (\bar{x}_2?\, f_l \mathbin{:} f_h)$, trong đó $f_l = x_3$ và $f_h = 1$. Ta cũng có $g_v = 1$ và $g = (\bar{x}_1?\, x_3 \mathbin{:} \bar{x}_3)$. Nhưng trong (52) ta sử dụng cùng một biến rẽ nhánh $x_v$ cho cả hai hàm, và $v = \min(f_v, g_v) = 1$ trong ví dụ của chúng ta; vì vậy công thức (52) đúng với $f = (\bar{x}_1?\, f_l \mathbin{:} f_h)$ và $f_l = f_h = x_2 \vee x_3$.

Mọi nút của một cơ sở BDD đều biểu diễn một hàm Boole. Hơn nữa, một cơ sở BDD là đã rút gọn; do đó hai hàm hoặc hàm con của nó bằng nhau khi và chỉ khi chúng tương ứng với chính xác cùng một nút. (Tính chất duy nhất thuận tiện này đã *không* đúng trong Thuật toán S.)

Các công thức (51)–(53) lập tức gợi ý một cách đệ quy để tính $f \wedge g$:
$$
\text{AND}(f, g) = \begin{cases}
\text{Nếu } f \wedge g \text{ có một giá trị hiển nhiên, trả về nó.} \\
\text{Ngược lại biểu diễn } f \text{ và } g \text{ như trong (52);} \\
\text{tính } r_l \leftarrow \text{AND}(f_l, g_l) \text{ và } r_h \leftarrow \text{AND}(f_h, g_h)\text{;} \\
\text{trả về hàm } (\bar{x}_v?\, r_l \mathbin{:} r_h)\text{.}
\end{cases}
\tag{54}
$$
(Các phép đệ quy luôn cần phải dừng lại khi gặp một trường hợp đủ đơn giản. Các giá trị "hiển nhiên" ở dòng đầu tiên tương ứng với các trường hợp điểm dừng $f \wedge 1 = f$, $1 \wedge g = g$, $f \wedge 0 = 0 \wedge g = 0$, và $f \wedge g = f$ khi $f = g$.) Khi $f$ và $g$ là các hàm trong ví dụ ở trên của chúng ta, (54) quy việc tính $f \wedge g$ về việc tính $(x_2 \vee x_3) \wedge x_3$ và $(x_2 \vee x_3) \wedge \bar{x}_3$. Sau đó $(x_2 \vee x_3) \wedge x_3$ lại quy về $x_3 \wedge x_3$ và $1 \wedge x_3$; v.v.

Nhưng (54) sẽ gặp rắc rối lớn nếu ta chỉ đơn thuần cài đặt nó nguyên xi như đã phát biểu, bởi vì mỗi bước chưa phải điểm dừng đều kích hoạt thêm hai lời gọi đệ quy nữa. Khối lượng tính toán sẽ bùng nổ, với $2^k$ lời gọi $\text{AND}$ khi ta đi sâu xuống $k$ mức!

May mắn thay, có một cách tốt để tránh sự bùng nổ đó. Vì $f$ chỉ có $B(f)$ hàm con khác nhau, nên chỉ có nhiều nhất $B(f) B(g)$ lời gọi $\text{AND}$ thực sự khác biệt có thể

<!-- [Vol. 4A | Book Page 226 | PDF Page 243] -->
<a id="page-226"></a>

phát sinh. Để kiềm chế khối lượng tính toán, ta chỉ cần ghi nhớ những gì mình đã làm trước đó, bằng cách tạo một *bản ghi nhớ* (*memo*) về sự kiện $f \wedge g = r$ ngay trước khi trả về $r$ làm giá trị đã tính được. Khi đó, lúc bài toán con tương tự xuất hiện lại về sau, ta có thể truy xuất bản ghi nhớ đó và nói, "Này, chỗ này ta đã từng đi qua và tính xong rồi." Các trường hợp đã giải trước đó nhờ vậy trở thành điểm dừng; chỉ những bài toán con phân biệt mới có thể sinh ra các bài toán con mới. (Chương 8 sẽ thảo luận chi tiết kỹ thuật ghi nhớ — memoization — này.)

Thuật toán trong (54) cũng lướt qua một vấn đề khác: Không dễ để "trả về hàm $(\bar{x}_v?\, r_l \mathbin{:} r_h)$," bởi vì ta phải giữ cho cơ sở BDD luôn ở trạng thái rút gọn. Nếu $r_l = r_h$, ta phải trả về nút $r_l$; còn nếu $r_l \ne r_h$, ta cần quyết định xem nút nhánh $(\bar{x}_v?\, r_l \mathbin{:} r_h)$ đã tồn tại hay chưa, trước khi tạo ra một nút mới.

Như vậy ta cần duy trì thêm các thông tin bổ sung, bên cạnh bản thân các nút BDD. Ta cần lưu các bản ghi nhớ của những bài toán đã giải; ta cũng cần có khả năng tìm một nút dựa theo nội dung của nó, thay vì theo địa chỉ của nó. Các thuật toán tìm kiếm ở Chương 6 giờ đây sẽ đến giải cứu chúng ta bằng cách chỉ cho ta cách thực hiện cả hai việc này, chẳng hạn bằng phương pháp băm (hashing). Để lưu một bản ghi nhớ rằng $f \wedge g = r$, ta có thể băm khóa ‘$(f, \wedge, g)$’ và gắn nó với giá trị $r$; để ghi nhận sự tồn tại của một nút hiện có $(\mathtt{V}, \mathtt{LO}, \mathtt{HI})$, ta có thể băm khóa ‘$(\mathtt{V}, \mathtt{LO}, \mathtt{HI})$’ và gắn nó với địa chỉ bộ nhớ của nút đó.

Từ điển chứa tất cả các nút hiện có $(\mathtt{V}, \mathtt{LO}, \mathtt{HI})$ trong một cơ sở BDD theo truyền thống được gọi là *bảng duy nhất* (*unique table*), bởi vì ta sử dụng nó để thực thi tiêu chuẩn duy nhất tối quan trọng nhằm ngăn cấm sự trùng lặp. Tuy nhiên, thay vì đưa toàn bộ thông tin đó vào một từ điển khổng lồ duy nhất, hóa ra tốt hơn hết là nên duy trì một bộ sưu tập gồm các bảng duy nhất nhỏ hơn, mỗi bảng ứng với một biến $\mathtt{V}$. Với những bảng tách biệt như vậy, ta có thể tìm tất cả các nút rẽ nhánh trên một biến cụ thể một cách hiệu quả.

Các bản ghi nhớ rất tiện lợi, nhưng chúng không đóng vai trò sống còn như các mục trong bảng duy nhất. Nếu chẳng may ta quên mất sự kiện đơn lẻ rằng $f \wedge g = r$, ta luôn có thể tính lại nó về sau. Sự bùng nổ hàm mũ sẽ không còn đáng ngại nữa, nếu lời giải cho các bài toán con $f_l \wedge g_l$ và $f_h \wedge g_h$ vẫn được ghi nhớ với xác suất cao. Do đó ta có thể sử dụng một phương pháp ít tốn kém hơn để lưu trữ các bản ghi nhớ, được thiết kế để thực hiện công việc truy xuất ở mức khá-tốt-nhưng-không-hoàn-hảo: Sau khi băm khóa ‘$(f, \wedge, g)$’ vào một vị trí bảng $p$, ta chỉ cần tìm bản ghi nhớ tại đúng một vị trí đó mà thôi, không cần bận tâm xét tới các va chạm (collisions) với những khóa khác. Nếu có vài khóa cùng chia sẻ một địa chỉ băm, vị trí $p$ sẽ chỉ lưu giữ bản ghi nhớ có liên quan gần đây nhất. Sơ đồ đơn giản hóa này vẫn hoàn toàn đáp ứng tốt trong thực tế, miễn là bảng băm đủ lớn. Ta sẽ gọi một bảng gần-hoàn-hảo như vậy là *bộ nhớ đệm ghi nhớ* (*memo cache*), bởi vì nó tương tự như các bộ nhớ đệm phần cứng mà qua đó máy tính cố gắng ghi nhớ các giá trị quan trọng mà nó vừa xử lý trong các đơn vị lưu trữ tương đối chậm.

Được rồi, hãy cụ thể hóa thuật toán (54) bằng cách phát biểu tường minh cách nó tương tác với các bảng duy nhất và bộ nhớ đệm ghi nhớ:
$$
\text{AND}(f, g) = \begin{cases}
\text{Nếu } f \wedge g \text{ có một giá trị hiển nhiên, trả về nó.} \\
\text{Ngược lại, nếu } f \wedge g = r \text{ có trong bộ nhớ đệm ghi nhớ, trả về } r\text{.} \\
\text{Ngược lại biểu diễn } f \text{ và } g \text{ như trong (52);} \\
\text{tính } r_l \leftarrow \text{AND}(f_l, g_l) \text{ và } r_h \leftarrow \text{AND}(f_h, g_h)\text{;} \\
\text{đặt } r \leftarrow \text{UNIQUE}(v, r_l, r_h)\text{, sử dụng Thuật toán U;} \\
\text{đưa ‘} f \wedge g = r \text{’ vào bộ nhớ đệm ghi nhớ, và trả về } r\text{.}
\end{cases}
\tag{55}
$$

<!-- [Vol. 4A | Book Page 227 | PDF Page 244] -->
<a id="page-227"></a>

**Thuật toán U** (*Tra cứu bảng duy nhất*). Cho $(v, p, q)$, trong đó $v$ là một số nguyên trong khi $p$ và $q$ trỏ tới các nút của một cơ sở BDD có hạng biến $> v$, thuật toán này trả về một con trỏ trỏ tới một nút $\text{UNIQUE}(v, p, q)$ biểu diễn hàm $(\bar{x}_v?\, p \mathbin{:} q)$. Một nút mới sẽ được thêm vào cơ sở nếu hàm đó chưa có mặt từ trước.

- **U1.** [Trường hợp dễ?] Nếu $p = q$, trả về $p$.
- **U2.** [Kiểm tra bảng.] Tìm kiếm trong bảng duy nhất của biến $x_v$ bằng khóa $(p, q)$. Nếu phép tìm kiếm thành công và tìm thấy giá trị $r$, trả về $r$.
- **U3.** [Tạo một nút.] Cấp phát một nút mới $r$, và đặt $\mathtt{V}(r) \leftarrow v$, $\mathtt{LO}(r) \leftarrow p$, $\mathtt{HI}(r) \leftarrow q$. Đưa $r$ vào bảng duy nhất của $x_v$ bằng khóa $(p, q)$. Trả về $r$. $\blacksquare$

Lưu ý rằng ta không cần xóa bộ nhớ đệm ghi nhớ về không sau khi hoàn tất một phép tính ở mức cao nhất của $\text{AND}(f, g)$. Mỗi bản ghi nhớ mà ta đã tạo đều phát biểu một mối quan hệ giữa các nút của cấu trúc; những sự kiện đó vẫn còn hiệu lực, và chúng có thể hữu ích về sau khi ta muốn tính $\text{AND}(f, g)$ cho các hàm mới $f$ và $g$.

Một cải tiến nhỏ đối với (55) sẽ làm tăng cường phương pháp đó hơn nữa, cụ thể là đổi chỗ $f \leftrightarrow g$ nếu ta phát hiện thấy $f > g$ khi $f \wedge g$ chưa hiển nhiên. Khi đó ta sẽ không phải lãng phí thời gian tính $f \wedge g$ trong khi ta đã tính $g \wedge f$ rồi.

Với những thay đổi đơn giản đối với (55), các toán tử hai ngôi khác $\text{OR}(f, g)$, $\text{XOR}(f, g)$, $\text{BUTNOT}(f, g)$, $\text{NOR}(f, g)$, $\dots$ cũng có thể được tính một cách dễ dàng; xem bài tập 81.

Sự kết hợp giữa (55) và Thuật toán U trông đơn giản hơn đáng kể so với Thuật toán S. Do đó người ta rất có thể sẽ tự hỏi, tại sao lại phải bận tâm học phương pháp kia làm gì? Cách tiếp cận theo chiều rộng của nó có vẻ khá phức tạp khi so sánh với thứ tự tính toán "theo chiều sâu" trong cấu trúc đệ quy của (55); ấy vậy mà Thuật toán S lại chỉ có thể xử lý các BDD rời nhau, trong khi Thuật toán U và các phép đệ quy như (55) áp dụng được cho bất kỳ cơ sở BDD nào.

Tuy nhiên, vẻ bề ngoài có thể đánh lừa chúng ta: Thuật toán S đã được mô tả ở mức thấp, với mọi thay đổi đối với từng phần tử trong cấu trúc dữ liệu của nó đều được chỉ ra một cách tường minh. Ngược lại, các mô tả ở mức cao trong (55) và Thuật toán U ngầm giả sử rằng đã có sẵn cả một hạ tầng kỹ thuật đồ sộ ở phía sau hậu trường. Bộ nhớ đệm ghi nhớ và các bảng duy nhất cần phải được thiết lập, và kích thước của chúng cần phải được điều chỉnh cẩn thận khi cơ sở BDD phình to hoặc co nhỏ lại. Xét cho cùng, tổng độ dài của một chương trình cài đặt đúng đắn Thuật toán (55) và U "từ con số không" lớn gấp khoảng mười lần độ dài của một chương trình tương tự cho Thuật toán S.

Quả thực, việc duy trì một cơ sở BDD liên quan đến những câu hỏi thú vị về cấp phát lưu trữ động, bởi vì ta muốn giải phóng không gian bộ nhớ khi các nút không còn truy cập tới được nữa. Thuật toán S giải quyết bài toán này theo kiểu vào-sau-ra-trước (LIFO), chỉ đơn giản bằng cách giữ các nút và các khuôn mẫu của nó trên các ngăn xếp tuần tự, và bằng cách xoay xở chỉ với một bảng băm nhỏ duy nhất có thể dễ dàng tích hợp chung với các dữ liệu khác. Tuy nhiên, một cơ sở BDD tổng quát đòi hỏi một hệ thống tinh vi hơn.

Cách tốt nhất để duy trì một cơ sở BDD động có lẽ là sử dụng các *bộ đếm tham chiếu* (*reference counters*), như đã thảo luận trong Mục 2.3.5, bởi vì các BDD theo định nghĩa là không có chu trình. Do đó hãy giả sử rằng mọi nút BDD đều có một trường $\mathtt{REF}$, bên cạnh $\mathtt{V}$, $\mathtt{LO}$, và $\mathtt{HI}$. Trường $\mathtt{REF}$ cho ta biết có bao nhiêu tham chiếu đang tồn tại trỏ tới nút này, hoặc từ các con trỏ $\mathtt{LO}$ hay $\mathtt{HI}$ ở các nút khác hoặc từ các con trỏ gốc bên ngoài $F_j$ như trong (36). Ví dụ, các trường $\mathtt{REF}$ cho các nút có nhãn $\textcircled{3}$ trong (36) lần lượt là $4$,

<!-- [Vol. 4A | Book Page 228 | PDF Page 245] -->
<a id="page-228"></a>

$1$, và $2$; và tất cả các nút có nhãn $\textcircled{2}$ hoặc $\textcircled{4}$ hoặc $\textcircled{6}$ trong ví dụ đó đều có $\mathtt{REF} = 1$. Bài tập 82 thảo luận vấn đề hơi lắt léo về cách tăng và giảm các số đếm $\mathtt{REF}$ sao cho đúng đắn ngay giữa một phép tính đệ quy.

Một nút trở thành nút *chết* (*dead*) khi số đếm tham chiếu của nó về không. Khi điều đó xảy ra, ta cần giảm các trường $\mathtt{REF}$ của hai nút nằm ngay bên dưới nó; và rồi đến lượt chúng cũng có thể chết theo cùng cách đó, phát tán dịch bệnh một cách đệ quy.

Nhưng một nút chết không cần phải bị xóa khỏi bộ nhớ ngay lập tức. Nó vẫn biểu diễn một hàm Boole có tiềm năng hữu ích, và ta có thể phát hiện ra rằng ta lại cần đến hàm đó khi quá trình tính toán tiếp diễn. Ví dụ, ta có thể tìm thấy một nút chết ở bước U2, bởi vì các con trỏ từ bảng duy nhất không được tính là các tham chiếu. Tương tự, trong (55), ta có thể tình cờ bắt gặp một bản ghi nhớ trong bộ nhớ đệm cho biết rằng $f \wedge g = r$, khi $r$ hiện đang chết. Trong những trường hợp như vậy, nút $r$ được hồi sinh. (Và ta phải tăng số đếm $\mathtt{REF}$ của hai hậu duệ $\mathtt{LO}$ và $\mathtt{HI}$ của nó, có thể cũng làm hồi sinh chúng một cách đệ quy theo cùng kiểu đó.)

Tuy nhiên, theo định kỳ, ta sẽ muốn thu hồi không gian bộ nhớ bằng cách dọn bỏ các nút chết đó. Khi ấy ta phải làm hai việc: Ta phải thanh lọc tất cả các bản ghi nhớ khỏi bộ nhớ đệm mà trong đó $f$, $g$, hoặc $r$ đã chết; và ta phải xóa tất cả các nút chết khỏi bộ nhớ cũng như khỏi các bảng duy nhất của chúng. Xem bài tập 84 về các chiến lược heuristic điển hình mà qua đó một hệ thống tự động có thể quyết định khi nào nên gọi các đợt dọn dẹp như vậy và khi nào nên thay đổi kích thước các bảng một cách linh hoạt.

Vì phải gánh thêm cơ chế phụ trợ cần thiết để hỗ trợ một cơ sở BDD, Thuật toán U và các phép đệ quy từ trên xuống như (55) không thể được kỳ vọng sẽ sánh ngang hiệu quả của Thuật toán S trên những ví dụ tính một lần (one-shot) chẳng hạn như hàm kiểm tra hàm đơn điệu $\mu_n$ trong (49). Thời gian chạy tăng lên gấp khoảng bốn lần khi cách tiếp cận tổng quát hơn được áp dụng cho ví dụ này, và yêu cầu bộ nhớ tăng lên gấp khoảng $2.4$ lần.

Nhưng một cơ sở BDD thực sự bắt đầu tỏa sáng trong vô số ứng dụng khác. Giả sử, chẳng hạn, rằng ta muốn tìm các công thức cho từng bit trong tích của hai số nhị phân,
$$
(z_1 \dots z_{m+n})_2 = (x_1 \dots x_m)_2 \times (y_1 \dots y_n)_2. \tag{56}
$$
Rõ ràng $z_1 \dots z_m = 0 \dots 0$ khi $n = 0$, và hệ thức truy hồi đơn giản
$$
(x_1 \dots x_m)_2 \times (y_1 \dots y_n y_{n+1})_2 = (z_1 \dots z_{m+n} 0)_2 + (x_1 \dots x_m)_2 y_{n+1} \tag{57}
$$
cho phép ta tăng $n$ lên $1$. Hệ thức truy hồi này rất dễ lập trình cho một cơ sở BDD. Dưới đây là những gì ta thu được khi $m = n = 3$, với các chỉ số dưới được chọn sao cho khớp với biểu đồ tương tự cho phép cộng nhị phân trong (36):

![Công thức (58): Cơ sở BDD cho phép nhân nhị phân 3-bit với 3-bit](../../assets/vol4a/eq_7_1_4_58.png)
$$
\begin{array}{r}
x_1 x_3 x_5 \\
\times\ x_2 x_4 x_6 \\
\hline
\cdot\ \ \cdot\ \ \cdot \\
\cdot\ \ \cdot\ \ \cdot\phantom{\ \ \cdot} \\
\cdot\ \ \cdot\ \ \cdot\phantom{\ \ \cdot\ \ \cdot} \\
\hline
f_6 f_5 f_4 f_3 f_2 f_1
\end{array}
\qquad \text{[Cơ sở BDD cho phép nhân 3-bit với các gốc } F_6, F_1, F_5, F_3, F_2, F_4\text{]} \tag{58}
$$

<!-- [Vol. 4A | Book Page 229 | PDF Page 246] -->
<a id="page-229"></a>

Rõ ràng phép nhân phức tạp hơn phép cộng rất nhiều khi xét theo từng bit. (Thật vậy, nếu không phải thế thì bài toán phân tích ra thừa số nguyên tố đã chẳng khó đến vậy.) Cơ sở BDD tương ứng cho phép nhân nhị phân khi $m = n = 16$ là khổng lồ, với $B(f_1, \dots, f_{32}) = 136{,}398{,}751$ nút. Nó có thể được tìm ra sau khi thực hiện khoảng $56$ gigamem tính toán bằng Thuật toán U, trong $6.3$ gigabyte bộ nhớ — bao gồm khoảng $1.9$ tỷ lời gọi các chương trình con đệ quy, với hàng trăm lần thay đổi kích thước động của các bảng duy nhất và bộ nhớ đệm ghi nhớ, cộng thêm hàng chục đợt thu gom rác kịp thời. Một phép tính tương tự với Thuật toán S gần như là điều không tưởng, mặc dù các hàm riêng lẻ trong ví dụ cụ thể này không chia sẻ nhiều hàm con chung: Hóa ra là $B(f_1) + \cdots + B(f_{32}) = 168{,}640{,}131$, với giá trị lớn nhất xảy ra tại "bit chính giữa", $B(f_{16}) = 38{,}174{,}143$.

**\*Các phép toán ba ngôi.** Cho ba hàm Boole $f = f(x_1, \dots, x_n)$, $g = g(x_1, \dots, x_n)$, và $h = h(x_1, \dots, x_n)$, không đồng thời là hằng số, ta có thể tổng quát hóa (52) thành
$$
f = (\bar{x}_v?\, f_l \mathbin{:} f_h) \quad \text{và} \quad g = (\bar{x}_v?\, g_l \mathbin{:} g_h) \quad \text{và} \quad h = (\bar{x}_v?\, h_l \mathbin{:} h_h), \tag{59}
$$
bằng cách lấy $v = \min(f_v, g_v, h_v)$. Khi đó, chẳng hạn, (53) được tổng quát hóa thành
$$
\langle f g h \rangle = \bigl(\bar{x}_v?\, \langle f_l g_l h_l \rangle \mathbin{:} \langle f_h g_h h_h \rangle\bigr); \tag{60}
$$
và các công thức tương tự cũng đúng cho *bất kỳ* phép toán ba ngôi nào trên $f$, $g$, và $h$, bao gồm cả
$$
(\bar{f}?\, g \mathbin{:} h) = \bigl(\bar{x}_v?\, (\bar{f}_l?\, g_l \mathbin{:} h_l) \mathbin{:} (\bar{f}_h?\, g_h \mathbin{:} h_h)\bigr). \tag{61}
$$
(Mong độc giả của những công thức này lượng thứ cho hai ý nghĩa khác nhau của chữ ‘$h$’ trong ‘$h_h$’.)

Giờ thì rất dễ tổng quát hóa (55) cho các tổ hợp ba ngôi như phép dồn kênh (multiplexing):
$$
\text{MUX}(f, g, h) = \begin{cases}
\text{Nếu } (\bar{f}?\, g \mathbin{:} h) \text{ có một giá trị hiển nhiên, trả về nó.} \\
\text{Ngược lại, nếu } (\bar{f}?\, g \mathbin{:} h) = r \text{ có trong bộ nhớ đệm ghi nhớ, trả về } r\text{.} \\
\text{Ngược lại biểu diễn } f,\ g\text{, và } h \text{ như trong (59);} \\
\text{tính } r_l \leftarrow \text{MUX}(f_l, g_l, h_l) \text{ và } r_h \leftarrow \text{MUX}(f_h, g_h, h_h)\text{;} \\
\text{đặt } r \leftarrow \text{UNIQUE}(v, r_l, r_h)\text{, sử dụng Thuật toán U;} \\
\text{đưa ‘} (\bar{f}?\, g \mathbin{:} h) = r \text{’ vào bộ nhớ đệm ghi nhớ, và trả về } r\text{.}
\end{cases}
\tag{62}
$$
(Xem các bài tập 86 và 87.) Thời gian chạy là $O(B(f) B(g) B(h))$. Bộ nhớ đệm ghi nhớ giờ đây phải được tra cứu với một khóa phức tạp hơn trước, bao gồm *ba* con trỏ $(f, g, h)$ thay vì hai, cùng với một mã cho phép toán tương ứng. Nhưng mỗi bản ghi nhớ $(\mathit{op}, f, g, h, r)$ vẫn có thể được biểu diễn một cách thuận tiện trong, chẳng hạn, hai octabyte, nếu số lượng địa chỉ con trỏ phân biệt nhiều nhất là $2^{31}$.

Phép toán ba ngôi $f \wedge g \wedge h$ là một trường hợp đặc biệt thú vị. Ta có thể tính nó bằng hai lần gọi (55), hoặc dưới dạng $\text{AND}(f, \text{AND}(g, h))$ hoặc dưới dạng $\text{AND}(g, \text{AND}(h, f))$ hoặc dưới dạng $\text{AND}(h, \text{AND}(f, g))$; hoặc ta có thể sử dụng một chương trình con ba ngôi, $\text{ANDAND}(f, g, h)$, tương tự như (62). Thủ tục ba ngôi này trước hết sắp xếp các toán hạng sao cho các con trỏ thỏa mãn $f \le g \le h$. Sau đó nếu $f = 0$, nó trả về $0$; nếu $f = 1$ hoặc $f = g$, nó trả về $\text{AND}(g, h)$; nếu $g = h$ nó trả về $\text{AND}(f, g)$; ngược lại $1 < f < g < h$ và phép toán vẫn giữ nguyên là ba ngôi ở mức đệ quy hiện hành.

Giả sử, chẳng hạn, rằng $f = \mu_5(x_1, x_3, \dots, x_{63})$, $g = \mu_5(x_2, x_4, \dots, x_{64})$, và $h = G_{64}(x_1, \dots, x_{64})$, như trong công thức (49). Phép tính $\text{AND}(f, \text{AND}(g, h))$

<!-- [Vol. 4A | Book Page 230 | PDF Page 247] -->
<a id="page-230"></a>

tốn $0.2 + 6.8 = 7.0$ megamem trong bản cài đặt thử nghiệm của tác giả; $\text{AND}(g, \text{AND}(h, f))$ tốn $0.1 + 7.0 = 7.1$; $\text{AND}(h, \text{AND}(f, g))$ tốn $24.4 + 5.6 = 30.0\,(!)$; và $\text{ANDAND}(f, g, h)$ tốn $7.5$. Vì vậy trong trường hợp này cách tiếp cận thuần túy hai ngôi giành chiến thắng, miễn là ta không chọn phải một thứ tự tính toán tồi. Nhưng đôi khi phép toán ba ngôi $\text{ANDAND}$ lại đánh bại cả ba đối thủ hai ngôi của nó (xem bài tập 88).

**\*Các lượng từ.** Nếu $f = f(x_1, \dots, x_n)$ là một hàm Boole và $1 \le j \le n$, các nhà logic học theo truyền thống định nghĩa *lượng từ hóa tồn tại và lượng từ hóa phổ dụng* bởi các công thức
$$
\exists x_j\, f(x_1, \dots, x_n) = f_0 \vee f_1 \quad \text{và} \quad \forall x_j\, f(x_1, \dots, x_n) = f_0 \wedge f_1, \tag{63}
$$
trong đó $f_c = f(x_1, \dots, x_{j-1}, c, x_{j+1}, \dots, x_n)$. Như vậy lượng từ ‘$\exists x_j$’, đọc là "tồn tại $x_j$," biến đổi $f$ thành hàm của các biến còn lại $(x_1, \dots, x_{j-1}, x_{j+1}, \dots, x_n)$ nhận giá trị đúng khi và chỉ khi có ít nhất một giá trị của $x_j$ thỏa mãn $f(x_1, \dots, x_n)$; lượng từ ‘$\forall x_j$’, đọc là "với mọi $x_j$," biến đổi $f$ thành hàm nhận giá trị đúng khi và chỉ khi *cả hai* giá trị của $x_j$ đều thỏa mãn $f$.

Nhiều lượng từ thường được áp dụng đồng thời. Ví dụ, công thức $\exists x_2\, \exists x_3\, \exists x_6\, f(x_1, \dots, x_n)$ đại diện cho phép $\text{OR}$ của tám số hạng, biểu diễn tám hàm của $(x_1, x_4, x_5, x_7, \dots, x_n)$ thu được khi ta thay các giá trị $0$ hoặc $1$ vào các biến $x_2$, $x_3$, và $x_6$ theo tất cả các cách khả dĩ. Tương tự, $\forall x_2\, \forall x_3\, \forall x_6\, f(x_1, \dots, x_n)$ đại diện cho phép $\text{AND}$ của cùng tám số hạng đó.

Một ứng dụng phổ biến nảy sinh khi hàm $f(i_1, \dots, i_l; j_1, \dots, j_m)$ biểu thị giá trị ở hàng $(i_1 \dots i_l)_2$ và cột $(j_1 \dots j_m)_2$ của một ma trận Boole $2^l \times 2^m$ là $F$. Khi đó hàm $h(i_1, \dots, i_l; k_1, \dots, k_n)$ được cho bởi
$$
\exists j_1 \dots \exists j_m\, \bigl(f(i_1, \dots, i_l; j_1, \dots, j_m) \wedge g(j_1, \dots, j_m; k_1, \dots, k_n)\bigr) \tag{64}
$$
biểu diễn ma trận $H$ là tích Boole $F G$.

Một cách thuận tiện để cài đặt phép lượng từ hóa bội trong một cơ sở BDD đã được đề xuất bởi R. L. Rudell: Đặt $g = x_{j_1} \wedge \cdots \wedge x_{j_m}$ là một hội của các literal dương. Khi đó ta có thể xem $\exists x_{j_1} \dots \exists x_{j_m} f$ là phép toán hai ngôi $f \mathbin{\text{E}} g$, được cài đặt bởi biến thể sau đây của (55):
$$
\text{EXISTS}(f, g) = \begin{cases}
\text{Nếu } f \mathbin{\text{E}} g \text{ có một giá trị hiển nhiên, trả về nó.} \\
\text{Ngược lại biểu diễn } f \text{ và } g \text{ như trong (52);} \\
\text{nếu } v \ne f_v\text{, trả về } \text{EXISTS}(f, g_h)\text{.} \\
\text{Ngược lại, nếu } f \mathbin{\text{E}} g = r \text{ có trong bộ nhớ đệm ghi nhớ, trả về } r\text{.} \\
\text{Ngược lại, } r_l \leftarrow \text{EXISTS}(f_l, g_h) \text{ và } r_h \leftarrow \text{EXISTS}(f_h, g_h)\text{;} \\
\text{nếu } v \ne g_v\text{, đặt } r \leftarrow \text{UNIQUE}(v, r_l, r_h) \text{ sử dụng Thuật toán U,} \\
\text{ngược lại tính } r \leftarrow \text{OR}(r_l, r_h)\text{;} \\
\text{đưa ‘} f \mathbin{\text{E}} g = r \text{’ vào bộ nhớ đệm ghi nhớ, và trả về } r\text{.}
\end{cases}
\tag{65}
$$
(Xem bài tập 94.) Phép toán $\text{E}$ không được định nghĩa khi $g$ *không* có dạng đã nêu. Hãy lưu ý cách mà bộ nhớ đệm ghi nhớ lưu giữ một cách gọn đẹp các phép tính tồn tại đã thực hiện trước đó.

Thời gian chạy của (65) biến thiên rất mạnh — không giống như (55) nơi ta biết rằng $O(B(f) B(g))$ là trường hợp xấu nhất có thể — bởi vì có $m$ phép toán $\text{OR}$ được gọi khi $g$ chỉ định phép lượng từ hóa bội $m$. Trường hợp xấu nhất giờ đây có thể

<!-- [Vol. 4A | Book Page 231 | PDF Page 248] -->
<a id="page-231"></a>

tệ tới cỡ $B(f)^{2^m}$, nếu toàn bộ việc lượng từ hóa diễn ra ở gần gốc BDD của $f$; con số này chỉ là $O(B(f)^2)$ nếu $m = 1$, nhưng nó có thể trở nên lớn không chịu nổi khi $m$ tăng lên. Mặt khác, nếu toàn bộ việc lượng từ hóa diễn ra ở gần các nút đích, thì thời gian chạy chỉ đơn giản là $O(B(f))$, bất kể độ lớn của $m$. (Xem bài tập 97.)

Một vài lượng từ khác cũng đáng được lưu ý, và dễ tính không kém, mặc dù chúng không nổi tiếng như $\exists$ và $\forall$. *Hiệu Boole* (*Boolean difference*) và *các lượng từ có/không* (*yes/no quantifiers*) được định nghĩa bởi các công thức tương tự như (63):
$$
\mathbb{D} x_j\, f = f_0 \oplus f_1; \qquad \text{⅄} x_j\, f = \bar{f}_0 \wedge f_1; \qquad \mathbb{N} x_j\, f = f_0 \wedge \bar{f}_1. \tag{66}
$$
Hiệu Boole, $\mathbb{D}$, là lượng từ quan trọng nhất trong số này: $\mathbb{D} x_j\, f$ nhận giá trị đúng với mọi giá trị của $\{x_1, \dots, x_{j-1}, x_{j+1}, \dots, x_n\}$ mà tại đó $f$ phụ thuộc vào $x_j$. Nếu biểu diễn đa tuyến tính của $f$ là $f = (x_j g + h) \bmod 2$, trong đó $g$ và $h$ là các đa thức đa tuyến tính theo $\{x_1, \dots, x_{j-1}, x_{j+1}, \dots, x_n\}$, thì $\mathbb{D} x_j\, f = g \bmod 2$. (Xem công thức 7.1.1–(19).) Như vậy $\mathbb{D}$ hoạt động giống như một đạo hàm trong giải tích, trên một trường hữu hạn.

Một hàm Boole $f(x_1, \dots, x_n)$ là đơn điệu (không giảm) khi và chỉ khi $\bigvee_{j=1}^n \mathbb{N} x_j\, f = 0$, điều này cũng tương đương với việc nói rằng $\mathbb{N} x_j\, f = 0$ với mọi $j$. Tuy nhiên, bài tập 105 trình bày một cách nhanh hơn để kiểm tra tính đơn điệu của một BDD.

Bây giờ chúng ta hãy xét một ví dụ chi tiết về phép lượng từ hóa tồn tại có tính minh họa đặc biệt cao. Nếu $G$ là một đồ thị bất kỳ, ta có thể lập các hàm Boole $\text{IND}(x)$ và $\text{KER}(x)$ cho các tập độc lập và các hạt nhân của nó như sau, trong đó $x$ là một véctơ bit với một phần tử $x_v$ cho mỗi đỉnh $v$ của $G$:
$$
\begin{align}
\text{IND}(x) &= \neg \bigvee_{u \frac{\quad}{} v} (x_u \wedge x_v); \tag{67} \\
\text{KER}(x) &= \text{IND}(x) \wedge \bigwedge_v \Bigl(x_v \vee \bigvee_{u \frac{\quad}{} v} x_u\Bigr). \tag{68}
\end{align}
$$
Ta có thể lập một đồ thị mới $\mathcal{G}$ có các đỉnh là các hạt nhân của $G$, cụ thể là các véctơ $x$ sao cho $\text{KER}(x) = 1$. Ta nói rằng hai hạt nhân $x$ và $y$ *kề nhau* (*adjacent*) trong $\mathcal{G}$ nếu chúng chỉ khác nhau tại đúng hai phần tử ứng với $u$ và $v$, trong đó $(x_u, x_v) = (1, 0)$ và $(y_u, y_v) = (0, 1)$, và trong trường hợp đó ta cũng sẽ có $u\frac{\quad}{}v$. Các hạt nhân có thể được xem là những cách nhất định để đặt các quân đánh dấu lên các đỉnh của $G$; việc di chuyển một quân đánh dấu từ một đỉnh sang một đỉnh lân cận sẽ tạo ra một hạt nhân kề với nó. Một cách hình thức, ta định nghĩa
$$
\text{ADJ}(x, y) = [\nu(x \oplus y) = 2] \wedge \text{KER}(x) \wedge \text{KER}(y). \tag{69}
$$
Khi đó $x\frac{\quad}{}y$ trong $\mathcal{G}$ khi và chỉ khi $\text{ADJ}(x, y) = 1$.

Lưu ý rằng, nếu $x = x_1 \dots x_n$, thì hàm $[\nu(x) = 2]$ là hàm đối xứng $S_2(x_1, \dots, x_n)$. Hơn nữa $f(x \oplus y)$ có số nút nhiều nhất gấp $3$ lần số nút của $f(x)$, nếu ta đan xen các biến theo kiểu kéo khóa sao cho thứ tự rẽ nhánh là $(x_1, y_1, \dots, x_n, y_n)$. Vì vậy $B(\text{ADJ})$ sẽ không trở nên quá lớn trừ phi $B(\text{KER})$ lớn.

Phép lượng từ hóa giờ đây giúp ta dễ dàng diễn đạt điều kiện để $x$ là một *đỉnh cô lập* (*isolated vertex*) của $\mathcal{G}$ (một đỉnh có bậc bằng $0$, một hạt nhân không có hạt nhân lân cận nào):
$$
\text{ISO}(x) = \text{KER}(x) \wedge \neg \exists y\, \text{ADJ}(x, y). \tag{70}
$$

Ví dụ, giả sử $G$ là đồ thị của các bang tiếp giáp nhau ở Hoa Kỳ, giống như trong (18). Khi đó mỗi véctơ hạt nhân $x$ có $49$ phần tử $x_v$ với $v \in \{\mathtt{ME}, \mathtt{NH}, \dots, \mathtt{CA}\}$.

<!-- [Vol. 4A | Book Page 232 | PDF Page 249] -->
<a id="page-232"></a>

Đồ thị $\mathcal{G}$ có $266{,}137$ đỉnh, và ta đã nhận xét ở trên rằng kích thước BDD của $\text{IND}(x)$ và $\text{KER}(x)$ lần lượt là $428$ và $780$ (xem (17)). Trong trường hợp này $\text{ADJ}(x, y)$ trong (69) có một BDD chỉ gồm $7260$ nút, mặc dù nó là một hàm của tới $98$ biến Boole. BDD của $\exists y\, \text{ADJ}(x, y)$, mô tả tất cả các hạt nhân $x$ của $G$ có ít nhất một hạt nhân lân cận, hóa ra có $842$ nút; và BDD của $\text{ISO}(x)$ chỉ có $77$ nút. Ta tìm được rằng $G$ có đúng ba hạt nhân cô lập, cụ thể là

![Công thức (71): Hai trong số ba hạt nhân cô lập của đồ thị Hoa Kỳ](../../assets/vol4a/eq_7_1_4_71.png)
$$
\text{[Hai hạt nhân cô lập của đồ thị 49 bang Hoa Kỳ]} \tag{71}
$$
và một hạt nhân thứ ba là sự pha trộn của hai hạt nhân này. Sử dụng các thuật toán ở trên, toàn bộ phép tính này, bắt đầu từ một danh sách các đỉnh và các cạnh của $G$ (chứ không phải của $\mathcal{G}$), có thể được thực hiện với tổng chi phí chỉ khoảng $4$ megamem, trong khoảng $1.6$ megabyte bộ nhớ; tính ra chỉ mất khoảng $15$ lần truy cập bộ nhớ cho mỗi hạt nhân của $G$.

Theo cách tương tự, ta có thể sử dụng các BDD để làm việc với những "đồ thị ẩn" ("implicit graphs") khác, có số lượng đỉnh nhiều hơn mức có thể biểu diễn trực tiếp trong bộ nhớ, nếu các đỉnh đó có thể được đặc trưng hóa như là các véctơ nghiệm của các hàm Boole. Khi các hàm không quá phức tạp, ta có thể trả lời những truy vấn về các đồ thị đó mà ta sẽ không bao giờ trả lời nổi nếu biểu diễn các đỉnh và các cung một cách tường minh.

**\*Phép hợp thành hàm (Functional composition).** *Tuyệt phẩm* (*pièce de résistance*) của các thuật toán BDD đệ quy là một thủ tục tổng quát để tính $f(g_1, g_2, \dots, g_n)$, trong đó $f$ là một hàm cho trước của $\{x_1, x_2, \dots, x_n\}$ và mỗi đối số $g_j$ cũng vậy. Giả sử ta biết một số $m \ge 0$ sao cho $g_j = x_j$ với $m < j \le n$; khi đó thủ tục này có thể được biểu diễn như sau:
$$
\text{COMPOSE}(f, g_1, \dots, g_n) = \begin{cases}
\text{Nếu } f = 0 \text{ hoặc } f = 1\text{, trả về } f\text{.} \\
\text{Ngược lại giả sử } f = (\bar{x}_v?\, f_l \mathbin{:} f_h)\text{, như trong (50);} \\
\text{nếu } v > m\text{, trả về } f\text{; ngược lại, nếu } f(g_1, \dots, g_n) = r \\
\quad \text{có trong bộ nhớ đệm ghi nhớ, trả về } r\text{.} \\
\text{Tính } r_l \leftarrow \text{COMPOSE}(f_l, g_1, \dots, g_n) \\
\quad \text{và } r_h \leftarrow \text{COMPOSE}(f_h, g_1, \dots, g_n)\text{;} \\
\text{đặt } r \leftarrow \text{MUX}(g_v, r_l, r_h) \text{ sử dụng (62);} \\
\text{đưa ‘} f(g_1, \dots, g_n) = r \text{’ vào bộ nhớ đệm, và trả về } r\text{.}
\end{cases}
\tag{72}
$$
Việc biểu diễn các bản ghi nhớ trong bộ nhớ đệm như ‘$f(g_1, \dots, g_n) = r$’ trong thuật toán này hơi lắt léo một chút; ta sẽ thảo luận nó ngay sau đây.

Mặc dù các phép tính ở đây về cơ bản trông giống hệt những gì ta đã thấy trong các phép đệ quy trước, nhưng thực tế lại có một sự khác biệt khổng lồ: Các hàm $r_l$ và $r_h$ trong (72) giờ đây có thể chứa *tất cả* các biến $\{x_1, \dots, x_n\}$, chứ không chỉ các biến $x$ nằm ở gần đáy của các BDD. Vì vậy thời gian chạy của (72) thực sự có thể trở nên khổng lồ. Nhưng cũng có nhiều trường hợp khi mọi thứ phối hợp nhịp nhàng và hiệu quả với nhau. Chẳng hạn, việc tính $[\nu(x \oplus y) = 2]$ trong (69) không gặp chút trở ngại nào.

<!-- [Vol. 4A | Book Page 233 | PDF Page 250] -->
<a id="page-233"></a>

Khóa của một bản ghi nhớ như ‘$f(g_1, \dots, g_n) = r$’ không nên là một đặc tả chi tiết đầy đủ của $(f, g_1, \dots, g_n)$, bởi vì ta muốn băm nó một cách hiệu quả. Do đó ta chỉ lưu trữ ‘$f[G] = r$’, trong đó $G$ là một mã số định danh cho dãy các hàm $(g_1, \dots, g_n)$. Bất cứ khi nào dãy đó thay đổi, ta có thể sử dụng một mã số mới $G$; và ta có thể ghi nhớ các mã số $G$ cho những dãy hàm đặc biệt xuất hiện lặp đi lặp lại trong một phép tính cụ thể, miễn là từng hàm riêng lẻ $g_j$ chưa bị chết. (Xem thêm sơ đồ thay thế trong bài tập 102.)

Hãy quay trở lại đồ thị của các bang tiếp giáp nhau để xét thêm một ví dụ nữa. Đồ thị đó là đồ thị phẳng; giả sử ta muốn tô màu nó bằng bốn màu. Vì các màu có thể được gán các mã $2$-bit $\{00, 01, 10, 11\}$, nên rất dễ biểu diễn các cách tô màu hợp lệ dưới dạng một hàm Boole của $98$ biến nhận giá trị đúng khi và chỉ khi các mã màu $ab$ khác nhau đối với mỗi cặp bang kề nhau:
$$
\begin{aligned}
\text{COLOR}(a_{\mathtt{ME}}, b_{\mathtt{ME}}, \dots, a_{\mathtt{CA}}, b_{\mathtt{CA}}) &= \\
&\mkern-120mu \text{IND}(a_{\mathtt{ME}} \wedge b_{\mathtt{ME}}, \dots, a_{\mathtt{CA}} \wedge b_{\mathtt{CA}}) \wedge \text{IND}(a_{\mathtt{ME}} \wedge \bar{b}_{\mathtt{ME}}, \dots, a_{\mathtt{CA}} \wedge \bar{b}_{\mathtt{CA}}) \\
&\mkern-100mu \wedge \text{IND}(\bar{a}_{\mathtt{ME}} \wedge b_{\mathtt{ME}}, \dots, \bar{a}_{\mathtt{CA}} \wedge b_{\mathtt{CA}}) \wedge \text{IND}(\bar{a}_{\mathtt{ME}} \wedge \bar{b}_{\mathtt{ME}}, \dots, \bar{a}_{\mathtt{CA}} \wedge \bar{b}_{\mathtt{CA}}).
\end{aligned}
\tag{73}
$$
Mỗi hàm trong bốn hàm $\text{IND}$ có một BDD gồm $854$ nút, có thể được tính thông qua (72) với chi phí khoảng $70$ kilomem. Hàm $\text{COLOR}$ hóa ra chỉ có $25579$ nút BDD. Thuật toán C giờ đây nhanh chóng xác lập được rằng tổng số cách tô $4$-màu cho đồ thị này là đúng $25{,}623{,}183{,}458{,}304$ — hoặc, nếu ta chia cho $4!$ để khử tính đối xứng, là khoảng $1.1$ nghìn tỷ. Tổng thời gian cần thiết cho phép tính này, bắt đầu từ một mô tả của đồ thị, là chưa đến $3.5$ megamem, trong $2.2$ megabyte bộ nhớ. (Ta cũng có thể tìm các cách tô $4$-màu *ngẫu nhiên*, v.v.)

**Các hàm khó nhằn (Nasty functions).** Tất nhiên cũng có những hàm của $98$ biến không hề dễ chịu như $\text{COLOR}$ chút nào. Thật vậy, tổng số hàm $98$-biến là $2^{2^{98}}$; bài tập 108 chứng minh rằng có nhiều nhất $2^{2^{46}}$ hàm trong số đó có kích thước BDD nhỏ hơn một nghìn tỷ, và hầu hết các hàm Boole của $98$ biến thực sự đều có $B(f) \approx 2^{98}/98 \approx 3.2 \times 10^{27}$. Đơn giản là không có cách nào nén được $2^{98}$ bit dữ liệu vào một không gian nhỏ, trừ phi khối dữ liệu đó tình cờ có độ dư thừa rất cao.

Trường hợp xấu nhất là gì? Nếu $f$ là một hàm Boole của $n$ biến, thì $B(f)$ có thể lớn đến mức nào? Câu trả lời không khó để khám phá ra, nếu ta xét *biên dạng* (*profile*) của một BDD cho trước, là dãy $(b_0, \dots, b_{n-1}, b_n)$ khi có $b_k$ nút rẽ nhánh trên biến $x_{k+1}$ và $b_n$ nút đích. Rõ ràng
$$
B(f) = b_0 + \cdots + b_{n-1} + b_n. \tag{74}
$$
Ta cũng có $b_0 \le 1$, $b_1 \le 2$, $b_2 \le 4$, $b_3 \le 8$, và tổng quát
$$
b_k \le 2^k, \tag{75}
$$
bởi vì mỗi nút chỉ có hai nhánh. Hơn nữa $b_n = 2$ bất cứ khi nào $f$ không phải là hàm hằng; và $b_{n-1} \le 2$, bởi vì chỉ có hai cách chọn hợp lệ cho các nhánh $\text{LO}$ và $\text{HI}$ của $\textcircled{$n$}$. Thật vậy, ta biết rằng $b_k$ là số lượng *hạt chuỗi* cấp $n - k$ trong bảng chân trị của $f$, cụ thể là số lượng các hàm con phân biệt của $(x_{k+1}, \dots, x_n)$ phụ thuộc vào $x_{k+1}$ sau khi giá trị của $(x_1, \dots, x_k)$ đã được chỉ định. Chỉ có $2^{2^m} - 2^{2^{m-1}}$ hạt chuỗi cấp $m$ là khả dĩ, vì vậy ta phải có
$$
b_k \le 2^{2^{n-k}} - 2^{2^{n-k-1}}, \qquad \text{với } 0 \le k < n. \tag{76}
$$

<!-- [Vol. 4A | Book Page 234 | PDF Page 251] -->
<a id="page-234"></a>

Chẳng hạn, khi $n = 11$, (75) và (76) cho ta biết rằng $(b_0, \dots, b_{11})$ nhiều nhất là
$$
(1, 2, 4, 8, 16, 32, 64, 128, 240, 12, 2, 2). \tag{77}
$$
Do đó $B(f) \le 1 + 2 + \cdots + 128 + 240 + \cdots + 2 = 255 + 256 = 511$ khi $n = 11$.

Cận trên này trên thực tế đạt được với bảng chân trị
$$
00000000\ 00000001\ 00000010\ \dots\ 11111110\ 11111111, \tag{78}
$$
hoặc với bất kỳ xâu nào có độ dài $2^{11}$ là một hoán vị của $256$ byte $8$-bit khả dĩ, bởi vì tất cả các hạt chuỗi $8$-bit rõ ràng đều có mặt, và bởi vì tất cả các bảng con có độ dài $16, 32, \dots, 2^{11}$ rõ ràng đều là các hạt chuỗi. Những ví dụ tương tự có thể được xây dựng cho mọi $n$ (xem bài tập 110). Do đó trường hợp xấu nhất đã được xác định:

**Định lý U.** *Mọi hàm Boole $f(x_1, \dots, x_n)$ đều có $B(f) \le U_n$, trong đó*
$$
U_n = 2 + \sum_{k=0}^{n-1} \min\bigl(2^k, 2^{2^{n-k}} - 2^{2^{n-k-1}}\bigr) = 2^{n - \lambda(n - \lambda n)} + 2^{2^{\lambda(n - \lambda n)}} - 1. \tag{79}
$$
*Hơn nữa, các hàm tường minh $f_n$ thỏa mãn $B(f_n) = U_n$ đều tồn tại với mọi $n$.* $\blacksquare$

Nếu ta thay $\lambda$ bằng $\lg$, vế phải của (79) trở thành $2^n/(n - \lg n) + 2^n/n - 1$. Tổng quát, $U_n$ bằng $u_n$ nhân với $2^n/n$, trong đó hệ số $u_n$ nằm giữa $1$ và $2 + O(\frac{\log n}{n})$. Một BDD với khoảng $2^{n+1}/n$ nút cần khoảng $n + 1 - \lg n$ bit cho mỗi con trỏ trong hai con trỏ ở mỗi nút, cộng thêm $\lg n$ bit để chỉ định biến rẽ nhánh. Vì vậy tổng dung lượng không gian bộ nhớ bị chiếm bởi BDD của bất kỳ hàm nào $f(x_1, \dots, x_n)$ không bao giờ vượt quá khoảng $2^{n+2}$ bit, tức là gấp bốn lần số bit trong bảng chân trị của nó, ngay cả khi $f$ tình cờ là một trong những hàm tồi tệ nhất có thể xét trên phương diện biểu diễn bằng BDD.

Trường hợp trung bình hóa ra gần như giống hệt với trường hợp xấu nhất, nếu ta chọn ngẫu nhiên bảng chân trị của $f$ từ tất cả $2^{2^n}$ khả năng. Một lần nữa các phép tính lại rất trực tiếp: Số lượng trung bình các nút $\textcircled{$\scriptstyle k+1$}$ bằng đúng
$$
\hat{b}_k = \bigl(2^{2^{n-k}} - 2^{2^{n-k-1}}\bigr)\bigl(2^{2^n} - (2^{2^{n-k}} - 1)^{2^k}\bigr) \big/ 2^{2^n}, \tag{80}
$$
bởi vì có $2^{2^{n-k}} - 2^{2^{n-k-1}}$ hạt chuỗi cấp $n - k$ và $(2^{2^{n-k}} - 1)^{2^k}$ bảng chân trị mà trong đó một hạt chuỗi cụ thể nào đó không xuất hiện. Bài tập 112 chỉ ra rằng đại lượng trông có vẻ phức tạp $\hat{b}_k$ này luôn nằm cực kỳ sát với ước lượng trường hợp xấu nhất $\min(2^k, 2^{2^{n-k}} - 2^{2^{n-k-1}})$, ngoại trừ tại hai giá trị của $k$. Các mức ngoại lệ này xảy ra khi $k \approx 2^{n-k}$ và hàm "$\min$" có ít tác dụng. Ví dụ, biên dạng trung bình $(\hat{b}_0, \dots, \hat{b}_{n-1}, \hat{b}_n)$ khi $n = 11$ xấp xỉ bằng
$$
(1.0, 2.0, 4.0, 8.0, 16.0, 32.0, 64.0, 127.4, 151.9, 12.0, 2.0, 2.0) \tag{81}
$$
khi được làm tròn tới một chữ số thập phân, và các giá trị này hầu như không thể phân biệt được với trường hợp xấu nhất (77) ngoại trừ khi $k = 7$ hoặc $8$.

Một khái niệm có liên quan được gọi là một *tựa-BDD* (*quasi-BDD*), hay "QDD", cũng rất quan trọng. Mọi hàm đều có một QDD duy nhất, tương tự như BDD của nó ngoại trừ việc nút gốc luôn là $\textcircled{1}$, và mọi nút $\textcircled{$k$}$ với $k < n$ đều rẽ nhánh sang hai nút $\textcircled{$\scriptstyle k+1$}$; do đó mọi đường đi từ gốc tới một nút đích đều có độ dài bằng $n$. Để làm được điều này,

<!-- [Vol. 4A | Book Page 235 | PDF Page 252] -->
<a id="page-235"></a>

ta cho phép hai con trỏ $\text{LO}$ và $\text{HI}$ của một nút QDD được giống hệt nhau. Nhưng QDD vẫn phải được rút gọn, theo nghĩa là các nút khác nhau không thể có cùng cặp hai con trỏ $(\text{LO}, \text{HI})$. Ví dụ, QDD cho $\langle x_1 x_2 x_3 \rangle$ là

![Công thức (82): QDD cho hàm trung vị \langle x_1 x_2 x_3 \rangle](../../assets/vol4a/eq_7_1_4_82.png)
$$
\text{[QDD kích thước 8 cho } \langle x_1 x_2 x_3 \rangle\text{]}; \tag{82}
$$
nó có nhiều hơn hai nút so với BDD tương ứng trong Hình 21. Lưu ý rằng các trường $\mathtt{V}$ là dư thừa trong một QDD, vì vậy chúng không cần phải có mặt trong bộ nhớ.

*Tựa-biên-dạng* (*quasi-profile*) của một hàm là $(q_0, \dots, q_{n-1}, q_n)$, trong đó $q_{k-1}$ là số lượng nút $\textcircled{$k$}$ trong QDD. Dễ thấy rằng $q_k$ cũng là số lượng các *bảng con* phân biệt cấp $n - k$ trong bảng chân trị, giống hệt như $b_k$ là số lượng các hạt chuỗi phân biệt. Mọi hạt chuỗi đều là một bảng con, vì vậy ta có
$$
q_k \ge b_k, \qquad \text{với } 0 \le k \le n. \tag{83}
$$
Hơn nữa, bài tập 115 chứng minh rằng
$$
q_k \le 1 + b_0 + \cdots + b_{k-1} \quad \text{và} \quad q_k \le b_k + \cdots + b_n, \qquad \text{với } 0 \le k \le n. \tag{84}
$$
Hệ quả là mỗi phần tử của tựa-biên-dạng đều là một cận dưới cho kích thước BDD:
$$
B(f) \ge 2q_k - 1, \qquad \text{với } 0 \le k \le n. \tag{85}
$$

Đặt $Q(f) = q_0 + \cdots + q_{n-1} + q_n$ là tổng kích thước QDD của $f$. Hiển nhiên ta có $Q(f) \ge B(f)$, theo (83). Mặt khác $Q(f)$ không thể lớn hơn $B(f)$ quá nhiều, bởi vì (84) suy ra rằng
$$
Q(f) \le \frac{n + 1}{2}\bigl(B(f) + 1\bigr). \tag{86}
$$
Các bài tập 116 và 117 khám phá những tính chất cơ bản khác của các tựa-biên-dạng.

Bảng chân trị trường hợp xấu nhất (78) thực chất tương ứng với một hàm quen thuộc mà ta đã từng gặp, bộ dồn kênh $8$-đường
$$
M_3(x_9, x_{10}, x_{11}; x_1, \dots, x_8) = x_{1+(x_9 x_{10} x_{11})_2}. \tag{87}
$$
Nhưng ta đã đánh số lại các biến một cách oái oăm sao cho việc dồn kênh giờ đây diễn ra theo *ba biến cuối cùng* $(x_9, x_{10}, x_{11})$, thay vì ba biến đầu tiên như trong công thức (30). Thay đổi đơn giản này đối với thứ tự các biến đã đẩy kích thước BDD của $M_3$ từ $17$ vọt lên $511$; và một thay đổi tương tự khi $n = 2^m + m$ sẽ làm cho $B(M_m)$ thực hiện một cú nhảy khổng lồ từ $2n - 2m + 1$ lên tới $2^{n-m+1} - 1$.

R. E. Bryant đã giới thiệu một bộ dồn kênh "tự ngắm rốn mình" ("navel-gazing") thú vị được gọi là *hàm bit có trọng số ẩn* (*hidden weighted bit function*), được định nghĩa như sau:
$$
h_n(x_1, \dots, x_n) = x_{x_1 + \cdots + x_n} = x_{\nu x}, \tag{88}
$$
với quy ước rằng $x_0 = 0$. Ví dụ, $h_4(x_1, x_2, x_3, x_4)$ có bảng chân trị là $0000\,0111\,1001\,1011$. Ông đã chứng minh [*IEEE Trans.* **C-40** (1991), 208–210] rằng $h_n$ có một BDD lớn, bất kể ta có cố gắng đánh số lại các biến của nó như thế nào đi chăng nữa.

<!-- [Vol. 4A | Book Page 236 | PDF Page 253] -->
<a id="page-236"></a>

Với thứ tự chuẩn của các biến, biên dạng $(b_0, \dots, b_{11})$ của $h_{11}$ là
$$
(1, 2, 4, 8, 15, 27, 46, 40, 18, 7, 2, 2); \tag{89}
$$
do đó $B(h_{11}) = 172$. Nửa đầu của biên dạng này thực chất là dãy Fibonacci được ngụy trang đôi chút, với $b_k = F_{k+4} - k - 2$. Tổng quát, $h_n$ luôn có giá trị $b_k$ này với $k < n/2$; như vậy các số đếm biên dạng ban đầu của nó tăng với cỡ $\phi^k$ thay vì tốc độ trường hợp xấu nhất là $2^k$. Tốc độ tăng này chững lại sau khi $k$ vượt qua $n/2$, sao cho, chẳng hạn, $B(h_{32})$ chỉ ở mức khiêm tốn là $86{,}636$. Nhưng sự tăng trưởng hàm mũ rốt cuộc vẫn chiếm ưu thế, và $B(h_{100})$ lớn đến mức ngút ngàn: $17{,}530{,}618{,}296{,}680$. (Khi $n = 100$, phần tử biên dạng lớn nhất là $b_{59} = 2{,}947{,}635{,}944{,}748$, làm lu mờ hoàn toàn tổng $b_0 + \cdots + b_{49} = 139{,}583{,}861{,}115$.) Bài tập 125 chứng minh rằng $B(h_n)$ tiệm cận với $c \chi^n + O(n^2)$, trong đó
$$
\begin{aligned}
\chi &= \frac{\sqrt[3]{27 - \sqrt{621}} + \sqrt[3]{27 + \sqrt{621}}}{\sqrt[3]{54}} \\
&= 1.32471\,79572\,44746\,02596\,09088\,54478\,09734\,07344+
\end{aligned}
\tag{90}
$$
được gọi là "hằng số dẻo" ("plastic constant"), nghiệm dương của phương trình $\chi^3 = \chi + 1$, và hệ số $c$ là $7\chi - 1 + 14/(3 + 2\chi) \approx 10.75115$.

Mặt khác, ta có thể làm tốt hơn đáng kể nếu thay đổi thứ tự kiểm tra các biến trong BDD. Nếu $f(x_1, \dots, x_n)$ là một hàm Boole bất kỳ và nếu $\pi$ là một phép hoán vị bất kỳ của $\{1, \dots, n\}$, ta hãy viết
$$
f^\pi(x_1, \dots, x_n) = f(x_{1\pi}, \dots, x_{n\pi}). \tag{91}
$$
Ví dụ, nếu $f(x_1, x_2, x_3, x_4) = (x_3 \vee (x_1 \wedge x_4)) \wedge (\bar{x}_2 \vee \bar{x}_4)$ và nếu $(1\pi, 2\pi, 3\pi, 4\pi) = (3, 2, 4, 1)$, thì $f^\pi(x_1, x_2, x_3, x_4) = (x_4 \vee (x_3 \wedge x_1)) \wedge (\bar{x}_2 \vee \bar{x}_1)$; và ta có $B(f) = 10$, $B(f^\pi) = 6$ bởi vì các BDD là

![Công thức (92): Các BDD cho f và f^\pi](../../assets/vol4a/eq_7_1_4_92.png)
$$
f \text{ (kích thước 10)}, \qquad f^\pi \text{ (kích thước 6)}. \tag{92}
$$
BDD của $f^\pi$ tương ứng với một BDD của $f$ có thứ tự phi chuẩn, trong đó một nhánh đi từ $\textcircled{$i$}$ tới $\textcircled{$j$}$ chỉ được phép khi $i\pi < j\pi$:

![Công thức (93): BDD có thứ tự phi chuẩn cho f](../../assets/vol4a/eq_7_1_4_93.png)
$$
f \text{ với thứ tự } (4, 2, 1, 3). \tag{93}
$$
Nút gốc là $\textcircled{$i$}$, trong đó $i = 1\pi^-$ là chỉ số sao cho $i\pi = 1$. Khi các biến rẽ nhánh được liệt kê từ trên xuống dưới, ta có $(4\pi, 2\pi, 1\pi, 3\pi) = (1, 2, 3, 4)$.

<!-- [Vol. 4A | Book Page 237 | PDF Page 254] -->
<a id="page-237"></a>

Áp dụng những ý tưởng này cho hàm bit có trọng số ẩn, ta có
$$
h_n^\pi(x_1, \dots, x_n) = x_{(x_1 + \cdots + x_n)\pi}, \tag{94}
$$
với quy ước rằng $0\pi = 0$ và $x_0 = 0$. Ví dụ, $h_3^\pi(0, 0, 1) = 1$ nếu $(1\pi, 2\pi, 3\pi) = (3, 1, 2)$, bởi vì $x_{(x_1+x_2+x_3)\pi} = x_3 = 1$. (Xem bài tập 120.)

Phần tử $q_k$ của tựa-biên-dạng đếm số lượng các hàm con phân biệt nảy sinh khi giá trị của $x_1$ đến $x_k$ đã được biết. Sử dụng (94), ta có thể biểu diễn tất cả các hàm con như vậy thông qua một *bảng tùy chọn* (*slate of options*) $[r_0, \dots, r_{n-k}]$, trong đó $r_j$ là kết quả của hàm con khi $x_{k+1} + \cdots + x_n = j$. Giả sử $x_1 = c_1, \dots, x_k = c_k$, và đặt $s = c_1 + \cdots + c_k$. Khi đó $r_j = c_{(s+j)\pi}$ nếu $(s + j)\pi \le k$; ngược lại $r_j = x_{(s+j)\pi}$. Tuy nhiên, ta đặt $r_0 \leftarrow 0$ nếu $s\pi > k$, và $r_{n-k} \leftarrow 1$ nếu $(s + n - k)\pi > k$, sao cho tùy chọn đầu tiên và tùy chọn cuối cùng của mọi bảng tùy chọn đều là hằng số.

Ví dụ, các tính toán cho thấy rằng phép hoán vị $1\pi \dots 100\pi$ sau đây làm giảm kích thước BDD của $h_{100}$ từ $17.5$ nghìn tỷ xuống còn $B(h_{100}^\pi) = 1{,}124{,}432{,}105$:
$$
\begin{array}{r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r}
2 & 4 & 6 & 8 & 10 & 12 & 14 & 16 & 18 & 20 & 97 & 57 & 77 & 37 & 87 & 47 & 67 & 27 & 92 & 52 \\
72 & 32 & 82 & 42 & 62 & 22 & 100 & 60 & 80 & 40 & 90 & 50 & 70 & 30 & 95 & 55 & 75 & 35 & 85 & 45 \\
65 & 25 & 98 & 58 & 78 & 38 & 88 & 48 & 68 & 28 & 93 & 53 & 73 & 33 & 83 & 43 & 63 & 23 & 99 & 59 \\
79 & 39 & 89 & 49 & 69 & 29 & 94 & 54 & 74 & 34 & 84 & 44 & 64 & 24 & 96 & 56 & 76 & 36 & 86 & 46 \\
66 & 26 & 91 & 51 & 71 & 31 & 81 & 41 & 61 & 21 & 19 & 17 & 15 & 13 & 11 & 9 & 7 & 5 & 3 & 1
\end{array}
\tag{95}
$$
Những phép tính như vậy có thể dựa trên việc liệt kê tất cả các bảng tùy chọn có thể phát sinh, với $0 \le s \le k \le n$. Giả sử ta đã kiểm tra $x_1, \dots, x_{83}$ và thấy rằng $x_j = [j \le 42]$, chẳng hạn, với $1 \le j \le 83$. Khi đó $s = 42$; và hàm con của $17$ biến còn lại $(x_{84}, \dots, x_{100})$ được cho bởi bảng tùy chọn $[r_0, \dots, r_{17}] = [c_{25}, x_{98}, c_{58}, c_{78}, c_{38}, x_{88}, c_{48}, c_{68}, c_{28}, x_{93}, c_{53}, c_{73}, c_{33}, c_{83}, c_{43}, c_{63}, c_{23}, x_{99}]$, rút gọn về
$$
[1, x_{98}, 0, 0, 1, x_{88}, 0, 0, 1, x_{93}, 0, 0, 1, 0, 0, 0, 1, 1]. \tag{96}
$$
Đây là một trong số $2^{14}$ hàm con được đếm bởi $q_{83}$ khi $s = 42$. Bài tập 124 giải thích cách xử lý tương tự đối với các giá trị khác của $k$ và $s$.

Giờ đây chúng ta đã sẵn sàng để chứng minh định lý của Bryant:

**Định lý B.** *Kích thước BDD của $h_n^\pi$ vượt quá $2^{\lfloor n/5 \rfloor}$, với mọi phép hoán vị $\pi$.*

*Chứng minh.* Trước hết hãy nhận xét rằng hai hàm con của $h_n^\pi$ bằng nhau khi và chỉ khi chúng có cùng bảng tùy chọn. Bởi lẽ nếu $[r_0, \dots, r_{n-k}] \ne [r'_0, \dots, r'_{n-k}]$, giả sử $r_j \ne r'_j$. Nếu cả $r_j$ lẫn $r'_j$ đều là hằng số, thì hai hàm con nhận giá trị khác nhau khi $x_{k+1} + \cdots + x_n = j$. Nếu $r_j$ là hằng số nhưng $r'_j = x_i$, ta có $0 < j < n - k$; hai hàm con khác nhau bởi vì $x_{k+1} + \cdots + x_n$ có thể bằng $j$ với $x_i \ne r_j$. Còn nếu $r_j = x_i$ nhưng $r'_j = x_{i'}$ với $i \ne i'$, ta có thể có $x_{k+1} + \cdots + x_n = j$ với $x_i \ne x_{i'}$. (Trường hợp cuối chỉ có thể phát sinh khi các bảng tùy chọn tương ứng với hai độ dịch $s$ và $s'$ khác nhau.)

Do đó $q_k$ là số lượng các bảng tùy chọn khác nhau $[r_0, \dots, r_{n-k}]$. Bài tập 123 chứng minh rằng con số này, với $k$, $n$, và $s$ cho trước bất kỳ như đã mô tả ở trên, bằng đúng
$$
\binom{w}{w - s} + \binom{w}{w - s + 1} + \cdots + \binom{w}{k - s} = \binom{w}{s + w - k} + \cdots + \binom{w}{s - 1} + \binom{w}{s}, \tag{97}
$$
trong đó $w$ là số lượng chỉ số $j$ sao cho $s \le j \le s + n - k$ và $j\pi \le k$.

Bây giờ hãy xét trường hợp $k = \lfloor 3n/5 \rfloor + 1$, và đặt $s = k - \lceil n/2 \rceil$, $s' = \lfloor n/2 \rfloor + 1$. (Hãy hình dung $n = 100$, $k = 61$, $s = 11$, $s' = 51$. Ta có thể giả sử rằng $n \ge 10$.) Khi đó

<!-- [Vol. 4A | Book Page 238 | PDF Page 255] -->
<a id="page-238"></a>

$w + w' = k - w''$, trong đó $w''$ đếm các chỉ số có $j\pi \le k$ và hoặc $j < s$ hoặc $j > s' + n - k$. Vì $w'' \le (s - 1) + (k - s') = 2k - 2 - n$, ta phải có $w + w' \ge n + 2 - k = \lceil 2n/5 \rceil + 1$. Do đó hoặc $w > \lfloor n/5 \rfloor$ hoặc $w' > \lfloor n/5 \rfloor$; và trong cả hai trường hợp (97) đều vượt quá $2^{\lfloor n/5 \rfloor - 1}$. Định lý suy ra từ (85). $\blacksquare$

Ngược lại, luôn tồn tại một phép hoán vị $\pi$ sao cho $B(h_n^\pi) = O(2^{0.2029n})$, mặc dù hằng số ẩn dưới ký hiệu $O$ là khá lớn. Kết quả này đã được chứng minh bởi B. Bollig, M. Löbbing, M. Sauerhoff, và I. Wegener, *Theoretical Informatics and Applications* **33** (1999), 103–115, sử dụng một phép hoán vị giống như (95): Các chỉ số đầu tiên, với $j\pi \le n/5$, được lấy luân phiên từ $j > 9n/10$ và $j \le n/10$; các chỉ số còn lại được sắp thứ tự bằng cách đọc biểu diễn nhị phân của $9n/10 - j$ từ phải sang trái (*thứ tự từ điển ngược* — *colex order*).

Hãy cùng điểm qua một ví dụ đơn giản hơn nhiều, *hàm hoán vị* (*permutation function*) $P_m(x_1, \dots, x_{m^2})$, bằng $1$ khi và chỉ khi ma trận nhị phân có $x_{(i-1)m+j}$ ở hàng $i$ và cột $j$ là một ma trận hoán vị:
$$
\begin{aligned}
P_m(x_1, \dots, x_{m^2}) &= \bigwedge_{i=1}^m S_1(x_{(i-1)m+1}, x_{(i-1)m+2}, \dots, x_{(i-1)m+m}) \\
&\qquad \wedge \bigwedge_{j=1}^m S_1(x_j, x_{m+j}, \dots, x_{m^2-m+j}).
\end{aligned}
\tag{98}
$$
Mặc dù rất đơn giản, hàm này không thể được biểu diễn bằng một BDD nhỏ, dưới bất kỳ cách sắp xếp lại thứ tự nào của các biến của nó:

**Định lý K.** *Kích thước BDD của $P_m^\pi$ vượt quá $m 2^{m-1}$, với mọi phép hoán vị $\pi$.*

*Chứng minh.* [Xem I. Wegener, *Branching Programs and Binary Decision Diagrams* (SIAM, 2000), Định lý 4.12.3.] Cho BDD của $P_m^\pi$, hãy lưu ý rằng mỗi véctơ trong số $m!$ véctơ $x$ thỏa mãn $P_m^\pi(x) = 1$ đều vạch ra một đường đi có độ dài $n = m^2$ từ nút gốc tới $\boxed{\top}$; mọi biến đều phải được kiểm tra. Gọi $v_k(x)$ là nút mà từ đó đường đi của $x$ rẽ theo nhánh $\text{HI}$ lần thứ $k$. Nút này rẽ nhánh trên giá trị ở hàng $i$ và cột $j$ của ma trận đã cho, với một cặp $(i, j) = (i_k(x), j_k(x))$ nào đó.

Giả sử $v_k(x) = v_{k'}(x')$, với $x \ne x'$. Xây dựng $x''$ bằng cách cho nó trùng với $x$ từ đầu cho tới trước $v_k(x)$ và trùng với $x'$ kể từ đó trở đi. Khi đó $P_m^\pi(x'') = 1$; hệ quả là ta phải có $k = k'$. Thực tế, lập luận này chỉ ra rằng ta cũng phải có
$$
\begin{aligned}
\{i_1(x), i_2(x), \dots, i_{k-1}(x)\} &= \{i_1(x'), i_2(x'), \dots, i_{k-1}(x')\} \\
\text{và } \{j_1(x), j_2(x), \dots, j_{k-1}(x)\} &= \{j_1(x'), j_2(x'), \dots, j_{k-1}(x')\}.
\end{aligned}
\tag{99}
$$

Hãy tưởng tượng có $m$ màu vé, với $m!$ chiếc vé cho mỗi màu. Đặt một chiếc vé màu $k$ lên nút $v_k(x)$, với mọi $k$ và mọi $x$. Khi đó không có nút nào nhận các vé khác màu nhau; và không có nút màu $k$ nào nhận tổng cộng nhiều hơn $(k - 1)!\,(m - k)!$ chiếc vé, theo công thức (99). Do đó phải có ít nhất $m!/((k - 1)!\,(m - k)!) = k\binom{m}{k}$ nút khác nhau nhận các vé màu $k$. Lấy tổng theo $k$ cho ta $m 2^{m-1}$ nút không phải nút đích. $\blacksquare$

Bài tập 184 chỉ ra rằng $B(P_m)$ nhỏ hơn $m 2^{m+1}$, vì vậy cận dưới trong Định lý K gần như là tối ưu ngoại trừ một thừa số bằng $4$. Mặc dù kích thước tăng theo hàm mũ, hành vi này không đến nỗi tồi tệ một cách tuyệt vọng, bởi vì $m = \sqrt{n}$. Chẳng hạn, $B(P_{20})$ chỉ là $38{,}797{,}317$, mặc dù $P_{20}$ là một hàm Boole của $400$ biến.

<!-- [Vol. 4A | Book Page 239 | PDF Page 256] -->
<a id="page-239"></a>

**\*Tối ưu hóa thứ tự.** Gọi $B_{\min}(f)$ và $B_{\max}(f)$ lần lượt là giá trị nhỏ nhất và lớn nhất của $B(f^\pi)$, lấy trên tất cả các phép hoán vị $\pi$ có thể quy định một thứ tự cho các biến. Ta đã thấy một vài trường hợp mà ở đó $B_{\min}$ và $B_{\max}$ khác nhau một trời một vực; ví dụ, bộ dồn kênh $2^m$-đường có $B_{\min}(M_m) \approx 2n$ và $B_{\max}(M_m) \approx 2^n/n$, khi $n = 2^m + m$. Và quả thực, những hàm đơn giản mà đối với chúng một thứ tự tốt đóng vai trò sống còn hoàn toàn không phải là chuyện hiếm gặp. Hãy xét, chẳng hạn,
$$
f(x_1, x_2, \dots, x_n) = (\bar{x}_1 \vee x_2) \wedge (\bar{x}_3 \vee x_4) \wedge \cdots \wedge (\bar{x}_{n-1} \vee x_n), \quad n \text{ chẵn}; \tag{100}
$$
đây là *hàm tập con* (*subset function*) quan trọng $[x_1 x_3 \dots x_{n-1} \subseteq x_2 x_4 \dots x_n]$, và ta có $B(f) = B_{\min}(f) = n + 2$. Nhưng kích thước BDD bùng nổ lên tới $B(f^\pi) = B_{\max}(f) = 2^{n/2+1}$ khi $\pi$ là "thứ tự ống đàn đại phong cầm" ("organ-pipe order"), cụ thể là thứ tự mà với nó
$$
f^\pi(x_1, x_2, \dots, x_n) = (\bar{x}_1 \vee x_n) \wedge (\bar{x}_2 \vee x_{n-1}) \wedge \cdots \wedge (\bar{x}_{n/2} \vee x_{n/2+1}). \tag{101}
$$
Và hành vi tồi tệ tương tự cũng xảy ra đối với thứ tự $[x_1 \dots x_{n/2} \subseteq x_{n/2+1} \dots x_n]$. Trong những thứ tự này, BDD phải "ghi nhớ" trạng thái của $n/2$ biến, trong khi công thức ban đầu (100) cần rất ít bộ nhớ.

Mọi hàm Boole $f$ đều có một *biểu đồ biên dạng tổng thể* (*master profile chart*), gói gọn tập hợp tất cả các kích thước khả dĩ $B(f^\pi)$ của nó. Nếu $f$ có $n$ biến, biểu đồ này có $2^n$ đỉnh, mỗi đỉnh ứng với một tập con của các biến; và nó có $n 2^{n-1}$ cạnh, mỗi cạnh ứng với một cặp tập con chỉ khác nhau đúng một phần tử. Ví dụ, biểu đồ biên dạng tổng thể cho hàm trong (92) và (93) là

![Công thức (102): Biểu đồ biên dạng tổng thể cho một hàm 4 biến](../../assets/vol4a/eq_7_1_4_102.png)
$$
\text{[Biểu đồ biên dạng tổng thể trên các tập con của } \{1, 2, 3, 4\}\text{]}. \tag{102}
$$

Mỗi cạnh có một trọng số, được minh họa ở đây bằng số lượng đường kẻ; chẳng hạn, trọng số giữa $\{1, 2\}$ và $\{1, 2, 3\}$ là $3$. Biểu đồ này có ý nghĩa giải thích như sau: *Nếu $X$ là một tập con gồm $k$ biến, và nếu $x \notin X$, thì trọng số giữa $X$ và $X \cup x$ là số lượng các hàm con của $f$ phụ thuộc vào $x$ khi các biến của $X$ đã được thay thế bằng các hằng số theo tất cả $2^k$ cách khả dĩ.* Ví dụ, nếu $X = \{1, 2\}$, ta có $f(0, 0, x_3, x_4) = x_3$, $f(0, 1, x_3, x_4) = f(1, 1, x_3, x_4) = x_3 \wedge \bar{x}_4$, và $f(1, 0, x_3, x_4) = x_3 \vee x_4$; cả ba hàm con này đều phụ thuộc vào $x_3$, nhưng chỉ có hai trong số chúng phụ thuộc vào $x_4$, như được hiển thị ở các trọng số ngay bên dưới $\{1, 2\}$.

Có $n!$ đường đi có độ dài $n$ từ $\emptyset$ tới $\{1, \dots, n\}$, và ta có thể cho đường đi $\emptyset \to \{a_1\} \to \{a_1, a_2\} \to \cdots \to \{a_1, \dots, a_n\}$ tương ứng với phép hoán vị $\pi$ nếu $a_1\pi = 1$, $a_2\pi = 2$, $\dots$, $a_n\pi = n$. Khi đó tổng các trọng số trên đường đi $\pi$ chính là $B(f^\pi)$, nếu ta cộng thêm $2$ cho các nút đích. Ví dụ, đường đi $\emptyset \to \{4\} \to \{2, 4\} \to \{1, 2, 4\} \to \{1, 2, 3, 4\}$ mang lại cách duy nhất để đạt được $B(f^\pi) = 6$ như trong (93).

<!-- [Vol. 4A | Book Page 240 | PDF Page 257] -->
<a id="page-240"></a>

Lưu ý rằng biểu đồ biên dạng tổng thể là một đồ thị quen thuộc, khối lập phương $n$-chiều ($n$-cube), mà các cạnh của nó đã được trang trí sao cho chúng đếm số lượng hạt chuỗi trong các tập hợp hàm con khác nhau. Đồ thị này có kích thước hàm mũ, $n 2^{n-1}$; tuy nhiên nó vẫn nhỏ hơn nhiều so với tổng số phép hoán vị, $n!$. Khi $n$ bằng, chẳng hạn, $25$ hoặc nhỏ hơn, bài tập 138 chỉ ra rằng toàn bộ biểu đồ có thể được tính mà không gặp nhiều khó khăn, và ta có thể tìm được một phép hoán vị tối ưu cho bất kỳ hàm cho trước nào. Ví dụ, hàm bit có trọng số ẩn hóa ra có $B_{\min}(h_{25}) = 2090$ và $B_{\max}(h_{25}) = 35441$; giá trị nhỏ nhất đạt được với $(1\pi, \dots, 25\pi) = (3, 5, 7, 9, 11, 13, 15, 17, 25, 24, 23, 22, 21, 20, 19, 18, 16, 14, 12, 10, 8, 6, 4, 2, 1)$, trong khi giá trị lớn nhất là kết quả từ một phép hoán vị kỳ lạ $(22, 19, 17, 25, 15, 13, 11, 10, 9, 8, 7, 24, 6, 5, 4, 3, 2, 12, 1, 14, 23, 16, 18, 20, 21)$ kiểm tra nhiều biến "ở giữa" trước tiên.

Thay vì tính toàn bộ biểu đồ biên dạng tổng thể, đôi khi ta có thể tiết kiệm thời gian bằng cách chỉ tìm hiểu vừa đủ về nó để xác định một đường đi có trọng số nhỏ nhất. (Xem bài tập 140.) Nhưng khi $n$ tăng lên và các hàm trở nên kỳ dị hơn, ta khó có khả năng xác định được chính xác $B_{\min}(f)$, bởi vì bài toán tìm thứ tự tốt nhất là NP-đầy đủ (xem bài tập 137).

Ta đã định nghĩa biên dạng và tựa-biên-dạng của một hàm Boole đơn lẻ $f$, nhưng những ý tưởng tương tự cũng áp dụng được cho một cơ sở BDD tùy ý chứa $m$ hàm $\{f_1, \dots, f_m\}$. Cụ thể, biên dạng là $(b_0, \dots, b_n)$ khi có $b_k$ nút ở mức $k$, và tựa-biên-dạng là $(q_0, \dots, q_n)$ khi có $q_k$ nút ở mức $k$ của cơ sở QDD tương ứng; các bảng chân trị của các hàm có $b_k$ hạt chuỗi khác nhau thuộc cấp $n - k$, và $q_k$ bảng con khác nhau. Ví dụ, biên dạng của các hàm cộng $(4 + 4)$-bit $\{f_1, f_2, f_3, f_4, f_5\}$ trong (36) là $(2, 4, 3, 6, 3, 6, 3, 2, 2)$, và tựa-biên-dạng của chúng được tính trong bài tập 144. Tương tự, khái niệm biểu đồ biên dạng tổng thể cũng áp dụng cho $m$ hàm có các biến được sắp xếp lại thứ tự đồng thời; và ta có thể sử dụng nó để tìm $B_{\min}(f_1, \dots, f_m)$ cùng $B_{\max}(f_1, \dots, f_m)$, giá trị nhỏ nhất và lớn nhất của $b_0 + \cdots + b_n$ lấy trên tất cả các biên dạng.

**\*Sắp xếp lại thứ tự cục bộ (Local reordering).** Điều gì xảy ra với một cơ sở BDD khi ta quyết định rẽ nhánh trên $x_2$ trước, rồi sau đó mới đến $x_1, x_3, \dots, x_n$? Hình 26 cho thấy cấu trúc của hai mức trên cùng có thể thay đổi một cách kịch liệt, nhưng tất cả các mức khác đều giữ nguyên như cũ.

Một phân tích kỹ hơn cho thấy rằng, trên thực tế, quy trình đổi chỗ hai mức này không hề khó hiểu hay khó cài đặt. Các nút $\textcircled{1}$ trước khi đổi chỗ có thể được chia thành hai loại, "vướng" ("tangled") và "đơn độc" ("solitary"), tùy thuộc vào việc chúng có các nút $\textcircled{2}$ làm hậu duệ hay không; chẳng hạn, có ba nút vướng ở bên trái của Hình 26, được trỏ tới bởi $s_1$, $s_2$, và $s_3$, trong khi $s_4$ trỏ tới một nút đơn độc. Tương tự, các nút $\textcircled{2}$ trước khi đổi chỗ hoặc là "hiện" ("visible") hoặc là "ẩn" ("hidden"), tùy thuộc vào việc chúng là các hàm nguồn độc lập hay chỉ có thể đi tới được từ các nút $\textcircled{1}$; cả bốn nút $\textcircled{2}$ ở bên trái của Hình 26 đều là nút ẩn.

Sau khi đổi chỗ, các nút $\textcircled{1}$ đơn độc chỉ đơn giản là dịch xuống một mức; nhưng các nút vướng bị biến hình thành các nút $\textcircled{2}$, theo một quy trình mà ta sẽ giải thích ngay sau đây. Các nút $\textcircled{2}$ ẩn sẽ biến mất, nếu có, còn các nút hiện chỉ đơn giản là dịch lên mức trên cùng. Các nút bổ sung cũng có thể phát sinh trong quá trình biến hình; những nút như vậy, có nhãn $\textcircled{1}$, được gọi là "lính mới" ("newbies"). Ví dụ, có hai lính mới xuất hiện phía trên $t_2$ ở bên phải của Hình 26. Quy trình này làm giảm tổng số nút khi và chỉ khi số lượng nút ẩn nhiều hơn số lượng lính mới.
