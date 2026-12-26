# Nhận xét của Codex: storyboard toàn bài "toàn bài", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 46 trang (L01-1-07, L01-2-01, L01-2-07, L01-2-11, L01-2-12, L01-6-12, L01-6-13, L01-2-08, L01-2-10, L01-3-01, L01-3-03, L01-2-13, L01-3-04, L01-3-09, L01-3-06, L01-3-10, L01-4-01, L01-4-04, L01-4-15, L01-4-05, L01-4-08, L01-4-14, L01-7-03, L01-4-09, L01-4-13, L01-5-01, L01-5-02, L01-5-03, L01-6-01, L01-6-06, L01-6-04, L01-6-10, L01-6-07, L01-6-09, L01-6-11, L01-7-01, L01-1-06, L01-2-04, L01-1-01, L01-2-00, L01-3-00, L01-4-00, L01-5-00, L01-6-00, L01-7-00, L01-2-05).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-toan-bai-2026-12-26-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 01, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn.

Bài 01 là bài mở đầu học phần "Học tăng cường và lập kế hoạch". Theo GC-RL-22, bài chỉ làm rõ bối cảnh: tác tử, môi trường và tín hiệu học; phần thưởng và lợi tức; chính sách (tất định là trường hợp con của ngẫu nhiên), hàm giá trị và mô hình; các ứng dụng; giả thuyết phần thưởng và các hệ quả của nó, từ đó dẫn tới các phần của học phần. Bài không có thuật toán, không có sai phân thời gian, không có ε-tham lam; thiếu những thứ đó không phải điểm trừ.

Vì bài không có thuật toán, chấm hai tiêu chí theo nghĩa khái niệm:
- "hiểu trực quan thuật toán" là hiểu trực quan khái niệm. Từ mặt trang, kể lại được với mỗi khái niệm: định nghĩa, một ví dụ, một phi ví dụ và vì sao nó không phải.
- "từ lý thuyết đến thuật toán" là từ khái niệm đến bài toán con. Mỗi khái niệm hay hệ quả dẫn tới câu hỏi nào mà một phần sau của học phần giải.

Mỗi khái niệm được trình bày theo khung GC-RL-23 và NT-RL-19: định nghĩa, ví dụ, phi ví dụ, tính chất hoặc liên hệ thực tế, phân loại. Mỗi mạch nội dung có một "Câu hỏi:". Bìa không có dòng luận điểm (NT-RL-8 sửa 2026-12-26); thiếu dòng đó không phải điểm trừ.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mục "Mặt trang" và hình dự kiến, và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mục "Mặt trang" và hình dự kiến.
Chỗ nào mục "Mặt trang" và hình dự kiến không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.
Mặt trang và hình dự kiến của mọi mạch (không có ghi chú diễn giả) ở `storyboard-cac-mach.md`; dùng tệp này để kể lại và chấm cả bài.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-2-07). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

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
# Nhận xét storyboard Bài 01 – Kế hoạch chung sau chỉnh sửa

## 1. Kể lại như sinh viên

Phần này chỉ dựa trên mục **Mặt trang** và hình dự kiến trong `storyboard-cac-mach.md`. Tôi chưa dùng ghi chú bài giảng, phần giải thích quyết định thiết kế hay nhận xét lần trước để bổ sung những điều sinh viên chưa nhìn thấy.

### 1.1. Ý đồ của bài

Em phải chọn một hành động khi chưa biết kết quả cuối cùng, trong khi chính hành động ấy lại ảnh hưởng đến những lựa chọn về sau. Bài học bắt đầu bằng một thế cờ, xây dựng cách mô tả người chọn, nơi trả phản hồi và cách đánh giá cả chuỗi lựa chọn, rồi dùng khung đó để phân tích các hệ thống thực tế. Cuối cùng, em phải kiểm tra xem con số dùng để đánh giá có thực sự biểu diễn điều mình muốn đạt được hay không.

### 1.2. Những khái niệm em có thể kể lại

#### Mạch 1 – Bài toán quyết định tuần tự

Ở `L01-1-06`, X có bốn ô trống để chọn. Nếu X đánh ô 9 thì vừa chặn đường thắng của O, vừa tạo hai đường thắng cho mình. O chỉ chặn được một đường, nên X có thể thắng ở nước kế tiếp.

Đây là bài toán quyết định tuần tự vì X phải lựa chọn nhiều lần, mỗi lựa chọn làm thay đổi tình huống tiếp theo và kết quả chỉ biết khi kết thúc.

Đếm số ô trống trên cùng bàn cờ là phi ví dụ vì việc đếm không đòi hỏi lựa chọn hành động.

Từ đó, em hiểu vì sao `L01-1-07` hỏi bài toán Học tăng cường được mô tả bằng những thành phần nào.

#### Mạch 2 – Tác tử, môi trường và tín hiệu học

- **Tác tử** là phần nhận thông tin và quyết định hành động. X chọn ô trống, chương trình robot chọn lệnh. Nước đi của O và số đo của cảm biến nằm ngoài quyền quyết định ấy (`L01-2-01`–`L01-2-03`).
- **Môi trường** là phần bên ngoài tác tử, trả phản hồi theo luật. Bàn cờ, luật chơi và O tạo thành môi trường của X. Cuốn sổ X tự ghi và sửa thuộc tác tử, nên không phải môi trường (`L01-2-04`–`L01-2-05`).
- **Trạng thái** chứa thông tin mà luật môi trường dùng. **Quan sát** là phần thông tin tác tử nhận được. X nhìn thấy cả bàn cờ, còn robot có thể thấy cùng một chữ “sạch” tại ba vị trí khác nhau. Vì thế biết ô hiện tại sạch chưa đủ để biết robot đang ở đâu (`L01-2-06`–`L01-2-07`).
- **Tín hiệu học** cho biết thông tin về đầu ra hoặc hành động. Nhãn “ô 9 đúng” chỉ ra nước cần chọn. Phần thưởng bằng 0 chỉ đánh giá nước đã chọn. Nước do kiện tướng chọn có thể làm nhãn khi học bắt chước, nhưng không đánh giá hành động X vừa thực hiện (`L01-2-08`–`L01-2-10`).

Em cũng hiểu rằng nếu X luôn đánh ô 1 ở thế cờ ban đầu thì X không gặp thế cờ \(q\). Cách chọn hành động ảnh hưởng đến dữ liệu mà X có cơ hội học.

#### Mạch 3 – Phần thưởng và lợi tức

**Phần thưởng** là một số môi trường trả sau mỗi hành động, theo quy định của bài toán. Trong ván X 4, O 1, X 6, X nhận 0 rồi 1. Lời chỉ dẫn “ô 9 đúng” không phải phần thưởng vì nó chỉ ra nước cần đi (`L01-3-01`–`L01-3-03`).

Ở `L01-3-03`, em chưa biết vì sao “điểm cả ván” luôn bị xếp vào phi ví dụ, trong khi chính bài này cho phép dùng kết quả ván cờ làm phần thưởng ở chuyển cuối. Điều kiện phân biệt hai trường hợp **không rút ra được từ trang chiếu** `L01-3-03`.

**Lợi tức** là tổng những phần thưởng còn nhận được kể từ một thời điểm đến cuối lượt. Trong ván thắng, lấy riêng phần thưởng đầu tiên sẽ bỏ mất phần thưởng cuối. Ngược lại, khi ván đã kết thúc, cộng những phần thưởng đã nhận trước đó cũng sai vì từ thời điểm ấy không còn phần thưởng tương lai (`L01-3-04`–`L01-3-06`).

Quan trọng nhất, cùng nước X 4 có thể dẫn tới thắng hoặc thua tùy cách O trả lời. Vì vậy, kết quả của một ván chưa đủ để đánh giá nước đi (`L01-3-09`).

#### Mạch 4 – Chính sách, hàm giá trị và mô hình

**Chính sách** là quy tắc cho biết xác suất chọn từng hành động hợp lệ ở mỗi trạng thái chưa kết thúc.

Ở \(q\), chọn đều hai ô trống là một chính sách hợp lệ. Chọn ô đã có quân, cho hai ô xác suất cộng lại lớn hơn một hoặc chọn theo ý định chưa biết của O đều vi phạm định nghĩa (`L01-4-01`–`L01-4-03`).

Em hiểu vì sao chính sách tất định là trường hợp con của chính sách ngẫu nhiên. Nó vẫn cho một phân phối, nhưng dồn toàn bộ xác suất vào một hành động tại mỗi trạng thái. Chính sách ưu tiên nước thắng có thể chọn chắc chắn ở \(q\) và chọn ngẫu nhiên ở \(p\), nên chưa phải chính sách tất định (`L01-4-04`).

**Hàm giá trị** cho biết lợi tức trung bình có thể mong đợi khi bắt đầu từ một trạng thái và tiếp tục theo một chính sách xác định.

Ở \(q\), chọn đều có thể thắng hoặc hòa. Ưu tiên nước thắng thì luôn thắng. Vì thế nói riêng “giá trị của \(q\) bằng một nửa” còn thiếu thông tin về chính sách. Phần thưởng của nước vừa đi cũng chưa phải giá trị vì nó chỉ chấm một chuyển (`L01-4-05`–`L01-4-08`).

Robot không cần biết mình ở ô sạch nào để thực hiện quy tắc thấy sạch thì sang phải, thấy bẩn thì hút. Em có thể nối được quy tắc này với hình quan sát một phần đã học trước đó.

**Mô hình** là bản dự báo của tác tử về phản hồi kế tiếp của môi trường. Biết luật cờ và cách O chọn nước cho phép X dự báo điều xảy ra sau một nước. Hàm giá trị và chính sách không phải mô hình vì chúng lần lượt trả về lợi tức kỳ vọng và phân phối hành động (`L01-4-09`–`L01-4-11`).

Em chưa biết tại sao robot vốn có môi trường tất định ở `L01-2-07` lại chỉ sang ô kế tiếp với xác suất \(0{,}9\) ở `L01-4-11`. Sự thay đổi của môi trường và dữ liệu sinh ra con số ấy **không rút ra được từ trang chiếu** `L01-4-11`.

**Lập kế hoạch** là dùng mô hình để xét trước các lựa chọn. Nếu X dự báo sai rằng O luôn đánh ô nhỏ nhất thì X bỏ sót khả năng O thắng ngay. Bốn nước trông đều tốt như nhau, khiến X có thể chọn nhầm (`L01-4-12`).

AlphaGo dùng luật để mô phỏng trước. DQN học trực tiếp từ tương tác. Đây là cách phân biệt có mô hình và phi mô hình ở `L01-4-13`.

#### Mạch 5 – Ứng dụng

Ở `L01-5-01`, em có thể mô tả InstructGPT bằng bốn thành phần.

- Tác tử là mô hình ngôn ngữ.
- Môi trường cung cấp câu lệnh và chấm câu trả lời.
- Hành động là câu trả lời.
- Phần thưởng là điểm chấm.

Lượt kết thúc sau một lần trả lời nên lợi tức bằng chính điểm vừa nhận.

Ở `L01-5-02`, em thấy người thiết kế có thể thay đổi con số dùng để học. Hai mức tăng điểm rất khác nhau trong trò chơi lại cho cùng phần thưởng sau khi cắt. Như vậy, con số dùng để học có thể làm mất một phần thông tin của mục tiêu ban đầu.

#### Mạch 6 – Giả thuyết phần thưởng và các phần của học phần

Em hiểu giả thuyết phần thưởng cho rằng có thể diễn đạt mục tiêu bằng việc làm lớn nhất kỳ vọng của tổng phần thưởng. Muốn kiểm tra một trường hợp, phải xem cách cho thưởng có xếp các chính sách theo đúng thứ tự mình mong muốn không (`L01-6-01`–`L01-6-02`).

Có ba tình huống cần phân biệt.

- **Đổi mục tiêu.** Muốn thắng nhiều nhất và muốn vừa thắng nhiều vừa hạn chế thua có thể dẫn tới hai nước đi tốt nhất khác nhau (`L01-6-03`–`L01-6-04`).
- **Đặt sai phần thưởng.** Muốn thắng cờ nhưng thưởng việc ăn quân có thể khiến tác tử ăn được nhiều quân rồi thua. Có thể giữ nguyên trạng thái và đổi cách thưởng (`L01-6-05`).
- **Giới hạn biểu diễn.** Nếu chỉ ghi vị trí hiện tại, hai lần đi sang phải có thể giống hệt nhau trên chuyển hiện tại, dù một lần giữ hướng và một lần đổi hướng. Cần ghi thêm hướng trước đó (`L01-6-06`).

Em chưa thể giải thích bằng lời vì sao trộn chính sách lại đảo thứ tự ưu tiên trong bài toán có ngưỡng va chạm, hoặc vì sao mọi mức phạt hữu hạn đều gặp khó với yêu cầu ưu tiên tuyệt đối cho an toàn. Hai lý do này **không rút ra được từ trang chiếu** `L01-6-06`.

Bản đồ `L01-6-07`–`L01-6-09` cho em biết bảy hướng học tiếp.

1. Khi lượt không còn giới hạn, phải xác định lại lợi tức.
2. Khi biết mô hình, có thể tính trước cách chơi.
3. Khi chỉ có kinh nghiệm, phải học từ những hành động đã thử.
4. Khi có quá nhiều trạng thái, phải đánh giá cả những trạng thái chưa gặp.
5. Khi kết quả phụ thuộc chính sách, có thể điều chỉnh chính sách trực tiếp.
6. Khi học được mô hình, có thể dùng nó để lập kế hoạch.
7. Khi đối thủ cũng học hoặc phần thưởng phụ thuộc sở thích con người, phải mở rộng cách đặt bài toán.

Em đọc được tên bảy hướng. Tuy nhiên, tại H3, lý do phải gán công cho những hành động trước đó, và tại H7, giả thiết nào của bài toán ban đầu bị thay đổi, **không rút ra được đầy đủ từ trang chiếu** `L01-6-07`.

Ở `L01-6-08`, bài toán chọn quảng cáo đơn giản hơn ván cờ vì mỗi lượt chỉ chọn một lần và nhận thưởng ngay. Cùng một mẫu quảng cáo có thể được nhấp hoặc bỏ qua. Phân phối thưởng cố định nhưng chưa biết nên vẫn cần thăm dò. InstructGPT với câu lệnh thay đổi là phi ví dụ vì các lượt không bắt đầu trong cùng tình huống.

#### Mạch 7 – Tổng kết

Em có thể trả lời câu hỏi mở đầu bằng sơ đồ `L01-7-01`.

Tác tử nhận quan sát, chọn hành động theo chính sách. Môi trường trả phần thưởng và quan sát mới. Các phần thưởng tương lai tạo thành lợi tức, hàm giá trị cho biết lợi tức kỳ vọng, mô hình có thể hỗ trợ lập kế hoạch.

Nếu lợi tức kỳ vọng xếp các chính sách đúng theo mục tiêu thì có thể dùng nó để lựa chọn chính sách. Bài này mới xét lượt có độ dài bị chặn.

### 1.3. Những cách làm em có thể kể lại bằng lời

Bài không giới thiệu thuật toán học. Có bốn cách tính hoặc phân tích mà em có thể thực hiện từ mặt trang.

#### Tính lợi tức ngược – `L01-3-05`–`L01-3-07`

**Ý tưởng.** Phần thưởng còn lại từ một thời điểm gồm phần thưởng sắp nhận và toàn bộ phần còn lại từ thời điểm sau.

Em bắt đầu ở cuối ván, khi không còn gì để nhận. Em lùi về chuyển cuối, cộng phần thưởng của chuyển đó với kết quả vừa biết. Em tiếp tục lùi từng chuyển, mỗi lần dùng lại tổng đã tính.

Cách này đúng vì mỗi lần lùi chỉ xuất hiện thêm một phần thưởng cần tính. So với cộng lại từ đầu cho từng thời điểm, cách tính ngược dùng lại kết quả đã có.

#### Tính giá trị bằng liệt kê – `L01-4-05`–`L01-4-07`

**Ý tưởng.** Muốn đánh giá một thế cờ trước khi chơi, phải tính trung bình trên tất cả các diễn biến có thể xảy ra.

Em cố định cách chơi của X, liệt kê các nhánh, xác định kết quả và khả năng xảy ra của từng nhánh. Sau đó em cho mỗi kết quả một trọng số bằng khả năng xảy ra của nó rồi cộng lại.

Phép tính trước cho lợi tức của một ván cụ thể. Phép tính này cho kết quả trung bình trước khi biết ván nào sẽ xảy ra.

#### Lập kế hoạch bằng mô hình – `L01-4-09`–`L01-4-12`

**Ý tưởng.** Có thể so sánh các nước ngay trước khi đánh nếu dự báo được phản hồi của O.

Em cố định một nước đầu của X, xét từng cách O có thể trả lời, cho X chơi tiếp theo quy tắc đã định rồi tính kết quả trung bình. Em lặp lại với các nước đầu còn lại và chọn nước có kỳ vọng lớn nhất.

Khác với tính giá trị của một trạng thái, ở đây em chủ động cố định nước đầu để so sánh các lựa chọn.

Nếu dự báo bỏ sót một phản hồi nguy hiểm, phép tính vẫn có thể đúng theo mô hình nhưng dẫn tới lựa chọn kém trong ván thật.

#### Kiểm tra cách mã hóa mục tiêu – `L01-6-01`–`L01-6-05`

**Ý tưởng.** Giữ nguyên các diễn biến có thể xảy ra, đổi cách cho điểm và xem thứ tự các lựa chọn thay đổi thế nào.

Em xác định khả năng thắng, hòa, thua sau từng nước. Em tính điểm trung bình theo từng cách mã hóa, tìm nước đứng đầu và so sánh với điều người thiết kế muốn đạt được.

Cách phân tích này dùng lại phép tính kỳ vọng của mạch 4. Điều mới là em đang kiểm tra chính tiêu chuẩn đánh giá.

### 1.4. Các công thức chính em đọc được

#### Kỳ vọng và kỳ vọng có điều kiện – `L01-1-02`

\[
\mathbb E[X]=\sum_x x\,\Pr(X=x)
\]

Mỗi \(x\) là một kết quả có thể nhận. Xác suất cho biết kết quả ấy đóng góp bao nhiêu vào trung bình. Cộng các đóng góp cho kỳ vọng.

Khi biết thêm \(Y=y\), em vẫn lấy trung bình theo cách đó nhưng dùng xác suất trong điều kiện vừa biết. Đến `L01-4-06`, điều kiện này trở thành việc biết thế cờ xuất phát.

#### Dãy tương tác – `L01-2-04`–`L01-2-05`

\[
O_0,A_0,R_1,O_1,A_1,R_2
\]

Em nhìn thấy thế cờ \(p\), chọn ô 4, nhận 0 sau khi O trả lời, thấy thế cờ \(q\), chọn ô 6 và nhận 1.

\[
(p,4,0),\qquad(q,6,1)
\]

Nước của O nằm trong phản hồi của môi trường. Có ba nước cờ được đặt xuống nhưng chỉ có hai lần X quyết định.

#### Lợi tức, truy hồi và cận – `L01-3-05`–`L01-3-08`

\[
G_t=R_{t+1}+\cdots+R_T,\qquad G_T=0
\]

\(t\) là mốc đang xét, \(T\) là mốc kết thúc. Số hạng đầu là phần thưởng ngay sau hành động hiện tại. Những số hạng còn lại là phần thưởng trong phần còn lại của lượt.

\[
G_t=R_{t+1}+G_{t+1}
\]

Tổng phía sau phần thưởng đầu chính là lợi tức tại mốc kế tiếp. Trên ván thắng, em tính được lần lượt

\[
G_2=0,\qquad G_1=1+0=1,\qquad G_0=0+1=1.
\]

Công thức cận là

\[
|G_t|\le (T-t)R_{\max}\le LR_{\max}.
\]

\(T-t\) đếm số chuyển còn lại, \(R_{\max}\) chặn độ lớn của từng phần thưởng, \(L\) chặn số chuyển của cả lượt. Nhân hai giới hạn cho một giới hạn của tổng.

Em đọc được dòng \(1\le2\cdot1\le5\cdot1\). Tuy nhiên, lý do chọn giới hạn năm chuyển cho Tic-tac-toe, trong khi thế cờ \(p\) chỉ còn bốn ô trống, **không rút ra được từ trang chiếu** `L01-3-08`.

#### Chính sách – `L01-4-01`–`L01-4-04`

\[
\pi(a\mid s)\ge0,\qquad
\sum_{a\in\mathcal A(s)}\pi(a\mid s)=1.
\]

\(s\) là trạng thái, \(a\) là hành động, \(\mathcal A(s)\) là những hành động hợp lệ. Mỗi xác suất cho biết khả năng chọn một hành động khi đang ở trạng thái ấy.

Ở \(q\), hai xác suất một nửa và một nửa hợp lệ. Hai xác suất \(0{,}6\) và \(0{,}6\) không hợp lệ vì tổng lớn hơn một.

Với chính sách tất định,

\[
\pi(a\mid s)=
\begin{cases}
1 & a=\pi(s),\\
0 & a\ne\pi(s).
\end{cases}
\]

Hành động được quy tắc chọn nhận toàn bộ xác suất. Mọi hành động còn lại nhận xác suất bằng không. Em phải kiểm điều này ở mọi trạng thái.

#### Hàm giá trị – `L01-4-06`–`L01-4-08`

\[
v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s].
\]

Em bắt đầu ở trạng thái \(s\), cho tác tử tiếp tục theo chính sách \(\pi\), giữ luật môi trường cố định và lấy trung bình lợi tức của các diễn biến.

Ở \(q\),

\[
v_{\pi_u}(q)=\tfrac12\cdot1+\tfrac12\cdot0=\tfrac12.
\]

Hai hệ số một nửa là xác suất chọn hai nước. Hai số còn lại là lợi tức khi thắng và hòa. Nếu luôn chọn nước thắng thì giá trị bằng một.

Ở robot, mỗi lần sang phải mất \(0{,}1\), hút được rác nhận 1. Từ ô đầu, ba lần di chuyển rồi hút cho kết quả \(0{,}7\).

#### Mô hình và kỳ vọng sau một nước – `L01-4-09`–`L01-4-12`

\[
(S_t,A_t)\longrightarrow(S_{t+1},R_{t+1})
\]

Mô hình nhận trạng thái và hành động, dự báo trạng thái và phần thưởng kế tiếp hoặc phân phối của chúng.

Ở \(p\), sau khi X đánh ô 4, O có ba cách trả lời cùng xác suất. Chỉ một nhánh dẫn tới X thắng, nên kỳ vọng là

\[
\tfrac13\cdot1+\tfrac13\cdot0+\tfrac13\cdot0=\tfrac13.
\]

Bốn kỳ vọng sau các nước 1, 4, 6, 9 lần lượt là

\[
\tfrac23,\quad\tfrac13,\quad\tfrac23,\quad1.
\]

Em dùng chúng để chọn nước đầu, với điều kiện X tiếp tục theo chính sách đã ghi trên trang.

Điều kiện về cách X chơi tiếp **không rút ra được từ riêng hàng tương ứng của trang tổng kết** `L01-7-02`.

#### Mã hóa kết quả – `L01-6-03`–`L01-6-04`

\[
P_w+r_lP_l
\]

\(P_w\) đo xác suất thắng, \(P_l\) đo xác suất thua, \(r_l\) là phần thưởng khi thua. Thắng được một, hòa được không nên chỉ còn hai số hạng trên.

Sau nước 6 ở \(p'\), nhánh O 8 cho X thắng, nhánh O 4 cho X thua. Nhánh O 9 chia thành hai khả năng bằng nhau.

\[
P_w=P_l=\tfrac13+\tfrac13\cdot\tfrac12=\tfrac12.
\]

Nếu chỉ tính thắng, nước 6 có kỳ vọng một nửa. Nếu phạt thua một đơn vị, kỳ vọng của nước ấy bằng không. Nước 4 trở thành lựa chọn tốt hơn.

#### Mục tiêu chung – `L01-5-01`, `L01-6-01`, `L01-7-02`

\[
\mathbb E_\pi[G_0]
=\mathbb E_\pi[R_1+\cdots+R_T].
\]

Cộng phần thưởng để đánh giá một lượt, lấy trung bình để đánh giá các lượt có thể xảy ra dưới cùng chính sách, rồi so sánh các chính sách theo con số ấy.

Trong ứng dụng chỉ có một hành động, như ví dụ InstructGPT, tổng chỉ có một phần thưởng nên \(G_0=R_1\).

Việc tính được đại lượng này chưa đủ để biết nó có biểu diễn đúng mục tiêu hay không. Em phải kiểm tra thêm thứ tự ưu tiên giữa các chính sách.

---

## 2. Nhận xét chung về bản sau chỉnh sửa

**Nên giữ nguyên thứ tự bảy mạch.** Bản sửa lần này đã giải quyết phần lớn những trở ngại khiến sinh viên phải dựa vào lời giảng để nối các khái niệm.

Mạch truyện hiện có thể tóm lại như sau.

> Phải chọn trước khi biết kết quả → xác định ai chọn và nhận gì → đánh giá cả lượt → đánh giá cách chọn và dự báo phản hồi → kiểm tra khung trên hệ thống thật → kiểm tra cách biểu diễn mục tiêu → xác định những bài toán còn phải giải.

Ba cải thiện đáng kể nhất là hình một chuyển ở `L01-2-05`, chuỗi hình lợi tức ở `L01-3-04`–`L01-3-08` và sự phân biệt giữa giá trị trạng thái với kỳ vọng sau một nước ở `L01-4-07`–`L01-4-09`.

**Điểm cần sửa trước khi dựng trang chiếu tập trung ở mạch 6**, tiếp đến là một số điều kiện của ví dụ và bảng tổng kết. Những vấn đề còn lại có thể xử lý bằng cách thay chữ, đổi nhãn hoặc tổ chức lại lớp hiện dần trên trang hiện có.

Tôi đã kiểm tra độc lập các nội dung sau.

- Có **72 mã trang riêng biệt, 7 mạch, 120 phút**, khớp bảng mạch và danh sách trang.
- Cả năm mạch nội dung đều có một hộp câu hỏi nhanh và một trang bài tập.
- Các xác suất và kỳ vọng tại `L01-4-09`, `L01-4-12`, `L01-6-03`, `L01-6-04` đều đúng khi liệt kê lại diễn biến theo giả thiết của nguồn.
- Với tình huống tự kiểm tra ở `L01-7-03`, giữ \(\pi_w\) và cho O luôn tận dụng nước thắng, giá trị tại \(p\) giảm từ \(2/3\) xuống \(1/4\). Câu hỏi có kết luận xác định.

Phần trực quan hóa được đánh giá theo đặc tả hình dự kiến. Chưa có đủ SVG hoàn chỉnh để kiểm tra khả năng đọc thực tế sau khi dựng.

---

## 3. Đối chiếu với nhận xét lần trước

### 3.1. Mười điều chỉnh ưu tiên

**1. Sửa định nghĩa bài toán chọn lặp lại một bước — `L01-6-08`. Đã thực hiện đầy đủ.**

Đã chuyển từ phần thưởng cố định sang phân phối thưởng cố định chưa biết. Hình cùng một mẫu B có hai kết quả nhấp và không nhấp giúp sinh viên hiểu ngay vì sao thử một lần chưa đủ. Đây là một trong những sửa đổi hiệu quả nhất.

**2. Làm rõ giới hạn biểu diễn và mục tiêu của ví dụ — `L01-6-06`, `L01-6-10`. Đã thực hiện một phần.**

Câu hỏi đã ghi rõ mục tiêu thắng cờ. Hình hai lịch sử giữ hướng và đổi hướng giải thích tốt trường hợp thiếu thông tin trạng thái. Hai cụm “đổi rủi ro nhỏ” và “trộn đảo thứ tự” vẫn chưa đủ để kể lại nguyên nhân.

**3. Viết quy tắc robot thực hiện được từ quan sát — `L01-4-08`. Đã thực hiện tốt.**

Hình bốn ô vừa cho giá trị, vừa cho hành động tương ứng với quan sát sạch hoặc bẩn. Cách trình bày này còn giúp sinh viên nối trở lại `L01-2-06`.

**4. Phân biệt giá trị trạng thái với kỳ vọng sau nước đầu — `L01-4-09`, `L01-7-02`. Đã thực hiện tốt ở phần giảng, còn thiếu ở tổng kết.**

Vạch phân cách sau nước đã chọn và nhãn “kỳ vọng sau nước” giải quyết đúng vấn đề. Hàng tổng kết vẫn thiếu điều kiện về chính sách tiếp theo của X.

**5. Sửa thứ tự tính lợi tức ngược — `L01-3-07`. Đã thực hiện đầy đủ.**

Bảng hiện từ điều kiện cuối đến hai hàng tính tiếp theo, kết quả vừa thu được được tô lại ở dòng sau. Việc tách cận sang `L01-3-08` cũng làm trang tính ngược dễ theo dõi hơn.

**6. Dùng lại bàn \(p,q\) — `L01-2-05`, `L01-4-01`. Đã thực hiện rất tốt.**

Hai nước X 4 và O 1 nằm dưới một ngoặc chung. Bàn \(q\) được dựng lại ngay cạnh bảng chính sách. Sinh viên không còn phải nhớ vị trí quân từ nhiều trang trước.

**7. Giới thiệu cụ thể \(\sigma\) — `L01-2-07`. Đã thực hiện đầy đủ.**

“O chọn đều” đã xuất hiện cùng ký hiệu. Ba nhánh bằng nhau ở `L01-4-09` có cơ sở từ mạch 2.

**8. Tách mô hình và lập kế hoạch — `L01-4-10`–`L01-4-12`. Đã thực hiện tốt.**

Việc đặt định nghĩa lập kế hoạch ở `L01-4-12` hợp lý. Sinh viên vừa biết mô hình trả về cái gì, sau đó thấy ngay cách dùng dự báo để chọn nước và hậu quả khi dự báo sai.

**9. Làm rõ bảy hệ quả — `L01-6-07`–`L01-6-09`. Đã thực hiện khá tốt.**

Cách nhóm H2, H3, H6 và giữ tọa độ các hàng khi thêm tên phần học phần là lựa chọn tốt. H5 đã dễ hiểu hơn. H3 và H7 còn thiếu tình huống phát sinh nhu cầu.

**10. Chuyển tự kiểm tra sang định tính — `L01-7-03`. Đã thực hiện tốt.**

Câu thứ nhất giữ nguyên chính sách của X, câu thứ hai kiểm phân biệt phần thưởng cuối với giá trị trạng thái kết thúc, câu thứ ba cố định mục tiêu. Không còn yêu cầu lặp phép tính của ví dụ trong mạch Tổng kết.

### 3.2. Các đề xuất bổ sung

Những việc sau đã hoàn thành và nên giữ.

- `storyboard-chung.md`, mục 1.1 và 2 đã phân biệt việc tính lợi tức, giá trị với việc kiểm tra khả năng biểu diễn mục tiêu.
- `L01-3-09` đã cho đủ dữ kiện để hiểu chi phí di chuyển của robot mà vẫn giữ ví dụ phụ ở mức một dòng kết quả.
- `L01-4-01`, `L01-4-04` đã làm rõ cách chọn khi có nhiều nước thắng và cách ưu tiên ô nhỏ.
- `L01-4-14` đã chỉ rõ chính sách của X và giải thích đầy đủ hơn vì sao bảng tỉ lệ thắng là ước lượng giá trị.
- `L01-5-01`, `L01-5-02` đã đặt lợi tức sát mũi tên phần thưởng và đổi tên cột thành “Nguồn phần thưởng”.
- `L01-6-01` đã bỏ chú giải dễ gây đồng nhất kỳ vọng với giá trị trạng thái, thêm yêu cầu kiểm riêng từng mục tiêu.
- `L01-6-03`, `L01-6-04` đã giải thích nhánh O 8 và đổi tiêu đề cột xác suất sang tiếng Việt.
- `L01-6-12` và Bài tập 01.10 trong `ghi-chu.md` đã thống nhất dữ kiện X đi trước.

Có ba điểm cần chú ý vì nội dung hiện tại bị rút ngắn so với kết quả đã được ghi nhận ở lần trước.

- `L01-3-03` lại dùng “điểm cả ván”, làm mất điều kiện điểm không gắn với chuyển nào.
- `L01-4-11` lại cho trực tiếp xác suất \(0{,}9\), làm mất dữ kiện chín lần thành công trong mười lần thử.
- `L01-4-15` đã thêm tình huống cụ thể về nước bị đánh giá thấp, nhưng vẫn giữ câu hỏi so sánh tốt hơn hay kém hơn khi chưa đủ điều kiện kết luận.

---

## 4. Nhận xét câu hỏi, đầu ra và liên kết từng mạch

### 4.1. Mạch 1 – Mở đầu

**Câu hỏi dẫn dắt.** Khi phải lựa chọn trước khi biết kết quả, cần mô tả bài toán bằng những thành phần nào?

**Đầu ra.** Sinh viên nhận ra ba đặc điểm của quyết định tuần tự và nhu cầu phân biệt phần mình điều khiển với phần còn phụ thuộc môi trường.

**Liên kết sang mạch 2.** Tốt. `L01-1-06` cho thấy nước trả lời của O có ý nghĩa, `L01-2-01` tiếp nhận đúng vấn đề quyền điều khiển.

Hình lớp hiện dần ở `L01-1-06` đủ sức làm trục trực quan cho cả bài. Phi ví dụ đếm ô trống trên cùng bàn cờ đặc biệt hữu ích vì giữ nguyên đối tượng mà thay đổi loại nhiệm vụ.

#### Chỉnh một câu trong câu chuyện chung

**Điểm trừ nhẹ – Ý đồ của mạch (`storyboard-chung.md`, mục 1.1, liên quan `L01-3-09`, `L01-4-09`).**

Câu “phần thưởng một bước không phân biệt nước thua với nước thắng, còn lợi tức thì phân biệt được” dễ khiến người viết deck sau này đồng nhất lợi tức của một ván với chất lượng nước đi.

Chính `L01-3-09` đã cho thấy điều tinh tế hơn. Cùng nước 4 có thể cho hai lợi tức khác nhau.

Nên thay câu chuyện chung bằng cách diễn đạt sau.

> Hai ván có thể cùng phần thưởng đầu nhưng khác lợi tức. Cùng một nước cũng có thể dẫn tới nhiều lợi tức, nên muốn đánh giá trước khi chơi phải xét các diễn biến và xác suất của chúng.

Câu này làm rõ động cơ của cả mạch 3 và mạch 4. Không cần thêm chữ lên trang vấn đề trung tâm.

### 4.2. Mạch 2 – Tác tử, môi trường và tín hiệu học

**Câu hỏi dẫn dắt.** X điều khiển phần nào của ván cờ và phản hồi nhận được cho X biết điều gì?

**Đầu ra.** Sinh viên phân ranh giới tác tử–môi trường, đọc được một chuyển, phân biệt trạng thái với quan sát và phần thưởng với nhãn.

**Liên kết sang mạch 3.** Rất tốt. Hai ván cùng nhận phần thưởng đầu bằng 0 ở `L01-2-08` tạo ra nhu cầu định nghĩa lợi tức, được tiếp nhận ở `L01-3-01`.

Câu hỏi `L01-2-12` kiểm quyền điều khiển. Bài tập `L01-2-13` kiểm khả năng nhận dạng tín hiệu học. Hai trạm dừng bổ sung cho nhau.

#### Làm rõ tín hiệu của học không giám sát

**Điểm trừ nhẹ – Hiểu trực quan thuật toán (`L01-2-08`–`L01-2-10`).**

Trang `L01-2-08` giới thiệu ba dạng học, nhưng các nhãn dự kiến “đầu ra đúng”, “tìm cấu trúc”, “chấm hành động” đang trộn hai cách phân loại. Cụm ở giữa nói việc cần làm, hai cụm còn lại thiên về thông tin nhận được.

Trong bài tập `L01-2-13`, sinh viên lại phải nhận dạng cả ba dạng từ dữ kiện.

Nên chỉnh hình thành ba khối có cấu trúc song song, mỗi khối gồm một hình dữ liệu và hai nhãn ngắn.

- Học có giám sát — “Có nhãn” → “Đoán đầu ra”.
- Học không giám sát — “Không nhãn” → “Tìm cấu trúc”.
- Học tăng cường — “Có phần thưởng” → “Chọn hành động”.

Giữ hai ván cùng nhận 0 xuất hiện trước hình ba dạng học. Khi đó sinh viên có thể giải thích được vì sao thiếu nhãn chưa đủ để kết luận là học không giám sát.

#### Cho sinh viên thấy ký hiệu được thay bằng dữ kiện

**Tinh chỉnh – Liên kết ví dụ–toán (`L01-2-04`, `L01-2-05`).**

Hình một chuyển đã tốt. Có thể thay hai nhãn dưới ngoặc `(1)`, `(2)` bằng nhãn thời gian tương ứng, đồng thời giữ nguyên vị trí sáu thành phần của dãy ký hiệu ở trang trước.

Khi hiện hình, lần lượt nối bàn \(p\), nước 4 và phần thưởng 0 với ba vị trí đầu của dãy. Làm tương tự với \(q\), nước 6 và phần thưởng 1.

Cách này giúp sinh viên đọc được chính xác vì sao chỉ số của phần thưởng đi trước chỉ số hành động một đơn vị.

### 4.3. Mạch 3 – Phần thưởng và lợi tức

**Câu hỏi dẫn dắt.** Khi phần thưởng ngay sau hành động chưa phân biệt được các diễn biến, cần đánh giá phần còn lại của lượt thế nào?

**Đầu ra.** Sinh viên hiểu phần thưởng trễ, tính được lợi tức ngược, giải thích cận và nhận ra giới hạn của một ván duy nhất.

**Liên kết sang mạch 4.** Đây là đoạn chuyển tốt nhất toàn bài. `L01-3-09` cho hai kết quả từ cùng nước 4. `L01-4-01` tiếp nhận bằng câu “Lợi tức biết sau ván; nước phải chọn trước.”

Thứ tự `L01-3-04` → `L01-3-05` → `L01-3-06` → `L01-3-07` → `L01-3-08` nên được giữ nguyên. Sinh viên lần lượt gặp vấn đề, thấy đại lượng cần xây dựng, kiểm hai cách hiểu sai, học cách tính rồi mới xem tính chất.

#### Khôi phục điều kiện của phi ví dụ phần thưởng

**Điểm trừ – Hiểu trực quan thuật toán (`L01-3-03`, `storyboard-chung.md`, mục 1.6).**

“Điểm cả ván” tự nó chưa vi phạm định nghĩa phần thưởng. Điểm ấy hoàn toàn có thể được gán vào chuyển cuối, như chính cách chấm Tic-tac-toe của bài.

Theo Định nghĩa 01.7 trong `ghi-chu.md`, thuộc tính bị vi phạm là điểm được ghi riêng mà không gắn với chuyển nào.

Nên thay ô phi ví dụ bằng:

> Điểm không gắn với chuyển nào.

Có thể rút ô “mỗi chuyển một số” thành “gắn với chuyển” để bù mật độ. Đồng bộ cách diễn đạt trong bảng khái niệm mục 1.6.

Đây là sửa đổi nhỏ về chữ nhưng quan trọng về định nghĩa.

#### Giải thích nguồn gốc cận năm chuyển

**Điểm trừ – Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh (`L01-3-08`).**

Hình hai ô đậm, ba ô mờ phân biệt tốt độ dài thực tế và giới hạn. Còn thiếu lý do số 5 xuất hiện.

Sinh viên vừa làm việc với thế cờ \(p\) có bốn ô trống, nên rất dễ tưởng rằng năm ô trên hình mô tả các nước còn có thể đi kể từ \(p\).

Đề nghị sửa hình như sau.

- Ngoặc hai ô đậm ghi “Ván đang xét”, \(T=2\).
- Ngoặc năm ô ghi “Giới hạn cả ván”, \(L=5\).
- Bên cạnh đặt biểu tượng bàn chín ô với năm vị trí X và bốn vị trí O, nhãn “X đi tối đa 5”.

Khi đó sinh viên thấy được ba tầng của lập luận. Ván cụ thể có hai chuyển, toàn bộ trò chơi cho phép X đi tối đa năm lần, mỗi chuyển có phần thưởng bị chặn.

Không cần thêm phép tính hay một trang chứng minh.

### 4.4. Mạch 4 – Chính sách, hàm giá trị và mô hình

**Câu hỏi dẫn dắt.** Khi chưa biết lợi tức của ván sắp chơi, X dùng gì để chọn, đánh giá và xét trước các lựa chọn?

**Đầu ra.** Sinh viên phân biệt ba chức năng, kiểm được chính sách hợp lệ, tính được giá trị bằng liệt kê và giải thích được hậu quả của mô hình sai.

**Liên kết sang mạch 5.** Có cơ sở nhưng còn yếu hơn các đoạn chuyển trước.

Mạch 4 dài nhất, song cả ba cụm đều cần thiết. Chính sách giải quyết việc lựa chọn, giá trị giải quyết việc đánh giá, mô hình giải quyết nhu cầu tính trước. Không nên cắt một trong ba cụm để lấy chỗ cho nội dung khác.

#### Làm cho ví dụ mô hình học được nhất quán với robot trước đó

**Điểm trừ – Mạch dẫn dắt, Hiểu trực quan thuật toán, Liên kết ví dụ–toán (`L01-2-07`, `L01-4-08`, `L01-4-11`, `storyboard-chung.md`, mục 1.6).**

Ở mạch 2, robot có luật tất định. Đến `L01-4-08`, robot vẫn di chuyển theo luật đó. Sang `L01-4-11`, robot đi từ ô 2 sang ô 3 với xác suất \(0{,}9\).

Nguồn đã giải thích đây là **biến thể robot có bánh xe trượt**, nhưng mặt trang bỏ mất chi tiết quyết định ấy.

Nên sửa hàng tương ứng trong bảng `L01-4-11` thành ba ô:

- Đối tượng — “Robot trượt, sang phải”.
- Trả về — “9/10 lần tới ô 3”.
- Mô hình — “Học được”.

Có thể giữ ô xuất phát bằng cách viết “Robot trượt từ ô 2” và dùng mũi tên sang phải trong hình nhỏ nếu đủ diện tích, hoặc rút câu cuối của trang để dành chỗ cho dữ kiện.

Chỉ cần một hàng kết quả. Không cần dựng thêm lượt tính tay cho robot.

#### Làm rõ một nhánh trong phép tính bốn kỳ vọng

**Tinh chỉnh – Trực quan hóa, Liên kết ví dụ–toán (`L01-4-09`, `L01-4-12`).**

Hàng X 4, O 6 đang kết thúc bằng lá “X không thắng”. Giá trị bằng 0 là chính xác, nhưng đây chính là nhánh khó tự suy ra nhất.

Nên cho lá này có hai dòng ngắn hoặc hai nhánh con thu gọn.

- X 1 → O thắng.
- X 9 → hòa.

Cả hai gộp vào cùng kết quả 0.

Tương tự, tại `L01-4-12`, hàng X 6, O 1 nên ghi “X 4 hoặc 9 thắng” để nhất quán với quy tắc chọn đều giữa các nước thắng của \(\pi_w\).

Hai thay đổi giúp hình thể hiện đúng việc rút gọn những diễn biến có cùng kết quả.

#### Sửa câu hỏi so sánh khả năng học

**Điểm trừ – Mạch dẫn dắt, Từ lý thuyết đến thuật toán (`L01-4-15`).**

Câu (b) mới đã đi đúng hướng. Câu (a) “X tham lam học tốt hơn hay kém hơn X thăm dò?” vẫn khiến sinh viên nghĩ phải chứng minh một quan hệ hơn kém tổng quát.

Dữ kiện trên trang chỉ đủ để chỉ ra nguy cơ bỏ lỡ một lựa chọn tốt.

Nên tổ chức lại hai câu theo thứ tự nguyên nhân rồi hệ quả.

> (a) Nước tốt bị đánh giá thấp ban đầu. X luôn tham lam có thể bỏ qua nó mãi không?
> (b) Thử nước khác giúp phát hiện sai lầm ấy thế nào?

Rút phần giới thiệu để giữ trần 60 âm tiết.

Cách hỏi này dùng lại trực tiếp nhận xét “luôn ô 1: không gặp \(q\)” ở `L01-2-10`, đồng thời chuẩn bị tốt hơn cho H3.

#### Phân biệt trang dạy thao tác với trang kiểm tra thao tác

**Điểm trừ nhẹ – Từ lý thuyết đến thuật toán (`storyboard-chung.md`, mục 1.3, M4 và M5).**

Bản sửa đã thêm `L01-4-04` và Bài tập 01.5 vào M4. Tuy nhiên, bảng vẫn xếp một số trang minh họa vào cột kiểm tra như thể sinh viên đã phải tự thực hiện thao tác.

- M4 được minh họa ở `L01-4-04`. Bài tập 01.5 mới yêu cầu sinh viên tự viết phân phối.
- M5 được tính mẫu ở `L01-4-07`. `L01-4-14` kiểm nhận dạng giá trị, còn `L01-6-13` và `L01-7-03` kiểm trường hợp kết thúc. Bài tập 01.6 mới kiểm đầy đủ việc liệt kê diễn biến.

Nên ghi rõ trong bảng kế hoạch đâu là **tính mẫu**, đâu là **kiểm khái niệm**, đâu là **tự tính**.

Ở `L01-4-07`, có thể cho hiện cây với xác suất trước, để sinh viên tự dự đoán kết quả rồi mới hiện dòng tính tương ứng. Thay đổi này không cần thêm chữ hay thêm trang.

### 4.5. Mạch 5 – Ứng dụng của Học tăng cường

**Câu hỏi dẫn dắt.** Khung vừa xây dựng có mô tả được hệ thống thật không, và con số dùng để học được tạo ra thế nào?

**Đầu ra.** Sinh viên ghép các thành phần thành một hệ thống hoàn chỉnh và nhận ra phần thưởng là một lựa chọn thiết kế.

**Liên kết sang mạch 6.** Rất tốt. Hai mức tăng điểm bị cắt thành cùng một phần thưởng là một động cơ cụ thể để kiểm tra xem việc tối đa hóa phần thưởng có phục vụ đúng mục tiêu không.

Không nên bỏ mạch này chỉ vì các mạch 2–4 đã có bảng ứng dụng. Các bảng trước minh họa từng khái niệm. `L01-5-01` và `L01-5-03` yêu cầu sinh viên nhận dạng đồng thời nhiều thành phần của một hệ thống.

#### Làm rõ chỗ chuyển từ mô hình sang bộ chấm

**Điểm trừ nhẹ – Ý đồ của mạch, Mạch dẫn dắt (`L01-4-13`–`L01-5-01`, `storyboard-chung.md`, mục 2).**

Câu mở “Tác tử không điều khiển được cách chấm điểm” đúng nhưng mới nối trực tiếp với quyền điều khiển ở mạch 2. Sinh viên vừa học mô hình thuộc tác tử, bây giờ lại gặp mô hình ngôn ngữ và bộ chấm.

Đây là cơ hội tốt để kiểm tra giới hạn của cách gọi “mô hình”.

Đề nghị ở `L01-5-01` giữ nguyên bố cục hình, thay câu mở bằng một câu liên kết rõ hơn.

> Bộ chấm thuộc môi trường vì tác tử không điều khiển nó.

Đặt hai nhãn chức năng ngay trên hình.

- Trong tác tử — “Chọn câu trả lời”.
- Trong môi trường — “Chấm câu trả lời”.

Hai nhãn sử dụng cùng bố cục chức năng với sơ đồ mạch 4. Sinh viên có thể tự phân biệt bộ phận chọn hành động, bộ phận trả thưởng và mô hình dự báo dùng để lập kế hoạch.

#### Thống nhất phần thưởng khi học trong ví dụ DQN

**Tinh chỉnh – Hiểu trực quan thuật toán (`L01-5-02`, `L01-5-03`).**

Hình hai mức tăng điểm cùng trở thành \(+1\) đã đủ để hiểu thông tin bị mất. Tuy nhiên, câu (c) ở `L01-5-03` yêu cầu xác định phần thưởng khi học nói chung.

Có thể thay ô DQN trong bảng `L01-5-02` bằng “đổi điểm, cắt khi học”, đồng thời đặt nhãn ngắn dưới khối cắt thưởng trong hình:

> Âm, không, dương → −1, 0, +1.

Đây là dữ kiện của Tình huống 01.3 và Bài tập 01.12 trong nguồn. Cần rút chữ tương ứng vì trang đã ở mức 60 âm tiết.

### 4.6. Mạch 6 – Giả thuyết phần thưởng và các phần của học phần

**Câu hỏi dẫn dắt.** Khi nào tối đa hóa lợi tức kỳ vọng thực sự đạt mục tiêu, và cách đặt bài toán ấy để lại những vấn đề gì cho học phần?

**Đầu ra.** Sinh viên phân biệt thay đổi mục tiêu, đặt sai phần thưởng và giới hạn biểu diễn, sau đó nối các hệ quả với bảy nhóm bài toán.

**Liên kết sang mạch 7.** Về nội dung đã khép được vòng từ giả thiết giới hạn độ dài đến phạm vi áp dụng của kết luận.

Đây là mạch có nhiều tiến bộ nhất nhưng cũng còn nhiều dư địa cải thiện nhất.

#### Giữ nguyên thứ tự phát biểu, kiểm tra và phản ví dụ

`L01-6-01`–`L01-6-05` hiện tạo thành một chuỗi hợp lý.

- Phát biểu giả thuyết.
- Nêu cách kiểm và những mục tiêu biểu diễn được.
- Dùng cùng diễn biến để so hai cách mã hóa.
- Chỉ ra trường hợp người thiết kế thực sự đặt sai phần thưởng.

Đặc biệt, việc giữ \(p'\) ở đây là có lý do. Ở \(p\), nước 9 vẫn đứng đầu dưới cả hai cách mã hóa. Ở \(p'\), thứ tự hai nước tốt nhất thay đổi nên sinh viên mới thấy được tác động của mục tiêu.

**Tinh chỉnh – Mạch dẫn dắt (`L01-6-03`).** Câu mở hiện tại “Chơi tốt có hai cách hiểu” có thể mạnh hơn nếu nhắc lý do phải chuyển thế cờ.

> Ở thế cờ mới, hai cách chấm có thể đổi nước tốt nhất.

Hình vẫn dùng đúng thế cờ \(p'\) và chính sách tiếp theo đã nêu.

#### Ưu tiên cao nhất – Làm cho giới hạn biểu diễn có thể giải thích bằng lời

**Điểm trừ – Hiểu trực quan thuật toán, Trực quan hóa, Cân bằng trực giác–chứng minh (`L01-6-06`).**

Hình giữ hướng và đổi hướng rất tốt. Hai lịch sử khác nhau dẫn tới cùng một chuyển hiện tại, trong khi mục tiêu muốn đánh giá chúng khác nhau. Sinh viên nhìn thấy ngay thông tin bị thiếu.

Ba hàng còn lại chưa đồng đều với ví dụ này.

- “Đổi rủi ro nhỏ” chưa cho biết điều gì được đem ra đánh đổi.
- “Cần thưởng đã nhận” chưa nói rõ tại sao trạng thái hiện tại không đủ.
- “Trộn đảo thứ tự” chưa nói trộn đối tượng nào, thứ tự nào bị đảo.

Ngoài ra, câu nối “không thưởng trên chuyển nào đủ” cần giới hạn vào cách biểu diễn trạng thái đang xét. Nếu bỏ điều kiện ấy, sinh viên dễ nghĩ rằng thêm hướng trước vào trạng thái vẫn không giúp giải quyết được vấn đề.

**Đề xuất sửa ngay trên trang hiện có.**

Rút câu nối thành:

> Với trạng thái hiện có, thưởng từng chuyển chưa đủ.

Giữ bốn hàng, sửa nội dung theo hướng sau.

- **An toàn trước** — Phạt hữu hạn vẫn cho đánh đổi. Cách xử lý là đổi khung mục tiêu.
- **Nhạy rủi ro** — Cần nhớ thưởng đã nhận. Cách xử lý là lưu tổng thưởng.
- **Ngưỡng va chạm** — Trộn chính sách có thể đảo ưu tiên. Cách xử lý là đặt ràng buộc riêng.
- **Giữ hướng** — Thiếu hướng trước. Cách xử lý là lưu hướng trước.

Có thể rút các tiêu đề cột thành “Mục tiêu”, “Vướng mắc”, “Cách xử lý”, sau đó đo lại theo trần 60.

**Hình đề xuất.** Dùng cùng vùng hình rộng 420 px, thay nội dung theo lớp hiện dần.

- Khi nói về giữ hướng, dùng nguyên hình hai lịch sử hiện có.
- Khi nói về ngưỡng va chạm, hiện hai lựa chọn A và B. A chậm nhưng đạt ngưỡng, B nhanh hơn nhưng vượt ngưỡng. Đánh dấu A được ưu tiên.
- Hiện thêm cùng một chính sách an toàn C, trộn với A và B theo cùng tỉ lệ. Đặt hai kết quả mới vào vùng đạt ngưỡng, B lúc này được ưu tiên vì nhanh hơn.

Chỉ cần sơ đồ định tính với một vạch ngưỡng và hai cặp điểm trước, sau. Không cần thêm phép tính tay hay tên tiên đề.

Sinh viên có thể kể lại lý do bằng một câu. Khi cả hai phương án cùng trở nên an toàn, ưu tiên về tốc độ làm thứ tự thay đổi, trong khi việc trộn cùng một phương án theo cùng tỉ lệ không thể đảo thứ tự của hai kỳ vọng thông thường.

Đây là mức trực giác phù hợp với bài mở đầu.

#### Làm rõ quan hệ nguyên nhân và bài toán con trong bản đồ học phần

**Điểm trừ – Từ lý thuyết đến thuật toán, Ý đồ của mạch, Trực quan hóa (`L01-6-07`, `L01-6-09`, `storyboard-chung.md`, mục 2).**

Bản đồ hiện đã cho biết mỗi hệ quả đi đến phần nào. Để sinh viên giải thích được vì sao học phần cần từng phần ấy, nên tận dụng chính những hình đã gặp.

Đề nghị giữ bảy hàng, vị trí và cách hiện theo nhóm. Trong mỗi hàng, dùng một hình nhỏ gợi lại bằng chứng của bài trước khi hiện câu hỏi con.

1. **H1 – Giới hạn của lợi tức.** Dùng lại dải ô của `L01-3-08`, cho phần bên phải kéo dài. Nhãn “Không còn cận lượt” → “Định lại lợi tức”. Sinh viên thấy ngay giới hạn nào của phép tính cũ mất đi.

2. **H2 – Biết mô hình.** Dùng cây ba nhánh của O ở `L01-4-09`. Nhãn “Mô hình cho sẵn” → “Tính chính sách tốt nhất”. Cụm này rõ mục tiêu hơn “tính cách chơi”.

3. **H3 – Chỉ có kinh nghiệm.** Dùng lại nước X 4 được đánh dấu trên ván thắng ở `L01-3-04`. Tách thành hai quan hệ nhỏ, “Thưởng đến trễ” → “Gán công”, “Chỉ thấy nước chọn” → “Thăm dò, khai thác”.

4. **H4 – Quá nhiều trạng thái.** Dùng hình bảng có vài ô đã biết và nhiều ô trống. Giữ “Đánh giá chỗ mới”. Hàng này hiện đã khá rõ.

5. **H5 – Điều chỉnh chính sách.** Dùng hai hàng xác suất của `L01-4-07` trên cùng cây kết quả. Nhãn “Đổi cách chọn” → “Tăng lợi tức kỳ vọng”. Như vậy sinh viên thấy đại lượng nào được điều chỉnh và điều chỉnh để làm gì.

6. **H6 – Học mô hình.** Dùng lại robot trượt của `L01-4-11` và mũi tên từ dữ liệu đến dự báo. Giữ màu chung với H2 và nhãn “Học được”.

7. **H7 – Nới giả thiết của bài toán.** Dùng lại O và bộ chấm của `L01-5-01`. Hai nhãn đầu vào có thể là “Đối thủ cũng học” và “Chưa có thưởng sẵn”. Hai đầu ra tương ứng là “Môi trường thay đổi” và “Học từ sở thích”.

Ở `L01-6-09`, chỉ hiện thêm cột tên các phần như thiết kế hiện tại. Không cần đưa số hiệu bài lên mặt trang.

Những hình nhỏ này thay cho các biểu tượng chung, giữ nguyên diện tích và số trang. Hình sẽ giúp sinh viên nhìn lại bài vừa học để giải thích sự cần thiết của phần học tiếp theo.

#### Giữ bài toán chọn một bước ở đúng vị trí hiện tại

`L01-6-08` đã xử lý tốt nhận xét quan trọng nhất của lần trước.

Việc đặt nó sau khi giới thiệu H3 và trước khi hoàn chỉnh bản đồ học phần cho phép sinh viên thấy một trường hợp giản lược có chủ đích.

- Bỏ phần thưởng trễ nên không còn vấn đề gán công.
- Giữ phân phối thưởng chưa biết nên vẫn phải thăm dò.

Đây là một minh họa tốt cho tiêu chí từ khái niệm đến bài toán con.

#### Trạm dừng và bài tổng hợp

`L01-6-10` đã có ba câu hỏi với ba nhiệm vụ khác nhau. Giữ câu hỏi này sau bản đồ là hợp lý vì câu (c) kiểm cả H4.

`L01-6-12`–`L01-6-13` dùng đúng ví dụ chung và giải quyết được một nhầm lẫn quan trọng. X vừa nhận phần thưởng dương nhưng trạng thái sau nước thắng lại có giá trị bằng không.

**Tinh chỉnh – Mạch dẫn dắt (`L01-6-11`–`L01-6-13`, `L01-7-01`).** Khi hiện lời giải cuối cùng, nên tô lần lượt hai vùng trên bàn cờ hoặc dòng thời gian.

- Mũi tên đi vào thế thắng mang phần thưởng.
- Phần sau thế thắng để trống, thể hiện không còn phần thưởng tương lai.

Dùng lại chính hai vùng đó trong lớp tương ứng của sơ đồ `L01-7-01`. Bài tập tổng hợp khi ấy trở thành cầu nối trực quan sang tổng kết.

### 4.7. Mạch 7 – Tổng kết

**Câu hỏi dẫn dắt.** Sinh viên đã có thể mô tả một bài toán Học tăng cường và nêu điều kiện để cách đánh giá phục vụ đúng mục tiêu chưa?

**Đầu ra.** Câu trả lời định tính cho vấn đề trung tâm, bảng kết quả kèm giả thiết và khả năng vận dụng vào tình huống thay đổi.

`L01-7-01` hiện trả lời tốt câu hỏi trung tâm. Sơ đồ đủ được dành cho tổng kết là quyết định đúng. Lúc này sinh viên đã có đủ kiến thức để đọc đồng thời vòng tương tác, chính sách, hàm giá trị, mô hình và lợi tức.

Bốn kết luận trên trang có đủ điều kiện về mục tiêu và phạm vi lượt bị chặn.

#### Hoàn thiện hàng kỳ vọng sau một nước

**Điểm trừ – Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh (`L01-7-02`).**

Đây là đề xuất lần trước chưa được xử lý trọn vẹn.

Hàng hiện tại gồm kết quả “kỳ vọng sau một nước”, giả thiết “mô hình đúng” và nội dung “luật và \(\sigma\) của O”.

Những dữ kiện đó xác định cách môi trường phản hồi. Để tính lợi tức đến cuối ván, còn phải biết X tiếp tục chọn nước thế nào.

Ngay trong ví dụ chung, sau nước đầu giống nhau, X chọn đều và X ưu tiên nước thắng có thể cho hai kỳ vọng khác nhau.

Nên sửa ba ô thành:

- Kết quả — “Kỳ vọng sau nước”.
- Giả thiết — “Mô hình đúng, chính sách tiếp cố định”.
- Công thức hoặc định nghĩa — “Trung bình theo xác suất”.

Có thể rút tiêu đề cột cuối thành “Công thức” theo mẫu cố định của bài khái niệm, đồng thời rút một số ô lặp để giữ trần 60.

Không cần thêm cột hay thêm ký hiệu giá trị hành động.

#### Làm rõ mức phạt trong câu tự kiểm tra thứ ba

**Điểm trừ nhẹ – Mạch dẫn dắt (`L01-7-03`, câu 3).**

Câu hỏi đã tốt hơn bản trước vì cố định mục tiêu “thắng nhiều nhất”. Tuy nhiên, “phạt thêm khi thua” vẫn có thể được hiểu là một mức phạt bất kỳ.

Trong chính ví dụ \(p'\), một mức phạt đủ nhỏ chưa chắc làm đổi nước đứng đầu. Sinh viên có thể trả lời theo hai hướng tùy cách hiểu “phù hợp”.

Có thể viết định tính và xác định hơn:

> Ở \(p'\), chỉ muốn thắng nhiều nhất. Phạt thua ngang mức thưởng thắng có còn chọn đúng nước?

Câu này giữ tinh thần TB32, không lặp số của ví dụ và kiểm đúng tác động của hai cách mã hóa đã học.

---

## 5. Những việc nên sửa trước khi dựng trang chiếu

### Ưu tiên 1 – Khắc phục những chỗ sinh viên chưa thể tự giải thích

1. `L01-6-06` — Làm rõ giới hạn biểu diễn theo trạng thái đã chọn, đặc biệt việc đánh đổi rủi ro và đảo thứ tự khi trộn chính sách.
2. `L01-6-07`, `L01-6-09` — Nối H3, H5, H7 với các bằng chứng cụ thể vừa xuất hiện trong bài.
3. `L01-4-11` — Khôi phục dữ kiện robot trượt và chín lần thành công trong mười lần thử.
4. `L01-3-03` — Khôi phục điều kiện điểm tổng kết không gắn với chuyển nào.
5. `L01-7-02` — Bổ sung chính sách tiếp theo của X vào giả thiết tính kỳ vọng sau một nước.

### Ưu tiên 2 – Hoàn thiện đường dẫn giữa các khái niệm

6. `L01-3-08` — Cho thấy nguồn gốc của giới hạn năm chuyển.
7. `L01-4-15` — Chuyển câu hỏi so sánh chung sang phân tích nguy cơ bỏ lỡ nước tốt.
8. `L01-5-01` — Làm rõ chức năng của bộ chấm khi chuyển từ mô hình dự báo sang ứng dụng.
9. `L01-2-08` — Thể hiện ba dạng học bằng cùng một cấu trúc dữ kiện và mục tiêu.
10. `L01-7-03` — Cụ thể hóa câu hỏi về mức phạt thua bằng quan hệ định tính.

### Ưu tiên 3 – Đồng bộ kế hoạch và kiểm tra trước khi dựng

- **`storyboard-chung.md`, mục 1.1.** Phân biệt lợi tức của một ván với đánh giá chất lượng một nước.
- **Mục 1.3.** Phân biệt trang tính mẫu, câu hỏi nhận dạng và bài tập thực sự kiểm tra thao tác.
- **Mục 1.6.** Đồng bộ phi ví dụ phần thưởng và dữ kiện robot trượt với mặt trang.
- **`storyboard-cac-mach.md`, mục 4–5.** Đo lại mật độ sau khi có hình hoàn chỉnh. Bảng hiện có 65 trang được đếm, đúng 33 trang không quá 30 âm tiết. Các hình chưa dựng đang được tính với giả thiết không có nhãn dài quá năm âm tiết.

Tôi giữ nguyên phương án **72 trang, 120 phút, bảy mạch**. Không có đề xuất nào ở trên cần thêm trang, thêm ví dụ tính tay đầy đủ hoặc đưa thuật toán vào Bài 01.

## 6. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo này chỉ có thể khắc phục bằng cách vi phạm luật cố định.

Tôi không tính điểm trừ cho việc bài không có thuật toán, bìa không có luận điểm, trang tiêu đề mạch không có câu dẫn, trang vấn đề trung tâm chưa có câu trả lời và bảng tổng kết dùng cấu trúc ba cột của bài khái niệm.

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. Sinh viên kể lại được mục đích toàn bài và lý do chuyển qua các khái niệm chính, còn phải suy diễn một phần động cơ của H3 và H7 tại `L01-6-07`. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9. Tám khái niệm đều có ví dụ và phi ví dụ, nhưng điều kiện của phi ví dụ tại `L01-3-03`, biến thể robot tại `L01-4-11` và hai giới hạn biểu diễn tại `L01-6-06` chưa đủ rõ. |
| Mạch dẫn dắt | 8,5 | Mốc 8–9. Thứ tự bảy mạch và các cụm định nghĩa đã hợp lý, còn chỗ chuyển thiếu dữ kiện tại `L01-4-11` và câu hỏi dẫn sang thăm dò tại `L01-4-15` chưa thật chặt. |
| Trực quan hóa | 8,5 | Mốc 8–9. Các hình một chuyển, lợi tức, chính sách và cây xác suất mang được lập luận chính, còn một số quan hệ ở `L01-6-06`–`L01-6-07` chủ yếu dựa vào nhãn chữ. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8–9. Các công thức chính có đường tính trên ví dụ, nhưng nguồn gốc giới hạn năm chuyển ở `L01-3-08`, xác suất robot ở `L01-4-11` và điều kiện chính sách ở `L01-7-02` chưa đầy đủ. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Truy hồi, cận, kỳ vọng và hậu quả của mô hình sai có trực giác và lý do rõ, còn kết luận về giới hạn biểu diễn tại `L01-6-06` chưa có đủ lập luận để sinh viên tự giải thích. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8–9. Bảy hệ quả đã nối đúng với bảy phần học phần và bài toán chọn một bước đã làm rõ nhu cầu thăm dò, còn động cơ gán công và hai hướng mở rộng ở `L01-6-07`–`L01-6-09` cần thể hiện cụ thể hơn. |
