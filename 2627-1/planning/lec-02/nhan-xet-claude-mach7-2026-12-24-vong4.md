# Nhận xét của Claude CLI (thay Codex): mạch 7 "Tổng kết", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `2b3f2ef` cộng thay đổi chưa commit; 7 trang (L02-7-00, L02-7-01, L02-7-02, L02-7-03, L02-7-04, L02-7-05, L02-7-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach7-2026-12-24-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 7) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/7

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
# Nhận xét mạch 7 «Tổng kết», Bài 02 (vòng 4, L02-7-00 … L02-7-06)

Tôi đã đọc bảy ảnh trang, `mach.md`, `cac-mach-khac.md` và nhận xét trước, rồi chấm theo ảnh.

**Văn bản thay thế của hình chưa khớp ảnh.** Mô tả hình L02-7-01 trong `mach.md` vẫn là bản của hai vòng trước. Nó còn ghi «kết thúc, cắt lượt», «chính sách cố định», «thưởng đúng ý», «luôn kết thúc». Nó không có «dưới π», không có nét đứt «không tính cắt lượt», không có hai khung nhóm. Nếu đây là văn bản thay thế (alt) của hình thì cần cập nhật theo ảnh. Ảnh mới là bản tôi chấm.

**Deck đã ở trần.** Cả bài có 72 trang, bằng trần. Mọi đề xuất dưới đây chỉ sửa trên các trang đang có.

---

## Kể lại như sinh viên

*(Tôi đóng vai sinh viên học lần đầu, chỉ đọc ảnh và chữ trên bảy trang, nhớ các mạch 1–6.)*

### 1. Ý đồ của phần này

- **Vấn đề:** bài hỏi phải mô tả một tương tác thế nào để mỗi cách hành động có một giá trị xác định. Câu hỏi này lặp lại nguyên văn L02-1-09.
- **Vì sao cần:** thiếu một điều kiện thì không so được các cách hành động. Lý do có hai: tổng có thể vô hạn, hoặc cùng một cái thấy cho hai tương lai.
- **Đi từ đâu tới đâu:**
  - L02-7-01 vẽ lại sáu ô của bài. Mỗi mũi tên ghi giới hạn của ô trước, ô sau lấp giới hạn đó.
  - Hai khung nhóm chia bài thành «mô tả môi trường» (ô 2, 3) và «đo cách hành động» (ô 4, 5).
  - Bốn thẻ điều kiện A–D treo dưới ô 3–6. Một nét đứt từ «Mẫu chuyển» tới B ghi «không tính cắt lượt».
  - L02-7-02 dùng các điều kiện đó trả lời câu hỏi. L02-7-03 gom năm kết quả kèm giả thiết. L02-7-04 cho bốn câu tự kiểm tra.

Ý 1 kể lại trọn được từ L02-7-01 và L02-7-02. Sơ đồ nay đọc được mà không cần người giảng.

### 2. Các «phương pháp» xuất hiện

Bài không có thuật toán. Tôi coi năm hàng của L02-7-03 là năm công cụ.

**(a) Biểu diễn Markov (hàng 1, thẻ A)**
- **Ý tưởng:** giữ cả lịch sử, hoặc thấy đúng trạng thái, thì đủ để dự báo bước sau.
- **Cách làm:** chọn biểu diễn là lịch sử, hoặc quan sát trùng trạng thái. Khi đó mô tả môi trường bằng hàm p(s′, r | s, a).
- **Vì sao giải được vấn đề:** cùng biểu diễn thì cùng dự báo. Vì thế giá trị gắn với biểu diễn không bị nước đôi.
- **Không rút ra được từ trang chiếu (L02-7-02):** «đèn báo: hai xác suất» là hai xác suất nào, và vì sao điều đó làm hỏng giá trị. Sinh viên phải nhớ L02-3-01: cùng đèn tắt, xác suất đèn sáng là 0 hoặc ½. Trên trang, cụm này không có động từ nối với «xác định».

**(b) Lợi tức chiết khấu: truy hồi và chặn (hàng 2, thẻ B)**
- **Ý tưởng:** lợi tức bằng thưởng kế cộng γ lần lợi tức từ bước sau.
- **Cách làm:** bắt đầu từ G_T = 0 rồi đi lùi. Mỗi bước nhân phần phía sau với γ rồi cộng thưởng của bước đó.
- **Vì sao giải được vấn đề:** thưởng bị chặn và γ < 1 thì tổng hữu hạn.
- **Khác (a) ở đâu:** (a) bàn về thông tin để dự báo, (b) bàn về độ lớn của tổng.

**(c) Giá trị trạng thái và giá trị hành động (hàng 3, thẻ B, C)**
- **Ý tưởng:** lấy trung bình lợi tức khi theo π từ s. Với q_π thì ấn định thêm hành động đầu.
- **Vì sao giải được vấn đề:** lợi tức ngẫu nhiên, lấy trung bình thì được một số. Số này xác định khi π chọn theo trạng thái và có điều kiện B.
- **Khác (b) ở đâu:** (b) là số của một quỹ đạo, (c) là trung bình trên các quỹ đạo.
- **Chỗ lệch giữa các trang:** L02-7-01 và L02-7-02 ghi B «dưới π». Hàng 3 của L02-7-03, đúng chỗ định nghĩa v_π, lại bỏ hai chữ này. Sinh viên ghép được nhờ hai trang trước, nên đây là chỗ lệch, không phải chỗ phải đoán.

**(d) Cộng hằng số (hàng 4, thẻ D)**
- **Ý tưởng:** cộng b vào mọi phần thưởng thì mọi giá trị dịch cùng một lượng, nên thứ tự giữ nguyên. Điều này chỉ đúng khi lượt không kết thúc.
- **Đọc được** ý chính. Vì sao lượng dịch là b/(1−γ) thì trang không nói (xem ý 3).

**(e) Định hình theo thế năng (hàng 5, thẻ D)**
- **Ý tưởng:** cộng thêm F = γΦ(s′) − Φ(s). Tổng các F «co lại», nên mọi giá trị chỉ bị trừ Φ, và thứ tự giữ.
- **Khác (d) ở đâu:** lượng cộng phụ thuộc trạng thái, và vẫn đúng khi có kết thúc (Φ = 0 lúc kết thúc).
- **Đọc được, nhưng chữ hơi lệch:** «Thế năng: co lại» đọc thành «thế năng co lại». Cái co lại là tổng các F trên quỹ đạo (L02-6-08, L02-6-09).

**Giới hạn của bài (L02-7-02, «Lưu ý:»).** Câu này nay đã là giới hạn chung: thưởng trung bình đổi theo bước thì chưa cộng gọn. Trang không nói *cái gì* chưa cộng gọn được (giá trị v_π). Trang cũng không nói đó là giới hạn của *cách tính*, còn định nghĩa thì vẫn đứng. Câu nằm ngay dưới câu hỏi «giá trị xác định», nên sinh viên có thể hiểu sai thành: thưởng đổi theo bước thì giá trị không xác định. Phần này **không rút ra được từ trang chiếu (L02-7-02)**.

### 3. Các công thức chính (L02-7-03)

- **X_t = H_t; O_t = S_t: dùng p(s′, r | s, a).**
  - X_t là biểu diễn (thẻ A ở 7-01), H_t là lịch sử, O_t là quan sát, S_t là trạng thái.
  - p cho xác suất trạng thái kế và thưởng khi biết trạng thái và hành động.
  - Chữ «dùng» yếu hơn «dự báo theo» của bản trước: không nói dùng p để làm gì.
- **G_t = R_{t+1} + γG_{t+1}, G_T = 0.** R_{t+1} là thưởng kế, γ là trọng số của phần phía sau, G_T = 0 là điểm bắt đầu tính lùi. Đọc được.
- **|G_t| ≤ R_max/(1−γ).** R_max có nghĩa trên trang nhờ «|R| ≤ R_max». Thừa số 1/(1−γ) là tổng trọng số 1 + γ + γ² + …, nhưng trang không gọi tên nó. Sinh viên phải nhớ L02-1-02 hoặc L02-4-06.
- **v_π(s) = E_π[G_t | S_t = s].** Trung bình lợi tức khi xuất phát ở s và theo π. Đọc được.
- **q_π(s,a) = E_π[G_t | S_t = s, A_t = a].** Như v_π nhưng ấn định hành động đầu. Ý «rồi theo π» nằm trong chỉ số π. Đọc được.
- **R′ = R + b ⇒ v′_π = v_π + b/(1−γ).** Dấu phẩy trên chỉ đại lượng tính với thưởng mới. Thừa số 1/(1−γ) vẫn không có tên, như ở hàng 2.
- **R′ = R + F, F = γΦ(s′) − Φ(s) ⇒ v′_π = v_π − Φ.**
  - γΦ(s′) là thế năng sau đã chiết khấu, Φ(s) là thế năng trước.
  - −Φ là phần chung cho mọi chính sách, nên thứ tự giữ.
  - «Co lại» cho lý do. Đọc được.

**Ưu tiên sửa:**
1. L02-7-02: đặt lại dòng dẫn cho ba gạch đầu dòng. Nói rõ «Lưu ý:» là giới hạn của cách tính v_π, không phải của định nghĩa.
2. L02-7-03, hàng 3: thêm «dưới π» cho khớp 7-01 và 7-02.
3. L02-7-01, thẻ B: «chắc chắn dừng» → «chắc chắn kết thúc» (lý do ở mục góp ý trang).

---

## Đối chiếu với nhận xét trước

| Đề xuất lần trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Thẻ B thêm «dưới π» | 7-01 | **Đã làm** | Tốt về ý. Nhưng thẻ ghi «chắc chắn **dừng**», trong khi 7-02 và 7-03 ghi «kết thúc». Ở L02-2-05, «dừng» gồm cả kết thúc lẫn cắt lượt («Hai cách dừng»), nên chữ «dừng» gợi lại đúng chỗ nhầm mà nét đứt đang chặn |
| Bỏ lặp ô 6 và thẻ D: phụ đề «sửa, giữ thứ tự», thẻ D «thưởng đặc tả điều cần đạt» | 7-01 | **Đã làm** | Tốt. Ô 6 nay nói việc mạch 6 làm, thẻ D nói điều kiện, đúng tên ở L02-6-02 |
| Thẻ xám «giới hạn» cạnh ô 5 (tùy chọn) | 7-01 | Chưa làm | Vẫn có ích, xem đề xuất trực quan ở 7-02 |
| Cập nhật văn bản thay thế của hình | 7-01 | **Chưa làm** | `mach.md` vẫn mô tả hình của hai vòng trước |
| B «dưới π» | 7-02 | **Đã làm** | Tốt |
| Viết lại «Lưu ý:» thành giới hạn chung | 7-02 | **Đã làm** (bản rút ngắn) | Đúng hướng: đã bỏ trường hợp «luôn nhanh». Còn thiếu chủ ngữ (v_π), và hai dấu hai chấm liền nhau làm câu đọc như hai mảnh |
| «Đo đúng mục tiêu:» → «Đo đúng:» | 7-02 | **Đã làm** | Nhưng vế sau ghi «thưởng đặc tả **mục tiêu**», còn thẻ D ghi «điều cần đạt». Nên dùng một tên |
| (Không đề xuất) Dòng dẫn «Xác định khi:» | 7-02 | **Thụt lùi** | Nhận xét trước có nhắc khối «Xác định khi:», ảnh hiện tại không còn dòng này. Ba gạch đầu dòng nay đứng trơ, không nói chúng là điều kiện của cái gì |
| Huy hiệu A–D trước các dòng | 7-02 | **Chưa làm** | Trang vẫn không trỏ về thẻ vừa dựng ở 7-01 |
| Hàng 5 «co lại, thứ tự giữ» | 7-03 | **Đã làm** | Tốt, đã sửa chỗ thụt lùi. Ý tưởng chứng minh duy nhất của bảng đã trở lại |
| Hàng 4 «dịch đều» | 7-03 | Chưa làm | Đề xuất phụ, nhận xét trước cho phép bỏ khi vượt trần. Chấp nhận |
| Hàng 3 «dưới π» | 7-03 | **Chưa làm** | Nay bảng lệch với 7-01 và 7-02 |
| Vạch màu A–D bên trái mỗi hàng | 7-03 | **Chưa làm** | Không tốn âm tiết, vẫn nên làm |
| (Không đề xuất) Hàng 1 «dự báo theo p» → «dùng p» | 7-03 | Thay đổi nhỏ | Kém nghĩa hơn, nên trả lại «dự báo theo p» |
| Câu 3 | 7-04 | Giữ nguyên | Chữ «Tính q_π:» đã nêu rõ việc được phân loại. Tôi rút lại điểm trừ «không rõ hỏi việc nào» |
| Câu 4 | 7-04 | **Làm một phần** | Đã thêm «được», nên hết đọc lệch «điều hòa (động từ)». Chưa gọi đủ «định hình theo thế năng» |
| «Mục» → «Mạch», viết lại câu dẫn | 7-05 | Chưa làm | Tinh chỉnh |
| Bỏ dòng «Bài 03: …» | 7-06 | **Chưa làm (lần thứ tư)** | Vẫn trái quyết định NT-RL-17 |
| Ghi nơi công bố (ICML 1999, blog OpenAI 2016) | 7-06 | Chưa làm | Tinh chỉnh |

**Tóm lại:** vòng này sửa đúng hai điểm nội dung chính, «dưới π» ở sơ đồ và trang trả lời, và lý do «co lại». Câu giới hạn đã thành câu chung. Đổi lại có một chỗ thụt lùi: mất dòng dẫn «Xác định khi:». Có ba chỗ bất nhất về chữ:
- «dừng» với «kết thúc»;
- «mục tiêu» với «điều cần đạt»;
- hàng 3 thiếu «dưới π».

Dòng «Bài 03» vẫn còn.

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả | Trang |
|---|---|---|
| Bài không có thuật toán chính | Đạt. Bảng giữ ba cột `Kết quả \| Giả thiết không được bỏ \| Công thức`. Giới hạn nêu ở trang trả lời | 7-02, 7-03 |
| Mở đầu: bài toán, ví dụ chung xe đua, ứng dụng có nguồn | Đạt. Bài toán ở 1-05, xe đua ở 1-06 (CS188), tồn kho ở 1-07 (Szepesvári 2010), Gymnasium 1.4.0 ở 1-08. Nguồn có ở 7-06 | 1-05 … 1-08 |
| Mạch khái niệm đi vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Đạt ở mạch 2–6. Ví dụ mạch 5: 5-01 (vấn đề) → 5-04 (ví dụ có số) → 5-05 (định nghĩa, có «Trực quan.») → 5-06 … 5-10 (vận dụng) → 5-11 (kiểm tra). Ở 4-06, mệnh đề đứng trước ví dụ 4-07, nhưng dòng «Trực quan.» đã có số xe đua | — |
| Mỗi mạch nội dung có «Câu hỏi:» | Đạt: 2-07; 3-04, 3-05, 3-10; 4-08; 5-11; 6-11. Tổng kết có 7-04 | — |
| Bài tập tổng hợp có «Lời giải:» cuối mạch nội dung cuối | Đạt: 02.21 ở 6-12 và 6-13. 7-05 ghi «(đã chữa)», khớp | — |
| v_π, q_π tính không qua phương trình Bellman | Đạt. 5-04, 5-06, 5-08 cộng γ^k nhân thưởng trung bình từng bước. Truy hồi ở 4-06 là của lợi tức, không phải của giá trị | — |
| Không nêu tên hay số hiệu bài sau | **Lệch.** «Bài 03: hệ thức giữa giá trị các trạng thái kề nhau.» nêu số hiệu bài sau và gợi trước phương trình Bellman | 7-06 |
| Sơ đồ neo đầu và cuối bài trùng nhau | **Cần kiểm.** Mô tả 1-04 còn ghi ô 6 «Phần thưởng đúng ý», việc «thưởng đúng ý». 7-01 ghi «Thiết kế phần thưởng», «sửa, giữ thứ tự» | 1-04, 7-01 |

---

## Góp ý từng trang

### L02-7-00
Đạt NT-RL-18: năm cụm từ khóa, không dòng dẫn. Không có góp ý.

### L02-7-01: sơ đồ của bài

**Điểm tốt:** đây là trang mạnh nhất của mạch.
- Ô đánh số theo mạch, mỗi mũi tên mang một giới hạn, mỗi phụ đề nói cách lấp.
- Hai khung nhóm trùng hai vế của câu hỏi trung tâm.
- Thẻ A–D có màu trùng màu ký hiệu ở các mạch trước.
- Nét đứt «không tính cắt lượt» đưa mạch 2 vào điều kiện B.

**Còn sửa:**
1. **Thẻ B:** «dưới π: chắc chắn dừng» → «dưới π: chắc chắn kết thúc». Số âm tiết bằng nhau. «Kết thúc» là thuật ngữ đã định nghĩa (L02-2-05), còn «dừng» gồm cả cắt lượt. Sửa xong, thẻ B và nét đứt không còn mâu thuẫn ngầm.
2. **Khung ô 6 có vẻ bị cắt ở mép phải.** Khung ngoài của «Thiết kế phần thưởng» không có cạnh phải: đường viền trên và dưới dừng ở khoảng x ≈ 1443 mà không khép lại. Cần nới viewBox của SVG.
3. **Văn bản thay thế:** cập nhật theo ảnh hiện tại.

### L02-7-02: vấn đề trung tâm

**Điểm tốt:**
- Câu hỏi trùng nguyên văn L02-1-09.
- B có «dưới π».
- D tách thành dòng «Đo đúng:», đúng vì D bàn về đo đúng, không bàn về xác định.
- Giới hạn nay là câu chung.

**Còn vấp, nhìn từ sinh viên:**
1. Ba gạch đầu dòng không có dòng dẫn. Sinh viên phải tự hiểu chúng là «giá trị xác định khi …».
2. «thấy trạng thái; đèn báo: hai xác suất» là hai mảnh. Mảnh sau là phản ví dụ nhưng không có chữ nào nói vậy.
3. «Lưu ý: thưởng trung bình đổi theo bước: chưa cộng gọn» thiếu chủ ngữ. Câu dễ đọc thành «giá trị không xác định».
4. Trang không trỏ về A–D, và «mục tiêu» khác chữ «điều cần đạt» của thẻ D.

Theo cách đếm của tôi (tính cả hộp câu hỏi, khoảng 22 âm tiết), trang hiện ở khoảng 60 âm tiết. Vì vậy đề xuất giữ tổng gần như cũ.

**Đề xuất A, chỉ sửa chữ, không thêm hình:**
- Dòng dẫn: «Xác định khi:» (+3).
- Gạch A: «biểu diễn Markov; đèn báo thì không» (7, −1). Trùng tên thẻ A, vẫn giữ phản ví dụ.
- Gạch B: giữ nguyên. Gạch C: giữ nguyên.
- Dòng D: «Đo đúng: thưởng đặc tả điều cần đạt.» (+1).
- Lưu ý: «Lưu ý: thưởng trung bình đổi theo bước: $v_\pi$ chưa cộng gọn.» (+1).
- Đặt huy hiệu tròn A, B, C, D (cùng kiểu và màu với 7-01) trước mỗi dòng. Huy hiệu chỉ là dấu chỉ, không thay chữ.
- Tổng thay đổi: khoảng +4. Nếu deck_lint báo vượt, bỏ «thì không» ở gạch A.

**Đề xuất B, trực quan hơn, cùng ngân sách:** thay ba gạch đầu dòng bằng chính hàng thẻ A–D của 7-01, chép nguyên hình.
- Một ngoặc trên ba thẻ A, B, C ghi «giá trị xác định».
- Một ngoặc trên thẻ D ghi «đo đúng».
- Bên phải là một thẻ xám viền đứt: «giới hạn: thưởng trung bình đổi theo bước → $v_\pi$ chưa cộng gọn».

Sinh viên nhìn thấy câu trả lời là bốn điều kiện vừa gặp trên sơ đồ, cộng một giới hạn. Số âm tiết gần như cũ, vì chữ trong thẻ bằng chữ của các gạch đầu dòng. Trang «Tổng kết: …» có hình vẫn được trần 60.

### L02-7-03: bảng tổng kết

**Điểm tốt:**
- «Co lại» đã trở lại hàng 5.
- R_max có nghĩa trên trang.
- «(không cắt lượt)» đưa mục tiêu 1 (L02-1-03) vào bảng.

**Còn sửa:**
1. **Hàng 3, cột Giả thiết:** «γ < 1 hoặc chắc kết thúc dưới π (không cắt lượt)» (+2), cho khớp 7-01 và 7-02.
2. **Hàng 5, cột Kết quả:** «Thế năng: tổng F co lại, thứ tự giữ» (+2). Thứ co lại là tổng F, không phải thế năng. Nếu vượt trần thì giữ nguyên.
3. **Hàng 1:** «dùng p» → «dự báo theo p» (+2). Cụm này nói p dùng để làm gì.
4. **Vạch màu bên trái mỗi hàng,** không tốn âm tiết:
   - A cho hàng 1;
   - B cho hàng 2;
   - B và C cho hàng 3;
   - D cho hàng 4 và 5.

   Với vạch màu, sinh viên lần được từ thẻ ở 7-01 và 7-02 về đúng hàng.
5. **Tùy chọn:** 1/(1−γ) ở hàng 2 và hàng 4 chưa được gọi là «tổng trọng số». Nếu còn âm tiết, cột Kết quả hàng 4 thành «Cộng hằng số: dịch đều, thứ tự giữ».

Bảng đã dày, cần kiểm deck_lint. Thứ tự ưu tiên khi phải cắt: (1), rồi (3), rồi (2).

### L02-7-04: câu hỏi tự kiểm tra

**Điểm tốt:** mỗi câu kiểm một điều kiện hay một phân biệt, và đều là tình huống mới.
- Câu 1 kiểm A.
- Câu 2 kiểm B cùng với phân biệt cắt lượt / kết thúc.
- Câu 3 kiểm q_π / v_π và dự đoán / điều khiển.
- Câu 4 kiểm D và giới hạn của định hình.

Lời dẫn «nêu kết quả đã dùng» buộc sinh viên quay về bảng.

**Tinh chỉnh:**
- **Câu 4:** «… cần phòng mát đều: định hình theo thế năng sửa được không?» Câu gọi đủ tên thuật ngữ. Đáp án là «không, phải sửa đặc tả», khớp L02-6-10 lượt bấm 3 và L02-6-13 lượt bấm 5.
- **Câu 1, tùy chọn, nâng thành câu vận dụng sắc hơn:** «Bóng bay: một khung hình, hai khung liền: Markov không?» (khoảng 11 âm tiết, bằng câu hiện tại).
  - Đáp án: một khung thì không, hai khung liền thì có, vì hai khung cho cả hướng bóng.
  - Câu này đối lập với L02-3-06, nơi cửa sổ m quan sát trên đèn báo không Markov với mọi m. Sinh viên phải phân biệt *khi nào* cửa sổ cứu được.

### L02-7-05: bài tập về nhà
- Tinh chỉnh: tiêu đề cột «Mục» → «Mạch».
- Câu dẫn: «Mỗi bài xếp vào mạch cuối cùng mà nó cần.»

### L02-7-06: tài liệu tham khảo
- **Bỏ dòng «Bài 03: hệ thức giữa giá trị các trạng thái kề nhau.»** Giới hạn cụ thể đã nằm ở «Lưu ý:» của L02-7-02, theo đúng quyết định NT-RL-17: nêu giới hạn, không nêu số hiệu bài sau.
- Tinh chỉnh: ghi nơi công bố (ICML 1999; blog OpenAI 2016).

---

## Điểm trừ theo tiêu chí

1. **Mạch dẫn dắt**
   - **L02-7-06:** nêu «Bài 03» và gợi trước phương trình Bellman, trái NT-RL-17. Đây là vòng thứ tư còn dòng này. *Sửa:* bỏ dòng.
   - **L02-7-02:** không trỏ về thẻ A–D vừa dựng ở 7-01, và đã mất dòng dẫn «Xác định khi:». *Sửa:* đề xuất A hoặc B ở trên.
2. **Trả lời câu hỏi trung tâm**
   - **L02-7-02:** ba điều kiện không có dòng dẫn. Câu giới hạn thiếu chủ ngữ, nên có thể đọc thành «giá trị không xác định».
   - **L02-7-01 và L02-7-02:** «dừng» khác «kết thúc», «mục tiêu» khác «điều cần đạt».
   - *Sửa:* như đề xuất ở L02-7-01 và L02-7-02.
3. **Bảng phương pháp và giới hạn**
   - **L02-7-03:** hàng 3 thiếu «dưới π», lệch với hai trang trước.
   - **L02-7-03:** chưa có dấu nối hàng với A–D.
   - *Sửa:* thêm «dưới π» và vạch màu.
4. **Liên kết ví dụ–toán**
   - **L02-7-03:** 1/(1−γ) chưa được gọi là tổng trọng số. «Dùng p» không nói p dùng để làm gì.
   - *Sửa:* «dự báo theo p», và «dịch đều» nếu còn âm tiết.
5. **Cân bằng trực giác–chứng minh**
   - **L02-7-03:** chỉ hàng 5 có ý tưởng chứng minh («co lại»), và chữ gán nhầm chủ thể (thế năng thay vì tổng F). Hàng 4 không có lý do ngắn.
   - *Sửa:* «tổng F co lại», «dịch đều».
6. **Câu hỏi tự kiểm tra**
   - **L02-7-04:** câu 4 gọi tắt «thế năng». Đây chỉ là tinh chỉnh.
7. **Ý đồ của mạch**
   - **L02-7-02:** mục Kể lại còn hai chỗ không rút ra được từ trang: «đèn báo: hai xác suất» và chủ thể của «chưa cộng gọn».
   - *Sửa:* như mục 2.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật. Bốn điều cần xác nhận:
1. **L02-7-06:** dòng «Bài 03: …» (chữ màu liên kết) có phải do khuôn trang sinh tự động không? Nếu có, khuôn đang trái quyết định «không nêu tên hay số hiệu bài sau» ở mọi bài. Cần chọn một trong hai: sửa khuôn, hoặc ghi ngoại lệ thành luật.
2. **L02-1-04:** ảnh sơ đồ mở đầu đã đổi ô 6 thành «Thiết kế phần thưởng» chưa? Mô tả hình còn ghi «Phần thưởng đúng ý». Sơ đồ neo cần trùng nhau ở hai đầu bài.
3. **L02-7-01:** văn bản thay thế của hình có được cập nhật cùng đợt không?
4. **L02-7-02:** hộp «Câu hỏi:» có tính vào số âm tiết không? Nếu có, trang đang ở khoảng 60, và mọi chữ thêm phải bù như đề xuất A.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại trọn được từ L02-7-01, nhưng ở L02-7-02 còn hai chỗ phải nhớ ngoài trang («đèn báo: hai xác suất», chủ thể của «chưa cộng gọn»). |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: đủ điều kiện, có «dưới π», giới hạn đã thành câu chung; nhưng ba điều kiện mất dòng dẫn «Xác định khi:» và câu giới hạn có thể đọc thành «không xác định». |
| Mạch dẫn dắt | 8 | Mốc 8: sơ đồ neo nối đủ ô với điều kiện, nhưng L02-7-06 vẫn nêu «Bài 03», trái NT-RL-17, và L02-7-02 không trỏ về thẻ A–D. |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: năm hàng đủ kết quả, giả thiết, công thức, hàng 5 đã có lại «co lại»; còn hàng 3 thiếu «dưới π», lệch với 7-01 và 7-02, và chưa có dấu nối hàng với A–D. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi ký hiệu của bảng có nghĩa trên trang, chỉ còn 1/(1−γ) chưa được gọi là tổng trọng số và «dùng p» chưa nói dùng để làm gì. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: sơ đồ cho trực giác từng kết quả và hàng 5 đã có ý tưởng chứng minh; hàng 4 chưa có lý do ngắn («dịch đều»). |
| Câu hỏi tự kiểm tra | 9 | Mốc 9: bốn câu có cả câu khái niệm và câu vận dụng, mỗi câu kiểm một điều kiện A–D hay một phân biệt; còn lại chỉ là tinh chỉnh chữ ở câu 4. |
