# Nhận xét của Claude CLI (thay Codex): mạch 7 "Tổng kết", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `764dc98` cộng thay đổi chưa commit; 8 trang (L03-7-00, L03-7-01, L03-7-02, L03-7-03, L03-7-04, L03-7-05, L03-7-06, L03-7-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach7-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 9,0; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 7) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html#/7

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, với các yêu cầu sau.

Mạch mở đầu nêu:
- giới hạn mà Bài 02 để lại: giá trị của một chính sách tổng quát chưa tính tay được;
- ví dụ chung xe đua;
- ứng dụng thực tế có nguồn.

Phần lõi:
- Các mạch khái niệm đi theo trình tự: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra.
- Thuật toán chính là giải hệ Bellman, đi vòng rút gọn: một bước tính tay, listing, chạy tay hiện dần, trang cài đặt, trang hội tụ.
- Mỗi mạch nội dung có một "Câu hỏi:".
- Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Ranh giới với Bài 02:
- Bài 03 chỉ nhắc lại MDP, lợi tức, $v_\pi$, $q_\pi$ đã có ở Bài 02; không định nghĩa lại.
- Giả thiết phải đúng như ghi chú: $\gamma<1$, MDP hữu hạn. Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn, không chứng minh.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 8 trang của phần này, đúng thứ tự trình chiếu (L03-7-00, L03-7-01, L03-7-02, L03-7-03, L03-7-04, L03-7-05, L03-7-06, L03-7-07), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-7-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc đủ 8 ảnh trang, `mach.md`, nhận xét lần trước và các mạch khác của bài. Có một chỗ cần lưu ý: phần mô tả hình L03-7-01 trong `mach.md` vẫn là bản cũ (nhãn mũi tên "n trạng thái", "so mọi chính sách"), còn ảnh đã có nhãn mới. Báo cáo này đọc theo ảnh.

# Báo cáo góp ý mạch 7 "Tổng kết", Bài 03: Phương trình Bellman (bản sau chỉnh sửa)

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên tám trang L03-7-00 đến L03-7-07.)*

### 1. Ý đồ của phần này

Phần này trả lời câu hỏi trung tâm của bài: khi đã biết hàm động lực $p$, phương trình nào xác định giá trị của một chính sách (L03-7-02). Câu hỏi cần trả lời vì cách tính của Bài 02 cộng chuỗi phần thưởng theo bước, chỉ dùng được khi thưởng kỳ vọng không đổi. Vì vậy chính sách chọn đều còn "?" (L03-7-04 hàng 1; L03-7-01 nhãn "chọn đều: ?").

Mạch đi theo sơ đồ bốn khối (L03-7-01):
- bài toán "$v_\pi=?$";
- tách bước đầu, nhờ tính Markov và tính dừng, được phương trình Bellman kỳ vọng;
- mỗi trạng thái một phương trình, gom thành hệ tuyến tính, có đúng một nghiệm khi $\gamma<1$;
- giải hệ chỉ đánh giá từng chính sách một, mà chính sách thì vô số, nên cần phương trình Bellman tối ưu để kiểm một ứng viên;
- phương trình này phi tuyến, nên còn mở: chưa tìm được ứng viên.

Ý đồ và lý do giờ kể lại được từ L03-7-01 ghép với L03-7-04. Bản trước chưa làm được điều này.

### 2. Các phương pháp

**a) Cách tính của Bài 02**
- **Ý tưởng:** cộng chuỗi phần thưởng chiết khấu theo từng bước.
- **Khi nào đúng:** cột "Bảo đảm" ghi "thưởng kỳ vọng không đổi". Sinh viên phải tự hiểu đây là *điều kiện để cách tính đúng*, không phải điều mà phương pháp bảo đảm (L03-7-04).
- **Vì sao chưa đủ:** dưới chọn đều, thưởng kỳ vọng thay đổi theo bước, nên chưa tính được.

**b) Giải hệ Bellman (thuật toán chính)**
- **Ý tưởng:** mỗi trạng thái cho một phương trình "giá trị = thưởng một bước + chiết khấu × giá trị trung bình của trạng thái kế". Gom $n$ phương trình thành một hệ tuyến tính rồi giải một lần.
- **Các bước, kể bằng lời:**
  - lập ma trận chuyển và vector thưởng một bước dưới chính sách (L03-7-03, dòng Ký hiệu);
  - đưa về hệ "(đơn vị − chiết khấu × chuyển) × ẩn = thưởng" (L03-7-04);
  - giải hệ.
- **Chỗ thiếu:** giải bằng cách nào (khử Gauss), có bước kiểm phần dư không, có tính giá trị hành động không: **không rút ra được từ trang chiếu** (L03-7-04, cột Quy tắc chỉ có phương trình).
- **Vì sao giải được:** MDP hữu hạn và $\gamma<1$ thì hệ có một nghiệm, và đó là $v_\pi$ (L03-7-01, L03-7-02, L03-7-03). Còn *vì sao* $\gamma<1$ cho đúng một nghiệm thì **không rút ra được từ trang chiếu** (L03-7-01: "γ < 1: một nghiệm" chỉ nêu kết quả).
- **Khác Bài 02:** đúng cho mọi chính sách, kể cả chọn đều. Cái giá là bậc $n^3$ phép tính mỗi lần, cần biết $p$, và mỗi lần chỉ đánh giá một chính sách.

**c) Chứng nhận tối ưu**
- **Ý tưởng:** có sẵn một hàm giá trị ứng viên thì kiểm xem nó có thỏa phương trình "cực đại theo hành động" không. Nếu thỏa, chính sách tham lam theo nó không kém mọi chính sách.
- **Các bước, kể bằng lời:**
  - ở mỗi trạng thái, với từng hành động, lấy trung bình theo phản hồi môi trường của "thưởng + chiết khấu × giá trị ứng viên ở trạng thái kế";
  - lấy cực đại theo hành động;
  - so với giá trị ứng viên; khớp ở mọi trạng thái thì ứng viên là $v_*$;
  - chọn hành động đạt cực đại (L03-7-01 ghép "cực đại theo a · tham lam").
- **Không cần $p$:** nếu có sẵn giá trị hành động thì đọc chính sách mà không cần $p$ (L03-7-04, cột Dữ liệu). Kể lại được.
- **Vì sao giải được:** mũi tên 3→4 ghi "trung bình ≤ cực đại" và "Neumann không âm". Hai ý này ghép thành lập luận "thua ở từng bước không âm, cộng dồn lại vẫn không âm" thế nào thì **không rút ra được từ trang chiếu** (L03-7-01).
- **Khác giải hệ:** không giải hệ cho từng chính sách, nên so được với vô số chính sách. Đổi lại, phương trình phi tuyến và cần có sẵn ứng viên.

### 3. Các công thức chính

**$v_\pi=r_\pi+\gamma P_\pi v_\pi$ (L03-7-03, hàng 1)**
- $r_\pi$ là thưởng một bước dưới $\pi$, $P_\pi$ là chuyển một bước dưới $\pi$ (dòng Ký hiệu).
- $\gamma P_\pi v_\pi$ là giá trị trung bình của trạng thái kế, đã chiết khấu.
- Kể lại được đầy đủ.

**$(I-\gamma P_\pi)^{-1}r_\pi=\sum_k\gamma^kP_\pi^kr_\pi$ (L03-7-03, hàng 2)**
- Nhờ dòng Ký hiệu "$P_\pi^k$: $k$ bước", đọc được: $P_\pi^k r_\pi$ là thưởng kỳ vọng sau $k$ bước, nhân $\gamma^k$, rồi cộng dồn.
- Kể lại được. Chỉ thiếu cận "$k\ge0$", một tinh chỉnh.

**$\pi\ge\pi'\Leftrightarrow v_\pi(s)\ge v_{\pi'}(s)\ \forall s$ và $v_*(s)=\sup_{\pi\in\Pi}v_\pi(s)$ (L03-7-03, hàng 3)**
- Phần thứ tự đọc được.
- Hai chỗ **không rút ra được từ trang chiếu** (L03-7-03):
  - có những cặp chính sách không so sánh được (thứ tự bộ phận);
  - $\Pi$ gồm cả chính sách ngẫu nhiên, và $\sup$ lấy riêng ở từng trạng thái.

**$v(s)=\max_a\sum_{s',r}p(s',r\mid s,a)[r+\gamma v(s')]\Rightarrow v=v_*$ (L03-7-03, hàng 4)**
- Mỗi thành phần đọc được:
  - $\max_a$: chọn hành động tốt nhất;
  - $p$: trung bình theo phản hồi môi trường;
  - $r+\gamma v(s')$: thưởng cộng giá trị kế đã chiết khấu;
  - mũi tên $\Rightarrow$: thỏa thì là $v_*$.
- Thiếu "$\forall s$", tinh chỉnh.
- Ký hiệu $q_*$ ở dòng "tham lam theo $v$ hay $q_*$" là gì, và liên hệ $v_*=\max_a q_*$: **không rút ra được từ trang chiếu** (L03-7-03, L03-7-05 câu 1).

**Tóm lại, những chỗ cần sửa trước hết:**
- L03-7-01: lý do $\gamma<1$ cho đúng một nghiệm; cách ghép "trung bình ≤ cực đại" với "Neumann không âm".
- L03-7-03: $\Pi$, thứ tự bộ phận, $q_*$.
- L03-7-04: cột Quy tắc của giải hệ chưa nhắc thủ tục; câu chữ hàng 1, cột Bảo đảm.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| L03-7-00: "chứng nhận tối ưu" thay "Bellman tối ưu" | Đã làm | Tốt. |
| L03-7-01: quy ước nhãn mũi tên (trên: câu hỏi hay giới hạn mở ra khối sau; dưới: công cụ) | Đã làm | Rất tốt. "chọn đều: ?" → "n phương trình" → "vô số chính sách" giờ đọc thành một chuỗi lý do. Thẻ "cải tiến" của khối 4 có nghĩa nhờ "vô số chính sách". |
| L03-7-01: thêm $\gamma<1$, tính dừng, nhãn "mạch 1 … mạch 5–6", dòng phụ khối 4 | Đã làm | Tốt. Mũi tên "phi tuyến" xuống ô nét đứt rõ ràng. |
| L03-7-01: lý do $\gamma<1$ ("co chuẩn cực đại"); nối hai cụm ở 3→4 bằng "⇒" | Chưa làm | Đây là chỗ hụt chính của "Cân bằng trực giác–chứng minh". |
| L03-7-01: dòng phụ "$P_\pi$: chuyển một bước" | Chưa làm (dời sang dòng Ký hiệu ở L03-7-03) | Chấp nhận được. $P_\pi$ vẫn xuất hiện trước khi được nhắc nghĩa, nhưng ký hiệu này đã dạy ở mạch 3. |
| L03-7-02: huy hiệu ①–④ | Đã làm | Tốt. Khớp bốn khối của sơ đồ. |
| L03-7-02: ④ có điều kiện chứng nhận | Đã làm phần lớn | "ứng viên thỏa đúng thì tham lam tối ưu": chưa nói thỏa *phương trình nào*, tham lam *theo cái gì*. |
| L03-7-02: ① "mọi chính sách dừng, kể cả ngẫu nhiên" | Chưa làm | Vòng với chọn đều chỉ khép được qua sơ đồ, chưa khép ở câu trả lời. |
| L03-7-02: rút gọn ③ | Đã làm | Tốt. |
| L03-7-03: hàng 3 "Thứ tự, giá trị tối ưu", giả thiết "định nghĩa" | Đã làm | Tốt. Chưa nêu "bộ phận". |
| L03-7-03: hàng 4 tách giả thiết, thêm dạng theo $q_*$, gộp dòng Szepesvári | Đã làm | Tốt. $q_*$ chưa được nhắc nghĩa. |
| L03-7-03: nhãn cho $P_\pi^k$, $\Pi$ | Làm một nửa | $P_\pi^k$ đã có (dòng Ký hiệu); $\Pi$ chưa có. |
| L03-7-03: hàng 1 thêm "hữu hạn" | Đã làm | |
| L03-7-03: cột huy hiệu số mạch | Chưa làm | Tinh chỉnh, không bắt buộc. |
| L03-7-04: viết lại hàng 1 | Đã làm | "thưởng kỳ vọng không đổi" ở cột Bảo đảm đọc như điều được bảo đảm. Nên viết "đúng khi …". |
| L03-7-04: hàng 2 "khi $\gamma<1$"; hàng 3 "hay $q$, không cần $p$" | Đã làm | Tốt. |
| L03-7-04: hình "bậc thang" giới hạn → hàng kế tiếp | Chưa làm | Mối nối vẫn chỉ ngầm hiểu trong bảng. Sơ đồ L03-7-01 bù được phần lớn. |
| L03-7-05: câu 1 thêm vế "trộn" | Đã làm | Tốt. |
| L03-7-05: thay câu 2 | Làm khác đề xuất | Câu mới chỉ còn hỏi nhắc lại, mất ngữ cảnh "sau khi liệt kê". |
| L03-7-05: thay câu 3 (bỏ "giá trị học được") | Đã làm | Tốt. Kiểm đúng giả thiết "thỏa đúng". |
| L03-7-05: thêm câu $\gamma=1$, không kết thúc | Đã làm | Tốt. Kiểm đúng mục tiêu 2. |
| L03-7-05: nhắc lại $q_*$ | Chưa làm | |
| L03-7-06: tách hai cột | Đã làm | Tốt. |
| L03-7-07: xóa "Bài 04: giải MDP bằng quy hoạch động." | **Chưa làm** | Vẫn trái quyết định đã chốt (không nêu tên hay số hiệu bài sau). |
| Cấp bài: đổi chỗ L03-1-07 và L03-1-08 | Đã làm | Thứ tự hiện tại: L03-1-05 → 1-06 → 1-08 → 1-09 → 1-07. Đúng. |
| Cấp bài: thêm hàng "Tối ưu" ở L03-1-08 | Chưa làm | Xem "Câu hỏi cho tác giả", câu 1. |

---

## Kiểm trình tự NT-RL-14 cho cả bài

| Bước | Trang | Đạt | Ghi chú |
|---|---|---|---|
| 1. Bài toán | L03-1-05 | ✓ | Ô "?" của chọn đều nêu đúng giới hạn Bài 02 để lại. |
| 2. Ví dụ | L03-1-06 | ✓ | Xe đua, có nguồn CS188. |
| 3. Ứng dụng có nguồn | L03-1-08 | ✓ | Tồn kho (Szepesvári), backgammon (Bertsekas). Đã đứng ngay sau ví dụ. |
| 4. Tính chất | Mạch 2, 3 | ✓ | Bellman kỳ vọng; dạng ma trận; nghiệm duy nhất khi $\gamma<1$. |
| 5. Ý tưởng + một bước tính tay | L03-4-01 | ✓ | Khử Gauss cho $\pi_1$. |
| 6. Listing chia hàm con | L03-4-02, L03-4-03 | ✓ | ĐÁNH-GIÁ-GIẢI-HỆ và bốn hàm con. |
| 7. Chạy tay hiện dần | L03-4-04 đến L03-4-06 | ✓ | Đặt ngay sau listing. |
| 8. Cài đặt (không mã) | L03-4-07 | ✓ | |
| 9. Hội tụ | L03-4-08 | ✓ | Dừng, thời gian, bộ nhớ, sai số. |
| 10. Cải tiến → bài tập | L03-4-10; mạch 5–6; L03-6-11 đến L03-6-13 | ✓ | Bài tập tổng hợp 03.14 có "Lời giải:" ở L03-6-13, cuối mạch nội dung cuối. |

**Các yêu cầu riêng**
- **Mạch mở đầu:** có giới hạn Bài 02 (L03-1-05, L03-1-09), ví dụ xe đua (L03-1-06), ứng dụng có nguồn (L03-1-08). ✓
- **Trình tự trong các mạch khái niệm:** mạch 2, 3, 5 đúng thứ tự vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra. Mạch 6 có số ví dụ ngay trong hình của L03-6-02, trước phát biểu; bảng tính đầy đủ (L03-6-03) đi sau. Chấp nhận được. ✓
- **Mỗi mạch nội dung có "Câu hỏi:":** L03-1-09, L03-2-08, L03-2-10, L03-3-06, L03-3-08, L03-4-09, L03-5-06, L03-6-10. ✓
- **Ranh giới với Bài 02:** L03-1-02 chỉ "Nhắc lại:". Giả thiết ghi đúng $\gamma\in[0,1)$, MDP hữu hạn. Sự tồn tại nghiệm chỉ dẫn nguồn (L03-6-05, L03-7-03). ✓

**Chỗ lệch trình tự (trừ ở "Mạch dẫn dắt")**
- L03-7-07 vẫn nêu tên và số hiệu bài sau ("Bài 04: giải MDP bằng quy hoạch động."), trái quyết định đã chốt. Sửa: xóa dòng này. Giới hạn cụ thể "chưa tìm được ứng viên" đã có ở L03-7-01 và L03-7-04.

---

## Góp ý từng trang

### L03-7-00
- Đúng luật NT-RL-18. Không còn góp ý.

### L03-7-01: Sơ đồ của bài
**Điểm tốt**
- Đây là trang cải thiện nhiều nhất. Nhãn trên mũi tên đọc liền thành một câu chuyện: chọn đều còn "?" → cần $n$ phương trình → có vô số chính sách → phi tuyến, chưa tìm được ứng viên.
- Nhãn "mạch …" giúp đối chiếu với bảng bài tập ở L03-7-06.

**Còn sửa**
- **(a) Nhãn dưới 2→3 chỉ nêu kết quả.** Đề xuất: "$\gamma<1$: co chuẩn cực đại → một nghiệm". Cụm này gợi lại hình ba nhóm thanh ở L03-3-06.
- **(b) Nhãn dưới 3→4 là hai cụm rời.** Đề xuất hai dòng nối bằng mũi tên:
  - "trộn ≤ cực đại: thua từng bước ≥ 0";
  - "Neumann không âm: cộng dồn ≥ 0 ⇒ $v\ge v_{\pi'}$".

  Cụm "thua từng bước" trùng tên hình cột ở L03-6-06, nên sinh viên nhớ lại được ngay. Nhãn mới thêm khoảng 15 âm tiết, vẫn dưới trần 60 của trang "Tổng kết: …" có hình.
- **(c) Tinh chỉnh.** Chuyển dòng "Ký hiệu: $P_\pi$, $r_\pi$ …" từ L03-7-03 lên làm chú thích xám dưới khối 3, vì khối 3 là chỗ dùng đầu tiên. Ở L03-7-03 chỉ giữ "$P_\pi^k$: $k$ bước".

### L03-7-02: Vấn đề trung tâm
- **(a)** ① chưa khép vòng với ô "?". Đề xuất: "① Bellman kỳ vọng, cả chính sách ngẫu nhiên: nhờ Markov, dừng."
- **(b)** ④ đề xuất: "④ Tối ưu: phi tuyến; ứng viên thỏa phương trình thì tham lam theo nó tối ưu."
- **Mật độ:** đếm tay hiện khoảng 53 âm tiết. Hai sửa trên đưa lên khoảng 58, sát trần 60, nên cần kiểm bằng `deck_lint.py`.

### L03-7-03: Bảng kết quả
- **(a)** Hàng 3: đổi Kết quả thành "Thứ tự bộ phận, giá trị tối ưu". Trong KaTeX, viết `\underbrace{\Pi}_{\text{kể cả ngẫu nhiên}}`; nhãn trong công thức không tính âm tiết.
- **(b)** Hàng 4: thêm "$\forall s$" sau phương trình. Dòng cuối đổi thành "tham lam theo $v$, hay theo $q_*$ với $v_*=\max_a q_*$: tối ưu". Sửa này cho $q_*$ một nghĩa trên trang, và câu 1 ở L03-7-05 dựa vào đó.
- **(c)** Hàng 2: thêm "$k\ge0$" dưới dấu tổng. Tinh chỉnh.

### L03-7-04: Phương pháp và giới hạn
- **(a)** Hàng 1, cột Bảo đảm: viết "đúng khi thưởng kỳ vọng mỗi bước như nhau". Câu hiện tại đọc như phương pháp bảo đảm thưởng không đổi.
- **(b)** Hàng 2, cột Quy tắc: "khử Gauss trên $(I-\gamma P_\pi)v=r_\pi$; kiểm phần dư". Sinh viên nhờ đó nhắc được thủ tục của thuật toán chính, không chỉ phương trình.
- **(c)** Hàng 3, cột Giới hạn: "chưa có cách tìm ứng viên; phi tuyến", cùng chữ với ô nét đứt ở L03-7-01.
- **(d) Hình đề xuất.** Ba mũi tên cong mảnh:
  - từ ô "chọn đều chưa tính" (hàng 1) xuống ô "Giải hệ";
  - từ ô "vô số chính sách" (hàng 2) xuống ô "Chứng nhận";
  - từ ô Giới hạn hàng 3 ra một ô nét đứt ngoài bảng, ghi "chưa có cách tìm ứng viên".

  Hình này nối mỗi giới hạn với phương pháp nó mở ra.

### L03-7-05: Câu hỏi tự kiểm tra
- **(a) Câu 1:** "mấy chính sách tất định tham lam" chưa rõ là tại $s$ hay trên cả MDP. Đề xuất: "$q_*(s,\cdot)=(4;4;1)$: ở $s$ mấy hành động tham lam; trộn hai hành động đầu có tối ưu?"
- **(b) Câu 2** giờ là câu hỏi nhắc lại, chỉ cần nêu tên định lý. Đề xuất thay bằng một câu vận dụng kiểm phân biệt $v$/$q$ của mục tiêu 5: "Chỉ có bảng $q_*$, không có $p$: đọc được chính sách tối ưu không? Chỉ có $v_*$ thì sao?"
- **(c)** Hộp "Câu hỏi:" thêm "$q_*$: giá trị hành động tối ưu". Không cần nếu đã sửa L03-7-03 (b).
- **Đánh giá chung:** câu 3 và câu 4 tốt. Mỗi câu kiểm đúng một giả thiết ("thỏa đúng"; "$\gamma<1$, có kết thúc").

### L03-7-06: Bài tập về nhà
- Tinh chỉnh: ghi cạnh 03.14 "tổng hợp, lời giải ở mục 6".

### L03-7-07: Tài liệu tham khảo
- Xóa dòng "Bài 04: giải MDP bằng quy hoạch động.".

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:** mục Kể lại chưa đầy đủ chỉ từ mặt trang. Thiếu lý do của giải hệ và của chứng nhận (L03-7-01), nghĩa của $\Pi$ và $q_*$ (L03-7-03). Sửa như L03-7-01 (a)(b) và L03-7-03 (a)(b).
- **Trả lời câu hỏi trung tâm:** L03-7-02 ① chưa nói "cả chính sách ngẫu nhiên"; ④ chưa nói "thỏa phương trình, tham lam theo nó". Đây là tinh chỉnh câu chữ, điều kiện chính đã đủ.
- **Mạch dẫn dắt:** L03-7-07 nêu tên và số hiệu bài sau, trái luật. Sửa: xóa dòng này.
- **Bảng phương pháp và giới hạn:** L03-7-04 hàng 1 đặt điều kiện vào cột Bảo đảm như một bảo đảm; mối nối giới hạn → hàng kế chưa được vẽ. Sửa như L03-7-04 (a)(d).
- **Liên kết ví dụ–toán:** L03-7-03: $\Pi$ và $q_*$ chưa có nghĩa trên trang (L03-7-05 dùng lại $q_*$).
- **Cân bằng trực giác–chứng minh:** L03-7-01 nêu "$\gamma<1$: một nghiệm" mà không có lý do. Lý do của chứng nhận vẫn là hai cụm rời, chưa thành lập luận.
- **Câu hỏi tự kiểm tra:** L03-7-05 câu 2 là câu nhắc lại; câu 1 chưa rõ phạm vi "mấy chính sách".

---

## Câu hỏi cho tác giả

1. **Bài toán tối ưu có phải là "bài toán" theo NT-RL-14 không?** L03-5-01 có tiêu đề "Bài toán: chính sách nào tốt nhất", nhưng sơ đồ L03-7-01 gắn thẻ "cải tiến" cho khối 4. Nếu đây là bài toán, NT-RL-14 đòi một ứng dụng có nguồn, mà L03-1-08 chỉ nói chuyện đánh giá. Cách sửa trong luật: thêm một dòng chú thích vào hình L03-1-08, ví dụ "chọn nước tham lam theo giá trị thế kế (Bertsekas, 2020, §5.1.2)". Nếu đây là cải tiến thì không cần sửa. Điểm này không tính vào điểm.
2. **Trần ký hiệu nội dòng ở trang bảng của mạch Tổng kết (L03-7-03, L03-7-04).** Riêng dòng Ký hiệu ở L03-7-03 đã có 5 ký hiệu nội dòng; các ô bảng còn nhiều hơn. Có áp trần "≤ 4 ký hiệu nội dòng, ≤ 2 công thức hiển thị" cho ô bảng của trang "Tổng kết: …" không? Nếu có, mọi bảng phương pháp đủ năm cột theo TB32 đều vượt trần, và chỉ sửa được bằng cách trái TB32. Câu này đã hỏi ở lần trước và chưa có trả lời. Điểm này không tính vào điểm.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại được từ L03-7-01 ghép với L03-7-04, nhưng mục Kể lại còn chỗ không rút ra được (lý do ở L03-7-01; $\Pi$, $q_*$ ở L03-7-03), nên chưa đủ điều kiện mốc 9. |
| Trả lời câu hỏi trung tâm | 9 | Mốc 9: L03-7-02 trả lời định tính, đủ điều kiện (Markov, dừng, hữu hạn, $\gamma<1$, ứng viên thỏa đúng), khớp câu hỏi ở L03-1-07; góp ý còn lại ở ① và ④ chỉ là tinh chỉnh câu chữ. |
| Mạch dẫn dắt | 8 | Mốc 8: sơ đồ L03-7-01 mới làm mỗi trang đẩy câu hỏi thêm một bước, nhưng L03-7-07 vẫn nêu tên Bài 04, trái quyết định đã chốt. |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: đủ năm cột, các bảo đảm có điều kiện, mỗi giới hạn mở hàng kế; còn hàng 1 đặt điều kiện vào cột Bảo đảm và mối nối giữa các hàng chưa vẽ ở L03-7-04. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: $P_\pi$, $r_\pi$, $P_\pi^k$ đã có nghĩa trên trang; còn $\Pi$ và $q_*$ (L03-7-03, L03-7-05), nên ý 3 chưa đầy đủ. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: sơ đồ có từ khóa lý do cho Bellman kỳ vọng, nhưng nghiệm duy nhất khi $\gamma<1$ không có lý do và lý do của chứng nhận chưa ghép thành lập luận (L03-7-01). |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: câu 1, 3, 4 là vận dụng, mỗi câu kiểm một phân biệt hay một giả thiết ($\arg\max$, "thỏa đúng", $\gamma<1$); câu 2 chỉ còn hỏi nhắc lại. |
