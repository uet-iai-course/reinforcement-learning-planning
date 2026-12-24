# Nhận xét của Claude CLI (thay Codex): mạch 2 "Phương trình Bellman kỳ vọng", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `764dc98` cộng thay đổi chưa commit; 11 trang (L03-2-00, L03-2-01, L03-2-02, L03-2-03, L03-2-04, L03-2-05, L03-2-06, L03-2-07, L03-2-08, L03-2-09, L03-2-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 9,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,43).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Phương trình Bellman kỳ vọng" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html#/2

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
Ảnh đính kèm là 11 trang của phần này, đúng thứ tự trình chiếu (L03-2-00, L03-2-01, L03-2-02, L03-2-03, L03-2-04, L03-2-05, L03-2-06, L03-2-07, L03-2-08, L03-2-09, L03-2-10), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-2-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo mạch 2: Phương trình Bellman kỳ vọng (L03-2-00 … L03-2-10), bản sau chỉnh sửa

## Kể lại như sinh viên

*(Mình đóng vai sinh viên. Mình chỉ dựa vào ảnh và chữ trên 11 trang này, cộng những gì mạch 1 đã dạy: ô "?" của chọn đều, xe đua, $v_{\pi_1}=(3{,}5;\,2{,}5)$, kỳ vọng toàn phần, "Giả thiết chung".)*

### 1. Ý đồ của phần này

- **Vấn đề.** Bảng giá trị ở mạch mở đầu còn ô "?" cho chính sách chọn đều. Cách cộng chuỗi của Bài 02 cần thưởng kỳ vọng không đổi theo bước, mà chọn đều thì thưởng kỳ vọng trôi. Vì vậy cần một hệ thức đúng cho mọi chính sách (L03-2-01).
- **Ý tưởng.** Lợi tức tách được thành thưởng bước đầu cộng γ lần lợi tức từ bước sau. Nếu phần sau chỉ phụ thuộc trạng thái kế thì giá trị cũng tách được như vậy.
- **Đường đi của mạch:**
  - hình tách lợi tức;
  - kiểm trên $\pi_1$ tại Mát, nơi đáp số đã biết;
  - bổ đề "tương lai không nhớ lịch sử", là lý do cho chỗ thay ③;
  - hai mệnh đề $q$ theo $v$ và $v$ theo $q$, ghép thành phương trình Bellman kỳ vọng, kèm ý tưởng chứng minh;
  - bản cho $q_\pi$;
  - cuối cùng, với chọn đều, giá trị chưa biết nằm ở cả hai vế: "Bellman tại Mát và tại Nóng: hai phương trình, hai ẩn" (L03-2-10).

### 2. Phương pháp: phân tích một bước bằng sơ đồ cập nhật

**Ý tưởng trong một câu.** Giá trị một trạng thái là trung bình, theo chính sách rồi theo môi trường, của "thưởng một bước cộng γ lần giá trị trạng thái kế".

**Các bước, kể bằng lời** (theo các lớp ①②③ của hình ở L03-2-02):
- Đứng ở trạng thái, vẽ tầng hành động. Mỗi nhánh mang xác suất chính sách chọn hành động đó. Ở Mát dưới $\pi_1$: nhanh xác suất 1, chậm xác suất 0.
- Từ mỗi hành động, vẽ tầng phản hồi: trạng thái kế, thưởng, xác suất.
- ① Tách lợi tức thành thưởng đầu và phần còn lại.
- ③ Không cộng cả chuỗi tương lai. Tam giác "tương lai" sau mỗi lá được thay bằng một số, là giá trị của trạng thái kế.
- ② Lấy trung bình các lá theo π và p.
- Với $q_\pi$ (L03-2-09), hành động đầu đã ấn định nên hai tầng đổi chỗ: phản hồi lên trên, tầng chính sách ở bước sau xuống dưới. Giá trị đi từ lá lên gốc.

**Vì sao nó giải được vấn đề.**
- Phương pháp không cần thưởng kỳ vọng mỗi bước như nhau. Nó chỉ cần tương lai từ trạng thái kế không phụ thuộc đường đã đi. Hình "hai lịch sử, một tương lai" ở L03-2-03 cho thấy điều này: cùng p, cùng $\pi_1$, cả hai kỳ vọng 3,5.
- Khi giá trị chưa biết, phương pháp cho mỗi trạng thái một phương trình. Giá trị đứng ở cả hai vế, nên thành một hệ (L03-2-10).

**Khác cách của Bài 02 ở đâu.** Bài 02 cộng hoặc liệt kê cả chuỗi phần thưởng theo thời gian. Ở đây chỉ nhìn một bước, đổi lại phải giải một hệ.

**Chỗ phải đoán** (không chặn được lời kể):
- Ở L03-2-03, "cùng p" ứng với tính Markov, "cùng $\pi_1$" ứng với tính dừng. Mình đoán được nhờ tiêu đề bổ đề và Lời giải ở L03-2-08. Còn cụ thể giả thiết nào nằm ở chỗ nào thì *không rút ra được từ trang chiếu* L03-2-03. Đây lại đúng là Mục tiêu 1 của bài ("chỉ chỗ dùng tính Markov, tính dừng").
- Ở L03-2-08, dòng ②a và ②b là kỳ vọng toàn phần (đã nhắc ở L03-1-02). Mình phải tự nhận ra, vì trang không gọi tên.

### 3. Các công thức chính, từng thành phần

- **Tách lợi tức (hình ở L03-2-01).**
  - $G_t$ ôm mọi phần thưởng từ $R_{t+1}$. Nó bằng $R_{t+1}$ cộng "× γ" của $G_{t+1}$.
  - Ô "kỳ vọng = $v(S_{t+1})$?" là điều cần chứng minh.
  - Đoạn xám "lịch sử $H_t$" là quá khứ.
- **Một bước từ Mát (L03-2-02).**
  - Số ½ đầu tiên mang nhãn π·p, tức 1 (chọn nhanh) nhân ½ (phản hồi).
  - 2 là thưởng, ½ là γ, 3,5 mang nhãn ③ là giá trị lá.
  - Kết quả khớp $v_{\pi_1}(\mathrm M)$, nhưng chỗ thay ③ còn cần lý do.
- **Bổ đề (L03-2-03).**
  - Vế trái là lợi tức kỳ vọng khi biết cả lịch sử kết thúc ở $s$. Vế phải chỉ là giá trị của $s$.
  - Dòng thứ hai giống vậy nhưng hành động đầu đã ấn định, nên ra $q_\pi$.
  - $h_t$ là bộ (trạng thái, hành động, thưởng, trạng thái…), đọc từ nhãn trên hình. Nhãn ghi $h_t=(S_0,A_0,R_1,S_1)$, tức trường hợp $t=1$. Chỉ số $t$ và 1 lẫn nhau, nhưng vẫn đọc được.
- **$q_\pi$ theo $v_\pi$ (L03-2-04).**
  - (2) là xác suất môi trường trả về $(s',r)$, (3) là thưởng nhận ngay, (4) là giá trị trạng thái kế nhân γ.
  - Tổng theo $(s',r)$ là trung bình mọi phản hồi.
  - Trực quan: ấn định $a$, rồi theo π thì tương lai là $v_\pi(s')$.
- **Dạng khác (L03-2-05).**
  - $r(s,a)$ được gọi tên trên trang: thưởng kỳ vọng một bước.
  - $p(s'\mid s,a)$ *không có chữ nào gọi tên* (L03-2-05). Mình đoán đó là xác suất sang $s'$, cộng dồn theo thưởng.
  - Có dòng thay số cho cả $q(\mathrm M,\mathrm{ch})=2{,}75$ lẫn $q(\mathrm M,\mathrm{nh})=3{,}5$.
- **$v_\pi$ theo $q_\pi$ (L03-2-06).**
  - (1) là xác suất chính sách chọn $a$. Giá trị trạng thái là trung bình có trọng số các giá trị hành động.
  - Hình và dòng thay số ($0\cdot2{,}75+1\cdot3{,}5$) khớp nhau. Số 3,5 có đường tính ở L03-2-05.
- **Phương trình Bellman kỳ vọng (L03-2-07).**
  - Bốn nhãn: (1) chọn, (2) phản hồi, (3) thưởng, (4) giá trị kế chiết khấu.
  - Ngoặc "$=q_\pi(s,a)$" cho thấy định lý là hai mệnh đề ghép lại.
  - Dòng thay số tại Nóng gắn đủ bốn nhãn. Riêng $v(\mathrm Q)$ không ghi giá trị trên trang. Mình lấy $v=0$ từ hình xe đua ở mạch 1, và nó đằng nào cũng có trọng số 0.
- **Ý tưởng chứng minh (L03-2-08).**
  - ① là tách lợi tức.
  - ②a: $v$ theo $q$, có ngoặc "$=q_\pi(s,a)$".
  - ②b–③: $q$ theo $v$, với $H_1=(s,a,r,s')$. Dòng ③ dùng bổ đề.
  - Câu hỏi về chính sách đổi theo bước chẵn, lẻ cho thấy bổ đề cần tính dừng.
- **Bellman cho $q_\pi$ (L03-2-09).**
  - Ngoặc "$=v_\pi(s')$" cho thấy đây là L03-2-04, trong đó $v_\pi(s')$ được viết lại theo L03-2-06.
  - Dòng thay số có 2,75 ở cả hai vế: số ở vế phải có trọng số 0.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| L03-2-02: ghi "π·p" dưới ½, ③ dưới 3,5 | Đã làm | Tốt. Chỉ ghi ở dòng đầu, đủ để đọc. Dòng hai không cần lặp nhãn. |
| L03-2-02: sửa Kết luận | Đã làm | Tốt. Viết "chỗ thay ③" thay cho "bước ③" là khéo, vì tránh chữ "Bước" bị cấm trên mặt trang. Chuyển sang bổ đề giờ có lý do. |
| L03-2-03: ghi $h_t$ trên hình | Đã làm | Đạt. Còn lệch chỉ số $h_t$ với $(S_0,A_0,R_1,S_1)$ (nhỏ). |
| L03-2-04: chuyển "Dạng khác" đi | Đã làm | Tốt. Trang hết hai phần tử mới. |
| L03-2-04: đổi dòng Trực quan | Đã làm | Tốt, lời lặp đúng chữ của dòng hai bổ đề. Thiếu chữ "(bổ đề)" để nối hẳn. Trang còn trống nửa dưới (xem đề xuất). |
| L03-2-05: bỏ câu "Bài 02 cộng cả chuỗi"; thêm Dạng khác có thay số và $q(\mathrm M,\mathrm{nh})$ | Đã làm | Tốt. $r(s,a)$ được gọi tên, 3,5 có đường tính. Còn $p(s'\mid s,a)$ chưa gọi tên. |
| L03-2-06: thêm hình tầng trên của cây | Đã làm | Đúng như mô tả: nét liền, nét đứt, trọng số 0 và 1, nhãn $v$ dưới gốc. Rất tốt. |
| L03-2-07: ngoặc "$=q_\pi(s,a)$" | Đã làm | Tốt. Đối xứng với L03-2-09. |
| L03-2-08: $H_1$, ngoặc ②a, chú giải, bỏ "Quy tắc lái" | Đã làm cả bốn | Tốt. Hai mệnh đề giờ có chứng minh được gọi tên. Còn thiếu tên "kỳ vọng toàn phần" (nhỏ). |
| L03-2-09: dòng thay số, "hai tầng đổi chỗ", "lá → gốc" | Đã làm cả ba | Tốt. Dòng thay số cho thấy $q$ ở hai vế. |
| L03-2-10: "Bellman tại Mát và tại Nóng: hai phương trình, hai ẩn" | Đã làm | Tốt. Còn có thể viết hẳn phương trình tại Mát (xem đề xuất). |

Tóm lại, cả 11 nhóm đề xuất đã được thực hiện, phần lớn đúng nguyên văn. Những gì còn lại đều là tinh chỉnh: một ký hiệu chưa gọi tên, một trang chưa có hình, hai chỗ chưa gọi tên giả thiết hay phép biến đổi.

---

## Kiểm trình tự NT-RL-14 của Bài 03

| Bước | Vị trí | Nhận xét |
|---|---|---|
| Mở đầu: giới hạn của Bài 02 | L03-1-05 (ô "?"), L03-1-09 (chuỗi hình học cần thưởng kỳ vọng không đổi) | Đạt. L03-2-01 nhắc lại đúng ô "?". |
| Mở đầu: ví dụ chung xe đua | L03-1-06 | Đạt. Mạch 2 chỉ dùng xe đua, không thêm ví dụ thứ hai. |
| Mở đầu: ứng dụng có nguồn | L03-1-08 (Szepesvári 2010, Bertsekas 2020) | Đạt. Thứ tự là bài toán → ví dụ → ứng dụng → câu hỏi giới hạn → vấn đề trung tâm, đúng khung. |
| Tính chất | Mạch 2 (Bellman kỳ vọng), mạch 3 (dạng ma trận, nghiệm duy nhất) | Đạt. |
| Ý tưởng và một bước tính tay | L03-4-01 | Đạt. |
| Listing có hàm con có tên | L03-4-02, L03-4-03 | Đạt. |
| Chạy tay hiện dần | L03-4-04 … L03-4-06 | Đạt. |
| Cài đặt (không mã) | L03-4-07 | Đạt. |
| Hội tụ | L03-4-08 | Đạt, gộp dừng, chi phí, sai số đúng quyết định đã chốt. |
| Câu hỏi, bài tập, bài tập tổng hợp có lời giải | Mỗi mạch nội dung có "Câu hỏi:"; mạch 2 có ở L03-2-08 và L03-2-10. Bài tập 03.11 ở L03-4-10. Bài tập tổng hợp có lời giải ở L03-6-12 và L03-6-13, cuối mạch nội dung cuối. | Đạt. |

**Ranh giới với Bài 02.**
- Mạch 2 không định nghĩa lại MDP, $G_t$, $v_\pi$, $q_\pi$: chúng ở L03-1-02 dưới nhãn "Nhắc lại:".
- L03-2-02 dùng "Nhắc lại:" cho $v_{\pi_1}$.
- "Dạng khác" ở L03-2-05 là một phép biến đổi mới của Bài 03 và được gọi tên trên trang. Đúng ranh giới.

**Giả thiết.** "Giả thiết chung" gồm MDP hữu hạn, chính sách dừng, $\gamma\in[0,1)$, khớp ghi chú. Sự tồn tại nghiệm của phương trình tối ưu chỉ được dẫn nguồn (L03-6-05, L03-7-03).

**Ngoài phạm vi chấm.** L03-7-07 vẫn ghi "Bài 04: giải MDP bằng quy hoạch động.", tức nêu số hiệu bài sau, trái quyết định đã chốt.

**Trình tự riêng của mạch 2** (vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra):
- vấn đề và trực giác: L03-2-01;
- ví dụ có số: L03-2-02;
- phát biểu xen vận dụng: L03-2-03 … L03-2-07;
- chứng minh và kiểm tra: L03-2-08;
- phát biểu thêm và vận dụng: L03-2-09;
- kiểm tra: L03-2-10.

Còn một chỗ lệch nhẹ: một phát biểu mới (Hệ quả, L03-2-09) đến sau câu kiểm tra, mà không có câu nói vì sao cần nó. Chỗ này ghi ở "Mạch dẫn dắt".

---

## Phân tích theo trang và đề xuất

Deck đang ở 69/72 trang. Mọi đề xuất dưới đây đều không thêm trang.

**L03-2-01.** Giữ nguyên. Hình đặt đúng câu hỏi của mạch.

**L03-2-02.** Giữ nguyên. Tùy chọn: ghi "1·½" thay cho "½" ở dòng đầu, để π = 1 và p = ½ hiện ra riêng như L03-2-07 đã làm.

**L03-2-03.** Đề xuất trực tiếp phục vụ Mục tiêu 1.
- Thêm hai nhãn ngắn trên các dải của hình nón: cạnh dải "p" ghi "Markov", cạnh dải "π₁" ghi "dừng".
  - Mỗi nhãn ≤ 5 âm tiết nên không tính vào số đếm.
  - Sinh viên đọc được ngay: "cùng p" là nhờ tính Markov, "cùng π₁" là nhờ chính sách dừng. Nhãn này cũng là dòng lý do của bổ đề.
- Sửa nhãn đầu hình thành "$h_1=(S_0,A_0,R_1,S_1)$" để khớp chỉ số.

**L03-2-04.** Nửa dưới trang đang trống, và cấu trúc "ấn định $a$ → phản hồi → $v(s')$" mới chỉ có trong công thức. Đề xuất thêm hình nửa dưới của sơ đồ cập nhật, dạng tổng quát, cùng kiểu với L03-2-02:
- bên trái là chấm đặc ghi "$(s,a)$ ấn định";
- hai cạnh xuống hai vòng tròn $s'$, trên cạnh ghi "(2) p" và "(3) r" (r màu cam);
- sau mỗi vòng tròn là tam giác xám "tương lai", thu về "(4) $\gamma v_\pi(s')$" màu xanh lục.

Nhãn (2), (3), (4) trên hình trùng nhãn ngoặc của công thức. Chữ trên trang khoảng 21 âm tiết, dưới trần 30 của trang có hình. Có thể thêm "(bổ đề)" vào cuối dòng Trực quan.

**L03-2-05.** Nối vào dòng Dạng khác: "$p(s'\mid s,a)$: xác suất sang $s'$." (khoảng 5 âm tiết, trang khoảng 25/30). Tùy chọn: tiêu đề "…, hành động chậm" chưa phản ánh dòng $q(\mathrm M,\mathrm{nh})$. Có thể đổi thành "Ví dụ: giá trị hai hành động ở Mát dưới $\pi_1$".

**L03-2-06.** Giữ nguyên. Hình mới đạt đúng ý.

**L03-2-07.** Tùy chọn: thêm ngoặc dưới $v(\mathrm Q)$ ghi "= 0", để dòng thay số không phải dựa vào hình ở mạch 1.

**L03-2-08.** Thêm tên phép biến đổi vào chú giải: "②a, ②b: kỳ vọng toàn phần theo $A_0$, theo $(R_1,S_1)$". Trang khoảng 40/50. Mỗi dòng của chứng minh khi đó đều có tên lý do.

**L03-2-09.** Thêm một dòng nói vì sao cần hệ quả, ví dụ: "Nhận xét. $q_\pi(\mathrm M,\mathrm{ch})$ ở cả hai vế: bảng $q$ tự thỏa một hệ, không cần $v$." Khoảng 14 âm tiết, trang khoảng 23/30. Dòng này cho trang một lý do, và chuẩn bị cho hệ quả song song ở L03-6-07.

**L03-2-10.** Thay dòng $x=q(\mathrm M,\mathrm{ch})=1+\tfrac12v(\mathrm M)$ bằng phương trình đầy đủ tại Mát dưới chọn đều, vẫn giữ tên $x$, $y$:

$$v(\mathrm M)=\tfrac12\underbrace{\bigl[1+\tfrac12v(\mathrm M)\bigr]}_{x}+\tfrac12\underbrace{\bigl[2+\tfrac12\bigl(\tfrac12v(\mathrm M)+\tfrac12v(\mathrm N)\bigr)\bigr]}_{y}$$

Sinh viên thấy tận mắt ẩn ở hai vế và có cả $v(\mathrm N)$. Rút gọn ra $\tfrac58v(\mathrm M)-\tfrac18v(\mathrm N)=1{,}5$, đúng hàng Mát của L03-4-09. Câu hỏi ở L03-4-09 hỏi hàng Nóng nên không bị lộ đáp án. Trang vẫn có 2 công thức hiển thị.

**Thứ tự L03-2-08 / L03-2-09 (tùy chọn).** Nếu muốn khớp hẳn "phát biểu → vận dụng → kiểm tra", có thể đưa Hệ quả lên ngay sau L03-2-07, rồi mới đến Ý tưởng chứng minh có Câu hỏi. Khi đó L03-2-08 và L03-2-10 là hai trang kiểm tra liền nhau. Nếu giữ thứ tự hiện tại thì cần dòng Nhận xét ở L03-2-09 như trên.

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Vấn đề | Cách sửa |
|---|---|---|---|
| L03-2-08 → 2-09 | Mạch dẫn dắt | Hệ quả mới đến sau câu kiểm tra mà không có lý do trên trang. | Dòng "Nhận xét." ở L03-2-09, hoặc đổi thứ tự như trên. |
| L03-2-04 | Trực quan hóa | Cấu trúc "ấn định $a$ → phản hồi → $v(s')$" chỉ có trong công thức; nửa trang trống. | Hình nửa dưới sơ đồ cập nhật, có nhãn (2), (3), (4). |
| L03-2-05 | Liên kết ví dụ–toán | $p(s'\mid s,a)$ trong Dạng khác chưa có nghĩa trên trang, mà L03-3-03 lại dựa vào nó. | "$p(s'\mid s,a)$: xác suất sang $s'$." |
| L03-2-03 | Cân bằng trực giác–chứng minh | Bổ đề có trực giác bằng hình nhưng không nói giả thiết nào cho "cùng p", "cùng π₁". Đây là chỗ Mục tiêu 1 đòi. | Nhãn "Markov", "dừng" trên các dải hình nón. |
| L03-2-08 | Cân bằng trực giác–chứng minh (nhẹ) | Dòng ②a, ②b không gọi tên phép biến đổi. | Thêm "kỳ vọng toàn phần" vào chú giải. |
| L03-2-10 | Từ lý thuyết đến thuật toán (tinh chỉnh) | "Hai phương trình, hai ẩn" chưa được viết ra. | Phương trình đầy đủ tại Mát như trên. |
| L03-2-03, 2-07 | Liên kết ví dụ–toán (nhẹ) | Chỉ số $h_t$ lệch với $(S_0,A_0,R_1,S_1)$; $v(\mathrm Q)$ không ghi giá trị. | Ghi "$h_1$"; ngoặc "= 0" dưới $v(\mathrm Q)$. |

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Có hai câu hỏi về dữ kiện:

1. $p(s'\mid s,a)$ đã được định nghĩa ở Bài 02 chưa?
   - Nếu rồi: phần này của Dạng khác có thể mang "Nhắc lại:".
   - Nếu chưa: nên thêm cụm gọi tên như đề xuất ở L03-2-05.
2. "Dạng khác" ở L03-2-05 có cả $r(s,a)$ lẫn $p(s'\mid s,a)$. Tôi đang coi đây là một phép biến đổi, tức một phần tử mới. Nếu tác giả đếm thành hai ký hiệu thì trang vượt mật độ, và cần gọi tên $p(s'\mid s,a)$ dưới nhãn "Nhắc lại:" (xem câu 1).

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: từ L03-2-01 (ô "?", cần hệ thức chung), Kết luận ở L03-2-02 và dòng cuối L03-2-10, sinh viên kể lại được mục đích, lý do và đường đi của mạch mà không cần kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 9 | Mốc 9: các lớp ①②③ ở L03-2-02, bổ đề có hình ở L03-2-03 và sơ đồ "hai tầng đổi chỗ" ở L03-2-09 cho kể được ý tưởng, các bước bằng lời, lý do và chỗ khác Bài 02; phần còn góp ý chỉ là tinh chỉnh. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: mọi chỗ chuyển từ L03-2-01 đến L03-2-08 đã có lý do, chỉ còn Hệ quả ở L03-2-09 đến sau câu kiểm tra mà không có câu nói vì sao cần nó. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình ở L03-2-01, 2-02, 2-03, 2-05, 2-06, 2-09 mang ý chính, chỉ còn cấu trúc của mệnh đề $q$ theo $v$ ở L03-2-04 chưa được vẽ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức chính có nhãn và dòng thay số trên xe đua, còn $p(s'\mid s,a)$ ở L03-2-05 chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: định lý, hai mệnh đề và hệ quả có cả trực giác lẫn dòng chứng minh được gọi tên, còn bổ đề ở L03-2-03 chưa nói giả thiết nào (Markov, dừng) cho lý do của nó. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: trọng số π·p (L03-2-02), $q$ theo $v$ (L03-2-04, 2-05) và "mỗi trạng thái một phương trình" (L03-2-10) khớp từng bước LẬP-HỆ, TÍNH-Q; viết hẳn phương trình tại Mát chỉ là tinh chỉnh. |
