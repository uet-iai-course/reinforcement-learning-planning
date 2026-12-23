# Nhận xét của Claude CLI (thay Codex): mạch 7 "Tổng kết", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `7b542db` cộng thay đổi chưa commit; 7 trang (L02-7-00, L02-7-01, L02-7-02, L02-7-03, L02-7-04, L02-7-05, L02-7-06).
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 7,5; Mạch dẫn dắt 7,5; Bảng phương pháp và giới hạn 7,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 7) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/7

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
Ảnh đính kèm là 7 trang của phần này, đúng thứ tự trình chiếu (L02-7-00, L02-7-01, L02-7-02, L02-7-03, L02-7-04, L02-7-05, L02-7-06), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-7-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
Phần này là mạch "Tổng kết"; ba tiêu chí riêng của mạch: "Trả lời câu hỏi trung tâm" (kết luận định tính kèm điều kiện cho câu hỏi trung tâm của bài); "Bảng phương pháp và giới hạn" (bảng các phương pháp của bài, có cột "Giới hạn" nêu giới hạn đã mở cải tiến kế tiếp); "Câu hỏi tự kiểm tra" (câu hỏi khái niệm và câu hỏi vận dụng, trả lời được từ những gì đã học).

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
# Nhận xét mạch 7 «Tổng kết», Bài 02 (L02-7-00 … L02-7-06)

## Kể lại như sinh viên

*(Sinh viên lần đầu học, chỉ đọc ảnh và chữ trên bảy trang, có nhớ các mạch 1–6.)*

### 1. Ý đồ của phần này

Bài hỏi: mô tả một tương tác, như xe đua, thế nào để mỗi cách lái có đúng một giá trị. Mạch Tổng kết vẽ lại chuỗi sáu ô: bài toán, mẫu chuyển, tính Markov, lợi tức, giá trị, phần thưởng. Ô sau vá giới hạn của ô trước, theo thứ tự: lượt có thể không dừng, quan sát thiếu, tổng có thể vô hạn, lợi tức ngẫu nhiên, thưởng có thể lệch. Chuỗi này rút ra bốn điều kiện: biểu diễn Markov; γ < 1 hoặc lượt luôn kết thúc; chính sách cố định; thưởng đúng ý. Sau đó mạch gom năm kết quả vào bảng, mỗi kết quả kèm giả thiết không được bỏ, và kết thúc bằng câu hỏi tự kiểm tra.

Lý do cần mỗi ô đọc được từ nhãn trên mũi tên (L02-7-01). Ba chỗ không kể lại được:
- **Không rút ra được từ trang chiếu (L02-7-01, L02-7-02, L02-7-03):** «chính sách cố định» là gì. Cụm này chưa được định nghĩa ở mạch nào. Mạch 5 dùng tên «chính sách trên trạng thái» (L02-5-02).
- **Không rút ra được từ trang chiếu (L02-7-01):** mẫu chuyển vá giới hạn «có thể không dừng» bằng cách nào. Phụ đề dưới ô ghi «kết thúc, cắt lượt», trong khi cách vá là «ghi từng bước», như ở sơ đồ mở đầu L02-1-04.
- **Không rút ra được từ trang chiếu (L02-7-01):** vì sao «quan sát thiếu» lại xuất hiện ngay sau mẫu chuyển. Lý do (quỹ đạo dài dần, chỉ giữ quan sát thì thiếu) chỉ có ở L02-2-07.

### 2. Các «phương pháp» xuất hiện

Bài không có thuật toán. Tôi coi năm hàng của bảng L02-7-03 là năm công cụ.

**(a) Kiểm tính Markov của quan sát**
- **Ý tưởng:** nếu tác tử thấy đúng trạng thái thì quan sát đủ để dự báo.
- **Các bước:** so trạng thái với quan sát; nếu trùng thì quan sát có tính Markov.
- **Vì sao giải được vấn đề:** giá trị chỉ xác định khi biểu diễn đủ để dự báo.
- **Không rút ra được từ trang chiếu (L02-7-03):**
  - phép kiểm tổng quát: hai lịch sử có cùng biểu diễn thì phải cho cùng dự báo;
  - phương án «giữ cả lịch sử» (mệnh đề (a) ở L02-3-03);
  - hệ quả chính của tính Markov: môi trường được mô tả bằng hàm động lực, tức MDP hữu hạn.

  Thẻ «biểu diễn Markov» ở L02-7-01 rộng hơn hàng «quan sát đầy đủ», nên sinh viên không biết ngoài quan sát đầy đủ còn biểu diễn nào đạt.

**(b) Lợi tức truy hồi và chặn**
- **Ý tưởng:** lợi tức bằng thưởng kế cộng γ lần lợi tức từ bước sau.
- **Các bước:** đi lùi từ cuối lượt, mỗi bước nhân lợi tức phía sau với γ rồi cộng thưởng của bước hiện tại.
- **Vì sao giải được vấn đề:** với γ < 1 và thưởng bị chặn, lợi tức bị chặn, nên tổng hữu hạn.
- **Khác (a) ở đâu:** (a) bàn về thông tin để dự báo, (b) bàn về tổng phần thưởng.
- **Không rút ra được từ trang chiếu (L02-7-03):**
  - điểm xuất phát của truy hồi: G_T = 0 ở trạng thái hấp thụ;
  - trường hợp γ = 1 khi lượt luôn kết thúc. Thẻ ở L02-7-01 có trường hợp này, bảng thì không.

**(c) Giá trị trạng thái và giá trị hành động**
- **Ý tưởng:** lấy trung bình lợi tức theo chính sách, xuất phát từ s. Với q_π, hành động đầu được ấn định.
- **Các bước:** cho xe chạy theo chính sách từ s, lấy trung bình lợi tức.
- **Vì sao giải được vấn đề:** lợi tức ngẫu nhiên, trung bình cho một số duy nhất.
- **Khác (b) ở đâu:** (b) là một số ngẫu nhiên của một quỹ đạo, (c) là trung bình trên mọi quỹ đạo.
- **Không rút ra được từ trang chiếu (L02-7-03, L02-7-04):**
  - ý «làm a một lần, rồi theo π» chỉ nằm ngầm trong ký hiệu E_π;
  - cách dùng q_π: so q_π(s,a) với v_π(s) để biết đổi hành động có lợi không. Câu 3 ở L02-7-04 cần đúng ý này.

**(d) Cộng hằng số vào mọi phần thưởng**
- **Ý tưởng:** cộng b mỗi bước thì mọi giá trị dịch cùng một lượng, nên thứ tự các chính sách giữ nguyên.
- **Các bước:** cộng b vào mỗi phần thưởng; mỗi giá trị tăng thêm b/(1−γ).
- **Vì sao giải được vấn đề:** thưởng thưa được bù dày lên mà không đổi lựa chọn.
- **Không rút ra được từ trang chiếu (L02-7-03):** điều gì xảy ra khi lượt có kết thúc. Mạch 6 đã chỉ ra hai điểm: dừng sớm thì được cộng ít lần, và thứ tự có thể đổi (L02-6-04, L02-6-05). Trang chỉ ghi giả thiết «không kết thúc», không nêu hậu quả khi bỏ giả thiết đó.

**(e) Định hình theo Φ**
- **Ý tưởng:** thưởng thêm bằng hiệu điểm của trạng thái sau (đã chiết khấu) và trạng thái trước.
- **Các bước:** gán cho mỗi trạng thái một điểm Φ, bằng 0 ở trạng thái kết thúc; mỗi bước chuyển cộng γΦ(s′) − Φ(s).
- **Khác (d) ở đâu:** lượng cộng phụ thuộc trạng thái, và vẫn đúng khi có kết thúc nhờ Φ = 0 ở cuối lượt. Phần này đọc được từ cột giả thiết.
- **Không rút ra được từ trang chiếu (L02-7-03):**
  - Φ là gì: chữ «thế năng» không có trên trang nào của mạch;
  - vì sao thứ tự giữ: tổng chiết khấu của F co lại còn −Φ(s đầu), chung cho mọi chính sách.

### 3. Các công thức chính (L02-7-03)

- **O_t = S_t:** quan sát (O) trùng trạng thái (S). Đọc được.
- **G_t = R_{t+1} + γG_{t+1}:**
  - G_t là lợi tức từ bước t;
  - R_{t+1} là thưởng kế;
  - γ là trọng số cho phần phía sau. Tên «hệ số chiết khấu» không có trên bảng, chỉ có chữ «chiết khấu» trong ô sơ đồ.
  - Kết quả dùng để tính lùi. **Không rút ra được từ trang chiếu:** bắt đầu tính từ đâu (G_T = 0).
- **|G_t| ≤ R_max/(1−γ):** lợi tức bị chặn.
  - **Không rút ra được từ trang chiếu:** R_max là gì. Cột giả thiết chỉ ghi «thưởng bị chặn», không có ký hiệu.
  - **Không rút ra được từ trang chiếu:** 1/(1−γ) là tổng các trọng số 1 + γ + γ² + …
- **v_π(s) = E_π[G_t | S_t = s]:** trung bình lợi tức khi xuất phát ở s và theo π. Đọc được, nhờ ô «Giá trị: trung bình lợi tức» trên sơ đồ.
- **q_π(s,a) = E_π[G_t | S_t = s, A_t = a]:** như v_π nhưng ấn định hành động đầu. Phần «rồi theo π» chỉ ngầm.
- **R′ = R + b ⇒ v′_π = v_π + b/(1−γ):**
  - b là lượng cộng thêm; v′ là giá trị tính với thưởng mới. Dấu phẩy trên chưa được giải thích, nhưng đoán được.
  - Đọc được: mọi chính sách dịch cùng một lượng, nên thứ tự giữ.
- **F = γΦ(s′) − Φ(s), R′ = R + F ⇒ v′_π = v_π − Φ:**
  - **Không rút ra được từ trang chiếu:** Φ đo gì (điểm hay thế năng của trạng thái).
  - **Không rút ra được từ trang chiếu:** F gọi là gì (thưởng thêm).
  - **Không rút ra được từ trang chiếu:** vì sao chỉ còn −Φ.

**Ưu tiên sửa:**
1. Thuật ngữ «chính sách cố định» (L02-7-01, L02-7-02, L02-7-03).
2. Nghĩa của R_max, Φ, F và lý do «co lại» (L02-7-03).
3. Vai trò của phân biệt kết thúc/cắt lượt trong điều kiện γ (L02-7-01, L02-7-03).

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả | Trang |
|---|---|---|
| Bài không có thuật toán chính | Đạt. Bảng tổng kết giữ ba cột `Kết quả \| Giả thiết không được bỏ \| Công thức` | L02-7-03 |
| Mở đầu: bài toán, ví dụ chung xe đua, ứng dụng có nguồn | Đạt: tồn kho (Szepesvári 2010), Gymnasium 1.4.0. Nguồn có trên trang tài liệu | L02-1-05 … 1-08, L02-7-06 |
| Mạch khái niệm đi theo vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Đạt ở mạch 2–6. Ở 6-07→6-08, định nghĩa F đứng trước ví dụ số, nhưng mệnh đề 6-09 vẫn đứng sau ví dụ, nên chấp nhận được | — |
| Mỗi mạch nội dung có một «Câu hỏi:» | Đạt: 1-10, 2-07, 3-10, 4-08, 5-11, 6-11. Mạch Tổng kết có L02-7-04 | — |
| Bài tập tổng hợp có «Lời giải:» cuối mạch nội dung cuối | Đạt: 02.21 ở 6-12/6-13. L02-7-05 ghi «(đã chữa)» khớp | — |
| v_π, q_π tính không qua phương trình Bellman | Đạt: 5-04, 5-06, 5-08 tính theo tổng kỳ vọng. Bảng L02-7-03 chỉ ghi định nghĩa bằng kỳ vọng | — |
| Không nêu tên hay số hiệu bài sau (quyết định NT-RL-17) | **Lệch:** «Bài 03: hệ thức giữa giá trị các trạng thái kề nhau.» | L02-7-06 |
| Sơ đồ neo của Tổng kết trùng sơ đồ mở đầu | **Lệch:** số khối và phụ đề ô khác L02-1-04 | L02-7-01 |

Ngoài phạm vi chấm, các mạch 1–6 không có chỗ lệch trình tự nào đáng trừ.

---

## Góp ý từng trang

### L02-7-00 (trang tiêu đề mạch)
Năm cụm từ khóa, đúng NT-RL-18. Đây chỉ là tinh chỉnh, không trừ điểm: các cụm hiện là tên mạch 2–6. Có thể thay bằng điều sinh viên nắm được sau Tổng kết, ví dụ «điều kiện có giá trị · giả thiết không được bỏ · tự kiểm tra».

### L02-7-01: sơ đồ của bài
**Điểm tốt:**
- Dùng lại sơ đồ mở đầu.
- Mũi tên ghi giới hạn, nên lý do của mỗi ô đọc được.
- Thẻ điều kiện tô cùng màu với ký hiệu: γ xanh dương, π tím, thưởng cam.

**Sinh viên vấp ở:**
1. Số trong vòng tròn 1–4 đánh theo khối, còn L02-7-05 và trang Nội dung đánh theo mạch 2–6. «Khối 3» chứa mạch 4 và 5.
2. Phụ đề ô đổi so với L02-1-04:
   - «ghi từng bước» thành «kết thúc, cắt lượt»;
   - «tổng hữu hạn» thành «tổng chiết khấu»;
   - «lấy kỳ vọng» thành «trung bình lợi tức».

   Sơ đồ neo vì thế không còn là hình đã thấy.
3. Thẻ «thưởng đúng ý» nằm dưới ô «Phần thưởng đúng ý», nên chỉ lặp lại tên ô.
4. Dưới ô Mẫu chuyển không có thẻ nào, nên không thấy vai trò của kết thúc và cắt lượt.

**Đề xuất hình, sửa trên chính trang này:**
- Ghi số mạch lên từng ô: 1 Bài toán, 2 Mẫu chuyển, 3 Tính Markov, 4 Lợi tức, 5 Giá trị, 6 Phần thưởng. Khối nền giữ nguyên.
- Phụ đề ô ghi đúng cách vá giới hạn, như L02-1-04: «ghi từng bước», «đủ để dự báo», «tổng hữu hạn», «lấy kỳ vọng», «đặc tả điều cần đạt».
- Gắn chữ A–D lên bốn thẻ điều kiện:
  - A «biểu diễn Markov»;
  - B «γ < 1 hoặc luôn kết thúc»;
  - C «π theo trạng thái», thay cho «chính sách cố định»;
  - D «thưởng đặc tả mục tiêu».
- Kẻ một đường nét đứt từ ô Mẫu chuyển xuống thẻ B, nhãn «cắt lượt không tính».
- Dưới mỗi ô thêm một biểu tượng xe đua định tính, không số. Mọi nhãn ≤ 5 âm tiết nên không tính vào số đếm:
  - ô Markov: «đèn ✗ · mức nhiệt ✓»;
  - ô Lợi tức: «luôn chậm: chạy mãi»;
  - ô Phần thưởng: hình thuyền quay vòng, nhãn «CoastRunners».

### L02-7-02: vấn đề trung tâm
**Điểm tốt:** hộp câu hỏi trùng nguyên văn L02-1-09.

**Sinh viên vấp ở:**
1. «Lợi tức hữu hạn» là kết quả, chưa phải điều kiện. Điều kiện thật nằm ở thẻ B của L02-7-01.
2. «Chính sách cố định» chưa được định nghĩa.
3. «Thưởng đúng ý» chỉ là khẩu ngữ, trong khi thuật ngữ đã dạy ở L02-6-02 là «phần thưởng đặc tả điều cần đạt».
4. Câu giới hạn «chỉ hợp vài chính sách đặc biệt» không nói chính sách nào.
5. Trang chỉ có chữ, lại gần trần 60, nên không còn chỗ để thêm điều kiện bằng chữ.

**Đề xuất:** thay ba dòng chữ bằng hình và hai dòng, không thêm trang.
- **Hình:** hàng bốn thẻ A–D chép từ L02-7-01, cùng màu.
  - Ngoặc ôm A, B, C, nhãn «giá trị xác định».
  - Ngoặc dưới D, nhãn «đo đúng mục tiêu».
- **Dòng 1:** «Kết luận: đủ A, B, C thì mỗi chính sách có một giá trị; thêm D thì giá trị đo đúng mục tiêu.»
- **Dòng 2:** «Lưu ý: chính sách như luôn nhanh chưa tính tay được.» Đây là giới hạn cụ thể, không nêu bài sau, lấy từ Lưu ý ở L02-5-06.
- Tổng khoảng 58 âm tiết. Cần kiểm lại bằng `deck_lint.py`.

### L02-7-03: bảng tổng kết
**Sinh viên vấp ở:**
1. Không có hàng nào cho mục tiêu 1 (kết thúc/cắt lượt) và mục tiêu 2 (hàm động lực, MDP hữu hạn) ở L02-1-03.
2. Hàng 1 lấy giả thiết O_t = S_t làm công thức. Kết quả «lịch sử luôn Markov» bị bỏ.
3. Hàng 2 không có trường hợp γ = 1 khi luôn kết thúc, nên không khớp thẻ B.
4. Hàng 4 không nêu hậu quả khi có kết thúc.
5. R_max, Φ và F chưa có nghĩa trên trang.

**Đề xuất:** sửa chữ trong ô, không thêm hàng. Tổng số âm tiết cần kiểm lại; nếu vượt 60, bỏ «xác định và» ở hàng 3.
- Mỗi hàng có vạch màu bên trái, trùng màu thẻ A–D trên L02-7-01 và L02-7-02 (thẻ D cho hai hàng thưởng). Vạch màu không tốn âm tiết, mà sinh viên lần được thẻ → hàng → công thức.
- **Hàng 1:**
  - Kết quả: «Lịch sử, quan sát đầy đủ: Markov»;
  - Giả thiết: «tập quan sát, thưởng hữu hạn»;
  - Công thức: $p(s',r\mid s,a)$.

  Hàng này phủ cả mục tiêu 2 (hàm động lực).
- **Hàng 2:**
  - Kết quả: «Truy hồi, bị chặn»;
  - Giả thiết: $|R|\le R_{\max}$, γ < 1; γ = 1 chỉ khi luôn kết thúc. Ký hiệu thay chữ nên ngắn hơn, và R_max có nghĩa ngay trên trang;
  - Công thức: thêm $G_T=0$.

  Hàng này phủ mục tiêu 1.
- **Hàng 3:** giả thiết «π theo trạng thái».
- **Hàng 4:** kết quả «Cộng hằng số: thứ tự giữ; có kết thúc: có thể đổi».
- **Hàng 5:** kết quả «Thế năng Φ: tổng co lại, thứ tự giữ». Một cụm vừa đặt tên Φ, vừa nêu ý tưởng chứng minh.

### L02-7-04: câu hỏi tự kiểm tra
**Điểm tốt:**
- Câu 1, 2, 4 đặt vào tình huống mới.
- Mỗi câu kiểm một phân biệt: Markov hay quan sát một phần; cắt lượt hay kết thúc; dự đoán; đặc tả thưởng.

**Sinh viên vấp ở:**
1. Câu 1 ghi «khung hình» mà không nói trò chơi nào. Nên viết «Một khung hình không cho hướng bóng…».
2. Lời dẫn đòi «nêu kết quả đã dùng», nhưng câu 2 và câu 4 không có hàng tương ứng trong bảng hiện tại. Sửa bảng như trên là khớp.
3. Câu 3 gần như câu hỏi nhắc lại.
4. Không câu nào kiểm hàng 4 hay hàng 5.

**Đề xuất:** giữ bốn mục, trần 60.
- Câu 3: «Đổi hành động đầu có lợi không: so $q_\pi$ với gì, đây là dự đoán hay điều khiển?»
- Câu 4: «Điều hòa được thưởng mỗi lần bật máy, cần phòng mát đều: nó học gì, trừ 1 mỗi bước có sửa được không?» Câu này kiểm đúng hàng 4: nhiệm vụ tiếp diễn, cộng hằng số không đổi thứ tự, nên phải sửa đặc tả.
- Rút lời dẫn còn «Câu hỏi: nêu kết quả đã dùng.» để bù số âm tiết.
- Có thể thêm một lượt bấm hiện chữ thẻ hoặc hàng sau mỗi câu, ví dụ «A», «B», «C», «D, hàng 4», để sinh viên tự đối chiếu.

### L02-7-05: bài tập về nhà
- Đổi tiêu đề cột «Mục» thành «Mạch», cho khớp L02-7-01 sau khi sửa.
- Câu dẫn khó đọc. Đề xuất: «Mỗi bài xếp vào mạch cuối cùng mà nó cần.»
- Sinh viên sẽ hỏi 02.1–02.8 ở đâu (xem mục câu hỏi cho tác giả).

### L02-7-06: tài liệu tham khảo
- Bỏ dòng «Bài 03: …», vì trái quyết định không nêu số hiệu bài sau. Giới hạn cụ thể đã chuyển lên L02-7-02.
- Tinh chỉnh: ghi nơi công bố cho Ng và cộng sự (ICML 1999) và Clark và Amodei (blog OpenAI, 2016).

---

## Điểm trừ theo tiêu chí

1. **Mạch dẫn dắt**
   - **L02-7-06:** nêu «Bài 03», trái quyết định NT-RL-17. Giới hạn của bài vì thế nằm tách khỏi trang trả lời. *Sửa:* bỏ dòng này, đưa giới hạn cụ thể lên L02-7-02.
   - **L02-7-01:** số khối 1–4 lệch số mạch ở L02-7-05 và L02-1-04; phụ đề ô khác sơ đồ mở đầu. *Sửa:* ghi số mạch lên từng ô, dùng lại phụ đề «cách vá» của L02-1-04.
   - **L02-7-01 → L02-7-02 → L02-7-03:** một điều kiện về lợi tức hữu hạn được viết ba cách: «γ < 1 hoặc luôn kết thúc», «lợi tức hữu hạn», «γ < 1, thưởng bị chặn». *Sửa:* dùng chung thẻ B, cùng màu, có chữ trên cả ba trang.
2. **Trả lời câu hỏi trung tâm**
   - **L02-7-02:** «lợi tức hữu hạn» được nêu như điều kiện, trong khi đó là kết quả.
   - **L02-7-02:** «chính sách cố định» là thuật ngữ chưa định nghĩa.
   - **L02-7-02:** «thưởng đúng ý» thay cho thuật ngữ đã dạy.
   - *Sửa:* dùng hàng thẻ A–D và dòng «Kết luận:» như đề xuất.
3. **Bảng phương pháp và giới hạn**
   - **L02-7-03:** thiếu nội dung của mục tiêu 1 (kết thúc/cắt lượt, γ = 1) và mục tiêu 2 (hàm động lực); hàng 1 bỏ kết quả về lịch sử.
   - **L02-7-02:** giới hạn mơ hồ, không chỉ ra được chính sách nào chưa tính tay được.
   - *Sửa:* viết lại ô ở hàng 1, 2, 4 như đề xuất; thêm «Lưu ý:» cụ thể ở L02-7-02.
4. **Liên kết ví dụ–toán**
   - **L02-7-03:** R_max, Φ («thế năng») và F («thưởng thêm») chưa có nghĩa trên trang.
   - **L02-7-03:** truy hồi thiếu điểm xuất phát G_T = 0.
   - *Sửa:* ghi $|R|\le R_{\max}$ ở cột giả thiết, «Thế năng Φ» ở cột kết quả, thêm $G_T=0$ vào hàng 2.
5. **Cân bằng trực giác–chứng minh**
   - **L02-7-03:** hai kết quả chưa có lý do một dòng: chặn bằng tổng trọng số, và định hình nhờ tổng co lại. Sơ đồ chỉ cho trực giác ở mức khái niệm.
   - *Sửa:* thêm «tổng co lại» vào hàng 5. Với hàng 2, nếu còn chỗ, ghi «tổng trọng số 1/(1−γ)».
6. **Câu hỏi tự kiểm tra**
   - **L02-7-04:** câu 3 gần câu nhắc lại; không câu nào kiểm cộng hằng số hay định hình; câu 1 thiếu bối cảnh.
   - *Sửa:* viết lại câu 3 và câu 4 như đề xuất.
7. **Ý đồ của mạch**
   - **L02-7-01:** không có trên trang vì sao «quan sát thiếu» xuất hiện sau mẫu chuyển, và mẫu chuyển vá «không dừng» bằng cách nào.
   - Kèm các chỗ «không rút ra được» đã ghi ở phần kể lại.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật, nên mục này chỉ gồm hai điều cần tác giả xác nhận:

1. **L02-7-05:** danh mục bắt đầu từ 02.9 và mạch 1 không có bài nào. Bài 02.1–02.8 có tồn tại không, và có nên ghi một dòng chỉ chỗ của chúng không, ví dụ «02.1–02.8: trong ghi chú»?
2. **L02-7-02, L02-7-06:** sau khi bỏ «Bài 03», cụm «hệ thức giữa giá trị các trạng thái kề nhau» có được giữ như một giới hạn cụ thể không? Hay chỉ giữ dạng «luôn nhanh chưa tính tay được»?

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy lý do mỗi ô qua nhãn mũi tên, nhưng kể lại «chính sách cố định», cách mẫu chuyển vá «không dừng» và nghĩa của Φ, R_max cần kiến thức ngoài trang (L02-7-01, L02-7-03). |
| Trả lời câu hỏi trung tâm | 7,5 | Mốc 7, cộng nửa điểm: trả lời định tính và khớp câu hỏi mở đầu, nhưng ở L02-7-02 «lợi tức hữu hạn» là kết quả chứ chưa phải điều kiện, còn «chính sách cố định» là thuật ngữ chưa định nghĩa. |
| Mạch dẫn dắt | 7,5 | Mốc 7, cộng nửa điểm: các trang đúng chức năng, nhưng L02-7-06 nêu «Bài 03», số khối trên L02-7-01 lệch số mạch, và một điều kiện được viết ba cách trên ba trang liền nhau. |
| Bảng phương pháp và giới hạn | 7 | Mốc 7: bảng đúng ba cột, nhưng thiếu nội dung của mục tiêu 1 và 2 (kết thúc/cắt lượt, hàm động lực); giới hạn ở L02-7-02 còn mơ hồ. |
| Liên kết ví dụ–toán | 7,5 | Mốc 7, cộng nửa điểm: G, v, q, b có nghĩa nhờ sơ đồ và tên hàng, nhưng R_max, Φ và F chưa có nghĩa trên L02-7-03, truy hồi cũng thiếu G_T = 0. |
| Cân bằng trực giác–chứng minh | 7,5 | Mốc 7, cộng nửa điểm: sơ đồ cho trực giác vì sao cần từng khái niệm, nhưng chặn lợi tức và định hình theo Φ chưa có lý do một dòng trên bảng. |
| Câu hỏi tự kiểm tra | 8,5 | Mốc 8, cộng nửa điểm: đã có cả câu khái niệm lẫn câu vận dụng sang tình huống mới, nhưng câu 3 gần câu nhắc lại và chưa câu nào kiểm cộng hằng số hay định hình (L02-7-04). |
