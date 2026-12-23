# Nhận xét của Claude CLI (thay Codex): mạch 5 "Chính sách, giá trị trạng thái và giá trị hành động", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `561d03d`; 12 trang (L02-5-00, L02-5-01, L02-5-02, L02-5-03, L02-5-04, L02-5-05, L02-5-06, L02-5-07, L02-5-08, L02-5-09, L02-5-10, L02-5-11).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Chính sách, giá trị trạng thái và giá trị hành động" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/5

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
Ảnh đính kèm là 12 trang của phần này, đúng thứ tự trình chiếu (L02-5-00, L02-5-01, L02-5-02, L02-5-03, L02-5-04, L02-5-05, L02-5-06, L02-5-07, L02-5-08, L02-5-09, L02-5-10, L02-5-11), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sửa vòng 3, mạch 5: Chính sách, giá trị trạng thái và giá trị hành động (L02-5-00 → L02-5-11)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 4 dừng ở ý: xe có thể ở lại Mát, nên lợi tức là ngẫu nhiên và chưa so được. L02-5-01 đặt ba cách lái lên trục $G_0$:
- luôn chậm lần nào cũng được 2;
- "Mát nhanh, Nóng chậm" cho một số trong khoảng từ 3 tới 4;
- luôn nhanh có lần được −3 hay 0,5, tức kém hơn 2, có lần được 2,25 hay 3,125, tức hơn 2.

Như vậy so từng lần chạy không cho kết luận, và muốn so cách lái thì mỗi cách lái cần một con số. Mạch đi theo thứ tự: chính sách chọn theo trạng thái → xác suất của một nhánh là tích "tác tử chọn × môi trường phản hồi" → lợi tức trung bình, tức $v_\pi$ → ấn định hành động đầu để có $q_\pi$ → dùng $v$, $q$ để so (dự đoán và điều khiển).

Chỗ em phải đoán hoặc không kể được:
- Nhãn "lúc hơn, lúc kém" ở L02-5-01 không nói là so với cái gì. Em phải nhìn đường chấm dọc tại 2 để đoán là so với luôn chậm.
- Bảng tổng kết L02-7-02 ghi "chính sách trên trạng thái" là một điều kiện để giá trị xác định. Trong mạch này, L02-5-02 chỉ giải thích chính sách chọn theo trạng thái vì "trạng thái đủ để dự báo". Không trang nào nói vì sao chính sách phải theo trạng thái và không đổi theo $t$ thì $v_\pi(s)$ mới là **một** số, không phụ thuộc $t$. **Không rút ra được từ trang chiếu (L02-5-02, L02-5-03, L02-5-05).** Bản trước có câu dẫn ở L02-5-03 ("π và p cho xác suất mọi nhánh…") mang một phần ý này, nhưng bản này đã bỏ câu đó.

### 2. Các phương pháp xuất hiện

Mạch không có thuật toán. Có hai cách tính tay và một cặp khái niệm.

**(a) Tính lợi tức trung bình theo từng bước (L02-5-03, L02-5-04, L02-5-06)**
- Ý tưởng: không liệt kê vô số quỹ đạo. Ở mỗi bước, tìm xe đang ở đâu với xác suất bao nhiêu, lấy thưởng trung bình của bước đó, nhân trọng số rồi cộng lại.
- Các bước bằng lời:
  - Vẽ cây. Tác tử chọn theo chính sách (cạnh tím), rồi môi trường rẽ nhánh (chấm đen). Xác suất một nhánh là tích các số dọc đường, ví dụ nhánh tô ra ¼.
  - Gom các lá cùng trạng thái để được cột "vị trí sau k bước". Ví dụ, Mát ở bước 2 là ¼ + ¼.
  - Mỗi cột cho một thưởng trung bình: 2 ở bước 0, 1,5 từ bước 1. Hàng trọng số 1, ½, ¼, ⅛ nằm ngay dưới.
  - Nhân từng cột với trọng số rồi cộng: 2 + 1,5·(½ + ¼ + …) = 3,5.
- Vì sao làm được: lợi tức bị chặn (|G₀| ≤ 20) nên đổi được chỗ kỳ vọng và tổng. Mũi tên ½–½ đi ra từ cả cột cho thấy từ bước 1 vị trí đứng yên ở ½–½, nên thưởng trung bình không đổi và chuỗi cộng gọn được. L02-5-06 nhắc lại điều này bằng nhãn "sang: ½ Mát, ½ Nóng" ở cả hai nút.
- Khác mạch 4: mạch 4 tính lợi tức của **một** quỹ đạo và đi ngược từ cuối. Ở đây là trung bình trên **mọi** quỹ đạo và đi xuôi theo bước.
- Chỗ phải đoán: Lưu ý "luôn nhanh: cộng từng bước" ở L02-5-06. Em không chắc "cộng từng bước" khác "cộng gọn" ở chỗ nào. Em đoán là thưởng trung bình của luôn nhanh đổi theo bước vì xe có thể đã vào Quá nhiệt, nhưng trang không nói.

**(b) Ấn định hành động đầu (L02-5-07 → L02-5-09)**
- Ý tưởng: $v$ chỉ cho Mát một số, nên không tách được nhanh với chậm. Muốn so thì cho chậm đúng một lần, rồi quay lại theo $\pi_1$.
- Các bước bằng lời:
  - Bước 0 nhận thưởng của hành động ấn định (1).
  - Xe vẫn ở Mát nên $\pi_1$ chọn nhanh và được 2.
  - Từ bước 2 trở đi giống $\pi_1$, mỗi bước 1,5.
  - Hai hàng của bảng chỉ khác nhau ở cột 0 và 1 (tô vàng), và hiệu đúng bằng 2,75 − 3,5.
- Vì sao giải được vấn đề: chỉ lệch một bước nên phần sau dùng lại được kết quả cũ, và phép so 3,5 > 2,75 trả lời "ở Mát giữ nhanh".
- Khác (a): (a) cho mỗi trạng thái một số, còn (b) cho mỗi cặp trạng thái–hành động một số.
- Chỗ chưa rõ: vì sao không đổi hẳn sang luôn chậm, trong khi phép so 3,5 > 2 ở L02-5-05 đã có. Em đoán được "đổi hẳn là đổi mọi bước", nhưng trang không nói.

**(c) Dự đoán và điều khiển (L02-5-10)**
- Dự đoán: cho một chính sách, tính $v$, $q$.
- Điều khiển: so các chính sách theo giá trị ở mọi trạng thái để tìm chính sách tốt nhất.
- Kể lại được. Riêng thẻ "3,5 > 2; 2,5 > 2; π₁ hơn" không ghi 2 là của ai. Em phải nhớ dòng $v_{\pi_{\mathrm{ch}}}$ ở L02-5-05.

### 3. Các công thức chính

- **$\pi(a\mid s)\ge0,\ \sum_a\pi(a\mid s)=1$ (L02-5-02).** Ở mỗi trạng thái, chính sách là một phân phối trên hành động, không đổi theo $t$. Kể lại được. Hàng "π ngẫu nhiên" chỉ có Mát, nên chưa là một chính sách trọn vẹn.
- **$\Pr_\pi(\dots\mid S_0)=\prod\pi\cdot p$ (L02-5-03).**
  - (1) là xác suất tác tử chọn.
  - (2) là xác suất môi trường trả thưởng và trạng thái kế.
  - Thay số: 1·½·1·½ = ¼. Kể lại được.
  - Trang không còn nói công thức này để làm gì. Em chỉ thấy vai trò khi sang L02-5-04 (¼ + ¼) và L02-5-05 ("trung bình theo π·p").
- **$\mathbb E_{\pi_1}[G_0\mid S_0=\mathrm M]=\sum_k\gamma^k\,\mathbb E[R_{k+1}]$ (L02-5-04).**
  - (1) là trọng số của bước $k$, lấy từ hàng $\gamma^k$.
  - (2) là thưởng trung bình của bước $k$, lấy từ cột vị trí: ½·2 + ½·1.
  - Kể lại được đầy đủ.
- **$v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ (L02-5-05).**
  - (1) là trung bình theo các nhánh có xác suất π·p.
  - (2) là lợi tức.
  - (3) là xuất phát ở $s$.
  - Kể lại được. Ở dòng số, ký hiệu $\pi_{\mathrm{ch}}$ chưa được giới thiệu ở đâu. Em đoán "ch" là chậm vì $A_t=\mathrm{ch}$ đã dùng ở mạch 2. Số $v_{\pi_{\mathrm{ch}}}(\mathrm N)=2$ không có đường tính trên trang nào, vì L02-5-01 chỉ vẽ luôn chậm từ Mát.
- **$v_{\pi_1}(\mathrm N)=1+1{,}5\cdot(\tfrac12+\cdots)=2{,}5$ (L02-5-06).** Chỉ thưởng đầu khác (1 thay vì 2). Kể lại được.
- **$1+\tfrac12\cdot2+1{,}5(\tfrac14+\cdots)=2{,}75$ và Diễn giải (L02-5-08).** Kể lại được, kể cả "tức 2,75 − 3,5".
- **$q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$ (L02-5-09).** (1) là hành động đầu bị ấn định. Hình cho $q(\mathrm M,\mathrm{nh})=3{,}5=v(\mathrm M)$ vì đó là lựa chọn của $\pi_1$, và $q(\mathrm M,\mathrm{ch})=2{,}75$. Kể lại được. Chú thích "(1) hành động đầu ấn định" nằm bên trái, xa ngoặc (1) ở bên phải.

### Những chỗ cần sửa trước hết
1. L02-5-03 (và L02-5-05): thiếu lý do vì sao chính sách theo trạng thái, không đổi theo $t$, thì cho mỗi trạng thái **một** giá trị. Đây là điều kiện thứ ba ở L02-7-02.
2. L02-5-05: ký hiệu $\pi_{\mathrm{ch}}$ chưa được giới thiệu, và số 2 ở Nóng chưa có đường tính.
3. L02-5-01 và L02-5-10: hai nhãn so sánh không ghi đối tượng so ("lúc hơn, lúc kém"; "π₁ hơn").

---

## Đối chiếu với nhận xét lần trước

| Trang | Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|---|
| 5-01 | Bỏ bảng | Đã làm tốt | Trang chỉ còn hình và hai dòng chữ, khoảng 26 âm tiết. |
| 5-01 | Trục −4…4, thêm hàng luôn nhanh | Đã làm tốt | Bốn chấm −3; 0,5; 2,25; 3,125 đều đúng. Cỡ chấm theo xác suất ½, ¼, ⅛, 1/16, nhãn "2, −10" và "2, 2, −10". Đây là thay đổi mạnh nhất của vòng này: D1 cơ bản đã gỡ. |
| 5-01 | Dải "từng lần chạy: lúc hơn, lúc kém" phủ đoạn 2→4 | Một phần | Dải phủ cả hàng (−3 → 4), và nhãn không nói so với gì. |
| 5-01 | Nhãn dãy thưởng ở đầu mút, "sau bước đầu: 1 hoặc 2" | Một phần | Có "Nóng lâu ≈ 3", "Mát lâu ≈ 4", nên vẫn kể được vì sao rơi vào [3, 4]. |
| 5-01 | Câu dẫn, Kết luận "so cách lái cần một số"; tiêu đề | Đã làm | Mục đích "để so" đã lên trang. |
| 5-02 | "không đổi theo $t$" | Đã làm | |
| 5-02 | Thêm dòng "π ngẫu nhiên, Nóng" | Chưa làm | Hàng ngẫu nhiên vẫn lẻ (tinh chỉnh). |
| 5-03 | (Giữ câu dẫn "π và p cho xác suất mọi nhánh…") | **Thoái lui** | Câu dẫn đã bị bỏ. Trang mất vai trò "vì sao cần xác suất nhánh" và mất liên hệ với "giá trị xác định". |
| 5-04 | Hàng trọng số $\gamma^k$ | Đã làm tốt | Hình mang đủ ba thừa số và cùng bố cục với bảng 5-08. |
| 5-04 | Nhãn "từ Mát hay Nóng: ½–½" | Một phần | Mũi tên ½ đi ra từ giữa cột đã cho thấy ý này bằng hình. Đủ dùng. |
| 5-04 | Thêm "vô hạn" vào Lưu ý | Chưa làm | Chấp nhận được, vì trang đã sát trần 30. |
| 5-05 | Chú thích (1), (3) | Đã làm | "(1) trung bình theo π·p · (3) xuất phát ở s". Hết mơ hồ "mọi bước". |
| 5-05 | Dòng "luôn chậm: $v_{\pi_{\mathrm{ch}}}$ = 2" | Một phần | Đã có công thức nhưng mất chữ "luôn chậm", nên $\pi_{\mathrm{ch}}$ thành ký hiệu chưa nhắc. |
| 5-06 | Câu dẫn so với Mát | Đã làm | "Từ Nóng: thưởng đầu 1 thay vì 2." |
| 5-07 | Câu dẫn "$v$ cho Mát một số; so nhanh với chậm…" | Đã làm tốt | D3 đã gỡ. |
| 5-07 | Dòng cuối "Đổi hẳn sang chậm là luôn chậm…" (tùy chọn) | Không làm | Dòng cuối hiện tại lặp nhãn hình (xem góp ý). |
| 5-08 | "tức 2,75 − 3,5" | Đã làm | |
| 5-09 | Nhãn $q(\mathrm M,\mathrm{nh})=3{,}5=v(\mathrm M)$, $q(\mathrm M,\mathrm{ch})=2{,}75$ | Đã làm tốt | "?" ở 5-07 được lấp ở 5-09. |
| 5-09 | Chuyển chú thích (1) xuống dưới ngoặc | Chưa làm | |
| 5-11 | Lời giải giải thích phương án (C) | Chưa làm | |

Tổng thể: trong 21 đề xuất, 12 đã làm, 4 làm một phần, 5 chưa làm, cộng một chỗ thoái lui (5-03). Hai điểm trừ dẫn dắt của vòng trước (D1 ở 5-01, D3 ở 5-07) đã gỡ. Cả hai lỗ hổng "lý do" lớn nhất của vòng trước đã được lấp bằng hình và câu dẫn.

---

## Đối chiếu trình tự NT-RL-14

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt. Mạch chỉ có khái niệm và phép tính tay. |
| Mở đầu: bài toán, ví dụ chung, ứng dụng có nguồn | Đạt ở mạch 1: xe đua theo CS188 (L02-1-06), tồn kho theo Szepesvári 2010 (L02-1-07), Gymnasium 1.4.0 (L02-1-08). Mạch 5 chỉ dùng xe đua, kể cả luôn nhanh ở 5-01 (dùng lại ví dụ chung, đúng TB25). |
| Vấn đề → trực giác → ví dụ số → phát biểu → vận dụng → kiểm tra | Với $v$: 5-01 (vấn đề) → 5-02, 5-03 (công cụ) → 5-04 (ví dụ số) → 5-05 (phát biểu) → 5-06 (vận dụng). Với $q$: 5-07 → 5-08 → 5-09 → 5-10 → 5-11 (kiểm tra). Đủ khuôn. **Lệch nhẹ:** 5-03 mất câu dẫn, nên chỗ chuyển 5-02 → 5-03 không có lý do (điểm trừ D5 bên dưới). |
| Mỗi mạch một "Câu hỏi:" | Đạt (L02-5-11). |
| Bài tập tổng hợp có "Lời giải:" cuối mạch nội dung cuối | Không áp cho mạch 5. Mạch 6 có 02.21 kèm lời giải (L02-6-12, L02-6-13). |
| $v_\pi$, $q_\pi$ không qua Bellman | Đạt. 5-04, 5-06, 5-08 đều cộng chuỗi theo bước. $q(\mathrm M,\mathrm{nh})=v(\mathrm M)$ đọc từ hình ("π₁ chọn"), không qua hệ thức. Lời giải 5-11 là một bước vào trạng thái kết thúc. |

---

## Góp ý theo trang

Tổng số trang của bài đang ở trần 72: mạch 1 có 10 trang, mạch 2 có 8, mạch 3 có 12, mạch 4 có 9, mạch 5 có 12, mạch 6 có 14, mạch 7 có 7. Mọi đề xuất dưới đây sửa trên trang cũ, không thêm trang.

### L02-5-01: Trực quan hóa, Liên kết ví dụ–toán
- Hàng luôn nhanh: chia dải xám tại đường chấm dọc $G_0=2$ thành hai phần tô khác nhau.
  - Bên trái (chấm −3; 0,5) ghi "kém luôn chậm".
  - Bên phải (2,25; 3,125; …) ghi "hơn luôn chậm".
  - Bỏ nhãn "lúc hơn, lúc kém" nằm lơ lửng giữa hai hàng.
  - Mỗi nhãn 4 âm tiết nên không tính vào số đếm. Hình sẽ tự nói "so từng lần chạy không quyết được" mà không cần đoán đối tượng so.
- Gắn tên ký hiệu vào nhãn hàng: "π₁: Mát nhanh, Nóng chậm" và "π_ch: luôn chậm".
  - Cả hai nhãn đều ≤ 5 âm tiết.
  - Nhờ đó $\pi_1$ trong bảng 5-02 và $\pi_{\mathrm{ch}}$ ở 5-05, 5-10 có chỗ neo.
  - Cách gọi cũng khớp cách viết "nhanh ở Mát, chậm ở Nóng" của L02-4-01.

### L02-5-02: Liên kết ví dụ–toán (tinh chỉnh)
Hàng "π ngẫu nhiên, Mát" vẫn lẻ và không được dùng về sau. Chọn một trong hai cách:
- đổi nhãn thành "π ngẫu nhiên, Mát (ví dụ)";
- hoặc thêm dòng Nóng nếu `deck_lint` còn chỗ. Trang hiện ước khoảng 40 âm tiết kể cả chữ trong ô, nên cần kiểm trước.

### L02-5-03: Mạch dẫn dắt (D5), Ý đồ của mạch, Cân bằng trực giác–chứng minh
**Vấn đề:**
- Câu dẫn của vòng trước đã bị bỏ. Trang chỉ còn cách tính xác suất một nhánh, không nói nó dùng để làm gì.
- Không trang nào trong mạch nói vì sao "chính sách trên trạng thái, không đổi theo $t$" làm cho $v_\pi(s)$ là một số. Đây lại là điều kiện thứ ba của câu trả lời trung tâm ở L02-7-02.

**Đề xuất:**
- Thêm câu dẫn: "π và p không đổi theo $t$: nhánh từ $s$ có cùng xác suất ở mọi $t$, nên trung bình là một số."
- Câu này khoảng 20 âm tiết. Trang hiện khoảng 12 âm tiết, nên sau khi thêm vẫn dưới trần 30 của trang có hình.
- Ký hiệu nội dòng tăng lên 2 ($t$, $s$), vẫn dưới trần 4.

### L02-5-04: tinh chỉnh
Hình đã đủ. Có thể in đậm nhẹ hai mũi tên ½ ở giữa cột 1 → 2 để nhấn rằng chúng đi ra từ cả hai ô. Không thêm chữ, vì trang đã ở khoảng 30 âm tiết.

### L02-5-05: Liên kết ví dụ–toán
- Nếu chưa gắn tên ở 5-01, thì đây là chỗ duy nhất $\pi_{\mathrm{ch}}$ xuất hiện mà không được giới thiệu. Ưu tiên sửa ở 5-01 vì trang 5-05 đã sát trần 40 (ước khoảng 38).
- Cần kiểm `deck_lint` về số ký hiệu nội dòng. Đang có $s$, $\gamma<1$, $\pi$, $\pi\cdot p$, $s$, có thể là 5 so với trần 4. Nếu vượt, đổi "(3) xuất phát ở $s$" thành "(3) trạng thái xuất phát".

### L02-5-06: Hiểu trực quan thuật toán (tinh chỉnh)
- Lưu ý: "cộng gọn nhờ thưởng trung bình không đổi; luôn nhanh: thưởng trung bình đổi theo bước, cộng từng cột."
- Bản sửa thêm khoảng 5 âm tiết, trang lên khoảng 28, dưới trần 30.
- Giới hạn này vẫn là giới hạn cụ thể của công cụ vừa học, đúng quyết định đã chốt. Nhờ đó "cộng từng bước" có nghĩa cụ thể: làm lại bảng cột như 5-04.

### L02-5-07: Mạch dẫn dắt (tinh chỉnh)
- Dòng cuối "Nhánh nhanh trùng π₁, nhánh chậm lệch một bước" lặp hai nhãn "π₁ chọn" và "lệch một bước" trên hình.
- Đổi thành "Luôn chậm (2) đổi mọi bước; ở đây chỉ đổi bước đầu."
- Câu mới trả lời câu hỏi sinh viên dễ đặt ra: vì sao không dùng luôn phép so 3,5 > 2 đã có ở 5-05. Số âm tiết tương đương dòng cũ.

### L02-5-09: Trực quan hóa (tinh chỉnh)
Chuyển "(1) hành động đầu ấn định" xuống ngay dưới ngoặc (1) của công thức, ở cột phải.

### L02-5-10: Trực quan hóa, Liên kết ví dụ–toán
Đổi nhãn "π₁ hơn" trong thẻ Mát/Nóng thành "π₁ hơn luôn chậm" (hoặc "hơn π_ch"). Khi đó số 2 trong thẻ đọc được ngay trên hình.

### L02-5-11: tinh chỉnh
- Lời giải: "(B), dự đoán: nhận −10, hết lượt. (A) là $v_{\pi_1}(\mathrm N)$, (C) là giá trị của Quá nhiệt."
- Câu chuyển "Giá trị chỉ đo phần thưởng đã đặt." chưa nối với câu hỏi. Đổi thành "−10 do luật thưởng đặt: giá trị chỉ đo phần thưởng đã đặt." Câu này vẫn khớp mở đầu L02-6-01.

---

## Điểm trừ "Mạch dẫn dắt"
- **D5 (L02-5-03, mới, do thoái lui):** chuyển từ "chính sách" sang "xác suất một đoạn quỹ đạo" mà không có lý do, và mạch mất câu nối với "giá trị xác định".
- Đã gỡ từ vòng trước: D1 (5-01 nay có luôn nhanh, cho thấy so từng lần chạy thất bại; "so cách lái cần một số") và D3 (5-07: "$v$ cho Mát một số").

## Điểm tốt
- 5-01 giờ là trang vấn đề thực sự. Ba hàng trên cùng một trục cho thấy một cách lái cho cả một phân bố lợi tức. Các chấm của luôn nhanh có cỡ theo xác suất và đều đúng số.
- Chuỗi hình 5-03 → 5-04 → 5-06 nối nhau bằng màu và nhãn: "¼ + ¼", ô Mát viền xanh, "sang: ½ Mát, ½ Nóng". Hàng $\gamma^k$ mới ở 5-04 làm hình tự mang đủ phép tính.
- Cặp 5-07 → 5-09 đi từ "?" tới "q(M,ch) = 2,75" và "q(M,nh) = 3,5 = v(M)". Bảng 5-08 tô đúng hai cột khác nhau.
- Mọi phép tính đều cộng theo bước, không dùng Bellman. Giới hạn "luôn nhanh" được nêu đúng luật.

---

## Câu hỏi cho tác giả
1. (Còn từ vòng trước) Đẳng thức $v_\pi(s)=\sum_a\pi(a\mid s)\,q_\pi(s,a)$ không phải phương trình Bellman. Nó giải thích $q(\mathrm M,\mathrm{nh})=v(\mathrm M)$ ở 5-09 và cho hàng chính sách ngẫu nhiên ở 5-02 một chỗ dùng. Tác giả xếp đẳng thức này vào Bài 02 hay Bài 03?
2. Có một cách cho thấy trực tiếp vì sao cần "chính sách trên trạng thái": một phản ví dụ trên xe đua, ví dụ chính sách "nhanh ở bước chẵn, chậm ở bước lẻ" khiến giá trị của Mát phụ thuộc $t$. Cách này cần thêm một trang, mà bài đang ở trần 72. Nếu muốn, tác giả chọn trang nào để gộp? Nếu không, câu dẫn đề xuất ở 5-03 là cách sửa trong trần.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: L02-5-01 nay cho kể lại được vấn đề và lý do cần một số để so, nhưng lý do điều kiện "chính sách trên trạng thái" cho một giá trị xác định không rút ra được từ trang (5-03 mất câu dẫn). |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: cách tính theo bước và cách ấn định hành động đầu kể được bằng lời, kèm lý do, nhưng mục Kể lại còn một chỗ không rút ra được (5-03, 5-05) và Lưu ý "cộng từng bước" ở 5-06 còn phải đoán. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: D1 và D3 đã gỡ, đủ khuôn cho cả $v$ và $q$; chỉ còn một chỗ chuyển thiếu lý do mới phát sinh ở L02-5-03. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: mọi cấu trúc và so sánh đã được vẽ (5-01, 5-04, 5-09 rất tốt), còn hai nhãn so sánh phải đọc kèm chữ ở trang khác ("lúc hơn, lúc kém" ở 5-01, "π₁ hơn" ở 5-10). |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức có dòng thay số và chú thích số hạng có nghĩa, còn ký hiệu $\pi_{\mathrm{ch}}$ chưa được giới thiệu và số $v_{\pi_{\mathrm{ch}}}(\mathrm N)=2$ không có đường tính (L02-5-05). |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: tính hữu hạn và việc đổi chỗ kỳ vọng với tổng có lý do (5-04), $q(\mathrm M,\mathrm{nh})=v(\mathrm M)$ có lý do trên hình, còn điều kiện "chính sách trên trạng thái" thiếu cả trực giác lẫn lý do. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi bước tính tay gắn với một tính chất đã nêu (tích π·p, chặn lợi tức nên đổi chỗ được, vị trí đứng yên ½–½ vẽ ngay ở 5-04, lệch một bước nên dùng lại phần sau); góp ý còn lại chỉ là tinh chỉnh. |
