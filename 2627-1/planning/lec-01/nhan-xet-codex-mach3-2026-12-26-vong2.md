# Nhận xét của Codex: mạch 3 "Phần thưởng và lợi tức", Bài 01 (2026-12-27)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `2645f0d` cộng thay đổi chưa commit; 11 trang (L01-3-00, L01-3-01, L01-3-02, L01-3-03, L01-3-04, L01-3-05, L01-3-06, L01-3-07, L01-3-08, L01-3-09, L01-3-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-26-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,43).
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

Ở mạch trước, em biết môi trường trả phần thưởng để đánh giá hành động đã chọn. Nhưng hai nước đi cùng nhận phần thưởng bằng 0 vẫn có thể dẫn đến hai kết quả khác nhau, nên em cần một đại lượng đánh giá cả phần còn lại của ván. Mạch này đi từ cách quy định phần thưởng, qua phần thưởng trễ, đến định nghĩa, cách tính và giới hạn của lợi tức, rồi chỉ ra vì sao biết lợi tức của một ván vẫn chưa đủ để đánh giá một nước đi.

### 2. Các khái niệm và cách tính

Bài này không có thuật toán học. Em kể lại các khái niệm và cách tính lợi tức ngược như sau.

#### Một chuyển — L01-3-01

- **Ý tưởng.** Một chuyển đưa môi trường từ trạng thái hiện tại sang trạng thái tiếp theo sau hành động của tác tử.
- Trong ví dụ cờ, X đánh ô 4, O đáp ô 1, bàn cờ chuyển từ \(p\) sang \(q\). X nhận phần thưởng bằng 0.
- Đây là một chuyển dù có hai quân được đặt, vì thời gian trong bài được tính theo lần X ra quyết định. Điều này em đã thấy ở L01-1-02 và L01-2-05.
- Nếu X đánh ô 6 và thắng ngay thì chuyển cuối không cần nước đáp của O.

Em chưa kể chắc chắn được quan sát nằm trong ngoặc ở L01-3-01 là quan sát trước hay sau hành động. Hình ghi \(O_t\), trong khi mạch trước cho biết môi trường trả \(O_{t+1}\) sau hành động.

#### Phần thưởng — L01-3-01 đến L01-3-03

- **Ý tưởng.** Sau mỗi chuyển, môi trường trả một số thực theo quy định của bài toán.
- Ví dụ, X thắng nhận 1, hòa, thua hoặc chưa hết ván nhận 0. Robot nhận −0,1 mỗi lần đi.
- “Ô 9 đúng” là nhãn chỉ hành động cần chọn.
- Chỉ ghi điểm cả ván thì thiếu thông tin về phần thưởng của từng chuyển.
- X tự cộng điểm khi chiếm ô giữa thì số điểm đó không tuân theo quy định của bài toán.
- Bài còn giả thiết độ lớn của mỗi phần thưởng có một giới hạn chung.

Em hiểu vì sao phải phân biệt người quy định phần thưởng với người nhận phần thưởng. Nếu X được tự cộng điểm thì X có thể tự thay đổi tiêu chuẩn đánh giá mình.

#### Lượt và phần thưởng trễ — L01-3-04

- **Ý tưởng của lượt.** Một lượt kéo dài đến khi bài toán kết thúc.
- Ván phía trên kết thúc sau hai chuyển, ván phía dưới kết thúc sau một chuyển.
- Đoạn từ bàn ban đầu đến bàn trung gian phía trên mới là một phần của lượt vì ván chưa kết thúc.

**Ý tưởng của phần thưởng trễ.** Kết quả cho thấy một hành động có ích có thể xuất hiện sau khi hành động đó đã được thực hiện.

X đánh ô 4 chưa được điểm, nhưng về sau chính quân đó nằm trong hàng thắng 4–5–6. X đánh ô 1 cũng nhận 0, rồi thua. Nhìn riêng phần thưởng đầu tiên, em chưa phân biệt được hai diễn biến.

Quảng cáo là trường hợp đối chiếu vì trang nói quảng cáo thưởng ngay. Tuy nhiên, quảng cáo được thưởng ngay sau sự kiện nào và một lượt quảng cáo gồm những gì thì **không rút ra được từ trang chiếu (L01-3-04, L01-3-09)**.

#### Lợi tức — L01-3-05 và L01-3-06

- **Ý tưởng.** Đứng tại một mốc thời gian, cộng mọi phần thưởng còn nhận được từ sau mốc đó đến khi kết thúc.
- Ván thắng có phần thưởng đầu bằng 0 và phần thưởng sau bằng 1, nên lợi tức đầu lượt bằng 1.
- Ván thua chỉ có một phần thưởng bằng 0, nên lợi tức đầu lượt bằng 0.
- Chỉ lấy phần thưởng đầu của ván thắng sẽ bỏ sót phần thưởng cuối.
- Lấy tổng cả ván làm lợi tức tại thời điểm kết thúc sẽ tính cả những phần thưởng đã nhận.

Em hiểu sự khác biệt giữa phần thưởng và lợi tức nhờ độ dài của các ngoặc trên hình.

Tuy nhiên, hộp xanh “\(G_0=\) thưởng cuối” khiến em phân vân liệu đây có phải tính chất chung của lợi tức. Điều kiện để đẳng thức này đúng **không rút ra được một cách tường minh từ trang chiếu L01-3-05**. Phải đến dòng robot ở L01-3-09 em mới thấy một trường hợp tổng khác phần thưởng cuối.

#### Tính lợi tức ngược — L01-3-07

**Ý tưởng.** Dùng lại lợi tức đã tính ở mốc sau để tính lợi tức tại mốc ngay trước nó.

Em thực hiện như sau, bằng lời:

1. Đợi ván kết thúc và đặt lợi tức tại mốc cuối bằng không, vì không còn phần thưởng nào nữa.
2. Lùi về chuyển cuối, cộng phần thưởng của chuyển đó với kết quả vừa có.
3. Tiếp tục lùi, mỗi lần cộng thêm phần thưởng của chuyển đang xét.
4. Dừng khi đã tính đến đầu lượt.

Trong ván thắng, em bắt đầu với không, lùi một lần được một, lùi thêm lần nữa vẫn được một.

Cách này đúng vì phần còn lại sau phần thưởng đầu tiên chính là lợi tức của mốc kế tiếp. So với việc cộng lại toàn bộ phần thưởng từ mỗi mốc, tính ngược chỉ cần một phép cộng cho mỗi lần lùi.

#### Cận của lợi tức — L01-3-08

**Ý tưởng.** Nếu biết tối đa còn bao nhiêu phần thưởng và mỗi phần thưởng lớn đến đâu, em có thể giới hạn độ lớn của tổng.

Ván trên hình có hai chuyển, mỗi phần thưởng có độ lớn tối đa bằng một. Nếu xét từ bàn trống thì hình cho giới hạn năm chuyển.

Em hiểu hai số 2 và 5 đang nói về hai phạm vi khác nhau. Tuy nhiên:

- Vì sao từ bàn trống được năm chuyển, với quy ước ai đi trước, **không rút ra được đầy đủ từ trang chiếu L01-3-08**.
- Vì sao cứ bỏ giới hạn lệnh robot thì lợi tức nhất thiết không bị chặn, **không rút ra được từ trang chiếu L01-3-08**.
- Biết cận này giúp giải quyết khó khăn gì ngoài việc giới hạn một con số, **không rút ra được từ trang chiếu L01-3-08**.

#### Từ lợi tức một ván đến đánh giá nước đi — L01-3-09

Cùng một nước X đánh ô 4, O có thể đáp ô 1, ô 6 hoặc ô 9. Ba diễn biến được vẽ cho lợi tức lần lượt bằng 1, 0 và 0.

Vì X không điều khiển được O nên một lần thắng chưa đủ để kết luận nước 4 tốt. Em cần biết các diễn biến khác và mức độ thường xuyên của chúng. Kiến thức về kỳ vọng ở L01-1-02 gợi cho em cách tổng hợp các kết quả ấy.

### 3. Các công thức chính

#### Phần thưởng và giả thiết về độ lớn — L01-3-01, L01-3-02

- \(S_t\) là trạng thái trước hành động, \(S_{t+1}\) là trạng thái tiếp theo.
- \(A_t\) là hành động được chọn ở mốc \(t\).
- \(R_{t+1}\) là số môi trường trả sau hành động đó.
- \(R_{\max}\) là cận trên của độ lớn phần thưởng, được giả thiết để sử dụng khi xét cận của lợi tức.

Trong ví dụ cờ, phần thưởng chỉ nhận 0 hoặc 1 nên có thể chọn \(R_{\max}=1\).

#### Định nghĩa lợi tức — L01-3-05

\[
G_t=\underbrace{R_{t+1}}_{(1)}
+\underbrace{R_{t+2}+\cdots+R_T}_{(2)},
\qquad G_T=0.
\]

- \(t\) là mốc em đang đứng, \(T\) là mốc kết thúc lượt.
- Nhóm (1) là phần thưởng ngay sau hành động hiện tại.
- Nhóm (2) là tất cả phần thưởng còn lại sau đó.
- \(G_t\) là kết quả cộng hai nhóm, dùng để đánh giá phần lượt còn lại.
- \(G_T=0\) vì sau khi kết thúc không còn chuyển nào.

Ván thắng cho \(G_0=0+1=1\), \(G_1=1\), \(G_2=0\). Ván thua cho \(G_0=0\).

#### Hệ thức truy hồi — L01-3-07

\[
G_t=R_{t+1}+G_{t+1},
\qquad 0\le t<T,\qquad G_T=0.
\]

- \(G_{t+1}\) là tổng phần thưởng từ sau mốc tiếp theo, đã biết khi tính ngược.
- \(R_{t+1}\) là khoản cần cộng thêm để lùi một mốc.
- Điều kiện \(t<T\) bảo đảm vẫn còn một chuyển để xét.
- \(G_T=0\) là điểm bắt đầu tính.

Bảng cho em kiểm tra được toàn bộ phép tính từ \(G_2=0\), qua \(G_1=1+0=1\), đến \(G_0=0+1=1\).

#### Cận của lợi tức — L01-3-08

\[
|G_t|\leq\sum_k|R_k|
\leq(T-t)R_{\max}\leq LR_{\max}.
\]

- \(|G_t|\) đo độ lớn của lợi tức.
- \(|R_k|\) đo độ lớn của một phần thưởng.
- \(T-t\) là số chuyển còn lại của lượt đang xét.
- \(L\) là giới hạn số chuyển.
- Nhân số chuyển với độ lớn tối đa của một phần thưởng cho một cận trên.

Dòng thay số cho biết lợi tức thực tế có độ lớn bằng 1, cận theo độ dài ván này bằng 2, cận rộng hơn bằng 5.

Phạm vi chạy chính xác của \(k\), giả thiết chung \(T\leq L\) và lý do của bất đẳng thức đầu tiên **không rút ra được đầy đủ từ trang chiếu L01-3-08**.

#### Các biểu thức trong bảng ứng dụng — L01-3-09

- Robot đi ba lần mất tổng cộng ba khoản 0,1, hút rác được 1, nên lợi tức bằng \(1-3\cdot0{,}1=0{,}7\).
- TD-Gammon thắng nhận 1, các chuyển khác nhận 0, nên lợi tức của ván thắng bằng 1.
- Với DQN, em hiểu phần thưởng đang nói tới thay đổi điểm khi đánh giá. Vì sao cộng các thay đổi lại ra điểm cuối trừ điểm đầu thì trang chưa minh họa.
- Với quảng cáo, phạm vi cộng các lần bấm **không rút ra được từ trang chiếu L01-3-09**.

---

## Đánh giá chung sau chỉnh sửa

**Bản mới tiến bộ rõ nhất ở khả năng tự đọc hình và tự tính lợi tức.** Sinh viên hiện có thể đi từ hai ván cùng phần thưởng đầu đến định nghĩa lợi tức, tự phân biệt các mốc tính, rồi tự thực hiện phép tính ngược.

Ba vấn đề đáng ưu tiên nhất còn lại là:

1. **L01-3-08:** phân biệt một lượt hữu hạn với việc mọi lượt có chung một giới hạn độ dài.
2. **L01-3-05:** làm rõ điều kiện để lợi tức bằng phần thưởng cuối.
3. **L01-3-09:** thống nhất đơn vị của lượt trong ứng dụng và làm rõ các diễn biến sau nước đáp của O.

Tôi đối chiếu 11 ảnh với `mach.md`, `nhan-xet-truoc.md` và `cac-mach-khac.md`. Trang web không truy cập được qua công cụ duyệt trong phiên này, nên đánh giá dựa trên bản đính kèm mà tác giả xác định là bản hiện tại. Với các lớp hình không có dấu bấm riêng trong `mach.md`, tôi phân biệt rõ nội dung đã xác nhận và thời điểm xuất hiện chưa xác nhận được.

Tổng số trang là \(7+14+11+16+4+14+6=72\). Tất cả đề xuất dưới đây đều giữ nguyên số trang.

## Đối chiếu với nhận xét lần trước

### Những đề xuất đã thực hiện tốt

- **L01-3-01 — Động cơ của phần thưởng.** Đã thay câu dẫn cũ bằng việc ghi kết quả thành số sau mỗi chuyển. Đã đưa trường hợp chưa hết ván vào bảng. Sinh viên có thể tra cả bốn tình huống tại cùng một chỗ.
- **L01-3-02 — Giả thiết về phần thưởng.** Đã tách giới hạn độ lớn thành dòng “Giả thiết”. Đây là chỉnh sửa đúng về bản chất toán học, giúp chuẩn bị cho L01-3-08.
- **L01-3-03 — Phi ví dụ thứ ba.** Đã bổ sung X tự cộng điểm ô giữa. Ba hàng giờ tương ứng với ba thuộc tính trong định nghĩa, tạo thành một bài kiểm tra nhận diện tương đối đầy đủ.
- **L01-3-04 — Hình phần thưởng trễ.** Mũi tên đứt quay về nước X 4, nhãn “góp vào thắng”, quân X được khoanh và hai thẻ phần thưởng đầu căn thẳng là một tổ hợp rất dễ đọc. Đã chuyển \(L\) khỏi trang này.
- **L01-3-05 — Thứ tự trực quan và định nghĩa.** Đã đưa trực quan lên trước định nghĩa. Hai nội dung hiện ở các lượt bấm hợp lý.
- **L01-3-06 — Thiết kế lại hình.** Đã tách hai dải ví dụ và phi ví dụ, ghi đầy đủ chỉ số, bỏ khẳng định mơ hồ \(R=G\). Đây là trang được cải thiện nhiều nhất.
- **L01-3-07 — Tên kết quả, lợi ích và điều kiện.** Đã đổi tiêu đề đúng tên hệ thức, thêm nhận xét mỗi bước một phép cộng và cần ván đã kết thúc. Bảng hiện lần lượt từ cuối về đầu.
- **L01-3-09 — Ba nhánh của nước X 4.** Đã vẽ đủ ba lựa chọn của O. Dòng kết luận “Một ván chưa đủ để đánh giá nước 4” có cơ sở trực quan rõ hơn hẳn.

### Những đề xuất mới thực hiện một phần

- **L01-3-01.** Đã có ngoặc “một chuyển”, nhưng ngoặc đang gom cả quan sát \(O_t\) với phần thưởng \(R_{t+1}\). Quan hệ thời gian chưa thật sạch.
- **L01-3-04.** Đã có đối chiếu thưởng trễ với quảng cáo thưởng ngay. Phần đối chiếu còn quá ngắn để giải thích tiêu chí phân loại.
- **L01-3-05.** Đã thêm hộp \(G_0=\) thưởng cuối, nhưng bỏ mất vế giải thích quan trọng trong đề xuất cũ là các phần thưởng giữa ván đều bằng 0.
- **L01-3-06.** Chữ “Câu hỏi” hiện ở lần bấm 2, “Lời giải” ở lần bấm 3. Việc đồng bộ lớp hình chứa \(G_2=0\) với lời giải chưa xác nhận được từ dấu bấm trong tệp.
- **L01-3-07.** Ô vàng đã giúp nhận biết số được dùng lại. Đường nối từ kết quả hàng trước xuống ô vàng hàng sau vẫn chưa có.
- **L01-3-08.** Đã bổ sung nguồn gốc khái quát của \(L=5\), nhãn \(R_1,R_2\), số lượng \(T-t\) và trường hợp robot. Tuy nhiên, câu kết về robot mạnh hơn điều giả thiết cho phép kết luận.
- **L01-3-09.** Cụm “khi đánh giá” đã xử lý phần lớn sự không nhất quán của DQN với L01-5-02. Dòng quảng cáo vẫn chưa chọn rõ một trong hai cách định nghĩa lượt được đề xuất lần trước.

### Những đề xuất chưa làm nhưng không nhất thiết cần làm

- **L01-3-02.** Chưa thêm hình mũi tên minh họa phần thưởng. Có thể giữ trang định nghĩa thuần chữ vì trang trước đã có sơ đồ và trang sau có bảng đối chiếu.
- **L01-3-10.** Chưa thêm hình robot và ghế. Đề hiện tại đã đủ dữ kiện để giải, nên đây chỉ là phương án cải thiện hình thức.

## Những điểm cần sửa, theo mức độ ưu tiên

### 1. L01-3-08 — Cận đang thiếu giả thiết quan trọng nhất

**Tiêu chí bị trừ:** Ý đồ của mạch, Hiểu trực quan thuật toán, Mạch dẫn dắt, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán.

Đây là trang cần sửa trước tiên.

#### Phân biệt hai phát biểu

- Mỗi lượt kết thúc sau một số hữu hạn chuyển.
- Có một số \(L\) hữu hạn sao cho mọi lượt đều kết thúc sau tối đa \(L\) chuyển.

Phát biểu thứ nhất đủ để tính lợi tức của từng lượt đã kết thúc. Muốn có cận chung \(LR_{\max}\) cho mọi lượt bằng lập luận trên trang thì cần phát biểu thứ hai.

Chính sự phân biệt này giải thích vì sao học phần về sau phải xét lại cách định nghĩa lợi tức khi bỏ giới hạn độ dài lượt.

**Đề xuất đổi tiêu đề thành “Cận của lợi tức khi độ dài lượt bị chặn”.**

Thay công thức hiện tại bằng:

\[
\boxed{
|G_t|
\leq\sum_{k=t+1}^{T}|R_k|
\leq(T-t)R_{\max}
\leq LR_{\max}
}
\]

Trong đó, giả thiết \(T\leq L\) cần xuất hiện rõ trên hình hoặc trong dòng giả thiết. Công thức vẫn chiếm một khối hiển thị.

#### Hình hiện tại đã khá hơn nhưng vẫn ghép hai phạm vi

Ở thế cờ \(p\), còn bốn ô trống và đến phiên X. X có tối đa hai lần chọn. Con số 5 là một cận rộng hơn xét từ bàn trống khi X có thể đi trước.

Hai con số đều có thể đúng. Vấn đề là dải năm ô liên tục khiến sinh viên dễ tưởng ba ô mờ là ba chuyển mà ván đang xét còn có thể thực hiện.

**Phương án hình tôi ưu tiên:** dùng luôn hai ván đã học ở L01-3-04.

- Hàng trên gồm hai ô \(R_1=0,\ R_2=1\), ngoặc ghi \(T=2\).
- Hàng dưới gồm một ô \(R_1=0\), ô thứ hai để mờ, ngoặc ghi \(T=1\).
- Cả hai hàng nằm trong cùng một ngoặc rộng hai ô, ghi \(L=2\), từ \(p\).
- Bên cạnh là bàn \(p\), tô nhẹ bốn ô trống, chú thích “X chọn tối đa hai lần”.

Dòng thay số giữ một khối:

\[
|G_0|=|0+1|\leq |0|+|1|\leq 2\cdot1=2.
\]

Phương án này giúp sinh viên hiểu ngay sự khác nhau giữa **độ dài thực tế** và **độ dài tối đa**. Không phải đưa thêm một trường hợp xuất phát từ bàn trống.

Nếu muốn giữ \(L=5\), nên vẽ riêng dải giới hạn từ bàn trống, chỉ rõ chín ô và tối đa năm lần X chọn.

#### Khôi phục ý tưởng của bất đẳng thức đầu

Bản cũ giải thích độ lớn của tổng không vượt tổng các độ lớn. Bản mới giải thích \(T-t\) số hạng. Cả hai ý đều cần thiết.

Có thể rút dòng chứng minh thành:

> **Chứng minh.** Bất đẳng thức tam giác, rồi đếm \(T-t\) số hạng.

Dòng giả thiết và hình đã đảm nhiệm việc cho biết giới hạn của từng số hạng.

#### Sửa kết luận về robot

Câu hiện tại:

> robot không giới hạn lệnh: lợi tức không bị chặn.

Bỏ giới hạn lệnh tự nó chưa đủ để suy ra lợi tức không bị chặn. Chẳng hạn, nếu mọi lệnh đều nhận 0 thì tổng vẫn bằng 0 dù số lệnh lớn tùy ý.

Với chính robot trong bài, có thể dùng chi phí đi đã quy định ở L01-3-03 để giải thích khả năng mất cận.

Đề xuất thay bằng:

> **Lưu ý:** Robot đi tùy lâu, mỗi lần mất \(0{,}1\), có thể mất tùy nhiều.

Hoặc nếu muốn nhấn vào điều kiện toán học:

> **Lưu ý:** Không có giới hạn số chuyển, cận chung này mất bảo đảm.

Đây là một chỉnh sửa nội dung có ảnh hưởng trực tiếp đến cách sinh viên hiểu giả thiết, không đơn thuần là chỉnh câu chữ.

### 2. L01-3-05 — Hộp xanh đang làm nổi bật trường hợp riêng hơn định nghĩa

**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Trực quan hóa, Liên kết ví dụ–toán.

Sinh viên thường ghi nhớ dòng được đóng khung mạnh hơn phần công thức bên dưới. Hiện tại dòng nổi bật nhất là:

\[
G_0=\text{thưởng cuối}.
\]

Với cả hai ván trên hình, điều này đúng. Nhưng nếu ghi nhớ như một quy tắc chung, sinh viên sẽ giải sai chính bài tập cuối mạch.

**Đề xuất thay nội dung hộp xanh bằng một quan hệ có điều kiện:**

> Giữa ván thưởng 0 nên \(G_0=R_T\).

Có thể trình bày trong hình bằng cách nối các số 0 giữa ván với cụm “trước khi kết thúc”, rồi mới làm nổi bật phần thưởng cuối.

Một lựa chọn khác là dùng hộp xanh để nhấn mạnh thông điệp tổng quát hơn:

> Cùng phần thưởng đầu, khác lợi tức.

Khi đó bỏ dòng “Trực quan.” đang lặp ý này ở cột phải, dùng phần diện tích còn lại để đặt định nghĩa gần công thức hơn.

Tôi ưu tiên phương án đầu vì nó trả lời được câu hỏi rất tự nhiên của người mới học: tại sao phải cộng nếu cả hai ví dụ đều chỉ cần nhìn kết quả cuối?

### 3. L01-3-09 — Cây phân nhánh cần cho thấy phần còn lại của diễn biến

**Tiêu chí bị trừ:** Trực quan hóa, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.

Hình mới đã có đủ ba nhánh, nhưng nhãn trên cạnh chỉ ghi lựa chọn của O. Trong khi đó, bàn cuối đã chứa thêm cả những nước tiếp theo của X.

Ví dụ, sau X 4 và O 6, bàn cuối đã kín. Sinh viên phải tự so sánh từng ô để tìm ra hai nước còn lại.

**Đề xuất giữ nguyên hình và bổ sung nhãn cạnh ngắn:**

- Nhánh trên ghi “O 1 → X 6”, kết quả X thắng, \(G_0=1\).
- Nhánh giữa ghi “O 6 → X 9 → O 1”, kết quả hòa, \(G_0=0\).
- Nhánh dưới ghi “O 9”, kết quả O thắng, \(G_0=0\).

Có thể tách màu nước X và nước O như cách đã làm ở L01-3-04.

Quan trọng hơn, đây là ba **diễn biến minh họa** sau ba nước đáp. Nếu X chọn cách đi tiếp khác thì kết quả cũng có thể thay đổi. Nên dùng một chú thích ngắn như “Một cách đi tiếp” nếu chưa muốn quy định chính sách tại đây.

Dòng kết hiện tại đã tốt. Để dẫn tới bài toán con rõ hơn, có thể thay bằng:

> **Kết luận:** Cần xét nhiều diễn biến để đánh giá nước 4.

Dòng này nối tự nhiên với việc đánh giá bằng kỳ vọng ở L01-4-05 đến L01-4-09, không cần giới thiệu trước ký hiệu của hàm giá trị.

### 4. L01-3-09 — Làm rõ đơn vị của phần thưởng và lợi tức trong ứng dụng

**Tiêu chí bị trừ:** Mạch dẫn dắt, Hiểu trực quan thuật toán, Liên kết ví dụ–toán.

#### Quảng cáo

Cụm “số lần bấm qua lần ghé” vẫn khó hiểu. Nếu mỗi lần ghé chỉ hiện một quảng cáo thì lợi tức của lượt đó chỉ có thể là 0 hoặc 1. Nếu một lần ghé gồm nhiều lần hiện thì phải nói rõ.

Vì L01-6-08 sử dụng ví dụ mỗi lượt một lần chọn, nên cách nhất quán và đơn giản nhất là sửa hàng quảng cáo thành:

- Hệ thống ghi “Quảng cáo, một lần hiện”.
- Phần thưởng ghi “bấm 1, khác 0”.
- Lợi tức ghi “bằng phần thưởng”.

Hàng này đồng thời trở thành phi ví dụ rõ ràng của phần thưởng trễ. Có thể bổ sung nguồn ứng dụng quảng cáo hiển thị, chẳng hạn [Lykouris, Mirrokni và Paes Leme (2020)](https://proceedings.mlr.press/v119/lykouris20a/lykouris20a.pdf), trong đó một lần hiện quảng cáo dẫn tới kết quả bấm hoặc không bấm.

#### DQN

Việc thêm “khi đánh giá” là một cải thiện đúng hướng. Để tránh sinh viên lẫn với phần thưởng đã cắt khi học ở L01-5-02, có thể chuyển thông tin đó sang cột hệ thống.

- Hệ thống ghi “DQN khi đánh giá”.
- Phần thưởng ghi “thay đổi điểm gốc”.
- Lợi tức ghi “điểm cuối trừ điểm đầu”.

Không cần thêm một bài tính tay. Chỉ cần dùng cùng màu cho chữ “điểm gốc” và hai chữ “điểm” ở cột lợi tức để sinh viên nhận ra đại lượng đang được cộng.

#### Robot

Nên giữ hàng này. Đây là ví dụ có giá trị sư phạm đặc biệt vì nó cho thấy lợi tức khác phần thưởng cuối.

Có thể ghi kết quả gọn thành \(1-3\cdot0{,}1=0{,}7\) trong ô hiện có. Vẫn chỉ là một dòng kết quả của ví dụ phụ.

### 5. L01-3-01 — Làm cho ngoặc “một chuyển” đúng cả về thời gian

**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Trực quan hóa, Mạch dẫn dắt.

Đã làm đúng phần hình thức của góp ý cũ. Tuy nhiên, trên hình hiện tại có ba tín hiệu:

- hành động \(A_t\);
- quan sát \(O_t\);
- phần thưởng \(R_{t+1}\).

Mạch 2 đã dạy rõ thứ tự quan sát hiện tại, hành động, phần thưởng mới, quan sát mới. Khi ngoặc đứng gom ba mũi tên, sinh viên có thể hiểu rằng sau hành động môi trường trả lại \(O_t\).

**Cách sửa ít nhất:** đổi nhãn mũi tên quan sát ở trạng thái cuối của hình thành \(O_{t+1}\), đúng như lớp cuối của L01-2-04.

**Cách sửa trực quan hơn:** tận dụng khoảng trống rất lớn trong khối tác tử để đặt dải thời gian nhỏ đã sử dụng ở L01-2-04, với mốc đầu có \(O_t,A_t\), mốc cuối có \(R_{t+1},O_{t+1}\). Ngoặc “một chuyển” đặt dưới khoảng giữa hai mốc.

Đồng thời, nên nới khung vàng của phần thưởng. Trên ảnh, chữ “phần thưởng” đã chạm hai cạnh và đường mũi tên đi sát chữ.

### 6. L01-3-03 và L01-3-04 — Hoàn thiện phi ví dụ và phân loại khái niệm

**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Mạch dẫn dắt, Từ lý thuyết đến thuật toán.

#### Phi ví dụ “điểm cả ván”

Điểm cả ván có thể chính là phần thưởng ở chuyển cuối. Thậm chí ví dụ cờ của bài đang dùng đúng cách mã hóa đó.

Điều thiếu trong phi ví dụ phải là việc không quy định phần thưởng cho các chuyển còn lại.

Đề xuất đổi ô “điểm cả ván” thành:

> Bỏ trống chuyển đầu.

Hoặc:

> Chỉ ghi tổng, thiếu từng chuyển.

Lúc đó lý do “mỗi chuyển một số” trở nên thuyết phục.

Tương tự, hàng “luật \((1,0,0)\)” đang đưa một bộ quy định vào cột ví dụ phần thưởng, trong khi định nghĩa nói phần thưởng là một số thực. Có thể thay bằng “thắng nhận 1”, đối chiếu với “X tự cộng điểm”.

#### Lượt và phần thưởng trễ

L01-3-04 hiện giới thiệu cả lượt và phần thưởng trễ. Dù lượt bấm đã tách hai ý, người mới học vẫn phải tiếp nhận hai khái niệm trên cùng một trang.

Để tuân thủ giới hạn một phần tử mới, có thể chuyển định nghĩa lượt sang L01-3-03, nơi đã có dãy phần thưởng của một ván thắng. Rút bảng thành một ví dụ chung và ba phi ví dụ, tránh lặp lại phần thưởng của robot tại đây nếu cần diện tích.

L01-3-04 khi đó tập trung vào phần thưởng trễ. Giữ nguyên hai thẻ \(T=2,T=1\) để áp dụng khái niệm lượt vừa học.

Đề xuất phần chữ ngắn trên L01-3-04:

> **Định nghĩa.** Phần thưởng trễ (delayed reward) phản ánh đóng góp của hành động trước.
>
> **Ví dụ.** X 4 góp vào thắng.
>
> Quảng cáo nhận phản hồi ngay.

Phần hai nước cùng nhận 0 đã được tiêu đề và hai thẻ trên hình thể hiện.

Riêng mũi tên đứt “góp vào thắng” nên giữ. Nó là hình ảnh tốt nhất trong mạch để chuẩn bị cho vấn đề gán công cho hành động trước.

### 7. L01-3-06 — Bảo vệ khoảng suy nghĩ của câu hỏi nhanh

**Tiêu chí liên quan:** Trực quan hóa, Mạch dẫn dắt.

Hai dải hiện tại đọc tốt và đã giải quyết được vấn đề chồng hình lần trước. Có hai tinh chỉnh nhỏ.

- Đổi “đã nhận trước mốc 2” thành “đã nhận đến mốc 2”, vì \(R_2\) được nhận khi tới mốc 2.
- Bảo đảm lớp hình chứa \(G_2=0\), vạch đen tại mốc 2 và phi ví dụ thứ hai chỉ xuất hiện cùng lời giải.

Trình tự mong muốn:

1. Hiện hai trục và hai lợi tức đầu tiên.
2. Hiện phi ví dụ thiếu phần thưởng cuối.
3. Hiện câu hỏi, giữ nguyên phần còn lại của hình.
4. Hiện \(G_2=0\), ngoặc đỏ thứ hai và lời giải.

Theo `mach.md`, phần chữ đã có thứ tự phù hợp. Tôi không trừ thêm điểm cho khả năng lộ đáp án vì chưa xác nhận được thời điểm xuất hiện của lớp hình.

### 8. L01-3-07 — Cho sinh viên nhìn thấy phép tính chạy ngược

**Tiêu chí bị trừ:** Trực quan hóa.

Trang này hiện đã đủ để sinh viên tự thực hiện phép tính. Phần còn thiếu là cách thể hiện trực quan nguồn gốc của các số tô vàng.

Không cần thiết kế lại toàn bộ bảng. Chỉ cần hai mũi tên cong mảnh:

- Từ kết quả \(G_2=0\) xuống ô vàng chứa 0 trong hàng \(t=1\).
- Từ kết quả \(G_1=1\) xuống ô vàng chứa 1 trong hàng \(t=0\).

Mỗi mũi tên hiện cùng hàng mới tương ứng. Nên giữ màu xanh cho kết quả được truyền xuống và màu gạch cho phần thưởng mới cộng vào, thống nhất với L01-3-05.

Đây là cải thiện nhỏ nhưng có ích vì hình sẽ tự trả lời được cả hai câu “vì sao tính ngược” và “dùng lại cái gì”.

### 9. L01-3-10 — Giữ bài tập, làm rõ biến thể của robot

**Tiêu chí liên quan:** Mạch dẫn dắt, Liên kết ví dụ–toán.

Bài tập tốt vì buộc sinh viên phân biệt lợi tức với phần thưởng cuối trong trường hợp có phần thưởng âm.

Khi kiểm tra đề, dãy lợi tức theo thứ tự từ đầu tới cuối là \((0,0,1,1,0)\). Câu (b) kiểm được đúng việc sinh viên có nhận ra khoản phạt chỉ ảnh hưởng đến các mốc đứng trước nó hay không.

Nên giữ nguyên việc không trình bày lời giải trên mặt trang.

Có thể thêm chữ “biến thể” vào tiêu đề hoặc câu đầu để sinh viên nhận ra robot ở đây có quy định phần thưởng khác robot trong bảng L01-3-09. Câu “Đi không tốn” hiện đã đủ để xác định cách tính, nên đây chỉ là tinh chỉnh, không trừ điểm riêng.

Nếu thêm hình, tôi đề xuất một trục bốn chuyển mang các phần thưởng \(0,-1,0,1\), chuyển thứ hai có biểu tượng ghế và mốc cuối có biểu tượng hút rác. Không vẽ sẵn các ngoặc lợi tức vì đó là phần sinh viên cần tự xác định.

---

## Mạch dẫn dắt và vị trí trong toàn bài

### Những đoạn chuyển đã tốt

- **L01-2-10 → L01-3-01.** Mạch trước kết luận chấm cả ván cần đại lượng khác. Mạch này bắt đầu bằng việc xác định số nhận được trên từng chuyển.
- **L01-3-03 → L01-3-04 → L01-3-05.** Định nghĩa phần thưởng, phát hiện giới hạn của việc nhìn một phần thưởng, rồi xây dựng lợi tức. Đây là đoạn dẫn dắt thuyết phục nhất.
- **L01-3-05 → L01-3-06 → L01-3-07.** Định nghĩa, kiểm tra ranh giới khái niệm, sau đó biến đổi định nghĩa thành hệ thức tính ngược. Sinh viên có đủ cơ sở để theo dõi.
- **L01-3-09 → L01-4-01.** Một ván chưa đủ để đánh giá nước đi, trong khi nước đi phải được chọn trước khi biết lợi tức. Hai mạch đã có điểm nối rất tốt.

### Những chỗ còn lệch trình tự

**L01-3-07 → L01-3-08 — Mạch dẫn dắt.** Sau khi đã biết cách tính lợi tức, sinh viên chưa thấy vì sao cần giới hạn độ lớn của nó.

Nên tận dụng tiêu đề hoặc thay dòng đầu của L01-3-08 bằng một phát biểu động cơ ngắn:

> Lượt càng dài, càng nhiều phần thưởng được cộng.

Hình và công thức sau đó sẽ trả lời vấn đề vừa nêu.

**L01-3-09 — Mạch dẫn dắt.** Bảng ứng dụng thực tế có nguồn hiện xuất hiện sau cả hai tính chất toán học. Trong khi đó, ứng dụng quảng cáo đã được dùng từ L01-3-04 và ứng dụng robot rất cần thiết ngay khi định nghĩa lợi tức ở L01-3-05.

Giải pháp phù hợp với trần 72 trang là chuyển bảng ứng dụng của L01-3-09 lên ngay sau L01-3-06, giữ hình phân nhánh ở vị trí kết thúc phần kiến thức.

Để thực hiện mà không tăng số trang, có thể:

- Đưa bảng ứng dụng lên thay vị trí hiện tại của L01-3-07.
- Dịch trang truy hồi và trang cận xuống một vị trí.
- Đặt hình phân nhánh cùng phần kết của trang cận nếu bố cục cho phép sau khi rút gọn hình cận.

Tuy nhiên, phương án này có nguy cơ làm trang cận mang hai ý chính. **Tôi ưu tiên giữ thứ tự 11 trang hiện tại**, đưa một dòng ứng dụng có nguồn lên L01-3-03 hoặc L01-3-04, còn L01-3-09 đảm nhiệm việc so sánh tổng hợp và dẫn sang đánh giá nước đi. Cách này khắc phục phần lớn độ lệch trình tự mà vẫn giữ được bố cục và giới hạn một phần tử mới.

## Từ khái niệm đến bài toán con

Theo cách chấm dành cho Bài 01, mạch này đã hình thành được các liên hệ sau:

- **L01-3-02, L01-3-03 — Phần thưởng do bài toán quy định.** Dẫn tới việc lựa chọn phần thưởng có phản ánh đúng mục tiêu hay không. Mạch 6 khai thác tốt liên hệ này qua thay đổi mã hóa kết quả và phần thưởng đặt sai.
- **L01-3-04 — Phần thưởng trễ.** Dẫn tới việc xác định hành động trước nào góp phần tạo ra kết quả sau. Hình đã thể hiện được một trường hợp cụ thể, nhưng sinh viên vẫn cần tự khái quát thành vấn đề gán công.
- **L01-3-05, L01-3-06 — Lợi tức.** Dẫn tới việc đánh giá phần còn lại của lượt từ một mốc bất kỳ, chuẩn bị trực tiếp cho hàm giá trị.
- **L01-3-07 — Hệ thức truy hồi.** Cho phép tính lại kết quả của lượt đã kết thúc. Điều kiện cần đợi kết thúc đã được nêu, tạo động cơ tốt cho việc đánh giá trước khi biết kết quả.
- **L01-3-08 — Cận lợi tức.** Dẫn tới vấn đề định nghĩa lợi tức khi không có giới hạn chung về độ dài lượt. Liên hệ này còn yếu vì câu về robot chưa chính xác.
- **L01-3-09 — Nhiều diễn biến sau cùng một nước.** Dẫn tới việc đánh giá bằng kỳ vọng dưới một cách chơi xác định. Đây là liên hệ được cải thiện rõ nhất so với bản trước.

Các liên hệ trên phù hợp với phạm vi GC-RL-22. Không cần đưa bất kỳ thuật toán học nào vào mạch này.

## Kiểm tra mật độ và hình thức

**L01-3-03 và L01-3-09 — Mạch dẫn dắt, Trực quan hóa.** Hai trang bảng vẫn đáng kiểm tra bằng `deck_lint.py` sau chỉnh sửa. Đếm sơ bộ từ văn bản cho thấy L01-3-03 có khoảng 43 đơn vị nếu tính các công thức nội dòng và tiêu đề cột. L01-3-09 cũng có nguy cơ sát hoặc vượt trần 60 tùy cách xử lý công thức trong ô bảng và dòng nguồn. Đây là ước lượng, không phải kết quả chạy bộ kiểm tra chính thức.

Cách giảm mật độ có ích về nội dung:

- L01-3-03 dùng một ví dụ chung cho ba phi ví dụ.
- L01-3-04 giao việc so sánh hai phần thưởng đầu cho hình.
- L01-3-09 rút dòng quảng cáo và chuyển ngữ cảnh đánh giá DQN vào cột hệ thống.
- L01-3-08 để hình thể hiện số chuyển tối đa, dành chữ cho giả thiết và chứng minh.

Không cần thu nhỏ chữ hoặc thêm trang.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ có thể khắc phục bằng cách vi phạm luật cố định.

Hai câu hỏi về nội dung của lần nhận xét trước cũng đã có cơ sở giải quyết. Phần thưởng trễ có thể trình bày trên các trang hiện có, còn \(L=5\) đã được xác định là cận xét từ bàn trống. Vấn đề còn lại là cách thể hiện hai phạm vi độ dài lượt sao cho sinh viên không nhầm.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9. Kể được vì sao cần lợi tức và vì sao một ván chưa đủ, nhưng mục đích của cận tại L01-3-08 còn phải suy ra. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9. Phần thưởng, lợi tức và cách tính ngược đã có thể tự kể lại, còn điều kiện của trường hợp thưởng cuối và phản ví dụ về cận tại L01-3-05, L01-3-08 chưa rõ. |
| Mạch dẫn dắt | 8 | Mốc 8. Đoạn từ phần thưởng đến truy hồi rất liền mạch, còn thiếu động cơ vào L01-3-08 và ứng dụng có nguồn xuất hiện muộn tại L01-3-09. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9. Hình L01-3-04 và L01-3-06 mang được ý chính, còn nguồn gốc ô vàng ở L01-3-07 và các nước tiếp theo ở L01-3-09 chưa được vẽ rõ. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Định nghĩa và truy hồi đã nối tốt với số liệu, nhưng phạm vi tổng, điều kiện của cận và nguồn gốc số 5 ở L01-3-08 chưa đủ để tự kể trọn vẹn. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9. L01-3-07 có đủ trực giác, chứng minh và phép tính, còn L01-3-08 thiếu lý do của bất đẳng thức đầu và phát biểu quá mạnh về robot. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9. Phần thưởng trễ, điều kiện tính ngược và ba nhánh X 4 đã mở được các bài toán con, còn hệ quả của việc bỏ giới hạn độ dài lượt tại L01-3-08 chưa rõ. |
