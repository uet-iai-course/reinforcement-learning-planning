# Nhận xét của Claude CLI (thay Codex): mạch 4 "Đánh giá chính sách bằng giải hệ", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `2467396`; 11 trang (L03-4-00, L03-4-01, L03-4-02, L03-4-03, L03-4-04, L03-4-05, L03-4-06, L03-4-07, L03-4-08, L03-4-09, L03-4-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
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
# Nhận xét bản chỉnh sửa lần ba: mạch 4 "Đánh giá chính sách bằng giải hệ" (Bài 03)

**Tóm tắt.** Bản này làm gần hết các đề xuất lần trước, và làm tốt:
- L03-4-06 có biểu đồ cột so sánh $q$ với $v$, đúng như đề xuất.
- L03-4-09 có hình ma trận mở rộng của chọn đều, có lý do của hệ số $\tfrac15$, và chốt ô "?" bằng số.
- Bảng ở L03-4-01 chỉ còn hai hàng.
- Listing ở L03-4-03 ghi rõ "khử cột k = 1..n−1".
- Hình bậc thang ở L03-4-08 có nhãn $k$ và đủ khối $1^2$.
- L03-4-07 bỏ chữ "gấp ba" và nói vì sao tính tay dùng $\eta=10^{-3}$.

Tôi đã tính lại mọi con số. Tất cả đều đúng:
- 4-01: $\tfrac13$, $\tfrac23$, $\tfrac53$, $3{,}5$, $2{,}5$, và dòng kiểm ra 1.
- 4-05: phần dư $-0{,}00025$, ngưỡng $0{,}01$.
- 4-06: bốn giá trị $q$; hai mũi tên $+\tfrac43$, $+\tfrac{25}3$.
- 4-08: $\sum_{k=1}^{n-1}2(n-k)^2\approx\tfrac23n^3$.
- 4-09: $\tfrac58,-\tfrac18,\tfrac78$, $\tfrac{17}{20}$, $-4{,}2$, $-\tfrac{84}{17}$, $\tfrac{24}{17}$.
- 4-10: ô giữa lưới $0{,}9\cdot\tfrac14(2{,}3+0{,}4-0{,}4+0{,}7)=0{,}675\approx0{,}7$.

Còn một chỗ trống chính, nằm từ lần trước: **trang chưa nói phần dư nhỏ thì $v$ gần $v_\pi$ đến đâu**. KIỂM-PHẦN-DƯ chạy được, nhưng không gắn với bảo đảm nào. Ngoài ra có một lỗi mới nhỏ: câu chuyển "Chưa biết chính sách nào tốt hơn." bị đặt trên trang bài tập lưới 5×5 (L03-4-10), nên đọc như nói về lưới.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 3 khẳng định chọn đều có đúng một giá trị (ô "?" ở L03-1-05), nhưng chỉ cho công thức nghịch đảo. L03-4-01 nói thẳng rằng chọn đều cần một thủ tục giải hệ $n$ ẩn: khử Gauss. Mạch đi qua các bước sau:
- thử khử Gauss trên $\pi_1$, vì đã biết đáp số;
- viết thành thuật toán bốn hàm con;
- chạy tay trên luôn nhanh, chính sách có cạnh sang trạng thái kết thúc;
- nêu điểm lưu ý khi cài đặt và chi phí bậc ba;
- điền ô "?": chọn đều có $v\approx(1{,}41;-4{,}94)$.

Phần này kể lại được trọn từ mặt trang. Chỉ có một chỗ: lý do không dùng thẳng $(I-\gamma P)^{-1}r$ của định lý ở mạch 3 phải chờ đến L03-4-08 (thanh "nghịch đảo: gấp ba"). Ở 4-01, chữ "một lần" trong tiêu đề hơi khó hiểu: một lần so với cái gì?

### 2. Phương pháp và thuật toán

**Khử Gauss trên hệ hai ẩn (L03-4-01)**
- **Ý tưởng:** cộng một bội của hàng này vào hàng kia để một ẩn biến mất, giải ẩn còn lại, rồi thế ngược lên.
- **Các bước:**
  - Viết hệ của $\pi_1$ thành ma trận mở rộng.
  - Chọn hệ số $\tfrac13$ vì $-\tfrac14+\tfrac13\cdot\tfrac34=0$. Ô 0 được tô vàng.
  - Hàng Nóng còn một ẩn, cho $v(\mathrm N)=2{,}5$.
  - Thế lên hàng Mát, được $v(\mathrm M)=3{,}5$.
  - Kiểm bằng cách thay lại vào hàng Nóng, ra đúng 1.
- **Vì sao giải được vấn đề:** hệ có hữu hạn ẩn, nên sau hữu hạn bước khử là xong. Không phải cộng chuỗi.
- **Khác cách trước:** Bài 02 cộng chuỗi hình học hoặc liệt kê đường đi (L03-1-05). Chuỗi Neumann ở L03-3-05 có vô hạn số hạng.
- **Chỗ phải đoán nhẹ:** phép chia $\tfrac53:\tfrac23=2{,}5$ không hiện. Dòng "kiểm" không nói là kiểm hàng nào.

**ĐÁNH-GIÁ-GIẢI-HỆ (L03-4-02, L03-4-03)**
- **Ý tưởng:** gom phương trình Bellman của mọi trạng thái thành một hệ tuyến tính. Giải đúng một lần, thay nghiệm lại để kiểm, rồi tính giá trị hành động.
- **LẬP-HỆ:**
  - Với mỗi trạng thái, xét mỗi hành động mà chính sách có thể chọn, và mỗi phản hồi (trạng thái kế, thưởng).
  - Trọng số của phản hồi bằng xác suất chọn nhân xác suất phản hồi.
  - Cộng "trọng số × thưởng" vào ô thưởng của hàng.
  - Nếu trạng thái kế không kết thúc, cộng trọng số vào ô (hàng, cột trạng thái kế). Trạng thái kết thúc không có cột (hình 4-04: "không cột Q").
  - Cuối cùng kiểm không hàng nào có tổng vượt 1.
- **GIẢI-TUYẾN-TÍNH:** chuyển vế thành $A=I-\gamma P$, khử lần lượt từng cột rồi thế ngược, không lập nghịch đảo. Hình bậc thang ở 4-08 cho thấy khối phải sửa nhỏ dần theo $k$.
- **KIỂM-PHẦN-DƯ:** thay nghiệm vào hệ và lấy độ lệch lớn nhất. Nếu độ lệch vượt ngưỡng "tương đối" thì báo sai số làm tròn lớn.
- **TÍNH-Q:** ấn định hành động đầu, rồi theo $\pi$. Lấy trung bình theo phản hồi của thưởng cộng giá trị chiết khấu của trạng thái kế. Biểu đồ 4-06 cho thấy cột nào vượt vạch $v$ thì đổi bước đầu sẽ được lợi.
- **Vì sao giải được vấn đề:** với $\gamma<1$, $A$ khả nghịch và nghiệm là $v_\pi$ (dòng "Bảo đảm" ở 4-08, chú thích "duy nhất" ở 4-02).
- **Khác cách trước:** dùng được cho mọi chính sách, kể cả ngẫu nhiên (chọn đều ở 4-09), và dừng sau hữu hạn phép tính.
- **Không rút ra được từ trang chiếu:**
  - **L03-4-03, L03-4-08:** phần dư qua ngưỡng thì $v$ sai khác $v_\pi$ nhiều nhất bao nhiêu. Hàng "Sai số" vẫn chỉ ghi "chỉ làm tròn, nếu đúng $p$". Không có đường từ $e$ đến sai số của $v$.
  - **L03-4-03:** vì sao ngưỡng phải tương đối theo $\|r\|_\infty$. Trang có chữ "ngưỡng tương đối" nhưng không có lý do.
  - **L03-4-05:** $\eta=10^{-3}$ được dùng trước khi 4-07 nói lý do ("tính tay ba chữ số").

### 3. Công thức chính

| Công thức | Kể lại bằng lời, chỉ từ mặt trang | Chỗ thiếu |
|---|---|---|
| $(I-\gamma P_\pi)v=r_\pi$ (4-01, 4-03) | Từ $v=r+\gamma Pv$: giá trị bằng thưởng một bước cộng giá trị chiết khấu của bước sau; chuyển vế. | Đủ. |
| $w=\pi(a\mid s_i)\,p(s',\rho\mid s_i,a)$; $r_i\mathrel{+}=w\rho$; $P_{ij}\mathrel{+}=w$ (4-02) | $w$ là xác suất "chọn $a$ rồi gặp phản hồi này". $r_i$ dồn thành thưởng kỳ vọng một bước, $P_{ij}$ dồn thành xác suất sang $s_j$. Hình 4-04 nối từng cạnh với ô của nó. | Ở 4-09, ba trọng số $\tfrac14,\tfrac14,\tfrac12$ cho ra hàng $(\tfrac14;\tfrac14)$, nhưng không ghi trọng số nào đi vào ô nào, và trọng số $\tfrac12$ sang Q bị bỏ. Phải đoán nhẹ. |
| Tổng hàng $>1+\eta$ thì báo lỗi (4-02) | Tổng hàng là xác suất không kết thúc. Chú thích "duy nhất: … tổng hàng ≤ 1" nói đây là điều kiện để nghiệm duy nhất. | Đủ. |
| $e=\|v-r-\gamma Pv\|_\infty$ so với $\eta\max(1,\|r\|_\infty)$ (4-03, 4-05) | $e$ là độ lệch lớn nhất khi thay nghiệm đã làm tròn vào hệ. Ở hàng Mát, $-0{,}00025$ so với $0{,}01$ thì qua. | **Không rút ra được từ trang chiếu (L03-4-03, L03-4-08):** qua ngưỡng thì $v$ gần $v_\pi$ đến đâu, và vì sao nhân với $\max(1,\|r\|_\infty)$. |
| $q(s,a)=\sum p\,[\rho+\gamma v(s')]$ (4-03, 4-06) | Ấn định hành động đầu, lấy trung bình của thưởng cộng giá trị kế chiết khấu. Biểu đồ: phần cột vượt vạch $v$ ($+\tfrac43$, $+\tfrac{25}3$) là phần được lợi. | Đầu ra ở 4-02 ghi "$q$: được hay mất khi đổi hành động đầu". Đó là nghĩa của $q-v$, không phải của $q$. Sinh viên có thể tưởng $q(\mathrm M,\mathrm{ch})=\tfrac23$ là phần được lợi. |
| $\sum_{k=1}^{n-1}2(n-k)^2\approx\tfrac23n^3$ (4-08) | Bước khử thứ $k$ sửa một khối $(n-k)^2$ ô, mỗi ô một phép nhân và một phép trừ. Hình ghi $k=1:4^2$ đến $k=4:1^2$. Nghịch đảo phải giải $n$ vế phải (các cột của $I$), nên tốn gấp ba. | Đủ. Hệ số 2 trong "$2n^3$" vẫn chỉ được nêu, chưa có lý do; đây chỉ là tinh chỉnh. |

---

## Các đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất lần trước | Đã làm | Mức độ |
|---|---|---|
| 1. Bảo đảm cho KIỂM-PHẦN-DƯ: chặn $\|v-v_\pi\|_\infty\le e/(1-\gamma)$ và chú thích "ngưỡng tương đối theo cỡ thưởng" | Một phần | Chỉ thêm "▷ ngưỡng tương đối" ở 4-03. **Chưa có chặn sai số.** Hàng "Sai số" ở 4-08 giữ nguyên. Đây vẫn là chỗ trống lớn nhất. |
| 2. Vẽ $q$ so với $v$ ở 4-06 | Có | **Tốt.** Hình đúng như đề xuất: hai nhóm, vạch $v$ đứt, cột chậm tô vàng, mũi tên $+\tfrac43$ và $+\tfrac{25}3$, trục gãy, nhãn "vượt v: đổi bước đầu". Bảng bỏ được hai cột; câu mở trang rút còn "Từ $v=(-\tfrac23;-10)$:". Diễn giải đọc thẳng từ hình. |
| 3. Bỏ phần lặp ở 4-01 | Có | **Tốt.** Bảng còn "lập hệ" và "kiểm". Lý do của $\tfrac13$ nằm ở nhãn mũi tên. |
| 4. 4-09: vẽ lời giải, chốt ô "?" bằng số | Gần đủ | **Tốt.** Câu hỏi đã sửa, có "Nhắc lại:", hình ma trận cùng kiểu 4-01 kèm "$-\tfrac18+\tfrac15\cdot\tfrac58=0$", và câu kết có số. Còn hai chỗ: bước từ $P$ sang $A=I-\tfrac12P$ ($\tfrac58,-\tfrac18,\tfrac78$) không hiện; ba trọng số không ghi đi vào ô nào. |
| 5. Nối listing với khử $n$ ẩn và chi phí | Có | **Tốt.** 4-03 có "khử cột k = 1..n−1, rồi thế ngược". 4-08 có nhãn $k$, khối $1^2$ và "n vế phải: các cột của I". |
| 6. Tinh chỉnh: "gấp ba" ở 4-07, $\eta$, $\|r\|_\infty$, "ấn định a" | Có | 4-07 đã bỏ "gấp ba" và giải thích $10^{-3}$ với $10^{-9}$. 4-05 ghi $\eta\max(1,\|r\|_\infty)=10^{-3}\cdot10$, sinh viên suy được $\|r\|_\infty=10$. 4-03 dùng đúng thuật ngữ "ấn định a". |

---

## Nhận xét theo trang

- **L03-4-00.** Đúng NT-RL-18: năm cụm từ khóa, không có dòng dẫn.
- **L03-4-01.**
  - Mở trang bằng vấn đề, hình mang trọn phép khử và thế ngược. Đây là trang ý tưởng tốt.
  - Chữ "một lần" trong tiêu đề khó hiểu. Đổi thành "hữu hạn bước" sẽ đối được với chuỗi Neumann vô hạn ở L03-3-05, và khớp hàng "Dừng" ở 4-08. Tiêu đề không tính âm tiết.
- **L03-4-02.**
  - Listing đủ bước, các hàm con có tên, mỗi lời gọi có chú thích nối về một tính chất.
  - Dòng "Đầu ra: … $q$: được hay mất khi đổi hành động đầu" gán cho $q$ nghĩa của $q-v$.
- **L03-4-03.**
  - Đã có cách khử theo cột và "ấn định a".
  - KIỂM-PHẦN-DƯ vẫn chưa có bảo đảm. Cột trái mới 10 dòng, còn chỗ cho hai dòng chú thích (xem đề xuất 1).
- **L03-4-04.**
  - Vẫn là hình tốt nhất của mạch.
  - Đầu cột "phản hồi: $\pi\cdot p$" chưa trùng tên biến của listing ($w$, $(s',\rho)$). Nên ghi "$(s',\rho)$: $w=\pi\cdot p$".
- **L03-4-05.**
  - Đi đúng thứ tự listing, phần dư khác 0, có phép so với ngưỡng.
  - Chạy tay không đi qua dòng "khử cột": ma trận đã tam giác. Nên tô vàng ô 0 ở hàng Nóng, cột Mát của $A$, giống ô 0 ở 4-01, để sinh viên thấy cột Mát đã được khử sẵn.
  - $\eta=10^{-3}$ chưa có lý do tại chỗ.
  - Trang dày, cần chạy `deck_lint.py`.
  - Tiêu đề thiếu "luôn nhanh", trong khi 4-04 và 4-06 đều có.
- **L03-4-06.**
  - Biểu đồ đạt yêu cầu.
  - Còn một ý có ích chưa nói: cột "nhanh" ở Mát nằm đúng trên vạch $v$, vì luôn nhanh chọn nhanh (khớp $v=\sum_a\pi q$ ở L03-2-06). Một nhãn ngắn "π chọn: q = v" sẽ cho sinh viên một phép tự kiểm.
- **L03-4-07.** Đúng vai trò trang cài đặt; cả hai tinh chỉnh lần trước đã làm.
- **L03-4-08.**
  - Hình và nhãn đã đủ.
  - Hàng "Sai số" chưa có chặn theo phần dư.
  - Bước 9 của NT-RL-14 có mục độ chệch–phương sai. Với phép giải trực tiếp, mục này chỉ cần một cụm "không lấy mẫu", hiện chưa có.
- **L03-4-09.**
  - Đúng cao trào: kiểm đúng chỗ khó (trọng số $\pi\cdot p$, cạnh sang trạng thái kết thúc) và điền ô "?" bằng số.
  - Còn hai chỗ phải đoán nhẹ đã nêu ở bảng trên ($A$ từ $P$; trọng số nào vào ô nào).
- **L03-4-10.**
  - Đề lấy từ tệp bài tập, có nguồn, lời giải không trên trang, gợi ý nối với LẬP-HỆ. Đúng luật.
  - Câu cuối "Chưa biết chính sách nào tốt hơn." không có chủ thể. Đặt dưới hình lưới, câu này đọc như nói về lưới 5×5, trong khi ý của tác giả là bắc cầu sang mạch 5 về xe đua.

---

## Kiểm trình tự NT-RL-14 cho Bài 03

| Bước | Trang | Đánh giá |
|---|---|---|
| Giới hạn của Bài 02 | L03-1-05, L03-1-09 | Có: ô "?" của chọn đều; chuỗi cần thưởng kỳ vọng không đổi. |
| 1. Bài toán | L03-1-05 | Có. |
| 2. Ví dụ chung xe đua | L03-1-06 | Có, theo CS188. |
| 3. Ứng dụng có nguồn | L03-1-08 | Có: tồn kho (Szepesvári, 2010), backgammon (Bertsekas, 2020). |
| 4. Tính chất | mạch 2, mạch 3 | Có. Hai mạch khái niệm đi đúng trình tự vấn đề → trực giác → ví dụ → phát biểu → vận dụng → câu hỏi. |
| 5. Ý tưởng, kèm một cập nhật tính tay | L03-4-01 | Có. |
| 6. "Thuật toán." với listing, hàm con có tên | L03-4-02, L03-4-03 | Có. |
| 7. Chạy tay hiện dần ngay sau listing | L03-4-04 đến L03-4-06 | Có, đúng thứ tự hàm con. Phép khử và trọng số $\pi\ne1$ thấy ở 4-01 và 4-09; chấp nhận được. |
| 8. Cài đặt (không mã) | L03-4-07 | Có. |
| 9. Đánh giá ("Hội tụ: …") | L03-4-08 | Có điểm dừng, chi phí, bộ nhớ, bảo đảm. **Thiếu chặn sai số theo phần dư**; chưa nói rõ "không chệch, không phương sai". |
| 10. Cải tiến | — | Bài khái niệm, không đòi. |
| "Câu hỏi:" của mạch | L03-4-09 | Có. |
| Bài tập cuối mạch | L03-4-10 | Có. |
| Bài tập tổng hợp có "Lời giải:" | L03-6-12, L03-6-13 | Đúng chỗ (cuối mạch nội dung cuối), ngoài mạch này. |
| Ranh giới với Bài 02 | toàn mạch | Đạt. Không định nghĩa lại MDP, lợi tức, $v_\pi$, $q_\pi$. |
| Giả thiết | 4-02, 4-07, 4-08 | Đúng ghi chú: MDP hữu hạn, $\gamma<1$. Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn, ở L03-5-05 và L03-6-05. |

Trình tự lõi của mạch đúng:
- vấn đề, trực giác và ví dụ có số ở 4-01;
- phát biểu ở 4-02, 4-03;
- vận dụng ở 4-04 đến 4-08;
- kiểm tra ở 4-09.

Chỗ lệch duy nhất là câu bắc cầu sang mạch 5 nằm trên trang bài tập (4-10). Tôi tính đây là một điểm trừ nhỏ của Mạch dẫn dắt.

---

## Đề xuất, theo thứ tự ưu tiên (không thêm trang)

### 1. Cho KIỂM-PHẦN-DƯ một bảo đảm (L03-4-03, L03-4-05, L03-4-08)

Đây là vận dụng định lý ở L03-3-05 và dòng (1) ở L03-3-06, không phải khái niệm mới:
- **L03-4-03:** thêm hai dòng chú thích dưới dòng `e ← …`. Chữ trong khối mã giả không tính âm tiết, và cột vẫn ≤ 14 dòng.
  - "▷ v − r − γPv = (I − γP)(v − v_π)"
  - "▷ Neumann: ‖v − v_π‖∞ ≤ e/(1 − γ)"
- Có thể thêm vào chú thích ngưỡng: "▷ tương đối: v có cỡ ‖r‖∞/(1 − γ)". Câu này cho ý nghĩa của thừa số $\max(1,\|r\|_\infty)$.
- **L03-4-05:** đổi Diễn giải thành "Diễn giải: sai lệch ≤ $0{,}00025/(1-\tfrac12)=0{,}0005$ (thật $0{,}00033$); khớp Bài 02." Đây là dòng thay số cho chặn trên.
- **L03-4-08:** đổi ô "Sai số" thành "không lấy mẫu; ≤ $e/(1-\gamma)$, nếu đúng $p$". Ô này đồng thời trả lời mục độ chệch–phương sai của bước 9. Số âm tiết gần như không đổi so với chữ cũ (ước khoảng 34/40).

### 2. Đặt lại câu bắc cầu (L03-4-10, L03-4-09)

- Bỏ "Chưa biết chính sách nào tốt hơn." khỏi 4-10. Trang L03-5-01 đã tự nêu bài toán "chính sách nào tốt nhất".
- Nếu muốn giữ, chuyển về cuối 4-09 và gắn chủ thể, ví dụ: "Ô "?": $v\approx(1{,}41;-4{,}94)$; còn thiếu: cách so hai vector giá trị." Đây là một giới hạn cụ thể của công cụ vừa học, luật cho phép nêu. Nếu 4-09 sát trần 30, rút "Lời giải: trọng số $\pi\cdot p$:" thành "Lời giải:".

### 3. Lấp hai chỗ phải đoán ở L03-4-09

- Ghi đích của từng trọng số: "$w=\tfrac12\cdot\tfrac12\ (\to\mathrm M),\ \tfrac12\cdot\tfrac12\ (\to\mathrm N),\ \tfrac12\cdot1\ (\to\mathrm Q$: không cột$)$". Có thể thay bằng tô màu: hai trọng số đầu cùng màu với hai ô của hàng, trọng số thứ ba màu xám như ô Q ở 4-04.
- Trong hình, thêm nhãn "[A | r], A = I − ½P" trên ma trận đầu. Một hàng mờ phía trên, "$P$: $(\tfrac34;\tfrac14)$, $(\tfrac14;\tfrac14)$", sẽ cho thấy $1-\tfrac12\cdot\tfrac34=\tfrac58$.

### 4. Sửa nghĩa của $q$ ở Đầu ra (L03-4-02) và thêm phép tự kiểm ở L03-4-06

- **4-02:** "Đầu ra: $v$; $q$: giá trị khi ấn định hành động đầu." Phần "được hay mất" đã có ở nhãn "vượt v: đổi bước đầu" trên hình 4-06.
- **4-06:** thêm nhãn ngắn cạnh cột "nhanh" ở Mát: "π chọn: q = v". Cột này chạm đúng vạch $v$, sinh viên tự kiểm được TÍNH-Q bằng mệnh đề ở L03-2-06.

### 5. Tinh chỉnh

- **L03-4-01, tiêu đề:** "Ý tưởng: khử từng ẩn, hữu hạn bước" thay cho "một lần".
- **L03-4-05:**
  - Tô vàng ô 0 ở hàng Nóng, cột Mát của $A$, và đổi chữ thành "hàng Nóng: cột Mát đã 0, không khử".
  - Ở ô ngưỡng, ghi "$10^{-3}$: ba chữ số".
  - Tiêu đề: "Chạy tay: luôn nhanh, GIẢI-TUYẾN-TÍNH, KIỂM-PHẦN-DƯ".
- **L03-4-04:** đầu cột "$(s',\rho)$: $w=\pi\cdot p$", cho trùng tên biến của listing.
- **Tùy chọn, L03-4-03:** chú thích "▷ γ < 1: phần tử chéo khác 0 khi khử" cho dòng "khử cột". Câu này gắn một bước listing với giả thiết $\gamma<1$, vì $A$ có đường chéo trội theo hàng. Nếu tác giả thấy đây là phần tử mới thì bỏ qua.

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Điểm trừ | Cách sửa |
|---|---|---|---|
| L03-4-03, L03-4-08 | Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán; Hiểu trực quan thuật toán; Ý đồ của mạch (qua điều kiện của mục Kể lại) | KIỂM-PHẦN-DƯ không gắn với bảo đảm nào. Trang không nói phần dư nhỏ thì $v$ sai bao nhiêu, cũng không nói vì sao ngưỡng tương đối theo $\|r\|_\infty$. | Đề xuất 1. |
| L03-4-03, L03-4-05 | Liên kết ví dụ–toán | Số hạng $e$ và thừa số $\max(1,\|r\|_\infty)$ chưa có nghĩa "làm gì với kết quả". Không có dòng thay số cho chặn sai số. | Đề xuất 1. |
| L03-4-10 | Mạch dẫn dắt | Câu bắc cầu sang mạch 5 nằm trên trang bài tập lưới, không có chủ thể. | Đề xuất 2. |
| L03-4-09 | Liên kết ví dụ–toán; Trực quan hóa | Không thấy bước $P\to A=I-\tfrac12P$. Ba trọng số không ghi đi vào ô nào. | Đề xuất 3. |
| L03-4-02 | Liên kết ví dụ–toán (nhỏ) | Đầu ra gán cho $q$ nghĩa của $q-v$. | Đề xuất 4. |
| L03-4-05 | Mạch dẫn dắt (nhỏ); Trực quan hóa (nhỏ) | $\eta=10^{-3}$ được dùng trước khi 4-07 nói lý do. Lượt chạy tay không cho thấy liên hệ với dòng "khử cột". | Đề xuất 5. |

---

## Câu hỏi cho tác giả

1. Trang cài đặt L03-4-07 có tên hàm `np.linalg.solve` ở tiêu đề (dạng "numpy") và ở một bullet. Một tên hàm thư viện có tính là "đoạn mã trên trang" không? Tôi không trừ điểm vì chỗ này.
2. $\eta$ vẫn dùng cho hai việc: dung sai tổng hàng ở LẬP-HỆ và ngưỡng phần dư. Đây là lựa chọn thiết kế, không phải điểm trừ.
3. Nếu tác giả tính chặn $\|v-v_\pi\|_\infty\le e/(1-\gamma)$ là phần tử mới thứ hai của 4-08, xin giữ chặn ở chú thích listing 4-03 và ở dòng Diễn giải 4-05, còn 4-08 chỉ ghi "không lấy mẫu". Cả hai cách đều nằm trong luật, nên điểm trừ đã tính.
4. Số âm tiết của L03-4-05 (trang chạy tay dày, ước sát 40) và L03-4-09 (trang có hình, ước khoảng 30) là tôi đếm tay. Xin chạy `deck_lint.py` để xác nhận.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: ý đồ kể lại trọn được từ 4-01 và 4-09, nhưng mục Kể lại còn chỗ không rút ra được (bảo đảm của phần dư, L03-4-03, L03-4-08), nên chưa đủ điều kiện cho 9. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: các bước có lời và lý do, khớp listing và lượt chạy tay; riêng KIỂM-PHẦN-DƯ không nói qua ngưỡng thì $v$ đúng đến đâu. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: phần lặp ở 4-01 và chỗ nhắc trước "gấp ba" đã hết; còn câu bắc cầu lạc chỗ ở 4-10 và $\eta=10^{-3}$ dùng trước lý do ở 4-05. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: so sánh $q$–$v$ (4-06) và phép giải chọn đều (4-09) nay đã được vẽ; hình 4-09 còn cần chữ ở chỗ khác để biết $\tfrac58$ từ đâu ra. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi hàm con có dòng thay số; còn số hạng $e$ và $\max(1,\|r\|_\infty)$ chưa có nghĩa đầy đủ, và Đầu ra gán nhầm nghĩa cho $q$. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: tính đúng và chi phí đã có trực giác và lý do (Bảo đảm, hình bậc thang có nhãn $k$); kết quả về sai số của nghiệm khi phần dư nhỏ vẫn thiếu ý tưởng chứng minh. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi lời gọi trong listing có chú thích nối về một tính chất của mạch 2–3; riêng ngưỡng của KIỂM-PHẦN-DƯ chưa gắn với tính chất nào. |
