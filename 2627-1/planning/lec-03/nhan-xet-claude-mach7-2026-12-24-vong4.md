# Nhận xét của Claude CLI (thay Codex): mạch 7 "Tổng kết", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `2467396` cộng thay đổi chưa commit; 8 trang (L03-7-00, L03-7-01, L03-7-02, L03-7-03, L03-7-04, L03-7-05, L03-7-06, L03-7-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach7-2026-12-24-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 9,0; Mạch dẫn dắt 9,0; Bảng phương pháp và giới hạn 9,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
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
# Nhận xét mạch 7 "Tổng kết", Bài 03: Phương trình Bellman (vòng sau chỉnh sửa)

Tôi đã đọc tám ảnh trang (L03-7-00 đến L03-7-07), `mach.md`, `nhan-xet-truoc.md` và `cac-mach-khac.md`. Mô tả hình của L03-7-01 trong `mach.md` vẫn là bản cũ: còn các nhãn "n trạng thái", "so mọi chính sách", "nghịch đảo không âm", và không có chú giải màu, "co chuẩn", "∀π′". Ảnh đã có nhãn mới, nên báo cáo này đọc theo ảnh.

---

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên tám trang của mạch.)*

### 1. Ý đồ của phần này

Câu hỏi của bài (L03-7-02): khi đã biết hàm động lực, phương trình nào xác định giá trị của một chính sách, kể cả chính sách ngẫu nhiên? Câu hỏi này cần giải vì cách cộng chuỗi của Bài 02 chỉ đúng khi thưởng kỳ vọng không đổi từ bước 1, nên giá trị của "chọn đều" vẫn là "?" (L03-7-04 hàng ①; nhãn cam đầu tiên ở L03-7-01).

Sơ đồ L03-7-01 giờ có chú giải "cam: chỗ còn hở · xanh: công cụ, lý do". Nhờ đó sinh viên đọc được hai chuỗi song song:
- **Chuỗi màu cam (chỗ còn hở):** chọn đều: ? → n phương trình → vô số chính sách → phi tuyến → chưa tìm được ứng viên.
- **Chuỗi màu xanh (công cụ, lý do):** tách bước đầu nhờ tính Markov và tính dừng → γ < 1 cho co chuẩn nên có một nghiệm → trộn hành động không vượt cực đại, nên mỗi bước thua không âm, cộng dồn theo Neumann được v ≥ v_π′ với mọi π′.

L03-7-07 khép lại bằng "Tiếp theo: cách tìm ứng viên cho phương trình tối ưu."

### 2. Các phương pháp

**a) Cách của Bài 02 (cộng chuỗi)**
- **Ý tưởng:** cộng các thưởng đã chiết khấu theo từng bước.
- **Khi nào đúng:** chỉ khi thưởng kỳ vọng không đổi từ bước 1.
- **Vì sao chưa đủ:** với chọn đều, thưởng kỳ vọng thay đổi theo bước, nên ô giá trị còn "?" (L03-7-04).

**b) Giải hệ (thuật toán chính)**
- **Ý tưởng:** mỗi trạng thái cho một phương trình "giá trị = thưởng một bước + chiết khấu × giá trị trung bình ở trạng thái kế". Gom các phương trình thành một hệ tuyến tính rồi giải một lần.
- **Các bước, kể bằng lời:**
  - lập ma trận chuyển và vector thưởng dưới chính sách (L03-7-01, dòng chú thích dưới "mạch 3–4"; L03-7-03, dòng Ký hiệu);
  - khử Gauss trên hệ "(đơn vị − chiết khấu × chuyển) × ẩn = thưởng";
  - kiểm phần dư;
  - tính q (L03-7-04, cột Quy tắc). Cả bốn bước giờ đều có trên trang.
- **Vì sao giải được:** γ < 1 làm phép nhân co lại, nên hệ có đúng một nghiệm, và nghiệm đó là v_π (L03-7-01).
- **Khác Bài 02:** đúng với mọi chính sách. Đổi lại, cần biết p, tốn bậc n³ phép tính, và mỗi lần chỉ đánh giá một chính sách.
- **Chỗ phải đoán:** n là gì. Trang ghi "n phương trình" (L03-7-01) và "bậc n³" (L03-7-02, L03-7-04), nhưng không trang nào nói n là số trạng thái. Nhãn cũ "n trạng thái" đã bị thay. Sinh viên phải tự suy ra "mỗi trạng thái một phương trình".

**c) Chứng nhận tối ưu**
- **Ý tưởng:** đã có một hàm giá trị ứng viên thì kiểm xem nó có thỏa đúng phương trình "cực đại theo hành động" ở mọi trạng thái không. Nếu thỏa, nó là v_*, và chính sách tham lam theo nó là tối ưu.
- **Các bước, kể bằng lời:**
  - với từng trạng thái và từng hành động, lấy trung bình theo phản hồi của môi trường của "thưởng + chiết khấu × giá trị ứng viên ở trạng thái kế";
  - lấy cực đại theo hành động;
  - so với giá trị ứng viên ở mọi trạng thái;
  - chọn hành động đạt cực đại.
- **Vì sao giải được:** trộn hành động chỉ cho một trung bình, không vượt cực đại. Vì vậy mỗi bước "thua" không âm, và cộng dồn theo Neumann được ứng viên không kém mọi π′ (L03-7-01). Kể lại được trọn vẹn.
- **Khác giải hệ:** không phải giải một hệ cho từng chính sách, nên so được với vô số chính sách. Đổi lại, phương trình phi tuyến và phải có sẵn ứng viên.
- **Dữ liệu:** cột Dữ liệu ghi "p, γ, v", cột Bảo đảm ghi "tham lam theo v hay q_*". Ngộ nhận "có q thì chứng nhận không cần p" của vòng trước đã hết.

### 3. Các công thức chính

- **v_π(s) = E_π[G₀ | S₀ = s] (L03-7-03, hàng ①):** giá trị là lợi tức kỳ vọng khi xuất phát từ s rồi theo π, với Π là mọi chính sách dừng, kể cả ngẫu nhiên. G₀ không được nhắc lại trên trang. Sinh viên đã học từ Bài 02 nên vẫn đọc được.
- **v_π = r_π + γP_π v_π (hàng ②):** thưởng một bước dưới π, cộng giá trị trung bình ở trạng thái kế đã chiết khấu. Kể lại được.
- **(I − γP_π)⁻¹ r_π = Σ_{k≥0} γ^k P_π^k r_π (hàng ③):** P_π^k r_π là thưởng kỳ vọng sau k bước; nhân γ^k rồi cộng dồn. Kể lại được.
- **π ≥ π′ ⇔ v_π ≥ v_π′ ∀s; v_*(s) = sup_{π∈Π} v_π(s) (hàng ④):**
  - Định nghĩa thứ tự đã được khôi phục. Chữ "∀s" cho thấy phép so sánh làm ở từng trạng thái, nên hiểu được vì sao chỉ là "bộ phận".
  - v_* là cận trên ở từng trạng thái, lấy trên mọi chính sách. Kể lại được.
- **v(s) = max_a Σ p[r + γv(s′)] ∀s ⇒ v = v_* = max_a q_* (hàng ④):**
  - Vế trái đọc được: lấy cực đại theo hành động của trung bình theo p của "thưởng + giá trị kế đã chiết khấu", ở mọi trạng thái.
  - q_*: trang chỉ cho biết cực đại theo a của nó bằng v_*, và tham lam theo nó thì tối ưu. **q_* đo gì (giá trị khi ấn định hành động đầu, sau đó hành động tối ưu): không rút ra được từ trang chiếu** (L03-7-03; ký hiệu này còn dùng ở L03-7-04 và câu 2 của L03-7-05).
  - Ký hiệu "q" ở cột Quy tắc của L03-7-04 cũng không có chú thích.

**Những chỗ cần sửa trước hết:**
- nghĩa của q_* và q (L03-7-03, L03-7-04);
- nghĩa của n (L03-7-01).

So với vòng trước, hai chỗ đã được gỡ: định nghĩa thứ tự, và bước "tính q" trong thủ tục giải hệ.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| L03-7-01 (a): mã màu cam/xanh và chú giải | Đã làm | Tốt. Chuỗi chỗ hở giờ là một đường màu đọc liền một mạch, không còn phải đoán quy ước trên/dưới. |
| L03-7-01 (b): đưa "P_π, r_π" xuống dưới "mạch 3–4" | Đã làm | Tốt. Dòng này không còn bị đọc nhầm thành lý do của mũi tên 2→3. |
| L03-7-01 (c): "∀π′" | Đã làm | |
| L03-7-01 (d): cập nhật mô tả hình (alt text) | Chưa làm | `mach.md` vẫn mô tả hình cũ. |
| L03-7-02 (a): thêm "hữu hạn" vào ③ | Chưa làm | Chỉ là tinh chỉnh; giả thiết chung đã nêu ở L03-1-02. |
| L03-7-02 (b): "ứng viên thỏa thì…" ở ④ | Chưa làm | "v thỏa" vẫn chưa nói v là ứng viên. |
| L03-7-02 (c): tô khối theo lượt bấm | Không thấy | `mach.md` không đánh dấu lượt bấm trên dải khối. |
| L03-7-03 (a): khôi phục định nghĩa π ≥ π′ | Đã làm | Tốt. Gộp được vào một dòng với sup. |
| L03-7-03 (b): q_* kèm v_* = max_a q_* | Đã làm một phần | Đã có quan hệ "v = v_* = max_a q_*". Vẫn thiếu nghĩa của q_* (xem L03-7-03 bên dưới). |
| L03-7-03 (c): tách giả thiết "v thỏa đúng" khỏi định nghĩa sup | Chưa làm | Tùy chọn. |
| L03-7-04 (a): cột Dữ liệu chỉ "p, γ, v"; Bảo đảm "theo v hay q_*" | Đã làm, đúng đề xuất | Gỡ được chỗ dễ hiểu sai lớn nhất của trang. |
| L03-7-04 (b): "kiểm phần dư, tính q" | Đã làm, đúng đề xuất | Đủ bốn hàm con của listing, dùng đúng thuật ngữ "phần dư". |
| L03-7-04 (c): cột Giới hạn màu cam, thẻ "→ ③/④/tiếp theo" | Chưa làm | Nay cần hơn trước: L03-7-01 đã quy ước "cam: chỗ còn hở", nhưng cột Giới hạn vẫn màu đen. |
| L03-7-04: chú thích "② là tính chất" | Chưa làm | Tùy chọn. |
| L03-7-05: câu 2 (v_* và q_*) | Đã làm, đúng đề xuất | Kiểm phân biệt v/q theo cả hai chiều. |
| L03-7-05: câu 4 (chọn đều, γ = 1) | Đã làm, đúng đề xuất | Là tình huống mới thật. det(I − P) = 1/8 ≠ 0; kiểm ý "γ < 1 đủ nhưng không cần". |
| L03-7-05: huy hiệu ②/③/④ | Chưa làm | Tùy chọn. |
| L03-7-06: "lời giải: mục 6" | Chưa làm | Tinh chỉnh. |

---

## Kiểm trình tự NT-RL-14 cho cả bài

| Bước | Trang | Đạt |
|---|---|---|
| 1. Bài toán; giới hạn Bài 02 để lại (chọn đều: ?) | L03-1-05, L03-1-09 | ✓ |
| 2. Ví dụ chung: xe đua (CS188) | L03-1-06 | ✓ |
| 3. Ứng dụng có nguồn (Szepesvári, Bertsekas) | L03-1-08 | ✓ |
| 4. Tính chất: Bellman kỳ vọng, dạng ma trận, nghiệm duy nhất | Mạch 2, 3 | ✓ |
| 5. Ý tưởng kèm một bước tính tay (khử Gauss trên π₁) | L03-4-01 | ✓ |
| 6. Listing chia hàm con có tên | L03-4-02, L03-4-03 | ✓ |
| 7. Chạy tay hiện dần, ngay sau listing | L03-4-04 đến L03-4-06 | ✓ |
| 8. Trang "Cài đặt", không mã | L03-4-07 | ✓ |
| 9. Trang "Hội tụ" | L03-4-08 | ✓ |
| 10. Câu hỏi và bài tập; bài tổng hợp 03.14 có "Lời giải:" ở cuối mạch nội dung cuối | L03-4-09, L03-4-10; L03-6-11 đến L03-6-13 | ✓ |

- **Mạch khái niệm** (mạch 2, 3, 5, 6) đi đúng vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra. ✓
- **"Câu hỏi:" ở mỗi mạch nội dung:** L03-2-08, L03-2-10, L03-3-06, L03-3-08, L03-4-09, L03-5-06, L03-6-10. ✓
- **Ranh giới với Bài 02:** L03-1-02 chỉ dùng nhãn "Nhắc lại:". Giả thiết là γ ∈ [0, 1) và MDP hữu hạn. Sự tồn tại nghiệm chỉ dẫn nguồn (L03-5-05, L03-6-05, L03-7-03). ✓
- **Trần:** tôi đếm được 70 trang trên 7 mạch, dưới trần 72 trang và 8 mạch. Deck sát trần, nên mọi đề xuất dưới đây đều không thêm trang.
- **Lệch trình tự:** không có.

---

## Góp ý từng trang (góc nhìn sinh viên)

### L03-7-00
- Đúng NT-RL-18. Không còn góp ý.

### L03-7-01: Sơ đồ của bài
Trang này giờ là trạm dừng tốt nhất của mạch: đọc riêng chuỗi màu cam là thấy câu hỏi được đẩy tới đâu.

Còn hai tinh chỉnh:
- **(a) Nghĩa của n.** Đổi nhãn cam "n phương trình" thành "n trạng thái: n phương trình". Nhãn có 6 âm tiết nên được tính, nhưng trang còn xa trần 60. Khi đó "n³" ở L03-7-02 và L03-7-04 có nghĩa.
- **(b) Cập nhật mô tả hình trong `mach.md`** cho khớp ảnh: chú giải màu, "co chuẩn → một nghiệm", "thua từng bước ≥ 0", "∀π′", dòng "P_π, r_π" dưới mạch 3–4.

### L03-7-02: Vấn đề trung tâm
- **(a)** ③ đổi thành "hữu hạn, γ < 1: một nghiệm; bậc n³, cần p". Thêm "hữu hạn", bỏ chữ "giải", nên chỉ tăng 1 âm tiết.
- **(b)** ④ đổi thành "Tối ưu: phi tuyến; ứng viên thỏa thì tham lam theo nó tối ưu" (thêm 1 âm tiết).
- **Mật độ:** tôi đếm tay hiện khoảng 57/60 âm tiết. Sau (a) và (b) khoảng 59. Cần chạy `deck_lint.py`.
- **(c) Trực quan.** Hiện dải bốn khối chỉ lặp lại L03-7-01. Để dải mang câu trả lời, có hai cách:
  - đặt mỗi câu trả lời ①–④ ngay dưới khối cùng số, thành bốn cột, hiện theo lượt bấm. Chữ "phi tuyến" ở ④ tô màu cam, theo quy ước "chỗ còn hở" của L03-7-01;
  - hoặc giữ danh sách, nhưng ở lượt bấm k tô viền đậm khối k của dải.

  Cách nào cũng không thêm chữ.

### L03-7-03: Bảng kết quả
- **(a) Cho q_* một nghĩa, giữ nguyên số âm tiết** (sửa quan trọng nhất của mạch).
  - Dòng cuối của ô Công thức hàng ④ đổi thành: "∀s ⇒ v = v_* = max_a q_*(s, a); q_*: a đầu ấn định".
  - Cụm "tham lam theo v hay q_*" ở dòng này đã có ở cột Bảo đảm của L03-7-04, nên bỏ ở đây không mất ý.
  - Chữ "a đầu ấn định" dùng lại cách diễn đạt của L03-5-04.
- **(b) Nhỏ.**
  - Viết "v_π(s) ≥ v_π′(s) ∀s" thay cho "v_π ≥ v_π′ ∀s" để ký hiệu nhất quán.
  - Tùy chọn: ô giả thiết hàng ④ tách thành "hữu hạn, γ < 1; chứng nhận: v thỏa đúng; tồn tại: Szepesvári (2010)", để giả thiết "thỏa đúng" gắn với định lý chứng nhận, không gắn với định nghĩa sup.

### L03-7-04: Phương pháp và giới hạn
- **(a) Đồng bộ màu với L03-7-01.**
  - Tô chữ cột Giới hạn màu cam.
  - Gắn ở cuối mỗi ô một thẻ ≤ 5 âm tiết: "chọn đều: ? → ③"; "vô số chính sách → ④" (đặt sau cụm này, không đặt sau n³); "chưa tìm được ứng viên → tiếp theo".
  - Như vậy mỗi giới hạn chỉ thẳng tới hàng mà nó mở, và quy ước màu thống nhất trong cả mạch.
- **(b)** Đổi "tính q" thành "tính q_π" cho khớp ký hiệu v_π cùng hàng.
- **Mật độ:** tôi đếm tay, kể cả tiêu đề cột và ký hiệu nội dòng, được khoảng 75 âm tiết. Cần `deck_lint.py` xác nhận cách đếm chữ và ký hiệu trong ô bảng (xem Câu hỏi cho tác giả). Các sửa (a) và (b) không thêm âm tiết tính trần.

### L03-7-05: Câu hỏi tự kiểm tra
Câu 2 và câu 4 đã đổi đúng đề xuất. Bốn câu giờ phủ được: tham lam khi có hai hành động bằng nhau, phân biệt v/q, giả thiết "thỏa đúng", và "γ < 1 đủ nhưng không cần".

Còn hai điểm:
- **Câu 1 gần như nhắc lại.** L03-6-13, lượt bấm 6, đã viết đúng đáp án: "chứng nhận phủ cả chính sách trộn".
- **Kết quả ② chưa có câu nào kiểm** (tính Markov, tính dừng).

Đề xuất (tác giả chọn): thay câu 1 bằng một câu vận dụng cho ②, cùng độ dài. Ví dụ: "Thưởng của nhanh tăng theo số lần nhanh liền trước: Bellman trên Mát, Nóng còn đúng?"
- Đáp án: không, vì phần tương lai còn phụ thuộc bộ đếm, nên bổ đề tính Markov của phần tương lai không áp dụng trên trạng thái {Mát, Nóng}. Phải ghép bộ đếm vào trạng thái.
- Câu này kiểm đúng giả thiết của mục tiêu 1, trong một tình huống mới dựng trên ví dụ chung.

Tùy chọn trực quan: gắn huy hiệu ②/③/④ cuối mỗi câu để thấy câu đó kiểm kết quả nào.

### L03-7-06
- Tinh chỉnh: ghi cạnh 03.14 "lời giải: mục 6".

### L03-7-07
- Đúng luật. Không còn góp ý.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:** mục Kể lại chưa làm được đầy đủ chỉ từ mặt trang. q_* chưa có nghĩa (L03-7-03, cũng dùng ở L03-7-04 và L03-7-05). Sửa theo L03-7-03 (a).
- **Trả lời câu hỏi trung tâm:** ③ thiếu "hữu hạn"; ④ "v thỏa" chưa nói v là ứng viên (L03-7-02). Đều là tinh chỉnh câu chữ.
- **Mạch dẫn dắt:** không lệch trình tự, không còn chỗ chuyển thiếu lý do. Còn tinh chỉnh: dải khối ở L03-7-02 chỉ lặp lại L03-7-01 (L03-7-02 (c)).
- **Bảng phương pháp và giới hạn:** đủ cột, mỗi giới hạn mở hàng kế. Cột Giới hạn chưa theo quy ước màu của L03-7-01 (L03-7-04 (a)). Tinh chỉnh.
- **Liên kết ví dụ–toán:** q_* và q (L03-7-03, L03-7-04) cùng n (L03-7-01, L03-7-02, L03-7-04) chưa có nghĩa trên trang.
- **Cân bằng trực giác–chứng minh:** không có điểm trừ. Mỗi kết quả chính có từ khóa lý do trên L03-7-01; sự tồn tại chỉ dẫn nguồn, đúng luật.
- **Câu hỏi tự kiểm tra:** câu 1 nhắc lại L03-6-13, và ② chưa được kiểm (L03-7-05). Tinh chỉnh.

---

## Câu hỏi cho tác giả

1. **Bài toán tối ưu là "bài toán" hay "cải tiến" theo NT-RL-14?** L03-5-01 có tiêu đề "Bài toán: chính sách nào tốt nhất", còn L03-7-01 gắn thẻ "cải tiến" cho khối 4. Nếu đó là một bài toán, NT-RL-14 đòi một ứng dụng có nguồn riêng. Câu này đã hỏi hai vòng, chưa có trả lời. Không tính vào điểm.
2. **Trần áp cho ô bảng của trang "Tổng kết: …".** Dòng Ký hiệu ở L03-7-03 có 5 ký hiệu nội dòng; hàng ④ có ba dòng công thức; L03-7-04 có nhiều ký hiệu trong ô, và nếu tính cả chúng thì vượt 60 âm tiết theo cách tôi đếm. Nếu áp trần "≤ 4 ký hiệu nội dòng, ≤ 2 công thức hiển thị" và đếm cả chữ trong ô, mọi bảng đủ năm cột theo TB32 đều vượt, và chỉ sửa được bằng cách trái TB32. Không tính vào điểm.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích, lý do và chuỗi chỗ hở kể lại được từ L03-7-01 (đã có chú giải màu) và L03-7-07, nhưng q_* đo gì vẫn không rút ra được từ trang chiếu (L03-7-03). |
| Trả lời câu hỏi trung tâm | 9 | Mốc 9: L03-7-02 trả lời định tính, có điều kiện (Markov, dừng, γ < 1, cần p, phải thỏa phương trình), khớp câu hỏi ở L03-1-07; "hữu hạn" và "ứng viên" chỉ là tinh chỉnh. |
| Mạch dẫn dắt | 9 | Mốc 9: trình tự mười bước của cả bài đạt, mỗi trang của mạch có vai trò riêng, quy ước trên/dưới ở L03-7-01 đã có chú giải; chỉ còn tinh chỉnh ở L03-7-02. |
| Bảng phương pháp và giới hạn | 9 | Mốc 9: mỗi hàng của L03-7-04 có quy tắc (đủ bốn hàm con), dữ liệu đúng (không còn "hay q"), bảo đảm và giới hạn mở hàng kế; tô màu cột Giới hạn chỉ là tinh chỉnh. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: P_π, r_π, P_π^k, Π, định nghĩa thứ tự và π′ đã có nghĩa trên trang; còn q_*, q và n chưa có. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: mỗi kết quả chính có từ khóa lý do trên L03-7-01 (tách bước đầu; co chuẩn; trộn ≤ cực đại rồi cộng dồn Neumann); sự tồn tại chỉ dẫn nguồn, đúng luật. |
| Câu hỏi tự kiểm tra | 9 | Mốc 9: có câu khái niệm (câu 2) và câu vận dụng sang tình huống mới (câu 3, câu 4), mỗi câu kiểm một giả thiết hay một phân biệt; câu 1 trùng L03-6-13 và ② chưa được kiểm chỉ là tinh chỉnh. |
