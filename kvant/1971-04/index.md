---
layout: kvant_issue
title: "Kvant 1971 — Số 4"
issue_slug: "1971-04"
issue: 4
year: 1971
label: "1971 № 4"
date_label: "Tháng 4/1971"
summary: "Bản dịch tiếng Việt trọn bộ 21 chuyên mục của Tạp chí Toán – Lý Kvant số 4 năm 1971 (Kinh tế & bất đẳng thức tuyến tính, Định luật Ohm, Đại số mệnh đề, Lý thuyết xoáy của Zhukovsky, Hiệu ứng Doppler, M76–M80, F88–F92, Lời giải M28–M30, F41–F47, Bất đẳng thức lượng giác, Đề thi MIEM, Ô chữ)."
permalink: /kvant/1971-04/
---

Nguồn lưu trữ bản gốc tiếng Nga: [Архив журнала «Квант» — 1971, № 4](https://www.kvant.digital/issues/1971/4/) (Viện Hàn lâm Khoa học Liên Xô và Viện Hàn lâm Khoa học Sư phạm Liên Xô).

## Mục lục

- [Kinh tế học và các bất đẳng thức tuyến tính](#bai-1)
- [Tính do dự dẫn đến đâu?](#bai-2)
- [Định luật Ohm](#bai-3)
- [Các bài toán logic và đại số mệnh đề](#bai-4)
- [Làm thế nào chia đơn giản hơn?](#bai-5)
- [Cơ sở lý thuyết xoáy](#bai-6)
- [Các bài toán về bánh xe](#bai-7)
- [Hiệu ứng Doppler](#bai-8)
- [Các bài toán M76–M80; Ф88–Ф92](#bai-9)
- [Lời giải các bài toán M28–M30; Ф41, Ф42, Ф44–Ф47](#bai-10)
- [Bất đẳng thức lượng giác](#bai-11)
- [Cơn bão chống lại các cơn bão](#bai-12)
- [Kỳ thi tuyển sinh môn Toán vào Học viện Chế tạo Máy Điện tử Moskva (MIEM)](#bai-13)
- [Giải đấu Toán học hàm thụ](#bai-14)
- [Olympic, Olympic](#bai-15)
- [Ở hai bên tấm gương](#bai-16)
- [Liên Xô — quê hương của du hành vũ trụ](#bai-17)
- [Bao nhiêu màu sơn?](#bai-18)
- [Đáp số, hướng dẫn, lời giải](#bai-19)
- [Các bài toán («Kvant» dành cho học sinh nhỏ tuổi)](#bai-20)
- [Ô chữ](#bai-21)

## Kinh tế học và các bất đẳng thức tuyến tính {#bai-1}

*A. B. Katok · Kvant 1971, Số 4 · tr. 1–7 · Toán học*

Trong phần đầu của bài báo[^1], chúng ta đã xét bài toán «về khẩu phần ăn rẻ nhất cho gà con». Khi đó, chúng ta chỉ giới hạn trong một tình huống hết sức đơn giản hóa. Thứ nhất, ta chỉ chú ý tới bốn thành phần của khẩu phần — lượng calo, hàm lượng đạm, chất béo và carbohydrate. Trên thực tế, cần phải tính đến hàng loạt thành phần khác nữa — hàm lượng vitamin, các loại muối khoáng khác nhau, v.v. Thứ hai, ta giả thiết rằng khẩu phần chỉ có thể gồm hai loại sản phẩm. Dưới góc độ thực tiễn, giả thiết này có thể dẫn đến những kết quả phi lý, bởi việc bảo đảm đủ lượng, chẳng hạn, vitamin $$A$$ trong một khẩu phần chỉ gồm lúa mì và đậu Hà Lan là rất khó khăn, khiến giá thành của khẩu phần hợp lệ rẻ nhất tăng vọt. Nếu cho phép khẩu phần có thêm một loại sản phẩm nào đó giàu vitamin $$A$$, chẳng hạn dầu cá, ta có thể nhận được một khẩu phần hợp lệ chỉ đắt hơn không nhiều so với khẩu phần gồm lúa mì và đậu Hà Lan. Ta hãy phát biểu bài toán này ở dạng tổng quát hơn.

Giả sử có thể dùng $$n$$ loại sản phẩm làm thức ăn, trong đó giá của một đơn vị sản phẩm thứ $$i$$ là $$\rho_i$$. Cũng giả sử rằng ta phải tính đến $$m$$ thành phần của khẩu phần, trong đó một đơn vị sản phẩm thứ $$i$$ chứa $$a_{ji}$$ đơn vị thành phần thứ $$j$$, và lượng tối thiểu cho phép của thành phần thứ $$j$$ trong khẩu phần là $$c_j$$. Khi đó, giá của một khẩu phần gồm $$x_1$$ đơn vị sản phẩm thứ nhất, $$x_2$$ đơn vị sản phẩm thứ hai, v.v., sẽ bằng $$\rho_1 x_1 + \dots + \rho_n x_n$$.

Bài toán về khẩu phần rẻ nhất bây giờ là tìm trong số tất cả các bộ số $$(x_1, \dots, x_n)$$ thỏa mãn hệ bất đẳng thức

$$\begin{cases} x_1 \geqslant 0, \dots, x_n \geqslant 0, \\ a_{11}x_1 + \dots + a_{1n}x_n \geqslant c_1, \\ \dots \\ a_{m1}x_1 + \dots + a_{mn}x_n \geqslant c_m \end{cases}$$

những bộ số sao cho hàm

$$f(x) = \rho_1 x_1 + \dots + \rho_n x_n$$

đạt giá trị nhỏ nhất.

Ta hãy xét thêm một lớp bài toán kinh tế nữa dẫn đến một cách phát biểu toán học tương tự.

### Bài toán lựa chọn công nghệ

Giả sử ta làm việc với một xí nghiệp hoặc một nhóm xí nghiệp sản xuất một loại sản phẩm nào đó. Trong quá trình sản xuất loại sản phẩm này, người ta sử dụng nhiều loại nguồn lực khác nhau: lao động của con người, điện năng, các loại nguyên liệu, nhiên liệu, thiết bị, đất đai canh tác, v.v. Mỗi loại nguồn lực này chỉ có với một số lượng hữu hạn. Sản phẩm có thể được sản xuất bằng nhiều phương pháp khác nhau, phân biệt với nhau ở số lượng và tỉ lệ các nguồn lực được sử dụng. Chẳng hạn, người ta có thể khai thác than trong hầm lò hoặc khai thác lộ thiên; gia công một chi tiết nào đó trong nhà máy chế tạo máy bằng các trình tự nguyên công công nghệ khác nhau; vỗ béo gia súc trên đồng cỏ tự nhiên hoặc gieo trồng riêng các loại cây thức ăn chăn nuôi; xây dựng công trình bằng gạch, đá tự nhiên, bê tông cốt thép đổ tại chỗ hay cấu kiện lắp ghép đúc sẵn tại nhà máy, v.v.

Nhiệm vụ của chúng ta là xác định cần sản xuất bao nhiêu sản phẩm bằng mỗi công nghệ sao cho tổng sản lượng làm ra là lớn nhất.

Bây giờ ta phát biểu bài toán này bằng ngôn ngữ toán học.

*Giả sử hiện có $$p_j$$ đơn vị nguồn lực thứ $$j$$ ($$j = 1, 2, \dots, n$$), và để sản xuất một đơn vị sản phẩm theo phương pháp thứ $$i$$ ($$i = 1, 2, \dots, m$$) cần $$a_{ji}$$ đơn vị nguồn lực thứ $$j$$. Nếu theo phương pháp thứ $$i$$ người ta sản xuất $$x_i$$ đơn vị sản phẩm, thì tổng cộng sử dụng $$a_{j1}x_1 + \dots + a_{jm}x_m$$ đơn vị nguồn lực thứ $$j$$, và các đại lượng này không được vượt quá $$p_j$$. Hiển nhiên, tổng sản lượng bằng $$x_1 + \dots + x_m$$.*

*Như vậy, trong số các bộ số $$(x_1, \dots, x_m)$$ thỏa mãn hệ bất đẳng thức tuyến tính*

$$\begin{cases} x_1 \geqslant 0, \dots, x_m \geqslant 0, \\ a_{11}x_1 + \dots + a_{1m}x_m \leqslant p_1, \\ \dots \\ a_{n1}x_1 + \dots + a_{nm}x_m \leqslant p_n, \end{cases} \qquad (1)$$

*cần tìm những bộ số sao cho hàm tuyến tính $$f(x) = x_1 + \dots + x_m$$ [nguyên bản in nhầm là $$x_n$$] đạt giá trị lớn nhất.*

Trong phần đầu của bài báo, chúng ta đã chỉ ra cách quy bài toán khẩu phần rẻ nhất trong trường hợp hai sản phẩm về bài toán hình học dựng đường thẳng tựa của tập hợp các điểm chấp nhận được theo một phương cho trước. Dĩ nhiên, cách giải thích như vậy cũng áp dụng được cho mọi bài toán quy hoạch tuyến tính có hai ẩn số trong các bất đẳng thức. Thuộc vào loại này có các bài toán «về xe đạp», «về mỏ đá» đã nêu trong phần đầu, cũng như bài toán lựa chọn công nghệ khi có hai công nghệ khả dĩ.

Ta hãy chỉ ra cách nhận được sự diễn giải hình học tương tự cho các bài toán quy hoạch tuyến tính có ba ẩn số.

Xét bài toán lựa chọn công nghệ. Ta coi rằng có ba công nghệ khác nhau để lựa chọn. Bài toán của chúng ta là trong số các bộ số $$(x_1, x_2, x_3)$$ thỏa mãn hệ bất đẳng thức tuyến tính

$$\begin{cases} x_1 \geqslant 0, \quad x_2 \geqslant 0, \quad x_3 \geqslant 0, \\ a_{11}x_1 + a_{12}x_2 + a_{13}x_3 \leqslant p_1, \\ \dots \\ a_{n1}x_1 + a_{n2}x_2 + a_{n3}x_3 \leqslant p_n, \end{cases} \qquad (2)$$

tìm những bộ số sao cho hàm tuyến tính $$f(x) = x_1 + x_2 + x_3$$ đạt giá trị lớn nhất.

Ta sẽ coi tất cả các số $$p_1, \dots, p_n, a_{11}, \dots, a_{n1}, a_{12}, \dots, a_{n2}, a_{13}, \dots, a_{n3}$$ đều dương.

Mỗi bộ ba số thực $$(x_1, x_2, x_3)$$ có thể được biểu diễn bằng một điểm trong không gian ba chiều. Các điểm $$(x_1, x_2, x_3)$$ có $$x_1 = 0$$ nằm trong mặt phẳng của hai trục $$Ox_2$$ và $$Ox_3$$. Mặt phẳng này chia toàn bộ không gian thành hai phần. Mỗi phần cùng với chính mặt phẳng đó được gọi là một nửa không gian. Một trong hai nửa không gian (trên Hình 1 là phần nằm bên phải mặt phẳng $$x_2Ox_3$$) gồm các điểm có $$x_1 \geqslant 0$$, phần kia gồm các điểm có $$x_1 \leqslant 0$$. Các điểm thỏa mãn bất đẳng thức $$x_2 \geqslant 0$$ tạo thành nửa không gian nằm «phía sau» mặt phẳng $$x_1Ox_3$$, còn các điểm thỏa mãn bất đẳng thức $$x_3 \geqslant 0$$ tạo thành nửa không gian nằm phía trên mặt phẳng $$x_1Ox_2$$. Như vậy, các điểm $$(x_1, x_2, x_3)$$ đồng thời thỏa mãn cả ba bất đẳng thức $$x_1 \geqslant 0, x_2 \geqslant 0, x_3 \geqslant 0$$ nằm trong giao của ba nửa không gian vừa mô tả, tức là trong góc phần tám dương («1/8 phần») của không gian (xem Hình 1).

![Hình 1. Góc phần tám dương trong không gian ba chiều.](/public/kvant/1971-04/figures/scan-0003.jpg)

![Hình 2. Tứ diện không đều OP1Q1S1.](/public/kvant/1971-04/figures/scan-0003.jpg)

Các điểm $$(x_1, x_2, x_3)$$ có

$$a_{11}x_1 + a_{12}x_2 + a_{13}x_3 = p_1$$

tạo thành một mặt phẳng đi qua các điểm $$P_1 = \left(\dfrac{p_1}{a_{11}}, 0, 0\right)$$ trên trục $$Ox_1$$, $$Q_1 = \left(0, \dfrac{p_1}{a_{12}}, 0\right)$$ trên trục $$Ox_2$$ và $$S_1 = \left(0, 0, \dfrac{p_1}{a_{13}}\right)$$ trên trục $$Ox_3$$. Các điểm thỏa mãn

$$a_{11}x_1 + a_{12}x_2 + a_{13}x_3 \leqslant p_1 \qquad (3)$$

nằm trong một trong hai nửa không gian do mặt phẳng đó chia ra. Vì $$p_1 > 0$$ nên tọa độ của điểm $$O = (0, 0, 0)$$ thỏa mãn bất đẳng thức (3). Do đó ta phải chọn nửa không gian $$L_1$$ chứa điểm này. Các điểm $$(x_1, x_2, x_3)$$ có tọa độ thỏa mãn hệ bất đẳng thức

$$\begin{cases} x_1 \geqslant 0, \quad x_2 \geqslant 0, \quad x_3 \geqslant 0, \\ a_{11}x_1 + a_{12}x_2 + a_{13}x_3 \leqslant p_1 \end{cases}$$

nằm trong giao của nửa không gian $$L_1$$ với góc phần tám dương. Giao này là một tứ diện không đều $$OP_1Q_1S_1$$ (Hình 2).

Các điểm có tọa độ thỏa mãn bất đẳng thức $$a_{21}x_1 + a_{22}x_2 + a_{23}x_3 \leqslant p_2$$ nằm trong nửa không gian $$L_2$$ chứa điểm $$O$$ và bị giới hạn bởi mặt phẳng đi qua các điểm

$$P_2 = \left(\dfrac{p_2}{a_{21}}, 0, 0\right),$$

$$Q_2 = \left(0, \dfrac{p_2}{a_{22}}, 0\right),$$

$$S_2 = \left(0, 0, \dfrac{p_2}{a_{23}}\right).$$

Tập nghiệm của hệ bất đẳng thức

$$\begin{cases} x_1 \geqslant 0, \quad x_2 \geqslant 0, \quad x_3 \geqslant 0, \\ a_{11}x_1 + a_{12}x_2 + a_{13}x_3 \leqslant p_1, \\ a_{21}x_1 + a_{22}x_2 + a_{23}x_3 \leqslant p_2 \end{cases} \qquad (4)$$

là giao của tứ diện $$OP_1Q_1S_1$$ với nửa không gian $$L_2$$, hay nói cách khác, giao của hai tứ diện $$OP_1Q_1S_1$$ [nguyên bản in nhầm là $$O_1P_1Q_1S_1$$] và $$OP_2Q_2S_2$$. Có thể xảy ra các trường hợp sau:

a) Cả ba điểm $$P_2, Q_2, S_2$$ đều nằm ngoài tứ diện $$OP_1Q_1S_1$$ (điều này có nghĩa là $$\dfrac{p_1}{a_{11}} \leqslant \dfrac{p_2}{a_{21}}, \dfrac{p_1}{a_{12}} \leqslant \dfrac{p_2}{a_{22}}, \dfrac{p_1}{a_{13}} \leqslant \dfrac{p_2}{a_{23}}$$). Khi đó giao của hai tứ diện $$OP_1Q_1S_1$$ và $$OP_2Q_2S_2$$ trùng với tứ diện $$OP_1Q_1S_1$$ (Hình 3, *a*).

b) Một số trong các điểm $$P_2, Q_2, S_2$$ nằm bên trong, còn một số nằm bên ngoài tứ diện $$OP_1Q_1S_1$$ (điều này có nghĩa là trong số ba hiệu $$\dfrac{p_1}{a_{11}} - \dfrac{p_2}{a_{21}}, \dfrac{p_1}{a_{12}} - \dfrac{p_2}{a_{22}}, \dfrac{p_1}{a_{13}} - \dfrac{p_2}{a_{23}}$$ có ít nhất một số dương và một số âm). Khi đó mặt phẳng $$P_2Q_2S_2$$ «cắt cụt một góc» của tứ diện $$OP_1Q_1S_1$$; giao của hai tứ diện $$OP_1Q_1S_1$$ và $$OP_2Q_2S_2$$ sẽ là một đa diện có sáu đỉnh (trên Hình 3, *b* là đa diện $$OP_2Q_2D_1D_2S_1$$).

c) Cả ba điểm $$P_2, Q_2, S_2$$ đều nằm bên trong tứ diện $$OP_1Q_1S_1$$, tức là

$$\dfrac{p_1}{a_{11}} \geqslant \dfrac{p_2}{a_{21}}, \quad \dfrac{p_1}{a_{12}} \geqslant \dfrac{p_2}{a_{22}}, \quad \dfrac{p_1}{a_{13}} \geqslant \dfrac{p_2}{a_{23}}$$

[nguyên bản in nhầm mẫu số cuối thành $$a_{32}$$]. Trong trường hợp này giao của hai tứ diện $$OP_1Q_1S_1$$ và $$OP_2Q_2S_2$$ trùng với $$OP_2Q_2S_2$$.

![Hình 3, a. Giao của hai tứ diện khi P2, Q2, S2 nằm ngoài OP1Q1S1.](/public/kvant/1971-04/figures/scan-0004.jpg)

![Hình 3, b. Mặt phẳng P2Q2S2 cắt cụt một góc của tứ diện OP1Q1S1 tạo thành đa diện sáu đỉnh OP2Q2D1D2S1.](/public/kvant/1971-04/figures/scan-0004.jpg)

Khi bổ sung lần lượt các bất đẳng thức tiếp theo của hệ (2) vào hệ (4), ta sẽ thấy mỗi bất đẳng thức sau hoặc không làm thay đổi tập nghiệm của hệ các bất đẳng thức trước đó (như ở trường hợp a)), hoặc mặt phẳng mới dựng sẽ «cắt bớt» một phần của đa diện tương ứng với tập nghiệm của hệ trước đó (như ở các trường hợp b) và c)).

Cũng giống như trên mặt phẳng, một tập điểm trong không gian được gọi là *lồi* nếu cùng với bất kỳ hai điểm nào của nó, nó chứa toàn bộ đoạn thẳng nối hai điểm đó. Vì nửa không gian là tập lồi và phần chung của các tập lồi hiển nhiên cũng là tập lồi, nên tập hợp các điểm tương ứng với các nghiệm của hệ (2) là một đa diện lồi $$A$$. Một trong các đỉnh của đa diện này chắc chắn là điểm $$O$$, còn các cạnh xuất phát từ đỉnh đó sẽ là một số đoạn thẳng nằm trên các trục tọa độ. Nhận thấy rằng, khác với trường hợp gặp phải khi giải bài toán «về thức ăn cho gà con», ở đây tập hợp các điểm chấp nhận được là bị chặn.

Ta gọi một mặt phẳng là *mặt phẳng tựa* của một tập lồi trong không gian nếu tập hợp đó nằm hoàn toàn trong một trong hai nửa không gian do mặt phẳng ấy chia ra, đồng thời có ít nhất một điểm của tập hợp nằm trên mặt phẳng đó.

Xét họ các mặt phẳng song song

$$x_1 + x_2 + x_3 = K. \qquad (5)$$

Khi $$K < 0$$, các mặt phẳng này không cắt góc phần tám dương và do đó không cắt đa diện $$A$$. Mặt phẳng

$$x_1 + x_2 + x_3 = 0$$

là mặt phẳng tựa của đa diện $$A$$ và giao với nó tại điểm duy nhất $$(0, 0, 0)$$. Toàn bộ đa diện $$A$$ nằm trong nửa không gian $$x_1 + x_2 + x_3 \geqslant 0$$. Điểm $$(0, 0, 0)$$ ứng với *giá trị nhỏ nhất* của hàm tuyến tính $$f(x) = x_1 + x_2 + x_3$$ xét trên đa diện $$A$$. Khi tiếp tục tăng $$K$$, mặt phẳng $$x_1 + x_2 + x_3 = K$$ sẽ cắt đa diện $$A$$ theo một đa giác.

Sẽ tồn tại một giá trị (Hình 4) $$K = K_0$$ sao cho mặt phẳng $$x_1 + x_2 + x_3 = K_0$$ một lần nữa là mặt phẳng tựa của đa diện $$A$$, nhưng lúc này đa diện nằm trong nửa không gian $$x_1 + x_2 + x_3 \leqslant K_0$$.

Rõ ràng hàm tuyến tính $$f(x) = x_1 + x_2 + x_3$$ đạt giá trị lớn nhất trên đa diện $$A$$ tại mọi điểm thuộc giao của đa diện $$A$$ với mặt phẳng $$x_1 + x_2 + x_3 = K_0$$. Như ta thấy, trong họ các mặt phẳng song song cho bởi phương trình (5), tồn tại hai mặt phẳng tựa của đa diện $$A$$: một mặt ứng với giá trị nhỏ nhất, mặt kia ứng với giá trị lớn nhất cần tìm của hàm $$x_1 + x_2 + x_3$$ trên $$A$$. Giao của một đa diện lồi với mặt phẳng tựa có thể chỉ gồm một đỉnh duy nhất của đa diện, hoặc gồm các điểm của một cạnh nào đó của đa diện, hoặc gồm các điểm của một mặt nào đó của đa diện. Cả ba trường hợp này đều có thể xảy ra trong tình huống của chúng ta.

![Hình 4. Mặt phẳng tựa x1 + x2 + x3 = K0 ứng với giá trị lớn nhất trên đa diện A.](/public/kvant/1971-04/figures/scan-0005.jpg)

Các mặt của đa diện $$A$$ nằm trên các mặt phẳng

$$\begin{aligned} x_i &= 0 \quad (i = 1, 2, 3), \\ a_{j1}x_1 + a_{j2}x_2 + a_{j3}x_3 &= p_j \quad (j = 1, \dots, n), \end{aligned} \qquad (6)$$

tuy nhiên không nhất thiết phải trên tất cả các mặt phẳng đó. Mỗi cạnh nằm trên giao tuyến của hai trong số các mặt phẳng này, còn mỗi đỉnh nằm trên giao điểm của một số (ba hoặc nhiều hơn) mặt phẳng. Ngay cả khi tại một đỉnh có nhiều hơn ba mặt phẳng giao nhau, ta vẫn có thể chọn ra ba mặt phẳng trong số đó sao cho giao của chúng chỉ gồm duy nhất đỉnh ấy. Tọa độ giao điểm của ba mặt phẳng có thể tìm được bằng cách giải hệ phương trình xác định ba mặt phẳng đó.

Vậy, ta có thể tìm các đỉnh của đa diện $$A$$ như sau: lập mọi bộ ba phương trình có thể từ $$(n + 3)$$ phương trình (6). (Số bộ ba như vậy bằng $$\dfrac{(n + 3)(n + 2)(n + 1)}{6}$$.) Mỗi bộ ba có thể xem là một hệ ba phương trình tuyến tính ba ẩn. Nếu nghiệm $$(x_1, x_2, x_3)$$ của hệ này tồn tại và duy nhất, thì cần kiểm tra xem các số $$x_1, x_2, x_3$$ có thỏa mãn $$n$$ bất đẳng thức còn lại của hệ (2) hay không. Nếu các bất đẳng thức đó được thỏa mãn, thì điểm $$(x_1, x_2, x_3)$$ là một đỉnh của đa diện $$A$$. Sau đó, để giải bài toán quy hoạch tuyến tính, chỉ cần so sánh các giá trị của hàm $$f(x) = x_1 + x_2 + x_3$$ tại tất cả các đỉnh tìm được và chọn ra những đỉnh mà tại đó giá trị này lớn nhất. Quy trình như vậy đòi hỏi khối lượng tính toán khá lớn, nhất là khi $$n$$ đủ lớn.

Trên thực tế, nghiệm của đa số các hệ sẽ không phải là đỉnh của đa diện $$A$$, và ngoài ra, để giải bài toán quy hoạch tuyến tính cũng không nhất thiết phải biết mọi đỉnh của đa diện. Vì vậy trong thực hành giải các bài toán quy hoạch tuyến tính người ta không dùng phép vét cạn trực tiếp này.

Phương pháp phổ biến nhất và hết sức tiết kiệm để giải các bài toán quy hoạch tuyến tính do hai nhà toán học người Mỹ J. von Neumann và G. Dantzig nghĩ ra năm 1947 (lúc đó họ chưa biết tới các công trình của L. V. Kantorovich và đã độc lập tìm đến phương pháp quy hoạch tuyến tính). Họ gọi phương pháp của mình là *phương pháp đơn hình*. Bây giờ chúng ta sẽ mô tả ý tưởng hình học của phương pháp đơn hình áp dụng cho bài toán ba chiều của mình. Trên thực tế, khi áp dụng phương pháp đơn hình người ta biến đổi bài toán bằng cách đưa thêm một số ẩn số phụ, giúp đơn giản hóa quy trình giải về mặt đại số. Tuy nhiên để giữ tính trực quan hình học, ta sẽ không làm điều đó ở đây.

Vậy ta bắt đầu từ đỉnh

$$O = (0, 0, 0),$$

đỉnh mà ta chắc chắn là có tồn tại, và xét các cạnh của đa diện $$A$$ xuất phát từ đỉnh này. Gọi $$P$$ là đầu mút kia của một trong các cạnh đó. Giá trị của hàm

$$f(x) = x_1 + x_2 + x_3$$

tại điểm $$P$$ lớn hơn tại $$O$$. Bây giờ xét tất cả các cạnh của đa diện $$A$$ xuất phát từ điểm $$P$$. Khi đi dọc từ $$P$$ theo một số cạnh trong đó, giá trị của hàm $$x_1 + x_2 + x_3$$ có thể giảm hoặc giữ nguyên không đổi. Ta lập tức loại bỏ các cạnh này và chọn một trong các cạnh mà khi đi dọc theo đó giá trị của hàm $$x_1 + x_2 + x_3$$ tăng. Gọi $$P'$$ là đầu mút kia của cạnh này. Giá trị của hàm $$x_1 + x_2 + x_3$$ tại đỉnh $$P'$$ lớn hơn tại đỉnh $$P$$. Xét tiếp tất cả các cạnh xuất phát từ điểm $$P'$$ và chọn một cạnh $$P'P''$$ nào đó sao cho khi đi dọc theo nó hàm $$x_1 + x_2 + x_3$$ tăng, v.v.

Ở mỗi bước, ta sẽ nhận được một đỉnh của đa diện $$A$$ mà tại đó giá trị của hàm $$x_1 + x_2 + x_3$$ lớn hơn tại các đỉnh trước đó. Cuối cùng ta sẽ đi tới một đỉnh

$$M = (x_1^0, x_2^0, x_3^0)$$

sao cho khi đi dọc theo bất kỳ cạnh nào xuất phát từ đỉnh này, giá trị của hàm $$x_1 + x_2 + x_3$$ đều không tăng. Điều đó có nghĩa là mặt phẳng

$$x_1 + x_2 + x_3 = x_1^0 + x_2^0 + x_3^0$$

là mặt phẳng tựa của đa diện $$A$$ và $$M$$ là một trong các nghiệm của bài toán quy hoạch tuyến tính. Để tìm các nghiệm khác, cần tìm những cạnh xuất phát từ $$M$$ mà khi đi dọc theo đó giá trị của hàm $$x_1 + x_2 + x_3$$ không đổi.

Nếu không có cạnh nào như vậy, thì $$M$$ là nghiệm duy nhất của bài toán.

Nếu có đúng một cạnh như vậy, thì các nghiệm của bài toán là mọi điểm trên cạnh đó. Nếu có hai cạnh, thì nghiệm là mọi điểm của mặt chứa hai cạnh đó.

Thông thường nhất, từ mỗi đỉnh của đa diện $$A$$ có ba cạnh xuất phát. Trong trường hợp này, ở mỗi bước của quá trình chỉ phải kiểm tra có hai cạnh (vì cạnh chứa đỉnh trước đó có thể loại bỏ ngay). Nếu dọc theo cả hai cạnh này hàm $$x_1 + x_2 + x_3$$ đều tăng, thì nên tìm đầu mút của cả hai cạnh, so sánh giá trị của hàm tại hai đỉnh thu được và chọn đỉnh cho giá trị lớn hơn. Nếu từ một đỉnh có nhiều cạnh hơn mà dọc theo đó hàm $$x_1 + x_2 + x_3$$ tăng, có thể chọn cạnh tạo góc nhọn lớn nhất với các mặt phẳng $$x_1 + x_2 + x_3 = K$$, tức là cạnh mà dọc theo nó hàm $$x_1 + x_2 + x_3$$ «tăng nhanh nhất». Cách này có thể tiết kiệm hơn về mặt tính toán, vì không đòi hỏi phải tìm trước đầu mút của mọi cạnh xuất phát từ đỉnh đang xét.

Tất cả các khái niệm hình học tỏ ra hữu ích khi xét các bài toán quy hoạch tuyến tính hai và ba biến (đường thẳng, mặt phẳng, tính song song, tập lồi, đường thẳng tựa, mặt phẳng tựa, v.v.) đều có thể được phát biểu thuần túy về mặt đại số bằng ngôn ngữ phương trình và bất đẳng thức. Khi dùng ngôn ngữ này, khác với ngôn ngữ hình học, thông thường không có sự khác biệt bản chất nào giữa các trường hợp hai, ba và nhiều biến hơn, và các định nghĩa tương ứng được chuyển tương tự sang trường hợp tổng quát.

Mặt khác, giá trị của ngôn ngữ hình học nằm ở chỗ trực giác có thể gợi ý một số phép dựng và thủ thuật giải bài toán mà khó có thể nghĩ ra nếu chỉ dùng ngôn ngữ đại số. Phương pháp đơn hình là một ví dụ hay về thủ thuật như vậy. Chính vì thế, việc đưa ngôn ngữ hình học vào ngay cả trong trường hợp số biến tùy ý cũng tỏ ra rất hữu ích.

### Bài tập

1. Chứng minh rằng nếu các mặt phẳng $$x_1 + x_2 + x_3 = K$$ song song với một mặt nào đó của đa diện $$A$$, thì mặt phẳng $$x_1 + x_2 + x_3 = K_0$$ trùng với mặt phẳng chứa mặt đó.
2. Có đúng không nếu các mặt phẳng $$x_1 + x_2 + x_3 = K$$ song song với một cạnh nào đó của đa diện $$A$$, thì mặt phẳng $$x_1 + x_2 + x_3 = K_0$$ đi qua cạnh đó?
3. a) Giả sử trong bài toán lựa chọn công nghệ với các ràng buộc cũ về nguồn lực, ta đặt nhiệm vụ cực đại hóa không phải sản lượng mà là lợi nhuận, tức là hiệu giữa giá trị sản phẩm sản xuất ra và chi phí cho các nguồn lực đã dùng trong sản xuất, biết rằng giá một đơn vị sản phẩm là $$q$$ rúp, còn chi phí khi sử dụng một đơn vị nguồn lực thứ $$j$$ là $$q_j$$ rúp ($$j = 1, \dots, m$$).
   b) Giả sử trong bài toán lựa chọn công nghệ, ta yêu cầu sản lượng không ít hơn $$S$$ đơn vị đồng thời chi phí phải nhỏ nhất.
   Hãy phát biểu mỗi bài toán trên dưới dạng bài toán quy hoạch tuyến tính. Chứng minh rằng tồn tại đúng một giá trị $$S$$ sao cho các nghiệm của bài toán b) trùng với các nghiệm của bài toán a).

### Tài liệu tham khảo

- A. S. Solodovnikov, *Nhập môn đại số tuyến tính và quy hoạch tuyến tính*, Moskva, NXB «Prosveshchenie», 1966.

[^1]: Xem «Kvant» số 3 năm 1971.

## Tính do dự dẫn đến đâu? {#bai-2}

*Bài toán ngắn · Kvant 1971, Số 4 · tr. 7 · Toán học*

Nhà của Petya, sân vận động, nhà của Lyusya và cửa hàng nằm tại bốn đỉnh của một hình vuông cạnh $$1\text{ km}$$.

Petya rời nhà đi tới sân vận động — buổi tối đội bóng đá của trường tập trung ở đó. Nhưng mới đi được nửa đường tới sân vận động, Petya sực nhớ ra mình được mời dự sinh nhật cô bạn cùng lớp Lyusya. Petya quyết định không đi sân vận động nữa mà rẽ về phía nhà Lyusya. Đi được nửa đường tới nhà Lyusya, Petya lại nghĩ đi sinh nhật không có quà thì bất tiện quá nên quay sang cửa hàng. Tuy nhiên, đi được nửa đường tới cửa hàng, Petya lại cho rằng không nên bỏ buổi tập nên quay lại hướng sân vận động. Thế nhưng, đi được nửa đường tới sân vận động, Petya nghĩ Lyusya sẽ rất giận nếu cậu không đến, nên lại rẽ về phía nhà Lyusya, và cứ như vậy mãi.

Hãy tìm tam giác mà cuối cùng Petya hay do dự sẽ đi quanh gần nó (phần đầu đường đi của Petya được vẽ trên hình).

![Hình minh họa. Sơ đồ khởi đầu đường đi của Petya giữa nhà (П), sân vận động (C), nhà Lyusya (Л) và cửa hàng (M).](/public/kvant/1971-04/figures/scan-0007.jpg)

## Định luật Ohm {#bai-3}

*Ya. A. Smorodinsky · Kvant 1971, Số 4 · tr. 8–13 · Vật lý*

### Đơn giản khi mới nhìn

Thông thường người ta phát biểu định luật Ohm như sau. Xét một dây dẫn có dòng điện chạy qua (Hình 1). Giả sử hai đầu của nó được đặt một hiệu điện thế $$V_A - V_B$$, trong đó $$V_A > V_B$$. Khi đó cường độ dòng điện chạy qua dây dẫn được xác định bởi công thức

$$I = \dfrac{V_A - V_B}{R},$$

trong đó $$R$$ là điện trở của dây dẫn. Ngoài ra, người ta còn thêm rằng nếu dây dẫn có tiết diện không đổi $$S$$ và đồng chất suốt chiều dài $$l$$, thì $$R = \dfrac{1}{\sigma}\dfrac{l}{S}$$, trong đó $$\sigma$$ gọi là độ dẫn điện riêng (điện dẫn suất), còn $$\dfrac{1}{\sigma} = \rho$$ là điện trở suất.

![Hình 1. Đoạn dây dẫn với hiệu điện thế VA - VB và dòng điện I.](/public/kvant/1971-04/figures/scan-0008.jpg)

Đồ thị sự phụ thuộc của cường độ dòng điện vào hiệu điện thế đặt vào có dạng một đường thẳng (Hình 2).

Định luật Ohm trông rất đơn giản và hiển nhiên. Rõ ràng hiệu điện thế càng lớn thì dòng điện càng mạnh. Nhưng tại sao giữa hai đại lượng này lại tồn tại sự tỉ lệ đơn giản như thế, tại sao đại lượng $$R$$ bản thân nó không thay đổi khi dòng điện tăng? Thực nghiệm cho thấy định luật Ohm đúng đối với cả những dòng điện rất nhỏ lẫn những dòng điện rất lớn trong kim loại. Người ta từng đặt vào dây kim loại một hiệu điện thế lớn đến mức trên chiều dài $$1\text{ cm}$$ điện thế thay đổi tới một triệu vôn. Vậy mà dòng điện vẫn có thể tính theo định luật Ohm. Đúng là trong những thí nghiệm như vậy thực tế có quan sát thấy những sai lệch rất nhỏ so với định luật này, nhưng hoàn toàn có thể giải thích được chúng do dây dẫn, bất chấp mọi biện pháp đề phòng, vẫn bị nóng lên làm điện trở thay đổi theo nhiệt độ. Định luật thoạt nhìn đơn giản ấy lại gợi ra những câu hỏi thú vị.

![Hình 2. Đồ thị phụ thuộc cường độ dòng điện I vào hiệu điện thế ΔV = VA - VB (tg α = 1/R).](/public/kvant/1971-04/figures/scan-0009.jpg)

Dòng điện chạy theo chiều nào?

Tại sao dòng điện chảy về phía điện thế giảm mà không chảy về phía điện thế tăng? Hãy lấy một cục pin và nối kín nó qua một điện trở nào đó, chẳng hạn mắc một bóng đèn. Theo định luật Ohm, trong mạch sẽ có dòng điện chạy từ cực dương của pin qua bóng đèn về cực âm, làm giảm hiệu điện thế giữa hai cực — hiệu điện thế này tất nhiên sẽ được pin khôi phục lại, nhưng để làm điều đó pin luôn phải tiêu tốn năng lượng (ta sẽ còn nói lại điều này ở sau).

Chuyện gì sẽ xảy ra nếu dòng điện chạy theo chiều ngược lại? Điện tích trên các cực sẽ tăng lên và tăng mãi không ngừng mà không tốn bất kỳ công nào.

Hãy hình dung rằng vì một lý do nào đó trong một miếng kim loại xuất hiện một hiệu điện thế — ở vùng này có điện tích dương, ở vùng kia có điện tích âm. Theo định luật Ohm, dòng điện sẽ chạy từ vùng tích điện dương sang vùng tích điện âm. Khi đó độ lớn điện tích ở cả hai vùng đều giảm và hiệu điện thế biến mất. Trong kim loại thiết lập trạng thái cân bằng điện. Nếu dòng điện chạy theo chiều ngược lại, điện tích dương sẽ tăng mãi, điện tích âm cũng tăng (về độ lớn) mãi, và sẽ chẳng có trạng thái cân bằng nào xảy ra. Nhưng từ kinh nghiệm chúng ta biết rõ rằng trong tự nhiên mọi sự lệch khỏi cân bằng đều có xu hướng tự tiêu tán và mọi hiện tượng đều diễn ra sao cho nếu ta không cung cấp năng lượng từ bên ngoài thì hệ sẽ tiến về trạng thái mà ta coi là cân bằng.

Vì thế định luật Ohm là định luật chỉ ra cách thức hệ tiến về trạng thái cân bằng.

Người ta còn có thể hỏi: trạng thái cân bằng được thiết lập nhanh đến mức nào? Rõ ràng khi trong mạch có pin và các điện trở thì dòng điện qua điện trở sẽ chạy chừng nào pin còn làm việc. Nhưng sau khi đóng mạch bao lâu thì dòng điện ngừng biến đổi? Sau khi ngắt mạch bao lâu thì dòng điện ngừng chạy trong mạch? Ta hãy xét một bài toán hết sức đơn giản.

Xét chẳng hạn hai quả cầu kim loại. Quả cầu đỏ tích điện dương $$Q$$, còn quả cầu xanh tích điện âm cùng độ lớn (Hình 3). Nối chúng (vào thời điểm $$t = 0$$) bằng một dây dẫn có điện trở $$R$$.

![Hình 3. Hai quả cầu kim loại tích điện +Q và -Q nối bằng dây dẫn có điện trở R.](/public/kvant/1971-04/figures/scan-0009.jpg)

Ta biết rằng điện thế của quả cầu tỉ lệ với điện tích trên nó. Nếu hai quả cầu giống nhau, có thể coi rằng

$$V = \dfrac{1}{C} Q.$$

Ở đây $$C$$ là điện dung của quả cầu.

Dòng điện trong dây dẫn tại thời điểm $$t = 0$$ sẽ chạy theo chiều mũi tên. Cường độ của dòng điện này là

$$I = \dfrac{1}{C} \dfrac{Q - (-Q)}{R} = \dfrac{2Q}{CR}.$$

Bây giờ ta phải tính đến việc sau khi nối hai quả cầu bằng dây dẫn, điện tích của quả cầu đỏ bắt đầu giảm đi và trong khoảng thời gian nhỏ $$\Delta t$$ đã biến thiên một lượng

$$\Delta Q = -I \Delta t = -\dfrac{2Q}{CR} \Delta t = -\dfrac{2\Delta t}{CR} Q.$$

Độ giảm của điện tích hóa ra tỉ lệ với chính điện tích đó. Điều này có nghĩa là sự phụ thuộc của điện tích vào thời gian được biểu diễn bằng hàm mũ[^2].

Biết tính chất của hàm mũ, ta có thể viết rằng độ lớn điện tích biến thiên như sau:

$$Q(t) = Q e^{-\frac{2t}{CR}}.$$[^3]

Như vậy, sự giảm điện tích sẽ diễn ra theo quy luật hàm mũ. Nói một cách chặt chẽ, điện tích chỉ biến mất hoàn toàn sau một thời gian vô cùng lớn, nhưng trên thực tế chúng trở nên không đáng kể rất nhanh.

Thông thường người ta gọi *thời gian thiết lập cân bằng* là khoảng thời gian để điện tích trên các quả cầu (và do đó cả dòng điện trong mạch) giảm đi $$e$$ lần. Với ví dụ của chúng ta, thời gian này bằng $$\dfrac{CR}{2}$$.

### Lịch sử phát hiện

Ngay cả ngày nay chúng ta vẫn xếp định luật Ohm vào hàng những định luật quan trọng nhất của vật lý học. Khi Georg Simon Ohm (1787–1854) công bố định luật này, người ta đơn giản là không tin ông. Công trình chính của Ohm xuất bản tại Berlin năm 1827 [nguyên bản in nhầm là 1927] có nhan đề «Mạch điện galvanic được nghiên cứu bằng toán học bởi tiến sĩ G. S. Ohm». Nhưng những nghiên cứu đầu tiên của ông bắt đầu sớm hơn, kết quả được công bố vào năm 1825. Để hiểu được việc giành sự công nhận cho các công trình này khó khăn đến mức nào, cần biết một nhà vật lý thực nghiệm cách đây 150 năm có trong tay những phương tiện gì.

Năm 1820, Ampère phát hiện ra rằng dòng điện làm lệch kim nam châm của la bàn. Về nguyên tắc, điều này cho phép đo «cường độ dòng điện» và hiểu rằng có sự khác biệt giữa cường độ dòng điện và điện áp. Vào thời đó người ta biết hai nguồn dòng điện: pin điện «cột Volta» (do A. Volta phát minh năm 1799) và pin nhiệt điện do Seebeck phát minh năm 1821. Tuy nhiên không ai ngờ rằng có thể thiết lập các định luật toán học về hoạt động của pin. Các nhà vật lý ngạc nhiên trước sự thay đổi tác dụng của pin khi mắc các nguyên tố theo những cách khác nhau, nhưng không ai nhìn ra được các quy luật rõ ràng ở đây. Hơn nữa, các pin galvanic thời đó rất kém, điện áp ở hai đầu chúng thay đổi ngay trong khi làm thí nghiệm (pin bị «yếu dần»), làm rối tung kết quả đo. Ohm từ bỏ loại pin đó và tiến hành những thí nghiệm đầu tiên của mình bằng cách dùng pin nhiệt điện làm nguồn dòng — tuy cho dòng nhỏ hơn đáng kể nhưng lại ổn định. Hiệu điện thế của một pin nhiệt điện như vậy khoảng $$0{,}0045$$ vôn. Để đo cường độ dòng điện lấy từ pin nhiệt điện, Ohm đã nghĩ ra một phương pháp mới. Dây dẫn có dòng điện được đặt dọc theo phương của một kim nam châm treo tự do (tức là dọc theo đường kinh tuyến từ), và người ta đo góc cần xoắn sợi dây treo để kim không lệch khỏi phương đó. Góc xoắn của sợi dây treo đặc trưng cho cường độ dòng điện.

Công thức đầu tiên mà Ohm thu được có dạng

$$X = \dfrac{a}{b + x},$$

trong đó $$X$$ là đại lượng mô tả tác dụng của dòng điện lên kim nam châm, $$x$$ là chiều dài dây dẫn, còn các hằng số $$a$$ và $$b$$ phụ thuộc vào việc lấy pin nào và dây nối làm bằng chất gì.

Trước hết Ohm nhận thấy rằng đại lượng $$X$$ là như nhau trên mọi đoạn của dây dẫn. Đến đây mới có thể thử tìm quy luật xác định đại lượng này phụ thuộc vào cấu tạo của chính mạch điện.

Ohm đã tìm ra định luật này bằng cách chọn biểu thức đơn giản nhất mô tả được các kết quả thí nghiệm của ông. Dựa trên sự tương tự với dòng nhiệt hoặc dòng nước, ông đưa ra lý thuyết về định luật mình phát hiện và đưa vào vật lý học các khái niệm rõ ràng: điện trở, cường độ dòng điện và suất điện động (mà Ohm gọi là «độ giảm»). Áp dụng lý thuyết của mình trở lại cho pin galvanic, Ohm tìm được sự phụ thuộc của cường độ dòng điện vào số lượng pin $$m$$ và chiều dài dây dẫn $$x$$:

$$X = \dfrac{am}{bm + x}.$$

Ở đây trên tử số là đại lượng tỉ lệ với tổng suất điện động của các pin mắc nối tiếp, còn dưới mẫu số là đại lượng tỉ lệ với tổng điện trở của dây dẫn và các pin.

### Định luật Ohm cho mạch kín

Trên đây chúng ta đã nói về định luật Ohm cho một đoạn mạch riêng lẻ. Nhưng công thức này còn áp dụng được cho cả toàn mạch.

Công thức cho một mạch kín (không phân nhánh) thường được viết như sau:

$$\sum I r_k = \varepsilon,$$

trong đó dòng điện $$I$$ trên toàn mạch là như nhau, $$r_k$$ là điện trở của từng đoạn mạch, còn $$\varepsilon$$ được gọi là suất điện động. Xét trường hợp đơn giản nhất — một nguồn điện bất kỳ (loại nào không quan trọng, ta chỉ vẽ nó thành một hình chữ nhật) và một dây dẫn có điện trở $$R$$ nối hai cực của nó (Hình 4). Bản thân nguồn điện có một điện trở nào đó; ta ký hiệu nó là $$r$$. (Điện trở này gọi là điện trở trong.) Khi đó định luật Ohm được viết như sau:

$$IR + Ir = \varepsilon.$$

![Hình 4. Mạch điện kín gồm nguồn điện (điện trở trong r) và dây dẫn có điện trở R.](/public/kvant/1971-04/figures/scan-0011.jpg)

Ta hãy vẽ đồ thị biến thiên điện thế dọc theo mạch. Ta coi rằng khoảng cách từ $$a$$ đến $$f$$ (kích thước của nguồn) rất nhỏ so với chiều dài của mạch. Đó tất nhiên là sự đơn giản hóa không ảnh hưởng tới bản chất. Khi đó đồ thị biến thiên điện thế sẽ có dạng như Hình 5. Vì mạch kín nên một điểm bất kỳ (trên hình là điểm $$c$$) được đánh dấu hai lần.

![Hình 5. Đồ thị biến thiên điện thế V dọc theo mạch kín.](/public/kvant/1971-04/figures/scan-0011.jpg)

Tại nơi đặt nguồn điện xảy ra một bước nhảy đột ngột của hiệu điện thế — chính bước nhảy này xác định suất điện động trong mạch kín. Nếu chỉ quan tâm tới mạch ngoài, ta có thể viết lại công thức trên thành:

$$IR = \varepsilon - Ir.$$

Ta thấy rằng hiệu điện thế ở hai cực của nguồn điện nhỏ hơn suất điện động một lượng $$Ir$$.

Giờ hãy nhìn lại công thức của Ohm

$$X = \dfrac{am}{bm + x},$$

ta thấy Ohm đã hiểu sâu sắc vai trò của chính các pin galvanic trong mạch điện đến mức nào. Ông không chỉ thiết lập rằng suất điện động của bộ pin (gồm các pin mắc nối tiếp) tỉ lệ với số pin, mà còn đưa số lượng pin vào mẫu số của công thức. Điều đó nghĩa là ông đã hiểu rõ vai trò của điện trở trong của bộ pin (mà ngày nay với chúng ta là hiển nhiên), nó cũng tỉ lệ với số pin mắc nối tiếp.

### Định luật Ohm dạng địa phương

Ta hãy viết thêm một công thức nữa cho định luật Ohm. Để làm điều đó, ta dùng *mật độ dòng điện* — tỉ số giữa cường độ dòng điện chạy qua một diện tích rất nhỏ $$S$$ (đặt vuông góc với hướng dòng điện) và độ lớn của diện tích đó:

$$j = \dfrac{I}{S}.$$

Khi đó từ định luật Ohm suy ra rằng

$$j = \dfrac{V_A - V_B}{RS} = \sigma \dfrac{V_A - V_B}{l}.$$

Nếu hai điểm $$A$$ và $$B$$ nằm rất gần nhau, thì đại lượng

$$\dfrac{V_A - V_B}{l} = E$$

được gọi là cường độ điện trường. Cường độ điện trường $$E$$ là một vectơ hướng về phía điện thế giảm nhanh nhất. Vì $$j$$ cũng là một vectơ và hướng cùng chiều đó, nên ta có thể viết định luật Ohm dưới dạng vectơ:

$$\vec{j} = \sigma \vec{E}.$$

Dưới dạng này định luật Ohm có thể áp dụng cho bất kỳ vật nào tại bất kỳ điểm nào của nó. Trong biểu thức này không có bất kỳ kích thước hình học nào của vật, mà chỉ có độ dẫn điện riêng $$\sigma$$ được xác định bởi bản chất chất liệu tại chính nơi ta đo mật độ dòng điện. Ở dạng này định luật Ohm mang tính địa phương, tức là trong đó chỉ có các đại lượng gắn liền với một điểm được chọn (chứ không phải cả mạch điện như trong các công thức ta viết ở trên).

### Lý thuyết sơ cấp về công thức Ohm

Ngày nay chúng ta giải thích định luật Ohm rất đơn giản. Hạt tải điện trong kim loại là các electron, chuyển động dưới tác dụng của điện trường. Trong dây dẫn luôn có chuyển động nhiệt hỗn loạn. Dưới tác dụng của điện trường, một chuyển động có hướng được chồng lên trên đó. (Thông thường tốc độ của nó nhỏ hơn tốc độ nhiệt.)

Điện trường tác dụng lên electron một lực

$$\vec{F} = e\vec{E}.$$

Tại sao các electron lại không chuyển động nhanh dần đều? Bởi vì chúng va chạm với các nguyên tử và bị mất vận tốc. Điều này đã được giải thích chi tiết trong bài báo của D. A. Frank-Kamenetsky (xem «Kvant» số 9 năm 1970).

Electron chỉ tích lũy thêm vận tốc trong một khoảng thời gian ngắn $$\tau$$ khi nó chuyển động gần như tự do giữa hai lần va chạm liên tiếp; khoảng thời gian này gọi là «thời gian tự do trung bình». Trong thời gian $$\tau$$, electron thu được vận tốc phụ thêm bằng tích của gia tốc $$\dfrac{e}{m}\vec{E}$$ với $$\tau$$:

$$\vec{u} = \dfrac{e}{m}\vec{E}\tau.$$

Nếu ký hiệu số electron («electron tự do», tức là những electron không bị «gắn chặt» vào nguyên tử) trong một đơn vị thể tích là $$N$$, thì qua $$1\text{ cm}^2$$ sẽ có dòng điện bằng điện tích của electron nhân với số electron đi qua $$1\text{ cm}^2$$ trong $$1$$ giây:

$$\vec{j} = \dfrac{1}{2} \dfrac{e^2}{m} N\tau \vec{E}.$$

Trong công thức này, thay vì vận tốc $$u$$ chúng ta đã viết một nửa của nó. Đó đơn giản là trung bình cộng giữa giá trị đầu và giá trị cuối của vận tốc giữa hai lần va chạm.

Từ đây có thể viết biểu thức của độ dẫn điện riêng (như hệ số tỉ lệ giữa $$\vec{j}$$ và $$\vec{E}$$):

$$\sigma = \dfrac{1}{2} \dfrac{e^2 N \tau}{m}.$$[^4]

### Nhiệt Joule và công của nguồn điện

Như vậy, đằng sau công thức đơn giản của định luật Ohm ẩn chứa nhiều hiện tượng phức tạp. Khi có dòng điện chạy qua, các electron luôn nhận năng lượng từ điện trường và luôn mất năng lượng đó khi va chạm với các nguyên tử. Kết quả là, như mọi người đều biết rõ, nhiệt lượng được tỏa ra (ví dụ như bếp điện nóng lên, do dây dẫn của nó có điện trở lớn).

Nhiệt lượng tỏa ra trên một đoạn dây dẫn có điện trở được xác định bởi công thức Joule–Lenz:

$$Q = \dfrac{1}{J} I^2 R,$$

trong đó $$J$$ là đương lượng cơ học của nhiệt:

$$J = 4{,}184 \dfrac{\text{J}}{\text{kg}\cdot\text{cal}}$$

[nguyên bản ghi $$\text{дж}/(\text{кг}\cdot\text{кал})$$, tức $$\text{kJ/kcal}$$ theo đơn vị hiện nay].

Vậy nhiệt lượng đó tỏa ra nhờ nguồn năng lượng nào? Đáp án: chính nguồn điện thực hiện công đó khi duy trì hiệu điện thế ở hai cực của mình.

Quay lại công thức Ohm cho mạch kín, có thể nói rằng năng lượng tỏa ra dưới dạng nhiệt trong toàn mạch, kể cả phần bên trong của chính nguồn điện, bằng $$EI$$, tức là tích của suất điện động với cường độ dòng điện:

$$I^2(R + r) = EI.$$

Công do nguồn điện thực hiện được lấy từ năng lượng hóa học (trong pin) hoặc cơ năng (trong máy phát điện). Công thức cuối cùng biểu diễn định luật bảo toàn năng lượng cho mạch điện gồm một nguồn điện nối kín với một điện trở nào đó.

Công thức định luật Ohm cho phép tính toán mọi mạch điện một chiều bất kỳ, và dưới dạng biến đổi một chút còn có thể mở rộng cho dòng điện xoay chiều.

### Bài tập

1. Tìm quy luật biến thiên theo thời gian của điện thế hai quả cầu tương tự như Hình 3, nếu điện tích của một quả là $$Q = 0{,}01\text{ C}$$, quả kia là $$0{,}02\text{ C}$$. Lấy tích $$CR = 10^{-12}\text{ s}$$.
2. Sau bao lâu thì hiệu điện tích giữa hai quả cầu giảm đi $$20$$ lần?

[^2]: Về hàm mũ đã trình bày trong «Kvant» số 1 năm nay. Chỉ có điều ở đó $$\alpha$$ được chọn bằng $$1$$.
[^3]: Ta kiểm tra công thức cuối cùng. Xét hai thời điểm $$t$$ và $$t + \Delta t$$: $$Q(t + \Delta t) = Q e^{-\frac{2}{CR}(t + \Delta t)}$$, $$Q(t) = Q e^{-\frac{2}{CR}t}$$. Hiệu hai giá trị này có thể tính được (khi $$\Delta t$$ nhỏ). Nhận thấy rằng ta đang xét sự biến thiên của hàm $$e^x$$, trong đó $$x$$ biến thiên từ $$\left(-\dfrac{2}{CR}t\right)$$ đến $$\left[-\dfrac{2}{CR}(t + \Delta t)\right]$$, tức là một lượng $$\Delta x = -\dfrac{2}{CR}\Delta t$$. Như vậy $$\Delta Q = -\dfrac{2}{CR}\Delta t \cdot Q$$, vì tốc độ biến thiên của hàm mũ tỉ lệ với chính nó.
[^4]: Đôi khi công thức này được viết hơi khác bằng cách thay $$\tau$$ theo công thức $$\tau = \dfrac{\text{quãng đường tự do}}{\text{vận tốc nhiệt trung bình}} = \dfrac{\lambda}{v_{\text{tb}}}$$. Quãng đường tự do là quãng đường trung bình electron bay được giữa hai va chạm liên tiếp. Khi đó $$\sigma = \dfrac{1}{2}\dfrac{e^2 N \lambda}{m v_{\text{tb}}}$$. Công thức này mang tên *công thức Drude*.

## Các bài toán logic và đại số mệnh đề {#bai-4}

*L. L. Tsinman · Kvant 1971, Số 4 · tr. 14–20 · Toán học*

Ta hãy bắt đầu bằng việc phát biểu một vài bài toán logic.

**Bài toán 1.** Sau buổi họp phụ huynh, một phụ huynh tiến lại gặp cô giáo.

— Sao cô không nêu tên con trai tôi trong số những học sinh giỏi? — ông hỏi. — Fedya nhà tôi là học sinh xuất sắc và hơn nữa còn là vận động viên trượt tuyết giỏi nhất lớp cơ mà!

— Vâng, ông nói đúng, — cô giáo trả lời. — Nhưng chúng tôi coi là học sinh giỏi một học sinh học tốt, có kỷ luật, giúp đỡ các bạn học kém và ngoài ra còn tham gia câu lạc bộ khoa học hoặc luyện tập thể thao. Còn Fedya nhà ông thì...

Cô giáo còn định nói gì tiếp với bố của Fedya?

**Bài toán 2.** Có lần một điều tra viên phải đồng thời thẩm vấn ba nhân chứng: Claude, Jacques và Dick. Lời khai của họ mâu thuẫn nhau, và người nào cũng buộc tội ai đó nói dối. Claude khẳng định rằng Jacques nói dối, Jacques buộc tội Dick nói dối, còn Dick khuyên điều tra viên đừng tin cả Claude lẫn Jacques. Nhưng điều tra viên nhanh chóng vạch trần họ mà không cần hỏi thêm bất kỳ câu nào. Ai trong số các nhân chứng đã nói thật?

**Bài toán 3.** Một nhà logic bị bộ lạc man rợ bắt làm tù binh và giam trong hầm ngục có hai lối ra. Tù trưởng bộ lạc cho tù nhân cơ hội thoát thân như sau: «Một lối ra dẫn tới tự do, lối kia dẫn tới cái chết chắc chắn. Ngươi có thể chọn bất kỳ lối nào. Tên lính canh của ta sẽ giúp ngươi lựa chọn. Hắn sẽ ở lại đây để trả lời một câu hỏi của ngươi — bất kỳ câu hỏi nào ngươi muốn hỏi. Nhưng ta báo trước: nếu tên lính canh này đang vui tính thì hắn nói thật, còn nếu hắn đang bực bội thì hắn nói dối!»

Sau một phút suy nghĩ, nhà logic tinh ý đặt ra đúng một câu hỏi, sau đó không hề sai sót chọn đúng lối ra dẫn tới tự do. Đó là câu hỏi gì?

Những bài toán logic tương tự như vừa nêu thường xuất hiện trên các ấn phẩm phổ biến khoa học. Để giải chúng không đòi hỏi kiến thức chuyên môn nào về logic, chỉ cần tư duy logic phát triển đủ tốt. Nhưng hãy tưởng tượng một người bắt tay giải một bài toán số học (chuyển động, rót nước) mà lại không biết thực hiện thành thạo các phép biến đổi đại số và giải phương trình. Bạn cũng rơi vào tình trạng tương tự khi giải các bài toán logic mà không sử dụng công cụ hỗ trợ gọi là *đại số mệnh đề* hay *đại số logic* (để phân biệt với đại số số học học ở trường).

Mục đích của bài báo là giới thiệu với bạn đọc những kiến thức ban đầu về thứ đại số khác thường này và sử dụng những kiến thức thu được để giải các bài toán đã nêu trên. Tuy nhiên cần lưu ý rằng đại số mệnh đề không chỉ dùng để giải các bài toán logic (đó chỉ là một trong những ứng dụng thú vị của nó), mà còn là một bộ phận quan trọng của một nhánh toán học hiện đại — logic toán học.

Trong đại số mệnh đề, các phần tử là các *mệnh đề*, ví dụ: «Fedya là học sinh xuất sắc», «Fedya là học sinh giỏi», «Dick nói dối». Khi xét các mệnh đề, ta chỉ quan tâm đến một câu hỏi duy nhất: mệnh đề đó đúng hay sai. Chẳng hạn, mệnh đề đầu tiên ở trên là đúng, mệnh đề thứ hai sai (xem đề bài toán 1), mệnh đề thứ ba cũng hoặc đúng hoặc sai, nhưng để làm rõ điều này cần giải bài toán 2. Để ký hiệu các mệnh đề trong đại số logic, ta dùng các chữ cái Latinh in hoa $$A, B, C, \dots$$ Cách viết

$$\text{gt.}\{A\} = 1$$

nghĩa là giá trị của mệnh đề $$A$$ là *đúng*, còn cách viết

$$\text{gt.}\{A\} = 0$$

nghĩa là giá trị của mệnh đề $$A$$ là *sai*.

Như vậy, mỗi mệnh đề có thể nhận một trong hai giá trị: $$0$$ hoặc $$1$$.

Trong ngôn ngữ hàng ngày, từ các mệnh đề đơn, nhờ các liên từ, trợ từ, từ nối khác nhau ta tạo thành các mệnh đề phức hợp. Chẳng hạn, từ mệnh đề $$A$$ và mệnh đề $$B$$ có thể lập thành các mệnh đề: «$$A$$ và $$B$$»; «$$A$$ hoặc $$B$$»; «không $$A$$» («không phải là $$A$$»); «nếu $$A$$ thì $$B$$»; «hoặc là $$A$$, hoặc là $$B$$» và các mệnh đề khác.

*Ví dụ:*

- «(Claude nói dối) *và* (Jacques nói dối)»;
- «*không phải là* (Fedya là học sinh giỏi)»;
- «*nếu* (Claude nói thật), *thì* (Jacques nói dối)».

Bây giờ ta đưa vào đại số của mình các phép toán trên các mệnh đề, định nghĩa sao cho chúng tương ứng với một số cách thông dụng nhất để tạo lập mệnh đề phức hợp trong ngôn ngữ tự nhiên.

### Phép nhân logic các mệnh đề (phép hội)

Phép nhân logic của mệnh đề $$A$$ và mệnh đề $$B$$ được ký hiệu là: $$A \land B$$. Phép toán này tương ứng với mệnh đề phức hợp «$$A$$ *và* $$B$$». Ta coi mệnh đề phức hợp đó là đúng khi và chỉ khi cả hai mệnh đề đã cho đều đúng. Chẳng hạn, định lý «trong tam giác: (đường trung bình song song với đáy) *và* (đường trung bình bằng nửa đáy)» chỉ được coi là đã chứng minh sau khi ta chứng minh xong cả hai tính chất của đường trung bình. Vì vậy tự nhiên là lấy bảng chân trị sau đây làm định nghĩa phép nhân logic:

| $$A$$ | $$B$$ | $$A \land B$$ |
| :-: | :-: | :-: |
| 1 | 1 | 1 |
| 1 | 0 | 0 |
| 0 | 1 | 0 |
| 0 | 0 | 0 |

### Phép cộng logic các mệnh đề (phép tuyển)

Ký hiệu phép cộng logic: $$A \lor B$$. Phép toán này tương ứng với mệnh đề phức hợp «$$A$$ *hoặc* $$B$$». Mệnh đề sau được coi là đúng khi và chỉ khi có ít nhất một trong hai mệnh đề đã cho là đúng. Chính theo nghĩa này mà trong bài toán 1 cô giáo đã dùng liên từ *hoặc* trong định nghĩa về học sinh giỏi.

Bảng chân trị cho phép toán *hoặc* có dạng:

| $$A$$ | $$B$$ | $$A \lor B$$ |
| :-: | :-: | :-: |
| 1 | 1 | 1 |
| 1 | 0 | 1 |
| 0 | 1 | 1 |
| 0 | 0 | 0 |

### Phép phủ định mệnh đề

Ký hiệu phép phủ định của mệnh đề $$A$$: $$\overline{A}$$. Phép phủ định của mệnh đề $$A$$ tương ứng với mệnh đề «không $$A$$» («không phải là $$A$$»). Do đó nó được xác định bởi bảng chân trị sau:

| $$A$$ | $$\overline{A}$$ |
| :-: | :-: |
| 1 | 0 |
| 0 | 1 |

Nhờ các phép toán đã đưa vào, trong đại số mệnh đề từ các mệnh đề riêng lẻ $$A, B, C, \dots$$ có thể dựng các biểu thức đại số phức tạp, ví dụ: $$\overline{A} \lor B$$; $$\overline{A \land B}$$; $$(A \lor \overline{B}) \land C$$.

Cũng như trong đại số số học, ta quy ước phép nhân có thứ tự ưu tiên cao hơn phép cộng. Điều này cho phép lược bỏ một số dấu ngoặc. Khi đó biểu thức

$$(A \land B) \lor ((\overline{A} \lor B) \land C)$$

có thể viết lại thành

$$A \land B \lor (\overline{A} \lor B) \land C.$$

Nếu biết giá trị của từng mệnh đề xuất hiện trong biểu thức đại số, thì nhờ bảng chân trị ta có thể tìm giá trị của biểu thức đại số đó. Chẳng hạn, hãy tìm giá trị của biểu thức đại số $$\overline{A} \lor \overline{B}$$ ứng với mọi giá trị có thể có của hai thành phần $$A$$ và $$B$$:

| $$A$$ | $$B$$ | $$\overline{A}$$ | $$\overline{B}$$ | $$\overline{A} \lor \overline{B}$$ |
| :-: | :-: | :-: | :-: | :-: |
| 1 | 1 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 |
| 0 | 0 | 1 | 1 | 1 |

Trước hết dựa vào giá trị ở hai cột đầu ta điền cột thứ ba và cột thứ tư, sau đó theo định nghĩa phép cộng ta điền cột cuối. Bảng này gọi là bảng chân trị của biểu thức $$\overline{A} \lor \overline{B}$$.

Bây giờ ta dựng bảng chân trị cho $$\overline{A \land B}$$:

| $$A$$ | $$B$$ | $$A \land B$$ | $$\overline{A \land B}$$ |
| :-: | :-: | :-: | :-: |
| 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 |
| 0 | 0 | 0 | 1 |

Các cột cuối trong hai bảng trên hóa ra giống hệt nhau. Điều này có nghĩa là với mọi giá trị của các mệnh đề $$A$$ và $$B$$, hai biểu thức $$\overline{A} \lor \overline{B}$$ và $$\overline{A \land B}$$ đều nhận cùng một giá trị. Những biểu thức đại số như vậy được gọi là *tương đương*. Để ghi sự tương đương ta dùng dấu đồng nhất:

$$\overline{A \land B} \equiv \overline{A} \lor \overline{B}.$$

Hai biểu thức tương đương này có cùng một ý nghĩa nội dung, nhưng được diễn đạt bằng những lời khác nhau.

Thật vậy, nếu $$A$$ và $$B$$ là những mệnh đề nào đó, thì $$\overline{A \land B}$$ diễn đạt mệnh đề phức hợp «không phải cả hai mệnh đề này đều đúng», còn $$\overline{A} \lor \overline{B}$$ diễn đạt mệnh đề phức hợp «ít nhất một trong hai mệnh đề này là sai».

Những biểu thức đại số mà trong bảng chân trị cột cuối toàn số $$1$$ (toàn số $$0$$) được gọi là *hằng đúng* (*hằng sai*) và ký hiệu bằng chữ $$И$$ (chữ $$Л$$).

Nhờ bảng chân trị, ta luôn dễ dàng xác định hai biểu thức đại số cho trước có tương đương với nhau hay không.

Ta hãy liệt kê những tương đương đơn giản nhất, mà một số trong đó sẽ được ta dùng làm quy tắc về sau:

1. $$A \land B \equiv B \land A.$$
2. $$A \lor B \equiv B \lor A.$$
3. $$(A \land B) \land C \equiv A \land (B \land C).$$
4. $$(A \lor B) \lor C \equiv A \lor (B \lor C).$$
5. $$A \land (B \lor C) \equiv (A \land B) \lor (A \land C).$$
6. $$A \lor (B \land C) \equiv (A \lor B) \land (A \lor C).$$
7. $$A \land A \equiv A.$$
8. $$A \lor A \equiv A.$$
9. $$\overline{A \land B} \equiv \overline{A} \lor \overline{B}.$$
10. $$\overline{A \lor B} \equiv \overline{A} \land \overline{B}.$$
11. $$\overline{\overline{A}} \equiv A.$$
12. $$A \land \overline{A} \equiv Л.$$
13. $$A \lor \overline{A} \equiv И.$$
14. $$A \land Л \equiv Л.$$
15. $$A \lor И \equiv И.$$
16. $$A \land И \equiv A.$$
17. $$A \lor Л \equiv A.$$

Nếu hình dung ý nghĩa nội dung của các quy tắc 1–17 như ta đã làm ở trên với quy tắc 9, các tương đương này sẽ trở nên hiển nhiên và dễ nhớ.

Một số quy tắc vừa nêu, cụ thể là 1–5, tương tự với các tính chất quen thuộc của phép cộng và phép nhân trong đại số số học. Vì thế trong đại số mệnh đề ta có thể thực hiện các phép biến đổi đại số tương tự như trong đại số số học. Đặc biệt, ta có thể «nhân» hai biểu thức đại số theo quy tắc nhân đa thức với đa thức.

Nhưng trong đại số mệnh đề cũng có những quy tắc đặc thù của riêng nó, chẳng hạn quy tắc 6.

### Lời giải bài toán 1

Ta đặt ký hiệu cho các mệnh đề:

- $$A$$: «Fedya học tốt»;
- $$B$$: «Fedya có kỷ luật»;
- $$C$$: «Fedya giúp đỡ các bạn học kém»;
- $$D$$: «Fedya tham gia câu lạc bộ khoa học»;
- $$E$$: «Fedya luyện tập thể thao».

Khi đó mệnh đề «Fedya là học sinh giỏi», theo «định nghĩa» học sinh giỏi mà cô giáo đưa ra, có thể viết thành: $$A$$ *và* $$B$$ *và* $$C$$ *và* $$(D$$ *hoặc* $$E)$$.

Trên ngôn ngữ đại số mệnh đề, mệnh đề phức hợp này có dạng biểu thức đại số

$$A \land B \land C \land (D \lor E).$$

Cô giáo khẳng định rằng «*không phải là* (Fedya là học sinh giỏi)», tức là

$$\text{gt.}\left\{\overline{A \land B \land C \land (D \lor E)}\right\} = 1.$$

Bây giờ ta biến đổi biểu thức đại số ở vế trái trước hết theo quy tắc 9 (đúng là ở đây dấu phủ định đặt trên tích logic của bốn thừa số, nhưng không khó kiểm chứng rằng tương đương 9 vẫn đúng ở dạng tổng quát hơn này), sau đó theo quy tắc 10:

$$\begin{aligned} \text{gt.}\{\overline{A} \lor \overline{B} \lor \overline{C} \lor \overline{(D \lor E)}\} &= 1; \\ \text{gt.}\{\overline{A} \lor \overline{B} \lor \overline{C} \lor \overline{D} \land \overline{E}\} &= 1. \end{aligned} \qquad (1)$$

Bố của Fedya khẳng định (và cô giáo đồng ý) rằng

$$\text{gt.}\{A\} = 1$$

(Fedya là học sinh xuất sắc!), và cũng

$$\text{gt.}\{E\} = 1$$

(Fedya là vận động viên trượt tuyết giỏi nhất lớp!). Khi đó trong (1), số hạng đầu và hai số hạng cuối đều sai và có thể lược bỏ theo các quy tắc 17 và 14.

Ta thu được

$$\text{gt.}\{\overline{B} \lor \overline{C}\} = 1.$$

Vậy cô giáo muốn phàn nàn với bố của Fedya hoặc về việc Fedya thiếu kỷ luật, hoặc về việc cậu không giúp đỡ các bạn học kém (hoặc có thể Fedya mắc cả hai khuyết điểm đó).

### Lời giải bài toán 2

Ta ký hiệu lời khai của các nhân chứng Claude, Jacques và Dick lần lượt bằng các chữ cái $$K, Ж, Д$$. Ta chưa biết lời khai nào đúng, lời khai nào sai. Nhưng ta biết các điều sau:

1. Hoặc Claude nói thật và khi đó Jacques nói dối, hoặc Claude nói dối và khi đó Jacques nói thật;
2. Hoặc Jacques nói thật và khi đó Dick nói dối, hoặc Jacques nói dối và khi đó Dick nói thật;
3. Hoặc Dick nói thật và khi đó cả Claude lẫn Jacques đều nói dối, hoặc Dick nói dối và khi đó không phải cả hai nhân chứng kia đều nói dối (tức là có ít nhất một trong hai nhân chứng đó nói thật).

Biểu diễn các mệnh đề phức hợp này bằng ngôn ngữ đại số mệnh đề:

1. $$K \land \overline{Ж} \lor \overline{K} \land Ж$$;
2. $$Ж \land \overline{Д} \lor \overline{Ж} \land Д$$;
3. $$Д \land \overline{K} \land \overline{Ж} \lor \overline{Д} \land (K \lor Ж)$$.

Điều kiện của bài toán được thỏa mãn nếu cả ba biểu thức đại số này đồng thời đúng, nghĩa là hội của chúng đúng:

$$\text{gt.}\left\{(K \land \overline{Ж} \lor \overline{K} \land Ж) \land (Ж \land \overline{Д} \lor \overline{Ж} \land Д) \land [Д \land \overline{K} \land \overline{Ж} \lor \overline{Д} \land (K \lor Ж)]\right\} = 1. \qquad (2)$$

Ta thu được một phương trình logic với ba ẩn. Phần tiếp theo, như người ta vẫn nói, chỉ còn là «chuyện kỹ thuật». Ở vế trái của phương trình ta bắt đầu nhân theo quy tắc nhân đa thức với đa thức, loại bỏ các số hạng trong đó một mệnh đề nào đó nhân với phủ định của nó theo các quy tắc 12, 14, 17, và thay hai thừa số giống nhau bằng một thừa số (theo quy tắc 7):

$$\begin{aligned} &(K \land \overline{Ж} \lor \overline{K} \land Ж) \land (Ж \land \overline{Д} \lor \overline{Ж} \land Д) \land [Д \land \overline{K} \land \overline{Ж} \lor \overline{Д} \land (K \lor Ж)] \\ &\equiv (\overline{K} \land Ж \land \overline{Д} \lor K \land \overline{Ж} \land Д) \land (Д \land \overline{K} \land \overline{Ж} \lor \overline{Д} \land K \lor \overline{Д} \land Ж) \\ &\equiv \overline{K} \land Ж \land \overline{Д}. \end{aligned}$$

Sau các phép biến đổi tương đương vừa thực hiện, phương trình (2) được thay bằng phương trình hết sức đơn giản:

$$\text{gt.}\{\overline{K} \land Ж \land \overline{Д}\} = 1.$$

Từ đó

$$\text{gt.}\{\overline{K}\} = 1, \quad \text{gt.}\{Ж\} = 1, \quad \text{gt.}\{\overline{Д}\} = 1.$$

Vậy chỉ có Jacques nói thật, còn lời khai của Claude và Dick đều sai.

### Lời giải bài toán 3

Gọi $$A$$ là mệnh đề «lối ra thứ nhất dẫn tới tự do», còn $$B$$ là mệnh đề «lúc này ngươi đang vui tính». Rõ ràng tự thân $$A$$ và $$B$$ đều vô ích nếu dùng làm câu hỏi.

Vì vậy ta đặt bài toán xây dựng từ hai mệnh đề này một câu hỏi sao cho tên lính canh phải trả lời «có» nếu $$A$$ đúng, và «không» nếu $$A$$ sai, bất kể tâm trạng của hắn (tức là không phụ thuộc tính đúng/sai của $$B$$):

| $$A$$ | $$B$$ | Câu trả lời mong muốn | Câu hỏi cần tìm |
| :-: | :-: | :-: | :-: |
| 1 | 1 | có | |
| 1 | 0 | có | |
| 0 | 1 | không | |
| 0 | 0 | không | |

Ta hãy điền cột cuối của bảng này. Ở ô trên cùng phải đặt $$1$$, vì tên lính canh đang vui tính và ta muốn nghe hắn trả lời «có». Ở ô tiếp theo đặt $$0$$, tức là ta muốn nghe câu trả lời «có» từ tên lính canh ngay cả khi lúc này hắn đang bực bội. Tương tự ta điền các ô còn lại:

| $$A$$ | $$B$$ | Câu trả lời mong muốn | Câu hỏi cần tìm |
| :-: | :-: | :-: | :-: |
| 1 | 1 | có | 1 |
| 1 | 0 | có | 0 |
| 0 | 1 | không | 0 |
| 0 | 0 | không | 1 |

Bảng cho thấy mệnh đề phức hợp cần tìm dùng làm câu hỏi phải đúng trong trường hợp ($$A$$ đúng) *và* ($$B$$ đúng), *hoặc* trong trường hợp ($$A$$ sai) *và* ($$B$$ sai).

Vậy nó có dạng

$$A \land B \lor \overline{A} \land \overline{B}.$$

Do đó, nhà logic phải hỏi tên lính canh câu hỏi sau: «Có đúng là lối ra thứ nhất dẫn tới tự do và lúc này ngươi đang vui tính, hoặc lối ra thứ nhất dẫn tới cái chết và lúc này ngươi đang bực bội không?»

Bạn có thể kiểm tra lại rằng câu trả lời «có» cho câu hỏi này sẽ được đưa ra khi và chỉ khi lối ra thứ nhất dẫn tới tự do.

### Thêm một vài phép toán

Có vẻ bạn đọc đã cảm nhận được ưu thế của phương pháp đại số khi giải các bài toán logic. Nhưng có thể nảy sinh ý nghĩ rằng phạm vi áp dụng đại số của chúng ta khá hạn chế. Thật vậy, hiện tại trong đại số mệnh đề ta mới đưa vào các phép toán tương ứng với việc tạo mệnh đề phức hợp chỉ bằng trợ từ *không* và hai liên từ *và*, *hoặc*.

Vậy giải bài toán ra sao nếu trong đó các mệnh đề được lập nhờ những liên từ khác?

Hóa ra, nếu từ các mệnh đề $$A, B, C, \dots$$ người ta dựng bằng bất kỳ cách nào một mệnh đề phức hợp, thì luôn có thể chỉ ra một mệnh đề phức hợp khác có cùng ý nghĩa nhưng chỉ được dựng từ các mệnh đề ban đầu nhờ trợ từ *không* và hai liên từ *và*, *hoặc* (thậm chí cho mục đích này chỉ cần trợ từ *không* và một trong hai liên từ cuối thôi). Dù sao, sẽ thuận tiện nếu đưa thêm vào đại số của ta một phép toán nữa: *kéo theo logic* (tương ứng với cách tạo mệnh đề phức hợp bằng liên từ *nếu... thì...*). Khi đó việc diễn đạt lại các mệnh đề về dạng thuận tiện để ghi trong đại số mệnh đề sẽ trở nên đơn giản và khá tự nhiên.

*Ví dụ:*

- (hoặc là $$A$$, hoặc là $$B$$) $$\equiv$$ [$$A$$ và (không $$B$$)] hoặc [(không $$A$$) và $$B$$];
- (không $$A$$, cũng không $$B$$) $$\equiv$$ [(không $$A$$) và (không $$B$$)];
- (không chỉ $$A$$, mà còn $$B$$) $$\equiv$$ ($$A$$ và $$B$$);
- ($$A$$ là điều kiện cần để $$B$$) $$\equiv$$ (nếu $$B$$, thì $$A$$);
- ($$A$$ là điều kiện đủ để $$B$$) $$\equiv$$ (nếu $$A$$, thì $$B$$).

### Kéo theo logic (phép kéo theo)

Ký hiệu phép kéo theo logic: $$A \to B$$ (cũng gặp ký hiệu khác là $$A \supset B$$).

Ta coi mệnh đề $$A \to B$$ là đúng trong mọi trường hợp, ngoại trừ trường hợp $$A$$ đúng còn $$B$$ sai:

| $$A$$ | $$B$$ | $$A \to B$$ |
| :-: | :-: | :-: |
| 1 | 1 | 1 |
| 1 | 0 | 0 |
| 0 | 1 | 1 |
| 0 | 0 | 1 |

Trong bài báo này ta sẽ không bàn vì sao đúng bảng chân trị này lại tương ứng với ý nghĩa nội dung của phép toán mới đưa vào.

Đây không phải câu hỏi đơn giản. Ta chỉ giới hạn ở vài ví dụ. Chẳng hạn, mệnh đề «nếu 6 chẵn, thì 7 chẵn» dĩ nhiên là sai ($$1 \to 0 = 0$$). Mặt khác, khẳng định «nếu $$p$$ chia hết cho 6, thì $$p$$ chia hết cho 2» tự nhiên phải được coi là đúng với mọi số nguyên $$p$$. Nghĩa là phải thừa nhận là đúng không chỉ mệnh đề «nếu 18 chia hết cho 6, thì 18 chia hết cho 2» ($$1 \to 1 = 1$$), mà cả mệnh đề «nếu 16 chia hết cho 6, thì 16 chia hết cho 3» ($$0 \to 0 = 1$$).

Đối với phép toán đại số vừa đưa vào, ta chỉ viết ra một tương đương duy nhất, nối tiếp bảng quy tắc ở trang 17:

18. $$A \to B \equiv \overline{A} \lor B.$$

Công thức này cho phép loại bỏ ngay dấu $$\to$$ và thực hiện các phép biến đổi tiếp theo như trước bằng các quy tắc 1–17.

### Bài tập

1. Trong điều lệ của một câu lạc bộ ghi các quy tắc sau:
   1) ban tài chính phải được bầu từ thành phần ban quản trị chung;
   2) không ai được đồng thời là thành viên của cả ban quản trị chung lẫn ban thư viện nếu người đó không thuộc ban tài chính;
   3) không ai trong số thành viên ban thư viện được ở trong ban tài chính.
   Hãy đơn giản hóa các quy tắc này.

2. Một sinh viên đến thi với máy chấm thi tự động. Trên màn hình máy hiện ra năm câu hỏi, mỗi câu yêu cầu trả lời «có» hoặc «không».
   Sau khi trả lời hết tất cả các câu hỏi (để làm vậy phải bấm các nút tương ứng), máy chấm mỗi câu trả lời đúng $$1$$ điểm rồi đưa ra tổng điểm bài thi. Sinh viên đọc kỹ mọi câu hỏi và buồn bã nhận thấy mình không biết đáp án của câu nào cả.
   Toàn bộ hiểu biết của anh ta chỉ gói gọn trong các điều sau:
   1) câu hỏi đầu tiên và câu cuối cùng đòi hỏi hai câu trả lời trái ngược nhau;
   2) ngược lại, câu hỏi thứ hai và thứ tư phải có cùng câu trả lời;
   3) ít nhất một trong hai câu hỏi đầu đòi hỏi câu trả lời «có»;
   4) nếu câu hỏi thứ tư đòi hỏi câu trả lời «có», thì câu thứ năm đòi hỏi câu trả lời «không».
   Ngoài ra, kinh nghiệm sinh viên mách bảo anh ta rằng số câu hỏi có đáp án «có» luôn nhiều hơn số câu hỏi có đáp án «không».
   Tình cảnh có vẻ bi đát. Nhưng anh sinh viên không nản lòng. Tuy kém môn này, anh ta lại giải rất giỏi các bài toán logic. Nhanh chóng viết vài phép tính ra giấy nháp, anh ta sung sướng phát hiện rằng mình chắc chắn được $$4$$ điểm, và nếu may mắn thì được cả $$5$$ điểm. Sinh viên đã thực hiện những phép tính nào?

3. Các nhà văn $$A, B, C, D$$ viết dưới các bút danh $$X, Y, Z, W$$. Cần tìm xem mỗi nhà văn dùng bút danh nào, nếu biết rằng:
   1) nếu $$D$$ không phải $$X$$, thì $$B$$ là $$X$$;
   2) nếu $$B$$ không phải $$X$$ và không phải $$W$$, thì $$A$$ là $$X$$;
   3) nếu $$C$$ không phải $$W$$, thì $$B$$ là $$Z$$;
   4) nếu $$D$$ là $$Y$$, thì $$B$$ không phải $$X$$;
   5) nếu $$A$$ không phải $$X$$, thì $$C$$ không phải $$Y$$.

### Tài liệu tham khảo đề xuất

- L. A. Kaluzhnin, *Logic toán học là gì*, Moskva, NXB «Nauka», 1964, chương 1 và 2.
- I. M. Yaglom, *Đại số khác thường*, Tủ sách «Bài giảng phổ thông toán học», Moskva, NXB «Nauka», 1968.
- R. R. Stoll, *Tập hợp, logic, các lý thuyết tiên đề*, Moskva, NXB «Prosveshchenie», 1968, chương II, §§ 2.1–2.4.
- P. S. Novikov, *Các yếu tố của logic toán học*, Moskva, NXB «Fizmatgiz», 1959.
- A. Grzegorczyk, *Logic phổ thông*, Moskva, NXB «Nauka», 1965.
- B. A. Trakhtenbrot, *Thuật toán và giải bài toán bằng máy*, Moskva, NXB «Fizmatgiz», 1960.
- H. Freudenthal, *Ngôn ngữ của logic*, Moskva, NXB «Nauka», 1969.

## Làm thế nào chia đơn giản hơn? {#bai-5}

*G. D. Novinsky · Kvant 1971, Số 4 · tr. 20, 29 · Toán học*

Làm thế nào để chia một số nhỏ cho một số lớn một cách đơn giản nhất, nếu số lớn tận cùng bằng chữ số $$9$$?

Giả sử cần chia số $$a$$ cho số $$b$$, trong đó $$a < b$$. Đặt $$b = 10c + 9$$. Bây giờ bạn hãy kiểm tra đẳng thức:

$$\dfrac{a}{10c + 9} = 10^{-1} \dfrac{a - p_1}{c + 1} + 10^{-1} \dfrac{\dfrac{a - p_1}{c + 1} + 10p_1}{10c + 9},$$

trong đó $$p_1$$ là số dư khi chia $$a$$ cho $$c + 1$$, sao cho $$\dfrac{a - p_1}{c + 1}$$ là số nguyên.

Giả sử $$\dfrac{a}{b} = 0{,}\alpha_1 \alpha_2 \alpha_3 \dots$$ là biểu diễn thập phân của thương.

Khi đó

$$\alpha_1 = \dfrac{a - p_1}{c + 1}$$

và

$$\dfrac{\alpha_1 + 10p_1}{10c + 9} = 0{,}\alpha_2 \alpha_3 \dots$$

Ký hiệu $$\alpha_1 + 10p_1$$ là $$a_1$$, ta viết được đẳng thức

$$\dfrac{a_1}{10c + 9} = 0{,}\alpha_2 \alpha_3 \dots,$$

từ đó theo cách tương tự ta tìm được $$\alpha_2$$, và cứ tiếp tục như vậy.

### Ví dụ

1. Cần chia $$37$$ cho $$89$$. Ta làm như sau: chia $$37$$ không phải cho $$89$$ mà cho $$9$$, vì chữ số hàng đơn vị của số chia là $$9$$, còn số chục là $$8$$, $$8 + 1 = 9$$. Sau đó viết số dư lên trước thương và lại chia cho $$9$$, cứ thế tiếp tục. Các thương cho ta các chữ số liên tiếp của phần thập phân của phân số $$\dfrac{37}{89}$$:

   - $$37 : 9 = 4$$ dư $$1$$ ($$37 - 36 = 1$$), ghép số dư $$1$$ trước thương $$4$$ được $$14$$;
   - $$14 : 9 = 1$$ dư $$5$$ ($$14 - 9 = 5$$), ghép số dư $$5$$ trước thương $$1$$ được $$51$$;
   - $$51 : 9 = 5$$ dư $$6$$ ($$51 - 45 = 6$$), ghép số dư $$6$$ trước thương $$5$$ được $$65$$;
   - $$65 : 9 = 7$$ dư $$2$$ ($$65 - 63 = 2$$).

   Vậy $$\dfrac{37}{89} = 0{,}4157\dots$$

2. Cần chia $$28$$ cho $$59$$. Ta lấy $$5 + 1 = 6$$:

   - $$28 : 6 = 4$$ dư $$4$$ ($$28 - 24 = 4$$), ghép được $$44$$;
   - $$44 : 6 = 7$$ dư $$2$$ ($$44 - 42 = 2$$), ghép được $$27$$;
   - $$27 : 6 = 4$$ dư $$3$$ ($$27 - 24 = 3$$), ghép được $$34$$;
   - $$34 : 6 = 5$$ dư $$4$$ ($$34 - 30 = 4$$).

   Vậy $$\dfrac{28}{59} = 0{,}4745\dots$$

Cách chia này đơn giản hơn cách thông thường và dễ thực hiện hơn. Nó được nhà toán học người Đức G. Spitzer đề xuất năm 1847. Nhưng không lâu sau người ta lại quên mất nó.

## Cơ sở lý thuyết xoáy {#bai-6}

*N. E. Zhukovsky · Kvant 1971, Số 4 · tr. 21–29 · Vật lý*

![Ảnh chân dung N. E. Zhukovsky đang ngồi làm việc bên bàn giấy.](/public/kvant/1971-04/figures/scan-0021.jpg)

*Tác giả bài viết này hẳn không cần phải giới thiệu với bạn đọc. Nhà khoa học và kỹ sư lỗi lạc người Nga N. E. Zhukovsky là người sáng lập khí động lực học lý thuyết, kỹ thuật và thực nghiệm. N. E. Zhukovsky được mệnh danh là cha đẻ của ngành hàng không Nga. Nhưng có lẽ không phải ai cũng biết rằng ông còn là một nhà phổ biến khoa học xuất sắc, biết cách trình bày thật giản dị những vấn đề phức tạp nhất của cơ học.*

*Vào tháng 3 năm nay vừa tròn 60 năm ngày mất của nhà bác học.*

*Chúng tôi trân trọng giới thiệu với bạn đọc «Kvant» bài giảng của N. E. Zhukovsky về khái niệm xoáy — một trong những khái niệm cơ bản của thủy động lực học và khí động lực học. Văn bản bài giảng được in lại với một vài chỉnh sửa và rút gọn không đáng kể từ phụ lục trong cuốn sách của J. J. Thomson «Điện và vật chất» (NXB Gosizdat, Moskva–Leningrad, 1928)[^5]. Cuối bài có phần tiểu sử ngắn gọn về các nhà khoa học được nhắc đến trong bài giảng.*

Cơ học phát triển vừa nhờ công lao của các nhà giải tích, vừa nhờ những nghiên cứu sắc sảo của các nhà hình học. Trong quá trình đó thường xảy ra việc các công thức giải tích phức tạp được soi sáng và trình bày dưới dạng trực quan rõ ràng nhờ những cách diễn giải hình học khéo léo. Những cách diễn giải như vậy bao quát bài toán trong toàn bộ sự đầy đủ của nó và phơi bày nhiều tính chất chưa hề được nhận thấy trong nghiên cứu giải tích. Điều này đã từng xảy ra với lời giải bài toán chuyển động của vật rắn quanh trọng tâm của nó; lời giải trước hết do Euler tìm được bằng con đường giải tích, nhưng lại bị chìm khuất giữa một rừng công thức, và chỉ nhờ những cách diễn giải đơn giản và trực quan của Poinsot mà nó mới hiện ra trước mắt các nhà khoa học với tất cả sự sáng tỏ.

Vai trò mà Poinsot đảm nhận khi làm sáng tỏ vấn đề chuyển động của vật rắn cũng tương tự vai trò của Helmholtz trong việc làm sáng tỏ vấn đề chuyển động của chất lỏng.

Hầu hết các công trình cơ học của Helmholtz đều dành cho thủy cơ học. Có thể nói rằng thủy động lực học hiện đại phát triển chủ yếu nhờ công của Helmholtz. Thế nhưng công trình nổi bật nhất của ông trong lĩnh vực này xuất hiện vào năm 1858[^6], muộn hơn 43 năm so với khi các công thức ẩn chứa nguyên lý bảo toàn xoáy được Cauchy tìm ra. Nhưng Cauchy chỉ xét kết quả thu được dưới khía cạnh giải tích và không lường hết hàng loạt câu hỏi có thể được giải quyết khi các kết luận được soi sáng thích đáng về mặt hình học.

Bây giờ tôi sẽ cố gắng giải thích với bạn một cách giản dị nhất có thể khái niệm về xoáy do Helmholtz thiết lập.

Hãy tưởng tượng một bình trụ có chiều cao hữu hạn (Hình 1) với đáy rất lớn, chứa đầy chất lỏng (hoặc chất khí), và giả sử chất lỏng này chuyển động như sau: cột trụ trung tâm có độ dày nào đó quay như một vật rắn quanh trục của nó, còn toàn bộ khối chất lỏng còn lại quay quanh cột này theo các đường tròn với vận tốc tỉ lệ nghịch với khoảng cách tới trục cột, sao cho khi tiến sát cột trung tâm, vận tốc tăng lên và khớp liên tục với vận tốc ở bề mặt cột.

![Hình 1. Bình trụ chứa chất lỏng có cột trụ xoáy ở giữa.](/public/kvant/1971-04/figures/scan-0022.jpg)

Chuyển động như vậy của chất lỏng được gọi là *xoáy*, còn cột trụ đặc trưng cho nó được gọi là *dây xoáy*. Ta định nghĩa *cường độ xoáy* bằng một nửa tích của vận tốc chất lỏng trên bề mặt dây xoáy với chu vi tiết diện thẳng của dây.

Hai lần đại lượng này được gọi là *lưu số vận tốc*.

Nói chung, lưu số vận tốc theo một đường cong kín bất kỳ bên trong chất lỏng đang chuyển động bằng tích của độ dài đường cong với giá trị trung bình của thành phần tiếp tuyến vận tốc tại mọi điểm trên đường cong.

Vì trong chuyển động chất lỏng vẽ trên Hình 1, vận tốc tỉ lệ nghịch với bán kính, nên lưu số vận tốc dọc theo mọi đường tròn nằm ngang có tâm trên trục cột và bao lấy cột đều bằng nhau và do đó bằng hai lần cường độ xoáy; còn lưu số vận tốc dọc theo các đường cong tạo bởi hai cung tròn nằm giữa hai đoạn bán kính và nằm bên ngoài dây xoáy (đường cong $$ABCD$$ trên Hình 2) đều bằng không. Ngoài ra, có thể chứng minh rằng lưu số vận tốc dọc theo mọi đường cong kín bao lấy dây xoáy đều bằng hai lần cường độ xoáy, còn lưu số vận tốc dọc theo mọi đường cong kín không bao lấy dây xoáy đều bằng không.

![Hình 2. Đường cong kín ABCD nằm ngoài dây xoáy (lưu số vận tốc bằng không).](/public/kvant/1971-04/figures/scan-0023.jpg)

![Hình 3. Hai dây xoáy song song có cường độ khác nhau quay cùng chiều.](/public/kvant/1971-04/figures/scan-0023.jpg)

Nhận xét này cho phép ta tìm dây xoáy trong một chất lỏng đang chuyển động. Muốn vậy cần vẽ một đường cong kín và tính lưu số ứng với nó. Nếu lưu số khác không, thì có dây xoáy đi xuyên qua đường cong đó. Sau đó ta thu hẹp dần đường cong sao cho lưu số không đổi. Bằng cách thu hẹp như vậy, ta có thể tiến sát tới bề mặt dây xoáy.

Nếu trong bình trụ rất rộng đang xét chỉ có một xoáy do một dây xoáy thẳng gây ra, thì dây xoáy đó sẽ đứng yên. Nhưng nếu trong bình hình thành hai xoáy như vậy quay quanh hai dây xoáy song song, thì các dây xoáy sẽ chuyển động. Trên Hình 3 vẽ hình chiếu bằng của hai dây xoáy có cường độ khác nhau quay cùng chiều. Vì xoáy ứng với dây bên trái làm toàn bộ khối chất lỏng quay quanh trục dây theo chiều kim đồng hồ, nên nó truyền cho dây bên phải một vận tốc vuông góc với bán kính và hướng xuống dưới; vì lý do tương tự, xoáy ứng với dây bên phải truyền cho dây bên trái một vận tốc hướng lên trên. Hệ quả là cả hai dây xoáy quay theo chiều kim đồng hồ quanh một điểm nhất định; điểm này thu được nếu tại tâm hai dây ta tưởng tượng đặt các khối lượng tỉ lệ với cường độ của các xoáy tương ứng và tìm trọng tâm của hai khối lượng đó.

Nếu hai xoáy quay ngược chiều nhau, thì hai dây xoáy (Hình 4) sẽ quay quanh một tâm nằm về phía dây có cường độ lớn hơn, và sự quay diễn ra theo chiều chuyển động của xoáy có cường độ lớn hơn. Nếu đồng thời hai cường độ bằng nhau, thì tâm quay đó lùi ra vô cực, và cả hai dây xoáy sẽ lao về phía trước theo phương vuông góc với đường thẳng nối hai tâm, như thấy trên Hình 5.

![Hình 4. Hai dây xoáy song song quay ngược chiều có cường độ khác nhau.](/public/kvant/1971-04/figures/scan-0023.jpg)

![Hình 5. Hai dây xoáy song song quay ngược chiều có cường độ bằng nhau chuyển động thẳng song song.](/public/kvant/1971-04/figures/scan-0024.jpg)

Trên Hình 6 trình bày quỹ đạo (đường đi) của ba dây xoáy, trong đó $$1$$ và $$2$$ quay ngược chiều kim đồng hồ, còn $$3$$ quay theo chiều kim đồng hồ.

![Hình 6. Quỹ đạo của ba dây xoáy (1 và 2 quay ngược chiều kim đồng hồ, 3 quay theo chiều kim đồng hồ).](/public/kvant/1971-04/figures/scan-0024.jpg)

![Hình 7. Vòng xoáy (dây xoáy khép kín).](/public/kvant/1971-04/figures/scan-0024.jpg)

Khái niệm ta vừa thiết lập về dây xoáy thẳng chứa trong bình trụ rất rộng được mở rộng cho các dây xoáy sinh ra trong một khối chất lỏng bất kỳ. Khi đó các dây xoáy có thể được tìm nhờ việc lập lưu số dọc theo các đường cong kín, như đã giải thích ở trường hợp dây xoáy thẳng.

Nếu xét một chất lỏng lý tưởng không có ma sát, chịu tác dụng của các lực tuân theo định luật bảo toàn năng lượng, thì đối với nó có định lý kỳ diệu sau đây: *lưu số vận tốc xác định cho bất kỳ đường cong kín nào trong chất lỏng đều không thay đổi theo sự chuyển động của các hạt chất lỏng tạo thành đường cong đó.*

Từ định lý này suy ra rằng các hạt chất lỏng tạo nên dây xoáy trong suốt quá trình chuyển động vẫn tiếp tục tạo thành dây xoáy với cùng cường độ xoáy ấy. Không một dây xoáy mới nào có thể sinh ra trong chất lỏng. Thật vậy, khi dò tìm dây xoáy bằng cách tính lưu số dọc theo các đường cong kín, ta sẽ thu được lưu số bằng không đối với mọi đường cong ban đầu không bao lấy dây xoáy, và lưu số như cũ đối với mọi đường cong bao lấy dây xoáy. Từ đó ta phải kết luận rằng bên trong những đường cong ta chọn có đi qua dây xoáy với cường độ như cũ.

Từ định lý trên cũng suy ra rằng trong suốt quá trình chuyển động, dây xoáy hoặc phải có hai đầu mút nằm trên biên chất lỏng (trên thành bình hoặc trên mặt thoáng), hoặc phải khép kín.

Thật vậy, muốn rời khỏi thành bình, chân xoáy phải thu nhỏ kích thước về không; mà vì lưu số vận tốc dọc theo đường viền chân xoáy phải giữ nguyên không đổi, nên việc rời thành bình đòi hỏi vận tốc của chất lỏng đang quay tại chân dây phải tăng tới vô cùng.

Áp suất thủy động của chất lỏng giảm khi vận tốc tăng. Do đó khi thu nhỏ chân xoáy trên thành bình, áp suất tại đó giảm rất nhanh, và khối chất lỏng còn lại sẽ ép vào các hạt ở đầu dây xoáy và ngăn cản chúng tách khỏi thành. Nói cách khác, dây xoáy «hút chặt» hai đầu của nó vào thành bình. Nếu đầu dây nằm trên mặt thoáng, ta có thể nhận ra sự hút đó qua cái phễu tạo thành trên mặt thoáng tại «chân» dây xoáy.

Nếu hai đầu dây xoáy không nằm trên biên chất lỏng, chúng buộc phải khép vào nhau, tạo thành một dây xoáy kín — trong đó có thể nói hai đầu tự hút vào nhau.

Dạng đơn giản nhất của dây xoáy kín là *vòng xoáy* vẽ trên Hình 7.

Mọi hạt chất lỏng nằm bên ngoài vòng đều chuyển động theo các đường cong kín đi xuyên qua vòng sao cho lưu số vận tốc dọc theo mọi đường cong đó đều bằng nhau và bằng lưu số vận tốc trên chu vi tiết diện ngang của vòng. Còn khi đi vào bên trong vòng, ta sẽ thu được những lưu số khác nhau cho quỹ đạo của các hạt của nó. Vận tốc của các điểm chất lỏng đạt lớn nhất trên bề mặt vòng. Chúng giảm dần khi đi sâu từ bề mặt vào trong vòng và bằng không trên một đường trục nào đó. Vận tốc cũng giảm dần khi đi ra xa vòng trong khối chất lỏng bao quanh. Đối với những điểm chất lỏng ở rất xa vòng, vận tốc tỉ lệ nghịch với lập phương khoảng cách tới vòng.

Ta đã thấy hai dây xoáy thẳng song song sinh ra trong khối chất lỏng với cường độ bằng nhau và quay ngược chiều nhau sẽ lao theo phương vuông góc với mặt phẳng đi qua hai dây. Vì lý do tương tự, vòng xoáy sẽ không đứng yên, mà lao theo phương vuông góc với mặt phẳng vòng về phía chất lỏng chảy ra khỏi vòng.

Ta thấy trên Hình 7 rằng các hạt chất lỏng chuyển động theo các quỹ đạo kín phía trên sẽ đẩy vào mép dưới của vòng và đẩy nó sang phải; tương tự, các hạt chuyển động theo các quỹ đạo kín phía dưới sẽ đẩy vào mép trên của vòng và cũng đẩy nó sang phải. Cả vòng sẽ chuyển động đều sang phải, kéo theo khối chất lỏng quay quanh nó. Chuyển động này càng nhanh nếu cường độ xoáy càng lớn và kích thước vòng càng nhỏ.

Ta đã nói rằng bên trong một khối chất lỏng lý tưởng, các dây xoáy đã sinh ra phải luôn được bảo toàn và không thể sinh thêm dây mới. Thế nhưng trong tự nhiên ta thường thấy sự hình thành và tan rã của các xoáy. Điều đó xảy ra vì nước và không khí của chúng ta có một độ nhớt nhất định, khiến các kết quả lý thuyết nêu trên bị biến đổi đôi chút. Một mặt, xoáy có thể sinh ra (chủ yếu ở những nơi hai lớp chất lỏng trượt lên nhau với vận tốc khác nhau); mặt khác, các xoáy đã sinh ra không được bảo toàn mà tiêu tan dần.

Helmholtz đã minh họa sự hình thành các xoáy thẳng bằng một thí nghiệm tuyệt đẹp mô tả trong bài nói chuyện về bão xoáy. Ở đây chúng ta sẽ lặp lại thí nghiệm đó.

Ở đáy một bình trụ (Hình 8) khoan một lỗ nhỏ đậy bằng nút. Đổ đầy nước vào bình. Nhờ các tia không khí thổi qua một ống hướng vào một mép mặt thoáng nước, ta làm cho nước chuyển động quay chậm. Nước bắt đầu chảy ra khỏi lỗ, tiến từ thành bình về phía trục bình. Vì lưu số vận tốc dọc theo các đường tròn vẽ từ một điểm trên trục qua cùng những hạt chất lỏng không được thay đổi theo thời gian, nên khi bán kính các đường tròn đó giảm đi, vận tốc các hạt chất lỏng sẽ tăng lên. Nước quay càng gần trục càng nhanh, và ta thấy một xoáy hình thành đột ngột, phía trên nó xuất hiện một cái phễu ngày càng sâu hơn.

![Hình 8. Thí nghiệm Helmholtz tạo xoáy thẳng trong nước.](/public/kvant/1971-04/figures/scan-0026.jpg)

![Hình 9. Thiết bị của Giáo sư F. N. Shvedov.](/public/kvant/1971-04/figures/scan-0026.jpg)

Tôi sẽ chỉ thêm cách tạo xoáy nhờ một đĩa quay nhanh.

Trên Hình 9 là thiết bị của Giáo sư F. N. Shvedov. Xuyên qua đáy bình trụ thủy tinh qua ổ đệm kín là một trục thẳng đứng, đầu trục gắn một đĩa nhỏ. Nhờ dây đai vô tận, trục này có thể quay rất nhanh. Đổ vào bình nước và dầu nổi lên trên mặt nước. Khi quay đĩa, ta nhận thấy nước dần quay theo và tạo thành phía trên đĩa một dây xoáy nhận biết được nhờ cái phễu trên mặt phân cách giữa nước và dầu. Cái phễu này đầy dầu và hạ xuống đĩa giống như một vòi rồng chúc xuống. Đúng lúc dầu chạm vào đĩa, toàn bộ khối dầu bị đánh tan vào trong nước.

Thú vị hơn nữa là cách tạo xoáy thẳng trong không khí. Không khí nằm trên mặt nước được làm quay bằng một cánh quạt đặc biệt quay nhanh đặt ở một độ cao nào đó phía trên mặt nước (Hình 10). Xoáy không khí hút nước dọc theo trục của nó và nâng nước lên thành một vòi rồng vươn tận tới cánh quạt.

![Hình 10. Tạo xoáy thẳng trong không khí phía trên mặt nước bằng cánh quạt quay nhanh.](/public/kvant/1971-04/figures/scan-0027.jpg)

Các vòng xoáy trong không khí được trình diễn nhờ thiết bị của Tait. Nó gồm một cái hộp (Hình 11) có mặt sau căng da, còn mặt trước khoét lỗ cạnh sắc. Hình dạng lỗ có thể thay đổi tùy ý (bằng cách lắp các tấm chắn): tròn, elip, tứ giác, v.v.

Trong hộp đặt hai bình: một bình đựng axit clohydric, bình kia đựng dung dịch amoniac. Do đó bên trong tạo thành lớp sương dày gồm các hạt amoni clorua. Đập tay hoặc búa gỗ vào mặt da căng, ta đẩy nhanh ra khỏi hộp một khối không khí mang theo sương amoni clorua. Khối này trượt giữa không khí đứng yên xung quanh, kéo nó vào chuyển động xoáy, còn bản thân tự cuộn lại thành một vòng xoáy rất dễ nhìn thấy nhờ lớp sương chứa bên trong. Khi đó hiển nhiên không khí quanh vòng quay sao cho người quan sát nhìn vào lỗ thiết bị thấy khối không khí lao về phía mình từ giữa vòng. Do đó vòng mới hình thành phải chuyển động ra xa lỗ thiết bị.

![Hình 11. Thiết bị của Tait tạo vòng xoáy trong không khí với các lỗ hình tròn, elip, vuông.](/public/kvant/1971-04/figures/scan-0027.jpg)

Ta đã trình bày trên hình sự tương tác của nhiều xoáy thẳng. Theo dõi các vòng lao ra từ thiết bị Tait, bạn có thể quan sát các trường hợp tương tác giữa các vòng xoáy. Bạn thấy các vòng tiến lại gần nhau theo phương bên thì đẩy nhau, còn khi đuổi theo nhau thì xuyên qua nhau. Trường hợp thú vị này đã được Helmholtz nghiên cứu lý thuyết kỹ lưỡng. Ông chỉ ra rằng vòng đi sau phải thu nhỏ kích thước và tăng vận tốc, còn vòng đi trước phải nở to kích thước và giảm vận tốc. Điều đó tiếp diễn cho tới khi vòng sau chui xuyên qua vòng trước. Sau đó vòng trước trở thành vòng sau và hiện tượng lặp lại. Tiếc rằng màn chơi đùa như vậy của hai vòng rất hiếm khi quan sát được, chỉ khi chúng được tạo ra thật khéo.

Việc vòng xoáy mang theo không khí quay nhanh quanh nó có thể được ta phát hiện ngay tức khắc bằng cách hướng nó vào một ngọn nến đang cháy. Bạn thấy ngọn nến đặt ở xa thiết bị tắt phụt mỗi khi vòng chạm vào ngọn lửa. Tôi nhớ thời niên thiếu mình từng thắc mắc giải thích vì sao bắn hạt nổ từ súng đồ chơi lại có thể dập tắt ngọn nến ở khá xa. Giờ tôi đã hiểu rõ nguyên nhân: từ nòng súng lao ra một vòng xoáy có thể đi khá xa mà không biến dạng.

Cho tới đây chúng ta mới tạo các vòng từ lỗ tròn. Hãy thử tạo chúng từ lỗ elip và lỗ vuông. Ta thấy các vòng không giữ nguyên hình dạng của lỗ, mà dao động, cố gắng chuyển về vòng tròn — hóa ra đó là dạng ổn định duy nhất của dây xoáy kín.

Bây giờ xét tác dụng của các vật lạ lên vòng xoáy. Khi đưa các vật rắn lại gần vòng đang chuyển động từ phía bên, ta thấy chúng đẩy vòng ra xa. Nhưng nếu vòng lao vào một mặt phẳng cố định song song với mặt phẳng vòng, thì khi tiến lại gần mặt phẳng đó nó ngày càng nở rộng ra, có thể nói là trải rộng trên mặt phẳng. Nếu ta cho vòng lao trúng một lưỡi dao có mặt phẳng chứa trục vòng, thì lưỡi dao cắt vòng thành hai nửa vòng mà hai đầu trượt trên bề mặt dao; nhưng sau khi đi qua lưỡi dao, hai đầu lại khép vào nhau và vòng được khôi phục nguyên vẹn.

Ngoài các vòng khói trong không khí, người ta còn quan sát được các vòng không khí trong nước. Hiện tượng thú vị này thoạt nhìn có vẻ nghịch lý nhưng giải thích rất đơn giản: do lực ly tâm, áp suất trên trục vòng xoáy giảm đi đáng kể. Nếu khi tạo vòng xoáy ta đưa vài bọt khí vào nước, chúng sẽ lập tức chui vào nơi trong chất lỏng có áp suất nhỏ nhất, tức là đúng trục vòng, và ở lại đó suốt thời gian vòng chuyển động trong nước, mặc dù không khí nhẹ hơn nước tới 800 lần.

Tôi sẽ giới thiệu thiết bị tạo vòng không khí trong nước — bản cải tiến thiết bị của Giáo sư Osborne Reynolds. Có một bể kính lớn (Hình 12) đổ đầy nước. Nhúng vào bể một ống thủy tinh rộng uốn vuông góc. Đầu trên ống nhô khỏi mặt nước nối với một quả bóng cao su giúp đẩy không khí vào ống để tống nước ra ngoài. Bóp nhanh quả bóng, ta đẩy một cột nước ra khỏi nhánh ngang của ống sao cho không khí gần tới đầu dưới ống nhưng chưa thoát ra nhiều. Cột nước khi lao vào nước tĩnh xung quanh sẽ cuộn thành vòng xoáy. Đồng thời cùng với nước có một vài bọt khí bị đẩy ra. Chúng vỡ thành các bọt nhỏ xếp dọc theo trục vòng. Nhờ các bọt này mà vòng xoáy hiện ra rất rõ: trông như được xâu bằng những hạt cườm lấp lánh. Đi suốt chiều dài bể, các vòng đập vào thành đối diện rồi nở rộng và biến mất.

![Hình 12. Thiết bị tạo vòng xoáy không khí trong nước (cải tiến từ thiết bị của O. Reynolds).](/public/kvant/1971-04/figures/scan-0028.jpg)

Nhờ thiết bị của mình ta cũng có thể minh họa rõ rệt sự phản xạ của các vòng tại mặt thoáng nước. Chỉ cần xoay ống sao cho đầu dưới hơi hướng lên trên. Vòng xoáy khi tiến tới mặt thoáng chất lỏng sẽ phản xạ khỏi đó với góc tới bằng góc phản xạ.

Vì các chất lỏng thực có độ nhớt và cọ xát với thành bình chứa chúng, nên khi chuyển động chúng luôn bị lấp đầy bởi các dây xoáy. Helmholtz chỉ ra rằng khối chất lỏng trong bất kỳ chuyển động tưởng tượng nào cũng có thể coi như chứa đầy liên tục các dây xoáy, và ông đã cung cấp công cụ để nghiên cứu chuyển động của các dây xoáy đó.

### Tiểu sử ngắn gọn các nhà khoa học được nhắc đến trong bài giảng của N. E. Zhukovsky

- **Euler** — nhà toán học lớn nhất thế kỷ XVIII, viện sĩ Viện Hàn lâm Petersburg, một trong những người sáng lập cơ học giải tích. Laplace gọi Euler là cha đẻ của giải tích toán học hiện đại.
- **Poinsot** — nhà khoa học Pháp, nhà toán học và cơ học. Năm 1834 ông tìm ra lời giải hình học thanh lịch cho một số bài toán cơ bản của động lực học vật quay.
- **Helmholtz** — nhà vật lý và toán học Đức lỗi lạc thế kỷ XIX. Ông nổi tiếng nhờ các công trình về âm học (bộ cộng hưởng Helmholtz) và nhiệt động lực học. Ông cũng là người sáng lập lý thuyết xoáy.
- **Cauchy** — nhà khoa học Pháp cuối thế kỷ XVIII — nửa đầu thế kỷ XIX, xứng đáng được coi là một trong những người sáng lập toán học hiện đại. Ông để lại hơn 800 công trình thuộc đủ mọi ngành toán học.
- **Shvedov F. N.** [nguyên bản tr. 29 in nhầm là *В. Ф.*] — giáo sư Đại học Odessa, chuyên gia nổi tiếng về thủy động lực học chất lỏng nhớt (nửa sau thế kỷ XIX).
- **Tait** — giáo sư vật lý tại Edinburgh (Anh, nửa sau thế kỷ XIX).
- **Reynolds** — giáo sư Trường Cao đẳng Owens tại Manchester (Anh, nửa sau thế kỷ XIX). Nổi tiếng với các công trình về thủy động lực học.

[^5]: Bài giảng này được in lần đầu năm 1892; nó có mặt trong *Tuyển tập các công trình của N. E. Zhukovsky* (tập VII, NXB Gostekhizdat, M.–L., 1950, tr. 132–149).
[^6]: Ý nói công trình của Helmholtz về các phương trình thủy động lực học tương ứng với các chuyển động xoáy.

## Các bài toán về bánh xe {#bai-7}

*Bài toán ngắn · Kvant 1971, Số 4 · tr. 29 · Vật lý*

1. Một bánh xe lăn xuống một mặt phẳng nghiêng nhẹ. Vì chuyển động của bánh xe kèm theo tổn hao năng lượng tại điểm tiếp xúc với mặt phẳng, nên ngay cả khi không có lực cản không khí, từ một thời điểm nào đó bánh xe sẽ lăn đều. Từ đó suy ra lực $$\vec{R}$$ mà mặt phẳng tác dụng lên bánh xe phải hướng thẳng đứng lên trên và bằng trọng lực $$\vec{P}$$. Nhưng khi đó lực $$\vec{R}$$ lại gây ra mômen quay đối với tâm $$O$$, và do đó bánh xe sẽ không quay đều mà quay nhanh dần!

Hãy gỡ rối nghịch lý này.

![Hình minh họa. Bánh xe lăn xuống mặt phẳng nghiêng nhẹ dưới tác dụng của trọng lực P và phản lực R.](/public/kvant/1971-04/figures/scan-0029.jpg)

*(Xem tiếp ở trang 34.)*

## Hiệu ứng Doppler {#bai-8}

*L. G. Aslamazov · Kvant 1971, Số 4 · tr. 30–32 · Vật lý*

![Hình mở đầu. Hệ thống các vòng sóng do một nguồn chuyển động phát ra.](/public/kvant/1971-04/figures/scan-0030.jpg)

Trong giai thoại nổi tiếng về nhà vật lý trứ danh Robert Wood, người ta kể rằng khi xe ô tô của Wood vượt ngã tư lúc đèn đỏ và bị chặn lại, Wood giải thích sai sót của mình với cảnh sát bằng hiệu ứng Doppler: đối với người quan sát đang chuyển động, tần số ánh sáng từ nguồn thay đổi nên tín hiệu đèn giao thông trông đối với ông có màu xanh lá. Người ta bảo viên cảnh sát không phải kẻ ngoại đạo. Ông ta biết rõ rằng sự thay đổi tần số đáng kể chỉ có thể xảy ra khi vận tốc ô tô rất lớn, gần bằng vận tốc ánh sáng. Do đó cảnh sát không tranh cãi với nhà vật lý nổi tiếng mà chỉ phạt ông vì tội chạy quá tốc độ. Tuy câu chuyện bổ ích này có thể khiến người ta hết muốn giải thích mọi thứ trong đời bằng hiệu ứng Doppler, song hầu như ai cũng từng gặp hiệu ứng này. Khi một đoàn tàu đang kéo còi vượt qua ta hay một chiếc máy bay bay vút trên đầu, ta nghe thấy âm thanh đột ngột đổi tông. Đó cũng chính là hiệu ứng Doppler.

Nhưng tại sao tần số âm thanh của một nguồn chuyển động lại thay đổi? Ta hãy tìm hiểu. Hãy vẽ bức tranh các sóng do một nguồn chuyển động phát ra. Tốc độ truyền âm trong môi trường không phụ thuộc vào vận tốc của nguồn, nên bức tranh sóng sẽ là tập hợp các đường tròn có tâm dịch chuyển dần theo chiều chuyển động của nguồn (hình mở đầu bài viết). Bây giờ giả sử người quan sát đứng phía sau nguồn, sao cho nguồn đang rời xa người đó với vận tốc $$v$$. Giả sử ban đầu khoảng cách giữa nguồn và người quan sát bằng $$u$$ ($$u$$ là tốc độ truyền âm). Khi đó sau $$1$$ giây, khoảng cách giữa họ là $$u + v$$ và trên khoảng cách này chứa toàn bộ $$\omega$$ cực đại sóng do nguồn phát ra trong một đơn vị thời gian ($$\omega$$ là tần số âm). Trong $$1$$ giây, tới được người quan sát chỉ là những cực đại lúc đầu nằm trong khoảng cách $$u$$ tính từ người đó. Do đó tần số âm $$\omega_1$$ mà người quan sát thu được sẽ nhỏ hơn, với

$$\dfrac{\omega_1}{\omega} = \dfrac{u}{u + v}, \qquad \text{từ đó} \qquad \omega_1 = \omega \dfrac{1}{1 + \dfrac{v}{u}}.$$

Nếu nguồn tiến lại gần người quan sát, ta cũng thu được tương tự

$$\omega_1 = \omega \dfrac{1}{1 - \dfrac{v}{u}}.$$

Nếu không phải nguồn mà là máy thu âm chuyển động, thì về mặt định tính cũng xảy ra sự thay đổi tần số như vậy, nhưng về mặt định lượng kết quả hơi khác một chút. Nếu máy thu tiến lại gần nguồn với vận tốc $$v$$, thì trong $$1$$ giây nó không đi qua $$\omega$$ cực đại mà đi qua số cực đại lớn hơn $$\omega_2$$, trong đó $$\dfrac{\omega_2}{\omega} = \dfrac{u + v}{u}$$, suy ra

$$\omega_2 = \omega\left(1 + \dfrac{v}{u}\right).$$

Nếu máy thu rời xa nguồn, nó sẽ ghi nhận tần số nhỏ hơn:

$$\omega_2 = \omega\left(1 - \dfrac{v}{u}\right).$$

Sự thay đổi tần số này khi nguồn hoặc máy thu chuyển động gọi là *hiệu ứng Doppler*. Quy ước trong cả hai trường hợp $$v$$ dương khi khoảng cách tăng lên, ta có thể viết:

$$\omega_1 = \dfrac{\omega}{1 + \dfrac{v}{u}}, \qquad \omega_2 = \omega\left(1 - \dfrac{v}{u}\right).$$

Nếu vận tốc nguồn nhỏ so với tốc độ âm, thì dùng công thức tính gần đúng có thể thay $$\dfrac{1}{1 + \dfrac{v}{u}}$$ gần bằng $$1 - \dfrac{v}{u}$$[^7], và khi đó $$\omega_1 \approx \omega_2$$. Tuy nhiên trong kỹ thuật hiện đại, không hiếm khi vận tốc nguồn hoặc máy thu không hề nhỏ so với tốc độ âm (chẳng hạn vận tốc máy bay), và khi đó hiệu ứng Doppler trong hai trường hợp là khác nhau rõ rệt.

Bây giờ, khi đã hiểu rõ hiệu ứng Doppler đối với sóng âm, tưởng như chẳng có gì đơn giản hơn là viết ngay các công thức tương tự cho ánh sáng — chỉ việc thay tốc độ âm $$u$$ bằng tốc độ ánh sáng $$c$$ ở khắp nơi là xong. Nhưng ở đây ta gặp một tình huống kỳ lạ: những công thức như thế không thể đúng được, vì chúng mâu thuẫn với *nguyên lý tương đối Galilei*.

Theo nguyên lý này, không thể phân biệt chuyển động thẳng đều với trạng thái đứng yên; nói cách khác, mọi hiện tượng vật lý phải diễn ra giống nhau và mọi thí nghiệm vật lý phải cho cùng một kết quả trong mọi hệ tọa độ chuyển động đều đối với nhau (tức là trong các hệ quán tính). Thế nhưng ta có thể xét trường hợp nguồn chuyển động còn người quan sát đứng yên ngay trong hệ quy chiếu chuyển động cùng với nguồn, và khi đó theo công thức của chúng ta thì độ biến thiên tần số ánh sáng trong hai hệ sẽ khác nhau.

Đối với sự truyền âm, điều đó không làm ta băn khoăn. Bởi ở đây, ngoài nguồn và máy thu còn có vai trò của môi trường truyền âm. Nguồn tiến lại gần máy thu và máy thu tiến lại gần nguồn cho kết quả khác nhau chính vì trong trường hợp đầu nguồn chuyển động trong môi trường còn máy thu đứng yên đối với môi trường, còn trong trường hợp sau nguồn đứng yên đối với môi trường còn máy thu chuyển động trong đó. Đó dĩ nhiên là hai thí nghiệm khác nhau, nên tự nhiên chúng cho hai kết quả khác nhau. Đẳng thức $$\omega_1 \approx \omega_2$$ chỉ là gần đúng[^8]. Nhưng ánh sáng lại truyền trong chân không, nên ở đó không thể có chuyện như vậy. Và dù thoạt đầu có vẻ nghịch lý đến đâu, chỉ có một lối thoát duy nhất: phải giả thiết rằng tần số riêng $$\omega$$ của nguồn là khác nhau khi nó chuyển động và khi nó đứng yên, do sự co dãn thời gian tương đối tính (như người ta gọi trong thuyết tương đối).

Thuyết tương đối của Einstein, khi tính đến sự co dãn thời gian này, cho ra các công thức đúng cho hiệu ứng Doppler. Những công thức đó ngày nay đã được vô số thí nghiệm xác nhận, và hiệu ứng Doppler trở thành công cụ mạnh mẽ để nghiên cứu thế giới xung quanh ta. Thật đáng kinh ngạc, chính biểu hiện của nó đối với trường hợp mà cách đây hơn một trăm năm giáo sư Christian Doppler ở Đại học Vienna lần đầu đề xuất (ông khẳng định ánh sáng phát ra từ một ngôi sao đang rời xa ta phải dịch về phía đầu đỏ của quang phổ) đã trở thành bằng chứng quan trọng cho một trong những kết quả thú vị nhất của vật lý hiện đại — kết luận rằng Vũ trụ của chúng ta đang giãn nở không ngừng.

[^7]: Hãy kiểm chứng điều này, chẳng hạn với $$\dfrac{v}{u} = 0{,}01; 0{,}05; 0{,}1; 0{,}2$$ [nguyên bản in nhầm là $$\dfrac{u}{v}$$].
[^8]: Nói chính xác hơn: $$\omega_1 = \omega_2$$ chính xác tới các số hạng bậc nhất (tức là các số hạng chứa $$\dfrac{v}{c}$$ lũy thừa bậc nhất).

## Các bài toán M76–M80; Ф88–Ф92 {#bai-9}

*Chuyên mục bài toán của Kvant · Trang 33–34 · N. B. Vasilyev, I. F. Sharygin, A. S. Shvarts, A. D. Gladun, L. G. Aslamazov, S. N. Domozhakov*

**M76.** Trong một nhóm gồm $$n$$ người, bất kỳ hai người nào không quen nhau đều có đúng hai người quen chung, còn bất kỳ hai người nào quen nhau thì có không quá hai người quen chung. Hãy chứng minh rằng trong nhóm này, mỗi người đều quen với cùng một số người như nhau.

**M77.** Độ dài hai cạnh của một tam giác là $$10$$ và $$15$$. Hãy chứng minh rằng đường phân giác của góc xen giữa hai cạnh đó không lớn hơn $$12$$.

*N. B. Vasilyev*

**M78.** Hãy chứng minh rằng mọi số nguyên không âm đều có thể biểu diễn dưới dạng

$$\frac{(x + y)^2 + 3x + y}{2},$$

trong đó $$x$$ và $$y$$ là các số nguyên không âm, và sự biểu diễn đó là duy nhất.

**M79.** Hai điểm $$P$$ và $$Q$$ chuyển động trên hai đường thẳng cắt nhau với cùng một vận tốc không đổi $$v$$. Hãy chứng minh rằng trên mặt phẳng tồn tại một điểm cố định $$A$$ sao cho khoảng cách từ $$A$$ đến hai điểm $$P$$ và $$Q$$ luôn bằng nhau tại mọi thời điểm.

*I. F. Sharygin*

**M80.** Trong một bảng kích thước $$m \times n$$ có điền các số tùy ý. Người ta được phép đồng thời đổi dấu tất cả các số trong một cột bất kỳ hoặc tất cả các số trong một hàng bất kỳ. Hãy chứng minh rằng bằng cách lặp lại phép biến đổi này một số lần, có thể thu được một bảng mà tổng các số trong mọi cột và tổng các số trong mọi hàng đều không âm.

*A. S. Shvarts*

**Ф88.** Một bình chứa một phần thủy ngân chuyển động với gia tốc ngang không đổi, do đó mặt thoáng của thủy ngân nghiêng với phương ngang một góc không đổi nào đó. Phía trên bình được đậy kín bằng nắp. Góc nghiêng này sẽ thay đổi như thế nào nếu người ta đổ nước vào đầy tới tận nắp bình?

**Ф89.** Cường độ điện trường trong một sóng điện từ có tần số $$\omega = 2 \cdot 10^{16}\text{ s}^{-1}$$, bị biến điệu biên độ với tần số $$\Omega = 2 \cdot 10^{15}\text{ s}^{-1}$$, biến thiên theo thời gian theo quy luật

$$E = a(1 + \cos \Omega t)\cos \omega t,$$

trong đó $$a$$ là hằng số. Hãy xác định năng lượng của các electron bị sóng này bật ra khỏi các nguyên tử hiđrô dạng khí có năng lượng ion hóa $$W = 13{,}5\text{ eV}$$.

Nguyên tử hấp thụ ánh sáng đơn sắc có tần số $$f$$ theo từng phần (lượng tử) năng lượng bằng $$\hbar f$$, trong đó $$\hbar = 1{,}05 \cdot 10^{-27}\text{ erg}\cdot\text{s}$$ là hằng số Planck.

*A. D. Gladun, L. G. Aslamazov*

**Ф90.** Một khối khí lý tưởng khối lượng $$m$$, đang ở nhiệt độ $$T$$, được làm lạnh đẳng tích sao cho áp suất giảm đi $$n$$ lần. Sau đó khối khí dãn nở đẳng áp. Ở trạng thái cuối, nhiệt độ của nó bằng nhiệt độ ban đầu. Hãy xác định công do khối khí thực hiện. Khối lượng mol của khí là $$\mu$$.

**Ф91.** Để cấp điện cho một thiết bị, cần điều chỉnh điện áp ở đầu vào của nó càng chính xác càng tốt. Để làm điều này, người ta sử dụng hai biến trở mắc như hình 1. Chiều dài của hai biến trở bằng nhau, nhưng điện trở của biến trở này gấp $$10$$ lần điện trở của biến trở kia. Phải thao tác như thế nào để điều chỉnh điện áp được chính xác nhất? Độ chính xác khi điều chỉnh điện áp tăng lên bao nhiêu lần so với trường hợp chỉ sử dụng một biến trở? Phải mắc hai biến trở như thế nào nếu muốn cấp điện cho thiết bị bằng cách điều chỉnh chính xác không phải điện áp mà là cường độ dòng điện?

![Hình 1: Sơ đồ mắc hai biến trở có điện trở R1 và R2 = 10R1 cùng vôn kế V và thiết bị cần cấp điện](/public/kvant/1971-04/figures/scan-0034.jpg)

**Ф92.** Một cái vòng khối lượng $$m$$ đứng trên một tấm ván khối lượng $$M$$ (hình 2). Hệ số ma sát giữa tấm ván và vòng là $$k$$. Tấm ván nằm trên một chiếc bàn nhẵn. Tấm ván sẽ chuyển động với gia tốc bằng bao nhiêu nếu người ta kéo vòng bằng một lực $$F$$ (tác dụng tiếp tuyến ở điểm cao nhất của vòng)?

*S. N. Domozhakov*

![Hình 2: Vòng tròn khối lượng m đặt trên tấm ván khối lượng M, chịu tác dụng của lực ngang F tại điểm cao nhất](/public/kvant/1971-04/figures/scan-0034.jpg)

## Lời giải các bài toán M28–M30; Ф41, Ф42, Ф44–Ф47 {#bai-10}

*Chuyên mục bài toán của Kvant · Lời giải · Trang 35–42 · N. B. Vasilyev, I. Sh. Slobodetsky*

Trong số báo này chúng tôi đăng lời giải các bài toán M28–M30.

### M28

*(Tiếp theo lời giải, xem «Kvant» № 3, tr. 33).* Xin nhắc lại rằng chúng ta đã ký hiệu $$f_1(n)$$ là số nguyên nhỏ nhất lớn hơn hoặc bằng $$\log_2 n$$ (nó bằng số lần thử ít nhất để tìm ra **một** quả cầu phóng xạ trong $$n$$ quả), và ký hiệu $$f_2(n)$$ là số lần thử ít nhất để tìm ra **hai** quả cầu phóng xạ trong $$n$$ quả.

Hình 1 trình bày cách tìm ra $$2$$ quả cầu trong $$7$$ quả sau $$5$$ lần thử.

![Hình 1: Sơ đồ cây chỉ ra cách chọn đúng 2 quả cầu phóng xạ trong 7 quả sau 5 lần thử](/public/kvant/1971-04/figures/scan-0035.jpg)

Khẳng định của bài toán M28a) là $$f_2(19) \le 8$$ (học sinh lớp 8 *V. Krivitsky* từ làng Kletnoye, tỉnh Minsk đã gửi lời giải đúng cho bài này); còn M28b) tương đương với khẳng định $$f_2(11) \ge 7$$. Dưới đây chúng tôi chứng minh ngắn gọn rằng $$f_2(6) \ge 5$$; $$f_2(8) \ge 6$$; $$f_2(11) \ge 7$$; $$f_2(10) \le 6$$; $$f_2(15) \le 7$$; $$f_2(21) \le 8$$. Những độc giả muốn tự kiểm chứng rằng tất cả các con số ở dòng cuối của bảng trang 35 đều đúng sẽ cần chứng minh thêm rằng $$f_2(16) \ge 8$$; $$f_2(22) \le 8$$; $$f_2(23) \ge 9$$; $$f_2(25) \le 9$$ (quả thật, rõ ràng hàm $$f_2$$ không giảm, tức là nếu $$m > n$$ thì $$f_2(m) \ge f_2(n)$$, vì vậy chỉ cần chỉ ra đúng những giá trị $$n$$ mà tại đó $$f_2(n+1)$$ lớn hơn hẳn $$f_2(n)$$).

| $$n$$ | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 |
| :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| $$\frac{n(n-1)}{2}$$ | 3 | 6 | 10 | 15 | 21 | 28 | 36 | 45 | 55 | 66 | 78 | 91 | 105 | 120 | 136 | 153 | 171 | 190 | 210 | 231 | 253 | 276 | 300 |
| $$f_1(n)$$ | 2 | 2 | 3 | 3 | 3 | 3 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 5 |
| $$f_1\!\left(\frac{n(n-1)}{2}\right)$$ | 2 | 3 | 4 | 4 | 5 | 5 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 9 | 9 |
| $$f_2(n)$$ | 2 | 3 | 4 | 5 | 5 | 6 | 6 | 6 | 7 | 7 | 7 | 7 | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 9 | 9 | 9 |

Trước khi chứng minh các bất đẳng thức đã hứa, lưu ý rằng việc xác định giá trị chính xác của $$f_2(n)$$ với mọi $$n$$ trong bài toán này, cũng như trong nhiều bài toán tương tự khác, không quá thú vị. Vấn đề là thuật toán tương ứng để tách hai quả cầu dường như rất phức tạp. Mặt khác, dễ dàng chỉ ra những thuật toán hoàn toàn đơn giản, chỉ đòi hỏi số lần thử lớn hơn $$f_2(n)$$ một chút. Chẳng hạn, nếu thoạt tiên tìm ra một quả cầu phóng xạ, loại bỏ nó, rồi từ các quả còn lại tìm quả thứ hai thì sẽ mất không quá $$f_1(n) + f_1(n-1)$$ lần thử; mà như dễ dàng chứng minh, hiệu số $$f_1(n) + f_1(n-1) - f_1(C_n^2)$$ luôn không lớn hơn $$2$$, do đó hiệu số $$f_1(n) + f_1(n-1) - f_2(n)$$ cũng không lớn hơn $$2$$. Trong các bài toán thực tế kiểu này, nếu bản thân số lần thử $$k$$ không quá nhỏ, thêm một hoặc hai lần thử thừa thường không đóng vai trò đáng kể, miễn là cách kiểm tra đơn giản hơn (chẳng hạn, với $$n = 15$$ ta không thể đưa nổi một sơ đồ tương tự hình 1 lên trang tạp chí, và việc đọc mô tả cách kiểm tra cũng không hề dễ).

Dưới đây chúng ta dùng các ký hiệu: dấu «$$-$$» biểu thị trong nhóm được kiểm tra không có quả cầu phóng xạ nào, còn dấu «$$+$$» biểu thị có ít nhất một quả.

**Không thể tìm ra 2 quả cầu trong 6 quả sau 4 lần thử.** Giả sử lần thử đầu tiên kiểm tra một nhóm gồm $$6 - q$$ quả cầu, trong đó $$q = 2, 3, 4$$ hoặc $$5$$. Khi đó kết quả «$$-$$» tương ứng với $$C_q^2$$ khả năng (cả hai quả cầu phóng xạ đều nằm trong $$q$$ quả còn lại), còn kết quả «$$+$$» tương ứng với $$(C_6^2 - C_q^2)$$ khả năng. Một trong hai số này chắc chắn lớn hơn $$2^3 = 8$$.

**Không thể tìm ra 2 quả cầu trong 8 quả sau 5 lần thử.** Nếu $$C_q^2 < 2^4 = 16$$ và $$C_8^2 - C_q^2 < 16$$, thì $$q$$ chỉ có thể bằng $$6$$. Nếu xảy ra kết quả «$$-$$», ta còn lại bài toán tìm $$2$$ quả cầu trong $$6$$ quả, điều này không thể làm được trong $$4$$ lần thử.

**Không thể tìm ra 2 quả cầu trong 11 quả sau 6 lần thử.** Nếu $$C_q^2 < 2^5 = 32$$ và $$C_{11}^2 - C_q^2 < 32$$, thì $$q = 8$$, nhưng ta đã biết $$f_2(8) \ge 6$$.

**Có thể tìm ra 2 quả cầu trong 10 quả sau 6 lần thử.** Lần thử đầu tiên kiểm tra nhóm gồm $$4$$ quả cầu $$\{1\text{–}4\}$$:
- «$$-$$»: tìm $$2$$ quả cầu trong $$6$$ quả $$\{5\text{–}10\}$$ sau $$5$$ lần thử.
- «$$+$$»: kiểm tra $$\{4\text{–}6\}$$.
  - «$$+-$$»: tìm $$2$$ quả cầu trong $$7$$ quả $$\{1\text{–}3, 7\text{–}10\}$$ sau $$4$$ lần thử, biết trước rằng nhóm $$\{1\text{–}3\}$$ cho kết quả «$$+$$» (xem nửa bên trái của hình 1).
  - «$$++$$»: kiểm tra $$\{5, 6\}$$.
    - «$$++-$$»: tìm $$1$$ quả cầu trong $$\{1\text{–}3, 7\text{–}10\}$$ sau $$3$$ lần thử (đồng thời kết hợp với quả đã biết).
    - «$$+++$$»: tìm $$1$$ quả cầu trong $$\{5, 6\}$$ sau $$1$$ lần thử và $$1$$ quả cầu trong $$\{1\text{–}4\}$$ sau $$2$$ lần thử.

**Có thể tìm ra 2 quả cầu trong 15 quả sau 7 lần thử.** Lần thử đầu tiên kiểm tra $$\{1\text{–}5\}$$:
- «$$+$$»: kiểm tra $$\{5\text{–}9\}$$.
  - «$$+-$$»: tìm $$2$$ quả cầu trong $$10$$ quả $$\{1\text{–}4, 10\text{–}15\}$$ sau $$5$$ lần thử, biết rằng $$\{1\text{–}4\}$$ cho kết quả «$$+$$» (xem trường hợp $$10$$ quả, nhánh «$$+$$»).
  - «$$++$$»: kiểm tra $$\{5\}$$.
    - «$$+++$$»: tìm $$1$$ quả cầu trong $$\{1\text{–}4, 6\text{–}15\}$$ sau $$4$$ lần thử.
    - «$$++-$$»: tìm $$1$$ quả cầu trong $$\{1\text{–}4\}$$ sau $$2$$ lần thử và $$1$$ quả cầu trong $$\{6\text{–}9\}$$ sau $$2$$ lần thử.

**Có thể tìm ra 2 quả cầu trong 21 quả sau 8 lần thử.** Lần thử đầu tiên kiểm tra $$\{1\text{–}6\}$$. Ngoài các phép thử hiển nhiên, ta lưu ý nhánh «$$+-$$»: tìm $$2$$ quả cầu trong $$15$$ quả $$\{1\text{–}5, 12\text{–}21\}$$ sau $$6$$ lần thử, biết rằng $$\{1\text{–}5\}$$ cho kết quả «$$+$$» (xem trường hợp $$15$$ quả, nhánh «$$+$$»); và nhánh «$$++--$$»: tìm $$1$$ quả trong $$\{1\text{–}4\}$$ sau $$2$$ lần thử và $$1$$ quả trong $$\{8\text{–}11\}$$ sau $$2$$ lần thử.

### M29

*Có $$n$$ đồng xu giống hệt nhau nằm trên bàn, tạo thành một chuỗi khép kín (xem hình 2). Một đồng xu cùng kích thước sẽ quay bao nhiêu vòng trong thời gian nó lăn đúng một vòng xung quanh phía ngoài toàn bộ chuỗi như trên hình vẽ? Đáp số thay đổi thế nào nếu đồng xu $$M$$ có bán kính khác bán kính mỗi đồng xu trong chuỗi $$k$$ lần?*

![Hình 2: Một chuỗi khép kín các đồng xu giống nhau và đồng xu M lăn dọc theo mặt ngoài](/public/kvant/1971-04/figures/scan-0037.jpg)

Hãy chọn bán kính của các đồng xu tạo thành chuỗi làm đơn vị. Từ hình 3 ta thấy rằng, trong thời gian đồng xu bán kính $$k$$ lăn qua một cung $$\alpha$$ của đường tròn cố định bán kính $$1$$, nó quay được một góc $$\alpha\left(1 + \frac{1}{k}\right)$$: trên hình này hai bán kính $$MA$$ và $$M'A''$$ song song với nhau, $$\angle A''M'B = \angle AOB = \alpha$$, và vì hai cung $$\widehat{A'B}$$ và $$\widehat{AB}$$ có độ dài bằng nhau nên $$\angle BMA' = \frac{\alpha}{k}$$; do đó toàn bộ góc $$\angle A''MA'$$ mà đồng xu $$M$$ đã quay bằng $$\alpha + \frac{\alpha}{k}$$ (đặc biệt khi $$k = 1$$ góc này bằng $$2\alpha$$).

![Hình 3: Sơ đồ đồng xu bán kính k lăn dọc theo cung góc alpha của đường tròn cố định bán kính 1](/public/kvant/1971-04/figures/scan-0037.jpg)

Bây giờ ta tìm tổng các cung gồm những điểm của các đồng xu cố định mà đồng xu $$M$$ đã tiếp xúc khi lăn quanh chuỗi. Gọi $$O_1, O_2, \dots, O_n$$ là tâm của các đồng xu trong chuỗi. Tổng các cung nằm bên trong đa giác $$O_1 O_2 \dots O_n$$ bằng tổng các góc trong của nó, tức là $$\pi(n - 2)$$. Do đó, tổng các cung nằm bên ngoài đa giác bằng $$2\pi n - \pi(n - 2) = \pi(n + 2)$$. Từ đại lượng này ta còn phải trừ đi tổng các cung nằm trong các chỗ lõm giữa hai đồng xu kề nhau mà đồng xu $$M$$ không lọt vào tới. Tại mỗi trong $$n$$ chỗ lõm đó, tổng hai cung bị bỏ lỡ bằng $$\frac{2\pi}{3}$$ khi $$k = 1$$ (hình 4a) và bằng $$2\arccos\frac{1}{k+1}$$ trong trường hợp tổng quát (hình 4b).

![Hình 4a và 4b: Các cung bị bỏ qua trong chỗ lõm giữa hai đồng xu kề nhau khi k = 1 và trong trường hợp tổng quát](/public/kvant/1971-04/figures/scan-0037.jpg)

Vậy tổng các cung mà đồng xu $$M$$ thực sự lăn qua bằng $$\pi(n + 2) - \frac{2\pi n}{3}$$ (trong trường hợp tổng quát là $$\pi(n + 2) - 2n\arccos\frac{1}{k+1}$$). Để tìm số vòng quay cần tìm, ta nhân đại lượng này với $$2$$ (trong trường hợp tổng quát với $$1 + \frac{1}{k}$$) rồi chia cho $$2\pi$$.

**Đáp số.** $$\left(\frac{n}{3} + 2\right)$$ vòng khi $$k = 1$$;

$$\frac{k+1}{2k}\left(n - \frac{2}{\pi} n \arccos\frac{1}{k+1} + 2\right)$$

vòng trong trường hợp tổng quát ($$n \ge 3$$).

Trong lời giải này, chúng ta đã sử dụng (khi tính «phần bị mất» trong các chỗ lõm giữa hai đồng xu) giả thiết rằng đồng xu $$M$$ lần lượt lăn qua **tất cả** $$n$$ đồng xu, không bỏ sót đồng xu nào. Như độc giả *A. Virovlyansky* từ Gorky đã nhận xét rất đúng khi gửi lời giải cho chúng tôi, điều kiện này là cần thiết để bài toán có đáp số xác định. Đối với những chuỗi có «khe hẹp» (xem hình 5), hiển nhiên không thể chỉ dựa vào số $$n$$ mà biết đồng xu $$M$$ quay được bao nhiêu. Một điều kiện đủ, nhưng không cần thiết, để bài toán giải được là: *đa giác $$O_1 O_2 \dots O_n$$ lồi*.

![Hình 5: Chuỗi đồng xu có khe hẹp khiến đồng xu lăn không thể đi qua toàn bộ các đồng xu](/public/kvant/1971-04/figures/scan-0038.jpg)

Các em hãy thử nghĩ xem làm thế nào để nhận được đáp số nếu thay vì một chuỗi khép kín, chỉ có đúng một đồng xu, hai đồng xu tiếp xúc nhau, hoặc nói chung một chuỗi hở gồm $$n$$ đồng xu $$O_1, \dots, O_n$$ trong đó $$O_k$$ tiếp xúc với $$O_{k+1}$$, được sắp xếp sao cho $$M$$ có thể lăn qua lại dọc theo toàn bộ các đồng xu theo thứ tự: $$O_1, O_2, \dots, O_{n-1}, O_n, O_{n-1}, \dots, O_1$$ (hình 6). *(Hướng dẫn: Trong các công thức viết ở trên chỉ cần thay $$n$$ bằng $$2n - 2$$.)*

![Hình 6: Chuỗi đồng xu hở để đồng xu M lăn đi rồi lăn về dọc theo cả hai phía](/public/kvant/1971-04/figures/scan-0038.jpg)

### M30

*Hãy chứng minh rằng $$N$$ điểm trên mặt phẳng luôn có thể được phủ bởi một số hình tròn không giao nhau sao cho tổng đường kính của chúng nhỏ hơn $$N$$ và khoảng cách giữa hai hình tròn bất kỳ lớn hơn $$1$$. (Khoảng cách giữa hai hình tròn được hiểu là khoảng cách giữa hai điểm gần nhất của chúng.)*

Ta sẽ cần bổ đề hiển nhiên sau đây:

*Nếu hai hình tròn có đường kính $$d_1$$ và $$d_2$$ giao nhau (có ít nhất một điểm chung), thì chúng có thể được bao trọn bởi một hình tròn duy nhất có đường kính không lớn hơn $$d_1 + d_2$$ (hình 7a, 7b).*

![Hình 7a và 7b: Minh họa bổ đề phủ hai hình tròn cắt nhau bằng một hình tròn có đường kính không vượt quá tổng đường kính hai hình ban đầu](/public/kvant/1971-04/figures/scan-0039.jpg)

Dựng một hình tròn tâm tại mỗi điểm trong $$N$$ điểm đã cho với bán kính $$a$$ (với $$a$$ lớn hơn $$\frac{1}{2}$$ một chút; giá trị chính xác của $$a$$ sẽ được chọn sau). Nếu trong số các hình tròn này có hai hình giao nhau, áp dụng bổ đề để thay thế hai hình tròn giao nhau đó (tùy ý cặp nào) bằng một hình tròn bao cả hai. Nếu trong hệ hình tròn mới thu được vẫn còn hai hình giao nhau, ta lại áp dụng bổ đề, v.v. Nói chung, nếu ta có một hệ hình tròn thỏa mãn: (1) phủ tất cả các điểm đã cho cùng với các hình tròn bán kính $$a$$ tâm tại các điểm đó, và (2) có tổng đường kính không lớn hơn $$N \cdot 2a$$, thì khi còn bất kỳ hai hình nào giao nhau, ta đều có thể áp dụng bổ đề để xây dựng một hệ mới gồm ít hình tròn hơn mà vẫn thỏa mãn các điều kiện (1), (2), cho tới khi thu được một hệ gồm $$k$$ hình tròn đôi một không giao nhau.

Bây giờ ta giảm bán kính của mỗi hình tròn trong $$k$$ hình tròn đó đi một lượng $$b$$, giữ nguyên tâm (với $$b$$ lớn hơn $$\frac{1}{2}$$ và nhỏ hơn $$a$$; giá trị chính xác của $$b$$ nêu bên dưới). Khi đó $$k$$ hình tròn mới thu được sẽ:
1. chứa tất cả $$N$$ điểm đã cho,
2. có tổng đường kính không lớn hơn $$N \cdot 2a - k \cdot 2b \le 2Na - 2b$$,
3. cách nhau ít nhất một khoảng $$2b$$.

Rõ ràng nếu chọn $$a$$ và $$b$$ sao cho thỏa mãn các bất đẳng thức $$b < a$$, $$2Na - 2b < N$$, $$2b > 1$$, thì mọi yêu cầu của bài toán đều được thỏa mãn. Chẳng hạn, ngay từ đầu chỉ cần chọn

$$a = \frac{1}{2} + \frac{1}{2N} \quad \text{và} \quad b = \frac{1}{2} + \frac{1}{4N}.$$

Dĩ nhiên, ta chỉ cần đến các giá trị $$a$$ và $$b$$ như vậy vì đề bài yêu cầu thỏa mãn các bất đẳng thức ngặt: tổng đường kính nhỏ hơn $$N$$, khoảng cách giữa các hình tròn lớn hơn $$1$$. Nếu chọn đơn giản $$a = b = \frac{1}{2}$$, ta sẽ chứng minh được rằng $$N$$ điểm có thể phủ bởi $$k$$ hình tròn (với $$k$$ nào đó) sao cho khoảng cách giữa chúng không nhỏ hơn $$1$$ và tổng đường kính không lớn hơn $$N - k$$. Lưu ý rằng vì khẳng định này đúng với mọi đơn vị đo độ dài, nên bằng cách chọn đơn vị nhỏ hơn một chút ta cũng dễ dàng suy ra khẳng định đã phát biểu trong đề bài.

*N. B. Vasilyev*

*(Trong số báo này chúng tôi đăng lời giải các bài toán Ф41–Ф47. Lời giải bài Ф43 sẽ được đăng trên «Kvant» № 5.)*

### Ф41

*Độ rọi vào đêm trăng tròn nhỏ hơn bao nhiêu lần so với ban ngày nắng đẹp? Độ cao của Mặt Trăng và Mặt Trời trên đường chân trời là như nhau. Giả thiết rằng bán cầu được chiếu sáng của Mặt Trăng tán xạ ánh sáng đều vào không gian. Lấy bán kính Mặt Trăng bằng $$2000\text{ km}$$, khoảng cách từ Mặt Trăng đến Trái Đất bằng $$400\,000\text{ km}$$.*

Vì khoảng cách từ Mặt Trời đến Trái Đất và Mặt Trăng rất lớn so với đường kính Mặt Trời, trong tính toán ta có thể coi Mặt Trời là một nguồn sáng điểm phát ra năng lượng ánh sáng đều theo mọi phương trong không gian. Giả sử cường độ sáng của nguồn này, tức là năng lượng do Mặt Trời phát ra trong một đơn vị góc khối trong $$1$$ giây, bằng $$I$$. Khi đó độ rọi của bề mặt Trái Đất vào ngày nắng rực rỡ sẽ bằng $$E_{\text{MT}} = \frac{I}{L^2}$$, trong đó $$L$$ là khoảng cách từ Mặt Trời đến Trái Đất.

Mặt Trăng chiếu sáng Trái Đất bằng ánh sáng Mặt Trời phản xạ. Vì khoảng cách từ Mặt Trời đến Mặt Trăng có thể coi bằng khoảng cách từ Mặt Trời đến Trái Đất, nên độ rọi của bề mặt Mặt Trăng vào đêm trăng tròn cũng bằng $$\frac{I}{L^2}$$. Toàn bộ bề mặt Mặt Trăng nhận được một quang thông (năng lượng ánh sáng trong một giây) bằng

$$W = \frac{I}{L^2} \pi r^2.$$

Vì năng lượng này sau đó được tán xạ đều theo mọi phương trong một «bán cầu không gian», nên trong một đơn vị góc khối năng lượng bức xạ bằng

$$I_{\text{tr}} = \frac{I\pi r^2}{L^2 \cdot 2\pi}$$

(góc khối toàn phần bằng $$4\pi$$, nửa không gian bằng $$2\pi$$). Bây giờ dễ dàng tìm được độ rọi của bề mặt Trái Đất vào đêm trăng tròn. Coi Mặt Trăng là nguồn sáng điểm có cường độ sáng $$I_{\text{tr}}$$, ta được

$$E_{\text{tr}} = \frac{I r^2}{2 L^2 l^2},$$

trong đó $$l$$ là khoảng cách từ Mặt Trăng đến Trái Đất. Tỷ số giữa độ rọi Trái Đất vào đêm trăng tròn và vào ngày nắng bằng

$$\frac{E_{\text{tr}}}{E_{\text{MT}}} = \frac{1}{2}\left(\frac{r}{l}\right)^2 = \frac{1}{80\,000}.$$

### Ф42

*Một sợi dây vắt qua ròng rọc, một phần nằm trên bàn, phần còn lại nằm trên sàn. Sau khi thả tay, sợi dây bắt đầu chuyển động. Hãy tìm vận tốc chuyển động đều ổn định của sợi dây. Chiều cao của bàn là $$h$$ (hình 8).*

![Hình 8: Sợi dây vắt qua ròng rọc giữa mặt bàn cao h và sàn nhà](/public/kvant/1971-04/figures/scan-0040.jpg)

Cách đơn giản nhất để giải bài toán này là sử dụng định luật II Newton.

Trong khoảng thời gian $$\Delta t$$, một đoạn dây có chiều dài $$\Delta l = v \Delta t$$ được lôi vào chuyển động. Nếu ký hiệu khối lượng của một đơn vị chiều dài dây là $$\mu$$, thì khối lượng đoạn dây $$\Delta l$$ bằng $$\Delta m = \mu \Delta l = \mu v \Delta t$$. Trong thời gian $$\Delta t$$, khối lượng $$\Delta m$$ này nhận được một xung lượng (động lượng) bằng $$\Delta m v = \mu v^2 \Delta t$$. Rõ ràng sự biến thiên động lượng này xuất hiện nhờ hiệu hai trọng lực tác dụng lên phần dây bên trái và bên phải. Hiệu số này bằng $$\mu g h$$ *(trong bản in gốc có lỗi đánh máy ghi $$mgh$$)*.

Theo định luật II Newton, ta có thể viết

$$\mu v^2 \Delta t = \mu g h \Delta t.$$

Từ đó suy ra

$$v = \sqrt{gh}.$$

Lời giải đúng đã được gửi bởi *N. Ezhov* (Odessa) và *A. Viktorov* (Tula).

### Ф44

*Hai con cá heo bơi lại gần nhau. Một con phát ra âm có tần số $$\omega$$. Con kia nghe thấy âm có tần số bao nhiêu nếu vận tốc của hai con cá heo đối với nước đều bằng $$v$$? Tốc độ truyền âm trong nước là $$u$$.*

Áp dụng kết quả thu được trong bài «Hiệu ứng Doppler», ta tìm được rằng con cá heo thứ hai sẽ nghe thấy âm có tần số

$$\omega_2 = \omega \frac{u + v}{u - v}.$$

Thật vậy, vì con cá heo thứ nhất chuyển động lại gần, nên tần số sóng âm mà một máy thu đứng yên phía trước nó sẽ nhận được bằng

$$\omega_1 = \frac{\omega}{1 - \frac{v}{u}} = \frac{\omega u}{u - v}.$$

Nhờ chuyển động của con cá heo thứ hai, nó sẽ nghe thấy âm có tần số

$$\omega_2 = \omega_1\left(1 + \frac{v}{u}\right) = \omega_1 \frac{u + v}{u} = \omega \frac{u + v}{u - v}.$$

### Ф45

*Một tụ điện cầu chứa đầy điện môi và được tích điện tới một hiệu điện thế nào đó phóng điện qua chính lớp điện môi của nó. Từ trường của dòng điện phóng trong không gian giữa hai mặt cầu sẽ như thế nào?*

Ta xét một «vật dẫn» hình nón hẹp bên trong chất điện môi. Rõ ràng với bất kỳ điểm $$A$$ nào (hình 9), ta luôn có thể tìm được một «vật dẫn» hình nón khác sao cho dòng điện chạy qua nó tạo ra tại điểm $$A$$ một từ trường có cường độ bằng cường độ từ trường do «vật dẫn» đã chọn tạo ra nhưng ngược hướng. Điều này có nghĩa là từ trường của các dòng phóng điện trong khoảng không gian giữa hai mặt cầu bằng không.

![Hình 9: Hai vật dẫn hình nón đối xứng qua điểm A bên trong lớp điện môi của tụ điện cầu](/public/kvant/1971-04/figures/scan-0041.jpg)

### Ф46

*Một khối lập phương rơi từ độ cao $$1\text{ m}$$ xuống một quả bóng, sau đó nảy lên gần bằng $$1\text{ m}$$. Quả bóng sẽ nảy lên đến độ cao bao nhiêu? Quả bóng sẽ nảy lên đến độ cao bao nhiêu nếu một quả bóng giống hệt rơi xuống nó từ độ cao $$1\text{ m}$$?*

Tại thời điểm khối lập phương rời khỏi quả bóng, vận tốc của khối lập phương bằng vận tốc của điểm cao nhất trên quả bóng. Ký hiệu vận tốc này là $$v$$. Sau đó khối lập phương chuyển động tự do. Vì vậy, viết định luật bảo toàn năng lượng cho nó:

$$\frac{M v^2}{2} = M g h$$

($$h$$ là độ cao cực đại), ta tìm được $$v = \sqrt{2gh}$$.

Vận tốc của điểm thấp nhất trên quả bóng tại thời điểm khối lập phương rời khỏi nó bằng không, nghĩa là vận tốc của tâm quả bóng bằng $$\frac{v}{2}$$. Viết định luật bảo toàn năng lượng cho quả bóng:

$$\frac{m\left(\frac{v}{2}\right)^2}{2} = m g h_1,$$

trong đó $$h_1$$ là độ cao quả bóng nảy lên, ta tìm được

$$h_1 = \frac{h}{4} \approx 25\text{ cm}.$$

Các em hãy tự phân tích xem sự va chạm giữa hai quả bóng sẽ diễn ra như thế nào.

### Ф47

*Nếu thực hiện quá trình $$ABC$$ với một khối khí lý tưởng (hình 10), người ta truyền cho nó một nhiệt lượng $$Q$$. Khối khí sẽ nhận được nhiệt lượng bao nhiêu trong quá trình $$ADC$$?*

![Hình 10: Giản đồ áp suất – thể tích P–V biểu diễn hai quá trình ABC và ADC](/public/kvant/1971-04/figures/scan-0041.jpg)

Nhiệt lượng truyền cho chất khí dùng để tăng nội năng $$W$$ của nó và thực hiện công khi khí dãn nở. Vì trạng thái đầu và trạng thái cuối, và do đó cả nhiệt độ của chất khí, đều như nhau trong cả hai quá trình, nên độ biến thiên nội năng của khí là như nhau. Còn về công thực hiện khi khí dãn nở, trong trường hợp đầu công đó bằng $$P_2(V_2 - V_1)$$, còn trong trường hợp thứ hai bằng $$P_1(V_2 - V_1)$$.

Từ định luật bảo toàn năng lượng suy ra rằng

$$Q = W + P_2(V_2 - V_1) \quad \text{và} \quad Q_1 = W + P_1(V_2 - V_1),$$

trong đó $$Q_1$$ là nhiệt lượng truyền cho khí trong quá trình $$A \to D \to C$$.

Từ hai phương trình này dễ dàng tìm được:

$$Q_1 = Q - P_2(V_2 - V_1) + P_1(V_2 - V_1) = Q - (P_2 - P_1)(V_2 - V_1).$$

Đại lượng $$(P_2 - P_1)(V_2 - V_1)$$ có giá trị bằng diện tích hình chữ nhật $$ABCD$$. Vì vậy kết quả của chúng ta hoàn toàn tự nhiên.

Hiệu số $$Q - Q_1$$ hiển nhiên phải bằng hiệu các công thực hiện khi khí dãn nở, mà công dãn nở của khí về mặt trị số bằng diện tích hình phẳng giới hạn bởi đồ thị phụ thuộc của $$P$$ theo $$V$$ và trục hoành $$V$$.

Lời giải đúng đã được gửi bởi *A. Rogozin* (Izhevsk).

*I. Sh. Slobodetsky*

## Bất đẳng thức lượng giác {#bai-11}

*Thực hành cho thí sinh dự thi · V. B. Demyanov · Trang 43–50*

Chúng ta sẽ gọi bất đẳng thức lượng giác là những bất đẳng thức chứa ẩn số $$x$$ nằm trong đối số của các hàm số lượng giác. Giải một bất đẳng thức lượng giác, cũng như mọi khi, là tìm tất cả các giá trị của ẩn số thỏa mãn bất đẳng thức đó.

Để giải những bất đẳng thức lượng giác đơn giản nhất không cần bất kỳ kiến thức đặc biệt nào vượt ra ngoài chương trình phổ thông. Cụ thể, trong các ví dụ phân tích dưới đây, ngoài tính chất của các hàm số lượng giác, ta chỉ dùng khái niệm giá trị tuyệt đối của một số (ví dụ 4), quy tắc giải bất đẳng thức bậc hai (ví dụ 5–8) và tính chất của hàm số lôgarit (ví dụ 9, 10). Những kiến thức này cũng đủ để xử lý các bài tập tự luyện nêu ở cuối bài viết.

Tuy nhiên, ngay từ đầu cần lưu ý một điểm mang tính nguyên tắc. Trong bất đẳng thức lượng giác, đối số của các hàm số lượng giác được xem xét không phải như góc hay cung, mà như **các số thực**. Vì kinh nghiệm cho thấy nhiều học sinh tốt nghiệp trung học phổ thông chưa nắm rõ điểm này, chúng ta sẽ dừng lại nói kỹ hơn một chút. Các thí sinh rất nên suy nghĩ thấu đáo về những điều trình bày sau đây.

Thông thường các hàm số lượng giác thoạt tiên được đưa vào như hàm của một góc (chính xác hơn, chỉ là góc nhọn). Sau đó khái niệm đối số của hàm lượng giác được mở rộng — người ta bắt đầu xét hàm của một cung. Khi đó người ta thấy rằng sẽ thuận tiện hơn nếu không giới hạn ở các cung trong phạm vi một vòng quay, tức là có số đo từ $$0^\circ$$ đến $$360^\circ$$, mà xét các cung có độ lớn biểu thị bằng bất kỳ số độ nào (dương lẫn âm). Với cách hiểu đối số như thế, các hàm lượng giác trở nên tuần hoàn. Bước tiếp theo là chuyển từ đơn vị đo độ sang đơn vị rađian. Và cuối cùng, người ta đi đến khái niệm hàm lượng giác của một *số thực*. Cụ thể, giá trị của một hàm lượng giác tại một số thực được hiểu là giá trị của hàm đó tại cung có độ lớn bằng số đó tính bằng rađian.

Trong vật lý, các hàm lượng giác của đối số thực xuất hiện một cách tự nhiên khi mô tả các quá trình tuần hoàn khác nhau, tức là các quá trình mà tính chất của chúng lặp lại hoàn toàn sau những khoảng thời gian xác định. Chính vì vậy trong toán học cũng hợp lý khi xét hàm lượng giác của đối số thực. Thực ra chúng ta đã làm điều này ngay khi vẽ đồ thị các hàm lượng giác: trên trục hoành ta đặt các giá trị của số thực.

Bây giờ hãy xét một số bất đẳng thức lượng giác cụ thể, bắt đầu từ ví dụ đơn giản nhất.

### Ví dụ 1. Giải bất đẳng thức $$\operatorname{tg} x < 1$$.

**Lời giải.** Trước hết hãy chỉ ra cách *không nên* «giải» bất đẳng thức này, tức là phân tích các đáp số sai thường gặp.

Đôi khi thí sinh nhận thấy $$\operatorname{tg}\frac{\pi}{4} = 1$$ và gần giá trị $$x = \frac{\pi}{4}$$ hàm $$\operatorname{tg} x$$ tăng theo $$x$$, liền viết đáp số dưới dạng: $$x < \frac{\pi}{4}$$. Chỉ cần nhìn «hình thức bên ngoài» của đáp số cũng có thể biết nó sai, vì trong đó không hề thể hiện tính tuần hoàn của hàm $$y = \operatorname{tg} x$$. Dễ dàng chỉ ra các giá trị $$x$$ cụ thể thỏa mãn $$x < \frac{\pi}{4}$$ nhưng không thỏa mãn bất đẳng thức đã cho. Chẳng hạn, với $$x = -\frac{2\pi}{3}$$ ta có $$-\frac{2\pi}{3} < \frac{\pi}{4}$$, nhưng $$\operatorname{tg}\left(-\frac{2\pi}{3}\right) = \sqrt{3} > 1$$; với $$x = -\frac{\pi}{2}$$ vế trái không có nghĩa, do đó giá trị này cũng không thỏa mãn bất đẳng thức dù vẫn có $$-\frac{\pi}{2} < \frac{\pi}{4}$$.

Cũng có khi thí sinh cố gắng tính đến tính tuần hoàn nhưng lại tỏ ra lúng túng. Cụ thể, người ta hay viết «đáp số» dưới dạng:

$$x < \frac{\pi}{4} + k\pi, \quad \text{với } k = 0, \pm 1, \pm 2, \dots$$

«Đáp số» này còn tệ hơn nữa, vì nó hoàn toàn vô nghĩa. Dễ kiểm tra rằng không tồn tại số $$x$$ nào thỏa mãn điều kiện $$x < \frac{\pi}{4} + k\pi$$ với **mọi** $$k = 0, \pm 1, \pm 2, \dots$$ cả.

Để thu được đáp số đúng, rất nên xét đồ thị hàm số $$y = \operatorname{tg} x$$ (hình 1), vì khi đó lập luận sẽ mang tính trực quan hình học.

![Hình 1: Đồ thị hàm số y = tg x và đường thẳng nét đứt y = 1](/public/kvant/1971-04/figures/scan-0044.jpg)

Các giá trị $$x$$ thỏa mãn $$\operatorname{tg} x < 1$$ là và chỉ là những giá trị mà điểm tương ứng trên đồ thị nằm phía dưới đường thẳng nằm ngang nét đứt $$y = 1$$. Tiếp theo, từ hình 1 rõ ràng rằng nếu ta tìm được tất cả các nghiệm nằm trong một khoảng xác định nào đó có độ dài $$\pi$$, thì tất cả các nghiệm còn lại sẽ nhận được từ các nghiệm đó bằng cách tịnh tiến sang phải hoặc sang trái một đoạn $$\pi, 2\pi, 3\pi, \dots$$ Lý do là vì $$\pi$$ là chu kỳ của hàm $$y = \operatorname{tg} x$$.

Để đáp số được viết gọn nhất có thể, nên chọn khoảng gốc độ dài $$\pi$$ sao cho các nghiệm nằm trong nó lại hợp thành một khoảng liên tục duy nhất. Từ hình vẽ một lần nữa ta thấy điều này xảy ra nếu chọn khoảng gốc chẳng hạn từ $$-\frac{\pi}{2}$$ đến $$\frac{\pi}{2}$$. Trên khoảng này, những điểm trên đồ thị nằm dưới đường thẳng $$y = 1$$ ứng với các giá trị $$x$$ thỏa mãn $$-\frac{\pi}{2} < x < \frac{\pi}{4}$$. Do đó đáp số cuối cùng có dạng:

$$-\frac{\pi}{2} + k\pi < x < \frac{\pi}{4} + k\pi \quad (k = 0, \pm 1, \pm 2, \dots).$$

Như vậy, đáp số là một họ các khoảng, mỗi khoảng ứng với một giá trị cố định nào đó của $$k$$. Tất cả các ví dụ tiếp theo cũng sẽ có bản chất tương tự.

### Ví dụ 2. Giải bất đẳng thức $$\sin x \ge -\frac{1}{2}$$.

**Lời giải.** Xét đồ thị hàm số $$y = \sin x$$ (hình 2). Các giá trị $$x$$ thỏa mãn bất đẳng thức là những giá trị mà điểm tương ứng trên đồ thị nằm *không thấp hơn* đường thẳng nét đứt $$y = -\frac{1}{2}$$ (nếu điểm trên đồ thị nằm ngay trên đường thẳng này thì $$x$$ vẫn thỏa mãn vì bất đẳng thức là «không ngặt», cho phép dấu bằng giữa hai vế). Hàm $$y = \sin x$$ có chu kỳ $$2\pi$$. Vì vậy trước hết ta xét một khoảng bất kỳ có độ dài $$2\pi$$, chẳng hạn khoảng từ $$-\frac{\pi}{2}$$ đến $$\frac{3\pi}{2}$$. Từ hình 2 thấy rằng trên khoảng này, bất đẳng thức $$\sin x \ge -\frac{1}{2}$$ được thỏa mãn bởi các giá trị $$x$$ sau: $$-\frac{\pi}{6} \le x \le \frac{7\pi}{6}$$.

![Hình 2: Đồ thị hàm số y = sin x và đường thẳng nét đứt y = -1/2](/public/kvant/1971-04/figures/scan-0045.jpg)

Tính đến tính tuần hoàn, ta được đáp số:

$$-\frac{\pi}{6} + 2k\pi \le x \le \frac{7\pi}{6} + 2k\pi \quad (k = 0, \pm 1, \pm 2, \dots).$$

### Ví dụ 3. Giải bất đẳng thức $$\cos(3x + 2) > -\frac{\sqrt{2}}{2}$$.

**Lời giải.** Đặt ẩn phụ $$t = 3x + 2$$. Khi đó đối với $$t$$ ta được bất đẳng thức $$\cos t > -\frac{\sqrt{2}}{2}$$. Vì bất đẳng thức này hoàn toàn tương tự các ví dụ 1 và 2 (có thể xét đồ thị $$y = \cos t$$ để giải), ta viết ngay đáp số cho $$t$$:

$$-\frac{3\pi}{4} + 2k\pi < t < \frac{3\pi}{4} + 2k\pi \quad (k = 0, \pm 1, \pm 2, \dots)$$

hay trở về ẩn $$x$$:

$$-\frac{3\pi}{4} + 2k\pi < 3x + 2 < \frac{3\pi}{4} + 2k\pi \quad (k = 0, \pm 1, \pm 2, \dots).$$

Giải ra $$x$$, ta nhận được đáp số của bất đẳng thức đã cho:

$$-\frac{2}{3} - \frac{\pi}{4} + \frac{2k\pi}{3} < x < -\frac{2}{3} + \frac{\pi}{4} + \frac{2k\pi}{3} \quad (k = 0, \pm 1, \pm 2, \dots).$$

### Ví dụ 4. Giải bất đẳng thức $$\lvert \sin x \rvert > \frac{\sqrt{3}}{2}$$.

**Lời giải.** Bỏ dấu giá trị tuyệt đối, ta thấy bất đẳng thức đã cho được thỏa mãn bởi và chỉ bởi các giá trị $$x$$ thỏa mãn *ít nhất một* trong hai bất đẳng thức:

$$\sin x > \frac{\sqrt{3}}{2}, \qquad \sin x < -\frac{\sqrt{3}}{2}.$$

Giải từng bất đẳng thức bằng phương pháp như trong ví dụ 1 và 2, ta nhận được đối với $$\sin x > \frac{\sqrt{3}}{2}$$:

$$\frac{\pi}{3} + 2k\pi < x < \frac{2\pi}{3} + 2k\pi \quad (k = 0, \pm 1, \pm 2, \dots),$$

và đối với $$\sin x < -\frac{\sqrt{3}}{2}$$:

$$-\frac{2\pi}{3} + 2m\pi < x < -\frac{\pi}{3} + 2m\pi \quad (m = 0, \pm 1, \pm 2, \dots).$$

Do đó đáp số của bất đẳng thức $$\lvert \sin x \rvert > \frac{\sqrt{3}}{2}$$ có thể viết thành hai «họ nghiệm»:

$$\frac{\pi}{3} + 2k\pi < x_1 < \frac{2\pi}{3} + 2k\pi \quad (k = 0, \pm 1, \pm 2, \dots),$$

$$-\frac{2\pi}{3} + 2m\pi < x_2 < -\frac{\pi}{3} + 2m\pi \quad (m = 0, \pm 1, \pm 2, \dots).$$

Lưu ý rằng vì $$-\frac{2\pi}{3} = \frac{\pi}{3} - \pi$$ và $$-\frac{\pi}{3} = \frac{2\pi}{3} - \pi$$, họ nghiệm thứ hai có thể viết lại thành:

$$\frac{\pi}{3} + (2m - 1)\pi < x_2 < \frac{2\pi}{3} + (2m - 1)\pi \quad (m = 0, \pm 1, \pm 2, \dots).$$

Bây giờ có thể gộp cả hai họ thành một công thức duy nhất:

$$\frac{\pi}{3} + n\pi < x < \frac{2\pi}{3} + n\pi \quad (n = 0, \pm 1, \pm 2, \dots),$$

trong đó với $$n$$ chẵn ta được các khoảng của họ thứ nhất, còn với $$n$$ lẻ ta được các khoảng của họ thứ hai.

### Ví dụ 5. Giải bất đẳng thức $$\cos^2 x < \frac{3}{4}$$.

**Lời giải.** Đặt ẩn phụ $$y = \cos x$$. Bất đẳng thức trở thành $$y^2 < \frac{3}{4}$$. Từ đó $$-\frac{\sqrt{3}}{2} < y < \frac{\sqrt{3}}{2}$$ hay $$-\frac{\sqrt{3}}{2} < \cos x < \frac{\sqrt{3}}{2}$$.

Như vậy bất đẳng thức đã cho quy về hệ bất đẳng thức:

$$\begin{cases} \cos x < \frac{\sqrt{3}}{2}, \\ \cos x > -\frac{\sqrt{3}}{2}. \end{cases}$$

Xin nhấn mạnh sự khác biệt giữa tình huống này và ví dụ 4. Ở ví dụ 4, để bất đẳng thức đã cho đúng thì cần thỏa mãn *ít nhất một* trong hai bất đẳng thức $$\sin x > \frac{\sqrt{3}}{2}$$ hoặc $$\sin x < -\frac{\sqrt{3}}{2}$$. Còn ở đây, bất đẳng thức được thỏa mãn bởi các giá trị $$x$$ thỏa mãn *đồng thời* cả hai bất đẳng thức $$\cos x < \frac{\sqrt{3}}{2}$$ và $$\cos x > -\frac{\sqrt{3}}{2}$$.

Vì hàm $$y = \cos x$$ có chu kỳ $$2\pi$$, trước hết xét các giá trị $$x$$ thuộc khoảng từ $$-\pi$$ đến $$\pi$$. Vẽ đồ thị hàm $$y = \cos x$$ trên khoảng đó (hình 3). Hệ bất đẳng thức được thỏa mãn bởi các giá trị $$x$$ mà điểm tương ứng trên đồ thị rơi vào bên trong dải ngang giới hạn trên bởi đường nét đứt $$y = \frac{\sqrt{3}}{2}$$ và dưới bởi đường nét đứt $$y = -\frac{\sqrt{3}}{2}$$.

![Hình 3: Đồ thị hàm số y = cos x và dải ngang giữa hai đường y = -sqrt(3)/2 và y = sqrt(3)/2](/public/kvant/1971-04/figures/scan-0047.jpg)

Từ hình vẽ ta thấy điều kiện này được thỏa mãn bởi thứ nhất là $$\frac{\pi}{6} < x < \frac{5\pi}{6}$$, thứ hai là $$-\frac{5\pi}{6} < x < -\frac{\pi}{6}$$. Tính đến tính tuần hoàn, ta có thể viết đáp số dưới dạng hai họ:

$$\frac{\pi}{6} + 2k\pi < x_1 < \frac{5\pi}{6} + 2k\pi \quad (k = 0, \pm 1, \pm 2, \dots),$$

$$-\frac{5\pi}{6} + 2m\pi < x_2 < -\frac{\pi}{6} + 2m\pi \quad (m = 0, \pm 1, \pm 2, \dots).$$

Tương tự ví dụ 4, có thể gộp hai họ này thành một công thức duy nhất:

$$\frac{\pi}{6} + n\pi < x < \frac{5\pi}{6} + n\pi \quad (n = 0, \pm 1, \pm 2, \dots).$$

Lưu ý rằng bất đẳng thức $$\cos^2 x < \frac{3}{4}$$ có thể giải đơn giản hơn nếu trước hết biến đổi thành $$\frac{1 + \cos 2x}{2} < \frac{3}{4}$$, suy ra $$\cos 2x < \frac{1}{2}$$. Đặt $$2x = t$$, ta được $$\frac{\pi}{3} + 2n\pi < t < \frac{5\pi}{3} + 2n\pi$$ ($$n = 0, \pm 1, \pm 2, \dots$$), từ đó $$\frac{\pi}{6} + n\pi < x < \frac{5\pi}{6} + n\pi$$ ($$n = 0, \pm 1, \pm 2, \dots$$).

Tuy nhiên, cách giải thứ nhất dựa trên việc quy về bất đẳng thức bậc hai có tính tổng quát cao hơn, như ta sẽ thấy ngay sau đây (ví dụ 6, 7, 8).

### Ví dụ 6. Giải bất đẳng thức $$\operatorname{tg}^2 x - (1 + \sqrt{3})\operatorname{tg} x + \sqrt{3} \le 0$$.

**Lời giải.** Đặt $$y = \operatorname{tg} x$$, tương tự ví dụ trên ta được bất đẳng thức bậc hai $$y^2 - (1 + \sqrt{3})y + \sqrt{3} \le 0$$. Giải ra ta được $$1 \le y \le \sqrt{3}$$. Do đó bài toán lại quy về hệ bất đẳng thức:

$$\begin{cases} \operatorname{tg} x \le \sqrt{3}, \\ \operatorname{tg} x \ge 1. \end{cases}$$

Chu kỳ của hàm $$y = \operatorname{tg} x$$ là $$\pi$$. Lập luận như trong ví dụ 5, trước hết trên khoảng từ $$-\frac{\pi}{2}$$ đến $$\frac{\pi}{2}$$ ta tìm được $$\frac{\pi}{4} \le x \le \frac{\pi}{3}$$. Tính đến tính tuần hoàn, ta có đáp số cuối cùng:

$$\frac{\pi}{4} + k\pi \le x \le \frac{\pi}{3} + k\pi \quad (k = 0, \pm 1, \pm 2, \dots).$$

Tất cả các ví dụ phân tích cho tới đây đều được chọn sao cho trong đáp số xuất hiện các giá trị «tròn» của đối số như $$\frac{\pi}{6}, \frac{\pi}{4}, \frac{\pi}{3}$$. Tuy nhiên về nguyên tắc điều này hoàn toàn không bắt buộc, vì đáp số luôn có thể viết thông qua ký hiệu các hàm lượng giác ngược. Để minh họa, hãy xét một ví dụ chỉ khác ví dụ 6 ở các hệ số số học.

### Ví dụ 7. Giải bất đẳng thức $$\operatorname{tg}^2 x - 5\operatorname{tg} x + 6 \le 0$$.

**Lời giải.** Lập luận y hệt ví dụ 6, ta đi đến hệ bất đẳng thức:

$$\begin{cases} \operatorname{tg} x \le 3, \\ \operatorname{tg} x \ge 2. \end{cases}$$

Đáp số bây giờ viết dưới dạng:

$$k\pi + \operatorname{arctg} 2 \le x \le k\pi + \operatorname{arctg} 3 \quad (k = 0, \pm 1, \pm 2, \dots).$$

### Ví dụ 8. Giải bất đẳng thức $$12\sin^2 x - 19\sin x + 5 < 0$$.

**Lời giải.** Đặt $$y = \sin x$$, ta được bất đẳng thức bậc hai $$12y^2 - 19y + 5 < 0$$, từ đó $$\frac{1}{3} < y < \frac{5}{4}$$. Như vậy ẩn $$x$$ phải thỏa mãn hệ bất đẳng thức:

$$\begin{cases} \sin x < \frac{5}{4}, \\ \sin x > \frac{1}{3}. \end{cases}$$

Điểm khác biệt so với các ví dụ 5, 6, 7 là bất đẳng thức thứ nhất của hệ, tức $$\sin x < \frac{5}{4}$$, đúng với *mọi* giá trị thực của $$x$$. Do đó thực chất ta chỉ cần giải bất đẳng thức thứ hai $$\sin x > \frac{1}{3}$$. Dễ kiểm tra rằng nó được thỏa mãn bởi:

$$2k\pi + \arcsin\frac{1}{3} < x < (2k + 1)\pi - \arcsin\frac{1}{3} \quad (k = 0, \pm 1, \pm 2, \dots).$$

Đây chính là đáp số cuối cùng của bất đẳng thức đã cho. Sẽ là sai lầm rất nghiêm trọng nếu vì bất đẳng thức $$\sin x < \frac{5}{4}$$ mà trong «đáp số» lại xuất hiện «biểu thức» $$\arcsin\frac{5}{4}$$. Vì $$\frac{5}{4} > 1$$, ký hiệu $$\arcsin\frac{5}{4}$$ không có nghĩa gì cả.

### Ví dụ 9. Giải bất đẳng thức $$\log_2 \sin x < -1$$.

**Lời giải.** Đặt ẩn phụ $$y = \sin x$$. Bất đẳng thức trở thành $$\log_2 y < -1$$. Vì $$-1 = \log_2 \frac{1}{2}$$ và với cơ số lớn hơn $$1$$, số lớn hơn có lôgarit lớn hơn, ta được $$y < \frac{1}{2}$$. Tuy nhiên còn phải lưu ý (điều này rất hay bị quên khi giải các bất đẳng thức kiểu này!) rằng đối với các giá trị âm hoặc bằng không của đối số thì hàm lôgarit hoàn toàn không xác định. Vì thế dạng cuối cùng của nghiệm bất đẳng thức $$\log_2 y < -1$$ là $$0 < y < \frac{1}{2}$$. Từ đó ta đi đến hệ bất đẳng thức:

$$\begin{cases} \sin x < \frac{1}{2}, \\ \sin x > 0. \end{cases}$$

Lập luận tương tự ví dụ 5, ta nhận được đáp số gồm hai họ nghiệm:

$$2k\pi < x_1 < \frac{\pi}{6} + 2k\pi \quad (k = 0, \pm 1, \pm 2, \dots),$$

$$\frac{5\pi}{6} + 2m\pi < x_2 < \pi + 2m\pi \quad (m = 0, \pm 1, \pm 2, \dots).$$

Khác với ví dụ 4 và 5, ở đây không thể đưa ra một công thức đơn giản gộp hai họ nghiệm này thành một.

### Ví dụ 10. Giải bất đẳng thức $$\log_x \operatorname{tg} x > 0$$.

**Lời giải.** Ví dụ này khó hơn các ví dụ trước vì ẩn $$x$$ đồng thời đóng hai vai trò khác nhau: vừa là cơ số của lôgarit, vừa là đối số của hàm lượng giác. Nhờ đó, ở đây thể hiện đặc biệt rõ nét sự thật rằng $$x$$ phải được hiểu như một số thực.

Trước hết lưu ý rằng vì $$x$$ là cơ số của lôgarit, nhất thiết phải có $$x > 0$$ và $$x \ne 1$$. Do tính chất của lôgarit phụ thuộc căn bản vào việc cơ số lớn hơn hay nhỏ hơn $$1$$, ta xét riêng hai trường hợp.

Trước tiên giả sử $$0 < x < 1$$. Vì với cơ số nhỏ hơn $$1$$, các số nằm giữa $$0$$ và $$1$$ có lôgarit dương, ta đi đến bất đẳng thức $$0 < \operatorname{tg} x < 1$$. Giải ra ta được:

$$k\pi < x < \frac{\pi}{4} + k\pi \quad (k = 0, \pm 1, \pm 2, \dots).$$

Nhưng ta còn bị ràng buộc bởi điều kiện $$0 < x < 1$$. Từ hình 4 ta thấy chỉ có các giá trị $$0 < x < \frac{\pi}{4}$$ thỏa mãn đồng thời cả hai bất đẳng thức $$0 < x < 1$$ và $$0 < \operatorname{tg} x < 1$$.

![Hình 4: Biểu diễn giao các khoảng nghiệm trên trục số trong trường hợp 0 < x < 1](/public/kvant/1971-04/figures/scan-0049.jpg)

Bây giờ giả sử $$x > 1$$. Vì với cơ số lớn hơn $$1$$, các số lớn hơn $$1$$ có lôgarit dương, ta được $$\operatorname{tg} x > 1$$, từ đó:

$$\frac{\pi}{4} + k\pi < x < \frac{\pi}{2} + k\pi \quad (k = 0, \pm 1, \pm 2, \dots).$$

Bây giờ tính đến điều kiện $$x > 1$$. Từ hình 5 ta thấy thỏa mãn đồng thời $$x > 1$$ và $$\operatorname{tg} x > 1$$ là: thứ nhất $$1 < x < \frac{\pi}{2}$$, thứ hai $$\frac{\pi}{4} + k\pi < x < \frac{\pi}{2} + k\pi$$ với $$k$$ nguyên dương, tức $$k = 1, 2, 3, \dots$$

![Hình 5: Biểu diễn giao các khoảng nghiệm trên trục số trong trường hợp x > 1](/public/kvant/1971-04/figures/scan-0049.jpg)

Gom tất cả các giá trị $$x$$ tìm được từ hai trường hợp, ta thu được đáp số cuối cùng:

$$0 < x_1 < \frac{\pi}{4},$$

$$1 < x_2 < \frac{\pi}{2},$$

$$\frac{\pi}{4} + k\pi < x_3 < \frac{\pi}{2} + k\pi \quad (k = 1, 2, 3, \dots).$$

Để kết thúc, chúng tôi nêu ra một loạt bài tập để các em tự giải.

Giải các bất đẳng thức:
1. $$\cos x \ge \frac{1}{2}$$.
2. $$\sin 2x < \frac{1}{\sqrt{2}}$$.
3. $$\sin\frac{x}{5} \ge -\frac{1}{2}$$.
4. $$\operatorname{tg}(3x - 1) < \frac{1}{\sqrt{3}}$$.
5. $$\lvert \operatorname{tg} x \rvert \ge \sqrt{3}$$.
6. $$\lvert \cos x \rvert < \frac{1}{2}$$.
7. $$\sin^2 x < \frac{1}{4}$$.
8. $$\operatorname{tg}^2 x \ge \frac{1}{3}$$.
9. $$2\sin^2 x \le \sin x$$.
10. $$2\cos^2 x + \cos x < 1$$.
11. $$\log_3(\operatorname{tg} x) \ge \frac{1}{2}$$.
12. $$\log_{\frac{1}{2}}(\cos x) \le 1$$.

## Cơn bão chống lại các cơn bão {#bai-12}

*Ghi chép ngắn · Trang 50*

Cách đây hơn một trăm năm đã xảy ra một cơn bão mà nhờ nó cả cơ quan khí tượng trên thế giới đã được thành lập.

Ngày 14 tháng 11 năm 1854, một cơn bão cực mạnh đã gây thiệt hại không thể khắc phục cho các tàu chiến của Pháp và các nước đồng minh đang tham gia bao vây Sevastopol. Tin tức này đã gây ra nỗi buồn lớn tại nước Pháp.

Khi biết tin về cơn bão ở vịnh Balaklava, giám đốc Đài thiên văn Paris Le Verrier đã đề nghị các nhà khoa học đang làm công tác quan trắc khí tượng cung cấp cho ông tài liệu của hai ngày trước đó. Đúng như Le Verrier dự đoán, cơn bão Balaklava hoàn toàn có thể dự báo được nếu có số liệu quan trắc trên một vùng lãnh thổ rộng lớn. Những tính toán chính xác và lôgic không thể chê vào đâu được của nhà bác học đã thuyết phục chính phủ Pháp cấp kinh phí thành lập cơ quan thời tiết nhà nước.

Từ năm 1857, các quốc gia khác bắt đầu tham gia vào hệ thống này. Ở Nga, các bản đồ khí áp (synoptic) xuất hiện vào năm 1872.

Điều thú vị là những quan trắc khí tượng rời rạc và các ghi chép (tất nhiên còn rất thô sơ) đã xuất hiện từ thời kỳ sớm hơn nhiều. Đến tay chúng ta còn lưu lại những «Ghi chép hàng ngày» của Nha Bí mật Sự vụ (Prikaz Tainykh Del) từ năm 1657 đến năm 1673, dù có nhiều khoảng gián đoạn lớn. Dưới đây là vài mẫu ghi chép đó:

«Năm 1657, ngày 30 tháng 1, thứ Sáu. Ban ngày trước bữa trưa lạnh và trời quang, sau bữa trưa ấm lên, còn ban đêm có gió.»

«Ngày 4 tháng 2, thứ Tư. Ban ngày ấm và trời quang, trước nửa đêm nửa giờ bắt đầu có tuyết rơi và rơi đến giờ thứ năm của đêm, còn ban đêm vẫn ấm.»

«Ngày 31 tháng 5, Chủ nhật. Sấm rền chớp giật, mưa lớn như trút, sau đó đến chiều trời quang và có gió, ban đêm trời ấm.»

## Kỳ thi tuyển sinh môn Toán vào Học viện Chế tạo Máy Điện tử Moskva (MIEM) {#bai-13}

*Thực hành cho thí sinh dự thi · V. A. Tonyan · Trang 51–55*

Tại Học viện Chế tạo Máy Điện tử Moskva (MIEM), kỳ thi tuyển sinh môn toán đặt ra những yêu cầu rất cao đối với thí sinh. Môn thi đầu tiên cho tất cả thí sinh là toán viết.

Trên các trang tạp chí «Kvant» (№ 5, 1970), chúng tôi đã bàn về một số vấn đề liên quan đến kỳ thi toán viết năm 1969. Ở đây tôi muốn kể về các kỳ thi năm 1970.

Dưới đây là phần phân tích một đề thi kèm chỉ dẫn những sai lầm điển hình nhất mà thí sinh mắc phải. Các câu hỏi của kỳ thi vấn đáp cũng được thảo luận. Ở cuối bài là các đề bài thi viết đã được ra trong năm 1970.

### Một đề thi mẫu

1. Cho hai tam giác, mỗi tam giác có diện tích $$50\text{ cm}^2$$. Đáy của tam giác thứ nhất lớn hơn đáy của tam giác thứ hai là $$10\text{ cm}$$. Đáy của tam giác thứ nhất có thể biến thiên trong giới hạn nào để hiệu hai chiều cao của hai tam giác không nhỏ hơn $$\frac{5}{6}\text{ cm}$$?
2. Giải phương trình

$$\sqrt{\frac{\sqrt{x^2 + 66^2} + x}{x}} - \sqrt{x\sqrt{x^2 + 66^2} - x^2} = 5.$$

3. Giải bất đẳng thức

$$\log_{\frac{1}{5}\sqrt{x^3 + x^2 + x - 14}}\;\log_{\frac{1}{4}}(-x^2 + 5x - 6) < 0.$$

4. Giải phương trình

$$\sqrt{3 + 2(2\sin x - \cos 2x)} + \sqrt{3 - 2(2\sin x + \cos 2x)} = 2.$$

5. Một hình cầu bán kính $$R$$ nội tiếp trong một hình chóp có đáy là hình thoi góc nhọn $$\alpha$$. Các mặt bên của hình chóp nghiêng với mặt phẳng đáy một góc $$\beta$$. Hãy tìm thể tích của hình chóp.

### Phân tích các bài toán trong đề

**1.** Ký hiệu đáy của tam giác thứ nhất là $$x$$, khi đó đáy của tam giác thứ hai là $$x - 10$$, do đó:

$$x > 10. \tag{1}$$

Chiều cao của tam giác thứ nhất là $$\frac{50}{x/2} = \frac{100}{x}$$, của tam giác thứ hai là $$\frac{100}{x - 10}$$. Theo giả thiết, lưu ý rằng $$\frac{100}{x - 10} > \frac{100}{x}$$, ta viết:

$$\frac{100}{x - 10} - \frac{100}{x} \ge \frac{5}{6},$$

và nhớ đến điều kiện (1), ta biến đổi bất đẳng thức trên thành:

$$x^2 - 10x - 1200 \le 0, \tag{2}$$

hay $$(x + 30)(x - 40) \le 0$$, từ đó $$-30 \le x \le 40$$. Kết hợp với ràng buộc (1), ta được đáp số: $$10 < x \le 40$$. Một số thí sinh khi giải bài toán này không hề suy nghĩ xem chữ $$x$$ ký hiệu cái gì, và đã đưa nghiệm của bất đẳng thức (2) làm đáp số.

**2.** Đặt các ẩn phụ mới:

$$u = \sqrt{\frac{\sqrt{x^2 + 66^2} + x}{x}}, \qquad v = \sqrt{x\sqrt{x^2 + 66^2} - x^2}.$$

Khi đó phương trình đã cho viết lại thành:

$$u - v = 5. \tag{1}$$

Bây giờ lưu ý rằng:

$$u \ge 0, \quad v \ge 0 \tag{2}$$

và

$$uv = \sqrt{\frac{\sqrt{x^2 + 66^2} + x}{x}} \cdot \sqrt{x\sqrt{x^2 + 66^2} - x^2} = \sqrt{(\sqrt{x^2 + 66^2} + x)(\sqrt{x^2 + 66^2} - x)} = \sqrt{x^2 + 66^2 - x^2} = 66.$$

Phương trình cuối cùng này kết hợp với (1) và (2) cho ta hệ hỗn hợp:

$$\begin{cases} uv = 66, \\ u - v = 5, \\ u \ge 0, \ v \ge 0, \end{cases}$$

có thể viết lại thành:

$$\begin{cases} u(-v) = -66, \\ u + (-v) = 5, \\ u \ge 0, \ v \ge 0. \end{cases}$$

Nhớ lại định lý Viète, ta nhận thấy $$u$$ trùng với nghiệm dương của phương trình $$t^2 - 5t - 66 = 0$$ *(trong bản in gốc viết biến $$x$$)*. Như vậy:

$$u = \sqrt{\frac{\sqrt{x^2 + 66^2} + x}{x}} = 11,$$

từ đó $$\sqrt{x^2 + 66^2} + x = 121x$$, và suy ra $$\sqrt{x^2 + 66^2} = 120x$$. Từ đây thấy ngay $$x \ge 0$$. Bình phương hai vế ta được:

$$x^2 + 66^2 = 120^2 x^2, \tag{3}$$

từ đó tìm được:

$$x = \frac{6}{\sqrt{119}}.$$

Chúng ta đã tìm ra nghiệm này bằng các phép biến đổi tương đương (với các điều kiện ràng buộc đã nêu rõ), vì vậy việc thử lại là không bắt buộc. Rất nhiều thí sinh đã làm được bài này, tuy nhiên cũng có nhiều bài trong đáp số chứa nghiệm ngoại lai, chẳng hạn nghiệm âm của phương trình (3). Xin nhắc lại một lần nữa: nếu khi giải phương trình mà dùng các phép biến đổi *không tương đương*, thì việc thử lại các nghiệm tìm được là một bộ phận cấu thành của lời giải, và nếu thiếu bước thử lại thì lời giải không thể được công nhận là đúng.

**3.** Các giá trị chấp nhận được chỉ là các giá trị $$x$$ sao cho $$-x^2 + 5x - 6 > 0$$, tức là $$2 < x < 3$$; khi đó $$4 < x^2 < 9$$ và $$8 < x^3 < 27$$, nên $$14 < x^3 + x^2 + x < 39$$ và $$0 < x^3 + x^2 + x - 14 < 25$$. Khi đó đối với cơ số của lôgarit thứ nhất ta có:

$$0 < \frac{1}{5}\sqrt{x^3 + x^2 + x - 14} < 1.$$

Suy ra:

$$\log_{\frac{1}{4}}(-x^2 + 5x - 6) > 1,$$

từ đó ta nhận được đáp số: $$2 < x < 2{,}5$$ hoặc $$2{,}5 < x < 3$$ *(xem đối chiếu phần đáp số trang 63: có lưu ý về dấu/đề bài tương đương)*.

**4.** Biến đổi biểu thức dưới dấu căn thứ nhất:

$$3 + 2(2\sin x - \cos 2x) = 3 + 4\sin x + 4\sin^2 x - 2 = (2\sin x + 1)^2,$$

tương tự:

$$3 - 2(2\sin x + \cos 2x) = (2\sin x - 1)^2.$$

Bây giờ phương trình đã cho có thể viết lại thành:

$$\lvert 2\sin x + 1 \rvert + \lvert 2\sin x - 1 \rvert = 2.$$

Dễ kiểm tra rằng phương trình cuối cùng được thỏa mãn đồng nhất khi và chỉ khi $$\lvert \sin x \rvert \le \frac{1}{2}$$, từ đó ta được đáp số:

$$-\frac{\pi}{6} + \pi n \le x \le \frac{\pi}{6} + \pi n \quad (n = 0, \pm 1, \dots).$$

**5.** Tâm $$O'$$ của mặt cầu nội tiếp (hình 1) là điểm cách đều tất cả các mặt của hình chóp, vì thế nó nằm trên giao tuyến của các mặt phẳng phân giác của tất cả các góc nhị diện của hình chóp. Vì hai đường chéo của hình thoi là đường phân giác các góc trong của nó, nên các mặt phẳng đi qua đường cao và hai đường chéo cũng là mặt phẳng phân giác các góc nhị diện tại các cạnh bên (các em hãy tự kiểm tra điều này). Theo giả thiết, các mặt bên đều nghiêng một góc bằng nhau so với mặt đáy, vì vậy giao điểm $$O$$ của hai đường chéo hình thoi chính là chân đường cao $$SO$$. Như vậy tâm mặt cầu $$O'$$ nằm trên đường cao của hình chóp. Đường vuông góc hạ từ $$O'$$ xuống một mặt bên của hình chóp nằm trong mặt phẳng đi qua đường cao $$SO$$ và đường cao $$FE$$ của đáy ($$FE$$ đi qua điểm $$O$$) — điều này dễ dàng suy ra từ định lý ba đường vuông góc.

![Hình 1: Hình chóp S.ABCD có đáy là hình thoi ngoại tiếp mặt cầu tâm O' bán kính R](/public/kvant/1971-04/figures/scan-0053.jpg)

Bây giờ từ tam giác vuông $$SOE$$ ($$O'O = O'O'' = R$$, $$\angle SEO = \beta$$ *(bản in gốc ghi nhầm $$\alpha$$)*) ta tìm được:

$$SO = OE \operatorname{tg} \beta = R \operatorname{tg}\beta \operatorname{ctg}\frac{\beta}{2}.$$

Đường cao của hình chóp đã tìm xong, còn lại cần tính diện tích đáy. Từ tam giác vuông $$OO'E$$ ($$OO' = R$$, $$\angle O'EO = \frac{\beta}{2}$$) ta tìm được:

$$OE = OO' \operatorname{ctg}\frac{\beta}{2} = R \operatorname{ctg}\frac{\beta}{2}.$$

Tiếp theo lưu ý rằng $$CD = \frac{FE}{\sin\alpha}$$, và do đó:

$$S_{\text{thoi}} = \frac{FE^2}{\sin\alpha} = \frac{4OE^2}{\sin\alpha} = \frac{4R^2 \operatorname{ctg}^2\frac{\beta}{2}}{\sin\alpha}.$$

Thể tích của hình chóp cho đáp số cuối cùng:

$$V = \frac{4}{3} R^3 \frac{\operatorname{ctg}^3\frac{\beta}{2} \operatorname{tg}\beta}{\sin\alpha}.$$

*(Chú thích: trong bản in gốc trên tạp chí «Kvant» trang 53 có lỗi in nhầm $$\operatorname{ctg}^3\frac{\beta}{3}$$ thay vì $$\operatorname{ctg}^3\frac{\beta}{2}$$.)*

### Đôi điều về kỳ thi vấn đáp

Các kỳ thi vấn đáp ở MIEM được tổ chức theo phiếu thi. Mỗi phiếu gồm hai câu hỏi lý thuyết bám sát chặt chẽ «Chương trình thi tuyển sinh». Mỗi thí sinh bốc một phiếu và có khoảng $$45$$ phút chuẩn bị. Sau khi trả lời xong các câu hỏi trong phiếu, thí sinh sẽ nhận thêm các câu hỏi phụ từ những phần lý thuyết không có trong phiếu và các bài toán nhằm kiểm tra khả năng vận dụng lý thuyết vào giải toán. Những bài toán này thường không đòi hỏi tính toán phức tạp. Dưới đây là một vài ví dụ về các câu hỏi và bài toán như thế kèm đôi lời nhận xét.

**1.** *Nếu cộng hai số thập phân vô hạn tuần hoàn thì tổng của chúng có lại là một số thập phân tuần hoàn không?*

Thường ta nhận được câu trả lời đúng: «Có, vì số thập phân tuần hoàn là số hữu tỷ, mà tổng hai số hữu tỷ lại là số hữu tỷ». Nhìn chung điều đó đúng; chỉ cần nói thêm rằng kết quả có thể không chỉ là số thập phân tuần hoàn mà còn có thể là số thập phân hữu hạn, ví dụ: $$0{,}(3) + 0{,}(6) = 1$$ vì $$\frac{1}{3} + \frac{2}{3} = 1$$.

Khó hơn là câu hỏi tiếp theo.

**2.** *Nếu số thập phân thứ nhất có $$p$$ chữ số trong chu kỳ và số thứ hai có $$q$$ chữ số, thì tổng của chúng có thể có chu kỳ độ dài bao nhiêu?*

Thông thường nếu không có gợi ý, thí sinh lúng túng không trả lời đúng được. Trong khi đó, với câu hỏi «Chu kỳ của hàm $$f(x) + g(x)$$ là bao nhiêu nếu chu kỳ của $$f(x)$$ là $$2\pi$$ và của $$g(x)$$ là $$3\pi$$?», thí sinh lại thường trả lời đúng ngay: «$$6\pi$$». Thế nhưng về bản chất cả hai câu hỏi đều thuộc cùng một phần của số học: bội chung nhỏ nhất (BCNN) và ước chung lớn nhất (ƯCLN). Đáp số đúng cho câu hỏi ban đầu là: chu kỳ của tổng không vượt quá BCNN của $$p$$ và $$q$$.

Chúng tôi đề nghị độc giả tự xét một vài ví dụ khi chu kỳ của tổng đúng bằng BCNN và khi nó nhỏ hơn BCNN.

Còn khó hơn nữa là câu hỏi về chu kỳ của *tích* hai số thập phân tuần hoàn, trong đó số thứ nhất có $$p$$ chữ số trong chu kỳ và số thứ hai có $$q$$ chữ số. Chúng tôi chỉ nêu đáp số: chu kỳ của tích không vượt quá $$m(10^n - 1)$$, trong đó $$m$$ là BCNN của $$p$$ và $$q$$, còn $$n$$ là ƯCLN của chúng. Hãy xét ví dụ: $$0{,}(1) \times 0{,}(1) = 0{,}(012345679)$$; ở đây $$p = q = 1$$, chu kỳ của tích gồm $$9$$ chữ số.

**3.** *Cho $$\operatorname{tg}\alpha = a$$, $$\frac{3\pi}{2} < \alpha < 2\pi$$. Tìm $$\sin\alpha$$.*

Tôi đã không ít lần thấy «lời giải» như sau: thí sinh viết

$$\sin^2\alpha = \frac{1}{1 + \operatorname{ctg}^2\alpha},$$

từ đó

$$\sin\alpha = -\sqrt{\frac{1}{1 + \operatorname{ctg}^2\alpha}} = -\sqrt{\frac{a^2}{1 + a^2}} = -\frac{a}{\sqrt{1 + a^2}},$$

và chỉ sau khi được nhắc rằng nếu đẳng thức cuối đúng thì $$\sin\alpha$$ ở góc phần tư thứ IV lại mang dấu dương, thí sinh mới bắt đầu tìm lỗi sai trong lời giải.

**4.** *Xác định dấu của hiệu* $$\left(\frac{3}{8}\right)^{2\sqrt{2}} - 1.$$

Nhân bài toán này phát sinh câu hỏi: $$2^{\sqrt{3}}$$ là gì? Nhiều thí sinh trình bày rất rành mạch tính chất của hàm số mũ nhưng lại không biết trả lời câu hỏi này.

**5.** *Giải phương trình $$x^4 - 10x^2 + 169 = 0$$.*

Thông thường lối giải diễn ra như sau: đặt $$x^2 = y$$, ta được phương trình $$y^2 - 10y + 169 = 0$$ có hai nghiệm phức. Để tìm $$x$$, thí sinh lập luận tiếp rằng ta phải khai căn số phức, mà phép toán này không nằm trong chương trình phổ thông. Dựa vào đó, một số thí sinh đi đến kết luận rằng đề thi tuyển sinh ra những bài mà người chỉ học chương trình phổ thông không giải nổi. Kết luận ấy có đúng không? Có thể nào chỉ vì thấy một bài toán giải được bằng phương pháp ngoài chương trình phổ thông mà vội kết luận như thế không? Phải chăng kết luận ấy cho thấy người nói không biết rằng không phải mọi mệnh đề đảo đều đúng?

Hãy quay lại với phương trình trùng phương của chúng ta:

$$x^4 + 2 \cdot 13 \cdot x^2 + 169 - 36x^2 = 0,$$

từ đó:

$$(x^2 + 13)^2 - 36x^2 = 0,$$

và điều này dẫn tới hai phương trình bậc hai với hệ số thực:

$$x^2 - 6x + 13 = 0, \qquad x^2 + 6x + 13 = 0.$$

Các em hãy thử chứng minh rằng mọi phương trình trùng phương $$x^4 + px^2 + q = 0$$ với $$p^2 - 4q < 0$$ đều có thể đưa về hai phương trình bậc hai hệ số thực bằng phương pháp nêu trên.

**6.** *Vẽ đồ thị hàm số $$y = \arcsin(\sin x)$$.*

Hàm số xác định trên khoảng $$-\infty < x < \infty$$. Do tính tuần hoàn của hàm $$z = \sin x$$, hàm $$y = \arcsin(\sin x)$$ cũng tuần hoàn với chu kỳ $$2\pi$$, nên chỉ cần khảo sát nó chẳng hạn trên đoạn $$\left[-\frac{\pi}{2}, \frac{3\pi}{2}\right]$$.

Trên đoạn $$\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$$ ta có $$\sin y = \sin x$$ và $$y = x$$; còn nếu $$\frac{\pi}{2} \le x \le \frac{3\pi}{2}$$ thì $$-\frac{\pi}{2} \le \pi - x \le \frac{\pi}{2}$$ và từ đẳng thức $$\sin(\pi - x) = \sin x$$ suy ra $$y = \pi - x$$. Đồ thị cuối cùng được vẽ trên hình 2.

![Hình 2: Đồ thị hàm số răng cưa y = arcsin(sin x)](/public/kvant/1971-04/figures/scan-0055.jpg)

### Các bài toán tự luyện từ các đề thi viết khác năm 1970

1. Từ hai điểm $$A$$ và $$B$$ cách nhau $$28\text{ km}$$, hai người đi bộ đồng thời khởi hành đi ngược chiều nhau. Lẽ ra họ gặp nhau sau $$3{,}5$$ giờ, nhưng người thứ hai dừng lại nghỉ $$0{,}5$$ giờ, và khi gặp nhau hóa ra người thứ nhất đi nhiều hơn người thứ hai $$2\text{ km}$$. Hãy tìm vận tốc của hai người đi bộ.
2. Giải phương trình

$$\sqrt{\frac{\sqrt{x^2 + 28^2} + x}{x}} - \sqrt{x\sqrt{x^2 + 28^2} - x^2} = 3.$$

3. Giải phương trình

$$\sqrt{2\operatorname{ctg} x + \frac{1}{\sin^2 x}} + \sqrt{2\operatorname{tg} x + \frac{1}{\cos^2 x}} = 2\operatorname{ctg} 2x.$$

4. Giải bất đẳng thức

$$\frac{\left\lvert 3\log_5 \frac{1}{x^2} \right\rvert}{\log_5 \lvert x + 2 \rvert} \le 6.$$

5. Đáy của một hình chóp là một tam giác cân có hai cạnh bên mỗi cạnh dài $$b$$. Các mặt bên của hình chóp đi qua hai cạnh đó vuông góc với mặt phẳng đáy và hợp với nhau một góc $$\alpha$$. Góc giữa mặt bên thứ ba và mặt phẳng đáy cũng bằng $$\alpha$$. Hãy xác định bán kính mặt cầu nội tiếp hình chóp này.

Giải các phương trình:
6. $$\sqrt{x^2 + 1} + \sqrt{x^2 - 2x + 3} = 3$$.
7. $$3\sin x + 5\cos x = \sqrt{17 + 8\cos 2x + 15\sin 2x}$$.

## Giải đấu Toán học hàm thụ {#bai-14}

*Thông tin · V. M. Rozentuller · Trang 56–57*

Năm 1966, trên các trang báo thiếu nhi Leningrad «Leninskie iskry» (Tia lửa Lenin), một giải đấu toán học hàm thụ dành cho học sinh lớp 3–8 đã lần đầu tiên được công bố. Nó đã trở thành truyền thống và nay được tổ chức hàng năm.

Khi mở giải đấu, ban tổ chức chỉ dự tính cho học sinh Leningrad và tỉnh Leningrad, nhưng thật bất ngờ là tòa soạn bắt đầu nhận được thư gửi lời giải từ Gorky, Volgograd, Donetsk, Moskva, Pskov và tỉnh Pskov, Yeisk cùng nhiều vùng và thành phố khác trên Tổ quốc chúng ta.

Đông đảo bạn bè đã giúp đỡ giải đấu bằng lời động viên, lời khuyên và những bài toán hay. Trong số đó có giáo sư Học viện Sư phạm Quốc gia Leningrad (LGPI) mang tên Herzen I. Ya. Depman, phó chủ tịch Viện Hàn lâm Khoa học Sư phạm Liên Xô A. I. Markushevich, giáo sư Đại học Quốc gia Leningrad (LGU) và viện sĩ thông tấn Viện Hàn lâm Khoa học Liên Xô D. K. Faddeev, viện sĩ M. A. Lavrentyev, viện sĩ Yu. V. Linnik, nhà khoa học Ba Lan Wacław Sierpiński, cùng các phó giáo sư, nghiên cứu sinh và sinh viên của LGU và LGPI mang tên Herzen.

Về mặt chính thức giải đấu mang tên là hàm thụ, nhưng thực ra chỉ có hai vòng đầu là hàm thụ. Vòng thứ ba thi trực tiếp: ngày 27 tháng 3 hàng năm, những ai đã vượt qua thử thách của hai vòng đầu sẽ tụ hội tại Leningrad.

Trong năm năm, số thí sinh của giải đấu đã tăng từ ba trăm lên hơn ba nghìn người. Vào vòng ba năm 1966 có $$40$$ học sinh được mời, còn năm 1970 là $$212$$. Nhiều thí sinh của giải đấu đã thi đỗ vào Trường Toán hàm thụ (ZMSH) trực thuộc LGU ngay khi còn học lớp 7, lớp 8. Một số còn «nhảy lớp» và học rất giỏi. Những thí sinh xuất sắc nhất của giải đấu vào học tại các trường chuyên toán–lý trực thuộc LGU.

Thật vui mừng khi nhận thấy rằng từ năm 1967, những người chiến thắng của giải đấu chúng tôi bắt đầu giành giải tại Olympic Toán học Toàn Liên Xô.

Igor Frenkel năm 1967 giành giải nhì lớp 8 và năm 1968 giành giải nhì lớp 9. Andrey Babichev năm 1968 giành giải nhì lớp 8 và năm 1970 giành giải nhì lớp 10. Cũng trong năm 1970, Vladimir Shvarts giành giải nhì và Aleksandr Merkuryev giành giải ba lớp 8, còn Vladimir Volodarsky giành giải ba lớp 10.

Aleksey Aleksandrov giành giải nhất lớp 9 năm 1970 và được chọn vào đội tuyển Liên Xô tham dự Olympic Toán học Quốc tế lần thứ XII, tổ chức vào tháng 6 năm 1970 tại Budapest. Aleksey đạt $$35$$ điểm và nhận bằng khen hạng nhì.

Trong thời gian diễn ra giải đấu, chúng tôi đã tổ chức các buổi gặp gỡ giữa các thí sinh với những người đoạt giải Olympic toàn Liên Xô và quốc tế, cũng như các thầy cô của trường nội trú chuyên toán–lý số 45 trực thuộc LGU, đứng đầu là giảng viên LGU M. I. Bashmakov.

Tại một trong những buổi gặp gỡ đó, các học sinh lớp 7 được ra một bài toán: «Đi tàu thủy xuôi rồi ngược trên sông một quãng đường khứ hồi có lợi hơn, hay đi cùng quãng đường đó trên hồ có lợi hơn?»

Học sinh lớp 7 giải bài đó bằng phương trình. Nhưng một học sinh lớp 5 cũng bắt tay vào giải:
— Đi trên hồ có lợi hơn, — cậu nói.
— Đúng rồi. Nhưng em giải như thế nào? — mọi người hỏi.
— Em lập luận thế này. Nếu vận tốc của tàu thủy đúng bằng vận tốc dòng nước, tàu sẽ không bao giờ quay trở về được. Còn trên hồ thì lúc nào nó cũng quay về được. Vậy đi trên hồ có lợi hơn.

Dĩ nhiên, lập luận đó chưa phải là một lời giải chặt chẽ, ta còn phải chứng minh rằng hoặc lúc nào đi sông cũng lợi hơn, hoặc lúc nào đi hồ cũng lợi hơn. Dù vậy, đó vẫn là một trực giác gợi ý tuyệt vời giúp kiểm tra đáp số.

Dưới đây là một số bài toán trong vòng thi thứ ba (thi trực tiếp) của Giải đấu Toán học hàm thụ năm 1970:

1. Có bao nhiêu tam giác vuông có độ dài các cạnh là số nguyên nếu một trong hai cạnh góc vuông của chúng bằng $$15$$?
2. Bốn cô bạn được hỏi Anya sống ở đại lộ nào và nhà số mấy tại Leningrad. Mỗi cô đưa ra hai phát biểu:
   - Cô thứ nhất: a) Anya sống ở đại lộ Nevsky; b) số nhà là $$84$$.
   - Cô thứ hai: a) Anya không sống ở đại lộ Nevsky cũng không sống ở đại lộ Chkalovsky; b) số nhà chia hết cho $$2$$, cho $$3$$, cho $$4$$ và cho $$6$$.
   - Cô thứ ba: a) Anya sống ở đại lộ Chkalovsky; b) số nhà là $$96$$.
   - Cô thứ tư: a) Anya sống ở đại lộ Moskovsky; b) số nhà chia hết cho $$6$$.

   Trong mỗi cặp phát biểu của từng cô bạn, có đúng một phát biểu đúng và một phát biểu sai. Hỏi Anya sống ở đâu? *(Chú thích: Các đại lộ nói trên nằm ở những quận khác nhau của Leningrad, không cắt nhau và không có số nhà chung.)*
3. Không một số nào trong $$40$$ số nguyên đã cho chia hết cho $$5$$. Chứng minh rằng tổng các lũy thừa bậc $$40$$ của các số này chia hết cho $$5$$.
4. Trong một tứ giác lồi không có cặp cạnh đối nào song song và không có cặp cạnh kề nào vuông góc, người ta kẻ hai đường chéo. Giả sử diện tích các tam giác tạo thành đều là số nguyên. Hỏi tích của bốn số nguyên đó có thể là một số tận cùng bằng $$1970$$ không? Bằng $$1971$$ không?
5. Cho $$a, b, c$$ là các số nguyên và $$a + b + c$$ chia hết cho $$6$$. Chứng minh rằng $$a^5 + b^3 + c$$ cũng chia hết cho $$6$$.

## Olympic, Olympic {#bai-15}

*Thông tin · Trang 57*

Trong những ngày nghỉ xuân ở hầu hết các tỉnh, vùng và nước cộng hòa của đất nước chúng ta đều đã diễn ra các kỳ thi Olympic Vật lý và Toán học. Đồng thời, tại đó cũng tổ chức phỏng vấn những học sinh muốn tới trường hè tại Akademgorodok ở Novosibirsk và thi tuyển vào trường nội trú chuyên toán–lý Moskva cùng các trường chuyên khác (xem chi tiết trong «Kvant» № 1, tr. 58–59 và «Kvant» № 4, tr. 51 năm 1970). Ba người chiến thắng của mỗi kỳ Olympic địa phương này, cùng các thí sinh đoạt giải nhất và giải nhì vòng chung kết năm trước, sẽ tụ hội vào giữa tháng Tư cho vòng chung kết Olympic Toàn Liên Xô tại Riga (môn toán) và tại Novosibirsk (môn vật lý).

Chúng tôi sẽ giới thiệu với độc giả tạp chí kết quả của kỳ Olympic Toàn Liên Xô sau vài tháng nữa. Dưới đây là một số bài toán trích từ các kỳ Olympic đó:

1. Hai người chơi một trò chơi như sau. Trước mặt họ có hai đống que diêm. Một người vứt bỏ một đống nào đó và chia đống còn lại thành hai đống. Người thứ hai lại vứt bỏ một trong hai đống và chia đống kia thành hai, cứ tiếp tục như vậy. Ai không thể đi nước tiếp theo vì mỗi đống chỉ còn một que diêm thì thua. Ai sẽ thắng nếu chơi tối ưu — người đi trước hay đối thủ — nếu ban đầu một đống có $$20$$ que và đống kia có $$25$$ que? *(Lớp 7–10).*
2. Trên đường tròn đánh dấu mười điểm. Có bao nhiêu đường gấp khúc hở, không tự cắt, gồm chín đoạn thẳng có đỉnh tại các điểm đó? *(Lớp 7–10).*
3. Mười chú kiến tinh nghịch quyết định kéo một sợi chỉ khỏi mặt bàn. Chúng phải làm thế nào nếu lực kéo của mỗi chú kiến hơi nhỏ hơn $$\frac{1}{10}$$ lực ma sát tác dụng lên sợi chỉ khi nó trượt dọc mặt bàn? *(Lớp 7).*
4. Một nhà du hành vũ trụ khối lượng $$100\text{ kg}$$ ở bên ngoài con tàu vũ trụ có khối lượng $$5000\text{ kg}$$, nối với tàu bằng một sợi dây dài $$64\text{ m}$$. Hãy tính lực căng của sợi dây nếu con tàu nằm giữa nhà du hành và Trái Đất trên đường thẳng nối tâm khối của chúng. Giả sử con tàu chuyển động trên quỹ đạo tròn bán kính $$6400\text{ km}$$. *(Lớp 10).*

## Ở hai bên tấm gương {#bai-16}

*Điểm sách · Thư mục · Yu. M. Bruk · Trang 58–59*

> «Điều đầu tiên cậu nhìn thấy sáng hôm đó khi thức dậy là Tigger, đang ngồi trước tấm gương và dán mắt vào hình phản chiếu của mình.
> — Chào buổi sáng! — Pooh nói.
> — Chào buổi sáng! — Tigger đáp. — Nhìn xem, ở đây có ai đó giống hệt tớ. Tớ cứ tưởng chỉ có mình tớ như thế chứ.»
>
> *A. A. Milne, «Winnie-the-Pooh»*

«Ngày xửa ngày xưa có một con yêu tinh gian ác vô cùng — đó chính là quỷ dữ. Một hôm nó rất vui vẻ: nó chế ra được một tấm gương khiến mọi thứ tốt đẹp và tươi sáng khi soi vào đều teo nhỏ đi đến mức không còn thấy gì, còn mọi thứ xấu xa và bẩn thỉu lại nổi bật lên và trông còn tệ hại hơn.» Câu chuyện cổ tích về Bà Chúa Tuyết bắt đầu như vậy.

Chúng ta đã làm quen với câu chuyện của nhà văn Đan Mạch nổi tiếng Hans Christian Andersen từ khi còn rất nhỏ. Còn với tấm gương thì hẳn là còn sớm hơn nữa. Không nghi ngờ gì nữa, gương là dụng cụ vật lý phổ biến nhất. Nhà nào cũng có gương. Không quá lời khi nói rằng mỗi ngày, vô tình hay hữu ý, chúng ta đều soi mình vào đó ít nhất một lần. Con người đã biết làm gương từ vài nghìn năm trước. Còn chuyện tấm gương có thể làm được những gì thì được kể trong cuốn sách của Irwin Gluck, có tựa đề đúng như thế: *«Và tất cả những điều đó đều do gương làm nên»* (*И все это делают зеркала*). Sách do Nhà xuất bản «Mir» phát hành năm 1970. Bất kỳ ai đọc cuốn sách này cũng sẽ vô cùng thích thú, sẽ nhìn những đồ vật quen thuộc dưới một góc độ mới và chắc chắn sẽ khám phá ra điều gì đó mới mẻ cho bản thân.

![Bìa cuốn sách «Và tất cả những điều đó đều do gương làm nên» của I. Gluck](/public/kvant/1971-04/figures/scan-0058.jpg)

Nhiếp ảnh và thiên văn học, y học và hàng hải, kỹ thuật vũ trụ và các phép đo vật lý chính xác cao đòi hỏi vô số loại gương với công dụng và cấu tạo rất khác nhau. Những chiếc gương đầu tiên do con người tạo ra là gương kim loại — bởi lẽ con người biết khai thác kim loại sáng bóng sớm hơn biết làm thủy tinh. Tuy nhiên, gương thủy tinh cũng có tuổi đời rất đáng kính: người ta đã chế tạo chúng từ một nghìn rưỡi năm trước Công nguyên. Còn việc sản xuất hàng loạt gương thủy tinh bắt đầu muộn hơn nhiều, vào thời Phục Hưng ở Ý. Tại Venice, người ta tráng lên thủy tinh một lớp hỗn hống — hỗn hợp nhão gồm thiếc và thủy ngân. Công nghệ của Venice vẫn còn tồn tại tới tận ngày nay.

Trong cuốn sách của I. Gluck có kể chi tiết việc chế tạo gương đã trở nên có ý nghĩa khoa học lớn lao ra sao sau khi kính thiên văn và kính hiển vi được phát minh vào đầu thế kỷ XVII. Đúng là những dụng cụ quang học đầu tiên chưa dùng đến gương. Nhưng chẳng bao lâu sau người ta đã phát minh ra kính thiên văn phản xạ, nay quen gọi là kính phản xạ Newton. Xin nhắc lại rằng có ít nhất hai lý do khiến kính thiên văn phản xạ ưu việt hơn kính khúc xạ. Lý do thứ nhất là thấu kính làm tán sắc ánh sáng trắng, khiến ảnh bị viền màu và mờ đi. Lý do thứ hai là thấu kính, đặc biệt là thấu kính đường kính lớn, rất khó mài chính xác. Nhận định của tác giả cuốn sách rằng ý tưởng về kính phản xạ nảy sinh ở Newton và năm 1672 Newton kết luận không thể chế tạo kính khúc xạ làm hài lòng người quan sát sao ở xa là chưa hoàn toàn chuẩn xác. Trong lịch sử vật lý, người phát minh thực sự ra kính thiên văn phản xạ được công nhận là James Gregory. Ông đã đề xuất cấu tạo của chiếc kính đó từ năm 1663, nhưng tự mình không chế tạo được. Còn người đầu tiên chế tạo thành công kính phản xạ chính là Isaac Newton.

Chiếc kính phản xạ lớn đường kính năm mét của Đài thiên văn Mount Palomar ở California được xây dựng trong hơn $$20$$ năm. Nhờ nó người ta đã chụp được nhiều bức ảnh độc đáo về các thiên hà và tinh vân xa xôi.

Tác giả cuốn sách phân tích ưu nhược điểm của các loại dụng cụ khác nhau (kính khúc xạ và kính phản xạ). Trong sách cũng kể gương của kính phản xạ có thể hoàn hảo đến mức nào, cách tự làm một chiếc kính phản xạ nghiệp dư và có thể quan sát gì bằng nó. Độc giả còn biết thêm về kính thiên văn vô tuyến. Kích thước của chúng còn đồ sộ hơn nhiều. Chẳng hạn, chảo anten của kính thiên văn vô tuyến ở Đài thiên văn Jodrell Bank tại Anh có đường kính $$75\text{ m}$$. Kính thiên văn vô tuyến cần thiết không chỉ để quan sát các vật thể vũ trụ xa xôi, mà còn để theo dõi và liên lạc với các tàu vũ trụ nhân tạo.

Gương được sử dụng rộng rãi trong đủ mọi phép đo vật lý. Việc cải tiến kỹ thuật chế tạo gương (sách cũng viết kỹ về điều này) đã cho phép thực hiện những thí nghiệm độc đáo về tầm quan trọng và độ chính xác.

Michelson đã đo tốc độ ánh sáng bằng gương.\* Tác giả mô tả cả những thí nghiệm đo tốc độ ánh sáng khác. Từ lâu gương đã được dùng để đo khoảng cách, đo độ cao thiên thể trên đường chân trời (kính lục phân hàng hải — một trong những dụng cụ đo bằng gương đầu tiên — được John Hadley phát minh năm 1731). Nhờ chấm sáng phản xạ từ một chiếc gương nhỏ gắn trên điện kế, người ta có thể đo những dòng điện rất yếu. Gương cũng được dùng trong địa chấn kế; gương ghi lại góc quay rất nhỏ trong các thí nghiệm đo hằng số hấp dẫn. Vi trắc kế quang học và giao thoa kế, kính soi đáy mắt (dụng cụ của bác sĩ nhãn khoa) — tất cả đều được I. Gluck xếp vào khía cạnh «thực dụng» của gương. Cũng thuộc nhóm này tất nhiên là việc dùng gương để hội tụ năng lượng Mặt Trời và chuyển hóa ánh sáng Mặt Trời thành điện năng. Tác giả lưu ý rằng tuy đã có khá nhiều động cơ năng lượng Mặt Trời hoạt động, chúng vẫn chưa cạnh tranh nổi với động cơ diesel và động cơ đốt trong. Tuy vậy, nếu động cơ Mặt Trời tạm thời chưa có lợi về kinh tế thì pin Mặt Trời trên các con tàu vũ trụ lại hoạt động rất thành công.

«Nghề mới của gương» — đó là cách I. Gluck gọi ứng dụng của gương trong kỹ thuật laser. Nhân tiện, sách cũng mô tả nguyên lý hoạt động, cấu tạo của laser và triển vọng ứng dụng của nó.

Khá nhiều trang sách được dành cho các trò chơi và ảo thuật với gương. Đây là một trong những công dụng lâu đời nhất nhưng không bao giờ cũ của gương. «Phép màu gương», «Phản xạ bội», «Kính vạn hoa», «Lò nướng Mặt Trời», «Ảnh lơ lửng giữa không trung» — đó là tên một số tiểu mục. Chúng tôi sẽ không mô tả chi tiết — độc giả sẽ dễ dàng tự hiểu bản chất vật lý của những thí nghiệm đơn giản mà đầy bất ngờ và kỳ thú này. Bên cạnh những thí nghiệm thuần túy giải trí, sách còn mô tả các thí nghiệm giúp hiểu rõ nguyên lý vật lý của nhiếp ảnh. Chẳng hạn, độc giả sẽ biết những thủ thuật ảnh nào có thể thực hiện bằng cách kết hợp máy ảnh với các loại gương, và làm thế nào dùng gương cầu lõm thay cho thấu kính khi chụp ảnh.

Có thú vị không khi nhìn vào mắt người? Nhìn từ bên ngoài ta tưởng đã thấy rõ nó khi soi gương hay nhìn mắt bạn bè. Nhưng nhờ gương ta còn có thể quan sát được cả cấu tạo bên trong của mắt. Cách làm như thế nào, bạn cũng sẽ đọc thấy trong sách. Một mô tả thú vị nhưng đáng tiếc là hơi sơ lược về hiệu ứng lập thể khép lại chương viết về các trò vui với gương.

Chương «Quang học kỳ lạ của gương» dành cho các định luật quang hình học và quy tắc dựng ảnh qua gương. Về thực chất, chỉ trong vài trang chương này trình bày toàn bộ các quy tắc cơ bản và thủ thuật giải các bài toán sơ cấp về gương. Tác giả đặc biệt chú ý phân biệt ảnh thật và ảnh ảo.

Và cuối cùng, chương kết thúc cuốn sách dành cho các thí nghiệm với gương mà tác giả đề nghị bạn đọc tự thực hiện. Hầu như mọi thí nghiệm đều có thể làm với dụng cụ tối thiểu, nhiều thí nghiệm làm ngay tại nhà. Chương cuối này kết hợp rất ăn ý với cuốn *«Thí nghiệm về thị giác»* của J. Gregg, cũng do Nhà xuất bản «Mir» phát hành năm 1970.

Cuốn sách của I. Gluck được viết khá sinh động, tuy có phần hơi không đồng đều. Một số vấn đề được trình bày quá cô đọng, trong khi ở chỗ khác vài sự kiện lại bị lặp lại trên nhiều trang. Một số điểm chưa chính xác của tác giả đã được dịch giả đính chính trong phần chú thích, và may mắn là số lượng đó không nhiều. Nhìn chung, cuốn sách đọc rất cuốn hút và chắc chắn thuộc loại sách rất bổ ích cho cả học sinh lẫn giáo viên.

*\* Ngày Michelson đo tốc độ ánh sáng (1884) được nêu chưa chính xác. Thí nghiệm đầu tiên được tiến hành năm 1882, còn các kết quả chính xác và tin cậy hơn thu được trong thí nghiệm nổi tiếng năm 1887 tiến hành cùng Morley (B. Jaffe, «Michelson và tốc độ ánh sáng», 1963).*

## Liên Xô — quê hương của du hành vũ trụ {#bai-17}

*Góc người sưu tầm · A. V. Altykis · Trang 60–61*

![Bộ tem Liên Xô và Ba Lan kỷ niệm các nhà tiên phong du hành vũ trụ và những chuyến bay đầu tiên](/public/kvant/1971-04/figures/scan-0060.jpg)

Những thành tựu trong công cuộc chinh phục vũ trụ đã trở thành hiện thực nhờ công trình của các nhà khoa học Nga K. E. Tsiolkovsky, N. I. Kibalchich, F. A. Tsander, S. P. Korolev cùng nhiều người khác.

Nhà bác học kiệt xuất — người cha của ngành du hành vũ trụ — xứng đáng được coi là K. E. Tsiolkovsky (1857–1935). Từ năm 1886, ông đã nghiên cứu một cách có hệ thống lý thuyết chuyển động của các thiết bị phản lực. Tsiolkovsky đã xây dựng sơ đồ tên lửa đẩy nhiều tầng để đưa con tàu nặng hàng tấn phục vụ chuyến bay liên hành tinh của con người lên quỹ đạo, đồng thời chứng minh về mặt lý thuyết nguyên lý bay của tên lửa và việc chế tạo động cơ tên lửa nhiên liệu lỏng.

Con tem đầu tiên in chân dung K. E. Tsiolkovsky được phát hành năm 1951 trong bộ tem «Các nhà bác học Nga vĩ đại» (họa sĩ V. Zavyalov), và về sau tem in chân dung ông xuất hiện nhiều lần cả ở Liên Xô lẫn nước ngoài.

Chẳng hạn, ta thấy chân dung Tsiolkovsky trong bộ tem phát hành năm 1964 (được in theo hai biến thể: có răng cưa và không răng cưa) tôn vinh những người đặt nền móng cho lý thuyết và kỹ thuật tên lửa — K. E. Tsiolkovsky, N. I. Kibalchich và F. A. Tsander. Sơ đồ tên lửa vũ trụ của Tsiolkovsky được in trên tem của Cộng hòa Nhân dân Hungary và Cộng hòa Nhân dân Ba Lan phát hành năm 1964 và 1963. Như thấy trên ảnh chụp, trên con tem Ba Lan ở bên phải tên lửa Tsiolkovsky có ghi công thức chuyển động của tên lửa do ông tìm ra năm 1903.

Giấc mơ bao đời của nhân loại — trở thành người đầu tiên chế tạo vệ tinh nhân tạo của Trái Đất và tàu vũ trụ có người lái — đã được các nhà khoa học, kỹ sư và công nhân Liên Xô hiện thực hóa dưới sự lãnh đạo của nhà khoa học và tổng công trình sư kiệt xuất S. P. Korolev (1906–1966). Chân dung điêu khắc của ông trên nền vệ tinh nhân tạo đầu tiên của Trái Đất và đài tưởng niệm những thắng lợi của nhân dân Xô viết trong chinh phục vũ trụ được in trên con tem phát hành nhân Ngày Du hành Vũ trụ năm 1969.

Ngày 4 tháng 10 năm 1957, nhân loại biết tin Liên Xô phóng vệ tinh nhân tạo đầu tiên của Trái Đất. Sự kiện này đánh dấu sự mở đầu của kỷ nguyên vũ trụ mới. Trở thành cường quốc vũ trụ đầu tiên, Liên Xô đã phát hành con tem đầu tiên (ngày 5 tháng 11 năm 1957) kỷ niệm buổi đầu nghiên cứu không gian vũ trụ, trên đó in hình vệ tinh trên quỹ đạo quanh quả địa cầu.

Ngày 12 tháng 4 năm 1961, lúc 9 giờ 07 phút, Liên Xô phóng lên quỹ đạo gần Trái Đất con tàu vệ tinh đầu tiên trên thế giới «Vostok» với một con người trên khoang — công dân Liên Xô Yuri Alekseevich Gagarin. Lúc 10 giờ 55 phút, sau $$108$$ phút ở trong vũ trụ, tàu đã hạ cánh xuống khu vực định sẵn. Ngay ngày hôm sau, con tem đầu tiên kỷ niệm sự kiện này đã ra đời. Trên tem in chân dung Yu. A. Gagarin và dòng chữ «Con người của Đất nước Xô viết trong vũ trụ 12-IV-1961».

Về sau nhiều quốc gia đã phát hành tem kỷ niệm chuyến bay đầu tiên của con người vào vũ trụ. Sau chuyến bay đó, các chuyến phóng tàu vũ trụ có người lái nối tiếp nhau, và tất cả đều được đánh dấu bằng các mẫu tem ở nhiều nước trên thế giới. Trên bức ảnh, các em thấy một số con tem kỷ niệm các vụ phóng tàu có người lái của Liên Xô.

Ngày 12 tháng 10 năm 1964, con tàu vũ trụ ba chỗ ngồi «Voskhod» được phóng lên. Trên tem ta thấy phi hành đoàn của con tàu gồm chỉ huy V. M. Komarov, nhà nghiên cứu khoa học — phó tiến sĩ khoa học kỹ thuật K. P. Feoktistov và bác sĩ B. B. Egorov.

Ngày 18 tháng 3 năm 1965, con tàu «Voskhod-2» với hai nhà du hành P. I. Belyaev và A. A. Leonov được đưa lên quỹ đạo quanh Trái Đất. Ở vòng bay thứ hai, A. A. Leonov lần đầu tiên trên thế giới thực hiện bước đi bộ ngoài khoảng không vũ trụ. Ở trong không gian $$20$$ phút (trong đó $$10$$ phút ở ngoài tàu), ông đã quay trở lại tàu an toàn. Trong thời gian ấy ông bay qua quãng đường từ bờ Biển Đen tới đảo Sakhalin với vận tốc $$28\,000$$ kilômét mỗi giờ. Trên một trong các con tem ta thấy hình ảnh A. A. Leonov bay trong vũ trụ bên cạnh tàu «Voskhod-2».

Các ngày 11, 12 và 13 tháng 10 năm 1969, ba con tàu vũ trụ «Soyuz-6», «Soyuz-7» và «Soyuz-8» lần lượt được phóng lên quỹ đạo gần Trái Đất để bay phối hợp. Chân dung các thành viên phi hành đoàn được in trên dải liền ba con tem: G. S. Shonin và V. N. Kubasov (tàu «Soyuz-6»), A. V. Filipchenko, V. N. Volkov và V. V. Gorbatko (tàu «Soyuz-7»), V. A. Shatalov và A. S. Eliseev (tàu «Soyuz-8»). Cả hai thành viên của tàu «Soyuz-8» đều bay vào vũ trụ lần thứ hai.

Ngày 1 tháng 6 năm 1970, tàu vũ trụ «Soyuz-9» được đưa lên quỹ đạo Trái Đất. Phi hành đoàn A. G. Nikolaev (lần thứ hai vào vũ trụ) và V. I. Sevastyanov xuất hiện trên con tem phát hành nhân chuyến bay này. Sau $$424$$ giờ trong không gian (kỷ lục về thời lượng chuyến bay vũ trụ) và hoàn thành chương trình nghiên cứu rộng lớn, tàu «Soyuz-9» đã hạ cánh thành công ngày 19 tháng 6.

## Bao nhiêu màu sơn? {#bai-18}

*Bài toán ngắn · Trang 61*

Trên bìa tạp chí, các em thấy bốn đường tròn, trong mỗi đường tròn có kẻ một dây cung. Chúng chia mặt phẳng thành một số miền. Các miền này được tô bằng ba màu sơn sao cho hai miền kề nhau có màu khác nhau. (Hai miền được gọi là kề nhau nếu biên của chúng có chung một đoạn thẳng hoặc một cung. Hai miền chỉ có chung một điểm không được coi là kề nhau.) Ta gọi cách tô như vậy là *tô đúng*, và một điểm thuộc biên của nhiều hơn hai miền gọi là một *đỉnh*.

Hãy chứng minh rằng nếu mặt phẳng bị chia thành các miền:
a) bởi một số đường thẳng, thì để tô đúng chỉ cần hai màu sơn;
b) bởi các đường tròn mà trong mỗi đường tròn có kẻ một dây cung, thì để tô đúng chỉ cần ba màu sơn;
c) bởi các đường tùy ý sao cho tại mỗi đỉnh có một số chẵn miền gặp nhau, thì để tô đúng chỉ cần hai màu sơn.

Trong các bài toán này, ba màu sơn là đủ để tô đúng. Hãy đưa ra các ví dụ về cách chia mặt phẳng thành các miền mà ba màu không còn đủ nữa. Hãy kiểm tra rằng trong mỗi ví dụ của các em, bốn màu sơn là đủ để tô đúng.

Ngay từ cuối thế kỷ XIX, người ta đã phát biểu bài toán hỏi rằng liệu bốn màu sơn có đủ để tô đúng một cách chia mặt phẳng tùy ý thành các miền hay không. Nhưng cho tới nay vẫn chưa ai giải được bài toán này. Việc năm màu là đủ thì đã được chứng minh.

Các em có thể đọc thêm về chủ đề này trong cuốn *«Các con số và hình vẽ»* của H. Rademacher và O. Toeplitz (Moskva, «Nauka», 1966) và *«Quy nạp và hình học»* của L. I. Golovina và I. M. Yaglom (Moskva, Gostekhizdat, 1956).

## Đáp số, hướng dẫn, lời giải {#bai-19}

*Chuyên mục đáp số · Trang 62–64*

### Đối với bài «Kinh tế học và bất đẳng thức tuyến tính»

*(Xem «Kvant» № 3)*
1. Nhà máy cần sản xuất $$300$$ xe đạp đường trường và $$200$$ xe đạp đua mỗi ngày.
2. Đáp số được vẽ trên hình 1.
3. Sẽ xuất hiện thêm ràng buộc $$x + y \le S$$. Trên hình 2 vẽ trường hợp khi nghiệm bị thay đổi, vì nghiệm cũ — điểm $$M$$ — nằm ngoài miền chấp nhận mới.
5. a) Các nghiệm sẽ tạo thành đoạn $$M'_1 M'_2$$ của đường thẳng $$a_1 x + b_1 y = c_1 + \delta$$ nằm bên trong tập $$A$$. b) Các nghiệm không thay đổi. c) Các nghiệm sẽ tạo thành đoạn thu hẹp $$M''_1 M_2$$ (điểm $$M''_1$$ nằm trên đoạn $$M_1 M_2$$).

![Hình 1 và Hình 2 minh họa đáp số bài Kinh tế học và bất đẳng thức tuyến tính](/public/kvant/1971-04/figures/scan-0062.jpg)

*(«Kvant» № 4)*
2. Mặt phẳng $$x_1 + x_2 + x_3 = K_0$$ có thể không đi qua cạnh này.

### Đối với bài «Bài toán lôgic và đại số mệnh đề»

**Hướng dẫn.** Khi giải bài tập, nên sử dụng thêm hai đẳng thức tương đương sau (ngoài những đẳng thức đã nêu trong bài):

$$A \lor A \land B \equiv A; \qquad \overline{A} \lor A \land B \equiv \overline{A} \lor B.$$

*(Lưu ý: trong bản in gốc ở vế phải đẳng thức thứ hai có lỗi in thiếu dấu gạch ngang trên chữ $$A$$: ghi $$A \lor B$$.)*

1. Điều lệ câu lạc bộ có thể viết lại như sau:
   1) ủy ban tài chính phải được bầu từ trong thành phần ủy ban chung;
   2) không một thành viên nào của ủy ban thư viện được phép ở trong ủy ban chung.
2. Các câu hỏi thứ nhất, thứ hai và thứ tư có đáp án «có», câu thứ năm có đáp án «không», còn câu thứ ba không thể kết luận chắc chắn điều gì.
3. Bút danh của các nhà văn được phân bố như sau: $$A - Y, \; B - X, \; C - W, \; D - Z$$.

### Đối với bài «Bất đẳng thức lượng giác»

1. $$-\frac{\pi}{3} + 2k\pi \le x \le \frac{\pi}{3} + 2k\pi$$ ($$k = 0, \pm 1, \pm 2, \dots$$).
2. $$\frac{3\pi}{8} + k\pi < x < \frac{9\pi}{8} + k\pi$$ ($$k = 0, \pm 1, \pm 2, \dots$$).
3. $$-\frac{5\pi}{6} + 10k\pi \le x \le \frac{35\pi}{6} + 10k\pi$$ ($$k = 0, \pm 1, \pm 2, \dots$$).
4. $$\frac{1}{3} - \frac{\pi}{6} + \frac{k\pi}{3} < x < \frac{1}{3} + \frac{\pi}{18} + \frac{k\pi}{3}$$ ($$k = 0, \pm 1, \pm 2, \dots$$).
5. $$-\frac{\pi}{2} + k\pi < x_1 \le -\frac{\pi}{3} + k\pi$$, $$\frac{\pi}{3} + m\pi \le x_2 < \frac{\pi}{2} + m\pi$$ ($$k, m = 0, \pm 1, \pm 2, \dots$$).
6. $$\frac{\pi}{3} + k\pi < x < \frac{2\pi}{3} + k\pi$$ ($$k = 0, \pm 1, \pm 2, \dots$$).
7. $$-\frac{\pi}{6} + k\pi < x < \frac{\pi}{6} + k\pi$$ ($$k = 0, \pm 1, \pm 2, \dots$$).
8. $$-\frac{\pi}{2} + k\pi < x_1 \le -\frac{\pi}{6} + k\pi$$, $$\frac{\pi}{6} + m\pi \le x_2 < \frac{\pi}{2} + m\pi$$ ($$k, m = 0, \pm 1, \pm 2, \dots$$).
9. $$2k\pi \le x_1 \le \frac{\pi}{6} + 2k\pi$$, $$\frac{5\pi}{6} + 2m\pi \le x_2 \le \pi + 2m\pi$$ ($$k, m = 0, \pm 1, \pm 2, \dots$$).
10. $$-\pi + 2k\pi < x_1 < -\frac{\pi}{3} + 2k\pi$$, $$\frac{\pi}{3} + 2m\pi < x_2 < \pi + 2m\pi$$ ($$k, m = 0, \pm 1, \pm 2, \dots$$).
11. $$\frac{\pi}{3} + k\pi \le x < \frac{\pi}{2} + k\pi$$ ($$k = 0, \pm 1, \pm 2, \dots$$).
12. $$-\frac{\pi}{3} + 2k\pi \le x \le \frac{\pi}{3} + 2k\pi$$ ($$k = 0, \pm 1, \pm 2, \dots$$).

### Đối với bài «Kỳ thi tuyển sinh môn Toán vào MIEM»

1. $$v_1 = v_2 = 4\text{ km/h}$$.
2. $$\frac{4}{\sqrt{47}}$$.
3. $$\frac{\pi}{2} + \pi n < x \le \frac{3\pi}{4} + \pi n$$ ($$n = 0, \pm 1, \pm 2, \dots$$).
4. $$-3 < x < -1, \ x \ne -2$$, $$x \ge -1 + \sqrt{2}$$.
5. $$b \cos\frac{\alpha}{2} \operatorname{tg}\frac{\alpha}{4}$$.
6. $$x = \frac{7 \pm \sqrt{153}}{16}$$.
7. $$2k\pi - \arcsin\frac{5}{\sqrt{34}} < x < (2k + 1)\pi - \arcsin\frac{5}{\sqrt{34}}$$ ($$k = 0, \pm 1, \pm 2, \dots$$).

### Đối với ghi chú «Giải đấu Toán học hàm thụ»

1. $$113, 112, 15$$; $$39, 36, 15$$; $$25, 20, 15$$; $$17, 8, 15$$; $$15, 0, 15$$ (trường hợp cuối tam giác suy biến thành đoạn thẳng).
2. Anya sống ở đại lộ Nevsky, nhà số $$96$$.
3. **Hướng dẫn.** Nếu một số nguyên không chia hết cho $$5$$ thì lũy thừa bậc bốn của nó chia cho $$5$$ dư $$1$$.
4. **Hướng dẫn.** Chứng minh rằng tích diện tích hai tam giác đối diện bằng nhau. Khi đó tích diện tích cả bốn tam giác là một số chính phương, nên không thể tận cùng bằng $$70$$ hay $$71$$.
5. **Hướng dẫn.** Chỉ cần kiểm tra rằng khi lũy thừa bậc ba hoặc bậc năm các số $$0, 1, 2, 3, 4, 5$$, số dư khi chia cho $$6$$ không thay đổi.

### Đối với «Các bài toán về bánh xe»

1. Tiếp xúc giữa bánh xe và mặt phẳng không xảy ra tại một điểm mà trên một diện tích nào đó (do biến dạng). Vì vậy mặt phẳng tác dụng lên bánh xe các lực có hợp lực hướng như hình 1 (trang 63).
2. Ma sát giữa bánh xe và mặt phẳng là ma sát lăn, nên không thể quy về một lực nằm ngang $$F$$ như trong trường hợp ma sát trượt. Khi lăn, bánh xe hơi biến dạng và ép lõm xuống mặt phẳng, do đó chịu tác dụng của lực $$R$$ hướng gần như hình 2 (trang 63). Vì thành phần nằm ngang của lực này hướng sang trái nên vận tốc bánh xe giảm. Đồng thời mômen của lực này đối với điểm $$O$$ ngược chiều kim đồng hồ nên hãm sự quay của bánh xe.
3. Khi sự quay của các bánh xe chậm lại, chúng có xu hướng trượt (vì xe vẫn muốn lao về phía trước với vận tốc cũ). Do đó giữa bánh xe và mặt đất xuất hiện các lực ma sát rất lớn, và đây là các ngoại lực.
4. Vì bánh xe đầu máy và toa xe không trượt trên ray, ta có $$F_1 \le kP_1$$ và $$F_2 \le kP_2$$, trong đó $$P_1$$ là trọng lượng đầu máy, $$P_2$$ là trọng lượng các toa xe, $$F_1$$ là lực ma sát của bánh đầu máy lên ray, $$F_2$$ là lực ma sát của bánh toa xe lên ray, và $$k$$ là hệ số ma sát thép trên thép. Nhưng từ các bất đẳng thức đó và $$P_2 > P_1$$ hiển nhiên không thể suy ra $$F_2 > F_1$$. Dĩ nhiên $$F_2 \le F_1$$, vì ma sát của bánh toa xe lên ray chủ yếu là ma sát lăn, còn ma sát của bánh đầu máy lên ray là ma sát nghỉ.
5. Trong công thức $$N = Fv$$, đại lượng $$N$$ là công suất do lực $$F$$ sinh ra, còn $$v$$ là vận tốc của điểm đặt lực đó. Nhưng trong đẳng thức $$4Fv = N$$, lực $$F$$ đặt tại vành bánh xe, $$v$$ là vận tốc của tâm bánh xe, còn $$N$$ không phải công suất của lực $$F$$ mà là công suất của các lực do động cơ truyền tới bánh xe. Do đó đẳng thức $$4Fv = N$$ là sai. Về mâu thuẫn thứ hai, đường tác dụng của lực $$R$$ không đi qua như trên hình trang 42, mà lệch sang trái một chút, tức là ở phía trước tâm bánh xe (bánh xe tiếp xúc với mặt đường trên một diện tích). Mômen của lực này đối với tâm $$O$$ hướng theo chiều kim đồng hồ và cân bằng với mômen $$M$$ do động cơ tác dụng lên bánh xe.

### Đối với các bài toán «Kvant dành cho học sinh nhỏ tuổi»

*(«Kvant» № 3, 1971, bìa 3)*
1. $$5$$ ngày.
2. Đặt lên mỗi đĩa cân $$5$$ đồng xu. a) Nếu cân thăng bằng thì đồng xu giả nằm trong $$5$$ đồng còn lại, còn trên cân toàn đồng thật. Chỉ cần so sánh trọng lượng $$5$$ đồng còn lại với một trong hai nhóm đồng thật. b) Nếu một đĩa cân nặng hơn thì $$5$$ đồng còn lại là thật. Lần cân thứ hai so sánh nhóm $$5$$ đồng thật này với nhóm nặng hơn ở lần cân đầu. Nếu cân thăng bằng thì đồng giả nhẹ hơn đồng thật; nếu nhóm nặng hơn ở lần đầu vẫn nặng hơn thì đồng giả nặng hơn đồng thật.
3. $$19$$ và $$21$$.
4. Một trong các cách xếp có thể được vẽ trên hình 1 (trang 64).
5. Cắt bỏ tam giác $$ABD$$ (hình 2, trang 64), lật ngược lại và gấp tờ giấy theo các đường $$AB, BC, AC$$. Để bốn góc hình vuông chụm lại tại đỉnh của hình chóp tương lai, chỉ cần các đoạn được đánh dấu trên hình bằng nhau. Chẳng hạn có thể lấy $$AD = 2BD$$.

## Các bài toán («Kvant» dành cho học sinh nhỏ tuổi) {#bai-20}

*Bìa trang 3 · Trang 64a*

![Hình 1: Thanh sô-cô-la có rãnh chia ô; Hình 2: Ba vòng dây đan nhau; Hình 3: Đẳng thức sai bằng que diêm XXIII / VII = II](/public/kvant/1971-04/figures/scan-0064_a.jpg)

1. Cần ít nhất bao nhiêu lần bẻ để bẻ hoàn toàn thanh sô-cô-la (hình 1) thành từng miếng nhỏ? Chỉ được phép bẻ dọc theo các đường thẳng là rãnh lõm trên thanh sô-cô-la.
2. Ở đây có một bài thơ rất nổi tiếng bị mã hóa. Các em có thể giải mã nó không?

> Мяжя Дяма клёнгё брящэд,
> Юлёмыря ф лэщгю нащыг.
> Дыжэ, Дямэщгя, мэ брящъ,
> Мэ юдёмэд ф лэщгэ нащ.

*(Gợi ý ngữ cảnh: Đây là bài thơ Nga nổi tiếng bị thay thế từng chữ cái theo bảng mã — «Наша Таня громко плачет, / Уронила в речку мячик. / Тише, Танечка, не плачь, / Не утонет в речке мяч» của A. Barto.)*

3. Trên hình 2 vẽ ba vòng dây. Nếu cắt vòng trên cùng thì hai vòng còn lại sẽ tách rời nhau, nhưng nếu cắt một trong hai vòng dưới thì hai vòng còn lại vẫn móc vào nhau. Hãy thử đan ba vòng dây sao cho khi cắt bất kỳ vòng nào trong ba vòng, hai vòng còn lại đều tách rời nhau.
4. Ở đây một số chữ số bị mã hóa bằng dấu nhân ($$\times$$). Hãy thử giải mã phép chia sau:

- Số bị chia: $$\times\times 7\times\times\times\times\times\times$$
- Số chia: $$\times\times 7\times\times$$
- Thương: $$\times\times\times 7\times$$
- Các bước trừ lần lượt:
  - Bước 1: $$\times\times\times\times\times\times$$ cho dư $$\times\times\times\times 7\times$$
  - Bước 2: $$\times\times\times\times\times\times\times$$ cho dư $$\times 7\times\times\times$$
  - Bước 3: $$\times 7\times\times\times$$ cho dư $$\times\times\times\times\times\times$$ *(xuống hai chữ số: 7 hàng)*
  - Bước 4: $$\times\times\times\times 7\times\times$$ cho dư $$\times\times\times\times\times\times$$
  - Bước 5: $$\times\times\times\times\times\times$$ cho dư $$0$$.
5. Đẳng thức bằng que diêm vẽ trên hình 3 ($$\text{XXIII}/\text{VII} = \text{II}$$) là sai. Hãy chuyển chỗ đúng một que diêm để đẳng thức đúng với độ chính xác đến $$0{,}01$$. *(Gợi ý: Xem bài «Liên phân số» của N. M. Beskin trong «Kvant» № 1, 1970.)*

## Ô chữ {#bai-21}

*Bìa trang 4 · Trang 64b*

![Lưới ô chữ hình tròn đăng trên bìa sau tạp chí Kvant số 4 năm 1971](/public/kvant/1971-04/figures/scan-0064_b.jpg)

### Theo bán kính

1. Người đầu tiên trên thế giới thực hiện chuyến bay vào vũ trụ.
2. Mệnh lệnh phát ra khi phóng tàu vũ trụ.
3. Tên con tàu vũ trụ đầu tiên đưa con người bay lên quỹ đạo.
4. Chỉ huy tàu «Soyuz-9».
5. Một khái niệm vật lý.
6. Tiểu hành tinh có khoảng cách trung bình tới Mặt Trời nhỏ nhất trong số các tiểu hành tinh đã biết.
7. Nhà thiên văn học phát hiện hành tinh mới «trên đầu ngòi bút» (tính toán trước vị trí của nó trên bầu trời).
8. Một thời điểm trong ngày đêm.
9. Các hạt sơ cấp.
10. Bãi phóng tàu vũ trụ (sân bay vũ trụ).
11. Hệ thống các điểm được nối với nhau bằng các đường (có hướng hoặc vô hướng).
12. Một trong những nhà du hành vũ trụ đầu tiên đặt chân lên Mặt Trăng.
13. Thiên thể quay quanh một hành tinh dưới tác dụng lực hấp dẫn của nó.
14. Hành tinh mà những «sai lệch» trong chuyển động của nó là cơ sở để phát hiện ra một hành tinh mới.
15. Hành tinh lớn thứ tám tính từ Mặt Trời trong hệ Mặt Trời.
16. Một khái niệm toán học.
17. Trạng thái đa tinh thể của nước.
18. Đá có nguồn gốc vũ trụ.
19. Nhà khoa học được gọi là tổng công trình sư của các tàu vũ trụ.
20. Một trong những ngôi sao sáng nhất bán cầu Bắc.
21. Nhà thiên văn học tìm ra các định luật chuyển động của hành tinh.
22. Một dụng cụ quang học.
23. Một chòm sao.
24. Dòng các hạt sơ cấp sinh ra từ tia vũ trụ.
25. Bút danh tập thể của một nhóm nhà toán học Pháp nổi tiếng.
26. Một chòm sao.
27. Hỗn hợp khí phổ biến nhất.
28. Nhà bác học sáng lập thuyết tương đối tổng quát.
29. Hình dạng của Mặt Trăng «non».
30. Trạm vũ trụ tự động.

### Theo đường tròn

31. Mật hiệu liên lạc của nhà du hành Bykovsky trong chuyến bay.
32. Mật hiệu liên lạc của nữ phi hành gia đầu tiên trên thế giới.
33. Phần nguyên của một số.
34. Nhà thiên văn học quan sát thấy hành tinh mới dựa trên tính toán lý thuyết của một nhà khoa học khác.
35. Nhà bác học nêu ra các nguyên lý cơ bản của điều khiển học (cybernetics).
36. Nhà vật lý lý thuyết Đức kiệt xuất.
37. Nhà toán học Na Uy kiệt xuất.
38. Lượng tử ánh sáng.
39. Một hiện tượng khí quyển.
40. Ký hiệu dùng khi viết gradien của một hàm số.
41. Triết gia Hy Lạp cổ đại, tác giả những nghịch lý nổi tiếng.
42. Một phương trời.
43. Tính chất của một số hạt.
44. Phương thức di chuyển.
45. Nhà phát minh ra radio.

### Đáp án ô chữ đăng trong số 3

**Hàng ngang:** 1. Фаза. 4. Радар. 7. Кюри. 9. Наст. 10. Безу. 11. Фалес. 13. Труд. 15. Сила. 17. Связь. 18. Актив. 20. Пленка. 22. Камера. 23. Кредо. 25. Призма. 27. Работа. 31. Ток. 33. Цикл. 34. Утро. 35. Опал. 36. Этап. 38. Ряд. 41. Звезда. 43. Допуск. 45. Фурье. 47. Куммер. 49. Контур. 50. Режим. 51. Непер. 52. Рост. 55. Овал. 57. Совет. 58. Окно. 59. Весы. 60. Брус. 61. Фотон. 62. Тяга.

**Hàng dọc:** 1. Факт. 2. Анод. 3. Основа. 5. Доля. 6. Ледник. 7. Курс. 8. Игла. 11. Физика. 12. Сектор. 14. Реле. 16. Лира. 17. Скрип. 19. Вагон. 21. Тело. 24. Лоция. 25. Показ. 26. Метод. 28. Араго. 29. Артек. 30. Сопло. 31. Тор. 32. Код. 37. Репер. 39. Ядро. 40. Рупор. 42. Аффикс. 43. Дефект. 44. Фуко. 46. Дуга. 48. Резина. 49. Кеплер. 52. Румб. 53. Трос. 54. Свет. 55. Опыт. 56. Лупа.
