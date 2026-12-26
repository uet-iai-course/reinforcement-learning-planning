# Nhận xét của Claude CLI (thay Codex): mạch 7 "Tổng kết", Bài 01 (2026-12-26)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `2645f0d` cộng thay đổi chưa commit; 6 trang (L01-7-00, L01-7-01, L01-7-02, L01-7-03, L01-7-04, L01-7-05).
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 8,0; Mạch dẫn dắt 7,5; Bảng phương pháp và giới hạn 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 7) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/7

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn.

Bài 01 là bài mở đầu học phần "Học tăng cường và lập kế hoạch". Theo GC-RL-22, bài chỉ làm rõ bối cảnh: tác tử, môi trường và tín hiệu học; phần thưởng và lợi tức; chính sách (tất định là trường hợp con của ngẫu nhiên), hàm giá trị và mô hình; các ứng dụng; giả thuyết phần thưởng và các hệ quả của nó, từ đó dẫn tới các phần của học phần. Bài không có thuật toán, không có sai phân thời gian, không có ε-tham lam; thiếu những thứ đó không phải điểm trừ.

Vì bài không có thuật toán, chấm hai tiêu chí theo nghĩa khái niệm:
- "hiểu trực quan thuật toán" là hiểu trực quan khái niệm. Từ mặt trang, kể lại được với mỗi khái niệm: định nghĩa, một ví dụ, một phi ví dụ và vì sao nó không phải.
- "từ lý thuyết đến thuật toán" là từ khái niệm đến bài toán con. Mỗi khái niệm hay hệ quả dẫn tới câu hỏi nào mà một phần sau của học phần giải.

Mỗi khái niệm được trình bày theo khung GC-RL-23 và NT-RL-19: định nghĩa, ví dụ, phi ví dụ, tính chất hoặc liên hệ thực tế, phân loại. Mỗi mạch nội dung có một "Câu hỏi:". Bìa không có dòng luận điểm (NT-RL-8 sửa 2026-12-26); thiếu dòng đó không phải điểm trừ.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 6 trang của phần này, đúng thứ tự trình chiếu (L01-7-00, L01-7-01, L01-7-02, L01-7-03, L01-7-04, L01-7-05), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-7-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý: Bài 01, mạch 7 "Tổng kết" (L01-7-00 → L01-7-05)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Phần này gom lại câu trả lời cho câu hỏi đầu bài: bài toán Học tăng cường được mô tả bằng những thành phần nào. Câu trả lời gồm ba ý:
- Tác tử nhận quan sát và chọn hành động theo chính sách.
- Môi trường trả phần thưởng và quan sát mới.
- Một phần thưởng lẻ không đủ để đánh giá, vì hai ván cùng thưởng đầu vẫn khác kết quả. Vì vậy cần lợi tức, và mục tiêu là tối đa hóa lợi tức kỳ vọng. Mục tiêu này chỉ đúng khi lợi tức kỳ vọng xếp các chính sách đúng như mục tiêu, và khi lượt bị chặn độ dài.

Phần này đi theo thứ tự: sơ đồ thành phần (L01-7-01) → bảng kết quả kèm giả thiết không được bỏ (L01-7-02) → câu hỏi tự kiểm tra (L01-7-03) → bài tập về nhà, tài liệu tham khảo.

Những chỗ trang chiếu không đủ để kể lại:
- Trang không nhắc lại câu hỏi trung tâm, cũng không có dòng "Kết luận:". Phải nhớ L01-1-07 mới biết sơ đồ đang trả lời câu hỏi nào. **Không rút ra được từ trang chiếu (L01-7-01).**
- Lý do "chỉ xét lượt có độ dài bị chặn" chỉ hiện ở dòng cuối trang tài liệu tham khảo (L01-7-05). Đọc đến L01-7-01 thì chưa có lý do.
- Mỗi điều kiện hay giới hạn dẫn tới câu hỏi nào mà phần sau của học phần giải: **không rút ra được từ trang chiếu (L01-7-01, L01-7-02)**.

### 2. Các "phương pháp" (bài khái niệm, kể theo năm hàng của bảng L01-7-02)

| Kết quả | Ý tưởng một câu | Làm gì, bằng lời | Vì sao giải được vấn đề | Khác cái trước ở đâu |
|---|---|---|---|---|
| Hệ thức truy hồi | Lợi tức từ một bước bằng thưởng ngay sau nó cộng lợi tức từ bước sau. | Bắt đầu ở cuối lượt, nơi lợi tức bằng 0, rồi lùi dần, mỗi bước cộng thêm phần thưởng của bước đó. | Tính được lợi tức của mọi bước trong một lần đi ngược. | Thay cho việc cộng lại cả dãy phần thưởng ở mỗi bước. |
| Chính sách tất định | Quy tắc chọn đúng một hành động ở mỗi trạng thái. | Cho hành động được chọn xác suất 1. | Mô tả được quy tắc chọn bằng cùng ngôn ngữ phân phối. | Là một trường hợp riêng của chính sách ngẫu nhiên. |
| Giá trị | Lợi tức trung bình khi xuất phát từ một trạng thái, theo một chính sách, với luật cố định. | Lấy trung bình lợi tức trên các diễn biến có thể xảy ra. | Lợi tức của một ván là ngẫu nhiên: hình cây hai nhánh thắng và thua ở L01-7-01 cho thấy điều này. Trung bình mới dùng được để đánh giá. | Lợi tức thuộc về một lượt; giá trị là kỳ vọng và gắn với chính sách. |
| Kỳ vọng sau một nước | Cố định nước đầu, dùng mô hình để lấy trung bình kết quả. | Liệt kê các phản hồi kèm xác suất rồi lấy trung bình. | Cho phép so sánh các nước trước khi đi. | Cần mô hình đúng. |
| Xếp chính sách | Nếu phần thưởng mã hóa đúng mục tiêu thì chính sách tốt nhất là chính sách có lợi tức kỳ vọng đầu lượt lớn nhất. | So sánh các chính sách bằng lợi tức kỳ vọng từ đầu lượt. | Biến một mục tiêu bằng lời thành một con số để tối ưu. | Là điều kiện áp dụng của cả bài. |

Những chỗ không rút ra được từ trang chiếu:
- Hệ thức truy hồi dùng để tính ngược từ cuối: trang chỉ có công thức (1). **Không rút ra được (L01-7-02).**
- Tất định là trường hợp con của ngẫu nhiên: không có trên trang. Ô công thức chỉ ghi "= 1 khi a = π(s)", thiếu vế "= 0 với hành động khác". **Không rút ra được (L01-7-02).**
- Hàng "kỳ vọng sau một nước" chính là lập kế hoạch: trên bảng không có chữ "lập kế hoạch", và hàng này không được nối với mũi tên "lập kế hoạch" trong sơ đồ L01-7-01. Hệ quả "mô hình sai có thể dẫn tới nước sai" (mục tiêu học tập số 6) cũng vắng. **Không rút ra được (L01-7-01, L01-7-02).**
- Hai dạng thất bại của giả thuyết (đặt sai: đổi phần thưởng là sửa được; gặp khó: với trạng thái hiện có, không phần thưởng nào đủ) không có trên trang, dù đây là mục tiêu học tập số 8. Công thức E_π[G_0] cũng không ghi "lớn nhất". **Không rút ra được (L01-7-01, L01-7-02).**

### 3. Các công thức chính

**(1) G_t = R_{t+1} + G_{t+1}, G_T = 0**
- G_t (màu lam) là lợi tức từ bước t. Ngoặc "lợi tức G_0" ở L01-7-01 cho thấy nghĩa này với t = 0.
- R_{t+1} (màu cam) là phần thưởng ngay sau hành động, nhãn "đánh giá hành động" trên sơ đồ.
- G_{t+1} là lợi tức của phần còn lại của lượt.
- G_T = 0 nghĩa là sau khi lượt kết thúc không còn thưởng. Trang không nói lý do. Câu 2 ở L01-7-03 hỏi đúng điểm này, nên sinh viên phải nhớ từ mạch 3.

**(2) v_π(s) = E_π[G_t | S_t = s]**
- v_π (màu lục lam) là "giá trị: lợi tức kỳ vọng", khớp ô trên sơ đồ.
- E_π là trung bình khi tác tử theo π. Cột giả thiết "luật cố định" cho biết phép trung bình còn tính cả độ ngẫu nhiên của môi trường.
- S_t = s là điểm xuất phát. Trang không ghi nghĩa này, và S_t trên sơ đồ nằm trong khối môi trường mà không có nhãn "trạng thái". Sinh viên phải tự suy ra, và trang cũng không phân biệt trạng thái với quan sát O_t.

**π(a|s) = 1 khi a = π(s)**
- π(a|s) là xác suất chọn a ở s; π(s) là hành động được chọn. Thiếu vế "0 nếu khác".

**E_π[G_0]**
- Lợi tức kỳ vọng từ đầu lượt, dùng để xếp chính sách. Ý "tối đa hóa" phải ghép từ gạch đầu dòng thứ ba ở L01-7-01.

**T ≤ L** (sơ đồ L01-7-01)
- Ký hiệu L không có nhãn trên trang (số chuyển tối đa).

---

## Nhận xét theo trang

### L01-7-00: trang tiêu đề mạch
- Bốn cụm từ khóa đúng quy định (NT-RL-18). Cụm "điều kiện để lợi tức kỳ vọng biểu diễn mục tiêu" khớp với dòng "Tổng kết: điều kiện áp dụng" ở trang Nội dung (L01-1-05). Không góp ý.

### L01-7-01: Tổng kết, các thành phần mô tả bài toán

**Điểm mạnh**
- Sơ đồ neo dùng lại đúng bố cục vòng tương tác của cả bài.
- Mã màu nhất quán với công thức: chính sách tím, giá trị lục lam, R cam, G lam.
- Ô mô hình viền đứt kèm chữ "tùy chọn" thể hiện được cặp có mô hình / phi mô hình.
- Cây hai nhánh "cùng thưởng đầu → thắng / thua" giải thích được vì sao cần lợi tức.

**Vấn đề**
1. **Không có câu trả lời tường minh cho câu hỏi trung tâm.** Tiêu đề trang khớp câu hỏi, nhưng không có dòng "Kết luận:" gom các thành phần thành một câu.
2. **Trình tự trong trang bị đảo.** Câu "cần lợi tức" đứng trước các gạch đầu dòng về vòng tương tác, trong khi bài đi theo thứ tự vòng tương tác → phần thưởng → lợi tức → chính sách, giá trị, mô hình → giả thuyết. Ngoài ra hình hiện đủ ngay từ đầu còn chữ hiện dần, nên hình và chữ không đi cùng nhau.
3. **Gạch đầu dòng 4 ("Chỉ xét lượt có độ dài bị chặn") thiếu lý do.** Lý do nằm ở L01-7-05.
4. **Gạch đầu dòng 3 thiếu hai dạng thất bại** (đặt sai, gặp khó).
5. **Ô "giá trị" ghi "lợi tức kỳ vọng" mà thiếu "dưới π".** Mạch 4 đã dùng chính phi ví dụ "giá trị của q là ½ — vi phạm: gắn với chính sách".
6. **Thiếu nhãn cho S_t và L.**
7. **Hai lá của cây ghi số "0".** Đây là số của ví dụ chung, lệch nhẹ với yêu cầu tổng kết định tính (TB32).
8. Gạch đầu dòng 1 và 2 chỉ đọc lại những gì hình đã vẽ, tốn 22/58 âm tiết. Trang đang ở khoảng 58/60 âm tiết.

**Đề xuất** (vẫn ≤ 60 âm tiết, ≤ 4 mục danh sách)
- Thay câu đầu và hai gạch đầu dòng đầu bằng:
  - "Kết luận: bài toán gồm tác tử, môi trường, vòng tương tác và lợi tức kỳ vọng." (khoảng 17 âm tiết)
  - "Tác tử chọn theo chính sách; môi trường trả thưởng và quan sát." (khoảng 13)
  - "Cùng thưởng đầu, hai ván khác kết quả: cần lợi tức." (khoảng 11)
  - "Điều kiện: có thưởng xếp chính sách đúng mục tiêu." (khoảng 10)
  - "Lượt bị chặn để tổng phần thưởng hữu hạn." (khoảng 9)
- **Hình** (mỗi nhãn ≤ 5 âm tiết, nên không tính vào số đếm):
  - Gắn số ①–④ lên các phần của sơ đồ, khớp với bốn dòng chữ. Mỗi lượt bấm tô sáng phần tương ứng:
    - ① ô chính sách cùng mũi tên A_t và O_t;
    - ② mũi tên R_{t+1} và S_t;
    - ③ cây hai nhánh cùng ô giá trị;
    - ④ dải R_1…R_T cùng mốc T ≤ L.
  - Thêm nhãn "S_t: trạng thái" trong khối môi trường, "L: số chuyển tối đa" cạnh T ≤ L, và đổi ô giá trị thành "lợi tức kỳ vọng dưới π".
  - Ở cây: bỏ hai số "0", tô hai ô thưởng đầu cùng màu (giống L01-2-08). Thêm nhãn ở lá: "G_0 cao" cho nhánh thắng, "G_0 thấp" cho nhánh thua.
  - Dưới dòng "Điều kiện" thêm hai thẻ nhỏ: "không có thưởng: gặp khó" và "thưởng sai: đặt sai".

### L01-7-02: Tổng kết, bảng kết quả

**Điểm mạnh**
- Cột "Giả thiết không được bỏ" có ở mọi hàng.
- Công thức (1) và (2) được đánh số và dẫn từ bảng.
- Thứ tự các hàng theo thứ tự mạch 3 → 4 → 6.

**Vấn đề**
1. **Thiếu hàng "cận của lợi tức" (|G_t| ≤ L·R_max, giả thiết: lượt tối đa L chuyển).** Chính kết quả này nằm sau điều kiện "lượt bị chặn" ở L01-7-01 và dòng cuối của L01-7-05. Không có hàng này, giới hạn của bài không được neo vào kết quả nào.
2. **Hàng "chính sách tất định":** cột Kết quả không nói ý chính "là trường hợp con của chính sách ngẫu nhiên". Ô công thức thiếu vế 0.
3. **Hàng "kỳ vọng sau một nước":** không gọi đúng tên "lập kế hoạch", và không nói điều gì xảy ra khi mô hình sai.
4. **Hàng "xếp chính sách":** giả thiết chỉ có "thưởng đúng mục tiêu". Thiếu giả thiết "mục tiêu biểu diễn được trên trạng thái", mà đây chính là chỗ phân biệt gặp khó với đặt sai. Công thức không ghi "lớn nhất".
5. **Mật độ chữ:** tên cột "Công thức hoặc định nghĩa" lệch với tên cột chuẩn `Công thức` của học phần. Bảng có 5 ký hiệu nội dòng (T, π(a|s)=1, a=π(s), π, E_π[G_0]), vượt trần 4. Số âm tiết cũng sát trần 60.
6. Vạch cam ở hàng cuối không được giải thích.

**Đề xuất bảng** (vẫn 3 cột, 4 ký hiệu nội dòng)

| Kết quả | Giả thiết không được bỏ | Công thức |
|---|---|---|
| hệ thức truy hồi | lượt kết thúc tại T | (1) |
| cận của lợi tức | tối đa L chuyển | \|G_t\| ≤ L·R_max |
| tất định là trường hợp con | một hành động mỗi trạng thái | π(a\|s) chỉ nhận 0 hoặc 1 |
| giá trị | chính sách, luật cố định | (2) |
| lập kế hoạch | mô hình đúng; sai thì có thể chọn sai | trung bình theo mô hình |
| xếp chính sách | có thưởng đúng mục tiêu, đã chọn đúng | E_π[G_0] lớn nhất |

Nếu đếm âm tiết vẫn vượt 60, rút gọn ô "mô hình đúng; sai thì có thể chọn sai" thành "mô hình đúng". Ý "sai thì chọn sai" khi đó chuyển thành một câu hỏi ở L01-7-03.

### L01-7-03: Tổng kết, câu hỏi tự kiểm tra

**Điểm mạnh**
- Dòng "nêu kết quả đã dùng" nối mỗi câu hỏi với một hàng của bảng.
- Mỗi câu kiểm một giả thiết:
  - Câu 1 kiểm "luật cố định": đổi cách chơi của O thì giá trị đổi.
  - Câu 2 kiểm G_T = 0, tức phân biệt phần thưởng với giá trị.
  - Câu 3 kiểm "thưởng đúng mục tiêu".
- Câu 1 là vận dụng sang tình huống mới thật sự. Kết quả tự tính được: v_{π_w}(p) giảm từ 2/3 xuống 1/4.

**Vấn đề**
1. **Câu 1 thiếu dữ kiện:** không nói O chọn thế nào khi không thắng ngay được. Ở đây kết quả không đổi, nhưng sinh viên sẽ phải đoán.
2. **Câu 3:** cụm "giữ đúng nước" mơ hồ.
3. **Câu 2 và câu 3 lặp lại câu đã hỏi.** Câu 2 trùng L01-3-06 và lời giải (c) ở L01-6-13. Câu 3 trùng bảng L01-6-04. Cả hai nghiêng về nhắc lại.
4. **Bỏ trống nhiều mục tiêu học tập:** phân biệt phần thưởng với nhãn (mục tiêu 2), ranh giới tác tử–môi trường, tất định ⊂ ngẫu nhiên, và đặt sai với gặp khó (mục tiêu 8).

**Đề xuất** (trang đang khoảng 58/60 âm tiết, nên thay chứ không thêm)
- Câu 1: thêm "không thì chọn đều".
- Câu 3: sửa thành "…có còn chọn nước thắng nhiều nhất?".
- Thay câu 2 bằng một câu vận dụng trên ví dụ phụ robot dãy bốn ô (không tính tay): "Robot được báo 'ô này nên sang phải': phần thưởng hay nhãn, vì sao?" Câu này kiểm phân biệt mà mục tiêu 2 yêu cầu. Nếu muốn kiểm mục tiêu 8, có thể dùng: "Robot cần không quay đầu, trạng thái chỉ có vị trí: đặt sai hay gặp khó?"

### L01-7-04: Bài tập về nhà
- **Ký hiệu không thống nhất.** Một số ô ghi "ghi chú 01.x", số khác ghi "01.14". Trang không nói cách ghi thứ hai trỏ vào tệp nào.
- **Các trang "Bài tập: …" không có số tương ứng.** Sinh viên không biết bài ở L01-2-13, L01-3-10 hay L01-5-03 mang số mấy: mục 2, 3 và 5 chỉ có số "ghi chú".
- **Đề xuất:** tách thành ba cột `Mục | Tệp bài tập | Ghi chú bài giảng`. Cạnh mỗi số của tệp bài tập ghi tên ngắn của trang "Bài tập: …" tương ứng, ví dụ "chơi luôn tham lam".

### L01-7-05: Tài liệu tham khảo
- **Thiếu Tesauro (1995),** dù đã dẫn ở L01-2-11.
- **Skalse và cộng sự (2022), Abel và cộng sự (2021) không có tên bài,** khó tìm. Nên bổ sung: *Defining and characterizing reward hacking*; *On the expressivity of Markov reward*.
- **Dòng cam "Khi lượt dài tùy ý, tổng phần thưởng có thể không hữu hạn." là giới hạn chính của bài.** Luật cho phép nêu giới hạn này trên mặt trang, nhưng hiện nó đứng tách khỏi gạch đầu dòng 4 ở L01-7-01. Nên đưa lý do lên L01-7-01 như đề xuất ở trên. Ở L01-7-05 có thể giữ lại làm câu khép bài.

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Điểm trừ | Cách sửa (trong luật) |
|---|---|---|---|
| L01-7-01 | Ý đồ của mạch; Trả lời câu hỏi trung tâm | Không có dòng "Kết luận:" trả lời câu hỏi ở L01-1-07; phải nhớ mở đầu mới nối được. | Thêm "Kết luận: …", gộp hai gạch đầu dòng đầu để giữ ≤ 60 âm tiết. |
| L01-7-01 | Trả lời câu hỏi trung tâm | Điều kiện thứ nhất chưa tách hai dạng thất bại; hai số "0" của ví dụ còn trên cây. | Thêm hai thẻ "gặp khó" và "đặt sai"; thay số bằng tô cùng màu. |
| L01-7-01 → L01-7-05 | Mạch dẫn dắt | "Chỉ xét lượt có độ dài bị chặn" ở L01-7-01, còn lý do nằm trên trang tài liệu tham khảo. | Đưa lý do vào dòng thứ tư ở L01-7-01; thêm hàng "cận của lợi tức" vào L01-7-02. |
| L01-7-01 | Mạch dẫn dắt | Trong trang, ý "cần lợi tức" đứng trước vòng tương tác; hình hiện đủ ngay còn chữ hiện dần. | Đổi thứ tự; gắn số ①–④ và tô sáng từng phần của hình theo lượt bấm. |
| L01-7-02 | Bảng phương pháp và giới hạn | Thiếu kết quả "cận của lợi tức", là kết quả mang giới hạn chính; giới hạn "mô hình sai" và giả thiết "biểu diễn được trên trạng thái" vắng. | Dùng bảng đề xuất ở trên. |
| L01-7-02 | Bảng phương pháp và giới hạn | Tên cột lệch `Công thức`; 5 ký hiệu nội dòng, vượt trần 4. | Đổi tên cột; viết dòng tất định thành "π(a\|s) chỉ nhận 0 hoặc 1". |
| L01-7-01, L01-7-02 | Liên kết ví dụ–toán | S_t, L, S_t = s chưa có nhãn; ô giá trị thiếu "dưới π"; ô tất định thiếu vế 0. | Thêm nhãn ≤ 5 âm tiết; bổ sung vế 0. |
| L01-7-02 | Cân bằng trực giác–chứng minh | Chỉ lợi tức có trực giác trên trang (cây). Truy hồi, cận và xếp chính sách không có một dòng lý do hay phi ví dụ khi bỏ giả thiết. | Cột giả thiết ghi hệ quả khi bỏ ("sai thì chọn sai"); mỗi câu hỏi ở L01-7-03 kiểm việc bỏ một giả thiết. |
| L01-7-03 | Câu hỏi tự kiểm tra | Câu 1 thiếu dữ kiện; câu 3 mơ hồ; câu 2 và 3 lặp câu đã hỏi; bỏ trống phần thưởng–nhãn và đặt sai–gặp khó. | Sửa lời câu 1 và câu 3; thay câu 2 bằng câu vận dụng trên robot. |
| L01-7-04, L01-7-05 | Mạch dẫn dắt (nhỏ) | Ký hiệu bài tập không thống nhất; thiếu Tesauro (1995). | Tách cột; bổ sung tài liệu. |

---

## Câu hỏi cho tác giả

1. **Cột "Giới hạn":** tiêu chí "Bảng phương pháp và giới hạn" đòi cột này, nhưng luật học phần cố định bảng ba cột `Kết quả | Giả thiết không được bỏ | Công thức` cho bài khái niệm. Theo luật, báo cáo không trừ điểm vì thiếu cột. Tác giả có muốn mỗi giả thiết ở cột thứ hai kèm hệ quả khi bị bỏ, như một cách nêu giới hạn không cần thêm cột?
2. **Nối điều kiện với các phần của học phần:** mặt trang được nêu giới hạn nhưng không được nêu tên hay số hiệu bài sau. L01-7-01 có được nối mỗi điều kiện với nhãn hệ quả H1–H7, hoặc tên "phần" của học phần như ở L01-6-09? Nếu được, đây là cách rẻ nhất để có tiêu chí "từ khái niệm đến bài toán con" ngay trong Tổng kết.
3. **Ví dụ trên L01-7-01:** cây trên trang có giữ ví dụ chung (bàn cờ) không? TB32 yêu cầu Tổng kết định tính; báo cáo đề xuất bỏ số "0" nhưng vẫn giữ hình bàn cờ.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần lợi tức và điều kiện, nhưng L01-7-01 không nhắc lại câu hỏi trung tâm, còn lý do "lượt bị chặn" chỉ có ở L01-7-05. |
| Trả lời câu hỏi trung tâm | 8 | Mốc 8: có các thành phần và hai điều kiện, nhưng chưa có dòng kết luận tường minh, thiếu hai dạng thất bại, còn số của ví dụ trên cây. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: mỗi trang đẩy thêm một bước, nhưng lý do của gạch đầu dòng 4 bị tách ra trang tài liệu tham khảo và trình tự trong L01-7-01 bị đảo. |
| Bảng phương pháp và giới hạn | 7,5 | Giữa mốc 7 và 8: bảng đủ ba cột theo luật, nhưng thiếu kết quả "cận của lợi tức" mang giới hạn chính, thiếu giới hạn "mô hình sai" và giả thiết "biểu diễn được trên trạng thái". |
| Liên kết ví dụ–toán | 8 | Mốc 8: mã màu nối được hầu hết ký hiệu với sơ đồ, còn S_t, L, S_t = s và vế 0 của chính sách tất định chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: lợi tức có trực giác (cây hai nhánh), nhưng hệ thức truy hồi, cận và xếp chính sách không có dòng lý do hay phi ví dụ. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu khái niệm và một câu vận dụng mới, mỗi câu kiểm một giả thiết, nhưng câu 1 thiếu dữ kiện, câu 3 mơ hồ, câu 2 và 3 lặp câu đã hỏi. |
