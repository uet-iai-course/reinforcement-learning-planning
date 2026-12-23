# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường · Bài 02", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `561d03d`; 10 trang (L02-1-01, L02-1-02, L02-1-03, L02-1-04, L02-1-05, L02-1-06, L02-1-07, L02-1-08, L02-1-09, L02-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 9,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,38).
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
# Mạch 1 (Mở đầu), Bài 02: nhận xét bản sau chỉnh sửa (vòng 3)

Tôi đọc theo ảnh và chỉ dùng `mach.md` để đọc chính xác công thức. Ở hai chỗ, `mach.md` ghi khác ảnh, và tôi theo ảnh: ô 6 của L02-1-04 ghi "đặc tả mục tiêu"; ô truncated của L02-1-08 ghi "tự đặt 100 bước".

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở Bài 01, lợi tức là tổng thưởng tới bước dừng $T$, còn giá trị là kỳ vọng của lợi tức (L02-1-02). Giá trị dùng để so các cách hành động (L02-1-05). Phần này hỏi: phải mô tả một tương tác thế nào để mỗi cách hành động có một giá trị xác định (L02-1-09).

Bảng L02-1-05 nêu hai điều cần có:
- **Thấy:** cái tác tử thấy phải đủ để dự báo bước sau. Nếu thiếu, cùng một cái thấy dẫn tới hai tương lai.
- **Dừng:** lượt phải dừng để tổng hữu hạn. Nếu thiếu, tổng vô hạn.

Phần này đi theo thứ tự sau:
- Tic-tac-toe đạt cả hai điều.
- Xe đua trượt cả hai. Cùng đèn tắt mà lái nhanh thì được +2 ở Mát, nhận −10 ở Nóng. Xe chỉ dừng khi vào Q.
- Tồn kho thấy đủ, nhưng không có ngày cuối.
- Gymnasium cho thấy hai điều này trong mã: một quan sát và hai cờ dừng.
- Câu hỏi kiểm tra "cách lái nào chắc chắn chạy mãi" khép mạch và mở sang "ghi từng bước". Ô 2 của sơ đồ L02-1-04 dùng đúng chữ này.

Những chỗ sinh viên còn phải đoán hoặc không kể lại được:
- **Vì sao "tổng vô hạn" làm mất giá trị.** Sinh viên phải tự ghép câu dẫn "so các cách hành động" với ô "tổng vô hạn" để suy ra rằng hai tổng vô hạn thì không so được. Đây là chỗ phải đoán (L02-1-05). Câu "không so được" chỉ xuất hiện ở L02-4-01.
- **Vì sao lượt không dừng thì phải "ghi từng bước".** Không rút ra được từ trang chiếu (L02-1-10). Lý do "không có cuối ván để chấm" chỉ có ở L02-2-01. Sơ đồ L02-1-04 cho biết "ghi từng bước" là cách khắc phục cho "có thể không dừng", nhưng không nói vì sao nó khắc phục được.
- **"Một cái thấy, hai tương lai" thì giá trị không xác định, sao không lấy trung bình +2 và −10?** Một sinh viên hay vặn sẽ hỏi câu này. Lý do (tỉ lệ ở Mát hay Nóng tùy lịch sử) thuộc L02-3-01. Ở trang mở đầu, chỗ này chấp nhận được.

### 2. Phương pháp: cách đặc tả một tương tác (bài không có thuật toán)

**Ý tưởng trong một câu:** vẽ tương tác thành đồ thị trạng thái, rồi kiểm hai thẻ: Thấy (cái tác tử thấy có đủ để dự báo không) và Dừng (lượt có dừng không).

**Các bước, kể bằng lời (L02-1-06):**
1. Mũi tên "bắt đầu" chỉ trạng thái đầu.
2. Mỗi cạnh ghi hành động · xác suất · thưởng. Nét liền là chậm, nét đứt là nhanh.
3. Trạng thái kết thúc có viền đôi (Quá nhiệt).
4. Ghi cái tác tử thấy: đèn tắt ở Mát và Nóng, đèn sáng ở Q.
5. Đặt thẻ Thấy. Ngoặc nối hai đèn tắt, kèm câu hậu quả: lái nhanh được +2 ở Mát nhưng −10 ở Nóng.
6. Đặt thẻ Dừng: "chỉ khi vào Q".

**Áp dụng lại:**
- Tồn kho (L02-1-07): ô tô màu là thứ tác tử thấy hoặc chọn, ô trắng là thứ môi trường quyết. Kết quả là "Thấy: đủ" (vì nhu cầu mỗi ngày độc lập) và "Dừng: không có ngày cuối".
- Gymnasium (L02-1-08): `step(a)` trả quan sát (ứng với đèn báo), thưởng (1, 2, −10), terminated (vào Q) và truncated (tự đặt 100 bước, sau đó xe vẫn chạy tiếp). Vì vậy sau truncated thưởng vẫn còn, sau terminated thì hết. CartPole kết thúc lượt bằng terminated khi cột đổ, và bị cắt bằng truncated ở bước 500.

**Vì sao cách này giải được vấn đề:** hai thẻ ứng đúng hai hàng "Cần" của L02-1-05. Hai viên "đủ để dự báo" và "tổng hữu hạn" trên L02-1-04 cho thấy mạch 3 và mạch 4 sẽ xử lý hai điều này.

**Khác Bài 01 ở đâu:** Bài 01 (Tic-tac-toe) có sẵn cả hai điều nên cộng thưởng tới cuối ván là được. Ở đây phải kiểm trước khi cộng.

Phần này kể lại được trọn từ mặt trang. Còn hai chỗ chỉ cần tinh chỉnh:
- Thẻ "Thấy" ở L02-1-08 không có kết luận như thẻ ở L02-1-07.
- "Tự đặt" ở L02-1-08 không rõ ai đặt. Mũi tên "xe vẫn chạy tiếp" đủ để đoán là người dùng đặt.

### 3. Công thức xuất hiện (L02-1-02)

- **$G_t=R_{t+1}+\dots+R_T$:** lợi tức cộng thưởng từ bước sau $t$ tới bước dừng $T$. Trang nay đã ghi "lượt dừng ở bước $T$". Giá trị là kỳ vọng của tổng này. Công thức này cần lượt dừng, tức điều kiện Dừng của L02-1-05.
- **$\mathbb E[X+Y]=\mathbb E[X]+\mathbb E[Y]$:** kỳ vọng của tổng bằng tổng các kỳ vọng, "dùng khi lấy trung bình". Trang chưa nói lấy trung bình cái gì; ở trang nhắc lại thì chấp nhận được.
- **$\sum_k\gamma^k=1/(1-\gamma)$ với $0\le\gamma<1$:** cộng vô hạn các lũy thừa vẫn ra số hữu hạn, "dùng khi cộng mãi". Ở đây $\gamma$ chỉ là một số trong $[0,1)$, nên đọc được.
- **Thay số từ ví dụ:** L02-1-10 có "$1+1+\cdots$ không dừng". Đây là lợi tức của "luôn chậm", nhưng trang không gọi nó là $G$, nên sinh viên phải tự nối với dòng $G_t$ của L02-1-02.

---

## Đối chiếu với nhận xét lần trước

| Trang | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| L02-1-02 | Thêm "lượt dừng ở bước $T$" | Đã làm | Tốt: $T$ nay có nghĩa, và $G_t$ nối được với hàng Dừng. |
| L02-1-02 | Ký hiệu chữ thường, $\Pr$ | Chưa làm | Ưu tiên thấp, không trừ. |
| L02-1-04 | Giải thích việc gom ô | Đã làm, khác cách đề xuất | Tốt: hai nhãn khối "mô tả môi trường" (ô 2–3) và "đo cách hành động" (ô 4–5) rõ hơn cách gom theo Thấy/Dừng đã đề xuất. |
| L02-1-04 | "cách vá" thành "cách khắc phục" | Đã làm | Tốt. |
| L02-1-05 | "một cái thấy, hai tương lai" | Đã làm | Tốt. |
| L02-1-05 | "đủ dự báo bước sau" | Đã làm | Tốt. |
| L02-1-05 | Biểu tượng thay chữ ở cột "Thiếu thì" (tùy chọn) | Chưa làm | Bảng chữ vẫn đọc được. Xem góp ý về hậu quả "không so được". |
| L02-1-06 | Dòng cuối nêu hậu quả của Thấy | Đã làm đúng đề xuất | Rất tốt: "Cùng đèn tắt, lái nhanh: +2 ở Mát, −10 ở Nóng" làm "hai tương lai" của L02-1-05 thành số cụ thể. |
| L02-1-06 | Nhãn "+1 mỗi bước" | Chưa làm | Nhãn vẫn đứng riêng, lặp nhãn cạnh "ch · 1 · +1". |
| L02-1-06 | Ghi nguồn xe đua (câu hỏi cho tác giả) | Đã làm | Tốt: dòng "Theo CS188…" dưới hình, và có trong Tài liệu tham khảo (L02-7-06). |
| L02-1-07 | Câu dẫn "kiểm Thấy và Dừng như xe đua" | Đã làm đúng đề xuất | Tốt: không còn chữ "khuôn". |
| L02-1-07 | Thẻ "Dừng: không có ngày cuối", bỏ dòng lặp | Đã làm | Tốt: trang khoảng 27 âm tiết, dưới trần 30. |
| L02-1-08 | "xe vẫn chạy tiếp" sau truncated | Đã làm | Tốt: Lưu ý nay có lý do vẽ trong hình. |
| L02-1-08 | CartPole thành hai nhãn ghép với hai cờ | Đã làm | Tốt: CartPole thành một dòng kết quả của ví dụ phụ, không còn là hình trang trí. |
| L02-1-08 | Thống nhất chữ "khuôn" | Đã làm (bỏ chữ) | Tốt. |
| L02-1-08 | Nhãn "hành động" trên `step(a)` | Đã làm | Tốt. |
| L02-1-10 | Câu chuyển có lý do | Làm một phần | Đã thêm "$1+1+\cdots$" (thay số), nhưng vẫn chưa nói vì sao không dừng thì phải ghi từng bước. |
| L02-1-10 | (C) đổi thành "nhanh ở Mát, chậm ở Nóng" | Chưa làm | Nit. Tên này khớp L02-2-06 nhưng lệch L02-4-01 và L02-5-01. |

Tóm lại, gần như mọi đề xuất có tác động đã được làm, nhiều chỗ làm đúng nguyên văn. Lớn nhất là L02-1-06 (hậu quả của Thấy) và L02-1-08 (lý do của Lưu ý, vai trò của CartPole). Phần còn lại tập trung ở câu chuyển cuối mạch và ở hậu quả của hàng Dừng.

---

## Kiểm trình tự (NT-RL-14) cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt. |
| Khung mở đầu (bìa, tiên quyết, mục tiêu, nội dung, vấn đề trung tâm) | Đạt. Dòng phụ của bìa khoảng 17 âm tiết (≤ 22). Có 5 mục tiêu. |
| Mở đầu nêu bài toán, ví dụ chung, ứng dụng có nguồn | Đạt. Thứ tự: L02-1-05 bài toán, L02-1-06 xe đua (nguồn CS188), L02-1-07 tồn kho (Szepesvári 2010), L02-1-08 Gymnasium 1.4.0. Bảng L02-1-05 chỉ dùng Tic-tac-toe của Bài 01, không dùng trước số liệu của xe đua. |
| Mạch khái niệm đi vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Không áp cho mạch mở đầu. Xem lướt các mạch 2–6 (ngoài phạm vi chấm) không thấy lệch lớn. |
| Mỗi mạch nội dung có một "Câu hỏi:" | Đạt: L02-1-10. L02-1-09 được miễn theo NT11. Các mạch 2–6 đều có (L02-2-07, L02-3-10, L02-4-08, L02-5-11, L02-6-11). |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt: L02-6-12 và L02-6-13, ngoài phần này. |
| $v_\pi$, $q_\pi$ không qua phương trình Bellman | Mạch 1 không tính $v_\pi$ hay $q_\pi$. Các mạch sau tính bằng tổng chiết khấu của thưởng trung bình (L02-5-04, L02-5-06, L02-5-08). Hệ thức truy hồi ở L02-4-06 là của lợi tức, không phải Bellman. Không vi phạm. |
| Trần trang | Deck nay đúng 72/72 trang (10+8+12+9+12+14+7) và 7 mạch. Mọi đề xuất dưới đây đều sửa tại chỗ, không thêm trang. |

Trình tự không còn điểm lệch. Điểm trừ còn lại của "Mạch dẫn dắt" là câu chuyển cuối L02-1-10.

---

## Góp ý theo trang (theo thứ tự ưu tiên)

**1. L02-1-10: câu chuyển ⟨bấm 2⟩ (cần sửa trước hết)**

Đổi "$1+1+\cdots$ không dừng: ghi từng bước." thành **"$G_0=1+1+\cdots$: không có $T$, ghi từng bước."**
- Cả biểu thức $G_0=1+1+\cdots$ vẫn tính là một công thức nội dòng, nên câu chỉ dài thêm khoảng 1 âm tiết.
- Một câu làm được ba việc:
  - Có dòng thay số xe đua vào chính $G_t$ của L02-1-02 (Liên kết ví dụ–toán).
  - Nêu lý do: công thức Bài 01 cần bước dừng $T$; "luôn chậm" không có $T$ nên phải mô tả theo từng bước (Mạch dẫn dắt).
  - Khớp nhãn "có thể không dừng → ghi từng bước" ở L02-1-04.
- Trang đang sát trần 30. Để bù, rút câu hỏi thành "Cách lái nào chắc chạy mãi?" (bớt 1 âm tiết).

**2. L02-1-05: hậu quả của hàng Dừng**

Ô "tổng vô hạn" đổi thành **"vô hạn, không so được"** (thêm 2 âm tiết). Để giữ trang trong trần 40 (hiện khoảng 38), rút câu dẫn thành "Giá trị để so các cách hành động." (bớt 1). Sau sửa, cột "Thiếu thì" nói thẳng vì sao mất giá trị, đối xứng với câu dẫn.

**3. L02-1-06: nhãn "+1 mỗi bước"**

Đổi thành **"chậm mãi: +1 mỗi bước"**. Nhãn 5 âm tiết nên không tính vào trần. Nhãn lẻ khi đó thành bằng chứng cho thẻ "Dừng: chỉ khi vào Q": vòng chậm ở Mát không bao giờ dừng, thưởng cộng mãi. Nó cũng chuẩn bị cho câu hỏi L02-1-10.

**4. L02-1-08: hai thẻ trong hình**
- Thẻ "Thấy" cạnh ô "quan sát" đổi thành **"Thấy: chưa chắc đủ"** (4 âm tiết). Bài học thực hành của trang là: Gymnasium tách sẵn hai cờ Dừng, nhưng không bảo đảm quan sát đủ (với xe đua, quan sát là đèn báo). Thẻ hiện tại chỉ dán nhãn mà không kết luận, trong khi L02-1-07 có "Thấy: đủ".
- Ô "tự đặt 100 bước" đổi thành **"người dùng đặt: 100 bước"** (5 âm tiết). Chữ "tự" dễ hiểu thành môi trường tự đặt.
- Nit: `step` của Gymnasium còn trả `info`. Không cần vẽ, vì câu dẫn không nói "bốn đầu ra".

**5. L02-1-07: văn phong**

Dòng cuối mở bằng "Thấy:". Chữ này dùng như một nhãn nhưng không có trong danh sách nhãn được phép. Thẻ "Thấy: đủ" trong hình đã mang ý này. Đổi thành **"Hàng tồn đủ dự báo, vì nhu cầu mỗi ngày độc lập."** (bớt 1 âm tiết).

**6. L02-1-02: nit**

"dùng khi lấy trung bình, khi cộng mãi" đổi thành **"dùng khi lấy trung bình lợi tức, khi cộng thưởng mãi"** (thêm 2 âm tiết, trang còn xa trần 40). Hai công thức khi đó nối thẳng với $G_t$ ở dòng trên.

**7. Nit khác**
- L02-1-10: tên (C) "chỉ chậm ở Nóng" lệch với "nhanh ở Mát, chậm ở Nóng" ở L02-4-01 và L02-5-01. Trang đã sát trần, nên thống nhất ở phía hai trang kia hoặc để nguyên.
- L02-1-04: viên "đủ để dự báo" và ô "đủ dự báo bước sau" ở L02-1-05 khác nhau hai chữ. Thống nhất một cách ghi để sinh viên nhận ra đây là cùng một điều.
- L02-1-06: câu dẫn "Lái nhanh được 2 thay vì 1" chỉ đúng ở Mát. Dòng cuối đã nói rõ, nên chỉ cần sửa nếu còn chỗ.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch (L02-1-05, L02-1-10):** phải tự suy ra "tổng vô hạn → không so được". Lý do "ghi từng bước" không có trên trang. Sửa theo góp ý 1 và 2.
- **Hiểu trực quan, chấm theo cách đặc tả bài toán (L02-1-08):** chỉ còn tinh chỉnh: thẻ Thấy không có kết luận, chữ "tự đặt" mơ hồ. Sửa theo góp ý 4.
- **Mạch dẫn dắt (L02-1-10):** trình tự NT-RL-14 đạt. Còn một chỗ chuyển thiếu lý do, được bù ngay ở trang kế (L02-2-01). Sửa theo góp ý 1.
- **Trực quan hóa (L02-1-05, L02-1-06):** hậu quả ở hàng Dừng vẫn là chữ trong bảng. Nhãn "+1 mỗi bước" đứng lẻ, không nối với thẻ Dừng. Sửa theo góp ý 2 và 3.
- **Liên kết ví dụ–toán (L02-1-10):** $1+1+\cdots$ chưa được gọi là $G_0$, nên dòng thay số chưa nối với $G_t$ ở L02-1-02. Sửa theo góp ý 1.
- **Cân bằng trực giác–chứng minh (L02-1-05):** điều kiện Thấy có trực giác bằng số (+2 so với −10). Điều kiện Dừng có ví dụ ($1+1+\cdots$) nhưng thiếu câu lý do "không so được". Sửa theo góp ý 2.
- **Từ lý thuyết đến thuật toán, tức lộ trình bài (L02-1-04):** chỉ còn nit ghi chữ lệch với L02-1-05 (góp ý 7).

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định.

Một câu hỏi làm rõ, không tính vào điểm: bìa L02-1-01 nói "mỗi **chính sách** một giá trị", còn L02-1-05 và L02-1-09 nói "mỗi **cách hành động**", và L02-1-10 nói "cách lái". Nếu "cách hành động" được chọn có chủ ý để bao cả $v_\pi$ (chính sách) và $q_\pi$ (hành động đầu), thì giữ nguyên. Nếu không, nên thống nhất với thuật ngữ "chính sách" của Bài 01.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và hai điều kiện kể lại được từ L02-1-05 và L02-1-06, còn phải đoán "tổng vô hạn → không so được" và lý do "ghi từng bước" ở L02-1-10. |
| Hiểu trực quan thuật toán | 9 | Mốc 9: cách đặc tả (đồ thị, hai thẻ Thấy và Dừng) kể lại được trên xe đua, tồn kho và Gymnasium, kể cả lý do của Lưu ý; chỉ còn tinh chỉnh thẻ Thấy và chữ "tự đặt" ở L02-1-08. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: trình tự bài toán → ví dụ → ứng dụng → câu hỏi đã đúng, còn một chỗ chuyển cuối L02-1-10 thiếu lý do, được bù ở trang kế. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: L02-1-04, L02-1-06, L02-1-07, L02-1-08, L02-1-10 có hình tự đọc được, còn hậu quả ở hàng Dừng của L02-1-05 là chữ và nhãn "+1 mỗi bước" đứng lẻ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi số hạng của $G_t$ đã có nghĩa (kể cả $T$), nhưng dòng thay số $1+1+\cdots$ chưa được gọi là $G_0$. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: điều kiện Thấy có trực giác bằng số (+2 so với −10), còn điều kiện Dừng thiếu câu lý do "không so được". |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: L02-1-04 nối mỗi giới hạn với cách khắc phục và mạch kế, nhãn khối giải thích việc gom ô, chỉ còn nit ghi chữ lệch với L02-1-05. |
