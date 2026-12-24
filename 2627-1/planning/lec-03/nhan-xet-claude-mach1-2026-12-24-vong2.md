# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường · Bài 03", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `764dc98` cộng thay đổi chưa commit; 9 trang (L03-1-01, L03-1-02, L03-1-03, L03-1-04, L03-1-05, L03-1-06, L03-1-08, L03-1-09, L03-1-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,62).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường · Bài 03" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html#/1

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
Ảnh đính kèm là 9 trang của phần này, đúng thứ tự trình chiếu (L03-1-01, L03-1-02, L03-1-03, L03-1-04, L03-1-05, L03-1-06, L03-1-08, L03-1-09, L03-1-07), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Rà soát mạch 1 (Mở đầu), bản sau chỉnh sửa: Học tăng cường · Bài 03, Phương trình Bellman

Tôi đã đọc 9 ảnh trong `trang/`, `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`.

---

## Kể lại như sinh viên

*(Giọng một sinh viên đã học Bài 02, chỉ đọc 9 trang chiếu theo thứ tự 01, 02, 03, 04, 05, 06, 08, 09, 07.)*

### 1. Ý đồ của phần này

Ở Bài 02 em tính được giá trị của π₁ bằng cách cộng chuỗi hình học, và giá trị của "luôn nhanh" bằng cách liệt kê đường đi. Riêng "chọn đều" thì hai ô còn "?" (L03-1-05). Lý do thứ nhất: dưới chọn đều, thưởng kỳ vọng mỗi bước trôi đi (1,5; 0; −3/16), nên không cộng thành chuỗi hình học được (L03-1-09). Lý do thứ hai: xe ở Nóng có thể quay về Mát (cạnh tô vàng ở L03-1-06). Phần này đi theo thứ tự sau:
- nêu bài toán đánh giá chính sách (biết $p$, π, γ; tìm $v_\pi$ ở mọi trạng thái);
- ví dụ xe đua;
- hai ứng dụng;
- chỉ ra chỗ cách cũ hỏng;
- kết ở câu hỏi trung tâm: phương trình nào xác định giá trị của một chính sách.

Những chỗ em còn phải đoán:
- **Vì sao liệt kê hỏng ở chọn đều.** Chỉ rút ra được một phần (L03-1-05, L03-1-06, L03-1-09).
  - Ô "liệt kê: Nóng kết thúc" đọc theo chữ là "Nóng là trạng thái kết thúc". Đồ thị ở 06 lại nói Quá nhiệt mới là trạng thái kết thúc.
  - Ô "đường đi quay lại Mát" cũng đúng với luôn nhanh: Mát có vòng tự nhanh · ½. Nó cũng đúng với π₁: π₁ chọn chậm ở Nóng, tức đi đúng cạnh tô vàng, mà vẫn tính được.
  - L03-1-09 có tiêu đề "vì sao cách tính của Bài 02 không đủ", nhưng chỉ bác chuỗi hình học. Lý do chính xác khiến liệt kê hỏng: **không rút ra được từ trang chiếu** (L03-1-09).
- **"Nước theo mạng" là mạng gì.** **Không rút ra được từ trang chiếu** (L03-1-08).

### 2. Các phương pháp xuất hiện

**Chuỗi hình học (Bài 02, nhắc ở L03-1-05 và L03-1-09).**
- Ý tưởng: nếu từ một bước nào đó thưởng kỳ vọng mỗi bước không đổi, giá trị là tổng một cấp số nhân.
- Cách làm:
  - theo dõi phân phối Mát/Nóng ở từng bước;
  - nhân với thưởng một bước để có thưởng kỳ vọng của bước đó;
  - cộng các thưởng kỳ vọng, có chiết khấu.
- Với π₁ nó chạy được, vì phân phối là (½, ½) từ bước 1, nên thưởng kỳ vọng luôn là 1,5 (nhãn "không đổi" ở 09).
- Em tự cộng được 2 + ½·1,5 + ¼·1,5 + … = 3,5 từ hàng π₁ của hình, nhưng trang không viết dòng này.
- Số 2,5 (xuất phát ở Nóng): **không rút ra được từ trang chiếu** (L03-1-05). Đây chỉ là số nhắc lại từ Bài 02.

**Liệt kê (Bài 02, L03-1-05).**
- Ý tưởng: kể hết các dạng đường đi, rồi lấy xác suất nhân lợi tức.
- Các bước không có trên trang. Em chấp nhận được vì đây là nhắc lại.
- Vì sao nó chạy được với luôn nhanh: em đoán là từ Nóng xe chắc chắn sang Quá nhiệt. Chữ trên trang ("Nóng kết thúc") lại sai lệch một chút.

**Kỳ vọng toàn phần (L03-1-02, dùng ở L03-1-09).**
- Ý tưởng: muốn có trung bình của thưởng bước 2, chia theo trạng thái ở bước 1. Lấy trung bình trong từng trường hợp, rồi gộp lại với trọng số là xác suất của trường hợp.
- Nó cho thấy vì sao thưởng kỳ vọng trôi: trọng số ¾, ¼ đổi theo từng bước.
- "Lời giải: Y = S₁" dùng cùng ký hiệu Y với trang 02, nên em nối được hai trang.

**Lộ trình giải hệ (L03-1-04 cùng dòng phụ đề ở bìa L03-1-01).**
- Ý tưởng, lấy từ dòng bìa: giá trị mỗi trạng thái bằng kỳ vọng của thưởng một bước cộng giá trị chiết khấu của trạng thái kế.
- Các bước, kể theo nhãn sơ đồ:
  - tách một bước;
  - mỗi trạng thái cho một phương trình;
  - được n phương trình, n ẩn;
  - giải hệ đó (khối "thuật toán chính", mạch 3–4);
  - sau cùng so mọi chính sách (khối "cải tiến").
- Nó khác cách cũ ở chỗ: cách cũ cộng theo thời gian, bước này sang bước khác; cách mới nối giá trị giữa các trạng thái với nhau.
- Vì sao cách này tránh được vòng Nóng–Mát và thưởng trôi (ẩn số nằm ở cả hai vế, giải đồng thời): **không rút ra được từ trang chiếu** (L03-1-04, L03-1-09). Em chỉ đoán được.

**Cây nhìn trước một bước (L03-1-08).**
- Từ một trạng thái: chọn hành động theo quy tắc; môi trường phản hồi ngẫu nhiên (nhu cầu, xúc xắc); tới các trạng thái kế. Lá ghi "lãi + giá trị mai".
- Giá trị ở gốc liên hệ thế nào với các lá: trang không ghi. Em phải ghép với dòng bìa mới đoán ra.

### 3. Các công thức chính

- **$G_t=R_{t+1}+\gamma G_{t+1}$ (L03-1-02).** Lợi tức từ bước $t$ bằng thưởng ngay (cam, "thưởng") cộng lợi tức từ bước sau nhân $\gamma$ (xanh, "chiết khấu"). Hệ số $\gamma$ làm phần tương lai nhỏ đi. Kể được nhờ bảng màu.
- **$v_\pi(s)$, $q_\pi(s,a)$ (L03-1-02).** Trung bình lợi tức khi xuất phát ở $s$ rồi đi theo π. Với $q_\pi$, điều kiện $A_t=a$ ấn định thêm hành động đầu. Kể được từ chính công thức.
- **Kỳ vọng toàn phần (L03-1-02).** $\Pr(Y=y)$ là trọng số, $\mathbb E[X\mid Y=y]$ là trung bình trong một trường hợp, tổng là trung bình chung. Trang 02 không chú thích các thành phần, nhưng các ngoặc dưới ở 09 bù lại.
- **$\mathbb E[R_2]=\tfrac34\cdot1{,}5+\tfrac14\cdot(-4{,}5)=0$ (L03-1-09).** Mỗi số hạng đều có ngoặc ghi nghĩa.
  - ¾ và ¼ đọc trên thanh $S_1$: chậm ½ về M, nhanh ½ chia đôi.
  - 1,5 và −4,5 có dòng "chọn đều, một bước".
  - Nhãn hàng $\mathbb E[R_{t+1}]$ giải thích vì sao $\mathbb E[R_2]$ đứng dưới $S_1$.
  - Kể lại đủ.
- **Dòng giả thiết (L03-1-02).** MDP hữu hạn, hàm động lực $p(s',r\mid s,a)$, chính sách dừng, $\gamma\in[0,1)$. Kể được. Nghĩa của $p$ thì nhớ từ Bài 02.
- **Dòng bìa (Bellman bằng lời).** "Thưởng một bước", "giá trị chiết khấu của trạng thái kế" và "kỳ vọng" đều kể được.
- **"n phương trình, n ẩn" (L03-1-04).** n là số trạng thái, suy ra được từ nhãn "mỗi trạng thái một phương trình".

---

## Đối chiếu với nhận xét lần trước

| # | Đề xuất lần trước | Trạng thái | Thực hiện tốt đến đâu |
|---|---|---|---|
| 1 | L03-1-02: nhắc lại $p$ trong dòng giả thiết | Đã làm | Tốt. Trang có 2 ký hiệu nội dòng; trang 05 và 07 không còn ký hiệu treo. |
| 2 | L03-1-02: bỏ lặp "Giả thiết: giả thiết chung…" | Làm một phần | "là" đổi thành "gồm", vẫn lặp chữ "giả thiết". Chỉ là tinh chỉnh. |
| 3 | L03-1-04: khối 3 viết bằng chữ | Đã làm | Tốt. "n phương trình, n ẩn" đọc được ngay. |
| 4 | L03-1-04: thẻ vai trò giống L03-7-01 | Đã làm | Tốt, sơ đồ neo đầu bài và cuối bài trùng nhau. Còn nhãn mũi tên lệch chữ với L03-7-01: "tách một bước" so với "tách bước đầu"; "mỗi trạng thái một phương trình" so với "n trạng thái / gom n phương trình". |
| 5 | L03-1-05: ô "liệt kê: Nóng kết thúc", "đường đi quay lại Mát" | Đã làm đúng chữ đề xuất | Hai ô đã nối bảng với cạnh tô vàng ở 06. Nhưng chính chữ đề xuất lần trước chưa chặt: "Nóng kết thúc" sai lệch (Nóng không là trạng thái kết thúc), còn "quay lại Mát" cũng đúng với luôn nhanh và π₁. Cần sửa tiếp (xem dưới). |
| 6 | L03-1-06: đổi nhãn cạnh tô vàng | Đã làm | Tốt. "Nóng, chậm: về Mát" có 5 âm tiết nên không tính vào số đếm, và khớp ô ở 05. |
| 7 | L03-1-06: giảm ký hiệu chính sách | Làm một phần | Đã bỏ π₂, còn 4 ký hiệu, đúng trần. Tiêu đề đổi thành "bốn chính sách". π_ch không dùng trong mạch 1 nhưng có dùng ở L03-3-07 và L03-5-01, nên chấp nhận được. |
| 8 | Chuyển "Vấn đề trung tâm" về cuối mạch | Đã làm | Tốt. Chuỗi bài toán → ví dụ → ứng dụng liền mạch; câu hỏi trung tâm đứng sau chỗ hỏng. |
| 9 | L03-1-08: đưa mục đích lên tiêu đề | Đã làm | Tốt. |
| 10 | L03-1-08: "nước đi theo mạng nơ-ron" | Chưa làm | Vẫn là "nước theo mạng". |
| 11 | L03-1-08: hai cây nhìn trước một bước | Đã làm | Tốt. Màu cam/xanh lục của "lãi + giá trị" khớp quy ước màu ở 02. Còn thiếu quan hệ gốc–lá, nên cây mới minh họa cấu trúc. |
| 12 | L03-1-09: công thức hiển thị thứ hai, hai chuỗi cạnh nhau | Chưa làm | Thay bằng nhãn "không đổi"/"trôi" trong hình. Ý "trôi" đã rõ, nhưng 3,5 vẫn không có đường tính. |
| 13 | L03-1-09: nhãn "kỳ vọng toàn phần, $Y=S_1$" | Làm một phần | "Lời giải: $Y=S_1$" là đủ để nối với 02. |
| 14 | L03-1-09: chú thích vì sao $\mathbb E[R_2]$ đứng dưới $S_1$ | Đã làm | Tốt. Nhãn hàng $\mathbb E[R_{t+1}]$ ở cả hai hàng. |

Tóm lại: 9 trên 14 đề xuất đã làm đủ, 3 làm một phần, 2 chưa làm. Hai lỗi lớn nhất lần trước đã được sửa đúng: trình tự (trang 07) và khối 3 không đọc được.

---

## Kiểm các yêu cầu của mạch mở đầu và ranh giới với Bài 02

| Yêu cầu | Trang | Kết quả |
|---|---|---|
| Giới hạn Bài 02 để lại | L03-1-05 (ô "?"), L03-1-09 | Có. Chỗ hỏng của chuỗi hình học có hình và dòng tính. Chỗ hỏng của liệt kê chỉ có hai cụm chữ trong ô bảng. |
| Ví dụ chung xe đua | L03-1-06 | Có, kèm nguồn CS188. Một cách tham số hóa, γ = ½. |
| Ứng dụng có nguồn | L03-1-08 | Có (Szepesvári 2010 §2.2; Bertsekas 2020 §1.1). |
| Chỉ nhắc lại MDP, $G_t$, $v_\pi$, $q_\pi$ | L03-1-02 | Đạt: "Nhắc lại: (Bài 02)", không định nghĩa lại. |
| Giả thiết đúng như ghi chú | L03-1-02 | Đạt: MDP hữu hạn, chính sách dừng, $\gamma\in[0,1)$. |
| "Câu hỏi:" trong mạch | L03-1-09 | Có. |
| Khung mở đầu (bìa ≤ 22 âm tiết, tiên quyết, mục tiêu 3–5 dòng, nội dung, vấn đề trung tâm) | 01, 02, 03, 04, 07 | Đạt. Dòng bìa vừa đúng 22 âm tiết; có 5 mục tiêu; trang 07 chỉ có một hộp. |

### Trình tự NT-RL-14 cho cả bài (tham khảo, chỉ chấm phần thuộc mạch 1)

| Bước | Trang | Ghi chú |
|---|---|---|
| 1. Bài toán | L03-1-05 | ✓ |
| 2. Ví dụ | L03-1-06 | ✓ |
| 3. Ứng dụng có nguồn | L03-1-08 | ✓, nay liền sau ví dụ |
| 4. Tính chất | Mạch 2 (Bellman kỳ vọng), mạch 3 (nghiệm duy nhất, suy biến khi γ = 1) | ✓. Mạch khái niệm đi đúng vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra (2-01 → 2-02 → 2-03…2-09 → 2-10; 3-01 → 3-02 → 3-03…3-06 → 3-07 → 3-08) |
| 5. Ý tưởng kèm một bước tính tay | L03-4-01 (khử Gauss trên π₁) | ✓ |
| 6. Listing chia hàm con | L03-4-02, L03-4-03 | ✓ |
| 7. Chạy tay hiện dần ngay sau listing | L03-4-04 → L03-4-06 | ✓ |
| 8. Cài đặt (không mã) | L03-4-07 | ✓ (tên hàm `np.linalg.solve` nằm ở ranh giới "không mã") |
| 9. Hội tụ | L03-4-08 | ✓ (dừng, chi phí, bộ nhớ, sai số gộp một trang) |
| 10. Cải tiến | Mạch 5–6 (giá trị tối ưu) | Bài khái niệm nên không đòi; xem Câu hỏi cho tác giả về nhãn "cải tiến" |
| Bài tập | L03-4-10; tổng hợp có lời giải ở L03-6-12/13, cuối mạch nội dung cuối | ✓ |

Mỗi mạch nội dung đều có "Câu hỏi:" (2-08, 2-10, 3-06, 3-08, 4-09, 5-06, 6-10). Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn (L03-6-05), đúng ranh giới. Toàn bài khoảng 69 trang, dưới trần 72. Các đề xuất dưới đây không thêm trang.

Ngoài phạm vi chấm, còn tồn tại từ lần trước: L03-7-07 vẫn ghi "Bài 04: giải MDP bằng quy hoạch động", trái quyết định không nêu tên hay số hiệu bài sau. L03-6-02 có phát biểu nhưng thiếu nhãn "Định lý.".

---

## Nhận xét và đề xuất theo trang

**L03-1-01, L03-1-03: Bìa, Mục tiêu.** Không có góp ý mới. Dòng bìa nay có ích thật: nó là câu duy nhất trong mạch nói ý tưởng của lộ trình bằng lời.

**L03-1-02: Tiên quyết.** Đạt. Tinh chỉnh tùy chọn: tránh lặp chữ "giả thiết".

**L03-1-04: Nội dung.** Đạt. Tinh chỉnh: dùng đúng chữ nhãn mũi tên của L03-7-01 ("tách bước đầu"; "n trạng thái · gom n phương trình"), để sinh viên nhận ra đó là cùng một sơ đồ khi gặp lại ở Tổng kết.

**L03-1-05: Bài toán.** Sửa chữ trong hai ô cho chính xác, số âm tiết gần như không đổi:
- "liệt kê: Nóng kết thúc" đổi thành **"liệt kê: rời Nóng là kết thúc"** (+1 âm tiết). Như vậy hết mâu thuẫn với đồ thị, nơi Quá nhiệt mới là trạng thái kết thúc.
- "đường đi quay lại Mát" đổi thành **"Nóng quay về Mát"** (−2 âm tiết). Cụm này khớp đúng nhãn tô vàng ở 06, và không còn đúng cả với vòng tự ở Mát của luôn nhanh.

Cần kiểm thêm bằng `deck_lint`: dòng đầu có 4 ký hiệu nội dòng ($p,\pi,\gamma,v_\pi$), đầu bảng có thêm 4 ($\gamma=\tfrac12$, $v(\mathrm M)$, $v(\mathrm N)$, $\pi_1$). Nếu ký hiệu trong ô bảng bị tính thì trang có 8, vượt trần 4 (xem Câu hỏi cho tác giả).

**L03-1-06: Ví dụ.** Đạt. Cạnh tô vàng nay có tên và nối với 05.

**L03-1-08: Ứng dụng.** Cây đã thay bảng, nhưng mới chỉ minh họa. Ba nhãn ngắn sẽ làm cây mang ý chính. Trang hiện khoảng 10 âm tiết, còn xa trần 30.
- Cạnh gốc mỗi cây thêm nhãn **"giá trị nay = trung bình các lá"** (khoảng 7 âm tiết, có tính). Cây khi đó nói đúng câu ở bìa, và báo trước sơ đồ cập nhật ở L03-2-02.
- "nước theo mạng" đổi thành **"nước theo mạng nơ-ron"** (5 âm tiết, không tính).
- Dưới các lá backgammon thêm **"thưởng 0 đến cuối ván"** (5 âm tiết, không tính). Câu này giải thích vì sao lá bên phải không có "lãi +", tức không có số hạng thưởng.

**L03-1-09: Vì sao cách tính của Bài 02 không đủ.** Đây là chỗ cần sửa trước hết.
- **Tiêu đề hứa giải thích cả hai cách, nhưng Kết luận chỉ nói một cách.** Đề xuất thay Kết luận bằng một câu nêu điều kiện của cả hai cách, cùng độ dài (khoảng 16 âm tiết):

  > **Kết luận:** chuỗi hình học cần thưởng kỳ vọng không đổi; liệt kê cần Nóng không về Mát.

  Sinh viên khi đó tự kể được ba ý:
  - π₁ thỏa điều kiện thứ nhất;
  - luôn nhanh thỏa điều kiện thứ hai;
  - chọn đều vi phạm cả hai, nên hai ô còn "?".

  Câu này cũng gỡ được chỗ khó hiểu "π₁ cũng đi cạnh Nóng → Mát mà vẫn tính được".
- **Hình mang luôn lý do của liệt kê.** Ở hàng chọn đều, giữa $S_1$ và $S_2$, thêm một mũi tên nét liền tô nền vàng từ ô "N ¼" của $S_1$ sang ô "M ⅝" của $S_2$, nhãn **"Nóng về Mát"** (4 âm tiết, không tính). Màu vàng phải là đúng màu đã tô ở 06. Như vậy hai lý do (trôi, quay về) cùng nằm trên một hình.
- **Cho 3,5 một đường tính, nối với ô "?".** Cuối hàng π₁ thêm nhãn số "Σ = 2 + 1,5 = 3,5", cuối hàng chọn đều thêm "Σ = ?". Cả hai chỉ là số, không tốn âm tiết. Ô "?" của 05 nhờ đó hiện lại ngay trên hình.
- **Mật độ:** chữ ngoài hình hiện khoảng 31 âm tiết (Câu hỏi 14, Lời giải 3, Kết luận 14), sát hoặc vượt trần 30 của trang có hình. Nhãn "chọn đều, một bước:" nên tách thành nhãn riêng (≤ 5 âm tiết) với hai dòng số. Câu hỏi có thể rút thành "Dưới chọn đều, từ Mát, $\mathbb E[R_2]$ bằng bao nhiêu?" (−1).

**L03-1-07: Vấn đề trung tâm.** Đúng NT11. Nhờ Kết luận mới ở 09 ("cần … không đổi", "cần … không về Mát"), bước nhảy từ "cách cộng hỏng" sang "phương trình nào" có lý do hơn. Lý do đó đến từ dòng bìa và nhãn "mỗi trạng thái một phương trình" ở 04.

---

## Điểm trừ

| Tiêu chí | Trang | Điểm trừ | Cách sửa |
|---|---|---|---|
| Ý đồ của mạch | L03-1-05, L03-1-09 | Lý do liệt kê hỏng phải ghép từ hai ô chữ ở 05 và cạnh tô vàng ở 06. "Nóng kết thúc" sai lệch so với đồ thị; "quay lại Mát" cũng đúng với luôn nhanh và π₁. | Sửa hai ô ở 05; Kết luận hai điều kiện ở 09 |
| Hiểu trực quan thuật toán (đặc tả và lộ trình) | L03-1-04, L03-1-08 | Lộ trình đọc được, nhưng không trang nào cho thấy vì sao "mỗi trạng thái một phương trình" vượt được chỗ cách cũ hỏng: chỉ cần giá trị trạng thái kế, không cần liệt kê cả tương lai. | Nhãn "giá trị nay = trung bình các lá" ở 08 nối với dòng bìa |
| Mạch dẫn dắt | L03-1-09 → L03-1-07 | Tiêu đề 09 hứa "cách tính" (cả hai), Kết luận chỉ bác chuỗi hình học. Chỗ chuyển sang câu hỏi trung tâm vì thế thiếu một nửa lý do. | Kết luận hai điều kiện |
| Trực quan hóa | L03-1-08, L03-1-09 | Cây ở 08 chỉ minh họa cấu trúc, chưa mang quan hệ gốc–lá. Ở 09, cạnh Nóng → Mát (lý do của liệt kê) không có trên hình. | Ba nhãn ở 08; mũi tên vàng "Nóng về Mát" ở 09 |
| Liên kết ví dụ–toán | L03-1-05, L03-1-09 | 3,5 không có dòng cộng trên trang; 2,5 và −2/3 chỉ là số nhắc lại. | Nhãn "Σ = 2 + 1,5 = 3,5" và "Σ = ?" ở 09 |
| Cân bằng trực giác–chứng minh | L03-1-05, L03-1-09 | Nhận định "liệt kê không dùng được cho chọn đều" không có dòng lý do và không có hình. | Kết luận hai điều kiện và mũi tên vàng ở 09 |

---

## Câu hỏi cho tác giả

1. **Nhãn "cải tiến" cho khối Bellman tối ưu** (L03-1-04, L03-7-01). Khung NT-RL-14 đặt "cải tiến" sau thuật toán chính. Ở Bài 03, khối 4 là mở rộng bài toán (từ một chính sách sang mọi chính sách), không phải một cách tính $v_\pi$ tốt hơn. Sinh viên có thể chờ một thuật toán mới. Tác giả có chấp nhận nhãn "mở rộng" ở cả hai trang không? Không trừ điểm.
2. **Cách đếm ký hiệu nội dòng trong ô bảng** (L03-1-05). Nếu `deck_lint` tính, trang có 8 ký hiệu. Muốn hạ xuống thì phải thay ký hiệu bằng chữ, và trang sẽ vượt trần 40 âm tiết. Xin chốt quy ước đếm. Không trừ điểm.
3. **Dòng phụ đề ở bìa** nói trước câu trả lời của câu hỏi trung tâm. Câu hỏi này đã nêu lần trước, chưa có phản hồi. Bản này dựa vào dòng đó như câu duy nhất nêu ý tưởng của lộ trình, nên nếu giữ thì nên giữ có chủ ý. Không trừ điểm.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại được từ 05, 09, 07; còn lý do liệt kê hỏng phải ghép nhiều trang, và chữ ở 05 sai lệch (L03-1-05, L03-1-09). |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: đặc tả bài toán rõ, lộ trình ở 04 và dòng bìa kể được bằng lời; chưa thấy vì sao "mỗi trạng thái một phương trình" vượt được chỗ hỏng. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: trình tự NT-RL-14 đã đúng (05 → 06 → 08 → 09 → 07); còn chỗ chuyển 09 → 07 thiếu lý do của liệt kê, tiêu đề 09 hứa nhiều hơn nội dung. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: đồ thị xe đua, sơ đồ neo và hình phân phối theo bước mang ý chính; cây ở 08 chưa mang quan hệ gốc–lá, cạnh Nóng → Mát chưa có trên hình 09. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mỗi số hạng của lời giải ở 09 có nghĩa và có số thay vào; con số 3,5 ở 05 vẫn không có đường tính trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: "chuỗi hình học cần thưởng không đổi" có cả hình lẫn dòng tính; "liệt kê hỏng" chỉ có một cụm chữ trong ô bảng. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: $p$ đã được nhắc lại, khối 3 đọc được, thẻ vai trò khớp Tổng kết, đầu vào (p, π, γ) khớp listing mạch 4; chỉ còn tinh chỉnh chữ nhãn mũi tên. |
