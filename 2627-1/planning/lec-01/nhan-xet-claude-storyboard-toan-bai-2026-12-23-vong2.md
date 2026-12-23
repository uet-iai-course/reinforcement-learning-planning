# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 71 trang (L01-1-10, L01-1-03, L01-1-05, L01-2-01, L01-2-06, L01-3-07, L01-3-08, L01-2-07, L01-2-08, L01-3-01, L01-3-06, L01-4-01, L01-4-12, L01-5-01, L01-5-10, L01-6-10, L01-6-11, L01-6-01, L01-1-06, L01-1-08, L01-1-09, L01-5-04, L01-5-05, L01-5-06, L01-5-07, L01-5-08, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-5-09, L01-6-08, L01-6-09, L01-3-02, L01-3-03, L01-4-06, L01-4-07, L01-5-03, L01-1-02, L01-4-05, L01-2-02, L01-2-05, L01-4-02, L01-4-03, L01-4-04, L01-7-03, L01-4-09, L01-4-11, L01-2-04, L01-1-01, L01-2-00, L01-3-00, L01-4-00, L01-5-00, L01-6-00, L01-7-00, L01-1-04, L01-1-07, L01-2-03, L01-3-04, L01-3-05, L01-4-08, L01-4-10, L01-5-02, L01-7-01, L01-7-02, L01-7-04, L01-7-05, L01-7-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-toan-bai-2026-12-23-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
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

**Luật cố định của học phần (không đề xuất trái các luật này; điểm trừ chỉ sửa được bằng cách trái luật thì không tính, ghi riêng thành câu hỏi cho tác giả)**

Học phần Học tăng cường (rl-plan) có các luật cố định sau (tác giả đã duyệt; `rl-plan/NGUYEN-TAC-HOC-PHAN.md`). Không đề xuất trái các luật này. Một điểm trừ chỉ sửa được bằng cách trái một luật dưới đây thì không tính vào điểm, chỉ ghi ở mục riêng "Câu hỏi cho tác giả".

Trần và mật độ
- Phần giảng tối đa 72 trang cho 120 phút; mạch "Phụ lục" (chứng minh dài) sau trang "Tài liệu tham khảo" không tính; tối đa 8 mạch kể cả mở đầu và "Tổng kết". Không đề xuất thêm trang khi deck đã ở trần; đề xuất thêm thì kèm trang được gộp hay bỏ.
- Số âm tiết mỗi trang (chữ ngoài KaTeX, mỗi công thức nội dòng tính 1, nhãn hình dài hơn 5 âm tiết tính đủ; tiêu đề, công thức hiển thị, ghi chú diễn giả không tính): trang nội dung nhắm 30, trần 40; trang có hình nhắm 20, trần 30; trang "Tính đúng: …", "Hội tụ: …", "Ý tưởng chứng minh: …" trần 50; trang "Mục tiêu", "Nội dung", "So sánh …", "Bảng tổng kết", "Tổng kết …", "Tài liệu tham khảo" và trang "Bài tập: …" không có lời giải trên mặt trang trần 60 (theo `deck_lint.py`); số trong ô bảng không tính. Chữ trong khối mã giả `<pre>` không tính, giới hạn theo dòng: mỗi thủ tục ≤ 20 dòng, một trang ≤ 2 cột, mỗi cột ≤ 14 dòng.
- Mỗi trang: ≤ 2 công thức hiển thị, ≤ 4 ký hiệu nội dòng, ≤ 4 mục danh sách, ≤ 1 phần tử mới (ký hiệu, khái niệm hoặc phép biến đổi). Không thu nhỏ chữ, không thay chữ bằng ký hiệu để vừa trần.
- Ghi chú bài giảng: phần chính ≤ 16 000 từ; mục "Đọc thêm" thu gọn ≤ khoảng 4 000; khối mã không tính.

Trình tự và bố cục (NT-RL-14)
- Mỗi bài toán theo thứ tự: bài toán → ví dụ → ứng dụng thực tế có nguồn → tính chất của bài toán → ý tưởng thuật toán (kèm một cập nhật tính tay) → trang "Thuật toán." với listing đủ bước, chia hàm con có tên → ngay sau là chạy tay hiện dần (fragment) → điểm cần lưu ý khi cài đặt (không đoạn mã trên trang) → đánh giá (điểm bất động và điều kiện hội tụ, độ chệch–phương sai, chi phí) → cải tiến (vòng mới từ ý tưởng) → bài tập.
- Mạch 1 giới thiệu các bài toán trong khung mở đầu (bìa một dòng ≤ 22 âm tiết, tiên quyết và quy ước, mục tiêu, nội dung, vấn đề trung tâm). Mỗi bài toán một mạch "tính chất + thuật toán chính", tiếp theo một mạch "cải tiến"; rồi "Tổng kết"; "Phụ lục" nếu có. Thuật toán chính đi vòng đầy đủ; cải tiến và thuật toán phụ đi vòng rút gọn (ý tưởng, listing hoặc dòng đổi được tô, một bước chạy tay, đánh giá một dòng). Không đòi vòng đầy đủ cho cải tiến.
- Mỗi mạch thuật toán có một "Câu hỏi:" nhanh và, cuối mạch, một trang "Bài tập: …" nêu đề một bài của tệp bài tập (lời giải không trên mặt trang). Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối.
- Một ví dụ chung cho cả bài, một cách tham số hóa (TB25). Không đề xuất thêm ví dụ thứ hai có tính tay đầy đủ; ví dụ khác chỉ còn một dòng kết quả.
- Tổng kết định tính (TB32): không dùng số của ví dụ; sơ đồ neo là chuỗi bài toán → thuật toán chính → cải tiến; bảng phương pháp (quy tắc cập nhật, dữ liệu dùng, bảo đảm, giới hạn); câu hỏi tự kiểm tra khái niệm và vận dụng.
- Không ghi "Bước 1", "Bước 2" trên mặt trang. Mã trang (`data-slide-id`) và mã nội bộ không lên mặt trang.

Văn phong
- Tiếng Việt chủ đạo; tên tiếng Anh trong ngoặc ở lần đầu; giữ tiếng Anh cho: Monte Carlo, Q-learning, Sarsa, TD, REINFORCE, DQN, TRPO, PPO, GAE, MCTS, UCT, UCB, Dyna-Q, MDP, actor–critic, actor, critic, bootstrap, và chữ viết tắt chuẩn.
- Thuật ngữ học thuật đã định nghĩa được gọi đúng tên, không thay bằng khẩu ngữ; không "chúng ta" trên mặt trang; không câu hỏi tu từ; nhãn chỉ trong danh sách được phép (Định nghĩa., Định lý., Mệnh đề., Bổ đề., Hệ quả., Nhận xét., Thuật toán., Chứng minh., Trực quan., Ví dụ., Ý tưởng chứng minh.; Ý nghĩa:, Diễn giải:, Lưu ý:, Nhắc lại:, Ký hiệu:, Giả thiết:, Kết luận:, Bảo đảm:, Đầu vào:, Đầu ra:, Câu hỏi:, Gợi ý:, Lời giải:, Cách khác:, Dạng khác:).
- Ghi chú diễn giả không chứa ý mà mặt trang thiếu, nhưng người chấm không đọc ghi chú diễn giả.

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
# Nhận xét storyboard Bài 01, bản sửa 1: kế hoạch chung (`storyboard-chung.md`)

Bản được nhận xét có 71 trang, 7 mạch, đối chiếu với `ghi-chu.md` (§5–§6) và báo cáo lần trước (`nhan-xet-truoc.md`). Mục kể lại chỉ dùng "Mặt trang" và mô tả hình. Ghi chú diễn giả không được dùng.

---

## 1. Kể lại như sinh viên

### 1.1 Ý đồ của phần này

"Người chơi X trong Tic-tac-toe phải học chọn nước tốt. X không biết O chơi ra sao và chỉ biết thắng thua khi hết ván. Cây trò chơi từ thế cờ $p$ cho xác suất thắng $\tfrac23,\tfrac13,\tfrac23,1$ nếu giả sử O chọn đều. Nhưng nếu O luôn thắng khi được thì X 1 thua chắc, mà O lại có thể đổi cách chơi. Vì vậy X phải học từ chính các ván đã chơi, như TD-Gammon, DQN, AlphaGo hay InstructGPT học từ một con số đánh giá. Bài viết ván thành dãy tương tác và đo kết quả bằng lợi tức. Sau đó bài định nghĩa giá trị và cho thấy tính giá trị bằng phân tích một bước cần mô hình của O. Từ đó bài dựng một bảng $V$ học bằng sai phân thời gian, không cần O, rồi thêm thăm dò để ô 9 không bị bỏ sót."

Phần này kể được trọn từ mặt trang. Lý do mở mạch 2 và mạch 4 nay có ở dòng dẫn (`L01-2-00`, `L01-4-00`). Bảng ứng dụng có nguồn (`L01-1-09`).

**Không rút ra được từ trang chiếu:** câu hỏi trung tâm hỏi "thắng thua chỉ biết ở cuối ván". Không trang nào nói kết quả cuối ván đi ngược về các nước đầu bằng cách nào: mỗi lần dời chuyển nó lùi một nước. Ý này nằm giữa `L01-5-02` và `L01-7-02`, nhưng chưa có câu nào trên mặt trang.

### 1.2 Các phương pháp và thuật toán

**(a) Phân tích một bước trên cây có giá trị ở lá (mốc so sánh, có mô hình)**
- *Ý tưởng:* giá trị của một nước là phần thưởng ngay cộng trung bình giá trị của các thế cờ O có thể để lại.
- *Các bước:*
  - Ở $p$, xét từng ô trống của X.
  - Liệt kê ba nước trả lời của O, mỗi nước một phần ba.
  - Ghi ở lá 1 nếu sau đó X thắng (X đi tiếp, thắng ngay nếu được), ghi 0 nếu không.
  - Cộng phần thưởng ngay (0) với trung bình ba lá, rồi chọn nước lớn nhất: ô 9.
  - Trung bình bốn số theo xác suất chọn nước cho giá trị của $p$: $\tfrac23$.
- *Vì sao giải được:* cho đúng xác suất thắng khi biết $\sigma$.
- *Giới hạn:* mô hình sai $\hat\sigma$ chọn ô 1 (thắng $\tfrac23$ thay vì 1). Không có $\sigma$ thì không tính được (`L01-4-12`).
- *Không rút ra được từ trang chiếu:*
  - `L01-4-05`: lá "X 4 → O 6" bằng 0, nhưng theo H5 lá này không mang nhãn "O thắng". Sinh viên không biết vì sao nó bằng 0: X không còn nước thắng ngay, đánh ô 1 thì thua, đánh ô 9 thì hòa.
  - `L01-4-06`: mặt trang không nói kỳ vọng lấy theo nước của O. Sinh viên chỉ đoán được từ thừa số $\tfrac13$, trong khi lời giải `L01-4-12` lại dựa đúng vào câu "(4.1) lấy kỳ vọng theo $\sigma$".

**(b) Học giá trị thế cờ bằng sai phân thời gian (Thuật toán 01.20)**
- *Ý tưởng:* X giữ một bảng số cho các thế cờ ngay sau nước của mình. Sau mỗi nước kế tiếp, X dời số của thế cờ trước một phần $\alpha$ về số của thế cờ vừa tới.
- *Các bước:*
  - Bảng bắt đầu rỗng.
  - Mỗi lượt, X lập mọi thế cờ sau nước. Thế cờ gặp lần đầu được ghi 1 nếu X vừa thắng, 0 nếu bàn đầy, 0,5 trong các trường hợp còn lại.
  - X chọn thế cờ có số lớn nhất; nếu bằng nhau thì chọn ô nhỏ nhất.
  - Nếu ván đã có thế cờ trước, số của nó được dời về số của thế cờ vừa chọn.
  - X thắng hoặc bàn đầy thì dừng.
  - O đi. Nếu O thắng hoặc bàn đầy, thế cờ vừa chọn được dời về 0 và ván dừng. Nếu không, thế cờ vừa chọn được nhớ làm thế cờ trước.
  - Thay số: ván thua X 1, O 9 đưa $V(\tilde s_1)$ từ 0,5 xuống 0,25. Ván thắng X 4, O 1, X 6 đưa $V(\tilde s_4)$ lên 0,75, vì thế cờ X thắng mang số 1.
- *Vì sao giải được:*
  - O chỉ phản ứng với thế cờ sau nước đi, nên con số cần để chọn nước chỉ phụ thuộc thế cờ đó, và X lập được thế cờ đó bằng luật (`L01-5-01`).
  - Kỳ vọng theo mô hình được thay bằng thế cờ thật sự tới tiếp trong ván (`L01-5-02`).
  - Bảng đứng yên khi trung bình mục tiêu bằng chính nó (`L01-5-07`).
- *Khác (a):* không lấy trung bình trên mọi nước của O, chỉ dùng nước O thật sự đánh. Cần nhiều ván, và chỉ sửa các thế cờ đã đi qua.
- *Không rút ra được từ trang chiếu:*
  - `L01-5-01`: dòng "Khởi tạo: X thắng $1+0=1$" cần biết hai số hạng của (4.1). Công thức đó ở `L01-4-06`, cách tám trang, và mặt trang không nhắc lại. Bảng ký hiệu (mục 1) ghi "dòng Nhắc lại bằng lời trong câu dẫn", nhưng dòng đó không có trong mục Mặt trang.
  - `L01-5-04`: dòng Trực quan nói "trung bình có trọng số", nhưng công thức trên trang ở dạng $V+\alpha[\dots]$, nên sinh viên phải tự biến đổi. Ngoặc vuông (sai số $\delta$) không có nhãn. $\delta$ chỉ xuất hiện trong listing và ở `L01-7-03`. Lý do của tên "sai phân thời gian" không có trên trang.
  - `L01-5-07`: ví dụ của "độ chệch" (một ván thua kéo về 0,25 dù xác suất thắng là $\tfrac23$) thật ra là dao động của một ván, vì mục tiêu 0 ở đây là số đúng. Sinh viên sẽ hiểu sai khái niệm chệch.

**(c) Nước ε-tham lam (Thuật toán 01.23)**
- *Ý tưởng:* phần lớn các lần, X đi nước tham lam. Với xác suất $\varepsilon$, X chọn đều mọi ô, nên ô 9 cũng được thử. Nước thăm dò không làm mục tiêu cho thế cờ trước nó.
- *Các bước:*
  - Tìm nước tham lam; với xác suất $1-\varepsilon$ thì lấy nó, còn lại chọn đều một ô trống.
  - Nếu số của nước được chọn nhỏ hơn số lớn nhất, đánh dấu là thăm dò.
  - Nước thăm dò thì bỏ lần dời thế cờ trước. Các bước còn lại như (b).
  - Thay số: ở $p$ với $\varepsilon=0{,}2$, ô 4 có xác suất 0,85, mỗi ô kia 0,05. Ván X 9, O 1, X 6 đưa $V(\tilde s_9)$ lên 0,75.
- *Vì sao giải được:* mọi nước có xác suất dương, nên $V(\tilde s_9)$ có dữ liệu. Với bốn giả thiết, bảng tới xác suất thắng tối ưu.
- *Khác (b):* hai dòng đổi và thêm tham số $\varepsilon$.
- *Không rút ra được từ trang chiếu:*
  - **`L01-6-06`, lỗi:** hàng 3 ghi "CHỌN-NƯỚC-ε-THAM-LAM($q$)". Sau X 9, O 1, bàn không phải $q$: X ở ô 3, 5, 9, còn ô 4 và 6, và X 6 thắng bằng hàng 3–6–9 (ghi chú, Ví dụ 01.13). Sinh viên sẽ tưởng ván đi qua $q$ và X thắng bằng hàng 4–5–6.
  - `L01-6-06`: không nói vì sao nước thăm dò đầu ván không bỏ cặp nào (chưa có thế cờ trước). Lý do chỉ có ở ghi chú diễn giả.
  - `L01-6-04`: lý do "ván hòa do X 9" dựa vào một kết quả hình H9 không vẽ (O 6, hòa). Hơn nữa, nếu cập nhật thì mục tiêu là số 0,5 của thế cờ sau X 9, không phải kết quả hòa.
  - `L01-6-03`: ký hiệu $\lvert\mathcal A(s)\rvert$ chưa được định nghĩa trên trang nào. Sinh viên chỉ đoán được từ bốn phần của thanh.

### 1.3 Các công thức chính

| Trang | Công thức | Kể lại từ mặt trang |
|---|---|---|
| `L01-2-04` | $O_0,A_0,R_1,\dots$ | Đủ: thấy, chọn, đánh giá; thay số $p,4,0,q,6,1$. |
| `L01-3-02`, `L01-3-03` | $G_t$, $G_t=R_{t+1}+G_{t+1}$ | Đủ: thưởng kế tiếp cộng phần về sau, $G_T=0$, bảng tính ngược. |
| `L01-4-03` | $v_\pi(h)$ | Gần đủ: lợi tức trung bình khi đi tiếp theo $\pi$. Dòng thay số chỉ có trung bình theo nước của X. Phần ngẫu nhiên của O chưa có mặt. |
| `L01-4-06` | (4.1) | (1) thưởng kế tiếp, (2) giá trị kế tiếp, 0 khi hết lượt; thay số nước 9. **Thiếu:** kỳ vọng lấy theo gì. |
| `L01-4-07` | (4.2) | Đủ: (1) xác suất chọn, (2) vế phải (4.1); $v_{\pi_w}(p)=\tfrac23$. |
| `L01-4-09` | $a^*$ | Định nghĩa đủ. Câu "$a^*$ vẫn là 9" phải tự suy từ bảng `L01-4-05`. |
| `L01-5-04` | (5.1) | (1) giá trị cũ, (2) bước học, (3) mục tiêu gồm phần thưởng. **Thiếu:** ngoặc là sai số $\delta$. Chữ "gồm phần thưởng" chỉ hiểu được nếu đọc được "$1+0$" ở `L01-5-01`. |
| `L01-6-03` | $\Pr(a^*)=1-\varepsilon+\varepsilon/\lvert\mathcal A(s)\rvert$ | (1) tham lam, (2) chọn đều; thanh xác suất 0,85. **Thiếu:** nghĩa của $\lvert\mathcal A(s)\rvert$. |

### 1.4 Chỗ cần sửa trước hết

| Thứ tự | Trang | Thiếu hoặc sai | Sửa ở |
|---|---|---|---|
| 1 | `L01-6-06` | gọi nhầm thế cờ là $q$; không thấy dòng đổi tác động ra sao | Đ-A |
| 2 | `L01-5-07` | ví dụ "chệch" thật ra là phương sai | Đ-B |
| 3 | `L01-5-01` | "$1+0$" không gắn với hai số hạng của (4.1) | Đ-C |
| 4 | `L01-6-04` | lý do bỏ qua dựa vào kết quả hòa không có trên hình | Đ-D |
| 5 | `L01-5-02` | cơ chế kết quả cuối ván về nước đầu | Đ-E |
| 6 | `L01-4-05`, `L01-4-06` | lá X 4 → O 6; kỳ vọng theo nước của O | Đ-F |

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất | Trang | Đã làm | Đánh giá |
|---|---|---|---|
| Đ1: nguồn ứng dụng; ứng dụng đứng trước câu hỏi | `1-09`, `1-10` | có | Tốt. Mạch 1 nay đúng thứ tự bài toán → ví dụ → giới hạn → ứng dụng → câu hỏi. |
| Đ2: dòng dẫn có lý do | `2-00`, `4-00` | có, đúng câu đề xuất | Tốt; nối 1 → 2 và 3 → 4 nay có trên mặt trang. |
| Đ4: cây giá trị | `4-05` | có (H5 cộng bảng `Nước | Tính | Giá trị`) | Tốt. Còn lá X 4 → O 6 không có nhãn. |
| Đ7: lý do dùng thế cờ sau nước đi, khởi tạo $1=1+0$ | `5-01` | có | Lý do dùng thế cờ sau nước đi rõ. "$1+0$" chưa gắn với hai số hạng (Đ-C). |
| Đ8: $R_{t+1}$ trong (5.1); trực quan | `5-04` | một phần | Nhãn "(3) mục tiêu, gồm phần thưởng" tốt. Vế "qua nhiều ván tiến về kỳ vọng" bị bỏ; $\delta$ vẫn không có trên công thức. |
| Đ9: vai của $\tilde s$ trong listing | `5-05` | có | Tốt; chú thích ▷ khớp ghi chú, dòng 963. |
| Đ10: dải bàn chạy tay | `5-06` (H6) | có | Tốt. |
| Đ11: điểm bất động, chệch, chi phí | `5-07`, `5-08` | có, về cấu trúc | Điểm dừng tốt. Ví dụ chệch sai bản chất, thiếu phương sai (Đ-B). |
| Đ12: bài tập cuối mạch 5 | `5-10` | có (01.16) | Tốt. Bài tự chơi chuyển về mạch 6 ở `7-05`. |
| Đ13: biểu đồ cột ghép, bỏ trang | `6-01` (H7) | có | Tốt; giới hạn có số, đọc được ngay trên hình. |
| Đ14: thanh xác suất ε | `6-03` (H8) | có | Tốt; còn $\lvert\mathcal A(s)\rvert$. |
| Đ15: hình quy tắc bỏ qua trên ví dụ chung | `6-04` (H9) | có | Hình đúng hướng. Câu lý do còn mơ hồ (Đ-D). |
| Đ16: chạy tay gặp dòng đổi | `6-06` | phương án A, "không thêm hàng" | Chưa đạt: lượt chạy tay không cho thấy dòng đổi làm gì, và có thêm lỗi nhãn $q$ (Đ-A). |
| Đ17: bảng giả thiết hội tụ | `6-07` | có | Tốt; mỗi giả thiết có hỏng cụ thể. |
| Hình "một bước của ván" | `3-07` (H3) | có | Tốt. |
| `1-08` bỏ "255 168 ván" | `1-08` | có | Tốt; giới hạn nay là "O đổi cách chơi", đúng thứ mạch 5–6 xử lý. |
| `4-09` cũ (đổi mã hóa) | `4-09` | còn một dòng kết quả | Theo TB25, nhưng dòng này lạc chủ đề (Đ-G). |
| Thay số (4.2) | `4-07` | trang riêng | Tốt. |
| Nhãn "Ý tưởng chứng minh." | `4-04` | có | Tốt. |
| Dòng nối sau câu hỏi dự đoán | `2-04`, `3-05` | có | Tốt. |
| Đối số của lời gọi bài tổng hợp | `6-10` | có | Tốt. |
| Mật độ, nhãn, tiếng Anh, ghi chú diễn giả (mục 5 cũ) | nhiều trang | phần lớn | 0 trang vượt trần, nhãn đúng danh sách. Một số ghi chú diễn giả vẫn mang ý mặt trang thiếu (mục 6). |

Nhìn chung, gần hết đề xuất đã được làm, và phần lớn làm tốt: mạch 1 đúng thứ tự, mạch 5–6 có hình cho mọi quá trình chính. Các chỗ chưa đạt tập trung ở bốn trang của thuật toán: `5-01`, `5-07`, `6-04`, `6-06`.

---

## 3. Mạch truyện của cả bài

### 3.1 Thứ tự các mạch

Thứ tự bài toán → tác tử và môi trường → lợi tức → chính sách, giá trị, mô hình → TD → ε-tham lam → tổng kết vẫn hợp lý, và cả bài giữ một ví dụ chung ($p$, $q$, hai ván). Còn hai điểm về nhịp:
- Ba mạch khái niệm có 31 trang, khoảng 54 phút, trước khi có thuật toán. Riêng mạch 4 có 13 trang. Dòng đổi mã hóa ở `L01-4-09` kéo dài thêm mà không phục vụ mạch 5.
- `L01-3-07` và `L01-3-08` (phát biểu bài toán Tic-tac-toe) đứng sau câu kiểm tra của mạch 3. Dòng dẫn của mạch 3 không báo trước hai trang này. Đây là đuôi định nghĩa không có câu kiểm tra riêng. Mức độ nhẹ, vì hình H3 đã làm hai trang này dễ đọc.

### 3.2 Câu hỏi và đầu ra từng mạch, đọc trên mặt trang

| Mạch | Câu hỏi sinh viên thấy | Đầu ra trên mặt trang | Nhận xét |
|---|---|---|---|
| 1 | `1-10` (sau `1-08`, `1-09`) | $\tfrac23,\tfrac13,\tfrac23,1$; X 1 thành 0 khi O đổi | Tốt. |
| 2 | dòng dẫn: viết ván mà không cần biết O | dãy $p,4,0,q,6,1$; bốn khác biệt | Tốt. |
| 3 | `3-01`: nước đầu nhận 0 ở cả hai ván | $G_0=1$ và 0; hệ thức; $\mathbb E[G_0]$ là xác suất thắng | Tốt; đuôi `3-07`, `3-08` (mục 3.1). |
| 4 | dòng dẫn: trước khi đi cần một con số | $v(q)$; (4.1), (4.2); $a^*=9$; cần $\sigma$ | Tốt; `4-12` kết mạnh. |
| 5 | dòng dẫn và `4-12` | 0,25; 0,75; listing; điểm dừng | Thiếu câu "kết quả cuối ván về nước đầu" (Đ-E). |
| 6 | dòng dẫn và `6-01` | 0,85; $V(\tilde s_9)=0{,}75$; bốn giả thiết | Tốt, trừ `6-04`, `6-06`. |
| 7 | nhắc lại câu hỏi trung tâm | kết luận có điều kiện; bảng ba phương pháp | `7-02` nêu hai trong bốn giả thiết (Đ-H). |

### 3.3 Liên kết giữa các mạch

Cả sáu liên kết nay có trên mặt trang:
- 1 → 2 và 3 → 4: qua dòng dẫn mới.
- 2 → 3: qua `2-08`, hàng "trễ".
- 4 → 5: qua `4-12`.
- 5 → 6: qua `5-08`, `5-09` và `6-01`.
- 6 → 7: qua `6-07`.

Chỗ yếu duy nhất là 5 → 7. Câu trả lời ở `7-02` ("dời $V$ về giá trị kế tiếp") chưa nói vì sao cách đó giải được "thắng thua chỉ biết ở cuối ván" (Đ-E).

---

## 4. Kiểm trình tự học phần (NT-RL-14)

| Yêu cầu | Nơi | Kết quả |
|---|---|---|
| Khung mạch 1 (bìa ≤ 22 âm tiết, tiên quyết, mục tiêu, nội dung, vấn đề trung tâm) | `1-01` … `1-04`, `1-10` | Đạt |
| Bài toán → ví dụ → ứng dụng có nguồn | `1-05` … `1-09` | Đạt |
| Mạch khái niệm: vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra | mạch 2, 3, 4 | Đạt phần lớn. Câu dự đoán đứng trước trang vận dụng, có dòng nối. Mạch 3 kết bằng hai trang định nghĩa sau câu kiểm tra (lệch nhẹ). |
| Tính chất sinh ra thuật toán | `5-01` | Đạt; còn chỗ nhắc (4.1) (Đ-C). |
| Ý tưởng kèm một cập nhật tính tay | `5-02`, `5-03` | Đạt |
| Listing đủ bước, chia hàm con | `5-05` | Đạt (14 và 13 dòng) |
| Chạy tay hiện dần ngay sau listing | `5-06` | Đạt |
| **Điểm cần lưu ý khi cài đặt** | — | **Lệch:** không có. Storyboard dẫn GC-RL-20, nhưng luật cố định ghi "thuật toán chính đi vòng đầy đủ" (Đ-I). |
| Đánh giá: điểm bất động, chệch–phương sai, chi phí | `5-07`, `5-08` | **Lệch một phần:** thiếu phương sai, ví dụ chệch sai (Đ-B). |
| "Câu hỏi:" và "Bài tập: …" mạch 5 | `5-09`, `5-10` | Đạt |
| Cải tiến mở bằng giới hạn cụ thể | `6-01` | Đạt, có số và hình. |
| Vòng rút gọn: ý tưởng, dòng đổi tô, một bước chạy tay, đánh giá | `6-03` … `6-07` | **Lệch một phần:** lượt chạy tay không cho thấy dòng đổi thứ hai làm gì, và có lỗi nhãn $q$ (Đ-A). |
| "Câu hỏi:", bài tập, bài tổng hợp có lời giải | `6-08` … `6-11` | Đạt |
| Tổng kết định tính, bảng phương pháp, câu hỏi tự kiểm tra | mạch 7 | Đạt; `7-02` thiếu điều kiện (Đ-H). |

Các chỗ lệch được tính vào **Mạch dẫn dắt**.

---

## 5. Điểm trừ và đề xuất

Số âm tiết dưới đây là ước lượng. Cần đo lại bằng `dem_mat_do.py` sau khi sửa.

### Hiểu trực quan thuật toán

- **Đ-A. `L01-6-06`** [Hiểu trực quan; Mạch dẫn dắt; Liên kết ví dụ–toán]: hàng 3 gọi thế cờ sau X 9, O 1 là $q$, và lượt chạy tay không cho thấy dòng đổi tác động ra sao.
  - Đổi lời gọi hàng 3 thành "CHỌN-NƯỚC-ε-THAM-LAM(sau O 1)". Đổi kết quả thành "X 6, thắng 3–6–9".
  - Hàng 1, ô kết quả: "ô 9, thăm dò, chưa có cặp trước".
  - Hàng CẬP-NHẬT: thêm "X 6 không thăm dò". Như vậy dòng đổi "và không thăm dò" được thấy chạy thật.
  - Bù âm tiết: bỏ dòng dẫn "Sau hai ván," (bảng $V$ đã ở ngay trên), rút "nhánh ε chọn ô 9" thành "ô 9".
  - Sửa luôn câu chuyện mạch 6 và ghi chú diễn giả nếu có nhắc $q$ cho ván này.
- **Đ-C. `L01-5-01`** [Hiểu trực quan; Từ lý thuyết đến thuật toán; Liên kết ví dụ–toán]: "$1+0$" không gắn với "thưởng kế tiếp + giá trị kế tiếp". Cách sửa giữ trần 30:
  - Dòng 1 và 2 gộp: "O chỉ phản ứng với $\tilde s_a$, nên bảng $V(\tilde s_a)$ ước lượng được (4.1)." (≈ 13)
  - "Khởi tạo, X vừa thắng:" (5), rồi công thức hiển thị $V=\underbrace{\tA{1}}_{(1)}+\underbrace{\tB{0}}_{(2)}=1$, chú giải "(1) thưởng · (2) giá trị sau" (≈ 6).
  - "Bàn đầy 0, còn lại 0,5." (≈ 6). Tổng ≈ 30.
  - Màu gạch và xanh dương trùng màu của `L01-4-06`, nên chính màu nhắc lại (4.1) (NT32). Cập nhật bảng màu ở mục 1.
- **Đ-D. `L01-6-04`** [Hiểu trực quan; Trực quan hóa]: lý do bỏ qua chưa dựa vào con số mà thuật toán thật sự dùng.
  - *Hình H9:* ghi "1" dưới bàn sau X 6 và "0,5" dưới bàn sau X 9 (chữ số, không công thức). Thêm "O 6 → hòa" sau bàn X 9.
  - *Chữ, dòng 2:* "Dời về 0,5 sau X 9 sẽ hạ $V(\tilde s_4)$, dù từ $q$ X 6 thắng chắc." (≈ 16 âm tiết, bằng câu cũ; trang vẫn ≈ 28/30, 4 ký hiệu nội dòng.)
- **Đ-E. `L01-5-02`** [Ý đồ của mạch; Hiểu trực quan]: câu trả lời cho "chỉ biết ở cuối ván" chưa có trên mặt trang. Thêm dòng: "Kết quả cuối ván truyền ngược về nước trước qua mỗi lần dời." (≈ 11; trang lên 30/30.) Nếu được, trong H4 tô mũi tên "dời về" của hàng trên cùng màu với số 1 của thế cờ thắng.

### Mạch dẫn dắt

- **Đ-B. `L01-5-07`** [Mạch dẫn dắt; Cân bằng trực giác–chứng minh]: thiếu phương sai, và ví dụ của chệch thực chất là phương sai (mục tiêu 0 ở ván thua là số đúng). Viết lại, giữ trần 40:
  - "**Bảo đảm:** $V$ đứng yên khi trung bình mục tiêu bằng nó, tức (4.1) dưới nước tham lam." (giữ, ≈ 18)
  - "**Lưu ý:** mục tiêu cũng là ước lượng, nên chệch." (≈ 10)
  - "Một ván thua: $V(\tilde s_1)=0{,}25$ dù X thắng $\tfrac23$, do phương sai." (≈ 11)
  - Đổi tiêu đề thành "Đánh giá: điểm dừng, độ chệch và phương sai". Chệch và phương sai đi thành một cặp, như cặp khai thác–thăm dò ở `L01-6-02`.
- **Đ-I. mạch 5** [Mạch dẫn dắt]: thiếu điểm cài đặt của thuật toán chính. Không thêm trang (deck ở 71/72 và còn phương án dự phòng tách listing). Gộp vào `L01-5-08`:
  - Thay dòng "Bảng không quá $3^9=19\,683$ ô, thực tế 2 738 …" (≈ 15) bằng "**Lưu ý:** bảng chỉ ghi thế cờ đã gặp, không quá $3^9$ ô." (≈ 13).
  - Đổi tiêu đề thành "Đánh giá: cài đặt, chi phí và hội tụ".
  - Hai điểm cài đặt khác của ghi chú §5.4, khóa bảng là chuỗi chín ô và phá hòa cố định để lặp lại được, có thể thay dòng $O(1)$ nếu tác giả muốn. Xem Câu hỏi cho tác giả 1.
- **Đ-G. `L01-4-09`** [Mạch dẫn dắt; Liên kết ví dụ–toán]: dòng "Mã hóa $(1,0,-1)$, X chọn đều về sau: … $a^*$ vẫn là 9" đổi cùng lúc hai tham số và không mạch nào dùng tới. Trong khi đó, dòng vận dụng trực tiếp của định nghĩa lại thiếu.
  - Thay bằng "Ở $p$, theo bảng (4.1): $a^*=9$." (≈ 8, bớt khoảng 8 âm tiết.)
  - Kết quả $(1,0,-1)$ đã có ở Ví dụ 01.8 của ghi chú.
- **`L01-3-00`** [Mạch dẫn dắt, nhẹ]: dòng dẫn không báo trước `3-07`, `3-08`.
  - Ví dụ dòng dẫn mới: "Tổng phần thưởng sau một nước phân biệt ván thắng với ván thua, và cho phát biểu đầy đủ của bài toán." (≈ 22, dưới trần 25 của dòng dẫn.)
  - Hoặc thêm vào `p.strand-keys` cụm "bài toán Tic-tac-toe".

### Trực quan hóa

- **`L01-2-05`** [Trực quan hóa]: robot dọn bốn ô được dùng ở `2-05`, `2-06` và `3-05` nhưng không có hình. Sinh viên không biết rác ở ô 4 và robot bắt đầu ở ô 1, nên "sạch ở ô 1, 2, 3" và "$G_0=0{,}7$" không có đường hiểu.
  - Dùng lại `robot-four-cells.svg` (hiện ở danh sách không dùng): dãy bốn ô, rác ở ô 4, robot ở ô 1, nhãn "sạch" dưới ô 1–3 và "bẩn" dưới ô 4.
  - Trang thành trang có hình, trần 30. Bỏ dòng robot (≈ 12) để còn khoảng 24.
  - Đây không phải ví dụ tính tay thứ hai, nên không trái TB25.
- **`L01-4-05`, H5** [Trực quan hóa; Liên kết ví dụ–toán]:
  - Ghi nhãn "X không thắng" (3 âm tiết) cho lá X 4 → O 6.
  - Tô số "0" của cột "Tính" bằng màu gạch ($\tA$) và phần $\tfrac13(\dots)$ bằng màu xanh dương ($\tB$). Sinh viên sẽ thấy ngay đó là hai số hạng của (4.1) ở trang sau. Không tốn âm tiết.
- **`L01-6-03`, H8** [Trực quan hóa; Liên kết ví dụ–toán]: thêm ngoặc dưới đoạn 0,2, nhãn "bốn nước hợp lệ" (4 âm tiết, không tính vì ≤ 5). Hình khi đó cho nghĩa của $\lvert\mathcal A(s)\rvert=4$.
- **`L01-6-06`** [Trực quan hóa, tinh chỉnh]: trang chạy tay của cải tiến không có dải bàn như `5-06`. Sau Đ-A, bảng đủ đọc. Nếu muốn có hình, phải chuyển bảng $V$ thành nhãn số dưới các bàn để giữ trần 30.

### Liên kết ví dụ–toán

- **`L01-4-06`** [Liên kết ví dụ–toán]: đổi dòng Trực quan thành "**Trực quan.** Trung bình theo nước của O, rồi tra giá trị." (+2, trang 40/40). Lời giải `4-12` khi đó dựa vào điều đã có trên mặt trang.
- **`L01-5-04`** [Liên kết ví dụ–toán; Hiểu trực quan]:
  - Thêm nhãn (4) cho ngoặc vuông: "(4) sai số $\delta$".
  - Đổi dòng Trực quan thành "**Trực quan.** $\alpha=0{,}5$: dời nửa đường về mục tiêu." (≈ 9 thay vì 14).
  - Tổng không đổi, khoảng 39/40. $\delta$ của listing và của `7-03` khi đó có chỗ định nghĩa trên mặt trang.
  - Nếu muốn giữ tên "sai phân thời gian", đặt nhãn (4) là "hiệu hai thời điểm" thay vì "sai số $\delta$".

### Cân bằng trực giác–chứng minh

- **`L01-6-07`** [Cân bằng]: trang "Hội tụ: …" có trần 50 theo luật, không phải 40 như storyboard ghi. Trang đang ở 39, còn chỗ cho một dòng.
  - Đề xuất: "**Ý tưởng chứng minh.** Thử mãi mọi nước, lấy trung bình." (≈ 11, lên khoảng 50.)
  - Đồng thời đổi ô "lệch về thăm dò" thành "giá trị của cách chơi có thăm dò" nếu còn chỗ, kiểm CELL6.
- **`L01-4-08`** [Cân bằng, tinh chỉnh; trần 50]: dòng 2 đã dùng kết luận của Mệnh đề 01.14 trước khi dòng 3 nêu nó. Gộp thành: "Kỳ vọng toàn phần theo $s'$; biết $s'$, tương lai chỉ dựa vào $s'$ (Mệnh đề 01.14), nên kỳ vọng của $G_{t+1}$ là $v_\pi(s')$."
- **`L01-4-04`** [Cân bằng, nhẹ]: số "Mệnh đề 01.14" xuất hiện ở `4-08` nhưng không có trên `4-04`. Đặt số vào tiêu đề: "Mệnh đề 01.14: giá trị ghi theo thế cờ" (tiêu đề không tính âm tiết).

### Tổng kết (không thuộc bảy tiêu chí, ghi để sửa)

- **Đ-H. `L01-7-02`**: dòng "Bảo đảm:" chỉ nêu hai trong bốn giả thiết, nên phát biểu sai như đang viết. Thay bằng "**Bảo đảm:** đủ bốn giả thiết của trang hội tụ, bảng tới xác suất thắng tối ưu." (≈ 17, bớt 3). Câu hỏi `7-04` số 2 đã kiểm một trong các giả thiết đó.

---

## 6. Kiểm luật mật độ, nhãn, văn phong (phải sửa, không tính điểm riêng)

- **Ghi chú diễn giả còn mang ý mà mặt trang thiếu:**
  - `L01-4-03` (phản hồi theo luật của môi trường), `L01-4-05` (lý do lá X 4 → O 6), `L01-4-06` (kỳ vọng theo cách chọn của O).
  - `L01-5-04` (lý do của tên sai phân thời gian), `L01-6-03` ("trung bình 20 lần"), `L01-6-06` (chưa có thế cờ trước).
  - Các đề xuất ở mục 5 đưa những ý này lên mặt trang. Riêng "20 lần" ở `L01-6-03` thì xóa khỏi ghi chú diễn giả.
- **Số đếm tự mâu thuẫn:**
  - Luận điểm bìa ghi "12 âm tiết" ở mục 1 và ở `L01-1-01`, "13" ở dòng Số đếm. Đếm đúng là 13, vẫn ≤ 22.
  - `L01-1-02` ghi n = 29 ở trang, 30 ở bảng mục 11.
- **Trần trang "Hội tụ: …", "Ý tưởng chứng minh: …"** là 50 theo luật. Storyboard áp 40 cho `L01-4-08` và `L01-6-07`. Áp chặt hơn không sai luật, nhưng bỏ phí chỗ cho dòng trực giác.
- **Bảng ký hiệu (mục 1)** ghi (4.1) được nhắc tại `L01-5-01` và $\delta$ đặt ở `L01-5-04`. Cả hai không có trong mục Mặt trang. Sửa mặt trang theo Đ-C và mục Liên kết ví dụ–toán, hoặc sửa bảng.
- **Phần tử mới chưa định nghĩa:** $\lvert\mathcal A(s)\rvert$ ở `L01-6-03` (sửa bằng nhãn hình H8).
- **`L01-3-07`, tinh chỉnh câu chữ:** "O chọn đều, theo quy tắc $\sigma(\cdot\mid\tilde s)$ mà X không biết" dễ đọc thành mâu thuẫn. Nên viết: "Trong bài, O chọn đều; X không biết quy tắc $\sigma(\cdot\mid\tilde s)$ này."

---

## 7. Câu hỏi cho tác giả

1. **Trang cài đặt của mạch 5 (GC-RL-20).** Luật cố định ghi "thuật toán chính đi vòng đầy đủ", gồm điểm cài đặt. Storyboard bỏ trang này và dẫn GC-RL-20. Nếu GC-RL-20 là ngoại lệ đã duyệt cho Bài 01, điểm trừ Đ-I được bỏ. Nếu không, đề xuất gộp vào `L01-5-08` (mục 5) vẫn nằm trong luật.
2. **Trang vấn đề trung tâm `L01-1-10`.** Storyboard để câu trả lời từng mạch chỉ ở ghi chú diễn giả, theo ngoại lệ "Opening strand" của `CLAUDE.md`. Luật cố định ghi "ghi chú diễn giả không chứa ý mà mặt trang thiếu". Tác giả xác nhận ngoại lệ này? Mục này không tính vào điểm.
3. **Trần 50** của các trang "Hội tụ: …", "Ý tưởng chứng minh: …". Tác giả có muốn storyboard dùng trần này để thêm dòng ý tưởng chứng minh ở `L01-6-07` không?

---

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: dòng dẫn mạch 2, 4 và thứ tự mạch 1 nay cho thấy lý do của từng mạch từ mặt trang, nhưng cơ chế đưa kết quả cuối ván về các nước đầu (`L01-5-02`, `L01-7-02`) chưa có, và mục Kể lại còn chỗ không rút ra được nên chưa được 9. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: lý do dùng thế cờ sau nước đi và lý do bỏ qua sau thăm dò đã có, nhưng `L01-6-06` gọi nhầm thế cờ là $q$, "$1+0$" ở `L01-5-01` không gắn với (4.1), và lý do ở `L01-6-04` dựa vào kết quả hòa không có trên hình. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước và cả sáu liên kết có trên mặt trang, nhưng còn lệch NT-RL-14 ở thiếu điểm cài đặt, thiếu phương sai (`L01-5-07`), lượt chạy tay của cải tiến không cho thấy dòng đổi (`L01-6-06`), và dòng lạc ở `L01-4-09`. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: mọi quá trình chính của mạch 3–6 có hình mang ý (H3–H9), còn robot ở `L01-2-05` chỉ có chữ, lá X 4 → O 6 của H5 và giá trị hai nhánh của H9 chưa ghi. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức chính có dòng thay số trên ví dụ chung, nhưng ngoặc sai số của (5.1), $\lvert\mathcal A(s)\rvert$ của nước ε-tham lam và phần kỳ vọng theo O của (4.1) chưa có nghĩa trên mặt trang, nên ý 3 chưa đầy đủ. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: Mệnh đề 01.9, 01.14, 01.16 có cả trực giác lẫn ý tưởng chứng minh, nhưng ví dụ "độ chệch" ở `L01-5-07` thật ra là phương sai, và kết quả hội tụ `L01-6-07` chưa có ý tưởng chứng minh dù trang còn chỗ. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi hàm con gắn với một tính chất đã nêu (thế cờ sau nước đi, nước tham lam, (5.1), mục tiêu 0 khi O kết thúc), chỉ còn GIÁ-TRỊ-BAN-ĐẦU gắn với (4.1) qua "$1+0$" mà mặt trang chưa nối. |
