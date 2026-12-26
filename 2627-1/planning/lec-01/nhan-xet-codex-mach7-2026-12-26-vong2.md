# Nhận xét của Codex: mạch 7 "Tổng kết", Bài 01 (2026-12-27)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `2645f0d` cộng thay đổi chưa commit; 6 trang (L01-7-00, L01-7-01, L01-7-02, L01-7-03, L01-7-04, L01-7-05).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach7-2026-12-26-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,43).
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
# Nhận xét sau chỉnh sửa — Bài 01, mạch 7 “Tổng kết”

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Em cần biết một bài toán Học tăng cường được mô tả bằng những thành phần nào và khi nào có thể dùng lợi tức kỳ vọng để đánh giá cách hành động. Hai ván cờ có thể nhận phần thưởng đầu giống nhau nhưng kết thúc khác nhau, nên chỉ nhìn phần thưởng trước mắt là chưa đủ. Phần này đi từ vòng tương tác đến các đại lượng dùng để đánh giá, các điều kiện áp dụng, rồi kiểm tra xem em có nhận ra trường hợp những điều kiện ấy thay đổi hay không.

### 2. Các khái niệm và cách sử dụng

Bài này chưa có thuật toán. Em kể lại theo sơ đồ ở L01-7-01 và sáu kết quả ở L01-7-02.

**Vòng tương tác — L01-7-01**

Tác tử nhận quan sát, chọn hành động theo chính sách. Môi trường phản hồi bằng phần thưởng và quan sát mới. Quá trình tiếp diễn cho đến khi hết lượt.

Trong ví dụ cờ, X là tác tử, còn bàn cờ, luật chơi và O thuộc môi trường. O có chọn nước nhưng X không điều khiển được O. Điều này em đã học ở mạch 2.

Phần thưởng đánh giá hành động vừa chọn. Lời chỉ dẫn robot nên sang phải là nhãn vì nó chỉ hành động cần chọn, như câu hỏi ở L01-7-03.

**Lợi tức và hệ thức truy hồi — L01-7-01, L01-7-02**

Em cộng các phần thưởng từ thời điểm đang xét đến hết lượt. Nhờ vậy, em phân biệt được hai ván cùng phần thưởng đầu nhưng một ván thắng, một ván thua.

Khi ván đã kết thúc, em có thể bắt đầu từ cuối ván, nơi không còn phần thưởng nào, rồi lần lượt cộng ngược từng phần thưởng. Mỗi lần cộng cho biết lợi tức tại một thời điểm sớm hơn.

Cách tính ngược này em nhớ từ L01-3-07. Riêng chiều tính từ cuối về đầu và lý do chọn chiều ấy **không rút ra được từ trang chiếu L01-7-02** bằng lời hoặc hình.

**Cận của lợi tức — L01-7-02**

Nếu biết một lượt dài tối đa bao nhiêu chuyển và mỗi phần thưởng lớn đến mức nào, em có thể giới hạn độ lớn của tổng phần thưởng. Điều này giúp em biết đại lượng đang dùng để đánh giá có được bảo đảm hữu hạn hay không.

Trang cho biết giới hạn số chuyển. Giả thiết về độ lớn từng phần thưởng **không rút ra được từ trang chiếu L01-7-02**, phải nhớ L01-3-02.

**Chính sách tất định — L01-7-02**

Chính sách cho biết tác tử chọn hành động như thế nào. Với chính sách tất định, ở mỗi trạng thái chỉ có một hành động được chọn chắc chắn, các hành động khác không được chọn.

Em nhớ từ L01-4-04 rằng một chính sách có thể chọn chắc chắn ở một thế cờ nhưng vẫn ngẫu nhiên ở thế cờ khác. Vì vậy, nhìn cách chọn ở một thế cờ chưa đủ để kết luận toàn bộ chính sách tất định.

Quan hệ tất định là trường hợp con của ngẫu nhiên có thể suy ra nếu nhớ định nghĩa phân phối ở mạch 4. Riêng hình ảnh hoặc lời giải thích quan hệ này **không rút ra được từ trang chiếu L01-7-02**.

**Hàm giá trị — L01-7-01, L01-7-02**

Em chọn một trạng thái xuất phát, giữ nguyên chính sách và luật môi trường, xét các diễn biến có thể xảy ra rồi lấy trung bình lợi tức theo xác suất của chúng. Kết quả cho biết trạng thái ấy tốt đến đâu khi chơi theo chính sách đã chọn.

Lợi tức là kết quả của một lượt. Giá trị cho biết trung bình em có thể mong đợi gì qua các diễn biến khác nhau. Một phần thưởng vừa nhận không đủ để gọi là giá trị.

**Mô hình và lập kế hoạch — L01-7-01, L01-7-02**

Mô hình dự báo phản hồi ở bước tiếp theo. Để lập kế hoạch, em xét trước từng nước, dự báo các cách O đáp lại, tính kết quả trung bình rồi so sánh các nước.

Khác với việc đánh giá từ những ván đã chơi, cách này có thể so sánh các nước trước khi thực sự đánh. Nếu mô hình bỏ sót một cách O có thể thắng, em có thể đánh giá quá cao một nước.

Ý cuối em nhớ từ L01-4-12. Cụ thể mô hình sai làm lựa chọn sai như thế nào **không rút ra được từ trang chiếu L01-7-01 và L01-7-02**.

**Xếp chính sách và giả thuyết phần thưởng — L01-7-01, L01-7-02**

Em so sánh lợi tức kỳ vọng từ đầu lượt của các chính sách. Nếu cách cho thưởng làm các chính sách được xếp đúng như mục tiêu ban đầu, em có thể chọn chính sách có lợi tức kỳ vọng lớn nhất.

Nếu chỉ muốn thắng nhiều nhất mà lại phạt cả việc thua, em có thể chọn cách chơi an toàn hơn nhưng ít thắng hơn. Đây là ví dụ ở L01-7-03.

Em thấy hai thẻ “đặt sai” và “gặp khó”, nhưng tiêu chuẩn phân biệt hai trường hợp và cách khắc phục từng trường hợp **không rút ra được từ trang chiếu L01-7-01**. Em phải nhớ L01-6-05 và L01-6-06.

Tương tự, em thấy “bỏ chặn: H1”, nhưng việc cần làm khi bỏ giới hạn độ dài lượt **không rút ra được từ trang chiếu L01-7-01** nếu không nhớ bảng hệ quả ở L01-6-09.

### 3. Các công thức chính

#### L01-7-01 — Dãy phần thưởng và giới hạn độ dài

\[
R_1,R_2,\ldots,R_T,\qquad T\le L.
\]

- \(R_1\) là phần thưởng đầu tiên, \(R_T\) là phần thưởng cuối cùng.
- \(T\) cho biết lượt thực tế kết thúc ở đâu.
- \(L\) là số chuyển tối đa mà bài toán cho phép.
- Ngoặc \(G_0\) gom toàn bộ dãy, biểu diễn lợi tức từ đầu lượt.

Em đọc được trực tiếp ý nghĩa của \(L\) và phạm vi cộng của \(G_0\) từ hình.

#### L01-7-02 — Hệ thức truy hồi

\[
G_t=R_{t+1}+G_{t+1},\qquad G_T=0.
\]

- \(G_t\) là lợi tức tính từ thời điểm đang xét.
- \(R_{t+1}\) là phần thưởng nhận ngay sau hành động hiện tại.
- \(G_{t+1}\) là tổng phần thưởng còn lại sau đó.
- \(G_T=0\) vì đến cuối lượt không còn phần thưởng tương lai.

Biết phần còn lại thì chỉ cần cộng thêm phần thưởng ngay sau hành động hiện tại. Hình ở L01-7-01 mới có ngoặc cho cả lượt, chưa có ngoặc cho phần còn lại.

#### L01-7-02 — Cận lợi tức

\[
|G_t|\le L R_{\max}.
\]

Vế trái là độ lớn của lợi tức. Vế phải lấy số chuyển tối đa nhân với độ lớn tối đa của mỗi phần thưởng, cho biết lợi tức lớn đến đâu trong trường hợp cực hạn.

Ý nghĩa chính xác của \(R_{\max}\) là cận của **độ lớn** phần thưởng, kể cả phần thưởng âm, **không rút ra được từ trang chiếu L01-7-02** nếu chỉ nhìn hàng này.

#### L01-7-02 — Chính sách tất định

\[
\pi(a\mid s)\in\{0,1\}.
\]

\(s\) là trạng thái, \(a\) là hành động và \(\pi(a\mid s)\) là xác suất chọn hành động đó tại trạng thái ấy. Một hành động nhận xác suất 1, các hành động khác nhận xác suất 0. Dòng “một hành động mỗi trạng thái” giúp em hiểu ý nghĩa của hai giá trị này.

#### L01-7-02 — Hàm giá trị

\[
v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s].
\]

- \(S_t=s\) nghĩa là chỉ xét những diễn biến đang ở trạng thái \(s\) tại thời điểm \(t\).
- \(G_t\) là lợi tức từ đó về sau.
- \(\mathbb E_\pi\) lấy trung bình theo xác suất khi tác tử dùng chính sách \(\pi\), với luật môi trường cố định.
- \(v_\pi(s)\) là kết quả để đánh giá trạng thái dưới chính sách đó.

Nhãn \(S_t\) và “giá trị dưới \(\pi\)” ở L01-7-01 giúp em nối công thức với sơ đồ. Cách hiểu điều kiện sau dấu gạch đứng em đã học ở L01-4-06.

#### L01-7-02 — Mục tiêu tối ưu

\[
\max_\pi\mathbb E_\pi[G_0].
\]

Em lấy lợi tức từ đầu lượt, tính trung bình cho từng chính sách, sau đó tìm mức trung bình lớn nhất. Việc chọn theo tiêu chuẩn này chỉ thực hiện đúng mục tiêu ban đầu nếu phần thưởng biểu diễn đúng mục tiêu đó.

#### L01-7-03 — Giá trị khi O đổi cách chơi

\[
v_{\pi_w}(p)=\frac14.
\]

Em hiểu đây là giá trị của thế cờ \(p\) khi X giữ chính sách \(\pi_w\) và O sử dụng quy tắc mới. Muốn giải thích kết quả, em phải nhớ thế cờ và các nhánh đã học ở L01-4-04, L01-4-09.

Vì sao chỉ còn một nước đầu dẫn đến thắng **không rút ra được từ trang chiếu L01-7-03**. Dòng “mô hình đổi” chưa giải thích được điều đó.

---

## Đánh giá chung sau chỉnh sửa

**Bản mới tiến bộ rõ nhất ở L01-7-01 và L01-7-02.** Sinh viên đã có một câu kết luận để mang về, có sơ đồ với các ký hiệu quan trọng được gọi tên và có bảng bao quát các kết quả chính của bài.

Điểm còn yếu tập trung ở việc giải thích **vì sao phải giữ từng giả thiết**. Một số chỗ đã bổ sung đúng từ khóa theo góp ý trước, nhưng sinh viên vẫn phải nhớ lời giải thích ở mạch khác mới sử dụng được từ khóa đó.

Tôi chấm theo sáu ảnh hiện tại, đối chiếu với `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Trang web không truy cập được trong phiên này. Các nhận xét về lượt bấm dựa trên đánh dấu trong `mach.md` và trạng thái cuối của ảnh.

Bài hiện có 66 trang trước Tổng kết và 6 trang Tổng kết, vừa đủ **72 trang**. Các đề xuất dưới đây đều sửa tại chỗ.

## Đối chiếu từng đề xuất của lần nhận xét trước

### L01-7-00 — Trang tiêu đề mạch

**Giữ nguyên tốt.**

Bốn cụm từ khóa phản ánh đúng nội dung cần nhớ. Cụm cuối về điều kiện biểu diễn mục tiêu nối được với nội dung đã công bố ở L01-1-05.

Không cần thêm câu dẫn, luận điểm hay câu hỏi vào trang này.

### L01-7-01 — Các thành phần mô tả bài toán

**Đã thực hiện tốt**

- Đã có dòng **“Kết luận:”** riêng ở lượt bấm thứ năm. Đây là sửa đổi có giá trị nhất.
- Đã đưa vòng tương tác lên trước lý do cần lợi tức.
- Đã thêm các dấu ①–④ để nối chữ với hình.
- Đã bổ sung “giá trị dưới \(\pi\)”, “\(S_t\): trạng thái” và “\(L\): số chuyển tối đa”.
- Đã bỏ hai số 0 của ví dụ trên cây, dùng hai ô cùng màu thể hiện cùng phần thưởng đầu. Cách này phù hợp với TB32.
- Đã đưa lý do giới hạn độ dài lượt lên trang kết luận.

**Đã thực hiện một phần**

- Hai thẻ “đặt sai”, “gặp khó” đã xuất hiện, nhưng chưa cho biết chúng khác nhau ở đâu.
- Cây hai nhánh đã thể hiện kết quả khác nhau, nhưng chưa gắn trực tiếp hai kết quả với lợi tức cao và thấp như đề xuất trước.
- Sơ đồ và chữ đã có số đối chiếu. `mach.md` cho biết các lớp hình và các lượt bấm của chữ, nhưng chưa đủ để xác nhận chính xác từng lần tô sáng có đồng bộ với chữ hay không.
- Phần kết luận đã nêu lợi tức kỳ vọng, còn động từ **tối đa hóa** phải tìm ở trang sau.

**Cần sửa thêm**

#### 1. Kết luận nên tự trả lời đầy đủ câu hỏi mở bài

*L01-7-01 — Ý đồ của mạch; Trả lời câu hỏi trung tâm.*

Câu hỏi ở L01-1-07 là “Bài toán của Học tăng cường được mô tả bằng những thành phần nào?”

Dòng kết hiện tại nêu tác tử, môi trường và phần thưởng. Hành động được thể hiện trên hình và chính sách nằm ở dòng đầu, nhưng khi chỉ đọc câu kết, sinh viên dễ bỏ sót vai trò của hành động. Điều này cũng chưa khớp hoàn toàn với cách mô tả ứng dụng bằng bốn thành phần ở L01-5-01.

Ngoài ra, “mục tiêu là lợi tức kỳ vọng” chưa chỉ rõ cần làm gì với đại lượng ấy.

**Đề nghị thay toàn bộ phần chữ bên phải bằng bốn ý và một câu kết**, giữ nguyên năm lượt bấm.

1. Tác tử chọn hành động. Môi trường trả quan sát và phần thưởng.
2. Cùng thưởng đầu, lợi tức vẫn khác.
3. Chọn thưởng sao cho lợi tức kỳ vọng xếp chính sách đúng mục tiêu.
4. Chặn độ dài và độ lớn phần thưởng để chặn lợi tức.

**Kết luận:** Khi ấy, chọn chính sách tối đa hóa lợi tức kỳ vọng.

Phần chữ này khoảng 60 âm tiết theo cách đếm của đề bài. Chính sách vẫn được giải thích trong ô hình. Hai điều kiện về mục tiêu và tính hữu hạn cũng đã tách biệt.

#### 2. Hai thẻ thất bại cần mang thông tin phân biệt

*L01-7-01 — Trả lời câu hỏi trung tâm; Cân bằng trực giác–chứng minh.*

Hiện hai thẻ nhỏ cùng màu xám nằm giữa hai khối. Em có thể nhớ tên hai trường hợp nhưng chưa biết khi nào đổi phần thưởng là đủ.

**Đề nghị sửa hình**

- Chuyển hai thẻ tới cạnh dấu ③, xếp thành hai nhánh xuất phát từ cùng một điểm.
- Nhánh “đặt sai” có mũi tên tới “đổi thưởng là đủ”.
- Nhánh “gặp khó” có mũi tên tới “giữ trạng thái” rồi “không thưởng nào đủ”.
- Dùng viền khác nhau để phân biệt hai nhánh, giữ nguyên màu cam cho phần thưởng.

Các nhãn đều ngắn. Hình giúp sinh viên nhớ phép thử quan trọng của L01-6-05 và L01-6-06 mà không phải đưa thêm một ví dụ.

#### 3. Làm rõ thời điểm nhận quan sát

*L01-7-01 — Liên kết ví dụ–toán.*

Mũi tên quan sát ghi \(O_t\), còn mũi tên phần thưởng ghi \(R_{t+1}\). Cả hai cùng hướng về tác tử. Nếu đọc theo câu “môi trường trả thưởng, quan sát”, sinh viên dễ nghĩ hai ký hiệu biểu diễn phản hồi cùng thời điểm.

Hình này có thể đọc đúng nếu hiểu \(O_t\) là quan sát trước khi chọn \(A_t\). Tuy nhiên, L01-2-04 đã có cách trình bày rõ hơn.

**Đề nghị** dùng lại cách hiện dần của L01-2-04. Trước khi chọn, hiện \(O_t\). Sau khi chọn \(A_t\), chuyển nhãn thành \(O_{t+1}\) đồng thời hiện \(R_{t+1}\). Không cần thêm chữ.

#### 4. Thay mã hệ quả bằng việc cần làm

*L01-7-01 — Mạch dẫn dắt; Ý đồ của mạch.*

“Bỏ chặn: H1” có ích cho người đã thuộc bảng L01-6-09, nhưng chưa giúp người mới học nhớ vấn đề phát sinh.

Ở cạnh dải phần thưởng, có thể thay bằng hai nhãn nối nhau:

**Lượt có thể vô hạn → Định lại lợi tức**

Ở ô mô hình có thể dùng lại hai nhánh ngắn đã học:

- Có mô hình → lập kế hoạch.
- Không có mô hình → học từ tương tác.

Đây là cách nối khái niệm với bài toán con mà không cần đưa tên bài sau lên trang.

### L01-7-02 — Bảng kết quả

**Đã thực hiện tốt**

- Đã bổ sung hàng cận lợi tức.
- Đã đổi tên cột cuối thành đúng “Công thức”.
- Đã viết đủ hai khả năng 0 và 1 của chính sách tất định.
- Đã gọi đúng tên “lập kế hoạch”.
- Đã có phép lấy lớn nhất trong hàng xếp chính sách.
- Đã giữ cấu trúc ba cột và hai công thức hiển thị.
- Sáu hàng lần lượt xuất hiện, công thức (1) và (2) hiện cùng hàng tương ứng. Cách tổ chức này tốt cho việc đọc bảng.

**Đã thực hiện một phần**

- Quan hệ giữa tất định và ngẫu nhiên mới được thể hiện qua xác suất, chưa được nhắc lại trực quan.
- Hàng lập kế hoạch còn thiếu hệ quả của mô hình sai.
- Hàng xếp chính sách vẫn chưa tách việc tồn tại một cách cho thưởng phù hợp với việc người thiết kế thực sự chọn đúng cách đó.
- Vạch cam ở hàng cuối vẫn chưa có ý nghĩa rõ ràng.

Có bốn biểu thức toán nội dòng theo `mach.md`, đã đáp ứng giới hạn này. Tôi đếm sơ bộ khoảng 62 âm tiết nếu tính cả đầu bảng và bỏ số trong ô bảng. Cần kiểm tra lại bằng `deck_lint.py` trước khi chốt mật độ.

#### 5. Ưu tiên sửa giả thiết của cận lợi tức

*L01-7-02 — Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh.*

Đây là điểm cần sửa trước tiên về nội dung toán học.

Hàng hiện tại chỉ ghi “tối đa \(L\) chuyển”. Cận được chứng minh ở L01-3-08 sử dụng đồng thời hai dữ kiện:

- Số phần thưởng còn lại không vượt quá \(L\).
- Độ lớn mỗi phần thưởng không vượt quá \(R_{\max}\).

Giả thiết thứ hai đã được đặt ở L01-3-02 nên kết quả của bài vẫn đúng trong bối cảnh chung. Tuy nhiên, bảng mang tên “Giả thiết không được bỏ” lại không nhắc giả thiết ấy.

**Đề nghị sửa hàng này** thành “cận lợi tức” ở cột đầu, “lượt và thưởng bị chặn” ở cột giữa, giữ nguyên bất đẳng thức ở cột cuối.

Trong hình L01-7-01, đặt một ngoặc nhỏ trên một ô phần thưởng, ghi “độ lớn tối đa \(R_{\max}\)”. Ngoặc dưới cả dãy vẫn mang nhãn \(G_0\).

Khi đó sinh viên có thể tự giải thích phép nhân trong cận bằng hình dung rất đơn giản: có tối đa từng ấy ô, mỗi ô đóng góp độ lớn tối đa từng ấy.

#### 6. Đưa trực giác của phép truy hồi vào chính công thức

*L01-7-02 — Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán.*

Hiện công thức đã đúng, nhưng hàng “truy hồi” chưa nhắc cách sử dụng.

Đề nghị đổi tên hàng thành **“tính ngược lợi tức”** và dùng chú thích ngay trên công thức hiện có:

\[
G_t=
\underbrace{R_{t+1}}_{\text{ngay sau}}
+
\underbrace{G_{t+1}}_{\text{phần còn lại}},
\qquad
\underbrace{G_T=0}_{\text{hết lượt}}.
\]

Có thể hiện \(G_T=0\) trước, rồi mới hiện phần bên trái. Trật tự xuất hiện tự giải thích chiều tính, không cần thêm một dòng chứng minh hay một lượt tính tay mới.

#### 7. Phân biệt điều kiện lập kế hoạch với điều kiện dự báo đúng

*L01-7-02 — Bảng phương pháp và giới hạn; Cân bằng trực giác–chứng minh.*

Cặp “lập kế hoạch | mô hình đúng” dễ làm sinh viên kết luận rằng dùng mô hình sai thì không còn được gọi là lập kế hoạch.

L01-4-12 lại minh họa chính việc lập kế hoạch với mô hình sai. Mô hình đúng là điều kiện để kết quả dự báo phản ánh đúng môi trường trong phép tính đã học.

**Đề nghị** đổi tên hàng thành “lập kế hoạch chính xác”, giữ “mô hình đúng” và “trung bình theo mô hình”.

Ở L01-7-01, cạnh mũi tên lập kế hoạch, có thể đặt hai nhãn nhỏ nối nhau:

**Bỏ sót nhánh → Có thể chọn sai**

Đây là một phi ví dụ đủ ngắn, gợi lại đúng hình ở L01-4-12.

#### 8. Làm rõ hai quan hệ phân loại

*L01-7-01, L01-7-02 — Ý đồ của mạch; Bảng phương pháp và giới hạn.*

- Với chính sách, có thể thay phần nền ô chính sách ở lượt nhấn tương ứng bằng hai đường bao lồng nhau, đường ngoài ghi “ngẫu nhiên”, đường trong ghi “tất định”. Dùng lại hình ở L01-4-04.
- Với giả thuyết phần thưởng, để hai thẻ thất bại đã đề xuất ở L01-7-01 giải thích đầy đủ điều kiện, tránh chèn thêm mệnh đề dài vào bảng.

Vạch cam ở hàng xếp chính sách nên xuất hiện đồng thời với hàng cuối và dùng cùng màu nhấn ở câu kết L01-7-01. Nếu không dùng nó để nối hai trang, có thể bỏ.

Không cần thêm cột “Giới hạn”. Cấu trúc ba cột hiện tại đúng quy định dành cho bài khái niệm.

### L01-7-03 — Câu hỏi tự kiểm tra

**Đã thực hiện tốt cả ba sửa đổi chính của lần trước.**

- Câu 1 đã thêm “không thì chọn đều”.
- Câu 2 đã thay bằng tình huống robot, kiểm tra đúng phân biệt phần thưởng và nhãn.
- Câu 3 đã nói rõ mục tiêu là thắng nhiều nhất.

Ba lời giải hiện theo ba lượt bấm riêng. Đây là bố cục phù hợp để sinh viên trả lời trước khi xem đáp án.

Tôi đã kiểm tra lại các nhánh cờ của hai câu vận dụng. **Các đáp án số hiện tại đều đúng theo quy ước đã học.** Vấn đề còn lại là cách đặt câu hỏi và giải thích đáp án.

#### 9. Câu 1 đúng kết quả nhưng thiếu mắt xích quyết định

*L01-7-03 — Câu hỏi tự kiểm tra; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh.*

Ở \(p\), X theo \(\pi_w\) nên chọn đều bốn nước đầu. Với quy tắc mới của O:

- X không chặn thì O thắng ngay.
- X chặn thì tạo được hai đường đe dọa, O không chặn được cả hai.

Chỉ một trong bốn nước đầu dẫn đến thắng. Đó là lý do giá trị còn \(1/4\).

Dòng “mô hình đổi” chưa diễn đạt chính xác điều được thay đổi trong đề. Ở đây **luật chơi thực tế của O đổi**. Một mô hình mà X đang giữ thậm chí có thể chưa được cập nhật.

Ngoài ra, lời giải đang đưa lại số của ví dụ vào mạch Tổng kết, trong khi TB32 yêu cầu tổng kết định tính.

**Đề nghị chuyển sang câu hỏi so sánh.**

> O thắng ngay nếu được, không thì chọn đều. \(v_{\pi_w}(p)\) tăng hay giảm?

> **Lời giải:** Giảm. O thắng nếu X không chặn.

Câu hỏi vẫn đòi vận dụng. Sinh viên phải nhận ra chính sách của X được giữ nguyên và luật môi trường đã thay đổi.

#### 10. Câu 3 còn phụ thuộc vào mức phạt

*L01-7-03 — Câu hỏi tự kiểm tra; Bảng phương pháp và giới hạn.*

“Phạt thua có đổi nước?” chưa chỉ rõ mức phạt. Đây là một chỗ sinh viên có thể trả lời hợp lý nhưng khác đáp án dự kiến.

Từ chính các xác suất ở L01-6-04, nếu gọi độ lớn mức phạt là \(c>0\), kỳ vọng của nước chặn là \(1/3\), còn nước liều là \(1/2-c/2\). Vì vậy:

- Phạt nhẹ hơn \(1/3\) vẫn chọn nước liều.
- Phạt đúng \(1/3\) thì hai nước bằng nhau.
- Phạt nặng hơn \(1/3\) mới chuyển sang nước chặn.

Phép kiểm tra này chỉ để xác nhận vấn đề của đề bài, không cần đưa lên slide.

**Đề nghị** dẫn rõ về cách mã hóa đã xét và chuyển trọng tâm sang phân biệt hai dạng thất bại.

> Ở \(p'\), chỉ cần thắng nhiều nhất. Phạt thua như trước có phù hợp?

> **Lời giải:** Đặt sai. Nước chặn ít thắng hơn.

Cách hỏi này còn tránh việc sinh viên ghi nhớ máy móc “phạt thua là sai”. Phạt thua phù hợp với một số mục tiêu khác như đã phân tích ở L01-6-04.

#### 11. Bản chữ đề nghị cho toàn trang tự kiểm tra

*L01-7-03 — Câu hỏi tự kiểm tra.*

Có thể giữ nguyên bố cục hiện tại và thay chữ như sau.

**Câu hỏi:** Nêu lý do.

1. O thắng ngay nếu được, không thì chọn đều. \(v_{\pi_w}(p)\) tăng hay giảm?
2. Robot nghe “nên sang phải”. Thưởng hay nhãn?
3. Ở \(p'\), chỉ cần thắng nhiều nhất. Phạt thua như trước có phù hợp?

**Lời giải:**

1. Giảm. Chỉ nước chặn thắng.
2. Nhãn. Chỉ hành động.
3. Đặt sai. Nước chặn ít thắng hơn.

Bản này khoảng 58 âm tiết, giữ ba lượt hiện đáp án, không dùng lại số kết quả của ví dụ. Ba câu lần lượt kiểm tra ảnh hưởng của luật môi trường, bản chất tín hiệu học và điều kiện biểu diễn mục tiêu.

### L01-7-04 — Bài tập về nhà

**Đã thực hiện tốt.**

Bảng mới giải quyết được vấn đề lớn nhất của lần trước. Sinh viên đã biết tìm bài ở tệp nào và nhận ra những bài vừa gặp trên lớp.

Cụ thể, đã có các đường nối dễ tra cứu:

- L01-2-13 với bài nhận dạng tín hiệu.
- L01-3-10 với bài dãy có ghế.
- L01-4-15 với bài tham lam.
- L01-5-03 với bài Atari.
- L01-6-11 với bài cải tiến X.
- L01-6-12 với thế cờ \(p''\).

**Còn một chỉnh sửa nhỏ — L01-7-04, Mạch dẫn dắt.**

Thứ tự hai liên kết dưới bảng đang ngược thứ tự hai cột tài liệu. Nên đặt liên kết “Bài tập” ngay dưới cột “Tệp bài tập” và “Ghi chú bài giảng” ngay dưới cột tương ứng.

Ở các ô trống có thể dùng dấu gạch ngang để cho thấy mục đó không có bài riêng trong tệp. Không cần thêm lời giải thích.

### L01-7-05 — Tài liệu tham khảo

**Đã thực hiện phần lớn.**

- Đã bổ sung Tesauro (1995).
- Đã bổ sung tên bài của Skalse và cộng sự (2022).
- Đã rút gọn câu cuối và đưa lý do cần giới hạn độ dài lên L01-7-01.

**Còn thiếu tên bài của Abel và cộng sự (2021)** mà nhận xét trước đã đề nghị bổ sung. Ngoài ra, L01-6-05 có dẫn Clark và Amodei (2016) cho ví dụ CoastRunners, nhưng tài liệu này chưa có trong danh sách cuối.

*L01-7-05 — Mạch dẫn dắt, mức độ nhỏ.*

Đề nghị ưu tiên bổ sung tên *On the Expressivity of Markov Reward* cho Abel và cộng sự. Có thể gắn liên kết trực tiếp vào các tên tác giả để sinh viên tra cứu khi không đủ chỗ ghi tên bài đầy đủ.

Dòng cam hiện tại cũng cần phân biệt hai trường hợp:

- Lượt nào cũng kết thúc sau hữu hạn bước nhưng không có một cận chung cho độ dài.
- Lượt có thể tiếp diễn vô hạn.

Trong trường hợp đầu, mỗi tổng hữu hạn vẫn có thể hữu hạn dù không tồn tại cận chung. Vì vậy “lượt dài tùy ý” chưa diễn đạt thật chính xác nguyên nhân tổng có thể vô hạn.

**Đề nghị thay câu cuối bằng:**

> Lượt có thể vô hạn, cần xét lại cách tính lợi tức.

Câu này nối trực tiếp với hệ quả đã học ở L01-6-07 và khép bài bằng một vấn đề cụ thể.

## Nhìn lại từ góc độ sinh viên lần đầu học

### Điều bản mới đã giúp sinh viên tự làm được

- **L01-7-01:** Kể lại vòng tương tác và giải thích vì sao cần đánh giá cả lượt.
- **L01-7-01 → L01-7-02:** Nhận ra các màu của phần thưởng, lợi tức, chính sách và giá trị trên hình cũng là màu của các đại lượng trong công thức.
- **L01-7-02:** Tra cứu kết quả cùng giả thiết, nhận ra bài có giới hạn về độ dài lượt.
- **L01-7-03:** Vận dụng kiến thức sang tình huống O thay đổi quy tắc và robot nhận chỉ dẫn.
- **L01-7-04:** Tự tìm đúng tài liệu để luyện tập.

### Điều sinh viên vẫn dễ học thuộc mà chưa hiểu

**L01-7-01 — Vì sao cần kỳ vọng sau khi đã có lợi tức?**

Cây hiện tại giải thích tốt sự cần thiết của lợi tức, nhưng bước chuyển tiếp sang kỳ vọng còn yếu. Nên để hai nhánh thắng, thua kết thúc bằng hai nhãn “\(G_0\) cao”, “\(G_0\) thấp”, rồi dùng một ngoặc chung dẫn tới ô giá trị dưới \(\pi\), kèm nhãn “trung bình theo xác suất”.

Chỉ thay đổi cách nối các thành phần hiện có là đủ để thể hiện hai phép tổng hợp khác nhau: cộng theo thời gian trong một lượt và lấy trung bình giữa các diễn biến.

**L01-7-01, L01-7-02 — Từ điều kiện đến bài toán con.**

Không cần lặp lại toàn bộ bảy hệ quả đã có ở L01-6-09. Nên ưu tiên ba liên hệ mà sơ đồ hiện tại thể hiện được trực tiếp:

- Lượt có thể vô hạn → xác định lại lợi tức.
- Có mô hình → tính trước cách hành động.
- Chỉ có kinh nghiệm → học từ tương tác.

Với hình thức này, sinh viên hiểu lý do học phần tiếp tục phát triển những công cụ khác mà không cần nêu tên hay số hiệu bài sau.

**L01-7-01, L01-7-03 — Từ phi ví dụ đến cách sửa.**

Nên tận dụng chính các câu trả lời sai để nhắc lại điều kiện bị vi phạm. Lời chỉ dẫn không phải phần thưởng vì nó chỉ hành động cần chọn. Phạt thua trong câu 3 là đặt sai vì đổi cách cho thưởng đã đủ để phục hồi mục tiêu. Mô hình bỏ sót phản hồi có thể gây chọn sai vì nó đánh giá thiếu một diễn biến có thể xảy ra.

Đó là những phân biệt cho thấy sinh viên có thể sử dụng khái niệm sau khi rời lớp.

## Thứ tự ưu tiên chỉnh sửa

1. **L01-7-02:** Bổ sung giả thiết độ lớn phần thưởng bị chặn và ý nghĩa của \(R_{\max}\).
2. **L01-7-03:** Sửa điều kiện câu 3, giải thích cơ chế câu 1 và chuyển lời giải sang định tính.
3. **L01-7-01:** Hoàn chỉnh câu kết, phân biệt đặt sai với gặp khó, thay H1 bằng việc cần làm.
4. **L01-7-01, L01-7-02:** Nối hai nhánh lợi tức với kỳ vọng, bổ sung trực giác tính ngược và hậu quả mô hình sai.
5. **L01-7-04, L01-7-05:** Căn lại liên kết, hoàn thiện tài liệu tham khảo và diễn đạt chính xác giới hạn của lượt.

## Câu hỏi cho tác giả

Không có điểm trừ nào trong lần chấm này cần thay đổi luật cố định để sửa.

Ba vấn đề từng được nêu thành câu hỏi ở nhận xét trước đều có thể xử lý theo các quyết định hiện hành. Bảng L01-7-02 giữ ba cột, giới hạn được diễn giải ở L01-7-01, và hình bàn cờ vẫn được dùng để tổng kết định tính. Không cần xin ngoại lệ cho các trường hợp này.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9. L01-7-01 đã có kết luận và lý do cần lợi tức, nhưng ý nghĩa H1 và hai dạng thất bại vẫn phải nhớ từ mạch trước. |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9. L01-7-01 đã trả lời định tính và nêu điều kiện, còn thiếu hành động và ý tối đa hóa trong chính câu kết. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9. Trình tự vòng tương tác đến lợi tức đã được sửa, còn bước chuyển từ lợi tức sang kỳ vọng và từ giới hạn sang H1 chưa thật liền mạch. |
| Bảng phương pháp và giới hạn | 8 | Mốc 8. L01-7-02 đã đủ sáu kết quả và đúng ba cột, nhưng giả thiết cận phần thưởng còn thiếu và điều kiện về mô hình chưa phân định chính xác. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9. Các nhãn ở L01-7-01 đã nối được phần lớn ký hiệu, còn \(R_{\max}\) ở L01-7-02 và cơ sở của kết quả câu 1 ở L01-7-03 chưa tự giải thích được. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Cây hai nhánh giải thích tốt nhu cầu dùng lợi tức, nhưng L01-7-02 còn thiếu trực giác của phép tính ngược và lý do tạo thành cận lợi tức. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9. L01-7-03 có cả phân biệt khái niệm và vận dụng mới, nhưng câu 3 còn phụ thuộc mức phạt và lời giải câu 1 chưa chỉ ra nguyên nhân quyết định. |
