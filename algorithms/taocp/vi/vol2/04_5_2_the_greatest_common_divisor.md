<!-- [Vol. 2 | Book Page 333 | PDF Page 345] -->

## 4.5.2. Ước số chung lớn nhất

Nếu $u$ và $v$ là các số nguyên, không đồng thời bằng không, ta nói rằng *ước số chung lớn nhất* của chúng, $\gcd(u, v)$, là số nguyên lớn nhất chia hết cả $u$ và $v$. Định nghĩa này hoàn toàn có nghĩa, bởi vì nếu $u \ne 0$ thì không có số nguyên nào lớn hơn $|u|$ có thể chia hết $u$, nhưng số nguyên $1$ lại chia hết cả $u$ và $v$; do đó ắt phải có một số nguyên lớn nhất chia hết cả hai số đó. Khi cả $u$ và $v$ đều bằng không, mọi số nguyên đều chia hết số không, nên định nghĩa trên không áp dụng được; để thuận tiện, ta đặt

$$
\gcd(0, 0) = 0.
\tag{1}
$$

Các định nghĩa vừa nêu hiển nhiên kéo theo rằng

$$
\begin{align}
\gcd(u, v) &= \gcd(v, u), \tag{2} \\
\gcd(u, v) &= \gcd(-u, v), \tag{3} \\
\gcd(u, 0) &= |u|. \tag{4}
\end{align}
$$

Trong mục trước, chúng ta đã quy bài toán biểu diễn một số hữu tỉ ở dạng tối giản về bài toán tìm ước số chung lớn nhất của tử số và mẫu số của nó. Các ứng dụng khác của ước số chung lớn nhất đã được đề cập chẳng hạn ở các Mục 3.2.1.2, 3.3.3, 4.3.2, 4.3.3. Vì vậy, khái niệm $\gcd(u, v)$ rất quan trọng và đáng được nghiên cứu kỹ lưỡng.

<!-- [Vol. 2 | Book Page 334 | PDF Page 346] -->

*Bội số chung nhỏ nhất* của hai số nguyên $u$ và $v$, ký hiệu là $\operatorname{lcm}(u, v)$, là một khái niệm liên quan và cũng rất quan trọng. Nó được định nghĩa là số nguyên dương nhỏ nhất đồng thời là bội nguyên của cả $u$ và $v$; và $\operatorname{lcm}(u, 0) = \operatorname{lcm}(0, v) = 0$. Phương pháp cổ điển để dạy trẻ em cách cộng hai phân số $u/u' + v/v'$ là rèn cho chúng tìm "mẫu số chung nhỏ nhất", tức là $\operatorname{lcm}(u', v')$.

Theo "định lý cơ bản của số học" (được chứng minh trong bài tập 1.2.4–21), mỗi số nguyên dương $u$ có thể được biểu diễn dưới dạng

$$
u = 2^{u_2} 3^{u_3} 5^{u_5} 7^{u_7} 11^{u_{11}} \dots = \prod_{p\text{ nguyên tố}} p^{u_p},
\tag{5}
$$

trong đó các số mũ $u_2, u_3, \dots$ là các số nguyên không âm được xác định duy nhất, và tất cả ngoại trừ một số hữu hạn các số mũ đều bằng không. Từ phép phân tích chính tắc này của một số nguyên dương, ta lập tức thu được một cách tính ước số chung lớn nhất của $u$ và $v$: Theo (2), (3) và (4), ta có thể giả sử rằng $u$ và $v$ là các số nguyên dương, và nếu cả hai số đã được phân tích chính tắc ra thừa số nguyên tố thì ta có

$$
\begin{align}
\gcd(u, v) &= \prod_{p\text{ nguyên tố}} p^{\min(u_p, v_p)}, \tag{6} \\
\operatorname{lcm}(u, v) &= \prod_{p\text{ nguyên tố}} p^{\max(u_p, v_p)}. \tag{7}
\end{align}
$$

Do đó, chẳng hạn, ước số chung lớn nhất của $u = 7000 = 2^3 \cdot 5^3 \cdot 7$ và $v = 4400 = 2^4 \cdot 5^2 \cdot 11$ là $2^{\min(3, 4)} 5^{\min(3, 2)} 7^{\min(1, 0)} 11^{\min(0, 1)} = 2^3 \cdot 5^2 = 200$. Bội số chung nhỏ nhất của hai số đó là $2^4 \cdot 5^3 \cdot 7 \cdot 11 = 154000$.

Từ các công thức (6) và (7), ta có thể dễ dàng chứng minh một loạt đồng nhất thức cơ bản liên quan đến gcd và lcm:

$$
\begin{align}
\gcd(u, v)w &= \gcd(uw, vw), && \text{nếu } w \ge 0; \tag{8} \\
\operatorname{lcm}(u, v)w &= \operatorname{lcm}(uw, vw), && \text{nếu } w \ge 0; \tag{9} \\
u \cdot v &= \gcd(u, v) \cdot \operatorname{lcm}(u, v), && \text{nếu } u, v \ge 0; \tag{10} \\
\gcd\bigl(\operatorname{lcm}(u, v), \operatorname{lcm}(u, w)\bigr) &= \operatorname{lcm}\bigl(u, \gcd(v, w)\bigr); && \tag{11} \\
\operatorname{lcm}\bigl(\gcd(u, v), \gcd(u, w)\bigr) &= \gcd\bigl(u, \operatorname{lcm}(v, w)\bigr). && \tag{12}
\end{align}
$$

Hai công thức cuối là "luật phân phối" tương tự như đồng nhất thức quen thuộc $uv + uw = u(v + w)$. Phương trình (10) quy việc tính $\gcd(u, v)$ về việc tính $\operatorname{lcm}(u, v)$, và ngược lại.

**Thuật toán Euclid.** Mặc dù Phương trình (6) rất hữu ích cho các mục đích lý thuyết, nhưng nhìn chung nó không giúp ích gì cho việc tính ước số chung lớn nhất trong thực tế, bởi vì nó đòi hỏi trước hết ta phải xác định phân tích chính tắc của $u$ và $v$. Hiện chưa có cách nào được biết để tìm các thừa số nguyên tố của một số nguyên một cách thật nhanh chóng (xem Mục 4.5.4). Nhưng may mắn thay, ước số chung lớn nhất của hai số nguyên có thể được tìm thấy một cách hiệu quả mà không cần phân tích ra thừa số, và thực tế một phương pháp như vậy đã được khám phá cách đây hơn 2250 năm; đó là *thuật toán Euclid*, mà chúng ta đã khảo sát ở các Mục 1.1 và 1.2.1.

<!-- [Vol. 2 | Book Page 335 | PDF Page 347] -->

Thuật toán Euclid được tìm thấy trong Quyển 7, Mệnh đề 1 và 2 của bộ *Cơ bản* (*Elements*, khoảng năm 300 TCN) của ông, nhưng có lẽ đó không phải là phát minh của riêng ông. Một số học giả tin rằng phương pháp này đã được biết đến sớm hơn tới 200 năm, ít nhất là ở dạng phép trừ của nó, và gần như chắc chắn nó đã được Eudoxus (khoảng năm 375 TCN) biết đến; xem K. von Fritz, *Ann. Math.* (2) **46** (1945), 242–264. Aristotle (khoảng năm 330 TCN) đã gợi ý về nó trong tác phẩm *Topics*, 158b, 29–35 của ông. Tuy nhiên, có rất ít bằng chứng xác thực về lịch sử sơ khai như vậy còn tồn tại đến nay [xem W. R. Knorr, *The Evolution of the Euclidean Elements* (Dordrecht: 1975)].

Ta có thể gọi phương pháp của Euclid là cụ tổ của mọi thuật toán, bởi vì nó là thuật toán không tầm thường lâu đời nhất còn tồn tại cho đến ngày nay. (Đối thủ chính cho danh hiệu này có lẽ là phương pháp nhân của người Ai Cập cổ đại, vốn dựa trên việc nhân đôi và cộng, và tạo thành cơ sở cho việc tính toán hiệu quả lũy thừa bậc $n$ như được giải thích trong Mục 4.6.3. Nhưng các bản thảo Ai Cập chỉ đưa ra những ví dụ không hoàn toàn có tính hệ thống, và các ví dụ đó chắc chắn không được phát biểu một cách có hệ thống; do đó phương pháp của người Ai Cập chưa thực sự xứng đáng với tên gọi "thuật toán". Một số phương pháp của người Babylon cổ đại, để giải quyết những việc như giải các hệ phương trình bậc hai đặc biệt theo hai biến, cũng đã được biết đến. Trong trường hợp này có sự hiện diện của các thuật toán thực thụ, chứ không chỉ là các nghiệm đặc biệt của phương trình ứng với một số tham số đầu vào nhất định; mặc dù người Babylon luôn trình bày mỗi phương pháp gắn liền với một ví dụ được giải với dữ liệu đầu vào cụ thể, họ vẫn thường xuyên giải thích quy trình tổng quát trong phần văn bản đi kèm. [Xem D. E. Knuth, *CACM* **15** (1972), 671–677; **19** (1976), 108.] Nhiều thuật toán Babylon trong số này có trước Euclid tới 1500 năm, và chúng là những trường hợp sớm nhất được biết đến của các quy trình toán học thành văn. Nhưng chúng không có được tầm vóc như thuật toán Euclid, vì chúng không chứa phép lặp và vì chúng đã bị thay thế bởi các phương pháp đại số hiện đại.)

Xét tầm quan trọng của thuật toán Euclid, vì những lý do lịch sử cũng như thực tiễn, bây giờ chúng ta hãy xem bản thân Euclid đã trình bày nó như thế nào. Diễn giải lại theo thuật ngữ hiện đại, về cơ bản những gì ông viết là như sau:

> **Mệnh đề.** *Cho hai số nguyên dương, hãy tìm ước số chung lớn nhất của chúng.*
>
> Gọi $A$ và $C$ là hai số nguyên dương đã cho; ta cần tìm ước số chung lớn nhất của chúng. Nếu $C$ chia hết $A$, thì $C$ là một ước số chung của $C$ và $A$, vì nó cũng chia hết chính nó. Và rõ ràng trên thực tế nó là ước số chung lớn nhất, vì không có số nào lớn hơn $C$ lại chia hết $C$.
>
> Nhưng nếu $C$ không chia hết $A$, thì hãy liên tục trừ số lớn hơn trong hai số $A$, $C$ cho số nhỏ hơn, cho đến khi còn lại một số nào đó chia hết số liền trước nó. Điều này rốt cuộc sẽ xảy ra, vì nếu số còn lại là đơn vị, thì nó sẽ chia hết số liền trước.
>
> Bây giờ giả sử $E$ là số dư dương của $A$ chia cho $C$; giả sử $F$ là số dư dương của $C$ chia cho $E$; và giả sử $F$ là một ước số của $E$. Vì $F$ chia hết $E$ và $E$ chia hết $C - F$, nên $F$ cũng chia hết $C - F$; nhưng nó cũng chia hết chính nó, nên nó chia hết $C$. Mà $C$ chia hết $A - E$; do đó $F$ cũng chia hết $A - E$. Nhưng nó cũng chia hết $E$; do đó nó chia hết $A$. Suy ra nó là một ước số chung của $A$ và $C$.
>
> Bây giờ tôi khẳng định rằng nó cũng là ước số chung lớn nhất. Bởi vì nếu $F$ không phải là ước số chung lớn nhất của $A$ và $C$, thì một số nào đó lớn hơn sẽ chia hết cả hai số đó. Giả sử một số như vậy là $G$.

<!-- [Vol. 2 | Book Page 336 | PDF Page 348] -->

> Bây giờ vì $G$ chia hết $C$ trong khi $C$ chia hết $A - E$, nên $G$ chia hết $A - E$. $G$ cũng chia hết toàn bộ $A$, nên nó chia hết phần dư $E$. Nhưng $E$ chia hết $C - F$; do đó $G$ cũng chia hết $C - F$. Mà $G$ cũng chia hết toàn bộ $C$, nên nó chia hết phần dư $F$; nghĩa là, một số lớn hơn lại chia hết một số nhỏ hơn. Điều này là không thể.
>
> Do đó sẽ không có số nào lớn hơn $F$ chia hết $A$ và $C$, vậy $F$ là ước số chung lớn nhất của chúng.
>
> **Hệ quả.** Lập luận này làm hiển nhiên rằng bất kỳ số nào chia hết hai số thì cũng chia hết ước số chung lớn nhất của chúng. *Đ.P.C.M.*

Các phát biểu của Euclid đã được đơn giản hóa ở đây về một khía cạnh không tầm thường: Các nhà toán học Hy Lạp không coi đơn vị (số 1) là một "ước số" của một số nguyên dương khác. Hai số nguyên dương hoặc cùng bằng đơn vị, hoặc nguyên tố cùng nhau, hoặc có một ước số chung lớn nhất. Trên thực tế, đơn vị thậm chí còn không được coi là một "con số", và số không tất nhiên là không tồn tại. Những quy ước khá bất tiện này đã buộc Euclid phải lặp lại phần lớn lập luận của mình, và ông đã đưa ra hai mệnh đề riêng biệt mà về bản chất mỗi mệnh đề đều giống như mệnh đề xuất hiện ở đây.

Trong phần thảo luận của mình, đầu tiên Euclid đề nghị lấy số lớn hơn trừ đi số nhỏ hơn trong hai số hiện tại, lặp đi lặp lại, cho đến khi ta thu được hai số mà số này là bội của số kia. Nhưng trong phần chứng minh, ông thực sự dựa vào việc lấy số dư của một số khi chia cho số kia; và vì ông không có khái niệm đơn giản về số không, ông không thể nói về số dư khi số này chia hết số kia. Có cơ sở để nói rằng ông hình dung mỗi *phép chia* (chứ không phải từng phép trừ riêng lẻ) như là một bước đơn của thuật toán, và do đó một bản diễn đạt "nguyên bản" cho thuật toán của ông có thể được phát biểu như sau:

**Thuật toán E** (*Thuật toán Euclid nguyên bản*). Cho hai số nguyên $A$ và $C$ lớn hơn đơn vị, thuật toán này tìm ước số chung lớn nhất của chúng.

- **E1.** [$A$ có chia hết cho $C$ không?] Nếu $C$ chia hết $A$, thuật toán kết thúc với $C$ là kết quả.
- **E2.** [Thay $A$ bằng số dư.] Nếu $A \bmod C$ bằng đơn vị, hai số đã cho là nguyên tố cùng nhau, nên thuật toán kết thúc. Ngược lại, thay cặp giá trị $(A, C)$ bằng $(C, A \bmod C)$ và quay lại bước E1. $\blacksquare$

"Chứng minh" của Euclid được trích dẫn ở trên đặc biệt thú vị bởi vì thực ra nó chẳng phải là một chứng minh chút nào! Ông chỉ kiểm chứng kết quả của thuật toán nếu bước E1 được thực hiện một lần hoặc ba lần. Chắc hẳn ông phải nhận ra rằng bước E1 có thể diễn ra nhiều hơn ba lần, mặc dù ông không hề đề cập đến khả năng như vậy. Không có khái niệm về chứng minh bằng quy nạp toán học, ông chỉ có thể đưa ra chứng minh cho một số hữu hạn các trường hợp. (Trên thực tế, ông thường chỉ chứng minh trường hợp $n = 3$ của một định lý mà ông muốn thiết lập cho $n$ tổng quát.) Mặc dù Euclid nổi tiếng một cách xứng đáng vì những tiến bộ to lớn mà ông đã tạo ra trong nghệ thuật suy diễn logic, nhưng các kỹ thuật để đưa ra những chứng minh hợp lệ bằng quy nạp đã không được khám phá cho mãi đến nhiều thế kỷ sau đó, và những ý tưởng then chốt để chứng minh tính đúng đắn của *các thuật toán* chỉ mới thực sự trở nên rõ ràng vào ngày nay. (Xem Mục 1.2.1 để có một chứng minh đầy đủ cho thuật toán Euclid, cùng với một cuộc thảo luận ngắn về các quy trình chứng minh tổng quát cho các thuật toán.)

<!-- [Vol. 2 | Book Page 337 | PDF Page 349] -->

Đáng lưu ý là thuật toán tìm ước số chung lớn nhất này đã được Euclid chọn làm bước đi đầu tiên trong quá trình xây dựng lý thuyết số của ông. Trình tự trình bày tương tự vẫn còn được sử dụng ngày nay trong các sách giáo khoa hiện đại. Euclid cũng đưa ra một phương pháp (Mệnh đề 34) để tìm bội số chung nhỏ nhất của hai số nguyên $u$ và $v$, cụ thể là chia $u$ cho $\gcd(u, v)$ rồi nhân kết quả với $v$; điều này tương đương với Phương trình (10).

Nếu tránh định kiến của Euclid đối với các số $0$ và $1$, ta có thể phát biểu lại Thuật toán E theo cách sau đây.

**Thuật toán A** (*Thuật toán Euclid hiện đại*). Cho hai số nguyên không âm $u$ và $v$, thuật toán này tìm ước số chung lớn nhất của chúng. (*Lưu ý:* Ước số chung lớn nhất của các số nguyên *tùy ý* $u$ và $v$ có thể thu được bằng cách áp dụng thuật toán này cho $|u|$ và $|v|$, do các Phương trình (2) và (3).)

- **A1.** [$v = 0$?] Nếu $v = 0$, thuật toán kết thúc với $u$ là kết quả.
- **A2.** [Lấy $u \bmod v$.] Đặt $r \leftarrow u \bmod v$, $u \leftarrow v$, $v \leftarrow r$, và quay lại A1. (Các phép toán của bước này làm giảm giá trị của $v$, nhưng giữ nguyên $\gcd(u, v)$.) $\blacksquare$

Ví dụ, ta có thể tính $\gcd(40902, 24140)$ như sau:

$$
\begin{aligned}
\gcd(40902, 24140) &= \gcd(24140, 16762) = \gcd(16762, 7378) \\
&= \gcd(7378, 2006) = \gcd(2006, 1360) = \gcd(1360, 646) \\
&= \gcd(646, 68) = \gcd(68, 34) = \gcd(34, 0) = 34.
\end{aligned}
$$

Tính đúng đắn của Thuật toán A suy ra dễ dàng từ Phương trình (4) và sự kiện là

$$
\gcd(u, v) = \gcd(v, u - qv),
\tag{13}
$$

nếu $q$ là một số nguyên bất kỳ. Phương trình (13) đúng vì mọi ước số chung của $u$ và $v$ đều là ước số của cả $v$ và $u - qv$, và ngược lại, mọi ước số chung của $v$ và $u - qv$ đều phải chia hết cả $u$ và $v$.

Chương trình `MIX` sau đây minh họa thực tế rằng Thuật toán A có thể dễ dàng được cài đặt trên máy tính:

**Chương trình A** (*Thuật toán Euclid*). Giả sử rằng $u$ và $v$ là các số nguyên không âm độ chính xác đơn, được lưu trữ tương ứng tại các ô nhớ `U` và `V`; chương trình này đưa $\gcd(u, v)$ vào `rA`.

$$
\begin{array}{rll@{\quad}c@{\quad}l}
& \mathtt{LDX} & \mathtt{U} & 1 & \mathrm{rX} \leftarrow u. \\
& \mathtt{JMP} & \mathtt{2F} & 1 & \\
\mathtt{1H} & \mathtt{STX} & \mathtt{V} & T & v \leftarrow \mathrm{rX}. \\
& \mathtt{SRAX} & \mathtt{5} & T & \mathrm{rAX} \leftarrow \mathrm{rA}. \\
& \mathtt{DIV} & \mathtt{V} & T & \mathrm{rX} \leftarrow \mathrm{rAX} \bmod v. \\
\mathtt{2H} & \mathtt{LDA} & \mathtt{V} & 1 + T & \mathrm{rA} \leftarrow v. \\
& \mathtt{JXNZ} & \mathtt{1B} & 1 + T & \text{Xong nếu } \mathrm{rX} = 0.\quad \blacksquare
\end{array}
$$

Thời gian chạy của chương trình này là $19T + 6$ chu kỳ, trong đó $T$ là số phép chia được thực hiện. Thảo luận trong Mục 4.5.3 chỉ ra rằng ta có thể lấy $T = 0.842766 \ln N + 0.06$ làm giá trị trung bình xấp xỉ, khi $u$ và $v$ có phân phối đều và độc lập trong khoảng $1 \le u, v \le N$.

<!-- [Vol. 2 | Book Page 338 | PDF Page 350] -->

**Một phương pháp nhị phân.** Vì thuật toán trưởng lão của Euclid đã được sử dụng qua bao nhiêu thế kỷ, nên khá ngạc nhiên là rốt cuộc nó có thể không phải là cách tốt nhất để tìm ước số chung lớn nhất. Một thuật toán gcd hoàn toàn khác, chủ yếu phù hợp với số học nhị phân, đã được Josef Stein nghĩ ra vào năm 1961 [xem *J. Comp. Phys.* **1** (1967), 397–405]. Thuật toán mới này không đòi hỏi lệnh chia nào; nó chỉ dựa vào các phép toán trừ, kiểm tra tính chẵn lẻ, và chia đôi các số chẵn (tương ứng với phép dịch phải trong ký hiệu nhị phân).

Thuật toán gcd nhị phân dựa trên bốn tính chất đơn giản về các số nguyên dương $u$ và $v$:

- **a)** Nếu $u$ và $v$ đều chẵn, thì $\gcd(u, v) = 2\gcd(u/2, v/2)$. [Xem Phương trình (8).]
- **b)** Nếu $u$ chẵn và $v$ lẻ, thì $\gcd(u, v) = \gcd(u/2, v)$. [Xem Phương trình (6).]
- **c)** Giống như trong thuật toán Euclid, $\gcd(u, v) = \gcd(u - v, v)$. [Xem các Phương trình (13), (2).]
- **d)** Nếu $u$ và $v$ đều lẻ, thì $u - v$ là số chẵn, và $|u - v| < \max(u, v)$.

**Thuật toán B** (*Thuật toán gcd nhị phân*). Cho hai số nguyên dương $u$ và $v$, thuật toán này tìm ước số chung lớn nhất của chúng.

- **B1.** [Tìm lũy thừa của $2$.] Đặt $k \leftarrow 0$, rồi lặp đi lặp lại việc đặt $k \leftarrow k + 1$, $u \leftarrow u/2$, $v \leftarrow v/2$, không hoặc nhiều lần cho đến khi $u$ và $v$ không cùng chẵn.
- **B2.** [Khởi tạo.] (Lúc này các giá trị ban đầu của $u$ và $v$ đã được chia cho $2^k$, và ít nhất một trong hai giá trị hiện tại của chúng là lẻ.) Nếu $u$ lẻ, đặt $t \leftarrow -v$ và chuyển sang B4. Ngược lại, đặt $t \leftarrow u$.
- **B3.** [Chia đôi $t$.] (Tại điểm này, $t$ là số chẵn và khác không.) Đặt $t \leftarrow t/2$.
- **B4.** [$t$ có chẵn không?] Nếu $t$ chẵn, quay lại B3.
- **B5.** [Đặt lại $\max(u, v)$.] Nếu $t > 0$, đặt $u \leftarrow t$; ngược lại đặt $v \leftarrow -t$. (Số lớn hơn trong $u$ và $v$ đã được thay bằng $|t|$, ngoại trừ có thể trong lần đầu tiên bước này được thực hiện.)
- **B6.** [Trừ.] Đặt $t \leftarrow u - v$. Nếu $t \ne 0$, quay lại B3. Ngược lại, thuật toán kết thúc với $u \cdot 2^k$ là đầu ra. $\blacksquare$

Để làm ví dụ cho Thuật toán B, ta hãy xét $u = 40902$, $v = 24140$, cùng những con số mà chúng ta đã dùng khi thử nghiệm thuật toán Euclid. Bước B1 đặt $k \leftarrow 1$, $u \leftarrow 20451$, $v \leftarrow 12070$. Sau đó $t$ được đặt bằng $-12070$, và được thay bằng $-6035$; tiếp theo $v$ được thay bằng $6035$, và quá trình tính toán diễn ra như sau:

$$
\begin{array}{r@{\qquad}r@{\qquad}l}
\multicolumn{1}{c}{u} & \multicolumn{1}{c}{v} & \multicolumn{1}{c}{t} \\[2pt]
20451 & 6035 & +14416, +7208, +3604, +1802, +901; \\
901 & 6035 & -5134, -2567; \\
901 & 2567 & -1666, -833; \\
901 & 833 & +68, +34, +17; \\
17 & 833 & -816, -408, -204, -102, -51; \\
17 & 51 & -34, -17; \\
17 & 17 & 0.
\end{array}
$$

Kết quả là $17 \cdot 2^1 = 34$. Ở đây cần nhiều bước lặp hơn một chút so với khi dùng Thuật toán A, nhưng mỗi bước lặp lại đơn giản hơn phần nào vì không có bước chia nào được sử dụng.

<!-- [Vol. 2 | Book Page 339 | PDF Page 351] -->

![Hình 9. Thuật toán nhị phân tìm ước số chung lớn nhất.](../../assets/vol2/fig_04_09_binary_gcd_algorithm.png)

**Hình 9.** Thuật toán nhị phân tìm ước số chung lớn nhất.

Một chương trình `MIX` cho Thuật toán B chỉ đòi hỏi nhiều mã lệnh hơn một chút so với Thuật toán A. Để làm cho một chương trình như vậy khá điển hình cho cách biểu diễn Thuật toán B trên một máy tính nhị phân, ta hãy giả sử rằng `MIX` được mở rộng để bao gồm thêm các toán tử sau:

- `SLB` (dịch trái AX nhị phân). $\mathrm{C} = 6$; $\mathrm{F} = 6$.
  Nội dung của các thanh ghi A và X được "dịch trái" $\mathrm{M}$ vị trí nhị phân; nghĩa là, $|\mathrm{rAX}| \leftarrow |2^M \mathrm{rAX}| \bmod B^{10}$, trong đó $B$ là kích thước byte. (Giống như mọi lệnh dịch của `MIX`, dấu của `rA` và `rX` không bị ảnh hưởng.)
- `SRB` (dịch phải AX nhị phân). $\mathrm{C} = 6$; $\mathrm{F} = 7$.
  Nội dung của các thanh ghi A và X được "dịch phải" $\mathrm{M}$ vị trí nhị phân; nghĩa là, $|\mathrm{rAX}| \leftarrow \lfloor |\mathrm{rAX}| / 2^M \rfloor$.
- `JAE`, `JAO` (nhảy nếu A chẵn, nhảy nếu A lẻ). $\mathrm{C} = 40$; $\mathrm{F} = 6, 7$, tương ứng.
  Một lệnh `JMP` xảy ra nếu `rA` tương ứng là chẵn hoặc lẻ.
- `JXE`, `JXO` (nhảy nếu X chẵn, nhảy nếu X lẻ). $\mathrm{C} = 47$; $\mathrm{F} = 6, 7$, tương ứng.
  Tương tự như `JAE`, `JAO`.

**Chương trình B** (*Thuật toán gcd nhị phân*). Giả sử rằng $u$ và $v$ là các số nguyên dương độ chính xác đơn, được lưu trữ tương ứng tại các ô nhớ `U` và `V`; chương trình này sử dụng Thuật toán B để đưa $\gcd(u, v)$ vào `rA`. Phân bổ thanh ghi: $\mathrm{rA} \equiv t$, $\mathrm{rI1} \equiv k$.

$$
\begin{array}{rlll@{\qquad}c@{\qquad}l}
\textit{01} & \mathtt{ABS} & \mathtt{EQU} & \mathtt{1:5} & & \\
\textit{02} & \mathtt{B1} & \mathtt{ENT1} & \mathtt{0} & 1 & \underline{\text{B1. Tìm lũy thừa của }2.} \\
\textit{03} & & \mathtt{LDX} & \mathtt{U} & 1 & \mathrm{rX} \leftarrow u. \\
\textit{04} & & \mathtt{LDAN} & \mathtt{V} & 1 & \mathrm{rA} \leftarrow -v. \\
\textit{05} & & \mathtt{JMP} & \mathtt{1F} & 1 & \\
\textit{06} & \mathtt{2H} & \mathtt{SRB} & \mathtt{1} & A & \text{Chia đôi }\mathrm{rA}, \mathrm{rX}. \\
\textit{07} & & \mathtt{INC1} & \mathtt{1} & A & k \leftarrow k + 1. \\
\textit{08} & & \mathtt{STX} & \mathtt{U} & A & u \leftarrow u/2. \\
\textit{09} & & \mathtt{STA} & \mathtt{V(ABS)} & A & v \leftarrow v/2. \\
\textit{10} & \mathtt{1H} & \mathtt{JXO} & \mathtt{B4} & 1 + A & \text{Tới B4 với }t \leftarrow -v\text{ nếu }u\text{ lẻ.} \\
\textit{11} & \mathtt{B2} & \mathtt{JAE} & \mathtt{2B} & B + A & \underline{\text{B2. Khởi tạo.}}
\end{array}
$$

<!-- [Vol. 2 | Book Page 340 | PDF Page 352] -->

$$
\begin{array}{rlll@{\qquad}c@{\qquad}l}
\textit{12} & & \mathtt{LDA} & \mathtt{U} & B & t \leftarrow u. \\
\textit{13} & \mathtt{B3} & \mathtt{SRB} & \mathtt{1} & D & \underline{\text{B3. Chia đôi }t.} \\
\textit{14} & \mathtt{B4} & \mathtt{JAE} & \mathtt{B3} & 1 - B + D & \underline{\text{B4. }t\text{ có chẵn không?}} \\
\textit{15} & \mathtt{B5} & \mathtt{JAN} & \mathtt{1F} & C & \underline{\text{B5. Đặt lại }\max(u, v).} \\
\textit{16} & & \mathtt{STA} & \mathtt{U} & E & \text{Nếu }t > 0,\text{ đặt }u \leftarrow t. \\
\textit{17} & & \mathtt{SUB} & \mathtt{V} & E & t \leftarrow u - v. \\
\textit{18} & & \mathtt{JMP} & \mathtt{2F} & E & \\
\textit{19} & \mathtt{1H} & \mathtt{STA} & \mathtt{V(ABS)} & C - E & \text{Nếu }t < 0,\text{ đặt }v \leftarrow -t. \\
\textit{20} & \mathtt{B6} & \mathtt{ADD} & \mathtt{U} & C - E & \underline{\text{B6. Trừ.}} \\
\textit{21} & \mathtt{2H} & \mathtt{JANZ} & \mathtt{B3} & C & \text{Tới B3 nếu }t \ne 0. \\
\textit{22} & & \mathtt{LDA} & \mathtt{U} & 1 & \mathrm{rA} \leftarrow u. \\
\textit{23} & & \mathtt{ENTX} & \mathtt{0} & 1 & \mathrm{rX} \leftarrow 0. \\
\textit{24} & & \mathtt{SLB} & \mathtt{0,1} & 1 & \mathrm{rA} \leftarrow 2^k \cdot \mathrm{rA}.\quad \blacksquare
\end{array}
$$

Thời gian chạy của chương trình này là

$$
9A + 2B + 6C + 3D + E + 13
$$

đơn vị, trong đó $A = k$, $B = 1$ nếu $t \leftarrow u$ ở bước B2 (ngược lại $B = 0$), $C$ là số bước trừ, $D$ là số lần chia đôi ở bước B3, và $E$ là số lần $t > 0$ ở bước B5. Các tính toán được thảo luận ở phần sau của mục này hàm ý rằng ta có thể lấy $A = \frac{1}{3}$, $B = \frac{1}{3}$, $C = 0.71N - 0.5$, $D = 1.41N - 2.7$, và $E = 0.35N - 0.4$ làm giá trị trung bình cho các đại lượng này, giả sử đầu vào ngẫu nhiên $u$ và $v$ nằm trong khoảng $1 \le u, v < 2^N$. Do đó tổng thời gian chạy là khoảng $8.8N + 5.2$ chu kỳ, so với khoảng $11.1N + 7.1$ của Chương trình A dưới cùng các giả thiết. Thời gian chạy xấu nhất có thể đối với $u$ và $v$ trong khoảng này xảy ra khi $A = 0$, $B = 1$, $C = N$, $D = 2N - 2$, $E = N - 1$; con số này lên tới $13N + 8$ chu kỳ. (Giá trị tương ứng cho Chương trình A là $26.8N + 19$.)

Như vậy, tốc độ nhanh hơn của các bước lặp trong Chương trình B, nhờ sự đơn giản của các phép toán, đã bù đắp cho số lượng bước lặp nhiều hơn cần thực hiện. Chúng ta thấy rằng thuật toán nhị phân nhanh hơn khoảng $20$ phần trăm so với thuật toán Euclid trên máy tính `MIX`. Tất nhiên, tình hình có thể khác trên các máy tính khác, và dù sao đi nữa thì cả hai chương trình đều khá hiệu quả; nhưng có vẻ như ngay cả một quy trình đáng kính như thuật toán Euclid cũng không thể cưỡng lại sự tiến bộ.

Bản thân thuật toán gcd nhị phân có thể có một phả hệ lỗi lạc, vì rất có thể nó đã được biết đến ở Trung Quốc cổ đại. Chương 1, Mục 6 của một tác phẩm kinh điển có tên là *Cửu Chương Toán Thuật* (*Chiu Chang Suan Shu*, "Chín chương về nghệ thuật tính toán", khoảng thế kỷ thứ nhất SCN), đưa ra phương pháp sau đây để rút gọn một phân số về dạng tối giản:

> Nếu chia đôi được, hãy lấy một nửa.
> Nếu không, hãy viết ra mẫu số và tử số, rồi lấy số lớn hơn trừ đi số nhỏ hơn.
> Lặp lại cho đến khi cả hai số bằng nhau.
> Rút gọn bằng giá trị chung này.

Nếu chỉ dẫn lặp lại có nghĩa là quay lại bước chia đôi thay vì lặp lại bước trừ—điểm này chưa rõ ràng—thì phương pháp đó về cơ bản chính là Thuật toán B. [Xem Y. Mikami, *The Development of Mathematics in China*

<!-- [Vol. 2 | Book Page 341 | PDF Page 353] -->

*and Japan* (Leipzig: 1913), 11; K. Vogel, *Neun Bücher arithmetischer Technik* (Braunschweig: Vieweg, 1968), 8.]

V. C. Harris [*Fibonacci Quarterly* **8** (1970), 102–103; xem thêm V. A. Lebesgue, *J. Math. Pures Appl.* **12** (1847), 497–520] đã đề xuất một sự lai ghép thú vị giữa thuật toán Euclid và thuật toán nhị phân. Nếu $u$ và $v$ là các số lẻ, với $u \ge v > 0$, ta luôn có thể viết

$$
u = qv \pm r
$$

trong đó $0 \le r < v$ và $r$ chẵn; nếu $r \ne 0$ ta đặt $r \leftarrow r/2$ cho đến khi $r$ lẻ, sau đó đặt $u \leftarrow v$, $v \leftarrow r$ và lặp lại quá trình. Trong các lần lặp tiếp theo, $q \ge 3$.

**Các mở rộng.** Chúng ta có thể mở rộng các phương pháp dùng để tính $\gcd(u, v)$ nhằm giải quyết một số bài toán khó hơn đôi chút. Ví dụ, giả sử rằng ta muốn tính ước số chung lớn nhất của $n$ số nguyên $u_1, u_2, \dots, u_n$.

Một cách để tính $\gcd(u_1, u_2, \dots, u_n)$, giả sử rằng tất cả các số $u$ đều không âm, là mở rộng thuật toán Euclid theo cách sau: Nếu tất cả $u_j$ đều bằng không, ước số chung lớn nhất được lấy bằng không; ngược lại, nếu chỉ có một $u_j$ khác không, thì nó chính là ước số chung lớn nhất; ngược lại, thay thế $u_k$ bằng $u_k \bmod u_j$ với mọi $k \ne j$, trong đó $u_j$ là giá trị nhỏ nhất trong các số $u$ khác không, rồi lặp lại quá trình.

Thuật toán được phác thảo trong đoạn văn trên là một sự tổng quát hóa tự nhiên của phương pháp Euclid, và nó có thể được chứng minh theo cách tương tự. Nhưng có một phương pháp đơn giản hơn sẵn dùng, dựa trên đồng nhất thức dễ dàng kiểm chứng sau:

$$
\gcd(u_1, u_2, \dots, u_n) = \gcd\bigl(u_1, \gcd(u_2, \dots, u_n)\bigr).
\tag{14}
$$

Do đó, để tính $\gcd(u_1, u_2, \dots, u_n)$, ta có thể tiến hành như sau:

**Thuật toán C** (*Ước số chung lớn nhất của $n$ số nguyên*). Cho các số nguyên $u_1, u_2, \dots, u_n$, trong đó $n \ge 1$, thuật toán này tính ước số chung lớn nhất của chúng, sử dụng một thuật toán cho trường hợp $n = 2$ làm chương trình con.

- **C1.** Đặt $d \leftarrow u_n$, $k \leftarrow n - 1$.
- **C2.** Nếu $d \ne 1$ và $k > 0$, đặt $d \leftarrow \gcd(u_k, d)$ và $k \leftarrow k - 1$ rồi lặp lại bước này. Ngược lại, $d = \gcd(u_1, \dots, u_n)$. $\blacksquare$

Phương pháp này quy việc tính $\gcd(u_1, \dots, u_n)$ về việc tính lặp đi lặp lại ước số chung lớn nhất của từng cặp hai số một. Nó tận dụng tính chất $\gcd(u_1, \dots, u_k, 1) = 1$; và điều này sẽ rất hữu ích, vì ta sẽ có ngay $\gcd(u_{n-1}, u_n) = 1$ trong hơn $60$ phần trăm số trường hợp, nếu $u_{n-1}$ và $u_n$ được chọn ngẫu nhiên. Trong hầu hết các trường hợp, giá trị của $d$ sẽ giảm rất nhanh trong vài giai đoạn đầu của quá trình tính toán, và điều này sẽ làm cho phần còn lại của phép tính diễn ra khá nhanh. Ở đây thuật toán Euclid có ưu thế hơn Thuật toán B, bởi vì thời gian chạy của nó chủ yếu bị chi phối bởi giá trị của $\min(u, v)$, trong khi thời gian chạy của Thuật toán B chủ yếu bị chi phối bởi $\max(u, v)$; sẽ rất hợp lý nếu thực hiện một bước lặp của thuật toán Euclid, thay $u$ bằng $u \bmod v$ nếu $u$ lớn hơn nhiều so với $v$, rồi sau đó mới tiếp tục với Thuật toán B.

<!-- [Vol. 2 | Book Page 342 | PDF Page 354] -->

Khẳng định rằng $\gcd(u_{n-1}, u_n)$ sẽ bằng đơn vị trong hơn $60$ phần trăm số trường hợp đối với các đầu vào ngẫu nhiên là hệ quả của kết quả nổi tiếng sau đây trong lý thuyết số:

**Định lý D** (G. Lejeune Dirichlet, *Abhandlungen Königlich Preuß. Akad. Wiss.* (1849), 69–83). *Nếu $u$ và $v$ là các số nguyên được chọn ngẫu nhiên, xác suất để $\gcd(u, v) = 1$ là $6/\pi^2 \approx .60793$.*

Một phát biểu chính xác của định lý này, định nghĩa cẩn thận thế nào là được "chọn ngẫu nhiên", xuất hiện trong bài tập 10 cùng với một chứng minh chặt chẽ. Ở đây chúng ta hãy tạm hài lòng với một lập luận gợi mở (heuristic) cho thấy tại sao định lý này lại hợp lý.

Nếu ta giả sử, không chứng minh, sự tồn tại của một xác suất xác định rõ $p$ sao cho $u \perp v$, thì ta có thể xác định xác suất để $\gcd(u, v) = d$ đối với bất kỳ số nguyên dương $d$ nào, bởi vì $\gcd(u, v) = d$ khi và chỉ khi $u$ là bội của $d$ và $v$ là bội của $d$ và $u/d \perp v/d$. Như vậy xác suất để $\gcd(u, v) = d$ bằng $1/d$ nhân $1/d$ nhân $p$, tức là $p/d^2$. Bây giờ ta hãy cộng các xác suất này trên mọi giá trị có thể của $d$; ta sẽ phải thu được

$$
1 = \sum_{d \ge 1} p/d^2 = p\left(1 + \frac{1}{4} + \frac{1}{9} + \frac{1}{16} + \dots\right).
$$

Vì tổng $1 + \frac{1}{4} + \frac{1}{9} + \dots = H_\infty^{(2)}$ bằng $\pi^2/6$ theo Phương trình 1.2.7–(7), ta cần $p = 6/\pi^2$ để làm cho phương trình này thỏa mãn. $\blacksquare$

Thuật toán Euclid có thể được mở rộng theo một cách quan trọng khác: Ta có thể tính các số nguyên $u'$ và $v'$ sao cho

$$
uu' + vv' = \gcd(u, v)
\tag{15}
$$

đồng thời với lúc $\gcd(u, v)$ đang được tính. Sự mở rộng này của thuật toán Euclid có thể được mô tả một cách thuận tiện bằng ký hiệu vectơ:

**Thuật toán X** (*Thuật toán Euclid mở rộng*). Cho các số nguyên không âm $u$ và $v$, thuật toán này xác định một vectơ $(u_1, u_2, u_3)$ sao cho $uu_1 + vu_2 = u_3 = \gcd(u, v)$. Phép tính sử dụng các vectơ phụ $(v_1, v_2, v_3)$, $(t_1, t_2, t_3)$; tất cả các vectơ được thao tác theo cách sao cho các hệ thức

$$
ut_1 + vt_2 = t_3, \qquad uu_1 + vu_2 = u_3, \qquad uv_1 + vv_2 = v_3
\tag{16}
$$

luôn đúng trong suốt quá trình tính toán.

- **X1.** [Khởi tạo.] Đặt $(u_1, u_2, u_3) \leftarrow (1, 0, u)$, $(v_1, v_2, v_3) \leftarrow (0, 1, v)$.
- **X2.** [$v_3 = 0$?] Nếu $v_3 = 0$, thuật toán kết thúc.
- **X3.** [Chia, trừ.] Đặt $q \leftarrow \lfloor u_3 / v_3 \rfloor$, rồi đặt

$$
\begin{gathered}
(t_1, t_2, t_3) \leftarrow (u_1, u_2, u_3) - (v_1, v_2, v_3)q, \\
(u_1, u_2, u_3) \leftarrow (v_1, v_2, v_3), \qquad (v_1, v_2, v_3) \leftarrow (t_1, t_2, t_3).
\end{gathered}
$$

  Quay lại bước X2. $\blacksquare$

<!-- [Vol. 2 | Book Page 343 | PDF Page 355] -->

Ví dụ, cho $u = 40902$, $v = 24140$. Tại bước X2 ta có

$$
\begin{array}{r@{\qquad}r@{\qquad}r@{\qquad}r@{\qquad\quad}r@{\qquad}r@{\qquad}r}
q & u_1 & u_2 & u_3 & v_1 & v_2 & v_3 \\[2pt]
\text{---} & 1 & 0 & 40902 & 0 & 1 & 24140 \\
1 & 0 & 1 & 24140 & 1 & -1 & 16762 \\
1 & 1 & -1 & 16762 & -1 & 2 & 7378 \\
2 & -1 & 2 & 7378 & 3 & -5 & 2006 \\
3 & 3 & -5 & 2006 & -10 & 17 & 1360 \\
1 & -10 & 17 & 1360 & 13 & -22 & 646 \\
2 & 13 & -22 & 646 & -36 & 61 & 68 \\
9 & -36 & 61 & 68 & 337 & -571 & 34 \\
2 & 337 & -571 & 34 & -710 & 1203 & 0
\end{array}
$$

Do đó lời giải là $337 \cdot 40902 - 571 \cdot 24140 = 34 = \gcd(40902, 24140)$.

Thuật toán X có thể được truy nguyên về tác phẩm *Aryabhatiya* (năm 499 SCN) của Aryabhata ở miền bắc Ấn Độ. Mô tả của ông khá bí hiểm, nhưng các nhà chú giải sau đó như Bháscara I vào thế kỷ thứ sáu đã làm sáng tỏ quy tắc này, vốn được gọi là *kuṭṭaka* ("máy nghiền"). [Xem B. Datta và A. N. Singh, *History of Hindu Mathematics* **2** (Lahore: Motilal Banarsi Das, 1938), 89–116.] Tính đúng đắn của nó suy ra từ (16) và thực tế là thuật toán này hoàn toàn giống với Thuật toán A xét về mặt thao tác trên $u_3$ và $v_3$; một chứng minh chi tiết của Thuật toán X được thảo luận trong Mục 1.2.1. Gordon H. Bradley đã nhận xét rằng ta có thể tránh được một lượng lớn tính toán trong Thuật toán X bằng cách lược bỏ $u_2$, $v_2$, và $t_2$; sau đó $u_2$ có thể được xác định về sau bằng hệ thức $uu_1 + vu_2 = u_3$.

Bài tập 15 chỉ ra rằng các giá trị của $|u_1|$, $|u_2|$, $|v_1|$, và $|v_2|$ luôn bị chặn bởi độ lớn của các đầu vào $u$ và $v$. Thuật toán B, vốn tính ước số chung lớn nhất bằng các tính chất của ký hiệu nhị phân, cũng có thể được mở rộng theo cách tương tự; xem bài tập 39. Về một số mở rộng mang tính gợi mở cho Thuật toán X, xem các bài tập 18 và 19 trong Mục 4.6.1.

Những ý tưởng nền tảng của thuật toán Euclid cũng có thể được áp dụng để tìm *nghiệm tổng quát nguyên* của bất kỳ hệ phương trình tuyến tính nào có hệ số nguyên. Ví dụ, giả sử rằng ta muốn tìm tất cả các số nguyên $w$, $x$, $y$, $z$ thỏa mãn hai phương trình

$$
\begin{align}
10w + 3x + 3y + 8z &= 1, \tag{17} \\
6w - 7x \phantom{{} + 3y} - 5z &= 2. \tag{18}
\end{align}
$$

Ta có thể đưa vào một biến mới

$$
\lfloor 10/3 \rfloor w + \lfloor 3/3 \rfloor x + \lfloor 3/3 \rfloor y + \lfloor 8/3 \rfloor z = 3w + x + y + 2z = t_1,
$$

và sử dụng nó để khử $y$; Phương trình (17) trở thành

$$
(10 \bmod 3)w + (3 \bmod 3)x + 3t_1 + (8 \bmod 3)z = w + 3t_1 + 2z = 1,
\tag{19}
$$

và Phương trình (18) giữ nguyên không đổi. Phương trình mới (19) có thể được dùng để khử $w$, và (18) trở thành

$$
6(1 - 3t_1 - 2z) - 7x - 5z = 2;
$$

<!-- [Vol. 2 | Book Page 344 | PDF Page 356] -->

nghĩa là,

$$
7x + 18t_1 + 17z = 4.
\tag{20}
$$

Bây giờ, giống như trước, ta đưa vào một biến mới

$$
x + 2t_1 + 2z = t_2
$$

và khử $x$ khỏi (20):

$$
7t_2 + 4t_1 + 3z = 4.
\tag{21}
$$

Một biến mới khác có thể được đưa vào theo cùng cách thức đó, nhằm khử biến $z$, vốn có hệ số nhỏ nhất:

$$
2t_2 + t_1 + z = t_3.
$$

Khử $z$ khỏi (21) cho ta

$$
t_2 + t_1 + 3t_3 = 4,
\tag{22}
$$

và cuối cùng, phương trình này có thể được dùng để khử $t_2$. Ta còn lại hai biến độc lập, $t_1$ và $t_3$; thế ngược trở lại cho các biến ban đầu, ta thu được nghiệm tổng quát

$$
\begin{aligned}
w &= \phantom{-}17 - \phantom{0}5t_1 - 14t_3, \\
x &= \phantom{-}20 - \phantom{0}5t_1 - 17t_3, \\
y &= -55 + 19t_1 + 45t_3, \\
z &= \phantom{0}{-8} + \phantom{00}t_1 + \phantom{0}7t_3.
\end{aligned}
\tag{23}
$$

Nói cách khác, mọi nghiệm nguyên $(w, x, y, z)$ của các phương trình ban đầu (17) và (18) đều thu được từ (23) bằng cách cho $t_1$ và $t_3$ chạy độc lập qua tất cả các số nguyên.

Phương pháp tổng quát vừa được minh họa dựa trên quy trình sau đây: Tìm một hệ số khác không $c$ có giá trị tuyệt đối nhỏ nhất trong hệ phương trình. Giả sử rằng hệ số này xuất hiện trong một phương trình có dạng

$$
cx_0 + c_1 x_1 + \dots + c_k x_k = d;
\tag{24}
$$

và để đơn giản, giả sử rằng $c > 0$. Nếu $c = 1$, hãy dùng phương trình này để khử biến $x_0$ khỏi các phương trình khác còn lại trong hệ; sau đó lặp lại quy trình trên các phương trình còn lại. (Nếu không còn phương trình nào nữa, phép tính dừng lại, và về cơ bản ta đã thu được một nghiệm tổng quát theo các biến chưa bị khử.) Nếu $c > 1$, thì nếu $c_1 \bmod c = \dots = c_k \bmod c = 0$, hãy kiểm tra xem $d \bmod c = 0$ hay không, nếu không thì không có nghiệm nguyên; sau đó chia cả hai vế của (24) cho $c$ và khử $x_0$ giống như trong trường hợp $c = 1$. Cuối cùng, nếu $c > 1$ và không phải tất cả $c_1 \bmod c, \dots, c_k \bmod c$ đều bằng không, thì hãy đưa vào một biến mới

$$
\lfloor c/c \rfloor x_0 + \lfloor c_1/c \rfloor x_1 + \dots + \lfloor c_k/c \rfloor x_k = t;
\tag{25}
$$

<!-- [Vol. 2 | Book Page 345 | PDF Page 357] -->

khử biến $x_0$ khỏi các phương trình khác theo $t$, và thay phương trình ban đầu (24) bằng

$$
ct + (c_1 \bmod c)x_1 + \dots + (c_k \bmod c)x_k = d.
\tag{26}
$$

(Xem (19) và (21) trong ví dụ trên.)

Quá trình này ắt phải kết thúc, vì mỗi bước làm giảm hoặc số lượng phương trình hoặc độ lớn của hệ số khác không nhỏ nhất trong hệ. Khi quy trình này được áp dụng cho phương trình $ux + vy = 1$, với các số nguyên cụ thể $u$ và $v$, về cơ bản nó chạy qua đúng các bước của Thuật toán X.

Quy trình đổi biến vừa giải thích là một cách đơn giản và trực tiếp để giải các phương trình tuyến tính khi các biến chỉ được phép nhận giá trị nguyên, nhưng đó không phải là phương pháp tốt nhất hiện có cho bài toán này. Những cải tiến đáng kể là hoàn toàn khả thi, nhưng nằm ngoài phạm vi của cuốn sách này. [Xem Henri Cohen, *A Course in Computational Algebraic Number Theory* (New York: Springer, 1993), Chương 2.]

Các biến thể của thuật toán Euclid cũng có thể được sử dụng với các số nguyên Gauss $u + iu'$ và trong một số trường số bậc hai khác. Xem, chẳng hạn, A. Hurwitz, *Acta Math.* **11** (1887), 187–200; E. Kaltofen và H. Rolletschek, *Math. Comp.* **53** (1989), 697–720; A. Knopfmacher và J. Knopfmacher, *BIT* **31** (1991), 286–292.

**Tính toán độ chính xác cao.** Nếu $u$ và $v$ là các số nguyên rất lớn, đòi hỏi biểu diễn độ chính xác bội, thì phương pháp nhị phân (Thuật toán B) là một cách đơn giản và khá hiệu quả để tính ước số chung lớn nhất của chúng, vì nó chỉ bao gồm các phép trừ và dịch bit.

Ngược lại, thuật toán Euclid có vẻ kém hấp dẫn hơn nhiều, vì bước A2 đòi hỏi một phép chia độ chính xác bội của $u$ cho $v$. Nhưng khó khăn này thực ra không tệ như vẻ bề ngoài, vì chúng ta sẽ chứng minh trong Mục 4.5.3 rằng thương số $\lfloor u/v \rfloor$ hầu như luôn luôn rất nhỏ. Ví dụ, giả sử đầu vào ngẫu nhiên, thương số $\lfloor u/v \rfloor$ sẽ nhỏ hơn $1000$ trong khoảng $99.856$ phần trăm số trường hợp. Do đó, hầu như luôn có thể tìm được $\lfloor u/v \rfloor$ và $(u \bmod v)$ bằng các phép tính độ chính xác đơn, kết hợp với phép toán tương đối đơn giản là tính $u - qv$ trong đó $q$ là một số có độ chính xác đơn. Hơn nữa, nếu quả thực xảy ra trường hợp $u$ lớn hơn nhiều so với $v$ (chẳng hạn, dữ liệu đầu vào ban đầu có thể có dạng này), thì ta thực sự không hề ngại việc có một thương số lớn $q$, vì thuật toán Euclid đạt được một bước tiến rất lớn khi nó thay thế $u$ bằng $u \bmod v$ trong trường hợp như vậy.

Một sự cải thiện đáng kể về tốc độ của thuật toán Euclid khi làm việc với các số có độ chính xác cao có thể đạt được bằng cách sử dụng một phương pháp của D. H. Lehmer [*AMM* **45** (1938), 227–233]. Chỉ làm việc với các chữ số đầu (leading digits) của các số lớn, ta có thể thực hiện phần lớn các tính toán bằng số học độ chính xác đơn, và giảm đáng kể số lượng các phép toán độ chính xác bội phải dùng. Ý tưởng là tiết kiệm thời gian bằng cách thực hiện một phép tính "ảo" thay vì phép tính thực tế.

Ví dụ, ta hãy xét cặp số tám chữ số $u = 27182818$, $v = 10000000$, giả sử rằng ta đang sử dụng một máy chỉ có các từ nhớ bốn chữ số.

<!-- [Vol. 2 | Book Page 346 | PDF Page 358] -->

Đặt $u' = 2718$, $v' = 1001$, $u'' = 2719$, $v'' = 1000$; khi đó $u'/v'$ và $u''/v''$ là các xấp xỉ của $u/v$, với

$$
u'/v' < u/v < u''/v''.
\tag{27}
$$

Tỷ số $u/v$ quyết định dãy các thương số thu được trong thuật toán Euclid. Nếu ta thực hiện đồng thời thuật toán Euclid trên các giá trị độ chính xác đơn $(u', v')$ và $(u'', v'')$ cho đến khi thu được một thương số khác nhau, không khó để thấy rằng cùng một dãy thương số đó cũng sẽ xuất hiện cho đến thời điểm này nếu ta làm việc với các số độ chính xác bội $(u, v)$. Do đó, hãy xem điều gì xảy ra khi thuật toán Euclid được áp dụng cho $(u', v')$ và cho $(u'', v'')$:

$$
\begin{array}{r@{\qquad}r@{\qquad}r@{\qquad\qquad\qquad}r@{\qquad}r@{\qquad}r}
u' & v' & q' & u'' & v'' & q'' \\[2pt]
2718 & 1001 & 2 & 2719 & 1000 & 2 \\
1001 & 716 & 1 & 1000 & 719 & 1 \\
716 & 285 & 2 & 719 & 281 & 2 \\
285 & 146 & 1 & 281 & 157 & 1 \\
146 & 139 & 1 & 157 & 124 & 1 \\
139 & 7 & 19 & 124 & 33 & 3
\end{array}
$$

Năm thương số đầu tiên là giống nhau trong cả hai trường hợp, nên chúng ắt phải là các thương số thực sự. Nhưng ở bước thứ sáu, ta thấy rằng $q' \ne q''$, nên các phép tính độ chính xác đơn được tạm dừng. Ta đã thu được thông tin rằng phép tính sẽ diễn ra như sau nếu ta làm việc với các số độ chính xác bội ban đầu:

$$
\begin{array}{r@{\qquad}r@{\qquad}c}
\multicolumn{1}{c}{u} & \multicolumn{1}{c}{v} & q \\[2pt]
u_0 & v_0 & 2 \\
v_0 & u_0 - 2v_0 & 1 \\
u_0 - 2v_0 & -u_0 + 3v_0 & 2 \\
-u_0 + 3v_0 & 3u_0 - 8v_0 & 1 \\
3u_0 - 8v_0 & -4u_0 + 11v_0 & 1 \\
-4u_0 + 11v_0 & 7u_0 - 19v_0 & ?
\end{array}
\tag{28}
$$

(Thương số tiếp theo nằm đâu đó giữa $3$ và $19$.) Bất kể có bao nhiêu chữ số trong $u$ và $v$, năm bước đầu tiên của thuật toán Euclid sẽ giống hệt như (28), miễn là (27) thỏa mãn. Do đó, ta có thể tránh được các phép toán độ chính xác bội của năm bước đầu tiên, và thay thế tất cả chúng bằng một phép tính độ chính xác bội cho $-4u_0 + 11v_0$ và $7u_0 - 19v_0$. Trong trường hợp này ta thu được $u = 1268728$, $v = 279726$; bây giờ phép tính có thể tiếp tục theo cách tương tự với $u' = 1268$, $v' = 280$, $u'' = 1269$, $v'' = 279$, v.v. Nếu ta có một thanh ghi tích lũy lớn hơn, nhiều bước hơn nữa có thể được thực hiện bằng các phép tính độ chính xác đơn. Ví dụ của chúng ta cho thấy chỉ có năm chu kỳ của thuật toán Euclid được gộp lại thành một bước bội, nhưng với kích thước từ nhớ (chẳng hạn) là $10$ chữ số, ta có thể làm khoảng mười hai chu kỳ cùng một lúc. Các kết quả được chứng minh trong Mục 4.5.3 hàm ý rằng số chu kỳ độ chính xác bội có thể được thay thế ở mỗi lần lặp về cơ bản tỷ lệ thuận với số chữ số được sử dụng trong các phép tính độ chính xác đơn.

Phương pháp của Lehmer có thể được phát biểu thành công thức như sau:

<!-- [Vol. 2 | Book Page 347 | PDF Page 359] -->

**Thuật toán L** (*Thuật toán Euclid cho các số lớn*). Cho $u$ và $v$ là các số nguyên không âm, với $u \ge v$, được biểu diễn ở độ chính xác bội. Thuật toán này tính ước số chung lớn nhất của $u$ và $v$, sử dụng các biến phụ $p$ chữ số độ chính xác đơn $\hat{u}$, $\hat{v}$, $A$, $B$, $C$, $D$, $T$, $q$, và các biến phụ độ chính xác bội $t$ và $w$.

- **L1.** [Khởi tạo.] Nếu $v$ đủ nhỏ để được biểu diễn như một giá trị độ chính xác đơn, hãy tính $\gcd(u, v)$ bằng Thuật toán A và kết thúc tính toán. Ngược lại, gọi $\hat{u}$ là $p$ chữ số đầu của $u$, và gọi $\hat{v}$ là các chữ số tương ứng của $v$; nói cách khác, nếu ký hiệu cơ số $b$ đang được sử dụng, $\hat{u} \leftarrow \lfloor u/b^k \rfloor$ và $\hat{v} \leftarrow \lfloor v/b^k \rfloor$, trong đó $k$ nhỏ nhất có thể sao cho vẫn nhất quán với điều kiện $\hat{u} < b^p$.
  Đặt $A \leftarrow 1$, $B \leftarrow 0$, $C \leftarrow 0$, $D \leftarrow 1$. (Các biến này biểu diễn các hệ số trong (28), trong đó

$$
u = Au_0 + Bv_0, \qquad \text{và} \qquad v = Cu_0 + Dv_0,
\tag{29}
$$

  trong các thao tác tương đương của Thuật toán A trên các số độ chính xác bội. Ta cũng có

$$
u' = \hat{u} + B, \qquad v' = \hat{v} + D, \qquad u'' = \hat{u} + A, \qquad v'' = \hat{v} + C
\tag{30}
$$

  theo ký hiệu trong ví dụ đã giải ở trên.)
- **L2.** [Kiểm tra thương số.] Đặt $q \leftarrow \lfloor(\hat{u} + A)/(\hat{v} + C)\rfloor$. Nếu $q \ne \lfloor(\hat{u} + B)/(\hat{v} + D)\rfloor$, chuyển sang bước L4. (Bước này kiểm tra xem $q' \ne q''$ hay không, theo ký hiệu của ví dụ trên. Tràn số độ chính xác đơn có thể xảy ra trong những tình huống đặc biệt trong quá trình tính toán ở bước này, nhưng chỉ khi $\hat{u} = b^p - 1$ và $A = 1$ hoặc khi $\hat{v} = b^p - 1$ và $D = 1$; các điều kiện

$$
\begin{aligned}
0 \le \hat{u} + A &\le b^p, &\qquad 0 \le \hat{v} + C &< b^p, \\
0 \le \hat{u} + B &< b^p, &\qquad 0 \le \hat{v} + D &\le b^p
\end{aligned}
\tag{31}
$$

  sẽ luôn thỏa mãn, do (30). Có thể xảy ra $\hat{v} + C = 0$ hoặc $\hat{v} + D = 0$, nhưng không xảy ra đồng thời cả hai; do đó phép chia cho không ở bước này được hiểu là "Chuyển trực tiếp sang L4.")
- **L3.** [Mô phỏng Euclid.] Đặt $T \leftarrow A - qC$, $A \leftarrow C$, $C \leftarrow T$, $T \leftarrow B - qD$, $B \leftarrow D$, $D \leftarrow T$, $T \leftarrow \hat{u} - q\hat{v}$, $\hat{u} \leftarrow \hat{v}$, $\hat{v} \leftarrow T$, và quay lại bước L2. (Các phép tính độ chính xác đơn này tương đương với các phép toán độ chính xác bội, như trong (28), dưới các quy ước của (29).)
- **L4.** [Bước độ chính xác bội.] Nếu $B = 0$, đặt $t \leftarrow u \bmod v$, $u \leftarrow v$, $v \leftarrow t$, sử dụng phép chia độ chính xác bội. (Điều này chỉ xảy ra nếu các phép toán độ chính xác đơn không thể mô phỏng được bất kỳ phép toán độ chính xác bội nào. Nó hàm ý rằng thuật toán Euclid đòi hỏi một thương số rất lớn, và đây là một sự kiện cực kỳ hiếm gặp.) Ngược lại, đặt $t \leftarrow Au$, $t \leftarrow t + Bv$, $w \leftarrow Cu$, $w \leftarrow w + Dv$, $u \leftarrow t$, $v \leftarrow w$ (sử dụng các phép toán độ chính xác bội trực tiếp). Quay lại bước L1. $\blacksquare$

<!-- [Vol. 2 | Book Page 348 | PDF Page 360] -->

Các giá trị của $A$, $B$, $C$, $D$ luôn giữ ở dạng các số có độ chính xác đơn trong suốt quá trình tính toán này, do (31).

Thuật toán L đòi hỏi một chương trình phức tạp hơn đôi chút so với Thuật toán B, nhưng với các số lớn nó sẽ nhanh hơn trên nhiều máy tính. Tuy nhiên, kỹ thuật nhị phân của Thuật toán B cũng có thể được tăng tốc theo cách tương tự (xem bài tập 38), đến mức nó tiếp tục giành chiến thắng. Thuật toán L có ưu điểm là nó xác định được dãy các thương số thu được trong thuật toán Euclid, và điều này có rất nhiều ứng dụng (xem, chẳng hạn, các bài tập 43, 47, 49, và 51 trong Mục 4.5.3). Xem thêm bài tập 4.5.3–46.

***Phân tích thuật toán nhị phân.** Chúng ta hãy kết thúc mục này bằng việc nghiên cứu thời gian chạy của Thuật toán B, nhằm chứng minh cho các công thức đã phát biểu trước đó.

Việc xác định chính xác hành vi của Thuật toán B dường như cực kỳ khó thiết lập, nhưng ta có thể bắt đầu nghiên cứu nó thông qua một mô hình xấp xỉ. Giả sử rằng $u$ và $v$ là các số lẻ, với $u > v$ và

$$
\lfloor\lg u\rfloor = m, \qquad \lfloor\lg v\rfloor = n.
\tag{32}
$$

(Như vậy, $u$ là một số $(m + 1)$ bit, và $v$ là một số $(n + 1)$ bit.) Hãy xét một chu kỳ trừ-và-dịch của Thuật toán B, cụ thể là một thao tác bắt đầu tại bước B6 và dừng lại sau khi bước B5 hoàn tất. Mọi chu kỳ trừ-và-dịch với $u > v$ đều tạo thành $u - v$ và dịch phải đại lượng này cho đến khi thu được một số lẻ $u'$ thay thế cho $u$. Dưới các điều kiện ngẫu nhiên, ta kỳ vọng có $u' = (u - v)/2$ trong khoảng một nửa số trường hợp, $u' = (u - v)/4$ trong khoảng một phần tư số trường hợp, $u' = (u - v)/8$ trong khoảng một phần tám số trường hợp, v.v. Ta có

$$
\lfloor\lg u'\rfloor = m - k - r,
\tag{33}
$$

trong đó $k$ là số vị trí mà $u - v$ được dịch phải, và trong đó $r$ là $\lfloor\lg u\rfloor - \lfloor\lg(u - v)\rfloor$, tức là số bit bị mất ở bên trái trong quá trình trừ $u$ cho $v$. Lưu ý rằng $r \le 1$ khi $m \ge n + 2$, và $r \ge 1$ khi $m = n$.

Sự tương tác giữa $k$ và $r$ khá rắc rối (xem bài tập 20), nhưng Richard Brent đã khám phá ra một cách rất hay để phân tích hành vi xấp xỉ bằng cách giả sử rằng $u$ và $v$ đủ lớn để một phân phối liên tục mô tả tỷ số $v/u$, trong khi $k$ biến thiên rời rạc. [Xem *Algorithms and Complexity*, do J. F. Traub biên tập (New York: Academic Press, 1976), 321–355.] Ta hãy giả sử rằng $u$ và $v$ là các số nguyên lớn về cơ bản là ngẫu nhiên, ngoại trừ việc chúng là số lẻ và tỷ số của chúng có một phân phối xác suất nhất định. Khi đó các bit có trọng số thấp nhất của đại lượng $t = u - v$ ở bước B6 về cơ bản sẽ là ngẫu nhiên, ngoại trừ việc $t$ sẽ là số chẵn. Do đó $t$ sẽ là một bội lẻ của $2^k$ với xác suất $2^{-k}$; đây là xác suất xấp xỉ để cần tới $k$ lần dịch phải trong chu kỳ trừ-và-dịch. Nói cách khác, ta thu được một xấp xỉ hợp lý cho hành vi của Thuật toán B nếu ta giả sử rằng bước B4 luôn rẽ nhánh sang B3 với xác suất $1/2$.

Gọi $G_n(x)$ là xác suất để $\min(u, v)/\max(u, v)$ lớn hơn hoặc bằng $x$ sau khi $n$ chu kỳ trừ-và-dịch đã được thực hiện dưới giả thiết này. Nếu $u \ge v$ và nếu có đúng $k$ lần dịch phải được thực hiện, thì tỷ số $X = v/u$ được đổi thành $X' =$

<!-- [Vol. 2 | Book Page 349 | PDF Page 361] -->

$\min\bigl(2^k v/(u - v), (u - v)/2^k v\bigr) = \min\bigl(2^k X/(1 - X), (1 - X)/2^k X\bigr)$. Như vậy ta sẽ có $X' \ge x$ khi và chỉ khi $2^k X/(1 - X) \ge x$ và $(1 - X)/2^k X \ge x$; và điều này tương đương với

$$
\frac{1}{1 + 2^k/x} \le X \le \frac{1}{1 + 2^k x}.
\tag{34}
$$

Do đó $G_n(x)$ thỏa mãn hệ thức truy hồi thú vị sau:

$$
G_{n+1}(x) = \sum_{k \ge 1} 2^{-k}\left(G_n\left(\frac{1}{1 + 2^k/x}\right) - G_n\left(\frac{1}{1 + 2^k x}\right)\right),
\tag{35}
$$

trong đó $G_0(x) = 1 - x$ với $0 \le x \le 1$. Các thử nghiệm tính toán cho thấy $G_n(x)$ hội tụ nhanh chóng về một phân phối giới hạn $G_\infty(x) = G(x)$, mặc dù một chứng minh hình thức cho sự hội tụ dường như khá khó khăn. Chúng ta sẽ giả sử rằng $G(x)$ tồn tại; do đó nó thỏa mãn

$$
\begin{gather}
G(x) = \sum_{k \ge 1} 2^{-k}\left(G\left(\frac{1}{1 + 2^k/x}\right) - G\left(\frac{1}{1 + 2^k x}\right)\right), \qquad \text{với } 0 \le x \le 1; \tag{36} \\
G(0) = 1; \qquad\qquad\qquad\qquad G(1) = 0. \tag{37}
\end{gather}
$$

Đặt

$$
\begin{aligned}
S(x) &= \frac{1}{2}G\left(\frac{1}{1 + 2x}\right) + \frac{1}{4}G\left(\frac{1}{1 + 4x}\right) + \frac{1}{8}G\left(\frac{1}{1 + 8x}\right) + \dots \\
&= \sum_{k \ge 1} 2^{-k} G\left(\frac{1}{1 + 2^k x}\right);
\end{aligned}
\tag{38}
$$

khi đó ta có

$$
G(x) = S(1/x) - S(x).
\tag{39}
$$

Để thuận tiện, ta định nghĩa

$$
G(1/x) = -G(x),
\tag{40}
$$

sao cho (39) đúng với mọi $x > 0$. Khi $x$ chạy từ $0$ đến $\infty$, $S(x)$ tăng từ $0$ đến $1$, do đó $G(x)$ giảm từ $+1$ xuống $-1$. Tất nhiên $G(x)$ không còn là một xác suất nữa khi $x > 1$; nhưng dù sao nó vẫn có ý nghĩa (xem bài tập 23).

Ta sẽ giả sử rằng có các chuỗi lũy thừa $\alpha(x)$, $\beta(x)$, $\gamma_m(x)$, $\delta_m(x)$, $\lambda(x)$, $\mu(x)$, $\sigma_m(x)$, $\tau_m(x)$, và $\rho(x)$ sao cho

$$
\begin{align}
G(x) &= \alpha(x)\lg x + \beta(x) + \sum_{m=1}^\infty \bigl(\gamma_m(x)\cos 2\pi m\lg x + \delta_m(x)\sin 2\pi m\lg x\bigr), \tag{41} \\
S(x) &= \lambda(x)\lg x + \mu(x) + \sum_{m=1}^\infty \bigl(\sigma_m(x)\cos 2\pi m\lg x + \tau_m(x)\sin 2\pi m\lg x\bigr), \tag{42} \\
\rho(x) &= G(1 + x) = \rho_1 x + \rho_2 x^2 + \rho_3 x^3 + \rho_4 x^4 + \rho_5 x^5 + \rho_6 x^6 + \dots\,, \tag{43}
\end{align}
$$

bởi vì có thể chứng minh rằng các nghiệm $G_n(x)$ của (35) có tính chất này với $n \ge 1$. (Xem, chẳng hạn, bài tập 30.) Các chuỗi lũy thừa này hội tụ khi $|x| < 1$.

<!-- [Vol. 2 | Book Page 350 | PDF Page 362] -->

![Hình 10. Phân phối giới hạn của các tỷ số trong thuật toán gcd nhị phân.](../../assets/vol2/fig_04_10_binary_gcd_limiting_distribution.png)

**Hình 10.** Phân phối giới hạn của các tỷ số trong thuật toán gcd nhị phân.

Ta có thể suy ra điều gì về $\alpha(x), \dots, \rho(x)$ từ các phương trình (36)–(43)? Trước hết ta có

$$
2S(x) = G\bigl(1/(1 + 2x)\bigr) + S(2x) = S(2x) - \rho(2x)
\tag{44}
$$

từ (38), (40), và (43). Hệ quả là Phương trình (42) đúng khi và chỉ khi

$$
\begin{align}
2\lambda(x) &= \lambda(2x); \tag{45} \\
2\mu(x) &= \mu(2x) + \lambda(2x) - \rho(2x); \tag{46} \\
2\sigma_m(x) &= \sigma_m(2x), \qquad 2\tau_m(x) = \tau_m(2x), \qquad \text{với } m \ge 1. \tag{47}
\end{align}
$$

Hệ thức (45) cho ta biết rằng $\lambda(x)$ đơn giản là một bội hằng số của $x$; ta sẽ viết

$$
\lambda(x) = -\lambda x
\tag{48}
$$

bởi vì hằng số đó là số âm. (Hệ số liên quan hóa ra bằng

$$
\lambda = 0.39792\,26811\,88316\,64407\,67071\,61142\,65498\,23098+,
\tag{49}
$$

nhưng hiện chưa biết cách dễ dàng nào để tính nó.) Hệ thức (46) cho ta biết rằng $\rho_1 = -\lambda$, và $2\mu_k = 2^k \mu_k - 2^k \rho_k$ khi $k > 1$; nói cách khác,

$$
\mu_k = \rho_k / (1 - 2^{1-k}), \qquad \text{với } k \ge 2.
\tag{50}
$$

Ta cũng biết từ (47) rằng hai họ chuỗi lũy thừa

$$
\sigma_m(x) = \sigma_m x, \qquad\qquad \tau_m(x) = \tau_m x
\tag{51}
$$

đơn giản là các hàm tuyến tính. (Điều này không đúng đối với $\gamma_m(x)$ và $\delta_m(x)$.)

Thay $x$ bằng $1/2x$ trong (44) mang lại

$$
2S(1/2x) = S(1/x) + G\bigl(x/(1 + x)\bigr),
\tag{52}
$$

và (39) chuyển phương trình này thành một hệ thức giữa $G$ và $S$ khi $x$ ở gần $0$:

$$
2G(2x) + 2S(2x) = G(x) + S(x) + G\bigl(x/(1 + x)\bigr).
\tag{53}
$$

<!-- [Vol. 2 | Book Page 351 | PDF Page 363] -->

Các hệ số của $\lg x$ phải khớp nhau khi cả hai vế của phương trình này được khai triển thành chuỗi lũy thừa, do đó

$$
2\alpha(2x) - 4\lambda x = \alpha(x) - \lambda x + \alpha\bigl(x/(1 + x)\bigr).
\tag{54}
$$

Phương trình (54) là một hệ thức truy hồi xác định $\alpha(x)$. Thật vậy, ta hãy xét hàm $\psi(z)$ thỏa mãn

$$
\psi(z) = \frac{1}{2}\left(z + \psi\left(\frac{z}{2}\right) + \psi\left(\frac{z}{2 + z}\right)\right), \qquad \psi(0) = 0, \quad \psi'(0) = 1.
\tag{55}
$$

Khi đó (54) nói rằng

$$
\alpha(x) = \frac{3}{2}\lambda\psi(x).
\tag{56}
$$

Hơn nữa, lặp (55) cho ta

$$
\begin{aligned}
\psi(z) &= \frac{z}{2}\left(\frac{1}{1} + \frac{1}{2}\left(\frac{1}{2} + \frac{1}{2 + z}\right) + \frac{1}{4}\left(\frac{1}{4} + \frac{1}{4 + z} + \frac{1}{4 + 2z} + \frac{1}{4 + 3z}\right) + \dots\right) \\
&= \frac{z}{2}\sum_{k \ge 0} \frac{1}{2^k} \sum_{0 \le j < 2^k} \frac{1}{2^k + jz}.
\end{aligned}
\tag{57}
$$

Suy ra khai triển chuỗi lũy thừa của $\psi(z)$ là

$$
\psi(z) = \sum_{n \ge 1} (-1)^{n-1} \psi_n z^n, \qquad \psi_n = \frac{1}{2n}\sum_{k=0}^{n-1} \frac{B_k}{2^{k+1} - 1}\binom{n}{k} + \frac{\delta_{n1}}{2};
\tag{58}
$$

xem bài tập 27. Công thức này cho $\psi_n$ giống một cách đáng ngạc nhiên với một biểu thức xuất hiện trong mối liên hệ với các thuật toán cây tìm kiếm số (digital search tree), Phương trình 6.3–(18). Bài tập 28 chứng minh rằng $\psi_n = \Theta(n^{-2})$.

Bây giờ ta đã biết $\alpha(x)$, ngoại trừ hằng số $\lambda = -\rho_1$, và (50) liên hệ $\mu(x)$ với $\rho(x)$ ngoại trừ hệ số $\mu_1$. Lời giải của bài tập 25 chỉ ra rằng các hệ số của $\rho(x)$ đều có thể được biểu diễn theo $\rho_1, \rho_3, \rho_5, \dots$; hơn nữa, các hằng số $\sigma_m$ và $\tau_m$ có thể được tính bằng phương pháp dùng để giải bài tập 29, và những hệ thức phức tạp cũng thỏa mãn giữa các hệ số của các hàm $\gamma_m(x)$ và $\delta_m(x)$. Tuy nhiên, dường như không có cách nào để tính tất cả các hệ số của các hàm khác nhau tham gia vào $G(x)$ ngoài việc lặp hệ thức truy hồi (36) bằng các phương pháp số công phu.

Một khi đã tính được một xấp xỉ tốt cho $G(x)$, ta có thể ước lượng thời gian chạy trung bình tiệm cận của Thuật toán B như sau: Nếu $u \ge v$ và nếu $k$ lần dịch phải được thực hiện, đại lượng $Y = uv$ được đổi thành $Y' = (u - v)v/2^k$; do đó tỷ số $Y/Y'$ là $2^k/(1 - X)$, trong đó $X = v/u$ lớn hơn hoặc bằng $x$ với xác suất $G(x)$. Vì vậy số bit trong $uv$ giảm trung bình một lượng bằng hằng số

$$
b = \mathrm{E}\lg(Y/Y') = \sum_{k \ge 1} 2^{-k}\left(f_k(0) + \int_0^1 G(x)f_k'(x)\,dx\right),
$$

<!-- [Vol. 2 | Book Page 352 | PDF Page 364] -->

trong đó $f_k(x) = \lg\bigl(2^k/(1 - x)\bigr)$; ta có

$$
b = \sum_{k \ge 1} 2^{-k}\left(k + \int_0^1 \frac{G(x)\,dx}{(1 - x)\ln 2}\right) = 2 + \int_0^1 \frac{G(x)\,dx}{(1 - x)\ln 2}.
\tag{59}
$$

Khi rốt cuộc $u = v$, giá trị kỳ vọng của $\lg uv$ sẽ xấp xỉ $0.9779$ (xem bài tập 14); do đó tổng số chu kỳ trừ-và-dịch của Thuật toán B sẽ xấp xỉ $1/b$ nhân với giá trị ban đầu của $\lg uv$. Theo tính đối xứng, con số này vào khoảng $2/b$ nhân với giá trị ban đầu của $\lg u$. Các tính toán số được thực hiện bởi Richard Brent vào năm 1997 cho giá trị

$$
2/b = 0.70597\,12461\,01916\,39152\,93141\,35852\,88176\,66677+
\tag{60}
$$

cho hằng số cơ bản này.

Một nghiên cứu sâu hơn về các hàm này của Brigitte Vallée [công trình đang thực hiện] đã dẫn bà đến chỗ nghi ngờ rằng các hằng số $\lambda$ và $b$ có thể liên hệ với nhau qua công thức đáng kinh ngạc sau:

$$
\frac{\lambda}{b} = \frac{2\ln 2}{\pi^2}.
\tag{61}
$$

Quả nhiên, các giá trị do Brent tính toán hoàn toàn khớp với giả thuyết đầy hấp dẫn này.

Chúng ta hãy quay lại giả thiết trong (32) rằng $u$ và $v$ là số lẻ và nằm trong các khoảng $2^m \le u < 2^{m+1}$ và $2^n \le v < 2^{n+1}$. Các thử nghiệm thực nghiệm đối với Thuật toán B với vài triệu đầu vào ngẫu nhiên và với các giá trị khác nhau của $m$ và $n$ trong khoảng $29 \le m, n \le 37$ cho thấy hành vi trung bình thực tế của thuật toán được cho bởi

$$
\begin{aligned}
C &\approx \tfrac{1}{2}m + 0.203n + 1.9 - 0.4(0.6)^{m-n}, \\
D &\approx \phantom{\tfrac{1}{2}}m + 0.41n\phantom{0} - 0.5 - 0.7(0.6)^{m-n},
\end{aligned}
\qquad m \ge n,
\tag{62}
$$

với độ lệch chuẩn khá nhỏ so với các giá trị trung bình quan sát được này. Các hệ số $\frac{1}{2}$ và $1$ của $m$ trong (62) có thể được kiểm chứng một cách chặt chẽ (xem bài tập 21).

Nếu thay vào đó ta giả sử rằng $u$ và $v$ là các số nguyên *bất kỳ*, có phân phối đều và độc lập trên các khoảng

$$
1 \le u < 2^N, \qquad 1 \le v < 2^N,
\tag{63}
$$

thì ta có thể tính các giá trị trung bình của $C$ và $D$ từ dữ liệu đã cho:

$$
C \approx 0.70N + O(1), \qquad D \approx 1.41N + O(1).
\tag{64}
$$

(Xem bài tập 22.) Điều này hoàn toàn khớp với kết quả của các thử nghiệm thực nghiệm sâu hơn, được thực hiện trên vài triệu đầu vào ngẫu nhiên với $N \le 30$; các thử nghiệm sau này chỉ ra rằng ta có thể lấy

$$
C = 0.70N - 0.5, \qquad D = 1.41N - 2.7
\tag{65}
$$

làm các ước lượng khá tốt cho các giá trị đó, với phân phối đã cho của các đầu vào $u$ và $v$.

Phân tích lý thuyết trong mô hình liên tục của Brent cho Thuật toán B dự đoán rằng $C$ và $D$ sẽ tương đương tiệm cận với $2N/b$ và $4N/b$ dưới giả thiết (63), trong đó $2/b \approx 0.70597$ là hằng số trong (60). Sự trùng khớp với

<!-- [Vol. 2 | Book Page 353 | PDF Page 365] -->

thực nghiệm tốt đến mức hằng số $2/b$ của Brent ắt hẳn phải là giá trị thực sự của con số "$0.70$" trong (65), và ta nên thay $0.203$ bằng $0.206$ trong (62).

Điều này hoàn tất nghiên cứu của chúng ta về các giá trị trung bình của $C$ và $D$. Ba đại lượng còn lại xuất hiện trong thời gian chạy của Thuật toán B khá dễ phân tích; xem các bài tập 6, 7, và 8.

Bây giờ, khi đã biết xấp xỉ cách Thuật toán B hoạt động trong trường hợp trung bình, chúng ta hãy xét một kịch bản "trường hợp xấu nhất": Những giá trị nào của $u$ và $v$ theo một nghĩa nào đó là khó xử lý nhất? Nếu ta giả sử như trước rằng

$$
\lfloor\lg u\rfloor = m \qquad \text{và} \qquad \lfloor\lg v\rfloor = n,
$$

ta muốn tìm $u$ và $v$ làm cho thuật toán chạy chậm nhất. Các phép trừ tốn nhiều thời gian hơn đôi chút so với các phép dịch bit, khi tính đến các thao tác quản lý phụ trợ, vì vậy câu hỏi này có thể được diễn đạt lại bằng cách hỏi xem những đầu vào $u$ và $v$ nào đòi hỏi nhiều phép trừ nhất. Câu trả lời khá bất ngờ; giá trị lớn nhất của $C$ chính xác là

$$
\max(m, n) + 1,
\tag{66}
$$

mặc dù một phân tích ngây thơ sẽ dự đoán rằng các giá trị lớn hơn đáng kể của $C$ là có thể xảy ra (xem bài tập 35). Việc thiết lập trường hợp xấu nhất (66) khá thú vị, nên nó đã được để lại như một bài toán giải trí để độc giả tự mình tìm lời giải (xem các bài tập 36 và 37).

### BÀI TẬP

**1.** $[M21]$ Làm thế nào có thể suy ra dễ dàng (8), (9), (10), (11), và (12) từ (6) và (7)?

**2.** $[M22]$ Cho biết $u$ chia hết $v_1 v_2 \dots v_n$, hãy chứng minh rằng $u$ chia hết

$$
\gcd(u, v_1)\gcd(u, v_2)\dots\gcd(u, v_n).
$$

**3.** $[M23]$ Chứng minh rằng số cặp có thứ tự gồm các số nguyên dương $(u, v)$ sao cho $\operatorname{lcm}(u, v) = n$ bằng số các ước số của $n^2$.

**4.** $[M21]$ Cho hai số nguyên dương $u$ và $v$, hãy chứng minh rằng tồn tại các ước số $u'$ của $u$ và $v'$ của $v$ sao cho $u' \perp v'$ và $u'v' = \operatorname{lcm}(u, v)$.

**► 5.** $[M26]$ Hãy phát minh một thuật toán (tương tự như Thuật toán B) để tính ước số chung lớn nhất của hai số nguyên dựa trên biểu diễn *tam phân cân bằng* (balanced ternary) của chúng. Hãy minh họa thuật toán của bạn bằng cách áp dụng nó vào việc tính $\gcd(40902, 24140)$.

**6.** $[M22]$ Giả sử $u$ và $v$ là các số nguyên dương ngẫu nhiên, hãy tìm kỳ vọng và độ lệch chuẩn của đại lượng $A$ tham gia vào thời gian chạy của Chương trình B. (Đây là số lần dịch phải được áp dụng cho cả $u$ và $v$ trong giai đoạn chuẩn bị.)

**7.** $[M20]$ Hãy phân tích đại lượng $B$ tham gia vào thời gian chạy của Chương trình B.

**► 8.** $[M25]$ Chứng minh rằng trong Chương trình B, giá trị trung bình của $E$ xấp xỉ bằng $\frac{1}{2}C_{\text{ave}}$, trong đó $C_{\text{ave}}$ là giá trị trung bình của $C$.

**9.** $[18]$ Sử dụng Thuật toán B và tính tay, hãy tìm $\gcd(31408, 2718)$. Đồng thời tìm các số nguyên $m$ và $n$ sao cho $31408m + 2718n = \gcd(31408, 2718)$, sử dụng Thuật toán X.

<!-- [Vol. 2 | Book Page 354 | PDF Page 366] -->

**► 10.** $[HM24]$ Gọi $q_n$ là số cặp có thứ tự gồm các số nguyên $(u, v)$ nằm trong khoảng $1 \le u, v \le n$ sao cho $u \perp v$. Mục đích của bài tập này là chứng minh rằng ta có $\lim_{n\to\infty} q_n/n^2 = 6/\pi^2$, qua đó thiết lập Định lý D.
- **a)** Sử dụng nguyên lý bù trừ (Mục 1.3.3) để chỉ ra rằng

$$
q_n = n^2 - \sum_{p_1} \lfloor n/p_1 \rfloor^2 + \sum_{p_1 < p_2} \lfloor n/p_1 p_2 \rfloor^2 - \dots\,,
$$

  trong đó các tổng được lấy trên tất cả các số *nguyên tố* $p_i$.
- **b)** *Hàm Möbius* $\mu(n)$ được định nghĩa bởi các quy tắc $\mu(1) = 1$, $\mu(p_1 p_2 \dots p_r) = (-1)^r$ nếu $p_1, p_2, \dots, p_r$ là các số nguyên tố phân biệt, và $\mu(n) = 0$ nếu $n$ chia hết cho bình phương của một số nguyên tố. Chứng minh rằng $q_n = \sum_{k \ge 1} \mu(k)\lfloor n/k \rfloor^2$.
- **c)** Như một hệ quả của (b), hãy chứng minh rằng $\lim_{n\to\infty} q_n/n^2 = \sum_{k \ge 1} \mu(k)/k^2$.
- **d)** Chứng minh rằng $\bigl(\sum_{k \ge 1} \mu(k)/k^z\bigr)\bigl(\sum_{m \ge 1} 1/m^z\bigr) = 1$. *Gợi ý:* Khi các chuỗi hội tụ tuyệt đối, ta có

$$
\left(\sum_{k \ge 1} a_k/k^z\right)\left(\sum_{m \ge 1} b_m/m^z\right) = \sum_{n \ge 1} \left(\sum_{d \backslash n} a_d b_{n/d}\right) \bigg/ n^z.
$$

**11.** $[M22]$ Xác suất để $\gcd(u, v) \le 3$ là bao nhiêu? (Xem Định lý D.) Giá trị *trung bình* của $\gcd(u, v)$ là bao nhiêu?

**12.** $[M24]$ (E. Cesàro.) Nếu $u$ và $v$ là các số nguyên dương ngẫu nhiên, số lượng trung bình các ước số (dương) chung mà chúng có là bao nhiêu? [*Gợi ý:* Xem đồng nhất thức trong bài tập 10(d), với $a_k = b_m = 1$.]

**13.** $[HM23]$ Cho biết $u$ và $v$ là các số nguyên dương *lẻ* ngẫu nhiên, hãy chứng minh rằng chúng nguyên tố cùng nhau với xác suất $8/\pi^2$.

**► 14.** $[HM25]$ Giá trị kỳ vọng của $\ln\gcd(u, v)$ là bao nhiêu khi $u$ và $v$ là (a) các số nguyên dương ngẫu nhiên? (b) các số nguyên dương lẻ ngẫu nhiên?

**15.** $[M21]$ Giá trị của $v_1$ và $v_2$ là bao nhiêu khi Thuật toán X kết thúc?

**► 16.** $[M22]$ Hãy thiết kế một thuật toán để *chia $u$ cho $v$ modulo $m$*, khi cho trước các số nguyên dương $u$, $v$, và $m$, với $v$ nguyên tố cùng nhau với $m$. Nói cách khác, thuật toán của bạn cần tìm $w$, trong khoảng $0 \le w < m$, sao cho $u \equiv vw \pmod m$.

**► 17.** $[M20]$ Cho hai số nguyên $u$ và $v$ sao cho $uv \equiv 1 \pmod{2^e}$, hãy giải thích cách tính một số nguyên $u'$ sao cho $u'v \equiv 1 \pmod{2^{2e}}$. [Điều này dẫn đến một thuật toán nhanh để tính nghịch đảo của một số lẻ modulo một lũy thừa của $2$, vì ta có thể bắt đầu với một bảng gồm tất cả các nghịch đảo như vậy ứng với $e = 8$ hoặc $e = 16$.]

**► 18.** $[M24]$ Hãy chỉ ra cách mở rộng Thuật toán L (giống như Thuật toán A đã được mở rộng thành Thuật toán X) để thu được các nghiệm của (15) khi $u$ và $v$ lớn.

**19.** $[21]$ Sử dụng phương pháp trong bài học để tìm nghiệm tổng quát nguyên cho các hệ phương trình sau:

$$
\begin{array}{r@{\ }l@{\qquad\qquad\qquad}r@{\ }l}
\text{a)} & \begin{aligned}
3x + 7y + 11z &= 1 \\
5x + 7y - \phantom{0}5z &= 3
\end{aligned}
&
\text{b)} & \begin{aligned}
3x + 7y + 11z &= \phantom{-}1 \\
5x + 7y - \phantom{0}5z &= -3
\end{aligned}
\end{array}
$$

**20.** $[M37]$ Giả sử $u$ và $v$ là các số nguyên lẻ, có phân phối đều và độc lập trong các khoảng $2^m \le u < 2^{m+1}$, $2^n \le v < 2^{n+1}$. Xác suất *chính xác* để một chu kỳ trừ-và-dịch đơn lẻ trong Thuật toán B đưa $u$ và $v$ về các khoảng $2^{m'} \le u < 2^{m'+1}$, $2^{n'} \le v < 2^{n'+1}$, như một hàm của $m$, $n$, $m'$, và $n'$, là bao nhiêu?

<!-- [Vol. 2 | Book Page 355 | PDF Page 367] -->

**21.** $[HM26]$ Gọi $C_{mn}$ và $D_{mn}$ tương ứng là số bước trừ và số bước dịch trung bình trong Thuật toán B, khi $u$ và $v$ lẻ, $\lfloor\lg u\rfloor = m$, $\lfloor\lg v\rfloor = n$. Chứng minh rằng với $n$ cố định, $C_{mn} = \frac{1}{2}m + O(1)$ và $D_{mn} = m + O(1)$ khi $m \to \infty$.

**22.** $[M28]$ Tiếp tục bài tập trước, hãy chứng minh rằng nếu $C_{mn} = \alpha m + \beta n + \gamma$ với các hằng số $\alpha$, $\beta$, và $\gamma$ nào đó, thì

$$
\begin{aligned}
\sum_{1 \le n < m \le N} (N - m)(N - n) 2^{m+n-2} C_{mn} &= 2^{2N}\bigl(\tfrac{11}{27}(\alpha + \beta)N + O(1)\bigr), \\
\sum_{1 \le n \le N} (N - n)^2 2^{2n-2} C_{nn} &= 2^{2N}\bigl(\tfrac{5}{27}(\alpha + \beta)N + O(1)\bigr).
\end{aligned}
$$

**23.** $[M20]$ Xác suất để $v/u \le x$ sau $n$ chu kỳ trừ-và-dịch của Thuật toán B, khi thuật toán bắt đầu với các số nguyên ngẫu nhiên lớn, là bao nhiêu? (Ở đây $x$ là một số thực bất kỳ $\ge 0$; ta không giả sử rằng $u \ge v$.)

**24.** $[M20]$ Giả sử $u > v$ ở bước B6, và giả sử rằng tỷ số $v/u$ có phân phối giới hạn $G$ của Brent. Xác suất để $u < v$ ở lần tiếp theo gặp bước B6 là bao nhiêu?

**25.** $[M21]$ Phương trình (46) hàm ý rằng $\rho_1 = -\lambda$; hãy chứng minh rằng $\rho_2 = \lambda/2$.

**26.** $[M22]$ Chứng minh rằng khi $G(x)$ thỏa mãn (36)–(40), ta có

$$
2G(x) - 5G(2x) + 2G(4x) = G(1 + 2x) - 2G(1 + 4x) + 2G(1 + 1/x) - G(1 + 1/2x).
$$

**27.** $[M22]$ Chứng minh (58), công thức biểu diễn $\psi_n$ theo các số Bernoulli.

**28.** $[HM36]$ Nghiên cứu hành vi tiệm cận của $\psi_n$. *Gợi ý:* Xem bài tập 6.3–34.

**29.** $[HM26]$ (R. P. Brent.) Tìm $G_1(x)$, phân phối của $\min(u, v)/\max(u, v)$ sau chu kỳ trừ-và-dịch đầu tiên của Thuật toán B như được định nghĩa trong (35). *Gợi ý:* Đặt $S_{n+1}(x) = \sum_{k=1}^\infty 2^{-k} G_n\bigl(1/(1 + 2^k x)\bigr)$, và sử dụng phương pháp biến đổi Mellin cho các tổng điều hòa [xem P. Flajolet, X. Gourdon, và P. Dumas, *Theor. Comp. Sci.* **144** (1995), 3–58].

**30.** $[HM39]$ Tiếp tục bài tập trước, hãy xác định $G_2(x)$.

**31.** $[HM46]$ Chứng minh hoặc bác bỏ giả thuyết của Vallée (61).

**32.** $[HM47]$ Có tồn tại duy nhất một hàm liên tục $G(x)$ thỏa mãn (36) và (37) hay không?

**33.** $[M46]$ Hãy phân tích "thuật toán Euclid nhị phân" của Harris, được phát biểu sau Chương trình B.

**34.** $[HM49]$ Tìm một chứng minh chặt chẽ rằng mô hình của Brent mô tả hành vi tiệm cận của Thuật toán B.

**35.** $[M23]$ Xét một đồ thị có hướng với các đỉnh $(m, n)$ ứng với mọi số nguyên không âm $m, n \ge 0$, có các cung nối từ $(m, n)$ đến $(m', n')$ bất cứ khi nào một chu kỳ trừ-và-dịch của Thuật toán B có thể biến đổi các số nguyên $u$ và $v$ với $\lfloor\lg u\rfloor = m$ và $\lfloor\lg v\rfloor = n$ thành các số nguyên $u'$ và $v'$ với $\lfloor\lg u'\rfloor = m'$ và $\lfloor\lg v'\rfloor = n'$; ngoài ra còn có một đỉnh "Dừng" (Stop) đặc biệt, với các cung nối từ $(n, n)$ đến Dừng với mọi $n \ge 0$. Độ dài của đường đi dài nhất từ $(m, n)$ đến Dừng là bao nhiêu? (Điều này cho một cận trên đối với thời gian chạy tối đa của Thuật toán B.)

**► 36.** $[M28]$ Cho $m \ge n \ge 1$, hãy tìm các giá trị của $u$ và $v$ với $\lfloor\lg u\rfloor = m$ và $\lfloor\lg v\rfloor = n$ sao cho Thuật toán B đòi hỏi $m + 1$ bước trừ.

**37.** $[M32]$ Chứng minh rằng bước trừ B6 của Thuật toán B không bao giờ được thực thi quá $1 + \lfloor\lg\max(u, v)\rfloor$ lần.

**► 38.** $[M32]$ (R. W. Gosper.) Hãy chỉ ra cách sửa đổi Thuật toán B cho các số lớn, sử dụng những ý tưởng tương tự như trong Thuật toán L.

<!-- [Vol. 2 | Book Page 356 | PDF Page 368] -->

**► 39.** $[M28]$ (V. R. Pratt.) Mở rộng Thuật toán B thành một Thuật toán Y tương tự như Thuật toán X.

**► 40.** $[M25]$ (R. P. Brent và H. T. Kung.) Biến thể sau đây của thuật toán gcd nhị phân tốt hơn Thuật toán B xét trên quan điểm cài đặt phần cứng, bởi vì nó không đòi hỏi phải kiểm tra dấu của $u - v$. Giả sử rằng $u$ lẻ; $u$ và $v$ có thể dương hoặc âm.

- **K1.** [Khởi tạo.] Đặt $c \leftarrow 0$. (Bộ đếm này ước lượng hiệu số giữa $\lg|u|$ và $\lg|v|$.)
- **K2.** [Xong chưa?] Nếu $v = 0$, kết thúc với $|u|$ là kết quả.
- **K3.** [Làm cho $v$ lẻ.] Đặt $v \leftarrow v/2$ và $c \leftarrow c + 1$ không hoặc nhiều lần, cho đến khi $v$ lẻ.
- **K4.** [Làm cho $c \le 0$.] Nếu $c > 0$, tráo đổi $u \leftrightarrow v$ và đặt $c \leftarrow -c$.
- **K5.** [Thu gọn.] Đặt $w \leftarrow (u + v)/2$. Nếu $w$ chẵn, đặt $v \leftarrow w$; ngược lại đặt $v \leftarrow w - v$. Quay lại bước K2. $\blacksquare$

Chứng minh rằng bước K2 được thực hiện nhiều nhất là $2 + 2\lg\max(|u|, |v|)$ lần.

**41.** $[M22]$ Sử dụng thuật toán Euclid để tìm một công thức đơn giản cho $\gcd(10^m - 1, 10^n - 1)$ khi $m$ và $n$ là các số nguyên không âm.

**42.** $[M30]$ Tính định thức

$$
\left|\begin{matrix}
\gcd(1, 1) & \gcd(1, 2) & \dots & \gcd(1, n) \\
\gcd(2, 1) & \gcd(2, 2) & \dots & \gcd(2, n) \\
\vdots & \vdots & & \vdots \\
\gcd(n, 1) & \gcd(n, 2) & \dots & \gcd(n, n)
\end{matrix}\right|.
$$
