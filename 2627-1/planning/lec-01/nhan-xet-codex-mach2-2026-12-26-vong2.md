# Nhận xét của Codex: mạch 2 "Tác tử, môi trường và tín hiệu học", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `2645f0d` cộng thay đổi chưa commit; 14 trang (L01-2-00, L01-2-01, L01-2-02, L01-2-03, L01-2-04, L01-2-05, L01-2-06, L01-2-07, L01-2-08, L01-2-09, L01-2-10, L01-2-11, L01-2-12, L01-2-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-26-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,57).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Tác tử, môi trường và tín hiệu học" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/2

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
Ảnh đính kèm là 14 trang của phần này, đúng thứ tự trình chiếu (L01-2-00, L01-2-01, L01-2-02, L01-2-03, L01-2-04, L01-2-05, L01-2-06, L01-2-07, L01-2-08, L01-2-09, L01-2-10, L01-2-11, L01-2-12, L01-2-13), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-2-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét sau chỉnh sửa — Mạch 2: Tác tử, môi trường và tín hiệu học

**Phạm vi đánh giá:** L01-2-00 đến L01-2-13, gồm 14 trang. Tôi ưu tiên ảnh chụp hiện tại, đối chiếu công thức và lượt bấm với `mach.md`, sử dụng `cac-mach-khac.md` để xác định kiến thức sinh viên đã có và những bài toán mà mạch này chuẩn bị. Trang web không truy cập được trong phiên đánh giá, nhưng các tệp và ảnh được cung cấp đủ để thực hiện việc nhận xét.

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Ở thế cờ \(p\), em muốn X thắng nhưng chỉ điều khiển được nước đi của X, còn O có thể đáp theo nhiều cách và kết quả có khi phải đợi đến hết ván. Vì vậy, em cần biết ai quyết định, ai phản hồi và phản hồi ấy cho em biết điều gì để học cách chơi. Phần này đi từ việc phân biệt tác tử với môi trường, qua vòng tương tác và giới hạn của quan sát, đến việc phân biệt phần thưởng với nhãn và nhận diện các thành phần đó trong những hệ thống thực tế.

### 1.2. Các khái niệm và cách chúng hoạt động

Mạch này không giới thiệu thuật toán. Em kể lại các khái niệm và quá trình tương tác theo điều em đọc được trên mặt trang.

#### Tác tử — L01-2-01 đến L01-2-03

Tác tử là phần nhận quan sát và quyết định hành động hợp lệ.

- Trong ván cờ, X nhìn bàn cờ rồi chọn một ô trống.
- Nước của O nằm ngoài quyền quyết định của X, nên không thuộc tác tử đang xét.
- Với robot, chương trình chọn lệnh là tác tử. Bánh xe và cảm biến thuộc môi trường vì hoạt động theo quy luật vật lý.

Em hiểu ranh giới tác tử có thể nằm bên trong thân robot. Tuy nhiên, chương trình ra lệnh gì, cảm biến gửi thông tin gì và vì sao điều khiển được lệnh mà không trực tiếp điều khiển được kết quả vật lý thì **không rút ra được từ trang chiếu (L01-2-03)** một cách cụ thể.

#### Môi trường và vòng tương tác — L01-2-04, L01-2-05

Môi trường là phần bên ngoài tác tử, trả lại quan sát và phần thưởng theo luật sau khi tác tử hành động.

Em có thể kể diễn biến một ván như sau.

1. X nhìn thấy bàn cờ hiện tại.
2. X chọn ô 4.
3. O đáp ô 1. X nhận phần thưởng bằng 0 và nhìn thấy bàn cờ mới.
4. X chọn ô 6, hoàn thành hàng ngang và thắng.
5. X nhận phần thưởng bằng 1. Ván kết thúc.

Mặc dù có ba quân được đặt thêm, X chỉ ra quyết định hai lần. Nước của O thuộc phản hồi của môi trường.

Sổ X tự ghi thuộc tác tử vì X tự ghi và thay đổi nó. Đây là một phi ví dụ của môi trường.

#### Trạng thái và quan sát — L01-2-06

Trạng thái là cấu hình mà luật của môi trường sử dụng. Quan sát là phần thông tin tác tử nhận được.

Trong trò chơi cờ, X thấy cả bàn. Với robot, ở ba ô đầu, cảm biến đều báo sạch dù robot đang đứng ở những vị trí khác nhau.

Vì thế, thông tin “sạch” không đủ để xác định robot đang ở ô nào. Đây là ví dụ cho việc một quan sát có thể tương ứng với nhiều trạng thái.

Em thấy robot đi sang phải ba lần, ô cuối có rác và robot dừng khi hết bốn lệnh. Tuy nhiên:

- Thành phần thứ hai trong mỗi trạng thái có phải số lệnh đã dùng hay không, **không rút ra được từ trang chiếu (L01-2-06)** một cách chắc chắn.
- Robot có những lệnh nào, mục tiêu của nó là gì và việc không phân biệt được ba ô sạch gây khó khăn cụ thể nào, **không rút ra được từ trang chiếu (L01-2-06)**.
- Vì sao cứ có cùng quan sát thì robot nhất thiết chọn cùng hành động, **không rút ra được từ trang chiếu (L01-2-06)**. Em chưa biết robot có được nhớ những lần đi trước hay được chọn ngẫu nhiên hay không.

#### Hai cách phân loại môi trường — L01-2-07

Có hai điều cần xét riêng.

- Khi đã biết trạng thái và hành động, kết quả có luôn xác định hay có thể ngẫu nhiên?
- Tác tử có nhìn thấy đủ thông tin về trạng thái hay không?

Trong ví dụ cờ, X nhìn thấy cả bàn nhưng O chọn ngẫu nhiên. Trong ví dụ robot, robot chỉ thấy ô hiện tại dù cách di chuyển được xếp vào loại tất định.

Em hiểu nhìn thấy đầy đủ vẫn có thể gặp kết quả ngẫu nhiên, còn quan sát thiếu vẫn có thể xảy ra trong môi trường tất định.

Em cũng đọc được hai hướng xử lý là lấy trung bình nhiều ván và sử dụng lịch sử. Nhưng vì sao lịch sử giúp robot biết thêm điều gì, cũng như ý nghĩa của hai ô xám còn lại trong lưới, **không rút ra được từ trang chiếu (L01-2-07)**.

#### Tín hiệu học và ba dạng học — L01-2-08, L01-2-09

Tín hiệu học là thông tin người học nhận về đầu ra hay hành động.

- **Học có giám sát:** mỗi mẫu có một đầu ra đúng. Ở bàn cờ \(p\), có người chỉ cho X đánh ô 9. X có thể học bắt chước nước của kiện tướng.
- **Học không giám sát:** nhận dữ liệu không có nhãn rồi tìm cấu trúc, chẳng hạn chia các ảnh ô sàn thành nhóm.
- **Học tăng cường:** tự chọn hành động rồi nhận phần thưởng đánh giá kết quả. X đi ô 4 và nhận 0. Không ai cho biết ô 9 là nước nên chọn.

Điểm của một ván do kiện tướng chơi không trực tiếp đánh giá hành động của X trong ván đang xét.

Tuy nhiên, nếu tín hiệu học phải là thông tin về đầu ra hay hành động thì trong trường hợp chỉ có các ảnh chưa gắn nhãn, tín hiệu ấy chính xác là gì, **không rút ra được từ trang chiếu (L01-2-08, L01-2-13b)**.

#### Học tăng cường khác học có giám sát — L01-2-10

Em hiểu bốn khác biệt trong ví dụ đang xét.

- Học có giám sát được cung cấp nhãn, còn X nhận phần thưởng.
- Việc đánh giá nước đi có thể phải đợi đến cuối ván.
- X chưa biết kết quả của những nước chưa thử.
- Cách X chơi ảnh hưởng đến những thế cờ X sẽ gặp và dữ liệu mà X có thể học từ đó.

Nếu X luôn chọn ô 1 ở \(p\), X không gặp được thế cờ \(q\) của ván mẫu.

Em hiểu cần một đại lượng để đánh giá cả ván. Còn cách xác định nước nào góp phần vào chiến thắng, nên tiếp tục dùng nước đã biết hay thử nước khác, là những vấn đề em có thể nghĩ tới nhưng **không rút ra được từ trang chiếu (L01-2-10)** như những bài toán con được chủ động đặt ra.

#### Liên hệ thực tế — L01-2-11 đến L01-2-13

Em có thể áp dụng cách phân chia trên vào ba hệ thống.

- InstructGPT có tác tử là mô hình ngôn ngữ, nhận điểm từ bộ chấm cố định.
- TD-Gammon có tác tử là chương trình chơi backgammon, môi trường gồm bàn, xúc xắc và đối thủ.
- AlphaGo sử dụng nhãn rồi đến phần thưởng.

Câu hỏi về robot giúp em hiểu biết luật không đồng nghĩa với có quyền thay đổi luật.

Em làm được ba câu (a), (b), (c) của bài tập cuối về mặt phân loại. Với câu (d), em nhận ra điểm cuối kỳ giống phần thưởng trễ, nhưng chưa chắc việc nhận một điểm cuối kỳ đã đủ để kết luận có quá trình học tăng cường.

### 1.3. Kể lại các công thức chính

#### Dãy tương tác — L01-2-04

\[
O_0,\ A_0,\ R_1,\ O_1,\ A_1,\ R_2,\ldots
\]

Em đọc từ trái sang phải.

- \(t\) đếm các lần X ra quyết định, bắt đầu từ 0.
- \(O_t\) là thông tin X nhận được trước khi chọn nước.
- \(A_t\) là hành động X chọn dựa trên thông tin đó.
- \(R_{t+1}\) là phần thưởng nhận sau hành động vừa chọn.
- \(O_{t+1}\) là quan sát mới để X tiếp tục quyết định nếu ván chưa kết thúc.

Chỉ số của phần thưởng lớn hơn chỉ số của hành động một đơn vị vì phản hồi đến sau hành động. Quy ước ở L01-1-02 và trục thời gian trên L01-2-04 giúp em hiểu điều này.

Em cũng phân biệt được quân O với ký hiệu \(O_t\) nhờ nhãn “quan sát” trên mũi tên, mặc dù hai chữ giống nhau.

#### Thay số trên ván mẫu — L01-2-05

\[
\underbrace{O_0=p,\ A_0=4,\ R_1=0}_{t=0}
\]

X thấy toàn bộ bàn \(p\), chọn ô 4. O đáp ô 1. X chưa thắng nên nhận 0.

\[
\underbrace{O_1=q,\ A_1=6,\ R_2=1}_{t=1}
\]

Sau nước đáp của O, X thấy bàn \(q\), chọn ô 6 và hoàn thành hàng 4–5–6 nên nhận 1. Dãy dừng tại đây.

Hai công thức cho phép em ghi lại chính xác kinh nghiệm của X trong ván này. Em thấy rõ một nước đáp của O không tạo thêm một lần ra quyết định của X.

Ký hiệu \(\sigma\) được gắn với việc O chọn đều. Em hiểu đây là cách O chọn nước, nhưng việc X có được biết cách chọn này hay chỉ người phân tích được biết, **không rút ra được từ trang chiếu (L01-2-05)**. Ở L01-1-07, X chỉ biết O qua những ván đã chơi.

#### Quan sát giống nhau, trạng thái khác nhau — L01-2-06

\[
O_0=O_1=O_2=\text{sạch}.
\]

Ba lần cảm biến đều báo sạch.

\[
S_0=(\text{ô }1,0),\quad
S_1=(\text{ô }2,1),\quad
S_2=(\text{ô }3,2).
\]

Thành phần đầu là vị trí. Thành phần sau tăng thêm một mỗi lần robot đi sang phải. Em đoán đó là số lệnh đã sử dụng vì hình có ghi hết bốn lệnh thì dừng.

Tên chính xác của thành phần sau và cách dùng nó để xác định thời điểm dừng **không rút ra được từ trang chiếu (L01-2-06)** nếu không tự suy đoán.

Ý chính em vẫn hiểu được là cùng quan sát chưa chắc cùng trạng thái.

---

## 2. Đánh giá chung sau chỉnh sửa

**Bản hiện tại tiến bộ rõ nhất ở cách trình bày vòng tương tác và liên kết ký hiệu với ví dụ.** L01-2-04 và L01-2-05 đã trở thành một cặp trang có thể dùng để sinh viên tự học lại sau giờ giảng.

Ở bản trước, sinh viên phải tự ghép bộ ba số với các ký hiệu, tự nhớ thời điểm phản hồi và tự suy ra vai trò của O. Bản hiện tại đã đưa phần lớn công việc đó lên hình.

Ba vấn đề quan trọng còn lại là:

1. **L01-2-06:** trạng thái robot chưa được giải thích đầy đủ, trong khi kết luận về hành động lại mạnh hơn điều hình chứng minh được.
2. **L01-2-08:** định nghĩa tín hiệu học vẫn chưa bao quát học không giám sát.
3. **L01-2-10:** bốn khác biệt quan trọng đã được liệt kê nhưng chưa chuyển thành những bài toán mà sinh viên sẽ muốn giải.

Ngoài ra, trình tự định nghĩa, ví dụ, phi ví dụ, ứng dụng và phân loại vẫn cần điều chỉnh.

## 3. Đối chiếu chín đề xuất của lần nhận xét trước

### Đ1. Giới thiệu robot và làm rõ ranh giới điều khiển — L01-2-03

**Thực hiện một phần.**

Đã có cột “Lý do”, đúng với đề xuất trước. Hai hàng cờ và robot giúp sinh viên nhận ra nguyên tắc phân chia có thể áp dụng cho nhiều hệ thống.

Tuy nhiên, phần quan trọng nhất của Đ1 là hình ranh giới bên trong thân robot chưa được thực hiện. Cụm “theo vật lý” còn quá ngắn để giải thích một kết luận trái trực giác.

Câu “Ranh giới trong thân robot” hiện vẫn là điều sinh viên phải chấp nhận trước khi hiểu cơ chế.

### Đ2. Dời ký hiệu về đúng chỗ và thêm trục thời gian — L01-2-02, L01-2-04

**Thực hiện đầy đủ, tốt.**

- L01-2-02 định nghĩa tác tử bằng lời.
- \(O_t,A_t,R_{t+1}\) được giới thiệu trong vòng tương tác.
- \(S_t\) đã được bỏ khỏi sơ đồ trước khi định nghĩa.
- Trục thời gian giữ lại cả quan sát trước hành động và phản hồi sau hành động.

Đặc biệt, ở trạng thái cuối của hình, sinh viên vẫn đọc lại được \(O_t\) dù nhãn mũi tên đã đổi thành \(O_{t+1}\). Đây là một cải thiện quan trọng đối với người học từ bản PDF hoặc ảnh chụp.

### Đ3. Gắn ký hiệu vào số và chuyển \(\sigma\) — L01-2-05

**Thực hiện gần như đầy đủ, rất tốt.**

Cả hai công thức thay số, nhãn “X thấy cả bàn”, ký hiệu \(\sigma\), ngoặc gom nước X và O cùng nhãn phản hồi đều đã có.

Dòng phi ví dụ đã xác định rõ đang nói về môi trường.

Phần còn thiếu là lý do sổ ghi thuộc tác tử và sự phân biệt giữa luật O thực sự sử dụng với thông tin X có về luật ấy.

### Đ4. Đặc tả trạng thái robot và nêu hệ quả — L01-2-06

**Thực hiện được phần hình chính, còn thiếu phần giải thích.**

Các trạng thái theo thời điểm và hai ngoặc trên, dưới đã đúng với đề xuất. Nhìn hình có thể nhận ra ngay ba vị trí khác nhau cho cùng quan sát.

Tuy nhiên, trên ảnh thực tế không thấy chú thích “số lệnh đã dùng” bên cạnh thành phần thứ hai. Dòng “hết 4 lệnh: dừng” vẫn đứng riêng.

Đáng chú ý, đề xuất cũ về việc robot phải chọn như nhau đã được đưa lên trang, nhưng bản thân đề xuất cũ cần được hiệu chỉnh về mặt khoa học. Cùng quan sát chỉ bảo đảm cùng hành động khi quy tắc chọn chỉ phụ thuộc quan sát hiện tại và là tất định.

### Đ5. Thay bảng chữ bằng lưới phân loại — L01-2-07

**Thực hiện đúng hình thức, hiệu quả khá.**

Đã có lưới hai chiều, biểu tượng của hai hệ thống, hai trục độc lập và hai mũi tên hệ quả. Việc di chuyển \(\sigma\) về trang trước cũng hợp lý.

Điểm còn yếu là hai ô xám dễ bị hiểu thành hai tổ hợp không thể tồn tại. Hình hiện tại mới minh họa hai tổ hợp chéo nhau, chưa làm nổi bật đầy đủ tính độc lập của hai trục.

### Đ6. Sửa hình tín hiệu học, định nghĩa và trình tự — L01-2-08, L01-2-09

**Thực hiện tốt phần hình, chưa hoàn thành phần khái niệm và trình tự.**

Đã thực hiện:

- Bỏ hai dải ván trùng với nội dung phần thưởng trễ.
- Loại bỏ lỗi cũ đặt \(R_1\) sau nước X 6.
- Đặt cạnh nhau hình nhãn chỉ ô 9 và hình phần thưởng chấm nước đã chọn.
- Phân biệt hàng phi ví dụ ở L01-2-09 bằng chữ nghiêng.

Chưa thực hiện:

- Nới định nghĩa tín hiệu học để bao quát trường hợp không giám sát.
- Đưa phân loại ba dạng học ra sau ví dụ và phi ví dụ.

Hình mới còn một điểm cần xử lý về thời điểm nhận thưởng, trình bày tại mục 4.2.

### Đ7. Chuyển các khác biệt thành bài toán con — L01-2-10

**Thực hiện một phần.**

Đã đổi tên hàng thành “nước chưa chọn”, sửa cách diễn đạt và thêm dòng kết luận dẫn sang việc đánh giá cả ván.

Chưa có phần tương ứng với cột “Dẫn tới” và chưa có hình cho thấy cách chọn nước làm thay đổi dữ liệu gặp được.

Đây là phần chưa hoàn thành có ảnh hưởng lớn nhất đến tiêu chí Từ lý thuyết đến thuật toán.

### Đ8. Phân biệt biết luật với điều khiển luật — L01-2-12

**Thực hiện đầy đủ, tốt.**

Phương án (b) hiện kiểm tra đúng một ngộ nhận cụ thể. Lời giải “biết luật không đổi được luật” giải quyết được mâu thuẫn mà bản trước có thể gây ra khi học đến khái niệm mô hình.

Việc để lời giải xuất hiện sau một lượt bấm cũng phù hợp với mục đích tự kiểm tra.

### Đ9. Sửa bàn cờ và bộ chấm — L01-2-01, L01-2-11

**Thực hiện tốt.**

Bàn cờ ở L01-2-01 đã đúng thế \(p\). Bộ chấm ở L01-2-11 đã có thuộc tính “cố định”, giúp giải thích vì sao nó được xếp vào môi trường trong giai đoạn đang xét.

Không cần mở rộng phần này thành một bài giảng riêng về các hệ thống ứng dụng.

---

## 4. Những điểm cần sửa trước hết

### 4.1. Robot cần cho thấy thông tin nào đi qua ranh giới

**L01-2-03, L01-2-06 — Hiểu trực quan thuật toán, Trực quan hóa, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Đây là cụm trang cần ưu tiên nhất.

Sinh viên có thể hỏi một câu rất tự nhiên khi nhìn L01-2-03. Chương trình điều khiển bánh xe, vậy tại sao bánh xe lại nằm ngoài tác tử?

Cột “theo vật lý” chưa đủ sức trả lời. Đến L01-2-06, robot xuất hiện với vị trí, bộ đếm, cảm biến và giới hạn lệnh mà một số thành phần vẫn thiếu chú thích.

#### Đề xuất cho L01-2-03

Giữ hàng đối chiếu X và O, thay hàng robot cùng câu kết bằng một hình cắt ngang thân robot.

**Thành phần hình:**

- Một đường bao ngoài biểu diễn thân robot.
- Bên trong có chương trình điều khiển, bánh xe và cảm biến.
- Một đường viền xanh đậm chỉ bao chương trình, ghi “tác tử”.
- Mũi tên từ chương trình tới bánh xe ghi “lệnh sang phải”.
- Mũi tên từ cảm biến về chương trình ghi “sạch”.
- Bánh xe, cảm biến và sàn cùng màu với khối môi trường ở L01-2-04.

Dòng kết có thể thay bằng:

> Chương trình chọn lệnh. Chuyển động và số đo tuân theo vật lý.

Hình này cho sinh viên nhìn thấy ranh giới chức năng và ranh giới thân máy ở hai vị trí khác nhau.

Không cần đưa robot trượt vào đây. Giữ nguyên robot tất định để nhất quán với L01-2-07. Biến thể trượt đã có chỗ phù hợp ở L01-4-11.

#### Đề xuất cho L01-2-06

Giữ nguyên hình bốn ô và hai ngoặc vì chúng đang hoạt động tốt.

Chỉnh trực tiếp trên hình:

- Thêm chú thích ngắn “vị trí”, “lệnh đã dùng” với hai đường chỉ đến hai thành phần của \(S_0\).
- Nối thành phần thứ hai với nhãn “4 lệnh thì dừng”.
- Đặt nhãn “hút” cạnh ô bẩn, để sinh viên biết robot còn một loại hành động khác.
- Thay “không biết còn mấy ô” bằng “chưa biết vị trí”.

Quan trọng nhất, thay câu:

> Lưu ý: theo \(O_t\), robot chọn như nhau ở ô 1–3.

bằng:

> Lưu ý: riêng quan sát “sạch” chưa xác định được vị trí.

Câu mới được chứng minh trực tiếp bằng hình và không cần giới thiệu trước chính sách tất định, chính sách ngẫu nhiên hay bộ nhớ.

Nếu muốn thể hiện hệ quả của việc ghi nhớ, có thể cho hiện sau cùng một ngoặc nhỏ dưới ba mũi tên với nhãn “đếm lệnh từ đầu”.

**Lợi ích:** sinh viên có thể tự giải thích vì sao trạng thái cần bộ đếm, vì sao quan sát hiện tại chưa đủ và lịch sử có thể bổ sung thông tin gì.

### 4.2. Định nghĩa tín hiệu học cần bao quát cả ba dạng học

**L01-2-08, L01-2-09, L01-2-13 — Hiểu trực quan thuật toán, Mạch dẫn dắt, Trực quan hóa.**

Định nghĩa hiện tại là:

> Tín hiệu học: thông tin người học nhận về đầu ra hay hành động.

Định nghĩa này giải thích được nhãn và phần thưởng, nhưng không giải thích rõ trường hợp chỉ nhận dữ liệu chưa gắn nhãn.

Sinh viên làm câu L01-2-13b có thể trả lời theo hai hướng:

- Không có tín hiệu học vì không có nhãn.
- Tín hiệu học là chính dữ liệu đầu vào.

Mặt trang chưa cung cấp tiêu chuẩn để lựa chọn cách diễn đạt.

#### Sửa định nghĩa

Có thể dùng một định nghĩa rộng hơn:

> **Định nghĩa.** Tín hiệu học là thông tin dùng để điều chỉnh dự đoán, cách phân nhóm hoặc hành động.

Ba trường hợp tương ứng:

- Có giám sát — nhãn cho từng mẫu.
- Không giám sát — cấu trúc trong dữ liệu, không có nhãn đích.
- Tăng cường — phần thưởng từ tương tác.

Như vậy, câu (b) có một cách trả lời nhất quán với phần giảng.

#### Sửa hình phần thưởng ở L01-2-08

Hình hiện tại đặt \(R_1=0\) cạnh bàn vừa có X ở ô 4, trong khi ô 1 vẫn mang dấu hỏi.

Ở L01-2-05, \(R_1=0\) gắn với cả diễn biến X 4, O 1. Sinh viên có thể hiểu nhầm rằng cứ đặt X vào ô 4 là nhận thưởng ngay, trước khi O đáp.

Đề xuất giữ hai hình song song nhưng điều chỉnh hình bên phải:

- Bàn xuất phát vẫn là \(p\).
- Ô 4 được tô vàng, các ô 1, 6, 9 có dấu hỏi với chú thích “X chưa thử”.
- Từ ô 4 có một mũi tên ra ngoài bàn, trên mũi tên ghi “O đáp 1”.
- Cuối mũi tên là thẻ \(R_1=0\).

Khi đó, các dấu hỏi nói về những lựa chọn khác của X tại \(p\), còn thẻ thưởng nói về diễn biến thực sự đã xảy ra. Hai thông tin không còn bị đặt vào cùng một thời điểm.

Cũng nên đổi câu “phần thưởng chấm nước đã chọn” thành “phần thưởng đánh giá kết quả sau nước chọn” ở ít nhất một vị trí. Cách này tránh tạo cảm giác môi trường đã cung cấp điểm chất lượng chính xác của riêng nước 4.

### 4.3. Bảng so sánh phải sinh ra các bài toán con

**L01-2-10 — Từ lý thuyết đến thuật toán, Trực quan hóa, Cân bằng trực giác–chứng minh.**

Đây là trang có tiềm năng sư phạm lớn nhất trong nửa sau của mạch.

Hiện sinh viên học được bốn khác biệt. Tuy nhiên, sau mỗi khác biệt, người học vẫn phải tự chuyển từ mô tả sang vấn đề cần giải quyết.

Có thể tận dụng chính cột “Ở thế cờ \(p\)” để làm việc này, không nhất thiết thêm cột thứ năm như đề xuất cũ.

#### Nội dung thay thế theo từng lượt bấm

- **Tín hiệu:** nhãn và phần thưởng. Ví dụ ở \(p\) chuyển thành “Tìm nước tốt khi không ai chỉ”.
- **Phản hồi:** nhãn có sẵn và phần thưởng có thể trễ. Ví dụ chuyển thành “Gán công cho nước 4, 6”.
- **Nước chưa chọn:** chưa có kết quả của hành động khác. Ví dụ chuyển thành “Thử ô 9 hay dùng ô 4”.
- **Dữ liệu:** có sẵn và phụ thuộc cách chơi. Giữ ví dụ “luôn ô 1: không gặp \(q\)”.

Nên đổi “trễ” thành **“có thể trễ”**. Bản thân bài giảng có những ứng dụng nhận phần thưởng ngay, nên không thể lấy độ trễ làm điều kiện bắt buộc của Học tăng cường.

Tương tự, “phải thử mới biết” nên được đặt trong bối cảnh đang xét là X chưa biết cách O chọn nước. Nếu có mô hình phù hợp, X có thể đánh giá trước một số lựa chọn.

#### Hình cho hàng cuối

Khi bấm đến hàng “ai sinh dữ liệu”, cho hiện một cây hai nhánh nhỏ:

- Gốc là bàn \(p\).
- Nhánh X 1 được tô đậm.
- Nhánh X 4, O 1 dẫn tới bàn \(q\) được làm mờ.
- Trên bàn \(q\), đánh dấu ô 4 và ghi “không gặp”.

Sinh viên nhìn thấy ngay lý do. Nếu X đã đặt quân vào ô 1 thì không thể đến đúng bàn \(q\), nơi ô 1 là quân O.

Đây là một lập luận trực quan rất ngắn, đồng thời giải thích tại sao dữ liệu học phụ thuộc hành động của chính tác tử.

#### Dòng kết

Dòng hiện tại:

> Kết luận: chấm cả ván cần đại lượng khác.

đã tốt hơn bản trước nhưng còn hơi chung chung. Có thể thay bằng:

> Kết luận: cần gộp các phần thưởng để đánh giá cả ván.

Câu này đưa ra đúng nhu cầu mà phần lợi tức sẽ giải quyết, chưa cần định nghĩa hay công thức mới.

---

## 5. Các điểm cần chỉnh tiếp theo

### 5.1. Làm nổi bật tính độc lập của hai trục

**L01-2-07 — Trực quan hóa, Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh.**

Lưới hiện tại tốt hơn bảng chữ của bản trước, nhưng chỉ có hai ô chéo nhau chứa ví dụ. Sinh viên có thể hình thành liên tưởng:

- Nhìn đủ thì môi trường ngẫu nhiên.
- Nhìn thiếu thì môi trường tất định.

Đó chính là liên tưởng mà câu “hai trục độc lập” muốn loại bỏ.

Đề xuất sử dụng cùng một hệ thống với các điều kiện quan sát hoặc quy tắc phản hồi thay đổi, chỉ ghi kết quả, không tính tay thêm.

- Ô trên trái — robot biết vị trí và bộ đếm, di chuyển tất định.
- Ô trên phải — giữ nguyên cờ với O chọn đều.
- Ô dưới trái — giữ robot chỉ thấy ô hiện tại.
- Ô dưới phải — robot trượt và chỉ thấy ô hiện tại, ghi rõ đây là biến thể.

Nếu muốn giữ tuyệt đối ví dụ robot ở một cấu hình trong mạch này, chỉ cần điền thêm ô trên trái bằng chú thích giả định “nếu thấy đủ trạng thái”. Ô còn lại ghi “chưa xét” để tránh tạo cảm giác bất khả thi.

Ngoài ra, hai mũi tên hệ quả nên sửa thành:

- Ngẫu nhiên → “ước lượng bằng nhiều ván”.
- Quan sát thiếu → “lịch sử có thể giúp”.

Cách diễn đạt hiện tại “cần trung bình nhiều ván”, “cần lịch sử” hơi tuyệt đối. Khi biết mô hình, kỳ vọng còn có thể tính bằng liệt kê. Khi quan sát thiếu, lịch sử không phải lúc nào cũng khôi phục được trạng thái.

### 5.2. Giữ rõ góc nhìn của X và của người phân tích

**L01-2-05, L01-2-07 — Mạch dẫn dắt, Liên kết ví dụ–toán.**

L01-1-07 đặt bài toán X chỉ biết O qua kinh nghiệm. L01-2-05 đưa ra “O chọn đều \((\sigma)\)”.

Hai điều này có thể đồng thời đúng, nhưng sinh viên cần phân biệt:

- Môi trường thực sự vận hành theo quy tắc nào.
- X được cung cấp thông tin gì về quy tắc đó.

Có thể thay nhãn hiện tại bằng:

> O chọn đều \((\sigma)\)

và thêm một nhãn ngắn cạnh khối X:

> X chưa biết luật O

Cho hai nhãn xuất hiện cùng lượt khi O đáp ô 1.

Đây cũng là sự chuẩn bị tự nhiên cho câu hỏi về dự báo phản hồi và lập kế hoạch. Không cần giới thiệu mô hình ngay tại mạch này.

### 5.3. Phân biệt phi ví dụ của môi trường bằng tiêu chuẩn

**L01-2-05 — Hiểu trực quan thuật toán.**

Dòng hiện tại:

> Phi ví dụ của môi trường: sổ X tự ghi, thuộc tác tử.

đã khắc phục được sự mơ hồ của bản trước. Tuy nhiên, “thuộc tác tử” vẫn gần với việc công bố đáp án.

Có thể thay bằng:

> Sổ X tự ghi thuộc tác tử vì X tự cập nhật.

Hoặc đưa biểu tượng cuốn sổ vào bên trong khối tác tử ở L01-2-04, bên cạnh trục thời gian, rồi tô sáng khi cần nhắc lại.

Cách thứ hai có lợi cho việc nhận biết vị trí của bộ nhớ khi học về thông tin từ lịch sử.

### 5.4. Đưa ví dụ và phi ví dụ lên trước phân loại

**L01-2-08, L01-2-09, L01-2-10, L01-2-11 — Mạch dẫn dắt.**

Đây là điểm lệch trình tự GC-RL-23 và NT-RL-19 còn tồn tại từ bản trước.

Trình tự hiện tại là:

> Định nghĩa và hình → phân loại ba dạng → ví dụ và phi ví dụ → so sánh tính chất → ứng dụng thực tế.

Đề xuất bố trí lại trong chính bốn trang này:

- **L01-2-08:** định nghĩa tín hiệu học, hai bàn cờ đối chiếu nhãn và phần thưởng.
- **L01-2-09:** ví dụ, phi ví dụ, sau đó mới hiện ba dạng học dưới bảng bằng một dải phân loại ngắn.
- **L01-2-11:** ba hệ thống thực tế có nguồn.
- **L01-2-10:** so sánh, hệ quả và nhu cầu đánh giá cả ván.

Với L01-2-09, có thể đổi tiêu đề thành “So sánh các tín hiệu học”, rút gọn các hàng bảng và dùng ba cụm phân loại ngắn. Không đưa nguyên ba hộp lớn của L01-2-08 xuống dưới bảng.

Ví dụ phần phân loại cuối trang chỉ cần:

> Có giám sát — nhãn
> Không giám sát — cấu trúc dữ liệu
> Tăng cường — phần thưởng

Việc đưa L01-2-11 lên trước L01-2-10 còn giúp phần ứng dụng xuất hiện sau khi sinh viên đã nhận diện ví dụ và trước khi rút ra tính chất, phù hợp hơn với trình tự được yêu cầu.

### 5.5. Tinh chỉnh bài tập cuối mạch

**L01-2-13 — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.**

Bài tập có độ phủ tốt. Hai tình huống ảnh sàn dùng chung đối tượng nhưng thay đổi thông tin được cung cấp, rất phù hợp để kiểm tra người học có hiểu bản chất tín hiệu hay chỉ nhớ tên loại bài toán.

Câu (d) nên làm rõ tính lặp lại và việc sử dụng phản hồi để điều chỉnh hành động.

Có thể thay:

> Sinh viên tự chọn cách học, cuối kỳ mới biết điểm tổng kết.

bằng:

> Mỗi kỳ tự chọn cách học, dùng điểm cuối kỳ để điều chỉnh.

Cách viết mới cung cấp đủ yếu tố để nhận diện một quá trình học từ phản hồi trễ.

Không nên đưa lời giải lên mặt trang.

---

## 6. Đánh giá riêng về mạch dẫn dắt và vai trò trong toàn bài

### 6.1. Nửa đầu đã có một chuỗi lập luận khá liền mạch

**L01-2-01 → L01-2-05** là đoạn tốt nhất.

Sinh viên có thể đi theo một chuỗi tự nhiên:

> X chọn gì → tác tử là gì → phần nào nằm ngoài X → hai bên trao đổi gì → một ván thực sự được ghi lại thế nào.

Việc tái sử dụng hình hai khối tác tử và môi trường có lợi lâu dài. Các mạch sau có thể tiếp tục bổ sung phần thưởng, chính sách, mô hình, giá trị mà sinh viên vẫn nhận ra cấu trúc ban đầu.

Nên giữ cách tổ chức này.

### 6.2. Điểm chuyển từ môi trường sang tín hiệu học còn đột ngột

**L01-2-07 → L01-2-08 — Mạch dẫn dắt, Ý đồ của mạch.**

Sau khi vừa xét quan sát đầy đủ, quan sát thiếu và loại luật, sinh viên được đưa thẳng sang ba dạng tín hiệu học.

Cả hai nội dung đều đúng chủ đề, nhưng quan hệ giữa chúng chưa hiện rõ.

Có thể thay câu mở đầu của L01-2-08 bằng một câu ngắn gắn với hình:

> X thấy bàn cờ, nhưng chưa biết nước nào tốt.

Sau đó mới hiện định nghĩa và hai hình nhãn, phần thưởng.

Câu này phân biệt ngay hai câu hỏi mà sinh viên dễ trộn lẫn:

- Tác tử nhìn thấy gì?
- Tác tử dựa vào đâu để học cách chọn?

Để giữ mật độ, bỏ câu diễn giải đang lặp lại nội dung “nhãn chỉ nước đúng, phần thưởng chấm nước đã chọn” vì hai hình đã thể hiện ý đó.

### 6.3. Những bài toán con mà mạch nên giúp sinh viên nhận ra

**L01-2-02, L01-2-04, L01-2-06, L01-2-07, L01-2-10 — Từ lý thuyết đến thuật toán.**

Đối chiếu với các mạch còn lại cho thấy bài giảng đã có nơi giải quyết hầu hết các nhu cầu sau. Vấn đề là sinh viên chưa được dẫn tới chúng đủ rõ ở thời điểm phát sinh.

- **Tác tử chọn hành động, L01-2-02.** Cần một quy tắc chọn nước trong từng tình huống. Nội dung này được tiếp nhận ở L01-4-01.
- **Môi trường trả phản hồi, L01-2-04.** Muốn biết trước kết quả của một nước, cần dự báo phản hồi. Nội dung này được tiếp nhận ở L01-4-10.
- **Quan sát thiếu, L01-2-06.** Cần tìm cách sử dụng thông tin đã quan sát trước đó. Việc ghép nhiều ảnh ở L01-5-03 là một liên hệ phù hợp.
- **Môi trường ngẫu nhiên, L01-2-07.** Một ván chưa phản ánh được chất lượng chung của cách chơi. Đây là nhu cầu dẫn đến kỳ vọng và giá trị ở L01-4-05, L01-4-06.
- **Phản hồi trễ, L01-2-10.** Cần đánh giá cả chuỗi hành động và xác định đóng góp của hành động trước. Nội dung này được phát triển ở L01-3-04, L01-3-05 và L01-6-09.
- **Chỉ nhận phản hồi của hành động đã chọn, L01-2-10.** Cần cân nhắc thử lựa chọn khác hay tiếp tục dùng lựa chọn đang có. Đây là vấn đề được nhắc lại ở L01-6-08, L01-6-09.

Các mã trang trên chỉ phục vụ báo cáo đối chiếu. Trên mặt trang mạch 2, chỉ cần nêu nhu cầu cụ thể bằng lời, không ghi tên hay số hiệu bài sau.

---

## 7. Thứ tự ưu tiên chỉnh sửa

Đối chiếu số trang trong hai tệp cho thấy toàn bài hiện có **72 trang, 7 mạch**. Con số 71/72 trong nhận xét trước không còn đúng với bản hiện tại. Mọi đề xuất dưới đây đều thực hiện bằng thay thế, rút gọn hoặc đổi vị trí trong 14 trang hiện có.

### Ưu tiên 1 — Sửa những chỗ có thể hình thành hiểu sai

1. **L01-2-06:** ghi rõ bộ đếm lệnh, sửa kết luận về hành động khi cùng quan sát.
2. **L01-2-08:** làm cho định nghĩa tín hiệu học bao quát trường hợp không giám sát.
3. **L01-2-08:** thể hiện rõ O đáp trước khi X nhận \(R_1\).
4. **L01-2-07, L01-2-10:** sửa những khẳng định tuyệt đối về lịch sử, trung bình nhiều ván, phần thưởng trễ và việc phải thử hành động.

### Ưu tiên 2 — Giúp sinh viên tự giải thích được lý do

5. **L01-2-03:** vẽ ranh giới chương trình, cảm biến và bánh xe.
6. **L01-2-05:** phân biệt quy tắc thật của O với thông tin X có.
7. **L01-2-07:** làm rõ tính độc lập của hai trục.
8. **L01-2-10:** dùng cây hai nhánh giải thích vì sao không gặp \(q\).

### Ưu tiên 3 — Hoàn thiện mạch dẫn

9. **L01-2-08 đến L01-2-11:** đưa ví dụ, phi ví dụ và ứng dụng về đúng vị trí.
10. **L01-2-10:** đưa các bài toán gán công, thăm dò và sự phụ thuộc của dữ liệu vào cách chơi vào chính bảng hiện có.
11. **L01-2-13:** chỉnh nhẹ câu (d).

Không cần tăng số công thức, bổ sung thuật toán hay tạo thêm một ví dụ tính tay.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào trong lần đánh giá này bắt buộc phải sửa bằng cách vi phạm luật cố định của học phần.

Có một lựa chọn biên soạn đáng cân nhắc, không tính vào điểm:

- **L01-2-07:** tác giả muốn hai ô còn lại của lưới được minh họa bằng những biến thể một dòng của robot, hay muốn giữ đúng hai hệ thống hiện có và đánh dấu rõ các tổ hợp chưa xét? Cả hai cách đều thực hiện được trong giới hạn TB25. Tôi thiên về bổ sung ít nhất một biến thể thay đổi mức quan sát để sinh viên nhìn thấy tính độc lập của hai trục.

## 9. Bảng điểm

So với lần trước, bản hiện tại tăng điểm ở cả bảy tiêu chí. Tiến bộ rõ nhất nằm ở liên kết ví dụ–toán, việc tổ chức hình và lời giải thích cho trật tự thời gian. Chưa có tiêu chí nào đạt mức 9 vì vẫn còn những chi tiết phải suy đoán hoặc những mối liên hệ quan trọng phải nhờ người giảng bổ sung.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. L01-2-01 và L01-2-10 đã cho thấy mục đích và nhu cầu đánh giá cả ván, còn thiếu lý do chuyển từ quan sát sang tín hiệu học ở L01-2-07–08. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Tự kể lại được vòng tương tác và phần lớn khái niệm, nhưng L01-2-03, L01-2-06 và L01-2-08 còn thiếu điều kiện hoặc giải thích cần thiết. |
| Mạch dẫn dắt | 7,5 | Mốc 7–8. L01-2-01–05 đã liền mạch, còn bước chuyển L01-2-07–08 và trình tự phân loại trước phi ví dụ, ứng dụng sau tính chất ở L01-2-08–11. |
| Trực quan hóa | 8,5 | Mốc 8–9. L01-2-04–07 có hình mang được ý chính, còn ranh giới robot ở L01-2-03 và quá trình sinh dữ liệu ở L01-2-10 chưa được vẽ rõ. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8–9. L01-2-05 đã ghép đủ sáu thành phần với ván mẫu, còn thành phần thứ hai của trạng thái robot ở L01-2-06 phải suy đoán. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8–9. Phần lớn phân biệt có ví dụ và lý do trực quan, nhưng kết luận về hành động ở L01-2-06 và tính độc lập của hai trục ở L01-2-07 chưa được lập luận đủ chặt. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. L01-2-07 và L01-2-10 đã nêu một số hệ quả và nhu cầu đánh giá cả ván, còn thiếu đường dẫn rõ tới gán công, thăm dò và việc dữ liệu phụ thuộc cách chơi. |
