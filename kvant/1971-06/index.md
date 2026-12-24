---
layout: kvant_issue
title: "Kvant 1971 — Số 6"
issue_slug: "1971-06"
issue: 6
year: 1971
label: "1971 № 6"
date_label: "Tháng 6/1971"
summary: "Bản dịch tiếng Việt trọn bộ 19 chuyên mục của Tạp chí Toán – Lý Kvant số 6 năm 1971 (Xấp xỉ tốt nhất, Điôt & triôt bán dẫn, Phát triển tinh thể, Con lắc kỳ lạ, M86–M90, F98–F102, Lời giải M34–M38, F52–F58, Phương trình lôgarit, Đề thi Hóa MGU & Vật lý MFTI, Tem Galilei, Trò chơi Escott)."
permalink: /kvant/1971-06/
---

Nguồn lưu trữ bản gốc tiếng Nga: [Архив журнала «Квант» — 1971, № 6](https://www.kvant.digital/issues/1971/6/) (Viện Hàn lâm Khoa học Liên Xô và Viện Hàn lâm Khoa học Sư phạm Liên Xô).

## Mục lục

- [Về những xấp xỉ tốt nhất](#bai-1)
- [Điôt và triôt bán dẫn](#bai-2)
- [Sự phát triển của tinh thể](#bai-3)
- [Tuyết lấp đường](#bai-4)
- [Đừng tin vào mắt mình](#bai-5)
- [Lời giải các bài toán trong bài kiểm tra đầu vào Trường Toán học Từ xa (ZMSh)](#bai-6)
- [Con lắc kỳ lạ](#bai-7)
- [Bài toán М86—М90; Ф98—Ф102](#bai-8)
- [Xếp các đồng xu](#bai-9)
- [Con số kỳ lạ](#bai-10)
- [Lời giải các bài toán М34—М38; Ф52—Ф58](#bai-11)
- [Phương trình lôgarit](#bai-12)
- [Các bài toán hình học](#bai-13)
- [Cầu vồng bị thiêu rụi](#bai-14)
- [Kỳ thi viết môn toán tại Khoa Hóa học Đại học Tổng hợp Moskva (MGU) năm 1970](#bai-15)
- [Kỳ thi viết môn vật lý tại Viện Vật lý–Kỹ thuật Moskva (MFTI) năm 1970](#bai-16)
- [Đáp số, hướng dẫn và lời giải](#bai-17)
- [Những con tem tưởng niệm Galilei](#bai-18)
- [Trò chơi của Escott](#bai-19)

## Về những xấp xỉ tốt nhất {#bai-1}

*D. B. Fuks, M. B. Fuks · Kvant 1971 № 6, tr. 1–7 · [Nguyên bản](https://www.kvant.digital/issues/1971/6/fuks_fuks-o_nailuchshih_priblizheniyah-9464a5f2/)*

Làm thế nào để chọn được xấp xỉ hữu tỉ tốt nhất cho một số vô tỉ? Chẳng hạn, trong các xấp xỉ của số $$\sqrt{2}$$, giá trị nào tốt hơn: $$3/2$$, $$7/5$$ hay $$1{,}41$$? Tưởng chừng câu trả lời rất đơn giản: sai số càng nhỏ thì xấp xỉ càng tốt. Tuy nhiên, rõ ràng không hẳn như vậy; nếu không thì tại sao dù biết rất rõ năm chữ số thập phân của số $$\pi$$, chúng ta vẫn kiên trì viết $$\pi \approx 3{,}14$$! Dĩ nhiên, vấn đề là khi chọn xấp xỉ, chúng ta không chỉ muốn giảm sai số mà còn muốn giảm cả mẫu số: mẫu số càng nhỏ thì phân số càng đỡ cồng kềnh và càng tiện sử dụng — dễ nhớ, dễ thay vào các công thức khác nhau, v.v.

Bài viết của chúng tôi dành để trả lời câu hỏi này: xác định xem có thể thỏa mãn đồng thời đến mức độ nào hai yêu cầu rõ ràng mâu thuẫn nhau — tìm một xấp xỉ hữu tỉ càng chính xác càng tốt và càng ít cồng kềnh càng tốt cho một số vô tỉ cho trước.

### § 1. Hệ số chất lượng của xấp xỉ

Trước hết, ta mong muốn học cách đánh giá chất lượng của một xấp xỉ bằng một con số duy nhất (thay vì hai con số: sai số và mẫu số). Vì chúng ta muốn giảm cả sai số lẫn mẫu số, nên tự nhiên hãy lấy tích của chúng làm chỉ số chất lượng của xấp xỉ: sự nhỏ bé của tích ở một mức độ nào đó cho thấy sự nhỏ bé của các thừa số. Vì vậy, ta chấp nhận định nghĩa sau đây làm cơ sở.

**Hệ số chất lượng** của xấp xỉ $$\frac{p}{q}$$ đối với số vô tỉ $$\alpha$$ là tích của mẫu số $$q$$ với sai số $$\left\lvert \alpha - \frac{p}{q} \right\rvert$$.¹

¹ So sánh với các bài viết của N. M. Beskin trên tạp chí *Kvant* số 1, 8 năm 1970, nơi sử dụng một hệ thống thuật ngữ hơi khác.

Như vậy, chúng ta coi rằng hệ số chất lượng càng nhỏ thì xấp xỉ càng tốt. (Hệ số chất lượng không thể bằng không, vì $$\alpha$$ là số vô tỉ nên không thể bằng $$\frac{p}{q}$$.)

Để làm ví dụ, hãy tìm hệ số chất lượng của ba xấp xỉ đã nêu của số $$\sqrt{2}$$. Ta nhận được:

$$2\left\lvert \sqrt{2} - 3/2 \right\rvert \approx 2 \times 0{,}086 = 0{,}17,$$

$$5\left\lvert \sqrt{2} - 7/5 \right\rvert \approx 5 \times 0{,}014 = 0{,}07,$$

$$100\left\lvert \sqrt{2} - 1{,}41 \right\rvert \approx 100 \times 0{,}0042 = 0{,}42,$$

do đó, theo tiêu chuẩn của chúng ta, xấp xỉ tốt nhất là $$7/5$$.²

² Dĩ nhiên, chúng tôi tạm bỏ qua thực tế rằng thông thường người ta thích dùng phân số thập phân làm xấp xỉ cho các số vô tỉ, vì thực hiện các phép toán số học trên chúng tiện lợi hơn. Chính vì thế mà xấp xỉ $$1{,}41$$ vẫn được sử dụng rất rộng rãi dù có hệ số chất lượng lớn.

Bây giờ hãy thử chứng minh một vài định lý tổng quát. Chẳng hạn, rất dễ chỉ ra rằng *với mọi $$q$$ đều tồn tại xấp xỉ $$\frac{p}{q}$$ của số $$\alpha$$ có hệ số chất lượng nhỏ hơn $$1/2$$*. Thật vậy, hãy chọn số $$p$$ sao cho

$$\frac{p}{q} < \alpha < \frac{p+1}{q}.$$

Vì $$\alpha$$ là số vô tỉ nên nó không phải là trung điểm của đoạn $$\left[\frac{p}{q}, \frac{p+1}{q}\right]$$ (xem hình 1). Do đó, hoặc $$\alpha - \frac{p}{q}$$, hoặc $$\frac{p+1}{q} - \alpha$$ nhỏ hơn một nửa độ dài đoạn $$\left[\frac{p}{q}, \frac{p+1}{q}\right]$$, tức là nhỏ hơn $$\frac{1}{2q}$$.

Như vậy, khẳng định của chúng ta đã được chứng minh.

![Hình 1. Vị trí của số vô tỉ trên đoạn từ p/q đến (p+1)/q](/public/kvant/1971-06/figures/scan-0002.jpg)

*Hình 1.*

Một sự kiện sâu sắc hơn đáng kể là

**Định lý 1.** *Với mọi số vô tỉ $$\alpha$$ và với số $$N$$ lớn tùy ý, tồn tại vô hạn phân số khác nhau $$\frac{p}{q}$$ có hệ số chất lượng nhỏ hơn $$\frac{1}{N}$$, tức là thỏa mãn $$q\left\lvert \alpha - \frac{p}{q} \right\rvert < \frac{1}{N}$$.*

Định lý này tạo thành kết quả chính của bài viết. Việc chứng minh nó sẽ được hoàn tất ở § 4. Chứng minh của chúng tôi có lẽ không phải là ngắn nhất, nhưng chúng tôi ưu tiên nó vì tính trực quan hình học, cũng như vì nó dựa trên những ý tưởng tự bản thân đã rất thú vị.

![Hình 2. Lưới tạo bởi các họ đường thẳng song song l và m](/public/kvant/1971-06/figures/scan-0002.jpg)

*Hình 2.*

Chúng tôi sẽ chứng minh định lý này nhờ vào cái gọi là *lưới*.

### § 2. Lưới

Giả sử trên mặt phẳng cho hai đường thẳng cắt nhau $$l_0$$ và $$m_0$$, và ngoài ra, cố định hai đoạn thẳng đơn vị (tỉ lệ): $$a$$ và $$b$$. Về hai phía của đường thẳng $$l_0$$, ta kẻ các đường thẳng song song $$l_{\pm 1}, l_{\pm 2}, \dots$$ cách nó các khoảng $$a, 2a, \dots$$. Tương tự, về hai phía của $$m_0$$, ở các khoảng cách $$b, 2b, \dots$$, ta kẻ các đường thẳng $$m_{\pm 1}, m_{\pm 2}, \dots$$. Ta đánh dấu tất cả các giao điểm của các đường thẳng $$l_i$$ với các đường thẳng $$m_j$$. Tập hợp các điểm này được gọi là *lưới* (hình 2).

![Hình 3. Cùng một lưới có thể nhận được từ hai họ đường thẳng khác nhau](/public/kvant/1971-06/figures/scan-0003.jpg)

*Hình 3.*

Cần nhấn mạnh rằng chúng ta gọi tập hợp các giao điểm của các đường thẳng là lưới, chứ không tính bản thân các đường thẳng đó vào lưới. Điều này rất quan trọng, bởi vì cùng một lưới có thể thu được từ những họ đường thẳng hoàn toàn khác nhau. Chẳng hạn, lưới vẽ trên hình 3 thu được khi lấy giao điểm của họ đường thẳng màu xanh cũng như của họ đường thẳng màu đỏ.

Không cần phải tìm ví dụ về lưới ở đâu xa. Các giao điểm của các dòng kẻ trong vở «ô li» tạo thành một lưới. Trong khi đó, các điểm tương tự trong vở tập viết của học sinh lớp một lại không tạo thành lưới — khoảng cách giữa các đường kẻ ngang liền kề không bằng nhau (hình 4).

![Hình 4. Ví dụ về lưới (bên trái) và không phải lưới (bên phải)](/public/kvant/1971-06/figures/scan-0003.jpg)

*Hình 4.*

Hãy cố định trên mặt phẳng hai họ đường thẳng $$l_i, m_j$$ và ký hiệu lưới dựng bởi chúng là $$R$$.

**Định lý 2 (tính chất hình bình hành).** *Nếu $$ABCD$$ là hình bình hành và các điểm $$A, B, C$$ thuộc lưới $$R$$, thì điểm $$D$$ cũng thuộc lưới này.*

*Chứng minh.* Ta phải chứng minh rằng điểm $$D$$ nằm trên một trong các đường thẳng $$l$$ và trên một trong các đường thẳng $$m$$. Cả hai khẳng định đều được chứng minh hoàn toàn như nhau, nên ta chỉ cần chứng minh khẳng định thứ nhất.

Vì các điểm $$A, B, C$$ thuộc lưới nên mỗi điểm đều nằm trên một đường thẳng $$l$$ nào đó; giả sử $$A$$ nằm trên $$l_i$$, $$B$$ nằm trên $$l_j$$, $$C$$ nằm trên $$l_k$$ (xem hình 5). Từ điểm $$A$$ hạ đường vuông góc $$AE$$ xuống đường thẳng $$l_j$$, từ điểm $$D$$ hạ đường vuông góc $$DF$$ xuống đường thẳng $$l_k$$. Vì $$BA \parallel CD$$, $$l_j \parallel l_k$$ và $$AE \parallel DF$$ (cùng vuông góc với các đường thẳng song song), nên hai tam giác $$BAE$$ và $$CDF$$ đồng dạng. Hơn nữa, vì $$BA = CD$$ nên hai tam giác này bằng nhau. Suy ra $$AE = DF$$. Nhưng độ dài đoạn thẳng $$AE$$ chính là khoảng cách giữa các đường thẳng $$l_i$$ và $$l_j$$, tức là $$AE = a\lvert i - j \rvert$$. Do đó, đường thẳng kẻ qua điểm $$D$$ song song với các đường thẳng $$l$$ cách $$l_k$$ một khoảng $$DF = AE = a\lvert i - j \rvert$$, là một bội số của $$a$$, và đường thẳng này là một trong các đường thẳng $$l$$ (chính xác hơn là đường thẳng $$l_{k+i-j}$$).

Định lý đã được chứng minh.

![Hình 5. Minh họa chứng minh định lý về tính chất hình bình hành](/public/kvant/1971-06/figures/scan-0004.jpg)

*Hình 5.*

![Hình 6. Lưới đặc biệt R gắn với số vô tỉ alpha](/public/kvant/1971-06/figures/scan-0004.jpg)

*Hình 6.*

Chúng ta sẽ không cần đến các tính chất khác của lưới. Dưới đây là một vài tính chất không kèm chứng minh — để bạn đọc tự suy ngẫm:

1. *Nếu các đỉnh của một hình bình hành thuộc lưới $$R$$, thì diện tích của hình bình hành đó là bội số của tích $$ab$$.*

*Định nghĩa.* Hình bình hành có các đỉnh thuộc lưới $$R$$ và có diện tích bằng $$ab$$ được gọi là *hình bình hành cơ sở* của lưới $$R$$.

Chẳng hạn, tất cả các hình bình hành mà các đường thẳng $$l_i, m_j$$ chia mặt phẳng ra đều là các hình bình hành cơ sở.

2. *Để một hình bình hành có các đỉnh thuộc lưới là hình bình hành cơ sở, điều kiện cần và đủ là bên trong hình bình hành đó và trên các cạnh của nó không chứa điểm nào của lưới ngoài bốn đỉnh.*

3. *Mọi hình bình hành trên mặt phẳng đều là hình bình hành cơ sở của một và chỉ một lưới.*

### § 3. Mối liên hệ giữa lưới và các xấp xỉ hữu tỉ

Bây giờ hãy quay lại mục tiêu ban đầu của chúng ta: tìm các xấp xỉ cho số vô tỉ $$\alpha$$. Trước hết, ta sẽ gắn với số $$\alpha$$ một lưới đặc biệt.

Thiết lập trên mặt phẳng một hệ tọa độ vuông góc. Làm các đường thẳng $$m_0, m_{\pm 1}, m_{\pm 2}, \dots$$, ta lấy các đường thẳng song song với trục $$Ox$$ và đi qua các điểm $$(0, 0), (0, \pm 1), (0, \pm 2), \dots$$ (phương trình đường thẳng $$m_q$$: $$y = q$$). Làm đường thẳng $$l_0$$, ta lấy đường thẳng đi qua các điểm $$(0, 0)$$ và $$(\alpha, 1)$$; phương trình của nó là: $$x = \alpha y$$. Cuối cùng, làm các đường thẳng $$l_{\pm 1}, l_{\pm 2}, \dots$$, ta lấy các đường thẳng song song với $$l_0$$ và đi qua các điểm $$(\pm 1, 0), (\pm 2, 0), \dots$$ (phương trình đường thẳng $$l_p$$: $$x = \alpha y - p$$). Lưới này được vẽ trên hình 6. Ta cố định ký hiệu «$$R$$» cho lưới này.

Hóa ra, câu hỏi phân số $$\frac{p}{q}$$ là xấp xỉ tốt đến mức nào cho số $$\alpha$$ có thể quy về câu hỏi về vị trí trên mặt phẳng của giao điểm hai đường thẳng $$l_p$$ và $$m_q$$. Thật vậy, hãy tìm tọa độ của điểm này. Có thể làm điều đó bằng các công cụ hình học sơ cấp hoặc bằng cách giải hệ phương trình của hai đường thẳng:

$$\begin{cases} x = \alpha y - p & (l_p), \\ y = q & (m_q). \end{cases}$$

Ta nhận được tọa độ của giao điểm là: $$\alpha q - p, \; q$$. Ta thấy tung độ của điểm này bằng mẫu số của phân số $$\frac{p}{q}$$. Còn hoành độ của nó bằng $$\alpha q - p = q\left(\alpha - \frac{p}{q}\right)$$. Như vậy, giá trị tuyệt đối của hoành độ trùng với hệ số chất lượng của xấp xỉ; và nó dương nếu $$\alpha > \frac{p}{q}$$ (hay $$\frac{p}{q}$$ là xấp xỉ «thiếu»), và âm nếu $$\alpha < \frac{p}{q}$$ (hay $$\frac{p}{q}$$ là xấp xỉ «thừa»). Lưu ý rằng vì $$\alpha$$ vô tỉ nên chắc chắn $$\alpha \neq \frac{p}{q}$$, do đó không có điểm nào của lưới, ngoài điểm $$(0, 0)$$, rơi lên trục $$Oy$$.

Vậy, *mỗi điểm của lưới nằm phía trên trục $$Ox$$ (ta chỉ xét trường hợp $$q > 0$$) ứng với một xấp xỉ hữu tỉ của số $$\alpha$$; khi đó khoảng cách từ điểm này đến trục $$Ox$$ là mẫu số của xấp xỉ; khoảng cách từ nó đến trục $$Oy$$ là hệ số chất lượng của xấp xỉ; nếu điểm nằm bên phải (bên trái) trục $$Oy$$ thì xấp xỉ tương ứng là xấp xỉ thiếu (xấp xỉ thừa).*

### § 4. Chứng minh định lý chính

Chúng ta sẽ chứng minh một mệnh đề mạnh hơn định lý chính.

**Định lý 3.** *Với mọi số tự nhiên $$N, k$$, tồn tại ít nhất $$k$$ phân số khác nhau $$\frac{p}{q}$$ sao cho*

$$\text{a) } q \leqslant Nk, \qquad \text{b) } q\left\lvert \alpha - \frac{p}{q} \right\rvert < \frac{1}{N}.$$

(Việc Định lý 1 suy ra từ Định lý 3 là hiển nhiên: $$k$$ có thể lớn tùy ý, nên tổng cộng có vô hạn xấp xỉ có hệ số chất lượng nhỏ hơn $$1/N$$.)

*Chứng minh.* Hãy xem khẳng định của chúng ta có nghĩa là gì đối với lưới $$R$$ được dựng ở § 3. Như ta đã thấy, các xấp xỉ ứng với các điểm của lưới này, trong đó mẫu số bằng tung độ, còn hệ số chất lượng bằng giá trị tuyệt đối của hoành độ các điểm đó. Như vậy, ta cần chứng minh rằng tồn tại $$k$$ điểm của lưới $$R$$ nằm bên trong hình chữ nhật $$P$$ xác định bởi các bất đẳng thức: $$-\frac{1}{N} < x < \frac{1}{N}$$, $$0 < y < kN + 1$$ (xem hình 7).

![Hình 7. Hình chữ nhật P với chiều rộng từ -1/N đến 1/N và chiều cao kN+1](/public/kvant/1971-06/figures/scan-0005.jpg)

*Hình 7.*

Để chứng minh, ta xét hình chữ nhật rộng hơn $$\widetilde{P}$$: $$-\frac{1}{2} < x < \frac{1}{2}$$, $$0 < y < kN + 1$$ (hình 8). Bên trong hình chữ nhật này có đúng $$kN$$ điểm của lưới $$R$$. Thật vậy, trên mỗi đường thẳng $$y = 1, y = 2, \dots, y = kN$$, các điểm của lưới nằm cách nhau từng khoảng bằng $$1$$; do đó có đúng một điểm của lưới nằm trên đoạn thẳng của mỗi đường này bị cắt bởi hình chữ nhật $$\widetilde{P}$$ (các điểm của lưới không rơi lên cạnh thẳng đứng của hình chữ nhật $$\widetilde{P}$$ vì hoành độ của chúng vô tỉ). Ta chia hình chữ nhật $$\widetilde{P}$$ thành $$N$$ hình chữ nhật bằng nhau $$p_1, p_2, \dots, p_N$$ có đáy bằng $$\frac{1}{N}$$.

Rõ ràng, hoặc trong mỗi hình chữ nhật nhỏ nằm đúng $$k$$ điểm của lưới, hoặc trong một trong số chúng (giả sử là $$p_m$$) nằm ít nhất $$k + 1$$ điểm của lưới (giả sử là $$A_0, A_1, \dots, A_k$$).

![Hình 8. Hình chữ nhật mở rộng chia thành N hình chữ nhật bằng nhau](/public/kvant/1971-06/figures/scan-0006.jpg)

*Hình 8.*

Trong trường hợp thứ nhất, định lý cần chứng minh thu được ngay lập tức: hình chữ nhật $$P$$ hiển nhiên chứa một trong các hình chữ nhật $$p_i$$, nghĩa là trong đó có $$k$$ điểm của lưới.

Trong trường hợp thứ hai, ta thực hiện phép dựng sau (hình 9). Để cho xác định, giả sử $$A_0$$ là điểm thấp nhất trong các điểm $$A_0, \dots, A_k$$. Nối điểm $$A_0$$ với điểm $$O$$ và từ các điểm $$A_1, \dots, A_k$$ kẻ các đoạn thẳng bằng và song song với $$A_0O$$. Giả sử đó là các đoạn thẳng $$A_1B_1, \dots, A_kB_k$$.

Các điểm $$B_1, \dots, B_k$$ thuộc lưới $$R$$; thật vậy, hình $$A_0OB_iA_i$$ với $$1 \leqslant i \leqslant k$$ là hình bình hành (vì $$A_0O \parallel A_iB_i, A_0O = A_iB_i$$) và các điểm $$A_0, O, A_i$$ thuộc $$R$$; do đó, theo tính chất hình bình hành (Định lý 2), $$B_i$$ cũng thuộc $$R$$.

Các điểm $$B_1, \dots, B_k$$ nằm trong hình chữ nhật $$P$$. Thật vậy, với $$1 \leqslant i \leqslant k$$, các đoạn $$A_0A_i$$ và $$OB_i$$ bằng và song song nên có hình chiếu lên trục $$Ox$$ bằng nhau. Nhưng đoạn $$A_0A_i$$ nằm trong hình chữ nhật $$p_m$$ nên hình chiếu của nó lên trục $$Ox$$ nhỏ hơn $$\frac{1}{N}$$. Do đó, hoành độ của điểm $$B_i$$ có giá trị tuyệt đối nhỏ hơn $$\frac{1}{N}$$, tức là $$B_i$$ nằm trong $$P$$. Vậy $$B_1, \dots, B_k$$ là $$k$$ điểm của lưới nằm trong hình chữ nhật $$P$$. Định lý đã được chứng minh.

![Hình 9. Phép dựng các điểm B từ A trong hình chữ nhật P](/public/kvant/1971-06/figures/scan-0006.jpg)

*Hình 9.*

### § 5. Kết luận

Từ Định lý 3 có thể rút ra những hệ quả khác khá thú vị. Chẳng hạn như hệ quả sau:

**Định lý 4.** *Tồn tại vô hạn phân số $$\frac{p}{q}$$ sao cho*

$$\left\lvert \alpha - \frac{p}{q} \right\rvert < \frac{1}{q^2}.$$

*Chứng minh.* Trong Định lý 3, áp dụng $$k = 1$$. Khi đó, theo định lý này, với mỗi $$N$$ tồn tại một xấp xỉ $$\frac{p}{q}$$ của số $$\alpha$$ sao cho $$q \leqslant N$$ và

$$q\left\lvert \alpha - \frac{p}{q} \right\rvert < \frac{1}{N}.$$

Vì $$q \leqslant N$$ nên $$\frac{1}{q} \geqslant \frac{1}{N}$$, suy ra $$q\left\lvert \alpha - \frac{p}{q} \right\rvert < \frac{1}{q}$$, do đó

$$\left\lvert \alpha - \frac{p}{q} \right\rvert < \frac{1}{q^2}.$$

Chỉ còn cần khẳng định rằng có vô hạn phân số như vậy. Nếu chỉ có hữu hạn phân số, ta có thể chọn trong số đó phân số gần $$\alpha$$ nhất, tức là có phân số $$\frac{p_0}{q_0}$$ sao cho $$\left\lvert \alpha - \frac{p_0}{q_0} \right\rvert < \frac{1}{q_0^2}$$, nhưng không còn phân số nào gần $$\alpha$$ hơn $$\frac{p_0}{q_0}$$ thỏa mãn bất đẳng thức tương tự. Khi đó ta lấy số $$N$$ lớn hơn $$\left\lvert \alpha - \frac{p_0}{q_0} \right\rvert^{-1}$$ và nhờ Định lý 3 tìm được, như trên, một xấp xỉ $$\frac{p}{q}$$ của số $$\alpha$$ sao cho

$$\left\lvert \alpha - \frac{p}{q} \right\rvert < \frac{1}{q^2}$$

đồng thời

$$\left\lvert \alpha - \frac{p}{q} \right\rvert < q\left\lvert \alpha - \frac{p}{q} \right\rvert < \frac{1}{N} < \left\lvert \alpha - \frac{p_0}{q_0} \right\rvert.$$

Ta đi đến mâu thuẫn.

Định lý vừa chứng minh gợi ra suy nghĩ rằng có lẽ ta có thể đánh giá chất lượng xấp xỉ một cách khắt khe hơn, bằng cách lấy số $$q^2\left\lvert \alpha - \frac{p}{q} \right\rvert$$ làm hệ số chất lượng của xấp xỉ $$\frac{p}{q}$$. Như thấy từ Định lý 4, mọi số vô tỉ đều có vô hạn xấp xỉ với hệ số chất lượng kiểu này nhỏ hơn đơn vị.

Tuy nhiên, định lý tương tự Định lý 1 với định nghĩa mới về hệ số chất lượng lại không còn đúng nữa. Kết quả mạnh nhất có thể đạt được ở đây là định lý Hurwitz — Borel cổ điển. Định lý này được phát biểu như sau:

*Với mọi số vô tỉ $$\alpha$$, tồn tại vô hạn xấp xỉ $$\frac{p}{q}$$ thỏa mãn*

$$\left\lvert \alpha - \frac{p}{q} \right\rvert < \frac{1}{q^2\sqrt{5}}.$$

Đồng thời, số $$\sqrt{5}$$ trong phát biểu này không thể tăng lên được nữa: tồn tại những số vô tỉ mà với chúng chỉ có hữu hạn xấp xỉ có hệ số chất lượng (theo nghĩa mới) nhỏ hơn $$\frac{1}{\sqrt{5}}$$.

Nảy sinh một câu hỏi thú vị: vậy đó là những số vô tỉ nào mà lại bị xấp xỉ bởi các số hữu tỉ kém hơn các số khác? Hóa ra có vô hạn số như vậy; chẳng hạn, một trong số đó bằng $$\frac{\sqrt{5} - 1}{2}$$.

Việc chứng minh định lý Hurwitz — Borel và các làm chặt của nó được thực hiện bằng cùng những công cụ như chứng minh Định lý 1 của chúng tôi, chỉ cần phân tích tinh tế hơn một chút về lưới $$R$$. Chúng tôi sẽ kể về điều này trong bài viết tiếp theo.

## Điôt và triôt bán dẫn {#bai-2}

*M. A. Fedorov · Kvant 1971 № 6, tr. 8–15 · [Nguyên bản](https://www.kvant.digital/issues/1971/6/fedorov-poluprovodnikovyie_diodyi_i_triodyi-2b5ecbd0/)*

*Bài viết này nói về hoạt động của điôt và triôt bán dẫn (tranzito) — những thiết bị điện tử kỳ diệu mà việc phát minh ra chúng chỉ trở nên khả thi sau khi nghiên cứu công phu các tính chất của một loại vật chất đặc biệt là chất bán dẫn. Được chế tạo cách đây vài chục năm, ngày nay các thiết bị này đã trở thành những linh kiện không thể thiếu trong rất nhiều dụng cụ vật lý và kỹ thuật vô tuyến.*

### Chất dẫn điện, chất bán dẫn và chất điện môi

Trước khi nói về điôt bán dẫn và tranzito, chúng ta hãy tìm hiểu chất bán dẫn là gì, cấu trúc bên trong của chúng ra sao và chúng có những tính chất nào.

Trong số rất nhiều chất bán dẫn được biết đến trong tự nhiên, hai chất được nghiên cứu kỹ nhất là silic và gecmani. Đây là các nguyên tố đứng ở ô số 14 và 32 trong bảng tuần hoàn Mendeleev.

Nói một cách chặt chẽ, chất bán dẫn là những chất điện môi, chỉ có điều là chất điện môi rất yếu. Yếu theo nghĩa là không khó để biến chúng thành chất dẫn điện. Có một số cách để làm điều này. Những cách chính là: chiếu xạ, bắn phá chất bán dẫn bằng các hạt nhanh, nung nóng và pha thêm các tạp chất thích hợp vào chất bán dẫn.

Như đã biết, chất điện môi không dẫn dòng điện, tức là chúng là chất cách điện. Nếu tạo ra một hiệu điện thế giữa hai đầu mẫu điện môi và đo dòng điện, dòng điện sẽ bằng không. Điều này được giải thích bởi bên trong mẫu không có các hạt mang điện tự do, chẳng hạn như electron, để dưới tác dụng của điện trường có thể di chuyển từ đầu này sang đầu kia của mẫu và tạo ra dòng điện. Các nguyên tử của chất điện môi giữ chặt tất cả các electron của mình và nếu có nhả chúng ra thì cũng chỉ để đổi lấy một electron khác từ nguyên tử lân cận.

Tình hình trong kim loại thì khác. Phần lớn các electron ở đó cũng cư xử giống như electron trong chất điện môi. Tuy nhiên, một số electron ở xa hạt nhân mang điện dương và liên kết yếu với chúng, khi hình thành tinh thể lại có được sự tự do đến mức có thể lang thang khắp toàn bộ tinh thể. Các electron này được gọi là *electron tự do*, hay *electron dẫn*. Nếu đặt kim loại vào trong điện trường, thì các electron tự do này (vì mang điện tích âm) sẽ chuyển động ngược chiều điện trường. Điện trường giống như một cơn gió, thổi dạt chúng về phía biên của mẫu. Điện kế mắc vào mẫu kim loại đó sẽ ghi nhận dòng điện.

Như vậy, chất điện môi không dẫn điện vì trong nó không có các hạt mang điện tự do có thể di chuyển tự do trong mẫu dưới tác dụng của điện trường.

Nhưng chính chúng ta có thể tạo ra các hạt mang điện như thế. Một cách là tác động lên nguyên tử của chất điện môi bằng một «dụng cụ» thích hợp nào đó, chẳng hạn một lượng tử ánh sáng — phôtôn. Ta chiếu ánh sáng thường, hoặc tốt hơn nữa là tia X vì chúng có năng lượng lớn hơn, vào chất điện môi để đánh bật các electron ra khỏi các nguyên tử tạo nên tinh thể. Bằng cách này, ta có thể tạo ra các electron tự do trong chất điện môi và biến nó thành chất dẫn điện. Rõ ràng, năng lượng cần thiết để giải phóng electron trước hết phụ thuộc vào loại nguyên tử tạo nên tinh thể và cách các nguyên tử đó sắp xếp trong tinh thể. Nói cách khác, năng lượng này khác nhau đối với các tinh thể khác nhau. Năng lượng tối thiểu cần thiết để tách một electron ra khỏi nguyên tử và biến nó thành electron tự do gọi là *khe năng lượng* (độ rộng vùng cấm) của chất điện môi đó. Nếu chiếu vào tinh thể một bức xạ có năng lượng lượng tử thấp hơn năng lượng tối thiểu cần để giải phóng electron, thì không một electron nào bị đánh bật ra và chất điện môi vẫn là chất cách điện.

Sự khác nhau giữa chất điện môi và chất bán dẫn chính là ở độ lớn của khe năng lượng. Các chất điện môi có khe năng lượng đủ nhỏ được gọi là chất bán dẫn. Khe năng lượng ở chất bán dẫn nhỏ hơn khoảng 10 lần so với các chất điện môi điển hình, chẳng hạn như kim cương. Độ rộng khe năng lượng của kim cương bằng $$7\text{ eV}$$, trong khi đối với gecmani là $$0{,}72\text{ eV}$$, và đối với silic là $$1{,}1\text{ eV}$$.¹ Như vậy, để biến một chất bán dẫn thành chất dẫn điện, chỉ cần truyền cho các electron của nó một năng lượng tương đối nhỏ.

¹ $$1$$ electron-vôn ($$1\text{ eV}$$) là năng lượng mà electron thu được khi đi qua hiệu điện thế $$1$$ vôn. $$1\text{ eV} = 1{,}6 \cdot 10^{-19}\text{ J}$$.

Bây giờ hãy tưởng tượng chúng ta nung nóng chất điện môi. Khi nhiệt độ tăng, năng lượng trung bình của các electron tăng lên, và nhiều electron sẽ có đủ năng lượng để vượt qua khe năng lượng. Kết quả là số lượng electron tự do ngày càng tăng; hơn nữa, sự xuất hiện các electron tự do xảy ra càng thường xuyên khi nhiệt độ càng cao, và dĩ nhiên thường xuyên nhất ở những tinh thể có khe năng lượng nhỏ hơn, tức là ở chất bán dẫn. Chính vì vậy mà người ta gọi chúng là chất bán dẫn: ở nhiệt độ đủ cao (ví dụ, nhiệt độ phòng $$\sim 300\text{ K}$$) chúng là chất dẫn điện, còn khi hạ nhiệt độ chúng lại biến thành chất điện môi. Một máy thu thanh dùng tranzito sẽ ngừng hoạt động trong cái lạnh cắt da cắt thịt, vì các chất bán dẫn dùng trong tranzito của nó đã biến thành những chất cách điện thực thụ.

### Electron và lỗ trống

Giả sử bằng một cách nào đó ta đánh bật một electron ra khỏi nguyên tử của chất điện môi và nó bay đi xa nguyên tử đó. Trong tinh thể tại vị trí ấy hình thành sự thiếu hụt electron hay, như người ta gọi, một *lỗ trống*. Điều thú vị là lỗ trống không đứng yên một chỗ mà bắt đầu chuyển động và nói chung cư xử giống như một hạt mang điện dương. Quá trình đó diễn ra như sau.

Khi một nguyên tử nào đó thiếu electron, một electron có thể nhảy sang từ nguyên tử lân cận vốn đang có đúng đủ số electron cần thiết (hình 1, *a*). Nhưng khi đó sự thiếu hụt electron lại xuất hiện ở nguyên tử lân cận, tức là lỗ trống đã dịch chuyển sang nguyên tử lân cận (hình 1, *b*). Dĩ nhiên, trên thực tế chính các electron từ những nguyên tử đã lấp đầy nhảy sang các nguyên tử lân cận chưa lấp đầy, nhưng nói về chuyển động của lỗ trống lại tiện lợi hơn nhiều. Dù sao cũng chỉ có một lỗ trống, nhưng nó phản ánh chuyển động của rất nhiều electron. Chuyển động của lỗ trống giống như chuyển động của một hạt mang điện dương, bởi vì nếu dưới tác dụng của điện trường các electron di chuyển về một phía, thì «sự thiếu hụt» của chúng lại di chuyển về phía ngược lại.

![Hình 1. Cơ chế dịch chuyển của lỗ trống trong tinh thể bán dẫn](/public/kvant/1971-06/figures/scan-0010.jpg)

*Hình 1.*

Sẽ rất hữu ích nếu nhấn mạnh sự khác biệt giữa hành vi của kim loại và chất bán dẫn trong điện trường. Dòng điện trong kim loại chỉ do các electron tự do tạo nên. Kim loại có cấu trúc sao cho bên trong nó luôn sẵn có một số lượng nào đó các electron tự do. Trong khi đó, ở chất bán dẫn khi nhiệt độ đủ thấp không có electron tự do nào. Chúng ta có thể tạo ra các electron tự do đó. Nhưng đồng thời, khi tách electron khỏi nguyên tử và trả lại tự do cho nó, ta cũng tạo ra một lỗ trống. Sau đó các electron và lỗ trống này chuyển động độc lập với nhau. Do đó, dòng điện trong chất bán dẫn bao gồm dòng electron và dòng lỗ trống.

Có thể xảy ra trường hợp một electron tự do và một lỗ trống gặp nhau, tức là trong quá trình chuyển động qua tinh thể, electron bắt gặp một nguyên tử vừa đúng đang thiếu electron. Nó sẽ chiếm chỗ trống này, và ngay lúc đó cả electron lẫn lỗ trống đều biến mất. Trong trường hợp này người ta nói rằng đã xảy ra sự *tái hợp*. Bạn có quyền hỏi: vậy thì tạo ra electron và lỗ trống làm gì nếu sớm muộn chúng cũng tự tiêu diệt lẫn nhau một cách đơn giản như thế? Thứ nhất, khi đặt điện trường vào, electron và lỗ trống là những hạt mang điện tích trái dấu nên chuyển động ngược chiều nhau, và ta có thể ghi nhận dòng điện mà chúng tạo ra ngay trước khi chúng kịp tái hợp. Thứ hai, ta không đánh bật electron ra khỏi *mọi* nguyên tử, mà chẳng hạn chỉ từ một trong số một nghìn nguyên tử. Khi đó ta vẫn tạo ra được dòng điện đáng kể (vì trong mỗi xentimét khối tinh thể có xấp xỉ $$10^{23}$$ nguyên tử) đồng thời để lại đủ không gian tự do cho electron và lỗ trống chuyển động.

Các tinh thể bán dẫn được nuôi cực kỳ tinh khiết. Điều này cũng nhằm mục đích không có gì cản trở chuyển động của các electron và lỗ trống.

### Đôno và axepter

Còn tồn tại một cách khác để tạo ra các electron tự do trong chất bán dẫn. Hãy tưởng tượng một tinh thể gecmani trong đó một nguyên tử gecmani được thay thế bằng một nguyên tử asen. Nguyên tử gecmani có hóa trị 4, còn nguyên tử asen có hóa trị 5. Khi nguyên tử asen nằm trong vòng vây của các nguyên tử gecmani, electron thứ năm của asen liên kết với nó rất yếu (hình 2). Để tách electron đó ra, chỉ cần năng lượng $$0{,}1\text{ eV}$$, không vượt quá năng lượng nhiệt của tinh thể. Như vậy, một trong các electron của nguyên tử asen trở thành tự do và lang thang khắp tinh thể. Bằng cách pha vào chất bán dẫn những tạp chất có hóa trị cao hơn, ta luôn có thể thu được một số lượng đủ lớn các hạt mang điện âm. Trong trường hợp này, các nguyên tử tạp chất gọi là *đôno* (chất cho), còn bản thân chất bán dẫn chứa tạp chất loại đôno gọi là chất bán dẫn *loại n*.

![Hình 2. Nguyên tử tạp chất cho asen trong tinh thể gecmani](/public/kvant/1971-06/figures/scan-0011.jpg)

*Hình 2.*

![Hình 3. Nguyên tử tạp chất nhận nhôm trong tinh thể gecmani](/public/kvant/1971-06/figures/scan-0011.jpg)

*Hình 3.*

Ta cũng có thể đưa các nguyên tử hóa trị ba, chẳng hạn như nhôm, vào trong tinh thể gecmani. Để bám chắc trong tinh thể gecmani, nguyên tử nhôm cần có bốn electron lớp ngoài cùng, do đó nó bắt giữ electron còn thiếu từ các nguyên tử gecmani lân cận (hình 3). Trong tinh thể hình thành một lỗ trống. Các nguyên tử tạp chất loại này gọi là *axepter* (chất nhận),² còn chất bán dẫn đó gọi là chất bán dẫn *loại p*.

² Từ gốc «axepter» — nhận, tiếp nhận.

Các chất bán dẫn loại *n* và loại *p* tương ứng có số lượng dư thừa các hạt mang điện âm hoặc dương. Dư thừa là so với các electron và lỗ trống được tạo ra bởi kích thích nhiệt. Tuy nhiên, điện tích tổng cộng của mỗi chất bán dẫn dĩ nhiên vẫn bằng không, vì tinh thể của chúng được tạo thành từ các nguyên tử trung hòa. Điện tích âm của các electron trong chất bán dẫn loại *n* được bù trừ bởi các tâm đôno mang điện dương bị gắn chặt tại các nút mạng tinh thể, chẳng hạn các nguyên tử asen. Trong chất bán dẫn loại *p*, điện tích dương của các lỗ trống được cân bằng bởi điện tích âm của các tâm axepter.

### Lớp chuyển tiếp giữa các chất bán dẫn

Hãy lấy hai mẫu gecmani khác nhau (loại *p* và loại *n*) và áp sát chúng vào nhau.³ Chúng ta quan tâm điều gì sẽ xảy ra ở ranh giới phân chia (hình 4).

³ Trong trường hợp này người ta nói rằng đã tạo ra một *lớp chuyển tiếp p—n*.

![Hình 4. Các hạt mang điện trong vùng p và vùng n khi vừa tiếp xúc](/public/kvant/1971-06/figures/scan-0012.jpg)

*Hình 4.*

![Hình 5. Điện tích và điện trường tại lớp chuyển tiếp p—n ở trạng thái cân bằng](/public/kvant/1971-06/figures/scan-0012.jpg)

*Hình 5.*

Trước khi tạo tiếp xúc giữa hai mẫu, các electron trong vùng *n* và các lỗ trống trong vùng *p*, khi tiến đến biên của mẫu, đều bị phản xạ trở lại vào sâu bên trong chất bán dẫn. Ngay khi lớp chuyển tiếp hình thành, tình hình thay đổi. Các electron từ vùng *n* chuyển động hướng về ranh giới phân chia có thể nhảy sang vùng *p*. Tương tự, các lỗ trống từ vùng *p* thấm sang vùng *n*. Cả hai quá trình này đều tác động theo cùng một hướng: chúng có xu hướng tích điện dương cho gecmani loại *n* và tích điện âm cho gecmani loại *p*. Thật vậy, vùng *n* — vốn có điện tích tổng cộng bằng không trước khi tạo lớp chuyển tiếp — nay bị tích điện dương do nhường các electron mang điện âm sang vùng *p*. Các lỗ trống mang điện dương đi từ vùng *p* sang chỉ càng góp phần vào việc đó. Còn gecmani loại *p* vừa do nhận thêm electron vừa do mất đi lỗ trống nên mang điện tích âm.

Tuy nhiên, toàn bộ quá trình này sớm muộn cũng phải dừng lại. Khi gecmani loại *n* đã tích điện dương và gecmani loại *p* tích điện âm, sẽ hình thành giống như một tụ điện, và tại ranh giới xuất hiện một điện trường mạnh hướng từ vùng *n* sang vùng *p* (hình 5). Điều đó có nghĩa là, chẳng hạn, các electron từ vùng *n* không còn có thể tự do sang vùng *p* nữa. Điện trường mạnh ở ranh giới buộc chúng phải quay trở lại. Có thể nói điều tương tự đối với các lỗ trống: điện trường mới xuất hiện làm giảm cơ hội để chúng đi sang vùng *n*. Như vậy, sẽ thiết lập một trạng thái cân bằng, trong đó gecmani loại *n* tích điện dương, gecmani loại *p* tích điện âm, còn trên ranh giới tồn tại một điện trường mạnh hướng từ vùng *n* sang vùng *p*.

![Hình 6. Đồ thị phân bố điện thế qua lớp chuyển tiếp p—n](/public/kvant/1971-06/figures/scan-0012.jpg)

*Hình 6.*

Nếu quy ước điện thế của điện trường tại ranh giới bằng không, thì điện thế ở vùng *n* lớn hơn không, còn điện thế ở vùng *p* nhỏ hơn không (hình 6), giống như đó là hai bản của một tụ điện tích điện. Điện thế biến thiên đột ngột trong vùng có điện trường, tức là ở ranh giới phân chia giữa gecmani loại *p* và loại *n*. Hiệu điện thế ở lớp chuyển tiếp *p—n* bằng đúng năng lượng mà một electron cần có để đi từ vùng *n* sang vùng *p*, hoặc một lỗ trống cần có để đi từ vùng *p* sang vùng *n*. Đối với các lỗ trống trong vùng *n* và các electron trong vùng *p*, nếu tình cờ đến được ranh giới phân chia, điện trường chỉ đẩy chúng sang vùng bên kia. Tuy nhiên, nếu điều đó xảy ra, nó sẽ làm giảm điện tích của cả vùng *n* lẫn vùng *p*, tức là làm giảm độ chênh lệch điện thế ở ranh giới và làm giảm điện trường. Nhưng khi ấy lại sẽ có những electron ở vùng *n* và lỗ trống ở vùng *p* có đủ năng lượng để vượt qua hàng rào thế đã giảm đi.⁴ Chúng sẽ nhảy qua hàng rào và trạng thái cân bằng được lập lại. Ta thấy trạng thái cân bằng giữa vùng *p* và vùng *n* là cân bằng *động*. Giữa chúng luôn luôn diễn ra sự trao đổi electron và lỗ trống, nhưng sự trao đổi này tương đương nhau: điện tích trung bình của vùng *p* và vùng *n* không đổi, do đó độ chênh lệch điện thế và điện trường trên ranh giới cũng không đổi. Song dòng điện tổng cộng qua ranh giới bằng không. Chỉ có thể phá vỡ trạng thái cân bằng này bằng cách đặt một hiệu điện thế ngoài vào hai đầu lớp chuyển tiếp *p—n*. Bây giờ chúng ta hãy xét trường hợp này.

⁴ Xem *Kvant* số 5, năm 1971, tr. 8–16.

### Điôt bán dẫn

Một mẫu có lớp chuyển tiếp *p—n* sở hữu một tính chất quan trọng: nó có thể hoạt động như một *điôt*, tức là một hệ thống chỉ cho dòng điện đi qua theo một chiều.

Hãy xem điều gì xảy ra nếu ta mắc lớp chuyển tiếp *p—n* vào một mạch điện, tức là đặt lên hai đầu mẫu một hiệu điện thế ngoài. Có thể xảy ra hai trường hợp. Hoặc là độ chênh lệch điện thế ở ranh giới lớp chuyển tiếp *p—n* tăng lên, hoặc là nó giảm xuống. Cân bằng giữa vùng *p* và vùng *n*, được duy trì bằng sự trao đổi electron và lỗ trống, bị phá vỡ và xuất hiện một dòng điện trung bình khác không chạy qua ranh giới phân chia. Độ lớn của dòng điện này sẽ phụ thuộc vào việc điện áp ngoài làm tăng hay làm giảm độ chênh lệch điện thế vốn có của bản thân lớp chuyển tiếp.

Nếu điện áp ngoài làm tăng bước nhảy điện thế ở ranh giới, rõ ràng dòng điện qua lớp chuyển tiếp cực kỳ nhỏ. Chẳng hạn, ở vùng *p*, dòng lỗ trống bằng không, vì độ lớn hàng rào thế mà lỗ trống phải vượt qua đã tăng lên. Nói cách khác, công mà chúng cần thực hiện để chống lại lực điện trường khi đi qua ranh giới phân chia đã tăng lên. Dòng electron trong vùng *p* cũng rất nhỏ do số lượng electron quá ít. Trong vùng *n*, nơi chiếm ưu thế là các hạt mang điện âm, tình hình tương tự: điện trường đẩy electron lùi khỏi ranh giới đã mạnh hơn, còn lỗ trống thì không thể tạo ra dòng điện đủ lớn, bởi trong vùng *n* số lượng lỗ trống đúng bằng số lượng electron trong vùng *p*, tức là rất nhỏ.

Ngược lại, nếu điện áp ngoài làm giảm độ lớn bước nhảy điện thế, thì trong vùng *p* sẽ có rất nhiều lỗ trống đủ năng lượng vượt qua bậc thang thế, và dòng lỗ trống sẽ tỉ lệ với số lượng lỗ trống trong vùng *p*, vốn rất lớn. Đúng như vậy, dòng electron sẽ tỉ lệ với số lượng electron trong vùng *n*. Kết quả là dòng điện qua lớp chuyển tiếp rất lớn.

Toàn bộ các quá trình này nói chung rất dễ hiểu theo cách sau. Khi độ cân bằng bị dịch chuyển, tức là khi độ chênh lệch điện thế tăng lên hoặc giảm xuống, sự trao đổi electron và lỗ trống giữa vùng *p* và vùng *n* bị phá vỡ và xuất hiện dòng điện tổng cộng khác không qua lớp chuyển tiếp *p—n*. Trong mọi trường hợp, dòng điện này đều có xu hướng lập lại cân bằng, tức là làm giảm độ chênh lệch điện thế nếu nó tăng lên, và ngược lại. Tuy nhiên, nó không thể làm được điều đó vì lớp chuyển tiếp đang mắc trong mạch điện kín. Điện tích trung bình chuyển từ bên này sang bên kia của lớp chuyển tiếp *p—n* không bị giữ lại trong mẫu mà đi tiếp ra ngoài mạch. Trạng thái cân bằng cứ thế tiếp tục bị phá vỡ.

Như vậy, khi đặt lớp chuyển tiếp *p—n* dưới điện áp, sự trao đổi điện tích giữa vùng *p* và vùng *n* thay đổi và có dòng điện chạy qua lớp chuyển tiếp. Dòng điện này rất lớn ứng với một dấu của điện áp ngoài và rất nhỏ ứng với dấu ngược lại.

![Hình 7. Sơ đồ mạch chỉnh lưu dùng điôt bán dẫn](/public/kvant/1971-06/figures/scan-0014.jpg)

*Hình 7.*

Tính chất chỉ cho dòng điện đi qua theo một chiều của điôt bán dẫn được sử dụng, chẳng hạn, để chế tạo các bộ chỉnh lưu — những thiết bị biến đổi dòng điện xoay chiều thành dòng điện một chiều.

Sơ đồ đơn giản nhất của một bộ chỉnh lưu như vậy được vẽ trên hình 7. Để phân tích hoạt động của mạch này, chúng ta chỉ cần quan tâm tới một thực tế: với một dấu của điện áp, điện trở của điôt ($$R_D$$) thực tế bằng không (khi nó cho dòng điện cực lớn đi qua), còn với dấu ngược lại của điện áp, điôt thực tế không dẫn điện và do đó điện trở của nó rất lớn.

Giả sử điôt chỉ cho dòng điện đi qua từ trái sang phải, tức là nó mở khi điện áp đầu vào lớn hơn không và khóa khi điện áp âm.

Khi $$U_{\text{вх}} > 0$$, điện trở tổng cộng của mạch là

$$R_D + R \approx R,$$

và điện áp ở đầu ra sẽ thực tế bằng điện áp đầu vào.

Khi $$U_{\text{вх}} < 0$$, điện trở của điôt vô cùng lớn ($$R_D \gg R$$), do đó độ sụt áp trên điện trở $$R$$ thực tế bằng không. Điện áp ở đầu ra bằng không. Như vậy, hệ thống của chúng ta đã biến đổi điện áp đổi dấu thành điện áp một dấu.

### Tranzito

Bây giờ chúng ta có thể xét đến *tranzito* — một hệ thống kết hợp hai lớp chuyển tiếp vừa nêu. Tranzito *p—n—p* là một thanh nhỏ chế tạo chẳng hạn từ gecmani, gồm ba phần ghép lại: vùng *p*, vùng *n* và lại một vùng *p* (hình 8). Mỗi lớp chuyển tiếp trong tranzito đều cư xử như đã mô tả ở trên. Cụ thể, tại mỗi lớp chuyển tiếp đều quan sát thấy một độ chênh lệch điện thế — sự hạ thế từ vùng *n* sang mỗi vùng *p*, sao cho phân bố điện thế tổng thể có dạng như trên hình 8.

![Hình 8. Cấu tạo và phân bố điện thế của tranzito p—n—p](/public/kvant/1971-06/figures/scan-0014.jpg)

*Hình 8.*

Trong một tranzito đang hoạt động, mỗi vùng trong ba vùng đều được nối với nguồn điện áp ngoài. Vào vùng *n*, gọi là *cực gốc* (bazơ), người ta đặt một điện thế âm nhỏ, còn vùng *p* bên phải (*cực góp*, côlectơ) được nối với một điện thế âm lớn hơn đáng kể. Trên hình 9, phân bố điện thế trong tranzito *p—n—p* đang hoạt động được vẽ bằng đường liền nét.

![Hình 9. Phân bố điện thế trong tranzito p—n—p đang hoạt động](/public/kvant/1971-06/figures/scan-0015.jpg)

*Hình 9.*

Trước hết hãy xem điều gì xảy ra với các hạt mang điện dương — lỗ trống, vì chính hành vi của chúng điều khiển hoạt động của tranzito *p—n—p*. Dễ hiểu rằng từ vùng *p* bên trái (*cực phát*, emitơ) sẽ có một dòng hạt mang điện dương chạy sang bazơ, bởi điện thế của bazơ bây giờ đã giảm đi một lượng $$V_{\text{Б}}$$ và các lỗ trống chỉ cần vượt qua một gò thế thấp hơn trước. Như vậy, các lỗ trống sẽ được «phát xạ» từ vùng *p* sang vùng *n*. Tiếp theo chúng sẽ đi đâu? Tưởng chừng dòng điện này sẽ thoát ra khỏi vùng *n* qua tiếp điểm nối với bazơ. Nhưng điều đó không xảy ra, vì vùng *n* được làm đủ mỏng để các lỗ trống có thể lao vọt sang vùng *p* bên phải để tới côlectơ; hơn nữa, khi đi từ bazơ sang côlectơ, điện thế tụt xuống đột ngột và các lỗ trống chịu tác dụng của một điện trường mạnh hướng về phía côlectơ. Đường quay trở lại của lỗ trống bị đóng kín: muốn đi từ côlectơ về bazơ, chúng phải vượt qua một hàng rào thế quá cao.

Như vậy, gần như toàn bộ dòng lỗ trống xuất phát từ emitơ đều được gom lại ở vùng côlectơ và chỉ một phần rất nhỏ trong số đó (vài phần nghìn) đi vào bazơ. Tự nhiên, dòng điện qua emitơ bằng tổng các dòng qua bazơ và côlectơ. Bây giờ nếu thay đổi nhẹ điện thế $$V_{\text{Б}}$$, dòng điện qua emitơ sẽ biến thiên rất mạnh, do đó dòng điện qua côlectơ cũng biến thiên rất mạnh, bởi chúng xấp xỉ bằng nhau sai khác chỉ bằng dòng bazơ bé xíu. Trước mắt chúng ta là một *bộ khuếch đại*: nhờ một dòng điện nhỏ $$I_{\text{Б}}$$ chạy qua điện cực bazơ, ta thu được dòng điện lớn hơn khoảng 100 lần chạy qua điện cực côlectơ.

Còn lại phải xét xem điều gì xảy ra với các electron. Dòng electron từ bazơ sang côlectơ rất nhỏ, vì theo chiều này electron phải vượt qua một hàng rào thế rất cao. Nhưng bù lại, khi electron đi từ bazơ sang emitơ lại có một điện trường đẩy trợ lực, và dòng electron theo chiều này có thể đạt độ lớn đáng kể. Yếu tố này bất lợi cho chúng ta, vì nó làm tăng dòng tổng cộng qua bazơ ứng với một dòng côlectơ cho trước, khiến độ khuếch đại bị giảm. Do đó tranzito được thiết kế sao cho dòng này được giảm xuống mức tối thiểu.

Mọi điều đã kể về tranzito *p—n—p* đều áp dụng nguyên vẹn cho tranzito *n—p—n*, chỉ cần đổi dấu điện thế ở các điện cực.

Để kết luận, cần nói rằng ứng dụng của chất bán dẫn dĩ nhiên không chỉ giới hạn ở điôt và tranzito. Tồn tại rất nhiều thiết bị khác mà hoạt động của chúng dựa trên những tính chất khác nhau của chất bán dẫn.

## Sự phát triển của tinh thể {#bai-3}

*R. Fullman · Kvant 1971 № 6, tr. 16–22 · [Nguyên bản](https://www.kvant.digital/issues/1971/6/fullman-rost_kristallov-e3a548ad/)*

![Các tinh thể mọc theo hình xoắn ốc trên bề mặt cacbua silic, phóng đại 250 lần](/public/kvant/1971-06/figures/scan-0016.jpg)

*Các tinh thể mọc theo hình xoắn ốc trên bề mặt cacbua silic, phóng đại 250 lần. Nguồn gốc của mỗi chồi mọc xoắn ốc là một lệch mạng xoắn ốc.*

*Người ta biết rằng có thể nuôi được tinh thể. Nhưng chúng mọc bằng cách nào? Điều gì khiến các hạt mới bám vào chúng? Tinh thể phát triển theo hướng nào? Bài viết dưới đây dành cho lý thuyết về sự phát triển của tinh thể. Bài được đăng trên tạp chí «Scientific American». Bản dịch tiếng Nga của V. K. Fedyanin.*

Làm thế nào mà các nguyên tử hay phân tử của hơi hoặc dung dịch lại tạo thành kiến trúc chặt chẽ của vật rắn? Rất nhiều điều có thể hiểu được nếu giả sử rằng khi đó chúng cư xử giống như những viên gạch được xếp theo một dốc xoắn ốc.

Tất cả các kim loại và hầu hết các vật liệu rắn chủ yếu dùng trong kỹ thuật hiện đại đều được cấu tạo từ tinh thể. Do đó, việc hiểu cách các tinh thể được xây dựng — cách chúng phát triển — là một khía cạnh thiết yếu của khoa học vật liệu.

Cấu trúc của tinh thể không hoàn hảo không tì vết như thoạt nhìn. Cách đây hai mươi lăm năm, các nhà vật lý tưởng rằng họ đã có những quan niệm rõ ràng về cách tinh thể phát triển. Thế nhưng sau đó những thí nghiệm đơn giản đã gieo rắc sự nghi ngờ đối với các quan niệm ấy. Điều này dẫn tới một loạt phát hiện bất ngờ và một bức tranh mới về cấu trúc của tinh thể.

Bản thân việc xây dựng tinh thể chẳng khác gì việc xây một bức tường bằng gạch. Từ một đống nguyên tử hoặc phân tử tập hợp hoàn toàn hỗn loạn (tức là ở dạng khí hoặc chất lỏng), người ta lần lượt lấy những viên gạch thích hợp và xếp chúng thành một cấu trúc có trật tự. Nếu hình dung các đơn vị này (nguyên tử hay phân tử) là những khối lập phương nhỏ và giả sử chúng xếp nối tiếp nhau rồi đứng bất động tại chỗ, thì một tinh thể lý tưởng đang trong quá trình xây dựng sẽ trông giống như hình 1, *a*.

![Hình 1. Tinh thể lý tưởng đang mọc (a) và có tính đến chuyển động nhiệt (b)](/public/kvant/1971-06/figures/scan-0017.jpg)

*Hình 1. Hình bên trái mô tả một tinh thể lý tưởng đang phát triển tại một thời điểm nào đó. Ở đây bỏ qua hoàn toàn chuyển động nhiệt của các phân tử. Hình bên phải cho khái niệm về ảnh hưởng của chuyển động nhiệt đó. Mỗi khối lập phương trên những hình vẽ rất sơ lược này đại diện cho một phân tử riêng lẻ.*

Tuy nhiên, ở điều kiện thường, các nguyên tử và phân tử đều có động năng và tham gia chuyển động nhiệt hỗn loạn. Chúng có thể dính vào bề mặt tinh thể rồi lập tức rời khỏi nó. Vì vậy, ngay cả trong bức tranh lý tưởng hóa, sự phát triển của tinh thể cũng không diễn ra hoàn toàn trật tự như việc xếp gạch. Quá trình mọc tinh thể phải diễn ra đại khái giống như trên hình 1, *b*. Một khối lập phương đáp xuống bề mặt tinh thể chỉ liên kết bền vững với tinh thể khi có ít nhất ba trong sáu mặt của nó áp sát vào các khối lập phương đã nằm sẵn trên tinh thể. Hơn nữa, để có thể đảm bảo sự phát triển của một lớp nào đó, lớp ấy phải gồm tối thiểu một số lượng khối lập phương nhất định.

Trong trường hợp có quá nhiều khối lập phương cấu thành nó nằm ở các góc hoặc ở rìa, chúng sẽ không thể giữ chặt được những khối lập phương mới đáp xuống bề mặt.

Tốc độ chuyển các phân tử từ vật rắn sang hơi bao quanh phụ thuộc vào cường độ chuyển động phân tử — tức là phụ thuộc vào nhiệt độ. Tốc độ quay trở lại từ hơi vào vật rắn phụ thuộc vào nồng độ phân tử trong hơi — tức là áp suất hơi. Với mỗi nhiệt độ đều tồn tại một «áp suất hơi bão hòa» nhất định mà tại đó tốc độ chuyển từ vật rắn sang hơi và chiều ngược lại cân bằng nhau. Trong điều kiện này tinh thể sẽ không lớn lên. Nó chỉ có thể phát triển khi hơi ở trạng thái quá bão hòa.

Tiếp theo, mô hình phát triển tinh thể này giả định rằng sau khi một lớp trên bề mặt đã được lấp đầy, sự phát triển tiếp theo của tinh thể gặp khó khăn: cần mức độ quá bão hòa cao hơn để bắt đầu lấp đầy lớp mới.

Chính tại điểm này lý thuyết cổ điển về sự phát triển tinh thể đã thất bại. Các tính toán chỉ ra rằng để tạo thành các đảo tâm ngưng tụ đủ lớn nhằm bắt đầu xây dựng những lớp mới giúp tinh thể tiếp tục mọc, cần áp suất vượt quá áp suất hơi bão hòa từ 25 đến 50 phần trăm. Tuy nhiên, vào năm 1931, hai nhà vật lý M. Volmer và W. Schultze đã nuôi được tinh thể khi độ quá bão hòa của hơi chỉ vỏn vẹn một phần trăm. Lý thuyết tiên đoán rằng ở mức độ quá bão hòa như vậy, tinh thể chỉ có thể mọc với tốc độ chậm hơn $$10^{1000}$$ lần so với tốc độ nó thực sự mọc. Đây có lẽ là một trong những sự sai lệch kỷ lục nhất giữa lý thuyết và thực nghiệm.

Vậy thì việc xây dựng tương đối dễ dàng các mặt phẳng tinh thể mới bắt đầu và tiếp diễn bằng cách nào? Các nhà vật lý lặp đi lặp lại các tính toán, nhưng trong khuôn khổ mô hình cũ thì họ không thể — như ngày nay ta thấy rõ — đạt tới bất kỳ kết quả có ý nghĩa nào. Tình trạng này kéo dài đến năm 1949, khi nhà vật lý người Anh F. Frank đề xuất một mô hình mới. Frank nhận thấy rằng sự phát triển của tinh thể có thể hiểu khá đơn giản nếu giả sử rằng trong quá trình xây dựng, các mặt phẳng tinh thể không nằm độc lập lớp này trên lớp khác, mà tạo thành một cấu trúc xoắn ốc. Điều này sẽ khả thi nếu tinh thể có một dạng sai lệch khỏi cấu trúc lý tưởng gọi là «lệch mạng xoắn ốc».

Hãy tưởng tượng một mạng tinh thể gồm hai phần kề nhau, trong đó suốt chiều sâu của tinh thể, các lớp tinh thể của một phần (phần bên phải trên hình 2) nằm thấp hơn các lớp tương ứng của phần kia. Tại sao chúng ta gọi kiểu phá vỡ cấu trúc như vậy là lệch mạng xoắn ốc? Hãy cho một người quan sát tí hon đi vòng quanh mép trong của vết cắt trên bề mặt tinh thể, bắt đầu từ đầu trên của nó. Người đó sẽ kết thúc vòng đi ở mức thấp hơn một tầng. Và điều này sẽ lặp lại trong mỗi vòng đi tiếp theo, đưa người quan sát của chúng ta tiến theo đường xoắn ốc vào sâu trong tinh thể. Mô hình mà ta vừa mô tả gọi là *lệch mạng xoắn ốc phải*, bởi vì con đường xoắn ốc đi sâu vào tinh thể luôn buộc người đi phải rẽ phải.

![Hình 2. Sự xuất hiện lệch mạng xoắn ốc và sự phát triển xoắn ốc của tinh thể](/public/kvant/1971-06/figures/scan-0019.jpg)

*Hình 2. Hình a cho thấy sự xuất hiện của lệch mạng xoắn ốc, dẫn tới sự phát triển dạng xoắn ốc của tinh thể được minh họa ở các hình tiếp theo b, c, d.*

Ngay khi hình dung ra bức tranh tinh thể có lệch mạng, Frank lập tức hiểu rằng sự hiện diện của lệch mạng luôn tạo ra trên bề mặt một bậc thang hở. Các nguyên tử và phân tử lúc nào cũng có thể dễ dàng bám vào đó và tiếp tục xây tinh thể mà không bao giờ phải bắt đầu một hàng mới. Bậc thang này, khi nhận thêm các đơn vị xây dựng mới, sẽ lan rộng trên bề mặt tinh thể. Tuy nhiên, trong quá trình đó nó bị uốn cong (hình 2). Để hiểu nguyên nhân, hãy xét một chuỗi các vận động viên trượt băng quay quanh một đầu của hàng. Nếu họ muốn giữ thẳng hàng, thì những người ở gần đầu kia của chuỗi phải chạy nhanh hơn những người ở gần tâm quay, vì họ phải chạy theo đường tròn có bán kính lớn hơn. Trong trường hợp bậc thang trên bề mặt tinh thể, điều cốt yếu là mép ngoài của nó không được xây nhanh hơn vùng gần tâm. Các viên gạch được xếp với tốc độ ít nhiều không đổi dọc theo toàn bộ chiều dài bậc thang. Khi đó, trong quá trình xây đắp, sự quay của phần ngoài bậc thang quanh tâm diễn ra không đủ nhanh và bậc thang bị uốn cong, tạo thành đường xoắn ốc.

Liệu bức tranh mới về sự phát triển tinh thể có đúng không? Sự xác nhận không phải chờ đợi lâu. Tại một hội nghị thảo luận về các vấn đề của lý thuyết này, người ta đã trình chiếu những bức ảnh chụp vi mô bề mặt tinh thể, trên đó phát hiện ra đúng những hình thái bậc thang xoắn ốc đã được tiên đoán. Điều này hoàn toàn giải đáp được câu hỏi. Những cuộc khảo sát chuyên sâu sau đó đối với tinh thể dưới kính hiển vi đã phát hiện ra nhiều kiểu tăng trưởng đa dạng mà chỉ có thể giải thích và đã được tiên đoán trước đó bởi lý thuyết lệch mạng xoắn ốc.

![Hình 3. Sự hình thành các vòng khép kín do hai lệch mạng phải và trái](/public/kvant/1971-06/figures/scan-0020.jpg)

*Hình 3. Các vòng khép kín có thể xuất hiện từ những bậc thang bắt đầu và kết thúc trên bề mặt tinh thể (hình a), do sự lân cận của hai lệch mạng: một phải và một trái. Bậc thang như vậy bị ghim cố định ở cả hai đầu và chỉ có thể phát triển bằng cách phồng lên. Hình b cho thấy bậc thang đang bắt đầu phồng ra và cuộn lại. Hình tiếp theo cho thấy thời điểm phần nhô ra bên trái và bên phải khép kín với nhau. Ở hình cuối cùng, ta thấy phần bên trong tách khỏi lớp đã lấp đầy. Có thể thấy vết lõm trên bậc thang này, nó sẽ được lấp đầy ngay khi các phân tử bắt đầu phủ lên khoảng nền hình thành trên đỉnh vòng lớn lên từ khoảng nền ban đầu.*

Trong tự nhiên hiếm khi hình thành các tinh thể đều đặn lý tưởng. Chúng thường chứa ít nhất một lệch mạng. Đó là điều kiện cần để tinh thể phát triển ở độ quá bão hòa nhỏ. Trong trường hợp tổng quát, tinh thể có rất nhiều lệch mạng. Sự hiện diện của nhiều lệch mạng khác nhau làm phức tạp bức tranh phát triển. Chẳng hạn, hai lệch mạng nằm gần nhau — một phải, một trái — có thể tạo thành một bậc thang bị ghim cố định ở cả hai đầu (hình 3, *a*). Khi các viên gạch mới đáp lên bậc thang này, nó dần mang hình bán nguyệt (hình 3, *b*). Cuối cùng ta thu được một bậc thang hình vòng (hình 3, *c*). Đó chính là một bề mặt tinh thể được xây kín trên tinh thể như vậy. Tuy nhiên, trong khi đó trên đỉnh của bậc thang ban đầu lại hình thành một bậc thang mới đóng vai trò làm nhân để xây hàng mới (hình 3, *d*). Khi quá trình này lặp lại, tinh thể lớn lên thành một tập hợp các vòng xếp sát nhau chứ không phải các đường xoắn ốc như khi chỉ có một lệch mạng xoắn ốc đơn lẻ. Ảnh chụp một tinh thể như vậy được trình bày trên hình 4. Các bậc thang ở đây có dạng hình chữ nhật chứ không phải hình tròn, vì điều kiện phát triển của tinh thể này ở vùng ngoại vi và ở tâm hơi khác nhau.

![Hình 4. Bậc thang bốn lớp do bốn lệch mạng cùng loại nằm rất gần nhau](/public/kvant/1971-06/figures/scan-0021.jpg)

*Hình 4. Bậc thang bốn lớp hình thành do sự hiện diện của bốn lệch mạng cùng loại nằm rất gần nhau. Một chuỗi gồm nhiều lệch mạng hơn sẽ tạo ra các bậc thang nhiều lớp.*

Chiều cao của bậc thang tinh thể có thể đo được. Hóa ra một số tinh thể có những bậc thang cao tới nhiều hàng nguyên tử (hình 5). Lý thuyết giải thích sự xuất hiện của các bậc thang nhiều hàng như vậy bằng sự tồn tại của một nhóm các lệch mạng nằm gần nhau, hơn nữa chúng đều cùng là lệch phải hoặc cùng là lệch trái. Từ mỗi lệch mạng, bậc thang nhận thêm một hàng nguyên tử. Trên hình 6 là tinh thể cadimi iođua có bậc thang cao nhiều hàng. Đoạn thẳng ngắn ở gần tâm đường xoắn ốc chính là tập hợp các lệch mạng xoắn ốc.

![Hình 5. Các bậc thang tăng trưởng trên bề mặt tinh thể parafin](/public/kvant/1971-06/figures/scan-0021.jpg)

*Hình 5. Ảnh chụp vi mô cho phép phát hiện các bậc thang tăng trưởng trên bề mặt tinh thể parafin.*

![Hình 6. Đường xoắn ốc đang mở rộng trên bề mặt tinh thể cadimi iođua](/public/kvant/1971-06/figures/scan-0021.jpg)

*Hình 6. Đường xoắn ốc đang mở rộng ở bốn vị trí liên tiếp trên bề mặt tinh thể cadimi iođua. Bậc thang như vậy, với chiều cao gồm nhiều lớp, được sinh ra bởi một nhóm lớn các lệch mạng xếp sát nhau.*

Lý thuyết cũng giúp làm sáng tỏ những đặc điểm khác của cấu trúc tinh thể từng khiến các nhà tinh thể học đau đầu trong thời gian dài. Đó là vấn đề xếp chồng các mặt phẳng tinh thể. Để hiểu điều này, cần nói rõ hơn một chút về hình dạng các đơn vị xây dựng tinh thể mà nãy giờ ta vẫn coi đơn giản là những viên gạch. Các khối xây dựng của tinh thể — các ô nguyên tử hay phân tử — không phải là viên gạch mà giống những quả cầu nhỏ hơn. Một số tinh thể có cấu trúc *xếp chặt*, nghĩa là các khối cầu này không xếp thẳng hàng ngay trên đầu nhau mà giống như xếp đạn đại bác (hay bi-a) thành hình tháp, trong đó mỗi quả cầu rơi vào hõm giữa các quả cầu lân cận. Rõ ràng mỗi lớp tiếp theo trong hình tháp như vậy có thể khớp chặt lên lớp trước theo hai vị trí khả dĩ. Trên hình 7, hai vị trí đặt các quả cầu của lớp trên được đánh dấu bằng các ký hiệu ▲ và ▼. Khi đặt một lớp lên lớp khác, điều kiện xếp chặt đòi hỏi tất cả các quả cầu của lớp đó phải nằm hoặc cùng ở các vị trí đánh dấu ▲, hoặc cùng ở các vị trí đánh dấu ▼. Lớp kế tiếp lại có thể khớp theo một trong hai vị trí đó. Giả sử các lớp được xếp sao cho quả cầu của chúng luân phiên hết vị trí này đến vị trí khác. Trình tự lớp như vậy được ký hiệu tượng trưng là ▲▼. Tuy nhiên, tinh thể thường xếp theo cách phức tạp hơn nhiều. Chẳng hạn, một dạng biến thể của tinh thể cacbua silic có cách sắp xếp: ▲▲▼▼▼▲▲▼▼▼ v.v. Ở đây lặp lại một nhóm gồm năm lớp. Trong một số loại tinh thể cacbua silic khác, nhóm lặp lại gồm tới 29 lớp.

![Hình 7. Sơ đồ xếp chặt các phân tử dạng hình cầu](/public/kvant/1971-06/figures/scan-0022.jpg)

*Hình 7. Trên sơ đồ, các phân tử xếp chặt được biểu diễn bằng các hình tròn. Các tam giác chỉ ra hai vị trí khả dĩ cho các phân tử của lớp tiếp theo.*

Làm thế nào thông tin về vị trí cần thiết của các quả cầu trong lớp lại có thể truyền đi ở một khoảng cách xa đến thế? Làm thế nào mỗi quả cầu ở lớp thứ ba mươi lại rơi đúng vào cùng vị trí như quả cầu tương ứng ở lớp thứ nhất? Tinh thể học cổ điển không thể đưa ra lời giải thích nào và đành giả định sự tồn tại của một loại lực tác dụng xa chưa rõ giữa các phân tử. Lý thuyết phát triển tinh thể dựa trên lý thuyết lệch mạng đã đưa ra một câu trả lời đơn giản, tuy chưa hoàn chỉnh. Sự tồn tại của một chuỗi lệch mạng xoắn ốc có thể dẫn tới sự xuất hiện của một bậc thang cao nhiều lớp. Bậc thang này trở thành đơn vị lặp lại trong cấu trúc tinh thể và cứ thế được tái tạo liên tục khi tinh thể lớn lên. Lý thuyết chỉ còn chưa giải thích được một khía cạnh quan trọng của thực tế: đối với cacbua silic người ta mới chỉ tìm thấy tổng cộng 14 biến thể cấu trúc tinh thể, trong khi lý thuyết lại cho phép hình thành gần như vô hạn cấu trúc như thế.

Lệch mạng xoắn ốc ban đầu hình thành bằng cách nào? Câu trả lời cho câu hỏi này vẫn chưa thật rõ ràng. Hầu hết các tinh thể bắt đầu mọc từ một nhân lạ nhỏ. Một số nhân trong đó có thể có những bất đồng nhất bề mặt, nơi phát sinh lệch mạng xoắn ốc lan truyền ra toàn bộ tinh thể đang lớn. Những tinh thể khác có thể mắc lệch mạng trong quá trình phát triển. Các lệch mạng cũng có thể xuất hiện tại những hạt bụi bị bắt giữ.

## Tuyết lấp đường {#bai-4}

*L. G. Aslamazov · Kvant 1971 № 6, tr. 23–24 · [Nguyên bản](https://www.kvant.digital/issues/1971/6/aslamazov-snezhnyie_zanosyi-72ff5147/)*

Những đoạn đường sắt hoặc đường ô tô chạy qua các thung lũng trũng thường bị tuyết vùi lấp ngay cả khi trời không có tuyết rơi. Tại sao lại xảy ra hiện tượng này? Thoạt nhìn câu trả lời rất rõ ràng: gió đã thổi tuyết tới. Tuy nhiên, để hiểu chi tiết cơ chế của quá trình này thì cần tới cả một công trình nghiên cứu.

Năm 1936, nhà vật lý người Anh Bagnold đã nghiên cứu sự vận chuyển cát nhờ gió trong ống khí động.

Hóa ra rằng nếu tốc độ gió nhỏ hơn một giá trị $$v_1$$ nào đó thì cát không chuyển động. Khi tốc độ gió lớn hơn $$v_1$$ nhưng nhỏ hơn một tốc độ $$v_2$$ nào đó, cát vẫn có thể nằm yên. Nhưng khi ấy, nếu có một hạt cát từ đâu đó rơi vào khối cát đang đứng yên, cú va chạm của nó sẽ làm bật tung lên một vài hạt cát khác. Những hạt cát này bị gió cuốn đi, rơi xuống, lại làm chuyển động những hạt cát khác, và kết quả là cát bị vận chuyển xuôi theo chiều gió. Khi tốc độ gió lớn hơn $$v_2$$, các hạt cát bay bổng lên trên, tạo thành một dòng cát — không khí có mật độ khá đáng kể nhưng giảm dần khi lên cao. Hình 1 cho chúng ta hình dung về quỹ đạo của các hạt cát.

![Hình 1. Quỹ đạo các hạt cát bị gió cuốn đi theo thí nghiệm của Bagnold](/public/kvant/1971-06/figures/scan-0023.jpg)

*Hình 1.*

Giờ đây ta có thể giải thích vì sao trong thời tiết có gió, tuyết lại lấp đầy các rãnh đào. Tại chỗ trũng xuống, dòng khí mở rộng ra (điều này thấy ngay trên bức tranh đường dòng ở hình 2), do đó tốc độ của nó giảm xuống. Kết quả là sự cân bằng giữa các hạt bị cuốn lên và các hạt rơi xuống bị phá vỡ: số hạt rơi xuống nhiều hơn số hạt bay lên, và chỗ trũng dần dần bị tuyết lấp đầy.

![Hình 2. Bức tranh đường dòng của luồng gió đi qua chỗ trũng](/public/kvant/1971-06/figures/scan-0024.jpg)

*Hình 2.*

Những quá trình tương tự cũng xảy ra khi tuyết do gió cuốn đi gặp phải một chướng ngại vật nào đó trên đường, chẳng hạn như một cái cây. Trước thân cây, ở phía đón gió, xuất hiện một dòng khí chuyển động hướng lên trên. Điều đó khiến ở mặt tuyết phía đón gió và hai bên thân cây hình thành một hố lõm sâu. Ở trước hố lõm này và hơi lùi ra phía sau thân cây — nơi tốc độ gió nhỏ hơn — trái lại lại tạo thành một ụ tuyết nhô cao.

Hiện tượng vừa mô tả được sử dụng để bảo vệ các đoạn đường đi qua chỗ trũng khỏi bị tuyết lấp. Cách rãnh đào hoặc chỗ trũng một khoảng nhất định về phía đón gió, người ta dựng lên một hàng rào bằng các tấm ván. Phía sau hàng rào hình thành một vùng lặng gió với làn gió nhẹ đều đặn, nơi toàn bộ lượng tuyết bị gió cuốn theo sẽ lắng đọng hoàn toàn.

Sự dịch chuyển của các đụn cát cũng được giải thích theo đúng cách ấy. Gió đủ mạnh thổi tới đụn cát sẽ cuốn cát lên ở sườn đón gió. Ở sườn khuất gió, nơi tốc độ gió nhỏ hơn, cát rơi xuống. Kết quả là theo thời gian, các đụn cát dần dần dịch chuyển theo chiều gió — tức là «du mục».

## Đừng tin vào mắt mình {#bai-5}

*Ban biên tập · Kvant 1971 № 6, tr. 24 · [Nguyên bản](https://www.kvant.digital/issues/1971/6/ne_ver_glazam_svoim-567dead0/)*

Trên các trang của tạp chí chúng ta (*Kvant* số 10, năm 1970), chúng tôi đã từng viết về các ảo giác thị giác.

Và đây là một ví dụ thú vị khác về kiểu đánh lừa thị giác như vậy. Trên trang bìa của số tạp chí có vẽ các đường tròn đồng tâm. Tuy nhiên, do phần nền gồm các đường xoắn ốc nhiều màu, các đường tròn bị ngắt quãng ở một số chỗ lại được mắt cảm nhận như những đường xoắn ốc.

Dùng compa, bạn có thể dễ dàng kiểm chứng rằng ở đây quả thực vẽ các đường tròn.

Điều kỳ thú là nếu chiếu sáng hình vẽ bằng những chớp sáng ngắn, thì ở một khoảng thời gian chớp sáng nhất định, ảo giác sẽ biến mất.

Ảo giác tương tự cũng xuất hiện khi ngắm nhìn hình vẽ đặt ở phía dưới. Các đường tròn vẽ ở đây trông cũng giống như những đường xoắn ốc.

![Ảo giác thị giác: các đường tròn đồng tâm trông như những đường xoắn ốc](/public/kvant/1971-06/figures/scan-0024.jpg)

## Lời giải các bài toán trong bài kiểm tra đầu vào Trường Toán học Từ xa (ZMSh) {#bai-6}

*A. L. Toom · Kvant 1971 № 6, tr. 25–29 · [Nguyên bản](https://www.kvant.digital/issues/1971/6/toom-resheniya_zadach_vstupitelnoy_kontrolnoy_rabotyi_v_zmsh-f6d4bb31/)*

Trong số đầu tiên của tạp chí *Kvant*, chúng tôi đã đăng đề bài kiểm tra đầu vào Trường Toán học Từ xa (ZMSh). ZMSh đã nhận được khoảng 6000 bức thư từ học sinh lớp tám. Khoảng 2500 bạn gửi lời giải đã được nhận vào học tại ZMSh và các phân hiệu.

Trong số này, chúng tôi đăng lời giải của những bài toán khó nhất.

### Đề bài

**5.** Về tam giác $$ABC$$ người ta đưa ra 4 khẳng định:
1) tam giác $$ABC$$ vuông;
2) $$\angle A = 30^\circ$$;
3) $$AB = 2BC$$;
4) $$AC = 2BC$$.

Biết rằng hai trong số các khẳng định này đúng, còn hai khẳng định kia sai. Tìm chu vi tam giác $$ABC$$, nếu $$BC = 1$$.

**6.** Biết rằng $$a + b + c < 0$$ và phương trình $$ax^2 + bx + c = 0$$ không có nghiệm thực. Xác định dấu của số $$c$$.

**7.** Về ba điểm $$A, B, C$$ người ta biết điều sau: với mọi điểm $$M$$ trên mặt phẳng, đoạn thẳng $$AM$$ nhỏ hơn ít nhất một trong hai đoạn $$BM$$ và $$CM$$. Chứng minh rằng điểm $$A$$ nằm trên đoạn thẳng $$BC$$.

**9.** Có thể gói kín một hình lập phương cạnh $$1$$ trong một mảnh giấy hình vuông cạnh $$3$$ hay không?

**10.** Có thể viết chín số $$1, 2, 3, \dots, 9$$ quanh một vòng tròn theo thứ tự sao cho tổng của hai số kề nhau bất kỳ không chia hết cho $$3$$, không chia hết cho $$5$$ và không chia hết cho $$7$$ hay không?

**11.** Cư dân thành phố Pravdin luôn nói thật, còn cư dân thành phố Lgunov luôn nói dối.

Tại một trong hai thành phố này đã diễn ra một trận đấu bóng đá giữa đội bóng của hai thành phố. Sau trận đấu, ngay gần sân vận động nơi diễn ra trận đấu, đã có cuộc đối thoại sau:

$$A$$ (quay sang $$B$$ và $$V$$): «Tôi không xem trận đấu. Hãy cho tôi biết đội nào thắng?»
$$B$$: «$$G$$ bảo tôi rằng đội của họ đã thua.»
$$V$$: «Đội của chúng tôi đã thắng.»
$$G$$ (lên chiếc xe buýt đi sang thành phố kia và quay sang $$A$$): «Đi cùng nhau đi, $$A$$, dù sao chúng ta cũng cùng một thành phố.»
$$A$$: «Anh nhầm rồi, $$G$$. Tôi sống ở đây. Chính $$V$$ mới là người ở thành phố của anh.»

Hãy xác định mỗi người đến từ thành phố nào, trận đấu diễn ra ở đâu và đội nào đã thắng.

**12.** Trên một xa lộ có các xe buýt chạy theo cùng một chiều với vận tốc không đổi, cách nhau những khoảng thời gian bằng nhau và không dừng lại. Một người đi bộ trên xa lộ được $$4\text{ km}$$, và trong thời gian đó có $$6$$ xe buýt vượt qua anh. Lần khác, anh đi được $$7\text{ km}$$, và trong thời gian đó có $$8$$ xe buýt vượt qua anh. Lần thứ ba, anh đi được $$17\text{ km}$$. Hỏi có bao nhiêu xe buýt đã vượt qua anh trong lần này? (Cả ba lần người đó đều đi với cùng một vận tốc.)

### Lời giải

**5.** Đề bài cho biết trong bốn khẳng định có hai khẳng định nào đó đúng và hai khẳng định kia sai, nhưng không nói rõ cặp nào đúng, cặp nào sai. Do đó ta sẽ xét một số trường hợp. Trong mỗi trường hợp, ta giả sử hai khẳng định xác định nào đó là đúng, còn hai khẳng định kia là sai. Để không bỏ sót trường hợp nào, trước hết hãy xác định xem có tất cả bao nhiêu trường hợp bằng cách dùng sơ đồ trên hình 1. Trên sơ đồ này, cứ hai chữ số bất kỳ trong bốn chữ số $$1, 2, 3, 4$$ đều được nối với nhau.

![Hình 1. Sơ đồ nối các cặp khẳng định trong bài toán 5](/public/kvant/1971-06/figures/scan-0026.jpg)

*Hình 1.*

Rõ ràng số trường hợp đúng bằng số đoạn thẳng nối các chữ số, tức là sáu. Ta xét lần lượt cả sáu trường hợp.

Để chỉ ra trường hợp đang xét, ta chỉ nêu số thứ tự của các khẳng định đúng. Chẳng hạn, «trường hợp 1.2» ở đây nghĩa là: trường hợp giả sử khẳng định 1 và 2 đúng (còn 3 và 4 sai).

*Trường hợp 1.2.* Vì $$\angle A = 30^\circ$$ nên góc vuông phải là $$B$$ hoặc $$C$$. Nếu $$\angle B$$ vuông thì $$AC = 2BC$$, điều này không được phép xảy ra vì trong trường hợp này khẳng định 3... *(chính xác theo bản gốc: khẳng định 4 sai, trên bản gốc in nhầm là 3)*. Nếu $$\angle C$$ vuông thì $$AB = 2BC$$, điều này cũng mâu thuẫn với giả thiết. Vậy trường hợp 1.2 không thể xảy ra.

*Trường hợp 1.3.* Góc $$A$$ không thể vuông vì đối diện với nó không phải là cạnh lớn nhất. Nếu $$\angle C = 90^\circ$$ thì $$\angle A = 30^\circ$$, điều không thể xảy ra trong trường hợp này. Do đó $$\angle B = 90^\circ$$. Khi đó các khẳng định 2 và 4 đều sai. Vậy trường hợp này có thể xảy ra. Khi ấy theo định lý Pythagoras, $$AC = \sqrt{5}$$, và chu vi bằng $$3 + \sqrt{5}$$.

*Trường hợp 1.4.* Phân tích tương tự trường hợp 1.3. Có thể xảy ra nếu $$\angle C = 90^\circ$$. Chu vi bằng $$3 + \sqrt{5}$$.

*Trường hợp 2.3.* Nếu $$\angle A = 30^\circ$$ và $$AB = 2BC$$ thì $$\angle C = 90^\circ$$, mâu thuẫn với giả thiết.

*Trường hợp 2.4.* Tương tự trường hợp 2.3, không thể xảy ra.

*Trường hợp 3.4.* Các khẳng định 1 và 2 đều sai. Vậy trường hợp này có thể xảy ra. Chu vi bằng $$5$$.

*Đáp số.* a) $$3 + \sqrt{5}$$; b) $$5$$.

**6.** Vì tam thức bậc hai $$ax^2 + bx + c$$ không có nghiệm thực nên $$b^2 - 4ac < 0$$, suy ra $$ac > \frac{b^2}{4}$$. Ta chứng minh rằng $$c(a + b + c) > 0$$.

Thật vậy,

$$c(a + b + c) = ac + bc + c^2 > \frac{b^2}{4} + bc + c^2 = \left(\frac{b}{2} + c\right)^2 \geqslant 0.$$

Vì tích dương này có một thừa số $$a + b + c$$ âm nên thừa số còn lại $$c$$ cũng âm. Vậy $$c < 0$$.

*Cách giải khác.* Đã biết rằng nếu tam thức bậc hai $$ax^2 + bx + c$$ không bằng không với bất kỳ $$x$$ nào, thì dấu của nó không đổi với mọi $$x$$. Nhận xét rằng số $$a + b + c$$ là giá trị của tam thức tại $$x = 1$$, còn số $$c$$ là giá trị của nó tại $$x = 0$$. Do đó hai số này cùng dấu. Vì $$a + b + c < 0$$ nên $$c < 0$$.

**7.** Ta chứng minh điều phải chứng minh bằng phản chứng. Giả sử điểm $$A$$ không nằm trên đoạn thẳng $$BC$$, và đi đến mâu thuẫn với giả thiết. Tức là ta sẽ chứng minh khi đó mệnh đề «với mọi điểm $$M$$ trên mặt phẳng, đoạn $$AM$$ nhỏ hơn ít nhất một trong hai đoạn $$BM$$ và $$CM$$» là sai. Nói cách khác, ta sẽ tìm một điểm $$M$$ trên mặt phẳng sao cho đoạn $$AM$$ không nhỏ hơn cả $$BM$$ lẫn $$CM$$. Ta xét hai trường hợp.

a) Điểm $$A$$ nằm trên đường thẳng $$BC$$ nhưng ở ngoài đoạn thẳng $$BC$$. Ta đặt điểm $$M$$ trên đường thẳng $$BC$$ sao cho đoạn $$BC$$ nằm hoàn toàn bên trong đoạn $$AM$$. Khi đó, hiển nhiên ta có các bất đẳng thức: $$AM > BM$$, $$AM > CM$$, mâu thuẫn với giả thiết.

b) Điểm $$A$$ không nằm trên đường thẳng $$BC$$. Khi đó ta có thể dựng tam giác $$ABC$$ và vẽ đường tròn ngoại tiếp nó. Đặt điểm $$M$$ tại tâm đường tròn này. Khi đó $$AM = BM$$, $$AM = CM$$, mâu thuẫn với giả thiết.

**9.** *Đáp số.* Có thể. Ta mô tả cách thực hiện.

![Hình 2. Hình trải phẳng của hình lập phương cạnh 1 nằm gọn trong hình vuông cạnh 3](/public/kvant/1971-06/figures/scan-0027.jpg)

*Hình 2.*

Trên hình 2, phần tô màu hồng là hình gồm năm hình vuông $$1 \times 1$$ và bốn tam giác nhận được khi cắt một hình vuông như vậy theo hai đường chéo. Hình này là một hình trải phẳng (khai triển) của hình lập phương cạnh $$1$$. Điều đó có nghĩa là khi gấp nó theo các đường đã vạch, ta thu được hình lập phương đó. Cùng với bốn tam giác màu xanh lá cây tiếp giáp được giới hạn bởi nét đứt, nó tạo thành một hình vuông cạnh $$2\sqrt{2}$$. Vì $$2\sqrt{2} < 3$$ nên ta có thể đặt hình này vào bên trong hình vuông $$3 \times 3$$, đúng như đã vẽ trên hình. Bây giờ gấp toàn bộ hình vuông lại và gập gọn tùy ý những phần thừa (không tô hồng), ta sẽ bọc kín được hình lập phương.

**10.** *Đáp số.* Có thể. Cách thực hiện được chỉ ra trên hình 3.

![Hình 3. Cách xếp chín số từ 1 đến 9 quanh vòng tròn](/public/kvant/1971-06/figures/scan-0027.jpg)

*Hình 3.*

Có thể dừng lời giải ở đây, nhưng chúng tôi sẽ giải thích cách tìm ra nó, và nhân tiện chứng minh rằng đáp số của bài toán là duy nhất. Ta cố gắng ghi lại một cách trực quan trên giấy xem những chữ số nào có thể đứng cạnh nhau, còn những chữ số nào không thể. Với mục đích này, ta lập bảng như hình bên phải. Trong bảng này, các hàng và các cột được đánh số từ $$1$$ đến $$9$$. Nếu hai chữ số có thể đứng cạnh nhau thì ở giao của hàng và cột tương ứng đặt dấu cộng, nếu không thể thì đặt dấu trừ.

|   | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| **1** | | − | + | − | − | − | + | − | − |
| **2** | − | | − | − | − | + | − | − | + |
| **3** | + | − | | − | + | − | − | + | − |
| **4** | − | − | − | | − | − | + | − | + |
| **5** | − | − | + | − | | + | − | + | − |
| **6** | − | + | − | − | + | | + | − | − |
| **7** | + | − | − | + | − | + | | − | + |
| **8** | − | − | + | − | + | − | − | | + |
| **9** | − | + | − | + | − | − | + | + | |

![Hình 4. Đồ thị biểu diễn các cặp số có thể đứng cạnh nhau trong bài toán 10](/public/kvant/1971-06/figures/scan-0028.jpg)

*Hình 4.*

Ta cũng có thể làm cách khác. Vẽ chín vòng tròn nhỏ và điền vào đó các chữ số từ $$1$$ đến $$9$$. Nối bằng một đoạn thẳng mọi cặp vòng tròn mà các chữ số trong đó có thể đứng cạnh nhau. Nếu hai chữ số không thể kề nhau thì không nối. Vẽ lại sơ đồ thu được để «gỡ rối» nó hết mức có thể. Kết quả thu được trên hình 4. Khi đã dựng được hình này, câu hỏi có thể phát biểu lại như sau: có thể chỉ đi dọc theo các đường nối để đi qua tất cả các vòng tròn của hình mỗi vòng đúng một lần rồi quay về chỗ cũ hay không? Ta sẽ giải bài toán bằng cách nhìn vào hình vẽ này, mặc dù hoàn toàn có thể sử dụng bảng.

Vì $$4$$ chỉ nối với $$7$$ và $$9$$ nên $$7$$ và $$9$$ chắc chắn là hai số kề với nó trên vòng tròn. Tương tự, hai số kề với $$2$$ là $$6$$ và $$9$$. Như vậy, $$2$$ và $$4$$ là hai số kề với $$9$$, còn $$7$$ và $$8$$ chắc chắn không kề với $$9$$. Suy ra có thể gạch bỏ các cạnh nối $$9$$ với $$7$$ và $$8$$ (đúng như đã làm trên hình vẽ). Tương tự, $$1$$ có hai số kề là $$3$$ và $$7$$. Do đó hai số kề với $$7$$ là $$1$$ và $$4$$, nên có thể gạch bỏ cạnh nối $$7$$ với $$6$$. Giờ đây $$8$$ chỉ còn nối với $$3$$ và $$5$$, suy ra có thể gạch bỏ cạnh nối giữa $$3$$ và $$5$$. Các đường còn lại tạo thành một chu trình khép kín, và đó chính là lời giải duy nhất (sai khác chỉ ở chiều đi vòng).

**11.** Ta lập một bảng nhỏ:

| Câu hỏi | Đáp | Câu hỏi | Đáp |
|---|---|---|---|
| $$A$$ ở Pravdin? | | $$G$$ ở Pravdin? | |
| $$B$$ ở Pravdin? | | Trận đấu diễn ra ở Pravdin? | |
| $$V$$ ở Pravdin? | | Đội Pravdin thắng? | |

Giải bài toán nghĩa là điền các từ «có» hoặc «không» vào các ô trống của bảng sao cho không mâu thuẫn với giả thiết. Chính xác hơn, phải tìm tất cả các cách điền như vậy, vì có thể có nhiều hơn một cách. Cùng lắm ta có thể duyệt hết mọi cách điền có thể (tổng cộng có 64 cách) và với mỗi cách đều kiểm tra xem có mâu thuẫn với giả thiết hay không. Nhưng dĩ nhiên đó không phải là cách giải đẹp. Ta sẽ giải theo cách khác.

1) Từ lời nói của $$V$$ suy ra đội Pravdin đã thắng. Ta chứng minh điều này. Nếu $$V$$ ở Pravdin thì lời nói của anh ta là thật, và đội Pravdin đã thắng. Nếu $$V$$ ở Lgunov thì lời nói của anh ta là dối, và đội Pravdin lại vẫn là đội thắng.

2) Từ lời nói của $$B$$ suy ra $$B$$ ở Lgunov, vì lời nói của anh ta chắc chắn sai. Ta chứng minh điều này. Ta đã biết đội Pravdin thắng. Nếu $$G$$ ở Pravdin thì anh ta không thể nói đội của họ thua, vì đó sẽ là lời nói dối. Nếu $$G$$ ở Lgunov thì anh ta cũng không thể nói điều đó, vì đó sẽ là lời nói thật.

3) Từ lời nói của $$G$$ suy ra $$A$$ ở Pravdin. Ta chứng minh điều này. Nếu $$G$$ ở Pravdin thì $$A$$ thực sự cùng thành phố với anh ta, tức là ở Pravdin. Nếu $$G$$ ở Lgunov thì $$A$$ không cùng thành phố với anh ta, tức là $$A$$ lại ở Pravdin.

4) Bây giờ rất dễ trả lời mọi câu hỏi. Từ lời nói cuối cùng của $$A$$ suy ra sự việc diễn ra tại Pravdin, còn $$V$$ và $$G$$ đến từ Lgunov.

*Đáp số.* $$A$$ đến từ Pravdin; $$B, V, G$$ đến từ Lgunov; trận đấu diễn ra ở Pravdin; đội Pravdin đã thắng.

**12.** Rõ ràng các xe buýt vượt qua người đi bộ sau những khoảng thời gian bằng nhau. (Mỗi khoảng thời gian như vậy bằng $$\frac{v_1 t}{v_1 - v_2}$$, trong đó $$t$$ là khoảng thời gian giãn cách giữa các xe buýt, $$v_1$$ là vận tốc xe buýt, $$v_2$$ là vận tốc người đi bộ. Tuy nhiên ta sẽ không dùng công thức này.) Do đó giữa hai thời điểm liên tiếp bị xe buýt vượt qua, người đi bộ luôn đi được những quãng đường bằng nhau. Gọi quãng đường này là $$x$$.

![Hình 5. Quãng đường AB dài 4 km và 6 điểm xe buýt vượt người đi bộ](/public/kvant/1971-06/figures/scan-0029.jpg)

*Hình 5.*

Trên hình 5, đoạn thẳng $$AB$$ đánh dấu bằng dấu ngoặc nhọn biểu thị quãng đường $$4\text{ km}$$ mà người đó đã đi trong lần đầu. Ta đánh dấu trên đó $$6$$ điểm $$P_1, P_2, P_3, P_4, P_5, P_6$$ nơi các xe buýt vượt qua anh. Số khoảng giữa chúng là $$5$$, và mỗi khoảng có độ dài bằng $$x$$. Còn lại hai đoạn đường ở hai đầu mút $$AP_1$$ và $$P_6 B$$ mà người đó đã đi trước khi bị chiếc xe buýt đầu tiên vượt và sau khi bị chiếc xe buýt cuối cùng vượt (được vẽ bằng đường màu đỏ trên hình). Độ dài mỗi đoạn này nhỏ hơn $$x$$. Ta chứng minh điều này. Giả sử chẳng hạn $$P_6 B \geqslant x$$. Khi đó trên đoạn $$P_6 B$$ sẽ đặt được thêm một điểm $$P_7$$ sao cho $$P_6 P_7 = x$$. Tại điểm này tất nhiên người đó cũng sẽ bị xe buýt vượt qua, và tổng cộng trên $$4\text{ km}$$ đó người đó bị hơn sáu xe buýt vượt, mâu thuẫn với giả thiết. Việc $$AP_1 < x$$ được chứng minh tương tự. Tính đến tất cả những điều đó, ta có thể viết:

$$5x \leqslant 4 < 7x. \tag{1}$$

Tương tự, vì trên đoạn đường $$7\text{ km}$$ có $$8$$ điểm cách đều nhau một khoảng $$x$$, và hai đoạn đầu mút cũng lại nhỏ hơn $$x$$:

$$7x \leqslant 7 < 9x. \tag{2}$$

Từ (1) ta suy ra $$x \leqslant \frac{4}{5}$$, còn từ (2) ta suy ra $$x > \frac{7}{9}$$.

Bây giờ ta cần xác định xem có thể đặt được bao nhiêu điểm cách đều nhau một khoảng $$x\text{ km}$$ trên đoạn đường dài $$17\text{ km}$$.

Vì $$\frac{17}{4/5} = 21\frac{1}{4}$$, còn $$\frac{17}{7/9} = 21\frac{6}{7}$$, nên $$21\frac{1}{4} \leqslant \frac{17}{x} < 21\frac{6}{7}$$ hay

$$21\frac{1}{4} x \leqslant 17 < 21\frac{6}{7} x. \tag{3}$$

Ta chứng minh rằng trên đoạn đường $$17\text{ km}$$ có $$21$$ hoặc $$22$$ xe buýt vượt qua người đi bộ. Thật vậy, nếu có $$20$$ xe buýt (hoặc ít hơn) vượt qua, thì số khoảng dài $$x$$ giữa chúng là $$19$$ (hoặc ít hơn), suy ra $$17 < 21x$$, mâu thuẫn với (3). Nếu có $$23$$ xe buýt (hoặc nhiều hơn) vượt qua, thì $$17 > 22x$$, cũng mâu thuẫn với (3).

*Đáp số.* $$21$$ hoặc $$22$$ xe buýt.

## Con lắc kỳ lạ {#bai-7}

*N. A. Mints · Kvant 1971 № 6, tr. 30–32 · [Nguyên bản](https://www.kvant.digital/issues/1971/6/mints-strannyiy_mayatnik-7272bccc/)*

Con lắc toán học thông thường quen thuộc với các bạn không làm thay đổi mặt phẳng dao động của nó.

Chính dựa vào tính chất này của con lắc mà người ta thực hiện thí nghiệm nổi tiếng chứng minh sự tự quay của Trái Đất — thí nghiệm Foucault. Một con lắc treo trên sợi dây dài thực hiện dao động. Phía dưới nó người ta vạch một vòng tròn giống như mặt đồng hồ. Nhờ mặt phẳng dao động của con lắc không đổi đối với các ngôi sao cố định, trong khi Trái Đất quay quanh trục của nó, theo thời gian con lắc lần lượt đi qua tất cả các vạch chia trên vòng tròn. Ở địa cực, sau một ngày đêm vòng tròn dưới con lắc sẽ quay trọn một vòng. Lần đầu tiên thí nghiệm này được nhà vật lý người Pháp L. Foucault tiến hành năm 1851 dưới mái vòm điện Panthéon ở Paris với một con lắc dài $$67\text{ m}$$.

Nhưng liệu có phải con lắc nào cũng nhất thiết giữ nguyên mặt phẳng dao động hay không? Dù sao thì sợi dây treo vẫn cho phép nó dao động trong bất kỳ mặt phẳng thẳng đứng nào.

Hãy thử làm một con lắc như trên hình 1. Để làm điều đó, hãy lấy một sợi dây, gấp đôi lại, rồi buộc thêm một sợi dây nữa vào chính giữa. Ở đầu kia của sợi dây thứ hai này, buộc một chiếc thìa, chiếc kéo hoặc vật nào đó — thế là con lắc đã hoàn thành. (Đoạn dây treo thẳng đứng phải đủ dài. Ít nhất không ngắn hơn đoạn dây treo xiên.)

Hãy treo con lắc bằng hai đầu của sợi dây gấp đôi lên hai chiếc đinh hoặc đinh ghim (ví dụ, ở khung cửa). Bây giờ nếu kéo con lắc lệch khỏi vị trí cân bằng rồi thả ra, bạn sẽ thấy một cảnh tượng thú vị. Con lắc sẽ chuyển động theo hình elip, hơn nữa hình elip này liên tục biến đổi, kéo dài lúc về phía này, lúc về phía kia. Tại sao lại xảy ra điều đó?

![Hình 1, 2, 3. Con lắc chữ Y, các lực trên con lắc thường và các lực trên con lắc chữ Y](/public/kvant/1971-06/figures/scan-0030.jpg)

*Hình 1.*

![Các lực tác dụng lên con lắc đơn có một điểm treo](/public/kvant/1971-06/figures/scan-0030.jpg)

*Hình 2.*

![Các lực căng dây tác dụng lên con lắc chữ Y khi bị lệch khỏi mặt phẳng treo](/public/kvant/1971-06/figures/scan-0030.jpg)

*Hình 3.*

Đối với con lắc có một điểm treo (hình 2), không có mặt phẳng dao động nào được ưu tiên cả. Dù độ lệch ban đầu của con lắc ra sao, tất cả các lực tác dụng lên nó đều nằm trong cùng một mặt phẳng. Chỉ cần khi thả con lắc đừng đẩy nó lệch sang bên.

Thật vậy, hãy dựng một mặt phẳng đi qua vị trí ban đầu và vị trí bị lệch của con lắc. Hiển nhiên cả trọng lực $$mg$$ lẫn lực căng dây $$T$$ đều nằm trong mặt phẳng này. Do đó, hợp lực của các lực ấy — chính là lực làm cho con lắc dao động — ở mọi vị trí lệch của con lắc cũng nằm trong cùng mặt phẳng đó. Điều này có nghĩa là không có lực nào có thể kéo con lắc ra khỏi mặt phẳng này. Chính vì thế mà con lắc giữ nguyên mặt phẳng dao động của nó.

Con lắc của chúng ta lại khác. Ở đây, hai điểm treo cố định cùng đường dây dọi đã ấn định chặt chẽ một mặt phẳng ban đầu. Vì thế, ngay từ đầu con lắc đã bị kéo lệch sao cho nó không nằm trong mặt phẳng này.¹ Lực căng dây (hình 3) có một thành phần vuông góc với mặt phẳng ban đầu. Nhờ thành phần này mà chuyển động của con lắc thoát ra khỏi mặt phẳng ban đầu. Đồng thời, vì lực căng dây không đổi nên thành phần vuông góc của nó cũng biến thiên. Tiếp theo, khi lệch về phía đối diện, con lắc lại kéo căng sợi dây cố định kia. Điều này dẫn tới sự xuất hiện của một lực tác dụng theo hướng khác. Và như thực nghiệm cho thấy, khi ấy xuất hiện chuyển động theo hai phương vuông góc nhau.

¹ Dĩ nhiên, nếu kéo con lắc lệch đúng vuông góc với mặt phẳng treo, nó sẽ dao động trong một mặt phẳng duy nhất vuông góc với mặt phẳng treo. Nhưng trên thực tế hầu như luôn có độ lệch khỏi phương vuông góc và vận tốc không nằm trong mặt phẳng của độ lệch ban đầu.

Những đường cong mà con lắc của chúng ta vẽ ra được gọi là *hình Lissajous*. Hình Lissajous nhận được khi tổng hợp hai dao động vuông góc với nhau. Chúng có thể khá phức tạp, đặc biệt khi tần số của dao động dọc và dao động ngang gần nhau. Nếu hai tần số bằng nhau thì quỹ đạo chuyển động sẽ là hình elip. Hình vẽ trên hình 4 do một con lắc có phương trình chuyển động: $$x = \sin 3t$$, $$y = \sin 5t$$ vạch ra. Hình 5 ứng với dao động $$x = \sin 3t$$, $$y = \sin 4t$$.

![Hình 4. Hình Lissajous ứng với x = sin 3t và y = sin 5t](/public/kvant/1971-06/figures/scan-0031.jpg)

*Hình 4.*

![Hình 5. Hình Lissajous ứng với x = sin 3t và y = sin 4t](/public/kvant/1971-06/figures/scan-0031.jpg)

*Hình 5.*

Tỉ số tần số có thể thay đổi bằng cách thay đổi tỉ số chiều dài giữa sợi dây treo thẳng đứng và sợi dây treo xiên. Tuy việc tính toán tần số dao động của con lắc khá phức tạp, nhưng việc nhìn thấy các hình mà nó vạch ra lại đơn giản hơn nhiều.

Để quan sát các hình Lissajous, bạn có thể gắn vào dây treo của con lắc một cái xô nhỏ thủng đáy đựng cát, và trải lên sàn một tấm bìa sơn màu sẫm. Khi đó con lắc sẽ «vẽ» rõ nét quỹ đạo chuyển động của mình.

![Hình 6. Ảnh chụp quỹ đạo con lắc chữ Y với sự đổi hướng đột ngột](/public/kvant/1971-06/figures/scan-0032.jpg)

*Hình 6.*

Cũng có thể chụp ảnh quỹ đạo chuyển động của con lắc. Hãy lấy một quả dọi hoặc một quả cầu nhỏ nặng và sơn màu trắng. Làm hệ dây treo từ dây tối màu giống như con lắc ở hình 1. Trải dưới con lắc một tờ giấy nhám màu đen. Giấy bóng có thể bị lóa và gây cản trở việc quan sát. Cần chụp từ trên xuống. Đặt máy ảnh sao cho mặt phẳng ống kính nằm ngang. Với thời gian phơi sáng đủ dài, trên ảnh sẽ thấy rõ những quỹ đạo sắc nét.

Trên các hình 6 và 7 là những bức ảnh chụp quỹ đạo thu được bằng cách đó. Có thể thấy con lắc đã thay đổi phương dao động như thế nào. Trên hình 6, sự thay đổi này diễn ra đột ngột hơn. Thời gian phơi sáng của hai bức ảnh này khác nhau. Điều đó thấy ngay từ việc độ dài các quỹ đạo không như nhau.

![Hình 7. Ảnh chụp quỹ đạo con lắc chữ Y với thời gian phơi sáng dài hơn](/public/kvant/1971-06/figures/scan-0032.jpg)

*Hình 7.*

Các đường cong thu được trông như nội tiếp trong một hình bình hành. Trên thực tế chúng phải nội tiếp trong một hình chữ nhật. Việc ta không thu được hình chữ nhật có lời giải thích đơn giản: mặt phẳng ống kính đã không hoàn toàn nằm ngang.

Trong các thí nghiệm với con lắc, cần lưu ý rằng quỹ đạo tương đối chuẩn chỉ thu được khi không có sự tắt dần mạnh. Dao động của con lắc có khối lượng vật nặng nhỏ và thể tích khá lớn sẽ tắt dần nhanh chóng. Con lắc như vậy chỉ lắc vài lần, biên độ giảm rất nhanh. Tự nhiên, với chuyển động bị tắt dần mạnh thì không thể quan sát và chụp ảnh sự đổi hướng dao động của con lắc được.

Ta thường xuyên bắt gặp các hình Lissajous trong những trường hợp có các dao động vuông góc với nhau. Chẳng hạn, chúng luôn xuất hiện khi tinh chỉnh dao động ký (ôxilô).

## Bài toán М86—М90; Ф98—Ф102 {#bai-8}

*Chuyên mục Đề bài Kvant · Tạp chí Kvant 1971, Số 6 · tr. 33–34*

### Toán học

**М86.** Đáy của một chiếc hộp hình chữ nhật được lát kín bằng các viên gạch kích thước $$2 \times 2$$ và $$1 \times 4$$. Người ta đổ hết các viên gạch ra khỏi hộp và vô tình làm mất một viên gạch $$2 \times 2$$. Thay vào đó, người ta tìm được một viên gạch $$1 \times 4$$. Hãy chứng minh rằng bây giờ không thể lát kín đáy hộp bằng số gạch đó được nữa.

*L. G. Limanov*

**М87.** Chứng minh rằng nếu ba đường tròn có cùng bán kính đi qua một điểm thì ba giao điểm còn lại từng đôi một của các đường tròn này nằm trên một đường tròn có cùng bán kính (hình 1).

![Hình 1: Ba đường tròn cùng bán kính đi qua một điểm và đường tròn nét đứt đi qua ba giao điểm còn lại](/public/kvant/1971-06/figures/scan-0033.jpg)

**М88.** Các hệ số $$a, b, c$$ của phương trình $$x^3 + ax^2 + bx + c = 0$$ phải thỏa mãn điều kiện gì để ba nghiệm của nó lập thành một cấp số cộng?

*M. F. Bezborodnikov*

**М89.** Chứng minh rằng trong mọi đa giác lồi, trừ hình bình hành, có thể chọn được ba cạnh mà khi kéo dài chúng sẽ tạo thành một tam giác bao trọn đa giác đã cho. (Chẳng hạn, trên hình 2, đa giác được viền bằng đường màu đen; ba đường thẳng màu đỏ thỏa mãn điều kiện bài toán, còn ba đường thẳng màu xanh thì không.)

![Hình 2: Đa giác lồi viền đen với ba đường thẳng đỏ tạo thành tam giác bao trọn nó và ba đường thẳng xanh không thỏa mãn](/public/kvant/1971-06/figures/scan-0033.jpg)

*I. M. Yaglom*

**М90.** Chứng minh rằng nếu $$x_1 < x_2 < x_3 < \dots$$ là các số tự nhiên, thì

$$\frac{\sqrt{x_2 - x_1}}{x_2} + \frac{\sqrt{x_3 - x_2}}{x_3} + \dots + \frac{\sqrt{x_n - x_{n-1}}}{x_n} < 1 + \frac{1}{2} + \frac{1}{3} + \dots + \frac{1}{n^2 - 1} + \frac{1}{n^2}.$$

*G. I. Natanson*

### Vật lý

**Ф98.** Có thể tạo ra hiệu điện thế cực đại bằng bao nhiêu nếu trong tay có một nguồn điện có suất điện động $$E$$ và $$n$$ tụ điện giống hệt nhau, mỗi tụ có điện dung $$c$$?

*L. G. Aslamazov*

**Ф99.** Trên hình 3 là các giản đồ $$V - T$$ của hai quá trình tròn. Trong quá trình nào chất khí thực hiện công lớn hơn: trong quá trình $$1 \to 2 \to 3 \to 1$$ hay trong quá trình $$1 \to 3 \to 4 \to 1$$?

![Hình 3: Giản đồ V-T của hai quá trình tròn 1-2-3-1 và 1-3-4-1](/public/kvant/1971-06/figures/scan-0034.jpg)

*I. Sh. Slobodetsky*

**Ф100.** Ở độ cao $$200\text{ km}$$, mật độ khí quyển bằng $$1{,}6 \cdot 10^{-10}\text{ kg/m}^3$$. Hãy ước lượng lực cản mà một vệ tinh có tiết diện ngang $$0{,}5\text{ m}^2$$ và khối lượng $$10\text{ kg}$$ chịu phải khi bay ở độ cao này.

**Ф101.** Treo một viên bi vào một lò xo rất nhẹ có độ cứng $$k$$ đang treo thẳng đứng. Ban đầu lò xo không bị dãn. Sau đó thả viên bi ra. Viên bi sẽ đạt vận tốc cực đại bằng bao nhiêu trong quá trình chuyển động? Khối lượng của viên bi là $$m$$.

*S. A. Belyaev*

**Ф102.** Trong một bình kín hoàn toàn, người ta trộn đều khí ôxi và khí heli với lượng như nhau. Sau đó, trên thành bình người ta khoét một lỗ nhỏ. Thành phần của chùm phân tử bay ra từ lỗ đó như thế nào?

*I. Sh. Averbukh*

## Xếp các đồng xu {#bai-9}

*Mục Trò chơi toán học (từ Scientific American, Martin Gardner biên tập; I. I. Moroz dịch) · Tạp chí Kvant 1971, Số 6 · tr. 34*

*Ghi chú của tòa soạn:* Trong số này chúng tôi đăng một vài bài toán từ tạp chí *Scientific American*, chuyên mục "Trò chơi toán học". Người biên tập lâu năm của chuyên mục "Trò chơi toán học" là Martin Gardner. Bài toán ở trang bìa thứ tư cũng được lấy từ chuyên mục này. (Bản dịch do I. I. Moroz thực hiện.)

Bài toán nhỏ này do Kobon Fujimura người Nhật Bản nghĩ ra. Hãy xếp mười đồng xu như trong hình vẽ. Cần bỏ đi ít nhất bao nhiêu đồng xu để không còn tìm thấy bất kỳ tam giác đều nào (với kích thước bất kỳ) có các đỉnh là tâm của các đồng xu còn lại?

![Hình tam giác gồm 10 đồng xu xanh xếp thành 4 hàng](/public/kvant/1971-06/figures/scan-0034.jpg)

## Con số kỳ lạ {#bai-10}

*Mục Trò chơi toán học (từ Scientific American, Martin Gardner biên tập; I. I. Moroz dịch) · Tạp chí Kvant 1971, Số 6 · tr. 34*

Hãy tìm một số có mười chữ số sao cho chữ số đầu tiên của nó chỉ tổng số chữ số $$0$$ có trong số đó, chữ số thứ hai chỉ tổng số chữ số $$1$$, và cứ tiếp tục như vậy cho đến chữ số cuối cùng chỉ tổng số chữ số $$9$$ có trong số đó (tất nhiên, số $$0$$ cũng là một chữ số). Chỉ có duy nhất một lời giải.

## Lời giải các bài toán М34—М38; Ф52—Ф58 {#bai-11}

*Chuyên mục Lời giải · Tạp chí Kvant 1971, Số 6 · tr. 35–45*

![Tranh minh họa đầu mục Lời giải: ba chú lùn dùng kiếm cắt gọt quả cầu thành khối đa diện](/public/kvant/1971-06/figures/scan-0035.jpg)

*Trong số này chúng tôi đăng lời giải các bài toán М34—М38.*

### М34

**Đề bài.** *Chứng minh rằng nếu một số tự nhiên chia hết cho $$10\,101\,010\,101$$ thì trong biểu diễn thập phân của nó có ít nhất sáu chữ số khác không.*

Bài toán được giải rất dễ dàng nếu số $$A$$ chia hết cho $$10\,101\,010\,101$$ có không quá 12 chữ số; khi đó nó nhất thiết có dạng $$\overline{abababababab}$$, và bài toán đã được giải.

Chỉ còn phải nghĩ ra cách nào đó để quy bài toán về trường hợp này.

Ta ký hiệu số $$10\,101\,010\,101$$ là $$M$$. Ta sẽ chứng minh rằng nếu số $$A$$ chia hết cho $$M$$ thì tồn tại một số $$C$$ có không quá 12 chữ số, cũng chia hết cho $$M$$ và có số chữ số khác không không lớn hơn số chữ số khác không của $$A$$.

**Bổ đề.** Nếu $$A$$ chia hết cho $$M$$ và có nhiều hơn 12 chữ số (kể cả các chữ số không), thì tồn tại một số $$B$$ cũng chia hết cho $$M$$, nhỏ hơn $$A$$ và có số chữ số khác không không nhiều hơn $$A$$.

*Chứng minh.* Giả sử $$A = \overline{a_1 a_2 a_3 \dots a_n}$$; ta gạch bỏ chữ số đầu tiên $$a_1$$ của nó và cộng chính chữ số đó vào hàng thấp hơn 12 bậc, chẳng hạn:

$$123\,456\,789\,123\,456 \to 23\,456\,789\,123\,456 + 1 = 23\,456\,789\,123\,556$$

*(thực hiện phép cộng thẳng hàng: chữ số $$1$$ cộng vào chữ số $$4$$ ở hàng trăm được $$5$$, tức kết quả in trong nguyên văn là $$23\,456\,789\,123\,556$$).*

Số thu được chắc chắn nhỏ hơn số ban đầu: dễ dàng kiểm tra rằng ta chỉ vừa trừ khỏi số $$A$$ một lượng $$a_1 \cdot (10^{n-1} - 10^{n-13})$$. Biểu thức trong ngoặc là tích $$10^{n-13} \times (10^{12} - 1)$$; thừa số thứ hai rõ ràng chia hết cho $$M$$ *(nguyên văn in nhầm là $$A$$, đúng ra là $$M$$ — ND)* (đó là số gồm 12 chữ số $$9$$), nên hiệu thu được chia hết cho $$M$$ *(nguyên văn in nhầm là $$A$$ — ND)*. Chỉ còn nhận xét rằng số chữ số có nghĩa (khác không) trong số thu được không lớn hơn trong số ban đầu. Trong ví dụ của chúng ta số lượng đó còn giảm đi một đơn vị; tuy nhiên điều đó có thể không xảy ra nếu ở vị trí thứ 13 là chữ số $$0$$ hoặc nếu ở đó là một chữ số đủ lớn, còn ở vị trí liền trước là chữ số $$0$$, như trong ví dụ:

$$888\,888\,888\,880\,421 \to 88\,888\,888\,880\,421 + 8 = 88\,888\,888\,881\,221$$

*(ta chưa xét thêm trường hợp xảy ra nhớ sang cả hàng thứ 12, nhưng dễ thấy khi đó số chữ số khác không thậm chí còn giảm đi)*. Bổ đề đã được chứng minh.

Bây giờ, nếu $$A$$ chia hết cho $$M$$, ta trừ khỏi $$A$$ chữ số đầu tiên của nó nhân với $$10^{n-13} \cdot (10^{12} - 1)$$. Với số thu được ta lặp lại đúng phép biến đổi đó và cứ tiếp tục cho đến khi thu được một số có 12 chữ số. Vì trong số này có không ít hơn sáu chữ số khác không, nên trong $$A$$ cũng có không ít hơn sáu chữ số khác không.

Phần lớn bạn đọc giải bài này đều cố xét thương của phép chia $$A$$ cho $$M$$; nhưng giải bằng cách đó rất khó, bởi khi nhân ngược thương đó với $$10\,101\,010\,101$$ các chữ số của nó "dính" vào nhau, có thể xảy ra nhiều phép nhớ ở các hàng, và việc kiểm soát kết quả gần như không thể. Ý tưởng của lời giải là xét các phép nhớ đó từng cái một.

*A. K. Tolpygo*

### М35

**Đề bài.** *Một khối 19 mặt được ngoại tiếp quanh một mặt cầu bán kính $$10$$. Chứng minh rằng trên bề mặt của nó tồn tại hai điểm có khoảng cách lớn hơn $$21$$.*

**Lời giải thứ nhất.** Giả sử ngược lại, tức là khoảng cách giữa hai điểm bất kỳ trên bề mặt của khối 19 mặt này không lớn hơn $$21$$. *Khi đó* khối đa diện này nằm hoàn toàn bên trong mặt cầu bán kính $$11$$ đồng tâm với mặt cầu bán kính $$10$$, và mỗi mặt của nó nằm giữa hai mặt cầu. *Do đó* diện tích mỗi mặt không quá lớn, cụ thể là không vượt quá diện tích của hình tròn trên hình 1, có bán kính bằng $$\sqrt{21}$$. Trong khối đa diện của ta có 19 mặt, nên diện tích bề mặt $$S$$ của nó không vượt quá

$$19 \left[\pi \left(\sqrt{21}\right)^2\right] = \pi (20^2 - 1^2) = 399\pi.$$

![Hình 1: Khối đa diện ngoại tiếp mặt cầu bán kính 10 nằm bên trong mặt cầu bán kính 11](/public/kvant/1971-06/figures/scan-0036.jpg)

Nhưng khối đa diện ngoại tiếp mặt cầu bán kính $$10$$. *Từ đó* diện tích bề mặt của nó lớn hơn diện tích bề mặt mặt cầu này là $$4\pi (10)^2$$ *(nhắc lại: thể tích hình cầu bán kính $$R$$ là $$\frac{4}{3}\pi R^3$$, diện tích chỏm cầu có chiều cao $$h$$ là $$2\pi Rh$$, và riêng diện tích toàn bộ mặt cầu là $$4\pi R^2$$)*. Như vậy, một mặt $$S < 399\pi$$, mặt khác $$S > 400\pi$$. Mâu thuẫn thu được giải quyết bài toán. (Lời giải tương tự do D. Grigoryev từ Leningrad gửi đến.)

Trong lời giải (chưa chặt chẽ) này, chúng tôi đã lược bỏ chứng minh của ba khẳng định bắt đầu bằng ba từ in nghiêng ở trên: *khi đó*, *do đó*, *từ đó*. Chúng tôi để dành cho bạn đọc tự thực hiện các chứng minh đơn giản này, nhưng muốn lưu ý rằng tuy khẳng định thứ ba dễ dàng được chứng minh cho khối đa diện lồi nhờ so sánh thể tích của nó với thể tích hình cầu *(thật vậy, thể tích khối đa diện [nguyên văn in nhầm là "đa giác" — ND] bằng $$\frac{R \cdot S}{3}$$, trong đó $$R$$ là bán kính mặt cầu nội tiếp và $$S$$ là diện tích bề mặt của nó)*, song khẳng định có vẻ hiển nhiên về mặt trực giác và hoàn toàn đúng đắn rằng khối đa diện của chúng ta là lồi lại rất khó chứng minh chặt chẽ, bởi chính định nghĩa chặt chẽ về khối đa diện đã khá phức tạp. (Hãy xem, chẳng hạn, cuốn sách của I. Lakatos *Chứng minh và bác bỏ*, M., "Nauka", 1967.)

**Lời giải thứ hai.** Ta đặt ra một câu hỏi tổng quát hơn: số mặt nhỏ nhất có thể có của một khối đa diện ngoại tiếp mặt cầu bán kính $$r$$ và nằm hoàn toàn trong mặt cầu đồng tâm bán kính $$R > r$$ là bao nhiêu? (Đây là tình huống đời thường đã gợi ý cho tác giả bài toán này: với số nhát dao thẳng ít nhất là bao nhiêu ta có thể gọt hết lớp vỏ ngoài của quả cam mà không cắt vào bất kỳ miếng cùi nào? Rõ ràng sau khi gọt hết lớp vỏ ngoài, phần còn lại sẽ là một khối đa diện vì trên bề mặt không còn chỗ nào cong, do đó câu hỏi này tương đương với câu hỏi trên.)

Chúng tôi chưa biết đáp số chính xác cho câu hỏi tổng quát này, nhưng sẽ chứng minh một bất đẳng thức cho số mặt mà khi $$r = 10, R = 11$$ sẽ cho $$N > 22$$. Như vậy, nếu trong đề bài М35 thay khối 19 mặt bằng khối 22 mặt thì khẳng định của bài toán vẫn đúng.

Giả sử khối $$N$$ mặt ngoại tiếp mặt cầu bán kính $$r$$ và nằm hoàn toàn bên trong mặt cầu bán kính $$R$$. Xét một mặt bất kỳ của nó. Mặt phẳng chứa mặt này cắt ra từ mặt cầu ngoài một chỏm cầu (mặt cầu phân đoạn) có chiều cao $$R - r$$. Rõ ràng nếu dựng các chỏm cầu cho tất cả các mặt của khối đa diện, hợp của chúng sẽ phủ kín toàn bộ mặt cầu ngoài. Mỗi chỏm cầu trong số $$N$$ chỏm cầu là một mặt chỏm có chiều cao $$R - r$$, do đó có diện tích $$2\pi R(R - r)$$. Tổng diện tích tất cả các chỏm cầu lớn hơn diện tích mặt cầu. Vì vậy $$N \cdot 2\pi R(R - r) > 4\pi R^2$$, suy ra

$$N > \frac{2R}{R - r},$$

đặc biệt khi $$R = 11, r = 10$$ ta được $$N > 22$$.

Thú vị là từ bất kỳ bộ chỏm cầu nào phủ kín mặt cầu ngoài, ta đều có thể dựng được một khối đa diện ngoại tiếp mặt cầu trong. (Hãy chứng minh!) Do đó câu hỏi về số mặt tối thiểu hoàn toàn tương đương với câu hỏi sau: Số chỏm cầu tối thiểu $$N = N(h)$$ có chiều cao $$h$$ phủ kín mặt cầu bán kính $$1$$ là bao nhiêu? (Trong bài toán М35 thì $$h = \frac{1}{11}$$.)

Hiển nhiên $$N(h) > \frac{2}{h}$$, nhưng bất đẳng thức này chỉ phản ánh việc tổng diện tích các chỏm cầu lớn hơn diện tích mặt cầu, trong khi trực giác cho thấy với $$h < 1$$ các chỏm cầu phải chồng lấn lên nhau khá nhiều. Thật vậy, có thể chứng minh rằng với $$h$$ đủ nhỏ thì $$N(h) > 1{,}2 \frac{2}{h}$$. Các bạn hãy tự chứng minh, chẳng hạn, rằng khi $$h < 1$$ thì

$$N(h) > 1{,}001 \frac{2}{h}.$$

(Bạn đọc có thể tìm hiểu các lời giải của bài toán này và những bài toán tương tự trong cuốn sách của L. F. Toth, *Bố trí trên mặt phẳng, trên mặt cầu và trong không gian*, M., Fizmatgiz, 1958.)

*A. G. Kushnirenko*

### М36

**Đề bài.** *Chứng minh rằng trên mặt phẳng không thể bố trí bảy đường thẳng và bảy điểm sao cho qua mỗi điểm có ba đường thẳng đi qua và trên mỗi đường thẳng có ba điểm.*

Giả sử tồn tại một cách bố trí bảy điểm và bảy đường thẳng như vậy. Trước hết ta chứng minh rằng *mọi cặp điểm trong các điểm đã cho đều nằm trên một trong các đường thẳng đã cho*. Thật vậy, nếu $$A$$ là một trong các điểm này thì qua $$A$$ có ba đường thẳng đi qua, và trên mỗi đường thẳng đó có hai điểm đã cho khác (không kể $$A$$); do đó $$A$$ và bất kỳ điểm nào trong sáu điểm còn lại đều nằm trên một trong các đường thẳng đã cho. Hoàn toàn tương tự ta chứng minh được rằng *mọi cặp đường thẳng trong các đường thẳng đã cho đều cắt nhau tại một trong các điểm đã cho*: nếu $$a$$ là một trong các đường thẳng đó thì qua mỗi điểm trong ba điểm nằm trên nó có hai đường thẳng đi qua (không kể $$a$$), và do đó mỗi đường thẳng còn lại đều cắt $$a$$ tại một trong các điểm đã cho.

![Hình 2: Bao lồi của một tập hợp hữu hạn điểm là một đa giác lồi có các đỉnh tại một số điểm đó](/public/kvant/1971-06/figures/scan-0038.jpg)

Bây giờ ta xét bao lồi của tập hợp bảy điểm của chúng ta — hình lồi nhỏ nhất chứa cả bảy điểm đó. Đó sẽ là một đa giác lồi $$n$$ cạnh nào đó, với $$n \le 7$$ (có thể hình dung bằng cách đóng đinh vào bảy điểm đó rồi căng một sợi dây cao su bao quanh tất cả các đinh; sợi dây sẽ căng theo chu vi của một đa giác có đỉnh tại $$n$$ điểm đã cho, còn tất cả $$(7 - n)$$ điểm còn lại nằm bên trong hoặc trên biên của đa giác đó; xem hình 2). Rõ ràng trường hợp $$n \ge 4$$ là không thể — vì trên mỗi cạnh của đa giác $$n$$ cạnh phải có thêm một điểm thứ ba ngoài hai đỉnh, mà tổng cộng chỉ có bảy điểm. Trường hợp $$n = 3$$, khi bao lồi là một tam giác $$ABC$$ nào đó, cũng không thể. Thật vậy, nếu $$E$$ và $$F$$ là các điểm (trong số bảy điểm đã cho) nằm trên các cạnh $$AB$$ và $$BC$$, thì $$EF$$ và $$AC$$ — hai trong số các đường thẳng đã cho — phải cắt nhau tại một trong bảy điểm đã cho, thế nhưng chúng lại cắt nhau trên phần kéo dài của cạnh $$AC$$, tức là bên ngoài tam giác $$ABC$$. Ta gặp mâu thuẫn.

Hình 3 sẽ giúp tìm ra lỗi sai cho những bạn đã gửi cho chúng tôi lời giải không đúng của bài toán này.

![Hình 3: Cấu hình gần như thỏa mãn hoàn toàn các yêu cầu của bài toán М36, chỉ có một "đường thẳng" phải uốn cong](/public/kvant/1971-06/figures/scan-0038.jpg)

### М37

**Đề bài.** *Vào mỗi ô của một tờ giấy kẻ ô vô hạn người ta viết một số sao cho tổng các số trong mọi hình vuông (có các cạnh nằm trên các đường kẻ lưới) có giá trị tuyệt đối không vượt quá đơn vị. Chứng minh rằng khi đó tồn tại một số $$c$$ sao cho tổng các số trong mọi hình chữ nhật (có các cạnh nằm trên các đường kẻ lưới) không vượt quá $$c$$; nói cách khác, tổng các số trong mọi hình chữ nhật đều bị chặn. Hãy chứng minh điều này đúng với $$c = 4$$. Biết đâu các bạn có thể cải thiện ước lượng này (chẳng hạn, chứng minh rằng khẳng định đúng với $$c = 3$$ hoặc thậm chí $$c = 2$$).*

Lời giải mà chúng tôi trình bày dưới đây gần với lời giải do *A. Klimov* (Moskva) đề xuất.

Ta chứng minh rằng $$c = 4$$ thỏa mãn. Giả sử trong một hình chữ nhật kích thước $$a \times b$$ nào đó, tổng các số theo giá trị tuyệt đối bằng $$4 + \varepsilon$$, với $$\varepsilon > 0$$ ($$a < b$$). Ta dựng bốn hình vuông mà mỗi hình có ba cạnh nằm trên ba cạnh nào đó của hình chữ nhật $$a \times b$$ này; khi đó các đường thẳng chứa cạnh thứ tư của các hình vuông đó tạo thành một hình chữ nhật mới có kích thước $$2b - a$$ và $$\lvert 2a - b \rvert$$ (xem hình 4 và 5; trường hợp $$b = 2a$$ dĩ nhiên không thể xảy ra). Ta sẽ chứng minh rằng trong hình chữ nhật mới này, tổng các số theo giá trị tuyệt đối không nhỏ hơn $$4 + 3\varepsilon$$.

![Hình 4: Trường hợp 2a > b](/public/kvant/1971-06/figures/scan-0039.jpg)

![Hình 5: Trường hợp 2a < b. Hình chữ nhật ban đầu a × b viền đỏ, hình mới 2a − b × (2b − a) viền đen](/public/kvant/1971-06/figures/scan-0039.jpg)

Có thể coi rằng $$s_4 + s_5 + s_6 = 4 + \varepsilon$$ (nếu tổng này bằng $$-(4 + \varepsilon)$$, ta đổi dấu tất cả các số).

Xét trước trường hợp $$b < 2a$$. Khi đó:

$$s_5 = (s_4 + s_5) + (s_5 + s_6) - (s_4 + s_5 + s_6) \le 1 + 1 - 4 - \varepsilon = -2 - \varepsilon,$$

$$s_2 + s_8 = (s_1 + s_2 + s_3 + s_4 + s_5 + s_6) + (s_4 + s_5 + s_6 + s_7 + s_8 + s_9) - s_1 - s_3 - s_7 - s_9 - 2(s_4 + s_5 + s_6) \le 1 + 1 + 1 + 1 + 1 + 1 - 2(4 + \varepsilon) = -2 - 2\varepsilon,$$

từ đó $$s_2 + s_5 + s_8 \le -4 - 3\varepsilon$$.

Tương tự, nếu $$b > 2a$$, thì:

$$s_5 = -s_4 - s_6 + (s_4 + s_5 + s_6) \ge -1 - 1 + 4 + \varepsilon \ge 2 + \varepsilon,$$

$$s_2 + s_8 = (s_1 + s_2) + (s_2 + s_3) + (s_7 + s_8) + (s_8 + s_9) - (s_1 + s_2 + s_3 + s_4 + s_5 + s_6) - (s_4 + s_5 + s_6 + s_7 + s_8 + s_9) + 2(s_4 + s_5 + s_6) \ge 2 + 2\varepsilon,$$

$$s_2 + s_5 + s_8 \ge 4 + 3\varepsilon.$$

Như vậy, chúng ta đã chứng minh rằng nếu trong hình chữ nhật $$a_1 \times b_1$$ tổng các số theo giá trị tuyệt đối lớn hơn $$4 + \varepsilon$$, thì trong hình chữ nhật mới $$a_2 \times b_2$$, với $$a_2 = \lvert 2a_1 - b_1 \rvert$$, $$b_2 = 2b_1 - a_1$$, tổng các số theo giá trị tuyệt đối lớn hơn $$4 + 3\varepsilon$$. Từ hình chữ nhật $$a_2 \times b_2$$ ta có thể dựng theo đúng cách đó hình chữ nhật mới $$a_3 \times b_3$$ có tổng các số lớn hơn $$4 + 3 \cdot 3\varepsilon = 4 + 9\varepsilon$$, và cứ tiếp tục như vậy — một dãy vô hạn các hình chữ nhật $$a_1 \times b_1, a_2 \times b_2, a_3 \times b_3, \dots, a_n \times b_n, \dots$$ sao cho trong hình chữ nhật $$a_n \times b_n$$ tổng các số theo giá trị tuyệt đối lớn hơn $$4 + 3^{n-1}\varepsilon$$.

![Hình 6: Đồ thị hàm số f(k) = &#124;1 − 2k&#124; / (2 − k) trên đoạn 0 ≤ k ≤ 1](/public/kvant/1971-06/figures/scan-0040.jpg)

*Chú thích hình 6:* Đặt $$k_n = \frac{a_n}{b_n}$$. Khi đó $$k_{n+1} = f(k_n)$$, trong đó $$f(k) = \frac{\lvert 1 - 2k \rvert}{2 - k}$$. Đây là đồ thị hàm số trên đoạn $$0 \le k \le 1$$. Trong lời giải ta dùng tính chất: với mọi điểm $$M$$ ở nửa bên phải đồ thị thì $$MQ / MP > 2$$; nếu $$0 \le k \le \frac{1}{2}$$ thì $$0 \le f(k) \le \frac{1}{2}$$, hơn nữa $$f(f(k)) = k$$, tức là hàm $$f$$ trên đoạn $$0 \le k \le \frac{1}{2}$$ trùng với hàm ngược của nó và đồ thị đối xứng qua đường phân giác của góc phần tư thứ nhất.

![Hình 7: Ví dụ phản chứng cho c = 2 (trong tất cả các ô để trống đều là số 0)](/public/kvant/1971-06/figures/scan-0040.jpg)

Ta chứng minh rằng trong dãy này, tất cả các hình chữ nhật bắt đầu từ một chỉ số nào đó sẽ thuộc loại thứ hai, tức là thỏa mãn $$b_n > 2a_n$$. Thật vậy, trước hết dễ kiểm tra rằng nếu $$\frac{a_n}{b_n} < \frac{1}{2}$$, thì

$$\frac{a_{n+1}}{b_{n+1}} = \frac{b_n - 2a_n}{2b_n - a_n} < \frac{1}{2}.$$

Thứ hai, nếu $$\frac{a_n}{b_n} > \frac{1}{2}$$, thì

$$\frac{1 - \frac{a_{n+1}}{b_{n+1}}}{1 - \frac{a_n}{b_n}} = \frac{1 - \frac{2a_n - b_n}{2b_n - a_n}}{1 - \frac{a_n}{b_n}} = \frac{3b_n}{2b_n - a_n} > \frac{3b_n}{2b_n - \frac{b_n}{2}} = 2;$$

như vậy, đại lượng $$1 - \frac{a_n}{b_n}$$ khi chuyển từ $$n$$ sang $$n+1$$ sẽ tăng ít nhất gấp đôi cho đến khi ta đạt đến một hình chữ nhật có $$\frac{a_n}{b_n} \le \frac{1}{2}$$. Do đó, dù $$1 - \frac{a_1}{b_1}$$ nhỏ đến đâu, sau một vài phép biến đổi — không quá $$-1 - \log_2 \left(1 - \frac{a_1}{b_1}\right)$$ — ta sẽ đi tới một hình chữ nhật "loại hai", và về sau trong dãy chỉ gặp các hình chữ nhật loại đó.

Vì vậy, ta có thể coi ngay từ đầu rằng $$\frac{a_1}{b_1} < \frac{1}{2}$$. Khi đó:

$$a_3 = b_2 - 2a_2 = (2b_1 - a_1) - 2(b_1 - 2a_1) = 3a_1,$$

$$b_3 = 2b_2 - a_2 = 2(2b_1 - a_1) - (b_1 - 2a_1) = 3b_1.$$

Suy ra, tổng quát $$a_{2k+1} = 3^k a_1$$ và $$b_{2k+1} = 3^k b_1$$, trong khi tổng các số trong hình chữ nhật $$3^k a_1 \times 3^k b_1$$ lớn hơn $$4 + 9^k \varepsilon$$, nghĩa là bằng cách chọn $$k$$ đủ lớn, ta có thể làm cho tổng này lớn tùy ý. Đến đây không khó để thu được mâu thuẫn: rõ ràng mọi hình chữ nhật $$N a_1 \times N b_1$$ (với $$a_1, b_1, N$$ là các số nguyên) có thể chia thành $$a_1 b_1$$ hình vuông (cạnh $$N$$), nên tổng các số trong nó theo giá trị tuyệt đối không thể vượt quá $$a_1 b_1$$.

Hình 6 minh họa cho nửa sau của chứng minh. Trên hình 7 là một ví dụ mà tổng các số trong một hình chữ nhật nào đó bằng ba. Như vậy, với $$c = 2$$ khẳng định của bài toán là sai. Rất có thể ước lượng chính xác nhất là $$c = 4$$, nhưng chúng tôi chưa biết ví dụ nào chứng tỏ $$c > 3$$.

*N. B. Vasilyev*

### М38

**Đề bài.** *Đường tròn dựng trên đường cao $$AD$$ của tam giác vuông $$ABC$$ làm đường kính cắt cạnh góc vuông $$AB$$ tại $$K$$ và cạnh góc vuông $$AC$$ tại $$M$$. Đoạn thẳng $$KM$$ cắt đường cao $$AD$$ tại $$L$$. Biết rằng các đoạn thẳng $$AK, AL$$ và $$AM$$ lập thành một cấp số nhân (tức là $$\frac{AK}{AL} = \frac{AL}{AM}$$). Tìm các góc nhọn của tam giác $$ABC$$.*

Không khó để chứng minh rằng $$AKDM$$ là hình chữ nhật và $$L$$ là tâm của nó (hình 8). Hạ đường vuông góc $$AP$$ xuống $$KM$$. Khi đó:

$$AL^2 = AK \cdot AM = KM \cdot AP = 2 AL \cdot AP,$$

$$AL = 2AP, \quad \angle PLA = 30^\circ,$$

và vì $$AL = KL = ML$$ nên suy ra các góc nhọn của tam giác $$AKM$$ bằng $$15^\circ$$ và $$75^\circ$$. Tam giác $$ABC$$ cũng có các góc nhọn đó: $$\angle C = \angle BAD = \angle AKM$$.

![Hình 8: Tam giác vuông ABC với đường cao AD, đường tròn đường kính AD và hình chữ nhật AKDM](/public/kvant/1971-06/figures/scan-0041.jpg)

Lời giải như trên do *S. Kotanov* (Tbilisi) và *V. Krivitsky* (làng Kletnoye, tỉnh Minsk) gửi đến.

*L. M. Lopovok*

*Trong số này chúng tôi đăng lời giải các bài toán Ф52—Ф58.*

### Ф52

**Đề bài.** *Một quả bóng được ném thẳng đứng lên trên. Thời gian nào lớn hơn: thời gian đi lên hay thời gian rơi xuống?*

Động năng của quả bóng ở bất kỳ độ cao nào khi đi lên đều lớn hơn khi đi xuống. Thật vậy, nếu không có lực cản của không khí thì hai động năng đó bằng nhau. Do có lực cản của không khí, khi đi xuống động năng của quả bóng nhỏ hơn khi đi lên một lượng đúng bằng công tiêu hao để thắng lực cản của không khí. Điều đó có nghĩa là ở bất kỳ độ cao nào, vận tốc của quả bóng khi đi lên đều lớn hơn khi đi xuống. Rõ ràng vận tốc trung bình khi đi lên cũng lớn hơn. Do đó thời gian đi lên của quả bóng nhỏ hơn thời gian rơi xuống.

### Ф53

**Đề bài.** *Trong một bình có hai chất lỏng không trộn lẫn vào nhau với khối lượng riêng $$\rho_1$$ và $$\rho_2$$ và độ dày các lớp lần lượt là $$h_1$$ và $$h_2$$. Từ bề mặt chất lỏng trên, người ta thả một vật nhỏ có hình dạng thuôn nhẵn, vật này chạm đáy đúng vào thời điểm vận tốc của nó bằng không. Khối lượng riêng của vật liệu làm nên vật là bao nhiêu?*

Ta sử dụng sự kiện rằng thế năng mà vật có được ở bề mặt chất lỏng trên được tiêu hao để thắng lực cản trong quá trình chuyển động. Vì vậy:

$$mg(h_1 + h_2) = A_1 + A_2, \qquad (*)$$

trong đó $$m$$ là khối lượng vật, $$g$$ là gia tốc rơi tự do, $$A_1$$ là công của lực cản trong chất lỏng trên và $$A_2$$ là công của lực cản khi vật chuyển động trong chất lỏng dưới. Vì vật có hình dạng thuôn nhẵn nên lực cản chính là lực đẩy Ác-si-mét: $$F_1 = \rho_1 Vg$$ trong chất lỏng trên và $$F_2 = \rho_2 Vg$$ trong chất lỏng dưới ($$V$$ là thể tích vật). Do đó:

$$A_1 = \rho_1 V g h_1 \quad \text{và} \quad A_2 = \rho_2 V g h_2.$$

Thay các biểu thức của $$A_1$$ và $$A_2$$ vào phương trình $$(*)$$ và lưu ý rằng $$m = V\rho$$ ($$\rho$$ là khối lượng riêng của vật), ta được $$\rho(h_1 + h_2) = \rho_1 h_1 + \rho_2 h_2$$. Từ đó:

$$\rho = \frac{\rho_1 h_1 + \rho_2 h_2}{h_1 + h_2}.$$

Lời giải đúng do *V. Kalinichev* (Moskva), *Yu. Polonsky* (Zelenodolsk, TASSR) và nhiều bạn đọc khác gửi đến.

Tuy nhiên, đa số bạn đọc giải bài toán bằng cách phức tạp hơn. Có hai lực tác dụng lên vật chuyển động trong chất lỏng: trọng lực $$mg = \rho Vg$$ và lực đẩy Ác-si-mét (bằng $$F_1 = \rho_1 Vg$$ khi vật ở trong chất lỏng có khối lượng riêng $$\rho_1$$, và $$F_2 = \rho_2 Vg$$ khi ở trong chất lỏng $$\rho_2$$). Do vật thuôn nhẵn, các lực tác dụng lên nó trong mỗi chất lỏng là không đổi, nên vật chuyển động biến đổi đều. Ta viết phương trình chuyển động: trong chất lỏng trên $$mg - F_1 = ma_1$$ (gia tốc hướng xuống), trong chất lỏng dưới $$F_2 - mg = ma_2$$ (gia tốc hướng lên). Từ đó tìm được trong chất lỏng $$\rho_1$$ vật chuyển động với gia tốc $$a_1 = g\frac{\rho - \rho_1}{\rho}$$, còn trong chất lỏng $$\rho_2$$ với gia tốc $$a_2 = g\frac{\rho_2 - \rho}{\rho}$$.

Đi qua chất lỏng thứ nhất, vật đạt vận tốc $$V_0 = a_1 t_1$$, với $$t_1$$ là thời gian chuyển động thỏa mãn $$h_1 = \frac{a_1 t_1^2}{2}$$. Do đó $$V_0 = \sqrt{2a_1 h_1}$$. Với vận tốc này vật bắt đầu đi vào chất lỏng dưới. Vì vận tốc cuối bằng không nên $$V_0 - a_2 t_2 = 0$$ *(nguyên văn in nhầm $$a$$ thay vì $$a_2$$ — ND)*, suy ra $$t_2 = \frac{V_0}{a_2}$$. Trong thời gian này vật đi được quãng đường $$h_2 = V_0 t_2 - \frac{a_2 t_2^2}{2}$$. Thay $$V_0, a_2, t_2$$ vào, ta được:

$$h_2 = \frac{V_0^2}{a_2} - \frac{1}{2}\frac{V_0^2}{a_2} = \frac{1}{2}\frac{V_0^2}{a_2} = \frac{a_1 h_1}{a_2}.$$

Từ đó:

$$\frac{h_2}{h_1} = \frac{a_1}{a_2} = \frac{\rho - \rho_1}{\rho_2 - \rho}.$$

Giải phương trình cuối ta tìm được:

$$\rho = \frac{\rho_1 h_1 + \rho_2 h_2}{h_1 + h_2}.$$

### Ф54

**Đề bài.** *Ampe kế trong mạch điện vẽ trên hình 9 chỉ giá trị bao nhiêu? Điện trở của ampe kế rất nhỏ.*

Trước hết ta tìm cường độ dòng điện đi qua nguồn. Để làm điều đó cần tìm điện trở toàn mạch. Điện trở ampe kế nhỏ không đáng kể so với điện trở toàn mạch nên có thể coi bằng không. Điều này cho phép vẽ lại mạch điện như hình 10. Từ đó tính được điện trở toàn mạch bằng $$7{,}5\text{ }\Omega$$. Vì vậy cường độ dòng điện qua nguồn là

$$I_0 = \frac{30\text{ V}}{7{,}5\text{ }\Omega} = 4\text{ A}.$$

![Hình 9: Sơ đồ mạch điện ban đầu gồm nguồn 30 V, các điện trở 15 Ω, 10 Ω và ampe kế A](/public/kvant/1971-06/figures/scan-0042.jpg)

![Hình 10: Sơ đồ mạch điện tương đương khi coi điện trở ampe kế bằng 0](/public/kvant/1971-06/figures/scan-0042.jpg)

Dòng điện qua nguồn bằng tổng dòng điện qua ampe kế và dòng điện $$I_1$$ đi qua điện trở $$R_1$$. Ta tìm $$I_1$$. Tại nút $$A$$, dòng điện $$I_0$$ chia đôi đều cho nhánh trên và nhánh dưới. Do đó qua điện trở $$R_2$$ có dòng điện $$I_2 = 2\text{ A}$$. Tại nút $$B$$, dòng điện này lại chia đôi đều cho hai điện trở giống nhau $$R_1$$ và $$R_3$$. Vì vậy qua $$R_1$$ có dòng điện $$1\text{ A}$$. Suy ra dòng điện qua ampe kế bằng $$I_0 - I_1 = 3\text{ A}$$.

### Ф55

**Đề bài.** *Hãy ước lượng độ cao $$H$$ mà một mũi tên bắn thẳng đứng lên trên từ chiếc cung đồ chơi có thể đạt tới. Khối lượng mũi tên $$m = 20\text{ g}$$, chiều dài dây cung $$AB = 1\text{ m}$$. Dây cung được kéo lùi lại một đoạn $$h_0 = 5\text{ cm}$$. Coi lực căng dây cung không đổi và bằng $$250\text{ N}$$.*

Năng lượng mà mũi tên nhận được khi bắn bằng công của lực do dây cung tác dụng lên mũi tên. Lực này rõ ràng bằng hợp lực $$F$$ của hai lực căng dây cung $$T$$ (hình 11). Nếu gọi $$\alpha$$ là góc tạo bởi dây cung tại các điểm $$A$$ và $$B$$ với đường thẳng $$AB$$, thì dễ dàng tìm được $$F = 2T\sin\alpha$$. Như vậy lực tác dụng lên mũi tên phụ thuộc vào độ kéo căng của dây cung. Vì đoạn kéo lùi rất nhỏ so với chiều dài dây cung nên góc $$\alpha$$ nhỏ, tức là $$\sin\alpha \approx \operatorname{tg}\alpha \approx \alpha$$. Do đó $$F = 2T\alpha$$.

Vì $$\operatorname{tg}\alpha = \frac{h}{AB / 2}$$ ($$h$$ là độ võng của dây cung), nên:

$$F = 4T \frac{h}{AB}.$$

![Hình 11: Lực căng dây cung T và hợp lực F tác dụng lên mũi tên](/public/kvant/1971-06/figures/scan-0043.jpg)

![Hình 12: Đồ thị sự phụ thuộc của lực F vào độ võng h của dây cung](/public/kvant/1971-06/figures/scan-0043.jpg)

Như vậy lực tác dụng lên mũi tên tỷ lệ thuận với $$h$$ (hình 12). Không khó để tìm công của lực này. Nó bằng diện tích phần hình giới hạn bởi đồ thị lực theo độ võng và trục hoành *(có thể tính khác: lực cực đại bằng $$4T\frac{h_0}{AB}$$, lực cực tiểu bằng $$0$$ khi chưa kéo dây cung; nhân lực trung bình $$F_{\text{tb}} = 2T\frac{h_0}{AB}$$ với quãng đường $$h_0$$ ta được $$A = 2T\frac{h_0^2}{AB}$$)*.

$$A = 2T \frac{h_0^2}{AB}.$$

Năng lượng này bằng thế năng của mũi tên tại điểm cao nhất:

$$mgH = 2T \frac{h_0^2}{AB}.$$

Từ đó:

$$H = \frac{2T h_0^2}{AB \cdot mg} \approx 5\text{ m}.$$

### Ф56

**Đề bài.** *Tại sao lá cờ lại "phần phật" trong gió?*

![Hình 13: Dòng không khí bao quanh một lá cờ hơi bị uốn cong và xoáy khí phía sau chỗ nhô lên](/public/kvant/1971-06/figures/scan-0044.jpg)

Bài toán này rất dễ giải đối với những ai đã đọc bài viết của A. Einstein *Lý thuyết sơ cấp về sự bay và sóng trên mặt nước* trong *Kvant* số 5 năm 1970. Hành vi của lá cờ được giải thích hoàn toàn giống như sự hình thành sóng trên mặt nước.

Giả sử ở một vị trí nào đó, lá cờ hơi bị uốn cong (hình 13). Khi đó ở phía trên, khi dòng khí lướt qua chỗ lồi, vận tốc gió lớn hơn; còn ở phía dưới, trong vùng lõm của lá cờ, vận tốc gió nhỏ hơn vận tốc gió ở xa lá cờ. Từ định luật Bernoulli suy ra rằng áp suất không khí tại điểm $$A$$ lớn hơn áp suất tại điểm $$B$$. Do đó chỗ lồi mới hình thành sẽ ngày càng lớn thêm. Hơn nữa, vì sự tạo thành xoáy khí ở phía sau chỗ lồi khiến áp suất sau nó nhỏ hơn áp suất trước nó, chỗ lồi này sẽ di chuyển dần về phía cuối lá cờ. Như vậy, độ cong hình thành ngẫu nhiên trên lá cờ sẽ tăng dần. Nếu xét thêm rằng nhờ tạo thành xoáy khí khi thổi qua ngay cả một lá cờ phẳng trong gió đều, áp suất ở hai mặt lá cờ vẫn có thể khác nhau và dễ dàng tạo ra những uốn cong nhỏ, ta sẽ hiểu rõ vì sao lá cờ lại "phần phật" trong gió.

### Ф57

**Đề bài.** *Hai quả cầu giống hệt nhau nối với nhau bằng một lò xo không khối lượng chuyển động trên mặt sàn ngang nhẵn với cùng một vận tốc vuông góc với bức tường thẳng đứng. Hãy mô tả diễn biến của va chạm giữa hệ với bức tường. Va chạm giữa quả cầu với tường là hoàn toàn đàn hồi, thời gian va chạm nhỏ không đáng kể so với chu kỳ dao động của quả cầu trên lò xo.*

Vì vận tốc ban đầu của hai quả cầu bằng nhau và không đổi nên lò xo không bị biến dạng. Thật vậy, nếu ngược lại thì lên mỗi quả cầu sẽ có lực từ lò xo tác dụng gây ra gia tốc, làm vận tốc của quả cầu thay đổi theo thời gian. Sau khi quả cầu thứ nhất va chạm với tường, vận tốc của nó đổi sang hướng ngược lại. Hai quả cầu bắt đầu chuyển động ngược chiều lại gần nhau với vận tốc có độ lớn bằng nhau (xem hình 14), lò xo bị nén lại. Động năng của các quả cầu chuyển thành thế năng biến dạng của lò xo. Sau đó lò xo bắt đầu dãn ra, truyền cho hai quả cầu các vận tốc có cùng độ lớn và ngược hướng nhau. Trong quá trình đó, cũng giống như khi lò xo bị nén, khối tâm của hệ đứng yên đối với bức tường vì không có lực ngang nào tác dụng lên hệ. Từ định luật bảo toàn năng lượng suy ra rằng tại thời điểm quả cầu bên phải đập vào tường, độ lớn vận tốc của các quả cầu bằng vận tốc ban đầu của hệ. Sau khi va chạm với tường, vận tốc của quả cầu đó lại đổi hướng ngược lại và cả hai quả cầu cùng chuyển động ra xa tường với vận tốc bằng nhau. Vì tại thời điểm quả cầu đập vào tường lò xo không bị biến dạng, nên nó cũng không bị biến dạng trong chuyển động tiếp theo của hệ.

![Hình 14: Các giai đoạn va chạm của hai quả cầu nối bằng lò xo với bức tường thẳng đứng](/public/kvant/1971-06/figures/scan-0044.jpg)

### Ф58

**Đề bài.** *Một vòng dây có đường kính $$d$$ và điện trở $$R$$ rơi từ độ cao lớn trong từ trường. Mặt phẳng của vòng dây luôn nằm ngang. Tìm vận tốc ổn định của vòng dây khi rơi, biết cảm ứng từ thay đổi theo độ cao theo quy luật $$B = B_0(1 + \alpha H)$$.*

Lực tác dụng lên vòng dây trong từ trường tỷ lệ với dòng điện chạy trong vòng, dòng điện tỷ lệ với suất điện động cảm ứng sinh ra khi vòng chuyển động, còn suất điện động cảm ứng lại tỷ lệ với tốc độ biến thiên từ thông qua mặt phẳng vòng dây, nghĩa là tỷ lệ với vận tốc vòng dây. Do đó, ở một vận tốc nào đó, lực từ trường tác dụng lên vòng sẽ cân bằng với trọng lực. Vận tốc đó chính là vận tốc chuyển động ổn định của vòng.

Vì khi vòng chuyển động đều thì động năng không đổi, độ giảm thế năng phải bằng nhiệt lượng tỏa ra trong vòng dây.

Giả sử vận tốc của vòng dây là $$v$$. Suất điện động cảm ứng xuất hiện trong vòng có độ lớn bằng:

$$E = k \frac{\Delta \Phi}{\Delta t},$$

trong đó $$\Phi$$ là từ thông xuyên qua vòng và $$k$$ là hệ số tỷ lệ.

$$\Phi = \frac{\pi d^2}{4} B = \frac{\pi d^2}{4} B_0 (1 + \alpha H),$$

$$\frac{\Delta \Phi}{\Delta t} = \frac{\pi d^2}{4} B_0 \alpha \frac{\Delta H}{\Delta t}.$$

Nhưng $$\frac{\Delta H}{\Delta t} = v$$, do đó:

$$E = k \frac{\pi d^2}{4} B_0 \alpha v$$

và dòng điện chạy trong vòng là:

$$I = \frac{E}{R} = \frac{k \pi d^2 B_0 \alpha v}{4R}.$$

Bây giờ ta viết định luật bảo toàn năng lượng. Gọi khối lượng vòng dây là $$m$$. Trong thời gian $$t$$, nhiệt lượng tỏa ra trên vòng là $$I^2 R t$$. Nếu trong thời gian đó vòng hạ xuống độ cao $$h$$, thì:

$$mgh = I^2 R t.$$

Vì $$\frac{h}{t} = v$$, nên:

$$mgv = I^2 R,$$

$$mgv = \frac{k^2 \pi^2 d^4 B_0^2 \alpha^2 v^2}{16 R}.$$

Từ đó:

$$v = \frac{16 R m g}{k^2 \pi^2 d^4 B_0^2 \alpha^2}.$$

*I. Sh. Slobodetsky*

## Phương trình lôgarit {#bai-12}

*V. V. Goldberg · Chuyên mục Thực hành cho thí sinh · Tạp chí Kvant 1971, Số 6 · tr. 46–51*

Người ta gọi các phương trình chứa ẩn số dưới dấu lôgarit là phương trình lôgarit.

Việc giải phương trình lôgarit đơn giản nhất

$$\log_a x = b \qquad (1)$$

dựa trên tính chất sau của lôgarit: *nếu lôgarit của hai số (dương) theo cùng một cơ số $$a$$ ($$a > 0, a \ne 1$$) bằng nhau thì chính hai số đó cũng bằng nhau.*

Viết phương trình $$(1)$$ dưới dạng $$\log_a x = \log_a a^b$$ và vận dụng tính chất trên, ta nhận được đáp số: $$x = a^b$$.

Thủ thuật này cũng áp dụng được để giải các phương trình lôgarit phức tạp hơn có dạng

$$\log_a f(x) = b. \qquad (2)$$

Đối với phương trình $$(2)$$ ta thu được $$f(x) = a^b$$.

**Ví dụ 1.** *Giải phương trình*

$$\log_5 [2 + \log_3(3 + x)] = 0.$$

*Lời giải.* Trước hết ta được

$$2 + \log_3(3 + x) = 5^0, \quad 2 + \log_3(3 + x) = 1, \quad \log_3(3 + x) = -1.$$

Tiếp theo ta tìm được:

$$3 + x = 3^{-1}, \quad x = \frac{1}{3} - 3, \quad x = -\frac{8}{3}.$$

Một số phương trình lôgarit dễ dàng đưa được về dạng đơn giản nhất. Chẳng hạn, các phương trình có dạng

$$f(\log_a x) = 0 \qquad (3)$$

nhờ phép đặt $$\log_a x = y$$ sẽ được đưa về phương trình $$f(y) = 0$$. Nếu $$y_1, \dots, y_k$$ là các nghiệm của phương trình cuối thì ta thu được tập hợp các phương trình lôgarit đơn giản nhất:

$$\log_a x = y_1, \dots, \log_a x = y_k.$$

**Ví dụ 2.** *Giải phương trình* $$\lg^3 x - \lg^2 x - 6\lg x = 0$$.

*Lời giải.* Đặt $$\lg x = y$$. Khi đó ta thu được phương trình bậc ba theo $$y$$:

$$y^3 - y^2 - 6y = 0.$$

Giải phương trình này: $$y(y^2 - y - 6) = 0$$, $$y_1 = 0, y_2 = 3, y_3 = -2$$. Xét ba trường hợp có thể xảy ra:

a) $$\lg x = 0, x_1 = 1$$; b) $$\lg x = 3, x_2 = 1000$$; c) $$\lg x = -2, x_3 = 0{,}01$$.

Các phương trình mũ–lôgarit cũng quy được về dạng $$(3)$$ nếu ta lấy lôgarit hai vế trước.

**Ví dụ 3.** *Giải phương trình* $$x^{2 + \log_3 x} = 3^8$$.

*Lời giải.* Vì cả hai vế của phương trình đều dương (ĐKXĐ: $$x > 0$$), ta lấy lôgarit cơ số $$3$$ của hai vế: $$\log_3 x^{2 + \log_3 x} = \log_3 3^8$$, suy ra $$(2 + \log_3 x)\log_3 x = 8$$. Đặt $$\log_3 x = y$$, ta đi đến phương trình bậc hai $$y^2 + 2y - 8 = 0$$ với hai nghiệm $$y_1 = -4, y_2 = 2$$. Xét hai trường hợp:

a) $$\log_3 x = -4, x_1 = 1/81$$; b) $$\log_3 x = 2, x_2 = 9$$.

**Ví dụ 4.** *Giải phương trình* $$9 x^{\lg x} + 91 x^{-\lg x} = 60$$.

*Lời giải.* Đặt $$x^{\lg x} = y$$; khi đó $$x^{-\lg x} = \frac{1}{y}$$, và phương trình của ta quy về phương trình bậc hai theo $$y$$: $$9y^2 - 60y + 91 = 0$$. Nghiệm của phương trình này là $$y_1 = \frac{13}{3}, y_2 = \frac{7}{3}$$. Xét cả hai trường hợp:

a) $$x^{\lg x} = \frac{13}{3}$$; lấy lôgarit thập phân ta được $$\lg x^{\lg x} = \lg \frac{13}{3}$$, $$\lg^2 x = \lg \frac{13}{3}$$, suy ra $$\lg x = \pm \sqrt{\lg \frac{13}{3}}$$, $$x_1 = 10^{\sqrt{\lg \frac{13}{3}}}$$, $$x_2 = 10^{-\sqrt{\lg \frac{13}{3}}}$$;

b) $$x^{\lg x} = \frac{7}{3}$$; tương tự trường hợp đầu, ta tìm được $$x_3 = 10^{\sqrt{\lg \frac{7}{3}}}$$, $$x_4 = 10^{-\sqrt{\lg \frac{7}{3}}}$$.

Khi giải các phương trình lôgarit, người ta thường phải giải phương trình dạng

$$\log_a f(x) = \log_a g(x). \qquad (4)$$

Ở đây, bằng phép bỏ lôgarit (lũy thừa hóa) ta chuyển sang phương trình

$$f(x) = g(x). \qquad (5)$$

Nhưng cần nhớ rằng *khi chuyển như vậy ta đã mở rộng tập xác định (ĐKXĐ) của phương trình, do đó có thể xuất hiện nghiệm ngoại lai.* Vì thế phải kiểm tra xem mỗi nghiệm của phương trình $$(5)$$ có thuộc ĐKXĐ của phương trình $$(4)$$ hay không.

**Ví dụ 5.** *Giải phương trình* $$\log_2(2x^2 - 2) = \log_2(5x - 4)$$.

*Lời giải.* Tìm ĐKXĐ:

$$\begin{cases} 2x^2 - 2 > 0, \\ 5x - 4 > 0, \end{cases} \quad \text{tức là} \quad \begin{cases} x < -1,\; x > 1, \\ x > \frac{4}{5}. \end{cases}$$

Suy ra ĐKXĐ là $$x > 1$$. Bỏ lôgarit hai vế ta được $$2x^2 - 2 = 5x - 4$$, hay $$2x^2 - 5x + 2 = 0$$, tìm được $$x_1 = 2, x_2 = 1/2$$.

Vì $$x_2 = 1/2$$ không thuộc ĐKXĐ, phương trình chỉ có một nghiệm duy nhất: $$x = 2$$.

Ta đã quen thuộc với các tính chất sau của lôgarit các số:

$$\log_a(AB) = \log_a A + \log_a B \qquad (A > 0, B > 0, a > 0, a \ne 1), \qquad (6)$$

$$\log_a \frac{A}{B} = \log_a A - \log_a B \qquad (A > 0, B > 0, a > 0, a \ne 1), \qquad (7)$$

$$\log_a A^p = p \log_a A \qquad (A > 0, p \text{ là số thực bất kỳ}), \qquad (8)$$

$$\log_{a^q} A^p = \frac{p}{q} \log_a A \qquad (A > 0, q \ne 0). \qquad (9)$$

Cần áp dụng các tính chất này của lôgarit như thế nào khi giải các phương trình lôgarit mà các biểu thức $$A$$ và $$B$$ chứa ẩn số?

Để trả lời câu hỏi này, ta nhận thấy rằng ĐKXĐ của vế trái và vế phải trong các công thức trên khác nhau: chẳng hạn, vế phải của công thức $$(6)$$ chỉ có nghĩa khi $$A > 0$$ và $$B > 0$$, còn vế trái của công thức này xác định cả khi $$A > 0, B > 0$$ lẫn khi $$A < 0, B < 0$$.

Tương tự, đối với các công thức còn lại, *ĐKXĐ của vế trái có thể rộng hơn ĐKXĐ của vế phải* (đồng thời trong công thức $$(9)$$ cần xét các giá trị hợp lệ của đại lượng $$a$$ nằm ở cơ số). Điều đó có nghĩa là nếu ta áp dụng các công thức $$(6)-(9)$$ theo chiều "từ phải sang trái" thì kết quả sẽ thu được một phương trình hệ quả của phương trình ban đầu (ĐKXĐ của nó có thể rộng hơn). Khi đó ta đảm bảo không làm mất nghiệm. *Nhưng trong trường hợp này ta có thể sinh ra nghiệm ngoại lai.* Do đó tất cả các nghiệm tìm được đều phải kiểm tra lại (nếu nghiệm ngoại lai chỉ có thể xuất hiện do dùng các công thức $$(6)-(9)$$ thì chỉ cần kiểm tra xem các nghiệm thu được có thuộc ĐKXĐ của phương trình ban đầu hay không).

**Ví dụ 6.** *Giải phương trình*

$$\log_{\frac{1}{6}}(x - 1) + \log_{\frac{1}{6}}(5x + 3) = -2. \qquad (10)$$

*Lời giải.* Tìm ĐKXĐ:

$$\begin{cases} x - 1 > 0, \\ 5x + 3 > 0, \end{cases} \quad \begin{cases} x > 1, \\ x > -\frac{3}{5}. \end{cases}$$

Suy ra ĐKXĐ là $$x > 1$$. Áp dụng công thức $$(6)$$ cho vế trái của phương trình, ta được

$$\log_{\frac{1}{6}}[(x - 1)(5x + 3)] = -2, \qquad (11)$$

suy ra $$(x - 1)(5x + 3) = 36$$, hay $$5x^2 - 2x - 39 = 0$$. Các nghiệm của phương trình bậc hai này là: $$x_1 = 3, x_2 = -13/5$$.

Vì nghiệm ngoại lai chỉ có thể xuất hiện do dùng công thức $$(6)$$, ta chỉ cần kiểm tra xem các nghiệm tìm được có thuộc ĐKXĐ của phương trình $$(10)$$ hay không. Làm vậy ta thấy phương trình có nghiệm duy nhất $$x = 3$$. Lưu ý rằng giá trị $$x = -13/5$$ tuy không là nghiệm của phương trình $$(10)$$ nhưng lại là nghiệm của phương trình $$(11)$$, vốn có ĐKXĐ rộng hơn: $$x > 1, x < -3/5$$.

Phải làm thế nào nếu khi giải phương trình lôgarit ta buộc phải sử dụng các công thức $$(6)-(9)$$ theo chiều "từ trái sang phải"? Bởi vì nếu dùng nguyên dạng như đã viết, ta sẽ đi đến một phương trình có ĐKXĐ có thể *hẹp hơn* ĐKXĐ của phương trình ban đầu! Khi đó ta có thể làm mất một phần nghiệm!

Để tránh điều đó, phải dùng các công thức tổng quát hơn:

$$\log_a(AB) = \log_a \lvert A \rvert + \log_a \lvert B \rvert \qquad (AB > 0, a > 0, a \ne 1), \qquad (6')$$

$$\log_a \frac{A}{B} = \log_a \lvert A \rvert - \log_a \lvert B \rvert \qquad (AB > 0, a > 0, a \ne 1), \qquad (7')$$

$$\log_a A^{2p} = 2p \log_a \lvert A \rvert \qquad (A \ne 0, p \text{ là số nguyên}), \qquad (8')$$

$$\log_{a^{2q}} A = \frac{1}{2q} \log_{\lvert a \rvert} A \qquad (A > 0, q \ne 0 \text{ là số nguyên}). \qquad (9')$$

Vế trái và vế phải của các công thức $$(6')$$ và $$(7')$$ cũng như các công thức $$(6)$$ và $$(7)$$ có các điều kiện khác nhau đối với $$A$$ và $$B$$: vế trái có nghĩa khi $$A$$ và $$B$$ cùng dấu, còn vế phải có nghĩa với mọi $$A$$ và $$B$$ khác không.

Vì vậy *việc sử dụng các công thức $$(6')$$ và $$(7')$$ theo chiều "từ trái sang phải" sẽ dẫn tới một phương trình có ĐKXĐ có thể rộng hơn.* Nhưng điều này ít đáng ngại hơn việc thu hẹp ĐKXĐ, vì khi ấy ta không thể làm mất nghiệm mà chỉ có thể nhận thêm nghiệm ngoại lai. Như đã lưu ý, trong trường hợp này việc kiểm tra lại các nghiệm thu được trở thành bắt buộc (đôi khi chỉ cần kiểm tra xem chúng có thuộc ĐKXĐ của phương trình ban đầu hay không).

**Ví dụ 7.** *Giải phương trình*

$$\lg(x + 1)^2 + \lg(x + 9)^2 = 2\lg 9. \qquad (12)$$

Để ngăn ngừa những sai lầm thường gặp, trước hết ta hãy trình bày một *lời giải sai*.

Dùng công thức $$(8)$$, người ta tìm được $$2\lg(x + 1) + 2\lg(x + 9) = 2\lg 9$$, hay

$$\lg(x + 1) + \lg(x + 9) = \lg 9. \qquad (13)$$

Áp dụng tiếp công thức $$(6)$$, ta được

$$\lg[(x + 1)(x + 9)] = \lg 9, \qquad (14)$$

suy ra $$(x + 1)(x + 9) = 9$$, hay $$x^2 + 10x = 0$$, và tiếp theo $$x_1 = 0, x_2 = -10$$. Thử lại thấy cả hai nghiệm đều thỏa mãn phương trình $$(12)$$.

Bây giờ ta đưa ra *lời giải đúng* của phương trình $$(12)$$.

*Lời giải.* Tìm ĐKXĐ của phương trình $$(12)$$: $$x \ne -9, x \ne -1$$. Sử dụng công thức $$(8')$$ *(nguyên văn in nhầm là công thức $$(7')$$ — ND)*, ta được $$2\lg \lvert x + 1 \rvert + 2\lg \lvert x + 9 \rvert = 2\lg 9$$, suy ra $$\lg \lvert (x + 1)(x + 9) \rvert = \lg 9$$ và tiếp theo $$\lvert x^2 + 10x + 9 \rvert = 9$$.

Đẳng thức cuối thỏa mãn trong một trong hai trường hợp sau:

a) $$x^2 + 10x + 9 = 9, \quad x^2 + 10x = 0, \quad x_1 = 0, \quad x_2 = -10$$;

b) $$x^2 + 10x + 9 = -9, \quad x^2 + 10x + 18 = 0, \quad x_3 = -5 + \sqrt{7}, \quad x_4 = -5 - \sqrt{7}$$.

Như vậy, phương trình $$(12)$$ có *bốn nghiệm*.

Sai lầm trong lời giải sai ở trên, như các bạn hiển nhiên đã đoán ra, nằm ở chỗ đã áp dụng công thức $$(8)$$ chứ không phải $$(8')$$. Điều đó dẫn tới phương trình $$(13)$$ có ĐKXĐ hẹp hơn: $$x > -1$$. Quả thật, ở bước tiếp theo điều này được bù đắp một phần: ĐKXĐ của phương trình $$(14)$$ rộng hơn ĐKXĐ của phương trình $$(13)$$ — nó bao gồm cả $$x > -1$$ lẫn $$x < -9$$. Điều này giúp không bị mất nghiệm $$x_2 = -10$$, nhưng các nghiệm $$x_{3,4} = -5 \pm \sqrt{7}$$ đã bị mất.

**Ví dụ 8.** *Giải phương trình*

$$\lg[(x - 2)(x + 3)] + \lg[(x + 3) / (x - 2)] = 1. \qquad (15)$$

*Lời giải.* Tìm ĐKXĐ: $$(x - 2)(x + 3) > 0$$, hay $$x < -3$$ và $$x > 2$$. Để giải ta dùng các công thức $$(6')$$ và $$(7')$$:

$$\lg \lvert x - 2 \rvert + \lg \lvert x + 3 \rvert + \lg \lvert x + 3 \rvert - \lg \lvert x - 2 \rvert = 1.$$

Thu gọn các số hạng đồng dạng, ta được $$\lg \lvert x + 3 \rvert = 1/2$$, suy ra:

$$\lvert x + 3 \rvert = \sqrt{10}, \quad x + 3 = \pm \sqrt{10}, \quad x_1 = -3 + \sqrt{10}, \quad x_2 = -3 - \sqrt{10}.$$

Kiểm tra lại thấy $$x = -3 - \sqrt{10}$$ là nghiệm duy nhất của phương trình $$(15)$$.

Nếu dùng các công thức $$(6)$$ và $$(7)$$, ta sẽ có:

$$\lg(x - 2) + \lg(x + 3) + \lg(x + 3) - \lg(x - 2) = 1,$$

$$\lg(x + 3) = \frac{1}{2}, \quad x + 3 = \sqrt{10}, \quad x = -3 + \sqrt{10}.$$

Trong cách giải đó, trước hết ta đã thu hẹp ĐKXĐ dẫn đến làm mất nghiệm $$x = -3 - \sqrt{10}$$, sau đó khi khử các số hạng đồng dạng lại mở rộng ĐKXĐ dẫn đến nghiệm ngoại lai $$x = -3 + \sqrt{10}$$.

*Một nguồn gốc khác làm xuất hiện nghiệm ngoại lai là việc áp dụng đồng nhất thức lôgarit cơ bản*

$$a^{\log_a b} = b \qquad (b > 0, a > 0, a \ne 1) \qquad (16)$$

*trong trường hợp $$a$$ và $$b$$ chứa ẩn số.*

**Ví dụ 9.** *Giải phương trình* $$x^{\log_x(x^2 + 1)} = 2$$.

*Lời giải.* Dùng đồng nhất thức $$(16)$$, ta thu được $$x^2 + 1 = 2$$, suy ra $$x_1 = -1, x_2 = 1$$. Nhưng các giá trị $$x = \pm 1$$ không thể làm cơ số của lôgarit, tức là không thuộc ĐKXĐ. Do đó phương trình vô nghiệm.

Nếu trong phương trình có các lôgarit với cơ số khác nhau, phải áp dụng công thức đổi cơ số lôgarit:

$$\log_b A = \frac{\log_a A}{\log_a b} \qquad (A > 0, a > 0, b > 0, a \ne 1, b \ne 1) \qquad (17)$$

và trường hợp riêng của nó

$$\log_b a = \frac{1}{\log_a b} \qquad (a > 0, b > 0, a \ne 1, b \ne 1). \qquad (18)$$

**Ví dụ 10.** *Giải phương trình*

$$\log_{3x} \frac{3}{x} + \log_3^2 x = 1.$$

*Lời giải.* Tìm ĐKXĐ: $$x > 0, x \ne \frac{1}{3}$$. Dùng công thức $$(17)$$, ta chuyển số hạng thứ nhất sang cơ số $$3$$; khi đó thu được

$$\frac{\log_3 \frac{3}{x}}{\log_3(3x)} + \log_3^2 x = 1, \quad \text{hay} \quad \frac{1 - \log_3 x}{1 + \log_3 x} + \log_3^2 x = 1.$$

Đặt $$\log_3 x = y$$, phương trình trở thành

$$\frac{1 - y}{1 + y} + y^2 = 1 \quad \text{hay} \quad y^3 + y^2 - 2y = 0,$$

tìm được $$y_1 = 0, y_2 = -2, y_3 = 1$$. Xét ba khả năng:

a) $$\log_3 x = 0, x_1 = 1$$; b) $$\log_3 x = -2, x_2 = \frac{1}{9}$$; c) $$\log_3 x = 1, x_3 = 3$$.

**Ví dụ 11.** *Giải phương trình*

$$20\log_{ax} \sqrt{x} + 7\log_{a^2 x} x^3 = 3\log_{\frac{x}{\sqrt{a}}} x^2 \qquad (a > 0, a \ne 1).$$

*Lời giải.* Tìm ĐKXĐ: $$x > 0, x \ne \frac{1}{a}, x \ne \frac{1}{a^2}, x \ne \sqrt{a}$$. Vì $$x > 0$$, ta có thể áp dụng công thức $$(8)$$, cho ta

$$10\log_{ax} x + 21\log_{a^2 x} x = 6\log_{\frac{x}{\sqrt{a}}} x.$$

Bây giờ thuận tiện nhất là dùng công thức $$(18)$$ chuyển tất cả về cùng cơ số $$x$$. Nhưng khi $$x$$ đứng ở cơ số của lôgarit, ĐKXĐ của phương trình sẽ bị thu hẹp lại vì sau đó $$x$$ không thể bằng $$1$$. Vì vậy, *trước khi chuyển sang cơ số $$x$$, ta kiểm tra xem $$x = 1$$ có phải là nghiệm của phương trình không.* Dễ thấy $$x_1 = 1$$ là một nghiệm. Bây giờ chuyển sang cơ số $$x$$:

$$\frac{10}{\log_x(ax)} + \frac{21}{\log_x(a^2 x)} = \frac{6}{\log_x \frac{x}{\sqrt{a}}}.$$

Đặt $$\log_x a = y$$. Ta được

$$\frac{10}{1 + y} + \frac{21}{1 + 2y} = \frac{6}{1 - \frac{1}{2}y}.$$

Sau các biến đổi đơn giản, ta đi tới phương trình bậc hai $$13y^2 - 3y - 10 = 0$$, có nghiệm $$y_1 = 1, y_2 = -\frac{10}{13}$$. Trong trường hợp đầu ta được $$\log_x a = 1, x_2 = a$$; trong trường hợp thứ hai $$\log_x a = -\frac{10}{13}, x^{-\frac{10}{13}} = a, x_3 = a^{-\frac{13}{10}}$$.

*Đáp số:* $$x_1 = 1, x_2 = a, x_3 = a^{-\frac{13}{10}}$$.

Khi giải các phương trình lôgarit, đôi khi tiện lợi nếu dùng công thức sau:

$$A^{\log_a B} = B^{\log_a A} \qquad (A > 0, B > 0, a > 0, a \ne 1). \qquad (19)$$

Chứng minh công thức $$(19)$$ rất đơn giản: vì cả hai vế của công thức đều dương, ta lấy lôgarit cơ số $$a$$ của $$A^{\log_a B}$$ và $$B^{\log_a A}$$. Không khó thấy hai lôgarit đó đều bằng cùng một biểu thức $$\log_a A \log_a B$$; từ sự bằng nhau của các lôgarit ta suy ra tính đúng đắn của công thức $$(19)$$.

**Ví dụ 12.** *Giải phương trình* $$3^{\log_a x} + 3x^{\log_a 3} = 2$$ ($$a > 0, a \ne 1$$).

*Lời giải.* ĐKXĐ: $$x > 0$$. Theo $$(19)$$, $$x^{\log_a 3} = 3^{\log_a x}$$. Do đó phương trình có thể viết dưới dạng $$3^{\log_a x} + 3 \cdot 3^{\log_a x} = 2$$, suy ra $$4 \cdot 3^{\log_a x} = 2$$, tức là $$3^{\log_a x} = \frac{1}{2}$$. Tiếp theo ta có:

$$\log_a x = -\log_3 2, \quad x = a^{-\log_3 2}.$$

### Bài tập

Giải các phương trình sau:

1. $$\log_3(3^x - 1)\log_3(3^{x+1} - 3) = 6.$$
2. $$x^{\log_x(x + 3)^2} = 16.$$
3. $$x^{\log_3^3 x - \log_3 x} = 3^{3\log_{2\sqrt{2}} 4 + 8}.$$
4. $$15^{\log_{5^3} x^{\log_5(9x)} + 1} = 1.$$
5. $$\lg(3x - 11) + \lg(x - 27) = 3.$$
6. $$\frac{1}{\log_6(3 + x)} + \frac{2\log_{0{,}25}(4 - x)}{\log_2(3 + x)} = 1.$$
7. $$\lg\sqrt{1 + x} + 3\lg\sqrt{1 - x} = \lg\sqrt{1 - x^2} + 2.$$
8. $$\log_{\frac{x}{2}} x^2 - 14\log_{16x} x^3 + 40\log_{4x} \sqrt{x} = 0.$$
9. $$\log_x 10 + 2\log_{10x} 10 + 3\log_{100x} 10 = 0.$$
10. $$3x^{\log_5 2} + 2^{\log_5 x} = 64.$$
11. $$\lg x^2 + \lg(x + 10)^2 = 2\lg 11.$$
12. $$\lg[x(x + 9)] + \lg\frac{x + 9}{x} = 0.$$

## Các bài toán hình học {#bai-13}

*Yu. V. Sidorov · Tạp chí Kvant 1971, Số 6 · tr. 52–55*

Trong các kỳ thi tuyển sinh vào các trường đại học, các bài toán hình học chiếm một vị trí đáng kể. Đề bài của đa số bài toán được phát biểu khá đơn giản: trong một hình hình học nào đó người ta cho trước một vài yếu tố hoặc các mối liên hệ giữa các yếu tố và yêu cầu tìm một yếu tố chưa biết hoặc một mối liên hệ chưa biết giữa các yếu tố.

Những đề bài "tiêu chuẩn" như thế rất dễ hiểu đối với mọi thí sinh. Tuy nhiên, bản thân các bài toán hình học và thủ thuật giải chúng lại đa dạng đến mức không thể nghĩ ra một cách phân loại tiện lợi nào để từ đó nhận ra công thức giải cho từng bài toán cụ thể. Chính vì vậy mà trong sách giáo khoa và tài liệu hướng dẫn hầu như không có phần mô tả các phương pháp giải toán. Muốn học cách giải các bài toán hình học, cần nắm vững và hiểu sâu các định lý cơ bản của hình học và quan trọng nhất là phải rèn luyện thường xuyên, giải đều đặn nhiều dạng bài toán khác nhau.

Trong những năm gần đây, phần lớn học sinh giải các bài toán hình học chỉ bằng "phương pháp đại số" như sau: các yếu tố chưa biết của hình được ký hiệu là $$x, y, z, \dots$$, rồi viết ra một vài hệ thức giữa các yếu tố đã biết và chưa biết. Sau đó giải hệ phương trình đại số và lượng giác thu được để tìm ra các yếu tố hoặc mối liên hệ mà đề bài yêu cầu.

Cách tiếp cận hình thức như vậy đối với các bài toán hình học thường là một trong những cách đơn giản nhất và cho phép nhanh chóng tìm ra đáp số. Tự nhiên nảy sinh mong muốn giải mọi bài toán bằng cách này. Tuy nhiên, những thí sinh quen việc máy móc "chuyển đổi" bất kỳ bài toán hình học nào thành bài toán đại số sẽ gặp phải những khó khăn không thể vượt qua trong kỳ thi tuyển sinh nếu cách giải của họ không dẫn tới kết quả mong muốn.

Gần như mỗi bài toán đều có thể được giải bằng nhiều cách khác nhau. Những bài làm tìm ra con đường giải ngắn gọn và thanh lịch nhất luôn được đánh giá cao. Chỉ có việc rèn luyện nhiều và bền bỉ mới giúp học được cách tìm ra lời giải hợp lý nhất. Việc chọn ẩn số khéo léo, hình vẽ thuận tiện, các đường phụ hình học hợp lý và cách trình bày gọn gàng giúp hiểu đúng bài toán và tìm được cách giải đơn giản nhất. Ta hãy xét một vài ví dụ cụ thể.

Trong kỳ thi viết môn toán ở Viện Vật lý–Kỹ thuật Moskva (MFTI) đã từng đề xuất bài toán sau:

**1.** *Các đường phân giác $$AM$$ và $$BN$$ của tam giác $$ABC$$ cắt nhau tại điểm $$O$$. Biết rằng $$AO = \sqrt{3}\,MO$$, $$NO = (\sqrt{3} - 1)BO$$. Tìm các góc của tam giác $$ABC$$.*

Nhiều thí sinh đã cố gắng giải bài toán này theo cách sau.

Đặt $$AB = a, \angle BAC = x, \angle ABC = y$$ (hình 1). Tìm độ dài đoạn thẳng $$AN$$ từ tam giác $$ABN$$ (theo tính chất đường phân giác trong của tam giác và định lý sin):

$$AN = AB \frac{NO}{BO} = a(\sqrt{3} - 1) = \frac{a\sin\frac{y}{2}}{\sin\left(x + \frac{y}{2}\right)}.$$

Tương tự, từ tam giác $$ABM$$ ta tìm được:

$$BM = \frac{a}{\sqrt{3}} = \frac{a\sin\frac{x}{2}}{\sin\left(\frac{x}{2} + y\right)}.$$

Như vậy, thu được hệ phương trình:

$$\begin{cases} \sin\left(\frac{x}{2} + y\right) = \sqrt{3}\sin\frac{x}{2}, \\ (\sqrt{3} - 1)\sin\left(x + \frac{y}{2}\right) = \sin\frac{y}{2}. \end{cases}$$

![Hình 1: Tam giác ABC với hai đường phân giác AM và BN cắt nhau tại O](/public/kvant/1971-06/figures/scan-0053.jpg)

Đa số thí sinh giải theo cách này đều không tìm nổi lời giải của hệ phương trình khá phức tạp đó. Nhưng điều đáng tiếc không phải là họ không giải được hệ, mà là họ không thử tìm một cách giải khác cho bài toán. Bài toán này giải đơn giản hơn theo cách sau (cũng bằng đại số).

Đặt $$AB = x, BC = y, AC = z$$. Từ các tam giác $$ABM$$ và $$ABN$$, theo tính chất đường phân giác của góc trong tam giác ta có:

$$\frac{BM}{AB} = \frac{MO}{AO} = \frac{1}{\sqrt{3}}, \qquad \frac{AN}{AB} = \frac{NO}{BO} = \sqrt{3} - 1.$$

Suy ra $$BM = \frac{x}{\sqrt{3}}, AN = x(\sqrt{3} - 1)$$. Từ tam giác $$ABC$$ ta có:

$$\frac{AN}{CN} = \frac{AB}{BC}, \qquad \frac{BM}{CM} = \frac{AB}{AC},$$

tức là:

$$\begin{cases} \dfrac{x(\sqrt{3} - 1)}{z - x(\sqrt{3} - 1)} = \dfrac{x}{y}, \\[8pt] \dfrac{x}{y\sqrt{3} - x} = \dfrac{x}{z}. \end{cases}$$

Từ hệ phương trình này ta tìm được: $$y = x\sqrt{3}, z = 2x$$. Từ đó suy ra $$x^2 + y^2 = z^2$$, và theo định lý đảo Pythagore, $$\angle ABC = \frac{\pi}{2}$$. Do đó:

$$\angle BAC = \arcsin\frac{y}{z} = \frac{\pi}{3}, \qquad \angle ACB = \frac{\pi}{6}.$$

Ta xét thêm một bài toán khác.

**2.** *Trên cạnh huyền $$BC$$ của tam giác vuông $$ABC$$ có điểm $$M$$, còn trên cạnh $$AC$$ có điểm $$N$$ sao cho $$MN \parallel AB$$. Biết rằng $$AB = AN = 1\text{ cm}$$, $$CM = \sqrt{3}\text{ cm}$$. Tìm độ dài đoạn thẳng $$MN$$.*

Rất tự nhiên khi thử giải bài toán này như sau. Gọi $$MN = x$$ (hình 2). Khi đó $$CN = \sqrt{3 - x^2}$$ và từ sự đồng dạng của các tam giác ta được phương trình

$$\frac{\sqrt{3 - x^2}}{1 + \sqrt{3 - x^2}} = x,$$

phương trình này dễ biến đổi về dạng

$$x^4 - 2x^3 - x^2 + 6x - 3 = 0.$$

Tìm nghiệm của phương trình này là khó, vì vậy cần thử tìm một cách giải khác. Chẳng hạn, bài toán 2 có thể giải theo cách sau.

![Hình 2: Tam giác vuông ABC với AB = AN = 1, MN = x, CN = y, CM = √3](/public/kvant/1971-06/figures/scan-0054.jpg)

Đặt $$MN = x, CN = y$$. Khi đó dễ dàng thu được hệ phương trình sau:

$$\begin{cases} x^2 + y^2 = 3, \\ \dfrac{y + 1}{y} = \dfrac{1}{x}. \end{cases}$$

Từ phương trình thứ hai của hệ ta được:

$$y - x = xy, \qquad x^2 + y^2 - 2xy = x^2 y^2.$$

Trừ phương trình thứ nhất khỏi phương trình này ta được:

$$(xy)^2 + 2xy - 3 = 0, \qquad xy = -1 \pm 2.$$

Vì $$x > 0, y > 0$$, ta thu được hệ

$$\begin{cases} xy = 1, \\ y - x = 1, \end{cases}$$

từ đó tìm được đáp số:

$$x = \frac{1}{2}(\sqrt{5} - 1)\text{ (cm)}.$$

Qua các ví dụ vừa xét, ta thấy việc chọn ẩn số khéo léo giúp đơn giản hóa lời giải đại số của bài toán hình học như thế nào. Bây giờ ta đưa ra những ví dụ mà để giải chúng, việc vẽ thêm các đường phụ hình học tỏ ra rất hữu ích.

**3.** *Trong hình thang $$ABCD$$, cạnh bên $$AB$$ vuông góc với hai đáy, hai đường chéo vuông góc với nhau và $$\frac{AD}{BC} = k$$. Tìm tỷ số $$\frac{BD}{AC}$$.*

*Lời giải.* Qua điểm $$B$$ vẽ đường thẳng song song với đường chéo $$AC$$, cắt đường thẳng $$AD$$ tại điểm $$M$$ (hình 3). Khi đó, theo định lý về tính chất đường cao hạ từ đỉnh góc vuông của tam giác vuông $$BMD$$, ta có:

$$BD = \sqrt{DM \cdot AD}, \qquad BM = \sqrt{DM \cdot AM}.$$

Lưu ý rằng $$AC = BM, AM = BC$$, ta tìm được:

$$\frac{BD}{AC} = \frac{BD}{BM} = \frac{\sqrt{DM \cdot AD}}{\sqrt{DM \cdot AM}} = \sqrt{\frac{AD}{BC}} = \sqrt{k}.$$

![Hình 3: Hình thang vuông ABCD có hai đường chéo vuông góc và đường phụ BM song song AC](/public/kvant/1971-06/figures/scan-0054.jpg)

**4.** *Trên các cạnh $$AC$$ và $$BC$$ của tam giác $$ABC$$ lần lượt đặt các điểm $$N$$ và $$M$$ sao cho $$\frac{AN}{CN} = n, \frac{BM}{CM} = m$$. Các đường thẳng $$AM$$ và $$BN$$ cắt nhau tại $$O$$. Tìm các tỷ số $$\frac{AO}{MO}$$ và $$\frac{BO}{NO}$$.*

*Lời giải.* Kẻ $$MK \parallel BN$$ (hình 4). Từ sự đồng dạng của các tam giác $$BCN$$ và $$CKM$$ ta tìm được $$CK$$:

$$CK = CN \frac{CM}{BC} = CN \frac{CM}{CM + BM} = CN \frac{1}{1 + m}.$$

Do đó:

$$KN = CN - CK = CN\left(1 - \frac{1}{1 + m}\right) = CN \frac{m}{1 + m}.$$

![Hình 4: Tam giác ABC với các đoạn AM, BN cắt nhau tại O và đường phụ MK song song BN](/public/kvant/1971-06/figures/scan-0055.jpg)

Từ sự đồng dạng của các tam giác $$AON$$ và $$AMK$$ ta tìm được các tỷ số cần tìm:

$$\frac{AO}{MO} = \frac{AN}{KN} = \frac{AN}{CN} \cdot \frac{1 + m}{m} = \frac{n}{m}(1 + m),$$

và tương tự:

$$\frac{BO}{NO} = \frac{m}{n}(1 + n).$$

### Bài tập

1. Cạnh của tứ diện đều $$ABCD$$ bằng $$a$$. Tìm bán kính mặt cầu đi qua các đỉnh $$A, B$$, tâm của mặt $$ACD$$ và trung điểm của cạnh $$BC$$.
2. Trên đáy $$AC$$ của tam giác cân $$ABC$$ lấy điểm $$D$$ sao cho $$AD = a, CD = b$$. Các đường tròn nội tiếp tam giác $$ABD$$ và $$BCD$$ tiếp xúc với đường thẳng $$BD$$ lần lượt tại $$M$$ và $$N$$. Tìm độ dài $$MN$$.
3. Tam giác $$ABC$$ nội tiếp một đường tròn. Khoảng cách từ các điểm $$A$$ và $$C$$ đến tiếp tuyến của đường tròn tại điểm $$B$$ lần lượt bằng $$a$$ và $$c$$. Tìm đường cao của tam giác $$ABC$$ kẻ từ đỉnh $$B$$.
4. Trong một tam giác nhọn, hai đường cao lần lượt bằng $$3\text{ cm}$$ và $$2\sqrt{2}\text{ cm}$$, còn giao điểm của chúng chia đường cao thứ ba theo tỷ số $$5 : 1$$ tính từ đỉnh của tam giác. Tìm diện tích tam giác đó.
5. Đáy của một lăng trụ đứng tam giác là tam giác vuông có hai cạnh góc vuông bằng $$a$$ và $$b$$. Một mặt phẳng cắt tất cả các cạnh bên của lăng trụ sao cho thiết diện là một tam giác đều. Xác định cạnh của tam giác đều đó.
6. Trong hình chóp tứ giác đều $$SABCD$$, chiều cao bằng đường chéo của đáy $$ABCD$$. Qua đỉnh $$A$$ kẻ mặt phẳng song song với đường thẳng $$BD$$ và tiếp xúc với hình cầu nội tiếp hình chóp. Tìm tỷ số diện tích thiết diện và diện tích đáy hình chóp.

## Cầu vồng bị thiêu rụi {#bai-14}

*Tạp chí Kvant 1971, Số 6 · tr. 55*

Ai cũng từng nhìn thấy cầu vồng và hầu như ai cũng có thể giải thích ít nhiều chi tiết về nguồn gốc của nó. Điều đó chẳng làm ai ngạc nhiên. Nhưng ít người biết rằng lời giải thích đầu tiên về cầu vồng có thể tìm thấy trong các ghi chép của Leonardo da Vinci (1452—1519). Rõ ràng các vị cha đạo của Tòa án Dị giáo cũng không biết điều đó, khi hơn 100 năm sau, vào năm 1624, họ đã truy bức Giám mục Antonio Dominis vì một cuốn sách trong đó ông giải thích nguồn gốc của cầu vồng. Vị giám mục chỉ thoát khỏi bị thiêu trên giàn hỏa của Tòa án Dị giáo vì đã qua đời trong tù, nhưng cuốn sách cùng thi hài của tác giả vẫn phải chịu lễ *auto-da-fé* nổi tiếng.

## Kỳ thi viết môn toán tại Khoa Hóa học Đại học Tổng hợp Moskva (MGU) năm 1970 {#bai-15}

*N. N. Kolesnikov, V. M. Tikhomirov · Tạp chí Kvant 1971, Số 6 · tr. 56–59*

Năm 1970, tại Khoa Hóa học Đại học Tổng hợp Moskva (MGU), môn toán chỉ thi viết.

Mỗi đề thi viết gồm năm bài toán, bao quát tất cả các phần cơ bản của chương trình toán phổ thông — đại số, hình học và lượng giác.

Phân tích bốn bài toán của một đề thi, ta sẽ thấy rằng để giải chúng không cần bất kỳ kiến thức nào vượt ra ngoài chương trình toán dành cho thí sinh thi vào đại học.

Nhân dịp này chúng tôi muốn nhấn mạnh một lần nữa rằng thí sinh thường yếu kỹ năng suy luận logic mạch lạc và rõ ràng dành quá ít sự chú ý cho các bài toán và định lý hình học.

Cùng với hai thiếu sót cơ bản đó mà các thầy cô giáo cũng cần lưu tâm, sự cẩu thả và thiếu tập trung khi làm và trình bày bài thi viết, cũng như thói quen không đưa lời giải đến kết quả cuối cùng gây hại rất lớn cho thí sinh. Một bài toán mới chỉ nêu ý tưởng giải mà chưa dẫn tới đáp số với các lập luận trung gian cần thiết thì không thể coi là đã giải xong. Sự cẩu thả còn dẫn đến nhiều lỗi sai và nhầm lẫn làm sai lệch hướng giải và kết quả; đôi khi thí sinh hiểu sai đề bài, nhưng hội đồng chấm thi không xét bài toán với điều kiện đã bị thay đổi, ngay cả khi bài đó khó hơn.

### Đề thi

**1.** Từ điểm $$A$$ đến điểm $$B$$ có một chiếc ô tô xuất phát, đồng thời từ điểm $$B$$ đến điểm $$A$$ có một người đi xe đạp xuất phát. Sau khi gặp nhau họ tiếp tục đi. Chiếc ô tô sau khi đến $$B$$ lập tức quay trở lại và đuổi kịp người đi xe đạp sau hai giờ kể từ thời điểm gặp nhau lần đầu. Hỏi sau lần gặp thứ nhất người đi xe đạp đã đi bao lâu mới đến được $$A$$, biết rằng tính đến thời điểm gặp nhau lần thứ hai, người đó đã đi được $$2/5$$ toàn bộ quãng đường từ $$B$$ đến $$A$$? (Vận tốc của ô tô và người đi xe đạp không đổi.)

**2.** Giải phương trình:

$$4^{\sqrt{3x^2 - 2x} + 1} + 2 = 9 \cdot 2^{\sqrt{3x^2 - 2x}}.$$

**3.** Tìm tất cả các giá trị của $$x$$ nằm trong khoảng $$-1 < x < 4$$ và thỏa mãn bất phương trình:

$$\log_{0{,}75} \sin x \ge \log_{9/16} 0{,}75.$$

**4.** Dây cung $$AB$$ căng một cung tròn bằng $$120^\circ$$. Điểm $$C$$ nằm trên cung này, còn điểm $$D$$ nằm trên dây cung $$AB$$. Biết $$AD = 2, BD = 1, CD = \sqrt{2}$$. Tìm diện tích tam giác $$ABC$$.

**5.** Cho lăng trụ đứng tam giác $$ABCA_1B_1C_1$$ ($$AA_1, BB_1, CC_1$$ là các cạnh bên), trong đó $$AC = 6, AA_1 = 8$$. Qua đỉnh $$A$$ kẻ một mặt phẳng cắt các cạnh bên $$BB_1$$ và $$CC_1$$ lần lượt tại $$M$$ và $$N$$. Tìm tỷ số mà mặt phẳng này chia thể tích của lăng trụ, biết rằng $$BM = MB_1$$ và $$AN$$ là đường phân giác của góc $$CAC_1$$.

### Phân tích bài giải

**1.** Ở bài toán này chúng tôi chỉ nêu những ý chính của lời giải.

Gọi $$S$$ là khoảng cách giữa hai điểm $$A$$ và $$B$$, $$v_{\text{a}}$$ là vận tốc ô tô, $$v_{\text{b}}$$ là vận tốc người đi xe đạp, $$t$$ là thời gian (tính bằng giờ) từ lúc bắt đầu chuyển động đến lần gặp thứ nhất. Với bốn ẩn số vừa đưa vào ($$S, v_{\text{a}}, v_{\text{b}}, t$$), có thể lập được ba phương trình:

$$(v_{\text{a}} + v_{\text{b}})t = S,$$

$$\frac{2}{5}S = v_{\text{b}}(t + 2), \qquad \frac{7}{5}S = v_{\text{a}}(t + 2).$$

Không thể tìm riêng giá trị từng ẩn số, nhưng điều đó cũng không cần thiết; ta cần tìm đại lượng $$\frac{S}{v_{\text{b}}} - t$$ là một tổ hợp của các ẩn số. Chia phương trình thứ ba cho phương trình thứ hai ta được $$v_{\text{a}} = \frac{7}{2}v_{\text{b}}$$. Thay hệ thức này vào phương trình thứ nhất và khử $$\frac{S}{v_{\text{b}}}$$ giữa nó với phương trình thứ hai, ta tìm được $$t = \frac{5}{2}$$ giờ. Từ phương trình thứ hai suy ra $$\frac{S}{v_{\text{b}}} = \frac{45}{4}$$ giờ, và thời gian cần tìm $$\frac{S}{v_{\text{b}}} - t$$ bằng $$\frac{35}{4}$$ giờ, tức là $$8$$ giờ $$45$$ phút.

Nhận xét rằng bài toán này (cũng như nói chung tất cả các bài đầu tiên trong các đề thi ở Khoa Hóa học) về bản chất là một bài toán số học và có thể giải bằng những lập luận rất đơn giản.

Trong cùng một khoảng thời gian (đến lần gặp thứ hai), người đi xe đạp đi được $$2/5$$ quãng đường còn ô tô đi được $$7/5$$ quãng đường. Do đó tỷ số vận tốc của họ bằng $$2 : 7$$. Vậy đến thời điểm gặp nhau lần đầu, người đi xe đạp đi được $$2/9$$ quãng đường, còn ô tô đi được $$7/9$$ quãng đường. Nhưng sau khi đi thêm hai giờ, người đi xe đạp đi được $$2/5$$ quãng đường. Suy ra mỗi giờ người đó đi được $$\left(\frac{2}{5} - \frac{2}{9}\right) : 2 = \frac{4}{45}$$ quãng đường. Vậy $$7/9$$ quãng đường còn lại sau lần gặp đầu tiên người đó sẽ đi hết trong $$7 : \frac{4}{45} = \frac{35}{4}$$ giờ.

Thật đáng ngạc nhiên là lời giải hoàn hảo cho bài toán khá đơn giản này chỉ được 139 trong số 394 thí sinh làm bài đưa ra — chỉ hơn một phần ba một chút, và gần một nửa — 182 người — không nêu được bất kỳ lập luận hợp lý nào cho bài toán này.

**2.** Bài toán này hóa ra dễ tiếp cận nhất đối với thí sinh, vì vậy chúng tôi chỉ nêu đáp số: $$x = 1$$ hoặc $$x = -\frac{1}{3}$$.

**3.** Ta bắt đầu phân tích bài toán thứ ba bằng việc xác định ĐKXĐ kết hợp điều kiện phụ: $$-1 < x < 4$$. Ta thấy ĐKXĐ gồm các giá trị $$x$$ thỏa mãn $$\sin x > 0$$, tức là

$$2k\pi < x < \pi + 2k\pi \qquad (k = 0, \pm 1, \pm 2, \dots),$$

kết hợp với bất đẳng thức phụ cho ta điều kiện

$$0 < x < \pi.$$

Dùng các đẳng thức $$0{,}75 = \frac{3}{4}$$ và $$\log_{\frac{9}{16}} \frac{3}{4} = \frac{1}{2}$$, ta viết lại bất phương trình ban đầu như sau:

$$\log_{\frac{3}{4}} \sin x \ge \frac{1}{2},$$

suy ra:

$$\sin x \le \frac{\sqrt{3}}{2}.$$

Như vậy ta phải tìm các $$x$$ thuộc khoảng $$0 < x < \pi$$ sao cho $$\sin x \le \frac{\sqrt{3}}{2}$$. Kết quả thu được đáp số:

$$0 < x \le \frac{\pi}{3}, \qquad \frac{2}{3}\pi \le x < \pi.$$

Bài toán thứ ba đã bộc lộ sự hiểu biết chưa vững về hàm số lượng giác ở nhiều thí sinh. Nhiều em lúng túng khi giải bất phương trình $$\sin x > 0$$. Chỉ có một phần tư số thí sinh viết đúng nghiệm của bất phương trình $$\sin x \le \frac{\sqrt{3}}{2}$$ kèm điều kiện phụ $$0 < x < \pi$$, điều vốn rất dễ thu được từ hình 1.

![Hình 1: Các giá trị x đánh dấu màu đỏ là nghiệm của hệ bất phương trình (bên trái trên đường tròn lượng giác, bên phải trên trục Ox)](/public/kvant/1971-06/figures/scan-0058.jpg)

**4.** Bài toán này là bài khó nhất trong đề. Chúng tôi trình bày một trong vài cách giải đại số có thể có.

Trên hình 2, ta ký hiệu $$K$$ là trung điểm đoạn $$AB$$, $$E$$ là chân đường cao hạ từ $$C$$ xuống $$AB$$; độ dài $$CE$$ ký hiệu là $$x$$, độ dài $$EK$$ là $$y$$. Ta có:

$$S_{\triangle ABC} = \frac{1}{2} x \cdot AB = \frac{1}{2} x(AD + DB) = \frac{3}{2} x.$$

![Hình 2: Dây cung AB căng cung 120°, AD = 2, BD = 1, CD = √2](/public/kvant/1971-06/figures/scan-0058.jpg)

Chỉ còn phải tìm $$x$$. Hạ đường vuông góc từ điểm $$C$$ lên đường kéo dài đoạn $$OK$$ và gọi chân đường vuông góc là $$F$$. Theo cách dựng, $$CFKE$$ là hình chữ nhật, nên $$CF = EK = y$$, $$AK = \frac{AB}{2} = \frac{3}{2}$$, suy ra $$DK = 2 - \frac{3}{2} = \frac{1}{2}$$. Từ tam giác vuông $$CED$$ ta có phương trình thứ nhất:

$$\left(y + \frac{1}{2}\right)^2 + x^2 = CD^2 = 2.$$

Phương trình thứ hai thu được từ tam giác $$COF$$. Để lập phương trình này, ta tìm $$R = CO$$ và $$KO = \sqrt{OB^2 - KB^2} = \sqrt{R^2 - \left(\frac{3}{2}\right)^2}$$, còn từ tam giác $$AOB$$ ta có $$2R\sin 60^\circ = AB = 3$$. Suy ra $$R = \sqrt{3}, KO = \frac{\sqrt{3}}{2}$$. Bây giờ từ tam giác $$COF$$: $$(KO + KF)^2 + CF^2 = R^2$$ hay

$$\left(\frac{\sqrt{3}}{2} + x\right)^2 + y^2 = 3.$$

Khử $$y$$ từ hệ phương trình thu được, ta tìm được đường cao và diện tích:

$$x = CE = \frac{\sqrt{2}}{2}, \qquad S = \frac{3}{2} \cdot \frac{\sqrt{2}}{2} = \frac{3\sqrt{2}}{4}.$$

Dựa vào hình 2, các bạn hãy thử tìm lời giải hình học cho bài toán này.

**5.** Đặt $$\angle CAC_1 = 2\alpha$$ (hình 3). Theo giả thiết, $$\operatorname{tg} 2\alpha = \frac{4}{3}$$. Vì $$AN$$ là đường phân giác của góc $$\angle CAC_1$$, dùng các công thức lượng giác quen thuộc dễ dàng tìm được ($$\angle NAC = \alpha$$):

$$\sin\alpha = \frac{1}{\sqrt{5}}, \qquad \cos\alpha = \frac{2}{\sqrt{5}}.$$

![Hình 3: Lăng trụ đứng tam giác ABCA1B1C1 có AC = 6, AA1 = 8, BM = MB1 bị cắt bởi mặt phẳng AMN](/public/kvant/1971-06/figures/scan-0059.jpg)

Ký hiệu $$\angle ACB$$ trong tam giác $$CAB$$ là $$\beta$$. Khi đó dễ dàng viết thể tích của lăng trụ đã cho là:

$$V = \frac{1}{2} AC \cdot CB \sin\beta \cdot AA_1 = 24 CB \sin\beta.$$

Mặt phẳng đi qua các điểm $$A, M$$ và $$N$$ cắt ra từ lăng trụ hình chóp $$ABCNM$$ có mặt bên $$ACB$$ vuông góc với đáy $$BCNM$$, vì lăng trụ $$ABCA_1B_1C_1$$ là lăng trụ đứng (theo giả thiết). Đáy $$BCNM$$ là một hình thang vì hai cạnh $$CN$$ và $$BM$$ song song. Từ các đẳng thức

$$BM = \frac{BB_1}{2} = 4, \qquad CN = AC \cdot \operatorname{tg}\alpha = 3$$

ta tìm được: $$S_{BCNM} = \frac{7}{2} BC$$ ($$BC$$ vuông góc với $$CN$$ và $$BM$$ nên là đường cao hình thang). Do đó thể tích hình chóp $$ABCNM$$ bằng:

$$V_1 = \frac{1}{3} S_{BCNM} \cdot AC \sin\beta = 7 CB \sin\beta.$$

Thể tích phần còn lại bị mặt phẳng cắt ra từ lăng trụ là hiệu thể tích lăng trụ và hình chóp: $$V_2 = V - V_1$$. Suy ra:

$$V_1 : V_2 = V_1 : (V - V_1) = 7 : 17.$$

Trong bài toán này không cần tìm giá trị số cụ thể của các thể tích vì đề bài chỉ hỏi tỷ số của chúng. Chỉ cần biểu diễn cả hai qua cùng các đại lượng $$BC$$ và $$\beta$$ tuy chưa biết. Tuy nhiên, chính điều đó lại không được một số thí sinh nhận ra; các em cứ cố tìm giá trị số của các thể tích và dĩ nhiên không thành công (hãy so sánh với tình huống ở bài toán thứ nhất, nơi để có đáp số cũng chỉ cần tìm tỷ số giữa các ẩn số).

### Đề tự luyện

Các bạn hãy thử tự giải đề thi sau:

**1.** Hai máy cày cùng cày một cánh đồng được chia làm hai phần bằng nhau. Cả hai bắt đầu cùng lúc và mỗi máy cày phần của mình. Sau 5 giờ kể từ thời điểm hai máy cùng cày xong một nửa toàn bộ cánh đồng, người ta thấy máy thứ nhất còn lại $$\frac{1}{10}$$ phần đất của nó, còn máy thứ hai còn lại $$\frac{4}{10}$$ phần đất của nó. Hỏi máy thứ hai cần bao nhiêu thời gian để một mình cày hết cả cánh đồng?

**2.** Giải phương trình:

$$3^{2\sqrt{x^2 + 3x} + 1} + 9 = 28 \cdot 3^{\sqrt{x^2 + 3x}}.$$

**3.** Tìm tất cả các giá trị của $$x$$ nằm trong khoảng $$-1 < x < 5$$ và thỏa mãn bất phương trình:

$$\log_{0{,}5} \sin x \ge \log_3\left(\operatorname{tg}\frac{\pi}{3}\right).$$

**4.** Trong tam giác $$ABC$$ có góc $$C = 60^\circ$$ và bán kính đường tròn ngoại tiếp bằng $$2\sqrt{3}$$. Trên cạnh $$AB$$ lấy điểm $$D$$ sao cho $$AD = 2DB$$, biết $$CD = 2\sqrt{2}$$. Tìm diện tích tam giác $$ABC$$.

**5.** Cho lăng trụ tam giác $$ABCA_1B_1C_1$$ ($$AA_1, BB_1, CC_1$$ là các cạnh bên). Một mặt phẳng cắt các cạnh $$A_1B_1, B_1C_1$$ và $$BC$$ lần lượt tại các điểm $$M, N, P$$. Tìm tỷ số mà mặt phẳng đó chia thể tích lăng trụ, biết rằng $$B_1M : A_1B_1 = 1 : 2$$, $$B_1N : B_1C_1 = 2 : 3$$ và $$BP : CB = 1 : 3$$.

## Kỳ thi viết môn vật lý tại Viện Vật lý–Kỹ thuật Moskva (MFTI) năm 1970 {#bai-16}

*V. E. Belonuchkin, S. M. Kozel · Tạp chí Kvant 1971, Số 6 · tr. 60–62*

Không phải ở trường đại học nào cũng tổ chức kỳ thi viết môn vật lý. Tuy nhiên, các bài toán được ra trong bài thi viết vẫn rất bổ ích cả cho những ai chỉ chuẩn bị thi vấn đáp. Dưới đây chúng tôi sẽ phân tích các bài toán của một đề thi viết môn vật lý trong kỳ thi tuyển sinh vào Viện Vật lý–Kỹ thuật Moskva (MFTI).

### Phiếu đề số 6

**1.** Một hạt khối lượng $$m$$ chuyển động với vận tốc $$v$$ đến va chạm vào một hạt khối lượng $$\frac{m}{2}$$ đang đứng yên, và sau va chạm đàn hồi bật ra dưới góc $$\alpha = 30^\circ$$ so với hướng chuyển động ban đầu của nó. Hạt thứ hai sẽ bắt đầu chuyển động với vận tốc bằng bao nhiêu?

**2.** Trong một bình thép có chứa $$0{,}2\text{ g}$$ hiđrô và $$3{,}2\text{ g}$$ ôxi ở nhiệt độ $$27^\circ\text{C}$$. Hiđrô kết hợp với ôxi, và sau khi phản ứng kết thúc, áp suất trong bình tăng lên gấp ba lần. Nhiệt độ trong bình khi đó bằng bao nhiêu?

**3.** Mắc thêm một điện trở phụ vào vôn kế làm giới hạn đo tăng lên $$n$$ lần. Một điện trở phụ khác làm giới hạn đo tăng lên $$m$$ lần. Giới hạn đo của vôn kế sẽ tăng lên bao nhiêu lần nếu mắc nối tiếp với vôn kế hai điện trở phụ đó ghép song song với nhau?

**4.** Một máy ảnh thiên văn dùng để chụp ảnh Mặt Trời có vật kính tiêu cự $$F = 10\text{ m}$$. Trước vật kính đặt một màng chắn sáng hình tròn đường kính $$d = 5\text{ cm}$$. Phim ảnh dùng có độ nhạy $$W = 10\text{ lux}\cdot\text{s}$$. Thời gian phơi sáng $$\tau$$ trong điều kiện này phải bằng bao nhiêu? Biết rằng các tia sáng mặt trời trực tiếp tạo ra độ rọi $$E = 4 \cdot 10^4\text{ lux}$$ trên bề mặt vuông góc với chúng. Đường kính góc của Mặt Trời coi là $$\alpha = 0{,}01\text{ rad}$$.

### Lời giải

**1.** Trong va chạm đàn hồi, động lượng và động năng của các vật va chạm được bảo toàn. Tuy nhiên không được viết định luật bảo toàn động lượng dưới dạng vô hướng:

$$mv = \frac{m}{2} v_1 + m v_2.$$

Cách viết đó chỉ đúng nếu sau va chạm cả hai hạt cùng chuyển động dọc theo đường thẳng mà hạt tới đã chuyển động trước va chạm, tức là trong va chạm xuyên tâm. Trong trường hợp của chúng ta, như đề bài cho thấy, va chạm không xuyên tâm. Do đó phải tính đến tính chất vectơ của động lượng và cộng theo quy tắc cộng vectơ (hình 1).

Áp dụng định lý cosin, ta có thể viết định luật bảo toàn động lượng dưới dạng:

$$\left(\frac{m}{2} v_1\right)^2 = (mv)^2 + (mv_2)^2 - 2(mv_2)(mv)\frac{\sqrt{3}}{2},$$

trong đó $$v_1$$ là vận tốc hạt khối lượng $$\frac{m}{2}$$, còn $$v_2$$ là vận tốc hạt khối lượng $$m$$. Ngoài ra, dùng định luật bảo toàn năng lượng:

$$\frac{mv^2}{2} = \frac{mv_2^2}{2} + \frac{mv_1^2}{4}.$$

Khử $$v_2$$ từ hai phương trình này, ta tìm được:

$$v_1 = \frac{2}{\sqrt{3}} v.$$

Ta cũng có thể xét tính chất vectơ của động lượng theo cách khác: chọn hai trục tọa độ vuông góc $$x$$ và $$y$$. Với hình chiếu động lượng lên các trục đó ta có các hệ thức vô hướng:

$$mv_{2y} + \frac{m}{2} v_{1y} = 0,$$

$$mv_{2x} + \frac{m}{2} v_{1x} = mv.$$

Định luật bảo toàn năng lượng có dạng:

$$\frac{mv^2}{2} = m \frac{v_{2y}^2 + v_{2x}^2}{2} + \frac{m}{2} \frac{v_{1x}^2 + v_{1y}^2}{2}.$$

Giải hệ này và chú ý hệ thức hiển nhiên $$v_1 = \sqrt{v_{1x}^2 + v_{1y}^2}$$, ta thu được cùng đáp số.

![Hình 1: Quy tắc cộng vectơ động lượng và hình chiếu lên hai trục tọa độ x, y](/public/kvant/1971-06/figures/scan-0061.jpg)

**2.** Nhiều thí sinh hiểu cụm từ "phản ứng kết thúc" là trong bình tạo thành $$3{,}4\text{ g}$$ nước. Tuy nhiên từ đề bài suy ra rằng trong bình có dư ôxi, vì để tạo thành $$1\text{ mol}$$ nước cần $$1\text{ mol}$$ hiđrô và chỉ $$\frac{1}{2}\text{ mol}$$ ôxi. Gọi $$m_1$$ và $$m_2$$ là khối lượng hiđrô và ôxi, $$\mu_1$$ và $$\mu_2$$ là khối lượng mol của chúng. Trước phản ứng trong bình có $$\frac{m_1}{\mu_1}$$ mol hiđrô và $$\frac{m_2}{\mu_2}$$ mol ôxi. Sau phản ứng trong bình tạo thành $$\frac{m_1}{\mu_1}$$ mol nước (toàn bộ hiđrô đã phản ứng hết, số mol nước bằng số mol hiđrô). Khi đó phản ứng đã tiêu thụ $$\frac{1}{2}\frac{m_1}{\mu_1}$$ mol ôxi, nên trong bình còn lại $$\frac{m_2}{\mu_2} - \frac{1}{2}\frac{m_1}{\mu_1}$$ mol ôxi.

Áp dụng phương trình trạng thái khí lý tưởng và định luật Dalton cho các khí trước và sau phản ứng, ta viết được:

$$P_1 V = \left(\frac{m_1}{\mu_1} + \frac{m_2}{\mu_2}\right) R T_1;$$

$$P_2 V = \left(\frac{m_1}{\mu_1} + \frac{m_2}{\mu_2} - \frac{1}{2}\frac{m_1}{\mu_1}\right) R T_2.$$

Do đó:

$$\frac{P_2}{P_1} = \frac{T_2}{T_1}\left(1 - \frac{\frac{1}{2}\frac{m_1}{\mu_1}}{\frac{m_1}{\mu_1} + \frac{m_2}{\mu_2}}\right) = \frac{T_2}{T_1}\left(1 - \frac{\frac{1}{2} \cdot 0{,}1}{0{,}2}\right) = \frac{T_2}{T_1} \cdot \frac{3}{4}.$$

Lưu ý rằng $$\frac{P_2}{P_1} = 3$$, ta được:

$$T_2 = T_1 \cdot 4 = 1200\text{ K}.$$

**3.** Phần lớn lời giải sai của bài toán này bắt nguồn từ việc thí sinh không có hình dung rõ ràng về vai trò của điện trở phụ. Ta hãy xét kỹ vấn đề này.

Ký hiệu điện trở vôn kế là $$r$$, hiệu điện thế cực đại trên vôn kế là $$U_0$$ và dòng điện chạy qua vôn kế ở hiệu điện thế đó là $$I_0$$ (hình 2). Khi dùng điện trở phụ $$R_g$$, hiệu điện thế cần đo $$U_s$$ phân bố giữa $$r$$ và $$R_g$$ theo tỷ lệ thuận với giá trị của chúng. Hiệu điện thế trên vôn kế dĩ nhiên vẫn không được vượt quá $$U_0$$, còn hiệu điện thế đo được $$U_s$$ có thể lớn hơn $$U_0$$. Dòng điện qua vôn kế và $$R_g$$ khi đó không vượt quá $$I_0$$.

![Hình 2: Mắc điện trở phụ Rg nối tiếp với vôn kế có điện trở r](/public/kvant/1971-06/figures/scan-0062.jpg)

Xuất phát từ những nhận xét này, cho ba trường hợp nêu trong bài toán ta có:

$$I_0(R_1 + r) = n U_0,$$

$$I_0(R_2 + r) = m U_0,$$

$$I_0\left(\frac{R_1 R_2}{R_1 + R_2} + r\right) = k U_0.$$

Ở đây $$R_1$$ và $$R_2$$ là các điện trở phụ, còn $$k$$ là hệ số cần tìm. Lưu ý rằng $$I_0 r = U_0$$, các phương trình này biến đổi về dạng:

$$R_1 + r = n r,$$

$$R_2 + r = m r,$$

$$\frac{R_1 R_2}{R_1 + R_2} + r = k r.$$

Từ hai phương trình đầu biểu diễn $$R_1$$ và $$R_2$$, rồi thay vào phương trình thứ ba, ta nhận được:

$$k = \frac{mn - 1}{m + n - 2}.$$

**4.** Đường kính ảnh của Mặt Trời trên phim chụp là $$D = \alpha F$$. Có thể tìm độ rọi của ảnh bằng cách lưu ý rằng toàn bộ năng lượng ánh sáng đi qua vật kính được phân bố đều trên diện tích của ảnh (bỏ qua hao hụt ánh sáng):

$$E_{\text{ảnh}} D^2 = E d^2,$$

hay

$$E_{\text{ảnh}} = E \frac{d^2}{\alpha^2 F^2} = 10^4\text{ lux}.$$

Thời gian phơi sáng tìm được từ điều kiện $$E_{\text{ảnh}} \tau = W$$. Từ đó:

$$\tau = \frac{W}{E_{\text{ảnh}}} = 10^{-3}\text{ s}.$$

### Đề tự luyện

Mời các bạn tự giải đề thi sau:

**1.** Một ca-nô phản lực nước hút nước bên ngoài vào và đẩy ngược ra phía sau với vận tốc $$V$$ đối với ca-nô. Khi đó ca-nô chuyển động với vận tốc $$v$$. Người ta móc thêm một chiếc tàu kéo bằng dây cáp dài vào ca-nô, lực cản của tàu kéo khi chạy cùng vận tốc bằng lực cản của ca-nô. Xác định vận tốc của đoàn tàu kéo, biết rằng lực cản của ca-nô và của tàu kéo tỷ lệ thuận với vận tốc của chúng.

**2.** Một bình chứa khí heli ở áp suất heli $$65\text{ at}$$ và nhiệt độ $$-3^\circ\text{C}$$ nặng $$21\text{ kg}$$, còn ở áp suất $$20\text{ at}$$ và cùng nhiệt độ nặng $$20\text{ kg}$$. Hỏi ban đầu bình chứa bao nhiêu heli ở áp suất $$150\text{ at}$$ và nhiệt độ $$27^\circ\text{C}$$?

**3.** Nhiệt lượng nào tỏa ra trong mạch điện (xem hình 3) khi chuyển khóa $$K$$ từ vị trí $$1$$ sang vị trí $$2$$?

![Hình 3: Sơ đồ mạch ba tụ điện có điện dung C, nguồn suất điện động E và khóa K chuyển từ vị trí 1 sang vị trí 2](/public/kvant/1971-06/figures/scan-0062.jpg)

**4.** Trên một vệ tinh bay theo quỹ đạo tròn ở độ cao $$H = 100\text{ km}$$ có đặt một máy ảnh có tiêu cự vật kính $$F = 10\text{ cm}$$. Máy ảnh chụp bề mặt Trái Đất ngay dưới vệ tinh. Độ phân giải của phim (tức là kích thước nhỏ nhất của chi tiết ảnh có thể nhìn thấy, do cấu trúc hạt của lớp nhũ tương ảnh quyết định) là $$d = 10^{-2}\text{ mm}$$. Kích thước nhỏ nhất của vật thể được chụp là bao nhiêu? Cần chọn thời gian phơi sáng $$\tau$$ như thế nào để chuyển động quỹ đạo của vệ tinh không làm ảnh hưởng đến chất lượng ảnh?

## Đáp số, hướng dẫn và lời giải {#bai-17}

*Tạp chí Kvant 1971, Số 6 · tr. 63–64*

### Cho bài viết "Phương trình lôgarit"

**1.** $$x_1 = \log_3 28 - 3,\; x_2 = \log_3 10$$.

**2.** Vô nghiệm.

**3.** $$x_1 = 9,\; x_2 = \frac{1}{9}$$. *Hướng dẫn.* Lấy lôgarit cơ số $$3$$ cả hai vế.

**4.** $$x_1 = \frac{1}{3},\; x_2 = \frac{1}{15}$$.

**5.** $$x = 37$$. *Hướng dẫn.* Sử dụng công thức $$(6)$$.

**6.** $$x = 3$$.

**7.** Vô nghiệm.

**8.** $$x_1 = 4,\; x_2 = \frac{1}{\sqrt{2}},\; x_3 = 1$$. *Hướng dẫn.* Tách riêng nghiệm $$x_1 = 1$$ rồi chuyển sang cơ số $$x$$.

**9.** $$x_1 = 10^{\frac{-5 + \sqrt{13}}{6}},\; x_2 = 10^{\frac{-5 - \sqrt{13}}{6}}$$. *Hướng dẫn.* Chuyển sang cơ số $$10$$.

**10.** $$x = 625$$. *Hướng dẫn.* Áp dụng công thức $$(19)$$.

**11.** $$x_1 = -11,\; x_2 = 1,\; x_3 = -5 + \sqrt{14},\; x_4 = -5 - \sqrt{14}$$. *Hướng dẫn.* Sử dụng công thức $$(8')$$.

**12.** $$x = -10$$. *Hướng dẫn.* Sử dụng các công thức $$(6')$$ và $$(7')$$.

### Cho bài viết "Các bài toán hình học"

**1.** $$\frac{a}{2}$$.

**2.** $$\frac{\lvert a - b \rvert}{2}$$.

**3.** $$\sqrt{ac}$$.

**4.** $$6\text{ cm}^2$$.

**5.** $$\left[\frac{2}{3}\left(a^2 + b^2 + \sqrt{a^4 + b^4 - a^2 b^2}\right)\right]^{\frac{1}{2}}$$.

**6.** $$1 : 3$$.

### Cho bài viết "Kỳ thi viết môn toán tại Khoa Hóa học MGU năm 1970"

**1.** $$50$$ giờ.

**2.** $$x = -4$$ hoặc $$x = 1$$.

**3.** $$0 < x \le \frac{\pi}{4},\; \frac{3\pi}{4} \le x < \pi$$.

**4.** $$3\sqrt{2}$$.

**5.** $$7 : 29$$.

### Cho bài viết "Kỳ thi viết môn vật lý tại MFTI năm 1970"

**1.** $$V_1 = \frac{Vv}{2V - v}$$.

**2.** $$m = \Delta m \frac{P}{P_1 - P_2} \cdot \frac{T_1}{T_2} = 3\text{ kg}$$.

**3.** Khi chuyển khóa, sẽ xảy ra sự phân bố lại điện tích trong hệ tụ điện. Công của nguồn pin được xác định bằng tích của điện lượng đi qua nguồn với suất điện động. Công này nói chung có thể chuyển một phần thành độ tăng năng lượng của các tụ điện, một phần tỏa thành nhiệt trong mạch. Trong mạch điện của chúng ta, điện dung của hệ không đổi (trong cả hai trường hợp đều là hai tụ điện giống nhau mắc song song, rồi mắc nối tiếp với một tụ điện có cùng điện dung). Hiệu điện thế trên hệ tụ cũng không đổi và bằng $$E$$. Do đó, năng lượng của hệ không thay đổi, và toàn bộ công thực hiện được đều chuyển thành nhiệt.

Để tính công này cần xác định điện lượng đi qua nguồn pin. Đơn giản nhất là theo dõi điện tích trên tụ điện bên trái. Trước khi chuyển khóa, trên tụ này có một nửa điện tích của hệ, tức là $$\frac{1}{3}CE$$ (điện dung của hệ bằng $$\frac{2}{3}C$$). Sau khi chuyển khóa, điện tích đó tăng gấp đôi. Nghĩa là đã có một điện lượng $$\frac{1}{3}CE$$ đi qua nguồn pin và nguồn đã thực hiện công $$\frac{1}{3}CE^2$$. Công này chuyển thành nhiệt lượng tỏa ra trong mạch (trên dây nối, tiếp điểm và điện trở trong của nguồn).

**4.** Ta quy ước rằng kích thước nhỏ nhất của vật thể được chụp có thể tìm được từ điều kiện: kích thước ảnh của vật đó bằng độ phân giải của phim, tức là

$$l_0 = d \frac{H}{F} = 10\text{ m}.$$

Từ những lập luận tương tự, ta xác định được thời gian phơi sáng cho phép: trong thời gian đó vệ tinh phải bay được quãng đường không vượt quá kích thước của vật thể được chụp: $$\tau_0 = \frac{l}{v_0}$$. Ở đây $$v_0$$ ký hiệu vận tốc vũ trụ cấp một, xấp xỉ $$8\text{ km/s}$$. Thay các giá trị số vào ta được: $$\tau_0 = 1{,}25 \cdot 10^{-3}\text{ s}$$.

### Cho bài viết ngắn "Hai người bạn tranh luận"

*(xem "Kvant" số 5, tr. 39)*

![Sơ đồ đường đi qua công viên vòng quanh hồ tròn bán kính R và đường vòng theo hai cạnh hình vuông ABCD](/public/kvant/1971-06/figures/scan-0064.jpg)

Con đường thứ nhất — băng qua công viên — có độ dài (xem hình vẽ):

$$AC - KN + \overset{\smile}{NMK}. \qquad (1)$$

Con đường thứ hai — đi vòng ngoài công viên — có độ dài:

$$AD + DC. \qquad (2)$$

Theo ký hiệu của Vasya, các độ dài này lần lượt là:

$$a\sqrt{2} - 2R + \pi R, \qquad (1')$$

$$a + a. \qquad (2')$$

Theo ý nghĩa bài toán thì $$R \le \frac{a}{2}$$, từ đó dễ dàng suy ra bất đẳng thức:

$$a\sqrt{2} - 2R + \pi R < 2a. \qquad (3)$$

Thật vậy, biến đổi bất đẳng thức $$(3)$$, ta thu được hệ thức:

$$(\pi - 2)R < (2 - \sqrt{2})a$$

hay

$$\frac{R}{a} < \frac{2 - \sqrt{2}}{\pi - 2}.$$

Và vì $$R \le \frac{a}{2}$$, nên $$\frac{R}{a} \le \frac{1}{2}$$. Nhưng

$$\frac{2 - \sqrt{2}}{\pi - 2} \approx \frac{2 - 1{,}414}{3{,}142 - 2} = \frac{0{,}586}{1{,}142} > \frac{1}{2}.$$

Suy ra càng chắc chắn đúng rằng

$$\frac{R}{a} < \frac{2 - \sqrt{2}}{\pi - 2}.$$

*(Vậy Petya quả thực chỉ đi nhanh hơn mà thôi.)*

Tuy nhiên khó mà tránh được việc tính toán ở đây, bởi định lý về độ dài đường bao ngoài và đường bị bao trong chỉ áp dụng được cho các hình lồi. Còn trong trường hợp của chúng ta, đường $$ANMKC$$ không phải là đường lồi.

*Ghi chú biên tập (cuối tr. 64):* Tổng biên tập — viện sĩ I. K. Kikoin; Phó tổng biên tập thứ nhất — viện sĩ A. N. Kolmogorov. Ban biên tập: L. A. Artsimovich, M. I. Bashmakov, V. G. Boltyansky, I. N. Bronshtein, N. B. Vasilyev, I. F. Ginzburg, V. G. Zubov, P. L. Kapitsa, V. A. Kirillin, V. A. Leshkovtsev (*Phó tổng biên tập*), V. P. Lishevsky, A. I. Markushevich, M. D. Millionshchikov, N. A. Patrikeeva, N. Kh. Rozov, A. P. Savin, I. Sh. Slobodetsky, M. L. Smolyansky (*Phó tổng biên tập*), Ya. A. Smorodinsky, V. A. Fabrikant. Thư ký tòa soạn: L. V. Chernova. Họa sĩ chính: A. I. Klimanov. Nhà xuất bản "Nauka", số bản in 288.115, giá 30 kopeck.

## Những con tem tưởng niệm Galilei {#bai-18}

*A. V. Altykis · Góc người sưu tầm · Tạp chí Kvant 1971, Số 6 · Bìa trang 3*

Năm 1964, nhân loại kỷ niệm 400 năm ngày sinh nhà thiên văn học, vật lý học và cơ học lỗi lạc người Ý Galileo Galilei (1564—1642). Có rất nhiều con tem bưu chính được phát hành để tưởng nhớ ông, đặc biệt nhiều vào dịp kỷ niệm năm sinh của nhà bác học.

Galilei đã đưa phương pháp mô tả số liệu thực nghiệm bằng ngôn ngữ toán học vào khoa học. Ông là người chứng minh định luật rơi tự do của các vật và phát hiện tính chất kỳ diệu của con lắc (chu kỳ dao động với biên độ nhỏ không phụ thuộc vào biên độ). Khi nghe tin ở Hà Lan người ta phát minh ra ống nhòm, ông đã tự thiết kế và chế tạo một chiếc kính thiên văn cho độ phóng đại 32 lần. Qua kính thiên văn của mình, Galilei quan sát Mặt Trăng, các hành tinh và các vì sao. Ông thấy rằng Ngân Hà gồm vô số ngôi sao riêng lẻ, trên Mặt Trăng có núi, và quanh Sao Mộc có bốn vệ tinh quay xung quanh.

Galilei nhiệt thành bảo vệ hệ nhật tâm của Copernicus, vốn ngày càng được củng cố bởi các quan sát của ông. Năm 1632, ông xuất bản tác phẩm nổi tiếng về cấu trúc Vũ trụ mang tên *Đối thoại về hai hệ thống thế giới — hệ Ptolemy và hệ Copernicus*.

Học thuyết của Galilei, cũng như của Copernicus, đi ngược lại giáo lý của Giáo hội. Trong tình trạng đau yếu, Galilei vẫn bị triệu ra trước Tòa án Dị giáo. Dưới sự đe dọa tra tấn, ông buộc phải từ bỏ những "sai lầm và tà giáo" của mình và nguyền rủa chúng. Nhưng ngay cả sau khi tuyên bố từ bỏ, ông lão nửa mù vẫn bị quản thúc tại gia cho đến khi qua đời. Tuy nhiên, bất chấp sự từ bỏ ấy, Galilei không bao giờ đánh mất niềm tin vào khoa học chân chính.

Trên ảnh các bạn thấy một số con tem bưu chính tưởng niệm nhà bác học vĩ đại này.

![Bộ tem bưu chính của các nước (Yemen, Liên Xô, Ý, Paraguay, Ecuador, Tiệp Khắc) tưởng niệm Galileo Galilei](/public/kvant/1971-06/figures/scan-0064_a.jpg)

## Trò chơi của Escott {#bai-19}

*Mục Trò chơi toán học (từ Scientific American, Martin Gardner biên tập; I. I. Moroz dịch) · Tạp chí Kvant 1971, Số 6 · Bìa trang 4*

Bài toán này được nhà toán học người Mỹ Edward Brind Escott đề xuất vào tháng 8 năm 1938. Yêu cầu của bài toán là di chuyển từng khối một bên trong hình chữ nhật cho đến khi các khối $$1$$ và $$2$$ đổi chỗ cho các khối $$7$$ và $$10$$ như minh họa trên hình vẽ. Không được phép xoay các khối, ngay cả khi có đủ chỗ để xoay. Lời giải ngắn nhất được biết đến gồm $$66$$ nước đi. Hãy viết thư cho chúng tôi nếu các bạn giải được bài toán với ít nước đi hơn.

![Sơ đồ trò chơi của Escott: trạng thái bắt đầu (bên trái) và trạng thái kết thúc (bên phải)](/public/kvant/1971-06/figures/scan-0064_b.jpg)
