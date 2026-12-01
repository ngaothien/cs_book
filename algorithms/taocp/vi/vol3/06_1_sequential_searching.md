<!-- [Vol. 3 | Book Page 392 | PDF Page 403] -->

# CHƯƠNG SÁU — TÌM KIẾM (SEARCHING)

> *Let's look at the record.*
> — AL SMITH (1928)

CHƯƠNG NÀY lẽ ra có thể được đặt một cái tên hoa mỹ hơn là "Lưu trữ và Truy xuất Thông tin" (*Storage and Retrieval of Information*); mặt khác, nó cũng có thể chỉ đơn giản được gọi là "Tra bảng" (*Table Look-Up*). Chúng ta quan tâm đến quá trình thu thập thông tin vào bộ nhớ máy tính sao cho sau đó thông tin ấy có thể được khôi phục nhanh nhất có thể. Đôi khi chúng ta phải đối mặt với lượng dữ liệu nhiều hơn mức thực sự có thể sử dụng, và cách khôn ngoan nhất có lẽ là quên đi và hủy bỏ phần lớn chúng; nhưng vào những lúc khác, việc lưu giữ và tổ chức các dữ kiện đã cho sao cho có thể truy xuất nhanh chóng lại vô cùng quan trọng.

Phần lớn chương này được dành để nghiên cứu một bài toán tìm kiếm rất đơn giản: làm thế nào để tìm thấy dữ liệu đã được lưu trữ ứng với một định danh cho trước. Ví dụ, trong một ứng dụng số học, chúng ta có thể muốn tìm $f(x)$ khi biết $x$ và một bảng các giá trị của $f$; trong một ứng dụng phi số học, chúng ta có thể muốn tìm bản dịch tiếng Anh của một từ tiếng Nga cho trước.

Tổng quát, chúng ta sẽ giả sử rằng một tập hợp gồm $N$ bản ghi (*records*) đã được lưu trữ, và bài toán đặt ra là định vị bản ghi thích hợp. Cũng giống như trong trường hợp sắp xếp, chúng ta giả định rằng mỗi bản ghi bao gồm một trường đặc biệt được gọi là *khóa* (*key*) của nó; thuật ngữ này đặc biệt thích hợp vì nhiều người vẫn dành rất nhiều thời gian mỗi ngày để đi tìm chìa khóa của mình. Nhìn chung, chúng ta yêu cầu $N$ khóa này phải phân biệt nhau, để mỗi khóa xác định duy nhất bản ghi của nó. Tập hợp tất cả các bản ghi được gọi là một *bảng* (*table*) hoặc *tệp* (*file*), trong đó từ "bảng" thường được dùng để chỉ một tệp nhỏ, còn "tệp" thường được dùng để chỉ một bảng lớn. Một tệp lớn hoặc một nhóm các tệp thường được gọi là một *cơ sở dữ liệu* (*database*).

Các thuật toán tìm kiếm được cung cấp một *đối số* (*argument*) cho trước, ký hiệu là $K$, và bài toán là tìm xem bản ghi nào nhận $K$ làm khóa của nó. Sau khi quá trình tìm kiếm hoàn tất, hai khả năng có thể xảy ra: Hoặc phép tìm kiếm *thành công* (*successful*), tức là đã định vị được bản ghi duy nhất chứa $K$; hoặc nó *không thành công* (*unsuccessful*), tức là đã xác định được rằng $K$ không có ở bất kỳ đâu. Sau một phép tìm kiếm không thành công, đôi khi người ta muốn đưa thêm một bản ghi mới chứa $K$ vào bảng; một phương pháp thực hiện việc này được gọi là thuật toán *tìm kiếm và chèn* (*search-and-insertion*). Một số thiết bị phần cứng được biết đến với tên gọi *bộ nhớ liên kết* (*associative memories*) giải quyết bài toán tìm kiếm một cách tự động, theo cách có phần giống với hoạt động của bộ não con người; nhưng chúng ta sẽ nghiên cứu các kỹ thuật tìm kiếm trên một máy tính số đa năng thông thường.

Mặc dù mục tiêu của việc tìm kiếm là tìm ra thông tin được lưu trữ trong bản ghi gắn với $K$, các thuật toán trong chương này nhìn chung đều bỏ qua mọi thứ ngoại trừ

<!-- [Vol. 3 | Book Page 393 | PDF Page 404] -->
bản thân các khóa. Trong thực tế, chúng ta có thể tìm thấy dữ liệu đi kèm một khi đã định vị được $K$; chẳng hạn, nếu $K$ xuất hiện tại ô nhớ $\text{TABLE} + i$, thì dữ liệu đi kèm (hoặc một con trỏ trỏ tới nó) có thể nằm ở ô nhớ $\text{TABLE} + i + 1$, hoặc ở $\text{DATA} + i$, v.v. Do đó, sẽ rất thuận tiện nếu ta lướt qua các chi tiết về những gì cần làm sau khi đã tìm thấy $K$ thành công.

Tìm kiếm là phần tốn thời gian nhất của nhiều chương trình, và việc thay thế một phương pháp tìm kiếm tồi bằng một phương pháp tốt thường dẫn đến sự gia tăng tốc độ đáng kể. Thực tế, chúng ta thường có thể sắp đặt dữ liệu hoặc cấu trúc dữ liệu sao cho loại bỏ hoàn toàn việc tìm kiếm, bằng cách đảm bảo rằng ta luôn biết chính xác nơi cần tìm thông tin mình muốn. Bộ nhớ liên kết là một cách phổ biến để đạt được điều này; ví dụ, một danh sách liên kết kép làm cho việc tìm kiếm phần tử đứng trước hoặc phần tử đứng sau của một mục cho trước trở nên không cần thiết. Một cách khác để tránh phải tìm kiếm xảy ra nếu chúng ta được phép tự do lựa chọn các khóa, vì khi đó ta hoàn toàn có thể chọn chúng là các số $\{1, 2, \ldots, N\}$; lúc ấy bản ghi chứa $K$ có thể đơn giản được đặt vào ô nhớ $\text{TABLE} + K$. Cả hai kỹ thuật này đều đã được sử dụng để loại bỏ việc tìm kiếm khỏi thuật toán sắp xếp tôpô được thảo luận ở Mục 2.2.3. Tuy nhiên, việc tìm kiếm hẳn sẽ là cần thiết nếu các đối tượng trong thuật toán sắp xếp tôpô được đặt tên bằng ký hiệu thay vì bằng số. Các thuật toán tìm kiếm hiệu quả hóa ra lại cực kỳ quan trọng trong thực tế.

Các phương pháp tìm kiếm có thể được phân loại theo nhiều cách. Chúng ta có thể chia chúng thành tìm kiếm nội (*internal*) so với tìm kiếm ngoại (*external*), giống hệt như cách chúng ta đã chia các thuật toán sắp xếp ở Chương 5 thành sắp xếp nội và sắp xếp ngoại. Hoặc chúng ta có thể chia các phương pháp tìm kiếm thành tìm kiếm tĩnh (*static*) so với tìm kiếm động (*dynamic*), trong đó "tĩnh" có nghĩa là nội dung của bảng về cơ bản không thay đổi (do đó điều quan trọng là giảm thiểu thời gian tìm kiếm mà không cần bận tâm đến thời gian thiết lập bảng), còn "động" có nghĩa là bảng thường xuyên chịu các phép chèn và có thể cả các phép xóa. Một cách thức thứ ba có thể dùng là phân loại các phương pháp tìm kiếm tùy theo việc chúng dựa trên các phép so sánh giữa các khóa hay dựa trên các tính chất chữ số (*digital properties*) của các khóa, tương tự như sự phân biệt giữa sắp xếp bằng so sánh và sắp xếp bằng phân phối. Cuối cùng, chúng ta có thể chia việc tìm kiếm thành những phương pháp sử dụng các khóa thực sự và những phương pháp làm việc với các khóa đã qua biến đổi.

Cách tổ chức của chương này về cơ bản là sự kết hợp của hai phương thức phân loại sau cùng. Mục 6.1 xem xét các phương pháp tìm kiếm tuần tự "vét cạn" (*brute force*), sau đó Mục 6.2 thảo luận những cải tiến có thể thực hiện dựa trên các phép so sánh giữa các khóa, sử dụng thứ tự chữ cái hoặc thứ tự số để điều khiển các quyết định. Mục 6.3 bàn về tìm kiếm theo chữ số (*digital searching*), và Mục 6.4 thảo luận một lớp các phương pháp quan trọng được gọi là kỹ thuật băm (*hashing techniques*), dựa trên các phép biến đổi số học đối với các khóa thực sự. Mỗi mục này đều khảo sát cả tìm kiếm nội lẫn tìm kiếm ngoại, trong cả trường hợp tĩnh lẫn trường hợp động; và mỗi mục đều chỉ ra những ưu điểm và nhược điểm tương đối của các thuật toán khác nhau.

Tìm kiếm và sắp xếp thường có mối liên hệ mật thiết với nhau. Ví dụ, hãy xét bài toán sau đây: *Cho hai tập hợp số, $A = \{a_1, a_2, \ldots, a_m\}$ và $B = \{b_1, b_2, \ldots, b_n\}$, hãy xác định xem có phải $A \subseteq B$ hay không.* Ba lời giải tự nhiên nảy sinh:

<!-- [Vol. 3 | Book Page 394 | PDF Page 405] -->

1. So sánh tuần tự từng $a_i$ với các $b_j$ cho đến khi tìm thấy một sự trùng khớp.
2. Sắp xếp các $a$ và các $b$, sau đó thực hiện một lượt duyệt tuần tự qua cả hai tệp, kiểm tra điều kiện thích hợp.
3. Đưa các $b_j$ vào một bảng, sau đó tìm kiếm từng phần tử $a_i$.

Mỗi lời giải này đều hấp dẫn đối với một miền giá trị khác nhau của $m$ và $n$. Lời giải 1 sẽ tốn khoảng $c_1 m n$ đơn vị thời gian với hằng số $c_1$ nào đó, và lời giải 2 sẽ tốn khoảng $c_2(m\lg m + n\lg n)$ đơn vị với hằng số $c_2$ (lớn hơn) nào đó. Với một phương pháp băm thích hợp, lời giải 3 sẽ tốn khoảng $c_3 m + c_4 n$ đơn vị thời gian với các hằng số $c_3$ và $c_4$ (còn lớn hơn nữa) nào đó. Từ đó suy ra rằng lời giải 1 tốt cho $m$ và $n$ rất nhỏ, nhưng lời giải 2 chẳng mấy chốc sẽ trở nên tốt hơn khi $m$ và $n$ lớn dần. Cuối cùng, lời giải 3 trở nên đáng chuộng hơn, cho tới khi $n$ vượt quá kích thước bộ nhớ trong; khi đó lời giải 2 thường lại vượt trội hơn cho đến khi $n$ trở nên lớn hơn rất nhiều nữa. Như vậy chúng ta có một tình huống mà ở đó sắp xếp đôi khi là một sự thay thế tốt cho tìm kiếm, và tìm kiếm đôi khi lại là một sự thay thế tốt cho sắp xếp.

Những bài toán tìm kiếm phức tạp hơn thường có thể được quy về trường hợp đơn giản hơn đang xét ở đây. Chẳng hạn, giả sử các khóa là những từ có thể bị viết sai chính tả đôi chút; chúng ta có thể vẫn muốn tìm ra bản ghi đúng bất chấp lỗi này. Nếu chúng ta tạo hai bản sao của tệp, một bản trong đó các khóa được xếp theo thứ tự từ điển thông thường và bản kia trong đó chúng được xếp thứ tự từ phải sang trái (như thể các từ được đánh vần ngược lại), thì một đối số tìm kiếm bị viết sai chính tả nhiều khả năng sẽ khớp tới một nửa chiều dài hoặc hơn với một mục từ trong một trong hai tệp này. Do đó, các phương pháp tìm kiếm của Mục 6.2 và 6.3 có thể được điều chỉnh để tìm ra khóa có lẽ đã được nhắm tới.

Một bài toán có liên quan đã nhận được sự chú ý đáng kể trong mối liên hệ với các hệ thống đặt vé hàng không, và trong các ứng dụng khác liên quan đến tên người khi có khả năng cao là tên sẽ bị viết sai chính tả do chữ viết tay xấu hoặc do đường truyền giọng nói. Mục tiêu là biến đổi đối số thành một mã nào đó có xu hướng gom tất cả các biến thể của cùng một tên lại với nhau. Dạng hiện đại sau đây của phương pháp "Soundex", một kỹ thuật vốn được phát triển bởi Margaret K. Odell và Robert C. Russell [xem *U.S. Patents 1261167* (1918), *1435663* (1922)], đã thường xuyên được sử dụng để mã hóa họ (*surnames*):

1. Giữ lại chữ cái đầu tiên của tên, và lược bỏ tất cả các lần xuất hiện của a, e, h, i, o, u, w, y ở các vị trí khác.
2. Gán các số sau đây cho các chữ cái còn lại đứng sau chữ cái đầu tiên:
   $$\begin{aligned}
   \text{b, f, p, v} &\to 1 \qquad\qquad & \text{l} &\to 4 \\
   \text{c, g, j, k, q, s, x, z} &\to 2 \qquad\qquad & \text{m, n} &\to 5 \\
   \text{d, t} &\to 3 \qquad\qquad & \text{r} &\to 6
   \end{aligned}$$
3. Nếu hai hay nhiều chữ cái có cùng mã vốn đứng kề nhau trong tên gốc (trước bước 1), hoặc đứng kề nhau ngoại trừ các chữ h và w xen giữa, hãy lược bỏ tất cả trừ chữ cái đầu tiên.
4. Chuyển sang dạng "chữ cái, chữ số, chữ số, chữ số" bằng cách thêm các chữ số 0 vào cuối (nếu có ít hơn ba chữ số), hoặc bằng cách bỏ bớt các chữ số tận cùng bên phải (nếu có nhiều hơn ba chữ số).

<!-- [Vol. 3 | Book Page 395 | PDF Page 406] -->

Ví dụ, các tên Euler, Gauss, Hilbert, Knuth, Lloyd, Łukasiewicz, và Wachs có các mã tương ứng là E460, G200, H416, K530, L300, L222, W200. Tất nhiên hệ thống này sẽ gom cả những cái tên hơi khác nhau lại cùng với những cái tên tương tự nhau; đúng bảy mã đó cũng sẽ thu được đối với Ellery, Ghosh, Heilbronn, Kant, Liddy, Lissajous, và Waugh. Và mặt khác, một vài cái tên có họ hàng với nhau như Rogers và Rodgers, hay Sinclair và St. Clair, hay Tchebysheff và Chebyshev, lại vẫn bị tách rời. Nhưng nhìn chung, mã Soundex làm tăng đáng kể cơ hội tìm thấy một cái tên dưới một trong những dạng cải trang của nó. [Để biết thêm thông tin, xem C. P. Bourne và D. F. Ford, *JACM* **8** (1961), 538–552; Leon Davidson, *CACM* **5** (1962), 169–171; *Federal Population Censuses 1790–1890* (Washington, D.C.: National Archives, 1971), 90.]

Khi sử dụng một lược đồ như Soundex, chúng ta không cần phải từ bỏ giả định rằng tất cả các khóa đều phân biệt; chúng ta có thể lập các danh sách chứa tất cả các bản ghi có mã tương đương, coi mỗi danh sách như một đơn vị.

Các cơ sở dữ liệu lớn có xu hướng làm cho quá trình truy xuất trở nên phức tạp hơn, bởi vì người ta thường muốn xem xét nhiều trường khác nhau của mỗi bản ghi như những khóa tiềm năng, cùng với khả năng định vị các mục khi chỉ một phần thông tin khóa được chỉ định. Ví dụ, cho một tệp lớn về các nghệ sĩ biểu diễn sân khấu, một nhà sản xuất có thể muốn tìm tất cả các nữ diễn viên đang thất nghiệp ở độ tuổi từ 25 đến 30 có tài khiêu vũ và nói giọng Pháp; cho một tệp lớn các số liệu thống kê bóng chày, một nhà báo thể thao có thể muốn xác định tổng số điểm (*runs*) mà đội Chicago White Sox ghi được trong năm 1964, ở hiệp thứ bảy của các trận đấu tối, trước các cầu thủ ném bóng thuận tay trái. Khi có một tệp dữ liệu lớn về bất kỳ chủ đề gì, con người thường thích đặt ra những câu hỏi phức tạp tùy ý. Quả thực, chúng ta có thể coi toàn bộ một thư viện như một cơ sở dữ liệu, và một người tìm kiếm có thể muốn tìm tất cả mọi thứ đã được xuất bản về truy xuất thông tin. Phần giới thiệu về các kỹ thuật cho những bài toán truy xuất theo *khóa phụ* (*secondary key* / đa thuộc tính) như vậy sẽ xuất hiện ở bên dưới trong Mục 6.5.

Trước khi đi vào nghiên cứu chi tiết về tìm kiếm, việc đặt mọi thứ dưới góc nhìn lịch sử có thể sẽ hữu ích. Trong kỷ nguyên trước máy tính, nhiều cuốn sách bảng lôgarit, bảng lượng giác, v.v. đã được biên soạn để các phép tính toán học có thể được thay thế bằng việc tra cứu. Cuối cùng, những bảng này được chuyển sang thẻ đục lỗ và được sử dụng cho các bài toán khoa học kết hợp với các máy so trộn (*collators*), máy phân loại (*sorters*), và máy đục lỗ sao chép (*duplicating punch machines*). Nhưng khi máy tính chương trình lưu trữ (*stored-program computers*) ra đời, chẳng bao lâu người ta nhận thấy rõ rằng việc tính lại $\log x$ hoặc $\cos x$ mỗi lần giờ đây rẻ hơn so với việc tra cứu câu trả lời trong một bảng.

Mặc dù bài toán sắp xếp đã nhận được sự quan tâm đáng kể ngay từ những ngày đầu tiên của máy tính, nhưng tương đối ít công trình được thực hiện về các thuật toán tìm kiếm. Với bộ nhớ trong nhỏ, và không có gì ngoài các phương tiện tuần tự như băng từ để lưu trữ các tệp lớn, việc tìm kiếm hoặc là dễ một cách tầm thường hoặc là hầu như bất khả thi.

Nhưng sự phát triển của các bộ nhớ truy cập ngẫu nhiên ngày càng lớn hơn trong suốt thập niên 1950 cuối cùng đã dẫn đến sự nhìn nhận rằng tìm kiếm tự thân nó là một bài toán thú vị. Sau nhiều năm phàn nàn về dung lượng không gian hạn chế trong các cỗ máy đời đầu, các lập trình viên đột nhiên phải đối mặt với lượng bộ nhớ lớn hơn mức họ biết cách sử dụng sao cho hiệu quả.

<!-- [Vol. 3 | Book Page 396 | PDF Page 407] -->

Những khảo sát đầu tiên về bài toán tìm kiếm đã được công bố bởi A. I. Dumey, *Computers & Automation* **5**, 12 (December 1956), 6–9; W. W. Peterson, *IBM J. Research & Development* **1** (1957), 130–146; A. D. Booth, *Information and Control* **1** (1958), 159–164; A. S. Douglas, *Comp. J.* **2** (1959), 1–9. Những khảo luận sâu rộng hơn đã được đưa ra sau đó bởi Kenneth E. Iverson, *A Programming Language* (New York: Wiley, 1962), 133–158, và bởi Werner Buchholz, *IBM Systems J.* **2** (1963), 86–111.

Trong những năm đầu thập niên 1960, một số thủ tục tìm kiếm mới đầy thú vị dựa trên cấu trúc cây đã được giới thiệu, như chúng ta sẽ thấy; và việc nghiên cứu về tìm kiếm vẫn đang tiếp diễn sôi nổi ở thời điểm hiện tại.

# 6.1. TÌM KIẾM TUẦN TỰ (SEQUENTIAL SEARCHING)

"HÃY BẮT ĐẦU TỪ ĐIỂM ĐẦU TIÊN, và tiếp tục đi cho đến khi bạn tìm thấy đúng khóa; khi đó hãy dừng lại." Thủ tục tuần tự này là cách hiển nhiên để tìm kiếm, và nó tạo thành một điểm khởi đầu hữu ích cho cuộc thảo luận của chúng ta về tìm kiếm bởi vì nhiều thuật toán tinh vi hơn đều được xây dựng dựa trên nó. Chúng ta sẽ thấy rằng tìm kiếm tuần tự ẩn chứa một số ý tưởng rất thú vị, bất chấp sự đơn giản của nó.

Thuật toán có thể được phát biểu chính xác hơn như sau:

**Thuật toán S** (*Tìm kiếm tuần tự*). Cho một bảng gồm các bản ghi $R_1, R_2, \ldots, R_N$, có các khóa tương ứng là $K_1, K_2, \ldots, K_N$, thuật toán này tìm kiếm một đối số cho trước $K$. Chúng ta giả sử rằng $N \ge 1$.

- **S1.** [Khởi tạo.] Đặt $i \leftarrow 1$.
- **S2.** [So sánh.] Nếu $K = K_i$, thuật toán kết thúc thành công.
- **S3.** [Tiến lên.] Tăng $i$ thêm $1$.
- **S4.** [Hết tệp?] Nếu $i \le N$, quay lại bước S2. Ngược lại, thuật toán kết thúc không thành công. $\quad\blacksquare$

Lưu ý rằng thuật toán này có thể kết thúc theo hai cách khác nhau, *thành công* (đã định vị được khóa mong muốn) hoặc *không thành công* (đã xác lập được rằng đối số cho trước không có mặt trong bảng). Điều tương tự cũng sẽ đúng với hầu hết các thuật toán khác trong chương này.

![Hình 1. Tìm kiếm tuần tự hay tìm kiếm "từ nhà này sang nhà khác".](../../assets/vol3/fig_06_01_sequential_search.png)

**Hình 1.** Tìm kiếm tuần tự hay tìm kiếm "từ nhà này sang nhà khác".

<!-- [Vol. 3 | Book Page 397 | PDF Page 408] -->

Một chương trình MIX có thể được viết ra ngay lập tức.

**Chương trình S** (*Tìm kiếm tuần tự*). Giả sử rằng $K_i$ xuất hiện tại ô nhớ $\text{KEY} + i$, và phần còn lại của bản ghi $R_i$ xuất hiện tại ô nhớ $\text{INFO} + i$. Chương trình sau đây sử dụng $\text{rA} \equiv K$, $\text{rI1} \equiv i - N$.

| Dòng | Loc | Op | Address | Số lần | Chú thích |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `LDA` | `K` | $1$ | **S1.** *Khởi tạo.* |
| *02* | | `ENT1` | `1-N` | $1$ | $i \leftarrow 1$. |
| *03* | `2H` | `CMPA` | `KEY+N,1` | $C$ | **S2.** *So sánh.* |
| *04* | | `JE` | `SUCCESS` | $C$ | Thoát nếu $K = K_i$. |
| *05* | | `INC1` | `1` | $C - S$ | **S3.** *Tiến lên.* |
| *06* | | `J1NP` | `2B` | $C - S$ | **S4.** *Hết tệp?* |
| *07* | `FAILURE` | `EQU` | `*` | $1 - S$ | Thoát nếu không có trong bảng. |

Tại vị trí `SUCCESS`, lệnh "`LDA INFO+N,1`" giờ đây sẽ đưa thông tin mong muốn vào rA. $\quad\blacksquare$

Việc phân tích chương trình này rất đơn giản; nó cho thấy thời gian chạy của Thuật toán S phụ thuộc vào hai đại lượng,
$$\begin{aligned}
C &= \text{số phép so sánh khóa;} \\
S &= 1 \text{ nếu thành công, } 0 \text{ nếu không thành công.}
\end{aligned}\tag{1}$$
Chương trình S tốn $5C - 2S + 3$ đơn vị thời gian. Nếu phép tìm kiếm tìm thấy thành công $K = K_i$, ta có $C = i$, $S = 1$; do đó tổng thời gian là $(5i + 1)u$. Mặt khác, nếu phép tìm kiếm không thành công, ta có $C = N$, $S = 0$, ứng với tổng thời gian là $(5N + 3)u$. Nếu mọi khóa đầu vào đều xuất hiện với xác suất bằng nhau, thì giá trị trung bình của $C$ trong một phép tìm kiếm thành công sẽ là
$$\frac{1 + 2 + \cdots + N}{N} = \frac{N + 1}{2};\tag{2}$$
tất nhiên độ lệch chuẩn khá lớn, vào khoảng $0.289N$ (xem bài tập 1).

Thuật toán ở trên chắc hẳn đã quen thuộc với tất cả các lập trình viên. Nhưng có quá ít người biết rằng đó *không* phải lúc nào cũng là cách đúng đắn để thực hiện tìm kiếm tuần tự! Một thay đổi đơn giản sẽ làm cho thuật toán nhanh hơn, trừ phi danh sách các bản ghi khá ngắn:

**Thuật toán Q** (*Tìm kiếm tuần tự nhanh*). Thuật toán này giống như Thuật toán S, ngoại trừ việc nó giả định có sự hiện diện của một bản ghi giả (*dummy record*) $R_{N+1}$ ở cuối tệp.

- **Q1.** [Khởi tạo.] Đặt $i \leftarrow 1$, và đặt $K_{N+1} \leftarrow K$.
- **Q2.** [So sánh.] Nếu $K = K_i$, chuyển sang Q4.
- **Q3.** [Tiến lên.] Tăng $i$ thêm $1$ và quay lại Q2.
- **Q4.** [Hết tệp?] Nếu $i \le N$, thuật toán kết thúc thành công; ngược lại nó kết thúc không thành công ($i = N + 1$). $\quad\blacksquare$

**Chương trình Q** (*Tìm kiếm tuần tự nhanh*). $\text{rA} \equiv K$, $\text{rI1} \equiv i - N$.

| Dòng | Loc | Op | Address | Số lần | Chú thích |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `LDA` | `K` | $1$ | **Q1.** *Khởi tạo.* |
| *02* | | `STA` | `KEY+N+1` | $1$ | $K_{N+1} \leftarrow K$. |

<!-- [Vol. 3 | Book Page 398 | PDF Page 409] -->

| Dòng | Loc | Op | Address | Số lần | Chú thích |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *03* | | `ENT1` | `-N` | $1$ | $i \leftarrow 0$. |
| *04* | | `INC1` | `1` | $C + 1 - S$ | **Q3.** *Tiến lên.* |
| *05* | | `CMPA` | `KEY+N,1` | $C + 1 - S$ | **Q2.** *So sánh.* |
| *06* | | `JNE` | `*-2` | $C + 1 - S$ | Tới Q3 nếu $K_i \ne K$. |
| *07* | | `J1NP` | `SUCCESS` | $1$ | **Q4.** *Hết tệp?* |
| *08* | `FAILURE` | `EQU` | `*` | $1 - S$ | Thoát nếu không có trong bảng. $\quad\blacksquare$ |

Tính theo hai đại lượng $C$ và $S$ trong phân tích của Chương trình S, thời gian chạy đã giảm xuống còn $(4C - 4S + 10)u$; đây là một sự cải tiến bất cứ khi nào $C \ge 6$ trong một phép tìm kiếm thành công, và bất cứ khi nào $N \ge 8$ trong một phép tìm kiếm không thành công.

Bước chuyển từ Thuật toán S sang Thuật toán Q tận dụng một nguyên lý tăng tốc quan trọng: Khi một vòng lặp trong cùng của chương trình kiểm tra hai hay nhiều điều kiện, chúng ta nên cố gắng rút gọn việc kiểm tra xuống chỉ còn một điều kiện.

Một kỹ thuật khác sẽ làm cho Chương trình Q *còn* nhanh hơn nữa.

**Chương trình $\text{Q}'$** (*Tìm kiếm tuần tự nhanh hơn*). $\text{rA} \equiv K$, $\text{rI1} \equiv i - N$.

| Dòng | Loc | Op | Address | Số lần | Chú thích |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *01* | `START` | `LDA` | `K` | $1$ | **Q1.** *Khởi tạo.* |
| *02* | | `STA` | `KEY+N+1` | $1$ | $K_{N+1} \leftarrow K$. |
| *03* | | `ENT1` | `-1-N` | $1$ | $i \leftarrow -1$. |
| *04* | `3H` | `INC1` | `2` | $\lfloor(C - S + 2)/2\rfloor$ | **Q3.** *Tiến lên.* (hai lần) |
| *05* | | `CMPA` | `KEY+N,1` | $\lfloor(C - S + 2)/2\rfloor$ | **Q2.** *So sánh.* |
| *06* | | `JE` | `4F` | $\lfloor(C - S + 2)/2\rfloor$ | Tới Q4 nếu $K = K_i$. |
| *07* | | `CMPA` | `KEY+N+1,1` | $\lfloor(C - S + 1)/2\rfloor$ | **Q2.** *So sánh.* (kế tiếp) |
| *08* | | `JNE` | `3B` | $\lfloor(C - S + 1)/2\rfloor$ | Tới Q3 nếu $K \ne K_{i+1}$. |
| *09* | | `INC1` | `1` | $(C - S) \bmod 2$ | Tăng $i$. |
| *10* | `4H` | `J1NP` | `SUCCESS` | $1$ | **Q4.** *Hết tệp?* |
| *11* | `FAILURE` | `EQU` | `*` | $1 - S$ | Thoát nếu không có trong bảng. $\quad\blacksquare$ |

Vòng lặp trong cùng đã được nhân đôi; điều này tránh được khoảng một nửa số lệnh "$i \leftarrow i + 1$", nhờ đó làm giảm thời gian chạy xuống còn
$$3.5C - 3.5S + 10 + \frac{(C - S) \bmod 2}{2}$$
đơn vị. Chúng ta đã tiết kiệm được 30 phần trăm thời gian chạy của Chương trình S khi tìm kiếm trên các bảng lớn; nhiều chương trình hiện có có thể được cải thiện theo cách này. Những ý tưởng tương tự cũng áp dụng được cho việc lập trình bằng các ngôn ngữ bậc cao. [Xem, ví dụ, D. E. Knuth, *Computing Surveys* **6** (1974), 266–269.]

Một biến thể nhỏ của thuật toán sẽ thích hợp nếu chúng ta biết rằng các khóa được xếp theo thứ tự tăng dần:

**Thuật toán T** (*Tìm kiếm tuần tự trong bảng có thứ tự*). Cho một bảng gồm các bản ghi $R_1, R_2, \ldots, R_N$ có các khóa theo thứ tự tăng dần $K_1 < K_2 < \cdots < K_N$, thuật toán này tìm kiếm một đối số cho trước $K$. Để thuận tiện và tăng tốc độ, thuật toán giả định rằng có một bản ghi giả $R_{N+1}$ có giá trị khóa là $K_{N+1} = \infty > K$.

- **T1.** [Khởi tạo.] Đặt $i \leftarrow 1$.
- **T2.** [So sánh.] Nếu $K \le K_i$, chuyển sang T4.
- **T3.** [Tiến lên.] Tăng $i$ thêm $1$ và quay lại T2.

<!-- [Vol. 3 | Book Page 399 | PDF Page 410] -->

- **T4.** [Bằng nhau?] Nếu $K = K_i$, thuật toán kết thúc thành công. Ngược lại, nó kết thúc không thành công. $\quad\blacksquare$

Nếu tất cả các khóa đầu vào đều có khả năng xảy ra ngang nhau, thuật toán này tốn thời gian trung bình về cơ bản giống như Thuật toán Q đối với một phép tìm kiếm thành công. Nhưng các phép tìm kiếm không thành công được thực hiện nhanh gấp khoảng hai lần, vì sự vắng mặt của một bản ghi có thể được xác lập nhanh hơn.

Mỗi thuật toán ở trên đều sử dụng các chỉ số dưới (*subscripts*) để ký hiệu các phần tử trong bảng. Việc mô tả các phương pháp thông qua các chỉ số dưới này rất thuận tiện, nhưng cùng những thủ tục tìm kiếm đó vẫn có thể được sử dụng cho các bảng có biểu diễn *liên kết* (*linked*), bởi vì dữ liệu đang được duyệt tuần tự. (Xem các bài tập 2, 3 và 4.)

**Tần suất truy cập.** Cho đến nay chúng ta vẫn giả định rằng mọi đối số xuất hiện thường xuyên ngang nhau. Đây không phải lúc nào cũng là một giả định thực tế; trong một tình huống tổng quát, khóa $K_j$ sẽ xuất hiện với xác suất $p_j$, trong đó $p_1 + p_2 + \cdots + p_N = 1$. Thời gian cần thiết để thực hiện một phép tìm kiếm thành công về cơ bản tỷ lệ thuận với số phép so sánh $C$, mà giờ đây có giá trị trung bình là
$$\overline{C}_N = p_1 + 2p_2 + \cdots + Np_N.\tag{3}$$
Nếu chúng ta có quyền đặt các bản ghi vào bảng theo bất kỳ thứ tự mong muốn nào, thì đại lượng $\overline{C}_N$ này nhỏ nhất khi
$$p_1 \ge p_2 \ge \cdots \ge p_N,\tag{4}$$
tức là khi các bản ghi được sử dụng thường xuyên nhất xuất hiện ở gần đầu bảng.

Hãy xem xét một vài phân phối xác suất để thấy có thể tiết kiệm được bao nhiêu khi các bản ghi được sắp xếp theo cách tối ưu được chỉ ra trong (4). Nếu $p_1 = p_2 = \cdots = p_N = 1/N$, công thức (3) rút gọn thành $\overline{C}_N = (N + 1)/2$; chúng ta đã suy ra kết quả này ở công thức (2). Mặt khác, giả sử rằng
$$p_1 = \frac{1}{2}, \qquad p_2 = \frac{1}{4}, \qquad \ldots, \qquad p_{N-1} = \frac{1}{2^{N-1}}, \qquad p_N = \frac{1}{2^{N-1}}.\tag{5}$$
Khi đó $\overline{C}_N = 2 - 2^{1-N}$, theo bài tập 7; số phép so sánh trung bình là *nhỏ hơn hai* đối với phân phối này, nếu các bản ghi xuất hiện theo đúng thứ tự bên trong bảng.

Một phân phối xác suất khác tự nhiên gợi ra là
$$p_1 = Nc, \quad p_2 = (N - 1)c, \quad \ldots, \quad p_N = c, \qquad \text{trong đó } c = \frac{2}{N(N + 1)}.\tag{6}$$
Phân phối hình cái nêm (*wedge-shaped*) này không lệch khỏi phân phối đều một cách cực đoan như (5). Trong trường hợp này chúng ta tìm được
$$\overline{C}_N = c \sum_{k=1}^N k(N + 1 - k) = \frac{N + 2}{3};\tag{7}$$
cách sắp xếp tối ưu tiết kiệm được khoảng một phần ba thời gian tìm kiếm so với mức sẽ thu được nếu các bản ghi xuất hiện theo thứ tự ngẫu nhiên.

<!-- [Vol. 3 | Book Page 400 | PDF Page 411] -->

Tất nhiên các phân phối xác suất trong (5) và (6) khá nhân tạo, và chúng có thể chẳng bao giờ là một xấp xỉ thật tốt cho thực tế. Một dãy xác suất điển hình hơn, được gọi là "luật Zipf" (*Zipf's law*), có
$$p_1 = c/1, \quad p_2 = c/2, \quad \ldots, \quad p_N = c/N, \qquad \text{trong đó } c = 1/H_N.\tag{8}$$
Phân phối này được phổ biến bởi G. K. Zipf, người đã quan sát thấy rằng từ phổ biến thứ $n$ trong văn bản ngôn ngữ tự nhiên dường như xuất hiện với tần suất xấp xỉ tỷ lệ thuận với $1/n$. [*The Psycho-Biology of Language* (Boston, Mass.: Houghton Mifflin, 1935); *Human Behavior and the Principle of Least Effort* (Reading, Mass.: Addison–Wesley, 1949).] Ông cũng quan sát thấy hiện tượng tương tự trong các bảng điều tra dân số, khi các khu vực đô thị được xếp hạng theo thứ tự dân số giảm dần. Nếu luật Zipf chi phối tần suất của các khóa trong một bảng, ta có ngay lập tức
$$\overline{C}_N = N/H_N;\tag{9}$$
việc tìm kiếm một tệp như vậy nhanh hơn khoảng $\frac{1}{2}\ln N$ lần so với việc tìm kiếm cùng tệp đó với các bản ghi được sắp thứ tự ngẫu nhiên. [Xem A. D. Booth, L. Brandwood, và J. P. Cleave, *Mechanical Resolution of Linguistic Problems* (New York: Academic Press, 1958), 79.]

Một xấp xỉ khác cho các phân phối thực tế là quy tắc kinh nghiệm "80-20" thường được quan sát thấy trong các ứng dụng thương mại [xem, ví dụ, W. P. Heising, *IBM Systems J.* **2** (1963), 114–115]. Quy tắc này phát biểu rằng 80 phần trăm các giao dịch xử lý trên 20 phần trăm hoạt động mạnh nhất của một tệp; và cùng quy tắc đó áp dụng theo kiểu fractal cho 20 phần trăm đứng đầu ấy, sao cho 64 phần trăm các giao dịch xử lý trên 4 phần trăm hoạt động mạnh nhất, v.v. Nói cách khác,
$$\frac{p_1 + p_2 + \cdots + p_{.20n}}{p_1 + p_2 + p_3 + \cdots + p_n} \approx .80 \qquad \text{với mọi } n.\tag{10}$$
Một phân phối thỏa mãn chính xác quy tắc này bất cứ khi nào $n$ là bội số của $5$ là
$$p_1 = c, \quad p_2 = (2^\theta - 1)c, \quad p_3 = (3^\theta - 2^\theta)c, \quad \ldots, \quad p_N = \big(N^\theta - (N - 1)^\theta\big)c,\tag{11}$$
trong đó
$$c_1 = 1/N^\theta, \qquad \theta = \frac{\log .80}{\log .20} = 0.1386,\tag{12}$$
vì $p_1 + p_2 + \cdots + p_n = c n^\theta$ với mọi $n$ trong trường hợp này. Việc tính toán với các xác suất trong (11) không mấy dễ dàng; tuy nhiên, ta có $n^\theta - (n - 1)^\theta = \theta n^{\theta-1}\big(1 + O(1/n)\big)$, nên có một phân phối đơn giản hơn thỏa mãn xấp xỉ quy tắc 80-20, đó là
$$p_1 = c/1^{1-\theta}, \quad p_2 = c/2^{1-\theta}, \quad \ldots, \quad p_N = c/N^{1-\theta}, \qquad \text{trong đó } c = 1/H_N^{(1-\theta)}.\tag{13}$$
Ở đây $\theta = \log .80 / \log .20$ như trước, và $H_N^{(s)}$ là số điều hòa thứ $N$ bậc $s$, tức là $1^{-s} + 2^{-s} + \cdots + N^{-s}$. Lưu ý rằng phân phối xác suất này rất giống với phân phối của luật Zipf (8); khi $\theta$ biến thiên từ $1$ về $0$, các xác suất

<!-- [Vol. 3 | Book Page 401 | PDF Page 412] -->
biến thiên từ một phân phối đều sang một phân phối kiểu Zipf. Áp dụng (3) vào (13) mang lại
$$\overline{C}_N = H_N^{(-\theta)} \big/ H_N^{(1-\theta)} = \frac{\theta N}{\theta + 1} + O(N^{1-\theta}) \approx 0.122N\tag{14}$$
là số phép so sánh trung bình cho quy luật 80-20 (xem bài tập 8).

Một nghiên cứu về tần suất từ do E. S. Schwartz thực hiện [xem đồ thị thú vị ở trang 422 của *JACM* **10** (1963)] gợi ý rằng phân phối (13) với một giá trị $\theta$ hơi *âm* sẽ khớp với dữ liệu tốt hơn so với luật Zipf (8). Trong trường hợp này, giá trị trung bình
$$\overline{C}_N = H_N^{(-\theta)} \big/ H_N^{(1-\theta)} = \frac{N^{1+\theta}}{(1 + \theta)\zeta(1 - \theta)} + O(N^{1+2\theta})\tag{15}$$
nhỏ hơn đáng kể so với (9) khi $N \to \infty$.

Các phân phối như (11) và (13) lần đầu tiên được nghiên cứu bởi Vilfredo Pareto trong mối liên hệ với sự chênh lệch về thu nhập và tài sản cá nhân [*Cours d'Économie Politique* **2** (Lausanne: Rouge, 1897), 304–312]. Nếu $p_k$ tỷ lệ thuận với tài sản của cá nhân giàu thứ $k$, thì xác suất để tài sản của một người vượt quá hoặc bằng $x$ lần tài sản của cá nhân nghèo nhất là $k/N$ khi $x = p_k/p_N$. Do đó, khi $p_k = c k^{\theta-1}$ và $x = (k/N)^{\theta-1}$, xác suất nêu trên là $x^{-1/(1-\theta)}$; ngày nay phân phối này được gọi là *phân phối Pareto* với tham số $1/(1 - \theta)$.

Kỳ lạ thay, Pareto đã không hiểu rõ phân phối của chính mình; ông tin rằng một giá trị của $\theta$ gần $0$ sẽ tương ứng với một xã hội bình đẳng hơn so với một giá trị gần $1$! Sai lầm của ông đã được sửa lại bởi Corrado Gini [*Atti della III Riunione della Società Italiana per il Progresso delle Scienze* (1910), được in lại trong cuốn *Memorie di Metodologia Statistica* **1** (Rome: 1955), 3–120 của ông], người đầu tiên thiết lập công thức và giải thích ý nghĩa của các tỷ lệ như quy luật 80-20 (10). Người ta vẫn có xu hướng hiểu lầm những phân phối như vậy; họ thường nói về "quy luật 75-25" hay "quy luật 90-10" như thể một quy luật $a$-$b$ chỉ có nghĩa khi $a + b = 100$, trong khi (12) cho thấy rằng tổng $80 + 20$ hoàn toàn không liên quan.

Một phân phối rời rạc khác tương tự với (11) và (13) đã được giới thiệu bởi G. Udny Yule khi ông nghiên cứu sự gia tăng của các loài sinh học như một hàm theo thời gian, giả định các mô hình tiến hóa khác nhau [*Philos. Trans.* **B213** (1924), 21–87]. Phân phối của Yule áp dụng khi $\theta < 2$:
$$\begin{gathered}
p_1 = c, \; p_2 = \frac{c}{2 - \theta}, \; p_3 = \frac{2c}{(3 - \theta)(2 - \theta)}, \; \ldots, \; p_N = \frac{(N - 1)!\,c}{(N - \theta)\ldots(2 - \theta)} = \frac{c}{\binom{N-\theta}{N-1}}; \\[4pt]
c = \frac{\theta}{1 - \theta} \frac{\binom{N-\theta}{N}}{1 - \binom{N-\theta}{N}}.
\end{gathered}\tag{16}$$
Giá trị giới hạn $c = 1/H_N$ hoặc $c = 1/N$ được sử dụng khi $\theta = 0$ hoặc $\theta = 1$.

**Một tệp "tự tổ chức" ("self-organizing" file).** Những tính toán với xác suất này rất đẹp đẽ, nhưng trong hầu hết các trường hợp chúng ta không biết các xác suất đó là bao nhiêu. Chúng ta có thể lưu một bộ đếm trong mỗi bản ghi để ghi nhận tần suất nó được truy cập, rồi phân bổ lại các bản ghi dựa trên những bộ đếm đó; các công thức được suy ra ở trên gợi ý rằng thủ tục này thường sẽ dẫn đến sự tiết kiệm đáng giá. Nhưng có lẽ chúng ta không muốn dành

<!-- [Vol. 3 | Book Page 402 | PDF Page 413] -->
quá nhiều không gian bộ nhớ cho các trường đếm, vì ta có thể tận dụng bộ nhớ đó tốt hơn bằng cách dùng một trong các kỹ thuật tìm kiếm phi tuần tự sẽ được giải thích ở phần sau của chương này.

Một lược đồ đơn giản, đã được sử dụng trong nhiều năm mặc dù không rõ nguồn gốc, có thể được dùng để giữ các bản ghi ở một thứ tự khá tốt mà không cần các trường đếm phụ trợ: Bất cứ khi nào một bản ghi được định vị thành công, nó được chuyển lên đầu bảng.

Ý tưởng đằng sau kỹ thuật "tự tổ chức" này là những mục thường xuyên được sử dụng sẽ có xu hướng nằm khá gần đầu bảng khi chúng ta cần đến chúng. Nếu chúng ta giả sử rằng $N$ khóa xuất hiện với các xác suất tương ứng $\{p_1, p_2, \ldots, p_N\}$, với mỗi lần tìm kiếm hoàn toàn *độc lập* với các lần tìm kiếm trước đó, thì có thể chứng minh được rằng số phép so sánh trung bình cần thiết để tìm một mục trong một tệp tự tổ chức như vậy sẽ tiến tới giá trị giới hạn
$$\widetilde{C}_N = 1 + 2 \sum_{1 \le i < j \le N} \frac{p_i p_j}{p_i + p_j} = \frac{1}{2} + \sum_{i, j} \frac{p_i p_j}{p_i + p_j}.\tag{17}$$
(Xem bài tập 11.) Ví dụ, nếu $p_i = 1/N$ với $1 \le i \le N$, bảng tự tổ chức luôn ở thứ tự hoàn toàn ngẫu nhiên, và công thức này rút gọn về biểu thức quen thuộc $(N + 1)/2$ đã suy ra ở trên. Tổng quát, số phép so sánh trung bình (17) luôn nhỏ hơn hai lần giá trị tối ưu (3), vì $\widetilde{C}_N \le 1 + 2\sum_{j=1}^N (j - 1)p_j = 2\overline{C}_N - 1$. Thực ra, $\widetilde{C}_N$ luôn nhỏ hơn $\pi/2$ lần giá trị tối ưu $\overline{C}_N$ [Chung, Hajela, và Seymour, *J. Comp. Syst. Sci.* **36** (1988), 148–157]; tỷ số này là hằng số tốt nhất có thể trong trường hợp tổng quát, vì nó đạt tới tiệm cận khi $p_j$ tỷ lệ thuận với $1/j^2$.

Hãy xem thủ tục tự tổ chức hoạt động tốt đến mức nào khi các xác suất khóa tuân theo luật Zipf (8). Ta có
$$\begin{aligned}
\widetilde{C}_N &= \frac{1}{2} + \sum_{1 \le i, j \le N} \frac{(c/i)(c/j)}{c/i + c/j} = \frac{1}{2} + c \sum_{1 \le i, j \le N} \frac{1}{i + j} \\
&= \frac{1}{2} + c \sum_{i=1}^N (H_{N+i} - H_i) = \frac{1}{2} + c \sum_{i=1}^{2N} H_i - 2c \sum_{i=1}^N H_i \\
&= \tfrac{1}{2} + c\big((2N + 1)H_{2N} - 2N - 2(N + 1)H_N + 2N\big) \\
&= \tfrac{1}{2} + c\big(N\ln 4 - \ln N + O(1)\big) \approx 2N/\lg N,
\end{aligned}\tag{18}$$
theo các công thức 1.2.7–(8) và 1.2.7–(3). Kết quả này tốt hơn đáng kể so với $\frac{1}{2}N$ khi $N$ đủ lớn, và nó chỉ nhiều hơn khoảng $\ln 4 \approx 1.386$ lần số phép so sánh sẽ thu được trong cách sắp xếp tối ưu; xem (9).

Các thực nghiệm tính toán liên quan đến các bảng ký hiệu của trình biên dịch (*compiler symbol tables*) thực tế chỉ ra rằng phương pháp tự tổ chức còn hoạt động tốt hơn cả những gì công thức của chúng ta dự đoán, bởi vì các lần tìm kiếm liên tiếp không độc lập với nhau (các nhóm nhỏ các khóa có xu hướng xuất hiện theo từng cụm).

Lược đồ tự tổ chức này lần đầu tiên được phân tích bởi John McCabe [*Operations Research* **13** (1965), 609–618], người đã thiết lập công thức (17). McCabe cũng đã giới thiệu

<!-- [Vol. 3 | Book Page 403 | PDF Page 414] -->
một lược đồ thú vị khác, theo đó mỗi khóa được định vị thành công mà chưa nằm sẵn ở đầu bảng sẽ chỉ đơn giản được *đổi chỗ với khóa đứng ngay trước nó*, thay vì được chuyển một mạch lên tận đầu bảng. Ông phỏng đoán rằng thời gian tìm kiếm trung bình giới hạn cho phương pháp này, giả sử các lần tìm kiếm độc lập, không bao giờ vượt quá (17). Vài năm sau, Ronald L. Rivest thực sự đã chứng minh được rằng phương pháp chuyển vị (*transposition method*) sử dụng *ít* phép so sánh hơn hẳn so với phương pháp chuyển lên đầu (*move-to-front method*) về lâu dài, tất nhiên ngoại trừ khi $N \le 2$ hoặc khi tất cả các xác suất khác không đều bằng nhau [*CACM* **19** (1976), 63–67]. Tuy nhiên, tốc độ hội tụ về giới hạn tiệm cận chậm hơn nhiều so với heuristic chuyển lên đầu, vì vậy chuyển lên đầu tốt hơn trừ phi quá trình diễn ra kéo dài [J. R. Bitner, *SICOMP* **8** (1979), 82–110]. Hơn nữa, J. L. Bentley, C. C. McGeoch, D. D. Sleator, và R. E. Tarjan đã chứng minh rằng phương pháp chuyển lên đầu không bao giờ thực hiện quá bốn lần tổng số truy cập bộ nhớ do bất kỳ thuật toán nào trên danh sách tuyến tính thực hiện, với bất kỳ dãy truy cập dữ liệu nào—ngay cả khi thuật toán đó biết trước tương lai; phương pháp đếm tần suất và phương pháp chuyển vị không có tính chất này [*CACM* **28** (1985), 202–208, 404–411]. Xem *SODA* **8** (1997), 53–62, để biết một nghiên cứu thực nghiệm thú vị về hơn 40 heuristic cho các danh sách tự tổ chức, được thực hiện bởi R. Bachrach và R. El-Yaniv.

**Tìm kiếm trên băng từ với các bản ghi có độ dài không bằng nhau.** Bây giờ chúng ta hãy tạo thêm một bước ngoặt nữa cho bài toán: Giả sử bảng mà chúng ta đang tìm kiếm được lưu trữ trên băng từ, và các bản ghi riêng lẻ có độ dài khác nhau. Ví dụ, trong một hệ điều hành kiểu cũ, "băng thư viện hệ thống" (*system library tape*) là một tệp như vậy; các chương trình hệ thống tiêu chuẩn như trình biên dịch, trình hợp dịch, các thường trình nạp (*loading routines*), và các trình tạo báo cáo là những "bản ghi" trên cuộn băng này, và hầu hết các tác vụ của người dùng sẽ bắt đầu bằng cách tìm kiếm dọc theo cuộn băng cho đến khi thường trình thích hợp được nạp vào. Cách bố trí này làm cho phân tích trước đây của chúng ta về Thuật toán S không còn áp dụng được nữa, vì bước S3 tốn một lượng thời gian biến thiên mỗi khi chúng ta đi đến nó. Do đó, số phép so sánh không còn là tiêu chuẩn duy nhất đáng quan tâm.

Gọi $L_i$ là độ dài của bản ghi $R_i$, và gọi $p_i$ là xác suất để bản ghi này được tìm kiếm. Thời gian chạy trung bình của phương pháp tìm kiếm giờ đây sẽ xấp xỉ tỷ lệ thuận với
$$p_1 L_1 + p_2(L_1 + L_2) + \cdots + p_N(L_1 + L_2 + L_3 + \cdots + L_N).\tag{19}$$
Khi $L_1 = L_2 = \cdots = L_N = 1$, biểu thức này rút gọn về (3), trường hợp đã được nghiên cứu.

Có vẻ hợp lý khi đặt các bản ghi thường xuyên cần đến nhất ở đầu băng từ; nhưng đôi khi đây lại là một ý tưởng tồi! Ví dụ, giả sử rằng cuộn băng chỉ chứa hai chương trình, $A$ và $B$, trong đó $A$ được cần đến thường xuyên gấp đôi $B$ nhưng lại dài gấp bốn lần. Như vậy,
$$N = 2, \qquad p_A = \tfrac{2}{3}, \qquad L_A = 4, \qquad p_B = \tfrac{1}{3}, \qquad L_B = 1.$$
Nếu chúng ta đặt $A$ lên đầu băng từ, theo nguyên lý "hợp lý" nêu trên, thì thời gian chạy trung bình là $\frac{2}{3}\cdot 4 + \frac{1}{3}\cdot 5 = \frac{13}{3}$; nhưng nếu chúng ta dùng một ý tưởng "phi logic", đặt $B$ lên đầu, thì thời gian chạy trung bình giảm xuống còn $\frac{1}{3}\cdot 1 + \frac{2}{3}\cdot 5 = \frac{11}{3}$.

Cách sắp xếp tối ưu các chương trình trên một băng thư viện có thể được xác định như sau.

<!-- [Vol. 3 | Book Page 404 | PDF Page 415] -->

**Định lý S.** *Cho $L_i$ và $p_i$ được định nghĩa như trên. Cách sắp xếp các bản ghi trong bảng là tối ưu khi và chỉ khi*
$$p_1/L_1 \ge p_2/L_2 \ge \cdots \ge p_N/L_N.\tag{20}$$
Nói cách khác, giá trị nhỏ nhất của
$$p_{a_1} L_{a_1} + p_{a_2}(L_{a_1} + L_{a_2}) + \cdots + p_{a_N}(L_{a_1} + \cdots + L_{a_N}),$$
trên tất cả các hoán vị $a_1 a_2 \ldots a_N$ của $\{1, 2, \ldots, N\}$, bằng với (19) khi và chỉ khi (20) thỏa mãn.

*Chứng minh.* Giả sử rằng $R_i$ và $R_{i+1}$ được đổi chỗ cho nhau trên băng từ; chi phí (19) thay đổi từ
$$\cdots + p_i(L_1 + \cdots + L_{i-1} + L_i) + p_{i+1}(L_1 + \cdots + L_{i+1}) + \cdots$$
thành
$$\cdots + p_{i+1}(L_1 + \cdots + L_{i-1} + L_{i+1}) + p_i(L_1 + \cdots + L_{i+1}) + \cdots,$$
một mức thay đổi ròng là $p_i L_{i+1} - p_{i+1} L_i$. Do đó nếu $p_i/L_i < p_{i+1}/L_{i+1}$, một phép đổi chỗ như vậy sẽ cải thiện thời gian chạy trung bình, và cách sắp xếp đã cho không phải là tối ưu. Suy ra rằng (20) nghiệm đúng trong bất kỳ cách sắp xếp tối ưu nào.

Ngược lại, giả sử rằng (20) nghiệm đúng; chúng ta cần chứng minh rằng cách sắp xếp đó là tối ưu. Lập luận vừa đưa ra cho thấy cách sắp xếp này là "tối ưu cục bộ" (*locally optimal*) theo nghĩa là các phép đổi chỗ hai phần tử kề nhau không tạo ra sự cải thiện nào; nhưng biết đâu có thể tồn tại một dãy dài và phức tạp gồm các phép đổi chỗ dẫn đến một "tối ưu toàn cục" (*global optimum*) tốt hơn. Chúng ta sẽ xem xét hai cách chứng minh, một cách sử dụng khoa học máy tính và một cách sử dụng mẹo toán học.

*Chứng minh thứ nhất.* Giả sử rằng (20) nghiệm đúng. Chúng ta biết rằng bất kỳ hoán vị nào của các bản ghi cũng có thể được sắp xếp thành thứ tự $R_1 R_2 \ldots R_N$ bằng cách sử dụng một dãy các phép đổi chỗ các bản ghi kề nhau. Mỗi phép đổi chỗ này thay thế $\ldots R_j R_i \ldots$ bằng $\ldots R_i R_j \ldots$ với $i < j$ nào đó, nên nó làm giảm thời gian tìm kiếm đi một lượng không âm là $p_i L_j - p_j L_i$. Do đó thứ tự $R_1 R_2 \ldots R_N$ phải có thời gian tìm kiếm nhỏ nhất.

*Chứng minh thứ hai.* Thay thế mỗi xác suất $p_i$ bằng
$$p_i(\epsilon) = p_i + \epsilon^i - (\epsilon^1 + \epsilon^2 + \cdots + \epsilon^N)/N,\tag{21}$$
trong đó $\epsilon$ là một số dương cực kỳ nhỏ. Khi $\epsilon$ đủ nhỏ, chúng ta sẽ không bao giờ có $x_1 p_1(\epsilon) + \cdots + x_N p_N(\epsilon) = y_1 p_1(\epsilon) + \cdots + y_N p_N(\epsilon)$ trừ phi $x_1 = y_1, \ldots, x_N = y_N$; nói riêng, dấu bằng sẽ không xảy ra trong (20). Bây giờ hãy xét $N!$ hoán vị của các bản ghi; ít nhất một trong số chúng là tối ưu, và chúng ta biết rằng nó thỏa mãn (20). Nhưng chỉ có một hoán vị thỏa mãn (20) bởi vì không có các dấu bằng. Do đó (20) đặc trưng duy nhất cho cách sắp xếp tối ưu các bản ghi trong bảng đối với các xác suất $p_i(\epsilon)$, bất cứ khi nào $\epsilon$ đủ nhỏ. Theo tính liên tục, cùng cách sắp xếp đó cũng phải là tối ưu khi cho $\epsilon$ bằng không. (Kiểu chứng minh "phá thế hòa" (*tie-breaking*) này thường hữu ích trong mối liên hệ với tối ưu hóa tổ hợp.) $\quad\blacksquare$

<!-- [Vol. 3 | Book Page 405 | PDF Page 416] -->

Định lý S là của W. E. Smith, *Naval Research Logistics Quarterly* **3** (1956), 59–66. Các bài tập dưới đây chứa thêm các kết quả về cách sắp xếp tệp tối ưu.

## BÀI TẬP

**1.** [*M20*] Khi tất cả các khóa tìm kiếm đều có xác suất bằng nhau, độ lệch chuẩn của số phép so sánh được thực hiện trong một phép tìm kiếm tuần tự thành công qua một bảng gồm $N$ bản ghi là bao nhiêu?

**2.** [*15*] Hãy phát biểu lại các bước của Thuật toán S, sử dụng ký hiệu bộ nhớ liên kết thay vì ký hiệu chỉ số dưới. (Nếu `P` trỏ tới một bản ghi trong bảng, giả sử rằng `KEY(P)` là khóa, `INFO(P)` là thông tin đi kèm, và `LINK(P)` là con trỏ trỏ tới bản ghi kế tiếp. Giả sử thêm rằng `FIRST` trỏ tới bản ghi đầu tiên, và bản ghi cuối cùng trỏ tới $\Lambda$.)

**3.** [*16*] Viết một chương trình MIX cho thuật toán ở bài tập 2. Thời gian chạy của chương trình của bạn là bao nhiêu, tính theo hai đại lượng $C$ và $S$ trong (1)?

► **4.** [*17*] Ý tưởng của Thuật toán Q có chuyển sang được từ ký hiệu chỉ số dưới sang ký hiệu bộ nhớ liên kết hay không? (Xem bài tập 2.)

**5.** [*20*] Tất nhiên Chương trình $\text{Q}'$ nhanh hơn thấy rõ so với Chương trình Q khi $C$ lớn. Nhưng liệu có những giá trị nhỏ nào của $C$ và $S$ mà tại đó Chương trình $\text{Q}'$ thực sự tốn nhiều thời gian hơn Chương trình Q hay không?

► **6.** [*20*] Hãy thêm ba lệnh nữa vào Chương trình $\text{Q}'$, làm giảm thời gian chạy của nó xuống khoảng $(3.33C + \text{hằng số})u$.

**7.** [*M20*] Tính số phép so sánh trung bình, (3), khi sử dụng phân phối xác suất "nhị phân" (5).

**8.** [*HM22*] Tìm chuỗi tiệm cận cho $H_n^{(x)}$ khi $n \to \infty$, với $x \ne 1$.

► **9.** [*HM28*] Nội dung chính văn nhận xét rằng các phân phối xác suất được cho bởi (11), (13), và (16) là xấp xỉ tương đương khi $0 < \theta < 1$, và số phép so sánh trung bình khi dùng (13) là $\frac{\theta}{\theta+1}N + O(N^{1-\theta})$.
- **a)** Số phép so sánh trung bình có bằng $\frac{\theta}{\theta+1}N + O(N^{1-\theta})$ cả khi sử dụng các xác suất của (11) hay không?
- **b)** Còn đối với (16) thì sao?
- **c)** (11) và (16) so với (13) như thế nào khi $\theta < 0$?

**10.** [*M20*] Cách sắp xếp tốt nhất các bản ghi trong một bảng tuần tự được chỉ định bởi (4); vậy đâu là cách sắp xếp *tồi nhất*? Hãy chứng minh rằng số phép so sánh trung bình trong cách sắp xếp tồi nhất có một mối liên hệ đơn giản với số phép so sánh trung bình trong cách sắp xếp tốt nhất.

**11.** [*M30*] Mục đích của bài tập này là phân tích dáng điệu giới hạn của một tệp tự tổ chức với heuristic chuyển lên đầu (*move-to-front*). Trước hết chúng ta cần định nghĩa một số ký hiệu: Gọi $f_m(x_1, x_2, \ldots, x_m)$ là tổng vô hạn của tất cả các tích có thứ tự phân biệt $x_{i_1} x_{i_2} \ldots x_{i_k}$ sao cho $1 \le i_1, \ldots, i_k \le m$, trong đó mỗi biến trong số $x_1, x_2, \ldots, x_m$ đều xuất hiện trong mọi số hạng. Ví dụ,
$$f_2(x, y) = \sum_{j, k \ge 0} \big(x^{1+j} y(x + y)^k + y^{1+j} x(x + y)^k\big) = \frac{xy}{1 - x - y}\left(\frac{1}{1 - x} + \frac{1}{1 - y}\right).$$

<!-- [Vol. 3 | Book Page 406 | PDF Page 417] -->
Cho một tập hợp $X$ gồm $n$ biến $\{x_1, \ldots, x_n\}$, đặt
$$P_{nm} = \sum_{1 \le j_1 < \cdots < j_m \le n} f_m(x_{j_1}, \ldots, x_{j_m}); \qquad Q_{nm} = \sum_{1 \le j_1 < \cdots < j_m \le n} \frac{1}{1 - x_{j_1} - \cdots - x_{j_m}}.$$
Ví dụ, $P_{32} = f_2(x_1, x_2) + f_2(x_1, x_3) + f_2(x_2, x_3)$ và $Q_{32} = 1/(1 - x_1 - x_2) + 1/(1 - x_1 - x_3) + 1/(1 - x_2 - x_3)$. Theo quy ước ta đặt $P_{n0} = Q_{n0} = 1$.

- **a)** Giả sử rằng tệp tự tổ chức trong bài đã phục vụ các yêu cầu tìm mục $R_i$ với xác suất $p_i$. Sau khi hệ thống đã chạy một thời gian dài, hãy chứng minh rằng $R_i$ sẽ là mục thứ $m$ tính từ đầu với xác suất giới hạn là $p_i P_{(N-1)(m-1)}$, trong đó tập hợp các biến $X$ là $\{p_1, \ldots, p_{i-1}, p_{i+1}, \ldots, p_N\}$.
- **b)** Bằng cách lấy tổng kết quả của câu (a) theo $m = 1, 2, \ldots,$ ta thu được đồng nhất thức
  $$P_{nn} + P_{n(n-1)} + \cdots + P_{n0} = Q_{nn}.$$
  Từ đó hãy chứng minh rằng
  $$\begin{aligned}
  P_{nm} + \binom{n - m + 1}{1} P_{n(m-1)} + \cdots + \binom{n - m + m}{m} P_{n0} &= Q_{nm}; \\
  Q_{nm} - \binom{n - m + 1}{1} Q_{n(m-1)} + \cdots + (-1)^m \binom{n - m + m}{m} Q_{n0} &= P_{nm}.
  \end{aligned}$$
- **c)** Tính khoảng cách trung bình giới hạn $d_i = \sum_{m \ge 1} m p_i P_{N-1, m-1}$ của $R_i$ tính từ đầu danh sách; sau đó tính $\widetilde{C}_N = \sum_{i=1}^N p_i d_i$.

**12.** [*M23*] Sử dụng (17) để tính số phép so sánh trung bình cần thiết để tìm kiếm trên tệp tự tổ chức khi các khóa tìm kiếm có phân phối xác suất nhị phân (5).

**13.** [*M27*] Sử dụng (17) để tính $\widetilde{C}_N$ đối với phân phối xác suất hình cái nêm (6).

**14.** [*M21*] Cho hai dãy số thực $\langle x_1, x_2, \ldots, x_n\rangle$ và $\langle y_1, y_2, \ldots, y_n\rangle$, hoán vị $a_1 a_2 \ldots a_n$ nào của các chỉ số dưới sẽ làm cho $\sum_i x_i y_{a_i}$ đạt giá trị lớn nhất? Hoán vị nào sẽ làm cho nó đạt giá trị nhỏ nhất?

► **15.** [*M22*] Nội dung chính văn đã chỉ ra cách sắp xếp tối ưu các chương trình trên một băng thư viện hệ thống khi chỉ có một chương trình được tìm kiếm. Nhưng một bộ giả định khác sẽ thích hợp hơn đối với một băng thư viện *chương trình con* (*subroutine*), từ đó chúng ta có thể muốn nạp nhiều chương trình con khác nhau được gọi tới trong chương trình của người dùng.

Đối với trường hợp này, chúng ta hãy giả sử rằng chương trình con $j$ được cần đến với xác suất $P_j$, độc lập với việc các chương trình con khác có được cần đến hay không. Khi đó, chẳng hạn, xác suất để không có chương trình con nào được cần đến cả là $(1 - P_1)(1 - P_2)\ldots(1 - P_N)$; và xác suất để việc tìm kiếm kết thúc ngay sau khi nạp chương trình con thứ $j$ là $P_j(1 - P_{j+1})\ldots(1 - P_N)$. Nếu $L_j$ là độ dài của chương trình con $j$, thời gian tìm kiếm trung bình do đó sẽ về cơ bản tỷ lệ thuận với
$$L_1 P_1(1 - P_2)\ldots(1 - P_N) + (L_1 + L_2)P_2(1 - P_3)\ldots(1 - P_N) + \cdots + (L_1 + \cdots + L_N)P_N.$$
Cách sắp xếp tối ưu các chương trình con trên băng từ dưới những giả định này là gì?

**16.** [*M22*] (H. Riesel.) Chúng ta thường cần kiểm tra xem $n$ điều kiện cho trước có đồng thời đúng tất cả hay không. (Ví dụ, chúng ta có thể muốn kiểm tra xem cả $x > 0$ lẫn $y < z^2$ có cùng thỏa mãn không, và chưa rõ ngay là nên kiểm tra điều kiện nào trước.) Giả sử rằng việc kiểm tra điều kiện $j$ tốn $T_j$ đơn vị thời gian, và điều kiện đó sẽ đúng với xác suất $p_j$, độc lập với kết quả của tất cả các điều kiện khác. Chúng ta nên thực hiện các phép kiểm tra theo thứ tự nào?

<!-- [Vol. 3 | Book Page 407 | PDF Page 418] -->

![Hình 2. Cách sắp xếp xác suất "kiểu ống đàn đại phong cầm" ("organ-pipe arrangement") làm cực tiểu hóa thời gian di chuyển đầu đọc trung bình trong tìm kiếm nối tiếp.](../../assets/vol3/fig_06_02_organ_pipe_arrangement.png)

**Hình 2.** Cách sắp xếp xác suất "kiểu ống đàn đại phong cầm" (*organ-pipe arrangement*) làm cực tiểu hóa thời gian di chuyển đầu đọc trung bình trong tìm kiếm nối tiếp.

**17.** [*M23*] (W. E. Smith.) Giả sử bạn phải thực hiện $n$ công việc; công việc thứ $j$ tốn $T_j$ đơn vị thời gian, và nó có một *thời hạn* (*deadline*) là $D_j$. Nói cách khác, công việc thứ $j$ được kỳ vọng phải hoàn thành sau khi nhiều nhất là $D_j$ đơn vị thời gian đã trôi qua. Lịch trình $a_1 a_2 \ldots a_n$ nào để xử lý các công việc sẽ làm cực tiểu hóa *độ trễ tối đa* (*maximum tardiness*), tức là
$$\max(T_{a_1} - D_{a_1}, \; T_{a_1} + T_{a_2} - D_{a_2}, \; \ldots, \; T_{a_1} + T_{a_2} + \cdots + T_{a_n} - D_{a_n})\text{?}$$

**18.** [*M30*] (*Tìm kiếm nối tiếp — Catenated search.*) Giả sử rằng $N$ bản ghi được đặt trong một mảng tuyến tính $R_1 \ldots R_N$, với xác suất $p_j$ để bản ghi $R_j$ được tìm kiếm. Một quá trình tìm kiếm được gọi là "nối tiếp" (*catenated*) nếu mỗi lần tìm kiếm bắt đầu ngay tại nơi lần tìm kiếm trước đó vừa dừng lại. Nếu các lần tìm kiếm liên tiếp là độc lập, thời gian trung bình cần thiết sẽ là $\sum_{1 \le i, j \le N} p_i p_j d(i, j)$, trong đó $d(i, j)$ biểu thị lượng thời gian để thực hiện một phép tìm kiếm bắt đầu tại vị trí $i$ và kết thúc tại vị trí $j$. Mô hình này có thể được áp dụng, chẳng hạn, cho thời gian di chuyển đầu đọc (*seek time*) của tệp trên đĩa, nếu $d(i, j)$ là thời gian cần thiết để di chuyển từ trụ (*cylinder*) $i$ đến trụ $j$.

Mục tiêu của bài tập này là đặc trưng hóa cách đặt vị trí tối ưu của các bản ghi cho các phép tìm kiếm nối tiếp, bất cứ khi nào $d(i, j)$ là một hàm tăng theo $|i - j|$, tức là bất cứ khi nào ta có $d(i, j) = d_{|i-j|}$ với $d_1 < d_2 < \cdots < d_{N-1}$. (Giá trị của $d_0$ không quan trọng.) Hãy chứng minh rằng trong trường hợp này các bản ghi được đặt ở vị trí tối ưu, trong số tất cả $N!$ hoán vị, khi và chỉ khi hoặc $p_1 \le p_N \le p_2 \le p_{N-1} \le \cdots \le p_{\lfloor N/2 \rfloor + 1}$ hoặc $p_N \le p_1 \le p_{N-1} \le p_2 \le \cdots \le p_{\lceil N/2 \rceil}$. (Như vậy, cách sắp xếp xác suất "kiểu ống đàn đại phong cầm" là tốt nhất, như được minh họa trong Hình 2.) *Gợi ý:* Hãy xét bất kỳ cách sắp xếp nào mà các xác suất tương ứng là $q_1 q_2 \ldots q_k s r_k \ldots r_2 r_1 t_1 \ldots t_m$, với $m \ge 0$ và $k > 0$ nào đó; $N = 2k + m + 1$. Hãy chứng minh rằng cách sắp xếp lại $q'_1 q'_2 \ldots q'_k s r'_k \ldots r'_2 r'_1 t_1 \ldots t_m$ là tốt hơn, trong đó $q'_i = \min(q_i, r_i)$ và $r'_i = \max(q_i, r_i)$, ngoại trừ khi $q'_i = q_i$ và $r'_i = r_i$ với mọi $i$ hoặc khi $q'_i = r_i$ và $r'_i = q_i$ và $t_j = 0$ với mọi $i$ và $j$. Điều tương tự cũng đúng khi không có mặt $s$ và $N = 2k + m$.

**19.** [*M20*] Tiếp tục bài tập 18, đâu là những cách sắp xếp tối ưu cho tìm kiếm nối tiếp khi hàm $d(i, j)$ có tính chất $d(i, j) + d(j, i) = c$ với mọi $i \ne j$? [Tình huống này xảy ra, chẳng hạn, trên các băng từ không có khả năng đọc ngược, khi chúng ta không biết hướng thích hợp để tìm kiếm; với $i < j$ ta có, giả sử, $d(i, j) = a + b(L_{i+1} + \cdots + L_j)$ và $d(j, i) = a + b(L_{j+1} + \cdots + L_N) + r + b(L_1 + \cdots + L_i)$, trong đó $r$ là thời gian tua lại (*rewind time*).]

**20.** [*M28*] Tiếp tục bài tập 18, đâu là những cách sắp xếp tối ưu cho tìm kiếm nối tiếp khi hàm $d(i, j)$ là $\min(d_{|i-j|}, d_{n-|i-j|})$, với $d_1 < d_2 < \cdots$? [Tình huống này xảy ra, chẳng hạn, trong một danh sách vòng liên kết hai chiều, hoặc trong một thiết bị lưu trữ thanh ghi dịch hai chiều.]

<!-- [Vol. 3 | Book Page 408 | PDF Page 419] -->

**21.** [*M28*] Xét một hình lập phương $n$ chiều có các đỉnh mang tọa độ $(d_1, \ldots, d_n)$ với $d_j = 0$ hoặc $1$; hai đỉnh được gọi là *kề nhau* (*adjacent*) nếu chúng khác nhau ở đúng một tọa độ. Giả sử rằng một tập hợp gồm $2^n$ số $x_0 \le x_1 \le \cdots \le x_{2^n-1}$ cần được gán cho $2^n$ đỉnh sao cho $\sum_{i, j} |x_i - x_j|$ đạt giá trị nhỏ nhất, trong đó tổng được lấy trên tất cả các cặp $i$ và $j$ sao cho $x_i$ và $x_j$ được gán cho hai đỉnh kề nhau. Hãy chứng minh rằng giá trị nhỏ nhất này sẽ đạt được nếu, với mọi $j$, $x_j$ được gán cho đỉnh có tọa độ là biểu diễn nhị phân của $j$.

► **22.** [*20*] Giả sử bạn muốn tìm kiếm trên một tệp lớn, không phải để tìm sự bằng nhau mà là để tìm $1000$ bản ghi *gần nhất* với một khóa cho trước, theo nghĩa là $1000$ bản ghi này có giá trị $d(K_j, K)$ nhỏ nhất đối với một hàm khoảng cách $d$ cho trước nào đó. Cấu trúc dữ liệu nào là thích hợp nhất cho một phép tìm kiếm tuần tự như vậy?

> *Attempt the end, and never stand to doubt;*
> *Nothing's so hard, but search will find it out.*
> — ROBERT HERRICK, *Seeke and finde* (1648)
