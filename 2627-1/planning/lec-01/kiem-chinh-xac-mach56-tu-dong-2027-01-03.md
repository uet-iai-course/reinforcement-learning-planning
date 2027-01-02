# Kiểm độ chính xác mạch 5–6 Bài 01 sau lượt gộp tự động (2027-01-03)

Vai: rà độ chính xác toán, thuật toán và dữ kiện (Opus 5.5, effort high), chỉ đọc. Phạm vi: deck `lecture-01-gioi-thieu-hoc-tang-cuong.html`, mạch 5 (#/5/1 … #/5/14) và mạch 6 (#/6/1 … #/6/8), cùng `L01-1-03`, `L01-1-05`, `L01-1-07`; mặt trang, ghi chú diễn giả, văn bản trong các SVG. Đối chiếu: phiếu sửa `sua-mach56-tu-dong-2027-01-03.md`, ghi chú bài giảng (chỉ để tham khảo), `exercises.md`, `NGUYEN-TAC-HOC-PHAN.md` (NT-RL-14, NT-RL-26–28, VP-RL-12), `NGUYEN-TAC-TRANG-CHIEU.md` (NT15, NT33, NT34), VP3–VP6. `no-ai-slop` Detect chỉ cho câu sai hay khó hiểu.

Script tính lại: `/tmp/claude-1000/s/987046995359/scratchpad/m56rev/kiem_so.py` (liệt kê cây trò chơi bằng phân số chính xác).

## Phát hiện

| mức độ | trang chiếu | vấn đề | bằng chứng | đề xuất sửa |
|---|---|---|---|---|
| trung bình | "Bài tập về nhà" (#/6/7, `L01-7-04`) | Bài 01.10 của ghi chú nằm ở hàng "5. Giả thuyết, ứng dụng", còn `exercises.md` để nó ở hàng mạch 4. Lý do ghi trong ghi chú diễn giả không đúng với bài của ghi chú. | Ghi chú diễn giả: "Bài 01.10 xếp vào mạch 5 vì câu cuối cần cách đổi mã hóa phần thưởng." Nhưng Bài 01.10 của ghi chú (lecture-note.md dòng 1179–1197) chỉ có câu (a)–(c), dùng tác tử, môi trường, chính sách, phần thưởng và giá trị, tức kiến thức cuối cùng thuộc mạch 4. Câu (d) chỉ có trên trang của lớp (ghi chú diễn giả `L01-6-12`: "Câu (d) là câu thêm cho lớp, không có trong bài tập của ghi chú"). `exercises.md` dòng 9–10 xếp 01.10 ở mạch 4 và không ghi nó ở mạch 5. | Theo luật "mục cung cấp kiến thức cuối cùng", chuyển 01.10 về hàng 4 (`01.5–01.8, 01.10`) và sửa câu trong ghi chú diễn giả, chẳng hạn "bản trên lớp thêm câu (d) nên được giải ở mạch 5". Nếu giữ ở hàng 5 thì phải sửa `exercises.md` cho khớp. Cách nào cũng được, miễn hai tệp nói như nhau. Ghi chú thêm: hàng 5 không có tên ngắn cho 01.10 và 01.12, dù ghi chú diễn giả nói "tên ngắn chỉ các bài đã làm trên lớp" và cả hai bài đã giải trên lớp. |
| trung bình | "Khi giả thuyết gặp khó" (#/5/7, `L01-6-06`), ghi chú diễn giả | Câu "xác suất thắng năm phần mười hai, hơn cả hai nước" sai nếu đọc theo nghĩa đen: $\tfrac5{12}<\tfrac12=P_w(6)$. | Đã tính lại: $P_w(4)=\tfrac13$, $P_w(6)=\tfrac12$, $P_w(\text{trộn})=\tfrac5{12}$. Bản trộn chỉ hơn cả hai nước *theo mục tiêu có ngưỡng*: hơn ô 4 vì thắng nhiều hơn, hơn ô 6 vì ô 6 vượt ngưỡng thua. Giảng viên đọc nguyên câu thì sinh viên hiểu là xác suất thắng lớn hơn cả hai. | Viết lại thành "… xác suất thắng năm phần mười hai, lớn hơn ô 4; ô 6 vượt ngưỡng thua, nên theo mục tiêu này bản trộn đứng trên cả hai nước." |
| trung bình | "Khi phần thưởng đặt sai" (#/5/6, `L01-6-05`), hình `dat-sai-deck-base.svg` | Mục tiêu ghi là "thắng nhiều, thua ít". Trang trước lại gọi cùng mục tiêu này là "thắng trừ thua", và trang sau xét "thua không quá ngưỡng", cũng là một cách hiểu của "thắng nhiều, thua ít" nhưng thuộc loại gặp khó. Với tên này, câu "Mục tiêu viết được bằng phần thưởng" (dòng dẫn và ghi chú diễn giả) chỉ đúng khi mục tiêu được hiểu là $P_w-P_l$. | `L01-6-04`: "hai mục tiêu khác nhau: chỉ tính thắng, và thắng trừ thua". `L01-6-06`, hàng 3: "thua không quá ngưỡng", gặp khó. Với mục tiêu $P_w-P_l$, mã hóa $(1,0,-1)$ đúng (ô 4, $\tfrac13$) và $(1,0,0)$ đặt sai (ô 6, thua $\tfrac12$). Đã tính lại, khớp hình. | Đổi nhãn dưới khối "mục tiêu" của hình thành "thắng trừ thua" (cùng tên với `L01-6-04`), hoặc thêm vào ghi chú diễn giả một câu nói rõ mục tiêu là làm lớn $P_w-P_l$. |
| trung bình | "Ứng dụng: robot, xe tự hành, mô hình ngôn ngữ" (#/5/9, `L01-5-04`), hàng DeepSeek-R1 | Hàng này ghi là DeepSeek-R1, nhưng phần thưởng mô tả và mục được trích (§2.2) là của DeepSeek-R1-Zero. Theo bài báo, DeepSeek-R1 còn thêm thưởng nhất quán ngôn ngữ ở giai đoạn học tăng cường cho suy luận, và ở giai đoạn cuối dùng mô hình phần thưởng theo sở thích cho dữ liệu chung. | DeepSeek-AI (2025), bản arXiv 2501.12948: §2.2 "DeepSeek-R1-Zero: Reinforcement Learning on the Base Model" (2.2.1 GRPO, 2.2.2 thưởng độ chính xác và thưởng định dạng theo quy tắc); §2.3 "DeepSeek-R1: Reinforcement Learning with Cold Start" (§2.3.2 thêm thưởng nhất quán ngôn ngữ; §2.3.4 thêm mô hình phần thưởng cho tính hữu ích, vô hại). Bản in trên Nature (2025) chia mục khác. Cần kiểm lại số mục theo bản mà học phần trích. | Ghi "DeepSeek-R1-Zero" trong cột tác tử, hoặc giữ "DeepSeek-R1" và thêm vào ghi chú diễn giả "ở giai đoạn học suy luận" kèm dòng nguồn §2.2–§2.3. Cột phần thưởng giữ nguyên. |
| trung bình | Cấu trúc mạch 5 (#/5/6–#/5/10) | Tác giả nêu thứ tự "giả thuyết → các tình huống thực tế mà giả thuyết hợp lý → từ đó dẫn đến các ứng dụng". Deck chen hai trang hỏng ("Khi phần thưởng đặt sai", "Khi giả thuyết gặp khó") vào giữa bước 2 và bước 3, nên ứng dụng không còn đi "từ đó", tức từ các trường hợp hợp lý. | Phiếu sửa, "Thứ tự theo lời tác giả": hai trang "Khi …" đứng trước các ứng dụng. Lời tác giả ở đầu phiếu có ba ý và không nhắc trường hợp hỏng. | Đây là quyết định cấu trúc, để tác giả chọn. Phương án khác: hợp lý (#/5/3–5) → ứng dụng (#/5/8–10) → đặt sai, gặp khó, mở bằng các số chỉ thay cho mục tiêu thật của chính các ứng dụng (DQN cắt điểm, bộ chấm của InstructGPT) → câu hỏi → bài tập. Nếu giữ thứ tự hiện tại, ghi lý do vào `review-log.md` như một chỗ làm khác lời tác giả. |
| nhẹ | "Khi giả thuyết hợp lý" (#/5/3, `L01-6-02`), hàng 1 | Cột lợi tức ghi "tỉ lệ với quãng đường đi được". Nguồn thưởng theo chuyển động tiến về phía trước (có dấu), không theo độ dài đường đi: đi lùi rồi tiến lại vẫn có quãng đường dương. | Sutton và Barto (2018, §3.2, tr. 53): "reward on each time step proportional to the robot's forward motion". | "tỉ lệ với quãng tiến về phía trước". |
| nhẹ | "Ứng dụng: robot, …" (#/5/9), hàng robot | Cột môi trường ghi "thân robot, mặt đất", nhưng khi học, môi trường là bộ mô phỏng (thân cứng cùng mạng mô phỏng động cơ khớp học từ dữ liệu thật). Chính sách chỉ chạy trên robot thật sau khi học xong. | Hwangbo và cộng sự (2019): huấn luyện trong mô phỏng với mạng cơ cấu chấp hành (actuator network), rồi chuyển sang ANYmal. Ghi chú diễn giả đã nói "học chính sách trong mô phỏng". | Tùy chọn: "thân robot, mặt đất (mô phỏng)", hoặc giữ mặt trang và thêm vào ghi chú diễn giả một câu nói bộ mô phỏng có mạng học từ động cơ thật. |
| nhẹ | "Ứng dụng: robot, …" (#/5/9), hàng InstructGPT; "Ví dụ: InstructGPT bằng bốn thành phần" (#/5/10) | Hàng robot chú thích khoản phạt mô-men bằng "*", còn hàng InstructGPT bỏ khoản phạt KL, dù khoản này nằm trong phần thưởng của bài báo, tức $r_\theta(x,y)-\beta\log\frac{\pi(y\mid x)}{\pi^{\mathrm{SFT}}(y\mid x)}$. Câu khép của #/5/10 "Mục tiêu “trả lời hữu ích” được viết thành một số thực: điểm của bộ chấm" có thể đọc thành bộ chấm *là* mục tiêu. Trong khi đó ghi chú diễn giả của "Khi phần thưởng đặt sai" nói phần thưởng học từ so sánh vẫn có thể bị khai thác. | Ouyang và cộng sự (2022), §3.5, mục RL: phần thưởng có phạt KL theo từng token. Ghi chú bài giảng §6.2: "ở DQN và InstructGPT con số được tối ưu chỉ thay cho mục tiêu thật". | Tùy chọn: thêm chú thích dưới bảng, chẳng hạn "điểm của bộ chấm***" với "***Trừ thêm khi câu trả lời lệch xa mô hình ban đầu". Ở #/5/10, "được thay bằng một số thực" chính xác hơn "được viết thành". |
| nhẹ | "Tài liệu tham khảo" (#/6/8, `L01-7-05`) | Theocharous và cộng sự (2015) được trích trên mặt trang "Ứng dụng: trò chơi và quảng cáo" (#/5/8) nhưng chỉ có trong ghi chú diễn giả của trang tài liệu. NT-RL-14 bước 3 đòi nguồn của ứng dụng có trên trang "Tài liệu tham khảo". Vamplew và cộng sự (2022) và Altman (1999) cũng chỉ có trong ghi chú diễn giả. | Mặt trang liệt kê Tesauro, Silver, Mnih, Ouyang, Clark và Amodei, Hwangbo, Kendall, DeepSeek-AI, Bowling, Skalse, Abel; thiếu Theocharous. | Thêm "Theocharous và cộng sự (2015)" vào dòng thứ hai hoặc thứ ba của mặt trang. |
| nhẹ | "Bảy phần của học phần" (#/6/5, `L01-6-09`), hình | NT15: "gán công" xuất hiện lần đầu của deck ở trang Tổng kết, vì trang "Hệ quả" và trang bandit đã bị bỏ, và không có định nghĩa. "Thăm dò" đã có ở "Bài tập: tham lam và thăm dò" (#/4/16). | Tìm "gán công" trong deck: chỉ gặp ở SVG và alt của `L01-6-09`. | Chấp nhận được nếu coi là tên việc của phần III. Nếu muốn chặt hơn, thêm nửa câu giải nghĩa vào ghi chú diễn giả ("gán công, tức chia phần thưởng trễ cho các nước trước nó"). Ghi chú diễn giả hiện đã nói "gán công cho phần thưởng trễ", nên chỉ cần giữ. |
| nhẹ | "Tổng kết: các thành phần mô tả bài toán" (#/6/2) và "Tổng kết: bảng kết quả" (#/6/3), ghi chú diễn giả | Vẫn gọi "hệ quả H1", dù deck không còn trang nào có nhãn H1–H7, vì trang "Hệ quả của giả thuyết" đã bị bỏ. Đây là nhãn của ghi chú bài giảng, giảng viên đọc lên sẽ không ứng với gì trên deck (NT-RL-26, VP8). | `L01-7-01`: "bỏ giới hạn ấy là hệ quả H1, câu hỏi của phần I"; `L01-7-02`: "bỏ $L$ thì cận mất (hệ quả H1)". | "… là câu hỏi của phần I: phiên có thể vô hạn". |
| nhẹ | "Bài tập về nhà" (#/6/7) | Bài 01.13 (ba thành phần trong AlphaGo) chỉ dùng chính sách, giá trị và mô hình, tức kiến thức cuối cùng thuộc mạch 4, nhưng được xếp ở mạch 5. `exercises.md` cũng xếp như vậy. | lecture-note.md dòng 1240–1260: lời giải chỉ dẫn Định nghĩa 01.11, 01.13, 01.15. | Giữ được, vì đây là bài ứng dụng và dữ kiện nhắc lại trong đề. Nếu giữ, nên ghi lý do vào ghi chú diễn giả cạnh lý do của 01.10. |
| nhẹ | "Bài tập: học chơi trò chơi Atari từ ảnh màn hình" (#/5/12), ghi chú diễn giả | Câu "mức đổi điểm đã cắt về $+1$ hay $-1$" bỏ sót trường hợp $0$, là mức đổi điểm bằng 0 và không bị cắt. | Mnih và cộng sự (2015), Methods: "clipped all positive rewards at 1 and all negative rewards at −1, leaving 0 rewards unchanged". Ghi chú bài giảng, Bài tập 01.12: "cắt về $+1$, $-1$ hoặc $0$". | "… cắt về $+1$, $-1$ hoặc giữ $0$". |
| nhẹ (cần kiểm nguồn) | "Khi giả thuyết gặp khó" (#/5/7), dòng "Nguồn:" | Không kiểm được số mục "Bowling và cộng sự (2023), §7.2" khi không có bài báo trong tay. Số mục này có từ trước và ghi chú bài giảng cũng dùng. | Bowling, Martin, Abel, Dabney (2023), *Settling the reward hypothesis*, ICML. | Đối chiếu số mục với bản PDF (ICML hay arXiv 2212.10420) trước khi khóa. |
| nhẹ | SVG `p-hai-phay-loi-giai-deck-*.svg` | Thẻ `<title>` và `<desc>` trong tệp vẫn ghi "Thế cờ p''" và "Bàn p hai phẩy". Người xem không thấy, vì `<img alt>` của deck đã đúng. | Văn bản SVG đã trích. | Tùy chọn, đổi thành "Thế cờ cuối ván", cho đồng bộ với NT-RL-26. |

Không có phát hiện `chặn bàn giao` hay `nghiêm trọng`.

## Đã kiểm và đúng

**Số liệu, tính lại bằng liệt kê chính xác (`kiem_so.py`):**

- Thế cờ của "đổi cách mã hóa" (X ở ô 3, 5; O ở ô 1, 2, 7; X đi; sau đó X và O chọn đều):
  - Ô 4: $(\tfrac13,\tfrac23,0)$. Ô 6: $(\tfrac12,0,\tfrac12)$. Ô 8: $(0,\tfrac13,\tfrac23)$. Ô 9: $(\tfrac16,\tfrac13,\tfrac12)$.
  - Cột $r_l=0$: $\tfrac13,\tfrac12,0,\tfrac16$, lớn nhất ở ô 6. Cột $r_l=-1$: $\tfrac13,0,-\tfrac23,-\tfrac13$, lớn nhất ở ô 4.
  - $P_w(6)=\tfrac13+\tfrac13\cdot\tfrac12=\tfrac12$ và $P_l(6)=\tfrac12$: cả hai phân rã theo O 8 / O 9 và O 4 / O 9 khớp cây trong hình `cay-p-phay-x6-deck*.svg`.
  - $P_w(4)=\tfrac13\cdot\tfrac12+\tfrac13\cdot\tfrac12=\tfrac13$, $P_l(4)=0$.
  - Mọi câu trong ghi chú diễn giả của #/5/4 và #/5/5 đều đúng, gồm "X đe dọa ô 4 và ô 9", "Ô 4 đã chặn đường 1–4–7, nên X không thua" và "O đi ô 6 thì ván hòa".
- Hình "đặt sai": với $(1,0,0)$ X chọn ô 6 và thua với xác suất $\tfrac12$; với $(1,0,-1)$ X chọn ô 4 và thua với xác suất 0. Đúng.
- Trộn đều ô 4 và ô 6: $P_l=\tfrac14$, $P_w=\tfrac5{12}>\tfrac13$. Trung điểm $(\tfrac14,\tfrac5{12})$ nằm đúng trên ngưỡng. Chỉ ô 4 thỏa $P_l\le\tfrac14$. Lập luận "kỳ vọng dưới bản trộn nằm giữa hai nước, nên không phần thưởng nào xếp bản trộn lên trên cả hai" đúng với mọi phần thưởng, vì kỳ vọng tuyến tính theo tỉ lệ trộn.
- Bài tổng hợp (X ở ô 3, 4, 9; O ở ô 1, 5, 7):
  - Chưa ai thắng. Ba đường đã đầy (1–5–9, 3–5–7, 1–4–7) đều có cả X lẫn O, và ngoài ba đường này không có đường nào đầy.
  - Hai bên cùng có ba quân và X đi trước, nên đến lượt X đi; $\mathcal A(s)=\{2,6,8\}$.
  - X đi ô 6 thì thắng theo cột 3–6–9: $R=1$, ván kết thúc, giá trị của trạng thái kết thúc bằng 0.
  - Ô 2 và ô 8 cho $(\tfrac12,\tfrac12,0)$ nên không nước nào có nguy cơ thua. Câu (d) "không đổi" đúng.
- Câu tự kiểm tra 1 (#/6/4; X ở ô 3, 5; O ở ô 2, 7, 8):
  - X theo $\pi_w$, O chọn đều: sau các nước 1, 4, 6, 9 có $P_w=\tfrac23,\tfrac13,\tfrac23,1$, nên giá trị là $\tfrac23$.
  - O thắng ngay khi được: $0,0,0,1$, nên giá trị là $\tfrac14$.
  - Lời giải "Giảm: sau khi X đi ô 1, 4 hay 6, O đi ô 9 và thắng ngay" đúng. Kết quả không phụ thuộc O làm gì khi không thắng ngay được.
  - Ghi chú diễn giả của "Một ván Tic-tac-toe" ($\tfrac23,\tfrac13,\tfrac23,1$) đúng.
- Câu tự kiểm tra 3: phạt thua chuyển nước chọn từ ô 6 ($P_w=\tfrac12$) sang ô 4 ($P_w=\tfrac13$). Đúng với mục tiêu chỉ tính thắng.
- Ghi chú diễn giả của "Ứng dụng: trò chơi và quảng cáo":
  - Khi không có hòa, $P_w$ và $2P_w-1$ xếp chính sách như nhau. Đúng.
  - Ví dụ cắt điểm: 200 điểm một lần cho lợi tức đã cắt bằng 1, 10 điểm ba lần cho lợi tức đã cắt bằng 3, nên thứ tự đảo. Đúng.
- Khung DQN trong ghi chú diễn giả của #/5/12: $210\times160$ → độ sáng $84\times84$, ghép bốn khung. Đúng (Mnih và cộng sự 2015, Methods).

**Nguồn và phát biểu:**

- Giả thuyết phần thưởng (#/5/2): câu trích nguyên văn Sutton và Barto (2018, §3.2, tr. 53). Bốn nhãn của công thức đúng vai.
- Ba mục tiêu của "Khi giả thuyết hợp lý" khớp §3.2, tr. 53–54: học đi với thưởng theo chuyển động tiến, mê cung với $-1$ mỗi bước nên $G_0=-T$, nhặt lon với $+1$ mỗi lon. Cách đặt cho cờ vua trong ghi chú diễn giả ($+1$, $-1$, $0$) cũng khớp.
- CoastRunners (Clark và Amodei 2016): thưởng theo điểm trò chơi, ba mục tiêu hiện lại, thuyền chạy vòng trong vũng nước và không về đích. Định nghĩa khai thác kẽ hở khớp Skalse và cộng sự (2022).
- Câu hỏi (a), thưởng chiếu tướng là phần thưởng đặt sai, khớp ý của Sutton và Barto §3.2, tr. 54 về việc thưởng mục tiêu con.
- Ba hàng "gặp khó" khớp ghi chú bài giảng §6.3:
  - phụ thuộc lịch sử: Abel và cộng sự (2021), Định lý 4.1;
  - thứ tự từ điển: Vamplew và cộng sự (2022);
  - ràng buộc: Altman (1999).
- TD-Gammon: thưởng chỉ ở bước thắng (Sutton và Barto §16.1). Backgammon không có ván hòa.
- AlphaGo: $\pm1$ ở cuối ván, 0 ở các bước khác; tự chơi với các bản cũ (Silver và cộng sự 2016). Cờ vây có komi nên không hòa.
- DQN: phần thưởng là mức đổi điểm, cắt về $\pm1$ khi học, đánh giá bằng điểm gốc (Mnih và cộng sự 2015).
- Quảng cáo: bấm = 1, không bấm = 0, mục tiêu là giá trị trọn đời qua nhiều lần ghé (Theocharous, Thomas, Ghavamzadeh 2015; Sutton và Barto §16.7).
- ANYmal (Hwangbo và cộng sự 2019): hành động là vị trí đích của các khớp; thưởng bám vận tốc được lệnh; phạt mô-men và phạt chuyển động giật; học trong mô phỏng rồi chạy trên robot thật.
- Kendall và cộng sự (2019): một camera; hành động là góc lái và tốc độ đặt; người lái an toàn ngồi trên xe; phần thưởng là quãng đường xe tự đi trước khi người lái can thiệp, và phiên dừng khi người lái can thiệp. Khớp tóm tắt của bài báo.
- InstructGPT (Ouyang và cộng sự 2022, §3.5):
  - bộ chấm học từ thứ hạng do người gán nhãn đặt và được giữ cố định khi học;
  - môi trường dạng bandit, phiên kết thúc sau một lần chấm, nên $G_0=R_1$, khớp hình;
  - có phạt khi lệch khỏi mô hình xuất phát;
  - câu trả lời mẫu do người viết là nhãn.
- DeepSeek-R1, phần thưởng theo quy tắc: so kết quả, chạy bộ kiểm thử, thưởng định dạng. Đúng với giai đoạn học suy luận (xem phát hiện về tên mô hình).
- Tên và nơi đăng trong ghi chú diễn giả của "Tài liệu tham khảo" đúng cho Hwangbo (Science Robotics), Kendall (ICRA), DeepSeek-AI, Tesauro (1995), Theocharous (2015) và Abel (2021).
- Bài 01.14–01.17 ứng với Bài tập 1.3, 1.1, 1.2, 1.5 của Sutton và Barto, khớp `exercises.md`.
- Không có số hiệu năng hay số bịa trên mặt trang (VP3–VP6). Con số duy nhất thuộc hệ thống thật là các mức cắt $\pm1$, và nó có nguồn.

**Cấu trúc, liên kết, thuật ngữ:**

- Thứ tự trang khớp bảng hash của phiếu sửa: mạch 5 có 14 trang (#/5/1 `L01-5-00` … #/5/14 `L01-6-13`), mạch 6 có 8 trang (#/6/1 `L01-7-00` … #/6/8 `L01-7-05`). Số "5." và "6." trên trang tiêu đề mạch, `id="mach-5"` và `id="mach-6"` khớp `#/5` và `#/6`.
- Deck không có liên kết `#/N/k` nội bộ nào; chỉ có liên kết tới trình xem và tới Bài 02, cả hai đúng tệp.
- Liên kết trong `exercises.md` đều trỏ đúng:
  - `#/2/1` … `#/6/1` tới các trang tiêu đề mạch;
  - `#/4/16` tới `L01-4-15` "Bài tập: tham lam và thăm dò";
  - `#/6/6` tới `L01-6-11` "Bài tập: cải tiến người chơi X học bảng".
- "Nội dung" (#/1/3): hình và alt có năm khối 2–6. Tên các khối khớp tiêu đề trang tiêu đề mạch 2–6, và mạch mở đầu không được liệt kê, như các bài khác. Ghi chú diễn giả "tám khái niệm" ở mạch 2–4 đúng: tác tử, môi trường, động lực, phần thưởng, lợi tức, chính sách, giá trị, mô hình.
- Ghi chú diễn giả của `L01-1-03` và `L01-1-07` mô tả đúng mạch 5 mới; `L01-1-07` nói "bốn mạch" là mạch 2–5.
- NT33: mạch 5 có đúng một trang "Câu hỏi:" (#/5/11), và lời giải trên mặt trang hiện dần. Ba tình huống (a) đặt sai, (b) gặp khó, (c) hợp lý được phân loại đúng với định nghĩa của #/5/6 và #/5/7.
- NT15: trang bandit đã được bỏ. "Bảy phần của học phần" chỉ gọi tên các phần, và cách ghép bài vào phần khớp bảng của ghi chú bài giảng §6.4. Lưu ý duy nhất là "gán công", đã nêu ở bảng phát hiện.
- VP-RL-12: "phiên" dùng cho episode (Atari, InstructGPT, xe tự hành), "ván" cho trò chơi, "đến lượt X đi" và "người đến lượt đi" đúng nghĩa. Mạch 5–6 không còn "lượt" với nghĩa episode, không có "chuyển" làm danh từ; "chuyển động" là từ ghép khác nghĩa.
