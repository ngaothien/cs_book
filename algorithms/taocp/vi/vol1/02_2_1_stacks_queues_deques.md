<!-- [Vol. 1 | Book Page 238 | PDF Page 254] -->

## 2.2. DANH SÁCH TUYẾN TÍNH

### 2.2.1. Ngăn xếp, Hàng đợi và Hàng đợi hai đầu

DỮ LIỆU THƯỜNG CÓ nhiều thông tin cấu trúc hơn hẳn những gì chúng ta thực sự muốn biểu diễn trực tiếp trong máy tính. Chẳng hạn, mỗi nút "quân bài" trong mục trước có một trường `NEXT` để chỉ định quân bài nào nằm ngay bên dưới nó trong chồng bài, nhưng chúng ta đã không cung cấp cách trực tiếp nào để tìm xem quân bài nào (nếu có) nằm *phía trên* một quân bài cho trước, hoặc để tìm xem một quân bài cho trước đang nằm ở chồng bài nào. Và dĩ nhiên chúng ta đã hoàn toàn lược bỏ hầu hết các đặc trưng của những quân bài *thực tế*: các chi tiết hoa văn ở mặt sau, mối quan hệ với các vật thể khác trong căn phòng nơi ván bài đang diễn ra, từng phân tử riêng lẻ cấu tạo nên quân bài, v.v. Có thể hình dung rằng những thông tin cấu trúc như vậy sẽ có liên quan trong một số ứng dụng máy tính nhất định, nhưng hiển nhiên chúng ta không bao giờ muốn lưu trữ *tất cả* cấu trúc hiện diện trong mọi tình huống. Thật vậy, đối với hầu hết các tình huống chơi bài, chúng ta sẽ không cần đến toàn bộ các dữ kiện được giữ lại trong ví dụ trước đó; trường `TAG`, vốn cho biết một quân bài đang ngửa hay úp, thường sẽ không cần thiết.

Trong mỗi trường hợp, chúng ta phải quyết định xem cần biểu diễn bao nhiêu cấu trúc trong các bảng của mình, và làm cho mỗi mẩu thông tin có thể truy cập được đến mức độ nào. Để đưa ra những quyết định như vậy, chúng ta cần biết những phép toán nào sẽ được thực hiện trên dữ liệu. Do đó, đối với mỗi bài toán được xem xét trong chương này, chúng ta *không chỉ xem xét cấu trúc dữ liệu mà còn xem xét cả lớp các phép toán sẽ được thực hiện trên dữ liệu đó*; việc thiết kế các biểu diễn máy tính phụ thuộc vào chức năng mong muốn của dữ liệu cũng như vào các tính chất nội tại của nó. Quả thực, việc nhấn mạnh vào công năng cũng như hình thức là điều cốt lõi đối với các bài toán thiết kế nói chung.

Để minh họa rõ hơn điểm này, chúng ta hãy xem xét một khía cạnh liên quan trong thiết kế phần cứng máy tính. Bộ nhớ máy tính thường được phân loại thành "bộ nhớ truy cập ngẫu nhiên" (*random access memory*), giống như bộ nhớ chính của `MIX`; hoặc "bộ nhớ chỉ đọc" (*read-only memory*), vốn được cho là chứa thông tin về cơ bản không đổi; hoặc "bộ nhớ phụ dung lượng lớn" (*secondary bulk memory*), giống như các ổ đĩa của `MIX`, không thể truy cập ở tốc độ cao mặc dù có thể lưu trữ lượng thông tin lớn; hoặc "bộ nhớ liên kết" (*associative memory*), gọi chính xác hơn là "bộ nhớ định địa chỉ theo nội dung" (*content-addressed memory*), trong đó thông tin được định địa chỉ theo giá trị của nó thay vì theo vị trí của nó; v.v. Chức năng dự kiến của mỗi loại bộ nhớ quan trọng đến mức nó đi vào chính tên gọi của loại bộ nhớ cụ thể đó; tất cả những thiết bị này đều là các đơn vị "bộ nhớ", nhưng mục đích sử dụng của chúng ảnh hưởng sâu sắc đến thiết kế và chi phí của chúng.

Một *danh sách tuyến tính* (*linear list*) là một dãy gồm $n \ge 0$ nút $\texttt{X[1]}, \texttt{X[2]}, \dots, \texttt{X[}n\texttt{]}$ mà các tính chất cấu trúc thiết yếu của nó chỉ liên quan đến các vị trí tương đối giữa các mục khi chúng xuất hiện trên một đường thẳng. Những điều duy nhất chúng ta quan tâm trong các cấu trúc như vậy là các sự kiện rằng: nếu $n > 0$, $\texttt{X[1]}$ là nút đầu tiên và $\texttt{X[}n\texttt{]}$ là nút cuối cùng; và nếu $1 < k < n$, nút thứ $k$ là $\texttt{X[}k\texttt{]}$ có nút đứng liền trước là $\texttt{X[}k - 1\texttt{]}$ và nút đứng liền sau là $\texttt{X[}k + 1\texttt{]}$.

Các phép toán mà chúng ta có thể muốn thực hiện trên các danh sách tuyến tính bao gồm, chẳng hạn, những phép toán sau đây.

- i) Truy cập tới nút thứ $k$ của danh sách để kiểm tra và/hoặc thay đổi nội dung các trường của nó.

<!-- [Vol. 1 | Book Page 239 | PDF Page 255] -->

- ii) Chèn một nút mới vào ngay trước hoặc ngay sau nút thứ $k$.
- iii) Xóa nút thứ $k$.
- iv) Gộp hai hay nhiều danh sách tuyến tính thành một danh sách tuyến tính duy nhất.
- v) Tách một danh sách tuyến tính thành hai hay nhiều danh sách.
- vi) Tạo một bản sao của một danh sách tuyến tính.
- vii) Xác định số lượng nút trong một danh sách.
- viii) Sắp xếp các nút của danh sách theo thứ tự tăng dần dựa trên một số trường nhất định của các nút.
- ix) Tìm kiếm trong danh sách sự xuất hiện của một nút có một giá trị cụ thể nào đó ở một trường nào đó.

Trong các phép toán (i), (ii), và (iii), các trường hợp đặc biệt $k = 1$ và $k = n$ có tầm quan trọng hàng đầu, vì phần tử đầu tiên và phần tử cuối cùng của một danh sách tuyến tính có thể dễ tiếp cận hơn so với một phần tử tổng quát. Chúng ta sẽ không thảo luận các phép toán (viii) và (ix) trong chương này, vì những chủ đề đó lần lượt là đối tượng của Chương 5 và Chương 6.

Một ứng dụng máy tính hiếm khi đòi hỏi tất cả chín phép toán này ở mức độ tổng quát đầy đủ của chúng, vì vậy chúng ta thấy có rất nhiều cách để biểu diễn các danh sách tuyến tính tùy thuộc vào lớp các phép toán nào được thực hiện thường xuyên nhất. Rất khó thiết kế một phương pháp biểu diễn duy nhất cho các danh sách tuyến tính mà trong đó tất cả các phép toán này đều hiệu quả; chẳng hạn, khả năng truy cập tới nút thứ $k$ của một danh sách dài với $k$ ngẫu nhiên là tương đối khó thực hiện nếu đồng thời chúng ta lại chèn và xóa các mục ở giữa danh sách. Do đó, chúng ta phân biệt giữa các kiểu danh sách tuyến tính tùy thuộc vào các phép toán chính sẽ được thực hiện, giống hệt như chúng ta đã lưu ý rằng các bộ nhớ máy tính được phân biệt theo các ứng dụng dự kiến của chúng.

Các danh sách tuyến tính mà trong đó việc chèn, xóa và truy cập giá trị hầu như luôn diễn ra ở nút đầu tiên hoặc nút cuối cùng được bắt gặp rất thường xuyên, và chúng ta đặt cho chúng những tên gọi đặc biệt:

- Một *ngăn xếp* (*stack*) là một danh sách tuyến tính mà mọi phép chèn và xóa (và thông thường là mọi phép truy cập) đều được thực hiện tại một đầu của danh sách.
- Một *hàng đợi* (*queue*) là một danh sách tuyến tính mà mọi phép chèn đều được thực hiện tại một đầu của danh sách; mọi phép xóa (và thông thường là mọi phép truy cập) đều được thực hiện tại đầu kia.
- Một *hàng đợi hai đầu* (*deque* — viết tắt của "double-ended queue") là một danh sách tuyến tính mà mọi phép chèn và xóa (và thông thường là mọi phép truy cập) đều được thực hiện tại hai đầu của danh sách.

Do đó, một hàng đợi hai đầu (*deque*) tổng quát hơn một ngăn xếp hoặc một hàng đợi; nó có một số tính chất chung với một bộ bài (*deck of cards*), và trong tiếng Anh nó được phát âm theo cùng một cách. Chúng ta cũng phân biệt các hàng đợi hai đầu *hạn chế đầu ra* (*output-restricted*) hoặc *hạn chế đầu vào* (*input-restricted*), trong đó các phép xóa hoặc phép chèn, tương ứng, chỉ được phép diễn ra tại một đầu.

Trong một số ngành học, từ "hàng đợi" (*queue*) đã được sử dụng theo một nghĩa rộng hơn nhiều, để mô tả bất kỳ loại danh sách nào chịu tác động của việc chèn và xóa; các trường hợp đặc biệt được xác định ở trên khi đó được gọi là các "quy tắc hàng đợi" (*queuing disciplines*) khác nhau. Tuy nhiên, trong cuốn sách này chúng ta chỉ sử dụng thuật ngữ "hàng đợi" theo nghĩa hẹp, tương tự như những hàng người trật tự đang xếp hàng chờ được phục vụ.

<!-- [Vol. 1 | Book Page 240 | PDF Page 256] -->

![Hình 1. Một ngăn xếp được biểu diễn như một mạng chuyển ray đường sắt.](../../assets/vol1/fig_02_01_stack_railway.png)

**Hình 1.** Một ngăn xếp được biểu diễn như một mạng chuyển ray đường sắt.

Đôi khi sẽ rất hữu ích nếu hiểu cơ chế của một ngăn xếp thông qua hình ảnh tương tự từ việc chuyển ray các toa tàu hỏa, như được gợi ý bởi E. W. Dijkstra (xem Hình 1). Một bức tranh tương ứng cho hàng đợi hai đầu được hiển thị trong Hình 2.

![Hình 2. Một hàng đợi hai đầu được biểu diễn như một mạng chuyển ray đường sắt.](../../assets/vol1/fig_02_02_deque_railway.png)

**Hình 2.** Một hàng đợi hai đầu được biểu diễn như một mạng chuyển ray đường sắt.

Với một ngăn xếp, chúng ta luôn lấy ra mục "trẻ nhất" hiện có trong danh sách, tức là mục vừa được chèn vào gần đây hơn bất kỳ mục nào khác. Với một hàng đợi, điều ngược lại hoàn toàn đúng: Mục "già nhất" luôn được lấy ra; các nút rời khỏi danh sách theo đúng thứ tự mà chúng đã đi vào.

Nhiều người khi độc lập nhận ra tầm quan trọng của ngăn xếp và hàng đợi đã đặt cho chúng những cái tên khác: Ngăn xếp từng được gọi là danh sách đẩy xuống (*push-down lists*), bộ nhớ đảo ngược (*reversion storages*), hầm chứa (*cellars*), kho lồng nhau (*nesting stores*), chồng (*piles*), danh sách vào-sau-ra-trước ("LIFO" — *last-in-first-out*), và thậm chí là danh sách yo-yo (*yo-yo lists*). Hàng đợi đôi khi được gọi là kho vòng (*circular stores*) hoặc danh sách vào-trước-ra-trước ("FIFO" — *first-in-first-out*). Các thuật ngữ LIFO và FIFO đã được các kế toán viên sử dụng trong nhiều năm làm tên của các phương pháp định giá hàng tồn kho. Một thuật ngữ khác nữa, "kệ" (*shelf*), đã được áp dụng cho các hàng đợi hai đầu hạn chế đầu ra, và các hàng đợi hai đầu hạn chế đầu vào từng được gọi là "cuộn giấy" (*scrolls* hoặc *rolls*). Sự đa dạng về tên gọi này tự thân nó đã rất thú vị, vì nó là bằng chứng cho thấy tầm quan trọng của các khái niệm này. Các từ ngăn xếp (*stack*) và hàng đợi (*queue*) đang dần trở thành thuật ngữ tiêu chuẩn; trong số tất cả các từ khác được liệt kê ở trên, chỉ có "danh sách đẩy xuống" (*push-down list*) là vẫn còn tương đối phổ biến, đặc biệt là trong mối liên hệ với lý thuyết ôtômát.

Ngăn xếp nảy sinh khá thường xuyên trong thực tế. Chẳng hạn, chúng ta có thể duyệt qua một tập dữ liệu và lưu lại một danh sách các điều kiện ngoại lệ hoặc những việc cần làm sau; sau khi xử lý xong tập dữ liệu ban đầu, chúng ta có thể thực hiện phần việc xử lý còn lại bằng cách

<!-- [Vol. 1 | Book Page 241 | PDF Page 257] -->

quay lại danh sách đó, lấy ra các mục cho đến khi nó trở nên rỗng. (Bài toán "điểm yên ngựa", bài tập 1.3.2–10, là một ví dụ của tình huống này.) Cả ngăn xếp lẫn hàng đợi đều phù hợp cho một danh sách như vậy, nhưng ngăn xếp nhìn chung thuận tiện hơn. Tất cả chúng ta đều có những "ngăn xếp" trong tâm trí khi giải quyết các vấn đề: Vấn đề này dẫn đến vấn đề khác và vấn đề đó lại dẫn đến vấn đề khác nữa; chúng ta chất chồng các bài toán và bài toán con lên nhau rồi loại bỏ chúng khi chúng được giải quyết xong. Tương tự, quá trình đi vào và rời khỏi các chương trình con trong khi thực thi một chương trình máy tính cũng có hành vi giống như ngăn xếp. Ngăn xếp đặc biệt hữu ích cho việc xử lý các ngôn ngữ có cấu trúc lồng nhau, chẳng hạn như các ngôn ngữ lập trình, các biểu thức số học, và cấu trúc câu lồng "Schachtelsätze" trong văn chương tiếng Đức. Nhìn chung, ngăn xếp xuất hiện thường xuyên nhất trong mối liên hệ với các thuật toán đệ quy tường minh hoặc ẩn, và chúng ta sẽ thảo luận kỹ lưỡng mối liên hệ này trong Chương 8.

![Hình 3. Ba lớp danh sách tuyến tính quan trọng.](../../assets/vol1/fig_02_03_linear_lists.png)

**Hình 3.** Ba lớp danh sách tuyến tính quan trọng.

Một hệ thuật ngữ đặc biệt thường được sử dụng khi các thuật toán quy chiếu tới những cấu trúc này: Chúng ta đặt một mục lên *đỉnh* (*top*) của một ngăn xếp, hoặc lấy mục ở đỉnh ra (xem Hình 3a). *Đáy* (*bottom*) của ngăn xếp là mục ít có khả năng tiếp cận nhất, và nó sẽ không được lấy ra cho đến khi tất cả các mục khác đã bị xóa hết. (Người ta thường nói rằng họ *đẩy* (*push*) một mục *xuống* ngăn xếp, và *bật* (*pop*) ngăn xếp *lên* khi mục trên đỉnh bị xóa. Thuật ngữ này bắt nguồn từ sự tương tự với những chồng đĩa có lò xo thường thấy trong các quán ăn tự phục vụ. Sự ngắn gọn của hai từ "push" và "pop" có những ưu điểm của nó, nhưng các thuật ngữ này lại hàm ý sai lệch về một sự dịch chuyển của toàn bộ danh sách bên trong bộ nhớ máy tính. Chẳng có gì bị đẩy vật lý xuống dưới cả; các mục được thêm vào ở phía trên đỉnh, giống như trong các đống cỏ khô hay các chồng hộp.) Với hàng đợi, chúng ta nói về *đầu* (*front*) và *cuối* (*rear*) của hàng đợi; mọi thứ đi vào ở phía cuối và được lấy ra khi cuối cùng chúng tiến tới vị trí đầu hàng (xem Hình 3b). Khi quy chiếu tới hàng đợi hai đầu, chúng ta nói về đầu *trái* (*left*) và đầu *phải* (*right*) (Hình 3c). Các khái niệm đỉnh, đáy, đầu, và cuối đôi khi được áp dụng

<!-- [Vol. 1 | Book Page 242 | PDF Page 258] -->

cho các hàng đợi hai đầu đang được sử dụng như ngăn xếp hoặc hàng đợi, mà không có quy ước tiêu chuẩn nào về việc đỉnh, đầu, và cuối nên xuất hiện ở bên trái hay bên phải.

Như vậy chúng ta thấy thật dễ dàng sử dụng vô số từ ngữ mô tả phong phú từ ngôn ngữ đời thường trong các thuật toán của mình: thuật ngữ "trên-dưới" cho ngăn xếp, thuật ngữ "xếp hàng chờ đợi" cho hàng đợi, và thuật ngữ "trái-phải" cho hàng đợi hai đầu.

Một chút ký hiệu bổ sung đã chứng tỏ sự thuận tiện khi làm việc với ngăn xếp và hàng đợi: Chúng ta viết

$$A \Leftarrow x \tag{1}$$

(khi $A$ là một ngăn xếp) để chỉ rằng giá trị $x$ được *chèn* lên đỉnh của ngăn xếp $A$, hoặc (khi $A$ là một hàng đợi) để chỉ rằng $x$ được *chèn* vào cuối hàng đợi. Tương tự, ký hiệu

$$x \Leftarrow A \tag{2}$$

được dùng để chỉ rằng biến $x$ được đặt bằng giá trị ở đỉnh của ngăn xếp $A$ hoặc ở đầu của hàng đợi $A$, và giá trị này bị *xóa* khỏi $A$. Ký hiệu $(2)$ là vô nghĩa khi $A$ rỗng — tức là khi $A$ không chứa giá trị nào.

Nếu $A$ là một ngăn xếp khác rỗng, chúng ta có thể viết

$$\operatorname{top}(A) \tag{3}$$

để biểu thị phần tử trên đỉnh của nó.

### BÀI TẬP

**1.** $[06]$ Một hàng đợi hai đầu hạn chế đầu vào là một danh sách tuyến tính trong đó các mục chỉ có thể được chèn vào ở một đầu nhưng có thể được lấy ra từ một trong hai đầu; rõ ràng một hàng đợi hai đầu hạn chế đầu vào có thể hoạt động như một ngăn xếp hoặc như một hàng đợi, nếu chúng ta nhất quán lấy tất cả các mục ra từ một trong hai đầu. Liệu một hàng đợi hai đầu hạn chế đầu ra có thể được vận hành vừa như một ngăn xếp vừa như một hàng đợi hay không?

**► 2.** $[15]$ Hãy tưởng tượng bốn toa tàu hỏa được đặt ở phía đầu vào của đường ray trong Hình 1, được đánh số $1, 2, 3,$ và $4$, từ trái sang phải. Giả sử chúng ta thực hiện dãy thao tác sau đây (tương thích với hướng của các mũi tên trong sơ đồ và không đòi hỏi các toa tàu phải "nhảy qua" các toa khác): (a) đưa toa 1 vào ngăn xếp; (b) đưa toa 2 vào ngăn xếp; (c) đưa toa 2 ra đầu ra; (d) đưa toa 3 vào ngăn xếp; (e) đưa toa 4 vào ngăn xếp; (f) đưa toa 4 ra đầu ra; (g) đưa toa 3 ra đầu ra; (h) đưa toa 1 ra đầu ra.

Kết quả của những thao tác này là thứ tự ban đầu của các toa tàu, $1234$, đã bị đổi thành $2431$. *Mục đích của bài tập này và các bài tập tiếp theo là khảo sát xem những hoán vị nào có thể thu được theo cách như vậy từ các ngăn xếp, hàng đợi, hoặc hàng đợi hai đầu.*

Nếu có sáu toa tàu hỏa được đánh số $123456$, liệu chúng có thể được hoán vị thành thứ tự $325641$ hay không? Liệu chúng có thể được hoán vị thành thứ tự $154623$ hay không? (Trong trường hợp có thể, hãy chỉ ra cách thực hiện.)

**3.** $[25]$ Các thao tác từ (a) đến (h) trong bài tập trước có thể được mô tả ngắn gọn hơn nhiều bằng mã $\texttt{SSXSSXXX}$, trong đó $\texttt{S}$ viết tắt cho "đưa một toa tàu từ đầu vào vào ngăn xếp", và $\texttt{X}$ viết tắt cho "đưa một toa tàu từ ngăn xếp ra đầu ra". Một số dãy gồm các chữ $\texttt{S}$ và $\texttt{X}$ chỉ định những thao tác vô nghĩa, vì có thể không có toa tàu nào sẵn có trên đường ray được chỉ định; chẳng hạn, dãy $\texttt{SXXSSXXS}$ không thể thực hiện được, vì chúng ta giả sử rằng ngăn xếp ban đầu rỗng.

<!-- [Vol. 1 | Book Page 243 | PDF Page 259] -->

Chúng ta hãy gọi một dãy gồm các chữ $\texttt{S}$ và $\texttt{X}$ là *chấp nhận được* (*admissible*) nếu nó chứa $n$ chữ $\texttt{S}$ và $n$ chữ $\texttt{X}$, đồng thời không chỉ định thao tác nào không thể thực hiện được. Hãy phát biểu một quy tắc giúp dễ dàng phân biệt giữa các dãy chấp nhận được và các dãy không chấp nhận được; hơn nữa, hãy chứng minh rằng không có hai dãy chấp nhận được khác nhau nào lại cho ra cùng một hoán vị đầu ra.

**4.** $[M34]$ Hãy tìm một công thức đơn giản cho $a_n$, số lượng các hoán vị trên $n$ phần tử có thể thu được bằng một ngăn xếp giống như trong bài tập 2.

**► 5.** $[M28]$ Hãy chứng minh rằng có thể thu được một hoán vị $p_1 p_2 \dots p_n$ từ $1 2 \dots n$ bằng cách sử dụng một ngăn xếp khi và chỉ khi không tồn tại các chỉ số $i < j < k$ sao cho $p_j < p_k < p_i$.

**6.** $[00]$ Xét bài toán ở bài tập 2, với một hàng đợi được thay thế cho ngăn xếp. Những hoán vị nào của $1 2 \dots n$ có thể thu được khi sử dụng một hàng đợi?

**► 7.** $[25]$ Xét bài toán ở bài tập 2, với một hàng đợi hai đầu được thay thế cho ngăn xếp. (a) Hãy tìm một hoán vị của $1234$ có thể thu được bằng một hàng đợi hai đầu hạn chế đầu vào, nhưng không thể thu được bằng một hàng đợi hai đầu hạn chế đầu ra. (b) Hãy tìm một hoán vị của $1234$ có thể thu được bằng một hàng đợi hai đầu hạn chế đầu ra nhưng không thể thu được bằng một hàng đợi hai đầu hạn chế đầu vào. [Hệ quả của (a) và (b) là chắc chắn có một sự khác biệt giữa hàng đợi hai đầu hạn chế đầu vào và hàng đợi hai đầu hạn chế đầu ra.] (c) Hãy tìm một hoán vị của $1234$ không thể thu được bằng cả hàng đợi hai đầu hạn chế đầu vào lẫn hàng đợi hai đầu hạn chế đầu ra.

**8.** $[22]$ Có hoán vị nào của $1 2 \dots n$ không thể thu được khi sử dụng một hàng đợi hai đầu không bị hạn chế cả đầu vào lẫn đầu ra hay không?

**9.** $[M20]$ Gọi $b_n$ là số lượng các hoán vị trên $n$ phần tử thu được bằng cách sử dụng một hàng đợi hai đầu hạn chế đầu vào. (Lưu ý rằng $b_4 = 22$, như đã chỉ ra trong bài tập 7.) Hãy chứng minh rằng $b_n$ cũng là số lượng các hoán vị trên $n$ phần tử thu được bằng một hàng đợi hai đầu hạn chế *đầu ra*.

**10.** $[M25]$ (Xem bài tập 3.) Gọi $\texttt{S}$, $\texttt{Q}$, và $\texttt{X}$ lần lượt biểu thị các thao tác chèn một phần tử vào đầu bên trái, chèn một phần tử vào đầu bên phải, và lấy một phần tử ra từ đầu bên trái của một hàng đợi hai đầu hạn chế đầu ra. Chẳng hạn, dãy $\texttt{QQXSXSXX}$ sẽ biến đổi dãy đầu vào $1234$ thành $1342$. Dãy $\texttt{SXQSXSXX}$ cũng cho cùng phép biến đổi đó.

Hãy tìm một cách định nghĩa khái niệm về một dãy *chấp nhận được* (*admissible*) gồm các ký hiệu $\texttt{S}$, $\texttt{Q}$, và $\texttt{X}$, sao cho tính chất sau đây thỏa mãn: Mọi hoán vị của $n$ phần tử có thể đạt được bằng một hàng đợi hai đầu hạn chế đầu ra đều tương ứng với đúng một dãy chấp nhận được duy nhất.

**► 11.** $[M40]$ Như một hệ quả của bài tập 9 và bài tập 10, số $b_n$ chính là số lượng các dãy chấp nhận được có độ dài $2n$. Hãy tìm dạng đóng cho hàm sinh $\sum_{n \ge 0} b_n z^n$.

**12.** $[HM34]$ Hãy tính các giá trị tiệm cận của các đại lượng $a_n$ và $b_n$ trong bài tập 4 và bài tập 11.

**13.** $[M48]$ Có bao nhiêu hoán vị của $n$ phần tử có thể thu được bằng cách sử dụng một hàng đợi hai đầu tổng quát? [Xem Rosenstiehl và Tarjan, *J. Algorithms* **5** (1984), 389–390, về một thuật toán quyết định trong $O(n)$ bước xem một hoán vị cho trước có thể thu được hay không.]

**► 14.** $[26]$ Giả sử bạn chỉ được phép sử dụng các ngăn xếp làm cấu trúc dữ liệu. Làm thế nào bạn có thể cài đặt một hàng đợi một cách hiệu quả bằng hai ngăn xếp?
