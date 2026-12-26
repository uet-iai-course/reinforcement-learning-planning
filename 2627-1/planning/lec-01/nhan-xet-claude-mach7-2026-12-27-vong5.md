# Nhận xét của Claude CLI (thay Codex): mạch 7 "Tổng kết", Bài 01 (2026-12-27)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `d757d5e`; 6 trang (L01-7-00, L01-7-01, L01-7-02, L01-7-03, L01-7-04, L01-7-05).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach7-2026-12-27-vong4.md`.
- Điểm: Ý đồ của mạch 9,0; Trả lời câu hỏi trung tâm 9,0; Mạch dẫn dắt 9,0; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 7) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/7

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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
# Nhận xét bản sau chỉnh sửa: Bài 01, mạch 7 "Tổng kết"

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Các mạch trước đã dựng từng phần riêng: ai chọn và ai phản hồi, phần thưởng từng bước và lợi tức cả lượt, chính sách, giá trị, mô hình, rồi giả thuyết phần thưởng. Mạch này gom các phần đó để trả lời câu hỏi ở L01-1-07: bài toán Học tăng cường được mô tả bằng những thành phần nào. Nó cũng nêu khi nào việc "chọn chính sách tối đa hóa lợi tức kỳ vọng" là đúng mục tiêu: phần thưởng phải xếp các chính sách đúng mục tiêu, độ dài lượt và độ lớn thưởng phải bị chặn. Mạch đi từ sơ đồ vòng tương tác có câu kết luận (L01-7-01), qua bảng kết quả kèm giả thiết không được bỏ (L01-7-02), câu hỏi tự kiểm tra (L01-7-03), tới bài tập và tài liệu (L01-7-04, L01-7-05).

### 2. Các khái niệm (bài không có thuật toán)

- **Vòng tương tác** (L01-7-01, cụm ①). Tác tử chọn hành động $A_t$. Môi trường giữ trạng thái $S_t$ và trả về quan sát $O_{t+1}$ cùng phần thưởng $R_{t+1}$. Trạng thái nằm trong khối môi trường còn quan sát là mũi tên đi ra, nên em thấy hai thứ này khác nhau. Phần thưởng "đánh giá hành động". Phi ví dụ là câu 2 ở L01-7-03: câu "nên sang phải" chỉ ra hành động cần chọn, nên là nhãn. Kể lại được.
- **Lợi tức và cách tính ngược** (L01-7-01 cụm ②, L01-7-02 hàng 1). Lợi tức là các phần thưởng cộng theo thời gian. Hai nhánh từ $p$ có ô thưởng đầu giống nhau nhưng lợi tức khác nhau, nên chỉ nhìn phần thưởng bước đầu thì chưa đủ. Tính ngược đòi hỏi lượt kết thúc. Kể lại được.
- **Giá trị** (L01-7-01 cụm ②, L01-7-02 hàng 4). Ngoặc lục lam gom lợi tức của các diễn biến từ $p$; dấu "…" cho biết còn nhiều diễn biến khác. Ngoặc ghi "trung bình theo xác suất" và nối lên ô "giá trị dưới π". Giá trị đổi khi chính sách hoặc luật đổi, đó là câu 1 ở L01-7-03. Kể lại được. Chỗ phải đoán nhẹ: xác suất đến từ cả cách X chọn lẫn cách O đáp; ý này nằm ở hàng "chính sách, luật cố định" của trang sau chứ không nằm trên hình.
- **Chính sách** (L01-7-01 cụm ③, L01-7-02 hàng 3). Chính sách chọn hành động. Hai vòng lồng nhau cho thấy chính sách tất định là trường hợp con của chính sách ngẫu nhiên. Hàng bảng ghi "mỗi trạng thái một hành động". Kể lại được.
- **Mô hình và lập kế hoạch** (L01-7-01, L01-7-02 hàng 5). Có mô hình thì lập kế hoạch; mô hình bỏ sót nhánh thì có thể chọn sai; không có mô hình thì học từ tương tác. Lập kế hoạch cho kết quả đúng khi mô hình đúng, và nó tính "kỳ vọng lợi tức theo mô hình". Kể lại được; chỗ mơ hồ của vòng trước ("kỳ vọng của cái gì") đã hết.
- **Cận lợi tức** (L01-7-01 cụm ④, L01-7-02 hàng 2). Mỗi thưởng có độ lớn không quá $R_{\max}$ và có $T\le L$ chuyển, nên tổng bị chặn. Lượt có thể vô hạn thì phải định nghĩa lại lợi tức. Kể lại được.
- **Xếp chính sách, đặt sai và gặp khó** (L01-7-01 mục 3, cụm ③ dưới, kết luận; L01-7-02 hàng 6; L01-7-03 câu 3). Lợi tức kỳ vọng từ đầu lượt phải xếp các chính sách đúng mục tiêu; khi ấy chọn chính sách lớn nhất. Trong phạm vi "giữ nguyên trạng thái", đặt sai thì đổi thưởng là đủ, gặp khó thì đổi thưởng chưa đủ. Kể lại được. Chỗ phải đoán nhẹ: số ③ xuất hiện hai lần, và cụm dưới không nói nó là "các cách xếp sai", nên em phải tự ghép với mục 3.

### 3. Các công thức chính

- **(1)** $G_t=R_{t+1}+G_{t+1},\ G_T=0$ (L01-7-02). Dòng chú thích "(a) ngay sau · (b) còn lại" đã bị bỏ, nên em đọc nghĩa qua màu. $R_{t+1}$ màu gạch, giống các ô thưởng ở L01-7-01. $G_t$ và $G_{t+1}$ màu xanh, giống "lợi tức $G_0$". Vậy lợi tức từ $t$ bằng thưởng ngay sau cộng lợi tức từ bước sau. $G_T=0$ nghĩa là hết lượt thì không còn thưởng. Ý này phải ghép từ ô cuối $R_T$ và mốc "$T\le L$" ở L01-7-01 với giả thiết "lượt kết thúc", vì công thức không có chú thích nào. Rút ra được, nhưng phải đoán nhiều hơn vòng trước.
- **Cận** $|G_t|\le L\,R_{\max}$. $L$ là số chuyển tối đa, $R_{\max}$ là độ lớn tối đa của một thưởng; cả hai có nhãn ở cụm ④. Kể lại được.
- **Tất định** $\pi(a\mid s)\in\{0,1\}$. Đây là xác suất chọn $a$ ở $s$, chỉ nhận 0 hoặc 1. Kết hợp với "mỗi trạng thái một hành động" thì kể lại được.
- **(2)** $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$. $v_\pi$ màu lục lam, cùng màu ô "giá trị dưới π". $\mathbb E_\pi$ là "trung bình theo xác suất". $G_t$ là lợi tức của một diễn biến. $S_t=s$ là trạng thái xuất phát. Hình dùng $G_0$ và $p$, nên em ghép với $t=0$, $s=p$. Kể lại được.
- **Mục tiêu** $\max_\pi\mathbb E_\pi[G_0]$. Đây là lợi tức kỳ vọng từ đầu lượt, lấy lớn nhất theo chính sách; câu kết luận nói đúng ý này. Kể lại được.
- **$v_{\pi_w}(p)$** (L01-7-03). Em phải nhớ $\pi_w$ từ mạch 4: ở $p$, X chọn đều bốn ô. Chấp nhận được với một trang tự kiểm tra.

Không có chỗ nào mà mặt trang hoàn toàn không đủ để kể lại. Chỗ phải đoán rõ nhất bây giờ là phần chú thích của (1) ở L01-7-02.

---

## Đối chiếu với nhận xét lần trước

Lần này chỉ L01-7-02 thay đổi. Mọi trang khác giống hệt vòng trước.

| # | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| A | L01-7-01: thêm "cây lớn: ước lượng" dưới ngoặc trung bình | **Chưa làm** | Hàng giá trị vẫn là hàng duy nhất chưa có giới hạn trên mặt trang. |
| B | Đổi "giữ nguyên trạng thái" thành "xếp sai, giữ trạng thái" | **Chưa làm** | Số ③ vẫn dùng hai lần mà không nói cụm dưới là cái gì. |
| C | Ghi "giá trị $v_\pi$" trong ô | **Chưa làm** | Có màu lục lam nối sang (2) nên chỉ là tinh chỉnh. |
| D | Bỏ số của ví dụ khỏi cây (TB32) | **Chưa làm** | Vẫn còn ô 0, 1 và nhãn "$G_0=1$", "$G_0=0$". |
| E | Rút nhãn "bỏ sót nhánh: có thể chọn sai" để vừa trần | **Chưa làm** | Theo đếm của tôi, trang vẫn khoảng 62 âm tiết, trên trần 60. |
| G-i | (1): đưa chú thích vào ngoặc dưới, chú thích $G_T=0$ | **Làm một nửa, chưa đạt** | Dòng "(a), (b)" đã bị bỏ nhưng không có ngoặc dưới thay vào. Kết quả: trang gọn hơn, nhưng (1) không còn chú thích nào, kể cả cho $G_T=0$. |
| G-ii | Đổi tên cột thành "Giả thiết không được bỏ" | **Đã làm, tốt** | Đúng quyết định đã chốt. Tên cột nói rõ: bỏ giả thiết thì kết quả hỏng. |
| G-iii | "kỳ vọng lợi tức theo mô hình" | **Đã làm, tốt** | Hết chỗ mơ hồ. |
| H | Vạch cam ở hàng "xếp chính sách" | **Chưa làm** | Vẫn không có đối ứng màu ở L01-7-01. |
| — | L01-7-03 (tùy chọn) | Giữ nguyên | Trang đã chạm trần (khoảng 60), nên giữ nguyên là hợp lý. |
| — | L01-7-04: dấu "—" ở ô trống; chuyển $p''$ sang hàng 6 | **Chưa làm** | |
| — | L01-7-05: tên công trình của Skalse, Abel; nhãn cho dòng cam | **Chưa làm** | |

**Tóm lại:** vòng này chỉ sửa bảng L01-7-02. Hai trong ba ý của gói G đạt tốt. Ý thứ nhất bị làm ngược hướng: chú thích bị xóa thay vì được chuyển vào ngoặc dưới. Các đề xuất cho hình L01-7-01 (A, B, D, E), gồm cả phần mật độ đang vượt trần, vẫn còn nguyên.

---

## Những điểm còn cần sửa

### L01-7-01: Các thành phần mô tả bài toán

**1. Mật độ vượt trần (luật cố định; phải sửa).** Cột chữ khoảng 55 âm tiết: bốn mục là 11, 8, 11, 11 và kết luận 14. Nhãn "bỏ sót nhánh: có thể chọn sai" có 7 âm tiết nên tính đủ. Tổng khoảng 62, trên trần 60 của trang "Tổng kết: …". Các nhãn khác đều ≤ 5 âm tiết ("trung bình theo xác suất" có 5). Cách sửa: rút nhãn này thành **"bỏ sót: có thể sai"** (5 âm tiết, không tính), tổng còn khoảng 55. Ý "mô hình sai có thể gây chọn sai" vẫn giữ nguyên. Cần chạy `deck_lint.py` để xác nhận.

**2. Giới hạn cho hàng giá trị** (Bảng phương pháp và giới hạn). Mặt trang đã nêu giới hạn cho cận ("lượt có thể vô hạn → định lại lợi tức"), lập kế hoạch ("bỏ sót"), học không mô hình và xếp chính sách (đặt sai, gặp khó). Riêng phép lấy trung bình chưa có giới hạn nào. Đề nghị thêm ngay dưới "trung bình theo xác suất" một dòng phụ màu nhạt hơn, **"cây lớn: ước lượng"** (4 âm tiết, không tính). Dòng này gợi lại kết luận của L01-4-07 và giải thích cho sinh viên vì sao nhánh "không → học từ tương tác" cần thiết. Làm sửa 1 trước rồi mới làm sửa này, nên tổng vẫn dưới trần.

**3. Cho cụm ③ dưới biết nó là thất bại của cái gì** (Mạch dẫn dắt). Đổi nhãn "giữ nguyên trạng thái" thành **"xếp sai, giữ trạng thái"** (5 âm tiết). Khi đó sinh viên đọc mục 3 ("phải xếp chính sách đúng mục tiêu"), nhìn xuống ③ và thấy ngay hai cách xếp sai. Có thể thêm: tô viền trái của mục 3 và nhãn ③ dưới cùng màu cam với vạch ở hàng "xếp chính sách" của L01-7-02. Việc này nối ba chỗ bằng một màu và giải quyết luôn điểm H.

**4. Bỏ số của ví dụ khỏi cây** (Trả lời câu hỏi trung tâm, theo TB32). Để hai ô thưởng đầu trống, cùng màu, bao chung bằng một đường nét đứt ghi **"cùng thưởng"**, giống cách bao ở L01-3-04. Ô thưởng thứ hai của nhánh trên ghi "+", và hai nhãn cuối nhánh đổi thành **"$G_0$ cao"** và **"$G_0$ thấp"**. Ý "cùng thưởng đầu, lợi tức khác" vẫn giữ nguyên, và trang trở về đúng tính định tính.

**5. (Tinh chỉnh) "giá trị $v_\pi$"** trong ô lục lam, thay cho "giá trị dưới π". Số ký hiệu không đổi, và sinh viên thấy ngay ô này là vế trái của (2).

### L01-7-02: Bảng kết quả

**6. Trả chú thích cho (1) bằng ngoặc dưới** (Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh). Chữ trong công thức hiển thị không tính âm tiết, nên chú thích không tốn gì:

$$(1)\quad G_t=\underbrace{R_{t+1}}_{\text{thưởng ngay sau}}+\underbrace{G_{t+1}}_{\text{phần còn lại}},\qquad \underbrace{G_T=0}_{\text{hết lượt}}$$

Nhãn "hết lượt" dưới $G_T=0$ cho sinh viên điểm xuất phát của phép tính ngược. Nhãn này cũng nối thẳng với giả thiết "lượt kết thúc" ở cùng hàng. Hiện sinh viên phải ghép điểm xuất phát từ hai trang.

**7. Kiểm mật độ.** Nếu tính cả hàng tiêu đề, bảng khoảng 61 âm tiết, sát trần 60. Nếu `deck_lint.py` báo vượt, đổi ô Kết quả "chính sách tất định" thành **"tất định"** (bớt 2). Cột Công thức với $\pi(a\mid s)\in\{0,1\}$ đã đủ ngữ cảnh.

### L01-7-03: Câu hỏi tự kiểm tra

Đạt. Ba câu kiểm ba thứ khác nhau:
- câu 1 kiểm giả thiết "luật cố định" của giá trị: đáp án đúng, $v_{\pi_w}(p)$ giảm từ $\tfrac23$ xuống $\tfrac14$;
- câu 2 phân biệt thưởng với nhãn;
- câu 3 kiểm đặt sai: đáp án đúng theo L01-6-04.

Chỉ có một góp ý trình bày, không đổi số âm tiết. Hộp "Câu hỏi:" hiện chỉ chứa "nêu lý do.", còn ba câu nằm ngoài hộp. Hộp gần như trống mà mắt vẫn bị hút vào đó. Nên đưa danh sách ba câu vào trong hộp. Lời giải (1) "không chặn, O thắng" hơi cụt. Nếu sau khi chạy lint còn chỗ, ghi "ba nước không chặn ô 9: O thắng".

### L01-7-04: Bài tập về nhà

- Ghi "—" ở các ô trống của cột "Tệp bài tập" để phân biệt với ô bị bỏ sót.
- "thế cờ $p''$" là bài tổng hợp ở cuối mạch 6 (L01-6-12) nhưng đang nằm ở hàng 4. Nên chuyển sang hàng 6 hoặc tách thành dòng "Tổng hợp".

### L01-7-05: Tài liệu tham khảo

- Thêm tên công trình cho Skalse và cộng sự (2022) và Abel và cộng sự (2021), *On the Expressivity of Markov Reward*, giống cách đã ghi cho Bowling.
- Dòng cam "Lượt có thể vô hạn: cần định nghĩa lại lợi tức." đứng sau danh mục mà không có nhãn, nên dễ bị đọc như một mục tài liệu. Nên thêm nhãn **"Lưu ý:"**. Một cách khác: bỏ dòng này, vì cụm ④ của L01-7-01 đã nói đúng ý đó.

---

## Thứ tự ưu tiên

1. **L01-7-01:** rút nhãn mô hình để về dưới trần (sửa 1), rồi thêm "cây lớn: ước lượng" (sửa 2).
2. **L01-7-02:** ngoặc dưới cho (1), có "hết lượt" dưới $G_T=0$ (sửa 6).
3. **L01-7-01:** nhãn "xếp sai, giữ trạng thái" và nối màu cam qua ba chỗ (sửa 3); bỏ số ví dụ khỏi cây (sửa 4).
4. **L01-7-03, L01-7-04, L01-7-05:** đưa câu hỏi vào hộp; dấu "—", chuyển $p''$; tên công trình, nhãn "Lưu ý:".

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định.

Câu hỏi về dữ kiện từ lần trước vẫn còn mở, không tính vào điểm. Ở L01-7-04, các bài tập của mạch 2, 3 và 5 (nhận dạng tín hiệu, dãy có ghế, Atari) nằm ở cột "Ghi chú bài giảng", còn cột "Tệp bài tập" của ba hàng đó trống. Theo NT-RL-14, trang "Bài tập: …" nêu đề một bài của tệp bài tập. Tệp bài tập thật sự chưa có ba bài này, hay bảng đang xếp nhầm cột?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: từ L01-7-00 và L01-7-01, sinh viên kể lại được mạch gom những gì và vì sao cần điều kiện cho lợi tức kỳ vọng; còn lại chỉ là tinh chỉnh (số ③ trùng, mật độ). |
| Trả lời câu hỏi trung tâm | 9 | Mốc 9: L01-7-01 nêu đủ thành phần và kết luận định tính kèm hai điều kiện; số của ví dụ trên cây là chỗ duy nhất còn lệch TB32, chỉ nằm ở hình minh họa. |
| Mạch dẫn dắt | 9 | Mốc 9: sáu trang đúng thứ tự, không thừa, các lớp hình đi theo mục 1→4; còn tinh chỉnh ở số ③ chưa có nhãn và dòng cam không nhãn ở L01-7-05. |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: tên cột đã đúng, bảng đủ sáu hàng, nhưng hàng giá trị vẫn chưa có giới hạn mở sang bài toán con ("cây lớn: ước lượng"). |
| Liên kết ví dụ–toán | 9 | Mốc 9: mọi ký hiệu ở L01-7-02 có nghĩa nhờ màu và nhãn ở L01-7-01; việc bỏ chú thích của (1) làm $G_T=0$ phải ghép hai trang, ngoặc dưới sửa được mà không tốn âm tiết. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: tính ngược, cận, tất định là trường hợp con, giá trị, lập kế hoạch và xếp chính sách đều có trực giác trên hình và lý do trên bảng hoặc câu hỏi. |
| Câu hỏi tự kiểm tra | 9 | Mốc 9: L01-7-03 có một câu phân biệt (thưởng hay nhãn) và hai câu vận dụng sang điều kiện mới, mỗi câu kiểm một giả thiết; ba đáp án đúng. |
