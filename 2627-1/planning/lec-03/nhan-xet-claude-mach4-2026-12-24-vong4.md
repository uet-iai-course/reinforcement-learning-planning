# Nhận xét của Claude CLI (thay Codex): mạch 4 "Đánh giá chính sách bằng giải hệ", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `2467396` cộng thay đổi chưa commit; 11 trang (L03-4-00, L03-4-01, L03-4-02, L03-4-03, L03-4-04, L03-4-05, L03-4-06, L03-4-07, L03-4-08, L03-4-09, L03-4-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-24-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 9,0; Trực quan hóa 9,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Đánh giá chính sách bằng giải hệ" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html#/4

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
Ảnh đính kèm là 11 trang của phần này, đúng thứ tự trình chiếu (L03-4-00, L03-4-01, L03-4-02, L03-4-03, L03-4-04, L03-4-05, L03-4-06, L03-4-07, L03-4-08, L03-4-09, L03-4-10), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản chỉnh sửa lần bốn: mạch 4 "Đánh giá chính sách bằng giải hệ" (Bài 03)

**Tóm tắt.** Bản này làm gần hết các đề xuất lần trước:
- Câu bắc cầu lạc chỗ ở L03-4-10 đã bỏ.
- L03-4-09 đã ghi đích của từng trọng số và bước $P\to A=I-\tfrac12P$.
- L03-4-02 sửa nghĩa của $q$.
- L03-4-06 có nhãn "π chọn: q = v".
- Tiêu đề L03-4-01 đổi thành "hữu hạn bước".
- L03-4-05 ghi lý do của $\eta=10^{-3}$.

Đề xuất số 1 (bảo đảm cho KIỂM-PHẦN-DƯ) mới làm một nửa. Trang đã có đẳng thức "phần dư $=A(v-v_\pi)$", kèm dòng thay số ở 4-05. Trang vẫn chưa nói phần dư qua ngưỡng thì $v$ sai khác $v_\pi$ nhiều nhất bao nhiêu. Có thêm một lỗi mới về hiển thị ở L03-4-03: chú thích mới hiện thành "//A(v − v_π)//∞", tức dấu chuẩn bị in nghiêng thành "//" và chỉ số π hiện nguyên dấu gạch dưới.

Tôi đã tính lại mọi số trên 11 trang và không thấy số sai:
- 4-01: $\tfrac13$, $\tfrac23$, $\tfrac53$, $2{,}5$, $3{,}5$, dòng kiểm ra 1.
- 4-05: $-\tfrac23$, phần dư $-0{,}00025$, $\tfrac34\cdot(-0{,}00033)=-0{,}00025$.
- 4-06: bốn giá trị $q$; hai mũi tên $+\tfrac43$, $+\tfrac{25}3$.
- 4-09: $\tfrac58,-\tfrac18,\tfrac78$, hệ số $\tfrac15$, $\tfrac{17}{20}$, $-4{,}2$, $-\tfrac{84}{17}$, $\tfrac{24}{17}$.
- 4-10: $0{,}9\cdot\tfrac14(2{,}3+0{,}4-0{,}4+0{,}7)=0{,}675\approx0{,}7$.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở mở đầu, ô "?" của chọn đều chưa tính được bằng cách của Bài 02 (L03-1-05, L03-1-09). Mạch 3 cho biết ô đó có đúng một giá trị, nhưng chưa có cách tính cho hệ $n$ ẩn. Mạch 4 đi qua các bước sau:
1. Thử khử Gauss trên $\pi_1$, chính sách đã biết đáp số (4-01).
2. Viết thành thuật toán bốn hàm con (4-02, 4-03).
3. Chạy tay trên luôn nhanh, chính sách có cạnh sang trạng thái kết thúc (4-04 đến 4-06).
4. Nêu điểm lưu ý khi cài đặt và chi phí bậc ba (4-07, 4-08).
5. Điền ô "?": chọn đều có $v\approx(1{,}41;-4{,}94)$ (4-09).
6. Bài tập lưới 5×5 (4-10).

Phần này kể lại trọn được từ mặt trang.

### 2. Phương pháp và thuật toán

**Khử Gauss trên hệ hai ẩn (L03-4-01)**
- **Ý tưởng:** cộng một bội của hàng trên vào hàng dưới để một ẩn biến mất, giải ẩn còn lại, rồi thế ngược lên.
- **Các bước:**
  - Viết hệ thành ma trận mở rộng.
  - Chọn hệ số $\tfrac13$ để ô (Nóng, Mát) thành 0; ô này được tô vàng.
  - Hàng Nóng còn một ẩn, cho $v(\mathrm N)$.
  - Thế lên hàng Mát, được $v(\mathrm M)$.
  - Thay lại vào hàng Nóng để kiểm.
- **Vì sao giải được vấn đề:** hệ có hữu hạn ẩn, nên dừng sau hữu hạn bước, không phải cộng chuỗi vô hạn.
- **Khác cách trước:** Bài 02 cộng chuỗi hình học, chỉ dùng được khi thưởng kỳ vọng không đổi. Chuỗi Neumann ở 3-05 có vô hạn số hạng.
- **Chỗ phải đoán nhẹ:** phép chia $\tfrac53:\tfrac23$ không hiện. Sinh viên tự suy được.

**ĐÁNH-GIÁ-GIẢI-HỆ (L03-4-02, L03-4-03, chạy tay ở 4-04 đến 4-06)**
- **Ý tưởng:** gom phương trình Bellman của mọi trạng thái thành một hệ tuyến tính, giải một lần, thay nghiệm lại để kiểm, rồi tính giá trị hành động.
- **LẬP-HỆ:**
  - Với mỗi trạng thái, xét từng hành động chính sách có thể chọn và từng phản hồi (trạng thái kế, thưởng).
  - Trọng số của phản hồi bằng xác suất chọn nhân xác suất phản hồi.
  - Cộng trọng số nhân thưởng vào ô thưởng của hàng.
  - Nếu trạng thái kế không kết thúc, cộng trọng số vào ô ứng với trạng thái kế. Trạng thái kết thúc không có cột; hình 4-04 nối từng cạnh với ô của nó.
  - Kiểm không hàng nào có tổng vượt 1.
- **GIẢI-TUYẾN-TÍNH:** chuyển vế thành $A=I-\gamma P$, khử từng cột rồi thế ngược, không lập nghịch đảo. Ở 4-05, cột Mát của hàng Nóng đã bằng 0 nên chỉ còn thế ngược.
- **KIỂM-PHẦN-DƯ:**
  - Thay nghiệm đã làm tròn vào hệ và lấy độ lệch lớn nhất.
  - Độ lệch này bằng $A$ nhân sai lệch của nghiệm. Ở 4-05: $\tfrac34\cdot(-0{,}00033)=-0{,}00025$.
  - Ngưỡng lớn theo cỡ số vì sai số làm tròn lớn theo cỡ số. Vượt ngưỡng thì báo lỗi.
- **TÍNH-Q:** ấn định hành động đầu, rồi theo $\pi$. Lấy trung bình theo phản hồi của thưởng cộng giá trị chiết khấu của trạng thái kế. Biểu đồ 4-06:
  - cột vượt vạch $v$ nghĩa là đổi bước đầu sẽ được lợi;
  - cột của hành động mà $\pi$ chọn chạm đúng vạch, nên tự kiểm được.
- **Vì sao giải được vấn đề:** $\gamma<1$ nên $A$ khả nghịch và nghiệm là $v_\pi$ (Bảo đảm ở 4-08; chú thích "duy nhất" ở 4-02). Thuật toán dùng được cho mọi chính sách, kể cả ngẫu nhiên (4-09).
- **Khác cách trước:** không cần thưởng kỳ vọng không đổi, dừng sau hữu hạn phép tính, rẻ hơn lập nghịch đảo khoảng ba lần (4-08).
- **Không rút ra được từ trang chiếu (L03-4-03, L03-4-05, L03-4-08):** phần dư qua ngưỡng thì $v$ sai khác $v_\pi$ nhiều nhất bao nhiêu.
  - Trang cho chiều "sai lệch ⇒ phần dư" (nhân với $A$), nhưng không cho chiều ngược lại.
  - Ở 4-05, sai lệch thật ($0{,}00033$) **lớn hơn** phần dư ($0{,}00025$). Sinh viên dễ tưởng "sai lệch ≤ phần dư", và không có dòng nào sửa hiểu lầm đó.
  - Hàng "Sai số" ở 4-08 vẫn chỉ ghi "chỉ làm tròn, nếu đúng $p$".

### 3. Công thức chính

| Công thức | Kể lại bằng lời, chỉ từ mặt trang | Chỗ thiếu |
|---|---|---|
| $(I-\gamma P_\pi)v=r_\pi$ (4-01, 4-03) | Giá trị bằng thưởng một bước cộng giá trị chiết khấu của bước sau, chuyển vế ("từ v = r + γPv"). | Đủ. |
| $w=\pi(a\mid s_i)\,p(s',\rho\mid s_i,a)$; $r_i\mathrel{+}=w\rho$; $P_{ij}\mathrel{+}=w$ (4-02) | $w$ là xác suất "chọn $a$ rồi gặp phản hồi này". $r_i$ dồn thành thưởng kỳ vọng một bước; $P_{ij}$ dồn thành xác suất sang $s_j$. Hình 4-04 và các ngoặc "→M, →N, →Q" ở 4-09 cho thấy từng trọng số vào ô nào. | Đủ. Đầu cột ở 4-04 vẫn ghi "$\pi\cdot p$" chứ chưa ghi $w$; đây chỉ là tinh chỉnh. |
| Tổng hàng $>1+\eta$ thì báo lỗi (4-02) | Tổng hàng là xác suất không kết thúc (3-02); chú thích "tổng hàng ≤ 1" gắn với tính duy nhất. | Đủ. |
| $e=\lVert v-r-\gamma Pv\rVert_\infty=\lVert A(v-v_\pi)\rVert_\infty$, so với $\eta\max(1,\lVert r\rVert_\infty)$ (4-03, 4-05) | $e$ là độ lệch lớn nhất khi thay nghiệm vào hệ, bằng $A$ nhân sai lệch. Ngưỡng tỉ lệ với cỡ số. | **Không rút ra được từ trang chiếu (L03-4-05):** qua ngưỡng thì kết luận gì về $v$, tức "làm gì với kết quả". Số 10 trong "$10^{-3}\cdot10$" chính là $\max(1,\lVert r\rVert_\infty)$ nhưng trang không ghi, phải đoán nhẹ. |
| $q(s,a)=\sum p\,[\rho+\gamma v(s')]$ (4-03, 4-06) | Ấn định hành động đầu, lấy trung bình của thưởng cộng giá trị kế chiết khấu. Phần cột vượt vạch $v$ ($+\tfrac43$, $+\tfrac{25}3$) là phần được lợi; "π chọn: q = v". | Đủ. |
| $\sum_{k=1}^{n-1}2(n-k)^2\approx\tfrac23n^3$ (4-08) | Bước khử thứ $k$ sửa một khối $(n-k)^2$ ô, mỗi ô một phép nhân và một phép trừ (hình bậc thang có $k=1$ đến $4$). Nghịch đảo phải giải $n$ vế phải, nên tốn gấp ba. | Đủ. |

---

## Các đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất lần trước | Đã làm | Mức độ |
|---|---|---|
| 1. Bảo đảm cho KIỂM-PHẦN-DƯ: chặn $\lVert v-v_\pi\rVert_\infty\le e/(1-\gamma)$; lý do của thừa số $\max(1,\lVert r\rVert_\infty)$; ô "Sai số" ở 4-08 | Một nửa | **Đã làm:** 4-03 thêm "▷ = ‖A(v − v_π)‖∞", đổi "ngưỡng tương đối" thành "làm tròn theo cỡ số" (nay có lý do). 4-05 thêm dòng thay số cho đẳng thức. **Chưa làm:** chặn $e/(1-\gamma)$; ô "Sai số" ở 4-08 giữ nguyên; chưa có "không lấy mẫu". **Lỗi mới:** chú thích mới ở 4-03 hiện sai ký hiệu (xem đề xuất 2). |
| 2. Đặt lại câu bắc cầu ở 4-10 | Có | **Tốt.** Câu đã bỏ. Trang L03-5-01 tự mở bài toán "chính sách nào tốt nhất". |
| 3. Lấp hai chỗ phải đoán ở 4-09 | Có | **Tốt.** Ba trọng số có ngoặc "→M, →N, →Q". Hình có dòng "P: (¾; ¼), (¼; ¼)" và "[A \| r], A = I − ½P", nên thấy được $1-\tfrac12\cdot\tfrac34=\tfrac58$. |
| 4. Nghĩa của $q$ ở 4-02; "π chọn: q = v" ở 4-06 | Có | **Tốt**, đúng chữ đề xuất. |
| 5. Tinh chỉnh | Phần lớn | Đã làm: tiêu đề 4-01 "hữu hạn bước"; "kiểm hàng Nóng"; 4-05 ghi "cột Mát đã 0" và "(ba chữ số)". Chưa làm: tô vàng ô 0 của $A$ ở 4-05; "luôn nhanh" trong tiêu đề 4-05; đầu cột "$(s',\rho)$: $w=\pi\cdot p$" ở 4-04. Ba chỗ này đều nhỏ. |

---

## Nhận xét theo trang

- **L03-4-00.** Đúng NT-RL-18: năm cụm từ khóa, không có dòng dẫn.
- **L03-4-01.** Trang ý tưởng tốt:
  - mở bằng vấn đề;
  - hình mang trọn phép khử và thế ngược, có lý do của hệ số $\tfrac13$;
  - tiêu đề nay đối được với chuỗi Neumann vô hạn.

  Tinh chỉnh: cạnh "v(N) = 2,5" ghi "= (5/3)/(2/3)".
- **L03-4-02.**
  - Đầu ra đã đúng nghĩa.
  - Mỗi lời gọi trong listing có chú thích nối về một tính chất: duy nhất, phương trình Bellman, $q$ theo $v$.
- **L03-4-03.**
  - Chú thích "▷ = ‖A(v − v_π)‖∞" là bước đúng hướng.
  - Trên ảnh, dòng này hiện thành "//A(v − v_π)//∞": dấu chuẩn bị in nghiêng thành hai dấu gạch chéo, và chỉ số π hiện dấu gạch dưới. Sinh viên dễ đọc "//" như một phép toán lạ. Trong khi đó, dòng `e ← ‖v − r − γPv‖∞` ngay bên trái lại hiện đúng.
  - Chú thích chưa nói vì sao đẳng thức đúng: vì $Av_\pi=r$.
- **L03-4-04.** Vẫn là hình tốt nhất của mạch, nối từng cạnh với ô của nó, có "không cột Q".
- **L03-4-05.**
  - Đi đúng thứ tự listing; có lý do của $\eta$; dòng "Trực quan." cho thấy phần dư bằng $A$ nhân sai lệch.
  - Chỗ hụt: có hai số, sai lệch thật $0{,}00033$ và phần dư $0{,}00025$, nhưng không có câu nào nói phần dư qua ngưỡng thì sai lệch được chặn bởi bao nhiêu.
  - Số 10 trong ngưỡng không ghi nguồn.
- **L03-4-06.**
  - Biểu đồ đạt: có vạch $v$, phần vượt, và nhãn "π chọn: q = v" cho phép tự kiểm bằng mệnh đề ở L03-2-06.
  - Diễn giải đọc thẳng từ hình.
- **L03-4-07.** Đúng vai trò trang cài đặt; ba điểm lưu ý, không có đoạn mã.
- **L03-4-08.**
  - Hình bậc thang và hai thanh chi phí đủ nhãn.
  - Hàng "Sai số" chưa nói hai điều bước 9 của NT-RL-14 đòi:
    - phép giải trực tiếp không lấy mẫu, nên không có độ chệch và phương sai;
    - chặn sai số theo phần dư.
- **L03-4-09.** Đúng cao trào: kiểm đúng chỗ khó (trọng số $\pi\cdot p$ khác 1, cạnh sang Q) và điền ô "?" bằng số. Hai chỗ phải đoán lần trước đã hết.
- **L03-4-10.**
  - Đề lấy từ tệp bài tập, có nguồn, lời giải không trên mặt trang, gợi ý nối với LẬP-HỆ. Đúng luật.
  - Còn bỏ lỡ một liên kết: bảng (b) chính là đầu ra của ĐÁNH-GIÁ-GIẢI-HỆ với $n=25$, nhưng trang không nói. Sinh viên có thể nghĩ bảng (b) "cho sẵn".

---

## Kiểm trình tự NT-RL-14 cho Bài 03

| Bước | Trang | Đánh giá |
|---|---|---|
| Giới hạn của Bài 02 | L03-1-05, L03-1-09 | Có: ô "?" của chọn đều; "chuỗi cần thưởng kỳ vọng không đổi từ bước 1". |
| 1. Bài toán | L03-1-05 | Có (đánh giá chính sách). |
| 2. Ví dụ chung xe đua | L03-1-06 | Có, theo CS188; một cách tham số hóa ($\gamma=\tfrac12$) dùng suốt mạch 4. |
| 3. Ứng dụng có nguồn | L03-1-08 | Có: tồn kho (Szepesvári, 2010), backgammon (Bertsekas, 2020). |
| 4. Tính chất | Mạch 2, mạch 3 | Có. Hai mạch khái niệm đi đúng vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → câu hỏi. |
| 5. Ý tưởng, kèm một cập nhật tính tay | L03-4-01 | Có. |
| 6. "Thuật toán." với listing, hàm con có tên | L03-4-02, L03-4-03 | Có. |
| 7. Chạy tay hiện dần ngay sau listing | L03-4-04 đến L03-4-06 | Có, theo đúng thứ tự hàm con. |
| 8. Cài đặt (không mã) | L03-4-07 | Có. |
| 9. Đánh giá ("Hội tụ: …") | L03-4-08 | Có điểm dừng, điều kiện ($\gamma<1$), chi phí, bộ nhớ. **Thiếu cụm chệch–phương sai** ("không lấy mẫu") và **chặn sai số theo phần dư**. |
| 10. Cải tiến | — | Bài khái niệm, không đòi. |
| "Câu hỏi:" của mạch | L03-4-09 | Có. |
| Bài tập cuối mạch | L03-4-10 | Có. |
| Bài tập tổng hợp có "Lời giải:" | L03-6-12, L03-6-13 | Đúng chỗ: cuối mạch nội dung cuối, ngoài mạch này. |
| Ranh giới với Bài 02 | Toàn mạch | Đạt. Không định nghĩa lại MDP, lợi tức, $v_\pi$, $q_\pi$; "giá trị khi ấn định hành động đầu" ở 4-02 chỉ là lời nhắc. |
| Giả thiết | 4-02, 4-07, 4-08 | Đúng ghi chú: MDP hữu hạn, $\gamma<1$. Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn (L03-5-05, L03-6-05). |

Trình tự lõi của mạch đúng:
- vấn đề, trực giác và ví dụ có số ở 4-01;
- phát biểu ở 4-02, 4-03;
- vận dụng ở 4-04 đến 4-08;
- kiểm tra ở 4-09;
- bài tập ở 4-10.

Lần này không còn chỗ lệch thứ tự. Bước 9 thiếu một mục nội dung; tôi tính chỗ này vào tiêu chí "Cân bằng trực giác–chứng minh", không tính vào "Mạch dẫn dắt".

---

## Đề xuất, theo thứ tự ưu tiên (không thêm trang)

### 1. Nói phần dư qua ngưỡng thì nghiệm đúng đến đâu (L03-4-05, L03-4-08, L03-4-03)

Đây là vận dụng chuỗi Neumann (L03-3-05) và dòng (1) ở L03-3-06: $v-v_\pi=A^{-1}\cdot\text{phần dư}=\sum_k\gamma^kP^k\cdot\text{phần dư}$, mỗi số hạng không vượt $\gamma^k e$. Kết quả này cũng dọn đường cho dòng (3)–(4) ở L03-6-06, nơi đúng phép này được dùng với $u$.
- **L03-4-05:** thay dòng "Trực quan." bằng một dòng giữ cả hai chiều:
  > Trực quan. Phần dư $=A(v-v_\pi)$; ngược lại, Neumann: $\lvert v-v_\pi\rvert\le\dfrac{0{,}00025}{1-\tfrac12}=0{,}0005$ (thật $0{,}00033$).

  Dòng này sửa luôn hiểu lầm "sai lệch ≤ phần dư", vì sai lệch thật lớn hơn phần dư. Trang này chưa có phần tử mới nào khác, nên chặn này là phần tử mới duy nhất của trang.
- **L03-4-08:** đổi ô "Sai số" thành "làm tròn, ≤ e/(1 − γ); không lấy mẫu". Ô này trả lời cả mục chệch–phương sai của bước 9. Theo ước của tôi, trang hiện khoảng 30 âm tiết, sau khi thêm khoảng 38, còn dưới trần 40 của trang "Hội tụ" có hình.
- **L03-4-03 (tùy chọn):** thêm một dòng chú thích dưới `e ← …`: "▷ ‖v − vπ‖∞ ≤ e/(1 − γ)". Cột trái hiện 9 dòng, nên vẫn dưới 14.

### 2. Sửa ký hiệu hiển thị sai ở L03-4-03

- Dòng chú thích "▷ = ‖A(v − v_π)‖∞" phải hiện đúng ký hiệu, giống dòng `e ← ‖v − r − γPv‖∞` ngay bên trái: dấu chuẩn không bị nghiêng, π là chỉ số dưới chứ không phải "_π".
- Nhân tiện thêm lý do: "▷ = ‖A(v − vπ)‖∞, vì Avπ = r". Chữ trong khối mã giả không tính âm tiết.

### 3. Nối bài tập với thuật toán (L03-4-10)

- Đổi nhãn hình (b) thành "(b) $v_\pi$: hệ 25 ẩn" (≤ 5 âm tiết). Sinh viên sẽ thấy bảng (b) chính là đầu ra của ĐÁNH-GIÁ-GIẢI-HỆ, và bài tập là kiểm một hàng của hệ, đúng như Gợi ý nói.
- Trang "Bài tập" không lời giải có trần 60 âm tiết, nên còn chỗ.

### 4. Tinh chỉnh còn lại

- **L03-4-05:**
  - ghi ngưỡng là "$10^{-3}\cdot\max(1;10)$" để số 10 có nguồn;
  - tô vàng ô 0 ở hàng Nóng, cột Mát của $A$, giống ô 0 ở 4-01;
  - tiêu đề: "Chạy tay: luôn nhanh, GIẢI-TUYẾN-TÍNH, KIỂM-PHẦN-DƯ".
- **L03-4-04:** đầu cột "$(s',\rho)$: $w=\pi\cdot p$", để trùng tên biến của listing.
- **L03-4-01:** cạnh "v(N) = 2,5" ghi "= (5/3)/(2/3)". Tương tự ở 4-09: "v(N) = −4,2/(17/20)".
- **L03-4-09:** ngoặc thứ ba ghi "→Q: không cột", nhắc lại quy tắc ở 4-04.

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Điểm trừ | Cách sửa |
|---|---|---|---|
| L03-4-05, L03-4-08 | Hiểu trực quan thuật toán; Cân bằng trực giác–chứng minh; Ý đồ của mạch (qua điều kiện của mục Kể lại) | KIỂM-PHẦN-DƯ chỉ có chiều "sai lệch ⇒ phần dư". Không có chặn ngược, nên không nói được qua ngưỡng thì $v$ đúng đến đâu. Ví dụ ở 4-05 còn gợi hiểu lầm "sai lệch ≤ phần dư". | Đề xuất 1. |
| L03-4-08 | Cân bằng trực giác–chứng minh | Bước 9 thiếu cụm chệch–phương sai ("không lấy mẫu"). | Đề xuất 1. |
| L03-4-05 | Liên kết ví dụ–toán | Số hạng $e$ chưa có nghĩa "làm gì với kết quả"; thừa số $\max(1,\lVert r\rVert_\infty)=10$ không ghi trên dòng thay số. | Đề xuất 1, đề xuất 4. |
| L03-4-03 | Liên kết ví dụ–toán (nhỏ) | Ký hiệu trong chú thích hiện sai ("//", "v_π"), và chưa có lý do của đẳng thức. | Đề xuất 2. |
| L03-4-10 | Từ lý thuyết đến thuật toán (nhỏ, không trừ điểm) | Bảng (b) không được nối với đầu ra của thuật toán. | Đề xuất 3. |

---

## Câu hỏi cho tác giả

1. Trang L03-4-07 có tên hàm thư viện `np.linalg.solve` (và "numpy" ở tiêu đề). Câu hỏi này đã nêu ở lần trước và chưa có trả lời: một tên hàm có tính là "đoạn mã trên trang" không? Tôi không trừ điểm.
2. Nếu tác giả tính chặn $\lVert v-v_\pi\rVert_\infty\le e/(1-\gamma)$ là một phần tử mới, xin đặt nó ở 4-05, nơi chưa có phần tử mới nào, còn 4-08 chỉ ghi "không lấy mẫu". Cả hai cách đều nằm trong luật.
3. L03-4-05 rất dày: bảng có nhiều công thức nội dòng trong ô, và tôi ước sát trần 40 âm tiết. Xin chạy `deck_lint.py` để xác nhận trần "≤ 4 ký hiệu nội dòng" có áp cho ô bảng không. Nếu có áp thì chỉ sửa được bằng cách tách trang, trái trần trang. Vì vậy tôi không trừ điểm, và cũng không đề xuất vẽ thêm hình về phần dư ở trang này.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: ý đồ kể lại trọn được từ 4-01 và 4-09, nhưng mục Kể lại còn một chỗ "không rút ra được" (bảo đảm của phần dư, L03-4-05, L03-4-08), nên chưa đủ điều kiện cho 9. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi hàm con có lời, lý do và lượt chạy tay khớp listing; riêng KIỂM-PHẦN-DƯ chưa nói qua ngưỡng thì nghiệm đúng đến đâu. |
| Mạch dẫn dắt | 9 | Mốc 9: thứ tự mười bước đúng, câu bắc cầu lạc chỗ đã bỏ, lý do của $\eta$ có tại chỗ; các góp ý còn lại chỉ là tinh chỉnh tiêu đề. |
| Trực quan hóa | 9 | Mốc 9: phép khử (4-01, 4-09), lập hệ (4-04), so sánh $q$–$v$ (4-06) và chi phí (4-08) đều được vẽ và đọc được không cần chữ ở chỗ khác; còn lại là tinh chỉnh (tô ô 0 ở 4-05). |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức có dòng thay số, nghĩa của $q$ đã sửa; còn $e$ chưa có nghĩa "làm gì với kết quả", và số 10 của ngưỡng không ghi nguồn. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: tính đúng, chi phí và đẳng thức phần dư đều có trực giác trên ví dụ và lý do; còn thiếu chặn sai số theo phần dư và cụm chệch–phương sai của bước 9. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi bước listing gắn với một tính chất (định nghĩa $P,r$; tổng hàng; nghiệm duy nhất; $A(v-v_\pi)$, làm tròn theo cỡ số; $q$ theo $v$); nối bảng (b) ở 4-10 với thuật toán chỉ là tinh chỉnh. |
