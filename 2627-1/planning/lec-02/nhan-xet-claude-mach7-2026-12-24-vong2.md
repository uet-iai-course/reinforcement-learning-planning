# Nhận xét của Claude CLI (thay Codex): mạch 7 "Tổng kết", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `7b542db` cộng thay đổi chưa commit; 7 trang (L02-7-00, L02-7-01, L02-7-02, L02-7-03, L02-7-04, L02-7-05, L02-7-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach7-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,0; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 7,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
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
# Nhận xét mạch 7 «Tổng kết», Bài 02 (bản sau chỉnh sửa, L02-7-00 … L02-7-06)

Tôi đọc theo ảnh. Mô tả hình của L02-7-01 trong `mach.md` đã cũ so với ảnh. Mô tả ghi phụ đề ô là «kết thúc, cắt lượt», «tổng chiết khấu», «trung bình lợi tức», nhưng ảnh ghi «ghi từng bước», «tổng hữu hạn», «lấy kỳ vọng». Nếu mô tả này là văn bản thay thế (alt) của hình trong HTML thì cần cập nhật cho khớp hình.

---

## Kể lại như sinh viên

*(Sinh viên học lần đầu, chỉ đọc ảnh và chữ trên bảy trang, nhớ các mạch 1–6.)*

### 1. Ý đồ của phần này

Bài hỏi: phải mô tả một tương tác thế nào để mỗi cách hành động có một giá trị xác định. Mạch này vẽ lại chuỗi sáu ô đánh số 1–6: Bài toán, Mẫu chuyển, Tính Markov, Lợi tức, Giá trị, Phần thưởng. Mỗi ô sau lấp giới hạn ghi trên mũi tên trước nó: có thể không dừng thì ghi từng bước; quan sát thiếu thì cần biểu diễn đủ để dự báo; tổng có thể vô hạn thì dùng tổng hữu hạn; lợi tức ngẫu nhiên thì lấy kỳ vọng; thưởng có thể lệch thì đặc tả mục tiêu (L02-7-01). Từ chuỗi đó, mạch rút ra bốn điều kiện A–D, trả lời câu hỏi trung tâm (L02-7-02), gom năm kết quả kèm giả thiết vào bảng (L02-7-03) và kết thúc bằng câu hỏi tự kiểm tra.

Phần này kể lại được gần đủ từ L02-7-01. Còn hai chỗ hở:
- **Không rút ra được từ trang chiếu (L02-7-01, L02-7-02, L02-7-03):** «chính sách cố định» là gì. Mạch 5 đặt tên là «chính sách trên trạng thái» (L02-5-02). Sinh viên dễ hiểu «cố định» là «tất định», như π₁, rồi kết luận sai rằng chính sách ngẫu nhiên (0,7 / 0,3) không có giá trị.
- **Không rút ra được từ trang chiếu (L02-7-01):** ô 2 «Mẫu chuyển» không gắn với điều kiện nào. Vì thế không thấy rằng «luôn kết thúc» ở thẻ B chỉ tính kết thúc thật, không tính cắt lượt. Câu 2 của L02-7-04 lại cần đúng phân biệt này.

### 2. Các «phương pháp» xuất hiện

Bài không có thuật toán. Tôi coi năm hàng của L02-7-03 là năm công cụ.

**(a) Tính Markov của quan sát**
- **Ý tưởng:** tác tử thấy đúng trạng thái thì quan sát đủ để dự báo.
- **Cách làm:** so quan sát với trạng thái; nếu trùng thì quan sát có tính Markov.
- **Vì sao giải được vấn đề:** điều kiện A cần biểu diễn đủ để dự báo.
- **Không rút ra được từ trang chiếu (L02-7-03):**
  - thẻ A ghi «biểu diễn Markov», nhưng hàng 1 chỉ có quan sát đầy đủ; phương án «giữ cả lịch sử» (L02-3-03 (a)) không có;
  - tính Markov dùng để làm gì: môi trường được mô tả bằng hàm động lực p, thành MDP hữu hạn (mục tiêu 2 ở L02-1-03);
  - cột «Công thức» chép lại giả thiết O_t = S_t, nên hàng này không có kết quả nào để mang đi dùng.

**(b) Lợi tức: truy hồi và chặn**
- **Ý tưởng:** lợi tức bằng thưởng kế cộng γ lần lợi tức từ bước sau.
- **Cách làm:** bắt đầu từ G_T = 0 ở cuối lượt (nay đã có trên trang), đi lùi; mỗi bước nhân lợi tức phía sau với γ rồi cộng thưởng của bước đó.
- **Vì sao giải được vấn đề:** thưởng bị chặn và γ < 1 thì lợi tức bị chặn, nên tổng hữu hạn.
- **Khác (a) ở đâu:** (a) bàn về thông tin để dự báo, (b) bàn về tổng phần thưởng.

**(c) Giá trị trạng thái và giá trị hành động**
- **Ý tưởng:** lấy trung bình lợi tức khi theo π, xuất phát từ s. Với q_π, hành động đầu được ấn định.
- **Vì sao giải được vấn đề:** lợi tức ngẫu nhiên, trung bình cho một số duy nhất.
- **Khác (b) ở đâu:** (b) là con số của một quỹ đạo, (c) là trung bình trên mọi quỹ đạo.
- **Không rút ra được từ trang chiếu (L02-7-03):** ý «làm a một lần, rồi theo π» chỉ ngầm trong ký hiệu E_π. Phép so q_π(s,a) với v_π(s), mà câu 3 của L02-7-04 cần, không có trên trang nào của mạch.

**(d) Cộng hằng số**
- **Ý tưởng:** cộng b vào mỗi phần thưởng thì mọi giá trị dịch cùng một lượng b/(1−γ), nên thứ tự các chính sách giữ nguyên.
- Tiêu đề cột «Giả thiết không được bỏ» đã đủ báo rằng khi lượt kết thúc được thì kết quả có thể sai. Đọc được.

**(e) Định hình theo thế năng Φ**
- **Ý tưởng:** gán mỗi trạng thái một thế năng Φ, bằng 0 khi kết thúc; mỗi bước cộng thêm F = γΦ(s′) − Φ(s).
- **Vì sao giữ thứ tự:** tổng các F co lại, mọi giá trị chỉ bị trừ Φ, lượng này chung cho mọi chính sách.
- **Khác (d) ở đâu:** lượng cộng phụ thuộc trạng thái, và vẫn đúng khi có kết thúc.
- Kể lại được nhờ cụm «Thế năng Φ: tổng co lại» mới thêm.

### 3. Các công thức chính (L02-7-03)

- **O_t = S_t:** quan sát trùng trạng thái. Đọc được, nhưng đây là giả thiết chứ không phải kết quả (xem 2a).
- **G_t = R_{t+1} + γG_{t+1}, G_T = 0:**
  - G_t là lợi tức từ bước t;
  - R_{t+1} là thưởng kế;
  - γ là trọng số cho phần phía sau;
  - G_T = 0 là điểm bắt đầu tính lùi.

  Đọc được.
- **|G_t| ≤ R_max/(1−γ):** đọc được rằng lợi tức bị chặn. R_max đoán được là cận của thưởng, nhờ ô «thưởng bị chặn» bên cạnh, nhưng ký hiệu chưa được gắn với chữ. Lý do có thừa số 1/(1−γ) (tổng trọng số 1 + γ + γ² + …) không có trên trang. Sinh viên còn nhớ L02-1-02 hoặc L02-4-06 thì nối được.
- **v_π(s) = E_π[G_t | S_t = s]:** trung bình lợi tức khi bắt đầu ở s và theo π. Đọc được.
- **q_π(s,a) = E_π[G_t | S_t = s, A_t = a]:** như v_π nhưng ấn định hành động đầu. Phần «rồi theo π» chỉ ngầm.
- **R′ = R + b ⇒ v′_π = v_π + b/(1−γ):** b là lượng cộng thêm; dấu phẩy trên chỉ đại lượng tính với thưởng mới. Đọc được.
- **R′ = R + F, F = γΦ(s′) − Φ(s) ⇒ v′_π = v_π − Φ:**
  - Φ là thế năng;
  - F là phần thưởng thêm, γΦ(s′) là thế năng sau đã chiết khấu, Φ(s) là thế năng trước;
  - −Φ là phần chung cho mọi chính sách.

  Đọc được.

**Ưu tiên sửa:**
1. «Chính sách cố định» trên ba trang L02-7-01, L02-7-02, L02-7-03.
2. Hàng 1 của bảng: kết quả của tính Markov và hàm động lực (L02-7-03).
3. Nối mẫu chuyển (kết thúc hay cắt lượt) với thẻ B (L02-7-01, L02-7-03).

---

## Đối chiếu với nhận xét trước

| Đề xuất lần trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Ghi số mạch 1–6 lên từng ô | 7-01 | **Đã làm** | Tốt. Khớp số mạch ở L02-7-05 |
| Phụ đề ô ghi cách vá giới hạn, như L02-1-04 | 7-01 | **Đã làm** | Tốt. «đặc tả mục tiêu» ở ô 6 còn hay hơn bản mở đầu |
| Gắn chữ A–D lên bốn thẻ điều kiện | 7-01 | **Đã làm** | Tốt. Có thêm nhãn «điều kiện →» và màu khớp ký hiệu |
| Thẻ C đổi thành «π theo trạng thái» | 7-01, 7-02, 7-03 | **Chưa làm** | Vẫn ghi «chính sách cố định» ở cả ba trang |
| Thẻ D dùng thuật ngữ đặc tả | 7-01, 7-02 | **Chưa làm** | Vẫn ghi «thưởng đúng ý», lặp lại tên ô 6 |
| Nét đứt từ Mẫu chuyển tới thẻ B | 7-01 | **Chưa làm** | Ô 2 vẫn không có điều kiện |
| Biểu tượng xe đua định tính dưới ô | 7-01 | Chưa làm | Chỉ là tinh chỉnh, không trừ điểm |
| Điều kiện ở L02-7-02 đổi từ «lợi tức hữu hạn» thành «γ < 1 hoặc luôn kết thúc» | 7-02 | **Đã làm** | Tốt. Thẻ B, câu trả lời và hàng 3 nay viết cùng một cách |
| Hình thẻ A–D có ngoặc, cùng dòng «Kết luận:» ở L02-7-02 | 7-02 | Chưa làm | Trang vẫn chỉ có chữ và không trỏ về thẻ A–D |
| Giới hạn cụ thể ở L02-7-02 | 7-02 | **Làm một phần** | Có câu «Chính sách bất kỳ chưa có cách tính.», nhưng câu này quá mạnh (xem dưới) |
| Thêm G_T = 0 vào hàng 2 | 7-03 | **Đã làm** | Tốt |
| Hàng 3 thêm «γ < 1 hoặc luôn kết thúc» | 7-03 | **Đã làm** | Tốt |
| Hàng 5 ghi «Thế năng Φ: tổng co lại» | 7-03 | **Đã làm** | Tốt. Một cụm vừa đặt tên Φ, vừa nêu ý tưởng chứng minh |
| Hàng 1: lịch sử, giả thiết hữu hạn, hàm động lực | 7-03 | **Chưa làm** | Chỗ hở lớn nhất còn lại của bảng |
| R_max có nghĩa trên trang | 7-03 | Chưa làm | Nhẹ, đoán được |
| Hàng 4 nêu hậu quả khi có kết thúc | 7-03 | Chưa làm | Tôi rút lại đề xuất này: tiêu đề cột đã đủ báo |
| Vạch màu bên trái mỗi hàng, trùng màu thẻ A–D | 7-03 | Chưa làm | Nên làm: không tốn âm tiết |
| Câu 1 nêu «hướng bóng» | 7-04 | **Đã làm** | Đủ bối cảnh |
| Câu 3 hỏi thêm «dự đoán hay điều khiển» | 7-04 | Chưa làm | Câu 3 vẫn gần câu nhắc lại |
| Câu 4 kiểm cộng hằng số hoặc định hình | 7-04 | Chưa làm | Hàng 4 và hàng 5 vẫn chưa có câu nào kiểm |
| Thêm dòng «02.1–02.8: trong ghi chú» | 7-05 | **Đã làm** | Tốt |
| Đổi «Mục» thành «Mạch», viết lại câu dẫn | 7-05 | Chưa làm | Tinh chỉnh |
| Bỏ dòng «Bài 03: …» | 7-06 | **Chưa làm** | Vẫn trái quyết định NT-RL-17 |

Tóm lại, sơ đồ L02-7-01 được sửa tốt nhất: nay nó đúng là sơ đồ neo của bài, và lý do của từng ô đọc được. Bảng và trang trả lời được sửa một phần. Hai lỗi về luật và thuật ngữ còn nguyên: «chính sách cố định» và dòng «Bài 03».

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả | Trang |
|---|---|---|
| Bài không có thuật toán chính | Đạt. Bảng giữ ba cột `Kết quả \| Giả thiết không được bỏ \| Công thức`; giới hạn nêu ở trang trả lời | 7-02, 7-03 |
| Mở đầu: bài toán, ví dụ chung xe đua, ứng dụng có nguồn | Đạt: tồn kho (Szepesvári 2010), Gymnasium 1.4.0; nguồn có trên trang tài liệu | 1-05 … 1-08, 7-06 |
| Mạch khái niệm đi theo vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Đạt ở mạch 2–6. Ở L02-4-06, mệnh đề đứng trước ví dụ 4-07, nhưng trang đã có dòng «Trực quan.» với số của xe đua, nên chấp nhận được | — |
| Mỗi mạch nội dung có một «Câu hỏi:» | Đạt: 1-10, 2-07, 3-10, 4-08, 5-11, 6-11; Tổng kết có 7-04 | — |
| Bài tập tổng hợp có «Lời giải:» cuối mạch nội dung cuối | Đạt: 02.21 ở 6-12/6-13; L02-7-05 ghi «(đã chữa)» khớp | — |
| v_π, q_π tính không qua phương trình Bellman | Đạt: 5-04, 5-06, 5-08 tính theo tổng kỳ vọng từng bước | — |
| Không nêu tên hay số hiệu bài sau | **Lệch:** «Bài 03: hệ thức giữa giá trị các trạng thái kề nhau.» Dòng này còn gợi trước phương trình Bellman | 7-06 |
| Sơ đồ neo của Tổng kết trùng sơ đồ mở đầu | Đạt sau khi sửa. Chỉ còn ô 6: «đặc tả mục tiêu» ở đây, «thưởng đúng ý» ở L02-1-04 | 7-01 |

---

## Góp ý từng trang (những gì còn cần sửa)

### L02-7-00
Đạt NT-RL-18. Không có góp ý cần làm.

### L02-7-01: sơ đồ của bài
**Điểm tốt:**
- Đánh số ô theo mạch.
- Phụ đề ô ghi cách lấp giới hạn.
- Có hàng điều kiện A–D, màu khớp ký hiệu (γ xanh dương, π tím, thưởng cam).

Sinh viên đọc được lý do của từng ô mà không cần người giảng.

**Còn sửa, chỉ sửa nhãn, không thêm chữ ngoài hình:**
1. Thẻ C đổi thành «chính sách trên trạng thái» (5 âm tiết, nên không tính vào số đếm), đúng tên định nghĩa ở L02-5-02.
2. Thẻ D đổi thành «thưởng đặc tả mục tiêu» (5 âm tiết). Để thẻ không lặp tên ô, đổi tên ô 6 thành «Thiết kế phần thưởng», trùng tên mạch ở L02-7-05. Nên đồng bộ ô 6 của L02-1-04 theo.
3. Kẻ một nét đứt mảnh từ đáy ô 2 «Mẫu chuyển» tới thẻ B, nhãn «kết thúc thật, không cắt lượt» (6 âm tiết, tính vào số đếm) hoặc gọn hơn «không tính cắt lượt» (4 âm tiết). Khi đó cả năm ô sau ô 1 đều góp vào một điều kiện, và câu 2 ở L02-7-04 có chỗ tựa.
4. Cập nhật văn bản thay thế của hình theo nhãn mới.

### L02-7-02: vấn đề trung tâm
**Điểm tốt:**
- Ba điều kiện trong dòng 1 nay đúng là điều kiện và trùng thẻ A, B, C.
- Câu trả lời định tính, khớp hộp câu hỏi của L02-1-09.

**Còn vấp:**
1. «Chính sách cố định»: như trên.
2. «Thưởng đúng ý» vẫn là khẩu ngữ. Thuật ngữ đã dạy ở L02-6-02 là «phần thưởng đặc tả điều cần đạt».
3. «Chính sách bất kỳ chưa có cách tính.» quá mạnh. Định nghĩa v_π vẫn cho cách tính, và L02-5-06 đã nói «luôn nhanh: cộng từng bước». Sinh viên sẽ thấy câu này mâu thuẫn với điều vừa học. Giới hạn thật là: chỉ cộng gọn được khi thưởng trung bình không đổi.
4. Trang chỉ có chữ và không trỏ về thẻ A–D vừa thấy, nên mất cơ hội nối hình với câu trả lời.

**Đề xuất:** không thêm trang, giữ trần 60.
- Dưới hộp câu hỏi, chép hàng bốn thẻ A–D của L02-7-01, cùng màu và cùng nhãn mới. Một ngoặc ôm A, B, C, nhãn «giá trị xác định»; một ngoặc dưới D, nhãn «đo đúng mục tiêu». Mọi nhãn ≤ 5 âm tiết, không tính vào số đếm.
- Thay ba dòng chữ bằng hai dòng:
  - «Kết luận: đủ A, B, C thì mỗi chính sách có một giá trị; thêm D thì giá trị đo đúng mục tiêu.»
  - «Lưu ý: chính sách tổng quát chưa tính tay gọn được, như luôn nhanh phải cộng từng bước.»
- Tổng khoảng 55 âm tiết. Cần kiểm lại bằng `deck_lint.py`.
- Nếu muốn giữ trang chỉ có chữ, cách sửa tối thiểu là thay đúng ba cụm ở mục «Còn vấp» và kiểm trần.

### L02-7-03: bảng tổng kết
**Điểm tốt:** G_T = 0, điều kiện B ở hàng 3 và cụm «tổng co lại» ở hàng 5 làm bảng đọc được.

**Còn vấp:**
1. **Hàng 1** lấy giả thiết làm công thức. Kết quả về lịch sử và hệ quả của tính Markov (hàm động lực, MDP hữu hạn) không có. Mục tiêu 2 ở L02-1-03 vì thế không có hàng nào trên bảng.
2. Không hàng nào chứa phân biệt kết thúc / cắt lượt (mục tiêu 1), trong khi câu 2 của L02-7-04 đòi «nêu kết quả đã dùng».
3. «Chính sách cố định» ở hàng 3.

**Đề xuất:** sửa chữ trong ô, không thêm hàng.
- **Hàng 1:**
  - Kết quả: «Lịch sử, quan sát đầy đủ: Markov»;
  - Giả thiết: «tập quan sát, thưởng hữu hạn»;
  - Công thức: «$X_t=H_t$; $O_t=S_t$ ⇒ đủ $p(s',r\mid s,a)$».
- **Hàng 3:**
  - Giả thiết: «chính sách trên trạng thái; γ < 1 hoặc luôn kết thúc (cắt lượt không tính)».
- **Hàng 2:** ghi «thưởng bị chặn bởi $R_{\max}$» để ký hiệu có nghĩa ngay trên trang.
- **Vạch màu bên trái mỗi hàng:** A cho hàng 1; B cho hàng 2; B và C cho hàng 3; D cho hàng 4 và 5. Sinh viên lần được từ thẻ tới hàng tới công thức mà không tốn âm tiết.
- Bảng đã dày. Cần kiểm `deck_lint.py`; nếu vượt trần, bỏ «và hữu hạn» ở hàng 3, vì «xác định» là ý trả lời câu hỏi trung tâm.

### L02-7-04: câu hỏi tự kiểm tra
**Điểm tốt:**
- Câu 1, 2, 4 đặt vào tình huống mới.
- Câu 2 kiểm đúng hai phân biệt khó: cắt lượt / kết thúc và giới hạn của γ = 1.

**Còn vấp:**
1. Câu 3 gần câu nhắc lại.
2. Hàng 4 và hàng 5 của bảng chưa có câu nào kiểm.

**Đề xuất:** giữ bốn mục.
- Câu 3: «Đổi hành động đầu có lợi không: so $q_\pi$ với gì; đây là dự đoán hay điều khiển?»
- Câu 4: «Điều hòa được thưởng mỗi lần bật máy, cần phòng mát đều: nó học gì; cộng hằng số hay định hình theo thế năng có sửa được không?»

  Đáp án: không, vì cả hai giữ thứ tự; phải sửa đặc tả. Câu này kiểm đúng hàng 4–5 và thẻ D.
- Bù âm tiết bằng cách rút lời dẫn còn «Câu hỏi: nêu kết quả đã dùng.». Kiểm lại trần 60.
- Tùy chọn: một lượt bấm sau mỗi câu hiện chữ thẻ hoặc hàng tương ứng, ví dụ «A», «B, hàng 3», «hàng 3», «D, hàng 4–5», để sinh viên tự đối chiếu.

### L02-7-05: bài tập về nhà
- Đổi tiêu đề cột «Mục» thành «Mạch».
- Câu dẫn đề xuất: «Mỗi bài xếp vào mạch cuối cùng mà nó cần.»

### L02-7-06: tài liệu tham khảo
- Bỏ dòng «Bài 03: hệ thức giữa giá trị các trạng thái kề nhau.» Giới hạn cụ thể đã nằm ở «Lưu ý:» của L02-7-02.
- Tinh chỉnh: ghi nơi công bố, ICML 1999 cho Ng và cộng sự, blog OpenAI 2016 cho Clark và Amodei.

---

## Điểm trừ theo tiêu chí

1. **Mạch dẫn dắt**
   - **L02-7-06:** nêu số hiệu «Bài 03», trái quyết định NT-RL-17, dù lần trước đã yêu cầu bỏ. *Sửa:* bỏ dòng này.
   - **L02-7-02:** không trỏ về thẻ A–D vừa dựng ở L02-7-01, nên hình và câu trả lời rời nhau. *Sửa:* thêm hàng thẻ có ngoặc như đề xuất.
2. **Trả lời câu hỏi trung tâm**
   - **L02-7-02:** «chính sách cố định» không phải tên đã định nghĩa và dễ hiểu sai thành «tất định».
   - **L02-7-02:** «thưởng đúng ý» thay cho thuật ngữ đã dạy.
   - **L02-7-02:** câu giới hạn «chưa có cách tính» quá mạnh, mâu thuẫn với L02-5-06.
   - *Sửa:* thay ba cụm, thêm dòng «Kết luận:».
3. **Bảng phương pháp và giới hạn**
   - **L02-7-03:** hàng 1 không nêu kết quả (lịch sử, hàm động lực, MDP hữu hạn).
   - **L02-7-03:** phân biệt kết thúc / cắt lượt của mạch 2 không có trên bảng.
   - *Sửa:* viết lại hàng 1 và giả thiết của hàng 3 như đề xuất.
4. **Liên kết ví dụ–toán**
   - **L02-7-03:** R_max chưa gắn với chữ; phần «rồi theo π» của q_π chỉ ngầm.
   - *Sửa:* ghi «bị chặn bởi $R_{\max}$». Câu 3 mới ở L02-7-04 làm rõ vai trò của q_π.
5. **Cân bằng trực giác–chứng minh**
   - **L02-7-03:** hàng 1 và hàng 2 chưa có cụm lý do như «tổng co lại» của hàng 5.
   - *Sửa:* nếu còn chỗ, ghi ở hàng 2 «tổng trọng số 1/(1−γ)», ở hàng 1 «cùng nút, cùng cạnh ra».
6. **Câu hỏi tự kiểm tra**
   - **L02-7-04:** câu 3 gần câu nhắc lại; không câu nào kiểm cộng hằng số hay định hình.
   - *Sửa:* viết lại câu 3 và câu 4 như đề xuất.
7. **Ý đồ của mạch**
   - **L02-7-01:** thẻ C mang tên chưa định nghĩa; ô 2 không gắn với điều kiện nào.
   - *Sửa:* đổi nhãn thẻ C, kẻ nét đứt từ ô 2 tới thẻ B.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật. Ba điều cần tác giả xác nhận:
1. **L02-7-01, L02-1-04:** có đồng bộ ô 6 của sơ đồ mở đầu theo bản Tổng kết, «đặc tả mục tiêu» hoặc «Thiết kế phần thưởng», để sơ đồ neo trùng hoàn toàn không?
2. **Cả bài:** «luôn kết thúc» (L02-5-05, L02-7-01, L02-7-02, L02-7-03) có nên thay bằng thuật ngữ đã định nghĩa «nhiệm vụ theo lượt» (L02-2-06) không? Định nghĩa đòi kết thúc dưới mọi chính sách, còn điều kiện cho v_π chỉ cần kết thúc dưới π. Nếu giữ «luôn kết thúc» thì nên hiểu là «dưới π».
3. **L02-7-01:** văn bản mô tả hình trong HTML, như `mach.md` cho thấy, còn ghi phụ đề cũ. Có cần cập nhật cùng đợt không?

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: sơ đồ L02-7-01 nay kể được lý do của từng ô, nhưng «chính sách cố định» và vai trò của ô Mẫu chuyển vẫn cần kiến thức ngoài trang. |
| Trả lời câu hỏi trung tâm | 8 | Mốc 8: trả lời định tính, đủ điều kiện và khớp câu hỏi mở đầu, nhưng ở L02-7-02 có hai cụm không đúng thuật ngữ và câu giới hạn quá mạnh. |
| Mạch dẫn dắt | 8 | Mốc 8: sơ đồ neo đã trùng mở đầu và điều kiện B thống nhất trên ba trang, nhưng L02-7-06 vẫn nêu «Bài 03», trái quyết định NT-RL-17. |
| Bảng phương pháp và giới hạn | 7,5 | Giữa mốc 7 và 8: các hàng 2–5 đã đủ, nhưng hàng 1 chỉ chép giả thiết, thiếu kết quả về hàm động lực, và bảng không có phân biệt kết thúc / cắt lượt. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: Φ, F, G_T = 0 nay có nghĩa trên trang; chỉ còn R_max chưa gắn với chữ và «rồi theo π» của q_π còn ngầm. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: sơ đồ cho trực giác, hàng 5 có ý tưởng chứng minh «tổng co lại», nhưng hàng 1 và hàng 2 chưa có cụm lý do. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu khái niệm và câu vận dụng, mỗi câu kiểm một phân biệt, nhưng câu 3 gần câu nhắc lại và chưa câu nào kiểm cộng hằng số hay định hình. |
