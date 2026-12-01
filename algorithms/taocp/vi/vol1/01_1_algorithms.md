<!-- [Vol. 1 | Book Page 1 | PDF Page 17] -->

# CHƯƠNG MỘT: CÁC KHÁI NIỆM CƠ BẢN (BASIC CONCEPTS)

> *Nhiều người không thông thạo nghiên cứu toán học thường tưởng rằng vì công việc của [Máy Phân tích của Babbage] là đưa ra kết quả dưới dạng ký hiệu số, nên bản chất các quá trình của nó ắt hẳn phải là số học và tính toán số, thay vì đại số và giải tích. Đây là một sai lầm. Cỗ máy có thể sắp xếp và kết hợp các đại lượng số của nó hệt như thể chúng là các chữ cái hay bất kỳ ký hiệu tổng quát nào khác; và trên thực tế, nó hoàn toàn có thể xuất ra kết quả dưới dạng ký hiệu đại số nếu được trang bị tương ứng.*
> — AUGUSTA ADA, Nữ bá tước vùng Lovelace (1844)

> *Hãy tự rèn luyện mình, vì lòng trời, từ những điều nhỏ nhặt; rồi từ đó tiến tới những điều lớn lao hơn.*
> — EPICTETUS (*Discourses* IV.i)

---

## 1.1. THUẬT TOÁN (ALGORITHMS)

KHÁI NIỆM về một *thuật toán* (*algorithm*) là nền tảng cho toàn bộ lĩnh vực lập trình máy tính, vì vậy chúng ta nên bắt đầu bằng việc phân tích kỹ lưỡng khái niệm này.

Bản thân từ "algorithm" khá thú vị; thoạt nhìn có vẻ như ai đó định viết từ "logarithm" nhưng lại làm xáo trộn bốn chữ cái đầu tiên. Từ này thậm chí vẫn chưa xuất hiện trong từ điển *Webster's New World Dictionary* cho đến tận năm 1957; chúng ta chỉ tìm thấy dạng cổ hơn của nó là "algorism" với nghĩa cổ xưa là quá trình thực hiện số học bằng các chữ số Ả Rập. Trong thời Trung Cổ, những người dùng bàn tính (*abacists*) tính toán trên bàn tính còn các *algorists* thì tính toán bằng *algorism*. Đến thời Phục Hưng, nguồn gốc của từ này trở nên mơ hồ, và các nhà ngôn ngữ học thời kỳ đầu đã cố đoán nguyên gốc của nó bằng cách ghép các từ như *algiros* [đau đớn] $+$ *arithmos* [con số]; những người khác lại phủ nhận và cho rằng từ này bắt nguồn từ "Vua Algor xứ Castile". Cuối cùng, các nhà sử học toán học đã tìm ra nguồn gốc thực sự của từ *algorism*: Nó xuất phát từ tên của một tác giả sách giáo khoa nổi tiếng người Ba Tư, Abū 'Abd Allāh Muḥammad ibn Mūsā al-Khwārizmī (khoảng năm 825) — dịch sát nghĩa là "Cha của Abdullah, Mohammed, con trai của Moses, người vùng Khwārizm". Biển Aral ở Trung Á từng được biết đến với tên gọi Hồ Khwārizm, và vùng Khwārizm nằm ở lưu vực sông Amu ngay phía nam biển đó. Al-Khwārizmī đã viết cuốn sách lừng danh *Kitab al jabr wa'l-muqābala* ("Các quy tắc khôi phục và cân bằng"); một từ khác là "algebra" (đại số) cũng bắt nguồn từ nhan đề cuốn sách này của ông — vốn là một công trình nghiên cứu có hệ thống về cách giải phương trình bậc nhất và bậc hai. [Để xem các ghi chú về cuộc đời và sự nghiệp của al-Khwārizmī, xem H. Zemanek, *Lecture Notes in Computer Science* **122** (1981), 1–81.]

<!-- [Vol. 1 | Book Page 2 | PDF Page 18] -->

Dần dần, hình thức và ý nghĩa của từ *algorism* bị biến dạng; như từ điển *Oxford English Dictionary* giải thích, từ này "đã trải qua nhiều sự biến tướng ngụy từ nguyên học, bao gồm cả dạng gần đây là *algorithm*, trong đó nó bị nhầm lẫn một cách có học thức" với gốc từ tiếng Hy Lạp của từ *arithmetic* (số học). Sự thay đổi từ "algorism" sang "algorithm" này không khó hiểu khi xét đến thực tế là người ta đã quên mất nguồn gốc ban đầu của từ đó. Một cuốn từ điển toán học tiếng Đức thời kỳ đầu, *Vollständiges mathematisches Lexicon* (Leipzig: 1747), đã đưa ra định nghĩa sau cho từ *Algorithmus*: "Dưới tên gọi này là sự kết hợp các khái niệm của bốn phép tính số học, cụ thể là phép cộng, phép nhân, phép trừ và phép chia." Cụm từ tiếng Latin *algorithmus infinitesimalis* vào thời đó được dùng để chỉ "các phương pháp tính toán với những đại lượng vô cùng bé, do Leibniz phát minh".

Đến năm 1950, từ *algorithm* thường được gắn liền nhất với *thuật toán Euclid* (*Euclid's algorithm*), một quy trình tìm ước số chung lớn nhất (*greatest common divisor*) của hai số xuất hiện trong bộ *Cơ sở* (*Elements*) của Euclid (Quyển 7, Mệnh đề 1 và 2). Sẽ rất bổ ích nếu trình bày thuật toán Euclid tại đây:

**Thuật toán E** (*Thuật toán Euclid — Euclid's algorithm*). Cho hai số nguyên dương $m$ và $n$, hãy tìm *ước số chung lớn nhất* của chúng, tức là số nguyên dương lớn nhất chia hết cả $m$ và $n$.

- **E1.** [Tìm số dư.] Chia $m$ cho $n$ và gọi $r$ là số dư. (Ta sẽ có $0 \le r < n$.)
- **E2.** [Kiểm tra bằng 0?] Nếu $r = 0$, thuật toán kết thúc; $n$ là kết quả.
- **E3.** [Thu gọn.] Đặt $m \leftarrow n$, $n \leftarrow r$, và quay lại bước E1. $\blacksquare$

Tất nhiên, Euclid không trình bày thuật toán của ông theo đúng cách thức này. Định dạng ở trên minh họa phong cách mà tất cả các thuật toán xuyên suốt bộ sách này sẽ được trình bày.

Mỗi thuật toán chúng ta xét đều được gán một chữ cái định danh (chữ E trong ví dụ trên), và các bước của thuật toán được xác định bởi chữ cái này theo sau là một con số (E1, E2, E3). Các chương được chia thành các mục đánh số; trong phạm vi một mục, các thuật toán chỉ được gọi bằng chữ cái, nhưng khi thuật toán được tham chiếu ở các mục khác, số hiệu mục tương ứng sẽ được ghép thêm vào. Ví dụ, hiện tại chúng ta đang ở Mục 1.1; trong mục này thuật toán Euclid được gọi là Thuật toán E, trong khi ở các mục sau nó sẽ được gọi là Thuật toán 1.1E.

Mỗi bước của thuật toán, chẳng hạn như bước E1 ở trên, bắt đầu bằng một cụm từ trong ngoặc vuông tóm tắt ngắn gọn nhất có thể nội dung chính của bước đó. Cụm từ này cũng thường xuất hiện trong *lưu đồ* (*flow chart*) đi kèm, chẳng hạn như Hình 1, để người đọc có thể hình dung thuật toán một cách trực quan hơn.

Sau cụm từ tóm tắt là phần mô tả bằng lời và ký hiệu về một *hành động* (*action*) cần thực hiện hoặc một quyết định cần đưa ra. Các *chú thích* (*comments*) trong ngoặc đơn, như câu thứ hai ở bước E1, cũng có thể xuất hiện. Các chú thích được đưa vào làm thông tin giải thích thêm cho bước đó, thường chỉ ra những đặc tính bất biến (*invariant characteristics*) nhất định của các biến hoặc mục tiêu hiện tại ở bước đó. Chúng

<!-- [Vol. 1 | Book Page 3 | PDF Page 19] -->

![Fig. 1. Flow chart for Algorithm E.](../../assets/vol1/fig_01_01_algorithm_e.png)

không quy định các hành động thuộc về bản thân thuật toán, mà chỉ nhằm phục vụ lợi ích của người đọc như những gợi ý hỗ trợ việc đọc hiểu.

Mũi tên "$\leftarrow$" ở Bước E3 là phép toán *thay thế* (*replacement*) vô cùng quan trọng, đôi khi còn được gọi là phép *gán* (*assignment*) hoặc *thế* (*substitution*): "$m \leftarrow n$" có nghĩa là giá trị của biến $m$ sẽ được thay thế bằng giá trị hiện tại của biến $n$. Khi Thuật toán E bắt đầu, giá trị của $m$ và $n$ là các số được cho ban đầu; nhưng khi nó kết thúc, các biến đó nhìn chung sẽ mang những giá trị khác. Dấu mũi tên được sử dụng để phân biệt phép thay thế với quan hệ bằng nhau: Chúng ta sẽ không nói "Đặt $m = n$", nhưng có thể sẽ hỏi "Liệu $m = n$?". Dấu "$=$" biểu thị một điều kiện có thể kiểm tra, còn dấu "$\leftarrow$" biểu thị một hành động có thể thực hiện. Phép toán *tăng $n$ thêm một đơn vị* được ký hiệu bởi "$n \leftarrow n + 1$" (đọc là "$n$ được thay thế bởi $n + 1$" hoặc "$n$ nhận giá trị $n + 1$"). Tổng quát, "$\text{biến} \leftarrow \text{công thức}$" có nghĩa là công thức sẽ được tính toán bằng cách sử dụng các giá trị hiện tại của mọi biến xuất hiện trong nó; sau đó kết quả thu được sẽ thay thế giá trị trước đó của biến nằm bên trái mũi tên. Những người chưa qua đào tạo về máy tính đôi khi có xu hướng nói "$n$ trở thành $n + 1$" và viết "$n \rightarrow n + 1$" cho phép toán tăng $n$ thêm một; cách ký hiệu này chỉ dẫn đến sự nhầm lẫn do xung đột với các quy ước chuẩn, và cần phải tránh.

Lưu ý rằng thứ tự của các hành động trong bước E3 là rất quan trọng: "Đặt $m \leftarrow n$, $n \leftarrow r$" hoàn toàn khác với "Đặt $n \leftarrow r$, $m \leftarrow n$", bởi vì cách viết sau hàm ý rằng giá trị trước đó của $n$ đã bị mất trước khi nó kịp dùng để gán cho $m$. Do đó chuỗi thao tác sau tương đương với "Đặt $n \leftarrow r$, $m \leftarrow r$". Khi nhiều biến cùng cần được gán bằng một đại lượng giống nhau, ta có thể dùng nhiều mũi tên liên tiếp; ví dụ, "$n \leftarrow r$, $m \leftarrow r$" có thể được viết là "$n \leftarrow m \leftarrow r$". Để hoán đổi giá trị của hai biến, ta có thể viết "Hoán đổi $m \leftrightarrow n$" ("Exchange $m \leftrightarrow n$"); hành động này cũng có thể được quy định bằng cách sử dụng một biến mới $t$ và viết "Đặt $t \leftarrow m$, $m \leftarrow n$, $n \leftarrow t$".

Một thuật toán bắt đầu tại bước có số thứ tự nhỏ nhất, thường là bước 1, và thực hiện các bước tiếp theo theo thứ tự tuần tự trừ khi có chỉ định khác. Trong bước E3, mệnh lệnh "quay lại bước E1" chỉ rõ thứ tự tính toán một cách hiển nhiên. Trong bước E2, hành động được đặt sau điều kiện "Nếu $r = 0$"; vì vậy nếu $r \ne 0$, phần còn lại của câu đó không được áp dụng và không có hành động nào được thực hiện. Lẽ ra chúng ta có thể viết thêm câu dư thừa là: "Nếu $r \ne 0$, chuyển sang bước E3."

Vạch đứng đậm "$\blacksquare$" xuất hiện ở cuối bước E3 được dùng để biểu thị điểm kết thúc của một thuật toán và tiếp tục phần văn bản chính.

Chúng ta vừa thảo luận hầu hết tất cả các quy ước ký hiệu được sử dụng trong các thuật toán của bộ sách này, ngoại trừ một ký hiệu dùng để chỉ các phần tử "có chỉ số dưới" (*subscripted*) hoặc

<!-- [Vol. 1 | Book Page 4 | PDF Page 20] -->

"được đánh chỉ mục" (*indexed*) thuộc một mảng có thứ tự. Giả sử ta có $n$ đại lượng, $v_1, v_2, \dots, v_n$; thay vì viết $v_j$ cho phần tử thứ $j$, ký hiệu $v[j]$ thường được sử dụng. Tương tự, $a[i, j]$ đôi khi được ưu tiên dùng thay cho ký hiệu hai chỉ số dưới như $a_{ij}$. Đôi lúc các tên gồm nhiều chữ cái được dùng cho biến, thường được viết bằng chữ IN HOA; chẳng hạn `TEMP` có thể là tên một biến dùng để lưu tạm một giá trị vừa tính được, `PRIME[K]` có thể biểu thị số nguyên tố thứ `K`, v.v.

Vậy là đủ cho phần *hình thức* của thuật toán; bây giờ chúng ta hãy *thực thi* một thuật toán. Cần phải nói ngay rằng người đọc *không* nên kỳ vọng đọc một thuật toán như thể đọc một cuốn tiểu thuyết; cố đọc theo kiểu đó sẽ khiến việc hiểu chuyện gì đang diễn ra trở nên khá khó khăn. Một thuật toán phải được tận mắt chạy thử mới hiểu thấu đáo được, và cách tốt nhất để nắm bắt bản chất một thuật toán là chạy thử nó. Người đọc nên luôn lấy giấy bút và tính nháp qua một ví dụ của từng thuật toán ngay khi bắt gặp nó trong sách. Thông thường đề cương của một ví dụ giải sẵn sẽ được đưa ra, hoặc người đọc có thể dễ dàng tự nghĩ ra một ví dụ. Đây là cách đơn giản và nhẹ nhàng nhất để thấu hiểu một thuật toán cho trước, và mọi cách tiếp cận khác nhìn chung đều không mấy hiệu quả.

Vì vậy, chúng ta hãy cùng giải thử một ví dụ của Thuật toán E. Giả sử ta được cho $m = 119$ và $n = 544$; chúng ta sẵn sàng bắt đầu tại bước E1. (Người đọc bây giờ nên dõi theo thuật toán khi chúng tôi tường thuật từng bước một.) Chia $m$ cho $n$ trong trường hợp này khá đơn giản, gần như quá đơn giản, vì thương số bằng $0$ và số dư là $119$. Do đó, $r \leftarrow 119$. Ta chuyển sang bước E2, và vì $r \ne 0$ nên không có hành động nào xảy ra. Ở bước E3 ta đặt $m \leftarrow 544$, $n \leftarrow 119$. Rõ ràng là nếu ban đầu $m < n$, thương số ở bước E1 sẽ luôn bằng $0$ và thuật toán sẽ luôn tiến hành hoán đổi $m$ và $n$ theo cách khá cồng kềnh này. Ta có thể thêm một bước mới:

- **E0.** [Đảm bảo $m \ge n$.] Nếu $m < n$, hoán đổi $m \leftrightarrow n$.

Điều này không làm thay đổi bản chất của thuật toán, ngoại trừ việc làm tăng nhẹ độ dài của nó, đồng thời giảm thời gian chạy trong khoảng một nửa số trường hợp.

Quay lại bước E1, ta thấy rằng $\frac{544}{119} = 4\frac{68}{119}$, do đó $r \leftarrow 68$. Một lần nữa bước E2 không áp dụng được, và tại E3 ta đặt $m \leftarrow 119$, $n \leftarrow 68$. Vòng tiếp theo đặt $r \leftarrow 51$, và sau cùng là $m \leftarrow 68$, $n \leftarrow 51$. Tiếp theo $r \leftarrow 17$, và $m \leftarrow 51$, $n \leftarrow 17$. Cuối cùng, khi chia $51$ cho $17$, ta đặt $r \leftarrow 0$, nên tại bước E2 thuật toán kết thúc. Ước số chung lớn nhất của $119$ và $544$ là $17$.

Đó chính là một thuật toán. Ý nghĩa hiện đại của từ thuật toán (*algorithm*) khá giống với *công thức nấu ăn* (*recipe*), *quy trình* (*process*), *phương pháp* (*method*), *kỹ thuật* (*technique*), *thủ tục* (*procedure*), *thường trình* (*routine*), *trình tự rườm rà* (*rigmarole*), chỉ khác ở chỗ từ "algorithm" mang một sắc thái hàm ý hơi đặc biệt hơn một chút. Bên cạnh việc chỉ là một tập hợp hữu hạn các quy tắc đưa ra một chuỗi các phép toán nhằm giải quyết một loại bài toán cụ thể, một thuật toán còn có năm đặc tính quan trọng:

1) *Tính hữu hạn* (*Finiteness*). Một thuật toán phải luôn kết thúc sau một số hữu hạn bước. Thuật toán E thỏa mãn điều kiện này, bởi vì sau bước E1 giá trị của $r$ *nhỏ hơn* $n$; nên nếu $r \ne 0$, giá trị của $n$ sẽ *giảm đi* ở lần kế tiếp bước E1 được thực hiện. Một dãy giảm thực sự gồm các số nguyên dương bắt buộc phải kết thúc, vì vậy bước E1 chỉ được thực hiện một số hữu hạn lần với bất kỳ giá trị ban đầu

<!-- [Vol. 1 | Book Page 5 | PDF Page 21] -->

nào của $n$. Tuy nhiên, lưu ý rằng số bước có thể lớn tùy ý; những lựa chọn khổng lồ nhất định của $m$ và $n$ sẽ khiến bước E1 phải thực hiện hơn một triệu lần.

(Một thủ tục có đầy đủ mọi đặc trưng của một thuật toán ngoại trừ việc nó có thể thiếu tính hữu hạn được gọi là một *phương pháp tính toán* — *computational method*. Nguyên bản Euclid không chỉ trình bày một thuật toán tìm ước số chung lớn nhất của các con số, mà còn đưa ra một phép dựng hình học rất tương tự để tìm "ước độ đo chung lớn nhất" của độ dài hai đoạn thẳng; đây là một phương pháp tính toán không kết thúc nếu hai độ dài đã cho là vô tỉ với nhau — *incommensurable*. Một ví dụ khác của phương pháp tính toán không kết thúc là *tiến trình phản ứng* — *reactive process*, vốn tương tác liên tục với môi trường của nó.)

2) *Tính xác định* (*Definiteness*). Mỗi bước của một thuật toán phải được định nghĩa một cách chính xác; các hành động cần thực hiện phải được quy định chặt chẽ và không nhập nhằng cho từng trường hợp. Các thuật toán trong bộ sách này hy vọng sẽ đáp ứng tiêu chuẩn đó, nhưng vì chúng được diễn đạt bằng ngôn ngữ tự nhiên (tiếng Anh), nên vẫn có khả năng người đọc không hiểu chính xác tuyệt đối ý đồ của tác giả. Để khắc phục khó khăn này, các *ngôn ngữ lập trình* (*programming languages*) hay *ngôn ngữ máy tính* (*computer languages*) được định nghĩa hình thức đã được thiết kế nhằm đặc tả thuật toán, trong đó mỗi câu lệnh đều mang một ý nghĩa hoàn toàn xác định. Nhiều thuật toán trong bộ sách này sẽ được trình bày bằng cả ngôn ngữ tự nhiên lẫn ngôn ngữ máy tính. Một biểu diễn của phương pháp tính toán trong ngôn ngữ máy tính được gọi là một *chương trình* (*program*).

Trong Thuật toán E, tiêu chuẩn về tính xác định khi áp dụng cho bước E1 có nghĩa là người đọc được giả định hiểu chính xác thế nào là chia $m$ cho $n$ và số dư là gì. Trên thực tế, không có sự thống nhất toàn cầu nào về ý nghĩa của phép chia này nếu $m$ và $n$ không phải là các số nguyên dương; số dư của $-8$ chia cho $-\pi$ là bao nhiêu? Số dư của $59/13$ chia cho $0$ là bao nhiêu? Do đó, tiêu chuẩn về tính xác định đòi hỏi chúng ta phải đảm bảo chắc chắn rằng giá trị của $m$ và $n$ luôn là các số nguyên dương mỗi khi bước E1 chuẩn bị được thực hiện. Điều này đúng lúc ban đầu theo giả thiết; và sau bước E1, $r$ là một số nguyên không âm và bắt buộc phải khác $0$ nếu chúng ta đi tới bước E3. Vì vậy $m$ và $n$ quả thực luôn là các số nguyên dương đúng như yêu cầu.

3) *Đầu vào* (*Input*). Một thuật toán có không hoặc nhiều *đầu vào* (*inputs*): các đại lượng được cung cấp cho nó ngay từ đầu trước khi thuật toán bắt đầu, hoặc được cung cấp động trong quá trình thuật toán đang chạy. Các đầu vào này được lấy từ những tập hợp đối tượng xác định. Ví dụ, trong Thuật toán E có hai đầu vào, cụ thể là $m$ và $n$, cả hai đều được lấy từ tập hợp các *số nguyên dương*.

4) *Đầu ra* (*Output*). Một thuật toán có một hoặc nhiều *đầu ra* (*outputs*): các đại lượng có một mối quan hệ xác định với các đầu vào. Thuật toán E có một đầu ra, cụ thể là $n$ ở bước E2 — ước số chung lớn nhất của hai đầu vào.

(Chúng ta có thể dễ dàng *chứng minh* rằng con số này quả thực là ước số chung lớn nhất như sau. Sau bước E1, ta có

$$m = qn + r,$$

với một số nguyên $q$ nào đó. Nếu $r = 0$, thì $m$ là bội số của $n$, và rõ ràng trong trường hợp đó $n$ là ước số chung lớn nhất của $m$ và $n$. Nếu $r \ne 0$, lưu ý rằng bất kỳ số nào chia hết cả $m$ và $n$ thì cũng phải chia hết $m - qn = r$, và bất kỳ số nào chia hết

<!-- [Vol. 1 | Book Page 6 | PDF Page 22] -->

cả $n$ và $r$ thì cũng phải chia hết $qn + r = m$; vì vậy tập hợp các ước số chung của $\{m, n\}$ trùng với tập hợp các ước số chung của $\{n, r\}$. Nói riêng, ước số chung *lớn nhất* của $\{m, n\}$ cũng chính là ước số chung lớn nhất của $\{n, r\}$. Do đó bước E3 không làm thay đổi đáp số của bài toán ban đầu.)

5) *Tính hữu hiệu* (*Effectiveness*). Một thuật toán nhìn chung cũng được đòi hỏi phải có *tính hữu hiệu* (*effective*), theo nghĩa là tất cả các phép toán của nó phải đủ cơ bản để về mặt nguyên tắc có thể được thực hiện một cách chính xác và trong một khoảng thời gian hữu hạn bởi một người dùng giấy và bút chì. Thuật toán E chỉ sử dụng các phép toán chia một số nguyên dương cho một số nguyên dương khác, kiểm tra xem một số nguyên có bằng $0$ hay không, và đặt giá trị của một biến bằng giá trị của một biến khác. Các phép toán này là hữu hiệu, bởi vì các số nguyên có thể được biểu diễn trên giấy theo cách hữu hạn, và bởi vì có ít nhất một phương pháp ("thuật toán chia") để chia số này cho số kia. Nhưng cũng chính các phép toán đó sẽ *không* hữu hiệu nếu các giá trị liên quan là những số thực tùy ý được cho bởi khai triển thập phân vô hạn, hoặc nếu các giá trị là độ dài của các đoạn thẳng vật lý (vốn không thể xác định chính xác tuyệt đối). Một ví dụ khác về một bước không hữu hiệu là: "Nếu $4$ là số nguyên lớn nhất $n$ sao cho phương trình $w^n + x^n + y^n = z^n$ có nghiệm nguyên dương $w$, $x$, $y$, và $z$, thì chuyển sang bước E4." Một mệnh đề như vậy sẽ không phải là một phép toán hữu hiệu cho đến khi ai đó xây dựng thành công một thuật toán để xác định xem $4$ có phải là số nguyên lớn nhất thỏa mãn tính chất đã nêu hay không.

Chúng ta hãy thử so sánh khái niệm thuật toán với một công thức dạy nấu ăn. Một công thức nấu ăn có lẽ mang các phẩm chất của tính hữu hạn (mặc dù tục ngữ có câu nồi nước bị canh chừng thì chẳng bao giờ sôi), đầu vào (trứng, bột mì, v.v.), và đầu ra (bữa tối đóng hộp, v.v.), nhưng nó lại khét tiếng là thiếu tính xác định. Có vô số trường hợp trong đó chỉ dẫn của đầu bếp rất mơ hồ: "Thêm một chút (*dash*) muối." Một "chút" có thể được định nghĩa là "ít hơn $\frac{1}{8}$ thìa cà phê", và muối thì có lẽ đã đủ rõ; nhưng nên rắc muối vào đâu — lên trên mặt? hay vào bên cạnh? Những chỉ dẫn như "đảo nhẹ cho đến khi hỗn hợp vụn tơi" hay "hâm nóng rượu cognac trong chảo nhỏ" là hoàn toàn đủ hiểu đối với một đầu bếp lành nghề, nhưng một thuật toán thì phải được chỉ rõ đến mức ngay cả một chiếc máy tính cũng có thể làm theo hướng dẫn. Tuy nhiên, một lập trình viên máy tính vẫn có thể học hỏi được rất nhiều điều qua việc nghiên cứu một cuốn sách dạy nấu ăn hay. (Thực tế, tác giả đã suýt không cưỡng lại được sự cám dỗ đặt tên cho tập sách hiện tại là "Sách Dạy Nấu Ăn Của Lập Trình Viên" — *The Programmer's Cookbook*. Biết đâu một ngày nào đó tác giả sẽ thử viết một cuốn sách mang tên "Thuật Toán Cho Nhà Bếp" — *Algorithms for the Kitchen*.)

Chúng ta cần nhận xét thêm rằng ràng buộc về tính hữu hạn thực ra vẫn chưa đủ mạnh để sử dụng trong thực tế. Một thuật toán hữu ích không những chỉ đòi hỏi một số hữu hạn bước, mà phải là một số *rất* hữu hạn, một con số hợp lý. Ví dụ, tồn tại một thuật toán xác định xem liệu cờ vua có phải lúc nào bên Trắng cũng thắng nếu không đi nước sai nào hay không (xem bài tập 2.2.3–28). Thuật toán đó có thể giải quyết một bài toán được hàng ngàn người vô cùng quan tâm, thế nhưng có thể đánh cược chắc chắn rằng trong suốt cuộc đời mình chúng ta sẽ không bao giờ biết được câu trả lời; thuật toán đó đòi hỏi một lượng thời gian khổng lồ không tưởng để thực thi, mặc dù nó là hữu hạn. Xem thêm Chương 8 để thảo luận về một số con số hữu hạn nhưng lớn đến mức vượt quá khả năng lĩnh hội của con người.

<!-- [Vol. 1 | Book Page 7 | PDF Page 23] -->

Trong thực tế, chúng ta không chỉ muốn có các thuật toán, mà chúng ta muốn những thuật toán *tốt* theo một nghĩa thẩm mỹ nào đó. Một tiêu chuẩn của sự tốt là khoảng thời gian cần thiết để thực hiện thuật toán; điều này có thể được biểu diễn thông qua số lần mỗi bước được thực thi. Các tiêu chuẩn khác là khả năng thích ứng của thuật toán với các loại máy tính khác nhau, tính đơn giản và sự thanh lịch của nó, v.v.

Chúng ta thường đứng trước nhiều thuật toán cùng giải quyết một bài toán, và chúng ta phải quyết định xem thuật toán nào là tốt nhất. Điều này dẫn chúng ta đến lĩnh vực vô cùng thú vị và tối quan trọng là *phân tích thuật toán* (*algorithmic analysis*): Cho trước một thuật toán, chúng ta muốn xác định các đặc tính hiệu năng của nó.

Ví dụ, hãy xét thuật toán Euclid dưới góc nhìn này. Giả sử chúng ta đặt câu hỏi: "Giả định rằng giá trị của $n$ đã biết nhưng $m$ được phép chạy trên mọi số nguyên dương, thì số lần *trung bình*, $T_n$, mà bước E1 của Thuật toán E sẽ được thực hiện là bao nhiêu?" Trước hết, chúng ta cần kiểm tra xem câu hỏi này có thực sự có câu trả lời có nghĩa hay không, bởi vì chúng ta đang cố lấy trung bình trên vô hạn lựa chọn của $m$. Nhưng hiển nhiên là sau lần thực hiện đầu tiên của bước E1 thì chỉ có số dư của $m$ sau khi chia cho $n$ là có ảnh hưởng. Vì vậy tất cả những gì ta phải làm để tìm $T_n$ là thử chạy thuật toán với $m = 1$, $m = 2$, $\dots$, $m = n$, đếm tổng số lần bước E1 được thực hiện, rồi chia cho $n$.

Bây giờ câu hỏi quan trọng là xác định *bản chất* của $T_n$; chẳng hạn liệu nó có xấp xỉ bằng $\frac{1}{3}n$, hay $\sqrt{n}$ hay không? Thực tế, câu trả lời cho câu hỏi này là một bài toán cực kỳ khó và hấp dẫn, hiện vẫn chưa được giải quyết trọn vẹn, và sẽ được khảo sát chi tiết hơn ở Mục 4.5.3. Với các giá trị lớn của $n$, người ta có thể chứng minh được rằng $T_n$ xấp xỉ bằng $\bigl(12(\ln 2)/\pi^2\bigr)\ln n$, tức là tỉ lệ thuận với *logarit tự nhiên* của $n$, với một hằng số tỉ lệ mà khó ai có thể đoán ngay được! Để biết thêm chi tiết về thuật toán Euclid và các cách khác để tính ước số chung lớn nhất, xem Mục 4.5.2.

*Phân tích thuật toán* (*Analysis of algorithms*) là tên gọi mà tác giả thích dùng để mô tả những khảo sát kiểu như vậy. Ý tưởng chung là lấy một thuật toán cụ thể và xác định hành vi định lượng của nó; đôi khi chúng ta cũng nghiên cứu xem liệu một thuật toán có tối ưu theo một nghĩa nào đó hay không. *Lý thuyết thuật toán* (*Theory of algorithms*) lại là một chủ đề hoàn toàn khác, chủ yếu bàn về sự tồn tại hay không tồn tại của các thuật toán hữu hiệu để tính toán những đại lượng cụ thể.

Cho đến nay cuộc thảo luận của chúng ta về thuật toán vẫn còn khá thiếu chính xác, và một người đọc có thiên hướng toán học hoàn toàn có lý khi nghĩ rằng những bình luận vừa rồi tạo nên một nền tảng rất.lỏng lẻo để xây dựng bất kỳ lý thuyết nào về thuật toán. Vì vậy, chúng ta sẽ khép lại mục này bằng việc chỉ ra ngắn gọn một phương pháp giúp đặt khái niệm thuật toán trên một nền tảng vững chắc theo ngôn ngữ của lý thuyết tập hợp toán học. Chúng ta hãy định nghĩa hình thức một *phương pháp tính toán* (*computational method*) là một bộ bốn $(Q, I, \Omega, f)$, trong đó $Q$ là một tập hợp chứa các tập con $I$ và $\Omega$, còn $f$ là một ánh xạ từ $Q$ vào chính nó. Hơn nữa, $f$ phải giữ cố định từng điểm của $\Omega$; nghĩa là $f(q)$ phải bằng $q$ với mọi phần tử $q$ thuộc $\Omega$. Bốn đại lượng $Q$, $I$, $\Omega$, $f$ lần lượt nhằm biểu diễn các trạng thái của phép tính, đầu vào, đầu ra, và quy tắc tính toán. Mỗi đầu vào $x$ trong tập $I$ xác định một *dãy*

<!-- [Vol. 1 | Book Page 8 | PDF Page 24] -->

*tính toán* (*computational sequence*), $x_0, x_1, x_2, \dots$, như sau:

$$x_0 = x \qquad\text{và}\qquad x_{k+1} = f(x_k) \quad\text{với}\quad k \ge 0. \tag{1}$$

Dãy tính toán được gọi là *kết thúc sau $k$ bước* nếu $k$ là số nguyên nhỏ nhất mà tại đó $x_k$ thuộc $\Omega$, và trong trường hợp này nó được gọi là sinh ra đầu ra $x_k$ từ $x$. (Lưu ý rằng nếu $x_k$ thuộc $\Omega$, thì $x_{k+1}$ cũng vậy, bởi vì $x_{k+1} = x_k$ trong trường hợp đó.) Một số dãy tính toán có thể không bao giờ kết thúc; một *thuật toán* là một phương pháp tính toán kết thúc sau hữu hạn bước với mọi $x$ thuộc $I$.

Chẳng hạn, Thuật toán E có thể được hình thức hóa theo các khái niệm này như sau: Đặt $Q$ là tập hợp tất cả các bộ một $(n)$, tất cả các cặp có thứ tự $(m, n)$, và tất cả các bộ bốn có thứ tự $(m, n, r, 1)$, $(m, n, r, 2)$, và $(m, n, p, 3)$, trong đó $m$, $n$, và $p$ là các số nguyên dương còn $r$ là một số nguyên không âm. Đặt $I$ là tập con gồm tất cả các cặp $(m, n)$ và đặt $\Omega$ là tập con gồm tất cả các bộ một $(n)$. Đặt $f$ được định nghĩa như sau:

$$\begin{aligned}
f\bigl((m, n)\bigr) &= (m, n, 0, 1); \qquad f\bigl((n)\bigr) = (n); \\
f\bigl((m, n, r, 1)\bigr) &= (m, n, \text{số dư của } m \text{ chia cho } n, 2); \\
f\bigl((m, n, r, 2)\bigr) &= (n) \quad\text{nếu}\quad r = 0, \qquad (m, n, r, 3) \quad\text{nếu ngược lại}; \\
f\bigl((m, n, p, 3)\bigr) &= (n, p, p, 1).
\end{aligned} \tag{2}$$

Sự tương ứng giữa cách ký hiệu này và Thuật toán E là hoàn toàn hiển nhiên.

Cách hình thức hóa khái niệm thuật toán này chưa bao gồm ràng buộc về tính hữu hiệu đã đề cập ở trên. Ví dụ, $Q$ có thể biểu thị các dãy vô hạn không thể tính được bằng phương pháp giấy bút, hoặc $f$ có thể liên quan đến những phép toán mà người phàm không phải lúc nào cũng thực hiện được. Nếu muốn thu hẹp khái niệm thuật toán sao cho chỉ bao gồm các phép toán sơ cấp, ta có thể đặt các ràng buộc lên $Q$, $I$, $\Omega$, và $f$, chẳng hạn như sau: Cho $A$ là một tập hợp hữu hạn các chữ cái, và gọi $A^*$ là tập hợp tất cả các xâu trên $A$ (tập hợp tất cả các dãy có thứ tự $x_1 x_2 \dots x_n$, trong đó $n \ge 0$ và $x_j$ thuộc $A$ với $1 \le j \le n$). Ý tưởng là mã hóa các trạng thái của phép tính sao cho chúng được biểu diễn bằng các xâu thuộc $A^*$. Bây giờ cho $N$ là một số nguyên không âm và đặt $Q$ là tập hợp tất cả các cặp $(\sigma, j)$, trong đó $\sigma$ thuộc $A^*$ và $j$ là một số nguyên, $0 \le j \le N$; đặt $I$ là tập con của $Q$ với $j = 0$ và đặt $\Omega$ là tập con với $j = N$. Nếu $\theta$ và $\sigma$ là các xâu trong $A^*$, ta nói rằng $\theta$ xuất hiện trong $\sigma$ nếu $\sigma$ có dạng $\alpha\theta\omega$ với các xâu $\alpha$ và $\omega$ nào đó. Để hoàn tất định nghĩa, đặt $f$ là một hàm thuộc dạng sau, được xác định bởi các xâu $\theta_j$, $\phi_j$ và các số nguyên $a_j$, $b_j$ với $0 \le j < N$:

$$\begin{aligned}
f(\sigma, j) &= (\sigma, a_j) && \text{nếu } \theta_j \text{ không xuất hiện trong } \sigma; \\
f(\sigma, j) &= (\alpha\phi_j\omega, b_j) && \text{nếu } \alpha \text{ là xâu ngắn nhất có thể sao cho } \sigma = \alpha\theta_j\omega; \\
f(\sigma, N) &= (\sigma, N).
\end{aligned} \tag{3}$$

Một phương pháp tính toán như vậy rõ ràng là hữu hiệu, và kinh nghiệm cho thấy nó cũng đủ mạnh để thực hiện bất cứ điều gì chúng ta có thể làm bằng tay. Có nhiều cách khác về bản chất là tương đương để hình thức hóa khái niệm phương pháp tính toán hữu hiệu (ví dụ, sử dụng máy Turing — *Turing machines*). Cách hình thức hóa ở trên hầu như giống hệt với cách được A. A. Markov đưa ra trong cuốn sách *The*

<!-- [Vol. 1 | Book Page 9 | PDF Page 25] -->

*Theory of Algorithms* [*Trudy Mat. Inst. Akad. Nauk* **42** (1954), 1–376], sau đó được N. M. Nagorny hiệu đính và mở rộng (Moscow: Nauka, 1984; bản tiếng Anh, Dordrecht: Kluwer, 1988).

---

### BÀI TẬP (EXERCISES)

**1.** $[10]$ Phần văn bản chính đã chỉ ra cách hoán đổi giá trị của hai biến $m$ và $n$ bằng ký hiệu thay thế, thông qua việc đặt $t \leftarrow m$, $m \leftarrow n$, $n \leftarrow t$. Hãy chỉ ra cách sắp xếp lại giá trị của *bốn* biến $(a, b, c, d)$ thành $(b, c, d, a)$ bằng một dãy các phép thay thế. Nói cách khác, giá trị mới của $a$ phải là giá trị ban đầu của $b$, v.v. Hãy cố gắng sử dụng số phép thay thế ít nhất.

**2.** $[15]$ Chứng minh rằng $m$ luôn lớn hơn $n$ tại thời điểm bắt đầu bước E1, ngoại trừ khả năng ở lần đầu tiên bước này diễn ra.

**3.** $[20]$ Hãy sửa đổi Thuật toán E (nhằm tăng hiệu quả) sao cho tránh được mọi phép thay thế tầm thường kiểu như "$m \leftarrow n$". Hãy viết thuật toán mới này theo phong cách của Thuật toán E, và gọi nó là Thuật toán F.

**4.** $[16]$ Ước số chung lớn nhất của $2166$ và $6099$ là bao nhiêu?

**► 5.** $[12]$ Hãy chỉ ra rằng "Quy trình đọc bộ sách này" (*Procedure for Reading This Set of Books*) xuất hiện trong phần lời tựa thực chất không phải là một thuật toán đích thực vì vi phạm tới ba trong số năm tiêu chuẩn của chúng ta! Đồng thời hãy nêu một số điểm khác biệt về hình thức trình bày giữa nó và Thuật toán E.

**6.** $[20]$ Giá trị của $T_5$ — số lần trung bình bước E1 được thực hiện khi $n = 5$ — là bao nhiêu?

**► 7.** $[M21]$ Giả sử $m$ đã biết và $n$ được phép chạy trên mọi số nguyên dương; gọi $U_m$ là số lần trung bình mà bước E1 được thực thi trong Thuật toán E. Hãy chứng minh rằng $U_m$ được xác định tốt (*well defined*). Liệu $U_m$ có mối liên hệ nào với $T_m$ hay không?

**8.** $[M25]$ Hãy đưa ra một thuật toán hình thức "hữu hiệu" để tính ước số chung lớn nhất của hai số nguyên dương $m$ và $n$, bằng cách chỉ rõ $\theta_j$, $\phi_j$, $a_j$, $b_j$ như trong các phương trình $(3)$. Giả sử đầu vào được biểu diễn bởi xâu $a^m b^n$, tức là $m$ chữ $a$ theo sau bởi $n$ chữ $b$. Hãy cố gắng làm cho lời giải của bạn đơn giản nhất có thể. [*Gợi ý:* Sử dụng Thuật toán E, nhưng thay vì phép chia ở bước E1, hãy đặt $r \leftarrow |m - n|$, $n \leftarrow \min(m, n)$.]

**► 9.** $[M30]$ Giả sử $C_1 = (Q_1, I_1, \Omega_1, f_1)$ và $C_2 = (Q_2, I_2, \Omega_2, f_2)$ là các phương pháp tính toán. Ví dụ, $C_1$ có thể đại diện cho Thuật toán E như trong các phương trình $(2)$, ngoại trừ việc $m$ và $n$ bị giới hạn về độ lớn, và $C_2$ có thể đại diện cho một cài đặt chương trình máy tính của Thuật toán E. (Như vậy $Q_2$ có thể là tập hợp tất cả các trạng thái của máy, tức là mọi cấu hình khả dĩ của bộ nhớ và các thanh ghi của nó; $f_2$ có thể là định nghĩa của các thao tác máy đơn lẻ; và $I_2$ có thể là trạng thái ban đầu, bao gồm chương trình tìm ước số chung lớn nhất cũng như các giá trị của $m$ và $n$.)

Hãy xây dựng một định nghĩa theo lý thuyết tập hợp cho khái niệm "$C_2$ là một biểu diễn của $C_1$" hay "$C_2$ mô phỏng (*simulates*) $C_1$". Về mặt trực giác, điều này có nghĩa là bất kỳ dãy tính toán nào của $C_1$ đều được bắt chước bởi $C_2$, ngoại trừ việc $C_2$ có thể cần nhiều bước hơn để thực hiện phép tính và nó có thể lưu giữ nhiều thông tin hơn trong các trạng thái của mình. (Qua đó chúng ta thu được một cách diễn giải chặt chẽ cho phát biểu: "Chương trình $X$ là một cài đặt (*implementation*) của Thuật toán $Y$.")
