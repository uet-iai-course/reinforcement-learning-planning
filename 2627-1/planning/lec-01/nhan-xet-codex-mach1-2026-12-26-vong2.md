# Nhận xét của Codex: mạch 1 "Học tăng cường và lập kế hoạch · Bài 01", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `2645f0d` cộng thay đổi chưa commit; 7 trang (L01-1-01, L01-1-02, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-26-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường và lập kế hoạch · Bài 01" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/1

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
Ảnh đính kèm là 7 trang của phần này, đúng thứ tự trình chiếu (L01-1-01, L01-1-02, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-07), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét sau chỉnh sửa — Bài 01, mạch 1

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở thế cờ \(p\), X muốn thắng nhưng phải chọn nước nhiều lần, mỗi nước có thể làm thay đổi lựa chọn về sau, và X chỉ biết cách chơi của O qua những ván đã chơi. Vì thế, em cần hiểu cách mô tả một bài toán trong đó người chơi học từ kinh nghiệm và kết quả của các quyết định trước có thể chỉ rõ khi ván cờ kết thúc. Phần mở đầu đi từ kiến thức xác suất cần dùng, mục tiêu và nội dung bài học đến tình huống chơi cờ, rồi đặt câu hỏi cần những thành phần nào để mô tả bài toán Học tăng cường (L01-1-01 đến L01-1-07).

### 2. Phương pháp và khái niệm

Mạch này chưa giới thiệu thuật toán. Em có thể kể lại cách đặt bài toán và một số khái niệm làm nền cho bài học.

#### Bài toán quyết định tuần tự — L01-1-06

**Ý tưởng.** Người chơi phải đưa ra một chuỗi quyết định, trong đó lựa chọn trước ảnh hưởng đến những lựa chọn còn lại.

Em đọc hình như sau.

- Đến phiên X. Muốn thắng thì phải có ba quân thẳng hàng.
- X chọn ô 4. Lúc này X chưa biết O sẽ đáp thế nào.
- Nếu O chọn ô 9, O có ba quân thẳng hàng ở hàng dưới và thắng ngay. X không còn cơ hội chọn tiếp.
- Nếu O chọn ô 1, X còn hai ô để chọn là 6 và 9. X chọn ô 6 thì có ba quân thẳng hàng ở hàng giữa và thắng.
- Cùng một nước đầu của X có thể dẫn đến hai kết quả khác nhau. Muốn đánh giá nước đó, em cần quan tâm đến những gì xảy ra sau nó.

**Ví dụ.** Chuỗi X đi ô 4, O đi ô 1, X đi ô 6.

**Phi ví dụ.** Phân loại ảnh có nhãn ngay. Em hiểu rằng đây là tình huống đối lập với việc phải đợi đến cuối ván mới biết kết quả.

Tuy nhiên, em còn ba chỗ chưa giải thích được đầy đủ.

- **L01-1-06:** Một bài toán có phản hồi ngay có còn là bài toán quyết định tuần tự hay không — **không rút ra được từ trang chiếu**. Em chưa phân biệt được đặc điểm định nghĩa với đặc điểm riêng của trò chơi này.
- **L01-1-06:** Vì sao phân loại ảnh không phải là quyết định tuần tự, xét theo ảnh hưởng của quyết định trước lên tình huống sau — **không rút ra được từ trang chiếu**. Trang chỉ nói đến thời điểm có nhãn.
- **L01-1-06:** Vì sao hình ghi “còn ô 6, 9” trong khi ô 6 đã có quân X — **không rút ra được từ trang chiếu** nếu chỉ nhìn bàn cờ nhỏ. Em phải dựa vào nhãn phía trên để đoán rằng dòng này mô tả thời điểm trước khi X đi ô 6.

#### Học từ kinh nghiệm — L01-1-07

**Ý tưởng.** X muốn thắng và có thể sử dụng những ván đã chơi để tìm hiểu cách O hành động.

Em thấy ba ván trước, trong đó X thắng hai ván và thua một ván. Mũi tên “kinh nghiệm” cho biết thông tin từ những ván đó có liên quan đến việc X chọn nước ở thế cờ hiện tại.

Em hiểu thêm được một điều so với trang trước. Bây giờ em biết X muốn đạt điều gì và X có nguồn thông tin nào để học.

Nhưng “luật của O: không có” nghĩa là O không có quy tắc chọn nước hay X không được biết trước quy tắc ấy — **không rút ra được từ trang chiếu (L01-1-07)**.

#### Nhãn trong học có giám sát — L01-1-02 và L01-1-06

Nhãn là đầu ra đúng. Ví dụ được nêu là nhãn của ảnh cần phân loại. Em hiểu nhãn có thể cho biết đáp án của một lần dự đoán.

Điểm thắng thua cuối ván có phải là nhãn chỉ nước đi đúng hay không — **không rút ra được từ trang chiếu (L01-1-02, L01-1-06)**. Đây cũng là một trong những điều trang mục tiêu hứa sẽ giải thích.

#### Các bài toán con của bài học — L01-1-03 đến L01-1-07

Từ sơ đồ nội dung, em có thể dự đoán:

- Muốn biết ai chọn nước và ai đáp lại thì học về tác tử và môi trường.
- Muốn đánh giá cả ván thì học về phần thưởng và lợi tức.
- Muốn chọn nước, đánh giá thế cờ và dự báo diễn biến thì học về chính sách, hàm giá trị và mô hình.
- Muốn nhận ra các thành phần ấy trong thực tế thì xem các ứng dụng.
- Muốn hiểu cách biểu diễn mục tiêu thì học giả thuyết phần thưởng.

Vì sao việc X muốn thắng lại dẫn đến vấn đề kiểm tra xem điểm số có biểu diễn đúng mục tiêu hay không — **không rút ra được từ trang chiếu (L01-1-05, L01-1-07)**. Em thấy hai ý này xuất hiện riêng rẽ.

Các thuật ngữ như chính sách tất định, hàm giá trị và mô hình mới xuất hiện trong mục tiêu và sơ đồ nội dung. Em chưa có đủ thông tin để giải thích chúng, nhưng hiểu rằng đó là nội dung sẽ được học sau.

### 3. Các công thức chính

#### Kỳ vọng — L01-1-02

\[
\mathbb E[Z]=\sum_z z\,\Pr(Z=z)
\]

Em hiểu công thức bằng lời như sau.

- \(Z\) là điểm cuối ván, thắng được 1, các kết quả khác được 0.
- \(z\) là một giá trị điểm có thể nhận được.
- \(\Pr(Z=z)\) là xác suất nhận được điểm đó.
- Nhân từng điểm với xác suất tương ứng rồi cộng lại. Kết quả là điểm trung bình theo xác suất của các ván.

Vì chỉ có hai mức điểm 0 và 1, phần của những ván không thắng đóng góp 0 vào trung bình. Phần còn lại là xác suất thắng.

#### Kỳ vọng có điều kiện — L01-1-02

\[
\mathbb E[Z\mid Y=y]
=\sum_z z\,\Pr(Z=z\mid Y=y)
=\Pr(Z=1\mid Y=y)
\]

- \(Y\) là thế cờ mà ván chơi đi qua.
- \(y\) là một thế cờ cụ thể.
- Phần gạch chân cho em biết phải giữ cùng một điều kiện khi tính trung bình và khi tính từng xác suất.
- Em hiểu công thức đang xét riêng những ván đi qua thế cờ đó. Trong nhóm này, điểm trung bình chính là xác suất X thắng.

Công thức thứ hai giúp em hình dung có thể đánh giá một thế cờ bằng khả năng thắng khi ván chơi đi qua thế cờ ấy.

Tuy vậy:

- **L01-1-02:** Cách chuyển từ tổng sang xác suất thắng bằng cách thay riêng hai giá trị 0 và 1 chưa được viết ra. Em có thể tự suy luận dựa vào kiến thức xác suất tiên quyết.
- **L01-1-02, L01-1-07:** Có thể lấy hai ván thắng trong ba ván minh họa để kết luận xác suất thắng từ \(p\) là \(2/3\) hay không — **không rút ra được từ trang chiếu**. Em chưa biết ba ván được chọn như thế nào và X chơi theo cùng một cách hay không.

#### Quy ước thời gian — L01-1-02

Em hiểu \(t\) đếm những lần X ra quyết định, bắt đầu từ 0. O đi sau X và trước lần X chọn tiếp theo.

Ghép với L01-1-06, em có thể kể rằng X đi ô 4 ở lần chọn đầu, O đáp ô 1, rồi X đi ô 6 ở lần chọn sau. Quy ước này đọc được dễ dàng hơn khi đã thấy ví dụ.

---

## Đánh giá chung sau chỉnh sửa

**Bản mới tiến bộ rõ nhất ở việc biến tình huống chơi cờ thành một bài toán có mục tiêu, có sự bất định và có nguồn kinh nghiệm để học.** Hai trang L01-1-06 và L01-1-07 hiện đã tạo thành một cặp mở bài khá tốt.

Điểm còn yếu nhất là sự phân biệt giữa **bản chất của quyết định tuần tự** và **đặc điểm riêng của ví dụ chơi cờ**. Nếu chỉ nhớ ba gạch đầu dòng của L01-1-06, sinh viên có thể kết luận nhầm rằng phản hồi phải trễ thì bài toán mới có tính tuần tự.

Tôi lấy bảy ảnh đính kèm và `mach.md` làm căn cứ chấm, đối chiếu với `nhan-xet-truoc.md` và `cac-mach-khac.md`. Đường dẫn trực tuyến không truy cập được trong lần kiểm tra này. Các tệp được cung cấp đã đủ để đánh giá bản hiện tại, bao gồm thứ tự xuất hiện của các đoạn chữ.

Toàn bài có 72 trang theo các tệp được gửi. Các đề xuất dưới đây giữ nguyên số trang.

## Đối chiếu với nhận xét lần trước

### L01-1-01 — Bìa

**Đánh giá: Giữ nguyên là phù hợp.**

Bìa gọn, tên bài rõ, thông tin học phần và học kỳ đầy đủ. Không cần bổ sung luận điểm hay câu dẫn.

### L01-1-02 — Tiên quyết và quy ước

**Đánh giá: Đã thực hiện gần như đầy đủ, hiệu quả tốt.**

Cả bốn đề xuất chính lần trước đều đã được tiếp thu.

- Đã nối công thức kỳ vọng có điều kiện với xác suất thắng.
- Đã sửa nghĩa của \(Y\) thành “thế cờ đi qua”.
- Đã thay cách nói về phản hồi bằng “O đáp trước \(t+1\)”.
- Đã sử dụng kiến thức về nhãn trong phi ví dụ ở L01-1-06.

Phần gạch chân điều kiện trong cả hai vế của công thức đặc biệt hữu ích. Sinh viên nhìn thấy ngay phần thay đổi giữa kỳ vọng thông thường và kỳ vọng có điều kiện.

Dòng cuối của công thức cũng chuẩn bị tốt cho ý nghĩa của hàm giá trị tại L01-4-06 và L01-4-08.

**Phần còn thiếu:** Nhận xét lần trước coi việc nối thêm xác suất thắng là đã có dòng thay số. Cách đánh giá này hơi rộng. Bản hiện tại đã có kết quả sau khi thay, nhưng chưa cho thấy phép thay hai mức điểm 0 và 1.

### L01-1-03 và L01-1-04 — Mục tiêu học tập

**Đánh giá: Đã chỉnh cách diễn đạt, chưa gộp trang. Việc giữ hai trang là hợp lý.**

Các mục tiêu hiện rõ hành động sinh viên phải thực hiện hơn:

- “Viết chính sách tất định thành một phân phối.”
- “Tính giá trị bằng cách liệt kê các diễn biến.”
- “Giải thích vì sao mô hình sai có thể gây chọn sai.”

Đây là những mục tiêu kiểm tra được và khớp với nội dung thực tế của bài.

Tôi **không giữ điểm trừ của lần nhận xét trước về số trang mục tiêu**. Theo luật được cung cấp, mỗi trang mục tiêu có 3–5 dòng. L01-1-03 có 5 dòng và L01-1-04 có 4 dòng. Cả hai đều đạt yêu cầu.

Gộp xuống năm mục tiêu có thể làm mất những phân biệt quan trọng của Bài 01, nhất là chính sách tất định, hậu quả của mô hình sai và hai dạng thất bại của giả thuyết phần thưởng.

Nên giữ cả chín mục tiêu, cải thiện cách người học nhận ra quan hệ giữa chúng với sơ đồ nội dung.

### L01-1-05 — Nội dung

**Đánh giá: Đã thực hiện một phần, hình thức tốt, cần chỉnh độ chính xác.**

Đã bổ sung “khi nào tối đa lợi tức” ở khối 7. Sơ đồ sáu khối vẫn là một điểm mạnh. Các dòng phụ giúp sinh viên hiểu chức năng của từng phần ngay cả khi chưa biết thuật ngữ chuyên môn.

Có hai hạn chế:

- Dòng mới được thêm vào trong khi dòng “điều kiện áp dụng” vẫn được giữ, khiến khối 7 có hai dòng diễn giải gần nghĩa.
- “Tối đa lợi tức” chưa thể hiện đúng đối tượng của giả thuyết phần thưởng trong bài là **lợi tức kỳ vọng**.

### L01-1-06 — Bài toán quyết định tuần tự

**Đánh giá: Trang tiếp thu nhiều đề xuất nhất, nhưng còn một vấn đề quan trọng về khái niệm.**

Đã thực hiện tốt:

- Bỏ phần phân tích nước đôi của X ở ô 9 khỏi hình trình chiếu cuối.
- Dùng thống nhất nước X đi ô 4 với ví dụ xuyên suốt bài.
- Gắn nhãn “O 9” và “O 1 → X 6” cho hai nhánh.
- Tô hai ô 6 và 9 để làm nổi bật lựa chọn còn lại.
- Giữ phi ví dụ ở trạng thái cuối, sau lượt bấm thứ tư.
- Đưa sự bất định về nước đáp của O vào hình.

Những thay đổi này giải quyết phần lớn khó khăn của sinh viên khi đọc lại trang tĩnh. Đặc biệt, thứ tự hai nước ở nhánh dưới hiện đã đọc được.

Đã thực hiện chưa trọn vẹn:

- Hai thời điểm trước và sau khi X đi ô 6 vẫn nằm trên cùng một bàn cờ nhỏ.
- Phi ví dụ có mặt nhưng lý do loại trừ chưa nêu đúng đặc trưng cần phân biệt.
- Chưa có dấu hiệu trực quan nối từng tính chất với các khối nội dung ở L01-1-05.

Ngoài ra, mô tả hình trong `mach.md` vẫn còn câu về X đánh ô 9 tạo hai đe dọa. Ảnh cuối và các lượt bấm được ghi không cho thấy phần phân tích đó. Tôi chấm theo ảnh, không trừ điểm vì chi tiết này. Nên đồng bộ lại mô tả hình để tránh nhầm khi bảo trì tài liệu.

### L01-1-07 — Vấn đề trung tâm

**Đánh giá: Đã thực hiện rất tốt phần hình và câu dẫn, chưa mở rộng câu hỏi.**

Những đề xuất quan trọng nhất đã được tiếp thu:

- Có mục tiêu “X muốn thắng”.
- Có ràng buộc “chỉ biết O qua các ván đã chơi”.
- Có ba ván minh họa với kết quả thắng, thua, thắng.
- Có mũi tên kinh nghiệm trở về thế cờ hiện tại.
- Có thẻ thể hiện thông tin X không được cung cấp.

Đây là cải thiện lớn nhất của cả mạch về ý đồ sư phạm. Sinh viên nhìn hình có thể kể được X muốn gì, đang đứng trước quyết định nào và có thông tin gì để học.

Câu hỏi trung tâm vẫn giữ nguyên. Câu hỏi này phù hợp với phần lớn nội dung bài và được trả lời trực tiếp ở L01-7-01. Tuy nhiên, phần biểu diễn mục tiêu chưa được gợi ra rõ bằng lời.

Một đề xuất của lần trước cần điều chỉnh lại là thẻ “luật của O: không có”. Bản mới đã làm đúng đề xuất, nhưng chính cách diễn đạt được đề xuất trước đây chưa đủ chính xác.

---

## Những điểm cần sửa, theo thứ tự ưu tiên

### 1. Làm rõ điều gì khiến bài toán có tính tuần tự

**L01-1-06 — Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh**

Ba gạch đầu dòng hiện nay đặt ngang hàng ba nhận xét:

- X chọn nhiều lần.
- Nước trước đổi lựa chọn sau.
- Kết quả có khi hết ván.

Sinh viên rất dễ ghi nhớ cả ba như những điều kiện bắt buộc của một bài toán quyết định tuần tự.

Trong khi đó, ý quan trọng nhất là **quyết định hiện tại có thể ảnh hưởng đến tình huống hoặc lựa chọn trong tương lai**. Việc biết kết quả thắng thua ở cuối ván là một đặc điểm của ví dụ này.

Sự phân biệt ấy đặc biệt cần thiết vì ở phần sau của chính bài giảng, sinh viên sẽ gặp phần thưởng nhận ngay và những tình huống chỉ có một lần chọn trong mỗi lượt.

**Đề xuất sửa ngay trên L01-1-06**, giữ bốn lượt bấm:

- ⟨Bấm 1⟩ X chọn nhiều lần.
- ⟨Bấm 2⟩ **Lựa chọn trước ảnh hưởng tình huống sau.**
- ⟨Bấm 3⟩ Hết ván mới biết thắng thua.
- ⟨Bấm 4⟩ Phân loại ảnh độc lập. Dự đoán không đổi ảnh sau.

Phần chữ này khoảng 30 âm tiết. Có thể trình bày hai dòng đầu thành một nhóm, làm đậm dòng thứ hai và đặt dòng thứ ba sát hình kết quả hai ván.

Cách bố trí đó giúp sinh viên tự phân biệt:

- Đặc điểm cốt lõi của quyết định tuần tự.
- Một hệ quả có thể gặp trong trò chơi.
- Một trường hợp thiếu đặc điểm cốt lõi.

**Điểm cần sửa nhất trong phi ví dụ hiện tại** là “nhãn có ngay”. Thời điểm có nhãn chưa đủ để giải thích tính độc lập của các quyết định. Dự đoán sai một ảnh thông thường không làm thay đổi ảnh tiếp theo trong tập dữ liệu. Đó mới là sự đối lập trực tiếp với việc đánh một quân làm thay đổi bàn cờ.

### 2. Tách hai thời điểm trên nhánh O đi ô 1

**L01-1-06 — Trực quan hóa, Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh**

Đây là vấn đề hình ảnh cụ thể còn lại sau chỉnh sửa.

Ở trạng thái cuối, nhánh dưới đồng thời thể hiện:

- Ô 6 được tô vàng vì còn có thể chọn.
- Ô 6 đã có quân X.
- Đường 4–5–6 đã được gạch để chỉ chiến thắng.
- Nhãn “còn ô 6, 9”.

Sinh viên phải tự khôi phục một thời điểm không còn được vẽ trên hình. Mặc dù nhãn “O 1 → X 6” đã giúp xác định thứ tự, hình vẫn đưa ra hai thông tin thuộc hai thời điểm khác nhau.

**Đề xuất hình thay thế trên cùng trang:**

- Bên trái là bàn \(p\) với bốn ô trống 1, 4, 6, 9. Quân X mới đi ở ô 4 được khoanh khi bắt đầu xét nước đi.
- Nhánh trên có một bàn kết thúc sau O đi ô 9, gạch hàng 7–8–9, ghi “O thắng”.
- Nhánh dưới có **hai bàn nối tiếp nhau**:
  - Bàn sau O đi ô 1. Hai ô 6 và 9 còn trống, tô vàng, ghi “còn ô 6, 9”.
  - Một mũi tên ghi “X 6” dẫn sang bàn cuối. Ô 6 có quân X, gạch hàng 4–5–6, ghi “X thắng”.

Có thể sử dụng khoảng trắng bên phải hình hiện nay bằng cách dịch khối chữ sang phải và giảm khoảng trống giữa các thành phần. Không cần thu nhỏ chữ.

Thứ tự xuất hiện nên đồng bộ với các lượt bấm:

- Khi nói X chọn nhiều lần, làm nổi bật hai lần X chọn.
- Khi nói quyết định trước ảnh hưởng tình huống sau, làm nổi bật hai ô trống ở bàn trung gian.
- Khi nói về kết quả, hiện hai đường thắng.
- Cuối cùng hiện phi ví dụ và giữ nguyên toàn bộ cây.

Hình này còn có lợi thế là bàn trung gian chính là thế cờ sẽ được sử dụng tại L01-2-05 và L01-4-01. Chưa cần giới thiệu ký hiệu \(q\) tại đây.

Nên thêm nhãn nhỏ **“hai cách đáp”** hoặc **“hai nhánh minh họa”** tại điểm phân nhánh. Sau X đi ô 4, O còn có thể đi ô 6. Hai nhánh hiện tại là hai trường hợp được chọn để minh họa, chưa phải toàn bộ khả năng. Nhãn này tránh cho sinh viên hiểu nhầm rằng mỗi nhánh có xác suất một nửa.

### 3. Phân biệt luật chơi, cách O chọn nước và thông tin X có

**L01-1-07 — Ý đồ của mạch, Hiểu trực quan thuật toán, Mạch dẫn dắt**

Thẻ hiện tại ghi:

> luật của O: không có

Một sinh viên lần đầu học có thể hiểu theo ba cách:

- O được phép đi tùy ý, kể cả vi phạm luật trò chơi.
- O không có quy tắc hành động ổn định.
- O có cách chọn nước nhưng X chưa biết trước.

Ý thứ ba phù hợp với câu dẫn và tình huống mà bài muốn đặt ra.

Đề xuất thay thẻ bằng:

> **Chưa biết cách O chọn**

Giữ nét đứt, tăng độ tương phản của chữ xám và giữ nguyên mũi tên kinh nghiệm.

Đây là một sửa đổi nhỏ nhưng có giá trị về sau. Sinh viên sẽ dễ hiểu tại sao người học chưa biết cách O chọn, trong khi người phân tích bài toán vẫn có thể giả thiết O chọn đều để tính kỳ vọng.

Cần tránh tạo ấn tượng rằng mọi bài toán Học tăng cường đều bắt buộc phải hoàn toàn không biết mô hình môi trường. Sự thiếu thông tin ở đây là ràng buộc của tình huống mở bài.

### 4. Cho sinh viên nhìn thấy phép thay điểm 0 và 1

**L01-1-02 — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh**

Công thức thứ hai hiện đúng và đã được cải thiện đáng kể. Tuy nhiên, chính phép rút gọn khiến nó có ý nghĩa đối với trò chơi lại diễn ra trong đầu người đọc.

Đề xuất giữ công thức kỳ vọng thông thường, thay công thức hiển thị thứ hai bằng một khối căn dòng:

\[
\begin{aligned}
\mathbb E[Z\mid Y=y]
&=0\cdot\Pr(Z=0\mid Y=y)\\
&\quad+1\cdot\Pr(Z=1\mid Y=y)\\
&=\Pr(Z=1\mid Y=y).
\end{aligned}
\]

Đây vẫn là hai khối công thức hiển thị trên trang, sử dụng đúng cách mã hóa điểm của ví dụ chung.

Có thể cho số hạng mang hệ số 0 mờ đi ở một lượt bấm, sau đó làm nổi bật xác suất thắng. Ở trạng thái cuối vẫn giữ phép thay đầy đủ.

Phần chữ có thể rút thành:

> Kỳ vọng là trung bình theo xác suất.
> \(Z\) nhận 1 khi X thắng, còn lại 0.
> \(Y=y\) giới hạn các ván qua thế đang xét.

Giữ dòng nhãn và quy ước thời gian, rút gọn thêm lời dẫn nếu cần để bảo đảm trần 40 âm tiết.

Khi đó sinh viên có thể tự kể bằng một câu rất ngắn: *Trong những ván đi qua cùng thế cờ, chỉ ván thắng đóng góp vào điểm trung bình.*

Không nên đưa xác suất \(1/3\), \(2/3\) hay các chính sách cụ thể vào trang này. Các số đó cần những giả thiết về cách chơi chưa được giới thiệu.

**Lưu ý liên quan đến L01-1-07:** Ba ván cũ có hai ván thắng chỉ cho thấy hai kết quả thắng trong mẫu minh họa. Chưa đủ căn cứ đồng nhất tần suất đó với xác suất thắng thực của một chính sách. Nên giữ dòng “các ván đã chơi” và có thể đổi thành “ví dụ các ván cũ” để thể hiện rõ tính minh họa.

### 5. Nối trực tiếp các khó khăn của trò chơi với sơ đồ nội dung

**L01-1-05, L01-1-06, L01-1-07 — Từ lý thuyết đến thuật toán, Mạch dẫn dắt**

Đề xuất này của lần nhận xét trước vẫn đáng thực hiện.

Sơ đồ L01-1-05 đã trình bày đúng thứ tự, nhưng khi chuyển sang L01-1-06, sinh viên phải tự nhớ lại sáu khối và ghép chúng với hình bàn cờ.

Nên dùng lại huy hiệu tròn xanh của sơ đồ nội dung, gắn vào thành phần tương ứng trong hình hoặc bên cạnh dòng chữ. Các số này là số mạch đã công khai trên sơ đồ.

Cách liên kết cụ thể:

- **L01-1-06, huy hiệu ②:** đặt cạnh X và điểm phân nhánh của O. Sinh viên nhận ra vấn đề ai chọn, ai đáp và thông tin nào được nhận.
- **L01-1-06, huy hiệu ③:** đặt cạnh cặp kết quả thắng và thua. Sinh viên nhận ra nhu cầu đánh giá cả lượt.
- **L01-1-06, huy hiệu ④:** đặt cạnh hai ô còn được chọn và nhãn chưa biết nước đáp. Sinh viên nhận ra nhu cầu có quy tắc chọn, đánh giá thế cờ và dự báo.
- **L01-1-07, huy hiệu ⑥:** đặt cạnh “X muốn thắng”. Sinh viên có điểm tựa để nhớ vấn đề biểu diễn mục tiêu.

Đối với khối 5, có thể cải thiện ngay trên L01-1-05 bằng cách đổi dòng phụ “nhận diện thực tế” thành **“tìm bốn thành phần”**. Dòng này chỉ rõ nhiệm vụ của người học khi chuyển từ bàn cờ sang một ứng dụng.

Không cần đưa bảy hệ quả của giả thuyết phần thưởng vào mạch mở đầu. Bài đã dành L01-6-07 đến L01-6-09 cho việc đó.

### 6. Điều chỉnh lời dẫn về mục tiêu ở khối 7 và câu hỏi trung tâm

**L01-1-05, L01-1-07 — Ý đồ của mạch, Từ lý thuyết đến thuật toán**

Dòng “khi nào tối đa lợi tức” ở L01-1-05 đã làm sơ đồ rõ hơn, nhưng vẫn có thể khiến người học hiểu rằng nhiệm vụ là đạt lợi tức lớn nhất trong một ván cụ thể.

Ở bài này, đối tượng được tối đa hóa là kỳ vọng của lợi tức. Chính sự khác biệt đó giải thích tại sao cần ôn kỳ vọng ngay từ đầu.

Đề xuất trình bày khối 7 gồm:

- Tiêu đề **Tổng kết**.
- Dòng phụ *lợi tức kỳ vọng*.
- Dòng dưới **điều kiện áp dụng**.

Trên L01-1-07, có thể giữ hình hiện tại, rút câu dẫn và mở rộng nhẹ câu hỏi trong cùng một hộp theo NT11.

> X muốn thắng, chỉ biết O qua kinh nghiệm.
>
> **Câu hỏi:** Mô tả bài toán Học tăng cường cần gì, và khi nào điểm số phản ánh mục tiêu?

Cách viết này giữ được cả hai vấn đề của bài:

- Mô tả các thành phần của bài toán.
- Xác định điều kiện để biểu diễn mục tiêu bằng phần thưởng.

Nó cũng khớp với hai ý kết luận ở L01-7-01. Không cần đưa câu trả lời lên trang mở đầu.

### 7. Làm rõ cấu trúc hai trang mục tiêu

**L01-1-03, L01-1-04 — Mạch dẫn dắt, Trực quan hóa**

Hai trang hiện cùng tiêu đề và cùng câu dẫn. Số thứ tự liên tục giúp nhận ra đây là một danh sách, nhưng chưa giúp người học phân nhóm chín mục tiêu.

Đề xuất giữ nguyên hai trang, dùng lại kiểu huy hiệu của L01-1-05 ở lề phải từng mục tiêu:

- L01-1-03, mục 1–2 thuộc khối 2.
- L01-1-03, mục 3 thuộc khối 3.
- L01-1-03, mục 4–5 và L01-1-04, mục 6 thuộc khối 4.
- L01-1-04, mục 7 thuộc khối 5.
- L01-1-04, mục 8–9 thuộc khối 6.

Đặc biệt, mục 6 về mô hình sai đang bị ngắt khỏi hai mục tiêu về chính sách và giá trị do chuyển trang. Huy hiệu chung sẽ giúp sinh viên nhận ra cả ba cùng thuộc một nhóm.

Đây là tinh chỉnh về tổ chức thông tin. Không cần cắt bớt mục tiêu hoặc đưa định nghĩa của các thuật ngữ lên hai trang này.

---

## Đánh giá trình tự và khả năng tự học

### Trình tự của mạch

Thứ tự hiện tại phù hợp với khung mở đầu của NT-RL-14:

**Bìa → Tiên quyết và quy ước → Mục tiêu → Nội dung → Bài toán minh họa → Vấn đề trung tâm.**

Không phát hiện sự đảo thứ tự lớn cần sửa.

Có hai chỗ chuyển còn cần hỗ trợ người học:

- **L01-1-02 → L01-1-03 — Mạch dẫn dắt:** Sinh viên vừa thấy kỳ vọng có điều kiện nhưng phải đọc qua hai trang mục tiêu và một sơ đồ mới gặp thế cờ cụ thể. Phép thay 0 và 1 cùng lời giải thích về xác suất thắng sẽ giúp kiến thức tiên quyết có ý nghĩa ngay tại chỗ.
- **L01-1-05 → L01-1-06 — Mạch dẫn dắt:** Sơ đồ nội dung chuyển sang tình huống chơi cờ mà chưa có dấu hiệu nối từng khó khăn với phần sẽ giải quyết. Nên sử dụng huy hiệu thống nhất như đề xuất trên.

Chỗ chuyển **L01-1-06 → L01-1-07** đã được cải thiện rất tốt. “Chưa biết nước đáp” và “chỉ biết O qua các ván đã chơi” hiện bổ sung cho nhau. Điểm còn lại chỉ là cách viết thẻ về luật của O.

### Khả năng tự kể lại sau khi học

Sau bản chỉnh sửa này, một sinh viên có thể tự trả lời khá tốt:

- X muốn gì?
- X có thể gặp những kết quả khác nhau nào sau cùng một nước đi?
- X có thông tin từ đâu để học?
- Vì sao điểm trung bình của kết quả thắng 1, khác 0 liên quan đến xác suất thắng?

Ba câu vẫn dễ khiến sinh viên phải nhờ giảng viên giải thích là:

1. Vì sao dự đoán nhãn ảnh độc lập không phải quyết định tuần tự?
2. Nếu nhận được phản hồi ngay, bài toán có còn tính tuần tự không?
3. Vì sao mục tiêu muốn thắng dẫn đến việc phải kiểm tra cách biểu diễn mục tiêu bằng điểm số?

Đây là ba khoảng trống đáng xử lý trước khi chỉnh thêm màu sắc, khoảng trắng hay phong cách trình bày.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ có thể khắc phục bằng cách vi phạm luật cố định của học phần.

Hai câu hỏi của lần nhận xét trước về bản trình chiếu tĩnh và ngoại lệ NT11 cũng không còn cần thiết cho việc chấm bản này. Phi ví dụ đã được giữ ở trạng thái cuối, còn trang vấn đề trung tâm có đúng một hộp câu hỏi.

Không trừ điểm vì bìa thiếu luận điểm, vì chưa có câu trả lời ở L01-1-07, vì giữ hai trang mục tiêu đúng mật độ, hoặc vì bài không có thuật toán.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9. Mục tiêu của X và nguồn kinh nghiệm đã rõ, còn phải suy luận quan hệ giữa việc muốn thắng và biểu diễn mục tiêu bằng điểm số ở L01-1-05, L01-1-07. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Kể được diễn biến và lý do cần xét quyết định sau, nhưng phi ví dụ chưa phân biệt đúng tính tuần tự với thời điểm nhận phản hồi ở L01-1-06. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9. Đúng trình tự mở đầu, chuyển từ ví dụ đến vấn đề trung tâm đã tốt, còn thiếu liên kết trực tiếp giữa L01-1-05 và L01-1-06. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9. Sơ đồ nội dung và hình kinh nghiệm mang ý chính, nhưng nhánh dưới L01-1-06 vẫn gộp hai thời điểm khiến ô 6 vừa trống vừa có quân. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9. Các đại lượng đã có nghĩa và kết quả đã nối với xác suất thắng, còn thiếu phép thay tường minh hai mức điểm 0 và 1 ở L01-1-02. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Có trực giác bằng cây diễn biến và kết quả xác suất đúng, còn thiếu lý do trực quan loại trừ phi ví dụ ở L01-1-06 và phép rút gọn xác suất ở L01-1-02. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. Sơ đồ L01-1-05 đã nêu các nhiệm vụ con, nhưng sinh viên vẫn phải tự ghép từng khó khăn ở L01-1-06, L01-1-07 với phần giải quyết tương ứng. |
