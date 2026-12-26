# Nhận xét của Codex: mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01 (2026-12-27)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `2645f0d` cộng thay đổi chưa commit; 16 trang (L01-4-00, L01-4-01, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-4-11, L01-4-12, L01-4-13, L01-4-14, L01-4-15).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-26-vong1.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Chính sách, hàm giá trị và mô hình" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/4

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
Ảnh đính kèm là 16 trang của phần này, đúng thứ tự trình chiếu (L01-4-00, L01-4-01, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-4-11, L01-4-12, L01-4-13, L01-4-14, L01-4-15), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét mạch 4 — Chính sách, hàm giá trị và mô hình

## Kể lại như sinh viên

### 1. Ý đồ của phần này

X phải chọn nước khi chưa biết lợi tức của ván, nên cần một quy tắc chọn nước ở mọi thế cờ. Muốn biết quy tắc nào tốt hơn, X cần đánh giá lợi tức kỳ vọng khi chơi theo từng quy tắc. Nếu biết trước môi trường sẽ phản hồi thế nào, X còn có thể xét các khả năng trước khi chọn, nhưng dự báo sai có thể khiến X bỏ qua nước tốt nhất.

Tôi kể được ba câu này từ L01-4-01, L01-4-05, L01-4-09 và L01-4-12. Chúng cũng trả lời được điều còn bỏ ngỏ ở cuối mạch 3, khi một ván chưa đủ để đánh giá nước 4.

### 2. Các khái niệm và cách sử dụng

Bài này không dạy thuật toán. Tôi học được ba thành phần của tác tử, cách dùng chúng để so sánh các nước đi và hai cách tiếp cận khi có hoặc không có mô hình.

#### Chính sách — L01-4-01 đến L01-4-03

**Ý tưởng.** Quy định trước cách chọn hành động tại mỗi trạng thái có thể gặp.

Khi đến lượt, X nhìn thế cờ, xác định những ô còn trống, rồi chọn một ô theo các xác suất mà chính sách quy định.

Ở thế cờ \(q\), có hai ô trống là 6 và 9.

- \(\pi_u\) chọn đều hai ô.
- \(\pi_w\) ưu tiên nước thắng ngay, nên chọn ô 6.
- \(\pi_d\) ưu tiên thắng, rồi chặn, nên cũng chọn ô 6.

Nhờ có chính sách, X có cách ra quyết định trước khi biết kết quả ván.

Tôi nhận ra ba phi ví dụ. Chọn ô 5 là sai vì ô đã có quân. Gán cho hai ô xác suất 0,6 mỗi ô là sai vì tổng vượt quá 1. Chọn ô O định đánh cần biết một thông tin không có trong thế cờ.

#### Chính sách tất định — L01-4-04

**Ý tưởng.** Ở mỗi trạng thái, chính sách chỉ định duy nhất một hành động.

Tôi nhìn bảng ở \(q\) thì thấy hai chính sách \(\pi_w\) và \(\pi_d\) chọn giống nhau. Đến \(p\), không có nước thắng ngay, nên \(\pi_w\) chọn đều bốn ô, còn \(\pi_d\) chặn ở ô 9.

Vì thế, chỉ nhìn một thế cờ chưa đủ để kết luận một chính sách là tất định. Chính sách tất định vẫn biểu diễn được bằng phân phối xác suất, với toàn bộ xác suất dành cho một hành động.

**Không rút ra được từ trang chiếu** (L01-4-01, L01-4-04) một cách hoàn toàn chắc chắn trường hợp \(\pi_d\) không có nước thắng và cũng không có nước cần chặn. Tôi đoán rằng khi ấy X chọn ô trống nhỏ nhất.

#### Hàm giá trị và cách tính bằng liệt kê — L01-4-05 đến L01-4-08

**Ý tưởng.** Đánh giá một thế cờ bằng lợi tức trung bình của những ván bắt đầu từ đó khi X theo một chính sách đã xác định.

Tôi làm như sau.

1. Xuất phát từ \(q\), liệt kê những diễn biến có thể xảy ra.
2. Nếu X đánh ô 6 thì thắng. Nếu X đánh ô 9 thì O chỉ còn ô 6, ván hòa.
3. Với từng chính sách, xem mỗi diễn biến có khả năng xảy ra bao nhiêu.
4. Lấy trung bình lợi tức theo những khả năng ấy.

X chọn đều thì thắng một nửa số ván về mặt xác suất. X ưu tiên thắng hoặc dùng chính sách tất định đã cho thì luôn thắng.

Cách này giải quyết được vấn đề một ván riêng lẻ chưa đủ để đánh giá thế cờ. Nó xét cả những diễn biến có thể xảy ra.

Tôi cũng hiểu vì sao phần thưởng bằng 0 ngay sau nước 4 chưa phải giá trị của thế cờ. Ván còn có thể tiếp tục và X có thể thắng sau đó. Nói giá trị của \(q\) bằng một nửa mà không nói X chơi theo chính sách nào thì thiếu dữ kiện.

Ví dụ robot cho thấy giá trị không nhất thiết là xác suất thắng. Robot xuất phát xa rác hơn phải trả nhiều chi phí di chuyển hơn, nên giá trị thấp hơn.

#### So sánh các nước đi bằng kỳ vọng — L01-4-09

**Ý tưởng.** Thử cố định từng nước đầu của X, xem O có thể đáp thế nào, rồi so sánh kết quả trung bình.

Ở \(p\), mỗi lần cố định một nước của X thì O còn ba ô để chọn, với khả năng bằng nhau. Sau khi O đáp, X ưu tiên nước thắng ngay.

- X đánh ô 4 thì chỉ thắng trong một trong ba trường hợp.
- X đánh ô 1 hoặc 6 thì thắng trong hai trường hợp.
- X đánh ô 9 thì thắng trong cả ba trường hợp.

Vì vậy, nước chặn ở ô 9 tốt nhất. Đây chính là nước mà \(\pi_d\) chọn.

Khác với phép tính ở \(q\), tại đây tôi cố định nước đầu để xem riêng ảnh hưởng của cách O đáp. Nếu quay lại cho X chọn đều bốn nước đầu, tôi lấy trung bình bốn kết quả và được xác suất thắng hai phần ba.

Tôi hiểu mục đích của bốn phép tính này rõ hơn sau khi xem L01-4-12.

**Không rút ra được từ trang chiếu** (L01-4-09) ngay tại bước này vì sao kết luận về một nước đầu, với điều kiện X chơi tiếp theo \(\pi_w\), cũng cho phép kết luận về giá trị của toàn bộ chính sách \(\pi_d\). Tôi phải quay lại quy tắc chọn nước và tự kiểm tra các lượt tiếp theo.

#### Mô hình — L01-4-10, L01-4-11

**Ý tưởng.** Từ tình huống hiện tại và hành động định thực hiện, dự báo điều môi trường sẽ trả lại sau một bước.

Ở \(p\), X dự định đánh ô 4. Mô hình cho biết O có thể đánh ô 1, 6 hoặc 9, mỗi ô có khả năng một phần ba. Nếu O đánh ô 1, X nhận thưởng 0 và chuyển sang \(q\). X đánh ô 6 để thắng là quyết định tiếp theo, nằm ngoài dự báo vừa rồi.

Tôi hiểu bản luật X giữ thuộc tác tử, còn luật thực sự chi phối ván cờ thuộc môi trường. Bản luật có thể được cho sẵn. Dự báo cũng có thể học từ những lần quan sát trước, như robot trượt đến đúng ô dự định chín lần trong mười lần thử.

Hàm giá trị và chính sách đều là phi ví dụ của mô hình. Một cái trả về lợi tức kỳ vọng, cái kia cho biết xác suất chọn hành động, trong khi mô hình phải dự báo phản hồi của môi trường.

**Không rút ra được từ trang chiếu** (L01-4-11) đầy đủ đầu ra của hai mô hình trong bảng. “Cho sẵn” cho biết nguồn gốc của mô hình, còn ví dụ robot chỉ cho biết xác suất tới ô 3. Tôi chưa thấy phần thưởng và khả năng còn lại trong ví dụ robot.

#### Lập kế hoạch — L01-4-12

**Ý tưởng.** Dùng mô hình để xét các diễn biến tương lai trước khi thực sự hành động.

X xét từng nước, dùng mô hình dự báo O sẽ đáp ra sao, xét tiếp kết quả của ván rồi chọn nước có kỳ vọng lớn nhất.

Nếu mô hình cho rằng O luôn đánh ô nhỏ nhất, X thấy cả bốn nước đều dẫn đến thắng. X chọn ô 1 khi các kết quả bằng nhau. Nhưng O thật có thể đánh ô 9 và thắng ngay. Vì thế X chỉ thắng với xác suất hai phần ba, trong khi đánh ô 9 bảo đảm thắng.

Tôi thấy được vì sao mô hình sai có thể làm quyết định kém đi. Nó bỏ sót một khả năng quan trọng của môi trường.

**Không rút ra được từ trang chiếu** (L01-4-12) một phi ví dụ trực tiếp của lập kế hoạch. Tôi phải đọc tiếp L01-4-13 rồi suy ra rằng chọn theo giá trị đã học mà không xét trước phản hồi của môi trường là một cách khác.

#### Có mô hình, phi mô hình và nhu cầu thăm dò — L01-4-13 đến L01-4-15

**Ý tưởng.** Khi có mô hình, tác tử có thể xét trước các khả năng. Khi học trực tiếp từ tương tác, tác tử cần kinh nghiệm về những hành động khác nhau.

AlphaGo có mạng đề xuất nước, mạng đánh giá và luật cờ vây để xét trước. DQN đánh giá từng lệnh và có thể chọn lệnh được đánh giá cao nhất mà không cần mô phỏng trước môi trường.

Bài tập cuối làm tôi nghĩ đến một khó khăn. Nếu chỉ chọn nước đang được đánh giá cao nhất, X có thể không bao giờ thử một nước tốt bị đánh giá thấp ban đầu.

**Không rút ra được từ trang chiếu** (L01-4-15) X chuyển từ bảng xác suất thắng của từng **thế cờ** sang ước lượng của từng **nước đi** bằng cách nào. Tôi chưa biết X đang lưu kết quả cho thế cờ nào, hoặc có xét trước phản hồi của O hay không.

### 3. Ý nghĩa các công thức chính

#### Phân phối xác suất của chính sách — L01-4-01 đến L01-4-03

\[
\pi(a\mid s)\geq 0\quad\forall a\in\mathcal A(s),
\qquad
\sum_{a\in\mathcal A(s)}\pi(a\mid s)=1.
\]

- \(s\) là trạng thái đang xét.
- \(\mathcal A(s)\) là tập hành động hợp lệ ở trạng thái đó.
- \(a\) là một hành động trong tập.
- \(\pi(a\mid s)\) là xác suất X chọn hành động ấy khi ở \(s\).
- Điều kiện đầu loại xác suất âm. Điều kiện sau bảo đảm tổng xác suất của tất cả lựa chọn hợp lệ bằng 1.

Tại \(q\), \(\mathcal A(q)=\{6,9\}\). Chính sách đều cho tổng \(\tfrac12+\tfrac12=1\). Phân phối \(0{,}6+0{,}6=1{,}2\) bị loại.

Tôi dùng hai điều kiện này để kiểm tra một quy tắc chọn nước có hợp lệ hay không.

#### Biểu diễn chính sách tất định — L01-4-04

\[
\pi(a\mid s)=
\begin{cases}
1,&a=\pi(s),\\
0,&a\ne\pi(s).
\end{cases}
\]

Ở đây \(\pi(s)\) là hành động duy nhất được chỉ định. Khi xét một hành động \(a\), nếu nó trùng với hành động được chỉ định thì xác suất là 1, còn lại bằng 0.

Ở \(p\), \(\pi_d\) chọn ô 9, nên bốn xác suất theo thứ tự ô 1, 4, 6, 9 là \(0,0,0,1\). Các số này thỏa mãn cả hai điều kiện của một phân phối.

Tôi hiểu bằng công thức lẫn hình tập hợp vì sao chính sách tất định là trường hợp con của chính sách ngẫu nhiên.

#### Giá trị của trạng thái — L01-4-06, L01-4-07

\[
v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s].
\]

- \(S_t=s\) xác định các ván đang xét có trạng thái \(s\) tại thời điểm \(t\).
- \(G_t\) là tổng phần thưởng còn nhận từ thời điểm đó đến hết lượt.
- \(\mathbb E_\pi\) lấy trung bình lợi tức theo xác suất các diễn biến khi X theo \(\pi\), với luật môi trường cố định.
- \(v_\pi(s)\) là số dùng để đánh giá trạng thái ấy dưới chính sách đã chọn.

Ở \(q\), với \(\pi_u\),

\[
v_{\pi_u}(q)=\tfrac12\cdot1+\tfrac12\cdot0=\tfrac12.
\]

Mỗi tích gồm xác suất xảy ra một diễn biến và lợi tức của diễn biến ấy. Đổi sang \(\pi_w\) hoặc \(\pi_d\), hai xác suất trở thành 1 và 0, nên giá trị bằng 1.

Tôi hiểu ở \(q\) sự ngẫu nhiên đến từ X. Tại \(p\), O cũng có thể tạo ra sự ngẫu nhiên.

**Không rút ra được từ trang chiếu** (L01-4-06, L01-4-09) một cách trực tiếp cách hai nguồn xác suất cùng tham gia vào chính phép lấy trung bình \(\mathbb E_\pi\). Tôi phải ghép bảng phân phối ở \(p\) của L01-4-04 với cây ở L01-4-09.

#### Giá trị bằng xác suất thắng — L01-4-08

Với cách thưởng đang dùng, chỉ ván thắng cho lợi tức 1, mọi kết quả khác cho lợi tức 0. Vì vậy, khi lấy trung bình, chỉ xác suất của những ván thắng còn đóng góp.

Dựa vào công thức kỳ vọng đã học ở L01-1-02, tôi viết lại được

\[
\mathbb E_\pi[G_t\mid S_t=s]
=1\cdot\Pr_\pi(\text{thắng}\mid s)
 +0\cdot\Pr_\pi(\text{không thắng}\mid s).
\]

Đây là lý do có thể đọc bảng tỉ lệ thắng như một bảng ước lượng giá trị.

#### Bốn kỳ vọng ở \(p\) — L01-4-09

Mỗi nhánh của O mang xác suất một phần ba. Các số 1 và 0 ở cột kết quả cho biết X có thắng khi chơi tiếp hay không.

Ví dụ, sau X đánh ô 4, ba kết quả là 1, 0, 0. Kỳ vọng bằng một phần ba.

Nếu X cũng theo \(\pi_w\) ngay từ đầu thì bốn nước đầu có cùng xác suất. Ghép với L01-4-04, tôi suy ra

\[
v_{\pi_w}(p)
=\tfrac14\left(\tfrac13+\tfrac23+\tfrac23+1\right)
=\tfrac23.
\]

Trang có kết quả của phép tính này ở cuối hình. Dòng thay số trên là phần tôi phải tự ghép lại.

#### Đầu vào và đầu ra của mô hình — L01-4-10

\[
(S_t,A_t)\longrightarrow(S_{t+1},R_{t+1}).
\]

Trạng thái hiện tại và hành động dự định thực hiện là đầu vào. Trạng thái tiếp theo và phần thưởng ngay sau hành động là đầu ra. Nếu có nhiều khả năng, mô hình cho biết xác suất của chúng.

Ví dụ, từ \(S_0=p\), chọn \(A_0=4\), có xác suất một phần ba chuyển đến \(S_1=q\) và nhận \(R_1=0\).

Kết quả \(G_0=1\) của ván thắng còn phụ thuộc vào nước X đánh tiếp. Khung nét đứt trên hình giúp tôi phân biệt được hai phạm vi này.

---

## Đánh giá chung sau chỉnh sửa

**Bản này tiến bộ rõ nhất ở chỗ sinh viên đã nhìn thấy tác dụng của các phép tính.** Trước đây, bốn kỳ vọng ở \(p\) dừng ở bốn con số. Bây giờ, sinh viên thấy nước nào tốt nhất, mô hình sai bỏ sót diễn biến nào và cái giá của quyết định sai là bao nhiêu.

Ba trang sửa thành công nhất là **L01-4-07, L01-4-09 và L01-4-12**. Ba trang cần ưu tiên sửa tiếp là **L01-4-11, L01-4-09 và L01-4-15**.

Tôi lấy 16 ảnh làm bản chính, dùng `mach.md` để đối chiếu công thức và lượt bấm, `cac-mach-khac.md` để xác định kiến thức đã học và `nhan-xet-truoc.md` để kiểm tra từng đề xuất cũ. Trang web không truy cập được qua công cụ duyệt trong lần đánh giá này, nên các nhận xét về bố cục dựa trên ảnh hiện tại do tác giả cung cấp.

Cả bài có 72 trang, gồm 56 trang thuộc các mạch khác và 16 trang của mạch 4. Mọi đề xuất dưới đây giữ nguyên số trang.

## Đối chiếu với nhận xét lần trước

### Những đề xuất đã thực hiện tốt

**L01-4-01, L01-4-02 — Đưa tập hành động hợp lệ vào ví dụ và gọi tên trong định nghĩa.**

Đã thực hiện đầy đủ. Sinh viên gặp \(\mathcal A(q)=\{6,9\}\) trên một bàn cờ cụ thể trước khi đọc \(\mathcal A(s)\) trong định nghĩa tổng quát. Gạch đầu dòng “tập hành động hợp lệ” giải quyết đúng khoảng trống của bản trước.

**L01-4-04 — Làm rõ quan hệ giữa hai lớp chính sách.**

Đã thực hiện tốt. Hai nhãn “ở p: bốn ô” và “luôn một ô” giúp sinh viên hiểu vị trí của \(\pi_w\) và \(\pi_d\) trong hai elip. Trình tự hiện bảng ở \(q\), sau đó ở \(p\), cuối cùng mới hiện quan hệ tập hợp là một lựa chọn sư phạm tốt.

**L01-4-05 — Gắn xác suất của từng chính sách vào hình.**

Đã thực hiện đầy đủ. Hai nhánh mang các xác suất khác nhau cho thấy ngay lý do cần hàm giá trị. Trang này có chức năng riêng và đáng được giữ lại.

**L01-4-07 — Giữ cả ba hàng xác suất trong trạng thái cuối.**

Đã thực hiện rất tốt. Sinh viên xem bản in vẫn đối chiếu được cả ba chính sách với hai nhánh. Các lượt bấm 1–3 thay đổi trọng tâm bằng cách tô sáng, đồng thời hiện phép tính tương ứng. Lượt bấm 4 nêu giới hạn của việc liệt kê.

Đây là trang có sự phối hợp tốt nhất giữa hình, công thức và lượt bấm trong mạch.

**L01-4-08 — Giải thích vì sao giá trị là xác suất thắng.**

Đã thực hiện đủ. Dòng \(G\in\{0,1\}\), kết hợp với quy ước thưởng và công thức ở L01-1-02, cho phép sinh viên tự suy ra kết quả. Không cần thêm một trang chứng minh.

**L01-4-10 — Vẽ đủ ba khả năng và đặt mô hình trong tác tử.**

Đã thực hiện tốt. Ba nhánh xác suất một phần ba đã xuất hiện. Khung một bước bao quanh dự báo, trong khi nước X thắng và lợi tức cuối ván nằm bên ngoài. Đây là cải tiến có giá trị hơn việc chỉ bổ sung lời giải thích bằng chữ.

**L01-4-12 — Làm rõ lập kế hoạch và định lượng hậu quả của mô hình sai.**

Đã thực hiện gần như đầy đủ. Tên cột mới dễ hiểu, hình có quy tắc chọn lớn nhất, trường hợp bằng nhau, nhánh O 9 bị bỏ sót và mức giảm xác suất thắng từ 1 xuống \(2/3\).

Tôi đồng ý với cách sửa hiện tại, trong đó lập kế hoạch là khái niệm mới, còn mô hình sai là ví dụ minh họa giới hạn của nó. Không còn lý do trừ điểm vì trang này mang hai khái niệm mới như nhận xét trước.

### Những đề xuất đã thực hiện một phần

**L01-4-03 — Gắn từng phi ví dụ với thuộc tính thiếu.**

Đã đổi tên cột và ghép đúng ba thuộc tính. Tuy nhiên, cột cuối mới gọi tên điều kiện, chưa chỉ ra bằng chứng vi phạm ngay trên trang. Đặc biệt, “hợp lệ” dưới tiêu đề “Thuộc tính thiếu” vẫn khiến người đọc phải tự diễn dịch.

**L01-4-09 — Dùng bốn kỳ vọng để chọn nước.**

Đã thực hiện phần quan trọng nhất. Ô 9 được viền vàng, kết luận đã xuất hiện và hình có trung bình \(2/3\) của \(\pi_w\).

Phần còn thiếu là đường nối giữa ba đại lượng khác nhau gồm kỳ vọng khi cố định một nước đầu, giá trị của chính sách chọn đều bốn nước đầu và giá trị của chính sách chọn ô 9. Đây là điểm cần hoàn thiện nhất về liên kết ví dụ với toán.

**L01-4-11 — Giải quyết hai mâu thuẫn với mạch 2.**

Cả hai mâu thuẫn cũ đã được xử lý.

- “Bản luật, \(\sigma\) X giữ” phân biệt được bản dự báo trong tác tử với luật thật của môi trường.
- “Robot trượt (biến thể)” cho biết đây là thay đổi giả thiết so với robot tất định trước đó.

Đề xuất dùng luôn dữ liệu các ván cờ để minh họa mô hình học được chưa được thực hiện. Việc giữ robot vẫn hợp lệ, nhưng bảng hiện tại phát sinh vấn đề khác về ý nghĩa của các cột.

**L01-4-13 — Sửa cách mô tả DQN và nối sang thăm dò.**

Đã thay “lợi tức từng lệnh” bằng “lợi tức kỳ vọng từng lệnh”, đồng thời làm rõ việc lựa chọn dựa trên giá trị. Câu “phải thử lệnh khác” cũng đã tạo được một liên hệ với bài tập cuối.

Vẫn cần giải thích vì sao phải thử, và phân biệt lựa chọn tham lam với toàn bộ quá trình học của DQN.

**L01-4-14 — Giải thích vì sao hai đáp án còn lại sai.**

Đã bổ sung lý do loại trừ. Tuy nhiên, cụm “không dự báo” quá rộng. Giá trị cũng là một dự báo về lợi tức tương lai. Điểm phân biệt nằm ở đối tượng được dự báo và khoảng thời gian dự báo.

### Đề xuất cũ còn đáng thực hiện

**L01-4-11 — Hình so sánh đầu vào và đầu ra của ba thành phần.**

Bản hiện tại vẫn dùng bảng chữ. Sau khi xem cả mạch đã sửa, tôi cho rằng đề xuất hình này nên được nâng từ tùy chọn thành ưu tiên cao. Nó có thể giải quyết đồng thời việc phân biệt các khái niệm, củng cố sơ đồ tác tử và chuẩn bị cho câu hỏi L01-4-14.

---

## Những điểm cần sửa tiếp, theo thứ tự ưu tiên

### 1. L01-4-11 — Bảng ví dụ của mô hình chưa kiểm tra đúng định nghĩa

**Tiêu chí bị trừ — Hiểu trực quan thuật toán; Liên kết ví dụ–toán; Trực quan hóa.**

Định nghĩa ở trang trước rất rõ. Mô hình nhận trạng thái và hành động, trả về trạng thái tiếp theo và phần thưởng hoặc phân phối của chúng.

Nhưng bảng hiện tại có ba kiểu thông tin nằm lẫn trong các cột.

- “Cho sẵn” nằm dưới cột “Trả về”, dù đây là nguồn gốc của mô hình.
- “Học được” nằm dưới cột “Mô hình?”, trong khi những hàng khác trả lời có hoặc không.
- “Ô 3: 0,9” chỉ thể hiện một phần dự báo chuyển trạng thái.

Một sinh viên đang cố học cách nhận diện mô hình từ đầu vào và đầu ra sẽ khó dùng bảng này như một quy tắc kiểm tra.

**Đề xuất thay bảng bằng hình ba hàng, dùng lại đúng thế cờ đang học.**

Mỗi hàng có một đầu vào, một hộp thực hiện chức năng và một đầu ra. Ba hộp đặt trong cùng một khung tác tử, giữ màu tím, lục lam và lục như các trang trước.

- **Chính sách**, đầu vào là bàn \(q\), đầu ra là ô 6 với xác suất 1 và ô 9 với xác suất 0, theo \(\pi_w\).
- **Giá trị**, đầu vào là bàn \(q\) dưới \(\pi_w\), đầu ra là 1, ghi ngắn “lợi tức kỳ vọng”.
- **Mô hình**, đầu vào là bàn \(p\) cùng nước X 4, đầu ra là ba nhánh O 1, O 6, O 9, mỗi nhánh \(1/3\). Nhánh O 1 nối tới \(q\) và thưởng 0. Hai nhánh còn lại dùng bàn cờ thu gọn hoặc hình kết thúc tương ứng.

Hai hàng đầu có thể làm mờ khi nhấn mạnh hàng mô hình. Chú thích ngắn dưới hình:

> Mô hình có thể cho sẵn hoặc học từ các ván đã chơi.

Có thể hiện thêm nhãn “đếm nước O” ở hàng cuối khi giảng về mô hình học được.

Hình này dùng lại toàn bộ số liệu của ví dụ chung. Sinh viên nhìn thấy cùng một con số 1 nhưng hiểu được ba nghĩa khác nhau của xác suất chọn, lợi tức kỳ vọng và xác suất một phản hồi.

Quan trọng hơn, nó nối lại L01-1-07, nơi X chỉ biết O qua các ván đã chơi. Từ đó xuất hiện tự nhiên bài toán con **học cách dự báo môi trường từ kinh nghiệm**.

### 2. L01-4-09 — Phân biệt đánh giá một nước với đánh giá một chính sách

**Tiêu chí bị trừ — Hiểu trực quan thuật toán; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán.**

Đây là chỗ có nhiều kiến thức nhất trong một hình.

Sinh viên vừa học \(v_\pi(s)\), tức giá trị của một trạng thái dưới một chính sách. Sang trang này, mỗi hàng lại là kết quả khi **ấn định nước đầu**, sau đó mới cho X theo \(\pi_w\).

Đến kết luận, trang dùng cụm “nước chặn \(\pi_d\)”. Cách viết này dễ làm sinh viên đồng nhất chính sách với hành động.

Tôi đã kiểm tra lại cả bốn trường hợp. Các số \(1/3,2/3,2/3,1\) đều đúng. Vấn đề nằm ở cách giải thích chúng.

**Đề xuất giữ cây hiện có, sửa cách trình bày kết quả ở cuối cây.**

- Giữ hàng X 4 xuất hiện đầu tiên, vì sinh viên đã biết ba diễn biến ở L01-3-09.
- Sau khi hiện đủ bốn hàng, thêm một ngoặc gom bốn ô kỳ vọng với nhãn “X chọn đều”.
- Từ ngoặc đó nối tới ô \(v_{\pi_w}(p)=2/3\).
- Từ hàng X 9 nối riêng tới ô \(v_{\pi_d}(p)=1\), kèm nhãn “luôn chặn ô 9” tại \(p\).

Hai kết quả xuất hiện cùng một lượt bấm cuối để sinh viên nhìn thấy phép so sánh.

Thay phần chữ bên trái bằng các câu ngắn:

> Ở \(p\), cố định nước đầu. O chọn đều, X tiếp tục theo \(\pi_w\).
>
> **Kết luận:** Ô 9 tốt nhất. \(\pi_d\) chọn ô 9.

Chuyển ý “tính trước cần luật và cách O chọn” thành nhãn ngắn tại nhóm nhánh O hoặc giữ ở lượt cuối sau khi rút gọn phần chữ khác.

**Một chi tiết quan trọng của hình.** Ở hàng X 9, ghi các nước thắng tiếp theo của X ngay cạnh ba kết quả.

- O 1 → X 6 thắng.
- O 4 → X 1 hoặc 6 thắng.
- O 6 → X 1 thắng.

Nhờ đó, sinh viên tự kiểm tra được rằng cả \(\pi_w\) và \(\pi_d\) đều thắng ở lượt tiếp theo. Việc chuyển từ kết quả khi cố định nước đầu sang giá trị của \(\pi_d\) trở nên có căn cứ.

Không cần đưa thêm ký hiệu hàm giá trị hành động vào bài mở đầu.

### 3. L01-4-15 — Bài tập chuyển đối tượng ước lượng giữa chừng

**Tiêu chí bị trừ — Mạch dẫn dắt; Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán.**

Đề hiện viết:

> X ước lượng xác suất thắng của từng thế cờ.

Sau đó lại nói:

> X tham lam luôn chọn nước ước lượng cao nhất.

Sinh viên đã học hàm giá trị của trạng thái. Từ bảng đó, làm thế nào biết nước nào có ước lượng cao nhất khi O còn có thể đáp theo nhiều cách?

Đây chính là điều L01-4-09 vừa phải dùng mô hình để giải quyết. Vì vậy, sự chuyển đổi âm thầm ở bài tập dễ làm mất ranh giới giữa hai cách tiếp cận.

Ngoài ra, câu “X tham lam học tốt hơn hay kém hơn X thăm dò?” quá rộng. Đáp án còn phụ thuộc vào ước lượng ban đầu, kinh nghiệm thu được và cách đánh giá việc học.

**Đề xuất sửa ngay đề bài, dùng lại thế cờ \(p\).**

> Ở \(p\), X ước lượng tỉ lệ thắng sau từng nước đầu. O chơi cố định.
>
> X tham lam chọn nước có ước lượng cao nhất. X thăm dò đôi khi thử nước khác.
>
> a. Ô 9 bị đánh giá thấp. X tham lam có thể bỏ qua mãi không?
>
> b. Thăm dò giúp gì, có thể mất gì?

Đề mới có khoảng 57 âm tiết theo cách đếm thông thường, nằm trong trần 60 của trang bài tập. Cần kiểm tra lại bằng `deck_lint.py` khi đưa vào nguồn.

Điểm hay của việc dùng ô 9 là sinh viên đã biết nó tốt nhất ở L01-4-09. Bài tập lúc này đặt ra một vấn đề cụ thể và có sức thuyết phục: **nước tốt nhất có thể đã tồn tại nhưng người học không thu được dữ liệu để nhận ra nó**.

### 4. L01-4-06, L01-4-07, L01-4-09 — Cho thấy kỳ vọng lấy theo cả X và O

**Tiêu chí bị trừ — Liên kết ví dụ–toán; Hiểu trực quan thuật toán.**

Bản sửa đã giải quyết đáng kể vấn đề này.

- L01-4-07 cho biết ở \(q\), chỉ chính sách của X tạo ngẫu nhiên.
- L01-4-09 cho biết sau khi cố định nước đầu ở \(p\), O chọn đều.

Tuy nhiên, công thức \(\mathbb E_\pi\) vẫn dễ được hiểu là chỉ lấy trung bình theo xác suất do \(\pi\) tạo ra.

**Đề xuất thay đúng một dòng ở L01-4-06.**

Dòng hiện tại:

> Trực quan. Lợi tức kỳ vọng khi X theo \(\pi\), luật cố định.

Có thể thay bằng:

> **Trực quan.** Trung bình theo cách X chọn và cách O đáp.

Giữ giả thiết luật cố định trong dòng định nghĩa hoặc nhãn hình liên quan. Có thể rút phần giải thích ba ngoặc thành “(1) kỳ vọng · (2) lợi tức · (3) trạng thái hiện tại” để dành chỗ.

Tại L01-4-09, dùng màu tím cho ngoặc chọn nước đầu của X và màu lục cho các nhánh O đáp. Cùng một hình sẽ cho thấy hai lớp trung bình mà không cần đưa thêm công thức tổng quát.

### 5. L01-4-12 — Hoàn thiện khái niệm lập kế hoạch bằng một đối chiếu ngắn

**Tiêu chí bị trừ — Hiểu trực quan thuật toán; Mạch dẫn dắt.**

Ví dụ về mô hình sai đã đủ mạnh. Điểm còn thiếu theo khung GC-RL-23 là phi ví dụ rõ ràng của lập kế hoạch.

Một sinh viên có thể hiểu rằng cứ so bốn con số trước khi chọn là lập kế hoạch. Nhưng bốn số đó cũng có thể được lấy từ kinh nghiệm đã lưu, không cần dùng mô hình để xét trước.

**Đề xuất chỉnh bằng chính hình đang có.**

Chuyển câu “Mô hình sai: O đánh ô nhỏ nhất” vào tiêu đề cột của hình, vì nội dung này vốn đã xuất hiện trong hình.

Dùng khoảng trống dành cho một dòng đối chiếu:

> Tra bảng giá trị đã học không cần xét trước.

Trong hình, đổi thẻ “bằng nhau: chọn ô 1” thành “bằng nhau, lấy ô nhỏ”, đồng thời giữ viền vàng ở hàng X 1. Như vậy sinh viên hiểu cả quy tắc và kết quả áp dụng quy tắc.

Không cần thêm trang riêng cho lập kế hoạch.

### 6. L01-4-13, L01-4-14 — Làm rõ ranh giới giữa dự báo giá trị và dự báo một bước

**Tiêu chí bị trừ — Hiểu trực quan thuật toán; Mạch dẫn dắt; Từ lý thuyết đến thuật toán.**

#### L01-4-13

Bảng so sánh đã có đủ ba cột khái niệm và có nguồn. Tuy nhiên, hai ý còn dễ gây hiểu nhầm.

Thứ nhất, “lệnh giá trị lớn nhất” chỉ mô tả lựa chọn tham lam của DQN. Nên ghi “khi khai thác, chọn lệnh tốt nhất” để không khiến sinh viên nghĩ quá trình học luôn chọn đúng một lệnh cao nhất. Đây cũng là cách trình bày phù hợp với mô tả trong [Mnih và cộng sự (2015)](https://storage.googleapis.com/deepmind-data/assets/papers/DeepMindNature14236Paper.pdf).

Thứ hai, “phi mô hình” và “phải thử lệnh khác” đang được đặt cạnh nhau mà thiếu quan hệ nguyên nhân. Các phương pháp có mô hình học được cũng có thể cần thăm dò.

Có thể thay hai gạch đầu dòng bằng:

- Có mô hình (model-based): xét trước bằng mô hình.
- Phi mô hình (model-free): học trực tiếp từ tương tác.

Sau đó, ở L01-4-15, dùng tình huống ô 9 bị đánh giá thấp để tự bộc lộ nhu cầu thăm dò. Việc này cũng tránh vượt trần chữ của trang so sánh.

#### L01-4-14

Câu hỏi phù hợp, kiểm tra đúng sự phân biệt giữa ba thành phần. Lượt bấm tô sáng đáp án và làm mờ hai phương án còn lại cũng hợp lý.

Nên thay lời giải bằng:

> **Lời giải:** b. Ước lượng \(v_{\pi_w}\). Không dự báo bước tới, không chọn nước.

Có thể rút gọn câu hỏi và bổ sung nguồn dữ liệu:

> **Câu hỏi:** Bảng tỉ lệ thắng từ các ván X chơi theo \(\pi_w\) là gì?

Cần giữ ý “từ mỗi thế cờ” nếu không thể hiện bằng hình. Một phiên bản đầy đủ, vẫn ngắn, là:

> **Câu hỏi:** Bảng tỉ lệ thắng theo thế cờ từ các ván của \(\pi_w\) là gì?

Khi đó, từ “ước lượng” trong đáp án có căn cứ rõ hơn.

---

## Các tinh chỉnh về trực quan và ngôn ngữ

### L01-4-01 — Làm rõ ba quy tắc chọn nước

**Tiêu chí bị trừ — Hiểu trực quan thuật toán; Trực quan hóa.**

Ký hiệu \(\mathcal A(q)=\{6,9\}\) đã giúp nối ví dụ với định nghĩa. Tuy nhiên, hai cột xác suất mất nhãn riêng “ô 6” và “ô 9”. Sinh viên phải dựa vào thứ tự các phần tử trong tập hợp để đọc bảng.

Nên đặt \(\mathcal A(q)=\{6,9\}\) cạnh bàn cờ và trả hai nhãn cột về “ô 6”, “ô 9”.

Hai quy tắc cũng có thể viết chặt hơn:

- \(\pi_w\): “đều các nước thắng, nếu không thì đều mọi ô trống”.
- \(\pi_d\): “ưu tiên thắng, rồi chặn, còn lại chọn ô nhỏ nhất”.

Để giữ mật độ, có thể chuyển phần ràng buộc chọn ô nhỏ nhất thành một nhãn chung ngắn và rút gọn các ô khác. Cần làm rõ rằng quy tắc chọn ô nhỏ nhất cũng xử lý trường hợp có nhiều nước cùng mức ưu tiên.

Khối tác tử hiện chiếm khá nhiều diện tích trong khi bảng phải xuống dòng. Nên giảm chiều rộng **khung trống** của tác tử, giữ nguyên cỡ chữ, dành diện tích cho bảng.

### L01-4-03 — Ghi bằng chứng vi phạm thay cho tên thuộc tính

**Tiêu chí bị trừ — Hiểu trực quan thuật toán.**

Đổi tiêu đề cột cuối thành “Vì sao sai?” hoặc “Lý do”, rồi dùng ba nội dung:

- Ô 5 đã có quân.
- Tổng bằng 1,2.
- Không biết ý định O.

Có thể bỏ cột “Hợp lệ ở \(q\)?” và dùng dấu đúng hoặc sai cạnh từng hàng nếu cần giảm chữ. Giữ nguyên hàng ví dụ hợp lệ.

Như vậy, sinh viên có thể kiểm tra từng phi ví dụ ngay trên mặt trang, đồng thời liên hệ ngược về ba điều kiện ở L01-4-02.

### L01-4-04 — Phân biệt tính tất định cục bộ và toàn bộ chính sách

**Tiêu chí bị trừ — Hiểu trực quan thuật toán.**

Câu hiện tại “\(\pi_w\) tất định ở \(q\), nhưng không ở \(p\)” đúng theo nghĩa cách chọn tại từng trạng thái. Tuy nhiên, định nghĩa ngay phía trên đang nói về toàn bộ chính sách.

Có thể thay bằng:

> \(\pi_w\) chỉ chọn một ô ở \(q\), nhưng chọn ngẫu nhiên ở \(p\).

Đồng thời đổi nhãn trong elip nhỏ từ “luôn một ô” thành “mỗi trạng thái một ô”.

Hai thay đổi giúp người học phân biệt được tính chất của một phân phối tại một trạng thái với tính chất của cả chính sách.

### L01-4-05 — Tận dụng khoảng trống để phóng lớn hình

**Tiêu chí bị trừ — Trực quan hóa.**

Hiện toàn bộ sơ đồ chỉ sử dụng khoảng nửa chiều rộng trang. Các xác suất trên hai mũi tên và bàn cờ \(q\) nhỏ hơn đáng kể so với phần chữ.

Nên mở rộng sơ đồ theo chiều ngang, phóng lớn bàn cờ và nhãn xác suất, giữ bố cục tác tử bên trái, thế cờ ở giữa, hai kết quả bên phải.

Có thể dùng khoảng cách giữa hai nhánh để đặt hai cặp xác suất thẳng hàng. Sinh viên sẽ nhìn thấy ngay sự khác biệt giữa xác suất thắng \(1/2\) và 1 từ cuối lớp.

### L01-4-08 — Chỉnh hai phi ví dụ và neo lại ví dụ robot

**Tiêu chí bị trừ — Hiểu trực quan thuật toán; Liên kết ví dụ–toán.**

Cụm “gắn với chính sách” dưới tiêu đề “Vi phạm” hơi ngược về nghĩa. Chính điều cần có đang được ghi như điều vi phạm.

Nên đổi thành:

- “Thiếu chính sách.”
- “Chỉ là thưởng ngay.”

Nếu còn diện tích, ở phi ví dụ đầu dùng hai kết quả đối chiếu trực tiếp \(1/2\) dưới \(\pi_u\) và 1 dưới \(\pi_w\).

Hình robot nên đổi nhãn “xuất phát, còn rác” thành “mỗi ô là điểm xuất phát” và giữ hình rác ở ô 4. Điều này nhắc rằng bốn số đang so sánh bốn trạng thái xuất phát, đặc biệt vì mạch 2 đã định nghĩa trạng thái robot còn bao gồm số lệnh đã dùng.

Không cần tính tay thêm cho robot.

### L01-4-09, L01-4-12 — Giữ cùng thứ tự các nước giữa hai hình

**Tiêu chí bị trừ — Trực quan hóa; Mạch dẫn dắt.**

L01-4-09 xếp thứ tự 4, 1, 6, 9 để bắt đầu bằng nước quen thuộc. L01-4-12 chuyển thành 1, 4, 6, 9.

Sinh viên phải đổi vị trí hai hàng đầu trong đầu khi đối chiếu kết quả. Có thể giữ thứ tự 4, 1, 6, 9 ở cả hai trang, hoặc cho hàng 4 xuất hiện trước bằng lượt bấm nhưng đặt sẵn ở vị trí thứ hai trong bố cục cuối.

Tôi nghiêng về phương án thứ hai. Cả hai hình cuối cùng đều có thứ tự 1, 4, 6, 9. Giữ cùng màu, chiều cao hàng và vị trí các số kỳ vọng sẽ giúp sinh viên thấy ngay cột O thật ở L01-4-12 chính là kết quả đã tính.

---

## Đánh giá trình tự của mạch

### Những đoạn đã có mạch dẫn tốt

**L01-4-01 → L01-4-04.** Từ nhu cầu chọn nước chuyển sang ví dụ, định nghĩa, kiểm tra tính hợp lệ rồi phân loại. Việc cho sinh viên gặp các quy tắc cụ thể trước định nghĩa có tác dụng tạo động cơ. Sau định nghĩa vẫn có trang ví dụ và phi ví dụ riêng, nên không gây thiếu hụt trong khung khái niệm.

**L01-4-05 → L01-4-08.** Cùng thế cờ nhưng xác suất thắng khác nhau dẫn tới định nghĩa giá trị. Sau đó là phép tính hiện dần, ví dụ robot và phi ví dụ. Đây là đoạn hoàn chỉnh nhất về trình tự.

**L01-4-09 → L01-4-10.** Từ nhu cầu biết cách O đáp chuyển sang định nghĩa mô hình. Việc đặt bài toán tính trước ở đầu đoạn này là hợp lý vì sinh viên thấy ngay loại thông tin mình đang thiếu.

### Những chỗ chuyển còn cần sửa

**L01-4-11 → L01-4-12 — Mạch dẫn dắt.** Bảng kết thúc bằng robot trượt, rồi chuyển đột ngột về mô hình sai của O. Dùng mô hình học từ các ván cờ ngay trên L01-4-11 sẽ giúp sinh viên thấy vì sao ước lượng phản hồi có thể sai và vì sao sai số ấy quan trọng.

**L01-4-12 → L01-4-13 — Mạch dẫn dắt.** Lập kế hoạch đã có định nghĩa và ví dụ mạnh, nhưng còn thiếu phi ví dụ gần nó. Một dòng về việc tra giá trị đã học sẽ chuẩn bị trực tiếp cho phân loại có mô hình và phi mô hình.

**L01-4-13 → L01-4-15 — Mạch dẫn dắt.** Câu hỏi L01-4-14 kiểm tra tốt ba thành phần, nhưng bài tập cuối chuyển từ giá trị trạng thái sang ước lượng theo hành động mà không báo trước. Sửa đề theo tình huống cụ thể ở \(p\) sẽ giải quyết được khoảng nhảy này.

Tôi không đề xuất bổ sung trang thuật toán, trang cài đặt, phân tích hội tụ hoặc công thức cập nhật. Chúng nằm ngoài mục đích của mạch khái niệm này.

## Từ khái niệm đến bài toán con của học phần

Đây là tiêu chí đã tiến bộ, nhưng còn cơ hội làm rõ hơn mà không cần tăng số trang.

- **Chính sách — L01-4-04, L01-4-09.** Hai quy tắc có thể trùng nhau ở \(q\) nhưng khác nhau ở \(p\). Từ đây sinh ra bài toán tìm chính sách tốt hơn. Hai kết quả \(v_{\pi_w}(p)=2/3\) và \(v_{\pi_d}(p)=1\) nên được đặt cạnh nhau.

- **Hàm giá trị — L01-4-07.** Cây lớn không thể liệt kê thuận tiện, nên cần ước lượng giá trị từ kinh nghiệm. Liên hệ này đã có và nên giữ nguyên.

- **Mô hình cho sẵn — L01-4-09, L01-4-10, L01-4-12.** Biết phản hồi của môi trường cho phép tính trước và chọn nước. Bài toán lập kế hoạch đã được tạo động cơ rõ.

- **Mô hình học được — L01-4-11, L01-4-12.** Chưa biết cách O đáp thì cần học từ các ván đã chơi. Dự báo sai có thể dẫn tới lựa chọn kém. Đây là liên hệ còn yếu nhất, vì ví dụ mô hình học được và ví dụ hậu quả của mô hình sai hiện thuộc hai tình huống khác nhau.

- **Học trực tiếp từ tương tác — L01-4-13, L01-4-15.** Chỉ có dữ liệu của nước đã thử dẫn đến bài toán thăm dò và khai thác. Bài tập cuối có thể làm rõ liên hệ này bằng trường hợp ô 9 bị đánh giá thấp.

Các liên hệ trên phù hợp với sơ đồ hệ quả ở L01-6-09. Chỉ cần đặt ra giới hạn hoặc nhu cầu cụ thể tại mạch 4, không cần ghi tên hay số hiệu phần học sau trên mặt trang.

## Thứ tự sửa đề nghị

Nếu chỉ thực hiện một vòng sửa nữa, tôi sẽ ưu tiên năm việc sau.

1. **L01-4-11:** thay bảng bằng hình so sánh đầu vào và đầu ra, dùng lại ví dụ cờ.
2. **L01-4-09:** nối bốn kỳ vọng với giá trị của hai chính sách, cho thấy vì sao ô 9 bảo đảm thắng.
3. **L01-4-15:** thống nhất đối tượng ước lượng trong bài tập.
4. **L01-4-06, L01-4-14:** làm rõ nguồn ngẫu nhiên và đối tượng dự báo.
5. **L01-4-12, L01-4-13:** hoàn thiện phi ví dụ của lập kế hoạch và cách phân biệt có mô hình với phi mô hình.

Các chỉnh sửa còn lại chủ yếu giúp hình dễ đọc và ngôn ngữ chính xác hơn. Không cần tổ chức lại toàn bộ mạch.

## Câu hỏi cho tác giả

Không có điểm trừ nào cần giải quyết bằng cách trái luật cố định của học phần.

Tôi giữ nguyên bìa năm cụm từ khóa, số trang, ví dụ chung, phạm vi bài khái niệm và bài tập không có lời giải trên mặt trang. Các đề xuất thay chữ cần được kiểm lại mật độ bằng `deck_lint.py` khi tích hợp vào nguồn.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 9 | Mốc 9. Từ L01-4-01, L01-4-05, L01-4-09 và L01-4-12, sinh viên kể được đầy đủ vì sao cần chọn, đánh giá, dự báo và hậu quả của dự báo sai. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9. Ba khái niệm chính đã có trực giác tốt, còn đầu ra mô hình ở L01-4-11, phi ví dụ lập kế hoạch ở L01-4-12 và đối tượng ước lượng ở L01-4-15 phải tự nối. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9. Các đoạn dẫn tới chính sách, giá trị và mô hình đã liền mạch, còn bước chuyển từ L01-4-11 sang L01-4-12 và từ L01-4-14 sang L01-4-15 thiếu cầu nối. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9. Cây xác suất, hình tập hợp và so sánh mô hình sai mang được ý chính, còn L01-4-05 sử dụng diện tích chưa tốt và L01-4-11 chưa trực quan hóa sự khác nhau giữa ba đầu ra. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9. Các công thức chính đều có ví dụ cụ thể, nhưng hai lớp xác suất và phép chuyển từ kỳ vọng từng nước sang giá trị chính sách ở L01-4-09 còn phải tự ghép. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9. L01-4-08 đã giải thích được quan hệ giữa giá trị và xác suất thắng, L01-4-12 chứng minh được tác hại của mô hình sai, còn L01-4-09 chưa hiện đủ lý do để chuyển kết luận sang toàn bộ chính sách \(\pi_d\). |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9. Nhu cầu ước lượng, chọn nước tốt và lập kế hoạch đã rõ, còn đường từ kinh nghiệm đến mô hình học được ở L01-4-11 và từ đánh giá tới thăm dò ở L01-4-15 chưa hoàn chỉnh. |
