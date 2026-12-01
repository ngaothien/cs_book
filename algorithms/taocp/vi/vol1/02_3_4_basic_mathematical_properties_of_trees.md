<!-- [Vol. 1 | Book Page 362 | PDF Page 378] -->
<a id="page-362"></a>

### 2.3.4. Các tính chất toán học cơ bản của cây

Các cấu trúc cây đã là đối tượng của những nghiên cứu toán học sâu rộng trong nhiều năm, từ rất lâu trước khi máy tính ra đời, và nhiều sự kiện thú vị đã được khám phá về chúng. Trong mục này, chúng ta sẽ khảo sát lý thuyết toán học về cây, điều này không chỉ giúp chúng ta hiểu sâu sắc hơn về bản chất của các cấu trúc cây mà còn có những ứng dụng quan trọng cho các thuật toán máy tính.

Những độc giả không chuyên về toán được khuyên nên chuyển thẳng tới tiểu mục 2.3.4.5, nơi thảo luận một số chủ đề thường xuyên xuất hiện trong các ứng dụng mà chúng ta sẽ nghiên cứu về sau.

Nội dung dưới đây chủ yếu xuất phát từ một lĩnh vực toán học rộng lớn hơn được gọi là lý thuyết đồ thị. Đáng tiếc là có lẽ sẽ không bao giờ có một hệ thống thuật ngữ chuẩn mực trong lĩnh vực này, và do đó tác giả đã làm theo thông lệ của các cuốn sách đương đại về lý thuyết đồ thị, đó là sử dụng những từ ngữ tương tự nhưng không hoàn toàn giống với các thuật ngữ được dùng trong bất kỳ cuốn sách *nào khác* về lý thuyết đồ thị. Trong các tiểu mục tiếp theo (và thực sự là xuyên suốt cuốn sách này), tác giả đã cố gắng chọn những từ ngắn gọn, giàu tính mô tả cho các khái niệm quan trọng, được tuyển chọn từ những thuật ngữ tương đối thông dụng và không mâu thuẫn gay gắt với các hệ thuật ngữ phổ biến khác. Cách đặt tên được dùng ở đây cũng thiên về các ứng dụng máy tính. Chẳng hạn, một kỹ sư điện có thể thích gọi là "cây" cho thứ mà chúng ta gọi là "cây tự do" (*free tree*); nhưng chúng ta muốn dành thuật ngữ ngắn gọn hơn là "cây" để chỉ khái niệm vốn được sử dụng phổ biến trong các tài liệu máy tính và có tầm quan trọng

<!-- [Vol. 1 | Book Page 363 | PDF Page 379] -->
<a id="page-363"></a>

![Hình 29. Một đồ thị.](../../assets/vol1/fig_02_29_a_graph.png)

![Hình 30. Một cây tự do.](../../assets/vol1/fig_02_30_a_free_tree.png)

lớn hơn rất nhiều trong các ứng dụng máy tính. Nếu chúng ta tuân theo thuật ngữ của một số tác giả về lý thuyết đồ thị, chúng ta sẽ phải nói "cây có thứ tự có gốc có nhãn hữu hạn" (*finite labeled rooted ordered tree*) thay vì chỉ đơn giản là "cây", và "cấu trúc phân nhánh rẽ đôi tôpô" (*topological bifurcating arborescence*) thay vì "cây nhị phân"!

#### 2.3.4.1. Cây tự do.

Một *đồ thị* (*graph*) thường được định nghĩa là một tập hợp các điểm (được gọi là các *đỉnh* — *vertices*) cùng với một tập hợp các đường (được gọi là các *cạnh* — *edges*) nối một số cặp đỉnh phân biệt nhất định. Có nhiều nhất một cạnh nối bất kỳ cặp đỉnh nào. Hai đỉnh được gọi là *kề nhau* (*adjacent*) nếu có một cạnh nối chúng. Nếu $V$ và $V'$ là các đỉnh và nếu $n \ge 0$, ta nói rằng $(V_0, V_1, \dots, V_n)$ là một *đường đi* (*path*) có độ dài $n$ từ $V$ đến $V'$ nếu $V = V_0$, $V_k$ kề với $V_{k+1}$ với $0 \le k < n$, và $V_n = V'$. Đường đi được gọi là *đơn* (*simple*) nếu $V_0, V_1, \dots, V_{n-1}$ đôi một phân biệt và nếu $V_1, \dots, V_{n-1}, V_n$ đôi một phân biệt. Một đồ thị được gọi là *liên thông* (*connected*) nếu có một đường đi giữa hai đỉnh bất kỳ của đồ thị. Một *chu trình* (*cycle*) là một đường đi đơn có độ dài từ ba trở lên đi từ một đỉnh đến chính nó.

Các định nghĩa này được minh họa trong Hình 29, biểu diễn một đồ thị liên thông có năm đỉnh và sáu cạnh. Đỉnh $C$ kề với $A$ nhưng không kề với $B$; có hai đường đi độ dài hai từ $B$ đến $C$, đó là $(B, A, C)$ và $(B, D, C)$. Có một số chu trình, bao gồm $(B, D, E, B)$.

Một *cây tự do* (*free tree*) hay "cây không gốc" (Hình 30) được định nghĩa là một đồ thị liên thông không có chu trình. Định nghĩa này áp dụng cho cả đồ thị vô hạn lẫn đồ thị hữu hạn, mặc dù đối với các ứng dụng máy tính, lẽ tự nhiên chúng ta quan tâm nhiều nhất đến các cây hữu hạn. Có nhiều cách tương đương để định nghĩa một cây tự do; một số trong đó xuất hiện trong định lý nổi tiếng sau đây:

**Định lý A.** *Nếu $G$ là một đồ thị, các phát biểu sau đây là tương đương:*

- a) *$G$ là một cây tự do.*
- b) *$G$ liên thông, nhưng nếu xóa đi bất kỳ cạnh nào thì đồ thị thu được sẽ không còn liên thông nữa.*
- c) *Nếu $V$ và $V'$ là hai đỉnh phân biệt của $G$, có đúng một đường đi đơn từ $V$ đến $V'$.*

*Hơn nữa, nếu $G$ hữu hạn, chứa đúng $n > 0$ đỉnh, thì các phát biểu sau đây cũng tương đương với* (a), (b) *và* (c)*:*

- d) *$G$ không chứa chu trình và có $n - 1$ cạnh.*
- e) *$G$ liên thông và có $n - 1$ cạnh.*

<!-- [Vol. 1 | Book Page 364 | PDF Page 380] -->
<a id="page-364"></a>

*Chứng minh.* (a) suy ra (b), vì nếu cạnh $V \text{---} V'$ bị xóa nhưng $G$ vẫn liên thông, thì phải có một đường đi đơn $(V, V_1, \dots, V')$ có độ dài từ hai trở lên — xem bài tập 2 — và khi đó $(V, V_1, \dots, V', V)$ sẽ là một chu trình trong $G$.

(b) suy ra (c), vì có ít nhất một đường đi đơn từ $V$ đến $V'$. Và nếu có hai đường đi như vậy là $(V, V_1, \dots, V')$ và $(V, V'_1, \dots, V')$, ta có thể tìm chỉ số $k$ nhỏ nhất sao cho $V_k \ne V'_k$; việc xóa cạnh $V_{k-1}V_k$ sẽ không làm mất tính liên thông của đồ thị, vì vẫn còn một đường đi $(V_{k-1}, V'_k, \dots, V', \dots, V_k)$ từ $V_{k-1}$ đến $V_k$ không sử dụng cạnh vừa xóa.

(c) suy ra (a), vì nếu $G$ chứa một chu trình $(V, V_1, \dots, V)$, thì có hai đường đi đơn từ $V$ đến $V_1$.

Để chứng minh rằng (d) và (e) cũng tương đương với (a), (b), và (c), trước hết chúng ta hãy chứng minh một kết quả bổ trợ: Nếu $G$ là một đồ thị hữu hạn bất kỳ không có chu trình và có ít nhất một cạnh, thì có ít nhất một đỉnh chỉ kề với đúng một đỉnh khác. Thật vậy, ta lấy một đỉnh tùy ý $V_1$ và một đỉnh kề với nó là $V_2$; với $k \ge 2$, hoặc $V_k$ chỉ kề với $V_{k-1}$ và không kề với đỉnh nào khác, hoặc nó kề với một đỉnh mà ta có thể gọi là $V_{k+1} \ne V_{k-1}$. Vì không có chu trình nên $V_1, V_2, \dots, V_{k+1}$ phải là các đỉnh phân biệt, do đó quá trình này rốt cuộc phải kết thúc.

Bây giờ giả sử $G$ là một cây có $n > 1$ đỉnh, và gọi $V_n$ là một đỉnh chỉ kề với duy nhất một đỉnh khác, đó là $V_{n-1}$. Nếu ta xóa $V_n$ và cạnh $V_{n-1} \text{---} V_n$, đồ thị còn lại $G'$ là một cây, vì $V_n$ không xuất hiện trong bất kỳ đường đi đơn nào của $G$ ngoại trừ ở vị trí phần tử đầu tiên hoặc cuối cùng. Lập luận này chứng minh (bằng quy nạp theo $n$) rằng $G$ có $n - 1$ cạnh; do đó (a) suy ra (d).

Giả sử $G$ thỏa mãn (d) và gọi $V_n$, $V_{n-1}$, $G'$ như trong đoạn trên. Khi đó đồ thị $G$ liên thông, vì $V_n$ được nối với $V_{n-1}$, mà $V_{n-1}$ (bằng quy nạp theo $n$) lại liên thông với tất cả các đỉnh khác của $G'$. Như vậy (d) suy ra (e).

Cuối cùng, giả sử $G$ thỏa mãn (e). Nếu $G$ chứa một chu trình, ta có thể xóa bất kỳ cạnh nào xuất hiện trong chu trình đó và $G$ sẽ vẫn liên thông. Do đó ta có thể tiếp tục xóa các cạnh theo cách này cho đến khi thu được một đồ thị liên thông $G'$ có $n - 1 - k$ cạnh và không có chu trình. Nhưng vì (a) suy ra (d), ta phải có $k = 0$, tức là $G = G'$. $\blacksquare$

Ý tưởng về cây tự do có thể được áp dụng trực tiếp vào việc phân tích các thuật toán máy tính. Trong Mục 1.3.3, chúng ta đã thảo luận việc áp dụng định luật thứ nhất của Kirchhoff cho bài toán đếm số lần mỗi bước của thuật toán được thực hiện; chúng ta đã thấy rằng định luật Kirchhoff không xác định hoàn toàn số lần mỗi bước được thực thi, nhưng nó làm giảm số lượng ẩn số cần phải được diễn giải đặc biệt. Lý thuyết cây cho chúng ta biết sẽ còn lại bao nhiêu ẩn số độc lập, và cung cấp cho chúng ta một phương pháp có hệ thống để tìm ra chúng.

Phương pháp dưới đây sẽ dễ hiểu hơn nếu ta nghiên cứu qua một ví dụ, vì vậy chúng ta sẽ giải một ví dụ song song với quá trình phát triển lý thuyết. Hình 31 biểu diễn một lưu đồ trừu tượng hóa cho Chương trình 1.3.3A, chương trình đã được phân tích bằng "định luật Kirchhoff" trong Mục 1.3.3. Mỗi ô trong Hình 31 đại diện cho một phần của quá trình tính toán, và chữ cái hoặc con số bên trong ô ký hiệu số lần phần tính toán đó sẽ được thực hiện trong một lần chạy chương trình, sử dụng

<!-- [Vol. 1 | Book Page 365 | PDF Page 381] -->
<a id="page-365"></a>

![Hình 31. Lưu đồ trừu tượng hóa của Chương trình 1.3.3A.](../../assets/vol1/fig_02_31_abstracted_flow_chart.png)

ký hiệu của Mục 1.3.3. Một mũi tên giữa các ô biểu thị một bước nhảy có thể xảy ra trong chương trình. Các mũi tên đã được gán nhãn $e_1, e_2, \dots, e_{27}$. Mục tiêu của chúng ta là tìm tất cả các hệ thức giữa các đại lượng $A$, $B$, $C$, $D$, $E$, $F$, $G$, $H$, $J$, $K$, $L$, $P$, $Q$, $R$, và $S$ được suy ra từ định luật Kirchhoff, và đồng thời chúng ta hy vọng sẽ hiểu sâu hơn về bài toán tổng quát. (*Lưu ý:* Một số bước đơn giản hóa đã được thực hiện sẵn trong Hình 31; chẳng hạn, ô nằm giữa $C$ và $E$ đã được gán nhãn "$1$", và thực tế đây là một hệ quả của định luật Kirchhoff.)

Gọi $E_j$ là số lần nhánh $e_j$ được đi qua trong quá trình thực thi chương trình đang xét; định luật Kirchhoff phát biểu rằng

$$\text{tổng các $E$ đi vào ô} = \text{giá trị trong ô} = \text{tổng các $E$ rời khỏi ô}; \tag{1}$$

ví dụ, trong trường hợp ô được đánh dấu $K$, ta có

$$E_{19} + E_{20} = K = E_{18} + E_{21}. \tag{2}$$

*Trong phần thảo luận tiếp theo, chúng ta sẽ coi $E_1, E_2, \dots, E_{27}$ là các ẩn số, thay vì $A, B, \dots, S$.*

Lưu đồ trong Hình 31 có thể được trừu tượng hóa thêm nữa để trở thành một đồ thị $G$ như trong Hình 32. Các ô đã co lại thành các đỉnh, và các mũi tên $e_1, e_2, \dots$ giờ đây biểu diễn các cạnh của đồ thị. (Nói một cách chặt chẽ, một đồ thị không có hướng ngầm định trên các cạnh của nó, và hướng của các mũi tên cần được bỏ qua khi chúng ta nói đến các tính chất lý thuyết đồ thị của $G$. Tuy nhiên, ứng dụng của chúng ta vào định luật Kirchhoff có sử dụng các mũi tên này, như chúng ta sẽ thấy ngay sau đây.) Để thuận tiện, một cạnh phụ $e_0$ đã được vẽ thêm từ đỉnh Stop đến đỉnh Start, sao cho định luật Kirchhoff được áp dụng đồng nhất cho mọi phần của đồ thị. Hình 32 cũng bao gồm một số thay đổi nhỏ khác so với Hình 31: Một đỉnh phụ và một cạnh phụ đã được thêm vào để chia $e_{13}$ thành hai phần $e'_{13}$ và $e''_{13}$, nhằm đảm bảo định nghĩa cơ bản của đồ thị (không có hai cạnh nào cùng nối một cặp đỉnh) được thỏa mãn; $e_{19}$ cũng đã được tách đôi theo cách này. Một sự điều chỉnh tương tự cũng sẽ được thực hiện nếu chúng ta có bất kỳ đỉnh nào có mũi tên quay ngược về chính nó.

Một số cạnh trong Hình 32 được vẽ đậm hơn hẳn so với các cạnh khác. Các cạnh này tạo thành một *cây con tự do* (*free subtree*) của đồ thị, kết nối tất cả các đỉnh. Ta luôn có thể tìm được một cây con tự do của các đồ thị phát sinh từ lưu đồ, bởi vì các đồ thị này phải liên thông và, theo phần (b) của Định lý A, nếu $G$ liên thông và không phải là một cây tự do, ta có thể xóa đi một cạnh nào đó mà đồ thị thu được vẫn

<!-- [Vol. 1 | Book Page 366 | PDF Page 382] -->
<a id="page-366"></a>

![Hình 32. Đồ thị tương ứng với Hình 31, bao gồm một cây con tự do.](../../assets/vol1/fig_02_32_graph_with_free_subtree.png)

liên thông; quá trình này có thể được lặp lại cho đến khi ta thu được một cây con. Một thuật toán khác để tìm cây con tự do xuất hiện trong bài tập 6. Thực tế, ta luôn có thể loại bỏ cạnh $e_0$ (cạnh đi từ đỉnh Stop đến đỉnh Start) đầu tiên; do đó ta có thể giả sử rằng $e_0$ không xuất hiện trong cây con được chọn.

Gọi $G'$ là một cây con tự do của đồ thị $G$ được tìm theo cách này, và xét một cạnh bất kỳ $V \text{---} V'$ của $G$ *không* nằm trong $G'$. Bây giờ chúng ta có thể nhận thấy một hệ quả quan trọng của Định lý A: $G'$ cộng thêm cạnh mới $V \text{---} V'$ này chứa một chu trình; và thực ra có *đúng một* chu trình, có dạng $(V, V', \dots, V)$, vì có duy nhất một đường đi đơn từ $V'$ đến $V$ trong $G'$. Ví dụ, nếu $G'$ là cây con tự do được chỉ ra trong Hình 32, và nếu ta thêm cạnh $e_2$, ta thu được một chu trình đi dọc theo $e_2$ rồi sau đó (theo chiều ngược với các mũi tên) đi dọc theo $e_4$ và $e_3$. Chu trình này có thể được viết dưới dạng đại số là "$e_2 - e_4 - e_3$", sử dụng dấu cộng và dấu trừ để chỉ ra rằng chu trình đi thuận chiều hay ngược chiều với các mũi tên.

Nếu chúng ta thực hiện quá trình này cho từng cạnh không nằm trong cây con tự do, chúng ta thu được cái gọi là các *chu trình cơ sở* (*fundamental cycles*), mà trong trường hợp của Hình 32 là

$$\begin{aligned}
C_0\text{:} &\ \ e_0 + e_1 + e_3 + e_4 + e_6 + e_7 + e_9 + e_{10} + e_{11} + e_{12} + e_{14}, \\
C_2\text{:} &\ \ e_2 - e_4 - e_3, \\
C_5\text{:} &\ \ e_5 - e_7 - e_6, \\
C_8\text{:} &\ \ e_8 + e_3 + e_4 + e_6 + e_7, \\
C''_{13}\text{:} &\ \ e''_{13} + e_{12} + e'_{13}, \\
C_{17}\text{:} &\ \ e_{17} + e_{22} + e_{24} + e_{27} + e_{11} + e_{15} + e_{16}, \\
C''_{19}\text{:} &\ \ e''_{19} + e_{18} + e'_{19}, \\
C_{20}\text{:} &\ \ e_{20} + e_{18} + e_{22} + e_{23}, \\
C_{21}\text{:} &\ \ e_{21} - e_{16} - e_{15} - e_{11} - e_{27} - e_{24} - e_{22} - e_{18}, \\
C_{25}\text{:} &\ \ e_{25} + e_{26} - e_{27}.
\end{aligned} \tag{3}$$

<!-- [Vol. 1 | Book Page 367 | PDF Page 383] -->
<a id="page-367"></a>

Hiển nhiên một cạnh $e_j$ không nằm trong cây con tự do sẽ chỉ xuất hiện trong duy nhất một chu trình cơ sở, đó là $C_j$.

Bây giờ chúng ta đang tiến tới đỉnh cao của phép dựng này. Mỗi chu trình cơ sở đại diện cho một nghiệm của hệ phương trình Kirchhoff; chẳng hạn, nghiệm tương ứng với $C_2$ là đặt $E_2 = +1$, $E_4 = -1$, $E_3 = -1$, và tất cả các $E$ khác $= 0$. Rõ ràng là dòng chảy quanh một chu trình trong đồ thị luôn thỏa mãn điều kiện $(1)$ của định luật Kirchhoff. Hơn nữa, các phương trình Kirchhoff là "thuần nhất", nên tổng hoặc hiệu của các nghiệm của $(1)$ lại cho một nghiệm khác. Do đó chúng ta có thể kết luận rằng các giá trị của $E_0, E_2, E_5, \dots, E_{25}$ là *độc lập* theo nghĩa sau đây:

> *Nếu $x_0, x_2, \dots, x_{25}$ là các số thực bất kỳ $($mỗi $x_j$ ứng với một $e_j$ không nằm trong cây con tự do $G')$, thì tồn tại một nghiệm của hệ phương trình Kirchhoff $(1)$ sao cho $E_0 = x_0$, $E_2 = x_2$, $\dots$, $E_{25} = x_{25}$.* $(4)$

Một nghiệm như vậy được tìm thấy bằng cách đi $x_0$ lần quanh chu trình $C_0$, $x_2$ lần quanh chu trình $C_2$, v.v. Hơn thế nữa, chúng ta thấy rằng giá trị của các biến còn lại $E_1, E_3, E_4, \dots$ hoàn toàn *phụ thuộc* vào các giá trị $E_0, E_2, \dots, E_{25}$:

> *Nghiệm được nêu trong khẳng định $(4)$ là duy nhất.* $(5)$

Thật vậy, nếu có hai nghiệm của hệ phương trình Kirchhoff sao cho $E_0 = x_0, \dots, E_{25} = x_{25}$, ta có thể lấy nghiệm này trừ đi nghiệm kia và qua đó thu được một nghiệm trong đó $E_0 = E_2 = E_5 = \cdots = E_{25} = 0$. Nhưng khi đó *tất cả* các $E_j$ đều phải bằng không, vì dễ thấy rằng không thể có một nghiệm khác không của hệ phương trình Kirchhoff khi đồ thị là một cây tự do (xem bài tập 4). Do đó hai nghiệm giả định phải trùng nhau. Như vậy chúng ta đã chứng minh được rằng mọi nghiệm của hệ phương trình Kirchhoff đều có thể thu được dưới dạng tổng các bội của các chu trình cơ sở.

Khi áp dụng những nhận xét này vào đồ thị trong Hình 32, chúng ta thu được nghiệm tổng quát sau đây của hệ phương trình Kirchhoff theo các biến độc lập $E_0, E_2, \dots, E_{25}$:

$$\begin{aligned}
E_1 &= E_0, & E_{14} &= E_0, \\
E_3 &= E_0 - E_2 + E_8, & E_{15} &= E_{17} - E_{21}, \\
E_4 &= E_0 - E_2 + E_8, & E_{16} &= E_{17} - E_{21}, \\
E_6 &= E_0 - E_5 + E_8, & E_{18} &= E''_{19} + E_{20} - E_{21}, \\
E_7 &= E_0 - E_5 + E_8, & E'_{19} &= E''_{19}, \\
E_9 &= E_0, & E_{22} &= E_{17} + E_{20} - E_{21}, \\
E_{10} &= E_0, & E_{23} &= E_{20}, \\
E_{11} &= E_0 + E_{17} - E_{21}, \qquad & E_{24} &= E_{17} - E_{21}, \\
E_{12} &= E_0 + E''_{13}, & E_{26} &= E_{25}, \\
E'_{13} &= E''_{13}, & E_{27} &= E_{17} - E_{21} - E_{25}.
\end{aligned} \tag{6}$$

Để thu được các phương trình này, với mỗi cạnh $e_j$ trong cây con, ta chỉ việc liệt kê tất cả các $E_k$ mà $E_j$ xuất hiện trong chu trình $C_k$, cùng với dấu tương ứng. [Như vậy, ma trận các hệ số trong $(6)$ chính là chuyển vị của ma trận các hệ số trong $(3)$.]

<!-- [Vol. 1 | Book Page 368 | PDF Page 384] -->
<a id="page-368"></a>

Nói một cách chặt chẽ, $C_0$ không nên được gọi là một chu trình cơ sở, vì nó liên quan đến cạnh đặc biệt $e_0$. Ta có thể gọi $C_0$ trừ đi cạnh $e_0$ là một *đường đi cơ sở từ Start đến Stop* (*fundamental path from Start to Stop*). Điều kiện biên của chúng ta, rằng các ô Start và Stop trong lưu đồ được thực hiện đúng một lần, tương đương với hệ thức

$$E_0 = 1. \tag{7}$$

Phần thảo luận trên chỉ ra cách tìm tất cả các nghiệm của định luật Kirchhoff; cùng phương pháp đó có thể được áp dụng (như chính Kirchhoff đã áp dụng) cho các mạch điện thay vì lưu đồ chương trình. Đến đây, lẽ tự nhiên ta sẽ đặt câu hỏi liệu định luật Kirchhoff đã phải là hệ phương trình mạnh nhất có thể đưa ra cho trường hợp lưu đồ chương trình hay chưa, hay liệu có thể nói thêm điều gì nữa: Bất kỳ quá trình thực thi một chương trình máy tính nào đi từ Start đến Stop đều cho ta một bộ giá trị $E_1, E_2, \dots, E_{27}$ biểu thị số lần mỗi cạnh được đi qua, và các giá trị này tuân theo định luật Kirchhoff; nhưng liệu có những nghiệm của hệ phương trình Kirchhoff mà không tương ứng với bất kỳ quá trình thực thi chương trình máy tính nào hay không? (Trong câu hỏi này, chúng ta không giả định rằng mình biết bất cứ điều gì về chương trình máy tính đã cho, ngoại trừ lưu đồ của nó.) Nếu có những nghiệm thỏa mãn các điều kiện của Kirchhoff nhưng không tương ứng với quá trình thực thi chương trình thực tế, chúng ta có thể đưa ra những điều kiện mạnh hơn định luật Kirchhoff. Đối với trường hợp mạch điện, chính Kirchhoff đã đưa ra định luật thứ hai [*Ann. Physik und Chemie* **64** (1845), 497–514]: Tổng độ sụt điện áp xung quanh một chu trình cơ sở phải bằng không. Định luật thứ hai này không áp dụng cho bài toán của chúng ta.

Thực sự có một điều kiện bổ sung hiển nhiên mà các $E$ phải thỏa mãn, nếu chúng tương ứng với một đường đi thực tế nào đó trong lưu đồ từ Start đến Stop; chúng phải là các số nguyên, và thực tế chúng phải là các *số nguyên không âm*. Đây không phải là một điều kiện tầm thường, bởi vì chúng ta không thể cứ gán bất kỳ giá trị nguyên không âm tùy ý nào cho các biến độc lập $E_2, E_5, \dots, E_{25}$; chẳng hạn, nếu ta lấy $E_2 = 2$ và $E_8 = 0$, ta tìm thấy từ $(6)$ và $(7)$ rằng $E_3 = -1$. (Như vậy, không có quá trình thực thi nào của lưu đồ trong Hình 31 lại đi qua nhánh $e_2$ hai lần mà không đi qua nhánh $e_8$ ít nhất một lần.) Điều kiện tất cả các $E$ là số nguyên không âm cũng chưa đủ; ví dụ, xét nghiệm trong đó $E''_{19} = 1$, $E_2 = E_5 = \cdots = E_{17} = E_{20} = E_{21} = E_{25} = 0$; không có cách nào đi tới $e_{18}$ ngoại trừ đi qua $e_{15}$. Điều kiện sau đây là điều kiện cần và đủ trả lời cho vấn đề được nêu ra trong đoạn trước: Cho $E_2, E_5, \dots, E_{25}$ là các giá trị bất kỳ đã biết, và xác định $E_1, E_3, \dots, E_{27}$ theo $(6)$, $(7)$. Giả sử rằng tất cả các $E$ đều là các số nguyên không âm, và giả sử rằng đồ thị có các cạnh là những $e_j$ mà $E_j > 0$, và có các đỉnh là những đỉnh chạm tới các $e_j$ như vậy, là *liên thông*. Khi đó tồn tại một đường đi từ Start đến Stop trong đó cạnh $e_j$ được đi qua đúng $E_j$ lần. Sự kiện này được chứng minh trong tiểu mục tiếp theo (xem bài tập 2.3.4.2–24).

Bây giờ chúng ta hãy tóm tắt lại phần thảo luận vừa rồi:

**Định lý K.** *Nếu một lưu đồ $($như Hình $31)$ chứa $n$ ô $($bao gồm cả Start và Stop$)$ và $m$ mũi tên, thì có thể tìm được $m - n + 1$ chu trình cơ sở và một đường đi cơ sở từ Start đến Stop, sao cho bất kỳ đường đi nào từ Start đến Stop đều tương đương $($xét theo số lần mỗi cạnh được đi qua$)$*

<!-- [Vol. 1 | Book Page 369 | PDF Page 385] -->
<a id="page-369"></a>

*với một lần duyệt qua đường đi cơ sở cộng với một số lần duyệt được xác định duy nhất qua mỗi chu trình cơ sở.* (Đường đi cơ sở và các chu trình cơ sở có thể bao gồm một số cạnh phải được đi qua theo hướng *ngược* với hướng được chỉ bởi mũi tên trên cạnh đó; theo quy ước, ta nói rằng các cạnh như vậy được đi qua $-1$ lần.)

*Ngược lại, với bất kỳ phép duyệt nào qua đường đi cơ sở và các chu trình cơ sở mà trong đó tổng số lần mỗi cạnh được đi qua là không âm, và trong đó các đỉnh cùng các cạnh tương ứng với số lần đi qua dương tạo thành một đồ thị liên thông, thì có ít nhất một đường đi tương đương từ Start đến Stop.* $\blacksquare$

Các chu trình cơ sở được tìm bằng cách chọn một cây con tự do như trong Hình 32; nếu ta chọn một cây con khác thì nói chung ta sẽ nhận được một tập hợp các chu trình cơ sở khác. Việc có $m - n + 1$ chu trình cơ sở được suy ra từ Định lý A. Những sửa đổi mà chúng ta đã thực hiện để chuyển từ Hình 31 sang Hình 32, sau khi thêm $e_0$, không làm thay đổi giá trị của $m - n + 1$, mặc dù chúng có thể làm tăng cả $m$ lẫn $n$; phép dựng này có thể được tổng quát hóa để tránh hoàn toàn những sửa đổi tầm thường đó (xem bài tập 9).

Định lý K rất đáng khích lệ vì nó nói rằng định luật Kirchhoff (bao gồm $n$ phương trình với $m$ ẩn số $E_1, E_2, \dots, E_m$) chỉ có đúng một "sự dư thừa": $n$ phương trình này cho phép chúng ta khử $n - 1$ ẩn số. Tuy nhiên, các biến chưa biết xuyên suốt cuộc thảo luận này là số lần các *cạnh* được đi qua, chứ không phải số lần mỗi *ô* của lưu đồ được đi vào. Bài tập 8 chỉ ra cách dựng một đồ thị khác có các cạnh tương ứng với các ô của lưu đồ, nhờ đó lý thuyết ở trên có thể được sử dụng để suy ra số lượng sự dư thừa thực sự giữa các biến đang được quan tâm.

Các ứng dụng của Định lý K vào phần mềm đo hiệu năng của các chương trình viết bằng ngôn ngữ bậc cao được thảo luận bởi Thomas Ball và James R. Larus trong *ACM Trans. Prog. Languages and Systems* **16** (1994), 1319–1360.

---

### BÀI TẬP

**1.** $[14]$ Liệt kê tất cả các chu trình từ $B$ đến $B$ hiện diện trong đồ thị ở Hình 29.

**2.** $[M20]$ Chứng minh rằng nếu $V$ và $V'$ là các đỉnh của một đồ thị và nếu có một đường đi từ $V$ đến $V'$, thì có một đường đi đơn từ $V$ đến $V'$.

**3.** $[15]$ Đường đi nào từ Start đến Stop tương đương (theo nghĩa của Định lý K) với một lần duyệt qua đường đi cơ sở cộng với một lần duyệt qua chu trình $C_2$ trong Hình 32?

**► 4.** $[M20]$ Cho $G'$ là một cây tự do hữu hạn trong đó các mũi tên đã được vẽ trên các cạnh $e_1, \dots, e_{n-1}$ của nó; giả sử $E_1, \dots, E_{n-1}$ là các số thỏa mãn định luật Kirchhoff $(1)$ trong $G'$. Hãy chứng minh rằng $E_1 = \cdots = E_{n-1} = 0$.

**5.** $[20]$ Sử dụng các phương trình $(6)$, hãy biểu diễn các đại lượng $A, B, \dots, S$ xuất hiện bên trong các ô của Hình 31 theo các biến độc lập $E_2, E_5, \dots, E_{25}$.

**► 6.** $[M27]$ Giả sử một đồ thị có $n$ đỉnh $V_1, \dots, V_n$ và $m$ cạnh $e_1, \dots, e_m$. Mỗi cạnh $e$ được biểu diễn bởi một cặp số nguyên $(a, b)$ nếu nó nối $V_a$ với $V_b$. Hãy thiết kế một thuật toán nhận đầu vào là các cặp $(a_1, b_1), \dots, (a_m, b_m)$ và in ra một tập hợp con các cạnh tạo thành một cây tự do; thuật toán báo thất bại nếu điều này là không thể. Hãy cố gắng thiết kế một thuật toán hiệu quả.

<!-- [Vol. 1 | Book Page 370 | PDF Page 386] -->
<a id="page-370"></a>

**7.** $[22]$ Thực hiện phép dựng trong bài học cho lưu đồ

![Lưu đồ cho bài tập 7.](../../assets/vol1/fig_02_3_4_1_ex7.png)

sử dụng cây con tự do gồm các cạnh $e_1$, $e_2$, $e_3$, $e_4$, $e_9$. Các chu trình cơ sở là gì? Hãy biểu diễn $E_1$, $E_2$, $E_3$, $E_4$, $E_9$ theo $E_5$, $E_6$, $E_7$, và $E_8$.

**► 8.** $[M25]$ Khi áp dụng định luật thứ nhất của Kirchhoff vào lưu đồ chương trình, chúng ta thường chỉ quan tâm đến *luồng qua đỉnh* (*vertex flows* — số lần mỗi ô của lưu đồ được thực hiện), chứ không phải luồng qua cạnh được phân tích trong bài học. Ví dụ, trong đồ thị của bài tập 7, các luồng qua đỉnh là $A = E_2 + E_4$, $B = E_5$, $C = E_3 + E_7 + E_8$, $D = E_6 + E_9$.

Nếu chúng ta nhóm một số đỉnh lại với nhau, coi chúng như một "siêu đỉnh" (*supervertex*), chúng ta có thể gộp các luồng qua cạnh tương ứng với cùng một luồng qua đỉnh. Ví dụ, các cạnh $e_2$ và $e_4$ có thể được gộp lại trong lưu đồ trên nếu chúng ta cũng gộp $B$ với $D$:

![Lưu đồ rút gọn trung gian cho bài tập 8.](../../assets/vol1/fig_02_3_4_1_ex8a.png)

(Ở đây $e_0$ cũng đã được thêm vào từ Stop đến Start, giống như trong bài học.) Tiếp tục thủ tục này, ta có thể gộp $e_3 + e_7$, sau đó $(e_3 + e_7) + e_8$, rồi $e_6 + e_9$, cho đến khi thu được *lưu đồ rút gọn* có các cạnh $s = e_1$, $a = e_2 + e_4$, $b = e_5$, $c = e_3 + e_7 + e_8$, $d = e_6 + e_9$, $t = e_0$, đúng một cạnh cho mỗi đỉnh trong lưu đồ ban đầu:

![Lưu đồ rút gọn cuối cùng cho bài tập 8.](../../assets/vol1/fig_02_3_4_1_ex8b.png)

Theo cách dựng, định luật Kirchhoff vẫn đúng trong lưu đồ rút gọn này. Các luồng qua cạnh mới chính là các luồng qua đỉnh của lưu đồ ban đầu; do đó phép phân tích trong bài học, khi áp dụng cho lưu đồ rút gọn, sẽ chỉ ra cách thức các luồng qua đỉnh ban đầu phụ thuộc lẫn nhau.

Hãy chứng minh rằng quá trình rút gọn này có thể đảo ngược được, theo nghĩa là bất kỳ tập hợp luồng $\{a, b, \dots\}$ nào thỏa mãn định luật Kirchhoff trong lưu đồ rút gọn đều có thể được "tách ra" thành một tập hợp các luồng qua cạnh $\{e_0, e_1, \dots\}$ trong lưu đồ ban đầu. Các luồng $e_j$ này thỏa mãn định luật Kirchhoff và kết hợp lại để cho các luồng đã biết $\{a, b, \dots\}$; tuy nhiên, một số trong chúng có thể mang giá trị âm. (Mặc dù thủ tục rút gọn ở đây chỉ được minh họa cho một lưu đồ cụ thể, chứng minh của bạn cần phải đúng trong trường hợp tổng quát.)

**9.** $[M22]$ Các cạnh $e_{13}$ và $e_{19}$ đã được tách thành hai phần trong Hình 32, vì một đồ thị không được phép có hai cạnh cùng nối một cặp đỉnh. Tuy nhiên, nếu nhìn vào kết quả cuối cùng của phép dựng, việc tách thành hai phần này có vẻ khá gượng ép vì $E'_{13} = E''_{13}$ và $E'_{19} = E''_{19}$ là hai trong số các hệ thức tìm được ở $(6)$, trong khi $E''_{13}$ và $E''_{19}$ lại là hai trong số các biến độc lập. Hãy giải thích cách tổng quát hóa phép dựng để có thể tránh được việc tách cạnh một cách gượng ép như vậy.

<!-- [Vol. 1 | Book Page 371 | PDF Page 387] -->
<a id="page-371"></a>

**10.** $[16]$ Một kỹ sư điện, khi thiết kế mạch cho một máy tính, có $n$ cực đấu dây $T_1, T_2, \dots, T_n$ cần phải được giữ ở cùng một điện áp tại mọi thời điểm. Để đạt được điều này, người kỹ sư có thể hàn các dây dẫn giữa các cặp cực bất kỳ; ý tưởng là tạo ra đủ các kết nối dây sao cho có một đường truyền qua các dây dẫn từ bất kỳ cực nào đến bất kỳ cực nào khác. Hãy chứng minh rằng số lượng dây dẫn tối thiểu cần thiết để kết nối tất cả các cực là $n - 1$, và $n - 1$ dây dẫn đạt được kết nối mong muốn khi và chỉ khi chúng tạo thành một cây tự do (với các cực và các dây dẫn đóng vai trò là các đỉnh và các cạnh).

**11.** $[M27]$ (R. C. Prim, *Bell System Tech. J.* **36** (1957), 1389–1401.) Xét bài toán nối dây ở bài tập 10 với điều kiện bổ sung rằng một chi phí $c(i, j)$ được cho trước với mỗi $i < j$, biểu thị chi phí nối dây từ cực $T_i$ đến cực $T_j$. Hãy chứng minh rằng thuật toán sau đây cho một cây kết nối có chi phí nhỏ nhất: "Nếu $n = 1$, không làm gì cả. Ngược lại, đánh số lại các cực $\{1, \dots, n - 1\}$ và các chi phí tương ứng sao cho $c(n - 1, n) = \min_{1 \le i < n} c(i, n)$; nối cực $T_{n-1}$ với $T_n$; sau đó đổi $c(j, n - 1)$ thành $\min\bigl(c(j, n - 1), c(j, n)\bigr)$ với $1 \le j < n - 1$, và lặp lại thuật toán cho $n - 1$ cực $T_1, \dots, T_{n-1}$ sử dụng các chi phí mới này. (Thuật toán được lặp lại với quy ước rằng bất cứ khi nào một kết nối được yêu cầu về sau giữa các cực hiện đang được gọi là $T_j$ và $T_{n-1}$, thì kết nối đó thực sự được thực hiện giữa các cực hiện đang được gọi là $T_j$ và $T_n$ nếu chi phí đó rẻ hơn; như vậy $T_{n-1}$ và $T_n$ được coi như thể chúng là một cực duy nhất trong phần còn lại của thuật toán.)" Thuật toán này cũng có thể được phát biểu như sau: "Chọn một cực cụ thể để bắt đầu; sau đó lặp đi lặp lại việc thực hiện kết nối rẻ nhất có thể từ một cực chưa được chọn tới một cực đã được chọn, cho đến khi tất cả các cực đều đã được chọn."

![Hình 33. Cây tự do có chi phí nhỏ nhất. (Xem bài tập 11.)](../../assets/vol1/fig_02_33_free_tree_min_cost.png)

Ví dụ, xét Hình 33(a), biểu diễn chín cực trên một lưới; giả sử chi phí kết nối hai cực là chiều dài dây dẫn, tức là khoảng cách giữa chúng. (Độc giả có thể muốn thử tự tìm một cây có chi phí nhỏ nhất bằng tay, sử dụng trực giác thay vì thuật toán được đề xuất.) Thuật toán trước hết sẽ nối $T_8$ với $T_9$, sau đó nối $T_6$ với $T_8$, $T_5$ với $T_6$, $T_2$ với $T_6$, $T_1$ với $T_2$, $T_3$ với $T_1$, $T_7$ với $T_3$, và cuối cùng là $T_4$ với $T_2$ hoặc $T_6$. Một cây có chi phí nhỏ nhất (chiều dài dây $7 + 2\sqrt{2} + 2\sqrt{5}$) được chỉ ra trong Hình 33(b).

**► 12.** $[29]$ Thuật toán ở bài tập 11 chưa được phát biểu theo cách phù hợp để cài đặt trực tiếp trên máy tính. Hãy phát biểu lại thuật toán đó, chỉ rõ chi tiết hơn các phép toán cần thực hiện, sao cho một chương trình máy tính có thể thực hiện quá trình này với hiệu quả hợp lý.

**13.** $[M24]$ Xét một đồ thị có $n$ đỉnh và $m$ cạnh, theo ký hiệu của bài tập 6. Hãy chứng minh rằng ta có thể viết mọi hoán vị của các số nguyên $\{1, 2, \dots, n\}$ dưới dạng một tích các phép chuyển vị $(a_{k_1} b_{k_1})(a_{k_2} b_{k_2})\dots(a_{k_t} b_{k_t})$ khi và chỉ khi đồ thị là liên thông. (Do đó có những tập hợp gồm $n - 1$ phép chuyển vị sinh ra toàn bộ các hoán vị trên $n$ phần tử, nhưng không có tập hợp gồm $n - 2$ phép chuyển vị nào làm được điều đó.)

<!-- [Vol. 1 | Book Page 372 | PDF Page 388] -->
<a id="page-372"></a>

### 2.3.4.2. Cây định hướng

Trong tiểu mục trước, chúng ta đã thấy rằng một lưu đồ trừu tượng hóa có thể được coi như một đồ thị, nếu chúng ta bỏ qua hướng của các mũi tên trên các cạnh của nó; các khái niệm lý thuyết đồ thị như chu trình, cây con tự do, v.v. đã được chứng tỏ là có liên quan mật thiết trong việc nghiên cứu lưu đồ. Có thể nói thêm rất nhiều điều nữa khi hướng của mỗi cạnh được trao nhiều ý nghĩa hơn, và trong trường hợp này chúng ta có cái gọi là "đồ thị có hướng" (*directed graph*) hay "digraph".

Chúng ta hãy định nghĩa một *đồ thị có hướng* một cách hình thức là một tập hợp các đỉnh và một tập hợp các *cung* (*arcs*), mỗi cung đi từ một đỉnh $V$ đến một đỉnh $V'$. Nếu $e$ là một cung đi từ $V$ đến $V'$, ta nói $V$ là đỉnh *đầu* (*initial vertex*) của $e$, và $V'$ là đỉnh *cuối* (*final vertex*), và ta viết $V = \operatorname{init}(e)$, $V' = \operatorname{fin}(e)$. Trường hợp $\operatorname{init}(e) = \operatorname{fin}(e)$ không bị loại trừ (mặc dù nó đã bị loại trừ khỏi định nghĩa cạnh trong một đồ thị thông thường), và nhiều cung khác nhau có thể có cùng đỉnh đầu và đỉnh cuối. *Bậc ra* (*out-degree*) của một đỉnh $V$ là số lượng cung đi ra từ nó, tức là số lượng cung $e$ sao cho $\operatorname{init}(e) = V$; tương tự, *bậc vào* (*in-degree*) của $V$ được định nghĩa là số lượng cung có $\operatorname{fin}(e) = V$.

Các khái niệm đường đi và chu trình được định nghĩa cho đồ thị có hướng theo cách tương tự như các định nghĩa tương ứng cho đồ thị thông thường, nhưng có một số chi tiết kỹ thuật mới quan trọng cần phải được xem xét. Nếu $e_1, e_2, \dots, e_n$ là các cung (với $n \ge 1$), ta nói rằng $(e_1, e_2, \dots, e_n)$ là một *đường đi định hướng* (*oriented path*) có độ dài $n$ từ $V$ đến $V'$ nếu $V = \operatorname{init}(e_1)$, $V' = \operatorname{fin}(e_n)$, và $\operatorname{fin}(e_k) = \operatorname{init}(e_{k+1})$ với $1 \le k < n$. Một đường đi định hướng $(e_1, e_2, \dots, e_n)$ được gọi là *đơn* (*simple*) nếu $\operatorname{init}(e_1), \dots, \operatorname{init}(e_n)$ đôi một phân biệt và $\operatorname{fin}(e_1), \dots, \operatorname{fin}(e_n)$ đôi một phân biệt. Một *chu trình định hướng* (*oriented cycle*) là một đường đi định hướng đơn từ một đỉnh đến chính nó. (Một chu trình định hướng có thể có độ dài $1$ hoặc $2$, nhưng những chu trình ngắn như vậy đã bị loại trừ khỏi định nghĩa "chu trình" của chúng ta trong tiểu mục trước. Độc giả có thấy tại sao điều này lại hợp lý không?)

Để lấy ví dụ cho những định nghĩa trực tiếp này, chúng ta có thể tham chiếu Hình 31 trong tiểu mục trước. Ô được gán nhãn "$J$" là một đỉnh có bậc vào bằng $2$ (do các cung $e_{16}$, $e_{21}$) và bậc ra bằng $1$. Dãy $(e_{17}, e_{19}, e_{18}, e_{22})$ là một đường đi định hướng độ dài $4$ từ $J$ đến $P$; đường đi này không đơn vì, chẳng hạn, $\operatorname{init}(e_{19}) = L = \operatorname{init}(e_{22})$. Sơ đồ không chứa chu trình định hướng nào có độ dài $1$, nhưng $(e_{18}, e_{19})$ là một chu trình định hướng độ dài $2$.

Một đồ thị có hướng được gọi là *liên thông mạnh* (*strongly connected*) nếu có một đường đi định hướng từ $V$ đến $V'$ với mọi cặp đỉnh $V \ne V'$. Nó được gọi là *có gốc* (*rooted*) nếu có ít nhất một *gốc* (*root*), tức là có ít nhất một đỉnh $R$ sao cho luôn có một đường đi định hướng từ $V$ đến $R$ với mọi $V \ne R$. "Liên thông mạnh" luôn suy ra "có gốc", nhưng điều ngược lại không đúng. Một lưu đồ như Hình 31 trong tiểu mục trước là một ví dụ về đồ thị có hướng có gốc, với $R$ là đỉnh Stop; khi có thêm cung phụ từ Stop đến Start (Hình 32), nó trở thành liên thông mạnh.

Mỗi đồ thị có hướng $G$ tương ứng một cách hiển nhiên với một đồ thị thông thường $G_0$, nếu chúng ta bỏ qua định hướng và loại bỏ các cạnh trùng lặp hoặc các khuyên. Nói một cách hình thức, $G_0$ có một cạnh nối $V$ với $V'$ khi và chỉ khi $V \ne V'$ và $G$ có một cung từ $V$ đến $V'$ hoặc từ $V'$ đến $V$. Chúng ta có thể nói về các *đường đi* và *chu trình* (vô hướng) trong $G$ với cách hiểu rằng đó là các đường đi và chu trình của $G_0$; chúng ta có thể nói rằng $G$ *liên thông* — đây là một tính chất yếu hơn nhiều so với "liên thông mạnh", thậm chí còn yếu hơn cả "có gốc" — nếu đồ thị tương ứng $G_0$ liên thông.

<!-- [Vol. 1 | Book Page 373 | PDF Page 389] -->
<a id="page-373"></a>

Một *cây định hướng* (*oriented tree* — xem Hình 34), đôi khi được các tác giả khác gọi là "cây có gốc" (*rooted tree*), là một đồ thị có hướng với một đỉnh được chỉ định $R$ sao cho:
- a) Mỗi đỉnh $V \ne R$ là đỉnh đầu của đúng một cung, được ký hiệu là $e[V]$.
- b) $R$ không là đỉnh đầu của bất kỳ cung nào;
- c) $R$ là một gốc theo nghĩa được định nghĩa ở trên (tức là, với mỗi đỉnh $V \ne R$ đều có một đường đi định hướng từ $V$ đến $R$).

![Hình 34. Một cây định hướng.](../../assets/vol1/fig_02_34_an_oriented_tree.png)

Từ đó suy ra ngay rằng với mỗi đỉnh $V \ne R$ có một đường đi định hướng *duy nhất* từ $V$ đến $R$; và do đó không có chu trình định hướng nào.

Định nghĩa trước đây của chúng ta về "cây định hướng" (ở đầu Mục 2.3) dễ dàng được thấy là tương thích với định nghĩa mới vừa đưa ra, khi có hữu hạn đỉnh. Các đỉnh tương ứng với các nút, và cung $e[V]$ là liên kết từ $V$ tới $\text{PARENT}[V]$.

Đồ thị (vô hướng) tương ứng với một cây định hướng là liên thông, do tính chất (c). Hơn nữa, nếu $(V_0, V_1, \dots, V_n)$ là một chu trình vô hướng với $n \ge 3$, và nếu cạnh giữa $V_0$ và $V_1$ là $e[V_1]$, thì cạnh giữa $V_1$ và $V_2$ phải là $e[V_2]$, và tương tự cạnh giữa $V_{k-1}$ và $V_k$ phải là $e[V_k]$ với $1 \le k \le n$, mâu thuẫn với sự vắng mặt của các chu trình định hướng. Nếu cạnh giữa $V_0$ và $V_1$ không phải là $e[V_1]$, nó phải là $e[V_0]$, và cùng lập luận đó áp dụng cho chu trình

$$(V_1, V_0, V_{n-1}, \dots, V_1).$$

Do đó không có chu trình nào; *một cây định hướng là một cây tự do khi hướng của các cung được bỏ qua.*

Ngược lại, điều quan trọng cần lưu ý là chúng ta có thể đảo ngược quá trình vừa mô tả. Nếu bắt đầu với bất kỳ cây tự do khác rỗng nào, chẳng hạn như cây trong Hình 30, chúng ta có thể chọn *bất kỳ* đỉnh nào làm gốc $R$, và gán hướng cho các cạnh. Ý tưởng trực quan là "nhấc" đồ thị lên tại đỉnh $R$ và lắc nó; sau đó gán các mũi tên hướng lên trên. Một cách hình thức hơn, quy tắc như sau:

> Đổi cạnh $V \text{ --- } V'$ thành một cung đi từ $V$ đến $V'$ khi và chỉ khi đường đi đơn từ $V$ đến $R$ đi qua $V'$, tức là, nếu nó có dạng $(V_0, V_1, \dots, V_n)$, trong đó $n > 0$, $V_0 = V$, $V_1 = V'$, $V_n = R$.

Để kiểm chứng rằng một phép dựng như vậy là hợp lệ, chúng ta cần chứng minh rằng mỗi cạnh $V \text{ --- } V'$ được gán hướng $V \leftarrow V'$ hoặc hướng $V \rightarrow V'$; và điều này rất dễ chứng minh, vì nếu $(V, V_1, \dots, R)$ và $(V', V'_1, \dots, R)$ là các đường đi đơn, thì sẽ có một chu trình trừ phi $V = V'_1$ hoặc $V_1 = V'$. Phép dựng này chứng tỏ rằng hướng của các cung trong một cây định hướng hoàn toàn được xác định nếu ta biết đỉnh nào là gốc, vì vậy chúng không cần phải được vẽ ra trong các sơ đồ khi gốc đã được chỉ định rõ ràng.

<!-- [Vol. 1 | Book Page 374 | PDF Page 390] -->
<a id="page-374"></a>

![Hình 35. Ba cấu trúc cây.](../../assets/vol1/fig_02_35_three_tree_structures.png)

Bây giờ chúng ta thấy mối quan hệ giữa ba loại cây: cây (có thứ tự), vốn có tầm quan trọng hàng đầu trong các chương trình máy tính, như được định nghĩa ở đầu Mục 2.3; cây định hướng (hay cây không thứ tự); và cây tự do. Cả hai loại sau đều xuất hiện trong việc nghiên cứu các thuật toán máy tính, nhưng không thường xuyên bằng loại thứ nhất. *Sự khác biệt cốt lõi giữa các loại cấu trúc cây này chỉ đơn thuần là lượng thông tin được coi là có ý nghĩa.* Ví dụ, Hình 35 biểu diễn ba cây phân biệt nếu chúng được xét như những cây có thứ tự (với gốc ở trên cùng). Nếu xét như các cây định hướng, cây thứ nhất và cây thứ hai là đồng nhất, vì thứ tự từ trái sang phải của các cây con là không quan trọng; nếu xét như các cây tự do, cả ba đồ thị trong Hình 35 đều đồng nhất, vì gốc là không quan trọng.

Một *chu trình Euler* (*Eulerian circuit*) trong một đồ thị có hướng là một đường đi định hướng $(e_1, e_2, \dots, e_m)$ sao cho *mọi* cung trong đồ thị có hướng đều xuất hiện đúng một lần, và $\operatorname{fin}(e_m) = \operatorname{init}(e_1)$. Đây là một "phép duyệt toàn bộ" các cung của đồ thị có hướng. (Chu trình Euler mang tên này từ cuộc thảo luận nổi tiếng của Leonhard Euler vào năm 1736 về tính bất khả thi của việc đi qua mỗi cây cầu trong bảy cây cầu ở thành phố Königsberg đúng một lần trong một cuộc dạo chơi ngày Chủ nhật. Ông đã giải quyết bài toán tương tự cho đồ thị vô hướng. Cần phân biệt chu trình Euler với "chu trình Hamilton", vốn là những chu trình định hướng đi qua mỗi *đỉnh* đúng một lần; xem Chương 7.)

Một đồ thị có hướng được gọi là *cân bằng* (*balanced* — xem Hình 36) nếu mọi đỉnh $V$ đều có bậc vào bằng bậc ra của nó, tức là, nếu có bao nhiêu cạnh nhận $V$ làm đỉnh đầu thì cũng có bấy nhiêu cạnh nhận $V$ làm đỉnh cuối. Điều kiện này có liên hệ mật thiết với định luật Kirchhoff (xem bài tập 24). Nếu một đồ thị có hướng có một chu trình Euler, hiển nhiên nó phải liên thông và cân bằng — trừ phi nó có *các đỉnh cô lập* (*isolated vertices*), tức là các đỉnh có cả bậc vào lẫn bậc ra đều bằng không.

Cho đến lúc này trong tiểu mục này, chúng ta đã xem xét khá nhiều định nghĩa (đồ thị có hướng, cung, đỉnh đầu, đỉnh cuối, bậc ra, bậc vào, đường đi định hướng, đường đi định hướng đơn, chu trình định hướng, cây định hướng, chu trình Euler, đỉnh cô lập, và các tính chất liên thông mạnh, có gốc, và cân bằng), nhưng vẫn còn thiếu vắng những kết quả quan trọng kết nối các khái niệm này lại với nhau. Bây giờ chúng ta đã sẵn sàng cho những nội dung sâu sắc hơn. Kết quả cơ bản đầu tiên là một định lý của I. J. Good [*J. London Math. Soc.* **21** (1947), 167–169], người đã chỉ ra rằng các chu trình Euler luôn tồn tại trừ phi chúng hiển nhiên là bất khả thi:

<!-- [Vol. 1 | Book Page 375 | PDF Page 391] -->
<a id="page-375"></a>

![Hình 36. Một đồ thị có hướng cân bằng.](../../assets/vol1/fig_02_36_a_balanced_directed_graph.png)

**Định lý G.** *Một đồ thị có hướng, hữu hạn, không có đỉnh cô lập có một chu trình Euler khi và chỉ khi nó liên thông và cân bằng.*

*Chứng minh.* Giả sử $G$ cân bằng, và gọi

$$P = (e_1, \dots, e_m)$$

là một đường đi định hướng có độ dài lớn nhất có thể mà không sử dụng cung nào hai lần. Khi đó nếu $V = \operatorname{fin}(e_m)$, và nếu $k$ là bậc ra của $V$, thì tất cả $k$ cung $e$ có $\operatorname{init}(e) = V$ đều phải xuất hiện sẵn trong $P$; nếu không ta có thể nối thêm $e$ và thu được một đường đi dài hơn. Nhưng nếu $\operatorname{init}(e_j) = V$ và $j > 1$, thì $\operatorname{fin}(e_{j-1}) = V$. Do đó, vì $G$ cân bằng, ta phải có

$$\operatorname{init}(e_1) = V = \operatorname{fin}(e_m),$$

nếu không thì bậc vào của $V$ sẽ ít nhất là $k + 1$.

Bây giờ, bằng cách hoán vị vòng quanh của $P$, suy ra rằng bất kỳ cung $e$ nào không nằm trong đường đi sẽ không có chung đỉnh đầu hay đỉnh cuối với bất kỳ cung nào trong đường đi. Vì vậy, nếu $P$ không phải là một chu trình Euler thì $G$ không liên thông. $\blacksquare$

Có một mối liên hệ quan trọng giữa các chu trình Euler và các cây định hướng:

**Bổ đề E.** *Cho $(e_1, \dots, e_m)$ là một chu trình Euler của một đồ thị có hướng $G$ không có đỉnh cô lập. Đặt $R = \operatorname{fin}(e_m) = \operatorname{init}(e_1)$. Với mỗi đỉnh $V \ne R$, gọi $e[V]$ là lối ra cuối cùng khỏi $V$ trong chu trình; tức là,*

$$e[V] = e_j \qquad \text{nếu } \operatorname{init}(e_j) = V \quad \text{và} \quad \operatorname{init}(e_k) \ne V \quad \text{với } j < k \le m. \tag{1}$$

*Khi đó các đỉnh của $G$ cùng với các cung $e[V]$ tạo thành một cây định hướng có gốc $R$.*

*Chứng minh.* Các tính chất (a) và (b) trong định nghĩa của cây định hướng hiển nhiên được thỏa mãn. Theo bài tập 7, ta chỉ cần chứng minh rằng không có chu trình định hướng nào trong số các $e[V]$; nhưng điều này là hiển nhiên, vì nếu $\operatorname{fin}(e[V]) = V' = \operatorname{init}(e[V'])$, trong đó $e[V] = e_j$ và $e[V'] = e_{j'}$, thì $j < j'$. $\blacksquare$

Bổ đề này có lẽ có thể được hiểu rõ hơn nếu chúng ta lật ngược vấn đề và xét "những lối vào đầu tiên" tới mỗi đỉnh; những lối vào đầu tiên tạo thành một cây không thứ tự với tất cả các cung hướng *ra xa* khỏi $R$. Bổ đề E có một mệnh đề đảo đáng ngạc nhiên và quan trọng, được chứng minh bởi T. van Aardenne-Ehrenfest và N. G. de Bruijn [*Simon Stevin* **28** (1951), 203–217]:

<!-- [Vol. 1 | Book Page 376 | PDF Page 392] -->
<a id="page-376"></a>

**Định lý D.** *Cho $G$ là một đồ thị có hướng, cân bằng, hữu hạn, và gọi $G'$ là một cây định hướng bao gồm các đỉnh của $G$ cộng với một số cung của $G$. Gọi $R$ là gốc của $G'$ và gọi $e[V]$ là cung của $G'$ có đỉnh đầu $V$. Cho $e_1$ là một cung bất kỳ của $G$ có $\operatorname{init}(e_1) = R$. Khi đó $P = (e_1, e_2, \dots, e_m)$ là một chu trình Euler nếu nó là một đường đi định hướng thỏa mãn*
- *i) không có cung nào được sử dụng quá một lần; tức là, $e_j \ne e_k$ khi $j \ne k$.*
- *ii) $e[V]$ không được sử dụng trong $P$ trừ phi nó là lựa chọn duy nhất nhất quán với quy tắc (i); tức là, nếu $e_j = e[V]$ và nếu $e$ là một cung có $\operatorname{init}(e) = V$, thì $e = e_k$ với một $k \le j$ nào đó.*
- *iii) $P$ chỉ kết thúc khi nó không thể được nối dài thêm theo quy tắc (i); tức là, nếu $\operatorname{init}(e) = \operatorname{fin}(e_m)$, thì $e = e_k$ với một $k$ nào đó.*

*Chứng minh.* Theo (iii) và lập luận trong chứng minh của Định lý G, ta phải có $\operatorname{fin}(e_m) = \operatorname{init}(e_1) = R$. Bây giờ nếu $e$ là một cung không xuất hiện trong $P$, đặt $V = \operatorname{fin}(e)$. Vì $G$ cân bằng, suy ra $V$ là đỉnh đầu của một cung nào đó không nằm trong $P$; và nếu $V \ne R$, điều kiện (ii) cho ta biết rằng $e[V]$ không nằm trong $P$. Bây giờ sử dụng cùng lập luận đó với $e = e[V]$, và rốt cuộc ta thấy rằng $R$ là đỉnh đầu của một cung nào đó không nằm trong đường đi, mâu thuẫn với (iii). $\blacksquare$

Bản chất của Định lý D là nó chỉ cho chúng ta một cách đơn giản để dựng một chu trình Euler trong một đồ thị có hướng cân bằng, khi biết bất kỳ cây con định hướng nào của đồ thị đó. (Xem ví dụ trong bài tập 14.) Thực tế, Định lý D cho phép chúng ta đếm chính xác số lượng chu trình Euler trong một đồ thị có hướng; kết quả này cùng nhiều hệ quả quan trọng khác của những ý tưởng được phát triển trong tiểu mục này xuất hiện trong các bài tập dưới đây.

#### BÀI TẬP

**1.** $[M20]$ Chứng minh rằng nếu $V$ và $V'$ là các đỉnh của một đồ thị có hướng và nếu có một đường đi định hướng từ $V$ đến $V'$, thì có một đường đi định hướng đơn từ $V$ đến $V'$.

**2.** $[15]$ Những chu trình nào trong số mười "chu trình cơ sở" được liệt kê ở $(3)$ của Mục 2.3.4.1 là các chu trình *định hướng* trong đồ thị có hướng (Hình 32) của mục đó?

**3.** $[16]$ Hãy vẽ sơ đồ cho một đồ thị có hướng liên thông nhưng không có gốc.

**► 4.** $[M20]$ Khái niệm *sắp xếp tôpô* (*topological sorting*) có thể được định nghĩa cho bất kỳ đồ thị có hướng hữu hạn $G$ nào như là một cách sắp xếp tuyến tính các đỉnh $V_1 V_2 \dots V_n$ sao cho $\operatorname{init}(e)$ đứng trước $\operatorname{fin}(e)$ trong thứ tự đó với mọi cạnh $e$ của $G$. (Xem Mục 2.2.3, Hình 6 và 7.) Không phải mọi đồ thị có hướng hữu hạn đều có thể sắp xếp tôpô được; những đồ thị nào thì có thể? (Hãy sử dụng thuật ngữ của tiểu mục này để đưa ra câu trả lời.)

**5.** $[M16]$ Cho $G$ là một đồ thị có hướng chứa một đường đi định hướng $(e_1, \dots, e_n)$ với $\operatorname{fin}(e_n) = \operatorname{init}(e_1)$. Hãy đưa ra một chứng minh rằng $G$ không phải là một cây định hướng, sử dụng thuật ngữ được định nghĩa trong tiểu mục này.

**6.** $[M21]$ Đúng hay sai: Một đồ thị có hướng có gốc, không chứa chu trình và không chứa chu trình định hướng là một cây định hướng.

**► 7.** $[M22]$ Đúng hay sai: Một đồ thị có hướng thỏa mãn các tính chất (a) và (b) trong định nghĩa của cây định hướng, và không có chu trình định hướng, là một cây định hướng.

<!-- [Vol. 1 | Book Page 377 | PDF Page 393] -->
<a id="page-377"></a>

**8.** $[HM40]$ Nghiên cứu các tính chất của *các nhóm tự đẳng cấu* (*automorphism groups*) của các cây định hướng, tức là các nhóm bao gồm tất cả các hoán vị $\pi$ của các đỉnh và các cung sao cho ta có $\operatorname{init}(e\pi) = \operatorname{init}(e)\pi$, $\operatorname{fin}(e\pi) = \operatorname{fin}(e)\pi$.

**9.** $[18]$ Bằng cách gán hướng cho các cạnh, hãy vẽ cây định hướng tương ứng với cây tự do trong Hình 30 ở trang 363, với $G$ là gốc.

**10.** $[22]$ Một cây định hướng với các đỉnh $V_1, \dots, V_n$ có thể được biểu diễn bên trong máy tính bằng cách sử dụng một bảng $P[1], \dots, P[n]$ như sau: Nếu $V_j$ là gốc, $P[j] = 0$; ngược lại $P[j] = k$, nếu cung $e[V_j]$ đi từ $V_j$ đến $V_k$. (Như vậy $P[1], \dots, P[n]$ giống hệt như bảng "cha" được dùng trong Thuật toán 2.3.3E.)

Bài học đã chỉ ra cách một cây tự do có thể được chuyển đổi thành một cây định hướng bằng cách chọn bất kỳ đỉnh mong muốn nào làm gốc. Do đó, ta có thể bắt đầu với một cây định hướng có gốc $R$, sau đó chuyển đổi nó thành một cây tự do bằng cách bỏ qua định hướng của các cung, và cuối cùng gán các định hướng mới, thu được một cây định hướng với bất kỳ đỉnh được chỉ định nào làm gốc. Hãy thiết kế một thuật toán thực hiện phép biến đổi này: Bắt đầu với một bảng $P[1], \dots, P[n]$, biểu diễn một cây định hướng, và cho trước một số nguyên $j$, $1 \le j \le n$, hãy thiết kế thuật toán biến đổi bảng $P$ sao cho nó biểu diễn cùng cây tự do đó nhưng với $V_j$ là gốc.

**► 11.** $[28]$ Sử dụng các giả thiết của bài tập 2.3.4.1–6, nhưng với $(a_k, b_k)$ biểu diễn một cung đi từ $V_{a_k}$ đến $V_{b_k}$, hãy thiết kế một thuật toán không chỉ in ra một cây con tự do như trong thuật toán đó, mà còn in ra các chu trình cơ sở. [*Gợi ý:* Thuật toán được đưa ra trong lời giải của bài tập 2.3.4.1–6 có thể được kết hợp với thuật toán trong bài tập ngay trước đó.]

**12.** $[M10]$ Trong sự tương ứng giữa các cây định hướng như được định nghĩa ở đây và các cây định hướng như được định nghĩa ở đầu Mục 2.3, *bậc* (*degree*) của một nút cây bằng *bậc vào* hay *bậc ra* của đỉnh tương ứng?

**► 13.** $[M24]$ Chứng minh rằng nếu $R$ là một gốc của một đồ thị có hướng (có thể vô hạn) $G$, thì $G$ chứa một cây con định hướng có cùng các đỉnh như $G$ và có gốc $R$. (Hệ quả là, ta luôn có thể chọn cây con tự do trong các lưu đồ như Hình 32 của Mục 2.3.4.1 sao cho nó thực sự là một cây con *định hướng*; điều này sẽ xảy ra trong sơ đồ đó nếu chúng ta chọn $e''_{13}$, $e''_{19}$, $e_{20}$, và $e_{17}$ thay vì $e'_{13}$, $e'_{19}$, $e_{23}$, và $e_{15}$.)

**14.** $[21]$ Cho $G$ là đồ thị có hướng cân bằng trong Hình 36, và gọi $G'$ là cây con định hướng có các đỉnh $V_0$, $V_1$, $V_2$ và các cung $e_{01}$, $e_{21}$. Hãy tìm tất cả các đường đi $P$ thỏa mãn các điều kiện của Định lý D, bắt đầu với cung $e_{12}$.

**15.** $[M20]$ Đúng hay sai: Một đồ thị có hướng vừa liên thông vừa cân bằng thì liên thông mạnh.

**► 16.** $[M24]$ Trong một trò chơi bài solitaire phổ biến có tên là "đồng hồ" (*clock*), $52$ lá bài của một bộ bài tây thông thường được chia úp xuống thành $13$ chồng bài, mỗi chồng bốn lá; $12$ chồng bài được xếp thành một vòng tròn giống như $12$ giờ của mặt đồng hồ và chồng bài thứ mười ba được đặt ở chính giữa. Trò chơi solitaire tiếp diễn bằng cách lật ngửa lá bài trên cùng của chồng bài ở giữa, rồi nếu giá trị mặt bài của nó là $k$, ta đặt nó bên cạnh chồng bài thứ $k$. (Các số $1, 2, \dots, 13$ tương ứng với $\text{A}, 2, \dots, 10, \text{J}, \text{Q}, \text{K}$.) Trò chơi tiếp tục bằng cách lật ngửa lá bài trên cùng của chồng bài thứ $k$ và đặt nó bên cạnh chồng bài *của nó*, v.v., cho đến khi ta đạt tới một thời điểm không thể tiếp tục được nữa vì không còn lá bài nào để lật ngửa trên chồng bài được chỉ định. (Người chơi không có quyền lựa chọn nào trong trò chơi, vì các quy tắc đã quy định hoàn toàn những gì phải làm.) Trò chơi thắng nếu tất cả các lá bài đều được lật ngửa khi cuộc chơi kết thúc. [*Tài liệu tham khảo:* E. D. Cheney, *Patience* (Boston: Lee & Shepard, 1870), 62–65; trò chơi này được gọi là "Travellers' Patience" ở

<!-- [Vol. 1 | Book Page 378 | PDF Page 394] -->
<a id="page-378"></a>

Anh, theo M. Whitmore Jones, *Games of Patience* (London: L. Upcott Gill, 1900), Chương 7.]

Hãy chứng minh rằng trò chơi sẽ thắng khi và chỉ khi đồ thị có hướng sau đây là một cây định hướng: Các đỉnh là $V_1, V_2, \dots, V_{13}$; các cung là $e_1, e_2, \dots, e_{12}$, trong đó $e_j$ đi từ $V_j$ đến $V_k$ nếu $k$ là lá bài *dưới cùng* trong chồng bài $j$ sau khi chia bài.

(Đặc biệt, nếu lá bài dưới cùng của chồng bài $j$ là một lá "$j$", với $j \ne 13$, dễ thấy rằng trò chơi chắc chắn thua, vì lá bài này không bao giờ có thể được lật ngửa lên. Kết quả được chứng minh trong bài tập này cung cấp một cách nhanh hơn nhiều để chơi trò chơi này!)

**17.** $[M32]$ Xác suất thắng trò chơi bài solitaire đồng hồ (được mô tả trong bài tập 16) là bao nhiêu, giả sử bộ bài được xáo ngẫu nhiên? Xác suất để có đúng $k$ lá bài vẫn còn úp khi trò chơi kết thúc là bao nhiêu?

**18.** $[M30]$ Cho $G$ là một đồ thị có $n + 1$ đỉnh $V_0, V_1, \dots, V_n$ và $m$ cạnh $e_1, \dots, e_m$. Biến $G$ thành một đồ thị có hướng bằng cách gán một định hướng tùy ý cho mỗi cạnh; sau đó dựng ma trận $A$ kích thước $m \times (n + 1)$ với

$$a_{ij} = \begin{cases} +1, & \text{nếu } \operatorname{init}(e_i) = V_j; \\ -1, & \text{nếu } \operatorname{fin}(e_i) = V_j; \\ 0, & \text{trong trường hợp ngược lại.} \end{cases}$$

Gọi $A_0$ là ma trận $A$ kích thước $m \times n$ sau khi đã xóa cột $0$.
- **a)** Nếu $m = n$, hãy chứng minh rằng định thức của $A_0$ bằng $0$ nếu $G$ không phải là một cây tự do, và bằng $\pm 1$ nếu $G$ là một cây tự do.
- **b)** Chứng minh rằng với $m$ tổng quát, định thức của $A_0^T A_0$ là số lượng cây con tự do của $G$ (tức là số cách chọn $n$ trong số $m$ cạnh sao cho đồ thị thu được là một cây tự do). [*Gợi ý:* Sử dụng (a) và kết quả của bài tập 1.2.3–46.]

**19.** $[M31]$ (*Định lý cây ma trận — The matrix tree theorem.*) Cho $G$ là một đồ thị có hướng có $n + 1$ đỉnh $V_0, V_1, \dots, V_n$. Gọi $A$ là ma trận kích thước $(n + 1) \times (n + 1)$ với

$$a_{ij} = \begin{cases} -k, & \text{nếu } i \ne j \text{ và có } k \text{ cung từ } V_i \text{ đến } V_j; \\ t, & \text{nếu } i = j \text{ và có } t \text{ cung từ } V_j \text{ đến các đỉnh khác.} \end{cases}$$

(Từ đó suy ra $a_{i0} + a_{i1} + \dots + a_{in} = 0$ với $0 \le i \le n$.) Gọi $A_0$ là cùng ma trận đó nhưng xóa đi hàng $0$ và cột $0$. Ví dụ, nếu $G$ là đồ thị có hướng ở Hình 36, ta có

$$A = \begin{pmatrix} 2 & -2 & 0 \\ -1 & 3 & -2 \\ -1 & -1 & 2 \end{pmatrix}, \qquad A_0 = \begin{pmatrix} 3 & -2 \\ -1 & 2 \end{pmatrix}.$$

- **a)** Chứng minh rằng nếu $a_{00} = 0$ và $a_{jj} = 1$ với $1 \le j \le n$, và nếu $G$ không chứa cung nào đi từ một đỉnh đến chính nó, thì $\det A_0 = [G \text{ là một cây định hướng có gốc } V_0]$.
- **b)** Chứng minh rằng trong trường hợp tổng quát, $\det A_0$ là số lượng cây con định hướng của $G$ có gốc tại $V_0$ (tức là số cách chọn $n$ cung trong số các cung của $G$ sao cho đồ thị có hướng thu được là một cây định hướng, với $V_0$ là gốc). [*Gợi ý:* Sử dụng quy nạp theo số lượng cung.]

**20.** $[M21]$ Nếu $G$ là một đồ thị vô hướng trên $n + 1$ đỉnh $V_0, \dots, V_n$, gọi $B$ là ma trận kích thước $n \times n$ được định nghĩa như sau với $1 \le i, j \le n$:

$$b_{ij} = \begin{cases} t, & \text{nếu } i = j \text{ và có } t \text{ cạnh chạm tới } V_j; \\ -1, & \text{nếu } i \ne j \text{ và } V_i \text{ kề với } V_j; \\ 0, & \text{trong trường hợp ngược lại.} \end{cases}$$

<!-- [Vol. 1 | Book Page 379 | PDF Page 395] -->
<a id="page-379"></a>

Ví dụ, nếu $G$ là đồ thị ở Hình 29 trang 363, với $(V_0, V_1, V_2, V_3, V_4) = (A, B, C, D, E)$, ta tìm được

$$B = \begin{pmatrix} 3 & 0 & -1 & -1 \\ 0 & 2 & -1 & 0 \\ -1 & -1 & 3 & -1 \\ -1 & 0 & -1 & 2 \end{pmatrix}.$$

Hãy chứng minh rằng số lượng cây con tự do của $G$ là $\det B$. [*Gợi ý:* Sử dụng bài tập 18 hoặc 19.]

**21.** $[HM38]$ (T. van Aardenne-Ehrenfest và N. G. de Bruijn.) Hình 36 là một ví dụ về một đồ thị có hướng không chỉ cân bằng, mà còn *chính quy* (*regular*), nghĩa là mọi đỉnh đều có cùng bậc vào và bậc ra như mọi đỉnh khác. Cho $G$ là một đồ thị có hướng chính quy có $n + 1$ đỉnh $V_0, V_1, \dots, V_n$, trong đó mọi đỉnh đều có bậc vào và bậc ra bằng $m$. (Do đó có tổng cộng $(n + 1)m$ cung.) Gọi $G^*$ là đồ thị có $(n + 1)m$ đỉnh tương ứng với các cung của $G$; ký hiệu một đỉnh của $G^*$ tương ứng với một cung từ $V_j$ đến $V_k$ trong $G$ là $V_{jk}$. Một cung đi từ $V_{jk}$ đến $V_{j'k'}$ trong $G^*$ khi và chỉ khi $k = j'$. Ví dụ, nếu $G$ là đồ thị có hướng ở Hình 36, $G^*$ được biểu diễn trong Hình 37. Một chu trình Euler trong $G$ là một chu trình Hamilton trong $G^*$ và ngược lại.

Hãy chứng minh rằng số lượng cây con định hướng của $G^*$ bằng $m^{(n+1)(m-1)}$ nhân với số lượng cây con định hướng của $G$. [*Gợi ý:* Sử dụng bài tập 19.]

![Hình 37. Đồ thị có hướng của các cung tương ứng với Hình 36. (Xem bài tập 21.)](../../assets/vol1/fig_02_37_arc_digraph.png)

<!-- [Vol. 1 | Book Page 380 | PDF Page 396] -->
<a id="page-380"></a>

**► 22.** $[M26]$ Cho $G$ là một đồ thị có hướng, cân bằng với các đỉnh $V_1, V_2, \dots, V_n$ và không có đỉnh cô lập. Gọi $\sigma_j$ là bậc ra của $V_j$. Hãy chứng minh rằng số lượng chu trình Euler của $G$ là

$$(\sigma_1 + \sigma_2 + \dots + \sigma_n) \, T \prod_{j=1}^n (\sigma_j - 1)!,$$

trong đó $T$ là số lượng cây con định hướng của $G$ có gốc $V_1$. [*Lưu ý:* Thừa số $(\sigma_1 + \dots + \sigma_n)$, vốn là số lượng cung của $G$, có thể được lược bỏ nếu chu trình Euler $(e_1, \dots, e_m)$ được coi là trùng với $(e_k, \dots, e_m, e_1, \dots, e_{k-1})$.]

**► 23.** $[M33]$ (N. G. de Bruijn.) Với mỗi dãy số nguyên không âm $x_1, \dots, x_k$ nhỏ hơn $m$, cho $f(x_1, \dots, x_k)$ là một số nguyên không âm nhỏ hơn $m$. Định nghĩa một dãy vô hạn như sau: $X_1 = X_2 = \dots = X_k = 0$; $X_{n+k+1} = f(X_{n+k}, \dots, X_{n+1})$ khi $n \ge 0$. Có bao nhiêu hàm $f$ trong số $m^{m^k}$ hàm khả dĩ làm cho dãy này tuần hoàn với chu kỳ có độ dài cực đại $m^k$? [*Gợi ý:* Dựng một đồ thị có hướng có các đỉnh $(x_1, \dots, x_{k-1})$ với mọi $0 \le x_j < m$, và có các cung đi từ $(x_1, x_2, \dots, x_{k-1})$ đến $(x_2, \dots, x_{k-1}, x_k)$; áp dụng bài tập 21 và 22.]

**► 24.** $[M20]$ Cho $G$ là một đồ thị có hướng liên thông với các cung $e_0, e_1, \dots, e_m$. Cho $E_0, E_1, \dots, E_m$ là một tập hợp các số nguyên dương thỏa mãn định luật Kirchhoff cho $G$; tức là, với mỗi đỉnh $V$,

$$\sum_{\operatorname{init}(e_j)=V} E_j = \sum_{\operatorname{fin}(e_j)=V} E_j.$$

Giả sử thêm rằng $E_0 = 1$. Hãy chứng minh rằng có một đường đi định hướng trong $G$ từ $\operatorname{fin}(e_0)$ đến $\operatorname{init}(e_0)$ sao cho cạnh $e_j$ xuất hiện đúng $E_j$ lần, với $1 \le j \le m$, trong khi cạnh $e_0$ không xuất hiện. [*Gợi ý:* Áp dụng Định lý G cho một đồ thị có hướng thích hợp.]

**25.** $[26]$ Hãy thiết kế một cách biểu diễn trên máy tính cho các đồ thị có hướng nhằm tổng quát hóa cách biểu diễn cây nhị phân có luồng phải (*right-threaded binary tree*) của một cây. Sử dụng hai trường liên kết `ALINK`, `BLINK` và hai trường một bit `ATAG`, `BTAG`; và thiết kế cách biểu diễn sao cho: (i) có một nút cho mỗi *cung* của đồ thị có hướng (*không phải* cho mỗi đỉnh); (ii) nếu đồ thị có hướng là một cây định hướng có gốc $R$, và nếu ta thêm một cung từ $R$ đến một đỉnh mới $H$, thì cách biểu diễn của đồ thị có hướng này về cơ bản giống hệt như cách biểu diễn có luồng phải của cây định hướng này (với một thứ tự nào đó được áp đặt lên các nút con trong mỗi gia đình), theo nghĩa là `ALINK`, `BLINK`, `BTAG` lần lượt giống hệt như `LLINK`, `RLINK`, `RTAG` trong Mục 2.3.2; và (iii) cách biểu diễn có tính đối xứng theo nghĩa là việc hoán đổi `ALINK`, `ATAG` với `BLINK`, `BTAG` tương đương với việc đổi hướng tất cả các cung của đồ thị có hướng.

**► 26.** $[HM39]$ (*Phân tích một thuật toán ngẫu nhiên.*) Cho $G$ là một đồ thị có hướng trên các đỉnh $V_1, V_2, \dots, V_n$. Giả sử rằng $G$ biểu diễn lưu đồ cho một thuật toán, trong đó $V_1$ là đỉnh Start và $V_n$ là đỉnh Stop. (Do đó $V_n$ là một gốc của $G$.) Giả sử mỗi cung $e$ của $G$ đã được gán một xác suất $p(e)$, trong đó các xác suất thỏa mãn các điều kiện

$$0 < p(e) \le 1; \qquad \sum_{\operatorname{init}(e)=V_j} p(e) = 1 \quad \text{với } 1 \le j < n.$$

Xét một đường đi ngẫu nhiên, bắt đầu tại $V_1$ và tiếp theo chọn nhánh $e$ của $G$ với xác suất $p(e)$, cho đến khi chạm tới $V_n$; việc lựa chọn nhánh đi tại mỗi bước độc lập với tất cả các lựa chọn trước đó.

<!-- [Vol. 1 | Book Page 381 | PDF Page 397] -->
<a id="page-381"></a>

Ví dụ, xét đồ thị của bài tập 2.3.4.1–7, và gán các xác suất tương ứng $1, \frac{1}{2}, \frac{1}{2}, \frac{1}{2}, 1, \frac{3}{4}, \frac{1}{4}, \frac{1}{4}, \frac{1}{4}$ cho các cung $e_1, e_2, \dots, e_9$. Khi đó đường đi "$\text{Start} \text{–} A \text{–} B \text{–} C \text{–} A \text{–} D \text{–} B \text{–} C \text{–} \text{Stop}$" được chọn với xác suất $1 \cdot \frac{1}{2} \cdot 1 \cdot \frac{1}{2} \cdot \frac{1}{2} \cdot \frac{3}{4} \cdot 1 \cdot \frac{1}{4} = \frac{3}{128}$.

Những đường đi ngẫu nhiên như vậy được gọi là *xích Markov* (*Markov chains*), đặt theo tên nhà toán học người Nga Andrei A. Markov, người đầu tiên thực hiện những nghiên cứu sâu rộng về các quá trình ngẫu nhiên thuộc loại này. Tình huống này đóng vai trò như một mô hình cho một số thuật toán nhất định, mặc dù yêu cầu của chúng ta rằng mỗi lựa chọn phải độc lập với các lựa chọn khác là một giả thiết rất mạnh. Mục đích của bài tập này là phân tích thời gian tính toán cho các thuật toán thuộc loại này.

Việc phân tích trở nên thuận lợi hơn bằng cách xét ma trận $A = (a_{ij})$ kích thước $n \times n$, trong đó $a_{ij} = \sum p(e)$ lấy tổng trên tất cả các cung $e$ đi từ $V_i$ đến $V_j$. Nếu không có cung nào như vậy, $a_{ij} = 0$. Ma trận $A$ cho ví dụ được xét ở trên là

$$\begin{pmatrix}
0 & 1 & 0 & 0 & 0 & 0 \\
0 & 0 & \frac{1}{2} & 0 & \frac{1}{2} & 0 \\
0 & 0 & 0 & 1 & 0 & 0 \\
0 & \frac{1}{2} & 0 & 0 & \frac{1}{4} & \frac{1}{4} \\
0 & 0 & \frac{3}{4} & 0 & 0 & \frac{1}{4} \\
0 & 0 & 0 & 0 & 0 & 0
\end{pmatrix}.$$

Dễ dàng suy ra rằng $(A^k)_{ij}$ là xác suất để một đường đi bắt đầu tại $V_i$ sẽ ở tại $V_j$ sau $k$ bước.

Hãy chứng minh các sự kiện sau đây, đối với một đồ thị có hướng $G$ tùy ý thuộc loại đã nêu:
- **a)** Ma trận $(I - A)$ khả nghịch (không suy biến). [*Gợi ý:* Chứng minh rằng không có vectơ khác không $x$ nào thỏa mãn $x A^n = x$.]
- **b)** Số lần trung bình mà đỉnh $V_j$ xuất hiện trong đường đi là

$$(I - A)^{-1}_{1j} = \operatorname{cofactor}_{j1}(I - A) / \det(I - A), \qquad \text{với } 1 \le j \le n.$$

  [Như vậy trong ví dụ đang xét, ta thấy rằng các đỉnh $A$, $B$, $C$, $D$ được đi qua trung bình lần lượt là $\frac{13}{6}$, $\frac{7}{3}$, $\frac{7}{3}$, $\frac{5}{3}$ lần.]
- **c)** Xác suất để $V_j$ xuất hiện trong đường đi là

$$a_j = \operatorname{cofactor}_{j1}(I - A) / \operatorname{cofactor}_{jj}(I - A);$$

  hơn nữa, $a_n = 1$, nên đường đi kết thúc sau một số hữu hạn bước với xác suất bằng một.
- **d)** Xác suất để một đường đi ngẫu nhiên bắt đầu tại $V_j$ sẽ không bao giờ quay trở lại $V_j$ là $b_j = \det(I - A) / \operatorname{cofactor}_{jj}(I - A)$.
- **e)** Xác suất để $V_j$ xuất hiện đúng $k$ lần trong đường đi là $a_j(1 - b_j)^{k-1}b_j$, với $k \ge 1$, $1 \le j \le n$.

**27.** $[M30]$ (*Trạng thái dừng — Steady states.*) Cho $G$ là một đồ thị có hướng trên các đỉnh $V_1, \dots, V_n$, có các cung đã được gán xác suất $p(e)$ như trong bài tập 26. Tuy nhiên, thay vì có các đỉnh Start và Stop, hãy giả sử rằng $G$ liên thông mạnh; như vậy mỗi đỉnh $V_j$ đều là một gốc, và ta giả sử rằng các xác suất $p(e)$ đều dương và thỏa mãn $\sum_{\operatorname{init}(e)=V_j} p(e) = 1$ với mọi $j$. Một quá trình ngẫu nhiên thuộc loại được mô tả trong bài tập 26 được gọi là có một "trạng thái dừng" $(x_1, \dots, x_n)$ nếu

$$x_j = \sum_{\operatorname{fin}(e)=V_j} p(e) \, x_{\operatorname{init}(e)}, \qquad 1 \le j \le n.$$

<!-- [Vol. 1 | Book Page 382 | PDF Page 398] -->
<a id="page-382"></a>

Gọi $t_j$ là tổng, lấy trên tất cả các cây con định hướng $T_j$ của $G$ có gốc tại $V_j$, của các tích $\prod_{e \in T_j} p(e)$. Hãy chứng minh rằng $(t_1, \dots, t_n)$ là một trạng thái dừng của quá trình ngẫu nhiên đó.

**► 28.** $[M35]$ Xét định thức cấp $(m + n) \times (m + n)$ được minh họa ở đây với $m = 2$ và $n = 3$:

$$\det \begin{pmatrix}
a_{10} + a_{11} + a_{12} + a_{13} & 0 & a_{11} & a_{12} & a_{13} \\
0 & a_{20} + a_{21} + a_{22} + a_{23} & a_{21} & a_{22} & a_{23} \\
b_{11} & b_{12} & b_{10} + b_{11} + b_{12} & 0 & 0 \\
b_{21} & b_{22} & 0 & b_{20} + b_{21} + b_{22} & 0 \\
b_{31} & b_{32} & 0 & 0 & b_{30} + b_{31} + b_{32}
\end{pmatrix}.$$

Hãy chứng minh rằng khi định thức này được khai triển thành một đa thức theo các biến $a$ và $b$, mỗi số hạng khác không đều có hệ số $+1$. Có bao nhiêu số hạng xuất hiện trong khai triển? Hãy đưa ra một quy tắc, liên quan đến các cây định hướng, đặc trưng hóa chính xác những số hạng nào hiện diện.

### \*2.3.4.3. "Bổ đề vô cực"

Cho đến nay chúng ta chủ yếu tập trung vào các cây chỉ có hữu hạn đỉnh (nút), nhưng các định nghĩa mà chúng ta đã đưa ra cho cây tự do và cây định hướng cũng áp dụng được cho cả các đồ thị vô hạn. Các cây *có thứ tự* vô hạn có thể được định nghĩa theo nhiều cách; chẳng hạn, chúng ta có thể mở rộng khái niệm "ký hiệu thập phân Dewey" sang các họ vô hạn các con số, như trong bài tập 2.3–14. Ngay cả trong việc nghiên cứu các thuật toán máy tính, đôi khi cũng có nhu cầu cần biết các tính chất của cây vô hạn — ví dụ, để chứng minh bằng phản chứng rằng một cây nào đó *không* vô hạn. Một trong những tính chất cơ bản nhất của cây vô hạn, lần đầu tiên được phát biểu ở dạng tổng quát đầy đủ bởi D. Kőnig, là tính chất sau đây:

**Định lý K.** (*"Bổ đề vô cực" — The "infinity lemma."*) *Mọi cây định hướng vô hạn trong đó mỗi đỉnh đều có bậc hữu hạn đều có một đường đi vô hạn tới gốc, tức là, một dãy vô hạn các đỉnh $V_0, V_1, V_2, \dots$ trong đó $V_0$ là gốc và $\operatorname{fin}(e[V_{j+1}]) = V_j$ với mọi $j \ge 0$.*

*Chứng minh.* Chúng ta định nghĩa đường đi bằng cách bắt đầu với $V_0$, gốc của cây định hướng. Giả sử rằng $j \ge 0$ và $V_j$ đã được chọn sao cho nó có vô số hậu duệ. Bậc của $V_j$ là hữu hạn theo giả thiết, nên $V_j$ có hữu hạn nút con $U_1, \dots, U_n$. Ít nhất một trong số các nút con này phải sở hữu vô số hậu duệ, vì vậy ta lấy $V_{j+1}$ là một nút con như thế của $V_j$.

Khi đó $V_0, V_1, V_2, \dots$ là một đường đi vô hạn tới gốc. $\blacksquare$

Những sinh viên học giải tích có thể nhận ra rằng lập luận được sử dụng ở đây về bản chất giống với lập luận được dùng để chứng minh định lý Bolzano–Weierstrass cổ điển, "Một tập hợp vô hạn bị chặn các số thực có một điểm tụ." Một cách phát biểu Định lý K, như Kőnig đã nhận xét, là như sau: "Nếu loài người không bao giờ tuyệt chủng, thì có một ai đó đang sống hiện nay có một dòng dõi hậu duệ sẽ không bao giờ tuyệt chủng."

Hầu hết mọi người đều nghĩ rằng Định lý K là hoàn toàn hiển nhiên khi họ mới bắt gặp nó lần đầu, nhưng sau khi suy ngẫm kỹ hơn và xem xét thêm các ví dụ, họ mới nhận ra rằng có một điều gì đó sâu sắc ở trong nó. Mặc dù bậc của mỗi nút của cây là hữu hạn, chúng ta không hề giả sử rằng các bậc này *bị chặn* (nhỏ hơn một số $N$ nào đó đối với mọi đỉnh), vì vậy có thể có những nút với bậc ngày càng cao hơn. Ít nhất cũng có thể hình dung rằng dòng dõi hậu duệ của tất cả mọi người rốt cuộc đều sẽ tuyệt chủng mặc dù sẽ có một số gia đình duy trì được một triệu

<!-- [Vol. 1 | Book Page 383 | PDF Page 399] -->
<a id="page-383"></a>

thế hệ, những gia đình khác được một tỷ thế hệ, v.v. Thực tế, H. W. Watson đã từng công bố một "chứng minh" rằng dưới một số quy luật xác suất sinh học nhất định được duy trì vô thời hạn, sẽ có vô số người được sinh ra trong tương lai nhưng mỗi dòng tộc đều sẽ tuyệt chủng với xác suất bằng một. Bài báo của ông [*J. Anthropological Inst. Gt. Britain and Ireland* **4** (1874), 138–144] chứa những định lý quan trọng và có tầm ảnh hưởng sâu rộng bất chấp sai sót nhỏ khiến ông đưa ra phát biểu này, và điều đáng chú ý là ông đã không nhận thấy các kết luận của mình mâu thuẫn về mặt logic.

Mệnh đề phản đảo của Định lý K có thể áp dụng trực tiếp cho các thuật toán máy tính: *Nếu chúng ta có một thuật toán định kỳ tự chia nhỏ thành hữu hạn các thuật toán con, và nếu mỗi chuỗi thuật toán con rốt cuộc đều kết thúc, thì bản thân thuật toán đó cũng kết thúc.*

Diễn đạt theo một cách khác nữa, giả sử chúng ta có một tập hợp $S$, hữu hạn hoặc vô hạn, sao cho mỗi phần tử của $S$ là một dãy $(x_1, x_2, \dots, x_n)$ các số nguyên dương có độ dài hữu hạn $n \ge 0$. Nếu chúng ta áp đặt các điều kiện rằng
- i) nếu $(x_1, \dots, x_n)$ nằm trong $S$, thì $(x_1, \dots, x_k)$ cũng nằm trong $S$ với $0 \le k \le n$;
- ii) nếu $(x_1, \dots, x_n)$ nằm trong $S$, chỉ tồn tại hữu hạn giá trị $x_{n+1}$ sao cho $(x_1, \dots, x_n, x_{n+1})$ cũng nằm trong $S$;
- iii) không có dãy vô hạn $(x_1, x_2, \dots)$ nào mà tất cả các dãy con đầu $(x_1, x_2, \dots, x_n)$ của nó đều nằm trong $S$;

thì $S$ về bản chất là một cây định hướng, được xác định về cơ bản theo ký hiệu thập phân Dewey, và Định lý K cho chúng ta biết rằng $S$ là *hữu hạn*.

Một trong những ví dụ thuyết phục nhất về sức mạnh của Định lý K xuất hiện trong mối liên hệ với một họ các bài toán lát mặt phẳng thú vị được giới thiệu bởi Hao Wang. Một *loại bộ bốn* (*tetrad type*) là một hình vuông được chia thành bốn phần, mỗi phần mang một con số xác định bên trong nó, chẳng hạn như

![Loại bộ bốn (1)](../../assets/vol1/fig_02_3_4_3_eq1.png)

Bài toán *lát mặt phẳng* (*tiling the plane*) là lấy một tập hợp hữu hạn các loại bộ bốn, với nguồn cung cấp vô hạn các bộ bốn thuộc mỗi loại, và chỉ ra cách đặt một bộ bốn vào mỗi ô vuông của một mặt phẳng vô hạn (mà không xoay hay lấy đối xứng các loại bộ bốn) sao cho hai bộ bốn chỉ kề nhau nếu chúng có các con số bằng nhau tại nơi chúng tiếp xúc. Ví dụ, chúng ta có thể lát mặt phẳng bằng cách sử dụng sáu loại bộ bốn

![Sáu loại bộ bốn (2)](../../assets/vol1/fig_02_3_4_3_eq2.png)

theo về cơ bản chỉ một cách duy nhất, bằng cách lặp lại hình chữ nhật

![Hình chữ nhật được lát (3)](../../assets/vol1/fig_02_3_4_3_eq3.png)

<!-- [Vol. 1 | Book Page 384 | PDF Page 400] -->
<a id="page-384"></a>

lặp đi lặp lại mãi. Độc giả có thể dễ dàng kiểm tra rằng không có cách nào để lát mặt phẳng bằng ba loại bộ bốn

![Ba loại bộ bốn (4)](../../assets/vol1/fig_02_3_4_3_eq4.png)

Nhận xét của Wang [*Scientific American* **213**, 5 (November 1965), 98–106] là *nếu có thể lát được góc phần tư thứ nhất (phía trên bên phải) của mặt phẳng, thì có thể lát được toàn bộ mặt phẳng.* Điều này chắc chắn rất bất ngờ, bởi vì một phương pháp lát góc phần tư phía trên bên phải có liên quan đến một "đường biên" dọc theo hai trục $x$ và $y$, và dường như không đưa ra gợi ý nào về cách lát góc phần tư phía trên bên trái của mặt phẳng (vì các loại bộ bốn không được phép xoay hay lấy đối xứng). Chúng ta không thể loại bỏ đường biên chỉ đơn thuần bằng cách dịch chuyển lời giải của góc phần tư phía trên xuống dưới và sang trái, vì việc dịch chuyển lời giải đi một lượng lớn hơn hữu hạn là vô nghĩa. Nhưng chứng minh của Wang diễn ra như sau: Sự tồn tại của một lời giải cho góc phần tư phía trên bên phải hàm ý rằng có một cách để lát một hình vuông $2n \times 2n$, với mọi $n$. Tập hợp tất cả các lời giải cho bài toán lát các hình vuông có số chẵn ô trên mỗi cạnh tạo thành một cây định hướng, nếu các nút con của mỗi lời giải $2n \times 2n$ là $x$ chính là các lời giải $(2n + 2) \times (2n + 2)$ khả dĩ có thể thu được bằng cách viền thêm xung quanh $x$. Gốc của cây định hướng này là lời giải $0 \times 0$; các nút con của nó là các lời giải $2 \times 2$, v.v. Mỗi nút chỉ có hữu hạn nút con, vì bài toán lát mặt phẳng giả định rằng chỉ có hữu hạn loại bộ bốn được cho trước; do đó theo bổ đề vô cực, tồn tại một đường đi vô hạn tới gốc. Điều này có nghĩa là có một cách để lát toàn bộ mặt phẳng (mặc dù chúng ta có thể lúng túng không biết làm sao để tìm ra nó)!

Về những phát triển sau này trong bài toán lát bằng bộ bốn, xem cuốn sách tuyệt đẹp *Tilings and Patterns* của B. Grünbaum và G. C. Shephard (Freeman, 1987), Chương 11.

#### BÀI TẬP

**1.** $[M10]$ Bài học có đề cập đến một tập hợp $S$ chứa các dãy hữu hạn các số nguyên dương, và phát biểu rằng tập hợp này "về bản chất là một cây định hướng." Gốc của cây định hướng này là gì, và các cung là gì?

**2.** $[20]$ Chứng minh rằng nếu cho phép xoay các loại bộ bốn, thì luôn có thể lát được mặt phẳng.

**► 3.** $[M23]$ Nếu có thể lát được góc phần tư phía trên bên phải của mặt phẳng khi được cho một tập hợp *vô hạn* các loại bộ bốn, thì liệu có luôn lát được toàn bộ mặt phẳng hay không?

**4.** $[M25]$ (H. Wang.) Sáu loại bộ bốn $(2)$ dẫn đến một lời giải hình xuyến (*toroidal solution*) cho bài toán lát, tức là một lời giải trong đó một mẫu hình chữ nhật nào đó — cụ thể là $(3)$ — được nhân bản khắp toàn bộ mặt phẳng.

Giả sử không cần chứng minh rằng bất cứ khi nào có thể lát được mặt phẳng bằng một tập hợp hữu hạn các loại bộ bốn, thì đều có một lời giải hình xuyến sử dụng các loại bộ bốn đó. Hãy sử dụng giả thiết này cùng với bổ đề vô cực để thiết kế một thuật toán mà, khi được cho đặc tả của bất kỳ tập hợp hữu hạn các loại bộ bốn nào, sẽ xác định sau một số hữu hạn bước xem có tồn tại hay không một cách lát mặt phẳng bằng các loại bộ bốn này.

**5.** $[M40]$ Chứng minh rằng bằng cách sử dụng $92$ loại bộ bốn sau đây, ta có thể lát được mặt phẳng, nhưng không có lời giải hình xuyến nào theo nghĩa của bài tập 4.

<!-- [Vol. 1 | Book Page 385 | PDF Page 401] -->
<a id="page-385"></a>

Để đơn giản hóa việc đặc tả $92$ loại này, trước hết chúng ta hãy giới thiệu một số ký hiệu. Định nghĩa các "mã cơ sở" (*basic codes*) sau đây:

$$\begin{aligned}
\alpha &= (1,\, 2,\, 1,\, 2) & \beta &= (3,\, 4,\, 2,\, 1) & \gamma &= (2,\, 1,\, 3,\, 4) & \delta &= (4,\, 3,\, 4,\, 3) \\
a &= (Q, D, P, R) & b &= (\phantom{Q}, \phantom{D}, L, P) & c &= (U, Q, T, S) & d &= (\phantom{Q}, \phantom{D}, S, T) \\
N &= (Y, \phantom{D}, X, \phantom{R}) & J &= (D, U, \phantom{L}, X) & K &= (\phantom{U}, Y, R, L) & B &= (\phantom{Q}, \phantom{D}, \phantom{S}, \phantom{T}) \\
R &= (\phantom{Y}, \phantom{D}, R, R) & L &= (\phantom{D}, \phantom{U}, L, L) & P &= (\phantom{U}, \phantom{Y}, P, P) & S &= (\phantom{Q}, \phantom{D}, S, S) \\
& & T &= (\phantom{D}, \phantom{U}, T, T) & X &= (\phantom{U}, \phantom{Y}, X, X) & & \\
Y &= (Y, Y, \phantom{R}, \phantom{R}) & U &= (U, U, \phantom{T}, \phantom{T}) & D &= (D, D, \phantom{X}, \phantom{X}) & Q &= (Q, Q, \phantom{S}, \phantom{S})
\end{aligned}$$

Các loại bộ bốn bây giờ là

$$\begin{aligned}
&\alpha\{a, b, c, d\} && [\text{4 loại}] \\
&\beta\{Y\{B, U, Q\}\{P, T\},\, \{B, U, D, Q\}\{P, S, T\},\, K\{B, U, Q\}\} && [\text{21 loại}] \\
&\gamma\{\{\{X, B\}\{L, P, S, T\}, R\}\{B, Q\},\, J\{L, P, S, T\}\} && [\text{22 loại}] \\
&\delta\{X\{L, P, S, T\}\{B, Q\},\, Y\{B, U, Q\}\{P, T\},\, N\{a, b, c, d\}, && \\
&\qquad J\{L, P, S, T\},\, K\{B, U, Q\},\, \{R, L, P, S, T\}\{B, U, D, Q\}\} && [\text{45 loại}]
\end{aligned}$$

Những cách viết tắt này có nghĩa là các mã cơ sở sẽ được ghép lại với nhau theo từng thành phần và được sắp xếp theo thứ tự bảng chữ cái trong mỗi thành phần; như vậy

$$\beta Y\{B, U, Q\}\{P, T\}$$

đại diện cho sáu loại $\beta Y B P$, $\beta Y U P$, $\beta Y Q P$, $\beta Y B T$, $\beta Y U T$, $\beta Y Q T$. Loại $\beta Y Q T$ là

$$(3, 4, 2, 1)(Y, Y, \phantom{R}, \phantom{R})(Q, Q, \phantom{S}, \phantom{S})(\phantom{D}, \phantom{U}, T, T) = (3QY, 4QY, 2T, 1T)$$

sau khi nhân các thành phần tương ứng và sắp xếp theo thứ tự. Biểu thức này tương ứng với loại bộ bốn được chỉ ra ở hình bên phải, trong đó chúng ta sử dụng các chuỗi ký hiệu thay vì các con số trong bốn phần tư của loại bộ bốn. Hai loại bộ bốn chỉ có thể được đặt cạnh nhau nếu chúng có cùng chuỗi ký hiệu tại vị trí tiếp xúc.

![Loại bộ bốn \beta Y Q T](../../assets/vol1/fig_02_3_4_3_ex5.png)

Một bộ bốn $\beta$ là một bộ bốn có chứa $\beta$ trong đặc tả của nó như đã cho ở trên. Để bắt đầu tìm lời giải cho bài tập này, hãy lưu ý rằng bất kỳ bộ bốn $\beta$ nào cũng phải có một bộ bốn $\alpha$ ở bên trái và bên phải của nó, và một bộ bốn $\delta$ ở phía trên và phía dưới. Một bộ bốn $\alpha a$ phải có $\beta K B$ hoặc $\beta K U$ hoặc $\beta K Q$ ở bên phải của nó, và tiếp theo phải là một bộ bốn $\alpha b$, v.v.

(Phép dựng này là một phiên bản đơn giản hóa của một phép dựng tương tự được đưa ra bởi Robert Berger, người đã tiến tới chứng minh rằng bài toán tổng quát trong bài tập 4, khi không có giả thiết sai lầm kia, là không thể giải được. Xem *Memoirs Amer. Math. Soc.* **66** (1966).)

**► 6.** $[M23]$ (Otto Schreier.) Trong một bài báo nổi tiếng [*Nieuw Archief voor Wiskunde* (2) **15** (1927), 212–216], B. L. van der Waerden đã chứng minh định lý sau đây:

> *Nếu $k$ và $m$ là các số nguyên dương, và nếu ta có $k$ tập hợp $S_1, \dots, S_k$ gồm các số nguyên dương sao cho mọi số nguyên dương đều thuộc ít nhất một trong các tập hợp này, thì ít nhất một trong các tập hợp $S_j$ chứa một cấp số cộng có độ dài $m$.*

(Phát biểu sau có nghĩa là tồn tại các số nguyên $a$ và $\delta > 0$ sao cho $a + \delta, a + 2\delta, \dots, a + m\delta$ đều thuộc $S_j$.) Nếu có thể, hãy sử dụng kết quả này và bổ đề vô cực để chứng minh phát biểu mạnh hơn sau đây:

> *Nếu $k$ và $m$ là các số nguyên dương, tồn tại một số $N$ sao cho nếu ta có $k$ tập hợp $S_1, \dots, S_k$ gồm các số nguyên mà mọi số nguyên từ $1$ đến $N$ đều thuộc ít nhất một trong các tập hợp này, thì ít nhất một trong các tập hợp $S_j$ chứa một cấp số cộng có độ dài $m$.*

<!-- [Vol. 1 | Book Page 386 | PDF Page 402] -->
<a id="page-386"></a>

**► 7.** $[M30]$ Nếu có thể, hãy sử dụng định lý van der Waerden ở bài tập 6 và bổ đề vô cực để chứng minh phát biểu mạnh hơn sau đây:

> *Nếu $k$ là một số nguyên dương, và nếu ta có $k$ tập hợp $S_1, \dots, S_k$ gồm các số nguyên mà mọi số nguyên dương đều thuộc ít nhất một trong các tập hợp này, thì ít nhất một trong các tập hợp $S_j$ chứa một cấp số cộng dài vô hạn.*

**► 8.** $[M39]$ (J. B. Kruskal.) Nếu $T$ và $T'$ là các cây (hữu hạn, có thứ tự), gọi ký hiệu $T \subseteq T'$ có nghĩa là $T$ có thể nhúng được vào $T'$, như trong bài tập 2.3.2–22. Hãy chứng minh rằng nếu $T_1, T_2, T_3, \dots$ là một dãy vô hạn bất kỳ các cây, thì tồn tại các số nguyên $j < k$ sao cho $T_j \subseteq T_k$. (Nói cách khác, không thể dựng được một dãy vô hạn các cây mà trong đó không có cây nào chứa bất kỳ cây nào đứng trước nó trong dãy. Sự kiện này có thể được sử dụng để chứng minh rằng một số thuật toán nhất định bắt buộc phải kết thúc.)

### \*2.3.4.4. Đếm cây

Một số ứng dụng giàu tính gợi mở nhất của lý thuyết toán học về cây vào việc phân tích thuật toán có liên quan đến các công thức đếm xem có bao nhiêu cây khác nhau thuộc nhiều loại khác nhau. Ví dụ, nếu chúng ta muốn biết có thể dựng được bao nhiêu cây định hướng khác nhau có bốn đỉnh không phân biệt, chúng ta thấy rằng chỉ có đúng $4$ khả năng:

![Bốn cây định hướng với bốn đỉnh không phân biệt (1)](../../assets/vol1/fig_02_3_4_4_eq1.png)

Đối với bài toán đếm đầu tiên của chúng ta, hãy xác định số lượng $a_n$ các cây định hướng khác nhau về mặt cấu trúc có $n$ đỉnh. Hiển nhiên, $a_1 = 1$. Nếu $n > 1$, cây có một gốc và một số cây con; giả sử có $j_1$ cây con có $1$ đỉnh, $j_2$ cây con có $2$ đỉnh, v.v. Khi đó ta có thể chọn $j_k$ cây trong số $a_k$ cây $k$-đỉnh khả dĩ theo

$$\binom{a_k + j_k - 1}{j_k}$$

cách, vì cho phép lặp lại (bài tập 1.2.6–60), và do đó ta thấy rằng

$$a_n = \sum_{j_1 + 2j_2 + \dots = n - 1} \binom{a_1 + j_1 - 1}{j_1} \dots \binom{a_{n-1} + j_{n-1} - 1}{j_{n-1}}, \qquad \text{với } n > 1. \tag{2}$$

Nếu xét hàm sinh $A(z) = \sum_n a_n z^n$, với $a_0 = 0$, ta thấy rằng đồng nhất thức

$$\frac{1}{(1 - z^r)^a} = \sum_j \binom{a + j - 1}{j} z^{rj}$$

kết hợp với $(2)$ suy ra

$$A(z) = \frac{z}{(1 - z)^{a_1}(1 - z^2)^{a_2}(1 - z^3)^{a_3} \dots}. \tag{3}$$

Đây không phải là một dạng thật sự đẹp mắt cho $A(z)$, vì nó liên quan đến một tích vô hạn và các hệ số $a_1, a_2, \dots$ lại xuất hiện ở vế phải. Một cách biểu diễn $A(z)$ có tính thẩm mỹ hơn đôi chút được cho trong bài tập 1; nó dẫn đến một công thức tương đối

<!-- [Vol. 1 | Book Page 387 | PDF Page 403] -->
<a id="page-387"></a>

hiệu quả để tính các giá trị $a_n$ (xem bài tập 2) và, thực tế, nó cũng có thể được sử dụng để suy ra dáng điệu tiệm cận của $a_n$ khi $n$ lớn (xem bài tập 4). Ta tìm được

$$\begin{aligned}
A(z) = z + z^2 + 2z^3 + 4z^4 &+ 9z^5 + 20z^6 + 48z^7 + 115z^8 \\
&+ 286z^9 + 719z^{10} + 1842z^{11} + \dots.
\end{aligned} \tag{4}$$

Bây giờ, khi về cơ bản đã tìm được số lượng cây định hướng, sẽ khá thú vị nếu ta xác định số lượng *cây tự do* khác nhau về mặt cấu trúc có $n$ đỉnh. Chỉ có đúng hai cây tự do phân biệt có bốn đỉnh, đó là

![Hai cây tự do với bốn đỉnh (5)](../../assets/vol1/fig_02_3_4_4_eq5.png)

bởi vì hai cây đầu tiên và hai cây cuối cùng trong các cây định hướng ở $(1)$ trở nên đồng nhất khi bỏ đi định hướng.

Chúng ta đã thấy rằng có thể chọn một đỉnh $X$ bất kỳ của một cây tự do và gán hướng cho các cạnh theo một cách duy nhất sao cho nó trở thành một cây định hướng nhận $X$ làm gốc. Một khi việc này đã được thực hiện, đối với một đỉnh $X$ cho trước, giả sử có $k$ cây con của gốc $X$, với $s_1, s_2, \dots, s_k$ đỉnh trong các cây con tương ứng đó. Rõ ràng, $k$ là số lượng cung chạm tới $X$, và $s_1 + s_2 + \dots + s_k = n - 1$. Trong hoàn cảnh này, ta nói rằng *trọng lượng* (*weight*) của $X$ là $\max(s_1, s_2, \dots, s_k)$. Như vậy trong cây

![Cây tự do với mười đỉnh (6)](../../assets/vol1/fig_02_3_4_4_eq6.png)

đỉnh $D$ có trọng lượng $3$ (mỗi cây con xuất phát từ $D$ đều chứa ba trong số chín đỉnh còn lại), và đỉnh $E$ có trọng lượng $\max(7, 2) = 7$. Một đỉnh có trọng lượng nhỏ nhất được gọi là một *trọng tâm* (*centroid*) của cây tự do.

Cho $X$ và $s_1, s_2, \dots, s_k$ như trên, và gọi $Y_1, Y_2, \dots, Y_k$ là gốc của các cây con xuất phát từ $X$. Trọng lượng của $Y_1$ ít nhất phải bằng $n - s_1 = 1 + s_2 + \dots + s_k$, vì khi $Y_1$ được chọn làm gốc giả định thì có $n - s_1$ đỉnh nằm trong cây con của nó đi qua $X$. Nếu có một trọng tâm $Y$ nằm trong cây con $Y_1$, ta có

$$\operatorname{weight}(X) = \max(s_1, s_2, \dots, s_k) \ge \operatorname{weight}(Y) \ge 1 + s_2 + \dots + s_k,$$

và điều này chỉ có thể xảy ra nếu $s_1 > s_2 + \dots + s_k$. Một kết quả tương tự có thể được suy ra nếu ta thay $Y_1$ bằng $Y_j$ trong lập luận này. Vì vậy *nhiều nhất một trong các cây con tại một đỉnh có thể chứa một trọng tâm.*

Đây là một điều kiện mạnh, vì nó hàm ý rằng *có nhiều nhất hai trọng tâm trong một cây tự do, và nếu tồn tại hai trọng tâm thì chúng kề nhau.* (Xem bài tập 9.)

Ngược lại, nếu $s_1 > s_2 + \dots + s_k$, thì *có* một trọng tâm trong cây con $Y_1$, bởi vì

$$\operatorname{weight}(Y_1) \le \max(s_1 - 1,\, 1 + s_2 + \dots + s_k) \le s_1 = \operatorname{weight}(X),$$

<!-- [Vol. 1 | Book Page 388 | PDF Page 404] -->
<a id="page-388"></a>

và trọng lượng của tất cả các nút trong các cây con $Y_2, \dots, Y_k$ ít nhất là $s_1 + 1$. Chúng ta đã chứng minh rằng *đỉnh $X$ là trọng tâm duy nhất của một cây tự do khi và chỉ khi*

$$s_j \le s_1 + \dots + s_k - s_j, \qquad \text{với } 1 \le j \le k. \tag{7}$$

Do đó, số lượng cây tự do có $n$ đỉnh và chỉ có một trọng tâm bằng số lượng cây định hướng có $n$ đỉnh trừ đi số lượng các cây định hướng như vậy nhưng vi phạm điều kiện $(7)$; những cây vi phạm này về bản chất bao gồm một cây định hướng có $s_j$ đỉnh và một cây định hướng khác có $n - s_j \le s_j$ đỉnh. Số lượng cây có một trọng tâm vì thế bằng

$$a_n - a_1 a_{n-1} - a_2 a_{n-2} - \dots - a_{\lfloor n/2 \rfloor} a_{\lceil n/2 \rceil}. \tag{8}$$

Một cây tự do có hai trọng tâm có một số chẵn các đỉnh, và trọng lượng của mỗi trọng tâm là $n/2$ (xem bài tập 10). Vì vậy nếu $n = 2m$, số lượng cây tự do có hai trọng tâm (*bicentroidal free trees*) bằng số cách chọn $2$ phần tử từ $a_m$ phần tử có lặp, cụ thể là

$$\binom{a_m + 1}{2}.$$

Để nhận được tổng số cây tự do, do đó ta cộng thêm $\frac{1}{2}a_{n/2}(a_{n/2} + 1)$ vào $(8)$ khi $n$ chẵn. Dạng của phương trình $(8)$ gợi ý một hàm sinh đơn giản, và quả thực, không mấy khó khăn ta tìm được rằng *hàm sinh cho số lượng các cây tự do khác nhau về mặt cấu trúc là*

$$\begin{aligned}
F(z) &= A(z) - \frac{1}{2}A(z)^2 + \frac{1}{2}A(z^2) \\
&= z + z^2 + z^3 + 2z^4 + 3z^5 + 6z^6 + 11z^7 + 23z^8 \\
&\qquad\qquad\qquad\qquad\qquad\qquad\quad + 47z^9 + 106z^{10} + 235z^{11} + \dots.
\end{aligned} \tag{9}$$

Hệ thức đơn giản này giữa $F(z)$ và $A(z)$ chủ yếu thuộc về C. Jordan, người đã xem xét bài toán này vào năm 1869.

Bây giờ chúng ta hãy chuyển sang câu hỏi đếm *các cây có thứ tự* (*ordered trees*), vốn là mối quan tâm hàng đầu của chúng ta đối với các thuật toán lập trình máy tính. Có năm cây có thứ tự khác nhau về mặt cấu trúc với bốn đỉnh:

![Năm cây có thứ tự với bốn đỉnh (10)](../../assets/vol1/fig_02_3_4_4_eq10.png)

Hai cây đầu tiên là đồng nhất khi xét như các cây định hướng, nên chỉ có một trong hai cây đó xuất hiện trong $(1)$ ở trên.

Trước khi khảo sát số lượng các cấu trúc cây có thứ tự khác nhau, trước hết chúng ta hãy xét trường hợp *cây nhị phân*, vì cấu trúc này gần gũi hơn với cách biểu diễn thực tế trong máy tính và cũng dễ nghiên cứu hơn. Gọi $b_n$ là số lượng cây nhị phân khác nhau có $n$ nút. Từ định nghĩa của cây nhị phân, hiển nhiên $b_0 = 1$, và với $n > 0$ số lượng khả năng chính là số cách đặt một cây nhị phân

<!-- [Vol. 1 | Book Page 389 | PDF Page 405] -->
<a id="page-389"></a>

có $k$ nút vào bên trái của gốc và một cây nhị phân khác có $n - 1 - k$ nút vào bên phải. Do đó

$$b_n = b_0 b_{n-1} + b_1 b_{n-2} + \dots + b_{n-1} b_0, \qquad n \ge 1. \tag{11}$$

Từ hệ thức này, rõ ràng là hàm sinh

$$B(z) = b_0 + b_1 z + b_2 z^2 + \dots$$

thỏa mãn phương trình

$$z B(z)^2 = B(z) - 1. \tag{12}$$

Giải phương trình bậc hai này và sử dụng sự kiện $B(0) = 1$, ta thu được

$$\begin{aligned}
B(z) &= \frac{1}{2z}\left(1 - \sqrt{1 - 4z}\right) = \frac{1}{2z}\left(1 - \sum_{k \ge 0} \binom{\frac{1}{2}}{k} (-4z)^k\right) \\
&= 2 \sum_{n \ge 0} \binom{\frac{1}{2}}{n + 1} (-4z)^n = \sum_{n \ge 0} \binom{-\frac{1}{2}}{n} \frac{(-4z)^n}{n + 1} \\
&= \sum_{n \ge 0} \binom{2n}{n} \frac{z^n}{n + 1} \\
&= 1 + z + 2z^2 + 5z^3 + 14z^4 + 42z^5 + 132z^6 + 429z^7 \\
&\qquad\qquad\qquad\qquad\qquad + 1430z^8 + 4862z^9 + 16796z^{10} + \dots.
\end{aligned} \tag{13}$$

(Xem bài tập 1.2.6–47.) Do đó đáp số cần tìm là

$$b_n = \frac{1}{n + 1}\binom{2n}{n}. \tag{14}$$

Theo công thức Stirling, giá trị này tiệm cận với $4^n / n\sqrt{\pi n} + O(4^n n^{-5/2})$. Một số mở rộng tổng quát quan trọng của công thức $(14)$ xuất hiện trong các bài tập 11 và 32.

Quay trở lại câu hỏi của chúng ta về các cây có thứ tự có $n$ nút, ta có thể thấy rằng đây về bản chất cũng chính là câu hỏi về số lượng cây nhị phân, bởi vì chúng ta có một sự tương ứng tự nhiên giữa các cây nhị phân và các rừng, mà một cây bỏ đi gốc của nó thì chính là một rừng. Do đó *số lượng cây (có thứ tự) có $n$ đỉnh là $b_{n-1}$, tức là số lượng cây nhị phân có $n - 1$ đỉnh.*

Các phép đếm được thực hiện ở trên đều giả định rằng các đỉnh là những điểm không thể phân biệt được. Nếu chúng ta gán nhãn $1$, $2$, $3$, $4$ cho các đỉnh trong $(1)$ và bắt buộc $1$ phải là gốc, bây giờ chúng ta nhận được $16$ cây định hướng khác nhau:

![Mười sáu cây định hướng có nhãn trên {1,2,3,4} với gốc 1 (15)](../../assets/vol1/fig_02_3_4_4_eq15.png)

<!-- [Vol. 1 | Book Page 390 | PDF Page 406] -->
<a id="page-390"></a>

Câu hỏi đếm các cây có nhãn rõ ràng rất khác với câu hỏi đã được giải ở trên. Trong trường hợp này, nó có thể được diễn đạt lại như sau: "Hãy xét việc vẽ ba đường có hướng đi từ mỗi đỉnh trong các đỉnh $2$, $3$, và $4$ tới một đỉnh khác; có ba lựa chọn cho đường xuất phát từ mỗi đỉnh, nên có tổng cộng $3^3 = 27$ khả năng. Có bao nhiêu cách trong số $27$ cách này sẽ tạo ra các cây định hướng nhận $1$ làm gốc?" Câu trả lời, như chúng ta đã thấy, là $16$. Một cách phát biểu lại tương tự cho cùng bài toán đó, lần này cho trường hợp $n$ đỉnh, là như sau: "Cho $f(x)$ là một hàm nhận giá trị nguyên sao cho $f(1) = 1$ và $1 \le f(x) \le n$ với mọi số nguyên $1 \le x \le n$. Ta gọi $f$ là một *ánh xạ cây* (*tree mapping*) nếu $f^{[n]}(x)$, tức là $f(f(\dots(f(x))\dots))$ được lặp $n$ lần, bằng $1$, với mọi $x$. Có bao nhiêu ánh xạ cây?" Bài toán này xuất hiện, chẳng hạn, trong mối liên hệ với việc sinh số ngẫu nhiên. Chúng ta sẽ thấy một kết quả khá bất ngờ là trung bình cứ trong $n$ hàm $f$ như vậy thì có đúng một hàm là ánh xạ cây.

Lời giải cho bài toán đếm này có thể dễ dàng được suy ra bằng cách sử dụng các công thức tổng quát để đếm số cây con của đồ thị vốn đã được phát triển trong các tiểu mục trước (xem bài tập 12). Nhưng có một cách giàu thông tin hơn nhiều để giải bài toán này, một cách mang lại cho chúng ta một phương thức mới và gọn nhẹ để biểu diễn cấu trúc cây định hướng.

Giả sử rằng chúng ta được cho một cây định hướng có các đỉnh $\{1, 2, \dots, n\}$ và có $n - 1$ cung, trong đó các cung đi từ $j$ đến $f(j)$ với mọi $j$ ngoại trừ gốc. Có ít nhất một đỉnh tận cùng (lá); gọi $V_1$ là số nhỏ nhất của một lá. Nếu $n > 1$, hãy viết ra $f(V_1)$ và xóa cả $V_1$ lẫn cung $V_1 \rightarrow f(V_1)$ khỏi cây; sau đó gọi $V_2$ là số nhỏ nhất có đỉnh là đỉnh tận cùng trong cây thu được. Nếu $n > 2$, hãy viết ra $f(V_2)$ và xóa cả $V_2$ lẫn cung $V_2 \rightarrow f(V_2)$ khỏi cây; và tiếp tục làm theo cách này cho đến khi tất cả các đỉnh đều đã bị xóa ngoại trừ gốc. Dãy gồm $n - 1$ số thu được,

$$f(V_1),\, f(V_2),\, \dots,\, f(V_{n-1}), \qquad 1 \le f(V_j) \le n, \tag{16}$$

được gọi là *biểu diễn chính tắc* (*canonical representation*) của cây định hướng ban đầu.

Ví dụ, cây định hướng

![Cây định hướng với 10 đỉnh (17)](../../assets/vol1/fig_02_3_4_4_eq17.png)

với $10$ đỉnh có biểu diễn chính tắc là $1, 3, 10, 5, 10, 1, 3, 5, 3$.

Điểm quan trọng ở đây là chúng ta có thể đảo ngược quá trình này và đi từ bất kỳ dãy $n - 1$ số $(16)$ nào quay trở lại cây định hướng đã sinh ra nó. Thật vậy, nếu ta có một dãy $x_1, x_2, \dots, x_{n-1}$ bất kỳ gồm các số từ $1$ đến $n$, hãy gọi $V_1$ là số nhỏ nhất không xuất hiện trong dãy $x_1, \dots, x_{n-1}$; sau đó gọi $V_2$ là số nhỏ nhất $\ne V_1$ không xuất hiện trong dãy $x_2, \dots, x_{n-1}$; và cứ tiếp tục như vậy. Sau khi thu được một hoán vị $V_1 V_2 \dots V_n$ của các số nguyên $\{1, 2, \dots, n\}$ theo cách này, hãy vẽ các cung từ đỉnh $V_j$ đến đỉnh $x_j$, với $1 \le j < n$. Cách làm này dựng nên một đồ thị có hướng không có chu trình định hướng, và theo

<!-- [Vol. 1 | Book Page 391 | PDF Page 407] -->
<a id="page-391"></a>

bài tập 2.3.4.2–7 thì nó là một cây định hướng. Rõ ràng, dãy $x_1, x_2, \dots, x_{n-1}$ trùng với dãy $(16)$ của cây định hướng này.

Vì quá trình này có thể đảo ngược được, chúng ta đã thu được một tương ứng một-một giữa các bộ $(n - 1)$ số thuộc $\{1, 2, \dots, n\}$ và các cây định hướng trên các đỉnh này. *Do đó có $n^{n-1}$ cây định hướng phân biệt có $n$ đỉnh có nhãn.* Nếu chúng ta chỉ định trước một đỉnh phải là gốc, rõ ràng không có sự khác biệt nào giữa đỉnh này với đỉnh khác, nên có $n^{n-2}$ cây định hướng phân biệt trên $\{1, 2, \dots, n\}$ có một gốc cho trước. Điều này giải thích cho con số $16 = 4^{4-2}$ cây trong $(15)$. Từ thông tin này, thật dễ dàng xác định được số lượng *cây tự do* có các đỉnh được gán nhãn (xem bài tập 22). Số lượng *cây có thứ tự* có các đỉnh được gán nhãn cũng dễ dàng xác định được, một khi ta đã biết câu trả lời cho bài toán đó khi không có nhãn (xem bài tập 23). Như vậy về cơ bản chúng ta đã giải quyết xong các bài toán đếm ba lớp cây cơ bản, với cả các đỉnh có nhãn lẫn không nhãn.

Thật thú vị khi xem điều gì sẽ xảy ra nếu chúng ta áp dụng phương pháp hàm sinh quen thuộc vào bài toán đếm các cây định hướng có nhãn. Vì mục đích này, có lẽ chúng ta sẽ thấy dễ nhất nếu xét đại lượng $r(n, q)$, số lượng đồ thị có hướng có nhãn gồm $n$ đỉnh, không có chu trình định hướng, và có một cung xuất phát từ mỗi đỉnh trong số $q$ đỉnh được chỉ định. Số lượng cây định hướng có nhãn với một gốc được chỉ định do đó là $r(n, n - 1)$. Theo ký hiệu này, bằng các lập luận đếm đơn giản ta thấy rằng, với mọi số nguyên cố định $m$,

$$\begin{aligned}
r(n, q) &= \sum_k \binom{q}{k} r(m + k, k) r(n - m - k, q - k), && \text{nếu } 0 \le m \le n - q, \tag{18} \\[4pt]
r(n, q) &= \sum_k \binom{q}{k} r(n - 1, q - k), && \text{nếu } q = n - 1. \tag{19}
\end{aligned}$$

Hệ thức đầu tiên trong các hệ thức này thu được nếu chúng ta phân hoạch các đỉnh không được chỉ định thành hai nhóm $A$ và $B$, với $m$ đỉnh trong $A$ và $n - q - m$ đỉnh trong $B$; khi đó $q$ đỉnh được chỉ định sẽ được phân hoạch thành $k$ đỉnh bắt đầu các đường đi dẫn vào $A$, và $q - k$ đỉnh bắt đầu các đường đi dẫn vào $B$. Hệ thức $(19)$ thu được bằng cách xét các cây định hướng trong đó gốc có bậc $k$.

Dạng của các hệ thức này chỉ ra rằng chúng ta có thể làm việc hiệu quả với hàm sinh

$$G_m(z) = r(m, 0) + r(m + 1, 1)z + \frac{r(m + 2, 2)z^2}{2!} + \dots = \sum_k \frac{r(k + m, k)z^k}{k!}.$$

Theo các ký hiệu này, phương trình $(18)$ nói rằng $G_{n-q}(z) = G_m(z) G_{n-q-m}(z)$, và do đó bằng quy nạp theo $m$, ta tìm được $G_m(z) = G_1(z)^m$. Bây giờ từ phương trình $(19)$, ta thu được

$$\begin{aligned}
G_1(z) &= \sum_{n \ge 1} \frac{r(n, n - 1)z^{n-1}}{(n - 1)!} = \sum_{k \ge 0} \sum_{n \ge 1} \frac{r(n - 1, n - 1 - k)z^{n-1}}{k!\,(n - 1 - k)!} \\
&= \sum_{k \ge 0} \frac{z^k}{k!} G_k(z) = \sum_{k \ge 0} \frac{\bigl(z G_1(z)\bigr)^k}{k!} = e^{z G_1(z)}.
\end{aligned}$$

<!-- [Vol. 1 | Book Page 392 | PDF Page 408] -->
<a id="page-392"></a>

Nói cách khác, đặt $G_1(z) = w$, lời giải cho bài toán của chúng ta xuất phát từ các hệ số của nghiệm phương trình siêu việt

$$w = e^{zw}. \tag{20}$$

Phương trình này có thể được giải bằng cách sử dụng công thức ngược Lagrange: $z = \zeta / f(\zeta)$ suy ra rằng

$$\zeta = \sum_{n \ge 1} \frac{z^n}{n!} g_n^{(n-1)}(0), \tag{21}$$

trong đó $g_n(\zeta) = f(\zeta)^n$, khi $f$ giải tích trong lân cận của gốc tọa độ, và $f(0) \ne 0$ (xem bài tập 4.7–16). Trong trường hợp này, ta có thể đặt $\zeta = zw$, $f(\zeta) = e^\zeta$, và suy ra nghiệm

$$w = \sum_{n \ge 0} \frac{(n + 1)^{n-1}}{n!} z^n, \tag{22}$$

phù hợp với kết quả đã thu được ở trên.

G. N. Raney đã chỉ ra rằng chúng ta có thể mở rộng phương pháp này theo một hướng quan trọng để thu được một chuỗi lũy thừa tường minh cho nghiệm của phương trình tổng quát hơn rất nhiều sau đây:

$$w = y_1 e^{z_1 w} + y_2 e^{z_2 w} + \dots + y_s e^{z_s w},$$

giải tìm $w$ dưới dạng một chuỗi lũy thừa theo $y_1, \dots, y_s$ và $z_1, \dots, z_s$. Để thực hiện sự tổng quát hóa này, chúng ta hãy xét các vectơ số nguyên $s$-chiều

$$\mathbf{n} = (n_1, n_2, \dots, n_s),$$

và để thuận tiện, hãy viết

$$\Sigma\mathbf{n} = n_1 + n_2 + \dots + n_s.$$

Giả sử rằng chúng ta có $s$ màu $C_1, C_2, \dots, C_s$, và xét các đồ thị có hướng trong đó mỗi đỉnh được gán một màu; chẳng hạn,

![Đồ thị có hướng được tô màu (23)](../../assets/vol1/fig_02_3_4_4_eq23.png)

Gọi $r(\mathbf{n}, \mathbf{q})$ là số cách vẽ các cung và gán màu cho các đỉnh $\{1, 2, \dots, n\}$, sao cho
- i) với $1 \le i \le s$, có đúng $n_i$ đỉnh có màu $C_i$ (do đó $n = \Sigma\mathbf{n}$);
- ii) có $q$ cung, mỗi cung xuất phát từ một trong các đỉnh $\{1, 2, \dots, q\}$;
- iii) với $1 \le i \le s$, có đúng $q_i$ cung đi tới các đỉnh có màu $C_i$ (do đó $q = \Sigma\mathbf{q}$);
- iv) không có chu trình định hướng nào (do đó $q < n$, trừ phi $q = n = 0$).

Chúng ta hãy gọi đây là một *cấu hình-$(\mathbf{n}, \mathbf{q})$* (*$(\mathbf{n}, \mathbf{q})$-construction*).

<!-- [Vol. 1 | Book Page 393 | PDF Page 409] -->
<a id="page-393"></a>

Ví dụ, nếu $C_1 = \text{đỏ}$, $C_2 = \text{vàng}$, và $C_3 = \text{xanh}$, thì $(23)$ biểu diễn một cấu hình-$\bigl((3, 2, 2), (1, 2, 2)\bigr)$. Khi chỉ có một màu duy nhất, ta quay về bài toán cây định hướng mà chúng ta đã giải. Ý tưởng của Raney là tổng quát hóa phép dựng một chiều sang $s$ chiều.

Cho $\mathbf{n}$ và $\mathbf{q}$ là các vectơ $s$-thành phần cố định gồm các số nguyên không âm, và đặt $n = \Sigma\mathbf{n}$, $q = \Sigma\mathbf{q}$. Với mỗi cấu hình-$(\mathbf{n}, \mathbf{q})$ và mỗi số $k$, $1 \le k \le n$, chúng ta sẽ định nghĩa một *biểu diễn chính tắc* bao gồm bốn thành phần:
- a) một số $t$, với $q < t \le n$;
- b) một dãy gồm $n$ màu, với $n_i$ màu $C_i$;
- c) một dãy gồm $q$ màu, với $q_i$ màu $C_i$;
- d) với $1 \le i \le s$, một dãy gồm $q_i$ phần tử thuộc tập hợp $\{1, 2, \dots, n_i\}$.

Biểu diễn chính tắc được định nghĩa như sau: Trước hết liệt kê các đỉnh $\{1, 2, \dots, q\}$ theo thứ tự $V_1, V_2, \dots, V_q$ của biểu diễn chính tắc cho cây định hướng (như đã trình bày ở trên), rồi viết bên dưới đỉnh $V_j$ con số $f(V_j)$ của đỉnh nằm ở đầu cuối của cung xuất phát từ $V_j$. Đặt $t = f(V_q)$; và gọi dãy màu (c) là các màu tương ứng của các đỉnh $f(V_1), \dots, f(V_q)$. Gọi dãy màu (b) là các màu tương ứng của các đỉnh $k, k + 1, \dots, n, 1, \dots, k - 1$. Cuối cùng, gọi dãy thứ $i$ trong (d) là $x_{i1}, x_{i2}, \dots, x_{iq_i}$, trong đó $x_{ij} = m$ nếu phần tử có màu $C_i$ thứ $j$ của dãy $f(V_1), \dots, f(V_q)$ trùng với phần tử có màu $C_i$ thứ $m$ của dãy $k, k + 1, \dots, n, 1, \dots, k - 1$.

Ví dụ, xét cấu hình $(23)$ và đặt $k = 3$. Ta bắt đầu bằng cách liệt kê $V_1, \dots, V_5$ và $f(V_1), \dots, f(V_5)$ bên dưới chúng như sau:

$$\begin{matrix}
1 & 2 & 4 & 5 & 3 \\
7 & 6 & 3 & 3 & 6
\end{matrix}$$

Do đó $t = 6$, và dãy (c) biểu diễn các màu tương ứng của $7, 6, 3, 3, 6$, cụ thể là đỏ, vàng, xanh, xanh, vàng. Dãy (b) biểu diễn các màu tương ứng của $3, 4, 5, 6, 7, 1, 2$, cụ thể là xanh, vàng, đỏ, vàng, đỏ, xanh, đỏ. Cuối cùng, để nhận được các dãy trong (d), ta tiến hành như sau:

| *màu* | *các phần tử có màu này trong $3, 4, 5, 6, 7, 1, 2$* | *các phần tử có màu này trong $7, 6, 3, 3, 6$* | *mã hóa cột 3 theo cột 2* |
| :--- | :---: | :---: | :---: |
| đỏ | $5, 7, 2$ | $7$ | $2$ |
| vàng | $4, 6$ | $6, 6$ | $2, 2$ |
| xanh | $3, 1$ | $3, 3$ | $1, 1$ |

Do đó các dãy (d) là $2$; $2, 2$; và $1, 1$.

Từ biểu diễn chính tắc, ta có thể khôi phục lại cả cấu hình-$(\mathbf{n}, \mathbf{q})$ ban đầu lẫn con số $k$ như sau: Từ (a) và (c) ta biết màu của đỉnh $t$. Phần tử cuối cùng của dãy (d) ứng với màu này cho ta biết, khi kết hợp với (b), vị trí của $t$ trong dãy $k, \dots, n, 1, \dots, k - 1$; do đó ta biết được $k$ và màu của tất cả các đỉnh. Tiếp theo, các dãy con trong (d) cùng với (b) và (c) xác định $f(V_1), f(V_2), \dots, f(V_q)$, và cuối cùng đồ thị có hướng được tái tạo lại bằng cách xác định vị trí của $V_1, \dots, V_q$ giống hệt như chúng ta đã làm đối với cây định hướng.

<!-- [Vol. 1 | Book Page 394 | PDF Page 410] -->
<a id="page-394"></a>

Tính khả nghịch của biểu diễn chính tắc này cho phép chúng ta đếm số lượng cấu hình-$(\mathbf{n}, \mathbf{q})$ khả dĩ, vì có $n - q$ lựa chọn cho (a), và hệ số đa thức

$$\binom{n}{n_1, \dots, n_s}$$

lựa chọn cho (b), và

$$\binom{q}{q_1, \dots, q_s}$$

lựa chọn cho (c), cùng với $n_1^{q_1} n_2^{q_2} \dots n_s^{q_s}$ lựa chọn cho (d). Chia cho $n$ lựa chọn của $k$, ta có kết quả tổng quát

$$r(\mathbf{n}, \mathbf{q}) = \frac{n - q}{n} \frac{n!}{n_1! \dots n_s!} \frac{q!}{q_1! \dots q_s!} n_1^{q_1} n_2^{q_2} \dots n_s^{q_s}. \tag{24}$$

Hơn nữa, chúng ta có thể suy ra các công thức tương tự với các phương trình $(18)$ và $(19)$:

$$r(\mathbf{n}, \mathbf{q}) = \sum_{\substack{\mathbf{k}, \mathbf{t} \\ \Sigma(\mathbf{t} - \mathbf{k}) = m}} \binom{\Sigma\mathbf{q}}{\Sigma\mathbf{k}} r(\mathbf{t}, \mathbf{k}) r(\mathbf{n} - \mathbf{t}, \mathbf{q} - \mathbf{k}) \qquad \text{nếu } 0 \le m \le \Sigma(\mathbf{n} - \mathbf{q}), \tag{25}$$

với quy ước rằng $r(\mathbf{0}, \mathbf{0}) = 1$, và $r(\mathbf{n}, \mathbf{q}) = 0$ nếu bất kỳ $n_i$ hoặc $q_i$ nào âm hoặc nếu $q > n$;

$$r(\mathbf{n}, \mathbf{q}) = \sum_{i=1}^s \sum_k \binom{\Sigma\mathbf{q}}{k} r(\mathbf{n} - \mathbf{e}_i, \mathbf{q} - k\mathbf{e}_i) \qquad \text{nếu } \Sigma\mathbf{n} = 1 + \Sigma\mathbf{q}, \tag{26}$$

trong đó $\mathbf{e}_i$ là vectơ có số $1$ ở vị trí $i$ và các số $0$ ở mọi vị trí khác. Hệ thức $(25)$ dựa trên việc tách các đỉnh $\{q + 1, \dots, n\}$ thành hai phần có lần lượt $m$ và $n - q - m$ phần tử; hệ thức thứ hai được suy ra bằng cách loại bỏ gốc duy nhất và xét cấu trúc còn lại. Bây giờ chúng ta thu được kết quả sau đây:

**Định lý R** (George N. Raney, *Canadian J. Math.* **16** (1964), 755–762). *Cho*

$$w = \sum_{\substack{\mathbf{n}, \mathbf{q} \\ \Sigma(\mathbf{n} - \mathbf{q}) = 1}} \frac{r(\mathbf{n}, \mathbf{q})}{(\Sigma\mathbf{q})!} y_1^{n_1} \dots y_s^{n_s} z_1^{q_1} \dots z_s^{q_s}, \tag{27}$$

*trong đó $r(\mathbf{n}, \mathbf{q})$ được định nghĩa bởi $(24)$, và trong đó $\mathbf{n}, \mathbf{q}$ là các vectơ nguyên $s$-chiều. Khi đó $w$ thỏa mãn đồng nhất thức*

$$w = y_1 e^{z_1 w} + y_2 e^{z_2 w} + \dots + y_s e^{z_s w}. \tag{28}$$

*Chứng minh.* Theo $(25)$ và bằng quy nạp theo $m$, ta thấy rằng

$$w^m = \sum_{\substack{\mathbf{n}, \mathbf{q} \\ \Sigma(\mathbf{n} - \mathbf{q}) = m}} \frac{r(\mathbf{n}, \mathbf{q})}{(\Sigma\mathbf{q})!} y_1^{n_1} \dots y_s^{n_s} z_1^{q_1} \dots z_s^{q_s}. \tag{29}$$

<!-- [Vol. 1 | Book Page 395 | PDF Page 411] -->
<a id="page-395"></a>

Bây giờ theo $(26)$,

$$\begin{aligned}
w &= \sum_{i=1}^s \sum_k \sum_{\substack{\mathbf{n}, \mathbf{q} \\ \Sigma(\mathbf{n} - \mathbf{q}) = 1}} \frac{r(\mathbf{n} - \mathbf{e}_i, \mathbf{q} - k\mathbf{e}_i)}{k!\,(\Sigma\mathbf{q} - k)!} y_1^{n_1} \dots y_s^{n_s} z_1^{q_1} \dots z_s^{q_s} \\
&= \sum_{i=1}^s \sum_k \frac{1}{k!} y_i z_i^k \sum_{\substack{\mathbf{n}, \mathbf{q} \\ \Sigma(\mathbf{n} - \mathbf{q}) = k}} \frac{r(\mathbf{n}, \mathbf{q})}{(\Sigma\mathbf{q})!} y_1^{n_1} \dots y_s^{n_s} z_1^{q_1} \dots z_s^{q_s} \\
&= \sum_{i=1}^s \sum_k \frac{1}{k!} y_i z_i^k w^k. \quad \blacksquare
\end{aligned}$$

Trường hợp đặc biệt khi $s = 1$ và $z_1 = 1$ trong $(27)$ và $(28)$ có tầm quan trọng đặc biệt trong các ứng dụng, nên nó đã được biết đến với tên gọi "hàm cây" (*tree function*)

$$T(y) = \sum_{n \ge 1} \frac{n^{n-1}}{n!} y^n = y e^{T(y)}. \tag{30}$$

Xem Corless, Gonnet, Hare, Jeffrey, và Knuth, *Advances in Computational Math.* **5** (1996), 329–359, để biết phần thảo luận về một số tính chất đáng chú ý của hàm này.

Một bài khảo sát các công thức đếm cây, dựa trên những phép biến đổi hàm sinh khéo léo, đã được đưa ra bởi I. J. Good [*Proc. Cambridge Philos. Soc.* **61** (1965), 499–517; **64** (1968), 489]. Gần đây hơn, một *lý thuyết loài* (*theory of species*) trong toán học được phát triển bởi André Joyal [*Advances in Math.* **42** (1981), 1–82] đã dẫn đến một quan điểm bậc cao trong đó các phép toán đại số trên các hàm sinh tương ứng trực tiếp với các tính chất tổ hợp của các cấu trúc. Cuốn sách *Combinatorial Species and Tree-like Structures* của F. Bergeron, G. Labelle, và P. Leroux (Cambridge Univ. Press, 1997), trình bày vô số ví dụ về lý thuyết đẹp đẽ và giàu tính khai sáng này, tổng quát hóa nhiều công thức đã được thiết lập ở trên.

#### BÀI TẬP

**1.** $[M20]$ (G. Pólya.) Chứng minh rằng

$$A(z) = z \cdot \exp\left(A(z) + \frac{1}{2}A(z^2) + \frac{1}{3}A(z^3) + \dots\right).$$

[*Gợi ý:* Lấy lôgarit của $(3)$.]

**2.** $[HM24]$ (R. Otter.) Chứng minh rằng các số $a_n$ thỏa mãn điều kiện sau đây:

$$n a_{n+1} = a_1 s_{n1} + 2 a_2 s_{n2} + \dots + n a_n s_{nn},$$

trong đó

$$s_{nk} = \sum_{1 \le j \le n/k} a_{n+1-jk}.$$

(Các công thức này rất hữu ích cho việc tính toán các $a_n$, vì $s_{nk} = s_{(n-k)k} + a_{n+1-k}$.)

<!-- [Vol. 1 | Book Page 396 | PDF Page 412] -->
<a id="page-396"></a>

**3.** $[M40]$ Viết một chương trình máy tính xác định số lượng cây tự do (không nhãn) và cây định hướng có $n$ đỉnh, với $n \le 100$. (Sử dụng kết quả của bài tập 2.) Hãy khám phá các tính chất số học của những con số này; có thể nói điều gì về các ước nguyên tố của chúng, hoặc số dư của chúng theo modulo $p$ hay không?

**► 4.** $[HM39]$ (G. Pólya, 1937.) Sử dụng lý thuyết hàm biến phức, hãy xác định giá trị tiệm cận của số lượng cây định hướng như sau:
- **a)** Chứng minh rằng tồn tại một số thực $\alpha$ nằm giữa $0$ và $1$ sao cho $A(z)$ có bán kính hội tụ $\alpha$ và $A(z)$ hội tụ tuyệt đối với mọi số phức $z$ thỏa mãn $|z| \le \alpha$, đạt giá trị lớn nhất $A(\alpha) = a < \infty$. [*Gợi ý:* Khi một chuỗi lũy thừa có các hệ số không âm, nó hoặc là hàm nguyên hoặc có một điểm kỳ dị thực dương; và hãy chứng minh rằng $A(z)/z$ bị chặn khi $z \to \alpha-$, bằng cách sử dụng đồng nhất thức trong bài tập 1.]
- **b)** Đặt

$$F(z, w) = \exp\left(zw + \frac{1}{2}A(z^2) + \frac{1}{3}A(z^3) + \dots\right) - w.$$

  Chứng minh rằng trong một lân cận của $(z, w) = (\alpha, a/\alpha)$, $F(z, w)$ giải tích theo từng biến riêng biệt.
- **c)** Chứng minh rằng tại điểm $(z, w) = (\alpha, a/\alpha)$, ta có $\partial F / \partial w = 0$; từ đó suy ra $a = 1$.
- **d)** Tại điểm $(z, w) = (\alpha, 1/\alpha)$, hãy chứng minh rằng

$$\frac{\partial F}{\partial z} = \beta = \alpha^{-2} + \sum_{k \ge 2} \alpha^{k-2} A'(\alpha^k), \quad \text{và} \quad \frac{\partial^2 F}{\partial w^2} = \alpha.$$

- **e)** Khi $|z| = \alpha$ và $z \ne \alpha$, hãy chứng minh rằng $\partial F / \partial w \ne 0$; từ đó suy ra $A(z)$ chỉ có duy nhất một điểm kỳ dị trên $|z| = \alpha$.
- **f)** Chứng minh rằng có một miền lớn hơn $|z| < \alpha$ mà trong đó

$$\frac{1}{z}A(z) = \frac{1}{\alpha} - \sqrt{2\beta(1 - z/\alpha)} + (1 - z/\alpha)R(z),$$

  trong đó $R(z)$ là một hàm giải tích của $\sqrt{z - \alpha}$.
- **g)** Chứng minh rằng hệ quả là

$$a_n = \frac{1}{\alpha^{n-1} n}\sqrt{\beta / 2\pi n} + O(n^{-5/2}\alpha^{-n}).$$

  (*Lưu ý:* $1/\alpha \approx 2.955765285652$, và $\alpha\sqrt{\beta / 2\pi} \approx 0.439924012571$.)

**► 5.** $[M25]$ (A. Cayley.) Gọi $c_n$ là số lượng cây định hướng (không nhãn) có $n$ lá (tức là các đỉnh có bậc vào bằng không) và có ít nhất hai cây con tại mọi đỉnh khác. Như vậy $c_3 = 2$, nhờ có hai cây

![Hai cây định hướng cho c_3 = 2](../../assets/vol1/fig_02_3_4_4_ex5.png)

Hãy tìm một công thức tương tự như $(3)$ cho hàm sinh

$$C(z) = \sum_n c_n z^n.$$

**6.** $[M25]$ Gọi một "cây nhị phân định hướng" (*oriented binary tree*) là một cây định hướng trong đó mỗi đỉnh có bậc vào nhỏ hơn hoặc bằng hai. Hãy tìm một hệ thức tương đối đơn giản xác định hàm sinh $G(z)$ cho số lượng cây nhị phân định hướng phân biệt có $n$ đỉnh, và tìm một vài giá trị đầu tiên.

<!-- [Vol. 1 | Book Page 397 | PDF Page 413] -->
<a id="page-397"></a>

**7.** $[HM40]$ Tìm các giá trị tiệm cận cho các con số ở bài tập 6. (Xem bài tập 4.)

**8.** $[20]$ Theo công thức $(9)$, có sáu cây tự do có sáu đỉnh. Hãy vẽ chúng, và chỉ rõ các trọng tâm của chúng.

**9.** $[M20]$ Từ sự kiện là có nhiều nhất một cây con của một đỉnh trong một cây tự do có thể chứa một trọng tâm, hãy chứng minh rằng có nhiều nhất hai trọng tâm trong một cây tự do; hơn nữa nếu có hai trọng tâm thì chúng phải kề nhau.

**► 10.** $[M22]$ Chứng minh rằng một cây tự do có $n$ đỉnh và hai trọng tâm bao gồm hai cây tự do có $n/2$ đỉnh, được nối với nhau bởi một cạnh. Ngược lại, nếu hai cây tự do có $m$ đỉnh được nối với nhau bởi một cạnh, ta thu được một cây tự do có $2m$ đỉnh và hai trọng tâm.

**► 11.** $[M28]$ Bài học đã thiết lập số lượng cây nhị phân khác nhau có $n$ nút $(14)$. Hãy tổng quát hóa kết quả này để tìm số lượng cây $t$-phân (*$t$-ary trees*) khác nhau có $n$ nút. (Xem bài tập 2.3.1–35; một cây $t$-phân hoặc là rỗng hoặc bao gồm một gốc và $t$ cây $t$-phân rời nhau.) *Gợi ý:* Sử dụng công thức $(21)$ của Mục 1.2.9.

**12.** $[M20]$ Tìm số lượng cây định hướng có nhãn có $n$ đỉnh bằng cách sử dụng định thức và kết quả của bài tập 2.3.4.2–19. (Xem thêm bài tập 1.2.3–36.)

**13.** $[15]$ Cây định hướng nào trên các đỉnh $\{1, 2, \dots, 10\}$ có biểu diễn chính tắc là $3, 1, 4, 1, 5, 9, 2, 6, 5$?

**14.** $[10]$ Đúng hay sai: Phần tử cuối cùng, $f(V_{n-1})$, trong biểu diễn chính tắc của một cây định hướng luôn là gốc của cây đó.

**15.** $[21]$ Thảo luận các mối liên hệ tồn tại (nếu có) giữa thuật toán sắp xếp tôpô ở Mục 2.2.3 và biểu diễn chính tắc của một cây định hướng.

**16.** $[25]$ Thiết kế một thuật toán (càng hiệu quả càng tốt) chuyển đổi từ biểu diễn chính tắc của một cây định hướng sang cách biểu diễn máy tính thông thường sử dụng các liên kết `PARENT`.

**► 17.** $[M26]$ Cho $f(x)$ là một hàm nhận giá trị nguyên, trong đó $1 \le f(x) \le m$ với mọi số nguyên $1 \le x \le m$. Định nghĩa $x \equiv y$ nếu $f^{[r]}(x) = f^{[s]}(y)$ với $r, s \ge 0$ nào đó, trong đó $f^{[0]}(x) = x$ và $f^{[r+1]}(x) = f(f^{[r]}(x))$. Bằng cách sử dụng các phương pháp đếm giống như trong tiểu mục này, hãy chứng minh rằng số lượng các hàm sao cho $x \equiv y$ với mọi $x$ và $y$ là $m^{m-1} Q(m)$, trong đó $Q(m)$ là hàm được định nghĩa trong Mục 1.2.11.3.

**18.** $[24]$ Chứng minh rằng phương pháp sau đây là một cách khác để xác lập một tương ứng một-một giữa các bộ $(n - 1)$ số từ $1$ đến $n$ và các cây định hướng có $n$ đỉnh có nhãn: Gọi các lá của cây là $V_1, \dots, V_k$ theo thứ tự tăng dần. Gọi $(V_1, V_{k+1}, V_{k+2}, \dots, V_q)$ là đường đi từ $V_1$ đến gốc, và viết ra các đỉnh $V_q, \dots, V_{k+2}, V_{k+1}$. Sau đó gọi $(V_2, V_{q+1}, V_{q+2}, \dots, V_r)$ là đường đi định hướng ngắn nhất xuất phát từ $V_2$ sao cho $V_r$ đã được viết ra trước đó, và viết ra $V_r, \dots, V_{q+2}, V_{q+1}$. Tiếp theo gọi $(V_3, V_{r+1}, \dots, V_s)$ là đường đi định hướng ngắn nhất xuất phát từ $V_3$ sao cho $V_s$ đã được viết ra trước đó, và viết $V_s, \dots, V_{r+1}$; và cứ tiếp tục như vậy. Ví dụ, cây $(17)$ sẽ được mã hóa thành $3, 1, 3, 3, 5, 10, 5, 10, 1$. Hãy chứng minh rằng quá trình này có thể đảo ngược được, và cụ thể, hãy vẽ cây định hướng có các đỉnh $\{1, 2, \dots, 10\}$ và biểu diễn $3, 1, 4, 1, 5, 9, 2, 6, 5$.

**19.** $[M24]$ Có bao nhiêu cây định hướng, có nhãn khác nhau có $n$ đỉnh, trong đó có $k$ đỉnh là lá (có bậc vào bằng không)?

**20.** $[M24]$ (J. Riordan.) Có bao nhiêu cây định hướng, có nhãn khác nhau có $n$ đỉnh, trong đó có $k_0$ đỉnh có bậc vào $0$, $k_1$ đỉnh có bậc vào $1$, $k_2$ đỉnh có bậc vào $2$, $\dots$? (Lưu ý rằng nhất thiết phải có $k_0 + k_1 + k_2 + \dots = n$, và $k_1 + 2k_2 + 3k_3 + \dots = n - 1$.)

<!-- [Vol. 1 | Book Page 398 | PDF Page 414] -->
<a id="page-398"></a>

**► 21.** $[M21]$ Đếm số lượng cây định hướng có nhãn trong đó mỗi đỉnh có bậc vào bằng không hoặc bằng hai. (Xem bài tập 20 và bài tập 2.3–20.)

**22.** $[M20]$ Có thể có bao nhiêu cây tự do *có nhãn* với $n$ đỉnh? (Nói cách khác, nếu ta được cho $n$ đỉnh, có $2^{\binom{n}{2}}$ đồ thị khả dĩ có các đỉnh này, tùy thuộc vào việc chọn những cạnh nào trong số $\binom{n}{2}$ cạnh khả dĩ để đưa vào đồ thị; có bao nhiêu đồ thị trong số đó là cây tự do?)

**23.** $[M21]$ Có thể có bao nhiêu cây có thứ tự với $n$ đỉnh có nhãn? (Hãy đưa ra một công thức đơn giản có sử dụng giai thừa.)

**24.** $[M16]$ Tất cả các cây định hướng có nhãn với các đỉnh $1$, $2$, $3$, $4$ và có gốc $1$ đều đã được chỉ ra trong $(15)$. Sẽ có bao nhiêu cây nếu chúng ta liệt kê tất cả các cây *có thứ tự* có nhãn với các đỉnh này và gốc này?

**25.** $[M20]$ Giá trị của đại lượng $r(n, q)$ xuất hiện trong các phương trình $(18)$ và $(19)$ là bao nhiêu? (Hãy đưa ra một công thức tường minh; bài học chỉ mới đề cập rằng $r(n, n - 1) = n^{n-1}$.)

**26.** $[20]$ Theo ký hiệu ở cuối tiểu mục này, hãy vẽ cấu hình-$\bigl((3, 2, 4), (1, 4, 2)\bigr)$, tương tự như $(23)$, và tìm số $k$ tương ứng với biểu diễn chính tắc có $t = 8$, các dãy màu "đỏ, vàng, xanh, đỏ, vàng, xanh, đỏ, xanh, xanh" và "đỏ, vàng, xanh, vàng, vàng, xanh, vàng", cùng các dãy chỉ số $3$; $1, 2, 2, 1$; $2, 4$.

**► 27.** $[M28]$ Cho $U_1, U_2, \dots, U_p, \dots, U_q$; $V_1, V_2, \dots, V_r$ là các đỉnh của một đồ thị có hướng, trong đó $1 \le p \le q$. Cho $f$ là một hàm bất kỳ từ tập hợp $\{p + 1, \dots, q\}$ vào tập hợp $\{1, 2, \dots, r\}$, và giả sử đồ thị có hướng chứa đúng $q - p$ cung, đi từ $U_k$ đến $V_{f(k)}$ với $p < k \le q$. Hãy chứng minh rằng số cách thêm vào $r$ cung bổ sung, mỗi cung đi từ một trong các đỉnh $V$ tới một trong các đỉnh $U$, sao cho đồ thị có hướng thu được không chứa chu trình định hướng nào, là $q^{r-1} p$. Hãy chứng minh điều này bằng cách tổng quát hóa phương pháp biểu diễn chính tắc; tức là, thiết lập một tương ứng một-một giữa tất cả các cách thêm $r$ cung như vậy và tập hợp tất cả các dãy số nguyên $a_1, a_2, \dots, a_r$, trong đó $1 \le a_k \le q$ với $1 \le k < r$, và $1 \le a_r \le p$.

**28.** $[M22]$ (*Cây hai phía — Bipartite trees.*) Sử dụng kết quả của bài tập 27 để đếm số lượng cây tự do có nhãn trên các đỉnh $U_1, \dots, U_m$, $V_1, \dots, V_n$, sao cho mỗi cạnh nối $U_j$ với $V_k$ với $j$ và $k$ nào đó.

**29.** $[HM26]$ Chứng minh rằng nếu $E_k(r, t) = r(r + kt)^{k-1}/k!$, và nếu $z x^t = \ln x$, thì

$$x^r = \sum_{k \ge 0} E_k(r, t) z^k$$

với $t$ cố định và với $|z|$ cùng $|x - 1|$ đủ nhỏ. [Sử dụng sự kiện $G_m(z) = G_1(z)^m$ trong phần thảo luận ngay sau phương trình $(19)$.] Trong công thức này, $r$ đại diện cho một số thực tùy ý. [*Lưu ý:* Hệ quả của công thức này là ta có đồng nhất thức

$$\sum_{k=0}^n E_k(r, t) E_{n-k}(s, t) = E_n(r + s, t);$$

điều này suy ra định lý nhị thức Abel, phương trình $(16)$ của Mục 1.2.6. Hãy so sánh thêm với phương trình $(30)$ của mục đó.]

**30.** $[M23]$ Cho $n, x, y, z_1, \dots, z_n$ là các số nguyên dương. Xét một tập hợp gồm $x + y + z_1 + \dots + z_n + n$ đỉnh $r_i$, $s_{jk}$, $t_j$ ($1 \le i \le x + y$, $1 \le j \le n$, $1 \le k \le z_j$), trong đó các cung đã được vẽ từ $s_{jk}$ đến $t_j$ với mọi $j$ và $k$. Theo bài tập 27, có $(x + y)(x + y + z_1 + \dots + z_n)^{n-1}$ cách vẽ một cung từ mỗi đỉnh trong $t_1, \dots, t_n$ tới các đỉnh khác

<!-- [Vol. 1 | Book Page 399 | PDF Page 415] -->
<a id="page-399"></a>

sao cho đồ thị có hướng thu được không chứa chu trình định hướng nào. Hãy sử dụng điều này để chứng minh mở rộng tổng quát của Hurwitz cho định lý nhị thức:

$$\begin{aligned}
\sum x(x + \epsilon_1 z_1 + \dots + \epsilon_n z_n)^{\epsilon_1 + \dots + \epsilon_n - 1} &y\bigl(y + (1 - \epsilon_1)z_1 + \dots + (1 - \epsilon_n)z_n\bigr)^{n - 1 - \epsilon_1 - \dots - \epsilon_n} \\
&= (x + y)(x + y + z_1 + \dots + z_n)^{n-1},
\end{aligned}$$

trong đó tổng được lấy trên tất cả $2^n$ cách chọn $\epsilon_1, \dots, \epsilon_n$ bằng $0$ hoặc $1$.

**31.** $[M24]$ Giải bài tập 5 cho cây có thứ tự; tức là, thiết lập hàm sinh cho số lượng cây có thứ tự không nhãn có $n$ nút tận cùng và không có nút nào có bậc $1$.

**32.** $[M37]$ (A. Erdélyi và I. M. H. Etherington, *Edinburgh Math. Notes* **32** (1940), 7–12). Có bao nhiêu cây (có thứ tự, không nhãn) có $n_0$ nút bậc $0$, $n_1$ nút bậc $1$, $\dots$, $n_m$ nút bậc $m$, và không có nút nào có bậc cao hơn $m$? (Một lời giải tường minh cho bài toán này có thể được đưa ra theo các giai thừa, qua đó tổng quát hóa đáng kể kết quả của bài tập 11.)

**► 33.** $[M28]$ Bài học đã đưa ra một nghiệm chuỗi lũy thừa tường minh cho phương trình $w = y_1 e^{z_1 w} + \dots + y_r e^{z_r w}$, dựa trên các công thức đếm một số rừng định hướng nhất định. Tương tự, hãy chứng minh rằng công thức đếm ở bài tập 32 dẫn đến một nghiệm chuỗi lũy thừa tường minh cho phương trình

$$w = z_1 w^{e_1} + z_2 w^{e_2} + \dots + z_r w^{e_r},$$

biểu diễn $w$ dưới dạng một chuỗi lũy thừa theo $z_1, \dots, z_r$. (Ở đây $e_1, \dots, e_r$ là các số nguyên không âm cố định, ít nhất một trong số đó bằng không.)

### 2.3.4.5. Độ dài đường đi

Khái niệm "độ dài đường đi" (*path length*) của một cây có tầm quan trọng to lớn trong việc phân tích thuật toán, bởi vì đại lượng này thường liên quan trực tiếp đến thời gian thực thi. Mối quan tâm hàng đầu của chúng ta là các cây nhị phân, vì chúng rất gần gũi với các cách biểu diễn thực tế trong máy tính.

Trong phần thảo luận tiếp theo, chúng ta sẽ mở rộng mỗi sơ đồ cây nhị phân bằng cách thêm vào các nút đặc biệt tại bất cứ nơi nào có một cây con rỗng trong cây ban đầu, sao cho

![Cây nhị phân và cây nhị phân mở rộng (1)](../../assets/vol1/fig_02_3_4_5_eq1.png)

Cây ở hình bên phải được gọi là một *cây nhị phân mở rộng* (*extended binary tree*). Sau khi các nút hình vuông đã được thêm vào theo cách này, cấu trúc đôi khi trở nên thuận tiện hơn để làm việc, và do đó chúng ta sẽ thường xuyên bắt gặp các cây nhị phân mở rộng trong các chương sau. Rõ ràng là mỗi nút hình tròn có hai nút con và mỗi nút hình vuông không có nút con nào. (Hãy so sánh với bài tập 2.3–20.) Nếu có $n$ nút tròn và $s$ nút vuông, ta có $n + s - 1$ cạnh (vì sơ đồ là một cây tự do); đếm theo một cách khác,

<!-- [Vol. 1 | Book Page 400 | PDF Page 416] -->
<a id="page-400"></a>

dựa theo số lượng nút con, ta thấy rằng có $2n$ cạnh. Do đó hiển nhiên ta có

$$s = n + 1; \tag{2}$$

nói cách khác, số lượng nút "ngoài" (*external nodes*) vừa được thêm vào lớn hơn đúng một đơn vị so với số lượng nút "trong" (*internal nodes*) mà chúng ta có ban đầu. (Để xem một chứng minh khác, hãy xem bài tập 2.3.1–14.) Công thức $(2)$ vẫn đúng ngay cả khi $n = 0$.

Giả sử rằng một cây nhị phân đã được mở rộng theo cách này. *Độ dài đường đi ngoài của cây* (*external path length*), $E$, được định nghĩa là tổng — lấy trên tất cả các nút ngoài (hình vuông) — của độ dài các đường đi từ gốc đến từng nút. *Độ dài đường đi trong* (*internal path length*), $I$, là cùng đại lượng đó nhưng lấy tổng trên các nút trong (hình tròn). Trong $(1)$, độ dài đường đi ngoài là

$$E = 3 + 3 + 2 + 3 + 4 + 4 + 3 + 3 = 25,$$

và độ dài đường đi trong là

$$I = 2 + 1 + 0 + 2 + 3 + 1 + 2 = 11.$$

Hai đại lượng này luôn liên hệ với nhau bởi công thức

$$E = I + 2n, \tag{3}$$

trong đó $n$ là số lượng nút trong.

Để chứng minh công thức $(3)$, hãy xét việc xóa một nút trong $V$ ở khoảng cách $k$ tính từ gốc, trong đó cả hai nút con của $V$ đều là nút ngoài. Đại lượng $E$ giảm đi $2(k + 1)$, vì các nút con của $V$ bị loại bỏ, sau đó nó tăng thêm $k$, vì $V$ trở thành nút ngoài; do đó lượng thay đổi ròng của $E$ là $-k - 2$. Lượng thay đổi ròng của $I$ là $-k$, nên $(3)$ được suy ra bằng quy nạp.

Không khó để thấy rằng độ dài đường đi trong (và do đó cả độ dài đường đi ngoài) đạt giá trị lớn nhất khi ta có một cây suy biến với cấu trúc tuyến tính; trong trường hợp đó độ dài đường đi trong là

$$(n - 1) + (n - 2) + \dots + 1 + 0 = \frac{n^2 - n}{2}.$$

Có thể chứng minh rằng độ dài đường đi "trung bình" tính trên tất cả các cây nhị phân về cơ bản tỷ lệ thuận với $n\sqrt{n}$ (xem bài tập 5).

Bây giờ hãy xét bài toán dựng một cây nhị phân có $n$ nút sao cho có độ dài đường đi *nhỏ nhất*. Một cây như vậy sẽ rất quan trọng, vì nó sẽ cực tiểu hóa thời gian tính toán cho nhiều thuật toán khác nhau. Rõ ràng, chỉ có một nút (nút gốc) có thể ở khoảng cách bằng không tính từ gốc; nhiều nhất hai nút có thể ở khoảng cách $1$ tính từ gốc, nhiều nhất bốn nút có thể cách gốc một khoảng bằng $2$, v.v. Do đó *độ dài đường đi trong luôn lớn hơn hoặc bằng tổng của $n$ số hạng đầu tiên của chuỗi*

$$0,\, 1,\, 1,\, 2,\, 2,\, 2,\, 2,\, 3,\, 3,\, 3,\, 3,\, 3,\, 3,\, 3,\, 3,\, 4,\, 4,\, 4,\, 4,\, \dots.$$

Đây chính là tổng $\sum_{k=1}^n \lfloor \lg k \rfloor$, mà từ bài tập 1.2.4–42 chúng ta đã biết là bằng

$$(n + 1)q - 2^{q+1} + 2, \qquad q = \lfloor \lg(n + 1) \rfloor. \tag{4}$$

<!-- [Vol. 1 | Book Page 401 | PDF Page 417] -->
<a id="page-401"></a>

Giá trị tối ưu $(4)$ là $n \lg n + O(n)$, vì $q = \lg n + O(1)$; giá trị này rõ ràng đạt được trong một cây có hình dạng như thế này (được minh họa với $n = 12$):

![Cây nhị phân hoàn chỉnh với n = 12 nút trong (5)](../../assets/vol1/fig_02_3_4_5_eq5.png)

Một cây như $(5)$ được gọi là *cây nhị phân hoàn chỉnh* (*complete binary tree*) có $n$ nút trong. Trong trường hợp tổng quát, chúng ta có thể đánh số các nút trong từ $1, 2, \dots, n$; cách đánh số này có tính chất hữu ích là nút cha của nút $k$ là nút $\lfloor k/2 \rfloor$, và các nút con của nút $k$ là các nút $2k$ và $2k + 1$. Các nút ngoài được đánh số từ $n + 1$ đến $2n + 1$.

Từ đó suy ra rằng một cây nhị phân hoàn chỉnh có thể được biểu diễn một cách đơn giản trong các ô nhớ tuần tự, với cấu trúc được ngầm định ngay trong vị trí của các nút (chứ không cần dùng các liên kết). Cây nhị phân hoàn chỉnh xuất hiện một cách tường minh hoặc ngầm định trong nhiều thuật toán máy tính quan trọng, vì vậy độc giả nên dành sự chú ý đặc biệt cho nó.

Các khái niệm này có những mở rộng tổng quát quan trọng sang cây tam phân, tứ phân, và các cây bậc cao hơn. Chúng ta định nghĩa một *cây $t$-phân* (*$t$-ary tree*) là một tập hợp các nút hoặc là rỗng hoặc bao gồm một gốc và $t$ cây $t$-phân rời nhau, có thứ tự. (Định nghĩa này tổng quát hóa định nghĩa cây nhị phân trong Mục 2.3.) *Cây tam phân hoàn chỉnh* (*complete ternary tree*) với $12$ nút trong là

![Cây tam phân hoàn chỉnh với n = 12 nút trong (6)](../../assets/vol1/fig_02_3_4_5_eq6.png)

Dễ thấy rằng cùng phép dựng đó áp dụng được cho mọi $t \ge 2$. Trong cây $t$-phân hoàn chỉnh có các nút trong $\{1, 2, \dots, n\}$, nút cha của nút $k$ là nút

$$\lfloor (k + t - 2)/t \rfloor = \lceil (k - 1)/t \rceil,$$

và các nút con của nút $k$ là

$$t(k - 1) + 2, \quad t(k - 1) + 3, \quad \dots, \quad tk + 1.$$

<!-- [Vol. 1 | Book Page 402 | PDF Page 418] -->
<a id="page-402"></a>

Cây này có độ dài đường đi trong nhỏ nhất trong số tất cả các cây $t$-phân có $n$ nút trong; bài tập 8 chứng minh rằng độ dài đường đi trong của nó là

$$\left(n + \frac{1}{t - 1}\right)q - \frac{(t^{q+1} - t)}{(t - 1)^2}, \qquad q = \lfloor \log_t((t - 1)n + 1) \rfloor. \tag{7}$$

Những kết quả này còn có một sự tổng quát hóa quan trọng khác nếu chúng ta thay đổi góc nhìn đôi chút. Giả sử rằng chúng ta được cho $m$ số thực $w_1, w_2, \dots, w_m$; bài toán đặt ra là tìm một cây nhị phân mở rộng có $m$ nút ngoài, và gắn các số $w_1, \dots, w_m$ với các nút này sao cho tổng $\sum w_j l_j$ đạt giá trị nhỏ nhất, trong đó $l_j$ là độ dài đường đi tính từ gốc và tổng được lấy trên tất cả các nút ngoài. Ví dụ, nếu các số đã cho là $2, 3, 4, 11$, ta có thể lập các cây nhị phân mở rộng chẳng hạn như ba cây dưới đây:

![Ba cây nhị phân mở rộng với các trọng số ngoài 2, 3, 4, 11 (8)](../../assets/vol1/fig_02_3_4_5_eq8.png)

Ở đây các độ dài đường đi "có trọng số" (*weighted path lengths*) $\sum w_j l_j$ lần lượt là $34$, $53$, và $40$. (Do đó một cây cân bằng hoàn hảo *không* mang lại độ dài đường đi có trọng số nhỏ nhất khi các trọng số là $2$, $3$, $4$, và $11$, mặc dù chúng ta đã thấy rằng nó thực sự cho giá trị nhỏ nhất trong trường hợp đặc biệt $w_1 = w_2 = \dots = w_m = 1$.)

Nhiều cách diễn giải khác nhau của độ dài đường đi có trọng số phát sinh trong mối liên hệ với các thuật toán máy tính khác nhau; chẳng hạn, chúng ta có thể áp dụng nó vào việc trộn các dãy đã sắp xếp có độ dài tương ứng là $w_1, w_2, \dots, w_m$ (xem Chương 5). Một trong những ứng dụng trực tiếp nhất của ý tưởng này là coi một cây nhị phân như một thủ tục tìm kiếm tổng quát, trong đó ta bắt đầu tại gốc rồi thực hiện một phép kiểm tra nào đó; kết quả của phép kiểm tra sẽ đưa ta sang một trong hai nhánh, tại đó ta lại có thể thực hiện các phép kiểm tra tiếp theo, v.v. Ví dụ, nếu chúng ta muốn quyết định xem phương án nào trong bốn phương án khác nhau là đúng, và nếu các khả năng này sẽ đúng với các xác suất tương ứng là $\frac{2}{20}$, $\frac{3}{20}$, $\frac{4}{20}$, và $\frac{11}{20}$, thì một cây cực tiểu hóa độ dài đường đi có trọng số sẽ tạo thành một *thủ tục tìm kiếm tối ưu*. [Đây chính là các trọng số được chỉ ra trong $(8)$, nhân với một hệ số tỷ lệ.]

Một thuật toán thanh lịch để tìm một cây có độ dài đường đi có trọng số nhỏ nhất đã được khám phá bởi D. Huffman [*Proc. IRE* **40** (1951), 1098–1101]: Trước hết hãy tìm hai trọng số $w$ có giá trị thấp nhất, giả sử là $w_1$ và $w_2$. Sau đó giải bài toán cho $m - 1$ trọng số $w_1 + w_2, w_3, \dots, w_m$, rồi thay thế nút

![Nút ngoài w_1 + w_2 (9)](../../assets/vol1/fig_02_3_4_5_eq9.png)

<!-- [Vol. 1 | Book Page 403 | PDF Page 419] -->
<a id="page-403"></a>

trong lời giải này bằng

![Cây con với w_1 và w_2 (10)](../../assets/vol1/fig_02_3_4_5_eq10.png)

Để lấy ví dụ cho phương pháp của Huffman, chúng ta hãy tìm cây tối ưu cho các trọng số $2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41$. Trước hết ta gộp $2 + 3$, và tìm lời giải cho $5, 5, 7, \dots, 41$; sau đó ta gộp $5 + 5$, v.v. Quá trình tính toán được tóm tắt như sau:

$$\begin{array}{ccccccccccccc}
\underline{2} & \underline{3} & 5 & 7 & 11 & 13 & 17 & 19 & 23 & 29 & 31 & 37 & 41 \\
& \underline{5} & \underline{5} & 7 & 11 & 13 & 17 & 19 & 23 & 29 & 31 & 37 & 41 \\
& & \underline{10} & \underline{7} & 11 & 13 & 17 & 19 & 23 & 29 & 31 & 37 & 41 \\
& & & 17 & \underline{11} & \underline{13} & 17 & 19 & 23 & 29 & 31 & 37 & 41 \\
& & & \underline{17} & & 24 & \underline{17} & 19 & 23 & 29 & 31 & 37 & 41 \\
& & & & & 24 & 34 & \underline{19} & \underline{23} & 29 & 31 & 37 & 41 \\
& & & & & \underline{24} & 34 & & 42 & \underline{29} & 31 & 37 & 41 \\
& & & & & & \underline{34} & & 42 & 53 & \underline{31} & 37 & 41 \\
& & & & & & & & 42 & 53 & 65 & \underline{37} & \underline{41} \\
& & & & & & & & \underline{42} & \underline{53} & 65 & & 78 \\
& & & & & & & & & 95 & \underline{65} & & \underline{78} \\
& & & & & & & & & \underline{95} & & & \underline{143} \\
& & & & & & & & & & & & 238
\end{array}$$

Do đó cây sau đây tương ứng với phép dựng của Huffman:

![Cây Huffman cho các trọng số nguyên tố (11)](../../assets/vol1/fig_02_3_4_5_eq11.png)

(Các con số bên trong các nút hình tròn chỉ ra sự tương ứng giữa cây này và quá trình tính toán của chúng ta; xem thêm bài tập 9.)

Không khó để chứng minh rằng phương pháp này thực sự cực tiểu hóa độ dài đường đi có trọng số, bằng quy nạp theo $m$. Giả sử ta có $w_1 \le w_2 \le w_3 \le \dots \le w_m$, trong đó $m \ge 2$, và giả sử rằng ta được cho một cây cực tiểu hóa độ dài đường đi có trọng số. (Một cây như vậy chắc chắn tồn tại, vì chỉ có hữu hạn cây nhị phân có $m$ nút tận cùng.) Gọi $V$ là một nút trong có khoảng cách lớn nhất tính từ gốc. Nếu $w_1$ và $w_2$ không phải là các trọng số đã được gắn sẵn vào các

<!-- [Vol. 1 | Book Page 404 | PDF Page 420] -->
<a id="page-404"></a>

nút con của $V$, ta có thể đổi chỗ chúng với các giá trị đang nằm ở đó; một phép đổi chỗ như vậy không làm tăng độ dài đường đi có trọng số. Như vậy tồn tại một cây cực tiểu hóa độ dài đường đi có trọng số và chứa cây con $(10)$. Bây giờ dễ dàng chứng minh được rằng độ dài đường đi có trọng số của một cây như thế đạt giá trị nhỏ nhất khi và chỉ khi cây thu được bằng cách thay $(10)$ bởi $(9)$ có độ dài đường đi nhỏ nhất đối với các trọng số $w_1 + w_2, w_3, \dots, w_m$. (Xem bài tập 9.)

Mỗi khi phép dựng này gộp hai trọng số lại với nhau, tổng của chúng luôn lớn hơn hoặc bằng các trọng số đã được gộp trước đó, nếu các $w_i$ đã cho là không âm. Điều này có nghĩa là có một cách rất gọn gàng để tìm cây Huffman, miễn là các trọng số đã cho được sắp xếp sẵn theo thứ tự không giảm: Chúng ta chỉ việc duy trì hai hàng đợi (*queues*), một hàng đợi chứa các trọng số ban đầu và hàng đợi kia chứa các trọng số đã gộp. Tại mỗi bước, trọng số nhỏ nhất chưa được sử dụng sẽ xuất hiện ở ngay đầu của một trong hai hàng đợi, vì vậy ta không bao giờ phải tìm kiếm nó. Xem bài tập 13, nơi chỉ ra rằng cùng ý tưởng đó vẫn hoạt động ngay cả khi các trọng số có thể mang giá trị âm.

Nói chung, có nhiều cây cùng cực tiểu hóa $\sum w_j l_j$. Nếu thuật toán được phác thảo trong đoạn trên luôn ưu tiên sử dụng một trọng số ban đầu thay vì một trọng số đã gộp trong trường hợp bằng nhau, thì cây mà nó dựng nên có giá trị $\max l_j$ và $\sum l_j$ nhỏ nhất trong số tất cả các cây cực tiểu hóa $\sum w_j l_j$. Nếu các trọng số đều dương, cây này thực sự cực tiểu hóa $\sum w_j f(l_j)$ với *mọi* hàm lồi $f$, trên tất cả các cây như vậy. [Xem E. S. Schwartz, *Information and Control* **7** (1964), 37–44; G. Markowsky, *Acta Informatica* **16** (1981), 363–370.]

Phương pháp của Huffman có thể được tổng quát hóa cho các cây $t$-phân cũng như cây nhị phân. (Xem bài tập 10.) Một sự tổng quát hóa quan trọng khác của phương pháp Huffman được thảo luận trong Mục 6.2.2. Các thảo luận sâu hơn về độ dài đường đi xuất hiện trong các Mục 5.3.1, 5.4.9, và 6.3.

#### BÀI TẬP

**1.** $[12]$ Có còn cây nhị phân nào khác có $12$ nút trong và có độ dài đường đi nhỏ nhất, ngoài cây nhị phân hoàn chỉnh $(5)$ hay không?

**2.** $[17]$ Hãy vẽ một cây nhị phân mở rộng với các nút tận cùng chứa các trọng số $1, 4, 9, 16, 25, 36, 49, 64, 81, 100$, sao cho có độ dài đường đi có trọng số nhỏ nhất.

**► 3.** $[M24]$ Một cây nhị phân mở rộng có $m$ nút ngoài xác định một tập hợp các độ dài đường đi $l_1, l_2, \dots, l_m$ mô tả độ dài của các đường đi từ gốc đến các nút ngoài tương ứng. Ngược lại, nếu ta được cho một tập hợp các số $l_1, l_2, \dots, l_m$, liệu có luôn dựng được một cây nhị phân mở rộng trong đó những con số này là các độ dài đường đi theo một thứ tự nào đó hay không? Hãy chứng minh rằng điều này thực hiện được khi và chỉ khi $\sum_{j=1}^m 2^{-l_j} = 1$.

**► 4.** $[M25]$ (E. S. Schwartz và B. Kallick.) Giả sử rằng $w_1 \le w_2 \le \dots \le w_m$. Hãy chứng minh rằng tồn tại một cây nhị phân mở rộng cực tiểu hóa $\sum w_j l_j$ và trong đó các nút tận cùng theo thứ tự từ trái sang phải chứa các giá trị tương ứng $w_1, w_2, \dots, w_m$. [Ví dụ, cây $(11)$ *không* thỏa mãn điều kiện này vì các trọng số xuất hiện theo thứ tự $19, 23, 11, 13, 29, 2, 3, 5, 7, 17, 31, 37, 41$. Chúng ta tìm kiếm một cây mà trong đó các trọng số xuất hiện theo thứ tự tăng dần, và điều này không phải lúc nào cũng xảy ra với phép dựng của Huffman.]

**5.** $[HM26]$ Đặt

$$B(w, z) = \sum_{n, p \ge 0} b_{np} w^p z^n,$$

<!-- [Vol. 1 | Book Page 405 | PDF Page 421] -->
<a id="page-405"></a>

trong đó $b_{np}$ là số lượng cây nhị phân có $n$ nút và có độ dài đường đi trong bằng $p$. [Như vậy,

$$B(w, z) = 1 + z + 2wz^2 + (w^2 + 4w^3)z^3 + (4w^4 + 2w^5 + 8w^6)z^4 + \dots;$$

$B(1, z)$ chính là hàm $B(z)$ của phương trình $(13)$ trong Mục 2.3.4.4.]
- **a)** Tìm một hệ thức hàm đặc trưng cho $B(w, z)$, tổng quát hóa 2.3.4.4–$(12)$.
- **b)** Sử dụng kết quả của (a) để xác định *độ dài đường đi trong trung bình* của một cây nhị phân có $n$ nút, giả sử rằng mỗi cây trong số $\frac{1}{n+1}\binom{2n}{n}$ cây đều có xác suất bằng nhau.
- **c)** Tìm giá trị tiệm cận của đại lượng này.

**6.** $[16]$ Nếu một cây $t$-phân được mở rộng bằng các nút hình vuông như trong $(1)$, thì hệ thức giữa số lượng nút vuông và nút tròn tương ứng với phương trình $(2)$ là gì?

**7.** $[M21]$ Hệ thức giữa độ dài đường đi ngoài và độ dài đường đi trong của một cây $t$-phân là gì? (Xem bài tập 6; cần tìm một sự tổng quát hóa của phương trình $(3)$.)

**8.** $[M23]$ Chứng minh công thức $(7)$.

**9.** $[M21]$ Các con số xuất hiện bên trong các nút hình tròn của $(11)$ bằng tổng các trọng số ở các nút ngoài của cây con tương ứng. Hãy chứng minh rằng tổng của tất cả các giá trị trong các nút hình tròn bằng độ dài đường đi có trọng số.

**► 10.** $[M26]$ (D. Huffman.) Hãy chỉ ra cách dựng một cây $t$-phân có độ dài đường đi có trọng số nhỏ nhất, khi biết các trọng số không âm $w_1, w_2, \dots, w_m$. Hãy dựng một cây tam phân tối ưu cho các trọng số $1, 4, 9, 16, 25, 36, 49, 64, 81, 100$.

**11.** $[16]$ Có mối liên hệ nào giữa cây nhị phân hoàn chỉnh $(5)$ và "ký hiệu thập phân Dewey" cho cây nhị phân được mô tả trong bài tập 2.3.1–5 hay không?

**► 12.** $[M20]$ Giả sử rằng một nút được chọn ngẫu nhiên trong một cây nhị phân, với mỗi nút đều có khả năng được chọn như nhau. Hãy chứng minh rằng kích thước trung bình của cây con có gốc tại nút đó có liên hệ với độ dài đường đi của cây.

**13.** $[22]$ Thiết kế một thuật toán bắt đầu với $m$ trọng số $w_1 \le w_2 \le \dots \le w_m$ và dựng một cây nhị phân mở rộng có độ dài đường đi có trọng số nhỏ nhất. Biểu diễn cây cuối cùng trong ba mảng

$$A[1] \dots A[2m - 1], \quad L[1] \dots L[m - 1], \quad R[1] \dots R[m - 1];$$

ở đây $L[i]$ và $R[i]$ trỏ tới nút con trái và nút con phải của nút trong $i$, gốc là nút $1$, và $A[i]$ là trọng số của nút $i$. Các trọng số ban đầu phải xuất hiện dưới dạng trọng số của các nút ngoài $A[m], \dots, A[2m - 1]$. Thuật toán của bạn phải thực hiện ít hơn $2m$ phép so sánh trọng số. *Cảnh báo:* Một số hoặc tất cả các trọng số đã cho có thể mang giá trị âm!

**14.** $[25]$ (T. C. Hu và A. C. Tucker.) Sau $k$ bước của thuật toán Huffman, các nút đã được gộp cho đến lúc đó tạo thành một rừng gồm $m - k$ cây nhị phân mở rộng. Hãy chứng minh rằng rừng này có tổng độ dài đường đi có trọng số nhỏ nhất, trong số tất cả các rừng gồm $m - k$ cây nhị phân mở rộng có các trọng số đã cho.

**15.** $[M25]$ Chứng minh rằng một thuật toán kiểu Huffman sẽ tìm được một cây nhị phân mở rộng cực tiểu hóa (a) $\max(w_1 + l_1, \dots, w_m + l_m)$; (b) $w_1 x^{l_1} + \dots + w_m x^{l_m}$, với $x > 1$ cho trước.

**16.** $[M25]$ (F. K. Hwang.) Cho $w_1 \le \dots \le w_m$ và $w'_1 \le \dots \le w'_m$ là hai bộ trọng số thỏa mãn

$$\sum_{j=1}^k w_j \le \sum_{j=1}^k w'_j \qquad \text{với } 1 \le k \le m.$$

Hãy chứng minh rằng các độ dài đường đi có trọng số nhỏ nhất thỏa mãn $\sum_{j=1}^m w_j l_j \le \sum_{j=1}^m w'_j l'_j$.

<!-- [Vol. 1 | Book Page 406 | PDF Page 422] -->
<a id="page-406"></a>

**17.** $[HM30]$ (C. R. Glassey và R. M. Karp.) Gọi $s_1, \dots, s_{m-1}$ là các con số bên trong các nút trong (hình tròn) của một cây nhị phân mở rộng được tạo bởi thuật toán Huffman, theo thứ tự được dựng. Gọi $s'_1, \dots, s'_{m-1}$ là trọng số của các nút trong của một cây nhị phân mở rộng bất kỳ trên cùng tập hợp trọng số $\{w_1, \dots, w_m\}$, được liệt kê theo bất kỳ thứ tự nào sao cho mỗi nút trong không phải là gốc đều xuất hiện trước nút cha của nó. (a) Chứng minh rằng $\sum_{j=1}^k s_j \le \sum_{j=1}^k s'_j$ với $1 \le k < m$. (b) Kết quả của (a) tương đương với

$$\sum_{j=1}^{m-1} f(s_j) \le \sum_{j=1}^{m-1} f(s'_j)$$

với mọi hàm lõm không giảm $f$, tức là mọi hàm $f$ có $f'(x) \ge 0$ và $f''(x) \le 0$. [Xem Hardy, Littlewood, và Pólya, *Messenger of Math.* **58** (1939), 145–152.] Hãy sử dụng sự kiện này để chứng minh rằng giá trị nhỏ nhất trong hệ thức truy hồi

$$F(n) = f(n) + \min_{1 \le k < n} \bigl(F(k) + F(n - k)\bigr), \qquad F(1) = 0$$

luôn đạt được khi $k = 2^{\lceil \lg(n/3) \rceil}$, với bất kỳ hàm $f(n)$ nào có tính chất $\Delta f(n) = f(n + 1) - f(n) \ge 0$ và $\Delta^2 f(n) = \Delta f(n + 1) - \Delta f(n) \le 0$.

### \*2.3.4.6. Lịch sử và thư mục tài liệu tham khảo

Lẽ dĩ nhiên cây cối đã tồn tại từ ngày thứ ba của công cuộc sáng thế, và xuyên suốt các thời đại, các cấu trúc cây (đặc biệt là cây *gia phả*) đã được sử dụng rất phổ biến. Khái niệm cây với tư cách là một thực thể *toán học* được định nghĩa một cách hình thức dường như đã xuất hiện lần đầu tiên trong công trình của G. Kirchhoff [*Annalen der Physik und Chemie* **72** (1847), 497–508, bản dịch tiếng Anh trong *IRE Transactions* **CT-5** (1958), 4–7]; Kirchhoff đã sử dụng các cây tự do để tìm một tập hợp các chu trình cơ sở trong một mạng điện liên quan đến định luật mang tên ông, về bản chất giống như những gì chúng ta đã làm trong Mục 2.3.4.1. Khái niệm này cũng xuất hiện vào khoảng cùng thời gian đó trong cuốn sách *Geometrie der Lage* (trang 20–21) của K. G. Chr. von Staudt. Tên gọi "cây" (*tree*) cùng nhiều kết quả chủ yếu xoay quanh việc đếm cây bắt đầu xuất hiện mười năm sau đó trong một loạt bài báo của Arthur Cayley [xem *Collected Mathematical Papers of A. Cayley* **3** (1857), 242–246; **4** (1859), 112–115; **9** (1874), 202–204; **9** (1875), 427–460; **10** (1877), 598–600; **11** (1881), 365–367; **13** (1889), 26–28]. Cayley không hề biết đến công trình trước đó của Kirchhoff và von Staudt; các nghiên cứu của ông bắt đầu từ việc tìm hiểu cấu trúc của các công thức đại số, và về sau được truyền cảm hứng chủ yếu từ các ứng dụng vào bài toán đồng phân trong hóa học. Các cấu trúc cây cũng được nghiên cứu một cách độc lập bởi C. W. Borchardt [*Crelle* **57** (1860), 111–121]; J. B. Listing [*Göttinger Abhandlungen*, Math. Classe, **10** (1862), 137–139]; và C. Jordan [*Crelle* **70** (1869), 185–190].

"Bổ đề vô cực" được phát biểu lần đầu tiên bởi Dénes Kőnig [*Fundamenta Math.* **8** (1926), 114–134], và ông đã dành cho nó một vị trí trang trọng trong cuốn sách kinh điển của mình là *Theorie der endlichen und unendlichen Graphen* (Leipzig: 1936), Chương 6. Một kết quả tương tự được gọi là "định lý hình quạt" (*fan theorem*) đã xuất hiện sớm hơn một chút trong công trình của L. E. J. Brouwer [*Verhandelingen Akad. Amsterdam* **12** (1919), 7], nhưng kết quả này đòi hỏi những giả thiết mạnh hơn nhiều; xem A. Heyting, *Intuitionism* (1956), Mục 3.4, để biết phần thảo luận về công trình của Brouwer.

Công thức $(3)$ của Mục 2.3.4.4 để đếm các cây định hướng không nhãn đã được Cayley đưa ra trong bài báo đầu tiên của ông về cây. Trong bài báo thứ hai, ông đã đếm

<!-- [Vol. 1 | Book Page 407 | PDF Page 423] -->
<a id="page-407"></a>

các cây có thứ tự không nhãn; một bài toán tương đương trong hình học (xem bài tập 1) đã được đề xuất và giải quyết bởi J. von Segner và L. Euler từ $100$ năm trước đó [*Novi Commentarii Academiæ Scientiarum Petropolitanæ* **7** (1758–1759), 13–15, 203–210], và nó là chủ đề của bảy bài báo của G. Lamé, E. Catalan, O. Rodrigues, và J. Binet trên tạp chí *Journal de mathématiques* **3**, **4** (1838, 1839); các tài liệu tham khảo bổ sung xuất hiện trong lời giải của bài tập 2.2.1–4. Các con số tương ứng hiện nay thường được gọi là "số Catalan". Một nhà toán học người Trung Quốc gốc Mông Cổ, Minh An Đồ (An-T'u Ming), đã bắt gặp các số Catalan từ trước năm 1750 trong nghiên cứu của ông về chuỗi vô hạn, nhưng ông không liên hệ chúng với cây hay các đối tượng tổ hợp khác [xem J. Luo, *Acta Scientiarum Naturalium Universitatis Intramongolicæ* **19** (1988), 239–245; *Combinatorics and Graph Theory* (World Scientific Publishing, 1993), 68–70]. Các số Catalan xuất hiện trong vô số bối cảnh khác nhau; Richard Stanley giải thích hơn $60$ bối cảnh trong số đó trong cuốn sách tuyệt vời của ông *Enumerative Combinatorics* **2** (Cambridge Univ. Press, sắp xuất bản), Chương 6. Có lẽ đáng ngạc nhiên hơn cả là mối liên hệ giữa số Catalan với một số cách sắp xếp các con số mà H. S. M. Coxeter gọi là "các mẫu diềm" (*frieze patterns*) vì tính đối xứng của chúng; xem bài tập 4.

Công thức $n^{n-2}$ cho số lượng cây tự do *có nhãn* đã được khám phá bởi J. J. Sylvester [*Quart. J. Pure and Applied Math.* **1** (1857), 55–56], như một sản phẩm phụ khi ông tính giá trị của một định thức nhất định (bài tập 2.3.4.2–28). Cayley đã đưa ra một cách chứng minh độc lập cho công thức này vào năm 1889 [xem tài liệu tham khảo ở trên]; phần thảo luận của ông, vốn cực kỳ mơ hồ, đã gợi mở về một mối liên hệ giữa các cây định hướng có nhãn và các bộ $(n - 1)$ số. Một phép tương ứng tường minh chứng minh mối liên hệ như vậy lần đầu tiên được công bố bởi Heinz Prüfer [*Arch. Math. und Phys.* **27** (1918), 142–144], hoàn toàn độc lập với công trình trước đó của Cayley. Một kho tàng tài liệu đồ sộ về chủ đề này đã phát triển, và các kết quả cổ điển được khảo sát một cách tuyệt đẹp trong cuốn sách của J. W. Moon, *Counting Labelled Trees* (Montreal: Canadian Math. Congress, 1970).

Một bài báo rất quan trọng về việc đếm cây và nhiều loại cấu trúc tổ hợp khác đã được G. Pólya công bố trên *Acta Math.* **68** (1937), 145–253. Để xem phần thảo luận về các bài toán đếm cho đồ thị cùng một thư mục tài liệu tham khảo xuất sắc về các công trình thời kỳ đầu, hãy xem bài khảo sát của Frank Harary trong *Graph Theory and Theoretical Physics* (London: Academic Press, 1967), 1–41.

Nguyên lý cực tiểu hóa độ dài đường đi có trọng số bằng cách lặp đi lặp lại việc gộp các trọng số nhỏ nhất đã được khám phá bởi D. Huffman [*Proc. IRE* **40** (1952), 1098–1101], trong mối liên hệ với việc thiết kế các bộ mã nhằm cực tiểu hóa độ dài thông điệp. Cùng ý tưởng đó đã được công bố một cách độc lập bởi Seth Zimmerman [*AMM* **66** (1959), 690–693].

Một số bài báo đáng chú ý khác về lý thuyết cấu trúc cây đã được trích dẫn trong các Mục từ 2.3.4.1 đến 2.3.4.5 gắn liền với các chủ đề cụ thể.

#### BÀI TẬP

**► 1.** $[21]$ Tìm một tương ứng một-một đơn giản giữa các cây nhị phân có $n$ nút và các phép chia một đa giác lồi $(n + 2)$ cạnh thành $n$ hình tam giác, giả sử rằng các cạnh của đa giác là phân biệt.

<!-- [Vol. 1 | Book Page 408 | PDF Page 424] -->
<a id="page-408"></a>

**► 2.** $[M26]$ T. P. Kirkman đã phỏng đoán vào năm 1857 rằng số cách vẽ $k$ đường chéo không giao nhau bên trong một đa giác $r$ cạnh là $\binom{r+k}{k+1}\binom{r-3}{k}/(r + k)$.
- **a)** Hãy mở rộng phép tương ứng ở bài tập 1 để thu được một bài toán tương đương về việc đếm cây.
- **b)** Chứng minh phỏng đoán của Kirkman bằng cách sử dụng các phương pháp của bài tập 2.3.4.4–32.

**► 3.** $[M30]$ Xét tất cả các cách phân hoạch các đỉnh của một đa giác lồi $n$-cạnh thành $k$ phần khác rỗng, sao cho không có đường chéo nào nối hai đỉnh của một phần lại cắt một đường chéo nối hai đỉnh của một phần khác.
- **a)** Tìm một tương ứng một-một giữa các phân hoạch không cắt nhau (*noncrossing partitions*) và một lớp các cấu trúc cây thú vị.
- **b)** Cho trước $n$ và $k$, có bao nhiêu cách để thực hiện một phân hoạch như vậy?

**► 4.** $[M38]$ (Conway và Coxeter.) Một *mẫu diềm* (*frieze pattern*) là một mảng vô hạn chẳng hạn như

$$\begin{array}{ccccccccccccccccccccccccccccccccccccccc}
1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & \dots \\
& 3 & & 1 & & 3 & & 1 & & 4 & & 1 & & 2 & & 3 & & 1 & & 3 & & 1 & & 4 & & 1 & & 2 & & 3 & & 1 & & 3 & & 1 & & 4 & \dots \\
5 & & 2 & & 2 & & 2 & & 3 & & 3 & & 1 & & 5 & & 2 & & 2 & & 2 & & 3 & & 3 & & 1 & & 5 & & 2 & & 2 & & 2 & & 3 & & \dots \\
& 3 & & 3 & & 1 & & 5 & & 2 & & 2 & & 2 & & 3 & & 3 & & 1 & & 5 & & 2 & & 2 & & 2 & & 3 & & 3 & & 1 & & 5 & & 2 & \dots \\
1 & & 4 & & 1 & & 2 & & 3 & & 1 & & 3 & & 1 & & 4 & & 1 & & 2 & & 3 & & 1 & & 3 & & 1 & & 4 & & 1 & & 2 & & 3 & & \dots \\
& 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & & 1 & \dots
\end{array}$$

trong đó hàng trên cùng và hàng dưới cùng bao gồm toàn các số $1$, và mỗi hình thoi gồm các giá trị kề nhau $\begin{smallmatrix} & b & \\ a & & d \\ & c & \end{smallmatrix}$ đều thỏa mãn $ad - bc = 1$. Hãy tìm một tương ứng một-một giữa các cây nhị phân $n$-nút và các mẫu diềm $(n + 1)$-hàng gồm các số nguyên dương.
