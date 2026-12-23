# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường · Bài 02", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `7b542db` cộng thay đổi chưa commit; 10 trang (L02-1-01, L02-1-02, L02-1-03, L02-1-04, L02-1-05, L02-1-06, L02-1-07, L02-1-08, L02-1-09, L02-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường · Bài 02" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/1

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
Ảnh đính kèm là 10 trang của phần này, đúng thứ tự trình chiếu (L02-1-01, L02-1-02, L02-1-03, L02-1-04, L02-1-05, L02-1-06, L02-1-07, L02-1-08, L02-1-09, L02-1-10), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Mạch 1 (Mở đầu), Bài 02: nhận xét bản sau chỉnh sửa

Ghi chú về nguồn đọc: tôi đọc theo ảnh. Ở hai chỗ, `mach.md` mô tả hình khác với ảnh, và tôi theo ảnh:
- L02-1-04: ô 6 trong ảnh ghi "đặc tả mục tiêu".
- L02-1-08: ô truncated trong ảnh ghi "tự đặt 100 bước".

---

## Kể lại như sinh viên

**1. Ý đồ của phần này**

Ở Bài 01, giá trị dùng để so các cách hành động. Tic-tac-toe có giá trị vì người chơi thấy cả bàn và ván dừng sau tối đa 9 nước. Theo L02-1-05, một tương tác muốn mỗi cách hành động có giá trị thì cần hai điều:
- Cái tác tử thấy phải đủ để dự báo. Nếu thiếu, một cái thấy ứng với "hai tương lai".
- Tổng thưởng phải hữu hạn. Nếu thiếu, tổng vô hạn.

Phần này đi theo thứ tự: bài toán (L02-1-05), ví dụ xe đua vi phạm cả hai điều (L02-1-06), hai ứng dụng dùng cùng cách kiểm (L02-1-07 tồn kho, L02-1-08 Gymnasium), câu hỏi trung tâm (L02-1-09), rồi câu kiểm tra "cách lái nào chắc chắn chạy mãi" (L02-1-10).

Những chỗ sinh viên chưa kể lại được:
- **"Đủ dự báo" là dự báo cái gì** (thưởng kế, trạng thái kế hay cả hai): không rút ra được từ trang chiếu (L02-1-05). Bìa L02-1-01 cũng chỉ ghi "đủ để dự báo".
- **"Hai tương lai" nghĩa là gì**: không rút ra được từ trang chiếu (L02-1-05). Sinh viên chỉ đoán được nếu tự so trên L02-1-06: lái nhanh ở Mát được +2, lái nhanh ở Nóng nhận −10. Không trang nào nói ra so sánh này. Thẻ "Thấy: cùng đèn tắt" chỉ nêu hiện tượng, chưa nêu hậu quả.
- **Vì sao "tổng vô hạn" làm mất giá trị** (hai tổng vô hạn thì không so được): sinh viên phải tự ghép câu dẫn "so các cách hành động" của L02-1-05 với cột "Thiếu thì". Trang không nói thẳng. Chỗ này đoán được.

**2. Phương pháp: cách đặc tả một tương tác (bài không có thuật toán)**

- *Ý tưởng trong một câu:* vẽ tương tác thành đồ thị trạng thái, rồi kiểm hai thẻ. Thẻ "Thấy" hỏi cái tác tử thấy có đủ không. Thẻ "Dừng" hỏi lượt có dừng không.
- *Kể bằng lời từng bước:*
  1. Đánh dấu trạng thái đầu (mũi tên "bắt đầu" vào Mát).
  2. Mỗi cạnh ghi hành động · xác suất · thưởng. Nét liền là chậm, nét đứt là nhanh.
  3. Đánh dấu trạng thái kết thúc (Quá nhiệt, viền đôi).
  4. Ghi cái tác tử thấy: đèn tắt ở Mát và Nóng, sáng ở Quá nhiệt.
  5. Đặt thẻ "Thấy" (Mát và Nóng cùng đèn tắt) và thẻ "Dừng" (chỉ dừng khi vào Q).

  Tồn kho (L02-1-07) được kiểm cùng cách: ô màu là thứ tác tử thấy hoặc chọn, ô trắng là thứ môi trường quyết; kết quả "Thấy: đủ", "Dừng: không". Gymnasium (L02-1-08) ghép bốn đầu ra của `step(a)` với các ô tương ứng của xe đua.
- *Vì sao giải được vấn đề:* hai thẻ ứng đúng hai hàng "Cần" của L02-1-05. Chữ trong viên thuốc ở L02-1-04 ("đủ để dự báo", "tổng hữu hạn") trùng chữ cột "Cần", nên sinh viên thấy mạch 3 và mạch 4 sẽ xử lý hai điều này.
- *Khác Bài 01 ở đâu:* Tic-tac-toe đạt sẵn cả hai điều. Xe đua trượt cả hai. Tồn kho trượt điều "Dừng".

Những chỗ còn không kể được:
- **CartPole là gì, vì sao "cắt sau 500 bước"**: không rút ra được từ trang chiếu (L02-1-08).
- **Vì sao "sau truncated thưởng vẫn còn"**: ô "tự đặt 100 bước" gợi rằng giới hạn do người dùng đặt, còn xe vẫn chạy được. Nhưng hình không vẽ phần "còn" này, nên lý do chưa rút ra được từ trang chiếu (L02-1-08).
- **Vì sao "không dừng thì ghi từng bước"**: không rút ra được từ trang chiếu (L02-1-10). Lý do "không có cuối ván để chấm" chỉ xuất hiện ở L02-2-01.
- **"Khuôn" nghĩa là gì**: ở L02-1-07, "khuôn" là hai phép kiểm Thấy, Dừng. Ở L02-1-08, "khuôn" là giao diện `step` với bốn đầu ra. Hai trang dùng cùng một chữ cho hai nghĩa.

**3. Công thức xuất hiện (L02-1-02)**

- **$G_t=R_{t+1}+\dots+R_T$:** lợi tức là tổng thưởng từ bước sau $t$ tới bước cuối, giá trị là kỳ vọng của tổng này.
  - $T$ là bước dừng: không rút ra được từ trang chiếu (L02-1-02).
  - Công thức chỉ có nghĩa khi lượt dừng. Đây chính là điều mà hàng "Dừng" của L02-1-05 đặt ra, nhưng hai trang không nối với nhau.
- **$\mathbb E[X+Y]=\mathbb E[X]+\mathbb E[Y]$:** kỳ vọng của tổng bằng tổng kỳ vọng, "dùng khi lấy trung bình". Câu này đã có mục đích. Lấy trung bình cái gì thì chưa nói, nhưng chấp nhận được ở trang nhắc lại.
- **$\sum_k\gamma^k=1/(1-\gamma)$:** tổng vô hạn của các lũy thừa ra số hữu hạn khi $\gamma<1$, "dùng khi cộng mãi". $\gamma$ được định nghĩa ở mạch 4, nên chấp nhận được.
- **Thay số từ ví dụ:** không có dòng nào thay số xe đua vào $G_t$, kể cả dòng đơn giản nhất là "luôn chậm: $1+1+\cdots$".

---

## Đối chiếu với nhận xét lần trước

| Trang | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| L02-1-02 | Dòng nhắc lại nêu mục đích của hai công thức | Đã làm | Tốt: "dùng khi lấy trung bình, khi cộng mãi". |
| L02-1-02 | Thêm "(lượt dừng ở bước $T$)" | Chưa làm | $T$ vẫn không được giải thích. |
| L02-1-02 | Ký hiệu chữ thường, $\Pr(\cdot\mid\cdot)$ | Chưa làm | Ưu tiên thấp. |
| L02-1-03 | Mục tiêu 5 có "sửa thưởng giữ thứ tự" | Đã làm | Tốt. |
| L02-1-04 | Số ô khớp số mạch | Đã làm | Tốt: ô 1–6 trùng mạch 1–6. |
| L02-1-04 | Chú giải nhãn mũi tên | Đã làm | Tốt: chú giải "giới hạn, ghi phía trên" và "cách vá". |
| L02-1-04 | Ô 6 đổi thành "đặc tả mục tiêu" | Đã làm | Tốt. |
| L02-1-05 | Bỏ cột Xe đua, thêm cột "Thiếu thì" | Đã làm | Lỗi thứ tự đã được sửa. Nội dung cột còn quá cô đọng ("hai tương lai"). |
| L02-1-05 | Dòng dẫn nêu mục đích của giá trị | Đã làm | Tốt: "Giá trị dùng để so các cách hành động." |
| L02-1-05 | "≤ 9 nước" | Đã làm | Tốt. |
| L02-1-05 | "đủ dự báo bước sau" | Chưa làm | Vẫn chưa rõ dự báo cái gì. |
| L02-1-05 | Hàng Thưởng hoặc khớp số điều kiện | Làm một phần | Chữ "hai điều kiện" đã bỏ, nên không còn mâu thuẫn trực tiếp. Hàng thưởng chưa thêm (xem góp ý dưới). |
| L02-1-06 | Bỏ dòng "Ký hiệu: ch, nh" | Đã làm | Tốt. |
| L02-1-06 | Thẻ "Dừng: chỉ khi vào Q" | Đã làm | Tốt. |
| L02-1-06 | Thẻ Thấy nêu hậu quả (nhanh thì −10 hay không) | Làm một phần | Có ngoặc nối hai đèn tắt và thẻ "Thấy: cùng đèn tắt", nhưng chưa nêu hậu quả. |
| L02-1-06 | Nhãn "+1 mỗi bước" | Chưa làm | Nhãn vẫn đứng riêng, không nối với ý nào. |
| L02-1-07 | Thẻ có kết luận "Thấy: đủ", "Dừng: không" | Đã làm | Tốt. |
| L02-1-07 | Chú giải màu ô, nhãn "chọn" | Đã làm | Tốt. |
| L02-1-07 | Câu dẫn tránh hiểu thành "kho của Szepesvári" | Đã làm | Câu mới "cùng khuôn thấy, dừng với xe đua" lại khó đọc. |
| L02-1-07 | "nhu cầu mỗi ngày độc lập" | Đã làm | Tốt. |
| L02-1-08 | CartPole: một dòng kết quả hoặc bỏ | Chưa làm | Vẫn chỉ là hình minh họa. |
| L02-1-08 | Lưu ý có lý do | Làm một phần | Câu đã cân, nhưng vẫn là khẳng định, chưa có lý do. |
| L02-1-08 | Ô "info" | Chưa làm | Nit. |
| L02-1-10 | Hỏi chặt bằng "chắc chắn" | Đã làm | Tốt: (A) không còn mơ hồ. |
| L02-1-10 | Lời giải nằm trong hình | Đã làm | Tốt: cạnh chậm tô xanh "chậm: không vào Q", cạnh nhanh từ Nóng tô đỏ "lối duy nhất vào Q". |
| L02-1-10 | Tô đường M→N→Q cho (A) | Chưa làm | Nit, vì "lối duy nhất" đã đủ để suy. |
| L02-1-10 | (C) đổi thành "nhanh ở Mát, chậm ở Nóng" | Chưa làm | Tên vẫn lệch với L02-4-01, L02-5-01. |
| L02-1-10 | Câu chuyển có lý do | Chưa làm | "Không dừng thì ghi từng bước" vẫn thiếu lý do. |

Tóm lại, khoảng 2/3 đề xuất đã được làm, và các lỗi cấu trúc (thứ tự trang, đánh số, chú giải, lời giải trong hình) đã sửa tốt. Phần còn lại là các chỗ nói quá gọn trong bảng L02-1-05 và câu chuyển cuối mạch.

---

## Kiểm trình tự (NT-RL-14) cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt. |
| Mở đầu: bài toán, ví dụ chung (xe đua), ứng dụng có nguồn | **Đạt, đã sửa.** Thứ tự là L02-1-05 bài toán, L02-1-06 xe đua, L02-1-07 tồn kho (Szepesvári 2010), L02-1-08 Gymnasium 1.4.0, L02-1-09 vấn đề trung tâm. Bảng L02-1-05 không còn dùng xe đua trước trang ví dụ. |
| Khung mở đầu (bìa ≤ 22 âm tiết, tiên quyết, mục tiêu, nội dung, vấn đề trung tâm) | Đạt. Bìa khoảng 18 âm tiết. |
| Mạch khái niệm đi vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Không áp cho mạch mở đầu. |
| Mỗi mạch nội dung có một "Câu hỏi:" | Đạt: L02-1-10. L02-1-09 được miễn theo NT11. |
| Bài tập tổng hợp có "Lời giải:" cuối mạch nội dung cuối | Đạt, ở L02-6-13, ngoài phần này. |
| $v_\pi$, $q_\pi$ không qua phương trình Bellman | Mạch 1 không tính $v_\pi$, $q_\pi$. Không vi phạm. |
| Trần trang | Deck có 71/72 trang (10+8+11+9+12+14+7). Các đề xuất dưới đây đều sửa tại chỗ. |

Phần trình tự không còn điểm lệch. Điểm trừ còn lại của "Mạch dẫn dắt" là một chỗ chuyển thiếu lý do (L02-1-10), xem dưới.

---

## Góp ý theo trang (còn cần sửa)

**L02-1-05 (Bài toán): cần sửa trước hết**
- Cột "Thiếu thì", hàng Thấy: đổi "hai tương lai" thành **"một cái thấy, hai tương lai"** (thêm khoảng 3 âm tiết).
- Cột "Cần", hàng Thấy: đổi thành **"đủ dự báo bước sau"** (thêm 2 âm tiết).
- Trang hiện khoảng 32 âm tiết, trần 40 vì không có hình. Hai thay đổi trên đưa trang lên khoảng 37, vẫn trong trần.
- Tùy chọn để đạt "Trực quan hóa" mốc 9: thay chữ ở cột "Thiếu thì" bằng hai biểu tượng nhỏ.
  - Hàng Thấy: một vòng đèn tắt tách thành hai mũi tên tới hai kết cục khác nhau.
  - Hàng Dừng: dải "+1 +1 +1 … → ∞".

  Có hình thì trần trang còn 30, nhưng biểu tượng thay được khoảng 6 âm tiết chữ. Muốn vừa trần thì cột "Cần" phải gọn ở mức hiện tại.

**L02-1-06 (Ví dụ xe đua)**
- Dòng cuối "Mát, Nóng cùng đèn tắt; dừng chỉ khi vào Quá nhiệt." lặp nguyên hai thẻ trong hình. Nên thay bằng câu nêu hậu quả, ví dụ **"Cùng đèn tắt, lái nhanh: +2 ở Mát, −10 ở Nóng."** Câu này dài ngang câu cũ, khoảng 11–12 âm tiết. Nó làm rõ "hai tương lai" của L02-1-05 ngay trên ví dụ, và vá chỗ thứ hai trong mục Kể lại.
- Nhãn "+1 mỗi bước" vẫn đứng riêng. Nên bỏ ở trang này và đưa ý đó sang lời giải L02-1-10 (xem dưới).

**L02-1-07 (Tồn kho)**
- Câu dẫn "cùng khuôn thấy, dừng với xe đua" khó đọc. Đề xuất **"Tồn kho (Szepesvári, 2010): kiểm Thấy và Dừng như xe đua."**
- Trang có hình, chữ ngoài hình khoảng 30–32 âm tiết, sát hoặc vượt trần 30. Nên đổi thẻ "Dừng: không" thành **"Dừng: không có ngày cuối"**. Nhãn này 5 âm tiết nên không tính vào trần. Bỏ dòng "Dừng: không có ngày cuối." ở cuối trang, trang bớt khoảng 5 âm tiết.

**L02-1-08 (Gymnasium)**
- Lưu ý cần lý do nằm trong hình. Thêm sau ô "tự đặt 100 bước" một đoạn nét đứt mờ, nhãn **"xe vẫn chạy tiếp"** (4 âm tiết). Hình này khớp với hình L02-2-05, và sinh viên thấy ngay vì sao sau truncated thưởng vẫn còn.
- CartPole: hoặc bỏ, hoặc đổi nhãn thành hai nhãn ngắn ghép với hai cờ: **"cột đổ: terminated"** và **"500 bước: truncated"**. Như vậy CartPole thành một dòng kết quả của ví dụ phụ, đúng TB25, thay vì hình trang trí.
- Thống nhất nghĩa của "khuôn". Câu dẫn có thể đổi thành "Gymnasium 1.4.0: mỗi bước trả cái thấy, thưởng và hai cờ Dừng." Như vậy "khuôn" ở L02-1-07 và L02-1-08 cùng chỉ hai phép kiểm Thấy, Dừng.
- Nit: mũi tên `step(a)` thêm nhãn "hành động".

**L02-1-10 (Câu hỏi)**
- Câu chuyển ở ⟨bấm 2⟩ đổi thành **"Tổng $1+1+\cdots$ không có cuối: ghi từng bước."** (khoảng 8 âm tiết, câu cũ 6). Một câu này làm được ba việc:
  - Thay số xe đua vào $G_t$ cho trường hợp lượt không dừng (Liên kết ví dụ–toán).
  - Cho lý do của việc "ghi từng bước" (Mạch dẫn dắt).
  - Khớp nhãn "có thể không dừng → ghi từng bước" ở L02-1-04.
- Nit: (C) nên đổi thành "nhanh ở Mát, chậm ở Nóng", trùng tên ở L02-4-01 và L02-5-01. Trang hiện khoảng 25 âm tiết. Làm cả hai sửa đổi thì lên khoảng 30, đúng trần. Nếu phải chọn, ưu tiên câu chuyển.

**L02-1-02 (Tiên quyết)**
- Dòng $G_t$ thêm "(lượt dừng ở bước $T$)". Thêm ghi chú này thì sinh viên thấy công thức Bài 01 cần điều kiện "Dừng" của L02-1-05, và khi mạch 4 viết lại $G_t$ không còn bị bất ngờ.

**L02-1-04 (Nội dung)**
- Ô 2–3 và ô 4–5 được gom trong khối nền màu, nhưng trang không nói vì sao gom. Có hai cách: bỏ nền gom, hoặc thêm chú giải ngắn (khối 2–3 cùng vá "Thấy", khối 4–5 cùng vá "Dừng").
- Nit văn phong: "cách vá" hơi khẩu ngữ. Nên đổi thành "cách khắc phục"; trang Nội dung có trần 60 nên còn chỗ.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch (L02-1-05):** "đủ dự báo" chưa nói dự báo gì, và "hai tương lai" phải đoán. Sửa: L02-1-05 và câu cuối L02-1-06 như trên.
- **Hiểu trực quan, chấm theo cách đặc tả bài toán (L02-1-08):** lý do của Lưu ý và vai trò của CartPole không rút ra được từ trang. Chữ "khuôn" mang hai nghĩa ở L02-1-07 và L02-1-08.
- **Mạch dẫn dắt (L02-1-10):** trình tự NT-RL-14 đã đạt, nhưng còn một chỗ chuyển thiếu lý do ("Không dừng thì ghi từng bước"). Nhóm ô ở L02-1-04 không được giải thích.
- **Trực quan hóa (L02-1-05, L02-1-08):** phép so sánh ở L02-1-05 vẫn là bảng chữ. CartPole chỉ minh họa.
- **Liên kết ví dụ–toán (L02-1-02, L02-1-10):** $G_t$ không có dòng thay số xe đua. $T$ chưa được nêu nghĩa.
- **Cân bằng trực giác–chứng minh (L02-1-05, L02-1-08):** lý do của hai điều kiện chỉ có dạng hai cụm từ ngắn. Lưu ý ở L02-1-08 vẫn chỉ là khẳng định.
- **Từ lý thuyết đến thuật toán, lộ trình bài (L02-1-04):** chữ trong viên thuốc đã khớp cột "Cần", nhưng nền gom ô không được giải thích.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn một câu hỏi làm rõ, không tính vào điểm, đã nêu lần trước mà chưa thấy trả lời trên trang: ví dụ xe đua Mát/Nóng/Quá nhiệt có lấy từ một nguồn có sẵn không (ví dụ bài giảng CS188, UC Berkeley)? Nếu có, nên ghi nguồn một dòng dưới hình L02-1-06 và thêm vào trang Tài liệu tham khảo.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích ("so các cách hành động") và hai điều kiện đã có trên L02-1-05, nhưng "đủ dự báo" và "hai tương lai" vẫn phải đoán. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: cách đặc tả (đồ thị cùng hai thẻ Thấy, Dừng) kể lại được trên L02-1-06 và L02-1-07, còn lý do của Lưu ý và vai trò của CartPole ở L02-1-08 không rút ra được. |
| Mạch dẫn dắt | 8 | Mốc 8: trình tự bài toán → ví dụ → ứng dụng đã đúng, còn một chỗ chuyển thiếu lý do ("ghi từng bước" ở L02-1-10). |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình L02-1-04 và L02-1-10 nay tự đọc được nhờ chú giải và lớp lời giải, chỉ còn phép so sánh L02-1-05 là bảng chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: ví dụ đã nối với hai điều kiện và với bốn đầu ra của Gymnasium, nhưng $G_t$ chưa có dòng thay số xe đua và $T$ chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: lý do của hai điều kiện đã có ở cột "Thiếu thì" nhưng quá cô đọng, và Lưu ý ở L02-1-08 vẫn chỉ là khẳng định. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: L02-1-04 nay có số khớp mạch, chú giải giới hạn và chữ khớp cột "Cần" của L02-1-05, chỉ còn nền gom ô chưa được giải thích. |
