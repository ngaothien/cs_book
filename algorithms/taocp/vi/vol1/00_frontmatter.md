<!-- [Vol. 1 | Book Page i | PDF Page 1] -->

# NGHỆ THUẬT LẬP TRÌNH MÁY TÍNH (THE ART OF COMPUTER PROGRAMMING)

**TÁC PHẨM KINH ĐIỂN**  
**ĐƯỢC CẬP NHẬT VÀ HIỆU ĐÍNH MỚI**

## TẬP 1: Các Thuật Toán Cơ Bản (Fundamental Algorithms)
### Ấn bản lần thứ ba (Third Edition)

**DONALD E. KNUTH**

---

<!-- [Vol. 1 | Book Page ii | PDF Page 2] -->

**DONALD E. KNUTH** *Đại học Stanford (Stanford University)*

**ADDISON–WESLEY**  
**Một thương hiệu xuất bản của Addison Wesley Longman, Inc.**

---

<!-- [Vol. 1 | Book Page iii | PDF Page 3] -->

Tập 1 / **Các Thuật Toán Cơ Bản (Fundamental Algorithms)**

# NGHỆ THUẬT LẬP TRÌNH MÁY TÍNH (THE ART OF COMPUTER PROGRAMMING)
## ẤN BẢN LẦN THỨ BA (THIRD EDITION)

Reading, Massachusetts $\cdot$ Harlow, England $\cdot$ Menlo Park, California  
Berkeley, California $\cdot$ Don Mills, Ontario $\cdot$ Sydney  
Bonn $\cdot$ Amsterdam $\cdot$ Tokyo $\cdot$ Mexico City

---

<!-- [Vol. 1 | Book Page iv | PDF Page 4] -->

$\TeX$ là nhãn hiệu thương mại của Hiệp hội Toán học Hoa Kỳ (American Mathematical Society)  
`METAFONT` là nhãn hiệu thương mại của Addison–Wesley

**Dữ liệu Biên mục Xuất bản của Thư viện Quốc hội Hoa Kỳ (Library of Congress Cataloging-in-Publication Data)**

```text
Knuth, Donald Ervin, 1938-
  The art of computer programming : fundamental algorithms / Donald
Ervin Knuth. -- 3rd ed.
  xx,650 p.  24 cm.
  Includes bibliographical references and index.
  ISBN 0-201-89683-4
  1. Electronic digital computers--Programming.  2. Computer
algorithms.   I. Title.
QA76.6.K64  1997
005.1--dc21                                                97-2147
                                                               CIP
```

Trang mạng `http://www-cs-faculty.stanford.edu/~knuth/taocp.html` chứa thông tin cập nhật hiện tại về cuốn sách này và các cuốn sách liên quan.

Bản quyền © 1997 bởi Addison Wesley Longman

Mọi quyền được bảo lưu. Không một phần nào của ấn phẩm này được phép sao chép, lưu trữ trong hệ thống truy xuất, hoặc truyền tải dưới bất kỳ hình thức nào hay bằng bất kỳ phương tiện nào — điện tử, cơ học, chụp ảnh, ghi âm, hoặc cách khác — mà không có sự đồng ý trước bằng văn bản của nhà xuất bản. In tại Hợp chủng quốc Hoa Kỳ. Xuất bản đồng thời tại Canada.

ISBN 0-201-89683-4  
Văn bản được in trên giấy không chứa axit  
1 2 3 4 5 6 7 8 9 MA 00999897  
Lần in thứ nhất, tháng 5 năm 1997

---

<!-- [Vol. 1 | Book Page v | PDF Page 5] -->

## LỜI TỰA (PREFACE)

> *Đây là cuốn sách của bạn, cuốn sách mà hàng ngàn bức thư của các bạn đã yêu cầu chúng tôi xuất bản. Chúng tôi đã mất nhiều năm trời để thực hiện, kiểm tra đi kiểm tra lại vô số công thức nhằm mang đến cho bạn chỉ những gì tốt nhất, thú vị nhất và hoàn hảo nhất. Giờ đây chúng tôi có thể khẳng định không chút nghi ngờ rằng từng công thức một, nếu bạn làm theo hướng dẫn từng chữ, sẽ thành công mỹ mãn với bạn hệt như với chúng tôi, ngay cả khi bạn chưa từng nấu ăn bao giờ.*
> — *McCall's Cookbook* (1963)

QUÁ TRÌNH chuẩn bị các chương trình cho một máy tính số đặc biệt cuốn hút, không chỉ vì nó có thể mang lại giá trị lớn về mặt kinh tế và khoa học, mà còn vì nó có thể là một trải nghiệm thẩm mỹ giống hệt như sáng tác thơ ca hay âm nhạc. Cuốn sách này là tập đầu tiên của một bộ sách gồm nhiều tập được thiết kế nhằm rèn luyện cho người đọc những kỹ năng đa dạng tạo nên nghề của một người lập trình.

Các chương tiếp theo *không* nhằm đóng vai trò như một tài liệu nhập môn về lập trình máy tính; người đọc được giả định là đã có một số kinh nghiệm từ trước. Các điều kiện tiên quyết thực ra rất đơn giản, nhưng một người mới bắt đầu cần có thời gian và thực hành để hiểu được khái niệm về máy tính số. Người đọc cần trang bị:

a) Một số hình dung về cách hoạt động của máy tính số chương trình lưu trữ (*stored-program digital computer*); không nhất thiết phải là phần điện tử, mà là cách thức các lệnh được lưu giữ trong bộ nhớ của máy và được thực thi kế tiếp nhau.
b) Khả năng diễn đạt lời giải của các bài toán thành những mệnh lệnh tường minh đến mức một chiếc máy tính có thể "hiểu" được chúng. (Những cỗ máy này không có lương tri thông thường; chúng làm chính xác những gì được bảo, không hơn và không kém. Thực tế này là khái niệm khó nắm bắt nhất khi một người mới bắt đầu tập sử dụng máy tính.)
c) Một số kiến thức về các kỹ thuật máy tính sơ đẳng nhất, chẳng hạn như vòng lặp (*looping* — thực hiện lặp đi lặp lại một tập hợp các lệnh), việc sử dụng các chương trình con (*subroutines*), và việc sử dụng các biến có chỉ mục (*indexed variables*).
d) Một chút hiểu biết về các thuật ngữ chuyên môn máy tính thông dụng — "bộ nhớ" (*memory*), "thanh ghi" (*registers*), "bit" (*bits*), "dấu phẩy động" (*floating point*), "tràn số" (*overflow*), "phần mềm" (*software*). Hầu hết các từ không được định nghĩa trong văn bản chính đều được giải nghĩa ngắn gọn trong bảng chỉ mục ở cuối mỗi tập.

Bốn điều kiện tiên quyết này có lẽ có thể tóm gọn lại thành một yêu cầu duy nhất là người đọc cần phải từng tự viết và kiểm thử ít nhất khoảng bốn chương trình trên ít nhất một hệ máy tính.

Tôi đã cố gắng viết bộ sách này theo cách có thể đáp ứng nhiều nhu cầu khác nhau. Trước hết, những cuốn sách này là các công trình tham khảo tóm lược

<!-- [Vol. 1 | Book Page vi | PDF Page 6] -->

tri thức đã được tích lũy trong một số lĩnh vực quan trọng. Thứ hai, chúng có thể được sử dụng làm giáo trình tự học hoặc dùng cho các khóa học đại học trong ngành khoa học máy tính và khoa học thông tin. Để đáp ứng cả hai mục tiêu này, tôi đã đưa một số lượng lớn bài tập vào trong sách và cung cấp lời giải cho hầu hết các bài tập đó. Tôi cũng đã nỗ lực lấp đầy các trang sách bằng những tri thức thực chất thay vì những lời bình luận chung chung, mơ hồ.

Bộ sách này dành cho những người quan tâm đến máy tính ở mức độ sâu hơn là chỉ tò mò thoáng qua, nhưng tuyệt nhiên không chỉ dành riêng cho các chuyên gia máy tính. Thật vậy, một trong những mục tiêu chính của tôi là làm cho các kỹ thuật lập trình này trở nên dễ tiếp cận hơn đối với rất nhiều người đang làm việc trong các lĩnh vực khác — những người có thể khai thác máy tính một cách hiệu quả nhưng lại không có đủ thời gian để tự lục tìm toàn bộ thông tin cần thiết đang nằm rải rác trong các tạp chí chuyên ngành.

Chúng ta có thể tạm gọi chủ đề của bộ sách này là "giải tích phi số" (*nonnumerical analysis*). Theo truyền thống, máy tính thường được gắn liền với việc giải các bài toán số như tính nghiệm của phương trình, nội suy và tính tích phân số, v.v., nhưng những chủ đề như vậy không được bàn tới ở đây ngoại trừ đôi chỗ nhắc qua. Lập trình máy tính số học là một lĩnh vực vô cùng thú vị và đang mở rộng nhanh chóng, và đã có rất nhiều cuốn sách viết về nó. Tuy nhiên, kể từ đầu những năm 1960, máy tính thậm chí còn được sử dụng thường xuyên hơn cho những bài toán mà trong đó các con số chỉ xuất hiện một cách ngẫu nhiên; năng lực ra quyết định của máy tính mới là thứ được khai thác, chứ không phải khả năng làm tính số học của nó. Chúng ta có dùng đôi chút phép cộng và phép trừ trong các bài toán phi số, nhưng hiếm khi cảm thấy cần đến phép nhân và phép chia. Tất nhiên, ngay cả một người chủ yếu làm việc với lập trình tính toán số cũng sẽ thu được nhiều lợi ích từ việc nghiên cứu các kỹ thuật phi số, bởi vì chúng luôn hiện diện ở tầng nền của các chương trình tính toán số.

Các kết quả nghiên cứu về giải tích phi số nằm rải rác khắp vô số tạp chí kỹ thuật. Cách tiếp cận của tôi là cố gắng chắt lọc kho tài liệu đồ sộ này bằng cách nghiên cứu những kỹ thuật cơ bản nhất, theo nghĩa là chúng có thể được áp dụng cho nhiều tình huống lập trình khác nhau. Tôi đã cố gắng kết nối các ý tưởng lại thành một dạng ít nhiều giống như một "lý thuyết", cũng như chỉ ra cách lý thuyết đó áp dụng vào hàng loạt bài toán thực tế đa dạng.

Tất nhiên, "giải tích phi số" là một cái tên mang tính phủ định rất tệ cho lĩnh vực nghiên cứu này; sẽ tốt hơn nhiều nếu có một thuật ngữ mang tính khẳng định, giàu sức mô tả để khắc họa bản chất của môn học. "Xử lý thông tin" (*Information processing*) là một tên gọi quá rộng đối với những nội dung tôi đang xét, còn "kỹ thuật lập trình" (*programming techniques*) thì lại quá hẹp. Do đó, tôi muốn đề xuất tên gọi *phân tích thuật toán* (*analysis of algorithms*) làm tên gọi thích hợp cho chủ đề được trình bày trong bộ sách này. Tên gọi này hàm ý "lý thuyết về các tính chất của những thuật toán máy tính cụ thể".

Trọn bộ sách, mang tựa đề *Nghệ Thuật Lập Trình Máy Tính* (*The Art of Computer Programming*), có đề cương tổng quát như sau:

*Tập 1. Các Thuật Toán Cơ Bản (Fundamental Algorithms)*  
$\quad$ Chương 1. Các Khái Niệm Cơ Bản (*Basic Concepts*)  
$\quad$ Chương 2. Cấu Trúc Thông Tin (*Information Structures*)

<!-- [Vol. 1 | Book Page vii | PDF Page 7] -->

*Tập 2. Các Thuật Toán Bán Số Học (Seminumerical Algorithms)*  
$\quad$ Chương 3. Số Ngẫu Nhiên (*Random Numbers*)  
$\quad$ Chương 4. Số Học (*Arithmetic*)

*Tập 3. Sắp Xếp và Tìm Kiếm (Sorting and Searching)*  
$\quad$ Chương 5. Sắp Xếp (*Sorting*)  
$\quad$ Chương 6. Tìm Kiếm (*Searching*)

*Tập 4. Các Thuật Toán Tổ Hợp (Combinatorial Algorithms)*  
$\quad$ Chương 7. Tìm Kiếm Tổ Hợp (*Combinatorial Searching*)  
$\quad$ Chương 8. Đệ Quy (*Recursion*)

*Tập 5. Các Thuật Toán Cú Pháp (Syntactical Algorithms)*  
$\quad$ Chương 9. Quét Từ Vựng (*Lexical Scanning*)  
$\quad$ Chương 10. Phân Tích Cú Pháp (*Parsing*)

Tập 4 bàn về một chủ đề rộng lớn đến mức trên thực tế nó tương ứng với ba cuốn sách riêng biệt (Tập 4A, 4B, và 4C). Hai tập bổ sung về các chủ đề chuyên sâu hơn cũng được lên kế hoạch: Tập 6, *Lý Thuyết Ngôn Ngữ* (*The Theory of Languages*); Tập 7, *Trình Biên Dịch* (*Compilers*).

Tôi bắt đầu vào năm 1962 với ý định viết một cuốn sách duy nhất gồm chuỗi các chương này, nhưng tôi sớm nhận ra rằng việc trình bày sâu sắc từng chủ đề quan trọng hơn nhiều so với việc chỉ lướt nhẹ qua chúng. Độ dài văn bản thu được khiến cho bản thân mỗi chương đã chứa nhiều hơn lượng tài liệu cần thiết cho một học phần đại học kéo dài một học kỳ; vì vậy việc xuất bản bộ sách thành các tập riêng biệt là hoàn toàn hợp lý. Tôi biết rằng thật kỳ lạ khi chỉ có một hoặc hai chương trong cả một cuốn sách, nhưng tôi đã quyết định giữ nguyên cách đánh số chương ban đầu nhằm thuận tiện cho việc tham chiếu chéo. Một phiên bản rút gọn của các Tập từ 1 đến 5 cũng được lên kế hoạch, hướng cụ thể tới việc làm tài liệu tham khảo chung và/hoặc giáo trình cho các khóa học máy tính bậc đại học; nội dung của nó sẽ là một tập con của tài liệu trong những cuốn sách này, với việc lược bỏ các thông tin chuyên sâu hơn. Cùng một cách đánh số chương sẽ được sử dụng trong cả bản rút gọn lẫn bộ sách đầy đủ.

Tập sách hiện tại có thể được xem là "phần giao" (*intersection*) của toàn bộ bộ sách, theo nghĩa nó chứa những kiến thức cơ sở được sử dụng trong tất cả các cuốn sách còn lại. Mặt khác, các Tập từ 2 đến 5 có thể được đọc độc lập với nhau. Tập 1 không chỉ là một cuốn sách tham khảo được dùng kết hợp với các tập còn lại; nó còn có thể được sử dụng trong các khóa học đại học hoặc để tự học như một giáo trình về chủ đề *cấu trúc dữ liệu* (*data structures* — nhấn mạnh nội dung của Chương 2), hoặc như một giáo trình về chủ đề *toán học rời rạc* (*discrete mathematics* — nhấn mạnh nội dung của các Mục 1.1, 1.2, 1.3.3, và 2.3.4), hoặc như một giáo trình về chủ đề *lập trình ngôn ngữ máy* (*machine-language programming* — nhấn mạnh nội dung của các Mục 1.3 và 1.4).

Quan điểm mà tôi lựa chọn khi viết những chương sách này khác với quan điểm trong hầu hết các cuốn sách đương thời về lập trình máy tính ở chỗ tôi không cố dạy người đọc cách sử dụng phần mềm của người khác. Thay vào đó, mối quan tâm của tôi là dạy mọi người cách tự viết ra những phần mềm tốt hơn.

Mục tiêu ban đầu của tôi là đưa người đọc tới tận biên giới của tri thức trong từng chủ đề được khảo sát. Nhưng việc theo kịp một lĩnh vực

<!-- [Vol. 1 | Book Page viii | PDF Page 8] -->

mang lại lợi nhuận kinh tế cao là điều cực kỳ khó khăn, và sự trỗi dậy nhanh chóng của khoa học máy tính đã biến giấc mơ đó thành điều bất khả thi. Ngành học này đã trở thành một tấm thảm khổng lồ với hàng chục ngàn kết quả tinh tế được đóng góp bởi hàng chục ngàn bộ óc tài năng trên khắp thế giới. Do đó, mục tiêu mới của tôi là tập trung vào những kỹ thuật "kinh điển" nhiều khả năng sẽ tiếp tục giữ vai trò quan trọng trong nhiều thập kỷ nữa, và mô tả chúng tốt nhất có thể. Nói riêng, tôi đã cố gắng lần theo lịch sử của từng chủ đề và cung cấp một nền tảng vững chắc cho những tiến bộ trong tương lai. Tôi đã cố gắng lựa chọn hệ thống thuật ngữ ngắn gọn và nhất quán với cách dùng hiện hành. Tôi cũng cố gắng đưa vào tất cả những ý tưởng đã biết về lập trình máy tính tuần tự vừa đẹp đẽ vừa dễ phát biểu.

Cần nói đôi lời về nội dung toán học của bộ sách này. Tài liệu đã được tổ chức sao cho những người chỉ có kiến thức đại số bậc trung học phổ thông cũng có thể đọc được bằng cách lướt nhanh qua các phần nặng về toán học; tuy nhiên, một người đọc có thiên hướng toán học sẽ học được rất nhiều kỹ thuật toán học thú vị liên quan đến toán học rời rạc. Cách trình bày hai tầng này đạt được một phần nhờ việc gán điểm độ khó cho từng bài tập để những bài tập thiên về toán học được đánh dấu riêng một cách rõ ràng, và một phần nhờ việc sắp xếp hầu hết các mục sao cho các kết quả toán học chính được phát biểu *trước* phần chứng minh của chúng. Các chứng minh hoặc được để lại làm bài tập (với lời giải nằm ở một phần riêng) hoặc được trình bày ở cuối mục.

Một người đọc chủ yếu quan tâm đến lập trình hơn là phần toán học đi kèm có thể ngừng đọc hầu hết các mục ngay khi phần toán học bắt đầu trở nên khó một cách rõ rệt. Ngược lại, một người đọc có định hướng toán học sẽ tìm thấy một kho tàng tư liệu thú vị được tập hợp tại đây. Rất nhiều nội dung toán học được công bố về lập trình máy tính trước đây mắc sai sót, và một trong những mục đích của cuốn sách này là hướng dẫn người đọc các phương pháp tiếp cận toán học chuẩn mực đối với chủ đề này. Vì tôi tự nhận mình là một nhà toán học, bổn phận của tôi là phải duy trì sự chuẩn xác toán học tốt nhất có thể.

Kiến thức giải tích sơ cấp là đủ cho hầu hết phần toán học trong những cuốn sách này, bởi lẽ phần lớn các lý thuyết cần thiết khác đều được xây dựng ngay trong sách. Tuy nhiên, đôi lúc tôi vẫn cần sử dụng các định lý sâu hơn của lý thuyết hàm biến phức, lý thuyết xác suất, lý thuyết số, v.v., và trong những trường hợp đó tôi đều dẫn chiếu tới các giáo trình thích hợp nơi những chủ đề đó được trình bày.

Quyết định khó khăn nhất mà tôi phải đưa ra trong quá trình biên soạn bộ sách này liên quan đến cách thức trình bày các kỹ thuật khác nhau. Những ưu điểm của lưu đồ (*flow charts*) và của cách mô tả thuật toán từng bước không hình thức đã được biết đến rộng rãi; để xem thảo luận về vấn đề này, hãy xem bài báo "Computer-Drawn Flowcharts" trên tạp chí ACM *Communications*, Tập 6 (tháng 9 năm 1963), trang 555–563. Tuy vậy, một ngôn ngữ hình thức, chính xác cũng rất cần thiết để đặc tả bất kỳ thuật toán máy tính nào, và tôi đã phải quyết định xem nên dùng một ngôn ngữ đại số như `ALGOL` hay `FORTRAN`, hay dùng một ngôn ngữ hướng máy (*machine-oriented language*) cho mục đích này. Có lẽ nhiều chuyên gia máy tính ngày nay sẽ không đồng tình với quyết định sử dụng ngôn ngữ hướng máy của tôi, nhưng tôi đã hoàn toàn tin tưởng rằng đó chắc chắn là lựa chọn đúng đắn, vì những lý do sau đây:

<!-- [Vol. 1 | Book Page ix | PDF Page 9] -->

a) Một lập trình viên chịu ảnh hưởng rất lớn bởi ngôn ngữ mà họ dùng để viết chương trình; có một xu hướng áp đảo là người ta thích dùng những cấu trúc đơn giản nhất trong ngôn ngữ đó, thay vì những cấu trúc tốt nhất cho cỗ máy. Bằng việc hiểu một ngôn ngữ hướng máy, lập trình viên sẽ có xu hướng sử dụng phương pháp hiệu quả hơn nhiều; nó gần với thực tế hơn rất nhiều.
b) Các chương trình mà chúng ta cần, trừ một vài ngoại lệ, đều khá ngắn, vì vậy với một máy tính phù hợp sẽ không có rắc rối nào trong việc đọc hiểu các chương trình đó.
c) Các ngôn ngữ bậc cao không đủ khả năng để thảo luận những chi tiết bậc thấp quan trọng như liên kết đồng thường trình (*coroutine linkage*), sinh số ngẫu nhiên, số học đa độ chính xác (*multi-precision arithmetic*), và nhiều bài toán liên quan đến việc sử dụng bộ nhớ hiệu quả.
d) Một người quan tâm nghiêm túc đến máy tính cần phải được đào tạo bài bản về ngôn ngữ máy, bởi vì nó là một thành phần cốt lõi của máy tính.
e) Dù sao đi nữa thì một số ngôn ngữ máy vẫn sẽ cần thiết để làm đầu ra của các chương trình phần mềm được mô tả trong nhiều ví dụ.
f) Các ngôn ngữ đại số mới cứ khoảng năm năm lại nổi lên rồi lỗi thời, trong khi tôi đang cố gắng nhấn mạnh những khái niệm vượt thời gian.

Từ góc nhìn ngược lại, tôi thừa nhận rằng việc viết chương trình bằng các ngôn ngữ lập trình bậc cao hơn có phần dễ dàng hơn, và việc gỡ lỗi (*debug*) chương trình cũng dễ hơn đáng kể. Thật vậy, bản thân tôi hiếm khi sử dụng ngôn ngữ máy bậc thấp cho các chương trình của riêng mình kể từ năm 1970, khi mà máy tính ngày nay đã quá lớn và quá nhanh. Tuy nhiên, nhiều bài toán mà chúng ta quan tâm trong cuốn sách này lại chính là những bài toán mà ở đó nghệ thuật của người lập trình đóng vai trò quan trọng nhất. Ví dụ, một số phép tính tổ hợp cần phải lặp lại một nghìn tỷ ($10^{12}$) lần, và chúng ta tiết kiệm được khoảng $11{,}6$ ngày tính toán cho mỗi micro-giây rút ngắn được từ vòng lặp trong cùng của chúng. Tương tự, rất đáng để bỏ thêm công sức vào việc viết những phần mềm sẽ được sử dụng hàng nhiều lần mỗi ngày tại nhiều trung tâm máy tính, bởi vì phần mềm đó chỉ cần viết một lần duy nhất.

Khi đã quyết định sử dụng một ngôn ngữ hướng máy, thì nên dùng ngôn ngữ nào? Lẽ ra tôi có thể chọn ngôn ngữ của một cỗ máy cụ thể $X$ nào đó, nhưng khi ấy những người không sở hữu máy $X$ sẽ nghĩ rằng cuốn sách này chỉ dành cho dân dùng máy $X$. Hơn nữa, máy $X$ có lẽ có rất nhiều đặc điểm dị biệt hoàn toàn không liên quan đến nội dung của cuốn sách này nhưng vẫn buộc phải giải thích; và chỉ hai năm sau nhà sản xuất máy $X$ sẽ tung ra máy $X + 1$ hoặc máy $10X$, khiến máy $X$ không còn được ai quan tâm nữa.

Để tránh tình thế tiến thoái lưỡng nan này, tôi đã cố gắng thiết kế một máy tính "lý tưởng" với các quy tắc vận hành rất đơn giản (chẳng hạn chỉ mất khoảng một giờ để học), đồng thời vẫn rất giống với các máy tính thực tế. Không có lý do gì khiến một sinh viên phải e ngại việc tìm hiểu đặc trưng của nhiều hơn một chiếc máy tính; một khi đã làm chủ được một ngôn ngữ máy, các ngôn ngữ máy khác sẽ được tiếp thu rất dễ dàng. Thật vậy, những lập trình viên nghiêm túc có thể kỳ vọng sẽ bắt gặp nhiều ngôn ngữ máy khác nhau trong suốt sự nghiệp của mình. Vì thế, nhược điểm duy nhất còn lại của một cỗ máy giả tưởng là sự khó khăn trong việc thực thi các chương trình viết cho nó. May mắn thay, đó không thực sự là một vấn đề, bởi lẽ nhiều tình nguyện viên đã đứng ra

<!-- [Vol. 1 | Book Page x | PDF Page 10] -->

viết các trình mô phỏng (*simulators*) cho cỗ máy giả thuyết này. Những trình mô phỏng như vậy rất lý tưởng cho mục đích giảng dạy, vì chúng thậm chí còn dễ sử dụng hơn cả một chiếc máy tính thật.

Tôi đã cố gắng trích dẫn những bài báo tiên phong xuất sắc nhất trong từng chủ đề, cùng với một số công trình tiêu biểu gần đây hơn. Khi tham chiếu tài liệu, tôi sử dụng các chữ viết tắt chuẩn cho tên các ấn phẩm định kỳ, ngoại trừ những tạp chí được trích dẫn thường xuyên nhất thì được viết tắt như sau:

*CACM* = Communications of the Association for Computing Machinery  
*JACM* = Journal of the Association for Computing Machinery  
*Comp. J.* = The Computer Journal (British Computer Society)  
*Math. Comp.* = Mathematics of Computation  
*AMM* = American Mathematical Monthly  
*SICOMP* = SIAM Journal on Computing  
*FOCS* = IEEE Symposium on Foundations of Computer Science  
*SODA* = ACM–SIAM Symposium on Discrete Algorithms  
*STOC* = ACM Symposium on Theory of Computing  
*Crelle* = Journal für die reine und angewandte Mathematik

Ví dụ, "*CACM* **6** (1963), 555–563" biểu thị tài liệu tham khảo đã được nêu ở một đoạn trước của lời tựa này. Tôi cũng dùng chữ "*CMath*" để chỉ cuốn sách *Concrete Mathematics* được trích dẫn trong phần giới thiệu của Mục 1.2.

Phần lớn nội dung kỹ thuật của bộ sách này xuất hiện trong các bài tập. Khi ý tưởng đằng sau một bài tập không tầm thường không phải là của riêng tôi, tôi đều cố gắng ghi nhận công lao cho người đã khởi xướng ý tưởng đó. Các dẫn chiếu tương ứng tới tài liệu tham khảo thường được nêu trong phần văn bản đi kèm của mục đó, hoặc trong phần lời giải của bài tập đó, nhưng trong nhiều trường hợp các bài tập được xây dựng dựa trên những tư liệu chưa công bố nên không thể đưa ra dẫn chiếu nào thêm.

Tất nhiên, tôi đã nhận được sự giúp đỡ từ rất nhiều người trong suốt những năm tháng chuẩn bị bộ sách này, và tôi vô cùng biết ơn vì điều đó. Lời cảm ơn trước hết xin gửi tới người vợ của tôi, Jill, vì sự kiên nhẫn vô bờ bến của cô ấy, vì đã chuẩn bị một số hình minh họa, và vì vô vàn sự hỗ trợ đủ mọi mặt khác không sao kể xiết; thứ hai, xin gửi tới Robert W. Floyd, người đã đóng góp rất nhiều thời gian quý báu để nâng cao chất lượng tài liệu này trong suốt thập niên 1960. Hàng ngàn người khác cũng đã dành cho tôi sự trợ giúp to lớn — sẽ phải cần đến cả một cuốn sách khác nếu chỉ để liệt kê tên của họ! Nhiều người trong số họ đã hào phóng cho phép tôi sử dụng những công trình chưa từng công bố cho đến nay. Nghiên cứu của tôi tại Caltech và Stanford đã được Quỹ Khoa học Quốc gia (National Science Foundation) và Văn phòng Nghiên cứu Hải quân (Office of Naval Research) tài trợ hào phóng trong suốt nhiều năm. Nhà xuất bản Addison–Wesley đã cung cấp sự hỗ trợ và hợp tác tuyệt vời kể từ khi tôi bắt đầu dự án này vào năm 1962. Cách tốt nhất mà tôi biết để cảm ơn tất cả mọi người là chứng minh qua ấn phẩm này rằng những đóng góp của họ đã dẫn đến những cuốn sách giống với những gì tôi nghĩ họ mong muốn tôi viết ra.

---

<!-- [Vol. 1 | Book Page xi | PDF Page 11] -->

### Lời Tựa Cho Ấn Bản Lần Thứ Ba (Preface to the Third Edition)

Sau khi dành mười năm phát triển hai hệ thống排版 máy tính $\TeX$ và `METAFONT`, giờ đây tôi đã có thể hiện thực hóa giấc mơ mà tôi ấp ủ khi bắt đầu công việc đó, bằng cách áp dụng những hệ thống này vào bộ *The Art of Computer Programming*. Cuối cùng thì toàn bộ văn bản của cuốn sách này đã được đưa vào trong chiếc máy tính cá nhân của tôi, dưới một định dạng điện tử giúp nó dễ dàng thích ứng với những thay đổi trong tương lai của công nghệ in ấn và hiển thị. Hệ thống mới đã cho phép tôi thực hiện đúng nghĩa hàng ngàn cải tiến mà tôi hằng mong muốn đưa vào từ bấy lâu nay.

Trong ấn bản mới này, tôi đã rà soát lại từng từ một của văn bản, cố gắng giữ lại sự hào hứng trẻ trung của những câu văn ban đầu trong khi bổ sung thêm một số nhận định chín chắn hơn. Hàng chục bài tập mới đã được thêm vào; hàng chục bài tập cũ đã có thêm những lời giải mới hoàn thiện hơn.

🚧 Tuy nhiên, *The Art of Computer Programming* vẫn là một công trình đang tiếp diễn. Do đó, một số phần của cuốn sách này được đặt biểu tượng "đang thi công" (*under construction*) ở đầu, nhằm cáo lỗi vì thực tế là tư liệu tại đó vẫn chưa được cập nhật mới nhất. Các hồ sơ lưu trữ của tôi đang ngập tràn những tư liệu quan trọng mà tôi dự định sẽ đưa vào ấn bản lần thứ tư — ấn bản cuối cùng huy hoàng — của Tập 1, có lẽ khoảng 15 năm nữa tính từ bây giờ; nhưng tôi phải hoàn thành Tập 4 và Tập 5 trước đã, và tôi không muốn trì hoãn việc xuất bản chúng thêm bất kỳ lúc nào trừ phi tuyệt đối cần thiết.

Phần lớn công việc nặng nhọc trong việc chuẩn bị ấn bản mới đã được thực hiện bởi Phyllis Winkler và Silvio Levy, những người đã gõ máy và biên tập lại văn bản của ấn bản lần thứ hai một cách điêu luyện, và bởi Jeffrey Oldham, người đã chuyển đổi gần như toàn bộ các hình minh họa gốc sang định dạng `METAPOST`. Tôi đã sửa mọi lỗi mà các độc giả tinh tường phát hiện ra trong ấn bản lần thứ hai (cũng như một số sai sót mà, than ôi, chẳng ai nhận ra); và tôi đã cố gắng tránh đưa thêm lỗi mới vào phần nội dung mới. Tuy nhiên, tôi đoán rằng một số khiếm khuyết hẳn vẫn còn sót lại, và tôi muốn khắc phục chúng sớm nhất có thể. Vì vậy, tôi sẽ vui lòng trả thưởng $\$2{,}56$ cho người đầu tiên tìm ra mỗi lỗi kỹ thuật, lỗi in ấn hoặc lỗi lịch sử. Trang web được dẫn ở trang iv chứa danh sách cập nhật tất cả các đính chính đã được báo cho tôi.

*Stanford, California*  
*Tháng 4 năm 1997*  
D. E. K.

> *Mọi thứ đã thay đổi trong hai thập kỷ qua.*
> — BILL GATES (1995)

---

<!-- [Vol. 1 | Book Page xii | PDF Page 12] -->

![Flow chart for reading this set of books.](../../assets/vol1/fig_00_reading_flowchart.png)

---

<!-- [Vol. 1 | Book Page xiii | PDF Page 13] -->

## Quy Trình Đọc Bộ Sách Này (Procedure for Reading This Set of Books)

1. Bắt đầu đọc quy trình này, trừ khi bạn đã bắt đầu đọc nó rồi. *Hãy tiếp tục làm theo các bước một cách trung thành.* (Hình thức tổng quát của quy trình này và lưu đồ đi kèm của nó sẽ được sử dụng xuyên suốt cuốn sách này.)
2. Đọc phần Ghi chú về Bài tập (*Notes on the Exercises*), ở các trang xv–xvii.
3. Đặt $N$ bằng $1$.
4. Bắt đầu đọc Chương $N$. *Đừng* đọc những câu trích dẫn xuất hiện ở đầu chương.
5. Chủ đề của chương có thú vị với bạn không? Nếu có, chuyển sang bước 7; nếu không, chuyển sang bước 6.
6. Liệu $N \le 2$? Nếu không, chuyển sang bước 16; nếu có, hãy cứ đọc lướt qua chương đó. (Chương 1 và Chương 2 chứa nội dung mở đầu quan trọng đồng thời ôn tập các kỹ thuật lập trình cơ bản. Ít nhất bạn nên đọc lướt qua các mục về ký hiệu và về máy `MIX`.)
7. Bắt đầu đọc mục tiếp theo của chương; tuy nhiên, nếu bạn đã đi đến cuối chương, hãy chuyển sang bước 16.
8. Số hiệu mục có được đánh dấu sao "$\ast$" không? Nếu có, bạn có thể bỏ qua mục này trong lần đọc đầu tiên (nó bàn về một chủ đề khá chuyên sâu, tuy thú vị nhưng không bắt buộc); quay lại bước 7.
9. Bạn có thiên hướng toán học không? Nếu toán học đối với bạn hoàn toàn xa lạ, hãy chuyển sang bước 11; nếu không, tiến hành bước 10.
10. Kiểm tra các biến đổi và suy diễn toán học được thực hiện trong mục này (và báo lỗi cho tác giả). Chuyển sang bước 12.
11. Nếu mục hiện tại chứa đầy các tính toán toán học, tốt hơn hết bạn nên bỏ qua việc đọc các suy diễn đó. Tuy nhiên, bạn cần làm quen với những kết quả cơ bản của mục; chúng thường được phát biểu ở gần đầu mục, hoặc được in bằng *chữ nghiêng* ngay ở phần cuối cùng của những đoạn khó.
12. Làm các bài tập được khuyên làm trong mục này theo đúng những gợi ý nêu trong phần Ghi chú về Bài tập (mà bạn đã đọc ở bước 2).
13. Sau khi đã làm các bài tập đến mức hài lòng, hãy đối chiếu đáp án của bạn với lời giải được in trong phần lời giải tương ứng ở

<!-- [Vol. 1 | Book Page xiv | PDF Page 14] -->

cuối sách (nếu bài toán đó có lời giải in kèm). Đồng thời hãy đọc lời giải của những bài tập mà bạn không có thời gian làm. *Lưu ý:* Trong hầu hết các trường hợp, việc đọc lời giải của bài tập $n$ trước khi làm bài tập $n + 1$ là hoàn toàn hợp lý, vì vậy các bước 12–13 thường được thực hiện đồng thời.
14. Bạn đã mệt chưa? Nếu chưa, quay lại bước 7.
15. Đi ngủ. Sau đó, thức dậy, và quay lại bước 7.
16. Tăng $N$ thêm một đơn vị. Nếu $N = 3, 5, 7, 9, 11,$ hoặc $12$, hãy bắt đầu tập tiếp theo của bộ sách này.
17. Nếu $N$ nhỏ hơn hoặc bằng $12$, quay lại bước 4.
18. Xin chúc mừng. Bây giờ hãy thử thuyết phục bạn bè của bạn mua một cuốn Tập 1 và bắt đầu đọc nó. Ngoài ra, hãy quay lại bước 3.

> *Khốn thay cho kẻ chỉ đọc độc một cuốn sách.*
> — GEORGE HERBERT, *Jacula Prudentum*, 1144 (1640)

> *Khuyết điểm duy nhất của mọi tác phẩm là chúng quá dài.*
> — VAUVENARGUES, *Réflexions*, 628 (1746)

> *Sách vở chỉ là chuyện nhỏ nhặt. Cuộc sống mới là điều vĩ đại.*
> — THOMAS CARLYLE, *Journal* (1839)

---

<!-- [Vol. 1 | Book Page xv–xvii | Note: Missing from source PDF scan] -->

## Ghi Chú Về Bài Tập (Notes on the Exercises)

*(Lưu ý: Các trang sách xv–xvii bị thiếu trong bản PDF scan nguồn giữa trang PDF 14 và 15, và đã được khôi phục đầy đủ từ văn bản chuẩn Ấn bản lần thứ ba của Tập 1.)*

Các bài tập trong bộ sách này được thiết kế cho cả việc tự học lẫn học trên lớp. Rất khó, nếu không muốn nói là không thể, để bất kỳ ai học được một môn học chỉ thuần túy bằng cách đọc về nó mà không áp dụng thông tin đó vào những bài toán cụ thể, qua đó được khích lệ suy ngẫm về những gì vừa đọc. Hơn nữa, tất cả chúng ta đều học tốt nhất những điều do chính mình tự khám phá ra. Vì vậy, các bài tập hợp thành một phần trọng yếu của bộ sách này; tác giả đã nỗ lực hết sức để giữ cho chúng giàu thông tin nhất có thể và tuyển chọn những bài toán vừa thú vị vừa bổ ích.

Trong nhiều cuốn sách, các bài tập dễ thường bị trộn lẫn ngẫu nhiên với những bài cực khó. Sự pha trộn hỗn độn như vậy dễ làm nản lòng người đọc đang cố gắng giải bài tập một cách có hệ thống; và cũng thường gây khó khăn cho giảng viên muốn giao các bài tập có mức độ khó phù hợp cho lớp học. Do đó, mỗi bài tập trong cuốn sách này đều được gán một chỉ số đánh giá (*rating number*) cho biết tương đối mức độ khó của nó. Cách sử dụng các chỉ số đánh giá này được giải thích trong các đoạn dưới đây.

Một bài tập có thể được đánh dấu bằng ký hiệu "►"; điều này cho biết bài toán đó đặc biệt bổ ích và được khuyên làm đối với mọi người đọc. Lưu ý rằng "được khuyên làm" không đồng nghĩa với "dễ"; một bài tập được khuyên làm có thể khá khó, hoặc cũng có thể rất tầm thường, tùy thuộc vào chỉ số đánh giá của nó.

Mỗi bài tập đều có một chỉ số đánh giá đặt trong ngoặc vuông ở phía trước, từ $00$ đến $50$. Những con số này có ý nghĩa gì?

| Chỉ số (Rating) | Ý nghĩa giải thích |
| :--- | :--- |
| $00$ | Một bài tập cực kỳ dễ, có thể trả lời ngay lập tức nếu đã hiểu nội dung văn bản chính; bài tập loại này hầu như luôn có thể tính nhẩm "trong đầu". |
| $10$ | Một bài toán đơn giản giúp bạn suy ngẫm lại nội dung vừa đọc, nhưng hoàn toàn không khó. Bạn có thể làm xong bài này tối đa trong một phút; giấy và bút chì có thể hữu ích. |
| $20$ | Một bài toán trung bình kiểm tra mức độ hiểu cơ bản đối với nội dung sách, nhưng bạn có thể cần khoảng mười lăm hoặc hai mươi phút để trả lời trọn vẹn. |
| $30$ | Một bài toán có độ khó và/hoặc độ phức tạp vừa phải; bài toán này có thể đòi hỏi hơn hai giờ làm việc để giải quyết thỏa đáng, hoặc thậm chí lâu hơn nếu đang bật tivi. |
| $40$ | Một bài toán khá khó hoặc dài, phù hợp làm đồ án môn học trong môi trường lớp học. Sinh viên có thể giải được bài toán trong một khoảng thời gian hợp lý, nhưng lời giải không hề tầm thường. |
| $50$ | Một bài toán nghiên cứu vẫn chưa có lời giải thỏa đáng, theo hiểu biết của tác giả tại thời điểm viết sách. Nếu bạn tìm ra lời giải cho loại bài toán này, bạn nên viết thành bài báo để công bố; hơn nữa, tác giả cuốn sách này sẽ rất trân trọng nếu sớm được nghe về lời giải đó (miễn là nó đúng). |

Bằng phép nội suy trên thang đo "logarit" này, ý nghĩa của các chỉ số đánh giá khác trở nên rất rõ ràng. Ví dụ, chỉ số $17$ biểu thị một bài tập đơn giản hơn mức trung bình một chút. Những bài toán có chỉ số $50$ nếu sau đó được độc giả nào đó giải quyết thì có thể xuất hiện với chỉ số $40$ trong các ấn bản sau của cuốn sách, cũng như trong bản đính chính đăng trên Internet (xem trang iv).

Số dư của chỉ số đánh giá khi chia cho $5$ biểu thị khối lượng tính toán chi tiết cần thực hiện. Do đó, một bài tập có chỉ số $24$ có thể tốn nhiều thời gian giải hơn một bài tập có chỉ số $25$, nhưng bài tập $25$ sẽ đòi hỏi nhiều tính sáng tạo hơn.

Tác giả đã hết sức cố gắng gán các chỉ số đánh giá một cách chính xác, nhưng rất khó để người ra đề biết được chính xác bài toán đó sẽ gây khó khăn đến mức nào cho người khác khi tìm lời giải; và mỗi người lại có sở trường ở một số dạng bài toán nhất định hơn những dạng khác. Hy vọng rằng các chỉ số đánh giá thể hiện một ước lượng tốt về mức độ khó, nhưng chúng chỉ nên được xem là hướng dẫn chung chứ không phải là chỉ báo tuyệt đối.

Cuốn sách này được viết cho những độc giả có mức độ đào tạo và định hướng toán học khác nhau; do đó, một số bài tập chỉ dành riêng cho những người đọc có thiên hướng toán học nhiều hơn. Chỉ số đánh giá sẽ có chữ *M* đứng trước nếu bài tập liên quan đến các khái niệm hoặc động cơ toán học ở mức độ cao hơn mức cần thiết đối với một người chủ yếu chỉ quan tâm đến việc lập trình bản thân các thuật toán. Một bài tập được đánh dấu bằng hai chữ cái *HM* nếu lời giải của nó nhất thiết đòi hỏi kiến thức về giải tích hoặc toán học cao cấp khác không được xây dựng trong cuốn sách này. Ký hiệu "*HM*" không nhất thiết hàm ý rằng bài toán đó khó.

Một số bài tập có dấu mũi tên "►" đứng trước; ký hiệu này xác định những bài toán đặc biệt bổ ích và đặc biệt được khuyến khích làm. Tất nhiên, không độc giả/sinh viên nào được kỳ vọng sẽ làm hết tất cả các bài tập, vì vậy những bài có vẻ giá trị nhất đã được chọn lọc riêng ra. (Điều này không nhằm làm giảm giá trị của các bài tập khác!) Mỗi người đọc ít nhất nên cố gắng giải tất cả các bài toán có chỉ số đánh giá từ $10$ trở xuống; và các dấu mũi tên sẽ giúp chỉ ra những bài toán nào có chỉ số cao hơn nên được ưu tiên.

Lời giải cho hầu hết các bài tập xuất hiện ở phần lời giải cuối sách. Xin hãy sử dụng chúng một cách khôn ngoan; đừng lật xem lời giải cho đến khi bạn đã thực sự nỗ lực tự mình giải bài toán, hoặc trừ phi bạn không có thời gian để làm bài toán cụ thể đó. Sau khi đã tìm ra lời giải của riêng mình hoặc đã thử sức một cách nghiêm túc, bạn có thể thấy phần lời giải rất bổ ích và hữu dụng. Lời giải được đưa ra thường khá ngắn gọn, và sẽ phác thảo các chi tiết dưới giả định rằng bạn đã tự mình thử giải bài toán trước. Đôi khi lời giải cung cấp ít thông tin hơn câu hỏi yêu cầu; nhưng thường thì nó cung cấp nhiều hơn. Hoàn toàn có khả năng bạn tìm được một lời giải tốt hơn lời giải in ở đây, hoặc bạn phát hiện ra một sai sót trong lời giải đã in; trong trường hợp đó, tác giả sẽ rất vui mừng được biết chi tiết. Các lần in sau của cuốn sách sẽ đưa vào những lời giải cải tiến cùng với tên của người giải ở những chỗ thích hợp.

Khi làm một bài tập, nhìn chung bạn được phép sử dụng kết quả của các bài tập trước đó, trừ khi điều này bị cấm rõ ràng. Các chỉ số đánh giá đã được gán với lưu ý này; do đó hoàn toàn có thể xảy ra trường hợp bài tập $n + 1$ có chỉ số đánh giá thấp hơn bài tập $n$, mặc dù nó bao hàm kết quả của bài tập $n$ như một trường hợp riêng.

```text
Tóm tắt các mã ký hiệu:

►   Được khuyên làm (Recommended)
M   Định hướng toán học (Mathematically oriented)
HM  Đòi hỏi "toán cao cấp" (Requiring "higher math")

00  Làm được ngay (Immediate)
10  Đơn giản — khoảng một phút (Simple)
20  Trung bình — khoảng mười lăm phút (Medium)
30  Khá khó (Moderately hard)
40  Đồ án học kỳ (Term project)
50  Bài toán nghiên cứu mở (Research problem)
```

## BÀI TẬP (EXERCISES)

- ► **1.** $[00]$ Chỉ số đánh giá "$M20$" có ý nghĩa là gì?
- **2.** $[10]$ Các bài tập trong một cuốn sách giáo khoa có thể mang lại giá trị gì cho người đọc?
- **3.** $[14]$ Chứng minh rằng $13^3 = 2197$. Hãy tổng quát hóa câu trả lời của bạn. [Đây là ví dụ về một kiểu bài tập khủng khiếp mà tác giả đã cố gắng tránh.]
- **4.** $[HM45]$ Chứng minh rằng khi $n$ là một số nguyên, $n > 2$, phương trình $x^n + y^n = z^n$ không có nghiệm nguyên dương $x, y, z$.

> *Chúng ta có thể đối diện với bài toán của mình. Chúng ta có thể sắp xếp những dữ kiện mình có bằng trật tự và phương pháp.*
> — HERCULE POIROT, trong *Án mạng trên tàu tốc hành Phương Đông* (*Murder on the Orient Express*, 1934)

---

<!-- [Vol. 1 | Book Page xviii | PDF Page 15] -->

## MỤC LỤC (CONTENTS)

| Mục | Tiêu đề | Trang |
| :--- | :--- | ---: |
| **Chương 1** | **Các Khái Niệm Cơ Bản (Basic Concepts)** | **1** |
| 1.1. | Thuật toán (Algorithms) | 1 |
| 1.2. | Cơ sở Toán học (Mathematical Preliminaries) | 10 |
| 1.2.1. | Quy nạp toán học (Mathematical Induction) | 11 |
| 1.2.2. | Số, Lũy thừa và Logarit (Numbers, Powers, and Logarithms) | 21 |
| 1.2.3. | Tổng và Tích (Sums and Products) | 27 |
| 1.2.4. | Hàm số nguyên và Lý thuyết số sơ cấp (Integer Functions and Elementary Number Theory) | 39 |
| 1.2.5. | Hoán vị và Giai thừa (Permutations and Factorials) | 45 |
| 1.2.6. | Hệ số nhị thức (Binomial Coefficients) | 52 |
| 1.2.7. | Số điều hòa (Harmonic Numbers) | 75 |
| 1.2.8 | Số Fibonacci (Fibonacci Numbers) | 79 |
| 1.2.9 | Hàm sinh (Generating Functions) | 87 |
| 1.2.10 | Phân tích một thuật toán (Analysis of an Algorithm) | 96 |
| \*1.2.11 | Biểu diễn tiệm cận (Asymptotic Representations) | 107 |
| \*1.2.11.1 | Ký hiệu $O$ (The $O$-notation) | 107 |
| \*1.2.11.2 | Công thức lấy tổng Euler (Euler's summation formula) | 111 |
| \*1.2.11.3 | Một số tính toán tiệm cận (Some asymptotic calculations) | 116 |
| 1.3 | Máy `MIX` (`MIX`) | 124 |
| 1.3.1. | Mô tả máy `MIX` (Description of `MIX`) | 124 |
| 1.3.2. | Hợp ngữ `MIX` (The `MIX` Assembly Language) | 144 |
| 1.3.3. | Ứng dụng vào Hoán vị (Applications to Permutations) | 164 |
| 1.4. | Một số kỹ thuật lập trình cơ bản (Some Fundamental Programming Techniques) | 186 |
| 1.4.1. | Chương trình con (Subroutines) | 186 |
| 1.4.2. | Đồng thường trình (Coroutines) | 193 |
| 1.4.3. | Thường trình thông dịch (Interpretive Routines) | 200 |
| 1.4.3.1. | Trình mô phỏng `MIX` (A `MIX` simulator) | 202 |
| \*1.4.3.2. | Thường trình vết (Trace routines) | 212 |
| 1.4.4. | Nhập và Xuất (Input and Output) | 215 |
| 1.4.5. | Lịch sử và Tài liệu tham khảo (History and Bibliography) | 229 |
| **Chương 2** | **Cấu Trúc Thông Tin (Information Structures)** | **232** |
| 2.1. | Giới thiệu (Introduction) | 232 |
| 2.2. | Danh sách tuyến tính (Linear Lists) | 238 |
| 2.2.1. | Ngăn xếp, Hàng đợi và Hàng đợi hai đầu (Stacks, Queues, and Deques) | 238 |
| 2.2.2. | Cấp phát tuần tự (Sequential Allocation) | 244 |
| 2.2.3. | Cấp phát liên kết (Linked Allocation) | 254 |

<!-- [Vol. 1 | Book Page xix | PDF Page 16] -->

| Mục | Tiêu đề | Trang |
| :--- | :--- | ---: |
| 2.2.4. | Danh sách vòng (Circular Lists) | 273 |
| 2.2.5. | Danh sách liên kết đôi (Doubly Linked Lists) | 280 |
| 2.2.6. | Mảng và Danh sách trực giao (Arrays and Orthogonal Lists) | 298 |
| 2.3. | Cây (Trees) | 308 |
| 2.3.1. | Duyệt cây nhị phân (Traversing Binary Trees) | 318 |
| 2.3.2. | Biểu diễn cây bằng cây nhị phân (Binary Tree Representation of Trees) | 334 |
| 2.3.3. | Các cách biểu diễn cây khác (Other Representations of Trees) | 348 |
| 2.3.4. | Các tính chất toán học cơ bản của Cây (Basic Mathematical Properties of Trees) | 362 |
| 2.3.4.1. | Cây tự do (Free trees) | 363 |
| 2.3.4.2. | Cây có hướng (Oriented trees) | 372 |
| \*2.3.4.3. | "Bổ đề vô cực" (The "infinity lemma") | 382 |
| \*2.3.4.4. | Đếm cây (Enumeration of trees) | 386 |
| 2.3.4.5. | Độ dài đường đi (Path length) | 399 |
| \*2.3.4.6. | Lịch sử và tài liệu tham khảo (History and bibliography) | 406 |
| 2.3.5. | Danh sách và Thu gom rác (Lists and Garbage Collection) | 408 |
| 2.4. | Cấu trúc đa liên kết (Multilinked Structures) | 424 |
| 2.5. | Cấp phát bộ nhớ động (Dynamic Storage Allocation) | 435 |
| 2.6. | Lịch sử và Tài liệu tham khảo (History and Bibliography) | 457 |
| **Lời Giải Bài Tập (Answers to Exercises)** | | **466** |
| **Phụ Lục A** | **Bảng Các Đại Lượng Số (Tables of Numerical Quantities)** | **619** |
| 1. | Các hằng số cơ bản — hệ thập phân (Fundamental Constants, decimal) | 619 |
| 2. | Các hằng số cơ bản — hệ bát phân (Fundamental Constants, octal) | 620 |
| 3. | Số điều hòa, Số Bernoulli, Số Fibonacci (Harmonic Numbers, Bernoulli Numbers, Fibonacci Numbers) | 621 |
| **Phụ Lục B** | **Bảng Tra Cứu Ký Hiệu (Index to Notations)** | **623** |
| **Bảng Tra Cứu và Thuật Ngữ (Index and Glossary)** | | **628** |
