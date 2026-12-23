# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường · Bài 02", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `7b542db` cộng thay đổi chưa commit; 10 trang (L02-1-01, L02-1-02, L02-1-03, L02-1-04, L02-1-05, L02-1-06, L02-1-07, L02-1-08, L02-1-09, L02-1-10).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường · Bài 02" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/1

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
Đã đọc xong 10 trang chiếu, `mach.md` và các mạch khác. Báo cáo ở dưới.

# Mạch 1 (Mở đầu), Bài 02: báo cáo góp ý

## Kể lại như sinh viên

**1. Ý đồ của phần này**

Ở Bài 01, mỗi thế cờ Tic-tac-toe có một giá trị, tức lợi tức trung bình. Có giá trị là vì người chơi thấy cả bàn và ván dừng sau vài nước. Xe đua thì khác ở hai chỗ: người lái chỉ thấy đèn báo, và xe không chắc dừng. Vì vậy cần biết phải mô tả một tương tác thế nào để mỗi cách lái vẫn có một giá trị. Phần này đi từ bảng so sánh Tic-tac-toe với xe đua (L02-1-05), qua đồ thị xe đua (L02-1-06) và hai ứng dụng dùng cùng khuôn (L02-1-07, L02-1-08), tới câu hỏi trung tâm (L02-1-09). Cuối cùng là câu hỏi kiểm tra "cách lái nào chạy mãi" (L02-1-10).

- Vì sao cần một giá trị cho mỗi cách lái (để so các cách lái rồi chọn): **không rút ra được từ trang chiếu** (L02-1-05). Trang chỉ ghi "Giá trị ở Bài 01 cần hai điều kiện".
- Vì sao giá trị cần "đủ để dự báo", và dự báo cái gì (thưởng hay trạng thái bước sau): **không rút ra được từ trang chiếu** (L02-1-05). Muốn hiểu thì phải tự suy ra từ L02-1-06: Mát và Nóng cùng đèn tắt nhưng lái nhanh thì hậu quả khác. Không có chữ nào nối ý này với cột "Cần".
- L02-1-05 nói "hai điều kiện", nhưng sơ đồ L02-1-04 có năm nhãn giới hạn ("lợi tức ngẫu nhiên", "thưởng có thể lệch"…). Sinh viên không biết bài phải giải bao nhiêu điều kiện.

**2. Phương pháp: cách đặc tả một tương tác (bài không có thuật toán)**

- *Ý tưởng trong một câu:* vẽ tương tác thành đồ thị gồm trạng thái, hành động, xác suất và thưởng, rồi kiểm hai câu: cái tác tử thấy có đủ không, và lượt có dừng không.
- *Kể bằng lời:* đánh dấu trạng thái đầu (Mát). Mỗi cạnh ghi "hành động · xác suất · thưởng". Đánh dấu trạng thái kết thúc (Quá nhiệt, viền đôi). Ghi cái tác tử thấy (đèn tắt ở Mát và Nóng, sáng ở Quá nhiệt). Đặt hai thẻ "Thấy" và "Dừng" để kiểm. Tồn kho (L02-1-07) và Gymnasium (L02-1-08) được nói là "cùng khuôn".
- *Vì sao giải được vấn đề:* hai thẻ Thấy và Dừng ứng với hai cột "Cần" ở L02-1-05. Nếu cả hai đạt thì giá trị có nghĩa.
- *Khác Bài 01 ở đâu:* Tic-tac-toe thấy cả bàn và luôn dừng, nên không cần kiểm. Xe đua phải kiểm cả hai.
- Những chỗ không kể được:
  - "Khuôn" gồm những ô nào (chọn gì, môi trường trả gì, thấy gì, khi nào dừng): **không rút ra được từ trang chiếu** (L02-1-07, L02-1-08). Mỗi trang dùng một bộ nhãn khác nhau.
  - Ô tô xanh và ô trắng ở L02-1-07 nghĩa là gì: **không rút ra được từ trang chiếu**.
  - Thẻ "Dừng" ở L02-1-07 nằm ngay dưới mũi tên đi tiếp, nên dễ đọc thành "dừng ở đây".
  - CartPole ở L02-1-08 là gì, vì sao "cắt sau 500 bước": **không rút ra được từ trang chiếu**.
  - Vì sao truncated "chỉ dừng chương trình" mà không phải kết thúc: **không rút ra được từ trang chiếu** (L02-1-08).
  - Vì sao "lượt có thể không dừng" dẫn tới "ghi từng bước": **không rút ra được từ trang chiếu** (L02-1-10).
  - Câu trả lời (B), (C) ở L02-1-10 tự kiểm được trên đồ thị: chỉ cạnh nhanh từ Nóng dẫn vào Q. Nhưng hình không tô cạnh này, và "chạy mãi" có thể hiểu là "có thể chạy mãi". Với cách hiểu đó, (A) cũng đúng với xác suất 0.

**3. Công thức xuất hiện (L02-1-02)**

- $G_t=R_{t+1}+\dots+R_T$: lợi tức là tổng phần thưởng từ bước sau $t$ tới bước cuối. Giá trị là kỳ vọng của tổng này. $T$ là gì (bước dừng) và vì sao thưởng mang chỉ số $t+1$: **không rút ra được từ trang chiếu** (L02-1-02). Công thức cũng chỉ đúng khi lượt dừng, trong khi L02-1-05 nói xe đua không chắc dừng. Trang không ghi giới hạn này.
- $\mathbb E[X+Y]=\mathbb E[X]+\mathbb E[Y]$: kỳ vọng của tổng bằng tổng các kỳ vọng. Dòng "cho giá trị" không nói nó được dùng thế nào. Việc dùng nó để tính lợi tức trung bình theo từng bước: **không rút ra được từ trang chiếu** (L02-1-02).
- $\sum_k\gamma^k=1/(1-\gamma)$: tổng vô hạn hữu hạn khi $\gamma<1$. Dòng "cho tổng vô hạn" không nói tổng của cái gì, và $\gamma$ đóng vai gì: **không rút ra được từ trang chiếu** (L02-1-02). Thiếu ý này thì chấp nhận được, vì $\gamma$ được định nghĩa ở mạch 4. Nhưng một nửa dòng nhắc lại giải thích dùng công thức vào đâu sẽ giúp sinh viên.
- Các mạch sau dùng ký hiệu $\Pr(\cdot\mid\cdot)$ và chữ thường $s,a,r$ ($p(s',r\mid s,a)$). Trang tiên quyết không nhắc chúng: chỉ có "chữ hoa là biến ngẫu nhiên".

---

## Kiểm trình tự (NT-RL-14) cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt. Mạch 1 không nêu thuật toán. |
| Mở đầu: bài toán, ví dụ chung (xe đua), ứng dụng có nguồn | Đủ thành phần. **Lệch thứ tự:** L02-1-05 dùng xe đua ("đèn báo", "không chắc dừng") trước khi L02-1-06 giới thiệu xe đua. |
| Mạch khái niệm đi vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Không áp cho mạch mở đầu. Phần "vấn đề" (L02-1-05) thiếu lý do của từng điều kiện (xem Mạch dẫn dắt). |
| Mỗi mạch nội dung có một "Câu hỏi:" | Đạt: L02-1-10. L02-1-09 là trang vấn đề trung tâm, được miễn theo NT11. |
| Bài tập tổng hợp có "Lời giải:" cuối mạch nội dung cuối | Đạt: L02-6-13. Không thuộc phần này. |
| $v_\pi$, $q_\pi$ không qua phương trình Bellman | Mạch 1 không tính $v_\pi$ hay $q_\pi$, nên không vi phạm. |
| Trần trang | Deck có 71/72 trang (mạch 1–7: 10+8+11+9+12+14+7). Mọi đề xuất dưới đây sửa tại chỗ, không thêm trang. |

---

## Góp ý theo trang

**L02-1-02 (Tiên quyết và quy ước)**
- Thay dòng "Nhắc lại: cho giá trị và cho tổng vô hạn:" bằng hai mệnh đề có mục đích, ví dụ "Nhắc lại: kỳ vọng của tổng bằng tổng kỳ vọng; tổng $\gamma^k$ hữu hạn khi $\gamma<1$". Giữ nguyên hai công thức hiển thị.
- Dòng $G_t$ thêm "(lượt dừng ở bước $T$)". Ghi như vậy để khi mạch 4 định nghĩa lại $G_t$ có chiết khấu, sinh viên không thấy hai định nghĩa mâu thuẫn.
- Dòng Ký hiệu nên là: "chữ hoa là biến ngẫu nhiên, chữ thường là giá trị của nó; $\Pr(A\mid B)$: xác suất của $A$ khi biết $B$". Dòng này vẫn trong trần 4 ký hiệu nội dòng.

**L02-1-03 (Mục tiêu)**
- Mục tiêu 5 chỉ có "phát hiện", trong khi mạch 6 có hai mệnh đề về sửa thưởng mà vẫn giữ thứ tự chính sách. Nên đổi thành "Phát hiện thưởng lệch mục tiêu, sửa thưởng giữ thứ tự chính sách."

**L02-1-04 (Nội dung)**
- Số trong vòng tròn 1–4 (khối) lệch với số 1–7 (mạch) ở danh sách ngay dưới. Ví dụ, "Tính Markov" nằm trong khối 2 nhưng là mạch 3. Có hai cách sửa: đánh số từng ô theo mạch (2, 3, 4, 5, 6), hoặc bỏ số trong vòng tròn.
- Thêm một dòng chú giải dưới sơ đồ: "Nhãn mũi tên: chỗ ô trước còn thiếu." Câu tương đương ("Mỗi ô lấp giới hạn của ô trước") hiện chỉ có ở L02-7-01. Trang Nội dung có trần 60 âm tiết nên còn chỗ.
- Ô cuối ghi "Phần thưởng đúng ý / thưởng đúng ý" là lặp tên ô trong nhãn. Nên đổi nhãn thành "đặc tả mục tiêu", khớp với L02-7-01.

**L02-1-05 (Bài toán)**: cần sửa trước hết
- *Thứ tự:* bảng dùng xe đua trước khi xe đua được giới thiệu. Đề xuất đổi cột "Xe đua" thành cột **"Thiếu thì"**: một số bị gán cho hai tình huống có tương lai khác nhau; tổng có thể vô hạn. Phần xe đua cụ thể chuyển sang các thẻ ở L02-1-06. Như vậy giữ đúng thứ tự bài toán → ví dụ, và mỗi điều kiện có lý do ngay trên trang.
- Cột "Cần" ghi rõ "đủ để dự báo bước sau".
- Dòng dẫn nêu mục đích của giá trị, ví dụ: "Giá trị: lợi tức trung bình của một cách lái, dùng để so các cách lái."
- *Khớp với L02-1-04 và L02-7-02:* thêm hàng **Thưởng** (Tic-tac-toe: thắng/thua; Cần: đo đúng ý). Bỏ chữ "hai" trong "hai điều kiện", hoặc ghi "hai điều kiện cho giá trị, một cho giá trị đúng ý".
- Tổng âm tiết phải giữ ≤ 40: bỏ cột Xe đua bù cho phần thêm.
- "≤ 5 nước" có thể hiểu là cả ván. Nên ghi "≤ 9 nước" hoặc "≤ 5 nước mỗi bên".

**L02-1-06 (Ví dụ xe đua)**
- Bỏ dòng "Ký hiệu: ch chậm, nh nhanh." vì chú giải trong hình đã có. Bỏ dòng này được khoảng 6 âm tiết cho hai thẻ dưới đây.
- Thẻ "Thấy: giống nhau" chưa nói vì sao giống nhau là có hại. Nên đổi thành "Thấy: Mát, Nóng cùng đèn tắt; nhanh thì −10 hay không". Thẻ này là cột "Thiếu thì" của L02-1-05 áp lên xe đua.
- Thẻ "Dừng" phía trên Q nên ghi "Dừng: chỉ khi vào Q".
- Nhãn "+1 mỗi bước" lơ lửng cạnh vòng Mát và gần như lộ đáp án của L02-1-10. Nên bỏ ở trang này, hoặc thay bằng nhãn trung tính "thưởng mỗi bước".
- Nếu ví dụ phỏng theo ví dụ xe đua Cool/Warm/Overheated quen thuộc (bài giảng CS188, UC Berkeley), nên ghi nguồn một dòng nhỏ dưới hình. Xem mục Câu hỏi cho tác giả.

**L02-1-07 (Tồn kho)**
- Nói rõ "khuôn" là gì: hai thẻ cần ghi cả kết luận, "Thấy: đủ" và "Dừng: không". Hiện thẻ "Dừng" nằm dưới mũi tên đi tiếp và đọc ra nghĩa ngược.
- Chú giải màu ô: ô xanh là cái tác tử thấy hoặc chọn; ô trắng là cái môi trường quyết. Ô "đặt hàng" thêm nhãn nhỏ "chọn".
- Sửa câu dẫn để khỏi hiểu là "kho hàng của ông Szepesvári": "Bài toán tồn kho theo Szepesvári (2010), cùng khuôn với xe đua."
- "vì nhu cầu độc lập" nên thành "vì nhu cầu mỗi ngày không phụ thuộc quá khứ".
- Trang đang sát trần 30 âm tiết. Phần thêm nằm trong nhãn hình ≤ 5 âm tiết, nên không tính vào trần.

**L02-1-08 (Gymnasium)**
- CartPole chỉ là hình minh họa. Có hai cách: thay bằng một dòng kết quả "CartPole: cột đổ → terminated; 500 bước → truncated" (vẫn đúng TB25), hoặc bỏ hẳn.
- Lưu ý chỉ khẳng định mà không có lý do. Nên đổi thành "Lưu ý: sau truncated, thưởng vẫn còn; chỉ terminated là hết thưởng." Đây đúng là lý do mà L02-2-05 sẽ vẽ.
- Nhỏ: `step` của Gymnasium 1.x trả thêm `info`. Nên vẽ một ô mờ "info (bỏ qua)" để sinh viên đối chiếu tài liệu không thấy thiếu.

**L02-1-10 (Câu hỏi)**
- Hỏi chặt hơn: "Cách lái nào **chắc chắn** không vào Quá nhiệt?" Lý do: với "luôn nhanh", dãy ở mãi Mát có xác suất 0, nên "chạy mãi" mơ hồ.
- Đổi (C) thành "nhanh ở Mát, chậm ở Nóng", trùng tên ở L02-4-01, L02-5-01.
- Lý do của đáp án nên nằm trong hình, không thêm chữ, vì trang có hình đang sát trần 30. Ở ⟨bấm 1⟩, tô đỏ cạnh "nh · 1 · −10" từ Nóng và ghi "lối duy nhất vào Q". Cũng ở lượt bấm đó, tô đường M –nh→ N –nh→ Q cho (A).
- Câu chuyển "Lượt có thể không dừng: ghi từng bước" nhảy một bước. Đề xuất "Không có cuối lượt để chấm: thưởng ghi từng bước", tức lấy ý của L02-2-01 về sớm. Câu này dài hơn câu cũ khoảng 3 âm tiết. Bù bằng cách rút gọn các lựa chọn (A)/(B)/(C) hoặc gọn nhãn chú giải hình.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch.** Ở L02-1-05, mục đích của giá trị và lý do của từng điều kiện không có trên trang, nên sinh viên phải dựa vào kiến thức Bài 01. Sửa: dòng dẫn nêu mục đích và cột "Thiếu thì" như trên.
- **Hiểu trực quan (cách đặc tả bài toán).** "Khuôn" ở L02-1-07 và L02-1-08 không được liệt kê. Ở L02-1-05, "dự báo" cái gì chưa rõ. Màu ô ở L02-1-07 không có chú giải. Sửa: thống nhất thẻ "Thấy: …/Dừng: …" có kết luận trên L02-1-06, 07, 08.
- **Mạch dẫn dắt.**
  1. L02-1-05 dùng ví dụ trước trang ví dụ, lệch NT-RL-14.
  2. "Hai điều kiện" (L02-1-05) không khớp năm nhãn giới hạn (L02-1-04) và câu trả lời 3+1 điều kiện (L02-7-02).
  3. Số khối ở L02-1-04 lệch số mạch.
  4. Hai chỗ chuyển thiếu lý do: Lưu ý ở L02-1-08 và câu chuyển "ghi từng bước" ở L02-1-10.
- **Trực quan hóa.** L02-1-05 là một phép so sánh nhưng chỉ có bảng chữ, không có hình. Hình ở L02-1-10 lặp nguyên L02-1-06, không mang đáp án. CartPole ở L02-1-08 chỉ minh họa.
- **Liên kết ví dụ–toán.** $G_t$ ở L02-1-02 không được nối với số nào của ví dụ. Ví dụ: chưa có dòng "luôn chậm: $1+1+1+\cdots$" ở thẻ Dừng. Hai công thức "nhắc lại" không nói dùng vào đâu.
- **Cân bằng trực giác–chứng minh.** Kết quả chính của mạch là "giá trị cần hai điều kiện" (L02-1-05), nhưng không có lý do. Các kết quả khác cũng chỉ có khẳng định: "chỉ terminated là kết thúc" (L02-1-08) và đáp án (B), (C) (L02-1-10).
- **Từ lý thuyết đến thuật toán (lộ trình bài).** Sơ đồ L02-1-04 cho thấy mỗi khối sinh ra từ giới hạn của khối trước. Nhưng thiếu chú giải ý nghĩa nhãn mũi tên, và chuỗi đó không bắt đầu từ chính các điều kiện ở L02-1-05.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Các đề xuất trên đều sửa tại chỗ, không thêm trang, và giữ trần âm tiết bằng cách bỏ chữ trùng. Có một câu hỏi làm rõ, không tính vào điểm: ví dụ xe đua có lấy từ một nguồn có sẵn (ví dụ CS188, UC Berkeley) không? Nếu có, nên ghi nguồn ở L02-1-06 và ở Tài liệu tham khảo.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy được vì sao cần đặc tả lại (xe đua khác Tic-tac-toe), nhưng mục đích của giá trị và lý do từng điều kiện ở L02-1-05 phải dựa vào kiến thức Bài 01. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: đọc được cách đặc tả trên đồ thị L02-1-06, nhưng "khuôn" ở L02-1-07/08 không được liệt kê và "đủ để dự báo" chưa nói dự báo gì. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: L02-1-05 dùng xe đua trước trang ví dụ, "hai điều kiện" lệch năm nhãn ở L02-1-04, còn hai chỗ chuyển thiếu lý do (L02-1-08, L02-1-10). |
| Trực quan hóa | 8 | Mốc 8: đồ thị xe đua, sơ đồ tồn kho và Gymnasium mang ý chính, nhưng phép so sánh ở L02-1-05 chỉ là bảng chữ và hình L02-1-10 không mang đáp án. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: ví dụ có số đúng, nhưng $G_t$ và hai công thức nhắc lại ở L02-1-02 không nối với số hạng nào của xe đua. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: kết quả chính "giá trị cần hai điều kiện" (L02-1-05) và Lưu ý ở L02-1-08 chỉ là khẳng định, chưa có lý do. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: sơ đồ L02-1-04 cho thấy mỗi khối lấp giới hạn của khối trước, nhưng thiếu chú giải nhãn mũi tên và không nối với điều kiện ở L02-1-05. |
