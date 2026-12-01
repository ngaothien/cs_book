<!-- [Vol. 3 | Book Page 207 | PDF Page 218] -->

### \*5.3.3. Lựa chọn với số phép so sánh tối thiểu

Một lớp các bài toán thú vị tương tự nảy sinh khi chúng ta tìm kiếm các thủ tục tốt nhất có thể để chọn ra phần tử lớn thứ $t$ trong số $n$ phần tử.

Lịch sử của câu hỏi này bắt nguồn từ bài tiểu luận hài hước (nhưng nghiêm túc) của Mục sư C. L. Dodgson về các giải đấu quần vợt trên sân cỏ, xuất hiện trên tờ *St. James's Gazette*, ngày 1 tháng 8 năm 1883, trang 5–6. Dodgson — người tất nhiên được biết đến nhiều hơn với bút danh Lewis Carroll — đã trăn trở về cách thức bất công mà các giải thưởng được trao trong các giải đấu quần vợt. Chẳng hạn, hãy xét Hình 39, biểu diễn một "giải đấu loại trực tiếp" (knockout tournament) điển hình giữa 32 vận động viên được đánh nhãn *01*, *02*, ..., *32*. Trong trận chung kết, vận động viên *01* đánh bại vận động viên *05*, nên rõ ràng vận động viên *01* là nhà vô địch và xứng đáng nhận giải nhất. Sự bất công nảy sinh bởi vì vận động viên *05* thường nhận được giải nhì, mặc dù một người khác hoàn toàn có thể mới là người giỏi thứ hai. Bạn có thể giành giải nhì ngay cả khi bạn kém hơn một nửa số vận động viên trong cuộc thi! Thực tế, như Dodgson đã nhận xét, vận động viên giỏi thứ hai chỉ giành được giải nhì khi và chỉ khi nhà vô địch và người giỏi thứ hai ban đầu nằm ở hai nửa đối diện của nhánh đấu; điều này xảy ra với xác suất $2^{n-1}/(2^n - 1)$, khi có $2^n$ đối thủ, vì vậy người không xứng đáng sẽ nhận giải nhì trong gần một nửa số trường hợp. Nếu những người thua ở vòng bán kết (các vận động viên *25* và *17* trong Hình 39) thi đấu tranh giải ba, thì khả năng người giỏi thứ ba nhận được giải ba là cực kỳ thấp.

Do đó, Dodgson đã bắt tay vào thiết kế một giải đấu xác định đúng những vận động viên giỏi thứ hai và thứ ba thực sự, với giả định về một thứ hạng có tính bắc cầu. (Nói cách khác, nếu vận động viên $A$ thắng vận động viên $B$ và $B$ thắng $C$, Dodgson giả định rằng $A$ sẽ thắng $C$.) Ông đã nghĩ ra một thủ tục trong đó những người thua cuộc được phép thi đấu thêm các trận nữa cho đến khi biết chắc chắn rằng họ kém hơn ba vận động viên khác. Một ví dụ về sơ đồ của Dodgson xuất hiện trong Hình 40, đây là một giải đấu bổ sung được tổ chức kết hợp với Hình 39. Ông cố gắng ghép cặp những vận động viên có thành tích tương đương ở các vòng trước; ông cũng cố gắng tránh các trận đấu mà cả hai

<!-- [Vol. 3 | Book Page 208 | PDF Page 219] -->

vận động viên đều đã bị đánh bại bởi cùng một người. Trong ví dụ cụ thể này, *16* thua *11* và *13* thua *12* ở Vòng 1; sau khi *13* thắng *16* ở vòng thứ hai, ta có thể loại *16*, người mà giờ đây đã được biết là kém hơn *11*, *12*, và *13*. Ở Vòng 3, Dodgson không cho phép *19* đấu với *21*, vì cả hai đều đã bị *18* đánh bại và ta không thể tự động loại người thua trong cặp đấu *19* gặp *21*.

![Hình 39. Một giải đấu loại trực tiếp với 32 vận động viên.](../../assets/vol3/fig_05_39_knockout_tournament.png)

**Hình 39.** Một giải đấu loại trực tiếp với 32 vận động viên.

Sẽ thật tuyệt nếu có thể báo cáo rằng giải đấu của Lewis Carroll hóa ra lại là tối ưu, nhưng tiếc thay điều đó không đúng. Mục nhật ký ngày 23 tháng 7 năm 1883 của ông ghi rằng ông đã soạn bài tiểu luận trong khoảng sáu giờ, và ông cảm thấy "hiện giờ chúng ta đã ở quá muộn trong mùa giải [quần vợt] nên thà bài viết được đăng sớm còn hơn là được viết cho thật hay." Thủ tục của ông thực hiện nhiều phép so sánh hơn mức cần thiết, và nó không được phát biểu đủ chính xác để đạt chuẩn một thuật toán. Mặt khác, nó có một số khía cạnh khá thú vị dưới góc độ tính toán song song. Và nó dường như là một kế hoạch tuyệt vời cho một giải đấu quần vợt, bởi vì ông đã lồng vào đó một số hiệu ứng kịch tính; chẳng hạn, ông quy định rằng hai vận động viên vào chung kết sẽ nghỉ thi đấu ở vòng 5, để rồi chơi một trận kéo dài trong suốt vòng 6 và vòng 7. Nhưng các giám đốc giải đấu có lẽ đã cho rằng đề xuất này quá rạch ròi về mặt logic, và vì thế hệ thống của Carroll hình như chưa bao giờ được thử nghiệm. Thay vào đó, một phương pháp "chọn hạt giống" (seeding) được sử dụng để giữ cho những vận động viên được cho là giỏi nhất nằm ở các nhánh khác nhau của cây thi đấu.

![Hình 40. Giải đấu quần vợt sân cỏ của Lewis Carroll (được thi đấu kết hợp với Hình 39).](../../assets/vol3/fig_05_40_carroll_tournament.png)

**Hình 40.** Giải đấu quần vợt sân cỏ của Lewis Carroll (được thi đấu kết hợp với Hình 39).

<!-- [Vol. 3 | Book Page 209 | PDF Page 220] -->

Trong một xê-mi-na toán học niên khóa 1929–1930, Hugo Steinhaus đã đặt ra bài toán tìm số trận đấu quần vợt *tối thiểu* cần thiết để xác định các vận động viên giỏi nhất và giỏi thứ hai trong một giải đấu, khi có tổng cộng $n \ge 2$ vận động viên. J. Schreier [*Mathesis Polska* **7** (1932), 154–160] đã đưa ra một thủ tục đòi hỏi nhiều nhất là $n - 2 + \lceil \lg n \rceil$ trận đấu, sử dụng một phương pháp về cơ bản giống như hai giai đoạn đầu tiên trong cái mà chúng ta đã gọi là sắp xếp chọn trên cây (tree selection sorting, xem Mục 5.2.3, Hình 23), đồng thời tránh các phép so sánh dư thừa liên quan đến $-\infty$. Schreier cũng khẳng định rằng $n - 2 + \lceil \lg n \rceil$ là tốt nhất có thể, nhưng phép chứng minh của ông không chính xác, và một nỗ lực chứng minh khác của J. Słupecki [*Colloquium Mathematicum* **2** (1951), 286–290] cũng vậy. Ba mươi hai năm trôi qua trước khi một phép chứng minh đúng đắn, mặc dù khá phức tạp, cuối cùng được công bố bởi S. S. Kislitsyn [*Sibirskiĭ Mat. Zhurnal* **5** (1964), 557–564].

Gọi $V_t(n)$ là số phép so sánh tối thiểu cần thiết để xác định phần tử lớn thứ $t$ trong số $n$ phần tử, với $1 \le t \le n$, và gọi $W_t(n)$ là số phép so sánh tối thiểu cần thiết để xác định toàn bộ phần tử lớn nhất, lớn thứ hai, ..., và lớn thứ $t$. Do tính đối xứng, ta có

$$V_t(n) = V_{n+1-t}(n), \tag{1}$$

và hiển nhiên là

$$\begin{aligned}
V_1(n) &= W_1(n), \tag{2} \\
V_t(n) &\le W_t(n), \tag{3} \\
W_n(n) &= W_{n-1}(n) = S(n). \tag{4}
\end{aligned}$$

Chúng ta đã nhận thấy trong Bổ đề 5.2.3M rằng

$$V_1(n) = n - 1. \tag{5}$$

Thực ra, có một phép chứng minh đơn giản đến kinh ngạc cho sự kiện này, bởi vì tất cả mọi người trong một giải đấu ngoại trừ nhà vô địch đều phải thua ít nhất một trận! Bằng cách mở rộng ý tưởng này và sử dụng một "đối thủ" (adversary) như trong Mục 5.3.2, chúng ta có thể chứng minh định lý Schreier–Kislitsyn mà không gặp nhiều khó khăn:

**Định lý S.** $V_2(n) = W_2(n) = n - 2 + \lceil \lg n \rceil$, *với* $n \ge 2$.

*Chứng minh.* Giả sử rằng $n$ vận động viên đã tham gia vào một giải đấu xác định được vận động viên giỏi thứ hai bằng một thủ tục cho trước nào đó, và gọi $a_j$ là số vận động viên đã thua từ $j$ trận trở lên. Khi đó tổng số trận đấu đã diễn ra là $a_1 + a_2 + a_3 + \dots$. Chúng ta không thể xác định vận động viên giỏi thứ hai mà không xác định luôn cả nhà vô địch (xem bài tập 2), vì vậy lập luận trước đó của chúng ta cho thấy $a_1 = n - 1$. Để hoàn tất phép chứng minh, ta sẽ chỉ ra rằng luôn tồn tại một dãy kết quả của các trận đấu làm cho $a_2 \ge \lceil \lg n \rceil - 1$.

Giả sử rằng vào cuối giải đấu, nhà vô địch đã thi đấu (và đánh bại) $p$ vận động viên; một trong số này là người giỏi thứ hai, và những người còn lại hẳn phải thua ít nhất một lần khác nữa, do đó $a_2 \ge p - 1$. Vì vậy, chúng ta có thể hoàn tất phép chứng minh bằng cách xây dựng một đối thủ quyết định kết quả của các trận đấu sao cho nhà vô địch buộc phải thi đấu với ít nhất $\lceil \lg n \rceil$ người khác.

Hãy để đối thủ tuyên bố $A$ giỏi hơn $B$ nếu $A$ trước đó chưa từng thua và $B$ đã thua ít nhất một lần, hoặc nếu cả hai đều bất bại và $B$ đã thắng ít

<!-- [Vol. 3 | Book Page 210 | PDF Page 221] -->

trận hơn $A$ tại thời điểm đó. Trong các trường hợp khác, đối thủ có thể đưa ra một quyết định tùy ý miễn là nhất quán với một thứ tự bộ phận nào đó.

Hãy xét kết quả của một giải đấu hoàn chỉnh mà các trận đấu của nó đã được quyết định bởi một đối thủ như vậy. Ta nói rằng "$A$ áp đảo $B$" (supersedes) khi và chỉ khi $A = B$ hoặc $A$ áp đảo vận động viên đầu tiên đánh bại $B$. (Chỉ có trận thua đầu tiên của một vận động viên mới có ý nghĩa trong quan hệ này; các trận đấu tiếp theo của người thua cuộc đều bị bỏ qua. Theo cơ chế của đối thủ, bất kỳ vận động viên nào *lần đầu tiên* đánh bại một người khác thì trước đó phải là người bất bại.) Từ đó suy ra rằng một vận động viên thắng $p$ trận đầu tiên của mình sẽ áp đảo nhiều nhất là $2^p$ vận động viên dựa trên cơ sở $p$ cuộc đọ sức đó. (Điều này hiển nhiên đúng với $p = 0$, và với $p > 0$ thì trận đấu thứ $p$ là đấu với một người hoặc đã bị đánh bại trước đó hoặc áp đảo nhiều nhất $2^{p-1}$ vận động viên.) Do đó, nhà vô địch — người áp đảo tất cả mọi người — phải thi đấu ít nhất $\lceil \lg n \rceil$ trận. $\blacksquare$

Định lý S giải quyết trọn vẹn bài toán tìm vận động viên giỏi thứ hai, theo nghĩa cực tiểu hóa cực đại (minimax). Thực tế, bài tập 6 chỉ ra rằng có thể đưa ra một công thức đơn giản cho số phép so sánh tối thiểu cần thiết để tìm phần tử lớn thứ hai của một tập hợp khi một thứ tự bộ phận *tùy ý* của các phần tử đã được biết trước.

**Điều gì xảy ra nếu $t > 2$?** Trong bài báo được trích dẫn ở trên, Kislitsyn đã tiếp tục xem xét các giá trị lớn hơn của $t$, và chứng minh rằng

$$W_t(n) \le n - t + \sum_{n+1-t < j \le n} \lceil \lg j \rceil, \qquad \text{với } n \ge t. \tag{6}$$

Với $t = 1$ và $t = 2$, chúng ta đã thấy rằng dấu bằng thực sự xảy ra trong công thức này; với $t = 3$, nó có thể được cải thiện đôi chút (xem bài tập 21).

Chúng ta sẽ chứng minh định lý Kislitsyn bằng cách chỉ ra rằng $t$ giai đoạn đầu tiên của *lựa chọn trên cây* (tree selection) đòi hỏi nhiều nhất là $n - t + \sum_{n+1-t < j \le n} \lceil \lg j \rceil$ phép so sánh, nếu bỏ qua tất cả các phép so sánh có liên quan đến $-\infty$. Thật thú vị khi lưu ý rằng, theo công thức 5.3.1–$(3)$, vế phải của $(6)$ bằng $B(n)$ khi $t = n$, và cả khi $t = n - 1$; do đó lựa chọn trên cây và chèn nhị phân mang lại cùng một cận trên cho bài toán sắp xếp, mặc dù chúng là những phương pháp hoàn toàn khác nhau.

Gọi $\alpha$ là một cây nhị phân mở rộng có $n$ nút ngoài, và gọi $\pi$ là một hoán vị của $\{1, 2, \dots, n\}$. Đặt các phần tử của $\pi$ vào các nút ngoài, từ trái sang phải theo thứ tự đối xứng, và điền vào các nút trong theo quy tắc của một giải đấu loại trực tiếp giống như trong lựa chọn trên cây. Khi cây thu được trải qua các phép toán lựa chọn lặp đi lặp lại, nó xác định một dãy $c_{n-1} c_{n-2} \dots c_1$, trong đó $c_j$ là số phép so sánh cần thiết để đưa phần tử $j$ lên gốc của cây khi phần tử $j + 1$ đã được thay thế bởi $-\infty$. Ví dụ, nếu $\alpha$ là cây

![Cây nhị phân mở rộng của phương trình (7)](../../assets/vol3/eq_05_3_3_07_tree.png)

$$\tag{7}$$

<!-- [Vol. 3 | Book Page 211 | PDF Page 222] -->

và nếu $\pi = 5\ 3\ 1\ 4\ 2$, ta thu được các cây liên tiếp sau:

![Các cây loại trực tiếp liên tiếp cho \pi = 5 3 1 4 2](../../assets/vol3/fig_05_3_3_p211_trees.png)

Nếu $\pi$ là $3\ 1\ 5\ 4\ 2$, thì dãy $c_4 c_3 c_2 c_1$ sẽ là $2\ 1\ 1\ 0$. Không khó để nhận thấy rằng $c_1$ luôn luôn bằng $0$.

Gọi $\mu(\alpha, \pi)$ là đa tập hợp $\{c_{n-1}, c_{n-2}, \dots, c_1\}$ được xác định bởi $\alpha$ và $\pi$. Nếu

$$\alpha = \text{tree}(\alpha', \alpha'') \quad \Bigl(\text{gốc }\bigcirc\text{ với các cây con }\alpha'\text{ và }\alpha''\Bigr)$$

và nếu các phần tử $1$ và $2$ không cùng xuất hiện trong $\alpha'$ hoặc không cùng xuất hiện trong $\alpha''$, thì dễ thấy rằng

$$\mu(\alpha, \pi) = \bigl(\mu(\alpha', \pi') + 1\bigr) \uplus \bigl(\mu(\alpha'', \pi'') + 1\bigr) \uplus \{0\} \tag{8}$$

với các hoán vị thích hợp $\pi'$ và $\pi''$, trong đó $\mu + 1$ ký hiệu đa tập hợp thu được bằng cách cộng $1$ vào mỗi phần tử của $\mu$. (Xem bài tập 7.) Mặt khác, nếu các phần tử $1$ và $2$ cùng xuất hiện trong $\alpha'$, ta có

$$\mu(\alpha, \pi) = \bigl(\mu(\alpha', \pi') + \epsilon\bigr) \uplus \bigl(\mu(\alpha'', \pi'') + 1\bigr) \uplus \{0\},$$

trong đó $\mu + \epsilon$ ký hiệu một đa tập hợp thu được bằng cách cộng $1$ vào một số phần tử của $\mu$ và cộng $0$ vào các phần tử còn lại. Một công thức tương tự cũng đúng khi $1$ và $2$ cùng xuất hiện trong $\alpha''$. Ta nói rằng đa tập hợp $\mu_1$ *trội hơn* (dominates) $\mu_2$ nếu cả $\mu_1$ và $\mu_2$ đều chứa cùng một số lượng phần tử, và nếu phần tử lớn thứ $k$ của $\mu_1$ lớn hơn hoặc bằng phần tử lớn thứ $k$ của $\mu_2$ với mọi $k$; và ta định nghĩa $\mu(\alpha)$ là đa tập hợp trội $\mu(\alpha, \pi)$, lấy trên tất cả các hoán vị $\pi$, theo nghĩa là $\mu(\alpha)$ trội hơn $\mu(\alpha, \pi)$ với mọi $\pi$ và $\mu(\alpha) = \mu(\alpha, \pi)$ với một $\pi$ nào đó. Các công thức ở trên chỉ ra rằng

$$\mu(\square) = \emptyset, \qquad \mu\bigl(\text{tree}(\alpha', \alpha'')\bigr) = \bigl(\mu(\alpha') + 1\bigr) \uplus \bigl(\mu(\alpha'') + 1\bigr) \uplus \{0\}; \tag{9}$$

do đó $\mu(\alpha)$ *là đa tập hợp của tất cả các khoảng cách từ gốc đến các nút trong của* $\alpha$.

Độc giả nào đã theo dõi mạch suy nghĩ này giờ đây sẽ thấy rằng chúng ta đã sẵn sàng để chứng minh định lý Kislitsyn $(6)$. Thật vậy, $W_t(n)$ nhỏ hơn hoặc bằng $n - 1$ cộng với $t - 1$ phần tử lớn nhất của $\mu(\alpha)$, trong đó $\alpha$ là bất kỳ cây nào được sử dụng trong sắp xếp chọn trên cây. Ta có thể chọn $\alpha$ là cây nhị phân hoàn chỉnh có $n$ nút ngoài (xem Mục 2.3.4.5), khi đó

$$\begin{aligned}
\mu(\alpha) &= \bigl\{\lfloor \lg 1 \rfloor, \lfloor \lg 2 \rfloor, \dots, \lfloor \lg(n - 1) \rfloor\bigr\} \\
&= \bigl\{\lceil \lg 2 \rceil - 1, \lceil \lg 3 \rceil - 1, \dots, \lceil \lg n \rceil - 1\bigr\}.
\end{aligned} \tag{10}$$

Công thức $(6)$ được suy ra khi ta xét $t - 1$ phần tử lớn nhất của đa tập hợp này.

<!-- [Vol. 3 | Book Page 212 | PDF Page 223] -->

Định lý Kislitsyn cho một cận trên tốt đối với $W_t(n)$; ông nhận xét rằng $V_3(5) = 6 < W_3(5) = 7$, nhưng ông đã không thể tìm được một cận tốt hơn cho $V_t(n)$ so với cận của $W_t(n)$. A. Hadian và M. Sobel đã khám phá ra một cách để làm điều này bằng cách sử dụng *lựa chọn thay thế* (replacement selection) thay vì lựa chọn trên cây; công thức của họ [Univ. of Minnesota, Dept. of Statistics Report 121 (1969)],

$$V_t(n) \le n - t + (t - 1)\lceil \lg(n + 2 - t) \rceil, \qquad n \ge t, \tag{11}$$

tương tự như cận trên của Kislitsyn cho $W_t(n)$ trong $(6)$, ngoại trừ việc mỗi số hạng trong tổng đã được thay thế bởi số hạng nhỏ nhất.

Định lý $(11)$ của Hadian và Sobel có thể được chứng minh bằng cách sử dụng phép dựng sau đây: Trước hết, thiết lập một cây nhị phân cho một giải đấu loại trực tiếp trên $n - t + 2$ phần tử. (Việc này mất $n - t + 1$ phép so sánh.) Phần tử lớn nhất lớn hơn $n - t + 1$ phần tử khác, nên nó không thể là phần tử lớn thứ $t$. Hãy thay thế nó, tại vị trí nút ngoài mà nó xuất hiện trên cây, bằng một trong số $t - 2$ phần tử được giữ dự trữ, rồi tìm phần tử lớn nhất trong số $n - t + 2$ phần tử thu được; việc này đòi hỏi nhiều nhất là $\lceil \lg(n + 2 - t) \rceil$ phép so sánh, bởi vì ta chỉ cần tính toán lại một đường đi duy nhất trên cây. Lặp lại thao tác này tổng cộng $t - 2$ lần, cho mỗi phần tử được giữ dự trữ. Cuối cùng, thay thế phần tử hiện đang lớn nhất bằng $-\infty$, và xác định phần tử lớn nhất trong số $n + 1 - t$ phần tử còn lại; việc này đòi hỏi nhiều nhất $\lceil \lg(n + 2 - t) \rceil - 1$ phép so sánh, và nó đưa phần tử lớn thứ $t$ của tập hợp ban đầu lên gốc của cây. Cộng tổng số phép so sánh lại sẽ thu được $(11)$.

Trong hệ thức $(11)$, tất nhiên chúng ta nên thay $t$ bằng $n + 1 - t$ ở vế phải bất cứ khi nào $n + 1 - t$ mang lại giá trị tốt hơn (chẳng hạn như khi $n = 6$ và $t = 3$). Kỳ lạ thay, công thức này lại cho một cận nhỏ hơn đối với $V_7(13)$ so với cận cho $V_6(13)$. Cận trên trong $(11)$ là chính xác với $n \le 6$, nhưng khi $n$ và $t$ lớn lên thì có thể thu được những ước lượng tốt hơn nhiều cho $V_t(n)$.

Ví dụ, phương pháp thanh lịch sau đây (của David G. Doren) có thể được dùng để chỉ ra rằng $V_4(8) \le 12$. Gọi các phần tử là $X_1, \dots, X_8$; trước hết hãy so sánh $X_1:X_2$ và $X_3:X_4$ cùng hai phần tử thắng cuộc, và làm tương tự với $X_5:X_6$ và $X_7:X_8$ cùng hai phần tử thắng cuộc của chúng. Đánh nhãn lại các phần tử sao cho $X_1 < X_2 < X_4 > X_3$, $X_5 < X_6 < X_8 > X_7$, sau đó so sánh $X_2:X_6$; do tính đối xứng, giả sử rằng $X_2 < X_6$, để ta có cấu hình

![Tập sắp thứ tự bộ phận 1 của phương pháp Doren trên trang 212](../../assets/vol3/fig_05_3_3_p212_poset1.png)

(Lúc này $X_1$ và $X_8$ đã bị loại khỏi vòng cạnh tranh và ta phải tìm phần tử lớn thứ ba của $\{X_2, \dots, X_7\}$.) Hãy so sánh $X_2:X_7$, và loại bỏ phần tử nhỏ hơn; trong trường hợp xấu nhất, ta có $X_2 < X_7$ và ta phải tìm phần tử lớn thứ ba của

![Tập sắp thứ tự bộ phận 2 của phương pháp Doren trên trang 212](../../assets/vol3/fig_05_3_3_p212_poset2.png)

Việc này có thể được thực hiện trong $V_3(5) - 2 = 4$ bước nữa, bởi vì thủ tục của $(11)$ đạt được $V_3(5) = 6$ bắt đầu bằng cách so sánh hai cặp phần tử rời nhau.

<!-- [Vol. 3 | Book Page 213 | PDF Page 224] -->

**Bảng 1**
CÁC GIÁ TRỊ CỦA $V_t(n)$ VỚI $n$ NHỎ

$$\begin{array}{ccccccccccc}
n & V_1(n) & V_2(n) & V_3(n) & V_4(n) & V_5(n) & V_6(n) & V_7(n) & V_8(n) & V_9(n) & V_{10}(n) \\
\hline
1 & 0 \\
2 & 1 & 1 \\
3 & 2 & 3 & 2 \\
4 & 3 & 4 & 4 & 3 \\
5 & 4 & 6 & 6 & 6 & 4 \\
6 & 5 & 7 & 8 & 8 & 7 & 5 \\
7 & 6 & 8 & 10 & 10^* & 10 & 8 & 6 \\
8 & 7 & 9 & 11 & 12 & 12 & 11 & 9 & 7 \\
9 & 8 & 11 & 12 & 14 & 14^* & 14 & 12 & 11 & 8 \\
10 & 9 & 12 & 14^* & 15 & 16^{**} & 16^{**} & 15 & 14^* & 12 & 9 \\
\hline
\end{array}$$

- $^*$ Các bài tập 10–12 đưa ra các phép dựng cải thiện phương trình $(11)$ trong những trường hợp này.
- $^{**}$ Xem K. Noshita, *Trans. of the IECE of Japan* **E59**, 12 (December 1976), 17–18.

Những mẹo khác thuộc loại này có thể được sử dụng để tạo ra các kết quả thể hiện trong Bảng 1; cho đến nay vẫn chưa thấy rõ một phương pháp tổng quát nào. Các giá trị được liệt kê cho $V_4(9) = V_6(9)$ và $V_5(10) = V_6(10)$ đã được chứng minh là tối ưu vào năm 1996 bởi W. Gasarch, W. Kelly, và W. Pugh [*SIGACT News* **27**, 2 (June 1996), 88–96], bằng cách sử dụng tìm kiếm trên máy tính.

Một cận dưới khá tốt cho bài toán lựa chọn khi $t$ nhỏ đã được tìm ra bởi David G. Kirkpatrick [*JACM* **28** (1981), 150–165]: Nếu $2 \le t \le (n + 1)/2$, ta có

$$V_t(n) \ge n + t - 3 + \sum_{j=0}^{t-2} \left\lceil \lg \frac{n - t + 2}{t + j} \right\rceil. \tag{12}$$

Trong luận án Tiến sĩ của mình [U. of Toronto, 1974], Kirkpatrick cũng đã chứng minh rằng

$$V_3(n) \le n + 1 + \left\lceil \lg \frac{n - 1}{4} \right\rceil + \left\lceil \lg \frac{n - 1}{5} \right\rceil; \tag{13}$$

cận trên này khớp với cận dưới $(12)$ đối với $\lg \frac{5}{3} \approx 74\%$ tất cả các số nguyên $n$, và nó vượt quá $(12)$ nhiều nhất là $1$. Phân tích của Kirkpatrick khiến người ta tự nhiên phỏng đoán rằng dấu bằng xảy ra trong $(13)$ với mọi $n > 4$, nhưng Jutta Eusterbrock đã tìm ra phản ví dụ đầy bất ngờ $V_3(22) = 28$ [*Discrete Applied Math.* **41** (1993), 131–137]. Các cận dưới cải tiến cho những giá trị lớn hơn của $t$ đã được tìm ra bởi S. W. Bent và J. W. John (xem bài tập 26):

$$V_t(n) \ge n + m - 2\lceil \sqrt{m} \rceil, \qquad m = 2 + \left\lceil \lg \biggl( \binom{n}{t} \Big/ (n + 1 - t) \biggr) \right\rceil. \tag{14}$$

Công thức này đặc biệt chứng minh rằng

$$V_{\alpha n}(n) \ge \left( 1 + \alpha \lg \frac{1}{\alpha} + (1 - \alpha) \lg \frac{1}{1 - \alpha} \right) n + O(\sqrt{n}). \tag{15}$$

<!-- [Vol. 3 | Book Page 214 | PDF Page 225] -->

**Một phương pháp tuyến tính.** Khi $n$ lẻ và $t = \lceil n/2 \rceil$, phần tử lớn thứ $t$ (và cũng là nhỏ thứ $t$) được gọi là phần tử trung vị (median). Theo $(11)$, chúng ta có thể tìm trung vị của $n$ phần tử trong $\approx \frac{1}{2} n \lg n$ phép so sánh; nhưng tốc độ này chỉ nhanh gấp khoảng hai lần so với sắp xếp, mặc dù thông tin mà chúng ta yêu cầu ít hơn rất nhiều. Trong suốt nhiều năm, những nỗ lực phối hợp đã được nhiều người thực hiện nhằm tìm kiếm một cải tiến vượt qua $(11)$ khi $t$ và $n$ lớn. Cuối cùng vào năm 1971, Manuel Blum đã khám phá ra một phương pháp chỉ cần $O(n \log \log n)$ bước. Cách tiếp cận bài toán của Blum đã gợi mở một lớp kỹ thuật mới, dẫn đến phép dựng sau đây của R. Rivest và R. Tarjan [*J. Comp. and Sys. Sci.* **7** (1973), 448–461]:

**Định lý L.** $V_t(n) \le 15n - 163$ *với* $1 \le t \le n$, *khi* $n > 32$.

*Chứng minh.* Định lý là tầm thường khi $n$ nhỏ, bởi vì $V_t(n) \le S(n) \le 10n \le 15n - 163$ với $32 < n \le 2^{10}$. Bằng cách thêm vào nhiều nhất 13 phần tử giả $-\infty$, ta có thể giả sử rằng $n = 7(2q + 1)$ với số nguyên $q \ge 73$ nào đó. Phương pháp sau đây giờ có thể được dùng để chọn phần tử lớn thứ $t$:

- **Bước 1.** Chia các phần tử thành $2q + 1$ nhóm, mỗi nhóm gồm bảy phần tử, và sắp xếp từng nhóm. Việc này mất nhiều nhất $13(2q + 1)$ phép so sánh.
- **Bước 2.** Tìm trung vị của $2q + 1$ phần tử trung vị thu được ở Bước 1, và gọi nó là $x$. Bằng quy nạp theo $q$, việc này mất nhiều nhất $V_{q+1}(2q + 1) \le 30q - 148$ phép so sánh.
- **Bước 3.** $n - 1$ phần tử khác $x$ giờ đây đã được phân hoạch thành ba tập hợp (xem Hình 41):
  - $4q + 3$ phần tử đã biết là lớn hơn $x$ (Miền B);
  - $4q + 3$ phần tử đã biết là nhỏ hơn $x$ (Miền C);
  - $6q$ phần tử chưa rõ quan hệ với $x$ (Các miền A và D).

Bằng cách thực hiện thêm $4q$ phép so sánh bổ sung, ta có thể biết chính xác những phần tử nào trong các miền A và D là nhỏ hơn $x$. (Trước tiên ta kiểm tra $x$ với phần tử ở giữa của mỗi bộ ba.)

- **Bước 4.** Bây giờ ta đã tìm được $r$ phần tử lớn hơn $x$ và $n - 1 - r$ phần tử nhỏ hơn $x$, với một số $r$ nào đó. Nếu $t = r + 1$, thì $x$ chính là đáp số; nếu $t < r + 1$, ta cần tìm phần tử lớn thứ $t$ trong số $r$ phần tử lớn; và nếu $t > r + 1$, ta cần tìm phần tử lớn thứ $(t - 1 - r)$ trong số $n - 1 - r$ phần tử nhỏ. Điểm mấu chốt là cả $r$ và $n - 1 - r$ đều nhỏ hơn hoặc bằng $10q + 3$ (kích thước của các miền A và D, cộng với B hoặc C). Do đó, bằng quy nạp theo $q$, bước này đòi hỏi nhiều nhất là $15(10q + 3) - 163$ phép so sánh.

Tổng số phép so sánh lên tới nhiều nhất là

$$13(2q + 1) + 30q - 148 + 4q + 15(10q + 3) - 163 = 15(14q - 6) - 163.$$

Vì chúng ta bắt đầu với ít nhất $14q - 6$ phần tử, nên phép chứng minh được hoàn tất. $\blacksquare$

Định lý L chỉ ra rằng việc lựa chọn luôn có thể được thực hiện trong thời gian tuyến tính, cụ thể là $V_t(n) = O(n)$. Tất nhiên, phương pháp được sử dụng trong phép chứng minh này khá thô, vì nó vứt bỏ những thông tin hữu ích ở Bước 4. Việc nghiên cứu sâu hơn bài toán này

<!-- [Vol. 3 | Book Page 215 | PDF Page 226] -->

![Hình 41. Thuật toán lựa chọn của Rivest và Tarjan (q = 4).](../../assets/vol3/fig_05_41_rivest_tarjan.png)

**Hình 41.** Thuật toán lựa chọn của Rivest và Tarjan ($q = 4$).

đã dẫn đến những cận sắc nét hơn nhiều; chẳng hạn, A. Schönhage, M. Paterson, và N. Pippenger [*J. Comp. Sys. Sci.* **13** (1976), 184–199] đã chứng minh rằng số phép so sánh tối đa cần thiết để tìm trung vị nhiều nhất là $3n + O(n \log n)^{3/4}$. Xem bài tập 23 để biết một cận dưới và các tài liệu tham khảo về những kết quả gần đây hơn.

**Số phép so sánh trung bình.** Thay vì cực tiểu hóa số phép so sánh *tối đa*, ta có thể yêu cầu một thuật toán cực tiểu hóa số phép so sánh *trung bình*, với giả định thứ tự ngẫu nhiên. Như thường lệ, bài toán cực tiểu hóa trung bình (minimean) khó hơn đáng kể so với bài toán cực tiểu hóa cực đại (minimax); thật vậy, bài toán minimean hiện vẫn chưa có lời giải ngay cả trong trường hợp $t = 2$. Claude Picard đã đề cập đến bài toán này trong cuốn sách *Théorie des Questionnaires* (1965) của ông, và một cuộc khảo sát sâu rộng đã được thực hiện bởi Milton Sobel [Univ. of Minnesota, Dept. of Statistics Reports 113 and 114 (November 1968); *Revue Française d'Automatique, Informatique et Recherche Opérationnelle* **6**, R-3 (December 1972), 23–68].

Sobel đã xây dựng thủ tục trong Hình 42, tìm phần tử lớn thứ hai trong sáu phần tử chỉ với trung bình $6\frac{1}{2}$ phép so sánh. Trong trường hợp xấu nhất, cần đến $8$ phép so sánh, và con số này tệ hơn $V_2(6) = 7$; thực tế, một cuộc tìm kiếm vét cạn bằng máy tính của D. Hoey đã chỉ ra rằng thủ tục tốt nhất cho bài toán này, nếu bị giới hạn ở tối đa $7$ phép so sánh, sẽ sử dụng trung bình $6\frac{26}{45}$ phép so sánh. Như vậy, không một thủ tục nào tìm phần tử lớn thứ hai của sáu phần tử có thể đồng thời tối ưu theo cả hai nghĩa minimax và minimean.

Gọi $\bar{V}_t(n)$ là số phép so sánh trung bình tối thiểu cần thiết để tìm phần tử lớn thứ $t$ của $n$ phần tử. Bảng 2 cho thấy các giá trị chính xác với $n$ nhỏ, được tính toán bởi D. Hoey.

R. W. Floyd vào năm 1970 đã khám phá ra rằng trung vị của $n$ phần tử có thể được tìm thấy chỉ với trung bình $\frac{3}{2} n + O(n^{2/3} \log n)$ phép so sánh. Ông và R. L. Rivest đã tinh chỉnh phương pháp này vài năm sau đó và xây dựng một thuật toán thanh lịch để chứng minh rằng

$$\bar{V}_t(n) \le n + \min(t, n - t) + O\bigl(\sqrt{n \log n}\bigr). \tag{16}$$

(Xem các bài tập 13 và 24.)

<!-- [Vol. 3 | Book Page 216 | PDF Page 227] -->

![Hình 42. Một thủ tục chọn phần tử lớn thứ hai của {X_1, X_2, X_3, X_4, X_5, X_6}, sử dụng trung bình 6 1/2 phép so sánh.](../../assets/vol3/fig_05_42_sobel_v2_6.png)

**Hình 42.** Một thủ tục chọn phần tử lớn thứ hai của $\{X_1, X_2, X_3, X_4, X_5, X_6\}$, sử dụng trung bình $6\frac{1}{2}$ phép so sánh. Mỗi nhánh "đối xứng" (symmetrical) đều giống hệt với nhánh anh em của nó, với tên gọi được hoán vị theo một cách thích hợp nào đó. Các nút ngoài chứa "$j\ k$" khi biết $X_j$ là phần tử lớn thứ hai và $X_k$ là phần tử lớn nhất; số hoán vị dẫn đến một nút như vậy xuất hiện ngay bên dưới nút đó.

Sử dụng một cách tiếp cận khác, dựa trên sự tổng quát hóa một trong các phép dựng của Sobel cho $t = 2$, David W. Matula [Washington Univ. Tech. Report AMCS-73-9 (1973)] đã chỉ ra rằng

$$\bar{V}_t(n) \le n + t \lceil \lg t \rceil (11 + \ln \ln n). \tag{17}$$

Như vậy, với $t$ cố định, khối lượng công việc trung bình có thể được giảm xuống còn $n + O(\log \log n)$ phép so sánh. Một cận dưới thanh lịch cho $\bar{V}_t(n)$ xuất hiện trong bài tập 25.

Các bài toán sắp xếp và lựa chọn là những trường hợp đặc biệt của bài toán tổng quát hơn nhiều: tìm một hoán vị của $n$ phần tử cho trước sao cho nhất quán với một thứ tự bộ phận cho trước. A. C. Yao [*SICOMP* **18** (1989), 679–689] đã chỉ ra rằng, nếu thứ tự bộ phận được xác định bởi một đồ thị có hướng không chu trình (acyclic digraph) $G$ trên $n$ đỉnh với $k$ thành phần liên thông, thì số phép so sánh tối thiểu cần thiết để giải quyết các bài toán như vậy luôn là $\Theta\bigl(\lg(n! / T(G)) + n - k\bigr)$, trong cả trường hợp xấu nhất lẫn trường hợp trung bình, trong đó $T(G)$ là tổng số hoán vị nhất quán với thứ tự bộ phận đó (số cách sắp xếp tôpô của $G$).

### BÀI TẬP

**1.** $[15]$ Trong giải đấu của Lewis Carroll (Hình 39 và 40), tại sao vận động viên *13* lại bị loại mặc dù đã giành chiến thắng ở Vòng 3?

<!-- [Vol. 3 | Book Page 217 | PDF Page 228] -->

**Bảng 2**
SỐ PHÉP SO SÁNH TRUNG BÌNH TỐI THIỂU CHO LỰA CHỌN

$$\begin{array}{cccccccc}
n & \bar{V}_1(n) & \bar{V}_2(n) & \bar{V}_3(n) & \bar{V}_4(n) & \bar{V}_5(n) & \bar{V}_6(n) & \bar{V}_7(n) \\
\hline
1 & 0 \\
2 & 1 & 1 \\
3 & 2 & 2\frac{2}{3} & 2 \\
4 & 3 & 4 & 4 & 3 \\
5 & 4 & 5\frac{4}{15} & 5\frac{13}{15} & 5\frac{4}{15} & 4 \\
6 & 5 & 6\frac{1}{2} & 7\frac{7}{18} & 7\frac{7}{18} & 6\frac{1}{2} & 5 \\
7 & 6 & 7\frac{149}{210} & 8\frac{509}{630} & 9\frac{32}{105} & 8\frac{509}{630} & 7\frac{149}{210} & 6 \\
\hline
\end{array}$$

**► 2.** $[M25]$ Chứng minh rằng sau khi ta đã tìm được phần tử lớn thứ $t$ trong số $n$ phần tử bằng một dãy các phép so sánh, ta cũng biết được $t - 1$ phần tử nào lớn hơn nó, và $n - t$ phần tử nào nhỏ hơn nó.

**3.** $[20]$ Chứng minh rằng $V_t(n) > V_t(n - 1)$ và $W_t(n) > W_t(n - 1)$, với $1 \le t < n$.

**► 4.** $[M25]$ (F. Fussenegger và H. N. Gabow.) Chứng minh rằng $W_t(n) \ge n - t + \lceil \lg n^{\underline{t-1}} \rceil$.

**5.** $[10]$ Chứng minh rằng $W_3(n) \le V_3(n) + 1$.

**► 6.** $[M26]$ (R. W. Floyd.) Cho $n$ phần tử phân biệt $\{X_1, \dots, X_n\}$ và một tập hợp các quan hệ $X_i < X_j$ đối với một số cặp $(i, j)$ nhất định, ta muốn tìm phần tử lớn thứ hai. Nếu ta biết rằng $X_i < X_j$ và $X_i < X_k$ với $j \ne k$, thì $X_i$ không thể nào là phần tử lớn thứ hai được, nên nó có thể bị loại bỏ. Các quan hệ còn lại lúc này có dạng như sau:

![Sơ đồ tập sắp thứ tự bộ phận của Bài tập 6](../../assets/vol3/fig_05_3_3_ex6_poset.png)

cụ thể là $m$ nhóm phần tử có thể được biểu diễn bởi một đa tập hợp $\{l_1, l_2, \dots, l_m\}$; nhóm thứ $j$ chứa $l_j + 1$ phần tử, một trong số đó được biết là lớn hơn các phần tử còn lại. Ví dụ, cấu hình ở trên có thể được mô tả bởi đa tập hợp $\{0, 1, 2, 2, 3, 5\}$; khi chưa biết quan hệ nào thì ta có một đa tập hợp gồm $n$ số $0$.

Gọi $f(l_1, l_2, \dots, l_m)$ là số phép so sánh tối thiểu cần thiết để tìm phần tử lớn thứ hai của một tập hợp được sắp thứ tự bộ phận như vậy. Chứng minh rằng

$$f(l_1, l_2, \dots, l_m) = m - 2 + \bigl\lceil \lg\bigl(2^{l_1} + 2^{l_2} + \dots + 2^{l_m}\bigr) \bigr\rceil.$$

[*Gợi ý:* Hãy chỉ ra rằng chiến lược tốt nhất luôn là so sánh các phần tử lớn nhất của hai nhóm nhỏ nhất, cho đến khi giảm $m$ xuống còn $1$; sử dụng quy nạp theo $l_1 + l_2 + \dots + l_m + 2m$.]

**7.** $[M20]$ Chứng minh $(8)$.

**8.** $[M21]$ Công thức $(6)$ của Kislitsyn dựa trên sắp xếp chọn trên cây sử dụng cây nhị phân hoàn chỉnh có $n$ nút ngoài. Liệu một phương pháp lựa chọn trên cây dựa trên một cây *khác* nào đó có mang lại cận tốt hơn, đối với $t$ và $n$ nào đó hay không?

**► 9.** $[20]$ Hãy vẽ một cây so sánh tìm trung vị của năm phần tử trong nhiều nhất sáu bước, bằng cách sử dụng phương pháp lựa chọn thay thế của Hadian và Sobel [xem $(11)$].

**10.** $[35]$ Chỉ ra rằng trung vị của bảy phần tử có thể được tìm thấy trong nhiều nhất 10 bước.

<!-- [Vol. 3 | Book Page 218 | PDF Page 229] -->

**11.** $[38]$ (K. Noshita.) Chỉ ra rằng trung vị của chín phần tử có thể được tìm thấy trong nhiều nhất 14 bước, trong đó bảy bước đầu tiên giống hệt với phương pháp của Doren.

**12.** $[21]$ (Hadian và Sobel.) Chứng minh rằng $V_3(n) \le V_3(n - 1) + 2$. [*Gợi ý:* Bắt đầu bằng cách loại bỏ phần tử nhỏ nhất của $\{X_1, X_2, X_3, X_4\}$.]

**► 13.** $[HM28]$ (R. W. Floyd.) Chỉ ra rằng nếu ta bắt đầu bằng cách tìm phần tử trung vị của $\{X_1, \dots, X_{n^{2/3}}\}$, sử dụng một phương pháp được định nghĩa đệ quy, thì ta có thể tiếp tục tìm được trung vị của $\{X_1, \dots, X_n\}$ với trung bình $\frac{3}{2} n + O(n^{2/3} \log n)$ phép so sánh.

**► 14.** $[20]$ (M. Sobel.) Gọi $U_t(n)$ là số phép so sánh tối thiểu cần thiết để tìm $t$ phần tử lớn nhất trong số $n$ phần tử, mà không nhất thiết phải biết thứ tự tương đối giữa chúng. Chỉ ra rằng $U_2(5) \le 5$.

**15.** $[22]$ (I. Pohl.) Giả sử rằng chúng ta quan tâm đến việc cực tiểu hóa không gian nhớ thay vì thời gian. Số từ dữ liệu tối thiểu cần thiết trong bộ nhớ để tính phần tử lớn thứ $t$ của $n$ phần tử là bao nhiêu, nếu mỗi phần tử chiếm một từ và nếu các phần tử được đưa vào lần lượt từng cái một vào một thanh ghi duy nhất?

**► 16.** $[25]$ (I. Pohl.) Chỉ ra rằng ta có thể tìm cả phần tử lớn nhất lẫn phần tử nhỏ nhất của một tập hợp gồm $n$ phần tử, bằng cách sử dụng nhiều nhất $\lceil \frac{3}{2} n \rceil - 2$ phép so sánh; và con số sau không thể giảm xuống thấp hơn được nữa. [*Gợi ý:* Bất kỳ giai đoạn nào trong một thuật toán như vậy đều có thể được biểu diễn dưới dạng một bộ bốn $(a, b, c, d)$, trong đó $a$ phần tử chưa từng được so sánh, $b$ phần tử đã thắng nhưng chưa từng thua, $c$ phần tử đã thua nhưng chưa từng thắng, $d$ phần tử đã vừa thắng vừa thua. Hãy xây dựng một đối thủ.]

**17.** $[20]$ (R. W. Floyd.) Chỉ ra rằng có thể chọn ra, theo đúng thứ tự, cả $k$ phần tử lớn nhất lẫn $l$ phần tử nhỏ nhất của một tập hợp gồm $n$ phần tử, bằng cách sử dụng nhiều nhất $\lceil \frac{3}{2} n \rceil - k - l + \sum_{n+1-k < j \le n} \lceil \lg j \rceil + \sum_{n+1-l < j \le n} \lceil \lg j \rceil$ phép so sánh.

**18.** $[M20]$ Nếu các nhóm kích thước 5, thay vì 7, được sử dụng trong phép chứng minh Định lý L, thì định lý nào sẽ thu được?

**19.** $[M42]$ Mở rộng Bảng 2 đến $n = 8$.

**20.** $[M47]$ Giá trị tiệm cận của $\bar{V}_2(n) - n$, khi $n \to \infty$, là bao nhiêu?

**21.** $[32]$ (P. V. Ramanan và L. Hyafil.) Chứng minh rằng $W_t(2^k + 2^{k+1-t}) \le 2^k + 2^{k+1-t} + (t - 1)(k - 1)$, khi $k \ge t \ge 2$; đồng thời chỉ ra rằng dấu bằng xảy ra với vô hạn giá trị của $k$ và $t$, do bài tập 4. [*Gợi ý:* Duy trì hai cây loại trực tiếp và trộn kết quả của chúng một cách khéo léo.]

**22.** $[24]$ (David G. Kirkpatrick.) Chỉ ra rằng khi $4 \cdot 2^k < n - 1 \le 5 \cdot 2^k$, cận trên $(11)$ cho $V_3(n)$ có thể được giảm đi $1$ như sau: (i) Tạo bốn cây loại trực tiếp có kích thước $2^k$. (ii) Tìm phần tử nhỏ nhất trong bốn phần tử lớn nhất, và loại bỏ toàn bộ $2^k$ phần tử thuộc cây của nó. (iii) Sử dụng thông tin đã biết, xây dựng một cây loại trực tiếp duy nhất có kích thước $n - 1 - 2^k$. (iv) Tiếp tục như trong phép chứng minh của $(11)$.

**23.** $[M49]$ Giá trị tiệm cận của $V_{\lceil n/2 \rceil}(n)$, khi $n \to \infty$, là bao nhiêu?

**24.** $[HM40]$ Chứng minh rằng $\bar{V}_t(n) \le n + t + O\bigl(\sqrt{n \log n}\bigr)$ với $t \le \lceil n/2 \rceil$. *Gợi ý:* Chỉ ra rằng với chừng ấy phép so sánh, trên thực tế ta có thể tìm được cả phần tử thứ $\lfloor t - \sqrt{t \ln n} \rfloor$ lẫn phần tử thứ $\lceil t + \sqrt{t \ln n} \rceil$, sau đó phần tử thứ $t$ sẽ dễ dàng được xác định vị trí.

**► 25.** $[M35]$ (W. Cunto và J. I. Munro.) Chứng minh rằng $\bar{V}_t(n) \ge n + t - 2$ khi $t \le \lceil n/2 \rceil$.

**26.** $[M32]$ (A. Schönhage, 1974.) (a) Theo ký hiệu của bài tập 14, hãy chứng minh rằng $U_t(n) \ge \min\bigl(2 + U_t(n - 1),\, 2 + U_{t-1}(n - 1)\bigr)$ với $n \ge 3$. [*Gợi ý:* Xây dựng một đối thủ bằng cách rút gọn từ $n$ xuống $n - 1$ ngay khi thứ tự bộ phận hiện tại không còn được cấu thành hoàn toàn từ các thành phần có dạng $\bullet$ hoặc $\bullet\mkern-6mu\relbar\mkern-6mu\bullet$.] (b) Tương tự, hãy chứng minh rằng

$$U_t(n) \ge \min\bigl(2 + U_t(n - 1),\, 3 + U_{t-1}(n - 1),\, 3 + U_t(n - 2)\bigr)$$

<!-- [Vol. 3 | Book Page 219 | PDF Page 230] -->

với $n \ge 5$, bằng cách xây dựng một đối thủ xử lý các thành phần $\bullet$, $\bullet\mkern-6mu\relbar\mkern-6mu\bullet$, $> \mkern-8mu \bullet$, $\bullet\mkern-6mu\relbar\mkern-6mu\bullet > \mkern-8mu \bullet$. (c) Do đó ta có $U_t(n) \ge n + t + \min\bigl(\lfloor (n - t)/2 \rfloor, t\bigr) - 3$ với $1 \le t \le n/2$. [Các bất đẳng thức trong (a) và (b) cũng áp dụng được khi thay $U$ bằng $V$ hoặc $W$, qua đó thiết lập tính tối ưu của một số mục trong Bảng 1.]

**► 27.** $[M34]$ Một *đối thủ ngẫu nhiên hóa* (randomized adversary) là một thuật toán đối thủ được phép tung đồng xu khi đưa ra quyết định.

- **a)** Gọi $A$ là một đối thủ ngẫu nhiên hóa và gọi $\Pr(l)$ là xác suất để $A$ đi đến nút lá $l$ của một cây so sánh cho trước. Chỉ ra rằng nếu $\Pr(l) \le p$ với mọi $l$, thì chiều cao của cây so sánh là $\ge \lg(1/p)$.
- **b)** Xét đối thủ sau đây cho bài toán chọn phần tử lớn thứ $t$ trong số $n$ phần tử, với các tham số nguyên $q$ và $r$ sẽ được chọn sau:
  - **A1.** Chọn một tập hợp ngẫu nhiên $T$ gồm $t$ phần tử; tất cả $\binom{n}{t}$ khả năng đều có xác suất ngang nhau. (Ta sẽ đảm bảo rằng $t - 1$ phần tử lớn nhất thuộc về $T$.) Gọi $S = \{1, \dots, n\} \setminus T$ là các phần tử còn lại, và đặt $S_0 \leftarrow S$, $T_0 \leftarrow T$; $S_0$ và $T_0$ sẽ biểu diễn các phần tử có khả năng trở thành phần tử lớn thứ $t$.
  - **A2.** Trong khi $|T_0| > r$, quyết định tất cả các phép so sánh $x:y$ như sau: Nếu $x \in S$ và $y \in T$, nói rằng $x < y$. Nếu $x \in S$ và $y \in S$, tung đồng xu để quyết định, và loại bỏ phần tử nhỏ hơn khỏi $S_0$ nếu nó nằm trong $S_0$. Nếu $x \in T$ và $y \in T$, tung đồng xu để quyết định, và loại bỏ phần tử lớn hơn khỏi $T_0$ nếu nó nằm trong $T_0$.
  - **A3.** Ngay khi $|T_0| = r$, phân hoạch các phần tử thành ba lớp $P, Q, R$ như sau: Nếu $|S_0| < q$, đặt $P = S$, $Q = T_0$, $R = T \setminus T_0$. Ngược lại, với mỗi $y \in T_0$, gọi $C(y)$ là các phần tử của $S$ đã được so sánh với $y$, và chọn $y_0$ sao cho $|C(y_0)|$ đạt giá trị nhỏ nhất. Đặt $P = (S \setminus S_0) \cup C(y_0)$, $Q = (S_0 \setminus C(y_0)) \cup \{y_0\}$, $R = T \setminus \{y_0\}$. Quyết định tất cả các phép so sánh tương lai $x:y$ bằng cách nói rằng các phần tử của $P$ nhỏ hơn các phần tử của $Q$, và các phần tử của $Q$ nhỏ hơn các phần tử của $R$; tung đồng xu khi $x$ và $y$ nằm trong cùng một lớp.

  Chứng minh rằng nếu $1 \le r \le t$ và nếu $|C(y_0)| \le q - r$ tại thời điểm bắt đầu bước A3, thì mỗi nút lá được đi đến với xác suất $\le (n + 1 - t) / \bigl(2^{n-q} \binom{n}{t}\bigr)$. *Gợi ý:* Chỉ ra rằng có ít nhất $n - q$ lần tung đồng xu được thực hiện.
- **c)** Tiếp tục câu (b), hãy chỉ ra rằng ta có

$$V_t(n) \ge \min\Bigl(n - 1 + (r - 1)(q + 1 - r),\, n - q + \lg\bigl(\tbinom{n}{t} / (n + 1 - t)\bigr)\Bigr),$$

  với mọi số nguyên $q$ và $r$.
- **d)** Thiết lập $(14)$ bằng cách chọn $q$ và $r$.
