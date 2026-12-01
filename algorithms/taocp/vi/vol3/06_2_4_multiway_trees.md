<!-- [Vol. 3 | Book Page 481 | PDF Page 492] -->
<a id="page-481"></a>

## 6.2.4. Cây nhiều nhánh (Multiway Trees)

Các phương pháp tìm kiếm trên cây mà chúng ta vừa thảo luận chủ yếu được phát triển cho tìm kiếm nội, khi chúng ta muốn tra cứu một bảng nằm trọn vẹn bên trong bộ nhớ trong tốc độ cao của máy tính. Bây giờ hãy xét bài toán tìm kiếm *ngoại* (*external searching*), khi chúng ta muốn truy xuất thông tin từ một tệp rất lớn nằm trên các thiết bị lưu trữ truy cập trực tiếp như đĩa từ hoặc trống từ. (Phần giới thiệu về đĩa từ và trống từ xuất hiện trong Mục 5.4.9.)

Các cấu trúc cây tỏ ra rất thích hợp cho việc tìm kiếm ngoại, nếu chúng ta chọn một cách biểu diễn cây phù hợp. Hãy xét cây tìm kiếm nhị phân lớn hiển thị trong Hình 29, và hãy tưởng tượng rằng nó đã được lưu trữ trong một tệp trên đĩa. (Các `LLINK` và `RLINK` của cây giờ đây là các địa chỉ trên đĩa thay vì địa chỉ bộ nhớ trong.) Nếu chúng ta tìm kiếm trên cây này một cách ngây thơ, chỉ đơn thuần áp dụng các thuật toán đã học cho tìm kiếm cây nội, chúng ta sẽ phải thực hiện khoảng $\lg N$ lần truy cập đĩa trước khi phép tìm kiếm hoàn tất. Khi $N$ là một triệu, điều này có nghĩa là chúng ta sẽ cần khoảng $20$ lần di chuyển đầu đọc (*seeks*). Nhưng giả sử chúng ta chia bảng thành các "trang" (*pages*) $7$ nút, như được biểu thị bởi các đường chấm chấm trong Hình 29; nếu chúng ta truy cập mỗi lần một trang, ta chỉ cần số lần di chuyển đầu đọc bằng khoảng một phần ba so với trước, nhờ đó quá trình tìm kiếm diễn ra nhanh gấp khoảng ba lần!

Việc gom nhóm các nút thành các trang theo cách này về cơ bản biến đổi cây từ một cây nhị phân thành một cây bát phân (*octonary tree*), với rẽ nhánh $8$ chiều tại mỗi nút-trang. Nếu chúng ta cho các trang lớn hơn nữa, với rẽ nhánh $128$ chiều sau mỗi lần truy cập đĩa, chúng ta có thể tìm thấy bất kỳ khóa mong muốn nào trong một bảng một triệu phần tử sau khi chỉ nhìn vào ba trang. Chúng ta có thể giữ trang gốc ở trong bộ nhớ trong mọi lúc, sao cho chỉ cần hai lần tham chiếu tới đĩa ngay cả khi bộ nhớ trong không bao giờ cần chứa quá $254$ khóa tại bất kỳ thời điểm nào.

Tất nhiên chúng ta không muốn làm cho các trang lớn tùy ý, bởi vì kích thước bộ nhớ trong có hạn và cũng vì việc đọc một trang lớn tốn nhiều thời gian. Ví dụ, giả sử rằng cần $72.5 + 0.05m$ mili-giây để đọc một trang cho phép rẽ nhánh $m$ chiều. Thời gian xử lý nội trên mỗi trang sẽ

<!-- [Vol. 3 | Book Page 482 | PDF Page 493] -->
<a id="page-482"></a>

![Hình 29. Một cây tìm kiếm nhị phân lớn có thể được chia thành các "trang".](../../assets/vol3/fig_06_29_tree_divided_into_pages.png)

vào khoảng $a + b \lg m$, trong đó $a$ nhỏ so với $72.5\text{ ms}$, nên tổng lượng thời gian cần thiết để tìm kiếm trên một bảng lớn xấp xỉ tỷ lệ thuận với $\lg N$ nhân với
$$(72.5 + 0.05m) / \lg m + b.$$
Đại lượng này đạt cực tiểu khi $m \approx 307$; thực ra điểm cực tiểu rất "rộng" — một giá trị gần tối ưu đạt được với mọi $m$ nằm giữa $200$ và $500$. Trong thực tế sẽ có một miền tương tự gồm các giá trị tốt cho $m$, dựa trên đặc tính của các thiết bị bộ nhớ ngoài cụ thể và dựa trên độ dài của các bản ghi trong bảng.

W. I. Landauer [*IEEE Trans.* **EC-12** (1963), 863–871] đã đề xuất việc xây dựng một cây $m$-phân bằng cách yêu cầu mức $l$ phải trở nên gần đầy trước khi bất kỳ thứ gì được phép xuất hiện ở mức $l + 1$. Lược đồ này đòi hỏi một phương pháp quay khá phức tạp, bởi vì chúng ta có thể phải thực hiện những thay đổi lớn trên khắp cây chỉ để chèn một mục mới duy nhất; Landauer giả định rằng chúng ta cần tìm kiếm các mục trong cây thường xuyên hơn nhiều so với việc chèn hoặc xóa chúng.

Khi một tệp được lưu trữ trên đĩa, và chịu tương đối ít phép chèn và xóa, thì một cây ba mức là thích hợp, trong đó mức rẽ nhánh thứ nhất xác định trụ (*cylinder*) nào sẽ được sử dụng, mức rẽ nhánh thứ hai xác định rãnh (*track*) thích hợp trên trụ đó, và mức thứ ba chứa chính các bản ghi. Phương pháp này được gọi là tổ chức tệp *tuần tự có chỉ mục* (*indexed-sequential* — xem *JACM* **16** (1969), 569–571).

R. Muntz và R. Uzgalis [*Proc. Princeton Conf. on Inf. Sciences and Systems* **4** (1970), 345–349] đã đề xuất việc sửa đổi phương pháp tìm kiếm và chèn trên cây, Thuật toán 6.2.2T, sao cho tất cả các phép chèn đều đi vào các nút thuộc cùng trang với nút cha của chúng bất cứ khi nào có thể; nếu trang đó đã đầy, một trang mới sẽ được bắt đầu bất cứ khi nào có thể. Nếu số lượng trang là không giới hạn, và nếu dữ liệu đến theo thứ tự ngẫu nhiên, có thể chứng minh được rằng số lần truy cập trang trung bình xấp xỉ bằng $H_N / (H_m - 1)$, chỉ nhiều hơn một chút so với mức chúng ta sẽ thu được trong cây $m$-phân tốt nhất có thể. (Xem bài tập 8.)

**B-cây (B-trees).** Một cách tiếp cận mới cho tìm kiếm ngoại thông qua rẽ nhánh cây nhiều chiều đã được khám phá vào năm 1970 bởi R. Bayer và E. McCreight [*Acta Informa-*

<!-- [Vol. 3 | Book Page 483 | PDF Page 494] -->
<a id="page-483"></a>

*tica* **1** (1972), 173–189], và một cách độc lập vào khoảng cùng thời gian đó bởi M. Kaufman [chưa xuất bản]. Ý tưởng của họ, dựa trên một loại cấu trúc dữ liệu mới đa năng được gọi là *B-cây* (*B-tree*), cho phép vừa tìm kiếm vừa cập nhật một tệp lớn với hiệu quả được đảm bảo trong trường hợp xấu nhất, sử dụng các thuật toán tương đối đơn giản.

Một *B-cây bậc $m$* là một cây thỏa mãn các tính chất sau đây:
- i) Mọi nút có nhiều nhất là $m$ nút con.
- ii) Mọi nút, ngoại trừ nút gốc và các lá, có ít nhất là $m/2$ nút con.
- iii) Nút gốc có ít nhất là $2$ nút con (trừ phi bản thân nó là một lá).
- iv) Tất cả các lá đều xuất hiện ở cùng một mức, và không mang thông tin nào.
- v) Một nút không phải lá có $k$ nút con thì chứa $k - 1$ khóa.

(Như thường lệ, một "lá" là một nút tận cùng, tức nút không có con. Vì các lá không mang thông tin nào, chúng ta có thể coi chúng như những nút ngoài không thực sự nằm trong cây, sao cho $\Lambda$ là một con trỏ trỏ tới một lá.)

Hình 30 hiển thị một $B$-cây bậc $7$. Mỗi nút (ngoại trừ nút gốc và các lá) có từ $\lceil 7/2 \rceil$ đến $7$ nút con, nên nó chứa $3$, $4$, $5$, hoặc $6$ khóa. Nút gốc được phép chứa từ $1$ đến $6$ khóa; trong trường hợp này nó có $2$ khóa. Tất cả các lá đều nằm ở mức $3$. Lưu ý rằng (a) các khóa xuất hiện theo thứ tự tăng dần từ trái sang phải, sử dụng một sự mở rộng tự nhiên của khái niệm thứ tự đối xứng; và (b) số lượng lá lớn hơn đúng một đơn vị so với số lượng khóa.

Các $B$-cây bậc $1$ hoặc $2$ hiển nhiên không có gì thú vị, nên chúng ta sẽ chỉ xét trường hợp $m \ge 3$. Các cây 2-3 được định nghĩa ở cuối Mục 6.2.3 tương đương với các $B$-cây bậc $3$. (Bayer và McCreight chỉ xét trường hợp $m$ lẻ; một số tác giả coi một $B$-cây bậc $m$ là cái mà chúng ta đang gọi là một $B$-cây bậc $2m + 1$.)

Một nút chứa $j$ khóa và $j + 1$ con trỏ có thể được biểu diễn dưới dạng

![Công thức (1): Biểu diễn nút B-cây](../../assets/vol3/fig_06_2_4_eq01_btree_node.png)

$$\text{NODE}(\texttt{P}) = (\texttt{P}_0, K_1, \texttt{P}_1, K_2, \texttt{P}_2, \dots, \texttt{P}_{j-1}, K_j, \texttt{P}_j) \tag{1}$$

trong đó $K_1 < K_2 < \dots < K_j$ và $\texttt{P}_i$ trỏ tới cây con dành cho các khóa nằm giữa $K_i$ và $K_{i+1}$. Do đó việc tìm kiếm trong một $B$-cây khá đơn giản: Sau khi nút (1) đã được nạp vào bộ nhớ trong, chúng ta tìm kiếm đối số cho trước trong số các khóa $K_1, K_2, \dots, K_j$. (Khi $j$ lớn, có lẽ chúng ta thực hiện tìm kiếm nhị phân; nhưng khi $j$ hơi nhỏ, tìm kiếm tuần tự là tốt nhất.) Nếu phép tìm kiếm thành công, chúng ta đã tìm thấy khóa mong muốn; nhưng nếu phép tìm kiếm không thành công vì đối số nằm giữa $K_i$ và $K_{i+1}$, chúng ta nạp nút được chỉ định bởi $\texttt{P}_i$ và tiếp tục quá trình. Con trỏ $\texttt{P}_0$ được sử dụng nếu đối số nhỏ hơn $K_1$, và $\texttt{P}_j$ được sử dụng nếu đối số lớn hơn $K_j$. Nếu $\texttt{P}_i = \Lambda$, phép tìm kiếm không thành công.

Điểm hay của $B$-cây là phép chèn cũng khá đơn giản. Hãy xét Hình 30 làm ví dụ; mỗi lá tương ứng với một vị trí nơi một phép chèn mới có thể diễn ra. Nếu chúng ta muốn chèn khóa mới $337$, ta chỉ việc đổi

<!-- [Vol. 3 | Book Page 484 | PDF Page 495] -->
<a id="page-484"></a>

![Hình 30. Một B-cây bậc 7, với tất cả các lá ở mức 3. Mỗi nút chứa 3, 4, 5, hoặc 6 khóa. Lá đứng trước khóa 449 được đánh dấu A; xem (8).](../../assets/vol3/fig_06_30_btree_order_7.png)

<!-- [Vol. 3 | Book Page 485 | PDF Page 496] -->
<a id="page-485"></a>

nút thích hợp từ

![Công thức (2): Chèn khóa 337 vào một nút](../../assets/vol3/fig_06_2_4_eq02_insert_337.png)

$$(\texttt{P}_0, 307, \texttt{P}_1, 313, \texttt{P}_2, 331, \texttt{P}_3, 347, \texttt{P}_4) \quad\text{thành}\quad (\texttt{P}_0, 307, \texttt{P}_1, 313, \texttt{P}_2, 331, \texttt{P}'_2, 337, \texttt{P}_3, 347, \texttt{P}_4). \tag{2}$$

Mặt khác, nếu chúng ta muốn chèn khóa mới $071$, sẽ không còn chỗ trống vì nút tương ứng ở mức $2$ đã "đầy". Trường hợp này có thể được xử lý bằng cách tách nút đó thành hai phần, với ba khóa ở mỗi phần, và đẩy khóa ở giữa lên mức $1$:

![Công thức (3): Tách một nút đầy khi chèn khóa 071](../../assets/vol3/fig_06_2_4_eq03_split_071.png)

$$(041, 047, 059, 067, 071, 073, 083) \quad\text{trở thành}\quad (041, 047, 059) \text{ và } (071, 073, 083) \text{ với } 067 \text{ được đẩy lên.} \tag{3}$$

Tổng quát, nếu chúng ta muốn chèn một mục mới vào một $B$-cây bậc $m$, khi tất cả các lá đều ở mức $l$, chúng ta chèn khóa mới vào nút thích hợp ở mức $l - 1$. Nếu nút đó giờ đây chứa $m$ khóa, tức có dạng (1) với $j = m$, chúng ta tách nó thành hai nút

![Công thức (4): Tách một nút gồm m khóa thành hai nút](../../assets/vol3/fig_06_2_4_eq04_general_split.png)

$$\text{NODE}(\texttt{P}) = (\texttt{P}_0, K_1, \texttt{P}_1, \dots, K_{\lceil m/2 \rceil - 1}, \texttt{P}_{\lceil m/2 \rceil - 1}) \quad\text{và}\quad \text{NODE}(\texttt{P}') = (\texttt{P}_{\lceil m/2 \rceil}, K_{\lceil m/2 \rceil + 1}, \texttt{P}_{\lceil m/2 \rceil + 1}, \dots, K_m, \texttt{P}_m) \tag{4}$$

rồi chèn khóa $K_{\lceil m/2 \rceil}$ vào nút cha của nút ban đầu. (Như vậy con trỏ $\texttt{P}$ trong nút cha được thay thế bằng dãy $\texttt{P}, K_{\lceil m/2 \rceil}, \texttt{P}'$.) Phép chèn này có thể làm cho nút cha chứa $m$ khóa, và nếu vậy, nó cũng cần được tách theo đúng cách như thế. (Hình 27 ở mục trước minh họa trường hợp $m = 3$.) Nếu chúng ta cần tách nút gốc, vốn không có nút cha, ta chỉ việc tạo một nút gốc mới chứa khóa duy nhất $K_{\lceil m/2 \rceil}$; cây sẽ cao thêm một mức trong trường hợp này.

Thủ tục chèn này bảo toàn gọn gàng tất cả các tính chất của $B$-cây; để cảm nhận trọn vẹn vẻ đẹp của ý tưởng này, độc giả nên làm bài tập 1. Cây về cơ bản phát triển hướng lên từ đỉnh, thay vì hướng xuống từ đáy, bởi vì nó chỉ tăng chiều cao khi nút gốc bị tách.

Phép xóa khỏi $B$-cây chỉ phức tạp hơn một chút so với phép chèn (xem bài tập 6).

**Các cận trên cho thời gian chạy.** Bây giờ hãy xem có bao nhiêu nút phải được truy cập trong trường hợp xấu nhất khi tìm kiếm trong một $B$-cây bậc $m$. Giả sử rằng có $N$ khóa, và $N + 1$ lá xuất hiện ở mức $l$. Khi đó số nút ở các mức $1, 2, 3, \dots$ ít nhất là $2, 2\lceil m/2 \rceil, 2\lceil m/2 \rceil^2, \dots$; do đó
$$N + 1 \ge 2\lceil m/2 \rceil^{l-1}. \tag{5}$$
Nói cách khác,
$$l \le 1 + \log_{\lceil m/2 \rceil}\!\left(\frac{N + 1}{2}\right); \tag{6}$$

<!-- [Vol. 3 | Book Page 486 | PDF Page 497] -->
<a id="page-486"></a>

điều này có nghĩa là, chẳng hạn, nếu $N = 1{,}999{,}998$ và $m = 199$, thì $l$ nhiều nhất là $3$. Vì chúng ta cần truy cập nhiều nhất là $l$ nút trong một lần tìm kiếm, công thức này đảm bảo rằng thời gian chạy là khá nhỏ.

Khi một khóa mới đang được chèn vào, chúng ta có thể phải tách tới $l$ nút. Tuy nhiên, số nút trung bình cần phải tách nhỏ hơn nhiều, bởi vì tổng số lần tách xảy ra trong khi toàn bộ cây đang được xây dựng chỉ đúng bằng tổng số nút trong của cây trừ đi $l$. Nếu có $p$ nút trong, thì có ít nhất $1 + (\lceil m/2 \rceil - 1)(p - 1)$ khóa; do đó
$$p \le 1 + \frac{N - 1}{\lceil m/2 \rceil - 1}. \tag{7}$$
Từ đó suy ra rằng số lần trung bình chúng ta cần tách một nút trong khi xây dựng một cây gồm $N$ khóa là nhỏ hơn $1/(\lceil m/2 \rceil - 1)$ lần tách cho mỗi lần chèn.

**Các tinh chỉnh và biến thể.** Có một số cách để cải tiến cấu trúc $B$-cây cơ bản được định nghĩa ở trên, bằng cách phá vỡ các quy tắc một chút.

Trước hết, chúng ta lưu ý rằng tất cả các con trỏ trong các nút ở mức $l - 1$ đều là $\Lambda$, và không có con trỏ nào ở các mức khác là $\Lambda$. Điều này thường dẫn đến một lượng không gian lãng phí đáng kể, nên chúng ta có thể tiết kiệm cả thời gian lẫn không gian bằng cách loại bỏ tất cả các $\Lambda$ và sử dụng một giá trị $m$ khác cho tất cả các nút "đáy". Việc sử dụng hai giá trị $m$ khác nhau này không làm hỏng thuật toán chèn, bởi vì cả hai nửa của một nút đang bị tách đều ở lại trên cùng mức với nút ban đầu. Thực tế chúng ta có thể định nghĩa một $B$-cây suy rộng có các bậc $m_1, m_2, m_3, \dots$ bằng cách yêu cầu tất cả các nút không phải gốc ở mức $l - k$ phải có từ $m_k/2$ đến $m_k$ nút con; một $B$-cây như vậy có các giá trị $m$ khác nhau ở mỗi mức, thế nhưng thuật toán chèn về cơ bản vẫn hoạt động như trước.

Để đẩy ý tưởng trong đoạn văn trên đi xa hơn nữa, chúng ta có thể sử dụng một định dạng nút hoàn toàn khác ở mỗi mức của cây, và ta cũng có thể lưu trữ thông tin trong các lá. Đôi khi các khóa chỉ chiếm một phần nhỏ của các bản ghi trong một tệp, và trong những trường hợp như vậy sẽ là một sai lầm nếu lưu trữ toàn bộ các bản ghi trong các nút nhánh ở gần gốc của cây; điều này sẽ làm cho $m$ quá nhỏ để có thể rẽ nhánh nhiều chiều một cách hiệu quả.

Do đó chúng ta có thể xem xét lại Hình 30, tưởng tượng rằng tất cả các bản ghi của tệp giờ đây được lưu trữ trong các lá, và chỉ có một vài khóa được nhân bản trong các nút nhánh. Dưới cách hiểu này, lá tận cùng bên trái chứa tất cả các bản ghi có khóa $\le 011$; lá được đánh dấu $A$ chứa tất cả các bản ghi có khóa thỏa mãn
$$439 < K \le 449; \tag{8}$$
v.v. Dưới cách hiểu này, các nút lá phát triển và tách giống hệt như các nút nhánh, ngoại trừ việc một bản ghi không bao giờ được đẩy từ một lá lên mức kế tiếp. Như vậy các lá luôn được lấp đầy ít nhất một nửa sức chứa. Một khóa mới đi vào phần không phải lá của cây bất cứ khi nào một lá bị tách. Nếu mỗi lá được liên kết tới lá kế tiếp của nó theo thứ tự đối xứng, chúng ta có thêm khả năng duyệt tệp cả tuần tự lẫn ngẫu nhiên một cách hiệu quả và thuận tiện. Biến thể này được biết đến với tên gọi $B^+$-cây (*$B^+$-tree*).

<!-- [Vol. 3 | Book Page 487 | PDF Page 498] -->
<a id="page-487"></a>

Một số tính toán của S. P. Ghosh và M. E. Senko [*JACM* **16** (1969), 569–579] gợi ý rằng có thể sẽ là một ý tưởng hay nếu làm cho các lá khá lớn, chẳng hạn dài tới khoảng $10$ trang liên tiếp. Bằng cách nội suy tuyến tính trong miền khóa đã biết của mỗi lá, chúng ta có thể đoán xem trang nào trong số $10$ trang có khả năng chứa một đối số tìm kiếm cho trước. Nếu đoán sai, chúng ta mất thời gian, nhưng các thực nghiệm chỉ ra rằng sự mất mát này có thể ít hơn lượng thời gian mà chúng ta tiết kiệm được nhờ làm giảm kích thước của cây.

T. H. Martin [chưa xuất bản] đã chỉ ra rằng ý tưởng nền tảng của $B$-cây cũng có thể được sử dụng cho các khóa *có độ dài biến thiên*. Chúng ta không cần đặt các cận $[m/2\,..\,m]$ lên số nút con của mỗi nút; thay vào đó, ta có thể chỉ cần nói rằng mỗi nút nên chứa đầy ít nhất khoảng một nửa dữ liệu. Cơ chế chèn và tách vẫn hoạt động tốt, ngay cả khi số lượng khóa chính xác trên mỗi nút phụ thuộc vào việc các khóa đó dài hay ngắn. Tuy nhiên, không nên cho phép các khóa trở nên quá dài, nếu không chúng có thể làm rối tung mọi thứ. (Xem bài tập 5.)

Một cải biên quan trọng khác đối với lược đồ $B$-cây cơ bản là ý tưởng *tràn* (*overflow*) do Bayer và McCreight giới thiệu. Ý tưởng là cải thiện thuật toán chèn bằng cách cưỡng lại sự cám dỗ tách nút quá thường xuyên; một phép quay cục bộ được sử dụng để thay thế. Giả sử chúng ta có một nút bị quá đầy vì nó chứa $m$ khóa và $m + 1$ con trỏ; thay vì tách nó, trước hết chúng ta có thể nhìn sang nút anh em của nó ở bên phải, giả sử đang có $j$ khóa và $j + 1$ con trỏ. Trong nút cha có một khóa $\bar{K}_f$ ngăn cách các khóa của hai nút anh em; theo sơ đồ,

![Công thức (9): Hai nút anh em ngăn cách bởi K_f trong nút cha](../../assets/vol3/fig_06_2_4_eq09_overflow_siblings.png)

$$\text{Nút cha: } (\dots, \texttt{P}, \bar{K}_f, \texttt{P}', \dots); \quad \text{NODE}(\texttt{P}) = (\texttt{P}_0, K_1, \texttt{P}_1, \dots, K_m, \texttt{P}_m), \quad \text{NODE}(\texttt{P}') = (\texttt{P}'_0, K'_1, \texttt{P}'_1, \dots, K'_j, \texttt{P}'_j). \tag{9}$$

Nếu $j < m - 1$, một sự sắp xếp lại đơn giản sẽ làm cho việc tách nút trở nên không cần thiết: Chúng ta để lại $\lfloor (m + j)/2 \rfloor$ khóa trong nút bên trái, thay thế $\bar{K}_f$ bằng $K_{\lfloor (m+j)/2 \rfloor + 1}$ trong nút cha, và đưa $\lceil (m + j)/2 \rceil$ khóa còn lại (bao gồm cả $\bar{K}_f$) cùng các con trỏ tương ứng vào nút bên phải. Như vậy nút đầy "tràn sang" nút anh em của nó. Mặt khác, nếu nút anh em đã đầy sẵn ($j = m - 1$), chúng ta có thể tách *cả hai* nút, tạo thành ba nút mà mỗi nút đầy khoảng hai phần ba, chứa lần lượt $\lfloor (2m - 2)/3 \rfloor$, $\lfloor (2m - 1)/3 \rfloor$, và $\lfloor 2m/3 \rfloor$ khóa:

![Công thức (10): Tách hai nút anh em đầy thành ba nút](../../assets/vol3/fig_06_2_4_eq10_three_way_split.png)

$$\text{Nút cha: } (\dots, \texttt{P}, K_{\lfloor (2m+1)/3 \rfloor}, \texttt{P}'', K'_{\lfloor (m-1)/3 \rfloor}, \texttt{P}', \dots). \tag{10}$$

Nếu nút ban đầu không có nút anh em bên phải, chúng ta có thể nhìn sang nút anh em bên trái của nó theo cách về cơ bản giống hệt như vậy. (Nếu nút ban đầu có cả nút anh em bên phải lẫn nút anh em bên trái, chúng ta thậm chí có thể kiềm chế không tách ra một nút mới trừ phi *cả hai* nút anh em bên trái và bên phải đều đã đầy.) Cuối cùng, nếu nút ban đầu cần tách hoàn toàn không có nút anh em nào cả, thì nó phải là

<!-- [Vol. 3 | Book Page 488 | PDF Page 499] -->
<a id="page-488"></a>

nút gốc; chúng ta có thể thay đổi định nghĩa của $B$-cây, cho phép nút gốc chứa tới $2\lfloor (2m - 2)/3 \rfloor$ khóa, sao cho khi nút gốc bị tách nó sẽ tạo ra hai nút mỗi nút có $\lfloor (2m - 2)/3 \rfloor$ khóa.

Hiệu quả của tất cả các chi tiết kỹ thuật trong đoạn văn trên là tạo ra một giống cây ưu việt hơn, hãy gọi là một $B^*$-cây bậc $m$, có thể được định nghĩa như sau:
- i) Mọi nút ngoại trừ nút gốc có nhiều nhất là $m$ nút con.
- ii) Mọi nút, ngoại trừ nút gốc và các lá, có ít nhất là $(2m - 1)/3$ nút con.
- iii) Nút gốc có ít nhất là $2$ và nhiều nhất là $2\lfloor (2m - 2)/3 \rfloor + 1$ nút con.
- iv) Tất cả các lá đều xuất hiện ở cùng một mức.
- v) Một nút không phải lá có $k$ nút con thì chứa $k - 1$ khóa.

Thay đổi quan trọng nằm ở điều kiện (ii), khẳng định rằng chúng ta tận dụng ít nhất hai phần ba không gian khả dụng trong mỗi nút. Thay đổi này không chỉ sử dụng không gian hiệu quả hơn, mà còn làm cho quá trình tìm kiếm nhanh hơn, bởi vì chúng ta có thể thay thế $\lceil m/2 \rceil$ bằng $\lceil (2m - 1)/3 \rceil$ trong (6) và (7). Tuy nhiên, quá trình chèn sẽ chậm đi, bởi vì các nút có xu hướng đòi hỏi nhiều sự chăm sóc hơn khi chúng đầy dần lên; xem B. Zhang và M. Hsu, *Acta Informatica* **26** (1989), 421–438, để biết một phân tích xấp xỉ về những sự đánh đổi có liên quan.

Ở thái cực ngược lại, đôi khi sẽ tốt hơn nếu để các nút đầy ít hơn một nửa trong một cây thay đổi khá thường xuyên, đặc biệt nếu các phép chèn có xu hướng áp đảo các phép xóa. Tình huống này đã được phân tích bởi T. Johnson và D. Shasha, *J. Comput. Syst. Sci.* **47** (1993), 45–76.

Có lẽ độc giả đã hoài nghi về $B$-cây bởi vì bậc của nút gốc có thể thấp tới mức $2$. Tại sao chúng ta lại phải lãng phí cả một lần truy cập đĩa chỉ cho một quyết định $2$ nhánh?! Một lược đồ đệm đơn giản, được gọi là *thay thế trang ít được dùng gần đây nhất* (*least-recently-used page replacement* — LRU), sẽ khắc phục sự phản đối này; chúng ta có thể lưu giữ một vài bộ đệm thông tin trong bộ nhớ trong, sao cho có thể tránh được các lệnh đọc đầu vào khi trang tương ứng đã có mặt sẵn. Dưới lược đồ này, các thuật toán tìm kiếm hoặc chèn phát ra các lệnh "đọc ảo" (*virtual read*) mà chỉ được dịch thành các lệnh nhập thực sự khi trang cần thiết không nằm trong bộ nhớ; một lệnh "giải phóng" (*release*) tiếp theo sẽ được phát ra khi bộ đệm đã được đọc và có thể đã được sửa đổi bởi thuật toán. Khi cần một lần đọc thực sự, bộ đệm được giải phóng cách đây lâu nhất sẽ được chọn; chúng ta ghi bộ đệm đó ra ngoài nếu nội dung của nó đã thay đổi kể từ khi được đọc vào, rồi sau đó đọc trang mong muốn vào bộ đệm đã chọn.

Vì số mức trong cây nhìn chung là nhỏ so với số lượng bộ đệm, lược đồ phân trang này sẽ đảm bảo rằng trang gốc luôn có mặt trong bộ nhớ; và nếu nút gốc chỉ có $2$ hoặc $3$ nút con, các trang ở mức một hầu như chắc chắn cũng sẽ ở lại trong đó. Bất kỳ trang nào có thể cần phải tách trong một phép chèn đều tự động có mặt sẵn trong bộ nhớ khi cần đến, bởi vì chúng sẽ được ghi nhớ từ phép tìm kiếm ngay trước đó.

Các thực nghiệm của E. McCreight đã chỉ ra rằng chính sách này khá thành công. Ví dụ, ông thấy rằng với $10$ bộ đệm và $m = 121$, quá trình chèn

<!-- [Vol. 3 | Book Page 489 | PDF Page 500] -->
<a id="page-489"></a>

$100{,}000$ khóa theo thứ tự tăng dần chỉ đòi hỏi $22$ lệnh đọc thực sự, và chỉ $857$ lệnh ghi thực sự; như vậy phần lớn hoạt động diễn ra trong bộ nhớ trong. Hơn nữa, cây chỉ chứa $835$ nút, chỉ cao hơn đúng một nút so với giá trị nhỏ nhất có thể $\lceil 100000/(m - 1) \rceil = 834$; như vậy hiệu suất sử dụng bộ nhớ đạt gần $100$ phần trăm. Đối với thực nghiệm này, ông đã sử dụng kỹ thuật tràn, nhưng chỉ với việc tách nút $2$ chiều như trong (4), chứ không phải tách $3$ chiều như trong (10). (Xem bài tập 3.)

Trong một thực nghiệm khác, một lần nữa với $10$ bộ đệm và $m = 121$ cùng kỹ thuật tràn, ông đã chèn $5000$ khóa vào một cây ban đầu rỗng, theo thứ tự *ngẫu nhiên*; quá trình này tạo ra một cây $2$ mức với $48$ nút (hiệu suất sử dụng bộ nhớ $87$ phần trăm), sau khi thực hiện $2762$ lần đọc thực sự và $2739$ lần ghi thực sự. Sau đó $1000$ lần tìm kiếm ngẫu nhiên đòi hỏi $786$ lần đọc thực sự. Cùng thực nghiệm đó nhưng *không có* tính năng tràn đã tạo ra một cây $2$ mức với $62$ nút (hiệu suất sử dụng bộ nhớ $67$ phần trăm), sau khi thực hiện $2743$ lần đọc thực sự và $2800$ lần ghi thực sự; $1000$ lần tìm kiếm ngẫu nhiên tiếp theo đòi hỏi $836$ lần đọc thực sự. Điều này cho thấy không chỉ lược đồ phân trang có hiệu quả mà việc xử lý tràn cục bộ trước khi quyết định tách một nút cũng là một cách làm khôn ngoan.

Andrew Yao đã chứng minh rằng số nút trung bình sau các phép chèn ngẫu nhiên không có tính năng tràn sẽ là
$$N/(m \ln 2) + O(N/m^2),$$
với $N$ và $m$ lớn, nên hiệu suất sử dụng bộ nhớ sẽ xấp xỉ bằng $\ln 2 = 69.3$ phần trăm [*Acta Informatica* **9** (1978), 159–170]. Xem thêm các phân tích chi tiết hơn của B. Eisenbarth, N. Ziviani, G. H. Gonnet, K. Mehlhorn, và D. Wood, *Information and Control* **55** (1982), 125–174; R. A. Baeza-Yates, *Acta Informatica* **26** (1989), 439–471.

$B$-cây đã trở nên phổ biến ngay sau khi chúng được phát minh. Xem, chẳng hạn, bài báo của Douglas Comer trên *Computing Surveys* **11** (1979), 121–138, 412, thảo luận về những bước phát triển ban đầu và mô tả một hệ thống được sử dụng rộng rãi có tên là VSAM (*Virtual Storage Access Method*) do Tập đoàn IBM phát triển. Một trong những cải tiến của VSAM là nhân bản các khối trên một rãnh đĩa để giảm thiểu thời gian trễ quay đĩa (*latency time*).

Hai trong số những bước phát triển thú vị nhất của chiến lược $B$-cây cơ bản đáng tiếc lại được đặt những cái tên gần như giống hệt nhau: “*SB*-cây” và “SB-cây”. *SB*-cây của P. E. O’Neil [*Acta Inf.* **29** (1992), 241–265] được thiết kế để giảm thiểu thời gian vào/ra đĩa bằng cách cấp phát các bản ghi lân cận vào cùng một rãnh hoặc trụ, duy trì hiệu quả trong các ứng dụng mà nhiều bản ghi liên tiếp cần được truy cập cùng một lúc; trong trường hợp này “*SB*” được in nghiêng và chữ *S* hàm ý “tuần tự” (*sequential*). SB-cây của P. Ferragina và R. Grossi [*STOC* **27** (1995), 693–702; *SODA* **7** (1996), 373–382] là một sự kết hợp thanh lịch giữa cấu trúc $B$-cây với cây Patricia mà chúng ta sẽ xem xét ở Mục 6.3; trong trường hợp này “SB” được in đứng và chữ S hàm ý “xâu ký tự” (*string*). SB-cây có nhiều ứng dụng cho việc xử lý văn bản quy mô lớn, và chúng cung cấp nền tảng để sắp xếp hiệu quả các xâu có độ dài biến thiên trên đĩa [xem Arge, Ferragina, Grossi, và Vitter, *STOC* **29** (1997), 540–548].

<!-- [Vol. 3 | Book Page 490 | PDF Page 501] -->
<a id="page-490"></a>

### BÀI TẬP

**1.** $[10]$ $B$-cây bậc $7$ nào sẽ thu được sau khi khóa $613$ được chèn vào Hình 30? (Không sử dụng kỹ thuật tràn.)

**2.** $[15]$ Làm bài tập 1, nhưng sử dụng kỹ thuật tràn, với phép tách $3$ chiều như trong (10).

► **3.** $[23]$ Giả sử chúng ta chèn các khóa $1, 2, 3, \dots$ theo thứ tự tăng dần vào một $B$-cây bậc $101$ ban đầu rỗng. Khóa nào làm cho các lá nằm ở mức $4$ lần đầu tiên
- a) khi chúng ta không sử dụng kỹ thuật tràn?
- b) khi chúng ta sử dụng kỹ thuật tràn và chỉ tách $2$ chiều như trong (4)?
- c) khi chúng ta sử dụng một $B^*$-cây bậc $101$, có kỹ thuật tràn và tách $3$ chiều như trong (10)?

**4.** $[21]$ (Bayer và McCreight.) Hãy giải thích cách xử lý các phép chèn vào một $B$-cây suy rộng sao cho tất cả các nút ngoại trừ nút gốc và các lá sẽ được đảm bảo có ít nhất $\frac{3}{4}m - \frac{1}{2}$ nút con.

► **5.** $[21]$ Giả sử rằng một nút biểu diễn $1000$ vị trí ký tự của bộ nhớ ngoài. Nếu mỗi con trỏ chiếm $5$ ký tự, và nếu các khóa có độ dài biến thiên, dài từ $5$ đến $50$ ký tự nhưng luôn là bội số của $5$ ký tự, thì số vị trí ký tự tối thiểu bị chiếm chỗ trong một nút sau khi nó bị tách trong một phép chèn là bao nhiêu? (Chỉ xét một thủ tục tách đơn giản tương tự như thủ tục được mô tả trong bài cho các $B$-cây có khóa độ dài cố định, không có tràn; đẩy lên trên khóa nào làm cho hai phần còn lại có kích thước gần bằng nhau nhất.)

**6.** $[23]$ Thiết kế một thuật toán xóa cho $B$-cây.

**7.** $[28]$ Thiết kế một thuật toán ghép nối cho $B$-cây (xem Mục 6.2.3).

► **8.** $[HM37]$ Xét sự tổng quát hóa của phép chèn cây do Muntz và Uzgalis đề xuất, nơi mỗi trang có thể chứa $M$ khóa. Sau khi $N$ mục ngẫu nhiên đã được chèn vào một cây như vậy, sao cho có $N + 1$ nút ngoài, gọi $b_{Nk}^{(j)}$ là xác suất để một phép tìm kiếm không thành công đòi hỏi $k$ lần truy cập trang và kết thúc tại một nút ngoài có nút cha thuộc về một trang chứa $j$ khóa. Nếu $B_N^{(j)}(z) = \sum b_{Nk}^{(j)} z^k$ là hàm sinh tương ứng, hãy chứng minh rằng ta có $B_1^{(j)}(z) = \delta_{j1}z$ và
$$\begin{aligned}
B_N^{(j)}(z) &= \frac{N - j - 1}{N + 1} B_{N-1}^{(j)}(z) + \frac{j + 1}{N + 1} B_{N-1}^{(j-1)}(z), \qquad\text{với } 1 < j < M; \\
B_N^{(1)}(z) &= \frac{N - 2}{N + 1} B_{N-1}^{(1)}(z) + \frac{2z}{N + 1} B_{N-1}^{(M)}(z); \\
B_N^{(M)}(z) &= \frac{N - 1}{N + 1} B_{N-1}^{(M)}(z) + \frac{M + 1}{N + 1} B_{N-1}^{(M-1)}(z).
\end{aligned}$$
Tìm dáng điệu tiệm cận của $C'_N = \sum_{j=1}^M B_N^{(j)\prime}(1)$, số lần truy cập trang trung bình cho mỗi phép tìm kiếm không thành công. [*Gợi ý:* Biểu diễn hệ thức truy hồi theo ma trận
$$W(z) = \begin{pmatrix}
-3 & 0 & \dots & 0 & 2z \\
3 & -4 & \dots & 0 & 0 \\
0 & 4 & \dots & 0 & 0 \\
\vdots & \vdots & & \vdots & \vdots \\
0 & 0 & \dots & -M-1 & 0 \\
0 & 0 & \dots & M+1 & -2
\end{pmatrix},$$
và liên hệ $C'_N$ với một đa thức bậc $N$ theo $W(1)$.]

<!-- [Vol. 3 | Book Page 491 | PDF Page 502] -->
<a id="page-491"></a>

**9.** $[22]$ Ý tưởng $B$-cây có thể được sử dụng để truy xuất các mục của một danh sách tuyến tính theo vị trí thay vì theo giá trị khóa hay không? (Xem Thuật toán 6.2.3B.)

► **10.** $[35]$ Thảo luận cách thức một tệp lớn, được tổ chức dưới dạng một $B$-cây, có thể được sử dụng để truy cập và cập nhật đồng thời (*concurrent*) bởi một số lượng lớn người dùng cùng lúc, sao cho những người dùng ở các trang khác nhau hiếm khi gây cản trở lẫn nhau.

> *Little is known, even for otherwise equivalent algorithms,*
> *about the optimization of storage allocation,*
> *minimization of the number of required operations,*
> *and so on. This area of investigation*
> *must draw upon the most powerful resources*
> *of both pure and applied mathematics*
> *for further progress.*
> — ANTHONY G. OETTINGER (1961)
