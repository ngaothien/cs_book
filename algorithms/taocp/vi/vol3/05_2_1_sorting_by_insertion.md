<!-- [Vol. 3 | Book Page 80 | PDF Page 91] -->
# 5.2.1. Sắp xếp bằng cách chèn

Một trong những họ kỹ thuật sắp xếp quan trọng được dựa trên phương pháp "người chơi bài bridge" đã được nhắc đến ở gần đầu Mục 5.2: Trước khi xem xét bản ghi $R_j$, chúng ta giả sử rằng các bản ghi đứng trước nó là $R_1, \ldots, R_{j-1}$ đã được sắp xếp; sau đó chúng ta chèn $R_j$ vào đúng vị trí của nó trong số các bản ghi đã được sắp xếp trước đó. Có thể có một số biến thể thú vị dựa trên chủ đề cơ bản này.

**Chèn trực tiếp (Straight insertion).** Phép sắp xếp chèn đơn giản nhất cũng là phép hiển nhiên nhất. Giả sử rằng $1 < j \le N$ và các bản ghi $R_1, \ldots, R_{j-1}$ đã được sắp xếp lại sao cho
$$K_1 \le K_2 \le \cdots \le K_{j-1}.$$
(Hãy nhớ rằng, xuyên suốt chương này, $K_j$ ký hiệu phần khóa của $R_j$.) Chúng ta lần lượt so sánh khóa mới $K_j$ với $K_{j-1}, K_{j-2}, \ldots$, cho đến khi phát hiện ra rằng $R_j$ cần được chèn vào giữa hai bản ghi $R_i$ và $R_{i+1}$; sau đó chúng ta dịch chuyển các bản ghi $R_{i+1}, \ldots, R_{j-1}$ lên một vị trí và đặt bản ghi mới vào vị trí $i + 1$. Sẽ rất thuận tiện nếu kết hợp các thao tác so sánh và di chuyển, đan xen chúng như được chỉ ra trong thuật toán sau đây; bởi vì $R_j$ "lắng xuống đúng mức của nó" nên phương pháp sắp xếp này thường được gọi là kỹ thuật *sàng* (sifting) hoặc *chìm* (sinking).

![Hình 10. Thuật toán S: Chèn trực tiếp.](../../assets/vol3/fig_5_2_1_10.png)

**Thuật toán S** (*Sắp xếp chèn trực tiếp*). Các bản ghi $R_1, \ldots, R_N$ được sắp xếp lại tại chỗ; sau khi việc sắp xếp hoàn tất, các khóa của chúng sẽ theo đúng thứ tự, $K_1 \le \cdots \le K_N$.

<!-- [Vol. 3 | Book Page 81 | PDF Page 92] -->
- **S1.** [Lặp theo $j$.] Thực hiện các bước từ S2 đến S5 với $j = 2, 3, \ldots, N$; sau đó kết thúc thuật toán.
- **S2.** [Thiết lập $i, K, R$.] Đặt $i \leftarrow j - 1$, $K \leftarrow K_j$, $R \leftarrow R_j$. (Trong các bước tiếp theo chúng ta sẽ cố gắng chèn $R$ vào đúng vị trí, bằng cách so sánh $K$ với $K_i$ theo các giá trị giảm dần của $i$.)
- **S3.** [So sánh $K : K_i$.] Nếu $K \ge K_i$, chuyển sang bước S5. (Chúng ta đã tìm thấy vị trí mong muốn cho bản ghi $R$.)
- **S4.** [Di chuyển $R_i$, giảm $i$.] Đặt $R_{i+1} \leftarrow R_i$, sau đó $i \leftarrow i - 1$. Nếu $i > 0$, quay lại bước S3. (Nếu $i = 0$, $K$ là khóa nhỏ nhất được tìm thấy cho đến lúc này, nên bản ghi $R$ thuộc về vị trí $1$.)
- **S5.** [Đưa $R$ vào $R_{i+1}$.] Đặt $R_{i+1} \leftarrow R$. $\blacksquare$

Bảng 1 cho thấy mười sáu số ví dụ của chúng ta được sắp xếp bởi Thuật toán S như thế nào. Phương pháp này cực kỳ dễ cài đặt trên máy tính; trên thực tế chương trình `MIX` sau đây là thủ tục sắp xếp đàng hoàng ngắn nhất trong cuốn sách này.

**Bảng 1**
VÍ DỤ VỀ CHÈN TRỰC TIẾP

$$\begin{array}{l}
\hline
\noalign{\smallskip}
{}_\wedge\mathtt{503:087} \\
\phantom{{}_\wedge}\mathtt{087\ \,503\underset{\wedge}{:}512} \\
{}_\wedge\mathtt{087\ \,503\ \,512:061} \\
\phantom{{}_\wedge}\mathtt{061\ \,087\ \,503\ \,512\underset{\wedge}{:}908} \\
\phantom{{}_\wedge}\mathtt{061\ \,087{}_\wedge 503\ \,512\ \,908:170} \\
\phantom{{}_\wedge}\mathtt{061\ \,087\ \,170\ \,503\ \,512{}_\wedge 908:897} \\
\phantom{{}_\wedge}\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots\cdots \\
\phantom{{}_\wedge}\mathtt{061\ \,087\ \,154\ \,170\ \,275\ \,426\ \,503\ \,509\ \,512\ \,612\ \,653\ \,677{}_\wedge 765\ \,897\ \,908:703} \\
\phantom{{}_\wedge}\mathtt{061\ \,087\ \,154\ \,170\ \,275\ \,426\ \,503\ \,509\ \,512\ \,612\ \,653\ \,677\ \,703\ \,765\ \,897\ \,908} \\
\noalign{\smallskip}
\hline
\end{array}$$

**Chương trình S** (*Sắp xếp chèn trực tiếp*). Các bản ghi cần sắp xếp nằm ở các ô nhớ từ `INPUT+1` đến `INPUT+N`; chúng được sắp xếp tại chỗ trong cùng vùng nhớ đó, trên một khóa nguyên từ. $\text{rI1} \equiv j - N$; $\text{rI2} \equiv i$; $\text{rA} \equiv R \equiv K$; giả sử rằng $N \ge 2$.

$$\begin{array}{rllcll}
01 & \texttt{START} & \texttt{ENT1 2-N} & 1 & \underline{\text{S1. Lặp theo } j.}\ j \leftarrow 2. \\
02 & \texttt{2H} & \texttt{LDA \ INPUT+N,1} & N - 1 & \underline{\text{S2. Thiết lập } i, K, R.} \\
03 & & \texttt{ENT2 N-1,1} & N - 1 & i \leftarrow j - 1. \\
04 & \texttt{3H} & \texttt{CMPA INPUT,2} & B + N - 1 - A & \underline{\text{S3. So sánh } K : K_i.} \\
05 & & \texttt{JGE \ 5F} & B + N - 1 - A & \text{Tới S5 nếu } K \ge K_i. \\
06 & \texttt{4H} & \texttt{LDX \ INPUT,2} & B & \underline{\text{S4. Di chuyển } R_i\text{, giảm } i.} \\
07 & & \texttt{STX \ INPUT+1,2} & B & R_{i+1} \leftarrow R_i. \\
08 & & \texttt{DEC2 1} & B & i \leftarrow i - 1. \\
09 & & \texttt{J2P \ 3B} & B & \text{Tới S3 nếu } i > 0. \\
10 & \texttt{5H} & \texttt{STA \ INPUT+1,2} & N - 1 & \underline{\text{S5. Đưa } R\text{ vào } R_{i+1}.} \\
11 & & \texttt{INC1 1} & N - 1 & \\
12 & & \texttt{J1NP 2B} & N - 1 & 2 \le j \le N. \quad \blacksquare
\end{array}$$

<!-- [Vol. 3 | Book Page 82 | PDF Page 93] -->
Thời gian chạy của chương trình này là $9B + 10N - 3A - 9$ đơn vị, trong đó $N$ là số lượng bản ghi được sắp xếp, $A$ là số lần $i$ giảm về không ở bước S4, và $B$ là số lần di chuyển. Rõ ràng $A$ là số lần $K_j < \min(K_1, \ldots, K_{j-1})$ với $1 < j \le N$; đại lượng này kém một đơn vị so với số lượng cực tiểu từ trái sang phải, nên $A$ tương đương với đại lượng đã được phân tích kỹ lưỡng trong Mục 1.2.10. Suy ngẫm một chút sẽ cho chúng ta thấy rằng $B$ cũng là một đại lượng quen thuộc: Số lần di chuyển ứng với $j$ cố định là số lượng nghịch thế của $K_j$, nên $B$ là tổng số nghịch thế của hoán vị $K_1 K_2 \ldots K_N$. Do đó theo các Phương trình 1.2.10–(16), 5.1.1–(12), và 5.1.1–(13), chúng ta có
$$\begin{aligned}
A &= \Bigl(\min 0, \ \text{ave } H_N - 1, \ \max N - 1, \ \text{dev } \sqrt{H_N - H_N^{(2)}}\,\Bigr); \\
B &= \Bigl(\min 0, \ \text{ave } (N^2 - N)/4, \ \max (N^2 - N)/2, \ \text{dev } \sqrt{N(N - 1)(N + 2.5)}/6\Bigr);
\end{aligned}$$
và thời gian chạy trung bình của Chương trình S, giả sử rằng các khóa đầu vào là phân biệt và được sắp thứ tự ngẫu nhiên, là $(2.25N^2 + 7.75N - 3H_N - 6)u$. Bài tập 33 giải thích cách cải thiện kết quả này một chút.

Dữ liệu ví dụ trong Bảng 1 bao gồm $16$ phần tử; có hai lần thay đổi cực tiểu từ trái sang phải, cụ thể là $\mathtt{087}$ và $\mathtt{061}$; và có $41$ nghịch thế, như chúng ta đã thấy trong mục trước. Do đó $N = 16$, $A = 2$, $B = 41$, và tổng thời gian sắp xếp là $514u$.

**Chèn nhị phân và chèn hai chiều.** Trong khi bản ghi thứ $j$ đang được xử lý trong quá trình sắp xếp chèn trực tiếp, trung bình chúng ta so sánh khóa của nó với khoảng $j/2$ khóa đã được sắp xếp trước đó; do đó tổng số phép so sánh được thực hiện lên tới khoảng $(1 + 2 + \cdots + N)/2 \approx N^2/4$, và con số này trở nên rất lớn ngay cả khi $N$ chỉ lớn vừa phải. Trong Mục 6.2.1 chúng ta sẽ nghiên cứu các kỹ thuật "tìm kiếm nhị phân", cho biết nơi cần chèn phần tử thứ $j$ chỉ sau khoảng $\lg j$ phép so sánh được lựa chọn khéo léo. Ví dụ, khi chèn bản ghi thứ $64$, chúng ta có thể bắt đầu bằng cách so sánh $K_{64}$ với $K_{32}$; nếu nó nhỏ hơn, chúng ta so sánh nó với $K_{16}$, còn nếu nó lớn hơn chúng ta so sánh nó với $K_{48}$, v.v., sao cho vị trí thích hợp để chèn $R_{64}$ sẽ được biết chỉ sau khi thực hiện sáu phép so sánh. Tổng số phép so sánh để chèn tất cả $N$ phần tử lên tới khoảng $N \lg N$, một sự cải thiện đáng kể so với $\frac{1}{4}N^2$; và Mục 6.2.1 chỉ ra rằng chương trình tương ứng không nhất thiết phải phức tạp hơn nhiều so với một chương trình chèn trực tiếp. Phương pháp này được gọi là *chèn nhị phân* (binary insertion); nó đã được John Mauchly đề cập từ rất sớm vào năm 1946, trong bài thảo luận được công bố đầu tiên về sắp xếp trên máy tính.

Khó khăn đáng tiếc của phương pháp chèn nhị phân là nó chỉ giải quyết được một nửa bài toán; sau khi chúng ta đã tìm ra nơi bản ghi $R_j$ cần được chèn vào, chúng ta vẫn cần phải di chuyển khoảng $\frac{1}{2}j$ bản ghi đã sắp xếp trước đó để lấy chỗ cho $R_j$, nên tổng thời gian chạy về bản chất vẫn tỷ lệ với $N^2$. Một số máy tính đời đầu như IBM 705 có một lệnh "nhào lộn" (tumble) tích hợp sẵn giúp thực hiện các thao tác di chuyển như vậy ở tốc độ cao, và các máy hiện đại có thể thực hiện việc di chuyển còn nhanh hơn nữa nhờ các thiết bị phần cứng gắn kèm đặc biệt; nhưng khi $N$ tăng lên, sự phụ thuộc vào $N^2$ rốt cuộc vẫn chiếm ưu thế. Ví dụ, một phân tích của H. Nagler [*CACM* **3**

<!-- [Vol. 3 | Book Page 83 | PDF Page 94] -->
(1960), 618–620] đã chỉ ra rằng chèn nhị phân không thể được khuyến nghị để sắp xếp nhiều hơn khoảng $N = 128$ bản ghi trên máy IBM 705, khi mỗi bản ghi dài $80$ ký tự, và các phân tích tương tự cũng áp dụng cho các máy khác.

Tất nhiên, một lập trình viên khéo léo có thể nghĩ ra nhiều cách khác nhau để giảm khối lượng di chuyển cần thiết; thủ thuật đầu tiên như vậy, được đề xuất vào đầu những năm 1950, được minh họa trong Bảng 2. Ở đây phần tử đầu tiên được đặt vào chính giữa một vùng đầu ra, và chỗ trống cho các phần tử tiếp theo được tạo ra bằng cách dịch chuyển sang phải hoặc sang trái, tùy theo hướng nào thuận tiện nhất. Cách này tiết kiệm được khoảng một nửa thời gian chạy của chèn nhị phân thông thường, với cái giá phải trả là một chương trình hơi phức tạp hơn một chút. Có thể sử dụng phương pháp này mà không tốn nhiều không gian hơn mức cần thiết cho $N$ bản ghi (xem bài tập 6); nhưng chúng ta sẽ không dừng lại lâu hơn ở phương pháp chèn "hai chiều" này, bởi vì những kỹ thuật thú vị hơn nhiều đã được phát triển.

**Bảng 2**
CHÈN HAI CHIỀU

$$\begin{array}{c}
\hline
\noalign{\smallskip}
\phantom{\mathtt{061\ \,087\ \,170\ \,}}{}_\wedge\mathtt{503}\phantom{\mathtt{\ \,512\ \,897\ \,908}} \\
\phantom{\mathtt{061\ \,087\ \,}}\mathtt{087\ \,503}{}_\wedge\phantom{\mathtt{512\ \,897\ \,908}} \\
\phantom{\mathtt{061\ \,087}}{}_\wedge\mathtt{087\ \,503\ \,512}\phantom{\mathtt{\ \,897\ \,908}} \\
\phantom{\mathtt{061\ \,}}\mathtt{061\ \,087\ \,503\ \,512}{}_\wedge\phantom{\mathtt{897\ \,908}} \\
\phantom{\mathtt{061\ \,}}\mathtt{061\ \,087{}_\wedge 503\ \,512\ \,908}\phantom{\mathtt{\ \,908}} \\
\phantom{\mathtt{061}}\mathtt{061\ \,087\ \,170\ \,503\ \,512{}_\wedge 908}\phantom{\mathtt{\ \,908}} \\
\phantom{\mathtt{061}}\mathtt{061\ \,087\ \,170{}_\wedge 503\ \,512\ \,897\ \,908} \\
\mathtt{061\ \,087\ \,170\ \,275\ \,503\ \,512\ \,897\ \,908} \\
\noalign{\smallskip}
\hline
\end{array}$$

**Phương pháp của Shell.** Nếu chúng ta có một thuật toán sắp xếp chỉ di chuyển các phần tử mỗi lần một vị trí, thì thời gian chạy trung bình của nó, trong trường hợp tốt nhất, sẽ tỷ lệ với $N^2$, bởi vì mỗi bản ghi phải di chuyển trung bình khoảng $\frac{1}{3}N$ vị trí trong suốt quá trình sắp xếp (xem bài tập 7). Do đó, nếu muốn tạo ra những cải tiến đáng kể so với chèn trực tiếp, chúng ta cần một cơ chế nào đó giúp các bản ghi có thể thực hiện những bước nhảy dài thay vì những bước đi ngắn.

Một phương pháp như vậy đã được Donald L. Shell đề xuất vào năm 1959 [*CACM* **2**, 7 (July 1959), 30–32], và nó được biết đến dưới tên gọi *sắp xếp Shell* (shellsort). Bảng 3 minh họa ý tưởng tổng quát đằng sau phương pháp này: Đầu tiên chúng ta chia $16$ bản ghi thành $8$ nhóm, mỗi nhóm hai bản ghi, cụ thể là $(R_1, R_9), (R_2, R_{10}), \ldots, (R_8, R_{16})$. Việc sắp xếp riêng rẽ từng nhóm bản ghi đưa chúng ta tới dòng thứ hai của Bảng 3; đây được gọi là "lượt thứ nhất" (first pass). Hãy chú ý rằng $\mathtt{154}$ đã đổi chỗ với $\mathtt{512}$; cả $\mathtt{908}$ lẫn $\mathtt{897}$ đều đã nhảy sang bên phải. Bây giờ chúng ta chia các bản ghi thành $4$ nhóm, mỗi nhóm bốn bản ghi, cụ thể là $(R_1, R_5, R_9, R_{13}), \ldots, (R_4, R_8, R_{12}, R_{16})$, và một lần nữa mỗi nhóm lại được sắp xếp riêng rẽ; "lượt thứ hai" này đưa chúng ta tới dòng 3. Lượt thứ ba sắp xếp hai nhóm, mỗi nhóm tám bản ghi, rồi lượt thứ tư hoàn tất công việc bằng cách sắp xếp tất cả $16$ bản ghi. Mỗi quá trình sắp xếp trung gian đều liên quan đến hoặc một tệp tương đối ngắn hoặc một tệp đã có thứ tự tương đối tốt, nên phương pháp chèn trực tiếp có thể được sử dụng

<!-- [Vol. 3 | Book Page 84 | PDF Page 95] -->
![Bảng 3. Sắp xếp Shell với các số gia 8, 4, 2, 1](../../assets/vol3/table_5_2_1_3.png)

cho mỗi thao tác sắp xếp đó. Bằng cách này các bản ghi có xu hướng hội tụ nhanh chóng về đích đến cuối cùng của chúng.

Sắp xếp Shell còn được biết đến với tên gọi "sắp xếp giảm dần số gia" (diminishing increment sort), bởi vì mỗi lượt được xác định bởi một số gia (increment) $h$ sao cho chúng ta sắp xếp các bản ghi cách nhau $h$ đơn vị. Dãy số gia $8, 4, 2, 1$ không phải là bất di bất dịch; thực vậy, *bất kỳ* dãy $h_{t-1}, h_{t-2}, \ldots, h_0$ nào cũng có thể được sử dụng, miễn là số gia cuối cùng $h_0$ bằng $1$. Ví dụ, Bảng 4 cho thấy cùng dữ liệu đó được sắp xếp với các số gia $7, 5, 3, 1$. Một số dãy tốt hơn nhiều so với các dãy khác; chúng ta sẽ thảo luận về việc lựa chọn các số gia ở phần sau.

**Thuật toán D** (*Sắp xếp Shell*). Các bản ghi $R_1, \ldots, R_N$ được sắp xếp lại tại chỗ; sau khi việc sắp xếp hoàn tất, các khóa của chúng sẽ theo đúng thứ tự, $K_1 \le \cdots \le K_N$. Một dãy phụ gồm các số gia $h_{t-1}, h_{t-2}, \ldots, h_0$ được sử dụng để điều khiển quá trình sắp xếp, trong đó $h_0 = 1$; việc lựa chọn thích hợp các số gia này có thể làm giảm đáng kể thời gian sắp xếp. Thuật toán này suy biến về Thuật toán S khi $t = 1$.

- **D1.** [Lặp theo $s$.] Thực hiện bước D2 với $s = t - 1, t - 2, \ldots, 0$; sau đó kết thúc thuật toán.
- **D2.** [Lặp theo $j$.] Đặt $h \leftarrow h_s$, và thực hiện các bước từ D3 đến D6 với $h < j \le N$. (Chúng ta sẽ sử dụng phương pháp chèn trực tiếp để sắp xếp các phần tử cách nhau $h$ vị trí, sao cho $K_i \le K_{i+h}$ với $1 \le i \le N - h$. Các bước từ D3 đến D6 về bản chất giống hệt với các bước từ S2 đến S5, tương ứng, trong Thuật toán S.)
- **D3.** [Thiết lập $i, K, R$.] Đặt $i \leftarrow j - h$, $K \leftarrow K_j$, $R \leftarrow R_j$.
- **D4.** [So sánh $K : K_i$.] Nếu $K \ge K_i$, chuyển sang bước D6.
- **D5.** [Di chuyển $R_i$, giảm $i$.] Đặt $R_{i+h} \leftarrow R_i$, sau đó $i \leftarrow i - h$. Nếu $i > 0$, quay lại bước D4.
- **D6.** [Đưa $R$ vào $R_{i+h}$.] Đặt $R_{i+h} \leftarrow R$. $\blacksquare$

Chương trình `MIX` tương ứng không dài hơn nhiều so với chương trình chèn trực tiếp của chúng ta. Các dòng 08–19 của đoạn mã sau đây là bản dịch trực tiếp của Chương trình S sang khuôn khổ tổng quát hơn của Thuật toán D.

**Chương trình D** (*Sắp xếp Shell*). Chúng ta giả sử rằng các số gia được lưu trong một bảng phụ, với $h_s$ nằm tại ô nhớ $\texttt{H} + s$; tất cả các số gia đều nhỏ hơn $N$. Phép gán

<!-- [Vol. 3 | Book Page 85 | PDF Page 96] -->
![Bảng 4. Sắp xếp Shell với các số gia 7, 5, 3, 1](../../assets/vol3/table_5_2_1_4.png)

thanh ghi: $\text{rI1} \equiv j - N$; $\text{rI2} \equiv i$; $\text{rA} \equiv R \equiv K$; $\text{rI3} \equiv s$; $\text{rI4} \equiv h$. Lưu ý rằng chương trình này tự sửa đổi chính nó, nhằm đạt được sự thực thi hiệu quả của vòng lặp trong.

$$\begin{array}{rllcll}
01 & \texttt{START} & \texttt{ENT3 T-1} & 1 & \underline{\text{D1. Lặp theo } s.}\ s \leftarrow t - 1. \\
02 & \texttt{1H} & \texttt{LD4 \ H,3} & T & \underline{\text{D2. Lặp theo } j.}\ h \leftarrow h_s. \\
03 & & \texttt{ENT1 INPUT,4} & T & \text{Sửa đổi địa chỉ của ba} \\
04 & & \texttt{ST1 \ 5F(0:2)} & T & \quad\text{lệnh trong vòng lặp chính.} \\
05 & & \texttt{ST1 \ 6F(0:2)} & T & \\
06 & & \texttt{ENN1 -N,4} & T & \text{rI1} \leftarrow N - h. \\
07 & & \texttt{ST1 \ 3F(0:2)} & T & \\
08 & & \texttt{ENT1 1-N,4} & T & j \leftarrow h + 1. \\
09 & \texttt{2H} & \texttt{LDA \ INPUT+N,1} & NT - S & \underline{\text{D3. Thiết lập } i, K, R.} \\
10 & \texttt{3H} & \texttt{ENT2 N-H,1} & NT - S & i \leftarrow j - h.\qquad\quad \text{[Lệnh bị sửa đổi]} \\
11 & \texttt{4H} & \texttt{CMPA INPUT,2} & B + NT - S - A & \underline{\text{D4. So sánh } K : K_i.} \\
12 & & \texttt{JGE \ 6F} & B + NT - S - A & \text{Tới D6 nếu } K \ge K_i. \\
13 & & \texttt{LDX \ INPUT,2} & B & \underline{\text{D5. Di chuyển } R_i\text{, giảm } i.} \\
14 & \texttt{5H} & \texttt{STX \ INPUT+H,2} & B & R_{i+h} \leftarrow R_i.\quad\ \ \text{[Lệnh bị sửa đổi]} \\
15 & & \texttt{DEC2 0,4} & B & i \leftarrow i - h. \\
16 & & \texttt{J2P \ 4B} & B & \text{Tới D4 nếu } i > 0. \\
17 & \texttt{6H} & \texttt{STA \ INPUT+H,2} & NT - S & \underline{\text{D6. Đưa } R\text{ vào } R_{i+h}.}\ \text{[Lệnh bị sửa đổi]} \\
18 & \texttt{7H} & \texttt{INC1 1} & NT - S & j \leftarrow j + 1. \\
19 & & \texttt{J1NP 2B} & NT - S & \text{Tới D3 nếu } j \le N. \\
20 & & \texttt{DEC3 1} & T & \\
21 & & \texttt{J3NN 1B} & T & t > s \ge 0. \quad \blacksquare
\end{array}$$

**\*Phân tích sắp xếp Shell.** Để chọn được một dãy số gia tốt $h_{t-1}, \ldots, h_0$ dùng trong Thuật toán D, chúng ta cần phân tích thời gian chạy như một hàm của các số gia đó. Điều này dẫn đến một số bài toán toán học đầy cuốn hút, hiện vẫn chưa được giải quyết hoàn toàn; chưa ai có thể xác định được dãy số gia tốt nhất có thể cho các giá trị lớn của $N$. Tuy nhiên, khá nhiều sự kiện thú vị đã được biết đến về hành vi của sắp xếp Shell, và chúng ta sẽ tóm tắt chúng tại đây; chi tiết xuất hiện trong các bài tập bên dưới. [Những độc giả không thiên về toán học nên đọc lướt qua vài trang tiếp theo, rồi tiếp tục với phần thảo luận về chèn danh sách ngay sau công thức (12).]

<!-- [Vol. 3 | Book Page 86 | PDF Page 97] -->
Các số đếm tần suất được hiển thị cùng với Chương trình D chỉ ra rằng có năm yếu tố quyết định thời gian thực thi: kích thước của tệp, $N$; số lượt (tức là số lượng các số gia), $T = t$; tổng của các số gia,
$$S = h_0 + \cdots + h_{t-1};$$
số phép so sánh, $B + NT - S - A$; và số lần di chuyển, $B$. Cũng như trong phân tích Chương trình S, $A$ về bản chất là số lượng cực tiểu từ trái sang phải gặp phải trong các thao tác sắp xếp trung gian, và $B$ là số lượng nghịch thế trong các tệp con. Yếu tố chi phối thời gian chạy là $B$, nên chúng ta sẽ dành phần lớn sự chú ý cho nó. Vì mục đích phân tích, chúng ta sẽ giả sử rằng các khóa là phân biệt và ban đầu theo thứ tự ngẫu nhiên.

Chúng ta hãy gọi thao tác của bước D2 là "sắp xếp bước $h$" ($h$-sorting), sao cho sắp xếp Shell bao gồm sắp xếp bước $h_{t-1}$, tiếp theo là sắp xếp bước $h_{t-2}$, $\ldots$, tiếp theo là sắp xếp bước $h_0$. Một tệp trong đó $K_i \le K_{i+h}$ với $1 \le i \le N - h$ sẽ được gọi là "có thứ tự bước $h$" ($h$-ordered).

Trước hết hãy xét sự tổng quát hóa đơn giản nhất của chèn trực tiếp, khi chỉ có hai số gia, $h_1 = 2$ và $h_0 = 1$. Trong trường hợp này lượt thứ hai bắt đầu với một dãy khóa có thứ tự bước $2$, $K_1 K_2 \ldots K_N$. Dễ thấy rằng số lượng hoán vị $a_1 a_2 \ldots a_n$ của $\{1, 2, \ldots, n\}$ có $a_i \le a_{i+2}$ với $1 \le i \le n - 2$ là
$$\binom{n}{\lfloor n/2 \rfloor},$$
bởi vì chúng ta thu được đúng một hoán vị có thứ tự bước $2$ ứng với mỗi cách chọn $\lfloor n/2 \rfloor$ phần tử để đặt vào các vị trí đánh số chẵn $a_2 a_4 \ldots$, trong khi $\lceil n/2 \rceil$ phần tử còn lại chiếm các vị trí đánh số lẻ. Mỗi hoán vị có thứ tự bước $2$ đều có khả năng xảy ra như nhau sau khi một tệp ngẫu nhiên đã được sắp xếp bước $2$. Số lượng nghịch thế trung bình trong số tất cả các hoán vị như vậy là bao nhiêu?

Gọi $A_n$ là tổng số nghịch thế trong tất cả các hoán vị có thứ tự bước $2$ của $\{1, 2, \ldots, n\}$. Rõ ràng $A_1 = 0$, $A_2 = 1$, $A_3 = 2$; và bằng cách xét sáu trường hợp
$$\begin{array}{cccccc}
1\,3\,2\,4 & 1\,2\,3\,4 & 1\,2\,4\,3 & 2\,1\,3\,4 & 2\,1\,4\,3 & 3\,1\,4\,2
\end{array}$$
chúng ta tìm được $A_4 = 1 + 0 + 1 + 1 + 2 + 3 = 8$. Một cách để khảo sát $A_n$ tổng quát là xét "sơ đồ lưới" được minh họa trong Hình 11 với $n = 15$. Một hoán vị có thứ tự bước $2$ của $\{1, 2, \ldots, n\}$ có thể được biểu diễn như một đường đi từ điểm góc trên bên trái $(0, 0)$ đến điểm góc dưới bên phải $(\lceil n/2 \rceil, \lfloor n/2 \rfloor)$, nếu chúng ta cho bước thứ $k$ của đường đi hướng xuống dưới hoặc sang phải, tương ứng, tùy theo việc $k$ xuất hiện ở vị trí lẻ hay vị trí chẵn trong hoán vị. Quy tắc này xác định một tương ứng một-một giữa các hoán vị có thứ tự bước $2$ và các đường đi $n$ bước từ góc này sang góc kia của sơ đồ lưới; ví dụ, đường đi được thể hiện bằng nét đậm trong Hình 11 tương ứng với hoán vị
$$2\ \,1\ \,3\ \,4\ \,6\ \,5\ \,7\ \,10\ \,8\ \,11\ \,9\ \,12\ \,14\ \,13\ \,15. \tag{1}$$
Hơn nữa, chúng ta có thể gắn "trọng số" cho các đoạn thẳng đứng của đường đi, như Hình 11 chỉ ra; một đoạn thẳng từ $(i, j)$ đến $(i + 1, j)$ nhận trọng số $|i - j|$. Nghiên cứu một chút sẽ thuyết phục độc giả rằng tổng của các trọng số này dọc theo mỗi đường đi đúng bằng số lượng nghịch thế của hoán vị tương ứng; tổng này cũng bằng số lượng

<!-- [Vol. 3 | Book Page 87 | PDF Page 98] -->
![Hình 11. Tương ứng giữa thứ tự bước 2 và các đường đi trên lưới. Các số in nghiêng là các trọng số mang lại số lượng nghịch thế trong hoán vị có thứ tự bước 2.](../../assets/vol3/fig_5_2_1_11.png)

các ô vuông được tô bóng nằm giữa đường đi đã cho và đường đi hình bậc thang được chỉ ra bởi các chấm đậm trong hình. (Xem bài tập 12.) Như vậy, chẳng hạn, (1) có $1 + 0 + 1 + 0 + 1 + 2 + 1 + 0 = 6$ nghịch thế.

Khi $a \le a'$ và $b \le b'$, số lượng đường đi phù hợp từ $(a, b)$ đến $(a', b')$ là số cách trộn $a' - a$ đoạn thẳng đứng với $b' - b$ đoạn nằm ngang, cụ thể là
$$\binom{a' - a + b' - b}{a' - a};$$
do đó số lượng hoán vị có đường đi tương ứng đi qua đoạn thẳng đứng từ $(i, j)$ đến $(i + 1, j)$ là
$$\binom{i + j}{i} \binom{n - i - j - 1}{\lfloor n/2 \rfloor - j}.$$
Nhân với trọng số tương ứng và lấy tổng trên tất cả các đoạn thẳng sẽ cho
$$\begin{aligned}
A_{2n} &= \sum_{\substack{0 \le i \le n \\ 0 \le j \le n}} |i - j| \binom{i + j}{i} \binom{2n - i - j - 1}{n - j}; \\
A_{2n+1} &= \sum_{\substack{0 \le i \le n \\ 0 \le j \le n}} |i - j| \binom{i + j}{i} \binom{2n - i - j}{n - j}.
\end{aligned} \tag{2}$$
Các dấu giá trị tuyệt đối trong các tổng này làm cho việc tính toán hơi lắt léo một chút, nhưng bài tập 14 chỉ ra rằng $A_n$ có dạng đơn giản đến ngạc nhiên là $\lfloor n/2 \rfloor 2^{n-2}$. Do đó

<!-- [Vol. 3 | Book Page 88 | PDF Page 99] -->
số lượng nghịch thế trung bình trong một hoán vị ngẫu nhiên có thứ tự bước $2$ là
$$\lfloor n/2 \rfloor 2^{n-2} \bigg/ \binom{n}{\lfloor n/2 \rfloor};$$
theo xấp xỉ Stirling, giá trị này tiệm cận với $\sqrt{\pi/128}\,n^{3/2} \approx 0.15n^{3/2}$. Số lượng nghịch thế tối đa dễ dàng thấy được là bằng
$$\binom{\lfloor n/2 \rfloor + 1}{2} \approx \frac{1}{8}n^2.$$

Sẽ rất bổ ích nếu nghiên cứu phân phối của các nghịch thế một cách kỹ lưỡng hơn, bằng cách khảo sát các hàm sinh
$$\begin{aligned}
h_1(z) &= 1, \\
h_2(z) &= 1 + z, \\
h_3(z) &= 1 + 2z, \\
h_4(z) &= 1 + 3z + z^2 + z^3, \qquad \ldots,
\end{aligned} \tag{3}$$
như trong bài tập 15. Bằng cách này chúng ta tìm thấy rằng độ lệch chuẩn cũng tỷ lệ với $n^{3/2}$, nên phân phối này không thực sự tập trung ổn định quanh giá trị trung bình.

Bây giờ chúng ta hãy xét trường hợp hai lượt tổng quát của Thuật toán D, khi các số gia là $h$ và $1$:

**Định lý H.** *Số lượng nghịch thế trung bình trong một hoán vị có thứ tự bước $h$ của $\{1, 2, \ldots, n\}$ là*
$$f(n, h) = \frac{2^{2q-1} q!\,q!}{(2q + 1)!}\left(\binom{h}{2} q(q + 1) + \binom{r}{2}(q + 1) - \frac{1}{2}\binom{h - r}{2} q\right), \tag{4}$$
*trong đó $q = \lfloor n/h \rfloor$ và $r = n \bmod h$.*

Định lý này là của Douglas H. Hunt [Khóa luận Cử nhân, Đại học Princeton (tháng 4 năm 1967)]. Lưu ý rằng khi $h \ge n$ công thức cho kết quả đúng là $f(n, h) = \frac{1}{2}\binom{n}{2}$.

*Chứng minh.* Một hoán vị có thứ tự bước $h$ chứa $r$ dãy con đã sắp xếp có độ dài $q + 1$, và $h - r$ dãy con có độ dài $q$. Mỗi nghịch thế đến từ một cặp dãy con phân biệt, và một cặp dãy con phân biệt cho trước trong một hoán vị ngẫu nhiên có thứ tự bước $h$ sẽ xác định một hoán vị ngẫu nhiên có thứ tự bước $2$. Do đó số lượng nghịch thế trung bình bằng tổng của số lượng nghịch thế trung bình giữa mỗi cặp dãy con phân biệt, cụ thể là
$$\binom{r}{2} \frac{A_{2q+2}}{\dbinom{2q + 2}{q + 1}} + r(h - r) \frac{A_{2q+1}}{\dbinom{2q + 1}{q}} + \binom{h - r}{2} \frac{A_{2q}}{\dbinom{2q}{q}} = f(n, h). \quad \blacksquare$$

**Hệ quả.** *Nếu dãy các số gia $h_{t-1}, \ldots, h_1, h_0$ thỏa mãn điều kiện*
$$h_{s+1} \bmod h_s = 0, \qquad \text{với} \qquad t - 1 > s \ge 0, \tag{5}$$

<!-- [Vol. 3 | Book Page 89 | PDF Page 100] -->
![Hình 12. Số lượng nghịch thế trung bình, f(n, h), trong một tệp có thứ tự bước h gồm n phần tử, được minh họa cho n = 64.](../../assets/vol3/fig_5_2_1_12.png)

*thì số lượng thao tác di chuyển trung bình trong Thuật toán D là*
$$\sum_{t > s \ge 0} \bigl(r_s f(q_s + 1, h_{s+1}/h_s) + (h_s - r_s) f(q_s, h_{s+1}/h_s)\bigr), \tag{6}$$
*trong đó $r_s = N \bmod h_s$, $q_s = \lfloor N/h_s \rfloor$, $h_t = N h_{t-1}$, và $f$ được định nghĩa trong (4).*

*Chứng minh.* Quá trình sắp xếp bước $h_s$ bao gồm một phép sắp xếp chèn trực tiếp trên $r_s$ tệp con có thứ tự bước $(h_{s+1}/h_s)$ với độ dài $q_s + 1$, và trên $(h_s - r_s)$ tệp con như vậy với độ dài $q_s$. Điều kiện chia hết hàm ý rằng mỗi tệp con này là một hoán vị ngẫu nhiên có thứ tự bước $(h_{s+1}/h_s)$, theo nghĩa là mỗi hoán vị có thứ tự bước $(h_{s+1}/h_s)$ đều có khả năng xảy ra như nhau, bởi vì chúng ta đang giả sử rằng đầu vào ban đầu là một hoán vị ngẫu nhiên của các phần tử phân biệt. $\blacksquare$

Điều kiện (5) trong hệ quả này luôn được thỏa mãn đối với các phép sắp xếp Shell *hai lượt*, khi các số gia là $h$ và $1$. Nếu $q = \lfloor N/h \rfloor$ và $r = N \bmod h$, đại lượng $B$ trong Chương trình D sẽ có giá trị trung bình là
$$r f(q + 1, N) + (h - r) f(q, N) + f(N, h) = \frac{r}{2}\binom{q + 1}{2} + \frac{h - r}{2}\binom{q}{2} + f(N, h).$$
Ở xấp xỉ bậc nhất, hàm $f(n, h)$ bằng $(\sqrt{\pi}/8) n^{3/2} h^{1/2}$; chẳng hạn, chúng ta có thể so sánh nó với đường cong trơn trong Hình 12 khi $n = 64$. Do đó thời gian chạy của Chương trình D hai lượt xấp xỉ tỷ lệ với
$$2N^2 / h + \sqrt{\pi N^3 h}.$$
Vì vậy lựa chọn tốt nhất cho $h$ là xấp xỉ $\sqrt[3]{16N/\pi} \approx 1.72\sqrt[3]{N}$; và với cách chọn $h$ này, chúng ta thu được thời gian chạy trung bình tỷ lệ với $N^{5/3}$.

<!-- [Vol. 3 | Book Page 90 | PDF Page 101] -->
Như vậy chúng ta có thể tạo ra một cải tiến đáng kể so với chèn trực tiếp, từ $O(N^2)$ xuống $O(N^{1.667})$, chỉ bằng cách sử dụng sắp xếp Shell với hai số gia. Rõ ràng chúng ta có thể làm tốt hơn nữa khi sử dụng nhiều số gia hơn. Bài tập 18 thảo luận cách chọn tối ưu cho $h_{t-1}, \ldots, h_0$ khi $t$ cố định và khi các $h$ bị ràng buộc bởi điều kiện chia hết; thời gian chạy giảm xuống $O(N^{1.5+\epsilon/2})$, trong đó $\epsilon = 1/(2^t - 1)$, với $N$ lớn. Chúng ta không thể phá vỡ rào cản $N^{1.5}$ bằng cách sử dụng các công thức ở trên, bởi vì lượt cuối cùng luôn đóng góp
$$f(N, h_1) \approx (\sqrt{\pi}/8) N^{3/2} h_1^{1/2}$$
nghịch thế vào tổng.

Nhưng trực giác mách bảo chúng ta rằng ta có thể làm tốt hơn nữa khi các số gia $h_t, \ldots, h_1$ *không* thỏa mãn điều kiện chia hết (5). Ví dụ, sắp xếp bước $8$ tiếp theo là sắp xếp bước $4$ rồi sắp xếp bước $2$ không cho phép bất kỳ sự tương tác nào giữa các khóa ở vị trí chẵn và vị trí lẻ; do đó lượt sắp xếp bước $1$ cuối cùng không tránh khỏi việc phải đối mặt với $\Theta(N^{3/2})$ nghịch thế, xét về trung bình. Ngược lại, sắp xếp bước $7$ tiếp theo là sắp xếp bước $5$ rồi sắp xếp bước $3$ sẽ xáo trộn mọi thứ theo cách sao cho lượt sắp xếp bước $1$ cuối cùng không thể gặp nhiều hơn $2N$ nghịch thế! (Xem bài tập 26.) Thực vậy, một hiện tượng đáng kinh ngạc đã xảy ra:

**Định lý K.** *Nếu một tệp có thứ tự bước $k$ được sắp xếp bước $h$, thì nó vẫn có thứ tự bước $k$.*

Như vậy một tệp đầu tiên được sắp xếp bước $7$, sau đó được sắp xếp bước $5$, sẽ trở thành vừa có thứ tự bước $7$ vừa có thứ tự bước $5$. Và nếu chúng ta sắp xếp bước $3$ tệp đó, kết quả sẽ có thứ tự theo cả bước $7$, bước $5$, và bước $3$. Các ví dụ về tính chất đáng chú ý này có thể được thấy trong Bảng 4 ở trang 85.

*Chứng minh.* Bài tập 20 chỉ ra rằng Định lý K là một hệ quả của sự kiện sau đây:

**Bổ đề L.** *Giả sử $m, n, r$ là các số nguyên không âm, và giả sử $(x_1, \ldots, x_{m+r})$ và $(y_1, \ldots, y_{n+r})$ là hai dãy số bất kỳ sao cho*
$$y_1 \le x_{m+1}, \qquad y_2 \le x_{m+2}, \qquad \ldots, \qquad y_r \le x_{m+r}. \tag{7}$$
*Nếu các số $x$ và các số $y$ được sắp xếp một cách độc lập, sao cho $x_1 \le \cdots \le x_{m+r}$ và $y_1 \le \cdots \le y_{n+r}$, thì các hệ thức (7) vẫn sẽ đúng.*

*Chứng minh.* Tất cả ngoại trừ $m$ phần tử của dãy $x$ đều được biết là trội hơn (nghĩa là lớn hơn hoặc bằng) một phần tử $y$ nào đó, trong đó các phần tử $x$ phân biệt trội hơn các phần tử $y$ phân biệt. Giả sử $1 \le j \le r$. Vì $x_{m+j}$ sau khi sắp xếp trội hơn $m + j$ phần tử của dãy $x$, nên nó trội hơn ít nhất $j$ phần tử của dãy $y$; do đó nó trội hơn $j$ phần tử *nhỏ nhất* của dãy $y$; suy ra $x_{m+j} \ge y_j$ sau khi sắp xếp. $\blacksquare\quad\blacksquare$

Định lý K gợi ý rằng nên sắp xếp với các số gia nguyên tố cùng nhau, nhưng nó không dẫn trực tiếp đến các ước lượng chính xác cho số lần di chuyển được thực hiện trong Thuật toán D. Hơn nữa, số lượng hoán vị của $\{1, 2, \ldots, n\}$ vừa có thứ tự bước $h$ vừa có thứ tự bước $k$ không phải lúc nào cũng là một ước số của $n!$, nên chúng ta có thể thấy rằng Định lý K chưa nói lên toàn bộ câu chuyện; một số tệp có thứ tự bước $k$ và bước $h$ thu được thường xuyên hơn các tệp khác sau khi sắp xếp bước $k$ và bước $h$. Do đó việc phân tích trường hợp trung bình của Thuật toán D cho các số gia tổng quát $h_{t-1}, \ldots, h_0$ cho đến nay vẫn làm đau đầu tất cả mọi người khi $t > 3$. Thậm chí không có một cách hiển nhiên nào để tìm ra trường hợp *xấu nhất*

<!-- [Vol. 3 | Book Page 91 | PDF Page 102] -->
khi biết $N$ và $(h_{t-1}, \ldots, h_0)$. Tuy nhiên, chúng ta có thể suy ra một số sự kiện về thời gian chạy tối đa xấp xỉ khi các số gia có những dạng nhất định:

**Định lý P.** *Thời gian chạy của Thuật toán D là $O(N^{3/2})$, khi $h_s = 2^{s+1} - 1$ với $0 \le s < t = \lfloor\lg N\rfloor$.*

*Chứng minh.* Chỉ cần chặn trên $B_s$, số lần di chuyển trong lượt $s$, sao cho $B_{t-1} + \cdots + B_0 = O(N^{3/2})$. Trong $t/2$ lượt đầu tiên, với $t > s \ge t/2$, chúng ta có thể sử dụng cận hiển nhiên $B_s = O\bigl(h_s(N/h_s)^2\bigr)$; và đối với các lượt tiếp theo chúng ta có thể sử dụng kết quả của bài tập 23, $B_s = O(N h_{s+2} h_{s+1} / h_s)$. Do đó $B_{t-1} + \cdots + B_0 = O\bigl(N(2 + 2^2 + \cdots + 2^{t/2} + 2^{t/2} + \cdots + 2)\bigr) = O(N^{3/2})$. $\blacksquare$

Định lý này là của A. A. Papernov và G. V. Stasevich, *Problemy Peredachi Informatsii* **1**, 3 (1965), 81–98. Nó đưa ra một cận trên cho thời gian chạy trong *trường hợp xấu nhất* của thuật toán, chứ không chỉ là một cận cho thời gian chạy *trung bình*. Kết quả này không hề tầm thường bởi vì thời gian chạy tối đa khi các $h$ thỏa mãn ràng buộc chia hết (5) có bậc là $N^2$; và bài tập 24 chỉ ra rằng số mũ $3/2$ không thể hạ thấp hơn được nữa.

Một cải tiến thú vị của Định lý P đã được Vaughan Pratt khám phá vào năm 1969: *Nếu các số gia được chọn là tập hợp tất cả các số có dạng $2^p 3^q$ nhỏ hơn $N$, thì thời gian chạy của Thuật toán D có bậc là $N(\log N)^2$.* Trong trường hợp này chúng ta cũng có thể thực hiện một số đơn giản hóa quan trọng đối với thuật toán; xem các bài tập 30 và 31. Tuy nhiên, ngay cả với những đơn giản hóa này, phương pháp của Pratt vẫn đòi hỏi một chi phí phụ (overhead) đáng kể bởi vì nó thực hiện khá nhiều lượt duyệt qua dữ liệu. Do đó các số gia của ông trên thực tế không thực sự sắp xếp nhanh hơn các số gia của Định lý P, trừ khi $N$ lớn đến mức thiên văn. Các dãy tốt nhất cho các giá trị $N$ trong thực tế dường như thỏa mãn $h_s \approx \rho^s$, trong đó tỷ số $\rho \approx h_{s+1}/h_s$ gần như không phụ thuộc vào $s$ nhưng có thể phụ thuộc vào $N$.

Chúng ta đã nhận thấy rằng thật không khôn ngoan nếu chọn các số gia sao cho mỗi số gia là một ước của tất cả các số gia đứng trước nó; nhưng chúng ta không nên kết luận rằng các số gia tốt nhất phải nguyên tố cùng nhau với tất cả các số gia đứng trước chúng. Thực vậy, mọi phần tử của một tệp đã được sắp xếp bước $gh$ và sắp xếp bước $gk$ với $h \perp k$ có tối đa $\frac{1}{2}(h - 1)(k - 1)$ nghịch thế khi chúng ta đang sắp xếp bước $g$. (Xem bài tập 21.) Dãy của Pratt $\{2^p 3^q\}$ giành chiến thắng khi $N \to \infty$ nhờ khai thác sự kiện này, nhưng nó tăng quá chậm để sử dụng trong thực tế.

Janet Incerpi và Robert Sedgewick [*J. Comp. Syst. Sci.* **31** (1985), 210–224; xem thêm *Lecture Notes in Comp. Sci.* **1136** (1996), 1–11] đã tìm ra một cách để có được ưu điểm của cả hai thế giới, bằng cách chỉ ra phương pháp xây dựng một dãy số gia mà $h_s \approx \rho^s$ nhưng mỗi số gia lại là ước chung lớn nhất của hai trong số các số gia đứng trước nó. Với bất kỳ số $\rho > 1$ cho trước nào, họ bắt đầu bằng cách định nghĩa một *dãy cơ sở* $a_1, a_2, \ldots$, trong đó $a_k$ là số nguyên nhỏ nhất $\ge \rho^k$ sao cho $a_j \perp a_k$ với $1 \le j < k$. Nếu $\rho = 2.5$, chẳng hạn, thì dãy cơ sở là
$$a_1, a_2, a_3, \ldots = 3, 7, 16, 41, 101, 247, 613, 1529, 3821, 9539, \ldots\,.$$
Bây giờ họ định nghĩa các số gia bằng cách đặt $h_0 = 1$ và
$$h_s = h_{s-r} a_r \qquad \text{với } \binom{r}{2} < s \le \binom{r + 1}{2}. \tag{8}$$

<!-- [Vol. 3 | Book Page 92 | PDF Page 103] -->
Như vậy dãy các số gia bắt đầu bằng
$$1;\ a_1;\ a_2, a_1 a_2;\ a_1 a_3, a_2 a_3, a_1 a_2 a_3;\ \ldots\,.$$
Ví dụ, khi $\rho = 2.5$ chúng ta nhận được
$$1, 3, 7, 21, 48, 112, 336, 861, 1968, 4592, 13776, 33936, 86961, 198768, \ldots\,.$$
Điểm mấu chốt là chúng ta có thể đảo ngược hệ thức truy hồi (8) lại:
$$h_s = h_{r+s}/a_r = h_{\binom{r}{2}} / a_{\binom{r}{2}-s} \qquad \text{với } \binom{r - 1}{2} \le s \le \binom{r}{2}. \tag{9}$$
Do đó, theo lập luận ở đoạn văn trước, số lượng nghịch thế trên mỗi phần tử khi chúng ta đang sắp xếp bước $h_0$, sắp xếp bước $h_1$, $\ldots$ tối đa là
$$b(a_2, a_1);\, b(a_3, a_2), b(a_3, a_1);\, b(a_4, a_3), b(a_4, a_2), b(a_4, a_1);\, \ldots \tag{10}$$
trong đó $b(h, k) = \frac{1}{2}(h - 1)(k - 1)$. Nếu $\rho^{t-1} \le N < \rho^t$, tổng số lần di chuyển $B$ tối đa bằng $N$ nhân với tổng của $t$ phần tử đầu tiên của dãy này. Vì vậy (xem bài tập 41) chúng ta có thể chứng minh rằng thời gian chạy trong trường hợp xấu nhất tốt hơn nhiều so với bậc $N^{1.5}$:

**Định lý I.** *Thời gian chạy cho Thuật toán D là $O(N e^{c\sqrt{\ln n}}\,)$ khi các số gia $h_s$ được định nghĩa bởi (8). Ở đây $c = \sqrt{8\ln \rho}$ và hằng số hàm ý bởi ký hiệu $O$ phụ thuộc vào $\rho$.* $\blacksquare$

Cận trên tiệm cận này không đặc biệt quan trọng khi $N \to \infty$, bởi vì dãy của Pratt còn làm tốt hơn. Điểm chính yếu của Định lý I là một dãy các số gia với tốc độ tăng trưởng thực tế $h_s \approx \rho^s$ có thể có thời gian chạy được đảm bảo là $O(N^{1+\epsilon})$ với $\epsilon > 0$ nhỏ tùy ý, khi cho trước bất kỳ giá trị $\rho > 1$ nào.

Chúng ta hãy xem xét kỹ hơn các kích thước thực tế của $N$ bằng cách nhìn vào *tổng* thời gian chạy của Chương trình D, cụ thể là $(9B + 10NT + 13T - 10S - 3A + 1)u$. Bảng 5 cho thấy thời gian chạy trung bình đối với các dãy số gia khác nhau khi $N = 8$. Đối với giá trị nhỏ này của $N$, các thao tác quản lý (bookkeeping) chiếm phần lớn nhất trong chi phí, và kết quả tốt nhất thu được khi $t = 1$; do đó với $N = 8$ chúng ta dùng chèn trực tiếp đơn giản thì tốt hơn. (Thời gian chạy trung bình của Chương trình S khi $N = 8$ chỉ là $191.85u$.) Kỳ lạ thay, thuật toán hai lượt tốt nhất lại xảy ra khi $h_1 = 6$, bởi vì một giá trị lớn của $S$ ở đây quan trọng hơn một giá trị nhỏ của $B$. Tương tự, ba số gia $3\ \,2\ \,1$ làm cực tiểu hóa số lần di chuyển trung bình, nhưng chúng không dẫn đến dãy ba lượt tốt nhất. Có lẽ cũng thú vị nếu ghi lại ở đây một số hoán vị "trường hợp xấu nhất" làm cực đại hóa số lần di chuyển, bởi vì cách xây dựng tổng quát của các hoán vị như vậy hiện vẫn chưa được biết:
$$\begin{aligned}
h_2 &= 5, & h_1 &= 3, & h_0 &= 1\text{:} & 8\ \,5\ \,2\ \,6\ \,3\ \,7\ \,4\ \,1 & \qquad (\text{$19$ lần di chuyển}) \\
h_2 &= 3, & h_1 &= 2, & h_0 &= 1\text{:} & 8\ \,3\ \,5\ \,7\ \,2\ \,4\ \,6\ \,1 & \qquad (\text{$17$ lần di chuyển})
\end{aligned}$$

<!-- [Vol. 3 | Book Page 93 | PDF Page 104] -->
**Bảng 5**
PHÂN TÍCH THUẬT TOÁN D KHI $N = 8$

$$\begin{array}{rrcrrl}
\hline
\text{Các số gia} & A_{\text{ave}} & B_{\text{ave}} & S & T & \text{Thời gian \texttt{MIX}} \\
\hline
1 & 1.718 & 14.000 & 1 & 1 & 204.85u \\
2\ \,1 & 2.667 & \phantom{0}9.657 & 3 & 2 & 235.91u \\
3\ \,1 & 2.917 & \phantom{0}9.100 & 4 & 2 & 220.15u \\
4\ \,1 & 3.083 & 10.000 & 5 & 2 & 217.75u \\
5\ \,1 & 2.601 & 10.000 & 6 & 2 & 209.20u \\
6\ \,1 & 2.135 & 10.667 & 7 & 2 & 206.60u \\
7\ \,1 & 1.718 & 12.000 & 8 & 2 & 209.85u \\
4\ \,2\ \,1 & 3.500 & \phantom{0}8.324 & 7 & 3 & 274.42u \\
5\ \,3\ \,1 & 3.301 & \phantom{0}8.167 & 9 & 3 & 253.60u \\
3\ \,2\ \,1 & 3.320 & \phantom{0}7.829 & 6 & 3 & 280.50u \\
\hline
\end{array}$$

Khi $N$ lớn lên, chúng ta có một bức tranh hơi khác một chút. Bảng 6 cho thấy số lần di chuyển xấp xỉ đối với các dãy số gia khác nhau khi $N = 1000$. Vài dòng đầu tiên thỏa mãn các ràng buộc chia hết (5), nên có thể sử dụng công thức (6) và bài tập 19; các phép thử thực nghiệm đã được sử dụng để lấy các giá trị trung bình xấp xỉ cho các trường hợp khác. Mười nghìn tệp ngẫu nhiên gồm $1000$ phần tử đã được sinh ra, và mỗi tệp đều được sắp xếp bằng từng dãy số gia. Độ lệch chuẩn của số lượng cực tiểu từ trái sang phải $A$ thường vào khoảng $15$; độ lệch chuẩn của số lần di chuyển $B$ thường vào khoảng $300$.

Một số quy luật lộ rõ trong dữ liệu này, nhưng hành vi của Thuật toán D vẫn còn rất bí ẩn. Ban đầu Shell đề xuất sử dụng các số gia $\lfloor N/2 \rfloor$, $\lfloor N/4 \rfloor$, $\lfloor N/8 \rfloor$, $\ldots$, nhưng cách này không tốt khi biểu diễn nhị phân của $N$ chứa một chuỗi dài các số không. Lazarus và Frank [*CACM* **3** (1960), 20–22] đề xuất sử dụng về cơ bản cùng dãy đó, nhưng cộng thêm $1$ khi cần thiết, để làm cho tất cả các số gia đều là số lẻ. Hibbard [*CACM* **6** (1963), 206–213] đề xuất sử dụng các số gia có dạng $2^k - 1$; Papernov và Stasevich đề xuất dạng $2^k + 1$. Các dãy tự nhiên khác được khảo sát trong Bảng 6 liên quan đến các số $(2^k - (-1)^k)/3$ và $(3^k - 1)/2$, cũng như các số Fibonacci và các dãy Incerpi–Sedgewick (8) ứng với $\rho = 2.5$ và $\rho = 2$. Các dãy kiểu Pratt $\{5^p 11^q\}$ và $\{7^p 13^q\}$ cũng được hiển thị, bởi vì chúng giữ lại được dáng điệu tiệm cận $O\bigl(N(\log N)^2\bigr)$ nhưng có chi phí phụ thấp hơn đối với $N$ nhỏ. Các ví dụ cuối cùng trong Bảng 6 đến từ một dãy khác do Sedgewick nghĩ ra, dựa trên các quy tắc gợi mở (heuristics) hơi khác một chút [*J. Algorithms* **7** (1986), 159–173]:
$$h_s = \begin{cases} 9 \cdot 2^s - 9 \cdot 2^{s/2} + 1, & \text{nếu $s$ chẵn;} \\ 8 \cdot 2^s - 6 \cdot 2^{(s+1)/2} + 1, & \text{nếu $s$ lẻ.} \end{cases} \tag{11}$$
Khi các số gia này $(h_0, h_1, h_2, \ldots) = (1, 5, 19, 41, 109, 209, \ldots)$ được sử dụng, Sedgewick đã chứng minh rằng thời gian chạy trong trường hợp xấu nhất là $O(N^{4/3})$.

Số lần di chuyển tối thiểu, khoảng $6750$, đã được quan sát thấy đối với các số gia có dạng $2^k + 1$, và cả trong dãy Incerpi–Sedgewick với $\rho = 2$. Nhưng điều quan trọng cần nhận ra là số lần di chuyển không phải là yếu tố duy nhất cần cân nhắc,

<!-- [Vol. 3 | Book Page 94 | PDF Page 105] -->
**Bảng 6**
HÀNH VI XẤP XỈ CỦA THUẬT TOÁN D KHI $N = 1000$

$$\begin{array}{r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\quad}rrr}
\hline
\multicolumn{13}{c}{\text{Các số gia}} & A_{\text{ave}} & B_{\text{ave}} & T \\
\hline
& & & & & & & & & & & & 1 & 6 & 249750 & 1 \\
& & & & & & & & & & & 17 & 1 & 65 & 41667 & 2 \\
& & & & & & & & & & 60 & 6 & 1 & 158 & 26361 & 3 \\
& & & & & & & & & 140 & 20 & 4 & 1 & 262 & 21913 & 4 \\
& & & & & & & & 256 & 64 & 16 & 4 & 1 & 362 & 20459 & 5 \\
& & & & & & & 576 & 192 & 48 & 16 & 4 & 1 & 419 & 20088 & 6 \\
& & & & & & 729 & 243 & 81 & 27 & 9 & 3 & 1 & 378 & 18533 & 7 \\
& & & 512 & 256 & 128 & 64 & 32 & 16 & 8 & 4 & 2 & 1 & 493 & 16435 & 10 \\
& & & & 500 & 250 & 125 & 62 & 31 & 15 & 7 & 3 & 1 & 516 & 7655 & 9 \\
& & & & 501 & 251 & 125 & 63 & 31 & 15 & 7 & 3 & 1 & 558 & 7370 & 9 \\
& & & & 511 & 255 & 127 & 63 & 31 & 15 & 7 & 3 & 1 & 559 & 7200 & 9 \\
& & & & & 255 & 127 & 63 & 31 & 15 & 7 & 3 & 1 & 436 & 7445 & 8 \\
& & & & & & 127 & 63 & 31 & 15 & 7 & 3 & 1 & 299 & 8170 & 7 \\
& & & & & & & 63 & 31 & 15 & 7 & 3 & 1 & 190 & 9860 & 6 \\
& & & & & & & & 31 & 15 & 7 & 3 & 1 & 114 & 13615 & 5 \\
& & & 513 & 257 & 129 & 65 & 33 & 17 & 9 & 5 & 3 & 1 & 561 & 6745 & 10 \\
& & & & 257 & 129 & 65 & 33 & 17 & 9 & 5 & 3 & 1 & 440 & 6995 & 9 \\
& & & & & 129 & 65 & 33 & 17 & 9 & 5 & 3 & 1 & 304 & 7700 & 8 \\
& & & & & & 65 & 33 & 17 & 9 & 5 & 3 & 1 & 197 & 9300 & 7 \\
& & & & & & & 33 & 17 & 9 & 5 & 3 & 1 & 122 & 12695 & 6 \\
& & & 683 & 341 & 171 & 85 & 43 & 21 & 11 & 5 & 3 & 1 & 511 & 7365 & 10 \\
& & & & 341 & 171 & 85 & 43 & 21 & 11 & 5 & 3 & 1 & 490 & 7490 & 9 \\
& & & & & & & 255 & 63 & 15 & 7 & 3 & 1 & 373 & 8620 & 6 \\
& & & & & & & 257 & 65 & 17 & 5 & 3 & 1 & 375 & 8990 & 6 \\
& & & & & & & 341 & 85 & 21 & 5 & 3 & 1 & 410 & 9345 & 6 \\
377 & 233 & 144 & 89 & 55 & 34 & 21 & 13 & 8 & 5 & 3 & 2 & 1 & 518 & 7400 & 13 \\
& 233 & 144 & 89 & 55 & 34 & 21 & 13 & 8 & 5 & 3 & 2 & 1 & 432 & 7610 & 12 \\
& & & & & & 377 & 144 & 55 & 21 & 8 & 3 & 1 & 456 & 8795 & 7 \\
& & & & & & 365 & 122 & 41 & 14 & 5 & 2 & 1 & 440 & 8085 & 7 \\
& & & & & & & 364 & 121 & 40 & 13 & 4 & 1 & 437 & 8900 & 6 \\
& & & & & & & & 121 & 40 & 13 & 4 & 1 & 268 & 9790 & 5 \\
& & & & & & 336 & 112 & 48 & 21 & 7 & 3 & 1 & 432 & 7840 & 7 \\
& & & & 306 & 170 & 90 & 45 & 18 & 10 & 5 & 2 & 1 & 465 & 6755 & 9 \\
& & & & & & & 169 & 91 & 49 & 13 & 7 & 1 & 349 & 8698 & 6 \\
& & & & & 275 & 125 & 121 & 55 & 25 & 11 & 5 & 1 & 446 & 6788 & 8 \\
& & & & & 929 & 505 & 209 & 109 & 41 & 19 & 5 & 1 & 512 & 7725 & 8 \\
& & & & & & 505 & 209 & 109 & 41 & 19 & 5 & 1 & 519 & 7790 & 7 \\
& & & & & & & 209 & 109 & 41 & 19 & 5 & 1 & 382 & 8165 & 6 \\
\hline
\end{array}$$

ngay cả khi nó chi phối thời gian chạy tiệm cận. Vì Chương trình D mất $9B + 10NT + \cdots$ đơn vị thời gian, chúng ta thấy rằng việc tiết kiệm được một lượt cũng đáng giá tương đương với việc tiết kiệm được $\frac{10}{9}N$ lần di chuyển; khi $N = 1000$ chúng ta sẵn lòng cộng thêm $1111$ lần di chuyển nếu có thể bớt được một lượt. Do đó có vẻ không khôn ngoan nếu bắt đầu với $h_{t-1}$ lớn hơn, chẳng hạn, $\frac{1}{3}N$, bởi vì một số gia lớn sẽ không làm giảm số lần di chuyển tiếp theo đủ nhiều để bù đắp cho lượt đầu tiên.

<!-- [Vol. 3 | Book Page 95 | PDF Page 106] -->
Các thử nghiệm thực nghiệm sâu rộng do M. A. Weiss tiến hành [*Comp. J.* **34** (1991), 88–91] gợi ý mạnh mẽ rằng số lần di chuyển trung bình được thực hiện bởi Thuật toán D với các số gia $2^k - 1, \ldots, 15, 7, 3, 1$ xấp xỉ tỷ lệ với $N^{5/4}$. Chính xác hơn, Weiss đã tìm thấy rằng $B_{\text{ave}} \approx 1.55 N^{5/4} - 4.48 N + O(N^{3/4})$ với $100 \le N \le 12000000$ khi các số gia này được sử dụng; độ lệch chuẩn thực nghiệm xấp xỉ $.065 N^{5/4}$. Ông cũng khám phá ra rằng dãy (11) của Sedgewick mang lại hiệu năng tiệm cận tốt hơn, $B_{\text{ave}} \approx 0.43 N^{7/6} + 18.5 N + O(N^{5/6})$. Đáng ngạc nhiên là độ lệch chuẩn đối với dãy số gia này dường như khá nhỏ, xấp xỉ cỡ $N^{3/4}$.

Bảng 7 cho thấy chi tiết điển hình về số lần di chuyển trên mỗi lượt thu được trong ba thí nghiệm ngẫu nhiên, sử dụng các số gia có dạng $2^k - 1$, $2^k + 1$, và (11). Cùng một tệp các số đã được sử dụng trong mỗi trường hợp. Tổng số lần di chuyển, $\sum_s B_s$, lên tới $346152$, $329532$, $248788$ trong ba trường hợp, vì vậy dãy (11) rõ ràng vượt trội trong ví dụ này.

**Bảng 7**
SỐ LẦN DI CHUYỂN MỖI LƯỢT: THÍ NGHIỆM VỚI $N = 20000$

$$\begin{array}{rr@{\qquad\qquad}rr@{\qquad\qquad}rr}
\hline
h_s & B_s & h_s & B_s & h_s & B_s \\
\hline
4095 & 19458 & 4097 & 19459 & 3905 & 20714 \\
2047 & 15201 & 2049 & 14852 & 2161 & 13428 \\
1023 & 16363 & 1025 & 15966 & 929 & 18206 \\
511 & 18867 & 513 & 18434 & 505 & 16444 \\
255 & 23232 & 257 & 22746 & 209 & 21405 \\
127 & 28034 & 129 & 27595 & 109 & 19605 \\
63 & 33606 & 65 & 34528 & 41 & 26604 \\
31 & 40350 & 33 & 45497 & 19 & 23441 \\
15 & 66037 & 17 & 48717 & 5 & 38941 \\
7 & 43915 & 9 & 38560 & 1 & 50000 \\
3 & 24191 & 5 & 20271 & & \\
1 & 16898 & 3 & 9448 & & \\
& & 1 & 13459 & & \\
\hline
\end{array}$$

Mặc dù Thuật toán D đang dần được hiểu rõ hơn, hơn ba thập kỷ nghiên cứu vẫn chưa tìm ra được cơ sở nào để đưa ra những khẳng định chắc chắn về việc những dãy số gia nào làm cho nó hoạt động tốt nhất. Nếu $N$ nhỏ hơn $1000$, một quy tắc đơn giản như
$$\text{\emph{Đặt $h_0 = 1$, $h_{s+1} = 3h_s + 1$, và dừng lại ở $h_{t-1}$ khi $3h_t \ge N$}} \tag{12}$$
dường như cũng tốt ngang ngửa bất kỳ quy tắc nào khác. Đối với các giá trị lớn hơn của $N$, dãy (11) của Sedgewick có thể được khuyến nghị, và cũng dừng lại ở $h_{t-1}$ khi $3h_t \ge N$.

Bài tập 43 giải thích cách loại bỏ phép kiểm tra "$i > 0$" khỏi bước D5. Thay đổi này sẽ làm cho Chương trình D chạy nhanh hơn khoảng $10\%$.

**Chèn danh sách (List insertion).** Bây giờ chúng ta hãy rời khỏi sắp xếp Shell và xem xét các loại cải tiến khác đối với chèn trực tiếp. Một trong những cách tổng quát quan trọng nhất để cải tiến một thuật toán cho trước là khảo sát kỹ lưỡng các cấu trúc dữ liệu của nó, bởi vì

<!-- [Vol. 3 | Book Page 96 | PDF Page 107] -->
việc tổ chức lại các cấu trúc dữ liệu để tránh các thao tác không cần thiết thường dẫn đến sự tiết kiệm đáng kể. Thảo luận sâu hơn về ý tưởng tổng quát này xuất hiện trong Mục 2.4, nơi một thuật toán khá phức tạp được nghiên cứu; chúng ta hãy xem nó áp dụng như thế nào cho một thuật toán rất đơn giản như chèn trực tiếp. Cấu trúc dữ liệu thích hợp nhất cho Thuật toán S là gì?

Chèn trực tiếp bao gồm hai thao tác cơ bản:
- i) quét một tệp đã có thứ tự để tìm khóa lớn nhất nhỏ hơn hoặc bằng một khóa cho trước; và
- ii) chèn một bản ghi mới vào một phần được chỉ định của tệp đã có thứ tự đó.

Tệp này hiển nhiên là một danh sách tuyến tính, và Thuật toán S xử lý danh sách này bằng cách sử dụng cấp phát tuần tự (Mục 2.2.2); do đó cần phải di chuyển khoảng một nửa số bản ghi để hoàn thành mỗi thao tác chèn. Mặt khác, chúng ta biết rằng cấp phát liên kết (Mục 2.2.3) cực kỳ lý tưởng cho việc chèn, vì chỉ cần thay đổi một vài liên kết; còn thao tác kia, quét tuần tự, thì dùng cấp phát liên kết cũng dễ tương đương như dùng cấp phát tuần tự. Chỉ cần liên kết một chiều là đủ, bởi vì chúng ta luôn quét danh sách theo cùng một hướng. Do đó chúng ta kết luận rằng cấu trúc dữ liệu đúng đắn cho chèn trực tiếp là một danh sách tuyến tính liên kết một chiều. Đồng thời cũng trở nên thuận tiện nếu sửa lại Thuật toán S sao cho danh sách được quét theo thứ tự tăng dần:

**Thuật toán L** (*Chèn danh sách*). Các bản ghi $R_1, \ldots, R_N$ được giả sử là chứa các khóa $K_1, \ldots, K_N$, cùng với các trường liên kết $L_1, \ldots, L_N$ có khả năng lưu giữ các số từ $0$ đến $N$; ngoài ra còn có thêm một trường liên kết $L_0$, nằm trong một bản ghi giả $R_0$ ở đầu tệp. Thuật toán này thiết lập các trường liên kết sao cho các bản ghi được liên kết với nhau theo thứ tự tăng dần. Như vậy, nếu $p(1)\ldots p(N)$ là hoán vị ổn định làm cho $K_{p(1)} \le \cdots \le K_{p(N)}$, thuật toán này sẽ cho kết quả
$$L_0 = p(1); \qquad L_{p(i)} = p(i + 1), \quad \text{với } 1 \le i < N; \qquad L_{p(N)} = 0. \tag{13}$$

- **L1.** [Lặp theo $j$.] Đặt $L_0 \leftarrow N$, $L_N \leftarrow 0$. (Liên kết $L_0$ đóng vai trò là "đầu" của danh sách, và $0$ đóng vai trò là một liên kết rỗng; do đó danh sách về bản chất là danh sách vòng.) Thực hiện các bước từ L2 đến L5 với $j = N - 1, N - 2, \ldots, 1$; sau đó kết thúc thuật toán.
- **L2.** [Thiết lập $p, q, K$.] Đặt $p \leftarrow L_0$, $q \leftarrow 0$, $K \leftarrow K_j$. (Trong các bước tiếp theo chúng ta sẽ chèn $R_j$ vào đúng vị trí của nó trong danh sách liên kết, bằng cách so sánh $K$ với các khóa trước đó theo thứ tự tăng dần. Các biến $p$ và $q$ đóng vai trò là các con trỏ trỏ tới vị trí hiện tại trong danh sách, với $p = L_q$ sao cho $q$ đi sau $p$ một bước.)
- **L3.** [So sánh $K : K_p$.] Nếu $K \le K_p$, chuyển sang bước L5. (Chúng ta đã tìm thấy vị trí mong muốn cho bản ghi $R$, nằm giữa $R_q$ và $R_p$ trong danh sách.)
- **L4.** [Dịch $p, q$.] Đặt $q \leftarrow p$, $p \leftarrow L_q$. Nếu $p > 0$, quay lại bước L3. (Nếu $p = 0$, $K$ là khóa lớn nhất được tìm thấy cho đến lúc này; do đó bản ghi $R$ thuộc về cuối danh sách, nằm giữa $R_q$ và $R_0$.)
- **L5.** [Chèn vào danh sách.] Đặt $L_q \leftarrow j$, $L_j \leftarrow p$. $\blacksquare$

Thuật toán này quan trọng không chỉ vì nó là một phương pháp sắp xếp đơn giản, mà còn vì nó thường xuyên xuất hiện như một phần của các thuật toán xử lý danh sách khác.

<!-- [Vol. 3 | Book Page 97 | PDF Page 108] -->
Bảng 8 cho thấy vài bước đầu tiên diễn ra khi mười sáu số ví dụ của chúng ta được sắp xếp; bài tập 32 đưa ra thiết lập liên kết cuối cùng.

**Bảng 8**
VÍ DỤ VỀ CHÈN DANH SÁCH

$$\begin{array}{r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r@{\ \ }r}
\hline
j\text{:} & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11 & 12 & 13 & 14 & 15 & 16 \\
\hline
K_j\text{:} & - & \mathtt{503} & \mathtt{087} & \mathtt{512} & \mathtt{061} & \mathtt{908} & \mathtt{170} & \mathtt{897} & \mathtt{275} & \mathtt{653} & \mathtt{426} & \mathtt{154} & \mathtt{509} & \mathtt{612} & \mathtt{677} & \mathtt{765} & \mathtt{703} \\
L_j\text{:} & 16 & - & - & - & - & - & - & - & - & - & - & - & - & - & - & - & 0 \\
L_j\text{:} & 16 & - & - & - & - & - & - & - & - & - & - & - & - & - & - & 0 & 15 \\
L_j\text{:} & 14 & - & - & - & - & - & - & - & - & - & - & - & - & - & 16 & 0 & 15 \\
\multicolumn{18}{c}{\dotfill} \\
\hline
\end{array}$$

**Chương trình L** (*Chèn danh sách*). Chúng ta giả sử rằng $K_j$ được lưu trong $\texttt{INPUT}+j\,\texttt{(0:3)}$, và $L_j$ được lưu trong $\texttt{INPUT}+j\,\texttt{(4:5)}$. $\text{rI1} \equiv j$; $\text{rI2} \equiv p$; $\text{rI3} \equiv q$; $\text{rA(0:3)} \equiv K$.

$$\begin{array}{rllcll}
01 & \texttt{KEY} & \texttt{EQU \ 0:3} & & \\
02 & \texttt{LINK} & \texttt{EQU \ 4:5} & & \\
03 & \texttt{START} & \texttt{ENT1 N} & 1 & \underline{\text{L1. Lặp theo } j.}\ j \leftarrow N. \\
04 & & \texttt{ST1 \ INPUT(LINK)} & 1 & L_0 \leftarrow N. \\
05 & & \texttt{STZ \ INPUT+N(LINK)} & 1 & L_N \leftarrow 0. \\
06 & & \texttt{JMP \ 6F} & 1 & \text{Đi tới chỗ giảm } j. \\
07 & \texttt{2H} & \texttt{LD2 \ INPUT(LINK)} & N - 1 & \underline{\text{L2. Thiết lập } p, q, K.}\ p \leftarrow L_0. \\
08 & & \texttt{ENT3 0} & N - 1 & q \leftarrow 0. \\
09 & & \texttt{LDA \ INPUT,1} & N - 1 & K \leftarrow K_j. \\
10 & \texttt{3H} & \texttt{CMPA INPUT,2(KEY)} & B + N - 1 - A & \underline{\text{L3. So sánh } K : K_p.} \\
11 & & \texttt{JLE \ 5F} & B + N - 1 - A & \text{Tới L5 nếu } K \le K_p. \\
12 & \texttt{4H} & \texttt{ENT3 0,2} & B & \underline{\text{L4. Dịch } p, q.}\ q \leftarrow p. \\
13 & & \texttt{LD2 \ INPUT,3(LINK)} & B & p \leftarrow L_q. \\
14 & & \texttt{J2P \ 3B} & B & \text{Tới L3 nếu } p > 0. \\
15 & \texttt{5H} & \texttt{ST1 \ INPUT,3(LINK)} & N - 1 & \underline{\text{L5. Chèn vào danh sách.}}\ L_q \leftarrow j. \\
16 & & \texttt{ST2 \ INPUT,1(LINK)} & N - 1 & L_j \leftarrow p. \\
17 & \texttt{6H} & \texttt{DEC1 1} & N & \\
18 & & \texttt{J1P \ 2B} & N & N > j \ge 1. \quad \blacksquare
\end{array}$$

Thời gian chạy của chương trình này là $7B + 14N - 3A - 6$ đơn vị, trong đó $N$ là độ dài của tệp, $A + 1$ là số lượng cực đại từ phải sang trái, và $B$ là số lượng nghịch thế trong hoán vị ban đầu. (Xem phần phân tích Chương trình S. Lưu ý rằng Chương trình L không sắp xếp lại các bản ghi trong bộ nhớ; việc này có thể được thực hiện như trong bài tập 5.2–12, với chi phí khoảng $20N$ đơn vị thời gian bổ sung.) Chương trình S đòi hỏi $(9B + 10N - 3A - 9)u$, và vì $B$ vào khoảng $\frac{1}{4}N^2$, chúng ta có thể thấy rằng không gian bộ nhớ phụ thêm được sử dụng cho các trường liên kết đã tiết kiệm được khoảng $22$ phần trăm thời gian thực thi. Có thể tiết kiệm thêm $22$ phần trăm nữa bằng cách lập trình cẩn thận (xem bài tập 33), nhưng thời gian chạy vẫn tỷ lệ với $N^2$.

*Để tóm tắt những gì chúng ta đã làm cho đến nay:* Chúng ta đã bắt đầu với Thuật toán S, một thuật toán sắp xếp đơn giản và tự nhiên thực hiện khoảng $\frac{1}{4}N^2$ phép so sánh và $\frac{1}{4}N^2$ lần di chuyển. Chúng ta đã cải tiến nó theo một hướng bằng cách xét chèn nhị phân, thực hiện khoảng $N \lg N$ phép so sánh và $\frac{1}{4}N^2$ lần di chuyển. Thay đổi cấu trúc

<!-- [Vol. 3 | Book Page 98 | PDF Page 109] -->
![Hình 13. Ví dụ về lược đồ chèn cây của Wheeler.](../../assets/vol3/fig_5_2_1_13.png)

dữ liệu một chút với "chèn hai chiều" giúp cắt giảm số lần di chuyển xuống còn khoảng $\frac{1}{8}N^2$. Sắp xếp Shell cắt giảm số phép so sánh và số lần di chuyển xuống còn khoảng $N^{7/6}$, với $N$ nằm trong phạm vi thực tế; khi $N \to \infty$ con số này có thể được hạ xuống cỡ $N(\log N)^2$. Một cách khác để cải tiến Thuật toán S, sử dụng cấu trúc dữ liệu liên kết, đã mang lại cho chúng ta phương pháp chèn danh sách, thực hiện khoảng $\frac{1}{4}N^2$ phép so sánh, $0$ lần di chuyển, và $2N$ lần thay đổi liên kết.

Liệu có thể kết hợp những đặc điểm tốt nhất của các phương pháp này, giảm số phép so sánh xuống cỡ $N \log N$ như trong chèn nhị phân, mà vẫn giảm được số lần di chuyển như trong chèn danh sách hay không? Câu trả lời là có, bằng cách chuyển sang cách bố trí có cấu trúc cây. Khả năng này lần đầu tiên được khám phá vào khoảng năm 1957 bởi D. J. Wheeler, người đã đề xuất sử dụng chèn hai chiều cho đến khi cần phải di chuyển một số dữ liệu; khi đó thay vì di chuyển dữ liệu, một con trỏ trỏ tới một vùng nhớ khác sẽ được chèn vào, và cùng kỹ thuật đó được áp dụng một cách đệ quy cho tất cả các phần tử cần được chèn vào vùng nhớ mới này. Phương pháp ban đầu của Wheeler [xem A. S. Douglas, *Comp. J.* **2** (1959), 5] là một sự kết hợp phức tạp giữa bộ nhớ tuần tự và bộ nhớ liên kết, với các nút có kích thước thay đổi; đối với $16$ số ví dụ của chúng ta, cây trong Hình 13 sẽ được hình thành. Một lược đồ chèn cây tương tự nhưng đơn giản hơn, sử dụng cây nhị phân, đã được C. M. Berners-Lee nghĩ ra vào khoảng năm 1958 [xem *Comp. J.* **3** (1960), 174, 184]. Vì phương pháp cây nhị phân và các tinh chỉnh của nó khá quan trọng cho cả việc tìm kiếm lẫn sắp xếp, chúng được thảo luận chi tiết trong Mục 6.2.2.

Một cách khác nữa để cải tiến chèn trực tiếp là xét việc chèn nhiều phần tử cùng một lúc. Ví dụ, nếu chúng ta có một tệp gồm $1000$ phần tử, và nếu $998$ phần tử trong số đó đã được sắp xếp, Thuật toán S sẽ thực hiện thêm hai lượt duyệt qua tệp (đầu tiên chèn $R_{999}$, sau đó chèn $R_{1000}$). Rõ ràng chúng ta có thể tiết kiệm thời gian nếu so sánh $K_{999}$ với $K_{1000}$ để xem khóa nào lớn hơn, rồi chèn *cả hai* chỉ trong một lần duyệt tệp. Một thao tác kết hợp thuộc loại này đòi hỏi khoảng $\frac{2}{3}N$ phép so sánh và di chuyển (xem bài tập 3.4.2–5), thay vì hai lượt mà mỗi lượt mất khoảng $\frac{1}{2}N$ phép so sánh và di chuyển.

Nói cách khác, nhìn chung sẽ là một ý hay nếu "gom theo lô" (batch) các thao tác đòi hỏi tìm kiếm dài, để có thể thực hiện nhiều thao tác cùng nhau. Nếu phát triển ý tưởng này tới kết luận tự nhiên của nó, chúng ta sẽ khám phá lại phương pháp sắp xếp bằng cách trộn (merging), vốn quan trọng đến mức được thảo luận riêng ở phần dưới trong Mục 5.2.4.

<!-- [Vol. 3 | Book Page 99 | PDF Page 110] -->
**Sắp xếp tính toán địa chỉ (Address calculation sorting).** Chắc hẳn đến lúc này chúng ta đã vét cạn mọi cách có thể để cải tiến phương pháp chèn trực tiếp đơn giản; nhưng hãy nhìn lại lần nữa xem! Giả sử bạn muốn sắp xếp vài chục cuốn sách trên giá sách của mình, theo thứ tự tên tác giả, khi các cuốn sách được đưa cho bạn theo thứ tự ngẫu nhiên.Một cách tự nhiên, bạn sẽ cố gắng ước lượng vị trí cuối cùng của mỗi cuốn sách khi đặt nó lên kệ, nhờ đó làm giảm số phép so sánh và số lần di chuyển mà bạn sẽ phải thực hiện. Và toàn bộ quá trình sẽ hiệu quả hơn đôi chút nếu bạn bắt đầu với không gian kệ sách rộng hơn một chút so với mức tối thiểu tuyệt đối. Phương pháp này lần đầu tiên được đề xuất cho sắp xếp trên máy tính bởi Isaac và Singleton, *JACM* **3** (1956), 169–174, và đã được phát triển thêm bởi Tarter và Kronmal, *Proc. ACM Nat'l Conf.* **21** (1966), 331–337.

Sắp xếp tính toán địa chỉ thường đòi hỏi không gian lưu trữ bổ sung tỷ lệ với $N$, hoặc là để chừa đủ chỗ trống sao cho không cần phải di chuyển quá nhiều, hoặc là để duy trì các bảng phụ nhằm tính đến những sự không đồng đều trong phân phối của các khóa. (Xem phép sắp xếp "đếm phân phối", Thuật toán 5.2D, vốn là một dạng tính toán địa chỉ.) Có lẽ chúng ta có thể tận dụng tốt nhất không gian bộ nhớ bổ sung này nếu dành nó cho các trường liên kết, giống như trong phương pháp chèn danh sách. Bằng cách này chúng ta cũng có thể tránh việc phải có các vùng riêng biệt cho đầu vào và đầu ra; mọi thứ đều có thể được thực hiện trong cùng một vùng bộ nhớ.

Những cân nhắc này gợi ý rằng chúng ta nên tổng quát hóa phương pháp chèn danh sách sao cho *nhiều* danh sách được lưu giữ, chứ không chỉ một danh sách. Mỗi danh sách được sử dụng cho những khoảng giá trị khóa nhất định. Chúng ta đưa ra giả thiết quan trọng rằng các khóa được phân phối khá đều đặn, chứ không bị "dồn cục" một cách bất thường: Tập hợp tất cả các giá trị khả dĩ của các khóa được phân hoạch thành $M$ phần, và chúng ta giả sử xác suất là $1/M$ để một khóa cho trước rơi vào một phần cho trước. Sau đó chúng ta cung cấp bộ nhớ bổ sung cho $M$ đầu danh sách (list heads), và mỗi danh sách được duy trì giống như trong chèn danh sách đơn giản.

Không cần thiết phải trình bày thuật toán quá chi tiết ở đây; phương pháp này đơn giản bắt đầu với tất cả các đầu danh sách được đặt bằng $\Lambda$. Khi mỗi phần tử mới đi vào, đầu tiên chúng ta quyết định xem khóa của nó rơi vào phần nào trong $M$ phần, sau đó chúng ta chèn nó vào danh sách tương ứng giống như trong Thuật toán L.

Để minh họa cách tiếp cận này, giả sử rằng $16$ khóa được sử dụng trong các ví dụ của chúng ta được chia thành $M = 4$ khoảng $0$–$249$, $250$–$499$, $500$–$749$, $750$–$999$. Chúng ta thu được các cấu hình sau đây khi các khóa $K_1, K_2, \ldots, K_{16}$ lần lượt được chèn vào:

$$\begin{array}{lllll}
& \text{Sau} & \text{Sau} & \text{Sau} & \text{Trạng thái} \\
& \text{$4$ phần tử:} & \text{$8$ phần tử:} & \text{$12$ phần tử:} & \text{cuối cùng:} \\[4pt]
\text{Danh sách 1:} & \mathtt{061, 087} & \mathtt{061, 087, 170} & \mathtt{061, 087, 154, 170} & \mathtt{061, 087, 154, 170} \\
\text{Danh sách 2:} & & \mathtt{275} & \mathtt{275, 426} & \mathtt{275, 426} \\
\text{Danh sách 3:} & \mathtt{503, 512} & \mathtt{503, 512} & \mathtt{503, 509, 512, 653} & \mathtt{503, 509, 512, 612, 653, 677, 703} \\
\text{Danh sách 4:} & & \mathtt{897, 908} & \mathtt{897, 908} & \mathtt{765, 897, 908}
\end{array}$$

(Chương trình M bên dưới thực ra chèn các khóa theo thứ tự ngược lại, $K_{16}, \ldots, K_2, K_1$, nhưng kết quả cuối cùng là như nhau.) Bởi vì bộ nhớ liên kết được sử dụng, các danh sách có độ dài thay đổi không gây ra vấn đề gì về cấp phát bộ nhớ. Tất cả các danh sách có thể được nối lại thành một danh sách duy nhất ở bước cuối cùng, nếu muốn (xem bài tập 35).

<!-- [Vol. 3 | Book Page 100 | PDF Page 111] -->
**Chương trình M** (*Chèn đa danh sách*). Trong chương trình này chúng ta đưa ra các giả thiết giống như trong Chương trình L, ngoại trừ việc các khóa phải là *không âm*, tức là
$$0 \le K_j < (\texttt{BYTESIZE})^3.$$
Chương trình chia khoảng này thành $\texttt{M}$ phần bằng nhau bằng cách nhân mỗi khóa với một hằng số thích hợp. Các đầu danh sách nằm ở các ô nhớ từ `HEAD+1` đến `HEAD+M`.

$$\begin{array}{rllcll}
01 & \texttt{KEY} & \texttt{EQU \ 1:3} & & \\
02 & \texttt{LINK} & \texttt{EQU \ 4:5} & & \\
03 & \texttt{START} & \texttt{ENT2 M} & 1 & \\
04 & & \texttt{STZ \ HEAD,2} & M & \texttt{HEAD}[p] \leftarrow \Lambda. \\
05 & & \texttt{DEC2 1} & M & \\
06 & & \texttt{J2P \ *-2} & M & M \ge p \ge 1. \\
07 & & \texttt{ENT1 N} & 1 & j \leftarrow N. \\
08 & \texttt{2H} & \texttt{LDA \ INPUT,1(KEY)} & N & \\
09 & & \texttt{MUL \ =M(1:3)=} & N & \text{rA} \leftarrow \lfloor M \cdot K_j / \texttt{BYTESIZE}^3 \rfloor. \\
10 & & \texttt{STA \ *+1(1:2)} & N & \\
11 & & \texttt{ENT4 0} & N & \text{rI4} \leftarrow \text{rA}. \\
12 & & \texttt{ENT3 HEAD+1-INPUT,4} & N & q \leftarrow \operatorname{LOC}(\texttt{HEAD}[\text{rA}]). \\
13 & & \texttt{LDA \ INPUT,1} & N & K \leftarrow K_j. \\
14 & & \texttt{JMP \ 4F} & N & \text{Nhảy tới chỗ đặt } p. \\
15 & \texttt{3H} & \texttt{CMPA INPUT,2(KEY)} & B + N - A & \\
16 & & \texttt{JLE \ 5F} & B + N - A & \text{Nhảy tới chỗ chèn, nếu } K \le K_p. \\
17 & & \texttt{ENT3 0,2} & B & q \leftarrow p. \\
18 & \texttt{4H} & \texttt{LD2 \ INPUT,3(LINK)} & B + N & p \leftarrow \texttt{LINK}(q). \\
19 & & \texttt{J2P \ 3B} & B + N & \text{Nhảy nếu chưa hết danh sách.} \\
20 & \texttt{5H} & \texttt{ST1 \ INPUT,3(LINK)} & N & \texttt{LINK}(q) \leftarrow \operatorname{LOC}(R_j). \\
21 & & \texttt{ST2 \ INPUT,1(LINK)} & N & \texttt{LINK}(\operatorname{LOC}(R_j)) \leftarrow p. \\
22 & \texttt{6H} & \texttt{DEC1 1} & N & \\
23 & & \texttt{J1P \ 2B} & N & N \ge j \ge 1. \quad \blacksquare
\end{array}$$

Chương trình này được viết cho $M$ tổng quát, nhưng sẽ tốt hơn nếu cố định $M$ ở một giá trị thuận tiện nào đó; ví dụ, chúng ta có thể chọn $M = \texttt{BYTESIZE}$, sao cho các đầu danh sách có thể được xóa bằng một lệnh `MOVE` duy nhất và dãy lệnh nhân ở các dòng 08–11 có thể được thay thế bằng một lệnh duy nhất `LD3 INPUT,1(1:1)`. Sự tương phản đáng chú ý nhất giữa Chương trình L và Chương trình M là sự kiện Chương trình M phải xét trường hợp một danh sách rỗng, khi không có phép so sánh nào được thực hiện.

Chúng ta tiết kiệm được bao nhiêu thời gian nhờ có $M$ danh sách? Tổng thời gian chạy của Chương trình M là $7B + 31N - 3A + 4M + 2$ đơn vị, trong đó $M$ là số lượng danh sách và $N$ là số lượng bản ghi được sắp xếp; $A$ và $B$ tương ứng đếm số lượng cực đại từ phải sang trái và số lượng nghịch thế hiện diện trong số các khóa thuộc về mỗi danh sách. (Trái ngược với các phân tích thời gian khác của mục này, phần tử ngoài cùng bên phải của một hoán vị khác rỗng được tính gộp vào trong số đếm $A$.) Chúng ta đã nghiên cứu $A$ và $B$ với $M = 1$, khi giá trị trung bình của chúng tương ứng là $H_N$ và $\frac{1}{2}\binom{N}{2}$. Theo giả thiết của chúng ta về phân phối của các khóa, xác suất để một danh sách cho trước chứa chính xác $n$ phần tử khi kết thúc việc sắp xếp là xác suất "nhị thức"
$$\binom{N}{n}\left(\frac{1}{M}\right)^n \left(1 - \frac{1}{M}\right)^{N-n}. \tag{14}$$

<!-- [Vol. 3 | Book Page 101 | PDF Page 112] -->
Do đó các giá trị trung bình của $A$ và $B$ trong trường hợp tổng quát là
$$\begin{aligned}
A_{\text{ave}} &= M \sum_n \binom{N}{n}\left(\frac{1}{M}\right)^n \left(1 - \frac{1}{M}\right)^{N-n} H_n; \tag{15} \\
B_{\text{ave}} &= M \sum_n \binom{N}{n}\left(\frac{1}{M}\right)^n \left(1 - \frac{1}{M}\right)^{N-n} \binom{n}{2} \bigg/ 2. \tag{16}
\end{aligned}$$
Sử dụng đồng nhất thức
$$\binom{N}{n}\binom{n}{2} = \binom{N}{2}\binom{N - 2}{n - 2},$$
vốn là một trường hợp riêng của Phương trình 1.2.6–(20), chúng ta có thể dễ dàng tính được tổng trong (16):
$$B_{\text{ave}} = \frac{1}{2M}\binom{N}{2}. \tag{17}$$
Và bài tập 37 suy ra độ lệch chuẩn của $B$. Nhưng tổng trong (15) thì khó hơn. Theo Định lý 1.2.7A, chúng ta có
$$\begin{aligned}
\sum_n \binom{N}{n} (M - 1)^{-n} H_n &= \left(1 - \frac{1}{M}\right)^{-N} (H_N - \ln M) + \epsilon, \\
0 < \epsilon &= \sum_{n > N} \frac{1}{n}\left(1 - \frac{1}{M}\right)^{n-N} < \frac{M - 1}{N + 1};
\end{aligned}$$
do đó
$$A_{\text{ave}} = M(H_N - \ln M) + \delta, \qquad 0 < \delta < \frac{M^2}{N + 1}\left(1 - \frac{1}{M}\right)^{N+1}. \tag{18}$$
(Công thức này hầu như vô dụng khi $M \approx N$; bài tập 40 đưa ra một phân tích chi tiết hơn về dáng điệu tiệm cận của $A_{\text{ave}}$ khi $M = N/\alpha$.)

Bằng cách kết hợp (17) và (18), chúng ta có thể suy ra tổng thời gian chạy của Chương trình M, với $M$ cố định khi $N \to \infty$:
$$\begin{aligned}
\min \quad & 31N + M + 2, \\
\text{ave} \quad & 1.75 N^2 / M + 31N - 3M H_N + 3M \ln M + 4M - 3\delta - 1.75N/M + 2, \\
\max \quad & 3.50 N^2 + 24.5N + 4M + 2.
\end{aligned} \tag{19}$$
Hãy chú ý rằng khi $M$ không quá lớn, *chúng ta đang tăng tốc thời gian trung bình lên một hệ số là $M$*; $M = 10$ sẽ sắp xếp nhanh gấp khoảng mười lần so với $M = 1$. Tuy nhiên, thời gian tối đa lớn hơn nhiều so với thời gian trung bình; điều này nhắc lại giả thiết mà chúng ta đã đưa ra về sự phân phối khá đồng đều của các khóa, bởi vì trường hợp xấu nhất xảy ra khi tất cả các bản ghi đều chất đống vào cùng một danh sách.

Nếu chúng ta đặt $M = N$, thời gian chạy trung bình của Chương trình M là xấp xỉ $34.36N$ đơn vị; khi $M = \frac{1}{2}N$ nó lớn hơn một chút, xấp xỉ $34.52N$; và khi $M = \frac{1}{10}N$ nó xấp xỉ $48.04N$. Chi phí bổ sung của chương trình phụ trợ trong bài tập 35, dùng để nối tất cả $M$ danh sách lại với nhau thành một danh sách duy nhất, làm tăng các thời gian này tương ứng lên thành $44.99N$, $41.95N$, và $52.74N$. (Lưu ý rằng

<!-- [Vol. 3 | Book Page 102 | PDF Page 113] -->
$10N$ trong số các đơn vị thời gian `MIX` này được tiêu tốn chỉ riêng cho lệnh nhân!) *Chúng ta đã đạt được một phương pháp sắp xếp có bậc $N$, chỉ cần điều kiện là các khóa được trải ra tương đối đều trên miền giá trị của chúng.*

Các cải tiến đối với phương pháp chèn đa danh sách được thảo luận trong Mục 5.2.5.

## BÀI TẬP

**1.** $[10]$ Thuật toán S có phải là một thuật toán sắp xếp ổn định không?

**2.** $[11]$ Liệu Thuật toán S có còn sắp xếp các số một cách đúng đắn hay không nếu quan hệ "$K \ge K_i$" ở bước S3 được thay bằng "$K > K_i$"?

**► 3.** $[30]$ Chương trình S có phải là chương trình sắp xếp ngắn nhất có thể được viết cho `MIX` hay không, hay còn có một chương trình ngắn hơn đạt được cùng hiệu quả đó?

**► 4.** $[M20]$ Tìm thời gian chạy tối thiểu và tối đa cho Chương trình S, như một hàm của $N$.

**► 5.** $[M27]$ Tìm hàm sinh $g_N(z) = \sum_{k \ge 0} p_{Nk} z^k$ cho tổng thời gian chạy của Chương trình S, trong đó $p_{Nk}$ là xác suất để Chương trình S mất đúng $k$ đơn vị thời gian, khi cho đầu vào là một hoán vị ngẫu nhiên của $\{1, 2, \ldots, N\}$. Đồng thời hãy tính độ lệch chuẩn của thời gian chạy, khi biết $N$.

**6.** $[23]$ Phương pháp chèn hai chiều được minh họa trong Bảng 2 dường như ngụ ý rằng có một vùng đầu ra có khả năng chứa tới $2N + 1$ bản ghi, bên cạnh vùng đầu vào chứa $N$ bản ghi. Hãy chỉ ra rằng chèn hai chiều có thể được thực hiện chỉ bằng cách sử dụng không gian vừa đủ cho $N + 1$ bản ghi, tính gộp cả đầu vào lẫn đầu ra.

**7.** $[M20]$ Nếu $a_1 a_2 \ldots a_n$ là một hoán vị ngẫu nhiên của $\{1, 2, \ldots, n\}$, thì giá trị trung bình của $|a_1 - 1| + |a_2 - 2| + \cdots + |a_n - n|$ là bao nhiêu? (Đây là $n$ lần quãng đường tịnh trung bình mà một bản ghi di chuyển trong suốt quá trình sắp xếp.)

**8.** $[10]$ Thuật toán D có phải là một thuật toán sắp xếp ổn định không?

**9.** $[20]$ Các đại lượng $A$ và $B$, cùng tổng thời gian chạy của Chương trình D, tương ứng với các Bảng 3 và 4 là bao nhiêu? Hãy thảo luận những ưu điểm tương đối của sắp xếp Shell so với chèn trực tiếp trong trường hợp này.

**► 10.** $[22]$ Nếu $K_j \ge K_{j-h}$ khi chúng ta bắt đầu bước D3, Thuật toán D chỉ định rất nhiều hành động không mang lại kết quả gì. Hãy chỉ ra cách sửa đổi Chương trình D sao cho có thể tránh được việc tính toán dư thừa này, và thảo luận những ưu điểm của một sửa đổi như vậy.

**11.** $[M10]$ Đường đi nào trên một lưới giống như của Hình 11 tương ứng với hoán vị $1\ \,2\ \,5\ \,3\ \,7\ \,4\ \,8\ \,6\ \,9\ \,11\ \,10\ \,12$?

**12.** $[M20]$ Chứng minh rằng diện tích nằm giữa một đường đi trên lưới và đường đi bậc thang (như được hiển thị trong Hình 11) bằng số lượng nghịch thế trong hoán vị có thứ tự bước $2$ tương ứng.

**► 13.** $[M16]$ Giải thích cách đặt các trọng số lên các đoạn thẳng *nằm ngang* của một lưới, thay vì các đoạn thẳng đứng, sao cho tổng của các trọng số nằm ngang trên một đường đi trên lưới bằng số lượng nghịch thế trong hoán vị có thứ tự bước $2$ tương ứng.

**14.** $[M28]$ (a) Chỉ ra rằng, trong các tổng được định nghĩa bởi Phương trình (2), chúng ta có $A_{2n+1} = 2A_{2n}$. (b) Đồng nhất thức tổng quát của bài tập 1.2.6–26 rút gọn thành
$$\sum_k \binom{2k + s}{k} z^k = \frac{1}{\sqrt{1 - 4z}}\left(\frac{1 - \sqrt{1 - 4z}}{2z}\right)^s$$
nếu chúng ta đặt $r = s$, $t = -2$. Bằng cách xét tổng $\sum_n A_{2n} z^n$, hãy chỉ ra rằng
$$A_{2n} = n \cdot 4^{n-1}.$$

<!-- [Vol. 3 | Book Page 103 | PDF Page 114] -->
**► 15.** $[HM33]$ Gọi $g_n(z)$, $\hat{g}_n(z)$, $h_n(z)$, và $\hat{h}_n(z)$ là $\sum z^{\text{tổng trọng số của đường đi}}$ lấy tổng trên tất cả các đường đi trên lưới có độ dài $2n$ từ $(0, 0)$ đến $(n, n)$, trong đó trọng số được định nghĩa như trong Hình 11, tuân theo những hạn chế nhất định đối với các đỉnh trên các đường đi: Đối với $h_n(z)$, không có hạn chế nào, nhưng đối với $g_n(z)$ đường đi phải tránh tất cả các đỉnh $(i, j)$ có $i > j$; $\hat{h}_n(z)$ và $\hat{g}_n(z)$ được định nghĩa tương tự, ngoại trừ việc tất cả các đỉnh $(i, i)$ cũng bị loại trừ, với $0 < i < n$. Như vậy
$$\begin{aligned}
g_0(z) &= 1, & g_1(z) &= z, & g_2(z) &= z^3 + z^2; & \hat{g}_1(z) &= z, & \hat{g}_2(z) &= z^3; \\
h_0(z) &= 1, & h_1(z) &= z + 1, & h_2(z) &= z^3 + z^2 + 3z + 1; \\
&& \hat{h}_1(z) &= z + 1, & \hat{h}_2(z) &= z^3 + z.
\end{aligned}$$
Hãy tìm các hệ thức truy hồi xác định các hàm này, và sử dụng các hệ thức đó để chứng minh rằng
$$h_n''(1) + h_n'(1) = \frac{7n^3 + 4n^2 + 4n}{30}\binom{2n}{n}.$$
(Do đó công thức chính xác cho phương sai của số lượng nghịch thế trong một hoán vị ngẫu nhiên có thứ tự bước $2$ của $\{1, 2, \ldots, 2n\}$ dễ dàng được tìm thấy; nó tiệm cận với $(\frac{7}{30} - \frac{\pi}{16})n^3$.)

**16.** $[M24]$ Tìm một công thức cho số lượng nghịch thế tối đa trong một hoán vị có thứ tự bước $h$ của $\{1, 2, \ldots, n\}$. Số lần di chuyển tối đa có thể có trong Thuật toán D khi các số gia thỏa mãn điều kiện chia hết (5) là bao nhiêu?

**17.** $[M21]$ Chỉ ra rằng, khi $N = 2^t$ và $h_s = 2^s$ với $t > s \ge 0$, có một hoán vị duy nhất của $\{1, 2, \ldots, n\}$ làm cực đại hóa số lượng thao tác di chuyển được thực hiện bởi Thuật toán D. Hãy tìm một cách đơn giản để mô tả hoán vị này.

**18.** $[HM24]$ Với $N$ lớn, tổng (6) có thể được ước lượng bằng
$$\frac{1}{4}\frac{N^2}{h_{t-1}} + \frac{\sqrt{\pi}}{8}\left(\frac{N^{3/2} h_{t-1}^{1/2}}{h_{t-2}} + \cdots + \frac{N^{3/2} h_1^{1/2}}{h_0}\right).$$
Những giá trị thực nào của $h_{t-1}, \ldots, h_0$ làm cực tiểu hóa biểu thức này khi $N$ và $t$ cố định và $h_0 = 1$?

**► 19.** $[M25]$ Giá trị trung bình của đại lượng $A$ trong phân tích thời gian của Chương trình D là bao nhiêu, khi các số gia thỏa mãn điều kiện chia hết (5)?

**20.** $[M22]$ Chỉ ra rằng Định lý K suy ra từ Bổ đề L.

**21.** $[M25]$ Giả sử $h$ và $k$ là các số nguyên dương nguyên tố cùng nhau, và ta nói rằng một số nguyên là *sinh được* (generable) nếu nó bằng $xh + yk$ với $x$ và $y$ là các số nguyên không âm nào đó. Hãy chỉ ra rằng $n$ là sinh được khi và chỉ khi $hk - h - k - n$ là không sinh được. (Vì $0$ là số nguyên sinh được nhỏ nhất, nên số nguyên không sinh được lớn nhất phải là $hk - h - k$. Từ đó suy ra $K_i \le K_j$ mỗi khi $j - i \ge (h - 1)(k - 1)$, trong bất kỳ tệp nào vừa có thứ tự bước $h$ vừa có thứ tự bước $k$.)

**22.** $[M30]$ Chứng minh rằng mọi số nguyên $\ge 2^s(2^s - 1)$ đều có thể được biểu diễn dưới dạng
$$a_0(2^s - 1) + a_1(2^{s+1} - 1) + a_2(2^{s+2} - 1) + \cdots,$$
trong đó các $a_j$ là các số nguyên không âm; nhưng $2^s(2^s - 1) - 1$ không thể biểu diễn được như vậy. Hơn nữa, có đúng $2^{s-1}(2^s + s - 3)$ số nguyên dương không biểu diễn được dưới dạng này.

Hãy tìm các công thức tương tự khi các đại lượng $2^k - 1$ được thay bằng $2^k + 1$ trong các biểu diễn đó.

<!-- [Vol. 3 | Book Page 104 | PDF Page 115] -->
**► 23.** $[M22]$ Chứng minh rằng nếu $h_{s+2}$ và $h_{s+1}$ nguyên tố cùng nhau, thì số lần di chuyển xảy ra trong khi Thuật toán D đang sử dụng số gia $h_s$ là $O(N h_{s+2} h_{s+1} / h_s)$. *Gợi ý:* Xem bài tập 21.

**24.** $[M42]$ Chứng minh rằng Định lý P là tốt nhất có thể, theo nghĩa là số mũ $3/2$ không thể hạ thấp hơn được nữa.

**► 25.** $[M22]$ Có bao nhiêu hoán vị của $\{1, 2, \ldots, N\}$ vừa có thứ tự bước $3$ vừa có thứ tự bước $2$? Số lượng nghịch thế tối đa trong một hoán vị như vậy là bao nhiêu? Tổng số nghịch thế trong tất cả các hoán vị như vậy là bao nhiêu?

**26.** $[M35]$ Liệu một tệp gồm $N$ phần tử có thể có nhiều hơn $N$ nghịch thế hay không nếu nó có thứ tự bước $3$, bước $5$, và bước $7$? Hãy ước lượng số lượng nghịch thế tối đa khi $N$ lớn.

**27.** $[M41]$ (Bjorn Poonen.) (a) Chứng minh rằng tồn tại một hằng số $c$ sao cho nếu $m$ số gia trong các số gia $h_s$ của Thuật toán D nhỏ hơn $N/2$, thì thời gian chạy là $\Omega(N^{1+c/\sqrt{m}})$ trong trường hợp xấu nhất. (b) Do đó thời gian chạy trong trường hợp xấu nhất là $\Omega\bigl(N(\log N / \log\log N)^2\bigr)$ đối với mọi dãy số gia.

**28.** $[15]$ Dãy số gia nào được hiển thị trong Bảng 6 là tốt nhất xét trên quan điểm của Chương trình D, khi tính đến tổng thời gian chạy trung bình?

**29.** $[40]$ Với $N = 1000$ và các giá trị khác nhau của $t$, hãy tìm các giá trị thực nghiệm của $h_{t-1}, \ldots, h_1, h_0$ sao cho số lần di chuyển trung bình, $B_{\text{ave}}$, nhỏ nhất có thể.

**30.** $[M23]$ (V. Pratt.) Nếu tập hợp các số gia trong sắp xếp Shell là $\{2^p 3^q \mid 2^p 3^q < N\}$, hãy chỉ ra rằng số lượt xấp xỉ bằng $\frac{1}{2}(\log_2 N)(\log_3 N)$, và số lần di chuyển trên mỗi lượt tối đa là $N/2$. Trên thực tế, nếu $K_{j-h} > K_j$ ở bất kỳ lượt nào, chúng ta sẽ luôn có $K_{j-3h}, K_{j-2h} \le K_j < K_{j-h} \le K_{j+h}, K_{j+2h}$; vì vậy chúng ta có thể chỉ đơn giản đổi chỗ $K_{j-h}$ và $K_j$ rồi tăng $j$ thêm $2h$, tiết kiệm được hai trong số các phép so sánh của Thuật toán D. *Gợi ý:* Xem bài tập 25.

**► 31.** $[25]$ Hãy viết một chương trình `MIX` cho thuật toán sắp xếp của Pratt (bài tập 30). Biểu diễn thời gian chạy của nó theo các đại lượng $A, B, S, T, N$ tương tự như các đại lượng trong Chương trình D.

**32.** $[10]$ Nội dung cuối cùng của $L_0 L_1 \ldots L_{16}$ sẽ là gì nếu phép sắp xếp chèn danh sách trong Bảng 8 được thực hiện cho đến khi hoàn tất?

**► 33.** $[25]$ Tìm một cách cải tiến Chương trình L sao cho thời gian chạy của nó bị chi phối bởi $5B$ thay vì $7B$, trong đó $B$ là số lượng nghịch thế. Hãy thảo luận các cải tiến tương ứng đối với Chương trình S.

**34.** $[M10]$ Kiểm chứng công thức (14).

**35.** $[21]$ Hãy viết một chương trình `MIX` nối tiếp sau Chương trình M, sao cho tất cả các danh sách được kết hợp lại thành một danh sách duy nhất. Chương trình của bạn cần thiết lập các trường `LINK` giống hệt như chúng sẽ được thiết lập bởi Chương trình L.

**36.** $[18]$ Giả sử rằng kích thước byte của `MIX` là $100$, và mười sáu khóa ví dụ trong Bảng 8 thực chất là $503000, 087000, 512000, \ldots, 703000$. Hãy xác định thời gian chạy của hai Chương trình L và M trên dữ liệu này, khi $M = 4$.

**37.** $[M25]$ Gọi $g_n(z)$ là hàm sinh xác suất cho số nghịch thế trong một hoán vị ngẫu nhiên của $n$ đối tượng, Phương trình 5.1.1–(11). Gọi $g_{NM}(z)$ là hàm sinh tương ứng cho đại lượng $B$ trong Chương trình M. Chỉ ra rằng
$$\sum_{N \ge 0} g_{NM}(z) \frac{M^N w^N}{N!} = \left(\sum_{n \ge 0} g_n(z) \frac{w^n}{n!}\right)^M,$$
và sử dụng công thức này để suy ra phương sai của $B$.

<!-- [Vol. 3 | Book Page 105 | PDF Page 116] -->
**38.** $[HM23]$ (R. M. Karp.) Giả sử $F(x)$ là một hàm phân phối của một phân phối xác suất, với $F(0) = 0$ và $F(1) = 1$. Giả sử các khóa $K_1, K_2, \ldots, K_N$ được chọn ngẫu nhiên một cách độc lập từ phân phối này, và $M = cN$, trong đó $c$ là hằng số và $N \to \infty$, hãy chứng minh rằng thời gian chạy của Chương trình M là $O(N)$ khi $F$ đủ trơn. (Một khóa $K$ được chèn vào danh sách $j$ khi $\lfloor MK \rfloor = j - 1$; điều này xảy ra với xác suất $F(j/M) - F\bigl((j - 1)/M\bigr)$. Trong phần văn bản chính chỉ xét trường hợp $F(x) = x$, $0 \le x \le 1$.)

**39.** $[HM16]$ Nếu một chương trình chạy trong xấp xỉ $A/M + B$ đơn vị thời gian và sử dụng $C + M$ ô nhớ trong bộ nhớ, thì cách chọn $M$ nào làm cực tiểu hóa tích $\text{thời gian} \times \text{không gian}$?

**► 40.** $[HM24]$ Tìm giá trị tiệm cận của số lượng trung bình các cực đại từ phải sang trái xuất hiện trong chèn đa danh sách, Phương trình (15), khi $M = N/\alpha$ với $\alpha$ cố định khi $N \to \infty$. Hãy thực hiện khai triển đến sai số tuyệt đối $O(N^{-1})$, biểu diễn câu trả lời của bạn theo hàm *tích phân mũ* (exponential integral) $E_1(z) = \int_z^\infty e^{-t}\,dt/t$.

**41.** $[HM26]$ (a) Chứng minh rằng tổng của $\binom{k}{2}$ phần tử đầu tiên của (10) là $O(\rho^{2k})$. (b) Bây giờ hãy chứng minh Định lý I.

**42.** $[HM43]$ Phân tích hành vi trung bình của sắp xếp Shell khi có $t = 3$ số gia $h$, $g$, và $1$, giả sử rằng $h \perp g$. Lượt đầu tiên, sắp xếp bước $h$, hiển nhiên thực hiện tổng cộng $\frac{1}{4}N^2/h + O(N)$ lần di chuyển.
- a) Chứng minh rằng lượt thứ hai, sắp xếp bước $g$, thực hiện $\frac{\sqrt{\pi}}{8}(\sqrt{h} - 1/\sqrt{h}\,)N/g + O(hN)$ lần di chuyển.
- b) Chứng minh rằng lượt thứ ba, sắp xếp bước $1$, thực hiện $\psi(h, g)N + O(g^3 h^2)$ lần di chuyển, trong đó
$$\psi(h, g) = \frac{1}{2} \sum_{d=1}^{g-1} \sum_j \binom{h - 1}{j} \left(\frac{d}{g}\right)^j \left(1 - \frac{d}{g}\right)^{h-1-j} \left|\,j - \left\lfloor\frac{hd}{g}\right\rfloor\,\right|.$$

**► 43.** $[25]$ Bài tập 33 sử dụng một phần tử lính canh (sentinel) để tăng tốc Thuật toán S, bằng cách làm cho phép kiểm tra "$i > 0$" trở nên không cần thiết ở bước S4. Thủ thuật này không áp dụng được cho Thuật toán D. Tuy nhiên, hãy chỉ ra rằng có một cách dễ dàng để tránh việc kiểm tra "$i > 0$" ở bước D5, nhờ đó tăng tốc vòng lặp trong của sắp xếp Shell.

**44.** $[M25]$ Nếu $\pi = a_1 \ldots a_n$ và $\pi' = a_1' \ldots a_n'$ là các hoán vị của $\{1, \ldots, n\}$, ta nói rằng $\pi \le \pi'$ nếu phần tử lớn thứ $i$ của $\{a_1, \ldots, a_j\}$ nhỏ hơn hoặc bằng phần tử lớn thứ $i$ của $\{a_1', \ldots, a_j'\}$, với $1 \le i \le j \le n$. (Nói cách khác, $\pi \le \pi'$ nếu kết quả sắp xếp chèn trực tiếp của $\pi$ nhỏ hơn hoặc bằng theo từng thành phần so với kết quả sắp xếp chèn trực tiếp của $\pi'$ sau khi $j$ phần tử đầu tiên đã được chèn vào, với mọi $j$.)
- a) Nếu $\pi$ nằm phía trên $\pi'$ theo nghĩa của bài tập 5.1.1–12, liệu có suy ra được rằng $\pi \le \pi'$ hay không?
- b) Nếu $\pi \le \pi'$, liệu có suy ra được rằng $\pi^R \ge \pi'^R$ hay không?
- c) Nếu $\pi \le \pi'$, liệu có suy ra được rằng $\pi$ nằm phía trên $\pi'$ hay không?
