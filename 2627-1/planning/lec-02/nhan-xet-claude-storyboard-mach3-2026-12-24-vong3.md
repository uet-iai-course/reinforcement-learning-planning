# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Tính Markov và quá trình quyết định Markov hữu hạn", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 15 trang (L02-3-01, L02-3-02, L02-3-03, L02-3-04, L02-3-05, L02-3-06, L02-3-07, L02-3-08, L02-3-09, L02-3-10, L02-3-00, L02-03-00, L02-03-04, L02-03-06, L02-05-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach3-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Tính Markov và quá trình quyết định Markov hữu hạn", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài khái niệm này, theo các điểm sau:
- Bài không có thuật toán chính.
- Mạch mở đầu nêu bài toán, ví dụ chung (xe đua) và ứng dụng thực tế có nguồn.
- Các mạch khái niệm đi theo vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra.
- Mỗi mạch nội dung có một "Câu hỏi:".
- Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối.
- $v_\pi$, $q_\pi$ tính không qua phương trình Bellman, vì phương trình này thuộc Bài 03.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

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
- Trang tiêu đề mạch (NT-RL-18, 2026-12-23): chỉ số và tên mạch cùng dòng từ khóa (≤ 5 cụm, là kiến thức nắm được sau mạch); không có dòng dẫn. Không trừ điểm vì trang này thiếu câu dẫn: ý cốt lõi của mạch nằm ở ghi chú diễn giả, mà ghi chú diễn giả không được gửi chấm.
- Quyết định đã chốt của điều phối viên (thay tác giả, NT-RL-17), có hiệu lực như luật; không hỏi lại, không trừ điểm vì chúng:
  - Bài 01–03 là bài khái niệm. Mạch khái niệm (vd. phân tích một bước của Bài 01) không phải thuật toán chính, nên không đòi đủ vòng thuật toán. Bảng ở mạch Tổng kết vẫn được xếp nó thành một hàng phương pháp.
  - Một cặp khái niệm đối lập (có/phi mô hình) và "vòng tương tác" (tác tử, môi trường, các tín hiệu) mỗi thứ tính là một phần tử mới.
  - Ví dụ phụ để minh họa một khái niệm mà ví dụ chung không thể hiện được (vd. robot dãy bốn ô ở Bài 01 cho trạng thái khác quan sát) được phép như một hình kết quả, không tính tay.
  - Trang đánh giá của bài khái niệm được gộp điểm dừng, chệch–phương sai, chi phí vào một trang "Hội tụ: …". Trang "Hội tụ: …" hay "Ý tưởng chứng minh: …" có hình thì trần 40, không hình thì trần 50.
  - Tên trò chơi giữ đúng như ghi chú (Tic-tac-toe, backgammon là tên riêng).
  - Một mệnh đề có nhiều câu (a), (b) tính là một phần tử mới.
  - Bài khái niệm không có thuật toán (vd. Bài 02): ở mạch mở đầu, "Hiểu trực quan thuật toán" chấm theo cách đặc tả bài toán. Bảng tổng kết giữ ba cột `Kết quả | Giả thiết không được bỏ | Công thức` (CLAUDE.md của học phần). Giới hạn của bài nêu ở trang trả lời câu hỏi trung tâm, không bắt buộc thành cột riêng.
  - Trang có tiêu đề "So sánh …", "Tổng kết: …", "Bảng …" vẫn được trần 60 khi có hình; nhãn hình dài hơn 5 âm tiết vẫn tính vào số đếm.
  - Mặt trang được nêu một giới hạn cụ thể của công cụ vừa học (vd. "chính sách tổng quát: chưa tính tay được"). Không được nêu tên hay số hiệu bài sau.
  - Ví dụ phản chứng dựng trên chính ví dụ chung (vd. cửa sổ quan sát trên đèn báo) là một lần dùng lại ví dụ chung (TB25).

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-3-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc xong storyboard mạch 3, nhận xét vòng trước, phần chung và các mục 3.1–3.3 của ghi chú. Báo cáo đầy đủ ở dưới.

# Nhận xét bản sửa storyboard Mạch 3, Bài 02: "Tính Markov và quá trình quyết định Markov hữu hạn" (L02-3-00 … L02-3-10)

Không có ảnh đính kèm. Nội dung hình được đọc từ phần mô tả trong `storyboard-mach.md`, gồm cả các "lệnh sửa bản 3". Tôi đối chiếu với `ghi-chu.md` (Ví dụ 02.3–02.5, Định nghĩa 02.4, 02.7, 02.8, Mệnh đề 02.5, Nhận xét 02.6). Mọi số đếm âm tiết tôi đề xuất là ước tính, cần đo lại bằng `dem_mat_do.py`.

---

## Kể lại như sinh viên

### 1. Ý đồ của mạch

"Người lái chỉ thấy đèn: đèn tắt ở Mát và Nóng, sáng ở Quá nhiệt. Hai lịch sử cùng kết thúc bằng đèn tắt và cùng lái nhanh tiếp. Lịch sử 'đèn tắt, chậm, thưởng 1, đèn tắt' chắc chắn đang ở Mát, nên đèn sáng với xác suất 0. Lịch sử 'đèn tắt, nhanh, thưởng 2, đèn tắt' thì không biết xe ở Mát hay Nóng, vì cả hai nhánh đều cho thưởng 2 và đèn tắt, nên xác suất là ½. Như vậy đèn không đủ để dự báo. Mạch đặt ra tiêu chuẩn: cùng biểu diễn thì phải cùng dự báo, gọi là tính Markov. Lịch sử đầy đủ và quan sát đầy đủ luôn đạt tiêu chuẩn này. Đèn hỏng ở bước 'cùng quan sát thì cùng trạng thái'. Giữ hai quan sát cuối cũng không cứu được. Mức nhiệt có tính Markov, nên luật của xe viết được thành hàm $p$ bốn biến. Từ $p$ suy ra xác suất chuyển và phần thưởng kỳ vọng. Bộ (tập trạng thái, tập hành động, $p$) là MDP hữu hạn. Dù người lái chỉ thấy đèn, môi trường vẫn là MDP đó."

So với vòng trước, sinh viên kể lại được trọn mạch, kể cả chỗ chuyển sang cửa sổ ("lịch sử dài dần, cần kích thước cố định"). Còn ba chỗ phải đoán:

- **Vì sao mọi cửa sổ kích thước cố định đều hỏng, không riêng $m=2$.** Không rút ra được từ trang chiếu (L02-3-06). Mặt trang và hình chỉ cho phản ví dụ với $m=2$. Nhãn "nhanh: ở ngoài" có gợi ý nhưng không nói rằng tăng $m$ chỉ đẩy lần nhanh ra xa hơn. Sinh viên có thể nghĩ "lấy $m=3$ là xong".
- **Vì sao có tính Markov thì "giá trị ghi theo mức nhiệt".** Không rút ra được từ trang chiếu (L02-3-03). Bài này chưa định nghĩa giá trị, nên sinh viên chép lại được câu này nhưng không giải thích được.
- **Vì sao chuyển từ chuyện đèn và cửa sổ sang mức nhiệt.** L02-3-07 mở bằng "Mức nhiệt có tính Markov". Điều sinh viên đoán được là: đèn hỏng, nhưng luật của *môi trường* vẫn viết theo mức nhiệt. Trên mặt trang không có câu nào đánh dấu bước chuyển từ "cái tác tử thấy" sang "luật của môi trường" (L02-3-06 → L02-3-07).

### 2. Các phương pháp

Bài không có thuật toán. Sinh viên cần kể lại được bốn cách làm.

**(a) Kiểm tính Markov bằng một cặp lịch sử** (L02-3-01, L02-3-02)
- *Ý tưởng:* tìm hai lịch sử cùng biểu diễn. Nếu dự báo bước sau khác nhau thì biểu diễn không có tính Markov.
- *Các bước bằng lời:* đọc bốn ô của mỗi lịch sử theo nhãn cột "đèn · lái · thưởng · đèn". Theo các cạnh có nhãn "chắc chắn, thưởng 1" và "½, thưởng 2", suy ra xe có thể đang ở đâu. Dùng cạnh "Nóng–nhanh → Quá nhiệt" để tính xác suất đèn sáng. So sánh hai kết quả.
- *Kể được:* nhãn thưởng trên hai cạnh Mát–nhanh nay cho lý do lịch sử không phân biệt được hai nhánh. Chú thích "0: tắt, 1: sáng" làm $O_2=1$ ở L02-3-02 có nghĩa. Hàng đối chứng "thấy mức nhiệt: Mát → 0, Nóng → 1" cho thấy một biểu diễn đạt trông thế nào.
- *Phải đoán (nhỏ):*
  - Số ½ đi qua bước trung gian "xe đang ở Nóng với xác suất ½", nhưng hình không có cột "xe ở".
  - Phần thưởng $-10$ trong dòng thay số ở L02-3-02 không có nhãn trên cạnh Nóng–nhanh của ô đồ thị. Sinh viên phải nhớ từ mạch 1.
- *Vì sao giải được vấn đề:* dòng "Trực quan. Cùng biểu diễn thì cùng dự báo." cùng dòng thay số $0\ne\tfrac12$ đủ để kể lại.

**(b) Mệnh đề: lịch sử và quan sát đầy đủ luôn đạt** (L02-3-03, L02-3-04)
- Phần (a): cùng biểu diễn thì là cùng một lịch sử. Phần (b): cùng quan sát thì cùng trạng thái, và "trạng thái và hành động đủ dự báo bước sau" (dòng Nhắc lại).
- Câu hỏi "đèn báo hỏng ở phần nào" và lời giải "phần (b), Mát và Nóng cùng đèn tắt" kể được trọn vẹn.
- Chỗ phải đoán duy nhất là dòng "Ý nghĩa:" (xem mục 1).

**(c) Phân loại quan sát đầy đủ và một phần** (L02-3-05)
- Nay có tiêu chí ("Một phần: hai trạng thái khác nhau cho cùng quan sát") và câu giao việc. Sinh viên xếp được sáu thẻ theo quy tắc.
- Thẻ cờ vua có "kèm quyền nhập thành", nên tránh được lỗi xếp sai.
- *Phải đoán (nhỏ):* các thẻ nhóm "một phần" không chỉ ra *hai trạng thái nào* trùng quan sát. Ví dụ ở thẻ robot hút bụi, sinh viên áp tiêu chí theo cảm giác chứ không kiểm được trên thẻ.

**(d) Cửa sổ quan sát** (L02-3-06)
- *Ý tưởng:* chỉ giữ $m$ quan sát cuối để có kích thước cố định.
- *Phản ví dụ:* dải "chậm, chậm" và dải "nhanh, chậm" có cùng khung "tắt │ ch, 1 │ tắt", nhưng cho xác suất đèn sáng 0 và ¼. Câu "$m$ quan sát cuối" nay khớp với khung trong hình. Mâu thuẫn của vòng trước đã hết.
- *Phải đoán:*
  - **Bước từ "Nóng: ½" sang "Nóng: ¼".** Cần biết từ Nóng, lái chậm ở lại Nóng với xác suất ½ (còn từ Mát, lái chậm chắc chắn ở Mát). Trang này không có thông tin đó, và ô đồ thị ở L02-3-01 không ghi nhãn cạnh Nóng–chậm. **Không rút ra được từ trang chiếu (L02-3-06).**
  - **Kết luận "mọi $m$ cố định đều hỏng".** Không rút ra được từ trang chiếu (L02-3-06), như đã nêu ở mục 1.
  - Khung cửa sổ bao cả ô "ch, 1", trong khi câu định nghĩa chỉ nói "$m$ quan sát cuối". Sinh viên không chắc cửa sổ có kèm hành động và thưởng không. Phản ví dụ vẫn đúng theo cả hai cách đọc, nên đây là tinh chỉnh.

**(e) Lập hàm động lực, suy ra hai đại lượng, đặc tả MDP** (L02-3-07 … L02-3-09)
- *Ý tưởng:* mức nhiệt có tính Markov và luật không đổi theo bước ("luôn ½", "$\forall t$"). Vì vậy luật của xe là một bảng bốn biến.
- *Các bước:* đọc $p(s',r\mid s,a)$. Cộng theo thưởng để ra xác suất chuyển (bảng ba hàng M, N, Q, mỗi cột cộng bằng 1). Lấy trung bình thưởng theo xác suất để ra $r(s,a)$. Gom tập trạng thái, tập hành động và $p$ thành MDP.
- *Phải đoán:*
  - **Phép "gộp theo $r$" làm gì trên xe đua.** Mỗi trạng thái kế chỉ đi với một mức thưởng, nên tổng chỉ có một số hạng. Không rút ra được từ trang chiếu (L02-3-08).
  - **Vì sao $\mathrm Q\notin\mathcal S$**, trong khi bảng ở trang trước có hàng $p(\mathrm Q\mid s,a)$. Mặt trang không nói Quá nhiệt là trạng thái kết thúc, chỉ xuất hiện làm trạng thái kế. **Không rút ra được từ trang chiếu (L02-3-09).**

### 3. Các công thức chính

**Đẳng thức tính Markov** (L02-3-02)
- (1) là dự báo phần thưởng và biểu diễn kế khi biết lịch sử $h$ và hành động $a$. (2) là cùng đại lượng với lịch sử $h'$. Hai lịch sử có cùng biểu diễn thì (1) phải bằng (2), với mọi $t,a,r,x'$.
- Dòng thay số nay đủ $R_2=-10$, $O_2=1$. Kể lại được.
- Còn một bước sinh viên phải tự nối: định nghĩa viết $X_{t+1}$, dòng thay số viết $O_2$. Mặt trang không ghi $X_t=O_t$, mà phải nhớ nhãn "biểu diễn: đèn" ở trang trước. Dòng thay số cũng không mang nhãn (1), (2), nên sinh viên tự ghép vế trái với $h$.

**$p(s',r\mid s,a)$** (L02-3-07)
- Bốn nhãn và dòng $p(\mathrm N,2\mid\mathrm M,\mathrm{nh})=\tfrac12$ đủ để kể mỗi biến là gì.
- Vế phải bỏ được lịch sử vì "mức nhiệt có tính Markov". Bỏ được $t$ vì "luôn" và "$\forall t$". Kể lại được trọn.

**$p(s'\mid s,a)=\sum_r p(s',r\mid s,a)$** (L02-3-08)
- Chú giải "gộp theo $r$" cho biết phép tính làm gì. Bảng ba hàng cho kết quả và mỗi cột cộng bằng 1.
- Trên ví dụ, tổng không làm việc gì thấy được. Không rút ra được từ trang chiếu (L02-3-08) vì sao các ô ½ trùng với $p(\cdot,2\mid\cdot)$ ở trang trước.

**$r(s,a)=\sum_{s',r} r\,p(s',r\mid s,a)$** (L02-3-08)
- Chú giải "trung bình theo xác suất" và ô $2\cdot\tfrac12+2\cdot\tfrac12=2$ nằm ngay dưới hai số ½ của hàng M và hàng N. Sinh viên ghép được số hạng nào ứng với nhánh nào. L02-3-10 củng cố đúng công thức này. Kể lại được.

**Bộ $(\mathcal S,\mathcal A,p)$** (L02-3-09)
- $\mathcal S=\{\mathrm M,\mathrm N\}$, $\mathcal A=\{\mathrm{ch},\mathrm{nh}\}$, $p$ là bảng vừa lập ("Bảng động lực mô tả môi trường"). Đọc được.
- Vì sao $\mathrm Q\notin\mathcal S$: không rút ra được từ trang chiếu (L02-3-09).

---

## Đối chiếu với nhận xét trước

| # | Đề xuất trước | Thực hiện | Đánh giá |
|---|---|---|---|
| A1 | L02-3-01: nhãn thưởng trên cạnh, cạnh Mát–chậm, tên bốn ô, mã 0/1, cột "xe ở" | Có "½, thưởng 2", "chắc chắn, thưởng 1", nhãn cột "đèn · lái · thưởng · đèn", chú thích "0: tắt / 1: sáng". Nhãn dài còn 0. **Chưa có** cột "xe ở". | **Tốt.** Đường tính ½ nay rút ra được. Còn thiếu bước trung gian "½ Nóng" và nhãn "thưởng −10" trên cạnh Nóng–nhanh. |
| A2 | L02-3-06: sửa định nghĩa, khung đúng, đường tính ¼, câu nối về kích thước cố định | "$m$ quan sát cuối"; hàng tiêu đề $O_0 \dots O_2$; khung bao đúng $(O_1,A_1,R_2,O_2)$, nhãn "m = 2"; "nhanh: ở ngoài"; "Nóng: ½ → ¼"; câu nối "Lịch sử dài dần, cần kích thước cố định". **Chưa có** nhãn "Nóng–chậm: ½ ở lại". | **Tốt.** Lỗi mâu thuẫn đã hết. Còn thiếu một thừa số của ¼ và câu chốt cho mọi $m$. |
| A3 | L02-3-05: tiêu chí, câu giao việc, đủ thẻ, thẻ cờ vua có điều kiện | Đủ cả bốn | **Tốt.** Chỉ còn tinh chỉnh tên thuật ngữ ("Một phần:") và chỉ ra hai trạng thái trùng quan sát trên thẻ. |
| A4 | L02-3-02: "mọi lịch sử có", câu nối ngắn, "$\forall$" trong công thức hiển thị, thêm $R_2=-10$ | Đủ cả bốn | **Tốt.** |
| A5 | L02-3-07: con số lên trước định nghĩa, thêm $\forall t$ | Đủ cả hai ("luôn ½, thưởng 2"; "$\forall t$") | **Tốt.** Còn dòng "Thay số:", một nhãn ngoài danh sách được phép (B2). Chưa có câu nêu bước chuyển sang luật của môi trường (A3 dưới đây). |
| A6 | L02-3-09: thay số bộ ba có $\mathrm Q\notin\mathcal S$, gộp "Lưu ý" | Đủ cả hai | **Tốt** về chữ. Nhưng $\mathrm Q\notin\mathcal S$ đứng không có lý do (A4 dưới đây). |
| A7 | L02-3-08: bảng ba hàng; dòng "mỗi $s'$ một thưởng" | Bảng ba hàng đã có. **Chưa thêm** dòng giải thích tổng theo $r$. | **Một phần.** |
| B | L02-3-03 "dự báo và giá trị"; L02-3-08 $r$ trùng ký hiệu | Chưa làm, do trang đã ở 40/40 | Chấp nhận được. Tôi đề xuất một cách khác, không tốn âm tiết (B1). |
| Hỏi | L02-3-10 có kiểm cả $p(s'\mid s,a)$ không | Giữ câu hỏi chỉ về $r$. Câu nối cuối đổi thành "Lái chậm mãi, tổng vô hạn." | Quyền chọn của tác giả. Câu nối mới mở đúng sang mạch 4. |

Nhìn chung, mọi đề xuất loại A của vòng trước đã được làm, phần lớn đúng tinh thần. Hai chỗ còn hở là các nhãn hình nhỏ: "Nóng–chậm: ½ ở lại" (A2) và dòng tổng theo $r$ (A7).

---

## Kiểm trình tự học phần (NT-RL-14) cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | **Đạt.** Không có listing hay trang chạy tay. `data-buoc` chỉ gồm `tieu-de-mach`, `vi-du`, `khac`, `tinh-chat`, `y-tuong-chung-minh`, `cau-hoi`. |
| Mở đầu nêu bài toán, ví dụ xe đua, ứng dụng có nguồn | **Đạt** ở mạch 1 (`L02-1-05` … `L02-1-08`; Szepesvári 2010, Gymnasium 1.4.0), theo `storyboard-chung.md`. |
| Khái niệm 1 (tính Markov): vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Đạt.** Vấn đề và ví dụ có số ở L02-3-01; phát biểu ở L02-3-02, L02-3-03; câu hỏi bước then chốt ở L02-3-04; vận dụng ở L02-3-05 (tự xếp thẻ) và L02-3-06 (phản ví dụ). |
| Khái niệm 2 (hàm động lực → MDP) | **Lệch nhẹ ở bước "vấn đề".** Thứ tự ví dụ có số → phát biểu nay đúng (L02-3-07). Nhưng chưa có câu nêu vấn đề của khái niệm 2: tác tử thấy gì không quyết định luật của môi trường, và luật đó viết theo mức nhiệt. Trừ ở "Mạch dẫn dắt" (A3). |
| Mỗi mạch nội dung có một "Câu hỏi:" | **Đạt** (L02-3-04, L02-3-10). |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Không thuộc mạch này. Bài tập nằm ở `L02-6-12`, `L02-6-13`. **Đạt.** |
| $v_\pi$, $q_\pi$ không tính qua phương trình Bellman | Mạch 3 không tính $v_\pi$, $q_\pi$. Câu "giá trị ghi theo mức nhiệt" chỉ là lời hứa, không phải phép tính. **Không lệch.** |

---

## Góp ý theo trang

### A. Chỗ sinh viên chưa kể lại được (sửa trước)

**A1. L02-3-06: thừa số còn thiếu của ¼ và câu chốt cho mọi $m$** (Hiểu trực quan; Ý đồ; Liên kết ví dụ–toán)
- Trong `window-aliasing.svg`, đặt nhãn "Nóng–chậm: ½ ở lại" dưới ô "ch, 1" của dải dưới (5 âm tiết, không tính vào số đếm). Đường tính trên dải dưới khi đó đọc được trọn: "Nóng: ½" → nhân ½ → "Nóng: ¼" → "đèn sáng: ¼".
- Cạnh nhãn "nhanh: ở ngoài", thêm nhãn "m lớn hơn vẫn hỏng" (5 âm tiết). Nếu muốn rõ hơn, vẽ thêm một dải mờ phía dưới: chèn thêm một ô "ch, 1" trước khung, ô "nh, 2" lùi thêm một ô. Dải mờ cho thấy tăng $m$ chỉ cần đẩy lần nhanh ra xa hơn.
- Ghi nhãn trên khung cửa sổ "kèm lái, thưởng" (4 âm tiết). Câu "$m$ quan sát cuối" và khung khi đó khớp nhau hoàn toàn, theo đúng Nhận xét 02.6.
- Số đếm mặt trang không đổi (28/30), vì mọi nhãn mới ≤ 5 âm tiết.

**A2. L02-3-09: vẽ quan hệ môi trường và quan sát, đồng thời giải thích Quá nhiệt** (Trực quan hóa; Liên kết ví dụ–toán; Ý đồ)
- Đề xuất một hình nhỏ thay cho phần lớn dòng "Lưu ý:".
  - *Khung trái "môi trường":* đồ thị ba nút M, N, Q. Q vẽ nét đôi, nhãn "kết thúc, ngoài S". Nhãn khung "MDP: (S, A, p)".
  - *Hai mũi tên sang phải:* mũi tên trên mang nhãn "thấy mức nhiệt", tới khung tác tử "quan sát đầy đủ". Mũi tên dưới đi qua biểu tượng đèn, nhãn "chỉ thấy đèn", tới khung tác tử "quan sát một phần".
  - Mọi nhãn ≤ 5 âm tiết.
- Mặt trang giữ câu nối (7), dòng "Định nghĩa." (10) và một dòng ngắn "**Lưu ý:** MDP là của môi trường." (7). Ước tính khoảng 24/30, trang có hình.
- Hình này trả lời cùng lúc hai câu hỏi còn hở: vì sao $\mathrm Q\notin\mathcal S$, và vì sao chỉ thấy đèn thì môi trường vẫn là MDP.
- Nếu không muốn vẽ hình: thêm vào L02-3-08 dòng "Q kết thúc: chỉ là trạng thái kế." (khoảng 8 âm tiết). Khi đó dòng ở A5 phải rút lại cho vừa trần 40.

**A3. L02-3-07: nêu bước chuyển sang luật của môi trường** (Mạch dẫn dắt; Ý đồ)
- Viết lại dòng "Trực quan." thành: "**Trực quan.** Đèn không Markov, mức nhiệt thì có: Mát–nhanh sang Nóng luôn ½, thưởng 2." (khoảng +2 âm tiết). Câu này nối trực tiếp với L02-3-04 và L02-3-06 (đèn hỏng, cửa sổ hỏng), rồi quay sang mức nhiệt. Bước "vấn đề" của khái niệm 2 khi đó có trên mặt trang.
- Đưa dòng "Thay số: …" thành công thức hiển thị thứ hai $p(\mathrm N,\tA2\mid\mathrm M,\mathrm{nh})=\tfrac12$, không nhãn (khoảng −3 âm tiết). Ước tính 35/40. Cách này cũng bỏ được nhãn "Thay số:" (xem B2).

**A4. L02-3-08: cho tổng theo $r$ một nghĩa trên ví dụ** (Liên kết ví dụ–toán)
- Thêm dòng: "Mỗi $s'$ một mức thưởng: tổng theo $r$ một số hạng." Khoảng 9 âm tiết và 2 ký hiệu nội dòng; trang lên khoảng 38/40, đủ đúng 4 ký hiệu nội dòng.
- Nếu đã làm A2 bằng hình thì dòng này vừa trần. Nếu chọn phương án chữ cho Quá nhiệt ở A2 thì phải rút hai dòng lại, ví dụ bỏ tên tiếng Anh khỏi dòng thứ hai vì đã có ở tiêu đề. Cần đo lại.

### B. Tinh chỉnh

- **B1. L02-3-03:** đổi "**Ý nghĩa:** giá trị ghi theo mức nhiệt." thành "**Ý nghĩa:** thấy mức nhiệt là đủ." Số âm tiết như nhau, vẫn 40/40. Câu mới là điều sinh viên giải thích được bằng phần (b), và dẫn thẳng sang dòng "Trực quan." của L02-3-07. Ý "giá trị theo trạng thái" thuộc mạch 5.
- **B2. L02-3-07:** "Thay số:" không nằm trong danh sách nhãn được phép. Cách sửa là A3: đưa dòng này thành công thức hiển thị.
- **B3. L02-3-02:**
  - Viết công thức thay số thành một khối `aligned` hai dòng, gắn lại nhãn $\underbrace{\cdots}_{(1)}=0$ và $\underbrace{\cdots}_{(2)}=\tfrac12$.
  - Thêm dòng đầu của khối: $X_t=O_t,\ a=\mathrm{nh},\ r=-10,\ x'=1$. Sinh viên khi đó thấy từng biến của "$\forall t,a,r,x'$" được gán giá trị nào, và $O_2$ thay cho $X_2$.
  - Công thức hiển thị không tính vào số đếm. Khối hai dòng cũng tránh tràn ở 390 px; hiện chỉ công thức thứ nhất có ghi chú ngắt dòng.
- **B4. L02-3-01:**
  - Đảo thứ tự hai dòng: luật đèn ("Đèn tắt ở Mát, Nóng, sáng ở Quá nhiệt.") đứng trước, câu kết quả đứng sau. Như vậy tiền đề có trước kết luận.
  - Trong hình, thêm cột hẹp "xe ở" giữa lịch sử và cột P: "Mát" / "½ Nóng".
  - Ghi "thưởng −10" trên cạnh Nóng–nhanh, để $R_2=-10$ ở L02-3-02 có nguồn.
  - Mọi nhãn ≤ 5 âm tiết, số đếm không đổi.
- **B5. L02-3-05:**
  - "Một phần: …" thành "Quan sát một phần: …" (+2, khoảng 31/60), để gọi đúng tên thuật ngữ.
  - Ở lớp nhãn nhóm (fragment), mỗi thẻ nhóm "một phần" thêm một nhãn chỉ hai trạng thái trùng quan sát: "Mát, Nóng: cùng tắt"; "có địch / không: cùng sương"; "hai góc phòng giống nhau". Sinh viên khi đó kiểm được cách xếp của mình bằng đúng tiêu chí trên trang.
- **B6. L02-3-04 (tùy chọn, cho Trực quan hóa):** quá trình chứng minh hiện viết bằng chữ. Có thể vẽ thay hai dòng "Phần (a)", "Phần (b)":
  - Chuỗi ô "cùng quan sát" → "cùng trạng thái" → "cùng dự báo". Mũi tên thứ nhất mang nhãn "(b): O = S", mũi tên thứ hai mang nhãn "Nhắc lại".
  - Ô nhỏ bên cạnh: "(a) cùng lịch sử".
  - Lớp fragment hiện cùng "Lời giải:": dấu gạch đỏ trên mũi tên thứ nhất, nhãn "đèn tắt: Mát hay Nóng".
  - Trang có hình được trần 40. Bỏ hai dòng chữ (khoảng 19 âm tiết), trang còn khoảng 29/40.
- **B7. L02-3-08:** $r$ vừa là mức thưởng vừa là tên hàm $r(s,a)$. Nếu còn chỗ, chú giải (2) ghi "trung bình mức thưởng theo xác suất".

### C. Đồng bộ storyboard (không lên mặt trang, nhưng người dựng deck sẽ đọc)

- `storyboard-chung.md`, bảng ký hiệu: dòng "cửa sổ quan sát" vẫn ghi "$m$ bước gần nhất". Cần sửa thành "$m$ quan sát cuối, kèm lái và thưởng".
- `storyboard-chung.md`, bảng NT31: dòng của L02-3-07 vẫn ghi "mỗi cạnh đồ thị là một xác suất". Cần đổi theo dòng "Trực quan." hiện tại.
- "Chu trình khái niệm" của mạch ghi trực giác của khái niệm 2 gồm "đồ thị", nhưng L02-3-07 không có đồ thị. Nên sửa ghi chú này cho khớp.
- Ở L02-3-01 và L02-3-06, mô tả hình gồm hai lớp (bản sửa và lệnh sửa bản 3), có chỗ chồng nhau ("cửa sổ giống nhau" và "m = 2"). Nên gộp thành một danh sách phần tử cuối cùng cho mỗi hình, để người vẽ không phải đoán lớp nào thắng.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Mọi đề xuất ở trên đều nằm trong trần đã ước tính và không thêm trang.

Câu hỏi để chọn hướng, không ảnh hưởng điểm: ở A2, tác giả muốn hình môi trường và quan sát ở L02-3-09 (giải quyết cả Quá nhiệt lẫn quan hệ môi trường–tác tử, trang chuyển sang trần 30), hay giữ trang chữ và đưa dòng về Quá nhiệt sang L02-3-08?

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mạch kể lại được từ vấn đề đèn báo tới MDP; còn thiếu câu chốt "mọi $m$ cố định đều hỏng" (L02-3-06), và dòng "giá trị ghi theo mức nhiệt" ở L02-3-03 chưa giải thích được. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: cách kiểm tính Markov, cách phân loại và cách lập $p$ đều kể được bằng lời; còn bước ½ → ¼ thiếu thừa số Nóng–chậm (L02-3-06) và tổng theo $r$ không làm việc trên ví dụ (L02-3-08). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: trình tự khái niệm 1 đúng, khái niệm 2 đã có số trước định nghĩa; còn một chỗ chuyển L02-3-06 → L02-3-07 thiếu câu nêu vấn đề (lệch nhẹ NT-RL-14), sửa được bằng một câu. |
| Trực quan hóa | 8 | Mốc 8: hình L02-3-01, L02-3-05 và L02-3-06 mang ý chính; quan hệ môi trường–quan sát–tác tử (L02-3-09) và chuỗi chứng minh (L02-3-04) vẫn chỉ viết bằng chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: đẳng thức Markov, $p$ và $r(s,a)$ có chú giải và dòng thay số; tổng theo $r$ (L02-3-08) và $\mathrm Q\notin\mathcal S$ (L02-3-09) chưa có nghĩa trên ví dụ. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: Mệnh đề có hàng đối chứng làm trực giác và ý tưởng chứng minh đủ tiền đề; phản ví dụ cửa sổ chỉ chứng minh cho $m=2$, chưa có lý do bằng lời cho mọi $m$. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: tính Markov của mức nhiệt và "luôn", "$\forall t$" sinh ra dạng bốn biến của $p$, rồi tới hai đại lượng và MDP; còn bước loại Q khỏi $\mathcal S$ không gắn với tính chất nào đã nêu. |
