# Nhận xét của Claude CLI (thay Codex): storyboard mạch 1 "Mở đầu", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 12 trang (L01-1-01, L01-1-02, L01-1-07, L01-1-08, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-09, L01-1-10, L01-7-01, L01-2-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach1-2026-12-23-vong2.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 9,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mục "Mặt trang" và hình dự kiến, và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mục "Mặt trang" và hình dự kiến.
Chỗ nào mục "Mặt trang" và hình dự kiến không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Phần chung của storyboard (câu hỏi trung tâm, bảng mạch, danh sách trang) ở `storyboard-chung.md`. Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-1-07). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc xong storyboard, nhận xét trước, phần chung và các mục liên quan của ghi chú. Báo cáo đầy đủ ở dưới.

# Nhận xét storyboard Bài 01, mạch 1 "Mở đầu" (vòng 3, L01-1-01 … L01-1-10)

## Kể lại như sinh viên

Phần này chỉ dựa vào mục "Mặt trang" và hình dự kiến. Hai hình còn ghi "cần vẽ thêm" (H0 ở L01-1-02, H1 ở L01-1-04) được coi như đã vẽ đúng mô tả. Với hình cây ở L01-1-07, tôi đọc theo mô tả trong mục "Mặt trang". Các chi tiết chỉ có ở mục "Lý do" được nêu riêng.

### 1. Ý đồ của phần này

"X chọn từng nước một, nhưng thắng thua chỉ biết khi hết ván, và X không biết O chơi thế nào. Ở thế cờ $p$, xét đường dọa thì thấy X 9 thắng chắc. Cây trò chơi cho mỗi nước một xác suất thắng (⅔, ⅓, ⅔, 1), nhưng chỉ khi giả sử O chọn đều. O đổi sang thắng ngay khi được thì ba số đầu thành 0. Vì vậy X phải học các con số này từ ván đã chơi, như bốn hệ thống thật học từ đánh giá đến sau hành động. Câu hỏi của bài là X học chọn nước tốt bằng cách nào."

Tôi kể lại được trọn ý đồ từ mặt trang. Còn một chỗ yếu, chưa đến mức "không rút ra được":
- **Khó khăn "biết sau" được nêu nhưng ví dụ không cho thấy.** L01-1-05 nói rõ "X chọn từng nước, thắng thua chỉ biết khi hết ván". Nhưng ở L01-1-06 … L01-1-08, khó khăn duy nhất được minh họa bằng số là "không biết O". Mặt trang không nói rằng ở $p$ không nước nào của X thắng ngay, nên giá trị của mỗi nước chỉ lộ ra sau nước của O. Ghi chú có câu "X thắng chắc, dù không nước nào kết thúc ván ngay"; deck bỏ mất câu này.

### 2. Các phương pháp xuất hiện

**a) Lập luận theo đường dọa (L01-1-06)**
- Ý tưởng: xem mỗi nước để lại đường dọa nào cho X và cho O.
- Cách làm: vẽ bốn bàn sau X 1, 4, 6, 9. Trên mỗi bàn ghi ô X dọa và ô O dọa. Nước nào làm O hết ô dọa mà vẫn để X dọa hai ô thì thắng chắc, vì O chỉ chặn được một ô.
- Vì sao giải được: chỉ ra X 9 mà không cần số.
- Bản này đã phân biệt được X 9 với X 6. Hình ghi "O dọa ô 9" dưới bàn X 6, và câu chữ nêu đủ hai điều kiện. Còn một chỗ dùng chữ chưa chính xác: "O hết đường thắng" (xem S3).

**b) Cây trò chơi khi O chọn đều (L01-1-07)**
- Ý tưởng: liệt kê mọi nước trả lời của O, xem X có thắng không, rồi lấy trung bình.
- Cách làm: từ $p$ vẽ bốn nhánh cho bốn nước của X. Dưới mỗi nhánh vẽ ba nước của O, khả năng như nhau. Sau nước của O, X thắng ngay nếu được thì ghi 1, không thì ghi 0. Xác suất của mỗi nước là trung bình ba số ấy.
- Vì sao giải được: mỗi nước có một con số, nên xếp hạng được cả bốn nước. Tiêu đề mới ("cho mỗi nước một con số") nói rõ cây làm được việc mà (a) không làm được.
- Khác (a): (a) chỉ tìm ra nước tốt nhất, còn cây cho số của mọi nước. Cái giá là phải giả sử cách chơi của O.
- Chỗ phải đoán:
  - **Lá X 4 → O 6.** Mục "Mặt trang" ghi nhãn "X không thắng", còn mục "Lý do" ghi "O chặn ô 6 · 0". Theo cả hai cách ghi, sinh viên đều không rút ra được từ trang chiếu vì sao X hết đường (L01-1-07). Nhìn bàn cờ, đường 1–5–9 của X có vẻ vẫn còn. Thật ra chỉ còn ô 1 và ô 9 trống, nên X không thể chiếm cả hai.
  - **Trọng số ⅓ và giá trị nút ⅔, ⅓, ⅔, 1** chỉ có trong mục "Lý do", không có trong mô tả hình ở mục "Mặt trang". Người dựng deck theo mục "Mặt trang" sẽ bỏ sót.
  - Tên cột "O trả lời đều" khác chữ "O chọn đều" trên mặt trang. Đây chỉ là chỗ lệch nhỏ.

**c) Cây khi O thắng ngay khi được (L01-1-08)**
- Sau X 1, 4, 6, O đánh ô 9 và thắng nên số thành 0. Sau X 9 số vẫn là 1. Kể lại được từ bảng cùng nhãn "O dọa ô 9" của L01-1-06.

**d) Học con số từ ván đã chơi (L01-1-08 Kết luận, L01-1-09)**
- Sinh viên nối được thẳng với luận điểm ở bìa và với tiêu đề L01-1-09. Mạch mở đầu không cần nói học bằng cách nào.

### 3. Các công thức xuất hiện

- **$\mathbb E[Z]=\sum_z z\Pr(Z=z)$ (L01-1-02).** Mỗi giá trị nhân với xác suất của nó rồi cộng lại. Chữ $Z$ không còn trùng tên người chơi X.
- **Kỳ vọng toàn phần (L01-1-02, dùng ở L01-1-07).** Tách theo từng giá trị $y$, lấy kỳ vọng trong mỗi trường hợp, rồi cộng theo trọng số $\Pr(Y=y)$. Ở L01-1-07, $Y$ là ô O đánh (nhãn O 4, O 6, O 9 dưới mỗi số hạng) và $\Pr(Y=y)=\tfrac13$. Còn thiếu một bước. **Không rút ra được từ trang chiếu (L01-1-07): $Z$ là gì** ($Z=1$ khi X thắng, $0$ khi không), và vì sao kỳ vọng của $Z$ chính là xác suất thắng. Sinh viên phải tự đoán rằng cột "X thắng" với lá 1/0 chính là $Z$.
- **$\tfrac13\cdot1+\tfrac13\cdot1+\tfrac13\cdot0=\tfrac23$ (L01-1-07).** $\tfrac13$ là xác suất O chọn mỗi ô; 1 và 0 là kết quả ở lá; nhãn dưới cho biết số hạng nào ứng với ô nào; tổng là xác suất thắng của X 1. Kể lại được đủ.

---

## Đề xuất lần trước đã thực hiện đến đâu

| Đề xuất | Đã làm | Mức | Còn lại |
|---|---|---|---|
| S1 · L01-1-07: tiêu đề nêu lý do cần cây | Có, đúng câu đề xuất | Tốt | — |
| S2 · L01-1-05: "X chọn từng nước, …" | Có, trang 40/40 | Tốt | Ví dụ chưa cho thấy "biết sau" (S4) |
| S3 · L01-1-07: "Sau nước O", gọi tên kỳ vọng toàn phần, nhãn ô dưới số hạng | Có đủ ba ý | Tốt | Chưa nói $Z$ là gì (S1) |
| S4 · L01-1-06: câu lý do phân biệt X 9 với X 6 | Có, đúng câu đề xuất | Tốt | Chữ "hết đường thắng" (S3) |
| S5 · L01-1-08: "X học con số" | Có | Tốt | — |
| S6 · L01-1-02: đổi $X$ thành $Z$ | Có | Một phần | Vai trò của $Z$ ngược với ghi chú (S2) |
| T1 · L01-1-09: cột "Đánh giá" | Có | Tốt | — |
| T2 · L01-1-08: giữ nguyên | Giữ | Xong | — |
| H-a · hình cây: ⅓, giá trị nút, nhãn lá có lý do, tô nhánh X 9, hiện dần theo nhánh | ⅓, giá trị nút và nhãn lá chỉ ghi ở "Lý do"; chưa tô X 9; chưa có fragment | Một phần | S1, S5, H-a dưới đây |
| H-b · khung đậm bàn X 9 | Không ghi | Chưa làm | Tinh chỉnh |
| H-c · vẽ H0, H1 | Vẫn "cần vẽ thêm" (vòng thứ ba) | Chưa làm | Phải vẽ trước khi dựng |

Bản này thực hiện đúng và gọn cả sáu góp ý chữ của vòng trước. Phần còn hở chủ yếu nằm ở hình cây và ở chữ $Z$.

---

## Kiểm trình tự (NT-RL-14)

Thứ tự: bìa (01) → tiên quyết và quy ước (02) → mục tiêu (03) → nội dung (04) → bài toán (05) → ví dụ chung $p$, cây trò chơi, giới hạn của cây (06–08) → ứng dụng có nguồn (09) → vấn đề trung tâm (10).

Trình tự khớp khung mở đầu và các bước 1–3 của NT-RL-14. Mạch này không có thuật toán, nên không đòi "Câu hỏi:" hay "Bài tập: …". "Câu hỏi:" ở L01-1-08 là phần thêm và hợp lý. **Không có chỗ lệch trình tự nào để trừ ở "Mạch dẫn dắt".** Các chỗ chuyển 06 → 07 (nhờ tiêu đề mới), 08 → 09 (nhờ kết luận "X học con số") và 09 → 10 đều đã có lý do.

---

## Góp ý theo trang

### Cần sửa trước

**S1. L01-1-07: nói $Z$ là gì trên trang (Liên kết ví dụ–toán, Hiểu trực quan thuật toán).**
- Tên cột cuối của hình đổi từ "X thắng" thành "$Z=1$: X thắng". Nhãn này có 4 âm tiết, nên không tính.
- Vế trái dòng hiển thị thêm $\mathbb E[Z]$: $$\mathbb E[Z]=\underbrace{\tfrac13\cdot1}_{\mathrm O\,4}+\underbrace{\tfrac13\cdot1}_{\mathrm O\,6}+\underbrace{\tfrac13\cdot0}_{\mathrm O\,9}=\tfrac23$$ Công thức hiển thị không tính âm tiết, nên trang vẫn 28/30.
- Không nên thêm "$Z=1$ khi X thắng" vào dòng chữ, vì trang sẽ có 5 ký hiệu nội dòng, vượt trần 4.
- Khi đó sinh viên ghép được từng phần của kỳ vọng toàn phần ở L01-1-02 với cây: $\Pr(Y=y)$ là ⅓, $\mathbb E[Z\mid Y=y]$ là 1 hoặc 0, và $\mathbb E[Z]$ là xác suất thắng.

**S2. L01-1-02: vai trò của $Z$ ngược với ghi chú (Liên kết ví dụ–toán).**
- Deck dùng $Z$ cho biến lấy kỳ vọng và $Y$ cho biến điều kiện.
- Ghi chú dùng $Z$ cho biến điều kiện: câu ôn nhanh 2 ("với $Z$ là số hộp") và lập luận Mệnh đề 01.16 ("kỳ vọng toàn phần với $Z=S_{t+1}$"; lấy trung bình theo hành động thì "với $Z=A_t$").
- Sinh viên đọc ghi chú sau buổi học sẽ gặp $Z$ với nghĩa ngược lại. Đến mạch 4, chỗ lẫn này có thể lặp lại nếu deck nhắc kỳ vọng toàn phần cho (4.1).
- Đề xuất: deck viết $\mathbb E[W]=\sum_z\Pr(Z=z)\,\mathbb E[W\mid Z=z]$, để $Z$ là biến điều kiện như ghi chú. Ghi chú chỉ cần đổi $X$ thành $W$ ở mục tiên quyết. Ở L01-1-07, tên cột thành "$W=1$: X thắng".
- Nếu giữ chữ của bản hiện tại, cần kiểm tra lại mọi chỗ dùng kỳ vọng toàn phần ở mạch 4 và ghi vào 13.6.

**S3. L01-1-07: lá X 4 → O 6, thống nhất nhãn và nêu đúng lý do (Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh).**
- Hai mục của cùng một trang đang mâu thuẫn: "X không thắng" (mục "Mặt trang") và "O chặn ô 6 · 0" (mục "Lý do").
- Nên ghi "X hết đường thắng · 0" (5 âm tiết, không tính), đúng chữ ghi chú dùng ("sau O 6 X hết đường thắng").
- "O chặn ô 6" chỉ giải thích đường 4–5–6. Sinh viên vẫn thấy đường 1–5–9 còn mở, trong khi thực ra chỉ còn ô 1, ô 9 và X không chiếm được cả hai.
- Nếu nút tầng hai được vẽ thành bàn cờ nhỏ, hai ô trống 1, 9 tự hiện ra và nhãn càng dễ hiểu.

**S4. L01-1-06 (hình): cho thấy "biết sau" trên ví dụ chung (Ý đồ của mạch).**
- Trong hình, dưới bàn $p$ thêm nhãn "X chưa thắng ngay" (5 âm tiết, không tính).
- Bốn mũi tên khi đó cho thấy giá trị mỗi nước chỉ rõ sau nước của O. Đây là khó khăn thứ hai của câu hỏi trung tâm, hiện chỉ được phát biểu ở L01-1-05.
- Số đếm không đổi (27 + 1).

### Tinh chỉnh

**S5. L01-1-07: chuyển mô tả hình về mục "Mặt trang" (Trực quan hóa).** Trọng số ⅓ trên cạnh, giá trị nút ⅔, ⅓, ⅔, 1, nhánh X 9 tô đậm và nhãn lá (S3) phải nằm trong dòng "hình:" của mục "Mặt trang". Mục "Lý do" không phải đặc tả để dựng. Thêm vào mục "Dữ liệu": hiện dần theo nhánh, nhánh X 1 cùng fragment với dòng hiển thị. Đổi tên cột "O trả lời đều" thành "O chọn đều" cho khớp chữ trên trang.

**S6. L01-1-06: "O hết đường thắng" → "O hết ô dọa" (Cân bằng trực giác–chứng minh).**
- Sau X 9, đường 1–4–7 của O vẫn còn hai ô trống, nên câu "hết đường thắng" dễ bị bắt bẻ.
- "Hết ô dọa" khớp nhãn "O dọa ô 9" của ba bàn kia.
- Câu mới: "Sau X 9, O hết ô dọa, X dọa ô 1, 6, O chặn được một." (15 âm tiết, trang 27/30). Sửa cả nhãn trong hình.

**S7. L01-1-10: thống nhất chữ với L01-1-05 và L01-1-08 (Mạch dẫn dắt).**
- Câu mới: "Không biết O, thắng thua chỉ biết khi hết ván, X học chọn nước tốt thế nào?" (17 âm tiết, vẫn ≤ 20 như mục 1 tự đặt).
- "Không biết O" khớp L01-1-05 và L01-1-08. "Khi hết ván" khớp L01-1-05; bản hiện tại viết "ở cuối ván".
- Sửa đồng bộ mục 1 của `storyboard-chung.md` và trang L01-7-01.

**S8. L01-1-04: ghi rõ chữ trên sáu khối của H1 (Mạch dẫn dắt).**
- Storyboard chỉ ghi "sáu khối chỉ có chữ", không ghi chữ gì.
- Nếu lấy theo hình của ghi chú, khối 1 là "quyết định tuần tự", một thuật ngữ không xuất hiện trên mặt trang nào của mạch 1.
- Nên đặt tên khối theo tên mạch hoặc theo tiêu đề L01-1-05 ("chọn nước"), và ghi tên sáu khối vào mô tả hình.

**S9. L01-1-09.** Không đổi gì: trang đã ở trần 40, tiêu đề mang câu khẳng định, nguồn đủ.

---

## Hình đề xuất

**H-a. `cay-tro-choi-p-slide.svg` (L01-1-07)**
- Gốc là $p$. Bốn cạnh "X 1", "X 4", "X 6", "X 9" đi xuống bốn nút mang giá trị ⅔, ⅓, ⅔, 1.
- Từ mỗi nút, ba cạnh ghi "⅓" đi xuống ba nút "O 1/4/6/9" theo ô còn trống.
- Lá ghi "X thắng · 1", "O thắng · 0" (ba lá O 9) và "X hết đường thắng · 0" (lá X 4 → O 6).
- Cột ghi "nước X", "O chọn đều", "sau nước của O", "$Z=1$: X thắng" (hoặc $W$ theo S2).
- Nhánh X 9 tô đậm. Hiện dần: nhánh X 1 trước, cùng dòng hiển thị, rồi ba nhánh còn lại.

**H-b. `tictactoe-four-moves.svg` (L01-1-06)**
- Nhãn "X chưa thắng ngay" dưới $p$ (S4).
- Nhãn bàn X 9 đổi thành "O hết ô dọa" (S6).
- Kẻ khung đậm cho bàn X 9.

**H-c. `ban-co-so-o.svg` (L01-1-02) và `so-do-neo-0.svg` (L01-1-04).** Vẽ xong quân mẫu X 4, O 9, và số khối, nhãn vai trò, chữ trên sáu khối (S8). Hai hình này đã chờ qua ba vòng.

---

## Câu hỏi cho tác giả

1. **Nước tốt nhất ở $p$ không đổi khi O đổi cách chơi** (giữ từ vòng trước).
   - Cột X 9 ở L01-1-08 được tô là "không đổi". Sinh viên có thể hỏi: đã biết X 9 tốt nhất thì sao phải học?
   - Muốn cho thấy chính thứ hạng của các nước cũng phụ thuộc O, cần thêm một dòng kết quả từ một thế cờ khác (TB25 cho phép). Nhưng L01-1-05, 08 và 09 đều đã ở trần 40, và deck đã ở trần 72 trang.
   - Báo cáo không trừ điểm vì chỗ này.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: kể lại được mục đích và cả hai khó khăn từ L01-1-05, L01-1-08 và L01-1-10; việc ví dụ chưa cho thấy "biết sau" (S4) chỉ là tinh chỉnh. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: kể được các bước của cây và lý do lấy trung bình, nhưng lá X 4 → O 6 có hai nhãn mâu thuẫn và lý do "X hết đường" không rút ra được (S3); ⅓ và giá trị nút chưa nằm trong mô tả "Mặt trang". |
| Mạch dẫn dắt | 9 | Mốc 9: trình tự NT-RL-14 đủ, không lệch; các chỗ chuyển 06→07, 08→09→10 đều có lý do; còn lại chỉ là thống nhất chữ (S7, S8). |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: bốn bàn, cây và bảng đều mang ý chính, nhưng H0, H1 vẫn chưa vẽ và phần then chốt của hình cây (⅓, giá trị nút, fragment theo nhánh) chưa vào đặc tả. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: dòng thay số ⅔ có nghĩa cho từng số hạng, nhưng $Z$ chưa được nói là "X thắng (1/0)" trên trang (S1), nên ý 3 chưa làm đủ; vai trò $Z$ ngược với ghi chú (S2). |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: X 9 thắng chắc có lập luận đủ hai điều kiện, bốn xác suất có cây và dòng tính, giới hạn của cây có bảng số; S3, S6 chỉ là chỉnh chữ. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: giới hạn "cây cần biết O" dẫn thẳng tới kết luận "X học con số từ ván đã chơi", nối với bìa, L01-1-09 và mạch 5. |
