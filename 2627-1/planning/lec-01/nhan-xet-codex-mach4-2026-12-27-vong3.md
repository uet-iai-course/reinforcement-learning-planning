# Nhận xét của Codex: mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01 (2026-12-27)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `ea55c5a` cộng thay đổi chưa commit; 16 trang (L01-4-00, L01-4-01, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-4-11, L01-4-12, L01-4-13, L01-4-14, L01-4-15).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach4-2026-12-26-vong2.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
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
# Nhận xét mạch 4 — Chính sách, hàm giá trị và mô hình

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở mạch trước, tôi biết cách tính lợi tức của một ván đã chơi, nhưng một ván chưa đủ để đánh giá một nước đi, trong khi X phải chọn nước trước khi biết kết quả. Vì vậy, tôi cần một quy tắc chọn nước và một cách đánh giá kết quả trung bình khi chơi theo quy tắc ấy. Nếu dự báo được cách môi trường phản hồi, tôi còn có thể so sánh các nước trước khi đánh, nhưng dự báo sai có thể khiến tôi chọn nước kém hơn.

Tôi kể lại được ý đồ này từ L01-3-09, L01-4-01, L01-4-05, L01-4-09 và L01-4-12.

### 2. Các khái niệm và cách sử dụng

#### Chính sách — L01-4-01 đến L01-4-03

**Ý tưởng.** Quy định cách chọn hành động tại mọi trạng thái mà tác tử có thể phải ra quyết định.

Khi đến lượt, X nhìn thế cờ, xác định các ô trống, rồi chọn một ô theo xác suất mà chính sách quy định.

Ở thế cờ \(q\), X có hai lựa chọn.

- \(\pi_u\) chọn đều ô 6 và ô 9.
- \(\pi_w\) ưu tiên nước thắng ngay nên chọn ô 6.
- \(\pi_d\) ưu tiên thắng trước khi chặn nên cũng chọn ô 6.

Nhờ chính sách, X có thể quyết định ngay cả khi chưa biết lợi tức của ván.

Tôi nhận diện được ba phi ví dụ ở L01-4-03. Đánh ô 5 vi phạm luật vì ô đã có quân. Gán xác suất 0,6 cho mỗi ô làm tổng xác suất vượt quá 1. Đánh ô mà O định đánh đòi hỏi biết một thông tin không có trong trạng thái hiện tại.

#### Chính sách ngẫu nhiên và tất định — L01-4-04

**Ý tưởng.** Chính sách tất định dành toàn bộ xác suất cho một hành động tại mỗi trạng thái.

Ở \(q\), hai chính sách \(\pi_w\) và \(\pi_d\) cùng chọn ô 6. Nếu chỉ nhìn thế cờ này, tôi chưa phân biệt được chúng.

Đến \(p\), X không có nước thắng ngay. Khi ấy, \(\pi_w\) chọn đều bốn ô, còn \(\pi_d\) chọn ô 9 để chặn O.

Tôi hiểu vì sao \(\pi_w\) là phi ví dụ của chính sách tất định, dù nó chỉ chọn một ô ở \(q\). Chỉ cần có một trạng thái mà chính sách có thể chọn nhiều hành động là đủ để loại tính tất định.

Tôi cũng hiểu vì sao chính sách tất định nằm trong tập chính sách ngẫu nhiên. Cách chọn chắc chắn một hành động vẫn biểu diễn được bằng một phân phối xác suất.

**Không rút ra được từ trang chiếu** (L01-4-01, L01-4-04) một cách chắc chắn \(\pi_d\) xử lý thế nào khi có hai nước cùng thắng ngay. Cụm “thắng, chặn, ô nhỏ nhất” có thể được hiểu là chỉ xét ô nhỏ nhất khi không thắng được và cũng không cần chặn.

#### Hàm giá trị và cách tính bằng liệt kê — L01-4-05 đến L01-4-08

**Ý tưởng.** Đánh giá một trạng thái bằng lợi tức trung bình khi bắt đầu từ trạng thái ấy và chơi theo một chính sách xác định.

Ở \(q\), tôi có thể tính giá trị bằng cách sau.

1. Liệt kê các diễn biến có thể xảy ra.
2. X đánh ô 6 thì thắng. X đánh ô 9 thì O chỉ còn ô 6 và ván hòa.
3. Xác định khả năng xảy ra của từng diễn biến theo chính sách đang xét.
4. Lấy trung bình lợi tức theo các khả năng ấy.

Chính sách chọn đều cho xác suất thắng một nửa. Hai chính sách ưu tiên thắng đều bảo đảm thắng từ \(q\).

Khác với việc tính lợi tức ở mạch 3, bây giờ tôi xét cả những ván có thể xảy ra. Nhờ đó, tôi có thể so sánh các chính sách ngay cả khi chưa chơi ván đang xét.

Tôi hiểu hai phi ví dụ ở L01-4-08.

- Nói giá trị của \(q\) bằng một nửa mà không chỉ rõ chính sách là thiếu dữ kiện.
- Phần thưởng 0 ngay sau nước 4 chỉ phản ánh một chuyển. X vẫn có thể thắng về sau.

Hình robot cho tôi thấy giá trị còn có thể biểu thị những đại lượng khác xác suất thắng. Xuất phát càng xa rác thì robot càng tốn chi phí di chuyển, nên giá trị càng thấp.

Tôi cũng hiểu giới hạn của phép liệt kê. Khi có quá nhiều diễn biến, cần tìm cách ước lượng giá trị.

#### So sánh bốn nước đầu ở \(p\) — L01-4-09

**Ý tưởng.** Cố định lần lượt từng nước đầu, xét các phản hồi của O rồi so sánh lợi tức trung bình.

Tôi bắt đầu bằng nước 4 đã gặp ở mạch trước.

- Nếu O đánh ô 1, X thắng bằng ô 6.
- Nếu O đánh ô 6, X không thể thắng.
- Nếu O đánh ô 9, O thắng ngay.

Ba phản hồi có khả năng bằng nhau, nên X thắng trong một phần ba số trường hợp.

Làm tương tự cho các nước khác, tôi thấy ô 1 và ô 6 đều cho xác suất thắng hai phần ba, còn ô 9 cho xác suất thắng bằng 1.

Ở đây có hai câu hỏi khác nhau mà tôi đã phân biệt được.

- Nếu được quyết định nước đầu, tôi nên chọn ô nào? Ô 9.
- Nếu bắt buộc chơi theo một chính sách đã cho ngay từ đầu, tôi thắng với xác suất bao nhiêu? Chính sách chọn đều ở \(p\) cho hai phần ba, chính sách chặn ở ô 9 cho 1.

Tôi có thể nhớ lại L01-1-06, nơi X đánh ô 9 tạo ra hai đe dọa. O chỉ chặn được một trong hai nên X vẫn có nước thắng.

**Không rút ra được từ trang chiếu** (L01-4-09), nếu chỉ nhìn cây đang trình bày, nước tiếp theo nào của X tạo ra từng số 1 trong hàng X 9. Tôi phải dựng lại bàn cờ \(p\) từ mạch trước. Đây cũng là chỗ tôi cần kiểm tra để hiểu vì sao đổi từ cách chơi tiếp theo \(\pi_w\) sang \(\pi_d\) vẫn cho kết quả bằng 1.

#### Mô hình — L01-4-10, L01-4-11

**Ý tưởng.** Dự báo môi trường sẽ phản hồi thế nào sau khi tác tử thực hiện một hành động.

Ở \(p\), X định đánh ô 4. Mô hình cho biết O có thể đánh ô 1, 6 hoặc 9, mỗi khả năng chiếm một phần ba.

Nếu O đánh ô 1, X nhận thưởng 0 và chuyển tới \(q\). Nếu O đánh ô 9, X cũng nhận thưởng 0 nhưng ván kết thúc. Như vậy, chỉ biết phần thưởng chưa đủ để dự báo trạng thái tiếp theo.

Tôi phân biệt được ba thành phần của tác tử trên L01-4-11.

- Chính sách cho biết X chọn gì.
- Hàm giá trị cho biết X kỳ vọng nhận được bao nhiêu từ một trạng thái.
- Mô hình cho biết điều gì có thể xảy ra ngay sau một hành động.

Hai thành phần đầu là phi ví dụ của mô hình vì đầu ra của chúng không mô tả phản hồi một bước của môi trường.

Mô hình có thể được cho sẵn hoặc được học bằng cách quan sát các ván đã chơi. Hình “đếm nước O” cho tôi ý tưởng ghi lại những lần O trả lời theo từng cách để dự báo những lần sau.

#### Lập kế hoạch và hậu quả của mô hình sai — L01-4-12

**Ý tưởng.** Dùng mô hình xét trước các diễn biến rồi dựa vào kết quả dự báo để lựa chọn hành động.

Tôi xét lần lượt bốn nước của X, dùng mô hình để dự báo nước đáp của O, xem X có thể thắng sau đó hay không, rồi chọn nước có kết quả dự báo tốt nhất.

Nếu mô hình cho rằng O luôn đánh ô nhỏ nhất, cả bốn nước đều được dự báo là thắng. Khi các kết quả bằng nhau, X chọn ô nhỏ nhất, tức ô 1.

Nhưng O thật có thể đánh ô 9 và thắng ngay. Mô hình đã bỏ sót khả năng này. Vì vậy, X chỉ thắng với xác suất hai phần ba, trong khi ô 9 bảo đảm thắng.

Tôi hiểu rằng một quyết định có thể hợp lý theo mô hình mà vẫn kém khi thực hiện trong môi trường thật.

Trang cho biết tra bảng đã học là phi ví dụ của lập kế hoạch. Tôi hiểu trường hợp X tra trực tiếp điểm của các nước rồi chọn nước có điểm cao nhất.

Tuy nhiên, **không rút ra được từ trang chiếu** (L01-4-12) bảng được tra chứa thông tin gì. Nếu đó là bảng xác suất O đáp mà X vừa học ở trang trước, tôi vẫn có thể dùng bảng ấy để xét trước.

#### Có mô hình và phi mô hình — L01-4-13

**Ý tưởng.** Có thể lựa chọn hành động bằng cách xét trước với mô hình, hoặc sử dụng những đánh giá đã học trực tiếp từ kinh nghiệm.

AlphaGo có mạng đề xuất nước, mạng đánh giá và luật cờ vây để xét trước. DQN có đánh giá về lợi tức kỳ vọng của từng lệnh và khi khai thác thì chọn lệnh tốt nhất.

Tôi hiểu DQN là ví dụ của cách tiếp cận phi mô hình vì bảng ghi hệ thống này không có mô hình môi trường.

Nhưng **không rút ra được từ trang chiếu** (L01-4-11, L01-4-13) tiêu chí phân loại chỉ từ cụm “học từ tương tác”. Mô hình ở L01-4-11 cũng có thể học từ tương tác. Tôi cần biết tác tử dùng kinh nghiệm để học cái gì và có dùng dự báo phản hồi để xét trước hay không.

#### Ước lượng giá trị, khai thác và thăm dò — L01-4-14, L01-4-15

**Ý tưởng.** Có thể dùng những lần đã chơi để đánh giá một lựa chọn, nhưng chỉ sử dụng lựa chọn đang được đánh giá cao nhất có thể khiến người học thiếu kinh nghiệm về lựa chọn khác.

Bảng tỉ lệ thắng theo từng thế cờ khi X theo \(\pi_w\) là bảng ước lượng giá trị. Nó không chỉ ra nước X phải chọn và cũng không dự báo trạng thái ngay sau một hành động.

Ở bài tập cuối, X giữ ước lượng riêng cho từng nước đầu tại \(p\). X tham lam sử dụng nước đang được đánh giá cao nhất. X thăm dò đôi khi thử nước khác.

Tôi hiểu vấn đề mà bài tập đặt ra nhờ đã biết ô 9 thực sự tốt nhất. Nếu ban đầu X đánh giá thấp ô 9 và không bao giờ thử nó, X có thể thiếu dữ liệu để sửa đánh giá ấy. Thử nước khác giúp thu thập kinh nghiệm, nhưng có thể làm giảm cơ hội thắng trước mắt.

### 3. Ý nghĩa các công thức chính

#### Phân phối xác suất của chính sách — L01-4-01 đến L01-4-03

\[
\pi(a\mid s)\geq 0\quad\forall a\in\mathcal A(s),
\qquad
\sum_{a\in\mathcal A(s)}\pi(a\mid s)=1.
\]

- \(s\) là trạng thái đang xét.
- \(\mathcal A(s)\) là tập các hành động được phép tại trạng thái ấy.
- \(a\) là một hành động trong tập đó.
- \(\pi(a\mid s)\) đo xác suất tác tử chọn hành động \(a\) khi đang ở \(s\).
- Điều kiện thứ nhất loại xác suất âm. Điều kiện thứ hai bảo đảm toàn bộ xác suất được phân bổ cho các hành động hợp lệ.

Tại \(q\), tập hành động là \(\{6,9\}\). Chính sách chọn đều cho tổng \(\tfrac12+\tfrac12=1\). Quy tắc gán 0,6 cho mỗi ô cho tổng 1,2 nên bị loại.

Tôi dùng công thức để kiểm tra một quy tắc chọn hành động.

#### Biểu diễn chính sách tất định — L01-4-04

\[
\pi(a\mid s)=
\begin{cases}
1,&a=\pi(s),\\
0,&a\ne\pi(s).
\end{cases}
\]

\(\pi(s)\) là hành động duy nhất mà chính sách chỉ định tại \(s\). Với mỗi hành động đang xét, tôi kiểm tra nó có trùng với hành động được chỉ định hay không. Nếu trùng, xác suất bằng 1. Nếu khác, xác suất bằng 0.

Ở \(p\), \(\pi_d\) chọn ô 9. Theo thứ tự ô 1, 4, 6, 9, tôi thu được phân phối \(0,0,0,1\).

Phân phối này thỏa mãn cả hai điều kiện ở trang trước. Vì thế, tôi có thể dùng cùng một cách biểu diễn xác suất cho cả chính sách tất định và chính sách ngẫu nhiên.

#### Giá trị của trạng thái — L01-4-06, L01-4-07

\[
v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s].
\]

- \(S_t=s\) giới hạn việc đánh giá vào tình huống tác tử đang ở trạng thái \(s\).
- \(G_t\) là tổng phần thưởng còn nhận từ thời điểm ấy đến hết lượt.
- \(\pi\) xác định cách X lựa chọn những hành động tiếp theo.
- \(\mathbb E_\pi\) lấy trung bình theo khả năng xảy ra của các diễn biến, bao gồm cả cách X chọn và cách O đáp.
- \(v_\pi(s)\) là kết quả dùng để đánh giá trạng thái dưới chính sách đã chọn.

Ở \(q\), tôi đọc được trực tiếp phép thay số.

\[
\begin{aligned}
v_{\pi_u}(q)&=\tfrac12\cdot1+\tfrac12\cdot0=\tfrac12,\\
v_{\pi_w}(q)&=1\cdot1+0\cdot0=1,\\
v_{\pi_d}(q)&=1\cdot1+0\cdot0=1.
\end{aligned}
\]

Trong mỗi tích, số thứ nhất là xác suất xảy ra diễn biến, số thứ hai là lợi tức của diễn biến. Cộng các tích cho tôi giá trị của trạng thái.

#### Vì sao giá trị bằng xác suất thắng — L01-4-08

Với cách thưởng đang dùng, lợi tức bằng 1 khi X thắng và bằng 0 trong các trường hợp còn lại. Kết hợp với công thức kỳ vọng đã học ở L01-1-02, tôi suy ra

\[
v_\pi(s)
=1\cdot\Pr_\pi(\text{thắng}\mid s)
+0\cdot\Pr_\pi(\text{không thắng}\mid s)
=\Pr_\pi(\text{thắng}\mid s).
\]

Tôi hiểu tại sao có thể dùng tỉ lệ thắng để ước lượng giá trị trong ví dụ cờ.

Hình robot cho thấy kết luận này phụ thuộc vào cách thưởng. Các giá trị 0,7, 0,8, 0,9 và 1 phản ánh cả chi phí đi lại lẫn phần thưởng hút rác.

#### Bốn kỳ vọng và hai giá trị tại \(p\) — L01-4-09

Khi đã cố định nước đầu, mỗi nhánh O có xác suất một phần ba. Số 1 hoặc 0 ở cột kết quả biểu thị X có thắng sau khi chơi tiếp hay không.

Ví dụ, với nước 4, tôi tính được

\[
\tfrac13\cdot1+\tfrac13\cdot0+\tfrac13\cdot0=\tfrac13.
\]

Bốn kết quả theo thứ tự ô 1, 4, 6, 9 là

\[
\tfrac23,\quad\tfrac13,\quad\tfrac23,\quad1.
\]

Nếu X theo \(\pi_w\) ngay từ \(p\), mỗi nước đầu có xác suất một phần tư. Ghép bảng ở L01-4-04 với cây ở L01-4-09, tôi tính được

\[
v_{\pi_w}(p)
=\tfrac14\left(\tfrac23+\tfrac13+\tfrac23+1\right)
=\tfrac23.
\]

Đây là hai lần lấy trung bình. Lần đầu theo cách O đáp sau một nước đã chọn. Lần sau theo cách X chọn nước đầu.

Với \(\pi_d\), X luôn chọn ô 9 ở \(p\). Cả ba nước đáp của O đều để lại ít nhất một nước thắng ngay cho X, nên \(v_{\pi_d}(p)=1\).

Trang đã có hai kết quả cuối. Phép thay số cho lần lấy trung bình thứ hai và các nước thắng tiếp theo của X là phần tôi phải tự dựng lại từ những trang khác.

#### Đầu vào và đầu ra của mô hình — L01-4-10, L01-4-11

\[
(S_t,A_t)\longrightarrow(S_{t+1},R_{t+1}).
\]

\(S_t\) là trạng thái hiện tại, \(A_t\) là hành động đang xét. Mô hình dự báo trạng thái tiếp theo và phần thưởng ngay sau hành động. Nếu có nhiều khả năng, mô hình dự báo phân phối của các cặp kết quả ấy.

Ví dụ, từ \(S_0=p\), chọn \(A_0=4\), có xác suất một phần ba chuyển tới \(S_1=q\) và nhận \(R_1=0\).

Tôi dùng đầu ra này để xét các diễn biến tiếp theo khi lập kế hoạch. Kết quả \(G_0=1\) của ván thắng còn phụ thuộc vào nước X đánh sau đó, nên nằm ngoài dự báo một bước trong hình.

---

## Đánh giá chung sau chỉnh sửa

**Bản hiện tại đã giải quyết phần lớn các vấn đề của vòng nhận xét trước.** Đặc biệt, sinh viên đã có thể phân biệt ba thành phần của tác tử bằng chính đầu vào và đầu ra của chúng, đồng thời hiểu tại sao cần đánh giá nhiều diễn biến trước khi quyết định.

Ba thay đổi có giá trị nhất là:

1. **L01-4-11** thay bảng phân loại mô hình bằng hình so sánh trực tiếp ba thành phần.
2. **L01-4-09** nối việc đánh giá từng nước đầu với giá trị của hai chính sách.
3. **L01-4-15** biến bài tập thăm dò thành một tình huống cụ thể mà sinh viên đã biết nước tốt nhất.

Điểm còn yếu tập trung ở ba chỗ. **L01-4-09** chưa cho thấy đầy đủ lý do ô 9 bảo đảm thắng. **L01-4-12** chưa xác định rõ loại bảng được tra trong phi ví dụ. **L01-4-13** chưa đưa ra tiêu chí đủ sắc để phân biệt có mô hình và phi mô hình.

Tôi lấy 16 ảnh hiện tại làm căn cứ chính, đối chiếu công thức và lượt bấm với `mach.md`, kiến thức đã dạy với `cac-mach-khac.md`, các đề xuất cũ với `nhan-xet-truoc.md`. Công cụ duyệt không truy cập được [trang bài giảng trực tuyến](https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/4), nên phần đánh giá hiệu ứng trình chiếu dựa trên mô tả lượt bấm được cung cấp.

Cả bài có 72 trang, gồm 56 trang thuộc các mạch khác và 16 trang của mạch này. Tất cả đề xuất dưới đây giữ nguyên số trang.

## Đối chiếu với nhận xét lần trước

### Những đề xuất đã thực hiện tốt

#### L01-4-03 — Giải thích trực tiếp từng phi ví dụ

**Đã thực hiện đầy đủ.**

Ba lý do “ô 5 có quân”, “tổng bằng 1,2”, “không biết ý định O” đều là bằng chứng cụ thể. Sinh viên có thể dùng chúng để kiểm tra lại ba điều kiện ở L01-4-02.

Trang này hiện đáp ứng tốt khung định nghĩa, ví dụ và phi ví dụ. Có thể giữ nguyên.

#### L01-4-04 — Phân biệt một hành động tại một trạng thái với tính tất định của cả chính sách

**Đã thực hiện gần như đầy đủ.**

Câu cuối “\(\pi_w\): một ô ở \(q\), ngẫu nhiên ở \(p\)” đã tránh được cách diễn đạt dễ gây nhầm lẫn của bản trước.

Trình tự hiện hai bảng rồi mới hiện quan hệ tập hợp đặc biệt phù hợp. Sinh viên có cơ hội tự phát hiện hai chính sách khác nhau trước khi nhìn thấy kết luận phân loại.

Hình hiện tại đủ để giải thích bằng lời vì sao tất định là trường hợp con của ngẫu nhiên.

#### L01-4-06 — Giải thích hai nguồn ngẫu nhiên trong kỳ vọng

**Đã thực hiện tốt.**

Dòng mới “Trung bình theo cách X chọn và cách O đáp” xử lý trực tiếp nguy cơ hiểu \(\mathbb E_\pi\) là chỉ lấy trung bình theo chính sách của X.

Ba chú thích dưới công thức cũng đã được rút gọn hợp lý. L01-4-07 và L01-4-09 lần lượt cho thấy trường hợp chỉ X tạo ngẫu nhiên và trường hợp O cũng tạo ngẫu nhiên.

#### L01-4-08 — Sửa phi ví dụ và làm rõ trạng thái xuất phát của robot

**Đã thực hiện đầy đủ.**

Hai lý do “thiếu chính sách” và “chỉ là thưởng ngay” chính xác, dễ đọc. Nhãn “xuất phát ở mỗi ô” giúp hiểu bốn giá trị đang được so sánh.

Ví dụ phụ vẫn giữ đúng vai trò của một hình kết quả. Không cần tính tay thêm cho robot.

#### L01-4-09 và L01-4-12 — Thống nhất thứ tự bốn nước

**Đã thực hiện đầy đủ.**

Hai hình đều dùng thứ tự 1, 4, 6, 9. L01-4-09 vẫn bắt đầu bằng nước 4 quen thuộc nhưng đặt sẵn ở hàng thứ hai.

Đây là một cải tiến nhỏ về bố cục nhưng có ích khi học. Sinh viên có thể đối chiếu trực tiếp bốn kỳ vọng với bốn thanh biểu diễn xác suất thắng thật ở L01-4-12.

#### L01-4-11 — Thay bảng bằng hình so sánh ba thành phần

**Đã thực hiện rất tốt. Đây là cải tiến lớn nhất của vòng này.**

Hình mới thực hiện gần như trọn vẹn đề xuất cũ.

- Ba hàng nằm trong cùng một khung tác tử.
- Màu sắc nhất quán với các trang trước.
- Chính sách trả về xác suất chọn hành động.
- Hàm giá trị trả về lợi tức kỳ vọng.
- Mô hình trả về ba trạng thái tiếp theo, mỗi trạng thái có xác suất và phần thưởng tương ứng.
- Thẻ “đếm nước O” đưa kinh nghiệm của chính ví dụ cờ vào khái niệm mô hình học được.

Việc thay robot trượt bằng dữ liệu nước đáp của O còn giúp nối L01-4-11 với L01-4-12. Sinh viên không phải chuyển sang một tình huống mới rồi quay về bàn cờ.

Đặc biệt, ba nhánh cùng nhận thưởng 0 nhưng dẫn tới các trạng thái khác nhau là một chi tiết rất đáng khai thác. Nó giải thích được vì sao mô hình phải dự báo cả trạng thái và phần thưởng.

#### L01-4-15 — Thống nhất đối tượng ước lượng trong đề bài

**Đã thực hiện đầy đủ, gần như nguyên vẹn đề xuất trước.**

Đề mới xác định rõ X ước lượng tỉ lệ thắng sau từng nước đầu tại \(p\). Câu hỏi về ô 9 bị đánh giá thấp có một lợi thế sư phạm quan trọng. Sinh viên biết trước nước nào tốt nhất nên có thể tách khó khăn của việc học ra khỏi khó khăn của việc giải thế cờ.

Hai câu hỏi cũng đủ cụ thể để thảo luận về lợi ích và chi phí của thăm dò. Không cần đưa quy tắc cập nhật hay thuật toán lựa chọn vào trang này.

### Những đề xuất đã thực hiện một phần

#### L01-4-01 — Khôi phục nhãn cột và làm rõ các quy tắc

Đã khôi phục nhãn “ô 6”, “ô 9”. Hai cột xác suất hiện có thể đọc độc lập.

Tuy nhiên, phần mô tả \(\pi_w\) và \(\pi_d\) vẫn còn rút gọn. Đặc biệt, quy tắc xử lý nhiều nước cùng mức ưu tiên của \(\pi_d\) chưa được nói rõ.

Hai tiêu đề cột cũng bị xuống dòng giữa chữ “ô” và chữ số. Khung tác tử bên trái vẫn chiếm nhiều diện tích có thể dành cho bảng.

#### L01-4-05 — Phóng lớn sơ đồ

Hình đã lớn hơn và các xác suất trên hai nhánh dễ đọc hơn. Trang thực hiện tốt vai trò tạo động cơ cho hàm giá trị.

Vẫn có thể tận dụng phần trống bên phải để phóng lớn bàn cờ và làm rõ hành động tạo ra từng kết quả.

#### L01-4-09 — Nối bốn kỳ vọng với giá trị của hai chính sách

Đã có ngoặc tím, đường nối riêng từ hàng X 9, hai kết quả \(v_{\pi_w}(p)=2/3\), \(v_{\pi_d}(p)=1\), cùng kết luận \(\pi_d\) chọn ô 9.

Đây là tiến bộ rõ rệt.

Phần chưa thực hiện trong đề xuất cũ là ba nước thắng tiếp theo ở hàng X 9. Ngoặc tím cũng đang gom bốn **nước đầu** ở bên trái, trong khi đại lượng cần lấy trung bình là bốn **kỳ vọng** ở bên phải.

#### L01-4-12 — Bổ sung phi ví dụ của lập kế hoạch

Đã có dòng “Phi ví dụ: tra bảng đã học” và thẻ “bằng nhau, lấy ô nhỏ”.

Quy tắc lựa chọn đã rõ. Tuy nhiên, phi ví dụ bị rút ngắn đến mức mất điều kiện phân biệt quan trọng là bảng chứa giá trị và người chọn không xét trước phản hồi.

#### L01-4-13 — Phân biệt lựa chọn khi khai thác với toàn bộ quá trình học

Cụm “khi khai thác: lệnh tốt nhất” đã được bổ sung. Việc chuyển thảo luận về nhu cầu thăm dò sang bài tập cuối cũng hợp lý.

Phần định nghĩa phi mô hình mới ghi “học từ tương tác”. Vì L01-4-11 vừa cho thấy mô hình cũng học được từ kinh nghiệm, cách diễn đạt này vẫn cần chỉnh.

#### L01-4-14 — Làm rõ đối tượng dự báo

Lời giải “không dự báo bước tới, không chọn nước” đã sửa đúng vấn đề của bản trước.

Câu hỏi vẫn chưa nói rõ tỉ lệ thắng được thống kê từ các ván đã chơi. Thêm thông tin này sẽ làm cho đáp án “ước lượng giá trị” có căn cứ đầy đủ hơn.

---

## Những điểm cần sửa tiếp, theo thứ tự ưu tiên

### 1. L01-4-09 — Cho sinh viên nhìn thấy vì sao ô 9 bảo đảm thắng

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Đây là trang có giá trị nhất về mặt kết nối các khái niệm, đồng thời cũng là trang đòi hỏi sinh viên tự nối nhiều thông tin nhất.

Tôi đã kiểm tra lại đủ 12 trường hợp O đáp sau bốn nước đầu. **Cả bốn kỳ vọng và hai giá trị chính sách đều đúng.**

Điểm khó nằm ở việc hình chuyển trực tiếp từ nước O sang số 1 hoặc 0. Sinh viên nhìn thấy kết quả nhưng thiếu nước quyết định kết quả ấy.

Ví dụ, ở hàng X 9, O có thể đánh ô 1, 4 hoặc 6. Tại sao cả ba trường hợp đều cho kết quả bằng 1? Tại sao điều này vẫn đúng khi X chơi theo \(\pi_d\)?

#### Đề xuất hình

Giữ nguyên cấu trúc bốn hàng và thứ tự xuất hiện. Thay phần kết quả của riêng hàng X 9 bằng ba diễn biến sau.

- O 1 → X 6 thắng.
- O 4 → X 1 hoặc 6 thắng.
- O 6 → X 1 thắng.

Giữ ngoặc gom ba diễn biến tới ô kỳ vọng 1.

Nếu cần diện tích, thu gọn phần chữ bên trái và đặt lại một bàn \(p\) ngay dưới phần giả thiết. Tô ô 9, vẽ hai đường đe dọa 1–5–9 và 3–6–9, như hình đã giới thiệu tại L01-1-06.

Điểm cần nhìn thấy là **X đánh ô 9 vừa chặn O, vừa tạo hai đường thắng**. O chỉ có thể chặn một đường.

Hình này đồng thời giải thích vì sao cả \(\pi_w\) và \(\pi_d\) đều thắng ở lượt tiếp theo. Hai chính sách có thể chọn những nước khác nhau khi có hai lựa chọn thắng, nhưng đều ưu tiên thắng ngay.

#### Làm rõ hai lần lấy trung bình

Hiện bốn số kỳ vọng đã xuất hiện đầy đủ nhưng chưa có dòng thay số cho \(v_{\pi_w}(p)\).

Có thể thay dòng kết quả dưới ngoặc tím bằng một công thức hiển thị duy nhất.

\[
v_{\pi_w}(p)
=\underbrace{\tfrac14}_{\text{X chọn đều}}
\left(\tfrac23+\tfrac13+\tfrac23+1\right)
=\tfrac23.
\]

Cho công thức hiện sau khi cả bốn ô kỳ vọng đã có số. Tô cùng màu bốn số trong ngoặc với bốn ô kỳ vọng và nối chúng bằng một ngoặc chung.

Hàng X 9 tiếp tục có đường nối riêng tới \(v_{\pi_d}(p)=1\).

Nhờ vậy, sinh viên thấy được sự khác nhau giữa lấy trung bình theo O, lấy trung bình theo X và chọn nước có kỳ vọng lớn nhất.

Không cần giới thiệu thêm ký hiệu hàm giá trị hành động.

### 2. L01-4-12, L01-4-13 — Phân biệt tra giá trị với dùng mô hình để xét trước

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Mạch dẫn dắt, Từ lý thuyết đến thuật toán.**

Đây là điểm cần sửa nhất về độ chính xác khái niệm.

Hai trang đang tạo ra một tình huống dễ gây nhầm cho sinh viên.

- L01-4-11 cho biết có thể học mô hình bằng cách đếm nước O.
- L01-4-12 nói tra bảng đã học là phi ví dụ của lập kế hoạch.
- L01-4-13 nói phi mô hình là học từ tương tác.

Một sinh viên hoàn toàn có thể hỏi rằng nếu mình đếm nước O, lưu thành bảng rồi dùng bảng để tính trước, thì mình thuộc loại nào.

#### L01-4-12

Thay dòng phi ví dụ bằng:

> Tra giá trị đã học, không xét trước.

Hoặc nếu cần nhấn mạnh việc chọn hành động:

> Chọn theo giá trị đã học, không xét trước.

Cách viết này mô tả đúng thao tác khiến ví dụ nằm ngoài khái niệm lập kế hoạch. Một bảng lưu dự báo chuyển trạng thái vẫn có thể được dùng để lập kế hoạch.

#### L01-4-13

Thay hai gạch đầu dòng bằng:

- Có mô hình (model-based): dùng mô hình để xét trước.
- Phi mô hình (model-free): học giá trị hoặc chính sách trực tiếp từ tương tác.

Nếu cần rút gọn để giữ mật độ, có thể dùng:

- Có mô hình (model-based): dùng mô hình để xét trước.
- Phi mô hình (model-free): học trực tiếp, không dự báo chuyển.

Tôi ưu tiên phương án đầu vì nó cho biết đối tượng được học.

Trong bảng AlphaGo và DQN, cũng nên cân nhắc đổi ô chính sách của DQN thành “khi khai thác: chọn lệnh giá trị cao nhất”. Cụm “tốt nhất” hiện có thể khiến sinh viên hiểu là lệnh tốt nhất trong thực tế, dù tác tử chỉ biết giá trị ước lượng.

### 3. L01-4-01, L01-4-04 — Đặc tả đầy đủ chính sách tất định

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Liên kết ví dụ–toán.**

Định nghĩa ở L01-4-04 yêu cầu một hành động duy nhất cho mỗi trạng thái chưa kết thúc. Vì thế, quy tắc \(\pi_d\) cần quyết định được cả tình huống có nhiều nước cùng thắng hoặc cùng chặn.

Đây là trường hợp thực sự xuất hiện trong ví dụ chung. Sau X 9, O 4, X có thể thắng bằng cả ô 1 lẫn ô 6.

Nếu sinh viên được yêu cầu viết phân phối của \(\pi_d\) tại thế cờ đó, câu “thắng, chặn, ô nhỏ nhất” chưa đủ rõ để mọi người cùng đưa ra một đáp án.

#### Đề xuất sửa bảng ở L01-4-01

- \(\pi_u\): “đều các ô trống”.
- \(\pi_w\): “đều các nước thắng, nếu không thì đều các ô trống”.
- \(\pi_d\): “ưu tiên thắng, rồi chặn. Cùng mức, lấy ô nhỏ nhất”.

Nếu cần giảm mật độ, có thể đưa quy tắc xử lý trường hợp bằng nhau thành nhãn ngắn gắn dưới hàng \(\pi_d\), đồng thời bỏ bớt chữ lặp ở cột đầu.

Ở L01-4-04, đổi nhãn trong elip nhỏ từ “luôn một ô” thành **“mỗi trạng thái một ô”**. Nhãn này bám sát định nghĩa và tránh cách hiểu rằng chính sách luôn chọn cùng một số ô trên mọi bàn cờ.

### 4. L01-4-11 — Giữ khả năng so sánh ở trạng thái cuối của trang

**Tiêu chí bị trừ — Trực quan hóa.**

Hình mới tốt về cấu trúc nhưng trạng thái cuối có một vấn đề khá rõ trên ảnh.

Hai hàng chính sách và giá trị bị làm mờ đến mức chữ, bàn cờ và đầu ra rất khó đọc. Trong khi đó, chính hai hàng này đóng vai trò phi ví dụ của mô hình.

Khi người học xem lại ảnh hoặc tài liệu xuất từ trang chiếu, họ mất một phần nội dung so sánh quan trọng nhất.

#### Đề xuất về lượt bấm

- Ban đầu cho thấy cả ba hàng đủ tương phản.
- Khi giải thích mô hình, làm nhạt hai hàng đầu ở mức vẫn đọc được chữ, đồng thời tô viền hàng mô hình.
- Khi hiện “đếm nước O”, trả cả ba hàng về độ tương phản bình thường và giữ viền nhấn ở hàng cuối.

Ngoài ra, nên phóng lớn toàn bộ sơ đồ. Hình hiện nằm giữa trang, sử dụng chưa đến một nửa chiều rộng, trong khi hai bên còn khá nhiều khoảng trắng.

Có thể bố trí ba cột rõ ràng gồm đầu vào, thành phần của tác tử và đầu ra. Giữ ba đầu ra theo đúng hàng ngang để mắt có thể đọc từ trái sang phải mà không phải dò đường.

Một chi tiết tinh chỉnh nữa là thay ba đường cong cắt nhau ở đầu ra mô hình bằng một điểm phân nhánh chung với ba cạnh tách dần. Hình sẽ dễ theo dõi hơn khi chiếu trong lớp đông.

### 5. L01-4-06, L01-4-09 — Giữ rõ giả thiết về cách môi trường phản hồi

**Tiêu chí bị trừ — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Dòng trực quan mới ở L01-4-06 tốt hơn bản trước trong việc diễn giải kỳ vọng. Tuy nhiên, phần “luật cố định” đã biến mất khi thay câu.

Điều này đáng lưu ý vì ngay sau đó sinh viên sẽ thấy một mô hình O sai ở L01-4-12. Cùng chính sách X nhưng thay cách O phản hồi có thể làm thay đổi giá trị.

Đề xuất sửa câu định nghĩa thành:

> **Định nghĩa.** Giá trị (value) của \(s\) dưới \(\pi\), với luật môi trường cố định.

Giữ nguyên dòng:

> **Trực quan.** Trung bình theo cách X chọn và cách O đáp.

Tại L01-4-09, nên diễn đạt:

> Ở \(p\), cố định nước đầu. O chọn đều, X chơi tiếp theo \(\pi_w\).

Hai chữ “chơi tiếp” làm rõ phạm vi áp dụng của chính sách. Điều này đặc biệt có ích khi sinh viên vừa đọc bốn nước đầu được ấn định riêng, rồi thấy giá trị của toàn bộ chính sách ở cuối hình.

### 6. L01-4-14 — Làm rõ nguồn dữ liệu của bảng ước lượng

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.**

Câu hỏi hiện tại kiểm tra đúng ba thành phần chính. Lời giải đã phân biệt chính xác dự báo lợi tức với dự báo bước tới.

Điểm còn thiếu là cơ sở để gọi bảng này là một **ước lượng**. Nếu bảng được tính chính xác bằng cách liệt kê tất cả diễn biến, nó có thể chứa đúng giá trị, giống như các phép tính ở L01-4-07 và L01-4-09.

Nên sửa câu hỏi thành:

> **Câu hỏi:** Bảng tỉ lệ thắng theo thế cờ từ các ván X chơi theo \(\pi_w\) là gì?

Giữ nguyên ba lựa chọn và lời giải hiện có.

Cần giữ toàn bộ câu hỏi và các phương án ở trạng thái ban đầu. Lượt bấm chỉ nên nhấn mạnh “tỉ lệ thắng”, làm nhạt hai phương án sai và hiện lời giải. Do `mach.md` đánh dấu một số cụm ngay trong câu hỏi bằng `⟨bấm 1⟩`, nên kiểm tra lại điểm này khi chạy bản trình chiếu.

---

## Các tinh chỉnh về trình bày trực quan

### L01-4-01 — Dành diện tích cho phần sinh viên cần so sánh

**Tiêu chí bị trừ — Trực quan hóa.**

Khung tác tử đang chiếm gần bằng một nửa tổng chiều rộng của bàn cờ và bảng cộng lại. Trong khi đó, hai cột “ô 6”, “ô 9” phải xuống dòng, phần mô tả chính sách cũng bị ngắt ở những vị trí chưa tự nhiên.

Nên thu hẹp phần nền trống của khung tác tử, giữ cỡ chữ trong hộp chính sách, đưa bàn cờ gần bảng hơn và tăng bề rộng hai cột xác suất.

Giữ đường thắng liền và đường chặn nét đứt. Hai đường này giúp sinh viên nhận ra ngay lý do các chính sách có thể ưu tiên những nước khác nhau.

### L01-4-04 — Tăng kích thước hai bảng ở \(q\) và \(p\)

**Tiêu chí bị trừ — Trực quan hóa.**

Quan hệ tập hợp là ý chính của trang, nhưng bằng chứng thuyết phục nhất lại nằm trong hai hàng tại \(p\). Bốn số một phần tư và hàng \(0,0,0,1\) hiện khá nhỏ so với công thức phía trên.

Nên tăng kích thước cụm hình phía dưới, nhất là hai bảng, bằng cách tận dụng khoảng trống bên trái và bên phải. Giữ trường hợp \(q\) ở trên, \(p\) ở dưới như hiện tại.

Có thể dùng cùng một màu nền nhấn cho bốn ô của \(\pi_w\) và một màu viền riêng cho ô 9 của \(\pi_d\). Khi đó, sinh viên nhìn thấy ngay sự đối lập giữa phân bổ đều và tập trung toàn bộ xác suất.

### L01-4-05 — Gắn hành động vào hai nhánh kết quả

**Tiêu chí bị trừ — Trực quan hóa.**

Hai nhánh hiện ghi xác suất và lợi tức nhưng không ghi hành động tương ứng. Người học phải nhớ lại bàn cờ của L01-4-01.

Chỉ cần thêm hai nhãn ngắn tại đầu nhánh:

- Nhánh trên ghi “X 6”.
- Nhánh dưới ghi “X 9, O 6”.

Như vậy, người học có thể đọc trọn vẹn một diễn biến ngay trên hình từ trạng thái, hành động, xác suất đến lợi tức.

L01-4-07 vẫn có vai trò riêng là tính kỳ vọng và so sánh ba chính sách.

### L01-4-07 — Giữ nguyên cách phối hợp giữa hình và phép tính

Trang này tiếp tục là một trong những trang tốt nhất của mạch.

Ba lượt bấm lần lượt nhấn mạnh từng hàng xác suất, hiện phép tính tương ứng và vẫn giữ được các hàng trước trong trạng thái cuối. Lượt bấm thứ tư nêu giới hạn của phép liệt kê.

Có thể tinh chỉnh câu “O chỉ còn ô 6” thành “Sau X 9, O chỉ còn ô 6” để xác định rõ nhánh đang nói tới. Đây là chỉnh sửa nhỏ, không tính thêm điểm trừ.

### L01-4-10 — Bảo toàn ranh giới một bước của mô hình

Nên giữ nguyên ý tưởng khung nét đứt bao quanh một bước, còn nước X 6 thắng và \(G_0=1\) nằm phía ngoài.

Đây là hình giải thích rất hiệu quả sự khác nhau giữa ba đại lượng mà sinh viên dễ lẫn lộn:

- Phần thưởng ngay sau hành động.
- Trạng thái tiếp theo.
- Lợi tức của cả ván.

L01-4-11 đã bổ sung đầy đủ hai đầu ra còn lại của mô hình nên không cần nhồi thêm bàn cờ vào L01-4-10.

### L01-4-12 — Giữ hình so sánh mô hình sai với O thật

Đây là trang có sức giải thích tốt nhất về hậu quả của một giả thiết sai.

Bốn giá trị dự báo đều bằng 1, quy tắc xử lý bằng nhau, nhánh bị bỏ sót, bốn thanh kết quả thật và hai khung vàng tạo thành một chuỗi nguyên nhân – kết quả rất rõ.

Có thể bổ sung ngắn “ở \(p\)” vào tiêu đề cột “nước X” để người đọc xem riêng trang này vẫn nhận ra bốn lựa chọn đang thuộc thế cờ nào. Không cần bổ sung công thức.

---

## Đánh giá trình tự theo khung khái niệm

### Những đoạn đã có mạch dẫn tốt

**L01-4-01 → L01-4-04 — Chính sách.** Nhu cầu chọn nước dẫn tới các quy tắc cụ thể, định nghĩa, kiểm tra tính hợp lệ rồi phân loại. Việc dùng ví dụ để tạo động cơ trước định nghĩa không gây thiếu hụt vì sau định nghĩa vẫn có ví dụ và phi ví dụ trực tiếp.

**L01-4-05 → L01-4-08 — Hàm giá trị.** Cùng trạng thái nhưng kết quả phụ thuộc chính sách, từ đó xuất hiện nhu cầu đánh giá. Định nghĩa được cụ thể hóa bằng ba phép tính, một ví dụ phụ và hai phi ví dụ. Đây là đoạn hoàn chỉnh nhất về khung khái niệm.

**L01-4-09 → L01-4-11 — Mô hình.** Sinh viên gặp một phép tính cần biết luật và cách O phản hồi, sau đó mới gọi tên thành phần cung cấp thông tin ấy. Hình ba hàng ở L01-4-11 hoàn thành cả ví dụ, phi ví dụ và phân loại theo nguồn gốc mô hình.

**L01-4-14 → L01-4-15 — Câu hỏi và bài tập.** Bản mới đã giải quyết bước chuyển thiếu hợp lý của vòng trước. Câu hỏi kiểm tra giá trị của trạng thái, bài tập nói rõ đối tượng ước lượng mới là từng nước đầu ở \(p\).

### Chỗ còn lệch trình tự

#### L01-4-12 — Phi ví dụ xuất hiện trước khi ví dụ lập kế hoạch được làm rõ

**Tiêu chí bị trừ — Mạch dẫn dắt.**

Dòng phi ví dụ nằm ngay dưới định nghĩa, trước phần hình diễn giải cách lập kế hoạch. Trong `mach.md`, dòng này cũng không có đánh dấu hiện sau.

Với người học lần đầu, “tra bảng đã học” xuất hiện khi họ còn chưa thấy đầy đủ thao tác dùng mô hình để chọn nước. Vì thế, sự đối chiếu chưa phát huy hết tác dụng.

Nên giữ bố cục và thay đổi thời điểm hiện nội dung.

1. Hiện định nghĩa cùng các dự báo của mô hình.
2. Hiện quy tắc chọn lớn nhất và xử lý bằng nhau.
3. Hiện kết quả trước O thật cùng nhánh bị bỏ sót.
4. Hiện kết luận và dòng đối chiếu về việc tra giá trị đã học.

Cách này bảo đảm sinh viên có ví dụ cụ thể trước khi xét phi ví dụ, đồng thời chuẩn bị cho phân loại ở L01-4-13.

#### L01-4-11 → L01-4-13 — Từ nguồn gốc mô hình sang cách sử dụng mô hình

**Tiêu chí bị trừ — Mạch dẫn dắt.**

L01-4-11 phân loại mô hình theo nguồn gốc, L01-4-13 phân loại cách tiếp cận theo việc sử dụng mô hình. Đây là hai cách phân loại khác nhau.

Trang L01-4-12 đã có đủ nội dung để làm cầu nối nhưng dòng phi ví dụ còn mơ hồ. Sửa hai dòng ở L01-4-12 và L01-4-13 như đề xuất trên sẽ giải quyết được chỗ chuyển này mà không cần thêm trang.

---

## Từ khái niệm đến bài toán con của học phần

Đối chiếu với sơ đồ hệ quả ở L01-6-09, mạch 4 hiện đã tạo được động cơ cho phần lớn các bài toán quan trọng của học phần.

### Chính sách — L01-4-04, L01-4-09

Hai chính sách có thể trùng nhau ở một trạng thái nhưng cho kết quả khác nhau ở trạng thái khác.

Bài toán con sinh ra là **tìm hoặc điều chỉnh chính sách để tăng lợi tức kỳ vọng**.

Hai kết quả tại \(p\) đã đủ để tạo động cơ này. Nên đặt chúng gần nhau hơn để người học thấy ngay tác dụng của việc thay chính sách.

### Hàm giá trị — L01-4-07, L01-4-08, L01-4-14

Cây nhỏ cho phép liệt kê, cây lớn buộc phải tìm cách ước lượng. Bảng tỉ lệ thắng từ các ván đã chơi là một ví dụ trực tiếp về dữ liệu có thể dùng để ước lượng.

Bài toán con sinh ra là **đánh giá trạng thái khi không thể liệt kê toàn bộ diễn biến**.

Liên hệ này đã tốt. Việc ghi rõ nguồn dữ liệu trong câu hỏi L01-4-14 sẽ hoàn thiện nó.

### Mô hình cho sẵn — L01-4-09, L01-4-10

Khi biết các phản hồi và xác suất tương ứng, X có thể tính trước hệ quả của từng lựa chọn.

Bài toán con sinh ra là **tìm hành động tốt bằng cách lập kế hoạch với mô hình đã biết**.

Đây là liên hệ rõ nhất của đoạn cuối mạch.

### Mô hình học được — L01-4-11, L01-4-12

X chưa biết cách O đáp nhưng có thể ghi lại các nước O đã đánh. Dự báo thiếu một phản hồi quan trọng có thể làm X quyết định sai.

Bài toán con sinh ra là **học mô hình từ kinh nghiệm và xử lý hậu quả của dự báo sai khi lập kế hoạch**.

Bản này đã khắc phục đáng kể điểm yếu của vòng trước. Cùng một thế cờ và cùng một đối thủ được dùng để giải thích cả nguồn gốc mô hình lẫn hậu quả của mô hình sai.

### Học trực tiếp và thăm dò — L01-4-13, L01-4-15

X chỉ nhận phản hồi từ những nước đã thử. Một nước tốt bị đánh giá thấp có thể tiếp tục thiếu dữ liệu nếu X luôn chọn theo đánh giá hiện tại.

Bài toán con sinh ra là **cân bằng giữa sử dụng kiến thức hiện có và thu thập thêm kinh nghiệm**.

Bài tập mới đã đặt vấn đề này rất tự nhiên. Phần còn lại là làm rõ ở L01-4-13 rằng học mô hình và học trực tiếp giá trị đều có thể sử dụng dữ liệu tương tác.

Không cần đưa tên hoặc số hiệu các bài sau lên mặt trang. Những nhu cầu cụ thể trên đã đủ để chuẩn bị cho sơ đồ hệ quả của mạch 6.

---

## Thứ tự sửa đề nghị

Nếu chỉ thực hiện thêm một vòng chỉnh sửa, tôi đề nghị ưu tiên năm việc sau.

1. **L01-4-09** — Hiện ba nước thắng tiếp theo sau X 9 và phép lấy trung bình bốn kỳ vọng.
2. **L01-4-12, L01-4-13** — Làm rõ phi ví dụ của lập kế hoạch và tiêu chí phân biệt có mô hình với phi mô hình.
3. **L01-4-01, L01-4-04** — Quy định rõ cách chọn khi có nhiều nước cùng mức ưu tiên.
4. **L01-4-11** — Phóng lớn hình và giữ cả ba hàng đọc được ở trạng thái cuối.
5. **L01-4-06, L01-4-14** — Khôi phục giả thiết luật môi trường cố định và nêu nguồn dữ liệu của bảng tỉ lệ thắng.

Các phần khác chủ yếu cần tinh chỉnh bố cục. Tôi không đề nghị tổ chức lại toàn bộ mạch.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ có thể giải quyết bằng cách trái luật cố định của học phần.

Tôi giữ nguyên bìa năm cụm từ khóa, phạm vi bài khái niệm, ví dụ chung, số trang và bài tập không có lời giải trên mặt trang. Không trừ điểm vì thiếu thuật toán, sai phân thời gian, ε-tham lam, trang cài đặt hay phân tích hội tụ.

Các phương án thay chữ và hình ở trên cần được kiểm tra lại bằng `deck_lint.py` khi tích hợp vào nguồn. Tôi chưa kiểm chứng tự động mật độ âm tiết của các phương án thay thế.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 9 | Mốc 9. Từ L01-4-01, L01-4-05, L01-4-09 và L01-4-12, sinh viên kể lại được đầy đủ vì sao cần chọn, đánh giá, dự báo và xét trước. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9. Ba thành phần chính đã có ví dụ và phi ví dụ rõ, còn cách xử lý nhiều nước cùng ưu tiên ở L01-4-01 và ranh giới lập kế hoạch ở L01-4-12, L01-4-13 cần diễn giải thêm. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9. Các đoạn chuyển đã liền mạch hơn, còn thứ tự ví dụ và phi ví dụ ở L01-4-12 cùng bước chuyển giữa hai cách phân loại tại L01-4-11 đến L01-4-13. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9. Hình ba đầu ra ở L01-4-11 là cải tiến lớn, nhưng độ tương phản cuối trang và kích thước một số bảng ở L01-4-01, L01-4-04 vẫn hạn chế khả năng tự đọc. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9. Công thức chính sách, giá trị và mô hình đều có dữ liệu minh họa, còn lần lấy trung bình thứ hai và nước thắng tiếp theo ở L01-4-09 phải tự dựng lại. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9. L01-4-04, L01-4-08 và L01-4-12 có lý do thuyết phục, còn L01-4-09 chưa thể hiện trực tiếp vì sao cả ba phản hồi sau X 9 đều dẫn tới thắng dưới hai chính sách. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9. L01-4-07, L01-4-09, L01-4-11, L01-4-12 và L01-4-15 đã làm xuất hiện tự nhiên các bài toán ước lượng, cải thiện chính sách, lập kế hoạch, học mô hình và thăm dò. |
