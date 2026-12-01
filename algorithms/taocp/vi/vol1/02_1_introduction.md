<!-- [Vol. 1 | Book Page 232 | PDF Page 248] -->

# CHƯƠNG HAI: CẤU TRÚC THÔNG TIN

> *I think that I shall never see*  
> *A poem lovely as a tree.*  
> (*Tôi nghĩ mình sẽ chẳng bao giờ thấy*  
> *Một bài thơ nào đẹp tựa một cái cây.*)  
> — JOYCE KILMER (1913)

> *Yea, from the table of my memory*  
> *I'll wipe away all trivial fond records.*  
> (*Phải, khỏi bảng ký ức của tâm trí ta*  
> *Ta sẽ xóa sạch mọi ghi chép phù phiếm tầm thường.*)  
> — *Hamlet* (Hồi I, Cảnh 5, Dòng 98)

---

## 2.1. GIỚI THIỆU

CÁC CHƯƠNG TRÌNH MÁY TÍNH thường thao tác trên các bảng thông tin. Trong hầu hết các trường hợp, những bảng này không đơn thuần là những khối giá trị số vô định hình; chúng bao hàm những *mối quan hệ cấu trúc* quan trọng giữa các phần tử dữ liệu.

Ở dạng đơn giản nhất, một bảng có thể là một danh sách tuyến tính gồm các phần tử, khi đó các tính chất cấu trúc liên quan của nó có thể bao gồm câu trả lời cho những câu hỏi như: Phần tử nào đứng đầu danh sách? Phần tử nào đứng cuối? Những phần tử nào đứng trước và đứng sau một phần tử cho trước? Có bao nhiêu phần tử trong danh sách? Có rất nhiều điều có thể nói về cấu trúc ngay cả trong trường hợp bề ngoài có vẻ đơn giản này (xem Mục 2.2).

Trong những tình huống phức tạp hơn, bảng có thể là một mảng hai chiều (một ma trận hoặc lưới, có cả cấu trúc hàng và cấu trúc cột), hoặc nó có thể là một mảng $n$ chiều với các giá trị $n$ lớn hơn; nó có thể là một cấu trúc cây, biểu diễn các mối quan hệ phân cấp hoặc phân nhánh; hoặc nó có thể là một cấu trúc đa liên kết phức tạp với vô số kết nối chằng chịt, giống như những gì ta có thể tìm thấy trong bộ não con người.

Để sử dụng máy tính một cách đúng đắn, chúng ta cần hiểu rõ các mối quan hệ cấu trúc hiện diện bên trong dữ liệu, cũng như các kỹ thuật cơ bản để biểu diễn và thao tác với cấu trúc đó bên trong máy tính.

Chương này tóm tắt những sự kiện quan trọng nhất về các cấu trúc thông tin: các tính chất tĩnh và động của các loại cấu trúc khác nhau; các phương tiện cấp phát lưu trữ và biểu diễn dữ liệu có cấu trúc; và các thuật toán hiệu quả để tạo lập, thay đổi, truy cập và hủy bỏ thông tin cấu trúc. Trong quá trình nghiên cứu này, chúng ta cũng sẽ giải quyết một số ví dụ quan trọng nhằm minh họa việc áp dụng các phương pháp đó vào nhiều bài toán đa dạng. Các ví dụ bao gồm sắp xếp tôpô, số học đa thức, mô phỏng hệ thống rời rạc, biến đổi ma trận thưa, thao tác công thức đại số, và các ứng dụng vào việc viết trình biên dịch cùng hệ điều hành. Mối quan tâm của chúng ta hầu như hoàn toàn tập trung vào cấu trúc được biểu diễn *bên trong* máy tính; việc

<!-- [Vol. 1 | Book Page 233 | PDF Page 249] -->

chuyển đổi từ các biểu diễn bên ngoài sang biểu diễn bên trong là chủ đề của Chương 9 và Chương 10.

Phần lớn tài liệu mà chúng ta sẽ thảo luận thường được gọi là "xử lý Danh sách" (*List processing*), bởi vì một số hệ thống lập trình chẳng hạn như LISP đã được thiết kế để tạo thuận lợi cho việc làm việc với các loại cấu trúc tổng quát gọi là *Danh sách* (*Lists*). (Khi từ "Danh sách" — *List* — được viết hoa trong chương này, nó đang được dùng theo nghĩa kỹ thuật để chỉ một kiểu cấu trúc cụ thể được làm nổi bật trong Mục 2.3.5.) Mặc dù các hệ thống xử lý Danh sách rất hữu ích trong nhiều tình huống, chúng lại áp đặt những ràng buộc lên người lập trình mà thường là không cần thiết; thông thường, tốt hơn hết là sử dụng trực tiếp các phương pháp của chương này trong chính chương trình của mình, tùy chỉnh định dạng dữ liệu và các thuật toán xử lý sao cho phù hợp với ứng dụng cụ thể. Đáng tiếc là nhiều người vẫn cảm thấy rằng các kỹ thuật xử lý Danh sách khá phức tạp (đến mức cần phải sử dụng hệ thống thông dịch được viết sẵn cẩn thận của người khác hoặc một tập hợp các chương trình con dựng sẵn), và rằng việc xử lý Danh sách chỉ được phép thực hiện theo một cách cố định nào đó. Chúng ta sẽ thấy rằng chẳng có gì là ma thuật, bí ẩn hay khó khăn về các phương pháp xử lý những cấu trúc phức tạp; những kỹ thuật này là một phần quan trọng trong vốn liếng của mọi lập trình viên, và chúng ta có thể sử dụng chúng dễ dàng cho dù đang viết chương trình bằng hợp ngữ hay bằng một ngôn ngữ đại số như FORTRAN, C, hoặc JAVA.

Chúng ta sẽ minh họa các phương pháp xử lý cấu trúc thông tin thông qua máy tính `MIX`. Độc giả nào không muốn xem xét các chương trình `MIX` chi tiết thì ít nhất cũng nên tìm hiểu những cách thức mà thông tin cấu trúc được biểu diễn trong bộ nhớ của `MIX`.

Tại thời điểm này, điều quan trọng là phải định nghĩa một số thuật ngữ và ký hiệu mà chúng ta sẽ sử dụng thường xuyên từ nay về sau. Thông tin trong một bảng bao gồm một tập hợp các *nút* (*nodes* — được một số tác giả gọi là "bản ghi" (*records*), "thực thể" (*entities*), hoặc "hạt" (*beads*)); đôi khi chúng ta sẽ gọi là "mục" (*item*) hoặc "phần tử" (*element*) thay cho "nút". Mỗi nút bao gồm một hoặc nhiều từ nhớ liên tiếp của bộ nhớ máy tính, được chia thành các phần có tên gọi là các *trường* (*fields*). Trong trường hợp đơn giản nhất, một nút chỉ là một từ nhớ, và nó chỉ có một trường chiếm trọn từ nhớ đó. Lấy một ví dụ thú vị hơn, giả sử các phần tử trong bảng của chúng ta dùng để biểu diễn các quân bài; chúng ta có thể có các nút hai từ nhớ được chia thành năm trường: `TAG`, `SUIT`, `RANK`, `NEXT`, và `TITLE`:

$$\begin{array}{|c|c|c|c|c|}
\hline
+ & \texttt{TAG} & \texttt{SUIT} & \texttt{RANK} & \quad\texttt{NEXT}\quad \\
\hline
+ & \multicolumn{4}{c|}{\texttt{TITLE}} \\
\hline
\end{array} \tag{1}$$

(Định dạng này phản ánh nội dung của hai từ nhớ `MIX`. Hãy nhớ lại rằng một từ nhớ `MIX` bao gồm năm byte và một dấu; xem Mục 1.3.1. Trong ví dụ này, chúng ta giả sử rằng dấu là $+$ ở mỗi từ nhớ.) *Địa chỉ* (*address*) của một nút, còn được gọi là *liên kết* (*link*), *con trỏ* (*pointer*), hoặc *tham chiếu* (*reference*) tới nút đó, là vị trí bộ nhớ của từ nhớ đầu tiên của nó. Địa chỉ thường được tính tương đối so với một vị trí cơ sở nào đó, nhưng trong chương này, để đơn giản, chúng ta sẽ coi địa chỉ là một vị trí bộ nhớ tuyệt đối.

Nội dung của bất kỳ trường nào bên trong một nút có thể biểu diễn các con số, các ký tự chữ cái, các liên kết, hoặc bất cứ thứ gì khác mà người lập trình mong muốn. Liên quan đến ví dụ trên, chúng ta có thể muốn biểu diễn một chồng bài

<!-- [Vol. 1 | Book Page 234 | PDF Page 250] -->

xuất hiện trong một trò chơi bài solitaire: $\texttt{TAG} = 1$ có nghĩa là quân bài đang úp, $\texttt{TAG} = 0$ có nghĩa là nó đang ngửa; $\texttt{SUIT} = 1, 2, 3,$ hoặc $4$ tương ứng với tép (chuồn), rô, cơ, hoặc bích; $\texttt{RANK} = 1, 2, \dots, 13$ tương ứng với át, hai, $\dots$, già (K); `NEXT` là một *liên kết* trỏ tới quân bài nằm *bên dưới* quân bài này trong chồng bài; và `TITLE` là tên bằng chữ cái gồm năm ký tự của quân bài này, dùng khi in ra. Một chồng bài điển hình có thể trông như thế này:

![Các quân bài thực tế và biểu diễn trong máy tính (2)](../../assets/vol1/fig_02_01_card_pile_representation.png)

$$(2)$$

Các vị trí bộ nhớ trong biểu diễn máy tính được hiển thị ở đây là $100$, $386$, và $242$; chúng hoàn toàn có thể là bất kỳ con số nào khác xét theo phạm vi của ví dụ này, bởi lẽ mỗi quân bài đều liên kết tới quân bài nằm bên dưới nó. Hãy chú ý tới liên kết đặc biệt "$\Lambda$" trong nút $100$; chúng ta sử dụng *chữ cái Hy Lạp viết hoa Lambda để ký hiệu liên kết rỗng* (*null link*), tức là liên kết không trỏ tới nút nào cả. Liên kết rỗng $\Lambda$ xuất hiện trong nút $100$ vì quân $10$ tép là quân bài dưới cùng của chồng bài. Bên trong máy tính, $\Lambda$ được biểu diễn bằng một giá trị dễ nhận biết nào đó không thể là địa chỉ của một nút. Chúng ta thường giả sử rằng không có nút nào xuất hiện tại vị trí $0$; do đó, $\Lambda$ hầu như sẽ luôn được biểu diễn bằng giá trị liên kết $0$ trong các chương trình `MIX`.

Việc đưa vào các liên kết trỏ tới những phần tử dữ liệu khác là một ý tưởng cực kỳ quan trọng trong lập trình máy tính; các liên kết chính là chìa khóa để biểu diễn các cấu trúc phức tạp. Khi trình bày các biểu diễn máy tính của các nút, người ta thường thuận tiện biểu diễn các liên kết bằng các mũi tên, sao cho ví dụ $(2)$ sẽ hiện ra như sau:

![Biểu diễn danh sách liên kết của chồng bài (3)](../../assets/vol1/fig_02_01_card_pile_links.png)

$$(3)$$

Các vị trí thực tế $242$, $386$, và $100$ (vốn dĩ không quan trọng) không còn xuất hiện trong biểu diễn $(3)$ nữa. Ký hiệu mạch điện cho dây "nối đất" được dùng để chỉ liên kết rỗng, được hiển thị ở phía bên phải của sơ đồ. Cũng xin lưu ý rằng $(3)$ chỉ ra quân bài trên cùng bằng một mũi tên xuất phát từ "`TOP`"; ở đây `TOP` là một *biến liên kết* (*link variable*), thường được gọi là biến con trỏ (*pointer variable*), tức là một biến mà giá trị của nó là một liên kết. Mọi tham chiếu tới các nút trong một chương trình đều được thực hiện trực tiếp thông qua các biến liên kết (hoặc hằng liên kết), hoặc gián tiếp thông qua các trường liên kết ở các nút khác.

<!-- [Vol. 1 | Book Page 235 | PDF Page 251] -->

Bây giờ chúng ta đi đến phần quan trọng nhất của ký hiệu, đó là phương tiện để quy chiếu tới các trường bên trong các nút. Việc này được thực hiện đơn giản bằng cách nêu tên trường theo sau bởi một liên kết trỏ tới nút mong muốn đặt trong cặp dấu ngoặc đơn; ví dụ trong $(1)$, $(2)$, và $(3)$ chúng ta có

$$\begin{aligned}
\texttt{RANK}(100) &= 10; & \texttt{SUIT(TOP)} &= 2; \\
\texttt{TITLE(TOP)} &= \text{"\texttt{␣␣2␣D}"}; & \texttt{RANK(NEXT(TOP))} &= 3.
\end{aligned} \tag{4}$$

Độc giả nên nghiên cứu kỹ các ví dụ này, vì những ký hiệu trường như vậy sẽ được sử dụng trong nhiều thuật toán của chương này và các chương tiếp theo. Để làm rõ ý tưởng hơn, bây giờ chúng ta sẽ phát biểu một thuật toán đơn giản nhằm đặt một quân bài mới ngửa mặt lên trên đỉnh của chồng bài, giả sử rằng `NEWCARD` là một biến liên kết có giá trị là một liên kết trỏ tới quân bài mới:

- **A1.** Đặt $\texttt{NEXT(NEWCARD)} \leftarrow \texttt{TOP}$. (Bước này đưa liên kết thích hợp vào nút quân bài mới.)
- **A2.** Đặt $\texttt{TOP} \leftarrow \texttt{NEWCARD}$. (Bước này giữ cho `TOP` luôn trỏ tới đỉnh của chồng bài.)
- **A3.** Đặt $\texttt{TAG(TOP)} \leftarrow 0$. (Bước này đánh dấu quân bài là "ngửa mặt.") $\blacksquare$

Một ví dụ khác là thuật toán sau đây dùng để đếm số lượng quân bài hiện có trong chồng bài:

- **B1.** Đặt $\texttt{N} \leftarrow 0$, $\texttt{X} \leftarrow \texttt{TOP}$. (Ở đây `N` là một biến nguyên, `X` là một biến liên kết.)
- **B2.** Nếu $\texttt{X} = \Lambda$, dừng lại; `N` chính là số lượng quân bài trong chồng bài.
- **B3.** Đặt $\texttt{N} \leftarrow \texttt{N} + 1$, $\texttt{X} \leftarrow \texttt{NEXT(X)}$, và quay lại bước B2. $\blacksquare$

Hãy chú ý rằng chúng ta đang sử dụng các tên ký hiệu cho hai thứ hoàn toàn khác nhau trong các thuật toán này: làm tên của *các biến* (`TOP`, `NEWCARD`, `N`, `X`) và làm tên của *các trường* (`TAG`, `NEXT`). Không được nhầm lẫn hai cách dùng này. Nếu `F` là tên một trường và $\texttt{L} \ne \Lambda$ là một liên kết, thì $\texttt{F(L)}$ là một biến; nhưng bản thân `F` không phải là một biến — nó không mang một giá trị nào trừ phi được xác định bởi một liên kết khác rỗng.

Hai ký hiệu nữa được sử dụng để chuyển đổi qua lại giữa các địa chỉ và các giá trị được lưu trữ tại đó, khi chúng ta thảo luận các chi tiết máy ở mức thấp:

- a) `CONTENTS` luôn biểu thị một trường toàn từ nhớ của một nút một từ nhớ. Như vậy `CONTENTS(1000)` biểu thị giá trị được lưu trữ tại vị trí bộ nhớ $1000$; nó là một biến mang giá trị này. Nếu `V` là một biến liên kết, `CONTENTS(V)` biểu thị giá trị được trỏ tới bởi `V` (chứ không phải bản thân giá trị `V`).
- b) Nếu `V` là tên của một giá trị nào đó được giữ trong một ô nhớ, `LOC(V)` biểu thị địa chỉ của ô nhớ đó. Do đó, nếu `V` là một biến có giá trị được lưu trữ trong một từ nhớ đầy đủ của bộ nhớ, ta có $\texttt{CONTENTS(LOC(V))} = \texttt{V}$.

Thật dễ dàng chuyển đổi ký hiệu này thành mã hợp ngữ `MIXAL`, mặc dù ký hiệu của `MIXAL` hơi ngược một chút. Giá trị của các biến liên kết được đưa vào các thanh ghi chỉ số, và khả năng truy cập trường bộ phận của `MIX` được sử dụng để quy chiếu

<!-- [Vol. 1 | Book Page 236 | PDF Page 252] -->

tới trường mong muốn. Chẳng hạn, Thuật toán A ở trên có thể được viết như sau:

$$\begin{array}{lll@{\qquad}l}
\texttt{NEXT} & \texttt{EQU} & \texttt{4:5} & \text{Định nghĩa các trường \texttt{NEXT}} \\
\texttt{TAG} & \texttt{EQU} & \texttt{1:1} & \quad\text{và \texttt{TAG} cho trình hợp dịch} \\
& \texttt{LD1} & \texttt{NEWCARD} & \underline{\text{A1.}}\ \text{rI1} \leftarrow \texttt{NEWCARD}. \\
& \texttt{LDA} & \texttt{TOP} & \phantom{\underline{\text{A1.}}\ }\text{rA} \leftarrow \texttt{TOP}. \\
& \texttt{STA} & \texttt{0,1(NEXT)} & \phantom{\underline{\text{A1.}}\ }\texttt{NEXT}(\text{rI1}) \leftarrow \text{rA}. \\
& \texttt{ST1} & \texttt{TOP} & \underline{\text{A2.}}\ \texttt{TOP} \leftarrow \text{rI1}. \\
& \texttt{STZ} & \texttt{0,1(TAG)} & \underline{\text{A3.}}\ \texttt{TAG}(\text{rI1}) \leftarrow 0.\quad \blacksquare
\end{array} \tag{5}$$

Sự dễ dàng và hiệu quả mà các phép toán này có thể được thực hiện trong máy tính chính là lý do hàng đầu tạo nên tầm quan trọng của khái niệm "bộ nhớ liên kết" (*linked memory*).

Đôi khi chúng ta có một biến đơn biểu thị toàn bộ một nút; giá trị của nó là một dãy các trường thay vì chỉ một trường. Khi đó chúng ta có thể viết

$$\texttt{CARD} \leftarrow \texttt{NODE(TOP)}, \tag{6}$$

trong đó `NODE` là một đặc tả trường giống hệt như `CONTENTS`, ngoại trừ việc nó quy chiếu tới toàn bộ một nút, và trong đó `CARD` là một biến nhận các giá trị có cấu trúc giống như trong $(1)$. Nếu có $c$ từ nhớ trong một nút, ký hiệu $(6)$ là cách viết tắt cho $c$ phép gán mức thấp

$$\texttt{CONTENTS(LOC(CARD)} + j\texttt{)} \leftarrow \texttt{CONTENTS(TOP} + j\texttt{)}, \qquad 0 \le j < c. \tag{7}$$

Có một sự khác biệt quan trọng giữa hợp ngữ và ký hiệu được sử dụng trong các thuật toán. Vì hợp ngữ gần với ngôn ngữ nội tại của máy, nên các ký hiệu dùng trong chương trình `MIXAL` đại diện cho các địa chỉ thay vì các giá trị. Do đó, ở các cột bên trái của $(5)$, ký hiệu `TOP` thực chất biểu thị *địa chỉ* nơi con trỏ trỏ tới quân bài trên cùng xuất hiện trong bộ nhớ; nhưng trong $(6)$ và $(7)$ cũng như trong phần chú thích bên phải của $(5)$, nó lại biểu thị *giá trị* của `TOP`, tức là địa chỉ của nút quân bài trên cùng. Sự khác biệt này giữa hợp ngữ và ngôn ngữ bậc cao là nguồn gốc gây nhầm lẫn thường xuyên cho những người mới học lập trình, vì vậy độc giả được khuyến khích làm bài tập 7. Các bài tập khác cũng cung cấp những bài luyện tập hữu ích về các quy ước ký hiệu được giới thiệu trong mục này.

### BÀI TẬP

**1.** $[04]$ Trong tình huống được mô tả ở $(3)$, giá trị của (a) `SUIT(NEXT(TOP))`; (b) `NEXT(NEXT(NEXT(TOP)))` là bao nhiêu?

**2.** $[10]$ Nội dung chính đã chỉ ra rằng trong nhiều trường hợp $\texttt{CONTENTS(LOC(V))} = \texttt{V}$. Dưới những điều kiện nào thì ta có $\texttt{LOC(CONTENTS(V))} = \texttt{V}$?

**3.** $[11]$ Hãy đưa ra một thuật toán về cơ bản hoàn tác hiệu ứng của Thuật toán A: Nó lấy quân bài trên cùng ra khỏi chồng bài (nếu chồng bài không rỗng) và đặt `NEWCARD` bằng địa chỉ của quân bài này.

**4.** $[18]$ Hãy đưa ra một thuật toán tương tự như Thuật toán A, ngoại trừ việc nó đặt quân bài mới *úp mặt* xuống *đáy* của chồng bài. (Chồng bài có thể rỗng.)

**► 5.** $[21]$ Hãy đưa ra một thuật toán về cơ bản hoàn tác hiệu ứng của bài tập 4: Giả sử rằng chồng bài không rỗng và quân bài dưới cùng của nó đang úp mặt, thuật toán của bạn phải

<!-- [Vol. 1 | Book Page 237 | PDF Page 253] -->

lấy quân bài dưới cùng ra và làm cho `NEWCARD` liên kết tới nó. (Thuật toán này đôi khi được gọi là "ăn gian" trong các trò chơi bài solitaire.)

**6.** $[06]$ Trong ví dụ về quân bài, giả sử rằng `CARD` là tên của một biến có giá trị là toàn bộ một nút như trong $(6)$. Phép toán $\texttt{CARD} \leftarrow \texttt{NODE(TOP)}$ đặt các trường của `CARD` lần lượt bằng với các trường của quân bài trên đỉnh chồng bài. Sau phép toán này, ký hiệu nào dưới đây đại diện cho chất (*suit*) của quân bài trên cùng? (a) `SUIT(CARD)`; (b) `SUIT(LOC(CARD))`; (c) `SUIT(CONTENTS(CARD))`; (d) `SUIT(TOP)`?

**7.** $[04]$ Trong chương trình `MIX` ví dụ của bài học, $(5)$, biến liên kết `TOP` được lưu trữ trong từ nhớ máy tính `MIX` có tên hợp ngữ là `TOP`. Cho trước cấu trúc trường $(1)$, đoạn mã nào trong hai đoạn mã sau đây đưa đại lượng `NEXT(TOP)` vào thanh ghi A? Hãy giải thích tại sao đoạn mã kia lại không đúng.

$$\begin{array}{ll@{\qquad\qquad}ll}
\text{a)} & \texttt{LDA\ \ TOP(NEXT)} & \text{b)} & \texttt{LD1\ \ TOP} \\
& & & \texttt{LDA\ \ 0,1(NEXT)}
\end{array}$$

**8.** $[18]$ Hãy viết một chương trình `MIX` tương ứng với Thuật toán B.

**9.** $[23]$ Hãy viết một chương trình `MIX` in ra tên bằng chữ cái của các quân bài hiện có trong chồng bài, bắt đầu từ quân bài trên cùng, mỗi quân bài trên một dòng, và có cặp dấu ngoặc đơn bao quanh những quân bài đang úp mặt.
