# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường · Bài 03", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `2467396`; 9 trang (L03-1-01, L03-1-02, L03-1-03, L03-1-04, L03-1-05, L03-1-06, L03-1-08, L03-1-09, L03-1-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 9,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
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
# Nhận xét mạch 1 (Mở đầu), bản chỉnh sửa lần này: Học tăng cường · Bài 03, Phương trình Bellman

Tôi đã đọc 9 ảnh trong `trang/` theo thứ tự trình chiếu, cùng `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`.

---

## Kể lại như sinh viên

*(Vai một sinh viên đã học Bài 02, chỉ đọc 9 trang chiếu theo thứ tự 01, 02, 03, 04, 05, 06, 08, 09, 07.)*

### 1. Ý đồ của phần này

Ở Bài 02 em đã tính được giá trị của π₁ bằng chuỗi hình học, và giá trị của "luôn nhanh" bằng cách liệt kê đường đi. Riêng "chọn đều" thì cả hai ô vẫn là "?" (L03-1-05). Trang L03-1-09 cho thấy vì sao cả hai cách đều hỏng ở chọn đều:
- thưởng kỳ vọng mỗi bước trôi đi (1,5; 0; −3/16), nên chuỗi hình học không còn dùng được;
- xe có thể từ Nóng quay về Mát (mũi tên vàng), nên liệt kê không còn dùng được.

Phần này đi theo thứ tự: bài toán đánh giá chính sách (biết $p$, π, γ; tìm $v_\pi$ ở mọi trạng thái) → ví dụ xe đua → hai ứng dụng → chỗ cách cũ hỏng → câu hỏi trung tâm: phương trình nào xác định giá trị của một chính sách.

### 2. Các phương pháp xuất hiện

**Chuỗi hình học (Bài 02, nhắc ở L03-1-05 và L03-1-09)**
- Ý tưởng: nếu từ một bước nào đó thưởng kỳ vọng mỗi bước không đổi, thì giá trị là tổng một cấp số nhân.
- Cách làm:
  - theo dõi phân phối Mát/Nóng ở từng bước (các thanh $S_0$, $S_1$, $S_2$);
  - đổi phân phối đó thành thưởng kỳ vọng của bước;
  - cộng các thưởng kỳ vọng có chiết khấu.
- Với π₁ cách này chạy được, vì phân phối là (½, ½) từ bước 1 (nhãn "không đổi"), nên thưởng luôn là 1,5.
- Cuối hàng có "v(M) = 3,5", nhưng đường từ 2; 1,5; 1,5 tới 3,5 không có trên hình. Em phải tự lấy γ = ½ ở trang 05 rồi tính 2 + ½·1,5 + ¼·1,5 + … Chỗ này rút ra được, nhưng phải ghép hai trang.

**Liệt kê (Bài 02, L03-1-05)**
- Ý tưởng: kể hết các dạng đường đi, rồi cộng xác suất nhân lợi tức.
- Vì sao nó chạy được với luôn nhanh: ô "liệt kê: hết lượt sau Nóng" cùng đồ thị ở 06 cho thấy từ Nóng xe chắc chắn sang Quá nhiệt.
- Vì sao "Nóng quay về Mát" làm liệt kê hỏng: **không rút ra được từ trang chiếu** (L03-1-05, L03-1-09). Đồ thị 06 cho thấy luôn nhanh cũng có vòng lặp, tức vòng tự ở Mát (nhanh · ½), mà vẫn liệt kê được. Trang không nói vòng Mát→Nóng→Mát khác vòng tự ở Mát ở chỗ nào. Muốn biết thì phải hiểu rằng với luôn nhanh mọi đường đi có cùng một dạng (Mát…Mát, Nóng, hết), còn chọn đều thì không. Kết luận ở 09 nêu điều kiện, nhưng không nêu lý do.

**Kỳ vọng toàn phần áp dụng theo bước (L03-1-02, dùng ở L03-1-09)**
- Ý tưởng: muốn có thưởng trung bình ở bước 2, chia trường hợp theo trạng thái ở bước 1, lấy trung bình trong từng trường hợp, rồi gộp lại theo xác suất của trường hợp.
- Vì sao nó cho thấy thưởng trôi: trọng số ¾, ¼ đổi từ bước này sang bước khác.
- Hai số 1,5 và −4,5 nay có đường tính ngay trên hình ("Mát: ½·1 + ½·2 = 1,5", "Nóng: ½·1 + ½·(−10) = −4,5").

**Lộ trình Bellman và giải hệ (bìa L03-1-01, sơ đồ L03-1-04, cây L03-1-08)**
- Ý tưởng, lấy từ dòng bìa và nhãn cây ở 08: giá trị nay bằng trung bình, trên các lá, của thưởng một bước cộng giá trị chiết khấu của trạng thái kế.
- Các bước, kể theo nhãn của sơ đồ: tách bước đầu → mỗi trạng thái cho một phương trình → được n phương trình, n ẩn → giải hệ (thuật toán chính) → so mọi chính sách.
- Vì sao cách này vượt được hai chỗ hỏng: nó chỉ nhìn một bước, nên không cần thưởng không đổi và không cần liệt kê đường đi. Câu trả lời đầy đủ được để dành cho các mạch sau (đúng NT11).
- Khác cách cũ: cách cũ cộng theo thời gian, cách mới nối giá trị giữa các trạng thái.

### 3. Các công thức chính

- **$G_t=R_{t+1}+\gamma G_{t+1}$ (L03-1-02).** Lợi tức bằng thưởng ngay (màu cam) cộng lợi tức từ bước sau, nhân γ (màu xanh lam) để làm nhỏ phần tương lai. Kể được nhờ dải chú giải màu.
- **$v_\pi$, $q_\pi$ (L03-1-02).** Trung bình lợi tức khi xuất phát ở $s$ rồi theo π. Với $q_\pi$, hành động đầu được ấn định thêm. Kể được.
- **Kỳ vọng toàn phần (L03-1-02).** $\Pr(Y=y)$ là trọng số, $\mathbb E[X\mid Y=y]$ là trung bình trong một trường hợp, tổng là trung bình chung. Kể được; dòng "Lời giải: $Y=S_1$" ở 09 nối lại với trang này.
- **$\mathbb E[R_2]=\tfrac34\cdot1{,}5+\tfrac14\cdot(-4{,}5)=0$ (L03-1-09).** Mỗi số hạng đều có ngoặc ghi nghĩa:
  - ¾ và ¼ đọc được trên thanh $S_1$ (chậm ½ về M, nhanh ½ chia đôi);
  - 1,5 và −4,5 có dòng tính "chọn đều, một bước".

  Kể đủ.
- **Dòng giả thiết (L03-1-02).** MDP hữu hạn, hàm động lực $p$, chính sách dừng, $\gamma\in[0,1)$. Kể được.
- **Dòng bìa và cây ở L03-1-08.** Gồm "giá trị nay = trung bình lá" và "lãi + giá trị mai". Kể được, với hai chỗ lệch nhỏ:
  - bìa nói "giá trị **chiết khấu** của trạng thái kế", còn lá ghi "giá trị mai", không có γ;
  - "trung bình" không cho biết là trung bình có trọng số theo xác suất nhu cầu hay xúc xắc.

---

## Đối chiếu với nhận xét lần trước

| # | Đề xuất lần trước | Trạng thái | Thực hiện tốt đến đâu |
|---|---|---|---|
| 1 | L03-1-05: sửa "liệt kê: Nóng kết thúc" | Đã làm | Tốt. "liệt kê: hết lượt sau Nóng" đúng nghĩa, hết mâu thuẫn với đồ thị. Chưa nói được vì sao vòng tự ở Mát không làm hỏng liệt kê (xem L03-1-05 bên dưới). |
| 2 | L03-1-05: "Nóng quay về Mát" | Đã làm | Tốt. Khớp nhãn tô vàng ở 06 và mũi tên ở 09. |
| 3 | L03-1-08: "giá trị nay = trung bình các lá" | Đã làm | Tốt, cây đã mang quan hệ gốc–lá. Còn lệch chữ với bìa ("kỳ vọng", "chiết khấu"). |
| 4 | L03-1-08: "nước theo mạng nơ-ron" | Đã làm | Đúng chữ. Có lỗi dàn trang: "mạng␣␣nơ-ron" có khoảng trống kép, như hai nhãn rời. |
| 5 | L03-1-08: "thưởng 0 đến cuối ván" | Đã làm | Đúng ý. Cùng lỗi khoảng trống kép sau dấu phẩy. |
| 6 | L03-1-09: Kết luận nêu điều kiện của cả hai cách | Đã làm | Tốt. Tiêu đề nay khớp nội dung; chỗ chuyển 09 → 07 có đủ lý do. |
| 7 | L03-1-09: mũi tên vàng "Nóng về Mát" | Đã làm | Tốt. Đúng màu ở 06; hai lý do nằm trên cùng một hình. |
| 8 | L03-1-09: "Σ = 2 + 1,5 = 3,5", "Σ = ?" | Làm một phần | "v(M) = ?" nối hình với ô "?" ở 05, tốt. "v(M) = 3,5" vẫn chưa có đường tính. |
| 9 | L03-1-09: giảm mật độ, tách nhãn "chọn đều, một bước" | Đã làm, vượt đề xuất | Câu hỏi gọn hơn; dòng một bước nay có phép tính, nên 1,5 và −4,5 có nguồn gốc. Chữ ngoài hình khoảng 29 âm tiết, sát trần 30. |
| 10 | L03-1-04: nhãn mũi tên giống L03-7-01 | Làm gần hết | "tách bước đầu" và "so mọi chính sách" đã khớp. Mũi tên 2 → 3 ghi "n phương trình", còn L03-7-01 ghi "n trạng thái / gom n phương trình". |
| 11 | L03-1-02: bỏ lặp "Giả thiết: giả thiết chung" | Chưa làm | Tinh chỉnh tùy chọn. |
| — | Ngoài phạm vi: L03-7-07 nêu "Bài 04" | Đã sửa | "Tiếp theo: cách tìm ứng viên cho phương trình tối ưu." Đúng quyết định đã chốt. |
| — | Ngoài phạm vi: L03-6-02 thiếu nhãn "Định lý." | Chưa sửa | Ghi lại. |

Tóm lại: 8 trên 11 đề xuất trong phạm vi đã làm đủ, 2 làm một phần, 1 chưa làm. Lỗi lớn nhất lần trước (Kết luận ở 09 chỉ bác chuỗi hình học) đã được sửa đúng.

---

## Kiểm các yêu cầu của mạch mở đầu, ranh giới với Bài 02 và trình tự NT-RL-14

| Yêu cầu | Trang | Kết quả |
|---|---|---|
| Giới hạn Bài 02 để lại | L03-1-05 (ô "?"), L03-1-09 | Đạt. Hai điều kiện được nêu ở Kết luận; hình có "trôi" và "Nóng về Mát". |
| Ví dụ chung xe đua | L03-1-06 | Đạt, có nguồn CS188, một cách tham số hóa (γ = ½). |
| Ứng dụng có nguồn | L03-1-08 | Đạt (Szepesvári 2010 §2.2; Bertsekas 2020 §1.1). |
| Chỉ nhắc lại MDP, $G_t$, $v_\pi$, $q_\pi$ | L03-1-02 | Đạt: "Nhắc lại: (Bài 02)", không định nghĩa lại. |
| Giả thiết đúng như ghi chú | L03-1-02 | Đạt: MDP hữu hạn, chính sách dừng, $\gamma\in[0,1)$. |
| "Câu hỏi:" trong mạch | L03-1-09 | Có. Đáp số đã lộ trên hình trước lượt bấm (xem L03-1-09 bên dưới). |
| Khung mở đầu | 01, 02, 03, 04, 07 | Đạt. Bìa đúng 22 âm tiết; 5 mục tiêu; trang 07 chỉ có một hộp (NT11). |

**Trình tự NT-RL-14 của cả bài** (chỉ để tham khảo; chỉ chấm phần thuộc mạch 1)

| Bước | Trang | Ghi chú |
|---|---|---|
| 1. Bài toán | L03-1-05 | ✓ |
| 2. Ví dụ | L03-1-06 | ✓ |
| 3. Ứng dụng có nguồn | L03-1-08 | ✓ |
| 4. Tính chất | Mạch 2 (2-01 → 2-10), mạch 3 (3-01 → 3-08) | ✓. Mạch khái niệm đi đúng thứ tự vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra. |
| 5. Ý tưởng kèm một bước tính tay | L03-4-01 | ✓ (khử Gauss trên π₁) |
| 6. Listing chia hàm con | L03-4-02, L03-4-03 | ✓ |
| 7. Chạy tay hiện dần ngay sau listing | L03-4-04 → L03-4-06 | ✓ |
| 8. Cài đặt (không mã) | L03-4-07 | ✓ (tên `np.linalg.solve` nằm ở ranh giới "không mã") |
| 9. Hội tụ | L03-4-08 | ✓ |
| 10. Cải tiến | Mạch 5–6 | Bài khái niệm, không đòi; xem Câu hỏi cho tác giả |
| Bài tập | L03-4-10; bài tổng hợp có lời giải ở L03-6-12/13 | ✓, ở cuối mạch nội dung cuối |

Mỗi mạch nội dung đều có "Câu hỏi:" (2-08, 2-10, 3-06, 3-08, 4-09, 5-06, 6-10). Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn (L03-5-05, L03-6-05), đúng ranh giới. Cả bài 69 trang, dưới trần 72. Các đề xuất dưới đây không thêm trang.

---

## Nhận xét và đề xuất theo trang

**L03-1-01, L03-1-03: Bìa, Mục tiêu.** Đạt, không có góp ý.

**L03-1-02: Tiên quyết.** Đạt. Tinh chỉnh tùy chọn: "Giả thiết: MDP hữu hạn, …" (bỏ cụm "giả thiết chung gồm", −4 âm tiết). Nếu các mạch sau cần gọi tên "giả thiết chung" thì có thể viết "Giả thiết (chung): …".

**L03-1-04: Nội dung.** Đạt. Tinh chỉnh: nhãn mũi tên 2 → 3 nên dùng đúng chữ của L03-7-01: trên ghi "n trạng thái", dưới ghi "gom n phương trình". Như vậy sơ đồ đầu bài và cuối bài trùng từng chữ.

**L03-1-05: Bài toán.** Trang đúng; còn một chỗ phải đoán, sửa được mà không đổi số âm tiết.
- Đổi "liệt kê: hết lượt sau Nóng" thành **"liệt kê: Mát…Mát, Nóng, hết"** (cùng 6 âm tiết). Ô này khi đó cho thấy mọi đường đi của luôn nhanh có **một dạng**. Đặt cạnh "Nóng quay về Mát" ở hàng dưới, sinh viên tự suy ra được: đường đi có thể đi lại Mát→Nóng→Mát nhiều lần thì không còn một dạng để cộng. Nó cũng gỡ được thắc mắc tự nhiên "Mát cũng có vòng lặp, sao vẫn liệt kê được".
- Trang hiện khoảng 36–40 âm tiết, sát trần 40. Không thêm chữ.

**L03-1-06: Ví dụ.** Đạt. Cạnh tô vàng có tên, khớp 05 và 09.

**L03-1-08: Ứng dụng.** Cây nay mang ý chính. Còn ba tinh chỉnh:
- **Thống nhất chữ với bìa.** Đổi "giá trị nay = trung bình lá" thành **"giá trị nay = kỳ vọng ở lá"** (cùng 6 âm tiết). "Kỳ vọng" là chữ của bìa và của 09, và hàm ý có trọng số theo xác suất nhu cầu hay xúc xắc.
- **Thêm chiết khấu ở lá tồn kho.** Đổi "lãi + giá trị mai" thành **"lãi + γ · giá trị mai"**. Nhãn vẫn ≤ 5 âm tiết nên không tính, và trang có 1 ký hiệu nội dòng. Như vậy cây nói đúng câu ở bìa, nơi có "giá trị chiết khấu".
- **Sửa dàn trang:** "nước theo mạng nơ-ron" và "thưởng 0, đến cuối ván" mỗi cụm nên là một nhãn liền, không có khoảng trống kép.

**L03-1-09: Vì sao cách tính của Bài 02 không đủ.** Hình và Kết luận đã tốt. Còn ba điểm, đều không tốn âm tiết (trang đang khoảng 29/30).
- **Đáp số lộ trước câu hỏi.** Theo `mach.md`, hình không có lớp hiện dần. Hàng E[Rₜ₊₁] của chọn đều đã in "0" dưới $S_1$ ngay từ đầu, nên "Câu hỏi: … tính $\mathbb E[R_2]$" trở thành đọc số trên hình. Đề xuất đưa vào lớp hiện ở **bấm 1** (cùng Lời giải): hai số "0" và "−3/16" của hàng chọn đều, nhãn "trôi" và "v(M) = ?". Phân phối ¾, ¼ và dòng "chọn đều, một bước" vẫn hiện từ đầu, làm gợi ý.
- **"Không đổi" và "trôi" đặt lệch chỗ.** "không đổi" nằm giữa hai thanh phân phối của π₁, còn "trôi" là chữ xám nhỏ cạnh tên hàng, dễ bị bỏ qua. Kết luận lại nói về **thưởng kỳ vọng**. Đề xuất đặt cả hai nhãn vào hàng E[Rₜ₊₁], cùng một vị trí ở mỗi hàng:
  - ở π₁, giữa 1,5 và 1,5 ghi "không đổi";
  - ở chọn đều, trải qua 1,5 → 0 → −3/16 ghi "trôi", có mũi tên đi xuống;
  - hai nhãn cùng cỡ chữ và cùng đậm.
- **Cho 3,5 một đường tính.** Đổi nhãn "v(M) = 3,5" thành **"v(M) = 2 + 1,5·(½ + ¼ + …) = 3,5"** (chỉ có số). Nếu không đủ chỗ bên phải, đặt nhãn trên một dòng mảnh ngay dưới hàng E[Rₜ₊₁] của π₁. Sinh viên khi đó thấy trên chính hình này vì sao "không đổi" cho được tổng hình học, còn "trôi" cho "?". Nhãn này cũng báo trước hình chuỗi Neumann ở L03-3-05.

**L03-1-07: Vấn đề trung tâm.** Đúng NT11. Chỗ chuyển từ 09 sang đây nay có đủ lý do.

---

## Điểm trừ

| Tiêu chí | Trang | Điểm trừ | Cách sửa (trong luật) |
|---|---|---|---|
| Ý đồ của mạch | L03-1-05, L03-1-09 | Kết luận nêu điều kiện "liệt kê: Nóng không về Mát" nhưng không nêu lý do. Vòng tự ở Mát của luôn nhanh (06) làm điều kiện này trông như tùy ý. | Ô "liệt kê: Mát…Mát, Nóng, hết" ở 05 (cùng 6 âm tiết) |
| Hiểu trực quan thuật toán | L03-1-05 | Mục Kể lại còn một chỗ "không rút ra được": cơ chế làm liệt kê hỏng. Phần đặc tả bài toán và lộ trình Bellman → giải hệ đã kể được đủ. | Như trên |
| Mạch dẫn dắt | L03-1-09 | Đáp số "0" của Câu hỏi hiện trên hình trước lượt bấm, nên bước kiểm tra không còn tác dụng. | Đưa hai số 0, −3/16 của chọn đều, nhãn "trôi" và "v(M) = ?" vào bấm 1 |
| Liên kết ví dụ–toán | L03-1-09, L03-1-08 | 3,5 chưa có đường tính trên hình. Lá ở 08 bỏ chiết khấu, lệch với bìa. | Nhãn "2 + 1,5·(½ + ¼ + …) = 3,5"; "lãi + γ · giá trị mai" |
| Cân bằng trực giác–chứng minh | L03-1-05, L03-1-09 | Nhận định "chuỗi hình học hỏng" có cả hình lẫn dòng tính. Nhận định "liệt kê hỏng" chỉ có mũi tên và một điều kiện, chưa có lý do. | Ô "Mát…Mát, Nóng, hết" ở 05 |
| Trực quan hóa | L03-1-09 | (Tinh chỉnh, không trừ thành nửa điểm) "không đổi" và "trôi" nằm ở hai vị trí khác nhau. | Đặt cả hai trong hàng E[Rₜ₊₁] |

---

## Câu hỏi cho tác giả

1. **Nhãn "cải tiến" của khối Bellman tối ưu** (L03-1-04, L03-7-01). Sơ đồ neo theo TB32/NT-RL-14 buộc dùng chuỗi bài toán → thuật toán chính → cải tiến. Ở Bài 03, khối 4 là mở rộng bài toán (so mọi chính sách), không phải cách tính $v_\pi$ tốt hơn, nên sinh viên có thể chờ một thuật toán mới. Đổi thành "mở rộng" thì trái khung. Tác giả có muốn một ngoại lệ cho bài khái niệm không? Không trừ điểm.
2. **Cách đếm ký hiệu nội dòng trong ô bảng** (L03-1-05). Dòng đầu có 4 ký hiệu; đầu bảng có thêm $\gamma=\tfrac12$, $v(\mathrm M)$, $v(\mathrm N)$, π₁. Nếu `deck_lint` tính ký hiệu trong ô bảng thì trang có 8, và muốn hạ thì phải thay ký hiệu bằng chữ, mà trang đã sát trần 40 âm tiết. Xin chốt quy ước. Không trừ điểm.
3. **Backgammon và giả thiết $\gamma<1$** (L03-1-08). Ứng dụng backgammon thường dùng γ = 1, vì ván luôn kết thúc. Nhãn "thưởng 0, đến cuối ván" gợi đúng điều đó, nhưng lệch với giả thiết ở L03-1-02. Tác giả muốn để nguyên vì đây chỉ là minh họa cấu trúc, hay thêm γ vào lá cả hai cây cho thống nhất? Không trừ điểm.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8, cộng 0,5: mục đích và lý do kể lại được từ 05, 09, 07; chỉ còn cơ chế làm liệt kê hỏng là phải đoán (L03-1-05). |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8, cộng 0,5: đặc tả bài toán, lộ trình ở 04 và quan hệ gốc–lá ở 08 kể được bằng lời; điểm bị chặn dưới 9 vì mục Kể lại còn một chỗ "không rút ra được" (L03-1-05). |
| Mạch dẫn dắt | 8,5 | Mốc 8, cộng 0,5: trình tự NT-RL-14 đúng, chỗ chuyển 09 → 07 đã có lý do; còn Câu hỏi ở 09 lộ đáp số trên hình trước lượt bấm. |
| Trực quan hóa | 9 | Mốc 9: đồ thị xe đua, sơ đồ neo, cây có quan hệ gốc–lá và hình phân phối theo bước có mũi tên "Nóng về Mát" đều mang ý chính; chỉ còn tinh chỉnh vị trí nhãn "không đổi"/"trôi". |
| Liên kết ví dụ–toán | 8,5 | Mốc 8, cộng 0,5: mọi số hạng của lời giải ở 09 có nghĩa và có đường tính, kể cả 1,5 và −4,5; còn 3,5 chưa có đường tính và lá ở 08 thiếu γ. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8, cộng 0,5: "chuỗi hình học hỏng" có hình và dòng tính; "liệt kê hỏng" mới có mũi tên và điều kiện, chưa có lý do. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: đầu vào ($p$, π, γ) và đầu ra ($v_\pi$ mọi trạng thái) ở 05 khớp listing ở mạch 4, lộ trình ở 04 khớp Tổng kết; chỉ còn tinh chỉnh chữ một nhãn mũi tên. |
