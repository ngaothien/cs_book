<!-- [Vol. 3 | Book Page 343 | PDF Page 354] -->

## \*5.4.7. Sắp xếp ngoại theo cơ số (External Radix Sorting)

Các mục trước đã thảo luận về quá trình sắp xếp trên băng từ bằng phương pháp trộn; nhưng còn có một cách khác để sắp xếp bằng băng từ, dựa trên nguyên lý sắp xếp theo cơ số từng được sử dụng trong các máy phân loại bìa đục lỗ cơ học (xem Mục 5.2.5). Phương pháp này đôi khi được gọi là sắp xếp phân phối (distribution sorting), sắp xếp theo cột (column sorting), sắp xếp theo ngăn (pocket sorting), sắp xếp chữ số (digital sorting), sắp xếp tách (separation sorting), v.v.; hóa ra về bản chất nó chính là phần *ngược lại* của phép trộn!

Ví dụ, giả sử chúng ta có bốn băng từ và chỉ có tám khóa khả dĩ: $0, 1, 2, 3, 4, 5, 6, 7$. Nếu dữ liệu đầu vào nằm trên băng T1, chúng ta có thể bắt đầu bằng cách chuyển tất cả các khóa chẵn sang T3, và tất cả các khóa lẻ sang T4:

| | T1 | T2 | T3 | T4 |
| :--- | :---: | :---: | :---: | :---: |
| Đã cho | $\{0, 1, 2, 3, 4, 5, 6, 7\}$ | --- | --- | --- |
| Lượt 1 | --- | --- | $\{0, 2, 4, 6\}$ | $\{1, 3, 5, 7\}$ |

Bây giờ ta tua lại, rồi đọc T3 và tiếp theo là T4, đưa $\{0, 1, 4, 5\}$ vào T1 và $\{2, 3, 6, 7\}$ vào T2:

| | T1 | T2 | T3 | T4 |
| :--- | :---: | :---: | :---: | :---: |
| Lượt 2 | $\{0, 4\}\{1, 5\}$ | $\{2, 6\}\{3, 7\}$ | --- | --- |

(Ký hiệu "$\{0, 4\}\{1, 5\}$" biểu thị một tệp chứa một số bản ghi có khóa đều là $0$ hoặc $4$, theo sau là các bản ghi có khóa đều là $1$ hoặc $5$. Chú ý rằng T1 lúc này chứa các khóa có chữ số nhị phân ở giữa bằng $0$.) Sau khi tua lại lần nữa và phân phối $0, 1, 2, 3$ sang T3 cùng $4, 5, 6, 7$ sang T4, ta có

| | T1 | T2 | T3 | T4 |
| :--- | :---: | :---: | :---: | :---: |
| Lượt 3 | | | $\{0\}\{1\}\{2\}\{3\}$ | $\{4\}\{5\}\{6\}\{7\}$ |

Bây giờ chúng ta có thể hoàn tất bằng cách sao chép T4 vào cuối T3. Tổng quát, nếu các khóa nằm trong khoảng từ $0$ đến $2^k - 1$, ta có thể sắp xếp tệp theo cách tương tự bằng $k$ lượt, theo sau là một pha thu gom (collection phase) cuối cùng sao chép khoảng một nửa dữ liệu từ băng này sang băng khác. Với sáu băng từ, ta có thể sử dụng biểu diễn cơ số $3$ theo cách tương tự để sắp xếp các khóa từ $0$ đến $3^k - 1$ trong $k$ lượt.

Các phương pháp lượt chạy từng phần (partial-pass methods) cũng có thể được sử dụng. Chẳng hạn, giả sử có mười khóa khả dĩ $\{0, 1, \dots, 9\}$, và xét thủ tục sau đây của

<!-- [Vol. 3 | Book Page 344 | PDF Page 355] -->

R. L. Ashenhurst [*Theory of Switching*, Progress Report BL-7 (Harvard Univ. Comp. Laboratory: May 1954), I.1–I.76]:

| Pha | T1 | T2 | T3 | T4 | số lượt |
| :---: | :---: | :---: | :---: | :---: | :---: |
| | $\{0, 1, \dots, 9\}$ | --- | --- | --- | |
| 1 | --- | $\{0, 2, 4, 7\}$ | $\{1, 5, 6\}$ | $\{3, 8, 9\}$ | $1.0$ |
| 2 | $\{0\}$ | --- | $\{1, 5, 6\}\{2, 7\}$ | $\{3, 8, 9\}\{4\}$ | $0.4$ |
| 3 | $\{0\}\{1\}\{2\}$ | $\{6\}\{7\}$ | --- | $\{3, 8, 9\}\{4\}\{5\}$ | $0.5$ |
| 4 | $\{0\}\{1\}\{2\}\{3\}$ | $\{6\}\{7\}\{8\}$ | $\{9\}$ | $\{4\}\{5\}$ | $0.3$ |
| C | $\{0\}\{1\}\{2\}\{3\}\{4\}\dots\{9\}$ | | | | $\underline{0.6}$ |
| | | | | | $2.8$ |

Ở đây C biểu thị pha thu gom. Nếu mỗi giá trị khóa xuất hiện với tần suất khoảng một phần mười thời gian, thủ tục trên chỉ mất $2.8$ lượt để sắp xếp mười khóa, trong khi ví dụ đầu tiên cần tới $3.5$ lượt để sắp xếp chỉ tám khóa. Do đó, ta thấy rằng một mẫu phân phối khéo léo có thể tạo ra sự khác biệt đáng kể đối với sắp xếp theo cơ số cũng như đối với sắp xếp trộn.

Các mẫu phân phối trong những ví dụ trên có thể được biểu diễn một cách thuận tiện dưới dạng các cấu trúc cây:

![Cây phân phối cho Ví dụ 1 và 2](../../assets/vol3/fig_5_4_7_trees.png)

Các nút trong hình tròn của những cây này được đánh số $1, 2, 3, \dots$, tương ứng với các bước $1, 2, 3, \dots$ của quá trình. Tên các băng từ $A, B, C, D$ (thay cho T1, T2, T3, T4) được đặt cạnh các nhánh của cây nhằm chỉ rõ nơi các bản ghi đi tới. Các nút ngoài hình vuông biểu diễn các phần của tệp chỉ chứa duy nhất một khóa, và khóa đó được in đậm ngay bên dưới nút. Các nhánh nằm ngay phía trên những nút vuông đều mang tên của băng đầu ra ($C$ trong ví dụ thứ nhất, $A$ trong ví dụ thứ hai).

Như vậy, bước 3 của ví dụ 1 bao gồm việc đọc từ băng $D$ rồi ghi các khóa 1 và 5 lên băng $A$, các khóa 3 và 7 lên băng $B$. Không khó để nhận thấy rằng số lượt được thực hiện bằng *độ dài đường đi ngoài* (external path length) của cây chia cho số nút ngoài, nếu ta giả sử mỗi khóa xuất hiện với tần suất như nhau.

<!-- [Vol. 3 | Book Page 345 | PDF Page 356] -->

Do bản chất tuần tự của băng từ và quy tắc vào-trước-ra-trước (FIFO) của việc đọc xuôi, ta không thể đơn giản lấy *bất kỳ* cây có nhãn nào làm cơ sở cho một mẫu phân phối. Trong cây của ví dụ 1, dữ liệu được ghi lên băng $A$ trong bước 2 và bước 3; ta bắt buộc phải sử dụng dữ liệu được ghi ở bước 2 trước khi sử dụng dữ liệu được ghi ở bước 3. Tổng quát, nếu ta ghi lên một băng trong các bước $i$ và $j$, với $i < j$, ta phải sử dụng dữ liệu ghi ở bước $i$ trước; khi cây chứa hai nhánh có dạng

![Hai nhánh có nhãn băng A](../../assets/vol3/fig_5_4_7_branches.png)

ta phải có $k < l$. Hơn nữa, ta không thể ghi bất cứ thứ gì lên băng $A$ *giữa* các bước $k$ và $l$, bởi vì ta phải tua lại băng giữa lúc đọc và lúc ghi.

Độc giả nào đã giải các bài tập của Mục 5.4.4 giờ đây sẽ lập tức nhận ra rằng các cây hợp lệ cho sắp xếp theo cơ số đọc xuôi trên $T$ băng chính là các *cây $T$-fifo mạnh* (strongly $T$-fifo trees) đặc trưng cho sắp xếp *trộn* đọc xuôi trên $T$ băng! (Xem bài tập 5.4.4–20.) Sự khác biệt duy nhất là tất cả các nút ngoài trên những cây mà ta đang xét ở đây đều có cùng nhãn băng. Ta có thể gỡ bỏ ràng buộc này bằng cách giả định có một pha thu gom cuối cùng chuyển mọi bản ghi sang một băng đầu ra, hoặc ta có thể thêm ràng buộc đó vào quy tắc của cây $T$-fifo bằng cách yêu cầu lượt phân phối khởi đầu của sắp xếp trộn phải được biểu diễn tường minh trong cây trộn tương ứng.

Nói cách khác, *mọi mẫu trộn đều tương ứng với một mẫu phân phối, và mọi mẫu phân phối đều tương ứng với một mẫu trộn.* Suy ngẫm một chút ta sẽ thấy tại sao lại như vậy: Hãy xét việc chạy ngược một thuật toán sắp xếp trộn, "tách trộn" (unmerging) kết quả đầu ra cuối cùng thành các tệp con, rồi các tệp con này lại được tách trộn thành các tệp con khác, v.v.; cuối cùng ta sẽ tách trộn tệp thành $S$ mạch (runs). Một mẫu như thế chỉ có thể thực hiện được với băng từ khi và chỉ khi mẫu phân phối sắp xếp cơ số tương ứng cho $S$ khóa là khả thi. Tính đối ngẫu (duality) giữa trộn và phân phối này gần như hoàn hảo; nó chỉ bị phá vỡ ở một khía cạnh duy nhất, đó là băng đầu vào phải được giữ lại ở những thời điểm khác nhau.

Ví dụ tám khóa ở đầu mục này rõ ràng là đối ngẫu với phép trộn cân bằng trên bốn băng. Ví dụ mười khóa với các lượt chạy từng phần tương ứng với mẫu trộn mười mạch sau đây (nếu ta lược bỏ các pha sao chép, tức các bước 6–11 trong cây):

$$\begin{array}{lcccc}
& \text{T1} & \text{T2} & \text{T3} & \text{T4} \\
\text{Phân phối khởi đầu} & 1^4 & 1^3 & 1^1 & 1^2 \\
\quad \text{Bước 5 trên cây} & 1^3 & 1^2 & \text{---} & 1^2 3^1 \\
\quad \text{Bước 4 trên cây} & 1^2 & 1^1 & 2^1 & 1^2 3^1 \\
\quad \text{Bước 3 trên cây} & 1^1 & \text{---} & 2^1 3^1 & 1^1 3^1 \\
\quad \text{Bước 2 trên cây} & \text{---} & 4^1 & 3^1 & 3^1 \\
\quad \text{Bước 1 trên cây} & 10^1 & \text{---} & \text{---} & \text{---}
\end{array}$$

Nếu so sánh bảng này với sắp xếp theo cơ số, ta thấy hai phương pháp về cơ bản có cùng cấu trúc nhưng đảo ngược theo thời gian, với nội dung trên băng cũng bị đảo ngược

<!-- [Vol. 3 | Book Page 346 | PDF Page 357] -->

từ sau ra trước: $1^2 3^1$ (hai mạch có độ dài $1$ theo sau bởi một mạch có độ dài $3$) tương ứng với $\{3, 8, 9\}\{4\}\{5\}$ (hai tệp con mỗi tệp chứa một khóa, đứng sau một tệp con chứa ba khóa).

Đi theo chiều ngược lại, về nguyên tắc ta có thể xây dựng một phép sắp xếp theo cơ số đối ngẫu với trộn đa pha (polyphase merge), một phép khác đối ngẫu với trộn thác nước (cascade merge), v.v. Chẳng hạn, phép trộn đa pha 21 mạch trên ba băng được minh họa ở đầu Mục 5.4.2 tương ứng với phép sắp xếp cơ số thú vị sau đây:

$$\begin{array}{cccc}
\text{Pha} & \text{T1} & \text{T2} & \text{T3} \\[2pt]
& \{0, 1, \dots, 20\} & \text{---} & \text{---} \\[2pt]
1 & \text{---} & \{0, 2, 4, 5, 7, 9, 10, 12, 13, 15, 17, 18, 20\} & \{1, 3, 6, 8, 11, 14, 16, 19\} \\[4pt]
2 & \{0, 5, 10, 13, 18\} & \text{---} & \begin{matrix} \{1, 3, 6, 8, 11, 14, 16, 19\} \\ \{2, 4, 7, 9, 12, 15, 17, 20\} \end{matrix} \\[8pt]
3 & \begin{matrix} \{0, 5, 10, 13, 18\}\{1, 6, 11, 14, 19\} \\ \{2, 7, 12, 15, 20\} \end{matrix} & \{3, 8, 16\}\{4, 9, 17\} & \text{---} \\[8pt]
4 & \text{---} & \begin{matrix} \{3, 8, 16\}\{4, 9, 17\}\{5, 10, 18\} \\ \{6, 11, 19\}\{7, 12, 20\} \end{matrix} & \{0, 13\}\{1, 14\}\{2, 15\} \\[8pt]
5 & \{8\}\{9\}\{10\}\{11\}\{12\} & \text{---} & \begin{matrix} \{0, 13\}\{1, 14\}\{2, 15\} \\ \{3, 16\}\dots\{7, 20\} \end{matrix} \\[8pt]
6 & \{8\}\{9\}\{10\}\{11\}\{12\}\{13\}\dots\{20\} & \{0\}\{1\}\dots\{7\} & \text{---}
\end{array}$$

Quy tắc phân phối được sử dụng ở đây để quyết định khóa nào đi vào băng nào tại mỗi bước trông có vẻ kỳ diệu, nhưng thực ra nó có một mối liên hệ đơn giản với hệ thống số Fibonacci. (Xem bài tập 2.)

**Đọc ngược.** Tính đối ngẫu giữa sắp xếp theo cơ số và sắp xếp trộn cũng áp dụng cho các thuật toán đọc ngược băng từ. Chúng ta đã định nghĩa các "cây $T$-lifo" trong Mục 5.4.4, và dễ thấy rằng chúng cũng tương ứng với sắp xếp theo cơ số giống như với sắp xếp trộn.

Một phép sắp xếp theo cơ số đọc ngược thực chất đã được John Mauchly xem xét ngay từ năm 1946, trong một trong những bài báo đầu tiên từng được công bố về sắp xếp (xem Mục 5.5); về cơ bản Mauchly đã đưa ra cách xây dựng sau đây:

$$\begin{array}{lcccc}
\text{Pha} & \text{T1} & \text{T2} & \text{T3} & \text{T4} \\
& \text{---} & \{0, 1, 2, \dots, 9\} & \text{---} & \text{---} \\
1 & \{4, 5\} & \text{---} & \{2, 3, 6, 7\} & \{0, 1, 8, 9\} \\
2 & \{4, 5\}\{2, 7\} & \{3, 6\} & \text{---} & \{0, 1, 8, 9\} \\
3 & \{4, 5\}\{2, 7\}\{0, 9\} & \{3, 6\}\{1, 8\} & \text{---} & \text{---} \\
4 & \{4, 5\}\{2, 7\} & \{3, 6\}\{1, 8\} & \{9\} & \{0\} \\
\multispan{5}{\dotfill} \\
8 & \text{---} & \text{---} & \{9\}\{8\}\{7\}\{6\}\{5\} & \{0\}\{1\}\{2\}\{3\}\{4\} \\
\text{C} & \text{---} & \text{---} & \text{---} & \{0\}\{1\}\{2\}\{3\}\{4\}\{5\}\dots\{9\}
\end{array}$$

Sơ đồ của ông không phải là phương án hiệu quả nhất có thể, nhưng nó thú vị ở chỗ cho thấy các phương pháp lượt chạy từng phần đã được xem xét cho sắp xếp cơ số ngay từ năm 1946, mặc dù phải đến khoảng năm 1960 chúng mới xuất hiện trong các tài liệu về sắp xếp trộn.

Một cách xây dựng hiệu quả các mẫu phân phối đọc ngược đã được A. Bayes đề xuất [*CACM* **11** (1968), 491–493]: Cho $P + 1$ băng từ và $S$ khóa, hãy chia các khóa thành $P$ tệp con, mỗi tệp chứa $\lfloor S / P \rfloor$ hoặc $\lceil S / P \rceil$ khóa,

<!-- [Vol. 3 | Book Page 347 | PDF Page 358] -->

và áp dụng đệ quy thủ tục này cho từng tệp con. Khi $S < 2P$, một tệp con chỉ nên gồm duy nhất khóa nhỏ nhất, và nó phải được ghi thẳng ra tệp đầu ra. (Phép xây dựng thứ tự trước tổng quát của R. M. Karp ở cuối Mục 5.4.4 bao hàm phương pháp này như một trường hợp đặc biệt.)

Việc đọc ngược làm cho phép trộn phức tạp hơn một chút vì nó đảo ngược thứ tự của các mạch. Có một hiệu ứng tương ứng đối với sắp xếp theo cơ số: Kết quả thu được sẽ là ổn định (stable) hoặc "phản ổn định" (anti-stable) tùy thuộc vào mức đạt tới trong cây. Sau một phép sắp xếp cơ số đọc ngược mà trong đó một số nút ngoài nằm ở mức lẻ và một số nằm ở mức chẵn, thứ tự tương đối của các bản ghi khác nhau có khóa bằng nhau sẽ *giống* với thứ tự ban đầu đối với một số khóa, nhưng lại *ngược* với thứ tự ban đầu đối với các khóa khác. (Xem bài tập 6.)

Các thuật toán sắp xếp trộn *dao động* (oscillating merge sorts) cũng có những bản sao tương ứng qua tính đối ngẫu. Trong *sắp xếp cơ số dao động* (oscillating radix sort), ta tiếp tục tách các khóa cho đến khi chạm tới những tệp con chỉ có một khóa hoặc đủ nhỏ để có thể sắp xếp nội; các tệp con như vậy được sắp xếp và ghi ra băng đầu ra, sau đó quá trình tách lại tiếp tục. Ví dụ, nếu ta có ba băng làm việc và một băng đầu ra, đồng thời các khóa là các số nhị phân, ta có thể bắt đầu bằng cách đưa các khóa có dạng $0x$ vào băng T1, và các khóa $1x$ vào T2. Nếu T1 nhận nhiều hơn sức chứa của một lần nạp bộ nhớ, ta quét lại nó và đưa $00x$ vào T2 và $01x$ vào T3. Lúc này nếu tệp con $00x$ đủ ngắn để sắp xếp nội, ta thực hiện sắp xếp nội rồi xuất kết quả, sau đó tiếp tục xử lý tệp con $01x$. Một phương pháp như vậy được E. H. Friend gọi là "sắp xếp giả cơ số thác nước" (cascading pseudo-radix sort) [*JACM* **3** (1956), 157–159]; nó được phát triển thêm bởi H. Nagler [*JACM* **6** (1959), 459–468], người đã đặt cho nó cái tên đầy màu sắc là "sắp xếp lưỡng đầu xà" (amphisbaenic sort), và bởi C. H. Gaudette [*IBM Tech. Disclosure Bull.* **12** (April 1970), 1849–1853].

**Sắp xếp theo cơ số có đánh bại được sắp xếp trộn không?** Một hệ quả quan trọng của nguyên lý đối ngẫu là *sắp xếp theo cơ số thường kém hơn sắp xếp trộn.* Điều này xảy ra bởi vì kỹ thuật chọn thay thế (replacement selection) mang lại cho sắp xếp trộn một lợi thế rõ rệt; dường như không có cách nào để bố trí các phép sắp xếp cơ số sao cho ta có thể tận dụng các phép sắp xếp nội bao quát nhiều hơn một lần nạp bộ nhớ tại mỗi thời điểm. Thật vậy, sắp xếp cơ số dao động thường tạo ra các tệp con nhỏ hơn đôi chút so với một lần nạp bộ nhớ, nên mẫu phân phối sẽ tương ứng với một cây có nhiều nút ngoài hơn hẳn so với khi sử dụng phép trộn kết hợp chọn thay thế. Hệ quả là độ dài đường đi ngoài của cây — tức thời gian sắp xếp — sẽ bị tăng lên. (Xem bài tập 5.3.1–33.)

Mặt khác, sắp xếp ngoại theo cơ số vẫn có những công dụng riêng của nó. Chẳng hạn, giả sử chúng ta có một tệp chứa tên của toàn bộ nhân viên trong một tập đoàn lớn theo thứ tự bảng chữ cái; tập đoàn có 10 bộ phận, và ta muốn sắp xếp tệp theo bộ phận nhưng *vẫn giữ nguyên* thứ tự bảng chữ cái của các nhân viên trong từng bộ phận. Đây là một tình huống hoàn hảo để áp dụng sắp xếp cơ số ổn định nếu tệp dài, bởi vì số lượng bản ghi thuộc về mỗi bộ phận trong 10 bộ phận đó nhiều khả năng sẽ lớn hơn số lượng bản ghi thu được trong các mạch khởi đầu tạo bởi phép chọn thay thế. Tổng quát, nếu miền giá trị của khóa nhỏ đến mức tập hợp các bản ghi có cùng một khóa dự kiến sẽ lấp đầy bộ nhớ trong hơn hai lần, thì việc sử dụng kỹ thuật sắp xếp theo cơ số là hoàn toàn khôn ngoan.

<!-- [Vol. 3 | Book Page 348 | PDF Page 359] -->

Chúng ta đã thấy trong Mục 5.2.5 rằng sắp xếp theo cơ số *nội* vượt trội hơn sắp xếp trộn trên một số máy tính tốc độ cao, bởi vì vòng lặp trong cùng của thuật toán sắp xếp cơ số tránh được các phép rẽ nhánh phức tạp. Nếu bộ nhớ ngoài đặc biệt nhanh, những cỗ máy như vậy có thể không tài nào trộn dữ liệu đủ nhanh để bắt kịp thiết bị vào/ra. Khi đó, sắp xếp theo cơ số có thể tỏ ra ưu việt hơn sắp xếp trộn trong tình huống như vậy, đặc biệt là khi các khóa được biết trước là có phân phối đều.

### BÀI TẬP

- **1.** $[20]$ Phép trộn cân bằng $T$ băng tổng quát với tham số $P$, $1 \le P < T$, đã được định nghĩa ở gần đầu Mục 5.4. Hãy chứng minh rằng phương pháp này tương ứng với một phép sắp xếp theo cơ số dựa trên hệ cơ số hỗn hợp (mixed radix system).

- **2.** $[M28]$ Nội dung chính văn đã minh họa phép sắp xếp cơ số đa pha ba băng cho 21 khóa. Hãy tổng quát hóa cho trường hợp $F_n$ khóa; giải thích những khóa nào xuất hiện trên những băng nào vào cuối mỗi pha. [*Gợi ý:* Hãy xét hệ thống số Fibonacci, bài tập 1.2.8–34.]

- **3.** $[M35]$ Mở rộng kết quả của bài tập 2 cho phép sắp xếp cơ số đa pha trên bốn băng hoặc nhiều hơn. (Xem bài tập 5.4.2–10.)

- **4.** $[M23]$ Chứng minh rằng mẫu phân phối của Ashenhurst là cách tốt nhất để sắp xếp 10 khóa trên bốn băng mà không cần đọc ngược, theo nghĩa cây liên kết có độ dài đường đi ngoài nhỏ nhất trong số tất cả các cây 4-fifo mạnh. (Như vậy, về bản chất đó là phương pháp tốt nhất nếu ta bỏ qua thời gian tua lại.)

- **5.** $[15]$ Hãy vẽ cây 4-lifo tương ứng với phép sắp xếp cơ số đọc ngược của Mauchly cho 10 khóa.

- ► **6.** $[20]$ Một tệp nọ chứa các khóa có hai chữ số $00, 01, \dots, 99$. Sau khi thực hiện phép sắp xếp cơ số của Mauchly trên các chữ số hàng đơn vị (ít có nghĩa nhất), ta có thể lặp lại cùng sơ đồ đó trên các chữ số hàng chục (có nghĩa nhất), với vai trò của hai băng T2 và T4 được hoán đổi cho nhau. Cuối cùng các khóa sẽ xuất hiện trên T2 theo thứ tự nào?

- **7.** $[21]$ Nguyên lý đối ngẫu có áp dụng được cho các tệp nhiều cuộn băng (multireel files) hay không?

---

## \*5.4.8. Sắp xếp bằng hai băng từ (Two-Tape Sorting)

Vì chúng ta cần ba băng từ để thực hiện quá trình trộn mà không làm băng phải di chuyển quá nhiều, nên thật thú vị khi thử suy đoán xem làm thế nào ta có thể thực hiện một phép sắp xếp ngoại hợp lý chỉ với hai băng từ.

Một cách tiếp cận, do H. B. Demuth đề xuất vào năm 1956, là một kiểu kết hợp giữa chọn thay thế và sắp xếp nổi bọt (bubble sort). Giả sử dữ liệu đầu vào nằm trên băng T1, và bắt đầu bằng cách đọc $P + 1$ bản ghi vào bộ nhớ. Bây giờ hãy xuất bản ghi có khóa nhỏ nhất ra băng T2, và thay thế nó bằng bản ghi đầu vào tiếp theo. Tiếp tục xuất bản ghi có khóa hiện đang nhỏ nhất trong bộ nhớ, đồng thời duy trì một cây chọn (selection tree) hoặc một hàng đợi ưu tiên gồm $P + 1$ phần tử. Khi dữ liệu đầu vào cuối cùng đã cạn, $P$ khóa lớn nhất của tệp sẽ nằm lại trong bộ nhớ; hãy xuất chúng theo thứ tự tăng dần. Bây giờ tua lại cả hai băng và lặp lại quá trình bằng cách đọc từ T2 và ghi sang T1; mỗi lượt như vậy sẽ đưa thêm ít nhất $P$ bản ghi nữa vào đúng vị trí của chúng. Một phép kiểm tra đơn giản có thể được tích hợp vào chương trình để xác định khi nào toàn bộ tệp đã được sắp xếp xong. Sẽ cần tối đa $\lceil (N - 1) / P \rceil$ lượt.

<!-- [Vol. 3 | Book Page 349 | PDF Page 360] -->

Suy ngẫm một chút ta sẽ thấy mỗi lượt của thủ tục này về bản chất tương đương với $P$ lượt liên tiếp của thuật toán sắp xếp nổi bọt (Thuật toán 5.2.2B). Nếu một phần tử có từ $P$ nghịch thế (inversions) trở lên, nó sẽ nhỏ hơn mọi phần tử trong cây tại thời điểm nó được đọc vào, nên nó sẽ được xuất ra ngay lập tức — nhờ đó giảm đi $P$ nghịch thế. Nếu một phần tử có ít hơn $P$ nghịch thế, nó sẽ đi vào cây chọn và sẽ được xuất ra trước tất cả các khóa lớn hơn nó — nhờ đó mất đi toàn bộ số nghịch thế của mình. Khi $P = 1$, đây chính xác là những gì diễn ra trong sắp xếp nổi bọt, theo Định lý 5.2.2I.

Do đó, tổng số lượt sẽ là $\lceil I / P \rceil$, trong đó $I$ là số nghịch thế lớn nhất của bất kỳ phần tử nào. Theo lý thuyết đã phát triển trong Mục 5.2.2, giá trị trung bình của $I$ là $N - \sqrt{\pi N / 2} + 2/3 + O(1 / \sqrt{N})$.

Nếu tệp không lớn hơn kích thước bộ nhớ quá nhiều, hoặc nếu ban đầu nó đã gần như có thứ tự, phép sắp xếp nổi bọt bậc $P$ này sẽ chạy khá nhanh; trên thực tế, một phương pháp như vậy có thể mang lại lợi thế ngay cả khi có sẵn các ổ băng từ phụ, bởi vì các băng nháp (scratch tapes) phải được nhân viên vận hành lắp bằng tay. Nhưng sắp xếp nổi bọt hai băng sẽ chạy khá chậm trên các tệp dài vừa phải có thứ tự ngẫu nhiên, vì thời gian chạy trung bình của nó xấp xỉ tỷ lệ thuận với $N^2$.

Hãy xét cách cài đặt phương pháp này cho ví dụ 100.000 bản ghi của Mục 5.4.6. Chúng ta cần chọn $P$ một cách thông minh để bù đắp cho các khoảng trống liên khối (interblock gaps) trong khi thực hiện đồng thời việc đọc, ghi và tính toán. Vì ví dụ giả định rằng mỗi bản ghi dài 100 ký tự và bộ nhớ chứa vừa 100.000 ký tự, ta có thể dành chỗ cho hai bộ đệm đầu vào và hai bộ đệm đầu ra có kích thước $B$ bằng cách đặt

$$100(P + 1) + 4B = 100000. \tag{1}$$

Sử dụng ký hiệu của Mục 5.4.6, thời gian chạy cho mỗi lượt sẽ vào khoảng

$$N C \omega \tau (1 + \rho), \qquad \omega = (B + \gamma) / B. \tag{2}$$

Vì số lượt tỷ lệ nghịch với $P$, ta muốn chọn $B$ là một bội số của $100$ sao cho cực tiểu hóa đại lượng $\omega / P$. Phép tính vi phân sơ cấp cho thấy điều này xảy ra khi $B$ xấp xỉ $\sqrt{24975\gamma + \gamma^2} - \gamma$, vì vậy ta chọn $B = 3000$, $P = 879$. Thay $N = 100000$ vào các công thức trên cho thấy số lượt $\lceil I / P \rceil$ sẽ vào khoảng $114$, và tổng thời gian chạy ước tính sẽ xấp xỉ $8.57$ giờ (giả sử để thuận tiện rằng dữ liệu đầu vào ban đầu và đầu ra cuối cùng cũng có $B = 3000$). Lượng dữ liệu này tương đương khoảng $0.44$ cuộn băng; một cuộn băng đầy sẽ mất thời gian gấp khoảng năm lần. Ta có thể thực hiện một số cải tiến nếu định kỳ ngắt thuật toán, ghi các bản ghi có khóa lớn nhất ra một băng phụ rồi tháo băng đó ra, bởi lẽ những bản ghi như vậy chỉ đơn thuần bị sao chép qua lại một khi chúng đã nằm đúng thứ tự.

**Ứng dụng của quicksort.** Một phương pháp sắp xếp nội khác cũng duyệt dữ liệu theo cách gần như tuần tự là thủ tục phân hoạch đổi chỗ hay quicksort, Thuật toán 5.2.2Q. Liệu ta có thể thích nghi nó cho hai băng từ không? [N. B. Yoash, *CACM* **8** (1965), 649.]

Không khó để thấy điều này hoàn toàn có thể thực hiện được bằng cách sử dụng đọc ngược. Giả sử hai băng từ được đánh số $0$ và $1$, và hãy hình dung tệp được

<!-- [Vol. 3 | Book Page 350 | PDF Page 361] -->

bố trí như sau:

![Bố cục ngăn xếp trên hai băng từ](../../assets/vol3/fig_5_4_8_tapes.png)

Mỗi băng từ đóng vai trò như một ngăn xếp (stack); việc ghép chúng lại với nhau như thế này cho phép ta xem tệp như một danh sách tuyến tính mà trong đó ta có thể di chuyển vị trí hiện tại sang trái hoặc sang phải bằng cách sao chép từ ngăn xếp này sang ngăn xếp kia. Các chương trình con đệ quy sau đây xác định một thủ tục sắp xếp phù hợp:

- `SORT00` [Sắp xếp tệp con trên đỉnh của băng 0 và trả nó về lại băng 0].  
  Nếu tệp con vừa với bộ nhớ trong, hãy sắp xếp nội và trả nó về băng. Ngược lại, chọn một bản ghi $R$ từ tệp con, và gọi khóa của nó là $K$. Đọc ngược trên băng 0, sao chép tất cả các bản ghi có khóa $> K$, tạo thành một tệp con mới trên đỉnh của băng 1. Bây giờ đọc xuôi trên băng 0, sao chép tất cả các bản ghi có khóa $= K$ sang băng 1. Sau đó lại đọc ngược, sao chép tất cả các bản ghi có khóa $< K$ sang băng 1. Hoàn tất việc sắp xếp bằng cách thực thi `SORT10` trên các khóa $< K$, tiếp theo sao chép các khóa $= K$ sang băng 0, và cuối cùng thực thi `SORT10` trên các khóa $> K$.

- `SORT01` [Sắp xếp tệp con trên đỉnh của băng 0 và ghi nó sang băng 1].  
  Giống như `SORT00`, nhưng lệnh "`SORT10`" cuối cùng được đổi thành "`SORT11`" theo sau bởi việc sao chép các khóa $\le K$ sang băng 1.

- `SORT10` [Sắp xếp tệp con trên đỉnh của băng 1 và ghi nó sang băng 0].  
  Giống như `SORT01`, nhưng hoán đổi $0$ với $1$ và $<$ với $>$.

- `SORT11` [Sắp xếp tệp con trên đỉnh của băng 1 và trả nó về lại băng 1].  
  Giống như `SORT00`, nhưng hoán đổi $0$ với $1$ và $<$ với $>$.

Bản chất đệ quy của các chương trình con này có thể được xử lý không mấy khó khăn bằng cách lưu trữ các thông tin điều khiển thích hợp ngay trên các băng từ.

Thời gian chạy của thuật toán này có thể được ước tính như sau, nếu ta giả sử dữ liệu có thứ tự ngẫu nhiên với xác suất xuất hiện các khóa bằng nhau là không đáng kể. Gọi $M$ là số bản ghi chứa vừa trong bộ nhớ trong. Gọi $X_N$ là số bản ghi trung bình được đọc trong khi áp dụng `SORT00` hoặc `SORT11` cho một tệp con gồm $N$ bản ghi khi $N > M$, và gọi $Y_N$ là đại lượng tương ứng cho `SORT01` hoặc `SORT10`. Khi đó ta có

$$\begin{aligned}
X_N &= \begin{cases}
0, & \text{nếu } N \le M; \\
3N + 1 + \frac{1}{N} \sum_{0 \le k < N} (Y_k + Y_{N - 1 - k}), & \text{nếu } N > M;
\end{cases} \\[4pt]
Y_N &= \begin{cases}
0, & \text{nếu } N \le M; \\
3N + 2 + \frac{1}{N} \sum_{0 \le k < N} (Y_k + X_{N - 1 - k} + k), & \text{nếu } N > M.
\end{cases}
\end{aligned} \tag{3}$$

Nghiệm của các hệ thức truy hồi này (xem bài tập 2) cho thấy tổng lượng dữ liệu đọc từ băng trong các pha phân hoạch ngoại trung bình sẽ là $6\frac{2}{3} N \ln N + O(N)$ khi $N \to \infty$. Ta cũng biết từ công thức 5.2.2–(25) rằng số pha sắp xếp nội trung bình sẽ là $2(N + 1)/(M + 2) - 1$.

<!-- [Vol. 3 | Book Page 351 | PDF Page 362] -->

Nếu áp dụng phân tích này cho ví dụ 100.000 bản ghi của Mục 5.4.6, sử dụng các bộ đệm 25.000 ký tự và giả sử thời gian sắp xếp là $2n C \omega \tau$ đối với một tệp con gồm $n \le M = 1000$ bản ghi, ta thu được thời gian sắp xếp trung bình xấp xỉ $103$ phút (đã bao gồm lần tua lại cuối cùng như trong Biểu đồ A). Như vậy phương pháp quicksort nhìn chung không tệ xét về mặt trung bình; nhưng tất nhiên *trường hợp xấu nhất* của nó lại còn kinh khủng hơn cả sắp xếp nổi bọt đã thảo luận ở trên. Việc ngẫu nhiên hóa (randomization) sẽ làm cho trường hợp xấu nhất cực kỳ khó xảy ra.

**Sắp xếp theo cơ số.** Phương pháp đổi chỗ theo cơ số (radix exchange — Thuật toán 5.2.2R) có thể được điều chỉnh cho sắp xếp hai băng theo cách tương tự, vì nó rất giống với quicksort. Mẹo giúp cả hai phương pháp này hoạt động được là ý tưởng đọc một tệp nhiều hơn một lần, điều mà chúng ta chưa từng làm trong các thuật toán băng từ trước đây.

Cùng mẹo đó có thể được dùng để thực hiện phép sắp xếp cơ số truyền thống ưu tiên chữ số ít có nghĩa nhất trước (least-significant-digit-first) trên hai băng từ. Với dữ liệu đầu vào trên T1, ta sao chép sang T2 tất cả các bản ghi có khóa tận cùng bằng $0$ trong biểu diễn nhị phân; sau đó tua lại T1 và đọc nó một lần nữa, sao chép các bản ghi có khóa tận cùng bằng $1$. Tiếp theo, cả hai băng được tua lại và một cặp lượt tương tự được thực hiện, hoán đổi vai trò của T1 và T2, đồng thời sử dụng chữ số nhị phân ít có nghĩa *thứ hai*. Tại thời điểm này T1 sẽ chứa tất cả các bản ghi có khóa dạng $(\dots 00)_2$, theo sau là những bản ghi có khóa dạng $(\dots 01)_2$, rồi $(\dots 10)_2$, rồi $(\dots 11)_2$. Nếu các khóa dài $b$ bit, ta chỉ cần $2b$ lượt quét qua tệp để hoàn tất việc sắp xếp.

Một phép sắp xếp cơ số như vậy có thể chỉ cần áp dụng cho $b$ bit *đầu tiên* (có nghĩa nhất) của các khóa, với một số $b$ được chọn khéo léo; điều đó sẽ làm giảm số nghịch thế đi một hệ số khoảng $2^b$ nếu các khóa có phân phối đều, nhờ vậy sau đó chỉ cần thêm vài lượt sắp xếp nổi bọt $P$ đường là đủ để hoàn thành công việc. Cách tiếp cận này chỉ đọc băng theo chiều xuôi.

Một cách tiếp cận mới lạ nhưng phức tạp hơn đôi chút cho sắp xếp phân phối trên hai băng đã được A. I. Nikitin và L. I. Sholmov đề xuất [*Kibernetika* **2**, 6 (1966), 79–84]. Người ta đếm số lượng khóa có mỗi cấu hình khả dĩ của các bit đầu, và xây dựng các khóa nhân tạo $\kappa_1, \kappa_2, \dots, \kappa_M$ dựa trên các số đếm này sao cho số lượng khóa thực tế nằm giữa $\kappa_i$ và $\kappa_{i+1}$ thuộc khoảng giới hạn định trước từ $P_1$ đến $P_2$ với mọi $i$. Như vậy, $M$ nằm giữa $\lceil N / P_2 \rceil$ và $\lceil N / P_1 \rceil$. Nếu số đếm của các bit đầu không cung cấp đủ thông tin để xác định các khóa $\kappa_1, \kappa_2, \dots, \kappa_M$ như vậy, một hoặc nhiều lượt quét bổ sung sẽ được thực hiện để đếm tần suất của các mẫu bit ít có nghĩa hơn đối với một số cấu hình nhất định của các bit có nghĩa nhất. Sau khi bảng khóa nhân tạo $\kappa_1, \kappa_2, \dots, \kappa_M$ đã được dựng xong, chỉ cần thêm $2\lceil \lg M \rceil$ lượt nữa là đủ để hoàn tất việc sắp xếp. (Phương pháp này đòi hỏi dung lượng bộ nhớ tỷ lệ thuận với $N$, nên không thể dùng cho sắp xếp ngoại khi $N \to \infty$. Trong thực tế ta sẽ không dùng kỹ thuật này cho các tệp nhiều cuộn băng, nên $M$ sẽ tương đối nhỏ và bảng khóa nhân tạo sẽ nằm gọn thoải mái trong bộ nhớ.)

**Mô phỏng nhiều băng từ hơn.** F. C. Hennie và R. E. Stearns đã nghĩ ra một kỹ thuật tổng quát để mô phỏng $k$ băng từ chỉ trên hai băng từ, theo cách mà độ dịch chuyển băng cần thiết chỉ tăng lên một hệ số $O(\log L)$, trong đó $L$ là quãng đường tối đa phải di chuyển trên bất kỳ một băng đơn lẻ nào [*JACM* **13** (1966), 533–546].

<!-- [Vol. 3 | Book Page 352 | PDF Page 363] -->

![Hình 86. Bố cục băng T1 trong cấu trúc Hennie–Stearns; các vùng khác rỗng được tô xám.](../../assets/vol3/fig_5_4_8_86.png)

**Hình 86.** Bố cục băng T1 trong cấu trúc Hennie–Stearns; các vùng khác rỗng được tô xám.

Cấu trúc của họ có thể được đơn giản hóa đôi chút trong trường hợp sắp xếp, như trong phương pháp sau đây do R. M. Karp đề xuất.

Chúng ta sẽ mô phỏng một phép trộn cân bằng bốn băng thông thường bằng cách sử dụng hai băng T1 và T2. Băng thứ nhất, T1, lưu giữ nội dung của các băng được mô phỏng theo cách có thể biểu diễn bằng sơ đồ như trong Hình 86; ta hình dung dữ liệu được ghi trên bốn "rãnh" (tracks), mỗi rãnh cho một băng mô phỏng. (Trên thực tế băng từ không có các rãnh như vậy; các khối $1, 5, 9, 13, \dots$ được xem là Rãnh 1, các khối $2, 6, 10, 14, \dots$ là Rãnh 2, v.v.) Băng còn lại, T2, chỉ được dùng làm bộ nhớ phụ để giúp di chuyển dữ liệu qua lại trên T1.

Các khối của mỗi rãnh được chia thành các *vùng* (zones), chứa lần lượt $1, 2, 4, 8, \dots, 2^k, \dots$ khối mỗi vùng. Vùng $k$ trên mỗi rãnh hoặc được lấp đầy bởi đúng $2^k$ khối dữ liệu, hoặc hoàn toàn để trống. Chẳng hạn, trong Hình 86, Rãnh 1 có dữ liệu ở vùng 1 và vùng 3; Rãnh 2 ở các vùng 0, 1, 2; Rãnh 3 ở vùng 0 và vùng 2; Rãnh 4 ở vùng 1; và các vùng khác đều trống.

Giả sử chúng ta đang trộn dữ liệu từ Rãnh 1 và Rãnh 2 sang Rãnh 3. Bộ nhớ trong của máy tính chứa hai bộ đệm dùng cho đầu vào của phép trộn hai đường, cộng thêm một bộ đệm thứ ba dùng cho đầu ra. Khi bộ đệm đầu vào cho Rãnh 1 cạn, ta có thể nạp đầy lại nó như sau: Tìm vùng khác rỗng đầu tiên trên Rãnh 1, giả sử là vùng $k$, và sao chép khối đầu tiên của nó vào bộ đệm đầu vào; sau đó sao chép $2^k - 1$ khối dữ liệu còn lại sang T2, rồi di chuyển chúng vào các vùng $0, 1, \dots, k - 1$ của Rãnh 1. (Lúc này các vùng $0, 1, \dots, k - 1$ đều đầy và vùng $k$ trở thành trống.) Một thủ tục tương tự được dùng để nạp đầy lại bộ đệm đầu vào cho Rãnh 2 mỗi khi nó cạn. Khi bộ đệm đầu ra đã sẵn sàng để ghi lên Rãnh 3, ta đảo ngược quá trình, quét dọc theo T1 để tìm vùng *trống* đầu tiên trên Rãnh 3, giả sử là vùng $k$, trong khi sao chép dữ liệu từ các vùng $0, 1, \dots, k - 1$ sang T2. Dữ liệu trên T2, được bổ sung thêm nội dung của bộ đệm đầu ra, lúc này được dùng để lấp đầy vùng $k$ của Rãnh 3.

Thủ tục này đòi hỏi khả năng ghi vào giữa băng T1 mà không làm hỏng thông tin nằm phía sau trên băng đó. Giống như trong trường hợp sắp xếp dao động đọc xuôi (Mục 5.4.5), điều này có thể thực hiện một cách tin cậy nếu áp dụng các biện pháp phòng ngừa thích hợp.

Lượng di chuyển băng cần thiết để đưa $2^l - 1$ khối của Rãnh 1 vào bộ nhớ là $\sum_{0 \le k < l} 2^{l - 1 - k} \cdot c \cdot 2^k = c l 2^{l-1}$, với hằng số $c$ nào đó, vì ta chỉ quét tới vùng $k$ đúng một lần sau mỗi $2^k$ bước. Do đó mỗi lượt trộn đòi hỏi $O(N \log N)$ bước. Vì có $O(\log N)$ lượt trong một phép trộn cân bằng, tổng thời gian để

<!-- [Vol. 3 | Book Page 353 | PDF Page 364] -->

sắp xếp được đảm bảo là $O(N(\log N)^2)$ trong trường hợp xấu nhất; về mặt tiệm cận, kết quả này tốt hơn nhiều so với trường hợp xấu nhất của quicksort.

Tuy nhiên, phương pháp này sẽ không hoạt động hiệu quả lắm nếu ta áp dụng nó vào ví dụ 100.000 bản ghi của Mục 5.4.6, bởi vì lượng thông tin quy định cho băng T1 sẽ tràn quá sức chứa của một cuộn băng. Ngay cả khi ta bỏ qua thực tế này, và sử dụng những giả định lạc quan về sự gối lên nhau giữa đọc/ghi/tính toán cũng như độ dài khoảng trống liên khối, v.v., ta thấy rằng sẽ cần khoảng 37 giờ để hoàn thành việc sắp xếp! Vì vậy phương pháp này thuần túy chỉ mang ý nghĩa học thuật; hằng số ẩn trong $O(N(\log N)^2)$ là quá lớn để có thể thỏa mãn khi $N$ nằm trong phạm vi thực tế.

**Sắp xếp bằng một băng từ.** Liệu chúng ta có thể xoay xở chỉ với một băng từ duy nhất không? Không khó để thấy rằng phép sắp xếp nổi bọt bậc $P$ mô tả ở trên có thể được chuyển đổi thành phép sắp xếp một băng từ, nhưng kết quả sẽ vô cùng tồi tệ.

H. B. Demuth [Luận án Tiến sĩ (Stanford University, 1956), 85] đã nhận xét rằng một máy tính với bộ nhớ trong bị chặn không thể làm giảm số nghịch thế của một hoán vị đi quá một lượng bị chặn khi nó di chuyển một khoảng cách bị chặn trên băng; do đó mọi thuật toán sắp xếp một băng trung bình phải mất ít nhất $N^2 d$ đơn vị thời gian, với một hằng số dương $d$ nào đó phụ thuộc vào cấu hình máy tính.

R. M. Karp đã theo đuổi chủ đề này theo một hướng rất thú vị, và khám phá ra một cách về cơ bản là *tối ưu* để sắp xếp bằng một băng từ. Thật thuận tiện khi thảo luận thuật toán của Karp bằng cách phát biểu lại bài toán như sau: *Đâu là cách nhanh nhất để vận chuyển hành khách giữa các tầng lầu bằng một chiếc thang máy duy nhất?* [Xem *Combinatorial Algorithms*, biên tập bởi Randall Rustin (Algorithmics Press, 1972), 17–21.]

Hãy xét một tòa nhà có $n$ tầng, với sức chứa đúng $b$ người trên mỗi tầng. Tòa nhà không có cửa ra vào, cửa sổ hay cầu thang bộ, nhưng có một chiếc thang máy có thể dừng ở mỗi tầng. Có $bn$ người trong tòa nhà, và có đúng $b$ người trong số họ muốn đến mỗi tầng cụ thể. Thang máy chở được tối đa $m$ người, và mất một đơn vị thời gian để đi từ tầng $i$ lên tầng $i + 1$. Chúng ta muốn tìm cách nhanh nhất để đưa tất cả mọi người đến đúng tầng của mình, nếu thang máy được yêu cầu phải xuất phát và kết thúc tại tầng 1.

Mối liên hệ giữa bài toán thang máy này và việc sắp xếp trên một băng từ không khó để nhận ra: Những người hành khách là các bản ghi và tòa nhà là băng từ. Các tầng lầu là từng khối riêng lẻ trên băng, còn thang máy là bộ nhớ trong của máy tính. Một chương trình máy tính có sự linh hoạt cao hơn người vận hành thang máy (chẳng hạn, nó có thể nhân bản người, hoặc tạm thời chặt họ thành hai nửa để ở hai tầng khác nhau, v.v.); nhưng lời giải dưới đây giải quyết bài toán trong thời gian nhanh nhất có thể hình dung được mà không cần làm những thao tác như vậy.

Thuật toán của Karp cần đến hai bảng phụ trợ sau đây.

$$\begin{aligned}
u_k,\ 1 \le k \le n\text{:} &\ \text{Số người đang ở các tầng } \le k \text{ có tầng đích } > k; \\
d_k,\ 1 \le k \le n\text{:} &\ \text{Số người đang ở các tầng } \ge k \text{ có tầng đích } < k.
\end{aligned} \tag{4}$$

Khi thang máy trống, ta luôn có $u_k = d_{k+1}$ với $1 \le k < n$, bởi vì có đúng $b$ người trên mỗi tầng; số người đứng sai chỗ tại các tầng $\{1, \dots, k\}$ phải bằng số người tương ứng tại các tầng $\{k + 1, \dots, n\}$. Theo định nghĩa, $u_n = d_1 = 0$.

<!-- [Vol. 3 | Book Page 354 | PDF Page 365] -->

![Hình 87. Thuật toán thang máy của Karp.](../../assets/vol3/fig_5_4_8_87.png)

**Hình 87.** Thuật toán thang máy của Karp.

Rõ ràng là thang máy phải thực hiện ít nhất $\lceil u_k / m \rceil$ chuyến đi từ tầng $k$ lên tầng $k + 1$, với $1 \le k < n$, vì chỉ có tối đa $m$ hành khách có thể đi lên trong mỗi chuyến. Tương tự, nó phải thực hiện ít nhất $\lceil d_k / m \rceil$ chuyến đi từ tầng $k$ xuống tầng $k - 1$. Do đó, thang máy bắt buộc phải mất ít nhất

$$\sum_{k=1}^n (\lceil u_k / m \rceil + \lceil d_k / m \rceil) \tag{5}$$

đơn vị thời gian theo bất kỳ lịch trình đúng đắn nào. Karp đã phát hiện ra rằng cận dưới này thực sự có thể đạt được khi $u_1, \dots, u_{n-1}$ đều khác không.

**Định lý K.** *Nếu $u_k > 0$ với $1 \le k < n$, tồn tại một lịch trình thang máy đưa tất cả mọi người đến đúng tầng trong thời gian tối thiểu $(5)$.*

*Chứng minh.* Giả sử có thêm $m$ người phụ trong tòa nhà; họ bắt đầu ở trong thang máy và tầng đích của họ được gán nhân tạo là $0$. Thang máy có thể vận hành theo thuật toán sau đây, bắt đầu với $k$ (tầng hiện tại) bằng $1$:

- **K1.** [Đi lên.] Trong số $b + m$ người hiện đang ở trong thang máy hoặc trên tầng $k$, $m$ người có tầng đích cao nhất sẽ bước vào thang máy, và những người còn lại ở lại tầng $k$.

  Gọi $u$ là số người hiện ở trong thang máy có tầng đích $> k$, và $d$ là số người có tầng đích $\le k$. (Sẽ hóa ra rằng $u = \min(m, u_k)$; do đó nếu $u_k < m$ ta có thể đang chở một số người đi xa khỏi tầng đích của họ. Đây là sự hy sinh của họ vì lợi ích chung.) Giảm $u_k$ đi $u$, tăng $d_{k+1}$ thêm $d$, và sau đó tăng $k$ thêm $1$.

- **K2.** [Vẫn tiếp tục đi lên?] Nếu $u_k > 0$, quay lại bước K1.

- **K3.** [Đi xuống.] Trong số $b + m$ người hiện đang ở trong thang máy hoặc trên tầng $k$, $m$ người có tầng đích thấp nhất sẽ bước vào thang máy, và những người còn lại ở lại tầng $k$.

  Gọi $u$ là số người hiện ở trong thang máy có tầng đích $\ge k$, và $d$ là số người có tầng đích $< k$. (Sẽ luôn hóa ra rằng $u = 0$ và $d = m$, nhưng thuật toán được mô tả ở đây theo $u$ và $d$ tổng quát để giúp phép chứng minh rõ ràng hơn đôi chút.) Giảm $d_k$ đi $d$, tăng $u_{k-1}$ thêm $u$, và sau đó giảm $k$ đi $1$.

<!-- [Vol. 3 | Book Page 355 | PDF Page 366] -->

![Hình 88. Một cách tối ưu để sắp xếp lại hành khách bằng một thang máy nhỏ và chậm. (Mỗi người được biểu diễn bằng số hiệu tầng đích của họ.)](../../assets/vol3/fig_5_4_8_88.png)

**Hình 88.** Một cách tối ưu để sắp xếp lại hành khách bằng một thang máy nhỏ và chậm. (Mỗi người được biểu diễn bằng số hiệu tầng đích của họ.)

- **K4.** [Vẫn tiếp tục đi xuống?] Nếu $k > 1$ và $u_{k-1} > 0$, quay lại bước K3. Nếu $k = 1$ và $u_1 = 0$, kết thúc thuật toán (tất cả mọi người đều đã đến nơi an toàn và $m$ "người phụ" đã quay trở lại trong thang máy). Trong các trường hợp khác, quay lại bước K2.

Hình 88 minh họa một ví dụ của thuật toán này với một tòa nhà chín tầng và $b = 2$, $m = 3$. Chú ý rằng một trong các hành khách có đích là 6 tạm thời bị chở lên tầng 7, mặc dù thực tế là thang máy vẫn di chuyển quãng đường ngắn nhất có thể. Ý tưởng kiểm tra $u_{k-1}$ ở bước K4 chính là mấu chốt của thuật toán, như chúng ta sẽ thấy.

Để kiểm chứng tính đúng đắn của thuật toán này, ta lưu ý rằng các bước K1 và K3 luôn giữ cho hai bảng $u$ và $d$ trong $(4)$ được cập nhật chính xác, nếu ta coi những người trong thang máy là đang ở tại tầng "hiện tại" $k$. Bây giờ ta có thể chứng minh bằng quy nạp rằng các tính chất sau đây luôn đúng vào đầu mỗi bước:

$$\begin{align}
u_l &= d_{l+1}, && \text{với } k \le l < n; \tag{6} \\
u_l &= d_{l+1} - m, && \text{với } 1 \le l < k; \tag{7} \\
u_{l+1} &= 0, && \text{nếu } u_l = 0 \text{ và } k \le l < n. \tag{8}
\end{align}$$

Hơn nữa, vào đầu bước K1, $\min(u_k, m)$ người có tầng đích cao nhất, trong số tất cả những người ở các tầng $\le k$ có tầng đích $> k$, đều đang ở trong thang máy hoặc trên tầng $k$. Vào đầu bước K3, $\min(d_k, m)$ người có tầng đích thấp nhất, trong số tất cả những người ở các tầng $\ge k$ có tầng đích $< k$, đều đang ở trong thang máy hoặc trên tầng $k$.

Từ các tính chất này suy ra rằng những nhận xét đặt trong ngoặc đơn ở bước K1 và K3 là hoàn toàn hợp lệ. Do đó mỗi lần thực thi bước K1 làm giảm $\lceil u_k / m \rceil$ đi $1$ và giữ nguyên $\lceil d_{k+1} / m \rceil$; mỗi lần thực thi K3 làm giảm $\lceil d_k / m \rceil$ đi $1$ và giữ nguyên $\lceil u_{k-1} / m \rceil$. Vì vậy thuật toán bắt buộc phải kết thúc sau một số hữu hạn bước, và khi đó tất cả mọi người ắt phải ở đúng tầng của mình nhờ $(6)$ và $(8)$. $\blacksquare$

<!-- [Vol. 3 | Book Page 356 | PDF Page 367] -->

Khi $u_k = 0$ và $u_{k+1} > 0$, ta gặp phải một tình huống "mất kết nối" (disconnected); thang máy phải hành trình lên tới tầng $k + 1$ để sắp xếp lại những người ở trên đó, mặc dù không có ai muốn di chuyển từ các tầng $\le k$ lên các tầng $\ge k + 1$. Không mất tính tổng quát, ta có thể giả sử $u_{n-1} > 0$; khi đó mọi lịch trình thang máy hợp lệ phải bao gồm ít nhất

$$2 \sum_{1 \le k < n} \max(1, \lceil u_k / m \rceil) \tag{9}$$

lần di chuyển, vì ta yêu cầu thang máy phải quay trở về tầng 1. Một lịch trình đạt được cận dưới này có thể được xây dựng một cách dễ dàng (bài tập 4).

### BÀI TẬP

- **1.** $[20]$ Phép sắp xếp nổi bọt bậc $P$ thảo luận trong bài chỉ sử dụng thao tác đọc xuôi và tua lại. Liệu có thể sửa đổi thuật toán để tận dụng việc đọc *ngược* hay không?

- **2.** $[M26]$ Tìm công thức nghiệm đóng tường minh cho các số $X_N$, $Y_N$ được định nghĩa trong $(3)$. [*Gợi ý:* Hãy nghiên cứu lời giải của Phương trình 5.2.2–(19).]

- **3.** $[38]$ Có tồn tại hay không một phương pháp sắp xếp trên hai băng từ, chỉ dựa trên việc so sánh các khóa (không dựa vào tính chất chữ số), có độ dịch chuyển băng là $O(N \log N)$ trong trường hợp xấu nhất khi sắp xếp $N$ bản ghi? [Quicksort đạt được mức này xét theo trung bình nhưng không đạt được trong trường hợp xấu nhất, còn phương pháp Hennie–Stearns (Hình 86) đạt được $O(N(\log N)^2)$.]

- **4.** $[M23]$ Trong bài toán thang máy, giả sử có các chỉ số $p$ và $q$, với $q \ge p + 2$, $u_p > 0$, $u_q > 0$, và $u_{p+1} = \dots = u_{q-1} = 0$. Hãy giải thích cách xây dựng một lịch trình đòi hỏi tối đa $(9)$ đơn vị thời gian.

- ► **5.** $[M23]$ Đúng hay sai: Sau bước K1 của thuật toán trong Định lý K, không có ai trong thang máy lại có tầng đích thấp hơn bất kỳ người nào đang ở các tầng $< k$.

- **6.** $[M30]$ (R. M. Karp.) Tổng quát hóa bài toán thang máy (Hình 87) cho trường hợp ban đầu có $b_j$ hành khách ở tầng $j$, và $b'_j$ hành khách có đích đến là tầng $j$, với $1 \le j \le n$. Chứng minh rằng tồn tại một lịch trình mất $2 \sum_{k=1}^{n-1} \max(1, \lceil u_k / m \rceil, \lceil d_{k+1} / m \rceil)$ đơn vị thời gian, và không bao giờ để nhiều hơn $\max(b_j, b'_j)$ hành khách có mặt tại tầng $j$ ở bất kỳ thời điểm nào. [*Gợi ý:* Hãy đưa thêm vào những người giả định, nếu cần, để làm cho $b_j = b'_j$ với mọi $j$.]

- **7.** $[M40]$ (R. M. Karp.) Tổng quát hóa bài toán ở bài tập 6, thay thế đường đi tuyến tính của thang máy bằng một mạng lưới đường giao thông cho một chiếc xe buýt di chuyển, biết rằng mạng lưới đó tạo thành một *cây tự do* (free tree) bất kỳ. Xe buýt có sức chứa hữu hạn, và mục tiêu là vận chuyển hành khách đến điểm đích của họ sao cho xe buýt đi quãng đường ngắn nhất.

- **8.** $[M32]$ Đặt $b = 1$ trong bài toán thang máy được xét trong chính văn. Có bao nhiêu hoán vị của $n$ người trên $n$ tầng lầu sẽ làm cho $u_k \le 1$ với mọi $1 \le k \le n$ trong $(4)$? [Ví dụ, $3\ 1\ 4\ 5\ 9\ 2\ 6\ 8\ 7$ là một hoán vị như vậy.]

- ► **9.** $[M25]$ Hãy tìm một mối liên hệ có ý nghĩa giữa "sắp xếp bình lắc cocktail" (cocktail-shaker sort) được mô tả trong Mục 5.2.2, Hình 16, và các số $u_1, u_2, \dots, u_n$ của $(4)$ trong trường hợp $b = 1$.

- **10.** $[20]$ Bạn sẽ sắp xếp một tệp nhiều cuộn băng chỉ với hai băng từ như thế nào?
