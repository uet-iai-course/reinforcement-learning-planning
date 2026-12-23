# Nhận xét của Claude CLI (thay Codex): mạch 2 "Mẫu chuyển và ranh giới tác tử–môi trường", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `561d03d`; 8 trang (L02-2-00, L02-2-01, L02-2-03, L02-2-02, L02-2-04, L02-2-06, L02-2-05, L02-2-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Mẫu chuyển và ranh giới tác tử–môi trường" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/2

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài khái niệm này, theo các điểm sau:
- Bài không có thuật toán chính.
- Mạch mở đầu nêu bài toán, ví dụ chung (xe đua) và ứng dụng thực tế có nguồn.
- Các mạch khái niệm đi theo vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra.
- Mỗi mạch nội dung có một "Câu hỏi:".
- Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối.
- $v_\pi$, $q_\pi$ tính không qua phương trình Bellman, vì phương trình này thuộc Bài 03.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 8 trang của phần này, đúng thứ tự trình chiếu (L02-2-00, L02-2-01, L02-2-03, L02-2-02, L02-2-04, L02-2-06, L02-2-05, L02-2-07), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
Tệp `cac-mach-khac.md` chứa chữ trên mặt trang của các mạch khác trong bài, đúng thứ tự. Sinh viên đã học các mạch trước trước khi đến phần này; dùng tệp này để biết những gì đã được dạy (ký hiệu, ví dụ, số liệu, thuật toán) và vai trò của phần này trong cả bài. Chỉ nhận xét và chấm điểm phần này.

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
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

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
# Nhận xét bản sau chỉnh sửa: Bài 02, Mạch 2 "Mẫu chuyển và ranh giới tác tử–môi trường"

Thứ tự trình chiếu hiện tại: L02-2-00 → 2-01 → 2-03 → 2-02 → 2-04 → 2-06 → 2-05 → 2-07. Đây đúng là thứ tự mà lần nhận xét trước đề nghị.

---

## Kể lại như sinh viên

*Tôi chỉ dựa vào 8 ảnh trang và những gì các mạch trước đã dạy: đồ thị xe đua M/N/Q ở L02-1-06, "Thấy: đèn báo", hai cờ terminated/truncated ở L02-1-08, và câu "luôn chậm chạy mãi" ở L02-1-10.*

### 1. Ý đồ của phần này

Mạch 1 kết thúc ở chỗ: nếu luôn lái chậm, tổng $1+1+\cdots$ không dừng và không có cuối ván để chấm. Vì vậy tương tác phải được ghi theo từng bước. Mạch này đi theo trình tự sau:

1. Một bước gồm: tác tử chọn hành động, môi trường trả thưởng và trạng thái kế (2-01).
2. Vạch ranh giới: thứ gì tác tử không sửa tùy ý được thì thuộc môi trường, kể cả luật thưởng (2-03).
3. Gói một bước thành bộ bốn gọi là mẫu chuyển (2-02).
4. Nối các bước thành quỹ đạo (2-04).
5. Phân loại nhiệm vụ: theo lượt hay tiếp diễn. Xe đua có chính sách chạy mãi nên là nhiệm vụ tiếp diễn (2-06).
6. Phân biệt hai cách dừng. Kết thúc thì hết thưởng. Cắt lượt thì thưởng vẫn còn, nên coi cắt lượt là kết thúc sẽ làm mất thưởng (2-05).
7. Câu cuối 2-07 chỉ ra một chỗ hở: nếu chỉ thấy đèn thì không biết xe đang ở N hay M.

Chỗ không kể lại được:
- **Giả thiết ở 2-03.** Mũi tên "thấy (giả thiết)" không nói giả thiết là gì. Trang cũng không nói vì sao mạch này cần nó: nhờ giả thiết này mà ở 2-02 tác tử "biết" $S_t$. Câu "Chỉ thấy đèn" ở 2-07 chính là gỡ giả thiết đó. Vai trò của giả thiết trong mạch: **không rút ra được từ trang chiếu (L02-2-03)**.

### 2. Các "phương pháp" (bài khái niệm, chấm theo cách đặc tả bài toán)

**(a) Ghi một bước (2-01, 2-02)**
- *Ý tưởng:* mỗi bước ghi một dòng gồm trạng thái, hành động, thưởng và trạng thái kế.
- *Cách làm:* ở thời điểm $t$, tác tử biết trạng thái Mát và chọn nhanh. Môi trường trả thưởng 2, rồi đưa xe sang Nóng hoặc giữ ở Mát, mỗi bên ½. Thưởng và trạng thái kế mang chỉ số $t+1$ vì chúng đến sau hành động. Ngoặc dưới bốn ô ở 2-02 ghi "t: tác tử biết, chọn" và "t+1: môi trường trả".
- *Vì sao giải được vấn đề:* không cần chờ cuối ván. Mỗi bước đã đủ để ghi.
- *Khác trước:* Tic-tac-toe chấm theo ván, ở đây ghi theo bước.

**(b) Vạch ranh giới (2-03)**
- *Quy tắc:* tác tử chỉ gồm thứ nó sửa tùy ý được. Biết hay thấy một thứ không làm thứ đó thành của tác tử.
- Động cơ nằm trong xe nhưng người lái không đặt được nhiệt. Nhãn "nhanh ở Mát: Nóng ½" cho thấy môi trường tung kết quả.
- Người lái biết luật thưởng nhưng không sửa được. Nếu sửa được, tác tử sẽ tự nâng thưởng, và thưởng không còn đo việc lái.
- Kể lại được, trừ chỗ giả thiết đã nêu ở mục 1.

**(c) Nối thành quỹ đạo (2-04)**
- Trạng thái kế của dòng này là trạng thái đầu của dòng sau: M→N→M→N→Q. Đồ thị có số tròn 0–3 và nhãn "T = 4: vào Q".
- Biết dãy hành động thì nhân các số ở cột xác suất: ½·½·½·1 = ⅛.
- **Vì sao được nhân** (nhãn của mỗi cạnh chỉ phụ thuộc nút và hành động, không phụ thuộc đường đã đi): **không rút ra được từ trang chiếu (L02-2-04)**. Lưu ý là L02-3-04 sẽ mở đầu bằng "Nhắc lại: nhãn cạnh chỉ phụ thuộc nút và hành động", nhưng câu đó chưa xuất hiện ở đâu trên mặt trang mạch 2.
- **⅛ là xác suất của biến cố nào** (cả dãy trạng thái và thưởng của quỹ đạo mẫu): phải đoán.

**(d) Theo lượt hay tiếp diễn (2-06)**
- Có định nghĩa và ba dải quỹ đạo. Luôn chậm và chậm ở Nóng thì chạy mãi, nên xe đua là nhiệm vụ tiếp diễn. Tic-tac-toe dừng sau tối đa 9 nước nên là theo lượt.
- Chỗ phải đoán: vì sao **luôn nhanh "dừng chắc chắn"**, trong khi xe có thể ở lại M mãi. Sinh viên phải tự nghĩ ra rằng xác suất ở lại M liên tiếp k bước là (½)^k và tiến về 0.

**(e) Kết thúc và cắt lượt (2-05)**
- Vào Q là kết thúc: hết thưởng, cờ terminated.
- Dừng ở bước 100 vì "giới hạn của chương trình" là cắt lượt: thưởng sau đó vẫn có nhưng chưa quan sát, cờ truncated. Coi trường hợp này là kết thúc thì mất thưởng (dấu ✗).
- Nếu cuộc đua có luật đúng 100 bước thì đưa số bước còn lại vào trạng thái, ví dụ (N, còn 0 bước), và khi đó dừng là kết thúc.
- Kể lại được trọn vẹn. Chỗ lần trước còn hở ("giới hạn thuộc bài") nay đã có ví dụ.

### 3. Các công thức

| Công thức | Kể lại từng thành phần | Chỗ thiếu |
|---|---|---|
| $1+1+\cdots$ (2-01) | Mỗi bước lái chậm được thưởng +1. Tổng không có số hạng cuối. | Không thiếu |
| $(S_t,A_t,R_{t+1},S_{t+1})$ (2-02) | (1) trạng thái tác tử biết lúc chọn; (2) hành động; (3) thưởng môi trường trả; (4) trạng thái kế. Thay số: (M, nh, 2, N). | Không thiếu |
| $S_0,A_0,R_1,\dots,S_T=\mathrm Q,\ T=4$ (2-04) | Dãy các mẫu chuyển nối tiếp. $T$ là bước xe vào Q, có nhãn trên đồ thị. | Bảng lặp lại $S_{t+1}$ ở dòng sau, công thức thì không lặp. Chỗ "nối" chưa được vẽ (tinh chỉnh). |
| $\tfrac12\cdot\tfrac12\cdot\tfrac12\cdot1=\tfrac18$ (2-04) | Mỗi thừa số là xác suất của cạnh có số tròn $t$. | Lý do được nhân và tên biến cố: không rút ra được từ trang chiếu (L02-2-04). |

---

## Các đề xuất lần trước: đã làm gì, làm tốt đến đâu

| # | Đề xuất | Trạng thái | Nhận xét |
|---|---|---|---|
| 1 | Đổi thứ tự thành 2-01 → 2-03 → 2-02 → 2-04 → 2-06 → 2-05 → 2-07 | **Đã làm, tốt** | Mỗi chỗ chuyển nay có lý do. 2-03 giải thích vì sao hộp "Môi trường" ở 2-01 chứa xe. 2-06 → 2-05 nối bằng "chạy mãi". |
| 2 | 2-00: đổi thứ tự từ khóa theo thứ tự trang | **Đã làm** | Khớp thứ tự trang. |
| 3 | 2-01: nhánh "Mát, ½" đổi từ nét đứt sang nét liền mờ | **Làm cách khác** | Thêm chú giải "nét đứt: khả năng khác". Màu xám (khả năng khác) và màu xanh đậm (nhanh) phân biệt được, nhưng quy ước này chưa nói ở đâu. Xem 2-05. |
| 4 | 2-02: nhãn "t = 0, quỹ đạo mẫu" | **Đã làm** | Bốn ô nay khớp dòng đầu bảng 2-04. |
| 5 | 2-03: thêm số "nhanh ở Mát: Nóng ½" | **Đã làm** | Nay có số cho thấy môi trường quyết định. |
| 6 | 2-03: chuyển giả thiết xuống sát mũi tên "thấy" | **Đã làm, nhưng mất nội dung** | Vị trí đúng, nhưng nhãn chỉ còn "(giả thiết)", không nói thấy cái gì. |
| 7 | 2-03: "thưởng không còn đo việc lái" | **Đã làm** | |
| 8 | 2-04: lý do của phép nhân ("mỗi bước tung riêng theo cạnh") | **Một phần** | Đã thêm "Từ M". Vẫn thiếu lý do được nhân và tên biến cố mà ⅛ đo. |
| 9 | 2-04: nhãn "T = 4: vào Q" | **Đã làm, tốt** | |
| 10 | 2-05: ví dụ "đua đúng 100 bước", "(N, còn 0 bước)" | **Đã làm, tốt** | Thêm thẻ "giới hạn của chương trình" để đối chiếu, nên hai tình huống nay tách rõ. |
| 11 | 2-05: vẽ cạnh nhanh bằng nét đứt | **Đã làm** | Dòng "Kết thúc" đúng quy ước. Phần nối tiếp sau vạch cắt lại xung đột với chú giải (xem dưới). |
| 12 | 2-05: câu mở về việc phải cắt | **Đã làm** | "Chạy mãi: phải cắt." |
| 13 | 2-06: câu mở nêu vấn đề | **Đã làm, tốt** | "Quỹ đạo mẫu dừng; luôn chậm thì không." |
| 14 | 2-06: chuyển "tổng có thể vô hạn" thành nhãn trên hình | **Đã làm** | "chạy mãi, tổng vô hạn" nằm ngay trên dải +1. |
| 15 | 2-07: viết lại câu bắc cầu | **Làm cách khác, đạt** | "Chỉ thấy đèn: chưa biết N hay M." Câu đúng, dùng chính $S_{99}=\mathrm N$ của câu hỏi, không còn trái với lời giải. |
| 16 | 2-07: lời giải dẫn định nghĩa để loại (C) | **Đã làm** | |
| 17 | 2-07: hình một dải (tùy chọn) | Không làm | Chấp nhận được, vì trang đã ở trần. |
| 18 | Vận dụng ranh giới cho bộ đếm bước ở 2-05 | **Chưa làm** | Xem mục Mạch dẫn dắt. |

**Tóm lại:** gần hết đề xuất đã được làm, và phần lớn làm tốt. Hai đổi thay về thứ tự trang và câu mở giải quyết điểm yếu lớn nhất của lần trước. Còn lại ba việc:
- lý do của phép nhân ở 2-04;
- nội dung của "(giả thiết)" ở 2-03;
- khái niệm ranh giới chưa được vận dụng và chưa được kiểm tra.

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả | Ghi chú |
|---|---|---|
| Bài không có thuật toán chính | ✓ | Không có listing. |
| Mạch mở đầu nêu bài toán, ví dụ chung, ứng dụng có nguồn | ✓ | L02-1-05, 1-06 (xe đua, CS188), 1-07 (Szepesvári 2010), 1-08 (Gymnasium 1.4.0). |
| Mạch khái niệm đi vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Lệch một chỗ** | Mẫu chuyển, quỹ đạo, theo lượt/tiếp diễn và cắt lượt đủ chuỗi, kiểm tra chung ở 2-07. Riêng **ranh giới** (2-03) dừng ở bước phát biểu: không được vận dụng ở trang sau và không có câu kiểm tra. |
| Mỗi mạch nội dung có một "Câu hỏi:" | ✓ | L02-2-07. |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | ✓ | L02-6-12, 6-13. |
| $v_\pi$, $q_\pi$ tính không qua phương trình Bellman | ✓ | L02-5-04, 5-06, 5-08 cộng thưởng trung bình có trọng số. Bài 03 chỉ được nhắc ở trang Tài liệu. |

**Điểm trừ "Mạch dẫn dắt": ranh giới thiếu vận dụng và kiểm tra (L02-2-03 → 2-05, 2-07).**

Chỗ vận dụng tự nhiên đã có sẵn trong mạch: bộ đếm bước ở dòng dưới của hình 2-05. Cuộc đua có luật đúng 100 bước thì bộ đếm thuộc môi trường, vì tác tử không chỉnh được nó, nên bộ đếm phải nằm trong trạng thái. Cách sửa nằm trong luật:
- **2-05:** thêm nhãn "bộ đếm: môi trường" (4 âm tiết, không tính vào số đếm) dưới ô "(N, còn 0 bước)".
- **2-07:** đổi câu hỏi để kiểm cả hai khái niệm. Xem góp ý ở L02-2-07.

---

## Góp ý theo trang

### L02-2-00 (tiêu đề mạch)
Đúng NT-RL-18, từ khóa theo thứ tự trang. Không cần sửa.

### L02-2-01 — Một bước tương tác
- Tốt: thân mũi tên chung ghi $R_{t+1}=2$ trước khi tách hai nhánh ½, và trục thời gian giải thích chỉ số $t+1$. Trang khoảng 29/30 âm tiết.
- **Tinh chỉnh (Trực quan hóa):** câu mở nói "luôn chậm" nhưng hình vẽ hành động nhanh. Lý do là bước nhanh có hai kết quả nên minh họa được việc môi trường tung xác suất, nhưng trang không nói điều này. Không cần thêm chữ, vì ghi chú diễn giả gánh được.

### L02-2-03 — Ranh giới tác tử–môi trường
- **"(giả thiết)" không có nội dung (Ý đồ; Hiểu trực quan).** Đổi nhãn mũi tên thành **"thấy mức nhiệt (giả thiết)"** (5 âm tiết, không tính).
  - Khi đó sinh viên tự nối được ba chỗ: giả thiết này (2-03), "tác tử biết" $S_t$ (2-02), và "Chỉ thấy đèn" (2-07) là gỡ bỏ giả thiết.
  - Trang đang ở 30/30 âm tiết, nên chỉ sửa trong nhãn hình.
- Hình tách tốt hai ý "biết: được" và "sửa: không". Nhánh "nếu sửa được → tự nâng thưởng → không còn đo việc lái" là lý do rõ nhất của mạch.

### L02-2-02 — Mẫu chuyển
- Hình bốn ô kèm ngoặc đã mang ý chính.
- **Tinh chỉnh:** câu "Trực quan." (chọn $A_t$ khi chưa biết $R_{t+1}$) lặp đúng ý của hai ngoặc dưới hình. Câu này nên nối lại vấn đề mà 2-01 đặt ra, vì có trang 2-03 chen giữa:
  > "Trực quan. Ghi từng bước: mỗi bước một bộ."

  Câu mới hơn câu cũ khoảng 1 âm tiết, trang vẫn khoảng 30/30.

### L02-2-04 — Ví dụ: một quỹ đạo
- **Lý do của phép nhân (Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán).** Viết lại dòng ⟨bấm 5⟩:
  > "Từ M, biết dãy hành động: cạnh chỉ theo nút và hành động, nên nhân: $\tfrac12\cdot\tfrac12\cdot\tfrac12\cdot1=\tfrac18$."

  - Câu mới khoảng 16 âm tiết thay cho 13, trang khoảng 27/30.
  - Câu này không đưa tính Markov vào trước. Nó chỉ nói một tính chất của đồ thị, đúng câu mà L02-3-04 sẽ "Nhắc lại".
- **Tên biến cố mà ⅛ đo.** Dưới chú giải "số tròn: bước t", thêm dòng "cả dãy 0→3: ⅛" (≤ 5 âm tiết). Sinh viên khi đó thấy ⅛ là xác suất của cả dãy cạnh có số tròn.
- **Tinh chỉnh (Trực quan hóa):** tô cùng màu nhạt cặp ô $S_{t+1}$ của dòng $t$ và $S_t$ của dòng $t+1$. Màu cho thấy chữ "nối tiếp" và giải thích vì sao công thức quỹ đạo không lặp trạng thái.

### L02-2-06 — Nhiệm vụ theo lượt và tiếp diễn
- Hình đọc được mà không cần chữ ở trang khác. Câu mở mới tạo đúng vấn đề.
- **"Dừng chắc chắn" của luôn nhanh chưa có lý do (Cân bằng trực giác–chứng minh).** Dưới ô "M hoặc N" thêm nhãn **"kẹt ở M: ½·½·⋯ → 0"** (≤ 5 âm tiết). Nhãn này giải thích "chắc chắn" nghĩa là gì: dừng với xác suất 1, dù số bước không bị chặn như ở Tic-tac-toe. Nó cũng dùng lại ngay phép nhân vừa học ở 2-04. Trang đang ở 30/30, nhãn không tính vào số đếm.

### L02-2-05 — Kết thúc và cắt lượt
- Ba dòng hình (kết thúc, cắt lượt, đua đúng 100 bước) tách rõ ba tình huống. Đây là trang tốt nhất của mạch.
- **Nét đứt xung đột với chú giải (Trực quan hóa).**
  - Chú giải trên trang ghi "nét đứt: nhanh". Phần nối tiếp sau vạch cắt lại vẽ nét đứt từ N sang M. Theo đồ thị, từ N lái nhanh chỉ dẫn vào Q, nên đọc theo chú giải thì cạnh này không thể có.
  - Ở 2-01 và 2-03, nét đứt xám nghĩa là "khả năng khác" hay "giả định", nhưng quy ước hai màu này chưa được nói ra.
  - Cách sửa: vẽ phần nối tiếp bằng nét liền mờ (N→M là cạnh chậm), hoặc thêm vào chú giải "xám: chưa quan sát" (4 âm tiết).
- **Vận dụng ranh giới và phân loại (Mạch dẫn dắt).** Ở dòng "đua đúng 100 bước":
  - thêm nhãn "bộ đếm: môi trường" dưới ô (N, còn 0 bước);
  - thêm "→ theo lượt" sau ô "kết thúc".

  Hai nhãn đều ≤ 5 âm tiết. Sinh viên khi đó thấy cách đưa bộ đếm vào trạng thái biến nhiệm vụ tiếp diễn ở 2-06 thành nhiệm vụ theo lượt. Trang đang ở khoảng 30/30 nên chỉ sửa bằng nhãn.
- **Tinh chỉnh:** câu "Lưu ý:" nay lặp đúng dòng dưới của hình. Nếu cần chỗ cho chữ, có thể rút gọn câu này trước.

### L02-2-07 — Câu hỏi: kết thúc hay cắt lượt
- Lời giải và câu bắc cầu đã đúng. Trang ở khoảng 40/40.
- **Câu hỏi quá dễ, và không kiểm ranh giới (Mạch dẫn dắt).** Xe vào Q thì kết thúc là điều hiển nhiên. Phân biệt khó nhất của 2-05 là giới hạn của chương trình khác luật của cuộc đua, và câu hiện tại không kiểm điều này. Đề nghị đổi, giữ nguyên ba phương án và câu bắc cầu:
  > "Câu hỏi: Đua đúng 100 bước, $S_{99}=\mathrm N$, lái chậm: dừng thế nào?"
  > "Lời giải: (A): bộ đếm thuộc môi trường."

  - Lái chậm thì xe không vào Q, nên lý do duy nhất để dừng là bộ đếm.
  - (B) cắt lượt là bẫy cho ai lẫn luật cuộc đua với giới hạn của chương trình.
  - Lời giải kiểm luôn quy tắc ranh giới.
  - Số âm tiết giảm khoảng 3, trang khoảng 37/40.
- **Tinh chỉnh (tùy chọn):** trong Gymnasium, ở bước giới hạn cờ truncated có thể bật cùng terminated. Điều này nên nằm ở ghi chú diễn giả, không cần lên mặt trang.

---

## Đề xuất tổng thể (theo thứ tự ưu tiên, không thêm trang)

1. **2-04:** thêm lý do phép nhân ("cạnh chỉ theo nút và hành động") và nhãn "cả dãy 0→3: ⅛". Việc này lấp chỗ hở cuối cùng ở ý 2 và ý 3 của phần Kể lại.
2. **2-03:** đổi nhãn thành "thấy mức nhiệt (giả thiết)". Việc này nối 2-03 với 2-02 và 2-07, lấp chỗ hở ở ý 1.
3. **2-05 và 2-07:** vận dụng ranh giới bằng nhãn "bộ đếm: môi trường", và đổi câu hỏi sang "đua đúng 100 bước, lái chậm". Như vậy ranh giới đủ chuỗi vận dụng và kiểm tra.
4. **2-05 và 2-06:** sửa nét nối tiếp sau vạch cắt; thêm nhãn "kẹt ở M: ½·½·⋯ → 0".

Mọi sửa đổi trên là đổi nhãn hình (≤ 5 âm tiết) hoặc thay câu với số âm tiết tương đương, nên đều nằm trong trần của từng trang.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Có một câu hỏi về lựa chọn: thầy/cô muốn giữ câu hỏi 2-07 hiện tại (xe vào Q, dễ, kiểm định nghĩa) hay đổi sang biến thể "đua đúng 100 bước, lái chậm" (khó hơn, kiểm cả ranh giới lẫn cắt lượt)? Nếu giữ câu hiện tại thì khái niệm ranh giới không có câu kiểm tra nào trong mạch.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8, lên 8,5: vấn đề (2-01), lý do của ranh giới, phân loại và cắt lượt, cùng câu bắc cầu ở 2-07 nay kể lại được; còn phải đoán giả thiết ở 2-03 nói gì và vì sao mạch cần nó. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8, lên 8,5: các bước đặc tả (ghi bước, vạch ranh giới, nối quỹ đạo, phân loại, hai cách dừng) kể lại được bằng lời, kể cả "đua đúng 100 bước"; còn phép nhân ở 2-04 chỉ có cách làm, chưa có lý do. |
| Mạch dẫn dắt | 8,5 | Mốc 8, lên 8,5: thứ tự mới và các câu mở làm mỗi chỗ chuyển có lý do; còn một lệch NT-RL-14 là ranh giới (2-03) không được vận dụng và không được kiểm tra. |
| Trực quan hóa | 8,5 | Mốc 8, lên 8,5: mọi trang nội dung có hình mang ý chính và 2-05 nay đọc được mà không cần chữ; còn nét đứt N→M ở 2-05 trái chú giải "nét đứt: nhanh", và chỗ nối các dòng ở bảng 2-04 chưa được vẽ. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8, lên 8,5: bộ bốn, quỹ đạo và từng thừa số của ⅛ đều có số xe đua trên trang; ⅛ chưa có tên biến cố và lý do được nhân, nên ý 3 chưa trọn. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8, lên 8,5: ranh giới, cắt lượt và phân loại có cả trực giác lẫn lý do trên hình; phép nhân ở 2-04 và "dừng chắc chắn" của luôn nhanh ở 2-06 còn thiếu lý do. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: hai cờ terminated/truncated, quy tắc đưa bộ đếm vào trạng thái (có ví dụ) và lời giải 2-07 đều gắn với định nghĩa cắt lượt; phần còn lại chỉ là tinh chỉnh, như trường hợp hai cờ cùng bật trong Gymnasium. |
