<!-- [Vol. 4A | Book Page 319 | PDF Page 336] -->
<a id="page-319"></a>

### 7.2.1.2. Sinh tất cả các hoán vị

Sau các bộ $n$ phần tử, mục quan trọng tiếp theo trong danh sách mong muốn của hầu như tất cả mọi người đối với việc sinh tổ hợp là nhiệm vụ thăm tất cả các *hoán vị* (permutations) của một tập hợp hoặc đa tập hợp cho trước nào đó. Nhiều cách thức khác nhau đã được nghĩ ra để giải quyết bài toán này. Thực tế, số lượng thuật toán khác nhau đã được công bố cho việc "làm mất thứ tự" (unsorting) cũng gần nhiều bằng số thuật toán cho việc sắp xếp (sorting)! Ta sẽ nghiên cứu những bộ sinh hoán vị quan trọng nhất trong mục này, bắt đầu bằng một phương pháp cổ điển vừa đơn giản lại vừa linh hoạt:

**Thuật toán L** (*Sinh hoán vị theo thứ tự từ điển*). Cho một dãy gồm $n$ phần tử $a_1 a_2 \dots a_n$, ban đầu được sắp xếp sao cho
$$a_1 \le a_2 \le \cdots \le a_n, \tag{1}$$
thuật toán này sinh tất cả các hoán vị của $\{a_1, a_2, \dots, a_n\}$, thăm chúng theo thứ tự từ điển. (Ví dụ, các hoán vị của $\{1, 2, 2, 3\}$ là
$$1223,\; 1232,\; 1322,\; 2123,\; 2132,\; 2213,\; 2231,\; 2312,\; 2321,\; 3122,\; 3212,\; 3221,$$
được sắp theo thứ tự từ điển.) Một phần tử phụ $a_0$ được giả thiết là có mặt để thuận tiện; $a_0$ phải nhỏ hơn thực sự so với phần tử lớn nhất $a_n$.

- **L1.** [Thăm.] Thăm hoán vị $a_1 a_2 \dots a_n$.
- **L2.** [Tìm $j$.] Đặt $j \leftarrow n - 1$. Nếu $a_j \ge a_{j+1}$, giảm $j$ đi $1$ lặp đi lặp lại cho đến khi $a_j < a_{j+1}$. Kết thúc thuật toán nếu $j = 0$. (Tại điểm này $j$ là chỉ số dưới nhỏ nhất sao cho ta đã thăm hết tất cả các hoán vị bắt đầu bằng $a_1 \dots a_j$. Do đó hoán vị tiếp theo theo thứ tự từ điển sẽ làm cho $a_j$ lớn hơn.)
- **L3.** [Tăng $a_j$.] Đặt $l \leftarrow n$. Nếu $a_j \ge a_l$, giảm $l$ đi $1$ lặp đi lặp lại cho đến khi $a_j < a_l$. Sau đó đổi chỗ $a_j \leftrightarrow a_l$. (Vì $a_{j+1} \ge \cdots \ge a_n$, phần tử $a_l$ là phần tử nhỏ nhất lớn hơn $a_j$ mà có thể đi theo sau $a_1 \dots a_{j-1}$ một cách hợp lệ trong một hoán vị. Trước khi đổi chỗ ta có $a_{j+1} \ge \cdots \ge a_{l-1} \ge a_l > a_j \ge a_{l+1} \ge \cdots \ge a_n$; sau khi đổi chỗ, ta có $a_{j+1} \ge \cdots \ge a_{l-1} \ge a_j > a_l \ge a_{l+1} \ge \cdots \ge a_n$.)
- **L4.** [Đảo ngược $a_{j+1} \dots a_n$.] Đặt $k \leftarrow j + 1$ và $l \leftarrow n$. Sau đó, chừng nào $k < l$, đổi chỗ $a_k \leftrightarrow a_l$ và đặt $k \leftarrow k + 1$, $l \leftarrow l - 1$. Quay lại bước L1. $\blacksquare$

Thuật toán này có nguồn gốc từ Nārāyaṇa Paṇḍita ở Ấn Độ vào thế kỷ 14 (xem Mục 7.2.1.7); nó cũng xuất hiện trong lời tựa của C. F. Hindenburg viết cho cuốn *Specimen Analyticum de Lineis Curvis Secundi Ordinis* của C. F. Rudiger (Leipzig: 1784), xlvi–xlvii, và nó đã liên tục được tái khám phá kể từ đó. Các nhận xét trong ngoặc đơn ở bước L2 và L3 giải thích tại sao nó hoạt động đúng.

<!-- [Vol. 4A | Book Page 320 | PDF Page 337] -->
<a id="page-320"></a>

> *Tin tan din dan bim bam bom bo—*  
> *tan tin din dan bam bim bo bom—*  
> *tin tan dan din bim bam bom bo—*  
> *tan tin dan din bam bim bo bom—*  
> *tan dan tin bam din bo bim bom—*  
> $\dots$ *Tin tan din dan bim bam bom bo.*  
> — DOROTHY L. SAYERS, *The Nine Tailors* (1934)

> *Một hoán vị trên mười chữ số thập phân đơn giản là một số thập phân 10 chữ số*  
> *trong đó tất cả các chữ số đều phân biệt. Do đó tất cả những gì ta cần làm là tạo ra*  
> *mọi số 10 chữ số và chỉ chọn lấy những số nào có các chữ số phân biệt.*  
> *Thật tuyệt vời biết bao khi điện toán tốc độ cao giải phóng chúng ta khỏi*  
> *nỗi nhọc nhằn của việc suy nghĩ! Ta chỉ đơn giản lập trình $k + 1 \to k$*  
> *và kiểm tra các chữ số của $k$ để tìm những sự bằng nhau không mong muốn.*  
> *Cách này cũng cho ta các hoán vị theo thứ tự từ điển nữa!*  
> *Nghĩ lại một cách tỉnh táo hơn $\dots$ quả thực ta cần phải nghĩ ra một cách khác.*  
> — D. H. LEHMER (1957)

Tổng quát, phần tử kế tiếp theo thứ tự từ điển của bất kỳ mẫu tổ hợp $a_1 \dots a_n$ nào đều có thể thu được bằng một thủ tục gồm ba bước:

1. Tìm $j$ lớn nhất sao cho $a_j$ có thể tăng thêm được.
2. Tăng $a_j$ thêm một lượng khả thi nhỏ nhất.
3. Tìm cách nhỏ nhất theo thứ tự từ điển để mở rộng $a_1 \dots a_j$ mới thành một mẫu hoàn chỉnh.

Thuật toán L tuân theo thủ tục tổng quát này trong trường hợp sinh hoán vị, giống hệt như Thuật toán 7.2.1.1M đã tuân theo nó trong trường hợp sinh bộ $n$ phần tử; ta sẽ thấy thêm nhiều ví dụ nữa ở phần sau, khi xem xét các loại mẫu tổ hợp khác. Lưu ý rằng ta có $a_{j+1} \ge \cdots \ge a_n$ vào lúc bắt đầu bước L4. Do đó hoán vị đầu tiên bắt đầu bằng tiền tố hiện hành $a_1 \dots a_j$ là $a_1 \dots a_j a_n \dots a_{j+1}$, và bước L4 tạo ra nó bằng cách thực hiện $\lfloor (n - j)/2 \rfloor$ phép đổi chỗ.

Trong thực tế, bước L2 tìm thấy $j = n - 1$ trong một nửa số lần khi các phần tử phân biệt, bởi vì có đúng $n!/2$ trong số $n!$ hoán vị có $a_{n-1} < a_n$. Do đó Thuật toán L có thể được tăng tốc bằng cách nhận diện trường hợp đặc biệt này, mà không làm cho nó trở nên phức tạp hơn một cách đáng kể. (Xem bài tập 1.) Tương tự, xác suất để $j \le n - t$ chỉ là $1/t!$ khi các $a$ phân biệt; vì vậy các vòng lặp trong các bước L2–L4 thường chạy rất nhanh. Bài tập 6 phân tích thời gian chạy trong trường hợp tổng quát, chỉ ra rằng Thuật toán L có hiệu quả hợp lý ngay cả khi có mặt các phần tử bằng nhau, trừ phi một số giá trị xuất hiện thường xuyên hơn nhiều so với những giá trị khác trong đa tập hợp $\{a_1, a_2, \dots, a_n\}$.

#### Đổi chỗ kề nhau (Adjacent interchanges)

Ở Mục 7.2.1.1 ta đã thấy rằng các mã Gray rất có lợi cho việc sinh các bộ $n$ phần tử, và những xem xét tương tự cũng áp dụng khi ta muốn sinh các hoán vị. Thay đổi đơn giản nhất có thể đối với một hoán vị là đổi chỗ các phần tử kề nhau, và từ Chương 5 ta biết rằng bất kỳ hoán vị nào cũng có thể được sắp xếp vào đúng thứ tự nếu ta thực hiện một dãy thích hợp các phép đổi chỗ như vậy. (Chẳng hạn, Thuật toán 5.2.2B hoạt động theo cách này.) Do đó ta có thể

<!-- [Vol. 4A | Book Page 321 | PDF Page 338] -->
<a id="page-321"></a>

đi ngược lại và thu được bất kỳ hoán vị mong muốn nào, bằng cách bắt đầu với tất cả các phần tử theo đúng thứ tự rồi sau đó đổi chỗ các cặp phần tử kề nhau thích hợp.

Một câu hỏi tự nhiên giờ đây nảy sinh: Có thể duyệt qua *tất cả* các hoán vị của một đa tập hợp cho trước theo cách sao cho chỉ có hai phần tử kề nhau đổi chỗ tại mỗi bước hay không? Nếu được, chương trình tổng thể đang kiểm tra tất cả các hoán vị thường sẽ đơn giản hơn và nhanh hơn, bởi vì nó sẽ chỉ cần tính hiệu ứng của một phép đổi chỗ thay vì phải xử lý lại từ đầu một mảng hoàn toàn mới $a_1 \dots a_n$ mỗi lần.

Than ôi, khi đa tập hợp có các phần tử lặp lại, không phải lúc nào ta cũng tìm được một dãy kiểu Gray như vậy. Ví dụ, sáu hoán vị của $\{1, 1, 2, 2\}$ được nối với nhau theo cách sau đây bởi các phép đổi chỗ kề nhau:
$$1122 \;\frac{\quad}{\quad}\; 1212 \begin{array}{c} \diagup \\ \diagdown \end{array} \begin{matrix} 2112 \\[4pt] 1221 \end{matrix} \begin{array}{c} \diagdown \\ \diagup \end{array} 2121 \;\frac{\quad}{\quad}\; 2211; \tag{2}$$
đồ thị này không có đường đi Hamilton.

Nhưng hầu hết các ứng dụng đều làm việc với các hoán vị của những phần tử *phân biệt*, và đối với trường hợp này thì có tin vui: Một thuật toán đơn giản cho phép sinh tất cả $n!$ hoán vị bằng cách chỉ thực hiện đúng $n! - 1$ phép đổi chỗ kề nhau. Hơn thế nữa, thêm một phép đổi chỗ như vậy nữa sẽ đưa ta quay trở về điểm xuất phát, nên ta có một chu trình Hamilton tương tự như mã nhị phân Gray.

Ý tưởng là lấy một dãy như vậy cho $\{1, \dots, n - 1\}$ và chèn số $n$ vào từng hoán vị theo mọi cách có thể. Ví dụ, nếu $n = 4$, dãy $(123, 132, 312, 321, 231, 213)$ dẫn đến các cột của mảng
$$\begin{matrix}
1234 & 1324 & 3124 & 3214 & 2314 & 2134 \\
1243 & 1342 & 3142 & 3241 & 2341 & 2143 \\
1423 & 1432 & 3412 & 3421 & 2431 & 2413 \\
4123 & 4132 & 4312 & 4321 & 4231 & 4213
\end{matrix}\tag{3}$$
khi $4$ được chèn vào cả bốn vị trí khả dĩ. Bây giờ ta thu được dãy mong muốn bằng cách đọc từ trên xuống dưới ở cột thứ nhất, từ dưới lên trên ở cột thứ hai, từ trên xuống dưới ở cột thứ ba, $\dots$, từ dưới lên trên ở cột cuối cùng: $(1234, 1243, 1423, 4123, 4132, 1432, 1342, 1324, 3124, 3142, \dots, 2143, 2134)$.

Ở Mục 5.1.1 chúng ta đã nghiên cứu các nghịch thế (inversions) của một hoán vị, tức là các cặp phần tử (không nhất thiết kề nhau) nằm sai thứ tự. Mỗi phép đổi chỗ các phần tử kề nhau làm thay đổi tổng số nghịch thế một lượng $\pm 1$. Thực vậy, khi ta xét cái gọi là bảng nghịch thế $c_1 \dots c_n$ của bài tập 5.1.1–7, trong đó $c_j$ là số lượng phần tử nằm ở bên phải của $j$ mà nhỏ hơn $j$, ta thấy rằng các hoán vị trong (3) có các bảng nghịch thế sau đây:
$$\begin{matrix}
0000 & 0010 & 0020 & 0120 & 0110 & 0100 \\
0001 & 0011 & 0021 & 0121 & 0111 & 0101 \\
0002 & 0012 & 0022 & 0122 & 0112 & 0102 \\
0003 & 0013 & 0023 & 0123 & 0113 & 0103
\end{matrix}\tag{4}$$
Và nếu ta đọc các cột này luân phiên xuống và lên như trước, ta thu được chính xác mã Gray phản xạ cho hệ cơ số hỗn hợp $(1, 2, 3, 4)$, giống như trong các Công thức (46)–(51)

<!-- [Vol. 4A | Book Page 322 | PDF Page 339] -->
<a id="page-322"></a>

của Mục 7.2.1.1. Tính chất tương tự vẫn đúng với mọi $n$, như E. W. Dijkstra đã nhận thấy [*Acta Informatica* **6** (1976), 357–359], và nó dẫn chúng ta đến cách phát biểu dưới đây:

**Thuật toán P** (*Đổi chỗ giản đơn — Plain changes*). Cho một dãy $a_1 a_2 \dots a_n$ gồm $n$ phần tử phân biệt, thuật toán này sinh tất cả các hoán vị của chúng bằng cách lặp đi lặp lại việc đổi chỗ các cặp kề nhau. Nó sử dụng một mảng phụ $c_1 c_2 \dots c_n$, biểu diễn các nghịch thế như mô tả ở trên, chạy qua tất cả các dãy số nguyên sao cho
$$0 \le c_j < j \qquad \text{với } 1 \le j \le n. \tag{5}$$
Một mảng khác $o_1 o_2 \dots o_n$ điều khiển chiều thay đổi của các phần tử $c_j$.

- **P1.** [Khởi tạo.] Đặt $c_j \leftarrow 0$ và $o_j \leftarrow 1$ với $1 \le j \le n$.
- **P2.** [Thăm.] Thăm hoán vị $a_1 a_2 \dots a_n$.
- **P3.** [Chuẩn bị đổi.] Đặt $j \leftarrow n$ và $s \leftarrow 0$. (Các bước tiếp theo xác định tọa độ $j$ mà tại đó $c_j$ sắp thay đổi, bảo toàn (5); biến $s$ là số lượng chỉ số $k > j$ sao cho $c_k = k - 1$.)
- **P4.** [Sẵn sàng đổi chưa?] Đặt $q \leftarrow c_j + o_j$. Nếu $q < 0$, chuyển sang bước P7; nếu $q = j$, chuyển sang bước P6.
- **P5.** [Đổi.] Đổi chỗ $a_{j - c_j + s} \leftrightarrow a_{j - q + s}$. Sau đó đặt $c_j \leftarrow q$ và quay lại bước P2.
- **P6.** [Tăng $s$.] Kết thúc nếu $j = 1$; ngược lại đặt $s \leftarrow s + 1$.
- **P7.** [Đổi chiều.] Đặt $o_j \leftarrow -o_j$, $j \leftarrow j - 1$, và quay lại bước P4. $\blacksquare$

Thủ tục này, hiển nhiên hoạt động đúng với mọi $n \ge 1$, bắt nguồn từ nước Anh thế kỷ 17, khi những người rung chuông nhà thờ bắt đầu phong tục thú vị là rung một bộ chuông theo tất cả các hoán vị có thể. Họ gọi Thuật toán P là phương pháp *đổi chỗ giản đơn* (plain changes). Hình 38(a) minh họa "Bốn mươi tám tiếng chuông Cambridge" (Cambridge Forty-Eight), một dãy không chính quy và mang tính ứng biến gồm $48$ hoán vị trên $5$ quả chuông từng được sử dụng vào đầu những năm 1600, trước khi nguyên lý đổi chỗ giản đơn tiết lộ cách đạt được toàn bộ $5! = 120$ khả năng. Lịch sử lâu đời đáng kính của Thuật toán P đã được truy nguyên về một bản thảo của Peter Mundy hiện lưu giữ tại Thư viện Bodleian, được viết vào khoảng năm 1653 và được Ernest Morris chép lại trong cuốn *The History and Art of Change Ringing* (1931), 29–30. Không lâu sau đó, một cuốn sách nổi tiếng có tên *Tintinnalogia*, được xuất bản ẩn danh vào năm 1668 nhưng nay được biết là do Richard Duckworth và Fabian Stedman chấp bút, đã dành 60 trang đầu tiên để mô tả chi tiết phương pháp đổi chỗ giản đơn, đi dần từ $n = 3$ lên đến trường hợp $n$ lớn tùy ý.

> Cambridge Forty-eight, *trong suốt nhiều năm,*  
> *từng là* Hồi chuông *lớn nhất từng được* Rung *hoặc được phát minh; nhưng giờ đây,*  
> *chẳng phải* Bốn mươi tám, *cũng chẳng phải* Một trăm, *hay* Bảy trăm hai mươi,  
> *hay bất kỳ Con số nào có thể giới hạn được chúng ta; bởi ta có thể* Rung các Biến đổi, Đến vô tận  
> $\dots$ *Trên bốn Quả chuông, có* Hai mươi tư Biến đổi khác nhau,  
> *khi Rung chúng, có một Quả chuông được gọi là* Chuông Săn (Hunt),  
> *và ba quả còn lại là các* Chuông Cực (Extream Bells);  
> *Chuông* Săn *di chuyển, và săn lùng lên xuống liên tục* $\dots$;  
> *hai trong số các* Chuông Cực *thực hiện một* Phép đổi  
> *mỗi khi* Chuông Săn *đi tới phía trước hoặc phía sau chúng.*  
> — R. DUCKWORTH và F. STEDMAN, *Tintinnalogia* (1668)

<!-- [Vol. 4A | Book Page 323 | PDF Page 340] -->
<a id="page-323"></a>

![Hình 38. Bốn mẫu từng được sử dụng ở nước Anh thế kỷ 17 để rung các hoán vị của năm quả chuông nhà thờ khác nhau. Mẫu (b) tương ứng với Thuật toán P.](../../assets/vol4a/fig_7_2_1_2_38_bell_ringing.png)

**Hình 38.** Bốn mẫu từng được sử dụng ở nước Anh thế kỷ 17 để rung các hoán vị của năm quả chuông nhà thờ khác nhau. Mẫu (b) tương ứng với Thuật toán P.

Những người đam mê rung chuông ở Anh chẳng bao lâu sau đã tiếp tục phát triển các sơ đồ phức tạp hơn trong đó có hai hay nhiều cặp chuông đổi chỗ đồng thời. Chẳng hạn, họ đã nghĩ ra mẫu trong Hình 38(c) được biết đến với tên gọi Grandsire Doubles, "Hồi chuông hay nhất và tài tình nhất từng được biên soạn, để rung trên năm quả chuông" [*Tintinnalogia*, trang 95]. Những phương pháp cầu kỳ hơn như thế thú vị hơn Thuật toán P xét trên quan điểm âm nhạc, nhưng chúng ít hữu ích hơn trong các ứng dụng máy tính, nên ta sẽ không đi sâu vào chúng ở đây. Độc giả quan tâm có thể tìm hiểu thêm bằng cách đọc cuốn sách của W. G. Wilson, *Change Ringing* (1965); xem thêm A. T. White, *AMM* **103** (1996), 771–778.

H. F. Trotter đã công bố bản cài đặt máy tính đầu tiên của phương pháp đổi chỗ giản đơn trong *CACM* **5** (1962), 434–435. Thuật toán này khá hiệu quả, đặc biệt là khi nó được tinh gọn như trong bài tập 16, bởi vì cứ trong mỗi $n$ hoán vị thì có $n - 1$ hoán vị được sinh ra mà không cần dùng đến các bước P6 và P7. Ngược lại, Thuật toán L chỉ đạt được trường hợp tốt nhất của nó trong khoảng một nửa thời gian.

Thực tế là Thuật toán P thực hiện đúng một phép đổi chỗ cho mỗi lần thăm có nghĩa là các hoán vị mà nó sinh ra luân phiên nhau chẵn và lẻ (xem bài tập 5.1.1–13). Do đó ta có thể sinh tất cả các hoán vị chẵn bằng cách chỉ đơn giản bỏ qua các hoán vị lẻ. Thực chất, các bảng $c$ và $o$ giúp ta dễ dàng theo dõi tổng số nghịch thế hiện hành, $c_1 + \cdots + c_n$, trong suốt quá trình chạy.

Nhiều chương trình cần sinh đi sinh lại cùng các hoán vị đó nhiều lần, và trong những trường hợp như vậy ta không cần phải chạy qua các bước của Thuật toán P mỗi lần. Ta có thể chỉ đơn giản chuẩn bị sẵn một danh sách các phép chuyển thích hợp, sử dụng phương pháp sau đây:

**Thuật toán T** (*Các phép chuyển đổi chỗ giản đơn*). Thuật toán này tính một bảng $t[1]$, $t[2]$, $\dots$, $t[n! - 1]$ sao cho các hành động của Thuật toán P tương đương với các phép đổi chỗ liên tiếp $a_{t[k]} \leftrightarrow a_{t[k]+1}$ với $1 \le k < n!$. Ta giả thiết rằng $n \ge 2$.

- **T1.** [Khởi tạo.] Đặt $N \leftarrow n!$, $d \leftarrow N/2$, $t[d] \leftarrow 1$, và $m \leftarrow 2$.

<!-- [Vol. 4A | Book Page 324 | PDF Page 341] -->
<a id="page-324"></a>

- **T2.** [Lặp theo $m$.] Kết thúc nếu $m = n$. Ngược lại đặt $m \leftarrow m + 1$, $d \leftarrow d/m$, và $k \leftarrow 0$. (Ta duy trì điều kiện $d = n!/m!$.)
- **T3.** [Săn xuôi.] Đặt $k \leftarrow k + d$ và $j \leftarrow m - 1$. Sau đó chừng nào $j > 0$, đặt $t[k] \leftarrow j$, $k \leftarrow k + d$, và $j \leftarrow j - 1$.
- **T4.** [Độ lệch.] Đặt $t[k] \leftarrow t[k] + 1$.
- **T5.** [Săn ngược.] Đặt $k \leftarrow k + d$, $j \leftarrow 1$. Chừng nào $j < m$, đặt $t[k] \leftarrow j$, $k \leftarrow k + d$, $j \leftarrow j + 1$. Sau đó quay lại bước T3 nếu $k < N$, ngược lại quay lại bước T2. $\blacksquare$

Ví dụ, nếu $n = 4$ ta nhận được bảng $(t[1], t[2], \dots, t[23]) = (3, 2, 1, 3, 1, 2, 3, 1, 3, 2, 1, 3, 1, 2, 3, 1, 3, 2, 1, 3, 1, 2, 3)$.

#### Câu đố chữ-số (Alphametics)

Bây giờ ta hãy xét một loại câu đố đơn giản trong đó các hoán vị tỏ ra hữu ích: Làm thế nào mẫu
$$\begin{array}{r@{\;}l}
& \mathtt{SEND} \\
+ & \mathtt{MORE} \\
\hline
& \mathtt{MONEY}
\end{array}\tag{6}$$
có thể biểu diễn một phép cộng đúng, nếu mỗi chữ cái đại diện cho một chữ số thập phân khác nhau? [H. E. Dudeney, *Strand* **68** (1924), 97, 214.] Những câu đố như vậy thường được gọi là "alphametics" (toán đố chữ-số), một từ do J. A. H. Hunter đặt ra [*Globe and Mail* (Toronto: 27 October 1955), 27]; một thuật ngữ khác, "cryptarithm" (mật mã số học), cũng đã được S. Vatriquant đề xuất [*Sphinx* **1** (May 1931), 50].

Bài toán đố chữ-số kinh điển (6) có thể dễ dàng giải bằng tay (xem bài tập 21). Nhưng hãy giả sử ta muốn xử lý một tập hợp lớn gồm các bài toán đố chữ-số phức tạp, trong đó một số bài có thể vô nghiệm trong khi những bài khác có thể có hàng tá nghiệm. Khi đó ta có thể tiết kiệm thời gian bằng cách lập trình cho máy tính thử qua tất cả các hoán vị của các chữ số khớp với một mẫu cho trước, xem những hoán vị nào mang lại một tổng đúng. [Một chương trình máy tính để giải toán đố chữ-số đã được John Beidler công bố trong *Creative Computing* **4**, 6 (November–December 1978), 110–113.]

Ta cũng có thể nâng tầm nhìn lên một chút và xét các bài toán đố chữ-số cộng tính nói chung, không chỉ xử lý những tổng đơn giản như (6) mà còn cả những ví dụ như
$$\mathtt{VIOLIN} + \mathtt{VIOLIN} + \mathtt{VIOLA} = \mathtt{TRIO} + \mathtt{SONATA}.$$
Tương đương, ta muốn giải các câu đố như
$$2(\mathtt{VIOLIN}) + \mathtt{VIOLA} - \mathtt{TRIO} - \mathtt{SONATA} = 0, \tag{7}$$
trong đó cho trước một tổng của các số hạng với hệ số nguyên và mục tiêu là thu được giá trị không bằng cách thay thế các chữ số thập phân phân biệt cho các chữ cái khác nhau. Mỗi chữ cái trong một bài toán như vậy có một "chữ ký" (signature) thu được bằng cách thay $1$ cho chữ cái đó và $0$ cho các chữ cái còn lại; chẳng hạn, chữ ký của $\mathtt{I}$ trong (7) là
$$2(010010) + 01000 - 0010 - 000000,$$
tức là $21010$. Nếu ta gán tùy ý các mã $(1, 2, \dots, 10)$ cho các chữ cái $(\mathtt{V, I, O, L, N, A, T, R, S, X})$, thì các chữ ký tương ứng với (7) là
$$\begin{gathered}
s_1 = 210000, \quad s_2 = 21010, \quad s_3 = -7901, \quad s_4 = 210, \quad s_5 = -998, \\
s_6 = -100, \quad s_7 = -1010, \quad s_8 = -100, \quad s_9 = -100000, \quad s_{10} = 0.
\end{gathered}\tag{8}$$

<!-- [Vol. 4A | Book Page 325 | PDF Page 342] -->
<a id="page-325"></a>

(Một chữ cái bổ sung, $\mathtt{X}$, đã được thêm vào bởi vì ta cần đủ mười chữ cái.) Bài toán bây giờ là tìm tất cả các hoán vị $a_1 \dots a_{10}$ của $\{0, 1, \dots, 9\}$ sao cho
$$a \cdot s = \sum_{j=1}^{10} a_j s_j = 0. \tag{9}$$
Ngoài ra còn có một điều kiện phụ, bởi vì các con số trong toán đố chữ-số không được phép có số không làm chữ số dẫn đầu. Ví dụ, các phép cộng
$$\begin{array}{r@{\;}l} & 7316 \\ + & 0823 \\ \hline & 08139 \end{array}
\qquad \text{và} \qquad
\begin{array}{r@{\;}l} & 5731 \\ + & 0647 \\ \hline & 06378 \end{array}
\qquad \text{và} \qquad
\begin{array}{r@{\;}l} & 6524 \\ + & 0735 \\ \hline & 07259 \end{array}
\qquad \text{và} \qquad
\begin{array}{r@{\;}l} & 2817 \\ + & 0368 \\ \hline & 03185 \end{array}$$
cùng vô số phép cộng khác *không* được coi là những nghiệm hợp lệ của (6). Tổng quát, có một tập hợp $F$ gồm các chữ cái đầu tiên sao cho ta phải có
$$a_j \ne 0 \qquad \text{với mọi } j \in F; \tag{10}$$
tập hợp $F$ tương ứng với (7) và (8) là $\{1, 7, 9\}$.

Một cách để giải quyết một họ các bài toán đố chữ-số cộng tính là bắt đầu bằng việc sử dụng Thuật toán T để chuẩn bị một bảng gồm $10! - 1$ phép chuyển $t[k]$. Sau đó, đối với mỗi bài toán được xác định bởi một dãy chữ ký $(s_1, \dots, s_{10})$ và một tập chữ cái đầu $F$, ta có thể vét cạn tìm các nghiệm như sau:

- **A1.** [Khởi tạo.] Đặt $a_1 a_2 \dots a_{10} \leftarrow 01 \dots 9$, $v \leftarrow \sum_{j=1}^{10} (j - 1)s_j$, $k \leftarrow 1$, và $\delta_j \leftarrow s_{j+1} - s_j$ với $1 \le j < 10$.
- **A2.** [Kiểm tra.] Nếu $v = 0$ và nếu (10) thỏa mãn, xuất nghiệm $a_1 \dots a_{10}$.
- **A3.** [Hoán đổi.] Dừng nếu $k = 10!$. Ngược lại đặt $j \leftarrow t[k]$, $v \leftarrow v - (a_{j+1} - a_j)\delta_j$, $a_{j+1} \leftrightarrow a_j$, $k \leftarrow k + 1$, và quay lại bước A2. $\blacksquare$

Bước A3 được lý giải bởi thực tế là việc hoán đổi $a_j$ với $a_{j+1}$ chỉ đơn giản làm giảm $a \cdot s$ đi một lượng $(a_{j+1} - a_j)(s_{j+1} - s_j)$. Mặc dù $10!$ bằng $3{,}628{,}800$, một con số khá lớn, các phép toán ở bước A3 đơn giản đến mức toàn bộ công việc chỉ mất một phần nhỏ của giây trên một máy tính hiện đại.

Một bài toán đố chữ-số được gọi là *thuần khiết* (pure) nếu nó có một nghiệm duy nhất. Đáng tiếc là (7) không thuần khiết; cả hai hoán vị $1764802539$ và $3546281970$ đều giải được (9) và (10), do đó ta có cả
$$176478 + 176478 + 17640 = 2576 + 368020$$
lẫn
$$354652 + 354652 + 35468 = 1954 + 742818.$$
Hơn nữa $s_6 = s_8$ trong (8), nên ta có thể thu thêm hai nghiệm nữa bằng cách đổi chỗ các chữ số được gán cho $\mathtt{A}$ và $\mathtt{R}$.

Mặt khác, (6) *là* thuần khiết, thế nhưng phương pháp ta vừa mô tả sẽ tìm thấy hai hoán vị khác nhau giải được nó. Lý do là vì (6) chỉ liên quan đến tám chữ cái phân biệt, nên ta sẽ thiết lập nó để giải bằng cách sử dụng hai chữ ký giả $s_9 = s_{10} = 0$. Tổng quát, một bài toán đố chữ-số có $m$ chữ cái phân biệt sẽ có $10 - m$ chữ ký giả $s_{m+1} = \cdots = s_{10} = 0$, và mỗi nghiệm của nó sẽ được tìm thấy $(10 - m)!$ lần trừ phi ta bắt buộc rằng, chẳng hạn, $a_{m+1} < \cdots < a_{10}$.

<!-- [Vol. 4A | Book Page 326 | PDF Page 343] -->
<a id="page-326"></a>

#### Một khuôn khổ tổng quát

Rất nhiều thuật toán đã được đề xuất để sinh các hoán vị của những đối tượng phân biệt, và cách tốt nhất để hiểu chúng là áp dụng các tính chất nhân của các hoán vị mà ta đã nghiên cứu ở Mục 1.3.3. Phục vụ cho mục đích này, ta sẽ thay đổi ký hiệu một chút, bằng cách sử dụng cách đánh chỉ số bắt đầu từ 0 và viết $a_0 a_1 \dots a_{n-1}$ cho các hoán vị của $\{0, 1, \dots, n - 1\}$ thay vì viết $a_1 a_2 \dots a_n$ cho các hoán vị của $\{1, 2, \dots, n\}$. Quan trọng hơn, ta sẽ xét các sơ đồ sinh hoán vị trong đó phần lớn hoạt động diễn ra ở phía *bên trái*, sao cho tất cả các hoán vị của $\{0, 1, \dots, k - 1\}$ sẽ được sinh ra trong $k!$ bước đầu tiên, với $1 \le k \le n$. Chẳng hạn, một sơ đồ như vậy cho $n = 4$ là
$$\begin{matrix}
0123, & 1023, & 0213, & 2013, & 1203, & 2103, & 0132, & 1032, & 0312, & 3012, & 1302, & 3102, \\
0231, & 2031, & 0321, & 3021, & 2301, & 3201, & 1230, & 2130, & 1320, & 3120, & 2310, & 3210;
\end{matrix}\tag{11}$$
thứ tự này được gọi là "thứ tự đối từ điển đảo ngược" (reverse colex order), bởi vì nếu ta phản xạ các xâu từ phải sang trái ta sẽ nhận được $3210$, $3201$, $3120$, $\dots$, $0123$, tức đảo ngược của thứ tự từ điển. Một cách khác để nghĩ về (11) là xem các mục như $(n - a_n)\dots(n - a_2)(n - a_1)$, trong đó $a_1 a_2 \dots a_n$ chạy theo thứ tự từ điển qua các hoán vị của $\{1, 2, \dots, n\}$.

Hãy nhớ lại từ Mục 1.3.3 rằng một hoán vị như $\alpha = 250143$ có thể được viết hoặc dưới dạng hai dòng
$$\alpha = \begin{pmatrix} 0 & 1 & 2 & 3 & 4 & 5 \\ 2 & 5 & 0 & 1 & 4 & 3 \end{pmatrix}$$
hoặc dưới dạng chu trình gọn hơn
$$\alpha = (0\;2)(1\;5\;3),$$
với ý nghĩa là $\alpha$ biến $0 \mapsto 2$, $1 \mapsto 5$, $2 \mapsto 0$, $3 \mapsto 1$, $4 \mapsto 4$, và $5 \mapsto 3$; một chu trình độ dài 1 như '$(4)$' không cần phải viết ra. Vì $4$ là một điểm bất động của hoán vị này nên ta nói rằng "$\alpha$ giữ cố định $4$". Ta cũng viết $0\alpha = 2$, $1\alpha = 5$, v.v., nói rằng $j\alpha$ là "ảnh của $j$ qua $\alpha$". Phép nhân các hoán vị, như $\alpha$ nhân với $\beta$ trong đó $\beta = 543210$, được thực hiện dễ dàng hoặc dưới dạng hai dòng
$$\alpha\beta = \begin{pmatrix} 0 & 1 & 2 & 3 & 4 & 5 \\ 2 & 5 & 0 & 1 & 4 & 3 \end{pmatrix} \begin{pmatrix} 0 & 1 & 2 & 3 & 4 & 5 \\ 5 & 4 & 3 & 2 & 1 & 0 \end{pmatrix} = \begin{pmatrix} 0 & 1 & 2 & 3 & 4 & 5 \\ 2 & 5 & 0 & 1 & 4 & 3 \end{pmatrix} \begin{pmatrix} 2 & 5 & 0 & 1 & 4 & 3 \\ 3 & 0 & 5 & 4 & 1 & 2 \end{pmatrix} = \begin{pmatrix} 0 & 1 & 2 & 3 & 4 & 5 \\ 3 & 0 & 5 & 4 & 1 & 2 \end{pmatrix}$$
hoặc dưới dạng chu trình
$$\alpha\beta = (0\;2)(1\;5\;3) \cdot (0\;5)(1\;4)(2\;3) = (0\;3\;4\;1)(2\;5).$$
Lưu ý rằng ảnh của $1$ qua $\alpha\beta$ là $1(\alpha\beta) = (1\alpha)\beta = 5\beta = 0$, v.v. *Cảnh báo:* Khoảng một nửa số sách viết về các hoán vị nhân chúng theo chiều ngược lại (từ phải sang trái), hình dung rằng $\alpha\beta$ có nghĩa là $\beta$ phải được tác động trước $\alpha$. Lý do là vì ký hiệu hàm truyền thống, trong đó người ta viết $\alpha(1) = 5$, làm cho ta cảm thấy tự nhiên khi nghĩ rằng $\alpha\beta(1)$ phải có nghĩa là $\alpha(\beta(1)) = \alpha(4) = 4$. Tuy nhiên, cuốn sách hiện tại đi theo triết lý kia, và chúng ta sẽ luôn nhân các hoán vị từ trái sang phải.

Thứ tự của phép nhân cần phải được hiểu thật kỹ khi các hoán vị được biểu diễn bằng các mảng số. Chẳng hạn, nếu ta "tác động" phép phản xạ $\beta = 543210$ lên hoán vị $\alpha = 250143$, kết quả $341052$ không phải là $\alpha\beta$

<!-- [Vol. 4A | Book Page 327 | PDF Page 344] -->
<a id="page-327"></a>

mà là $\beta\alpha$. Tổng quát, thao tác thay thế một hoán vị $\alpha = a_0 a_1 \dots a_{n-1}$ bằng một cách sắp xếp lại nào đó $a_{0\beta} a_{1\beta} \dots a_{(n-1)\beta}$ biến $k \mapsto a_{k\beta} = k\beta\alpha$. Việc hoán vị các *vị trí* bởi $\beta$ tương ứng với *phép nhân trước* (premultiplication) bởi $\beta$, biến $\alpha$ thành $\beta\alpha$; việc hoán vị các *giá trị* bởi $\beta$ tương ứng với *phép nhân sau* (postmultiplication) bởi $\beta$, biến $\alpha$ thành $\alpha\beta$. Do đó, chẳng hạn, một bộ sinh hoán vị đổi chỗ $a_1 \leftrightarrow a_2$ đang thực hiện nhân trước hoán vị hiện hành với $(1\;2)$, và nhân sau nó với $(a_1\;a_2)$.

Theo một đề xuất của Évariste Galois vào năm 1830, một tập hợp khác rỗng $G$ gồm các hoán vị được gọi là tạo thành một *nhóm* (group) nếu nó đóng kín đối với phép nhân, nghĩa là nếu tích $\alpha\beta$ thuộc $G$ bất cứ khi nào $\alpha$ và $\beta$ là các phần tử của $G$ [xem *Écrits et Mémoires Mathématiques d'Évariste Galois* (Paris: 1962), 47]. Hãy xét, chẳng hạn, khối lập phương 4 chiều (4-cube) được biểu diễn dưới dạng một mặt xuyến $4 \times 4$
$$\begin{array}{|cccc|}
\hline
\mathtt{0} & \mathtt{1} & \mathtt{3} & \mathtt{2} \\
\mathtt{4} & \mathtt{5} & \mathtt{7} & \mathtt{6} \\
\mathtt{c} & \mathtt{d} & \mathtt{f} & \mathtt{e} \\
\mathtt{8} & \mathtt{9} & \mathtt{b} & \mathtt{a} \\
\hline
\end{array}\tag{12}$$
như trong bài tập 7.2.1.1–17, và gọi $G$ là tập hợp tất cả các hoán vị của các đỉnh $\{\mathtt{0}, \mathtt{1}, \dots, \mathtt{f}\}$ bảo toàn tính kề nhau: Một hoán vị $\alpha$ thuộc $G$ khi và chỉ khi $u \;\text{---}\; v$ kéo theo $u\alpha \;\text{---}\; v\alpha$ trong khối lập phương 4 chiều. (Ở đây ta đang dùng các chữ số thập lục phân $(\mathtt{0}, \mathtt{1}, \dots, \mathtt{f})$ để đại diện cho các số nguyên $(0, 1, \dots, 15)$. Các nhãn trong (12) được chọn sao cho $u \;\text{---}\; v$ khi và chỉ khi $u$ và $v$ chỉ khác nhau ở đúng một vị trí bit.) Tập hợp $G$ này hiển nhiên là một nhóm, và các phần tử của nó được gọi là các phép đối xứng hay các "tự đẳng cấu" (automorphisms) của khối lập phương 4 chiều.

Các nhóm hoán vị $G$ được biểu diễn một cách thuận tiện bên trong máy tính thông qua một *bảng Sims* (Sims table), do Charles C. Sims giới thiệu [*Computational Methods in Abstract Algebra* (Oxford: Pergamon, 1970), 169–183], đó là một họ các tập con $S_1, S_2, \dots$ của $G$ có tính chất sau đây: $S_k$ chứa đúng một hoán vị $\sigma_{kj}$ biến $k \mapsto j$ và giữ cố định giá trị của tất cả các phần tử lớn hơn $k$, bất cứ khi nào $G$ có chứa một hoán vị như thế. Ta cho $\sigma_{kk}$ là hoán vị đồng nhất, vốn luôn có mặt trong $G$; còn khi $0 \le j < k$, bất kỳ hoán vị thích hợp nào cũng có thể được chọn để đóng vai trò của $\sigma_{kj}$. Ưu điểm chính của một bảng Sims là nó cung cấp một biểu diễn thuận tiện cho toàn bộ nhóm:

**Bổ đề S.** *Cho $S_1, S_2, \dots, S_{n-1}$ là một bảng Sims cho một nhóm $G$ gồm các hoán vị trên $\{0, 1, \dots, n - 1\}$. Khi đó mọi phần tử $\alpha$ của $G$ đều có một biểu diễn duy nhất*
$$\alpha = \sigma_1 \sigma_2 \dots \sigma_{n-1}, \qquad \text{trong đó } \sigma_k \in S_k \text{ với } 1 \le k < n. \tag{13}$$

*Chứng minh.* Nếu $\alpha$ có một biểu diễn như vậy và nếu $\sigma_{n-1}$ là hoán vị $\sigma_{(n-1)j} \in S_{n-1}$, thì $\alpha$ biến $n - 1 \mapsto j$, bởi vì mọi phần tử của $S_1 \cup \cdots \cup S_{n-2}$ đều giữ cố định giá trị của $n - 1$. Ngược lại, nếu $\alpha$ biến $n - 1 \mapsto j$ thì ta có $\alpha = \alpha'\sigma_{(n-1)j}$, trong đó
$$\alpha' = \alpha\sigma_{(n-1)j}^-$$
là một hoán vị của $G$ giữ cố định $n - 1$. (Giống như ở Mục 1.3.3, $\sigma^-$ ký hiệu nghịch đảo của $\sigma$.) Tập hợp $G'$ gồm tất cả các hoán vị như vậy là một nhóm, và $S_1, \dots, S_{n-2}$ là một bảng Sims cho $G'$; do đó kết quả được suy ra bằng quy nạp theo $n$. $\blacksquare$

<!-- [Vol. 4A | Book Page 328 | PDF Page 345] -->
<a id="page-328"></a>

Ví dụ, một chút tính toán cho thấy rằng một bảng Sims khả dĩ cho nhóm tự đẳng cấu của khối lập phương 4 chiều là
$$\begin{aligned}
S_{\mathtt{f}} &= \{(),\; (\mathtt{01})(\mathtt{23})(\mathtt{45})(\mathtt{67})(\mathtt{89})(\mathtt{ab})(\mathtt{cd})(\mathtt{ef}),\; \dots, \\
&\qquad\qquad\qquad\qquad\qquad\qquad (\mathtt{0f})(\mathtt{1e})(\mathtt{2d})(\mathtt{3c})(\mathtt{4b})(\mathtt{5a})(\mathtt{69})(\mathtt{78})\}; \\
S_{\mathtt{e}} &= \{(),\; (\mathtt{12})(\mathtt{56})(\mathtt{9a})(\mathtt{de}),\; (\mathtt{14})(\mathtt{36})(\mathtt{9c})(\mathtt{be}),\; (\mathtt{18})(\mathtt{3a})(\mathtt{5c})(\mathtt{7e})\}; \\
S_{\mathtt{d}} &= \{(),\; (\mathtt{24})(\mathtt{35})(\mathtt{ac})(\mathtt{bd}),\; (\mathtt{28})(\mathtt{39})(\mathtt{6c})(\mathtt{7d})\}; \\
S_{\mathtt{c}} &= \{()\}; \\
S_{\mathtt{b}} &= \{(),\; (\mathtt{48})(\mathtt{59})(\mathtt{6a})(\mathtt{7b})\}; \\
S_{\mathtt{a}} &= S_{\mathtt{9}} = \cdots = S_{\mathtt{1}} = \{()\};
\end{aligned}\tag{14}$$
ở đây $S_{\mathtt{f}}$ chứa $16$ hoán vị $\sigma_{\mathtt{f}j}$ với $0 \le j \le 15$, lần lượt biến $i \mapsto i \oplus (15 - j)$ với $0 \le i \le 15$. Tập hợp $S_{\mathtt{e}}$ chỉ chứa bốn hoán vị, bởi vì một tự đẳng cấu giữ cố định $\mathtt{f}$ buộc phải biến $\mathtt{e}$ thành một đỉnh láng giềng của $\mathtt{f}$; do đó ảnh của $\mathtt{e}$ phải là $\mathtt{e}$ hoặc $\mathtt{d}$ hoặc $\mathtt{b}$ hoặc $\mathtt{7}$. Tập hợp $S_{\mathtt{c}}$ chỉ chứa hoán vị đồng nhất, bởi vì một tự đẳng cấu giữ cố định $\mathtt{f}$, $\mathtt{e}$, và $\mathtt{d}$ cũng buộc phải giữ cố định $\mathtt{c}$. Hầu hết các nhóm đều có $S_k = \{()\}$ với mọi giá trị nhỏ của $k$, giống như trong ví dụ này; do đó một bảng Sims thường chỉ cần chứa một số lượng hoán vị khá nhỏ mặc dù bản thân nhóm có thể rất lớn.

Biểu diễn Sims (13) giúp ta dễ dàng kiểm tra xem một hoán vị cho trước $\alpha$ có nằm trong $G$ hay không: Trước hết ta xác định $\sigma_{n-1} = \sigma_{(n-1)j}$, trong đó $\alpha$ biến $n - 1 \mapsto j$, và ta đặt $\alpha' = \alpha\sigma_{n-1}^-$; sau đó ta xác định $\sigma_{n-2} = \sigma_{(n-2)j'}$, trong đó $\alpha'$ biến $n - 2 \mapsto j'$, và ta đặt $\alpha'' = \alpha'\sigma_{n-2}^-$; và cứ tiếp tục như vậy. Nếu tại bất kỳ bước nào hoán vị $\sigma_{kj}$ cần tìm không tồn tại trong $S_k$, thì hoán vị ban đầu $\alpha$ không thuộc $G$. Trong trường hợp của (14), quá trình này phải rút gọn $\alpha$ về hoán vị đồng nhất sau khi tìm được $\sigma_{\mathtt{f}}$, $\sigma_{\mathtt{e}}$, $\sigma_{\mathtt{d}}$, $\sigma_{\mathtt{c}}$, và $\sigma_{\mathtt{b}}$.

Ví dụ, cho $\alpha$ là hoán vị $(\mathtt{14})(\mathtt{28})(\mathtt{3c})(\mathtt{69})(\mathtt{7d})(\mathtt{be})$, tương ứng với việc chuyển vị (12) qua đường chéo chính $\{\mathtt{0, 5, f, a}\}$ của nó. Vì $\alpha$ giữ cố định $\mathtt{f}$, $\sigma_{\mathtt{f}}$ sẽ là hoán vị đồng nhất $()$, và $\alpha' = \alpha$. Tiếp theo, $\sigma_{\mathtt{e}}$ là phần tử của $S_{\mathtt{e}}$ biến $\mathtt{e} \mapsto \mathtt{b}$, cụ thể là $(\mathtt{14})(\mathtt{36})(\mathtt{9c})(\mathtt{be})$, và ta tìm được $\alpha'' = (\mathtt{28})(\mathtt{39})(\mathtt{6c})(\mathtt{7d})$. Hoán vị này thuộc $S_{\mathtt{d}}$, nên $\alpha$ quả thực là một tự đẳng cấu của khối lập phương 4 chiều.

Ngược lại, (13) cũng giúp ta dễ dàng sinh tất cả các phần tử của nhóm tương ứng. Ta chỉ đơn giản duyệt qua tất cả các hoán vị có dạng
$$\sigma(1, c_1)\sigma(2, c_2)\dots\sigma(n - 1, c_{n-1}),$$
trong đó $\sigma(k, c_k)$ là phần tử thứ $(c_k + 1)$ của $S_k$ với $0 \le c_k < s_k = |S_k|$ và $1 \le k < n$, sử dụng bất kỳ thuật toán nào của Mục 7.2.1.1 chạy qua tất cả các bộ $(n - 1)$ phần tử $(c_1, \dots, c_{n-1})$ ứng với các cơ số tương ứng $(s_1, \dots, s_{n-1})$.

#### Sử dụng khuôn khổ tổng quát

Mối quan tâm chính của chúng ta là nhóm gồm *tất cả* các hoán vị trên $\{0, 1, \dots, n - 1\}$, và trong trường hợp này mọi tập hợp $S_k$ của một bảng Sims sẽ chứa $k + 1$ phần tử $\{\sigma(k, 0), \sigma(k, 1), \dots, \sigma(k, k)\}$, trong đó $\sigma(k, 0)$ là hoán vị đồng nhất còn các phần tử khác biến $k$ thành các giá trị $\{0, \dots, k - 1\}$ theo một thứ tự nào đó. (Hoán vị $\sigma(k, j)$ không nhất thiết phải trùng với $\sigma_{kj}$, và thường thì nó khác.) Mọi bảng Sims như vậy đều dẫn đến một bộ sinh hoán vị, theo phác thảo dưới đây:

<!-- [Vol. 4A | Book Page 329 | PDF Page 346] -->
<a id="page-329"></a>

**Thuật toán G** (*Bộ sinh hoán vị tổng quát*). Cho một bảng Sims $(S_1, S_2, \dots, S_{n-1})$ trong đó mỗi $S_k$ có $k + 1$ phần tử $\sigma(k, j)$ như vừa mô tả, thuật toán này sinh tất cả các hoán vị $a_0 a_1 \dots a_{n-1}$ của $\{0, 1, \dots, n - 1\}$, sử dụng một bảng điều khiển phụ $c_n \dots c_2 c_1$.

- **G1.** [Khởi tạo.] Đặt $a_j \leftarrow j$ và $c_{j+1} \leftarrow 0$ với $0 \le j < n$.
- **G2.** [Thăm.] (Tại điểm này số cơ số hỗn hợp $\left[\begin{smallmatrix} c_{n-1}, & \dots, & c_2, & c_1 \\ n, & \dots, & 3, & 2 \end{smallmatrix}\right]$ là số lượng hoán vị đã được thăm cho đến lúc này.) Thăm hoán vị $a_0 a_1 \dots a_{n-1}$.
- **G3.** [Cộng $1$ vào $c_n \dots c_2 c_1$.] Đặt $k \leftarrow 1$. Chừng nào $c_k = k$, đặt $c_k \leftarrow 0$ và $k \leftarrow k + 1$. Kết thúc thuật toán nếu $k = n$; ngược lại đặt $c_k \leftarrow c_k + 1$.
- **G4.** [Hoán vị.] Tác động hoán vị $\tau(k, c_k)\omega(k - 1)^-$ lên $a_0 a_1 \dots a_{n-1}$, như giải thích dưới đây, và quay lại bước G2. $\blacksquare$

Việc tác động một hoán vị $\pi$ lên $a_0 a_1 \dots a_{n-1}$ có nghĩa là thay thế $a_j$ bằng $a_{j\pi}$ với $0 \le j < n$; điều này tương ứng với phép nhân trước bởi $\pi$ như đã giải thích trước đó. Ta hãy định nghĩa
$$\begin{align}
\tau(k, j) &= \sigma(k, j)\sigma(k, j - 1)^-, \qquad \text{với } 1 \le j \le k; \tag{15} \\
\omega(k) &= \sigma(1, 1)\dots\sigma(k, k). \tag{16}
\end{align}$$
Khi đó các bước G3 và G4 duy trì tính chất là
$$a_0 a_1 \dots a_{n-1} \text{ là hoán vị } \sigma(1, c_1)\sigma(2, c_2)\dots\sigma(n - 1, c_{n-1}), \tag{17}$$
và Bổ đề S chứng minh rằng mọi hoán vị đều được thăm đúng một lần.

![Hình 39. Thuật toán G ngầm duyệt cây này khi n = 4.](../../assets/vol4a/fig_7_2_1_2_39_tree.png)

**Hình 39.** Thuật toán G ngầm duyệt cây này khi $n = 4$.

Cây trong Hình 39 minh họa Thuật toán G trong trường hợp $n = 4$. Theo (17), mỗi hoán vị $a_0 a_1 a_2 a_3$ của $\{0, 1, 2, 3\}$ tương ứng với một xâu điều khiển ba chữ số $c_3 c_2 c_1$, với $0 \le c_3 \le 3$, $0 \le c_2 \le 2$, và $0 \le c_1 \le 1$. Một số nút của cây được gán nhãn bởi một chữ số đơn lẻ $c_3$; những nút này tương ứng với các hoán vị $\sigma(3, c_3)$ của bảng Sims đang được sử dụng. Các nút khác, được gán nhãn bằng hai chữ số $c_3 c_2$, tương ứng với các hoán vị $\sigma(2, c_2)\sigma(3, c_3)$. Một đường kẻ đậm nối nút $c_3$ với nút $c_3 0$ và nối nút $c_3 c_2$ với nút $c_3 c_2 0$, bởi vì $\sigma(2, 0)$ và $\sigma(1, 0)$ là hoán vị đồng nhất và các nút này về bản chất là tương đương nhau. Việc cộng $1$ vào số cơ số hỗn hợp $c_3 c_2 c_1$ ở bước G3 tương ứng với việc di chuyển từ một nút của Hình 39 tới nút kế tiếp của nó theo thứ tự trước (preorder), và phép biến đổi ở bước G4 làm thay đổi các hoán vị một cách tương ứng. Chẳng hạn, khi $c_3 c_2 c_1$ đổi từ $121$ sang $200$, bước G4 nhân trước hoán vị hiện hành với
$$\tau(3, 2)\omega(2)^- = \tau(3, 2)\sigma(2, 2)^-\sigma(1, 1)^-;$$

<!-- [Vol. 4A | Book Page 330 | PDF Page 347] -->
<a id="page-330"></a>

nhân trước với $\sigma(1, 1)^-$ đưa ta từ nút $121$ lên nút $12$, nhân trước với $\sigma(2, 2)^-$ đưa ta từ nút $12$ lên nút $1$, và nhân trước với $\tau(3, 2) = \sigma(3, 2)\sigma(3, 1)^-$ đưa ta từ nút $1$ sang nút $2 \equiv 200$, chính là nút kế tiếp theo thứ tự trước của nút $121$. Nói theo một cách khác, phép nhân trước với $\tau(3, 2)\omega(2)^-$ chính xác là những gì cần thiết để biến $\sigma(1, 1)\sigma(2, 2)\sigma(3, 1)$ thành $\sigma(1, 0)\sigma(2, 0)\sigma(3, 2)$, bảo toàn (17).

Thuật toán G xác định một số lượng khổng lồ các bộ sinh hoán vị (xem bài tập 37), nên chẳng có gì đáng ngạc nhiên khi nhiều trường hợp đặc biệt của nó đã xuất hiện trong các tài liệu khoa học. Tất nhiên một số biến thể của nó hiệu quả hơn nhiều so với những biến thể khác, và ta muốn tìm những ví dụ mà tại đó các phép toán đặc biệt phù hợp với máy tính mà ta đang sử dụng.

Chẳng hạn, ta có thể thu được các hoán vị theo thứ tự đối từ điển đảo ngược như một trường hợp đặc biệt của Thuật toán G (xem (11)), bằng cách đặt $\sigma(k, j)$ là chu trình độ dài $(j + 1)$
$$\sigma(k, j) = (k{-}j\;\;k{-}j{+}1\;\;\dots\;\;k). \tag{18}$$
Lý do là vì $\sigma(k, j)$ phải là hoán vị tương ứng với $c_n \dots c_1$ theo thứ tự đối từ điển đảo ngược khi $c_k = j$ và $c_i = 0$ với $i \ne k$, và hoán vị $a_0 a_1 \dots a_{n-1}$ này chính là $0 1 \dots (k - j - 1)(k - j + 1)\dots(k)(k - j)(k + 1)\dots(n - 1)$. Ví dụ, khi $n = 8$ và $c_n \dots c_1 = 00030000$, hoán vị đối từ điển đảo ngược tương ứng là $01345267$, viết dưới dạng chu trình là $(2\;3\;4\;5)$. Khi $\sigma(k, j)$ được cho bởi (18), các Công thức (15) và (16) dẫn đến các công thức
$$\begin{align}
\tau(k, j) &= (k{-}j\;\;k); \tag{19} \\
\omega(k) &= (0\;1)(0\;1\;2)\dots(0\;1\;\dots\;k) = (0\;k)(1\;k{-}1)(2\;k{-}2)\dots = \phi(k); \tag{20}
\end{align}$$
ở đây $\phi(k)$ là "phép lật $(k + 1)$ phần tử" biến $a_0 \dots a_k$ thành $a_k \dots a_0$. Trong trường hợp này $\omega(k)$ hóa ra trùng với $\omega(k)^-$, bởi vì $\phi(k)^2 = ()$.

Các phương trình (19) và (20) ngầm hiện diện ở phía sau hậu trường trong Thuật toán L và trong bản tương đương đối từ điển đảo ngược của nó (bài tập 2), nơi bước L3 về thực chất tác động một phép chuyển vị (transposition) còn bước L4 thực hiện một phép lật (flip). Bước G4 thực ra thực hiện phép lật trước; nhưng đồng nhất thức
$$(k{-}j\;\;k)\phi(k - 1) = \phi(k - 1)(j{-}1\;\;k) \tag{21}$$
chỉ ra rằng một phép lật theo sau bởi một phép chuyển vị cũng giống hệt như một phép chuyển vị (khác) theo sau bởi phép lật đó.

Thực chất, phương trình (21) là một trường hợp đặc biệt của đồng nhất thức quan trọng
$$\pi^-(j_1\;j_2\;\dots\;j_t)\pi = (j_1\pi\;j_2\pi\;\dots\;j_t\pi), \tag{22}$$
có hiệu lực cho *bất kỳ* hoán vị $\pi$ nào và bất kỳ chu trình độ dài $t$ là $(j_1\;j_2\;\dots\;j_t)$ nào. Ở vế trái của (22) ta có, chẳng hạn, $j_1\pi \mapsto j_1 \mapsto j_2 \mapsto j_2\pi$, hoàn toàn khớp với chu trình ở vế phải. Do đó nếu $\alpha$ và $\pi$ là các hoán vị bất kỳ nào đi nữa, thì hoán vị $\pi^-\alpha\pi$ (được gọi là *liên hợp* (conjugate) của $\alpha$ bởi $\pi$) có cấu trúc chu trình giống hệt như $\alpha$; ta chỉ đơn giản thay mỗi phần tử $j$ trong mỗi chu trình bằng $j\pi$.

Một trường hợp đặc biệt đáng chú ý khác của Thuật toán G đã được giới thiệu bởi R. J. Ord-Smith [*CACM* **10** (1967), 452; **12** (1969), 638; xem thêm *Comp. J.* **14** (1971),

<!-- [Vol. 4A | Book Page 331 | PDF Page 348] -->
<a id="page-331"></a>

136–139], thuật toán của ông thu được bằng cách đặt
$$\sigma(k, j) = (k\;\;\dots\;\;1\;\;0)^j. \tag{23}$$
Lúc này từ (15) rõ ràng ta có
$$\tau(k, j) = (k\;\;\dots\;\;1\;\;0); \tag{24}$$
và một lần nữa ta lại có
$$\omega(k) = (0\;k)(1\;k{-}1)(2\;k{-}2)\dots = \phi(k), \tag{25}$$
bởi vì $\sigma(k, k) = (0\;1\;\dots\;k)$ vẫn giống như trước. Điều tốt đẹp ở phương pháp này là hoán vị cần thiết trong bước G4, tức là $\tau(k, c_k)\omega(k - 1)^-$, không phụ thuộc vào $c_k$:
$$\tau(k, j)\omega(k - 1)^- = (k\;\;\dots\;\;1\;\;0)\phi(k - 1)^- = \phi(k). \tag{26}$$
Như vậy, thuật toán của Ord-Smith là trường hợp đặc biệt của Thuật toán G trong đó bước G4 chỉ đơn giản đổi chỗ $a_0 \leftrightarrow a_k$, $a_1 \leftrightarrow a_{k-1}$, $\dots$; thao tác này thường diễn ra nhanh chóng, bởi vì $k$ nhỏ, và nó tiết kiệm được một phần công việc của Thuật toán L. (Xem bài tập 38 và tài liệu tham khảo về G. S. Klugel ở Mục 7.2.1.7.)

Ta có thể làm tốt hơn thế nữa bằng cách sắp đặt mọi thứ sao cho bước G4 mỗi lần chỉ cần thực hiện một phép chuyển vị đơn lẻ duy nhất, phần nào giống như trong Thuật toán P nhưng không nhất thiết trên các phần tử kề nhau. Có nhiều sơ đồ như vậy khả dĩ. Tốt nhất có lẽ là đặt
$$\tau(k, j)\omega(k - 1)^- = \begin{cases}
(k\;\;0), & \text{nếu } k \text{ chẵn,} \\
(k\;\;j{-}1), & \text{nếu } k \text{ lẻ,}
\end{cases}\tag{27}$$
như đề xuất của B. R. Heap [*Comp. J.* **6** (1963), 293–294]. Lưu ý rằng phương pháp của Heap luôn chuyển vị $a_k \leftrightarrow a_0$ ngoại trừ khi $k = 3, 5, \dots$; và giá trị của $k$, trong $5$ trên mỗi $6$ bước, hoặc là $1$ hoặc là $2$. Bài tập 40 chứng minh rằng phương pháp của Heap quả thực sinh ra tất cả các hoán vị.

#### Bỏ qua các khối không mong muốn

Một ưu điểm đáng chú ý của Thuật toán G là nó chạy qua tất cả các hoán vị của $a_0 \dots a_{k-1}$ trước khi chạm tới $a_k$; sau đó nó thực hiện thêm $k!$ chu kỳ nữa trước khi lại thay đổi $a_k$, và cứ tiếp tục như vậy. Do đó nếu tại bất kỳ thời điểm nào ta đi tới một cách thiết lập của các phần tử cuối cùng $a_k \dots a_{n-1}$ không có ý nghĩa đối với bài toán mà ta đang giải quyết, ta có thể nhảy nhanh qua tất cả các hoán vị kết thúc bằng hậu tố không mong muốn đó. Chính xác hơn, ta có thể thay thế bước G2 bằng các bước con sau đây:

- **G2.0.** [Chấp nhận được không?] Nếu $a_k \dots a_{n-1}$ không phải là một hậu tố chấp nhận được, chuyển sang bước G2.1. Ngược lại đặt $k \leftarrow k - 1$. Sau đó nếu $k > 0$, lặp lại bước này; nếu $k = 0$, tiến tới bước G2.2.
- **G2.1.** [Nhảy qua hậu tố này.] Chừng nào $c_k = k$, tác động $\sigma(k, k)^-$ lên $a_0 \dots a_{n-1}$ và đặt $c_k \leftarrow 0$, $k \leftarrow k + 1$. Kết thúc nếu $k = n$; ngược lại đặt $c_k \leftarrow c_k + 1$, tác động $\tau(k, c_k)$ lên $a_0 \dots a_{n-1}$, và quay lại bước G2.0.
- **G2.2.** [Thăm.] Thăm hoán vị $a_0 \dots a_{n-1}$. $\blacksquare$

Bước G1 cũng cần đặt $k \leftarrow n - 1$. Lưu ý rằng các bước mới rất cẩn thận bảo toàn điều kiện (17). Thuật toán đã trở nên phức tạp hơn, bởi vì

<!-- [Vol. 4A | Book Page 332 | PDF Page 349] -->
<a id="page-332"></a>

ta cần biết các hoán vị $\tau(k, j)$ và $\sigma(k, k)$ bên cạnh các hoán vị $\tau(k, j)\omega(k - 1)^-$ xuất hiện trong G4. Nhưng những sự phức tạp tăng thêm đó thường rất bõ công sức bỏ ra, bởi vì chương trình thu được có thể chạy nhanh hơn đáng kể.

![Hình 40. Các nhánh không mong muốn có thể được cắt tỉa khỏi cây của Hình 39, nếu Thuật toán G được mở rộng thích hợp.](../../assets/vol4a/fig_7_2_1_2_40_pruned_tree.png)

**Hình 40.** Các nhánh không mong muốn có thể được cắt tỉa khỏi cây của Hình 39, nếu Thuật toán G được mở rộng thích hợp.

Ví dụ, Hình 40 cho thấy điều gì xảy ra với cây của Hình 39 khi các hậu tố của $a_0 a_1 a_2 a_3$ tương ứng với các nút $00$, $11$, $121$, và $2$ là không chấp nhận được. (Mỗi hậu tố $a_k \dots a_{n-1}$ của hoán vị $a_0 \dots a_{n-1}$ tương ứng với một *tiền tố* $c_n \dots c_k$ của xâu điều khiển $c_n \dots c_1$, bởi vì các hoán vị $\sigma(1, c_1)\dots\sigma(k - 1, c_{k-1})$ không làm ảnh hưởng đến $a_k \dots a_{n-1}$.) Bước G2.1 nhân trước với $\tau(k, j)$ để di chuyển từ nút $c_{n-1}\dots c_{k+1}(j - 1)$ sang nút anh em bên phải $c_{n-1}\dots c_{k+1}j$ của nó, và nhân trước với $\sigma(k, k)^-$ để di chuyển ngược lên từ nút $c_{n-1}\dots c_{k+1}k$ tới nút cha $c_{n-1}\dots c_{k+1}$ của nó. Như vậy, để đi từ tiền tố bị loại bỏ $121$ tới nút kế tiếp theo thứ tự trước của nó, thuật toán nhân trước với $\sigma(1, 1)^-$, $\sigma(2, 2)^-$, và $\tau(3, 2)$, qua đó di chuyển từ nút $121$ lên $12$ lên $1$ rồi sang $2$. (Đây là một trường hợp hơi ngoại lệ một chút, bởi vì một tiền tố có $k = 1$ chỉ bị loại bỏ nếu ta không muốn thăm hoán vị duy nhất $a_0 a_1 \dots a_{n-1}$ có hậu tố $a_1 \dots a_{n-1}$.) Sau khi nút $2$ bị loại bỏ, $\tau(3, 3)$ đưa ta tới nút $3$, v.v.

Nhân tiện, hãy lưu ý rằng việc bỏ qua một hậu tố $a_k \dots a_{n-1}$ trong bản mở rộng này của Thuật toán G về bản chất giống hệt như việc bỏ qua một tiền tố $a_1 \dots a_j$ trong ký hiệu ban đầu của chúng ta, nếu ta quay trở lại với ý tưởng sinh các hoán vị $a_1 \dots a_n$ của $\{1, \dots, n\}$ và thực hiện phần lớn công việc ở đầu bên phải. Ký hiệu ban đầu của ta tương ứng với việc chọn $a_1$ trước, rồi đến $a_2$, $\dots$, rồi đến $a_n$; ký hiệu trong Thuật toán G về thực chất chọn $a_{n-1}$ trước, rồi đến $a_{n-2}$, $\dots$, rồi đến $a_0$. Các quy ước của Thuật toán G có vẻ như bị ngược, nhưng chúng làm cho các công thức thao tác trên bảng Sims trở nên đơn giản hơn rất nhiều. Một lập trình viên giỏi sẽ sớm học được cách chuyển đổi không chút khó khăn từ góc nhìn này sang góc nhìn kia.

Ta có thể áp dụng những ý tưởng này vào toán đố chữ-số, bởi vì rõ ràng là, chẳng hạn, hầu hết các cách chọn giá trị cho các chữ cái $\mathtt{D}$, $\mathtt{E}$, và $\mathtt{Y}$ sẽ làm cho $\mathtt{SEND}$ cộng $\mathtt{MORE}$ không thể nào bằng $\mathtt{MONEY}$ được: Ta cần phải có $(\mathtt{D} + \mathtt{E} - \mathtt{Y}) \bmod 10 = 0$ trong bài toán đó. Do vậy nhiều hoán vị có thể được loại ngay khỏi vòng xem xét.

Tổng quát, nếu $r_k$ là lũy thừa lớn nhất của $10$ là ước của giá trị chữ ký $s_k$, ta có thể sắp xếp các chữ cái và gán các mã $\{0, 1, \dots, 9\}$ sao cho $r_0 \ge r_1 \ge \cdots \ge r_9$. Ví dụ, để giải bài toán trio sonata (7), ta có thể dùng $(0, 1, \dots, 9)$ lần lượt cho $(\mathtt{X, S, V, A, R, I, L, T, O, N})$, thu được các chữ ký
$$\begin{alignedat}{5}
s_0 &= 0, \quad & s_1 &= -100000, \quad & s_2 &= 210000, \quad & s_3 &= -100, \quad & s_4 &= -100, \\
s_5 &= 21010, \quad & s_6 &= 210, \quad & s_7 &= -1010, \quad & s_8 &= -7901, \quad & s_9 &= -998;
\end{alignedat}$$

<!-- [Vol. 4A | Book Page 333 | PDF Page 350] -->
<a id="page-333"></a>

do đó $(r_0, \dots, r_9) = (\infty, 5, 4, 2, 2, 1, 1, 1, 0, 0)$. Bây giờ nếu ta đi tới bước G2.0 ứng với một giá trị $k$ mà $r_{k-1} \ne r_k$, ta có thể kết luận rằng hậu tố $a_k \dots a_9$ là không chấp nhận được trừ phi $a_k s_k + \cdots + a_9 s_9$ là một bội số của $10^{r_{k-1}}$. Ngoài ra, (10) cho ta biết rằng $a_k \dots a_9$ là không chấp nhận được nếu $a_k = 0$ và $k \in F$; tập chữ cái đầu $F$ lúc này là $\{1, 2, 7\}$.

Cách tiếp cận trước đây của chúng ta đối với toán đố chữ-số bằng các bước A1–A3 ở trên đã dùng sức mạnh vét cạn (brute force) để chạy qua toàn bộ $10!$ khả năng. Nó hoạt động khá nhanh trong hoàn cảnh đó, bởi vì phương pháp chuyển vị kề nhau cho phép nó xoay xở chỉ với $6$ lần tham chiếu bộ nhớ trên mỗi hoán vị; nhưng dù sao đi nữa, $10!$ vẫn là $3{,}628{,}800$, nên toàn bộ quá trình tiêu tốn gần $22$ megamem, bất kể bài toán đố chữ-số đang giải là gì. Ngược lại, Thuật toán G mở rộng cùng với phương pháp của Heap và các ngưỡng cắt vừa mô tả sẽ tìm ra cả bốn nghiệm của (7) với chưa đầy $128$ *kilo*mem! Như vậy kỹ thuật nhảy qua hậu tố chạy nhanh hơn gấp $170$ lần so với phương pháp trước đó vốn chỉ đơn thuần càn quét một cách mù quáng.

Phần lớn trong số $128$ kilomem ở cách tiếp cận mới được tiêu tốn vào việc tác động $\tau(k, c_k)$ trong bước G2.1. Các lần tham chiếu bộ nhớ khác chủ yếu đến từ những lần tác động $\sigma(k, k)^-$ trong bước đó, nhưng $\tau$ cần tới $7812$ lần trong khi $\sigma^-$ chỉ cần $2162$ lần. Lý do rất dễ hiểu khi nhìn vào Hình 40, bởi vì "nước đi tắt" $\tau(k, c_k)\omega(k - 1)^-$ ở bước G4 hầu như chẳng bao giờ được áp dụng; trong trường hợp này nó chỉ được dùng đúng bốn lần, mỗi lần cho một nghiệm. Như vậy, việc duyệt cây theo thứ tự trước được thực hiện gần như hoàn toàn bởi các bước $\tau$ di chuyển sang phải và các bước $\sigma^-$ di chuyển lên trên. Các bước $\tau$ chiếm ưu thế trong một bài toán như thế này, nơi có rất ít hoán vị hoàn chỉnh thực sự được thăm, bởi vì đứng trước mỗi bước $\sigma(k, k)^-$ là $k$ bước $\tau(k, 1)$, $\tau(k, 2)$, $\dots$, $\tau(k, k)$.

Phân tích này tiết lộ rằng phương pháp của Heap — vốn dày công tối ưu hóa các hoán vị $\tau(k, j)\omega(k - 1)^-$ sao cho mỗi phép chuyển ở bước G4 là một phép chuyển vị đơn giản — lại *không* đặc biệt tốt cho Thuật toán G mở rộng trừ phi có tương đối ít hậu tố bị loại bỏ ở bước G2.0. Thứ tự đối từ điển đảo ngược đơn giản hơn, mà đối với nó bản thân $\tau(k, j)$ luôn là một phép chuyển vị đơn giản, giờ đây trở nên hấp dẫn hơn nhiều (xem (19)). Quả thực, Thuật toán G với thứ tự đối từ điển đảo ngược giải bài toán đố chữ-số (7) chỉ với $97$ kilomem.

Các kết quả tương tự cũng xảy ra đối với những bài toán đố chữ-số khác. Chẳng hạn, nếu ta áp dụng Thuật toán G mở rộng cho các bài toán đố chữ-số trong bài tập 24, từ phần (a) đến phần (h), các phép tính đòi hỏi lần lượt
$$\begin{aligned}
&(551,\; 110,\; 14,\; 8,\; 350,\; 84,\; 153,\; 1598) \text{ kilomem với phương pháp của Heap;} \\
&(429,\; \phantom{0}84,\; 10,\; 5,\; 256,\; 63,\; 117,\; 1189) \text{ kilomem với đối từ điển đảo ngược.}
\end{aligned}\tag{28}$$
Hệ số tăng tốc cho thứ tự đối từ điển đảo ngược trong các ví dụ này, khi so với vét cạn bằng Thuật toán T, dao động từ $18$ trong trường hợp (h) lên đến $4200$ trong trường hợp (d), và trung bình vào khoảng $80$; phương pháp của Heap cho mức tăng tốc trung bình khoảng $60$.

Tuy nhiên, từ Thuật toán L ta biết rằng thứ tự từ điển dễ dàng được xử lý *mà không cần* sự phức tạp của bảng điều khiển $c_n \dots c_1$ được dùng bởi Thuật toán G. Và việc xem xét kỹ hơn Thuật toán L cho thấy ta có thể cải thiện hành vi của nó khi các hoán vị thường xuyên bị nhảy qua, bằng cách sử dụng một danh sách liên kết thay vì một mảng tuần tự. Thuật toán cải tiến này rất thích hợp cho hàng loạt các thuật toán muốn sinh những lớp hoán vị có ràng buộc:

<!-- [Vol. 4A | Book Page 334 | PDF Page 351] -->
<a id="page-334"></a>

**Thuật toán X** (*Các hoán vị theo thứ tự từ điển với tiền tố bị ràng buộc*). Thuật toán này sinh tất cả các hoán vị $a_1 a_2 \dots a_n$ của $\{1, 2, \dots, n\}$ vượt qua được một dãy các phép kiểm tra cho trước
$$t_1(a_1),\quad t_2(a_1, a_2),\quad \dots,\quad t_n(a_1, a_2, \dots, a_n),$$
thăm chúng theo thứ tự từ điển. Nó sử dụng một bảng phụ gồm các liên kết $l_0, l_1, \dots, l_n$ để duy trì một danh sách vòng gồm các phần tử chưa sử dụng, sao cho nếu các phần tử hiện đang khả dụng là
$$\{1, \dots, n\} \setminus \{a_1, \dots, a_k\} = \{b_1, \dots, b_{n-k}\}, \qquad \text{trong đó } b_1 < \cdots < b_{n-k}, \tag{29}$$
thì ta có
$$l_0 = b_1,\quad l_{b_j} = b_{j+1} \;\;\text{với } 1 \le j < n - k,\quad \text{và}\quad l_{b_{n-k}} = 0. \tag{30}$$
Nó cũng sử dụng một bảng phụ $u_1 \dots u_n$ để hoàn tác (undo) các thao tác đã được thực hiện trên mảng $l$.

- **X1.** [Khởi tạo.] Đặt $l_k \leftarrow k + 1$ với $0 \le k < n$, và $l_n \leftarrow 0$. Sau đó đặt $k \leftarrow 1$.
- **X2.** [Đi vào mức $k$.] Đặt $p \leftarrow 0$, $q \leftarrow l_0$.
- **X3.** [Kiểm tra $a_1 \dots a_k$.] Đặt $a_k \leftarrow q$. Nếu $t_k(a_1, \dots, a_k)$ sai, chuyển sang bước X5. Ngược lại, nếu $k = n$, thăm $a_1 \dots a_n$ và chuyển sang bước X6.
- **X4.** [Tăng $k$.] Đặt $u_k \leftarrow p$, $l_p \leftarrow l_q$, $k \leftarrow k + 1$, và quay lại bước X2.
- **X5.** [Tăng $a_k$.] Đặt $p \leftarrow q$, $q \leftarrow l_p$. Nếu $q \ne 0$ quay lại bước X3.
- **X6.** [Giảm $k$.] Đặt $k \leftarrow k - 1$, và kết thúc nếu $k = 0$. Ngược lại đặt $p \leftarrow u_k$, $q \leftarrow a_k$, $l_p \leftarrow q$, và chuyển sang bước X5. $\blacksquare$

Ý tưởng cơ bản của thuật toán thanh lịch này là của M. C. Er [*Comp. J.* **30** (1987), 282]. Ta có thể áp dụng nó vào toán đố chữ-số bằng cách thay đổi ký hiệu một chút, thu lấy các hoán vị $a_0 \dots a_9$ của $\{0, \dots, 9\}$ và cho $l_{10}$ đóng vai trò trước đây của $l_0$. Thuật toán thu được chỉ cần $49$ kilomem để giải bài toán trio-sonata (7), và nó giải các bài toán đố chữ-số của bài tập 24(a)–(h) trong
$$(248,\; 38,\; 4,\; 3,\; 122,\; 30,\; 55,\; 553) \text{ kilomem}, \tag{31}$$
một cách tương ứng. Như vậy nó chạy nhanh hơn khoảng $165$ lần so với cách tiếp cận vét cạn.

Một cách khác để áp dụng Thuật toán X vào toán đố chữ-số thường còn nhanh hơn thế nữa (xem bài tập 49).

![Hình 41. Cây được ngầm duyệt bởi Thuật toán X khi n = 4, nếu tất cả các hoán vị đều được thăm ngoại trừ những hoán vị bắt đầu bằng 132, 14, 2, 314, hoặc 4312.](../../assets/vol4a/fig_7_2_1_2_41_tree_alg_x.png)

**Hình 41.** Cây được ngầm duyệt bởi Thuật toán X khi $n = 4$, nếu tất cả các hoán vị đều được thăm ngoại trừ những hoán vị bắt đầu bằng $132$, $14$, $2$, $314$, hoặc $4312$.

<!-- [Vol. 4A | Book Page 335 | PDF Page 352] -->
<a id="page-335"></a>

#### \*Các phương pháp đối ngẫu

Nếu $S_1, \dots, S_{n-1}$ là một bảng Sims cho một nhóm hoán vị $G$, ở Bổ đề S ta đã biết rằng mọi phần tử của $G$ đều có thể được biểu diễn duy nhất dưới dạng một tích $\sigma_1 \dots \sigma_{n-1}$, trong đó $\sigma_k \in S_k$; xem (13). Bài tập 50 chỉ ra rằng mọi phần tử $\alpha$ cũng có thể được biểu diễn duy nhất dưới dạng đối ngẫu
$$\alpha = \sigma_{n-1}^- \dots \sigma_2^- \sigma_1^-, \qquad \text{trong đó } \sigma_k \in S_k \text{ với } 1 \le k < n, \tag{32}$$
và sự kiện này dẫn đến một họ lớn khác gồm các bộ sinh hoán vị. Cụ thể, khi $G$ là nhóm gồm tất cả $n!$ hoán vị, mọi hoán vị đều có thể được viết thành
$$\sigma(n - 1, c_{n-1})^- \dots \sigma(2, c_2)^- \sigma(1, c_1)^-, \tag{33}$$
trong đó $0 \le c_k \le k$ với $1 \le k < n$ và các hoán vị $\sigma(k, j)$ giống như trong Thuật toán G. Tuy nhiên, bây giờ ta muốn cho $c_{n-1}$ biến thiên nhanh nhất và $c_1$ biến thiên chậm nhất, nên ta đi đến một thuật toán thuộc một loại khác:

**Thuật toán H** (*Bộ sinh hoán vị đối ngẫu*). Cho một bảng Sims như trong Thuật toán G, thuật toán này sinh tất cả các hoán vị $a_0 \dots a_{n-1}$ của $\{0, \dots, n - 1\}$, sử dụng một bảng phụ $c_0 \dots c_{n-1}$.

- **H1.** [Khởi tạo.] Đặt $a_j \leftarrow j$ và $c_j \leftarrow 0$ với $0 \le j < n$.
- **H2.** [Thăm.] (Tại điểm này số cơ số hỗn hợp $\left[\begin{smallmatrix} c_1, & c_2, & \dots, & c_{n-1} \\ 2, & 3, & \dots, & n \end{smallmatrix}\right]$ là số lượng hoán vị đã được thăm cho đến lúc này.) Thăm hoán vị $a_0 a_1 \dots a_{n-1}$.
- **H3.** [Cộng $1$ vào $c_0 c_1 \dots c_{n-1}$.] Đặt $k \leftarrow n - 1$. Nếu $c_k = k$, đặt $c_k \leftarrow 0$, $k \leftarrow k - 1$, và lặp lại cho đến khi $k = 0$ hoặc $c_k < k$. Kết thúc thuật toán nếu $k = 0$; ngược lại đặt $c_k \leftarrow c_k + 1$.
- **H4.** [Hoán vị.] Tác động hoán vị $\tau(k, c_k)\omega(k + 1)^-$ lên $a_0 a_1 \dots a_{n-1}$, như giải thích dưới đây, và quay lại bước H2. $\blacksquare$

Mặc dù thuật toán này trông gần như giống hệt Thuật toán G, các hoán vị $\tau$ và $\omega$ mà nó cần ở bước H4 lại khá khác biệt so với những hoán vị cần thiết ở bước G4. Các quy tắc mới, thay thế cho (15) và (16), là
$$\begin{align}
\tau(k, j) &= \sigma(k, j)^- \sigma(k, j - 1), \qquad \text{với } 1 \le j \le k; \tag{34} \\
\omega(k) &= \sigma(n - 1, n - 1)^- \sigma(n - 2, n - 2)^- \dots \sigma(k, k)^-. \tag{35}
\end{align}$$

Số lượng khả năng cũng mênh mông không kém gì đối với Thuật toán G, nên ta sẽ chỉ giới hạn sự chú ý vào một vài trường hợp có giá trị đặc biệt. Một trường hợp tự nhiên đáng thử tất nhiên là bảng Sims làm cho Thuật toán G tạo ra thứ tự đối từ điển đảo ngược, cụ thể là
$$\sigma(k, j) = (k{-}j\;\;k{-}j{+}1\;\;\dots\;\;k) \tag{36}$$
như trong (18). Bộ sinh hoán vị thu được hóa ra lại gần như trùng với phương pháp đổi chỗ giản đơn; vì vậy ta có thể nói rằng hai Thuật toán L và P về bản chất là đối ngẫu với nhau. (Xem bài tập 52.)

Một ý tưởng tự nhiên khác là xây dựng một bảng Sims mà đối với nó bước H4 luôn thực hiện một phép chuyển vị đơn lẻ giữa hai phần tử, tương tự như phép dựng của (27) đạt hiệu quả tối đa ở bước G4. Nhưng nhiệm vụ như vậy giờ đây hóa ra lại là bất khả thi: Ta không thể đạt được nó ngay cả khi $n = 4$. Bởi lẽ nếu

<!-- [Vol. 4A | Book Page 336 | PDF Page 353] -->
<a id="page-336"></a>

ta bắt đầu với hoán vị đồng nhất $a_0 a_1 a_2 a_3 = 0123$, các phép chuyển đưa ta từ bảng điều khiển $c_0 c_1 c_2 c_3 = 0000$ sang $0001$ sang $0002$ sang $0003$ buộc phải di chuyển phần tử $3$; vì vậy, nếu chúng là các phép chuyển vị, chúng phải là $(3\;a)$, $(a\;b)$, và $(b\;c)$ ứng với một hoán vị $abc$ nào đó của $\{0, 1, 2\}$. Hoán vị tương ứng với $c_0 c_1 c_2 c_3 = 0003$ lúc này là $\sigma(3, 3)^- = (b\;c)(a\;b)(3\;a) = (3\;a\;b\;c)$; và hoán vị tiếp theo, tương ứng với $c_0 c_1 c_2 c_3 = 0010$, sẽ là $\sigma(2, 1)^-$, vốn phải giữ cố định phần tử $3$. Phép chuyển vị thích hợp duy nhất là $(3\;c)$, do đó $\sigma(2, 1)^-$ phải bằng $(3\;c)(3\;a\;b\;c) = (a\;b\;c)$. Tương tự ta tìm thấy rằng $\sigma(2, 2)^-$ phải bằng $(a\;c\;b)$, và hoán vị tương ứng với $c_0 c_1 c_2 c_3 = 0023$ sẽ là $(3\;a\;b\;c)(a\;c\;b) = (3\;c)$. Bước H4 lúc này có nhiệm vụ chuyển đổi nó thành hoán vị $\sigma(1, 1)^-$, tương ứng với bảng điều khiển $0100$ đi sau $0023$. Nhưng phép chuyển vị duy nhất có thể chuyển đổi $(3\;c)$ thành một hoán vị giữ cố định $2$ và $3$ là $(3\;c)$; mà hoán vị thu được lại giữ cố định luôn cả $1$, nên nó không thể là $\sigma(1, 1)^-$.

Phép chứng minh trong đoạn văn trên chỉ ra rằng ta không thể dùng Thuật toán H để sinh tất cả các hoán vị với số lượng phép chuyển vị tối thiểu. Nhưng nó cũng gợi ý một sơ đồ sinh đơn giản tiến rất sát tới mức tối thiểu đó, và thuật toán thu được khá hấp dẫn bởi vì nó chỉ cần làm thêm việc đúng một lần sau mỗi $n(n - 1)$ bước. (Xem bài tập 53.)

Cuối cùng, hãy xét đối ngẫu của phương pháp Ord-Smith, khi
$$\sigma(k, j) = (k\;\;\dots\;\;1\;\;0)^j \tag{37}$$
như trong (23). Một lần nữa giá trị của $\tau(k, j)$ độc lập với $j$,
$$\tau(k, j) = (0\;\;1\;\;\dots\;\;k), \tag{38}$$
và sự kiện này đặc biệt có lợi trong Thuật toán H bởi vì nó cho phép ta loại bỏ hoàn toàn bảng điều khiển $c_0 c_1 \dots c_{n-1}$. Lý do là vì $c_{n-1} = 0$ ở bước H3 khi và chỉ khi $a_{n-1} = n - 1$, do (32); và quả thực, khi $c_j = 0$ với $k < j < n$ ở bước H3 thì ta có $c_k = 0$ khi và chỉ khi $a_k = k$. Do đó ta có thể phát biểu lại biến thể này của Thuật toán H như sau.

**Thuật toán C** (*Sinh hoán vị bằng phép dịch vòng*). Thuật toán này thăm tất cả các hoán vị $a_1 \dots a_n$ của các phần tử phân biệt $\{x_1, \dots, x_n\}$.

- **C1.** [Khởi tạo.] Đặt $a_j \leftarrow x_j$ với $1 \le j \le n$.
- **C2.** [Thăm.] Thăm hoán vị $a_1 \dots a_n$, và đặt $k \leftarrow n$.
- **C3.** [Dịch.] Thay thế $a_1 a_2 \dots a_k$ bằng phép dịch vòng $a_2 \dots a_k a_1$, và quay lại bước C2 nếu $a_k \ne x_k$.
- **C4.** [Giảm $k$.] Đặt $k \leftarrow k - 1$, và quay lại bước C3 nếu $k > 1$. $\blacksquare$

Ví dụ, các hoán vị liên tiếp của $\{1, 2, 3, 4\}$ được sinh ra khi $n = 4$ là
$$\begin{aligned}
&1234,\; 2341,\; 3412,\; 4123,\; (1234), \\
&2314,\; 3142,\; 1423,\; 4231,\; (2314), \\
&3124,\; 1243,\; 2431,\; 4312,\; (3124),\; (1234), \\
&2134,\; 1342,\; 3421,\; 4213,\; (2134), \\
&1324,\; 3241,\; 2413,\; 4132,\; (1324), \\
&3214,\; 2143,\; 1432,\; 4321,\; (3214),\; (2134),\; (1234),
\end{aligned}$$

<!-- [Vol. 4A | Book Page 337 | PDF Page 354] -->
<a id="page-337"></a>

với các hoán vị trung gian không được thăm nằm trong ngoặc đơn. Thuật toán này rất có thể là bộ sinh hoán vị đơn giản nhất trong tất cả, xét về độ dài chương trình ngắn nhất. Nó là của G. G. Langdon, Jr. [*CACM* **10** (1967), 298–299; **11** (1968), 392]; những phương pháp tương tự đã được công bố trước đó bởi C. Tompkins [*Proc. Symp. Applied Math.* **6** (1956), 202–205] và, một cách tường minh hơn, bởi R. Seitz [*Unternehmensforschung* **6** (1962), 2–15]. Thủ tục này đặc biệt phù hợp với những ứng dụng mà trong đó việc dịch vòng diễn ra hiệu quả, chẳng hạn khi các hoán vị liên tiếp được lưu giữ trong một thanh ghi máy thay vì trong một mảng.

Nhược điểm chính của các phương pháp đối ngẫu là chúng thường không thích nghi tốt với những tình huống cần phải nhảy qua các khối lớn gồm nhiều hoán vị, bởi vì tập hợp tất cả các hoán vị có một giá trị cho trước của các mục điều khiển đầu tiên $c_0 c_1 \dots c_{k-1}$ thường không mang ý nghĩa quan trọng. Tuy nhiên, trường hợp đặc biệt (36) đôi khi là một ngoại lệ, bởi vì $n!/k!$ hoán vị có $c_0 c_1 \dots c_{k-1} = 00\dots 0$ trong trường hợp đó chính xác là những hoán vị $a_0 a_1 \dots a_{n-1}$ mà trong đó $0$ đứng trước $1$, $1$ đứng trước $2$, $\dots$, và $k - 2$ đứng trước $k - 1$.

#### \*Phương pháp hoán đổi của Ehrlich

Gideon Ehrlich đã khám phá ra một hướng tiếp cận hoàn toàn khác đối với việc sinh hoán vị, dựa trên một cách thức khác nữa để sử dụng bảng điều khiển $c_1 \dots c_{n-1}$. Phương pháp của ông thu nhận mỗi hoán vị từ hoán vị đứng liền trước nó bằng cách đổi chỗ phần tử tận cùng bên trái với một phần tử khác:

**Thuật toán E** (*Các phép hoán đổi Ehrlich*). Thuật toán này sinh tất cả các hoán vị của các phần tử phân biệt $a_0 \dots a_{n-1}$ bằng cách sử dụng các bảng phụ $b_0 \dots b_{n-1}$ và $c_1 \dots c_n$.

- **E1.** [Khởi tạo.] Đặt $b_j \leftarrow j$ và $c_{j+1} \leftarrow 0$ với $0 \le j < n$.
- **E2.** [Thăm.] Thăm hoán vị $a_0 \dots a_{n-1}$.
- **E3.** [Tìm $k$.] Đặt $k \leftarrow 1$. Sau đó chừng nào $c_k = k$, đặt $c_k \leftarrow 0$ và $k \leftarrow k + 1$. Kết thúc nếu $k = n$, ngược lại đặt $c_k \leftarrow c_k + 1$.
- **E4.** [Hoán đổi.] Đổi chỗ $a_0 \leftrightarrow a_{b_k}$.
- **E5.** [Lật.] Đặt $j \leftarrow 1$, $k \leftarrow k - 1$. Chừng nào $j < k$, đổi chỗ $b_j \leftrightarrow b_k$ và đặt $j \leftarrow j + 1$, $k \leftarrow k - 1$. Quay lại bước E2. $\blacksquare$

Lưu ý rằng các bước E2 và E3 giống hệt các bước G2 và G3 của Thuật toán G. Điều đáng kinh ngạc nhất ở thuật toán này, vốn được Ehrlich trao đổi với Martin Gardner vào năm 1987, là nó hoạt động đúng; bài tập 55 chứa một phép chứng minh. Một phương pháp tương tự, làm đơn giản hóa các phép toán của bước E5, có thể được kiểm chứng theo cùng cách thức đó (xem bài tập 56). Số phép đổi chỗ trung bình được thực hiện ở bước E5 nhỏ hơn $0.18$ (xem bài tập 57).

Xét ở dạng hiện tại, Thuật toán E không nhanh hơn các phương pháp khác mà ta từng thấy. Nhưng nó có tính chất đẹp là làm thay đổi mỗi hoán vị theo một cách tối thiểu, chỉ sử dụng $n - 1$ loại phép chuyển vị khác nhau. Trong khi Thuật toán P sử dụng các phép đổi chỗ kề nhau, $a_{t-1} \leftrightarrow a_t$, thì Thuật toán E sử dụng các phép hoán đổi phần tử đầu tiên, $a_0 \leftrightarrow a_t$, còn được gọi là *các phép chuyển vị hình sao* (star transpositions), ứng với một dãy chỉ số được chọn khéo léo $t[1], t[2], \dots, t[n! - 1]$. Và nếu ta đang sinh đi sinh lại các hoán vị cho cùng một giá trị $n$ khá nhỏ, ta có thể tính trước dãy này, giống như đã làm trong Thuật toán T


<!-- [Vol. 4A | Book Page 338 | PDF Page 355] -->
<a id="page-338"></a>

cho dãy chỉ số của Thuật toán P. Lưu ý rằng các phép chuyển vị hình sao có một lợi thế so với các phép đổi chỗ kề nhau, bởi vì ta luôn biết giá trị của $a_0$ từ phép hoán đổi ngay trước đó; ta không cần đọc nó từ bộ nhớ.

Gọi $E_n$ là dãy gồm $n! - 1$ chỉ số $t$ sao cho Thuật toán E hoán đổi $a_0$ với $a_t$ ở bước E4. Vì $E_{n+1}$ bắt đầu bằng $E_n$, ta có thể coi $E_n$ là $n! - 1$ phần tử đầu tiên của một dãy vô hạn
$$E_\infty = 121213212123121213212124313132131312\dots\;. \tag{39}$$
Ví dụ, nếu $n = 4$ và $a_0 a_1 a_2 a_3 = 1234$, các hoán vị được thăm bởi Thuật toán E là
$$\begin{matrix}
1234, & 2134, & 3124, & 1324, & 2314, & 3214, \\
4213, & 1243, & 2143, & 4123, & 1423, & 2413, \\
3412, & 4312, & 1342, & 3142, & 4132, & 1432, \\
2431, & 3421, & 4321, & 2341, & 3241, & 4231.
\end{matrix}\tag{40}$$

#### \*Sử dụng ít phần tử sinh hơn

Sau khi xem qua các Thuật toán P và E, một cách tự nhiên ta có thể đặt câu hỏi liệu tất cả các hoán vị có thể thu được bằng cách chỉ sử dụng đúng *hai* phép toán cơ bản, thay vì $n - 1$ hay không. Chẳng hạn, Nijenhuis và Wilf [*Combinatorial Algorithms* (1975), Bài tập 6] đã nhận thấy rằng tất cả các hoán vị có thể được sinh ra đối với $n = 4$ nếu tại mỗi bước ta thay thế $a_1 a_2 a_3 \dots a_n$ bằng $a_2 a_3 \dots a_n a_1$ hoặc bằng $a_2 a_1 a_3 \dots a_n$, và họ tự hỏi liệu một phương pháp như vậy có tồn tại cho mọi $n$ hay không.

Tổng quát, nếu $G$ là một nhóm hoán vị bất kỳ và nếu $\alpha_1, \dots, \alpha_k$ là các phần tử của $G$, thì *đồ thị Cayley* (Cayley graph) cho $G$ với các phần tử sinh $(\alpha_1, \dots, \alpha_k)$ là đồ thị có hướng có các đỉnh là những hoán vị $\pi$ của $G$ và các cung đi từ $\pi$ tới $\alpha_1\pi, \dots, \alpha_k\pi$. [Arthur Cayley, *American J. Math.* **1** (1878), 174–176.] Câu hỏi của Nijenhuis và Wilf tương đương với việc hỏi xem liệu đồ thị Cayley cho tất cả các hoán vị của $\{1, 2, \dots, n\}$, với hai phần tử sinh $\sigma$ và $\tau$ trong đó $\sigma$ là hoán vị vòng $(1\;2\;\dots\;n)$ còn $\tau$ là phép chuyển vị $(1\;2)$, có một đường đi Hamilton hay không.

Một định lý cơ bản của R. A. Rankin [*Proc. Cambridge Philos. Soc.* **44** (1948), 17–25] cho phép ta kết luận trong nhiều trường hợp rằng các đồ thị Cayley với hai phần tử sinh không có chu trình Hamilton:

**Định lý R.** *Cho $G$ là một nhóm gồm $g$ hoán vị. Nếu đồ thị Cayley cho $G$ với hai phần tử sinh $(\alpha, \beta)$ có một chu trình Hamilton, và nếu các hoán vị $(\alpha, \beta, \alpha\beta^-)$ có cấp tương ứng là $(a, b, c)$, thì hoặc $c$ chẵn hoặc cả $g/a$ và $g/b$ đều lẻ.*

(*Cấp* (order) của một hoán vị $\alpha$ là số nguyên dương nhỏ nhất $a$ sao cho $\alpha^a$ là hoán vị đồng nhất.)

*Chứng minh.* Xem bài tập 73. $\blacksquare$

Cụ thể, khi $\alpha = \sigma$ và $\beta = \tau$ như trên, ta có $g = n!$, $a = n$, $b = 2$, và $c = n - 1$, bởi vì $\sigma\tau^- = (2\;\dots\;n)$. Do đó ta kết luận rằng không thể có chu trình Hamilton khi $n \ge 4$ là số chẵn. Tuy nhiên, một *đường đi* Hamilton lại dễ dàng

<!-- [Vol. 4A | Book Page 339 | PDF Page 356] -->
<a id="page-339"></a>

xây dựng được khi $n = 4$, bởi vì ta có thể nối hai chu trình độ dài 12
$$\begin{aligned}
1234 &\to 2341 \to 3412 \to 4312 \to 3124 \to 1243 \to 2431 \\
&\qquad \to 4231 \to 2314 \to 3142 \to 1423 \to 4123 \to 1234, \\
2134 &\to 1342 \to 3421 \to 4321 \to 3214 \to 2143 \to 1432 \\
&\qquad \to 4132 \to 1324 \to 3241 \to 2413 \to 4213 \to 2134,
\end{aligned}\tag{41}$$
bằng cách bắt đầu tại $2341$ và nhảy từ $1234$ sang $2134$, kết thúc tại $4213$.

Ruskey, Jiang, và Weston [*Discrete Applied Math.* **57** (1995), 75–83] đã thực hiện một cuộc tìm kiếm vét cạn trong đồ thị $\sigma\text{–}\tau$ cho $n = 5$ và khám phá ra rằng nó có năm chu trình Hamilton phân biệt về bản chất, một trong số đó (chu trình "đẹp nhất") được minh họa trên Hình 42(a). Họ cũng tìm ra một đường đi Hamilton cho $n = 6$; đây là một kỳ công khó khăn, bởi vì nó là kết quả của một cây quyết định nhị phân 720 tầng. Đáng tiếc là nghiệm mà họ khám phá ra không có cấu trúc lôgic rõ ràng nào. Một đường đi ít phức tạp hơn đôi chút được mô tả trong bài tập 70, nhưng ngay cả đường đi đó cũng không thể gọi là đơn giản. Do vậy một hướng tiếp cận $\sigma\text{–}\tau$ nhiều khả năng sẽ không có giá trị thực tế đối với các giá trị $n$ lớn hơn trừ phi một phép dựng mới được tìm ra. R. C. Compton và S. G. Williamson [*Linear and Multilinear Algebra* **35** (1993), 237–293] đã chứng minh rằng các chu trình Hamilton tồn tại với mọi $n$ nếu cho phép dùng ba phần tử sinh $\sigma$, $\sigma^-$, và $\tau$ thay vì chỉ $\sigma$ và $\tau$; các chu trình của họ có tính chất thú vị là cứ mỗi phép biến đổi thứ $n$ là $\tau$, và $n - 1$ phép biến đổi xen giữa hoặc đều là $\sigma$ cả hoặc đều là $\sigma^-$ cả. Nhưng phương pháp của họ quá phức tạp để có thể giải thích trong một không gian ngắn.

Bài tập 69 mô tả một thuật toán hoán vị tổng quát tương đối đơn giản và chỉ cần ba phần tử sinh, mỗi phần tử có cấp bằng $2$. Hình 42(b) minh họa trường hợp $n = 5$ của phương pháp này, vốn được lấy cảm hứng từ các ví dụ rung chuông nhà thờ.

![Hình 42. Các chu trình Hamilton cho 5! hoán vị.](../../assets/vol4a/fig_7_2_1_2_42_hamiltonian_cycles.png)

**Hình 42.** Các chu trình Hamilton cho $5!$ hoán vị.

#### Nhanh hơn, nhanh hơn nữa

Đâu là cách nhanh nhất để sinh các hoán vị? Câu hỏi này thường xuyên được nêu ra trên các ấn phẩm máy tính, bởi vì những người phải kiểm tra $n!$ khả năng đều muốn giữ cho thời gian chạy nhỏ nhất có thể. Nhưng các câu trả lời nhìn chung lại mâu thuẫn nhau, bởi vì có nhiều cách khác nhau để phát biểu câu hỏi đó. Hãy cố gắng tìm hiểu các vấn đề liên quan bằng cách nghiên cứu xem các hoán vị có thể được sinh ra nhanh nhất như thế nào trên máy tính `MMIX`.

Giả sử trước hết rằng mục tiêu của ta là tạo ra các hoán vị trong một mảng gồm $n$ từ nhớ liên tiếp (các octabyte). Cách nhanh nhất để làm việc này, trong tất cả những cách mà ta đã thấy ở mục này, là tinh gọn phương pháp của Heap (27), như đề xuất của R. Sedgewick [*Computing Surveys* **9** (1977), 157–160].

<!-- [Vol. 4A | Book Page 340 | PDF Page 357] -->
<a id="page-340"></a>

Ý tưởng then chốt là tối ưu hóa mã lệnh cho những trường hợp phổ biến nhất của bước G2 và G3, cụ thể là các trường hợp mà toàn bộ hoạt động diễn ra ở phần đầu của mảng. Nếu các thanh ghi $u$, $v$, và $w$ chứa nội dung của ba từ máy đầu tiên, và nếu sáu hoán vị tiếp theo cần sinh có liên quan đến việc hoán vị ba từ máy đó theo cả sáu cách có thể, thì rõ ràng ta có thể thực hiện công việc như sau:
$$\begin{array}{lll}
\mathtt{PUSHJ} & \mathtt{0,Visit} & \\
\mathtt{STO\;\;v,A0;} & \mathtt{STO\;\;u,A1;} & \mathtt{PUSHJ\;\;0,Visit} \\
\mathtt{STO\;\;w,A0;} & \mathtt{STO\;\;v,A2;} & \mathtt{PUSHJ\;\;0,Visit} \\
\mathtt{STO\;\;u,A0;} & \mathtt{STO\;\;w,A1;} & \mathtt{PUSHJ\;\;0,Visit} \\
\mathtt{STO\;\;v,A0;} & \mathtt{STO\;\;u,A2;} & \mathtt{PUSHJ\;\;0,Visit} \\
\mathtt{STO\;\;w,A0;} & \mathtt{STO\;\;v,A1;} & \mathtt{PUSHJ\;\;0,Visit}
\end{array}\tag{42}$$
(Ở đây `A0` là địa chỉ của octabyte $a_0$, v.v.) Một chương trình hoán vị hoàn chỉnh, đảm nhận việc đưa đúng các giá trị vào $u$, $v$, và $w$, xuất hiện trong bài tập 77, nhưng những lệnh khác ít quan trọng hơn bởi vì chúng chỉ cần được thực hiện trong $\frac{1}{6}$ thời gian. Tổng chi phí cho mỗi hoán vị, không tính $4\upsilon$ cần thiết cho `PUSHJ` và `POP` ở mỗi lời gọi tới `Visit`, tính ra xấp xỉ bằng $2.77\mu + 5.69\upsilon$ với cách tiếp cận này. Nếu ta dùng bốn thanh ghi $u$, $v$, $w$, $x$, và nếu ta mở rộng (42) thành $24$ lời gọi tới `Visit`, thời gian chạy trên mỗi hoán vị giảm xuống còn khoảng $2.19\mu + 3.07\upsilon$. Và với $r$ thanh ghi cùng $r!$ lệnh `Visit`, bài tập 78 chỉ ra rằng chi phí là $(2 + O(1/r!))(\mu + \upsilon)$, tức là gần sát với chi phí của hai lệnh `STO`.

Con số sau tất nhiên là thời gian tối thiểu có thể đạt được đối với bất kỳ phương pháp nào sinh tất cả các hoán vị trong một mảng tuần tự. $\dots$ Hay liệu có đúng thế không? Ta đã giả định rằng thủ tục thăm muốn nhìn thấy các hoán vị trong các ô nhớ liên tiếp, nhưng biết đâu thủ tục đó lại có khả năng đọc các hoán vị từ những điểm bắt đầu khác nhau. Khi đó ta có thể sắp xếp để giữ $a_{n-1}$ cố định và lưu hai bản sao của các phần tử còn lại ở lân cận nó:
$$a_0 a_1 \dots a_{n-2} a_{n-1} a_0 a_1 \dots a_{n-2}. \tag{43}$$
Nếu bây giờ ta cho $a_0 a_1 \dots a_{n-2}$ chạy qua $(n - 1)!$ hoán vị, luôn thay đổi đồng thời cả hai bản sao bằng cách thực hiện hai lệnh `STO` thay vì một, ta có thể để mỗi lời gọi tới `Visit` xem xét $n$ hoán vị
$$a_0 a_1 \dots a_{n-1},\quad a_1 \dots a_{n-1} a_0,\quad \dots,\quad a_{n-1} a_0 \dots a_{n-2}, \tag{44}$$
vốn đều xuất hiện liên tiếp nhau. Chi phí cho mỗi hoán vị giờ đây giảm xuống chỉ còn bằng chi phí của ba lệnh đơn giản như `ADD`, `CMP`, `PBNZ`, cộng với $O(1/n)$. [Xem Varol và Rotem, *Comp. J.* **24** (1981), 173–176.]

Hơn thế nữa, có thể ta hoàn toàn chẳng muốn lãng phí thời gian lưu các hoán vị vào bộ nhớ làm gì cả. Giả sử, chẳng hạn, mục tiêu của ta là sinh tất cả các hoán vị của $\{0, 1, \dots, n - 1\}$. Giá trị của $n$ nhiều khả năng sẽ tối đa là $16$, bởi vì $16! = 20{,}922{,}789{,}888{,}000$ và $17! = 355{,}687{,}428{,}096{,}000$. Do đó toàn bộ một hoán vị sẽ nằm vừa vặn trong $16$ nybble (nửa byte) của một octabyte, và ta có thể giữ nó trong một thanh ghi duy nhất. Điều này sẽ chỉ có lợi nếu thủ tục thăm không cần phải giải nén từng nybble riêng lẻ; nhưng hãy giả sử rằng nó không cần. Ta có thể sinh các hoán vị trong các nybble của một thanh ghi 64 bit nhanh đến mức nào?

<!-- [Vol. 4A | Book Page 341 | PDF Page 358] -->
<a id="page-341"></a>

Một ý tưởng, được gợi mở bởi một kỹ thuật của A. J. Goldstein [*Bằng sáng chế Hoa Kỳ 3383661* (14 May 1968)], là tính trước bảng $(t[1], \dots, t[5039])$ gồm các phép chuyển đổi chỗ giản đơn cho bảy phần tử, sử dụng Thuật toán T. Các số $t[k]$ này nằm giữa $1$ và $6$, nên ta có thể đóng gói $20$ số như vậy vào một từ máy 64 bit. Để thuận tiện, ta đặt số $\sum_{k=1}^{20} 2^{3k-1} t[20j + k]$ vào từ máy $j$ của một bảng phụ, với $0 \le j < 252$, cùng với $t[5040] = 1$; chẳng hạn, bảng bắt đầu bằng từ mã
$$00|001|010|011|100|101|110|100|110|101|100|011|010|001|110|001|010|011|100|101|110|00.$$
Chương trình sau đây đọc các mã như vậy một cách hiệu quả:
$$\begin{array}{llll}
\mathtt{Perm} & \multicolumn{3}{l}{\langle\,\text{Đặt thanh ghi }\mathtt{a}\text{ bằng hoán vị đầu tiên}\,\rangle} \\
\mathtt{0H} & \mathtt{LDA} & \mathtt{p,T} & p \leftarrow \text{địa chỉ của từ mã đầu tiên.} \\
& \mathtt{JMP} & \mathtt{3F} & \\
\mathtt{1H} & \multicolumn{3}{l}{\langle\,\text{Thăm hoán vị trong thanh ghi }\mathtt{a}\,\rangle} \\
& \multicolumn{3}{l}{\langle\,\text{Hoán đổi các nybble của }\mathtt{a}\text{ nằm cách }\mathtt{t}\text{ bit tính từ bên phải}\,\rangle} \\
& \mathtt{SRU} & \mathtt{c,c,3} & c \leftarrow c \gg 3. \\
\mathtt{2H} & \mathtt{AND} & \mathtt{t,c,\#1c} & t \leftarrow c \mathbin{\&} (11100)_2. \\
& \mathtt{PBNZ} & \mathtt{t,1B} & \text{Rẽ nhánh nếu } t \ne 0. \\
& \mathtt{ADD} & \mathtt{p,p,8} & \\
\mathtt{3H} & \mathtt{LDO} & \mathtt{c,p,0} & c \leftarrow \text{từ mã tiếp theo.} \\
& \mathtt{PBNZ} & \mathtt{c,2B} & \text{(Theo sau từ mã cuối cùng là } 0\text{.)} \\
& \multicolumn{3}{l}{\langle\,\text{Nếu chưa xong, tiến } n - 7 \text{ nybble dẫn đầu lên và quay lại }\mathtt{0B}\,\rangle}
\end{array}\tag{45}$$
Bài tập 79 chỉ ra cách $\langle\,\text{Hoán đổi các nybble }\dots\,\rangle$ bằng bảy lệnh, sử dụng các phép toán thao tác bit có mặt trên hầu hết các máy tính. Do đó chi phí trên mỗi hoán vị chỉ nhỉnh hơn $10\upsilon$ một chút. (Các lệnh lấy từ mã mới chỉ tốn $(\mu + 5\upsilon)/20$; còn các lệnh tiến $n - 7$ nybble dẫn đầu lên lại càng không đáng kể hơn bởi vì chi phí của chúng được chia cho $5040$.) Lưu ý rằng giờ đây không còn cần tới `PUSHJ` và `POP` như trong (42) nữa; trước đó ta đã bỏ qua các lệnh này, nhưng thực tế chúng tốn tới $4\upsilon$.

Tuy nhiên, ta thậm chí có thể làm tốt hơn nữa bằng cách điều chỉnh phương pháp dịch vòng của Langdon, Thuật toán C. Giả sử ta bắt đầu với hoán vị lớn nhất theo thứ tự từ điển và vận hành như sau:
$$\begin{array}{llll}
& \mathtt{GREG} & \mathtt{@} & \\
\mathtt{0H} & \mathtt{OCTA} & \multicolumn{2}{l}{\mathtt{\#fedcba9876543210\&(1\ll(4*N)-1)}} \\
\mathtt{Perm} & \mathtt{LDOU} & \mathtt{a,0B} & \text{Đặt }\mathtt{a} \leftarrow {}^{\#}\mathtt{\dots 3210}. \\
& \mathtt{JMP} & \mathtt{2F} & \\
\mathtt{1H} & \mathtt{SRU} & \mathtt{a,a,4*(16-N)} & a \leftarrow \lfloor a / 16^{16-n} \rfloor. \\
& \mathtt{OR} & \mathtt{a,a,t} & a \leftarrow a \mid t. \\
\mathtt{2H} & \multicolumn{3}{l}{\langle\,\text{Thăm hoán vị trong thanh ghi }\mathtt{a}\,\rangle} \\
& \mathtt{SRU} & \mathtt{t,a,4*(N-1)} & t \leftarrow \lfloor a / 16^{n-1} \rfloor. \\
& \mathtt{SLU} & \mathtt{a,a,4*(17-N)} & a \leftarrow 16^{17-n}a \bmod 16^{16}. \\
& \mathtt{PBNZ} & \mathtt{t,1B} & \text{Tới }\mathtt{1B}\text{ nếu } t \ne 0. \\
& \multicolumn{3}{l}{\langle\,\text{Tiếp tục với phương pháp của Langdon}\,\rangle}
\end{array}\tag{46}$$
Thời gian chạy trên mỗi hoán vị giờ đây chỉ còn là $5\upsilon + O(1/n)$, một lần nữa không cần đến `PUSHJ` và `POP`. Xem bài tập 81 để biết một cách thú vị nhằm mở rộng (46) thành một chương trình hoàn chỉnh, thu được một thủ tục ngắn và nhanh đến đáng kinh ngạc.

<!-- [Vol. 4A | Book Page 342 | PDF Page 359] -->
<a id="page-342"></a>

Các bộ sinh hoán vị nhanh rất thú vị, nhưng trong thực tế ta thường tiết kiệm được nhiều thời gian hơn bằng cách tinh gọn thủ tục thăm hơn là tăng tốc bộ sinh.

#### Sắp xếp tôpô (Topological sorting)

Thay vì làm việc với tất cả $n!$ hoán vị của $\{1, \dots, n\}$, ta thường chỉ muốn xem xét những hoán vị tuân theo một số ràng buộc nhất định. Chẳng hạn, ta có thể chỉ quan tâm đến những hoán vị mà trong đó $1$ đứng trước $3$, $2$ đứng trước $3$, và $2$ đứng trước $4$; có năm hoán vị như vậy của $\{1, 2, 3, 4\}$, cụ thể là
$$1234,\; 1243,\; 2134,\; 2143,\; 2413. \tag{47}$$
Bài toán *sắp xếp tôpô*, mà ta đã nghiên cứu ở Mục 2.2.3 như một ví dụ đầu tiên về các cấu trúc dữ liệu không tầm thường, là bài toán tổng quát tìm một hoán vị thỏa mãn $m$ điều kiện như thế $x_1 \prec y_1$, $\dots$, $x_m \prec y_m$, trong đó $x \prec y$ có nghĩa là $x$ phải đứng trước $y$ trong hoán vị. Bài toán này thường xuyên phát sinh trong thực tế, nên nó có nhiều tên gọi khác nhau; chẳng hạn, nó thường được gọi là bài toán *nhúng tuyến tính* (linear embedding), bởi vì ta muốn sắp xếp các đối tượng trên một đường thẳng đồng thời bảo toàn một số quan hệ thứ tự nhất định. Nó cũng chính là bài toán mở rộng một thứ tự bộ phận thành một thứ tự toàn phần (xem bài tập 2.2.3–14).

Mục tiêu của chúng ta ở Mục 2.2.3 là tìm một hoán vị *đơn lẻ* thỏa mãn tất cả các quan hệ. Nhưng bây giờ ta lại muốn tìm *tất cả* các hoán vị như vậy, tức tất cả các cách sắp xếp tôpô. Thực vậy, trong mục hiện tại ta sẽ giả thiết rằng các phần tử $x$ và $y$ mà trên đó các quan hệ được định nghĩa là những số nguyên nằm giữa $1$ và $n$, và ta có $x < y$ bất cứ khi nào $x \prec y$. Hệ quả là hoán vị $12 \dots n$ sẽ luôn đúng về mặt tôpô. (Nếu giả thiết đơn giản hóa này không được đáp ứng, ta có thể tiền xử lý dữ liệu bằng cách sử dụng Thuật toán 2.2.3T để đổi tên các đối tượng một cách thích hợp.)

Nhiều lớp hoán vị quan trọng là những trường hợp đặc biệt của bài toán sắp thứ tự tôpô này. Ví dụ, các hoán vị của $\{1, \dots, 8\}$ sao cho
$$1 \prec 2,\quad 2 \prec 3,\quad 3 \prec 4,\quad 6 \prec 7,\quad 7 \prec 8$$
tương đương với các hoán vị của đa tập hợp $\{1, 1, 1, 1, 2, 3, 3, 3\}$, bởi vì ta có thể ánh xạ $\{1, 2, 3, 4\} \mapsto 1$, $5 \mapsto 2$, và $\{6, 7, 8\} \mapsto 3$. Ta đã biết cách sinh các hoán vị của một đa tập hợp bằng Thuật toán L, nhưng bây giờ ta sẽ học thêm một cách khác.

Lưu ý rằng $x$ đứng trước $y$ trong một hoán vị $a_1 \dots a_n$ khi và chỉ khi $a'_x < a'_y$ trong hoán vị nghịch đảo $a'_1 \dots a'_n$. Do đó thuật toán mà ta sắp nghiên cứu cũng sẽ tìm tất cả các hoán vị $a'_1 \dots a'_n$ sao cho $a'_j < a'_k$ bất cứ khi nào $j \prec k$. Chẳng hạn, ở Mục 5.1.4 ta đã biết rằng một bảng Young (Young tableau) là một cách sắp xếp của $\{1, \dots, n\}$ thành các hàng và các cột sao cho mỗi hàng tăng dần từ trái sang phải và mỗi cột tăng dần từ trên xuống dưới. Bài toán sinh tất cả các bảng Young $3 \times 3$ do đó tương đương với việc sinh tất cả các $a'_1 \dots a'_9$ sao cho
$$\begin{aligned}
a'_1 < a'_2 < a'_3, \quad a'_4 < a'_5 < a'_6, \quad a'_7 < a'_8 < a'_9, \\
a'_1 < a'_4 < a'_7, \quad a'_2 < a'_5 < a'_8, \quad a'_3 < a'_6 < a'_9,
\end{aligned}\tag{48}$$
và đây là một loại sắp xếp tôpô đặc biệt.

<!-- [Vol. 4A | Book Page 343 | PDF Page 360] -->
<a id="page-343"></a>

Ta cũng có thể muốn tìm tất cả các *cặp ghép hoàn hảo* (perfect matchings) của $2n$ phần tử, tức là tất cả các cách phân hoạch $\{1, \dots, 2n\}$ thành $n$ cặp. Có $(2n - 1)(2n - 3)\dots(1) = (2n)!/(2^n n!)$ cách thực hiện việc này, và chúng tương ứng với các hoán vị thỏa mãn
$$a'_1 < a'_2,\quad a'_3 < a'_4,\quad \dots,\quad a'_{2n-1} < a'_{2n},\qquad a'_1 < a'_3 < \cdots < a'_{2n-1}. \tag{49}$$

Một thuật toán thanh lịch cho việc sắp xếp tôpô vét cạn đã được khám phá bởi Y. L. Varol và D. Rotem [*Comp. J.* **24** (1981), 83–84], những người đã nhận ra rằng có thể sử dụng một phương pháp tương tự như đổi chỗ giản đơn (Thuật toán P). Giả sử ta đã tìm được một cách sắp xếp $\{1, \dots, n - 1\}$ theo thứ tự tôpô, sao cho $a_1 \dots a_{n-1}$ thỏa mãn tất cả các điều kiện không liên quan đến $n$. Khi đó ta có thể dễ dàng viết ra tất cả các cách hợp lệ để chèn phần tử cuối cùng $n$ mà không làm thay đổi thứ tự tương đối của $a_1 \dots a_{n-1}$: Ta chỉ đơn giản bắt đầu với $a_1 \dots a_{n-1}n$, rồi dịch $n$ sang trái từng bước một, cho đến khi nó không thể di chuyển thêm được nữa. Áp dụng ý tưởng này một cách đệ quy mang lại thủ tục trực tiếp dưới đây.

**Thuật toán V** (*Tất cả các cách sắp xếp tôpô*). Cho một quan hệ $\prec$ trên $\{1, \dots, n\}$ có tính chất là $x \prec y$ kéo theo $x < y$, thuật toán này sinh tất cả các hoán vị $a_1 \dots a_n$ cùng các nghịch đảo $a'_1 \dots a'_n$ của chúng với tính chất là $a'_j < a'_k$ bất cứ khi nào $j \prec k$. Để thuận tiện, ta giả thiết rằng $a_0 = a'_0 = 0$ và $0 \prec k$ với $1 \le k \le n$.

- **V1.** [Khởi tạo.] Đặt $a_j \leftarrow j$ và $a'_j \leftarrow j$ với $0 \le j \le n$.
- **V2.** [Thăm.] Thăm hoán vị $a_1 \dots a_n$ và nghịch đảo $a'_1 \dots a'_n$ của nó. Sau đó đặt $k \leftarrow n$.
- **V3.** [$k$ có thể sang trái không?] Đặt $j \leftarrow a'_k$ và $l \leftarrow a_{j-1}$. Nếu $l \prec k$, chuyển sang bước V5.
- **V4.** [Có, di chuyển nó.] Đặt $a_{j-1} \leftarrow k$, $a_j \leftarrow l$, $a'_k \leftarrow j - 1$, và $a'_l \leftarrow j$. Chuyển sang bước V2.
- **V5.** [Không, đưa $k$ về chỗ cũ.] Chừng nào $j < k$, đặt $l \leftarrow a_{j+1}$, $a_j \leftarrow l$, $a'_l \leftarrow j$, và $j \leftarrow j + 1$. Sau đó đặt $a_k \leftarrow a'_k \leftarrow k$. Giảm $k$ đi $1$ và quay lại bước V3 nếu $k > 0$. $\blacksquare$

Ví dụ, Định lý 5.1.4H cho ta biết rằng có đúng $42$ bảng Young kích thước $3 \times 3$. Nếu ta áp dụng Thuật toán V cho các quan hệ (48) và viết hoán vị nghịch đảo dưới dạng mảng
$$\begin{array}{|c@{\;}c@{\;}c|}
\hline
a'_1 & a'_2 & a'_3 \\
a'_4 & a'_5 & a'_6 \\
a'_7 & a'_8 & a'_9 \\
\hline
\end{array}\,, \tag{50}$$
ta nhận được $42$ kết quả sau đây:
$$\begin{array}{cccccccccccccc}
\begin{array}{|c|} \hline \mathtt{123}\\\mathtt{456}\\\mathtt{789}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{123}\\\mathtt{457}\\\mathtt{689}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{123}\\\mathtt{458}\\\mathtt{679}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{123}\\\mathtt{467}\\\mathtt{589}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{123}\\\mathtt{468}\\\mathtt{579}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{124}\\\mathtt{356}\\\mathtt{789}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{124}\\\mathtt{357}\\\mathtt{689}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{124}\\\mathtt{358}\\\mathtt{679}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{124}\\\mathtt{367}\\\mathtt{589}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{124}\\\mathtt{368}\\\mathtt{579}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{125}\\\mathtt{367}\\\mathtt{489}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{125}\\\mathtt{368}\\\mathtt{479}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{125}\\\mathtt{346}\\\mathtt{789}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{125}\\\mathtt{347}\\\mathtt{689}\\\hline \end{array} \\[20pt]
\begin{array}{|c|} \hline \mathtt{125}\\\mathtt{348}\\\mathtt{679}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{126}\\\mathtt{347}\\\mathtt{589}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{126}\\\mathtt{348}\\\mathtt{579}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{127}\\\mathtt{348}\\\mathtt{569}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{126}\\\mathtt{357}\\\mathtt{489}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{126}\\\mathtt{358}\\\mathtt{479}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{127}\\\mathtt{358}\\\mathtt{469}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{134}\\\mathtt{256}\\\mathtt{789}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{134}\\\mathtt{257}\\\mathtt{689}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{134}\\\mathtt{258}\\\mathtt{679}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{134}\\\mathtt{267}\\\mathtt{589}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{134}\\\mathtt{268}\\\mathtt{579}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{135}\\\mathtt{267}\\\mathtt{489}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{135}\\\mathtt{268}\\\mathtt{479}\\\hline \end{array} \\[20pt]
\begin{array}{|c|} \hline \mathtt{145}\\\mathtt{267}\\\mathtt{389}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{145}\\\mathtt{268}\\\mathtt{379}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{135}\\\mathtt{246}\\\mathtt{789}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{135}\\\mathtt{247}\\\mathtt{689}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{135}\\\mathtt{248}\\\mathtt{679}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{136}\\\mathtt{247}\\\mathtt{589}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{136}\\\mathtt{248}\\\mathtt{579}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{137}\\\mathtt{248}\\\mathtt{569}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{136}\\\mathtt{257}\\\mathtt{489}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{136}\\\mathtt{258}\\\mathtt{479}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{137}\\\mathtt{258}\\\mathtt{469}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{146}\\\mathtt{257}\\\mathtt{389}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{146}\\\mathtt{258}\\\mathtt{379}\\\hline \end{array} &
\begin{array}{|c|} \hline \mathtt{147}\\\mathtt{258}\\\mathtt{369}\\\hline \end{array}
\end{array}$$

<!-- [Vol. 4A | Book Page 344 | PDF Page 361] -->
<a id="page-344"></a>

Gọi $t_r$ là số lượng cách sắp xếp tôpô mà trong đó $n - r$ phần tử cuối cùng nằm ở vị trí ban đầu của chúng $a_j = j$ với $r < j \le n$. Tương đương, $t_r$ là số lượng cách sắp xếp tôpô $a_1 \dots a_r$ của $\{1, \dots, r\}$, khi ta bỏ qua các quan hệ có liên quan đến những phần tử lớn hơn $r$. Khi đó cơ chế đệ quy nền tảng của Thuật toán V chỉ ra rằng bước V2 được thực hiện $N$ lần và bước V3 được thực hiện $M$ lần, trong đó
$$M = t_n + \cdots + t_1 \qquad \text{và} \qquad N = t_n. \tag{51}$$
Ngoài ra, bước V4 và các phép toán trong vòng lặp của V5 được thực hiện $N - 1$ lần; phần còn lại của bước V5 được thực hiện $M - N + 1$ lần. Do đó tổng thời gian chạy của thuật toán là một tổ hợp tuyến tính của $M$, $N$, và $n$.

Nếu nhãn của các phần tử được chọn kém, $M$ có thể lớn hơn nhiều so với $N$. Ví dụ, nếu các ràng buộc đầu vào của Thuật toán V là
$$2 \prec 3,\quad 3 \prec 4,\quad \dots,\quad n - 1 \prec n, \tag{52}$$
thì $t_j = j$ với $1 \le j \le n$ và ta có $M = \frac{1}{2}(n^2 + n)$, $N = n$. Nhưng các ràng buộc đó cũng tương đương với
$$1 \prec 2,\quad 2 \prec 3,\quad \dots,\quad n - 2 \prec n - 1, \tag{53}$$
qua phép đổi tên các phần tử; khi đó $M$ giảm xuống còn $2n - 1 = 2N - 1$.

Bài tập 89 chỉ ra rằng một bước tiền xử lý đơn giản sẽ tìm ra các nhãn phần tử sao cho một cải biên nhỏ của Thuật toán V có khả năng sinh tất cả các cách sắp xếp tôpô trong $O(N + n)$ bước. Như vậy việc sắp xếp tôpô luôn có thể được thực hiện một cách hiệu quả.

#### Hãy suy nghĩ kỹ trước khi hoán vị

Chúng ta đã thấy một số thuật toán hấp dẫn để sinh hoán vị trong mục này, nhưng người ta đã biết nhiều thuật toán giúp tìm ra những hoán vị tối ưu cho các mục đích cụ thể *mà không cần* chạy qua tất cả các khả năng. Chẳng hạn, Định lý 6.1S đã chỉ ra rằng ta có thể tìm được cách tốt nhất để sắp xếp các bản ghi trên bộ nhớ tuần tự chỉ đơn giản bằng cách sắp xếp chúng theo một tiêu chuẩn chi phí nhất định, và quá trình này chỉ mất $O(n\log n)$ bước. Ở Mục 7.5.2 chúng ta sẽ nghiên cứu *bài toán phân công* (assignment problem), hỏi xem làm thế nào để hoán vị các cột của một ma trận vuông sao cho tổng của các phần tử trên đường chéo đạt cực đại. Bài toán đó có thể giải được trong tối đa $O(n^3)$ phép toán, nên sẽ thật ngốc nghếch nếu sử dụng một phương pháp cỡ $n!$ trừ phi $n$ cực kỳ nhỏ. Ngay cả trong những trường hợp như bài toán người chào hàng (traveling salesrep problem), khi chưa biết một thuật toán hiệu quả nào, ta thường vẫn có thể tìm được một hướng tiếp cận tốt hơn nhiều so với việc kiểm tra mọi nghiệm khả dĩ. Việc sinh hoán vị được sử dụng tốt nhất khi có lý do chính đáng để xem xét riêng rẽ từng hoán vị một.

### BÀI TẬP

- **► 1.** $[20]$ Giải thích cách làm cho Thuật toán L chạy nhanh hơn, bằng cách tinh gọn các phép toán của nó khi giá trị của $j$ nằm gần $n$.
- **2.** $[20]$ Viết lại Thuật toán L sao cho nó tạo ra tất cả các hoán vị của $a_1 \dots a_n$ theo thứ tự đối từ điển đảo ngược. (Nói cách khác, giá trị của các ảnh phản xạ $a_n \dots a_1$ phải giảm dần theo thứ tự từ điển, như trong (11). Dạng này của thuật toán thường đơn giản hơn và nhanh hơn bản gốc, bởi vì có ít phép tính phụ thuộc vào giá trị của $n$ hơn.)

<!-- [Vol. 4A | Book Page 345 | PDF Page 362] -->
<a id="page-345"></a>

- **► 3.** $[M21]$ *Hạng* (rank) của một cấu hình tổ hợp $X$ đối với một thuật toán sinh là số lượng các cấu hình khác mà thuật toán thăm trước $X$. Giải thích cách tính hạng của một hoán vị cho trước $a_1 \dots a_n$ đối với Thuật toán L, nếu $\{a_1, \dots, a_n\} = \{1, \dots, n\}$. Hạng của $314592687$ là bao nhiêu?
- **4.** $[M23]$ Tổng quát hóa bài tập 3, hãy giải thích cách tính hạng của $a_1 \dots a_n$ đối với Thuật toán L khi $\{a_1, \dots, a_n\}$ là đa tập hợp $\{n_1\cdot x_1, \dots, n_t\cdot x_t\}$; ở đây $n_1 + \cdots + n_t = n$ và $x_1 < \cdots < x_t$. (Tổng số hoán vị tất nhiên là hệ số đa thức
$$\binom{n}{n_1, \dots, n_t} = \frac{n!}{n_1! \dots n_t!};$$
xem Công thức 5.1.2–(3).) Hạng của $314159265$ là bao nhiêu?
- **5.** $[HM25]$ Tính kỳ vọng và phương sai của số phép so sánh được thực hiện bởi Thuật toán L trong (a) bước L2, (b) bước L3, khi các phần tử $\{a_1, \dots, a_n\}$ phân biệt.
- **6.** $[HM34]$ Thiết lập các hàm sinh cho số phép so sánh trung bình được thực hiện bởi Thuật toán L trong (a) bước L2, (b) bước L3, khi $\{a_1, \dots, a_n\}$ là một đa tập hợp tổng quát như trong bài tập 4. Đồng thời đưa ra kết quả dưới dạng đóng khi $\{a_1, \dots, a_n\}$ là đa tập hợp nhị phân $\{s\cdot 0, (n - s)\cdot 1\}$.
- **7.** $[HM35]$ Giới hạn khi $t \to \infty$ của số phép so sánh trung bình được thực hiện trên mỗi hoán vị ở bước L2 khi áp dụng Thuật toán L cho đa tập hợp (a) $\{2\cdot 1, 2\cdot 2, \dots, 2\cdot t\}$? (b) $\{1\cdot 1, 2\cdot 2, \dots, t\cdot t\}$? (c) $\{2\cdot 1, 4\cdot 2, \dots, 2^t\cdot t\}$ là bao nhiêu?
- **► 8.** $[21]$ Các *chỉnh hợp* (variations) của một đa tập hợp là các hoán vị của tất cả các đa tập hợp con của nó. Ví dụ, các chỉnh hợp của $\{1, 2, 2, 3\}$ là
$$\begin{aligned}
\epsilon,\; &1,\; 12,\; 122,\; 1223,\; 123,\; 1232,\; 13,\; 132,\; 1322, \\
&2,\; 21,\; 212,\; 2123,\; 213,\; 2132,\; 22,\; 221,\; 2213,\; 223,\; 2231,\; 23,\; 231,\; 2312,\; 232,\; 2321, \\
&3,\; 31,\; 312,\; 3122,\; 32,\; 321,\; 3212,\; 322,\; 3221.
\end{aligned}$$
Hãy chỉ ra rằng những thay đổi đơn giản đối với Thuật toán L sẽ sinh tất cả các chỉnh hợp của một đa tập hợp cho trước $\{a_1, a_2, \dots, a_n\}$.
- **9.** $[22]$ Tiếp tục bài tập trước, hãy thiết kế một thuật toán để sinh tất cả các chỉnh hợp chập $r$ ($r$-variations) của một đa tập hợp cho trước $\{a_1, a_2, \dots, a_n\}$, còn được gọi là các $r$-hoán vị của nó, tức là tất cả các hoán vị của các đa tập hợp con gồm $r$ phần tử của nó. (Ví dụ, nghiệm của một bài toán đố chữ-số có $r$ chữ cái phân biệt là một chỉnh hợp chập $r$ của $\{0, 1, \dots, 9\}$.)
- **10.** $[20]$ Giá trị của $a_1 a_2 \dots a_n$, $c_1 c_2 \dots c_n$, và $o_1 o_2 \dots o_n$ vào lúc kết thúc Thuật toán P là bao nhiêu, nếu $a_1 a_2 \dots a_n = 12 \dots n$ vào lúc bắt đầu?
- **11.** $[M22]$ Mỗi bước của Thuật toán P được thực hiện bao nhiêu lần? (Giả thiết rằng $n \ge 2$.)
- **► 12.** $[M23]$ Hoán vị thứ $1000000$ được thăm bởi (a) Thuật toán L, (b) Thuật toán P, (c) Thuật toán C là gì, nếu $\{a_1, \dots, a_n\} = \{0, \dots, 9\}$? *Gợi ý:* Trong ký hiệu cơ số hỗn hợp ta có $1000000 = \left[\begin{smallmatrix} 2, & 6, & 6, & 2, & 5, & 1, & 2, & 2, & 0, & 0 \\ 10, & 9, & 8, & 7, & 6, & 5, & 4, & 3, & 2, & 1 \end{smallmatrix}\right] = \left[\begin{smallmatrix} 0, & 0, & 1, & 2, & 3, & 0, & 2, & 7, & 1, & 0 \\ 1, & 2, & 3, & 4, & 5, & 6, & 7, & 8, & 9, & 10 \end{smallmatrix}\right]$.
- **13.** $[M21]$ (Martin Gardner, 1974.) Đúng hay sai: Nếu $a_1 a_2 \dots a_n$ ban đầu là $12 \dots n$, Thuật toán P bắt đầu bằng việc thăm tất cả $n!/2$ hoán vị trong đó $1$ đứng trước $2$; sau đó hoán vị tiếp theo là $n \dots 21$.
- **14.** $[M22]$ Đúng hay sai: Nếu $a_1 a_2 \dots a_n$ ban đầu là $x_1 x_2 \dots x_n$ trong Thuật toán P, ta luôn có $a_{j - c_j + s} = x_j$ vào lúc bắt đầu bước P5.

<!-- [Vol. 4A | Book Page 346 | PDF Page 363] -->
<a id="page-346"></a>

- **15.** $[M23]$ (Selmer Johnson, 1963.) Chứng minh rằng biến độ lệch $s$ không bao giờ vượt quá $2$ trong Thuật toán P.
- **16.** $[21]$ Giải thích cách làm cho Thuật toán P chạy nhanh hơn, bằng cách tinh gọn các phép toán của nó khi giá trị của $j$ nằm gần $n$. (Bài toán này tương tự như bài tập 1.)
- **► 17.** $[20]$ Mở rộng Thuật toán P sao cho *hoán vị nghịch đảo* $a'_1 \dots a'_n$ luôn có sẵn để xử lý khi $a_1 \dots a_n$ được thăm ở bước P2. (Hoán vị nghịch đảo thỏa mãn $a'_k = j$ khi và chỉ khi $a_j = k$.)
- **18.** $[21]$ (*Các hoán vị chuỗi hạt — Rosary permutations.*) Hãy nghĩ ra một cách hiệu quả để sinh $(n - 1)!/2$ hoán vị biểu diễn tất cả các chu trình vô hướng khả dĩ trên các đỉnh $\{1, \dots, n\}$; nghĩa là, không có phép dịch vòng nào của $a_1 \dots a_n$ hay của $a_n \dots a_1$ sẽ được sinh ra nếu $a_1 \dots a_n$ đã được sinh. Các hoán vị $(1234,\; 1324,\; 3124)$, chẳng hạn, có thể được sử dụng khi $n = 4$.
- **19.** $[25]$ Xây dựng một thuật toán sinh tất cả các hoán vị của $n$ phần tử phân biệt *không dùng vòng lặp* (looplessly) theo tinh thần của Thuật toán 7.2.1.1L.
- **► 20.** $[20]$ Khối lập phương $n$ chiều ($n$-cube) có $2^n n!$ phép đối xứng, mỗi phép đối xứng ứng với một cách hoán vị và/hoặc lấy phần bù các tọa độ. Một phép đối xứng như vậy được biểu diễn một cách thuận tiện dưới dạng một *hoán vị có dấu* (signed permutation), tức là một hoán vị có các dấu tùy chọn gắn kèm vào các phần tử. Ví dụ, $23\bar{1}$ là một hoán vị có dấu biến đổi các đỉnh của khối lập phương 3 chiều bằng cách đổi $x_1 x_2 x_3$ thành $x_2 x_3 \bar{x}_1$, sao cho $000 \mapsto 001$, $001 \mapsto 011$, $\dots$, $111 \mapsto 110$. Hãy thiết kế một thuật toán đơn giản sinh tất cả các hoán vị có dấu của $\{1, 2, \dots, n\}$, trong đó mỗi bước hoặc đổi chỗ hai phần tử kề nhau hoặc đổi dấu phần tử đầu tiên.
- **21.** $[M21]$ (E. P. McCravy, 1971.) Bài toán đố chữ-số (6) có bao nhiêu nghiệm trong hệ cơ số $b$?
- **22.** $[M15]$ Đúng hay sai: Nếu một bài toán đố chữ-số có nghiệm trong hệ cơ số $b$, thì nó có nghiệm trong hệ cơ số $b + 1$.
- **23.** $[M20]$ Đúng hay sai: Một bài toán đố chữ-số thuần khiết không thể có hai chữ ký giống hệt nhau $s_j = s_k \ne 0$ khi $j \ne k$.
- **24.** $[25]$ Hãy giải các bài toán đố chữ-số sau đây bằng tay hoặc bằng máy tính:
  - a) $\mathtt{SEND} + \mathtt{A} + \mathtt{TAD} + \mathtt{MORE} = \mathtt{MONEY}$.
  - b) $\mathtt{ZEROES} + \mathtt{ONES} = \mathtt{BINARY}$. (Peter MacDonald, 1977)
  - c) $\mathtt{DCLIX} + \mathtt{DLXVI} = \mathtt{MCCXXV}$. (Willy Enggren, 1972)
  - d) $\mathtt{COUPLE} + \mathtt{COUPLE} = \mathtt{QUARTET}$. (Michael R. W. Buckley, 1977)
  - e) $\mathtt{FISH} + \mathtt{N} + \mathtt{CHIPS} = \mathtt{SUPPER}$. (Bob Vinnicombe, 1978)
  - f) $\mathtt{SATURN} + \mathtt{URANUS} + \mathtt{NEPTUNE} + \mathtt{PLUTO} = \mathtt{PLANETS}$. (Willy Enggren, 1968)
  - g) $\mathtt{EARTH} + \mathtt{AIR} + \mathtt{FIRE} + \mathtt{WATER} = \mathtt{NATURE}$. (Herman Nijon, 1977)
  - h) $\mathtt{AN} + \mathtt{ACCELERATING} + \mathtt{INFERENTIAL} + \mathtt{ENGINEERING} + \mathtt{TALE} + \mathtt{ELITE} + \mathtt{GRANT} + \mathtt{FEE} + \mathtt{ET} + \mathtt{CETERA} = \mathtt{ARTIFICIAL} + \mathtt{INTELLIGENCE}$.
  - i) $\mathtt{HARDY} + \mathtt{NESTS} = \mathtt{NASTY} + \mathtt{HERDS}$.
- **► 25.** $[M21]$ Hãy nghĩ ra một cách nhanh chóng để tính $\min(a \cdot s)$ và $\max(a \cdot s)$ trên tất cả các hoán vị hợp lệ $a_1 \dots a_{10}$ của $\{0, \dots, 9\}$, khi cho trước véctơ chữ ký $s = (s_1, \dots, s_{10})$ và tập chữ cái đầu $F$ của một bài toán đố chữ-số. (Một thủ tục như vậy cho phép loại trừ nhanh nhiều trường hợp khi đang xem xét một họ lớn các bài toán đố chữ-số, giống như trong một số bài tập tiếp theo dưới đây, bởi vì một nghiệm chỉ có thể tồn tại khi $\min(a \cdot s) \le 0 \le \max(a \cdot s)$.)
- **26.** $[25]$ Nghiệm đố chữ-số duy nhất của phương trình
$$\mathtt{NIIHAU} \pm \mathtt{KAUAI} \pm \mathtt{OAHU} \pm \mathtt{MOLOKAI} \pm \mathtt{LANAI} \pm \mathtt{MAUI} \pm \mathtt{HAWAII} = 0$$
là gì?
- **27.** $[30]$ Hãy xây dựng các bài toán đố chữ-số cộng tính thuần khiết trong đó tất cả các từ đều có năm chữ cái.

<!-- [Vol. 4A | Book Page 347 | PDF Page 364] -->
<a id="page-347"></a>

- **28.** $[M25]$ Một *phân hoạch* (partition) của số nguyên $n$ là một biểu thức có dạng $n = n_1 + \cdots + n_t$ với $n_1 \ge \cdots \ge n_t > 0$. Một phân hoạch như vậy được gọi là *đúng kép* (doubly true) nếu $\alpha(n) = \alpha(n_1) + \cdots + \alpha(n_t)$ cũng là một bài toán đố chữ-số thuần khiết, trong đó $\alpha(n)$ là "tên gọi" của $n$ trong một ngôn ngữ nào đó. Các phân hoạch đúng kép được Alan Wayne giới thiệu trong *AMM* **54** (1947), 38, 412–414, nơi ông đề xuất việc giải $\mathtt{TWENTY} = \mathtt{SEVEN} + \mathtt{SEVEN} + \mathtt{SIX}$ và một vài phương trình khác.
  - a) Tìm tất cả các phân hoạch đúng kép trong tiếng Anh khi $1 \le n \le 20$.
  - b) Wayne cũng đưa ra ví dụ $\mathtt{EIGHTY} = \mathtt{FIFTY} + \mathtt{TWENTY} + \mathtt{NINE} + \mathtt{ONE}$. Hãy tìm tất cả các phân hoạch đúng kép với $1 \le n \le 100$ trong đó các thành phần là *phân biệt*, sử dụng các tên gọi $\mathtt{ONE}$, $\mathtt{TWO}$, $\dots$, $\mathtt{NINETYNINE}$, $\mathtt{ONEHUNDRED}$.
- **► 29.** $[M25]$ Tiếp tục bài tập trước, hãy tìm tất cả các phương trình có dạng $n_1 + \cdots + n_t = n'_1 + \cdots + n'_{t'}$ vừa đúng về mặt toán học vừa đúng về mặt đố chữ-số trong tiếng Anh, khi $\{n_1, \dots, n_t, n'_1, \dots, n'_{t'}\}$ là các số nguyên dương phân biệt nhỏ hơn $20$. Ví dụ,
$$\mathtt{TWELVE} + \mathtt{NINE} + \mathtt{TWO} = \mathtt{ELEVEN} + \mathtt{SEVEN} + \mathtt{FIVE};$$
tất cả các bài toán đố chữ-số đều phải thuần khiết.
- **30.** $[25]$ Hãy giải các bài toán đố chữ-số nhân tính sau đây bằng tay hoặc bằng máy tính:
  - a) $\mathtt{TWO} \times \mathtt{TWO} = \mathtt{SQUARE}$. (H. E. Dudeney, 1929)
  - b) $\mathtt{HIP} \times \mathtt{HIP} = \mathtt{HURRAY}$. (Willy Enggren, 1970)
  - c) $\mathtt{PI} \times \mathtt{R} \times \mathtt{R} = \mathtt{AREA}$. (Brian Barwell, 1981)
  - d) $\mathtt{NORTH}/\mathtt{SOUTH} = \mathtt{EAST}/\mathtt{WEST}$. (Nob Yoshigahara, 1995)
  - e) $\mathtt{NAUGHT} \times \mathtt{NAUGHT} = \mathtt{ZERO} \times \mathtt{ZERO} \times \mathtt{ZERO}$. (Alan Wayne, 2003)
- **31.** $[M22]$ (Nob Yoshigahara.) (a) Nghiệm duy nhất của $\mathtt{A/BC} + \mathtt{D/EF} + \mathtt{G/HI} = 1$, khi $\{\mathtt{A}, \dots, \mathtt{I}\} = \{1, \dots, 9\}$, là gì? (b) Tương tự, hãy làm cho $\mathtt{AB} \bmod 2 = 0$, $\mathtt{ABC} \bmod 3 = 0$, v.v.
- **32.** $[M25]$ (H. E. Dudeney, 1901.) Tìm tất cả các cách biểu diễn $100$ bằng cách chèn một dấu cộng và một dấu gạch chéo (chia) vào một hoán vị của các chữ số $\{1, \dots, 9\}$. Ví dụ, $100 = 91 + 5742/638$. Dấu cộng phải đứng trước dấu gạch chéo.
- **33.** $[25]$ Tiếp tục bài tập trước, hãy tìm tất cả các số nguyên dương nhỏ hơn $150$ mà (a) không thể biểu diễn được theo kiểu như vậy; (b) có một biểu diễn duy nhất.
- **34.** $[M26]$ Làm cho phương trình $\mathtt{EVEN} + \mathtt{ODD} + \mathtt{PRIME} = x$ đúng kép khi (a) $x$ là một lũy thừa bậc 5 đúng; (b) $x$ là một lũy thừa bậc 7 đúng.
- **► 35.** $[M20]$ Các tự đẳng cấu của một khối lập phương 4 chiều có nhiều bảng Sims khác nhau, chỉ một trong số đó được hiển thị ở (14). Có bao nhiêu bảng Sims khác nhau khả dĩ cho nhóm đó, khi các đỉnh được đánh số như trong (12)?
- **36.** $[M23]$ Tìm một bảng Sims cho nhóm gồm tất cả các tự đẳng cấu của bàn cờ tic-tac-toe $4 \times 4$
$$\begin{array}{|cccc|}
\hline
\mathtt{0} & \mathtt{1} & \mathtt{2} & \mathtt{3} \\
\mathtt{4} & \mathtt{5} & \mathtt{6} & \mathtt{7} \\
\mathtt{8} & \mathtt{9} & \mathtt{a} & \mathtt{b} \\
\mathtt{c} & \mathtt{d} & \mathtt{e} & \mathtt{f} \\
\hline
\end{array}\,,$$
tức là các hoán vị biến các đường thẳng thành các đường thẳng, trong đó một "đường thẳng" là một tập hợp gồm bốn phần tử cùng thuộc một hàng, một cột, hoặc một đường chéo.
- **► 37.** $[HM22]$ Có bao nhiêu bảng Sims có thể được sử dụng với các Thuật toán G hoặc H? Hãy ước lượng lôgarit của con số này khi $n \to \infty$.
- **38.** $[HM21]$ Chứng minh rằng số phép chuyển vị trung bình trên mỗi hoán vị khi sử dụng thuật toán của Ord-Smith (26) xấp xỉ bằng $\sinh 1 \approx 1.175$.

<!-- [Vol. 4A | Book Page 348 | PDF Page 365] -->
<a id="page-348"></a>

- **39.** $[16]$ Hãy viết ra $24$ hoán vị được sinh cho $n = 4$ bởi (a) phương pháp của Ord-Smith (26); (b) phương pháp của Heap (27).
- **40.** $[M23]$ Chứng minh rằng phương pháp của Heap (27) tương ứng với một bảng Sims hợp lệ.
- **► 41.** $[M33]$ Hãy thiết kế một thuật toán sinh tất cả các chỉnh hợp chập $r$ của $\{0, 1, \dots, n - 1\}$ bằng cách chỉ đổi chỗ đúng hai phần tử khi chuyển từ chỉnh hợp này sang chỉnh hợp tiếp theo. (Xem bài tập 9.) *Gợi ý:* Tổng quát hóa phương pháp của Heap (27), thu lấy các kết quả tại các vị trí $a_{n-r} \dots a_{n-1}$ của một mảng $a_0 \dots a_{n-1}$. Ví dụ, một lời giải khi $n = 5$ và $r = 2$ sử dụng hai phần tử cuối cùng của các hoán vị tương ứng $01234$, $31204$, $30214$, $30124$, $40123$, $20143$, $24103$, $24013$, $34012$, $14032$, $13042$, $13402$, $23401$, $03421$, $02431$, $02341$, $12340$, $42310$, $41320$, $41230$.
- **42.** $[M20]$ Xây dựng một bảng Sims cho tất cả các hoán vị trong đó mọi $\sigma(k, j)$ và mọi $\tau(k, j)$ với $1 \le j \le k$ đều là một chu trình có độ dài $\le 3$.
- **43.** $[M24]$ Xây dựng một bảng Sims cho tất cả các hoán vị trong đó mọi $\sigma(k, k)$, $\omega(k)$, và $\tau(k, j)\omega(k - 1)^-$ với $1 \le j \le k$ đều là một chu trình có độ dài $\le 3$.
- **44.** $[20]$ Khi các khối gồm những hoán vị không mong muốn bị nhảy qua bởi Thuật toán G mở rộng, liệu bảng Sims của phương pháp Ord-Smith (23) có vượt trội hơn so với bảng Sims của phương pháp đối từ điển đảo ngược (18) hay không?
- **45.** $[20]$ (a) Các chỉ số $u_1 \dots u_9$ bằng bao nhiêu khi Thuật toán X thăm hoán vị $314592687$? (b) Hoán vị nào được thăm khi $u_1 \dots u_9 = 161800000$?
- **46.** $[20]$ Đúng hay sai: Khi Thuật toán X thăm $a_1 \dots a_n$, ta có $u_k > u_{k+1}$ khi và chỉ khi $a_k > a_{k+1}$, với $1 \le k < n$.
- **► 47.** $[M21]$ Biểu diễn số lần mà mỗi bước của Thuật toán X được thực hiện theo các số $N_0, N_1, \dots, N_n$, trong đó $N_k$ là số lượng tiền tố $a_1 \dots a_k$ thỏa mãn $t_j(a_1, \dots, a_j)$ với $1 \le j \le k$.
- **► 48.** $[M25]$ So sánh thời gian chạy của Thuật toán X và Thuật toán L, trong trường hợp các phép kiểm tra $t_1(a_1)$, $t_2(a_1, a_2)$, $\dots$, $t_n(a_1, a_2, \dots, a_n)$ luôn nhận giá trị đúng.
- **► 49.** $[28]$ Phương pháp được gợi ý trong chính văn để giải các bài toán đố chữ-số cộng tính bằng Thuật toán X về thực chất chọn các chữ số từ phải sang trái; nói cách khác, nó gán các giá trị thử nghiệm cho những chữ số có trọng số thấp nhất trước khi xét đến những chữ số tương ứng với các lũy thừa cao hơn của $10$.

  Hãy khám phá một hướng tiếp cận thay thế chọn các chữ số từ trái sang phải. Ví dụ, một phương pháp như vậy sẽ suy ra ngay lập tức rằng $\mathtt{M} = 1$ khi $\mathtt{SEND} + \mathtt{MORE} = \mathtt{MONEY}$. *Gợi ý:* Xem bài tập 25.
- **50.** $[M15]$ Giải thích tại sao công thức đối ngẫu (32) lại được suy ra từ (13).
- **51.** $[M16]$ Đúng hay sai: Nếu các tập hợp $S_k = \{\sigma(k, 0), \dots, \sigma(k, k)\}$ tạo thành một bảng Sims cho nhóm tất cả các hoán vị, thì các tập hợp $S_k^- = \{\sigma(k, 0)^-, \dots, \sigma(k, k)^-\}$ cũng vậy.
- **► 52.** $[M22]$ Những hoán vị $\tau(k, j)$ và $\omega(k)$ nào phát sinh khi Thuật toán H được sử dụng với bảng Sims (36)? Hãy so sánh bộ sinh thu được với Thuật toán P.
- **► 53.** $[M26]$ (F. M. Ives.) Hãy xây dựng một bảng Sims mà đối với nó Thuật toán H sẽ sinh tất cả các hoán vị bằng cách chỉ thực hiện $n! + O((n - 2)!)$ phép chuyển vị.
- **54.** $[20]$ Liệu Thuật toán C có hoạt động đúng đắn không nếu bước C3 thực hiện một phép dịch vòng sang phải, đặt $a_1 \dots a_{k-1} a_k \leftarrow a_k a_1 \dots a_{k-1}$, thay vì dịch vòng sang trái?
- **55.** $[M27]$ Xét *hàm thước đo giai thừa* (factorial ruler function)
$$\rho_!(m) = \max\{k \mid m \bmod k! = 0\}.$$

<!-- [Vol. 4A | Book Page 349 | PDF Page 366] -->
<a id="page-349"></a>

  Cho $\sigma_k$ và $\tau_k$ là các hoán vị của các số nguyên không âm sao cho $\sigma_j \tau_k = \tau_k \sigma_j$ bất cứ khi nào $j \le k$. Cho $\alpha_0$ và $\beta_0$ là hoán vị đồng nhất, và với $m > 0$ định nghĩa
$$\alpha_m = \beta_{m-1}^- \tau_{\rho_!(m)} \beta_{m-1} \alpha_{m-1}, \qquad \beta_m = \sigma_{\rho_!(m)} \beta_{m-1}.$$
  Ví dụ, nếu $\sigma_k$ là thao tác lật $(1\;k{-}1)(2\;k{-}2)\dots = (0\;k)\phi(k)$ và nếu $\tau_k = (0\;k)$, đồng thời nếu Thuật toán E bắt đầu với $a_j = j$ cho $0 \le j < n$, thì $\alpha_m$ và $\beta_m$ là nội dung của $a_0 \dots a_{n-1}$ và $b_0 \dots b_{n-1}$ sau khi bước E5 đã được thực hiện $m$ lần.
  - a) Chứng minh rằng $\beta_{(n+1)!} \alpha_{(n+1)!} = \sigma_{n+1} \sigma_n^- \tau_{n+1} \tau_n^- (\beta_{n!} \alpha_{n!})^{n+1}$.
  - b) Sử dụng kết quả của phần (a) để chứng minh tính đúng đắn của Thuật toán E.
- **56.** $[M22]$ Chứng minh rằng Thuật toán E vẫn hợp lệ nếu bước E5 được thay thế bởi
  - **E5$'$.** [Chuyển vị từng cặp.] Nếu $k > 2$, đổi chỗ $b_{j+1} \leftrightarrow b_j$ với $j = k - 2$, $k - 4$, $\dots$, $(2 \text{ hoặc } 1)$. Quay lại bước E2. $\blacksquare$
- **57.** $[HM22]$ Số phép đổi chỗ trung bình được thực hiện trong bước E5 là bao nhiêu?
- **58.** $[M21]$ Đúng hay sai: Nếu Thuật toán E bắt đầu với $a_0 \dots a_{n-1} = x_1 \dots x_n$ thì hoán vị cuối cùng được thăm bắt đầu bằng $a_0 = x_n$.
- **59.** $[M20]$ Một số tác giả định nghĩa các cung của một đồ thị Cayley là đi từ $\pi$ tới $\pi\alpha_j$ thay vì từ $\pi$ tới $\alpha_j\pi$. Hai định nghĩa này có khác nhau về bản chất hay không?
- **► 60.** $[21]$ Một *chu trình Gray cho các hoán vị* là một chu trình $(\pi_0, \pi_1, \dots, \pi_{n!-1})$ bao gồm mọi hoán vị của $\{1, 2, \dots, n\}$ và có tính chất là $\pi_k$ chỉ khác $\pi_{(k+1) \bmod n!}$ bởi một phép chuyển vị kề nhau. Nó cũng có thể được mô tả như một chu trình Hamilton trên đồ thị Cayley cho nhóm tất cả các hoán vị trên $\{1, 2, \dots, n\}$, với $n - 1$ phần tử sinh $((1\;2), (2\;3), \dots, (n{-}1\;n))$. *Dãy delta* (delta sequence) của một chu trình Gray như vậy là dãy các số nguyên $\delta_0 \delta_1 \dots \delta_{n!-1}$ sao cho
$$\pi_{(k+1) \bmod n!} = (\delta_k\;\delta_k{+}1)\,\pi_k.$$
  (Xem 7.2.1.1–(24), mô tả tình huống tương tự cho các bộ $n$ phần tử nhị phân.) Ví dụ, Hình 43 minh họa chu trình Gray được xác định bởi phương pháp đổi chỗ giản đơn khi $n = 4$; dãy delta của nó là $(32131231)^3$.
  - a) Tìm tất cả các chu trình Gray cho các hoán vị của $\{1, 2, 3, 4\}$.
  - b) Hai chu trình Gray được coi là tương đương nếu các dãy delta của chúng có thể thu được từ nhau bằng phép dịch vòng $(\delta_k \dots \delta_{n!-1} \delta_0 \dots \delta_{k-1})$ và/hoặc đảo ngược $(\delta_{n!-1} \dots \delta_1 \delta_0)$ và/hoặc lấy phần bù $((n - \delta_0)(n - \delta_1)\dots(n - \delta_{n!-1}))$. Những chu trình Gray nào trong phần (a) là tương đương nhau?

![Hình 43. Thuật toán P vạch ra chu trình Hamilton này trên khối tám mặt cụt của Hình 5–1.](../../assets/vol4a/fig_7_2_1_2_43_permutohedron.png)

**Hình 43.** Thuật toán P vạch ra chu trình Hamilton này trên khối tám mặt cụt của Hình 5–1.

<!-- [Vol. 4A | Book Page 350 | PDF Page 367] -->
<a id="page-350"></a>

- **61.** $[21]$ Tiếp tục bài tập trước, một *mã Gray cho các hoán vị* giống như một chu trình Gray ngoại trừ việc hoán vị cuối cùng $\pi_{n!-1}$ không bắt buộc phải kề với hoán vị ban đầu $\pi_0$. Hãy nghiên cứu tập hợp tất cả các mã Gray cho $n = 4$ bắt đầu bằng $1234$.
- **► 62.** $[M23]$ Những hoán vị nào có thể đạt tới được ở vị trí phần tử cuối cùng của một mã Gray bắt đầu tại $12 \dots n$?
- **63.** $[M25]$ Hãy ước lượng tổng số chu trình Gray cho các hoán vị của $\{1, 2, 3, 4, 5\}$.
- **64.** $[23]$ Một mã "Gray kép" (doubly Gray) cho các hoán vị là một chu trình Gray có thêm tính chất là $\delta_{k+1} = \delta_k \pm 1$ với mọi $k$. Compton và Williamson đã chứng minh rằng các mã như vậy tồn tại với mọi $n \ge 3$. Có bao nhiêu mã Gray kép tồn tại cho $n = 5$?
- **65.** $[M25]$ Với những số nguyên $N$ nào thì có một đường đi Gray đi qua $N$ hoán vị nhỏ nhất theo thứ tự từ điển của $\{1, \dots, n\}$? (Bài tập 7.2.1.1–26 giải bài toán tương tự cho các bộ $n$ phần tử nhị phân.)
- **66.** $[22]$ Phương pháp hoán đổi của Ehrlich gợi ý một loại chu trình Gray khác cho các hoán vị, trong đó $n - 1$ phần tử sinh là các phép chuyển vị hình sao $(1\;2)$, $(1\;3)$, $\dots$, $(1\;n)$. Ví dụ, Hình 44 cho thấy đồ thị tương ứng khi $n = 4$. Hãy phân tích các chu trình Hamilton của đồ thị này.

![Hình 44. Đồ thị Cayley cho các hoán vị của {1, 2, 3, 4}, được sinh bởi các phép chuyển vị hình sao (1 2), (1 3), và (1 4), được vẽ dưới dạng một mặt xuyến xoắn.](../../assets/vol4a/fig_7_2_1_2_44_star_transpositions.png)

**Hình 44.** Đồ thị Cayley cho các hoán vị của $\{1, 2, 3, 4\}$, được sinh bởi các phép chuyển vị hình sao $(1\;2)$, $(1\;3)$, và $(1\;4)$, được vẽ dưới dạng một mặt xuyến xoắn.

- **67.** $[26]$ Tiếp tục bài tập trước, hãy tìm một chu trình Gray hoán đổi phần tử đầu tiên cho $n = 5$ trong đó mỗi phép chuyển vị hình sao $(1\;j)$ xuất hiện $30$ lần, với $2 \le j \le 5$.
- **68.** $[M30]$ (V. L. Kompel'makher và V. A. Liskovets, 1975.) Cho $G$ là đồ thị Cayley cho tất cả các hoán vị của $\{1, \dots, n\}$, với các phần tử sinh $(\alpha_1, \dots, \alpha_k)$ trong đó mỗi $\alpha_j$ là một phép chuyển vị $(u_j\;v_j)$; đồng thời gọi $A$ là đồ thị có các đỉnh $\{1, \dots, n\}$ và các cạnh $u_j \;\text{---}\; v_j$ với $1 \le j \le k$. Chứng minh rằng $G$ có một chu trình Hamilton khi và chỉ khi $A$ liên thông. (Hình 43 là trường hợp đặc biệt khi $A$ là một đường đi; Hình 44 là trường hợp đặc biệt khi $A$ là một "hình sao".)
- **► 69.** $[28]$ Nếu $n \ge 4$, thuật toán sau đây sinh tất cả các hoán vị $A_1 A_2 A_3 \dots A_n$ của $\{1, 2, 3, \dots, n\}$ chỉ sử dụng ba phép biến đổi,
$$\rho = (1\;2)(3\;4)(5\;6)\dots, \qquad \sigma = (2\;3)(4\;5)(6\;7)\dots, \qquad \tau = (3\;4)(5\;6)(7\;8)\dots,$$
  không bao giờ tác động $\rho$ và $\tau$ kế tiếp nhau. Hãy giải thích tại sao nó hoạt động đúng.
  - **Z1.** [Khởi tạo.] Đặt $A_j \leftarrow j$ với $1 \le j \le n$. Đồng thời đặt $a_j \leftarrow 2j$ với $1 \le j \le n/2$ và $a_{n-j} \leftarrow 2j + 1$ với $1 \le j < n/2$. Sau đó gọi Thuật toán P, nhưng với tham số $n - 1$ thay vì $n$. Ta sẽ coi thuật toán đó như một đồng thủ tục (coroutine), nó sẽ

<!-- [Vol. 4A | Book Page 351 | PDF Page 368] -->
<a id="page-351"></a>

    trả quyền điều khiển lại cho ta bất cứ khi nào nó "thăm" $a_1 \dots a_{n-1}$ ở bước P2. Ta cũng sẽ dùng chung các biến của nó (ngoại trừ $n$).
  - **Z2.** [Đặt $x$ và $y$.] Gọi lại Thuật toán P, thu lấy một hoán vị mới $a_1 \dots a_{n-1}$ và một giá trị mới của $j$. Nếu $j = 2$, đổi chỗ $a_{1+s} \leftrightarrow a_{2+s}$ (qua đó hoàn tác hiệu ứng của bước P5) và lặp lại bước này; trong trường hợp như vậy ta đang ở điểm giữa chừng của Thuật toán P. Nếu $j = 1$ (tức là Thuật toán P đã kết thúc), đặt $x \leftarrow y \leftarrow 0$ và chuyển sang bước Z3. Ngược lại đặt
$$x \leftarrow a_{j - c_j + s + [o_j = +1]}, \qquad y \leftarrow a_{j - c_j + s - [o_j = -1]};$$
    đây là hai phần tử vừa mới được đổi chỗ gần đây nhất trong bước P5.
  - **Z3.** [Thăm.] Thăm hoán vị $A_1 \dots A_n$. Sau đó chuyển sang bước Z5 nếu $A_1 = x$ và $A_2 = y$.
  - **Z4.** [Tác động $\rho$, rồi $\sigma$.] Đổi chỗ $A_1 \leftrightarrow A_2$, $A_3 \leftrightarrow A_4$, $A_5 \leftrightarrow A_6$, $\dots$. Thăm $A_1 \dots A_n$. Sau đó đổi chỗ $A_2 \leftrightarrow A_3$, $A_4 \leftrightarrow A_5$, $A_6 \leftrightarrow A_7$, $\dots$. Kết thúc nếu $A_1 \dots A_n = 1 \dots n$, ngược lại quay lại bước Z3.
  - **Z5.** [Tác động $\tau$, rồi $\sigma$.] Đổi chỗ $A_3 \leftrightarrow A_4$, $A_5 \leftrightarrow A_6$, $A_7 \leftrightarrow A_8$, $\dots$. Thăm $A_1 \dots A_n$. Sau đó đổi chỗ $A_2 \leftrightarrow A_3$, $A_4 \leftrightarrow A_5$, $A_6 \leftrightarrow A_7$, $\dots$, và quay lại bước Z2. $\blacksquare$

  *Gợi ý:* Trước hết hãy chỉ ra rằng thuật toán hoạt động đúng nếu được sửa đổi sao cho $A_j \leftarrow n + 1 - j$ và $a_j \leftarrow j$ ở bước Z1, và nếu các hoán vị "lật"
$$\rho' = (1\;\;n)(2\;\;n{-}1)\dots, \qquad \sigma' = (2\;\;n)(3\;\;n{-}1)\dots, \qquad \tau' = (2\;\;n{-}1)(3\;\;n{-}2)\dots$$
  được sử dụng thay cho $\rho$, $\sigma$, $\tau$ trong các bước Z4 và Z5. Trong bản sửa đổi này, bước Z3 cần chuyển sang bước Z5 nếu $A_1 = x$ và $A_n = y$; bước Z4 cần kết thúc khi $A_1 \dots A_n = n \dots 1$.
- **► 70.** $[M33]$ Hai chu trình độ dài 12 ở (41) có thể được coi như các chu trình $\sigma\text{–}\tau$ cho mười hai hoán vị của $\{1, 1, 3, 4\}$:
$$\begin{aligned}
1134 &\to 1341 \to 3411 \to 4311 \to 3114 \to 1143 \to 1431 \\
&\qquad \to 4131 \to 1314 \to 3141 \to 1413 \to 4113 \to 1134.
\end{aligned}$$
  Việc thay thế $\{1, 1\}$ bằng $\{1, 2\}$ mang lại các chu trình rời nhau, và ta đã thu được một đường đi Hamilton bằng cách nhảy từ chu trình này sang chu trình kia. Liệu một đường đi $\sigma\text{–}\tau$ cho tất cả các hoán vị của $6$ phần tử có thể được tạo thành theo một cách tương tự, dựa trên một chu trình độ dài 360 cho các hoán vị của $\{1, 1, 3, 4, 5, 6\}$ hay không?
- **71.** $[48]$ Đồ thị Cayley với các phần tử sinh $\sigma = (1\;2\;\dots\;n)$ và $\tau = (1\;2)$ có luôn có một chu trình Hamilton bất cứ khi nào $n \ge 3$ lẻ hay không?
- **72.** $[M21]$ Cho một đồ thị Cayley với các phần tử sinh $(\alpha_1, \dots, \alpha_k)$, giả thiết rằng mỗi $\alpha_j$ đều biến $x \mapsto y$. (Chẳng hạn, cả $\sigma$ lẫn $\tau$ trong bài tập 71 đều biến $1 \mapsto 2$.) Hãy chứng minh rằng bất kỳ đường đi Hamilton nào bắt đầu tại $12 \dots n$ trong $G$ đều phải kết thúc tại một hoán vị biến $y \mapsto x$.
- **► 73.** $[M30]$ Cho $\alpha$, $\beta$, và $\sigma$ là các hoán vị của một tập hợp $X$, trong đó $X = A \cup B$. Giả thiết rằng $x\sigma = x\alpha$ khi $x \in A$ và $x\sigma = x\beta$ khi $x \in B$, đồng thời cấp của $\alpha\beta^-$ là số lẻ.
  - a) Chứng minh rằng cả ba hoán vị $\alpha$, $\beta$, $\sigma$ đều có cùng dấu; nghĩa là, chúng cùng chẵn hoặc cùng lẻ. *Gợi ý:* Một hoán vị có cấp lẻ khi và chỉ khi các chu trình của nó đều có độ dài lẻ.
  - b) Suy ra Định lý R từ phần (a).
- **74.** $[M30]$ (R. A. Rankin.) Giả sử rằng $\alpha\beta = \beta\alpha$ trong Định lý R, hãy chứng minh rằng một chu trình Hamilton tồn tại trong đồ thị Cayley cho $G$ khi và chỉ khi có một số $k$ sao cho $0 \le k \le g/c$ và $t + k \perp c$, trong đó $\beta^{g/c} = \gamma^t$, $\gamma = \alpha\beta^-$. *Gợi ý:* Biểu diễn các phần tử của nhóm dưới dạng $\beta^j \gamma^k$.

<!-- [Vol. 4A | Book Page 352 | PDF Page 369] -->
<a id="page-352"></a>

- **75.** $[M26]$ Mặt xuyến có hướng $\vec{C}_m \times \vec{C}_n$ có $mn$ đỉnh $(x, y)$ với $0 \le x < m$, $0 \le y < n$, và các cung $(x, y) \longrightarrow (x, y)\alpha = ((x + 1) \bmod m, y)$, $(x, y) \longrightarrow (x, y)\beta = (x, (y + 1) \bmod n)$. Chứng minh rằng, nếu $m > 1$ và $n > 1$, số chu trình Hamilton của đồ thị có hướng này là
$$\sum_{k=1}^{d-1} \binom{d}{k} [\gcd((d - k)m, kn) = d], \qquad d = \gcd(m, n).$$
- **76.** $[M31]$ Các ô được đánh số $0, 1, \dots, 63$ trong Hình 45 minh họa một *hành trình quân mã hướng đông bắc* (northeasterly knight's tour) trên một mặt xuyến $8 \times 8$: Nếu $k$ xuất hiện ở ô $(x_k, y_k)$, thì $(x_{k+1}, y_{k+1}) \equiv (x_k + 2, y_k + 1)$ hoặc $(x_k + 1, y_k + 2)$, modulo $8$, và $(x_{64}, y_{64}) = (x_0, y_0)$. Có bao nhiêu hành trình như vậy khả dĩ trên một mặt xuyến $m \times n$, khi $m, n \ge 3$?

![Hình 45. Một hành trình quân mã hướng đông bắc.](../../assets/vol4a/fig_7_2_1_2_45_knights_tour.png)

$$\begin{array}{|c|c|c|c|c|c|c|c|}
\hline
29 & 24 & 19 & 14 & 49 & 44 & 39 & 34 \\ \hline
58 & 53 & 48 & 43 & 38 & 9 & 4 & 63 \\ \hline
23 & 18 & 13 & 8 & 3 & 62 & 33 & 28 \\ \hline
52 & 47 & 42 & 37 & 32 & 27 & 22 & 57 \\ \hline
17 & 12 & 7 & 2 & 61 & 56 & 51 & 46 \\ \hline
6 & 41 & 36 & 31 & 26 & 21 & 16 & 11 \\ \hline
35 & 30 & 1 & 60 & 55 & 50 & 45 & 40 \\ \hline
0 & 59 & 54 & 25 & 20 & 15 & 10 & 5 \\ \hline
\end{array}$$

**Hình 45.** Một hành trình quân mã hướng đông bắc.

- **► 77.** $[22]$ Hoàn thiện chương trình `MMIX` có vòng lặp trong xuất hiện ở (42), sử dụng phương pháp của Heap (27).
- **78.** $[M23]$ Phân tích thời gian chạy của chương trình trong bài tập 77, tổng quát hóa nó sao cho vòng lặp trong thực hiện $r!$ lần thăm (với $a_0 \dots a_{r-1}$ nằm trong các thanh ghi toàn cục).
- **79.** $[20]$ Bảy lệnh `MMIX` nào sẽ thực hiện $\langle\,\text{Hoán đổi các nybble }\dots\,\rangle$ như yêu cầu của (45)? Ví dụ, nếu thanh ghi `t` chứa giá trị $4$ và thanh ghi `a` chứa các nybble ${}^{\#}\mathtt{12345678}$, thì thanh ghi `a` phải đổi thành ${}^{\#}\mathtt{12345687}$.
- **80.** $[21]$ Giải bài tập trước chỉ với năm lệnh `MMIX`. *Gợi ý:* Sử dụng `MXOR`.
- **► 81.** $[22]$ Hoàn thiện chương trình `MMIX` (46) bằng cách chỉ rõ làm thế nào để $\langle\,\text{Tiếp tục với phương pháp của Langdon}\,\rangle$.
- **82.** $[M21]$ Phân tích thời gian chạy của chương trình trong bài tập 81.
- **83.** $[22]$ Sử dụng đường đi $\sigma\text{–}\tau$ của bài tập 70 để thiết kế một thủ tục `MMIX` tương tự như (42) sinh tất cả các hoán vị của ${}^{\#}\mathtt{123456}$ trong thanh ghi `a`.
- **84.** $[20]$ Đề xuất một cách tốt để sinh tất cả $n!$ hoán vị của $\{1, \dots, n\}$ trên $p$ bộ xử lý đang chạy song song.
- **► 85.** $[25]$ Giả sử rằng $n$ đủ nhỏ để $n!$ nằm vừa trong một từ máy tính. Đâu là một cách tốt để chuyển đổi một hoán vị cho trước $\alpha = a_1 \dots a_n$ của $\{1, \dots, n\}$ thành một số nguyên $k = r(\alpha)$ trong phạm vi $0 \le k < n!$? Cả hai hàm $k = r(\alpha)$ và $\alpha = r^{[-1]}(k)$ đều phải tính được chỉ trong $O(n)$ bước.
- **86.** $[20]$ Một quan hệ thứ tự bộ phận được giả định là có tính bắc cầu; nghĩa là, $x \prec y$ và $y \prec z$ phải kéo theo $x \prec z$. Nhưng Thuật toán V không đòi hỏi quan hệ đầu vào của nó phải thỏa mãn điều kiện này.

  Hãy chỉ ra rằng nếu $x \prec y$ và $y \prec z$, Thuật toán V sẽ tạo ra các kết quả giống hệt nhau bất kể có $x \prec z$ hay không.
- **87.** $[20]$ (F. Ruskey.) Xét các bảng nghịch thế $c_1 \dots c_n$ của các hoán vị được thăm bởi Thuật toán V. Chúng có tính chất đáng chú ý nào? (So sánh với các bảng nghịch thế (4) trong Thuật toán P.)

<!-- [Vol. 4A | Book Page 353 | PDF Page 370] -->
<a id="page-353"></a>

- **88.** $[21]$ Chỉ ra rằng Thuật toán V có thể được sử dụng để sinh tất cả các cách phân hoạch các chữ số $\{0, 1, \dots, 9\}$ thành hai tập hợp 3 phần tử và hai tập hợp 2 phần tử.
- **► 89.** $[M30]$ Xét các số $t_0, t_1, \dots, t_n$ được định nghĩa trước (51). Hiển nhiên $t_0 = t_1 = 1$.
  - a) Ta nói rằng chỉ số $j$ là "tầm thường" nếu $t_j = t_{j-1}$. Ví dụ, $9$ là tầm thường đối với các quan hệ bảng Young (48). Giải thích cách sửa đổi Thuật toán V sao cho biến $k$ chỉ nhận các giá trị không tầm thường.
  - b) Phân tích thời gian chạy của thuật toán cải biên. Những công thức nào sẽ thay thế cho (51)?
  - c) Ta nói rằng đoạn $[j \mathinner{.\,.} k]$ không phải là một xích (chain) nếu có một chỉ số $l$ sao cho $j \le l < k$ và ta không có $l \prec l + 1$. Chứng minh rằng trong trường hợp như vậy $t_k \ge 2t_{j-1}$.
  - d) Mỗi cách sắp xếp tôpô nghịch đảo $a'_1 \dots a'_n$ xác định một cách gán nhãn tương ứng với các quan hệ $a'_{j_1} \prec a'_{k_1}$, $\dots$, $a'_{j_m} \prec a'_{k_m}$, vốn tương đương với các quan hệ ban đầu $j_1 \prec k_1$, $\dots$, $j_m \prec k_m$. Hãy giải thích cách tìm một cách gán nhãn sao cho $[j \mathinner{.\,.} k]$ không phải là một xích khi $j$ và $k$ là các chỉ số không tầm thường liên tiếp.
  - e) Chứng minh rằng với một cách gán nhãn như vậy, $M < 4N$ trong các công thức của phần (b).
- **90.** $[M21]$ Thuật toán V có thể được dùng để tạo ra tất cả các hoán vị có thứ tự $h$ ($h$-ordered) với mọi $h$ trong một tập hợp cho trước, tức là tất cả các $a'_1 \dots a'_n$ sao cho $a'_j < a'_{j+h}$ với $1 \le j \le n - h$ (xem Mục 5.2.1). Hãy phân tích thời gian chạy của Thuật toán V khi nó sinh tất cả các hoán vị vừa có thứ tự 2 vừa có thứ tự 3.
- **91.** $[HM21]$ Phân tích thời gian chạy của Thuật toán V khi nó được sử dụng cùng với các quan hệ (49) để tìm các cặp ghép hoàn hảo.
- **92.** $[M18]$ Thuật toán V có khả năng sẽ thăm bao nhiêu hoán vị, trong một trường hợp "ngẫu nhiên"? Gọi $P_n$ là số lượng các thứ tự bộ phận trên $\{1, \dots, n\}$, tức là số lượng các quan hệ có tính phản xạ, phản đối xứng, và bắc cầu. Gọi $Q_n$ là số lượng các quan hệ như vậy có thêm tính chất là $j < k$ bất cứ khi nào $j \prec k$. Hãy biểu diễn số cách kỳ vọng để sắp xếp tôpô $n$ phần tử, lấy trung bình trên tất cả các thứ tự bộ phận, theo $P_n$ và $Q_n$.
- **93.** $[35]$ Chứng minh rằng tất cả các cách sắp xếp tôpô đều có thể được sinh ra theo cách sao cho chỉ có một hoặc hai phép chuyển vị kề nhau được thực hiện tại mỗi bước. (Ví dụ $1 \prec 2$, $3 \prec 4$ chỉ ra rằng không phải lúc nào cũng đạt được một phép chuyển vị đơn lẻ trên mỗi bước, ngay cả khi ta cho phép các phép hoán đổi không kề nhau, bởi vì chỉ có hai trong số sáu hoán vị liên quan là hoán vị lẻ.)
- **► 94.** $[25]$ Chỉ ra rằng trong trường hợp các cặp ghép hoàn hảo, sử dụng các quan hệ trong (49), tất cả các cách sắp xếp tôpô đều có thể được sinh ra chỉ với đúng một phép chuyển vị trên mỗi bước.
- **95.** $[21]$ Thảo luận cách sinh tất cả các *hoán vị lên-xuống* (up-down permutations) của $\{1, \dots, n\}$, tức là những hoán vị $a_1 \dots a_n$ sao cho $a_1 < a_2 > a_3 < a_4 > \cdots\,$.
- **96.** $[21]$ Thảo luận cách sinh tất cả các *hoán vị vòng* (cyclic permutations) của $\{1, \dots, n\}$, tức là những hoán vị $a_1 \dots a_n$ có biểu diễn chu trình chỉ bao gồm một chu trình độ dài $n$ duy nhất.
- **97.** $[21]$ Thảo luận cách sinh tất cả các *hoán vị mất thứ tự hoàn toàn* (derangements) của $\{1, \dots, n\}$, tức là những hoán vị $a_1 \dots a_n$ sao cho $a_1 \ne 1$, $a_2 \ne 2$, $a_3 \ne 3$, $\dots\,$.
- **98.** $[HM23]$ Phân tích thời gian chạy tiệm cận của phương pháp trong bài tập trước.
- **99.** $[M30]$ Cho $n \ge 3$, hãy chỉ ra rằng tất cả các hoán vị mất thứ tự hoàn toàn của $\{1, \dots, n\}$ đều có thể được sinh ra bằng cách thực hiện tối đa hai phép chuyển vị giữa các lần thăm.
- **100.** $[21]$ Thảo luận cách sinh tất cả các hoán vị *bất khả phân* (indecomposable) của $\{1, \dots, n\}$, tức là những hoán vị $a_1 \dots a_n$ sao cho $\{a_1, \dots, a_j\} \ne \{1, \dots, j\}$ với $1 \le j < n$.
- **101.** $[21]$ Thảo luận cách sinh tất cả các *phép đối hợp* (involutions) của $\{1, \dots, n\}$, tức là những hoán vị $a_1 \dots a_n$ có $a_{a_1} \dots a_{a_n} = 1 \dots n$.

<!-- [Vol. 4A | Book Page 354 | PDF Page 371] -->
<a id="page-354"></a>

- **102.** $[M30]$ Chỉ ra rằng tất cả các phép đối hợp của $\{1, \dots, n\}$ đều có thể được sinh ra bằng cách thực hiện tối đa hai phép chuyển vị giữa các lần thăm.
- **103.** $[M32]$ Chỉ ra rằng tất cả các hoán vị chẵn của $\{1, \dots, n\}$ đều có thể được sinh ra bằng các *phép quay ba phần tử liên tiếp* kế tiếp nhau.
- **► 104.** $[M22]$ Một hoán vị $a_1 \dots a_n$ của $\{1, \dots, n\}$ được gọi là *cân bằng tốt* (well-balanced) nếu
$$\sum_{k=1}^n k a_k = \sum_{k=1}^n (n + 1 - k)a_k.$$
  Ví dụ, $3142$ là cân bằng tốt khi $n = 4$.
  - a) Chứng minh rằng không có hoán vị nào cân bằng tốt khi $n \bmod 4 = 2$.
  - b) Chứng minh rằng nếu $a_1 \dots a_n$ cân bằng tốt, thì đảo ngược $a_n \dots a_1$ của nó, phần bù $(n + 1 - a_1)\dots(n + 1 - a_n)$ của nó, và nghịch đảo $a'_1 \dots a'_n$ của nó cũng cân bằng tốt.
  - c) Xác định số lượng các hoán vị cân bằng tốt đối với các giá trị nhỏ của $n$.
- **► 105.** $[26]$ Một *thứ tự yếu* (weak order) là một quan hệ $\preceq$ có tính bắc cầu ($x \preceq y$ và $y \preceq z$ kéo theo $x \preceq z$) và toàn phần ($x \preceq y$ hoặc $y \preceq x$ luôn đúng). Ta có thể viết $x \equiv y$ nếu $x \preceq y$ và $y \preceq x$; $x \prec y$ nếu $x \preceq y$ và $y \not\preceq x$. Có mười ba thứ tự yếu trên ba phần tử $\{1, 2, 3\}$, cụ thể là
$$\begin{gathered}
1 \equiv 2 \equiv 3,\quad 1 \equiv 2 \prec 3,\quad 1 \prec 2 \equiv 3,\quad 1 \prec 2 \prec 3,\quad 1 \equiv 3 \prec 2,\quad 1 \prec 3 \prec 2, \\
2 \prec 1 \equiv 3,\quad 2 \prec 1 \prec 3,\quad 2 \equiv 3 \prec 1,\quad 2 \prec 3 \prec 1,\quad 3 \prec 1 \equiv 2,\quad 3 \prec 1 \prec 2,\quad 3 \prec 2 \prec 1.
\end{gathered}$$
  - a) Giải thích cách sinh tất cả các thứ tự yếu của $\{1, \dots, n\}$ một cách có hệ thống, dưới dạng các dãy chữ số được ngăn cách bởi các ký hiệu $\equiv$ hoặc $\prec$.
  - b) Một thứ tự yếu cũng có thể được biểu diễn dưới dạng một dãy $a_1 \dots a_n$ trong đó $a_j = k$ nếu đứng trước $j$ có $k$ dấu $\prec$. Ví dụ, mười ba thứ tự yếu trên $\{1, 2, 3\}$ lần lượt là $000$, $001$, $011$, $012$, $010$, $021$, $101$, $102$, $100$, $201$, $110$, $120$, $210$ dưới dạng này. Hãy tìm một cách đơn giản để sinh tất cả các dãy như vậy có độ dài $n$.
- **106.** $[M40]$ Liệu bài tập 105(b) có thể giải được bằng một mã kiểu Gray hay không?
- **► 107.** $[30]$ (John H. Conway, 1973.) Để chơi trò chơi bài một người "topswops" (tráo đỉnh), hãy bắt đầu bằng cách xáo một bộ gồm $n$ lá bài mang nhãn $\{1, \dots, n\}$ và đặt chúng ngửa mặt thành một chồng. Sau đó, nếu lá bài trên cùng là $k > 1$, hãy đếm lấy $k$ lá bài trên cùng theo thứ tự ngược lại rồi đặt chúng trở lại lên đỉnh chồng bài, qua đó làm thay đổi hoán vị từ $a_1 \dots a_n$ thành $a_k \dots a_1 a_{k+1} \dots a_n$. Tiếp tục cho đến khi lá bài trên cùng là $1$. Ví dụ, dãy 7 bước
$$31452 \to 41352 \to 53142 \to 24135 \to 42135 \to 31245 \to 21345 \to 12345$$
  có thể xảy ra khi $n = 5$. Dãy dài nhất có thể khi $n = 13$ là bao nhiêu?
- **108.** $[M27]$ Nếu ván chơi topswops $n$ lá bài dài nhất có độ dài $f(n)$, hãy chứng minh rằng $f(n) \le F_{n+1} - 1$.
- **109.** $[M47]$ Hãy tìm các cận trên và cận dưới tốt cho hàm topswops $f(n)$.
- **► 110.** $[25]$ Tìm tất cả các hoán vị $a_0 \dots a_9$ của $\{0, \dots, 9\}$ sao cho
$$\begin{aligned}
\{a_0, a_2, a_3, a_7\} &= \{2, 5, 7, 8\}, \qquad & \{a_1, a_4, a_5\} &= \{0, 3, 6\}, \\
\{a_1, a_3, a_7, a_8\} &= \{3, 4, 5, 7\}, \qquad & \{a_0, a_3, a_4\} &= \{0, 7, 8\}.
\end{aligned}$$
  Đồng thời đề xuất một thuật toán để giải các bài toán lớn thuộc loại này.
- **► 111.** $[M25]$ Một số cấu trúc tương tự chu trình de Bruijn định hướng theo hoán vị đã được đề xuất. Đơn giản nhất và đẹp nhất trong số này là khái niệm *chu trình hoán vị phổ quát* (universal cycle of permutations), do B. W. Jackson giới thiệu trong *Discrete Math.* **117** (1993), 141–150, tức là một chu trình gồm $n!$ chữ số sao cho mỗi hoán vị của $\{1, \dots, n\}$ xuất hiện đúng một lần dưới dạng một khối

<!-- [Vol. 4A | Book Page 355 | PDF Page 372] -->
<a id="page-355"></a>

  gồm $n - 1$ chữ số liên tiếp (với phần tử cuối cùng dư thừa bị lược bỏ). Ví dụ, $(121323)$ là một chu trình hoán vị phổ quát cho $n = 3$, và về bản chất nó là duy nhất.

  Hãy chứng minh rằng các chu trình hoán vị phổ quát tồn tại với mọi $n \ge 2$. Chu trình nhỏ nhất theo thứ tự từ điển khi $n = 4$ là gì?
- **► 112.** $[M30]$ (A. Williams, 2007.) Tiếp tục bài tập 111, hãy xây dựng các chu trình *tường minh*:
  - a) Chỉ ra rằng một chu trình hoán vị phổ quát tương đương với một chu trình Hamilton trên đồ thị Cayley với hai phần tử sinh $\rho = (1\;2\;\dots\;n{-}1)$ và $\sigma = (1\;2\;\dots\;n)$.
  - b) Chứng minh rằng bất kỳ đường đi Hamilton nào trong đồ thị đó thực chất đều là một chu trình Hamilton.
  - c) Tìm một đường đi như vậy có dạng $\sigma^2 \rho^{n-3} \alpha_1 \dots \sigma^2 \rho^{n-3} \alpha_{(n-1)!}$, $\alpha_j \in \{\rho, \sigma\}$, với $n \ge 3$.
- **113.** $[HM43]$ Có chính xác bao nhiêu chu trình phổ quát tồn tại, cho các hoán vị của $\le 9$ đối tượng?
