# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường · Bài 02", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `2b3f2ef` cộng thay đổi chưa commit; 10 trang (L02-1-01, L02-1-02, L02-1-03, L02-1-04, L02-1-05, L02-1-06, L02-1-07, L02-1-08, L02-1-09, L02-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-24-vong3.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 9,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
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
# Mạch 1 (Mở đầu), Bài 02: nhận xét bản sau chỉnh sửa (vòng 4)

Tôi đọc theo ảnh, chỉ dùng `mach.md` để đọc chính xác công thức. Có một chỗ `mach.md` ghi khác ảnh: viên "cách khắc phục" của ô 6 ở L02-1-04 trong ảnh là "sửa, giữ thứ tự", còn `mach.md` ghi "thưởng đúng ý". Tôi theo ảnh.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Bài 01 đã cho lợi tức là tổng thưởng tới bước dừng $T$, và giá trị là kỳ vọng của lợi tức (L02-1-02). Giá trị dùng để so các cách hành động. Muốn so được thì tương tác phải có hai điều (L02-1-05):
- **Thấy:** cái tác tử thấy phải đủ để dự báo.
- **Dừng:** lượt phải dừng, để tổng thưởng hữu hạn.

Thiếu một trong hai thì có thể không so được. Tic-tac-toe có cả hai. Xe đua thiếu cả hai (L02-1-06):
- Cùng đèn tắt mà lái nhanh thì được +2 ở Mát nhưng −10 ở Nóng.
- Lượt chỉ dừng khi vào Q.

Hai ứng dụng kiểm lại hai điều này:
- Tồn kho thấy đủ nhưng không có ngày cuối (L02-1-07).
- Gymnasium thể hiện Thấy bằng quan sát, "chưa chắc đủ", và thể hiện Dừng bằng hai cờ (L02-1-08).

Mạch chốt bằng câu hỏi trung tâm (L02-1-09). Câu hỏi cuối mạch (L02-1-10) cho thấy "luôn chậm" có $G_0=1+1+\cdots$, không có $T$. Vì vậy phải ghi tương tác theo từng bước, và đây là lối sang mạch 2.

**Chỗ còn phải đoán khi đọc theo thứ tự trang:** ở L02-1-05, ô "một cái thấy: +2 hay −10" dùng số của xe đua trước khi xe đua xuất hiện. Đọc tới đây, sinh viên chưa biết +2 và −10 từ đâu ra; tại L02-1-05 điều này không rút ra được từ trang chiếu. Sang L02-1-06 thì có lời đáp, nên toàn mạch vẫn kể lại được. Chỗ đứt chỉ nằm ở thứ tự đọc.

### 2. Phương pháp: cách đặc tả một tương tác (bài không có thuật toán)

**Ý tưởng trong một câu:** vẽ tương tác thành đồ thị trạng thái, rồi gắn hai thẻ: Thấy (cái tác tử thấy có đủ để dự báo không) và Dừng (lượt có chắc dừng không).

**Các bước, kể bằng lời (L02-1-06):**
1. Mũi tên "bắt đầu" chỉ trạng thái đầu.
2. Mỗi cạnh ghi hành động · xác suất · thưởng. Nét liền là chậm, nét đứt là nhanh.
3. Trạng thái kết thúc có viền đôi (Quá nhiệt).
4. Ghi cái tác tử thấy: đèn tắt ở Mát và Nóng, đèn sáng ở Q.
5. Thẻ Thấy nối hai đèn tắt. Dòng cuối trang nêu hậu quả: cùng đèn tắt mà +2 hay −10.
6. Thẻ Dừng ghi "chỉ khi vào Q". Nhãn "chậm mãi: +1 mỗi bước" cho thấy có cách lái không bao giờ dừng.

**Áp dụng lại cho hai ứng dụng:**
- **Tồn kho (L02-1-07):** ô tô màu là thứ tác tử thấy và chọn, ô trắng là thứ môi trường quyết. Kết quả: "Thấy: đủ" (vì nhu cầu mỗi ngày độc lập) và "Dừng: không có ngày cuối".
- **Gymnasium (L02-1-08):** `step(a)` trả bốn thứ, mỗi thứ ứng với một phần của xe đua:
  - quan sát ứng với đèn báo, nên "Thấy: chưa chắc đủ";
  - thưởng ứng với 1, 2, −10;
  - terminated ứng với vào Q;
  - truncated là "người dùng đặt: 100 bước", sau đó xe vẫn chạy tiếp.

  Vì vậy sau truncated thưởng vẫn còn, còn sau terminated thì hết. CartPole là một dòng kết quả: cột đổ là terminated, 500 bước là truncated.

**Vì sao cách này giải được vấn đề:** hai thẻ ứng đúng hai hàng "Cần" của L02-1-05. Sơ đồ L02-1-04 nối mỗi giới hạn với cách khắc phục và với mạch xử lý nó.

**Khác Bài 01 ở đâu:** Tic-tac-toe có sẵn cả hai điều, nên cộng thưởng tới cuối ván là xong. Ở đây phải kiểm hai điều trước khi cộng.

Ba thẻ Thấy nay có kết luận ở L02-1-07 ("đủ") và L02-1-08 ("chưa chắc đủ"). Riêng L02-1-06 vẫn ghi mô tả "cùng đèn tắt" chứ không ghi kết luận. Đây chỉ là tinh chỉnh.

### 3. Công thức xuất hiện

- **$G_t=R_{t+1}+\dots+R_T$ (L02-1-02):** cộng thưởng từ bước sau $t$ tới bước dừng $T$. Trang có ghi "lượt dừng ở bước $T$". Giá trị là kỳ vọng của tổng này. Công thức chỉ có nghĩa khi có $T$, tức điều kiện Dừng của L02-1-05.
- **$\mathbb E[X+Y]=\mathbb E[X]+\mathbb E[Y]$:** trung bình của tổng bằng tổng các trung bình. Trang ghi rõ công thức này "dùng khi lấy trung bình lợi tức".
- **$\sum_k\gamma^k=1/(1-\gamma)$, $0\le\gamma<1$:** cộng vô hạn số hạng vẫn ra số hữu hạn, "khi cộng thưởng mãi". Trang chưa nói $\gamma^k$ đứng cạnh phần thưởng nào. Đây là công thức nhắc lại, không phải công thức chính của mạch, nên chấp nhận được.
- **Dòng thay số (L02-1-10):** $G_0=1+1+\cdots$, "không có $T$". Đây là $G_t$ của L02-1-02 thay bằng số của xe đua, và nó cho thấy công thức hỏng khi thiếu $T$. Tinh chỉnh: trang không nói dòng này thuộc phương án (B). Với (C), lợi tức xen 2 và 1 chứ không phải $1+1+\cdots$.

---

## Đối chiếu với nhận xét lần trước

| Trang | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| L02-1-10 | Câu chuyển "$G_0=1+1+\cdots$: không có $T$, ghi từng bước" | Đã làm đúng nguyên văn | Tốt. Dòng thay số nay nối thẳng với $G_t$ và có lý do "không có $T$". Chỉ còn thiếu nhãn "(B)". |
| L02-1-10 | Rút câu hỏi thành "Cách lái nào chắc chạy mãi?" | Đã làm | Tốt. |
| L02-1-05 | Hậu quả "không so được" cho hàng Dừng | Đã làm, khác cách đề xuất | Ý đã có nhờ dòng "Kết luận: thiếu một dòng, có thể không so được." Nhưng dòng này thêm khoảng 10 âm tiết, có thể đẩy trang lên khoảng 41–43, quá trần 40 (xem góp ý 1). |
| L02-1-05 | Rút câu dẫn | Đã làm | "Giá trị để so các cách hành động." |
| L02-1-05 | (không đề xuất) Đổi "hai tương lai" thành "+2 hay −10" | Thay đổi mới | **Thụt lùi.** Vòng trước khen bảng này không dùng trước số của xe đua. Nay ô Thấy dùng số của một ví dụ chưa được giới thiệu. |
| L02-1-06 | "chậm mãi: +1 mỗi bước" | Đã làm đúng nguyên văn | Tốt. Nhãn nay là bằng chứng cho thẻ Dừng và chuẩn bị cho L02-1-10. |
| L02-1-08 | "Thấy: chưa chắc đủ" | Đã làm | Tốt. |
| L02-1-08 | "người dùng đặt: 100 bước" | Đã làm | Tốt, không còn mơ hồ. |
| L02-1-07 | Dòng cuối không mở bằng "Thấy:" | Đã làm đúng nguyên văn | Tốt. |
| L02-1-02 | "lấy trung bình lợi tức, cộng thưởng mãi" | Đã làm | Tốt. Hai công thức nay nối với $G_t$. |
| L02-1-04 / L02-1-05 | Thống nhất "đủ để dự báo" | Đã làm | Tốt. Hai trang nay cùng ghi "đủ để dự báo" và "tổng hữu hạn". |
| L02-1-04 | (thay đổi mới) Viên ô 6 thành "sửa, giữ thứ tự" | Thay đổi mới | Khớp mục tiêu 5, nhưng lệch nhãn "đặc tả mục tiêu" của ô 6 ở L02-7-01 (ngoài phạm vi, xem góp ý 6). |
| L02-1-06 | Câu dẫn "được 2 thay vì 1" chỉ đúng ở Mát | Chưa làm | Nit. Dòng cuối đã nói rõ. |
| L02-1-10 | Tên (C) thống nhất với L02-4-01 | Chưa làm | Nit. L02-2-06 cũng dùng "chậm ở Nóng". |
| L02-1-02 | Ký hiệu chữ thường, $\Pr$ | Chưa làm | Ưu tiên thấp. |

**Tóm lại:** mọi đề xuất có tác động của vòng trước đã được làm, phần lớn đúng nguyên văn. Hai chỗ yếu nhất vòng trước nay đã khép:
- L02-1-10 có lý do chuyển mạch và có dòng thay số.
- L02-1-05 có hậu quả "không so được".

Cái giá là L02-1-05 có hai vấn đề mới: số của xe đua xuất hiện trước khi xe đua được giới thiệu, và trang nhiều khả năng vượt trần 40 âm tiết.

---

## Kiểm trình tự (NT-RL-14) cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt. |
| Khung mở đầu (bìa, tiên quyết, mục tiêu, nội dung, vấn đề trung tâm) | Đạt. Bìa khoảng 18 âm tiết (≤ 22). Có 5 mục tiêu, mỗi mục một dòng. |
| Mở đầu nêu bài toán, ví dụ chung, ứng dụng có nguồn | Đạt về thứ tự: L02-1-05 (bài toán) → L02-1-06 (xe đua, CS188) → L02-1-07 (tồn kho, Szepesvári 2010) → L02-1-08 (Gymnasium 1.4.0). **Lệch nhẹ:** L02-1-05 dùng số "+2 hay −10" của ví dụ trước khi ví dụ xuất hiện, tức ví dụ chen vào trang bài toán. Trừ ở Mạch dẫn dắt. |
| Mạch khái niệm đi vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Không áp cho mạch mở đầu. Xem lướt mạch 2–6 không thấy lệch lớn. |
| Mỗi mạch nội dung có một "Câu hỏi:" | Đạt: L02-1-10. L02-1-09 được miễn theo NT11. Các mạch 2–6 đều có (L02-2-07, L02-3-10, L02-4-08, L02-5-11, L02-6-11). |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt: L02-6-12 và L02-6-13 (ngoài phạm vi chấm). |
| $v_\pi$, $q_\pi$ không qua phương trình Bellman | Mạch 1 không tính $v_\pi$ hay $q_\pi$. Các mạch sau tính bằng tổng chiết khấu của thưởng trung bình (L02-5-04, L02-5-06, L02-5-08). Không vi phạm. |
| Trần trang | 72/72 (10+8+12+9+12+14+7), 7 mạch. Mọi góp ý dưới đây sửa tại chỗ, không thêm trang. |

---

## Góp ý theo trang (theo thứ tự ưu tiên)

**1. L02-1-05: bỏ số của xe đua khỏi trang bài toán, đưa hậu quả vào tiêu đề cột (cần sửa trước hết)**

Vấn đề:
- Ô "một cái thấy: +2 hay −10" đứng trước L02-1-06. Sinh viên chưa có đồ thị để biết +2 và −10 là thưởng của lái nhanh ở Mát và ở Nóng.
- Theo cách tôi đếm (câu dẫn 8, tiêu đề bảng 4, hàng Thấy 13, hàng Dừng 8, dòng Kết luận 10), trang có khoảng 41–43 âm tiết, trên trần 40. Cần chạy lại `deck_lint.py`.

Đề xuất:
- Tiêu đề cột "Thiếu thì" đổi thành **"Thiếu thì có thể không so được"**.
- Ô hàng Thấy trở lại dạng định tính: **"một cái thấy, hai tương lai"**. Số cụ thể đã có ở dòng cuối L02-1-06 "Cùng đèn tắt, lái nhanh: +2 ở Mát, −10 ở Nóng".
- Giữ "$1+1+\cdots$ vô hạn" ở hàng Dừng. Biểu thức này tự đọc được, không cần ví dụ.
- Bỏ dòng "Kết luận: thiếu một dòng…", vì tiêu đề cột đã mang ý đó. Chữ "thiếu một dòng" vốn cũng là cách nói về bố cục bảng, không phải về bài toán.

Kết quả: trang còn khoảng 36 âm tiết. Mỗi hàng đọc liền một mạch thành "cần … ; thiếu thì có thể không so được, vì …", và trang bài toán không còn chen số của ví dụ.

**2. L02-1-10: chỉ rõ dòng thay số thuộc (B) và tô đủ các cạnh an toàn**
- Dòng cuối đổi thành **"(B): $G_0=1+1+\cdots$: không có $T$, ghi từng bước."** Câu dài thêm khoảng 1 âm tiết; trang đang sát trần 30. Để bù, có thể bỏ dấu chấm và chữ "Lời giải:" thành "Lời giải: (B), (C)" như hiện tại, giữ nguyên.
- Lớp lời giải hiện chỉ tô xanh các cạnh chậm, với nhãn "chậm: không vào Q". Nhưng (C) đúng là nhờ cả hai cạnh nhanh ở Mát (sang Nóng, ở lại Mát) cũng không vào Q, mà hai cạnh này vẫn để màu xanh dương. Sinh viên phải suy ra điều đó từ nhãn đỏ "lối duy nhất vào Q". Đề xuất:
  - Tô hai cạnh nhanh ở Mát màu xanh lá, giữ nét đứt.
  - Đổi nhãn thành **"cạnh xanh: không vào Q"** (5 âm tiết, không tính vào trần).

  Khi đó (C) đọc ngay trên hình: lái nhanh ở Mát đi trên cạnh xanh, lái chậm ở Nóng cũng đi trên cạnh xanh.

**3. L02-1-06: thẻ Thấy có kết luận như hai ứng dụng**

Đổi thẻ "Thấy: cùng đèn tắt" thành **"Thấy: không đủ"**, giữ đường ngoặc nối hai đèn tắt. Ba trang khi đó cho một dãy thẻ song song: "không đủ" (xe đua), "đủ" (tồn kho), "chưa chắc đủ" (Gymnasium). Lý do "cùng đèn tắt" đã nằm ở dòng cuối trang.

**4. L02-1-06: nit câu dẫn**

"Lái nhanh được 2 thay vì 1" chỉ đúng ở Mát. Nếu còn chỗ, đổi thành "Ở Mát, lái nhanh được 2 thay vì 1, nhưng có thể sang Nóng." Câu dài thêm 2 âm tiết, mà trang đang sát trần 30, nên chỉ sửa nếu rút được chỗ khác, ví dụ rút dòng nguồn thành "Theo CS188 (Klein, Abbeel)."

**5. L02-1-10: nit tên (C)**

"chỉ chậm ở Nóng" khớp L02-2-06 nhưng lệch "Nhanh ở Mát, chậm ở Nóng" ở L02-4-01. Nên thống nhất ở phía L02-4-01, vì trang này sát trần.

**6. L02-1-04 và L02-7-01: thống nhất nhãn ô 6 (ngoài phạm vi chấm, chỉ ghi để tác giả biết)**

Sơ đồ mở đầu ghi "sửa, giữ thứ tự", còn sơ đồ tổng kết L02-7-01 ghi "đặc tả mục tiêu" dưới ô Phần thưởng. Hai sơ đồ là một cặp mở–đóng, nên dùng cùng nhãn để sinh viên nhận ra. `mach.md` còn ghi "thưởng đúng ý", nên cũng cần cập nhật tệp văn bản.

---

## Điểm trừ theo tiêu chí

- **Mạch dẫn dắt (L02-1-05):** trang bài toán dùng số của ví dụ xe đua trước khi ví dụ được giới thiệu, lệch trình tự bài toán → ví dụ của NT-RL-14 và tạo một chỗ phải đoán. Sửa theo góp ý 1.
- **Trực quan hóa (L02-1-05, L02-1-10):**
  - L02-1-05 là bảng chữ có số phải đọc kèm hình ở trang sau.
  - Lớp lời giải L02-1-10 không tô các cạnh nhanh an toàn ở Mát, nên phải đọc nhãn chữ mới thấy vì sao (C) đúng.

  Sửa theo góp ý 1 và 2.
- **Liên kết ví dụ–toán (L02-1-10):** chỉ còn tinh chỉnh. Dòng $G_0=1+1+\cdots$ chưa gắn nhãn (B) (góp ý 2).
- **Hiểu trực quan, chấm theo cách đặc tả bài toán (L02-1-06):** chỉ còn tinh chỉnh. Thẻ Thấy ở đây chưa có kết luận song song với hai ứng dụng (góp ý 3).
- **Mật độ (L02-1-05):** nhiều khả năng vượt trần 40 âm tiết. Không phải một tiêu chí chấm, nhưng cần sửa (góp ý 1).

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định.

Một câu hỏi làm rõ, không tính vào điểm, đã nêu ở vòng trước và vẫn chưa đổi: bìa L02-1-01 nói "mỗi **chính sách** một giá trị", còn L02-1-05 và L02-1-09 nói "mỗi **cách hành động**". Nếu "cách hành động" được chọn có chủ ý để bao cả $v_\pi$ và $q_\pi$ thì giữ nguyên. Nếu không, nên thống nhất một từ.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: vấn đề (so các cách hành động), hai điều kiện, hậu quả "không so được" và lý do "không có $T$, ghi từng bước" đều kể lại được từ mặt trang; chỗ đứt ở L02-1-05 chỉ do thứ tự đọc và được L02-1-06 trả lời. |
| Hiểu trực quan thuật toán | 9 | Mốc 9: cách đặc tả (đồ thị, hai thẻ Thấy và Dừng) kể lại được trên xe đua, tồn kho và Gymnasium, kể cả lý do của Lưu ý; chỉ còn tinh chỉnh thẻ Thấy ở L02-1-06. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: lý do chuyển ở L02-1-10 đã có, nhưng L02-1-05 dùng số của xe đua trước khi ví dụ xuất hiện, lệch trình tự bài toán → ví dụ. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: các hình L02-1-04, 06, 07, 08 tự đọc được, còn L02-1-05 là bảng chữ có số phải đọc kèm hình ở trang sau và lớp lời giải L02-1-10 chưa tô các cạnh nhanh an toàn. |
| Liên kết ví dụ–toán | 9 | Mốc 9: mọi số hạng của $G_t$ có nghĩa trên trang và có dòng thay số $G_0=1+1+\cdots$ cho thấy công thức hỏng khi thiếu $T$; chỉ còn tinh chỉnh nhãn (B). |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: điều kiện Thấy có trực giác bằng số (+2 so với −10), điều kiện Dừng có $1+1+\cdots$, cả hai có câu lý do "có thể không so được". |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: L02-1-04 nối mỗi giới hạn với cách khắc phục và mạch kế, chữ đã thống nhất với L02-1-05; chỉ còn nit nhãn ô 6 lệch sơ đồ tổng kết. |
