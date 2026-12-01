<!-- [Vol. 3 | Book Page 197 | PDF Page 208] -->

### \*5.3.2. Trộn với số phép so sánh tối thiểu (Minimum-Comparison Merging)

Bây giờ chúng ta hãy xem xét một câu hỏi có liên quan: Đâu là cách tốt nhất để trộn một tập hợp có thứ tự gồm $m$ phần tử với một tập hợp có thứ tự gồm $n$ phần tử? Ký hiệu các phần tử cần được trộn bởi

$$A_1 < A_2 < \dots < A_m \qquad \text{và} \qquad B_1 < B_2 < \dots < B_n, \tag{1}$$

ta sẽ giả sử như trong Mục 5.3.1 rằng $m + n$ phần tử này là phân biệt. Các phần tử $A$ có thể xuất hiện xen kẽ giữa các phần tử $B$ theo $\binom{m+n}{m}$ cách, vì vậy những lập luận mà ta đã sử dụng cho bài toán sắp xếp cho ta biết ngay lập tức rằng cần ít nhất

$$\left\lceil \lg \binom{m + n}{m} \right\rceil \tag{2}$$

phép so sánh. Nếu ta đặt $m = \alpha n$ và cho $n \to \infty$, trong khi $\alpha$ cố định, công thức xấp xỉ Stirling cho ta biết rằng

$$\lg \binom{\alpha n + n}{\alpha n} = n \bigl( (1 + \alpha) \lg(1 + \alpha) - \alpha \lg \alpha \bigr) - \tfrac{1}{2} \lg n + O(1). \tag{3}$$

Thủ tục trộn thông thường, Thuật toán 5.2.4M, tốn $m + n - 1$ phép so sánh trong trường hợp xấu nhất của nó.

Gọi $M(m, n)$ là hàm số tương tự với $S(n)$, cụ thể là số phép so sánh tối thiểu luôn đủ để trộn $m$ phần tử với $n$ phần tử. Theo những nhận xét mà ta vừa thực hiện,

$$\left\lceil \lg \binom{m + n}{m} \right\rceil \le M(m, n) \le m + n - 1 \qquad \text{với mọi } m, n \ge 1. \tag{4}$$

Công thức $(3)$ cho thấy cận dưới và cận trên này có thể cách xa nhau đến mức nào. Khi $\alpha = 1$ (tức là $m = n$), cận dưới là $2n - \frac{1}{2} \lg n + O(1)$, nên cả hai cận đều có cùng bậc độ lớn nhưng hiệu số giữa chúng có thể lớn tùy ý. Khi $\alpha = 0.5$ (tức là $m = \frac{1}{2} n$), cận dưới là

$$\tfrac{3}{2} n \bigl( \lg 3 - \tfrac{2}{3} \bigr) + O(\log n),$$

bằng khoảng $\lg 3 - \frac{2}{3} \approx 0.918$ lần cận trên. Và khi $\alpha$ giảm xuống, hai cận này ngày càng rời xa nhau hơn, bởi vì thuật toán trộn tiêu chuẩn chủ yếu được thiết kế cho các tệp có $m \approx n$.

<!-- [Vol. 3 | Book Page 198 | PDF Page 209] -->

Khi $m = n$, bài toán trộn có một lời giải khá đơn giản; hóa ra chính cận *dưới* của $(4)$, chứ không phải cận trên, mới là phía thiếu chính xác. Định lý sau đây đã được khám phá độc lập bởi R. L. Graham và R. M. Karp vào khoảng năm 1968:

**Định lý M.** $M(m, m) = 2m - 1$, *với* $m \ge 1$.

*Chứng minh.* Xét bất kỳ thuật toán nào trộn $A_1 < \dots < A_m$ với $B_1 < \dots < B_m$. Khi nó so sánh $A_i:B_j$, hãy đi theo nhánh $A_i < B_j$ nếu $i < j$, và đi theo nhánh $A_i > B_j$ nếu $i \ge j$. Việc trộn cuối cùng phải kết thúc với cấu hình

$$B_1 < A_1 < B_2 < A_2 < \dots < B_m < A_m, \tag{5}$$

bởi vì cấu hình này tương thích với tất cả các nhánh đã đi theo. Và từng phép so sánh trong số $2m - 1$ phép so sánh

$$B_1:A_1, \quad A_1:B_2, \quad B_2:A_2, \quad \dots, \quad B_m:A_m$$

bắt buộc phải được thực hiện một cách tường minh, nếu không thì sẽ có ít nhất hai cấu hình tương thích với các sự kiện đã biết. Ví dụ, nếu $A_1$ chưa từng được so sánh với $B_2$, thì cấu hình

$$B_1 < B_2 < A_1 < A_2 < \dots < B_m < A_m$$

là không thể phân biệt được với $(5)$. $\blacksquare$

Một sửa đổi đơn giản của chứng minh này mang lại công thức song hành

$$M(m, m + 1) = 2m, \qquad \text{với } m \ge 0. \tag{6}$$

**Xây dựng các cận dưới.** Định lý M chỉ ra rằng cận dưới "lý thuyết thông tin" $(2)$ có thể cách xa giá trị thực tế một khoảng lớn tùy ý; như vậy kỹ thuật được dùng để chứng minh Định lý M cung cấp cho chúng ta một cách khác để khám phá các cận dưới. Một kỹ thuật chứng minh như vậy thường được xem như việc tạo ra một *đối thủ* (adversary), một thực thể tinh quái luôn tìm cách làm cho các thuật toán chạy chậm lại. Khi một thuật toán trộn quyết định so sánh $A_i:B_j$, đối thủ sẽ định đoạt số phận của phép so sánh đó sao cho ép thuật toán phải đi xuống con đường khó khăn hơn. Nếu ta có thể phát minh ra một đối thủ thích hợp, như trong chứng minh của Định lý M, ta có thể đảm bảo rằng mọi thuật toán trộn hợp lệ đều sẽ phải thực hiện khá nhiều phép so sánh.

Chúng ta sẽ sử dụng các *đối thủ có ràng buộc* (constrained adversaries), mà quyền năng của chúng bị giới hạn liên quan đến kết quả của một số phép so sánh nhất định. Một phương pháp trộn chịu sự chi phối của một đối thủ có ràng buộc không hề biết về các ràng buộc đó, nên nó vẫn phải thực hiện các phép so sánh cần thiết mặc dù kết quả của chúng đã được định đoạt trước. Ví dụ, trong chứng minh của chúng ta cho Định lý M, ta đã ràng buộc tất cả các kết quả bởi điều kiện $(5)$, thế nhưng thuật toán trộn không thể tận dụng sự kiện đó để né tránh bất kỳ phép so sánh nào.

Các ràng buộc mà ta sẽ sử dụng trong phần thảo luận dưới đây áp dụng cho hai đầu bên trái và bên phải của các tệp. Các ràng buộc bên trái được ký hiệu bởi

$$\begin{aligned}
.\quad &\text{(nghĩa là không có ràng buộc bên trái)}, \\
\backslash\quad &\text{(nghĩa là mọi kết quả phải tương thích với } A_1 < B_1\text{)}, \\
/\quad &\text{(nghĩa là mọi kết quả phải tương thích với } A_1 > B_1\text{)};
\end{aligned}$$

<!-- [Vol. 3 | Book Page 199 | PDF Page 210] -->

tương tự, các ràng buộc bên phải được ký hiệu bởi

$$\begin{aligned}
.\quad &\text{(nghĩa là không có ràng buộc bên phải)}, \\
\backslash\quad &\text{(nghĩa là mọi kết quả phải tương thích với } A_m < B_n\text{)}, \\
/\quad &\text{(nghĩa là mọi kết quả phải tương thích với } A_m > B_n\text{)}.
\end{aligned}$$

Có chín loại đối thủ, được ký hiệu bởi $\lambda M \rho$, trong đó $\lambda$ là một ràng buộc bên trái và $\rho$ là một ràng buộc bên phải. Ví dụ, một đối thủ $\backslash M \backslash$ bắt buộc phải nói rằng $A_1 < B_j$ và $A_i < B_n$; một đối thủ $.M.$ là không bị ràng buộc. Đối với các giá trị nhỏ của $m$ và $n$, các đối thủ có ràng buộc thuộc một số loại nhất định là bất khả thi; khi $m = 1$ hiển nhiên ta không thể có một đối thủ $\backslash M /$.

Bây giờ chúng ta hãy xây dựng một đối thủ khá phức tạp, nhưng vô cùng lợi hại, cho bài toán trộn. Không phải lúc nào nó cũng tạo ra kết quả tối ưu, nhưng nó mang lại các cận dưới bao quát được rất nhiều trường hợp thú vị. Cho $m$, $n$, cùng các ràng buộc bên trái và bên phải $\lambda$ và $\rho$, giả sử đối thủ được hỏi phần tử nào lớn hơn giữa $A_i$ và $B_j$. Sáu chiến lược có thể được sử dụng để quy bài toán về các trường hợp có $m + n$ nhỏ hơn:

*Chiến lược* $\text{A}(k, l)$, với $i \le k \le m$ và $1 \le l \le j$. Nói rằng $A_i < B_j$, và yêu cầu các thao tác tiếp theo phải trộn $\{A_1, \dots, A_k\}$ với $\{B_1, \dots, B_{l-1}\}$ và trộn $\{A_{k+1}, \dots, A_m\}$ với $\{B_l, \dots, B_n\}$. Như vậy các phép so sánh tương lai $A_p:B_q$ sẽ cho kết quả $A_p < B_q$ nếu $p \le k$ và $q \ge l$; $A_p > B_q$ nếu $p > k$ và $q < l$; chúng sẽ được xử lý bởi một đối thủ $(k, l-1, \lambda, .)$ nếu $p \le k$ và $q < l$; chúng sẽ được xử lý bởi một đối thủ $(m-k, n+1-l, ., \rho)$ nếu $p > k$ và $q \ge l$.

*Chiến lược* $\text{B}(k, l)$, với $i \le k \le m$ và $1 \le l < j$. Nói rằng $A_i < B_j$, và yêu cầu các thao tác tiếp theo phải trộn $\{A_1, \dots, A_k\}$ với $\{B_1, \dots, B_l\}$ và trộn $\{A_{k+1}, \dots, A_m\}$ với $\{B_l, \dots, B_n\}$, quy định thêm rằng $A_k < B_l < A_{k+1}$. (Lưu ý rằng $B_l$ xuất hiện trong cả hai danh sách cần được trộn. Điều kiện $A_k < B_l < A_{k+1}$ đảm bảo rằng việc trộn nhóm này không cung cấp thông tin nào có thể giúp ích cho việc trộn nhóm kia.) Như vậy các phép so sánh tương lai $A_p:B_q$ sẽ cho kết quả $A_p < B_q$ nếu $p \le k$ và $q \ge l$; $A_p > B_q$ nếu $p > k$ và $q \le l$; chúng sẽ được xử lý bởi một đối thủ $(k, l, \lambda, \backslash)$ nếu $p \le k$ và $q \le l$; bởi một đối thủ $(m-k, n+1-l, /, \rho)$ nếu $p > k$ và $q \ge l$.

*Chiến lược* $\text{C}(k, l)$, với $i < k \le m$ và $1 \le l \le j$. Nói rằng $A_i < B_j$, và yêu cầu các thao tác tiếp theo phải trộn $\{A_1, \dots, A_k\}$ với $\{B_1, \dots, B_{l-1}\}$ và trộn $\{A_k, \dots, A_m\}$ với $\{B_l, \dots, B_n\}$, quy định thêm rằng $B_{l-1} < A_k < B_l$. (Tương tự với Chiến lược B, hoán đổi vai trò của $A$ và $B$.)

*Chiến lược* $\text{A}'(k, l)$, với $1 \le k \le i$ và $j \le l \le n$. Nói rằng $A_i > B_j$, và yêu cầu trộn $\{A_1, \dots, A_{k-1}\}$ với $\{B_1, \dots, B_l\}$ và trộn $\{A_k, \dots, A_m\}$ với $\{B_{l+1}, \dots, B_n\}$. (Tương tự với Chiến lược A.)

*Chiến lược* $\text{B}'(k, l)$, với $1 \le k \le i$ và $j < l \le n$. Nói rằng $A_i > B_j$, và yêu cầu trộn $\{A_1, \dots, A_{k-1}\}$ với $\{B_1, \dots, B_l\}$ và trộn $\{A_k, \dots, A_m\}$ với $\{B_l, \dots, B_n\}$, chịu ràng buộc $A_{k-1} < B_l < A_k$. (Tương tự với Chiến lược B.)

*Chiến lược* $\text{C}'(k, l)$, với $1 \le k < i$ và $j \le l \le n$. Nói rằng $A_i > B_j$, và yêu cầu trộn $\{A_1, \dots, A_k\}$ với $\{B_1, \dots, B_l\}$ và trộn $\{A_k, \dots, A_m\}$ với $\{B_{l+1}, \dots, B_n\}$, chịu ràng buộc $B_l < A_k < B_{l+1}$. (Tương tự với Chiến lược C.)

<!-- [Vol. 3 | Book Page 200 | PDF Page 211] -->

Do các ràng buộc, các chiến lược ở trên không thể được sử dụng trong một số trường hợp được tóm tắt tại đây:

$$\begin{array}{lc}
\qquad \text{Chiến lược} & \text{Phải được lược bỏ khi} \\[4pt]
\text{A}(k, 1),\; \text{B}(k, 1),\; \text{C}(k, 1) & \lambda = / \\
\text{A}'(1, l),\; \text{B}'(1, l),\; \text{C}'(1, l) & \lambda = \backslash \\
\text{A}(m, l),\; \text{B}(m, l),\; \text{C}(m, l) & \rho = / \\
\text{A}'(k, n),\; \text{B}'(k, n),\; \text{C}'(k, n) & \rho = \backslash
\end{array}$$

Gọi $\lambda M \rho(m, n)$ là cận dưới lớn nhất cho phép trộn có thể thu được bởi một đối thủ thuộc lớp vừa mô tả ở trên. Mỗi chiến lược, khi có thể áp dụng được, sẽ cung cấp cho ta một bất đẳng thức liên hệ chín hàm số này, khi phép so sánh đầu tiên là $A_i:B_j$, cụ thể là:

$$\begin{aligned}
\text{A}(k, l){:}\quad \lambda M \rho(m, n) &\ge 1 + \lambda M .(k, l - 1) + .M \rho(m - k, n + 1 - l); \\
\text{B}(k, l){:}\quad \lambda M \rho(m, n) &\ge 1 + \lambda M \backslash(k, l) + / M \rho(m - k, n + 1 - l); \\
\text{C}(k, l){:}\quad \lambda M \rho(m, n) &\ge 1 + \lambda M /(k, l - 1) + \backslash M \rho(m + 1 - k, n + 1 - l); \\
\text{A}'(k, l){:}\quad \lambda M \rho(m, n) &\ge 1 + \lambda M .(k - 1, l) + .M \rho(m + 1 - k, n - l); \\
\text{B}'(k, l){:}\quad \lambda M \rho(m, n) &\ge 1 + \lambda M \backslash(k - 1, l) + / M \rho(m + 1 - k, n + 1 - l); \\
\text{C}'(k, l){:}\quad \lambda M \rho(m, n) &\ge 1 + \lambda M /(k, l) + \backslash M \rho(m + 1 - k, n - l).
\end{aligned}$$

Với $i$ và $j$ cố định, đối thủ sẽ áp dụng một chiến lược làm cực đại hóa cận dưới được cho bởi tất cả các vế phải khả dĩ, khi $k$ và $l$ nằm trong các phạm vi được cho phép bởi $i$ và $j$. Sau đó ta định nghĩa $\lambda M \rho(m, n)$ là giá trị cực tiểu của các cận dưới này lấy trên $1 \le i \le m$ và $1 \le j \le n$. Khi $m$ hoặc $n$ bằng không, $\lambda M \rho(m, n)$ bằng không.

Ví dụ, hãy xét trường hợp $m = 2$ và $n = 3$, và giả sử rằng đối thủ của chúng ta không bị ràng buộc. Nếu phép so sánh đầu tiên là $A_1:B_1$, đối thủ có thể áp dụng chiến lược $\text{A}'(1, 1)$, đòi hỏi thêm $.M.(0, 1) + .M.(2, 2) = 3$ phép so sánh nữa. Nếu phép so sánh đầu tiên là $A_1:B_3$, đối thủ có thể áp dụng chiến lược $\text{B}(1, 2)$, đòi hỏi thêm $.M\backslash(1, 2) + /M.(1, 2) = 4$ phép so sánh nữa. Bất kể phép so sánh $A_i:B_j$ nào được thực hiện đầu tiên, đối thủ đều có thể đảm bảo rằng phải thực hiện thêm ít nhất ba phép so sánh nữa. Do đó $.M.(2, 3) = 4$.

Không dễ để thực hiện các tính toán này bằng tay, nhưng một máy tính có thể nghiền ra các bảng giá trị của các hàm $\lambda M \rho$ khá nhanh chóng. Có những tính chất đối xứng hiển nhiên, chẳng hạn như

$$/M.(m, n) = .M\backslash(m, n) = \backslash M.(n, m) = .M/(n, m), \tag{7}$$

nhờ đó ta có thể rút gọn chín hàm số xuống chỉ còn bốn hàm,

$$.M.(m, n), \qquad /M.(m, n), \qquad /M\backslash(m, n), \qquad \text{và} \qquad /M/(m, n).$$

Bảng 1 hiển thị các giá trị thu được với mọi $m, n \le 10$; đối thủ trộn của chúng ta đã được định nghĩa theo cách sao cho

$$.M.(m, n) \le M(m, n) \qquad \text{với mọi} \qquad m, n \ge 0. \tag{8}$$

<!-- [Vol. 3 | Book Page 201 | PDF Page 212] -->

**Bảng 1**
CÁC CẬN DƯỚI CHO PHÉP TRỘN, TỪ "ĐỐI THỦ"

$$\begin{array}{r|rrrrrrrrrr|c|rrrrrrrrrr|l}
\multicolumn{11}{c}{.M.(m, n)} & & \multicolumn{10}{c}{/M.(m, n)} & \\
& 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & n & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & \\
\hline
1 & 1 & 2 & 2 & 3 & 3 & 3 & 3 & 4 & 4 & 4 & & 1 & 2 & 2 & 3 & 3 & 3 & 3 & 4 & 4 & 4 & 1 \\
2 & 2 & 3 & 4 & 5 & 5 & 6 & 6 & 6 & 7 & 7 & & 1 & 3 & 4 & 4 & 5 & 5 & 6 & 6 & 7 & 7 & 2 \\
3 & 2 & 4 & 5 & 6 & 7 & 7 & 8 & 8 & 9 & 9 & & 1 & 3 & 5 & 6 & 7 & 7 & 8 & 8 & 9 & 9 & 3 \\
4 & 3 & 5 & 6 & 7 & 8 & 9 & 10 & 10 & 11 & 11 & & 1 & 4 & 5 & 7 & 8 & 9 & 9 & 10 & 10 & 11 & 4 \\
5 & 3 & 5 & 7 & 8 & 9 & 10 & 11 & 12 & 12 & 13 & & 1 & 4 & 6 & 8 & 9 & 10 & 11 & 12 & 12 & 13 & 5 \\
6 & 3 & 6 & 7 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & & 1 & 4 & 6 & 8 & 10 & 11 & 12 & 13 & 14 & 14 & 6 \\
7 & 3 & 6 & 8 & 10 & 11 & 12 & 13 & 14 & 15 & 16 & & 1 & 4 & 7 & 9 & 10 & 12 & 13 & 14 & 15 & 16 & 7 \\
8 & 4 & 6 & 8 & 10 & 12 & 13 & 14 & 15 & 16 & 17 & & 1 & 5 & 7 & 9 & 11 & 13 & 14 & 15 & 16 & 17 & 8 \\
9 & 4 & 7 & 9 & 11 & 12 & 14 & 15 & 16 & 17 & 18 & & 1 & 5 & 8 & 10 & 11 & 13 & 15 & 16 & 17 & 18 & 9 \\
10 & 4 & 7 & 9 & 11 & 13 & 15 & 16 & 17 & 18 & 19 & & 1 & 5 & 8 & 10 & 12 & 14 & 15 & 17 & 18 & 19 & 10 \\
\multicolumn{1}{c}{m} & \multicolumn{10}{c}{/M\backslash(m, n)} & & \multicolumn{10}{c}{/M/(m, n)} & \multicolumn{1}{c}{m} \\
1 & -\infty & 2 & 2 & 3 & 3 & 3 & 3 & 4 & 4 & 4 & & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 & 1 \\
2 & -\infty & 2 & 4 & 4 & 5 & 5 & 6 & 6 & 7 & 7 & & 1 & 3 & 3 & 4 & 4 & 4 & 4 & 5 & 5 & 5 & 2 \\
3 & -\infty & 2 & 4 & 6 & 6 & 7 & 8 & 8 & 8 & 9 & & 1 & 3 & 5 & 5 & 6 & 6 & 7 & 7 & 8 & 8 & 3 \\
4 & -\infty & 2 & 5 & 6 & 8 & 8 & 9 & 10 & 10 & 11 & & 1 & 4 & 5 & 7 & 7 & 8 & 9 & 9 & 9 & 10 & 4 \\
5 & -\infty & 2 & 5 & 7 & 8 & 10 & 10 & 11 & 12 & 13 & & 1 & 4 & 6 & 7 & 9 & 9 & 10 & 11 & 11 & 12 & 5 \\
6 & -\infty & 2 & 5 & 7 & 9 & 10 & 12 & 13 & 14 & 14 & & 1 & 4 & 6 & 8 & 9 & 11 & 11 & 12 & 13 & 14 & 6 \\
7 & -\infty & 2 & 5 & 8 & 10 & 11 & 12 & 14 & 15 & 16 & & 1 & 4 & 7 & 9 & 10 & 11 & 13 & 14 & 15 & 15 & 7 \\
8 & -\infty & 2 & 6 & 8 & 10 & 12 & 13 & 15 & 16 & 17 & & 1 & 5 & 7 & 9 & 11 & 12 & 14 & 15 & 16 & 17 & 8 \\
9 & -\infty & 2 & 6 & 9 & 10 & 12 & 14 & 16 & 17 & 18 & & 1 & 5 & 8 & 9 & 11 & 13 & 15 & 16 & 17 & 18 & 9 \\
10 & -\infty & 2 & 6 & 9 & 11 & 13 & 15 & 16 & 18 & 19 & & 1 & 5 & 8 & 10 & 12 & 14 & 15 & 17 & 18 & 19 & 10 \\
\hline
& 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & n & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 &
\end{array}$$

Hệ thức này bao hàm cả Định lý M như một trường hợp đặc biệt, bởi vì đối thủ của chúng ta sẽ sử dụng chiến lược đơn giản của định lý đó khi $|m - n| \le 1$.

Bây giờ chúng ta hãy xét một số hệ thức đơn giản được thỏa mãn bởi hàm $M$:

$$\begin{aligned}
M(m, n) &= M(n, m); \tag{9} \\
M(m, n) &\le M(m, n + 1); \tag{10} \\
M(k + m, n) &\le M(k, n) + M(m, n); \tag{11} \\
M(m, n) &\le \max\bigl(M(m, n - 1) + 1,\, M(m - 1, n) + 1\bigr), \quad \text{với } m \ge 1,\, n \ge 1; \tag{12} \\
M(m, n) &\le \max\bigl(M(m, n - 2) + 1,\, M(m - 1, n) + 2\bigr), \quad \text{với } m \ge 1,\, n \ge 2. \tag{13}
\end{aligned}$$

Hệ thức $(12)$ xuất phát từ thủ tục trộn thông thường, nếu đầu tiên ta so sánh $A_1:B_1$. Hệ thức $(13)$ được suy ra một cách tương tự, bằng cách so sánh $A_1:B_2$ đầu tiên; nếu $A_1 > B_2$, ta cần thêm $M(m, n - 2)$ phép so sánh nữa, nhưng nếu $A_1 < B_2$, ta có thể chèn $A_1$ vào vị trí thích hợp của nó rồi trộn $\{A_2, \dots, A_m\}$ với $\{B_1, \dots, B_n\}$. Tổng quát hóa lên, ta có thể thấy rằng nếu $m \ge 1$ và $n \ge k$ thì ta có

$$M(m, n) \le \max\bigl(M(m, n - k) + 1,\, M(m - 1, n) + 1 + \lceil \lg k \rceil\bigr), \tag{14}$$

bằng cách so sánh $A_1:B_k$ đầu tiên và sử dụng tìm kiếm nhị phân nếu $A_1 < B_k$.

Hóa ra là $M(m, n) = .M.(m, n)$ với mọi $m, n \le 10$, nên Bảng 1 thực sự cung cấp các giá trị tối ưu cho phép trộn. Điều này có thể được chứng minh bằng cách sử dụng $(9)$–$(14)$ kết hợp với các phép dựng đặc biệt cho $(m, n) = (2, 8)$, $(3, 6)$, và $(5, 9)$ được cho trong các bài tập 8, 9, và 10.

<!-- [Vol. 3 | Book Page 202 | PDF Page 213] -->

Mặt khác, không phải lúc nào đối thủ của chúng ta cũng đưa ra được các cận dưới tốt nhất có thể; ví dụ đơn giản nhất là $m = 3$, $n = 11$, khi $.M.(3, 11) = 9$ nhưng $M(3, 11) = 10$. Để thấy đối thủ đã "thất bại" ở đâu trong trường hợp này, ta phải nghiên cứu lý do đằng sau các quyết định của nó. Xem xét kỹ hơn cho thấy nếu $(i, j) \ne (2, 6)$, đối thủ có thể tìm được một chiến lược đòi hỏi $10$ phép so sánh; nhưng khi $(i, j) = (2, 6)$, không có chiến lược nào vượt qua được Chiến lược $\text{A}(2, 4)$, dẫn đến cận dưới $1 + .M.(2, 3) + .M.(1, 8) = 9$. Việc kết thúc bằng cách trộn $\{A_1, A_2\}$ với $\{B_1, B_2, B_3\}$ và trộn $\{A_3\}$ với $\{B_4, \dots, B_{11}\}$ là điều kiện cần nhưng chưa đủ, nên cận dưới không đạt được độ chặt trong trường hợp này.

Tương tự, có thể chỉ ra rằng $.M.(2, 38) = 10$ trong khi $M(2, 38) = 11$, vì vậy đối thủ của chúng ta thậm chí còn chưa đủ mạnh để giải quyết trọn vẹn trường hợp $m = 2$. Nhưng có một lớp vô hạn các giá trị mà ở đó nó tỏ ra xuất sắc:

**Định lý K.**

$$\begin{aligned}
M(m, m + 2) &= 2m + 1 \qquad \text{với } m \ge 2; \\
M(m, m + 3) &= 2m + 2 \qquad \text{với } m \ge 4; \\
M(m, m + 4) &= 2m + 3 \qquad \text{với } m \ge 6.
\end{aligned}$$

*Chứng minh.* Trên thực tế ta có thể chứng minh kết quả khi thay $M$ bởi $.M.$; đối với các giá trị $m$ nhỏ, kết quả đã thu được bằng máy tính, nên ta có thể giả sử rằng $m$ đủ lớn. Ta cũng có thể giả sử rằng phép so sánh đầu tiên là $A_i:B_j$ trong đó $i \le \lceil m/2 \rceil$. Nếu $j \le i$ ta sử dụng chiến lược $\text{A}'(i, i)$, thu được

$$.M.(m, m + d) \ge 1 + .M.(i - 1, i) + .M.(m + 1 - i, m + d - i) = 2m + d - 1$$

bằng quy nạp theo $d$, với $d \le 4$. Nếu $j > i$ ta sử dụng chiến lược $\text{A}(i, i + 1)$, thu được

$$.M.(m, m + d) \ge 1 + .M.(i, i) + .M.(m - i, m + d - i) = 2m + d - 1$$

bằng quy nạp theo $m$. $\blacksquare$

Hai phần đầu của Định lý K đã thu được bởi F. Hwang và S. Lin vào năm 1969. Paul Stockmeyer và Frances Yao vài năm sau đó đã chỉ ra rằng quy luật hiển hiện trong ba công thức này đúng trong trường hợp tổng quát, cụ thể là các cận dưới được suy ra từ các chiến lược đối thủ ở trên đủ để thiết lập các giá trị $M(m, m + d) = 2m + d - 1$ với $m \ge 2d - 2$. [*SICOMP* **9** (1980), 85–90.]

**Các cận trên (Upper bounds).** Bây giờ chúng ta hãy xét các cận *trên* cho $M(m, n)$; các cận trên tốt tương ứng với các thuật toán trộn hiệu quả.

Khi $m = 1$, bài toán trộn tương đương với bài toán chèn, và có $n + 1$ vị trí mà $A_1$ có thể rơi vào giữa $B_1, \dots, B_n$. Đối với trường hợp này, dễ thấy rằng *bất kỳ* cây nhị phân mở rộng nào có $n + 1$ nút ngoài đều là cây của một phương pháp trộn nào đó! (Xem bài tập 2.) Do đó ta có thể chọn một cây nhị phân tối ưu, hiện thực hóa cận dưới lý thuyết thông tin

$$1 + \lfloor \lg n \rfloor = M(1, n) = \lceil \lg(n + 1) \rceil. \tag{15}$$

Tìm kiếm nhị phân (Mục 6.2.1), tất nhiên, là một cách đơn giản để đạt được giá trị này.

Trường hợp $m = 2$ cực kỳ thú vị, nhưng khó hơn đáng kể. Nó đã được giải quyết hoàn toàn bởi R. L. Graham, F. K. Hwang, và S. Lin (xem các bài tập

<!-- [Vol. 3 | Book Page 203 | PDF Page 214] -->

11, 12, và 13), những người đã chứng minh công thức tổng quát

$$M(2, n) = \bigl\lceil \lg \tfrac{7}{12}(n + 1) \bigr\rceil + \bigl\lceil \lg \tfrac{14}{17}(n + 1) \bigr\rceil. \tag{16}$$

Ta đã thấy rằng thủ tục trộn thông thường là tối ưu khi $m = n$, trong khi thủ tục tìm kiếm nhị phân khá khác biệt lại tối ưu khi $m = 1$. Điều chúng ta cần là một phương pháp trung gian kết hợp thuật toán trộn thông thường với tìm kiếm nhị phân theo cách sao cho những đặc tính tốt nhất của cả hai đều được giữ lại. Công thức $(14)$ gợi ý thuật toán sau đây, của F. K. Hwang và S. Lin [*SICOMP* **1** (1972), 31–39]:

**Thuật toán H** (*Trộn nhị phân — Binary merging*).

- **H1.** Nếu $m$ hoặc $n$ bằng không, dừng lại. Ngược lại, nếu $m > n$, đặt $t \leftarrow \lfloor \lg(m/n) \rfloor$ và chuyển tới bước H4. Ngược lại đặt $t \leftarrow \lfloor \lg(n/m) \rfloor$.
- **H2.** So sánh $A_m:B_{n+1-2^t}$. Nếu $A_m$ nhỏ hơn, đặt $n \leftarrow n - 2^t$ và quay lại bước H1.
- **H3.** Sử dụng tìm kiếm nhị phân (đòi hỏi đúng $t$ phép so sánh nữa), chèn $A_m$ vào vị trí thích hợp của nó trong $\{B_{n+1-2^t}, \dots, B_n\}$. Nếu $k$ là chỉ số lớn nhất sao cho $B_k < A_m$, đặt $m \leftarrow m - 1$ và $n \leftarrow k$. Quay lại H1.
- **H4.** (Các bước H4 và H5 giống như H2 và H3, hoán đổi vai trò của $m$ và $n$, $A$ và $B$.) Nếu $B_n < A_{m+1-2^t}$, đặt $m \leftarrow m - 2^t$ và quay lại bước H1.
- **H5.** Chèn $B_n$ vào vị trí thích hợp của nó giữa các phần tử $A$. Nếu $k$ là chỉ số lớn nhất sao cho $A_k < B_n$, đặt $m \leftarrow k$ và $n \leftarrow n - 1$. Quay lại H1. $\blacksquare$

Để làm ví dụ cho thuật toán này, Bảng 2 minh họa quá trình trộn ba khóa $\{087, 503, 512\}$ với mười ba khóa $\{061, 154, \dots, 908\}$; cần tám phép so sánh trong ví dụ này. Các phần tử được so sánh ở mỗi bước được in đậm.

**Bảng 2**
VÍ DỤ VỀ TRỘN NHỊ PHÂN (BINARY MERGING)

$$\begin{array}{ccc|ccccccccccccc}
\multicolumn{3}{c|}{A} & \multicolumn{10}{c|}{B} & \multicolumn{3}{c}{\text{Đầu ra (Output)}} \\
\hline
087 & 503 & \mathbf{512} & 061 & 154 & 170 & 275 & 426 & 509 & 612 & 653 & 677 & \mathbf{703} & 765 & 897 & \multicolumn{1}{c|}{908} \\
\cline{13-16}
087 & 503 & \mathbf{512} & 061 & 154 & 170 & 275 & 426 & 509 & 612 & \mathbf{653} & \multicolumn{1}{c|}{677} & 703 & 765 & 897 & 908 \\
\cline{11-12}
087 & 503 & \mathbf{512} & 061 & 154 & 170 & 275 & 426 & \mathbf{509} & \multicolumn{1}{c|}{612} & 653 & 677 & 703 & 765 & 897 & 908 \\
087 & 503 & \mathbf{512} & 061 & 154 & 170 & 275 & 426 & 509 & \multicolumn{1}{c|}{\mathbf{612}} & 653 & 677 & 703 & 765 & 897 & 908 \\
\cline{10-10}
087 & \mathbf{503} & & 061 & 154 & 170 & 275 & \mathbf{426} & \multicolumn{1}{c|}{509} & 512 & 612 & 653 & 677 & 703 & 765 & 897\;\;908 \\
087 & \mathbf{503} & & 061 & 154 & 170 & 275 & 426 & \multicolumn{1}{c|}{\mathbf{509}} & 512 & 612 & 653 & 677 & 703 & 765 & 897\;\;908 \\
\cline{9-9}
\mathbf{087} & & & 061 & \mathbf{154} & 170 & 275 & \multicolumn{1}{c|}{426} & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765\;\;897\;\;908 \\
\cline{6-8}
\mathbf{087} & & & \multicolumn{1}{c|}{\mathbf{061}} & 154 & 170 & 275 & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703 & 765\;\;897\;\;908 \\
\cline{5-5}
& & & \multicolumn{1}{c|}{061} & 087 & 154 & 170 & 275 & 426 & 503 & 509 & 512 & 612 & 653 & 677 & 703\;\;765\;\;897\;\;908 \\
\hline
\end{array}$$

Gọi $H(m, n)$ là số phép so sánh tối đa được yêu cầu bởi thuật toán của Hwang và Lin. Để tính $H(m, n)$, ta có thể giả sử rằng $k = n$ ở bước H3 và $k = m$ ở bước H5, bởi vì ta sẽ chứng minh rằng $H(m - 1, n) \le H(m - 1, n + 1)$

<!-- [Vol. 3 | Book Page 204 | PDF Page 215] -->

với mọi $n \ge m - 1$ bằng quy nạp theo $m$. Như vậy khi $m \le n$ ta có

$$H(m, n) = \max\bigl(M(m, n - 2^t) + 1,\, H(m - 1, n) + t + 1\bigr), \tag{17}$$

với $2^t m \le n < 2^{t+1} m$. Thay $n$ bởi $2n + \epsilon$, với $\epsilon = 0$ hoặc $1$, để nhận được

$$H(m, 2n + \epsilon) = \max\bigl(H(m, 2n + \epsilon - 2^{t+1}) + 1,\, H(m - 1, 2n + \epsilon) + t + 2\bigr),$$

với $2^t m \le n < 2^{t+1} m$; và suy ra bằng quy nạp theo $n$ rằng

$$H(m, 2n + \epsilon) = H(m, n) + m, \qquad \text{với } m \le n \text{ và } \epsilon = 0 \text{ hoặc } 1. \tag{18}$$

Cũng dễ thấy rằng $H(m, n) = m + n - 1$ khi $m \le n < 2m$; do đó áp dụng lặp đi lặp lại $(18)$ sẽ mang lại công thức tổng quát

$$H(m, n) = m + \lfloor n / 2^t \rfloor - 1 + tm, \qquad \text{với} \quad m \le n, \quad t = \lfloor \lg(n/m) \rfloor. \tag{19}$$

Điều này hàm ý rằng $H(m, n) \le H(m, n + 1)$ với mọi $n \ge m$, xác nhận giả thuyết quy nạp của chúng ta về bước H3.

Đặt $m = \alpha n$ và $\theta = \lg(n/m) - t$ cho ta

$$H(\alpha n, n) = \alpha n \bigl(1 + 2^\theta - \theta - \lg \alpha\bigr) + O(1), \tag{20}$$

khi $n \to \infty$. Ta biết theo Phương trình 5.3.1–$(36)$ rằng $1.9139 < 1 + 2^\theta - \theta \le 2$; do đó $(20)$ có thể được đem so sánh với cận dưới lý thuyết thông tin $(3)$. Hwang và Lin đã chứng minh (xem bài tập 17) rằng

$$H(m, n) < \left\lceil \lg \binom{m + n}{m} \right\rceil + \min(m, n). \tag{21}$$

Thuật toán trộn nhị phân Hwang–Lin không phải lúc nào cũng cho kết quả tối ưu, nhưng nó có ưu điểm lớn là có thể được lập trình khá dễ dàng. Nó suy biến thành "tìm kiếm nhị phân lệch tâm" (uncentered binary search) khi $m = 1$, và suy biến thành thủ tục trộn thông thường khi $m \approx n$, nên nó đại diện cho một sự thỏa hiệp tuyệt vời giữa hai phương pháp đó. Hơn nữa, nó *thực sự* tối ưu trong nhiều trường hợp (xem bài tập 16). Các thuật toán cải tiến đã được tìm ra bởi F. K. Hwang và D. N. Deutsch, *JACM* **20** (1973), 148–159; G. K. Manacher, *JACM* **26** (1979), 434–440; và đáng chú ý nhất là bởi C. Christen, *FOCS* **19** (1978), 259–266. Thủ tục trộn của Christen, được gọi là *kiểm-tra-tiến-chèn-lùi* (forward-testing-backward-insertion), tiết kiệm được khoảng $m/3$ phép so sánh so với Thuật toán H khi $n/m \to \infty$. Hơn thế nữa, thủ tục của Christen đạt tới cận dưới $.M.(m, n) = \lfloor (11m + n - 3)/4 \rfloor$ khi $5m - 3 \le n \le 7m + 2[m\text{ chẵn}]$; do đó nó tối ưu trong những trường hợp như vậy (và, đáng kinh ngạc thay, cận dưới đối thủ của chúng ta cũng tối ưu).

Công thức $(18)$ gợi ý rằng bản thân hàm $M$ có thể thỏa mãn

$$M(m, n) \le M(m, \lfloor n/2 \rfloor) + m. \tag{22}$$

Điều này thực sự đúng (xem bài tập 19). Các bảng giá trị của $M(m, n)$ gợi ý một số hệ thức hợp lý khác, chẳng hạn như

$$\begin{aligned}
M(m + 1, n) \ge 1 + M(m, n) &\ge M(m, n + 1), \qquad \text{với } m \le n; \tag{23} \\
M(m + 1, n + 1) &\ge 2 + M(m, n); \tag{24}
\end{aligned}$$

nhưng hiện chưa biết phép chứng minh nào cho các bất đẳng thức này.

<!-- [Vol. 3 | Book Page 205 | PDF Page 216] -->

### BÀI TẬP (EXERCISES)

**1.** $[15]$ Tìm một hệ thức thú vị giữa $M(m, n)$ và hàm $S$ được định nghĩa trong Mục 5.3.1. [*Gợi ý:* Xét $S(m + n)$.]

**► 2.** $[22]$ Khi $m = 1$, mọi thuật toán trộn không có các phép so sánh dư thừa đều xác định một cây nhị phân mở rộng có $\binom{m+n}{m} = n + 1$ nút ngoài. Chứng minh rằng, ngược lại, mọi cây nhị phân mở rộng có $n + 1$ nút ngoài đều tương ứng với một thuật toán trộn nào đó với $m = 1$.

**3.** $[M24]$ Chứng minh rằng $.M.(1, n) = M(1, n)$ với mọi $n$.

**4.** $[M42]$ Liệu $.M.(m, n) \ge \bigl\lceil \lg \binom{m+n}{m} \bigr\rceil$ có đúng với mọi $m$ và $n$ không?

**5.** $[M30]$ Chứng minh rằng $.M.(m, n) \le .M\backslash(m, n + 1)$.

**6.** $[M26]$ Chứng minh đã nêu của Định lý K đòi hỏi phải kiểm tra rất nhiều trường hợp bằng máy tính. Làm thế nào để có thể giảm mạnh số lượng các trường hợp như vậy?

**7.** $[21]$ Chứng minh $(11)$.

**► 8.** $[24]$ Chứng minh rằng $M(2, 8) \le 6$, bằng cách tìm một thuật toán trộn hai phần tử với tám phần tử khác chỉ sử dụng nhiều nhất sáu phép so sánh.

**9.** $[27]$ Chứng minh rằng ba phần tử có thể được trộn với sáu phần tử trong nhiều nhất bảy bước.

**10.** $[33]$ Chứng minh rằng năm phần tử có thể được trộn với chín phần tử trong nhiều nhất mười hai bước. [*Gợi ý:* Kinh nghiệm làm việc với đối thủ gợi ý nên so sánh $A_1:B_2$ đầu tiên, sau đó thử $A_5:B_8$ nếu $A_1 < B_2$.]

**11.** $[M40]$ (F. Hwang, S. Lin.) Đặt $g_{2k} = \bigl\lfloor 2^k \frac{17}{14} \bigr\rfloor$, $g_{2k+1} = \bigl\lfloor 2^k \frac{12}{7} \bigr\rfloor$, với $k \ge 0$, sao cho $(g_0, g_1, g_2, \dots) = (1, 1, 2, 3, 4, 6, 9, 13, 19, 27, 38, 54, 77, \dots)$. Chứng minh rằng cần nhiều hơn $t$ phép so sánh để trộn hai phần tử với $g_t$ phần tử trong trường hợp xấu nhất; nhưng hai phần tử có thể được trộn với $g_t - 1$ phần tử trong nhiều nhất $t$ bước. [*Gợi ý:* Chỉ ra rằng nếu $n = g_t$ hoặc $n = g_t - 1$ và nếu ta muốn trộn $\{A_1, A_2\}$ với $\{B_1, B_2, \dots, B_n\}$ trong $t$ phép so sánh, ta không thể làm tốt hơn việc so sánh $A_2:B_{g_{t-1}}$ ở bước đầu tiên.]

**12.** $[M21]$ Gọi $R_n(i, j)$ là số phép so sánh ít nhất cần thiết để sắp xếp các đối tượng phân biệt $\{\alpha, \beta, X_1, \dots, X_n\}$, cho biết các quan hệ

$$\alpha < \beta, \qquad X_1 < X_2 < \dots < X_n, \qquad \alpha < X_{i+1}, \qquad \beta > X_{n-j}.$$

(Điều kiện $\alpha < X_{i+1}$ hoặc $\beta > X_{n-j}$ trở nên tầm thường khi $i \ge n$ hoặc $j \ge n$. Do đó $R_n(n, n) = M(2, n)$.)

Rõ ràng, $R_n(0, 0) = 0$. Chứng minh rằng

$$\begin{aligned}
R_n(i, j) = 1 + \min\Bigl(
&\min_{1 \le k \le i} \max\bigl(R_n(k - 1, j),\, R_{n-k}(i - k, j)\bigr), \\
&\min_{1 \le k \le j} \max\bigl(R_n(i, k - 1),\, R_{n-k}(i, j - k)\bigr)
\Bigr)
\end{aligned}$$

với $0 \le i \le n$, $0 \le j \le n$, $i + j > 0$.

**13.** $[M42]$ (R. L. Graham.) Chỉ ra rằng nghiệm của hệ thức truy hồi trong bài tập 12 có thể được biểu diễn như sau. Định nghĩa hàm $G(x)$, với $0 < x < \infty$, theo các quy tắc

$$G(x) = \begin{cases}
1, & \text{nếu } 0 < x \le \frac{5}{7}; \\
\frac{1}{2} + \frac{1}{8} G(8x - 5), & \text{nếu } \frac{5}{7} < x \le \frac{3}{4}; \\
\frac{1}{2} G(2x - 1), & \text{nếu } \frac{3}{4} < x \le 1; \\
0, & \text{nếu } 1 < x < \infty.
\end{cases}$$

<!-- [Vol. 3 | Book Page 206 | PDF Page 217] -->

(Xem Hình 38.) Vì $R_n(i, j) = R_n(j, i)$ và vì $R_n(0, j) = M(1, j)$, ta có thể giả sử rằng $1 \le i \le j \le n$. Đặt $p = \lfloor \lg i \rfloor$, $q = \lfloor \lg j \rfloor$, $r = \lfloor \lg n \rfloor$, và đặt $t = n - 2^r + 1$. Khi đó

$$R_n(i, j) = p + q + S_n(i, j) + T_n(i, j),$$

trong đó $S_n$ và $T_n$ là các hàm chỉ nhận giá trị $0$ hoặc $1$:

$$\begin{aligned}
S_n(i, j) &= 1 \qquad \text{khi và chỉ khi} \qquad q < r \text{ hoặc } (i - 2^p \ge u \text{ và } j - 2^r \ge u), \\
T_n(i, j) &= 1 \qquad \text{khi và chỉ khi} \qquad p < r \text{ hoặc } \bigl(t > \tfrac{6}{7} 2^{r-2} \text{ và } i - 2^r \ge v\bigr),
\end{aligned}$$

trong đó $u = 2^p G(t / 2^p)$ và $v = 2^{r-2} G(t / 2^{r-2})$.

(Đây có lẽ là hệ thức truy hồi đáng gờm nhất từng được giải!)

![Hình 38. Hàm của Graham (xem bài tập 13).](../../assets/vol3/fig_05_38_grahams_function.png)

**Hình 38.** Hàm của Graham (xem bài tập 13).

**14.** $[41]$ (F. K. Hwang.) Đặt $h_{3k} = \bigl\lfloor \frac{43}{28} 2^k \bigr\rfloor - 1$, $h_{3k+1} = h_{3k} + 3 \cdot 2^{k-3}$, $h_{3k+2} = \bigl\lfloor \frac{17}{7} 2^k - \frac{6}{7} \bigr\rfloor$ với $k \ge 3$, và định nghĩa các giá trị đầu sao cho

$$(h_0, h_1, h_2, \dots) = (1, 1, 2, 2, 3, 4, 5, 7, 9, 11, 14, 18, 23, 29, 38, 48, 60, 76, \dots).$$

Chứng minh rằng $M(3, h_t) > t$ và $M(3, h_t - 1) \le t$ với mọi $t$, qua đó xác lập các giá trị chính xác của $M(3, n)$ với mọi $n$.

**15.** $[12]$ Bước H1 của thuật toán trộn nhị phân có thể đòi hỏi việc tính biểu thức $\lfloor \lg(n/m) \rfloor$, với $n \ge m$. Hãy giải thích cách tính giá trị này một cách dễ dàng mà không cần phép chia hay tính lôgarit.

**16.** $[18]$ Với những giá trị nào của $m$ và $n$ thì thuật toán trộn nhị phân của Hwang và Lin là tối ưu, xét trong phạm vi $1 \le m \le n \le 10$?

**17.** $[M25]$ Chứng minh $(21)$. [*Gợi ý:* Bất đẳng thức này không chặt lắm.]

**18.** $[M40]$ Nghiên cứu số phép so sánh *trung bình* được sử dụng bởi phép trộn nhị phân.

**► 19.** $[23]$ Chứng minh rằng hàm $M$ thỏa mãn $(22)$.

**20.** $[20]$ Chỉ ra rằng nếu $M(m, n + 1) \le M(m + 1, n)$ với mọi $m \le n$, thì $M(m, n + 1) \le 1 + M(m, n)$ với mọi $m \le n$.

**21.** $[M47]$ Chứng minh hoặc bác bỏ $(23)$ và $(24)$.

<!-- [Vol. 3 | Book Page 207 | PDF Page 218] -->

**22.** $[M43]$ Nghiên cứu số phép so sánh *trung bình* tối thiểu cần thiết để trộn $m$ phần tử với $n$ phần tử.

**23.** $[M31]$ (E. Reingold.) Giả sử $\{A_1, \dots, A_n\}$ và $\{B_1, \dots, B_n\}$ là hai tập hợp chứa $n$ phần tử mỗi tập. Xét một thuật toán cố gắng kiểm tra *tính bằng nhau* của hai tập hợp này chỉ bằng cách thực hiện các phép so sánh bằng nhau giữa các phần tử. Như vậy, thuật toán đặt ra các câu hỏi có dạng "$A_i = B_j$ phải không?" cho một số chỉ số $i$ và $j$ nhất định, và nó rẽ nhánh tùy thuộc vào câu trả lời.

Bằng cách định nghĩa một đối thủ thích hợp, hãy chứng minh rằng bất kỳ thuật toán nào như vậy đều phải thực hiện ít nhất $\frac{1}{2} n(n + 1)$ phép so sánh trong trường hợp xấu nhất của nó.

**24.** $[22]$ (E. L. Lawler.) Số phép so sánh tối đa cần thiết bởi thuật toán sau đây để trộn $m$ phần tử với $n \ge m$ phần tử là bao nhiêu? "Đặt $t \leftarrow \lfloor \lg(n/m) \rfloor$ và sử dụng Thuật toán 5.2.4M để trộn $A_1, A_2, \dots, A_m$ với $B_{2^t}, B_{2 \cdot 2^t}, \dots, B_{q \cdot 2^t}$, trong đó $q = \lfloor n / 2^t \rfloor$. Sau đó chèn từng phần tử $A_j$ vào vị trí thích hợp của nó giữa các phần tử $B_k$."

**► 25.** $[25]$ Giả sử $(x_{ij})$ là một ma trận $m \times n$ có các hàng và các cột không giảm: $x_{ij} \le x_{(i+1)j}$ với $1 \le i < m$ và $x_{ij} \le x_{i(j+1)}$ với $1 \le j < n$. Chỉ ra rằng $M(m, n)$ là số phép so sánh tối thiểu cần thiết để xác định xem một số $x$ cho trước có hiện diện trong ma trận hay không, nếu tất cả các phép so sánh đều diễn ra giữa $x$ và một phần tử nào đó của ma trận.
