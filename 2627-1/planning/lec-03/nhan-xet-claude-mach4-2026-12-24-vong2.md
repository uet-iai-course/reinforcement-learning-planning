# Nhận xét của Claude CLI (thay Codex): mạch 4 "Đánh giá chính sách bằng giải hệ", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `764dc98` cộng thay đổi chưa commit; 11 trang (L03-4-00, L03-4-01, L03-4-02, L03-4-03, L03-4-04, L03-4-05, L03-4-06, L03-4-07, L03-4-08, L03-4-09, L03-4-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,57).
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
# Nhận xét bản chỉnh sửa: mạch 4 "Đánh giá chính sách bằng giải hệ" (Bài 03)

**Tóm tắt.** Bản này tốt hơn rõ so với lần trước:
- Trang mở mạch L03-4-01 đã nêu vấn đề và có hình khử Gauss.
- L03-4-04 nói vì sao chọn luôn nhanh.
- KIỂM-PHẦN-DƯ ở L03-4-05 nay chạy trên số đã làm tròn, nên phần dư khác 0.
- Trang hội tụ L03-4-08 có hình bậc thang làm đường tính cho $\tfrac23n^3$.
- L03-4-09 đã có đủ bước thế ngược.

Tôi đã tính lại mọi con số: 4-01, 4-04, 4-05 (phần dư $-0{,}00025$, ngưỡng $0{,}01$), 4-06 (bốn giá trị $q$ và cột $q-v$), 4-09 ($\tfrac{17}{20}$, $-\tfrac{84}{17}$, $\tfrac{24}{17}$) và ô giữa lưới ở 4-10 ($0{,}9\cdot\tfrac14\cdot3{,}0=0{,}675$). Tất cả đều đúng.

Còn ba chỗ chính:
1. Trang chưa nói phần dư nhỏ thì $v$ gần $v_\pi$ đến đâu. Đề xuất chặn sai số lần trước chưa làm.
2. Phép so sánh $q$ với $v$ (4-06) và phép giải chọn đều (4-09) vẫn chỉ có chữ và công thức.
3. Còn vài chỗ nhỏ sinh viên phải đoán: $\|r\|_\infty=10$ ở 4-05, "$2n^3$" của nghịch đảo ở 4-08, và hệ số $\tfrac15$ ở 4-09.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 3 kết thúc ở chỗ chọn đều có đúng một giá trị nhưng chưa tính được. Trang mở mạch L03-4-01 nói thẳng: "chọn đều cần thủ tục cho hệ $n$ ẩn". Mạch đi qua các bước sau:
- thử khử Gauss trên $\pi_1$, vì đáp số $(3{,}5;2{,}5)$ đã biết;
- viết thành thuật toán bốn hàm con;
- chạy tay trên luôn nhanh, chính sách có cạnh sang trạng thái kết thúc;
- nêu điểm lưu ý khi cài đặt và chi phí bậc ba;
- áp lên chọn đều để điền ô "?" (L03-4-09): $v\approx(1{,}41;-4{,}94)$.

Vì sao không lập nghịch đảo $(I-\gamma P)^{-1}$ của mạch 3: L03-4-03 ghi "không tính $A^{-1}$", L03-4-08 ghi "nghịch đảo gấp ba". Phần ý đồ kể lại được trọn từ mặt trang.

### 2. Phương pháp và thuật toán

**Khử Gauss trên hệ hai ẩn (L03-4-01)**
- **Ý tưởng:** cộng một bội của hàng này vào hàng kia để một ẩn biến mất. Giải ẩn còn lại, rồi thế ngược lên.
- **Các bước:**
  - Viết hệ của $\pi_1$ thành ma trận mở rộng.
  - Chọn hệ số $\tfrac13$ sao cho hệ số của $v(\mathrm M)$ ở hàng Nóng về 0. Hình tô vàng ô 0.
  - Chia để có $v(\mathrm N)=2{,}5$.
  - Thế lên hàng Mát được $v(\mathrm M)=3{,}5$.
  - Thay lại vào hàng Nóng, ra đúng vế phải 1.
- **Vì sao giải được vấn đề:** hệ hữu hạn ẩn nên sau hữu hạn bước khử thì xong. Không cần cộng chuỗi.
- **Khác cách trước:** Bài 02 cộng chuỗi hình học hoặc liệt kê đường đi (bảng L03-1-05). Ở đây khử một lần, dùng được cho mọi hệ.
- **Chỗ phải đoán:** cách khử hệ $n$ ẩn (khử lần lượt từng cột, khối còn lại nhỏ dần) chỉ có thể suy ra từ hình bậc thang ở L03-4-08. Listing L03-4-03 chỉ ghi "giải bằng khử Gauss". Sinh viên đoán được nhưng phải nối hai trang xa nhau.

**ĐÁNH-GIÁ-GIẢI-HỆ (L03-4-02, L03-4-03)**
- **Ý tưởng:** gom phương trình Bellman của mọi trạng thái thành một hệ tuyến tính, giải đúng một lần, thay nghiệm lại để kiểm, rồi tính giá trị hành động.
- **LẬP-HỆ:**
  - Với mỗi trạng thái, xét mỗi hành động mà chính sách có thể chọn và mỗi phản hồi (trạng thái kế, thưởng) có thể xảy ra.
  - Trọng số của phản hồi bằng xác suất chọn nhân xác suất phản hồi.
  - Cộng "trọng số × thưởng" vào ô thưởng của hàng.
  - Nếu trạng thái kế không kết thúc, cộng trọng số vào ô (hàng này, cột trạng thái kế). Trạng thái kết thúc không có cột (hình 4-04: "không cột Q").
  - Cuối cùng kiểm không hàng nào có tổng vượt 1.
- **GIẢI-TUYẾN-TÍNH:** chuyển vế thành $A=I-\gamma P$, khử Gauss, không lập nghịch đảo. Chú thích "duy nhất: $\gamma<1$, tổng hàng ≤ 1" nối bước này với mạch 3.
- **KIỂM-PHẦN-DƯ:** thay nghiệm vào hệ, lấy độ lệch lớn nhất. Nếu độ lệch vượt ngưỡng thì báo sai số làm tròn lớn.
- **TÍNH-Q:** ấn định hành động đầu, lấy trung bình theo phản hồi của thưởng cộng giá trị chiết khấu của trạng thái kế. Đầu ra ghi rõ $q$ dùng để làm gì: được hay mất khi đổi hành động đầu.
- **Vì sao giải được vấn đề:** nghiệm của hệ chính là $v_\pi$ khi $\gamma<1$. Dòng "Bảo đảm" ở L03-4-08 nói điều này và nối về mạch 3.
- **Khác cách trước:** dùng được cho mọi chính sách, kể cả ngẫu nhiên (chọn đều ở 4-09), và dừng sau hữu hạn phép tính.
- **Không rút ra được từ trang chiếu:**
  - Phần dư nhỏ thì $v$ sai khác $v_\pi$ nhiều nhất bao nhiêu. Hàng "Sai số" chỉ ghi "chỉ làm tròn" (L03-4-03, L03-4-08).
  - Vì sao ngưỡng nhân với $\max(1,\|r\|_\infty)$, tức vì sao dùng ngưỡng tương đối theo cỡ thưởng. Ở L03-4-05, số 10 trong $\max(1,10)$ không được gọi là $\|r\|_\infty$ (L03-4-03, L03-4-05).
  - Vì sao tính tay dùng $\eta=10^{-3}$ mà cài đặt dùng $10^{-9}$. Đoán được là do làm tròn ba chữ số, nhưng trang không nói (L03-4-05, L03-4-07).

### 3. Công thức chính

| Công thức | Kể lại bằng lời, chỉ từ mặt trang | Chỗ thiếu |
|---|---|---|
| $(I-\gamma P_\pi)v=r_\pi$ (4-01, 4-03) | Từ $v=r+\gamma Pv$: giá trị bằng thưởng một bước cộng giá trị chiết khấu của bước sau, chuyển vế. | Đủ. |
| $w=\pi(a\mid s_i)\,p(s',\rho\mid s_i,a)$; $r_i\mathrel{+}=w\rho$; $P_{ij}\mathrel{+}=w$ (4-02) | $w$ là xác suất "chọn $a$ rồi gặp phản hồi này". $r_i$ dồn thành thưởng kỳ vọng một bước, $P_{ij}$ dồn thành xác suất sang $s_j$. Hình 4-04 nối từng cạnh với ô của nó. Ở 4-09 trọng số $\tfrac12\cdot\tfrac12$ cho thấy vai trò của $\pi$. | Đủ (qua 4-04 cùng 4-09). |
| Tổng hàng $>1+\eta$ thì báo lỗi (4-02) | Tổng hàng là xác suất không kết thúc. Chú thích "duy nhất: … tổng hàng ≤ 1" nói đây là điều kiện để nghiệm duy nhất. | Đủ. |
| $e=\|v-r-\gamma Pv\|_\infty$ so với $\eta\max(1,\|r\|_\infty)$ (4-03, 4-05) | $e$ là độ lệch lớn nhất khi thay nghiệm vào hệ. Ví dụ: $-0{,}00025$ ở hàng Mát, so với $0{,}01$ thì qua. | Không có đường từ $e$ đến sai số của $v$. Thừa số $\max(1,\|r\|_\infty)$ không có nghĩa trên trang. **Không rút ra được từ trang chiếu (L03-4-03, L03-4-08).** |
| $q(s,a)=\sum p\,[\rho+\gamma v(s')]$ (4-03, 4-06) | Ấn định hành động đầu, trung bình thưởng cộng giá trị kế chiết khấu. Cột $q-v$ là phần được khi đổi hành động đầu: $+\tfrac43$ ở Mát, $+\tfrac{25}3$ ở Nóng. | Đủ. |
| $\sum_{k=1}^{n-1}2(n-k)^2\approx\tfrac23n^3$ (4-08) | Bước khử thứ $k$ sửa một khối $(n-k)^2$ ô, mỗi ô một phép nhân và một phép trừ. Cộng lại được bậc ba. | Hình có $4^2,3^2,2^2$ nhưng thiếu $1^2$ và không ghi $k$ nào ứng với khối nào. "Nghịch đảo: $2n^3$" chỉ là một thanh, không có lý do. Phải đoán nhẹ (L03-4-08). |

---

## Các đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất lần trước | Đã làm | Mức độ |
|---|---|---|
| 1. Nêu vấn đề ở 4-01; lý do của $\tfrac13$; hình ma trận mở rộng | Có cả ba | **Tốt.** Câu mở trang gần như đúng đề xuất. Hình có mũi tên "$+\tfrac13\times$", ô 0 tô vàng, mũi tên "thế ngược". Còn hai điều: (a) bảng bên phải vẫn giữ nguyên và lặp lại nội dung hình, đẩy số âm tiết lên khoảng 34 trong khi trang có hình có trần 30 (ước đếm, cần chạy `deck_lint.py`); (b) cách ghi "$\tfrac13$: $-\tfrac14+\tfrac13\cdot\tfrac34=0$" dùng dấu hai chấm, hơi khó đọc. |
| 2. Chạy tay trên chọn đều, hoặc tối thiểu sửa nếu giữ luôn nhanh | Theo phương án tối thiểu | **Đạt.** 4-04 có câu nói vì sao chọn luôn nhanh (có cạnh sang trạng thái kết thúc). 4-05 ghi rõ "hàng Nóng một ẩn: không khử", và phần dư tính trên $-0{,}667$ ra khác 0. Chọn đều được giải trọn ở 4-09. Bước khử và trọng số $\pi$ vẫn không xuất hiện trong lượt chạy tay; sinh viên thấy chúng ở 4-01 và 4-09. Chấp nhận được. |
| 3. Hội tụ: hình bậc thang, sửa ký hiệu tổng, chặn sai số | Hình và ký hiệu tổng: có. Chặn sai số: **chưa** | Hình bậc thang và hai thanh "gấp ba" tốt, $\sum_{k=1}^{n-1}$ đã đúng. Hàng "Sai số" vẫn chỉ ghi "chỉ làm tròn, nếu đúng $p$". Đây là chỗ trống lớn nhất còn lại. |
| 4. Nói $q$ dùng để làm gì; nối phép kiểm tổng hàng với lý thuyết | Có | **Tốt.** Đầu ra ghi "$q$: được hay mất khi đổi hành động đầu". Chú thích "duy nhất: $\gamma<1$, tổng hàng ≤ 1" đặt ở dòng GIẢI-TUYẾN-TÍNH. |
| 5. Vẽ $q$ so với $v$; sửa dòng Diễn giải | Diễn giải: có. Hình: **chưa** | Đã dùng đúng "lợi tức kỳ vọng" và bỏ kết luận "chưa tốt nhất". Phép so sánh vẫn là bảng, chỉ tô vàng hai ô. |
| 6. Tinh chỉnh: giá trị $\eta$, thế ngược ở 4-09, tiêu đề 4-05 | Gần đủ | Đã có $\eta=10^{-9}$, dòng thế ngược ra $\tfrac{24}{17}$, tiêu đề 4-05 vừa một dòng. Chưa có cụm "ngưỡng tương đối theo cỡ thưởng". |

---

## Nhận xét theo trang

- **L03-4-00.** Đúng NT-RL-18: năm cụm từ khóa, không có dòng dẫn.
- **L03-4-01.**
  - Mở trang bằng vấn đề, thử trên $\pi_1$ đã biết đáp số: tốt.
  - Hình và bảng nói cùng một việc hai lần. Nên để hình mang phần khử và thế ngược; bảng chỉ còn "lập hệ" và "kiểm" (đề xuất 3).
- **L03-4-02.**
  - Listing đủ bước, chia hàm con có tên, mỗi cột ≤ 14 dòng.
  - Mỗi lời gọi hàm có chú thích nối về một tính chất đã học.
  - $\eta$ dùng cho hai việc (dung sai tổng hàng và ngưỡng phần dư); xem câu hỏi cho tác giả.
- **L03-4-03.**
  - Định nghĩa phần dư rõ.
  - Chú thích TÍNH-Q "làm a trước, sau đó theo π" là khẩu ngữ. Mạch 2 đã đặt tên cho việc này là "ấn định hành động đầu"; nên dùng đúng tên đó (tiêu chí văn phong: thuật ngữ đã định nghĩa phải gọi đúng tên).
  - Listing chưa nói cách khử với $n$ ẩn đi theo từng cột.
- **L03-4-04.** Vẫn là hình tốt nhất của mạch. Câu mở trang trả lời câu hỏi "vì sao luôn nhanh".
- **L03-4-05.**
  - Tám lượt bấm, đi đúng thứ tự listing. Phần dư khác 0 và có phép so với ngưỡng.
  - Số 10 trong $\max(1,10)$ chưa được gọi là $\|r\|_\infty$.
  - Trang dày, ước khoảng 40 âm tiết, sát trần.
- **L03-4-06.**
  - Bảng đúng, cột $q-v$ hay. Diễn giải đúng thuật ngữ. "Cần so sánh các chính sách." mở sang mạch 5 mà không dùng khái niệm của mạch sau.
  - Phép so sánh chưa được vẽ.
- **L03-4-07.**
  - Đúng vai trò trang cài đặt.
  - "Nghịch đảo tốn gấp ba" được nêu trước khi trang 4-08 cho lý do: một chỗ nhắc trước.
  - Trang có $\eta=10^{-9}$ nhưng không nói vì sao khác $10^{-3}$ ở 4-05.
- **L03-4-08.**
  - Hình bậc thang làm đường tính cho chi phí.
  - Nhãn "bước k" không chỉ rõ khối nào ứng với $k$ nào, và thiếu khối $1^2$.
  - "$2n^3$" của nghịch đảo không có lý do.
  - Hàng "Sai số" chưa có chặn theo phần dư.
- **L03-4-09.**
  - Câu hỏi kiểm đúng chỗ khó (trọng số $\pi\cdot p$, cạnh sang trạng thái kết thúc) và điền ô "?": đúng cao trào.
  - Cụm "LẬP-HỆ cho hàng Nóng nào" đọc thành "hàng Nóng nào", gây nhầm.
  - Hàng Mát $(\tfrac34;\tfrac14)$, $r=1{,}5$ xuất hiện trong ma trận mà không nhắc là lấy từ ví dụ ở mạch 3.
  - Hệ số $\tfrac15$ không có lý do kiểu "$-\tfrac18+\tfrac15\cdot\tfrac58=0$" như ở 4-01.
  - Cả phép giải hiện trong một lượt bấm. Câu kết chỉ nói bằng lời rằng ô "?" đã điền, không có con số.
- **L03-4-10.** Đúng luật: đề lấy từ tệp bài tập, có nguồn, lời giải không trên trang. Gợi ý nối với LẬP-HỆ.

---

## Kiểm trình tự NT-RL-14 cho Bài 03

| Bước | Trang | Đánh giá |
|---|---|---|
| Giới hạn của Bài 02 | L03-1-05, L03-1-09 | Có: ô "?" của chọn đều; chuỗi hình học cần thưởng kỳ vọng không đổi. |
| 1. Bài toán | L03-1-05 | Có. |
| 2. Ví dụ chung xe đua | L03-1-06 | Có, nguồn CS188. |
| 3. Ứng dụng có nguồn | L03-1-08 | Có: tồn kho (Szepesvári, 2010), backgammon (Bertsekas, 2020). |
| 4. Tính chất | mạch 2, mạch 3 | Có: phương trình Bellman, dạng ma trận, nghiệm duy nhất khi $\gamma<1$. |
| 5. Ý tưởng kèm một cập nhật tính tay | L03-4-01 | Có, đã nêu vấn đề ở đầu trang. |
| 6. "Thuật toán." với listing, hàm con có tên | L03-4-02, L03-4-03 | Có. |
| 7. Chạy tay hiện dần ngay sau listing | L03-4-04 đến L03-4-06 | Có, đúng thứ tự hàm con. Bước khử thấy ở 4-01 và 4-09, không thấy trong lượt chạy tay. |
| 8. Cài đặt (không mã) | L03-4-07 | Có. Nhắc trước "gấp ba" (điểm trừ nhỏ của Mạch dẫn dắt). |
| 9. Đánh giá ("Hội tụ: …") | L03-4-08 | Có điểm dừng, chi phí, bộ nhớ. Thiếu chặn sai số. |
| 10. Cải tiến | — | Bài khái niệm, không đòi. |
| "Câu hỏi:" của mạch | L03-4-09 | Có. |
| Bài tập cuối mạch | L03-4-10 | Có. |
| Bài tập tổng hợp có "Lời giải:" | L03-6-12, L03-6-13 | Đúng chỗ (cuối mạch nội dung cuối), ngoài mạch này. |
| Ranh giới với Bài 02 | toàn mạch | Đạt. Không định nghĩa lại MDP, lợi tức, $v_\pi$, $q_\pi$. |
| Giả thiết | 4-02, 4-07, 4-08 | Đúng ghi chú: MDP hữu hạn, $\gamma<1$. Sự tồn tại nghiệm của phương trình tối ưu không thuộc mạch này (dẫn nguồn ở L03-6-05). |

Trình tự lõi của mạch:
- **Vấn đề:** 4-01, dòng mở trang.
- **Trực giác và ví dụ có số:** hình và bảng ở 4-01.
- **Phát biểu:** 4-02, 4-03.
- **Vận dụng:** 4-04 đến 4-06, sau đó là cài đặt và hội tụ.
- **Kiểm tra:** 4-09.

Không còn chỗ lệch lớn. Chỉ còn chỗ nhắc trước ở 4-07.

---

## Đề xuất, theo thứ tự ưu tiên (không thêm trang)

### 1. Cho KIỂM-PHẦN-DƯ một bảo đảm (L03-4-08, L03-4-03)

- **L03-4-08, hàng "Sai số":** thay "chỉ làm tròn, nếu đúng $p$" bằng $\|v-v_\pi\|_\infty\le e/(1-\gamma)$.
- **Nối thêm vào dòng "Bảo đảm":** "phần dư $=(I-\gamma P)(v-v_\pi)$, rồi chuỗi Neumann". Đây là vận dụng định lý ở L03-3-05 và dòng (1) ở L03-3-06, không phải khái niệm mới.
- **Một dòng thay số từ lượt chạy tay 4-05:** "luôn nhanh: chặn $0{,}00025/(1-\tfrac12)=0{,}0005$; sai thật $|{-0{,}667}+\tfrac23|\approx0{,}00033$".
- Trang có hình nên trần 40 âm tiết. Chữ thay thế ngắn hơn chữ cũ, nên vẫn vừa.
- **Nếu tác giả tính chặn sai số là phần tử mới thứ hai của 4-08** (cạnh chi phí): đặt dòng chặn thành chú thích trong listing KIỂM-PHẦN-DƯ ở 4-03, "▷ $\|v-v_\pi\|_\infty\le e/(1-\gamma)$". Chữ trong khối mã giả không tính âm tiết.
- **Thêm chú thích ở dòng ngưỡng (4-03):** "▷ tương đối theo cỡ thưởng".

### 2. Vẽ phép so sánh $q$ với $v$ (L03-4-06)

**Hình đề xuất** (thay hai cột $v(s)$ và $q-v$ của bảng):
- Biểu đồ cột, trục dọc từ $-10$ đến $1$. Hai nhóm: Mát và Nóng.
- Mỗi nhóm có cột chậm (viền liền) và cột nhanh (viền đứt):
  - Mát: chậm $0{,}67$, nhanh $-0{,}67$.
  - Nóng: chậm $-1{,}67$, nhanh $-10$.
- Ở mỗi nhóm một vạch ngang đứt ghi $v(s)$: $-0{,}67$ ở Mát, $-10$ ở Nóng.
- Cột chậm vượt vạch thì tô vàng, kèm mũi tên ghi "$+\tfrac43$" ở Mát và "$+\tfrac{25}3$" ở Nóng.

Với hình này, Diễn giải đọc thẳng được từ hình. Trang có hình thì trần 30 âm tiết; rút "Từ $v=\dots$, tính bốn $q$." thành "Từ $v=(-\tfrac23;-10)$:".

### 3. Bỏ phần lặp ở L03-4-01

- Giữ hình làm phần chính.
- Bảng chỉ còn hai hàng: "lập hệ" và "kiểm". Bỏ hàng "khử Gauss" và hàng "giải, thế ngược", vì hình đã có ô 0 tô vàng, $v(\mathrm N)=2{,}5$, $v(\mathrm M)=3{,}5$ và mũi tên thế ngược.
- Đưa lý do của hệ số vào nhãn mũi tên: "$+\tfrac13\times$: $-\tfrac14+\tfrac13\cdot\tfrac34=0$".

Trang về dưới trần 30.

### 4. L03-4-09: vẽ lời giải và chốt ô "?" bằng số

- **Sửa câu hỏi:** "Chọn đều: LẬP-HỆ cho hàng Nóng ra sao, hệ cho giá trị nào?"
- **Thay công thức hiển thị thứ hai bằng hình** cùng kiểu 4-01:
  - Ma trận mở rộng: hàng M là $\tfrac58,\ -\tfrac18 \mid 1{,}5$; hàng N là $-\tfrac18,\ \tfrac78 \mid -4{,}5$.
  - Mũi tên cong từ hàng M xuống hàng N ghi "$+\tfrac15\times$: $-\tfrac18+\tfrac15\cdot\tfrac58=0$".
  - Ma trận sau khử: hàng N thành $0,\ \tfrac{17}{20} \mid -4{,}2$, ô 0 tô vàng.
  - Bên cạnh ghi $v(\mathrm N)=-\tfrac{84}{17}\approx-4{,}94$; mũi tên "thế ngược" lên $v(\mathrm M)=\tfrac{24}{17}\approx1{,}41$.
- **Thêm "Nhắc lại:"** "hàng Mát $(\tfrac34;\tfrac14)$, $r=1{,}5$", là ví dụ đã tính ở mạch 3.
- **Thay câu kết bằng:** "Ô "?" đã điền: chọn đều $v\approx(1{,}41;\,-4{,}94)$."
- **Chia lượt bấm:** trọng số $w$, rồi $r_{\mathrm N}$, rồi phép khử, rồi thế ngược.

### 5. Nối listing với cách khử $n$ ẩn và với chi phí (L03-4-03, L03-4-08)

- **L03-4-03:** thêm hai dòng chú thích dưới "giải Av = r bằng khử Gauss": "▷ khử cột k dưới đường chéo, k = 1..n−1" và "▷ thế ngược từ hàng n lên". Cột hiện còn chỗ, vẫn ≤ 14 dòng.
- **L03-4-08, hình bậc thang:** ghi rõ "k = 1: 4²", "k = 2: 3²", "k = 3: 2²", "k = 4: 1²", thêm khối $1^2$ còn thiếu.
- **Thanh nghịch đảo:** thêm nhãn "n vế phải: các cột của I" để sinh viên thấy vì sao lập nghịch đảo tốn hơn giải.

### 6. Tinh chỉnh

- **L03-4-07:**
  - Bỏ "gấp ba" ở trang này (để 4-08 nói), viết "Gọi np.linalg.solve, không lập nghịch đảo."
  - Bullet $\eta$: "$\eta=10^{-9}$ với số thực 64 bit; tính tay làm tròn ba chữ số nên dùng $10^{-3}$".
- **L03-4-05:** ghi "$\|r\|_\infty=10$" ở hàng ngưỡng.
- **L03-4-03:** "▷ làm a trước, sau đó theo π (qua v)" đổi thành "▷ ấn định a ở bước đầu, rồi theo π (qua v)".

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Điểm trừ | Cách sửa |
|---|---|---|---|
| L03-4-03, L03-4-08 | Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán; Hiểu trực quan thuật toán | KIỂM-PHẦN-DƯ không gắn với bảo đảm nào. Trang không nói phần dư nhỏ thì $v$ sai bao nhiêu, cũng không nói vì sao ngưỡng là tương đối. | Đề xuất 1. |
| L03-4-06, L03-4-09 | Trực quan hóa | Phép so sánh $q$ với $v$ và phép giải chọn đều chỉ có bảng và công thức. | Đề xuất 2, 4. |
| L03-4-05, L03-4-08, L03-4-09 | Liên kết ví dụ–toán | Số 10 không được gọi là $\|r\|_\infty$. "$2n^3$" không có lý do. Hình bậc thang thiếu nhãn $k$. Hệ số $\tfrac15$ không có lý do. | Đề xuất 4, 5, 6. |
| L03-4-07 | Mạch dẫn dắt | "Gấp ba" được nêu trước khi 4-08 cho lý do. | Đề xuất 6. |
| L03-4-03 | Hiểu trực quan thuật toán | Listing không nói khử với $n$ ẩn đi theo từng cột; phải nối với hình ở 4-08. | Đề xuất 5. |
| L03-4-01 | Mạch dẫn dắt (nhỏ) | Hình và bảng lặp nội dung; trang có thể vượt trần 30 âm tiết. | Đề xuất 3. |
| L03-4-03 | Văn phong (tính vào Mạch dẫn dắt) | "làm a trước" thay cho thuật ngữ đã có "ấn định hành động đầu". | Đề xuất 6. |

---

## Câu hỏi cho tác giả

1. Trang cài đặt L03-4-07 có tên hàm `np.linalg.solve` ở cả tiêu đề lẫn một bullet. Một tên hàm thư viện có tính là "đoạn mã trên trang" không? Tôi không trừ điểm vì chỗ này.
2. $\eta$ vẫn dùng cho hai việc: dung sai tổng hàng ở LẬP-HỆ và ngưỡng phần dư. Tác giả có muốn tách thành hai tham số không? Đây là lựa chọn thiết kế, không phải điểm trừ.
3. Đề xuất 1 đặt chặn sai số ở trang "Hội tụ: …". Nếu tác giả tính đó là phần tử mới thứ hai của trang (cạnh chi phí), xin chọn đặt trong chú thích listing ở 4-03. Cả hai cách đều nằm trong luật, nên điểm trừ đã tính.
4. Số âm tiết của L03-4-01 (ước khoảng 34, trang có hình) và L03-4-05 (ước khoảng 40) là tôi đếm tay. Xin chạy `deck_lint.py` để xác nhận.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: ý đồ kể lại trọn được từ 4-01 và 4-09, nhưng mục Kể lại còn chỗ không rút ra được (bảo đảm của phần dư), nên chưa đủ điều kiện cho 9. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: các bước, lý do và lượt chạy tay khớp listing; KIỂM-PHẦN-DƯ chỉ có công thức, không nói bảo đảm gì, và cách khử với $n$ ẩn phải nối với hình ở 4-08. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: đã có vấn đề ở đầu mạch và lý do chọn luôn nhanh; còn chỗ nhắc trước "gấp ba" ở 4-07 và phần lặp ở 4-01. |
| Trực quan hóa | 8 | Mốc 8: các hình ở 4-01, 4-04, 4-08 mang ý chính, nhưng phép so sánh $q$–$v$ (4-06) và phép giải chọn đều (4-09) vẫn viết bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi hàm con có dòng thay số, phần dư nay khác 0; còn $\|r\|_\infty$, "$2n^3$" và $\tfrac15$ chưa có nghĩa hay lý do trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: tính đúng và chi phí đã có lý do (Bảo đảm, hình bậc thang); kết quả "sai số chỉ do làm tròn, phần dư bắt được" vẫn thiếu ý tưởng chứng minh. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi lời gọi trong listing có chú thích nối về một tính chất của mạch 2–3; riêng ngưỡng $\eta\max(1,\|r\|_\infty)$ chưa gắn với tính chất nào. |
