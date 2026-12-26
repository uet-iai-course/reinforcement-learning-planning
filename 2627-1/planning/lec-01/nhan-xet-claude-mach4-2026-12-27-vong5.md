# Nhận xét của Claude CLI (thay Codex): mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01 (2026-12-27)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `d757d5e`; 16 trang (L01-4-00, L01-4-01, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-4-11, L01-4-12, L01-4-13, L01-4-14, L01-4-15).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-27-vong4.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 9,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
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
# Nhận xét mạch 4 (bản sửa lần này): Chính sách, hàm giá trị và mô hình

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 3 cho tôi tính lợi tức của một ván đã chơi xong. Nhưng ở $q$, X phải chọn giữa ô 6 và ô 9 trước khi biết lợi tức (L01-4-01). Vì vậy X cần một quy tắc chọn, tức chính sách. Cùng thế cờ $q$, mỗi chính sách cho một xác suất thắng khác nhau (L01-4-05), nên cần một con số đánh giá trạng thái dưới một chính sách, tức giá trị. Muốn tính trước con số này ở $p$ thì phải biết O đáp thế nào (L01-4-09), nên cần mô hình. Dùng mô hình để xét trước gọi là lập kế hoạch, và lập kế hoạch với mô hình sai thì chọn kém (L01-4-12). Mạch khép lại bằng AlphaGo/DQN để phân loại có mô hình và phi mô hình (L01-4-13), rồi một câu hỏi phân biệt ba thành phần và một bài tập về tham lam và thăm dò.

Tôi kể lại được ý đồ này chỉ từ L01-4-01, L01-4-05, L01-4-09 và L01-4-12.

### 2. Các khái niệm

**Chính sách (L01-4-01 → L01-4-03)**
- *Ý tưởng:* ở mỗi trạng thái chưa kết thúc, chính sách gán cho mỗi ô trống một xác suất được chọn.
- *Cách làm:* X nhìn bàn, lấy tập ô trống $\mathcal A(s)$, rồi chọn theo các xác suất đó.
  - Ở $q$, $\pi_u$ chia đều ½ và ½.
  - $\pi_w$ ưu tiên nước thắng, nếu không có thì chọn đều, nên cho 1 và 0.
  - $\pi_d$ theo thứ tự "thắng, chặn, trống; ô nhỏ trước", cũng cho 1 và 0.
- *Vì sao giải được vấn đề:* X quyết định được ngay mà không cần biết trước lợi tức.
- *Phi ví dụ:* mỗi phi ví dụ vi phạm đúng một gạch đầu dòng của L01-4-02.
  - "Đánh ô 5" sai vì ô 5 đã có quân.
  - 0,6 + 0,6 sai vì tổng bằng 1,2.
  - "Ô O định đánh" sai vì X không biết ý định của O, tức quy tắc không chỉ dựa vào trạng thái.

**Tất định ⊂ ngẫu nhiên (L01-4-04)**
- *Ý tưởng:* chính sách tất định dồn toàn bộ xác suất vào một ô ở *mọi* trạng thái.
- *Cách làm:*
  - $\pi_d$ ở $q$ cho (1, 0), ở $p$ cho (0, 0, 0, 1). Nhờ quy tắc "ô nhỏ trước", lúc nào nó cũng chọn đúng một ô, nên nằm trong elip nhỏ.
  - $\pi_w$ chọn một ô ở $q$ nhưng chia đều ¼ ở $p$, nên là phi ví dụ của tất định.
- *Khác khái niệm trước:* đây là phân loại bên trong khái niệm chính sách. Công thức chỉ thị biến một hành động thành một phân phối.

**Hàm giá trị (L01-4-05 → L01-4-08)**
- *Ý tưởng:* giá trị là lợi tức trung bình khi xuất phát từ một trạng thái và chơi theo một chính sách cố định, với luật cố định.
- *Cách làm (L01-4-07):* từ $q$ có hai nhánh.
  - X 6 thì thắng, $G=1$.
  - X 9 thì O chỉ còn ô 6 và ván hòa, $G=0$.
  - Nhân xác suất mỗi nhánh với $G$ của nhánh rồi cộng: $\pi_u$ cho ½, $\pi_w$ và $\pi_d$ cho 1.
  - Câu "chỉ $\pi$ tạo ngẫu nhiên" cho biết ở đây chỉ phải lấy trung bình theo cách X chọn.
- *Vì sao cần:* con số này so được các chính sách trên cùng một trạng thái mà không phải chơi thật.
- *Khác lợi tức:* lợi tức thuộc về một ván, còn giá trị là trung bình trên các ván có thể xảy ra.
- *Phi ví dụ (L01-4-08):* "giá trị của $q$ là ½" thiếu chính sách; "$R_1=0$" chỉ là thưởng ngay.
- *Tính chất:* thắng 1, khác 0 nên $G\in\{0,1\}$ và giá trị là xác suất thắng.
- *Giới hạn:* cây nhỏ thì liệt kê được, cây lớn thì phải ước lượng.
- *Phải đoán nhỏ (L01-4-08):* trang không nói hình robot minh họa điều gì. Đặt ngay cạnh câu "giá trị là xác suất thắng", các số 0,7; 0,8; 0,9 dễ bị đọc thành xác suất. Tôi phải tự nhẩm $1-3\cdot0{,}1$ để thấy đây là lợi tức tất định, không phải xác suất.

**Tính trước bốn kỳ vọng ở $p$ (L01-4-09)**
- *Cách làm:* cố định từng nước đầu, lấy trung bình theo ba nước đáp của O, mỗi nước ⅓.
  - X 4 cho ⅓. X 1 và X 6 cho ⅔.
  - X 9 cho 1, vì bàn "X đi ô 9" có hai đường thắng mà O chỉ chặn được một.
  - Lấy trung bình lần thứ hai theo ¼ của $\pi_w$ thì được $v_{\pi_w}(p)=\tfrac23$. $\pi_d$ luôn chặn ô 9 nên $v_{\pi_d}(p)=1$.
- *Kết luận của trang:* tính trước cần luật, mà luật gồm cả cách O chọn. Câu này nay khớp với "luật cố định" ở L01-4-06.

**Mô hình (L01-4-10, L01-4-11)**
- *Ý tưởng:* từ cặp (trạng thái, hành động), mô hình dự báo trạng thái kế tiếp và thưởng ngay, hoặc phân phối của chúng.
- *Cách làm:* từ $p$ với X 4, mô hình cho ba nhánh O 1, O 6, O 9, mỗi nhánh ⅓, thưởng đều bằng 0. Nhánh O 1 tới $q$. $G_0=1$ nằm ngoài khung "một bước".
- *Phi ví dụ:* chính sách trả xác suất chọn, giá trị trả lợi tức kỳ vọng. Chỉ mô hình dự báo phản hồi của môi trường.
- *Nguồn gốc:* mô hình cho sẵn, hoặc học từ kinh nghiệm bằng cách "đếm nước O".

**Lập kế hoạch với mô hình sai (L01-4-12)**
- *Ý tưởng:* xét trước bằng mô hình rồi chọn nước có kết quả dự báo lớn nhất.
- *Cách làm:*
  - Mô hình sai cho rằng O luôn đánh ô nhỏ nhất. Khi đó cả bốn nước đều được dự báo là thắng, bằng nhau nên lấy ô 1.
  - Với mô hình đúng (σ), X 1 chỉ thắng ⅔, vì nhánh O 9 bị bỏ sót.
  - Cột mô hình đúng chính là bốn kỳ vọng của L01-4-09, nên tôi thấy L01-4-09 là lập kế hoạch với mô hình đúng.
- *Phi ví dụ:* tra giá trị, không xét trước.
- *Phải đoán nhỏ:* trang không nói vì sao tác tử lại có mô hình sai "O đánh ô nhỏ nhất". Tôi phải tự nối với "học từ kinh nghiệm" ở L01-4-11.

**Có mô hình và phi mô hình (L01-4-13)**
- *Ý tưởng:* có mô hình thì xét trước, như AlphaGo với mô hình là luật cờ vây. Phi mô hình thì "học trực tiếp", như DQN.
- **Không rút ra được từ trang chiếu (L01-4-13):** hai vế "xét trước" và "học trực tiếp" không loại trừ nhau. Trên chính bảng, AlphaGo cũng học trực tiếp mạng đề xuất và mạng đánh giá. Ô Mô hình của DQN ghi "không", nên tôi hiểu phi mô hình là *không có* mô hình. Với cách hiểu đó, câu hỏi ở L01-5-03 ("Có trình giả lập, DQN có mô hình hay phi mô hình?") sẽ dẫn tôi tới đáp án sai. Trang chưa nêu tiêu chí quyết định là *có dùng mô hình để xét trước hay không*.

**Câu hỏi và bài tập (L01-4-14, L01-4-15)**
- L01-4-14: bảng tỉ lệ thắng thống kê từ các ván X chơi theo $\pi_w$ là ước lượng $v_{\pi_w}$. Nó không dự báo bước tới và không chọn nước.
- L01-4-15: nếu ô 9 (thực ra tốt nhất theo L01-4-09) bị đánh giá thấp, X tham lam có thể không bao giờ thử lại ô 9. Thăm dò sửa được ước lượng nhưng có thể mất ván trước mắt.

### 3. Ý nghĩa các công thức chính

- **$\pi(a\mid s)\ge0$, $\sum_{a\in\mathcal A(s)}\pi(a\mid s)=1$ (L01-4-02):**
  - $\pi(a\mid s)$ là xác suất chọn ô $a$ khi đang ở $s$.
  - Tổng chỉ chạy trên ô trống, nên ô đã có quân không được nhận xác suất.
  - Thay số ở L01-4-03: $\tfrac12+\tfrac12=1$ hợp lệ, $0{,}6+0{,}6=1{,}2$ bị loại.
- **$\pi(a\mid s)=1$ nếu $a=\pi(s)$, bằng 0 nếu khác (L01-4-04):**
  - Công thức biến "một ô" thành một phân phối, nên phân phối đó thỏa hai điều kiện trên.
  - Thay số: $\pi_d$ ở $p$ cho (0, 0, 0, 1).
- **$v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ (L01-4-06):**
  - (3) cố định trạng thái xuất phát.
  - (2) là tổng thưởng tới hết lượt.
  - (1) lấy trung bình theo cách X chọn (do $\pi$) và cách O đáp (thuộc luật, được giữ cố định).
  - Thay số: $\tfrac12\cdot1+\tfrac12\cdot0$ (L01-4-07) và $\tfrac14(\tfrac23+\tfrac13+\tfrac23+1)$ (L01-4-09). Trong mỗi tích, thừa số đầu là xác suất của nhánh, thừa số sau là lợi tức hay kỳ vọng của nhánh.
- **$(S_t,A_t)\mapsto(S_{t+1},R_{t+1})$ (L01-4-10):**
  - Đầu vào là thế cờ và nước đang xét. Đầu ra là thế cờ kế tiếp và thưởng ngay.
  - Thay số: $S_0=p$, $A_0=$ X 4, xác suất ⅓ thì $S_1=q$, $R_1=0$.
  - Dự báo này được dùng để xét trước ở L01-4-12.

Ý 3 làm được đầy đủ từ mặt trang.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất trước | Trang | Mức thực hiện | Ghi chú |
|---|---|---|---|
| Quy tắc chọn khi hai nước cùng mức của $\pi_d$ | L01-4-01 | **Tốt** | "thắng, chặn, trống; ô nhỏ trước". $\pi_d$ nay chọn đúng một ô ở mọi thế cờ, nên chữ "X 1 hay 6" ở L01-4-09 (hàng tính theo $\pi_w$) không còn mâu thuẫn. |
| Bỏ tiêu đề cột "Quy tắc" để hai cột ô 6, ô 9 khỏi xuống dòng | L01-4-01 | Một phần | Đã bỏ tiêu đề, nhưng "ô 6" và "ô 9" vẫn xuống hai dòng. |
| Câu cuối "Tính trước cần luật, gồm cách O chọn" | L01-4-09 | **Tốt** | Nay khớp nghĩa với "luật cố định" ở L01-4-06 và bảng tổng kết L01-7-02. Chưa thêm "(σ)". |
| "O chọn đều (σ), X chơi tiếp theo $\pi_w$"; ngoặc "X chọn đều" dưới ¼; bỏ nhãn tím | L01-4-09 | Chưa | Vẫn ghi "X theo $\pi_w$" và vẫn có nhãn "X chọn đều → $v_{\pi_w}(p)=2/3$". Nay chỉ còn là tinh chỉnh. |
| Phi ví dụ "tra giá trị, không xét trước" | L01-4-12 | **Tốt** | Vế "không xét trước" đối thẳng với định nghĩa. |
| Cột "mô hình đúng (σ)" | L01-4-12 | **Tốt** | Cầu nối L01-4-09 → L01-4-12 nay hiện ngay trên mặt trang. |
| "Thắng 1, khác 0" thay cho $(1,0,0)$ | L01-4-08 | **Tốt** | |
| Trả hai hàng trên về độ đậm thường; phóng hình khoảng 80% | L01-4-11 | Chưa | Hai hàng chính sách và giá trị vẫn mờ ở trạng thái cuối. Hình vẫn chiếm khoảng một nửa bề rộng. |
| Cột "Loại" | L01-4-13 | Chưa | Hai gạch đầu dòng nay ghi "như AlphaGo", "như DQN", nên đã gắn được loại vào hệ thống. Nhưng vế phi mô hình chỉ còn "học trực tiếp" (xem điểm sửa 1). |
| "mạng đánh giá thế cờ" | L01-4-13 | **Tốt** | |
| Ghi hành động lên hai nhánh | L01-4-05 | Chưa | Nhánh vẫn chỉ có xác suất. |
| Phóng hai bảng $q$, $p$; viền ô "1" của $\pi_d$ | L01-4-04 | Chưa | |
| "chỉ dựa vào trạng thái" | L01-4-02 | **Tốt** | |
| Tiêu đề "Câu hỏi: bảng tỉ lệ thắng là gì" | L01-4-14 | **Tốt** | |
| "đếm từ ít ván" (tùy chọn) | L01-4-12 | Chưa | Xem điểm sửa 4. |

Hai lỗi có thể gây hiểu sai ở vòng trước đều đã sửa đúng ý: $\pi_d$ chưa có quy tắc chọn khi hai nước cùng thắng, và "luật" được dùng theo hai nghĩa. Ký hiệu $(1,0,0)$ dùng sớm cũng đã được bỏ.

Tôi kiểm lại 12 nhánh ở L01-4-09, 4 dự báo của mô hình sai ở L01-4-12 và hai nhánh ở L01-4-07: tất cả đều đúng.

---

## Những điểm cần sửa, theo thứ tự ưu tiên

### 1. L01-4-13: tiêu chí phi mô hình phải là "không xét trước", không phải "không có mô hình"
**Tiêu chí: Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.**

**Vấn đề.** "Xét trước" và "học trực tiếp" không phải hai vế loại trừ nhau, vì AlphaGo cũng học trực tiếp hai mạng. Ô "Mô hình: không" của DQN khiến sinh viên hiểu phi mô hình là *không có* mô hình. Cách hiểu này va với L01-5-03, nơi DQN có trình giả lập. Trong khi đó L01-4-12 đã có sẵn đúng vế phân biệt: "tra giá trị, không xét trước".

**Đề xuất** (trang "So sánh …", trần 60, còn chỗ):
- Gạch đầu dòng 2 sửa thành **"Phi mô hình (model-free), như DQN: không xét trước, học từ tương tác."** Câu này khớp chữ với phi ví dụ ở L01-4-12 và với ô "học từ tương tác" ở L01-6-09.
- Gạch đầu dòng 1 sửa thành **"Có mô hình (model-based), như AlphaGo: xét trước bằng mô hình."**
- Cột Mô hình:
  - AlphaGo: **"luật cờ vây, cho sẵn"**, nối với "Mô hình cho sẵn" ở L01-4-11.
  - DQN: **"không dùng"** thay cho "không". Cách viết này nói về việc dùng, không phải việc có, nên không trả lời trước câu hỏi của L01-5-03 mà chỉ làm rõ tiêu chí để sinh viên tự trả lời.
- (Tùy chọn) Ô Giá trị của DQN: **"kỳ vọng sau từng lệnh"**, cho sinh viên nhận ra đây cùng loại với cột "kỳ vọng sau nước" ở L01-4-09.

### 2. L01-4-11: phi ví dụ phải đọc được ở trạng thái cuối
**Tiêu chí: Trực quan hóa.**

Hai hàng chính sách và giá trị *là* phi ví dụ của mô hình, nhưng ở ảnh chụp cuối chúng mờ tới mức khó đọc "ô 6: 1", "xác suất chọn".
- Ở lượt bấm 2, trả hai hàng về độ đậm thường. Giữ viền nhấn cho hàng mô hình.
- Thêm ngoặc bên trái gom hai hàng trên, nhãn **"phi ví dụ"**, và nhãn **"ví dụ"** cạnh hàng mô hình. Mỗi nhãn ≤ 5 âm tiết nên không tính vào số đếm.
- Phóng hình ra khoảng 80% bề rộng; hai bên đang trống.
- Đổi "r = 0" thành "$R_1=0$" cho thống nhất với L01-4-10. Chữ $r$ thường chưa xuất hiện trước đó trong bài.

### 3. L01-4-05: ghi hành động lên hai nhánh
**Tiêu chí: Trực quan hóa (hình phải đọc kèm chữ ở trang khác).**

Sinh viên thấy "$\pi_u$: ½, $\pi_w$: 1" trên nhánh tới 1 nhưng không biết đó là nước nào, phải chờ tới L01-4-07. Nên ghi **"X 6"** trên nhánh tới 1 và **"X 9, O 6"** trên nhánh tới 0, đúng như cây ở L01-4-07; nhãn ≤ 5 âm tiết. Thu khung tác tử lại để bàn $q$ to hơn: khung chiếm gần nửa trang mà chỉ chứa hai hộp chữ.

### 4. L01-4-12: nối "học từ kinh nghiệm" với "mô hình sai"
**Tiêu chí: Mạch dẫn dắt (một chỗ chuyển còn thiếu lý do).**

L01-4-11 kết thúc ở "học từ kinh nghiệm, đếm nước O". L01-4-12 đưa ngay ra mô hình "O đánh ô nhỏ nhất" mà không nói vì sao tác tử lại tin như vậy.

**Đề xuất.** Đặt cạnh tiêu đề cột "mô hình sai" một thẻ xám giống thẻ "đếm nước O" ở L01-4-11, ghi **"đếm từ ít ván"** (4 âm tiết, không tính). Sinh viên sẽ thấy ngay: đếm ít ván thì mô hình bỏ sót nhánh O 9, bỏ sót thì chọn sai. Đó chính là mục tiêu "Giải thích vì sao mô hình sai có thể gây chọn sai" ở L01-1-04.

### 5. L01-4-08: cho thấy 0,7 là lợi tức tất định, không phải xác suất
**Tiêu chí: Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Hình robot đứng cạnh câu "giá trị là xác suất thắng", và các số 0,7–1 cũng nằm trong [0, 1]. Sinh viên dễ đọc "0,7" thành "70% sạch".

**Đề xuất.** Dưới số trong ô 1, 2, 3 ghi đường tính bằng số: **"1 − 3·0,1"**, **"1 − 2·0,1"**, **"1 − 0,1"**. Cách ghi này chỉ dùng số nên không thêm âm tiết, và lặp đúng dòng "$1-3\cdot0{,}1=0{,}7$" ở L01-3-09. Hình khi đó tự nói: robot luôn hút được, giá trị nhỏ hơn 1 vì tốn bước đi, không vì rủi ro. Câu "$G\in\{0,1\}$ nên giá trị là xác suất thắng" cũng có phản ví dụ ngay bên cạnh.

---

## Tinh chỉnh trực quan

- **L01-4-01** (Trực quan hóa): nới hai cột "ô 6", "ô 9" để tiêu đề khỏi xuống dòng. Có thể bù bằng cách thu bớt cột "Cách chọn", vốn đang quá rộng.
- **L01-4-04** (Trực quan hóa): phóng hai bảng $q$, $p$ cho chữ trong ô gần cỡ chữ thân trang. Viền riêng ô "1" của $\pi_d$ ở cột ô 9, đặt đối diện bốn ô ¼ tô vàng của $\pi_w$, để mắt so được ngay "một ô" với "bốn ô".
- **L01-4-09** (nit): bỏ phần "X chọn đều →" trong nhãn tím, vì ¼ trong công thức đã nói điều đó. Dùng chỗ dư để sửa câu đầu thành "X đi tiếp theo $\pi_w$", tách rõ nước đầu (cố định) với các nước sau. Trang đang sát trần 30, cần kiểm bằng `deck_lint.py`.
- **L01-4-10** (nit): trên mũi tên nét đứt từ $q$ tới "X 6 thắng", ghi nhãn **"ngoài một bước"**, để sinh viên hiểu vì sao $G_0=1$ đứng ngoài khung vàng.
- **L01-4-03** (nit): các lý do cụ thể ("ô 5 có quân", "tổng bằng 1,2", "không biết ý định O") đã ứng đúng ba gạch đầu dòng của L01-4-02. Nếu đánh số (i), (ii), (iii) cho ba gạch đầu dòng ấy và ghi số tương ứng trong cột "Vì sao sai?", phép thử định nghĩa sẽ hiện ra mà không thêm chữ.

---

## Đánh giá trình tự (Mạch dẫn dắt)

| Khái niệm | Trang | Trình tự |
|---|---|---|
| Chính sách | L01-4-01 → L01-4-04 | động cơ → định nghĩa → ví dụ, phi ví dụ → phân loại tất định/ngẫu nhiên |
| Giá trị | L01-4-05 → L01-4-09 | động cơ → định nghĩa → tính tay ở $q$ → phi ví dụ và tính chất → tính tay ở $p$, dẫn sang mô hình |
| Mô hình | L01-4-10 → L01-4-11 | định nghĩa → ví dụ, phi ví dụ, nguồn gốc |
| Lập kế hoạch | L01-4-12 | định nghĩa → ví dụ (mô hình sai so với mô hình đúng) → phi ví dụ |
| Liên hệ thực tế, phân loại | L01-4-13 | AlphaGo/DQN, có/phi mô hình |

Sau đó là "Câu hỏi:" (L01-4-14) và "Bài tập: …" (L01-4-15), đúng khung.

Không có trang thừa, không lệch trình tự. Chỗ chuyển duy nhất còn thiếu lý do là L01-4-11 → L01-4-12 (điểm sửa 4). Chỗ này nhỏ: tiêu đề L01-4-12 đã báo trước "mô hình sai", và L01-4-10 đã ghi "có thể sai".

## Từ khái niệm đến bài toán con

| Khái niệm hay hệ quả trên trang | Câu hỏi mở ra | Phần của học phần (L01-6-09) |
|---|---|---|
| "Cây lớn phải ước lượng" (L01-4-07); bảng tỉ lệ thắng (L01-4-14) | Đánh giá trạng thái khi không liệt kê được | III, IV |
| $v_{\pi_d}(p)=1>v_{\pi_w}(p)=\tfrac23$ (L01-4-09) | So giá trị để có chính sách tốt hơn | I, V |
| "Tính trước cần luật, gồm cách O chọn" (L01-4-09) | Lập kế hoạch khi biết mô hình | II |
| "Đếm nước O"; mô hình sai bỏ sót nhánh (L01-4-11, L01-4-12) | Học mô hình rồi lập kế hoạch, và hậu quả của dự báo sai | VI |
| Phi mô hình (L01-4-13); tham lam và thăm dò (L01-4-15) | Học từ tương tác; thăm dò hay khai thác | III |

Mỗi khái niệm dẫn tới một câu hỏi cụ thể trên ví dụ chung, và mặt trang không nêu tên bài sau. Điểm sửa 1 làm hàng "phi mô hình" khớp chữ với ô "học từ tương tác" của L01-6-09.

## Câu hỏi cho tác giả

- Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định.
- Câu hỏi của vòng trước vẫn còn mở: nhãn "Phi ví dụ:" (L01-4-12, và nhiều trang ở các mạch khác) không có trong danh sách nhãn được phép. Tác giả coi đây là nhãn hợp lệ của khung GC-RL-23, hay thay bằng "Nhận xét."? Tôi không trừ điểm vì nhãn này.
- Số âm tiết ở các đề xuất trên tôi chỉ ước lượng, chưa chạy `deck_lint.py`. Hai trang cần kiểm khi đưa vào nguồn: L01-4-09 và L01-4-12, cả hai đều sát trần 30. Mọi đề xuất đều giữ nguyên số trang.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: L01-4-01, L01-4-05, L01-4-09, L01-4-12 cho kể lại đủ vì sao cần chọn, đánh giá, dự báo và hậu quả của dự báo sai, không cần kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi khái niệm đều có định nghĩa, ví dụ, phi ví dụ kèm lý do, và $\pi_d$ nay tất định thật; còn tiêu chí phi mô hình ở L01-4-13 ("học trực tiếp", "Mô hình: không") chưa phân định được, phải đoán là "không xét trước". |
| Mạch dẫn dắt | 9 | Mốc 9: bốn khái niệm đi đúng khung và cột "mô hình đúng (σ)" đã nối L01-4-09 với L01-4-12; chỗ chuyển L01-4-11 → L01-4-12 (mô hình sai từ đâu ra) chỉ còn là tinh chỉnh. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: L01-4-07, L01-4-09, L01-4-10, L01-4-12 mang ý chính bằng hình; còn nhánh thiếu hành động ở L01-4-05 (phải đọc L01-4-07), hai hàng phi ví dụ mờ ở L01-4-11, bảng nhỏ ở L01-4-04. |
| Liên kết ví dụ–toán | 9 | Mốc 9: ý 3 làm đủ, mọi công thức chính có dòng thay số từ thế cờ $p$, $q$, và "luật cố định" nay cùng nghĩa với L01-4-09; đường tính 0,7 ở L01-4-08 chỉ là tinh chỉnh. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: tất định ⊂ ngẫu nhiên, giá trị là xác suất thắng, ô 9 bảo đảm thắng và hậu quả của mô hình sai đều có trực giác trên ví dụ kèm lý do trên trang. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi khái niệm dẫn tới một bài toán con (ước lượng giá trị, cải thiện chính sách, lập kế hoạch, học mô hình, thăm dò) mà không nêu tên bài sau. |
