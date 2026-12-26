# Nhận xét của Codex: mạch 3 "Phần thưởng và lợi tức", Bài 01 (2026-12-27)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `ea55c5a` cộng thay đổi chưa commit; 11 trang (L01-3-00, L01-3-01, L01-3-02, L01-3-03, L01-3-04, L01-3-05, L01-3-06, L01-3-07, L01-3-08, L01-3-09, L01-3-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach3-2026-12-26-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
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
# Nhận xét sau chỉnh sửa — Mạch 3. Phần thưởng và lợi tức

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở mạch trước, em biết môi trường trả phần thưởng sau mỗi hành động. Nhưng hai nước đi cùng nhận 0 vẫn có thể dẫn đến một ván thắng và một ván thua, nên em cần biết cách đánh giá cả phần còn lại của ván. Mạch này đi từ phần thưởng của một chuyển đến lợi tức của một lượt, cách tính ngược và giới hạn của lợi tức, rồi chỉ ra vì sao một ván vẫn chưa đủ để đánh giá một nước đi.

### 2. Các khái niệm và cách tính

Bài này không giới thiệu thuật toán học. Em có thể kể lại các khái niệm và phương pháp tính lợi tức như sau.

#### Một chuyển — L01-3-01

**Ý tưởng.** Một chuyển là khoảng từ lúc X đứng trước một quyết định đến khi môi trường phản hồi và bàn cờ chuyển sang trạng thái tiếp theo.

- X quan sát bàn cờ, chọn một ô.
- Nếu ván chưa kết thúc, O đáp lại.
- X nhận phần thưởng và quan sát mới.
- Chẳng hạn, X đánh ô 4, O đáp ô 1, bàn cờ chuyển từ \(p\) sang \(q\).

Hai quân vừa được đặt nhưng em chỉ đếm một chuyển, vì thời gian trong bài được tính theo lần X chọn. Điều này khớp với quy ước ở L01-1-02 và ví dụ ở L01-2-05.

Nếu chỉ nhìn nước O đáp mà tính thêm một chuyển nữa thì em đã đếm sai đơn vị thời gian của bài.

#### Phần thưởng — L01-3-01 đến L01-3-03

**Ý tưởng.** Sau mỗi chuyển, môi trường trả một số thực theo quy định của bài toán.

Trong ví dụ cờ, X thắng nhận 1, hòa, thua hoặc chưa hết ván nhận 0. Với robot, mỗi lần đi có thể nhận phần thưởng âm.

Em phân biệt được ba trường hợp không thỏa định nghĩa.

- “Ô 9 đúng” là một nhãn chỉ nước cần chọn.
- Chỉ ghi tổng điểm mà bỏ trống phần thưởng từng chuyển thì em không biết môi trường đã trả gì sau mỗi hành động.
- X tự cộng điểm khi chiếm ô giữa thì số điểm ấy do X tự đặt ra.

Em cũng thấy bài giả thiết độ lớn của phần thưởng bị chặn. Giả thiết này được dùng khi xét độ lớn của lợi tức.

#### Lượt và phần thưởng trễ — L01-3-04

**Ý tưởng của lượt.** Một lượt gồm các chuyển từ khi bắt đầu đến khi kết thúc.

Ván trên có hai chuyển. Ván dưới chỉ có một chuyển. Đoạn từ bàn ban đầu tới bàn trung gian của ván trên chưa phải một lượt hoàn chỉnh vì ván vẫn tiếp tục.

**Ý tưởng của phần thưởng trễ.** Một hành động có thể góp phần tạo ra kết quả mà phải đến những chuyển sau em mới nhìn thấy qua phần thưởng.

- X đánh ô 4, O đáp ô 1. X nhận 0.
- X đánh tiếp ô 6 và thắng. Quân X đã đặt ở ô 4 nằm trong hàng thắng.
- Ở ván khác, X đánh ô 1, O đáp ô 9. X cũng nhận 0 ở chuyển đầu nhưng đã thua.

Nhìn số 0 đầu tiên, em chưa biết hai ván sẽ khác nhau thế nào. Mũi tên đứt quay về ô 4 giúp em hiểu vì sao phải xem xét đóng góp của những hành động trước.

Quảng cáo được dùng làm phi ví dụ vì có phản hồi ngay. Đến L01-3-09 em biết bấm được 1, không bấm được 0. Tuy nhiên, một lượt quảng cáo bắt đầu và kết thúc ở đâu, có bao nhiêu lần hiện quảng cáo trong một lượt thì **không rút ra được từ trang chiếu (L01-3-04, L01-3-09)**.

#### Lợi tức — L01-3-05 và L01-3-06

**Ý tưởng.** Đứng tại một mốc, cộng tất cả phần thưởng sẽ nhận sau mốc đó cho tới khi lượt kết thúc.

Với ván thắng, em đứng ở đầu ván thì còn hai khoản thưởng, đầu tiên là 0, tiếp theo là 1. Tổng bằng 1. Với ván thua, em chỉ còn một khoản bằng 0.

Hai cách tính sai trên hình giúp em hiểu phạm vi của tổng.

- Chỉ lấy phần thưởng đầu của ván thắng thì bỏ sót phần thưởng cuối.
- Đứng ở cuối ván mà cộng hai phần thưởng đã nhận thì em đang nhìn về quá khứ. Sau mốc kết thúc không còn khoản nào để cộng.

Trong ví dụ cờ, các chuyển trước khi kết thúc đều nhận 0 nên lợi tức đầu lượt bằng phần thưởng cuối. Em hiểu đây là tính chất của cách quy định phần thưởng đang dùng trong trò chơi.

#### Tính lợi tức ngược — L01-3-07

**Ý tưởng.** Tính lợi tức ở mốc sau trước, rồi dùng lại kết quả đó khi lùi về mốc ngay trước.

Em thực hiện như sau.

1. Đợi ván kết thúc. Tại mốc cuối, ghi lợi tức bằng không vì không còn phần thưởng nào nữa.
2. Lùi một mốc, lấy phần thưởng của chuyển cuối cộng với số vừa ghi.
3. Lùi thêm một mốc, lấy phần thưởng của chuyển đó cộng với kết quả vừa tính.
4. Tiếp tục cho tới đầu lượt.

Trong ván thắng, em bắt đầu bằng không, lùi một lần được một, lùi thêm lần nữa vẫn được một.

Cách này đúng vì khi lùi một mốc, phần tổng đã tính vẫn được giữ nguyên và chỉ có thêm một phần thưởng mới.

So với việc đứng ở từng mốc rồi cộng lại từ đầu toàn bộ phần còn lại, cách tính ngược chỉ cần một phép cộng cho mỗi lần lùi. Hai mũi tên xanh trên bảng cho em biết cần lấy số nào để dùng lại.

#### Cận của lợi tức — L01-3-08

**Ý tưởng.** Nếu biết có thể phải cộng nhiều nhất bao nhiêu khoản và mỗi khoản lớn đến đâu, em sẽ biết độ lớn của tổng không thể vượt quá bao nhiêu.

Ở thế cờ \(p\), còn bốn ô trống. X và O lần lượt đặt quân nên X chọn tối đa hai lần.

- Ván thắng trên hình dùng cả hai lần.
- Ván thua kết thúc ngay sau lần đầu.
- Hai ván có độ dài thực tế khác nhau nhưng đều tuân theo cùng một giới hạn bằng hai.

Mỗi phần thưởng có độ lớn tối đa bằng một nên lợi tức có độ lớn không quá hai. Lợi tức thực tế của ván thắng bằng một, nhỏ hơn giới hạn đó.

Với robot đi mãi và mỗi lần bị trừ điểm, càng đi lâu thì tổng điểm càng giảm. Em hiểu vì sao không thể dùng một giới hạn độ dài như trong ván cờ.

Nếu bài toán không có điểm kết thúc, em phải đánh giá phần thưởng tích lũy bằng cách nào thì **không rút ra được từ trang chiếu (L01-3-08)**. Em hiểu đây là vấn đề còn để ngỏ.

#### Từ một ván đến đánh giá một nước đi — L01-3-09

**Ý tưởng.** Kết quả sau một nước đi còn phụ thuộc vào những gì xảy ra tiếp theo.

Sau cùng nước X đánh ô 4, em đọc được ba diễn biến.

- O đánh ô 1, X đánh ô 6 và thắng.
- O đánh ô 6, X đánh ô 9, O đánh ô 1 và hòa.
- O đánh ô 9 và thắng ngay.

Lợi tức của X lần lượt bằng 1, 0 và 0.

Vậy một ván thắng chưa đủ để kết luận rằng nước 4 tốt. Em cần xét nhiều diễn biến, biết X sẽ đi tiếp thế nào và các nước đáp của O xảy ra thường xuyên đến đâu.

Em chưa được học cách tổng hợp các diễn biến ấy thành một đại lượng đánh giá nước đi. Kiến thức về kỳ vọng ở L01-1-02 gợi cho em hướng giải quyết.

### 3. Các công thức chính

#### Chuyển trạng thái và phần thưởng — L01-3-01, L01-3-02

\[
S_t\longrightarrow S_{t+1},
\qquad |R_{t+1}|\le R_{\max}.
\]

- \(t\) là mốc hiện tại.
- \(S_t\) là trạng thái trước khi chọn hành động.
- \(A_t\) là hành động được chọn.
- \(S_{t+1}\) là trạng thái sau chuyển.
- \(O_t\) và \(O_{t+1}\) là những gì tác tử quan sát được ở hai mốc tương ứng.
- \(R_{t+1}\) là số môi trường trả sau hành động vừa chọn.
- \(R_{\max}\) là giới hạn chung của độ lớn mỗi phần thưởng.

Trong ví dụ cờ, phần thưởng chỉ nhận 0 hoặc 1 nên em có thể chọn \(R_{\max}=1\).

#### Định nghĩa lợi tức — L01-3-05

\[
G_t=
\underbrace{R_{t+1}}_{(1)}
+\underbrace{R_{t+2}+\cdots+R_T}_{(2)},
\qquad G_T=0.
\]

- \(T\) là mốc kết thúc lượt.
- Nhóm (1) là phần thưởng nhận ngay sau hành động hiện tại.
- Nhóm (2) là tất cả phần thưởng còn nhận sau đó, kể cả phần thưởng cuối.
- \(G_t\) là tổng của hai nhóm, dùng để đánh giá phần lượt còn lại.
- \(G_T=0\) vì đến mốc kết thúc thì không còn chuyển nào ở phía sau.

Ván thắng cho em ba kết quả:

\[
G_0=0+1=1,\qquad G_1=1,\qquad G_2=0.
\]

Ván thua cho \(G_0=0\).

Hộp \(G_0=R_T\) trên hình đúng với hai ván này vì mọi phần thưởng trước chuyển cuối đều bằng 0.

#### Hệ thức truy hồi — L01-3-07

\[
G_t=R_{t+1}+G_{t+1},
\qquad 0\le t<T,\qquad G_T=0.
\]

- \(G_{t+1}\) là tổng phần thưởng còn lại sau mốc kế tiếp. Khi tính ngược, em đã biết số này.
- \(R_{t+1}\) là khoản cần cộng thêm khi lùi về mốc hiện tại.
- \(t<T\) bảo đảm phía sau vẫn còn một chuyển.
- \(G_T=0\) cung cấp giá trị để bắt đầu tính.

Bảng minh họa cho phép em kiểm tra từng phép cộng:

\[
G_2=0,\qquad G_1=1+0=1,\qquad G_0=0+1=1.
\]

Em nhìn thấy cả nguồn gốc của từng số và nơi kết quả được sử dụng tiếp.

#### Cận của lợi tức — L01-3-08

\[
|G_t|
\leq\sum_{k=t+1}^{T}|R_k|
\leq(T-t)R_{\max}
\leq LR_{\max}.
\]

- \(|G_t|\) đo độ lớn của lợi tức, kể cả khi lợi tức âm.
- \(k\) chạy qua các mốc nhận phần thưởng, từ mốc ngay sau hiện tại tới mốc cuối.
- \(|R_k|\) là độ lớn của từng khoản thưởng.
- Bất đẳng thức đầu cho phép em chặn độ lớn của tổng bằng tổng các độ lớn.
- \(T-t\) là số khoản còn phải cộng trong lượt đang xét.
- Mỗi khoản có độ lớn không quá \(R_{\max}\).
- \(L\) là giới hạn chung về số chuyển của mọi lượt đang xét.

Với ván thắng từ \(p\), em đọc được:

\[
|G_0|=|0+1|=1\leq 2\cdot1.
\]

Số 2 là số lần chọn tối đa của X từ thế cờ này, số 1 ở vế phải là độ lớn tối đa của một phần thưởng.

Em cũng hiểu giới hạn này có thể rộng hơn giá trị thực tế. Công thức không khẳng định X có thể nhận lợi tức bằng 2 trong trò chơi này.

#### Các biểu thức trong bảng ứng dụng — L01-3-09

- **DQN khi đánh giá.** Cộng những thay đổi điểm gốc qua các chuyển thì được điểm cuối trừ điểm đầu, vì các điểm trung gian triệt tiêu khi cộng.
- **TD-Gammon.** Với quy định thưởng trên bảng, thắng được 1 và trước đó không có thưởng khác nên lợi tức ván thắng bằng 1.
- **Robot.** Mỗi lần đi mất 0,1, hút rác được 1. Từ hình robot ở L01-2-06, em nhớ có ba lần đi để tới ô chứa rác, do đó tổng chi phí là 0,3 và lợi tức bằng 0,7.
- **Quảng cáo.** Em hiểu mỗi lần bấm đóng góp 1. Vì sao lợi tức của một lượt lại cộng qua “mọi lượt ghé” thì **không rút ra được từ trang chiếu (L01-3-09)**.

---

## Đánh giá chung sau chỉnh sửa

**Bản này đã giải quyết được phần lớn những vấn đề quan trọng của lần nhận xét trước.** Đặc biệt, sinh viên hiện có thể tự đọc hình, tự tính lợi tức ngược và tự giải thích bất đẳng thức về cận mà không cần người giảng bổ sung một bước toán học.

Ba cải thiện có giá trị nhất là:

1. **L01-3-08** đã phân biệt được độ dài thực tế của một lượt với giới hạn chung của mọi lượt, cả trong hình lẫn công thức.
2. **L01-3-07** đã thể hiện được sự phụ thuộc giữa các phép tính liên tiếp.
3. **L01-3-09** đã cho thấy đầy đủ những nước đi tiếp theo sau mỗi lựa chọn của O.

Những việc còn cần ưu tiên tập trung ở cách xác định phạm vi của một lượt trong ứng dụng, cách phân bổ khái niệm mới và trình tự đưa ứng dụng thực tế vào mạch.

Tôi sử dụng 11 ảnh hiện tại, `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md` để đối chiếu. Công cụ duyệt không truy cập được trang bài giảng trực tuyến, nên bản đính kèm là căn cứ chấm điểm. Các lớp hình không được đánh dấu lượt bấm riêng trong `mach.md` được đánh giá theo trạng thái cuối, không suy đoán thời điểm xuất hiện.

Cả bài hiện có \(7+14+11+16+4+14+6=72\) trang. Các đề xuất dưới đây đều giữ nguyên tổng số trang.

## Đối chiếu với nhận xét lần trước

### Những đề xuất đã thực hiện tốt

**L01-3-01 — Sửa quan hệ thời gian của một chuyển.**

Đã thực hiện đầy đủ phần quan trọng nhất. Mũi tên quan sát mang \(O_{t+1}\), dải thời gian có \(O_t,A_t\) ở đầu và \(R_{t+1},O_{t+1}\) ở cuối. Ngoặc “một chuyển” bao đúng khoảng thời gian cần xét.

Hình hiện nhất quán với L01-2-04. Sinh viên có thể sử dụng lại kiến thức vừa học mà không phải điều chỉnh cách hiểu ký hiệu.

**L01-3-03 — Sửa phi ví dụ về điểm cả ván.**

Đã thay bằng “chỉ ghi tổng” và đổi ví dụ quy định thưởng thành “thắng nhận 1”. Cả hai thay đổi đều đúng hướng. Ba hàng của bảng hiện tương ứng với ba thuộc tính của định nghĩa ở L01-3-02.

**L01-3-05 — Bổ sung điều kiện cho \(G_0=R_T\).**

Đã thêm dòng “thưởng giữa ván 0”. Vấn đề thiếu điều kiện toán học của bản trước về cơ bản đã được giải quyết. Sinh viên có thể hiểu vì sao hai ván cờ chỉ cần nhìn phần thưởng cuối, trong khi bài tập robot phải cộng nhiều khoản.

Vẫn còn một tinh chỉnh về mức độ nổi bật của điều kiện này.

**L01-3-06 — Sửa cách diễn đạt mốc thời gian.**

Đã đổi thành “đã nhận đến mốc 2”. Cách diễn đạt mới chính xác hơn vì \(R_2\) được nhận khi tới mốc 2.

Hai dải ví dụ và phi ví dụ hiện là một trong những hình hiệu quả nhất của mạch.

**L01-3-07 — Vẽ đường truyền kết quả khi tính ngược.**

Đã thực hiện đúng đề xuất về hai mũi tên cong xanh từ kết quả của hàng trước tới ô vàng ở hàng sau.

Đây là chỉnh sửa nhỏ về diện tích nhưng có tác dụng sư phạm lớn. Sinh viên nhìn thấy được phép tính nào cung cấp dữ liệu cho phép tính tiếp theo, kể cả khi chưa quen với hệ thức truy hồi.

**L01-3-08 — Khôi phục đầy đủ giả thiết và chứng minh.**

Đã thực hiện gần như toàn bộ đề xuất trọng tâm của lần trước.

- Tiêu đề nêu rõ điều kiện độ dài lượt bị chặn.
- Giả thiết nói rõ mọi lượt đều thỏa \(T\leq L\).
- Tổng có cận dưới và cận trên chính xác.
- Hình dùng hai ván xuất phát từ cùng thế cờ \(p\).
- Hai độ dài thực tế \(T=2\) và \(T=1\) được đặt dưới cùng giới hạn \(L=2\).
- Dòng chứng minh nhắc cả bất đẳng thức tam giác và số lượng số hạng.
- Ví dụ robot đã bổ sung chi phí cụ thể cho mỗi lần đi.

Đây là **trang tiến bộ nhiều nhất trong vòng chỉnh sửa này**. Vấn đề toán học chính của lần trước đã được giải quyết.

**L01-3-09 — Hoàn thiện cây diễn biến.**

Ba nhánh đã ghi đầy đủ các nước đi tiếp theo. Bàn cờ ở mỗi lá khớp với diễn biến và lợi tức tương ứng.

Dòng kết luận “cần nhiều diễn biến để đánh giá nước 4” cũng đã được thực hiện. Cây này chuẩn bị tốt cho việc đánh giá các nước đi ở L01-4-09.

**L01-3-09 — Phân biệt DQN lúc đánh giá.**

Đã đưa cụm “khi đánh giá” vào cột hệ thống. Nhờ đó, nội dung nhất quán hơn với việc cắt phần thưởng khi học ở L01-5-02.

**L01-3-10 — Làm rõ biến thể robot.**

Đã bổ sung “biến thể robot” vào tiêu đề. Sinh viên có căn cứ để hiểu vì sao đi không tốn điểm trong bài tập dù robot ở L01-3-09 mất 0,1 mỗi lần đi.

### Những đề xuất mới thực hiện một phần

- **L01-3-01.** Khung vàng đã bao nhãn phần thưởng, nhưng chữ vẫn gần chạm hai cạnh.
- **L01-3-04.** Đã có đối chiếu với quảng cáo thưởng ngay, nhưng chưa mô tả đủ một tình huống quảng cáo để sinh viên tự giải thích tiêu chí phân loại.
- **L01-3-05.** Điều kiện để lợi tức bằng thưởng cuối đã xuất hiện, nhưng nằm ngoài hộp xanh và có cỡ chữ nhỏ hơn nhiều so với kết luận.
- **L01-3-06.** Câu hỏi và lời giải đã tách đúng lượt bấm theo văn bản. Chưa xác nhận được lớp hình chứa đáp án có được giữ lại đến lượt bấm 3 hay không.
- **L01-3-08.** Ví dụ robot đã chính xác hơn nhờ có chi phí từng bước. Động cơ xét cận và vấn đề phải giải khi lượt không kết thúc vẫn có thể diễn đạt rõ hơn.
- **L01-3-09.** Dòng robot có kết quả đúng, nhưng con số 0,3 vẫn yêu cầu nhớ lại hình ở mạch 2.
- **L01-3-09.** Đã thay cách diễn đạt dòng quảng cáo, song chưa xử lý được vấn đề về đơn vị của lượt.

### Những đề xuất chưa thực hiện

- **L01-3-03, L01-3-04.** Chưa phân bố lại định nghĩa lượt và phần thưởng trễ để mỗi trang chỉ giới thiệu một khái niệm mới.
- **L01-3-03 đến L01-3-09.** Chưa đưa một ứng dụng thực tế có nguồn lên trước phần tính chất toán học.
- **L01-3-10.** Chưa thêm hình bốn chuyển cho bài tập. Đây là lựa chọn có thể giữ nguyên vì đề đã đủ dữ kiện.

---

## Những điểm cần sửa, theo mức độ ưu tiên

### 1. L01-3-04 và L01-3-09 — Xác định rõ một lượt quảng cáo

**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Mạch dẫn dắt, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.

Đây là vấn đề nội dung quan trọng nhất còn lại.

L01-3-04 dùng quảng cáo để minh họa phần thưởng ngay. L01-3-09 quy định bấm nhận 1, khác nhận 0, rồi ghi lợi tức là “tổng lần bấm mọi lượt ghé”.

Trong khi đó, L01-6-08 sử dụng quảng cáo để minh họa bài toán mỗi lượt có một lần lựa chọn và các lượt độc lập.

Một sinh viên có thể hiểu theo hai cách.

- Một lượt là một lần hiện quảng cáo. Khi ấy lợi tức của lượt chỉ có thể bằng 0 hoặc 1.
- Một lượt gồm nhiều lần hiện quảng cáo. Khi ấy cần có quy định về thời điểm bắt đầu, kết thúc và phạm vi cộng.

Hai cách đặc tả đều có thể phù hợp với những bài toán khác nhau. Hiện tại người đọc phải tự chọn cách hiểu.

**Đề xuất dùng thống nhất trường hợp một lượt có một lần hiện quảng cáo**, vì cách này đồng thời giải thích được phần thưởng ngay và chuẩn bị cho L01-6-08.

Ở L01-3-04, thay dòng phi ví dụ bằng:

> Quảng cáo hiện một lần, biết ngay có bấm hay không.

Ở L01-3-09, sửa ba ô tương ứng thành:

- Hệ thống ghi “Quảng cáo, một lần hiện”.
- Phần thưởng ghi “bấm 1, khác 0”.
- Lợi tức ghi “bằng phần thưởng”.

Nếu muốn đề cập tổng số lần bấm qua nhiều lượt, nên dành đại lượng đó cho mục tiêu đánh giá qua nhiều lần lựa chọn.

Nguồn ứng dụng có thể dùng [Lykouris, Mirrokni và Paes Leme (2020), *Bandits with Adversarial Scaling*](https://proceedings.mlr.press/v119/lykouris20a/lykouris20a.pdf), phần mở đầu mô tả việc chọn một quảng cáo cho một lần xem trang và quan sát người dùng có bấm hay không.

### 2. L01-3-03 và L01-3-04 — Tách khái niệm lượt khỏi phần thưởng trễ

**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Mạch dẫn dắt.

L01-3-04 đang yêu cầu sinh viên tiếp nhận đồng thời:

- Khái niệm lượt và mốc kết thúc \(T\).
- Khái niệm phần thưởng trễ.
- Quan hệ giữa một hành động trước và kết quả sau.
- Sự khác nhau giữa phản hồi ngay và phản hồi trễ.

Việc hiện dần đã giúp giảm tải khi nghe giảng. Tuy nhiên, trang vẫn có hai khái niệm mới, vượt giới hạn một phần tử mới.

Câu “Lượt (episode): tới khi kết thúc ở \(T\)” cũng chưa cho biết một lượt gồm những gì và được tính từ đâu.

**Phương án chỉnh sửa trong hai trang hiện có**

#### L01-3-03

Dùng dãy phần thưởng của ván thắng làm ví dụ chung cho cả bảng. Rút ba phi ví dụ thành những cụm ngắn, mỗi cụm đi kèm thuộc tính bị thiếu.

- “Ô 9 đúng” — số thực.
- “Bỏ trống chuyển đầu” — mỗi chuyển một số.
- “X tự cộng điểm” — quy định của bài toán.

Bỏ các ví dụ lặp ở cột đầu, giữ một dòng \(R_1=0,R_2=1\) của ván thắng. Dùng phần diện tích tiết kiệm được để giới thiệu lượt.

> **Định nghĩa.** Lượt (episode) gồm các chuyển từ đầu tới mốc kết thúc \(T\).

#### L01-3-04

Giữ nguyên hai hàng bàn cờ, hai thẻ \(T\), hai phần thưởng đầu bằng 0 và mũi tên đứt quay về ô 4.

Phần chữ chỉ cần tập trung vào thời điểm phản ánh kết quả.

> **Định nghĩa.** Phần thưởng trễ (delayed reward) phản ánh đóng góp của hành động trước.
>
> Quảng cáo hiện một lần, biết ngay có bấm hay không.

Hình đã kể được phần còn lại.

Cách phân bố này giúp sinh viên trả lời lần lượt hai vấn đề. Trước hết là đâu là một lượt hoàn chỉnh. Sau đó là tại sao phải nhìn xa hơn phần thưởng của chuyển hiện tại.

### 3. L01-3-08 — Nối cận toán học với vấn đề cần giải

**Tiêu chí bị trừ:** Ý đồ của mạch, Mạch dẫn dắt, Từ lý thuyết đến thuật toán.

Tôi không còn trừ điểm trang này vì thiếu giả thiết hay thiếu chứng minh. Hai vấn đề đó đã được sửa.

Điều còn thiếu nằm ở động cơ sư phạm.

Sau L01-3-07, sinh viên vừa biết cách tính lợi tức. Sang L01-3-08, sinh viên lập tức gặp một chuỗi bất đẳng thức. Các em có thể hiểu từng dấu bất đẳng thức nhưng chưa chắc đã hiểu tại sao cần quan tâm đến độ lớn của tổng.

Ví dụ robot ở lượt bấm cuối mới cung cấp động cơ ấy.

**Đề xuất giữ nguyên công thức, thay cách dẫn vào bằng hình.**

Trên hai hàng ô phần thưởng hiện có:

- Giữ ngoặc chung \(L=2\).
- Tô nhẹ bốn ô trống trên bàn \(p\).
- Đặt nhãn ngắn “tối đa hai khoản” cạnh ngoặc.
- Thêm nhãn “mỗi khoản tối đa 1” bên dưới hai ô thưởng, hoặc biểu diễn bằng một chú thích gắn trực tiếp vào ô.

Sinh viên sẽ nhìn thấy phép nhân trước khi đọc chứng minh.

Có thể tận dụng khoảng trắng phía trên bên phải để đặt một dải nhỏ minh họa robot. Dải gồm ba ô ghi \(-0{,}1\), tiếp sau là dấu ba chấm và một đường kéo dài. Không cần thêm một phép tính tay.

Dòng lưu ý hiện tại:

> robot đi mãi, mỗi lần −0,1: không còn cận.

Có thể thay bằng:

> **Lưu ý:** Robot đi mãi, mỗi lần mất \(0{,}1\). Tổng giảm mãi.

Hoặc, nếu ưu tiên dẫn sang vấn đề của học phần:

> **Lưu ý:** Lượt không kết thúc có thể cần định nghĩa lại lợi tức.

Tôi ưu tiên phối hợp hình robot với câu thứ hai. Hình giải thích hiện tượng, câu chữ nêu vấn đề còn phải giải.

Điều này nối trực tiếp với hệ quả H1 ở L01-6-07 và L01-6-09 mà không phải giới thiệu thêm công cụ toán học.

#### Một tinh chỉnh toán học có ích

Dòng thay số hiện tại đã đúng:

\[
|G_0|=|0+1|=1\leq2\cdot1.
\]

Nếu muốn cho sinh viên đối chiếu trực tiếp với từng bất đẳng thức, có thể thay bằng:

\[
|G_0|=|0+1|\leq |0|+|1|\leq 2\cdot1.
\]

Vẫn chỉ sử dụng một khối công thức hiển thị cho ví dụ.

Tôi không trừ thêm điểm cho chi tiết này vì trang hiện tại đã đủ để tự suy ra kết quả.

### 4. L01-3-09 — Làm cho bảng ứng dụng tự đọc được

**Tiêu chí bị trừ:** Trực quan hóa, Liên kết ví dụ–toán.

Bảng đã có bốn hệ thống, mỗi hệ thống minh họa được một khía cạnh có ích. Tuy nhiên, mức độ tự giải thích giữa các hàng chưa đồng đều.

#### Robot

Hiện tại:

\[
1-0{,}3=0{,}7.
\]

Người đã nhớ L01-2-06 có thể suy ra ba lần đi. Người chỉ nhìn trang so sánh phải tìm lại nguồn gốc của 0,3.

Nên thay bằng:

\[
1-3\cdot0{,}1=0{,}7.
\]

Chỉ thêm một thừa số nhưng làm rõ hoàn toàn đường tính. Đây vẫn là một dòng kết quả của ví dụ phụ, phù hợp TB25.

Có thể ghi “Robot, đi ba lần” ở cột đầu nếu không muốn tăng chiều rộng công thức.

#### DQN

Cụm “đổi điểm gốc” tương đối ngắn nhưng dễ bị hiểu là thao tác thay đổi hệ thống tính điểm.

Đề xuất dùng “mức tăng giảm điểm” hoặc “thay đổi điểm gốc”. Cột lợi tức giữ “điểm cuối trừ điểm đầu”.

Có thể tô cùng màu hai cụm liên quan đến điểm gốc để người đọc nhận ra đại lượng được cộng qua các chuyển.

#### TD-Gammon

Dòng này đã đủ rõ trong phạm vi cách mã hóa dùng để minh họa. Nếu cần giảm mật độ bảng, đây là hàng có thể rút gọn vì tính chất chỉ thưởng khi thắng đã được thể hiện đầy đủ trong ví dụ Tic-tac-toe.

#### Cây diễn biến sau X đánh ô 4

Các nhánh hiện đã đúng và đủ thông tin. Tuy nhiên, dấu sao “một cách đi tiếp” chỉ gắn với nhánh giữa, trong khi nhánh trên sau O đánh ô 1 cũng còn hai lựa chọn của X.

Có thể chuyển chú thích thành một dòng chung đặt dưới cả cây:

> Các nhánh minh họa cách đi tiếp.

Hoặc gắn dấu sao vào cả hai nhánh còn hành động tiếp theo của X.

Đây là một tinh chỉnh giúp sinh viên tránh hiểu rằng mỗi nước đáp của O tự nó xác định duy nhất kết quả của ván.

### 5. L01-3-05 — Đặt điều kiện và kết luận trong cùng một hình

**Tiêu chí bị trừ:** Trực quan hóa.

Ở lần trước, hộp xanh thiếu điều kiện. Lần này điều kiện đã có nhưng độ nổi bật vẫn lệch.

Trong ảnh, \(G_0=R_T\) nằm trong một hộp lớn màu xanh. Dòng “thưởng giữa ván 0” nằm dưới hộp bằng chữ nhỏ hơn đáng kể.

Sinh viên chép bài nhanh có thể chỉ chép phần trong hộp.

**Đề xuất đưa cả hai thành phần vào cùng một hộp:**

> Giữa ván thưởng 0 nên \(G_0=R_T\).

Một cách trực quan hơn là nối phần thưởng 0 ở giữa ván với dòng điều kiện, rồi tô viền phần thưởng cuối của mỗi hàng bằng cùng màu.

Hình sẽ cho thấy ngay vì sao tổng phần thưởng trong hai ván cụ thể bằng phần thưởng cuối. Điều kiện của trường hợp riêng được gắn với chính các số liệu tạo ra nó.

Nên giữ nguyên công thức tổng quát phía dưới, đặc biệt là hai ngoặc phân biệt khoản ngay sau và phần còn lại. Đây là bố cục chuẩn bị rất tốt cho L01-3-07.

### 6. L01-3-01 và L01-3-06 — Hai tinh chỉnh về khả năng đọc hình

**Tiêu chí liên quan:** Trực quan hóa, Mạch dẫn dắt.

#### L01-3-01

Khung vàng của phần thưởng vẫn còn hẹp. Chữ “phần thưởng” gần chạm hai cạnh và đường mũi tên nằm sát chân chữ.

Có thể dịch hai khối tác tử và môi trường ra xa nhau một chút, nới vùng dành cho ba mũi tên. Khoảng trắng hai bên hình còn đủ lớn để làm việc này mà không phải thu nhỏ chữ.

Phần dải thời gian trong khối tác tử nên giữ nguyên.

#### L01-3-06

Trình tự phần chữ đã tốt:

- Bấm 2 hiện câu hỏi.
- Bấm 3 hiện lời giải.

Cần kiểm tra trong bản trình chiếu thực tế rằng tại lượt bấm 2, hình chưa hiện đồng thời \(G_2=0\), dấu gạch đỏ thứ hai và bất đẳng thức chứa \(G_2\).

Nếu cả ba xuất hiện ở lượt bấm 3 thì trang này đã đạt yêu cầu. Tôi không trừ điểm vì chưa có bằng chứng về việc lộ đáp án sớm.

### 7. L01-3-10 — Giữ bài tập hiện tại

Bài tập cuối mạch phù hợp với mục tiêu tính lợi tức ngược, đồng thời kiểm tra được lỗi khái quát hóa từ hai ván cờ.

Tôi kiểm tra độc lập theo dãy phần thưởng đã cho:

\[
(R_1,R_2,R_3,R_4)=(0,-1,0,1).
\]

Các lợi tức theo thứ tự mốc thời gian là:

\[
(G_0,G_1,G_2,G_3,G_4)=(0,0,1,1,0).
\]

Câu (b) có đáp án là các mốc 0 và 1, vì khoản phạt còn nằm trong phần tổng phía sau hai mốc này.

Đáng chú ý, sinh viên có thể tính đúng câu (a) bằng thao tác máy móc nhưng vẫn phải hiểu mốc thời gian để giải thích câu (b). Đây là một bài tập kiểm tra khái niệm tốt.

**Không cần đưa lời giải lên mặt trang.**

Nếu muốn tăng tính trực quan, có thể thay dòng dãy số bằng một trục bốn chuyển có năm mốc. Trên mỗi mũi tên ghi lần lượt \(0,-1,0,1\), đặt biểu tượng ghế ở chuyển thứ hai và biểu tượng hút rác ở chuyển cuối. Không vẽ sẵn các ngoặc lợi tức.

Đây là đề xuất tùy chọn, không tính điểm trừ.

---

## Mạch dẫn dắt và trình tự nội dung

### Những đoạn đã liền mạch

**L01-2-10 → L01-3-01.** Mạch trước đặt ra nhu cầu gộp phần thưởng để đánh giá cả ván. Mạch này bắt đầu bằng việc xác định chính xác phần thưởng trên từng chuyển.

**L01-3-01 → L01-3-02 → L01-3-03.** Bài toán ghi kết quả thành số được cụ thể hóa bằng bảng thưởng, khái quát thành định nghĩa rồi kiểm tra bằng phi ví dụ. Trình tự hợp lý.

**L01-3-04 → L01-3-05.** Đây là đoạn dẫn dắt tốt nhất. Hai ván có cùng phần thưởng đầu nhưng kết quả khác nhau tạo ra nhu cầu tự nhiên về lợi tức. Việc chuyển hình bàn cờ thành hai trục thời gian ở trang sau giúp sinh viên tập trung vào đại lượng toán học.

**L01-3-05 → L01-3-06 → L01-3-07.** Sinh viên học định nghĩa, tự kiểm tra phạm vi của tổng, rồi nhận ra phần tổng còn lại có thể được dùng lại. Hệ thức truy hồi xuất hiện có lý do và có cách thực hiện cụ thể.

**L01-3-09 → L01-4-01.** Cùng một nước đi có thể dẫn đến nhiều lợi tức, trong khi tác tử phải lựa chọn trước khi biết lợi tức. Đây là điểm nối tự nhiên tới chính sách và hàm giá trị.

### Những chỗ còn lệch trình tự

#### L01-3-04 — Hai khái niệm mới trên cùng một trang

**Tiêu chí bị trừ:** Mạch dẫn dắt.

Việc tách lượt và phần thưởng trễ bằng lượt bấm chưa giải quyết hoàn toàn giới hạn một phần tử mới. Nên chuyển định nghĩa lượt sang L01-3-03 như phương án đã nêu.

#### L01-3-07 → L01-3-08 — Thiếu một lý do chuyển từ cách tính sang cận

**Tiêu chí bị trừ:** Mạch dẫn dắt.

Đây là chỗ chuyển đột ngột nhất còn lại trong phần toán học.

Có thể dẫn bằng trực giác số khoản phải cộng tăng theo độ dài lượt. Hình hai hàng có số ô khác nhau ở L01-3-08 đã đủ nguyên liệu để làm việc này.

#### L01-3-09 — Ứng dụng thực tế có nguồn xuất hiện muộn

**Tiêu chí bị trừ:** Mạch dẫn dắt.

Theo trình tự NT-RL-14, ứng dụng thực tế có nguồn nên xuất hiện sau ví dụ và trước các tính chất của bài toán.

Hiện tại, bảng ứng dụng có nguồn xuất hiện sau hệ thức truy hồi và cận lợi tức. Đây vẫn là điểm chưa xử lý từ vòng trước.

Tôi đề xuất **giữ nguyên vị trí L01-3-09** vì cây phân nhánh ở đây có chức năng kết nối rất tốt với mạch 4. Đưa một ứng dụng có nguồn lên sớm bằng cách tận dụng chính phi ví dụ quảng cáo ở L01-3-04.

Sau khi chuyển định nghĩa lượt sang L01-3-03, L01-3-04 có thể dành hai dòng cho quảng cáo một lần hiện và nguồn Lykouris và cộng sự (2020). Phần minh họa chỉ cần hai kết quả bấm hoặc không bấm.

Như vậy, ứng dụng xuất hiện trước tính chất toán học, còn bảng L01-3-09 giữ vai trò so sánh tổng hợp.

---

## Từ khái niệm đến bài toán con

Theo cách chấm dành cho bài khái niệm, tôi xét liệu sinh viên có nhận ra công việc còn phải giải sau mỗi nội dung hay không.

### L01-3-01 đến L01-3-03 — Chọn phần thưởng để biểu diễn mục tiêu

Sinh viên đã biết phần thưởng do bài toán quy định và X không được tự cộng điểm.

Bài toán con nảy sinh là người thiết kế phải chọn phần thưởng thế nào để hành vi có lợi tức cao phù hợp với mục tiêu thực sự.

Liên hệ này đã có cơ sở tốt, đặc biệt khi đối chiếu với L01-6-03 đến L01-6-05 về thay đổi mã hóa kết quả và phần thưởng đặt sai.

**Mức độ thực hiện tốt.**

### L01-3-04 — Xác định đóng góp của hành động trước

Mũi tên từ phần thưởng cuối quay về X đánh ô 4 giúp sinh viên nhận ra kết quả có thể liên quan đến những hành động trước đó.

Bài toán con là xác định hành động nào đã góp phần tạo ra kết quả muộn. Đây là vấn đề gán công đã được nêu ở L01-2-10 và được sử dụng lại ở L01-6-09.

Có thể đổi nhãn “góp vào thắng” thành “nước 4 góp phần” để chủ thể của đóng góp hiện rõ hơn. Hình hiện tại đã đủ tốt, không cần thêm một hộp câu hỏi.

**Mức độ thực hiện tốt.**

### L01-3-05 và L01-3-06 — Đánh giá phần còn lại của lượt

Việc đặt các ngoặc khác nhau trên cùng một dãy phần thưởng cho thấy cùng một ván có thể có nhiều lợi tức tùy mốc đang xét.

Đây là cơ sở để sau đó đánh giá một trạng thái bằng lợi tức nhận được từ trạng thái ấy.

**Mức độ thực hiện rất tốt.**

### L01-3-07 — Đánh giá khi chưa biết kết quả cuối

Dòng “cần ván đã kết thúc” nêu được giới hạn của cách tính vừa học.

Bài toán con tiếp theo là đánh giá một tình huống khi ván còn đang diễn ra. Sinh viên có thể nhận ra nhu cầu đó từ việc X phải lựa chọn trước khi biết toàn bộ kết quả.

Không cần bổ sung thuật toán học hay công thức ước lượng ở đây.

**Mức độ thực hiện tốt.**

### L01-3-08 — Định nghĩa lợi tức khi không có giới hạn độ dài

**Tiêu chí bị trừ:** Từ lý thuyết đến thuật toán.

Sinh viên hiện đã có đủ căn cứ để hiểu tại sao tổng phần thưởng có thể tăng hoặc giảm mãi khi số chuyển không bị chặn.

Điều còn thiếu là một phát biểu ngắn về công việc phát sinh từ giới hạn này. Đề xuất thay dòng lưu ý theo phương án tại mục 3 sẽ nối trực tiếp kết quả toán học với bài toán định nghĩa lợi tức cho những quá trình kéo dài vô hạn.

**Mức độ thực hiện khá, cần hoàn thiện câu kết.**

### L01-3-09 — Đánh giá một nước đi qua nhiều diễn biến

Cây ba nhánh đã cho thấy cùng một nước đầu có thể cho các lợi tức khác nhau.

Sinh viên có cơ sở đặt ra hai vấn đề tiếp theo.

- X sẽ đi tiếp theo quy tắc nào?
- Làm thế nào tổng hợp lợi tức của nhiều diễn biến thành một đánh giá chung?

Hai vấn đề này dẫn thẳng tới chính sách và kỳ vọng của lợi tức.

**Mức độ thực hiện rất tốt.**

---

## Kiểm tra mật độ và hình thức

Các nhận xét dưới đây dựa trên đếm sơ bộ văn bản trong `mach.md`. Không có `deck_lint.py` trong thư mục được cung cấp nên tôi không coi các con số ước lượng là kết quả kiểm tra chính thức.

### L01-3-03 — Bảng vẫn hơi dày

**Tiêu chí bị trừ:** Mạch dẫn dắt.

Đếm sơ bộ được khoảng 43 đơn vị khi tính tiêu đề cột và công thức nội dòng. Trang có nguy cơ vượt trần 40.

Phương án dùng một ví dụ chung cho ba phi ví dụ sẽ giảm số từ lặp, đồng thời tạo chỗ để chuyển định nghĩa lượt từ L01-3-04 sang.

### L01-3-04 — Tiêu đề và khối chữ

**Tiêu chí bị trừ:** Trực quan hóa.

Tiêu đề hiện xuống hai dòng, phần chữ bên trái phải ngắt dòng nhiều lần. Trong khi đó, ý chính đã được thể hiện rõ bằng hai thẻ \(R_1=0\) trên hình.

Có thể rút tiêu đề thành:

> **Hai nước cùng nhận 0, kết quả khác nhau**

Tiêu đề mới vẫn nói đúng về hai diễn biến đang minh họa, tiết kiệm một dòng và giúp người đọc tìm ngay hai số 0 trên hình.

### L01-3-08 — Bố cục còn khoảng trống có thể tận dụng

Phần trên bên phải đang trống khá nhiều, trong khi dòng lưu ý về robot phía dưới bị ngắt trước dấu hai chấm.

Có thể chuyển minh họa robot lên vùng trống, dùng phần dưới cho chứng minh. Cách này giúp trang có hai vùng trực quan rõ ràng, một bên là trường hợp số chuyển bị chặn, bên kia là tình huống có thể đi kéo dài.

### L01-3-09 — Bảng so sánh sát trần

**Tiêu chí bị trừ:** Trực quan hóa.

Trang có bảng bốn hàng, cây ba nhánh, kết luận và nguồn. Đếm sơ bộ phần chữ cho thấy trang sát trần 60, tùy cách bộ kiểm tra xử lý các số trong ô bảng và dòng nguồn.

Các nhãn nước đi ở bên phải hiện nhỏ so với chữ trong bảng. Mắt người đọc dễ dừng lại ở bảng trong khi cây mới là thành phần quan trọng nhất để dẫn sang mạch sau.

Nên rút hàng quảng cáo, gộp những từ lặp ở cột phần thưởng, cân đối lại chiều rộng hai vùng và dành thêm diện tích cho cây. Không cần giảm cỡ chữ.

### L01-3-00 và L01-3-10 — Giữ nguyên cấu trúc

Trang tiêu đề mạch có năm cụm kiến thức đúng vai trò của bìa mạch. Không cần thêm câu dẫn.

Trang bài tập có dữ kiện đầy đủ, hai yêu cầu khác nhau về mức độ hiểu và không trình bày lời giải. Nên giữ nguyên vị trí cuối mạch.

---

## Thứ tự chỉnh sửa nên ưu tiên

Nếu chỉ thực hiện thêm một vòng chỉnh sửa ngắn, tôi đề xuất theo thứ tự sau.

1. **L01-3-04, L01-3-09.** Thống nhất quảng cáo một lượt một lần hiện, làm rõ phần thưởng ngay và lợi tức tương ứng.
2. **L01-3-03, L01-3-04.** Chuyển định nghĩa lượt sang trang trước, rút bảng phi ví dụ và đưa nguồn ứng dụng quảng cáo vào sớm.
3. **L01-3-08.** Giữ nguyên toán học, bổ sung động cơ trực quan và câu kết dẫn tới việc định nghĩa lại lợi tức.
4. **L01-3-05, L01-3-09.** Đưa điều kiện vào hộp xanh, làm rõ ba lần đi của robot và phạm vi các nhánh minh họa.
5. **L01-3-01, L01-3-06.** Nới khung phần thưởng và kiểm tra thời điểm hiện đáp án.

Nên bảo toàn hai hình ở L01-3-07 và L01-3-08. Đây là hai thành quả đáng giá nhất của vòng chỉnh sửa hiện tại.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ có thể khắc phục bằng cách vi phạm luật cố định của học phần.

Các vấn đề còn lại đều có thể xử lý trong 11 trang hiện có, không cần bổ sung thuật toán, thêm ví dụ tính tay đầy đủ hoặc tăng tổng số trang.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9. Kể lại được mục đích từ phần thưởng từng chuyển tới đánh giá nhiều diễn biến, còn động cơ xét cận ở L01-3-08 chưa thật trực tiếp. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9. Sinh viên tự giải thích được phần thưởng, lợi tức và cách tính ngược, còn thiếu căn cứ xác định một lượt quảng cáo ở L01-3-04 và L01-3-09. |
| Mạch dẫn dắt | 8 | Mốc 8. Đoạn từ phần thưởng trễ tới truy hồi rất liền mạch, còn hai khái niệm mới tại L01-3-04 và ứng dụng có nguồn xuất hiện muộn ở L01-3-09. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9. Hình tính ngược và hình cận đã tự giải thích được quá trình, còn điều kiện trong hộp L01-3-05 và mật độ bảng L01-3-09 cần tinh chỉnh. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9. Các công thức chính đã gắn được từng số hạng với ví dụ cờ, riêng phạm vi cộng của quảng cáo và nguồn gốc số 0,3 ở L01-3-09 chưa tự đọc được trọn vẹn. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9. L01-3-07 và L01-3-08 đều có trực giác trên ví dụ, giả thiết, lập luận toán học và phép tính kiểm tra đầy đủ. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9. Các khái niệm đã dẫn được tới gán công và đánh giá nhiều diễn biến, còn L01-3-08 cần nêu rõ vấn đề phát sinh khi lượt không kết thúc. |
