# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Tác tử, môi trường và tín hiệu học", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 16 trang (L01-2-01, L01-2-02, L01-2-03, L01-2-04, L01-2-05, L01-2-06, L01-2-07, L01-2-08, L01-2-00, L01-1-10, L01-3-06, L01-4-01, L01-5-03, L01-4-02, L01-4-03, L01-3-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach2-2026-12-23-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Tác tử, môi trường và tín hiệu học", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-2-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
## Kể lại như sinh viên

*Chỉ dựa vào mục "Mặt trang" và hình dự kiến của `L01-2-00` … `L01-2-08`.*

### 1. Ý đồ của mạch

Mạch 1 cho thấy muốn tính cây trò chơi thì phải biết O chơi thế nào. Với một ván đã chơi thì không cần biết (`L01-2-01`). Mạch 2 ghi ván X 4, O 1, X 6 thành một dãy: X thấy thế cờ rồi chọn ô, phần còn lại (bàn cờ và O) trả lại thế cờ mới và phần thưởng (`L01-2-01` … `L01-2-04`). Sau đó mạch tách điều tác tử thấy khỏi trạng thái thật (robot chỉ thấy một ô, `L01-2-05`) và gom mọi thứ tác tử có thành lịch sử (`L01-2-06`). Cuối cùng mạch chỉ ra rằng tín hiệu trong dữ liệu ấy là các số 0 và 1 đến trễ, không chỉ ra nước đúng như nhãn (`L01-2-07`, `L01-2-08`).

Chỗ em phải đoán:
- Dòng dẫn ở `L01-2-00` và dòng khóa chỉ nói tới nửa đầu mạch ("X chọn, phần còn lại phản hồi"). Vì sao mạch kết bằng tín hiệu học, tức là vế "thắng thua chỉ biết ở cuối ván" của câu hỏi trung tâm, em chỉ thấy qua tiêu đề `L01-2-07` và một ô bảng ("trễ, đến sau X 6"). Mạch không có trạm dừng nào nói ba cụm khái niệm trả lời gì cho câu hỏi trung tâm.

### 2. Các cơ chế xuất hiện

Mạch không có thuật toán. Mạch có ba cơ chế khái niệm.

**Vòng tương tác (`L01-2-01` … `L01-2-04`)**
- **Ý tưởng:** tách người chọn (X) khỏi mọi thứ còn lại. Mọi thứ còn lại, kể cả O, là môi trường.
- **Từng bước:** X thấy thế cờ, chọn ô. Bàn cờ và O đáp lại bằng thế cờ mới, và X nhận một phần thưởng sau nước đi. Vòng lặp lại cho tới khi ván dừng. Dải bốn bàn cờ có "X chọn", "bàn cờ và O đáp", "X chọn", đường 4–5–6 cho em thấy đúng quá trình này.
- **Vì sao giải được vấn đề:** môi trường là "mọi thứ ngoài tác tử" (`L01-2-02`). Vậy nước của O nằm trong phản hồi, không là $A_1$ (`L01-2-04`), và X chỉ cần ghi lại điều đã xảy ra.
- **Khác cây trò chơi:** cây cần biết O, ghi lại một ván thì không.
- **Phải đoán:**
  - Từ "phản hồi" xuất hiện ở `L01-2-00`, `L01-2-04`, `L01-2-05`, nhưng hình `L01-2-02` không gọi hai mũi tên trả về là "phản hồi". Em tự hiểu phản hồi là thế cờ mới cộng phần thưởng.
  - Ở ván thua (`L01-2-04`), lời giải dừng ở $R_1$. Em đoán ván dừng nên không có $O_1$, nhờ so với dòng "X 6 thắng, ván dừng: không có $O_2$" ở trang trước. Lời giải không nói điều này.

**Trạng thái, quan sát, lịch sử (`L01-2-05`, `L01-2-06`)**
- **Ý tưởng:** điều tác tử thấy (quan sát) có thể ít hơn tình huống thật (trạng thái). Khi đó tác tử dùng mọi thứ đã thấy, đã chọn, đã nhận (lịch sử) để phân biệt.
- **Từng bước:** X thấy cả bàn, nên ở Tic-tac-toe quan sát bằng trạng thái. Robot chỉ thấy ô đang đứng: ô 1, 2, 3 đều "sạch" nhưng còn 3, 2, 1 bước tới rác. Robot ở ô 1 (chưa đi phải) và robot ở ô 3 (đã đi phải, phải) có cùng quan sát nhưng khác lịch sử (hình `L01-2-06`).
- **Vì sao giải được vấn đề:** lịch sử là "mọi dữ liệu tác tử có khi chọn $A_t$", nên tác tử dựa vào lịch sử để phân biệt được điều quan sát không phân biệt. Em kể được ý này nhờ hình `L01-2-06`.
- **Phải đoán:**
  - Hình `L01-2-05` không ghi kết luận "ba ô cùng quan sát, khác trạng thái". Em tự ghép "sạch" ở trên với "còn 3/2/1 bước" ở dưới. Hình `L01-2-06` thì ghi rõ "cùng quan sát / khác lịch sử", nên hai hình không song song.
  - Hình có một mũi tên "phải" từ ô 1 tới ô 4. Đọc riêng hình này, em tưởng một lần "phải" đưa robot tới ô 4, trái với "còn 3 bước".
- **Dễ hiểu sai:** "Trạng thái $S_t$: cùng $A_t$ quyết định phản hồi". Ở mạch 1, O chọn đều, nên từ $p$ và X 4, O có thể đánh ô 1, 6 hoặc 9. Vậy $p$ và X 4 *không* quyết định thế cờ kế tiếp, mà chỉ quyết định xác suất của nó. Đọc theo nghĩa đen, em thấy định nghĩa này mâu thuẫn với dòng "Ở Tic-tac-toe, $O_t=S_t$".

**Học tăng cường so với học có giám sát (`L01-2-07`, `L01-2-08`)**
- **Ý tưởng:** học từ con số đánh giá nước mình tự chọn, không học từ nhãn chỉ nước đúng.
- **Vì sao khác:** ô "có giám sát" ghi "nhãn: ô 9". Ở ô "tăng cường", X 1 và X 4 cùng nhận 0: một nước thua, một nước rồi thắng. Nhãn "không chỉ ô 9" viết thẳng kết luận lên hình. Em kể được ý này.
- **Bảng `L01-2-08`:** bốn hàng đều đọc được trên ván. Hàng "Thứ tự dữ liệu" ("có X 4 mới có $q$") và hàng "Ai sinh dữ liệu" ("X 1 thì không gặp $q$") lại đọc như cùng một ý: nước của X quyết định có gặp $q$ hay không. Em không phân biệt được hai điểm khác nhau này.

### 3. Công thức chính

**Dãy $O_0,A_0,R_1,O_1,A_1,R_2$ và dòng thay số $p,4,0,q,6,1$ (`L01-2-03`)**
- $O_0$: thế cờ X thấy ($p$). $A_0$: ô X chọn (4). $R_1$: phần thưởng của nước vừa đi (0, theo luật "X thắng cho phần thưởng 1, còn lại 0"). $O_1=q$ chứa cả nước của người chơi O. $A_1=6$, $R_2=1$ vì X thắng. Ván dừng nên không có $O_2$. $t$ đếm nước của X.
- Chỉ số $t+1$ của phần thưởng có lý do nhờ nhãn "thưởng sau nước đi" (`L01-2-02`). Phần này kể được đủ.

**$H_t=(O_0,A_0,R_1,\dots,A_{t-1},R_t,O_t)$ (`L01-2-06`)**
- Mỗi thành phần lấy từ dãy. $H_t$ dừng ở $O_t$ vì đó là lúc tác tử chọn $A_t$. $H_1=(p,4,0,q)$ khớp `L01-2-03`. Phần này kể được đủ.

**$S_t$, $O_t$, $O_t=S_t$ (`L01-2-05`)**
- $O_t$ là phần tác tử thấy: ở Tic-tac-toe là thế cờ, ở robot là "sạch/bẩn".
- $S_t$ của robot là gì thì trang không ghi. Em suy ra từ "còn 3/2/1 bước" rằng đó là vị trí robot.
- "Quyết định phản hồi" mâu thuẫn với O chọn ngẫu nhiên (xem trên).

**Tổng hợp chỗ thiếu:** không có chỗ nào hoàn toàn "không rút ra được từ trang chiếu". Còn bốn chỗ phải đoán hoặc dễ hiểu sai:
- định nghĩa trạng thái (`L01-2-05`);
- kết luận và mũi tên của hình robot (`L01-2-05`);
- chỗ ván thua dừng (`L01-2-04`);
- nghĩa của "phản hồi" (`L01-2-02`).

---

## Đề xuất lần trước đã được thực hiện đến đâu

| Trang | Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|---|
| `L01-2-01` | viết đủ câu vấn đề | Làm gần đủ | "ghi một ván đã chơi thì không" vẫn thiếu chữ "cần" ở cuối, nhưng đọc được (nit). |
| `L01-2-01` | mũi tên thứ ba "X chọn", đường 4–5–6, "X 6: thắng" | Đã làm | Tốt. Dải bàn cờ giờ kể trọn ván. |
| `L01-2-02` | nhãn "phần thưởng, sau nước đi", "quan sát: thế cờ" | Đã làm (gọn hơn: "thưởng sau nước đi") | Tốt. Chỉ số $t+1$ giờ có lý do trên mặt trang. |
| `L01-2-02` | "hành động (action)" | Đã làm, 29/30 | Tốt. |
| `L01-2-03` | "X thắng…"; dòng "ván dừng: không có $O_2$" | Đã làm | Tốt. Hai chỗ phải đoán của lần trước đã hết. |
| `L01-2-03` | chú giải "X thấy · X chọn" | Không làm (tùy chọn, giữ trần 40) | Chấp nhận được. |
| `L01-2-04` | viết lại câu hỏi; lời giải nói thẳng hiểu nhầm | Đã làm | Lời giải tốt. Câu hỏi "người chơi O đánh ô 9 thắng" vẫn hơi vụng. Vế "ván dừng" của đề xuất bị bỏ, nên chỗ dãy kết thúc phải đoán. |
| `L01-2-05` | hình đối chiếu "X thấy cả bàn" / "robot thấy một ô" | Đã làm | Tốt. Chỗ chuyển `L01-2-04` → `L01-2-05` nay có lý do trên hình. |
| `L01-2-05` | "còn 3 bước"…; mũi tên "phải"; định nghĩa trạng thái có $A_t$ | Đã làm | Mũi tên vẽ thành một mũi tên dài ô 1 → ô 4, lệch với "còn 3 bước". Định nghĩa vẫn thiếu chữ "xác suất" (xem dưới). |
| `L01-2-06` | thay dòng robot bằng hình "cùng quan sát / khác lịch sử" | Đã làm, 24/30 | Tốt. Đây là thay đổi có ích nhất của vòng này. |
| `L01-2-07` | tiêu đề nối lịch sử; nhãn "không chỉ ô 9" | Đã làm | Tốt. |
| `L01-2-08` | fragment kiểm tra + rút ô để vừa 60 | Không làm | Lý do nêu ra là "vượt trần 60" và quyết định "mỗi mạch đúng một câu hỏi". Phương án rút ô chưa được đo. Tính lại theo cách đếm của storyboard: 46 − 3 + 16 = 59/60, vừa trần (xem góp ý). |
| Câu hỏi cho tác giả 1, 2 lần trước | kiểm tra cuối mạch; khái niệm gộp ở `L01-2-02` | Đã quyết (quyết định 4 bản sửa 3) | Câu 2: không trừ điểm. Câu 1: xem mục Câu hỏi cho tác giả. |

Tóm lại, vòng này xử lý gần hết các chỗ phải đoán của lần trước: chỉ số $t+1$, "X thắng", chỗ dừng của ván thắng, vì sao chuyển sang robot, lịch sử của robot, và kết luận "không chỉ ô 9". Chỗ còn hở nằm ở ba nơi: định nghĩa và hình của `L01-2-05`, chỗ kết của ván thua, và phần kiểm tra cuối mạch.

---

## Kiểm trình tự (NT-RL-14)

Mạch 2 là mạch khái niệm. Listing, chạy tay và trang "Bài tập: …" không áp dụng. Xét theo trình tự vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra:

- **Cụm vòng tương tác (`L01-2-01` … `L01-2-04`): đúng.** Vấn đề và ví dụ ở `L01-2-01`, phát biểu ở `L01-2-02`, vận dụng ở `L01-2-03`, kiểm tra ở `L01-2-04`.
- **Cụm trạng thái, quan sát, lịch sử (`L01-2-05`, `L01-2-06`): có vấn đề, trực giác, phát biểu và vận dụng; thiếu kiểm tra.** *(Điểm trừ Mạch dẫn dắt.)*
- **Cụm tín hiệu học (`L01-2-07`, `L01-2-08`): có ví dụ, phát biểu, tính chất; thiếu vận dụng sang tình huống mới và kiểm tra.** Kiểm tra duy nhất của mạch nằm giữa mạch (`L01-2-04`), nên ba khái niệm sau không được kiểm. *(Điểm trừ Mạch dẫn dắt; sửa được trong luật, xem `L01-2-08`.)*
- **Chỗ chuyển `L01-2-06` → `L01-2-07`:** chỉ có tiêu đề làm cầu nối ("Phần thưởng trong lịch sử…"). Như vậy là đủ để không đột ngột, nhưng thân trang không nhắc rằng $R_1$ là một thành phần của $H_t$. Đây là tinh chỉnh, không trừ thêm.

---

## Góp ý theo trang

Thứ tự dưới đây theo mức cần sửa, chỗ cần sửa nhất đứng đầu.

### `L01-2-05` (sửa trước hết)
- **Định nghĩa trạng thái:** "**Định nghĩa.** Trạng thái (state) $S_t$: cùng $A_t$ quyết định xác suất phản hồi."
  - Thêm 2 âm tiết, trang thành 25/30, giữ 4 ký hiệu nội dòng.
  - Câu này khớp với O chọn đều ở mạch 1 và với (4.1) ở mạch 4, vốn cần xác suất các nước của O.
  - Không có chữ "xác suất", sinh viên đọc "$p$ và X 4 quyết định $q$", mâu thuẫn với ba khả năng O 1, O 6, O 9.
- **Hình `robot-four-cells.svg` (mọi nhãn ≤ 5 âm tiết, không tính):**
  - Thay mũi tên dài ô 1 → ô 4 bằng ba mũi tên ngắn ô 1→2, 2→3, 3→4, mỗi mũi tên ghi "phải". Mỗi mũi tên là một bước, khớp "còn 3/2/1 bước" và khớp "phải, phải" ở `L01-2-06`.
  - Ngoặc trên ba chữ "sạch" ở ô 1–3: "cùng quan sát". Ngoặc dưới ba nhãn "còn … bước": "khác trạng thái".
  - Sau sửa, hai hình `L01-2-05` và `L01-2-06` thành một cặp song song: "cùng quan sát, khác trạng thái" rồi "cùng quan sát, khác lịch sử". Sinh viên thấy ngay lịch sử bù lại phần mà quan sát làm mất.
- **Tùy chọn:** điều kiện của $O_t=S_t$ ở Tic-tac-toe ("khi O chọn theo thế cờ") đã có ở ghi chú. Nếu thêm vào trang thì thành 31/30, vượt trần, nên để Mệnh đề 01.14 ở mạch 4 nêu.

### `L01-2-08` (kiểm tra cuối mạch, không thêm trang)
- **Fragment cuối trang:**
  - "**Câu hỏi:** chỉ biết điểm tổng kết cuối kỳ: dạng học nào?" (12)
  - "**Lời giải:** tăng cường." (4)
  - Đây là Bài tập 01.2 (d), một câu vận dụng sang tình huống mới.
- **Rút ô để bù chữ:**
  - "Thứ tự dữ liệu" → "Thứ tự" (−2);
  - "ngay với mỗi mẫu" → "ngay từng mẫu" (−1);
  - "có X 4 mới có $q$" → "$q$ chỉ đến sau $p$" (−1). Ô mới nói đúng ý "thứ tự có vai trò", và tách khỏi hàng "Ai sinh dữ liệu" (nước của X quyết định dữ liệu về sau). Lúc này hai hàng không còn đọc như một.
- **Tổng:** 46 − 4 + 16 = 58/60, cần đo lại bằng `deck_lint.py`. Tiêu đề "So sánh: …" giữ trần 60 dù trang có "Lời giải:".
- Fragment này còn là trạm dừng của mạch: nó kiểm phân biệt nhãn với phần thưởng đến sau cả chuỗi lựa chọn, đúng vế "thắng thua chỉ biết ở cuối ván" của câu hỏi trung tâm.
- Nếu tác giả giữ quyết định "mỗi mạch đúng một câu hỏi", xem Câu hỏi cho tác giả.

### `L01-2-04`
- **Lời giải:** "Nước của người chơi O nằm trong phản hồi, không là $A_1$; ván dừng." Thêm 2 âm tiết. Sinh viên khỏi phải đoán có hay không có $O_1$.
- **Câu hỏi:** "…X đánh ô 1, rồi người chơi O đánh ô 9 và thắng: viết dãy tương tác." Thêm 2 âm tiết. Tổng khoảng 37/40, 2 ký hiệu nội dòng.

### `L01-2-02`
- **Hình:** thêm một ngoặc gom hai mũi tên trả về ("quan sát: thế cờ", "thưởng sau nước đi"), ghi "phản hồi" (2 âm tiết, không tính). Từ "phản hồi" ở `L01-2-00`, `L01-2-04`, `L01-2-05` khi đó có chỗ neo trên hình, không thêm chữ vào trang (29/30).

### `L01-2-00`
- **Dòng dẫn phủ cả mạch:** "Không biết O, ván vẫn viết được thành dãy: X chọn, phần còn lại phản hồi; phần thưởng đến trễ." Khoảng 21/25 âm tiết. Vế sau báo trước cụm tín hiệu học và nối với câu hỏi trung tâm.
- **Dòng khóa:** "tác tử · môi trường · trạng thái · lịch sử · phần thưởng". Lịch sử là khái niệm mà mạch 4 dùng làm miền của chính sách.

### `L01-2-06` (nit)
- Trong mô tả hình, "dãy bốn ô vẽ lại hai lần chồng lên nhau" dễ bị dựng thành hai lớp đè lên nhau. Nên ghi "hai hàng, trên và dưới", mỗi hàng một robot.

### `L01-2-01` (nit)
- "Cây trò chơi cần biết O, ghi một ván đã chơi thì không cần." Trang thành 26/30.

---

## Câu hỏi cho tác giả

1. **"Mỗi mạch đúng một Câu hỏi:" (quyết định 4 bản sửa 3) có phải luật cố định của học phần không?** Luật cố định chỉ đòi một "Câu hỏi:" cho mỗi mạch thuật toán. Với mạch khái niệm, trình tự đòi kiểm tra sau phát biểu và vận dụng.
   - Nếu quyết định 4 chỉ là lựa chọn của bài này: fragment ở `L01-2-08` vừa trần (58/60) và nên thêm. Điểm trừ Mạch dẫn dắt tính đầy đủ cho tới khi sửa.
   - Nếu đó là luật: có hai cách kiểm tra không cần nhãn "Câu hỏi:".
     - Ở `L01-2-08`: hiện cột "Ván từ $p$" theo từng ô sau cột "Học có giám sát", để sinh viên đoán trước.
     - Ở `L01-2-06`: hiện các nhãn dưới hình ("chưa đi phải", "phải, phải", "khác lịch sử") bằng fragment, sau khi "cùng quan sát" đã hiện.

     Cả hai cách đều yếu với người tự đọc. Khi đó báo cáo này coi phần còn thiếu là không sửa được trong luật và không tính.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8 (lên 8,5): mục đích ba cụm kể lại được từ trang, nhưng dòng dẫn `L01-2-00` chỉ phủ cụm đầu và mạch không có trạm dừng nối cụm tín hiệu học với vế "thắng thua chỉ biết ở cuối ván". |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8 (lên 8,5, áp cho cơ chế khái niệm): vòng tương tác và lịch sử kể được ý tưởng, các bước, lý do, nhưng định nghĩa trạng thái ở `L01-2-05` ("quyết định phản hồi") dễ đọc sai khi O chọn ngẫu nhiên. |
| Mạch dẫn dắt | 8,5 | Mốc 8 (lên 8,5): các chỗ chuyển nay đều có lý do (hình đối chiếu ở `L01-2-05`, tiêu đề ở `L01-2-07`), nhưng trình tự lệch vì hai cụm sau không có kiểm tra, dù fragment ở `L01-2-08` vừa trần. |
| Trực quan hóa | 8,5 | Mốc 8 (lên 8,5): mọi quá trình và so sánh đều được vẽ, nhưng hình `L01-2-05` chưa ghi kết luận "khác trạng thái" và mũi tên "phải" một nét lệch với "còn 3 bước". |
| Liên kết ví dụ–toán | 8,5 | Mốc 8 (lên 8,5): dãy và $H_t$ có nghĩa từng số hạng kèm dòng thay số, nhưng $S_t$ chưa có nghĩa đúng trên ví dụ (thiếu "xác suất"), và chỗ kết của ván thua ở `L01-2-04` phải đoán. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: mỗi kết luận (nước O thuộc môi trường, quan sát ít hơn trạng thái, lịch sử phân biệt, phần thưởng không chỉ ô 9, bốn khác biệt) đều có trực giác trên ví dụ và lý do trên mặt trang; điều kiện của $O_t=S_t$ chỉ là tinh chỉnh. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8 (lên 8,5): lịch sử, phần thưởng trễ và "X 1 thì không gặp $q$" nối thẳng sang chính sách, lợi tức và thăm dò, nhưng định nghĩa trạng thái bỏ mất tính ngẫu nhiên của phản hồi, vốn là chỗ (4.1) ở mạch 4 và mạch 5 dựa vào. |
