# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 61 trang (L01-1-10, L01-1-03, L01-1-05, L01-2-01, L01-2-06, L01-3-07, L01-3-08, L01-2-07, L01-2-08, L01-3-01, L01-3-06, L01-4-01, L01-4-12, L01-5-01, L01-5-11, L01-6-10, L01-6-11, L01-6-01, L01-1-06, L01-1-08, L01-1-09, L01-5-04, L01-5-05, L01-5-06, L01-5-07, L01-5-08, L01-5-09, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-5-10, L01-6-08, L01-6-09, L01-3-02, L01-3-03, L01-3-04, L01-4-05, L01-4-06, L01-4-07, L01-5-03, L01-1-02, L01-2-02, L01-2-05, L01-4-02, L01-4-03, L01-4-04, L01-7-02, L01-4-09, L01-4-11, L01-7-03, L01-2-04, L01-1-01, L01-2-00, L01-3-00, L01-4-00, L01-5-00, L01-6-00, L01-7-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-toan-bai-2026-12-23-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 01, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mục "Mặt trang" và hình dự kiến, và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mục "Mặt trang" và hình dự kiến.
Chỗ nào mục "Mặt trang" và hình dự kiến không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.
Mặt trang và hình dự kiến của mọi mạch (không có ghi chú diễn giả) ở `storyboard-cac-mach.md`; dùng tệp này để kể lại và chấm cả bài.

**Luật cố định của học phần (không đề xuất trái các luật này; điểm trừ chỉ sửa được bằng cách trái luật thì không tính, ghi riêng thành câu hỏi cho tác giả)**

Học phần Học tăng cường (rl-plan) có các luật cố định sau (tác giả đã duyệt; `rl-plan/NGUYEN-TAC-HOC-PHAN.md`). Không đề xuất trái các luật này. Một điểm trừ chỉ sửa được bằng cách trái một luật dưới đây thì không tính vào điểm, chỉ ghi ở mục riêng "Câu hỏi cho tác giả".

Trần và mật độ
- Phần giảng tối đa 72 trang cho 120 phút; mạch "Phụ lục" (chứng minh dài) sau trang "Tài liệu tham khảo" không tính; tối đa 8 mạch kể cả mở đầu và "Tổng kết". Không đề xuất thêm trang khi deck đã ở trần; đề xuất thêm thì kèm trang được gộp hay bỏ.
- Số âm tiết mỗi trang (chữ ngoài KaTeX, mỗi công thức nội dòng tính 1, nhãn hình dài hơn 5 âm tiết tính đủ; tiêu đề, công thức hiển thị, ghi chú diễn giả không tính): trang nội dung nhắm 30, trần 40; trang có hình nhắm 20, trần 30; trang "Tính đúng: …", "Hội tụ: …", "Ý tưởng chứng minh: …" trần 50; trang "Mục tiêu", "Nội dung", "So sánh …", "Bảng tổng kết", "Tổng kết …", "Tài liệu tham khảo" và trang "Bài tập: …" không có lời giải trên mặt trang trần 60 (theo `deck_lint.py`); số trong ô bảng không tính. Chữ trong khối mã giả `<pre>` không tính, giới hạn theo dòng: mỗi thủ tục ≤ 20 dòng, một trang ≤ 2 cột, mỗi cột ≤ 14 dòng.
- Trang "Mục tiêu" (một dòng mỗi mục tiêu, 3–5 dòng, NT-RL-13) và "Nội dung" (một dòng mỗi mạch) không chịu trần 4 mục danh sách.
- Mỗi trang: ≤ 2 công thức hiển thị, ≤ 4 ký hiệu nội dòng, ≤ 4 mục danh sách, ≤ 1 phần tử mới (ký hiệu, khái niệm hoặc phép biến đổi). Không thu nhỏ chữ, không thay chữ bằng ký hiệu để vừa trần.
- Ghi chú bài giảng: phần chính ≤ 16 000 từ; mục "Đọc thêm" thu gọn ≤ khoảng 4 000; khối mã không tính.

Trình tự và bố cục (NT-RL-14)
- Mỗi bài toán theo thứ tự: bài toán → ví dụ → ứng dụng thực tế có nguồn → tính chất của bài toán → ý tưởng thuật toán (kèm một cập nhật tính tay) → trang "Thuật toán." với listing đủ bước, chia hàm con có tên → ngay sau là chạy tay hiện dần (fragment) → điểm cần lưu ý khi cài đặt (không đoạn mã trên trang) → đánh giá (điểm bất động và điều kiện hội tụ, độ chệch–phương sai, chi phí) → cải tiến (vòng mới từ ý tưởng) → bài tập.
- Bài 01–03 là bài khái niệm: thuật toán của bài đi vòng rút gọn có thêm một trang "Cài đặt" (điểm lưu ý, không mã); không đòi tính chất, cải tiến đầy đủ như Bài 04–13.
- Mạch 1 giới thiệu các bài toán trong khung mở đầu (bìa một dòng ≤ 22 âm tiết, tiên quyết và quy ước, mục tiêu, nội dung, vấn đề trung tâm). Mỗi bài toán một mạch "tính chất + thuật toán chính", tiếp theo một mạch "cải tiến"; rồi "Tổng kết"; "Phụ lục" nếu có. Thuật toán chính đi vòng đầy đủ; cải tiến và thuật toán phụ đi vòng rút gọn (ý tưởng, listing hoặc dòng đổi được tô, một bước chạy tay, đánh giá một dòng). Không đòi vòng đầy đủ cho cải tiến.
- Mỗi mạch thuật toán có một "Câu hỏi:" nhanh và, cuối mạch, một trang "Bài tập: …" nêu đề một bài của tệp bài tập (lời giải không trên mặt trang). Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối.
- Một ví dụ chung cho cả bài, một cách tham số hóa (TB25). Không đề xuất thêm ví dụ thứ hai có tính tay đầy đủ; ví dụ khác chỉ còn một dòng kết quả.
- Tổng kết định tính (TB32): không dùng số của ví dụ (ở mạch Tổng kết, "Liên kết ví dụ–toán" không đòi dòng thay số; chấm theo việc mỗi ký hiệu trên trang có nghĩa); sơ đồ neo là chuỗi bài toán → thuật toán chính → cải tiến; bảng phương pháp (quy tắc cập nhật, dữ liệu dùng, bảo đảm, giới hạn); câu hỏi tự kiểm tra khái niệm và vận dụng.
- Không ghi "Bước 1", "Bước 2" trên mặt trang. Mã trang (`data-slide-id`) và mã nội bộ không lên mặt trang.

Văn phong
- Tiếng Việt chủ đạo; tên tiếng Anh trong ngoặc ở lần đầu; giữ tiếng Anh cho: Monte Carlo, Q-learning, Sarsa, TD, REINFORCE, DQN, TRPO, PPO, GAE, MCTS, UCT, UCB, Dyna-Q, MDP, actor–critic, actor, critic, bootstrap, và chữ viết tắt chuẩn.
- Thuật ngữ học thuật đã định nghĩa được gọi đúng tên, không thay bằng khẩu ngữ; không "chúng ta" trên mặt trang; không câu hỏi tu từ; nhãn chỉ trong danh sách được phép (Định nghĩa., Định lý., Mệnh đề., Bổ đề., Hệ quả., Nhận xét., Thuật toán., Chứng minh., Trực quan., Ví dụ., Ý tưởng chứng minh.; Ý nghĩa:, Diễn giải:, Lưu ý:, Nhắc lại:, Ký hiệu:, Giả thiết:, Kết luận:, Bảo đảm:, Đầu vào:, Đầu ra:, Câu hỏi:, Gợi ý:, Lời giải:, Cách khác:, Dạng khác:).
- Ghi chú diễn giả không chứa ý mà mặt trang thiếu, nhưng người chấm không đọc ghi chú diễn giả.
- Ngoại lệ (NT11): trang "Vấn đề trung tâm" ở mạch mở đầu chỉ có một hộp "Câu hỏi:"; câu trả lời có điều kiện của từng mạch nằm ở ghi chú diễn giả của trang đó và ở trang kết luận của "Tổng kết". Không trừ điểm vì trang này thiếu câu trả lời.
- Trang "Hội tụ: …", "Tính đúng: …", "Ý tưởng chứng minh: …" được trần 50 âm tiết.

Cách ghi điểm trừ
- Mỗi điểm trừ dẫn mã trang (hoặc mục) và tên tiêu chí; nêu cách sửa nằm trong các luật trên.

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-1-05). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

**Thang có mốc** (dùng cho mọi tiêu chí; với mỗi điểm, ghi ở cột Mốc mốc đã dùng):

Thang điểm có mốc (áp cho mọi tiêu chí; ghi mốc đã dùng cạnh mỗi điểm, ví dụ "8 (mốc 8: còn chỗ phải đoán ở 3-07)"). Điểm lẻ 0,5 chỉ dùng giữa hai mốc liền nhau.

Mốc chung
- 6: thiếu một phần cần cho mục đích của mạch, hoặc có lỗi làm sinh viên hiểu sai.
- 7: ý chính đúng và đủ, nhưng sinh viên cần người giảng để nối các trang hoặc hiểu một bước.
- 8: sinh viên tự đọc hiểu được từ mặt trang; còn ít nhất một chỗ phải đoán (một bước nhảy, một ký hiệu chưa nhắc, một con số không có đường tính, một hình phải đọc kèm chữ ở chỗ khác).
- 9: sinh viên kể lại được mạch từ mặt trang, không còn chỗ phải đoán; các điểm còn góp ý chỉ là tinh chỉnh.
- 10: như 9 và không còn góp ý nào có ích.

Cụ thể hóa theo tiêu chí
- Ý đồ của mạch: 7 nêu được việc của mạch nhưng không thấy vì sao cần; 8 thấy vì sao cần nhưng lời kể lại cần dựa vào kiến thức ngoài trang; 9 kể lại được mục đích và lý do từ trang mở mạch và trạm dừng.
- Hiểu trực quan thuật toán: 7 kể được các bước nhưng không nói được vì sao thuật toán giải được bài toán; 8 nói được vì sao nhưng một bước then chốt chỉ có công thức; 9 nói được ý tưởng, các bước bằng lời và lý do mỗi bước, khớp listing và lượt chạy tay.
- Mạch dẫn dắt: 7 các trang đúng nhưng có chỗ chuyển đột ngột; 8 mỗi trang đẩy câu hỏi của mạch thêm một bước, còn một chỗ chuyển thiếu lý do; 9 không có trang thừa hay chỗ chuyển thiếu lý do.
- Trực quan hóa: 7 có hình nhưng hình chỉ minh họa; 8 hình mang ý chính nhưng còn trang cấu trúc hay quá trình viết bằng chữ; 9 mọi cấu trúc, quá trình, so sánh được vẽ, hình đọc được mà không cần chữ ở chỗ khác.
- Liên kết ví dụ–toán: 7 ví dụ đúng nhưng không nối với các số hạng của công thức; 8 nối được, còn một số hạng chưa có nghĩa trên trang; 9 kể lại được mỗi số hạng của công thức chính đo gì và làm gì với kết quả, kèm dòng thay số từ ví dụ.
- Cân bằng trực giác–chứng minh: 7 có kết quả nhưng thiếu lý do hoặc thiếu trực giác; 8 có cả hai, còn một kết quả chính thiếu ý tưởng chứng minh hay thiếu trực giác; 9 mỗi kết quả chính có trực giác trên ví dụ và ý tưởng chứng minh hoặc dòng chứng minh.
- Từ lý thuyết đến thuật toán: 7 thuật toán có nhưng không thấy tính chất nào sinh ra nó; 8 thấy, còn một bước của listing không gắn với tính chất; 9 mỗi bước của listing gắn với một tính chất hay một mục tiêu con đã nêu.
- Trả lời câu hỏi trung tâm (mạch Tổng kết): 7 có câu trả lời nhưng thiếu điều kiện; 8 có điều kiện, còn một câu chưa định tính hoặc lặp số của ví dụ; 9 trả lời định tính, đủ điều kiện, khớp câu hỏi ở mở đầu.
- Bảng phương pháp và giới hạn (mạch Tổng kết): 7 bảng thiếu cột hoặc thiếu một phương pháp; 8 đủ, còn một giới hạn không dẫn tới cải tiến kế tiếp; 9 mỗi hàng có quy tắc cập nhật, dữ liệu dùng, bảo đảm và giới hạn mở cải tiến kế tiếp.
- Câu hỏi tự kiểm tra (mạch Tổng kết): 7 chỉ hỏi nhắc lại; 8 có câu khái niệm, thiếu câu vận dụng sang tình huống mới; 9 có cả hai, mỗi câu kiểm một giả thiết hay một phân biệt.
```

---
# Nhận xét storyboard Bài 01, bản sửa 2: kế hoạch chung và mạch truyện cả bài

Tôi đối chiếu `storyboard-chung.md` và `storyboard-cac-mach.md` (72 trang, 7 mạch) với `ghi-chu.md` (§1–§6) và báo cáo lần trước (`nhan-xet-truoc.md`). Mục Kể lại chỉ dùng mục "Mặt trang" và mô tả hình, không dùng ghi chú diễn giả. Số âm tiết trong đề xuất là ước lượng; cần đo lại bằng `dem_mat_do.py`.

---

## 1. Kể lại như sinh viên

### 1.1 Ý đồ của phần này

"Trong Tic-tac-toe, ở thế cờ $p$, người chơi X còn bốn nước. X không biết O chơi ra sao, và chỉ biết thắng thua khi hết ván. Nếu O chọn đều, cây trò chơi cho xác suất thắng $\tfrac23,\tfrac13,\tfrac23,1$. Nếu O thắng ngay khi được, ba nước đầu đều thành 0. Vậy các con số phụ thuộc vào O, và X phải học chúng từ chính các ván đã chơi, như TD-Gammon, DQN, AlphaGo hay InstructGPT học từ một con số đánh giá đến sau. Bài đi qua các bước: viết ván thành dãy tương tác, đo kết quả bằng lợi tức, định nghĩa giá trị, rồi chỉ ra rằng phân tích một bước cần mô hình của O. Từ đó bài học một bảng $V$ bằng sai phân thời gian: kết quả cuối ván truyền ngược qua mỗi lần dời, không cần biết O. Cuối cùng bài thêm thăm dò để ô 9 không bị bỏ sót, và kết luận bằng một bảo đảm có bốn giả thiết."

Phần này kể được trọn từ mặt trang. Câu "truyền ngược" (`L01-5-02`, `L01-7-03`) lấp đúng chỗ hổng mà lần trước tôi nêu.

### 1.2 Các phương pháp và thuật toán

**(a) Cây trò chơi (cách làm thô, `L01-1-07`, `L01-1-08`)**
- *Ý tưởng:* liệt kê mọi nước trả lời của O, ghi kết quả ở tầng hai, rồi lấy trung bình.
- *Vì sao giải được:* cho đúng xác suất thắng khi biết O.
- *Giới hạn:* O đổi cách chơi thì cả bốn số đổi (bảng hai hàng ở `L01-1-08`).
- Kể được đủ.

**(b) Phân tích một bước (mốc so sánh, có mô hình, `L01-4-05` … `L01-4-12`)**
- *Ý tưởng:* giá trị của một nước là phần thưởng ngay, cộng trung bình (theo nước đáp của O) giá trị các thế cờ O để lại.
- *Các bước:*
  - Ở $p$, với từng nước, ghi thưởng 0 (màu gạch).
  - Cộng $\tfrac13$ tổng ba lá (màu xanh dương). Lá X 4 → O 6 nay ghi "X không thắng: 0".
  - Chọn nước lớn nhất, ô 9 ($a^*=9$).
  - Trung bình bốn số theo xác suất chọn $\tfrac14$ cho $v_{\pi_w}(p)=\tfrac23$.
- *Giới hạn:* cần $\sigma$. Mô hình sai $\hat\sigma$ chọn ô 1, thật ra chỉ thắng $\tfrac23$. Không có $\sigma$ thì không tính được (`L01-4-12`).
- *Không rút ra được từ trang chiếu:* `L01-4-10`, vì sao theo $\hat\sigma$ cả bốn nước đều cho 1. Cột "O đáp" có nước của O, nhưng lý do (O không bao giờ đánh ô 9, nên đường 7–8–9 không thành và không chặn được X) chỉ có ở ghi chú diễn giả. Sinh viên phải tự dựng bốn bàn cờ.

**(c) Học giá trị thế cờ bằng sai phân thời gian (Thuật toán 01.20, `L01-5-01` … `L01-5-11`)**
- *Ý tưởng:* X giữ một bảng số cho các thế cờ ngay sau nước của mình. Mỗi khi X đi nước kế tiếp, số của thế cờ trước được dời một phần về số của thế cờ vừa tới.
- *Các bước:*
  - Bảng rỗng. Thế cờ gặp lần đầu nhận một số khởi tạo: X vừa thắng thì 1 (thưởng 1 cộng giá trị sau 0), bàn đầy thì 0, còn lại 0,5.
  - Ở mỗi lượt, X lập mọi thế cờ sau nước, chọn thế cờ có số lớn nhất, bằng nhau thì lấy ô nhỏ nhất.
  - Nếu ván đã có thế cờ trước, số của nó được dời về số của thế cờ vừa chọn.
  - X thắng hoặc bàn đầy thì dừng, và thế cờ kết thúc giữ nguyên số.
  - O đi. Nếu O thắng hoặc bàn đầy, thế cờ vừa chọn được dời về 0. Nếu không, thế cờ vừa chọn được nhớ làm thế cờ trước.
  - Thay số: ván thua X 1, O 9 đưa 0,5 xuống 0,25. Ván thắng X 4, O 1, X 6 đưa $V(\tilde s_4)$ lên 0,75, vì thế cờ X thắng mang số 1.
- *Vì sao giải được:*
  - O chỉ phản ứng với thế cờ sau nước đi, nên số cần để chọn nước ghi được thành bảng (`L01-5-01`).
  - Kỳ vọng theo mô hình được thay bằng thế cờ thật sự tới tiếp, nên kết quả cuối ván truyền ngược về các nước trước (`L01-5-02`).
- *Khác (b):* không lấy trung bình trên mọi nước của O, chỉ dùng nước O thật sự đánh. Cần nhiều ván, và chỉ sửa các thế cờ đã đi qua.
- *Không rút ra được từ trang chiếu:*
  - `L01-5-04`: câu dẫn đặt $\tilde s'$ là "thế cờ X vừa chọn", nhưng dòng thay số lại dùng ván thua, nơi X không có nước kế tiếp. Trên trang, số 0 trong ngoặc không được gọi là mục tiêu thay cho $V(\tilde s')$. Storyboard ghi "dòng thay số nói rõ mục tiêu thay bằng 0", nhưng dòng "Ván thua: $0{,}5+0{,}5\,(0-0{,}5)=0{,}25$." không nói điều đó. Nhãn (3) "mục tiêu" có trong chú giải nhưng không có trong công thức hiển thị.
  - `L01-5-03`: hình bốn bàn ghi sẵn 0,25 dưới "sau X 1", trước khi ba dòng tính hiện ra. Sinh viên thấy kết quả trước đường tính, và không thấy giá trị cũ 0,5 của ô đó trên hình.
  - `L01-5-08`: "mục tiêu $V(\tilde s')$ có thể là ước lượng: chệch" chưa nói ước lượng lệch khỏi cái gì. Ghi chú có ví dụ cụ thể: mục tiêu còn mang 0,5 khởi tạo. Dòng "đứng yên ở trung bình mục tiêu" cũng không có lý do, dù ghi chú có một câu: các lần dời lên và dời xuống triệt tiêu nhau.

**(d) Nước ε-tham lam (Thuật toán 01.23, `L01-6-01` … `L01-6-11`)**
- *Ý tưởng:* phần lớn các lần, X đi nước tham lam. Với xác suất $\varepsilon$, X chọn đều mọi ô trống, nên ô 9 cũng được thử. Nước thăm dò không làm mục tiêu cho thế cờ trước nó.
- *Các bước:*
  - Tìm nước tham lam. Với xác suất $1-\varepsilon$ thì lấy nó, còn lại chọn đều một ô trống.
  - Nếu số của nước được chọn nhỏ hơn số lớn nhất, đánh dấu là thăm dò.
  - Nước thăm dò thì bỏ lần dời thế cờ trước, nhưng vẫn nhớ thế cờ thăm dò làm thế cờ trước.
  - Thay số: ở $p$ với $\varepsilon=0{,}2$, ô 4 có xác suất 0,85, mỗi ô kia 0,05. Ván X 9, O 1, X 6 đưa $V(\tilde s_9)$ lên 0,75, ngang ô 4.
- *Vì sao giải được:* mọi nước có xác suất dương, nên ô 9 có dữ liệu. Với bốn giả thiết, bảng tới xác suất thắng khi X chơi tốt nhất.
- *Khác (c):* hai dòng đổi và thêm tham số $\varepsilon$; $\varepsilon=0$ cho lại Thuật toán 01.20.
- *Không rút ra được từ trang chiếu:*
  - `L01-6-04`: dòng "Ván hòa do X 9, không do nước 4" giải thích quy tắc bỏ qua bằng kết quả của ván. Quy tắc lại dựa vào điều mục tiêu đo: từ $q$, X chơi tốt nhất thì thắng. Hình thêm "→ O 6 → hòa" (mục 10.2) càng nhấn vào kết quả. Sinh viên dễ hiểu thành "bỏ cập nhật khi ván xấu".
  - `L01-6-07`: giả thiết "bước học giảm dần" không có lý do trên trang nào. Ba giả thiết kia có chỗ dựa: O cố định ở `L01-1-08`, $\varepsilon>0$ ở `L01-6-01`, bỏ qua ở `L01-6-04`. Bảng "Nếu thiếu" đã bị chuyển vào ghi chú diễn giả.
  - `L01-6-01`: dòng dẫn mạch nói "có thể bỏ qua **mãi**". Trang chỉ cho thấy ô 9 chưa được thử. Lý do ô 9 vẫn thua khi bằng giá trị (ô số lớn nhất, phá hòa luôn chọn ô khác, ghi chú dòng 1154) đã bị bỏ. Storyboard bỏ câu này vì cho rằng nó "sai thứ tự với $V(\tilde s_4)=0{,}75$", nhưng câu đó nói về số hiệu ô, không nói về giá trị.
  - `L01-7-04`, câu 3 ("O đổi sang thắng ngay khi được: bảng $V$ cần gì để theo kịp"): câu trả lời của ghi chú §6.3 là bước học cố định theo kịp đối thủ đổi dần. Ý này không có trên mặt trang nào, và trái chiều với "bước học giảm dần" ở `L01-6-07`.

### 1.3 Các công thức chính

| Trang | Công thức | Kể lại từ mặt trang |
|---|---|---|
| `L01-2-03` | $O_0,A_0,R_1,\dots$ | Đủ: thấy, chọn, đánh giá; thay số $p,4,0,q,6,1$; không có $O_2$. |
| `L01-3-02`, `L01-3-03` | $G_t$; $G_t=R_{t+1}+G_{t+1}$ | Đủ: thưởng kế tiếp cộng phần về sau; hình ngoặc lồng nhau và bảng tính ngược. |
| `L01-4-03` | $v_\pi(h)$ | Đủ: lợi tức trung bình theo $\pi$ trên mọi lịch sử tới $q$. |
| `L01-4-06` | (4.1) | Đủ: (1) thưởng kế tiếp, (2) giá trị sau, 0 khi hết; kỳ vọng theo nước đáp của O; thay số nước 9. |
| `L01-4-07` | (4.2) | Đủ: (1) xác suất chọn $\tfrac14$, (2) vế phải (4.1); $\tfrac23$. |
| `L01-4-09` | $a^*$ | Đủ: "Ở $p$: $a^*=9$" khớp cột giá trị của `L01-4-05`. |
| `L01-5-01` | $V=\tA{1}+\tB{0}=1$ | Đủ: cùng màu với hai số hạng của (4.1). |
| `L01-5-04` | (5.1) | (1) cũ, (2) bước học, (4) sai số TD. Tên "sai phân thời gian" có lý do. **Thiếu:** nhãn (3) không có trong công thức hiển thị; dòng thay số dùng trường hợp không có $\tilde s'$ mà không nói mục tiêu 0 thay cho $V(\tilde s')$. |
| `L01-6-03` | $\Pr(a^*)$, $\Pr(a)$ | Đủ: $\mathcal A(s)$ là tập ô trống; (1) tham lam, (2) chia đều; thanh 0,85 và 0,05. |

### 1.4 Chỗ cần sửa trước hết

| Thứ tự | Trang | Thiếu hoặc sai | Đề xuất |
|---|---|---|---|
| 1 | `L01-6-07`, `L01-7-04` | bước học giảm dần không có lý do; bảng "Nếu thiếu" bị đẩy vào ghi chú diễn giả; câu tự kiểm tra 3 không trả lời được | Đ-1 |
| 2 | `L01-6-04` | lý do bỏ qua dựa vào kết quả hòa | Đ-2 |
| 3 | `L01-5-04` | thay số trên trường hợp không có $\tilde s'$; thiếu nhãn (3) trong công thức | Đ-3 |
| 4 | `L01-6-01` | không có cơ chế "mãi" (phá hòa xếp ô 9 cuối) | Đ-4 |
| 5 | `L01-5-08` | chệch chưa có nội dung cụ thể; điểm dừng chưa có lý do | Đ-5 |
| 6 | `L01-4-10`, `L01-5-03` | lý do $\hat\sigma$ cho 1 nằm ở ghi chú diễn giả; hình hiện kết quả trước đường tính | Đ-6, Đ-9 |

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất | Trang | Đã làm | Đánh giá |
|---|---|---|---|
| Đ-A: nhãn $q$ sai; chạy tay thấy dòng đổi | `6-06` | có | Tốt: "sau X 9, O 1", "tham lam: X 6 thắng", ô 9 của bảng $V$ đổi, có dòng Diễn giải. Ý "chưa có cặp trước" lại nằm ở ghi chú diễn giả, trái luật (mục 6). |
| Đ-B: chệch và phương sai | `5-08` | có | Tốt về cấu trúc: tiêu đề có cặp chệch–phương sai, ví dụ 0,25 nay đúng là phương sai. Dòng chệch còn trừu tượng; vế "tức (4.1) dưới nước tham lam" không được đưa vào (Đ-5). |
| Đ-C: "$1+0$" gắn với (4.1) | `5-01` | có, đúng đề xuất | Rất tốt: công thức có nhãn, cùng màu với (4.1), có dòng "Nhắc lại:". |
| Đ-D: lý do bỏ qua bằng con số | `6-04` | không (quyết định 11) | Thêm được dòng "Mục tiêu $V(\tilde s')$ ước lượng ván khi X chơi tốt nhất", đúng hướng. Dòng "Ván hòa do X 9" còn nguyên, và hình thêm "→ hòa" càng nhấn vào kết quả (Đ-2 sửa được mà không cần số). |
| Đ-E: kết quả cuối ván về nước đầu | `5-02`, `7-03` | có | Tốt; hình H4 còn chờ sửa (số 1, màu). |
| Đ-F: lá X 4 → O 6; kỳ vọng theo O | `4-05`, `4-06` | có | Tốt: lá "X không thắng: 0", câu dẫn "Kỳ vọng theo nước đáp của O". Hình cây ở `1-07` vẫn chờ sửa cùng nhãn (mục 10.2). |
| Đ-G: dòng mã hóa lạc chủ đề | `4-09` | có | Tốt: "Ở $p$: $a^*=9$", "Hàm $v$ có thể là ước lượng" làm cầu sang mạch 5. |
| Đ-H: bảo đảm đủ bốn giả thiết | `7-03` | có | Tốt. |
| Đ-I: điểm cài đặt | `5-07` | có, trang riêng | Tốt hơn phương án gộp đã đề xuất: bốn điểm, không mã, đúng vị trí NT-RL-14. "Hạt giống" chưa được giải nghĩa (Đ-8). |
| Dòng dẫn mạch 3 báo trước `3-07`, `3-08` | `3-00` | một phần | Dòng khóa có "bài toán Tic-tac-toe"; dòng dẫn chưa có. |
| Hình robot | `2-05`, `2-06` | có, vượt đề xuất | Rất tốt: H12 đặt "X thấy cả bàn" cạnh "robot thấy một ô"; H18 cho thấy cùng quan sát, khác lịch sử. |
| Màu hai số hạng trong cột "Tính" | `4-05` | có | Tốt. |
| $\lvert\mathcal A(s)\rvert$ | `6-03` | có (câu dẫn) | Tốt. |
| Nhãn (4) sai số TD; Trực quan | `5-04` | có | Tốt: "hiệu hai ước lượng liên tiếp" giải nghĩa tên gọi. Còn Đ-3. |
| Ý tưởng chứng minh ở `6-07` | `6-07` | một phần | Có dòng "Trực quan." nhưng bảng "Nếu thiếu" bị bỏ khỏi mặt trang. Đây là bước lùi so với bản sửa 1 (Đ-1). |
| Thứ tự lập luận ở `4-08`; số hiệu ở `4-04` | `4-08`, `4-04` | có | Tốt. |
| Câu chữ $\sigma$ ở `3-07` | `3-07` → `3-08` | chuyển chỗ | Mâu thuẫn còn nguyên ở trang mới: chữ ghi "quy tắc cố định $\sigma$ mà X không biết", mũi tên trong hình ghi "O chọn đều" (Đ-7). |
| Số đếm tự mâu thuẫn | mục 1, `1-01`, `1-02` | có | Tốt. |

Nhìn chung, bản sửa 2 làm gần hết đề xuất và làm tốt. Lỗi nghiêm trọng ở `6-06` đã hết. Mạch 2, 3 có thêm nhiều hình mang ý (H11, H12, H14–H18). Các chỗ còn yếu dồn vào ba trang đánh giá và ý tưởng của mạch 6 (`6-01`, `6-04`, `6-07`) và dòng thay số của (5.1).

---

## 3. Mạch truyện của cả bài

### 3.1 Thứ tự các mạch

Thứ tự bài toán → tác tử và môi trường → lợi tức → chính sách, giá trị, mô hình → TD → ε-tham lam → tổng kết hợp lý. Cả bài giữ một ví dụ chung ($p$, $q$, hai ván, ván thăm dò), và mỗi mạch dùng lại số của mạch trước. Còn hai điểm về nhịp:
- Ba mạch khái niệm chiếm 31 trang, khoảng 54 phút, trước thuật toán. Mạch 4 có 13 trang, nhưng nay mỗi trang đều được mạch 5 dùng tới (`4-09` dẫn sang hàm CHỌN-NƯỚC-THAM-LAM, `4-11` sang nhánh phi mô hình). Không cần cắt.
- Mạch 3 vẫn kết bằng `3-06` … `3-08` sau câu kiểm tra `3-05`. `3-07` (thế cờ sau nước đi) phải đợi tới `5-01`, cách 14 trang, mới được dùng. Bảng ký hiệu ghi chỗ nhắc lại ở `5-01` là "tiêu đề và hình", nhưng `5-01` đã bỏ hình. Còn lại tiêu đề, như vậy đủ.

### 3.2 Câu hỏi và đầu ra từng mạch, đọc trên mặt trang

| Mạch | Câu hỏi sinh viên thấy | Đầu ra trên mặt trang | Nhận xét |
|---|---|---|---|
| 1 | `1-10`, sau `1-08` và `1-09` | $\tfrac23,\tfrac13,\tfrac23,1$; bảng "O thắng ngay" | Tốt. |
| 2 | dòng dẫn: viết ván mà không cần biết O | dãy $p,4,0,q,6,1$; quan sát và lịch sử; bốn khác biệt | Tốt. |
| 3 | `3-01`: nước đầu nhận 0 ở cả hai ván | $G_0=1$ và 0; hệ thức; kỳ vọng là xác suất thắng; phát biểu bài toán | Tốt; đuôi `3-07`, `3-08` (mục 3.1). |
| 4 | dòng dẫn: trước khi đi cần một con số | $v(q)$; (4.1), (4.2); $a^*=9$; cần $\sigma$ | Tốt; `4-12` kết mạnh. |
| 5 | dòng dẫn và `4-12` | 0,25; 0,75; listing; cài đặt; điểm dừng; không bảo đảm | Tốt; còn Đ-3, Đ-5. |
| 6 | dòng dẫn và `6-01` | 0,85; $V(\tilde s_9)=0{,}75$; bốn giả thiết; 40 lần | Còn Đ-1, Đ-2, Đ-4. |
| 7 | `7-01` nhắc câu hỏi trung tâm | bảng ba phương pháp; kết luận có điều kiện | Cột bảng lệch TB32 (Đ-10). |

### 3.3 Liên kết giữa các mạch

Cả sáu liên kết của `storyboard-chung.md` nay có trên mặt trang:
- 1 → 2: dòng kết luận `1-08` và dòng dẫn `2-00`.
- 2 → 3: hàng "Thời điểm: trễ" của `2-08` và `3-01`.
- 3 → 4: dòng dẫn `4-00`.
- 4 → 5: `4-12` và "Nhắc lại:" ở `5-01`.
- 5 → 6: `5-09`, `5-10`, `6-01`.
- 6 → 7: `6-07` và `7-03`.

Liên kết 5 → 7 ("kết quả cuối ván truyền ngược") nay có trên mặt trang. Chỗ yếu duy nhất là 6 → 7: câu tự kiểm tra 3 ở `7-04` cần một ý (bước học cố định theo kịp O đổi dần) mà mạch 5–6 không đặt lên mặt trang.

---

## 4. Kiểm trình tự học phần (NT-RL-14)

| Yêu cầu | Nơi | Kết quả |
|---|---|---|
| Khung mạch 1 (bìa ≤ 22 âm tiết, tiên quyết, mục tiêu, nội dung, vấn đề trung tâm) | `1-01` … `1-04`, `1-10` | Đạt |
| Bài toán → ví dụ → ứng dụng có nguồn | `1-05` … `1-09` | Đạt |
| Mạch khái niệm: vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra | mạch 2, 3, 4 | Mạch 4 đạt. **Lệch nhẹ** ở mạch 2 và 3: câu kiểm tra (`2-04`, `3-05`) đứng giữa mạch, nửa sau (`2-05` … `2-08`; `3-06` … `3-08`) không có câu kiểm tra. Với mạch 2, bảng so sánh `2-08` đóng vai kết; với mạch 3, đuôi là định nghĩa mới. |
| Tính chất sinh ra thuật toán | `5-01` | Đạt |
| Ý tưởng kèm một cập nhật tính tay | `5-02`, `5-03` | Đạt |
| Listing đủ bước, chia hàm con | `5-05` | Đạt (14 và 13 dòng) |
| Chạy tay hiện dần ngay sau listing | `5-06` | Đạt |
| Điểm cài đặt (trang "Cài đặt" của bài khái niệm) | `5-07` | Đạt |
| Đánh giá: điểm dừng, chệch–phương sai, chi phí, hội tụ | `5-08`, `5-09` | Đạt về cấu trúc; nội dung còn Đ-5 |
| "Câu hỏi:" và "Bài tập: …" mạch 5 | `5-10`, `5-11` | Đạt |
| Cải tiến mở bằng giới hạn cụ thể | `6-01` | Đạt, có số và hình; thiếu cơ chế "mãi" (Đ-4) |
| Vòng rút gọn: ý tưởng, dòng đổi tô, một bước chạy tay, đánh giá | `6-03` … `6-07` | Đạt. Lượt chạy tay chỉ đi qua nhánh "không thăm dò" của dòng đổi 2; nhánh bỏ qua có ở `6-04` và `6-11`. Luật cho phép như vậy. |
| "Câu hỏi:", bài tập, bài tổng hợp có lời giải | `6-08` … `6-11` | Đạt |
| Tổng kết: sơ đồ neo, bảng (quy tắc cập nhật, dữ liệu, bảo đảm, giới hạn), câu hỏi khái niệm và vận dụng | mạch 7 | **Lệch:** bảng `7-02` có cột "Quy tắc chọn" thay cho cột "quy tắc cập nhật" mà luật cố định (TB32) đòi (Đ-10). Câu vận dụng 3 không có chỗ dựa trên mặt trang (Đ-1). |

Các chỗ lệch được tính vào **Mạch dẫn dắt**.

---

## 5. Điểm trừ và đề xuất

### Hiểu trực quan thuật toán; Cân bằng trực giác–chứng minh

- **Đ-1. `L01-6-07`, `L01-5-09`, `L01-7-04`** [Cân bằng trực giác–chứng minh; Hiểu trực quan; Mạch dẫn dắt]: "bước học giảm dần" không có lý do trên mặt trang. Bảng "Nếu thiếu" bị chuyển vào ghi chú diễn giả, trái luật cố định. Câu tự kiểm tra 3 không trả lời được từ trang chiếu.
  - *Phương án A, giữ ≤ 40:* ở `6-07`, đổi dòng Trực quan thành "**Trực quan.** Bước học giảm dần: dao động từng ván tắt dần." (≈ 12, trang ≈ 40). Ba giả thiết kia đã có chỗ dựa ở `1-08`, `6-01`, `6-04`.
  - *Phương án B, dùng trần 50 của trang "Hội tụ: …":* đưa bảng `Giả thiết | Nếu thiếu` trở lại, mỗi ô ≤ 5 chữ:
    - O cố định | đích di chuyển
    - $\varepsilon>0$ | ô 9 không được thử
    - bước học giảm dần | dao động mãi
    - bỏ qua sau thăm dò | lệch về nước thăm dò

    Rút dòng "Bảo đảm:" thành "**Bảo đảm:** đủ bốn giả thiết dưới, $V$ tới xác suất thắng khi X chơi tốt nhất." và bỏ dòng Trực quan, vì cột "Nếu thiếu" đã là trực giác cho từng giả thiết. Tổng ≈ 49/50. Xem Câu hỏi cho tác giả 1.
  - Ở `5-09`, đổi "Bước học dưới 1 giữ lại một phần giá trị cũ." thành "Bước học dưới 1: bớt dao động, vẫn theo kịp O đổi dần." (≈ 13, trang ≈ 40). Khi đó câu 3 của `7-04` có chỗ dựa. Sự trái chiều "cố định thì theo kịp, giảm dần thì hội tụ" trở thành chính điều câu hỏi kiểm tra.
  - Theo phương án nào thì cũng xóa bảng "Nếu thiếu" khỏi ghi chú diễn giả, trừ khi phương án B đưa nó lên mặt trang.
- **Đ-2. `L01-6-04`** [Hiểu trực quan; Trực quan hóa]: thay dòng "Ván hòa do X 9, không do nước 4." bằng "Từ $q$, X chơi tốt nhất thì thắng." (≈ 9, trang vẫn ≈ 29/30, ≤ 4 ký hiệu nội dòng). Khi đó ba dòng thành một chuỗi: X 9 là nước thăm dò → mục tiêu đo ván khi X chơi tốt nhất → từ $q$ chơi tốt nhất thì thắng, nên dời về sau X 9 sẽ đánh giá sai nước 4. Trong hình H9, đặt nhãn "thắng ngay" (≤ 5 âm tiết, không số) dưới bàn "X thắng" để thấy vì sao X 6 là nước tham lam. Cách này hợp với quyết định 11 (không số). Giữ "→ O 6 → hòa" nếu muốn hình khớp Bài tập 01.9, vì dòng chữ mới không còn dựa vào kết quả hòa.
- **Đ-3. `L01-5-04`** [Liên kết ví dụ–toán; Hiểu trực quan]:
  - Viết đủ nhãn (3) trong công thức hiển thị: $\underbrace{\big[\underbrace{\tB{V(\tilde s')}}_{(3)}-\tC{V(\tilde s)}\big]}_{(4)}$.
  - Đổi dòng thay số thành "Ván thua, mục tiêu 0: $0{,}5+0{,}5\,(0-0{,}5)=0{,}25$." (+3, trang ≈ 40/40). Sinh viên khi đó nối được số 0 với nhãn (3) và với dòng "mục tiêu: 0+0" ở `5-03`.
- **Đ-4. `L01-6-01`** [Hiểu trực quan; Mạch dẫn dắt]: đổi dòng 2 thành "Ô 9 chưa thử, vẫn 0,5, và đứng cuối khi phá hòa." (≈ 12, trang ≈ 28/30). "Thắng chắc" đã đọc được từ vạch của hình H7. Sửa luôn lý do ở storyboard: câu bị bỏ khỏi ghi chú diễn giả nói về số hiệu ô 9, không mâu thuẫn với $V(\tilde s_4)=0{,}75$.
- **Đ-5. `L01-5-08`** [Cân bằng trực giác–chứng minh]:
  - "**Nhận xét.** Các lần dời lên, xuống triệt tiêu khi $V$ bằng trung bình mục tiêu." (≈ 16; dòng lý do của điểm dừng, theo ghi chú §5.4.)
  - "**Lưu ý:** mục tiêu $V(\tilde s')$ có thể còn 0,5 khởi tạo: chệch." (≈ 11; con số lấy từ thuật toán, không từ lời giải bài tập, nên hợp quyết định 10.)
  - Trang ≈ 37/40.

### Mạch dẫn dắt

- **Đ-10. `L01-7-02`** [Mạch dẫn dắt; lệch TB32]: cột "Quy tắc chọn" thay cho "quy tắc cập nhật". Đề xuất, khoảng 60 chữ trong ô, cần đo lại:

  | Phương pháp | Cập nhật | Dữ liệu | Bảo đảm | Giới hạn |
  |---|---|---|---|---|
  | phân tích một bước | tính (4.1) từ mô hình | luật, cách chơi O | tối ưu | cần biết O |
  | TD, tham lam | dời về $V$ kế tiếp | ván đã chơi | không có | bỏ sót nước tốt |
  | TD, ε-tham lam | bỏ sau thăm dò | ván đã chơi | hội tụ, bốn giả thiết | bảng quá lớn |

  Quy tắc chọn nước vẫn đọc được từ tên hàng ("tham lam", "ε-tham lam"). Nếu vượt 60, rút "luật, cách chơi O" thành "luật và O".
- **`L01-3-00`** [Mạch dẫn dắt, nhẹ]: dòng dẫn thêm vế "…, và cho phát biểu đầy đủ của bài toán." (≈ 22 ≤ 25). Như vậy `3-07`, `3-08` có lý do ngay từ trang mở mạch. Đây là đề xuất lần trước, mới làm được một nửa.
- **`storyboard-chung.md`, bảng ánh xạ NT-RL-14, dòng 10** [nhẹ]: `L01-5-10` là trang "Câu hỏi:", không phải bài tập. Ghi "câu hỏi `L01-5-10`, `L01-6-08`; bài tập `L01-5-11`, `L01-6-09`". Câu "Robot … chỉ xuất hiện một dòng kết quả" ở khung lý thuyết chung đã cũ: nay robot có hai hình (`2-05`, `2-06`) và một dòng ở `3-04`.

### Trực quan hóa

- **Đ-9. `L01-5-03`** [Trực quan hóa]: ô "sau X 1" của hình bốn bàn ghi "0,5 → 0,25" và hiện cùng fragment với dòng giá trị mới, như cách `5-06` làm. Ba ô kia ghi 0,5 ngay từ đầu. Ghi việc này vào mục 10.2.
- **Đ-7. `L01-3-08`** [Trực quan hóa; Liên kết ví dụ–toán]:
  - Chữ: "O chọn ô theo quy tắc cố định $\sigma(\cdot\mid\tilde s)$; X không biết $\sigma$, dù trong bài $\sigma$ là chọn đều." (≈ +7, trang ≈ 30/30, 4 ký hiệu nội dòng).
  - Hình H16: thêm "thưởng 1" trên nhánh "X thắng" và "thưởng 0" trên hai nhánh kia. Trang tên là "luật một bước", mà luật gồm cả phần thưởng lẫn thế cờ kế tiếp. Nhánh "X thắng" vẽ tách ra trước mũi tên "O chọn đều", vì nhánh này không đi qua nước của O.
- **`L01-6-05`** [Trực quan hóa, nhẹ]: tiêu đề hàm CHỌN-NƯỚC-ε-THAM-LAM ở cột 2 thêm "▷ mới", tô như dòng đổi. Cả cột là phần mới so với Thuật toán 01.20.

### Liên kết ví dụ–toán; Hiểu trực quan

- **Đ-6. `L01-4-10`** [Liên kết ví dụ–toán]: thêm dòng "Theo $\hat\sigma$, O không đi ô 9." (≈ 8, trang ≈ 36/40). Lý do đường 7–8–9 không thành khi đó có trên mặt trang. Bỏ ý này khỏi ghi chú diễn giả.
- **`L01-6-06`** [Hiểu trực quan; luật ghi chú diễn giả]: ô kết quả hàng 1 thành "ô 9, thăm dò; chưa có cặp trước" (≈ +2, trang ≈ 40/40). Bỏ ý này khỏi ghi chú diễn giả.
- **`L01-5-01`** [Liên kết ví dụ–toán, tinh chỉnh]: $\tilde s_a$ dùng chỉ số $a$ trước khi trang nào nói đó là "thế cờ sau khi X đánh ô $a$". Listing `5-05` nói điều này, và hình `5-03` ghi "sau X 1". Nếu đo còn chỗ, đặt "(sau X đánh ô $a$)" sau $\tilde s_a$; nếu không, giữ nguyên, vì chỗ này đoán được.

### Từ lý thuyết đến thuật toán

- **Đ-8. `L01-5-07`** [nhẹ]: "Cố định phá hòa và hạt giống ngẫu nhiên của O." (+4, ≈ 33/40). "Hạt giống" đứng một mình là thuật ngữ chưa định nghĩa, và Thuật toán 01.20 chỉ có ngẫu nhiên ở nước của O.
- Số 0,5 khởi tạo ("còn lại 0,5") là lựa chọn thiết kế không gắn với tính chất nào. Nếu còn chỗ ở `5-01`, viết "còn lại 0,5: chưa có dữ liệu". Đây là tinh chỉnh, không phải điểm trừ.

---

## 6. Kiểm luật (phải sửa, không tính điểm riêng)

- **Ghi chú diễn giả mang ý mà mặt trang thiếu.** Storyboard tự ghi các chỗ sau:
  - `L01-6-07`: bảng "Nếu thiếu".
  - `L01-6-06`: "chưa có cặp trước".
  - `L01-4-10`: "đe dọa 7–8–9 biến mất".

  Các đề xuất Đ-1, Đ-6 và mục `6-06` ở trên đưa những ý này lên mặt trang hoặc bỏ chúng khỏi ghi chú.
- **Hình còn chờ vẽ hoặc sửa:** H11, H14–H18 (mục 10.1) và 14 hình ở mục 10.2. Một số kết luận ở mục Kể lại dựa vào các sửa đổi này: lá "X không thắng" ở `1-07`, số 1 và màu ở `5-02`, nhãn "X chọn" ở `6-01`. Cần chạy lại `deck_lint.py` trên hình thật trước khi dựng deck.
- **Tiêu đề lệch giữa trang và bảng mục 11:** `L01-1-07` ("cây trò chơi cho mỗi nước một con số" với "cây trò chơi từ $p$") và `L01-2-07`. Đồng bộ lại.
- **Nhãn "Câu hỏi:" ở trang bài tập** (`5-11`, `6-09`, `6-10`) làm mạch 5, 6 có hai hộp "Câu hỏi:". Storyboard lại ghi "mỗi mạch đúng một câu hỏi" (quyết định 4 của bản sửa 3). Nhãn này nằm trong danh sách được phép, nên chỉ cần ghi rõ quy ước: câu hỏi nhanh là trang `cau-hoi`, còn trang bài tập dùng nhãn cho đề.

---

## 7. Câu hỏi cho tác giả

1. **Trần 50 của trang "Hội tụ: …" (`L01-6-07`).** Luật cố định cho trần 50, nhưng `deck_lint.py` chưa biết trần này (quyết định 13 giữ ≤ 40). Tác giả có chấp nhận lint báo trên trang này để dùng phương án B của Đ-1 không? Nếu không, phương án A nằm trong 40.
2. **Quyết định 11 (không số trong hình `L01-6-04`).** Đ-2 chỉ dùng chữ ("thắng ngay"). Nếu tác giả cho phép ghi "1" và "0,5" dưới hai bàn, lý do "X 9 là nước thăm dò" sẽ đọc được trực tiếp từ hình.
3. **Cột bảng `L01-7-02`.** Quyết định 14 đặt cột "Quy tắc chọn", còn luật cố định (TB32) ghi "quy tắc cập nhật". Đ-10 theo luật cố định. Tác giả xác nhận dùng cột nào?
4. **Dòng "Gợi ý:" của bài tập trong ghi chú diễn giả** (`5-11`, `6-09`, `6-10`, theo NT-RL-10). Gợi ý là một ý không có trên mặt trang, trong khi luật cố định cấm ghi chú diễn giả mang ý mặt trang thiếu. Tác giả có coi "Gợi ý:" là ngoại lệ không? Mục này không tính vào điểm.

---

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: ý đồ cả bài và lý do từng mạch kể lại được từ trang mở mạch và trạm dừng (kể cả "truyền ngược" ở `L01-5-02`), nhưng mục Kể lại còn chỗ không rút ra được (`L01-6-07`, `L01-6-04`, `L01-7-04`) nên chưa được 9. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: lỗi $q$ ở `L01-6-06` đã hết và "$1+0$" đã gắn với (4.1), nhưng lý do bỏ qua ở `L01-6-04` còn dựa vào kết quả hòa, và cơ chế "bỏ qua mãi" ở `L01-6-01` vắng. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: trình tự NT-RL-14 của mạch 5–6 nay đủ (có trang cài đặt, có phương sai), còn lệch ở bảng Tổng kết `L01-7-02`, bảng "Nếu thiếu" ở `L01-6-07` bị lùi khỏi mặt trang, và đuôi mạch 3 không có câu kiểm tra. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: mọi quá trình chính của mạch 2–6 có hình mang ý (H4–H18), còn hình `L01-5-03` hiện kết quả trước đường tính, H16 thiếu phần thưởng, H9 cần chữ ở chỗ khác để biết vì sao X 9 là nước thăm dò. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: (4.1), (4.2) và công thức ε-tham lam nay có đủ nghĩa từng số hạng và dòng thay số, nhưng (5.1) ở `L01-5-04` thiếu nhãn (3) trong công thức và thay số trên trường hợp không có $\tilde s'$, nên ý 3 chưa đầy đủ. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: Mệnh đề 01.9, 01.14, (4.1), (4.2) có trực giác trên ví dụ và dòng chứng minh, còn điểm dừng `L01-5-08` thiếu lý do và giả thiết "bước học giảm dần" ở `L01-6-07` thiếu trực giác. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng của hai listing gắn với một tính chất hay mục tiêu con đã nêu (thế cờ sau nước đi, (4.1) qua khởi tạo, nước tham lam và phá hòa, (5.1), mục tiêu 0, định nghĩa thăm dò, quy tắc bỏ qua); các góp ý còn lại chỉ là tinh chỉnh. |
