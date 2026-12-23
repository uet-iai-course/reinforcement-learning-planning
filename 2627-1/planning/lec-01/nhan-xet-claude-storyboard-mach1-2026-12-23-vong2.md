# Nhận xét của Claude CLI (thay Codex): storyboard mạch 1 "Mở đầu", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 12 trang (L01-1-01, L01-1-02, L01-1-07, L01-1-08, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-09, L01-1-10, L01-7-01, L01-2-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach1-2026-12-23-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,88).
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
# Nhận xét storyboard Bài 01, mạch 1 "Mở đầu" (bản sau chỉnh sửa, L01-1-01 … L01-1-10)

## Kể lại như sinh viên

Phần này chỉ dựa vào mục "Mặt trang" và hình dự kiến. Các hình còn ghi "cần sửa" (H0 ở L01-1-02, H1 ở L01-1-04, nhãn lá ở L01-1-07) được coi như đã vẽ đúng mô tả.

### 1. Ý đồ của phần này

"X phải chọn một trong bốn ô trống ở thế cờ $p$. X không biết O chơi thế nào, và thắng thua chỉ biết khi hết ván. Nhìn các đường dọa thì thấy X 9 thắng chắc. Cây trò chơi gán cho mỗi nước một xác suất thắng (⅔, ⅓, ⅔, 1), nhưng chỉ khi giả sử O chọn đều. Nếu O đổi sang thắng ngay khi được thì ba số đầu thành 0. Vì vậy X chỉ dựa được vào các ván đã chơi, giống bốn hệ thống thật học từ đánh giá đến sau hành động. Câu hỏi của bài là X học chọn nước tốt bằng cách nào."

Hai chỗ còn hở:
- **Vì sao "thắng thua chỉ biết khi hết ván" là khó khăn.** L01-1-05 nêu điều này như một sự thật, không nói nó gây khó ở đâu (X phải chọn từng nước trước khi biết kết quả). Sinh viên chỉ đoán được nhờ tiêu đề L01-1-09 "đánh giá đến sau hành động". Phần lý do không rút ra được từ trang chiếu (L01-1-05).
- **Vì sao cần cây khi đã biết X 9 thắng chắc.** L01-1-06 đã chỉ ra nước tốt nhất mà không cần biết O. Sinh viên tự hỏi "sao còn vẽ cây?". Không rút ra được từ trang chiếu (L01-1-06 → L01-1-07).

### 2. Các phương pháp xuất hiện

**a) Lập luận theo đường dọa (L01-1-06)**
- Ý tưởng: xem mỗi nước để lại đường dọa nào cho X và cho O.
- Cách làm:
  - vẽ bốn bàn cờ sau X 1, X 4, X 6, X 9;
  - trên mỗi bàn, ghi các ô X dọa và ô O dọa;
  - nước nào chặn được đường dọa của O mà vẫn tạo hai đường dọa cho X thì thắng chắc.
- Vì sao giải được: tìm ra X 9 mà không cần số.
- Chỗ phải đoán: hình ghi bàn X 6 là "X dọa ô 4, 9", tức X 6 cũng dọa hai ô. Vậy mà câu trên mặt trang ("Sau X 9, X dọa ô 1 và ô 6, O chỉ chặn được một") áp được cho cả X 6. Sinh viên phải tự ghép với nhãn "O dọa ô 9" và tự nhận ra O đi trước nên thắng trước. Câu chữ chỉ nói một nửa lý do. Nửa kia ("O hết đường thắng") chỉ nằm trong hình.

**b) Cây trò chơi khi O chọn đều (L01-1-07)**
- Ý tưởng: liệt kê mọi nước trả lời của O, xem X có thắng không, rồi lấy trung bình.
- Cách làm:
  - từ $p$ vẽ bốn nhánh, mỗi nhánh một nước của X;
  - dưới mỗi nhánh vẽ ba nước của O, mỗi nước khả năng như nhau;
  - sau nước của O, X đánh nước thắng ngay nếu có; được thì ghi 1, không thì ghi 0;
  - xác suất thắng của mỗi nước là trung bình ba số đó.
- Vì sao giải được: mỗi nước có một con số, nên xếp hạng được cả bốn nước.
- Khác (a): (a) chỉ tìm ra nước tốt nhất, còn cây cho số của mọi nước. Cái giá là phải giả sử cách chơi của O.
- Chỗ phải đoán:
  - Lá "X không thắng" sau X 4 → O 6 ghi kết quả nhưng không ghi lý do. Lý do (O chặn đúng ô X dọa) phải lấy từ nhãn "X dọa ô 6" của L01-1-06, tức hình đọc kèm trang khác.
  - Mặt trang nói "tầng hai", trong khi cột của hình ghi "sau nước của O". Sinh viên phải đoán hai cách gọi là một.

**c) Cây khi O thắng ngay khi được (L01-1-08)**
- Cách làm: tính lại cây với O mới. Sau X 1, 4, 6, O đánh ô 9 và thắng, nên ba số đầu thành 0. Sau X 9, mọi nước của O vẫn để lại một đường cho X, nên số vẫn là 1.
- Kể được đủ từ bảng. Câu hỏi không nói O làm gì khi không thắng ngay được, nhưng điều đó không ảnh hưởng: X 9 vẫn bằng 1 với mọi cách chơi của O.

**d) Học từ ván đã chơi, từ đánh giá đến sau (L01-1-08 Kết luận, L01-1-09)**
- Ở mở đầu chỉ có tên và bốn ví dụ thật. Mạch này không có thuật toán, nên chấp nhận được.
- Câu "X chỉ dựa vào ván đã chơi" chưa nói dựa vào để làm gì. Phải nối với luận điểm ở bìa ("học chọn nước … từ kết quả của các ván") mới hiểu là X học các con số.

### 3. Các công thức xuất hiện

- **$\mathbb E[X]=\sum_x x\Pr(X=x)$ (L01-1-02).** Mỗi giá trị nhân với xác suất của nó rồi cộng lại. Sinh viên kể được nhờ kiến thức cũ. Vướng: trên cùng trang, "X 4" là người chơi X còn $X$ là biến ngẫu nhiên. Sinh viên phải tự phân biệt chữ đứng với chữ nghiêng.
- **Kỳ vọng toàn phần (L01-1-02).** Chia theo từng giá trị của $Y$, lấy kỳ vọng trong mỗi trường hợp, rồi cộng theo trọng số $\Pr(Y=y)$. L01-1-07 dùng đúng công thức này với $Y$ là ô O đánh, nhưng không gọi tên nó. Sinh viên còn phải tự biết rằng xác suất thắng là kỳ vọng của một biến nhận 1 hoặc 0. Hai điều này phải đoán (L01-1-07).
- **$\tfrac13\cdot1+\tfrac13\cdot1+\tfrac13\cdot0=\tfrac23$ (L01-1-07).**
  - $\tfrac13$ là xác suất O chọn mỗi ô; trang ghi "O chọn đều ba ô".
  - 1 và 0 cho biết X có thắng sau nước đó của O không; lấy từ lá của hình.
  - Tổng là xác suất thắng của X 1.
  - Kể được. Chỉ còn thiếu việc chỉ rõ số 0 ứng với O 9; dòng hiển thị không ghi số hạng nào ứng với ô nào.

---

## Đề xuất lần trước đã thực hiện đến đâu

| Đề xuất | Đã làm | Mức | Còn lại |
|---|---|---|---|
| G1 · L01-1-05: thêm "thắng thua chỉ biết khi hết ván"; sửa "Đầu ra:" | Có, viết không nhãn (đúng TB13), "cao nhất" | Tốt | Nêu sự thật nhưng chưa nêu vì sao khó (xem S2) |
| G2 · L01-1-07: dòng tính X 1, bỏ chữ "lá" | Có, đúng như đề xuất | Tốt | Chưa gọi tên "kỳ vọng toàn phần"; "tầng hai" lệch với tên cột của hình (S3) |
| G3 · L01-1-08: tiêu đề, câu hỏi cả bốn số, bảng hai hàng, kết luận | Có đủ | Tốt | "dựa vào" chưa nói X học con số (S5) |
| G4 · L01-1-09: tiêu đề "đến sau", ô InstructGPT | Có đủ | Tốt | Cột "Tín hiệu" dùng chữ của mạch 2 (T1) |
| G5 · L01-1-10: câu hỏi chứa cả hai khó khăn, sửa đồng bộ | Có; mục 1 của `storyboard-chung.md` đã khớp | Tốt | — |
| G6 · L01-1-06: lý do X 9 thắng chắc | Có, nhưng câu mới bỏ ý "O hết đường thắng" | Một nửa | Câu áp được cho cả X 6 (S4) |
| G7 · L01-1-04: số khối, nhãn vai trò | Ghi vào mô tả hình, chờ vẽ (mục 10.2) | Đã lên kế hoạch | Cần vẽ trước khi dựng |
| G8 · L01-1-02: "O 9", gộp "Nhắc lại:", vẽ mẫu X 4, O 9 | Có; hình chờ vẽ | Tốt | Chữ $X$ trùng tên người chơi (S6) |
| G9 · L01-1-01: số đếm 13 | Đã thống nhất | Xong | — |
| H1 · hình bốn bàn | Đã vẽ lại: nhãn đường dọa, nét đứt | Tốt | Khung đậm cho bàn X 9 chưa ghi |
| H2 · hình cây: cạnh ⅓, giá trị nút, tô nhánh X 9, hiện dần theo nhánh, lý do ở lá | Chỉ có tên cột và lá 1/0; lá X 4 → O 6 chờ sửa | Một phần | Xem H-a |
| H3 · bảng hai hàng tô cột | Cột X 9 đã tô | Tốt | — |
| Câu hỏi 1 (trần 4 mục ở trang khung) | Luật cố định đã miễn | Xong | — |
| Câu hỏi 2 (cột "đánh giá đến khi") | Tác giả chọn đưa ý vào tiêu đề | Xong | — |

Bản này sửa được phần lớn các chỗ "không rút ra được" của lần trước. Bốn xác suất đã có đường tính, giới hạn của cây đã có kết luận, và câu hỏi trung tâm đã có tiền đề trên mặt trang.

---

## Kiểm trình tự (NT-RL-14)

Thứ tự trang: bìa (L01-1-01) → tiên quyết và quy ước (02) → mục tiêu (03) → nội dung (04) → bài toán (05) → ví dụ chung $p$, cây và giới hạn của cây (06–08) → ứng dụng có nguồn (09) → vấn đề trung tâm (10).

Trình tự đủ và đúng luật. Mạch này không có thuật toán, nên không bắt buộc có "Câu hỏi:" và "Bài tập: …". "Câu hỏi:" ở L01-1-08 là phần thêm, và hợp lý. **Không có chỗ lệch trình tự để trừ ở "Mạch dẫn dắt".** Tiêu chí này chỉ bị trừ vì chỗ chuyển L01-1-06 → L01-1-07 thiếu lý do (S1).

---

## Góp ý theo trang

### Cần sửa trước

**S1. L01-1-07: chưa nói vì sao cần cây sau khi đã tìm ra X 9 (Mạch dẫn dắt, Ý đồ của mạch).**
- Ghi chú có câu nối mà deck bỏ mất: "Lập luận của Ví dụ 01.1 chỉ dùng được cho thế cờ này. Để so sánh bốn nước bằng con số, ta cần biết O trả lời mỗi nước thế nào."
- Đề xuất đổi tiêu đề thành "Ví dụ: cây trò chơi cho mỗi nước một con số". Tiêu đề không tính âm tiết, nên số đếm giữ 28/30.
- Sinh viên khi đó thấy cây làm được điều mà lập luận đường dọa không làm được: xếp hạng mọi nước bằng số.

**S2. L01-1-05: tiền đề có rồi, nhưng chưa nói vì sao khó (Ý đồ của mạch).**
- Thay "Thắng thua chỉ biết khi hết ván." (7) bằng "X chọn từng nước; thắng thua chỉ biết khi hết ván." (11).
- Bù bằng cách bỏ "và" trong dòng "Đầu vào:": "luật, các ván đã chơi; không biết O." (10).
- Trang thành 40/40. Muốn còn dư thì đổi "cao nhất" thành "cao", còn 39.
- Câu có đủ thế đối lập "chọn trước, biết sau", chính là ý câu mở của ghi chú.

**S3. L01-1-07: gọi tên công thức và khớp chữ với hình (Liên kết ví dụ–toán, Hiểu trực quan thuật toán).**
- Sửa hai dòng chữ, trang vẫn 28/30:
  - "Ở tầng hai, X đánh nước thắng ngay nếu có." (10) → "Sau nước O, X thắng ngay nếu được." (8). Chữ này khớp cột "sau nước của O" của hình.
  - "Sau X 1, O chọn đều ba ô:" (8) → "Sau X 1, O chọn đều; kỳ vọng toàn phần:" (10). Công thức nhắc ở L01-1-02 khi đó được dùng có tên.
- Dòng hiển thị (không tính âm tiết) ghi ô dưới mỗi số hạng: $\underbrace{\tfrac13\cdot1}_{\mathrm O\,4}+\underbrace{\tfrac13\cdot1}_{\mathrm O\,6}+\underbrace{\tfrac13\cdot0}_{\mathrm O\,9}=\tfrac23$. Không có `\text{}` tiếng Việt, đúng NT26. Sinh viên thấy ngay số 0 ứng với O 9, khớp nhãn "O dọa ô 9" ở L01-1-06.

**S4. L01-1-06: câu lý do phải phân biệt được X 9 với X 6 (Cân bằng trực giác–chứng minh).**
- Thay dòng cuối bằng "Sau X 9, O hết đường thắng; X dọa ô 1, 6, O chặn được một." (16). Trang thành 28/30.
- Hai điều kiện (chặn đường dọa của O, tạo hai đường dọa cho X) đều lên mặt trang.
- Câu này cũng trả lời trước câu tự kiểm tra 1 của ghi chú: X 6 dọa hai ô mà chỉ được ⅔.

### Tinh chỉnh

**S5. L01-1-08: kết luận nói rõ X học gì (Từ lý thuyết đến thuật toán).**
- "Kết luận: không biết O, X chỉ dựa vào ván đã chơi." → "Kết luận: không biết O, X học con số từ ván đã chơi." Thêm 1 âm tiết, trang thành 40/40.
- Câu mới nối thẳng bốn con số của cây với "học" ở bìa và ở tiêu đề L01-1-09. Nó cũng báo trước mạch 5: thay con số tính trên cây bằng con số học từ ván.

**S6. L01-1-02: chữ $X$ của kỳ vọng trùng tên người chơi X (Liên kết ví dụ–toán).**
- Hai công thức hiển thị nên dùng $Z$: $\mathbb E[Z]=\sum_z z\Pr(Z=z)$ và $\mathbb E[Z]=\sum_y\Pr(Y=y)\,\mathbb E[Z\mid Y=y]$. Công thức hiển thị không tính âm tiết, nên không tốn gì.
- Lý do: cùng trang có "X 4: đánh ô 4". Đến L01-1-07, sinh viên đọc "kỳ vọng toàn phần" với $Z$ là "X thắng" và $Y$ là "ô O đánh" mà không lẫn.
- Nếu muốn giữ $X$ cho khớp ghi chú, sửa đồng bộ phần tiên quyết của ghi chú, hoặc nêu rõ quy ước "chữ đứng là người chơi, chữ nghiêng là biến ngẫu nhiên" như bảng ký hiệu của ghi chú.

**T1. L01-1-09: tên cột "Tín hiệu" → "Đánh giá" (Ý đồ của mạch).**
- Số âm tiết không đổi (40/40).
- Cột khi đó khớp từ "đánh giá" trong tiêu đề. Nó cũng tránh dùng "tín hiệu" trước khi mạch 2 ("tín hiệu học") định nghĩa.

**T2. L01-1-08: câu hỏi chưa nói O làm gì khi không thắng ngay được.** Không ảnh hưởng đáp số, vì X 9 bằng 1 với mọi cách chơi của O, và chính điều này là lý do cột X 9 được tô. Trang đã ở trần 40, nên giữ nguyên.

---

## Hình đề xuất

**H-a. `cay-tro-choi-p-slide.svg` (L01-1-07): làm nốt phần H2.**
- Cạnh từ nước của X xuống nước của O đều ghi "⅓".
- Mỗi lá ghi kết quả kèm lý do, mỗi nhãn ≤ 5 âm tiết nên không tính:
  - "X thắng · 1";
  - "O thắng · 0" (ba lá O 9);
  - "O chặn ô 6 · 0" (lá X 4 → O 6), thay cho "X không thắng", để lá này đọc được mà không cần quay lại L01-1-06.
- Nút tầng một mang giá trị trung bình ⅔, ⅓, ⅔, 1. Nhánh X 9 tô đậm.
- Hiện dần theo nhánh, nhánh X 1 trước, cùng fragment với dòng hiển thị ở S3.
- Thứ tự ba lá của X 1 là O 4, O 6, O 9, khớp các nhãn dưới dòng tính.

**H-b. `tictactoe-four-moves.svg` (L01-1-06).** Kẻ khung đậm cho bàn X 9. Trên bàn X 6, đường dọa 7–8–9 của O vẽ cùng kiểu nét với ba bàn đầu, để sinh viên thấy ngay rằng X 6 dọa hai ô nhưng O vẫn thắng trước ở ô 9.

**H-c. L01-1-02 và L01-1-04.** Hai hình còn ghi "cần vẽ thêm" (quân mẫu X 4 và O 9; số khối và nhãn vai trò). Phải vẽ xong trước khi dựng deck. Điểm bên dưới chấm với giả định hai hình được vẽ đúng mô tả.

---

## Câu hỏi cho tác giả

1. **Nước tốt nhất ở $p$ không đổi khi O đổi cách chơi.** Bảng ở L01-1-08 tô cột X 9 "không đổi". Sinh viên có thể kết luận rằng lập luận đường dọa là đủ, không cần học. Muốn cho thấy chính nước tốt nhất cũng phụ thuộc O, cần thêm một dòng kết quả từ một thế cờ khác (TB25 cho phép). Nhưng L01-1-08 đã ở trần 40 và deck đã ở trần 72 trang. Tác giả có muốn đổi một dòng ở trang nào đó cho ý này không? Báo cáo không trừ điểm vì chỗ này.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: kể lại được mục đích và lý do từ mặt trang, nhưng L01-1-05 chưa nói vì sao "biết thắng thua khi hết ván" là khó khăn, và L01-1-07 chưa nói vì sao cần cây sau khi đã tìm ra X 9. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: kể được các bước của cây và lý do lấy trung bình; còn phải đoán lý do lá X 4 → O 6 bằng 0 (phải đọc kèm L01-1-06) và "tầng hai" ứng với cột nào của hình. |
| Mạch dẫn dắt | 8 | Mốc 8: trình tự NT-RL-14 đủ, không lệch; L01-1-08 → 09 → 10 đã nối có lý do, còn chỗ chuyển L01-1-06 → L01-1-07 thiếu lý do. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: bàn cờ, cây và bảng so sánh đều mang ý chính; hình cây chưa có trọng số ⅓, giá trị nút và lý do ở lá, chưa hiện dần theo nhánh. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: dòng thay số ⅔ cho mỗi số hạng một nghĩa, nhưng không gọi tên kỳ vọng toàn phần, không ghi ô O ứng với số hạng nào, và $X$ trùng tên người chơi; ý 3 chưa làm đủ. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: X 9 thắng chắc và bốn xác suất đều có trực giác và dòng tính; câu lý do ở L01-1-06 chưa loại được X 6. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: giới hạn "cây cần biết O" dẫn tới "dựa vào ván đã chơi"; kết luận chưa nói X học con số nào để nối với mạch 5. |
