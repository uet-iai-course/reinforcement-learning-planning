# Nhận xét của Claude CLI (thay Codex): mạch 6 "Phương trình Bellman tối ưu", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `764dc98` cộng thay đổi chưa commit; 14 trang (L03-6-00, L03-6-01, L03-6-02, L03-6-03, L03-6-04, L03-6-05, L03-6-06, L03-6-07, L03-6-08, L03-6-09, L03-6-10, L03-6-11, L03-6-12, L03-6-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Phương trình Bellman tối ưu" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html#/6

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
Ảnh đính kèm là 14 trang của phần này, đúng thứ tự trình chiếu (L03-6-00, L03-6-01, L03-6-02, L03-6-03, L03-6-04, L03-6-05, L03-6-06, L03-6-07, L03-6-08, L03-6-09, L03-6-10, L03-6-11, L03-6-12, L03-6-13), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-6-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sửa: Mạch 6 "Phương trình Bellman tối ưu" (L03-6-00 … L03-6-13)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 5 cho thấy $\pi_1$ lớn nhất trong bốn chính sách tất định. Nhưng chính sách tối ưu phải không kém vô số chính sách ngẫu nhiên, tức cả phần trong hình vuông. Giải hệ cho từng chính sách chỉ chạm được bốn góc, nên cần một cách kiểm một ứng viên thay vì giải từng hệ (L03-6-01). Mạch này thay "trung bình theo $\pi$" bằng "cực đại theo hành động" để được phương trình Bellman tối ưu (6-02), rồi kiểm rằng giá trị của $\pi_1$ thỏa phương trình đó (6-03). Định lý nói chính sách tham lam theo một nghiệm là tối ưu (6-05), nên $\pi_1$ được chứng nhận trên cả hình vuông (6-08). Mạch dừng ở giới hạn: có cực đại thì không giải một hệ tuyến tính được, mà phải thử $|\mathcal A|^n$ hệ (6-09).

Từ mặt trang, ý 1 kể lại được. Chỉ còn một chỗ mờ: kết luận "kiểm một ứng viên thì rẻ, còn tìm ứng viên thì đắt" phải tự rút ra từ bảng ở 6-09. Trang không nói thẳng câu này.

### 2. Phương pháp xuất hiện

**(a) Chứng nhận tối ưu (L03-6-03, 6-05, 6-06, 6-08, 6-10)**
- *Ý tưởng:* không so với từng chính sách. Chỉ kiểm một giá trị đề xuất: nếu luôn chọn hành động tốt nhất thì nó có tự khớp với chính nó không.
- *Các bước bằng lời:*
  1. Lấy giá trị của chính sách tốt nhất đang có, giải bằng ĐÁNH-GIÁ-GIẢI-HỆ, làm ứng viên.
  2. Với mỗi cặp trạng thái–hành động, tính thưởng một bước cộng giá trị ứng viên của trạng thái kế đã chiết khấu, trung bình theo môi trường (TÍNH-Q).
  3. Ở mỗi trạng thái, lấy số lớn nhất rồi trừ cho giá trị ứng viên. Phần dư bằng 0 ở mọi trạng thái thì ứng viên thỏa phương trình.
  4. Chọn ô lớn nhất của mỗi hàng. Chính sách đó tối ưu.
- *Vì sao giải được vấn đề:*
  - Chính sách tham lam nhận đúng ứng viên làm giá trị của nó, vì nghiệm của hệ Bellman là duy nhất.
  - Mọi chính sách khác, ở mỗi bước, chỉ lấy trung bình các $q$. Trung bình không vượt cực đại, nên mỗi bước thua một lượng không âm.
  - Các phần thua được chiết khấu rồi cộng dồn với trọng số không âm, nên tổng vẫn không âm. Hình cột ở 6-06 cho thấy điều này.
- **Không rút ra được từ trang chiếu (L03-6-06):**
  - $u=(0{,}375;\,6{,}25)$ không có đường tính trên trang. Trang không nói $u(\mathrm M)=3{,}5-3{,}125$, tức đúng khoảng cách "3,125 ≤ 3,5" trên cây ở 6-02.
  - Hình cột chỉ có nhãn công thức "cột: $\gamma^k(P^ku)(\mathrm M)$". Không có chữ nào nói mỗi cột là phần thua ở bước $k$.
  - Cột $k=1$ cao hơn cột $k=0$. Sinh viên không biết vì sao: lý do là xe sang Nóng với xác suất ¼, mà ở đó thua 6,25.
  - Đẳng thức thứ hai ở dòng (3) cần thế $r_{\pi'}=(I-\gamma P_{\pi'})v_{\pi'}$. Nhãn "phần dư hệ $\pi'$" chỉ gợi ý, không nói ra.
- *Khác phương pháp trước:* ĐÁNH-GIÁ-GIẢI-HỆ giải một hệ cho một chính sách. Phép kiểm này chỉ cần một lần TÍNH-Q và một lần lấy cực đại, lại phủ được cả chính sách ngẫu nhiên. Đổi lại, nó phải có sẵn ứng viên.

**(b) Đọc chính sách từ $q_*$ (6-04, 6-07, 6-08):** chọn ô lớn nhất trong mỗi hàng, không cần $p$. Phần này kể lại được.
- Trang 6-04 không nói được làm gì khi hai hành động cùng đạt cực đại. Chính tình huống này xuất hiện ở 6-13 (γ = 0,5: "cả hai") và ở câu tự kiểm tra 7-05.

**(c) Giải trực tiếp phương trình tối ưu (giới hạn, 6-09):** vế phải ở Mát là đường bao trên của hai đường thẳng, gãy tại 6,5. Nghiệm là giao điểm của đường bao với $y=x$. Phương trình hai đường ghi trên hình nên số 6,5 tính lại được.
- **Không rút ra được (L03-6-09):**
  - Vì sao mỗi hệ ứng với một chính sách tất định. Đây là lý do số hệ bằng $|\mathcal A|^n$, và "xe đua 4" là bốn góc của 6-01.
  - Giải xong một hệ thì nhận ra nghiệm đúng bằng cách nào. Trên hình, $y=x$ cắt đường chậm tại (2; 2). Điểm này nằm dưới đường bao nên bị loại, nhưng trang không ghi nhãn cho nó.
  - Câu dẫn "GIẢI-TUYẾN-TÍNH không áp được" có vẻ trái với bảng ngay bên cạnh, vì bảng ghi mỗi hệ tốn $\tfrac23n^3$, tức vẫn giải tuyến tính.

### 3. Công thức chính

- **Phương trình Bellman tối ưu (6-02):**
  - $v_*(s)$: giá trị tốt nhất xuất phát từ $s$.
  - $\max_a$ (1): chọn hành động tốt nhất, thay cho trung bình theo $\pi$.
  - $\sum p$ (2): môi trường vẫn ngẫu nhiên, nên vẫn lấy trung bình theo trạng thái kế.
  - Lá $r+\gamma v(s')$: thưởng cộng giá trị kế đã chiết khấu. Các số 2,75; 3,75; 3,25 dẫn tới 3,5 ở cây phải và 3,125 ở cây trái.
  - Kể lại được đầy đủ.
- **Chính sách tham lam (6-04):** chỉ đặt xác suất lên các hành động đạt cực đại. Ví dụ ngắn "$\pi_1$" kể lại được nếu nhìn lại các ô tô vàng ở 6-03.
- **Định lý chứng nhận (6-05):**
  - (a) Giá trị của chính sách tham lam bằng ứng viên.
  - (b) Không chính sách nào vượt ứng viên.
  - (c) Ứng viên chính là $v_*$.
  - Còn phải đoán một chỗ: vì sao 6-02 viết thẳng "$v_*$ thỏa phương trình", và vì sao 6-07 lấy điều đó làm giả thiết. Lý do là "nghiệm tồn tại" cộng với (c), nhưng hai mảnh này không được nối trên trang nào.
- **Ý tưởng chứng minh (6-06):**
  - Dòng (1), (2), (4) kể lại được.
  - Dòng thay số cho chọn đều khớp với $v_{\text{đều}}\approx(1{,}41;-4{,}94)$ ở 4-09. Tôi đã kiểm: $3{,}5-1{,}41=2{,}09$ và $2{,}5+4{,}94=7{,}44$.
  - Các cột 0,375; 0,92; 0,45; 0,20; 0,08 đúng với $P_{\text{đều}}=\begin{pmatrix}¾&¼\\¼&¼\end{pmatrix}$.
  - Chỗ thiếu: đường tính của $u$ (xem ý 2).
- **Phương trình cho $q_*$ (6-07):** kể lại được. Bảng số ở 6-08 trùng bảng TÍNH-Q ở 6-03, nhưng trang không nói lý do: $v_{\pi_1}=v_*$.
- **Câu hỏi chi phí (6-10):**
  - Đề bài nay rõ: thưởng nào cũng trừ 13, ứng viên là giá trị của luôn nhanh.
  - Tôi đã kiểm bảng $q$: $-12+\tfrac12(-\tfrac{67}3)\approx-23{,}17$, và $-12+\tfrac12\bigl(\tfrac12(-\tfrac{67}3)+\tfrac12(-23)\bigr)\approx-23{,}33$. Cả hai đúng.
  - **Không rút ra được:** vì sao trừ cùng một hằng số lại đổi chính sách tối ưu. Lý do là trạng thái kết thúc Quá nhiệt chặn chi phí, còn luôn chậm thì chịu phạt mãi: $-12/(1-\tfrac12)=-24<-23$.
- **Lời giải bài tổng hợp (6-13):**
  - Hai giá trị $1/(1-\gamma^2)$ và $2\gamma/(1-\gamma^2)$ kể lại được: sau hai bước xe về gốc nên nhân $\gamma^2$. Bảng số đúng.
  - Dòng hiệu $q$ kể lại được.
  - Diễn giải "hiệu không chứa $v(\mathrm G)$" chưa nói vì sao điều này quan trọng: hành động tham lam như nhau với mọi ứng viên, nên theo định lý, kết luận đúng trên mọi chính sách, kể cả chính sách trộn.

---

## Đối chiếu với nhận xét trước

| Trang | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| 6-01 | Nêu kế hoạch "kiểm ứng viên, không giải từng hệ"; bỏ nhãn "Tối ưu:" | Đã làm đúng chữ | Tốt: đã thấy ý đồ ngay từ trang mở mạch. Trang ở sát trần 30 âm tiết. |
| 6-02 | Đổi thứ tự hiện thành cây → Trực quan → công thức | Đã làm | Tốt |
| 6-02 | Cây trái chọn đều có ½, ½, "= 3,125", "3,125 ≤ 3,5" | Đã làm | Tốt. Hình nay mang luôn dòng (2) của chứng minh. Nhãn "chọn đều = 3,125" dễ bị nhầm với $v_{\text{đều}}(\mathrm M)\approx1{,}41$ ghi ở 6-08. |
| 6-02 | Nhãn "ứng viên v = v_π1"; bỏ dòng "Tại Nóng…" | Đã làm | Tốt |
| 6-03 | Tô ô lớn nhất; "Kết luận: phần dư … bằng 0" | Đã làm; thêm câu dẫn "TÍNH-Q, rồi lấy cực đại" | Tốt hơn đề xuất: phép kiểm nay có tên thủ tục. |
| 6-04 | Thêm ví dụ | Làm một phần ("Tham lam theo $v_{\pi_1}$ là $\pi_1$") | Còn quá gọn: không ghi "nhanh ở Mát, chậm ở Nóng". |
| 6-05 | "Trực quan." đặt trước định lý | Làm một phần (bỏ vế "mỗi bước thua một phần không âm") | Thứ tự đã đúng. Vế bị bỏ đã có hình cột ở 6-06 đảm nhận. |
| 6-06 | Sửa nhãn (1), (3) | Đã làm, nhãn (3) rút gọn | Nhãn (1) tốt. Nhãn (3) chưa nêu phép thế $r_{\pi'}$. |
| 6-06 | Hình "thua từng bước" và dòng số cho chọn đều | Đã làm; thêm "Lưu ý: dòng (4) cần $P^k\ge0$" | Tốt, số đúng. Còn thiếu đường tính của $u$ và chữ cắt nghĩa cho cột. |
| 6-08 | Bỏ hoặc giải thích dòng γ = 0,9; ghi số ở tâm hình | Đã bỏ dòng; đã ghi ≈ (1,41; −4,94) | Tốt |
| 6-09 | Câu dẫn mới, bảng ba hàng, phương trình hai đường | Đã làm | Tốt, mật độ đã về khoảng 29/30. Mối nối "mỗi nhánh một hệ → $|\mathcal A|^n$" vẫn còn ngầm. |
| 6-10 | Sửa đề; bảng $q$ | Đã làm | Tốt |
| 6-10 | "Diễn giải:" vì sao chi phí đổi chính sách | Chưa làm | Còn là chỗ chuyển thiếu lý do. |
| 6-13 | Bỏ câu thừa, rút câu mở, thêm Diễn giải | Đã làm | Diễn giải chưa nối với định lý. Bố cục: dòng hiệu nằm dưới cùng, sau Diễn giải là câu nhắc tới nó. |
| Câu hỏi cho tác giả 1–2 | Khối KIỂM-TỐI-ƯU; bài tổng hợp trên xe đua | Chưa thấy trả lời | Nhắc lại ở cuối báo cáo. |

Nhìn chung, bản sửa làm được gần hết đề xuất, đa số làm đúng chữ hoặc tốt hơn. Bốn chỗ chưa xong là 6-10 (lý do), 6-06 (đường tính của $u$), 6-09 (nhánh ↔ chính sách) và 6-13 (nối với định lý).

---

## Kiểm trình tự NT-RL-14 cho Bài 03

Phần này chỉ để đối chiếu. Điểm chỉ chấm mạch 6.

| Bước | Vị trí | Nhận xét |
|---|---|---|
| 1. Bài toán, giới hạn của Bài 02 | L03-1-05 (ô "?" của chọn đều), L03-1-09 | Đạt |
| 2. Ví dụ chung xe đua | L03-1-06, nguồn CS188 | Đạt |
| 3. Ứng dụng có nguồn | L03-1-08: tồn kho (Szepesvári), backgammon (Bertsekas) | Đạt. Backgammon được dùng lại ở 6-09. |
| 4. Tính chất | Mạch 2, mạch 3 | Đạt |
| 5. Ý tưởng kèm một bước tính tay | L03-4-01 | Đạt |
| 6. Listing, hàm con có tên | L03-4-02, 4-03 | Đạt |
| 7. Chạy tay hiện dần | L03-4-04 → 4-06 | Đạt |
| 8. Cài đặt (không mã) | L03-4-07 | Đạt |
| 9. Hội tụ | L03-4-08 | Đạt |
| 10. Cải tiến và bài tập | Mạch 5–6; Câu hỏi 6-10; bài tập 6-11; bài tổng hợp có lời giải 6-12/6-13, cuối mạch nội dung cuối | Đạt. Mạch 6 không có listing hay dòng đổi (bài khái niệm được miễn, xem Câu hỏi cho tác giả). |

**Trình tự trong mạch 6** (vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra):
- Vấn đề: 6-01, có kế hoạch.
- Ví dụ có số và trực giác: 6-02. Cây có số hiện trước câu "Trực quan." một lượt bấm. Câu đó là chú thích của cây nên tôi không coi là lệch.
- Phát biểu: 6-02 (phương trình), 6-04, 6-05.
- Ví dụ có số đầy đủ: 6-03.
- Vận dụng: 6-08 và 6-10.
- Kiểm tra: "Câu hỏi:" ở 6-10.
- Hai chỗ lệch của bản trước (6-02 và 6-05) đã sửa. Không còn chỗ lệch trình tự.

**Ranh giới với Bài 02:** đạt.
- Mạch 6 không định nghĩa lại MDP, lợi tức, $v_\pi$, $q_\pi$.
- Giả thiết chung là MDP hữu hạn và $\gamma<1$, nêu ở 1-02.
- Sự tồn tại nghiệm chỉ dẫn nguồn (Szepesvári, 2010) ở 6-05, không chứng minh.

---

## Phân tích từng trang và đề xuất

Số âm tiết là ước lượng; cần đếm lại bằng `deck_lint.py`.

**L03-6-01.** Đạt. Trang ở sát trần 30 âm tiết của trang có hình, nên không thêm gì.

**L03-6-02.**
- Đổi nhãn gốc cây trái "chọn đều" thành "đều một bước". Như vậy 3,125 không bị nhầm với $v_{\text{đều}}(\mathrm M)\approx1{,}41$ ở 6-08.
- Bù âm tiết bằng cách rút "(2) môi trường: vẫn trung bình" thành "(2) môi trường: trung bình". Trang đang khoảng 30/30.

**L03-6-03.** Đạt.

**L03-6-04.** Trang thưa, khoảng 20 âm tiết.
- Viết đủ ví dụ: "Ví dụ. Tham lam theo $v_{\pi_1}$: nhanh ở Mát, chậm ở Nóng, chính là $\pi_1$."
- Thêm "Lưu ý: nhiều hành động cùng đạt cực đại thì trộn tùy ý." Dòng này chuẩn bị cho "cả hai" ở 6-13 và cho câu tự kiểm tra 7-05.
- Tổng khoảng 36/40. Không thêm ký hiệu nội dòng mới ngoài $v_{\pi_1}$, $\pi_1$ đã có.

**L03-6-05 / L03-6-07.** Chỗ cần nối là "$v_*$ thỏa phương trình". Đề xuất đặt ở 6-07, vì 6-05 đã đủ 4 ký hiệu nội dòng và khoảng 34 âm tiết.
- Sửa câu mở của 6-07 thành "Hệ quả. Giả thiết chung; nghiệm tồn tại nên theo (c), $v_*$ thỏa phương trình tối ưu và:". Câu này thêm khoảng 6 âm tiết, không thêm ký hiệu.
- Nhờ câu này, cách viết ở 6-02 có lý do, và sinh viên thấy được nghiệm là duy nhất.

**L03-6-06.** Vẫn là chỗ cần sửa nhiều nhất, nhưng nay chỉ còn tinh chỉnh.
- Viết "$\pi'$ = chọn đều:" thay cho "Chọn đều:".
- Thêm dòng đầu vào khối thay số: $u(\mathrm M)=3{,}5-3{,}125=0{,}375$. Dòng này nằm trong cùng khối căn lề nên vẫn chỉ 2 công thức hiển thị. Nó nối thẳng với cây ở 6-02.
- Đổi nhãn trục hình cột từ "cột: $\gamma^k(P^ku)(\mathrm M)$" thành "thua ở bước $k$, đã chiết khấu".
- Tùy chọn: ghi trên cột $k=1$ "¼ sang Nóng, thua 6,25".
- Tổng khoảng 32/40. Nhãn dài hơn 5 âm tiết đã được tính.
- Nhãn (3): nếu còn chỗ, đổi thành "(3) phần dư hệ $\pi'$; thế $r_{\pi'}$ từ hệ $\pi'$".

**L03-6-07.** Tùy chọn: thêm một cây cập nhật cho $q_*(\mathrm M,\mathrm{nh})$, đối xứng với cây phải ở 6-02.
- Gốc là chấm (M, nh), hai nhánh ½ · +2 tới lá M và lá N.
- Dưới lá M có hai chấm hành động 2,75 và 3,5 nối bằng cung max, cho 3,5. Dưới lá N có 2,5 và −10, cung max cho 2,5.
- Gốc ghi "= 2 + ½(½·3,5 + ½·2,5) = 3,5".
- Hình này cho phương trình thứ hai một dòng thay số và vẽ được cấu trúc "cực đại ở tầng dưới".
- Để vừa trần 30, bỏ câu "Thế đẳng thức thứ hai vào đẳng thức đầu.", vì hình đã thể hiện phép thế.

**L03-6-08.** Thêm câu "$q_*=q_{\pi_1}$ vì $v_{\pi_1}=v_*$; ô lớn nhất mỗi hàng cho $\pi_1$." Trang khoảng 28/30, có đúng 4 ký hiệu nội dòng. Câu này cho biết bảng lấy từ đâu và cách đọc chính sách.

**L03-6-09.**
- Câu dẫn: "Cực đại làm vế phải gãy: kiểm ứng viên rẻ, tìm ứng viên phải thử từng nhánh." Câu này nói ra kết luận "kiểm thì rẻ, tìm thì đắt" và bỏ mâu thuẫn với chữ "không áp được".
- Hàng đầu của bảng: "Số hệ = số chính sách tất định | $|\mathcal A|^n$ (xe đua 4)".
- Trên hình, ghi nhãn ngắn (≤ 5 âm tiết, không tính) tại giao điểm (2; 2): "hệ chậm: dưới bao". Như vậy sinh viên thấy giải từng hệ rồi phải loại nghiệm sai.
- Nếu vượt trần 30, rút "(xe đua 4)" thành "(4)".

**L03-6-10.** Thêm lý do và cắt chữ cho vừa trần 40:
- Lời giải: "nhanh, cả ở Mát: luôn nhanh tối ưu."
- Thêm "Diễn giải: Quá nhiệt chặn chi phí; luôn chậm chỉ được $-24$."
- Tổng khoảng 40/40.

**L03-6-12.** "γ = 0, 0,9 và 0,5" dễ đọc nhầm, vì dấu phẩy vừa ngăn các giá trị vừa là dấu thập phân. Viết "γ = 0; 0,9; 0,5", như cách các vector trong bài dùng dấu chấm phẩy.

**L03-6-13.**
- Xếp hàng bảng theo γ tăng dần: 0 → trái; 0,5 → cả hai; 0,9 → phải. Sinh viên thấy ngay điểm đổi tại ½.
- Đưa dòng hiệu $q$ lên ngay dưới hai dòng Bellman, trước bảng. Như vậy "Diễn giải: hiệu …" đứng sau công thức mà nó nhắc tới.
- Sửa Diễn giải: "hiệu không chứa $v(\mathrm G)$: tham lam như nhau với mọi ứng viên; dấu $1-2\gamma$ quyết định." Khoảng 37/40.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:** kết luận "kiểm rẻ, tìm đắt" chỉ ngầm ở 6-09. Mục Kể lại còn chỗ "không rút ra được" (6-06, 6-09), nên tiêu chí này chưa được 9.
- **Hiểu trực quan thuật toán:**
  - 6-06: phần thua mỗi bước $u$ không có đường tính, cột chỉ có nhãn công thức.
  - 6-09: chưa thấy nhánh ↔ chính sách tất định, chưa thấy cách loại nghiệm sai.
- **Mạch dẫn dắt:**
  - 6-10: trang thiếu lý do vì sao chi phí đổi chính sách.
  - 6-13: Diễn giải chưa nối với định lý; công thức nằm sau câu nhắc tới nó.
  - Không còn chỗ lệch trình tự.
- **Trực quan hóa:**
  - 6-07: cấu trúc "cực đại ở tầng dưới" chưa được vẽ.
  - 6-09: giao điểm (2; 2) chưa có nhãn.
  - 6-06: hình cột phải đọc kèm công thức.
- **Liên kết ví dụ–toán:**
  - $u$ ở 6-06 không có đường tính.
  - Bảng $q_*$ ở 6-08 không nói lấy từ đâu.
  - 6-07 không có dòng thay số.
- **Cân bằng trực giác–chứng minh:** "$v_*$ thỏa phương trình" được viết ở 6-02 và dùng làm giả thiết ở 6-07. Lý do (tồn tại cộng với (c)) bị tách ra, không nối trên trang nào.
- **Từ lý thuyết đến thuật toán:**
  - 6-09: mối nối "mỗi nhánh một hệ → $|\mathcal A|^n$" còn ngầm.
  - Phép kiểm đòi phần dư bằng 0 đúng, còn KIỂM-PHẦN-DƯ dùng dung sai $\eta$. Mạch không nói phải xử lý ra sao; câu tự kiểm tra ở 7-05 mới chạm tới. Đây là tinh chỉnh.

## Câu hỏi cho tác giả

1. Lần trước tôi hỏi về khối `<pre>` KIỂM-TỐI-ƯU khoảng 5 dòng: TÍNH-Q; phần dư $\max_a q-v$ là dòng đổi được tô so với KIỂM-PHẦN-DƯ; ngưỡng $\eta$; đọc $\arg\max$. Quyết định NT-RL-17 miễn khối này cho bài khái niệm, nên tôi không trừ điểm. Nếu thêm, khối này sẽ gom các bước đang rải ở 6-03, 6-08 và 6-10, và trả lời luôn câu hỏi về $\eta$. Tác giả có muốn thêm không?
2. Bài tổng hợp 6-12/6-13 dùng MDP ba trạng thái của Sutton và Barto, khác ví dụ chung (TB25). Tôi coi đây là bài của tệp bài tập nên không trừ điểm. Tác giả có giữ như vậy không?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8–9: 6-01 nêu vấn đề và kế hoạch, 6-09 nêu giới hạn, nhưng "kiểm rẻ, tìm đắt" còn ngầm và mục Kể lại còn chỗ chưa rút ra được nên chưa đạt 9. |
| Hiểu trực quan thuật toán | 8,5 | 8–9: phép chứng nhận kể được bằng lời và có lý do, có hình cột, nhưng phần thua $u$ ở 6-06 không có đường tính và quan hệ nhánh–chính sách ở 6-09 còn phải đoán. |
| Mạch dẫn dắt | 8,5 | 8–9: trình tự đã đúng và không còn trang thừa; còn chỗ chuyển thiếu lý do ở 6-10 và lời giải 6-13 chưa nối với định lý. |
| Trực quan hóa | 8,5 | 8–9: cây so trung bình với cực đại, hình vuông chính sách, hình cột và đồ thị gãy mang ý chính; còn 6-07 chưa vẽ, hình cột phải đọc kèm công thức. |
| Liên kết ví dụ–toán | 8,5 | 8–9: phương trình tối ưu và chứng minh đã có dòng thay số đúng trên xe đua; còn $u$ (6-06) và bảng $q_*$ (6-08) chưa có đường tính, nên ý 3 chưa đầy đủ. |
| Cân bằng trực giác–chứng minh | 8,5 | 8–9: định lý có trực quan, ý tưởng chứng minh và số minh họa, tồn tại chỉ dẫn nguồn đúng luật; còn thiếu bước nối "tồn tại + (c) ⇒ $v_*$ thỏa phương trình". |
| Từ lý thuyết đến thuật toán | 8,5 | 8–9: thấy định lý sinh ra phép kiểm "TÍNH-Q rồi lấy cực đại", có vận dụng ở 6-10; còn mối nối "mỗi nhánh một hệ → $|\mathcal A|^n$" ở 6-09 ngầm. |
