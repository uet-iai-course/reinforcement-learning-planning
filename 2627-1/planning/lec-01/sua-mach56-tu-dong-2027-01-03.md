# Gộp mạch 5 và mạch 6 Bài 01, chuyển bản đồ học phần sang Tổng kết (2027-01-03)

Yêu cầu của tác giả (2027-01-03): "hai mạch này nên gộp với nhau: Nêu giả thuyết phần thưởng · Các tình huống thực tế mà giả thuyết này hợp lý · Từ đó dẫn đến các ứng dụng của Học tăng cường; riêng phần "các bài giảng của học phần" chuyển qua phần 7 "Tổng kết""; "phần 7 Tổng kết --> mạch 6 (sau khi gộp 2 mạch 5,6)"; "các ứng dụng: phong phú chút, IntructGPT, robot, xe tự hành, huấn luyện LLM, ...". Làm tự động, không hỏi.

Tóm tắt sau khi sửa. Deck còn 71 trang (trước 73): mạch 1 có 5 trang, mạch 2 có 15, mạch 3 có 13, mạch 4 có 16, mạch 5 có 14, mạch 6 có 8. Mạch 5 mới có bốn cụm, khớp bốn cụm khóa của trang tiêu đề mạch:

1. Giả thuyết phần thưởng: "Giả thuyết phần thưởng" (`L01-6-01`, mở bằng tình huống, rồi phát biểu và công thức có chú giải, rồi ví dụ Tic-tac-toe).
2. Mục tiêu viết được bằng phần thưởng: "Khi giả thuyết hợp lý" (`L01-6-02`, ba mục tiêu thực tế của Sutton và Barto §3.2), "Ví dụ: đổi cách mã hóa kết quả ván cờ" (`L01-6-03`) và "…, bốn nước" (`L01-6-04`), ví dụ tính tay của mạch theo NT23.
3. Phần thưởng đặt sai và mục tiêu khó biểu diễn: "Khi phần thưởng đặt sai" (`L01-6-05`), "Khi giả thuyết gặp khó" (`L01-6-06`), hai trang "Khi …" theo NT-RL-27 (a).
4. Các ứng dụng: "Ứng dụng: trò chơi và quảng cáo" (`L01-5-02`), "Ứng dụng: robot, xe tự hành, mô hình ngôn ngữ" (`L01-5-04`, trang mới), "Ví dụ: InstructGPT bằng bốn thành phần" (`L01-5-01`), rồi "Câu hỏi: phần thưởng và mục tiêu" (`L01-6-10`), "Bài tập: học chơi trò chơi Atari từ ảnh màn hình" (`L01-5-03`), "Bài tập tổng hợp: thế cờ cuối ván" và lời giải (`L01-6-12`, `L01-6-13`).

Mạch 6 "Tổng kết" (`id="mach-6"`, số "6.") giữ các trang tổng kết cũ và nhận "Bảy phần của học phần" (`L01-6-09`) và "Bài tập: cải tiến người chơi X học bảng" (`L01-6-11`).

Quyết định chung của lượt này:

- **Thứ tự theo lời tác giả.** Giả thuyết trước, rồi khi nào hợp lý (trường hợp dương, ví dụ tính tay), rồi khi nào không (đặt sai, gặp khó), rồi các ứng dụng. Hai trang "Khi …" đứng trước các ứng dụng, vì ứng dụng là đầu ra của mạch: mỗi hệ thống là một mục tiêu đã viết được thành phần thưởng.
- **Không thêm trang tình huống riêng.** `L01-6-01` mở bằng dòng tình huống ("Mục tiêu thường nói bằng lời, còn tác tử chỉ nhận một số thực sau mỗi bước."), phát biểu giả thuyết hiện ở bước 1 (NT-RL-27 b). Thêm một trang tình huống sẽ đẩy deck lên 72 và tách câu đầu tiên của tác giả ("Nêu giả thuyết phần thưởng") khỏi đầu mạch.
- **Bảng ứng dụng một khung cố định** (NT-RL-28 j, lời của điều phối viên): `Tác tử | Môi trường | Hành động | Phần thưởng`, chú thích bằng dấu "*" dưới bảng. Tên hệ thống nằm trong cột tác tử, vì tác tử chính là chương trình đó (TD-Gammon, AlphaGo, DQN, InstructGPT, DeepSeek-R1). Riêng robot và xe tự hành, tác tử là bộ điều khiển; thân robot, xe và mặt đường thuộc môi trường, như ranh giới đã chốt ở mạch 2.
- **Chỉ nhận định có nguồn**, không số bịa: Hwangbo và cộng sự (2019), Kendall và cộng sự (2019), Ouyang và cộng sự (2022), DeepSeek-AI (2025), Silver và cộng sự (2016), Mnih và cộng sự (2015), Tesauro (1995), Theocharous và cộng sự (2015). Chi tiết của từng hệ thống nằm trong ghi chú diễn giả, có dòng "Nguồn:" ghi mục.
- **Tên thế cờ.** Mặt trang và hình không còn $p'$, $p''$ (NT-RL-26, tiền lệ mạch 4). Trang nào cần thế cờ thì vẽ bàn cờ; dòng "Nguồn:" vẫn ghi tên trong ghi chú bài giảng để giảng viên tra được.
- **Một "Câu hỏi:" mỗi mạch** (NT33). Hộp "Câu hỏi" về cắt mức đổi điểm của DQN ở mạch 5 cũ thành chú thích "*" trên bảng ứng dụng; ví dụ hai phiên 200 điểm và ba lần 10 điểm chuyển vào ghi chú diễn giả.
- **Tổng kết không thêm khái niệm** (NT15). Trang bandit bị bỏ khỏi deck; bản đồ bảy phần chỉ gọi tên các phần.

---

## Giai đoạn A: mạch 5, cụm giả thuyết và trường hợp hợp lý

### Giả thuyết phần thưởng và ứng dụng (L01-5-00, #/5/1), trang tiêu đề mạch

Mẫu theo: `L01-2-00` (cụm khóa chỉ gọi tên, mỗi cụm khóa ứng với một cụm trang).

Vấn đề:
- Tên và cụm khóa của mạch 5 cũ ("Ứng dụng của Học tăng cường") không còn đúng nội dung mạch gộp.
- Brief đề nghị thêm `p.strand-lead`; NT-RL-18 của học phần cấm dòng dẫn trên trang tiêu đề mạch (chỉ `h2` và `p.strand-keys strand-keys-list`).

Quyết định: sửa; theo NT-RL-18, không thêm dòng dẫn.

Bản sau:

```
5. Giả thuyết phần thưởng và ứng dụng
• giả thuyết phần thưởng                              → 6-01
• mục tiêu viết được bằng phần thưởng                 → 6-02 … 6-04
• phần thưởng đặt sai và mục tiêu khó biểu diễn       → 6-05, 6-06
• các ứng dụng của Học tăng cường                     → 5-02, 5-04, 5-01
```

Ghi chú diễn giả viết lại thành lời giảng: mục tiêu nói bằng lời, tác tử chỉ nhận số; mạch này hỏi khi nào hai thứ khớp, rồi xem các hệ thống thật.

### Giả thuyết phần thưởng (L01-6-01, #/6/2 → #/5/2)

Mẫu theo: mục "trang khái niệm" của `mau-trang-chieu-tac-gia.md` (tình huống trước, định nghĩa "X (English) là …", công thức có chú giải dưới).

Vấn đề:
- Trang mở thẳng bằng phát biểu (NT-RL-27 b).
- Ví dụ Tic-tac-toe hai câu, câu sau chép ý của ghi chú diễn giả; trang tràn chân trang khi hiện hết (đo ở lần chụp đầu).

Quyết định: sửa.

Bản sau:
- Bước 0: "Mục tiêu thường nói bằng lời, còn tác tử chỉ nhận một số thực sau mỗi bước."
- Bước 1: "**Giả thuyết phần thưởng** (reward hypothesis) phát biểu rằng mọi mục tiêu có thể hiểu là làm lớn nhất" + công thức $\max_\pi \mathbb E_\pi[R_1+\dots+R_T]=\max_\pi\mathbb E_\pi[G_0]$ với bốn nhãn (1) phần thưởng · (2) lợi tức · (3) kỳ vọng · (4) chọn chính sách.
- Bước 2: "**Ví dụ.** Ở Tic-tac-toe, khi phần thưởng bằng 1 lúc X thắng và bằng 0 lúc khác, $\mathbb E_\pi[G_0]$ là xác suất X thắng."

### Khi giả thuyết hợp lý (L01-6-02, #/6/3 → #/5/3)

Mẫu theo: "trang tính chất có bảng ví dụ" (bảng đọc thành câu, NT-RL-28 j).

Vấn đề: trang cũ chỉ có điều kiện $\succ$; tác giả muốn "các tình huống thực tế mà giả thuyết này hợp lý".

Quyết định: sửa, thêm bảng ba mục tiêu thực tế lấy từ Sutton và Barto §3.2 (robot học đi, thoát mê cung, robot nhặt lon); số $-1$ mỗi bước và $G_0=-T$ là của nguồn.

Bản sau: dòng điều kiện + công thức $\pi\succ\pi' \iff \mathbb E_\pi[G_0]>\mathbb E_{\pi'}[G_0]$ có chú giải; bảng `Mục tiêu | Phần thưởng | Lợi tức` ba hàng, hiện dần; câu khép "Ở cả ba mục tiêu, lợi tức lớn hơn nghĩa là mục tiêu đạt tốt hơn."

### Ví dụ: đổi cách mã hóa kết quả ván cờ (L01-6-03, #/6/4 → #/5/4)

Mẫu theo: "trang ví dụ tính tay" (một phép tính một dòng, công thức rồi số).

Vấn đề:
- Hình cây dùng tên $p'$ (NT-RL-26).
- $P_w$ và $P_l$ hiện cùng bước, trong khi hình mở nhánh thắng và nhánh thua ở hai bước (NT-RL-27 e).

Quyết định: sửa. Hình `cay-p-phay-x6-deck.svg` đổi nhãn thành "thế cờ" và "sau X 6" (tác tử hình, effort medium). Mã hóa $(1,0,r_l)$ nêu ngay đầu; $P_w$ hiện ở bước 2, $P_l$ ở bước 3, khớp hai lớp hình.

Bản sau: "Phần thưởng cuối ván $(1,0,r_l)$: thắng = 1, hòa = 0, thua = $r_l$." · "Giả thiết: sau nước đầu, X và O chọn đều các ô trống." · $\mathbb E_\pi[G_0\mid a]=1\cdot P_w+0\cdot P_d+r_lP_l$ có chú giải · $P_w=\tfrac13+\tfrac13\cdot\tfrac12=\tfrac12$ · $P_l=\tfrac13+\tfrac13\cdot\tfrac12=\tfrac12$.

Lưu ý: dòng "Giả thiết" giữ cụm "chọn đều các ô trống" vì đây là giả thiết của phép tính trên trang, không phải cụm lặp đã rút ở lượt "Rút cụm …".

### Ví dụ: đổi cách mã hóa kết quả ván cờ, bốn nước (L01-6-04, #/6/5 → #/5/5)

Mẫu theo: "bảng tính lặp một khung cố định".

Vấn đề: chiếm 74 % (vượt trần 70 %, AREA70); hai công thức hiển thị; nhãn "Kết luận:" trước câu khép; tiêu đề cột dùng tên $p'$.

Quyết định: sửa. Bỏ công thức hiển thị thứ hai (số của nó đã nằm trong bảng); đặt bàn cờ mới `ban-co-p-phay-deck.svg` (rộng 170) bên trái bảng; tiêu đề cột "$r_l=0$: $P_w$" và "$r_l=-1$: $P_w-P_l$"; câu khép không nhãn.

Bản sau: bảng bốn nước 4, 6, 8, 9 với $(P_w,P_d,P_l)$ và hai cột lợi tức kỳ vọng; $P_w(4)=\tfrac13\cdot\tfrac12+\tfrac13\cdot\tfrac12=\tfrac13$, $P_l(4)=0$; "Vì vậy mã hóa $r_l=0$ chọn ô 6, nước liều, còn mã hóa $r_l=-1$ chọn ô 4, nước chặn." · "Hai mã hóa đều hợp lý, vì chúng biểu diễn hai mục tiêu khác nhau: chỉ tính thắng, và thắng trừ thua." Chiếm 64 %.

## Giai đoạn B: mạch 5, cụm đặt sai và gặp khó

### Khi phần thưởng đặt sai (L01-6-05, #/6/6 → #/5/6)

Mẫu theo: "trang trường hợp hỏng" (NT-RL-27 a, tiêu đề "Khi …").

Vấn đề: khối đầu của hình ghi tên $p'$; dòng dẫn hai dòng, dòng cuối còn một chữ (KN-DONG).

Quyết định: sửa. Hình `dat-sai-deck-base.svg`: khối đầu ghi "mục tiêu", thêm bàn cờ nhỏ góc phải có nhãn "thế cờ". Dòng dẫn rút còn một dòng.

Bản sau: "Mục tiêu viết được bằng phần thưởng, nhưng phần thưởng đã chọn lại sai." · hình hai nhánh $(1,0,0)$ và $(1,0,-1)$ + CoastRunners · "Hiện tượng tổng phần thưởng tăng mà kết quả thật kém đi gọi là khai thác kẽ hở (reward hacking)."

### Khi giả thuyết gặp khó (L01-6-06, #/6/7 → #/5/7)

Mẫu theo: "trang trường hợp hỏng" + "bảng đọc thành câu".

Vấn đề: ô bảng dài hai dòng, trang 71–74 % (AREA70); hình mặt phẳng thắng–thua dùng tên $p'$.

Quyết định: sửa. Dòng dẫn mới; ô bảng rút còn một dòng (bảng `calc`); hàng 2 hiện ở bước 2, hàng 3 ở bước 3; hình `mat-phang-thua-thang-deck-base.svg` thêm bàn cờ nhỏ thay tên $p'$.

Bản sau: "Với trạng thái đã chọn, mọi phần thưởng từng bước đều xếp sai một cặp chính sách." · bảng `Mục tiêu | Vì sao gặp khó`: phụ thuộc lịch sử | phần thưởng chỉ thấy bước hiện tại; an toàn trước, nhanh sau | mọi tổng đều đổi rủi ro lấy thời gian; thua không quá ngưỡng | bản trộn hơn cả hai mà bị xếp giữa · $P_l=\tfrac12\cdot0+\tfrac12\cdot\tfrac12=\tfrac14$, $P_w=\tfrac12\cdot\tfrac13+\tfrac12\cdot\tfrac12=\tfrac5{12}$. Chiếm 69 %.

Còn lại: KN-DONGBO (hàng 2 "an toàn trước, nhanh sau" không có lớp hình riêng; hình chỉ minh họa hàng 1 và hàng 3). Chấp nhận: vẽ thêm một hình cho hàng 2 sẽ vượt trần diện tích.

## Giai đoạn C: mạch 5, cụm ứng dụng và kiểm tra

### Ứng dụng: trò chơi và quảng cáo (L01-5-02, #/5/3 → #/5/8)

Mẫu theo: "bảng tính lặp một khung cố định" (cùng khung với `L01-5-04`).

Vấn đề: mạch cũ có cột "Hệ thống" riêng và hình cắt thưởng DQN với hộp "Câu hỏi" thứ hai trong mạch (NT33); bảng năm cột làm mỗi hàng hai dòng, trang 79–83 % (AREA70).

Quyết định: sửa. Bảng bốn cột, tên hệ thống trong cột tác tử, ô một dòng; cắt thưởng thành chú thích "*"; bỏ hình `cat-thuong-dqn-deck*.svg`.

Bản sau: "Mỗi tác tử dưới đây là một chương trình tìm chính sách có lợi tức kỳ vọng lớn nhất." · TD-Gammon | ván backgammon, đối thủ | nước đi | thắng = 1, thua = 0 · AlphaGo | ván cờ vây, đối thủ | nước đặt quân | thắng = 1, thua = $-1$ · DQN | trò chơi Atari | lệnh tay cầm | mức đổi điểm* · hệ chọn quảng cáo | khách ghé trang | quảng cáo hiện | bấm = 1, bỏ qua = 0 · "*Khi học, mức đổi điểm dương được cắt về $+1$, mức đổi điểm âm được cắt về $-1$." Chiếm 64 %.

### Ứng dụng: robot, xe tự hành, mô hình ngôn ngữ (L01-5-04, #/5/9, trang mới)

Mẫu theo: như `L01-5-02`.

Vấn đề: tác giả muốn ứng dụng "phong phú" hơn: robot, xe tự hành, huấn luyện mô hình ngôn ngữ.

Quyết định: thêm.

Bản sau: bảng bốn cột · bộ điều khiển robot | thân robot, mặt đất | vị trí đích các khớp | bám vận tốc được lệnh* (Hwangbo và cộng sự 2019, ANYmal) · bộ điều khiển xe | xe, mặt đường | góc lái, tốc độ | quãng đường tự lái** (Kendall và cộng sự 2019) · InstructGPT | câu lệnh, bộ chấm | câu trả lời | điểm của bộ chấm (Ouyang và cộng sự 2022, §3.5) · DeepSeek-R1 | bài toán, bộ kiểm | lời giải | thưởng khi kết quả đúng (DeepSeek-AI 2025, §2.2) · "*Phần thưởng bị trừ thêm khi mô-men của khớp lớn." · "**Phiên dừng khi người lái giám sát trên xe can thiệp." Ghi chú diễn giả: huấn luyện trong mô phỏng rồi chạy robot thật; camera đơn và người lái giám sát; khoản phạt lệch khỏi mô hình ban đầu của InstructGPT; kiểm kết quả bằng quy tắc và thưởng định dạng của DeepSeek-R1. Chiếm 60 %.

### Ví dụ: InstructGPT bằng bốn thành phần (L01-5-01, #/5/2 → #/5/10)

Mẫu theo: "trang ví dụ có hình vòng tương tác".

Vấn đề: dòng "Phi ví dụ" (NT-RL-24 d); dòng dẫn lặp nhãn hình "mô hình ngôn ngữ" (KN-LAP).

Quyết định: sửa. Câu cuối nối về giả thuyết của mạch.

Bản sau: "Bộ chấm được giữ cố định trong lúc tác tử học, nên thuộc môi trường." · hình · "Mục tiêu “trả lời hữu ích” được viết thành một số thực: điểm của bộ chấm."

### Câu hỏi: phần thưởng và mục tiêu (L01-6-10, #/6/11 → #/5/11)

Mẫu theo: "câu hỏi nhiều phương án, phương án song song không kèm lý do" (NT-RL-28 l).

Vấn đề: thiếu tình huống "hợp lý", nên câu hỏi không kiểm cụm 2; ô dài, bảng tràn phải khi để một dòng.

Quyết định: sửa; thêm hàng (c) "hợp lý"; rút ô.

Bản sau: hộp "Với mỗi tình huống, giả thuyết hợp lý, phần thưởng đặt sai, hay giả thuyết gặp khó?" · (a) cờ vua: muốn thắng, thưởng khi chiếu tướng | đặt sai | chiếu nhiều vẫn có thể thua · (b) robot: về nhanh, xác suất va chạm dưới ngưỡng | gặp khó | ngưỡng là ràng buộc riêng · (c) giao hàng: muốn nhiều đơn nhất, thưởng 1 mỗi đơn | hợp lý | lợi tức là số đơn đã giao. Cột "Loại" và "Vì sao" hiện ở bước 1–3.

### Bài tập: học chơi trò chơi Atari từ ảnh màn hình (L01-5-03, #/5/4 → #/5/12)

Quyết định: giữ mặt trang; ghi chú diễn giả viết lại thành lời giảng (bỏ "tệp bài tập", số mạch).

### Bài tập tổng hợp: thế cờ cuối ván (L01-6-12, #/6/13 → #/5/13) và lời giải (L01-6-13, #/6/14 → #/5/14)

Mẫu theo: "bài tập tổng hợp có lời giải trên mặt".

Vấn đề: PARA2 ("Ván này X đi trước. Phần thưởng …" trong một đoạn); lời giải (a) không nêu $\mathcal A(s)$ dù câu hỏi hỏi; dòng (a) cũ nối ba ý bằng ";" (SEMI2).

Quyết định: sửa. Bài tổng hợp ở cuối mạch nội dung cuối cùng (NT-RL-14 bước 10, NT-RL-15 a), không chuyển sang Tổng kết dù brief gợi ý.

Bản sau (lời giải): "(a) Tác tử X đến lượt đi, với $\mathcal A(s)=\{2,6,8\}$. Môi trường gồm bàn cờ, luật và O." · "(b) Ô 5 đã có quân O, nên không là nước hợp lệ." · "(c) $R=1$ và ván kết thúc, nên giá trị của thế cờ sau đó bằng $0$." · "(d) Không đổi: X đi ô 6 thì thắng ngay."

## Giai đoạn D: mạch 6 Tổng kết

### Tổng kết (L01-7-00, #/7/1 → #/6/1)

Quyết định: sửa số thành "6.", `id="mach-6"`; thêm cụm khóa "bảy phần của học phần" (năm cụm, đúng trần).

### Tổng kết: các thành phần mô tả bài toán (L01-7-01) và bảng kết quả (L01-7-02)

Quyết định: giữ nguyên (chỉ đổi hash #/7/2, #/7/3 → #/6/2, #/6/3).

### Tổng kết: câu hỏi tự kiểm tra (L01-7-03, #/7/4 → #/6/4)

Vấn đề: câu 1 và câu 3 dùng tên $p'$ (NT-RL-26); lời giải là cụm từ, không thành câu.

Quyết định: sửa. Câu 1 có bàn cờ của mạch 4 (`ban-co-luat-b-deck-base.svg`) bên cạnh; lời giải viết thành câu.

Bản sau: "X theo $\pi_w$ (ưu tiên thắng), O đổi từ chọn đều sang thắng ngay khi được. Giá trị tăng hay giảm?" · "Robot nghe “nên sang phải”: đó là phần thưởng hay nhãn?" · "Muốn X thắng nhiều nhất mà đặt thua = $-1$: phần thưởng hợp lý hay đặt sai?" · "(1) Giảm: sau khi X đi ô 1, 4 hay 6, O đi ô 9 và thắng ngay." · "(2) Nhãn: câu đó chỉ ra hành động cần chọn." · "(3) Đặt sai: phạt thua có thể đổi nước được chọn sang nước thắng ít hơn."

### Bảy phần của học phần (L01-6-09, #/6/10 → #/6/5)

Mẫu theo: "trang so sánh có hình nhóm".

Vấn đề: trang thuộc mạch giả thuyết cũ; theo tác giả, phần "các bài giảng của học phần" về Tổng kết. Dòng dẫn hai dòng đẩy hình chạm chân trang.

Quyết định: chuyển sang mạch 6; tiêu đề ngắn lại; dòng dẫn một dòng; hình rộng 820; ghi chú diễn giả viết lại.

Bản sau: "Mỗi tình huống dưới đây đòi một cách giải riêng." + hình `he-qua-cac-phan-deck-cum-base.svg` / `-l1.svg` (bốn nhóm tình huống → việc cần làm → phần I–VII). Chiếm 58 %.

### Bài tập: cải tiến người chơi X học bảng (L01-6-11, #/6/12 → #/6/6)

Vấn đề: kiến thức bài cần (bản đồ học phần) nay ở mạch 6; PARA2; dòng cuối còn một chữ.

Quyết định: chuyển sang mạch 6 và sửa.

Bản sau: "X ghi xác suất thắng của mỗi thế cờ vào một bảng, rồi dùng bảng để chọn nước." · "O chơi theo một quy tắc cố định, không hoàn hảo." · "Phần thưởng cuối ván: thắng = 1, hòa = 0, thua = 0." · a. "Đề xuất cách cải tiến X, kèm tình huống và phần tương ứng của học phần." · b. "Có cách nào tốt hơn để giải bài toán này không?" · "Gợi ý: X đang thiếu thông tin gì, hay không lưu hết được gì?"

### Bài tập về nhà (L01-7-04, #/7/5 → #/6/7)

Quyết định: sửa bảng theo mạch mới; mỗi bài xếp vào mạch cung cấp kiến thức cuối cùng nó cần.

Bản sau:

| Mục | Tệp bài tập | Ghi chú bài giảng |
|---|---|---|
| 2. Tác tử, môi trường | | 01.1; 01.2: nhận dạng tín hiệu |
| 3. Phần thưởng, lợi tức | | 01.3: dãy có ghế; 01.4, 01.11 |
| 4. Chính sách, giá trị, mô hình | 01.14: tham lam; 01.15, 01.16 | 01.5–01.8 |
| 5. Giả thuyết, ứng dụng | | 01.9, 01.10, 01.12, 01.13 |
| 6. Tổng kết | 01.17: cải tiến X | |

Bài 01.10 (bài tổng hợp, thế cờ $p''$ của ghi chú) chuyển từ hàng 4 sang hàng 5, vì câu (d) cần cách đổi mã hóa phần thưởng của `L01-6-03`. Ghi chú diễn giả nói rõ điều này và bỏ "tệp bài tập".

### Tài liệu tham khảo (L01-7-05, #/7/6 → #/6/8)

Quyết định: thêm dòng "Hwangbo và cộng sự (2019); Kendall và cộng sự (2019); DeepSeek-AI (2025)." và tên đầy đủ trong ghi chú diễn giả.

### Mạch mở đầu

- `L01-1-03` (mục tiêu), ghi chú: "Mạch 6 phát biểu giả thuyết phần thưởng" → "Mạch 5 phát biểu giả thuyết phần thưởng và mô tả các ứng dụng".
- `L01-1-05` (Nội dung): hình `noi-dung-deck.svg` vẽ lại năm khối 2–6 (hàng trên ba khối, hàng dưới hai); alt và ghi chú diễn giả viết lại theo năm khối.
- `L01-1-07` (Vấn đề trung tâm), ghi chú: "năm mạch" → "bốn mạch"; mô tả mạch 5 và mạch 6 mới.

## Trang bị bỏ hay gộp

| Trang | Lý do |
|---|---|
| `L01-6-00` (tiêu đề mạch 6 cũ) | Hai mạch gộp làm một. |
| `L01-6-07` "Hệ quả của giả thuyết" | Cùng nội dung với lớp nền của hình `L01-6-09`; giữ cả hai là lặp. |
| `L01-6-08` bài toán bandit | Là định nghĩa mới trong Tổng kết (NT15) và không nằm trên đường giả thuyết → ứng dụng. Định nghĩa vẫn ở ghi chú bài giảng (Định nghĩa 01.19). |
| Hình cắt thưởng DQN trong `L01-5-02` | Thay bằng chú thích "*" và ví dụ trong ghi chú diễn giả (NT33: một "Câu hỏi:" mỗi mạch). |

## Bảng hash cũ → mới

| Mã trang | Cũ | Mới |
|---|---|---|
| L01-5-00 | #/5/1 | #/5/1 |
| L01-6-01 | #/6/2 | #/5/2 |
| L01-6-02 | #/6/3 | #/5/3 |
| L01-6-03 | #/6/4 | #/5/4 |
| L01-6-04 | #/6/5 | #/5/5 |
| L01-6-05 | #/6/6 | #/5/6 |
| L01-6-06 | #/6/7 | #/5/7 |
| L01-5-02 | #/5/3 | #/5/8 |
| L01-5-04 | (mới) | #/5/9 |
| L01-5-01 | #/5/2 | #/5/10 |
| L01-6-10 | #/6/11 | #/5/11 |
| L01-5-03 | #/5/4 | #/5/12 |
| L01-6-12 | #/6/13 | #/5/13 |
| L01-6-13 | #/6/14 | #/5/14 |
| L01-7-00 | #/7/1 | #/6/1 |
| L01-7-01 | #/7/2 | #/6/2 |
| L01-7-02 | #/7/3 | #/6/3 |
| L01-7-03 | #/7/4 | #/6/4 |
| L01-6-09 | #/6/10 | #/6/5 |
| L01-6-11 | #/6/12 | #/6/6 |
| L01-7-04 | #/7/5 | #/6/7 |
| L01-7-05 | #/7/6 | #/6/8 |
| L01-6-00, L01-6-07, L01-6-08 | #/6/1, #/6/8, #/6/9 | bỏ |

Mã `data-slide-id` cũ được giữ (mã trang `L01-6-*` nay nằm trong mạch 5 và mạch 6). Trang mới duy nhất là `L01-5-04`.

## Kiểm soát bằng lint và đo đạc

Chạy từ `2627-1/`, máy chủ 8765.

- `khainiem_lint.py --strands 5,6`: trước 27 cảnh báo trên mạch 5–6 cũ; sau 9. Còn lại:
  - `L01-6-06` KN-DONGBO: hàng 2 không có lớp hình (đã nêu ở trên).
  - `L01-5-01` KN-LAP "học từ so sánh": nhãn nằm trên hình, mặt trang không còn cụm này trong câu; báo động giả khi đọc alt.
  - `L01-6-12` KN-LAPTRUOC "xác định tác tử môi trường": câu hỏi (a) của bài tổng hợp cố ý lặp kỹ năng của bài Atari.
  - `L01-7-01` KN-LAP, KN-HONG, KN-DONG: trang Tổng kết không sửa trong lượt này; nhãn "mô hình sai:" là dòng tổng kết, không phải trang khái niệm.
  - `L01-7-03` KN-PHUONGAN: ba câu tự kiểm tra, không phải phương án.
  - `L01-6-13` KN-DONG: dòng (a) cạnh hình, xuống dòng ở "O.".
- `mach1_lint.py`: 0 cảnh báo.
- `deck_lint.py --course rl-plan`: 0 chặn bàn giao, 0 nghiêm trọng, 28 trung bình (trước: 3 nghiêm trọng mới phát sinh trong lượt này, đã sửa hết). Trên mạch 5–6 còn: CELL6 ở các bảng (NT-RL-28 j đòi ô đọc thành câu, nên vượt 6 chữ), LINE20 ở `L01-6-01` (21), `L01-6-02` (25), `L01-6-04` (22), `L01-7-03` (21), NOTES150 ở sáu trang ghi chú 153–208 âm tiết. `deck | STRUCT` ("Nội dung" 0 mục) có từ trước: mục lục là hình.
- `area_check.py --course rl-plan --all`: 71 trang, trung vị 51 %, lớn nhất 74 % (`L01-7-02`, trang bảng, trần 85 %), 0 tràn khung, 0 vượt trần. Mạch 5–6 trên mục tiêu 55 %: `L01-6-01` 59, `L01-6-02` 68, `L01-6-03` 59, `L01-6-04` 64, `L01-6-06` 69, `L01-5-02` 64, `L01-5-04` 60, `L01-6-09` 58, `L01-7-04` 61.
- `svg_arrows.py --slides` (23 trang của mạch 1, 5, 6): 44 mũi tên, 4 cảnh báo, đều trên hình không đổi đường vẽ: `hai-lich-su-huong-deck.svg` (hai đầu mũi tên cách ô 36 đơn vị), `mat-phang-thua-thang-deck-base.svg` (trục chạy dọc mép vùng "thua ≤ 1/4", có từ trước; bàn cờ mới ở x 508–616 không gần trục), `vong-tuong-tac-tong-ket-v3-deck-l2.svg` (mũi tên qua nhãn "có thể chọn sai", có từ trước). Tác tử hình báo thêm `dat-sai-deck-l1.svg` (khuỷu bắt đầu dưới mép khối 4 đơn vị), báo động giả.
- `formula_overflow.py`: chỉ `L01-3-08` (mạch 3, ngoài phạm vi).
- Playwright: mọi trang mạch 5–6 và `L01-1-03`, `L01-1-05`, `L01-1-07` ở 1600×900, lúc vào trang và khi hiện hết; 390×844 cho `L01-5-04`, `L01-6-04`, `L01-6-06`, `L01-6-01`, `L01-6-09`. Không lỗi console, lỗi trang hay `.katex-error`. Ảnh ở `/tmp/claude-1000/s/987046995359/scratchpad/m56/` (bộ `fin-*`, `fin2-*`, `fin3-*`). Đã xem từng ảnh.

## Tính lại các số của mạch

Phân số chính xác (`tinh_ma_hoa.py` trong thư mục nháp), thế cờ $p'$ của ghi chú (O O X / 4 X 6 / O 8 9, X đi, sau đó X và O chọn đều):

- Ô 4: $(P_w,P_d,P_l)=(\tfrac13,\tfrac23,0)$; ô 6: $(\tfrac12,0,\tfrac12)$; ô 8: $(0,\tfrac13,\tfrac23)$; ô 9: $(\tfrac16,\tfrac13,\tfrac12)$.
- $r_l=0$: lợi tức kỳ vọng $P_w$, lớn nhất ở ô 6 ($\tfrac12$). $r_l=-1$: $P_w-P_l$ = $\tfrac13, 0, -\tfrac23, -\tfrac13$, lớn nhất ở ô 4.
- Trộn đều ô 4 và ô 6: $P_l=\tfrac12\cdot0+\tfrac12\cdot\tfrac12=\tfrac14$, $P_w=\tfrac12\cdot\tfrac13+\tfrac12\cdot\tfrac12=\tfrac5{12}>\tfrac13$.
- Thế cờ cuối ván của bài tổng hợp (O 2 X / X O 6 / O 8 X): $\mathcal A(s)=\{2,6,8\}$; X đi ô 6 thắng theo cột 3–6–9, $R=1$.
- Câu tự kiểm tra 1 (1 O X / 4 X 6 / O O 9): X không có nước thắng ngay; O đe dọa ô 9; sau X đi ô 1, 4 hay 6, O "thắng ngay khi được" đi ô 9, nên giá trị dưới $\pi_w$ giảm.

Mọi số trên mặt trang khớp.

## Hình không còn dùng trong deck

Không xóa (theo brief):

- `img/lec-01/cat-thuong-dqn-deck.svg`, `cat-thuong-dqn-deck-l1.svg`
- `img/lec-01/he-qua-cac-phan-deck-g1.svg` … `-g4.svg`
- `img/lec-01/bandit-quang-cao-deck-base.svg`, `-l1.svg`, `-l2.svg`

Không tệp nào trong số này được ghi chú bài giảng dùng.

Hình mới: `img/lec-01/ban-co-p-phay-deck.svg`. Hình sửa: `noi-dung-deck.svg`, `cay-p-phay-x6-deck.svg` (và lớp l1, l2), `dat-sai-deck-base.svg`, `dat-sai-deck-l1.svg` (desc), `mat-phang-thua-thang-deck-base.svg`, `ban-co-p-hai-phay.svg`, `vong-tuong-tac-tong-ket-v3-deck-l2.svg` (nhãn "thế cờ"). Tệp `ban-co-p-phay.svg` của ghi chú không đổi.

## Việc cho điều phối viên: `materials/lec-01/exercises.md`

- Bảng mạch, dòng 10–11, thay bằng:
  - `| 5. Giả thuyết phần thưởng và ứng dụng | [Mở phần](lecture-01-gioi-thieu-hoc-tang-cuong.html#/5/1) | ghi chú: 01.9, 01.10, 01.12, 01.13 |` (tệp hiện không liệt kê 01.10 ở hàng nào; nếu giữ cách đó thì bỏ 01.10)
  - `| 6. Tổng kết | [Mở phần](lecture-01-gioi-thieu-hoc-tang-cuong.html#/6/1) | 01.17 |`
- Dòng 227: liên kết "Bài tập 01.17: cải tiến người chơi X học bảng" `#/6/12` → `#/6/6`.
- Dòng 53 (`#/4/16`) vẫn đúng.

## Đề xuất cho ghi chú bài giảng (GC-RL-24, chỉ thêm)

- Thêm ba ứng dụng vào §5 (Tình huống): robot bốn chân ANYmal (Hwangbo và cộng sự 2019: tác tử là bộ điều khiển, hành động là vị trí đích của khớp, thưởng theo vận tốc được lệnh trừ phạt mô-men), xe tự hành (Kendall và cộng sự 2019: góc lái và tốc độ, lợi tức là quãng đường trước khi người lái giám sát can thiệp), DeepSeek-R1 (DeepSeek-AI 2025: thưởng khi kết quả cuối đúng, kiểm bằng quy tắc, thêm thưởng định dạng). Thêm ba mục vào tài liệu tham khảo.
- Thêm vào §6.2 bảng ba mục tiêu thực tế của Sutton và Barto §3.2 (robot học đi, thoát mê cung với $-1$ mỗi bước, robot nhặt lon).
- Thêm tình huống "robot giao hàng, thưởng 1 mỗi đơn: hợp lý" vào khối tự kiểm tra của §6.
- Cấu trúc: deck gộp §5 và §6 thành một mạch "Giả thuyết phần thưởng và ứng dụng", thứ tự giả thuyết → khi hợp lý → khi đặt sai, gặp khó → ứng dụng; bản đồ bảy phần (§6.4) nằm trong Tổng kết. Đổi thứ tự mục của ghi chú là thay đổi cấu trúc, chờ tác giả.
- Bandit (Định nghĩa 01.19) không còn trong deck; ghi chú giữ nguyên.

## Những điểm không làm theo brief

- **Dòng dẫn trên trang tiêu đề mạch**: không thêm `p.strand-lead`, vì NT-RL-18 của học phần chỉ cho `h2` và cụm khóa.
- **Bài tổng hợp**: giữ ở cuối mạch 5 (mạch nội dung cuối), không chuyển sang Tổng kết, theo NT-RL-14 bước 10 và NT-RL-15 (a).
- **Trang tình huống riêng trước giả thuyết**: không thêm; `L01-6-01` mở bằng dòng tình huống, giữ thứ tự tác giả nêu và ngân sách trang.
- **Trần diện tích 85 % cho bảng ứng dụng**: không dựa vào; `area_check.py` chỉ tính trần 85 % cho trang có tiêu đề mục tiêu, nội dung, tổng kết, so sánh, tài liệu. Hai bảng ứng dụng được rút xuống 64 % và 60 %, dưới trần 70 %.

## Khoảng trống của công cụ

- `area_check.py` nhận trang bảng chỉ qua tiêu đề; bảng ứng dụng khung cố định (NT-RL-28 j) không được tính trần 85 %.
- `deck_lint.py` CELL6 mâu thuẫn với NT-RL-28 j (ô bảng đọc thành câu).
- `khainiem_lint.py` KN-LAP đọc cả văn bản thay thế của hình, nên báo lặp nhãn khi mặt trang không lặp.

## Đồng bộ ghi chú sau khi gộp mạch 5–6 (2027-01-03)

Căn cứ: GC-RL-24 (ngoại lệ tác giả đổi cấu trúc mạch: mục ghi chú đổi theo, không chờ hỏi), GC-RL-1, GC15, GC27, GC25, VP-RL-12. Người viết ghi chú (effort high), `no-ai-slop` Edit. Bản trước: `/tmp/claude-1000/s/987046995359/scratchpad/lecture-note.before-m56.md`.

### Cấu trúc mới

- `## 5. Giả thuyết phần thưởng và ứng dụng` (gộp §5 và §6 cũ, thứ tự theo deck): 5.1 Phát biểu (Nhận xét 01.17) · 5.2 Khi giả thuyết áp dụng được (bảng Sutton và Barto §3.2, Ví dụ 01.12, Bài tập 01.9) · 5.3 Khi phần thưởng đặt sai hoặc giả thuyết gặp khó (Ví dụ 01.13, CoastRunners, bảng Bowling) · 5.4 Các ứng dụng của Học tăng cường (Tình huống 01.1–01.8) · một khối câu hỏi tự kiểm tra.
- `## Tình huống áp dụng và ứng dụng` (Tình huống 01.9, bay lượn), giữ chỗ theo GC-RL-1.
- `## Các hệ quả của giả thuyết và các phần của học phần` (mới, không đánh số; §6.4 cũ dời nguyên): Nhận xét 01.18, Định nghĩa 01.19 và ví dụ quảng cáo, sơ đồ, bảng bảy phần, câu kết về hệ quả H1. Đứng ngay trước `## Tóm tắt chương`, khớp mạch 6 "Tổng kết" của deck; là phần cầu nối cuối chương của GC15.
- Định nghĩa 01.19 giữ lại (ở phần cầu nối, cạnh hệ quả H3): ghi chú và deck Bài 11 nhắc lại "Định nghĩa 01.19", `exercises.md` Bài 01 dùng nó.

### Số hiệu đổi

| Cũ | Mới |
|---|---|
| §5 (ứng dụng) | §5.4 |
| §6, §6.1, §6.2, §6.3 | §5, §5.1, §5.2, §5.3 |
| §6.4 | mục không số "Các hệ quả của giả thuyết và các phần của học phần" |
| Tình huống 01.5 (InstructGPT) | Tình huống 01.7 |
| Tình huống 01.6 (bay lượn) | Tình huống 01.9 |
| (mới) | Tình huống 01.5 robot ANYmal, 01.6 xe tự hành, 01.8 DeepSeek-R1 |

Định nghĩa, Nhận xét, Ví dụ, Bài tập: không số nào đổi.

### Thêm vào ghi chú (GC-RL-24)

| Chỗ | Nội dung | Vì trang |
|---|---|---|
| §5.1 | công thức $\max_\pi\mathbb E_\pi[R_1+\dots+R_T]=\max_\pi\mathbb E_\pi[G_0]$; điều kiện $\pi\succ\pi'\iff\mathbb E_\pi[G_0]>\mathbb E_{\pi'}[G_0]$; dòng $\succ$ trong bảng ký hiệu | `L01-6-01`, `L01-6-02` |
| §5.2 | cột "Lợi tức" của bảng bốn mục tiêu; câu "Ở cả bốn mục tiêu, lợi tức lớn hơn …" | `L01-6-02` |
| §5.3 | ràng buộc "thua không quá $\tfrac14$" ở $p'$: $P_l=\tfrac14$, $P_w=\tfrac5{12}>\tfrac13$, kỳ vọng dưới chính sách trộn là trung bình | `L01-6-06` |
| §5.4 | Tình huống 01.5 (Hwangbo và cộng sự 2019), 01.6 (Kendall và cộng sự 2019), 01.8 (DeepSeek-AI 2025, §2.2), khung tác tử / môi trường / hành động / phần thưởng | `L01-5-04` |
| tự kiểm tra §5 | câu 1(c) robot giao hàng: áp dụng được | `L01-6-10` |
| tài liệu tham khảo | Hwangbo 2019, Kendall 2019, DeepSeek-AI 2025 | `L01-7-05` |

Câu nối mới ở đường ghép: câu dẫn §5 (vế cuối), câu dẫn §5.4 (gộp câu dẫn §5 cũ với câu "Năm hệ thống của mục 5 …" dời từ §6.2), câu kết §5. Câu "Ở cả năm hệ thống, người thiết kế chọn con số …" bỏ vì tiêu chí nay đứng trước các ứng dụng. Trong §5.3, bỏ vế trỏ tới trước "như mô hình phần thưởng của Tình huống 01.5" (nay đứng sau). Tình huống bay lượn: "hệ quả H3" → "bài toán gán công của mục 3.1" (hệ quả nay đứng sau).

Câu hỏi tự kiểm tra: hai khối thành một (GC27, tối đa ba câu): câu 1 gộp hai câu phân loại của §6 cũ và thêm (c); câu 2 là câu InstructGPT; câu quảng cáo bỏ (khối Tình huống 01.4 tự nêu đáp); câu DQN → H4 → phần IV chuyển sang câu hỏi ôn cuối chương (câu 3), để mục tiêu 9 vẫn được kiểm.

### Độ dài

`prose` trừ mục "Đọc thêm" (awk bỏ từ `## Đọc thêm:` tới `##` kế, rồi `note_checks.py`): trước 15 996, sau 16 480 (+484, vượt trần 16 000 là 480). Phần thêm tối thiểu theo GC-RL-24 khoảng 550; gộp mục chỉ tiết kiệm khoảng 80 khi giữ mọi câu cũ. Đề xuất cắt cho điều phối viên hoặc tác giả ở báo cáo.

### Việc còn cho deck và tệp khác

- `L01-5-00` Nguồn "§5, §6" → "§5"; `L01-6-02` "§6.2" → "§5.2"; `L01-6-06` "§6.3" → "§5.3"; `L01-6-10` "§6, câu tự kiểm tra 1–2" → "§5, câu hỏi tự kiểm tra 1"; `L01-5-01` "Tình huống 01.5" → "Tình huống 01.7"; `L01-5-04` thêm "ghi chú bài giảng Bài 01, Tình huống 01.5–01.8"; `L01-7-00` "Tóm tắt chương, §6.4" → "Tóm tắt chương; Các hệ quả của giả thuyết và các phần của học phần"; `L01-6-09` "Nhận xét 01.18, §6.4" → "Nhận xét 01.18"; `L01-7-05` ghi chú diễn giả "Tình huống 01.6" → "Tình huống 01.9".
- `materials/lec-06/lecture-note.md` dòng 159: "Nhắc lại Tình huống 01.6" → "Tình huống 01.9".
- `materials/lec-01/exercises.md`: không số nào phải đổi (chỉ dùng Tình huống 01.1, 01.2, Nhận xét 01.18, Định nghĩa 01.19).

## Sửa theo rà chính xác (2027-01-03)

Vai: người sửa deck (Opus 5.5, effort high), `no-ai-slop` Edit. Căn cứ: phân loại của điều phối viên trên `kiem-chinh-xac-mach56-tu-dong-2027-01-03.md`. Bản trước khi sửa: `/tmp/claude-1000/s/987046995359/scratchpad/deck01.before-m56fix.html`. Không sửa `L01-6-01`.

| Mục | Thay đổi |
|---|---|
| 1. Bài tập về nhà (`L01-7-04`) | Hàng 4, cột ghi chú: "01.5–01.8; 01.10: thế cờ cuối ván". Hàng 5: "01.9; 01.12: Atari; 01.13". Khớp bảng của `exercises.md`. Ghi chú diễn giả bỏ lý do sai "câu cuối cần cách đổi mã hóa"; thay bằng: ba câu của bài trong ghi chú chỉ cần tác tử, chính sách, phần thưởng, giá trị nên xếp ở mục 4, câu đổi mã hóa chỉ có trên trang của lớp; Bài 01.13 là bài mô tả ứng dụng nên xếp ở mục 5. Bỏ "mạch 5" (NT-RL-28 q). |
| 2. Khi giả thuyết gặp khó (`L01-6-06`), ghi chú | "… năm phần mười hai, lớn hơn ô 4. Ô 6 vượt ngưỡng thua, nên theo mục tiêu này cách trộn đứng trên cả hai nước." |
| 3. Khi phần thưởng đặt sai (`L01-6-05`) | Nhãn hình `dat-sai-deck-base.svg` và `<desc>`, alt trong deck: "thắng nhiều, thua ít" → "thắng trừ thua" (cùng tên với `L01-6-04`). Ghi chú: "mục tiêu là thắng trừ thua, tức làm lớn $P_w-P_l$". |
| 4. DeepSeek (`L01-5-04`) | Cột tác tử: "DeepSeek-R1-Zero" (phần thưởng theo quy tắc của §2.2). Ghi chú diễn giả nói thêm DeepSeek-R1 thêm thưởng nhất quán ngôn ngữ, rồi mô hình phần thưởng ở giai đoạn cuối. Nguồn: DeepSeek-AI (2025), §2.2, §2.3. Ghi chú bài giảng vẫn đặt tên Tình huống 01.8 là "DeepSeek-R1" (ghi rõ "ở bước học suy luận"): để điều phối viên chọn có đổi tên tình huống không. |
| 5. Thứ tự mạch 5 | Chuyển "Khi phần thưởng đặt sai" và "Khi giả thuyết gặp khó" ra sau "Ví dụ: InstructGPT bằng bốn thành phần", trước "Câu hỏi: phần thưởng và mục tiêu". Dòng dẫn `L01-6-05`: "Người thiết kế có thể đặt sai phần thưởng, dù có phần thưởng đúng cho mục tiêu." (mở từ điều các ứng dụng vừa cho thấy, một dòng ở 1600). Ghi chú `L01-6-05` mở: "Ở các ứng dụng vừa xét, người thiết kế chọn phần thưởng, và con số đã chọn có thể sai." Trang tiêu đề mạch: khóa theo thứ tự mới (giả thuyết · mục tiêu viết được · ứng dụng · đặt sai và khó biểu diễn) và ghi chú diễn giả theo thứ tự mới. |
| 6a. Robot đi (`L01-6-02`) | Cột lợi tức: "tỉ lệ với quãng tiến cả phiên" (bản "quãng tiến về phía trước" xuống hai dòng và đẩy câu cuối chạm chân trang; cột phần thưởng đã có "quãng tiến mỗi bước"). Ghi chú: "lợi tức tỉ lệ với quãng tiến về phía trước của cả phiên". |
| 6b. ANYmal (`L01-5-04`) | Cột môi trường: "bộ mô phỏng robot" (bản "thân robot, mặt đất (mô phỏng)" làm bảng tràn ngang). Ghi chú: học trong bộ mô phỏng có mạng học từ động cơ thật. |
| 6c. InstructGPT (`L01-5-01`) | Câu khép: "được thay bằng một số thực". Ghi chú: "Phần thưởng còn trừ một khoản phạt …" (thay "Mục tiêu còn trừ"), thêm "Điểm ấy chỉ thay cho mục tiêu thật và vẫn có thể bị khai thác." Bảng không thêm chú thích KL. |
| 6d. Tài liệu tham khảo (`L01-7-05`) | Thêm "Theocharous và cộng sự (2015)" vào dòng thứ hai của mặt trang. |
| 6e. "gán công" (`L01-6-09`) | Mặt deck chưa từng giải nghĩa "gán công" (chỉ có trong ghi chú diễn giả `L01-3-04`). Nhãn hình `he-qua-cac-phan-deck-cum-base.svg` đổi thành "tìm nước góp phần" (cùng lời với nhãn "nước 4 góp phần" của `L01-3-04`); hộp rộng 150 → 250, mũi tên kéo tới mép hộp mới; `<desc>` và alt cập nhật. Ghi chú diễn giả: "phải tìm nước đã góp phần vào phần thưởng trễ (gán công)". |
| 6f. "hệ quả H1" | `L01-7-01`: "Bỏ giới hạn ấy, để phiên có thể vô hạn, là câu hỏi của phần I." `L01-7-02`: "bỏ $L$ thì cận mất, và phiên có thể vô hạn là câu hỏi của phần I." |
| 6g. Atari (`L01-5-03`), ghi chú | "cắt về $+1$, $-1$ hoặc giữ $0$". |
| 6h. Bowling §7.2 | Bỏ số mục ở dòng nguồn của `L01-6-06` và `L01-6-10` (không kiểm được). Ghi chú bài giảng vẫn dùng "§7.2" ở §5.4 và lời giải câu tự kiểm tra. |
| 6i. SVG `p-hai-phay-loi-giai-deck-*.svg` | `<title>`: "Thế cờ cuối ván: lời giải từng bước (…)"; `<desc>` lớp nền: "Bàn cờ: …". |
| 7. Dòng "Nguồn:" | `L01-5-00` §5; `L01-6-02` §5.2; `L01-6-05` §5.4, Ví dụ 01.12, 01.13; `L01-6-06` §5.4; `L01-6-10` §5, câu hỏi tự kiểm tra 1; `L01-5-01` §5.3, Tình huống 01.7; `L01-5-02` §5.3, Tình huống 01.1–01.4; `L01-5-04` thêm §5.3, Tình huống 01.5–01.8; `L01-7-00` Tóm tắt chương và mục "Các hệ quả của giả thuyết và các phần của học phần"; `L01-6-09` Nhận xét 01.18; ghi chú `L01-7-05` Tình huống 01.9. Grep sau khi sửa: không còn "§6", "§7.2" hay Tình huống 01.5/01.6 trỏ số cũ. |

### Bảng hash sau khi sửa (mạch 5)

| id | trước | sau |
|---|---|---|
| L01-5-00 | #/5/1 | #/5/1 |
| L01-6-01 | #/5/2 | #/5/2 |
| L01-6-02 | #/5/3 | #/5/3 |
| L01-6-03 | #/5/4 | #/5/4 |
| L01-6-04 | #/5/5 | #/5/5 |
| L01-5-02 | #/5/8 | #/5/6 |
| L01-5-04 | #/5/9 | #/5/7 |
| L01-5-01 | #/5/10 | #/5/8 |
| L01-6-05 | #/5/6 | #/5/9 |
| L01-6-06 | #/5/7 | #/5/10 |
| L01-6-10 … L01-6-13 | #/5/11 … #/5/14 | không đổi |

Mạch 6 không đổi. Các liên kết hiện có của `exercises.md` (`#/2/1` … `#/6/1`, `#/4/16`, `#/6/6`) không bị ảnh hưởng.

### Kiểm

- `khainiem_lint --strands 5,6 --url`: 6 cảnh báo, đều có từ trước (`L01-6-06` KN-DONGBO/KN-BANGHINH, `L01-6-12` KN-LAPTRUOC, `L01-7-01` KN-LAP và KN-DONG, `L01-7-03` KN-PHUONGAN). KN-DONG mới của `L01-6-05` đã hết sau khi đổi dòng dẫn.
- `deck_lint`: mạch 5–6 chỉ còn LINE20 có từ trước và NOTES150; ghi chú dài thêm so với trước ở `L01-5-04` (189 → 220), `L01-6-06` (208 → 224), `L01-6-05` (157 → 165), `L01-6-09` (195 → 197), `L01-5-01` (≤ 150 → 155), đều dưới 250.
- `area_check --all`: 71 trang, trung vị 51%, lớn nhất 74%, 0 tràn khung, 0 vượt trần.
- `svg_arrows`: không cảnh báo trên hai hình đã sửa (`he-qua-cac-phan-deck-cum-base.svg`, `dat-sai-deck-base.svg`); các cảnh báo còn lại của mạch 5–6 có từ trước.
- Playwright 1600×900, lúc vào trang và hiện hết, 11 trang đã sửa: 0 lỗi console, 0 yêu cầu hỏng, 0 `.katex-error`; không tràn ngang; đã xem ảnh.

## Trang 5-10: Khi giả thuyết gặp khó, viết cho người (2027-01-03)

Tác giả (xem ở 1600×900): "slide này khó hiểu, viết kiểu cho máy đọc"; sau đó: "Khi giả thuyết gặp khó --> Khi giả thuyết không hợp lý". Người sửa: vai biên tập deck (Opus 5.5, effort high); hình: một tác tử con (general-purpose, opus, effort medium). Bản lưu trước khi sửa: `/tmp/claude-1000/s/987046995359/scratchpad/deck01.before-606.html`.

Quyết định: tách thành hai trang (NT-RL-28 o, một ý mỗi trang; deck 71 → 72 trang, đúng trần).

- `L01-6-06` "Khi giả thuyết không hợp lý" (#/5/10): một trường hợp tính lại được. Vào trang: dòng dẫn "Có mục tiêu mà không phần thưởng nào biểu diễn được."; mục tiêu thành câu ("X muốn xác suất thua không quá $\tfrac14$ và, trong giới hạn đó, thắng nhiều nhất"); giả thiết "Sau nước đầu, X và O chọn đều các ô trống" (giữ trên mặt trang cho NT-RL-26 dù `KN-LAPTRUOC` báo trùng `L01-6-03`, cách bảy trang); hình có sẵn trục và ngưỡng. Bấm 1: hai hàng bảng "đi ô 4 | $\tfrac13$ | 0", "đi ô 6 | $\tfrac12$ | $\tfrac12$" cùng hai điểm trên hình. Bấm 2: hàng "trộn đều" với phép tính $\tfrac12\cdot\tfrac13+\tfrac12\cdot\tfrac12=\tfrac5{12}$, $\tfrac12\cdot0+\tfrac12\cdot\tfrac12=\tfrac14$, câu "Cách trộn đều $\pi_{\text{trộn}}$ tung đồng xu để chọn ô 4 hay ô 6.", đoạn nối và trung điểm trên hình. Bấm 3: "Cách trộn không vượt ngưỡng và thắng nhiều hơn ô 4, nên mục tiêu xếp nó trên cả hai nước." Tên $P_w$, $P_l$ đặt ở tiêu đề cột bảng ("Xác suất thắng $P_w$"), trước khi ký hiệu dùng trong ô. Bảng thay hai gạch đầu dòng và hai công thức trần của bản trước (ô bảng đọc thành câu, NT-RL-28 j).
- `L01-6-06b` "Khi giả thuyết không hợp lý, lợi tức kỳ vọng" (#/5/11, trang mới): vào trang: "Với mọi phần thưởng, lợi tức kỳ vọng của cách trộn đều là trung bình của hai nước:", công thức $\mathbb E_{\pi_{\text{trộn}}}[G_0]=\tfrac12\,\mathbb E_{\pi}[G_0\mid 4]+\tfrac12\,\mathbb E_{\pi}[G_0\mid 6]$ (cùng ký hiệu $\mathbb E_{\pi}[G_0\mid a]$ của `L01-6-03`), dòng chú giải, "Trực quan. Đồng xu chia đôi số ván: một nửa bắt đầu bằng ô 4, một nửa bằng ô 6." Bấm 1, 2: bảng kiểm trên hai mã hóa đã gặp, $(1,0,0)$: $\tfrac13$, $\tfrac12$, $\tfrac5{12}$; $(1,0,-1)$: $\tfrac13$, $0$, $\tfrac16$. Bấm 3: "Vì vậy không phần thưởng nào xếp cách trộn trên cả hai nước như mục tiêu."
- Bỏ khỏi mặt trang: bảng ba mục tiêu (phụ thuộc lịch sử; an toàn trước, nhanh sau; ngưỡng thua) và hình `hai-lich-su-huong-deck.svg` (+`-l1`; tệp giữ nguyên, không trang nào còn dùng). Hai mục tiêu phụ vào ghi chú diễn giả của `L01-6-06b`, mỗi mục một câu.
- Ghi chú diễn giả: `L01-6-06` lời giảng cho hai nước và cách trộn, nguồn §5.4 và Bowling và cộng sự (2023); `L01-6-06b` lý do trung bình, đọc bảng kiểm, cách xử lý (ràng buộc riêng), hai mục tiêu phụ; nguồn §5.4, Bowling và cộng sự (2023), Vamplew và cộng sự (2022), Altman (1999), Abel và cộng sự (2021), Định lý 4.1. Dùng "không hợp lý" thay "gặp khó" trên mặt trang và ghi chú của hai trang.
- Hình: `mat-phang-thua-thang-deck-*.svg` tách lại bốn lớp cùng viewBox, giữ nguyên tọa độ: `base` (trục, vạch, bàn cờ), `l1` (ngưỡng, hiện ngay khi vào trang cùng câu mục tiêu), `l2` (hai điểm ô 4, ô 6, bấm 1), `l3` (mới: đoạn nối, trung điểm, vạch 5/12, thẻ "trộn đều ô 4, 6", bấm 2). Bỏ điểm ô 4 bị vẽ hai lần ở lớp ngưỡng cũ và cụm "pi u" trong `<desc>`.

Số kiểm bằng phân số chính xác (liệt kê cây ván từ thế cờ X ở ô 3, 5; O ở ô 1, 2, 7; X đi): $(P_w,P_d,P_l)$ = ô 4 $(\tfrac13,\tfrac23,0)$, ô 6 $(\tfrac12,0,\tfrac12)$, ô 8 $(0,\tfrac13,\tfrac23)$, ô 9 $(\tfrac16,\tfrac13,\tfrac12)$; trộn đều ô 4, 6: $P_w=\tfrac5{12}$, $P_l=\tfrac14$. Lợi tức kỳ vọng $P_w+r_lP_l$: $r_l=0$: $\tfrac13,\tfrac12$, trộn $\tfrac5{12}$; $r_l=-1$: $\tfrac13,0$, trộn $\tfrac16$; $r_l=-\tfrac13$: cả ba bằng $\tfrac13$ (trường hợp ngang nhau, nên câu kết nói "không đứng trên cả hai", không nói "luôn nằm dưới"). Với mọi phần thưởng, kỳ vọng dưới cách trộn bằng trung bình hai kỳ vọng vì đồng xu chỉ chọn nước đầu. Theo mục tiêu, trộn ô 4 với ô 6 theo tỉ lệ $p$ cho $P_l=p/2$, $P_w=\tfrac13+p/6$, nên $p=\tfrac12$ là tốt nhất.

Kiểm: `deck_lint` (hai trang): LINE20 21 > 20 ở câu mục tiêu, NOTES150 172 ở `L01-6-06b` (dưới 250, có phép tính); không SEMI2, NOVERB. `khainiem_lint --strands 5 --url`: `L01-6-06` KN-LAP ×2 (tiêu đề cột "Xác suất thắng $P_w$" trùng nhãn trục, giữ vì cột đặt tên ký hiệu), KN-LAPTRUOC (giả thiết chọn đều, giữ cho NT-RL-26); `L01-6-06b` KN-LAPTRUOC (cụm "phần thưởng … lợi tức kỳ vọng", không phải câu lặp). `area_check --all`: `L01-6-06` 66% (hình 400 px; 380 px cho 65%, 420 px cho 68%: giữ 400 cho nhãn hình đọc được), `L01-6-06b` 63% (cả hai trên mục tiêu 55%, dưới trần 70%), cả deck 72 trang, trung vị 51%, 0 tràn khung. `formula_overflow`: chỉ `L01-3-08` có từ trước. `svg_arrows`: 2 mũi tên, 0 cảnh báo. Playwright 1600×900 lúc vào trang, từng lần bấm, hiện hết; 390×844 một lần: 0 lỗi console, 0 yêu cầu hỏng, 0 `.katex-error`, không tràn ngang; đã xem ảnh.

Bảng hash sau khi thêm trang: `L01-6-06b` #/5/11; `L01-6-10` … `L01-6-13` dời #/5/11 … #/5/14 → #/5/12 … #/5/15 (điều phối viên sửa liên kết). Mạch khác không đổi.

Điểm ghi chú bài giảng còn thiếu (GC-RL-24, không sửa ghi chú): (1) công thức $\mathbb E_{\pi_{\text{trộn}}}[G_0]=\tfrac12\,\mathbb E_{\pi}[G_0\mid 4]+\tfrac12\,\mathbb E_{\pi}[G_0\mid 6]$ (ghi chú chỉ nói bằng lời); (2) bảng kiểm trên hai mã hóa $(1,0,0)$, $(1,0,-1)$ cho cách trộn; (3) tên "không hợp lý" thay "gặp khó" ở §5.4.

## Tổng hợp nguyên tắc sau khi duyệt Bài 01 (2027-01-03)

Tác giả duyệt Bài 01 và yêu cầu "tổng hợp các thay đổi để bổ sung các nguyên tắc, cập nhật các tool lint". Vai biên tập nguyên tắc và công cụ (Opus 5.5, effort high) rút từ các hàng 2027-01-03 của `review-log.md`, từ mục "Vai viết ghi chú xong (gộp §5–§6 …" trở đi, và từ hai phiếu `sua-mach4-…`, `sua-mach56-…`. Các mục nêu ý đồ; cụm trong ngoặc là ví dụ của Bài 01. Không tạo số nguyên tắc mới: các điểm vào NT-RL-9, NT-RL-18, NT-RL-27, NT-RL-28 của `NGUYEN-TAC-HOC-PHAN.md`. Bản lưu trước lượt sửa: `/tmp/claude-1000/s/987046995359/scratchpad/NGUYEN-TAC-HOC-PHAN.before-duyet01.md`, `/tmp/claude-1000/s/987046995359/scratchpad/khainiem_lint.py.before-duyet01`.

| Mục | Ý đồ | Căn cứ |
|---|---|---|
| NT-RL-27 (a) | Tiêu đề trong mạch không mở bằng tên mạch ("Tổng kết: …"); tiêu đề "Khi …" nói thẳng kết luận, cặp từ thống nhất ("hợp lý" / "không hợp lý"); trang "Khi …" đứng sau cụm trang của khái niệm, ở cụm giả thiết và ứng dụng thì sau các trang ứng dụng | bỏ "Tổng kết:" ở ba tiêu đề; "Khi giả thuyết gặp khó --> Khi giả thuyết không hợp lý" |
| NT-RL-27 (e) | Quan sát và phần thưởng môi trường trả về dùng chung một màu trên mọi hình (mũi tên, đầu mũi tên, nhãn); hành động màu khác | "mũi tên và nhãn O_t+1 đổi màu giống R_t+1" |
| NT-RL-27 (i) | Cụm giả thiết và ứng dụng: phát biểu → khi hợp lý (ví dụ tính tay) → ứng dụng → "Khi …" → câu hỏi → bài tập | lệnh gộp mạch 5–6; bản đã duyệt |
| NT-RL-28 (a) | Giả thuyết trong hộp có nhãn tên (tên tiếng Anh trong ngoặc), câu phát biểu, công thức có `\underbrace` và chú giải cùng hộp, cùng bước; ví dụ dưới hộp, hiện sau | "Đặt trong box (label Giả thuyết phần thưởng (reward hypothesis))" |
| NT-RL-28 (h) | Đại lượng phụ thuộc đối số ghi đối số khi hai giá trị có thể lẫn ($P_w(6)$, $P_w(4)$, $P_w(a)$); bảng có đối số theo hàng thì tiêu đề cột được dùng tên trần | "ghi rõ P_w(6), P_l(6)" |
| NT-RL-28 (j) | Bảng có ô chữ dài cho xuống dòng; lớp `calc` chỉ cho bảng số | bảng "Câu hỏi: phần thưởng và mục tiêu" tràn khi có `calc` |
| NT-RL-28 (o) | Trang trường hợp hỏng viết cho người đọc: một trường hợp tính lại được, mục tiêu thành câu, đại lượng đặt tên trước khi dùng, lý do chung ở trang sau, trường hợp khác vào ghi chú diễn giả | "slide này khó hiểu, viết kiểu cho máy đọc" |
| NT-RL-18 | Khóa là cụm danh từ, không là mệnh đề; khóa của mạch "Tổng kết" gọi tên các phần của tổng kết, ngắn như tên mục | "chỉ cần: Bài toán ra quyết định tuần tự · Kết quả chính · Tổng quan học phần" |
| NT-RL-9 | Bảng "Các kết quả chính": cột "Giả thiết"; mỗi khái niệm và kết quả cốt lõi một hàng; tên gọi bằng danh từ; ô công thức ghi công thức; không trang "Bài tập: …" trong "Tổng kết"; tên ngắn ở bảng bài tập về nhà chỉ cho bài đã làm trên lớp; Bài 01: tổng quan học phần thuộc "Tổng kết" | năm sửa ở bảng kết quả; bỏ trang "Bài tập: cải tiến người chơi X học bảng" |
| §6 | Ba dòng mới (bảng tổng kết của NT15/`AGENTS.md`:128/`CLAUDE.md`; khóa của "Tổng kết" theo NT-RL-18; vị trí trang "Khi …" của NT-RL-27 a); ba dòng §6 cũ nằm lạc sau §7 được đưa về bảng §6 | |

Công cụ mới trong `lectures/tools/courses/rl-plan/khainiem_lint.py` (cảnh báo, không chặn commit): `KN-TIENTO`, `KN-KHOA`, `KN-DOISO`, `KN-MAU`, `KN-BANGKQ`, `KN-BAITAPTK`, `KN-THUTUUD`, `KN-CALC`.

| Mã | Bài 01 (đã duyệt) | Bản gài lỗi của Bài 01 | Bài 05 |
|---|---|---|---|
| `KN-TIENTO` | 0 | bắt "Tổng kết: bảng kết quả" | 5 |
| `KN-KHOA` | 0 | bắt hai khóa dạng câu của mạch 6 | 16 |
| `KN-DOISO` | 0 | bắt $P_w=\dots$ ở `L01-6-03` (bản trước khi tác giả sửa) | 1 |
| `KN-MAU` | 1 (`L01-5-01`, hình InstructGPT: $O_0$ màu tác tử, $R_1$ màu gạch) | bắt lớp hình tổng kết cũ ở `L01-7-01` | 0 |
| `KN-BANGKQ` | 0 | bắt cột "Giả thiết không được bỏ" và ô "kỳ vọng lợi tức theo mô hình" | 0 |
| `KN-BAITAPTK` | 0 | bắt trang `L01-6-11` đã bỏ | 0 |
| `KN-THUTUUD` | 0 | bắt "Khi phần thưởng đặt sai" dời lên trước ứng dụng | 0 |
| `KN-CALC` | 0 | bắt bảng `L01-6-10` có lại lớp `calc` | 2 |

Điểm không thành nguyên tắc: trang bài tập phải có lời giải trên mặt trang (trái NT-RL-14 bước 10 và bốn trang "Bài tập: …" đã duyệt của Bài 01, đều không có lời giải); bảng khung cố định cho các ứng dụng (ý của brief điều phối, tác giả chỉ nói "phong phú chút"); dấu mũ cho mô hình (đã có ở NT-RL-28 h).

## Sửa theo hai vai đọc (2027-01-03)

Vai biên tập trang chiếu (Agent general-purpose, model opus, effort high; ghi theo lời giao việc của điều phối viên). Lệnh của tác giả: "sửa các mục mà hai vai sinh viên và người đọc nêu — sửa vừa phải thôi, không làm thay đổi quá nhiều deck hiện tại". Không thêm, bớt hay đổi thứ tự trang, không dàn lại bố cục, không vẽ hình mới. Nhãn hình chỉ được sửa chữ. Bản lưu trước khi sửa: `/tmp/claude-1000/s/987046995359/scratchpad/deck01.before-docfix.html`. Báo cáo SV là `nhan-xet-sinh-vien-bai01-2027-01-03.md`, báo cáo ND là `nhan-xet-nguoi-doc-bai01-2027-01-03.md`.

| báo cáo | mục | trang (tiêu đề + #/h/v) | đã sửa / bỏ qua | cũ → mới (hoặc lý do bỏ qua) |
|---|---|---|---|---|
| SV | tb 1 | Quy tắc chọn nước #/4/2 | đã sửa | ô $\pi_w$ "ưu tiên nước thắng ngay" → "thắng ngay, nếu không thì chọn đều"; ô $\pi_d$ → "thắng ngay, nếu không thì chặn*"; thêm dòng chú "*Không thắng, không chặn được thì $\pi_d$ đánh ô trống nhỏ nhất." Trang được đặt lớp `compact` để chú thích không chạm chân trang |
| SV | tb 2 | Chính sách tất định #/4/5 | đã sửa (ở #/4/2) | quy tắc $\pi_d$ giờ đã đủ cho mọi thế cờ nhờ dòng chú ở #/4/2; hình của #/4/5 giữ nguyên |
| SV | tb 3 | Hàm giá trị phụ thuộc luật của môi trường #/4/9 | đã sửa | thêm dòng "Ô 4, luật A: O đi ô 1, 6, 9 cho lợi tức 1, 0, 0."; tiêu đề cột "kỳ vọng sau khi X đi" → "lợi tức kỳ vọng sau nước đầu", "$v_{\pi_w}(s')$" → "giá trị" |
| SV | tb 4 | Khi giả thuyết không hợp lý, lợi tức kỳ vọng #/5/11 | đã sửa | câu kết tách làm hai: "Trung bình của hai số không vượt quá số lớn hơn." + "Vì vậy không phần thưởng nào xếp cách trộn trên cả hai nước như mục tiêu." |
| SV | tb 5 | Các thành phần mô tả bài toán #/6/2 | đã sửa | hình lớp 3: bỏ "nếu giữ trạng thái:", "→ đổi thưởng là đủ / chưa đủ" → "→ đổi phần thưởng là đủ", "→ phần thưởng chưa đủ"; lớp 4: "phiên có thể vô hạn / → định lại lợi tức" → "phiên kéo dài vô hạn: / lợi tức có thể không hữu hạn" |
| SV | nhẹ 1 | Thế cờ tốt đến đâu cho X #/4/6 và Ví dụ: giá trị của thế cờ dưới ba chính sách #/4/8 | bỏ qua | cột tính sẵn ở #/4/6 do tác giả yêu cầu; bỏ sẽ đổi bố cục |
| SV | nhẹ 2 | Chính sách, giá trị và mô hình #/4/11 | đã sửa | nhãn "học bằng đếm nước O" → "đếm tần suất O chọn" (kèm alt) |
| SV | nhẹ 3 | Câu hỏi: bảng tỉ lệ thắng #/4/15 | đã sửa | thêm vào hộp câu hỏi: "Phần thưởng bằng 1 khi X thắng, bằng 0 khi không." |
| SV | nhẹ 4 | Phiên không giới hạn độ dài #/3/11 | đã sửa | "bị kẹt ở mép trái" → "cứ ra lệnh sang trái ở mép trái"; "Mỗi lần di chuyển" → "Mỗi lệnh di chuyển"; nhãn hình "kẹt ở mép" → "đứng ở mép" |
| SV | nhẹ 5 | Phần thưởng và nhãn #/2/10 | bỏ qua | nhãn "nhãn: nước đúng là ô 9" là bản "sau" tác giả đã duyệt (`mau-trang-chieu-tac-gia.md`) |
| SV | nhẹ 6 | Ví dụ: đổi cách mã hóa kết quả ván cờ, bốn nước #/5/5 | đã sửa | thêm dòng chú giải "$P_w,P_d,P_l$: xác suất thắng, hòa, thua sau nước của X · kỳ vọng bằng $P_w+r_lP_l$" |
| SV | nhẹ 7 | Bài tập: học chơi trò chơi Atari từ ảnh màn hình #/5/13 | đã sửa | (b) → "Vì sao DQN trên trình giả lập vẫn là phi mô hình? Vì sao phải thử các lệnh khác?" |
| SV | nhẹ 8 | Các kết quả chính #/6/3 | sửa một phần | hàng cận trên: "phiên, thưởng bị chặn" → "phiên tối đa $L$ hành động, $\lvert R_t\rvert\le R_{\max}$"; hàng "lập kế hoạch" giữ vì tác giả chọn |
| SV | nhẹ 9 | Bảy phần của học phần #/6/5 | sửa một phần | "định lại lợi tức" → "định nghĩa lại lợi tức"; chú giải "trắng: cả hai" → "ô trắng: cả hai"; "dạng bảng" giữ (nhãn hộp hẹp, tên phần của học phần) |
| SV | nhẹ 10 | Bài tập về nhà #/6/6 | sửa một phần | ô trống → "—"; vị trí 01.10 giữ, vì ghi chú giải thích ba câu của bài chỉ cần kiến thức mạch 4 |
| SV | nhẹ 11 | Tiêu đề mạch 6 #/6/1 (và #/4/1, #/5/1) | bỏ qua | khóa của mạch 6 do tác giả đọc; lỗi xuống dòng tiêu đề mạch đã sửa bằng CSS trước đó |
| SV | nhẹ 12 | Câu hỏi tự kiểm tra #/6/4 | đã sửa | hình bàn cờ 200 → 185 px, câu 3 còn một dòng; `footer_check` không còn báo trang này |
| SV | nhẹ 13 | Mục tiêu học tập #/1/2 | bỏ qua | mục tiêu do tác giả đọc |
| SV | 15 mục còn mở | mạch 1–3 | bỏ qua | không bắt buộc theo lời giao; ví dụ của 2-07 nằm trong ghi chú theo quyết định của tác giả |
| ND | tb 1 | Các thành phần mô tả bài toán #/6/2 | đã sửa | bốn mục thành câu đủ: "Tác tử chọn hành động, môi trường trả về quan sát và phần thưởng."; "Lợi tức cộng mọi phần thưởng tới hết phiên, không chỉ phần thưởng đầu."; "Khi độ dài phiên và phần thưởng bị chặn, lợi tức bị chặn."; "Kết luận: khi phần thưởng đúng mục tiêu, cần tìm chính sách tối đa hóa lợi tức kỳ vọng." |
| ND | tb 2 | Các thành phần mô tả bài toán #/6/2, nhãn hình | sửa một phần | nhãn lớp 3, lớp 4 như SV tb 5; nhãn hình nền ("có → lập kế hoạch", …) giữ vì ô nhãn không đủ chỗ cho câu có động từ |
| ND | tb 3 | Câu hỏi tự kiểm tra #/6/4 | đã sửa | câu 3 → "Muốn X thắng nhiều nhất mà thua bị trừ 1: phần thưởng đặt sai?" |
| ND | tb 4 | Câu hỏi tự kiểm tra #/6/4 | đã sửa | câu 1 → "X theo $\pi_w$ ở thế cờ bên cạnh, O đổi từ chọn đều sang thắng ngay khi được. Giá trị tăng hay giảm?"; lời giải → "Giảm từ ⅔ xuống ¼: sau khi X đi ô 1, 4 hay 6, O thắng ở ô 9."; câu 2 "Robot nghe" → "Robot được báo" |
| ND | tb 5 | Bài tập tổng hợp: thế cờ cuối ván, lời giải #/5/15 | đã sửa | (c) → "Phần thưởng bằng 1. Ván kết thúc, nên thế cờ sau đó có giá trị 0." |
| ND | tb 6 | Ví dụ: đổi cách mã hóa kết quả ván cờ, bốn nước #/5/5 | đã sửa | chú giải $P_d$ như SV nhẹ 6; tiêu đề cột "$r_l=0$" → "kỳ vọng khi $r_l=0$", tương tự với $-1$; câu kết → "Vì vậy, với $r_l=0$, X chọn ô 6, nước liều, còn với $r_l=-1$, X chọn ô 4, nước chặn." |
| ND | tb 7 | Ví dụ: đổi cách mã hóa kết quả ván cờ #/5/4 | sửa một phần | "thắng = 1, …" → "thắng được 1, hòa được 0, thua được $r_l$"; nhãn dưới ngoặc "O 8", "O 9" giữ vì không được viết tiếng Việt trong `\text{}` của KaTeX |
| ND | tb 8 | Khi giả thuyết không hợp lý #/5/10 | đã sửa | câu định nghĩa cách trộn đưa lên trước bảng, hiện ngay; câu kết → "Nước ô 6 vượt ngưỡng, còn cách trộn thì không và thắng nhiều hơn ô 4, nên mục tiêu xếp nó cao nhất." |
| ND | tb 9 | Khi giả thuyết không hợp lý, lợi tức kỳ vọng #/5/11 | đã sửa | như SV tb 4 |
| ND | tb 10 | Câu hỏi: phần thưởng và mục tiêu #/5/12 | sửa một phần | câu hỏi có động từ: "Mỗi tình huống thuộc loại nào: …?"; (a) "muốn thắng, được thưởng khi chiếu tướng"; (c) "muốn nhiều đơn nhất, được 1 mỗi đơn"; lý do (b) → "không phần thưởng nào xếp đúng theo ngưỡng"; ô tình huống (b) giữ vì bản dài hơn làm ô quá 10 chữ (`CELL6`) |
| ND | tb 11 | Hàm giá trị phụ thuộc luật của môi trường #/4/9, Lập kế hoạch #/4/12, Khi mô hình sai #/4/13 | đã sửa | bỏ tên $s'$ trên mặt trang và trong ghi chú: "thế cờ trên hình", "thế cờ bên cạnh" |
| ND | tb 12 | Lập kế hoạch #/4/12, Khi mô hình sai #/4/13, nhãn hình | bỏ qua | ô "O 4 → 1" cần đổi bề rộng cột hình; cách ghi nước đi chung cho cả bài còn chờ tác giả chốt. Các chú thích dưới cột đã sửa: "ô 9 có kỳ vọng lớn nhất", "bốn nước bằng nhau, X đi ô 1", "nước tốt nhất thật là ô 9" |
| ND | tb 13 | Phiên không giới hạn độ dài #/3/11 | đã sửa | như SV nhẹ 4; câu kết → "Khi phiên kéo dài vô hạn, lợi tức có thể không hữu hạn." |
| ND | tb 14 | Ví dụ: giá trị của thế cờ dưới ba chính sách #/4/8 | đã sửa | "O không còn lựa chọn, nên mọi ngẫu nhiên" → "O hết lựa chọn, nên mọi yếu tố ngẫu nhiên" |
| ND | nhẹ 1 | Thế cờ tốt đến đâu cho X #/4/6 | bỏ qua | "Nhận xét:" và "phản ứng" là câu của tác giả |
| ND | nhẹ 2 | Hàm giá trị phụ thuộc luật của môi trường #/4/9 | đã sửa | như SV tb 3 |
| ND | nhẹ 3 | Chính sách, giá trị và mô hình #/4/11; Mô hình #/4/10 | sửa một phần | nhãn như SV nhẹ 2; "luật môi trường" → "luật của môi trường"; "hàm … hay một phân phối" giữ (câu của tác giả) |
| ND | nhẹ 4 | Nhận dạng chính sách #/4/4; Chính sách #/4/3 | đã sửa | "không xác định từ thế cờ" → "không suy ra được từ thế cờ"; "mỗi ô trống xác suất 0,6" → "mỗi ô trống được xác suất 0,6"; "còn gọi là" → "được gọi là chính sách ngẫu nhiên"; "xác suất X đi ô $a$" |
| ND | nhẹ 5 | Chính sách tất định #/4/5, nhãn hình | bỏ qua | nhãn dài hơn vượt bề rộng hình, cần sửa hình học |
| ND | nhẹ 6 | Bài tập: tham lam và thăm dò #/4/16 | đã sửa | "X ước lượng tỉ lệ thắng của từng nước đi đầu tiên."; ";" → "X sửa ước lượng sau mỗi ván, còn O chơi theo một quy tắc cố định." |
| ND | nhẹ 7 | Giả thuyết phần thưởng #/5/2 | sửa một phần | "Mục tiêu thường nói bằng lời" → "thường được nói bằng lời"; "hoá" → "hóa"; chữ "lợi tức" trong hộp giữ (câu của tác giả, công thức ngay dưới đã có kỳ vọng) |
| ND | nhẹ 8 | Khi giả thuyết hợp lý #/5/3 | đã sửa | "bị trừ 1 ở mỗi bước, $R_{t+1}=-1$"; "$G_0=-T$, ra càng sớm thì càng lớn"; "được 1 cho mỗi lon" |
| ND | nhẹ 9 | Khi phần thưởng đặt sai #/5/9, nhãn hình | bỏ qua | hộp nhãn rộng 260, nhãn dài hơn cần sửa hình học |
| ND | nhẹ 10 | So sánh: phần thưởng và lợi tức #/3/12; Ứng dụng: trò chơi và quảng cáo #/5/6; Bài tập: Atari #/5/13 | đã sửa | "mức đổi điểm" → "thay đổi điểm" (5-02, 5-03, ghi chú); "bỏ qua = 0" → "không bấm = 0", khớp "bấm" ở 3-09 |
| ND | nhẹ 11 | Ứng dụng: robot, xe tự hành, mô hình ngôn ngữ #/5/7; #/5/6 | bỏ qua | bảng `calc` không xuống dòng; các ô dài hơn làm trang tràn khung, nên đã hoàn lại bản gốc |
| ND | nhẹ 12 | Ví dụ: mô tả InstructGPT bằng bốn thành phần #/5/8 | đã sửa | tiêu đề "Ví dụ: InstructGPT bằng bốn thành phần" → "Ví dụ: mô tả InstructGPT bằng bốn thành phần" |
| ND | nhẹ 13 | Bài tập: học chơi trò chơi Atari từ ảnh màn hình #/5/13 | đã sửa | "trả ảnh và mức đổi điểm" → "trả về một ảnh và thay đổi điểm"; (b) như SV nhẹ 7 |
| ND | nhẹ 14 | Bài tập tổng hợp: thế cờ cuối ván #/5/14 | đã sửa | (c) → "X đi ô 6: tính phần thưởng và giá trị của thế cờ sau đó. Ván có kết thúc không?"; mã hóa → "$(1,0,0)$: X thắng thì được 1, hòa hay thua thì được 0." |
| ND | nhẹ 15 | Các kết quả chính #/6/3 | đã sửa | như SV nhẹ 8; "thưởng đúng mục tiêu" → "phần thưởng đúng mục tiêu" |
| ND | nhẹ 16 | Bảy phần của học phần #/6/5, nhãn hình | sửa một phần | như SV nhẹ 9; "thưởng trễ", "chỉ chấm nước chọn", "giá trị trạng thái mới" giữ vì hộp nhãn không đủ chỗ |
| ND | nhẹ 17 | Bài tập về nhà #/6/6 | bỏ qua | dạng "01.1, 01.2 (nhận dạng tín hiệu học)" làm bảng rộng quá khung (`area_check` báo tràn), nên giữ dấu câu gốc |
| ND | nhẹ 18 | Các thành phần mô tả bài toán #/6/2, ghi chú | đã sửa | ghi chú viết lại thành câu đủ, bỏ chuỗi ";" |
| ND | nhẹ 19 | #/5/13, #/5/14, #/6/6, ghi chú | đã sửa | bỏ câu của người dựng bài ("Thứ tự câu khác đề của ghi chú…", "câu đổi mã hóa chỉ có trên trang của lớp"); ghi chú 6-12 → "Câu (d) dùng phép đổi cách mã hóa kết quả." |
| ND | nhẹ 20 | Giả thuyết phần thưởng #/5/2, ghi chú | đã sửa | câu tiếng Anh dời vào dòng Nguồn; ghi chú đọc bản dịch tiếng Việt |
| ND | nhẹ 21 | Câu hỏi tự kiểm tra #/6/4 | đã sửa | "Robot nghe" → "Robot được báo"; lời giải (2) → "Nhãn: thông báo đó chỉ ra hành động cần chọn." |
| ND | 6 mục còn mở | mạch 1–3 | bỏ qua | không bắt buộc theo lời giao; mạch 1–3 không đổi trừ 3-08b |

Số đã kiểm lại bằng phân số đúng:
- Ô 4 theo luật A: O đi ô 1 thì X thắng (1), O đi ô 6 thì X đi ô 1 hay 9 đều được 0, O đi ô 9 thì O thắng (0), nên được ⅓.
- Hàng luật A là ⅔, ⅓, ⅔, 1, trung bình ⅔. Luật B trung bình ¼. Câu 1 của 7-03: ⅔ → ¼.
- Các số của 6-04 không đổi. Cách trộn có $P_w=5/12$, $P_l=1/4$, nên với $r_l=-1$ được $1/6$.

Kiểm tra (máy chủ tĩnh riêng ở cổng 8797):
- `deck_lint`: chặn 0, nghiêm trọng 1 (NOTECOPY của 1-03, có từ trước).
- Cảnh báo trung bình mới: NOTES150 ở 6-01 (155 chữ, dưới 250), LINE20 ở 6-06 (23).
- `khainiem_lint` mạch 1–6: 27 cảnh báo, trước đó 30, không có mã mới.
- `area_check --all`: 0 tràn khung, 0 vượt trần.
- `formula_overflow`: chỉ 3-08 ở 390 px, có từ trước và không thuộc trang đã sửa.
- `svg_arrows` trên 9 SVG đã sửa: 0 cảnh báo.
- `footer_check`: còn 1-06 và 6-09, cả hai có từ trước. Đã hết 6-02 và 7-03.
- Playwright: 29 trang ở 1600×900 khi hiện hết, 4-09 và 7-01 ở 390×844. Không có `.katex-error` và không tràn ngang. Lỗi console duy nhất là cảnh báo KaTeX "ộ" trong `\text{trộn}`, có từ trước.
