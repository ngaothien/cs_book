<!-- [Vol. 3 | Book Page 458 | PDF Page 469] -->
<a id="page-458"></a>

# 6.2.3. Cây cân bằng (Balanced Trees)

Thuật toán chèn cây mà chúng ta vừa học sẽ tạo ra những cây tìm kiếm tốt khi dữ liệu đầu vào là ngẫu nhiên, nhưng vẫn còn đó khả năng đáng phiền toái là một cây suy biến sẽ xuất hiện. Có lẽ chúng ta có thể nghĩ ra một thuật toán giữ cho cây luôn tối ưu ở mọi thời điểm; nhưng đáng tiếc là điều đó dường như rất khó khăn. Một ý tưởng khác là theo dõi tổng độ dài đường đi, và tổ chức lại toàn bộ cây bất cứ khi nào độ dài đường đi của nó vượt quá, chẳng hạn, $5N\lg N$. Nhưng một cách tiếp cận như vậy có thể đòi hỏi khoảng $\sqrt{N/2}$ lần tổ chức lại trong quá trình cây đang được xây dựng.

<!-- [Vol. 3 | Book Page 459 | PDF Page 470] -->
<a id="page-459"></a>

Một lời giải rất đẹp mắt cho bài toán duy trì một cây tìm kiếm tốt đã được khám phá vào năm 1962 bởi hai nhà toán học người Nga, G. M. Adelson-Velsky và E. M. Landis [*Doklady Akademii͡a Nauk SSSR* **146** (1962), 263–266; bản dịch tiếng Anh trong *Soviet Math.* **3**, 1259–1263]. Phương pháp của họ chỉ đòi hỏi thêm hai bit mỗi nút, và không bao giờ sử dụng quá $O(\log N)$ thao tác để tìm kiếm trên cây hoặc để chèn một mục. Thực tế, chúng ta sẽ thấy rằng cách tiếp cận của họ còn dẫn tới một kỹ thuật tổng quát rất tốt để biểu diễn *các danh sách tuyến tính* (*linear lists*) tùy ý có độ dài $N$, sao cho mỗi thao tác sau đây đều có thể được thực hiện chỉ trong $O(\log N)$ đơn vị thời gian:
- i) Tìm một mục có khóa cho trước.
- ii) Tìm mục thứ $k$, khi biết $k$.
- iii) Chèn một mục vào một vị trí được chỉ định.
- iv) Xóa một mục được chỉ định.

Nếu chúng ta sử dụng cấp phát tuần tự cho danh sách tuyến tính, các thao tác (i) và (ii) sẽ hiệu quả nhưng các thao tác (iii) và (iv) tốn cỡ $N$ bước; mặt khác, nếu sử dụng cấp phát liên kết, các thao tác (iii) và (iv) sẽ hiệu quả nhưng các thao tác (i) và (ii) lại tốn cỡ $N$ bước. Một biểu diễn dạng cây của các danh sách tuyến tính có thể thực hiện *cả bốn* thao tác trong $O(\log N)$ bước. Và người ta cũng có thể thực hiện các thao tác tiêu chuẩn khác với hiệu quả tương đương, sao cho, chẳng hạn, chúng ta có thể ghép nối (*concatenate*) một danh sách gồm $M$ phần tử với một danh sách gồm $N$ phần tử trong $O(\log(M + N))$ bước.

Phương pháp để đạt được tất cả những điều này liên quan đến cấu trúc mà chúng ta sẽ gọi là *cây cân bằng* (*balanced trees*). (Nhiều tác giả cũng gọi chúng là *cây AVL*, trong đó AV là viết tắt của Adelson-Velsky và L là viết tắt của Landis.) Đoạn văn trên nghe giống như một lời quảng cáo cho cây cân bằng, khiến chúng có vẻ như một thứ thuốc tiên vạn năng làm cho mọi dạng biểu diễn dữ liệu khác trở nên lỗi thời; nhưng tất nhiên chúng ta nên có một thái độ cân bằng đối với cây cân bằng! Trong những ứng dụng không liên quan đến cả bốn thao tác ở trên, chúng ta có thể xoay xở được với chi phí phụ trội ít hơn đáng kể và việc lập trình đơn giản hơn. Hơn nữa, cây cân bằng không mang lại lợi thế nào trừ phi $N$ đủ lớn; chẳng hạn, nếu chúng ta có một phương pháp hiệu quả tốn $64\lg N$ đơn vị thời gian và một phương pháp kém hiệu quả tốn $2N$ đơn vị thời gian, chúng ta nên dùng phương pháp kém hiệu quả trừ phi $N$ lớn hơn 256. Mặt khác, $N$ cũng không nên quá lớn; cây cân bằng chủ yếu thích hợp cho việc lưu trữ dữ liệu *nội* (*internal*), và chúng ta sẽ nghiên cứu các phương pháp tốt hơn cho các tệp truy cập trực tiếp ở bộ nhớ ngoài trong Mục 6.2.4. Vì bộ nhớ trong dường như ngày càng lớn hơn theo thời gian, nên cây cân bằng đang ngày càng trở nên quan trọng hơn.

*Chiều cao* (*height*) của một cây được định nghĩa là mức lớn nhất của nó, tức độ dài của đường đi dài nhất từ gốc tới một nút ngoài. Một cây nhị phân được gọi là *cân bằng* (*balanced*) nếu chiều cao của cây con bên trái của mọi nút không bao giờ chênh lệch quá $\pm 1$ so với chiều cao của cây con bên phải của nó. Hình 20 hiển thị một cây cân bằng có 17 nút trong và chiều cao 5; *hệ số cân bằng* (*balance factor*) bên trong mỗi nút được hiển thị là $+$, $\bullet$, hoặc $-$ tùy theo chiều cao cây con phải trừ đi chiều cao cây con trái bằng $+1$, $0$, hay $-1$. Cây Fibonacci trong Hình 8 (Mục 6.2.1) là một cây nhị phân cân bằng khác có chiều cao 5, nhưng chỉ có 12 nút trong; hầu hết các hệ số cân bằng trong cây đó

<!-- [Vol. 3 | Book Page 460 | PDF Page 471] -->
<a id="page-460"></a>

![Hình 20. Một cây nhị phân cân bằng.](../../assets/vol3/fig_06_20_balanced_binary_tree.png)

đều bằng $-1$. Cây hoàng đạo trong Hình 10 (Mục 6.2.2) *không* cân bằng, bởi vì ràng buộc về chiều cao trên các cây con bị vi phạm ở cả hai nút `AQUARIUS` và `GEMINI`.

Định nghĩa về sự cân bằng này thể hiện một sự thỏa hiệp giữa các cây nhị phân *tối ưu* (với tất cả các nút ngoài bắt buộc phải nằm trên hai mức kề nhau) và các cây nhị phân *tùy ý* (không bị ràng buộc). Do đó một câu hỏi tự nhiên đặt ra là một cây cân bằng có thể cách mức tối ưu bao xa. Câu trả lời là các đường đi tìm kiếm của nó sẽ không bao giờ dài hơn quá 45 phần trăm so với mức tối ưu:

**Định lý A** (Adelson-Velsky và Landis). *Chiều cao của một cây cân bằng có $N$ nút trong luôn nằm giữa $\lg(N + 1)$ và $1.4404\lg(N + 2) - 0.3277$.*

*Chứng minh.* Một cây nhị phân có chiều cao $h$ hiển nhiên không thể có nhiều hơn $2^h$ nút ngoài; vì vậy $N + 1 \le 2^h$, tức là $h \ge \lceil \lg(N + 1) \rceil$ trong bất kỳ cây nhị phân nào.

Để tìm giá trị lớn nhất của $h$, chúng ta hãy lật ngược bài toán lại và hỏi về số nút ít nhất có thể trong một cây cân bằng có chiều cao $h$. Gọi $T_h$ là một cây như vậy với ít nút nhất có thể; khi đó một trong các cây con của nút gốc, giả sử cây con bên trái, có chiều cao $h - 1$, và cây con kia có chiều cao $h - 1$ hoặc $h - 2$. Vì chúng ta muốn $T_h$ có số nút ít nhất, ta có thể giả sử rằng cây con bên trái của nút gốc là $T_{h-1}$, và cây con bên phải là $T_{h-2}$. Lập luận này chỉ ra rằng *cây Fibonacci* bậc $h + 1$ có số nút ít nhất có thể trong số tất cả các cây cân bằng khả dĩ có chiều cao $h$. (Xem định nghĩa về cây Fibonacci trong Mục 6.2.1.) Như vậy
$$N \ge F_{h+2} - 1 > \phi^{h+2}/\sqrt{5} - 2,$$
và kết quả đã phát biểu suy ra giống như trong hệ quả của Định lý 4.5.3F. $\blacksquare$

Chứng minh của định lý này chỉ ra rằng một phép tìm kiếm trong một cây cân bằng sẽ đòi hỏi nhiều hơn 25 phép so sánh chỉ khi cây đó chứa ít nhất $F_{28} - 1 = 317{,}810$ nút.

Bây giờ hãy xét xem chuyện gì xảy ra khi một nút mới được chèn vào một cây cân bằng bằng phép chèn cây (Thuật toán 6.2.2T). Trong Hình 20, cây sẽ vẫn cân bằng nếu nút mới thế vào chỗ của $\boxed{4}$, $\boxed{5}$, $\boxed{6}$, $\boxed{7}$, $\boxed{10}$, hoặc $\boxed{13}$, nhưng

<!-- [Vol. 3 | Book Page 461 | PDF Page 472] -->
<a id="page-461"></a>

sẽ cần một số điều chỉnh nếu nút mới rơi vào những chỗ khác. Vấn đề nảy sinh khi chúng ta có một nút mang hệ số cân bằng $+1$ mà cây con bên phải của nó lại cao thêm sau phép chèn; hoặc, một cách đối ngẫu, nếu hệ số cân bằng là $-1$ và cây con bên trái cao thêm. Không khó để thấy rằng rắc rối chỉ nảy sinh trong hai trường hợp:

![Trường hợp 1 và 2 trước khi tái cân bằng (1)](../../assets/vol3/fig_06_2_3_eq01_cases_before.png)

(Hai trường hợp khác giống hệt về bản chất sẽ xảy ra nếu chúng ta lấy đối xứng gương các sơ đồ này, đổi chỗ trái và phải.) Trong các sơ đồ này, các hình chữ nhật lớn $\alpha$, $\beta$, $\gamma$, $\delta$ biểu diễn các cây con có chiều cao tương ứng được ghi rõ. Trường hợp 1 xảy ra khi một phần tử mới vừa làm tăng chiều cao cây con bên phải của nút $B$ từ $h$ lên $h + 1$, và Trường hợp 2 xảy ra khi phần tử mới làm tăng chiều cao cây con bên trái của $B$. Trong trường hợp thứ hai, ta có hoặc $h = 0$ (sao cho bản thân $X$ là nút mới), hoặc nút $X$ có hai cây con có chiều cao tương ứng là $(h - 1, h)$ hoặc $(h, h - 1)$.

Những phép biến đổi đơn giản sẽ khôi phục lại sự cân bằng trong cả hai trường hợp này, đồng thời vẫn bảo toàn thứ tự đối xứng của các nút trong cây:

![Trường hợp 1 và 2 sau khi tái cân bằng (2)](../../assets/vol3/fig_06_2_3_eq02_cases_after.png)

Trong Trường hợp 1, chúng ta chỉ việc "quay" (*rotate*) cây sang trái, gắn $\beta$ vào $A$ thay vì $B$. Phép biến đổi này giống như việc áp dụng luật kết hợp cho một công thức đại số, thay thế $\alpha(\beta\gamma)$ bằng $(\alpha\beta)\gamma$. Trong Trường hợp 2, chúng ta sử dụng một phép quay kép (*double rotation*), đầu tiên quay $(X, B)$ sang phải, sau đó quay $(A, X)$ sang trái. Trong cả hai trường hợp, chỉ có một vài liên kết của cây cần được thay đổi. Hơn nữa, các cây mới có chiều cao $h + 2$, bằng đúng chiều cao vốn có trước khi chèn; do đó phần còn lại của cây (nếu có) vốn nằm phía trên nút $A$ luôn giữ được sự cân bằng.

Ví dụ, nếu chúng ta chèn một nút mới vào vị trí $\boxed{17}$ của Hình 20, ta sẽ thu được cây cân bằng hiển thị trong Hình 21, sau một phép quay đơn (Trường hợp 1). Lưu ý rằng một vài hệ số cân bằng đã thay đổi.

Các chi tiết của thủ tục chèn này có thể được triển khai theo nhiều cách. Thoạt nhìn, một ngăn xếp phụ trợ có vẻ là cần thiết nhằm theo dõi xem những nút nào sẽ bị ảnh hưởng, nhưng thuật toán sau đây tăng thêm được tốc độ bằng cách

<!-- [Vol. 3 | Book Page 462 | PDF Page 473] -->
<a id="page-462"></a>

![Hình 21. Cây của Hình 20, được tái cân bằng sau khi chèn một khóa mới R.](../../assets/vol3/fig_06_21_balanced_tree_rebalanced.png)

khai thác thực tế là hệ số cân bằng của nút $B$ trong (1) vốn bằng không trước khi chèn.

**Thuật toán A** (*Tìm kiếm và chèn trên cây cân bằng*). Cho một bảng gồm các bản ghi tạo thành một cây nhị phân cân bằng như mô tả ở trên, thuật toán này tìm kiếm một đối số cho trước $K$. Nếu $K$ không có trong bảng, một nút mới chứa $K$ sẽ được chèn vào cây tại vị trí thích hợp và cây được tái cân bằng nếu cần thiết.

Các nút của cây được giả sử là chứa các trường `KEY`, `LLINK`, và `RLINK` như trong Thuật toán 6.2.2T. Chúng ta cũng có một trường mới
$$\text{B(P)} = \text{hệ số cân bằng của }\text{NODE(P)},$$
tức chiều cao của cây con bên phải trừ đi chiều cao của cây con bên trái; trường này luôn chứa hoặc $+1$, $0$, hoặc $-1$. Một nút tiêu đề (*header node*) đặc biệt cũng xuất hiện ở đỉnh của cây, tại vị trí `HEAD`; giá trị của `RLINK(HEAD)` là một con trỏ trỏ tới gốc của cây, và `LLINK(HEAD)` được dùng để theo dõi tổng chiều cao của cây. (Việc biết chiều cao không thực sự cần thiết cho thuật toán này, nhưng nó hữu ích trong thủ tục ghép nối được thảo luận ở dưới.) Chúng ta giả sử rằng cây *khác rỗng*, tức là $\text{RLINK(HEAD)} \ne \Lambda$.

Để thuận tiện trong việc mô tả, thuật toán sử dụng ký hiệu `LINK(a,P)` làm từ đồng nghĩa cho `LLINK(P)` nếu $a = -1$, và cho `RLINK(P)` nếu $a = +1$.

- **A1.** [Khởi tạo.] Đặt $\text{T} \leftarrow \text{HEAD}$, $\text{S} \leftarrow \text{P} \leftarrow \text{RLINK(HEAD)}$. (Biến con trỏ `P` sẽ di chuyển xuống dọc theo cây; `S` sẽ trỏ tới nơi có thể cần tái cân bằng, và `T` luôn trỏ tới nút cha của `S`.)
- **A2.** [So sánh.] Nếu $K < \text{KEY(P)}$, chuyển sang A3; nếu $K > \text{KEY(P)}$, chuyển sang A4; và nếu $K = \text{KEY(P)}$, phép tìm kiếm kết thúc thành công.
- **A3.** [Đi sang trái.] Đặt $\text{Q} \leftarrow \text{LLINK(P)}$. Nếu $\text{Q} = \Lambda$, đặt $\text{Q} \Leftarrow \text{AVAIL}$ và $\text{LLINK(P)} \leftarrow \text{Q}$ rồi chuyển sang bước A5. Ngược lại, nếu $\text{B(Q)} \ne 0$, đặt $\text{T} \leftarrow \text{P}$ và $\text{S} \leftarrow \text{Q}$. Cuối cùng đặt $\text{P} \leftarrow \text{Q}$ và quay lại bước A2.
- **A4.** [Đi sang phải.] Đặt $\text{Q} \leftarrow \text{RLINK(P)}$. Nếu $\text{Q} = \Lambda$, đặt $\text{Q} \Leftarrow \text{AVAIL}$ và $\text{RLINK(P)} \leftarrow \text{Q}$ rồi chuyển sang bước A5. Ngược lại, nếu $\text{B(Q)} \ne 0$, đặt $\text{T} \leftarrow \text{P}$ và $\text{S} \leftarrow \text{Q}$. Cuối cùng đặt

<!-- [Vol. 3 | Book Page 463 | PDF Page 474] -->
<a id="page-463"></a>

![Hình 22. Tìm kiếm và chèn trên cây cân bằng.](../../assets/vol3/fig_06_22_balanced_tree_flowchart.png)

$\text{P} \leftarrow \text{Q}$ và quay lại bước A2. (Phần cuối của bước này có thể được gộp chung với phần cuối của bước A3.)
- **A5.** [Chèn.] (Chúng ta vừa liên kết một nút mới, `NODE(Q)`, vào cây, và các trường của nó cần được khởi tạo.) Đặt $\text{KEY(Q)} \leftarrow K$, $\text{LLINK(Q)} \leftarrow \text{RLINK(Q)} \leftarrow \Lambda$, và $\text{B(Q)} \leftarrow 0$.
- **A6.** [Điều chỉnh các hệ số cân bằng.] (Bây giờ các hệ số cân bằng trên các nút nằm giữa `S` và `Q` cần được đổi từ không thành $\pm 1$.) Nếu $K < \text{KEY(S)}$ đặt $a \leftarrow -1$, ngược lại đặt $a \leftarrow +1$. Sau đó đặt $\text{R} \leftarrow \text{P} \leftarrow \text{LINK}(a, \text{S})$, và lặp đi lặp lại các thao tác sau đây không hoặc nhiều lần cho đến khi $\text{P} = \text{Q}$: Nếu $K < \text{KEY(P)}$ đặt $\text{B(P)} \leftarrow -1$ và $\text{P} \leftarrow \text{LLINK(P)}$; nếu $K > \text{KEY(P)}$, đặt $\text{B(P)} \leftarrow +1$ và $\text{P} \leftarrow \text{RLINK(P)}$. (Nếu $K = \text{KEY(P)}$, thì $\text{P} = \text{Q}$ và chúng ta tiến tới bước tiếp theo.)
- **A7.** [Thao tác cân bằng.] Một số trường hợp giờ đây phát sinh:
  - i) Nếu $\text{B(S)} = 0$ (cây đã cao thêm), đặt $\text{B(S)} \leftarrow a$, $\text{LLINK(HEAD)} \leftarrow \text{LLINK(HEAD)} + 1$, và kết thúc thuật toán.
  - ii) Nếu $\text{B(S)} = -a$ (cây đã trở nên cân bằng hơn), đặt $\text{B(S)} \leftarrow 0$ và kết thúc thuật toán.
  - iii) Nếu $\text{B(S)} = a$ (cây đã bị mất cân bằng), chuyển sang bước A8 nếu $\text{B(R)} = a$, sang A9 nếu $\text{B(R)} = -a$.
  (Trường hợp (iii) tương ứng với các tình huống được mô tả trong (1) khi $a = +1$; `S` và `R` lần lượt trỏ tới hai nút $A$ và $B$, còn `LINK(-a,S)` trỏ tới $\alpha$, v.v.)

<!-- [Vol. 3 | Book Page 464 | PDF Page 475] -->
<a id="page-464"></a>

- **A8.** [Phép quay đơn.] Đặt $\text{P} \leftarrow \text{R}$, $\text{LINK}(a, \text{S}) \leftarrow \text{LINK}(-a, \text{R})$, $\text{LINK}(-a, \text{R}) \leftarrow \text{S}$, $\text{B(S)} \leftarrow \text{B(R)} \leftarrow 0$. Chuyển sang A10.
- **A9.** [Phép quay kép.] Đặt $\text{P} \leftarrow \text{LINK}(-a, \text{R})$, $\text{LINK}(-a, \text{R}) \leftarrow \text{LINK}(a, \text{P})$, $\text{LINK}(a, \text{P}) \leftarrow \text{R}$, $\text{LINK}(a, \text{S}) \leftarrow \text{LINK}(-a, \text{P})$, $\text{LINK}(-a, \text{P}) \leftarrow \text{S}$. Bây giờ đặt
$$(\text{B(S)}, \text{B(R)}) \leftarrow \begin{cases}
(-a, 0), & \text{nếu } \text{B(P)} = \phantom{+}a; \\
(\phantom{+}0, 0), & \text{nếu } \text{B(P)} = \phantom{+}0; \\
(\phantom{+}0, a), & \text{nếu } \text{B(P)} = -a;
\end{cases} \tag{3}$$
rồi sau đó đặt $\text{B(P)} \leftarrow 0$.
- **A10.** [Bước hoàn thiện.] (Chúng ta đã hoàn tất phép biến đổi tái cân bằng, đưa (1) về (2), với `P` trỏ tới gốc cây con mới và `T` trỏ tới nút cha của gốc cây con cũ `S`.) Nếu $\text{S} = \text{RLINK(T)}$ thì đặt $\text{RLINK(T)} \leftarrow \text{P}$, ngược lại đặt $\text{LLINK(T)} \leftarrow \text{P}$. $\blacksquare$

Thuật toán này khá dài, nhưng nó chia thành ba phần đơn giản: Các bước A1–A4 thực hiện việc tìm kiếm, các bước A5–A7 chèn một nút mới, và các bước A8–A10 tái cân bằng cây nếu cần thiết. Về cơ bản, cùng phương pháp đó có thể được sử dụng nếu cây là *cây xâu chỉ* (*threaded tree* — xem bài tập 6.2.2–2), bởi vì thao tác cân bằng không bao giờ cần thực hiện những thay đổi khó khăn đối với các liên kết chỉ (*thread links*).

Chúng ta biết rằng thuật toán tốn khoảng $C \log N$ đơn vị thời gian với hằng số $C$ nào đó, nhưng điều quan trọng là biết giá trị xấp xỉ của $C$ để ta có thể nói được $N$ cần lớn đến mức nào thì cây cân bằng mới bõ công phức tạp. Cài đặt MIX sau đây cung cấp một số góc nhìn sâu sắc về câu hỏi này.

**Chương trình A** (*Tìm kiếm và chèn trên cây cân bằng*). Chương trình cho Thuật toán A này sử dụng các nút cây có dạng
$$\begin{array}{|c|c|c|}
\hline
\ \ \texttt{B}\ \  & \ \texttt{LLINK}\  & \ \texttt{RLINK}\  \\
\hline
\multicolumn{3}{|c|}{\texttt{KEY}} \\
\hline
\end{array}\;; \tag{4}$$
$\text{rA} \equiv K$, $\text{rI1} \equiv \text{P}$, $\text{rI2} \equiv \text{Q}$, $\text{rI3} \equiv \text{R}$, $\text{rI4} \equiv \text{S}$, $\text{rI5} \equiv \text{T}$. Đoạn mã cho các bước A7–A9 được nhân đôi để giá trị của $a$ xuất hiện một cách ngầm định (chứ không tường minh) trong chương trình.

```mixal
01 B     EQU  0:1
02 LLINK EQU  2:3
03 RLINK EQU  4:5
04 START LDA  K              1          A1. Khởi tạo.
05       ENT5 HEAD           1          T <- HEAD.
06       LD2  0,5(RLINK)     1          Q <- RLINK(HEAD).
07       JMP  2F             1          Tới A2 với S <- P <- Q.
08 4H    LD2  0,1(RLINK)     C2         A4. Đi sang phải. Q <- RLINK(P).
09       J2Z  5F             C2         Tới A5 nếu Q = Lambda.
10 1H    LDX  0,2(B)         C - 1      rX <- B(Q).
11       JXZ  *+3            C - 1      Nhảy nếu B(Q) = 0.
12       ENT5 0,1            D - 1      T <- P.
```

<!-- [Vol. 3 | Book Page 465 | PDF Page 476] -->
<a id="page-465"></a>

```mixal
13 2H    ENT4 0,2            D          S <- Q.
14       ENT1 0,2            C          P <- Q.
15       CMPA 1,1            C          A2. So sánh.
16       JG   4B             C          Tới A4 nếu K > KEY(P).
17       JE   SUCCESS        C1         Thoát nếu K = KEY(P).
18       LD2  0,1(LLINK)     C1 - S     A3. Đi sang trái. Q <- LLINK(P).
19       J2NZ 1B             C1 - S     Nhảy nếu Q != Lambda.
20 5H    LD2  AVAIL          1 - S      A5. Chèn.
21       J2Z  OVERFLOW       1 - S
22       LDX  0,2(RLINK)     1 - S
23       STX  AVAIL          1 - S      Q <= AVAIL.
24       STA  1,2            1 - S      KEY(Q) <- K.
25       STZ  0,2            1 - S      LLINK(Q) <- RLINK(Q) <- Lambda.
26       JL   1F             1 - S      Có phải K < KEY(P)?
27       ST2  0,1(RLINK)     A          RLINK(P) <- Q.
28       JMP  *+2            A
29 1H    ST2  0,1(LLINK)     1 - S - A  LLINK(P) <- Q.
30 6H    CMPA 1,4            1 - S      A6. Điều chỉnh các hệ số cân bằng.
31       JL   *+3            1 - S      Nhảy nếu K < KEY(S).
32       LD3  0,4(RLINK)     E          R <- RLINK(S).
33       JMP  *+2            E
34       LD3  0,4(LLINK)     1 - S - E  R <- LLINK(S).
35       ENT1 0,3            1 - S      P <- R.
36       ENTX -1             1 - S      rX <- -1.
37       JMP  1F             1 - S      Tới vòng lặp so sánh.
38 4H    JE   7F             F2+1-S     Tới A7 nếu K = KEY(P).
39       STX  0,1(1:1)       F2         B(P) <- +1 (trước đó là +0).
40       LD1  0,1(RLINK)     F2         P <- RLINK(P).
41 1H    CMPA 1,1            F + 1 - S
42       JGE  4B             F + 1 - S  Nhảy nếu K >= KEY(P).
43       STX  0,1(B)         F1         B(P) <- -1.
44       LD1  0,1(LLINK)     F1         P <- LLINK(P).
45       JMP  1B             F1         Tới vòng lặp so sánh.
46 7H    LD2  0,4(B)         1 - S      A7. Thao tác cân bằng. rI2 <- B(S).
47       STZ  0,4(B)         1 - S      B(S) <- 0.
48       CMPA 1,4            1 - S
49       JG   A7R            1 - S      Tới thường trình a = +1 nếu K > KEY(S).
50 A7L   J2P  DONE           U1         Thoát nếu rI2 = -a.
51       J2Z  7F             G1 + J1    Nhảy nếu B(S) vốn bằng không.
52       ENT1 0,3            G1         P <- R.
53       LD2  0,3(B)         G1         rI2 <- B(R).
54       J2N  A8L            G1         Tới A8 nếu rI2 = a.
55 A9L   LD1  0,3(RLINK)     H1         A9. Phép quay kép.
56       LDX  0,1(LLINK)     H1         LINK(a,P <- LINK(-a,R))
57       STX  0,3(RLINK)     H1           -> LINK(-a,R).
58       ST3  0,1(LLINK)     H1         LINK(a,P) <- R.
59       LD2  0,1(B)         H1         rI2 <- B(P).
60       LDX  T1,2           H1         -a, 0 hoặc 0
61       STX  0,4(B)         H1           -> B(S).
```

<!-- [Vol. 3 | Book Page 466 | PDF Page 477] -->
<a id="page-466"></a>

```mixal
62       LDX  T2,2           H1         0, 0, hoặc a
63       STX  0,3(B)         H1           -> B(R).
64 A8L   LDX  0,1(RLINK)     G1         A8. Phép quay đơn.
65       STX  0,4(LLINK)     G1         LINK(a,S) <- LINK(-a,P).
66       ST4  0,1(RLINK)     G1         LINK(-a,P) <- S.
67       JMP  8F             G1         Nhập vào cùng nhánh kia.
68 A7R   J2N  DONE           U2         Thoát nếu rI2 = -a.
69       J2Z  6F             G2 + J2    Nhảy nếu B(S) vốn bằng không.
70       ENT1 0,3            G2         P <- R.
71       LD2  0,3(B)         G2         rI2 <- B(R).
72       J2P  A8R            G2         Tới A8 nếu rI2 = a.
73 A9R   LD1  0,3(LLINK)     H2         A9. Phép quay kép.
74       LDX  0,1(RLINK)     H2         LINK(a,P <- LINK(-a,R))
75       STX  0,3(LLINK)     H2           -> LINK(-a,R).
76       ST3  0,1(RLINK)     H2         LINK(a,P) <- R.
77       LD2  0,1(B)         H2         rI2 <- B(P).
78       LDX  T2,2           H2         -a, 0 hoặc 0
79       STX  0,4(B)         H2           -> B(S).
80       LDX  T1,2           H2         0, 0, hoặc a
81       STX  0,3(B)         H2           -> B(R).
82 A8R   LDX  0,1(LLINK)     G2         A8. Phép quay đơn.
83       STX  0,4(RLINK)     G2         LINK(a,S) <- LINK(-a,P).
84       ST4  0,1(LLINK)     G2         LINK(-a,P) <- S.
85 8H    STZ  0,1(B)         G          B(P) <- 0.
86 A10   CMP4 0,5(RLINK)     G          A10. Bước hoàn thiện.
87       JNE  *+3            G          Nhảy nếu RLINK(T) != S.
88       ST1  0,5(RLINK)     G3         RLINK(T) <- P.
89       JMP  DONE           G3         Thoát.
90       ST1  0,5(LLINK)     G4         LLINK(T) <- P.
91       JMP  DONE           G4         Thoát.
92       CON  +1
93 T1    CON  0                         Bảng cho (3).
94 T2    CON  0
95       CON  -1
96 6H    ENTX +1             J2         rX <- +1.
97 7H    STX  0,4(B)         J          B(S) <- a.
98       LDX  HEAD(LLINK)    J          LLINK(HEAD)
99       INCX 1              J            + 1
100      STX  HEAD(LLINK)    J            -> LLINK(HEAD).
101 DONE EQU  *              1 - S      Hoàn tất phép chèn.  ◼
```

**Phân tích phép chèn trên cây cân bằng.** [Độc giả không chuyên toán xin vui lòng bỏ qua để chuyển tới (10).] Để tính toán thời gian chạy của Thuật toán A, chúng ta muốn biết câu trả lời cho các câu hỏi sau đây:
- Có bao nhiêu phép so sánh được thực hiện trong quá trình tìm kiếm?
- Hai nút `S` và `Q` sẽ cách nhau bao xa? (Nói cách khác, cần bao nhiêu sự điều chỉnh ở bước A6?)
- Chúng ta cần thực hiện phép quay đơn hoặc phép quay kép thường xuyên đến mức nào?

<!-- [Vol. 3 | Book Page 467 | PDF Page 478] -->
<a id="page-467"></a>

Không khó để suy ra các cận trên cho thời gian chạy trong trường hợp xấu nhất bằng cách sử dụng Định lý A, nhưng tất nhiên trong thực tế chúng ta muốn biết dáng điệu trung bình. Cho đến nay vẫn chưa có phép xác định lý thuyết nào về dáng điệu trung bình được hoàn tất thành công, bởi vì thuật toán có vẻ khá phức tạp, nhưng một số kết quả lý thuyết và thực nghiệm thú vị đã thu được.

Trước hết, chúng ta có thể hỏi về số lượng $B_{nh}$ các cây nhị phân cân bằng có $n$ nút trong và chiều cao $h$. Không khó để tính hàm sinh $B_h(z) = \sum_{n \ge 0} B_{nh} z^n$ cho các giá trị $h$ nhỏ, từ các hệ thức
$$B_0(z) = 1, \qquad B_1(z) = z, \qquad B_{h+1}(z) = z B_h(z)\bigl(B_h(z) + 2B_{h-1}(z)\bigr). \tag{5}$$
(Xem bài tập 6.) Như vậy
$$\begin{aligned}
B_2(z) &= 2z^2 + z^3, \\
B_3(z) &= \phantom{2z^2 + z^3 + {}} 4z^4 + 6z^5 + 4z^6 + z^7, \\
B_4(z) &= \phantom{2z^2 + z^3 + 4z^4 + 6z^5 + 4z^6 + {}} 16z^7 + 32z^8 + 44z^9 + \cdots + 8z^{14} + z^{15},
\end{aligned}$$
và tổng quát $B_h(z)$ có dạng
$$2^{F_{h+1}-1} z^{F_{h+2}-1} + 2^{F_{h+1}-2} L_{h-1} z^{F_{h+2}} + \text{các số hạng phức tạp} + 2^{h-1} z^{2^h-2} + z^{2^h-1} \tag{6}$$
với $h \ge 3$, trong đó $L_k = F_{k+1} + F_{k-1}$. (Công thức này tổng quát hóa Định lý A.) Tổng số cây cân bằng có chiều cao $h$ là $B_h = B_h(1)$, thỏa mãn hệ thức truy hồi
$$B_0 = B_1 = 1, \qquad B_{h+1} = B_h^2 + 2B_h B_{h-1}, \tag{7}$$
sao cho $B_2 = 3$, $B_3 = 3 \cdot 5$, $B_4 = 3^2 \cdot 5 \cdot 7$, $B_5 = 3^3 \cdot 5^2 \cdot 7 \cdot 23$; và, một cách tổng quát,
$$B_h = A_0^{F_h} A_1^{F_{h-1}} \ldots A_{h-1}^{F_1} A_h^{F_0}, \tag{8}$$
trong đó $A_0 = 1$, $A_1 = 3$, $A_2 = 5$, $A_3 = 7$, $A_4 = 23$, $A_5 = 347$, $\ldots$, $A_h = A_{h-1} B_{h-2} + 2$. Hai dãy $B_h$ và $A_h$ tăng rất nhanh; thực tế, chúng tăng *hàm mũ kép* (*doubly exponential*): Bài tập 7 chỉ ra rằng tồn tại một số thực $\theta \approx 1.43687$ sao cho
$$B_h = \lfloor \theta^{2^h} \rfloor - \lfloor \theta^{2^{h-1}} \rfloor + \lfloor \theta^{2^{h-2}} \rfloor - \cdots + (-1)^h \lfloor \theta^{2^0} \rfloor. \tag{9}$$
Nếu chúng ta coi mỗi cây trong số $B_h$ cây đều có khả năng xảy ra ngang nhau, bài tập 8 chỉ ra rằng số nút trung bình trong một cây có chiều cao $h$ là
$$B'_h(1)/B_h(1) \approx (0.70118) 2^h - 1. \tag{10}$$
Điều này cho thấy chiều cao của một cây cân bằng có $N$ nút thường nằm gần $\log_2 N$ hơn nhiều so với $\log_\phi N$.

Đáng tiếc là những kết quả này không thực sự liên quan nhiều đến Thuật toán A, bởi vì cơ chế của thuật toán đó làm cho một số cây có xác suất xảy ra cao hơn đáng kể so với những cây khác. Ví dụ, hãy xét trường hợp $N = 7$, nơi có 17 cây cân bằng khả dĩ. Có $7! = 5040$ thứ tự khả dĩ mà theo đó bảy khóa

<!-- [Vol. 3 | Book Page 468 | PDF Page 479] -->
<a id="page-468"></a>

có thể được chèn vào, và cây "đầy đủ" cân bằng hoàn hảo

![Cây cân bằng đầy đủ (11)](../../assets/vol3/fig_06_2_3_eq11_complete_tree.png)

thu được 2160 lần. Ngược lại, cây Fibonacci

![Cây Fibonacci (12)](../../assets/vol3/fig_06_2_3_eq12_fibonacci_tree.png)

chỉ xuất hiện 144 lần, và cây tương tự

![Cây tương tự (13)](../../assets/vol3/fig_06_2_3_eq13_similar_tree.png)

xuất hiện 216 lần. Thay thế các cây con bên trái của (12) và (13) bằng các cây cân bằng bốn nút tùy ý, rồi lấy đối xứng trái và phải, sẽ mang lại 16 cây khác nhau; tám cây được sinh ra từ (12) mỗi cây xuất hiện 144 lần, và những cây được sinh ra từ (13) mỗi cây xuất hiện 216 lần. Thật đáng ngạc nhiên là (13) lại phổ biến hơn (12).

Thực tế là cây cân bằng hoàn hảo thu được với xác suất cao như vậy — kết hợp với (10), vốn tương ứng với trường hợp các xác suất bằng nhau — làm cho nhận định rằng thời gian tìm kiếm trung bình trên một cây cân bằng vào khoảng $\lg N + c$ phép so sánh với hằng số nhỏ $c$ nào đó trở nên hợp lý. Nhưng R. W. Floyd đã nhận xét rằng hệ số của $\lg N$ khó có khả năng bằng đúng $1$, bởi vì khi đó gốc của cây sẽ phải nằm gần trung vị (*median*), và gốc của hai cây con của nó sẽ nằm gần các tứ phân vị (*quartiles*); lúc ấy phép quay đơn và phép quay kép khó có thể dễ dàng giữ cho nút gốc nằm gần trung vị. Các thử nghiệm thực nghiệm chỉ ra rằng số phép so sánh trung bình thực sự cần thiết để chèn mục thứ $N$ xấp xỉ bằng $1.01\lg N + 0.1$, ngoại trừ khi $N$ nhỏ.

Để nghiên cứu hành vi của các pha chèn và tái cân bằng của Thuật toán A, chúng ta có thể phân loại các nút ngoài của cây cân bằng như được hiển thị trong Hình 23. Đường đi hướng lên xuất phát từ một nút ngoài có thể được xác định bởi một dãy các dấu `+` và `-` (`+` cho liên kết phải, `-` cho liên kết trái); chúng ta viết ra các đặc tả liên kết cho đến khi gặp nút đầu tiên có hệ số cân bằng khác không, hoặc cho đến khi gặp nút gốc nếu không có nút nào như vậy. Sau đó chúng ta viết `A` hoặc `B` tùy theo việc cây mới sẽ cân bằng hay mất cân bằng khi một nút trong được chèn vào vị trí đã cho. Như vậy đường đi hướng lên từ $\boxed{3}$ là `++-B`, có nghĩa là "liên kết phải, liên kết phải, liên kết trái, mất cân bằng." Một đặc tả kết thúc bằng `A` không đòi hỏi

<!-- [Vol. 3 | Book Page 469 | PDF Page 480] -->
<a id="page-469"></a>

![Hình 23. Các mã phân loại quy định hành vi của Thuật toán A sau khi chèn.](../../assets/vol3/fig_06_23_classification_codes.png)

tái cân bằng sau khi chèn một nút mới; một đặc tả kết thúc bằng `++B` hoặc `--B` đòi hỏi một phép quay đơn; và một đặc tả kết thúc bằng `+-B` hoặc `-+B` đòi hỏi một phép quay kép. Khi có $k$ liên kết xuất hiện trong đặc tả, bước A6 phải điều chỉnh đúng $k - 1$ hệ số cân bằng. Như vậy các đặc tả này cung cấp những dữ kiện cốt yếu chi phối thời gian chạy của các bước từ A6 đến A10.

Các thử nghiệm thực nghiệm trên các số ngẫu nhiên với $100 \le N \le 2000$ đã cho các xác suất xấp xỉ hiển thị trong Bảng 1 đối với các đường đi thuộc nhiều kiểu khác nhau; rõ ràng các xác suất này nhanh chóng tiến tới các giá trị giới hạn khi $N \to \infty$. Bảng 2 cung cấp các xác suất chính xác tương ứng với Bảng 1 khi $N = 10$, coi $10!$ hoán vị của đầu vào là đồng khả năng. (Các xác suất xuất hiện là $.143$ trong Bảng 1 thực chất bằng đúng $1/7$, với mọi $N \ge 7$; xem bài tập 11. Các phép quay đơn và quay kép có khả năng xảy ra ngang nhau khi $N \le 15$, nhưng các phép quay kép xảy ra ít thường xuyên hơn một chút khi $N \ge 16$.)

**Bảng 1**
XÁC SUẤT XẤP XỈ KHI CHÈN MỤC THỨ $N$

$$\begin{array}{c@{\qquad}c@{\qquad}c@{\qquad}c}
\text{Độ dài đường đi } k & \text{Không tái cân bằng} & \text{Quay đơn} & \text{Quay kép} \\
\hline
1 & .143 & .000 & .000 \\
2 & .152 & .143 & .143 \\
3 & .092 & .048 & .048 \\
4 & .060 & .024 & .024 \\
5 & .036 & .010 & .010 \\
> 5 & \underline{.051} & \underline{.009} & \underline{.008} \\[2pt]
\text{trung bình } 2.78 & \text{tổng } .534 & .233 & .232 \\
\hline
\end{array}$$

Từ Bảng 1, chúng ta có thể thấy rằng $k \le 2$ với xác suất khoảng $.143 + .153 + .143 + .143 = .582$; như vậy, bước A6 khá đơn giản trong gần 60 phần trăm thời gian. Số hệ số cân bằng trung bình được đổi từ $0$ thành $\pm 1$ ở bước đó là

<!-- [Vol. 3 | Book Page 470 | PDF Page 481] -->
<a id="page-470"></a>

**Bảng 2**
XÁC SUẤT CHÍNH XÁC KHI CHÈN MỤC THỨ 10

$$\begin{array}{c@{\qquad}c@{\qquad}c@{\qquad}c}
\text{Độ dài đường đi } k & \text{Không tái cân bằng} & \text{Quay đơn} & \text{Quay kép} \\
\hline
1 & 1/7 & 0 & 0 \\
2 & 6/35 & 1/7 & 1/7 \\
3 & 4/21 & 2/35 & 2/35 \\
4 & \underline{\phantom{0}0\phantom{0}} & \underline{1/21} & \underline{1/21} \\[2pt]
\text{trung bình } 247/105 & 53/105 & 26/105 & 26/105 \\
\hline
\end{array}$$

khoảng $1.8$. Số hệ số cân bằng trung bình được đổi từ $\pm 1$ thành $0$ ở các bước từ A7 đến A10 xấp xỉ bằng $.534 + 2(.233 + .232) \approx 1.5$; như vậy, việc chèn một nút mới làm tăng thêm khoảng $1.8 - 1.5 = 0.3$ nút không cân bằng, tính trung bình. Điều này khớp với thực tế là khoảng 68 phần trăm tổng số nút được tìm thấy là cân bằng trong các cây ngẫu nhiên được xây dựng bởi Thuật toán A.

Một mô hình xấp xỉ cho hành vi của Thuật toán A đã được đề xuất bởi C. C. Foster [*Proc. ACM Nat. Conf.* **20** (1965), 192–205.] Mô hình này không hoàn toàn chính xác một cách chặt chẽ, nhưng nó đủ gần với sự thật để mang lại một số góc nhìn sâu sắc. Hãy giả sử rằng $p$ là xác suất để hệ số cân bằng của một nút cho trước trong một cây lớn được xây dựng bởi Thuật toán A bằng $0$; khi đó hệ số cân bằng là $+1$ với xác suất $\frac{1}{2}(1 - p)$, và là $-1$ với cùng xác suất $\frac{1}{2}(1 - p)$. Hãy giả sử thêm (mà không chứng minh) rằng các hệ số cân bằng của tất cả các nút là độc lập với nhau. Khi đó xác suất để bước A6 đặt đúng $k - 1$ hệ số cân bằng thành khác không là $p^{k-1}(1 - p)$, nên giá trị trung bình của $k$ là $1/(1 - p)$. Xác suất để chúng ta cần quay một phần của cây là $q \approx \frac{1}{2}$. Việc chèn một nút mới sẽ làm tăng số nút cân bằng thêm $p$, tính trung bình; con số này thực tế tăng thêm $1$ ở bước A5, tăng thêm $-p/(1 - p)$ ở bước A6, tăng thêm $q$ ở bước A7, và tăng thêm $2q$ ở bước A8 hoặc A9, nên ta sẽ có
$$p = 1 - p/(1 - p) + 3q \approx 5/2 - p/(1 - p).$$
Giải phương trình theo $p$ mang lại sự phù hợp khá tốt với Bảng 1:
$$p \approx \frac{9 - \sqrt{41}}{4} \approx 0.649; \qquad 1/(1 - p) \approx 2.851. \tag{14}$$

Thời gian chạy của pha tìm kiếm của Chương trình A (các dòng 01–19) là
$$10C + C1 + 2D + 2 - 3S, \tag{15}$$
trong đó $C, C1, S$ giống như trong các thuật toán trước của chương này và $D$ là số nút không cân bằng gặp phải trên đường đi tìm kiếm. Các thử nghiệm thực nghiệm cho thấy chúng ta có thể lấy $D \approx \frac{1}{3}C$, $C1 \approx \frac{1}{2}(C + S)$, $C + S \approx 1.01\lg N + 0.1$, nên thời gian tìm kiếm trung bình xấp xỉ bằng $11.3\lg N + 3.3 - 13.7S$ đơn vị. (Nếu việc tìm kiếm được thực hiện thường xuyên hơn nhiều so với việc chèn, tất nhiên chúng ta có thể sử dụng một chương trình riêng biệt, nhanh hơn cho việc tìm kiếm, bởi vì sẽ không cần phải nhìn vào các hệ số cân bằng; thời gian chạy trung bình cho một phép tìm kiếm thành công khi đó sẽ chỉ vào khoảng $(6.6\lg N - 3.4)u$, và thời gian chạy trong trường hợp xấu nhất thực tế sẽ còn tốt hơn cả thời gian chạy trung bình thu được với Chương trình 6.2.2T.)

<!-- [Vol. 3 | Book Page 471 | PDF Page 482] -->
<a id="page-471"></a>

![Hình 24. Các trường RANK, được sử dụng để tìm kiếm theo vị trí.](../../assets/vol3/fig_06_24_rank_fields.png)

Thời gian chạy của pha chèn của Chương trình A (các dòng 20–45) là $8F + 26 + (0, 1, \text{ hoặc } 2)$ đơn vị, khi phép tìm kiếm không thành công. Dữ liệu của Bảng 1 chỉ ra rằng $F \approx 1.8$ tính trung bình. Pha tái cân bằng (các dòng 46–101) tốn hoặc $16.5$, $8$, $27.5$, hoặc $45.5$ ($\pm 0.5$) đơn vị, tùy thuộc vào việc chúng ta tăng tổng chiều cao, hay chỉ đơn giản thoát ra mà không tái cân bằng, hay thực hiện phép quay đơn hoặc phép quay kép. Trường hợp đầu tiên hầu như không bao giờ xảy ra, và các trường hợp còn lại xảy ra với các xác suất xấp xỉ $.534$, $.233$, $.232$, nên thời gian chạy trung bình của phần chèn-tái cân bằng kết hợp của Chương trình A vào khoảng $63u$.

Những con số này chỉ ra rằng việc duy trì một cây cân bằng trong bộ nhớ là tương đối nhanh, ngay cả khi chương trình khá dài. Nếu dữ liệu đầu vào là ngẫu nhiên, thuật toán chèn cây đơn giản của Mục 6.2.2 nhanh hơn khoảng $50u$ cho mỗi lần chèn; nhưng thuật toán cây cân bằng được đảm bảo là đáng tin cậy ngay cả với dữ liệu đầu vào không ngẫu nhiên.

Một cách để so sánh Chương trình A với Chương trình 6.2.2T là xét trường hợp xấu nhất của chương trình sau. Nếu chúng ta nghiên cứu lượng thời gian cần thiết để chèn $N$ khóa theo thứ tự tăng dần vào một cây ban đầu rỗng, hóa ra là Chương trình A chậm hơn với $N \le 26$ và nhanh hơn với $N \ge 27$.

**Biểu diễn danh sách tuyến tính (Linear list representation).** Bây giờ chúng ta hãy quay lại khẳng định được đưa ra ở đầu mục này, rằng các cây cân bằng có thể được sử dụng để biểu diễn các danh sách tuyến tính sao cho chúng ta có thể chèn các mục một cách nhanh chóng (khắc phục nhược điểm của cấp phát tuần tự), mà vẫn có thể thực hiện các truy cập ngẫu nhiên tới các mục của danh sách (khắc phục nhược điểm của cấp phát liên kết).

Ý tưởng là đưa thêm một trường mới vào mỗi nút, được gọi là trường `RANK` (hạng). Trường này cho biết vị trí tương đối của nút đó trong cây con của nó, cụ thể là một cộng với số nút trong cây con bên trái của nó. Hình 24 hiển thị các giá trị `RANK` cho cây nhị phân của Hình 23. Chúng ta có thể loại bỏ hoàn toàn trường `KEY`; hoặc, nếu muốn, ta có thể có cả hai trường `KEY` và `RANK`, sao cho có thể truy xuất các mục theo giá trị khóa của chúng hoặc theo vị trí tương đối của chúng trong danh sách.

Khi sử dụng một trường `RANK` như vậy, việc truy xuất theo vị trí chỉ là một sửa đổi đơn giản của các thuật toán tìm kiếm mà chúng ta vừa nghiên cứu.

<!-- [Vol. 3 | Book Page 472 | PDF Page 483] -->
<a id="page-472"></a>

**Thuật toán B** (*Tìm kiếm trên cây theo vị trí*). Cho một danh sách tuyến tính được biểu diễn dưới dạng một cây nhị phân, thuật toán này tìm phần tử thứ $k$ của danh sách (nút thứ $k$ của cây theo thứ tự đối xứng), khi biết $k$. Cây nhị phân được giả sử là có các trường `LLINK` và `RLINK` cùng một nút tiêu đề như trong Thuật toán A, cộng thêm một trường `RANK` như mô tả ở trên.

- **B1.** [Khởi tạo.] Đặt $\text{M} \leftarrow k$, $\text{P} \leftarrow \text{RLINK(HEAD)}$.
- **B2.** [So sánh.] Nếu $\text{P} = \Lambda$, thuật toán kết thúc không thành công. (Điều này chỉ có thể xảy ra nếu $k$ lớn hơn số nút trong cây, hoặc $k \le 0$.) Ngược lại, nếu $\text{M} < \text{RANK(P)}$, chuyển sang B3; nếu $\text{M} > \text{RANK(P)}$, chuyển sang B4; và nếu $\text{M} = \text{RANK(P)}$, thuật toán kết thúc thành công (`P` trỏ tới nút thứ $k$).
- **B3.** [Đi sang trái.] Đặt $\text{P} \leftarrow \text{LLINK(P)}$ và quay lại B2.
- **B4.** [Đi sang phải.] Đặt $\text{M} \leftarrow \text{M} - \text{RANK(P)}$ và $\text{P} \leftarrow \text{RLINK(P)}$ rồi quay lại B2. $\blacksquare$

Điểm mới duy nhất đáng chú ý trong thuật toán này là việc thao tác với `M` ở bước B4. Chúng ta có thể sửa đổi thủ tục chèn theo cách tương tự, mặc dù các chi tiết hơi lắt léo hơn một chút:

**Thuật toán C** (*Chèn trên cây cân bằng theo vị trí*). Cho một danh sách tuyến tính được biểu diễn dưới dạng một cây nhị phân cân bằng, thuật toán này chèn một nút mới vào ngay trước phần tử thứ $k$ của danh sách, khi biết $k$ và một con trỏ `Q` trỏ tới nút mới. Nếu $k = N + 1$, nút mới được chèn vào ngay sau phần tử cuối cùng của danh sách.

Cây nhị phân được giả sử là khác rỗng và có các trường `LLINK`, `RLINK` và `B` cùng một nút tiêu đề, như trong Thuật toán A, cộng thêm một trường `RANK` như mô tả ở trên. Thuật toán này chỉ đơn thuần là một bản chuyển dịch của Thuật toán A; điểm khác biệt là nó sử dụng và cập nhật các trường `RANK` thay vì các trường `KEY`.

- **C1.** [Khởi tạo.] Đặt $\text{T} \leftarrow \text{HEAD}$, $\text{S} \leftarrow \text{P} \leftarrow \text{RLINK(HEAD)}$, $\text{U} \leftarrow \text{M} \leftarrow k$.
- **C2.** [So sánh.] Nếu $\text{M} \le \text{RANK(P)}$, chuyển sang C3, ngược lại chuyển sang C4.
- **C3.** [Đi sang trái.] Đặt $\text{RANK(P)} \leftarrow \text{RANK(P)} + 1$ (chúng ta sẽ chèn một nút mới vào bên trái của `P`). Đặt $\text{R} \leftarrow \text{LLINK(P)}$. Nếu $\text{R} = \Lambda$, đặt $\text{LLINK(P)} \leftarrow \text{Q}$ và chuyển sang C5. Ngược lại, nếu $\text{B(R)} \ne 0$ đặt $\text{T} \leftarrow \text{P}$, $\text{S} \leftarrow \text{R}$, và $\text{U} \leftarrow \text{M}$. Cuối cùng đặt $\text{P} \leftarrow \text{R}$ và quay lại C2.
- **C4.** [Đi sang phải.] Đặt $\text{M} \leftarrow \text{M} - \text{RANK(P)}$, và $\text{R} \leftarrow \text{RLINK(P)}$. Nếu $\text{R} = \Lambda$, đặt $\text{RLINK(P)} \leftarrow \text{Q}$ và chuyển sang C5. Ngược lại, nếu $\text{B(R)} \ne 0$ đặt $\text{T} \leftarrow \text{P}$, $\text{S} \leftarrow \text{R}$, và $\text{U} \leftarrow \text{M}$. Cuối cùng đặt $\text{P} \leftarrow \text{R}$ và quay lại C2.
- **C5.** [Chèn.] Đặt $\text{RANK(Q)} \leftarrow 1$, $\text{LLINK(Q)} \leftarrow \text{RLINK(Q)} \leftarrow \Lambda$, $\text{B(Q)} \leftarrow 0$.
- **C6.** [Điều chỉnh các hệ số cân bằng.] Đặt $\text{M} \leftarrow \text{U}$. (Bước này khôi phục lại giá trị trước đó của `M` khi `P` còn là `S`; tất cả các trường `RANK` giờ đây đã được đặt đúng.) Nếu $\text{M} < \text{RANK(S)}$, đặt $\text{R} \leftarrow \text{P} \leftarrow \text{LLINK(S)}$ và $a \leftarrow -1$; ngược lại đặt $\text{R} \leftarrow \text{P} \leftarrow \text{RLINK(S)}$, $a \leftarrow +1$, và $\text{M} \leftarrow \text{M} - \text{RANK(S)}$. Sau đó lặp đi lặp lại các thao tác sau đây cho đến khi $\text{P} = \text{Q}$: Nếu $\text{M} < \text{RANK(P)}$, đặt $\text{B(P)} \leftarrow -1$ và $\text{P} \leftarrow \text{LLINK(P)}$; nếu $\text{M} > \text{RANK(P)}$, đặt $\text{B(P)} \leftarrow +1$ và $\text{M} \leftarrow \text{M} - \text{RANK(P)}$ và $\text{P} \leftarrow \text{RLINK(P)}$. (Nếu $\text{M} = \text{RANK(P)}$, thì $\text{P} = \text{Q}$ và chúng ta tiến tới bước tiếp theo.)
- **C7.** [Thao tác cân bằng.] Một số trường hợp giờ đây phát sinh.

<!-- [Vol. 3 | Book Page 473 | PDF Page 484] -->
<a id="page-473"></a>

  - i) Nếu $\text{B(S)} = 0$, đặt $\text{B(S)} \leftarrow a$, $\text{LLINK(HEAD)} \leftarrow \text{LLINK(HEAD)} + 1$, và kết thúc thuật toán.
  - ii) Nếu $\text{B(S)} = -a$, đặt $\text{B(S)} \leftarrow 0$ và kết thúc thuật toán.
  - iii) Nếu $\text{B(S)} = a$, chuyển sang bước C8 nếu $\text{B(R)} = a$, sang C9 nếu $\text{B(R)} = -a$.
- **C8.** [Phép quay đơn.] Đặt $\text{P} \leftarrow \text{R}$, $\text{LINK}(a, \text{S}) \leftarrow \text{LINK}(-a, \text{R})$, $\text{LINK}(-a, \text{R}) \leftarrow \text{S}$, $\text{B(S)} \leftarrow \text{B(R)} \leftarrow 0$. Nếu $a = +1$, đặt $\text{RANK(R)} \leftarrow \text{RANK(R)} + \text{RANK(S)}$; nếu $a = -1$, đặt $\text{RANK(S)} \leftarrow \text{RANK(S)} - \text{RANK(R)}$. Chuyển sang C10.
- **C9.** [Phép quay kép.] Thực hiện tất cả các thao tác của bước A9 (Thuật toán A). Sau đó nếu $a = +1$, đặt $\text{RANK(R)} \leftarrow \text{RANK(R)} - \text{RANK(P)}$, $\text{RANK(P)} \leftarrow \text{RANK(P)} + \text{RANK(S)}$; nếu $a = -1$, đặt $\text{RANK(P)} \leftarrow \text{RANK(P)} + \text{RANK(R)}$, rồi $\text{RANK(S)} \leftarrow \text{RANK(S)} - \text{RANK(P)}$.
- **C10.** [Bước hoàn thiện.] Nếu $\text{S} = \text{RLINK(T)}$ thì đặt $\text{RLINK(T)} \leftarrow \text{P}$, ngược lại đặt $\text{LLINK(T)} \leftarrow \text{P}$. $\blacksquare$

**\*Phép xóa, ghép nối, v.v.** Người ta có thể làm nhiều việc khác nữa đối với các cây cân bằng mà vẫn duy trì được sự cân bằng, nhưng các thuật toán khá dài đến mức các chi tiết nằm ngoài phạm vi của cuốn sách này. Chúng ta sẽ thảo luận những ý tưởng tổng quát ở đây, và một độc giả quan tâm sẽ có thể tự điền vào các chi tiết mà không gặp nhiều khó khăn.

Bài toán xóa có thể được giải quyết trong $O(\log N)$ bước nếu chúng ta tiếp cận nó đúng cách [C. C. Foster, “A Study of AVL Trees,” báo cáo GER-12158 của Goodyear Aerospace Corp. (tháng 4 năm 1965)]. Trước hết, chúng ta có thể quy việc xóa một nút tùy ý về việc xóa đơn giản một nút `P` mà tại đó `LLINK(P)` hoặc `RLINK(P)` bằng $\Lambda$, giống như trong Thuật toán 6.2.2D. Thuật toán cũng cần được sửa đổi để nó xây dựng một danh sách các con trỏ xác định đường đi tới nút `P`, cụ thể là
$$(P_0, a_0), \qquad (P_1, a_1), \qquad \ldots, \qquad (P_l, a_l), \tag{16}$$
trong đó $P_0 = \text{HEAD}$, $a_0 = +1$; $\text{LINK}(a_i, P_i) = P_{i+1}$, với $0 \le i < l$; $P_l = \text{P}$; và $\text{LINK}(a_l, P_l) = \Lambda$. Danh sách này có thể được đặt vào một ngăn xếp phụ trợ khi chúng ta tìm kiếm dọc xuống cây. Quá trình xóa nút `P` đặt $\text{LINK}(a_{l-1}, P_{l-1}) \leftarrow \text{LINK}(-a_l, P_l)$, và chúng ta phải điều chỉnh hệ số cân bằng tại nút $P_{l-1}$. Giả sử rằng chúng ta cần điều chỉnh hệ số cân bằng tại nút $P_k$, bởi vì cây con hướng $a_k$ của nút này vừa bị giảm chiều cao; thủ tục điều chỉnh sau đây cần được sử dụng: Nếu $k = 0$, đặt $\text{LLINK(HEAD)} \leftarrow \text{LLINK(HEAD)} - 1$ và kết thúc thuật toán, bởi vì toàn bộ cây đã giảm chiều cao. Ngược lại, hãy nhìn vào hệ số cân bằng $\text{B}(P_k)$; có ba trường hợp:
- i) $\text{B}(P_k) = a_k$. Đặt $\text{B}(P_k) \leftarrow 0$, giảm $k$ đi $1$, và lặp lại thủ tục điều chỉnh cho giá trị mới này của $k$.
- ii) $\text{B}(P_k) = 0$. Đặt $\text{B}(P_k)$ thành $-a_k$ và kết thúc thuật toán xóa.
- iii) $\text{B}(P_k) = -a_k$. Cần phải tái cân bằng!

Các tình huống đòi hỏi tái cân bằng gần như giống hệt những gì chúng ta đã gặp trong thuật toán chèn; tham chiếu lại (1), $A$ là nút $P_k$, và $B$ là nút $\text{LINK}(-a_k, P_k)$, nằm ở nhánh *đối diện* với nơi vừa xảy ra phép xóa. Điểm mới duy nhất là nút $B$ có thể đang cân bằng; điều này dẫn tới một

<!-- [Vol. 3 | Book Page 474 | PDF Page 485] -->
<a id="page-474"></a>

Trường hợp 3 mới, giống như Trường hợp 1 ngoại trừ việc $\beta$ có chiều cao $h + 1$. Trong Trường hợp 1 và 2, việc tái cân bằng như trong (2) có nghĩa là chúng ta làm giảm chiều cao, nên ta đặt $\text{LINK}(a_{k-1}, P_{k-1})$ bằng gốc của (2), giảm $k$ đi $1$, và khởi động lại thủ tục điều chỉnh cho giá trị mới này của $k$. Trong Trường hợp 3, chúng ta thực hiện một phép quay đơn, và thao tác này để lại các hệ số cân bằng của cả $A$ lẫn $B$ đều khác không mà không làm thay đổi tổng chiều cao; sau khi cho $\text{LINK}(a_{k-1}, P_{k-1})$ trỏ tới nút $B$, do đó chúng ta kết thúc thuật toán.

Sự khác biệt quan trọng giữa phép xóa và phép chèn là phép xóa có thể đòi hỏi tới $\log N$ phép quay, trong khi phép chèn không bao giờ cần quá một phép quay. Lý do của điều này trở nên rõ ràng nếu chúng ta thử xóa nút tận cùng bên phải của một cây Fibonacci (xem Hình 8 trong Mục 6.2.1). Nhưng các thử nghiệm thực nghiệm cho thấy thực tế chỉ cần khoảng $0.21$ phép quay cho mỗi lần xóa, tính trung bình.

Việc sử dụng cây cân bằng để biểu diễn danh sách tuyến tính cũng gợi ra nhu cầu về một thuật toán *ghép nối* (*concatenation*), nơi chúng ta muốn chèn toàn bộ một cây $L_2$ vào bên phải của cây $L_1$, mà không phá hủy sự cân bằng. Một thuật toán thanh lịch cho phép ghép nối đã được nghĩ ra lần đầu bởi Clark A. Crane: Giả sử rằng $\text{height}(L_1) \ge \text{height}(L_2)$; trường hợp kia tương tự. Xóa nút đầu tiên của $L_2$, gọi nó là *nút khớp nối* (*juncture node*) $J$, và gọi $L'_2$ là cây mới cho $L_2 \setminus \{J\}$. Bây giờ đi xuống theo các liên kết phải của $L_1$ cho đến khi gặp một nút $P$ sao cho
$$\text{height}(P) - \text{height}(L'_2) = 0 \text{ hoặc } 1;$$
điều này luôn thực hiện được, bởi vì chiều cao thay đổi đi $1$ hoặc $2$ mỗi khi chúng ta đi xuống một mức. Sau đó thay thế $\text{\textcircled{$P$}}$ bằng

![Thay thế nút khớp nối](../../assets/vol3/fig_06_2_3_p474_juncture.png)

và tiến hành điều chỉnh $L_1$ như thể nút mới $J$ vừa được chèn vào bởi Thuật toán A.

Crane cũng đã giải quyết bài toán ngược khó hơn, đó là *tách* (*split*) một danh sách thành hai phần mà khi ghép nối lại sẽ thành danh sách ban đầu. Hãy xét, chẳng hạn, bài toán tách danh sách trong Hình 20 để thu được hai danh sách, một danh sách chứa $\{\texttt{A}, \ldots, \texttt{I}\}$ và danh sách kia chứa $\{\texttt{J}, \ldots, \texttt{Q}\}$; cần phải có một cuộc lắp ghép lại quy mô lớn đối với các cây con. Tổng quát, khi chúng ta muốn tách một cây tại một nút cho trước $P$ nào đó, đường đi tới $P$ sẽ có dạng đại loại như trong Hình 25. Chúng ta muốn xây dựng một cây bên trái chứa các nút của $\alpha_1, P_1, \alpha_4, P_4, \alpha_6, P_6, \alpha_7, P_7, \alpha, P$ theo thứ tự đối xứng, và một cây bên phải chứa $\beta, P_8, \beta_8, P_5, \beta_5, P_3, \beta_3, P_2, \beta_2$. Việc này có thể được thực hiện bằng một dãy các phép ghép nối: Đầu tiên chèn $P$ vào bên phải của $\alpha$, sau đó ghép nối $\beta$ với $\beta_8$ sử dụng $P_8$ làm nút khớp nối, ghép nối $\alpha_7$ với $\alpha P$ sử dụng $P_7$ làm nút khớp nối, $\alpha_6$ với $\alpha_7 P_7 \alpha P$ sử dụng $P_6$, $\beta P_8 \beta_8$ với $\beta_5$ sử dụng $P_5$, v.v.; các nút $P_8, P_7, \ldots, P_1$ trên đường đi tới $P$ được sử dụng làm các nút khớp nối. Crane đã chứng minh rằng thuật toán tách này chỉ tốn $O(\log N)$ đơn vị thời gian khi cây ban đầu chứa $N$ nút; lý do cốt yếu là phép ghép nối sử dụng một nút khớp nối cho trước tốn $O(k)$ bước, trong đó $k$ là hiệu chiều cao giữa các

<!-- [Vol. 3 | Book Page 475 | PDF Page 486] -->
<a id="page-475"></a>

![Hình 25. Bài toán tách một danh sách.](../../assets/vol3/fig_06_25_splitting_a_list.png)

cây đang được ghép nối, và các giá trị của $k$ cần phải cộng lại về cơ bản tạo thành một tổng triệt tiêu cho cả cây bên trái lẫn cây bên phải đang được xây dựng.

Tất cả các thuật toán này có thể được sử dụng với trường `KEY` hoặc trường `RANK` hoặc cả hai (mặc dù trong trường hợp ghép nối, các khóa của $L_2$ tất cả đều phải lớn hơn các khóa của $L_1$). Cho các mục đích tổng quát, thường sẽ đáng chuộng hơn nếu sử dụng một *cây liên kết ba* (*triply linked tree*), với các liên kết `UP` cũng như `LLINK` và `RLINK`, cùng với một trường mới một bit xác định xem một nút là con trái hay con phải của nút cha của nó. Biểu diễn cây liên kết ba làm đơn giản hóa các thuật toán đi đôi chút, và cho phép chúng ta chỉ định các nút trong cây mà không cần lần theo đường đi tới nút đó một cách tường minh; chúng ta có thể viết một chương trình con để xóa `NODE(P)` khi biết `P`, hoặc xóa nút đứng sau `NODE(P)` theo thứ tự đối xứng, hoặc tìm danh sách chứa `NODE(P)`, v.v. Trong thuật toán xóa cho cây liên kết ba, không cần phải xây dựng danh sách (16), bởi vì các liên kết `UP` đã cung cấp thông tin mà chúng ta cần. Tất nhiên, một cây liên kết ba đòi hỏi chúng ta phải thay đổi thêm một vài liên kết nữa khi thực hiện các phép chèn, xóa, và quay. Việc sử dụng cây liên kết ba thay vì cây liên kết kép cũng tương tự như việc sử dụng liên kết hai chiều thay vì một chiều: Chúng ta có thể bắt đầu tại bất kỳ điểm nào và đi tiến hoặc đi lùi. Một mô tả đầy đủ về các thuật toán danh sách dựa trên cây cân bằng liên kết ba xuất hiện trong luận án Tiến sĩ của Clark A. Crane (Đại học Stanford, 1972).

**Các giải pháp thay thế cho cây AVL.** Nhiều cách khác đã được đề xuất để tổ chức cây sao cho thời gian truy cập lôgarit được đảm bảo. Ví dụ, C. C. Foster [*CACM* **16** (1973), 513–517] đã xem xét các cây nhị phân phát sinh khi chúng ta cho phép hiệu chiều cao của các cây con tối đa là $k$. Những cấu trúc như vậy được gọi là $\text{HB}(k)$ (nghĩa là "cân bằng theo chiều cao" — *height-balanced*), sao cho các cây cân bằng thông thường đại diện cho trường hợp đặc biệt $\text{HB}(1)$.
<!-- [Vol. 3 | Book Page 476 | PDF Page 487] -->
<a id="page-476"></a>

Khái niệm thú vị về *cây cân bằng theo trọng số* (*weight-balanced trees*) đã được nghiên cứu bởi J. Nievergelt, E. Reingold, và C. K. Wong. Thay vì xét chiều cao của các cây, họ quy định rằng các cây con của mọi nút phải thỏa mãn
$$\sqrt{2} - 1 < \frac{\text{trọng số trái}}{\text{trọng số phải}} < \sqrt{2} + 1, \tag{17}$$
trong đó trọng số trái và trọng số phải đếm số nút *ngoài* trong cây con bên trái và cây con bên phải tương ứng. Người ta có thể chỉ ra rằng sự cân bằng theo trọng số có thể được duy trì qua phép chèn, chỉ sử dụng các phép quay đơn và quay kép để tái cân bằng giống như trong Thuật toán A (xem bài tập 25). Tuy nhiên, có thể cần phải thực hiện nhiều lần tái cân bằng trong một lần chèn duy nhất. Người ta có thể nới lỏng các điều kiện của (17), làm giảm khối lượng tái cân bằng với cái giá là làm tăng thời gian tìm kiếm.

Các cây cân bằng theo trọng số thoạt nhìn có vẻ đòi hỏi nhiều bộ nhớ hơn các cây cân bằng thông thường, nhưng thực tế đôi khi chúng lại đòi hỏi ít hơn một chút! Nếu chúng ta đã có sẵn một trường `RANK` trong mỗi nút cho biểu diễn danh sách tuyến tính, thì đây chính xác là trọng số trái, và ta có thể theo dõi các trọng số phải tương ứng khi di chuyển xuống dọc theo cây. Tuy nhiên, có vẻ như công việc quản lý sổ sách cần thiết để duy trì sự cân bằng theo trọng số tốn nhiều thời gian hơn Thuật toán A, và việc tiết kiệm hai bit mỗi nút có lẽ không bõ công phức tạp.

> *Why don't you pair 'em up in threes?*
> — được gán cho YOGI BERRA (khoảng 1970)

Một giải pháp thay thế thú vị khác cho cây AVL, được gọi là "cây 2-3" (*2-3 trees*), đã được John Hopcroft giới thiệu vào năm 1970 [xem Aho, Hopcroft, và Ullman, *The Design and Analysis of Computer Algorithms* (Reading, Mass.: Addison–Wesley, 1974), Chương 4]. Ý tưởng là có rẽ nhánh 2 chiều hoặc 3 chiều tại mỗi nút, và quy định rằng tất cả các nút ngoài đều xuất hiện trên cùng một mức. Mọi nút trong đều chứa hoặc một hoặc hai khóa, như hiển thị trong Hình 26.

![Hình 26. Một cây 2-3.](../../assets/vol3/fig_06_26_2_3_tree.png)

Phép chèn vào một cây 2-3 phần nào dễ giải thích hơn so với phép chèn vào một cây AVL: Nếu chúng ta muốn đưa một khóa mới vào một nút chỉ chứa một khóa, ta chỉ việc chèn nó làm khóa thứ hai. Mặt khác, nếu nút đó đã chứa sẵn hai khóa, chúng ta chia nó thành hai nút một-khóa, và chèn khóa ở giữa vào nút cha. Điều này có thể làm cho nút cha bị chia tách theo cách tương tự, nếu nó đã chứa sẵn hai khóa. Hình 27 hiển thị quá trình chèn một khóa mới vào cây 2-3 của Hình 26.

<!-- [Vol. 3 | Book Page 477 | PDF Page 488] -->
<a id="page-477"></a>

![Hình 27. Chèn khóa mới "M" vào cây 2-3 của Hình 26.](../../assets/vol3/fig_06_27_inserting_into_2_3_tree.png)

Hopcroft đã nhận xét rằng phép xóa, ghép nối, và tách đều có thể được thực hiện với cây 2-3 theo một cách khá đơn giản tương tự như các thao tác tương ứng với cây AVL.

R. Bayer [*Proc. ACM–SIGFIDET Workshop* (1971), 219–235] đã đề xuất một cách biểu diễn bằng cây nhị phân thú vị cho cây 2-3. Xem Hình 28, hiển thị biểu diễn cây nhị phân của Hình 26; một bit trong mỗi nút được sử dụng để phân biệt các `RLINK` "ngang" với các `RLINK` "dọc". Lưu ý rằng các khóa của cây xuất hiện từ trái sang phải theo thứ tự đối xứng, giống hệt như trong bất kỳ cây tìm kiếm nhị phân nào. Hóa ra là các phép biến đổi mà chúng ta cần thực hiện trên một cây nhị phân như vậy, trong khi chèn một khóa mới như ở Hình 27, chính xác là các phép quay đơn và quay kép được sử dụng khi chèn một khóa mới vào một cây AVL, mặc dù chúng ta chỉ cần một phiên bản của mỗi phép quay, chứ không cần các phép phản xạ trái-phải như đòi hỏi của các Thuật toán A và C.

![Hình 28. Cây 2-3 của Hình 26 được biểu diễn dưới dạng một cây tìm kiếm nhị phân.](../../assets/vol3/fig_06_28_2_3_tree_as_bst.png)

Việc phát triển sâu hơn những ý tưởng này đã dẫn đến nhiều biến thể bổ sung của cây cân bằng, đáng chú ý nhất là *cây đỏ-đen* (*red-black trees*), còn được gọi là $B$-cây nhị phân đối xứng (*symmetric binary $B$-trees*) hoặc cây nửa cân bằng (*half-balanced trees*) [R. Bayer, *Acta Informatica* **1** (1972), 290–306; L. Guibas và R. Sedgewick, *FOCS* **19** (1978), 8–21; H. J. Olivié, *RAIRO Informatique Théorique* **16** (1982), 51–71; R. E. Tarjan, *Inf. Proc. Letters* **16** (1983), 253–257; T. H. Cormen, C. E. Leiserson, và R. L. Rivest, *Introduction to Algorithms* (MIT Press, 1989), Chương 14; R. Sedgewick, *Algorithms in C* (Addison–Wesley, 1997), §13.4]. Ngoài ra còn có một họ có liên hệ mật thiết được gọi là $B$-cây trễ (*hysterical $B$-trees*) hay cây $(a,b)$, đáng chú ý là cây $(2,4)$ [D. Maier và S. C. Salveter, *Inf. Proc. Letters* **12** (1981), 199–202; S. Huddleston và K. Mehlhorn, *Acta Informatica* **17** (1982), 157–184].

<!-- [Vol. 3 | Book Page 478 | PDF Page 489] -->
<a id="page-478"></a>

Khi một số khóa được truy cập thường xuyên hơn nhiều so với những khóa khác, chúng ta muốn các khóa quan trọng nằm tương đối gần nút gốc, giống như trong các cây tìm kiếm nhị phân tối ưu của Mục 6.2.2. Những cây động cho phép duy trì sự cân bằng có trọng số trong phạm vi một hệ số hằng số so với mức tối ưu, được gọi là *cây thiên lệch* (*biased trees*), đã được phát triển bởi S. W. Bent, D. D. Sleator, và R. E. Tarjan, *SICOMP* **14** (1985), 545–568; J. Feigenbaum và R. E. Tarjan, *Bell System Tech. J.* **62** (1983), 3139–3158. Tuy nhiên, các thuật toán này khá phức tạp.

Một cấu trúc dữ liệu tự điều chỉnh đơn giản hơn nhiều được gọi là *cây splay* (*splay tree* / cây loe) đã được phát triển sau đó bởi D. D. Sleator và R. E. Tarjan [*JACM* **32** (1985), 652–686], dựa trên những ý tưởng giống như các heuristic chuyển lên đầu và chuyển vị được thảo luận trong Mục 6.1; những kỹ thuật tương tự trước đó đã được khám phá bởi B. Allen và I. Munro [*JACM* **25** (1978), 526–535] và bởi J. Bitner [*SICOMP* **8** (1979), 82–110]. Cây splay, giống như các loại cây cân bằng khác đã đề cập, hỗ trợ các thao tác ghép nối và tách cũng như chèn và xóa, theo một cách đặc biệt đơn giản. Hơn nữa, thời gian cần thiết để truy cập dữ liệu trong một cây splay được biết là nhiều nhất chỉ bằng một bội số hằng số nhỏ của thời gian truy cập trên một cây tối ưu tĩnh, khi được phân bổ khấu hao (*amortized*) trên bất kỳ chuỗi thao tác nào. Quả thực, Sleator và Tarjan đã phỏng đoán rằng tổng thời gian truy cập trên cây splay nhiều nhất chỉ bằng một bội số hằng số của thời gian tối ưu để truy cập dữ liệu và thực hiện các phép quay một cách năng động bởi bất kỳ thuật toán cây nhị phân nào.

Ngẫu nhiên hóa dẫn đến những phương pháp có vẻ còn đơn giản hơn và nhanh hơn cả cây splay. Jean Vuillemin [*CACM* **23** (1980), 229–239] đã giới thiệu *cây Descartes* (*Cartesian trees*), trong đó mỗi nút có hai khóa $(x, y)$. Các thành phần $x$ được sắp thứ tự từ trái sang phải như trong cây tìm kiếm nhị phân; các thành phần $y$ được sắp thứ tự từ trên xuống dưới như trong các cây hàng đợi ưu tiên của Mục 5.2.3. C. R. Aragon và R. G. Seidel đã đặt cho cấu trúc dữ liệu này cái tên giàu màu sắc hơn là *treap*, bởi vì nó kết hợp gọn gàng các khái niệm cây (*tree*) và đống (*heap*). Có đúng một treap có thể được tạo thành với $n$ cặp khóa cho trước $(x_1, y_1), \dots, (x_n, y_n)$, nếu các $x$ và các $y$ là phân biệt. Một cách để thu được nó là chèn các $x$ bằng Thuật toán 6.2.2T theo thứ tự của các $y$; nhưng cũng có một thuật toán đơn giản chèn trực tiếp bất kỳ cặp khóa mới nào vào bất kỳ treap nào. Aragon và Seidel đã nhận xét [*FOCS* **30** (1989), 540–546] rằng nếu các $x$ là những khóa thông thường trong khi các $y$ được chọn ngẫu nhiên, chúng ta có thể chắc chắn rằng treap có hình dạng của một cây tìm kiếm nhị phân ngẫu nhiên. Nói riêng, một treap với các giá trị $y$ ngẫu nhiên sẽ luôn cân bằng khá tốt, ngoại trừ với xác suất nhỏ theo hàm mũ (xem bài tập 5.2.2–42). Aragon và Seidel cũng chỉ ra rằng các treap có thể dễ dàng được làm thiên lệch sao cho, chẳng hạn, một khóa $x$ có tần suất tương đối $f$ sẽ xuất hiện ở vị trí thích hợp gần nút gốc khi nó được gắn với $y = U^{1/f}$, trong đó $U$ là một số ngẫu nhiên nằm giữa $0$ và $1$. Treap đã hoạt động tốt hơn một cách nhất quán so với cây splay trong một số thực nghiệm do D. E. Knuth tiến hành liên quan đến việc tính bao lồi [*Lecture Notes in Comp. Sci.* **606** (1992), 53–55].

> **[Đang xây dựng]** *Một Mục 6.2.5 mới dành cho các cấu trúc dữ liệu ngẫu nhiên hóa đang được lên kế hoạch cho ấn bản tiếp theo của cuốn sách này. Nó sẽ thảo luận về "danh sách nhảy" ("skip lists") [W. Pugh, CACM **33** (1990), 668–676] và "cây tìm kiếm nhị phân ngẫu nhiên hóa" ("randomized binary search trees") [S. Roura và C. Martínez, Lecture Notes in Comp. Sci. **1136** (1996), 91–106] cũng như treap.*

<!-- [Vol. 3 | Book Page 479 | PDF Page 490] -->
<a id="page-479"></a>

### BÀI TẬP

**1.** $[01]$ Trong Trường hợp 2 của (1), tại sao việc khôi phục lại sự cân bằng bằng cách chỉ đơn giản đổi chỗ các cây con bên trái của $A$ và $B$ lại không phải là một ý tưởng hay?

**2.** $[16]$ Giải thích tại sao cây lại cao thêm một mức nếu chúng ta đi tới bước A7 với $\text{B(S)} = 0$.

► **3.** $[M25]$ Chứng minh rằng một cây cân bằng có $N$ nút trong không bao giờ chứa nhiều hơn $(\phi - 1)N \approx 0.61803N$ nút có hệ số cân bằng khác không.

**4.** $[M22]$ Chứng minh hoặc bác bỏ: Trong số tất cả các cây cân bằng có $F_{h+1} - 1$ nút trong, cây Fibonacci bậc $h$ có độ dài đường đi trong lớn nhất.

► **5.** $[M25]$ Chứng minh hoặc bác bỏ: Nếu dùng Thuật toán A để chèn lần lượt các khóa $K_2, \dots, K_N$ theo thứ tự tăng dần vào một cây ban đầu chỉ chứa một khóa duy nhất $K_1$, trong đó $K_1 < K_2 < \dots < K_N$, thì cây được tạo ra luôn là *tối ưu* (tức là nó có độ dài đường đi trong nhỏ nhất trên tất cả các cây nhị phân $N$ nút).

**6.** $[M21]$ Chứng minh rằng công thức (5) xác định hàm sinh cho các cây cân bằng có chiều cao $h$.

**7.** $[M27]$ (N. J. A. Sloane và A. V. Aho.) Chứng minh công thức đáng chú ý (9) cho số lượng các cây cân bằng có chiều cao $h$. [*Gợi ý:* Đặt $C_n = B_n + B_{n-1}$, và sử dụng thực tế là $\log(C_{n+1}/C_n^2)$ cực kỳ nhỏ khi $n$ lớn.]

**8.** $[M24]$ (L. A. Khizder.) Chứng minh rằng tồn tại một hằng số $\beta$ sao cho $B'_h(1)/B_h(1) = 2^h\beta - 1 + O(2^h/B_{h-1})$ khi $h \to \infty$.

**9.** $[HM44]$ Số lượng tiệm cận của các cây nhị phân cân bằng có $n$ nút trong, $\sum_{h \ge 0} B_{nh}$, là bao nhiêu? Chiều cao trung bình tiệm cận, $\sum_{h \ge 0} h B_{nh} \big/ \sum_{h \ge 0} B_{nh}$, là bao nhiêu?

► **10.** $[27]$ (R. C. Richards.) Chứng minh rằng hình dạng của một cây cân bằng có thể được dựng lại một cách duy nhất từ danh sách các hệ số cân bằng $\text{B}(1)\text{B}(2)\dots\text{B}(N)$ của nó theo thứ tự đối xứng.

**11.** $[M24]$ (Mark R. Brown.) Chứng minh rằng khi $n \ge 6$, số lượng trung bình các nút ngoài thuộc mỗi kiểu trong các kiểu `\texttt{+A}`, `\texttt{-A}`, `\texttt{++B}`, `\texttt{+-B}`, `\texttt{-+B}`, `\texttt{--B}` bằng đúng $(n + 1)/14$, trong một cây cân bằng ngẫu nhiên gồm $n$ nút trong được xây dựng bởi Thuật toán A.

► **12.** $[24]$ Thời gian chạy lớn nhất có thể của Chương trình A khi nút thứ tám được chèn vào một cây cân bằng là bao nhiêu? Thời gian chạy nhỏ nhất có thể cho phép chèn này là bao nhiêu?

**13.** $[05]$ Tại sao việc sử dụng các trường `RANK` như định nghĩa trong bài lại tốt hơn so với việc chỉ đơn giản lưu trữ chỉ số của mỗi nút làm khóa của nó (gọi nút thứ nhất là “1”, nút thứ hai là “2”, v.v.)?

**14.** $[11]$ Các Thuật toán 6.2.2T và 6.2.2D có thể được điều chỉnh để làm việc với các danh sách tuyến tính bằng cách sử dụng một trường `RANK`, giống như các thuật toán cây cân bằng của mục này đã được điều chỉnh hay không?

**15.** $[18]$ (C. A. Crane.) Giả sử rằng một danh sách tuyến tính có thứ tự đang được biểu diễn dưới dạng một cây nhị phân, với cả hai trường `KEY` và `RANK` trong mỗi nút. Hãy thiết kế một thuật toán tìm kiếm trên cây một khóa cho trước, $K$, và xác định vị trí của $K$ trong danh sách; tức là tìm số $m$ sao cho $K$ là khóa nhỏ thứ $m$.

► **16.** $[20]$ Hãy vẽ cây cân bằng thu được sau khi nút $\texttt{E}$ và nút gốc $\texttt{F}$ bị xóa khỏi Hình 20, sử dụng thuật toán xóa được gợi ý trong bài.

► **17.** $[21]$ Hãy vẽ các cây cân bằng thu được sau khi cây Fibonacci (12) được ghép nối (a) vào bên phải, (b) vào bên trái, của cây trong Hình 20, sử dụng thuật toán ghép nối được gợi ý trong bài.

<!-- [Vol. 3 | Book Page 480 | PDF Page 491] -->
<a id="page-480"></a>

**18.** $[22]$ Hãy vẽ các cây cân bằng thu được sau khi Hình 20 được tách thành hai phần $\{\texttt{A}, \dots, \texttt{I}\}$ và $\{\texttt{J}, \dots, \texttt{Q}\}$, sử dụng thuật toán tách được gợi ý trong bài.

► **19.** $[26]$ Tìm một cách biến đổi một cây cân bằng cho trước sao cho hệ số cân bằng tại nút gốc không phải là $-1$. Phép biến đổi của bạn phải bảo toàn thứ tự đối xứng của các nút; và nó phải tạo ra một cây cân bằng khác trong $O(1)$ đơn vị thời gian, bất kể kích thước của cây ban đầu.

**20.** $[40]$ Khám phá ý tưởng sử dụng lớp hạn chế gồm các cây cân bằng mà tất cả các nút của chúng đều có hệ số cân bằng bằng $0$ hoặc $+1$. (Khi đó độ dài của trường `B` có thể giảm xuống còn một bit.) Liệu có một thủ tục chèn đủ hiệu quả cho những cây như vậy hay không?

► **21.** $[30]$ (*Cân bằng hoàn hảo — Perfect balancing.*) Thiết kế một thuật toán để xây dựng các cây nhị phân $N$ nút đạt tối ưu theo nghĩa của bài tập 5. Thuật toán của bạn chỉ được sử dụng $O(N)$ bước và phải là "trực tuyến" (*online*), theo nghĩa là nó nhận đầu vào là từng nút một theo thứ tự tăng dần và xây dựng các cây bộ phận ngay trong quá trình đi, mà không cần biết trước giá trị cuối cùng của $N$. (Sẽ rất thích hợp nếu sử dụng một thuật toán như vậy khi tái cấu trúc một cây bị mất cân bằng nặng, hoặc khi trộn các khóa của hai cây thành một cây duy nhất.)

**22.** $[M20]$ Kết quả tương tự với Định lý A đối với các cây cân bằng theo trọng số là gì?

**23.** $[M20]$ (E. Reingold.) Chứng minh rằng không có mối liên hệ đơn giản nào giữa các cây cân bằng theo chiều cao và các cây cân bằng theo trọng số:
- a) Chứng minh rằng tồn tại các cây cân bằng theo chiều cao có tỷ số $(\text{trọng số trái})/(\text{trọng số phải})$ nhỏ tùy ý theo nghĩa của (17).
- b) Chứng minh rằng tồn tại các cây cân bằng theo trọng số có hiệu chiều cao giữa cây con trái và cây con phải lớn tùy ý.

**24.** $[M22]$ (E. Reingold.) Chứng minh rằng nếu chúng ta làm mạnh điều kiện (17) lên thành
$$\frac{1}{2} < \frac{\text{trọng số trái}}{\text{trọng số phải}} < 2,$$
thì các cây nhị phân duy nhất thỏa mãn điều kiện này là những cây cân bằng hoàn hảo có $2^n - 1$ nút trong. (Trong những cây như vậy, trọng số trái và trọng số phải bằng nhau chính xác tại mọi nút.)

**25.** $[27]$ (J. Nievergelt, E. Reingold, C. Wong.) Chứng minh rằng có thể thiết kế một thuật toán chèn cho các cây cân bằng theo trọng số sao cho điều kiện (17) được bảo toàn, thực hiện nhiều nhất là $O(\log N)$ phép quay cho mỗi lần chèn.

**26.** $[40]$ Khám phá các tính chất của cây $t$-phân cân bằng, với $t > 2$.

► **27.** $[M23]$ Ước lượng số phép so sánh tối đa cần thiết để tìm kiếm trong một cây 2-3 có $N$ nút trong.

**28.** $[41]$ Chuẩn bị các bản cài đặt hiệu quả cho các thuật toán cây 2-3.

**29.** $[M47]$ Phân tích dáng điệu trung bình của cây 2-3 dưới các phép chèn ngẫu nhiên.

**30.** $[26]$ (E. McCreight.) Mục 2.5 thảo luận một số chiến lược cấp phát bộ nhớ động, bao gồm khớp tốt nhất (*best-fit* — chọn một vùng trống khả dụng nhỏ nhất có thể trong số tất cả các vùng đáp ứng được yêu cầu) và khớp đầu tiên (*first-fit* — chọn vùng trống khả dụng có địa chỉ thấp nhất trong số tất cả các vùng đáp ứng được yêu cầu). Chứng minh rằng nếu không gian khả dụng được liên kết với nhau dưới dạng một cây cân bằng theo cách thích hợp, thì có thể thực hiện cấp phát (a) best-fit (b) first-fit chỉ trong $O(\log n)$ đơn vị thời gian, trong đó $n$ là số vùng trống khả dụng. (Các thuật toán được đưa ra cho những phương pháp đó trong Mục 2.5 tốn cỡ $n$ bước.)

**31.** $[34]$ (M. L. Fredman, 1975.) Hãy phát minh một cách biểu diễn các danh sách tuyến tính có tính chất là việc chèn một mục mới vào giữa hai vị trí $m - 1$ và $m$, khi biết $m$, chỉ tốn $O(\log m)$ đơn vị thời gian.

<!-- [Vol. 3 | Book Page 481 | PDF Page 492] -->
<a id="page-481"></a>

**32.** $[M27]$ Cho hai cây nhị phân $n$ nút, $T$ và $T'$, hãy nói rằng $T \preceq T'$ nếu $T'$ có thể thu được từ $T$ bằng một dãy gồm không hoặc nhiều phép quay sang phải. Chứng minh rằng $T \preceq T'$ khi và chỉ khi $r_k \le r'_k$ với $1 \le k \le n$, trong đó $r_k$ và $r'_k$ ký hiệu kích thước tương ứng của các cây con bên phải của các nút thứ $k$ của $T$ và $T'$ theo thứ tự đối xứng.

► **33.** $[25]$ (A. L. Buchsbaum.) Hãy giải thích cách mã hóa ngầm định các hệ số cân bằng của một cây AVL, qua đó tiết kiệm được hai bit mỗi nút, với cái giá là tốn thêm một số công việc khi truy cập cây.

> *Samuel considered the nation of Israel, tribe by tribe,*
> *and the tribe of Benjamin was picked by lot.*
> *Then he considered the tribe of Benjamin, family by family,*
> *and the family of Matri was picked by lot.*
> *Then he considered the family of Matri, man by man,*
> *and Saul son of Kish was picked by lot.*
> *But when they looked for Saul he could not be found.*
> — 1 Samuel 10:20–21
