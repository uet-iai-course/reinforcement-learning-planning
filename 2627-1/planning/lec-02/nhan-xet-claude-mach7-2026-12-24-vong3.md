# Nhận xét của Claude CLI (thay Codex): mạch 7 "Tổng kết", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `2b3f2ef`; 7 trang (L02-7-00, L02-7-01, L02-7-02, L02-7-03, L02-7-04, L02-7-05, L02-7-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach7-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,21).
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
Đã đọc xong 7 ảnh trang, `mach.md`, `cac-mach-khac.md` và nhận xét trước. Báo cáo ở dưới.

# Nhận xét mạch 7 «Tổng kết», Bài 02 (vòng 3, L02-7-00 … L02-7-06)

Tôi đọc theo ảnh. Mô tả hình của L02-7-01 trong `mach.md` đã cũ. Mô tả vẫn ghi phụ đề cũ («kết thúc, cắt lượt», «tổng chiết khấu», «trung bình lợi tức») và nhãn cũ («chính sách cố định», «thưởng đúng ý», «luôn kết thúc»). Mô tả cũng không có nét đứt «không tính cắt lượt» và hai khung nhóm «mô tả môi trường», «đo cách hành động». Nếu đây là văn bản thay thế (alt) của hình thì cần cập nhật theo ảnh.

Cả bài hiện có 72 trang (mạch 1 có 10, mạch 2 có 8, mạch 3 có 12, mạch 4 có 9, mạch 5 có 12, mạch 6 có 14, mạch 7 có 7), đúng bằng trần. Vì vậy mọi đề xuất dưới đây chỉ sửa trên các trang đang có.

---

## Kể lại như sinh viên

*(Sinh viên học lần đầu, chỉ đọc ảnh và chữ trên bảy trang, nhớ các mạch 1–6.)*

### 1. Ý đồ của phần này

- **Câu hỏi của bài:** phải mô tả một tương tác thế nào để mỗi cách hành động có một giá trị xác định.
- **Sơ đồ (L02-7-01):** vẽ lại sáu ô đánh số theo mạch, chia thành bốn khối.
  - Ô 1 «Bài toán».
  - Khối «mô tả môi trường» gồm ô 2 «Mẫu chuyển» và ô 3 «Tính Markov».
  - Khối «đo cách hành động» gồm ô 4 «Lợi tức» và ô 5 «Giá trị».
  - Ô 6 «Thiết kế phần thưởng».
- **Mũi tên giữa các ô:** mỗi mũi tên ghi một giới hạn của ô trước, và ô sau lấp giới hạn đó.
  - Có thể không dừng, nên ghi từng bước.
  - Quan sát thiếu, nên cần biểu diễn đủ để dự báo.
  - Tổng có thể vô hạn, nên dùng tổng hữu hạn.
  - Lợi tức ngẫu nhiên, nên lấy kỳ vọng.
  - Thưởng có thể lệch, nên đặc tả mục tiêu.
- **Bốn điều kiện A–D:** nằm dưới ô 3–6. Một nét đứt nối ô 2 tới B, ghi «không tính cắt lượt».
- **Phần còn lại của mạch:**
  - L02-7-02 dùng các điều kiện đó trả lời câu hỏi trung tâm.
  - L02-7-03 gom năm kết quả kèm giả thiết.
  - L02-7-04 cho bốn câu tự kiểm tra.

Ý 1 kể lại được trọn từ L02-7-01 và L02-7-02. Ba chỗ hở nằm ở ý 2 và 3:

- **Không rút ra được từ trang chiếu (L02-7-02):** câu «Lưu ý: luôn nhanh phải cộng từng bước.» là giới hạn của cái gì, và vì sao luôn nhanh phải cộng từng bước. Sinh viên phải nhớ L02-5-06 («cộng gọn nhờ thưởng trung bình không đổi») mới hiểu đây là giới hạn chung: thưởng trung bình đổi theo bước thì chưa có cách cộng gọn. Đọc riêng câu này, nó giống một sự kiện về xe đua chứ không giống giới hạn của bài.
- **Không rút ra được từ trang chiếu (L02-7-01, L02-7-02, L02-7-03):** «lượt chắc chắn kết thúc» là dưới chính sách nào. Định nghĩa ở L02-5-05 ghi «dưới π». Mạch tổng kết bỏ hai chữ này, nên sinh viên dễ đọc thành «nhiệm vụ theo lượt» (L02-2-06, kết thúc dưới mọi chính sách). Hệ quả sai: xe đua là nhiệm vụ tiếp diễn, nên sinh viên tưởng γ = 1 không bao giờ dùng được, kể cả với luôn nhanh.
- **Không rút ra được từ trang chiếu (L02-7-03, hàng 5):** vì sao v′ = v − Φ. Bản trước có cụm «tổng co lại», bản này đã bỏ (xem đối chiếu).

### 2. Các «phương pháp» xuất hiện

Bài không có thuật toán. Tôi coi năm hàng của L02-7-03 là năm công cụ.

**(a) Lịch sử, quan sát đầy đủ có tính Markov (hàng 1)**
- **Ý tưởng:** giữ cả lịch sử, hoặc thấy đúng trạng thái, thì đủ để dự báo.
- **Cách làm:** lấy biểu diễn là lịch sử, hoặc quan sát trùng trạng thái. Khi đó dự báo bước sau chỉ cần hàm động lực p(s′, r | s, a).
- **Vì sao giải được vấn đề:** đây là điều kiện A. Có A thì mô tả môi trường bằng p là đủ.
- **Đọc được.** Bản này đã thêm «dự báo theo p», nên hàng 1 có hệ quả để mang đi dùng. Chỉ còn thiếu tên «MDP hữu hạn».

**(b) Lợi tức: truy hồi và chặn (hàng 2)**
- **Ý tưởng:** lợi tức bằng thưởng kế cộng γ lần lợi tức từ bước sau.
- **Cách làm:** bắt đầu từ G_T = 0, đi lùi. Mỗi bước nhân lợi tức phía sau với γ rồi cộng thưởng của bước đó.
- **Vì sao giải được vấn đề:** thưởng bị chặn bởi R_max và γ < 1 thì lợi tức hữu hạn.
- **Khác (a) ở đâu:** (a) bàn về thông tin để dự báo, (b) bàn về tổng phần thưởng.

**(c) Giá trị trạng thái và giá trị hành động (hàng 3)**
- **Ý tưởng:** lấy trung bình lợi tức khi theo π, xuất phát từ s. Với q_π, hành động đầu được ấn định.
- **Vì sao giải được vấn đề:** lợi tức ngẫu nhiên, lấy trung bình thì được một số. Số này xác định khi π chọn theo trạng thái và có B, và cắt lượt không được tính là kết thúc.
- **Khác (b) ở đâu:** (b) là con số của một quỹ đạo, (c) là trung bình trên mọi quỹ đạo.
- **Còn ngầm:** ý «làm a một lần, rồi theo π» chỉ nằm trong chỉ số π của E_π. Đoán được.

**(d) Cộng hằng số (hàng 4)**
- **Ý tưởng:** cộng b vào mọi phần thưởng thì mọi giá trị dịch cùng một lượng, nên thứ tự giữ nguyên. Điều này chỉ đúng khi lượt không kết thúc.
- **Đọc được.** Lượng dịch là b/(1−γ) vì sao thì không có trên trang (xem ý 3).

**(e) Định hình theo thế năng (hàng 5)**
- **Ý tưởng:** cộng thêm F = γΦ(s′) − Φ(s). Mọi giá trị chỉ bị trừ Φ, mà Φ không phụ thuộc chính sách, nên thứ tự giữ.
- **Khác (d) ở đâu:** lượng cộng phụ thuộc trạng thái, và vẫn đúng khi có kết thúc (Φ = 0 lúc kết thúc).
- **Không rút ra được từ trang chiếu (L02-7-03):** vì sao tổng các F chỉ còn −Φ(s). Cụm «tổng co lại» đã bị bỏ.

### 3. Các công thức chính (L02-7-03)

- **X_t = H_t; O_t = S_t: dự báo theo p(s′, r | s, a).**
  - X_t là biểu diễn, H_t là lịch sử, O_t là quan sát, S_t là trạng thái.
  - p cho xác suất của trạng thái kế và thưởng khi biết trạng thái và hành động.
  - Đọc được.
- **G_t = R_{t+1} + γG_{t+1}, G_T = 0.** R_{t+1} là thưởng kế, γ là trọng số của phần phía sau, G_T = 0 là điểm bắt đầu tính lùi. Đọc được.
- **|G_t| ≤ R_max/(1−γ).**
  - R_max nay có nghĩa trên trang, nhờ «thưởng bị chặn: |R| ≤ R_max».
  - 1/(1−γ) là tổng trọng số 1 + γ + γ² + …, nhưng điều này **không rút ra được từ trang chiếu**. Sinh viên phải nhớ L02-1-02 hoặc L02-4-06.
- **v_π(s) = E_π[G_t | S_t = s].** Trung bình lợi tức khi xuất phát ở s và theo π. Đọc được.
- **q_π(s,a) = E_π[G_t | S_t = s, A_t = a].** Như v_π nhưng ấn định hành động đầu. Đọc được, «rồi theo π» còn ngầm.
- **R′ = R + b ⇒ v′_π = v_π + b/(1−γ).**
  - Dấu phẩy trên chỉ đại lượng tính với thưởng mới.
  - Thừa số 1/(1−γ) không có lý do trên trang, như ở hàng 2.
- **R′ = R + F, F = γΦ(s′) − Φ(s) ⇒ v′_π = v_π − Φ.**
  - Φ là thế năng, nhờ chữ «Thế năng» ở cột Kết quả.
  - γΦ(s′) là thế năng sau đã chiết khấu, Φ(s) là thế năng trước.
  - −Φ là phần chung cho mọi chính sách.
  - Đọc được nghĩa, nhưng không có lý do (xem 2e).

**Ưu tiên sửa:**
1. Câu «Lưu ý:» ở L02-7-02 phải nêu giới hạn chung, không chỉ một trường hợp của xe đua.
2. Thêm «dưới π» vào điều kiện B ở L02-7-01, L02-7-02, L02-7-03.
3. Trả lại cụm lý do «co lại» ở hàng 5 của L02-7-03.

---

## Đối chiếu với nhận xét trước

| Đề xuất lần trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Thẻ C thành «chính sách trên trạng thái» | 7-01, 7-02, 7-03 | **Đã làm** | Tốt. Đúng tên định nghĩa ở L02-5-02, cả ba trang thống nhất |
| Thẻ D dùng thuật ngữ đặc tả; ô 6 đổi tên «Thiết kế phần thưởng» | 7-01 | **Đã làm** | Tốt. Còn lặp nhẹ: phụ đề ô 6 «đặc tả mục tiêu» trùng nhãn thẻ D «thưởng đặc tả mục tiêu» |
| Nét đứt từ ô 2 tới thẻ B, nhãn «không tính cắt lượt» | 7-01 | **Đã làm** | Rất tốt. Ô 2 nay góp vào một điều kiện, và câu 2 của 7-04 có chỗ tựa |
| (Không đề xuất) Hai khung nhóm «mô tả môi trường», «đo cách hành động» | 7-01 | Mới thêm | Tốt. Sơ đồ nói thẳng hai vế của câu hỏi trung tâm |
| Bỏ «chính sách cố định», «thưởng đúng ý» ở trang trả lời | 7-02 | **Đã làm** | Tốt. Nay là «chính sách trên trạng thái» và «thưởng đặc tả điều cần đạt» |
| Bỏ câu quá mạnh «Chính sách bất kỳ chưa có cách tính.» | 7-02 | **Làm một phần** | Câu mới không còn sai, nhưng chỉ nêu một trường hợp (luôn nhanh), không nêu giới hạn chung |
| Hàng thẻ A–D có ngoặc, dòng «Kết luận:» | 7-02 | Chưa làm | Trang vẫn chỉ có chữ và không trỏ về A–D. Nay có thể sửa rẻ (xem dưới) |
| Hàng 1: lịch sử, giả thiết hữu hạn, hàm động lực | 7-03 | **Đã làm** | Tốt. Có «X_t = H_t», «tập hữu hạn», «dự báo theo p» |
| Hàng 2: «bị chặn bởi R_max» | 7-03 | **Đã làm** | Tốt |
| Hàng 3: «(không cắt lượt)» | 7-03 | **Đã làm** | Tốt. Mục tiêu 1 (L02-1-03) nay có hàng trên bảng |
| Giữ «Thế năng Φ: tổng co lại» ở hàng 5 | 7-03 | **Thụt lùi** | Đổi thành «Thế năng: thứ tự giữ», mất ý tưởng chứng minh duy nhất của bảng |
| Vạch màu trái mỗi hàng, trùng màu thẻ A–D | 7-03 | Chưa làm | Vẫn nên làm vì không tốn âm tiết |
| Câu 3: so q_π với gì; dự đoán hay điều khiển | 7-04 | **Đã làm** | Đã thêm. Bản sửa bỏ mất «có lợi không», nên câu hỏi «dự đoán hay điều khiển?» không rõ đang hỏi về việc nào |
| Câu 4 kiểm định hình hoặc cộng hằng số | 7-04 | **Đã làm** | Kiểm đúng hàng 5 và thẻ D. Câu chữ «Điều hòa thưởng mỗi lần bật» dễ đọc lệch |
| «Mục» → «Mạch», viết lại câu dẫn | 7-05 | Chưa làm | Tinh chỉnh |
| Bỏ dòng «Bài 03: …» | 7-06 | **Chưa làm (lần thứ ba)** | Vẫn trái quyết định NT-RL-17 |

Tóm lại, vòng này sửa đúng hai lỗi thuật ngữ còn lại, hàng 1 của bảng và chỗ nối «mẫu chuyển → B». Sơ đồ L02-7-01 nay gần như đọc được trọn. Còn ba chỗ cần sửa:
- dòng «Bài 03» ở L02-7-06;
- câu giới hạn ở L02-7-02 còn quá hẹp;
- cụm lý do ở hàng 5 của L02-7-03 bị mất.

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả | Trang |
|---|---|---|
| Bài không có thuật toán chính | Đạt. Bảng giữ ba cột `Kết quả \| Giả thiết không được bỏ \| Công thức`; giới hạn nêu ở trang trả lời | 7-02, 7-03 |
| Mở đầu: bài toán, ví dụ chung xe đua, ứng dụng có nguồn | Đạt. Bài toán ở 1-05; xe đua ở 1-06 (CS188); tồn kho (Szepesvári 2010) ở 1-07; Gymnasium 1.4.0 ở 1-08; nguồn có ở 7-06 | 1-05 … 1-08, 7-06 |
| Mạch khái niệm đi vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Đạt ở mạch 2–6. Ví dụ: 3-01 → 3-02 → 3-03/3-04 → 3-07 … 3-10; 5-01 → 5-04 (ví dụ có số) → 5-05 (định nghĩa) → 5-06 … 5-11. Ở 4-06, mệnh đề đứng trước ví dụ 4-07 nhưng có dòng «Trực quan.» với số xe đua, nên chấp nhận được | — |
| Mỗi mạch nội dung có «Câu hỏi:» | Đạt: 2-07, 3-04/3-10, 4-08, 5-11, 6-11; Tổng kết có 7-04 | — |
| Bài tập tổng hợp có «Lời giải:» cuối mạch nội dung cuối | Đạt: 02.21 ở 6-12/6-13; 7-05 ghi «(đã chữa)» khớp | — |
| v_π, q_π tính không qua phương trình Bellman | Đạt. 5-04, 5-06, 5-08 tính theo tổng γ^k nhân thưởng trung bình từng bước | — |
| Không nêu tên hay số hiệu bài sau | **Lệch:** «Bài 03: hệ thức giữa giá trị các trạng thái kề nhau.» Dòng này nêu số hiệu bài sau và gợi trước phương trình Bellman | 7-06 |
| Sơ đồ neo của Tổng kết trùng sơ đồ mở đầu | Cần kiểm. Mô tả hình của 1-04 (trong `cac-mach-khac.md`) vẫn ghi ô 6 «Phần thưởng đúng ý», phụ đề «thưởng đúng ý». 7-01 ghi «Thiết kế phần thưởng», «đặc tả mục tiêu». Nếu ảnh 1-04 chưa đồng bộ thì hai sơ đồ neo lệch nhau ở ô 6 | 1-04, 7-01 |

---

## Góp ý từng trang

### L02-7-00
Đạt NT-RL-18: năm cụm từ khóa, không dòng dẫn. Không có góp ý.

### L02-7-01: sơ đồ của bài

**Điểm tốt:**
- Đánh số theo mạch, phụ đề ghi cách lấp giới hạn.
- Hai khung nhóm khớp hai vế của câu hỏi trung tâm.
- Thẻ A–D có màu khớp ký hiệu.
- Nét đứt «không tính cắt lượt» từ Mẫu chuyển tới B.

Sinh viên đọc được lý do của từng ô và từng điều kiện mà không cần người giảng.

**Còn sửa, chỉ sửa nhãn.** Trang tổng kết có hình được trần 60, hiện dùng khoảng 20 âm tiết, nên còn chỗ.
1. **Thẻ B** thêm «dưới π»: «γ < 1, hoặc lượt chắc chắn kết thúc dưới π». Nhãn này vốn dài hơn 5 âm tiết, nên chỉ thêm 2 vào số đếm. Như vậy B khớp định nghĩa ở L02-5-05 và không bị đọc thành «nhiệm vụ theo lượt».
2. **Bỏ lặp giữa ô 6 và thẻ D.**
   - Thẻ D ghi «thưởng đặc tả điều cần đạt», đúng tên ở L02-6-02 và chữ ở L02-7-02.
   - Phụ đề ô 6 đổi thành «sửa, giữ thứ tự» (4 âm tiết). Khi đó ô 6 nói việc mạch 6 làm (cộng hằng số, thế năng; mục tiêu 5 ở L02-1-03), còn thẻ D nói điều kiện.
3. **Tùy chọn, làm cho giới hạn của bài trực quan.** Từ đáy ô 5 «Giá trị», kẻ một mũi tên mờ ra ngoài lề phải. Mũi tên trỏ tới một thẻ xám viền đứt, ghi «giới hạn: thưởng trung bình đổi theo bước → cộng từng bước» (khoảng 11 âm tiết, tính đủ). Thẻ này là đích của «Lưu ý:» ở L02-7-02, nên câu đó có hình tựa.
4. Cập nhật văn bản thay thế của hình theo ảnh hiện tại và theo nhãn mới.

### L02-7-02: vấn đề trung tâm

**Điểm tốt:**
- Ba điều kiện của khối «Xác định khi:» đúng là điều kiện, trùng A, B, C và dùng đúng thuật ngữ.
- Dòng «Đo đúng mục tiêu» tách riêng ý D.
- Câu hỏi trùng nguyên văn L02-1-09.

**Còn vấp:**
1. Câu giới hạn chỉ nêu một trường hợp: «luôn nhanh phải cộng từng bước». Câu này không nói đó là giới hạn chung, cũng không nói vì sao.
2. B thiếu «dưới π».
3. Ba gạch đầu dòng và dòng «Đo đúng mục tiêu» không mang chữ A–D. Sinh viên phải tự ghép với hàng thẻ vừa thấy ở 7-01.

**Đề xuất:** giữ trang chỉ có chữ, không thêm trang.
- Đặt trước mỗi gạch đầu dòng một huy hiệu tròn A, B, C, cùng kiểu và màu với 7-01. Đặt huy hiệu D trước dòng «Đo đúng mục tiêu». Huy hiệu chỉ là dấu chỉ, không thay chữ nào.
- Gạch đầu dòng B: «γ < 1 hoặc chắc kết thúc dưới π». Số âm tiết bằng «lượt chắc chắn kết thúc».
- Dòng giới hạn: «Lưu ý: thưởng trung bình đổi theo bước, như luôn nhanh: chưa cộng gọn.» (khoảng 14 âm tiết, thêm 6).
  - Nếu deck_lint báo vượt 60, bỏ «như luôn nhanh».
  - Có thể rút «Đo đúng mục tiêu:» thành «Đo đúng:» để bù 2 âm tiết.

### L02-7-03: bảng tổng kết

**Điểm tốt:** hàng 1 và hàng 3 nay đầy đủ, R_max có nghĩa, «(không cắt lượt)» đưa mục tiêu 1 vào bảng.

**Còn vấp:**
1. Hàng 5 mất cụm lý do «co lại». Cả bảng không còn ý tưởng chứng minh nào.
2. Hàng 2 và hàng 4 dùng 1/(1−γ) mà không gợi «tổng trọng số».
3. Hàng 3 thiếu «dưới π».
4. Hàng và thẻ A–D chưa nối bằng hình.

**Đề xuất:** sửa chữ trong ô, không thêm hàng.
- Hàng 5, cột Kết quả: «Thế năng: co lại, thứ tự giữ» (thêm 2 âm tiết).
- Hàng 4, cột Kết quả: «Cộng hằng số: dịch đều, thứ tự giữ» (thêm 2). «Dịch đều» là lý do ngắn nhất, khớp L02-6-03.
- Hàng 3, cột Giả thiết: «γ < 1 hoặc chắc kết thúc dưới π (không cắt lượt)» (thêm 2).
- Vạch màu bên trái mỗi hàng: A cho hàng 1, B cho hàng 2, B và C cho hàng 3, D cho hàng 4–5. Không tốn âm tiết.
- Bảng đã dày, cần kiểm deck_lint. Nếu vượt trần, giữ thay đổi ở hàng 5 (sửa chỗ thụt lùi) và bỏ thay đổi ở hàng 4.

### L02-7-04: câu hỏi tự kiểm tra

**Điểm tốt:**
- Bốn câu đều là tình huống mới hoặc phân biệt.
- Câu 1 kiểm giả thiết hàng 1.
- Câu 2 kiểm cắt lượt / kết thúc và giới hạn của γ = 1.
- Câu 3 kiểm q_π / v_π và dự đoán / điều khiển.
- Câu 4 kiểm hàng 5 và thẻ D.
- Lời dẫn «nêu kết quả đã dùng» buộc sinh viên quay về bảng.

**Còn vấp:**
1. **Câu 3:** «dự đoán hay điều khiển?» không rõ đang hỏi về việc nào. Tính q_π là dự đoán (L02-5-11), còn dùng phép so để đổi hành động là một bước điều khiển (L02-5-10). Sinh viên có thể trả lời cả hai.
2. **Câu 4:** «Điều hòa thưởng mỗi lần bật» đọc được thành «điều hòa (động từ) phần thưởng». «Định hình» cũng chưa gọi đủ tên thuật ngữ.

**Đề xuất:**
- Câu 3: «Đổi hành động đầu có lợi không: so $q_\pi$ với gì; tính $q_\pi$ là dự đoán hay điều khiển?»
- Câu 4: «Điều hòa được thưởng mỗi lần bật máy, cần phòng mát đều: định hình theo thế năng sửa được không?»
- Bù âm tiết: lời dẫn thành «Câu hỏi: trả lời, nêu kết quả đã dùng.» Kiểm trần 60.
- Tùy chọn: thêm một lượt bấm sau mỗi câu, hiện chữ chỉ chỗ đối chiếu («hàng 1, A», «hàng 3, B», «hàng 3», «hàng 5, D»).

### L02-7-05: bài tập về nhà
- Tinh chỉnh: đổi tiêu đề cột «Mục» thành «Mạch». Câu dẫn thành «Mỗi bài xếp vào mạch cuối cùng mà nó cần.»

### L02-7-06: tài liệu tham khảo
- **Bỏ dòng «Bài 03: hệ thức giữa giá trị các trạng thái kề nhau.»** Giới hạn cụ thể đã nằm ở «Lưu ý:» của L02-7-02. Nếu dòng này do khuôn trang sinh tự động (chữ màu liên kết), cần sửa ở khuôn.
- Tinh chỉnh: ghi nơi công bố, ICML 1999 cho Ng và cộng sự, blog OpenAI 2016 cho Clark và Amodei.

---

## Điểm trừ theo tiêu chí

1. **Mạch dẫn dắt**
   - **L02-7-06:** nêu số hiệu «Bài 03» và gợi trước phương trình Bellman, trái quyết định NT-RL-17. Đây là vòng thứ ba còn dòng này. *Sửa:* bỏ dòng.
   - **L02-7-02:** không trỏ về thẻ A–D vừa dựng ở L02-7-01, nên sinh viên tự ghép. *Sửa:* thêm huy hiệu A–D trước các dòng.
2. **Trả lời câu hỏi trung tâm**
   - **L02-7-02:** câu giới hạn chỉ nêu một trường hợp của ví dụ (luôn nhanh), không định tính.
   - **L02-7-02:** B thiếu «dưới π».
   - *Sửa:* viết lại «Lưu ý:» như đề xuất, thêm «dưới π».
3. **Bảng phương pháp và giới hạn**
   - **L02-7-03:** hàng 3 thiếu «dưới π».
   - **L02-7-03:** chưa có dấu nối hàng với điều kiện A–D, nên khó lần từ giới hạn ở 7-02 về hàng tương ứng.
   - *Sửa:* thêm «dưới π» và vạch màu.
4. **Liên kết ví dụ–toán**
   - **L02-7-03:** thừa số 1/(1−γ) ở hàng 2 và hàng 4 chưa có nghĩa trên trang. «Rồi theo π» của q_π còn ngầm.
   - *Sửa:* ghi «dịch đều» ở hàng 4. Câu 3 mới ở L02-7-04 làm rõ vai trò của q_π.
5. **Cân bằng trực giác–chứng minh**
   - **L02-7-03:** hàng 5 mất «tổng co lại» (thụt lùi so với vòng trước). Không hàng nào còn ý tưởng chứng minh.
   - *Sửa:* «Thế năng: co lại, thứ tự giữ» và «Cộng hằng số: dịch đều, thứ tự giữ».
6. **Câu hỏi tự kiểm tra**
   - **L02-7-04:** câu 3 không rõ hỏi phân loại việc nào; câu 4 có câu chữ dễ đọc lệch và gọi tắt thuật ngữ.
   - *Sửa:* viết lại hai câu như đề xuất.
7. **Ý đồ của mạch**
   - **L02-7-02, L02-7-03:** mục Kể lại còn ba chỗ «không rút ra được từ trang chiếu»: giới hạn chung, «dưới π», lý do của hàng 5.
   - *Sửa:* như các mục trên.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật. Ba điều cần tác giả xác nhận:
1. **L02-1-04:** ảnh sơ đồ mở đầu đã đổi ô 6 thành «Thiết kế phần thưởng», phụ đề như 7-01, và có hai khung nhóm chưa? Mô tả hình trong `cac-mach-khac.md` vẫn ghi «Phần thưởng đúng ý». Sơ đồ neo cần trùng nhau ở hai đầu bài.
2. **L02-7-06:** dòng «Bài 03: …» có phải do khuôn trang sinh ra (liên kết sang bài sau) không? Nếu có, cần bỏ ở khuôn cho mọi bài, theo quyết định «không nêu tên hay số hiệu bài sau».
3. **L02-7-01:** văn bản thay thế của hình (như `mach.md` cho thấy) còn ghi nhãn của hai vòng trước. Có cập nhật cùng đợt không?

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại trọn được từ L02-7-01 và L02-7-02, nhưng mục Kể lại còn ba chỗ không rút ra được từ trang (giới hạn chung ở 7-02, «dưới π», lý do hàng 5 ở 7-03). |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: thuật ngữ đã đúng, đủ điều kiện và khớp L02-1-09, nhưng câu giới hạn ở L02-7-02 chỉ nêu trường hợp luôn nhanh và B thiếu «dưới π». |
| Mạch dẫn dắt | 8 | Mốc 8: sơ đồ neo nay nối đủ ô 2–6 với điều kiện, nhưng L02-7-06 vẫn nêu «Bài 03», trái NT-RL-17, và L02-7-02 không trỏ về thẻ A–D. |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: năm hàng đủ kết quả, giả thiết và công thức, hàng 1 và 3 đã sửa đúng; còn thiếu «dưới π» và dấu nối hàng với điều kiện A–D. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi ký hiệu của bảng nay có nghĩa trên trang, kể cả R_max, chỉ còn thừa số 1/(1−γ) chưa được gọi là tổng trọng số. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: sơ đồ cho trực giác từng kết quả, nhưng bảng đã mất cụm «tổng co lại» nên không kết quả nào còn ý tưởng chứng minh trên mạch. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu khái niệm và vận dụng, mỗi câu kiểm một phân biệt, nhưng câu 3 không rõ hỏi phân loại việc nào và câu 4 có câu chữ dễ đọc lệch. |
