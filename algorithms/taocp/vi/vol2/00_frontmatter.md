<!-- [Vol. 2 | Book Page ii | PDF Page 1] -->

**DONALD E. KNUTH** *Đại học Stanford (Stanford University)*

**ADDISON–WESLEY**  
**Một thương hiệu xuất bản của Addison Wesley Longman, Inc.**

---

<!-- [Vol. 2 | Book Page iii | PDF Page 2] -->

Tập 2 / **Các Thuật Toán Bán Số Học (Seminumerical Algorithms)**

# NGHỆ THUẬT LẬP TRÌNH MÁY TÍNH (THE ART OF COMPUTER PROGRAMMING)
## ẤN BẢN LẦN THỨ BA (THIRD EDITION)

Reading, Massachusetts $\cdot$ Harlow, England $\cdot$ Menlo Park, California  
Berkeley, California $\cdot$ Don Mills, Ontario $\cdot$ Sydney  
Bonn $\cdot$ Amsterdam $\cdot$ Tokyo $\cdot$ Mexico City

---

<!-- [Vol. 2 | Book Page iv | PDF Page 3] -->

$\TeX$ là nhãn hiệu thương mại của Hiệp hội Toán học Hoa Kỳ (American Mathematical Society)  
`METAFONT` là nhãn hiệu thương mại của Addison–Wesley  
Đoạn trích dẫn ở trang 61 được in lại với sự cho phép của Grove Press, Inc.

**Dữ liệu Biên mục Xuất bản của Thư viện Quốc hội Hoa Kỳ (Library of Congress Cataloging-in-Publication Data)**

```text
Knuth, Donald Ervin, 1938-
  The art of computer programming / Donald Ervin Knuth. -- 3rd ed.
  xiv,762 p.  24 cm.
  Includes bibliographical references and index.
  Contents: v. 1. Fundamental algorithms. -- v. 2. Seminumerical
algorithms.
  ISBN 0-201-89683-4 (v. 1)
  ISBN 0-201-89684-2 (v. 2)
  1. Electronic digital computers--Programming.  2. Computer
algorithms.   I. Title.
QA76.6.K64  1997
005.1--DC21                                                97-2147
                                                               CIP
```

Trang mạng `http://www-cs-faculty.stanford.edu/~knuth/taocp.html` chứa thông tin cập nhật hiện tại về cuốn sách này và các cuốn sách liên quan.

Bản quyền © 1998 bởi Addison Wesley Longman

Mọi quyền được bảo lưu. Không một phần nào của ấn phẩm này được phép sao chép, lưu trữ trong hệ thống truy xuất, hoặc truyền tải dưới bất kỳ hình thức nào hay bằng bất kỳ phương tiện nào — điện tử, cơ học, chụp ảnh, ghi âm, hoặc cách khác — mà không có sự đồng ý trước bằng văn bản của nhà xuất bản. In tại Hợp chủng quốc Hoa Kỳ. Xuất bản đồng thời tại Canada.

ISBN 0-201-89684-2  
Văn bản được in trên giấy không chứa axit  
1 2 3 4 5 6 7 8 9 MA 00999897  
Lần in thứ nhất, tháng 9 năm 1997

---

<!-- [Vol. 2 | Book Page v | PDF Page 4] -->

## LỜI TỰA (PREFACE)

> *Ôi nàng Ophelia yêu dấu!*  
> *Ta thật vụng về trước những vần thơ tính đếm này:*  
> *Ta chẳng có nghệ thuật nào để đếm xuể những tiếng thở than của mình.*  
> — Hamlet (Hồi II, Cảnh 2, Dòng 120)

CÁC THUẬT TOÁN được thảo luận trong cuốn sách này làm việc trực tiếp với những con số; tuy nhiên tôi tin rằng chúng xứng đáng được gọi là *bán số học* (*seminumerical*), bởi vì chúng nằm trên ranh giới giữa tính toán số và tính toán ký hiệu. Mỗi thuật toán không chỉ tính ra các kết quả mong muốn cho một bài toán số, mà còn được thiết kế để hòa hợp nhuần nhuyễn với các phép toán nội tại của một máy tính số. Trong nhiều trường hợp, người ta không thể cảm nhận trọn vẹn vẻ đẹp của một thuật toán như vậy trừ khi họ cũng có đôi chút hiểu biết về ngôn ngữ máy của máy tính; tính hiệu quả của chương trình máy tương ứng là một nhân tố sống còn không thể tách rời khỏi bản thân thuật toán. Bài toán đặt ra là tìm những cách tốt nhất để làm cho máy tính xử lý các con số, và điều này bao hàm cả những cân nhắc về mặt chiến thuật lẫn mặt số học. Do đó, chủ đề của cuốn sách này rõ ràng vừa là một phần của khoa học máy tính, vừa là một phần của toán học tính toán (*numerical mathematics*).

Một số người làm việc ở các "tầng cao hơn" của giải tích số sẽ xem những chủ đề được trình bày ở đây là lãnh địa của các lập trình viên hệ thống. Những người khác làm việc ở các "tầng cao hơn" của lập trình hệ thống lại sẽ xem những chủ đề được trình bày ở đây là lãnh địa của các nhà giải tích số. Nhưng tôi hy vọng rằng vẫn còn một vài người muốn xem xét kỹ lưỡng những phương pháp cơ sở này. Mặc dù các phương pháp đó có lẽ nằm ở một tầng thấp, chúng lại là nền tảng cho tất cả những ứng dụng vĩ đại hơn của máy tính vào các bài toán số, vì vậy việc nắm vững chúng là điều hết sức quan trọng. Tại đây chúng ta quan tâm đến giao diện giữa toán học tính toán và lập trình máy tính, và chính sự kết hợp của cả hai loại kỹ năng này đã làm cho chủ đề trở nên vô cùng hấp dẫn.

Tỷ lệ nội dung toán học trong cuốn sách này cao hơn hẳn một cách dễ nhận thấy so với các tập khác của bộ sách, do bản chất của các chủ đề được khảo sát. Trong hầu hết các trường hợp, những chủ đề toán học cần thiết được xây dựng ngay tại đây gần như từ đầu (hoặc từ các kết quả đã được chứng minh trong Tập 1), nhưng ở một vài mục dễ nhận biết, người đọc được giả định là đã có kiến thức về giải tích (*calculus*).

Tập sách này bao gồm Chương 3 và Chương 4 của trọn bộ sách. Chương 3 bàn về "số ngẫu nhiên" (*random numbers*): Đây không chỉ là một nghiên cứu về các phương pháp khác nhau để sinh các dãy ngẫu nhiên, mà còn khảo sát các phép kiểm định thống kê cho tính ngẫu nhiên,

<!-- [Vol. 2 | Book Page vi | PDF Page 5] -->

cũng như phép biến đổi các số ngẫu nhiên phân phối đều thành các loại đại lượng ngẫu nhiên khác; chủ đề thứ hai này minh họa cách các số ngẫu nhiên được sử dụng trong thực tế. Tôi cũng đã đưa vào một mục bàn về bản chất của chính tính ngẫu nhiên. Chương 4 là nỗ lực của tôi nhằm kể lại câu chuyện đầy cuốn hút về những gì con người đã khám phá ra xoay quanh các quy trình số học, sau hàng thế kỷ tiến bộ. Chương này thảo luận các hệ thống khác nhau để biểu diễn số, và cách chuyển đổi qua lại giữa chúng; đồng thời trình bày số học trên các số dấu phẩy động (*floating point numbers*), các số nguyên độ chính xác cao (*high-precision integers*), các phân số hữu tỷ (*rational fractions*), các đa thức (*polynomials*), và các chuỗi lũy thừa (*power series*), bao gồm cả các bài toán phân tích thành nhân tử (*factoring*) và tìm ước số chung lớn nhất (*greatest common divisors*).

Mỗi chương trong Chương 3 và Chương 4 đều có thể được sử dụng làm nền tảng cho một học phần đại học kéo dài một học kỳ ở trình độ từ sinh viên năm thứ ba đến sau đại học. Mặc dù các học phần về "Số Ngẫu Nhiên" và về "Số Học" hiện chưa phải là một phần trong chương trình giảng dạy của nhiều trường đại học, tôi tin rằng người đọc sẽ thấy nội dung của những chương này rất thích hợp cho một cách trình bày thống nhất đối với những kiến thức mang giá trị giáo dục thực sự. Kinh nghiệm của bản thân tôi cho thấy các khóa học này là một phương tiện tuyệt vời để giới thiệu lý thuyết xác suất sơ cấp và lý thuyết số cho sinh viên đại học. Hầu như tất cả các chủ đề thường được giảng dạy trong những khóa học nhập môn như vậy đều nảy sinh một cách tự nhiên gắn liền với các ứng dụng, và sự hiện diện của những ứng dụng này có thể là một động lực quan trọng giúp sinh viên học tập và trân trọng lý thuyết. Hơn nữa, mỗi chương đều đưa ra một vài gợi mở về những chủ đề chuyên sâu hơn nhằm khơi dậy niềm đam mê nghiên cứu toán học xa hơn nữa ở nhiều sinh viên.

Phần lớn cuốn sách này có tính tự chứa (*self-contained*), ngoại trừ đôi chỗ thảo luận liên quan đến máy tính `MIX` đã được giải thích trong Tập 1. Phụ lục B chứa bản tóm tắt các ký hiệu toán học được sử dụng, một số trong đó hơi khác một chút so với các ký hiệu thường gặp trong những cuốn sách toán truyền thống.

### Lời Tựa Cho Ấn Bản Lần Thứ Ba (Preface to the Third Edition)

Khi ấn bản lần thứ hai của cuốn sách này được hoàn thành vào năm 1980, nó đóng vai trò là phép thử lớn đầu tiên cho các hệ thống nguyên mẫu của xuất bản điện tử mang tên $\TeX$ và `METAFONT`. Giờ đây tôi rất vui mừng được chào đón sự phát triển hoàn chỉnh của những hệ thống đó bằng cách quay trở lại với chính cuốn sách đã truyền cảm hứng và định hình nên chúng. Cuối cùng tôi đã có thể đưa tất cả các tập của bộ *Nghệ Thuật Lập Trình Máy Tính* (*The Art of Computer Programming*) về một định dạng nhất quán giúp chúng dễ dàng thích ứng với những thay đổi trong tương lai của công nghệ in ấn và hiển thị. Hệ thống mới đã cho phép tôi thực hiện hàng ngàn cải tiến mà tôi hằng mong muốn đưa vào từ bấy lâu nay.

Trong ấn bản mới này, tôi đã rà soát lại từng từ một của văn bản, cố gắng giữ lại sự hào hứng trẻ trung của những câu văn ban đầu trong khi có lẽ bổ sung thêm một số nhận định chín chắn hơn. Hàng chục bài tập mới đã được thêm vào; hàng chục bài tập cũ đã được cung cấp những lời giải mới hoàn thiện hơn. Những thay đổi xuất hiện ở khắp mọi nơi, nhưng đáng kể nhất là ở các Mục 3.5 (về các đảm bảo lý thuyết của tính ngẫu nhiên), 3.6 (về các bộ sinh số ngẫu nhiên khả chuyển), 4.5.2 (về thuật toán tìm ước chung lớn nhất nhị phân), và 4.7 (về phép hợp và phép lặp của chuỗi lũy thừa).

<!-- [Vol. 2 | Book Page vii | PDF Page 6] -->

🚧 Tuy nhiên, *Nghệ Thuật Lập Trình Máy Tính* vẫn là một công trình đang tiếp diễn. Nghiên cứu về các thuật toán bán số học vẫn tiếp tục phát triển với tốc độ phi thường. Do đó, một số phần của cuốn sách này được đặt biểu tượng "đang thi công" (*under construction*) ở đầu, nhằm cáo lỗi vì thực tế là tư liệu tại đó vẫn chưa được cập nhật mới nhất. Các hồ sơ lưu trữ của tôi đang ngập tràn những tư liệu quan trọng mà tôi dự định sẽ đưa vào ấn bản lần thứ tư — ấn bản cuối cùng huy hoàng — của Tập 2, có lẽ khoảng 16 năm nữa tính từ bây giờ; nhưng tôi phải hoàn thành Tập 4 và Tập 5 trước đã, và tôi không muốn trì hoãn việc xuất bản chúng thêm bất kỳ lúc nào trừ phi tuyệt đối cần thiết.

Tôi vô cùng biết ơn hàng trăm người đã giúp tôi thu thập và trau chuốt khối tư liệu này trong suốt 35 năm qua. Phần lớn công việc nặng nhọc trong việc chuẩn bị ấn bản mới đã được thực hiện bởi Silvio Levy, người đã biên tập văn bản điện tử một cách điêu luyện, và bởi Jeffrey Oldham, người đã chuyển đổi gần như toàn bộ các hình minh họa gốc sang định dạng `METAPOST`. Tôi đã sửa mọi lỗi mà các độc giả tinh tường phát hiện ra trong ấn bản lần thứ hai (cũng như một số sai sót mà, than ôi, chẳng ai nhận ra); và tôi đã cố gắng tránh đưa thêm lỗi mới vào phần nội dung mới. Tuy nhiên, tôi đoán rằng một số khiếm khuyết hẳn vẫn còn sót lại, và tôi muốn khắc phục chúng sớm nhất có thể. Vì vậy, tôi sẽ vui lòng trả thưởng \$2.56 cho người đầu tiên tìm ra mỗi lỗi kỹ thuật, lỗi in ấn hoặc lỗi lịch sử. Trang web được dẫn ở trang iv chứa danh sách cập nhật tất cả các đính chính đã được báo cho tôi.

*Stanford, California*  
*Tháng 7 năm 1997*  
D. E. K.

> *Khi một cuốn sách mất tới tám năm để hình thành,*  
> *có quá nhiều đồng nghiệp, người đánh máy, sinh viên,*  
> *thầy cô, và bạn bè để nói lời cảm ơn.*  
> *Hơn nữa, tôi không hề có ý định dành cho những người ấy*  
> *lời miễn trừ trách nhiệm thông thường đối với những sai sót còn sót lại.*  
> *Lẽ ra họ phải sửa sai cho tôi chứ!*  
> *Và đôi khi họ thậm chí còn phải chịu trách nhiệm cho những ý tưởng*  
> *mà về lâu dài có thể hóa ra là sai lầm.*  
> *Dù sao đi nữa, xin gửi lời cảm ơn của tôi tới những người bạn đồng hành khám phá ấy.*  
> — EDWARD F. CAMPBELL, JR. (1975)

> *'Defendit numerus,'* [có sự an toàn trong số đông / các con số]  
> *là châm ngôn của kẻ khờ;*  
> *'Deperdit numerus,'* [có sự hủy diệt trong số đông / các con số]  
> *là châm ngôn của bậc trí giả.*  
> — C. C. COLTON (1820)

---

<!-- [Vol. 2 | Book Page ix | PDF Page 7] -->

## GHI CHÚ VỀ BÀI TẬP (NOTES ON THE EXERCISES)

CÁC BÀI TẬP trong bộ sách này được thiết kế cho cả việc tự học lẫn học trên lớp. Rất khó, nếu không muốn nói là không thể, để bất kỳ ai học được một môn học chỉ thuần túy bằng cách đọc về nó mà không áp dụng thông tin đó vào những bài toán cụ thể, qua đó được khích lệ suy ngẫm về những gì vừa đọc. Hơn nữa, tất cả chúng ta đều học tốt nhất những điều do chính mình tự khám phá ra. Vì vậy, các bài tập hợp thành một phần trọng yếu của công trình này; tác giả đã nỗ lực rõ rệt để giữ cho chúng giàu thông tin nhất có thể và tuyển chọn những bài toán vừa thú vị vừa bổ ích.

Trong nhiều cuốn sách, các bài tập dễ thường nằm lẫn lộn ngẫu nhiên giữa những bài cực khó. Điều này đôi khi thật đáng tiếc bởi vì người đọc muốn biết trước một bài toán sẽ tốn khoảng bao lâu — nếu không họ có thể sẽ bỏ qua luôn tất cả các bài toán. Một ví dụ kinh điển cho tình huống như vậy là cuốn sách *Dynamic Programming* (*Quy hoạch động*) của Richard Bellman; đây là một công trình tiên phong quan trọng, trong đó một nhóm các bài toán được tập hợp lại ở cuối một số chương dưới tiêu đề "Bài tập và Bài toán Nghiên cứu" (*Exercises and Research Problems*), với những câu hỏi cực kỳ tầm thường xuất hiện ngay giữa những bài toán mở sâu sắc chưa có lời giải. Người ta đồn rằng có lần ai đó đã hỏi Tiến sĩ Bellman làm thế nào để phân biệt bài tập với bài toán nghiên cứu, và ông đã trả lời: "Nếu bạn giải được nó, đó là một bài tập; bằng không thì đó là một bài toán nghiên cứu."

Có những lý lẽ xác đáng để đưa cả các bài toán nghiên cứu lẫn những bài tập rất dễ vào một cuốn sách thuộc thể loại này; do đó, để giúp người đọc khỏi rơi vào thế tiến thoái lưỡng nan khi phải xác định bài nào thuộc loại nào, các *chỉ số đánh giá* (*rating numbers*) đã được cung cấp nhằm chỉ rõ mức độ khó. Những con số này có ý nghĩa tổng quát như sau:

| *Chỉ số (Rating)* | *Ý nghĩa giải thích (Interpretation)* |
| :--- | :--- |
| *00* | Một bài tập cực kỳ dễ, có thể trả lời ngay lập tức nếu đã hiểu nội dung văn bản chính; bài tập loại này hầu như luôn có thể làm nhẩm "trong đầu". |
| *10* | Một bài toán đơn giản giúp bạn suy ngẫm lại nội dung vừa đọc, nhưng hoàn toàn không khó. Bạn có thể làm xong bài này tối đa trong một phút; giấy và bút chì có thể hữu ích khi tìm lời giải. |
| *20* | Một bài toán trung bình kiểm tra mức độ hiểu cơ bản đối với nội dung sách, nhưng bạn có thể cần khoảng mười lăm hoặc hai mươi phút để trả lời trọn vẹn. |

<!-- [Vol. 2 | Book Page x | PDF Page 8] -->

| *Chỉ số (Rating)* | *Ý nghĩa giải thích (Interpretation)* |
| :--- | :--- |
| *30* | Một bài toán có độ khó và/hoặc độ phức tạp vừa phải; bài toán này có thể đòi hỏi hơn hai giờ làm việc để giải quyết thỏa đáng, hoặc thậm chí lâu hơn nếu đang bật tivi. |
| *40* | Một bài toán khá khó hoặc dài, phù hợp làm đồ án môn học trong môi trường lớp học. Sinh viên có thể giải được bài toán trong một khoảng thời gian hợp lý, nhưng lời giải không hề tầm thường. |
| *50* | Một bài toán nghiên cứu vẫn chưa có lời giải thỏa đáng, theo hiểu biết của tác giả tại thời điểm viết sách, mặc dù nhiều người đã thử sức. Nếu bạn tìm ra lời giải cho một bài toán như vậy, bạn nên viết thành bài báo để công bố; hơn nữa, tác giả cuốn sách này sẽ rất trân trọng nếu được nghe về lời giải đó sớm nhất có thể (miễn là nó đúng). |

Bằng phép nội suy trên thang đo "logarit" này, ý nghĩa của các chỉ số đánh giá khác trở nên rất rõ ràng. Ví dụ, chỉ số *17* biểu thị một bài tập đơn giản hơn mức trung bình một chút. Những bài toán có chỉ số *50* nếu sau đó được độc giả nào đó giải quyết thì có thể xuất hiện với chỉ số *45* trong các ấn bản sau của cuốn sách, cũng như trong bản đính chính đăng trên Internet (xem trang iv).

Số dư của chỉ số đánh giá khi chia cho 5 biểu thị khối lượng công việc chi tiết cần thực hiện. Do đó, một bài tập có chỉ số *24* có thể tốn nhiều thời gian giải hơn một bài tập có chỉ số *25*, nhưng bài tập sau sẽ đòi hỏi nhiều tính sáng tạo hơn.

Tác giả đã hết sức cố gắng gán các chỉ số đánh giá một cách chính xác, nhưng rất khó để người ra đề biết được chính xác bài toán đó sẽ gây khó khăn đến mức nào cho người khác khi tìm lời giải; và mỗi người lại có năng khiếu ở một số dạng bài toán nhất định hơn những dạng khác. Hy vọng rằng các chỉ số đánh giá thể hiện một ước lượng tốt về mức độ khó, nhưng chúng chỉ nên được xem là hướng dẫn chung chứ không phải là chỉ báo tuyệt đối.

Cuốn sách này được viết cho những độc giả có mức độ đào tạo và sự tinh thông toán học khác nhau; do đó, một số bài tập chỉ dành riêng cho những người đọc có thiên hướng toán học nhiều hơn. Chỉ số đánh giá sẽ có chữ *M* đứng trước nếu bài tập liên quan đến các khái niệm hoặc động cơ toán học ở mức độ cao hơn mức cần thiết đối với một người chủ yếu chỉ quan tâm đến việc lập trình bản thân các thuật toán. Một bài tập được đánh dấu bằng hai chữ cái "*HM*" nếu lời giải của nó nhất thiết đòi hỏi kiến thức về giải tích hoặc toán học cao cấp khác không được xây dựng trong cuốn sách này. Ký hiệu "*HM*" *không* nhất thiết hàm ý rằng bài toán đó khó.

Một số bài tập có dấu mũi tên "►" đứng trước; ký hiệu này xác định những bài toán đặc biệt bổ ích và đặc biệt được khuyến khích làm. Tất nhiên, không độc giả/sinh viên nào được kỳ vọng sẽ làm *hết tất cả* các bài tập, vì vậy những bài có vẻ giá trị nhất đã được chọn lọc riêng ra. (Điều này không nhằm làm giảm giá trị của các bài tập khác!) Mỗi người đọc ít nhất nên cố gắng giải tất cả các bài toán có chỉ số đánh giá từ *10* trở xuống; và các dấu mũi tên sẽ giúp chỉ ra những bài toán nào có chỉ số cao hơn nên được ưu tiên.

Lời giải cho hầu hết các bài tập xuất hiện ở phần lời giải cuối sách. Xin hãy sử dụng chúng một cách khôn ngoan; đừng lật xem lời giải cho đến khi bạn đã thực sự nỗ lực

<!-- [Vol. 2 | Book Page xi | PDF Page 9] -->

tự mình giải bài toán, hoặc trừ phi bạn hoàn toàn không có thời gian để làm bài toán cụ thể đó. *Sau khi* đã tìm ra lời giải của riêng mình hoặc đã thử sức một cách nghiêm túc, bạn có thể thấy phần lời giải rất bổ ích và hữu dụng. Lời giải được đưa ra thường khá ngắn gọn, và sẽ phác thảo các chi tiết dưới giả định rằng bạn đã hết sức cố gắng tự mình giải bài toán trước. Đôi khi lời giải cung cấp ít thông tin hơn câu hỏi yêu cầu; nhưng thường thì nó cung cấp nhiều hơn. Hoàn toàn có khả năng bạn tìm được một lời giải tốt hơn lời giải in ở đây, hoặc bạn phát hiện ra một sai sót trong lời giải đã in; trong trường hợp đó, tác giả sẽ rất vui mừng được biết chi tiết. Các ấn bản sau của cuốn sách sẽ đưa vào những lời giải cải tiến cùng với tên của người giải ở những chỗ thích hợp.

Khi làm một bài tập, nhìn chung bạn được phép sử dụng kết quả của các bài tập trước đó, trừ khi điều này bị cấm rõ ràng. Các chỉ số đánh giá đã được gán với lưu ý này; do đó hoàn toàn có thể xảy ra trường hợp bài tập $n + 1$ có chỉ số đánh giá thấp hơn bài tập $n$, mặc dù nó bao hàm kết quả của bài tập $n$ như một trường hợp riêng.

```text
Tóm tắt các mã ký hiệu:

►   Được khuyên làm (Recommended)
M   Định hướng toán học (Mathematically oriented)
HM  Đòi hỏi "toán cao cấp" (Requiring "higher math")

00  Làm được ngay (Immediate)
10  Đơn giản — một phút (Simple)
20  Trung bình — mười lăm phút (Medium)
30  Khá khó (Moderately hard)
40  Đồ án học kỳ (Term project)
50  Bài toán nghiên cứu mở (Research problem)
```

### BÀI TẬP (EXERCISES)

- ► **1.** $[00]$ Chỉ số đánh giá "*M20*" có ý nghĩa là gì?
- **2.** $[10]$ Các bài tập trong một cuốn sách giáo khoa có thể mang lại giá trị gì cho người đọc?
- **3.** $[34]$ Leonhard Euler đã phỏng đoán vào năm 1772 rằng phương trình $w^4 + x^4 + y^4 = z^4$ không có nghiệm nguyên dương, nhưng Noam Elkies đã chứng minh vào năm 1987 rằng tồn tại vô số nghiệm [xem *Math. Comp.* **51** (1988), 825–835]. Hãy tìm tất cả các nghiệm nguyên sao cho $0 \le w \le x \le y < z < 10^6$.
- **4.** $[M50]$ Chứng minh rằng khi $n$ là một số nguyên, $n > 4$, phương trình $w^n + x^n + y^n = z^n$ không có nghiệm nguyên dương $w, x, y, z$.

> *Bài tập là công cụ tốt nhất trong việc học tập.*  
> — ROBERT RECORDE, *The Whetstone of Witte* (1557)

---

<!-- [Vol. 2 | Book Page xii | PDF Page 10] -->

## MỤC LỤC (CONTENTS)

| Mục | Tiêu đề | Trang |
| :--- | :--- | ---: |
| **Chương 3** | **Số Ngẫu Nhiên (Random Numbers)** | **1** |
| 3.1. | Giới thiệu (Introduction) | 1 |
| 3.2. | Sinh Số Ngẫu Nhiên Phân Phối Đều (Generating Uniform Random Numbers) | 10 |
| 3.2.1. | Phương pháp Đồng dư Tuyến tính (The Linear Congruential Method) | 10 |
| 3.2.1.1. | Lựa chọn mô-đun (Choice of modulus) | 12 |
| 3.2.1.2. | Lựa chọn hệ số nhân (Choice of multiplier) | 16 |
| 3.2.1.3. | Độ mạnh (Potency) | 23 |
| 3.2.2. | Các Phương pháp Khác (Other Methods) | 26 |
| 3.3. | Các Phép Kiểm Định Thống Kê (Statistical Tests) | 41 |
| 3.3.1. | Quy trình Kiểm định Tổng quát để Nghiên cứu Dữ liệu Ngẫu nhiên (General Test Procedures for Studying Random Data) | 41 |
| 3.3.2. | Các Phép Kiểm định Thực nghiệm (Empirical Tests) | 61 |
| \*3.3.3. | Các Phép Kiểm định Lý thuyết (Theoretical Tests) | 80 |
| 3.3.4. | Phép Kiểm định Phổ (The Spectral Test) | 93 |
| 3.4. | Các Loại Đại Lượng Ngẫu Nhiên Khác (Other Types of Random Quantities) | 119 |
| 3.4.1. | Các Phân phối Số (Numerical Distributions) | 119 |
| 3.4.2. | Lấy mẫu Ngẫu nhiên và Tráo bài (Random Sampling and Shuffling) | 142 |
| \*3.5. | Thế Nào Là Một Dãy Ngẫu Nhiên? (What Is a Random Sequence?) | 149 |
| 3.6. | Tóm Tắt (Summary) | 184 |
| **Chương 4** | **Số Học (Arithmetic)** | **194** |
| 4.1. | Các Hệ Thống Số Theo Vị Trí (Positional Number Systems) | 195 |
| 4.2. | Số Học Dấu Phẩy Động (Floating Point Arithmetic) | 214 |
| 4.2.1. | Tính toán Độ chính xác Đơn (Single-Precision Calculations) | 214 |
| 4.2.2. | Độ chính xác của Số học Dấu phẩy động (Accuracy of Floating Point Arithmetic) | 229 |
| \*4.2.3. | Tính toán Độ chính xác Kép (Double-Precision Calculations) | 246 |
| 4.2.4. | Phân phối của các Số Dấu phẩy động (Distribution of Floating Point Numbers) | 253 |
| 4.3. | Số Học Đa Độ Chính Xác (Multiple Precision Arithmetic) | 265 |
| 4.3.1. | Các Thuật toán Cổ điển (The Classical Algorithms) | 265 |
| \*4.3.2. | Số học Mô-đun (Modular Arithmetic) | 284 |
| \*4.3.3. | Chúng ta có thể Nhân Nhanh đến Mức nào? (How Fast Can We Multiply?) | 294 |
| 4.4. | Chuyển Đổi Cơ Số (Radix Conversion) | 319 |
| 4.5. | Số Học Hữu Tỷ (Rational Arithmetic) | 330 |
| 4.5.1. | Phân số (Fractions) | 330 |
| 4.5.2. | Ước số Chung Lớn nhất (The Greatest Common Divisor) | 333 |
| \*4.5.3. | Phân tích Thuật toán Euclid (Analysis of Euclid's Algorithm) | 356 |
| 4.5.4. | Phân tích thành Thừa số Nguyên tố (Factoring into Primes) | 379 |

<!-- [Vol. 2 | Book Page xiii | PDF Page 11] -->

| Mục | Tiêu đề | Trang |
| :--- | :--- | ---: |
| 4.6. | Số Học Đa Thức (Polynomial Arithmetic) | 418 |
| 4.6.1. | Phép chia Đa thức (Division of Polynomials) | 420 |
| \*4.6.2. | Phân tích Đa thức thành Nhân tử (Factorization of Polynomials) | 439 |
| 4.6.3. | Tính giá trị Lũy thừa (Evaluation of Powers) | 461 |
| 4.6.4. | Tính giá trị Đa thức (Evaluation of Polynomials) | 485 |
| \*4.7. | Thao Tác Trên Chuỗi Lũy Thừa (Manipulation of Power Series) | 525 |
| **Lời Giải Bài Tập (Answers to Exercises)** | | **538** |
| **Phụ lục A** | **Các Bảng Đại Lượng Số (Tables of Numerical Quantities)** | **726** |
| 1. | Các Hằng số Cơ bản — hệ thập phân (Fundamental Constants, decimal) | 726 |
| 2. | Các Hằng số Cơ bản — hệ bát phân (Fundamental Constants, octal) | 727 |
| 3. | Số Điều hòa, Số Bernoulli, Số Fibonacci (Harmonic Numbers, Bernoulli Numbers, Fibonacci Numbers) | 728 |
| **Phụ lục B** | **Chỉ Mục Các Ký Hiệu (Index to Notations)** | **730** |
| **Chỉ Mục và Bảng Thuật Ngữ (Index and Glossary)** | | **735** |

---

<!-- [Vol. 2 | Book Page xiv | PDF Page 12] -->

![Các chữ số nhân cách hóa từ 1 đến 9 của JMK và JSK.](../../assets/vol2/fig_00_numbers_illustration.png)
