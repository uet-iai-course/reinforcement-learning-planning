# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Mẫu chuyển và ranh giới tác tử–môi trường", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 13 trang (L02-2-01, L02-2-02, L02-2-03, L02-2-04, L02-2-05, L02-2-06, L02-2-07, L02-2-00, L02-02-00, L02-02-02, L02-02-03, L02-02-01, L02-03-09).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach2-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Mẫu chuyển và ranh giới tác tử–môi trường", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-2-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 2 "Mẫu chuyển và ranh giới tác tử–môi trường" (Bài 02, bản 3)

Tài liệu đã đọc: `storyboard-mach.md` (bản 3), `nhan-xet-truoc.md` (nhận xét vòng 2), `storyboard-chung.md` và mục 1–2 của `ghi-chu.md`. Mục "Kể lại" chỉ dựa vào mục "Mặt trang" và mô tả hình. Mô tả hình được đọc theo nghĩa: bản gốc cộng với "lệnh sửa bản 3".

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

"Mạch 1 cho tôi đồ thị xe đua ba trạng thái. Mạch này ghi tương tác của xe theo từng bước:
- một bước có bốn đại lượng (mẫu chuyển);
- tách thứ người lái chọn khỏi thứ môi trường trả (ranh giới);
- nối các bước thành quỹ đạo M→N→M→N→Q;
- hỏi lượt dừng theo cách nào (kết thúc hay cắt lượt) và có luôn dừng không (theo lượt hay tiếp diễn)."

**Vì sao cần:** trang mở mạch chỉ cho một lý do: "Luôn chậm: $G_0=1+1+\cdots$, không có bước cuối, nên ghi từng bước". Tôi hiểu vế đầu: lượt có thể không dừng. Nhưng vì sao "không có bước cuối" lại buộc phải "ghi từng bước", và vì sao phải có chỉ số $t+1$, thì **không rút ra được từ trang chiếu (L02-2-01)**. Lý do thật nằm ở ghi chú: đồ thị chưa cho biết đại lượng nào đến trước và mang chỉ số nào. Trên trang, lý do này chỉ lộ ra muộn, ở dòng "Trực quan." của L02-2-02.

### 2. Các thao tác khái niệm (bài không có thuật toán)

**a) Ghi một bước thành mẫu chuyển (L02-2-01, L02-2-02).** Kể được.
- Ý tưởng: hai đại lượng có ở thời điểm $t$, hai đại lượng đến ở $t+1$.
- Diễn biến: xe ở Mát, người lái chọn nhanh ("tác tử chọn"). Môi trường trả thưởng 2 trên thân mũi tên, rồi tách hai nhánh: Nóng ½ (đậm), Mát ½ (mờ). Dải thời gian đặt hai đại lượng đầu ở vạch $t$, hai đại lượng sau ở vạch $t+1$.
- Vì sao giải được vấn đề: tác tử chọn $A_t$ khi chưa biết $R_{t+1}$, nên phần thưởng mang chỉ số sau.
- Chỗ phải đoán:
  - $S_t=$ Mát nằm trong hộp "Tác tử: người lái". Tôi sẽ hiểu trạng thái là của tác tử. Hai trang sau, hình ranh giới lại đặt đồng hồ nhiệt ở phía môi trường.
  - Hình vừa có nhãn rời "xác suất ½" vừa có hai nhánh "Nóng, ½", "Mát, ½". Tôi không biết nhãn rời ½ thuộc về cái gì.

**b) Phép thử ranh giới (L02-2-03).** Kể được trọn. Đây là cải thiện lớn nhất của bản 3.
- Ý tưởng: thứ gì tác tử không sửa tùy ý được thì thuộc môi trường.
- Diễn biến: người lái biết luật thưởng (mũi tên liền) nhưng không sửa được (mũi tên gạch chéo). Người lái cũng không đặt được nhiệt độ của động cơ. Nếu người lái sửa được luật thưởng thì sẽ tự nâng thưởng.
- Vì sao cần: luật thưởng phải ở ngoài, nếu không tác tử ăn gian.
- Khác mẫu chuyển ở đâu: mẫu chuyển chia một bước theo thời gian; ranh giới chia theo ai quyết định.
- Còn một chỗ dễ hiểu lệch (tinh chỉnh): "đặt nhiệt: không" có thể được đọc thành "người lái không ảnh hưởng nhiệt độ". Điều đó trái với đồ thị: lái nhanh thì có thể sang Nóng. Hình chưa vẽ ảnh hưởng gián tiếp này.

**c) Nối các bước thành quỹ đạo (L02-2-04).** Kể được.
- Ý tưởng: trạng thái kế của bước này là trạng thái đầu của bước sau. Mũi tên chéo trong bảng vẽ đúng phép nối đó.
- Diễn biến: đọc bốn dòng, xe vào Q nên $T=4$, rồi nhân bốn xác suất được $\tfrac18$ với dãy hành động đã cho.
- Chỗ phải đoán:
  - Hai thừa số ½ của dòng $t=0$ và $t=2$ có trên hình L02-2-01.
  - Thừa số ½ của Nóng–chậm–Mát và thừa số 1 của Nóng–nhanh–Q phải nhớ từ đồ thị của mạch 1, cách khoảng 8 trang. Tiêu đề cột "(đồ thị)" có chỉ chỗ tìm.
  - Vì sao được nhân các xác suất: không rút ra được từ trang chiếu (L02-2-04). Chỗ này chấp nhận được vì mạch 3 lo phần đó.

**d) Hai cách dừng (L02-2-05).** Hai dòng thời gian kể được trọn: $t=4$ vào Q, kết thúc, hết thưởng, cờ terminated; $t=100$ ở N, chương trình dừng, cờ truncated. Còn hai chỗ:
- **Dòng "Lưu ý: đưa số bước còn lại vào trạng thái, cắt lượt thành kết thúc."** Câu đã hết đọc ngược nghĩa. Nhưng vì sao làm vậy thì cắt lượt thành kết thúc: **không rút ra được từ trang chiếu (L02-2-05)**. Trang không vẽ trạng thái "còn 0 bước" là trạng thái kết thúc.
- **Dấu ✗ đặt trên đoạn nét đứt "thưởng vẫn có", cạnh nhãn "quy ước Bài 01 · coi là kết thúc · thưởng thành 0".** Tôi đọc ✗ là "không còn thưởng", tức quy ước Bài 01 đúng. Ghi chú nói điều ngược lại: coi bước 100 là kết thúc là sai, vì N không phải trạng thái kết thúc. **Đây là chỗ có thể làm hiểu sai.**

**e) Phân loại nhiệm vụ (L02-2-06).** Kể được kết luận: Tic-tac-toe luôn dừng nên theo lượt; xe đua có cách luôn chậm không dừng nên tiếp diễn.
- Vì sao cần phân loại: phải tự nối với $G_0=1+1+\cdots$ ở L02-2-01, cách năm trang. Trên L02-2-06 không có lý do này.
- Câu "mọi chính sách kết thúc chắc chắn" làm tôi lúng túng: chính sách không kết thúc, lượt mới kết thúc.
- Cụm "mọi chính sách" và chính sách phản ví dụ chỉ có trong chữ, không được vẽ.

**f) Kiểm tra (L02-2-07).**
- Áp định nghĩa "cắt lượt: dừng khi chưa kết thúc" thì chọn được (A).
- Nếu tôi nhớ hình L02-2-05 gắn cắt lượt với cờ truncated, tôi có thể chọn (C). Lời giải "$S_{100}=\mathrm Q$, hết thưởng" không gọi lại định nghĩa để loại (C).
- Câu nối "Quỹ đạo dài dần, chỉ giữ đèn báo thì chưa đủ": cả mạch 2 không nhắc đèn báo, và vì sao "chưa đủ" thì **không rút ra được từ trang chiếu (L02-2-07)**. Câu này khẳng định trước kết luận của mạch 3.

### 3. Các công thức chính

- **$(S_t,A_t,R_{t+1},S_{t+1})$ (L02-2-02).** Kể được trọn:
  - (1) nơi xe đang ở; (2) cách lái tác tử chọn; (3) phần thưởng môi trường trả, mang chỉ số $t+1$ vì tác tử chọn khi chưa biết nó; (4) nơi xe tới.
  - Dòng thay số: $(\mathrm M,\mathrm{nh},2,\mathrm N)$.
  - Kết quả dùng vào đâu: (4) thành trạng thái đầu của bước sau (L02-2-04).
- **$S_0,A_0,R_1,S_1,\dots,S_T=\mathrm Q,\ T=4$ (L02-2-04).** Kể được: $T$ là bước xe vào Q. Tinh chỉnh: dấu ":" sau "dãy mẫu chuyển nối tiếp" làm công thức riêng của ví dụ trông như định nghĩa chung.
- **$\tfrac12\cdot\tfrac12\cdot\tfrac12\cdot1=\tfrac18$ (L02-2-04).** Mỗi thừa số là xác suất của một dòng, với dãy hành động đã cho. Nguồn của hai thừa số và lý do được nhân: xem 2c.

---

## Đối chiếu với nhận xét trước

| Đề xuất vòng 2 | Trạng thái | Đánh giá |
|---|---|---|
| L02-2-00: đổi thứ tự cụm khóa khớp thứ tự trang | Đã làm | Tốt. |
| L02-2-01: hộp "Môi trường: xe, đường"; $R_{t+1}$ trên thân chung, tách nhánh "Nóng, ½" / "Mát, ½" | Đã làm (lệnh sửa cho người vẽ) | Đúng hướng. Còn nhãn rời "xác suất ½" bị giữ lại (lệnh chỉ tách nó thành phần tử `<text>` riêng), nay thừa. Bản gốc cộng lệnh sửa chồng lên nhau, người vẽ dễ giữ cả hai. |
| L02-2-01: "trạng thái mới" → "trạng thái kế" | Đã làm | Tốt. |
| L02-2-01: câu nối nêu mục đích (bản 2 đã tốt) | **Đổi, kém hơn** | Câu mới "không có bước cuối, nên ghi từng bước" là một bước nhảy. Câu bản 2 ("nối các bước, cộng phần thưởng") còn trả lời được "vì sao cần". |
| L02-2-03: mũi tên tới động cơ "đặt nhiệt: không"; nhánh "nếu sửa được → tự nâng thưởng" | Đã làm | Rất tốt. Lý do và bước vận dụng nay nằm trong hình. |
| Đồng bộ "vận dụng" giữa `storyboard-chung.md` và dòng chu trình | Một phần | `storyboard-chung.md` ghi vận dụng ở L02-2-03, nhưng dòng 7 của `storyboard-mach.md` vẫn không có bước "vận dụng". |
| L02-2-04: $S_T=\mathrm Q$ trong công thức; rút câu định nghĩa; tiêu đề cột | Đã làm | Tốt; tiêu đề cột viết gọn thành "xác suất (đồ thị)". Phương án đồ thị thu nhỏ (tùy chọn) chưa làm. |
| L02-2-05: viết lại dòng Lưu ý | Đã làm đúng câu đề xuất | Hết đọc ngược nghĩa. Lý do vẫn chưa có. |
| L02-2-05: dòng thứ ba trong hình "(N, còn 0) → kết thúc", "như Bài 01" | **Thay bằng cách khác** | Bản 3 thêm "quy ước Bài 01" và dấu ✗ trên "thưởng vẫn có". Chỗ đổi quy ước nay có trên mặt trang, nhưng dấu ✗ đặt sai chỗ nên có thể đọc ngược nghĩa. Dòng Lưu ý vẫn không có hình minh họa. |
| L02-2-05: "$t=4$", "$t=100$" thay "bước 4", "bước 100" | Đã làm | Tốt. |
| L02-2-06: đổi bảng thành hình ba ô; "Nếu không," | **Chưa làm** | Vẫn là bảng chữ. "Nếu không:" vẫn trông như một nhãn ngoài danh sách được phép. |
| L02-2-07: viết lại câu hỏi bằng $S_{99}$ | Đã làm | Tốt. |
| L02-2-07: lời giải gỡ phương án (C) | Một phần | "hết thưởng" nối với hình L02-2-05, nhưng không loại (C) bằng định nghĩa. |
| L02-2-07: câu nối cuối có tiền đề | **Đổi, vẫn lỗi** | Câu mới khẳng định kết luận của mạch 3 mà không có lý do (xem 2f). |

Phần trong lời "Lý do tồn tại" của L02-2-05 cũng cần sửa: vẫn ghi "quy ước khác Bài 01 nói ở ghi chú diễn giả", trong khi hình bản 3 đã có nhãn "quy ước Bài 01".

---

## Kiểm trình tự NT-RL-14

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt. `data-mach="khai-niem"`; không listing, không chạy tay. |
| Mở đầu nêu bài toán, ví dụ chung, ứng dụng có nguồn | Đạt (theo `storyboard-chung.md`): L02-1-05 bài toán, L02-1-06 xe đua, L02-1-07 tồn kho (Szepesvári 2010), L02-1-08 Gymnasium. |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Gần đạt. Mẫu chuyển, quỹ đạo, cắt lượt và hai loại nhiệm vụ đều có ví dụ trước phát biểu. Ranh giới nay có vận dụng (động cơ) trong hình. Riêng khâu **vấn đề** ở L02-2-01 yếu (xem D1). |
| Mỗi mạch có một "Câu hỏi:" | Đạt (L02-2-07). |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt ở L02-6-12, L02-6-13. Mạch 2 không cần trang "Bài tập: …". |
| $v_\pi$, $q_\pi$ không tính qua phương trình Bellman | Mạch 2 không chạm tới. Cụm "với dãy hành động này" giữ $\tfrac18$ đúng nghĩa cho mạch 5. |

**Điểm trừ "Mạch dẫn dắt"**
- **D1 (L02-2-01), khâu "vấn đề" yếu.** Vấn đề mở mạch dùng bài toán của mạch 4 (tổng vô hạn) để biện minh việc ghi theo bước. Bước nhảy "không có bước cuối → ghi từng bước" không có lý do trên trang. Vấn đề đúng của mạch, theo ghi chú (mục 1, cuối): đồ thị chưa cho biết đại lượng nào đến trước, mang chỉ số nào.
- **D2 (L02-2-07), chuyển ra khỏi mạch thiếu tiền đề.** "Chỉ giữ đèn báo thì chưa đủ" là kết luận của mạch 3, nêu trước mà không có lý do. Đèn báo cũng không xuất hiện ở đâu trong mạch 2.
- **D3 (tài liệu, nhẹ).** Dòng chu trình của `storyboard-mach.md` vẫn thiếu bước "vận dụng", trong khi `storyboard-chung.md` đã đặt bước này ở L02-2-03.

---

## Điểm trừ theo tiêu chí

| Trang | Tiêu chí | Vấn đề |
|---|---|---|
| L02-2-01 | Ý đồ của mạch; Mạch dẫn dắt | Câu nối là một bước nhảy (D1). Lý do cần chỉ số $t+1$ chỉ có ở trang sau. |
| L02-2-05 | Hiểu trực quan; Trực quan hóa | Dấu ✗ trên "thưởng vẫn có" có thể đọc thành "quy ước Bài 01 đúng". Dòng Lưu ý không có lý do hay hình. Dòng này cũng đưa thêm một phép biến đổi (đưa bộ đếm vào trạng thái) ngoài khái niệm mới "cắt lượt". |
| L02-2-06 | Trực quan hóa; Ý đồ; Từ lý thuyết đến thuật toán | Phép so sánh vẫn là bảng chữ. "Mọi chính sách" và chính sách phản ví dụ không được vẽ. Lý do phân loại (tổng $1+1+\cdots$) không có trên trang. "Mọi chính sách kết thúc" sai chủ ngữ. "Nếu không:" trông như nhãn. |
| L02-2-07 | Mạch dẫn dắt; Hiểu trực quan | Câu nối cuối thiếu tiền đề (D2). Lời giải không loại (C) bằng định nghĩa. |
| L02-2-01 (hình) | Trực quan hóa (tinh chỉnh) | $S_t$ đặt trong hộp tác tử, trái với hình ranh giới. Nhãn rời "xác suất ½" thừa. |
| L02-2-04 | Liên kết ví dụ–toán | Hai trong bốn thừa số của $\tfrac18$ phải nhớ từ mạch 1. Lý do được nhân không có trên trang (chấp nhận vì mạch 3). |
| L02-2-03 (hình) | Hiểu trực quan (tinh chỉnh) | "Đặt nhiệt: không" có thể đọc thành "không ảnh hưởng nhiệt độ". |

---

## Đề xuất theo trang

Mọi đề xuất giữ đủ 8 trang. Bốn trang đang ở sát trần: L02-2-02 (40/40), L02-2-05 (30/30), L02-2-07 (40/40) và L02-2-03 (29/30). Vì vậy mỗi sửa đổi dưới đây hoặc không đổi số đếm, hoặc làm giảm số đếm.

### L02-2-01 (n = 21 → 20)
- **Câu nối:** thay bằng "Đồ thị chưa cho biết đại lượng nào đến trước." (10 âm tiết, thay 11).
  - Dòng cuối "Phần thưởng và trạng thái kế đến sau hành động." trả lời ngay câu này.
  - Dải thời gian trở thành câu trả lời bằng hình. Sửa được D1.
  - Ý "tổng $1+1+\cdots$" chuyển sang hình L02-2-06, nơi nó thật sự cần.
- **Hình `agent-environment-loop-slide.svg`:** viết lại thành **một** mô tả hợp nhất, không để "bản gốc + lệnh sửa":
  - Hộp "Tác tử: người lái" không chứa $S_t$.
  - Hộp "Môi trường: xe, đường" mang thẻ "$S_t=$ Mát". Trạng thái thuộc phía môi trường, khớp L02-2-03, và không mâu thuẫn với việc mạch 3 cho tác tử chỉ thấy đèn báo.
  - Mũi tên đi: "$A_t=$ nhanh", "tác tử chọn".
  - Mũi tên về: thân chung "$R_{t+1}=2$", nhãn "môi trường trả". Sau đó tách nhánh đậm "$S_{t+1}=$ Nóng, ½" và nhánh mờ "Mát, ½".
  - **Bỏ** nhãn rời "xác suất ½".

### L02-2-03 (n = 29, không đổi)
- **Hình:** cạnh "động cơ" thêm nhãn mờ "nóng theo cách lái" (4 âm tiết, không tính vào số đếm). Sinh viên thấy người lái ảnh hưởng nhiệt độ gián tiếp, nhưng không đặt được nhiệt độ. Ý này khớp câu "Động cơ nóng lên theo cách lái, nhưng người lái không đặt được nhiệt độ" của ghi chú.
- **Tài liệu:** dòng 7 của `storyboard-mach.md` thêm "→ vận dụng: hình L02-2-03 (động cơ, luật thưởng)" (D3).

### L02-2-04 (n = 30, trần 40)
- Giữ nguyên mặt trang.
- **Tùy chọn** để bỏ chỗ phải nhớ:
  - Đặt hình thu nhỏ `racing-mdp-slide.svg` ở góc phải, tô bốn cạnh đã đi và đánh số 0–3 theo $t$. Chậm/nhanh phân biệt bằng nét liền/đứt, theo quy tắc màu.
  - Trang khi đó thành trang có hình, trần 30, n vẫn 30. Đúng trần, nên chỉ làm nếu chấp nhận không còn dư.

### L02-2-05 (n = 30, không đổi mặt trang)
- **Hình `termination-truncation-slide.svg`:**
  1. Dời dấu ✗ từ đoạn nét đứt sang mũi tên "quy ước Bài 01 → thưởng thành 0". Thêm nhãn "N chưa kết thúc" (4) cạnh dấu ✗.
  2. Đổi nhãn đoạn nét đứt thành "chưa quan sát" (theo ghi chú), giữ "thưởng vẫn có". Hình khi đó nói rõ quy ước nào sai và vì sao.
  3. Thêm dòng thứ ba, mảnh: ô "(N, còn 0)" → nhãn "kết thúc", thẻ trái "giới hạn thuộc bài" (4). Dòng thứ hai mang thẻ "giới hạn của chương trình" (5).
  - Dòng thứ ba là lý do của dòng Lưu ý: khi bộ đếm nằm trong trạng thái, "còn 0" là trạng thái kết thúc của luật môi trường. Hai thẻ cũng là ranh giới giữa hai cách xử lý trong ghi chú (mục "Cách xử lý").
  - Mọi nhãn ≤ 5 âm tiết, không tính vào số đếm.
- **Tài liệu:** sửa câu "quy ước khác Bài 01 nói ở ghi chú diễn giả" trong phần "Lý do tồn tại" cho khớp hình.

### L02-2-06 (n = 39 → khoảng 29, trang có hình, trần 30)
- **Hình mới, hai ô:**
  - **Ô trái:** bàn Tic-tac-toe, nhãn "≤ 5 nước X", "luôn dừng", thẻ "theo lượt".
  - **Ô phải:** đồ thị xe đua thu nhỏ (dùng lại `racing-mdp-slide.svg`) với hai lớp tô:
    - "luôn nhanh": đường M→N→Q, nhãn "dừng chắc chắn";
    - "luôn chậm": vòng tự lặp ở M, nhãn "mãi ở M", "tổng $1+1+\cdots$".
    - Thẻ của ô phải: "tiếp diễn".
  - Mọi nhãn ≤ 5 âm tiết. Hình vẽ ra cụm "mọi chính sách" bằng một chính sách phản ví dụ. Nhãn tổng vô hạn là lý do cần phân loại, một giới hạn cụ thể của công cụ vừa học, được phép nêu.
- **Chữ:**
  - "Luôn chậm thì không dừng." (5)
  - "**Định nghĩa.** Nhiệm vụ theo lượt (episodic task): dưới mọi chính sách, lượt kết thúc chắc chắn." (17; sửa chủ ngữ)
  - "Còn lại là tiếp diễn (continuing task)." (7; bỏ dạng "Nếu không:")
  - Tổng khoảng 29 ≤ 30. Bảng bỏ đi, vì hình thay nó và vẫn đứng trước định nghĩa.

### L02-2-07 (n = 40, giữ 40)
- **Lời giải:** "**Lời giải:** (A), vì $S_{100}=\mathrm Q$ đã kết thúc." (+1 âm tiết). Câu này dẫn thẳng định nghĩa "cắt lượt: dừng khi chưa kết thúc" để loại cả (B) lẫn (C).
- **Câu nối:** "Quỹ đạo ghi mọi bước, chưa rõ cần giữ gì." (−1 âm tiết). Câu này nêu tiền đề và để mạch 3 tự đặt câu hỏi về đèn báo (D2).
- **Tài liệu:** hàng mạch 2 trong bảng câu hỏi của `storyboard-chung.md` vẫn ghi "bước 99". Đổi thành "$S_{99}=\mathrm N$" cho khớp quy ước markup.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn một câu hỏi làm rõ, không tính vào điểm:

1. Dòng "Lưu ý:" ở L02-2-05 đưa phép "đưa số bước còn lại vào trạng thái". Phép này có tính là phần tử mới thứ hai của trang (cạnh "cắt lượt") không? Nếu có, đề xuất dòng thứ ba trong hình ở trên biến nó thành hệ quả nhìn thấy được của khái niệm "kết thúc", không phải một khái niệm mới.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: lý do của ranh giới nay kể được từ hình, nhưng lý do mở mạch ở L02-2-01 là một bước nhảy, và lý do phân loại nhiệm vụ không có trên L02-2-06. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9 (chấm theo các thao tác khái niệm): phép thử ranh giới đã áp cho hai đối tượng và có lý do; còn dòng Lưu ý ở L02-2-05 thiếu lý do, và dấu ✗ có thể đọc ngược nghĩa. |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự các trang bên trong mạch đúng và ví dụ đi trước phát biểu; còn câu vào mạch (L02-2-01) và câu ra mạch (L02-2-07) thiếu lý do. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: vòng tương tác, ranh giới và hai cách dừng mang ý chính; phép phân loại ở L02-2-06 vẫn là bảng chữ, và dấu ✗ ở L02-2-05 đặt sai chỗ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mẫu chuyển đủ nhãn, chú giải, dòng thay số, và $T$ đã buộc với Q; còn hai thừa số của $\tfrac18$ không có nguồn trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: Nhận xét ranh giới nay có lý do trên hình ("tự nâng thưởng"); dòng Lưu ý về bộ đếm bước vẫn chỉ là khẳng định. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mẫu chuyển → quỹ đạo → lợi tức và ranh giới → phần thưởng lệch mục tiêu đã thấy trên trang; phân loại nhiệm vụ chưa cho thấy nó phục vụ bước sau (tổng vô hạn) ngay tại L02-2-06. |
