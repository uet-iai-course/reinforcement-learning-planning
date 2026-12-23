# Nhận xét của Claude CLI (thay Codex): storyboard mạch 7 "Tổng kết", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 11 trang (L01-7-00, L01-6-11, L01-7-01, L01-7-02, L01-7-03, L01-7-04, L01-7-05, L01-5-11, L01-6-09, L01-6-10, L01-7-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach7-2026-12-23-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,57).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 7 "Tổng kết", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-7-01). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
Phần này là mạch "Tổng kết"; ba tiêu chí riêng của mạch: "Trả lời câu hỏi trung tâm" (kết luận định tính kèm điều kiện cho câu hỏi trung tâm của bài); "Bảng phương pháp và giới hạn" (bảng các phương pháp của bài, có cột "Giới hạn" nêu giới hạn đã mở cải tiến kế tiếp); "Câu hỏi tự kiểm tra" (câu hỏi khái niệm và câu hỏi vận dụng, trả lời được từ những gì đã học).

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
# Nhận xét storyboard mạch 7 "Tổng kết", Bài 01, bản sửa 2 (`L01-7-00` … `L01-7-06`)

Báo cáo dựa trên `storyboard-mach.md`, `nhan-xet-truoc.md`, `storyboard-chung.md` và `ghi-chu.md` (mục 5.4, 6.3, Tình huống 01.1, Tóm tắt chương). Phần kể lại chỉ dùng mục "Mặt trang" và hình dự kiến.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 7 khép bài bằng đúng câu hỏi ở đầu bài: X không biết đối thủ, chỉ biết thắng thua ở cuối ván, vậy X học chọn nước tốt thế nào (`L01-7-01`). Sơ đồ sáu khối kể lại đường đi của bài. Bài đi từ bài toán, qua tác tử–môi trường, phần thưởng–lợi tức, chính sách–giá trị–mô hình, tới học giá trị rồi thăm dò. Mỗi bước sau ra đời vì một giới hạn của bước trước: "không biết O", "bỏ sót nước tốt", rồi "bảng quá lớn" dẫn sang "mạng nơ-ron". Sau đó bảng so ba cách chọn nước, trang kết luận trả lời câu hỏi kèm bốn điều kiện, rồi tới câu hỏi tự kiểm tra, bài tập và tài liệu.

Chỗ chưa kể lại được:
- Khối 2, 3, 4 đóng góp gì vào câu trả lời (ván thành dãy tương tác, thắng thua thành một con số, chọn nước cần giá trị): **không rút ra được từ trang chiếu (`L01-7-01`)**. Sinh viên chỉ biết chúng không nằm trên "chuỗi chính".
- Dòng dẫn "Bốn khái niệm và một phép cập nhật" ứng với năm từ khóa và sáu khối thế nào: phải đoán (`L01-7-00`). Năm từ khóa chỉ phủ khối 4–6, và thăm dò được tính là "khái niệm" hay không cũng không rõ.

### 2. Các phương pháp

**Phân tích một bước** (`L01-7-02`, hàng 1)
- Ý tưởng: biết cách chơi của O thì tính trước cho mỗi nước rồi chọn nước lớn nhất.
- Các bước bằng lời: "lớn nhất (4.1)". Sinh viên phải tự nhớ (4.1) đo gì: phần thưởng cộng giá trị thế cờ kế tiếp, lấy trung bình theo nước của O. Chỗ này **không rút ra được từ trang chiếu (`L01-7-02`)**, vì công thức được đặt ở mạch 4, cách hơn 15 trang.
- Vì sao giải được: tối ưu nếu biết O. Giới hạn "cần biết O" cho thấy phương pháp này không đáp ứng vế "không biết đối thủ" của câu hỏi.

**TD, tham lam** (hàng 2)
- Ý tưởng: học $V$ từ các ván đã chơi rồi chọn nước có $V$ lớn nhất.
- Các bước bằng lời: phần chọn nước đọc được. Phần **sửa $V$ thế nào** (giá trị của thế cờ trước dời về giá trị của thế cờ sau) **không rút ra được từ trang chiếu (`L01-7-02`, `L01-7-03`)**. Bảng không còn quy tắc cập nhật; trang kết luận chỉ ghi "truyền ngược qua $V$". Sinh viên nối "TD" với "sai phân thời gian" ở `L01-7-00` được, nhưng không kể được phép biến đổi.
- Vì sao giải được: dữ liệu là "ván đã chơi", không cần mô hình của O. Khác hàng 1 ở cột "Dữ liệu".
- Vì sao "bỏ sót nước tốt" (chỉ thế cờ được chọn mới được sửa): **không rút ra được (`L01-7-01`, `L01-7-02`)**.

**TD, ε-tham lam** (hàng 3)
- Ý tưởng: như hàng 2, nhưng đôi khi chọn đều một nước để thử.
- Các bước bằng lời: "thêm chọn đều" ở `L01-7-02` và "đôi khi thử nước khác" ở `L01-7-03`. Sinh viên đoán được $\varepsilon$ là xác suất thử, nhưng trên mạch 7 không chỗ nào nói vậy. "Không cập nhật sau nước thăm dò" chỉ có ở dòng điều kiện của `L01-7-03`, không có trong bảng.
- Vì sao sửa được giới hạn của hàng 2: thử mọi nước thì không bỏ sót. Đọc được từ mũi tên "bỏ sót nước tốt" trên sơ đồ.
- Bảo đảm: bốn điều kiện đã đủ ở `L01-7-03`. Từ "$V$ tới xác suất thắng" sang "nước tham lam là nước tốt nhất", tức là trả lời đúng vế "chọn nước tốt", sinh viên phải tự suy (`L01-7-03`).
- Giới hạn "bảng quá lớn": sinh viên chỉ biết bảng của Tic-tac-toe, vốn không lớn. Lớn với trò nào thì **không rút ra được (`L01-7-02`)**. Mũi tên sang "mạng nơ-ron" chỉ cho biết bước kế tiếp.

### 3. Các công thức chính

Mạch 7 không có công thức hiển thị (đúng TB32). Các ký hiệu và công thức được nhắc tới:
- **$V$**: ước lượng xác suất thắng của thế cờ. Rút ra được từ "Bảo đảm: $V$ tới xác suất thắng…".
- **(4.1)**: chỉ có số hiệu, không có nghĩa trên trang: **không rút ra được (`L01-7-02`)**.
- **Phép cập nhật TD (5.1)**, "một phép cập nhật" mà dòng dẫn nhắc: không xuất hiện dưới dạng nào, kể cả bằng lời. Sinh viên không kể được nó so cái gì với cái gì, cũng không kể được dời bao nhiêu: **không rút ra được (`L01-7-00`, `L01-7-02`, `L01-7-03`)**.
- **$\varepsilon>0$**: nửa rút ra được (xem hàng 3).

**Chỗ cần sửa trước hết:**
1. Đưa phép cập nhật bằng lời trở lại bảng `L01-7-02`.
2. Nói rõ cơ chế "truyền ngược" ở `L01-7-03`.
3. Thêm nhãn phụ đóng góp của từng khối ở `L01-7-01`.

---

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| Đặc tả hình sơ đồ: tên khối, mũi tên mang giới hạn, nét đứt "bảng quá lớn → mạng nơ-ron" (`L01-7-01`) | Đã làm | Tốt: sáu khối có tên, đánh số 1–6 (trùng số mạch và số "Mục" ở `L01-7-05`), viền đậm chuỗi chính, ba nhãn mũi tên. Chưa có nhãn phụ đóng góp của từng khối. |
| Chuyển hộp "Câu hỏi:" lên trang sơ đồ | Đã làm | Tốt: câu hỏi trùng nguyên văn `L01-1-10`. |
| Đặt bảng trước trang kết luận | Đã làm | Tốt: kết luận nay dựa trên một hàng đã hiện. |
| Đủ bốn điều kiện ở "Bảo đảm" | Đã làm | Tốt, khớp ghi chú §6.3. |
| Thêm vế "chọn nước" vào kết luận | Đã làm | "X chọn nước có $V$ lớn nhất, đôi khi thử nước khác." |
| Nói cơ chế kết quả cuối ván lùi về trước | Làm một phần | "truyền ngược qua $V$" mới đặt tên cho cơ chế, chưa nói nó chạy thế nào. |
| Hàng 1 ghi quy tắc chọn; Bảo đảm "tối ưu nếu…" | Đã làm | "lớn nhất (4.1)", "tối ưu nếu biết O". Còn (4.1) chưa nhắc nghĩa. |
| Bỏ $\alpha$, $\delta$, $\sigma$; viết quy tắc bằng lời ("dời $V$ về $V$ kế tiếp", "bỏ cập nhật sau thăm dò") | Làm lệch | Các ký hiệu đã bỏ, nhưng cột "Quy tắc" đổi thành "Quy tắc chọn". Bảng mất quy tắc cập nhật mà TB32 yêu cầu, và đó lại là phép trả lời câu hỏi của bài. |
| Tên hàng "TD, …" | Đã làm | Tốt. |
| Bảo đảm hàng 3 "hội tụ, bốn giả thiết" | Đã làm | Khớp trang kế. |
| Mũi tên giữa các hàng của bảng | Không làm, có lý do | Chấp nhận được: sơ đồ đã mang các giới hạn đó. |
| Câu hỏi tự kiểm tra: tiêu đề "Tổng kết: …", câu vận dụng sang tình huống mới | Đã làm | Câu "O đổi sang thắng ngay khi được" tốt. Bỏ câu tự chơi vì trùng Bài tập 01.15 là hợp lý. |
| Thống nhất fragment ở `L01-7-05`, `L01-7-06` | Đã làm | |
| `L01-7-06` ≤ 4 mục, thêm dòng Bài 02 | Đã làm | |
| Xếp từ khóa `L01-7-00` theo khối | Làm hình thức | Thứ tự đã đổi, nhưng dòng dẫn và từ khóa vẫn chưa khớp sáu khối. |
| Câu hỏi cho tác giả 3 (trang cài đặt của mạch 5) | Đã giải quyết | `L01-5-07` có trong ánh xạ NT-RL-14. |

---

## Góp ý theo trang

### `L01-7-00` Trang tiêu đề (Mạch dẫn dắt, Ý đồ của mạch)
- Dòng dẫn nói "bốn khái niệm", trong khi các từ khóa là ba khái niệm (chính sách, giá trị, mô hình), một phép cập nhật và thăm dò. Đề xuất viết dòng dẫn khớp đúng thứ tự từ khóa: "Ba khái niệm, sai phân thời gian và thăm dò trả lời câu hỏi của bài." (15 âm tiết). Từ khóa giữ nguyên.

### `L01-7-01` Sơ đồ của bài (Ý đồ của mạch, Trả lời câu hỏi trung tâm)
- **Nhãn phụ dưới mỗi khối**, mỗi nhãn ≤ 5 âm tiết nên không tính vào số đếm, hiện cùng fragment của khối:
  - khối 1 "chỉ biết cuối ván";
  - khối 2 "ván thành dãy";
  - khối 3 "thắng thua thành số";
  - khối 4 "giá trị: xác suất thắng";
  - khối 5 "lùi mỗi ván một nước";
  - khối 6 "thử mọi nước".

  Các nhãn này mang câu trả lời của từng mạch (NT11) mà `L01-7-03` không còn chỗ chứa.
- **Nhãn khối 4** "Chính sách, giá trị / mô hình" có 6 âm tiết, trong khi storyboard ghi "nhãn dài: 0". Như vậy n thật là 35, không phải 29. Đề xuất đổi thành "Giá trị, mô hình" (4 âm tiết), hoặc tách thành hai nhãn ≤ 5 âm tiết.
- **Nhãn mũi tên nét đứt** đổi thành "cờ lớn: bảng quá lớn" (5 âm tiết). Sinh viên khi đó không nghĩ bảng Tic-tac-toe quá lớn.
- **"mục 10.2"** trong mô tả hình: nếu chữ này lên mặt trang thì đó là mã nội bộ. Nên bỏ, hoặc ghi tên bài sẽ học mạng nơ-ron.
- **Câu "Chuỗi chính: bài toán, học giá trị, thăm dò."**: "Chuỗi chính:" có dạng nhãn ngoài danh sách nhãn được phép. Đề xuất "Ba khối viền đậm là chuỗi chính: bài toán, học giá trị, thăm dò." Câu này còn giải thích luôn nghĩa của viền đậm.

### `L01-7-02` Bảng phương pháp (Bảng phương pháp và giới hạn)
- **Thiếu quy tắc cập nhật (TB32).** Tên hàng "tham lam", "ε-tham lam" đã nói cách chọn nước, nên cột "Quy tắc chọn" lặp lại thông tin của tên hàng. Đề xuất đổi cột này thành "Quy tắc cập nhật":

  | Phương pháp | Quy tắc cập nhật | Dữ liệu | Bảo đảm | Giới hạn |
  |---|---|---|---|---|
  | phân tích một bước | không học, tính (4.1) | luật và O | tối ưu | cần biết O |
  | TD, tham lam | dời $V$ về $V$ kế tiếp | các ván | không có | bỏ sót nước tốt |
  | TD, ε-tham lam | bỏ sau thăm dò | các ván | hội tụ, 4 giả thiết | bảng quá lớn |

  Ước tính 58 chữ trong bảng, hoặc 60 nếu $V$ trong ô được tính là công thức nội dòng; cần đo lại bằng `dem_mat_do.py`. Khi đó:
  - hàng 2 có đúng phép cập nhật (5.1) bằng lời;
  - hàng 3 có đúng dòng đổi của Thuật toán 01.23;
  - "truyền ngược qua $V$" ở trang kế có chỗ dựa.
- Bản hiện tại đang ở đúng 60/60 với $V$ trong ô tính là 0. Nếu bộ đếm tính $V$ thì trang vượt trần (xem câu hỏi cho tác giả).

### `L01-7-03` Vấn đề trung tâm (Trả lời câu hỏi trung tâm, Cân bằng trực giác–chứng minh)
Giữ bốn dòng, sửa như sau, ước tính 59/60 với 4 công thức nội dòng:
1. "**Kết luận:** X chọn nước có $V$ lớn nhất, đôi khi thử nước khác." (giữ nguyên)
2. "Mỗi ván, kết quả cuối lùi một nước qua $V$; không cần biết O." Dòng này nói cơ chế, đúng ghi chú Bài tập 01.8: "mỗi ván dời giá trị về trước đúng một nước".
3. "**Bảo đảm:** $V$ tới xác suất thắng tối ưu, nước tham lam tối ưu, nếu:" Dòng này thêm vế về nước đi, tức trả lời thẳng "chọn nước tốt", theo ghi chú §6.3.
4. "O cố định, $\varepsilon>0$ giữ nguyên, bước học giảm dần, bỏ cập nhật sau thăm dò."

Ba dòng đầu khi đó lần lượt đáp ba vế của câu hỏi ở `L01-7-01`: chọn nước, chỉ biết cuối ván, không biết O.

### `L01-7-04` Câu hỏi tự kiểm tra (Câu hỏi tự kiểm tra)
- **Q1** dễ được trả lời đúng bằng hiểu nhầm "vì X vừa nhận phần thưởng 1" (ghi chú, câu ôn 2). Đề xuất: "**Câu hỏi:** bảng $V$ ghi 1 ở thế cờ X vừa thắng, nhưng lợi tức từ thế cờ đó bằng 0. Vì sao hai số khác nhau?" Câu này kiểm phân biệt giữa $V$ trong bảng và lợi tức.
- **Q2, Q3** tốt. Q3 còn tạo một phân biệt hay với Bảo đảm: theo kịp đối thủ mới cần bước học không quá nhỏ, còn bảo đảm hội tụ cần bước học giảm dần.
- **Q4** gần như đọc thẳng từ bảng ra. Đề xuất: "Với $\varepsilon=0$, thuật toán trùng hàng nào của bảng, và mất giả thiết nào?" Khi đó bốn câu kiểm đủ bốn giả thiết của `L01-7-03`.
- Ước tính khoảng 52/60.

### `L01-7-05` Bài tập về nhà
- Đạt. Số "Mục" 2–4, 5, 6 trùng số khối của sơ đồ và số mục của ghi chú.

### `L01-7-06` Tài liệu tham khảo
- "Tesauro, G. (1995). TD-Gammon." chưa đủ để tìm bài. Đề xuất ghi theo ghi chú: "Temporal difference learning and TD-Gammon", *Communications of the ACM* 38(3). Trang lên khoảng 55/60.

---

## Kiểm trình tự (NT-RL-14, TB32)

Trong mạch 7:
- **Đạt:** thứ tự sơ đồ kèm câu hỏi → bảng → kết luận → câu hỏi tự kiểm tra → bài tập → tài liệu. Tổng kết định tính, không có số của ví dụ. Sơ đồ neo là chuỗi bài toán → học giá trị → thăm dò, mũi tên mang giới hạn. Câu hỏi có cả khái niệm lẫn vận dụng.
- **Lệch, trừ vào "Mạch dẫn dắt":** dòng dẫn và từ khóa ở `L01-7-00` không khớp sơ đồ sáu khối ở `L01-7-01`, nên trang mở mạch hứa một cấu trúc khác với cấu trúc trang kế dựng lên.
- **Lệch TB32 về bố cục, trừ vào "Bảng phương pháp và giới hạn":** bảng không có quy tắc cập nhật.
- Yêu cầu "Câu hỏi:" và trang "Bài tập: …" chỉ áp cho mạch thuật toán, nên không áp cho mạch 7.

Ngoài mạch 7, theo ánh xạ ở `storyboard-chung.md` (không tính điểm):
- Mạch 1 đủ bài toán, ví dụ, ứng dụng có nguồn.
- Mạch 5 nay đủ ý tưởng kèm cập nhật tay, listing, chạy tay ngay sau, cài đặt (`L01-5-07`), đánh giá, bài tập.
- Mạch 6 mở bằng giới hạn có số.
- Chu trình khái niệm của mạch 2–4 không kiểm được từ các tệp đã cho.

---

## Câu hỏi cho tác giả

1. **$V$ trong ô bảng có tính là công thức nội dòng không?** `L01-7-02` đang ở đúng 60/60 khi tính là 0. Nếu tính thì trang vượt trần, kể cả với đề xuất ở trên.
2. **Trần của `L01-7-01`.** Trang vừa là "Tổng kết: …" (trần 60), vừa là trang có hình (trần 30). Với nhãn 6 âm tiết, trang có n = 35. Xin xác nhận `deck_lint.py` áp trần 60 theo tiêu đề; nếu không, phải sửa nhãn khối 4.
3. **Vai trò của từng giả thiết.** Mốc 9 của "Cân bằng trực giác–chứng minh" cần trực giác cho kết quả hội tụ. Ghi một vai trò ngắn cho mỗi giả thiết, kiểu "$\varepsilon>0$: mọi nước được thử", cần khoảng 10 âm tiết nữa trên `L01-7-03`. Như thế vượt trần 60, mà deck đã ở trần 72 trang nên không thêm trang được. Tác giả có chấp nhận để các vai trò này đi qua bốn câu hỏi ở `L01-7-04`, như đề xuất ở trên, không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy mạch trả lời câu hỏi nào và mỗi bước sinh ra vì giới hạn nào, nhưng không kể lại được cách học giá trị chạy (`L01-7-02`, `L01-7-03`) và đóng góp của khối 2–4 (`L01-7-01`). |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: kết luận định tính, đủ bốn điều kiện, khớp câu hỏi; còn "truyền ngược" chưa nói cơ chế và bảo đảm chưa nói tới nước tối ưu (`L01-7-03`). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: thứ tự đã sửa, sơ đồ nối các bước bằng giới hạn; còn dòng dẫn và từ khóa ở `L01-7-00` không khớp sáu khối. |
| Bảng phương pháp và giới hạn | 7,5 | Giữa mốc 7 và 8: chuỗi giới hạn mở hàng sau đã tốt, nhưng bảng thiếu quy tắc cập nhật theo TB32, (4.1) chưa nhắc nghĩa và "bảng quá lớn" chưa nói với trò nào (`L01-7-02`). |
| Liên kết ví dụ–toán | 8 | Mốc 8: $V$ có nghĩa trên trang, nhưng (4.1) chỉ có số hiệu, $\varepsilon$ chỉ đoán được và phép cập nhật TD không xuất hiện dưới dạng nào (`L01-7-02`, `L01-7-03`). |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: bảo đảm có đủ điều kiện và câu hỏi chạm tới ba điều kiện, nhưng vai trò của từng điều kiện không có trên mặt trang (`L01-7-03`). |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu khái niệm và câu vận dụng sang tình huống mới; Q1 dễ trả lời đúng bằng hiểu nhầm, Q4 chỉ đọc lại bảng (`L01-7-04`). |
