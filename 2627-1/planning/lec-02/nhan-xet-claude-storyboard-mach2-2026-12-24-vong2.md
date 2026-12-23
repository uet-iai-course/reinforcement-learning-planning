# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Mẫu chuyển và ranh giới tác tử–môi trường", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 13 trang (L02-2-01, L02-2-02, L02-2-03, L02-2-04, L02-2-05, L02-2-06, L02-2-07, L02-2-00, L02-02-00, L02-02-02, L02-02-03, L02-02-01, L02-03-09).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach2-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,71).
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
# Nhận xét storyboard mạch 2 "Mẫu chuyển và ranh giới tác tử–môi trường" (Bài 02, bản sau chỉnh sửa)

Tôi đã đọc `storyboard-mach.md`, `nhan-xet-truoc.md`, `storyboard-chung.md` và mục 1–2 của `ghi-chu.md`. Mục "Kể lại" dưới đây chỉ dùng mục "Mặt trang" và mô tả hình trong storyboard.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

"Mạch 1 cho thấy mỗi cách lái xe đua cần một giá trị, và giá trị đó là tổng phần thưởng qua nhiều bước. Muốn nối các bước và cộng phần thưởng thì phải ghi mỗi bước theo một chỉ số chung (L02-2-01). Mạch này ghi một bước thành mẫu chuyển. Từ mẫu chuyển, mạch tách thành phần do tác tử chọn với phần môi trường trả (ranh giới), rồi nối các bước thành quỹ đạo $\mathrm M\to\mathrm N\to\mathrm M\to\mathrm N\to\mathrm Q$ với xác suất $\tfrac18$. Sau đó mạch hỏi quỹ đạo dừng theo cách nào (kết thúc hay cắt lượt) và có luôn dừng không (theo lượt hay tiếp diễn)."

So với bản trước, sinh viên đã kể được vì sao cần chỉ số chung (câu nối ở 2-01) và vì sao phải tách cắt lượt khỏi kết thúc (hình 2-05: "coi là kết thúc → thưởng thành 0"). Còn hai chỗ chưa kể được:
- **Vì sao luật thưởng phải nằm phía môi trường dù tác tử biết nó:** không rút ra được từ trang chiếu (L02-2-03). Sinh viên chỉ lặp lại được "vì tác tử không sửa được". Trang không cho thấy chuyện gì hỏng nếu tác tử sửa được: tác tử sẽ tự nâng thưởng mà không lái tốt hơn.
- **Vì sao cần chia nhiệm vụ thành theo lượt và tiếp diễn:** không rút ra được từ trang chiếu (L02-2-06). Trang không nói rằng ở nhiệm vụ tiếp diễn, tổng phần thưởng có thể không hữu hạn. Sinh viên phải tự nhớ lại mạch 1.

### 2. Các thao tác khái niệm (bài không có thuật toán)

**a) Ghi một bước thành mẫu chuyển (L02-2-01, L02-2-02)**
- Ý tưởng: mỗi bước gồm bốn đại lượng. Hai đại lượng đầu có ở thời điểm $t$, hai đại lượng sau đến ở $t+1$.
- Từng bước: xe ở Mát. Người lái chọn nhanh ("tác tử chọn"). Môi trường trả thưởng 2 và đưa xe sang Nóng với xác suất ½ ("môi trường trả"). Dải thời gian đặt hai đại lượng đầu ở vạch $t$, hai đại lượng sau ở vạch $t+1$.
- Vì sao giải được vấn đề: có chỉ số chung thì nối được các bước và cộng được phần thưởng. Phần thưởng mang chỉ số $t+1$ vì tác tử chọn hành động khi chưa biết phần thưởng.
- Chỗ phải đoán:
  - Nhãn "xác suất ½" đặt trên cùng mũi tên với "$R_{t+1}=2$", nên sinh viên dễ hiểu là phần thưởng 2 có xác suất ½.
  - Trang không cho thấy nhánh còn lại (xe ở lại Mát), tức là trạng thái kế do môi trường bốc ngẫu nhiên.
  - Mẫu chuyển khác cách ghi một bước ở Bài 01 thế nào: không rút ra được từ trang chiếu (L02-2-02). Chỗ này ưu tiên thấp.

**b) Phép thử ranh giới (L02-2-03)**
- Ý tưởng: thứ gì tác tử không sửa tùy ý được thì thuộc môi trường.
- Từng bước: đặt người lái ở vòng trong, xe và đường đua ở các vòng ngoài. Ô "luật thưởng" nằm ngoài đường ranh giới. Người lái biết luật thưởng (mũi tên liền) nhưng không sửa được (mũi tên gạch chéo).
- Chỗ chưa kể được:
  - Phép thử mới được áp cho đúng một đối tượng là luật thưởng. Vì sao động cơ và đồng hồ nhiệt cũng thuộc môi trường, dù người lái làm động cơ nóng lên bằng cách lái: không rút ra được từ trang chiếu (L02-2-03).
  - Lý do luật thưởng phải ở ngoài (xem mục 1): không rút ra được từ trang chiếu (L02-2-03).

**c) Nối các bước thành quỹ đạo (L02-2-04)**
- Ý tưởng: trạng thái kế của bước này là trạng thái đầu của bước sau. Mũi tên chéo trong bảng vẽ đúng phép nối đó, và ý này kể được.
- Từng bước: đọc bốn dòng của bảng, dừng khi xe vào Q, được $T=4$. Nhân xác suất của bốn dòng được $\tfrac18$, với dãy hành động đã cho.
- Chỗ phải đoán:
  - Hai thừa số $\tfrac12$ ở dòng $t=0$ và $t=2$ có trong hình 2-01. Thừa số $\tfrac12$ của Nóng–chậm–Mát và thừa số $1$ của Nóng–nhanh–Q phải nhớ từ đồ thị ở mạch 1, cách khoảng 9 trang.
  - Vì sao được nhân các xác suất: không rút ra được từ trang chiếu (L02-2-04). Mạch 3 sẽ biện minh việc này, nên chỗ này chỉ cần tinh chỉnh.
  - Câu "Quỹ đạo: …, dừng khi xe vào Q" trộn định nghĩa chung với riêng ví dụ. Câu này dễ làm sinh viên tin mọi quỹ đạo đều dừng, rồi vướng ở trang 2-06.

**d) Hai cách dừng (L02-2-05)**
- Ý tưởng: kết thúc là môi trường hết bước. Cắt lượt là chương trình dừng khi xe chưa vào trạng thái kết thúc.
- Từng bước: dòng trên của hình, xe vào Q ở bước 4, kết thúc, hết phần thưởng, cờ terminated. Dòng dưới, đến bước 100 xe ở Nóng, chương trình dừng, cờ truncated, phần thưởng sau đó vẫn có (nét đứt). Coi bước 100 là kết thúc thì các phần thưởng đó bị đặt bằng 0. Phần này kể được trọn.
- Chỗ chưa kể được:
  - Dòng "Lưu ý: trạng thái có số bước còn lại thì cắt lượt thành kết thúc" có thể đọc ngược nghĩa: "nếu trạng thái *còn* bước thì cắt lượt thành kết thúc". Nghĩa đúng (đưa bộ đếm bước vào trạng thái) và lý do: không rút ra được từ trang chiếu (L02-2-05).
  - Bài 01 từng tính cắt lượt là một cách kết thúc (Định nghĩa 01.7). Trang không báo chỗ đổi quy ước này: không rút ra được từ trang chiếu (L02-2-05).

**e) Phân loại nhiệm vụ (L02-2-06)**
- Ý tưởng: nhiệm vụ là theo lượt khi mọi chính sách đều kết thúc chắc chắn.
- Từng bước: Tic-tac-toe luôn kết thúc nên theo lượt. Xe đua "không" luôn kết thúc nên tiếp diễn. Câu nối "Luôn chậm thì không dừng" là lý do.
- Kể được, nhưng phải tự nối ba chỗ:
  - Cột "Luôn kết thúc" của bảng với cụm "mọi chính sách" của định nghĩa.
  - Câu nối với ô "không" của xe đua.
  - Quỹ đạo mẫu dừng ở $T=4$ với kết luận "xe đua tiếp diễn". Chỉ một chính sách phản ví dụ là đủ để kết luận tiếp diễn, nhưng ý đó không được vẽ.

**f) Kiểm tra (L02-2-07)**
- Sinh viên áp định nghĩa 2-05: $S_{100}=\mathrm Q$ đã là trạng thái kết thúc, nên chọn (A).
- Sinh viên nhớ hình 2-05 gắn khái niệm với cờ Gymnasium có thể chọn (C). Trong Gymnasium, bộ bọc giới hạn bước đặt `truncated=True` cả khi `terminated=True` ở cùng bước. Lời giải hiện tại không gỡ chỗ này.

### 3. Các công thức chính

**$(S_t, A_t, R_{t+1}, S_{t+1})$ (L02-2-02).** Kể được trọn:
- (1) nơi xe đang ở; (2) cách lái tác tử chọn; (3) phần thưởng môi trường trả, mang chỉ số $t+1$ vì tác tử chọn khi chưa biết nó; (4) nơi xe tới, cũng do môi trường trả.
- Dòng thay số: $(\mathrm M,\mathrm{nh},2,\mathrm N)$.
- Kết quả dùng vào đâu: $S_{t+1}$ thành trạng thái đầu của bước sau (câu nối và mũi tên ở 2-04); phần thưởng được cộng dồn (câu nối 2-01).

**$S_0, A_0, R_1, S_1, \dots, S_T,\ T=4$ (L02-2-04).** $T$ đọc được là bước dừng. Muốn biết vì sao dừng ở đó thì phải ghép với cụm "dừng khi xe vào Q" và dòng $t=3$ của bảng. Công thức không ghi $S_T=\mathrm Q$.

**$\tfrac12\cdot\tfrac12\cdot\tfrac12\cdot1=\tfrac18$ (L02-2-04).** Mỗi thừa số là xác suất của một dòng trong bảng. Đây là xác suất có điều kiện theo dãy hành động, nay đã được ghi rõ. Nguồn của hai thừa số và lý do được nhân: xem 2c.

---

## Đối chiếu với nhận xét trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| Đổi thứ tự: ranh giới ngay sau mẫu chuyển; cắt lượt trước hai loại nhiệm vụ | Đã làm | Tốt. Ranh giới nay mọc ra từ câu "tác tử chọn $A_t$, môi trường trả phần còn lại". Chuỗi quỹ đạo dừng ở $T=4$ → vì sao dừng → có luôn dừng không chạy liền mạch. |
| L02-2-00 thêm cụm khóa thứ năm | Đã làm | Đủ năm cụm. Thứ tự cụm khóa (quỹ đạo trước ranh giới) chưa khớp thứ tự trang mới. |
| L02-2-01 câu nối nêu mục đích | Đã làm | Tốt. "Nối các bước, cộng phần thưởng" trả lời được "vì sao cần". |
| L02-2-01 dải thời gian; nhãn "tác tử chọn", "môi trường trả", "xác suất ½" | Đã làm | Tốt, chỉ số $t+1$ thành vị trí trên trục. Còn hai chỗ: nhãn ½ đặt lẫn với phần thưởng, và storyboard không ghi tên hộp môi trường. |
| L02-2-02 "Trực quan. Chọn $A_t$ khi chưa biết $R_{t+1}$" | Đã làm | Tốt, hết lặp với 2-01. |
| Ranh giới: câu nối, Nhận xét "biết/sửa", hai mũi tên trong hình | Đã làm | Tốt. Vẫn thiếu lý do luật thưởng phải nằm ngoài, và phép thử chưa được áp cho đối tượng thứ hai. |
| Vận dụng ranh giới (lực đạp hay lệnh) đưa vào câu hỏi hoặc Bài tập 02.18 | Chuyển xuống ghi chú diễn giả và bài tập | Không lên mặt trang, nên bước "vận dụng" của chu trình vẫn trống (xem M-a). |
| Quỹ đạo: cột "xác suất theo luật", mũi tên chéo, "Với dãy hành động này", công thức hiển thị | Đã làm | Tốt. Còn nguồn của hai thừa số và cách viết $T$ (xem đề xuất). |
| Kết thúc/cắt lượt: nhãn ≤ 5 âm tiết, cờ terminated/truncated, mũi tên "thưởng thành 0" | Đã làm | Rất tốt. Hệ quả của cắt lượt nay nằm ngay trong hình. |
| "Lưu ý: Bài 01 tính cắt lượt là kết thúc" | Thay bằng dòng robot (quyết định điều phối viên) | Chỉ làm một phần. Chỗ đổi quy ước so với Bài 01 vẫn không lên mặt trang, và câu thay thế có thể đọc ngược nghĩa. |
| Theo lượt/tiếp diễn: ví dụ trước định nghĩa | Đã làm (thứ tự) | Thứ tự đúng. Bảng ba dòng "luôn nhanh / luôn chậm" thì không được dùng, nên cụm "mọi chính sách" vẫn chỉ nằm ở câu nối. "Còn lại:" đổi thành "Nếu không:", vẫn trông như một nhãn ngoài danh sách được phép. |
| L02-2-07: câu hỏi kiểm quỹ đạo; dời câu nối sang L02-3-01 | Thay bằng câu hỏi khác; câu nối giữ lại | Câu hỏi mới hay: ca biên vừa chạm giới hạn vừa vào Q, đáp án không đọc thẳng từ hình. Còn ba chỗ: chỗ mơ hồ với cờ Gymnasium, "Bước 99" trên mặt trang, và câu nối cuối thiếu tiền đề. |

---

## Kiểm trình tự NT-RL-14

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt. Không có listing hay chạy tay; `data-mach="khai-niem"`. |
| Mở đầu nêu bài toán, ví dụ chung, ứng dụng có nguồn | Đạt theo `storyboard-chung.md`: L02-1-05, L02-1-06, L02-1-07 (Szepesvári 2010), L02-1-08 (Gymnasium). Hình L02-2-05 nay gọi lại hai cờ của Gymnasium. |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Gần đạt. Mẫu chuyển (2-01 → 2-02), quỹ đạo (bảng → công thức), cắt lượt (hình → định nghĩa) và hai loại nhiệm vụ (bảng → định nghĩa) đều đi ví dụ trước. Chỉ còn bước **vận dụng** trống (M-a). |
| Mỗi mạch có một "Câu hỏi:" | Đạt (L02-2-07). |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt ở L02-6-12 (theo `storyboard-chung.md`). Mạch 2 không cần trang "Bài tập: …". |
| $v_\pi$, $q_\pi$ không tính qua phương trình Bellman | Mạch 2 không chạm tới. Cụm "với dãy hành động này" giữ $\tfrac18$ đúng nghĩa cho mạch 5. |

**Điểm trừ "Mạch dẫn dắt" do lệch trình tự**
- **M-a (L02-2-03, L02-2-07):** thiếu bước vận dụng trên mặt trang.
  - `storyboard-chung.md` ghi "Vận dụng: L02-2-03", nhưng 2-03 là trang phát biểu (Nhận xét). Chu trình ở dòng 7 của `storyboard-mach.md` cũng không có bước vận dụng. Hai tài liệu lệch nhau.
  - Ranh giới không được kiểm ở đâu trên mặt trang.
- **M-b (L02-2-05):** Bài 01 tính cắt lượt là một cách kết thúc, nay đổi quy ước. Chỗ đổi này vẫn chỉ nằm ở ghi chú diễn giả.
- **M-c (L02-2-07):** câu nối "Chưa rõ tác tử cần giữ gì." thiếu tiền đề. Trang không nói quỹ đạo ghi mọi bước, nên câu này nhảy sang mạch 3 đột ngột.

---

## Điểm trừ theo tiêu chí

| Trang | Tiêu chí | Vấn đề |
|---|---|---|
| L02-2-03 | Ý đồ của mạch; Cân bằng trực giác–chứng minh | Nhận xét ranh giới không có lý do. Phép thử chỉ áp cho luật thưởng. |
| L02-2-05 | Hiểu trực quan; Mạch dẫn dắt | "Trạng thái có số bước còn lại thì…" có thể đọc ngược nghĩa. Chỗ đổi quy ước so với Bài 01 không có trên trang. |
| L02-2-06 | Trực quan hóa; Ý đồ của mạch | Cụm "mọi chính sách" và chính sách phản ví dụ chỉ nằm trong chữ. Trang không nói vì sao cần phân loại (tổng có thể vô hạn). |
| L02-2-04 | Liên kết ví dụ–toán | Hai thừa số xác suất không có nguồn trên trang. $T$ chưa được buộc với $\mathrm Q$ trong công thức. Câu định nghĩa trộn "dừng khi vào Q" vào định nghĩa chung. |
| L02-2-07 | Mạch dẫn dắt | Phương án (C) đúng theo cờ Gymnasium mà lời giải không gỡ. Câu nối cuối thiếu tiền đề. |
| L02-2-05, L02-2-07 | Tuân thủ quy ước | "bước 4", "bước 100", "Bước 99" trái quy ước của chính storyboard: "không ghi 'Bước' kèm số trên mặt trang" (`storyboard-chung.md`, mục quy ước markup). |
| L02-2-01 | Trực quan hóa (tinh chỉnh) | Nhãn "xác suất ½" đặt chung với phần thưởng. Hộp môi trường chưa được ghi tên trong storyboard. |

---

## Đề xuất theo trang

Ưu tiên trước: các chỗ "không rút ra được từ trang chiếu". Mọi đề xuất giữ 8 trang.

### L02-2-00
- Đổi thứ tự cụm khóa cho khớp trang: "mẫu chuyển · ranh giới · quỹ đạo · kết thúc và cắt lượt · theo lượt và tiếp diễn".

### L02-2-01 (n = 22, trần 30): không đổi số đếm
- **Hình `agent-environment-loop.svg`:**
  - Ghi rõ hộp "Môi trường: xe, đường" (4 âm tiết).
  - Đặt "$R_{t+1}=2$" trên thân chung của mũi tên về. Rồi tách mũi tên thành hai nhánh: nhánh đậm "Nóng, ½" và nhánh mờ "Mát, ½".
  - Sinh viên sẽ thấy thưởng 2 có ở cả hai nhánh, còn trạng thái kế do môi trường bốc ngẫu nhiên. Đây là chỗ đặt nền cho câu nối của 2-03.
- **Chữ:** "trạng thái mới" → "trạng thái kế", cho khớp chú giải (4) ở 2-02. Số âm tiết không đổi.

### L02-2-03 (n = 29, trần 30): không đổi số đếm, thêm vận dụng và lý do bằng hình
- **Hình `agent-boundary.svg`:**
  - Thêm mũi tên gạch chéo từ người lái tới "động cơ", nhãn "đặt nhiệt: không". Phép thử nay áp cho hai đối tượng, một vật lý và một quy tắc. Đây chính là bước vận dụng (sửa M-a).
  - Dưới mũi tên "sửa: không", thêm một nhánh mờ có hai nhãn "nếu sửa được" và "tự nâng thưởng". Lý do luật thưởng phải ở ngoài nay hiện trong hình, đồng thời báo trước chủ đề phần thưởng lệch mục tiêu mà không nêu tên bài sau.
  - Mọi nhãn ≤ 5 âm tiết, nên không tính vào số đếm.
- Ghi lại cột "Vận dụng" trong `storyboard-chung.md` và dòng chu trình của `storyboard-mach.md` cho thống nhất: "vận dụng: hình 2-03 (động cơ, luật thưởng)".

### L02-2-04 (n = 38, trần 40): còn khoảng 35
- **Công thức hiển thị:** $S_0,\ A_0,\ \tA{R_1},\ S_1,\ \dots,\ S_T=\mathrm Q,\qquad T=4$. Công thức hiển thị không tính số đếm. Cách viết này buộc $T$ với trạng thái kết thúc.
- **Câu định nghĩa:** rút thành "Quỹ đạo (trajectory): dãy mẫu chuyển nối tiếp:", bỏ "dừng khi xe vào Q" (bớt khoảng 5). Định nghĩa thành định nghĩa chung, còn chuyện dừng ở Q do công thức nói. Như vậy không còn vướng với 2-06.
- **Tiêu đề cột:** "xác suất theo luật" → "xác suất trên đồ thị" (thêm 1 âm tiết). Tiêu đề này chỉ đúng vật sinh viên đã thấy ở mạch 1.
- **Phương án mạnh hơn** nếu muốn bỏ hẳn chỗ phải nhớ: đặt hình đồ thị xe đua thu nhỏ ở góc, tô bốn cạnh đã đi và đánh số 0–3. Trang khi đó thành trang có hình, trần 30. Muốn vừa phải rút câu nối còn "Trạng thái kế thành trạng thái đầu." (8 âm tiết) và đo lại.

### L02-2-05 (n = 30, trần 30): giữ 30
- **Lưu ý:** sửa thành "**Lưu ý:** đưa số bước còn lại vào trạng thái, cắt lượt thành kết thúc." (15 âm tiết, bằng câu cũ). Câu mới hết đọc ngược nghĩa.
- **Hình `termination-truncation.svg`:**
  - Thêm dòng thứ ba, mảnh: ô trạng thái "(N, còn 0)" → nhãn "kết thúc", kèm nhãn "như Bài 01".
  - Chỗ đổi quy ước so với Bài 01 (M-b) nay lên mặt trang mà không tốn âm tiết. Dòng Lưu ý có hình minh họa.
  - Nêu tên bài trước được phép; luật chỉ cấm nêu bài sau.
- **Nhãn hình:** "bước 4: vào Q" → "$t=4$: vào Q"; "bước 100: ở N" → "$t=100$: ở N". Cách viết này theo quy ước không ghi "Bước" kèm số.

### L02-2-06 (n = 39, trần 40): đổi bảng thành hình, còn khoảng 27, dưới trần 30
- **Hình mới `episodic-continuing.svg`, ba ô từ trái sang phải:**
  - Ô 1, bàn Tic-tac-toe: "≤ 5 nước X", "luôn dừng", thẻ "theo lượt".
  - Ô 2, đồ thị xe đua thu nhỏ, tô đường luôn nhanh M → N → Q: "luôn nhanh", "tới Q".
  - Ô 3, cùng đồ thị, tô vòng chậm tự lặp ở M: "luôn chậm", "mãi ở M", "tổng: 1+1+…". Ô này là đáp án câu hỏi L02-1-10; nên tô cùng màu với hình ở đó.
  - Một ngoặc ôm ô 2 và ô 3, thẻ "xe đua: tiếp diễn".
  - Mọi nhãn ≤ 5 âm tiết. Hình vẽ ra cụm "mọi chính sách" bằng một chính sách phản ví dụ. Nhãn "tổng: 1+1+…" cho biết vì sao cần phân loại, và đây là giới hạn cụ thể của công cụ vừa học, được phép nêu.
- **Chữ:**
  - "Luôn chậm thì không dừng." (5)
  - "**Định nghĩa.** Nhiệm vụ theo lượt (episodic task): mọi chính sách kết thúc chắc chắn." (14)
  - "Nếu không, nhiệm vụ là tiếp diễn (continuing task)." (8; bỏ dạng "Nếu không:" trông như nhãn)

### L02-2-07 (n = 40, trần 40): còn khoảng 38–39
- **Câu hỏi:** "**Câu hỏi:** Giới hạn 100 bước; $S_{99}=\mathrm N$, lái nhanh. Lượt dừng theo cách nào?" (khoảng 14). Câu này bỏ "Bước 99", "bước 100" trên mặt trang.
- **Phương án:** giữ "(A) kết thúc · (B) cắt lượt · (C) cả hai" (9).
- **Lời giải:** "**Lời giải:** (A). $S_{100}=\mathrm Q$: sau đó không còn thưởng, dù cờ truncated có thể cùng bật." (khoảng 16). Lời giải gắn với hệ quả đã vẽ ở 2-05: không có đoạn nét đứt. Nó cũng gỡ được phương án (C) cho sinh viên nhớ cờ Gymnasium.
- **Câu nối:** dời "Chưa rõ tác tử cần giữ gì." sang L02-3-01 và viết đủ tiền đề ở đó: "Quỹ đạo ghi mọi bước, chưa rõ cần giữ phần nào." (M-c).

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn một câu hỏi làm rõ, không tính vào điểm:

1. Luật cố định chỉ cấm "Bước 1", "Bước 2" (bước của thủ tục). Quy ước markup của `storyboard-chung.md` thì cấm "Bước" kèm bất kỳ số nào trên mặt trang. Bước thời gian như "bước 100" có thuộc phạm vi cấm không? Đề xuất ở trên dùng $t=100$, $S_{99}$, nên an toàn theo cả hai cách hiểu.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do của mẫu chuyển, quỹ đạo, cắt lượt nay kể được từ trang, nhưng lý do của ranh giới (L02-2-03) và lý do cần phân loại nhiệm vụ (L02-2-06) vẫn "không rút ra được". |
| Hiểu trực quan thuật toán | 8 | Mốc 8: không có thuật toán; các thao tác khái niệm kể được bằng lời, còn dòng Lưu ý ở L02-2-05 có thể đọc ngược nghĩa và phép thử ranh giới chỉ áp cho một đối tượng. |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự mới đúng và ví dụ đi trước phát biểu, còn trống bước vận dụng (M-a), chỗ đổi quy ước Bài 01 không báo (M-b) và câu nối cuối thiếu tiền đề (M-c). |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: dải thời gian, mũi tên nối dòng và hình hai cách dừng mang ý chính; phép phân loại ở L02-2-06 vẫn là bảng chữ, chưa vẽ chính sách phản ví dụ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mẫu chuyển có đủ nhãn, chú giải, dòng thay số và chỗ dùng; còn hai thừa số của $\tfrac18$ không có nguồn trên trang và $T$ chưa buộc với $\mathrm Q$ ở L02-2-04. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: chỉ số $t+1$, cắt lượt và "xe đua tiếp diễn" có trực giác và lý do; Nhận xét ranh giới vẫn thiếu lý do trên trang. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: mẫu chuyển, quỹ đạo và hệ quả "thưởng thành 0" dẫn rõ sang lợi tức và giá trị; ranh giới và phân loại nhiệm vụ chưa cho thấy chúng phục vụ bước sau (tự nâng thưởng, tổng vô hạn). |
