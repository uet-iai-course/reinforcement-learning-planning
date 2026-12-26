# Nhận xét của Claude CLI (thay Codex): mạch 6 "Giả thuyết phần thưởng và các phần của học phần", Bài 01 (2026-12-27)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `ea55c5a` cộng thay đổi chưa commit; 14 trang (L01-6-00, L01-6-01, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-6-11, L01-6-12, L01-6-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach6-2026-12-27-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng -0,07).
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

Tôi đã đọc 14 ảnh trong `trang/`, đối chiếu với `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Tôi kiểm tra lại toàn bộ diễn biến của bốn nước ở $p'$ dưới giả thiết "X, O chọn đều sau nước đầu" và các câu của bài tập $p''$. Mọi bộ số $(P_w,P_d,P_l)$, hai cột lợi tức kỳ vọng, trung điểm $(1/4,\,5/12)$ và lời giải $p''$ đều đúng. Báo cáo này không có lỗi tính toán nào.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở các mạch trước em đã biết cộng phần thưởng thành lợi tức và lấy kỳ vọng để được giá trị của một chính sách. Mạch này hỏi điều ngược lại: có phải mục tiêu nào cũng viết được thành "tìm chính sách làm lợi tức kỳ vọng lớn nhất" không. Phải hỏi vì cách cho thưởng quyết định nước được chọn (L01-6-03, L01-6-04), thưởng đặt sai thì tác tử khai thác kẽ hở (L01-6-05), và có mục tiêu mà đổi thưởng cũng không đủ (L01-6-06).

Mạch đi từ phát biểu giả thuyết, qua một ví dụ đổi mã hóa trên thế cờ $p'$, hai dạng thất bại, rồi tới bảy hệ quả khi giả thuyết dùng được. Mỗi hệ quả là một câu hỏi, ứng với một phần của học phần (L01-6-07 đến L01-6-09).

### 2. Các khái niệm (bài không có thuật toán)

**a. Giả thuyết phần thưởng (L01-6-01, L01-6-02)**
- *Định nghĩa.* Mọi mục tiêu đều có thể hiểu là chọn chính sách làm lớn nhất kỳ vọng của tổng phần thưởng trong một lượt.
- *Kiểm tra.* Cho thưởng ở mỗi chuyển, rồi cộng trong một lượt. Sau đó lấy trung bình trên các diễn biến và xem cách xếp chính sách có khớp mục tiêu không. Việc kiểm này phải làm riêng cho từng mục tiêu.
- *Ví dụ.* Mê cung: mỗi bước nhận $-1$, lợi tức là $-T$, nên đi nhanh thì lợi tức lớn. Nhặt lon: mỗi lon $+1$. Thắng nhiều: mã hóa $(1,0,0)$.
- *Phi ví dụ.* Có ở L01-6-05 và L01-6-06 (xem c, d).

**b. Mã hóa kết quả là một phần của bài toán (L01-6-03, L01-6-04)**
- *Ý tưởng.* Giữ nguyên cách chơi, chỉ đổi điểm khi thua: nước tốt nhất có thể đổi theo.
- *Các bước.*
  - Cố định nước đầu của X. Sau đó X và O đều chọn đều.
  - Đọc trên cây xác suất thắng, hòa, thua.
  - Nhân mỗi xác suất với điểm của kết quả đó rồi cộng lại.
  - So sánh bốn nước.
- *Kết quả.* Chỉ tính thắng thì chọn ô 6, nước liều. Tính thắng trừ thua thì chọn ô 4, nước chặn. Cả hai đều hợp lệ vì đó là hai mục tiêu khác nhau.
- *Chỗ hở.* Ở L01-6-03 em không biết $r_l$ là gì; phải sang tiêu đề cột ở L01-6-04 mới đoán ra $r_l$ là điểm khi thua. **Ý nghĩa của $r_l$ trên L01-6-03: không rút ra được từ trang chiếu L01-6-03.**

**c. Phần thưởng đặt sai và khai thác kẽ hở (L01-6-05)**
- *Định nghĩa.* Mục tiêu rõ nhưng chọn thưởng sai, nên điểm tăng mà kết quả kém.
- *Ví dụ.* Ở $p'$, mục tiêu là thắng trừ thua nhưng lại thưởng $(1,0,0)$: X chọn ô 6 và thua một nửa số ván. Đổi sang $(1,0,-1)$ thì X chọn ô 4, không thua ván nào. CoastRunners: thưởng theo điểm số nên tàu chạy vòng, bỏ đích.
- *Cách sửa.* Đổi thưởng, giữ trạng thái.
- *Chỗ vấp.* Nhãn "mục tiêu điểm hiện lại" làm em tưởng "mục tiêu" (thứ mạch đang bàn) hiện lại. Phải nhìn biểu tượng hồng tâm mới hiểu đó là các vật cho điểm.

**d. Mục tiêu mà giả thuyết gặp khó (L01-6-06)**
- *Định nghĩa.* Đổi thưởng vẫn chưa đủ.
- *Phụ thuộc lịch sử.* Thưởng chỉ thấy chuyển hiện tại, nên phải ghi lịch sử vào trạng thái. Em biết hình hai lịch sử (giữ hướng, đổi hướng) chỉ qua mô tả trong `mach.md`: ảnh trạng thái cuối chỉ còn đồ thị. **Người đọc bản tĩnh không thấy hình này.**
- *Ngưỡng va chạm.* Đọc được trên đồ thị:
  - ô 4 thỏa ngưỡng nhưng chỉ thắng 1/3;
  - ô 6 thắng 1/2 nhưng vượt ngưỡng;
  - chọn đều 4 và 6 cho điểm (1/4, 5/12), nằm đúng ngưỡng và thắng nhiều hơn ô 4.

  Câu dưới bảng: "kỳ vọng của cách trộn nằm giữa hai kỳ vọng". **Từ đó suy ra "không phần thưởng nào xếp cách trộn đứng đầu": không rút ra được từ trang chiếu L01-6-06.** Em phải tự ghép hai bước: mục tiêu xếp trộn > ô 4 > ô 6, mà "nằm giữa" thì không thể hơn cả hai.
- *An toàn trước.* **Vì sao tăng mức phạt thật lớn vẫn không giữ được ưu tiên an toàn: không rút ra được từ trang chiếu L01-6-06.** Cụm "đổi rủi ro lấy thời gian" chỉ nêu hiện tượng.
- *Ký hiệu chưa giải thích.* Cột "Cách vượt" có ô tô vàng và ô in nghiêng mà không có chú giải.

**e. Bảy hệ quả và bảy phần (L01-6-07, L01-6-09)**
- Em kể lại được bảy câu hỏi:
  - H1: lượt có thể vô hạn thì định nghĩa lại lợi tức thế nào (nối với "Lưu ý" ở L01-3-08);
  - H2: biết mô hình thì lập kế hoạch;
  - H3: không có mô hình thì học từ tương tác, gồm gán công (vì thưởng trễ) và thăm dò, khai thác (vì chỉ chấm nước đã chọn);
  - H4: quá nhiều trạng thái;
  - H5: chỉnh trực tiếp chính sách;
  - H6: học mô hình rồi lập kế hoạch;
  - H7: đối thủ học, hoặc mục tiêu khó viết thành số.
- Màu nền cho em phân biệt nhóm dùng mô hình, nhóm không dùng mô hình và nhóm dùng cho cả hai.
- **Mâu thuẫn giữa hai trang.** L01-6-07 ghi "$R_1+\dots+R_T$: H1, H3; $\mathbb E_\pi$: H2, H4, H6; $\max_\pi$: H5". Còn L01-6-09 xếp H3 vào nhóm $\mathbb E_\pi$ và H4 vào nhóm $\max_\pi$. **H3 và H4 sinh ra từ thành phần nào của công thức: không rút ra được từ trang chiếu L01-6-07, L01-6-09.**
- **Vì sao "$\mathbb E_\pi[G_0]$ đổi theo $\pi$" dẫn tới chỉnh trực tiếp chính sách: không rút ra được từ trang chiếu L01-6-07.** Kỳ vọng nào cũng đổi theo $\pi$, nên đây chưa phải là một lý do.

**f. Bài toán chọn lặp lại một bước, multi-armed bandit (L01-6-08)**
- *Định nghĩa.* Mỗi lượt chọn một lần, trong cùng tập hành động và cùng tình huống. Mỗi hành động có phân phối thưởng cố định nhưng chưa biết.
- *Ví dụ.* Quảng cáo A, B, C, không dùng hồ sơ người xem. Nhấp được 1, không nhấp được 0, nên giá trị là xác suất nhấp.
- *Phi ví dụ.* InstructGPT, vì câu lệnh thay đổi, tức tình huống thay đổi.
- *Tính chất.* Thưởng đến ngay nên không cần gán công (đối chiếu với dải ván cờ có mũi tên "nước nào góp phần?"). Nhưng chưa biết quảng cáo nào tốt nên vẫn phải thăm dò.
- *Phân loại.* Là trường hợp đơn giản nhất của H3.
- Em kể lại trọn vẹn trang này.

### 3. Các công thức chính

**L01-6-01.** $\max_\pi \mathbb E_\pi[R_1+\dots+R_T]=\max_\pi\mathbb E_\pi[G_0]$. Bốn ngoặc đánh số theo thứ tự tính: (1) thưởng của một chuyển, (2) cộng thành lợi tức của lượt, (3) lấy trung bình trên các diễn biến, (4) chọn chính sách có trung bình lớn nhất. Đủ.

**L01-6-03.** $\mathbb E_\pi[G_0\mid a]=1\cdot P_w+0\cdot P_d+r_lP_l$.
- $P_w,P_d,P_l$ được giải nghĩa ngay trên trang.
- Hệ số 1 và 0 em đoán là điểm thắng và điểm hòa, nhờ cách ghi $(1,0,0)$ đã quen từ L01-4-08.
- **$r_l$ không có nghĩa trên trang này** (xem 2b).

Hai dòng $P_w=\tfrac13+\tfrac13\cdot\tfrac12$ và $P_l=\tfrac13+\tfrac13\cdot\tfrac12$ có ngoặc ghi O 8, O 9, O 4. Các đường tô màu trên cây khớp từng số hạng, nên em đọc được trọn vẹn.

**L01-6-04.**
- $P_w(4)$ có ngoặc ghi "O 8, X 6", "O 9, X 6": hệ số 1/2 là xác suất X chọn đúng ô 6. Đủ.
- Dòng $\tfrac12+0\cdot\tfrac12=\tfrac12$, $\tfrac12-\tfrac12=0$ không ghi là của nước nào. Em phải dò bảng mới thấy đó là hàng ô 6 dưới hai mã hóa. Đây là một chỗ phải đoán.
- Hàng 8 và 9 chỉ có kết quả. Điều này chấp nhận được theo luật một ví dụ.

**L01-6-06 (đồ thị).** Trục ngang là xác suất thua, trục dọc là xác suất thắng. Ô 4 ở (0, 1/3), ô 6 ở (1/2, 1/2), trung điểm ở (1/4, 5/12). Em tự tính được trung điểm bằng cách lấy trung bình từng tọa độ. **Trên trang chưa có dòng thay số nào cho "kỳ vọng của cách trộn"**, chẳng hạn $\tfrac12\cdot\tfrac13+\tfrac12\cdot\tfrac12=\tfrac5{12}$ với $(1,0,0)$, hay $\tfrac16$ với $(1,0,-1)$.

**L01-6-08.** Thưởng nhấp 1, không nhấp 0, nên giá trị là xác suất nhấp. Đủ.

**L01-6-12, L01-6-13.** $\mathcal A(p'')=\{2,6,8\}$. Ô 5 đã có quân. X đánh ô 6 thì $R=1$ và hết ván; giá trị của trạng thái kết thúc là 0. Dù đổi sang $(1,0,-1)$, X 6 vẫn thắng ngay. Đủ.

---

## Đối chiếu các đề xuất lần trước

| # | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| 1 | Hoàn thành phản ví dụ chính sách trộn (L01-6-06) | Một phần, tiến rõ | Đã có câu "Kỳ vọng của cách trộn nằm giữa hai kỳ vọng" và "không quá ngưỡng" (sửa từ "dưới ngưỡng"). Đồ thị nay nằm ở ảnh cuối. Còn thiếu: bước kết luận "nên không thưởng nào xếp trộn đứng đầu", dòng thay số kỳ vọng, và trang riêng. |
| 2 | Thống nhất "thắng trừ thua" (L01-6-03 đến L01-6-05) | Đã làm, tốt | Giữ nguyên. |
| 3 | Sơ đồ hệ quả xuất phát từ giả thuyết (L01-6-07, L01-6-09) | Một phần, có lỗi mới | Đã thêm câu dẫn "Khi biểu diễn được mục tiêu…". L01-6-09 có hai mũi tên riêng cho H3 và bốn cụm có tiêu đề. H4 đổi thành "giá trị thế chưa gặp". Nhưng dòng ánh xạ mới ở L01-6-07 **mâu thuẫn** với cách xếp cụm ở L01-6-09 (H3, H4). Hai sơ đồ vẫn lặp gần như toàn bộ. |
| 4 | Giữ cố định cách chơi; ghi X 6 vào ngoặc (L01-6-03, L01-6-04) | Đã làm phần lớn | Ngoặc "O 8, X 6", "O 9, X 6" rất tốt. Câu "Giữ cách chơi: chỉ tính thắng, hay thắng trừ thua" còn khó đọc và không nối với $r_l$. Chưa có mũi tên từ tiêu đề cột tới giá trị lớn nhất; hiện dùng 1/3 tô xanh đậm và 1/2 tô đen đậm, chưa có chú giải. |
| 5 | Bandit (L01-6-08) | Trực quan giữ tốt; tinh chỉnh chưa làm | Tiêu đề vẫn dài hai dòng. "Độc lập giữa các lượt" vẫn ở định nghĩa. Chưa có tên tiếng Anh của gán công và thăm dò, khai thác. |
| 6 | Thứ tự ngoặc, câu "Phần thưởng là một số" (L01-6-01) | Đã làm, tốt | (1) đến (4) theo thứ tự tính. |
| 7 | Lý do cho câu (c) (L01-6-10) | Chưa làm | Vẫn chỉ ghi "H4, phần IV." |
| 8 | Hình lời giải $p''$ (L01-6-13) | Đã làm (từ vòng trước) | Tốt. |
| 9 | Bố trí lại L01-6-05 đến L01-6-09 | Chưa làm | Vòng sơ đồ, bandit, sơ đồ vẫn giữ. L01-6-06 vẫn mang bốn ý. |
| 7b | Câu (b) của L01-6-11 | Chưa làm | Vẫn là "Có cách tốt hơn để giải bài toán không?" |

---

## Những điểm cần sửa, theo mức ưu tiên

### 1. Mâu thuẫn ánh xạ công thức → hệ quả giữa L01-6-07 và L01-6-09
*Tiêu chí: Từ lý thuyết đến thuật toán, Mạch dẫn dắt.*

L01-6-07 nối H3 với $R_1+\dots+R_T$ và H4 với $\mathbb E_\pi$. L01-6-09 đặt H3 trong cụm "nguồn thông tin, $\mathbb E_\pi$" và H4 trong cụm "biểu diễn, tối ưu, $\max_\pi$". Sinh viên muốn nhớ "mỗi hệ quả sinh ra từ đâu" sẽ gặp hai đáp án khác nhau. Đây là lỗi duy nhất của bản này có thể làm sinh viên hiểu sai.

Cách sửa: chọn một ánh xạ và dùng ở cả hai nơi. Tôi đề xuất ánh xạ đúng bản chất nhất, vẽ ngay trong sơ đồ:
- **$R_1+\dots+R_T$** → H1 (lượt dài bao lâu). Đồng thời một mũi tên mảnh từ nhãn này tới ô con "thưởng trễ" của H3, vì gán công sinh ra từ tổng qua nhiều chuyển.
- **$\mathbb E_\pi$** → H2, H6, và ô con "chỉ chấm nước chọn" của H3: muốn tính kỳ vọng cần biết phản hồi của mọi hành động, mà chỉ quan sát được hành động đã chọn. Thêm H4: kỳ vọng phải lưu cho từng trạng thái, mà trạng thái quá nhiều.
- **$\max_\pi$** → H5.

Như vậy cụm 3 nên ghi "biểu diễn ($\mathbb E_\pi$), tối ưu ($\max_\pi$)", hoặc tách nhãn ký hiệu cho từng hàng. Cách này khớp đúng ý đã làm tốt ở L01-6-08: thưởng đến ngay mà vẫn phải thăm dò. Nếu gộp hai sơ đồ (điểm 4) thì bỏ hẳn dòng chữ ánh xạ ở L01-6-07, đưa ký hiệu vào tiêu đề cụm như L01-6-09 đang làm.

### 2. Phản ví dụ trộn: thiếu bước kết luận, thiếu dòng thay số; L01-6-06 quá tải
*Tiêu chí: Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán, Hiểu trực quan thuật toán, Trực quan hóa.*

Câu "nằm giữa" là bổ đề, nhưng điều cần chứng minh nằm ở hai bước sau. Mục tiêu có ràng buộc xếp *trộn > ô 4 > ô 6*, vì ô 6 vượt ngưỡng. Kỳ vọng lợi tức của trộn thì luôn nằm giữa ô 4 và ô 6 với *mọi* mã hóa, nên không thể hơn cả hai. Trên trang chưa có câu nào nói điều đó. Ngoài ra L01-6-06 đang mang bốn ý: lịch sử, an toàn trước, ràng buộc, phép trộn. Như vậy vượt "≤ 1 phần tử mới", và trang đã sát trần 60 âm tiết. Hình hai lịch sử bị đồ thị che ở trạng thái cuối.

Cách sửa (trang mới lấy từ việc gộp L01-6-07 với L01-6-09, xem điểm 4): đặt một trang riêng ngay sau L01-6-06, tiêu đề **"Ý tưởng chứng minh: trộn ô 4 và ô 6 ở $p'$"**. Loại trang này có trần 40 khi có hình.
- **Giả thiết:** như trang ví dụ $p'$. Mục tiêu: thắng nhiều nhất, xác suất thua không quá 1/4.
- **Hình** (giữ đồ thị hiện có, hiện dần):
  1. Hai điểm ô 4 (0, 1/3) và ô 6 (1/2, 1/2).
  2. Đường ngưỡng 1/4 nét đứt lục, miền "thỏa" tô lục nhạt, ô 6 có dấu ✗.
  3. Đoạn nối hai điểm và trung điểm vàng (1/4, 5/12), nhãn "½ ô 4 + ½ ô 6", hai đường chiếu xuống 1/4 và sang 5/12.
  4. **Lớp mới bên dưới:** hai trục số nằm ngang, mỗi trục một mã hóa. Trục "$r_l=0$" có ô 4 ở 1/3, ô 6 ở 1/2, trộn ở 5/12. Trục "$r_l=-1$" có ô 4 ở 1/3, ô 6 ở 0, trộn ở 1/6. Trên cả hai trục, chấm "trộn" luôn nằm giữa hai đầu. Nhãn: "với mọi mã hóa".
- **Công thức hiển thị 1:** $P_l=\tfrac12\cdot0+\tfrac12\cdot\tfrac12=\tfrac14,\quad P_w=\tfrac12\cdot\tfrac13+\tfrac12\cdot\tfrac12=\tfrac5{12}$.
- **Công thức hiển thị 2:** $\mathbb E_{\text{trộn}}[G_0]=\tfrac12\,\mathbb E_{4}[G_0]+\tfrac12\,\mathbb E_{6}[G_0]$.
- **Kết luận:** mục tiêu xếp trộn trên cả hai; lợi tức kỳ vọng không xếp được như vậy.

Sau đó L01-6-06 chỉ còn bảng ba hàng cùng hình hai lịch sử ở trạng thái cuối. Hàng ngưỡng ghi "Vì sao: trộn được ưu tiên (trang sau)", hoặc ngắn hơn "trộn được ưu tiên".

### 3. Hàng "an toàn trước" không có lý do (L01-6-06)
*Tiêu chí: Cân bằng trực giác–chứng minh, Hiểu trực quan thuật toán.*

"Đổi rủi ro lấy thời gian" mới nêu hiện tượng. Sinh viên sẽ hỏi ngay: phạt va chạm thật nặng thì sao. Lý do cốt lõi là: với mọi mức phạt hữu hạn, luôn có một mức rủi ro tăng đủ nhỏ được thời gian bù lại, nên thứ tự "an toàn trước hết" bị phá. Đề xuất thay ô "Vì sao" bằng **"mọi mức phạt hữu hạn đều bị bù"**. Rút "Đổi thưởng vẫn chưa đủ" nếu cần chỗ, vì tiêu đề và trang trước đã nói ý này. Thêm một dòng chú giải cho ký hiệu ở cột "Cách vượt", chẳng hạn ô vàng nghĩa là "vẫn là thưởng, sửa trạng thái" và chữ nghiêng nghĩa là "ra ngoài một thưởng vô hướng"; hoặc bỏ chữ nghiêng cho đồng nhất.

### 4. Hai sơ đồ hệ quả lặp lại; vòng L01-6-07 → L01-6-08 → L01-6-09
*Tiêu chí: Mạch dẫn dắt, Trực quan hóa.*

L01-6-09 gần như là L01-6-07 cộng thêm khung cụm và cột "phần". Đề xuất gộp thành một trang:
- Tiêu đề mang luôn câu dẫn, vì tiêu đề không tính âm tiết: **"Khi biểu diễn được mục tiêu: hệ quả và bảy phần"**.
- Lượt 1–4 hiện từng cụm (theo ánh xạ đã sửa ở điểm 1). Lượt 5 hiện cột "phần".

Bandit đặt ngay sau trang gộp, như một trang "phóng to H3". Trang giải phóng dùng cho điểm 2. Tổng số trang của mạch vẫn là 14, của bài vẫn là 72.

Trong ô của sơ đồ:
- H4: "giá trị **trạng thái** chưa gặp" thay cho "thế", cho khớp với "quá nhiều trạng thái" ở ô "vì".
- H5: ô "vì" hiện không phải là lý do. Đề xuất **"quá nhiều hành động để so"**, song song với "quá nhiều trạng thái" của H4. Sinh viên sẽ thấy ngay vì sao chọn qua giá trị gặp khó và phải chỉnh trực tiếp chính sách.
- Tiêu đề cột "H" đổi thành "hệ quả".

### 5. $r_l$ chưa có nghĩa ở L01-6-03; dòng thay số không có nhãn ở L01-6-04
*Tiêu chí: Liên kết ví dụ–toán.*

- **L01-6-03:** gắn ngoặc dưới các hệ số trong công thức hiển thị (không tốn âm tiết, không thêm ký hiệu nội dòng): $\underbrace{1}_{\text{thắng}}\cdot P_w+\underbrace{0}_{\text{hòa}}\cdot P_d+\underbrace{r_l}_{\text{thua}}\cdot P_l$. Thay câu đầu bằng **"Giữ cách chơi, chỉ đổi thưởng khi thua."** (ngắn hơn hai âm tiết, nối thẳng vào $r_l$).
- **L01-6-04:** gắn ngoặc cho dòng thứ hai: $\underbrace{\tfrac12+0\cdot\tfrac12}_{\text{ô 6},\ r_l=0}=\tfrac12,\quad \underbrace{\tfrac12-\tfrac12}_{\text{ô 6},\ r_l=-1}=0$. Ở lượt bấm 5, tô viền ô 1/2 bằng màu của tiêu đề cột "chỉ tính thắng", tô viền ô 1/3 bằng màu của cột "thắng trừ thua". Như vậy thay cho hai kiểu chữ đậm khác màu chưa có chú giải.

### 6. Thuật ngữ trùng nghĩa ở L01-6-05
*Tiêu chí: Hiểu trực quan thuật toán.*

"Mục tiêu điểm hiện lại" dùng "mục tiêu" theo nghĩa vật cần bắn, đúng lúc cả mạch dùng "mục tiêu" theo nghĩa thuật ngữ. Đổi thành **"vật ghi điểm hiện lại"**.

### 7. Tinh chỉnh L01-6-08
*Tiêu chí: Hiểu trực quan thuật toán, nhẹ.*

- Rút tiêu đề còn **"Bài toán chọn lặp lại một bước (multi-armed bandit)"**. Đặt ô cam "H3" nhỏ cạnh hình để giữ liên hệ với sơ đồ.
- Bỏ "độc lập giữa các lượt" khỏi dòng định nghĩa, vì nhãn hình "các lượt độc lập" đã có. Dòng định nghĩa thứ hai còn "Mỗi hành động: phân phối thưởng cố định, chưa biết."
- Thêm tên tiếng Anh ở lần giới thiệu chính thức: gán công (credit assignment), thăm dò (exploration), khai thác (exploitation). Đặt trong nhãn hình, dùng chỗ tiết kiệm được từ ý trên.
- Ước tính trang đã quanh hoặc trên trần 30 (trang có hình) khi tính cả nhãn dài "thử quảng cáo khác ↔ dùng quảng cáo tốt". Nên chạy `deck_lint.py` để xác nhận.

### 8. Câu hỏi và bài tập (L01-6-10, L01-6-11, L01-6-13)
*Tiêu chí: Từ lý thuyết đến thuật toán.*

- L01-6-10 (c): **"(c) H4, phần IV: quá nhiều trạng thái, mạng ước lượng giá trị."** Đây là đúng phần "giải thích" mà hộp câu hỏi đòi.
- L01-6-11 (b): thay bằng **"Nếu biết cách O chọn, X làm gì khác?"** để đối chiếu H2 với H3, H6.
- L01-6-13 (c): bản chữ chỉ nói "giá trị 0", còn phần thưởng 1 chỉ nằm ở nhãn hình. Đề xuất "(c) $R=1$, hết ván; giá trị trạng thái kết thúc 0", cho câu trả lời trả đủ ba ý câu hỏi nêu.

---

## Mạch dẫn dắt

**Những đoạn đã liền:**
- L01-6-01 → L01-6-02 → L01-6-03 → L01-6-04: phát biểu, kiểm tra, ví dụ hai mã hóa.
- L01-6-04 → L01-6-05: "Cả hai hợp lệ: hai mục tiêu", rồi cố định một mục tiêu để thấy thưởng sai.
- L01-6-05 → L01-6-06: "đổi thưởng, giữ trạng thái" đối lại "đổi thưởng vẫn chưa đủ".
- L01-6-06 → L01-6-07: câu dẫn mới đã sửa chỗ chuyển đột ngột nhất của vòng trước.
- L01-6-12 → L01-6-13: mã hóa không đổi lựa chọn khi có nước thắng ngay, đối lại $p'$.

**Những chỗ còn lệch:**
- L01-6-06 gánh bốn ý và chứa phản ví dụ chưa khép (điểm 2).
- L01-6-07 → L01-6-08 → L01-6-09: quay lại sơ đồ gần như cũ, kèm mâu thuẫn ánh xạ (điểm 1, 4).

**Bố trí đề xuất (giữ 14 trang):**

| Vị trí | Nội dung |
|---|---|
| L01-6-00 đến L01-6-05 | giữ nguyên |
| L01-6-06 | bảng gặp khó cùng hình hai lịch sử ở trạng thái cuối |
| L01-6-07 | trang mới "Ý tưởng chứng minh: trộn ô 4 và ô 6 ở $p'$" |
| L01-6-08 | sơ đồ gộp hệ quả và bảy phần |
| L01-6-09 | bandit |
| L01-6-10 đến L01-6-13 | giữ nguyên |

## Kiểm tra khung và luật

- **L01-6-00:** năm cụm từ khóa, đúng NT-RL-18.
- **Khung khái niệm của giả thuyết:**
  - định nghĩa: L01-6-01;
  - ví dụ: L01-6-02 đến L01-6-04;
  - phi ví dụ hai dạng: L01-6-05, L01-6-06;
  - liên hệ thực tế có nguồn: CoastRunners;
  - phân loại: đặt sai / gặp khó.
- **Khung của bandit:** đủ ở L01-6-08.
- **Câu hỏi, bài tập:** "Câu hỏi:" ở L01-6-10; bài tập không có lời giải ở L01-6-11; bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối (L01-6-12, L01-6-13).
- **Mật độ:** L01-6-06 sát trần 60; L01-6-08 có thể vượt trần 30. Tôi chưa chạy `deck_lint.py`, nên đây là ước tính, không phải kết luận vi phạm.
- **Không trừ điểm** vì bài không có thuật toán, mã giả, chạy tay hay trang cài đặt.

## Câu hỏi cho tác giả

1. Thế cờ $p'$ (và $p''$) là thế khác của cùng trò Tic-tac-toe, xuất hiện lần đầu ở mạch này. Tôi coi đây là một lần dùng lại ví dụ chung (TB25) và không trừ điểm. Tác giả có muốn thêm một nhãn hình ngắn trên L01-6-03 cho biết vì sao không dùng $p$ không, chẳng hạn "ở $p$, ô 9 thắng chắc: mọi mã hóa cùng chọn"? Nhãn này phải nằm trong trần 30 âm tiết của trang có hình, nên có thể phải thay chữ khác.
2. Ở L01-6-06, hình hai lịch sử và đồ thị trộn chiếm cùng một vị trí, nên ảnh trạng thái cuối chỉ còn đồ thị. Bản tĩnh (PDF hay ảnh in) có cần giữ cả hai hình không? Nếu có, phương án tách trang ở điểm 2 giải quyết luôn việc này.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: câu dẫn ở L01-6-07 đã khép chỗ chuyển sau L01-6-06, nhưng phần Kể lại còn hở ở hàng an toàn và ở bước kết luận của phản ví dụ trộn (L01-6-06). |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: mã hóa, đặt sai và bandit kể lại trọn vẹn được; "an toàn trước" thiếu lý do, H5 thiếu "vì", còn "mục tiêu điểm" ở L01-6-05 dễ đọc nhầm. |
| Mạch dẫn dắt | 8 | Mốc 8: chuỗi L01-6-01 đến L01-6-06 liền mạch, nhưng L01-6-06 quá tải và vòng L01-6-07 → L01-6-08 → L01-6-09 lặp sơ đồ, kèm ánh xạ không khớp. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: cây $p'$, đồ thị trộn, hai dải ở L01-6-08 và bàn lời giải $p''$ đều mang ý chính; hình hai lịch sử mất ở ảnh cuối, còn "kỳ vọng nằm giữa" mới chỉ viết bằng chữ, chưa vẽ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi số đúng và các ngoặc O 8, X 6 nối tốt với cây; $r_l$ chưa có nghĩa ở L01-6-03, dòng thay số ô 6 ở L01-6-04 thiếu nhãn, kỳ vọng của cách trộn chưa có dòng thay số. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: đổi mã hóa có cả trực giác và phép tính, phản ví dụ trộn đã có bổ đề "nằm giữa"; nhưng hàng an toàn chưa có lý do nào và bước kết luận của phản ví dụ còn thiếu. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: bảy hệ quả đều dẫn tới một phần, H3 có hai nguồn và L01-6-08 minh họa tốt; nhưng L01-6-07 và L01-6-09 gán H3, H4 cho hai thành phần khác nhau của công thức, H5 chưa có lý do. |
