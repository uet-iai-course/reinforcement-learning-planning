# Nhận xét của Claude CLI (thay Codex): mạch 7 "Tổng kết", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `2467396`; 8 trang (L03-7-00, L03-7-01, L03-7-02, L03-7-03, L03-7-04, L03-7-05, L03-7-06, L03-7-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach7-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 9,0; Mạch dẫn dắt 9,0; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,29).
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

Tôi đã đọc 8 ảnh trang (L03-7-00 đến L03-7-07), `mach.md`, `nhan-xet-truoc.md` và `cac-mach-khac.md`. Riêng hình L03-7-01, mô tả trong `mach.md` vẫn là bản cũ: còn nhãn "n trạng thái", "so mọi chính sách", "nghịch đảo không âm", và thiếu "co chuẩn" cùng dòng "$P_\pi, r_\pi$". Ảnh đã có nhãn mới. Báo cáo này đọc theo ảnh.

---

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên tám trang của mạch.)*

### 1. Ý đồ của phần này

Bài này trả lời một câu hỏi: khi đã biết hàm động lực, phương trình nào xác định giá trị của một chính sách, kể cả chính sách ngẫu nhiên (L03-7-02)? Câu hỏi đặt ra vì cách cộng chuỗi của Bài 02 chỉ đúng khi thưởng kỳ vọng không đổi qua các bước, nên ô giá trị của "chọn đều" vẫn còn "?" (L03-7-01, L03-7-04 hàng ①).

Sơ đồ L03-7-01 kể mạch đi bằng các nhãn trên mũi tên:
- chọn đều còn "?";
- tách bước đầu, nhờ tính Markov và tính dừng, được $n$ phương trình;
- gom lại thành hệ tuyến tính, có đúng một nghiệm khi $\gamma<1$;
- giải hệ chỉ được từng chính sách một, mà chính sách thì vô số, nên cần phương trình tối ưu để chứng nhận một ứng viên;
- phương trình này phi tuyến, nên câu hỏi còn mở là "chưa tìm được ứng viên". L03-7-07 nhắc lại điều này: "Tiếp theo: cách tìm ứng viên".

### 2. Các phương pháp

**a) Cách của Bài 02**
- **Ý tưởng:** cộng chuỗi thưởng chiết khấu theo từng bước.
- **Khi nào đúng:** "khi thưởng kỳ vọng không đổi từ bước 1" (L03-7-04). Chữ "khi" cho thấy đây là điều kiện để cách tính đúng, không phải điều phương pháp bảo đảm.
- **Vì sao chưa đủ:** dưới chọn đều, thưởng kỳ vọng thay đổi theo bước, nên ô giá trị còn "?".

**b) Giải hệ (thuật toán chính)**
- **Ý tưởng:** mỗi trạng thái cho một phương trình "giá trị = thưởng một bước + chiết khấu × giá trị trung bình ở trạng thái kế". Gom $n$ phương trình thành một hệ rồi giải một lần.
- **Các bước, kể bằng lời:**
  - lập ma trận chuyển và vector thưởng dưới chính sách (L03-7-01, dòng chú thích dưới khối 3; L03-7-03, dòng Ký hiệu);
  - khử Gauss trên hệ "(đơn vị − chiết khấu × chuyển) × ẩn = thưởng";
  - kiểm phần dư (L03-7-04).
  - Bước tính giá trị hành động $q$ của thuật toán: **không rút ra được từ trang chiếu** (L03-7-04, cột Quy tắc). Thế nhưng hàng ④ lại dùng $q$.
- **Vì sao giải được:** "γ < 1: co chuẩn → một nghiệm" (L03-7-01). Kể lại được ở mức từ khóa: nhân với chiết khấu dưới 1 làm co lại, nên hệ chỉ có một nghiệm, và nghiệm đó là $v_\pi$.
- **Khác Bài 02:** đúng cho mọi chính sách. Cái giá là bậc $n^3$ phép tính, cần biết $p$, và mỗi lần chỉ đánh giá một chính sách.

**c) Chứng nhận tối ưu**
- **Ý tưởng:** có sẵn một hàm giá trị ứng viên thì kiểm xem nó có thỏa phương trình "cực đại theo hành động" ở mọi trạng thái không. Nếu thỏa, chính sách tham lam theo nó là tối ưu.
- **Các bước, kể bằng lời:**
  - ở mỗi trạng thái, với từng hành động, lấy trung bình theo phản hồi môi trường của "thưởng + chiết khấu × giá trị ứng viên ở trạng thái kế";
  - lấy cực đại theo hành động;
  - so với giá trị ứng viên; khớp ở mọi trạng thái thì ứng viên là $v_*$;
  - chọn hành động đạt cực đại.
- **Vì sao giải được:** hai dòng nhãn mới ở mũi tên 3→4 (L03-7-01) giờ đọc thành một lập luận. Trộn hành động thì không vượt cực đại, nên mỗi bước "thua" không âm. Cộng dồn các bước theo Neumann thì ứng viên không kém chính sách khác. **Kể lại được.** Chỉ có ký hiệu $\pi'$ là phải tự hiểu thành "mọi chính sách khác".
- **Khác giải hệ:** không giải hệ cho từng chính sách, nên so được với vô số chính sách. Đổi lại, phương trình phi tuyến và phải có sẵn ứng viên.
- **Chỗ phải đoán:** cột Dữ liệu ghi "$p,\gamma,v$; hay $q$" (L03-7-04). Sinh viên dễ hiểu rằng có bảng $q$ thì chứng nhận được mà không cần $p$, và cách hiểu này sai. Có $q$ thì không cần $p$ để **đọc** chính sách, nhưng vẫn cần $p$ để **kiểm** phương trình tối ưu. Trang không tách hai việc này.

### 3. Các công thức chính

- **$v_\pi(s)=\mathbb E_\pi[G_0\mid S_0=s]$ (L03-7-03, hàng ①):** giá trị là lợi tức kỳ vọng từ $s$ khi theo $\pi$. $G_0$ được nhắc lại từ Bài 02; $\Pi$ được chú "dừng, kể cả ngẫu nhiên". Kể lại được.
- **$v_\pi=r_\pi+\gamma P_\pi v_\pi$ (hàng ②):**
  - $r_\pi$ là thưởng một bước dưới $\pi$;
  - $\gamma P_\pi v_\pi$ là giá trị trung bình ở trạng thái kế, đã chiết khấu.
  - Kể lại được.
- **$(I-\gamma P_\pi)^{-1}r_\pi=\sum_{k\ge0}\gamma^kP_\pi^kr_\pi$ (hàng ③):** $P_\pi^k r_\pi$ là thưởng kỳ vọng sau $k$ bước; nhân $\gamma^k$ rồi cộng dồn. Kể lại được.
- **$v_*(s)=\sup_{\pi\in\Pi}v_\pi(s)$ (hàng ④):** giá trị tối ưu là cận trên ở từng trạng thái, lấy trên mọi chính sách. Đọc được.
  - Ô Kết quả ghi "Thứ tự bộ phận", nhưng cột Công thức không còn định nghĩa $\pi\ge\pi'$. Sinh viên không biết thứ tự này so cái gì, và vì sao chỉ là "bộ phận": **không rút ra được từ trang chiếu** (L03-7-03). Bản trước có công thức này; bản gộp hàng đã làm mất nó.
- **$v(s)=\max_a\sum p\,[r+\gamma v(s')]\ \forall s\Rightarrow v=v_*$ (hàng ④):** mỗi thành phần đọc được ($\max_a$, trung bình theo $p$, thưởng cộng giá trị kế đã chiết khấu, "∀s ⇒").
  - Ký hiệu $q_*$ trong "tham lam theo $v$ hay $q_*$", và liên hệ $v_*=\max_a q_*$: **không rút ra được từ trang chiếu** (L03-7-03; L03-7-04 cũng dùng "$q$", L03-7-05 câu 2 dùng "$q_*$").

**Những chỗ cần sửa trước hết:**
- $q_*$ chưa có nghĩa (L03-7-03, L03-7-04, L03-7-05);
- định nghĩa thứ tự bị mất (L03-7-03);
- cột Dữ liệu "hay $q$" dễ gây hiểu sai, và cột Quy tắc thiếu bước tính $q$ (L03-7-04).

So với bản trước, hai chỗ "không rút ra được" ở L03-7-01 (lý do của nghiệm duy nhất, lý do của chứng nhận) đã được gỡ.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| L03-7-01 (a): "γ<1: co chuẩn → một nghiệm" | Đã làm | Tốt. Gỡ được chỗ hụt chính của "Cân bằng trực giác–chứng minh". |
| L03-7-01 (b): nối "trộn ≤ cực đại" với "Neumann" thành lập luận | Đã làm | Tốt. Hai dòng đọc liền thành lập luận. Còn $\pi'$ chưa nói là "mọi chính sách". |
| L03-7-01 (c): chú thích $P_\pi, r_\pi$ dưới khối 3 | Đã làm | Dòng Ký hiệu ở L03-7-03 vẫn giữ đủ. Lặp lại, nhưng chấp nhận được vì bảng dùng nhiều. |
| L03-7-02 (a): ① khép vòng với ô "?" | Đã làm, khác đề xuất | "① Bài toán: giá trị mọi chính sách, kể cả ngẫu nhiên." Khép đúng vòng với chọn đều. |
| L03-7-02 (b): ④ "ứng viên thỏa phương trình…" | Làm một phần | "$v$ thỏa thì…" chưa nói $v$ là ứng viên và thỏa phương trình nào. Ngữ cảnh "Tối ưu:" giúp đoán. |
| L03-7-03 (a): "bộ phận", nhãn $\Pi$ | Đã làm, có thoái lui | $\Pi$ có nghĩa ở hàng ①. Nhưng gộp hàng 3 vào hàng 4 làm mất định nghĩa $\pi\ge\pi'$. Giả thiết "$v$ thỏa đúng" giờ đứng chung với định nghĩa sup. |
| L03-7-03 (b): "∀s"; $q_*$ với $v_*=\max_a q_*$ | Làm một nửa | Đã có ∀s; $q_*$ vẫn chưa có nghĩa. |
| L03-7-03 (c): "$k\ge0$" | Đã làm | |
| L03-7-04 (a): hàng ① cột Bảo đảm thành điều kiện | Đã làm | Thêm "khi". Đủ để đọc thành điều kiện. |
| L03-7-04 (b): cột Quy tắc của giải hệ nêu thủ tục | Đã làm phần lớn | Có "khử Gauss, kiểm dư". "Kiểm dư" là viết tắt của thuật ngữ "phần dư"; thiếu bước "tính $q$". |
| L03-7-04 (c): thêm "phi tuyến" vào giới hạn hàng ④ | Không làm | Chấp nhận được, vì L03-7-01 có "phi tuyến" trên mũi tên xuống ô nét đứt. |
| L03-7-04 (d): hình nối giới hạn với hàng kế | Chưa làm | Mối nối vẫn chỉ ngầm trong bảng. L03-7-01 bù được phần lớn. |
| L03-7-05 (a): câu 1 | Làm khác, tốt hơn đề xuất | Chuyển sang bài tổng hợp, chỗ hai hành động bằng nhau có thật. Là câu vận dụng thật. |
| L03-7-05 (b): câu 2 kiểm phân biệt $v$/$q$ | Làm một nửa | Còn thiếu vế đối chiếu "chỉ có $v_*$ thì sao". Không có vế này, câu gần như nhắc lại L03-6-04 và L03-6-08. |
| L03-7-05 (c): nhắc lại $q_*$ | Chưa làm | Xem L03-7-03. |
| L03-7-06: ghi "lời giải ở mục 6" | Chưa làm | Tinh chỉnh. |
| L03-7-07: bỏ tên và số hiệu bài sau | **Đã làm** | Thay bằng "Tiếp theo: cách tìm ứng viên cho phương trình tối ưu." Đúng quyết định đã chốt. |
| Mô tả hình L03-7-01 trong `mach.md` | Chưa làm | Vẫn là bản cũ. Nếu đây là chữ thay thế (alt text) của SVG thì cần cập nhật cho khớp ảnh. |

---

## Kiểm trình tự NT-RL-14 cho cả bài

| Bước | Trang | Đạt | Ghi chú |
|---|---|---|---|
| 1. Bài toán, giới hạn Bài 02 để lại | L03-1-05, L03-1-09 | ✓ | Ô "?" của chọn đều; "chuỗi cần thưởng kỳ vọng không đổi". |
| 2. Ví dụ chung | L03-1-06 | ✓ | Xe đua, theo CS188. |
| 3. Ứng dụng có nguồn | L03-1-08 | ✓ | Tồn kho (Szepesvári), backgammon (Bertsekas). Đứng ngay sau ví dụ. |
| 4. Tính chất | Mạch 2, 3 | ✓ | Bellman kỳ vọng; dạng ma trận; nghiệm duy nhất khi $\gamma<1$. |
| 5. Ý tưởng, một bước tính tay | L03-4-01 | ✓ | Khử Gauss trên $\pi_1$. |
| 6. Listing chia hàm con | L03-4-02, L03-4-03 | ✓ | ĐÁNH-GIÁ-GIẢI-HỆ và bốn hàm con. |
| 7. Chạy tay hiện dần | L03-4-04 đến L03-4-06 | ✓ | Ngay sau listing. |
| 8. Cài đặt, không mã | L03-4-07 | ✓ | |
| 9. Hội tụ | L03-4-08 | ✓ | Dừng, thời gian, bộ nhớ, sai số. |
| 10. Cải tiến → bài tập | Mạch 5–6; L03-4-10, L03-6-11 đến L03-6-13 | ✓ | Bài tổng hợp 03.14 có "Lời giải:" ở L03-6-13, cuối mạch nội dung cuối. |

- **Mạch khái niệm** (2, 3, 5, 6) đi đúng thứ tự vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra. ✓
- **"Câu hỏi:" ở mỗi mạch nội dung:** L03-1-09, L03-2-08, L03-2-10, L03-3-06, L03-3-08, L03-4-09, L03-5-06, L03-6-10. ✓
- **Ranh giới với Bài 02:** L03-1-02 chỉ "Nhắc lại:". Giả thiết đúng ($\gamma\in[0,1)$, MDP hữu hạn). Sự tồn tại nghiệm chỉ dẫn nguồn (L03-5-05, L03-6-05, L03-7-03). ✓
- **Trần:** 69 trang trên 7 mạch, dưới trần 72 trang và 8 mạch. ✓
- **Chỗ lệch trình tự:** không còn. Lỗi duy nhất của vòng trước (L03-7-07 nêu tên Bài 04) đã sửa.

---

## Góp ý từng trang (góc nhìn sinh viên)

### L03-7-00
- Đúng NT-RL-18. Không còn góp ý.

### L03-7-01: Sơ đồ của bài
**Điểm tốt:** trang này đã thành trạm dừng thật. Đọc theo hàng nhãn trên thì thấy chuỗi giới hạn; đọc theo hàng nhãn dưới thì thấy công cụ và lý do.

**Còn sửa (trực quan hóa)**
- **(a) Quy ước trên/dưới phải tự đoán.** Đề xuất mã màu:
  - tô màu cam (màu của "Tiếp theo" ở L03-7-07) cho ba nhãn trên ("chọn đều: ?", "n phương trình", "vô số chính sách") và cho ô nét đứt "chưa tìm được ứng viên";
  - giữ màu xanh cho nhãn dưới;
  - thêm chú giải nhỏ ở góc dưới trái: "cam: chỗ còn hở · xanh: công cụ, lý do" (khoảng 9 âm tiết; trang còn xa trần 60).

  Nhờ vậy chuỗi "? → n phương trình → vô số chính sách → chưa tìm được ứng viên" nổi lên thành một đường màu, sinh viên không phải tự ghép.
- **(b)** Dòng "$P_\pi, r_\pi$: chuyển, thưởng" đang nằm lơ lửng giữa hai cột nhãn, dễ đọc nhầm thành một phần lý do của mũi tên 2→3. Đề xuất chuyển vào ngay dưới "mạch 3–4", chữ xám.
- **(c)** "⇒ $v\ge v_{\pi'}$" nên thành "⇒ $v\ge v_{\pi'}\ \forall\pi'$". Chỉ thêm ký hiệu, không thêm âm tiết.
- **(d)** Cập nhật mô tả hình (alt text) cho khớp ảnh.

### L03-7-02: Vấn đề trung tâm
- **(a)** ③ đề xuất "hữu hạn, $\gamma<1$: một nghiệm; giải bậc $n^3$, cần $p$". Thêm 2 âm tiết, đủ điều kiện "MDP hữu hạn" của ghi chú ngay trong câu trả lời.
- **(b)** ④ đề xuất "Tối ưu: phi tuyến; ứng viên thỏa thì tham lam theo nó tối ưu". Thêm 1 âm tiết, nói rõ $v$ là ứng viên.
- **Mật độ:** đếm tay hiện khoảng 56 âm tiết; sau hai sửa trên khoảng 59. Cần chạy `deck_lint.py`.
- **(c) Trực quan:** đồng bộ lượt bấm với dải khối. Ở lượt bấm $k$, khối $k$ trong dải được tô viền đậm, các khối khác mờ đi; trạng thái cuối hiện đủ. Như vậy mỗi câu trả lời gắn với một khối của sơ đồ mà không thêm chữ.

### L03-7-03: Bảng kết quả
- **(a) Khôi phục định nghĩa thứ tự, không thêm âm tiết.** Gộp vào dòng đầu ô Công thức của hàng ④ thành một dòng KaTeX: $\pi\ge\pi'\Leftrightarrow v_\pi(s)\ge v_{\pi'}(s)\ \forall s;\quad v_*(s)=\sup_{\pi\in\Pi}v_\pi(s)$.
- **(b) Cho $q_*$ một nghĩa.** Dòng cuối đổi thành "∀s ⇒ $v=v_*$; tham lam theo $v$ hay $q_*$ $(v_*=\max_a q_*)$". Chỉ thêm ký hiệu.
- **(c) Tùy chọn.** Ô giả thiết hàng ④ tách thành "hữu hạn, $\gamma<1$; chứng nhận: $v$ thỏa đúng; tồn tại: Szepesvári (2010)". Mục đích: giả thiết "thỏa đúng" gắn với định lý chứng nhận, không gắn với định nghĩa sup.

### L03-7-04: Phương pháp và giới hạn
- **(a) Sửa chỗ dễ hiểu sai (quan trọng nhất của trang).**
  - Cột Dữ liệu hàng ④ chỉ ghi "$p,\gamma,v$".
  - Cột Bảo đảm ghi "tham lam theo $v$ hay $q_*$: tối ưu".

  Số âm tiết gần như không đổi. Chứng nhận luôn cần $p$; chỉ việc đọc chính sách từ $q_*$ mới không cần $p$. Phân biệt này được kiểm ở câu 2 của L03-7-05 theo đề xuất dưới đây.
- **(b)** Cột Quy tắc hàng ③: "khử Gauss $(I-\gamma P_\pi)v=r_\pi$, kiểm phần dư, tính $q$". Dùng đúng thuật ngữ "phần dư" đã định nghĩa ở L03-4-03, và đủ bốn hàm con của listing. Bước "tính $q$" cũng là chỗ hàng ④ lấy đầu vào.
- **(c) Hình (nhẹ, thay cho đề xuất mũi tên cong vòng trước).** Tô chữ cột Giới hạn cùng màu cam như L03-7-01, và gắn thẻ ngắn ở cuối mỗi ô:
  - "chọn đều: ? → ③";
  - "vô số chính sách → ④" (đặt sau cụm này, không sau $n^3$);
  - "chưa tìm được ứng viên → tiếp theo".

  Mỗi giới hạn nhờ đó chỉ thẳng tới hàng nó mở. Thẻ không quá 5 âm tiết nên không tính.
- **Mật độ:** đếm tay của tôi, kể cả tiêu đề cột và từng ký hiệu nội dòng, ra khoảng 70 âm tiết, có thể vượt trần 60. Cần kiểm bằng `deck_lint.py`. Các sửa (a)–(c) cộng lại chỉ thêm khoảng 3 âm tiết. Nếu vượt, rút hàng ① cột Bảo đảm thành "chỉ khi thưởng kỳ vọng không đổi".
- **Nhỏ:** cột Phương pháp đánh số ①, ③, ④ để khớp khối của sơ đồ. Sinh viên có thể thắc mắc ② ở đâu. Một dòng chú thích dưới bảng "② là tính chất, không là phương pháp" giải đáp được (khoảng 8 âm tiết, chỉ thêm nếu còn chỗ dưới trần).

### L03-7-05: Câu hỏi tự kiểm tra
- **Đánh giá:**
  - Câu 1 (trộn khi hai hành động cùng cực đại) và câu 3 (ứng viên làm tròn) là vận dụng thật; mỗi câu kiểm một phân biệt hay một giả thiết.
  - Câu 2 gần như nhắc lại L03-6-04 và L03-6-08 (cùng bảng $q_*$ xe đua).
  - Câu 4 là đúng ví dụ đã giải ở L03-3-07 (luôn chậm, $\gamma=1$, vô nghiệm), nên chỉ là câu nhắc lại.
- **Đề xuất, giữ nguyên số âm tiết:**
  - **Câu 2:** "Chỉ có $v_*$, không hàm động lực: đọc được chính sách tối ưu? Còn $q_*$?"
    - Câu này kiểm phân biệt $v$/$q$ của mục tiêu 5 theo cả hai chiều.
    - Đáp án: theo $v_*$ thì không, vì cần $p$ để lấy arg max; theo $q_*$ thì có.
  - **Câu 4:** "Chọn đều, $\gamma=1$: hệ còn đúng một nghiệm?"
    - Sinh viên đã có hai hàng của hệ: hàng Mát $(\tfrac34;\tfrac14)$, hàng Nóng $(\tfrac14;\tfrac14)$ (L03-4-09).
    - $\det(I-P)=\tfrac{3}{16}-\tfrac{1}{16}=\tfrac18\ne0$, nên hệ có đúng một nghiệm.
    - Câu này kiểm phân biệt "$\gamma<1$ là đủ nhưng không cần": điều quyết định là xe sớm muộn sang Quá nhiệt. Đây đúng ý "khi nào hệ suy biến" của mục tiêu 2, và là tình huống mới.
- **Trực quan, tùy chọn:** gắn huy hiệu ②/③/④ ở cuối mỗi câu để chỉ kết quả được kiểm (câu 1 → ④, câu 2 → ④, câu 3 → ④, câu 4 → ③). Huy hiệu cho thấy ngay ② (tính Markov, tính dừng) chưa có câu nào. Nếu muốn phủ cả ②, có thể thay câu 3 bằng "Chính sách chọn theo hành động lượt trước: còn viết Bellman trên Mát, Nóng?" (cùng kiểu với câu hỏi ở L03-2-08). Câu 3 hiện tại cũng tốt, nên đây là lựa chọn của tác giả. Sau khi thêm huy hiệu, chạy `deck_lint.py`, vì trang đang khoảng 59/60.

### L03-7-06: Bài tập về nhà
- Tinh chỉnh: ghi cạnh 03.14 "lời giải: mục 6".

### L03-7-07: Tài liệu tham khảo
- Đã đúng luật. Không còn góp ý.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:** mục Kể lại chưa làm đầy đủ chỉ từ mặt trang. Còn ba chỗ: $q_*$ chưa có nghĩa (L03-7-03, L03-7-04, L03-7-05), định nghĩa thứ tự bị mất (L03-7-03), bước tính $q$ thiếu (L03-7-04). Sửa theo L03-7-03 (a)(b) và L03-7-04 (b).
- **Trả lời câu hỏi trung tâm:** L03-7-02 ③ chưa nêu "hữu hạn"; ④ "$v$ thỏa" chưa nói là ứng viên. Đều là tinh chỉnh câu chữ.
- **Mạch dẫn dắt:** quy ước nhãn trên/dưới ở L03-7-01 phải tự đoán (tinh chỉnh, sửa theo L03-7-01 (a)). Không còn lệch trình tự.
- **Bảng phương pháp và giới hạn:** cột Dữ liệu "hay $q$" ở hàng ④ của L03-7-04 dễ làm sinh viên tin rằng chứng nhận không cần $p$. Hàng ③ thiếu "tính $q$" và dùng "kiểm dư". Sửa theo L03-7-04 (a)(b).
- **Liên kết ví dụ–toán:** $q_*$ (L03-7-03, L03-7-05), "$q$" (L03-7-04) và $\pi'$ (L03-7-01) chưa có nghĩa trên trang.
- **Cân bằng trực giác–chứng minh:** mỗi kết quả chính đã có từ khóa lý do trên L03-7-01. Không còn điểm trừ đáng kể.
- **Câu hỏi tự kiểm tra:** câu 2 và câu 4 ở L03-7-05 là nhắc lại ví dụ đã giải (L03-6-08, L03-3-07). Sửa như đề xuất ở L03-7-05.

---

## Câu hỏi cho tác giả

1. **Bài toán tối ưu là "bài toán" hay "cải tiến" theo NT-RL-14?** L03-5-01 có tiêu đề "Bài toán: chính sách nào tốt nhất", còn L03-7-01 gắn thẻ "cải tiến" cho khối 4. Nếu là bài toán, NT-RL-14 đòi ứng dụng có nguồn riêng, mà L03-1-08 chỉ nói về đánh giá chính sách. Câu này đã hỏi ở lần trước, chưa có trả lời. Không tính vào điểm.
2. **Trần ký hiệu nội dòng và công thức hiển thị trong ô bảng của trang "Tổng kết: …".** Dòng Ký hiệu ở L03-7-03 có 5 ký hiệu nội dòng; ô Công thức hàng ④ có ba dòng công thức; L03-7-04 có nhiều ký hiệu trong ô. Nếu áp trần "≤ 4 ký hiệu nội dòng, ≤ 2 công thức hiển thị" cho ô bảng, mọi bảng đủ năm cột theo TB32 đều vượt, và chỉ sửa được bằng cách trái TB32. Câu này đã hỏi ở lần trước, chưa có trả lời. Không tính vào điểm.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích, lý do và chuỗi giới hạn kể lại được từ L03-7-01 và L03-7-07, nhưng mục Kể lại còn ba chỗ không rút ra được ($q_*$, định nghĩa thứ tự ở L03-7-03, bước tính $q$ ở L03-7-04). |
| Trả lời câu hỏi trung tâm | 9 | Mốc 9: L03-7-02 trả lời định tính, có điều kiện (Markov, dừng, $\gamma<1$, cần $p$, ứng viên thỏa), khớp câu hỏi ở L03-1-07 và khép vòng "kể cả ngẫu nhiên"; "hữu hạn" và "ứng viên" chỉ là tinh chỉnh. |
| Mạch dẫn dắt | 9 | Mốc 9: lỗi nêu tên bài sau ở L03-7-07 đã sửa, trình tự mười bước của cả bài đạt, mỗi trang của mạch có vai trò riêng; quy ước màu nhãn ở L03-7-01 chỉ là tinh chỉnh. |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: đủ năm cột và mỗi giới hạn mở hàng kế, nhưng cột Dữ liệu "hay $q$" ở hàng ④ dễ gây hiểu sai, và hàng ③ thiếu bước tính $q$ (L03-7-04). |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: $P_\pi$, $r_\pi$, $P_\pi^k$, $\Pi$ đã có nghĩa trên trang; còn $q_*$ (L03-7-03, L03-7-05), "$q$" (L03-7-04) và $\pi'$ (L03-7-01) chưa có. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: mỗi kết quả chính có từ khóa lý do trên L03-7-01 (tách bước đầu; co chuẩn; trộn ≤ cực đại rồi cộng dồn Neumann), sự tồn tại chỉ dẫn nguồn đúng luật. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu vận dụng kiểm giả thiết và phân biệt (câu 1, câu 3), nhưng câu 2 và câu 4 nhắc lại ví dụ đã giải ở L03-6-08 và L03-3-07. |
