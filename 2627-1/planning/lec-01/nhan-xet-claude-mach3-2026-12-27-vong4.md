# Nhận xét của Claude CLI (thay Codex): mạch 3 "Phần thưởng và lợi tức", Bài 01 (2026-12-27)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `ea55c5a` cộng thay đổi chưa commit; 11 trang (L01-3-00, L01-3-01, L01-3-02, L01-3-03, L01-3-04, L01-3-05, L01-3-06, L01-3-07, L01-3-08, L01-3-09, L01-3-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach3-2026-12-27-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Phần thưởng và lợi tức" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/3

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
Ảnh đính kèm là 11 trang của phần này, đúng thứ tự trình chiếu (L01-3-00, L01-3-01, L01-3-02, L01-3-03, L01-3-04, L01-3-05, L01-3-06, L01-3-07, L01-3-08, L01-3-09, L01-3-10), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-3-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sau chỉnh sửa: Mạch 3 "Phần thưởng và lợi tức" (L01-3-00 → L01-3-10)

Căn cứ: 11 ảnh trong `trang/`, `mach.md`, `cac-mach-khac.md`, `nhan-xet-truoc.md`. Tôi không chạy được `deck_lint.py`, nên các số âm tiết dưới đây chỉ là ước lượng.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 2 kết luận rằng phải gộp phần thưởng thì mới đánh giá được cả ván. Mạch này trước hết quy định mỗi chuyển nhận một con số (phần thưởng). Sau đó nó chỉ ra rằng hai nước cùng nhận 0 vẫn có thể dẫn tới thắng hoặc thua, nên cần một đại lượng cộng mọi phần thưởng tới hết lượt (lợi tức). Mạch đi từ phần thưởng của một chuyển, qua lợi tức, cách tính ngược và cận của lợi tức, tới kết luận rằng một ván chưa đủ để đánh giá nước 4: cần nhiều diễn biến.

### 2. Các khái niệm và cách tính

**Chuyển và phần thưởng (L01-3-01 → L01-3-03).**
- *Ý tưởng:* sau mỗi lần X chọn và môi trường đáp lại, môi trường trả một số thực theo luật của bài toán.
- *Ví dụ:* ở ván thắng, R₁ = 0 và R₂ = 1. Bảng ở 3-01 quy định thắng được 1; hòa, thua và chưa hết ván đều được 0.
- *Phi ví dụ:* ba trường hợp, mỗi trường hợp thiếu một thuộc tính của định nghĩa. "Ô 9 đúng" không phải một số thực. Bỏ trống R₁ vi phạm "mỗi chuyển một số". X tự cộng điểm thì số đó không do bài toán quy định.
- Em kể lại được trọn vẹn.

**Lượt (L01-3-03).**
- *Định nghĩa:* các chuyển từ đầu tới T. Ví dụ em thấy ở trang sau: ván thắng có T = 2, ván thua có T = 1 (L01-3-04).
- Phi ví dụ của lượt, chẳng hạn đoạn từ p tới q chưa hết ván, thì **không rút ra được từ trang chiếu (L01-3-03, L01-3-04)**. Em tự đoán được nhưng trang không nói ra.

**Phần thưởng trễ (L01-3-04).**
- *Ý tưởng:* hậu quả của một nước chỉ hiện ra ở các chuyển sau.
- *Ví dụ:* X 4 và X 1 đều nhận R₁ = 0. Ván X 4 sau đó thắng, và mũi tên "nước 4 góp phần" vòng từ R₂ = 1 về nước đầu.
- *Phi ví dụ:* quảng cáo, vì biết ngay khách có bấm hay không.
- Đến L01-3-09, quảng cáo lại thành "nhiều lần ghé" với lợi tức là "tổng lần bấm". Nếu một lượt gồm nhiều lần ghé thì việc hiện quảng cáo lần này có ảnh hưởng tới lần ghé sau không, tức là có phần thưởng trễ không? Điều này **không rút ra được từ trang chiếu (L01-3-04, L01-3-09)**.

**Lợi tức (L01-3-05, L01-3-06).**
- *Ý tưởng:* đứng ở một mốc, cộng mọi phần thưởng còn nhận cho tới hết lượt.
- *Ví dụ:* ở ván thắng, G₀ = 0 + 1 = 1, G₁ = R₂ = 1, G₂ = 0. Ở ván thua, G₀ = 0. Hộp xanh giải thích rằng thưởng giữa ván bằng 0, nên G₀ = R_T.
- *Phi ví dụ:* chỉ lấy R₁ thì thiếu R₂. Đứng ở mốc 2 mà cộng R₁ + R₂ là cộng những gì đã nhận, tức nhìn về quá khứ.
- *Khác phần thưởng ở đâu:* phần thưởng chấm một chuyển, còn lợi tức chấm cả phần còn lại của lượt.

**Tính ngược lợi tức (L01-3-07).**
- *Ý tưởng:* phần tổng phía sau mốc t chính là lợi tức ở mốc t + 1, nên chỉ cần cộng thêm một khoản.
- *Các bước:* đợi ván kết thúc rồi ghi lợi tức ở mốc cuối bằng 0. Lùi một mốc, lấy phần thưởng của chuyển đó cộng với số vừa ghi. Lặp lại cho tới đầu lượt.
- Bảng có mũi tên xanh chỉ rõ số nào được dùng lại: 0 → 1 + 0 = 1 → 0 + 1 = 1.
- *Vì sao đúng:* gộp phần sau số hạng đầu.
- *Khác cách cộng thẳng:* mỗi lần lùi chỉ một phép cộng.
- *Giới hạn:* cần ván đã kết thúc.

**Cận của lợi tức (L01-3-08).**
- *Ý tưởng:* biết có tối đa bao nhiêu khoản và mỗi khoản lớn tới đâu thì chặn được độ lớn của tổng.
- *Trên ví dụ:* từ p, X chọn tối đa hai lần, mỗi khoản tối đa 1, nên |G₀| ≤ 2.
- *Phi ví dụ:* robot đi mãi, mỗi lần −0,1, tổng giảm mãi. Vì vậy lượt vô hạn cần định nghĩa lại lợi tức.
- Hai chỗ em không hiểu:
  - Robot ở L01-2-06 dừng sau 4 lệnh, sao ở đây lại đi mãi? Việc đã bỏ giới hạn lệnh **không rút ra được từ trang chiếu (L01-3-08)**.
  - Dòng thay số kết thúc bằng "≤ 5 · 1". Số 5 từ đâu ra thì **không rút ra được từ trang chiếu (L01-3-08)**; xem ý 3.

**Từ một ván tới nhiều diễn biến (L01-3-09).**
- Cùng nước X 4, tùy O chọn ô 1, ô 6 hay ô 9 mà G₀ bằng 1, 0 hoặc 0. Vì vậy cần nhiều diễn biến mới đánh giá được nước 4.
- Bảng ứng dụng:
  - DQN: tổng các mức đổi điểm bằng điểm cuối trừ điểm đầu.
  - TD-Gammon: lợi tức là 1 khi thắng.
  - Robot: 1 − 3·0,1 = 0,7. Số 3 em phải nhớ từ hình ở L01-2-06.

### 3. Các công thức chính

**Định nghĩa lợi tức (L01-3-05): G_t = R_{t+1} + (R_{t+2} + … + R_T), G_T = 0.**
- (1) R_{t+1} là khoản nhận ngay sau hành động ở mốc t.
- (2) là mọi khoản còn lại tới hết lượt.
- G_t là tổng của hai phần, dùng để chấm phần còn lại của lượt.
- G_T = 0 vì sau mốc cuối không còn chuyển nào.
- Thay số: G₀ = 0 + 1 = 1 (hình ở 3-05 và 3-06).
- Kể lại được đủ.

**Hệ thức truy hồi (L01-3-07): G_t = R_{t+1} + G_{t+1}, 0 ≤ t < T, G_T = 0.**
- G_{t+1} là kết quả đã tính ở mốc sau; dấu ngoặc dưới ở dòng thứ nhất cho thấy nó chính là phần đuôi của tổng.
- R_{t+1} là khoản cộng thêm khi lùi một mốc.
- G_T = 0 là điểm khởi đầu của phép tính.
- Bảng thay số đủ ba hàng.
- Kể lại được đủ.

**Cận (L01-3-08): |G_t| ≤ Σ|R_k| ≤ (T − t)R_max ≤ L·R_max.**
- Bất đẳng thức đầu: độ lớn của tổng không vượt tổng các độ lớn.
- Bất đẳng thức thứ hai: có T − t khoản, mỗi khoản không vượt R_max.
- Bất đẳng thức thứ ba: T − t ≤ L vì mọi lượt có T ≤ L.
- Dòng thay số |0 + 1| ≤ |0| + |1| ≤ 2·1 ≤ 5·1: em nối được 2·1 với (T − t)R_max, và 1 với "mỗi khoản tối đa 1". Nhưng 5·1 phải là L·R_max, tức L = 5, trong khi hình ghi "từ p: T ≤ 2" khiến em hiểu L = 2. Chỗ này **không rút ra được từ trang chiếu (L01-3-08)**.
- Ghi thêm: trong ví dụ chung, O đi trước (ở p, O có 3 quân, X có 2 quân), nên từ bàn trống X chọn nhiều nhất 4 lần chứ không phải 5.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| L01-3-03/3-04: tách định nghĩa lượt khỏi phần thưởng trễ | **Đã làm** | Lượt sang 3-03 (bấm 1), 3-04 chỉ còn phần thưởng trễ. Bảng phi ví dụ rút còn hai cột `Phi ví dụ / Thiếu`, có một dòng ví dụ chung. Đúng hướng, gọn. Còn thiếu: lượt chưa có phi ví dụ trên mặt trang. |
| L01-3-04: rút tiêu đề; nhãn "nước 4 góp phần" | **Đã làm tốt** | Tiêu đề một dòng, nói đúng điều hình cho thấy. Nhãn có chủ thể rõ. |
| L01-3-05: đưa điều kiện vào hộp xanh | **Đã làm tốt** | Hộp ghi "giữa ván thưởng 0, nên G₀ = R_T". Điều kiện và kết luận giờ đọc liền nhau. |
| L01-3-07: giữ hai mũi tên dùng lại kết quả | **Giữ nguyên** | Vẫn là hình tốt nhất của mạch. |
| L01-3-08: động cơ bằng hình, nhãn "mỗi khoản tối đa 1", dải robot, câu Lưu ý dẫn sang việc định nghĩa lại lợi tức, dòng thay số từng bước | **Đã làm, nhưng sinh lỗi mới** | Hình robot "kẹt ở mép … tổng giảm mãi" và câu "lượt vô hạn cần định nghĩa lại lợi tức" đúng như đề xuất, nối thẳng sang H1 ở L01-6-07. Dòng thay số đã tách được bất đẳng thức tam giác. Nhưng đuôi "≤ 5·1" là một con số không có đường tính và trái với ngoặc "từ p: T ≤ 2" (mục 1 dưới đây). |
| L01-3-09: robot "1 − 3·0,1"; DQN "mức đổi điểm"; chú thích dấu sao | **Đã làm phần lớn** | Đường tính robot rõ. Chú thích đổi thành "các nhánh minh họa", nhưng dấu sao vẫn chỉ gắn ở nhánh giữa, nên chữ số nhiều mà ký hiệu chỉ một nhánh. Chưa giảm mật độ bảng, cây vẫn nhỏ. |
| L01-3-04/3-09: thống nhất quảng cáo "một lượt, một lần hiện" | **Làm theo hướng khác, còn mâu thuẫn** | 3-09 đổi thành "nhiều lần ghé / tổng lần bấm". Phạm vi lượt giờ đã nói ra, nhưng lại lệch với phi ví dụ "biết ngay" ở 3-04 (nếu các lần ghé ảnh hưởng nhau thì có hậu quả muộn) và lệch với L01-6-08 (mỗi lượt một lựa chọn, các lượt độc lập). |
| Đưa ứng dụng có nguồn lên trước tính chất | Chưa làm | Theo khung GC-RL-23 ("tính chất hoặc liên hệ thực tế"), bảng ở 3-09 đặt sau tính chất vẫn hợp lệ với một mạch khái niệm. Tôi không trừ điểm vì chỗ này. |
| L01-3-01: nới khung "phần thưởng" | Chưa làm | Chữ vẫn chạm hai cạnh khung vàng, nhãn O_{t+1} sát mép khung. Chỉ là tinh chỉnh. |
| L01-3-06: kiểm tra thời điểm hiện lớp hình chứa đáp án | Chưa xác nhận được | `mach.md` vẫn không ghi lượt bấm của lớp hình thứ ba (G₂ = 0 và "R₁ + R₂ ≠ G₂"). |
| L01-3-10: hình bốn chuyển (tùy chọn) | Không làm | Chấp nhận được, đề đã đủ dữ kiện. |

Tóm lại, ba đề xuất ưu tiên cao về cấu trúc (tách lượt, hộp điều kiện ở 3-05, động cơ ở 3-08) đã được thực hiện tốt. Có hai điểm lùi: số 5 ở 3-08 và cách đặc tả quảng cáo ở 3-09.

---

## Những điểm cần sửa, theo ưu tiên

### 1. L01-3-08: số 5 không có đường tính, trái với ngoặc "T ≤ 2"

**Tiêu chí bị trừ:** Liên kết ví dụ–toán, Trực quan hóa.

Sinh viên đọc ngoặc "từ p: T ≤ 2" như giới hạn L của mọi lượt đang xét, rồi gặp "≤ 5·1". Nếu tác giả muốn L là giới hạn của mọi ván từ bàn trống, thì với ví dụ chung (O đi trước) X chọn nhiều nhất 4 lần, không phải 5. Như vậy số 5 hoặc là con số phải đoán, hoặc là sai.

**Đề xuất (giữ nguyên hai công thức hiển thị):**
- Đổi nhãn ngoặc thành **"từ p: T ≤ L = 2"**.
- Đổi dòng thay số thành |G₀| = |0 + 1| ≤ |0| + |1| ≤ 2·1, tức (T − t)R_max = L·R_max = 2 với ván thắng.
- Để sinh viên thấy bất đẳng thức cuối có thể chặt, đặt cạnh thẻ "T = 1" của hàng ván thua một nhãn xám ngắn **"T − t = 1 < L"**. Nhãn này dưới 5 âm tiết nên không tính vào số đếm.
- Nếu tác giả muốn giữ một L chung cho cả trò chơi, phải ghi nguồn gốc ngay trên hình, ví dụ "mọi ván, O đi trước: X chọn ≤ 4 lần, L = 4", và sửa 5 thành 4. Tôi khuyên dùng phương án L = 2 vì nó khớp với hình đã có.

### 2. L01-3-08: robot "đi mãi" chưa nói đã bỏ giới hạn 4 lệnh

**Tiêu chí bị trừ:** Hiểu trực quan khái niệm (phi ví dụ của lượt hữu hạn).

Ở L01-2-06 robot có "hết 4 lệnh: dừng". Sinh viên nhớ chi tiết này sẽ thấy hình "tổng giảm mãi" mâu thuẫn. Đề xuất đổi nhãn dưới robot thành **"không giới hạn lệnh"** (4 âm tiết), hoặc thêm nhãn đó dưới "kẹt ở mép". Như vậy phi ví dụ nói rõ đúng giả thiết bị bỏ là T ≤ L.

### 3. L01-3-04 và L01-3-09: thống nhất quảng cáo "một lần hiện"

**Tiêu chí bị trừ:** Hiểu trực quan khái niệm, Mạch dẫn dắt.

Hiện có ba cách đọc chồng nhau: 3-04 ("biết ngay"), 3-09 ("nhiều lần ghé, tổng lần bấm") và L01-6-08 ("mỗi lượt chọn… các lượt độc lập"). Đề xuất:
- 3-04: "Phi ví dụ: quảng cáo hiện một lần, biết ngay có bấm không."
- 3-09, hàng quảng cáo: `Quảng cáo, một lần hiện | bấm 1, khác 0 | bằng phần thưởng`. Hàng này còn cho một trường hợp T = 1, G₀ = R₁, đối lập với robot (nhiều khoản cùng cộng) và TD-Gammon (chỉ khoản cuối khác 0).
- Hàng TD-Gammon có cùng cấu trúc thưởng với ví dụ Tic-tac-toe và đã xuất hiện ở L01-2-11, L01-5-02. Nếu bỏ hàng này, bảng hạ xuống dưới trần 60 (hiện ước khoảng 60–66) và có chỗ phóng to cây diễn biến, là thành phần dẫn sang mạch 4. Nguồn "Sutton và Barto (2018), §16" vẫn giữ được cho DQN và các ứng dụng.

### 4. L01-3-03 và L01-3-04: lượt chưa có ví dụ và phi ví dụ ngay trên mặt trang

**Tiêu chí bị trừ:** Hiểu trực quan khái niệm.

Đề xuất không thêm chữ ở 3-03, vì trang có thể đã sát trần 40. Thay vào đó dùng hình ở 3-04, nơi đã có thẻ T = 2 và T = 1:
- Đặt dưới bàn q (hàng trên, mốc t = 1) một thẻ xám nét đứt **"chưa hết lượt"**.
- Hai thẻ T thành ví dụ, thẻ xám thành phi ví dụ, đúng ngay trang kế tiếp định nghĩa.
- Ở 3-03 có thể sửa "các chuyển từ đầu tới T" thành "từ đầu tới mốc kết thúc T" để T có nghĩa là một mốc thời gian, khớp với G_T = 0 về sau.

### 5. Thống nhất "mốc" và "bước" (L01-3-05, L01-3-07, L01-3-10)

**Tiêu chí bị trừ:** Liên kết ví dụ–toán.

Mặt trang đang dùng lẫn: "lợi tức từ **bước** t" (3-05), "đã nhận đến **mốc** 2" (3-06), "Mỗi **bước** một phép cộng" (3-07), "Trong các **bước** 0, 1, 2, 3" (3-10). Ở bài tập, sinh viên dễ hiểu "bước 1" là chuyển thứ nhất (mang R₁), tức lệch một chỉ số so với t = 1 (mang R₂ = −1). Đề xuất:
- 3-05: "Lợi tức (return) từ mốc t".
- 3-07: "Mỗi lần lùi một phép cộng; cần ván đã kết thúc". Cách viết này nói luôn sự khác biệt với việc cộng lại cả đoạn sau, chỉ thêm khoảng 1 âm tiết.
- 3-10: "Trong các mốc 0, 1, 2, 3, …".

### 6. Các tinh chỉnh nhỏ

- **L01-3-04 (Hiểu trực quan khái niệm):** "Phần thưởng trễ" là từ khóa của mạch nhưng không có nhãn "Định nghĩa." như phần thưởng, lượt và lợi tức. Thêm nhãn (+2 âm tiết) để khung định nghĩa → ví dụ → phi ví dụ đồng nhất.
- **L01-3-02 (Liên kết ví dụ–toán):** "độ lớn ≤ R_max" chưa nói độ lớn của cái gì, và R_max chỉ được dùng lại sau sáu trang. Đề xuất "Giả thiết: |R_{t+1}| ≤ R_max; cờ: R_max = 1." Trang này rất trống nên không lo về trần.
- **L01-3-06 (Mạch dẫn dắt):** gắn lớp hình thứ ba (G₂ = 0 và phi ví dụ "R₁ + R₂ ≠ G₂") vào **bấm 3**, cùng lượt với "Lời giải:", và ghi rõ trong `mach.md`. Nếu lớp này hiện ở bấm 2 hoặc sớm hơn thì câu hỏi bị lộ đáp án ngay trên hình.
- **L01-3-09 (Trực quan hóa):** gắn dấu sao cho cả hai nhánh mà X còn lựa chọn (O 1 → X 6 và O 6 → X 9 → O 1), hoặc bỏ dấu sao và đặt chú thích "các nhánh minh họa" ngay dưới điểm phân nhánh. Nhãn "O chọn" đang đè lên đường cong. Có thể ghi "Robot, từ ô 1" ở cột hệ thống để số 3 tự đọc được.
- **L01-3-01 (Trực quan hóa):** dịch khối môi trường sang phải chừng 40 px để khung vàng "phần thưởng" có lề, không thu nhỏ chữ.

---

## Mạch dẫn dắt và trình tự

**Các đoạn liền mạch:**
- L01-2-10 ("gộp phần thưởng để đánh giá cả ván") → 3-01 → 3-02 → 3-03: bài toán, định nghĩa, ví dụ và phi ví dụ.
- 3-04 → 3-05: hai số 0 giống nhau sinh ra nhu cầu về lợi tức. Đây vẫn là bước chuyển tốt nhất.
- 3-05 → 3-06 → 3-07: định nghĩa, kiểm tra phạm vi tổng, rồi dùng lại phần đuôi.
- **3-07 → 3-08 đã hết đột ngột:** "cần ván đã kết thúc" dẫn sang "lượt có độ dài bị chặn", và dải robot cho thấy vì sao phải chặn.
- 3-09 → L01-4-01: cây ba nhánh đặt ra nhu cầu về chính sách và kỳ vọng.

**Chỗ còn lệch:**
- Quảng cáo đổi vai giữa 3-04 và 3-09 (mục 3).
- Định nghĩa lượt nằm trên trang ví dụ của phần thưởng mà không có ví dụ đi kèm (mục 4).

Hai chỗ trên là lý do Mạch dẫn dắt chưa đạt 9.

---

## Từ khái niệm đến bài toán con

| Khái niệm hay hệ quả | Câu hỏi được mở | Trên mặt trang |
|---|---|---|
| Phần thưởng do bài toán quy định (3-03) | chọn thưởng thế nào cho đúng mục tiêu (mạch 6) | có, qua phi ví dụ "X tự cộng điểm" |
| Phần thưởng trễ (3-04) | gán công cho nước trước | có, qua mũi tên "nước 4 góp phần" |
| Tính ngược "cần ván đã kết thúc" (3-07) | đánh giá khi ván chưa xong | có, qua Nhận xét |
| Cận, lượt vô hạn (3-08) | định nghĩa lại lợi tức (H1) | có, qua Lưu ý và hình robot |
| Nhiều diễn biến (3-09) | chính sách và kỳ vọng của lợi tức | có, qua Kết luận và cây |

Mỗi khái niệm đều mở ra một câu hỏi mà phần sau giải quyết, và không có chỗ nào phải nêu tên bài sau.

---

## Mật độ (ước lượng, cần chạy lại `deck_lint.py`)

- **L01-3-03** (không hình, trần 40): khoảng 40–43 âm tiết sau khi thêm định nghĩa lượt. Không nên thêm chữ ở đây. Ví dụ của lượt nên đặt ở hình 3-04 như mục 4.
- **L01-3-08** (có hình, trần 30): khoảng 36–42 âm tiết nếu tính đủ các nhãn hình dài hơn 5 âm tiết ("X chọn tối đa hai lần", "X 4, O 1, X 6"). Nếu lint báo vượt trần, có thể rút "X chọn tối đa hai lần" thành nhãn "≤ 2 lần chọn"… nhưng như vậy là thay chữ bằng ký hiệu, trái luật. Cách đúng luật là bỏ dòng "Giả thiết" ở 3-08, vì hai giả thiết đã ghi ngay trong tiêu đề ("độ dài lượt bị chặn") và trong hình ("mỗi khoản tối đa 1"), rồi giữ T ≤ L dưới dạng nhãn ngoặc như mục 1.
- **L01-3-09** (So sánh, trần 60): khoảng 60–66 âm tiết. Bỏ hàng TD-Gammon như mục 3 sẽ đưa trang về dưới trần.

---

## Câu hỏi cho tác giả

- Danh sách nhãn được phép có "Ví dụ." (dấu chấm) nhưng không có "Ví dụ:" hay "Phi ví dụ:". Mạch này dùng "Ví dụ:" ở 3-03 và "Phi ví dụ:" ở 3-04, các mạch khác cũng dùng như vậy. Nếu đây là quy ước đã duyệt cho toàn học phần thì không trừ điểm. Tôi không tính điểm này.
- Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Mọi đề xuất ở trên giữ nguyên 11 trang và không thêm ví dụ tính tay.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: ý đồ kể lại được trọn từ 3-01, 3-04 và kết luận ở 3-09, nhưng mục Kể lại còn chỗ không rút ra được (3-08, 3-09) nên chưa đủ điều kiện lên 9. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: phần thưởng, lợi tức và tính ngược đều có định nghĩa, ví dụ, phi ví dụ kèm lý do; lượt còn thiếu phi ví dụ, còn phi ví dụ quảng cáo và robot "đi mãi" phải đoán phạm vi. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: đã tách lượt khỏi phần thưởng trễ và nối 3-07 → 3-08, còn quảng cáo đổi vai giữa 3-04 và 3-09 và định nghĩa lượt chưa có ví dụ đi kèm. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình ở 3-04 → 3-08 mang ý chính và hộp ở 3-05 đã đủ điều kiện, còn ngoặc "T ≤ 2" trái dòng thay số ở 3-08 và cây ở 3-09 nhỏ, dấu sao chưa nhất quán. |
| Liên kết ví dụ–toán | 8 | Mốc 8: G_t và hệ thức truy hồi được thay số đủ, nhưng số 5 ở 3-08 không có đường tính (trái "từ p: T ≤ 2"), cộng thêm chỗ dùng lẫn "bước" và "mốc". |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: truy hồi, cận và G₀ = R_T đều có trực giác trên ví dụ và dòng chứng minh hoặc điều kiện; chỉ cần sửa dòng thay số của cận để khớp hình. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi khái niệm mở một câu hỏi nêu ngay trên trang (gán công, đánh giá khi ván chưa xong, định nghĩa lại lợi tức, chính sách và kỳ vọng). |
