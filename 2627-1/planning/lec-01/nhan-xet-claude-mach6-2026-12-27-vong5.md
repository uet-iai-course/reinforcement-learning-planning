# Nhận xét của Claude CLI (thay Codex): mạch 6 "Giả thuyết phần thưởng và các phần của học phần", Bài 01 (2026-12-27)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `d757d5e`; 14 trang (L01-6-00, L01-6-01, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-6-11, L01-6-12, L01-6-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-27-vong4.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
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
# Nhận xét mạch 6 sau chỉnh sửa: Giả thuyết phần thưởng và các phần của học phần

Tôi đã đọc 14 ảnh trong `trang/` và đối chiếu với `mach.md`, `cac-mach-khac.md`, `nhan-xet-truoc.md`. Tôi tự tính lại toàn bộ cây của bốn nước ở $p'$ theo giả thiết "sau nước đầu, X, O chọn đều". Kết quả đều khớp với trang: các bộ $(P_w,P_d,P_l)$, hai cột lợi tức kỳ vọng, điểm trộn $(1/4,\,5/12)$, lời giải $p''$. Mạch không có lỗi số. Có một lỗi logic mới ở câu kết của phản ví dụ trộn (L01-6-06): có một mã hóa làm câu đó sai. Tôi nêu ở điểm 1.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Các mạch trước dạy em cộng phần thưởng thành lợi tức, lấy kỳ vọng thành giá trị và chọn chính sách. Mạch này hỏi: có phải mục tiêu nào cũng viết được thành "chọn chính sách làm lợi tức kỳ vọng lớn nhất" không? Câu hỏi này cần đặt ra vì cách cho thưởng quyết định nước được chọn (L01-6-03, L01-6-04). Thưởng đặt sai thì tác tử khai thác kẽ hở (L01-6-05). Có mục tiêu mà đổi thưởng vẫn chưa đủ (L01-6-06).

Mạch đi theo thứ tự: phát biểu giả thuyết, ví dụ đổi mã hóa ở $p'$, hai dạng thất bại. Sau đó, với những mục tiêu biểu diễn được, mạch rút ra bảy hệ quả. Mỗi hệ quả là một việc cần làm và ứng với một phần của học phần (L01-6-07 đến L01-6-09).

### 2. Các khái niệm (bài không có thuật toán)

**a. Giả thuyết phần thưởng (L01-6-01, L01-6-02)**
- *Định nghĩa.* Mọi mục tiêu có thể hiểu là chọn chính sách làm lớn nhất kỳ vọng của tổng phần thưởng trong lượt.
- *Kiểm tra.* Giả thuyết áp dụng được khi có một cách cho thưởng làm lợi tức kỳ vọng xếp chính sách đúng như mục tiêu. Phải kiểm riêng cho từng mục tiêu.
- *Ví dụ.* Mê cung: mỗi bước $-1$, lợi tức $-T$, nên đi nhanh thì lợi tức lớn. Nhặt lon: mỗi lon $+1$. Thắng nhiều nhất: $(1,0,0)$.
- *Phi ví dụ.* Hai dạng ở c và d dưới đây.

**b. Mã hóa kết quả là một phần của bài toán (L01-6-03, L01-6-04)**
- *Ý tưởng.* Giữ cách chơi, chỉ đổi $r_l$ (thưởng khi thua). Nước tốt nhất có thể đổi theo.
- *Cách làm.*
  - Cố định nước đầu, sau đó X, O chọn đều.
  - Đọc trên cây xác suất thắng, hòa, thua; các đường tô màu khớp từng số hạng.
  - Nhân mỗi xác suất với thưởng của kết quả đó rồi cộng.
  - So sánh bốn nước.
- *Kết quả.* Chỉ tính thắng thì chọn ô 6, nước liều. Tính thắng trừ thua thì chọn ô 4, nước chặn. Hai lựa chọn khác nhau vì đó là hai mục tiêu khác nhau.
- Em kể lại trọn vẹn được phần này.

**c. Phần thưởng đặt sai, khai thác kẽ hở (L01-6-05)**
- *Định nghĩa.* Mục tiêu rõ nhưng chọn thưởng sai, nên điểm tăng mà kết quả kém.
- *Ví dụ.* Ở $p'$, mục tiêu là thắng trừ thua mà thưởng $(1,0,0)$: X chọn ô 6 và thua ½. Đổi sang $(1,0,-1)$ thì X chọn ô 4, thua 0. CoastRunners thưởng theo điểm nên tàu chạy vòng quanh các vật ghi điểm hiện lại và bỏ đích.
- *Phi ví dụ.* Nhánh $(1,0,-1)$ viền vàng.
- *Cách sửa.* Đổi thưởng, giữ trạng thái.
- Em kể lại trọn vẹn được.

**d. Mục tiêu mà giả thuyết gặp khó (L01-6-06)**
- *Phụ thuộc lịch sử.* Thưởng chỉ thấy chuyển hiện tại, nên phải ghi lịch sử vào trạng thái. **Hình hai lịch sử (giữ hướng, đổi hướng) không có ở trạng thái cuối của trang. Ví dụ cho hàng này: không rút ra được từ trang chiếu L01-6-06.**
- *An toàn trước.* "Thời gian bù va chạm hiếm" cho em hiểu: va chạm hiếm thì phần phạt nhân với một xác suất nhỏ, và thời gian tiết kiệm được có thể bù lại. **Vì sao tăng phạt thật lớn cũng không cứu được, và "xét an toàn trước" là làm gì cụ thể: không rút ra được từ trang chiếu L01-6-06.** Ô "cách vượt" gần như chỉ nhắc lại tên mục tiêu.
- *Va chạm không quá ngưỡng.* Đồ thị đọc được:
  - ô 4 ở (0, 1/3), thỏa ngưỡng;
  - ô 6 ở (1/2, 1/2), vượt ngưỡng;
  - chọn đều 4 và 6 cho (1/4, 5/12), nằm đúng ngưỡng và thắng nhiều hơn ô 4.

  Hai dòng $P_l$, $P_w$ của cách trộn có ở trên trang. Câu kết: "kỳ vọng cách trộn nằm giữa hai kỳ vọng, nên không đứng đầu".
  - **Bảng nói "va chạm", đồ thị đặt ngưỡng lên "xác suất thua". Thua ở $p'$ đóng vai va chạm: không rút ra được từ trang chiếu L01-6-06.** Em phải tự đoán.
  - **Mục tiêu xếp trộn trên cả ô 4 lẫn ô 6.** Em ghép được từ đồ thị: trộn nằm trong miền "thỏa" và cao hơn ô 4.
- *Phân loại so với c.* Ở c, đổi thưởng là đủ. Ở d, đổi thưởng chưa đủ.
- *Ô vàng và ô nghiêng ở cột "Cách vượt".* Không có chú giải.

**e. Bảy hệ quả và bảy phần (L01-6-07, L01-6-09)**
- Câu dẫn "Khi biểu diễn được mục tiêu, cần tìm chính sách tối ưu" nối với L01-6-06.
- Em kể được bảy dòng:
  - H1: lượt có thể vô hạn, nên định lại lợi tức (nhớ "Lưu ý" ở L01-3-08);
  - H2: biết mô hình thì lập kế hoạch;
  - H3: không có mô hình thì học từ tương tác. Thưởng trễ dẫn tới gán công; chỉ chấm nước đã chọn dẫn tới thăm dò, khai thác;
  - H4: quá nhiều trạng thái, cần giá trị cho trạng thái mới;
  - H6: học được mô hình thì học rồi lập kế hoạch;
  - H7: đối thủ học, hoặc mục tiêu khó viết thành số.
- Màu nền cho em biết nhóm nào dùng mô hình. Ký hiệu ở đầu mỗi cụm của L01-6-09 cho em biết hệ quả sinh từ thành phần nào của công thức ở L01-6-01. L01-6-07 không còn dòng ánh xạ, nên hết mâu thuẫn với L01-6-09.
- **H5: ô "vì" ghi "$\mathbb E_\pi[G_0]$ đổi theo $\pi$". Kỳ vọng nào cũng đổi theo $\pi$, nên vì sao phải chỉnh trực tiếp chính sách: không rút ra được từ trang chiếu L01-6-07, L01-6-09.**
- Bảy dòng hiện hai lần theo hai thứ tự khác nhau: L01-6-07 xếp H1 đến H7, L01-6-09 xếp theo cụm. Cột phần ở L01-6-09 vì thế đọc thành I, II, III, VI, IV, V, VII. Em phải tự hiểu rằng thứ tự cụm không phải thứ tự học.

**f. Bài toán chọn lặp lại một bước, multi-armed bandit (L01-6-08)**
- *Định nghĩa.* Mỗi lượt chọn một lần, trong cùng tập hành động hữu hạn và cùng tình huống. Mỗi hành động có phân phối thưởng cố định nhưng chưa biết.
- *Ví dụ.* Quảng cáo A, B, C, không dùng hồ sơ người xem. Nhấp được 1, không nhấp được 0, nên giá trị là xác suất nhấp.
- *Phi ví dụ.* InstructGPT, vì câu lệnh thay đổi.
- *Tính chất.* Thưởng đến ngay nên không cần gán công; so với dải ván cờ có câu hỏi "nước nào góp phần?". Chưa biết quảng cáo nào tốt nên vẫn phải thăm dò.
- *Phân loại.* Trường hợp đơn giản nhất của H3.
- Em kể lại trọn vẹn được.

### 3. Các công thức chính

- **L01-6-01.** $\max_\pi\mathbb E_\pi[R_1+\dots+R_T]$. Bốn ngoặc theo thứ tự tính: (1) thưởng một chuyển, (2) cộng thành lợi tức, (3) trung bình trên các diễn biến, (4) chọn chính sách có trung bình lớn nhất. Đủ.
- **L01-6-03.** $\mathbb E_\pi[G_0\mid a]=1\cdot P_w+0\cdot P_d+r_lP_l$.
  - $r_l$ nay có nghĩa ngay trên trang: "thưởng khi thua".
  - $P_w,P_d,P_l$ được giải nghĩa trên trang.
  - Hệ số 1, 0 em đọc được nhờ cách ghi $(1,0,0)$ đã quen.
  - Hai dòng $P_w$, $P_l$ có ngoặc O 8, O 9, O 4 khớp với đường tô trên cây. Đủ.
- **L01-6-04.**
  - $P_w(4)$ có ngoặc "O 8, X 6": thừa số ½ là xác suất X chọn đúng ô 6.
  - Dòng thứ hai có nhãn "$a=6,\ r_l=0$" và "$a=6,\ r_l=-1$".
  - Đủ.
- **L01-6-06.** $P_l=\tfrac12\cdot0+\tfrac12\cdot\tfrac12=\tfrac14$, $P_w=\tfrac12\cdot\tfrac13+\tfrac12\cdot\tfrac12=\tfrac5{12}$.
  - ½ là xác suất chọn mỗi ô (nhãn "chọn đều 4 và 6").
  - 0 và ½ là $P_l$ của ô 4 và ô 6; ⅓ và ½ là $P_w$ của chúng. Các số này đọc trên đồ thị.
  - Đủ. Còn thiếu dòng số cho câu "kỳ vọng cách trộn nằm giữa", chẳng hạn $\tfrac13<\tfrac5{12}<\tfrac12$ với $(1,0,0)$ và $0<\tfrac16<\tfrac13$ với $(1,0,-1)$.
- **L01-6-08.** Thưởng nhấp 1, không nhấp 0, nên giá trị là xác suất nhấp. Đủ.
- **L01-6-12, L01-6-13.** $\mathcal A(p'')=\{2,6,8\}$, ô 5 có quân. X 6 cho $R=1$ và hết ván; giá trị sau đó bằng 0. Với $(1,0,-1)$, X 6 vẫn thắng ngay. Đủ.

---

## Đối chiếu các đề xuất lần trước

| # | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| 1 | Bỏ mâu thuẫn ánh xạ công thức → hệ quả (L01-6-07 và L01-6-09) | Đã làm, tốt | Dòng ánh xạ ở L01-6-07 đã bỏ; ký hiệu chỉ còn ở tiêu đề cụm của L01-6-09. Cụm 3 ghi "$\mathbb E_\pi$, $\max_\pi$". Lỗi duy nhất có thể làm sinh viên hiểu sai ở vòng trước đã hết. |
| 2 | Phản ví dụ trộn: bước kết luận, dòng thay số, trang riêng (L01-6-06) | Phần lớn | Đã có hai dòng $P_l$, $P_w$ và vế "nên không đứng đầu". Câu kết này chưa chính xác (điểm 1). Chưa có dòng số cho kỳ vọng trộn. Chưa tách trang. |
| 3 | Lý do cho hàng "an toàn trước" (L01-6-06) | Một phần | "Thời gian bù va chạm hiếm" đã nêu cơ chế, nhưng chưa có "mọi mức phạt hữu hạn". Ô "xét an toàn trước" vẫn nhắc lại tên mục tiêu. Chưa có chú giải ô vàng, chữ nghiêng. |
| 4 | Gộp hai sơ đồ; đổi H4, H5, cột "H" | Một phần | H4 đã đổi thành "giá trị trạng thái mới". Hai sơ đồ chưa gộp, ô "vì" của H5 chưa đổi, cột vẫn là "H". |
| 5 | $r_l$ ở L01-6-03; nhãn dòng thay số ở L01-6-04 | Đã làm, tốt | "chỉ đổi $r_l$: thưởng khi thua" và nhãn "$a=6,\ r_l=\cdot$". Kiểu tô hai giá trị lớn nhất (⅓ xanh đậm, ½ đen đậm) vẫn chưa thống nhất; chỉ là tinh chỉnh. |
| 6 | "vật ghi điểm hiện lại" (L01-6-05) | Đã làm | Tốt. |
| 7 | Tinh chỉnh L01-6-08 | Chưa làm | Tiêu đề vẫn dài hai dòng; "độc lập giữa các lượt" vẫn lặp với nhãn hình. Tên tiếng Anh của gán công, thăm dò thuộc lần đầu ở mạch 2, mạch 4, nên tôi rút ý này. |
| 8a | Lý do cho câu (c) (L01-6-10) | Đã làm | "(c) H4: nhiều trạng thái." |
| 8b | Câu (b) của L01-6-11 | Chưa làm | Vẫn là "Có cách tốt hơn để giải bài toán không?" |
| 8c | (c) của L01-6-13 đủ ba ý | Đã làm | "$R=1$, kết thúc; giá trị 0." |
| 9 | Bố trí lại L01-6-06 đến L01-6-09 | Chưa làm | L01-6-06 vẫn gánh bảng ba hàng, đồ thị và phép trộn. Vòng sơ đồ, bandit, sơ đồ vẫn giữ. |

---

## Những điểm cần sửa, theo mức ưu tiên

### 1. Câu kết của phản ví dụ trộn sai trong trường hợp hòa (L01-6-06)
*Tiêu chí: Cân bằng trực giác–chứng minh, Hiểu trực quan thuật toán.*

"Với mọi thưởng, kỳ vọng cách trộn nằm giữa hai kỳ vọng, nên không đứng đầu" sai ở trường hợp hòa. Lấy $r_l=-\tfrac13$:
- ô 4: $\tfrac13$;
- ô 6: $\tfrac12-\tfrac13\cdot\tfrac12=\tfrac13$;
- ô 9: $0$;
- ô 8: $-\tfrac29$;
- cách trộn: $\tfrac13$.

Cách trộn **đứng đầu**, nhưng đứng cùng ô 4 và ô 6. Điều thật sự chứng minh được là: trộn chỉ đứng đầu khi ô 6 cũng đứng đầu. Khi đó tác tử làm lớn nhất lợi tức kỳ vọng có thể chọn ô 6 và vượt ngưỡng. Sinh viên giỏi sẽ tìm ra phản ví dụ này. Sinh viên còn lại sẽ nhớ một mệnh đề sai.

Cách sửa: thay câu kết bằng **"Kỳ vọng cách trộn nằm giữa; trộn đứng đầu thì ô 6 cũng đứng đầu."** Câu này khoảng 15 âm tiết, ngắn hơn câu cũ (17), nên vẫn không vượt trần.

### 2. L01-6-06 quá tải; hình lịch sử mất ở trạng thái cuối; "va chạm" chưa nối với "thua"
*Tiêu chí: Mạch dẫn dắt, Trực quan hóa, Hiểu trực quan thuật toán.*

- Trang mang ba mục tiêu cùng một phản ví dụ có tính số. Theo ước tính của tôi, trang đã chạm trần 60: bảng khoảng 38 âm tiết, câu kết 17, nhãn đồ thị. Vì vậy không thêm được chú giải hay lý do nào.
- Hình hai lịch sử bị đồ thị thay ở trạng thái cuối. Bản tĩnh không còn ví dụ nào cho hàng "phụ thuộc lịch sử".
- Bảng nói "va chạm không quá ngưỡng", nhưng đồ thị đặt ngưỡng lên $P_l$. Sinh viên phải tự đoán rằng ở $p'$, thua đóng vai va chạm.

Cách sửa: tách thành hai trang, lấy chỗ từ việc gộp L01-6-07 với L01-6-09 (điểm 3). Tổng số trang không đổi.
- **L01-6-06 "So sánh: các mục tiêu giả thuyết gặp khó"** (trần 60):
  - Giữ bảng ba hàng. Đặt hình hai lịch sử thành một dải nhỏ ngay dưới hàng "phụ thuộc lịch sử" và hiện ở trạng thái cuối.
  - Hàng an toàn: "Vì sao" ghi **"mọi mức phạt hữu hạn đều bị thời gian bù"**. "Cách vượt" ghi **"so an toàn trước, hòa mới so thời gian"**, tức là nói rõ thứ tự từ điển.
  - Hàng ngưỡng: "Vì sao" ghi "trộn được ưu tiên (trang sau)".
  - Thêm một dòng chú giải dưới bảng: "vàng: vẫn một thưởng · nghiêng: ngoài một thưởng". Hoặc bỏ chữ nghiêng.
- **L01-6-07 mới "Ý tưởng chứng minh: trộn ô 4 và ô 6 ở $p'$"** (có hình, trần 40):
  - Tiêu đề đồ thị: "$p'$: thắng nhiều nhất, thua ≤ ¼ (thua thay va chạm)".
  - Giữ đồ thị hiện có, hiện dần: hai điểm, ngưỡng, đoạn nối và trung điểm vàng.
  - Thêm bên dưới hai trục số nằm ngang, mỗi trục một mã hóa. Trục $(1,0,0)$: ô 4 ở ⅓, trộn ở 5⁄12, ô 6 ở ½. Trục $(1,0,-1)$: ô 6 ở 0, trộn ở ⅙, ô 4 ở ⅓. Chấm trộn luôn nằm giữa hai đầu. Chấm thêm một vạch mờ cho trường hợp $r_l=-\tfrac13$: ba chấm trùng nhau ở ⅓, nhãn "hòa: ô 6 cũng đứng đầu".
  - Công thức hiển thị: giữ khối $P_l$, $P_w$ hiện có. Thêm $\mathbb E_{\text{trộn}}[G_0]=\tfrac12\mathbb E_4[G_0]+\tfrac12\mathbb E_6[G_0]$ (là công thức hiển thị thứ hai).
  - Kết luận như ở điểm 1.

Sinh viên khi đó thấy được cả ba bước: mục tiêu xếp trộn đứng đầu; lợi tức kỳ vọng luôn đặt trộn ở giữa; nên không có thưởng nào loại được ô 6.

### 3. Hai sơ đồ hệ quả lặp nhau và hiện theo hai thứ tự; H5 chưa có lý do (L01-6-07, L01-6-09)
*Tiêu chí: Mạch dẫn dắt, Từ lý thuyết đến thuật toán, Trực quan hóa.*

- L01-6-09 đã chứa trọn L01-6-07, cộng thêm khung cụm, ký hiệu và cột phần. Hai trang xếp bảy dòng theo hai thứ tự khác nhau. Giữa chúng là bandit, nên sinh viên đi một vòng sơ đồ, bandit, sơ đồ.
- Theo ước tính, L01-6-09 vượt trần 30 của trang có hình. Riêng các nhãn dài hơn 5 âm tiết đã khoảng 40: "cận cần L hữu hạn, lượt có thể vô hạn", "định lại lợi tức, chính sách tối ưu", "Lập kế hoạch, biết mô hình", "Nhiều tác tử, học phần thưởng", "mục tiêu khó viết thành số", "chỉnh trực tiếp chính sách". Nên chạy `deck_lint.py` để xác nhận.

Cách sửa:
- Gộp thành một trang **"Hệ quả của giả thuyết và bảy phần"**. Giữ câu dẫn "Khi biểu diễn được mục tiêu, cần tìm chính sách tối ưu." Lượt bấm 1–4 hiện từng cụm, lượt 5 hiện cột phần. Trang giải phóng dùng cho điểm 2.
- Rút nhãn: H1 "vì" còn "lượt có thể vô hạn", vì cận $L$ đã học ở L01-3-08. H1 "việc cần làm" còn "định lại lợi tức".
- H5 "vì": thay "$\mathbb E_\pi[G_0]$ đổi theo $\pi$" bằng **"quá nhiều hành động để so"**, song song với "quá nhiều trạng thái" của H4. Sinh viên sẽ thấy vì sao chọn qua giá trị gặp khó.
- Đổi cột "H" thành "hệ quả". Thêm một dòng nhỏ cạnh cột phần: "thứ tự học: I → VII". Như vậy chuỗi I, II, III, VI, IV, V, VII không bị đọc nhầm thành thứ tự học.

### 4. Hàng "gặp khó" chưa nối tới phần nào (L01-6-06 → L01-6-09)
*Tiêu chí: Từ lý thuyết đến thuật toán.*

Mỗi khái niệm phải dẫn tới một câu hỏi mà phần sau giải. "Ghi vào trạng thái" thuộc việc mô hình hóa bài toán (H1, phần I). "Ràng buộc riêng" và "so an toàn trước" thì không có ô nào trên sơ đồ hệ quả. Cụm 4 "nới giả thiết" chỉ nói "mục tiêu khó viết thành số → học từ sở thích".

Cách sửa: trong ô "vì" của H7, đổi "mục tiêu khó viết thành số" thành **"mục tiêu ngoài một thưởng"** và viền nét đứt giống thẻ "gặp khó" ở L01-7-01. Sinh viên sẽ thấy các mục tiêu gặp khó ở L01-6-06 rơi vào cụm "nới giả thiết". Nếu không muốn đổi ô H7, thêm vào nhãn cột "Cách vượt" của L01-6-06 số phần tương ứng: "(I)" cho hàng lịch sử, "(VII)" cho hai hàng còn lại. Bảy phần đã được nêu tên ngay trong mạch, nên cách này không nêu tên bài sau.

### 5. Tinh chỉnh L01-6-08
*Tiêu chí: Hiểu trực quan thuật toán, nhẹ.*

- Rút tiêu đề còn "Bài toán chọn lặp lại một bước (multi-armed bandit)". Đặt một ô cam "H3" nhỏ ở góc hình, cùng màu với ô H3 của sơ đồ.
- Bỏ "độc lập giữa các lượt" khỏi dòng định nghĩa, vì nhãn hình "các lượt độc lập" đã nói ý này. Chỉ việc này đã bớt 5 âm tiết. Theo ước tính, trang hiện khoảng 36–39 âm tiết, vượt trần 30.

### 6. Bài tập L01-6-11 (b)
*Tiêu chí: Từ lý thuyết đến thuật toán.*

"Có cách tốt hơn để giải bài toán không?" quá mở, không gợi tới hệ quả nào. Thay bằng **"Nếu biết cách O chọn, X làm gì khác?"** để sinh viên đối chiếu H2 (lập kế hoạch) với H3, H6.

### 7. Tinh chỉnh nhỏ
- **L01-6-04:** tô hai giá trị lớn nhất cùng một kiểu, ví dụ viền vàng ô ½ ở cột "chỉ tính thắng" và ô ⅓ ở cột "thắng trừ thua", thay cho xanh đậm và đen đậm.
- **L01-6-01:** có thể đổi "Phải kiểm cho từng mục tiêu." thành "Giả thuyết, chưa phải định lý: kiểm cho từng mục tiêu." Như vậy sinh viên không thấy L01-6-06 mâu thuẫn với chữ "mọi" của định nghĩa.
- **L01-6-13 (a):** thêm "$\mathcal A(p'')=\{2,6,8\}$" vào chữ lời giải. Hiện nó chỉ có ở nhãn hình.

---

## Mạch dẫn dắt

**Những đoạn đã liền:**
- L01-6-01 → L01-6-04: phát biểu, kiểm tra, ví dụ hai mã hóa có cây và bảng.
- L01-6-04 → L01-6-05: "Cả hai hợp lệ: hai mục tiêu", rồi cố định một mục tiêu để thấy thưởng đặt sai.
- L01-6-05 → L01-6-06: "đổi thưởng, giữ trạng thái" đối lại các mục tiêu mà đổi thưởng chưa đủ.
- L01-6-06 → L01-6-07: câu dẫn "Khi biểu diễn được mục tiêu…".
- L01-6-12 → L01-6-13: có nước thắng ngay thì mã hóa không đổi lựa chọn, đối lại $p'$.

**Những chỗ còn lệch:**
- L01-6-06 gánh ba ý cùng một phản ví dụ.
- L01-6-07 → L01-6-08 → L01-6-09 đi vòng qua hai sơ đồ gần trùng nhau, theo hai thứ tự khác nhau.

**Bố trí đề xuất (vẫn 14 trang):**

| Vị trí | Nội dung |
|---|---|
| L01-6-00 đến L01-6-05 | giữ nguyên |
| L01-6-06 | bảng gặp khó, hình hai lịch sử ở trạng thái cuối, chú giải |
| L01-6-07 | "Ý tưởng chứng minh: trộn ô 4 và ô 6 ở $p'$" |
| L01-6-08 | sơ đồ gộp hệ quả và bảy phần |
| L01-6-09 | bandit, phóng to H3 |
| L01-6-10 đến L01-6-13 | giữ nguyên, sửa L01-6-11 (b) |

## Kiểm tra khung và luật

- **L01-6-00:** năm cụm từ khóa, đúng NT-RL-18.
- **Khung khái niệm:** giả thuyết (định nghĩa L01-6-01, ví dụ L01-6-02 đến L01-6-04, phi ví dụ L01-6-05 và L01-6-06, nguồn Clark và Amodei, phân loại đặt sai và gặp khó); bandit đủ khung ở L01-6-08.
- **Câu hỏi, bài tập:** "Câu hỏi:" ở L01-6-10; bài tập không lời giải ở L01-6-11; bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối (L01-6-12, L01-6-13).
- **Mật độ (ước tính, chưa chạy `deck_lint.py`):** L01-6-06 sát trần 60; L01-6-08 và L01-6-09 có thể vượt trần 30 của trang có hình.
- **Không trừ điểm** vì bài không có thuật toán, mã giả, chạy tay hay trang cài đặt.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Có một câu cần làm rõ:

1. Ở L01-6-06, hình hai lịch sử và đồ thị trộn nằm cùng vị trí, nên trạng thái cuối chỉ còn đồ thị. Đây là chủ ý (hình lịch sử chỉ để xem lúc trình chiếu) hay lỗi xếp lớp? Nếu là chủ ý, bản PDF hay ảnh in vẫn mất ví dụ của hàng "phụ thuộc lịch sử". Cách tách trang ở điểm 2 giải quyết luôn việc này.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại được từ L01-6-01, L01-6-06 và câu dẫn ở L01-6-07, nhưng phần Kể lại còn hở ở hàng lịch sử, hàng an toàn (L01-6-06) và lý do của H5. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: mã hóa, đặt sai và bandit kể trọn được; còn phải đoán "thua thay va chạm" và "xét an toàn trước" ở L01-6-06, ô "vì" của H5 chưa phải lý do. |
| Mạch dẫn dắt | 8 | Mốc 8: L01-6-01 đến L01-6-06 liền mạch và mâu thuẫn ánh xạ đã hết, nhưng L01-6-06 quá tải và vòng L01-6-07 → L01-6-08 → L01-6-09 lặp sơ đồ theo hai thứ tự. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: cây $p'$, đồ thị trộn, hình bandit và bàn lời giải mang ý chính; hình hai lịch sử mất ở trạng thái cuối, câu "nằm giữa" chưa được vẽ. |
| Liên kết ví dụ–toán | 9 | Mốc 9: mọi số hạng ở L01-6-01, L01-6-03, L01-6-04 và hai dòng $P_l$, $P_w$ của cách trộn đều có nghĩa và có dòng thay số từ $p'$; chỉ còn tinh chỉnh là dòng số cho kỳ vọng trộn theo hai mã hóa. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: đổi mã hóa có cả trực giác lẫn phép tính, phản ví dụ trộn có đồ thị và bổ đề "nằm giữa", nhưng câu kết sai ở trường hợp hòa ($r_l=-\tfrac13$) và hàng an toàn thiếu "mọi mức phạt hữu hạn". |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: bảy hệ quả đều dẫn tới một phần, ký hiệu cụm khớp công thức, H3 có hai nguồn và được bandit minh họa; H5 chưa có lý do, các mục tiêu gặp khó chưa nối tới phần nào. |
