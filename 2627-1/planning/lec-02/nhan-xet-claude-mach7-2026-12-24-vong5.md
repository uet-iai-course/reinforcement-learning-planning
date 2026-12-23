# Nhận xét của Claude CLI (thay Codex): mạch 7 "Tổng kết", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `2b3f2ef` cộng thay đổi chưa commit; 7 trang (L02-7-00, L02-7-01, L02-7-03, L02-7-02, L02-7-04, L02-7-05, L02-7-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach7-2026-12-24-vong4.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 9,0; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 9,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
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
Ảnh đính kèm là 7 trang của phần này, đúng thứ tự trình chiếu (L02-7-00, L02-7-01, L02-7-03, L02-7-02, L02-7-04, L02-7-05, L02-7-06), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-7-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét mạch 7 «Tổng kết», Bài 02 (vòng 5, L02-7-00 … L02-7-06)

Tôi đã đọc bảy ảnh, `mach.md`, `cac-mach-khac.md` và nhận xét trước, rồi chấm theo ảnh.

**Thứ tự trang đã đổi.** Bảng (L02-7-03) nay đứng trước trang trả lời (L02-7-02). Mạch đi theo trình tự: sơ đồ → bảng theo thẻ → trả lời câu hỏi trung tâm → tự kiểm tra → bài tập → tài liệu. Câu mở «Từ bảng:» ở L02-7-02 nhờ vậy trỏ đúng vào trang ngay trước. Nhận xét trước không đề xuất đổi thứ tự, nhưng đây là cải tiến tốt.

**Ngân sách trang.** Nhận xét trước ghi cả bài có 72 trang, đúng bằng trần. Mọi đề xuất dưới đây chỉ sửa trên các trang đang có, và cố giữ nguyên số âm tiết.

---

## Kể lại như sinh viên

*(Tôi đóng vai sinh viên học lần đầu, chỉ đọc ảnh và chữ trên bảy trang, và nhớ các mạch 1–6.)*

### 1. Ý đồ của phần này

- **Vấn đề:** phải mô tả tương tác thế nào để mỗi cách hành động có một giá trị xác định (L02-7-02, lặp câu hỏi ở L02-1-09).
- **Vì sao cần:** sơ đồ L02-7-01 ghi trên mỗi mũi tên một chỗ có thể hỏng:
  - lượt có thể không dừng;
  - quan sát có thể thiếu;
  - tổng có thể vô hạn;
  - lợi tức ngẫu nhiên;
  - thưởng có thể lệch.

  Mỗi ô sau lấp giới hạn của ô trước.
- **Đi từ đâu tới đâu:** sơ đồ dựng bốn thẻ điều kiện A–D. Bảng xếp năm kết quả theo thẻ. Trang trả lời gom A, B, C thành điều kiện đủ, tách D thành điều kiện «đo đúng», rồi nêu một giới hạn. Trang cuối cho bốn câu vận dụng.

Ý 1 kể lại trọn được từ L02-7-01 và L02-7-02.

### 2. Các «phương pháp» xuất hiện

Bài không có thuật toán. Tôi coi năm hàng của L02-7-03 là năm công cụ.

**(a) Biểu diễn Markov (hàng A)**
- *Ý tưởng:* giữ cả lịch sử, hoặc thấy đúng trạng thái, thì đủ để dự báo bước sau.
- *Cách làm:* chọn biểu diễn là lịch sử, hoặc là quan sát đầy đủ. Khi đó môi trường được mô tả bằng p.
- *Vì sao giải được vấn đề:* cùng biểu diễn thì cùng tương lai, nên giá trị gắn với biểu diễn không bị nước đôi.
- *Chỗ hở:* mối nối «quan sát đầy đủ → dùng p» **không rút ra được từ trang chiếu (L02-7-03)**. Ô công thức chỉ ghi «$O_t=S_t$: $p(s',r\mid s,a)$». Dấu hai chấm không nói p làm gì, cũng không nói vì sao Markov cho phép dùng p. Sinh viên phải nhớ L02-3-07.

**(b) Lợi tức: truy hồi và chặn (hàng B)**
- *Ý tưởng:* lợi tức bằng thưởng kế cộng γ lần lợi tức từ bước sau.
- *Cách làm:* bắt đầu từ $G_T=0$ rồi đi lùi. Mỗi bước nhân phần phía sau với γ rồi cộng thưởng của bước đó.
- *Vì sao giải được vấn đề:* thưởng bị chặn và γ < 1 thì tổng hữu hạn.
- *Khác (a):* (a) bàn về thông tin đủ để dự báo, (b) bàn về độ lớn của tổng.

**(c) Giá trị trạng thái và giá trị hành động (hàng B, C)**
- *Ý tưởng:* lấy trung bình lợi tức khi theo π. Với $q_\pi$ thì ấn định thêm hành động đầu.
- *Vì sao giải được vấn đề:* lợi tức ngẫu nhiên, lấy trung bình thì được một số. Số đó xác định khi π chọn theo trạng thái và có điều kiện B «dưới π».
- *Khác (b):* (b) là con số của một quỹ đạo, (c) là trung bình trên các quỹ đạo.

**(d) Cộng hằng số (hàng D)**
- *Ý tưởng:* cộng b vào mọi thưởng thì mọi giá trị dịch cùng một lượng, nên thứ tự giữ.
- *Điều kiện:* chỉ đúng khi lượt không kết thúc.
- *Đọc được:* lượng dịch không chứa π, nên thấy ngay thứ tự giữ.

**(e) Định hình theo thế năng (hàng D)**
- *Ý tưởng:* cộng thêm F = γΦ(s′) − Φ(s). «Tổng F co lại», nên mọi giá trị chỉ bị trừ Φ, và thứ tự giữ.
- *Khác (d):* lượng cộng phụ thuộc trạng thái, và vẫn đúng khi có kết thúc, với Φ = 0 lúc kết thúc.
- Nay đọc đúng chủ thể: cái co lại là tổng F, không phải thế năng.

**Giới hạn (L02-7-02, «Lưu ý:»).** Khi thưởng trung bình đổi theo bước, $v_\pi$ chưa cộng gọn được. Câu đã có chủ ngữ. Sinh viên nhớ L02-5-06 nên hiểu đây là giới hạn của *cách tính*, không phải của định nghĩa.

### 3. Các công thức chính (L02-7-03)

| Công thức | Kể lại bằng lời | Đọc được từ trang? |
|---|---|---|
| $X_t=H_t$; $O_t=S_t$: $p(s',r\mid s,a)$ | Biểu diễn là lịch sử; quan sát trùng trạng thái. p là xác suất của trạng thái kế và thưởng khi biết trạng thái và hành động | Nghĩa của p thì đọc được từ ký hiệu. **Vai trò của p** (dự báo từ trạng thái bằng dự báo từ cả lịch sử) **không rút ra được từ trang chiếu (L02-7-03)** |
| $G_t=R_{t+1}+\gamma G_{t+1}$, $G_T=0$ | Thưởng kế, cộng phần sau đã nhân γ; sau kết thúc lợi tức bằng 0 | Được |
| $\lvert G_t\rvert\le R_{\max}/(1-\gamma)$ | $R_{\max}$ là chặn của thưởng (cột giả thiết). Thừa số $1/(1-\gamma)$ là tổng trọng số $1+\gamma+\gamma^2+\cdots$ | **Thừa số $1/(1-\gamma)$ không rút ra được từ trang chiếu (L02-7-03)**; phải nhớ L02-1-02 hoặc L02-4-06 |
| $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$, $q_\pi(s,a)=\mathbb E_\pi[\cdots,A_t=a]$ | Trung bình lợi tức khi xuất phát ở s và theo π; $q_\pi$ ấn định thêm hành động đầu | Được |
| $R'=R+b\Rightarrow v'_\pi=v_\pi+\frac{b}{1-\gamma}$ | Thưởng mới bằng thưởng cũ cộng hằng số. Giá trị dịch một lượng không phụ thuộc π | Được, trừ thừa số $1/(1-\gamma)$ như hàng trên |
| $R'=R+F$, $F=\gamma\Phi(s')-\Phi(s)\Rightarrow v'_\pi=v_\pi-\Phi$ | Thưởng thêm bằng thế năng sau đã chiết khấu trừ thế năng trước. Tổng co lại còn −Φ, chung cho mọi π | Được |

**Ưu tiên sửa:** hai chỗ ở L02-7-03 (vai trò của p, thừa số $1/(1-\gamma)$). Cả hai sửa được chỉ bằng công thức, không thêm âm tiết (xem góp ý trang).

---

## Đối chiếu với nhận xét trước

| Đề xuất lần trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Thẻ B «chắc chắn dừng» → «kết thúc» | 7-01 | **Đã làm** | Tốt. Thẻ B và nét đứt «không tính cắt lượt» nay khớp nhau. Thẻ ghi «π: chắc chắn kết thúc», hai trang kia ghi «chắc kết thúc dưới π»: chỉ lệch chữ, không lệch nghĩa |
| Khung ô 6 bị cắt mép phải | 7-01 | **Đã làm** | Khung đã khép |
| Cập nhật văn bản thay thế của hình | 7-01 | **Làm một phần** | Phần thẻ B, thẻ D và nét đứt đã khớp ảnh. Phụ đề dưới ô 2, 4, 5, 6 vẫn là bản cũ («kết thúc, cắt lượt; tổng chiết khấu; trung bình lợi tức; đặc tả mục tiêu»). Alt chưa có hai khung nhóm «mô tả môi trường», «đo cách hành động» và nhãn «điều kiện →» |
| Dòng dẫn cho ba gạch đầu dòng | 7-02 | **Đã làm** («Từ bảng: đủ») | Đúng hướng, có trỏ về bảng. Chữ «đủ» hơi cụt (xem góp ý trang) |
| Gạch A trùng tên thẻ, bỏ «đèn báo: hai xác suất» | 7-02 | **Đã làm** | Hết chỗ không rút ra được của vòng trước |
| D: «thưởng đặc tả điều cần đạt» | 7-02 | **Đã làm** | Một tên ở cả ba trang |
| «Lưu ý:» có chủ ngữ $v_\pi$ | 7-02 | **Đã làm** | Câu nay đọc là giới hạn của cách tính |
| Huy hiệu A–D | 7-02 | **Đã làm** (chữ đậm) | Đủ để lần về thẻ. Chưa cùng kiểu huy hiệu tròn của 7-01 (tinh chỉnh) |
| Hàng 3 «dưới π» | 7-03 | **Đã làm** | Ba trang nay khớp |
| Hàng 5 «tổng F co lại» | 7-03 | **Đã làm** | Đúng chủ thể |
| Nối hàng với A–D | 7-03 | **Đã làm**, bằng chữ đầu hàng và tiêu đề «bảng theo thẻ A–D» | Tốt, không tốn chỗ |
| Hàng 1 «dùng p» → «dự báo theo p» | 7-03 | **Không làm; bỏ hẳn chữ «dùng»** | Nay ô chỉ còn dấu hai chấm. Vai trò của p càng khó đoán |
| «Dịch đều» / gọi tên $1/(1-\gamma)$ | 7-03 | Chưa làm | Có cách sửa không tốn âm tiết (xem góp ý trang) |
| Câu 4 gọi đủ «định hình theo thế năng» | 7-04 | **Đã làm** | Tốt |
| Câu 1 nâng thành «một khung / hai khung liền» | 7-04 | Chưa làm | Tùy chọn |
| Câu dẫn «Mỗi bài xếp vào mạch cuối cùng mà nó cần.» | 7-05 | **Đã làm** | Tốt |
| Cột «Mục» → «Mạch» | 7-05 | Chưa làm | Tinh chỉnh. Nay lệch với chữ «mạch» ở câu dẫn ngay trên |
| Bỏ dòng «Bài 03: …» | 7-06 | **Chưa làm (lần thứ năm)** | Vẫn trái quyết định NT-RL-17 |
| Ghi nơi công bố | 7-06 | Chưa làm | Tinh chỉnh |

**Tóm lại:** vòng này đã sửa gần hết các điểm nội dung:
- ba chỗ bất nhất chữ («dừng/kết thúc», «mục tiêu/điều cần đạt», «dưới π»);
- dòng dẫn và chủ ngữ ở L02-7-02;
- nối bảng với thẻ A–D.

Còn lại ba việc:
- ô công thức hàng A (càng sửa càng mất nghĩa);
- thừa số $1/(1-\gamma)$ chưa có tên;
- dòng «Bài 03».

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả | Trang |
|---|---|---|
| Bài không có thuật toán chính | **Đạt.** Bảng giữ ba cột `Kết quả \| Giả thiết không được bỏ \| Công thức`. Giới hạn nêu ở trang trả lời | 7-03, 7-02 |
| Mở đầu: bài toán, ví dụ chung xe đua, ứng dụng có nguồn | **Đạt.** Bài toán: 1-05. Xe đua: 1-06 (CS188). Tồn kho: 1-07 (Szepesvári 2010). Gymnasium 1.4.0: 1-08. Nguồn có ở 7-06 | 1-05 … 1-08 |
| Mạch khái niệm đi vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Đạt ở mạch 2–6.** Ví dụ mạch 5: 5-01 vấn đề → 5-04 ví dụ có số → 5-05 «Trực quan.» và định nghĩa → 5-06 … 5-10 vận dụng → 5-11 kiểm tra. Có hai chỗ phát biểu đứng trước ví dụ (4-06 trước 4-07; 6-07 trước 6-08). Cả hai có «Trực quan.» hoặc hình đi trước, nên không trừ | — |
| Mỗi mạch nội dung có «Câu hỏi:» | **Đạt:** 2-07; 3-04, 3-05, 3-10; 4-08; 5-11; 6-11. Tổng kết có 7-04 | — |
| Bài tập tổng hợp có «Lời giải:» cuối mạch nội dung cuối | **Đạt:** 02.21 ở 6-12 và 6-13. 7-05 ghi «(đã chữa)», khớp | — |
| $v_\pi$, $q_\pi$ tính không qua phương trình Bellman | **Đạt.** 5-04, 5-06, 5-08 cộng $\gamma^k$ nhân thưởng trung bình. 6-03 và 6-04 dùng $b/(1-\gamma)$. Truy hồi ở 4-06 là của lợi tức | — |
| Không nêu tên hay số hiệu bài sau | **Lệch.** «Bài 03: hệ thức giữa giá trị các trạng thái kề nhau.» nêu số hiệu bài sau và báo trước phương trình Bellman. Giới hạn cụ thể đã có ở «Lưu ý:» của 7-02 | 7-06 |
| Sơ đồ neo đầu và cuối trùng nhau | **Cần kiểm.** Mô tả hình 1-04 vẫn ghi ô 6 «Phần thưởng đúng ý» và các việc cũ. 7-01 ghi «Thiết kế phần thưởng», «sửa, giữ thứ tự» | 1-04, 7-01 |

---

## Góp ý từng trang

### L02-7-00
Đạt NT-RL-18: năm cụm từ khóa, không dòng dẫn. Không có góp ý.

### L02-7-01: sơ đồ của bài

**Điểm tốt:**
- Đây vẫn là trang mạnh nhất của mạch.
- Mũi tên mang giới hạn, phụ đề nói cách lấp.
- Hai khung nhóm trùng hai vế của câu hỏi.
- Thẻ A–D có màu trùng màu ký hiệu: γ xanh dương, π tím, thưởng cam.
- Nét đứt «không tính cắt lượt» nay khớp chữ «kết thúc» ở thẻ B.

**Tinh chỉnh:**
1. **Thẻ B:** «γ < 1, hoặc π: chắc chắn kết thúc» → «γ < 1, hoặc chắc kết thúc dưới π». Bằng số âm tiết, và trùng nguyên văn 7-02, 7-03.
2. **Phụ đề ô 6 «sửa, giữ thứ tự».** Mũi tên vào ô 6 ghi «thưởng có thể lệch». Vì vậy «sửa, giữ thứ tự» dễ đọc thành: phép sửa giữ thứ tự (cộng hằng số, thế năng) chữa được thưởng lệch. Điều này ngược với L02-6-10 lượt bấm 3, L02-6-13 lượt bấm 5 và đáp án câu 4 ở 7-04. Thẻ D ngay dưới đã nói đúng cách chữa, nên đây chỉ là tinh chỉnh. Có thể đổi thành «đặc tả; thêm giữ thứ tự», nếu viên thuốc đủ rộng.
3. **Văn bản thay thế:** cập nhật phụ đề ô 2, 4, 5, 6, thêm hai khung nhóm và nhãn «điều kiện».

### L02-7-03: bảng theo thẻ A–D

**Điểm tốt:**
- Tiêu đề và chữ đầu hàng nối bảng với thẻ.
- Hàng 3 có «dưới π». Hàng 5 có «tổng F co lại».
- Đứng trước 7-02 nên «Từ bảng:» có chỗ trỏ về.

**Còn sửa** (chỉ đổi công thức, không thêm chữ; theo cách đếm của tôi bảng đã sát trần nên tránh thêm âm tiết):
1. **Hàng A, cột Công thức:** «$O_t=S_t$: $p(s',r\mid s,a)$» → «$O_t=S_t$: $\Pr(\cdot\mid H_t,A_t)=p(\cdot\mid S_t,A_t)$».
   - Vẫn là một công thức nội dòng.
   - Ô nay nói chính kết quả: dự báo từ cả lịch sử bằng dự báo từ trạng thái qua p. Đó là lý do «Markov» ở cột Kết quả, và là nơi p xuất hiện.
   - Đây là chỗ đầu tiên cần sửa trong mục Kể lại.
2. **Hàng B, dòng chặn:** «$\lvert G_t\rvert\le R_{\max}/(1-\gamma)$» → «$\lvert G_t\rvert\le R_{\max}(1+\gamma+\gamma^2+\cdots)=R_{\max}/(1-\gamma)$».
   - Thừa số $1/(1-\gamma)$ có nghĩa ngay trên trang (tổng trọng số).
   - Thêm được một dòng chứng minh, không tốn âm tiết.
3. **Hàng D cộng hằng số:** viết tương tự «$v'_\pi=v_\pi+b(1+\gamma+\cdots)=v_\pi+\frac{b}{1-\gamma}$». Như vậy thấy ngay lượng dịch không chứa π, tức «dịch đều».
4. **Tùy chọn:** hàng 3 gắn nhãn «B, C». 7-02 lại đòi cả A. Mối nối là «π trên trạng thái» chỉ có nghĩa khi đã có trạng thái Markov. Đọc kèm 7-01 thì nối được, nên không trừ điểm.

### L02-7-02: vấn đề trung tâm

**Điểm tốt:**
- Ba điều kiện A, B, C có chữ cái trỏ về thẻ.
- D tách thành dòng «Đo đúng:», đúng vì D bàn về đo đúng chứ không bàn về xác định.
- Giới hạn có chủ ngữ $v_\pi$.
- Câu trả lời định tính, đủ điều kiện, khớp câu hỏi mở đầu.

**Tinh chỉnh** (theo cách đếm của tôi trang đang ở khoảng 60 âm tiết, đúng trần; mọi đổi chữ phải bù):
1. «Từ bảng: đủ» → «Từ bảng, xác định khi:» (+2). Bù bằng cách đổi Lưu ý thành «Lưu ý: thưởng trung bình đổi theo bước: $v_\pi$ chưa cộng gọn» (−1) và bỏ «chắc» ở gạch B thì không được, vì «chắc» là nội dung. Nếu không bù đủ thì giữ «đủ». Sinh viên vẫn tự điền được «đủ để có giá trị xác định».
2. Đổi chữ đậm A, B, C, D thành huy hiệu tròn cùng màu và kiểu với 7-01. Không tốn âm tiết.
3. Câu hỏi đã rút gọn so với L02-1-09 («Một tương tác cần được mô tả … có một giá trị …»). Nghĩa giữ nguyên. Nếu muốn trùng nguyên văn thì cần thêm 4 âm tiết, nên chỉ làm khi còn chỗ.

### L02-7-04: câu hỏi tự kiểm tra

Mỗi câu kiểm một điều kiện hay một phân biệt, trong tình huống mới:
- câu 1 kiểm A;
- câu 2 kiểm B cùng với phân biệt cắt lượt và kết thúc (nét đứt ở 7-01);
- câu 3 kiểm $q_\pi$ với $v_\pi$, và dự đoán với điều khiển;
- câu 4 kiểm D và giới hạn của định hình.

Câu 4 nay gọi đủ thuật ngữ. Sinh viên trả lời được cả bốn câu từ 7-01 và 7-03.

**Tùy chọn:** câu 1 thành «Bóng bay: một khung hình, hai khung liền: Markov không?» Câu này đối lập với 3-06 (cửa sổ trên đèn báo không cứu được). Sinh viên phải phân biệt *khi nào* cửa sổ đủ.

### L02-7-05: bài tập về nhà

Tiêu đề cột «Mục» → «Mạch», cho khớp câu dẫn vừa sửa.

### L02-7-06: tài liệu tham khảo

- **Bỏ dòng «Bài 03: hệ thức giữa giá trị các trạng thái kề nhau.»** Giới hạn cụ thể đã nằm ở «Lưu ý:» của 7-02.
- Tinh chỉnh: ghi nơi công bố (ICML 1999; blog OpenAI 2016).

---

## Điểm trừ theo tiêu chí

1. **Mạch dẫn dắt.** L02-7-06 nêu «Bài 03» và báo trước phương trình Bellman, trái NT-RL-17. Đây là lần thứ năm còn dòng này. *Sửa:* bỏ dòng.
2. **Liên kết ví dụ–toán.**
   - L02-7-03, hàng A: p đứng sau dấu hai chấm, không nói vai trò.
   - Hàng B và hàng D cộng hằng số: $1/(1-\gamma)$ không có nghĩa trên trang.
   - *Sửa:* công thức (1), (2), (3) ở góp ý 7-03.
3. **Ý đồ của mạch.** Mục Kể lại còn hai chỗ «không rút ra được từ trang chiếu» ở L02-7-03 (như mục 2). Ý 1 và ý 2 đã trọn. *Sửa:* như mục 2.
4. **Cân bằng trực giác–chứng minh.** L02-7-03: hàng A và hàng B chưa có ý tưởng chứng minh hay dòng chứng minh trên trang. Hàng 5 có «tổng F co lại». Hàng 4 có công thức cho thấy lượng dịch không chứa π. *Sửa:* (1) và (2) ở góp ý 7-03 đưa luôn lý do vào ô công thức.
5. **Trả lời câu hỏi trung tâm, Bảng phương pháp, Câu hỏi tự kiểm tra:** chỉ còn tinh chỉnh («đủ» → «xác định khi», huy hiệu tròn, phụ đề ô 6 ở 7-01, câu 1 tùy chọn).

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật. Ba điều cần xác nhận:
1. **L02-7-06:** dòng «Bài 03: …» (chữ màu liên kết) có do khuôn trang sinh tự động không? Nếu có, khuôn đang trái quyết định «không nêu tên hay số hiệu bài sau» ở mọi bài. Cần sửa khuôn, hoặc ghi ngoại lệ thành luật.
2. **L02-1-04:** ảnh sơ đồ mở đầu đã đổi ô 6 thành «Thiết kế phần thưởng» và các phụ đề mới chưa? Mô tả hình còn ghi «Phần thưởng đúng ý». Sơ đồ neo cần trùng nhau ở hai đầu bài.
3. **L02-7-02 và L02-7-04:** hộp và nhãn «Câu hỏi:» có tính vào số âm tiết không? Theo cách đếm của tôi, hai trang đang ở khoảng 60–63. Cần kiểm `deck_lint.py` trước khi thêm chữ.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại trọn được từ L02-7-01 và L02-7-02, nhưng ý 3 còn hai chỗ không rút ra được từ trang ở L02-7-03 (vai trò của p, thừa số 1/(1−γ)). |
| Trả lời câu hỏi trung tâm | 9 | Mốc 9: trả lời định tính, đủ điều kiện A–C có chữ cái trỏ về thẻ, D tách thành «đo đúng», giới hạn có chủ ngữ $v_\pi$; chỉ còn tinh chỉnh chữ «đủ». |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: thứ tự mới sơ đồ → bảng → trả lời → kiểm tra liền mạch, nhưng L02-7-06 vẫn nêu «Bài 03», trái NT-RL-17. |
| Bảng phương pháp và giới hạn | 9 | Mốc 9: năm hàng đủ kết quả, giả thiết, công thức, gắn thẻ A–D, khớp «dưới π» với hai trang kia; giới hạn nằm ở 7-02 theo quyết định đã chốt. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi ký hiệu có nghĩa, trừ vai trò của p ở hàng A (chữ «dùng» bị bỏ hẳn) và thừa số 1/(1−γ) chưa có tên. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: sơ đồ cho trực giác từng ô, hàng 5 có «tổng F co lại», hàng 4 thấy được lý do qua công thức; hàng A và hàng B chưa có dòng lý do. |
| Câu hỏi tự kiểm tra | 9 | Mốc 9: bốn câu vận dụng, mỗi câu kiểm một điều kiện A–D hay một phân biệt; câu 4 đã gọi đủ thuật ngữ, chỉ còn câu 1 có thể sắc hơn. |
