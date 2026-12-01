<!-- [Vol. 3 | Book Page 299 | PDF Page 310] -->

### \*5.4.4. Đọc băng theo chiều ngược

Nhiều thiết bị băng từ có khả năng đọc băng theo chiều ngược lại với chiều mà dữ liệu đã được ghi lên đó. Các mẫu trộn (merging patterns) mà chúng ta đã bắt gặp từ đầu đến giờ luôn ghi thông tin lên băng theo chiều "thuận" (forward), sau đó tua lại băng, đọc nó theo chiều thuận, rồi lại tua lại lần nữa. Do đó các tệp trên băng hoạt động giống như các hàng đợi (queues), vận hành theo kiểu vào trước ra trước (first-in-first-out). Việc đọc ngược cho phép chúng ta loại bỏ cả hai thao tác tua lại này: Chúng ta ghi băng theo chiều thuận và đọc nó theo chiều ngược. Trong trường hợp này, các tệp hoạt động giống như các ngăn xếp (stacks), bởi vì chúng được sử dụng theo kiểu vào sau ra trước (last-in-first-out).

Cả ba mẫu trộn cân bằng (balanced), đa pha (polyphase), và thác nước (cascade) đều có thể được điều chỉnh để thích ứng với việc đọc ngược. Sự khác biệt chính yếu là *phép trộn làm đảo ngược thứ tự của các mạch* (runs) khi chúng ta đọc ngược và ghi thuận. Nếu hai mạch đang nằm theo thứ tự tăng dần trên băng, chúng ta có thể trộn chúng trong khi đọc ngược, nhưng quá trình này sẽ tạo ra thứ tự giảm dần. Các mạch giảm dần được tạo ra theo cách này tiếp đó sẽ trở thành tăng dần ở lượt (pass) kế tiếp; vì vậy các thuật toán trộn phải có khả năng xử lý các mạch theo cả hai thứ tự. Những lập trình viên lần đầu tiên đối mặt với kỹ thuật đọc ngược thường có cảm giác như thể mình đang phải trồng cây chuối ngược đầu!

Để lấy ví dụ về việc đọc ngược, hãy xét quá trình trộn $8$ mạch khởi đầu, sử dụng phép trộn *cân bằng* trên bốn băng. Các thao tác có thể được tóm tắt như sau:

| | T1 | T2 | T3 | T4 | |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Lượt 1 | $A_1 A_1 A_1 A_1$ | $A_1 A_1 A_1 A_1$ | — | — | Phân phối khởi đầu |
| Lượt 2 | — | — | $D_2 D_2$ | $D_2 D_2$ | Trộn sang T3 và T4 |
| Lượt 3 | $A_4$ | $A_4$ | — | — | Trộn sang T1 và T2 |
| Lượt 4 | — | — | $D_8$ | — | Trộn cuối cùng sang T3 |

Ở đây $A_r$ biểu thị một mạch có độ dài tương đối $r$ xuất hiện trên băng theo thứ tự tăng dần, nếu băng được đọc theo chiều thuận như trong các ví dụ trước đây của chúng ta; $D_r$ là ký hiệu tương ứng cho một mạch giảm dần có độ dài $r$. Trong suốt Lượt 2, các mạch tăng dần trở thành giảm dần: Chúng xuất hiện theo thứ tự giảm dần ở đầu vào, bởi vì chúng ta đang đọc T1 và T2 theo chiều ngược. Sau đó các mạch lại đảo chiều định hướng một lần nữa ở Lượt 3.

Hãy chú ý rằng quá trình ở trên kết thúc với kết quả nằm trên băng T3, theo thứ tự *giảm dần*. Nếu điều này là bất lợi (tùy thuộc vào việc đầu ra sẽ được đọc

<!-- [Vol. 3 | Book Page 300 | PDF Page 311] -->

theo chiều ngược, hay sẽ được tháo ra và cất đi để sử dụng trong tương lai), chúng ta có thể sao chép nó sang một băng khác, làm đảo ngược lại chiều. Một cách nhanh hơn là tua lại T1 và T2 sau Lượt 3, tạo ra $A_8$ trong Lượt 4. Thậm chí còn nhanh hơn nữa là bắt đầu với tám mạch *giảm dần* trong Lượt 1, bởi vì việc này sẽ hoán đổi tất cả các chữ $A$ và $D$ cho nhau. Tuy nhiên, phép trộn cân bằng trên $16$ mạch khởi đầu lại đòi hỏi các mạch khởi đầu phải là tăng dần; và chúng ta thường không biết trước sẽ có bao nhiêu mạch khởi đầu được hình thành, nên cần phải chọn một chiều nhất quán. Do đó ý tưởng tua lại sau Lượt 3 có lẽ là tốt nhất.

Phép trộn *thác nước* (cascade merge) cũng được chuyển sang theo cùng một cách như vậy. Chẳng hạn, hãy xét việc sắp xếp $14$ mạch khởi đầu trên bốn băng:

| | T1 | T2 | T3 | T4 |
| :--- | :---: | :---: | :---: | :---: |
| Lượt 1 | $A_1 A_1 A_1 A_1 A_1 A_1$ | $A_1 A_1 A_1 A_1 A_1$ | $A_1 A_1 A_1$ | — |
| Lượt 2 | — | $D_1$ | $D_2 D_2$ | $D_3 D_3 D_3$ |
| Lượt 3 | $A_6$ | $A_5$ | $A_3$ | — |
| Lượt 4 | — | — | — | $D_{14}$ |

Một lần nữa, chúng ta có thể tạo ra $A_{14}$ thay vì $D_{14}$, nếu chúng ta tua lại T1, T2, T3 ngay trước lượt cuối cùng. Bảng này minh họa một phép trộn thác nước "thuần túy", theo nghĩa là tất cả các phép trộn một đường (one-way merges) đều được thực hiện một cách tường minh. Nếu chúng ta triệt tiêu các thao tác sao chép, như trong Thuật toán 5.4.3C, chúng ta sẽ phải đối mặt với tình huống
$$\begin{array}{c@{\qquad\qquad}c@{\qquad\qquad}c@{\qquad\qquad}c}
A_1 & \text{—} & D_2 D_2 & D_3 D_3 D_3
\end{array}$$
sau Lượt 2, và sẽ không thể nào tiếp tục với một phép trộn ba đường bởi vì chúng ta không thể trộn các mạch có chiều ngược nhau! Thao tác sao chép T1 sang T2 có thể tránh được nếu chúng ta tua lại T1 và tiến hành đọc nó theo chiều thuận trong suốt pha trộn kế tiếp (trong khi vẫn đọc T3 và T4 theo chiều ngược). Nhưng khi đó sẽ lại cần phải tua lại T1 một lần nữa sau khi trộn xong, nên mẹo này đánh đổi một lần sao chép lấy hai lần tua lại.

Như vậy phương pháp phân phối của Thuật toán 5.4.3C không hoạt động hiệu quả đối với việc đọc ngược như đối với việc đọc thuận; lượng thời gian cần thiết tăng vọt lên khá đột ngột mỗi khi số lượng mạch khởi đầu vượt qua một con số phân phối thác nước "hoàn hảo". Một kỹ thuật phân tán khác có thể được sử dụng để mang lại sự chuyển tiếp mượt mà hơn giữa các phân phối thác nước hoàn hảo (xem bài tập 17).

**Trộn đa pha đọc ngược.** Thoạt nhìn (và ngay cả khi nhìn kỹ lần thứ hai và thứ ba), lược đồ trộn đa pha dường như hoàn toàn không thích hợp với việc đọc ngược. Chẳng hạn, giả sử chúng ta có $13$ mạch khởi đầu và ba băng:

| | T1 | T2 | T3 |
| :--- | :---: | :---: | :---: |
| Pha 1 | $A_1 A_1 A_1 A_1 A_1$ | $A_1 A_1 A_1 A_1 A_1 A_1 A_1 A_1$ | — |
| Pha 2 | — | $A_1 A_1 A_1$ | $D_2 D_2 D_2 D_2 D_2$ |

Bây giờ chúng ta đã lâm vào thế bí; chúng ta có thể tua lại hoặc T2 hoặc T3 rồi đọc nó theo chiều thuận, trong khi đọc băng kia theo chiều ngược, nhưng làm vậy sẽ khiến mọi thứ rối tung lên và chúng ta chẳng thu được lợi ích đáng kể nào từ việc đọc ngược.

<!-- [Vol. 3 | Book Page 301 | PDF Page 312] -->

Một ý tưởng tài tình giúp cứu vãn tình thế là *luân phiên chiều của các mạch trên mỗi băng*. Khi đó quá trình trộn có thể diễn ra trong sự đồng bộ hoàn hảo:

| | T1 | T2 | T3 |
| :--- | :---: | :---: | :---: |
| Pha 1 | $A_1 D_1 A_1 D_1 A_1$ | $D_1 A_1 D_1 A_1 D_1 A_1 D_1 A_1$ | — |
| Pha 2 | — | $D_1 A_1 D_1$ | $D_2 A_2 D_2 A_2 D_2$ |
| Pha 3 | $A_3 D_3 A_3$ | — | $D_2 A_2$ |
| Pha 4 | $A_3$ | $D_5 A_5$ | — |
| Pha 5 | — | $D_5$ | $D_8$ |
| Pha 6 | $A_{13}$ | — | — |

Nguyên lý này đã được R. L. Gilstad đề cập ngắn gọn trong bài báo gốc của ông về trộn đa pha, và ông đã mô tả nó đầy đủ hơn trong *CACM* **6** (1963), 220–223.

Kỹ thuật $ADA\dots$ hoạt động đúng đắn cho phép trộn đa pha trên *bất kỳ* số lượng băng nào; bởi vì chúng ta có thể chứng minh rằng các mạch $A$ và $D$ sẽ được đồng bộ hóa thích hợp ở mỗi pha, miễn là lượt phân phối khởi đầu tạo ra các mạch $A$ và $D$ đan xen nhau trên mỗi băng và mỗi băng đều kết thúc bằng $A$ (hoặc mỗi băng đều kết thúc bằng $D$): Vì mạch cuối cùng được ghi lên tệp đầu ra trong một pha có chiều ngược với các mạch cuối cùng được sử dụng từ các tệp đầu vào, nên pha kế tiếp luôn tìm thấy các mạch của nó ở đúng chiều định hướng thích hợp. Hơn nữa, chúng ta đã thấy trong bài tập 5.4.2–13 rằng hầu hết các phân phối Fibonacci hoàn hảo đều đòi hỏi một số lượng *lẻ* các mạch trên một băng (băng đầu ra cuối cùng), và một số lượng *chẵn* các mạch trên mỗi băng còn lại. Do đó, nếu T1 được chỉ định làm băng đầu ra cuối cùng, chúng ta có thể đảm bảo rằng tất cả các băng đều kết thúc bằng một mạch $A$, nếu chúng ta bắt đầu T1 bằng một mạch $A$ và để các băng còn lại bắt đầu bằng một mạch $D$. Một phương pháp phân phối tương tự như Thuật toán 5.4.2D có thể được sử dụng, được sửa đổi sao cho các phân phối ở mỗi mức đều có T1 là băng đầu ra cuối cùng. (Chúng ta bỏ qua các mức $1, T + 1, 2T + 1, \dots$, bởi vì đó là các mức mà băng rỗng ban đầu trở thành băng đầu ra cuối cùng.) Chẳng hạn, trong trường hợp sáu băng, chúng ta có thể sử dụng các số phân phối sau đây thay cho 5.4.2–(1):

$$\begin{array}{c@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad}c}
\text{Mức} & \text{T1} & \text{T2} & \text{T3} & \text{T4} & \text{T5} & \text{Tổng} & \begin{array}{c}\text{Đầu ra cuối cùng}\\\text{sẽ nằm trên}\end{array} \\[6pt]
0 & 1 & 0 & 0 & 0 & 0 & 1 & \text{T1} \\
2 & 1 & 2 & 2 & 2 & 2 & 9 & \text{T1} \\
3 & 3 & 4 & 4 & 4 & 2 & 17 & \text{T1} \\
4 & 7 & 8 & 8 & 6 & 4 & 33 & \text{T1} \\
5 & 15 & 16 & 14 & 12 & 8 & 65 & \text{T1} \\
6 & 31 & 30 & 28 & 24 & 16 & 129 & \text{T1} \\
8 & 61 & 120 & 116 & 108 & 92 & 497 & \text{T1}
\end{array} \tag{1}$$

Như vậy, T1 luôn nhận một số lẻ các mạch, trong khi từ T2 đến T5 nhận các số chẵn, theo thứ tự giảm dần để tạo sự linh hoạt trong việc gán các mạch giả (dummy runs). Một phân phối như vậy có ưu điểm là băng đầu ra cuối cùng được biết trước, bất kể số lượng mạch khởi đầu thực tế xuất hiện là bao nhiêu. Hóa ra là (xem bài tập 3) đầu ra sẽ luôn xuất hiện theo thứ tự *tăng dần* trên T1 khi lược đồ này được sử dụng.

<!-- [Vol. 3 | Book Page 302 | PDF Page 313] -->

Một cách khác để xử lý việc phân phối cho trộn đa pha đọc ngược đã được đề xuất bởi D. T. Goodwin và J. L. Venn [*CACM* **7** (1964), 315]. Chúng ta có thể phân phối các mạch gần giống như trong Thuật toán 5.4.2D, bắt đầu bằng một mạch $D$ trên mỗi băng. Khi đầu vào cạn kiệt, một mạch giả $A$ được hình dung là nằm ở đầu của băng "lẻ" duy nhất, trừ phi đã đạt tới một phân phối gồm toàn các số lẻ. Các mạch giả khác được hình dung nằm ở cuối các băng, hoặc được nhóm thành từng cặp ở giữa. Câu hỏi về cách bố trí tối ưu các mạch giả được phân tích trong bài tập 5 bên dưới.

**Các mẫu trộn tối ưu.** Từ đầu đến giờ chúng ta đã thảo luận nhiều mẫu khác nhau để trộn trên băng, mà chưa hỏi xem đâu là những phương pháp "tốt nhất có thể". Dường như khá khó để xác định các mẫu tối ưu, đặc biệt là trong trường hợp đọc thuận nơi sự tương tác giữa thời gian tua lại và thời gian trộn rất khó xử lý. Mặt khác, khi việc trộn được thực hiện bằng cách đọc ngược và ghi thuận, toàn bộ việc tua lại về cơ bản được loại bỏ, và ta có thể thu được một đặc trưng khá tốt cho những cách trộn tối ưu. Richard M. Karp đã giới thiệu một số cách tiếp cận rất thú vị cho bài toán này, và chúng ta sẽ khép lại mục này bằng việc thảo luận lý thuyết mà ông đã phát triển.

Trước hết, chúng ta cần một cách thức thỏa đáng hơn để mô tả các mẫu trộn, thay vì các bảng nội dung băng khá bí hiểm đã được sử dụng ở trên. Karp đã đề xuất hai cách để làm việc này, *biểu diễn vectơ* (vector representation) và *biểu diễn cây* (tree representation) của một mẫu trộn. Cả hai dạng biểu diễn đều hữu ích trong thực tế, nên chúng ta sẽ lần lượt mô tả chúng.

Biểu diễn vectơ của một mẫu trộn bao gồm một dãy các "vectơ trộn" $y^{(m)}\dots y^{(1)}y^{(0)}$, mỗi vectơ có $T$ thành phần. Bước trộn thứ $i$ tính từ cuối lên được biểu diễn bởi $y^{(i)}$ theo cách sau đây:
$$y_j^{(i)} = \begin{cases}
+1, & \text{nếu băng số } j \text{ là một đầu vào của phép trộn;} \\
0, & \text{nếu băng số } j \text{ không được dùng trong phép trộn;} \\
-1, & \text{nếu băng số } j \text{ nhận đầu ra của phép trộn.}
\end{cases} \tag{2}$$
Như vậy, có đúng một thành phần của $y^{(i)}$ bằng $-1$, và các thành phần khác là các số $0$ và $1$. Vectơ cuối cùng $y^{(0)}$ có tính chất đặc biệt; nó là một vectơ đơn vị, có số $1$ ở vị trí $j$ nếu đầu ra đã sắp xếp cuối cùng xuất hiện trên thiết bị băng $j$, và có số $0$ ở mọi nơi khác. Các định nghĩa này hàm ý rằng tổng vectơ
$$v^{(i)} = y^{(i)} + y^{(i-1)} + \dots + y^{(0)} \tag{3}$$
biểu diễn phân phối của các mạch trên băng ngay trước bước trộn thứ $i$ tính từ cuối lên, với $v_j^{(i)}$ mạch nằm trên băng $j$. Đặc biệt, $v^{(m)}$ cho biết lượt phân phối khởi đầu đặt bao nhiêu mạch lên mỗi băng.

Có vẻ hơi ngược đời khi đánh số các vectơ này lùi về sau, với $y^{(m)}$ đứng đầu tiên và $y^{(0)}$ đứng cuối cùng, nhưng quan điểm kỳ lạ này hóa ra lại rất có lợi cho việc phát triển lý thuyết. Một cách tốt để tìm kiếm một phương pháp tối ưu là bắt đầu với đầu ra đã sắp xếp và hình dung việc "tách trộn" (unmerging) nó ra các băng khác nhau, rồi lại tách trộn các băng này, v.v., xem xét các phân phối liên tiếp $v^{(0)}, v^{(1)}, v^{(2)}, \dots$ theo thứ tự ngược lại với thứ tự mà chúng thực sự xuất hiện trong quá trình sắp xếp.

<!-- [Vol. 3 | Book Page 303 | PDF Page 314] -->

Trên thực tế, đó về cơ bản chính là cách tiếp cận mà chúng ta đã áp dụng trong phép phân tích trộn đa pha và trộn thác nước của mình.

Ba mẫu trộn được mô tả dưới dạng bảng ở phần trước của mục này có các biểu diễn vectơ như sau:

$$\begin{array}{l@{\qquad}l@{\qquad}l}
\text{Cân bằng } (T = 4, S = 8) & \text{Thác nước } (T = 4, S = 14) & \text{Đa pha } (T = 3, S = 13) \\[4pt]
\begin{aligned}
v^{(7)} &= (\phantom{+}4,\phantom{+}4,\phantom{+}0,\phantom{+}0) \\
y^{(7)} &= (+1,+1,-1,\phantom{+}0) \\
y^{(6)} &= (+1,+1,\phantom{+}0,-1) \\
y^{(5)} &= (+1,+1,-1,\phantom{+}0) \\
y^{(4)} &= (+1,+1,\phantom{+}0,-1) \\
y^{(3)} &= (-1,\phantom{+}0,+1,+1) \\
y^{(2)} &= (\phantom{+}0,-1,+1,+1) \\
y^{(1)} &= (+1,+1,-1,\phantom{+}0) \\
y^{(0)} &= (\phantom{+}0,\phantom{+}0,\phantom{+}1,\phantom{+}0) \\
\\
\\
\\
\\
\end{aligned} &
\begin{aligned}
v^{(10)} &= (\phantom{+}6,\phantom{+}5,\phantom{+}3,\phantom{+}0) \\
y^{(10)} &= (+1,+1,+1,-1) \\
y^{(9)} &= (+1,+1,+1,-1) \\
y^{(8)} &= (+1,+1,+1,-1) \\
y^{(7)} &= (+1,+1,-1,\phantom{+}0) \\
y^{(6)} &= (+1,+1,-1,\phantom{+}0) \\
y^{(5)} &= (+1,-1,\phantom{+}0,\phantom{+}0) \\
y^{(4)} &= (-1,+1,+1,+1) \\
y^{(3)} &= (\phantom{+}0,-1,+1,+1) \\
y^{(2)} &= (\phantom{+}0,\phantom{+}0,-1,+1) \\
y^{(1)} &= (+1,+1,+1,-1) \\
y^{(0)} &= (\phantom{+}0,\phantom{+}0,\phantom{+}0,\phantom{+}1) \\
\\
\end{aligned} &
\begin{aligned}
v^{(12)} &= (\phantom{+}5,\phantom{+}8,\phantom{+}0) \\
y^{(12)} &= (+1,+1,-1) \\
y^{(11)} &= (+1,+1,-1) \\
y^{(10)} &= (+1,+1,-1) \\
y^{(9)} &= (+1,+1,-1) \\
y^{(8)} &= (+1,+1,-1) \\
y^{(7)} &= (-1,+1,+1) \\
y^{(6)} &= (-1,+1,+1) \\
y^{(5)} &= (-1,+1,+1) \\
y^{(4)} &= (+1,-1,+1) \\
y^{(3)} &= (+1,-1,+1) \\
y^{(2)} &= (+1,+1,-1) \\
y^{(1)} &= (-1,+1,+1) \\
y^{(0)} &= (\phantom{+}1,\phantom{+}0,\phantom{+}0)
\end{aligned}
\end{array}$$

Mọi mẫu trộn hiển nhiên đều có một biểu diễn vectơ. Ngược lại, dễ thấy rằng dãy các vectơ $y^{(m)}\dots y^{(1)}y^{(0)}$ tương ứng với một mẫu trộn thực sự khi và chỉ khi ba điều kiện sau đây được thỏa mãn:
- **i)** $y^{(0)}$ là một vectơ đơn vị.
- **ii)** $y^{(i)}$ có đúng một thành phần bằng $-1$, tất cả các thành phần khác bằng $0$ hoặc $+1$, với $m \ge i \ge 1$.
- **iii)** Tất cả các thành phần của $y^{(i)} + \dots + y^{(1)} + y^{(0)}$ đều không âm, với $m \ge i \ge 1$.

Biểu diễn cây của một mẫu trộn mang lại một bức tranh khác về cùng lượng thông tin đó. Chúng ta xây dựng một cây với một nút lá ngoài (external leaf node) cho mỗi mạch khởi đầu, và một nút trong (internal node) cho mỗi mạch được tạo thành do trộn, theo một cách sao cho các hậu duệ của mỗi nút trong chính là các mạch đã cấu thành nên nó. Mỗi nút trong được gán nhãn bằng số thứ tự bước mà tại đó mạch tương ứng được hình thành, đánh số các bước lùi về sau giống như trong biểu diễn vectơ; hơn nữa, nhánh nằm ngay phía trên mỗi nút được gán nhãn bằng tên của băng mà mạch đó xuất hiện trên đó. Chẳng hạn, ba mẫu trộn ở trên có các biểu diễn cây được minh họa trong Hình 76, nếu chúng ta gọi tên các băng là $A, B, C, D$ thay vì T1, T2, T3, T4.

Biểu diễn này phô bày nhiều tính chất liên quan của mẫu trộn dưới dạng thuận tiện; chẳng hạn, nếu mạch ở mức $0$ của cây (nút gốc) cần phải là tăng dần, thì các mạch ở mức $1$ phải là giảm dần, các mạch ở mức $2$ phải là tăng dần, v.v.; một mạch khởi đầu là tăng dần khi và chỉ khi nút ngoài tương ứng nằm ở một mức mang số chẵn. Hơn nữa, tổng số lượng các mạch khởi đầu được xử lý trong suốt quá trình trộn (không tính lượt phân phối khởi đầu) đúng bằng *độ dài đường đi ngoài* (external path length) của cây, bởi vì mỗi mạch khởi đầu ở mức $k$ được xử lý đúng $k$ lần.

<!-- [Vol. 3 | Book Page 304 | PDF Page 315] -->

![Hình 76. Biểu diễn cây của ba mẫu trộn.](../../assets/vol3/fig76_tree_representations.png)

**Hình 76.** Biểu diễn cây của ba mẫu trộn.

Mọi mẫu trộn đều có một biểu diễn cây, nhưng không phải mọi cây đều xác định một mẫu trộn. Một cây mà các nút trong của nó đã được gán nhãn bằng các số từ $1$ đến $m$, và các nhánh của nó đã được gán nhãn bằng tên các băng, biểu diễn một mẫu trộn đọc ngược hợp lệ khi và chỉ khi
- **a)** không có hai nhánh nào kề với cùng một nút trong lại có cùng tên băng;
- **b)** nếu $i > j$, và nếu $A$ là một tên băng, cây không chứa cấu hình

  ![Cấu hình b](../../assets/vol3/fig_p304_cond_b.png)

- **c)** nếu $i < j < k < l$, và nếu $A$ là một tên băng, cây không chứa

  ![Cấu hình (4)](../../assets/vol3/fig_p304_eq4.png)

<!-- [Vol. 3 | Book Page 305 | PDF Page 316] -->

Điều kiện (a) là hiển nhiên, bởi vì các băng đầu vào và đầu ra trong một phép trộn phải phân biệt nhau; tương tự, (b) cũng là hiển nhiên. Điều kiện "không giao cắt" (no crossover) (c) phản ánh sự hạn chế vào sau ra trước đặc trưng cho các thao tác đọc ngược trên băng: Mạch được hình thành tại bước $k$ phải được lấy ra trước bất kỳ mạch nào được hình thành trước đó trên cùng băng đó; do vậy các cấu hình trong (4) là bất khả thi. Không khó để kiểm chứng rằng bất kỳ cây có nhãn nào thỏa mãn các điều kiện (a), (b), (c) đều thực sự tương ứng với một mẫu trộn đọc ngược.

Nếu có $T$ thiết bị băng, điều kiện (a) hàm ý rằng bậc của mỗi nút trong tối đa là $T - 1$. Không phải lúc nào cũng có thể gắn các nhãn thích hợp cho mọi cây như vậy; chẳng hạn, khi $T = 3$ không tồn tại mẫu trộn nào có cây mang hình dạng

![Hình dạng cây (5)](../../assets/vol3/fig_p305_eq5.png)

Hình dạng này lẽ ra sẽ dẫn đến một mẫu trộn tối ưu nếu chúng ta có thể gắn các số thứ tự bước và tên các băng theo một cách thích hợp, bởi vì đó là cách duy nhất để đạt được độ dài đường đi ngoài cực tiểu trong một cây có bốn nút ngoài. Thế nhưng về cơ bản chỉ có duy nhất một cách để thực hiện việc gán nhãn tuân theo hai điều kiện (a) và (b), do tính đối xứng của sơ đồ, cụ thể là,

![Cây đã gán nhãn (6)](../../assets/vol3/fig_p305_eq6.png)

và cách này lại vi phạm điều kiện (c). Một hình dạng cây *có thể* được gán nhãn tuân theo các điều kiện ở trên, sử dụng tối đa $T$ tên băng, được gọi là một cây *$T$-lifo*.

Một cách khác để đặc trưng hóa tất cả các cây có nhãn có thể phát sinh từ các mẫu trộn là xem xét cách tất cả các cây như vậy có thể được "ươm mầm và phát triển". Hãy bắt đầu với một tên băng nào đó, chẳng hạn $A$, cùng với cây mầm

![Cây mầm](../../assets/vol3/fig_p305_seedling.png)

Bước thứ $i$ trong quá trình phát triển của cây bao gồm việc chọn các tên băng phân biệt $B, B_1, B_2, \dots, B_k$, và thay đổi nút ngoài *vừa mới được hình thành gần nhất* tương

<!-- [Vol. 3 | Book Page 306 | PDF Page 317] -->

ứng với $B$

![Bước phát triển (7)](../../assets/vol3/fig_p306_eq7.png)

Quy tắc "hình thành sau cùng, mọc nhánh đầu tiên" (last formed, first grown on) này giải thích cách biểu diễn cây có thể được xây dựng trực tiếp từ biểu diễn vectơ.

Việc xác định các mẫu trộn $T$-băng tối ưu nghiêm ngặt — nghĩa là các cây $T$-lifo có độ dài đường đi đạt cực tiểu đối với một số lượng nút ngoài cho trước — dường như khá khó khăn. Chẳng hạn, mẫu không hề hiển nhiên sau đây hóa ra lại là một cách tối ưu để trộn bảy mạch khởi đầu trên bốn băng, khi đọc ngược:

![Mẫu tối ưu 4 băng 7 mạch (8)](../../assets/vol3/fig_p306_eq8.png)

Một phép trộn một đường thực sự là cần thiết để đạt được mức tối ưu! (Xem bài tập 8.) Mặt khác, không quá khó để đưa ra các phép dựng đạt *tối ưu tiệm cận*, đối với bất kỳ giá trị $T$ cố định nào.

Gọi $K_T(n)$ là độ dài đường đi ngoài cực tiểu có thể đạt được trong một cây $T$-lifo có $n$ nút ngoài. Từ lý thuyết đã phát triển trong Mục 2.3.4.5, không khó để chứng minh rằng
$$K_T(n) \ge nq - \bigl\lfloor\bigl((T - 1)^q - n\bigr)/(T - 2)\bigr\rfloor, \qquad q = \lceil \log_{T-1} n \rceil, \tag{9}$$
bởi vì đây là độ dài đường đi ngoài cực tiểu của *bất kỳ* cây nào có $n$ nút ngoài và mọi nút đều có bậc $< T$. Vào thời điểm hiện tại, tương đối ít giá trị của $K_T(n)$ được biết một cách tường minh. Dưới đây là một số cận trên rất có khả năng là chính xác:
$$\begin{array}{r@{\;=\;}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r@{\quad}r}
n & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 \\[3pt]
K_3(n) \le{} \llap{0} & 0 & 2 & 5 & 9 & 12 & 16 & 21 & 25 & 30 & 34 & 39 & 45 & 50 & 56 & 61 \\
K_4(n) \le{} \llap{0} & 0 & 2 & 3 & 6 & 8 & 11 & 14 & 17 & 20 & 24 & 27 & 31 & 33 & 37 & 40
\end{array} \tag{10}$$

Karp đã khám phá ra rằng *bất kỳ* cây nào có các nút trong mang bậc $< T$ đều *gần như* là $T$-lifo, theo nghĩa là nó có thể được biến thành $T$-lifo bằng cách đổi một số nút ngoài thành các phép trộn một đường. Trên thực tế, phép dựng một cách gán nhãn thích hợp là khá đơn giản. Gọi $A$ là một tên băng cụ thể, và tiến hành như sau:

<!-- [Vol. 3 | Book Page 307 | PDF Page 318] -->

**Bước 1.** Gắn tên các băng vào các nhánh của sơ đồ cây, theo bất kỳ cách nào nhất quán với điều kiện (a) ở trên, miễn là cái tên đặc biệt $A$ chỉ được sử dụng ở nhánh ngoài cùng bên trái của một chùm nhánh.

**Bước 2.** Thay thế mỗi nút ngoài có dạng

![Thay thế ở Bước 2](../../assets/vol3/fig_p307_step2.png)

bất cứ khi nào $B \ne A$.

**Bước 3.** Đánh số các nút trong của cây theo *thứ tự trước* (preorder). Kết quả thu được sẽ là một cách gán nhãn thỏa mãn các điều kiện (a), (b), và (c).

Chẳng hạn, nếu chúng ta bắt đầu với cây

![Cây (11)](../../assets/vol3/fig_p307_eq11.png)

và ba băng, thủ tục này có thể gán các nhãn như sau:

![Cây đã gán nhãn (12)](../../assets/vol3/fig_p307_eq12.png)

Không khó để kiểm chứng rằng phép dựng của Karp thỏa mãn nguyên tắc "hình thành sau cùng, mọc nhánh đầu tiên", do bản chất của thứ tự trước (xem bài tập 12).

Kết quả của phép dựng này là một mẫu trộn mà trong đó tất cả các mạch khởi đầu đều xuất hiện trên băng $A$. Điều này gợi ra lược đồ phân phối và sắp xếp sau đây, mà chúng ta có thể gọi là *phép trộn thứ tự trước* (preorder merge):

<!-- [Vol. 3 | Book Page 308 | PDF Page 319] -->

- **P1.** Phân phối các mạch khởi đầu lên Băng A cho đến khi đầu vào cạn kiệt. Gọi $S$ là tổng số lượng các mạch khởi đầu.
- **P2.** Thực hiện phép dựng ở trên, sử dụng một cây $(T - 1)$-phân có độ dài đường đi cực tiểu với $S$ nút ngoài, thu được một cây $T$-lifo có độ dài đường đi ngoài sai khác trong phạm vi $S$ so với cận dưới trong (9).
- **P3.** Trộn các mạch theo mẫu này. $\blacksquare$

Lược đồ này sẽ tạo ra đầu ra của nó trên bất kỳ băng mong muốn nào. Thế nhưng *nó có một khiếm khuyết nghiêm trọng* — độc giả có nhận thấy điều gì sẽ trục trặc không? Vấn đề là mẫu trộn đòi hỏi một số mạch nằm ban đầu trên băng $A$ phải là tăng dần, và một số phải là giảm dần, tùy thuộc vào việc nút ngoài tương ứng xuất hiện ở một mức lẻ hay một mức chẵn. Vấn đề này có thể được giải quyết mà không cần biết trước $S$, bằng cách sao chép các mạch cần phải giảm dần sang một hoặc nhiều băng phụ, ngay trước khi cần dùng đến chúng. Khi đó tổng khối lượng xử lý, tính theo độ dài các mạch khởi đầu, lên tới
$$S\log_{T-1} S + O(S). \tag{13}$$

Như vậy phép trộn thứ tự trước rõ ràng tốt hơn trộn đa pha hay trộn thác nước, khi $S \to \infty$; quả thực, nó đạt *tối ưu tiệm cận*, bởi vì (9) chỉ ra rằng $S\log_{T-1} S + O(S)$ là mức tốt nhất mà chúng ta có thể hy vọng đạt được trên $T$ băng. Mặt khác, đối với các giá trị tương đối nhỏ của $S$ thường phát sinh trong thực tế, phép trộn thứ tự trước lại khá kém hiệu quả; các phương pháp đa pha hoặc thác nước đơn giản hơn và nhanh hơn, khi $S$ tương đối nhỏ. Có lẽ người ta sẽ có thể phát minh ra một lược đồ phân-phối-và-trộn đơn giản có sức cạnh tranh với đa pha và thác nước đối với $S$ nhỏ, đồng thời đạt tối ưu tiệm cận đối với $S$ lớn.

Bộ bài tập thứ hai bên dưới chỉ ra cách Karp đã phát biểu bài toán trộn *đọc thuận* theo một cách tương tự. Lý thuyết hóa ra lại phức tạp hơn khá nhiều trong trường hợp này, mặc dù một số kết quả rất thú vị đã được khám phá.

### BÀI TẬP — Bộ thứ nhất

**1.** $[17]$ Trong quá trình trộn đọc thuận, người ta thường thấy thuận tiện khi đánh dấu điểm kết thúc của mỗi mạch trên băng bằng cách đưa thêm vào một bản ghi lính canh (sentinel record) nhân tạo có khóa bằng $+\infty$. Cách làm này cần được sửa đổi như thế nào khi đọc ngược?

**2.** $[20]$ Liệu các cột của một bảng như (1) có luôn không giảm hay không, hay có khả năng nào mà chúng ta sẽ phải "trừ bớt" các mạch khỏi một băng nào đó khi đi từ một mức sang mức kế tiếp?

**3.** $► [20]$ Chứng minh rằng khi phép trộn đa pha đọc ngược được sử dụng với các phân phối hoàn hảo của (1), chúng ta sẽ luôn thu được một mạch $A$ trên băng T1 khi việc sắp xếp hoàn tất, nếu T1 ban đầu bắt đầu bằng $ADA\dots$ và các băng từ T2 đến T5 bắt đầu bằng $DAD\dots\,$.

**4.** $[M22]$ Liệu có phải là một ý tưởng hay không nếu thực hiện trộn đa pha đọc ngược sau khi đã phân phối tất cả các mạch theo thứ tự *tăng dần*, bằng cách hình dung tất cả các vị trí $D$ ban đầu đều được lấp đầy bởi các mạch giả?

**5.** $► [23]$ Những công thức nào cho các xâu số trộn (strings of merge numbers) sẽ thay thế cho các công thức (8), (9), (10), và (11) của Mục 5.4.2, khi phép trộn đa pha đọc ngược được sử dụng? Hãy chỉ ra các

<!-- [Vol. 3 | Book Page 309 | PDF Page 320] -->

số trộn cho phân phối mức thứ năm trên sáu băng, bằng cách vẽ một sơ đồ giống như Hình 71(a).

**6.** $[07]$ Biểu diễn vectơ của mẫu trộn có biểu diễn cây là (8) là gì?

**7.** $[16]$ Hãy vẽ biểu diễn cây cho mẫu trộn đọc ngược được xác định bởi dãy các vectơ sau đây:
$$\begin{aligned}
v^{(33)} &= (\;20,\phantom{+}9,\phantom{+}5) & y^{(16)} &= (+1,+1,-1) \\
y^{(33)} &= (+1,-1,+1) & y^{(15)} &= (+1,+1,-1) \\
y^{(32)} &= (+1,+1,-1) & y^{(14)} &= (+1,-1,+1) \\
y^{(31)} &= (+1,+1,-1) & y^{(13)} &= (+1,-1,+1) \\
y^{(30)} &= (+1,+1,-1) & y^{(12)} &= (-1,+1,+1) \\
y^{(29)} &= (+1,-1,+1) & y^{(11)} &= (+1,+1,-1) \\
y^{(28)} &= (-1,+1,+1) & y^{(10)} &= (+1,+1,-1) \\
y^{(27)} &= (+1,-1,+1) & y^{(9)} &= (+1,-1,+1) \\
y^{(26)} &= (+1,-1,+1) & y^{(8)} &= (+1,+1,-1) \\
y^{(25)} &= (+1,+1,-1) & y^{(7)} &= (+1,+1,-1) \\
y^{(24)} &= (+1,-1,+1) & y^{(6)} &= (+1,+1,-1) \\
y^{(23)} &= (+1,-1,+1) & y^{(5)} &= (-1,+1,+1) \\
y^{(22)} &= (+1,-1,+1) & y^{(4)} &= (+1,-1,+1) \\
y^{(21)} &= (-1,+1,+1) & y^{(3)} &= (-1,+1,+1) \\
y^{(20)} &= (+1,+1,-1) & y^{(2)} &= (+1,-1,+1) \\
y^{(19)} &= (-1,+1,+1) & y^{(1)} &= (-1,+1,+1) \\
y^{(18)} &= (+1,+1,-1) & y^{(0)} &= (\phantom{+}1,\phantom{+}0,\phantom{+}0) \\
y^{(17)} &= (+1,+1,-1) & &
\end{aligned}$$

**8.** $[23]$ Chứng minh rằng (8) là một cách trộn tối ưu, khi đọc ngược, với $S = 7$ và $T = 4$, và rằng mọi phương pháp né tránh việc trộn một đường đều kém hơn.

**9.** $[M22]$ Chứng minh cận dưới (9).

**10.** $[41]$ Hãy lập một bảng các giá trị chính xác của $K_T(n)$, bằng cách sử dụng máy tính.

**11.** $► [20]$ Đúng hay sai: Bất kỳ mẫu trộn đọc ngược nào chỉ sử dụng thuần túy phép trộn $(T - 1)$-đường đều phải luôn có các mạch luân phiên $ADAD\dots$ trên mỗi băng; nó sẽ không hoạt động được nếu có hai mạch liền kề xuất hiện theo cùng một thứ tự.

**12.** $[22]$ Chứng minh rằng phép dựng thứ tự trước của Karp luôn mang lại một cây có nhãn thỏa mãn các điều kiện (a), (b), và (c).

**13.** $[16]$ Hãy làm cho (12) hiệu quả hơn, bằng cách loại bỏ càng nhiều phép trộn một đường càng tốt sao cho thứ tự trước vẫn mang lại một cách gán nhãn hợp lệ cho các nút trong.

**14.** $[40]$ Hãy nghĩ ra một thuật toán thực hiện phép trộn thứ tự trước mà không cần biểu diễn tường minh cây trong các bước P2 và P3, chỉ sử dụng $O(\log S)$ từ máy bộ nhớ để điều khiển mẫu trộn.

**15.** $[M39]$ Phép dựng thứ tự trước của Karp trong bài tạo ra các cây có các phép trộn một đường tại một số nút lá. Hãy chứng minh rằng khi $T = 3$, ta có thể xây dựng các cây $3$-lifo tối ưu tiệm cận trong đó phép trộn hai đường được sử dụng xuyên suốt từ đầu đến cuối.

Nói cách khác, gọi $\hat{K}_T(n)$ là độ dài đường đi ngoài cực tiểu tính trên tất cả các cây $T$-lifo có $n$ nút ngoài, sao cho mọi nút trong đều có bậc $T - 1$. Hãy chứng minh rằng $\hat{K}_3(n) = n\lg n + O(n)$.

**16.** $[M46]$ Theo ký hiệu của bài tập 15, liệu $\hat{K}_T(n) = n\log_{T-1} n + O(n)$ có đúng với *mọi* $T \ge 3$, khi $n \equiv 1 \pmod{T - 2}$ hay không?

<!-- [Vol. 3 | Book Page 310 | PDF Page 321] -->

**17.** $► [28]$ (Richard D. Pratt.) Để đạt được thứ tự tăng dần trong một phép trộn thác nước đọc ngược, chúng ta có thể bắt buộc phải có một số lượng *chẵn* các lượt trộn; điều này gợi ra một kỹ thuật phân phối khởi đầu hơi khác so với Thuật toán 5.4.3C.
- **a)** Hãy thay đổi 5.4.3–(1) sao cho nó chỉ hiển thị các phân phối hoàn hảo đòi hỏi một số lượng chẵn các lượt trộn.
- **b)** Hãy thiết kế một lược đồ phân phối khởi đầu nội suy giữa các phân phối hoàn hảo này. (Như vậy, nếu số lượng các mạch khởi đầu rơi vào khoảng giữa các phân phối hoàn hảo, người ta mong muốn trộn một số, nhưng không phải tất cả, các mạch hai lần, nhằm đạt tới một phân phối hoàn hảo.)

**18.** $► [M38]$ Giả sử rằng có $T$ thiết bị băng khả dụng, với một số $T \ge 3$ nào đó, và T1 chứa $N$ bản ghi trong khi các băng còn lại đều rỗng. Liệu có thể đảo ngược thứ tự của các bản ghi trên T1 với ít hơn $\Omega(N\log N)$ bước, mà *không* đọc ngược hay không? (Thao tác này tất nhiên là tầm thường nếu được phép đọc ngược.) Xem bài tập 5.2.5–14 cho một lớp các thuật toán như vậy *có* đòi hỏi cỡ $N\log N$ bước.

### BÀI TẬP — Bộ thứ hai

Các bài tập sau đây phát triển lý thuyết về trộn băng trên các băng đọc thuận; trong trường hợp này mỗi băng hoạt động như một hàng đợi thay vì một ngăn xếp. Một mẫu trộn có thể được biểu diễn như một dãy các vectơ $y^{(m)}\dots y^{(1)}y^{(0)}$ giống hệt như trong bài, nhưng khi chúng ta chuyển đổi biểu diễn vectơ sang biểu diễn cây, chúng ta đổi quy tắc "hình thành sau cùng, mọc nhánh đầu tiên" thành "hình thành *đầu tiên*, mọc nhánh đầu tiên." Như vậy các cấu hình bất hợp lệ (4) sẽ được đổi thành

![Cấu hình (4')](../../assets/vol3/fig_p310_eq4prime.png)

Một cây có thể được gán nhãn để biểu diễn một phép trộn đọc thuận trên $T$ băng được gọi là *$T$-fifo*, tương tự như thuật ngữ "$T$-lifo" trong trường hợp đọc ngược.

Khi các băng có thể được đọc ngược, chúng tạo thành những ngăn xếp rất tốt. Thế nhưng thật không may, chúng lại không tạo thành những hàng đợi đa năng tốt. Nếu chúng ta ghi và đọc một cách ngẫu nhiên, theo kiểu vào trước ra trước, chúng ta sẽ lãng phí rất nhiều thời gian di chuyển từ phần này sang phần khác của băng. Thậm chí tệ hơn, chúng ta sẽ sớm chạy vượt quá đầu mút cuối của băng! Chúng ta gặp phải cùng vấn đề như hàng đợi chạy tràn bộ nhớ trong 2.2.2–(4) và (5), nhưng giải pháp trong 2.2.2–(6) và (7) không áp dụng được cho các băng từ bởi vì chúng không phải là những vòng tròn khép kín. Do đó chúng ta sẽ gọi một cây là *$T$-fifo mạnh* (strongly $T$-fifo) nếu nó có thể được gán nhãn sao cho mẫu trộn tương ứng làm cho mỗi băng đều tuân theo nguyên tắc hàng đợi đặc biệt: "ghi, tua lại, đọc hết, tua lại; ghi, tua lại, đọc hết, tua lại; v.v."

**19.** $► [22]$ (R. M. Karp.) Hãy tìm một cây nhị phân không phải là $3$-fifo.

**20.** $► [22]$ Hãy phát biểu điều kiện "$T$-fifo mạnh" dưới dạng một quy tắc khá đơn giản về các cấu hình bất hợp lệ của các nhãn băng, tương tự như $(4')$.

**21.** $[18]$ Hãy vẽ biểu diễn cây cho mẫu trộn đọc thuận được xác định bởi các vectơ trong bài tập 7. Cây này có phải là $3$-fifo mạnh hay không?

**22.** $[28]$ (R. M. Karp.) Hãy chứng tỏ rằng các biểu diễn cây cho trộn đa pha và trộn thác nước với các phân phối hoàn hảo là hoàn toàn giống hệt nhau cho cả trường hợp đọc ngược lẫn đọc thuận, ngoại trừ các con số gán nhãn cho các nút trong. Hãy tìm một lớp rộng hơn gồm các biểu diễn vectơ của các mẫu trộn mà tính chất này vẫn đúng.

<!-- [Vol. 3 | Book Page 311 | PDF Page 322] -->

**23.** $[24]$ (R. M. Karp.) Chúng ta hãy nói rằng một phân đoạn $y^{(q)}\dots y^{(r)}$ của một mẫu trộn là một *chặng* (stage) nếu không có băng đầu ra nào sau đó lại được sử dụng làm một băng đầu vào — nghĩa là, nếu không tồn tại $i, j, k$ với $q \ge i > k \ge r$, $y_j^{(i)} = -1$, và $y_j^{(k)} = +1$. Mục đích của bài tập này là chứng minh rằng *phép trộn thác nước cực tiểu hóa số lượng chặng*, tính trên tất cả các mẫu trộn có cùng số lượng băng và số lượng mạch khởi đầu.

Sẽ rất thuận tiện nếu định nghĩa một số ký hiệu. Chúng ta hãy viết $v \to w$ nếu $v$ và $w$ là các $T$-vectơ sao cho $w$ rút gọn về $v$ trong chặng đầu tiên của một mẫu trộn nào đó. (Như vậy có một mẫu trộn $y^{(m)}\dots y^{(0)}$ sao cho $y^{(m)}\dots y^{(l+1)}$ là một chặng, $w = y^{(m)} + \dots + y^{(0)}$, và $v = y^{(l)} + \dots + y^{(0)}$.) Chúng ta hãy viết $v \preceq w$ nếu $v$ và $w$ là các $T$-vectơ sao cho tổng của $k$ phần tử lớn nhất của $v$ nhỏ hơn hoặc bằng ($\le$) tổng của $k$ phần tử lớn nhất của $w$, với $1 \le k \le T$. Như vậy, chẳng hạn, $(2, 1, 2, 2, 2, 1) \preceq (1, 2, 3, 0, 3, 1)$, bởi vì $2 \le 3$, $2 + 2 \le 3 + 3$, $\dots$, $2 + 2 + 2 + 2 + 1 + 1 \le 3 + 3 + 2 + 1 + 1 + 0$. Cuối cùng, nếu $v = (v_1, \dots, v_T)$, đặt $C(v) = (s_T, s_{T-2}, s_{T-3}, \dots, s_1, 0)$ trong đó $s_k$ là tổng của $k$ phần tử lớn nhất của $v$.
- **a)** Chứng minh rằng $v \to C(v)$.
- **b)** Chứng minh rằng $v \preceq w$ kéo theo $C(v) \preceq C(w)$.
- **c)** Giả sử có kết quả của bài tập 24, hãy chứng minh rằng phép trộn thác nước cực tiểu hóa số lượng chặng.

**24.** $[M35]$ Theo ký hiệu của bài tập 23, hãy chứng minh rằng $v \to w$ kéo theo $w \preceq C(v)$.

**25.** $[M36]$ (R. M. Karp.) Chúng ta hãy nói rằng một phân đoạn $y^{(q)}\dots y^{(r)}$ của một mẫu trộn là một *pha* (phase) nếu không có băng nào được sử dụng cho cả đầu vào lẫn đầu ra — nghĩa là, nếu không tồn tại $i, j, k$ với $q \ge i \ge r$, $q \ge k \ge r$, $y_j^{(i)} = +1$, và $y_j^{(k)} = -1$. Mục đích của bài tập này là khảo sát các mẫu trộn cực tiểu hóa số lượng pha. Chúng ta sẽ viết $v \Rightarrow w$ nếu $w$ có thể được rút gọn về $v$ trong một pha (một ký hiệu tương tự đã được giới thiệu trong bài tập 23); và chúng ta đặt
$$D_k(v) = (s_k + t_{k+1},\; s_k + t_{k+2},\; \dots,\; s_k + t_T,\; 0,\; \dots,\; 0),$$
trong đó $t_j$ biểu thị phần tử lớn thứ $j$ của $v$ và $s_k = t_1 + \dots + t_k$.
- **a)** Chứng minh rằng $v \Rightarrow D_k(v)$ với $1 \le k < T$.
- **b)** Chứng minh rằng $v \preceq w$ kéo theo $D_k(v) \preceq D_k(w)$, với $1 \le k < T$.
- **c)** Chứng minh rằng $v \Rightarrow w$ kéo theo $w \preceq D_k(v)$, với một số $k$ nào đó, $1 \le k < T$.
- **d)** Hệ quả là, một mẫu trộn sắp xếp số lượng tối đa các mạch khởi đầu trên $T$ băng trong $q$ pha có thể được biểu diễn bởi một dãy các số nguyên $k_1\,k_2\dots k_q$, sao cho phân phối khởi đầu là $D_{k_q}(\dots(D_{k_2}(D_{k_1}(u)))\dots)$, trong đó $u = (1, 0, \dots, 0)$. Chiến lược cực tiểu hóa số pha này có một biểu diễn $T$-fifo mạnh, và nó cũng thuộc về lớp các mẫu trong bài tập 22. Khi $T = 3$ nó chính là phép trộn *đa pha*, và đối với $T = 4, 5, 6, 7$ nó là một biến thể của phép trộn *cân bằng*.

**26.** $[M46]$ (R. M. Karp.) Liệu dãy tối ưu $k_1\,k_2\dots k_q$ đề cập trong bài tập 25 có bằng $1\,\lceil T/2 \rceil\,\lfloor T/2 \rfloor\,\lceil T/2 \rceil\,\lfloor T/2 \rfloor\dots$, với mọi $T \ge 4$ và mọi $q$ đủ lớn hay không?
