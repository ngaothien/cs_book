<!-- [Vol. 4B | Book Page Cover | PDF Page 1] -->
<a id="page-cover"></a>

# NGHỆ THUẬT LẬP TRÌNH MÁY TÍNH

## TẬP 4B: Các Thuật Toán Tổ Hợp, Phần 2

*Tác Phẩm Kinh Điển Được Mở Rộng và Tinh Chỉnh*

**DONALD E. KNUTH**

<!-- [Vol. 4B | Book Page Blank | PDF Page 2] -->
<a id="page-blank"></a>

*Trang này được chủ ý để trống*

<!-- [Vol. 4B | Book Page i | PDF Page 3] -->
<a id="page-i"></a>

# NGHỆ THUẬT LẬP TRÌNH MÁY TÍNH

<!-- [Vol. 4B | Book Page ii | PDF Page 4] -->
<a id="page-ii"></a>

**DONALD E. KNUTH** *Đại học Stanford*

**ADDISON–WESLEY**

<!-- [Vol. 4B | Book Page iii | PDF Page 5] -->
<a id="page-iii"></a>

### Tập 4B / **Các Thuật Toán Tổ Hợp, Phần 2**

# NGHỆ THUẬT LẬP TRÌNH MÁY TÍNH

Boston $\cdot$ Columbus $\cdot$ New York $\cdot$ San Francisco $\cdot$ Amsterdam $\cdot$ Cape Town
Dubai $\cdot$ London $\cdot$ Madrid $\cdot$ Milan $\cdot$ Munich $\cdot$ Paris $\cdot$ Montréal $\cdot$ Toronto $\cdot$ Delhi $\cdot$ Mexico City
São Paulo $\cdot$ Sydney $\cdot$ Hong Kong $\cdot$ Seoul $\cdot$ Singapore $\cdot$ Taipei $\cdot$ Tokyo

<!-- [Vol. 4B | Book Page iv | PDF Page 6] -->
<a id="page-iv"></a>

Lời bài hát đã được trích dẫn ở trang 65 từ các ca khúc “Mississippi Mud”, sáng tác bởi Harry Barris và James Cavanaugh, và “Pick Yourself Up”, sáng tác bởi Dorothy Fields và Jerome Kern. Được sử dụng với sự cho phép của Shapiro, Bernstein & Co, Inc.

Tác giả và nhà xuất bản đã hết sức cẩn trọng trong quá trình biên soạn cuốn sách này, nhưng không đưa ra bất kỳ bảo đảm rõ ràng hay ngụ ý nào dưới mọi hình thức và không chịu trách nhiệm đối với các sai sót hoặc thiếu sót. Không chịu bất kỳ trách nhiệm pháp lý nào đối với các thiệt hại ngẫu nhiên hoặc do hậu quả phát sinh liên quan đến hoặc xuất phát từ việc sử dụng thông tin hoặc các chương trình có trong cuốn sách này.

Đối với các yêu cầu bán hàng cho chính phủ, vui lòng liên hệ `governmentsales@pearsoned.com`
Đối với các câu hỏi về bán hàng bên ngoài Hoa Kỳ, vui lòng liên hệ `intlcs@pearson.com`

Ghé thăm chúng tôi trên Web: `informit.com/aw`

**Dữ liệu Biên mục Xuất bản phẩm của Thư viện Quốc hội Hoa Kỳ (Library of Congress Cataloging-in-Publication Data)**

```text
Knuth, Donald Ervin, 1938-
  The art of computer programming / Donald Ervin Knuth.
  xviii,714 p. 24 cm.
  Includes bibliographical references and index.
  Contents: v. 1. Fundamental algorithms. -- v. 2. Seminumerical
algorithms. -- v. 3. Sorting and searching. -- v. 4a. Combinatorial
algorithms, part 1. -- v. 4b. Combinatorial algorithms, part 2.
  Contents: v. 4b. Combinatorial algorithms, part 2.
  ISBN 978-0-201-89683-1 (v. 1, 3rd ed.)
  ISBN 978-0-201-89684-8 (v. 2, 3rd ed.)
  ISBN 978-0-201-89685-5 (v. 3, 2nd ed.)
  ISBN 978-0-201-03804-0 (v. 4a)
  ISBN 978-0-201-03806-4 (v. 4b)
  1. Electronic digital computers--Programming.  2. Computer
algorithms.   I. Title.
QA76.6.K64  1997
005.1--DC21                                                 97-2147
```

Trang mạng Internet `http://www-cs-faculty.stanford.edu/~knuth/taocp.html` chứa thông tin hiện hành về cuốn sách này và các cuốn sách liên quan.

Xem thêm `http://www-cs-faculty.stanford.edu/~knuth/sgb.html` để biết thông tin về *The Stanford GraphBase*, bao gồm phần mềm có thể tải xuống để xử lý các đồ thị được sử dụng trong nhiều ví dụ.

Và xem `http://www-cs-faculty.stanford.edu/~knuth/mmix.html` để biết thông tin cơ bản về máy tính `MMIX`.

Bản quyền © 2023 bởi Pearson Education, Inc.

Mọi quyền được bảo lưu. Ấn phẩm này được bảo vệ bởi bản quyền, và phải có sự cho phép từ nhà xuất bản trước khi thực hiện bất kỳ hành vi sao chép, lưu trữ trong hệ thống truy xuất, hoặc truyền tải bị cấm nào dưới bất kỳ hình thức hoặc bằng bất kỳ phương tiện nào, dù là điện tử, cơ học, sao chụp, ghi âm, hay tương tự. Để biết thông tin liên quan đến quyền cấp phép, biểu mẫu yêu cầu, và các đầu mối liên hệ thích hợp với Phòng Bản quyền & Cấp phép Toàn cầu của Pearson Education, vui lòng truy cập `www.pearson.com/permissions/`.

ISBN-13 978-0-201-03806-4
ISBN-10 0-201-03806-4

Lần in thứ nhất, tháng 10 năm 2022
Bản phát hành kỹ thuật số đầu tiên, tháng 10 năm 2022

<!-- [Vol. 4B | Book Page v | PDF Page 7] -->
<a id="page-v"></a>

# LỜI NÓI ĐẦU

> *Hãy bắt đầu từ điểm khởi đầu, và đừng cho phép bản thân thỏa mãn*
> *một sự tò mò nhàn rỗi đơn thuần bằng cách lật giở cuốn sách, chỗ này một ít, chỗ kia một ít.*
> *Điều này rất có khả năng sẽ dẫn đến việc bạn quẳng nó sang một bên,*
> *kèm theo lời nhận xét “Cuốn này quá sức khó đối với tôi!”,*
> *và do đó đánh mất cơ hội bổ sung một món đồ vô cùng lớn lao*
> *vào kho tàng những niềm vui trí tuệ của mình.*
> — LEWIS CARROLL, trong *Symbolic Logic* (1896)

CÁC THUẬT TOÁN TỔ HỢP là những phương pháp cho phép chúng ta đương đầu với các bài toán liên quan đến hàng vô số trường hợp. Sự bùng nổ về tri thức đối với các kỹ thuật như vậy đồng nghĩa với việc cần đến nhiều tập sách mới có thể mô tả hết chúng. Do đó, kế hoạch ban đầu của tôi nhằm dành trọn Tập 4 của bộ *Nghệ thuật Lập trình Máy tính* cho các thuật toán tổ hợp đã biến đổi thành kế hoạch biên soạn các Tập 4A, 4B, và cứ thế tiếp tục. Cuốn sách này là tập thứ hai trong chuỗi đó, phần tiếp theo của Tập 4A.

Trong lời nói đầu của Tập 4A, tôi đã giải thích lý do vì sao mình bị cuốn hút bởi các thuật toán tổ hợp ngay sau khi đem lòng yêu máy tính. “Nghệ thuật viết những chương trình như thế đặc biệt quan trọng và hấp dẫn bởi lẽ chỉ một ý tưởng hay duy nhất cũng có thể tiết kiệm hàng năm, thậm chí hàng thế kỷ thời gian tính toán của máy tính.”

Chương 7 đã bắt đầu ở Tập 4A với phần ôn tập ngắn gọn về lý thuyết đồ thị và phần thảo luận dài hơn về “Số Không và Số Một” (Mục 7.1). Tập sách đó khép lại với Mục 7.2.1, “Sinh các Mẫu Tổ hợp Cơ bản”, vốn là phần đầu tiên của Mục 7.2, “Sinh Tất cả các Khả năng”. Giờ đây câu chuyện được tiếp nối, với những phần mở đầu của Mục 7.2.2, “Lập trình Quay lui”.

Quay lui (backtracking) là tên gọi cho một hệ thống kỹ thuật quan trọng vốn đã là trụ cột của các thuật toán tổ hợp ngay từ thuở ban đầu. Hơn một phần ba cuốn sách này được dành cho Mục 7.2.2.1, nơi khám phá các cấu trúc dữ liệu mà các mối liên kết của chúng thực hiện những vũ điệu đầy thú vị. Những cấu trúc như vậy đặc biệt lý tưởng cho lập trình quay lui nói chung, và cho “bài toán phủ chính xác” (XC — exact cover problem) nói riêng. Bài toán XC, còn được gọi là “phân hoạch tập hợp”, về bản chất yêu cầu tìm tất cả các cách để phủ một tập hợp gồm các *mục* (items), bằng cách chọn ra các tập hợp con thích hợp của các mục được gọi là các *tùy chọn* (options). Hàng chục ứng dụng quan trọng hóa ra lại là các trường hợp đặc biệt của XC, và phương pháp được ưu tiên lựa chọn cho những bài toán như vậy thường là sử dụng các liên kết nhảy múa (dancing links).

Trong khi viết phần tài liệu này, tôi đã vô cùng ngạc nhiên khi nhận ra rằng một sự mở rộng tưởng chừng như vô hại của bài toán XC cổ điển lại dẫn đến sự gia tăng khổng lồ về số lượng các trường hợp đặc biệt có ý nghĩa quan trọng. Bài toán mở rộng này, được gọi là XCC (viết tắt của “exact covering with colors” — phủ chính xác có màu), cho phép một số mục nhận các màu sắc khác nhau. Các mục được tô màu được phép phủ bởi nhiều tùy chọn khác nhau, miễn là các màu sắc đó tương thích với nhau.

<!-- [Vol. 4B | Book Page vi | PDF Page 8] -->
<a id="page-vi"></a>

Cảnh báo tiết lộ trước: Với các liên kết nhảy múa, chúng ta có thể giải các bài toán XCC gần như dễ dàng ngang với các bài toán XC! Do đó, tôi tin rằng việc nghiên cứu các bộ giải XCC, hiện đang ở giai đoạn trứng nước, chắc chắn sẽ trở nên hết sức quan trọng, và tôi đã cố gắng hết sức để giới thiệu chủ đề này tại đây. Ngoài ra còn có các phương pháp liên quan cho một lớp bài toán thậm chí còn tổng quát hơn được gọi là MCC (“multiple covering with colors” — phủ bội có màu), và để tìm các nghiệm XCC có *chi phí cực tiểu*.

Nếu bạn lật tới một trang ngẫu nhiên của Mục 7.2.2.1, rất có khả năng bạn sẽ bắt gặp một kiểu *câu đố* nào đó đang được thảo luận. Lý do là bởi các câu đố cho đến nay vẫn là phương tiện tốt nhất mà tôi biết để minh họa cho các thuật toán và kỹ thuật đang được giới thiệu ở đây. Trọng tâm của một câu đố rất dễ nắm bắt; và bản thân việc một số lượng phi thường các câu đố hoàn toàn khác nhau lại cùng hóa ra là những trường hợp đặc biệt của XCC và MCC đã là một điều đầy ý nghĩa. Quả thực, trở nên rõ ràng rằng cùng những ý tưởng đó sẽ giải quyết được nhiều bài toán phức tạp và khó giải thích hơn của “thế giới thực”.

Những công cụ mới do các liên kết nhảy múa mang lại cho phép tôi nhấn mạnh vào quá trình sáng tạo ra các câu đố *mới*, thay vì chỉ đơn thuần giải thích cách giải quyết các câu đố vốn đã được đặt ra từ trước. Tôi cũng đã cố gắng hết sức để bàn về lịch sử của từng thể loại câu đố, và vinh danh những nhà cách tân xuất sắc đã tạo ra chúng. Kết quả là, tôi rất vui mừng khi cuốn sách này giờ đây chứa đựng, như một sản phẩm phụ từ những nỗ lực giảng dạy các phương pháp máy tính của tôi, một kho báu thông tin về toán học giải trí — từ những tác phẩm kinh điển nổi tiếng như câu đố ghép cạnh, bài toán đặt hậu, polyomino, khối lập phương Soma, phân chia hình chữ nhật, hay những mẫu từ đan cài đầy lôi cuốn, cho đến những cơn sốt gần đây hơn như sudoku, slitherlink, masyu, và hitori.

Tôi đã có vô vàn niềm vui khi viết các phần khác của những tập sách này, nhưng không còn nghi ngờ gì nữa, Mục 7.2.2.1 là phần vui nhất. Và tôi biết rằng niềm thích thú của mình đối với những câu đố hay cũng được sẻ chia bởi một số lượng đáng kể các nhà khoa học máy tính và toán học hàng đầu, những người từng tâm sự với tôi rằng họ đã lựa chọn sự nghiệp của mình sau khi được truyền cảm hứng bởi những thử thách trí tuệ như thế.

> *Knuth thích đưa vào những cuốn sách đó* [Nghệ thuật Lập trình Máy tính]
> *nhiều tài liệu giải trí nhất có thể nhồi nhét được.*
> — MARTIN GARDNER, *Undiluted Hocus-Pocus* (2013)

Nửa sau của cuốn sách này được dành cho Mục 7.2.2.2, “Tính thỏa được” (Satisfiability), giải quyết một trong những bài toán nền tảng nhất trong toàn bộ ngành khoa học máy tính: Cho một hàm Boole, liệu các biến của nó có thể được gán ít nhất một mẫu gồm các số 0 và 1 sao cho hàm đó nhận giá trị đúng hay không? Bài toán này xuất hiện thường xuyên đến mức người ta đã đặt cho nó một biệt danh là ‘SAT’.

Tính thỏa được nghe qua có vẻ giống như một bài tập trừu tượng nhằm tìm hiểu các hệ thống hình thức, nhưng sự thật lại khác xa: Những phương pháp mang tính cách mạng để giải các bài toán SAT đã xuất hiện vào đầu thế kỷ hai mươi mốt, và chúng đã dẫn đến những ứng dụng làm thay đổi cuộc chơi trong công nghiệp. Những thứ được gọi là “bộ giải SAT” (SAT solvers) này giờ đây có thể thường xuyên tìm ra lời giải cho các bài toán thực tế liên quan đến hàng triệu biến số mà cho đến tận gần đây vẫn còn bị coi là khó một cách tuyệt vọng.

Tính thỏa được giữ vai trò quan trọng chủ yếu bởi vì đại số Boole vô cùng linh hoạt. Hầu như bất kỳ bài toán nào cũng có thể được phát biểu dưới dạng các phép toán logic cơ bản, và

<!-- [Vol. 4B | Book Page vii | PDF Page 9] -->
<a id="page-vii"></a>

cách phát biểu đó lại đặc biệt đơn giản trong rất nhiều trường hợp. Do đó, Mục 7.2.2.2 bắt đầu bằng mười ví dụ điển hình thuộc các ứng dụng khác nhau một trời một vực, và khép lại bằng các kết quả thực nghiệm chi tiết cho một trăm bài toán chuẩn (benchmarks) khác nhau. Sự đa dạng phong phú của những bài toán này — tất cả đều là các trường hợp đặc biệt của SAT — được minh họa trên các trang 300 và 301 (vốn là những trang tôi yêu thích nhất trong cuốn sách này).

Câu chuyện về tính thỏa được là bản anh hùng ca về thắng lợi của kỹ thuật phần mềm, hòa quyện cùng những liều lượng đậm đà của toán học tuyệt đẹp. Mục 7.2.2.2 giải thích phép màu đó đã diễn ra như thế nào, bằng cách trình bày chi tiết trọn vẹn về bảy bộ giải SAT, trải dài từ các phương pháp gọn nhẹ của Thuật toán A và B cho đến các phương pháp tầm cỡ công nghiệp, tối tân của các Thuật toán W, L, và C. (À thì tôi phải rào đón một chút: Các kỹ thuật mới vẫn liên tục được khám phá; do đó công nghệ SAT không ngừng phát triển và câu chuyện vẫn đang tiếp diễn. Nhưng tôi thực sự nghĩ rằng các Thuật toán W, L, và C so sánh khá tốt với những thuật toán xuất sắc nhất cùng phân khúc được biết đến vào năm 2010. Chúng không còn ở vị trí tiên phong sắc bén nhất nữa, nhưng chúng vẫn tốt một cách đáng kinh ngạc.)

Chà — các Mục 7.2.2.1 và 7.2.2.2 hóa ra lại trở thành những mục dài nhất, bỏ xa các mục khác, trong *Nghệ thuật Lập trình Máy tính* — đặc biệt là Mục 7.2.2.2. Bài toán SAT hiển nhiên là một ứng dụng sát thủ (killer app), bởi nó là chìa khóa mở ra lời giải cho biết bao bài toán khác. Hệ quả là tôi chỉ có thể hy vọng rằng cách trình bày dài dòng của mình không đồng thời “sát hại” luôn cả những độc giả trung thành! Khi tôi viết phần tài liệu này, chủ đề này dường như luôn chảy một cách tự nhiên sang chủ đề khác, nên chẳng có cách nào gọn gàng để tách bất kỳ mục nào trong hai mục đó thành các tiểu mục riêng biệt. (Vả lại đằng nào thì định dạng của TAOCP cũng không cho phép có một Mục 7.2.2.1.3 hay một Mục 7.2.2.2.6.)

Tôi đã cố gắng cải thiện vấn đề điều hướng của độc giả bằng cách thêm các tiêu đề phụ ở đầu mỗi trang bên phải. Hơn nữa, như thường lệ, các bài tập xuất hiện theo một trình tự đại략 song hành với trình tự mà các chủ đề tương ứng được đề cập trong phần văn bản chính. Vô số tham chiếu chéo được cung cấp giữa văn bản, bài tập, và hình minh họa, nhờ đó bạn có cơ hội khá tốt để theo kịp mạch sách. Tôi cũng đã cố gắng làm cho bảng chỉ mục trở nên toàn diện nhất có thể.

Hãy nhìn thử, chẳng hạn, vào một trang “ngẫu nhiên” — giả sử trang 264, vốn là một phần của tiểu mục bàn về các thuật toán Monte Carlo. Trên trang đó bạn sẽ thấy các bài tập 302, 303, 299, và 306 được nhắc tới. Vậy nên bạn có thể đoán được rằng các bài tập chính về thuật toán Monte Carlo được đánh số ở khoảng đầu những năm 300. (Quả thực, bài tập 306 giải quyết trường hợp đặc biệt quan trọng của “các thuật toán Las Vegas”; và các bài tập kế tiếp khám phá một khái niệm đầy mê hoặc có tên là “nhân đôi miễn cưỡng” (reluctant doubling).) Toàn bộ cuốn sách này tràn ngập những điều bất ngờ và những mối liên hệ gắn kết với các khía cạnh khác của khoa học máy tính.

Giống như trong các tập trước, các mục và tiểu mục của văn bản đôi khi có dấu hoa thị ($*$) đứng trước, mang ý nghĩa rằng các chủ đề được thảo luận ở đó thuộc loại “nâng cao” và có thể bỏ qua trong lần đọc đầu tiên.

Bạn có thể nghĩ rằng một cuốn sách dày 700 trang hẳn đã bị độn thêm những tài liệu bên lề. Nhưng tôi đã liên tục phải “cắt, cắt, cắt” trong lúc viết nó, bởi vì người ta còn biết nhiều hơn thế gấp bội! Tôi nhận thấy rằng những chủ đề mới mẻ và đầy tiềm năng thú vị-nhưng-chưa-được-khai-phá cứ liên tục nảy ra, dư sức lấp đầy cả một đời người; tuy vậy tôi biết rằng mình phải bước tiếp. Vì thế tôi hy vọng rằng mình đã tuyển chọn để trình bày ở đây một phần đáng kể những khái niệm sẽ trở nên quan trọng nhất khi thời gian trôi qua.

<!-- [Vol. 4B | Book Page viii | PDF Page 10] -->
<a id="page-viii"></a>

> *Mỗi tuần tôi lại bắt gặp những điều mới mẻ đầy cuốn hút*
> *mà đơn giản là tự chúng đang kêu gào được trở thành một phần của* Nghệ thuật.
> — DONALD E. KNUTH (2008)

Phần lớn cuốn sách này là tự thân trọn vẹn (self-contained), mặc dù có những mối liên hệ thường xuyên với các chủ đề đã được thảo luận trong các tập trước. Các chi tiết cấp thấp của lập trình ngôn ngữ máy vốn đã được trình bày sâu rộng; vì vậy các thuật toán trong cuốn sách hiện tại thường chỉ được đặc tả ở mức độ trừu tượng, độc lập với bất kỳ máy cụ thể nào. Tuy nhiên, một số khía cạnh của lập trình tổ hợp lại phụ thuộc nặng nề vào các chi tiết cấp thấp chưa từng nảy sinh trước đây; trong những trường hợp như vậy, tất cả các ví dụ trong cuốn sách này đều dựa trên máy tính `MMIX`, vốn thay thế cho máy `MIX` từng được định nghĩa trong các ấn bản đầu của Tập 1. Chi tiết về `MMIX` xuất hiện trong một cuốn phụ trương bìa mềm của tập đó có tên là *The Art of Computer Programming, Volume 1, Fascicle 1*, chứa các Mục $1.3.1'$, $1.3.2'$, v.v.; chúng cũng có sẵn trên mạng Internet, cùng với các trình hợp dịch (assemblers) và trình mô phỏng (simulators) có thể tải xuống.

Một tài nguyên có thể tải xuống khác, một bộ sưu tập các chương trình và dữ liệu có tên là *The Stanford GraphBase*, được trích dẫn rộng rãi trong các ví dụ của cuốn sách này. Độc giả được khuyến khích vọc thử với nó, nhằm học hỏi về các thuật toán tổ hợp theo cách mà tôi nghĩ sẽ là hiệu quả nhất và thú vị nhất.

Tôi đã viết gần một nghìn chương trình máy tính trong khi chuẩn bị tài liệu này, bởi tôi thấy rằng mình không thực sự hiểu được mọi thứ trừ phi cố gắng lập trình chúng. Tất nhiên phần lớn các chương trình đó đều khá ngắn; nhưng một số trong đó lại khá đồ sộ, và có thể gây hứng thú cho những người khác. Do đó tôi đã cung cấp một tuyển tập bằng cách liệt kê một số chương trình trong đó trên trang web sau:

$$\texttt{http://www-cs-faculty.stanford.edu/\char`\~knuth/programs.html}$$

Đặc biệt, bạn có thể tải xuống các chương trình DLX1, DLX2, DLX3, DLX5, DLX6, và DLX-PRE, vốn là các phiên bản thử nghiệm của các Thuật toán X, C, M, $\text{C}^\$$, Z, và P tương ứng, những người bạn đồng hành thường trực của tôi trong suốt quá trình viết Mục 7.2.2.1. Tương tự, SAT0, SAT0W, SAT8, SAT9, SAT10, SAT11, SAT11K, SAT13 là các chương trình tương đương với các Thuật toán A, B, W, S, D, L, $\text{L}'$, C tương ứng, trong Mục 7.2.2.2. Những chương trình như vậy sẽ rất hữu ích để giải nhiều bài tập, nếu bạn không có quyền truy cập vào các bộ giải XCC hoặc bộ giải SAT khác. Bạn cũng có thể tải xuống `SATexamples.tgz` từ trang đó; đây là một bộ sưu tập các chương trình dùng để sinh dữ liệu cho toàn bộ 100 ví dụ chuẩn được thảo luận trong văn bản, và nhiều hơn thế nữa.

Một số bài tập có liên quan đến các danh sách từ tiếng Anh mà tôi đã sử dụng khi chuẩn bị các ví dụ. Bạn sẽ cần dữ liệu từ

$$\texttt{http://www-cs-faculty.stanford.edu/\char`\~knuth/wordlists.tgz}$$

nếu bạn có đủ can đảm để làm các bài tập sử dụng những danh sách như vậy.

*Lưu ý Đặc biệt:* Trong suốt những năm tháng chuẩn bị Tập 4, tôi thường xuyên bắt gặp các kỹ thuật cơ bản của lý thuyết xác suất mà lẽ ra tôi đã đưa vào Mục 1.2 của Tập 1 nếu như tôi có khả năng tiên tri đủ để lường trước được chúng vào những năm 1960. Cuối cùng tôi nhận ra rằng mình nên gom phần lớn chúng lại vào chung một chỗ, bởi câu chuyện về những bước phát triển đó quá đỗi thú vị nên không thể bị xé lẻ thành những mảnh nhỏ rải rác khắp nơi.

<!-- [Vol. 4B | Book Page ix | PDF Page 11] -->
<a id="page-ix"></a>

Do đó cuốn sách này mở đầu bằng một phần hướng dẫn chuyên biệt và ôn tập về lý thuyết xác suất, trong một mục không đánh số có tựa đề “Kiến thức Toán học Cơ sở Tái luận” (Mathematical Preliminaries Redux). Các tham chiếu đến những phương trình và bài tập của mục này sử dụng chữ viết tắt ‘MPR’. (Hãy nghĩ đến từ “improvement” — sự cải thiện.)

Nhân tiện, ngay sau mục MPR đặc biệt đó, Mục 7.2.2 được chủ ý bắt đầu trên một trang bên trái; và các hình minh họa của nó được đánh số bắt đầu từ Hình 68. Lý do là bởi Mục 7.2.1 đã kết thúc ở Tập 4A trên một trang bên phải, và hình minh họa cuối cùng của nó là Hình 67. Biên tập viên của tôi đã quyết định coi Chương 7 như một đơn vị thống nhất duy nhất, mặc dù nó đang được chia nhỏ thành nhiều tập sách vật lý.

Xin gửi lời cảm ơn đặc biệt tới Nikolai Beluhov, Armin Biere, Niklas Eén, Marijn Heule, Holger Hoos, Wei-Hwa Huang, Svante Janson, Ernst Schulte-Geers, George Sicherman, Filip Stappers, và Udo Wermuth, vì những nhận xét chi tiết của họ đối với những nỗ lực trình bày ban đầu của tôi, cũng như tới hàng tá nhân士 thư tín khác đã đóng góp những đính chính mang tính sống còn. Biên tập viên của tôi tại Addison–Wesley, Mark Taub, đã dẫn dắt bộ sách này bước vào thế kỷ 21 một cách đầy điêu luyện; và Julie Nahil, trên cương vị nhà sản xuất nội dung cấp cao, đã tỉ mỉ đảm bảo rằng các tiêu chuẩn xuất bản cao nhất vẫn tiếp tục được duy trì. Cũng xin cảm ơn Tomas Rokicki vì đã giữ cho trạm làm việc Dell của tôi luôn ở trạng thái hoạt động hoàn hảo, cũng như InfoLab của Stanford vì đã cung cấp thêm năng lực tính toán khi cỗ máy đó chạm tới giới hạn của nó.

Tôi vui lòng trao một khoản “phí phát hiện” trị giá $\$2.56$ cho mỗi lỗi sai trong cuốn sách này khi nó được báo cáo lần đầu tiên cho tôi, bất kể lỗi đó thuộc về in ấn, kỹ thuật, hay lịch sử. Phần thưởng tương tự cũng áp dụng cho những mục từ mà tôi quên đưa vào bảng chỉ mục. Và những đề xuất có giá trị nhằm cải thiện văn bản có mức thưởng là $32\text{¢}$ mỗi đề xuất. (Hơn thế nữa, nếu bạn tìm ra một lời giải tốt hơn cho một bài tập, tôi sẽ thực sự cố gắng hết sức để mang lại cho bạn vinh quang bất tử, bằng cách công bố tên bạn trong các lần in tiếp theo:–)

Chúc bạn đọc sách vui vẻ!

*Stanford, California* $\hfill$ D. E. K.
*Tháng 6 năm 2022*

---

**Ghi chú về tài liệu tham khảo.** Một số tạp chí và kỷ yếu hội nghị thường xuyên được trích dẫn có các tên mã đặc biệt, xuất hiện trong phần Bảng chỉ mục và Thuật ngữ ở cuối cuốn sách này. Nhưng các loại ấn phẩm *IEEE Transactions* khác nhau được trích dẫn bằng cách đưa thêm một mã chữ cái chỉ loại giao dịch, in đậm đứng trước số tập. Ví dụ, ‘*IEEE Trans.* **C-35**’ có nghĩa là *IEEE Transactions on Computers*, tập 35. IEEE hiện không còn sử dụng các mã chữ cái tiện lợi này nữa, nhưng các mã đó không quá khó để giải mã: ‘**EC**’ từng là viết tắt của “Electronic Computers” (Máy tính Điện tử), ‘**IT**’ là “Information Theory” (Lý thuyết Thông tin), ‘**PAMI**’ là “Pattern Analysis and Machine Intelligence” (Phân tích Mẫu và Trí tuệ Máy), và ‘**SE**’ là “Software Engineering” (Kỹ thuật Phần mềm), v.v.; ‘**CAD**’ có nghĩa là “Computer-Aided Design of Integrated Circuits and Systems” (Thiết kế Vi mạch và Hệ thống có Máy tính Hỗ trợ).

Một tham chiếu chéo chẳng hạn như ‘bài tập 7.10–00’ trỏ tới một bài tập tương lai trong Mục 7.10 mà số thứ tự của nó hiện chưa được biết.

<!-- [Vol. 4B | Book Page x | PDF Page 12] -->
<a id="page-x"></a>

**Ghi chú về các ký hiệu.** Những quy ước đơn giản và trực quan cho việc biểu diễn đại số các khái niệm toán học luôn là một ân huệ đối với sự tiến bộ, đặc biệt là khi phần lớn các nhà nghiên cứu trên thế giới cùng chia sẻ một ngôn ngữ ký hiệu chung. Tình trạng hiện nay trong toán học tổ hợp đáng tiếc lại hơi lộn xộn về phương diện này, bởi vì cùng những ký hiệu đó đôi khi lại được sử dụng với những ý nghĩa hoàn toàn khác nhau bởi các nhóm người khác nhau; một số chuyên gia làm việc trong các phân ngành tương đối hẹp đã vô tình sản sinh ra những hệ thống ký hiệu xung đột nhau. Khoa học máy tính — ngành giao thoa với những mảng rộng lớn của toán học — cần phải tránh xa mối nguy hiểm này bằng cách áp dụng các ký hiệu nhất quán nội tại bất cứ khi nào có thể. Do đó, tôi thường xuyên phải lựa chọn giữa một số hệ thống ký hiệu cạnh tranh nhau, dù biết rằng sẽ không thể làm hài lòng tất cả mọi người. Tôi đã cố gắng hết sức để đưa ra những ký hiệu mà tôi tin là sẽ tốt nhất cho tương lai, thường là sau nhiều năm thử nghiệm và thảo luận với các đồng nghiệp, thường xuyên trăn trở đổi qua đổi lại giữa các phương án thay thế cho đến khi tìm được thứ hoạt động hiệu quả. Thông thường, vẫn có thể tìm được những quy ước thuận tiện mà những người khác chưa từng trưng dụng theo các cách thức mâu thuẫn nhau.

Phụ lục B là một bảng chỉ mục toàn diện cho tất cả các ký hiệu chính yếu được sử dụng trong cuốn sách hiện tại, tất yếu bao gồm cả một số ký hiệu (chưa?) phải là tiêu chuẩn. Nếu bạn bắt gặp một công thức trông có vẻ kỳ quặc và/hoặc khó hiểu, khả năng khá cao là Phụ lục B sẽ chỉ dẫn bạn tới một trang nơi ý định của tôi được làm sáng tỏ. Nhưng tôi cũng nên liệt kê ngay tại đây một vài trường hợp mà bạn có thể muốn lưu tâm khi đọc cuốn sách này lần đầu tiên:

- Các hằng số hệ thập lục phân (hexadecimal) có dấu thăng đứng trước. Ví dụ, ${}^\#\texttt{123}$ có nghĩa là $(123)_{16}$.
- Phép toán “monus” $x \mathbin{\dot{-}} y$, đôi khi được gọi là trừ chấm (dot-minus) hoặc phép trừ bão hòa (saturating subtraction), cho kết quả là $\max(0, x - y)$.
- Trung vị (median) của ba số $\{x, y, z\}$ được ký hiệu bởi $\langle xyz \rangle$.
- Các ký hiệu “hai dấu chấm” $(x \mathinner{..} y)$, $(x \mathinner{..} y]$, $[x \mathinner{..} y)$, và $[x \mathinner{..} y]$ được sử dụng để biểu thị các khoảng.
- Một tập hợp chẳng hạn như $\{x\}$, vốn chỉ bao gồm một phần tử duy nhất, thường được ký hiệu đơn giản là $x$ trong các ngữ cảnh như $X \cup x$ hoặc $X \setminus x$.
- Nếu $n$ là một số nguyên không âm, số lượng bit 1 trong biểu diễn nhị phân của $n$ là $\nu n$. Hơn nữa, nếu $n > 0$, các bit 1 ngoài cùng bên trái và ngoài cùng bên phải của $n$ lần lượt là $2^{\lambda n}$ và $2^{\rho n}$. Ví dụ, $\nu 10 = 2$, $\lambda 10 = 3$, $\rho 10 = 1$.
- Tích Đề-các (Cartesian product) của các đồ thị $G$ và $H$ được ký hiệu bởi $G \mathbin{\square} H$. Ví dụ, $C_m \mathbin{\square} C_n$ biểu thị một mặt xuyến (torus) $m \times n$, bởi vì $C_n$ biểu thị một chu trình gồm $n$ đỉnh.

<!-- [Vol. 4B | Book Page xi | PDF Page 13] -->
<a id="page-xi"></a>

# GHI CHÚ VỀ CÁC BÀI TẬP

CÁC BÀI TẬP trong bộ sách này được thiết kế cho việc tự học cũng như cho việc học tập trên lớp. Thật khó, nếu không muốn nói là bất khả thi, để bất kỳ ai có thể học một môn học thuần túy bằng cách đọc về nó, mà không áp dụng thông tin đó vào các bài toán cụ thể và qua đó được khuyến khích suy ngẫm về những gì vừa đọc. Hơn nữa, tất cả chúng ta đều học tốt nhất những điều mà tự bản thân mình khám phá ra. Do đó, các bài tập tạo thành một phần trọng yếu của công trình này; một nỗ lực rõ rệt đã được thực hiện nhằm giữ cho chúng mang tính cung cấp thông tin nhiều nhất có thể và nhằm tuyển chọn những bài toán vừa thú vị lại vừa mang tính giáo dục.

Trong nhiều cuốn sách, các bài tập dễ được tìm thấy trộn lẫn một cách ngẫu nhiên giữa những bài tập cực kỳ khó. Tuy nhiên, một sự pha trộn tạp nham như vậy thường không hay bởi độc giả muốn biết trước một bài toán lẽ ra phải mất bao lâu để giải — bằng không họ có thể sẽ просто bỏ qua toàn bộ các bài toán. Một ví dụ kinh điển của tình huống như vậy là cuốn sách *Dynamic Programming* (Quy hoạch Động) của Richard Bellman; đây là một công trình tiên phong, quan trọng trong đó một nhóm các bài toán được tập hợp lại cùng nhau ở cuối một số chương dưới tiêu đề “Bài tập và các Bài toán Nghiên cứu”, với những câu hỏi cực kỳ tầm thường xuất hiện ngay giữa những bài toán sâu sắc, chưa có lời giải. Người ta đồn rằng có lần ai đó đã hỏi Tiến sĩ Bellman làm thế nào để phân biệt được các bài tập với các bài toán nghiên cứu, và ông đã trả lời: “Nếu bạn giải được nó, thì nó là một bài tập; bằng không nó là một bài toán nghiên cứu.”

Có thể đưa ra những lập luận xác đáng cho việc đưa cả các bài toán nghiên cứu lẫn các bài tập rất dễ vào một cuốn sách thuộc thể loại này; do đó, để cứu độc giả khỏi tình thế tiến thoái lưỡng nan có thể xảy ra khi phải xác định bài nào ra bài nào, *các chỉ số đánh giá* (rating numbers) đã được cung cấp nhằm chỉ ra mức độ khó. Những con số này mang ý nghĩa tổng quát như sau:

| *Chỉ số* | *Ý nghĩa giải thích* |
| :--- | :--- |
| *00* | Một bài tập cực kỳ dễ có thể được trả lời ngay lập tức nếu nội dung của văn bản đã được hiểu; một bài tập như vậy hầu như luôn có thể được giải “nhẩm trong đầu”, trừ phi bạn đang làm nhiều việc cùng lúc (multitasking). |
| *10* | Một bài toán đơn giản khiến bạn phải suy nghĩ lại về tài liệu vừa đọc, nhưng hoàn toàn không khó chút nào. Bạn sẽ có thể làm xong bài này tối đa trong vòng một phút; bút chì và giấy có thể hữu ích trong việc thu được lời giải. |
| *20* | Một bài toán trung bình kiểm tra mức độ hiểu cơ bản về tài liệu trong văn bản, nhưng bạn có thể cần khoảng mười lăm hoặc hai mươi phút để trả lời nó một cách trọn vẹn. Thậm chí có thể là hai mươi lăm phút. |

<!-- [Vol. 4B | Book Page xii | PDF Page 14] -->
<a id="page-xii"></a>

| *Chỉ số* | *Ý nghĩa giải thích* |
| :--- | :--- |
| *30* | Một bài toán có độ khó và/hoặc độ phức tạp vừa phải; bài này có thể đòi hỏi hơn hai giờ làm việc để giải quyết một cách thỏa đáng, hoặc thậm chí lâu hơn nếu TV đang bật. |
| *40* | Một bài toán khá khó hoặc dài dòng, thích hợp làm đồ án môn học trong các tình huống lớp học. Một sinh viên sẽ có thể giải quyết bài toán trong một khoảng thời gian hợp lý, nhưng lời giải không hề tầm thường. |
| *50* | Một bài toán nghiên cứu vẫn chưa được giải quyết một cách thỏa đáng, theo như hiểu biết của tác giả vào thời điểm viết sách, mặc dù nhiều người đã cố gắng thử sức. Nếu bạn tìm ra câu trả lời cho một bài toán như vậy, bạn nên viết nó thành bài báo để công bố; hơn nữa, tác giả của cuốn sách này sẽ rất trân trọng nếu được nghe tin về lời giải đó càng sớm càng tốt (miễn là nó đúng). |

Bằng phép nội suy trong thang đo “logarit” này, ý nghĩa của các chỉ số đánh giá khác trở nên rõ ràng. Ví dụ, chỉ số *17* sẽ biểu thị một bài tập đơn giản hơn mức trung bình một chút. Các bài toán có chỉ số *50* mà sau đó được giải bởi một độc giả nào đó có thể sẽ xuất hiện với chỉ số *40* trong các ấn bản sau của cuốn sách, và trong danh sách đính chính được đăng tải trên mạng Internet (xem trang iv).

Số dư của chỉ số đánh giá khi chia cho 5 biểu thị khối lượng công việc chi tiết cần thực hiện. Như vậy, một bài tập có chỉ số *24* có thể mất nhiều thời gian để giải hơn một bài tập được đánh giá ở mức *25*, nhưng bài sau sẽ đòi hỏi nhiều tính sáng tạo hơn. Tất cả các bài tập có chỉ số từ *46* trở lên đều là những bài toán mở dành cho nghiên cứu trong tương lai, được đánh giá tùy theo số lượng các hướng tấn công khác nhau mà chúng đã chống trả được cho đến nay.

Tác giả đã cố gắng hết sức nghiêm túc để gán các chỉ số đánh giá chính xác, nhưng thật khó cho người ra đề có thể biết chính xác bài toán đó sẽ gây khó khăn đến mức nào đối với một người khác khi tìm kiếm lời giải; và mỗi người đều có năng khiếu đối với một số dạng bài toán nhất định hơn là đối với các dạng khác. Hy vọng rằng các chỉ số đánh giá đại diện cho một sự phỏng đoán tốt về mức độ khó, nhưng chúng nên được xem là những hướng dẫn mang tính tổng quát, chứ không phải là những chỉ báo tuyệt đối.

Cuốn sách này đã được viết cho những độc giả có trình độ đào tạo và sự tinh thông toán học khác nhau; kết quả là, một số bài tập chỉ dành cho việc sử dụng của những độc giả có thiên hướng toán học nhiều hơn. Chỉ số đánh giá có chữ *M* đứng trước nếu bài tập liên quan đến các khái niệm hoặc động cơ toán học ở mức độ lớn hơn mức cần thiết đối với một người chủ yếu chỉ quan tâm đến việc lập trình bản thân các thuật toán. Một bài tập được đánh dấu bằng hai chữ cái “*HM*” nếu lời giải của nó nhất thiết đòi hỏi kiến thức về giải tích hoặc toán học cao cấp khác không được phát triển trong cuốn sách này. Ký hiệu “*HM*” *không* nhất thiết hàm ý độ khó cao.

Một số bài tập có hình đầu mũi tên “►” đứng trước; ký hiệu này chỉ định các bài toán đặc biệt mang tính giáo dục và đặc biệt được khuyến nghị. Tất nhiên, không độc giả/sinh viên nào được kỳ vọng sẽ làm *tất cả* các bài tập, vì vậy những bài dường như có giá trị nhất đã được tách riêng ra. (Sự phân biệt này không có ý làm giảm giá trị của các bài tập khác!) Mỗi độc giả ít nhất nên cố gắng thử giải tất cả các bài toán có chỉ số từ *10* trở xuống; và các mũi tên có thể giúp chỉ ra bài toán nào trong số những bài có chỉ số cao hơn nên được dành sự ưu tiên.

<!-- [Vol. 4B | Book Page xiii | PDF Page 15] -->
<a id="page-xiii"></a>

Nhiều mục có tới hơn 100 bài tập. Làm thế nào bạn có thể tìm được lối đi giữa nhiều bài tập đến thế? Nhìn chung, trình tự của các bài tập có xu hướng đi theo trình tự của các ý tưởng trong phần văn bản chính. Các bài tập liền kề nhau được xây dựng dựa trên nhau, giống như trong những cuốn sách bài tập tiên phong của Pólya và Szegő. Các bài tập cuối cùng của một mục thường liên quan đến toàn bộ mục đó như một chỉnh thể, hoặc giới thiệu các chủ đề bổ sung.

Lời giải cho phần lớn các bài tập xuất hiện trong phần đáp án. Xin hãy sử dụng chúng một cách khôn ngoan; đừng lật xem đáp án cho đến khi bạn đã thực hiện một nỗ lực thực sự để tự mình giải bài toán, hoặc trừ phi bạn hoàn toàn không có thời gian để làm bài toán cụ thể này. *Sau khi* đã có được lời giải của riêng mình hoặc đã cố gắng giải bài toán một cách tử tế, bạn có thể thấy phần đáp án mang tính chỉ dẫn và hữu ích. Lời giải được đưa ra thường sẽ khá ngắn gọn, và nó sẽ phác thảo các chi tiết dưới giả định rằng bạn đã nghiêm túc cố gắng giải nó bằng phương tiện của chính mình trước đó. Đôi khi lời giải đưa ra ít thông tin hơn mức được hỏi; nhưng thường thì nó đưa ra nhiều hơn. Hoàn toàn có khả năng bạn có một câu trả lời tốt hơn câu trả lời được công bố ở đây, hoặc bạn có thể đã tìm thấy một lỗi sai trong lời giải đã công bố; trong trường hợp như vậy, tác giả sẽ rất vui lòng được biết các chi tiết đó. Các lần in sau của cuốn sách này sẽ đưa ra những lời giải đã được cải thiện cùng với tên của người giải ở những chỗ thích hợp.

Khi làm một bài tập, nhìn chung bạn có thể sử dụng đáp án của các bài tập trước đó, trừ phi bị cấm làm vậy một cách cụ thể. Các chỉ số đánh giá đã được gán với lưu ý này trong đầu; do đó hoàn toàn có khả năng bài tập $n + 1$ lại có chỉ số đánh giá thấp hơn bài tập $n$, ngay cả khi nó bao hàm kết quả của bài tập $n$ như một trường hợp đặc biệt.

$$\begin{array}{|ll@{\qquad\qquad}ll|}
\hline
\multicolumn{2}{|l}{\text{Tóm tắt các mã:}} & \textit{00} & \text{Ngay lập tức} \\
& & \textit{10} & \text{Đơn giản (một phút)} \\
& & \textit{20} & \text{Trung bình (mười lăm phút)} \\
\blacktriangleright & \text{Khuyến nghị} & \textit{30} & \text{Khá khó} \\
\textit{M} & \text{Định hướng toán học} & \textit{40} & \text{Đồ án môn học} \\
\textit{HM} & \text{Đòi hỏi “toán cao cấp”} & \textit{50} & \text{Bài toán nghiên cứu} \\
\hline
\end{array}$$

### BÀI TẬP

► **1.** [*00*] Chỉ số đánh giá “*M15*” có ý nghĩa là gì?

**2.** [*10*] Các bài tập trong một cuốn sách giáo khoa có thể mang lại giá trị gì cho người đọc?

**3.** [*HM45*] Chứng minh rằng mọi đa tạp 3 chiều đóng, đơn liên đều tương đương tôpô với một mặt cầu 3 chiều.

> *Những bậc nam nhân từng ra tranh cử, nổi danh vì phẩm giá được công nhận,*
> *Vì những chiến công anh dũng vinh quang, và vì dòng dõi cao quý;*
> *Được rèn luyện trong thao trường và nghệ thuật, trong những vũ điệu thiêng liêng và trong lời ca,*
> *Tất cả đều bị gạt bỏ và soán chỗ bởi một đám đông đê tiện tầm thường.*
> — ARISTOPHANES, *The Frogs* (405 TCN)

<!-- [Vol. 4B | Book Page xiv | PDF Page 16] -->
<a id="page-xiv"></a>

> *Đây lời khuyên của tôi, dành cho những Nghệ nhân muốn thu được lợi ích trong cuốn sách này,*
> *hoặc bất kỳ cuốn sách nào của tôi hiện đã xuất bản, hoặc sau này sẽ xuất bản,*
> *trước hết hãy đọc lướt qua chúng một cách tổng thể; sau đó đọc với sự phán đoán kỹ lưỡng hơn,*
> *và ở lần đọc thứ ba hãy khôn ngoan thực hành. Nhờ vậy rất ít điều còn chưa được biết tới.*
> — LEONARDE DIGGES, *A Boke named Tectonicon* (1556)

> *Giờ đây tôi mới nhận ra, dù đã quá muộn màng, sự Điên rồ của*
> *việc bắt đầu một Công trình trước khi chúng ta tính toán Chi phí,*
> *và trước khi chúng ta đánh giá đúng đắn Sức lực của chính mình để đi trọn đến cùng.*
> — DANIEL DEFOE, *Robinson Crusoe* (1719)

<!-- [Vol. 4B | Book Page xv | PDF Page 17] -->
<a id="page-xv"></a>

# MỤC LỤC

| Mục | Trang |
| :--- | ---: |
| **Lời nói đầu** | v |
| **Ghi chú về các Bài tập** | xi |
| **Kiến thức Toán học Cơ sở Tái luận** | 1 |
| $\qquad$ Các bất đẳng thức | 3 |
| $\qquad$ Martingale | 6 |
| $\qquad$ Các bất đẳng thức đuôi từ martingale | 8 |
| $\qquad$ Các ứng dụng | 9 |
| $\qquad$ Các mệnh đề hầu như chắc chắn, hoặc thậm chí hoàn toàn chắc chắn | 11 |
| $\qquad$ Bài tập | 12 |
| **Chương 7 — Tìm kiếm Tổ hợp** | 0 |
| 7.2. Sinh Tất cả các Khả năng | 0 |
| $\quad$ 7.2.1. Sinh các Mẫu Tổ hợp Cơ bản | 0 |
| $\quad$ 7.2.2. Lập trình Quay lui | 30 |
| $\qquad$ Cấu trúc dữ liệu | 32 |
| $\qquad$ Phương pháp của Walker | 33 |
| $\qquad$ Hoán vị và các cặp Langford | 34 |
| $\qquad$ Các hình chữ nhật từ | 36 |
| $\qquad$ Mã không dấu phẩy | 37 |
| $\qquad$ Sắp thứ tự động các lựa chọn | 38 |
| $\qquad$ Cấp phát tuần tự tái luận | 39 |
| $\qquad$ Các danh sách cho bài toán không dấu phẩy | 41 |
| $\qquad$ Một cơ chế tổng quát để thực hiện và hoàn tác | 43 |
| $\qquad$ Quay lui duyệt qua các mã không dấu phẩy | 44 |
| $\qquad$ Ước lượng thời gian chạy | 46 |
| $\qquad$ $*$Ước lượng số lượng nghiệm | 49 |
| $\qquad$ Phân tích bài toán thành nhân tử | 52 |
| $\qquad$ Ghi chú lịch sử | 53 |
| $\qquad$ Bài tập | 55 |
| $\qquad$ 7.2.2.1. Các liên kết nhảy múa (Dancing links) | 65 |
| $\qquad\quad$ Các bài toán phủ chính xác | 66 |
| $\qquad\quad$ Các mục thứ cấp | 70 |
| $\qquad\quad$ Báo cáo tiến độ | 73 |
| $\qquad\quad$ Sudoku | 74 |
| $\qquad\quad$ Polyomino | 79 |
| $\qquad\quad$ Polycube | 82 |
| $\qquad\quad$ Phân tích nhân tử một bài toán phủ chính xác | 83 |

<!-- [Vol. 4B | Book Page xvi | PDF Page 18] -->
<a id="page-xvi"></a>

| Mục | Trang |
| :--- | ---: |
| $\qquad\quad$ Phủ có kiểm soát màu | 87 |
| $\qquad\quad$ Đưa vào tính bội | 92 |
| $\qquad\quad$ $*$Một bước nhảy mới | 95 |
| $\qquad\quad$ $*$Phân tích Thuật toán X | 98 |
| $\qquad\quad$ $*$Phân tích các bài toán ghép cặp | 102 |
| $\qquad\quad$ $*$Duy trì sự tập trung hợp lý | 104 |
| $\qquad\quad$ Khai thác tính tương đương cục bộ | 106 |
| $\qquad\quad$ $*$Tiền xử lý các tùy chọn | 108 |
| $\qquad\quad$ Các nghiệm có chi phí cực tiểu | 111 |
| $\qquad\quad$ $*$Cài đặt các ngưỡng cắt tỉa chi phí cực tiểu | 116 |
| $\qquad\quad$ $*$Nhảy múa cùng ZDD | 119 |
| $\qquad\quad$ Tóm tắt | 122 |
| $\qquad\quad$ Ghi chú lịch sử | 123 |
| $\qquad\quad$ Bài tập — Bộ thứ nhất | 124 |
| $\qquad\quad$ Bài tập — Bộ thứ hai | 156 |
| $\qquad\quad$ Bài tập — Bộ thứ ba | 174 |
| $\qquad$ 7.2.2.2. Tính thỏa được (Satisfiability) | 185 |
| $\qquad\quad$ Các ứng dụng ví dụ | 188 |
| $\qquad\quad$ Các thuật toán quay lui | 211 |
| $\qquad\quad$ Các mệnh đề ngẫu nhiên | 231 |
| $\qquad\quad$ Hợp giải các mệnh đề | 238 |
| $\qquad\quad$ Các thuật toán học mệnh đề | 244 |
| $\qquad\quad$ Các thuật toán Monte Carlo | 261 |
| $\qquad\quad$ Bổ đề Cục bộ (The Local Lemma) | 265 |
| $\qquad\quad$ $*$Các thuật toán truyền thông điệp | 274 |
| $\qquad\quad$ $*$Tiền xử lý các mệnh đề | 279 |
| $\qquad\quad$ Mã hóa các ràng buộc thành mệnh đề | 281 |
| $\qquad\quad$ Lan truyền đơn vị và ép buộc | 287 |
| $\qquad\quad$ Phá vỡ tính đối xứng | 289 |
| $\qquad\quad$ Các ánh xạ bảo toàn tính thỏa được | 291 |
| $\qquad\quad$ Một trăm bộ kiểm thử | 297 |
| $\qquad\quad$ Tinh chỉnh các tham số | 308 |
| $\qquad\quad$ Khai thác tính song song | 312 |
| $\qquad\quad$ Lịch sử | 313 |
| $\qquad\quad$ Bài tập | 317 |

<!-- [Vol. 4B | Book Page xvii | PDF Page 19] -->
<a id="page-xvii"></a>

| Mục | Trang |
| :--- | ---: |
| **Đáp án cho các Bài tập** | 370 |
| **Phụ lục A — Bảng các Đại lượng Số học** | 656 |
| $\quad$ 1. Các Hằng số Cơ bản (thập phân) | 656 |
| $\quad$ 2. Các Hằng số Cơ bản (thập lục phân) | 657 |
| $\quad$ 3. Số Điều hòa, Số Bernoulli, Số Fibonacci | 658 |
| **Phụ lục B — Bảng chỉ mục các Ký hiệu** | 660 |
| **Phụ lục C — Bảng chỉ mục các Thuật toán và Định lý** | 666 |
| **Phụ lục D — Bảng chỉ mục các Bài toán Tổ hợp** | 667 |
| **Phụ lục E — Đáp án cho các Câu đố trong phần Đáp án** | 671 |
| **Bảng chỉ mục và Thuật ngữ** | 674 |

> *Chúng tôi — hay Phòng Đen (Black Chamber) — có một thỏa thuận nhỏ với [Knuth];*
> *ông ấy không xuất bản Tập 4 thực sự của bộ* Nghệ thuật Lập trình Máy tính,
> *và họ sẽ không biến ông ấy thành kẻ gặp trục trặc về mặt trao đổi chất.*
> — CHARLES STROSS, *The Atrocity Archive* (2001)

> *Trong những cuốn sách thuộc thể loại này, tôi chỉ có thể gợi ý rằng bạn hãy giữ cho nó*
> *đơn giản nhất trong phạm vi mà chủ đề cho phép.*
> — KODE VICIOUS (2012)

<!-- [Vol. 4B | Book Page xviii | PDF Page 20] -->
<a id="page-xviii"></a>

![Tranh đầu sách: Xúc xắc gỗ chạm khắc](../../assets/vol4b/frontispiece_dice.png)

<!-- [Vol. 4B | Book Page 1 | PDF Page 21] -->
<a id="page-1"></a>

# KIẾN THỨC TOÁN HỌC CƠ SỞ TÁI LUẬN

NHIỀU PHẦN của cuốn sách này làm việc với *xác suất rời rạc*, cụ thể là với một tập hợp hữu hạn hoặc vô hạn đếm được $\Omega$ gồm các biến cố sơ cấp (atomic events) $\omega$, mỗi biến cố có một xác suất cho trước $\Pr(\omega)$, trong đó

$$0 \le \Pr(\omega) \le 1 \qquad \text{và} \qquad \sum_{\omega \in \Omega} \Pr(\omega) = 1. \tag{1}$$

Tập hợp $\Omega$ này, cùng với hàm $\Pr$, được gọi là một “không gian xác suất”. Ví dụ, $\Omega$ có thể là tập hợp tất cả các cách xáo một bộ bài 52 lá, với $\Pr(\omega) = 1/52!$ cho mọi cách sắp xếp như vậy.

Một *biến cố* (event), xét theo trực giác, là một mệnh đề có thể đúng hoặc sai với một xác suất nhất định. Chẳng hạn, nó có thể là phát biểu “lá bài trên cùng là một quân Át”, với xác suất $1/13$. Về mặt hình thức, một biến cố $A$ là một tập hợp con của $\Omega$, cụ thể là tập hợp tất cả các biến cố sơ cấp mà tại đó mệnh đề tương ứng $A$ là đúng; và

$$\Pr(A) = \sum_{\omega \in A} \Pr(\omega) = \sum_{\omega \in \Omega} \Pr(\omega)[\omega \in A]. \tag{2}$$

Một *biến ngẫu nhiên* (random variable) là một hàm gán một giá trị cho mỗi biến cố sơ cấp. Chúng ta thường dùng các chữ cái in hoa cho các biến ngẫu nhiên, và các chữ cái in thường cho các giá trị mà chúng có thể nhận; do đó, ta có thể nói rằng xác suất của biến cố $X = x$ là $\Pr(X = x) = \sum_{\omega \in \Omega} \Pr(\omega)[X(\omega) = x]$. Trong ví dụ về bộ bài tây của chúng ta, lá bài trên cùng $T$ là một biến ngẫu nhiên, và ta có $\Pr(T = \text{Q}\spadesuit) = 1/52$. (Đôi khi, như ở đây, quy ước chữ cái in thường được bỏ qua.)

Các biến ngẫu nhiên $X_1, \dots, X_k$ được gọi là *độc lập* (independent) nếu

$$\Pr(X_1 = x_1 \text{ và } \cdots \text{ và } X_k = x_k) = \Pr(X_1 = x_1)\dots\Pr(X_k = x_k) \tag{3}$$

với mọi $(x_1, \dots, x_k)$. Ví dụ, nếu $F$ và $S$ biểu thị giá trị số (face value) và chất (suit) của lá bài trên cùng $T$, rõ ràng $F$ và $S$ là độc lập. Do đó nói riêng ta có $\Pr(T = \text{Q}\spadesuit) = \Pr(F = \text{Q})\Pr(S = \spadesuit)$. Nhưng $T$ *không* độc lập với lá bài dưới cùng, $B$; quả thực, ta có $\Pr(T = t \text{ và } B = b) \ne 1/52^2$ đối với *bất kỳ* lá bài $t$ và $b$ nào.

Một hệ thống gồm $n$ biến ngẫu nhiên được gọi là độc lập từng bộ $k$ ($k$-wise independent) nếu không có $k$ biến nào của nó phụ thuộc nhau. Với tính độc lập từng đôi ($2$-wise), chẳng hạn, ta có thể có biến $X$ độc lập với $Y$, biến $Y$ độc lập với $Z$, và biến $Z$ độc lập với $X$; tuy nhiên cả ba biến này không nhất thiết phải độc lập với nhau (xem bài tập 6). Tương tự, tính độc lập từng bộ $k$ không kéo theo tính độc lập từng bộ $(k + 1)$. Nhưng tính độc lập từng bộ $(k + 1)$ chắc chắn kéo theo tính độc lập từng bộ $k$.

*Xác suất có điều kiện* (conditional probability) của một biến cố $A$, khi biết một biến cố $B$, là

$$\Pr(A \mid B) = \frac{\Pr(A \cap B)}{\Pr(B)} = \frac{\Pr(A \text{ và } B)}{\Pr(B)}, \tag{4}$$

<!-- [Vol. 4B | Book Page 2 | PDF Page 22] -->
<a id="page-2"></a>

khi $\Pr(B) > 0$, bằng không thì nó là $\Pr(A)$. Hãy tưởng tượng việc tách toàn bộ không gian $\Omega$ thành hai phần, $\Omega' = B$ và $\Omega'' = \overline{B} = \Omega \setminus B$, với $\Pr(\Omega') = \Pr(B)$ và $\Pr(\Omega'') = 1 - \Pr(B)$. Nếu $0 < \Pr(B) < 1$, và nếu chúng ta gán các xác suất mới theo các quy tắc

$$\Pr'(\omega) = \Pr(\omega \mid \Omega') = \frac{\Pr(\omega)[\omega \in \Omega']}{\Pr(\Omega')}, \quad \Pr''(\omega) = \Pr(\omega \mid \Omega'') = \frac{\Pr(\omega)[\omega \in \Omega'']}{\Pr(\Omega'')},$$

chúng ta thu được các không gian xác suất mới $\Omega'$ và $\Omega''$, cho phép ta chiêm nghiệm một thế giới nơi $B$ luôn đúng và một thế giới khác nơi $B$ luôn sai. Nó giống như việc đi theo hai nhánh trong một cái cây, mà mỗi nhánh đều có logic của riêng mình. Xác suất có điều kiện rất quan trọng đối với việc phân tích thuật toán bởi các thuật toán thường đi vào các trạng thái khác nhau nơi các xác suất khác nhau trở nên phù hợp. Lưu ý rằng chúng ta luôn có

$$\Pr(A) = \Pr(A \mid B) \cdot \Pr(B) + \Pr(A \mid \overline{B}) \cdot \Pr(\overline{B}). \tag{5}$$

Các biến cố $A_1, \dots, A_k$ được gọi là độc lập nếu các biến ngẫu nhiên $[A_1], \dots, [A_k]$ là độc lập. (Ký hiệu ngoặc vuông áp dụng theo cách thông thường cho các biến-cố-dưới-dạng-mệnh-đề, chứ không chỉ cho các biến-cố-dưới-dạng-tập-con: $[A] = 1$ nếu $A$ đúng, ngược lại $[A] = 0$.) Bài tập 20 chứng minh rằng điều này xảy ra khi và chỉ khi

$$\Pr\left(\bigcap_{j \in J} A_j\right) = \prod_{j \in J} \Pr(A_j), \qquad \text{với mọi } J \subseteq \{1, \dots, k\}. \tag{6}$$

Nói riêng, hai biến cố $A$ và $B$ là độc lập khi và chỉ khi $\Pr(A \mid B) = \Pr(A)$.

Khi các giá trị của một biến ngẫu nhiên $X$ là các số thực hoặc số phức, chúng ta đã định nghĩa *giá trị kỳ vọng* (expected value) $\text{E}\,X$ của nó trong Mục 1.2.10: Ta đã nói rằng

$$\text{E}\,X = \sum_{\omega \in \Omega} X(\omega)\Pr(\omega) = \sum_x x\Pr(X = x), \tag{7}$$

miễn là định nghĩa này có nghĩa khi các tổng được lấy trên vô hạn các giá trị khác không. (Tổng đó phải hội tụ tuyệt đối.) Một trường hợp đơn giản nhưng cực kỳ quan trọng nảy sinh khi $A$ là một biến cố bất kỳ, và khi $X = [A]$ là một biến ngẫu nhiên nhị phân biểu diễn tính đúng đắn của biến cố đó; khi ấy

$$\text{E}\,[A] = \sum_{\omega \in \Omega} [A](\omega)\Pr(\omega) = \sum_{\omega \in \Omega} [\omega \in A]\Pr(\omega) = \sum_{\omega \in A} \Pr(\omega) = \Pr(A). \tag{8}$$

Chúng ta cũng đã lưu ý rằng kỳ vọng của một tổng, $\text{E}(X_1 + \cdots + X_k)$, luôn bằng tổng các kỳ vọng, $(\text{E}\,X_1) + \cdots + (\text{E}\,X_k)$, bất kể các biến ngẫu nhiên $X_j$ có độc lập hay không. Hơn nữa kỳ vọng của một tích, $\text{E}\,X_1 \dots X_k$, bằng tích các kỳ vọng, $(\text{E}\,X_1)\dots(\text{E}\,X_k)$, nếu các biến đó quả thực độc lập với nhau. Trong Mục 3.3.2 chúng ta đã định nghĩa hiệp phương sai (covariance),

$$\text{covar}(X, Y) = \text{E}\big((X - \text{E}\,X)(Y - \text{E}\,Y)\big) = (\text{E}\,XY) - (\text{E}\,X)(\text{E}\,Y), \tag{9}$$

vốn có xu hướng đo lường cách thức $X$ và $Y$ phụ thuộc lẫn nhau. Phương sai (variance), $\text{var}(X)$, chính là $\text{covar}(X, X)$; công thức ở giữa trong (9) chỉ ra lý do vì sao nó luôn không âm bất cứ khi nào biến ngẫu nhiên $X$ chỉ nhận các giá trị thực.

Tất cả những khái niệm về giá trị kỳ vọng này đều được chuyển sang cho *kỳ vọng có điều kiện* (conditional expectation),

$$\text{E}(X \mid A) = \sum_{\omega \in A} X(\omega)\frac{\Pr(\omega)}{\Pr(A)} = \sum_x x\frac{\Pr(X = x \text{ và } A)}{\Pr(A)}, \tag{10}$$

<!-- [Vol. 4B | Book Page 3 | PDF Page 23] -->
<a id="page-3"></a>

với điều kiện biến cố $A$ bất kỳ xảy ra, khi chúng ta muốn làm việc trong không gian xác suất mà tại đó $A$ là đúng. (Nếu $\Pr(A) = 0$, ta định nghĩa $\text{E}(X \mid A) = \text{E}\,X$.) Một trong những công thức quan trọng nhất, tương tự như (5), là

$$\begin{aligned}
\text{E}\,X &= \sum_y \text{E}(X \mid Y = y)\Pr(Y = y) \\
&= \sum_y \sum_x x\Pr(X = x \mid Y = y)\Pr(Y = y).
\end{aligned} \tag{11}$$

Hơn nữa, còn có một loại kỳ vọng có điều kiện quan trọng khác: Khi $X$ và $Y$ là các biến ngẫu nhiên, thường rất hữu ích nếu viết ‘$\text{E}(X \mid Y)$’ để chỉ “kỳ vọng của $X$ khi biết $Y$”. Sử dụng ký hiệu đó, Phương trình (11) đơn giản trở thành

$$\text{E}\,X = \text{E}\big(\text{E}(X \mid Y)\big). \tag{12}$$

Đây là một đồng nhất thức thực sự kỳ diệu, tuyệt vời để phẩy tay nói lướt và để gây ấn tượng với người ngoài ngành — ngoại trừ việc nó có thể gây bối rối cho đến khi bạn hiểu được ý nghĩa thực sự của nó.

Trước hết, nếu $Y$ là một biến Boole, ‘$\text{E}(X \mid Y)$’ trông có vẻ như mang ý nghĩa là ‘$\text{E}(X \mid Y = 1)$’, tức là khẳng định rằng $Y$ đúng, giống hệt như ‘$\text{E}(X \mid A)$’ khẳng định tính đúng đắn của $A$ trong (10). Không; cách hiểu đó là sai, hoàn toàn sai. Hãy cảnh giác.

Thứ hai, bạn có thể nghĩ về $\text{E}(X \mid Y)$ như một hàm của $Y$. À, đúng vậy; nhưng cách tốt nhất để hiểu $\text{E}(X \mid Y)$ là xem nó như một *biến ngẫu nhiên*. Đó là lý do tại sao chúng ta được phép tính giá trị kỳ vọng của nó trong (12).

Tất cả các biến ngẫu nhiên đều là các hàm của những biến cố sơ cấp $\omega$. Giá trị của $\text{E}(X \mid Y)$ tại $\omega$ là trung bình cộng của $X(\omega')$ trên tất cả các biến cố $\omega'$ sao cho $Y(\omega') = Y(\omega)$:

$$\text{E}(X \mid Y)(\omega) = \sum_{\omega' \in \Omega} X(\omega')\Pr(\omega')[Y(\omega') = Y(\omega)] / \Pr(Y = Y(\omega)). \tag{13}$$

Tương tự, $\text{E}(X \mid Y_1, \dots, Y_r)$ lấy trung bình trên các biến cố có $Y_j(\omega') = Y_j(\omega)$ với $1 \le j \le r$.

Ví dụ, giả sử $X_1$ đến $X_n$ là các biến ngẫu nhiên nhị phân bị ràng buộc bởi điều kiện $\nu(X_1 \dots X_n) = X_1 + \cdots + X_n = m$, trong đó $m$ và $n$ là các hằng số với $0 \le m \le n$; tất cả $\binom{n}{m}$ vectơ bit $X_1 \dots X_n$ như vậy được giả sử là có khả năng xảy ra ngang nhau. Rõ ràng $\text{E}\,X_1 = m/n$. Nhưng $\text{E}(X_2 \mid X_1)$ bằng bao nhiêu? Nếu $X_1 = 0$, kỳ vọng của $X_2$ là $m/(n - 1)$; ngược lại kỳ vọng đó là $(m - 1)/(n - 1)$; do đó $\text{E}(X_2 \mid X_1) = (m - X_1)/(n - 1)$. Và $\text{E}(X_k \mid X_1, \dots, X_{k-1})$ bằng bao nhiêu? Câu trả lời rất dễ, một khi bạn đã quen với ký hiệu này: Nếu $\nu(X_1 \dots X_{k-1}) = r$, thì $X_k \dots X_n$ là một vectơ bit ngẫu nhiên với $\nu(X_k \dots X_n) = m - r$; do đó giá trị trung bình của $X_k$ sẽ là $(m - r)/(n + 1 - k)$ trong trường hợp đó. Ta kết luận rằng

$$\text{E}(X_k \mid X_1, \dots, X_{k-1}) = \frac{m - \nu(X_1 \dots X_{k-1})}{n + 1 - k}, \qquad \text{với } 1 \le k \le n. \tag{14}$$

Các biến ngẫu nhiên ở cả hai vế của những phương trình này là như nhau.

### Các bất đẳng thức.

Trong thực tế, chúng ta thường muốn chứng minh rằng một số biến cố nhất định là hiếm gặp, theo nghĩa là chúng xảy ra với xác suất rất nhỏ. Ngược lại, mục tiêu của chúng ta đôi khi lại là chỉ ra rằng một biến cố là *không* hiếm gặp. Và chúng ta gặp may, bởi các nhà toán học đã phát minh ra một số cách khá dễ dàng để suy ra các cận trên hoặc cận dưới cho xác suất, ngay cả khi chưa biết các giá trị chính xác.

<!-- [Vol. 4B | Book Page 4 | PDF Page 24] -->
<a id="page-4"></a>

Chúng ta đã thảo luận về kỹ thuật quan trọng nhất thuộc loại này trong Mục 1.2.10. Được phát biểu dưới dạng hết sức tổng quát, ý tưởng cơ bản có thể được công thức hóa như sau: *Giả sử $f$ là một hàm không âm bất kỳ sao cho $f(x) \ge s > 0$ khi $x \in S$. Khi đó*

$$\Pr(X \in S) \le \text{E}\,f(X)/s, \tag{15}$$

*miễn là $\Pr(X \in S)$ và $\text{E}\,f(X)$ đều tồn tại.* Ví dụ, $f(x) = |x|$ mang lại

$$\Pr(|X| \ge m) \le \text{E}\,|X|/m \tag{16}$$

bất cứ khi nào $m > 0$. Phép chứng minh đơn giản đến kinh ngạc, bởi vì hiển nhiên ta có

$$\text{E}\,f(X) \ge \Pr(X \in S) \cdot s + \Pr(X \notin S) \cdot 0. \tag{17}$$

Công thức (15) thường được gọi là *bất đẳng thức Markov*, bởi vì A. A. Markov đã thảo luận trường hợp đặc biệt $f(x) = |x|^a$ trong *Izviestiia Imp. Akad. Nauk* (6) **1** (1907), 707–716. Nếu ta đặt $f(x) = (x - \text{E}\,X)^2$, ta nhận được bất đẳng thức nổi tiếng từ thế kỷ 19 của Bienaymé và Chebyshev:

$$\Pr\big(|X - \text{E}\,X| \ge r\big) \le \text{var}(X)/r^2. \tag{18}$$

Trường hợp $f(x) = e^{ax}$ cũng cực kỳ hữu ích.

Một ước lượng nền tảng khác, được biết đến với tên gọi *bất đẳng thức Jensen* [*Acta Mathematica* **30** (1906), 175–193], áp dụng cho các hàm *lồi* (convex) $f$; cho đến nay chúng ta mới chỉ thấy nó như một “gợi ý” cho bài tập 6.2.2–36(!). Hàm nhận giá trị thực $f$ được gọi là lồi trong một khoảng $I$ của đường thẳng thực, và $-f$ được gọi là lõm (concave) trong $I$, nếu

$$f(px + qy) \le pf(x) + qf(y) \qquad \text{với mọi } x, y \in I, \tag{19}$$

bất cứ khi nào $p \ge 0$, $q \ge 0$, và $p + q = 1$. Điều kiện này hóa ra tương đương với việc nói rằng $f''(x) \ge 0$ với mọi $x \in I$, nếu $f$ có đạo hàm cấp hai $f''$. Ví dụ, các hàm $e^{ax}$ và $x^{2n}$ là lồi đối với mọi hằng số $a$ và mọi số nguyên không âm $n$; và nếu ta giới hạn việc xem xét ở các giá trị dương của $x$, thì $f(x) = x^n$ là lồi đối với *mọi* số nguyên $n$ (đáng chú ý là $f(x) = 1/x$ khi $n = -1$). Các hàm $\ln(1/x)$ và $x\ln x$ cũng lồi khi $x > 0$. Bất đẳng thức Jensen phát biểu rằng

$$f(\text{E}\,X) \le \text{E}\,f(X) \tag{20}$$

khi $f$ lồi trong khoảng $I$ và biến ngẫu nhiên $X$ chỉ nhận các giá trị trong $I$. (Xem bài tập 42 để biết cách chứng minh.) Ví dụ, ta có $1/\text{E}\,X \le \text{E}(1/X)$ và $\ln\text{E}\,X \ge \text{E}\ln X$ và $(\text{E}\,X)\ln\text{E}\,X \le \text{E}(X\ln X)$, khi $X$ dương, vì hàm $\ln x$ lõm với $x > 0$. Lưu ý rằng (20) thực chất rút gọn về chính định nghĩa của tính lồi, (19), trong trường hợp đặc biệt khi $X = x$ với xác suất $p$ và $X = y$ với xác suất $q = 1 - p$.

Tiếp theo trong danh sách các bất đẳng thức hữu ích đáng kinh ngạc của chúng ta là hai kết quả cổ điển áp dụng cho bất kỳ biến ngẫu nhiên $X$ nào có giá trị là các số nguyên không âm:

$$\begin{aligned}
\Pr(X > 0) &\le \text{E}\,X; &\qquad &\text{(“nguyên lý mômen thứ nhất”)} \tag{21} \\
\Pr(X > 0) &\ge (\text{E}\,X)^2 / (\text{E}\,X^2). &\qquad &\text{(“nguyên lý mômen thứ hai”)} \tag{22}
\end{aligned}$$

Công thức (21) là hiển nhiên, bởi vì vế trái là $p_1 + p_2 + p_3 + \cdots$ khi $p_k$ là xác suất để $X = k$, trong khi vế phải là $p_1 + 2p_2 + 3p_3 + \cdots$.

<!-- [Vol. 4B | Book Page 5 | PDF Page 25] -->
<a id="page-5"></a>

Công thức (22) không hoàn toàn hiển nhiên như vậy; nó là $p_1 + p_2 + p_3 + \cdots$ ở vế trái và $(p_1 + 2p_2 + 3p_3 + \cdots)^2 / (p_1 + 4p_2 + 9p_3 + \cdots)$ ở vế phải. Tuy nhiên, giống như những gì chúng ta đã thấy với bất đẳng thức Markov, có một phép chứng minh đơn giản đến kinh ngạc, một khi ta tình cờ khám phá ra nó: Nếu $X$ không âm nhưng không phải luôn luôn bằng không, ta có

$$\begin{aligned}
\text{E}\,X^2 &= \text{E}(X^2 \mid X > 0)\Pr(X > 0) + \text{E}(X^2 \mid X = 0)\Pr(X = 0) \\
&= \text{E}(X^2 \mid X > 0)\Pr(X > 0) \\
&\ge \big(\text{E}(X \mid X > 0)\big)^2 \Pr(X > 0) = (\text{E}\,X)^2 / \Pr(X > 0).
\end{aligned} \tag{23}$$

Trên thực tế, phép chứng minh này chỉ ra rằng nguyên lý mômen thứ hai vẫn đúng ngay cả khi $X$ không bị giới hạn ở các giá trị nguyên (xem bài tập 46). Hơn nữa, lập luận này có thể được làm mạnh thêm để chỉ ra rằng (22) vẫn đúng ngay cả khi $X$ có thể nhận các giá trị *âm* tùy ý, chỉ cần thỏa mãn điều kiện $\text{E}\,X \ge 0$ (xem bài tập 47). Xem thêm bài tập 118.

Bài tập 54 áp dụng (21) và (22) vào việc nghiên cứu đồ thị ngẫu nhiên.

Một bất đẳng thức quan trọng khác, áp dụng trong trường hợp đặc biệt khi $X = X_1 + \cdots + X_m$ là tổng của các biến ngẫu nhiên *nhị phân* $X_j$, đã được giới thiệu gần đây hơn bởi S. M. Ross [*Probability, Statistics, and Optimization* (New York: Wiley, 1994), 185–190], người gọi nó là “bất đẳng thức kỳ vọng có điều kiện”:

$$\Pr(X > 0) \ge \sum_{j=1}^m \frac{\text{E}\,X_j}{\text{E}(X \mid X_j = 1)}. \tag{24}$$

Ross đã chỉ ra rằng vế phải của bất đẳng thức này luôn lớn hơn hoặc bằng cận $(\text{E}\,X)^2 / (\text{E}\,X^2)$ mà ta thu được từ nguyên lý mômen thứ hai (xem bài tập 50). Hơn nữa, (24) thường dễ tính toán hơn, mặc dù thoạt nhìn nó có vẻ phức tạp hơn.

Ví dụ, phương pháp của ông áp dụng rất đẹp vào bài toán ước lượng một đa thức độ tin cậy (reliability polynomial), $f(p_1, \dots, p_n)$, khi $f$ là một hàm Boole đơn điệu; ở đây $p_j$ biểu thị xác suất để thành phần thứ $j$ của một hệ thống đang “hoạt động”. Chúng ta đã nhận xét trong Mục 7.1.4 rằng các đa thức độ tin cậy có thể được tính giá trị chính xác, bằng cách sử dụng các phương pháp BDD, khi $n$ tương đối nhỏ; nhưng các phép xấp xỉ là cần thiết khi $f$ trở nên phức tạp. Ví dụ đơn giản $f(x_1, \dots, x_5) = x_1 x_2 x_3 \lor x_2 x_3 x_4 \lor x_4 x_5$ minh họa phương pháp tổng quát của Ross: Giả sử $(Y_1, \dots, Y_5)$ là các biến ngẫu nhiên nhị phân độc lập, với $\text{E}\,Y_j = p_j$; và đặt $X = X_1 + X_2 + X_3$, trong đó $X_1 = Y_1 Y_2 Y_3$, $X_2 = Y_2 Y_3 Y_4$, và $X_3 = Y_4 Y_5$ tương ứng với các nguyên nhân nguyên tố (prime implicants) của $f$. Khi đó $\Pr(X > 0) = \Pr(f(Y_1, \dots, Y_5) = 1) = \text{E}\,f(Y_1, \dots, Y_5) = f(p_1, \dots, p_5)$, bởi vì các biến $Y$ là độc lập. Và ta có thể tính cận trong (24) một cách dễ dàng:

$$\Pr(X > 0) \ge \frac{p_1 p_2 p_3}{1 + p_4 + p_4 p_5} + \frac{p_2 p_3 p_4}{p_1 + 1 + p_5} + \frac{p_4 p_5}{p_1 p_2 p_3 + p_2 p_3 + 1}. \tag{25}$$

Chẳng hạn, nếu mỗi $p_j$ bằng $0.9$, công thức này cho kết quả $\approx 0.848$, trong khi $(\text{E}\,X)^2 / (\text{E}\,X^2) \approx 0.847$; giá trị thực sự, $p_1 p_2 p_3 + p_2 p_3 p_4 + p_4 p_5 - p_1 p_2 p_3 p_4 - p_2 p_3 p_4 p_5$, là $0.9558$.

Nhiều bất đẳng thức quan trọng khác liên quan đến các giá trị kỳ vọng đã được khám phá, trong đó có ý nghĩa nhất đối với mục đích của chúng ta trong cuốn sách này là *bất đẳng thức FKG* được thảo luận trong bài tập 61. Nó mang lại những phép chứng minh dễ dàng rằng một số biến cố nhất định có tương quan với nhau, như được minh họa trong bài tập 62.

<!-- [Vol. 4B | Book Page 6 | PDF Page 26] -->
<a id="page-6"></a>

### Martingale.

Một dãy các biến ngẫu nhiên phụ thuộc có thể rất khó phân tích, nhưng nếu các biến đó tuân theo những ràng buộc bất biến thì chúng ta thường có thể khai thác cấu trúc của chúng. Đặc biệt, tính chất “martingale”, được đặt theo tên của một chiến lược cá cược cổ điển (xem bài tập 67), tỏ ra hữu ích đến kinh ngạc khi nó được áp dụng. Joseph L. Doob đã làm nổi bật các martingale trong cuốn sách tiên phong *Stochastic Processes* (New York: Wiley, 1953) của mình, và phát triển lý thuyết sâu rộng về chúng.

Dãy $\langle Z_n \rangle = Z_0, Z_1, Z_2, \dots$ gồm các biến ngẫu nhiên nhận giá trị thực được gọi là một *martingale* nếu nó thỏa mãn điều kiện

$$\text{E}(Z_{n+1} \mid Z_0, \dots, Z_n) = Z_n \qquad \text{với mọi } n \ge 0. \tag{26}$$

(Như thường lệ, chúng ta cũng ngầm giả sử rằng các kỳ vọng $\text{E}\,Z_n$ đều xác định tốt.) Ví dụ, khi $n = 0$, biến ngẫu nhiên $\text{E}(Z_1 \mid Z_0)$ phải trùng với biến ngẫu nhiên $Z_0$ (xem bài tập 63).

Hình P minh họa “mô hình bình” (urn model) nổi tiếng của George Pólya [F. Eggenberger và G. Pólya, *Zeitschrift für angewandte Math. und Mech.* **3** (1923), 279–289], vốn gắn liền với một martingale đặc biệt thú vị. Hãy tưởng tượng một chiếc bình ban đầu chứa hai quả bóng, một đỏ và một đen. Lặp đi lặp lại việc lấy ra một quả bóng được chọn ngẫu nhiên từ bình, sau đó bỏ nó trở lại bình và thêm vào một quả bóng mới có cùng màu. Số lượng $(r, b)$ các quả bóng đỏ và đen sẽ đi theo một đường đi trong sơ đồ, với các xác suất cục bộ tương ứng được chỉ ra trên mỗi nhánh.

Người ta có thể chỉ ra không mấy khó khăn rằng tất cả $n + 1$ nút ở mức $n$ của Hình P sẽ đạt tới với cùng một xác suất, $1/(n + 1)$. Hơn nữa, xác suất để một quả bóng đỏ được chọn khi đi từ một mức bất kỳ xuống mức kế tiếp luôn là $1/2$. Do đó, sơ đồ chiếc bình thoạt nhìn có vẻ khá hiền hòa và đồng đều. Nhưng trên thực tế, quá trình này hóa ra lại ẩn chứa đầy rẫy những điều bất ngờ, bởi vì bất kỳ sự mất cân bằng nào giữa màu đỏ và màu đen đều có xu hướng tự duy trì chính nó. Ví dụ, nếu quả bóng đầu tiên được chọn là màu đen, khiến ta đi từ $(1, 1)$ tới $(1, 2)$, thì xác suất để số bóng đỏ có thể vượt qua số bóng đen ở một thời điểm nào đó trong tương lai chỉ là $2\ln 2 - 1 \approx .386$ (xem bài tập 88).

Một cách tốt để phân tích quá trình của Pólya là sử dụng sự kiện rằng các tỷ số $r/(r + b)$ tạo thành một martingale. Mỗi lần rút bóng ở bình sẽ làm thay đổi tỷ số này thành $(r + 1)/(r + b + 1)$ (với xác suất $r/(r + b)$) hoặc thành $r/(r + b + 1)$ (với xác suất $b/(r + b)$); vì vậy tỷ số mới theo kỳ vọng là $(rb + r^2 + r)/((r + b)(r + b + 1)) = r/(r + b)$, không hề khác so với trước đó. Một cách hình thức hơn, đặt $X_0 = 1$, và với $n > 0$ gọi $X_n$ là biến ngẫu nhiên ‘$[\text{quả bóng thứ } n \text{ được chọn có màu đỏ}]$’. Khi đó có $X_0 + \cdots + X_n$ quả bóng đỏ và $\overline{X}_0 + \cdots + \overline{X}_n + 1$ quả bóng đen tại mức $n$ của Hình P; và dãy $\langle Z_n \rangle$ là một martingale nếu ta định nghĩa

$$Z_n = (X_0 + \cdots + X_n)/(n + 2). \tag{27}$$

Trong thực tế, thường thuận tiện nhất khi định nghĩa các martingale $Z_0, Z_1, \dots$ theo các biến ngẫu nhiên phụ trợ $X_0, X_1, \dots$, giống như chúng ta vừa làm. Dãy $\langle Z_n \rangle$ được gọi là một *martingale đối với dãy* $\langle X_n \rangle$ nếu $Z_n$ là một hàm của $(X_0, \dots, X_n)$ thỏa mãn

$$\text{E}(Z_{n+1} \mid X_0, \dots, X_n) = Z_n \qquad \text{với mọi } n \ge 0. \tag{28}$$

<!-- [Vol. 4B | Book Page 7 | PDF Page 27] -->
<a id="page-7"></a>

![Hình P. Mô hình bình của Pólya.](../../assets/vol4b/fig_p_polya_urn.png)

**Hình P.** Mô hình bình của Pólya. Xác suất đi theo bất kỳ đường đi hướng xuống nào từ $(1, 1)$ tới $(r, b)$ bằng tích của các xác suất được hiển thị trên các nhánh.

Hơn nữa, chúng ta nói rằng một dãy $\langle Y_n \rangle$ là *công bằng đối với dãy* (fair with respect to the sequence) $\langle X_n \rangle$ nếu $Y_n$ là một hàm của $(X_0, \dots, X_n)$ thỏa mãn điều kiện đơn giản hơn

$$\text{E}(Y_{n+1} \mid X_0, \dots, X_n) = 0 \qquad \text{với mọi } n \ge 0; \tag{29}$$

và ta gọi $\langle Y_n \rangle$ là *công bằng* bất cứ khi nào

$$\text{E}(Y_{n+1} \mid Y_0, \dots, Y_n) = 0 \qquad \text{với mọi } n \ge 0. \tag{30}$$

Bài tập 77 chứng minh rằng (28) kéo theo (26) và (29) kéo theo (30); do đó một dãy phụ trợ $\langle X_n \rangle$ là điều kiện đủ nhưng không cần thiết để định nghĩa các martingale và các dãy công bằng.

Bất cứ khi nào $\langle Z_n \rangle$ là một martingale, chúng ta thu được một dãy công bằng $\langle Y_n \rangle$ bằng cách đặt $Y_0 = Z_0$ và $Y_n = Z_n - Z_{n-1}$ với $n > 0$, bởi vì đồng nhất thức $\text{E}(Y_{n+1} \mid Z_0, \dots, Z_n) = \text{E}(Z_{n+1} - Z_n \mid Z_0, \dots, Z_n) = Z_n - Z_n$ chỉ ra rằng $\langle Y_n \rangle$ là công bằng đối với $\langle Z_n \rangle$. Ngược lại, bất cứ khi nào $\langle Y_n \rangle$ là công bằng, ta thu được một martingale $\langle Z_n \rangle$ bằng cách đặt $Z_n = Y_0 + \cdots + Y_n$, bởi vì đồng nhất thức $\text{E}(Z_{n+1} \mid Y_0, \dots, Y_n) = \text{E}(Z_n + Y_{n+1} \mid Y_0, \dots, Y_n) = Z_n$ chỉ ra rằng $\langle Z_n \rangle$ là một martingale đối với $\langle Y_n \rangle$. Nói cách khác, tính công bằng và tính martingale về bản chất là tương đương nhau. Các biến $Y$ biểu diễn những “tinh chỉnh” không chệch làm thay đổi một biến $Z$ thành phần tử kế tiếp của nó.

Rất dễ để xây dựng các dãy công bằng. Ví dụ, mọi dãy gồm các biến ngẫu nhiên *độc lập* có kỳ vọng bằng $0$ đều là công bằng. Và nếu $\langle Y_n \rangle$ công bằng đối với $\langle X_n \rangle$, thì dãy $\langle Y'_n \rangle$ được định nghĩa bởi $Y'_n = f_n(X_0, \dots, X_{n-1})Y_n$ cũng vậy khi $f_n(X_0, \dots, X_{n-1})$ hầu như là *bất kỳ* hàm nào! (Ta chỉ cần giữ cho $f_n$ đủ nhỏ để $\text{E}\,Y'_n$ xác định tốt.) Nói riêng, ta có thể đặt $f_n(X_0, \dots, X_{n-1}) = 0$ với mọi $n$ lớn, qua đó làm cho $\langle Z_n \rangle$ rốt cuộc trở nên cố định.

Một dãy các hàm $N_n(x_0, \dots, x_{n-1})$ được gọi là một *quy tắc dừng* (stopping rule) nếu mỗi giá trị đều bằng $0$ hoặc $1$ và nếu $N_n(x_0, \dots, x_{n-1}) = 0$ kéo theo $N_{n+1}(x_0, \dots, x_n) = 0$. Ta có thể giả sử rằng $N_0 = 1$. Số bước trước khi dừng, đối với một dãy các biến ngẫu nhiên $\langle X_n \rangle$, khi đó là biến ngẫu nhiên

$$N = N_1(X_0) + N_2(X_0, X_1) + N_3(X_0, X_1, X_2) + \cdots. \tag{31}$$

(Xét theo trực giác, $N_n(x_0, \dots, x_{n-1})$ có nghĩa là $[\text{các giá trị } X_0 = x_0, \dots, X_{n-1} = x_{n-1} \text{ \emph{không} làm dừng quá trình}]$; do đó nó thực chất nói về việc “đi tiếp” nhiều hơn là “dừng lại”.) Bất kỳ martingale $Z_n = Y_0 + \cdots + Y_n$ nào đối với $\langle X_n \rangle$ cũng đều có thể được điều chỉnh để

<!-- [Vol. 4B | Book Page 8 | PDF Page 28] -->
<a id="page-8"></a>

dừng theo chiến lược này nếu ta đổi nó thành $Z'_n = Y'_0 + \cdots + Y'_n$, trong đó $Y'_n = N_n(X_0, \dots, X_{n-1})Y_n$. Những con bạc muốn “dừng cuộc chơi khi đang lời” đang sử dụng quy tắc dừng $N_{n+1}(X_0, \dots, X_n) = [Z'_n \le 0]$, khi $Z'_n$ là số dư hiện tại của họ.

Lưu ý rằng nếu quy tắc dừng luôn luôn dừng sau tối đa $m$ bước — nói cách khác, nếu hàm $N_m(x_0, \dots, x_{m-1})$ đồng nhất bằng không — thì ta có $Z'_m = Z'_N$, bởi vì $Z'_n$ không thay đổi sau khi quá trình đã dừng lại. Do đó $\text{E}\,Z'_N = \text{E}\,Z'_m = \text{E}\,Z'_0 = \text{E}\,Z_0$: *Không một quy tắc dừng nào có thể làm thay đổi kết cục kỳ vọng của một martingale khi số bước bị chặn.*

Một trò chơi may rủi thú vị có tên là Ace Now (Át Ngay Bây Giờ) minh họa cho nguyên lý dừng tùy ý này. Hãy lấy một bộ bài, xáo đều và đặt úp các lá bài xuống; sau đó lật ngửa từng lá bài một như sau: Ngay trước khi nhìn thấy lá bài thứ $n$, bạn phải nói “Dừng” (Stop) hoặc “Chia tiếp” (Deal), dựa trên những lá bài bạn đã quan sát được. (Nếu $n = 52$ bạn *bắt buộc* phải nói “Dừng”.) Sau khi bạn đã quyết định dừng, bạn thắng $\$12$ nếu lá bài tiếp theo là một quân Át; ngược lại bạn thua $\$1$. Đâu là chiến lược tốt nhất để chơi trò chơi này? Bạn có nên nán lại chờ cho đến khi có cơ hội khá tốt để ăn được $\$12$ không? Đâu là chiến lược tồi tệ nhất? Bài tập 82 có câu trả lời.

### Các bất đẳng thức đuôi từ martingale.

Bản chất của martingale là sự *bằng nhau* của các kỳ vọng. Tuy nhiên các martingale hóa ra lại đóng vai trò quan trọng trong việc phân tích thuật toán bởi vì chúng ta có thể sử dụng chúng để suy ra *các bất đẳng thức*, cụ thể là để chỉ ra rằng một số biến cố nhất định xảy ra với xác suất rất nhỏ.

Để bắt đầu nghiên cứu, chúng ta hãy đưa bất đẳng thức vào Phương trình (26): Một dãy $\langle Z_n \rangle$ được gọi là một *martingale dưới* (submartingale) nếu nó thỏa mãn

$$\text{E}(Z_{n+1} \mid Z_0, \dots, Z_n) \ge Z_n \qquad \text{với mọi } n \ge 0. \tag{32}$$

Tương tự, nó được gọi là một *martingale trên* (supermartingale) nếu dấu ‘$\ge$’ được đổi thành ‘$\le$’ ở phần bên trái của định nghĩa này. (Như vậy một martingale vừa là martingale dưới vừa là martingale trên.) Trong một martingale dưới ta có $\text{E}\,Z_0 \le \text{E}\,Z_1 \le \text{E}\,Z_2 \le \cdots$, bằng cách lấy kỳ vọng trong (32). Một martingale trên, tương tự như vậy, có các kỳ vọng ngày càng *nhỏ hơn* khi $n$ tăng lên. Một cách để ghi nhớ sự khác biệt giữa martingale dưới (submartingale) và martingale trên (supermartingale) là lưu ý rằng tên gọi của chúng ngược lại với những gì bạn có thể kỳ vọng.

Các martingale dưới có ý nghĩa quan trọng phần lớn là nhờ thực tế rằng chúng khá phổ biến. Quả thực, nếu $\langle Z_n \rangle$ là một martingale bất kỳ và nếu $f$ là một hàm lồi bất kỳ, thì $\langle f(Z_n) \rangle$ là một martingale dưới (xem bài tập 84). Ví dụ, các dãy $\langle |Z_n| \rangle$ và $\langle \max(Z_n, c) \rangle$ và $\langle Z_n^2 \rangle$ và $\langle e^{Z_n} \rangle$ đều là các martingale dưới bất cứ khi nào $\langle Z_n \rangle$ được biết là một martingale. Hơn nữa, nếu $Z_n$ luôn dương, thì $\langle Z_n^3 \rangle$ và $\langle 1/Z_n \rangle$ và $\langle \ln(1/Z_n) \rangle$ và $\langle Z_n \ln Z_n \rangle$, v.v., đều là các martingale dưới.

Nếu ta sửa đổi một martingale dưới bằng cách áp dụng một quy tắc dừng, rất dễ thấy rằng ta sẽ nhận được một martingale dưới khác. Hơn nữa, nếu quy tắc dừng đó được đảm bảo sẽ kết thúc trong phạm vi $m$ bước, ta sẽ có $\text{E}\,Z_m \ge \text{E}\,Z_N = \text{E}\,Z'_N = \text{E}\,Z'_m$. Do đó *không một quy tắc dừng nào có thể làm tăng kết cục kỳ vọng của một martingale dưới, khi số bước bị chặn.*

Nhận xét tương đối đơn giản đó kéo theo nhiều hệ quả quan trọng. Ví dụ, bài tập 86 sử dụng nó để đưa ra một phép chứng minh đơn giản cho thứ được gọi là “bất đẳng thức cực đại” (maximal

<!-- [Vol. 4B | Book Page 9 | PDF Page 29] -->
<a id="page-9"></a>

inequality): *Nếu $\langle Z_n \rangle$ là một martingale dưới không âm thì*

$$\Pr\big(\max(Z_0, Z_1, \dots, Z_n) \ge x\big) \le \text{E}\,Z_n / x, \qquad \text{với mọi } x > 0. \tag{33}$$

Các trường hợp đặc biệt của bất đẳng thức này nhiều vô kể. Chẳng hạn, các martingale $\langle Z_n \rangle$ thỏa mãn

$$\begin{aligned}
\Pr\big(\max(|Z_0|, |Z_1|, \dots, |Z_n|) \ge x\big) &\le \text{E}\,|Z_n| / x, &\qquad &\text{với mọi } x > 0; \tag{34} \\
\Pr\big(\max(Z_0^2, Z_1^2, \dots, Z_n^2) \ge x\big) &\le \text{E}\,Z_n^2 / x, &\qquad &\text{với mọi } x > 0. \tag{35}
\end{aligned}$$

Hệ thức (35) được biết đến với tên gọi *bất đẳng thức Kolmogorov*, bởi vì A. N. Kolmogorov đã chứng minh nó khi $Z_n = X_1 + \cdots + X_n$ là tổng của các biến ngẫu nhiên độc lập với $\text{E}\,X_k = 0$ và $\text{var}\,X_k = \sigma_k^2$ cho $1 \le k \le n$ [*Math. Annalen* **99** (1928), 309–311]. Trong trường hợp đó $\text{var}\,Z_n = \sigma_1^2 + \cdots + \sigma_n^2 = \sigma^2$, và bất đẳng thức có thể được viết thành

$$\Pr\big(|X_1| < t\sigma, \; |X_1 + X_2| < t\sigma, \; \dots, \; |X_1 + \cdots + X_n| < t\sigma\big) \ge 1 - 1/t^2. \tag{36}$$

Bất đẳng thức Chebyshev chỉ cho ta $\Pr\big(|X_1 + \cdots + X_n| < t\sigma\big) \ge 1 - 1/t^2$, vốn là một kết quả yếu hơn đáng kể.

Một bất đẳng thức quan trọng khác áp dụng trong trường hợp phổ biến khi chúng ta có những cận tốt cho các số hạng $Y_1, \dots, Y_n$ tham gia vào dạng biểu diễn chuẩn $Z_n = Y_0 + Y_1 + \cdots + Y_n$ của một martingale. Bất đẳng thức này được gọi là *bất đẳng thức Hoeffding–Azuma*, đặt theo tên các bài báo của W. Hoeffding [*J. Amer. Statistical Association* **58** (1963), 13–30] và K. Azuma [*Tôhoku Math. Journal* (2) **19** (1967), 357–367]. Nó được phát biểu như sau: *Nếu $\langle Y_n \rangle$ là một dãy công bằng bất kỳ với $a_n \le Y_n \le b_n$ khi $Y_0, Y_1, \dots, Y_{n-1}$ đã cho trước, thì*

$$\Pr(Y_1 + \cdots + Y_n \ge x) \le e^{-2x^2 / ((b_1 - a_1)^2 + \cdots + (b_n - a_n)^2)}. \tag{37}$$

Cùng cận đó cũng áp dụng cho $\Pr(Y_1 + \cdots + Y_n \le -x)$, bởi vì $-b_n \le -Y_n \le -a_n$; do đó

$$\Pr\big(|Y_1 + \cdots + Y_n| \ge x\big) \le 2e^{-2x^2 / ((b_1 - a_1)^2 + \cdots + (b_n - a_n)^2)}. \tag{38}$$

Bài tập 90 chia nhỏ phép chứng minh kết quả này thành các bước nhỏ. Trên thực tế, phép chứng minh thậm chí còn chỉ ra rằng $a_n$ và $b_n$ có thể là các hàm của $\{Y_0, \dots, Y_{n-1}\}$.

### Các ứng dụng.

Bất đẳng thức Hoeffding–Azuma rất hữu ích trong việc phân tích nhiều thuật toán bởi vì nó áp dụng được cho các “martingale Doob”, một lớp martingale rất tổng quát mà J. L. Doob đã làm nổi bật như Ví dụ 1 trong cuốn *Stochastic Processes* (1953), trang 92 của ông. (Trên thực tế, ông đã xem xét chúng từ nhiều năm trước đó, trong *Trans. Amer. Math. Soc.* **47** (1940), 486.) Các martingale Doob nảy sinh từ *bất kỳ* dãy biến ngẫu nhiên $\langle X_n \rangle$ nào, dù độc lập hay không, và từ bất kỳ biến ngẫu nhiên $Q$ nào *khác*: Ta chỉ việc định nghĩa

$$Z_n = \text{E}(Q \mid X_0, \dots, X_n). \tag{39}$$

Khi đó, như Doob đã chỉ ra, dãy thu được là một martingale (xem bài tập 91). Trong các ứng dụng của chúng ta, $Q$ là một khía cạnh của một thuật toán nào đó mà ta muốn nghiên cứu, và các biến $X_0, X_1, \dots$ phản ánh các đầu vào của thuật toán. Ví dụ, trong một thuật toán sử dụng các bit ngẫu nhiên, các biến $X$ chính là những bit đó.

Hãy xét một thuật toán băm (hashing algorithm) trong đó $t$ đối tượng được đặt vào $m$ danh sách ngẫu nhiên, nơi đối tượng thứ $n$ đi vào danh sách $X_n$; như vậy $1 \le X_n \le m$ với $1 \le n \le t$, và ta giả sử rằng mỗi khả năng trong số $m^t$ khả năng đều có xác suất xảy ra ngang nhau. Gọi $Q(x_1, \dots, x_t)$ là

<!-- [Vol. 4B | Book Page 10 | PDF Page 30] -->
<a id="page-10"></a>

số lượng danh sách vẫn còn trống sau khi các đối tượng đã được đặt vào các danh sách $x_1, \dots, x_t$, và gọi $Z_n = \text{E}(Q \mid X_1, \dots, X_n)$ là martingale Doob liên kết với nó. Khi đó $Z_0 = \text{E}\,Q$ là số lượng danh sách trống *trung bình*; và $Z_t = Q(X_1, \dots, X_t)$ là số lượng *thực tế*, trong bất kỳ lần chạy cụ thể nào của thuật toán.

Dãy công bằng nào tương ứng với martingale này? Nếu $1 \le n \le t$, biến ngẫu nhiên $Y_n = Z_n - Z_{n-1}$ là $f_n(X_1, \dots, X_n)$, trong đó $f_n(x_1, \dots, x_n)$ là trung bình cộng của

$$\begin{aligned}
\Delta(x_1, \dots, x_t) = \sum_{x=1}^m \Pr(X_n = x)\big(&Q(x_1, \dots, x_{n-1}, x_n, x_{n+1}, \dots, x_t) \\
&- Q(x_1, \dots, x_{n-1}, x, x_{n+1}, \dots, x_t)\big)
\end{aligned} \tag{40}$$

được lấy trên tất cả $m^{t-n}$ giá trị của $(x_{n+1}, \dots, x_t)$.

Trong ứng dụng của chúng ta, hàm $Q(x_1, \dots, x_t)$ có tính chất là

$$\big|Q(x_1, \dots, x_{n-1}, x', x_{n+1}, \dots, x_t) - Q(x_1, \dots, x_{n-1}, x, x_{n+1}, \dots, x_t)\big| \le 1 \tag{41}$$

với mọi $x$ và $x'$, bởi vì một sự thay đổi đối với bất kỳ một địa chỉ băm nào cũng luôn làm thay đổi số lượng danh sách trống đi một lượng là $1$, $0$, hoặc $-1$. Hệ quả là, đối với bất kỳ cách thiết lập cố định nào của các biến $(x_1, \dots, x_{n-1}, x_{n+1}, \dots, x_t)$, ta đều có

$$\max_{x_n} \Delta(x_1, \dots, x_t) \le \min_{x_n} \Delta(x_1, \dots, x_t) + 1. \tag{42}$$

Do đó, bất đẳng thức Hoeffding–Azuma (37) cho phép chúng ta kết luận rằng

$$\Pr(Z_t - Z_0 \ge x) = \Pr(Y_1 + \cdots + Y_t \ge x) \le e^{-2x^2/t}. \tag{43}$$

Hơn nữa, $Z_0$ trong ví dụ này bằng $m(m - 1)^t / m^t$, bởi vì có đúng $(m - 1)^t$ trong số $m^t$ dãy băm khả dĩ để lại một danh sách cụ thể bất kỳ ở trạng thái trống. Và biến ngẫu nhiên $Z_t$ là số lượng danh sách trống thực tế khi thuật toán được chạy. Vì thế ta có thể, chẳng hạn, đặt $x = \sqrt{t\ln f(t)}$ vào (43), qua đó chứng minh rằng

$$\Pr\Big(Z_t \ge (m - 1)^t / m^{t-1} + \sqrt{t\ln f(t)}\,\Big) \le 1 / f(t)^2. \tag{44}$$

Cùng cận trên đó cũng áp dụng cho $\Pr\big(Z_t \le (m - 1)^t / m^{t-1} - \sqrt{t\ln f(t)}\,\big)$.

Lưu ý rằng bất đẳng thức (41) đóng vai trò then chốt trong phép phân tích này. Do đó chiến lược mà chúng ta đã sử dụng để chứng minh (43) thường được gọi là “phương pháp hiệu bị chặn” (method of bounded differences). Tổng quát hơn, một hàm $Q(x_1, \dots, x_t)$ được gọi là thỏa mãn *điều kiện Lipschitz* theo tọa độ thứ $n$ nếu ta có

$$\big|Q(x_1, \dots, x_{n-1}, x, x_{n+1}, \dots, x_t) - Q(x_1, \dots, x_{n-1}, x', x_{n+1}, \dots, x_t)\big| \le c_n \tag{45}$$

với mọi $x$ và $x'$. (Thuật ngữ này mô phỏng một ràng buộc nổi tiếng nhưng chỉ hơi tương tự từng được Rudolf Lipschitz đưa vào giải tích hàm từ rất lâu trước đây [*Crelle* **63** (1964), 296–308].) Bất cứ khi nào điều kiện (45) thỏa mãn, đối với một hàm $Q$ gắn với một martingale Doob cho các biến ngẫu nhiên *độc lập* $X_1, \dots, X_t$, ta đều có thể chứng minh rằng $\Pr(Y_1 + \cdots + Y_t \ge x) \le \exp\big(-2x^2 / (c_1^2 + \cdots + c_t^2)\big)$.

Chúng ta hãy giải thêm một ví dụ nữa, của Colin McDiarmid [*London Math. Soc. Lecture Notes* **141** (1989), 148–188, §8(a)]: Một lần nữa ta lại xét các biến ngẫu nhiên nhận giá trị nguyên độc lập $X_1, \dots, X_t$ với $1 \le X_n \le m$ cho $1 \le n \le t$;

<!-- [Vol. 4B | Book Page 11 | PDF Page 31] -->
<a id="page-11"></a>

nhưng lần này ta cho phép mỗi $X_n$ có một phân phối xác suất khác nhau. Hơn nữa ta định nghĩa $Q(x_1, \dots, x_t)$ là *số lượng thùng tối thiểu* (minimum number of bins) mà các đồ vật có kích thước $x_1, \dots, x_t$ có thể được xếp vào, trong đó mỗi thùng có sức chứa $m$.

Bài toán xếp thùng (bin-packing problem) này nghe có vẻ khó hơn rất nhiều so với bài toán băm mà chúng ta vừa giải. Quả thực, tác vụ tính giá trị $Q(x_1, \dots, x_t)$ được biết đến rộng rãi là NP-đầy đủ [xem M. R. Garey và D. S. Johnson, *SICOMP* **4** (1975), 397–411]. Ấy vậy mà $Q$ lại hiển nhiên thỏa mãn điều kiện (45) với $c_n = 1$ cho $1 \le n \le t$. Do đó phương pháp hiệu bị chặn cho chúng ta biết rằng bất đẳng thức (43) vẫn đúng, bất chấp độ khó bề ngoài của bài toán này!

Sự khác biệt duy nhất giữa bài toán xếp thùng này và bài toán băm là ở chỗ chúng ta hoàn toàn mù tịt về giá trị của $Z_0$. Không một ai biết cách tính $\text{E}\,Q(X_1, \dots, X_t)$, ngoại trừ đối với những phân phối rất đặc biệt của các biến ngẫu nhiên. Tuy nhiên — và đây chính là phép màu của martingale — chúng ta thực sự biết rằng, bất kể giá trị đó là bao nhiêu đi chăng nữa, các con số thực tế $Z_t$ sẽ tập trung chặt chẽ xung quanh giá trị trung bình đó.

Nếu tất cả các biến $X$ đều có cùng phân phối, thì các giá trị $\beta_t = \text{E}\,Q(X_1, \dots, X_t)$ thỏa mãn $\beta_{t+t'} \le \beta_t + \beta_{t'}$, bởi vì ta luôn có thể xếp $t$ đồ vật và $t'$ đồ vật một cách riêng rẽ. Do đó, theo luật dưới cộng tính (subadditive law — xem đáp án bài tập 2.5–39), $\beta_t / t$ tiến tới một giới hạn $\beta$ khi $t \to \infty$. Tuy nhiên, các phép thử ngẫu nhiên vẫn sẽ không mang lại cho chúng ta những cận đủ tốt cho giới hạn đó, bởi vì ta không có cách nào hiệu quả để tính hàm $Q$.

> *Giá như anh có thể tận hưởng Martingale vì vẻ đẹp và sự bình yên của nó*
> *mà không bị xiềng xích vào nó bởi sợi dây trách nhiệm và tội lỗi này!*
> — P. D. JAMES, *Cover Her Face* (1962)

### Các mệnh đề hầu như chắc chắn, hoặc thậm chí hoàn toàn chắc chắn.

Các xác suất phụ thuộc vào một số nguyên $n$ thường có tính chất là chúng tiến tới $0$ hoặc $1$ khi $n \to \infty$, và những thuật ngữ chuyên biệt giúp đơn giản hóa việc thảo luận các hiện tượng như vậy. Chẳng hạn, nếu $A_n$ là một biến cố mà $\lim_{n \to \infty} \Pr(A_n) = 1$, sẽ rất thuận tiện khi diễn đạt sự kiện này bằng lời bằng cách nói rằng, “$A_n$ xảy ra hầu như chắc chắn (almost surely), khi $n$ lớn.” (Quả thực, chúng ta thường chẳng bận tâm nêu rõ rằng $n$ lớn, nếu ta đã hiểu sẵn rằng $n$ đang tiến ra vô cùng trong ngữ cảnh của cuộc thảo luận hiện tại.)

Ví dụ, nếu ta tung một đồng xu cân bằng $n$ lần, ta sẽ thấy rằng đồng xu hầu như chắc chắn xuất hiện mặt ngửa nhiều hơn $.49n$ lần, nhưng ít hơn $.51n$ lần.

Hơn nữa, đôi khi chúng ta sẽ muốn diễn đạt khái niệm này một cách ngắn gọn trong các công thức, bằng cách chỉ viết ‘a.s.’ thay vì đánh vần đầy đủ các từ “almost surely” (hầu như chắc chắn). Chẳng hạn, phát biểu vừa nêu về $n$ lần tung đồng xu có thể được công thức hóa thành

$$.49n < X_1 + \cdots + X_n < .51n \quad \text{a.s.}, \tag{46}$$

nếu $X_1, \dots, X_n$ là các biến ngẫu nhiên nhị phân độc lập, mỗi biến có $\text{E}\,X_j = 1/2$. Nhìn chung, một phát biểu chẳng hạn như “$A_n$ a.s.” có nghĩa là $\lim_{n \to \infty} \Pr(A_n) = 1$; hoặc, một cách tương đương, là $\lim_{n \to \infty} \Pr(\overline{A}_n) = 0$. Nó hầu như chắc chắn secara tiệm cận.

Nếu $A_n$ và $B_n$ đều là a.s., thì biến cố kết hợp $C_n = A_n \cap B_n$ cũng là a.s., bất kể các biến cố đó có độc lập với nhau hay không. Lý do là vì $\Pr(\overline{C}_n) = \Pr(\overline{A}_n \cup \overline{B}_n) \le \Pr(\overline{A}_n) + \Pr(\overline{B}_n)$, vốn tiến tới $0$ khi $n \to \infty$.

Do đó, để chứng minh (46) ta chỉ cần chỉ ra rằng $X_1 + \cdots + X_n > .49n$ a.s. và $X_1 + \cdots + X_n < .51n$ a.s., hay nói cách khác là $\Pr(X_1 + \cdots + X_n \le .49n)$

<!-- [Vol. 4B | Book Page 12 | PDF Page 32] -->
<a id="page-12"></a>

và $\Pr(X_1 + \cdots + X_n \ge .51n)$ đều tiến tới $0$. Hai xác suất đó thực chất bằng nhau, do tính đối xứng giữa mặt ngửa và mặt sấp; vì vậy ta chỉ cần chỉ ra rằng $p_n = \Pr(X_1 + \cdots + X_n \le .49n)$ tiến tới $0$. Và việc đó dễ như trở bàn tay, bởi vì ta biết từ bài tập 1.2.10–21 rằng $p_n \le e^{-.0001n}$.

Trên thực tế, chúng ta đã chứng minh được nhiều hơn thế: Ta đã chỉ ra rằng $p_n$ là *nhỏ siêu đa thức* (superpolynomially small), cụ thể là

$$p_n = O(n^{-K}) \qquad \text{với mọi số cố định } K. \tag{47}$$

Khi xác suất của một biến cố $\overline{A}_n$ là nhỏ siêu đa thức, ta nói rằng $A_n$ thỏa mãn “hoàn toàn chắc chắn” (quite surely), và viết tắt cụm từ đó bằng ‘q.s.’. Nói cách khác, chúng ta đã chứng minh được

$$.49n < X_1 + \cdots + X_n < .51n \quad \text{q.s.} \tag{48}$$

Chúng ta đã thấy rằng sự kết hợp của hai biến cố a.s. bất kỳ là a.s.; do đó sự kết hợp của một số hữu hạn bất kỳ các biến cố a.s. cũng là a.s. Điều đó thật tuyệt, nhưng các biến cố q.s. thậm chí còn tuyệt hơn: *Sự kết hợp của một số lượng đa thức bất kỳ các biến cố q.s. cũng là q.s.* Ví dụ, nếu $n^4$ người khác nhau mỗi người tung $n$ đồng xu, thì hoàn toàn chắc chắn (q.s.) rằng *tất cả từng người một trong số họ*, không trừ một ai, sẽ nhận được số mặt ngửa nằm trong khoảng từ $.49n$ đến $.51n$!

(Khi đưa ra những phát biểu tiệm cận như vậy, chúng ta phớt lờ một sự thật bất tiện rằng cận của chúng ta đối với khả năng thất bại của khẳng định đó, $2n^4 e^{-.0001n}$ trong trường hợp này, chỉ trở nên không đáng kể khi $n$ lớn hơn khoảng $700{,}000$ hoặc cỡ đó.)

### BÀI TẬP

**1.** [*M21*] (*Xúc xắc phi bắc cầu.*) Giả sử ba viên xúc xắc thiên lệch với các mặt tương ứng

![Ba viên xúc xắc thiên lệch A, B, C](../../assets/vol4b/mpr_ex1_dice.png)

được gieo độc lập ngẫu nhiên.

- **a)** Chứng minh rằng $\Pr(A > B) = \Pr(B > C) = \Pr(C > A) = 5/9$.
- **b)** Tìm các viên xúc xắc sao cho $\Pr(A > B)$, $\Pr(B > C)$, $\Pr(C > A)$ đều *lớn hơn* $5/9$.
- **c)** Nếu các viên xúc xắc Fibonacci có $F_m$ mặt thay vì chỉ sáu mặt, hãy chứng minh rằng ta có thể có

$$\Pr(A > B) = \Pr(B > C) = F_{m-1}/F_m \quad \text{và} \quad \Pr(C > A) = F_{m-1}/F_m \pm 1/F_m^2.$$

**2.** [*M32*] Chứng minh rằng bài tập trước là *tối ưu* secara tiệm cận, theo nghĩa là $\min\big(\Pr(A > B), \Pr(B > C), \Pr(C > A)\big) < 1/\phi$, bất kể số lượng mặt là bao nhiêu.

**3.** [*22*] (*Xúc xắc Hồ Wobegon.*) Tiếp tục các bài tập trước, hãy tìm ba viên xúc xắc sao cho $\Pr\big(A > \frac{1}{3}(A + B + C)\big) \ge \Pr\big(B > \frac{1}{3}(A + B + C)\big) \ge \Pr\big(C > \frac{1}{3}(A + B + C)\big) \ge 16/27$. Mỗi mặt của mỗi viên xúc xắc phải là $\boxed{\cdot}$ hoặc $\boxed{\cdot\,\cdot}$ hoặc $\boxed{\cdot\cdot\cdot}$ hoặc $\boxed{:\,:}$ hoặc $\boxed{:\!\cdot\!:}$ hoặc $\boxed{:::}$.

**4.** [*22*] (*Bingo phi bắc cầu.*) Mỗi người chơi trong trò chơi NanoBingo có một tấm thẻ chứa bốn số thuộc tập hợp $S = \{1, 2, 3, 4, 5, 6\}$, được xếp thành hai hàng. Một phát thanh viên đọc to các phần tử của $S$, theo thứ tự ngẫu nhiên; người chơi đầu tiên mà thẻ của họ có một hàng ngang gồm cả hai số đều đã được gọi sẽ hô vang “Bingo!” và giành chiến thắng. (Hoặc chiến thắng được

<!-- [Vol. 4B | Book Page 13 | PDF Page 33] -->
<a id="page-13"></a>

chia sẻ khi có nhiều người cùng Bingo.) Ví dụ, hãy xét bốn tấm thẻ

![Bốn tấm thẻ NanoBingo A, B, C, D](../../assets/vol4b/mpr_ex4_bingo.png)

Nếu phát thanh viên gọi “$6, 2, 5, 1$” khi $A$ đấu với $B$, thì $A$ thắng; nhưng dãy số “$1, 3, 2$” sẽ dẫn đến kết quả hòa. Người ta có thể chỉ ra rằng $\Pr(A \text{ thắng } B) = \frac{336}{720}$, $\Pr(B \text{ thắng } A) = \frac{312}{720}$, và $\Pr(A \text{ và } B \text{ hòa}) = \frac{72}{720}$. Hãy xác định xác suất của tất cả các kết cục khả dĩ khi có (a) hai (b) ba (c) bốn người chơi khác nhau sử dụng những tấm thẻ đó.

► **5.** [*HM22*] (T. M. Cover, 1989.) Quan niệm thông thường khẳng định rằng những trận đấu dài hơn sẽ có lợi cho người chơi mạnh hơn, bởi vì chúng cung cấp nhiều bằng chứng hơn về kỹ năng tương đối giữa hai bên.

Tuy nhiên, hãy xét một trò chơi gồm $n$ hiệp trong đó Alice ghi được $A_1 + \cdots + A_n$ điểm còn Bob ghi được $B_1 + \cdots + B_n$ điểm. Ở đây mỗi biến trong $A_1, \dots, A_n$ là các biến ngẫu nhiên độc lập có cùng phân phối, đều đại diện cho thực lực của Alice; tương tự, mỗi biến trong $B_1, \dots, B_n$ đại diện độc lập cho thực lực của Bob (và độc lập với các biến $A$). Giả sử Alice thắng với xác suất $P_n$.

- **a)** Chứng minh rằng hoàn toàn có thể xảy ra trường hợp $P_1 = .99$ nhưng $P_{1000} < .0001$.
- **b)** Đặt $m_k = 2^{k^3}$, $n_k = 2^{k^2 + k}$, và $q_k = 2^{-k^2}/D$, trong đó $D = 2^{-0} + 2^{-1} + 2^{-4} + 2^{-9} + \cdots \approx 1.56447$. Giả sử biến ngẫu nhiên $A$ nhận các giá trị $(m_0, m_2, m_4, \dots)$ với các xác suất $(q_0, q_2, q_4, \dots)$; ngược lại $A = 0$. Một cách độc lập, biến ngẫu nhiên $B$ nhận các giá trị $(m_1, m_3, m_5, \dots)$ với các xác suất $(q_1, q_3, q_5, \dots)$; ngược lại $B = 0$. Hãy tính $\Pr(A > B)$, $\Pr(A < B)$, và $\Pr(A = B)$?
- **c)** Với các phân phối trong câu (b), hãy chứng minh rằng $P_{n_k} \to [k \text{ chẵn}]$ khi $k \to \infty$.

► **6.** [*M22*] Xét các vectơ Boole (hoặc nhị phân) ngẫu nhiên $X_1 \dots X_n$, trong đó $n \ge 2$, với phân phối sau đây: Vectơ $x_1 \dots x_n$ xuất hiện với xác suất $1/(n - 1)^2$ nếu $x_1 + \cdots + x_n = 2$, với xác suất $(n - 2)/(2n - 2)$ nếu $x_1 + \cdots + x_n = 0$, và với xác suất $0$ trong các trường hợp còn lại. Chứng minh rằng các thành phần là độc lập từng đôi (tức là, $X_i$ độc lập với $X_j$ khi $i \ne j$); nhưng chúng không độc lập từng bộ $k$ với $k > 2$.

Đồng thời hãy tìm một phân phối đồng thời, chỉ phụ thuộc vào $\nu x = x_1 + \cdots + x_n$, sao cho nó độc lập từng bộ $k$ với $k = 2$ và $k = 3$ nhưng không độc lập với $k = 4$.

**7.** [*M30*] (Ernst Schulte-Geers, 2012.) Tổng quát hóa bài tập 6, hãy xây dựng một phân phối dựa trên $\nu x$ có tính độc lập từng bộ $k$ nhưng không độc lập từng bộ $(k + 1)$, cho trước $k \ge 1$.

► **8.** [*M20*] Giả sử vectơ Boole $x_1 \dots x_n$ xuất hiện với xác suất $(2 + (-1)^{\nu x}) / 2^{n+1}$, trong đó $\nu x = x_1 + \cdots + x_n$. Phân phối này độc lập từng bộ $k$ với những giá trị $k$ nào?

**9.** [*M20*] Tìm một phân phối của các vectơ Boole $x_1 \dots x_n$ sao cho hai thành phần bất kỳ đều phụ thuộc nhau; thế nhưng nếu ta biết giá trị của một $x_j$ bất kỳ, thì các thành phần còn lại lại độc lập từng bộ $(n - 1)$. *Gợi ý:* Câu trả lời đơn giản đến mức bạn có thể cảm thấy như mình vừa bị chơi xỏ.

► **10.** [*M21*] Giả sử $Y_1, \dots, Y_m$ là các phần tử độc lập và có phân phối đều trên $\{0, 1, \dots, p - 1\}$, trong đó $p$ là số nguyên tố. Đồng thời đặt $X_j = (j^m + Y_1 j^{m-1} + \cdots + Y_m) \bmod p$, với $1 \le j \le n$. Các biến $X$ độc lập từng bộ $k$ với giá trị $k$ nào?

**11.** [*M20*] Nếu $X_1, \dots, X_{2n}$ là các biến ngẫu nhiên độc lập có cùng phân phối rời rạc, và nếu $\alpha$ là một số thực bất kỳ nào đó, hãy chứng minh rằng

$$\Pr\left(\left|\frac{X_1 + \cdots + X_{2n}}{2n} - \alpha\right| \le \left|\frac{X_1 + \cdots + X_n}{n} - \alpha\right|\right) > \frac{1}{2}.$$

**12.** [*21*] Những phát biểu nào trong bốn phát biểu sau đây tương đương với phát biểu $\Pr(A \mid B) > \Pr(A)$? (i) $\Pr(B \mid A) > \Pr(B)$; (ii) $\Pr(A \mid B) > \Pr(A \mid \overline{B})$; (iii) $\Pr(B \mid A) > \Pr(B \mid \overline{A})$; (iv) $\Pr(\overline{A} \mid \overline{B}) > \Pr(\overline{A} \mid B)$.

**13.** [*15*] Đúng hay sai: $\Pr(A \mid C) > \Pr(A)$ nếu $\Pr(A \mid B) > \Pr(A)$ và $\Pr(B \mid C) > \Pr(B)$.

<!-- [Vol. 4B | Book Page 14 | PDF Page 34] -->
<a id="page-14"></a>

**14.** [*10*] (Thomas Bayes, 1763.) Chứng minh “quy tắc dây chuyền” (chain rule) cho xác suất có điều kiện:

$$\Pr(A_1 \cap \cdots \cap A_n) = \Pr(A_1)\Pr(A_2 \mid A_1)\dots\Pr(A_n \mid A_1 \cap \cdots \cap A_{n-1}).$$

**15.** [*12*] Đúng hay sai: $\Pr(A \mid B \cap C)\Pr(B \mid C) = \Pr(A \cap B \mid C)$.

**16.** [*M15*] Trong những hoàn cảnh nào thì $\Pr(A \mid B) = \Pr(A \cup C \mid B)$?

► **17.** [*15*] Tính xác suất có điều kiện $\Pr(T \text{ là một quân Át} \mid B = \text{Q}\spadesuit)$ trong ví dụ về bộ bài tây ở phần văn bản chính, trong đó $T$ và $B$ biểu thị lá bài trên cùng và lá bài dưới cùng.

**18.** [*20*] Gọi $M$ và $m$ là giá trị lớn nhất và giá trị nhỏ nhất của biến ngẫu nhiên $X$. Chứng minh rằng $\text{var}\,X \le (M - \text{E}\,X)(\text{E}\,X - m)$.

► **19.** [*HM28*] Giả sử $X$ là một số nguyên không âm ngẫu nhiên, với $\Pr(X = x) = 1/2^{x+1}$, và giả sử rằng $X = (\dots X_2 X_1 X_0)_2$ và $X + 1 = (\dots Y_2 Y_1 Y_0)_2$ trong ký hiệu nhị phân.

- **a)** $\text{E}\,X_n$ bằng bao nhiêu? *Gợi ý:* Hãy biểu diễn số này trong hệ đếm nhị phân.
- **b)** Chứng minh rằng các biến ngẫu nhiên $\{X_0, X_1, \dots, X_{n-1}\}$ là độc lập.
- **c)** Tìm kỳ vọng và phương sai của $S = X_0 + X_1 + X_2 + \cdots$.
- **d)** Tìm kỳ vọng và phương sai của $R = X_0 \oplus X_1 \oplus X_2 \oplus \cdots$.
- **e)** Đặt $\pi = (11.p_0 p_1 p_2 \dots)_2$. Xác suất để $X_n = p_n$ với mọi $n \ge 0$ là bao nhiêu?
- **f)** $\text{E}\,Y_n$ bằng bao nhiêu? Chứng minh rằng $Y_0$ và $Y_1$ *không* độc lập.
- **g)** Tìm kỳ vọng và phương sai của $T = Y_0 + Y_1 + Y_2 + \cdots$.

**20.** [*M18*] Giả sử $X_1, \dots, X_k$ là các biến ngẫu nhiên nhị phân mà ta biết rằng $\text{E}\big(\prod_{j \in J} X_j\big) = \prod_{j \in J} \text{E}\,X_j$ với mọi $J \subseteq \{1, \dots, k\}$. Chứng minh rằng các biến $X$ là độc lập.

**21.** [*M20*] Tìm một ví dụ nhỏ nhất có thể về hai biến ngẫu nhiên $X$ và $Y$ thỏa mãn $\text{covar}(X, Y) = 0$, tức là $\text{E}\,XY = (\text{E}\,X)(\text{E}\,Y)$, mặc dù chúng không độc lập với nhau.

► **22.** [*M20*] Sử dụng Phương trình (8) để chứng minh “bất đẳng thức hợp” (union inequality)

$$\Pr(A_1 \cup \cdots \cup A_n) \le \Pr(A_1) + \cdots + \Pr(A_n).$$

► **23.** [*M21*] Nếu mỗi $X_k$ là một biến ngẫu nhiên nhị phân độc lập với $\text{E}\,X_k = p$, thì *phân phối nhị thức tích lũy* (cumulative binomial distribution) $B_{m,n}(p)$ là xác suất để $X_1 + \cdots + X_n \le m$. Do đó dễ thấy rằng $B_{m,n}(p) = \sum_{k=0}^m \binom{n}{k} p^k (1 - p)^{n-k}$.

Hãy chứng minh rằng $B_{m,n}(p)$ *cũng* bằng $\sum_{k=0}^m \binom{n-m-1+k}{k} p^k (1 - p)^{n-m}$, với $0 \le m \le n$. *Gợi ý:* Xét các biến ngẫu nhiên $J_1, J_2, \dots$, và $T$ được định nghĩa bởi quy tắc: $X_j = 0$ khi và chỉ khi $j$ nhận một trong $T$ giá trị $\{J_1, J_2, \dots, J_T\}$, trong đó $1 \le J_1 < J_2 < \cdots < J_T \le n$. $\Pr(T \ge r \text{ và } J_r = s)$ bằng bao nhiêu?

► **24.** [*HM28*] Phân phối nhị thức tích lũy còn có nhiều tính chất khác nữa.

- **a)** Chứng minh rằng $B_{m,n}(p) = (n - m)\binom{n}{m} \int_p^1 x^m (1 - x)^{n-1-m} dx$, với $0 \le m < n$.
- **b)** Sử dụng công thức đó để chứng minh rằng $B_{m,n}(m/n) > \frac{1}{2}$, với $0 \le m < n/2$. *Gợi ý:* Chứng minh rằng $\int_0^{m/n} x^m (1 - x)^{n-1-m} dx < \int_{m/n}^1 x^m (1 - x)^{n-1-m} dx$.
- **c)** Chứng minh thêm rằng $B_{m,n}(m/n) > \frac{1}{2}$ khi $n/2 \le m \le n$. [Như vậy $m$ là giá trị *trung vị* (median) của $X_1 + \cdots + X_n$, khi $p = m/n$ và $m$ là một số nguyên.]

**25.** [*M25*] Giả sử $X_1, X_2, \dots$ là các biến nhị phân ngẫu nhiên độc lập, với các kỳ vọng $\text{E}\,X_k = p_k$. Gọi $\left(\!\binom{n}{k}\!\right)$ là xác suất để $X_1 + \cdots + X_n = k$; như vậy $\left(\!\binom{n}{k}\!\right) = p_n \left(\!\binom{n-1}{k-1}\!\right) + q_n \left(\!\binom{n-1}{k}\!\right) = [z^k](q_1 + p_1 z)\dots(q_n + p_n z)$, trong đó $q_k = 1 - p_k$.

- **a)** Chứng minh rằng $\left(\!\binom{n}{k}\!\right) \ge \left(\!\binom{n}{k+1}\!\right)$, nếu $p_j \le (k + 1)/(n + 1)$ với $1 \le j \le n$.
- **b)** Hơn nữa $\left(\!\binom{n}{k}\!\right) \le \binom{n}{k} p^k q^{n-k}$, nếu $p_j \le p \le k/n$ với $1 \le j \le n$.

**26.** [*M27*] Tiếp tục bài tập 25, hãy chứng minh rằng $\left(\!\binom{n}{k}\!\right)^2 \ge \left(\!\binom{n}{k-1}\!\right) \left(\!\binom{n}{k+1}\!\right) \big(1 + \frac{1}{k}\big)\big(1 + \frac{1}{n-k}\big)$ với $0 < k < n$. *Gợi ý:* Hãy xét $r_{n,k} = \left(\!\binom{n}{k}\!\right) / \binom{n}{k}$.

<!-- [Vol. 4B | Book Page 15 | PDF Page 35] -->
<a id="page-15"></a>

**27.** [*M22*] Tìm một biểu thức cho phân phối nhị thức tích lũy suy rộng $\sum_{k=0}^m \left(\!\binom{n}{k}\!\right)$ tương tự như công thức thay thế trong bài tập 23.

**28.** [*HM28*] (W. Hoeffding, 1956.) Đặt $X = X_1 + \cdots + X_n$ và $p_1 + \cdots + p_n = np$ trong bài tập 25, và giả sử rằng $\text{E}\,g(X) = \sum_{k=0}^n g(k) \left(\!\binom{n}{k}\!\right)$ đối với một hàm $g$ nào đó.

- **a)** Chứng minh rằng $\text{E}\,g(X) \le \sum_{k=0}^n g(k) \binom{n}{k} p^k (1 - p)^{n-k}$ nếu $g$ lồi trên $[0 \mathinner{..} n]$.
- **b)** Nếu $g$ không lồi, hãy chứng minh rằng giá trị lớn nhất của $\text{E}\,g(X)$, trên mọi cách chọn $\{p_1, \dots, p_n\}$ với $p_1 + \cdots + p_n = np$, luôn có thể đạt được bởi một tập hợp các xác suất mà trong đó có tối đa ba giá trị phân biệt $\{0, a, 1\}$ xuất hiện trong số các $p_j$.
- **c)** Hơn nữa $\sum_{k=0}^m \left(\!\binom{n}{k}\!\right) \le B_{m,n}(p)$, bất cứ khi nào $p_1 + \cdots + p_n = np \ge m + 1$.

**29.** [*HM29*] (S. M. Samuels, 1965.) Tiếp tục bài tập 28, hãy chứng minh rằng ta có $B_{m,n}(p) \ge \big((1 - p)(m + 1) / ((1 - p)m + 1)\big)^{n-m}$ bất cứ khi nào $np \le m + 1$.

**30.** [*HM34*] Giả sử $X_1, \dots, X_n$ là các biến ngẫu nhiên độc lập nhận giá trị là các số nguyên không âm, trong đó $\text{E}\,X_k = 1$ với mọi $k$, và đặt $p = \Pr(X_1 + \cdots + X_n \le n)$.

- **a)** $p$ bằng bao nhiêu, nếu mỗi $X_k$ chỉ nhận các giá trị $0$ và $n + 1$?
- **b)** Chứng minh rằng, trong bất kỳ tập hợp các phân phối nào làm cực tiểu hóa $p$, mỗi $X_k$ chỉ nhận đúng hai giá trị nguyên là $0$ và $m_k$, trong đó $1 \le m_k \le n + 1$.
- **c)** Hơn nữa ta có $p > 1/e$, nếu mỗi $X_k$ có cùng phân phối hai giá trị đó.

► **31.** [*M20*] Giả sử rằng $A_1, \dots, A_n$ là các biến cố ngẫu nhiên sao cho, đối với mọi tập con $I \subseteq \{1, \dots, n\}$, xác suất $\Pr\big(\bigcap_{i \in I} A_i\big)$ để tất cả các $A_i$ với $i \in I$ xảy ra đồng thời là $\pi_I$; ở đây $\pi_I$ là một số thỏa mãn $0 \le \pi_I \le 1$, và $\pi_\emptyset = 1$. Chứng minh rằng xác suất của một tổ hợp bất kỳ của các biến cố, $\Pr\big(f([A_1], \dots, [A_n])\big)$ đối với một hàm Boole $f$ bất kỳ, có thể được tìm thấy bằng cách khai triển đa thức độ tin cậy đa tuyến tính $f([A_1], \dots, [A_n])$ của $f$ và thay thế mỗi số hạng $\prod_{i \in I} [A_i]$ bằng $\pi_I$. Ví dụ, đa thức độ tin cậy của $x_1 \oplus x_2 \oplus x_3$ là $x_1 + x_2 + x_3 - 2x_1 x_2 - 2x_1 x_3 - 2x_2 x_3 + 4x_1 x_2 x_3$; do đó $\Pr([A_1] \oplus [A_2] \oplus [A_3]) = \pi_1 + \pi_2 + \pi_3 - 2\pi_{12} - 2\pi_{13} - 2\pi_{23} + 4\pi_{123}$. (Ở đây ‘$\pi_{12}$’ là viết tắt của $\pi_{\{1,2\}}$, v.v.)

**32.** [*M21*] Không phải mọi tập hợp các số $\pi_I$ trong bài tập trước đều có thể phát sinh từ một phân phối xác suất thực sự. Ví dụ, nếu $I \subseteq J$ ta buộc phải có $\pi_I \ge \pi_J$. Đâu là điều kiện cần và đủ để $2^n$ giá trị của $\pi_I$ là hợp lệ?

**33.** [*M20*] Giả sử $X$ và $Y$ là các biến ngẫu nhiên nhị phân có phân phối đồng thời được định nghĩa bởi hàm sinh xác suất $G(w, z) = \text{E}(w^X z^Y) = pw + qz + rwz$, trong đó $p, q, r > 0$ và $p + q + r = 1$. Hãy sử dụng các định nghĩa trong văn bản để tính hàm sinh xác suất $\text{E}(z^{\text{E}(X \mid Y)})$ cho kỳ vọng có điều kiện $\text{E}(X \mid Y)$.

**34.** [*M17*] Hãy viết ra một phép chứng minh đại số cho (12), sử dụng các định nghĩa (7) và (13).

► **35.** [*M22*] Đúng hay sai: (a) $\text{E}(\text{E}(X \mid Y) \mid Y) = \text{E}(X \mid Y)$; (b) $\text{E}(\text{E}(X \mid Y) \mid Z) = \text{E}(X \mid Z)$.

**36.** [*M21*] Rút gọn các công thức (a) $\text{E}(f(X) \mid X)$; (b) $\text{E}\big(f(Y)\,\text{E}(g(X) \mid Y)\big)$.

► **37.** [*M20*] Giả sử $X_1 \dots X_n$ là một hoán vị ngẫu nhiên của $\{1, \dots, n\}$, với mỗi hoán vị xuất hiện cùng xác suất $1/n!$. $\text{E}(X_k \mid X_1, \dots, X_{k-1})$ bằng bao nhiêu?

**38.** [*M26*] Giả sử $X_1 \dots X_n$ là một xâu tăng trưởng hạn chế (restricted growth string) ngẫu nhiên có độ dài $n$, mỗi xâu có xác suất $1/\varpi_n$ (xem Mục 7.2.1.5). $\text{E}(X_k \mid X_1, \dots, X_{k-1})$ bằng bao nhiêu?

► **39.** [*HM21*] Một con gà mái đẻ $N$ quả trứng, trong đó $\Pr(N = n) = e^{-\mu} \mu^n / n!$ tuân theo phân phối Poisson. Mỗi quả trứng nở thành con với xác suất $p$, độc lập với tất cả các quả trứng khác. Gọi $K$ là số lượng gà con nở ra. Hãy biểu diễn (a) $\text{E}(K \mid N)$, (b) $\text{E}\,K$, và (c) $\text{E}(N \mid K)$ theo $N$, $K$, $\mu$, và $p$.

**40.** [*M16*] Giả sử $X$ là một biến ngẫu nhiên với $X \le M$, và gọi $m$ là một giá trị bất kỳ với $m < M$. Chứng minh rằng $\Pr(X > m) \ge (\text{E}\,X - m)/(M - m)$.

<!-- [Vol. 4B | Book Page 16 | PDF Page 36] -->
<a id="page-16"></a>

**41.** [*HM21*] Những hàm nào sau đây là hàm lồi trên tập hợp tất cả các số thực $x$? (a) $|x|^a$, trong đó $a$ là một hằng số; (b) $\sum_{k \ge n} x^k / k!$, trong đó $n \ge 0$ là một số nguyên; (c) $e^{e^{|x|}}$; (d) $f(x)[x \in I] + \infty[x \notin I]$, trong đó $f$ lồi trên khoảng $I$.

**42.** [*HM21*] Chứng minh bất đẳng thức Jensen (20).

► **43.** [*M18*] Sử dụng (12) và (20) để làm mạnh hơn (20): *Nếu $f$ lồi trên $I$ và nếu biến ngẫu nhiên $X$ nhận các giá trị trong $I$, thì $f(\text{E}\,X) \le \text{E}\big(f(\text{E}(X \mid Y))\big) \le \text{E}\,f(X)$.*

► **44.** [*M25*] Nếu $f$ lồi trên đường thẳng thực và nếu $\text{E}\,X = 0$, hãy chứng minh rằng $\text{E}\,f(aX) \le \text{E}\,f(bX)$ bất cứ khi nào $0 \le a \le b$.

**45.** [*M18*] Suy ra nguyên lý mômen thứ nhất (21) từ bất đẳng thức Markov (15).

**46.** [*M15*] Giải thích tại sao $\text{E}(X^2 \mid X > 0) \ge \big(\text{E}(X \mid X > 0)\big)^2$ trong (23).

**47.** [*M15*] Nếu $X$ là ngẫu nhiên và $Y = \max(0, X)$, hãy chứng minh rằng $\text{E}\,Y \ge \text{E}\,X$ và $\text{E}\,Y^2 \le \text{E}\,X^2$.

► **48.** [*M20*] Giả sử $X_1, \dots, X_n$ là các biến ngẫu nhiên độc lập với $\text{E}\,X_k = 0$ và $\text{E}\,X_k^2 = \sigma_k^2$ cho $1 \le k \le n$. Bất đẳng thức Chebyshev cho ta biết rằng $\Pr(|X_1 + \cdots + X_n| \ge a) \le (\sigma_1^2 + \cdots + \sigma_n^2)/a^2$; hãy chỉ ra rằng nguyên lý mômen thứ hai mang lại một ước lượng một phía tốt hơn đôi chút, $\Pr(X_1 + \cdots + X_n \ge a) \le (\sigma_1^2 + \cdots + \sigma_n^2) / (a^2 + \sigma_1^2 + \cdots + \sigma_n^2)$, nếu $a \ge 0$.

**49.** [*M20*] Nếu $X$ là ngẫu nhiên và $\ge 0$, hãy chứng minh rằng $\Pr(X = 0) \le (\text{E}\,X^2)/(\text{E}\,X)^2 - 1$.

► **50.** [*M27*] Giả sử $X = X_1 + \cdots + X_m$ là tổng của các biến ngẫu nhiên nhị phân, với $\text{E}\,X_j = p_j$. Giả sử $J$ độc lập với các biến $X$, và có phân phối đều trên $\{1, \dots, m\}$.

- **a)** Chứng minh rằng $\Pr(X > 0) = \sum_{j=1}^m \text{E}(X_j / X \mid X_j > 0) \cdot \Pr(X_j > 0)$.
- **b)** Từ đó suy ra (24) đúng. *Gợi ý:* Sử dụng bất đẳng thức Jensen với $f(x) = 1/x$.
- **c)** $\Pr(X_J = 1)$ và $\Pr(J = j \mid X_J = 1)$ bằng bao nhiêu?
- **d)** Đặt $t_j = \text{E}(X \mid J = j \text{ và } X_J = 1)$. Chứng minh rằng $\text{E}\,X^2 = \sum_{j=1}^m p_j t_j$.
- **e)** Bất đẳng thức Jensen giờ đây kéo theo rằng vế phải của (24) luôn $\ge (\text{E}\,X)^2 / (\text{E}\,X^2)$.

► **51.** [*M21*] Hãy chỉ ra cách sử dụng bất đẳng thức kỳ vọng có điều kiện (24) để thu được cả một cận *trên* cho giá trị của một đa thức độ tin cậy, và áp dụng phương pháp của bạn cho trường hợp được minh họa trong (25).

**52.** [*M21*] Bất đẳng thức (24) mang lại cận dưới nào cho đa thức độ tin cậy của hàm đối xứng $S_{\ge k}(x_1, \dots, x_n)$, khi $p_1 = \cdots = p_n = p$?

**53.** [*M20*] Sử dụng (24) để thu được một cận dưới cho đa thức độ tin cậy của hàm Boole *không đơn điệu* $f(x_1, \dots, x_6) = x_1 x_2 \bar{x}_3 \lor x_2 x_3 \bar{x}_4 \lor \cdots \lor x_5 x_6 \bar{x}_1 \lor x_6 x_1 \bar{x}_2$.

► **54.** [*M22*] Giả sử mỗi cạnh của một đồ thị ngẫu nhiên trên các đỉnh $\{1, \dots, n\}$ xuất hiện với xác suất $p$, độc lập với mọi cạnh khác. Nếu $u, v, w$ là các đỉnh phân biệt, gọi $X_{uvw}$ là biến ngẫu nhiên nhị phân $[\{u, v, w\} \text{ là một } 3\text{-clique}]$; như vậy $X_{uvw} = [u \mathrel{\text{---}} v][u \mathrel{\text{---}} w][v \mathrel{\text{---}} w]$, và $\text{E}\,X_{uvw} = p^3$. Đồng thời gọi $X = \sum_{1 \le u < v < w \le n} X_{uvw}$ là tổng số lượng $3$-clique. Hãy sử dụng nguyên lý mômen (a) thứ nhất và (b) thứ hai để suy ra các cận cho xác suất đồ thị chứa ít nhất một $3$-clique.

**55.** [*23*] Tính giá trị bằng số cho cận trên và cận dưới trong bài tập trước đối với trường hợp $n = 10$, và so sánh chúng với xác suất thực sự, khi (a) $p = 1/2$; (b) $p = 1/10$.

**56.** [*HM20*] Tính giá trị tiệm cận cho cận trên và cận dưới của bài tập 54 khi $p = \lambda / n$ và $n \to \infty$.

► **57.** [*M21*] Thu nhận một cận dưới cho xác suất trong bài tập 54(b) bằng cách sử dụng bất đẳng thức kỳ vọng có điều kiện (24) thay vì nguyên lý mômen thứ hai (22).

<!-- [Vol. 4B | Book Page 17 | PDF Page 37] -->
<a id="page-17"></a>

**58.** [*M22*] Tổng quát hóa bài tập 54, hãy tìm các cận cho xác suất một đồ thị ngẫu nhiên trên $n$ đỉnh có một $k$-clique, khi mỗi cạnh có xác suất $p$.

► **59.** [*HM30*] (*Định lý bốn hàm.*) Mục đích của bài tập này là chứng minh một bất đẳng thức áp dụng cho bốn dãy $\langle a_n \rangle$, $\langle b_n \rangle$, $\langle c_n \rangle$, $\langle d_n \rangle$ gồm các số không âm:

$$a_j b_k \le c_{j \mathbin{|} k} d_{j \mathbin{\&} k} \quad \text{với } 0 \le j, k < \infty \quad \text{kéo theo} \quad \sum_{j=0}^\infty \sum_{k=0}^\infty a_j b_k \le \sum_{j=0}^\infty \sum_{k=0}^\infty c_j d_k. \tag{*}$$

(Các tổng sẽ bằng $\infty$ nếu chúng không hội tụ.) Mặc dù bất đẳng thức này thoạt nhìn có vẻ chỉ là một điều kỳ lạ gây tò mò, chỉ thu hút sự quan tâm của một vài người yêu thích những công thức bí truyền, chúng ta sẽ thấy rằng nó là một kết quả nền tảng với nhiều ứng dụng có tầm quan trọng to lớn.

- **a)** Chứng minh trường hợp đặc biệt khi $a_j = b_j = c_j = d_j = 0$ với $j \ge 2$, cụ thể là

$$\begin{aligned}
a_0 b_0 \le c_0 d_0, \quad a_0 b_1 &\le c_1 d_0, \quad a_1 b_0 \le c_1 d_0, \quad \text{và} \quad a_1 b_1 \le c_1 d_1 \\
&\text{kéo theo} \quad (a_0 + a_1)(b_0 + b_1) \le (c_0 + c_1)(d_0 + d_1).
\end{aligned}$$

Dấu bằng có thể xảy ra ở bốn hệ thức đầu nhưng không xảy ra ở hệ thức cuối được không? Dấu bằng có thể xảy ra ở hệ thức cuối nhưng không xảy ra ở bốn hệ thức đầu được không?
- **b)** Sử dụng kết quả đó để chứng minh $(*)$ khi $a_j = b_j = c_j = d_j = 0$ với mọi $j \ge 2^n$, cho trước $n > 0$.
- **c)** Kết luận rằng $(*)$ đúng trong trường hợp tổng quát.

► **60.** [*M21*] Nếu $\mathcal{F}$ là một họ các tập hợp, và nếu $\alpha$ là một hàm ánh xạ các tập hợp vào các số thực, đặt $\alpha(\mathcal{F}) = \sum_{S \in \mathcal{F}} \alpha(S)$. Giả sử $\mathcal{F}$ và $\mathcal{G}$ là các họ tập hợp hữu hạn mà trên đó các hàm tập hợp không âm $\alpha$, $\beta$, $\gamma$, và $\delta$ đã được định nghĩa với tính chất là

$$\alpha(S)\,\beta(T) \le \gamma(S \cup T)\,\delta(S \cap T) \qquad \text{với mọi } S \in \mathcal{F} \text{ và } T \in \mathcal{G}.$$

- **a)** Sử dụng bài tập 59 để chứng minh rằng $\alpha(\mathcal{F})\,\beta(\mathcal{G}) \le \gamma(\mathcal{F} \sqcup \mathcal{G})\,\delta(\mathcal{F} \sqcap \mathcal{G})$.
- **b)** Nói riêng, $|\mathcal{F}||\mathcal{G}| \le |\mathcal{F} \sqcup \mathcal{G}||\mathcal{F} \sqcap \mathcal{G}|$ đối với mọi họ $\mathcal{F}$ và $\mathcal{G}$.

► **61.** [*M28*] Xét các tập hợp ngẫu nhiên trong đó $S$ xuất hiện với xác suất $\mu(S)$, với

$$\mu(S) \ge 0 \quad \text{và} \quad \mu(S)\,\mu(T) \le \mu(S \cup T)\,\mu(S \cap T) \quad \text{đối với mọi tập hợp } S \text{ và } T. \tag{**}$$

Giả sử thêm rằng $U = \bigcup_{\mu(S) > 0} S$ là một tập hợp hữu hạn.

- **a)** Chứng minh *bất đẳng thức FKG* (được đặt theo tên của C. M. Fortuin, P. W. Kasteleyn, và J. Ginibre): Nếu $f$ và $g$ là các hàm tập hợp nhận giá trị thực, thì

$$f(S) \le f(T) \;\text{ và }\; g(S) \le g(T) \;\text{ với mọi } S \subseteq T \quad \text{kéo theo} \quad \text{E}(fg) \ge (\text{E}\,f)(\text{E}\,g).$$

Ở đây, như thường lệ, $\text{E}\,f$ viết thay cho $\sum_S \mu(S)f(S)$. Kết luận này cũng có thể được viết là ‘$\text{covar}(f, g) \ge 0$’, sử dụng ký hiệu của (9); ta nói rằng $f$ và $g$ có “tương quan dương” (positively correlated) khi điều này đúng. (Thuật ngữ hơi vụng về “tương quan không âm” sẽ chính xác hơn, bởi vì $f$ và $g$ thực chất có thể độc lập với nhau.) *Gợi ý:* Hãy chứng minh kết quả trước hết trong trường hợp đặc biệt khi cả $f$ và $g$ đều không âm.
- **b)** Hơn nữa,

$$\begin{aligned}
f(S) \ge f(T) \;\text{ và }\; g(S) \ge g(T) \;\text{ với mọi } S \subseteq T \quad &\text{kéo theo} \quad \text{E}(fg) \ge (\text{E}\,f)(\text{E}\,g); \\
f(S) \le f(T) \;\text{ và }\; g(S) \ge g(T) \;\text{ với mọi } S \subseteq T \quad &\text{kéo theo} \quad \text{E}(fg) \le (\text{E}\,f)(\text{E}\,g).
\end{aligned}$$

- **c)** Không cần thiết phải kiểm chứng điều kiện $(**)$ cho mọi tập hợp, nếu $(**)$ đã được biết là thỏa mãn cho đủ nhiều cặp tập hợp “lân cận”. Cho trước $\mu$, ta hãy nói rằng tập hợp $S$ được *hỗ trợ* (supported) nếu $\mu(S) \ne 0$. Hãy chứng minh rằng $(**)$ thỏa mãn cho mọi $S$ và $T$ bất cứ khi nào ba điều kiện sau đây được thỏa mãn: (i) Nếu $S$ và $T$ được hỗ trợ, thì $S \cup T$ và $S \cap T$ cũng được hỗ trợ.

<!-- [Vol. 4B | Book Page 18 | PDF Page 38] -->
<a id="page-18"></a>

  (ii) Nếu $S$ và $T$ được hỗ trợ và $S \subseteq T$, các phần tử của $T \setminus S$ có thể được đánh nhãn $t_1, \dots, t_k$ sao cho mỗi tập hợp trung gian $S \cup \{t_1, \dots, t_j\}$ đều được hỗ trợ, với $1 \le j \le k$. (iii) Điều kiện $(**)$ thỏa mãn bất cứ khi nào $S = R \cup s$ và $T = R \cup t$ và $s, t \notin R$.
- **d)** *Phân phối Bernoulli đa biến* (multivariate Bernoulli distribution) $B(p_1, \dots, p_m)$ trên các tập con của $\{1, \dots, m\}$ là

$$\mu(S) = \left(\prod_{j=1}^m p_j^{[j \in S]}\right)\left(\prod_{j=1}^m (1 - p_j)^{[j \notin S]}\right),$$

cho trước $0 \le p_1, \dots, p_m \le 1$. (Như vậy mỗi phần tử $j$ được đưa vào một cách độc lập với xác suất $p_j$, giống như trong bài tập 25.) Hãy chỉ ra rằng phân phối này thỏa mãn $(**)$.
- **e)** Mô tả các phân phối đơn giản khác mà đối với chúng $(**)$ được thỏa mãn.

► **62.** [*M20*] Giả sử $m = \binom{n}{2}$ cạnh $E$ của một đồ thị ngẫu nhiên $G$ trên $n$ đỉnh được chọn theo phân phối Bernoulli $B(p_1, \dots, p_m)$. Đặt $f(E) = [G \text{ liên thông}]$ và $g(E) = [G \text{ tô màu được bằng } 4 \text{ màu}]$. Chứng minh rằng $f$ có tương quan âm với $g$.

**63.** [*M17*] Giả sử $Z_0$ và $Z_1$ là các biến tam phân ngẫu nhiên với $\Pr(Z_0 = a \text{ và } Z_1 = b) = p_{ab}$ cho $0 \le a, b \le 2$, trong đó $p_{00} + p_{01} + \cdots + p_{22} = 1$. Bạn có thể nói gì về chín xác suất $p_{ab}$ đó khi $\text{E}(Z_1 \mid Z_0) = Z_0$?

► **64.** [*M22*] (a) Nếu $\text{E}(Z_{n+1} \mid Z_n) = Z_n$ với mọi $n \ge 0$, thì $\langle Z_n \rangle$ có phải là một martingale không? (b) Nếu $\langle Z_n \rangle$ là một martingale, thì $\text{E}(Z_{n+1} \mid Z_n) = Z_n$ có đúng với mọi $n \ge 0$ không?

**65.** [*M21*] Nếu $\langle Z_n \rangle$ là một martingale bất kỳ, hãy chỉ ra rằng bất kỳ dãy con $\langle Z_{m(n)} \rangle$ nào cũng là một martingale, trong đó các số nguyên không âm $\langle m(n) \rangle$ thỏa mãn $m(0) < m(1) < m(2) < \cdots$.

► **66.** [*M22*] Tìm tất cả các martingale $Z_0, Z_1, \dots$ sao cho mỗi biến ngẫu nhiên $Z_n$ chỉ nhận các giá trị $\pm n$.

**67.** [*M20*] Ngân hàng Công bằng (Equitable Bank) xứ El Dorado có một cỗ máy tiền tệ sao cho, nếu bạn đút vào $k$ đô-la, bạn sẽ nhận lại $2k$ đô-la với xác suất đúng bằng $1/2$; bằng không bạn chẳng nhận được gì cả. Như vậy bạn hoặc lãi $\$k$ hoặc lỗ $\$k$, và lợi nhuận kỳ vọng của bạn là $\$0$. (Tất nhiên các giao dịch này đều được thực hiện bằng điện tử.)

- **a)** Tuy nhiên, hãy xét kế hoạch sau đây: Đút vào $\$1$; nếu lần đó thua, đút vào $\$2$; nếu lần đó cũng thua, đút vào $\$4$; rồi $\$8$, v.v. Nếu bạn thành công lần đầu tiên sau khi đút vào $2^n$ đô-la, hãy dừng lại (và lấy $2^{n+1}$ đô-la đó). Lợi nhuận ròng kỳ vọng của bạn ở cuối cuộc chơi là bao nhiêu?
- **b)** Tiếp tục câu (a), tổng số tiền kỳ vọng mà bạn đã đút vào cỗ máy là bao nhiêu?
- **c)** Nếu $Z_n$ là lợi nhuận ròng của bạn sau $n$ lần thử, hãy chỉ ra rằng $\langle Z_n \rangle$ là một martingale.

**68.** [*HM23*] Khi J. H. Quick (một sinh viên) ghé thăm El Dorado, anh quyết định tiến hành bằng cách đặt cược lặp đi lặp lại mỗi lần $\$1$, và dừng lại ngay khi lần đầu tiên anh có lãi. (Anh không hề vội vàng, và nhận thức rất rõ về những hiểm họa của chiến lược cược lớn trong bài tập 67.)

- **a)** Martingale $\langle Z_n \rangle$ nào tương ứng với chiến lược thận trọng hơn này?
- **b)** Gọi $N$ là số lần đặt cược mà Quick đã thực hiện trước khi dừng lại. Xác suất để $N = n$ là bao nhiêu?
- **c)** Xác suất để $N \ge n$ là bao nhiêu?
- **d)** $\text{E}\,N$ bằng bao nhiêu?
- **e)** Xác suất để $\min(Z_0, Z_1, \dots) = -m$ là bao nhiêu? (“Sự phá sản của con bạc” có thể xảy ra.)
- **f)** Số lượng kỳ vọng các chỉ số $n$ sao cho $Z_n = -m$ là bao nhiêu, cho trước $m \ge 0$?

**69.** [*M20*] Mục 1.2.5 thảo luận hai cách cơ bản mà qua đó chúng ta có thể đi từ các hoán vị của $\{1, \dots, n - 1\}$ tới các hoán vị của $\{1, \dots, n\}$: “Phương pháp 1” chèn $n$ vào giữa các phần tử trước đó theo mọi cách có thể; “Phương pháp 2” đặt một số $k$ từ $1$ đến $n$ vào vị trí cuối cùng, và cộng thêm $1$ vào mỗi số trước đó vốn $\ge k$.

<!-- [Vol. 4B | Book Page 19 | PDF Page 39] -->
<a id="page-19"></a>

Hãy chỉ ra rằng, dù sử dụng phương pháp nào trong hai phương pháp trên, mỗi hoán vị đều có thể được liên kết với một nút của Hình P, bằng cách sử dụng một quy tắc tuân theo các giả định xác suất của mô hình bình Pólya.

**70.** [*M25*] Nếu mô hình bình của Pólya được tổng quát hóa sao cho ta bắt đầu với $c$ quả bóng có các màu *khác nhau*, thì có tồn tại một martingale tổng quát hóa Hình P hay không?

**71.** [*M21*] (G. Pólya.) Xác suất đi từ nút $(r, b)$ tới nút $(r', b')$ trong Hình P là bao nhiêu, cho trước $r, r', b$, và $b'$ với $r' \ge r$ và $b' \ge b$?

**72.** [*M23*] Gọi $X_n$ là biến chỉ báo bóng đỏ cho bình của Pólya, như đã thảo luận trong văn bản. $\text{E}(X_{n_1} X_{n_2} \dots X_{n_m})$ bằng bao nhiêu khi $0 < n_1 < n_2 < \cdots < n_m$?

**73.** [*M24*] Tỷ số $Z_n = r/(n + 2)$ tại nút $(r, n + 2 - r)$ của Hình P không phải là martingale duy nhất có thể định nghĩa được trên bình của Pólya. Ví dụ, $r[n = r - 1]$ là một martingale khác; $r\binom{n+1}{r}/2^n$ cũng vậy.

Hãy tìm martingale tổng quát nhất $\langle Z_n \rangle$ cho mô hình này: Cho trước một dãy $a_0, a_1, \dots$ bất kỳ, hãy chỉ ra rằng có duy nhất một hàm phù hợp $Z_n = f(r, n)$ sao cho $f(1, k) = a_k$.

**74.** [*M20*] (*Bình của Bernard Friedman.*) Thay vì thêm vào một quả bóng có cùng màu như trong Hình P, giả sử ta sử dụng màu *ngược lại*. Khi đó quá trình thay đổi thành

![Mô hình bình của Bernard Friedman](../../assets/vol4b/mpr_ex74_friedman_urn.png)

và xác suất đi tới mỗi nút trở nên rất khác biệt. Chúng bằng bao nhiêu?

**75.** [*M25*] Hãy tìm một martingale thú vị cho bình của Bernard Friedman.

**76.** [*M20*] Nếu $\langle Z_n \rangle$ và $\langle Z'_n \rangle$ là các martingale, thì $\langle Z_n + Z'_n \rangle$ có phải là một martingale không?

**77.** [*M21*] Chứng minh hoặc bác bỏ: Nếu $\langle Z_n \rangle$ là một martingale đối với $\langle X_n \rangle$, thì $\langle Z_n \rangle$ là một martingale đối với chính nó (tức là, một martingale).

**78.** [*M20*] Một dãy các biến ngẫu nhiên $\langle V_n \rangle$ thỏa mãn $\text{E}(V_{n+1} \mid V_0, \dots, V_n) = 1$ được gọi là “công bằng nhân tính” (multiplicatively fair). Hãy chỉ ra rằng $Z_n = V_0 V_1 \dots V_n$ là một martingale trong trường hợp như vậy. Ngược lại, có phải mọi martingale đều dẫn đến một dãy công bằng nhân tính hay không?

**79.** [*M20*] (*Martingale của De Moivre.*) Giả sử $X_1, X_2, \dots$ là một dãy các lần tung đồng xu độc lập, với $\Pr([\text{“mặt ngửa” xuất hiện ở lần tung thứ } n]) = \Pr(X_n = 1) = p$ cho mỗi $n$. Chứng minh rằng $Z_n = (q/p)^{2(X_1 + \cdots + X_n) - n}$ định nghĩa một martingale, trong đó $q = 1 - p$.

**80.** [*M20*] Các phát biểu sau đây đúng hay sai đối với mọi dãy công bằng $\langle Y_n \rangle$? (a) $\text{E}(Y_3^2 Y_5) = 0$. (b) $\text{E}(Y_3 Y_5^2) = 0$. (c) $\text{E}(Y_{n_1} Y_{n_2} \dots Y_{n_m}) = 0$ nếu $n_1 < n_2 < \cdots < n_m$.

**81.** [*M21*] Giả sử $\text{E}(X_{n+1} \mid X_0, \dots, X_n) = X_n + X_{n-1}$ với $n \ge 0$, trong đó $X_{-1} = 0$. Hãy tìm các dãy hệ số $a_n$ và $b_n$ sao cho $Z_n = a_n X_n + b_n X_{n-1}$ là một martingale, trong đó $Z_0 = X_0$ và $Z_1 = 2X_0 - X_1$. (Ta có thể gọi đây là một “martingale Fibonacci”.)

► **82.** [*M20*] Trong trò chơi Ace Now (Át Ngay Bây Giờ), đặt $X_n = [\text{lá bài thứ } n \text{ là một quân Át}]$, với $X_0 = 0$.

- **a)** Chứng minh rằng $Z_n = (4 - X_1 - \cdots - X_n)/(52 - n)$ thỏa mãn (28) với $0 \le n < 52$.
- **b)** Hệ quả là $\text{E}\,Z_N = 1/13$, bất kể quy tắc dừng nào được sử dụng.
- **c)** Do đó mọi chiến lược đều tốt (hoặc tệ) như nhau; trung bình bạn thắng $\$0$.

<!-- [Vol. 4B | Book Page 20 | PDF Page 40] -->
<a id="page-20"></a>

► **83.** [*HM22*] Cho trước một dãy $\langle X_n \rangle$ gồm các biến ngẫu nhiên độc lập và không âm, đặt $S_n = X_1 + \cdots + X_n$. Nếu $N_n(x_0, \dots, x_{n-1})$ là một quy tắc dừng bất kỳ và nếu $N$ được định nghĩa bởi (31), hãy chứng minh rằng $\text{E}\,S_N = \text{E}\sum_{k=1}^N \text{E}\,X_k$. (Nói riêng, nếu $\text{E}\,X_n = \text{E}\,X_1$ với mọi $n > 0$ ta có “phương trình Wald”, phát biểu rằng $\text{E}\,S_N = (\text{E}\,N)(\text{E}\,X_1)$.)

**84.** [*HM21*] Giả sử $f(x)$ là một hàm lồi với $a \le x \le b$, và giả sử rằng $\langle Z_n \rangle$ là một martingale sao cho $a \le Z_n \le b$ với mọi $n \ge 0$. (Có thể $a = -\infty$ và/hoặc $b = +\infty$.)

- **a)** Chứng minh rằng $\langle f(Z_n) \rangle$ là một martingale dưới.
- **b)** Bạn có thể nói gì nếu dãy $\langle Z_n \rangle$ chỉ được giả sử là một martingale dưới?

**85.** [*M20*] Giả sử có $R_n$ quả bóng đỏ và $B_n$ quả bóng đen tại mức $n$ của bình Pólya (Hình P). Chứng minh rằng dãy $\langle R_n / B_n \rangle$ là một martingale dưới.

► **86.** [*M22*] Chứng minh (33) bằng cách phát minh ra một quy tắc dừng phù hợp $N_{n+1}(Z_0, \dots, Z_n)$.

**87.** [*M18*] Bất đẳng thức cực đại (33) tiết lộ điều gì về cơ hội để bình của Pólya chứa số bóng đỏ gấp ba lần số bóng đen tại một thời điểm nào đó?

► **88.** [*HM30*] Gọi $S = \sup Z_n$ là cận trên đúng của $Z_n$ khi $n \to \infty$ trong Hình P.

- **a)** Chứng minh rằng $S > 1/2$ với xác suất $\ln 2 \approx .693$.
- **b)** Tương tự, hãy chỉ ra rằng $\Pr(S > 2/3) = \ln 3 - \pi/\sqrt{27} \approx .494$.
- **c)** Tổng quát hóa cho $\Pr\big(S > (t - 1)/t\big)$, với mọi $t \ge 2$. *Gợi ý:* Xem bài tập 7.2.1.6–36.

**89.** [*M17*] Giả sử $(X_1, \dots, X_n)$ là các biến ngẫu nhiên có phân phối Bernoulli $B(p_1, \dots, p_n)$, và giả sử $c_1, \dots, c_n$ không âm. Sử dụng (37) để chỉ ra rằng

$$\Pr(c_1 X_1 + \cdots + c_n X_n \ge c_1 p_1 + \cdots + c_n p_n + x) \le e^{-2x^2 / (c_1^2 + \cdots + c_n^2)}.$$

**90.** [*HM25*] Bất đẳng thức Hoeffding–Azuma (37) có thể được suy ra như sau:

- **a)** Trước hết hãy chỉ ra rằng $\Pr(Y_1 + \cdots + Y_n \ge x) \le \text{E}(e^{(Y_1 + \cdots + Y_n)t}) / e^{tx}$ với mọi $t > 0$.
- **b)** Nếu $0 \le p \le 1$ và $q = 1 - p$, hãy chỉ ra rằng $e^{yt} \le e^{f(t)} + y e^{g(t)}$ khi $-p \le y \le q$ và $t > 0$, trong đó $f(t) = -pt + \ln(q + p e^t)$ và $g(t) = -pt + \ln(e^t - 1)$.
- **c)** Chứng minh rằng $f(t) \le t^2/8$. *Gợi ý:* Sử dụng công thức Taylor, Phương trình 1.2.11.3–(5).
- **d)** Hệ quả là $a \le Y \le b$ kéo theo $e^{Yt} \le e^{(b - a)^2 t^2 / 8} + Y h(t)$, đối với một hàm $h(t)$ nào đó.
- **e)** Đặt $c = (c_1^2 + \cdots + c_n^2)/2$, trong đó $c_k = b_k - a_k$. Chứng minh rằng $\text{E}(e^{(Y_1 + \cdots + Y_n)t}) \le e^{c t^2 / 4}$.
- **f)** Ta thu được (37) bằng cách chọn giá trị tốt nhất của $t$.

**91.** [*M20*] Chứng minh rằng công thức tổng quát của Doob (39) luôn định nghĩa một martingale.

► **92.** [*M20*] Gọi $\langle Q_n \rangle$ là martingale Doob tương ứng với bình của Pólya (27) khi $Q = X_m$, với một $m > 0$ cố định nào đó. Hãy tính $Q_0$, $Q_1$, $Q_2$, v.v.

**93.** [*M20*] Giải bài toán băm trong văn bản dưới mô hình tổng quát hơn được xét trong bài toán xếp thùng: Mỗi biến $X_n$ có xác suất $p_{nk}$ nhận giá trị bằng $k$, với $1 \le n \le t$ và $1 \le k \le m$. Bạn thu được công thức nào thay cho (44)?

► **94.** [*M22*] Sự kiện các biến $\{X_1, \dots, X_t\}$ độc lập với nhau được sử dụng ở đâu trong bài tập trước?

**95.** [*M20*] Đúng hay sai: “Bình của Pólya hoàn toàn chắc chắn (q.s.) tích lũy được hơn $100$ quả bóng đỏ.”

**96.** [*HM22*] Gọi $X$ là số mặt ngửa nhìn thấy trong $n$ lần tung một đồng xu cân bằng. Hãy quyết định xem mỗi phát biểu nào sau đây về $X$ là hầu như chắc chắn (a.s.), hoàn toàn chắc chắn (q.s.), hay không thuộc loại nào trong hai loại đó, khi $n \to \infty$:

$$\begin{aligned}
\text{(i)} \quad &|X - n/2| < \sqrt{n}\ln n; &\qquad
\text{(ii)} \quad &|X - n/2| < \sqrt{n\ln n}; \\
\text{(iii)} \quad &|X - n/2| < \sqrt{n\ln\ln n}; &\qquad
\text{(iv)} \quad &|X - n/2| < \sqrt{n}.
\end{aligned}$$

► **97.** [*HM21*] Giả sử $\lfloor n^{1+\delta} \rfloor$ mục được băm vào $n$ thùng, trong đó $\delta$ là một hằng số dương. Chứng minh rằng mọi thùng đều hoàn toàn chắc chắn (q.s.) nhận được số mục nằm trong khoảng từ $\frac{1}{2}n^\delta$ đến $2n^\delta$.
<!-- [Vol. 4B | Book Page 21 | PDF Page 41] -->
<a id="page-21"></a>

► **98.** [*M21*] Nhiều thuật toán được chi phối bởi một vòng lặp có dạng
$$X \leftarrow n;\ \text{trong khi } X > 0,\ \text{đặt } X \leftarrow X - F(X)$$
trong đó $F(X)$ là một số nguyên ngẫu nhiên trong phạm vi $[1\,..\,X]$. Ta giả sử rằng mỗi số nguyên $F(X)$ hoàn toàn độc lập với bất kỳ giá trị nào được sinh ra trước đó, chỉ cần tuân theo yêu cầu là $\operatorname{E}F(j) \ge g_j$, trong đó $0 < g_1 \le g_2 \le \cdots \le g_n$.

Hãy chứng minh rằng vòng lặp thực hiện phép gán $X \leftarrow X - F(X)$ tối đa $1/g_1 + 1/g_2 + \cdots + 1/g_n$ lần, xét về mặt trung bình. ("Nếu một bước làm giảm đi $g_n$, thì có lẽ $(1/g_n)$ của một bước sẽ làm giảm đi 1.")

**99.** [*HM30*] Chứng minh rằng kết quả trong bài tập trước vẫn đúng ngay cả khi miền giá trị của $F(X)$ là $(-\infty\,..\,X]$, cho trước $0 < g_1 \le \cdots \le g_n \le g_{n+1} \le \cdots$. (Như vậy $X$ có thể *tăng lên*.)

**100.** [*HM17*] Một thuật toán ngẫu nhiên hóa nọ mất $T$ bước, trong đó $\Pr(T = t) = p_t$ với $1 \le t \le \infty$. Chứng minh rằng (a) $\lim_{m\to\infty} \operatorname{E}\min(m, T) = \operatorname{E}T$; (b) $\operatorname{E}T < \infty$ kéo theo $p_\infty = 0$.

**101.** [*HM22*] Giả sử $X = X_1 + \cdots + X_m$ là tổng của các số nguyên ngẫu nhiên độc lập có phân phối hình học, với $\Pr(X_k = n) = p_k(1 - p_k)^{n-1}$ cho $n \ge 1$. Chứng minh rằng $\Pr(X \ge r\mu) \le re^{1-r}$ với mọi $r \ge 1$, trong đó $\mu = \operatorname{E}X = \sum_{k=1}^m 1/p_k$.

**102.** [*M20*] Cora sưu tập phiếu thưởng (coupons), bằng một quá trình ngẫu nhiên. Sau khi đã sở hữu $k - 1$ phiếu trong số đó, cơ hội thành công của cô khi cố gắng kiếm phiếu thứ $k$ ít nhất là một phần $s_k$, độc lập với mọi thành công hay thất bại trước đó. Chứng minh rằng cô sẽ hầu như chắc chắn (a.s.) sở hữu $m$ phiếu thưởng trước khi thực hiện $(s_1 + \cdots + s_m)\ln n$ lần thử. Và cô sẽ hoàn toàn chắc chắn (q.s.) cần tối đa $s_k \ln n \ln\ln n$ lần thử để thu được phiếu thưởng thứ $k$, đối với mỗi $k \le m$, nếu $m = O(n^{1000})$.

► **103.** [*M30*] Bài tập này dựa trên hai hàm của các chữ số tam phân $\{0, 1, 2\}$:
$$f_0(x) = \max(0, x - 1); \qquad f_1(x) = \min(2, x + 1).$$

- **a)** $\Pr(f_{X_1}(f_{X_2}(\ldots(f_{X_n}(i))\ldots)) = j)$ bằng bao nhiêu, với mỗi $i, j \in \{0, 1, 2\}$, giả sử rằng $X_1, X_2, \ldots, X_n$ là các bit ngẫu nhiên đều, độc lập?
- **b)** Dưới đây là một thuật toán tính $f_{X_1}(f_{X_2}(\ldots(f_{X_n}(i))\ldots))$ với $i \in \{0, 1, 2\}$, và dừng lại khi cả ba giá trị đã chập lại thành một giá trị chung:
  > Đặt $a_0a_1a_2 \leftarrow 012$ và $n \leftarrow 0$. Sau đó trong khi $a_0 \ne a_2$, đặt $n \leftarrow n + 1$, $t_0t_1t_2 \leftarrow (X_n\text{? } 122\text{: } 001)$, và $a_0a_1a_2 \leftarrow a_{t_0}a_{t_1}a_{t_2}$. Xuất ra $a_0$.

  (Lưu ý rằng $a_0 \le a_1 \le a_2$ luôn đúng.) Xác suất để thuật toán này xuất ra $j$ là bao nhiêu? Kỳ vọng và phương sai của $N$, giá trị cuối cùng của $n$, là bao nhiêu?
- **c)** Một thuật toán tương tự tính $f_{X_n}(\ldots(f_{X_2}(f_{X_1}(i)))\ldots)$, nếu ta đổi '$a_{t_0}a_{t_1}a_{t_2}$' thành '$t_{a_0}t_{a_1}t_{a_2}$'. Xác suất xuất ra $j$ trong thuật toán *này* là bao nhiêu?
- **d)** Tại sao kết quả của (b) và (c) lại khác nhau một trời một vực đến thế?
- **e)** Thuật toán trong câu (c) thực chất không hề sử dụng $a_1$. Do đó ta có thể thử tăng tốc quá trình (b) bằng cách khéo léo tính giá trị các hàm theo chiều ngược lại. Hãy xét chương trình con sau đây, được gọi là $\operatorname{sub}(T)$:
  > Đặt $a_0a_2 \leftarrow 02$ và $n \leftarrow 0$. Sau đó trong khi $n < T$ đặt $n \leftarrow n + 1$, $X \leftarrow \text{bit ngẫu nhiên}$, và $a_0a_2 \leftarrow (X_n\text{? } f_1(a_0)f_1(a_2)\text{: } f_0(a_0)f_0(a_2))$. Nếu $a_0 = a_2$ thì xuất ra $a_0$, ngược lại xuất ra $-1$.

  Khi đó thuật toán của câu (b) dường như sẽ tương đương với
  > Đặt $T \leftarrow 1$, $a \leftarrow -1$; trong khi $a < 0$ đặt $T \leftarrow 2T$ và $a \leftarrow \operatorname{sub}(T)$; xuất ra $a$.

  Tuy nhiên, hãy chứng minh rằng cách này thất bại. (Các thuật toán ngẫu nhiên hóa có thể rất nhạy cảm và tinh tế!)
- **f)** Hãy vá lỗi cho thuật toán ở câu (e) và thu nhận một phương án thay thế đúng đắn cho câu (b).

**104.** [*M21*] Giải bài tập 103(b) và 103(c) khi mỗi $X_k$ nhận giá trị 1 với xác suất $p$.

<!-- [Vol. 4B | Book Page 22 | PDF Page 42] -->
<a id="page-22"></a>

► **105.** [*M30*] (*Bước đi ngẫu nhiên trên một chu trình $n$ đỉnh.*) Cho trước các số nguyên $a$ và $n$, với $0 \le a \le n$, gọi $N$ là số nhỏ nhất sao cho $(a + (-1)^{X_1} + (-1)^{X_2} + \cdots + (-1)^{X_N}) \bmod n = 0$, trong đó $X_1, X_2, \ldots$ là một dãy các bit ngẫu nhiên độc lập. Hãy tìm hàm sinh $g_a = \sum_{k=0}^\infty \Pr(N = k)z^k$. Kỳ vọng và phương sai của $N$ là bao nhiêu?

**106.** [*M25*] Xét thuật toán của bài tập 103(b) khi các chữ số thuộc hệ cơ số $d$ ($d$-ary) thay vì hệ tam phân; như vậy $f_0(x) = \max(0, x - 1)$ và $f_1(x) = \min(d - 1, x + 1)$. Tìm hàm sinh, kỳ vọng, và phương sai của số bước $N$ cần thiết trước khi đạt tới trạng thái $a_0 = a_1 = \cdots = a_{d-1}$ lần đầu tiên trong tình huống tổng quát hơn này.

► **107.** [*M22*] (*Ghép đôi — Coupling.*) Nếu $X$ là một biến ngẫu nhiên trên không gian xác suất $\Omega'$ và $Y$ là một biến ngẫu nhiên khác trên một không gian xác suất khác $\Omega''$, ta có thể nghiên cứu chúng cùng nhau bằng cách định nghĩa lại chúng trên một không gian xác suất chung $\Omega$. Mọi kết luận về $X$ hoặc $Y$ đều hợp lệ đối với $\Omega$, miễn là ta có $\Pr(X = x) = \Pr'(X = x)$ và $\Pr(Y = y) = \Pr''(Y = y)$ với mọi $x$ và $y$.

Phép "ghép đôi" (coupling) như vậy hiển nhiên khả thi nếu ta đặt $\Omega$ là tập hợp $\Omega' \times \Omega''$ gồm các cặp $\{\omega'\omega'' \mid \omega' \in \Omega' \text{ và } \omega'' \in \Omega''\}$, và nếu ta định nghĩa $\Pr(\omega'\omega'') = \Pr'(\omega')\Pr''(\omega'')$ cho mỗi cặp biến cố. Nhưng phép ghép đôi cũng có thể đạt được theo nhiều cách khác.

Ví dụ, giả sử $\Omega'$ và $\Omega''$ mỗi không gian chỉ chứa hai biến cố, $\{\mathtt{Q}, \mathtt{K}\}$ và $\{\clubsuit, \spadesuit\}$, với $\Pr'(\mathtt{Q}) = p$, $\Pr'(\mathtt{K}) = 1 - p$, $\Pr''(\clubsuit) = q$, $\Pr''(\spadesuit) = 1 - q$. Ta có thể ghép đôi chúng bằng một không gian bốn biến cố $\Omega = \{\mathtt{Q}\clubsuit, \mathtt{Q}\spadesuit, \mathtt{K}\clubsuit, \mathtt{K}\spadesuit\}$, có $\Pr(\mathtt{Q}\clubsuit) = pq$, $\Pr(\mathtt{Q}\spadesuit) = p(1 - q)$, $\Pr(\mathtt{K}\clubsuit) = (1 - p)q$, $\Pr(\mathtt{K}\spadesuit) = (1 - p)(1 - q)$. Nhưng nếu $p < q$ ta cũng có thể xoay xở chỉ với ba biến cố, bằng cách đặt $\Pr(\mathtt{Q}\clubsuit) = p$, $\Pr(\mathtt{K}\clubsuit) = q - p$, $\Pr(\mathtt{K}\spadesuit) = 1 - q$. Một sơ đồ tương tự hoạt động khi $p > q$, lược bỏ $\mathtt{K}\clubsuit$. Và nếu $p = q$ ta chỉ cần hai biến cố, $\mathtt{Q}\clubsuit$ và $\mathtt{K}\spadesuit$.

- **a)** Chứng minh rằng nếu $\Omega'$ và $\Omega''$ mỗi không gian chỉ có ba biến cố, với các xác suất tương ứng là $\{p_1, p_2, p_3\}$ và $\{q_1, q_2, q_3\}$, thì chúng luôn có thể được ghép đôi trong một không gian năm biến cố $\Omega$.
- **b)** Ngoài ra, bốn biến cố là đủ nếu $\{p_1, p_2, p_3\} = \{\frac{1}{12}, \frac{5}{12}, \frac{6}{12}\}$, $\{q_1, q_2, q_3\} = \{\frac{2}{12}, \frac{3}{12}, \frac{7}{12}\}$.
- **c)** Nhưng một số phân phối ba biến cố không thể được ghép đôi với ít hơn năm biến cố.

**108.** [*HM21*] Nếu $X$ và $Y$ là các biến ngẫu nhiên nhận giá trị nguyên sao cho $\Pr'(X \ge n) \le \Pr''(Y \ge n)$ với mọi số nguyên $n$, hãy tìm một cách ghép đôi chúng sao cho $X \le Y$ luôn được thỏa mãn.

**109.** [*M27*] Giả sử $X$ và $Y$ nhận giá trị trong một tập hợp có thứ tự bộ phận (poset) hữu hạn $P$, và
$$\Pr'(X \succeq a \text{ với một } a \in A \text{ nào đó}) \le \Pr''(Y \succeq a \text{ với một } a \in A \text{ nào đó}), \qquad \text{với mọi } A \subseteq P.$$
Ta sẽ chỉ ra rằng có một phép ghép đôi mà trong đó $X \preceq Y$ luôn được thỏa mãn.

- **a)** Hãy viết ra chính xác những gì cần được chứng minh, trong trường hợp đơn giản khi $P = \{1, 2, 3\}$ và thứ tự bộ phận có $1 \prec 3$, $2 \prec 3$. (Đặt $p_k = \Pr'(X = k)$ và $q_k = \Pr''(Y = k)$ với $k \in P$. Khi $P = \{1, \ldots, n\}$, một phép ghép đôi là một ma trận $n \times n$ $(p_{ij})$ gồm các xác suất không âm có tổng các hàng bằng $\sum_j p_{ij} = p_i$ và tổng các cột bằng $\sum_i p_{ij} = q_j$.) Hãy so sánh điều này với kết quả đã được chứng minh trong bài tập trước.
- **b)** Chứng minh rằng $\Pr'(X \preceq b \text{ với một } b \in B \text{ nào đó}) \ge \Pr''(Y \preceq b \text{ với một } b \in B \text{ nào đó})$, với mọi $B \subseteq P$.
- **c)** Một phép ghép đôi giữa $n$ cặp biến cố có thể được xem như một luồng trong một mạng có $2n + 2$ đỉnh $\{s, x_1, \ldots, x_n, y_1, \ldots, y_n, t\}$, trong đó có $p_i$ đơn vị luồng đi từ $s$ tới $x_i$, $p_{ij}$ đơn vị luồng đi từ $x_i$ tới $y_j$, và $q_j$ đơn vị luồng đi từ $y_j$ tới $t$. "Định lý luồng cực đại lát cắt cực tiểu" [xem Mục 7.5.3] phát biểu rằng một luồng như vậy tồn tại khi và chỉ khi không có các tập con $I, J \subseteq \{1, \ldots, n\}$ sao cho (i) mọi đường đi từ $s$ tới $t$ đều đi qua một cung $s \longrightarrow x_i$ nào đó với $i \in I$ hoặc một cung $y_j \longrightarrow t$ nào đó với $j \in J$, và (ii) $\sum_{i \in I} p_i + \sum_{j \in J} q_j < 1$. Hãy sử dụng định lý đó để chứng minh kết quả mong muốn.

**110.** [*M25*] Nếu $X$ và $Y$ nhận giá trị trong $\{1, \ldots, n\}$, đặt $p_k = \Pr'(X = k)$, $q_k = \Pr''(Y = k)$, và $r_k = \min(p_k, q_k)$ với $1 \le k \le n$. Xác suất để $X = Y$ trong bất kỳ phép ghép đôi nào hiển nhiên tối đa là $r = \sum_{k=1}^n r_k$.

<!-- [Vol. 4B | Book Page 23 | PDF Page 43] -->
<a id="page-23"></a>

- **a)** Chứng minh rằng luôn tồn tại một phép ghép đôi có $\Pr(X = Y) = r$.
- **b)** Kết quả của bài tập trước có thể được mở rộng, để ta không những có $\Pr(X \preceq Y) = 1$ mà còn có cả $\Pr(X = Y) = r$ hay không?

► **111.** [*M20*] Một họ gồm $N$ hoán vị của các số $\{1, \ldots, n\}$ được gọi là *độc lập theo cực tiểu* (minwise independent) nếu, bất cứ khi nào $1 \le j \le k \le n$ và $\{a_1, \ldots, a_k\} \subseteq \{1, \ldots, n\}$, có đúng $N/k$ hoán vị $\pi$ thỏa mãn $\min(a_1\pi, \ldots, a_k\pi) = a_j\pi$.

Ví dụ, họ $F$ gồm $N = 60$ hoán vị thu được bằng các phép dịch vòng quanh của
$$123456, 126345, 152346, 152634, 164235, 154263, 165324, 164523, 156342, 165432$$
có thể được chứng minh là các hoán vị độc lập theo cực tiểu của $\{1, 2, 3, 4, 5, 6\}$.

- **a)** Kiểm chứng điều kiện độc lập cho $F$ trong trường hợp $k = 3$, $a_1 = 1$, $a_2 = 3$, $a_3 = 4$.
- **b)** Giả sử ta chọn một hoán vị $\pi$ ngẫu nhiên từ một họ độc lập theo cực tiểu, và gán "bản phác thảo" (sketch) $S_A = \min_{a \in A} a\pi$ cho mỗi $A \subseteq \{1, \ldots, n\}$. Chứng minh rằng, nếu $A$ và $B$ là các tập con tùy ý, thì $\Pr(S_A = S_B) = |A \cap B| / |A \cup B|$.
- **c)** Cho trước ba tập con $A, B, C$, $\Pr(S_A = S_B = S_C)$ bằng bao nhiêu?

**112.** [*M25*] Kích thước của một họ $F$ gồm các hoán vị độc lập theo cực tiểu phải là một bội số của $k$ đối với mỗi $k \le n$, theo định nghĩa. Trong bài tập này, chúng ta sẽ xem cách xây dựng một họ như vậy với kích thước nhỏ nhất có thể, cụ thể là $N = \operatorname{lcm}(1, 2, \ldots, n)$.

Ý tưởng cơ bản là, nếu tất cả các phần tử của các hoán vị trong $F$ mà lớn hơn $m$ đều được thay thế bằng $\infty$, thì họ "bị cắt cụt" (truncated) đó vẫn độc lập theo cực tiểu theo nghĩa là, nếu $\min_{a \in A} a\pi = \infty$, ta có thể tưởng tượng rằng giá trị nhỏ nhất đạt được tại một phần tử ngẫu nhiên của $A$. (Điều này chỉ có thể xảy ra nếu $\pi$ đưa *tất cả* các phần tử của $A$ tới $\infty$.)

- **a)** Ngược lại, hãy chỉ ra rằng một họ bị cắt cụt ở mức $m$ có thể được nâng lên thành một họ bị cắt cụt ở mức $(m+1)$ nếu, đối với mỗi tập con $B$ có kích thước $n - m$, ta chèn $m + 1$ với tần suất bằng nhau vào từng vị trí trong số $n - m$ vị trí của $B$, bên trong các hoán vị mà các ký hiệu $\infty$ của chúng nằm trong $B$.
- **b)** Sử dụng nguyên lý này để xây dựng các họ $F$ có kích thước cực tiểu.

**113.** [*M25*] Mặc dù các hoán vị theo cực tiểu chỉ được định nghĩa dựa trên phép toán lấy cực tiểu, một họ độc lập theo cực tiểu thực chất hóa ra cũng đồng thời độc lập theo cực đại (maxwise independent) — và thậm chí còn nhiều điều hơn thế nữa là đúng!

- **a)** Gọi $E$ là biến cố $a_i\pi < k$, $b\pi = k$, và $c_j\pi > k$, đối với các tập hợp rời nhau bất kỳ $\{a_1, \ldots, a_l\}, \{b\}, \{c_1, \ldots, c_r\} \subseteq \{1, \ldots, n\}$. Chứng minh rằng, nếu $\pi$ được chọn ngẫu nhiên từ một tập độc lập theo cực tiểu, thì $\Pr(E)$ bằng đúng xác suất để $E$ xảy ra khi $\pi$ được chọn ngẫu nhiên từ tập hợp tất cả các hoán vị. (Ví dụ, $\Pr(5\pi < 7, 2\pi = 7, 1\pi > 7, 8\pi > 7) = 6(n - 7)(n - 8)(n - 4)!/n!$, bất cứ khi nào $n \ge 8$.)
- **b)** Hơn nữa, nếu $\{a_1, \ldots, a_k\} \subseteq \{1, \ldots, n\}$, xác suất để $a_j\pi$ là phần tử lớn thứ $r$ của $\{a_1\pi, \ldots, a_k\pi\}$ bằng $1/k$, bất cứ khi nào $1 \le j, r \le k$.

► **114.** [*M28*] (*"Định lý không điểm tổ hợp" — The combinatorial nullstellensatz.*) Giả sử $f(x_1, \ldots, x_n)$ là một đa thức trong đó hệ số của $x_1^{d_1}\ldots x_n^{d_n}$ khác không và mỗi số hạng có $\text{bậc} \le d_1 + \cdots + d_n$. Cho trước các tập con $S_1, \ldots, S_n$ của trường hệ số, với $|S_j| > d_j$ cho $1 \le j \le n$, chọn $X_1, \ldots, X_n$ độc lập và phân phối đều, với mỗi $X_j \in S_j$. Chứng minh rằng
$$\Pr(f(X_1, \ldots, X_n) \ne 0) \ge \frac{|S_1| + \cdots + |S_n| - (d_1 + \cdots + d_n + n) + 1}{|S_1|\ldots|S_n|}.$$
*Gợi ý:* Xem bài tập 4.6.1–16.

**115.** [*M21*] Chứng minh rằng một lưới $m \times n$ không thể được phủ kín bởi $p$ đường thẳng ngang, $q$ đường thẳng đứng, $r$ đường chéo có hệ số góc $+1$, và $r$ đường chéo có hệ số góc $-1$, nếu $m = p + 2\lfloor r/2 \rfloor + 1$ và $n = q + 2\lceil r/2 \rceil + 1$. *Gợi ý:* Áp dụng bài tập 114 cho một đa thức $f(x, y)$ thích hợp.

<!-- [Vol. 4B | Book Page 24 | PDF Page 44] -->
<a id="page-24"></a>

**116.** [*HM25*] Sử dụng bài tập 114 để chứng minh rằng, nếu $p$ là số nguyên tố, bất kỳ đa đồ thị $G$ nào trên $n$ đỉnh có nhiều hơn $(p - 1)n$ cạnh đều chứa một đồ thị con khác rỗng mà trong đó bậc của mọi đỉnh đều là một bội số của $p$. (Nói riêng, nếu mỗi đỉnh của $G$ có ít hơn $2p$ đỉnh kề, thì $G$ chứa một đồ thị con $p$-chính quy. Một khuyên từ $v$ tới chính nó cộng thêm hai vào bậc của $v$.) *Gợi ý:* Hãy để đa thức chứa một biến $x_e$ cho mỗi cạnh $e$ của $G$.

► **117.** [*HM25*] Giả sử $X$ có phân phối nhị thức $B_n(p)$, sao cho $\Pr(X = k) = \binom{n}{k}p^k(1 - p)^{n-k}$ với $0 \le k \le n$. Chứng minh rằng $X \bmod m$ có phân phối xấp xỉ đều:
$$\left|\Pr(X \bmod m = r) - \frac{1}{m}\right| < \frac{2}{m} \sum_{j=1}^\infty e^{-8p(1-p)j^2n/m^2}, \quad \text{với } 0 \le r < m.$$

**118.** [*M20*] Sử dụng nguyên lý mômen thứ hai để chứng minh *bất đẳng thức Paley–Zygmund*
$$\Pr(X \ge x) \ge \frac{(\operatorname{E}X - x)^2}{\operatorname{E}X^2}, \quad \text{nếu } 0 \le x \le \operatorname{E}X.$$

**119.** [*HM24*] Giả sử $x$ là một giá trị cố định thuộc $[0\,..\,1]$. Chứng minh rằng, nếu ta chọn một cách độc lập và phân phối đều $U \in [0\,..\,x]$, $V \in [x\,..\,1]$, $W \in [0\,..\,1]$, thì trung vị $\langle UVW \rangle$ có phân phối đều trong $[\min(U, V, W)\,..\,\max(U, V, W)]$.

**120.** [*M20*] Xét các cây tìm kiếm nhị phân ngẫu nhiên $T_n$ thu được bằng cách lần lượt chèn các biến ngẫu nhiên phân phối đều độc lập $U_1, U_2, \ldots$ vào một cây ban đầu rỗng. Gọi $T_{nk}$ là số lượng nút ngoài ở mức $k$, và định nghĩa $T_n(z) = \sum_{k=0}^\infty T_{nk} z^k / (n + 1)$. Chứng minh rằng $Z_n = T_n(z)/g_{n+1}(z)$ là một martingale, trong đó $g_n(z) = (2z + n - 2)(2z + n - 3)\ldots(2z)/n!$ là hàm sinh cho chi phí của phép chèn thứ $n$ (bài tập 6.2.2–6).

► **121.** [*M26*] Giả sử $X$ và $Y$ là các biến ngẫu nhiên có phân phối $\Pr(X = t) = x(t)$ và $\Pr(Y = t) = y(t)$. Tỷ số $\rho(t) = y(t)/x(t)$, vốn có thể bằng vô cùng, được gọi là mật độ xác suất của $Y$ đối với $X$. Ta định nghĩa *entropy tương đối của $X$ đối với $Y$*, còn được gọi là *phân kỳ Kullback–Leibler của $X$ từ $Y$*, bởi các công thức
$$D(y\|x) = \operatorname{E}(\rho(X)\lg \rho(X)) = \operatorname{E}\lg \rho(Y) = \sum_t y(t)\lg \frac{y(t)}{x(t)},$$
với $0\lg 0$ và $0\lg(0/0)$ được hiểu là bằng $0$. Xét theo trực giác, nó có thể được xem như số lượng bit thông tin bị mất đi khi $X$ được dùng để xấp xỉ $Y$.

- **a)** Giả sử $X$ là một viên xúc xắc sáu mặt ngẫu nhiên có phân phối đều, nhưng $Y$ là một viên xúc xắc "bị gắn chì" mà trong đó $\Pr(Y = \boxed{\cdot}) = \frac{1}{5}$ và $\Pr(Y = \boxed{:::}) = \frac{2}{15}$, thay vì $\frac{1}{6}$. Hãy tính $D(y\|x)$ và $D(x\|y)$.
- **b)** Chứng minh rằng $D(y\|x) \ge 0$. Khi nào thì nó bằng không?
- **c)** Nếu $p = \Pr(X \in T)$ và $q = \Pr(Y \in T)$, hãy chỉ ra rằng $\operatorname{E}(\lg \rho(Y) \mid Y \in T) \ge \lg(q/p)$.
- **d)** Giả sử $x(t) = 1/m$ với mọi $t$ trong một tập hợp $S$ gồm $m$ phần tử, và $y(t) \ne 0$ chỉ khi $t \in S$. Hãy biểu diễn $D(y\|x)$ theo *entropy* $H_Y = \operatorname{E}\lg(1/Y)$ (xem Phương trình 6.2.2–(18)).
- **e)** Đặt $Z(u, v) = \Pr(X = u \text{ và } Y = v)$ khi $X$ và $Y$ có một phân phối đồng thời bất kỳ, và gọi $W(u, v)$ là cùng xác suất đó dưới giả định rằng $X$ và $Y$ độc lập. *Entropy đồng thời* (joint entropy) $H_{X,Y}$ được định nghĩa là $H_Z$, và *thông tin tương hỗ* (mutual information) $I_{X,Y}$ được định nghĩa là $D(z\|w)$. Chứng minh rằng $H_W = H_X + H_Y$ và $I_{X,Y} = H_W - H_Z$. (Hệ quả là $H_{X,Y} \le H_X + H_Y$, và $I_{X,Y}$ đo lường lượng chênh lệch đó.)
- **f)** Đặt $H_{X \mid Y} = H_X - I_{X,Y} = H_{X,Y} - H_Y = \sum_t y(t) H_{X \mid t}$ là độ bất định trung bình của $X$, tính bằng bit, sau khi $Y$ đã được tiết lộ. Chứng minh rằng $H_{X \mid (Y,Z)} \le H_{X \mid Y}$.

**122.** [*HM24*] Tiếp tục bài tập 121, hãy tính $D(y\|x)$ và $D(x\|y)$ khi

- **a)** $x(t) = 1/2^{t+1}$ và $y(t) = 3^t/4^{t+1}$ với $t = 0, 1, 2, \ldots\,$;
- **b)** $x(t) = e^{-np}(np)^t/t!$ và $y(t) = \binom{n}{t}p^t(1 - p)^{n-t}$, với $t \ge 0$ và $0 < p < 1$. (Đưa ra các câu trả lời tiệm cận với sai số tuyệt đối $O(1/n)$, cho $p$ cố định khi $n \to \infty$.)

<!-- [Vol. 4B | Book Page 25 | PDF Page 45] -->
<a id="page-25"></a>

► **123.** [*M20*] Giả sử $X$ và $Y$ như trong bài tập 121. Biến ngẫu nhiên $Z = A\text{? } Y\text{: } X$ hoặc có phân phối $x(t)$ hoặc có phân phối $y(t)$, nhưng ta không biết $A$ đúng hay sai. Nếu ta tin rằng giả thuyết $Z = Y$ đúng với xác suất *tiên nghiệm* (a priori) $\Pr(A) = p_k$, ta giả sử rằng $z_k(t) = \Pr_k(Z = t) = p_k x(t) + (1 - p_k)y(t)$. Nhưng sau khi nhìn thấy một giá trị mới của $Z$, giả sử $Z = Z_k$, ta sẽ tin vào giả thuyết đó với xác suất *hậu nghiệm* (a posteriori) $p_{k+1} = \Pr(A \mid Z_k)$. Hãy chỉ ra rằng $D(y\|x)$ là "lượng thông tin thu được" theo kỳ vọng, $\lg(p_{k+1}/(1 - p_{k+1})) - \lg(p_k/(1 - p_k))$, được lấy trung bình theo phân phối của $Y$.

**124.** [*HM22*] (*Lấy mẫu theo tầm quan trọng — Importance sampling.*) Trong bối cảnh của bài tập 121, ta có $\operatorname{E}f(Y) = \operatorname{E}(\rho(X)f(X))$ đối với một hàm $f$ bất kỳ; như vậy $\rho(t)$ đo lường "tầm quan trọng" của giá trị-$X$ $t$ đối với giá trị-$Y$ $t$. Nhiều tình huống nảy sinh khi việc sinh các biến ngẫu nhiên có phân phối xấp xỉ $x(t)$ thì rất dễ, nhưng việc sinh chúng với phân phối chính xác $y(t)$ lại rất khó. Trong những trường hợp như vậy, ta có thể ước lượng giá trị trung bình $E(f) = \operatorname{E}f(Y)$ bằng cách tính $E_n(f) = (\rho(X_1)f(X_1) + \cdots + \rho(X_n)f(X_n))/n$, trong đó các $X_j$ là các biến ngẫu nhiên độc lập, mỗi biến có phân phối $x(t)$.

Đặt $n = c^4 2^{D(y\|x)}$. Chứng minh rằng nếu $c > 1$, ước lượng $E_n$ này là tương đối chính xác:
$$|E(f) - E_n(f)| \le \|f\|\bigl(1/c + 2\sqrt{\Delta_c}\bigr), \qquad \text{trong đó } \Delta_c = \Pr(\rho(Y) > c^2 2^{D(y\|x)}).$$
(Ở đây $\|f\|$ biểu thị $(\operatorname{E}f(Y)^2)^{1/2}$.) Mặt khác nếu $c < 1$ thì ước lượng này rất kém:
$$\Pr(E_n(1) \ge a) \le c^2 + (1 - \Delta_c)/a, \qquad \text{với } 0 < a < 1,$$
Ở đây '$1$' biểu thị hàm hằng $f(y) = 1$ (do đó $E(1) = 1$).

► **125.** [*M28*] Giả sử $\langle a_n \rangle = a_0, a_1, a_2, \ldots$ là một dãy các số không âm không có "các số không nội tại" (không có các chỉ số $i < j < k$ sao cho $a_i > 0$, $a_j = 0$, $a_k > 0$). Ta gọi nó là *lồi-log* (log-convex) nếu $a_n^2 \le a_{n-1}a_{n+1}$ với mọi $n \ge 1$, và *lõm-log* (log-concave) nếu $a_n^2 \ge a_{n-1}a_{n+1}$ với mọi $n \ge 1$.

- **a)** Những dãy nào vừa lồi-log vừa lõm-log?
- **b)** Nếu $\langle a_n \rangle$ lồi-log hoặc lõm-log, thì "phép dịch trái" của nó $\langle a_{n+1} \rangle = a_1, a_2, a_3, \ldots$ cũng vậy. Có thể nói gì về "phép dịch phải" $\langle a_{n-1} \rangle = c, a_0, a_1, \ldots$, cho trước $c$?
- **c)** Chứng minh rằng một dãy lõm-log có $a_m a_n \ge a_{m-1}a_{n+1}$ bất cứ khi nào $1 \le m \le n$.
- **d)** Nếu $\langle a_n \rangle$ và $\langle b_n \rangle$ lồi-log, hãy chỉ ra rằng $\langle a_n + b_n \rangle$ cũng lồi-log.
- **e)** Nếu $\langle a_n \rangle$ và $\langle b_n \rangle$ lồi-log, hãy chỉ ra rằng $\bigl\langle \sum_k \binom{n}{k} a_k b_{n-k} \bigr\rangle$ cũng lồi-log.
- **f)** Nếu $\langle a_n \rangle$ và $\langle b_n \rangle$ lõm-log, thì $\bigl\langle \sum_k a_k b_{n-k} \bigr\rangle$ có lõm-log không?
- **g)** Nếu $\langle a_n \rangle$ và $\langle b_n \rangle$ lõm-log, thì $\bigl\langle \sum_k \binom{n}{k} a_k b_{n-k} \bigr\rangle$ có lõm-log không?

**126.** [*HM22*] Giả sử $X_1, \ldots, X_n$ là các biến ngẫu nhiên nhị phân độc lập với $\operatorname{E}X_k = m/n$ cho mọi $k$, trong đó $0 \le m \le n$. Chứng minh rằng $\Pr(X_1 + \cdots + X_n = m) = \Omega(n^{-1/2})$.

**127.** [*HM30*] Ta nói rằng một vectơ nhị phân $x = x_1\ldots x_n$ là *thưa* (sparse) nếu $\nu x \le \theta n$, trong đó $\theta$ là một tham số ngưỡng cho trước, $0 < \theta < \frac{1}{2}$. Gọi $S(n, \theta)$ là số lượng các vectơ thưa.

- **a)** Chứng minh rằng $S(n, \theta) \le 2^{H(\theta)n}$, trong đó $H$ biểu thị entropy.
- **b)** Mặt khác, $S(n, \theta)$ cũng là $\Omega(2^{H(\theta)n}/\sqrt{n})$.
- **c)** Giả sử $X'$ và $X''$ là các vectơ thưa độc lập và có phân phối đều, và gọi $x$ là một vectơ nhị phân bất kỳ, tất cả đều có độ dài $n$. Chứng minh rằng $x \oplus X' \oplus X''$ hoàn toàn chắc chắn (q.s.) không thưa. [*Gợi ý:* Cả $X'$ và $X''$ đều q.s. có xấp xỉ $\theta n$ bit $1$. Hơn nữa có thể sử dụng bài tập 126 để giả vờ rằng các bit riêng lẻ của $x \oplus X' \oplus X''$ là độc lập.]

► **128.** [*HM26*] Xét $n$ bộ xử lý độc lập đang cạnh tranh để truy cập vào một cơ sở dữ liệu dùng chung. Chúng hoàn toàn không có khả năng giao tiếp với nhau, vì vậy chúng đồng ý áp dụng giao thức sau đây: Trong mỗi đơn vị thời gian, được gọi là một "vòng" (round), mỗi bộ xử lý độc lập sinh ra một biến ngẫu nhiên phân phối đều $U$ và "ping" cơ sở

<!-- [Vol. 4B | Book Page 26 | PDF Page 46] -->
<a id="page-26"></a>

dữ liệu (thử truy cập) nếu $U < 1/n$. Nếu có đúng một bộ xử lý ping, nỗ lực của nó thành công; ngược lại *không ai* giành được quyền truy cập trong suốt vòng đó.

- **a)** Xác suất để có một bộ xử lý nào đó ping thành công, trong một vòng cho trước, là bao nhiêu?
- **b)** Trung bình một bộ xử lý cụ thể phải đợi bao nhiêu vòng trước khi thành công? (Đưa ra một câu trả lời tiệm cận, chính xác đến $O(1/n)$.)
- **c)** Giả sử $\epsilon$ là một hằng số dương bất kỳ. Chứng minh rằng các bộ xử lý hầu như chắc chắn (a.s.) sẽ đều có ít nhất một lần thành công trong suốt $(1 + \epsilon)en\ln n$ vòng đầu tiên. *Gợi ý:* Xem bài tập 3.3.2–10.
- **d)** Nhưng hãy chứng minh thêm rằng chúng hầu như chắc chắn (a.s.) sẽ *không* thể tất cả đều thành công trong suốt $(1 - \epsilon)en\ln n$ vòng.

**129.** [*HM28*] (*Tính tổng hữu tỉ tổng quát.*) Đặt $r(x) = p(x)/q(x)$, trong đó $p$ và $q$ là các đa thức, $\deg(q) \ge \deg(p) + 2$, và $q$ không có nghiệm nguyên. Chứng minh rằng
$$\sum_{k=-\infty}^\infty \frac{p(k)}{q(k)} = -\pi \sum_{j=1}^t \bigl(\text{Thặng dư của } r(z)\cot \pi z \text{ tại } z_j\bigr),$$
trong đó $z_1, \ldots, z_t$ là các nghiệm của $q$. *Gợi ý:* Hãy chỉ ra rằng $\frac{1}{2\pi i}\oint r(z)\cot \pi z\,dz = O(1/M)$, khi tích phân được lấy dọc theo đường đi hình vuông mà trên đó $\max(|\Re z|, |\Im z|) = M + \frac{1}{2}$.

Sử dụng phương pháp này để tính giá trị các tổng sau đây dưới "dạng đóng":
$$\sum_{k=-\infty}^\infty \frac{1}{(2k - 1)^2}; \quad \sum_{k=-\infty}^\infty \frac{1}{k^2 + 1}; \quad \sum_{k=-\infty}^\infty \frac{1}{k^2 + k + 1}; \quad \sum_{k=-\infty}^\infty \frac{1}{(k^2 + k + 1)(2k - 1)}.$$

**130.** [*HM30*] Nhiều phân phối xác suất phát sinh trong các ứng dụng máy tính hiện đại có "đuôi nặng" (heavy tails), trái ngược với các đường cong hình chuông tập trung gần giá trị kỳ vọng. Ví dụ đơn giản nhất và hữu ích nhất — mặc dù nó cũng hơi nghịch lý — là *phân phối Cauchy*, được định nghĩa bởi
$$\Pr(X \le x) = \frac{1}{\pi}\int_{-\infty}^x \frac{dt}{1 + t^2}.$$

- **a)** Nếu $X$ là một biến ngẫu nhiên Cauchy, thì $\operatorname{E}X$ và $\operatorname{E}X^2$ bằng bao nhiêu?
- **b)** $\Pr(|X| \le 1)$, $\Pr(|X| \le \sqrt{3}\,)$, và $\Pr(|X| \le 2 + \sqrt{3}\,)$ bằng bao nhiêu?
- **c)** Nếu $U$ là một biến ngẫu nhiên phân phối đều trên $[0, 1)$, hãy chỉ ra rằng $\tan(\pi(U - 1/2))$ là một biến ngẫu nhiên Cauchy.
- **d)** Hãy đề xuất những cách khác để sinh các biến ngẫu nhiên Cauchy.
- **e)** Đặt $Z = pX + qY$ trong đó $X$ và $Y$ là các biến ngẫu nhiên Cauchy độc lập và $p + q = 1$, $p, q > 0$. Chứng minh rằng $Z$ có phân phối Cauchy.
- **f)** Giả sử $X = (X_1, \ldots, X_n)$ là một vectơ gồm $n$ biến ngẫu nhiên Cauchy độc lập, và gọi $c = (c_1, \ldots, c_n)$ là một vectơ bất kỳ gồm các số thực. Phân phối của tích vô hướng $c \cdot X = (c_1X_1 + \cdots + c_nX_n)$ là gì?
- **g)** "Hàm đặc trưng" (characteristic function) $\operatorname{E}e^{itX}$ bằng bao nhiêu, khi $X$ là một biến ngẫu nhiên Cauchy?

**131.** [*HM30*] Một tương tự nhận giá trị nguyên của các biến ngẫu nhiên Cauchy, mà ta sẽ gọi là "phân phối iCauchy" cho thuận tiện, có $\Pr(X = n) = c/(1 + n^2)$ với $-\infty < n < \infty$.

- **a)** Hằng số $c$ nào làm cho nó trở thành một phân phối xác suất hợp lệ?
- **b)** Hãy so sánh phân phối của $X + Y$ với phân phối của $2Z$, khi $X$, $Y$, và $Z$ là các biến ngẫu nhiên iCauchy độc lập.

► **132.** [*HM26*] Chọn $n$ quả bóng từ một chiếc bình chứa $N$ quả bóng, trong đó có $K$ quả bóng màu xanh lá cây.

- **a)** Xác suất $p_k$ để có đúng $k$ quả bóng màu xanh lá cây được chọn là bao nhiêu?
- **b)** Kỳ vọng, các yếu vị (modes), và phương sai là bao nhiêu? (Một *yếu vị* — mode — trong một phân phối xác suất là một giá trị của $k$ đạt cực đại địa phương: $p_{k-1} \le p_k \ge p_{k+1}$ và $p_k > 0$.)

<!-- [Vol. 4B | Book Page 27 | PDF Page 47] -->
<a id="page-27"></a>

- **c)** Đặt $X_j = [\text{quả bóng thứ } j \text{ có màu xanh lá cây}]$, sao cho $p_k = \Pr(X_1 + \cdots + X_n = k)$. Hãy sử dụng một martingale Doob để thiết lập một cận trên nhỏ theo hàm mũ cho xác suất đuôi $\Pr(X_1 + \cdots + X_n \ge nK/N + x)$.

**133.** [*M25*] Ta gọi $t$ hàng của một ma trận nhị phân là *bị đập vỡ* (shattered) nếu tất cả $2^t$ cột khả dĩ đều xuất hiện.

- **a)** Chứng minh rằng bất kỳ ma trận nhị phân nào có $m$ hàng và nhiều hơn $f(m, t) = \binom{m}{0} + \binom{m}{1} + \cdots + \binom{m}{t-1}$ cột phân biệt đều chứa $t$ hàng bị đập vỡ.
- **b)** Hãy xây dựng một ma trận có $m$ hàng và $f(m, t)$ cột phân biệt, trong đó không có $t$ hàng nào bị đập vỡ.

**134.** [*HM28*] (V. N. Vapnik và A. Ya. Chervonenkis, 1971.) Nhiều biến cố khác nhau $\mathcal{A} = \{A_1, \ldots, A_n\}$, vốn phụ thuộc lẫn nhau theo những cách phức tạp, có thể được quan tâm cùng một lúc, và chúng ta thường muốn tìm hiểu xác suất $p_j = \Pr(A_j)$ của chúng bằng cách quan sát một mẫu đủ lớn. Nếu $\mathcal{X} = \{X_1, \ldots, X_m\}$ là một tập con của không gian xác suất $\Omega$, xác suất lấy mẫu $\mathcal{X}$ (có hoàn lại) là $\Pr(X_1)\ldots\Pr(X_m)$.

Xét ma trận nhị phân ngẫu nhiên $m \times n$ có các phần tử là $X_{ij} = [X_i \in A_j] = [\text{biến cố sơ cấp } X_i \text{ là một thực thể của } A_j]$. Xác suất thực nghiệm $\widehat{P}_j(\mathcal{X})$ dựa trên mẫu $\mathcal{X}$ khi đó là $M_j(\mathcal{X})/m$, trong đó $M_j(\mathcal{X}) = X_{1j} + \cdots + X_{mj}$, với $1 \le j \le n$.

Đặt $E_j(\mathcal{X}) = |\widehat{P}_j(\mathcal{X}) - p_j|$ là độ chênh lệch giữa xác suất thực nghiệm và xác suất thực tế. Ta hy vọng rằng *sai số lấy mẫu đều* (uniform sampling error) $E(\mathcal{X}) = \max_{1\le j\le n} E_j(\mathcal{X})$ là nhỏ.

- **a)** Với mọi $\epsilon > 0$ và $1 \le j \le n$, hãy chứng minh rằng $\Pr(E_j(\mathcal{X}) > \epsilon) \le 1/(4\epsilon^2 m)$.
- **b)** Cho trước các mẫu kích thước $m$ độc lập $\mathcal{X}$ và $\mathcal{X}'$, đặt $\widehat{E}_j(\mathcal{X}, \mathcal{X}') = |\widehat{P}_j(\mathcal{X}) - \widehat{P}_j(\mathcal{X}')|$. Chứng minh rằng $\Pr(\widehat{E}_j(\mathcal{X}, \mathcal{X}') > \epsilon) < 2e^{-2\epsilon^2 m}$. *Gợi ý:* Xem bài tập 132.
- **c)** Gọi $\Delta_m(\mathcal{A})$ là số lượng tối đa các cột phân biệt có thể xuất hiện trong bất kỳ ma trận nhị phân $m \times n$ nào thu được từ các mẫu $\mathcal{X}$ có kích thước $m$. Nếu $m \ge 2/\epsilon^2$, hãy sử dụng câu (a) và (b) để chứng minh rằng $\Pr(E(\mathcal{X}) > \epsilon) \le 4\Delta_{2m}(\mathcal{A})e^{-\epsilon^2 m/8}$.

[*Lưu ý:* Giá trị lớn nhất $d$ sao cho $d$ biến cố sơ cấp của $\Omega$ có thể bị đập vỡ bởi các biến cố của $\mathcal{A}$ được gọi là số chiều Vapnik–Chervonenkis (VC dimension) của $\mathcal{A}$. Bài tập 133 chỉ ra rằng $\Delta_m(\mathcal{A})$ có mức tăng trưởng đa thức bậc $d$.]

**135.** [*HM30*] (*Hoán vị Baxter.*) Giả sử $P = p_1\ldots p_n$ là một hoán vị của $\{1, \ldots, n\}$, và gọi $P^- = q_1\ldots q_n$ là hoán vị ngược của nó. Các hoán vị này được gọi là hoán vị Baxter khi và chỉ khi không có các chỉ số $k$ và $l$ với $0 < k, l < n$ sao cho hoặc ($p_k < l$ và $p_{k+1} > l$ và $q_l > k$ và $q_{l+1} < k$) hoặc ($q_k < l$ và $q_{k+1} > l$ và $p_l > k$ và $p_{l+1} < k$).

Đâu là một cách tốt để đếm số lượng $b_n$ các hoán vị Baxter gồm $n$ phần tử?

**136.** [*HM20*] Đặt $f(x) = [x > 0]x\ln x$ là hàm lồi nền tảng làm cơ sở cho các công thức về entropy. Chứng minh hoặc bác bỏ: Nếu $0 \le x \le y \le 1$ thì $|f(y) - f(x)| \le |f(y - x)|$.

**137.** [*HM31*] *Trung vị* (median) của một biến ngẫu nhiên nhận giá trị thực $X$ là một giá trị $m$ thỏa mãn $\Pr(X \le m) \ge \frac{1}{2}$ và $\Pr(X \ge m) \ge \frac{1}{2}$. Ví dụ, nếu $X$ là một biến ngẫu nhiên nhị phân với $\operatorname{E}X = p$, thì $1$ là một trung vị $\iff p \ge \frac{1}{2}$; $0$ là một trung vị $\iff p \le \frac{1}{2}$; và một giá trị $m$ nằm giữa $0$ và $1$ là một trung vị $\iff p = \frac{1}{2}$. Gọi $\operatorname{med}X$ là tập hợp tất cả các trung vị của $X$.

- **a)** Chứng minh rằng $\operatorname{med}X$ luôn là một đoạn đóng $[\underline{m}\,..\,\overline{m}]$, đối với các số thực $\underline{m} \le \overline{m}$ nào đó.
- **b)** Nếu $\underline{m} < \overline{m}$, thì $\Pr(X \le \underline{m}) = \Pr(X \ge \overline{m}) = \frac{1}{2}$. (Xét rời rạc, $X$ không bao giờ thực sự *bằng* bất kỳ giá trị nào của $\operatorname{med}X$ ngoại trừ hai phần tử biên $\underline{m}$ và $\overline{m}$.)
- **c)** Đúng hay sai: Nếu $\Pr(X \in [x\,..\,y]) \ge \frac{1}{2}$ thì $[x\,..\,y] \supseteq \operatorname{med}X$.
- **d)** Giả sử rằng $\operatorname{E}|X - c|$ tồn tại với mọi $c$, hãy chỉ ra rằng $\operatorname{E}|X - m| = \min_c \operatorname{E}|X - c|$ khi và chỉ khi $m \in \operatorname{med}X$.
- **e)** Đúng hay sai: Nếu $\mu = \operatorname{E}X$ và $\sigma^2 = \operatorname{var}X$ và $m \in \operatorname{med}X$ thì $|\mu - m| \le \sigma$.
- **f)** Chứng minh một tương tự của bất đẳng thức Jensen: Nếu $f$ lồi với mọi giá trị thực của $x$, thì $f(\operatorname{med}X) \le \operatorname{med}f(X)$, giả sử rằng ta diễn giải công thức này một cách thỏa đáng trong những trường hợp khi $\operatorname{med}X$ và/hoặc $\operatorname{med}f(X)$ không duy nhất.

<!-- [Vol. 4B | Book Page 28 | PDF Page 48] -->
<a id="page-28"></a>

► **138.** [*M21*] (*Luật phương sai toàn phần.*) "Đồng nhất thức thực sự kỳ diệu" (12), vốn thường được gọi là luật kỳ vọng toàn phần, có một đối trọng thậm chí còn kỳ diệu hơn:
$$\operatorname{var}(X) = \operatorname{var}(\operatorname{E}(X \mid Y)) + \operatorname{E}(\operatorname{var}(X \mid Y)).$$
"Phương sai tổng thể của một biến ngẫu nhiên $X$ bằng phương sai của trung bình của nó cộng với trung bình của phương sai của nó, đối với bất kỳ biến ngẫu nhiên $Y$ nào khác." Hãy chứng minh điều đó.

► **139.** [*HM33*] (Frank Spitzer, 1956.) Một bước đi ngẫu nhiên được định nghĩa bởi $S_0 = 0$ và $S_n = S_{n-1} + X_n$ với $n > 0$, trong đó các biến ngẫu nhiên nhận giá trị nguyên $X_1, X_2, \ldots$ là độc lập và có cùng phân phối. Đặt $S_n^+ = \max(S_n, 0)$, $S_n^- = \max(-S_n, 0)$, $R_n = \max(S_0, S_1, \ldots, S_n)$, $R_n^+ = R_n - S_n$, và định nghĩa các hàm sinh
$$r_n(w, z) = \sum_{j,k} \Pr(R_n = j, R_n^+ = k)w^j z^k, \ \ s_n^+(z) = \sum_k \Pr(S_n^+ = k)z^k, \ \ s_n^-(z) = \sum_k \Pr(S_n^- = k)z^k.$$
Hãy chứng minh rằng ba đại lượng cơ bản này liên hệ với nhau qua công thức đáng kinh ngạc sau:
$$\sum_{n=0}^\infty r_n(w, z)t^n = \exp\biggl(\sum_{n=1}^\infty \bigl(s_n^+(w) + s_n^-(z) - 1\bigr)\frac{t^n}{n}\biggr).$$

► **140.** [*HM34*] (*Phân tích làm trơn — Smoothed analysis.*) Các thuật toán theo truyền thống thường được phân tích bằng cách nghiên cứu trường hợp xấu nhất hoặc trường hợp "trung bình" của chúng. Một sự dung hòa tuyệt đẹp giữa hai thái cực này đã được giới thiệu bởi D. A. Spielman và S.-H. Teng trong *JACM* **51** (2004), 385–463: Một đối thủ (adversary) thiết lập dữ liệu cho một trường hợp cụ thể nào đó, và dữ liệu này bị *nhiễu loạn* (perturbed) bởi một quá trình ngẫu nhiên nào đó. Sau đó ta phân tích thời gian chạy kỳ vọng khi thuật toán được áp dụng lên dữ liệu đã bị nhiễu loạn, lấy cực đại trên mọi trường hợp.

Mục đích của bài tập này là thực hiện một phép phân tích làm trơn cho Thuật toán 1.2.10M, thuật toán đầu tiên từng được phân tích trong bộ sách TAOCP: Cho trước một dãy $X = x_1\ldots x_n$ gồm các số phân biệt, gọi $\lambda(X)$ là số lượng các cực đại từ trái sang phải (left-to-right maxima), cụ thể là số lượng các chỉ số $k$ thỏa mãn $x_k > x_j$ với $1 \le j < k$. Khi $X$ là một hoán vị ngẫu nhiên, chúng ta đã chỉ ra trong Mục 1.2.10 rằng $\operatorname{E}\lambda(X) = H_n \approx \ln n$ và $\operatorname{var}\lambda(X) = H_n - H_n^{(2)}$. Mặt khác, $\lambda(X)$ có thể lớn tới mức bằng $n$.

Một số mô hình tự nhiên sẽ mang lại sự chuyển tiếp trơn tru giữa $\ln n$ và $n$, khi ta giả sử rằng một dãy tùy ý $\overline{X} = \bar{x}_1\ldots\bar{x}_n$ bị nhiễu loạn để tạo thành $X = x_1\ldots x_n$.

- **a)** Cho trước một hoán vị $\overline{X}$ của $\{1, \ldots, n\}$, đánh dấu mỗi $\bar{x}_k$ với xác suất $p$ (một cách độc lập); sau đó hoán vị đều các phần tử đã được đánh dấu để thu được $X$. $\operatorname{E}\lambda(X)$ bằng bao nhiêu khi $\overline{X} = 1\,2\ldots n$ (trường hợp duy nhất mà $\lambda(\overline{X}) = n$), và $0 < p < 1$ cố định?
- **b)** Tiếp tục câu (a), hãy khảo sát $\operatorname{E}\lambda(X)$ khi $\overline{X} = (n - m + 1)\ldots n\,1\ldots(n - m)$, $p = \frac{1}{2}$.
- **c)** Tiếp tục câu (a) và (b), hãy chỉ ra rằng $\operatorname{E}\lambda(X) = O\bigl(\sqrt{(n\log n)/p}\,\bigr)$ với mọi $\overline{X}$.
- **d)** Chỉ một phép đổi chỗ duy nhất trong mô hình (a) cũng có thể làm giảm $\lambda(X)$ từ $n$ xuống còn $1$! Vì vậy mô hình sau đây tốt hơn: Giả sử $0 \le \bar{x}_k \le 1$ với $1 \le k \le n$, và đặt $x_k \leftarrow \bar{x}_k + \delta_k$, trong đó $\delta_k$ ngẫu nhiên đều trong $[-\epsilon\,..\,\epsilon]$. Hãy chỉ ra rằng $\operatorname{E}\lambda(X)$ lớn nhất khi $\bar{x}_1 \le \cdots \le \bar{x}_n$.
- **e)** Tiếp tục câu (d), hãy chỉ ra rằng trong mô hình này ta có $\operatorname{E}\lambda(X) = O\bigl(\sqrt{n/\epsilon} + \log n\bigr)$.

**141.** [*M20*] (*Bất đẳng thức trung bình cộng và trung bình nhân.*) Khi $x_k, p_k > 0$, hãy chứng minh rằng
$$\frac{p_1x_1 + p_2x_2 + \cdots + p_nx_n}{p_1 + p_2 + \cdots + p_n} \ge (x_1^{p_1}x_2^{p_2}\ldots x_n^{p_n})^{1/(p_1 + p_2 + \cdots + p_n)}.$$
(Đối với các số nguyên $p_k$, đây là các giá trị trung bình của đa tập hợp $\{p_1 \cdot x_1, p_2 \cdot x_2, \ldots, p_n \cdot x_n\}$.)

<!-- [Vol. 4B | Book Page 29 | PDF Page 49] -->
<a id="page-29"></a>

► **142.** [*M30*] (L. J. Rogers, 1887.) Gọi $M_r = \operatorname{E}|X|^r$ là "mômen" tuyệt đối cấp $r$ của biến ngẫu nhiên $X$. (Nói riêng, $M_r = \infty$ nếu $r < 0$ và $\Pr(X = 0) > 0$.)

- **a)** Giả sử $q \le r \le s \le t$ và $q + t = r + s$. Đặt các giá trị của $(a_j, b_j, x_j, y_j)$ trong đồng nhất thức Binet, bài tập 1.2.3–30, thành $(p_j, p_j x_j^{s-q}, x_j^q, x_j^r)$, trong đó $p_1, p_2, \ldots$ là các xác suất có tổng bằng $1$. Bạn thu được bất đẳng thức nào liên quan đến $M_q, M_r, M_s, M_t$?
- **b)** Suy ra từ bài tập 141 rằng $M_q^{s-r} M_r^{q-s} M_s^{r-q} \ge 1$ khi $q < r < s$ và $M_r < \infty$. *Gợi ý:* Điều gì xảy ra khi $p_j$ và $x_j$ lần lượt được thay thế bởi $p_j x_j^r$ và $x_j^{s-r}$?
- **c)** Giả sử $p > 1$. Sử dụng sự kiện $M_{1/p} \le M_1^{1/p}$ để chứng minh *bất đẳng thức Hölder*:
  $$\sum_{k=1}^n a_k b_k \le \biggl(\sum_{k=1}^n a_k^p\biggr)^{\!1/p}\biggl(\sum_{k=1}^n b_k^q\biggr)^{\!1/q}, \quad \text{nếu } \frac{1}{p} + \frac{1}{q} = 1 \text{ và } a_k, b_k \ge 0.$$
- **d)** Hệ quả là $|\operatorname{E}XY| \le (\operatorname{E}|X|^p)^{1/p}(\operatorname{E}|Y|^q)^{1/q}$.

**143.** [*M22*] Với $p > 1$, hãy sử dụng bất đẳng thức Hölder để chứng minh *bất đẳng thức Minkowski*:
$$(\operatorname{E}|X + Y|^p)^{1/p} \le (\operatorname{E}|X|^p)^{1/p} + (\operatorname{E}|Y|^p)^{1/p}.$$

**144.** [*HM26*] Nếu $\operatorname{E}X$ tồn tại và hữu hạn, rõ ràng $\operatorname{E}(X - \operatorname{E}X) = 0$.

- **a)** Nếu $p \ge 1$ và $\operatorname{E}Y = 0$, thì $\operatorname{E}|X|^p \le \operatorname{E}|X + Y|^p$ khi $X$ và $Y$ độc lập.
- **b)** *Phép đối xứng hóa* (symmetrization) của một biến ngẫu nhiên $X$ là $X^{\text{sym}} = X^+ - X^-$, trong đó $X^+$ và $X^-$ là các biến ngẫu nhiên độc lập, mỗi biến có cùng phân phối với $X$. Chứng minh rằng $p \ge 1$ và $\operatorname{E}X = 0$ kéo theo $\operatorname{E}|X|^p \le \operatorname{E}|X^{\text{sym}}|^p$.
- **c)** Giả sử $X_1, \ldots, X_n$ là các biến ngẫu nhiên độc lập đối xứng quanh $0$, theo nghĩa là $\Pr(X_j = x) = \Pr(X_j = -x)$ với $1 \le j \le n$ và mọi $x$. Chứng minh rằng $\operatorname{E}|X_1|^p + \cdots + \operatorname{E}|X_n|^p \le \operatorname{E}|X_1 + \cdots + X_n|^p$, khi $p \ge 2$. *Gợi ý:* $|x|^p + |y|^p \le \frac{1}{2}(|x + y|^p + |x - y|^p)$.
- **d)** Bây giờ chỉ giả sử rằng $X_1, \ldots, X_n$ độc lập với $\operatorname{E}X_1 = \cdots = \operatorname{E}X_n = 0$. Chứng minh rằng $\operatorname{E}|X_1|^p + \cdots + \operatorname{E}|X_n|^p \le 2^p\operatorname{E}|X_1 + \cdots + X_n|^p$ với $p \ge 2$.

► **145.** [*M20*] (*Bất đẳng thức Khinchin.*) Giả sử $a_1, \ldots, a_n$ là các số thực và $X_1, \ldots, X_n$ là các dấu ngẫu nhiên: Một cách độc lập, mỗi $X_k$ có khả năng bằng $+1$ hoặc $-1$ ngang nhau. Chứng minh rằng
$$(a_1^2 + \cdots + a_n^2)^m \le \operatorname{E}\bigl((a_1X_1 + \cdots + a_nX_n)^{2m}\bigr) \le (2m - 1)!!\,(a_1^2 + \cdots + a_n^2)^m$$
với mọi số nguyên $m \ge 0$, trong đó $(2m - 1)!! = \prod_{k=1}^m (2k - 1)$ là một "bán giai thừa" (semifactorial).

**146.** [*M25*] (*Bất đẳng thức Marcinkiewicz và Zygmund.*) Giả sử $X_1, \ldots, X_n$ là các biến ngẫu nhiên độc lập, mỗi biến có kỳ vọng bằng $0$ nhưng có thể có các phân phối khác nhau. Khi đó
$$\frac{1}{2^{2m}}\operatorname{E}\biggl(\biggl(\sum_{k=1}^n X_k^2\biggr)^{\!m}\biggr) \le \operatorname{E}\biggl(\biggl(\sum_{k=1}^n X_k\biggr)^{\!2m}\biggr) \le 2^{2m}(2m - 1)!!\operatorname{E}\biggl(\biggl(\sum_{k=1}^n X_k^2\biggr)^{\!m}\biggr).$$

**147.** [*M34*] (*Bất đẳng thức Rosenthal.*) Dưới các giả định của bài tập 146,
$$\frac{1}{2^{2m}}B \le \operatorname{E}\biggl(\biggl(\sum_{k=1}^n X_k\biggr)^{\!2m}\biggr) \le 2^{m^2+2m}(2m - 1)!!\,B, \quad B = \max\biggl(\sum_{k=1}^n \operatorname{E}X_k^{2m},\, \biggl(\sum_{k=1}^n \operatorname{E}X_k^2\biggr)^{\!m}\biggr).$$

> *Mỗi người phải tự mình phán xét giữa những xác suất mơ hồ xung đột nhau.*
> — CHARLES DARWIN, thư gửi N. A. von Mengden (ngày 5 tháng 6 năm 1879)
