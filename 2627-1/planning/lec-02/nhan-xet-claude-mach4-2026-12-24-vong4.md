# Nhận xét của Claude CLI (thay Codex): mạch 4 "Lợi tức chiết khấu", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `2b3f2ef` cộng thay đổi chưa commit; 9 trang (L02-4-00, L02-4-01, L02-4-02, L02-4-04, L02-4-03, L02-4-05, L02-4-06, L02-4-07, L02-4-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-24-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 9,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Lợi tức chiết khấu" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/4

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
Ảnh đính kèm là 9 trang của phần này, đúng thứ tự trình chiếu (L02-4-00, L02-4-01, L02-4-02, L02-4-04, L02-4-03, L02-4-05, L02-4-06, L02-4-07, L02-4-08), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sửa: mạch 4 "Lợi tức chiết khấu" (L02-4-00 → L02-4-08)

Tôi đã đọc 9 ảnh trang theo thứ tự trình chiếu, cùng `mach.md`, `nhan-xet-truoc.md` và `cac-mach-khac.md`.

*Về nguồn đọc:* trong `mach.md`, mô tả hình của 4-05 nay đã khớp ảnh. Mô tả của 4-04 và 4-03 thì chưa khớp (xem mục Ghi chú không tính điểm). Tôi đọc theo ảnh.

## Kể lại như sinh viên

*Tôi chỉ dựa vào chữ và hình của 9 trang, cộng những gì mạch 1–3 đã dạy: xe đua M/N/Q, quỹ đạo mẫu 2, 1, 2, −10 dừng ở T = 4, nhiệm vụ tiếp diễn, Q ∉ S.*

### 1. Ý đồ của phần này

Xe đua là nhiệm vụ tiếp diễn. Lái "luôn chậm" thì xe không bao giờ vào Q, tổng thưởng 1 + 1 + ⋯ vô hạn. Cách lái "nhanh ở Mát, chậm ở Nóng" cũng cho tổng vô hạn, nên hai cách không so được với nhau (L02-4-01).

Mạch nhân thưởng ở bước k với trọng số γ^k giảm dần để tổng hữu hạn (4-01, 4-02). Sau đó mạch giải thích các ý sau:
- γ chỉnh tầm nhìn gần hay xa (4-04);
- trạng thái hấp thụ giúp lượt có dừng dùng chung công thức (4-03);
- γ^k đọc được như xác suất xe còn chạy (4-05);
- hệ thức truy hồi cho phép tính lùi, và chặn R_max/(1 − γ) bảo đảm *mọi cách lái* có lợi tức hữu hạn (4-06, 4-07).

Mạch kết thúc ở chỗ: lợi tức đã hữu hạn, nhưng còn ngẫu nhiên, nên "chưa so được" (4-08). Câu này khép đúng lời "không so được" ở 4-01. Ý 1 kể lại được trọn vẹn từ mặt trang.

### 2. Các phương pháp xuất hiện

Đây là mạch khái niệm, không có thuật toán chính.

**a. Chiết khấu (4-01, 4-02, 4-04)**
- *Ý tưởng:* thưởng càng xa càng nhẹ. Chờ thêm một bước thì trọng số nhân thêm γ.
- *Làm gì:* thưởng đầu nhân 1, thưởng kế nhân γ, thưởng sau nữa nhân γ², rồi cộng tất cả.
- *Vì sao giải được vấn đề:* tổng các trọng số hữu hạn (1; 2; 10 với γ = 0; ½; 0,9). Mỗi thưởng bị chặn thì tổng có trọng số cũng hữu hạn. Luôn chậm cho 2; nhánh "nhanh, ở lại Mát mãi" cho 4.
- *Khác cách trước:* lợi tức ở L02-1-02 cộng đều tới T, nên chỉ dùng được khi lượt dừng.
- *Với quỹ đạo mẫu:* ô cam k = 3 ở 4-04 cho thấy cùng thưởng −10 góp 0, −1,25 hay −7,29 tùy γ. Nhãn "quỹ đạo mẫu, t = 0" giúp tôi khỏi phải đoán R₄ là thưởng nào.

**b. Trạng thái hấp thụ (4-03)**
- *Ý tưởng:* sau khi kết thúc, coi như xe đứng mãi ở Q, mỗi bước nhận thưởng 0.
- *Làm gì:* nối thêm 0, 0, … vào dãy 2, 1, 2, −10. Khi đó lượt dừng và lượt không dừng đều là dãy vô hạn.
- *Vì sao giải được vấn đề:* công thức tổng tới ∞ ở 4-02 dùng được cho cả hai loại lượt, và G_T = 0.

**c. Trọng số như xác suất còn chạy (4-05)**
- *Ý tưởng:* giả sử sau mỗi bước, một đồng xu riêng (không phụ thuộc xe) cho dừng với xác suất 1 − γ. Khi đó γ^k là xác suất xe còn chạy tới bước k.
- *Làm gì:*
  1. Mỗi bước, xe đi tiếp (mũi tên γ) hoặc rơi vào ô "dừng: hấp thụ, thưởng 0".
  2. Thưởng ở bước k góp "thưởng × xác suất còn chạy".
  3. Cộng 2·1 + 1·½ + 2·¼ − 10·⅛ được 1,75 = G₀.
- Nhãn cột nay chỉ ghi "bước 0…3", có thêm "đồng xu riêng". Tôi không còn đọc nhầm ½ thành xác suất chuyển M → N.
- **Không rút ra được từ trang chiếu (L02-4-05):** dòng Kết luận nói "G₀ là trung bình tổng thưởng theo lúc dừng". Trên trang tôi chỉ thấy phép cộng "thưởng × xác suất còn chạy". Tôi không thấy các lúc dừng, tổng thưởng ứng với mỗi lúc dừng, hay phép lấy trung bình nào ra 1,75. Bước nối "trung bình của tổng = cộng các thưởng nhân xác suất còn nhận" phải dùng E[X+Y] ở L02-1-02, và trang không chỉ ra điều đó.
- **Chỗ phải đoán (L02-4-05):** "lúc dừng" là lúc đồng xu cho dừng hay lúc vào Q ở T = 4? Hình gom cả hai vào cùng ô xám. Mũi tên xuống từ bước 3 trông như cũng do đồng xu quyết định, trong khi ở đó xe vào Q chắc chắn.

**d. Tính ngược lợi tức (4-06, 4-07)**
- *Ý tưởng:* lợi tức bây giờ bằng thưởng kế cộng γ lần lợi tức từ bước sau.
- *Làm gì:* bắt đầu từ G₄ = 0. Lùi từng bước: nhân ½ rồi cộng thưởng của bước đó. Được −10; −3; −0,5; 1,75.
- *Vì sao đúng:* ngoặc (2) ở 4-06 chỉ ra phần đuôi chính là G_{t+1}. Dòng Trực quan cho thấy điều này trên dãy luôn chậm (½ + ¼ + ⋯ = ½·(1 + ½ + ⋯)). Phần này nay kể lại được.
- *Khác cách trước:* cộng chuỗi cũng ra 1,75. Tính lùi cho *mọi* G_t chỉ trong một lượt.
- **Chỗ phải đoán (L02-4-06):** trang mở bằng "Tính lùi từng bước." nhưng chưa nói vì sao cần tính lùi khi cộng chuỗi đã ra số. Lý do chỉ xuất hiện ở trang sau (4-07).

**e. Chặn của lợi tức (4-06)**
- *Ý tưởng:* mọi thưởng nằm trong ±R_max, nên lợi tức nằm trong ±R_max nhân tổng các trọng số.
- *Với xe đua:* "mọi cách lái, |G_t| ≤ 20". Bảng ở 4-07 kiểm lại: "Mọi G_t trong [−20, 20]". Vấn đề ở 4-01 được đóng cho mọi cách lái.

### 3. Các công thức chính

- **G_t = Σ γ^k R_{t+k+1}** (4-02):
  - (1) γ^k là phần được tính của thưởng cách k bước.
  - (2) R_{t+k+1} là thưởng nhận sau k bước.
  - "T = ∞ ⇒ γ < 1": lượt không dừng thì buộc phải chiết khấu.
  - Thay số: luôn chậm ra 2 (4-01); nhánh ở lại Mát ra 4 (4-02). Kể lại được.
- **R_k = 0 (k > T) ⇒ G_T = 0** (4-03): sau khi kết thúc chỉ còn thưởng 0, nên lợi tức tại lúc kết thúc bằng 0. Kể lại được.
- **Σ thưởng × xác suất còn chạy = 1,75 = G₀** (4-05):
  - Màu cam là thưởng, màu xanh là xác suất còn chạy.
  - Vế "G₀ là trung bình tổng thưởng" **không rút ra được từ trang chiếu (L02-4-05)**, như đã nêu ở 2c.
- **G_t = R_{t+1} + γ G_{t+1}, G_T = 0** (4-06):
  - (1) là thưởng kế, nhận nguyên.
  - (2) là lợi tức từ bước sau, bị nhân γ.
  - G_T = 0 là điểm xuất phát khi lùi.
  - Thay số ở bảng 4-07. Kể lại được.
- **|G_t| ≤ R_max/(1 − γ)** (4-06):
  - R_max chặn độ lớn mọi thưởng (|−10|).
  - (3) là tổng các trọng số.
  - Thay số ra 20. Kể lại được.

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| 4-05: bỏ tên trạng thái ở nhãn cột | Đã làm | Tốt. Hết chỗ γ = ½ trùng với xác suất chuyển ½. |
| 4-05: nhãn "đồng xu riêng" | Đã làm | Tốt. Cùng với Giả thiết, tách được γ khỏi môi trường. |
| 4-05: Giả thiết "dừng độc lập với xe, xác suất 1 − γ" | Đã làm nguyên văn | Tốt. |
| 4-05: dòng cuối nói cách đọc này để làm gì | Đã làm (nhãn "Kết luận:", nằm trong danh sách được phép) | Vế "γ < 1 như dừng ngẫu nhiên" tốt. Vế "trung bình tổng thưởng theo lúc dừng" là khẳng định chưa có đường tính, và "lúc dừng" còn lẫn với T = 4. |
| 4-05: tô hai màu trong ô "góp vào G₀" | Chưa làm | Theo ảnh, chữ trong ô vẫn một màu. Trong công thức dưới hình, thừa số "1" của 2·1 cũng chưa tô xanh. |
| 4-06: Trực quan tách đuôi | Đã làm nguyên văn | Tốt. Hết con số G₁ = 2 không có đường tính. |
| 4-06: Ý nghĩa "mọi cách lái" | Đã làm | Tốt. Chặn nay đóng vấn đề ở 4-01. |
| 4-06: thêm "(recursion)" | Đã làm (ở tiêu đề) | Tốt. |
| 4-02: dòng "Nhanh ở Mát, xe ở lại Mát mãi", rút Trực quan | Đã làm | Tốt. Đọc được là một nhánh của cách lái thứ hai. |
| 4-07: "Cách khác: cộng chuỗi, cùng 1,75." | Đã làm | Tốt. Hết lặp phép cộng của 4-05. |
| 4-04: ghi rõ t = 0 | Đã làm ("quỹ đạo mẫu, t = 0") | Tốt. |
| Mô tả hình trong `mach.md` | Làm một phần | 4-05 đã khớp; 4-04 và 4-03 chưa khớp. |

**Tóm lại:** 10/12 đề xuất đã làm, phần lớn làm nguyên văn và làm tốt. Ba chỗ hở của vòng trước (4-05 dễ đọc nhầm, G₁ = 2, chặn chưa nói "mọi cách lái") đều đã đóng. Còn một chỗ hở thật ở 4-05: lời khẳng định "trung bình" chưa có số. Lời khẳng định này do đúng đề xuất vòng trước đưa lên mặt trang, nên đây là phần còn thiếu của đề xuất đó, không phải lỗi mới của tác giả.

## Kiểm trình tự học phần (NT-RL-14)

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt. Không có trang "Thuật toán." hay listing; tính ngược ở 4-07 là phép tính tay. |
| Mở đầu: bài toán, ví dụ xe đua, ứng dụng có nguồn | Đạt (ngoài phạm vi chấm): L02-1-05, 1-06 (CS188), 1-07 (Szepesvári 2010), 1-08 (Gymnasium 1.4.0). |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Đạt về khung.** Vấn đề có số (4-01) → trực giác và định nghĩa (4-02) → vai trò của γ có số (4-04) → hấp thụ (4-03) → diễn giải có số (4-05) → trực giác và mệnh đề (4-06) → vận dụng (4-07) → kiểm tra (4-08). **Còn lệch nhỏ, trừ ở "Mạch dẫn dắt":** (i) ở 4-06, dòng dẫn nêu cách làm ("Tính lùi từng bước") chứ không nêu vấn đề, và lý do chỉ có ở 4-07; (ii) kết luận của 4-05 chưa được trang nào sau trong mạch dùng tới. |
| Mỗi mạch nội dung có "Câu hỏi:" | Đạt: L02-4-08. Câu hỏi kiểm đúng giả thiết "T = ∞ ⇒ γ < 1". |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt (ngoài phạm vi): L02-6-12, 6-13. Bài 02.11–02.14 được xếp cho mạch 4 ở L02-7-05. |
| v_π, q_π không qua phương trình Bellman | Đạt. Mạch chỉ có truy hồi trên G_t của một dãy thưởng cho sẵn, không lấy kỳ vọng và không giải phương trình. |

## Nhận xét và đề xuất theo trang

### L02-4-05: xác suất còn chạy (ưu tiên cao nhất)

**1. Cho "trung bình tổng thưởng" một đường tính trên số** (Liên kết ví dụ–toán, Hiểu trực quan).

Công thức hiển thị dưới hình hiện lặp đúng hàng "góp vào G₀" (hàng này đã có "= 1,75"). Có thể thay nó bằng cách tính thứ hai, theo từng lúc dừng:
- **Trong ô xám**, ngay dưới bốn đầu mũi tên, ghi tổng thưởng tới lúc dừng: **2 · 3 · 5 · −5**. Thêm nhãn hàng ngắn "tổng tới lúc dừng" (4 âm tiết). Chuyển chữ "hấp thụ, thưởng 0" sang cạnh vòng tự về bên phải.
- **Mũi tên xuống từ bước 3:** đổi nhãn thành "vào Q" để thấy ở đó xe dừng chắc chắn, không do đồng xu.
- **Công thức hiển thị mới** (vẫn chỉ một công thức hiển thị):
  $G_0=\tfrac12\cdot2+\tfrac14\cdot3+\tfrac18\cdot5+\tfrac18\cdot(-5)=1{,}75$.
  Tô xanh ½, ¼, ⅛, ⅛ (xác suất dừng ở đó = cột còn chạy × dừng ½; riêng ⅛ cuối là xác suất còn chạy tới Q). Tô cam 2, 3, 5, −5.
- **Kết luận:** "theo lúc dừng" → "theo đồng xu" (cùng số âm tiết), cho khớp nhãn "đồng xu riêng" và không lẫn với T = 4.

Lợi ích:
- Hai cách cộng (theo từng thưởng ở hàng góp, theo từng lúc dừng ở công thức) cùng ra 1,75. Đó chính là ý tưởng chứng minh của Kết luận.
- Ô "−5" là tổng thưởng khi xe chạy tới Q. Khi γ = 1 thì đồng xu không bao giờ cho dừng, xe luôn tới Q, nên ô này chuẩn bị trực tiếp đáp án (A) −5 ở 4-08. Kết luận của 4-05 nhờ đó được dùng lại trong mạch, giải luôn lệch (ii) ở phần kiểm trình tự.
- Số âm tiết gần như không đổi: nhãn ≤ 5 âm tiết, các số trong hình không tính.

**2. Tinh chỉnh:** tô hai màu trong các ô góp (thừa số thưởng màu cam, thừa số xác suất màu xanh), để hình đọc được mà không cần công thức.

### L02-4-06: truy hồi và chặn

**1. Dòng dẫn nêu lý do, không nêu cách làm** (Mạch dẫn dắt). Đổi "Tính lùi từng bước." thành **"Lùi một lượt, có mọi G_t."** (khoảng +2 âm tiết, +1 ký hiệu nội dòng). Lợi ích của tính lùi khi đó lộ ra ngay ở trang phát biểu thay vì đợi tới 4-07.

**2. Gộp dòng Trực quan thành một công thức nội dòng** để bù số âm tiết và số ký hiệu, đồng thời gọi tên G₁:

> **Trực quan.** Luôn chậm: $G_0=1+\tfrac12\bigl(1+\tfrac12+\cdots\bigr)=1+\tfrac12G_1=1+\tfrac12\cdot2$.

- Dòng này bỏ "nên" và một công thức (−2 âm tiết, −1 ký hiệu).
- Hình dạng "(1) + γ·(2)" của mệnh đề hiện trên ví dụ, có chữ G₁ để khớp với ngoặc (2) = G_{t+1}.
- Sau hai sửa đổi, trang giữ khoảng 39/40 âm tiết và 4 ký hiệu nội dòng (ước lượng của tôi; nên chạy `deck_lint.py`).

### L02-4-07: tính ngược

Nhãn "nhánh khác, ½" đặt cạnh "γ = ½" và các mũi tên "×½". Đây chính là kiểu trùng ½ đã được gỡ ở 4-05: sinh viên có thể đọc "×½" thành xác suất nhánh. Đề xuất bỏ số, chỉ ghi **"nhánh khác"**. Vòng nét đứt ở Mát đủ để chuẩn bị cho câu "Xe có thể ở lại Mát" ở 4-08. Trang bớt 1 âm tiết. Phần còn lại giữ nguyên; đây vẫn là trang tốt nhất của mạch.

### L02-4-04: trọng số theo γ

Dòng "Nhìn xa (farsighted): γ gần 1, như 0,9⁷ ≈ 0,48" dễ đọc thành "γ gần 1, ví dụ γ = 0,9⁷". Đề xuất viết **$\gamma^7=0{,}9^7\approx0{,}48$** (cùng số âm tiết) để thấy đây là trọng số ở bước 7, khớp nhãn 0,48 trên hình.

### L02-4-02: định nghĩa

Tinh chỉnh màu: trong dòng "2 + ½·2 + ¼·2 + ⋯ = 4", tô ½ và ¼ màu xanh của γ, như cách tô ở công thức định nghĩa ngay trên.

### L02-4-01, L02-4-03, L02-4-08

Đạt, không có đề xuất bắt buộc. Trang 4-08 đã khoảng 38/40 âm tiết (ước lượng). Sửa ở 4-05 (ô −5) đã nối sẵn tới đáp án (A), nên không cần thêm chữ vào Lời giải.

## Ghi chú không tính điểm

Mô tả hình trong `mach.md` chưa theo kịp ảnh ở hai trang:

| Trang | Mô tả hình còn ghi | Ảnh hiện tại |
|---|---|---|
| 4-04 | Không nhắc ô cam k = 3, các nhãn "R₄ = −10 góp 0 / −1,25 / −7,29", nhãn "quỹ đạo mẫu, t = 0" | Có đủ các nhãn này |
| 4-03 | "ghi Q hấp thụ" | "Q hấp thụ, ngoài S" |

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn ba điểm cần xác nhận bằng `deck_lint.py`, không ảnh hưởng điểm:

1. **L02-4-01:** lint có tính nhãn hàng của bảng ("phần thưởng", "tổng có trọng số", …) vào số âm tiết không? Nếu có, trang khoảng 40/40.
2. **L02-4-04:** các nhãn hình dạng "tổng tới ∞ = 1/(1 − γ) = 2" có bị tính là nhãn dài hơn 5 âm tiết không? Chữ trên trang đã gần 30.
3. **L02-4-06 và L02-4-08:** theo ước lượng của tôi, hai trang ở khoảng 38–39/40. Mọi sửa đổi phải là đổi chỗ, không thêm. Đề xuất ở 4-06 đã được cân để trung hòa.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: vấn đề (4-01), chặn "mọi cách lái" (4-06) và trạm dừng "chưa so được" (4-08) nay kể lại được trọn từ mặt trang, nhưng phần Kể lại còn một chỗ không rút ra được ở 4-05 nên chưa đủ điều kiện lên 9. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8: chiết khấu, hấp thụ, xác suất còn chạy và tính ngược đều kể được bằng lời kèm lý do; còn bước then chốt "G₀ là trung bình tổng thưởng" ở 4-05 chỉ được khẳng định, không có đường tính qua các lúc dừng. |
| Mạch dẫn dắt | 8,5 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước trên chung quỹ đạo mẫu; còn dòng dẫn 4-06 nêu cách làm chứ không nêu lý do tính lùi, và kết luận 4-05 chưa được trang sau dùng lại. |
| Trực quan hóa | 9 | Mốc 9: bảng hiện dần, ba biểu đồ γ có ô R₄, dòng thời gian hấp thụ, sơ đồ còn chạy có đồng xu riêng và chuỗi lùi mang đủ cấu trúc và quá trình; phần còn lại là tinh chỉnh (tổng theo lúc dừng trong ô xám, tô hai màu ô góp, bỏ "½" ở nhánh khác 4-07). |
| Liên kết ví dụ–toán | 8,5 | Mốc 8: mọi công thức chính có dòng thay số xe đua (2; 4; G_T = 0; 1,75; −10, −3, −0,5, 1,75; 20; −5) và G₁ đã có đường tính, nhưng vế "trung bình tổng thưởng theo lúc dừng" ở 4-05 chưa có số nào trên trang. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: định nghĩa, hấp thụ và mệnh đề (a)(b) đều có trực giác trên ví dụ cùng dòng chứng minh nằm trong ngoặc; cách tính thứ hai ở 4-05 chỉ là tinh chỉnh để diễn giải có ý tưởng chứng minh. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi bước tính ngược ở 4-07 gắn với một tính chất đã nêu (G_T = 0 ở 4-03, nhân γ rồi cộng thưởng ở 4-06, kiểm [−20, 20] bằng chặn (b)), và lợi ích "một lượt lùi cho mọi G_t" ghi ngay trên trang. |
