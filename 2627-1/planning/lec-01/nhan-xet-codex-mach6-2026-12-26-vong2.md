# Nhận xét của Codex: mạch 6 "Giả thuyết phần thưởng và các phần của học phần", Bài 01 (2026-12-27)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `2645f0d` cộng thay đổi chưa commit; 14 trang (L01-6-00, L01-6-01, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-6-11, L01-6-12, L01-6-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-26-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Giả thuyết phần thưởng và các phần của học phần" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/6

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
Ảnh đính kèm là 14 trang của phần này, đúng thứ tự trình chiếu (L01-6-00, L01-6-01, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-6-11, L01-6-12, L01-6-13), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-6-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét mạch 6 sau chỉnh sửa — Giả thuyết phần thưởng và các phần của học phần

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở các mạch trước, em đã biết tính lợi tức và đánh giá chính sách, nhưng người thiết kế vẫn phải quyết định thưởng thế nào để tác tử làm đúng điều mình muốn. Mạch này cho thấy cùng một thế cờ, chỉ cần đổi cách chấm kết quả thì nước tốt nhất có thể thay đổi, rồi phân biệt việc chọn sai phần thưởng với trường hợp không tìm được phần thưởng biểu diễn đúng mục tiêu. Cuối cùng, từ bài toán tối đa hóa lợi tức kỳ vọng, mạch giới thiệu những vấn đề cần giải quyết trong bảy phần của học phần.

### 2. Các khái niệm và cách vận dụng

Mạch này không giới thiệu thuật toán. Em kể lại các khái niệm và cách sử dụng chúng để giải quyết bài toán.

#### a. Giả thuyết phần thưởng — L01-6-01, L01-6-02

**Ý tưởng.** Có thể diễn đạt mục tiêu của tác tử bằng việc làm lớn nhất kỳ vọng của tổng phần thưởng.

Để kiểm tra một mục tiêu, em chọn cách thưởng, tính lợi tức của từng lượt, rồi xem chính sách có lợi tức kỳ vọng lớn hơn có được mục tiêu ban đầu đánh giá cao hơn hay không.

- **Ví dụ.** Muốn thoát mê cung nhanh thì phạt một điểm mỗi bước. Đi càng ít bước, lợi tức càng lớn.
- **Ví dụ.** Muốn nhặt nhiều lon thì thưởng một điểm mỗi lon. Lợi tức chính là số lon nhặt được.
- **Phi ví dụ.** Nếu muốn phân biệt giữ hướng với đổi hướng mà trạng thái chỉ ghi vị trí hiện tại, phần thưởng của cùng một chuyển không phân biệt được hai trường hợp.

Em hiểu vì sao phải kiểm tra từng mục tiêu. Tuy nhiên, vì sao mục tiêu ưu tiên an toàn tuyệt đối hoặc giới hạn xác suất va chạm có thể không biểu diễn được bằng phần thưởng, em **không rút ra được từ trang chiếu L01-6-06**.

#### b. Mã hóa kết quả là một phần của bài toán — L01-6-03, L01-6-04

**Ý tưởng.** Điểm dành cho thắng, hòa và thua quyết định cách so sánh những nước có mức rủi ro khác nhau.

Em làm lần lượt như sau.

- Xác định thế cờ ban đầu. X có thể đi vào bốn ô 4, 6, 8, 9. O đang dọa thắng ở ô 4.
- Cố định một nước đầu của X. Sau đó, cả X và O đều chọn đều trong các ô hợp lệ.
- Liệt kê các diễn biến, gom thành ba nhóm thắng, hòa và thua.
- Tính điểm trung bình mỗi nước theo cách chấm đã chọn.
- So sánh bốn điểm trung bình và chọn nước cao nhất.

Chỉ tính thắng thì ô 6 tốt nhất, dù có thể thua một nửa số ván. Nếu mỗi ván thua bị trừ một điểm thì ô 4 tốt nhất vì chặn được O và vẫn còn khả năng thắng.

Điểm khác với bài tính kỳ vọng ở mạch 4 là ở đây em giữ nguyên các xác suất kết quả rồi thay đổi cách chấm.

Có hai điều em còn phải hỏi người giảng.

- Vì sao lần này X chọn đều sau nước đầu, trong khi L01-4-09 dùng chính sách ưu tiên nước thắng — **không rút ra được từ trang chiếu L01-6-03**.
- Hai bộ xác suất của ô 8 và ô 9 được tính từ những nhánh nào — **không rút ra được từ trang chiếu L01-6-04**. Em có thể tự dựng lại cây, nhưng trang chưa cho đường tính.

#### c. Phần thưởng đặt sai và khai thác kẽ hở — L01-6-05

**Ý tưởng.** Khi phần thưởng đánh giá sai điều người thiết kế muốn, tác tử có thể đạt điểm cao bằng hành vi cho kết quả kém.

Ở thế cờ vừa xét, nếu muốn tránh thua nhưng chỉ thưởng thắng, X chọn ô 6 và thua một nửa số ván. Đổi thành phạt thua thì X chọn ô 4, không thua trong các diễn biến đang xét.

Trong CoastRunners, các mục tiêu tính điểm xuất hiện lại. Tác tử có thể chạy vòng để tiếp tục lấy điểm mà bỏ đích.

**Phi ví dụ.** Nếu mục tiêu ban đầu chỉ là thắng nhiều nhất thì chọn ô 6 hoàn toàn phù hợp. Cách thưởng chỉ tính thắng khi đó không bị đặt sai.

Em đã phân biệt được việc đổi mục tiêu ở L01-6-04 với việc giữ mục tiêu và sửa phần thưởng ở L01-6-05. Tuy nhiên, việc phạt thua một điểm có luôn đồng nghĩa với giảm xác suất thua nhiều nhất hay không thì **không rút ra được từ trang chiếu L01-6-05**.

#### d. Những mục tiêu giả thuyết gặp khó — L01-6-06

**Ý tưởng.** Có trường hợp giữ nguyên cách biểu diễn trạng thái thì thay đổi phần thưởng vẫn chưa đủ.

Em hiểu rõ nhất hàng phụ thuộc lịch sử. Hai lần robot cùng ở ô giữa và cùng đi sang phải. Một lần robot giữ hướng, lần kia đổi hướng. Nếu chỉ nhìn chuyển hiện tại thì không phân biệt được. Ghi thêm hướng trước vào trạng thái sẽ phân biệt được.

Đây là điểm khác với phần thưởng đặt sai. Trong ví dụ cờ ở trang trước, có thể giữ nguyên bàn cờ và thay cách chấm.

Hai hàng còn lại em chỉ nhắc lại được kết luận.

- “Nhanh bù được phạt” trong những điều kiện nào, và vì sao không thể tăng mức phạt — **không rút ra được từ trang chiếu L01-6-06**.
- “Trộn có thể hơn cả hai” là trộn cái gì, hơn theo tiêu chí nào, tại sao điều đó bác bỏ cách dùng lợi tức kỳ vọng — **không rút ra được từ trang chiếu L01-6-06**.

#### e. Bảy hệ quả và các bài toán con — L01-6-07, L01-6-09

Em đọc được sơ đồ theo từng hàng.

- **H1 → I. Mô hình hóa bài toán.** Nếu lượt có thể kéo dài vô hạn, cận đã học không còn áp dụng trực tiếp. Phải xác định lại lợi tức và chính sách tối ưu.
- **H2 → II. Lập kế hoạch, biết mô hình.** Nếu biết cách môi trường phản hồi, có thể tính trước cách chơi.
- **H3 → III. Phi mô hình, dạng bảng.** Nếu chưa biết cách môi trường phản hồi, phải học từ tương tác. Phần thưởng có thể đến muộn và chỉ đánh giá hành động đã chọn.
- **H4 → IV. Xấp xỉ hàm.** Có quá nhiều trạng thái thì cần đánh giá cả những trạng thái chưa gặp.
- **H5 → V. Gradient chính sách.** Lợi tức kỳ vọng phụ thuộc vào chính sách, nên có thể điều chỉnh trực tiếp chính sách.
- **H6 → VI. Mô hình học được.** Có thể học cách môi trường phản hồi rồi dùng mô hình ấy để lập kế hoạch.
- **H7 → VII. Nhiều tác tử, học phần thưởng.** Nếu đối thủ cũng học thì cách phản hồi thay đổi. Nếu mục tiêu khó viết thành số thì có thể khai thác sở thích.

Em phân biệt được ba trường hợp biết mô hình, không dùng mô hình và học mô hình. Màu của sơ đồ giúp em nhận ra những phần nào áp dụng được cho cả hai cách.

Tuy vậy, em còn ba chỗ phải đoán.

- “Gán công” chính xác là phải xác định điều gì — **không rút ra được từ trang chiếu L01-6-07**.
- Vì sao H3 được nối riêng với tổng phần thưởng, trong khi việc không biết mô hình cũng ảnh hưởng trực tiếp đến cách tính kỳ vọng — **không rút ra được từ trang chiếu L01-6-07**.
- Từ mục tiêu khó viết thành số đến việc học phần thưởng qua sở thích cần làm gì — **không rút ra được đầy đủ từ trang chiếu L01-6-07 và L01-6-09**. Em phải liên hệ với bộ chấm của InstructGPT ở L01-5-01.

#### f. Bài toán chọn lặp lại một bước — L01-6-08

**Ý tưởng.** Mỗi lượt chỉ chọn một lần trong cùng tình huống, nhưng chưa biết hành động nào có phần thưởng trung bình cao nhất.

Em chọn một trong ba quảng cáo, quan sát người dùng có nhấp hay không, rồi tiếp tục lựa chọn ở lượt khác. Em cần vừa thử quảng cáo chưa biết rõ, vừa sử dụng quảng cáo đang được đánh giá tốt.

Khác với chơi cờ, em biết ngay kết quả của lựa chọn vừa thực hiện. Em không phải tìm xem nước nào trước đó góp phần tạo ra kết quả cuối cùng.

- **Ví dụ.** Chọn quảng cáo khi không dùng hồ sơ người dùng, với xác suất nhấp của từng quảng cáo được giữ cố định.
- **Phi ví dụ.** InstructGPT nhận các câu lệnh khác nhau, nên tình huống quyết định thay đổi.
- **Bài toán con.** Khi nào nên thử lựa chọn khác và khi nào nên dùng lựa chọn đang tốt nhất?

Em biết đây là trường hợp đơn giản của H3 nhờ tiêu đề, và thuộc phần III nhờ trang kế tiếp.

### 3. Các công thức chính

#### L01-6-01 — Mục tiêu tối đa hóa lợi tức kỳ vọng

\[
\max_\pi \mathbb E_\pi[R_1+\cdots+R_T]
=\max_\pi \mathbb E_\pi[G_0].
\]

- \(R_1,\ldots,R_T\) là các phần thưởng nhận được sau từng chuyển.
- \(T\) là thời điểm lượt kết thúc.
- \(G_0\) là tổng các phần thưởng từ đầu lượt.
- \(\mathbb E_\pi\) lấy trung bình theo xác suất của các diễn biến khi tác tử dùng chính sách \(\pi\), với luật môi trường đã cho.
- \(\max_\pi\) so sánh kết quả trung bình của các chính sách để tìm mức lớn nhất.

Em hiểu thứ tự tính là cộng trong từng lượt, lấy trung bình trên các lượt có thể xảy ra, rồi so sánh các chính sách.

#### L01-6-02 — Từ phần thưởng đến lợi tức

Nhận \(-1\) mỗi bước thì tổng sau \(T\) bước bằng \(-T\). Nhận \(+1\) mỗi lon thì tổng là số lon. Với cách chấm thắng, hòa, thua bằng \((1,0,0)\), lợi tức một ván là 1 nếu thắng và 0 nếu không thắng.

Từ L01-4-08, em biết khi đó lợi tức kỳ vọng chính là xác suất thắng.

#### L01-6-03 — Từ xác suất kết quả đến kỳ vọng

\[
\mathbb E_\pi[G_0\mid a]
=1P_w+0P_d+r_lP_l.
\]

Em cố định nước đầu \(a\). Trong các ván có thể xảy ra sau nước ấy, \(P_w,P_d,P_l\) lần lượt là xác suất thắng, hòa và thua.

Mỗi xác suất được nhân với điểm của kết quả tương ứng. Cộng ba phần lại được điểm trung bình của nước đầu đó.

\(r_l\) là điểm khi thua. Em xác nhận được điều này khi đọc tiêu đề hai cột ở L01-6-04.

#### L01-6-03 — Xác suất thắng và thua sau X 6

\[
P_w=\frac13+\frac13\cdot\frac12=\frac12.
\]

- O đi ô 8 với xác suất một phần ba. Sau đó X đi ô nào cũng thắng.
- O đi ô 9 với xác suất một phần ba. Sau đó X có hai lựa chọn, chỉ ô 4 đem lại chiến thắng.

Cộng xác suất hai trường hợp thắng được một nửa.

\[
P_l=\frac13+\frac13\cdot\frac12=\frac12.
\]

O đi ô 4 thì thắng ngay. Nếu O đi ô 9 rồi X đi ô 8 thì O thắng ở ô 4. Hai trường hợp này cũng chiếm một nửa. Không còn trường hợp hòa.

#### L01-6-04 — So sánh bốn nước

\[
P_w(4)=\frac13\cdot\frac12+
        \frac13\cdot\frac12=\frac13,\qquad P_l(4)=0.
\]

Em đọc được hai nhóm thắng ứng với O đi ô 8 hoặc ô 9. Mỗi nhóm có một nửa khả năng thắng tiếp. Ô 4 đã chặn đường thắng của O.

Tuy nhiên, vì sao sau từng nước đáp ấy X chỉ có đúng một lựa chọn thắng, và tại sao O đi ô 6 luôn dẫn đến hòa, **không rút ra được trực tiếp từ trang chiếu L01-6-04**.

Với nước 6, hai phép thay số cho thấy tác động của cách chấm.

\[
\frac12+0\cdot\frac12=\frac12,\qquad
\frac12-\frac12=0.
\]

Khi không phạt thua, chỉ xác suất thắng đóng góp vào điểm trung bình. Khi phạt thua một điểm, phần đóng góp của thắng và thua triệt tiêu nhau.

So sánh các hàng thì cách thứ nhất chọn ô 6, cách thứ hai chọn ô 4.

#### L01-6-07 — Các thành phần của công thức sinh ra vấn đề gì

Em hiểu tổng phần thưởng dẫn tới câu hỏi cộng đến bao giờ, kỳ vọng dẫn tới câu hỏi lấy thông tin về môi trường ở đâu, và phép lấy lớn nhất dẫn tới câu hỏi điều chỉnh chính sách thế nào.

Riêng việc chia chính xác H1–H6 vào ba nhóm trên, em **không rút ra được đầy đủ từ trang chiếu L01-6-07**.

#### L01-6-08 — Giá trị của quảng cáo

Nhấp nhận 1, không nhấp nhận 0. Tương tự trường hợp thắng cờ, phần thưởng trung bình bằng xác suất nhấp. So sánh các giá trị này sẽ cho biết quảng cáo nào tốt hơn theo mục tiêu đã chọn.

#### L01-6-12, L01-6-13 — Thế cờ tổng hợp

\[
\mathcal A(p'')=\{2,6,8\}.
\]

Đây là tập các ô còn trống và hợp lệ. Ô 5 đã có quân.

X đánh ô 6 hoàn thành cột 3–6–9 nên nhận \(R_{t+1}=1\). Sau đó ván kết thúc, giá trị của trạng thái kết thúc bằng 0 vì không còn phần thưởng tương lai.

Đổi điểm thua không làm ô 6 mất vị trí tối ưu, vì nước này đã bảo đảm thắng ngay.

---

## Nhận xét chung về bản sau chỉnh sửa

**Bản mới tiến bộ rõ nhất ở khả năng tự đọc ví dụ toán và sự liên tục của câu chuyện từ L01-6-01 đến L01-6-05.** Những chỗ sinh viên lần trước phải tự dựng lại thế cờ, tự đoán ý nghĩa ký hiệu và tự nối công thức kỳ vọng với điểm thắng–hòa–thua đã được sửa khá đầy đủ.

Điểm yếu lớn nhất hiện nay tập trung ở hai trang.

- **L01-6-06** đưa ra kết luận mạnh về giới hạn của giả thuyết nhưng chưa có phản ví dụ đủ sức thuyết phục cho hai trong ba hàng.
- **L01-6-07** đã chỉ ra các thành phần của công thức liên quan tới từng hệ quả, nhưng cách nối còn mang tính liệt kê. Sinh viên nhớ số hiệu dễ hơn nhớ vì sao bài toán con xuất hiện.

Tôi đã đối chiếu 14 ảnh, `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Đường dẫn bài giảng không truy cập được bằng công cụ duyệt web, nên bản chấm lấy ảnh đính kèm làm chuẩn, dùng TeX và thông tin lượt bấm trong tệp để kiểm tra chi tiết. Tôi cũng đã liệt kê độc lập các diễn biến của \(p'\) và \(p''\) để kiểm tra số liệu.

## Đối chiếu từng nhóm đề xuất lần trước

### 1. Giới thiệu thế cờ và nối công thức kỳ vọng — L01-6-03

**Đã thực hiện rất tốt.**

- Có bàn \(p'\) trước khi X đi.
- Có đủ bốn ô trống, chỉ rõ đến phiên X và O đang dọa ô 4.
- Có mũi tên dẫn tới bàn sau X 6.
- Đường đe dọa đã được đẩy ra ngoài quân O.
- Có công thức kỳ vọng đủ ba kết quả và giải nghĩa ba xác suất.
- Hai cách hiểu của “chơi tốt” được nói rõ.

Đây là thay đổi thành công nhất. Cây xác suất nay có đầu vào, quá trình và kết quả.

Phần còn lại cần sửa là chính sách chơi tiếp và cách đọc nhánh thắng của ô 4, phân tích ở dưới.

### 2. Làm rõ những mục tiêu khó biểu diễn — L01-6-06

**Đã thực hiện một phần.**

Đã gộp hai hàng trùng ý về lịch sử, tô vàng cách mở rộng trạng thái và bổ sung chú giải. Hình hai lịch sử minh họa tốt việc cùng chuyển hiện tại nhưng khác hướng trước.

Đề xuất quan trọng nhất lần trước, dùng chính sách trộn ở \(p'\) để giải thích giới hạn của lợi tức kỳ vọng, vẫn chưa được thực hiện.

Cụm “trộn có thể hơn cả hai” ngắn hơn cách viết cũ nhưng chưa giúp sinh viên tự giải thích.

### 3. Sơ đồ hệ quả và vị trí của bandit — L01-6-07 đến L01-6-09

**Đã thực hiện khá nhiều, hiệu quả chưa đồng đều.**

Đã thực hiện tốt các việc sau.

- Đặt các thành phần của công thức trên sơ đồ.
- Bổ sung chú giải màu trắng.
- Thay biểu tượng khó hiểu của H7 bằng chữ.
- Đổi tên cột thành “việc cần làm”.
- Nêu ngay trong tiêu đề rằng bandit là dạng đơn giản nhất của H3.
- Minh họa việc loại bỏ khó khăn do thưởng trễ nhưng giữ lại nhu cầu thăm dò.
- Thống nhất cách gọi quảng cáo.

Chưa thực hiện việc gộp hai sơ đồ, chưa định nghĩa trực tiếp gán công, chưa gắn bandit với thí nghiệm chọn nước đầu ở \(p'\).

Dù hai trang sơ đồ còn lặp, việc giữ nguyên vị trí các hàng và chỉ hiện thêm cột cuối ở L01-6-09 có giá trị sư phạm. Sinh viên nhận ra ngay mình đang trở lại sơ đồ trước. Vấn đề là lợi ích này chưa lớn bằng cơ hội dùng một trang để giải thích phản ví dụ còn thiếu.

### 4. Dùng lại thế cờ và bổ sung nguồn thực tế — L01-6-05

**Đã thực hiện rất tốt về trình bày.**

Nhánh trên tái sử dụng chính số liệu ở trang trước. Nhánh sửa hiện riêng giúp sinh viên thấy thành phần nào thay đổi. CoastRunners đã có nhãn giải thích việc mục tiêu tính điểm xuất hiện lại và có nguồn.

Mô tả phù hợp với [bài viết gốc của Clark và Amodei (2016)](https://openai.com/index/faulty-reward-functions/), trong đó tác tử chạy vòng và liên tục đánh trúng ba mục tiêu vừa xuất hiện lại.

Còn một điểm cần chỉnh về sự tương ứng giữa mục tiêu và phép chấm điểm. Đây cũng là chỗ mà đề xuất lần trước chưa xét đủ.

### 5. Bổ sung đường tính cho ô 4 — L01-6-04

**Đã thực hiện tốt.**

Đã có thứ tự thắng, hòa, thua và dòng tính thứ hai dành cho ô 4. Các ngoặc dưới chỉ ra hai nước đáp của O, nhất quán với cách đọc cây ở trang trước.

Có thể làm tốt hơn bằng cách ghi thêm nước tiếp theo của X ngay trong hai nhãn ngoặc, không cần dựng thêm cây.

### 6. Làm rõ việc xếp chính sách — L01-6-01, L01-6-02

**Đã thực hiện tốt, có một điều chỉnh tốt hơn đề xuất cũ.**

L01-6-01 đã có cả \(\max_\pi\) và \(G_0\). L01-6-02 có cột lợi tức và đã bỏ nhãn không được phép.

Đặc biệt, tác giả viết “1 khi thắng” trong cột lợi tức là chính xác hơn đề xuất cũ ghi \(P_w\). Xác suất thắng là **lợi tức kỳ vọng**, còn lợi tức của một ván là 0 hoặc 1.

Hình hai thang xếp hạng chưa được dùng. Đây là một lựa chọn tùy ý, không nhất thiết phải triển khai nếu tận dụng được bảng ở L01-6-04.

### 7. Bài tập cải tiến X — L01-6-11

**Đã thực hiện đầy đủ.**

Tên bài tập rõ đối tượng cần cải tiến. Có lời nhắc về bảng giá trị, giả thiết về O, cách mã hóa và yêu cầu nối mỗi cải tiến với hệ quả tương ứng.

Gợi ý cuối trang giúp sinh viên bắt đầu từ thông tin còn thiếu hoặc giới hạn lưu trữ. Đây là một cải thiện đáng kể về khả năng vận dụng.

### 8. Bài tập tổng hợp kiểm tra kiến thức mạch 6 — L01-6-12, L01-6-13

**Đã thực hiện đầy đủ và hiệu quả.**

Câu (d) là một bổ sung tốt. Sinh viên vừa thấy việc đổi cách chấm làm thay đổi nước tối ưu ở \(p'\), sau đó gặp \(p''\) mà thay đổi tương tự không làm mất tính tối ưu của nước thắng ngay.

Hai tình huống đối chiếu giúp tránh kết luận máy móc rằng cứ đổi phần thưởng thì hành động tối ưu phải đổi.

### 9. Văn phong và thuật ngữ — L01-6-02, L01-6-07, L01-6-08, L01-6-09

**Đã thực hiện một phần.**

Đã sửa nhãn và tiêu đề cột. Tên tiếng Anh của giả thuyết phần thưởng, khai thác kẽ hở và multi-armed bandit đều có mặt.

“Gán công” và cặp “thăm dò, khai thác” vẫn thiếu tên tiếng Anh khi giới thiệu trong sơ đồ. Một số cách viết như “tính cách chơi”, “đánh giá chỗ mới” còn làm yếu liên hệ với các thuật ngữ đã định nghĩa ở mạch 4.

---

## Những điểm cần sửa, theo mức ưu tiên

### 1. L01-6-06 — Cần một phản ví dụ mà sinh viên tự kiểm tra được

*Tiêu chí bị trừ — Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh, Trực quan hóa, Liên kết ví dụ–toán.*

Đây là điểm cần sửa trước hết.

Trang đang đặt cạnh nhau ba vấn đề có bản chất khác nhau.

- Ưu tiên tuyệt đối giữa các mục tiêu.
- Giới hạn xác suất xảy ra một kết quả xấu.
- Thiếu thông tin về lịch sử trong trạng thái.

Hình bên phải chỉ giải thích vấn đề thứ ba. Hai hàng đầu đòi hỏi sinh viên tự bổ sung gần như toàn bộ lập luận.

#### Hàng “an toàn trước, nhanh sau”

“ Nhanh bù được phạt” chưa cho biết vì sao mọi cách chọn mức phạt đều có thể thất bại.

Sinh viên hoàn toàn có thể hỏi rằng nếu tăng mức phạt lên rất lớn thì sao. Trong một tập hữu hạn các phương án có mức đánh đổi bị chặn, đôi khi mức phạt đủ lớn thực sự thể hiện được thứ tự ưu tiên mong muốn.

Nên thu hẹp phát biểu.

- Mục tiêu ghi **“an toàn ưu tiên tuyệt đối”**.
- Lý do ghi **“rủi ro tăng tùy nhỏ”**.
- Cách vượt ghi **“xét an toàn trước”**.

Ý cần truyền đạt là nếu có thể đổi một mức tăng rủi ro nhỏ tùy ý lấy một lợi ích tốc độ đáng kể, một trọng số phạt hữu hạn chưa chắc giữ được ưu tiên tuyệt đối.

Cần tránh để sinh viên hiểu rằng mọi bài toán có hai mục tiêu đều không thể dùng phần thưởng vô hướng. Giới hạn này phụ thuộc vào mục tiêu, tập chính sách và môi trường, như phân tích trong [Skalse và Abate (2023)](https://proceedings.mlr.press/v216/skalse23a.html).

#### Hàng “va chạm dưới ngưỡng”

Nên triển khai phản ví dụ đã đề nghị lần trước bằng chính \(p'\).

**Mục tiêu mới:** thắng nhiều nhất, với xác suất thua không quá \(1/4\).

Giữ nguyên cách chơi tiếp của L01-6-03.

- Luôn chọn ô 4 thì xác suất thua bằng 0, xác suất thắng bằng \(1/3\).
- Luôn chọn ô 6 thì xác suất thua bằng \(1/2\), vượt ngưỡng.
- Chọn đều giữa ô 4 và ô 6 thì vừa đạt ngưỡng thua \(1/4\), vừa có xác suất thắng \(5/12\), cao hơn \(1/3\).

\[
P_l=\frac12\cdot0+\frac12\cdot\frac12=\frac14,
\qquad
P_w=\frac12\cdot\frac13+\frac12\cdot\frac12=\frac5{12}.
\]

Theo mục tiêu có ràng buộc, chính sách trộn được ưu tiên hơn cả hai chính sách thành phần.

Nhưng với bất kỳ cách cho thưởng cố định nào trên các chuyển, khi chỉ trộn cách chọn nước đầu và giữ nguyên cách chơi tiếp, lợi tức kỳ vọng của chính sách trộn là trung bình cộng của hai lợi tức kỳ vọng thành phần.

**Một số trung bình không thể lớn hơn đồng thời cả hai số ban đầu.**

Đây là dòng chứng minh ngắn mà sinh viên đã có đủ kiến thức để hiểu. Nó cũng giải thích chính xác cụm “trộn có thể hơn cả hai”.

#### Hình đề xuất

Dùng một trang được giải phóng bằng cách gộp L01-6-07 và L01-6-09.

- Trục ngang là xác suất thua, trục dọc là xác suất thắng.
- Đặt điểm 4 tại \((0,1/3)\), điểm 6 tại \((1/2,1/2)\).
- Nối hai điểm bằng một đoạn thẳng.
- Kẻ đường đứng nét đứt tại \(1/4\), tô nền nhạt miền thỏa ràng buộc.
- Tô vàng trung điểm \((1/4,5/12)\), ghi “chọn đều 4 và 6”.
- Ở lượt bấm cuối, hiện nhận xét “Kỳ vọng của cách trộn nằm giữa hai kỳ vọng”.

Có thể bỏ hai điểm 8 và 9 khỏi hình vì chỉ cần ba chính sách trên để chứng minh không thể xếp đúng thứ tự mong muốn.

Trang này dùng lại ví dụ chung, có một phép biến đổi mới là trộn hai chính sách. Không cần thêm một ví dụ tính tay độc lập.

### 2. L01-6-03 đến L01-6-05 — Phân biệt phạt thua với tối thiểu hóa xác suất thua

*Tiêu chí bị trừ — Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.*

Đây là điểm cần sửa về nội dung dù tác giả đã làm theo đề xuất cũ.

Ba mục tiêu sau khác nhau.

- Thắng nhiều nhất tương ứng với \(P_w\).
- Thắng trừ thua lớn nhất tương ứng với \(P_w-P_l\).
- Thua ít nhất tương ứng với \(-P_l\).

Cách mã hóa \((1,0,-1)\) thể hiện mục tiêu thứ hai.

Ngay bảng L01-6-04 đã có phản ví dụ để phân biệt hai mục tiêu sau. Ô 6 và ô 9 đều có xác suất thua \(1/2\), nhưng điểm khi phạt thua lần lượt bằng 0 và \(-1/3\).

Nếu chỉ quan tâm đến xác suất thua thì hai nước này ngang nhau. Theo cách chấm thắng trừ thua thì ô 6 tốt hơn.

Vì vậy, L01-6-05 hiện cho thấy việc phạt thua làm X chọn được nước tránh thua trong thế cờ này. Nó chưa chứng minh cách chấm ấy xếp mọi chính sách đúng theo mục tiêu tránh thua.

**Cách sửa ít tốn chỗ nhất**

Giữ nguyên toàn bộ số liệu và hình, chỉ thay nhãn.

- L01-6-03 dùng “Chỉ tính thắng hoặc tính thắng trừ thua.”
- L01-6-04 dùng tiêu đề cột “chỉ tính thắng” và “thắng trừ thua”.
- L01-6-05 đổi ô đầu thành “\(p'\), thắng trừ thua”.

Nếu muốn giữ nguyên mục tiêu “tránh thua” theo nghĩa giảm xác suất thua, nhánh sửa ở L01-6-05 có thể dùng \((0,0,-1)\). Tuy nhiên, cách này đưa thêm một cách mã hóa. Tôi ưu tiên phương án thay nhãn để giữ mạch hiện tại gọn hơn.

### 3. L01-6-07, L01-6-09 — Làm cho bảy hệ quả thực sự sinh ra từ công thức

*Tiêu chí bị trừ — Ý đồ của mạch, Mạch dẫn dắt, Từ lý thuyết đến thuật toán, Trực quan hóa.*

Sơ đồ hiện tại đã giúp sinh viên ghép được H1–H7 với I–VII. Điểm chưa đạt là chiều suy luận từ công thức đến từng hệ quả.

Dòng đầu L01-6-07 viết

\[
R_1+\cdots+R_T:\mathrm{H1,H3},\quad
\mathbb E_\pi:\mathrm{H2,H4,H6},\quad
\max_\pi:\mathrm{H5}.
\]

Sinh viên phải giữ những mã này trong trí nhớ rồi dò xuống bảy hàng.

Riêng H3 gồm hai khó khăn khác nhau. Thưởng trễ liên quan đến việc cộng thưởng theo thời gian. Chỉ quan sát hậu quả của hành động đã chọn còn liên quan đến nguồn dữ liệu để ước lượng kỳ vọng. Việc gắn cả H3 vào tổng phần thưởng dễ làm mất quan hệ thứ hai.

#### Bố cục đề xuất

Gộp hai trang thành một sơ đồ hiện dần. Dùng công thức của L01-6-01 làm điểm xuất phát, rồi lần lượt làm nổi các thành phần.

**Nhóm thứ nhất — Cộng đến đâu?**

- Tổng đến \(T\) liên hệ H1.
- Lượt có thể vô hạn dẫn đến nhu cầu xác định lại lợi tức.

**Nhóm thứ hai — Tính kỳ vọng bằng thông tin nào?**

- H2 có sẵn mô hình, dùng để lập kế hoạch.
- H3 học từ những chuyển đã quan sát.
- H6 học mô hình rồi dùng để lập kế hoạch.

**Nhóm thứ ba — Biểu diễn và điều chỉnh cái gì?**

- H4 có nhiều trạng thái, cần ước lượng giá trị ở trạng thái mới.
- H5 cần tìm chính sách tốt hơn, có thể trực tiếp điều chỉnh chính sách.

**Nhóm thứ tư — Điều gì xảy ra khi giả thiết thay đổi?**

- H7 đối thủ thay đổi hoặc phần thưởng chưa được cho sẵn.

Các nhóm trên là cách tổ chức lời giảng và lượt hiện. Trên mặt hình chỉ cần nhãn ngắn như “độ dài lượt”, “nguồn thông tin”, “biểu diễn”, “giả thiết”.

Ở lượt cuối, hiện cột phần I–VII như L01-6-09 hiện nay.

Nên giữ màu xanh, cam và trắng đang có vì chúng biểu diễn một phân loại có ích. Có thể dùng ngoặc và đường nối cho quan hệ với công thức, tránh sử dụng cùng hệ màu cho hai ý nghĩa.

#### Sửa chữ trong các ô

- H2 thay “tính cách chơi” bằng “lập kế hoạch”.
- H3 thay “học cách chơi” bằng “học từ tương tác”.
- H4 thay “đánh giá chỗ mới” bằng “ước lượng giá trị mới”.
- H7 thay “đối thủ học, sở thích” bằng hai nhánh “đối thủ thay đổi” và “học từ sở thích”.

Các cách viết này tận dụng khái niệm đã học thay vì yêu cầu sinh viên dịch ngược từ cách nói thông thường sang thuật ngữ chuyên môn.

### 4. L01-6-03, L01-6-04 — Giữ cố định điều gì khi so sánh?

*Tiêu chí bị trừ — Mạch dẫn dắt, Liên kết ví dụ–toán, Hiểu trực quan thuật toán.*

Ở L01-4-09, X chơi tiếp theo \(\pi_w\), tức ưu tiên nước thắng. Sang L01-6-03, X chuyển sang \(\pi_u\), tức chọn đều.

Trang mới đã nêu rõ giả thiết nên phép tính hợp lệ. Tuy nhiên, sự thay đổi này có ý nghĩa lớn với kết quả.

Tôi đã kiểm tra lại ở chính \(p'\). Nếu X ưu tiên nước thắng sau lựa chọn đầu, cả ô 4 và ô 6 đều có xác suất thắng \(2/3\). Khi ấy, chỉ tính thắng không còn làm ô 6 tốt hơn hẳn ô 4.

Như vậy, \(\pi_u\) giúp ví dụ thể hiện rõ sự thay đổi lựa chọn khi đổi cách chấm.

**Đề xuất cho L01-6-03**

Thay câu hiện tại bằng hai dòng ngắn.

> Giả thiết: sau nước đầu, X và O chọn đều.
> Giữ cách chơi, chỉ đổi điểm.

Có thể giữ \(\pi_u\) trong nhãn của cây để liên hệ với mạch 4.

**Đề xuất cho L01-6-04**

Thay công thức tính xác suất thắng của ô 4 bằng phiên bản có nhãn đầy đủ hơn.

\[
P_w(4)=
\underbrace{\frac13\cdot\frac12}_{\mathrm{O}\,8,\ \mathrm{X}\,6}
+
\underbrace{\frac13\cdot\frac12}_{\mathrm{O}\,9,\ \mathrm{X}\,6}
=\frac13.
\]

Hai nhãn cho sinh viên thấy ngay X thắng bằng hàng 4–5–6.

Có thể dùng lượt bấm đầu tô thêm ô 4 và hàng 4–5–6 trên bàn cờ thu gọn, rồi hiện hàng 4 của bảng. Không cần thêm trang.

#### Kiểm tra số liệu

Cả bốn bộ xác suất ở L01-6-04 đều đúng dưới giả thiết đang dùng.

- Ô 4 có xác suất thắng, hòa, thua lần lượt \(1/3,2/3,0\).
- Ô 6 có \(1/2,0,1/2\).
- Ô 8 có \(0,1/3,2/3\).
- Ô 9 có \(1/6,1/3,1/2\).

Hai cột kỳ vọng cũng đúng.

Tôi không trừ điểm riêng vì chưa có cây tính đầy đủ của ô 8 và ô 9. Hai hàng này không quyết định việc đổi nước tối ưu, và có thể kiểm tra được bằng đúng cách lập cây đã học.

### 5. L01-6-07, L01-6-08 — Làm rõ gán công và thăm dò

*Tiêu chí bị trừ — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.*

Bandit là một trong những trang tốt nhất về khung trình bày khái niệm. Trang có định nghĩa, ví dụ, phi ví dụ có lý do, hai tính chất và câu hỏi cần giải quyết.

Chỗ còn thiếu là sinh viên gặp từ “gán công” ở L01-6-07, rồi sang L01-6-08 được thông báo rằng bandit không cần gán công. Chưa có chỗ nào nói trực tiếp gán công là xác định vai trò của những hành động trước đối với kết quả về sau.

**Hình đề xuất cho L01-6-08**

Thay hai hàng hộp phía dưới bằng hai dải đối chiếu.

- Dải cờ dùng lại hình đã học ở L01-3-04. X 4 nhận 0, X 6 nhận 1. Một mũi tên cong từ phần thưởng cuối trở về X 4, nhãn “nước nào góp phần?”.
- Dải quảng cáo chỉ có một mũi tên từ B đến kết quả nhấp. Ngoặc dưới ghi “một lựa chọn”.
- Lượt hiện cuối làm mờ dải cờ và tô viền A, C chưa thử, cùng B đang được chọn.

Tên khái niệm nên xuất hiện ở lần giới thiệu đầu.

- Gán công (credit assignment).
- Thăm dò và khai thác (exploration–exploitation).

Có thể rút chữ ở định nghĩa hiện tại để dành chỗ cho hình.

> Định nghĩa. Mỗi lượt chọn một hành động trong cùng tình huống.
> Phân phối thưởng cố định, chưa biết. Các lượt độc lập.

Giữ nhãn tập hành động hữu hạn trong hình A, B, C.

Cũng nên rút tiêu đề hai dòng thành **“Bài toán chọn lặp lại một bước (multi-armed bandit)”**. Quan hệ “H3 · phần III” có thể thể hiện bằng cách lặp lại ô H3 màu cam ở góc hình, nối trực tiếp với sơ đồ trước.

### 6. L01-6-01, L01-6-02 — Làm hiện rõ thao tác xếp chính sách

*Tiêu chí bị trừ — Trực quan hóa, Liên kết ví dụ–toán.*

Ba ngoặc ở L01-6-01 đã giải thích kỳ vọng, lợi tức và phần thưởng. Thành phần duy nhất chưa có lời diễn giải tương ứng là \(\max_\pi\), cũng chính là phần mới quan trọng so với hàm giá trị ở mạch 4.

Nên tận dụng công thức để cho thấy ba thao tác theo đúng thứ tự đọc.

- Tô từng phần thưởng.
- Gom chúng thành lợi tức, rồi tô phép lấy kỳ vọng.
- Hiện phép lấy lớn nhất sau cùng, với nhãn “so sánh chính sách”.

L01-6-02 có thể thay dòng đầu bằng câu dễ đọc hơn.

> Lợi tức kỳ vọng phải xếp các chính sách đúng thứ tự mong muốn.

Ví dụ thoát mê cung và nhặt lon đã đủ trực quan. Không cần thêm một ví dụ số mới.

Ở L01-6-04, nên hiện hai mũi tên từ tiêu đề cột xuống ô thắng của từng cột ở lượt bấm cuối. Một mũi tên kết thúc tại hàng 6, một mũi tên kết thúc tại hàng 4. Như vậy, sinh viên nhìn thấy thứ tự thay đổi mà không phải dò toàn bảng.

### 7. L01-6-10 — Câu hỏi nên yêu cầu giải thích bằng một dấu hiệu nhận biết

*Tiêu chí bị trừ — Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh.*

Ba câu hỏi hiện tại kiểm tra đúng ba nội dung cần kiểm tra. Tuy nhiên, phần lời giải còn ngắn hơn yêu cầu “phân loại, giải thích”.

Đặc biệt, câu (a) trả lời “đặt sai: thưởng thắng” chủ yếu nêu cách sửa. Sinh viên vẫn có thể chưa nhận ra tại sao thưởng chiếu tướng là sai.

Có thể thay ba dòng đáp án bằng các câu sau, vẫn hiện lần lượt.

- (a) Đặt sai. Chiếu nhiều vẫn có thể thua.
- (b) Gặp khó. Giới hạn va chạm là ràng buộc.
- (c) H4, phần IV. Mạng xấp xỉ giá trị.

Mỗi dòng vừa phân loại vừa chỉ ra lý do. Có thể bỏ dòng “phân loại, giải thích” khỏi hộp lớn và chuyển yêu cầu vào tiêu đề hoặc thu gọn hộp để dành diện tích cho ba đáp án.

### 8. L01-6-13 — Tận dụng hình để khóa lại bài tập tổng hợp

*Tiêu chí bị trừ nhẹ — Trực quan hóa.*

Lời giải chính xác và đã chia bốn lượt bấm hợp lý. Tuy nhiên, trang có nhiều khoảng trắng trong khi bàn cờ nằm ở trang trước.

Nên giữ lại bàn \(p''\) ở bên trái giống L01-6-12.

- Khi giải (a), tô viền ba ô hợp lệ.
- Khi giải (b), đánh dấu ô 5 đã có quân.
- Khi giải (c), đặt X vào ô 6 và tô đường 3–6–9.
- Khi giải (d), giữ nguyên đường thắng, làm nổi hai cách chấm đều cho điểm thắng bằng 1.

Có thể rút lời giải thành các nhãn ngắn bên cạnh hình. Sinh viên sẽ thấy đồng thời hành động, kết quả, phần thưởng và trạng thái kết thúc.

---

## Mạch dẫn dắt và phương án bố trí lại

### Những chỗ đã liền mạch

L01-6-01 đến L01-6-05 hiện tạo thành một chuỗi có lý do rõ ràng.

1. Mục tiêu bằng lời cần được diễn đạt bằng phần thưởng.
2. Một số mục tiêu có cách diễn đạt đơn giản.
3. Cùng một trò chơi có thể có nhiều cách hiểu về kết quả tốt.
4. Đổi cách chấm làm thay đổi lựa chọn.
5. Nếu giữ nguyên mục tiêu mà chấm sai thì tác tử có thể khai thác kẽ hở.

Đặc biệt, câu cuối L01-6-04 “Cả hai hợp lệ: hai mục tiêu” là một điểm dừng rất có giá trị. Nó chuẩn bị cho sự chuyển sang phần thưởng đặt sai ở trang kế tiếp.

### Những chỗ còn lệch hoặc thiếu cầu nối

**L01-6-05 → L01-6-06 — Mạch dẫn dắt**

Từ một ví dụ sửa được bằng thay phần thưởng, sinh viên chuyển thẳng sang kết luận không có phần thưởng nào đủ.

Nên dùng hai câu đối xứng để chuyển trang.

- Cuối L01-6-05 dùng “Đổi phần thưởng có thể sửa sai.”
- Đầu L01-6-06 dùng “Có mục tiêu mà đổi thưởng vẫn chưa đủ.”

Sau đó mới trình bày phân loại giới hạn.

**L01-6-06 → L01-6-07 — Mạch dẫn dắt, Ý đồ của mạch**

Vừa chỉ ra giả thuyết gặp khó, trang sau lập tức nói về hệ quả của giả thuyết. Sinh viên có thể thắc mắc vì sao vẫn tiếp tục sử dụng nó.

Nên thay tiêu đề hoặc dòng dẫn của trang sơ đồ bằng phát biểu có điều kiện.

> Khi biểu diễn được mục tiêu, cần tìm chính sách tối ưu.

Câu này làm rõ giả thiết đang được sử dụng trở lại và chuẩn bị cho sơ đồ bảy phần.

**L01-6-07 → L01-6-08 → L01-6-09 — Mạch dẫn dắt**

Bandit đã có lý do xuất hiện nhờ tiêu đề mới. Điểm trừ lần trước về việc chen ngang đã được khắc phục phần lớn.

Tuy nhiên, lặp lại toàn bộ sơ đồ còn chiếm một trang trong khi phản ví dụ quan trọng ở L01-6-06 thiếu chỗ trình bày.

### Phương án giữ nguyên 14 trang

Toàn bài có \(7+14+11+16+4+14+6=72\) trang, đúng trần.

Tôi đề xuất thay đổi trong phạm vi mạch như sau.

- **L01-6-00 đến L01-6-05:** giữ thứ tự, sửa các chi tiết đã nêu.
- **L01-6-06:** giữ bảng so sánh và hình ghi hướng trước.
- **Vị trí L01-6-07:** dùng cho phản ví dụ chính sách trộn ở \(p'\).
- **Vị trí L01-6-08:** đặt sơ đồ gộp hệ quả và bảy phần, hiện dần cột cuối.
- **Vị trí L01-6-09:** đặt bandit như trường hợp cụ thể của H3 vừa xuất hiện.
- **L01-6-10 đến L01-6-13:** giữ phần câu hỏi, bài tập và lời giải.

Trình tự mới hoàn thành phần phân tích giới hạn trước khi chuyển sang các hệ quả, sau đó dùng một trường hợp đơn giản để minh họa bài toán con.

Không cần tăng số trang, thêm thuật toán hay thêm ví dụ tính tay khác.

## Kiểm tra theo khung khái niệm và luật cố định

- **L01-6-00:** có đủ năm cụm kiến thức. Không trừ vì thiếu dòng luận điểm.
- **L01-6-01 đến L01-6-06:** đã có định nghĩa, ví dụ, liên hệ thực tế có nguồn và phân loại thất bại. Phi ví dụ về giới hạn biểu diễn còn thiếu lập luận ở hai hàng.
- **L01-6-07 đến L01-6-09:** có phân loại nguồn thông tin và liên hệ với cấu trúc học phần. Cần giảm tải thuật ngữ mới và làm rõ gán công.
- **L01-6-10:** có câu hỏi nhanh và lời giải hiện dần.
- **L01-6-11:** có bài tập không kèm lời giải trên mặt trang.
- **L01-6-12, L01-6-13:** bài tập tổng hợp có lời giải đúng vị trí cuối mạch nội dung cuối.
- **L01-6-03, L01-6-04:** mỗi trang có hai khối công thức hiển thị. Các đề xuất sửa công thức nên thay ngay trong hai khối hiện hữu.
- **L01-6-08:** phần định nghĩa đã gần 30 âm tiết trước khi tính nhãn hình dài. Cần rút chữ khi bổ sung thuật ngữ. Đây là nhận xét về nguy cơ vượt mật độ, chưa phải kết quả chạy `deck_lint.py`.

Không trừ điểm vì thiếu thuật toán, mã giả, chạy tay thuật toán, sai phân thời gian hoặc chiến lược thăm dò cụ thể. Trong phạm vi bài mở đầu, mạch đã có đủ đối tượng khái niệm cần thiết.

## Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo chỉ có thể khắc phục bằng cách vi phạm luật cố định.

Không yêu cầu bổ sung cây riêng cho hai nước 8 và 9 ở L01-6-04. Nếu muốn sinh viên luyện thêm cách liệt kê diễn biến, hai hàng này có thể trở thành câu tự kiểm tra trong tệp bài tập hiện có.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9. L01-6-01 đến L01-6-05 cho thấy rõ vấn đề và lý do cần giải quyết, nhưng L01-6-06 → L01-6-07 còn thiếu điều kiện để quay lại sử dụng giả thuyết. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Sinh viên kể được cách mã hóa, sửa thưởng và bài toán bandit, nhưng chưa tự giải thích được chính sách trộn ở L01-6-06 và gán công ở L01-6-07. |
| Mạch dẫn dắt | 8 | Mốc 8. Chuỗi ví dụ cờ và phần thưởng đặt sai đã liền mạch, vị trí bandit có lý do, nhưng L01-6-07 và L01-6-09 còn lặp và bước chuyển từ giới hạn sang hệ quả còn đột ngột. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9. Cây L01-6-03, sơ đồ L01-6-05 và hình lịch sử L01-6-06 mang được ý chính, còn giới hạn do ràng buộc và thao tác xếp chính sách chưa được thể hiện đủ trực quan. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9. L01-6-01 đến L01-6-04 đã nối được công thức với phần lớn số liệu, nhưng nhánh thắng của ô 4 và sự khác nhau giữa phạt thua với giảm xác suất thua ở L01-6-05 còn cần suy thêm. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Việc đổi mã hóa làm đổi nước có hình và phép tính rõ ràng, nhưng kết luận về giới hạn biểu diễn ở L01-6-06 chưa có phản ví dụ và lập luận đủ sức thuyết phục. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9. L01-6-07 đến L01-6-09 đã nối đủ bảy hệ quả với bảy phần và minh họa H3, nhưng nguồn gốc của một số bài toán con từ công thức vẫn chưa hoàn toàn rõ. |
