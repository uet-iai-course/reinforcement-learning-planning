# Nhận xét của Claude CLI (thay Codex): mạch 6 "Phương trình Bellman tối ưu", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `2467396`; 14 trang (L03-6-00, L03-6-01, L03-6-02, L03-6-03, L03-6-04, L03-6-05, L03-6-06, L03-6-07, L03-6-08, L03-6-09, L03-6-10, L03-6-11, L03-6-12, L03-6-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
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

Mạch 5 cho thấy $\pi_1$ không kém năm chính sách đã liệt kê. Nhưng chính sách tối ưu phải không kém vô số chính sách ngẫu nhiên, tức mọi điểm trong hình vuông ở L03-6-01. Giải hệ cho từng chính sách chỉ chạm được bốn góc, nên cần một phép kiểm cho một ứng viên $v$. Mạch đi theo thứ tự sau:
- thay "trung bình theo $\pi$" bằng "cực đại theo $a$" để được phương trình tối ưu (6-02);
- kiểm $v_{\pi_1}$ thỏa phương trình đó (6-03);
- định nghĩa chính sách tham lam (6-04);
- định lý: tham lam theo một nghiệm thì tối ưu (6-05, 6-06), suy ra phương trình cho $q_*$ (6-07);
- chứng nhận $\pi_1$ trên cả hình vuông (6-08);
- dừng ở giới hạn: kiểm thì rẻ, còn tìm ứng viên thì phải thử từng nhánh, tức $|\mathcal A|^n$ hệ (6-09).

Ý 1 nay kể lại đầy đủ được từ 6-01 và 6-09. Câu "kiểm ứng viên rẻ, tìm phải thử từng nhánh" đã lên mặt trang.

### 2. Phương pháp xuất hiện

**(a) Chứng nhận tối ưu, tức kiểm một ứng viên (6-03, 6-05, 6-06, 6-08, 6-10)**
- *Ý tưởng:* không so với từng chính sách, chỉ kiểm xem một giá trị đề xuất có tự khớp với chính nó hay không khi luôn chọn hành động tốt nhất.
- *Các bước bằng lời:*
  1. Lấy giá trị của chính sách tốt nhất đang có (giải bằng ĐÁNH-GIÁ-GIẢI-HỆ) làm ứng viên.
  2. Với mỗi cặp trạng thái–hành động, tính giá trị hành động: thưởng một bước cộng giá trị ứng viên ở trạng thái kế đã chiết khấu, trung bình theo môi trường (TÍNH-Q).
  3. Ở mỗi trạng thái, lấy số lớn nhất rồi trừ cho ứng viên. Phần dư bằng 0 ở mọi trạng thái thì ứng viên thỏa phương trình.
  4. Ở mỗi hàng, chọn ô lớn nhất. Chính sách đó tối ưu.
- *Vì sao giải được vấn đề:*
  - Chính sách tham lam nhận đúng ứng viên làm giá trị của nó, vì hệ của nó có nghiệm duy nhất.
  - Mọi chính sách khác, ở mỗi bước, chỉ lấy trung bình các $q$, mà trung bình không vượt cực đại. Vậy mỗi bước nó thua một lượng không âm.
  - Các phần thua được chiết khấu rồi cộng dồn với trọng số không âm (hình cột 6-06).
- *Khác phương pháp trước:* ĐÁNH-GIÁ-GIẢI-HỆ giải một hệ cho một chính sách. Phép kiểm chỉ cần một lần TÍNH-Q và một lần lấy cực đại, lại phủ cả chính sách ngẫu nhiên. Đổi lại, nó phải có sẵn ứng viên.
- **Không rút ra được từ trang chiếu (L03-6-06):**
  - $u(\mathrm M)=3{,}5-3{,}125$ đã có đường tính, nhưng $u(\mathrm N)=6{,}25$ thì chưa. Sinh viên phải tự thấy $6{,}25=2{,}5-\tfrac12(2{,}5-10)$, tức "cực đại trừ trung bình" lấy từ bảng 6-03.
  - Cột $k=1$ (0,92) cao hơn cột $k=0$ (0,375) mà trang không nói vì sao. Lý do: xe sang Nóng với xác suất ¼, mà ở đó thua 6,25.
- **Không rút ra được từ trang chiếu (L03-6-13):** lời giải so giá trị của hai chính sách tất định, đúng kiểu liệt kê mà 6-01 vừa nói là không đủ. Phải dùng định lý chứng nhận mới phủ được chính sách trộn, nhưng câu "Diễn giải:" không nói điều đó. Câu "mọi $v$ thỏa phương trình ở Tr, Ph cùng tham lam" còn dễ bị đọc thành "Tr và Ph đều tham lam".

**(b) Đọc chính sách từ $q_*$ (6-04, 6-07, 6-08):** ở mỗi hàng chọn ô lớn nhất, không cần hàm động lực. Phần này kể lại được.
- Ở 6-08, cột đầu bảng ghi $q_*$, còn chú thích ghi "Bảng: $q_{\pi_1}$". Sinh viên phải tự suy ra $q_*=q_{\pi_1}$ vì $v_*=v_{\pi_1}$.

**(c) Giải trực tiếp phương trình tối ưu (giới hạn, 6-09)**
- Ở Mát, vế phải là đường bao trên của hai đường thẳng $1+x/2$ và $2{,}625+x/4$, gãy tại 6,5.
- Nghiệm là giao điểm của đường bao với $y=x$, tại 3,5. Giải "hệ chậm" cho điểm (2; 2), nằm dưới đường bao nên bị loại.
- Mỗi nhánh là một hệ, ứng với một chính sách tất định, nên có $|\mathcal A|^n$ hệ.
- Cả phần này kể lại được. Chỉ còn chữ "rẻ" trong "kiểm ứng viên rẻ" chưa có con số (một lần TÍNH-Q), nhưng đây chỉ là tinh chỉnh.

### 3. Công thức chính

- **Phương trình Bellman tối ưu (6-02).** Kể lại đầy đủ được.
  - $v_*(s)$: giá trị tốt nhất khi xuất phát từ $s$.
  - $\max_a$ (1): chọn hành động tốt nhất, thay cho trung bình theo $\pi$.
  - $\sum p$ (2): môi trường vẫn ngẫu nhiên, nên vẫn lấy trung bình theo trạng thái kế.
  - Lá $r+\gamma v(s')$: thưởng cộng giá trị kế đã chiết khấu. Các lá 2,75; 3,75; 3,25 cho 3,5 khi lấy cực đại và 3,125 khi trung bình đều một bước.
- **Chính sách tham lam (6-04):** chỉ chọn trong tập các hành động đạt cực đại. Ví dụ nay đã ghi "nhanh ở Mát, chậm ở Nóng". Kể lại được.
- **Định lý chứng nhận (6-05).**
  - (a) Chính sách tham lam có giá trị đúng bằng ứng viên.
  - (b) Không chính sách nào vượt ứng viên.
  - (c) Ứng viên chính là $v_*$.
  - Câu mở của 6-07 ("nghiệm tồn tại, theo (c) là $v_*$") nay giải thích vì sao 6-02 viết thẳng $v_*$. Chỗ phải đoán của vòng trước đã hết.
- **Ý tưởng chứng minh (6-06).**
  - Dòng (1), (2), (4) kể lại được.
  - Dòng (3): đẳng thức thứ hai cần thế $r_{\pi'}=(I-\gamma P_{\pi'})v_{\pi'}$. Nhãn "phần dư hệ $\pi'$" chỉ gợi ý, không nói ra.
  - Đã kiểm số: các cột 0,375; 0,92; 0,45; 0,20; 0,08 đúng với $P_{\text{đều}}=\bigl(\begin{smallmatrix}3/4&1/4\\1/4&1/4\end{smallmatrix}\bigr)$. Tổng xấp xỉ 2,09, và $3{,}5-24/17\approx2{,}09$.
  - Chỗ thiếu: đường tính $u(\mathrm N)$ (xem ý 2a).
- **Phương trình cho $q_*$ (6-07).**
  - Đẳng thức đầu kể lại được, ý tưởng chứng minh có lý do.
  - Đẳng thức thứ hai không có dòng thay số nào trong mạch.
  - Câu "Thế vế phải vào dòng đầu" không nói vế phải của đẳng thức nào.
- **Câu hỏi 6-10.** Bảng $q$ đúng: $-12+\tfrac12(-\tfrac{67}{3})\approx-23{,}17$ và $-12+\tfrac12\cdot\tfrac12(-\tfrac{67}3-23)\approx-23{,}33$.
  - **Không rút ra được từ trang chiếu (L03-6-10):** số $-24$ không có đường tính, tức $-12/(1-\tfrac12)$.
  - Trang cũng không nói vì sao trừ cùng một hằng số lại đổi chính sách tối ưu. Lý do: trạng thái kết thúc Quá nhiệt có giá trị 0 không bị trừ, nên kết thúc sớm thì ngừng chịu phạt.
- **Lời giải bài tổng hợp (6-13).**
  - Hai giá trị $1/(1-\gamma^2)$ và $2\gamma/(1-\gamma^2)$ kể lại được: sau hai bước xe về gốc nên nhân $\gamma^2$.
  - Dòng hiệu $1-2\gamma$ kể lại được. Bảng đúng: $\tfrac43$ và $\tfrac43$ tại γ = 0,5; khoảng 5,26 và 9,47 tại γ = 0,9.
  - Ý nghĩa của câu Diễn giải thì chưa kể lại được (xem ý 2a).

---

## Đối chiếu với nhận xét trước

| Trang | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| 6-02 | Nhãn "đều một bước"; rút "(2) môi trường: trung bình" | Đã làm | Tốt. Hết nhầm với $v_{\text{đều}}(\mathrm M)\approx1{,}41$. |
| 6-04 | Ví dụ đủ "nhanh ở Mát, chậm ở Nóng" | Đã làm | Tốt |
| 6-04 | "Lưu ý:" khi nhiều hành động cùng đạt cực đại | Chưa làm | 6-13 ("cả hai") và câu 1 ở 7-05 vẫn cần ý này. Xem đề xuất bên dưới, có cách làm vừa trần. |
| 6-07 | Câu mở nối "tồn tại + (c) ⇒ $v_*$ thỏa phương trình" | Đã làm (bản gọn) | Tốt: chỗ hổng về cân bằng chứng minh đã đóng. |
| 6-07 | Cây cập nhật cho $q_*$ (tùy chọn) | Chưa làm | Câu "Thế đẳng thức thứ hai…" bị rút thành "Thế vế phải vào dòng đầu", mơ hồ hơn. |
| 6-06 | "$\pi'$ = chọn đều", $u(\mathrm M)=3{,}5-3{,}125$ | Đã làm | Tốt, nối thẳng với cây 6-02. $u(\mathrm N)$ vẫn chưa có đường tính. |
| 6-06 | Nhãn trục "thua ở bước $k$, đã chiết khấu" | Đã làm | Tốt |
| 6-06 | Chú thích cột $k=1$; nhãn (3) nêu phép thế $r_{\pi'}$ | Chưa làm | Còn chỗ: trang khoảng 30/40. |
| 6-08 | "$q_*=q_{\pi_1}$ vì $v_{\pi_1}=v_*$" | Làm một phần ("Bảng: $q_{\pi_1}$") | Thiếu "vì". Cột đầu bảng ghi $q_*$, chú thích ghi $q_{\pi_1}$, trông như mâu thuẫn. "Bảng:" không có trong danh sách nhãn được phép. |
| 6-09 | Câu dẫn "kiểm rẻ, tìm thử từng nhánh"; hàng "mỗi chính sách tất định"; nhãn tại (2; 2) | Đã làm cả ba | Tốt. Ý (c) nay kể lại được trọn. |
| 6-10 | "Diễn giải: Quá nhiệt chặn chi phí; luôn chậm chỉ được −24" | Làm một phần (mất vế lý do) | Đây vẫn là chỗ chuyển thiếu lý do chính của mạch. |
| 6-12 | "γ = 0; 0,9; 0,5" | Đã làm | Tốt |
| 6-13 | Xếp γ tăng dần; dòng hiệu lên trước bảng | Đã làm | Tốt |
| 6-13 | Diễn giải nối với định lý | Đã sửa, nhưng chưa nối | Câu mới mơ hồ và chưa nhắc định lý. |
| Câu hỏi cho tác giả 1–2 | KIỂM-TỐI-ƯU; bài tổng hợp ngoài xe đua | Chưa thấy trả lời | Nhắc lại ở cuối báo cáo. |

Bản sửa làm được khoảng ba phần tư số đề xuất, phần lớn làm đúng chữ. Bốn chỗ còn lại đều là chỗ sinh viên phải đoán: 6-10 (lý do), 6-06 ($u(\mathrm N)$, cột $k=1$), 6-13 (nối với định lý), 6-07/6-08 (dòng thay số cho $q_*$).

---

## Kiểm trình tự NT-RL-14 cho Bài 03

Phần này chỉ để đối chiếu; điểm chỉ chấm mạch 6.

| Bước | Vị trí | Nhận xét |
|---|---|---|
| 1. Bài toán, giới hạn của Bài 02 | L03-1-05 (ô "?" của chọn đều), 1-09 | Đạt |
| 2. Ví dụ chung xe đua | L03-1-06 (CS188) | Đạt |
| 3. Ứng dụng có nguồn | L03-1-08: tồn kho (Szepesvári), backgammon (Bertsekas) | Đạt. Backgammon được dùng lại ở 6-09. |
| 4. Tính chất | Mạch 2, mạch 3 | Đạt |
| 5. Ý tưởng, một bước tính tay | L03-4-01 | Đạt |
| 6. Listing, hàm con có tên | L03-4-02, 4-03 | Đạt |
| 7. Chạy tay hiện dần | L03-4-04 → 4-06 | Đạt |
| 8. Cài đặt (không mã) | L03-4-07 | Đạt |
| 9. Hội tụ | L03-4-08 | Đạt |
| 10. Cải tiến và bài tập | Mạch 5–6; Câu hỏi 6-10; bài tập 6-11; bài tổng hợp có lời giải 6-12/6-13, cuối mạch nội dung cuối | Đạt. Mạch 6 không có listing hay dòng đổi; xem Câu hỏi cho tác giả 1. |

**Trình tự trong mạch 6:**
- Vấn đề: 6-01, có kế hoạch "kiểm một ứng viên".
- Trực giác và ví dụ có số: cây 6-02, rồi "Trực quan.".
- Phát biểu: phương trình ở 6-02, định nghĩa 6-04, định lý 6-05.
- Ví dụ đầy đủ: 6-03.
- Vận dụng: 6-08, 6-09.
- Kiểm tra: 6-10.

Còn một chỗ lệch nhỏ ở 6-07. Hệ quả cho $q_*$ được phát biểu thẳng, không có câu nêu vì sao cần nó. Câu "không cần hàm động lực" nằm tận 6-04. Ví dụ ở 6-08 cũng không thay số vào phương trình $q_*$. Đây là điểm trừ nhỏ cho "Mạch dẫn dắt".

**Ranh giới với Bài 02: đạt.**
- Mạch 6 không định nghĩa lại MDP, lợi tức, $v_\pi$, $q_\pi$.
- Giả thiết chung (MDP hữu hạn, $\gamma\in[0,1)$) lấy từ 1-02.
- Sự tồn tại nghiệm chỉ dẫn nguồn (Szepesvári, 2010) ở 6-05.

**Trần trang:** deck có 69/72 trang và 7/8 mạch.

---

## Phân tích từng trang và đề xuất

Số âm tiết là ước lượng; cần đếm lại bằng `deck_lint.py`.

**L03-6-01, 6-02, 6-03, 6-05, 6-11, 6-12.** Đạt, không cần sửa.

**L03-6-04** (khoảng 35/40). Đổi "chỉ chọn hành động trong" thành "chỉ đặt xác suất lên các hành động trong", thêm khoảng 3 âm tiết. Cách viết này cho thấy được phép trộn giữa các hành động hòa. Nó chuẩn bị cho "cả hai" ở 6-13 và câu 1 ở 7-05 mà không cần thêm dòng "Lưu ý:", vốn sẽ vượt trần.

**L03-6-06** (khoảng 30/40, còn chỗ). Đây là trang lợi nhiều nhất từ một hình tốt hơn.
- Đổi dòng dẫn thành "$\pi'$ chọn đều; $u$: cực đại trừ trung bình hai $q$:".
- Đổi dòng đầu của khối thay số thành $u=(3{,}5-3{,}125;\ 2{,}5-(-3{,}75))=(0{,}375;\,6{,}25)\ge0$. Hai số trừ lấy từ bảng 6-03: $\tfrac12(2{,}75+3{,}5)$ và $\tfrac12(2{,}5-10)$. Khối vẫn là 2 công thức hiển thị.
- **Hình cột: tách mỗi cột thành hai khúc chồng**, tô hai màu, chú thích "ở Mát" và "ở Nóng" (≤ 5 âm tiết, không tính). Giá trị:

  | $k$ | 0 | 1 | 2 | 3 | 4 |
  |---|---|---|---|---|---|
  | ở Mát | 0,375 | 0,14 | 0,06 | 0,02 | 0,01 |
  | ở Nóng | 0 | 0,78 | 0,39 | 0,17 | 0,07 |

  Sinh viên sẽ thấy ngay vì sao cột 1 cao hơn cột 0: phần lớn chỗ thua nằm ở Nóng, nơi chọn đều liều đi nhanh rồi bị −10. Hình cũng vẽ được cả phép nhân $P^k$.
- Tùy chọn, nếu còn dưới 40: nhãn (3) đổi thành "(3) phần dư; thế $r_{\pi'}$ từ hệ $\pi'$".

**L03-6-07** (khoảng 33/40).
- Thay "Thế vế phải vào dòng đầu." bằng "Thế $v_*(s')=\max_{a'}q_*(s',a')$ vào đẳng thức đầu." Như vậy trang có 4 ký hiệu nội dòng, vừa trần.
- Tùy chọn: vẽ sơ đồ cập nhật cho $q_*$, cùng kiểu với 2-09.
  - Gốc là chấm $(s,a)$; hai cạnh $p, r$ đi xuống hai trạng thái $s'$.
  - Dưới mỗi $s'$ có hai chấm $a'$ nối bằng cung "max".
  - Có hình thì trần là 30. Để vừa trần, bỏ câu "Thế…" vì hình đã thể hiện phép thế.

**L03-6-08** (khoảng 26/30, chưa có công thức hiển thị).
- Thay "Bảng: $q_{\pi_1}$; ô lớn nhất mỗi hàng cho $\pi_1$." bằng "Diễn giải: $v_*=v_{\pi_1}$ nên $q_*=q_{\pi_1}$; ô lớn nhất mỗi hàng cho $\pi_1$." Câu này bỏ nhãn "Bảng:" ngoài danh sách và bỏ vẻ mâu thuẫn giữa cột đầu bảng và chú thích.
- Thêm một công thức hiển thị thay số cho phương trình thứ hai của 6-07:
  $q_*(\mathrm M,\mathrm{nh})=2+\tfrac12\bigl(\tfrac12\max\{2{,}75;3{,}5\}+\tfrac12\max\{2{,}5;-10\}\bigr)=3{,}5$.
- Tùy chọn: ghi trên mũi tên từ tâm tới ngôi sao "chênh ≈ (2,09; 7,44)" để nối với 6-06.

**L03-6-09.** Theo ước lượng của tôi, trang khoảng 33–35 âm tiết, có thể vượt trần 30 của trang có hình. Cần chạy lint. Nếu vượt:
- rút câu dẫn thành "Cực đại làm vế phải gãy: kiểm rẻ, tìm thử từng nhánh.";
- chuyển "(xe đua 4)" thành nhãn ngắn "4 hệ" trên hình, cạnh "mỗi nhánh một hệ".

**L03-6-10** (khoảng 37/40). Thêm lý do, đổi lại phần chữ cho vừa trần:
- Bỏ "(ĐÁNH-GIÁ-GIẢI-HỆ)" ở dòng đầu (−4). Sinh viên đã biết cách tính $v$.
- Diễn giải: "kết thúc ở Quá nhiệt cắt phạt; luôn chậm: $-12/(1-\tfrac12)=-24$." (+5)
- Tổng khoảng 38/40. Số $-24$ nay có đường tính, và sinh viên thấy được vì sao chi phí làm đổi chính sách tối ưu.

**L03-6-13** (khoảng 37/40). Viết lại câu Diễn giải để nối với định lý:
- "Diễn giải: với mọi $v$, tham lam ở gốc chỉ theo dấu $1-2\gamma$; định lý chứng nhận phủ cả chính sách trộn."
- Viết "ở gốc" thay cho "ở G" để giữ 4 ký hiệu nội dòng.
- Tổng khoảng 40/40; nếu lint báo vượt, bỏ "cả".
- Câu này cho sinh viên thấy so hai chính sách tất định là đủ chỉ vì có định lý. Nó cũng trả lời trước câu 1 ở 7-05.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:** không có điểm trừ về nội dung; ý 1 kể lại trọn từ 6-01 và 6-09. Theo luật, điểm vẫn chưa lên 9 được vì mục Kể lại còn chỗ "không rút ra được" ở 6-06, 6-10 và 6-13.
- **Hiểu trực quan thuật toán:**
  - 6-06: $u(\mathrm N)$ không có đường tính; cột $k=1$ không có lý do. Lời giải thích vì sao chọn đều thua 2,09 vì thế chưa trọn.
  - 6-13: lời giải trông như liệt kê hai chính sách tất định; không thấy bước chứng nhận.
- **Mạch dẫn dắt:**
  - 6-10: thiếu lý do vì sao chi phí đổi chính sách; $-24$ không có đường tính.
  - 6-13: Diễn giải mơ hồ, chưa nối với định lý.
  - 6-07: Hệ quả phát biểu ngay, chưa có câu nêu vì sao cần; ví dụ ở 6-08 không thay số vào phương trình $q_*$. Đây là chỗ lệch nhỏ khỏi trình tự vấn đề → trực giác → ví dụ có số → phát biểu.
- **Trực quan hóa:**
  - 6-06: cột không tách theo trạng thái, nên quá trình lan phần thua qua $P^k$ chưa thấy được trên hình.
  - 6-07: cấu trúc "cực đại ở tầng dưới" của $q_*$ chỉ viết bằng công thức.
- **Liên kết ví dụ–toán:**
  - 6-07/6-08: phương trình thứ hai cho $q_*$ không có dòng thay số.
  - 6-08: $q_*=q_{\pi_1}$ phải tự suy ra.
  - 6-06: $u(\mathrm N)$ chưa có đường tính.
- **Cân bằng trực giác–chứng minh:** chỉ còn tinh chỉnh: câu "Thế vế phải vào dòng đầu" ở 6-07 mơ hồ.
- **Từ lý thuyết đến thuật toán:** chỉ còn tinh chỉnh. Phép kiểm đòi phần dư đúng bằng 0, còn KIỂM-PHẦN-DƯ ở mạch 4 dùng dung sai $\eta$. Mạch chưa nói rõ phải làm gì khi phần dư khác 0, dù 7-03 đã ghi "$v$ thỏa đúng".
- **Văn phong (nit):** "Bảng:" ở 6-08 không có trong danh sách nhãn được phép.

## Câu hỏi cho tác giả

1. Theo NT-RL-14, cải tiến đi vòng rút gọn với "listing hoặc dòng đổi được tô". Mạch 6, được thẻ vai trò ở 7-01 gọi là "cải tiến", chưa có thứ này. Tôi đề xuất một khối `<pre>` KIỂM-TỐI-ƯU khoảng 5 dòng: TÍNH-Q; $e\leftarrow\lVert\max_a q-v\rVert_\infty$ là dòng đổi được tô so với KIỂM-PHẦN-DƯ; ngưỡng $\eta$; đọc $\arg\max$. Quyết định NT-RL-17 miễn khối này cho bài khái niệm, nên tôi không trừ điểm. Tác giả có muốn thêm không? Nếu thêm, khối này gom các bước đang rải ở 6-03, 6-08 và 6-10.
2. Bài tổng hợp 6-12/6-13 dùng MDP ba trạng thái của Sutton và Barto và có tính tay đầy đủ. Như vậy là thêm một ví dụ thứ hai, trong khi TB25 đòi một ví dụ chung cho cả bài. Tôi coi đây là bài của tệp bài tập nên không trừ điểm. Tác giả có giữ như vậy không?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8, nửa bậc lên 9: 6-01 và 6-09 nay cho kể lại trọn vấn đề, kế hoạch và giới hạn, nhưng mục Kể lại còn chỗ "không rút ra được" (6-06, 6-10, 6-13) nên theo luật chưa được 9. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8, nửa bậc lên 9: phép chứng nhận kể được bằng lời kèm lý do, phép giải trực tiếp ở 6-09 nay trọn vẹn; còn $u(\mathrm N)$ và cột $k=1$ ở 6-06, còn lời giải 6-13 chưa cho thấy bước chứng nhận. |
| Mạch dẫn dắt | 8,5 | Mốc 8, nửa bậc lên 9: mỗi trang đẩy câu hỏi thêm một bước, không có trang thừa; còn chỗ chuyển thiếu lý do ở 6-10, Diễn giải mơ hồ ở 6-13, và 6-07 phát biểu trước ví dụ. |
| Trực quan hóa | 8,5 | Mốc 8, nửa bậc lên 9: cây so trung bình với cực đại, hình vuông chính sách, hình cột và đồ thị gãy đều mang ý chính; còn cột 6-06 chưa tách theo trạng thái và cấu trúc $q_*$ ở 6-07 chưa được vẽ. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8, nửa bậc lên 9: phương trình tối ưu, định lý và chứng minh đều có dòng thay số đúng trên xe đua; còn phương trình $q_*$ chưa có dòng thay số và $u(\mathrm N)$ chưa có đường tính, nên ý 3 chưa đầy đủ. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: mỗi kết quả chính có trực giác trên xe đua và ý tưởng chứng minh, mối nối "tồn tại + (c)" đã lên 6-07; chỉ còn tinh chỉnh câu "Thế vế phải". |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: các bước TÍNH-Q, lấy cực đại, phần dư, $\arg\max$ đều gắn với phương trình, định nghĩa và định lý, và 6-09 đã nối "mỗi nhánh một hệ" với $|\mathcal A|^n$; chỉ còn tinh chỉnh về dung sai $\eta$. |
