# Nhận xét của Codex: mạch 6 "Giả thuyết phần thưởng và các phần của học phần", Bài 01 (2026-12-27)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `ea55c5a` cộng thay đổi chưa commit; 14 trang (L01-6-00, L01-6-01, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-6-11, L01-6-12, L01-6-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach6-2026-12-26-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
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

Ở các mạch trước, em đã biết tính lợi tức và đánh giá một chính sách. Nhưng nếu người thiết kế chọn phần thưởng không đúng với điều mình muốn, tác tử có thể chơi rất giỏi theo cách tính điểm mà vẫn làm sai việc được giao.

Mạch này đi từ giả thuyết có thể biểu diễn mục tiêu bằng phần thưởng, qua việc kiểm tra giả thuyết trên cùng một thế cờ và các trường hợp giả thuyết gặp khó, tới những bài toán cần giải trong bảy phần của học phần.

### 2. Các khái niệm và cách vận dụng

Mạch này không giới thiệu thuật toán. Em kể lại cách sử dụng từng khái niệm để phân tích một bài toán.

#### a. Giả thuyết phần thưởng — L01-6-01, L01-6-02

**Ý tưởng.** Có thể diễn đạt mục tiêu của tác tử bằng cách tìm chính sách có tổng phần thưởng trung bình lớn nhất.

Để kiểm tra một cách thưởng, em làm như sau.

- Xác định kết quả mình mong muốn.
- Quy định phần thưởng cho từng chuyển.
- Cộng phần thưởng trong mỗi lượt, rồi lấy trung bình theo các diễn biến có thể xảy ra.
- So sánh các chính sách và kiểm tra xem thứ tự thu được có đúng với mục tiêu ban đầu không.

Ví dụ, muốn thoát mê cung nhanh thì phạt một điểm mỗi bước. Đi càng ít bước, tổng phần thưởng càng lớn. Muốn nhặt nhiều lon thì thưởng một điểm mỗi lon.

Một phi ví dụ là muốn phân biệt giữ hướng với đổi hướng nhưng trạng thái chỉ chứa vị trí hiện tại. Hai chuyển giống nhau có thể cần được đánh giá khác nhau.

Điểm mới so với mạch 4 là em dùng giá trị để so sánh các chính sách và còn phải kiểm tra xem cách so sánh đó có phản ánh mục tiêu không.

#### b. Mã hóa kết quả là một phần của bài toán — L01-6-03, L01-6-04

**Ý tưởng.** Cùng một trò chơi, thay đổi điểm dành cho các kết quả có thể làm thay đổi nước tốt nhất.

Em thực hiện như sau.

- Nhìn bàn cờ ban đầu, nhận ra X có bốn ô để chọn và O đang dọa thắng ở ô 4.
- Cố định một nước đầu của X. Sau đó X và O đều chọn ngẫu nhiên đều trong các ô trống.
- Liệt kê các diễn biến, chia thành thắng, hòa và thua.
- Chấm điểm các kết quả theo hai cách khác nhau.
- So sánh điểm trung bình của bốn nước trong từng cách chấm.

Nếu chỉ quan tâm đến số ván thắng, em chọn ô 6. Nếu muốn số ván thắng trừ số ván thua lớn nhất, em chọn ô 4.

Hai lựa chọn đều có thể đúng vì chúng phục vụ hai mục tiêu khác nhau.

Ở mạch 4, em đã tính kỳ vọng khi X ưu tiên nước thắng nếu có. Lần này X chọn đều sau nước đầu. Vì sao phải chọn cách chơi tiếp này để minh họa việc đổi điểm, em **không rút ra được từ trang chiếu L01-6-03**.

#### c. Phần thưởng đặt sai và khai thác kẽ hở — L01-6-05

**Ý tưởng.** Khi cách chấm điểm không phù hợp với mục tiêu đã xác định, tác tử có thể đạt điểm cao bằng cách làm điều không mong muốn.

Ở thế cờ vừa xét, nếu mục tiêu là thắng trừ thua mà chỉ thưởng cho thắng, X chọn ô 6 và có thể thua một nửa số ván. Sửa cách chấm để trừ điểm khi thua thì X chọn ô 4.

Trong CoastRunners, các mục tiêu tính điểm xuất hiện lại. Tác tử chạy vòng để liên tục lấy điểm và bỏ đích.

Em phân biệt được hai trường hợp.

- Chọn ô 6 khi mục tiêu chỉ là thắng nhiều nhất là một lựa chọn phù hợp.
- Chọn ô 6 vì chỉ thưởng thắng trong khi mục tiêu là thắng trừ thua là hậu quả của phần thưởng đặt sai.

Cách sửa trong ví dụ cờ là giữ nguyên trạng thái và thay phần thưởng.

#### d. Những mục tiêu mà giả thuyết gặp khó — L01-6-06

**Ý tưởng.** Có trường hợp thay đổi phần thưởng trên các chuyển hiện tại vẫn chưa đủ để biểu diễn mục tiêu.

Em hiểu rõ nhất trường hợp phụ thuộc lịch sử.

Hai lần robot cùng ở ô giữa và cùng đi sang phải. Một lần robot vừa đi sang phải, lần kia vừa đi sang trái. Chuyển hiện tại giống nhau nhưng một lần là giữ hướng, một lần là đổi hướng. Ghi thêm hướng trước vào trạng thái sẽ giúp phân biệt.

Trong trường hợp có giới hạn xác suất thua, theo hình được mô tả trong tệp mặt trang, em thấy có thể chọn ngẫu nhiên giữa ô 4 và ô 6 để vừa thỏa giới hạn vừa thắng nhiều hơn việc luôn chọn ô 4.

Tuy nhiên, em còn thiếu hai mắt xích.

- Vì sao tăng mức phạt thật lớn vẫn có thể không biểu diễn được ưu tiên an toàn tuyệt đối — **không rút ra được từ trang chiếu L01-6-06**.
- Vì sao việc trộn hai cách chọn nước lại chứng minh rằng không thể dùng một phần thưởng cố định để xếp đúng các chính sách — **không rút ra được từ trang chiếu L01-6-06**.

Em phân biệt được về mặt ý tưởng rằng phần thưởng đặt sai có thể sửa bằng cách đổi thưởng, còn trường hợp này có thể phải thay cách mô tả bài toán.

#### e. Bảy hệ quả và bảy phần của học phần — L01-6-07, L01-6-09

Từ sơ đồ, em kể lại được các câu hỏi sau.

- **H1 → I. Mô hình hóa bài toán.** Nếu lượt có thể kéo dài vô hạn, phải định nghĩa lợi tức và chính sách tối ưu thế nào?
- **H2 → II. Lập kế hoạch, biết mô hình.** Khi đã biết môi trường phản hồi ra sao, làm thế nào để tính trước cách chọn hành động?
- **H3 → III. Phi mô hình, dạng bảng.** Khi chưa có mô hình, làm thế nào để học từ những hành động đã thử, biết hành động nào góp phần vào kết quả và quyết định có nên thử hành động khác?
- **H4 → IV. Xấp xỉ hàm.** Khi có quá nhiều trạng thái để lưu riêng từng giá trị, làm thế nào để ước lượng giá trị ở trạng thái mới?
- **H5 → V. Gradient chính sách.** Làm thế nào để điều chỉnh trực tiếp chính sách nhằm tăng lợi tức kỳ vọng?
- **H6 → VI. Mô hình học được.** Có thể học cách môi trường phản hồi rồi dùng dự báo đó để lập kế hoạch không?
- **H7 → VII. Nhiều tác tử, học phần thưởng.** Nếu đối thủ cũng học hoặc khó viết mục tiêu thành một con số, phải thay đổi cách đặt bài toán thế nào?

Em phân biệt được biết sẵn mô hình, học trực tiếp từ tương tác và học mô hình rồi lập kế hoạch. Màu nền giúp em nhận ra những phần nào có thể dùng cho cả hai hướng.

Tuy nhiên, tại sao H3 chỉ được nối với tổng phần thưởng, trong khi thiếu thông tin về các hành động chưa thử cũng ảnh hưởng đến việc tính kỳ vọng, em **không rút ra được từ trang chiếu L01-6-07**.

Sau khi vừa học những trường hợp giả thuyết gặp khó, điều kiện nào cho phép quay lại sử dụng công thức tối đa hóa lợi tức kỳ vọng cũng **không rút ra được từ trang chiếu L01-6-06 và L01-6-07**.

#### f. Bài toán chọn lặp lại một bước — L01-6-08

**Ý tưởng.** Mỗi lượt chỉ cần chọn một lần trong cùng tình huống, nhưng chưa biết lựa chọn nào có phần thưởng trung bình cao nhất.

Em chọn một quảng cáo, quan sát người dùng có nhấp hay không, rồi tiếp tục lựa chọn ở những lượt sau.

- Quảng cáo chưa thử có thể tốt hơn quảng cáo đang dùng.
- Thử quảng cáo khác giúp thu thập thông tin.
- Dùng quảng cáo đang được đánh giá tốt giúp tận dụng thông tin đã có.

Khác với ván cờ, một lượt chỉ có một lựa chọn và có kết quả ngay. Em không phải tìm xem hành động nào trước đó góp phần tạo ra phần thưởng cuối cùng.

Ví dụ là chọn quảng cáo khi không dùng hồ sơ người xem và xác suất nhấp của mỗi quảng cáo được giữ cố định.

Phi ví dụ là InstructGPT trong cách mô tả đã học, vì câu lệnh thay đổi nên tình huống quyết định cũng thay đổi.

Bài toán con còn lại là cân đối giữa thử lựa chọn khác và sử dụng lựa chọn đang tốt nhất.

### 3. Các công thức chính

#### L01-6-01 — Tối đa hóa lợi tức kỳ vọng

\[
\max_\pi\mathbb E_\pi[R_1+R_2+\cdots+R_T]
=\max_\pi\mathbb E_\pi[G_0].
\]

- \(R_1,\ldots,R_T\) là những phần thưởng nhận được sau từng chuyển.
- \(T\) là thời điểm kết thúc lượt.
- \(G_0\) là tổng phần thưởng từ đầu lượt.
- \(\pi\) là quy tắc chọn hành động.
- \(\mathbb E_\pi\) lấy trung bình theo xác suất của các diễn biến khi dùng chính sách đó trong môi trường đã cho.
- \(\max_\pi\) so sánh các kết quả trung bình để tìm mức lớn nhất.

Em hiểu thứ tự thực hiện là cộng trong từng lượt, lấy trung bình trên các lượt có thể xảy ra, rồi so sánh các chính sách.

#### L01-6-02 — Từ phần thưởng đến lợi tức

Mỗi bước nhận \(-1\) thì sau \(T\) bước, tổng là \(-T\). Mỗi lon nhận \(+1\) thì tổng là số lon nhặt được.

Với cách chấm thắng, hòa, thua bằng \((1,0,0)\), lợi tức của một ván bằng 1 nếu thắng và 0 trong hai trường hợp còn lại. Từ L01-4-08, em biết lợi tức kỳ vọng lúc này chính là xác suất thắng.

#### L01-6-03 — Từ xác suất kết quả đến kỳ vọng

\[
\mathbb E_\pi[G_0\mid a]
=1\cdot P_w+0\cdot P_d+r_lP_l.
\]

Em cố định nước đầu \(a\). Khi đó \(P_w,P_d,P_l\) lần lượt đo xác suất thắng, hòa và thua.

Mỗi xác suất được nhân với điểm dành cho kết quả tương ứng. Cộng ba phần lại được điểm trung bình của nước đầu đang xét.

\(r_l\) là điểm khi thua. Em xác nhận được ý nghĩa này khi đọc tiêu đề hai cột ở L01-6-04.

#### L01-6-03 — Xác suất thắng và thua sau X 6

\[
P_w=\frac13+\frac13\cdot\frac12=\frac12.
\]

- O đi ô 8 với xác suất một phần ba. Sau đó X đi ô 4 hay ô 9 đều thắng.
- O đi ô 9 với xác suất một phần ba. Sau đó X có hai lựa chọn, chỉ ô 4 làm X thắng.

Cộng xác suất hai nhóm thắng được một nửa.

\[
P_l=\frac13+\frac13\cdot\frac12=\frac12.
\]

O đi ô 4 thì thắng ngay. Nếu O đi ô 9 rồi X đi ô 8 thì O thắng ở ô 4. Hai trường hợp cũng chiếm một nửa. Không còn trường hợp hòa.

#### L01-6-04 — So sánh bốn nước

\[
P_w(4)=\frac13\cdot\frac12+
\frac13\cdot\frac12=\frac13,\qquad P_l(4)=0.
\]

Em đọc được hai nhóm thắng tương ứng với O đi ô 8 hoặc ô 9. Mỗi nhóm có một nửa khả năng thắng tiếp.

Muốn biết một nửa đó ứng với nước nào của X, em phải quay lại bàn cờ ở trang trước và tự thử. Nước thắng cụ thể trong mỗi nhánh **không rút ra được từ trang chiếu L01-6-04** nếu chỉ đọc trang này.

Với nước 6, hai phép thay số cho thấy tác động của cách chấm.

\[
\frac12+0\cdot\frac12=\frac12,\qquad
\frac12-\frac12=0.
\]

Khi chỉ tính thắng, phần đóng góp của thua bằng không. Khi trừ điểm thua, phần đóng góp của thắng và thua triệt tiêu nhau.

So sánh các hàng cho thấy cách chấm thứ nhất chọn ô 6, cách thứ hai chọn ô 4.

#### L01-6-06 — Các tọa độ của chính sách trộn

Theo hình được mô tả trong `mach.md`, trục ngang đo xác suất thua và trục dọc đo xác suất thắng.

- Luôn chọn ô 4 cho điểm \((0,1/3)\).
- Luôn chọn ô 6 cho điểm \((1/2,1/2)\).
- Chọn đều giữa hai ô cho trung điểm \((1/4,5/12)\).

Em có thể tính trung điểm bằng cách lấy trung bình từng tọa độ.

Điều em chưa giải thích được là từ hai xác suất này suy ra giới hạn của **mọi cách cho thưởng cố định** như thế nào. Lập luận đó **không rút ra được từ trang chiếu L01-6-06**.

#### L01-6-07 — Các thành phần của công thức sinh ra vấn đề gì

Em hiểu tổng phần thưởng dẫn tới câu hỏi cộng đến bao giờ, kỳ vọng dẫn tới câu hỏi lấy thông tin về môi trường ở đâu, phép lấy lớn nhất dẫn tới câu hỏi điều chỉnh chính sách thế nào.

Việc phân chia chính xác các hệ quả vào ba thành phần trên, đặc biệt đối với H3, **không rút ra được từ trang chiếu L01-6-07**.

#### L01-6-08 — Giá trị của quảng cáo

Nhấp nhận 1, không nhấp nhận 0. Giống cách chấm thắng cờ, phần thưởng trung bình của một quảng cáo bằng xác suất nhấp vào quảng cáo đó.

So sánh các giá trị này cho biết quảng cáo nào tốt hơn theo mục tiêu đang xét.

#### L01-6-12, L01-6-13 — Thế cờ tổng hợp

\[
\mathcal A(p'')=\{2,6,8\}.
\]

Đây là tập các ô còn trống và hợp lệ. Ô 5 đã có quân O.

X đánh ô 6 hoàn thành cột 3–6–9 nên nhận phần thưởng 1. Sau đó ván kết thúc, giá trị của trạng thái kết thúc bằng 0 vì không còn phần thưởng tương lai.

Đổi điểm thua không làm ô 6 mất tính tối ưu, vì nước này đã bảo đảm kết quả thắng ngay.

---

## Nhận xét chung về bản sau chỉnh sửa

**Bản mới đã giải quyết được một số vấn đề quan trọng của vòng trước, đặc biệt là sự chính xác của mục tiêu ở L01-6-03 đến L01-6-05 và khả năng tự đọc hình ở L01-6-08, L01-6-13.**

Hai vấn đề lớn nhất còn lại vẫn nằm ở L01-6-06 và L01-6-07, nhưng mức độ đã khác.

- **L01-6-06 đã có dữ liệu và hình cho phản ví dụ chính sách trộn.** Phần còn thiếu quan trọng nhất là một lập luận rất ngắn để biến hình minh họa thành phản ví dụ hoàn chỉnh.
- **L01-6-07 đã tổ chức các hệ quả thành nhóm và sửa nhiều thuật ngữ.** Sinh viên vẫn dễ nhớ bảng ghép H1–H7 hơn nhớ lý do từng bài toán con xuất hiện.

Tôi đã đối chiếu 14 ảnh, `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Đường dẫn bài giảng không truy cập được bằng công cụ duyệt web nên bản chấm lấy ảnh đính kèm làm chuẩn. Tôi đã kiểm tra độc lập các diễn biến của \(p'\) và \(p''\).

Riêng L01-6-06, `mach.md` mô tả cả đồ thị chính sách trộn và hình hai lịch sử, trong khi ảnh cuối chỉ hiện hình hai lịch sử. Tôi ghi nhận đồ thị đã được xây dựng, nhưng chưa xác nhận được trực tiếp cách nó xuất hiện và biến mất khi trình chiếu.

## Đối chiếu các đề xuất lần trước

### 1. Phản ví dụ chính sách trộn — L01-6-06

**Đã thực hiện một phần quan trọng, chưa hoàn thành lập luận.**

Những thành phần được đề nghị lần trước đã có trong mô tả hình.

- Hai trục xác suất thắng và thua.
- Hai điểm tương ứng với ô 4 và ô 6.
- Ngưỡng xác suất thua \(1/4\).
- Miền thỏa ràng buộc.
- Trung điểm \((1/4,5/12)\) khi chọn đều giữa hai nước.

Đây là một cải thiện đáng kể. Sinh viên đã có đối tượng cụ thể để hiểu từ “trộn”.

Tuy nhiên, cả ảnh cuối và văn bản mặt trang đều chưa có kết luận về tính chất của kỳ vọng khi trộn. Hàng đầu về ưu tiên an toàn cũng chưa bổ sung điều kiện rủi ro có thể thay đổi nhỏ tùy ý.

Đề xuất tách phản ví dụ thành một trang bằng cách gộp hai sơ đồ hệ quả chưa được thực hiện.

### 2. Phân biệt thắng trừ thua với giảm xác suất thua — L01-6-03, L01-6-04, L01-6-05

**Đã thực hiện đầy đủ và chính xác.**

Ba vị trí đã thống nhất.

- L01-6-03 nêu hai mục tiêu cần so sánh.
- L01-6-04 đặt đúng tên hai cột.
- L01-6-05 ghi rõ mục tiêu tại \(p'\) là thắng trừ thua.

Đây là sửa đổi quan trọng nhất về tính đúng của nội dung. Cách mã hóa \((1,0,-1)\) nay khớp với đại lượng cần tối đa hóa.

Nên giữ nguyên cách gọi này.

### 3. Làm rõ nguồn gốc của bảy hệ quả — L01-6-07, L01-6-09

**Đã thực hiện khá tốt về thuật ngữ và tổ chức thông tin, còn thiếu về quan hệ suy luận.**

Đã sửa được nhiều ô trong sơ đồ.

- H2 dùng “lập kế hoạch”.
- H3 dùng “học từ tương tác”.
- H5 dùng “chỉnh trực tiếp chính sách”.
- H7 tách hai nhánh đối thủ thay đổi và học từ sở thích.
- Theo `mach.md`, L01-6-07 đã chia các hàng thành bốn nhóm nội dung.

Các sửa đổi này giúp sơ đồ gần hơn với kiến thức đã học.

Phần chưa thực hiện là gộp hai sơ đồ, thể hiện trực tiếp các đường nối từ công thức tới các nhóm, giải thích hai nguồn khó khăn khác nhau của H3 và bổ sung điều kiện quay lại sử dụng giả thuyết.

H4 vẫn dùng “ước lượng chỗ mới”, chưa làm rõ đại lượng được ước lượng.

### 4. Giữ cố định cách chơi và bổ sung nhánh thắng của ô 4 — L01-6-03, L01-6-04

**Đã giữ được phần làm tốt của vòng trước, đề xuất mới chưa được thực hiện đầy đủ.**

Giả thiết X và O chọn đều đã rõ. Cây ô 6 vẫn tốt.

Nhưng chưa có dòng nhấn mạnh chỉ thay cách chấm khi giữ nguyên cách chơi tiếp. Hai ngoặc dưới phép tính của ô 4 vẫn chỉ ghi O 8 và O 9, chưa ghi X 6.

Đây là sửa đổi nhỏ, có thể thực hiện ngay trong hai khối công thức hiện có.

### 5. Gán công và thăm dò trong bài toán chọn lặp lại một bước — L01-6-08

**Đã thực hiện rất tốt về trực quan.**

Hình mới có đủ ba yếu tố quan trọng.

- Một dải ván cờ với mũi tên từ phần thưởng cuối quay lại nước trước.
- Một dải quảng cáo chỉ có một lựa chọn.
- Hai quảng cáo chưa thử được làm nổi bật.

Nhờ đó, em có thể tự giải thích vì sao bài toán này không cần phân bổ công cho nhiều hành động trong cùng lượt nhưng vẫn cần thăm dò.

Đây là một trong những cải tiến sư phạm thành công nhất của bản mới.

Còn hai chi tiết nhỏ là thuật ngữ tiếng Anh và tiêu đề quá dài.

### 6. Làm hiện rõ thao tác xếp chính sách — L01-6-01, L01-6-02, L01-6-04

**Đã thực hiện phần quan trọng nhất.**

L01-6-01 đã bổ sung ngoặc thứ tư dưới phép lấy lớn nhất và giải nghĩa “chọn chính sách”. Công thức nay có lời giải thích cho cả bốn thành phần.

L01-6-04 có hai nước được nhấn mạnh và hai giá trị lớn nhất được phân biệt.

Tuy nhiên, thứ tự đánh số các ngoặc còn ngược với thứ tự tính tự nhiên. Hai mũi tên từ tiêu đề cột tới nước được chọn cũng chưa có.

### 7. Câu hỏi yêu cầu giải thích — L01-6-10

**Đã thực hiện tốt hai trong ba câu.**

- Câu (a) đã có lý do “chiếu vẫn thua”.
- Câu (b) đã chỉ ra ràng buộc.
- Câu (c) vẫn chỉ ghi “H4, phần IV”.

Câu (c) cần thêm lý do vì sao thay bảng bằng mạng thuộc nhóm xấp xỉ hàm.

### 8. Hình lời giải bài tập tổng hợp — L01-6-12, L01-6-13

**Đã thực hiện rất tốt.**

Bàn cờ đã được đưa trở lại trang lời giải. Các ô hợp lệ, ô đã có quân, nước thắng và đường thắng đều được đánh dấu theo nội dung từng câu.

Đặc biệt, hình cho thấy đồng thời phần thưởng 1 và trạng thái kết thúc có giá trị 0. Đây là một đối chiếu quan trọng đối với sinh viên mới học.

Không cần thiết phải chuyển bàn cờ sang bên trái như đề xuất cũ. Bố cục hiện tại vẫn đọc được.

### 9. Bố trí lại mạch và các câu chuyển — L01-6-05 đến L01-6-09

**Đã thực hiện một phần.**

Cặp câu cuối L01-6-05 và đầu L01-6-06 đã tạo được sự đối chiếu giữa đổi thưởng và trường hợp đổi thưởng chưa đủ.

Trình tự hai sơ đồ có bandit ở giữa vẫn được giữ nguyên. Việc giữ lại có một lợi ích là sinh viên quay về sơ đồ quen thuộc sau khi xem ví dụ H3. Tuy nhiên, L01-6-06 hiện phải chứa quá nhiều ý trong khi hai trang sơ đồ còn lặp gần như toàn bộ nội dung.

---

## Những điểm cần sửa, theo mức ưu tiên

### 1. Hoàn thành phản ví dụ chính sách trộn — L01-6-06

*Tiêu chí bị trừ — Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh, Trực quan hóa.*

Đây vẫn là điểm cần sửa trước hết.

Bản mới đã có hình rất phù hợp với đề xuất lần trước. Vấn đề còn lại là sinh viên có thể đọc đúng hình mà vẫn chưa hiểu hình chứng minh điều gì.

Có hai phép so sánh khác nhau cần được tách rõ.

#### Theo mục tiêu có ràng buộc

Giữ nguyên cách chơi tiếp ở L01-6-03. Mục tiêu là thắng nhiều nhất với xác suất thua không quá \(1/4\).

- Luôn chọn ô 4 thì thỏa ngưỡng, nhưng xác suất thắng chỉ bằng \(1/3\).
- Luôn chọn ô 6 thì xác suất thắng bằng \(1/2\), nhưng vi phạm ngưỡng.
- Chọn đều giữa hai ô thì vừa thỏa ngưỡng vừa có xác suất thắng cao hơn ô 4.

\[
P_l=\frac12\cdot0+\frac12\cdot\frac12=\frac14,
\qquad
P_w=\frac12\cdot\frac13+\frac12\cdot\frac12=\frac5{12}.
\]

Như vậy, theo mục tiêu có ràng buộc, chính sách trộn được ưu tiên hơn cả hai chính sách thành phần.

#### Theo lợi tức kỳ vọng với phần thưởng cố định

Khi chỉ trộn cách chọn nước đầu và giữ nguyên cách chơi tiếp, các ván của chính sách trộn gồm một nửa các ván thuộc cách chọn ô 4 và một nửa thuộc cách chọn ô 6.

Vì vậy, với bất kỳ phần thưởng cố định nào trên các chuyển đang xét, lợi tức kỳ vọng của chính sách trộn là trung bình cộng của hai lợi tức kỳ vọng thành phần.

**Trung bình cộng không thể lớn hơn đồng thời cả hai số ban đầu.**

Đây là ý chứng minh mà mặt trang còn thiếu.

Nó cho thấy không có cách chọn phần thưởng cố định nào làm cho lợi tức kỳ vọng xếp đúng ba chính sách theo mục tiêu này.

#### Hình đề xuất

Giữ phần lớn đồ thị hiện có, tổ chức thành các lượt hiện.

- Hiện hai điểm 4 và 6, kèm tên hai trục.
- Hiện đường ngưỡng \(1/4\), tô miền thỏa và đánh dấu ô 6 vi phạm.
- Hiện trung điểm màu vàng và hai đường chiếu tới \(1/4\), \(5/12\).
- Hiện bên dưới một đoạn thẳng biểu diễn hai lợi tức kỳ vọng thành phần ở hai đầu, lợi tức kỳ vọng của cách trộn ở giữa.
- Kết thúc bằng một câu ngắn.

> Kỳ vọng của cách trộn nằm giữa hai kỳ vọng.

Hình phía trên giải thích mục tiêu mong muốn. Hình phía dưới giải thích giới hạn của công cụ đang dùng.

Cần ghi **“không quá \(1/4\)”** hoặc diễn đạt tương đương. Cụm “dưới ngưỡng” hiện tại có thể khiến sinh viên hiểu thành bất đẳng thức nghiêm ngặt, trong khi trung điểm nằm đúng trên đường ngưỡng.

### 2. Phân biệt ba loại khó khăn trong biểu diễn mục tiêu — L01-6-06

*Tiêu chí bị trừ — Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh.*

Ba hàng hiện tại có giá trị phân loại, nhưng lý do ở hai hàng đầu còn quá ngắn.

#### Ưu tiên an toàn tuyệt đối

Cụm “nhanh bù rủi ro” chưa trả lời được thắc mắc tự nhiên của sinh viên về việc tăng mức phạt đủ lớn.

Trong một tập hữu hạn các phương án, mức phạt đủ lớn đôi khi thực sự giữ được thứ tự ưu tiên mong muốn.

Khó khăn xuất hiện khi một lợi ích tốc độ đáng kể có thể đi kèm với mức tăng rủi ro nhỏ tùy ý. Khi đó một trọng số phạt hữu hạn có thể không giữ được ưu tiên tuyệt đối.

Nên thay nội dung ba ô bằng các cụm sau.

- Mục tiêu — **An toàn ưu tiên tuyệt đối**.
- Vì sao — **Rủi ro tăng tùy nhỏ**.
- Cách vượt — **Xét an toàn trước**.

Có thể làm nổi hàng này bằng hình một chiếc cân với phía tốc độ cố định và phía rủi ro giảm dần. Không cần ví dụ tính tay mới.

#### Giới hạn xác suất va chạm

Sau khi có phản ví dụ \(p'\) hoàn chỉnh, sinh viên sẽ hiểu đây là trường hợp cần xét điều kiện khả thi trước khi so sánh kết quả.

Cụm “trộn có thể hơn cả hai” nên được thay bằng một diễn đạt xác định rõ hơn đối tượng so sánh, chẳng hạn **“cách trộn được ưu tiên”**.

#### Mục tiêu phụ thuộc lịch sử

Đây là hàng tốt nhất của trang hiện tại.

Hình đã cho thấy trường hợp cùng vị trí, cùng hành động và cùng vị trí tiếp theo nhưng khác hướng trước. Thẻ màu vàng biến thông tin bị thiếu thành một thành phần có thể nhìn thấy.

Nên giữ hình này.

Điều cần tránh là khiến sinh viên hiểu cả ba hàng đều được giải quyết bằng cách mở rộng trạng thái. Chỉ hàng thứ ba được minh họa bằng cách sửa đó.

### 3. Làm cho sơ đồ hệ quả thực sự xuất phát từ giả thuyết — L01-6-07, L01-6-09

*Tiêu chí bị trừ — Ý đồ của mạch, Mạch dẫn dắt, Từ lý thuyết đến thuật toán, Trực quan hóa.*

Bản mới đã có đủ bảy câu hỏi quan trọng. Vấn đề là quan hệ giữa công thức và câu hỏi còn được trình bày dưới dạng danh sách mã.

Sinh viên hiện phải đọc dòng

\[
R_1+\cdots+R_T:\mathrm{H1,H3},\quad
\mathbb E_\pi:\mathrm{H2,H4,H6},\quad
\max_\pi:\mathrm{H5}
\]

rồi tự tìm các hàng tương ứng ở phần dưới.

Có hai điều cần chỉnh.

#### Bổ sung điều kiện quay lại sử dụng giả thuyết

Ngay sau trang phân tích giới hạn, nên có một câu dẫn ngắn ở L01-6-07.

> Khi biểu diễn được mục tiêu, cần tìm chính sách tối ưu.

Câu này giải thích vì sao sau khi thấy những trường hợp giả thuyết gặp khó, người học vẫn tiếp tục nghiên cứu tối đa hóa lợi tức kỳ vọng.

#### Nối trực tiếp từng thành phần với bài toán con

Nên tận dụng bốn nhóm đã có trong cấu trúc hình của `mach.md`.

**Nhóm về độ dài lượt**

Làm nổi tổng phần thưởng và hàng H1. Nhắc lại rằng cận ở L01-3-08 cần độ dài lượt bị chặn.

**Nhóm về nguồn thông tin**

Làm nổi phép lấy kỳ vọng và ba hàng H2, H3, H6.

- H2 có mô hình cho sẵn nên có thể tính trước.
- H3 chưa có mô hình nên phải lấy thông tin từ tương tác.
- H6 học mô hình rồi tính trước.

**Nhóm về biểu diễn và tối ưu**

Làm nổi H4 cùng đại lượng cần ước lượng, sau đó H5 cùng phép tối đa hóa.

**Nhóm về giả thiết được nới**

Làm nổi hai nhánh H7, đối chiếu với đối thủ cố định của ví dụ cờ và bộ chấm học từ sở thích ở L01-5-01.

Các nhóm có thể hiện bằng đường nối và độ đậm, giữ nguyên màu lục, cam và trắng đang dùng cho phân loại có mô hình và phi mô hình.

#### Riêng H3 cần hai đường nối

H3 chứa hai vấn đề có nguồn gốc khác nhau.

- Tổng phần thưởng kéo dài qua nhiều chuyển dẫn tới gán công cho những hành động trước.
- Chỉ quan sát kết quả của hành động đã chọn dẫn tới thiếu thông tin về các lựa chọn khác và nhu cầu thăm dò.

Chỉ nối H3 với tổng phần thưởng dễ làm sinh viên nghĩ thăm dò xuất hiện vì phần thưởng trễ.

Chính L01-6-08 đã cho thấy phần thưởng đến ngay mà vẫn cần thăm dò. Đây là cơ hội rất tốt để làm rõ quan hệ giữa hai trang.

### 4. Khép kín đường tính từ thế cờ tới bảng bốn nước — L01-6-03, L01-6-04

*Tiêu chí bị trừ — Liên kết ví dụ–toán, Hiểu trực quan thuật toán, Mạch dẫn dắt.*

#### Kiểm tra số liệu

Tôi đã liệt kê độc lập toàn bộ các diễn biến hợp lệ. Cả bốn bộ xác suất đều đúng theo giả thiết X và O chọn đều sau nước đầu.

- Ô 4 có xác suất thắng, hòa, thua lần lượt \(1/3,2/3,0\).
- Ô 6 có \(1/2,0,1/2\).
- Ô 8 có \(0,1/3,2/3\).
- Ô 9 có \(1/6,1/3,1/2\).

Cả hai cột lợi tức kỳ vọng cũng đúng.

Không có lỗi tính toán cần sửa.

#### Làm rõ đại lượng được giữ cố định

Ở L01-4-09, X chơi tiếp theo \(\pi_w\), tức ưu tiên nước thắng. Tại L01-6-03, X chuyển sang \(\pi_u\), tức chọn đều.

Đây là thay đổi có ảnh hưởng thực sự. Nếu X tiếp tục ưu tiên nước thắng, ô 4 và ô 6 đều có xác suất thắng \(2/3\). Khi đó, chỉ tính thắng không còn khiến ô 6 tốt hơn hẳn ô 4.

Tôi không đề nghị đưa phép tính bổ sung này lên trang. Nó cho thấy tại sao cần giúp sinh viên chú ý tới giả thiết.

Có thể thay dòng mở đầu L01-6-03 bằng câu ngắn.

> Giữ cách chơi, chỉ đổi điểm.

Giữ dòng giả thiết ngay sau đó và đưa hai mục tiêu vào tiêu đề hai cột ở L01-6-04 như hiện nay.

#### Bổ sung nước thắng của X vào hai ngoặc

Thay khối công thức đầu L01-6-04 bằng

\[
P_w(4)=
\underbrace{\frac13\cdot\frac12}_{\mathrm{O}\,8,\ \mathrm{X}\,6}
+
\underbrace{\frac13\cdot\frac12}_{\mathrm{O}\,9,\ \mathrm{X}\,6}
=\frac13,\qquad P_l(4)=0.
\]

Hai nhãn này giải thích ngay hệ số \(1/2\). Sau mỗi nước đáp đang xét, X có hai ô trống và chỉ ô 6 tạo hàng thắng 4–5–6.

Có thể thêm nhãn ngắn trong hình thu gọn của bàn cờ cho trường hợp O 6 dẫn đến hòa.

Không cần dựng thêm cây riêng cho ô 8 và ô 9. Sinh viên đã có cách kiểm tra hai hàng đó từ cây ô 6.

#### Làm nổi kết quả so sánh

Ở lượt bấm thứ năm của L01-6-04, nên hiện hai mũi tên từ hai tiêu đề cột xuống hai giá trị lớn nhất.

- Cột chỉ tính thắng dẫn tới \(1/2\) ở hàng 6.
- Cột thắng trừ thua dẫn tới \(1/3\) ở hàng 4.

Hiện tại, ô 4 và ô 6 cùng có nền vàng. Hai mũi tên sẽ giúp sinh viên nhận ra ngay mỗi cách chấm chọn nước nào.

### 5. Chỉnh phát biểu và thứ tự đọc công thức — L01-6-01, L01-6-02

*Tiêu chí bị trừ — Hiểu trực quan thuật toán, Trực quan hóa, Liên kết ví dụ–toán.*

#### Câu “Tác tử chỉ nhận số”

Câu này quá rộng.

Ở L01-2-04, sinh viên đã học rằng tác tử nhận cả quan sát và phần thưởng. Ở L01-5-03, tác tử còn nhận ảnh màn hình.

Một sinh viên đọc theo nghĩa đen có thể hiểu rằng tác tử chỉ nhận phần thưởng dạng số.

Nên thay bằng câu chính xác hơn.

> Phần thưởng là một số.

Hoặc dùng câu giải thích nhiệm vụ của người thiết kế.

> Mục tiêu cần được biểu diễn bằng phần thưởng.

#### Thứ tự đánh số ngoặc

Việc bổ sung ngoặc dưới \(\max_\pi\) là đúng và cần thiết. Tuy nhiên, thứ tự hiện tại là kỳ vọng, lợi tức, thưởng, chọn chính sách.

Nên đánh số theo trình tự thực hiện.

1. Phần thưởng.
2. Lợi tức.
3. Kỳ vọng.
4. So sánh chính sách.

Hình thức vẫn là các số trong ngoặc dưới công thức, không cần thêm danh sách hay các dòng mô tả trên trang.

Có thể cho từng thành phần sáng dần từ trong ra ngoài. Sinh viên sẽ hình dung được vì sao phải cộng trước, lấy trung bình sau và so sánh các chính sách cuối cùng.

#### Làm rõ điều kiện áp dụng

Câu đầu L01-6-02 hiện đúng về ý nhưng khá khó đọc.

Có thể rút thành

> Lợi tức kỳ vọng phải xếp các chính sách đúng thứ tự mong muốn.

Cột “Lợi tức” và cách ghi “1 khi thắng” nên giữ nguyên. Đây là phân biệt đúng giữa kết quả của một ván và xác suất thắng trên nhiều diễn biến.

### 6. Hoàn thiện trang bài toán chọn lặp lại một bước — L01-6-07, L01-6-08

*Tiêu chí bị trừ nhẹ — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.*

L01-6-08 hiện là một trong những trang đáp ứng tốt nhất khung GC-RL-23 và NT-RL-19.

- Có định nghĩa.
- Có ví dụ quảng cáo.
- Có phi ví dụ InstructGPT và lý do.
- Có tính chất một lựa chọn, kết quả ngay.
- Có phân loại là trường hợp đơn giản của H3.
- Có đối chiếu trực quan với bài toán nhiều bước.

Hình hai dải đã giải quyết phần lớn vấn đề thiếu trực giác về gán công của vòng trước.

Còn ba điều chỉnh có ích.

#### Làm rõ gán công ở lần gặp đầu

Ở L01-6-07 có thể thay ô “gán công” bằng hai dòng ngắn trong cùng ô.

> gán công
> hành động nào góp phần

L01-6-08 sẽ minh họa ngay ý nghĩa này bằng hình đã có.

#### Rút tiêu đề

Tiêu đề L01-6-08 hiện chiếm hai dòng dài, làm phần hình phải thu vào khoảng giữa trang.

Nên dùng

> Bài toán chọn lặp lại một bước (multi-armed bandit)

Đặt một ô H3 màu cam cạnh hình quảng cáo để giữ liên hệ với sơ đồ.

#### Phân biệt giả thiết độc lập

“Các lượt độc lập” có thể khiến sinh viên hiểu rằng lựa chọn của tác tử ở lượt sau không được phụ thuộc kết quả trước đó.

Điều cần cố định ở bài toán đang xét là phân phối phần thưởng của từng hành động. Các lần lấy mẫu thưởng độc lập theo giả thiết của ví dụ.

Có thể rút phần định nghĩa thành

> Định nghĩa. Mỗi lượt chọn trong cùng tập hành động hữu hạn, cùng tình huống.
> Mỗi hành động có phân phối thưởng cố định, chưa biết.

Đưa tính độc lập của các lần lấy mẫu vào nhãn hình.

Thuật ngữ gán công và cặp thăm dò, khai thác nên có tên tiếng Anh ở lần giới thiệu chính thức, nếu chưa được bổ sung ở lần xuất hiện trước trong bài. Cần thay chữ hiện có để dành chỗ, vì trang này đã gần trần âm tiết trước khi tính các nhãn hình dài.

### 7. Làm rõ đại lượng cần xấp xỉ trong câu hỏi và bài tập — L01-6-09 đến L01-6-11

*Tiêu chí bị trừ — Từ lý thuyết đến thuật toán, Hiểu trực quan thuật toán.*

H4 hiện có ba cách thể hiện chưa khớp hoàn toàn.

- L01-6-09 ghi “ước lượng chỗ mới”.
- L01-6-10 nêu DQN thay bảng bằng mạng.
- L01-6-11 gợi ý về việc không thể lưu hết thông tin.

Sinh viên có thể học thuộc mối liên hệ giữa mạng và H4 mà chưa nói được mạng được dùng để ước lượng cái gì.

Nên thay ô H4 ở cả L01-6-07 và L01-6-09 bằng **“ước lượng giá trị trạng thái mới”** hoặc cách viết ngắn tương đương có từ “giá trị”.

Ở L01-6-10, thay lời giải câu (c) bằng

> (c) H4, phần IV. Mạng xấp xỉ giá trị.

Có thể rút phần câu hỏi chung để giữ trần chữ.

L01-6-11 đã có giả thiết, đối tượng cải tiến và gợi ý tốt. Câu (b) “Có cách tốt hơn để giải bài toán không?” vẫn hơi rộng và gần với yêu cầu của câu (a).

Có thể thay bằng một câu phân biệt rõ các hướng giải.

> Nếu biết cách O chọn, X có thể làm gì khác?

Câu này giúp đối chiếu H2 với H3 và H6 mà vẫn giữ bài tập mở, không đưa lời giải lên mặt trang.

### 8. Tinh chỉnh lời giải tổng hợp — L01-6-13

*Không trừ điểm riêng.*

Bản mới đã khắc phục được vấn đề thiếu hình ở trang lời giải.

Một tinh chỉnh nhỏ là đặt nhãn phần thưởng và giá trị gần nhau hơn.

- Trên mũi tên đặt X vào ô 6 ghi phần thưởng bằng 1.
- Dưới bàn đã kết thúc ghi giá trị bằng 0.

Cách này giúp sinh viên thấy trực tiếp rằng phần thưởng thuộc chuyển vừa thực hiện, còn giá trị được xét từ trạng thái sau chuyển.

Câu (d) hiện đúng. Ô 6 thắng ngay nên vẫn tối ưu dưới cả hai cách chấm. Không cần giả thiết thêm về cách O chơi để đưa ra kết luận này.

---

## Mạch dẫn dắt và phương án bố trí lại

### Những đoạn đã liền mạch

**L01-6-01 → L01-6-02 → L01-6-03 → L01-6-04**

Mạch đi từ phát biểu tổng quát, qua các trường hợp dễ biểu diễn tới ví dụ mà hai cách chấm dẫn tới hai lựa chọn khác nhau. Đây là trình tự tốt đối với sinh viên lần đầu học.

**L01-6-04 → L01-6-05**

Câu “Cả hai hợp lệ: hai mục tiêu” là điểm dừng rất có giá trị. Trang kế tiếp giữ một mục tiêu cố định và cho thấy hậu quả của việc chấm sai.

Bản sửa lần này đã làm cho sự chuyển tiếp ấy chính xác cả về nội dung toán học.

**L01-6-07 → L01-6-08**

Việc đi từ H3 đến bài toán chọn lặp lại một bước có lý do rõ ràng. Hai dải minh họa ván cờ và quảng cáo cho thấy khó khăn nào biến mất, khó khăn nào còn lại.

**L01-6-12 → L01-6-13**

Bài tập tổng hợp có quan hệ tốt với ví dụ \(p'\). Sinh viên vừa thấy thay đổi cách chấm có thể đổi nước tốt nhất, sau đó gặp trường hợp thay đổi tương tự vẫn giữ được một nước tối ưu.

### Những chỗ còn lệch trình tự

#### L01-6-05 → L01-6-06 — Mạch dẫn dắt

Phần chuyển giữa hai dạng thất bại đã rõ hơn trước. Tuy nhiên, L01-6-06 đưa bảng phân loại và kết luận rất nhanh trong khi sinh viên chưa được dẫn qua một phản ví dụ hoàn chỉnh.

Nên để sinh viên nhìn thấy một trường hợp đổi thưởng không thể giải quyết trước khi yêu cầu ghi nhớ các loại giới hạn.

#### L01-6-06 → L01-6-07 — Mạch dẫn dắt, Ý đồ của mạch

Đây là chỗ chuyển đột ngột nhất hiện nay.

Sau khi chỉ ra giới hạn của giả thuyết, mạch quay về các hệ quả của giả thuyết mà thiếu câu nêu điều kiện áp dụng trở lại.

Câu dẫn đã đề xuất ở L01-6-07 đủ để sửa vấn đề này.

#### L01-6-07 → L01-6-08 → L01-6-09 — Mạch dẫn dắt

Hai sơ đồ có sự lặp lại lớn. Việc giữ nguyên vị trí các hàng khi bổ sung cột cuối giúp nhận dạng cấu trúc, nhưng hiện đang sử dụng một trang mà phản ví dụ ở L01-6-06 cần hơn.

### Phương án giữ nguyên 14 trang

Từ hai tệp mặt trang, toàn bài có \(58+14=72\) trang, đúng trần. Không cần tăng số trang hoặc số mạch.

Tôi vẫn khuyến nghị phương án gộp hai sơ đồ, vì bản mới đã có sẵn phần hình quan trọng nhất của phản ví dụ.

- **L01-6-00 đến L01-6-05** giữ nguyên vị trí, chỉnh các chi tiết về công thức và cách đọc.
- **Vị trí L01-6-06** dành cho phản ví dụ chính sách trộn ở \(p'\), có đồ thị và lập luận trung bình cộng.
- **Vị trí L01-6-07** dành cho bảng so sánh ba loại khó khăn, kèm hình hai lịch sử và cách mở rộng trạng thái.
- **Vị trí L01-6-08** dùng sơ đồ gộp các hệ quả và bảy phần, hiện theo nhóm rồi thêm cột phần ở lượt cuối.
- **Vị trí L01-6-09** dùng bài toán chọn lặp lại một bước, làm nổi quan hệ với H3.
- **L01-6-10 đến L01-6-13** giữ trật tự câu hỏi, bài tập và lời giải.

Phương án này cho phép phản ví dụ có một trang riêng với một phép biến đổi mới là trộn hai chính sách. Trang so sánh sau đó làm nhiệm vụ phân loại và minh họa cách xử lý thông tin lịch sử.

Nếu giữ nguyên thứ tự hiện tại, ít nhất cần bổ sung kết luận về trung bình cộng trong lượt hiện đồ thị của L01-6-06 và bảo đảm người đọc bản tĩnh cũng nhìn thấy được phản ví dụ.

---

## Kiểm tra theo khung khái niệm và luật cố định

- **L01-6-00** có đủ năm cụm kiến thức. Không trừ vì thiếu dòng luận điểm.
- **L01-6-01, L01-6-02** đã có phát biểu giả thuyết, điều kiện kiểm tra và ví dụ. Phi ví dụ được triển khai ở phần sau của mạch.
- **L01-6-03, L01-6-04** sử dụng đúng ví dụ chung, mỗi trang có hai khối công thức hiển thị. Các sửa đổi được đề xuất thay trực tiếp vào khối hiện có.
- **L01-6-05** đã có liên hệ thực tế, nguồn và đối chiếu với ví dụ chung. Nhãn “Sửa:” có thể thay bằng “Kết luận:” để khớp danh sách nhãn được phép.
- **L01-6-06** có nguy cơ quá tải về khái niệm khi vừa trình bày ưu tiên tuyệt đối, ràng buộc, phép trộn chính sách và thông tin lịch sử. Việc tách phản ví dụ bằng trang được giải phóng giải quyết phần lớn vấn đề.
- **L01-6-07, L01-6-09** có phân loại nguồn thông tin và quan hệ với các phần của học phần. Nên giữ H1–H7 như ký hiệu nội dung của sơ đồ nếu đây là tên hệ quả được dùng chính thức trong học phần.
- **L01-6-08** đáp ứng tốt khung định nghĩa, ví dụ, phi ví dụ, tính chất và phân loại. Cần tiết kiệm chữ khi chỉnh thuật ngữ.
- **L01-6-10** có câu hỏi nhanh và lời giải hiện dần.
- **L01-6-11** có bài tập không đưa lời giải lên mặt trang.
- **L01-6-12, L01-6-13** bài tập tổng hợp và lời giải ở đúng vị trí cuối mạch nội dung cuối.

Tôi chưa chạy `deck_lint.py`, nên những nhận xét về mật độ là đánh giá từ mặt trang, không phải kết luận vi phạm tự động.

Không trừ điểm vì thiếu thuật toán, mã giả, chạy tay thuật toán, trang cài đặt, sai phân thời gian hoặc chiến lược thăm dò cụ thể. Các tiêu chí liên quan đã được chấm theo nghĩa khái niệm như yêu cầu.

## Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo chỉ có thể khắc phục bằng cách vi phạm luật cố định.

Có một chi tiết kỹ thuật nên xác nhận khi xem bản trình chiếu trực tiếp ở L01-6-06. Đồ thị chính sách trộn được mô tả trong `mach.md` có được hiển thị đầy đủ trước khi chuyển sang hình hai lịch sử không? Tôi không trừ điểm vì giả định đồ thị bị thiếu trong quá trình trình chiếu. Điểm trừ ở trang này dành cho lập luận còn thiếu ngay cả khi đồ thị đã hiện đầy đủ.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9. L01-6-01 đến L01-6-05 giải thích rõ vấn đề và lý do cần giải quyết, nhưng L01-6-06 sang L01-6-07 còn thiếu điều kiện quay lại sử dụng giả thuyết. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9. Sinh viên đã tự giải thích được hai cách mã hóa, phần thưởng đặt sai và gán công ở L01-6-08, nhưng chưa giải thích đầy đủ giới hạn của phần thưởng tại L01-6-06. |
| Mạch dẫn dắt | 8 | Mốc 8. Chuỗi ví dụ cờ rất liền mạch, nhưng L01-6-06 sang L01-6-07 còn đột ngột và hai sơ đồ hệ quả vẫn lặp đáng kể. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9. L01-6-03, L01-6-08 và L01-6-13 cho phép đọc trực tiếp quá trình, còn L01-6-06 thiếu hình thể hiện giới hạn của kỳ vọng và L01-6-07 còn phải dò mã. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9. Các phép tính ở L01-6-03 đến L01-6-05 đúng và đã khớp mục tiêu, nhưng nhánh thắng của ô 4 và quan hệ giữa chính sách trộn với lợi tức kỳ vọng ở L01-6-06 còn phải suy thêm. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Việc đổi cách chấm có cả trực giác và phép tính thuyết phục, nhưng L01-6-06 mới có dữ liệu phản ví dụ, chưa có lập luận trung bình cộng để hoàn thành kết luận. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9. L01-6-07 đến L01-6-09 đã nối đủ bảy hệ quả với bảy phần và minh họa tốt H3, còn nguồn gốc hai khó khăn của H3 và đại lượng cần xấp xỉ ở H4 chưa được chỉ rõ. |
