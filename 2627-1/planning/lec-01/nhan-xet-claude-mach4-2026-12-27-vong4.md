# Nhận xét của Claude CLI (thay Codex): mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01 (2026-12-27)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `ea55c5a` cộng thay đổi chưa commit; 16 trang (L01-4-00, L01-4-01, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-4-11, L01-4-12, L01-4-13, L01-4-14, L01-4-15).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach4-2026-12-27-vong3.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 9,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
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
# Nhận xét mạch 4 (bản sửa): Chính sách, hàm giá trị và mô hình

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở mạch 3, tôi tính được lợi tức của một ván đã chơi xong. Nhưng X phải chọn nước trước khi biết lợi tức (L01-4-01), và cùng một thế cờ $q$ thì mỗi cách chơi cho một xác suất thắng khác nhau (L01-4-05). Vì vậy tôi cần ba thứ. Thứ nhất là một quy tắc chọn nước (chính sách). Thứ hai là một con số đánh giá trạng thái khi chơi theo quy tắc ấy (giá trị). Thứ ba là một cách dự báo O sẽ đáp thế nào để tính trước (mô hình, L01-4-09). Mạch kết thúc ở cảnh báo rằng tính trước bằng một mô hình sai thì có thể chọn nước kém (L01-4-12). Sau đó mạch đối chiếu với AlphaGo và DQN để phân loại có mô hình và phi mô hình.

Tôi kể lại được ý đồ này chỉ từ các trang L01-4-01, L01-4-05, L01-4-09 và L01-4-12.

### 2. Các khái niệm

**Chính sách (L01-4-01 đến L01-4-03)**
- **Ý tưởng:** ở mỗi trạng thái chưa kết thúc, chính sách gán cho mỗi hành động hợp lệ một xác suất được chọn.
- **Cách làm:** X nhìn thế cờ, lấy tập ô trống $\mathcal A(s)$, rồi chọn theo các xác suất mà chính sách quy định. Ở $q$, $\pi_u$ chọn đều ô 6 và ô 9 ($\tfrac12$, $\tfrac12$). $\pi_w$ và $\pi_d$ đều chọn ô 6 với xác suất 1.
- **Vì sao giải được vấn đề:** X quyết định được ngay mà không cần biết trước lợi tức.
- **Phi ví dụ (L01-4-03):** "đánh ô 5" sai vì ô 5 đã có quân. Gán 0,6 cho mỗi ô sai vì tổng bằng 1,2. "Ô O định đánh" sai vì X không biết ý định của O. Mỗi phi ví dụ vi phạm đúng một trong ba gạch đầu dòng ở L01-4-02.

**Chính sách tất định và ngẫu nhiên (L01-4-04)**
- **Ý tưởng:** chính sách tất định dồn toàn bộ xác suất vào một hành động ở *mỗi* trạng thái.
- **Cách làm:** ở $q$, $\pi_w$ và $\pi_d$ trùng nhau. Ở $p$, $\pi_w$ chia đều $\tfrac14$ cho bốn ô vì không có nước thắng, còn $\pi_d$ chặn ở ô 9 (0, 0, 0, 1). Vì vậy $\pi_w$ là phi ví dụ của tất định, dù ở $q$ nó chỉ chọn một ô. Hình elip cho thấy tập tất định nằm trong tập ngẫu nhiên.
- **Khác khái niệm trước:** đây là phân loại bên trong khái niệm chính sách, chứ không phải một khái niệm mới.
- **Không rút ra được từ trang chiếu (L01-4-01, L01-4-09):** sau X 9, O 4, X có hai nước thắng là ô 1 và ô 6. L01-4-09 ghi "X 1 hay 6" ngay trong hàng dẫn tới $v_{\pi_d}(p)=1$. Cụm "thắng, chặn, ô nhỏ nhất" không nói rõ khi có hai nước cùng thắng thì $\pi_d$ chọn ô nào. Vậy tôi không kiểm được rằng $\pi_d$ đúng là chỉ một ô ở mọi thế cờ.

**Hàm giá trị và cách tính bằng liệt kê (L01-4-05 đến L01-4-08)**
- **Ý tưởng:** giá trị của một trạng thái là lợi tức trung bình khi xuất phát từ đó và chơi theo một chính sách cho trước.
- **Cách làm:** từ $q$, liệt kê các diễn biến. X 6 thì thắng ($G=1$). X 9 thì O chỉ còn ô 6 và ván hòa ($G=0$). Nhân xác suất của mỗi nhánh với lợi tức của nhánh đó rồi cộng lại: $\pi_u$ cho $\tfrac12$, $\pi_w$ và $\pi_d$ cho 1.
- **Vì sao giải được vấn đề:** con số này so sánh được các chính sách trên cùng một trạng thái mà không cần chơi thật.
- **Khác lợi tức:** lợi tức thuộc về một ván, còn giá trị là trung bình trên các ván có thể xảy ra.
- **Phi ví dụ (L01-4-08):** "giá trị của $q$ là $\tfrac12$" thiếu chính sách. $R_1=0$ chỉ là thưởng ngay. Hình robot cho thấy giá trị không nhất thiết là xác suất (0,7; 0,8; 0,9; 1).
- **Giới hạn:** cây nhỏ thì liệt kê được, cây lớn thì phải ước lượng.
- **Phải đoán (L01-4-08):** ký hiệu "Thưởng $(1,0,0)$" chưa được định nghĩa ở các mạch trước. Mạch 2–3 chỉ viết "thắng 1, khác 0", còn bộ ba $(1,0,0)$ đến L01-6-02 mới xuất hiện. Tôi đoán đó là (thắng, hòa, thua).

**So sánh bốn nước đầu ở $p$ (L01-4-09)**
- **Ý tưởng:** cố định lần lượt từng nước đầu, lấy trung bình theo cách O đáp, rồi so sánh.
- **Cách làm:** lấy X 4 làm ví dụ. O 1 thì X thắng bằng ô 6. O 6 thì X không thắng. O 9 thì O thắng. Kỳ vọng là $\tfrac13$. Làm tương tự, X 1 và X 6 cho $\tfrac23$. X 9 cho 1, vì bàn $p$ vẽ X 9 vừa chặn đường 7–8–9 vừa tạo hai đường thắng mà O chỉ chặn được một. Hàng X 9 ghi luôn nước thắng của X sau mỗi nước của O.
- **Hai lần lấy trung bình:** $\pi_w$ chọn đều bốn nước đầu nên $v_{\pi_w}(p)=\tfrac14(\tfrac23+\tfrac13+\tfrac23+1)=\tfrac23$. $\pi_d$ luôn chặn ô 9 nên $v_{\pi_d}(p)=1$.
- **Kết luận của trang:** tính trước cần biết luật và cách O chọn.
- **Không rút ra được từ trang chiếu (L01-4-06 so với L01-4-09):** L01-4-09 tách "luật" khỏi "cách O chọn", nhưng định nghĩa ở L01-4-06 chỉ giữ "luật cố định". Tôi không biết khi tính $v_\pi$, cách O đáp có được coi là cố định hay không. Câu Trực quan ở L01-4-06 lại nói kỳ vọng lấy trung bình cả theo cách O đáp.

**Mô hình (L01-4-10, L01-4-11)**
- **Ý tưởng:** từ trạng thái và hành động, mô hình dự báo trạng thái kế tiếp và phần thưởng, hoặc phân phối của chúng.
- **Cách làm:** từ $p$ với X 4, mô hình cho ba nhánh mỗi nhánh $\tfrac13$, cả ba đều có $r=0$. Nhánh O 1 tới $q$, nhánh O 9 thì hết ván. $G_0=1$ nằm ngoài khung "một bước".
- **Phi ví dụ:** chính sách trả về xác suất chọn, giá trị trả về lợi tức kỳ vọng. Chỉ mô hình dự báo phản hồi của môi trường.
- **Nguồn gốc:** mô hình có thể cho sẵn, hoặc học từ kinh nghiệm bằng cách "đếm nước O".

**Lập kế hoạch với mô hình sai (L01-4-12)**
- **Ý tưởng:** xét trước bằng mô hình rồi chọn nước có kết quả dự báo lớn nhất.
- **Cách làm:** mô hình sai cho rằng O luôn đánh ô nhỏ nhất. Khi đó cả bốn nước đều được dự báo là thắng. Khi bằng nhau thì lấy ô nhỏ, tức ô 1. Nhưng O thật có thể đánh ô 9 và thắng, đó là nhánh mô hình bỏ sót. Kết quả là X thắng $\tfrac23$ thay vì 1.
- **Phi ví dụ:** chỉ tra giá trị.
- **Khác L01-4-09:** cùng một phép tính trước, chỉ thay cách O đáp đúng bằng một dự báo sai.

**Có mô hình và phi mô hình (L01-4-13)**
- **Ý tưởng:** có mô hình là xét trước bằng mô hình. Phi mô hình là học trực tiếp giá trị và chính sách.
- **Phân loại:** DQN không có mô hình nên thuộc loại phi mô hình. AlphaGo có mô hình là luật cờ vây.
- **Phải đoán:** hai gạch đầu dòng không gắn vào hai hàng của bảng. Trang cũng không ghi AlphaGo xét trước. AlphaGo cũng học mạng chính sách và mạng giá trị, nên tôi phải tự suy ra rằng tiêu chí phân loại là có xét trước hay không.

**Câu hỏi và bài tập (L01-4-14, L01-4-15)**
- **L01-4-14:** bảng tỉ lệ thắng thống kê từ các ván X chơi theo $\pi_w$ là ước lượng $v_{\pi_w}$. Nó không dự báo bước tới và không chọn nước.
- **L01-4-15:** X tham lam luôn chọn nước có ước lượng cao nhất. Nếu ô 9 bị đánh giá thấp từ đầu, X có thể không bao giờ thử lại ô 9 để sửa ước lượng. Thăm dò thu thêm dữ liệu nhưng có thể mất ván trước mắt.

### 3. Ý nghĩa các công thức chính

- **$\pi(a\mid s)\ge 0$, $\sum_{a\in\mathcal A(s)}\pi(a\mid s)=1$ (L01-4-02):**
  - $\pi(a\mid s)$ là xác suất chọn $a$ khi đang ở $s$.
  - Tổng chỉ chạy trên $\mathcal A(s)$, nên ô đã có quân không được nhận xác suất.
  - Hai điều kiện dùng để kiểm một quy tắc. Ví dụ ở $q$: $\tfrac12+\tfrac12=1$ hợp lệ, còn $0{,}6+0{,}6=1{,}2$ bị loại.
- **$\pi(a\mid s)=1$ nếu $a=\pi(s)$, bằng 0 nếu khác (L01-4-04):**
  - Công thức biến một hành động thành một phân phối, nên phân phối đó thỏa hai điều kiện trên.
  - Ví dụ: $\pi_d$ ở $p$ cho (0, 0, 0, 1).
- **$v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ (L01-4-06):**
  - (3) cố định trạng thái xuất phát.
  - (2) là tổng phần thưởng từ thời điểm đó tới hết lượt.
  - (1) lấy trung bình theo cách X chọn (do $\pi$) và cách O đáp.
  - Thay số ở L01-4-07: $\tfrac12\cdot1+\tfrac12\cdot0=\tfrac12$. Ở L01-4-09: $\tfrac14(\tfrac23+\tfrac13+\tfrac23+1)=\tfrac23$. Trong mỗi tích, thừa số đầu là xác suất của nhánh, thừa số sau là lợi tức hay kỳ vọng của nhánh.
  - Điều kiện "luật cố định": xem chỗ không rút ra được ở trên.
- **$G\in\{0,1\}$ nên giá trị là xác suất thắng (L01-4-08):** suy được từ công thức $\mathbb E[Z\mid Y=y]=\Pr(Z=1\mid Y=y)$ ở L01-1-02.
- **$(S_t,A_t)\to(S_{t+1},R_{t+1})$ (L01-4-10):**
  - Đầu vào là thế cờ và nước đang xét. Đầu ra là thế cờ kế tiếp và thưởng ngay.
  - Thay số: $S_0=p$, $A_0=$ X 4, xác suất $\tfrac13$ thì $S_1=q$, $R_1=0$.
  - Dự báo này dùng để xét trước khi lập kế hoạch.

---

## Đánh giá chung

Bản này đã xử lý tốt hai điểm yếu nặng nhất của vòng trước:
- **L01-4-09** nay cho thấy vì sao ô 9 bảo đảm thắng, nhờ bàn $p$ có hai đường thắng và các nước thắng ghi trong hàng X 9. Trang cũng có dòng thay số cho $v_{\pi_w}(p)$.
- **L01-4-12 và L01-4-13** nay phân biệt rõ hơn việc dùng mô hình để xét trước với việc học trực tiếp.

Các con số đều đúng: tôi đã kiểm lại 12 nhánh ở L01-4-09 và 4 dự báo của mô hình sai ở L01-4-12.

Chỗ còn phải đoán ít hơn và đều nhỏ:
- $\pi_d$ chọn ô nào khi có hai nước cùng thắng (L01-4-01).
- "luật" ở L01-4-06 và L01-4-09 dùng không cùng nghĩa.
- Ký hiệu $(1,0,0)$ xuất hiện sớm (L01-4-08).
- Một số hình còn nhỏ hoặc bị làm mờ (L01-4-04, L01-4-05, L01-4-11).

## Đối chiếu với nhận xét lần trước

| Đề xuất trước | Trang | Mức thực hiện | Ghi chú |
|---|---|---|---|
| Hiện nước thắng sau X 9, vẽ bàn $p$ hai đe dọa | L01-4-09 | **Tốt** | Hàng X 9 ghi "X 6 thắng / X 1 hay 6 / X 1 thắng". Bàn "X đi ô 9" có hai đường nét đứt, nhãn "chặn 7–8–9" và "O chỉ chặn một". Đúng ý đề xuất. |
| Dòng thay số $v_{\pi_w}(p)=\tfrac14(\dots)$ | L01-4-09 | **Tốt** | Công thức hiển thị hiện ở lượt bấm 2. Chưa có ngoặc dưới $\tfrac14$ ghi "X chọn đều", nên nhãn ngoặc tím "X chọn đều → $v_{\pi_w}(p)=2/3$" lặp lại kết quả của công thức. |
| "X chơi tiếp theo $\pi_w$" | L01-4-09 | Chưa | Vẫn ghi "X theo $\pi_w$". |
| Phi ví dụ lập kế hoạch hiện sau ví dụ | L01-4-12 | **Tốt** | Nay ở lượt bấm 4, sau Kết luận. |
| Nội dung phi ví dụ lập kế hoạch | L01-4-12 | Một phần | "chỉ tra giá trị" đã bỏ chữ "bảng đã học" gây nhầm. Vẫn thiếu vế "không xét trước", là vế phân biệt với định nghĩa. |
| Tiêu chí có/phi mô hình | L01-4-13 | **Tốt** | "xét trước" và "học trực tiếp giá trị, chính sách" đúng phương án được ưu tiên. |
| DQN "lệnh giá trị cao nhất" | L01-4-13 | **Tốt** | |
| Quy tắc chọn khi hai nước cùng mức của $\pi_d$ | L01-4-01 | Chưa | Ô vẫn ghi "thắng, chặn, ô nhỏ nhất". Tiêu đề cột "ô 6", "ô 9", "Quy tắc" vẫn xuống dòng. |
| Nhãn elip "mỗi thế một ô" | L01-4-04 | **Tốt** | |
| Phóng to hai bảng ở $q$, $p$ | L01-4-04 | Chưa | Hai bảng vẫn nhỏ, chữ trong ô nhỏ hơn hẳn công thức. |
| Ghi hành động lên hai nhánh | L01-4-05 | Chưa | Nhánh vẫn chỉ có xác suất và lợi tức. |
| Khôi phục "luật cố định" | L01-4-06 | **Đã làm** | Nhưng lại lệch nghĩa với câu cuối L01-4-09 (xem điểm sửa 2). |
| "Sau X 9, O chỉ còn ô 6" | L01-4-07 | **Tốt** | |
| Giữ ba hàng đọc được ở trạng thái cuối, phóng to hình | L01-4-11 | Một phần | Hai hàng trên nay mờ nhưng còn đọc được. Hình vẫn chỉ chiếm khoảng một nửa bề rộng. Ba nhánh ra của mô hình đã xuất phát từ một điểm. |
| Nêu nguồn dữ liệu của bảng | L01-4-14 | **Tốt** | "từ các ván X chơi theo $\pi_w$". |
| "nước X ở p" | L01-4-12 | **Tốt** | |

## Những điểm cần sửa, theo thứ tự ưu tiên

### 1. L01-4-01, L01-4-09: $\pi_d$ phải chọn đúng một ô ở mọi thế cờ
**Tiêu chí: Hiểu trực quan thuật toán, Liên kết ví dụ–toán.**

$\pi_d$ là ví dụ mẫu của chính sách tất định. Thế nhưng L01-4-09 ghi "X 1 hay 6" ngay trong hàng dẫn tới $v_{\pi_d}(p)=1$, nên sinh viên thấy chữ "hay" ngay dưới một chính sách tất định.

Đề xuất sửa ô "Cách chọn" của $\pi_d$ ở L01-4-01 thành **"thắng, rồi chặn, rồi trống; ô nhỏ trước"**. Phương án này dài hơn khoảng 3 âm tiết. Để bù, bỏ tiêu đề cột "Quy tắc" (cột chỉ chứa $\pi_u$, $\pi_w$, $\pi_d$) và bỏ chữ "nước" ở câu đầu ("chọn trước khi biết lợi tức"). Bỏ tiêu đề cột cũng giúp hai cột "ô 6", "ô 9" khỏi xuống dòng.

Ở L01-4-09 có thể giữ "X 1 hay 6" vì hàng đó tính theo $\pi_w$. Trang đã ghi "X theo $\pi_w$", và sửa thành "X chơi tiếp theo $\pi_w$" như ở điểm 2 sẽ làm rõ thêm.

### 2. L01-4-06 và L01-4-09: dùng "luật" theo một nghĩa
**Tiêu chí: Liên kết ví dụ–toán.**

- Mạch 2 (L01-2-07) đã xếp Tic-tac-toe với "O chọn đều (σ)" vào ô **luật ngẫu nhiên**, tức "luật" gồm cả cách O đáp.
- Định nghĩa ở L01-4-06 dùng nghĩa này ("luật cố định"). Bảng tổng kết L01-7-02 cũng vậy.
- Riêng câu cuối L01-4-09, "Tính trước cần **luật và** cách O chọn", tách hai thứ ra.

Hệ quả: sinh viên đọc lại L01-4-06 sẽ hiểu điều kiện của định nghĩa chỉ là luật chơi, không thấy cách O đáp được giữ cố định. Trong khi đó L01-4-12 và câu tự kiểm tra (1) ở L01-7-03 lại chính là chuyện đổi cách O đáp thì giá trị đổi.

Sửa trên L01-4-09, giữ nguyên số âm tiết:
- Câu cuối: **"Tính trước cần luật, gồm cách O chọn (σ)."**
- Câu đầu: **"Ở $p$, cố định nước đầu; O chọn đều (σ), X chơi tiếp theo $\pi_w$."**

Để bù chữ thêm ở câu đầu, đưa "X chọn đều" vào ngoặc dưới $\tfrac14$ trong công thức hiển thị (chữ trong KaTeX không tính âm tiết) và bỏ nhãn "X chọn đều → $v_{\pi_w}(p)=2/3$" dưới ngoặc tím. Nhãn này lặp lại kết quả của công thức. Giữ ngoặc tím và nhãn "luôn chặn ô 9 → $v_{\pi_d}(p)=1$".

### 3. L01-4-12: phi ví dụ phải chứa vế phân biệt; nối với L01-4-09
**Tiêu chí: Hiểu trực quan thuật toán, Mạch dẫn dắt.**

- Sửa "Phi ví dụ: chỉ tra giá trị." thành **"Phi ví dụ: tra giá trị, không xét trước."** (thêm khoảng 2 âm tiết). Vế "không xét trước" đối thẳng với định nghĩa "xét trước bằng mô hình" ngay phía trên.
- Đổi tiêu đề cột "O thật (σ)" thành **"mô hình đúng (σ)"**, giữ dòng phụ "O chọn đều". Cột này là bốn kỳ vọng của L01-4-09. Gọi tên như vậy cho sinh viên thấy L01-4-09 chính là lập kế hoạch với mô hình đúng, còn L01-4-12 chỉ thay mô hình. Đó là cầu nối từ "tính trước" sang "lập kế hoạch". Số âm tiết gần như không đổi.
- Lưu ý văn phong: "Phi ví dụ:" không có trong danh sách nhãn được phép. Cả bài đều dùng nhãn này (L01-1-06, L01-2-05, L01-3-04), nên tôi không trừ điểm, chỉ nêu để tác giả quyết định (xem mục Câu hỏi cho tác giả).

### 4. L01-4-08: không dùng ký hiệu $(1,0,0)$ trước khi định nghĩa
**Tiêu chí: Liên kết ví dụ–toán.**

Đổi "Thưởng $(1,0,0)$:" thành **"Thắng 1, khác 0:"**, đúng cách viết ở L01-2-05 và L01-3-01. Bộ ba $(1,0,0)$ để dành cho L01-6-02, nơi nó được đặt cạnh $(1,0,-1)$. Phương án này dài hơn khoảng 2 âm tiết, cần kiểm lại bằng `deck_lint.py` vì trang có hình (trần 30).

### 5. L01-4-11: trạng thái cuối và kích thước hình
**Tiêu chí: Trực quan hóa.**

- Ở lượt bấm 2 ("Mô hình cho sẵn, hoặc học từ kinh nghiệm"), trả hai hàng chính sách và giá trị về độ đậm bình thường. Giữ viền nhấn cho hàng mô hình. Hai hàng trên chính là phi ví dụ của mô hình, nên trong ảnh chụp hay bản in chúng phải đọc rõ.
- Phóng hình ra khoảng 80% bề rộng trang. Hai bên đang trống. Xếp ba cột thẳng hàng: đầu vào, hộp thành phần, đầu ra.

### 6. L01-4-13: gắn phân loại vào từng hàng
**Tiêu chí: Trực quan hóa, Hiểu trực quan thuật toán.**

- Thêm cột **"Loại"** vào bảng: AlphaGo ghi "có mô hình: xét trước bằng luật", DQN ghi "phi mô hình". Trang "So sánh …" có trần 60 nên đủ chỗ.
- Giữ hai gạch đầu dòng làm định nghĩa.
- Đổi ô Giá trị của AlphaGo thành **"mạng đánh giá thế cờ"** để nối với "giá trị là xác suất thắng" ở L01-4-08.

Khi đó sinh viên không phải tự suy ra AlphaGo thuộc loại nào, dù nó cũng học trực tiếp mạng chính sách và mạng giá trị.

## Tinh chỉnh trực quan

- **L01-4-05** (Trực quan hóa): ghi "X 6" trên nhánh tới 1 và "X 9, O 6" trên nhánh tới 0. Nhãn ≤ 5 âm tiết nên không tính vào số đếm. Thu nhỏ khung tác tử để bàn cờ lớn hơn.
- **L01-4-04** (Trực quan hóa): phóng to hai bảng $q$, $p$ bằng khoảng trống hai bên. Thêm viền riêng cho ô "1" của $\pi_d$ ở cột ô 9, đối với bốn ô $\tfrac14$ tô vàng của $\pi_w$.
- **L01-4-02** (nit): gạch đầu dòng "xác định từ trạng thái" dễ đọc nhầm thành "chính sách xác định", tức tất định, mà trang sau định nghĩa ngay. Đổi thành **"chỉ dựa vào trạng thái"**, cùng số âm tiết. Cách viết này cũng khớp lý do của phi ví dụ "không biết ý định O" ở L01-4-03.
- **L01-4-14** (nit): tiêu đề ghi "bảng xác suất thắng", câu hỏi ghi "tỉ lệ thắng". Tỉ lệ là ước lượng, xác suất là giá trị đúng, mà đáp án lại xoay quanh chữ "ước lượng". Nên đổi tiêu đề thành "Câu hỏi: bảng tỉ lệ thắng là gì".
- **L01-4-12** (tùy chọn): thêm vào dòng phụ của cột mô hình sai một nguồn gốc ngắn, ví dụ "đếm từ ít ván". Như vậy L01-4-11 (học mô hình) nối với L01-4-12 (mô hình học sai). Chỉ làm nếu `deck_lint.py` còn chỗ dưới trần 30.

## Đánh giá trình tự theo khung khái niệm

Bốn khái niệm đều đi theo trình tự: động cơ trên ví dụ chung → định nghĩa → ví dụ, phi ví dụ → tính chất hoặc phân loại.

| Khái niệm | Trang | Trình tự |
|---|---|---|
| Chính sách | L01-4-01 → L01-4-04 | động cơ → định nghĩa → ví dụ, phi ví dụ → phân loại tất định/ngẫu nhiên |
| Giá trị | L01-4-05 → L01-4-08 | động cơ → định nghĩa → tính tay → tính chất "là xác suất thắng" kèm phi ví dụ |
| Mô hình | L01-4-09 → L01-4-11 | động cơ "cần biết gì về O" → định nghĩa → ví dụ, phi ví dụ, nguồn gốc |
| Lập kế hoạch | L01-4-12 | định nghĩa, ví dụ, phi ví dụ dồn trên một trang |

Sau đó là liên hệ thực tế và phân loại có/phi mô hình (L01-4-13), Câu hỏi (L01-4-14) và Bài tập (L01-4-15).

Hai chỗ lệch trình tự của vòng trước (phi ví dụ ở L01-4-12 hiện sớm; chuyển từ nguồn gốc mô hình sang cách dùng mô hình) đã được sửa. Chỗ chuyển còn có thể làm mịn là L01-4-09 → L01-4-12: hai trang dùng hai động từ khác nhau ("tính trước", "xét trước") và chưa nói L01-4-09 là lập kế hoạch với mô hình đúng. Điểm sửa 3 xử lý chỗ này. Tôi không coi đây là chỗ chuyển thiếu lý do, vì tiêu đề L01-4-09 đã nêu lý do cần mô hình.

## Từ khái niệm đến bài toán con

| Khái niệm hay hệ quả trên trang | Câu hỏi mở ra | Phần của học phần (theo L01-6-09) |
|---|---|---|
| "Cây lớn phải ước lượng" (L01-4-07); bảng tỉ lệ thắng (L01-4-14) | Đánh giá trạng thái khi không liệt kê được | III, IV |
| $v_{\pi_d}(p)=1>v_{\pi_w}(p)=\tfrac23$ (L01-4-09) | So giá trị để tìm chính sách tốt hơn | I, V |
| Tính trước cần biết σ (L01-4-09, L01-4-10) | Lập kế hoạch khi biết mô hình | II |
| "Đếm nước O"; mô hình sai bỏ sót nhánh (L01-4-11, L01-4-12) | Học mô hình rồi lập kế hoạch, và hậu quả của dự báo sai | VI |
| Phi mô hình (L01-4-13); tham lam và thăm dò (L01-4-15) | Học từ tương tác, cân bằng thăm dò và khai thác | III |

Mỗi khái niệm đều dẫn tới một câu hỏi cụ thể trên ví dụ chung, và mặt trang không nêu tên bài sau.

## Câu hỏi cho tác giả

- Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định.
- Nhãn "Phi ví dụ:" không nằm trong danh sách nhãn được phép, nhưng cả bài dùng nó như một phần của khung GC-RL-23. Tác giả xác nhận giúp: nhãn này được coi là hợp lệ, hay nên thay bằng "Nhận xét." trong toàn bài? Tôi không trừ điểm vì nhãn này.
- Mọi phương án thay chữ ở trên đều giữ nguyên số trang. Mật độ âm tiết tôi chỉ ước lượng, chưa chạy `deck_lint.py`, nên cần kiểm lại khi đưa vào nguồn.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: L01-4-01, L01-4-05, L01-4-09, L01-4-12 cho kể lại đủ vì sao cần chọn, đánh giá, dự báo và hậu quả của dự báo sai, không cần kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi khái niệm có định nghĩa, ví dụ, phi ví dụ kèm lý do; còn $\pi_d$ chưa có quy tắc chọn khi hai nước cùng thắng (L01-4-01, L01-4-09) và phi ví dụ lập kế hoạch thiếu vế "không xét trước" (L01-4-12). |
| Mạch dẫn dắt | 9 | Mốc 9: hai chỗ lệch trình tự của vòng trước đã sửa, mỗi trang đẩy câu hỏi thêm một bước; cầu nối L01-4-09 → L01-4-12 chỉ còn là tinh chỉnh cách gọi tên. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: L01-4-09, L01-4-10, L01-4-12 mang ý chính bằng hình; còn bảng nhỏ ở L01-4-04, nhánh thiếu hành động ở L01-4-05, hai hàng mờ và hình nhỏ ở L01-4-11, phân loại chưa gắn vào hàng ở L01-4-13. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức chính đều có dòng thay số, kể cả $v_{\pi_w}(p)$; còn điều kiện "luật cố định" lệch nghĩa với "luật và cách O chọn" (L01-4-06, L01-4-09) và ký hiệu $(1,0,0)$ chưa định nghĩa (L01-4-08). |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: tất định ⊂ ngẫu nhiên, giá trị = xác suất thắng, ô 9 bảo đảm thắng và hậu quả của mô hình sai đều có trực giác trên ví dụ kèm lý do trên trang. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi khái niệm dẫn tới một bài toán con (ước lượng giá trị, cải thiện chính sách, lập kế hoạch, học mô hình, thăm dò) mà không nêu tên bài sau. |
