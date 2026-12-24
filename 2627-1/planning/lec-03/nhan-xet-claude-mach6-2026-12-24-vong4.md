# Nhận xét của Claude CLI (thay Codex): mạch 6 "Phương trình Bellman tối ưu", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `2467396` cộng thay đổi chưa commit; 14 trang (L03-6-00, L03-6-01, L03-6-02, L03-6-03, L03-6-04, L03-6-05, L03-6-06, L03-6-07, L03-6-08, L03-6-09, L03-6-10, L03-6-11, L03-6-12, L03-6-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-24-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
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
# Nhận xét bản sửa mạch 6 "Phương trình Bellman tối ưu" (L03-6-00 … L03-6-13)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 5 chỉ cho thấy $\pi_1$ không kém năm chính sách đã liệt kê. Muốn gọi nó là tối ưu thì phải so với vô số chính sách ngẫu nhiên, tức mọi điểm trong hình vuông ở L03-6-01. Liệt kê rồi giải hệ cho từng chính sách chỉ chạm được bốn góc, nên cần một cách khác: kiểm một ứng viên $v$.

Mạch đi theo thứ tự sau:
- đổi "trung bình theo $\pi$" thành "cực đại theo $a$" để được phương trình tối ưu (6-02);
- kiểm thấy $v_{\pi_1}$ thỏa phương trình đó (6-03);
- định nghĩa chính sách tham lam (6-04);
- định lý: tham lam theo một nghiệm thì tối ưu (6-05, 6-06); từ đó có phương trình cho $q_*$ (6-07);
- chứng nhận $\pi_1$ trên cả hình vuông (6-08);
- dừng ở giới hạn (6-09): kiểm một ứng viên thì rẻ, còn tìm ứng viên thì phải thử từng nhánh, tức $|\mathcal A|^n$ hệ.

Toàn bộ ý 1 kể lại được từ 6-01 và 6-09.

### 2. Phương pháp xuất hiện

**(a) Chứng nhận tối ưu, tức kiểm một ứng viên (6-03, 6-05, 6-06, 6-08, 6-10)**
- *Ý tưởng:* không so với từng chính sách. Chỉ kiểm xem giá trị đề xuất có khớp lại với chính nó không, khi ở mỗi trạng thái luôn chọn hành động tốt nhất.
- *Các bước bằng lời:*
  1. Lấy giá trị của chính sách tốt nhất đang có làm ứng viên.
  2. Với mỗi cặp trạng thái–hành động, tính thưởng một bước cộng giá trị ứng viên ở trạng thái kế đã chiết khấu, lấy trung bình theo môi trường (TÍNH-Q).
  3. Ở mỗi trạng thái, lấy số lớn nhất rồi trừ ứng viên. Nếu phần dư bằng 0 ở mọi nơi thì ứng viên thỏa phương trình.
  4. Ở mỗi hàng, chọn ô lớn nhất. Chính sách đó tối ưu.
- *Vì sao giải được vấn đề:*
  - Chính sách tham lam có hệ của riêng nó, và ứng viên là nghiệm duy nhất của hệ đó.
  - Một chính sách khác, ở mỗi bước, chỉ lấy trung bình các $q$, mà trung bình không vượt cực đại. Vậy ở mỗi bước nó thua một lượng không âm.
  - Các phần thua được chiết khấu rồi cộng dồn với trọng số không âm. Hình cột ở 6-06 nay tách được phần thua theo trạng thái xe đang ở: cột $k=1$ cao hơn cột $k=0$ vì phần lớn là phần thua ở Nóng.
- *Khác phương pháp trước:* ĐÁNH-GIÁ-GIẢI-HỆ giải một hệ cho một chính sách. Phép kiểm chỉ cần một lần TÍNH-Q và một lần lấy cực đại, mà phủ được cả chính sách ngẫu nhiên. Đổi lại, phải có sẵn ứng viên.
- **Không rút ra được từ trang chiếu (L03-6-06):** dòng $u=(3{,}5-3{,}125;\ 2{,}5+3{,}75)$.
  - Trang vừa định nghĩa "$u$: cực đại trừ trung bình", nhưng thành phần Nóng lại viết bằng phép cộng.
  - Trong mạch này, số 3,75 duy nhất sinh viên đã thấy là lá Mát của nhánh nhanh trên cây 6-02. Sinh viên dễ lấy nhầm số đó.
  - Đường tính đúng là "trung bình ở Nóng $=\tfrac12\cdot2{,}5+\tfrac12\cdot(-10)=-3{,}75$". Đường này không có trên trang nào.
  - Thành phần Mát thì nối được với gốc 3,125 của cây 6-02, nên hai thành phần trên cùng một dòng không đối xứng nhau.

**(b) Đọc chính sách từ $q_*$ (6-04, 6-07, 6-08):** ở mỗi hàng chọn ô lớn nhất, không cần hàm động lực. Kể lại được trọn.
- 6-08 nay nói rõ "$v_*=v_{\pi_1}$ nên $q_*=q_{\pi_1}$".
- 6-08 có thêm dòng thay số cho phương trình thứ hai của $q_*$.

**(c) Giải trực tiếp phương trình tối ưu (giới hạn, 6-09)**
- Ở Mát, vế phải là đường bao trên của $1+x/2$ và $2{,}625+x/4$, gãy tại 6,5.
- Nghiệm là giao điểm với $y=x$, tại 3,5. Nghiệm của hệ chậm là (2; 2), nằm dưới đường bao nên bị loại.
- Mỗi nhánh của đường bao là một hệ, ứng với một chính sách tất định, nên có $|\mathcal A|^n$ hệ.
- Kể lại được. Chỉ có chữ "rẻ" trong "kiểm ứng viên rẻ" là chưa có con số.

### 3. Công thức chính

- **Phương trình Bellman tối ưu (6-02).** Kể lại được trọn.
  - $\max_a$ (1): chọn hành động tốt nhất, thay cho trung bình theo $\pi$.
  - $\sum p$ (2): môi trường vẫn ngẫu nhiên nên vẫn lấy trung bình.
  - Lá $r+\gamma v(s')$ cho 2,75; 3,75; 3,25. Lấy cực đại được 3,5; trung bình đều một bước được 3,125.
- **Chính sách tham lam (6-04).** Kể lại được với chính sách tất định. Chữ "chỉ chọn hành động trong arg max" chưa cho thấy có được trộn các hành động hòa hay không. Ý này cần cho "cả hai" ở 6-13 và câu 1 ở 7-05 (xem đề xuất).
- **Định lý chứng nhận (6-05).** (a) tham lam nhận đúng ứng viên; (b) không chính sách nào vượt ứng viên; (c) ứng viên là $v_*$. Kể lại được.
- **Ý tưởng chứng minh (6-06).**
  - Dòng (1), (2), (4) kể lại được.
  - Đẳng thức thứ hai ở dòng (3) nối được với "phần dư $=A(v-v_\pi)$" đã có ở 4-05.
  - Đã kiểm lại các số: cột 0,375 | 0,92 (Mát 0,14, Nóng 0,78) | 0,45 | 0,20 | 0,08 khớp với $P_{\text{đều}}=\bigl(\begin{smallmatrix}3/4&1/4\\1/4&1/4\end{smallmatrix}\bigr)$, tổng xấp xỉ 2,09.
  - Thiếu đường tính $u(\mathrm N)$ (xem ý 2a).
  - Hình không ghi "xuất phát từ Mát". Sinh viên phải tự nhận ra 2,09 là thành phần Mát.
- **Phương trình cho $q_*$ (6-07, 6-08).** Kể lại được trọn.
  - Câu "Thế $v_*(s')=\max_{a'}q_*(s',a')$ vào dòng đầu" nay rõ.
  - Dòng thay số ở 6-08 đúng: $2+\tfrac12(\tfrac12\cdot3{,}5+\tfrac12\cdot2{,}5)=3{,}5$.
- **Câu hỏi 6-10.** Kể lại được.
  - Đã kiểm bảng: $-23{,}17$; $-22{,}33$; $-23{,}33$; $-23$ đều đúng.
  - $-24$ nay có đường tính. Sinh viên so được $-23$ (kết thúc ở Quá nhiệt, giá trị 0, đã biết từ 1-06) với $-24$ (chịu phạt mãi).
- **Lời giải tổng hợp (6-13).** Kể lại được.
  - Hai giá trị kể được nhờ "hai bước" về gốc.
  - Trong hiệu $1-2\gamma$, $v(\mathrm G)$ triệt tiêu, nên tham lam ở gốc không phụ thuộc ứng viên. Câu "chứng nhận phủ cả chính sách trộn" nay nối được với định lý 6-05.
  - Còn một chỗ phải đoán nhẹ: dòng hiệu bỏ bước trung gian $\gamma\cdot0$ và $\gamma\cdot2$, nên không cùng dạng với hai dòng trên.

---

## Đối chiếu với nhận xét trước

| Trang | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| 6-04 | "chỉ đặt xác suất lên các hành động trong" | Chưa làm | Vẫn cần cho "cả hai" (6-13) và câu 1 ở 7-05. |
| 6-06 | $u(\mathrm N)=2{,}5-(-3{,}75)$, nguồn từ bảng 6-03 | Làm một phần, lệch | Viết thành "$2{,}5+3{,}75$": mất phép trừ, mất nguồn, và trùng với lá 3,75 ở 6-02. Đây là chỗ hỏng duy nhất còn lại trong mục Kể lại. |
| 6-06 | Cột chồng hai màu "ở Mát / ở Nóng" | Đã làm | Tốt: số đúng, thấy được vì sao cột 1 cao nhất. Còn thiếu "từ Mát" và một nhãn đường tính ở cột 1 (xem đề xuất). |
| 6-06 | Nhãn (3) nêu phép thế $r_{\pi'}$ (tùy chọn) | Chưa làm | Chấp nhận được, vì 4-05 đã có "phần dư $=A(v-v_\pi)$". |
| 6-07 | "Thế $v_*(s')=\max_{a'}q_*(s',a')$ vào …" | Đã làm | Tốt. |
| 6-07 | Sơ đồ cập nhật cho $q_*$ (tùy chọn) | Chưa làm | Xem mục Trực quan hóa. |
| 6-08 | "Diễn giải: $v_*=v_{\pi_1}$ nên $q_*=q_{\pi_1}$"; bỏ "Bảng:" | Đã làm | Tốt. |
| 6-08 | Dòng thay số cho phương trình $q_*$ | Đã làm | Tốt: đóng chỗ hổng Liên kết ví dụ–toán của vòng trước. |
| 6-09 | Kiểm lint (khoảng 33/30) | Không thấy đổi | Vẫn cần `deck_lint.py` xác nhận. |
| 6-10 | Bỏ "(ĐÁNH-GIÁ-GIẢI-HỆ)"; Diễn giải có đường tính $-24$ | Đã làm | Tốt. "Quá nhiệt cắt phạt" hơi cụt, nhưng kể lại được. |
| 6-13 | Diễn giải nối với định lý | Đã làm, bản gọn | Tốt. Mới phát sinh: công thức $1-2\gamma$ bị ngắt dòng giữa chừng ("$1-$" / "$2\gamma$"). |
| Câu hỏi cho tác giả 1–2 | KIỂM-TỐI-ƯU; bài tổng hợp ngoài xe đua | Chưa thấy trả lời | Nhắc lại ở cuối, kèm một lý do mới cho câu 2. |

Bản sửa làm đúng phần lớn đề xuất, và mạch nay gần như kể lại được trọn. Chỉ còn một chỗ thật sự phải đoán: dòng $u(\mathrm N)$ ở 6-06. Lần sửa này còn làm chỗ đó dễ hiểu sai hơn bản trước.

---

## Kiểm trình tự NT-RL-14 cho Bài 03

Phần này chỉ để đối chiếu; điểm chỉ chấm mạch 6.

| Bước | Vị trí | Nhận xét |
|---|---|---|
| 1. Bài toán, giới hạn của Bài 02 | 1-05 (ô "?" của chọn đều), 1-09 | Đạt |
| 2. Ví dụ chung xe đua | 1-06 (CS188) | Đạt |
| 3. Ứng dụng có nguồn | 1-08: tồn kho (Szepesvári), backgammon (Bertsekas) | Đạt; backgammon dùng lại ở 6-09 |
| 4. Tính chất | Mạch 2, 3 | Đạt |
| 5. Ý tưởng, một bước tính tay | 4-01 | Đạt |
| 6. Listing, hàm con có tên | 4-02, 4-03 | Đạt |
| 7. Chạy tay hiện dần | 4-04 → 4-06 | Đạt |
| 8. Cài đặt, không mã | 4-07 | Đạt |
| 9. Hội tụ | 4-08 | Đạt |
| 10. Cải tiến, bài tập | Mạch 5–6 (thẻ "cải tiến" ở 7-01); Câu hỏi 6-10; Bài tập 6-11; bài tổng hợp có lời giải 6-12/6-13 ở cuối mạch nội dung cuối | Đạt; mạch 6 không có listing (Câu hỏi cho tác giả 1) |

**Mạch mở đầu:** đủ ba yêu cầu: giới hạn của Bài 02, ví dụ xe đua, ứng dụng có nguồn.

**Câu hỏi trong mỗi mạch nội dung:** có ở 2-10, 3-08, 4-09, 5-06 và 6-10.

**Trình tự trong mạch 6:**
- Vấn đề: 6-01.
- Trực giác kèm số: cây 6-02.
- Phát biểu: 6-02, 6-04, 6-05.
- Ví dụ đầy đủ: 6-03.
- Vận dụng: 6-08, 6-09.
- Kiểm tra: 6-10.

Còn một chỗ lệch ở 6-07. Hệ quả cho $q_*$ được phát biểu thẳng, trước khi nêu vì sao cần nó; ví dụ có số chỉ đến ở 6-08. Lý do "không cần hàm động lực" nằm tận 6-04. Đây là điểm trừ nhỏ của Mạch dẫn dắt.

**Ranh giới với Bài 02: đạt.**
- Không định nghĩa lại MDP, lợi tức, $v_\pi$, $q_\pi$.
- "Giả thiết chung" lấy từ 1-02 (MDP hữu hạn, $\gamma\in[0,1)$).
- Sự tồn tại nghiệm chỉ dẫn nguồn ở 6-05 (Szepesvári, 2010), không chứng minh.

**Trần trang:** đếm theo `cac-mach-khac.md` cộng 14 trang của mạch này được khoảng 70/72 trang, 7/8 mạch. Các đề xuất dưới đây không thêm trang.

---

## Phân tích từng trang và đề xuất

Số âm tiết là ước lượng; cần đếm lại bằng `deck_lint.py`.

**L03-6-00, 6-01, 6-02, 6-03, 6-05, 6-11, 6-12.** Đạt, không cần sửa.

**L03-6-06: ưu tiên số một.** Một lần sửa ở đây có thể đưa ba tiêu chí lên 9.

- **Dòng thay số.** Viết cả hai thành phần cùng một dạng, số lấy thẳng từ bảng 6-03:

  $u=\bigl(3{,}5-\tfrac12(2{,}75+3{,}5);\ \ 2{,}5-\tfrac12(2{,}5-10)\bigr)=(0{,}375;\,6{,}25)\ge0$

  Như vậy:
  - mỗi thành phần đọc đúng như "cực đại trừ trung bình";
  - không còn số 3,75 dễ nhầm với lá ở 6-02;
  - khối vẫn chỉ có hai công thức hiển thị.

- **Hình cột.** Thêm ba nhãn, mỗi nhãn không quá 5 âm tiết nên không tính vào số đếm:
  - ngoặc trên đổi thành "từ Mát: $v-v_{\pi'}\approx2{,}09$";
  - chú giải đổi thành "xe đang ở Nóng" và "xe đang ở Mát", để không bị đọc thành "thành phần Nóng của $v-v_{\pi'}$";
  - trên khúc Nóng của cột $k=1$ ghi "¼ · ½ · 6,25", trên khúc Mát ghi "¾ · ½ · 0,375". Một nhãn số này cho thấy phép nhân $\gamma^kP^k u$ của dòng (4) ngay trên hình.

**L03-6-04** (khoảng 34/40). Đổi "chỉ chọn hành động trong" thành "đặt xác suất chỉ lên các hành động trong" (thêm khoảng 3 âm tiết).
- Câu này cho thấy được trộn các hành động hòa.
- Nhờ đó "cả hai" ở 6-13 thành một trường hợp của định nghĩa, và sinh viên trả lời được câu 1 ở 7-05 chỉ bằng 6-04 với 6-05.

**L03-6-07** (khoảng 38/40, đủ bốn ký hiệu nội dòng). Chữ trên mặt trang không còn chỗ, nên đưa lý do vào tiêu đề, vì tiêu đề không tính âm tiết:
- tiêu đề mới: "Hệ quả: phương trình Bellman tối ưu cho $q_*$, chọn hành động không cần $p$";
- cách này lấp chỗ "vấn đề" còn thiếu trước phần phát biểu;
- sơ đồ cập nhật $q_*$ vẫn để tùy chọn: thêm hình thì trần hạ xuống 30, phải bỏ dòng "Thế …".

**L03-6-08.** Đạt. Câu "Kết luận:" đang đứng trước bảng và hình, tức trước bằng chứng; có thể dời xuống cuối trang. Đây chỉ là tinh chỉnh. Nên chạy lint vì trang có hình (khoảng 29/30).

**L03-6-09.** Chưa thấy sửa. Nếu lint báo vượt 30, đổi ô "Số hệ (mỗi chính sách tất định)" thành "Số chính sách tất định" (bớt 1–2 âm tiết), rồi rút "(xe đua 4)" thành nhãn "4 hệ" cạnh "mỗi nhánh một hệ" trên hình.

**L03-6-10** (khoảng 40/40). Kể lại được. Nếu lint còn dư một âm tiết, đổi "Quá nhiệt cắt phạt" thành "về Quá nhiệt: hết trừ" để nói rõ cơ chế. Không bắt buộc.

**L03-6-13** (khoảng 38/40).
- **Viết dòng hiệu cùng dạng với hai dòng trên:**

  $q(\mathrm G,\mathrm{Tr})-q(\mathrm G,\mathrm{Ph})=(1+\gamma\cdot0+\gamma^2v(\mathrm G))-(0+\gamma\cdot2+\gamma^2v(\mathrm G))=1-2\gamma$

  Sinh viên thấy ngay cùng hai bước, cùng $\gamma^2v(\mathrm G)$, và vì sao $v$ triệt tiêu. Trang không thêm phần tử mới.
- **Sửa ngắt dòng.** Công thức $1-2\gamma$ đang bị bẻ ở cuối dòng. Giữ nó liền một khối (không cho KaTeX ngắt), hoặc đảo câu thành "Diễn giải: dấu $1-2\gamma$ quyết định tham lam ở gốc; chứng nhận phủ chính sách trộn."

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:** không có điểm trừ về nội dung; ý 1 kể lại trọn từ 6-01 và 6-09. Theo luật, điểm chưa lên 9 được vì mục Kể lại còn chỗ "không rút ra được" ở 6-06.
- **Hiểu trực quan thuật toán:**
  - 6-06: $u(\mathrm N)$ viết "$2{,}5+3{,}75$", trái với "cực đại trừ trung bình" và dễ lấy nhầm lá 3,75 ở 6-02. Vì vậy lời giải thích "mỗi bước thua một lượng không âm" trên ví dụ chưa trọn.
  - 6-04 (nhỏ): chưa rõ được trộn các hành động hòa hay không.
- **Mạch dẫn dắt:** 6-07 phát biểu Hệ quả trước khi nêu vấn đề (chọn hành động không cần $p$). Đây là chỗ lệch nhỏ khỏi trình tự vấn đề → trực giác → ví dụ có số → phát biểu.
- **Trực quan hóa:**
  - 6-07: cấu trúc "cực đại ở tầng dưới" của $q_*$ chỉ viết bằng công thức.
  - 6-06: hình cột thiếu nhãn "từ Mát" và nhãn đường tính một cột.
- **Liên kết ví dụ–toán:** 6-06: thành phần Nóng của $u$ trong dòng thay số không có nguồn, nên ý 3 chưa đầy đủ.
- **Cân bằng trực giác–chứng minh:** chỉ còn tinh chỉnh ở dòng hiệu 6-13.
- **Từ lý thuyết đến thuật toán:** chỉ còn tinh chỉnh: chữ "rẻ" ở 6-09 chưa có con số (một lần TÍNH-Q).
- **Trình bày (nit):** 6-13 ngắt dòng giữa công thức $1-2\gamma$.

## Câu hỏi cho tác giả

1. **Listing KIỂM-TỐI-ƯU (nhắc lại).** Mạch 6 mang thẻ "cải tiến" ở 7-01 nhưng chưa có listing hay dòng đổi được tô theo NT-RL-14. Quyết định NT-RL-17 miễn khối này cho bài khái niệm, nên tôi không trừ điểm. Tác giả có muốn thêm một khối `<pre>` khoảng 5 dòng không? Khối đó gồm: TÍNH-Q; dòng $e\leftarrow\lVert\max_a q-v\rVert_\infty$ tô so với KIỂM-PHẦN-DƯ; ngưỡng $\eta$; đọc arg max. Nó gom các bước đang rải ở 6-03, 6-08 và 6-10.
2. **Bài tổng hợp 6-12/6-13 dùng MDP ba trạng thái (nhắc lại).** Có một lý do mới để giữ nguyên: trên xe đua, $\pi_1$ tối ưu với mọi $\gamma<1$. Cụ thể, $v_{\pi_1}(\mathrm M)-q_{\pi_1}(\mathrm M,\mathrm{ch})=1-\gamma/2>0$ và $q(\mathrm N,\mathrm{nh})=-10<v_{\pi_1}(\mathrm N)$, nên ví dụ chung không thể hiện được việc chính sách tối ưu đổi theo $\gamma$. Tác giả có giữ bài này như một bài của tệp bài tập không? Nếu giữ, có ghi ý trên vào ghi chú diễn giả không?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8, nửa bậc lên 9: vấn đề, kế hoạch và giới hạn kể lại trọn từ 6-01 và 6-09, nhưng mục Kể lại còn một chỗ "không rút ra được" ở 6-06 nên theo luật chưa được 9. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8, nửa bậc lên 9: phép chứng nhận kể được bằng lời kèm lý do, cột chồng 6-06 cho thấy phần thua lan qua Nóng; còn $u(\mathrm N)=2{,}5+3{,}75$ không có nguồn và dễ hiểu nhầm. |
| Mạch dẫn dắt | 8,5 | Mốc 8, nửa bậc lên 9: 6-10 và 6-13 nay đủ lý do, không có trang thừa; còn 6-07 phát biểu Hệ quả trước khi nêu vì sao cần $q_*$. |
| Trực quan hóa | 8,5 | Mốc 8, nửa bậc lên 9: cây so trung bình với cực đại, hình vuông chính sách, cột chồng và đồ thị gãy đều mang ý chính; còn cấu trúc $q_*$ (6-07) chỉ có công thức và hình cột thiếu nhãn "từ Mát". |
| Liên kết ví dụ–toán | 8,5 | Mốc 8, nửa bậc lên 9: phương trình tối ưu, định lý và phương trình $q_*$ đều có dòng thay số trên xe đua; còn thành phần Nóng của $u$ ở 6-06 chưa có nguồn nên ý 3 chưa đầy đủ. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: mỗi kết quả chính có trực giác trên xe đua và ý tưởng chứng minh, phép thế ở 6-07 nay rõ; chỉ còn tinh chỉnh ở dòng hiệu 6-13. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: TÍNH-Q, lấy cực đại, phần dư và arg max đều gắn với phương trình, định nghĩa và định lý, 6-09 nối mỗi nhánh với một hệ; chỉ còn chữ "rẻ" chưa có con số. |
