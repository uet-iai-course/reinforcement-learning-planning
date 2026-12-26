# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 01 (2026-12-26)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 46 trang (L01-1-07, L01-2-01, L01-2-07, L01-2-11, L01-2-12, L01-6-12, L01-6-13, L01-2-08, L01-2-10, L01-3-01, L01-3-03, L01-2-13, L01-3-04, L01-3-09, L01-3-06, L01-3-10, L01-4-01, L01-4-04, L01-4-15, L01-4-05, L01-4-08, L01-4-14, L01-7-03, L01-4-09, L01-4-13, L01-5-01, L01-5-02, L01-5-03, L01-6-01, L01-6-06, L01-6-04, L01-6-10, L01-6-07, L01-6-09, L01-6-11, L01-7-01, L01-1-06, L01-2-04, L01-1-01, L01-2-00, L01-3-00, L01-4-00, L01-5-00, L01-6-00, L01-7-00, L01-2-05).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-toan-bai-2026-12-26-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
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
# Nhận xét storyboard Bài 01, kế hoạch chung (bản sau chỉnh sửa, vòng 4)

Phạm vi: mạch truyện của cả bài, gồm thứ tự bảy mạch, câu hỏi và đầu ra của từng mạch, và chỗ nối giữa các mạch. Bài được chấm theo mục "Mặt trang" và hình dự kiến trong `storyboard-cac-mach.md`. Ghi chú bài giảng chỉ dùng để đối chiếu nguồn. Tôi đã kiểm lại mọi xác suất và kỳ vọng bằng cách liệt kê diễn biến: q, bốn nước ở p theo σ và theo σ̂, bốn nước ở p′, p″, robot và bài 01.3. Tất cả đều đúng.

---

## 1. Kể lại như sinh viên

### 1.1 Ý đồ của bài

Ở thế cờ p, X phải chọn một nước khi chưa biết O sẽ đáp ra sao, và thắng thua chỉ biết khi hết ván. Muốn học cách chọn trong tình huống như vậy, trước hết phải mô tả được bài toán: ai chọn, ai trả phản hồi, phản hồi là số gì, đánh giá cả ván và đánh giá một cách chọn thế nào. Bài đi từ thế cờ p, qua tám khái niệm, tới năm hệ thống thật. Sau đó bài hỏi con số tối đa hóa có thật sự biểu diễn mục tiêu không, và mỗi chỗ còn hở mở ra một phần của học phần.

### 1.2 Từng khái niệm: định nghĩa, ví dụ, phi ví dụ

- **Tác tử** (`L01-2-01`…`-03`). Định nghĩa: phần nhận quan sát và chọn hành động hợp lệ, tức phần điều khiển được. Ví dụ: X chọn ô; chương trình robot chọn lệnh. Phi ví dụ: O chọn nước; bánh xe quay, cảm biến báo. Lý do: chúng nằm ngoài quyền quyết định của tác tử.
- **Môi trường, vòng tương tác** (`-04`, `-05`). Định nghĩa: phần nằm ngoài tác tử, trả phần thưởng và quan sát mới theo luật. Ví dụ: ván X 4, O 1, X 6 cho hai bộ (p, 4, 0) và (q, 6, 1); nước của O nằm trong phản hồi. Phi ví dụ: cuốn sổ X tự sửa, vì sổ thuộc tác tử.
  - Ở `L01-2-05`, dòng "X chọn hai lần nên $T=2$" dùng $T$ khi chưa có định nghĩa. Chữ $T$ đến `L01-3-04` mới có nghĩa. **Không rút ra được từ trang chiếu `L01-2-05`:** $T$ đo gì.
- **Trạng thái và quan sát** (`-06`, `-07`). Trạng thái là cấu hình mà luật dùng, quan sát là phần tác tử nhận được. Robot thấy cùng chữ "sạch" ở ba ô, nên không biết mình đang ở đâu. Bảng phân loại có hai trục: luật ngẫu nhiên hay tất định, quan sát đầy đủ hay một phần.
- **Tín hiệu học** (`-08`…`-10`). Định nghĩa: thông tin người học nhận về đầu ra hay hành động của mình. Ví dụ: $R_1=0$ chấm nước đã chọn; "ô 9 đúng" là nhãn. Phi ví dụ: điểm ván của kiện tướng, vì nó chấm người khác.
  - Ba nhãn dưới hình "đầu ra đúng", "tìm cấu trúc", "chấm hành động" không song song với nhau. Nhãn giữa nói việc phải làm, hai nhãn kia nói thông tin nhận được. Vì vậy em khó dùng chúng để làm câu (b) của `L01-2-13`.
- **Phần thưởng** (`L01-3-01`…`-03`). Định nghĩa: một số thực cho mỗi chuyển, do bài toán quy định. Ví dụ: ván thắng 0 rồi 1; robot $-0{,}1$ mỗi lần đi. Phi ví dụ: "ô 9 đúng" vì đó là chỉ dẫn, không phải số; "điểm cả ván, không gắn chuyển" vì thiếu thuộc tính "mỗi chuyển một số". Bản này đã kể lại được trọn.
- **Lợi tức** (`-04`…`-08`). Định nghĩa: tổng phần thưởng từ sau bước t tới hết lượt. Hai ván cùng $R_1=0$ có lợi tức khác nhau. Phi ví dụ: chỉ lấy $R_1$ thì thiếu thưởng cuối; lấy $R_1+R_2$ ở mốc 2 là cộng phần đã nhận trước. Tính chất: hệ thức truy hồi, và cận cần số chuyển có giới hạn.
  - Ở `L01-3-08`, nhãn "X đi tối đa 5" đặt cạnh "ván từ p" ($T=2$). Từ p, X chỉ còn đi được 2 nước. Em đoán được L là giới hạn của mọi ván Tic-tac-toe chứ không riêng ván từ p, nhưng hình không nói vậy. **Phải đoán ở `L01-3-08`.**
- **Chính sách** (`L01-4-01`…`-04`). Định nghĩa: mỗi trạng thái chưa kết thúc có một phân phối trên các hành động hợp lệ. Ví dụ: π_u, π_w ở q. Phi ví dụ: "đánh ô 5" (ô có quân), 0,6 và 0,6 (tổng 1,2), "ô O định đánh" (chưa biết ý định của O). Phân loại: chính sách tất định là trường hợp con; π_w tất định ở q nhưng không tất định ở p. Kể lại trọn.
- **Hàm giá trị** (`-05`…`-08`). Định nghĩa: lợi tức kỳ vọng khi xuất phát từ s rồi theo π. Ví dụ: v của π_u ở q bằng ½, của π_w bằng 1; robot có 0,7 / 0,8 / 0,9 / 1. Phi ví dụ: "giá trị của q là ½" thiếu chính sách; "$R_1$ của nước 4" không đo lợi tức. Kể lại trọn.
- **Mô hình và lập kế hoạch** (`-09`…`-12`). Mô hình dự báo phản hồi một bước, thuộc tác tử và có thể sai. Ví dụ: luật cùng σ (cho sẵn); robot trượt tới ô 3 chín lần trong mười (học được). Phi ví dụ: $v_\pi$ trả lợi tức kỳ vọng, π trả xác suất chọn. Mô hình sai σ̂ cho bốn kỳ vọng bằng nhau, X chọn ô 1, trong khi ô 9 mới tốt nhất. Kể lại trọn; dữ kiện robot trượt đã có.
- **Ứng dụng** (`L01-5-01`, `-02`). InstructGPT mô tả được bằng bốn thành phần, với lợi tức bằng phần thưởng duy nhất. Phép cắt thưởng của DQN làm +10 và +200 cùng thành +1.
  - Em vừa học "mô hình thuộc tác tử" ở `L01-4-10`, nhưng `L01-2-11` lại ghi môi trường của InstructGPT gồm "mô hình chấm", còn `L01-5-01` gọi cùng bộ phận ấy là "bộ chấm". **Phải đoán ở `L01-2-11`/`L01-5-01`:** "mô hình chấm" có phải mô hình theo nghĩa của bài không.
- **Giả thuyết phần thưởng** (`L01-6-01`…`-06`). Phát biểu: mọi mục tiêu có thể hiểu là làm lớn nhất kỳ vọng của tổng phần thưởng. Muốn kiểm một mục tiêu thì tìm cách thưởng xếp các chính sách đúng như mục tiêu. Ở p′, đổi mã hóa thua làm đổi nước tốt nhất, vì hai mã hóa là hai mục tiêu khác nhau. Đặt sai: thưởng ăn quân, sửa bằng cách đổi thưởng. Gặp khó: bốn trường hợp ở `L01-6-06`.
  - Hàng "luôn đi một hướng" kể lại được nhờ hình hai lịch sử.
  - Hàng "an toàn trước": em đoán "phạt lớn mấy vẫn đổi được" nghĩa là đủ nhanh thì bù được phạt.
  - **Không rút ra được từ trang chiếu `L01-6-06`:** hàng "va chạm dưới ngưỡng" trộn chính sách nào với chính sách nào, và vì sao kỳ vọng tổng thưởng không bị đảo như vậy. "Nhạy rủi ro" nghĩa là gì cũng không có trên trang.
  - Vì thế em trả lời được câu (b) của `L01-6-10` bằng cách so mẫu, nhưng không "giải thích" được như hộp câu hỏi yêu cầu.
- **Hệ quả và các phần** (`L01-6-07`…`-09`). H1, H3, H4, H6, H7 kể lại được kèm lý do trong cột "vì". Bài toán chọn lặp lại một bước (`-08`): bỏ thưởng trễ nên không cần gán công, nhưng vẫn phải thăm dò.
  - **Phải đoán ở `L01-6-07`:** H2 "tính cách chơi", H3 "học cách chơi" và H5 "chỉnh trực tiếp chính sách" khác nhau ở đâu. Cả ba đều nói về việc có được chính sách. Chữ "cách chơi" lại chưa được gọi đúng tên.

### 1.3 Các cách làm trong bài (bài không có thuật toán)

- **Tính lợi tức ngược** (`L01-3-07`). Ý tưởng: phần thưởng còn lại bằng phần thưởng sắp nhận cộng phần còn lại từ mốc sau. Cách làm: bắt đầu ở mốc cuối với 0, lùi từng chuyển, mỗi lần cộng một phần thưởng vào tổng vừa tính. Cách này đúng vì mỗi lần lùi chỉ thêm đúng một số hạng. Khác với cộng lại từ đầu ở chỗ dùng lại tổng đã có.
- **Tính giá trị bằng liệt kê** (`L01-4-07`). Cố định chính sách, liệt kê các nhánh, nhân xác suất với lợi tức ở lá rồi cộng. Khác với lợi tức ở chỗ đây là trung bình tính trước khi biết ván nào xảy ra.
- **Kỳ vọng sau một nước, lập kế hoạch** (`L01-4-09`, `-12`). Cố định nước đầu, xét ba cách O đáp theo σ, cho X chơi tiếp theo π_w, rồi lấy trung bình. Làm lại cho cả bốn nước đầu và chọn nước có kỳ vọng lớn nhất. Khác với tính giá trị ở chỗ nước đầu do mình chọn chứ không theo π. Nếu dùng σ̂ thì phép tính đúng theo mô hình nhưng nước được chọn kém hơn trước O thật.
- **Kiểm mã hóa mục tiêu** (`L01-6-03`, `-04`). Giữ nguyên các diễn biến, đổi cách chấm, rồi xem thứ tự các nước có đổi không.
  - Ở `L01-6-03`, X chuyển từ π_w sang chơi đều sau nước đầu. Trang ghi việc đổi nhưng không nói vì sao. Lý do là với π_w, nước 4 và nước 6 hòa nhau ở mã hóa (1,0,0). Chỗ này là tinh chỉnh.

### 1.4 Các công thức chính, đọc từng thành phần

- $\mathbb E[X\mid Y=y]$ (`L01-1-02`): trung bình các kết quả, mỗi kết quả nhân với xác suất của nó khi đã biết điều kiện. Chỗ vướng: trên cùng trang, $X$ vừa là "điểm cuối ván", vừa là người chơi X ("X chọn tại t"). Em phải tự tách hai nghĩa.
- $O_0,A_0,R_1,O_1,\dots$ (`L01-2-04`, `-05`): quan sát, hành động, phần thưởng; chỉ số của phần thưởng đi sau hành động một đơn vị. Chỗ vướng: "O 1" (O đánh ô 1) và $O_1$ (quan sát ở mốc 1) đứng trên hai trang liền nhau. Nhãn "(1)", "(2)" dưới hai bộ ba lại trùng kiểu đánh số với "(1)", "(2)" của số hạng ở `L01-3-05`.
- $G_t=R_{t+1}+\dots+R_T$, $G_t=R_{t+1}+G_{t+1}$, $\lvert G_t\rvert\le(T-t)R_{\max}\le LR_{\max}$ (`L01-3-05`…`-08`). Đọc trọn được: số hạng đầu là thưởng ngay sau, phần còn lại là lợi tức ở mốc kế; $T-t$ đếm số chuyển còn lại, $R_{\max}$ chặn từng số hạng. Dòng thay số 0+1, 1+0 và 1 ≤ 2·1 ≤ 5·1. Riêng nguồn của số 5 phải đoán, như đã nêu.
- $\pi(a\mid s)\ge0$, $\sum_a\pi(a\mid s)=1$, cùng dạng tất định (`L01-4-02`, `-04`): đọc trọn, có số ở q và ở p.
- $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ (`L01-4-06`, `-07`): ba nhãn số hạng, dòng thay số ½·1 + ½·0. Đọc trọn.
- $P_w+r_lP_l$ (`L01-6-03`, `-04`): xác suất thắng, xác suất thua, phần thưởng khi thua; mỗi số hạng của $P_w$, $P_l$ ứng với một nhánh trên cây. Đọc trọn.
- $\mathbb E[R_1+\dots+R_T]$ (`L01-6-01`): kỳ vọng, lợi tức, phần thưởng. Chỗ vướng: chữ $\mathbb E$ không có chỉ số π, nên trang không nói "làm lớn nhất" là chọn cái gì. Trong khi đó `L01-6-07` và `L01-7-02` viết $\mathbb E_\pi[G_0]$, em phải tự nhận ra hai cách viết là một.

---

## 2. Đối chiếu với nhận xét lần trước

| # | Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|---|
| 1 | `L01-6-06` làm rõ giới hạn biểu diễn | **Một phần** | Câu nối đã có điều kiện "Giữ trạng thái"; hàng 1 đổi thành "phạt lớn mấy vẫn đổi được", gần nghĩa nguồn. Hàng 3 "trộn chính sách đảo thứ tự" giữ nguyên. Hình vạch ngưỡng chưa làm. "Nhạy rủi ro" chưa có nghĩa trên trang. Đây vẫn là chỗ yếu nhất của bài. |
| 2 | `L01-6-07`, `-09` nối H3, H5, H7 với bằng chứng | **Một phần, khá** | Cột "vì" đã có cho H1, H3, H5, H7; H3 tách hai nhánh "thưởng trễ → gán công", "chỉ chấm nước chọn → thăm dò, khai thác"; H7 có "σ đổi dần", "mục tiêu khó, viết thành số". Đều tốt. Chưa làm: H2 vẫn "tính cách chơi", H5 chưa nói chỉnh để làm gì, hình nhỏ dùng lại hình cũ chưa có. |
| 3 | `L01-4-11` robot trượt, 9/10 | **Đã làm, tốt** | Có "robot trượt" trong bảng và dòng hiện dần "Đếm từ 10 lần: 9 lần tới ô 3". |
| 4 | `L01-3-03` phi ví dụ "không gắn chuyển" | **Đã làm, tốt** | "điểm cả ván, không gắn chuyển" khớp Định nghĩa 01.7. |
| 5 | `L01-7-02` thêm chính sách tiếp theo | **Đã làm** | "X theo π, mô hình đúng". Ô cột cuối "luật, σ của O" vẫn không phải công thức hay định nghĩa (xem 4.3). |
| 6 | `L01-3-08` nguồn của số 5 | **Một phần** | Đã thêm nhãn "ván từ p", "X đi tối đa 5". Chưa nói 5 là giới hạn của mọi ván, nên phép so với "ván từ p" dễ đọc thành "từ p còn 5 nước". |
| 7 | `L01-4-15` đổi câu hỏi hơn kém | **Chưa làm** | Câu (a) vẫn hỏi "tốt hơn hay kém hơn" trước câu (b). |
| 8 | `L01-5-01` câu nối bộ chấm | **Chưa làm** | Chỉ thêm "học từ người so sánh". Câu nối giữ nguyên, tác tử chưa có nhãn chức năng. |
| 9 | `L01-2-08` ba khối song song | **Chưa làm** | Nhãn giữ nguyên, tệp vẫn ghi "đã vẽ". |
| 10 | `L01-7-03` câu 3 cụ thể mức phạt | **Chưa làm** | Ở p′, phạt thua nhỏ (dưới 1/3) không đổi thứ tự bốn nước. Câu "có phù hợp?" vì vậy vẫn có hai cách hiểu: theo thứ tự ở p′, hoặc theo mục tiêu nói chung. |
| — | Tinh chỉnh `L01-4-09` nhánh X 4, O 6 | **Đã làm** | Có nhãn "O chặn 4–5–6". |
| — | Tinh chỉnh `L01-4-12` "X 4 hay 9" | **Đã làm** | |
| — | Tinh chỉnh `L01-5-02` "âm, không, dương" | **Một phần** | Có "dương → +1", "âm → −1"; thiếu "0 → 0"; ô DQN trong bảng vẫn chỉ "đổi điểm". |
| — | Tinh chỉnh `L01-2-05` nhãn thời gian dưới ngoặc | **Chưa làm** | Vẫn là "(1)", "(2)". |
| — | Tinh chỉnh `L01-6-03` câu nối lý do đổi thế cờ | **Chưa làm** | |
| — | `storyboard-chung.md` §1.1 câu chuyện | **Chưa làm** | Vẫn còn "phần thưởng một bước không phân biệt nước thua với nước thắng, còn lợi tức thì phân biệt được". Câu này đồng nhất lợi tức của một ván với chất lượng nước đi, trái với chính `L01-3-09`. |
| — | §1.3 tách "tính mẫu / kiểm / tự tính" | **Chưa làm** | `L01-4-04` vẫn ghi trong cột kiểm tra của M4. |
| — | §1.6 đồng bộ với mặt trang | **Chưa làm** | Hàng phần thưởng vẫn ghi "điểm cả ván ('mỗi chuyển một số')"; hàng mô hình chưa có "trượt". Kế hoạch chung giờ lệch với mặt trang. |

Tổng kết đối chiếu: ba sửa ưu tiên 1 về nội dung (`L01-3-03`, `L01-4-11`, `L01-7-02`) đã làm gọn và đúng. Hai sửa lớn nhất (`L01-6-06`, `L01-6-07`) mới làm một phần. Năm đề xuất ưu tiên 2 và cả ba mục đồng bộ kế hoạch gần như chưa động tới.

---

## 3. Mạch truyện của cả bài

**Thứ tự bảy mạch: nên giữ.** Thứ tự khớp GC-RL-22: bối cảnh → phần thưởng, lợi tức → chính sách, giá trị, mô hình → ứng dụng → giả thuyết, hệ quả → các phần → tổng kết. Trong mỗi cụm, trình tự định nghĩa → ví dụ, phi ví dụ → tính chất hay phân loại → liên hệ thực tế đúng GC-RL-23 ở cả tám khái niệm.

| Mạch | Câu hỏi đọc được từ trang mở | Đầu ra trên mặt trang | Nối sang mạch sau |
|---|---|---|---|
| 1 | Phải chọn trước khi biết O đáp: mô tả bài toán bằng gì? | Ba đặc điểm của quyết định tuần tự; cùng nước 4 có thể thắng hoặc thua (`-l4`) | Tốt: `L01-2-01` "X chọn nước, rồi mới thấy O trả lời" |
| 2 | X điều khiển phần nào, phản hồi cho biết gì? | Ranh giới, dãy tương tác, trạng thái khác quan sát, phần thưởng khác nhãn | Tốt: hai ván cùng $R_1=0$ → `L01-3-01` |
| 3 | Chấm từng chuyển và đánh giá cả lượt thế nào? | Lợi tức, truy hồi, cận; một ván chưa đủ để đánh giá nước 4 | Tốt nhất bài: `L01-3-09` → "Lợi tức biết sau ván; nước phải chọn trước" |
| 4 | Chọn, đánh giá, tính trước bằng gì? | Chính sách, giá trị, mô hình; mô hình sai dẫn tới chọn kém | **Yếu nhất**: câu mở `L01-5-01` nối về mạch 2 (quyền điều khiển), không về đầu ra của mạch 4 |
| 5 | Khung có mô tả được hệ thống thật? | Bốn thành phần của InstructGPT; người thiết kế chọn số, phép cắt làm mất thông tin | Tốt: "Mục tiêu bằng lời; tác tử nhận số" |
| 6 | Khi nào tối đa lợi tức kỳ vọng là đạt mục tiêu; còn hở gì? | Đổi mã hóa, đặt sai, gặp khó; bảy hệ quả → bảy phần | Đạt về nội dung |
| 7 | Trả lời câu hỏi trung tâm có điều kiện | Sơ đồ đủ, bốn dòng trả lời, bảng, câu hỏi | Khớp `L01-1-07` |

Hai chỗ nối cần lưu ý:

- **Mạch 4 → 5.** Theo `storyboard-chung.md` §2, câu nối có ý tách bộ chấm (thuộc môi trường) khỏi mô hình (thuộc tác tử). Mặt trang không nói ra điều đó. `L01-2-11` lại đã dùng "mô hình chấm" cho môi trường, nên đúng sau định nghĩa "mô hình thuộc tác tử" thì sinh viên dễ thấy mâu thuẫn.
- **Trong mạch 6.** `L01-6-07` → `-08` → `-09` đi vòng: hình hệ quả, rồi bandit, rồi lại hình hệ quả có thêm cột. Vòng này hợp lý vì `-08` đứng đúng trên nhánh H3, và `-09` giữ tọa độ hàng nên sinh viên nhận lại được hình. Không cần đổi.

---

## 4. Điểm trừ còn lại và đề xuất

Tất cả đề xuất dưới đây sửa trên trang có sẵn: không thêm trang, không thêm ví dụ tính tay. Nhãn hình mới đều ≤ 5 âm tiết.

### 4.1 Ưu tiên 1: chỗ sinh viên chưa tự kể lại được

**(a) `L01-6-06`: Hiểu trực quan, Cân bằng trực giác–chứng minh, Trực quan hóa.** Hàng "va chạm dưới ngưỡng" vẫn chưa có lý do, mà `L01-6-10` (b) lại đòi giải thích đúng hàng này.

Đề xuất: dùng `trace-stack` hai lớp thay nhau trong cùng vùng 420 px. Lớp "giữ hướng" là hình hiện có. Lớp "ngưỡng" là hình mới:
- Trục ngang "xác suất va chạm", có vạch đứng nét đứt "ngưỡng".
- Điểm A nằm trái vạch, nhãn "chậm, đạt". Điểm B nằm phải vạch, nhãn "nhanh, vượt". Dấu "A hơn B".
- Lớp hiện dần thêm điểm C ở sát 0, nhãn "an toàn". Hai điểm A′, B′ nằm giữa A–C và B–C, cả hai đều ở trái vạch. Dấu "B′ hơn A′".
- Một nhãn góc: "tổng thưởng: giữ thứ tự" (5 âm tiết).

Đối chiếu nguồn: đây đúng là lập luận về tiên đề độc lập trong ghi chú §6.3. Hình định tính, không thêm phép tính. Sửa chữ trong bảng, giữ trần 60:
- Hàng 1: "phạt lớn mấy vẫn đổi được" → "đủ nhanh bù được phạt". Cột cuối "đổi mục tiêu" → "mục tiêu nhiều tầng". Lý do: "đổi mục tiêu" dễ nhầm với hai mục tiêu ở `L01-6-04`.
- Hàng 2: "nhạy rủi ro" → "ghét lợi tức dao động". Ghi chú định nghĩa là "kỳ vọng trừ phạt theo phương sai".

**(b) `L01-6-07`: Từ lý thuyết đến bài toán con; Văn phong (khẩu ngữ thay thuật ngữ).**
- H2 "tính cách chơi" → "tính giá trị, không thử". Ghi chú H2 viết: "giá trị tính được bằng phép tính, không cần thử, như Ví dụ 01.9".
- H3 "học cách chơi" → "học từ kinh nghiệm".
- H5 "chỉnh trực tiếp chính sách" → "chỉnh π để tăng".

Sau khi sửa, ba hàng tách nhau rõ: H2 tính giá trị bằng mô hình, H3 học giá trị từ kinh nghiệm, H5 chỉnh chính sách theo chính con số mục tiêu. Nếu còn chỗ, cho ô "vì" của H2 một hình nhỏ thu từ cây ba nhánh ở `L01-4-09`; khi đó câu "như Ví dụ 01.9" của ghi chú hiện ra trên hình.

**(c) `L01-2-06`: vi phạm luật mật độ.** Bảng mục 4 ghi 5 công thức nội dòng, trần là 4. Câu tổng kết "Mọi trang ≤ 4 công thức nội dòng" vì vậy sai. Sửa dòng hiện dần thành "$S_t$ = (vị trí, rác ô 4, số lệnh đã dùng)": còn 3 công thức nội dòng, bớt khoảng 2 âm tiết.

**(d) `L01-1-02`: Liên kết ví dụ–toán.** Biến ngẫu nhiên $X$ ("điểm cuối ván") trùng tên người chơi X ngay trên cùng trang. Đổi thành $Z$: "$Z$: điểm cuối ván; $Y$: thế cờ hiện tại." Số đếm không đổi.

**(e) `L01-7-02`: Liên kết ví dụ–toán.**
- Hàng truy hồi ghi "không chiết khấu", nhưng chữ "chiết khấu" không xuất hiện ở đâu khác trên mặt trang. Bài đã bỏ chiết khấu theo GC-RL-22. Thay bằng "lượt kết thúc tại $T$".
- Hàng tất định: "chắc một hành động" → "một hành động ở mọi trạng thái". Đây là đúng bài học của `L01-4-04`.
- Hàng kỳ vọng sau một nước: cột cuối "luật, σ của O" → "trung bình theo xác suất".

### 4.2 Ưu tiên 2: chỗ phải đoán, lệch trình tự

**(f) `L01-2-05`, `L01-2-02`: Mạch dẫn dắt (lệch trình tự).** $T$ xuất hiện ở `L01-2-05` trước khi được định nghĩa ở `L01-3-04`. Sửa kết luận thành "X chọn hai lần: ván có hai chuyển". Thay "(1)", "(2)" dưới ngoặc bằng "$t=0$", "$t=1$", để sinh viên đọc ra $R_{t+1}$ đi sau $A_t$ và tránh trùng với nhãn số hạng ở `L01-3-05`.

**(g) `L01-3-08`: Liên kết ví dụ–toán.** Đổi nhãn ngoặc năm ô thành "mọi ván: X ≤ 5". Đặt cạnh đó một bàn chín ô rất nhỏ, năm ô đánh dấu X, nhãn "9 ô, X đi trước". Như vậy sinh viên thấy $L$ là giới hạn chung, còn $T=2$ là của ván từ p.

**(h) `L01-4-12`: luật "≤ 1 phần tử mới".** Trang có cả khái niệm lập kế hoạch lẫn ký hiệu mới $\hat\sigma$. Ký hiệu $\hat\sigma$ chỉ dùng ở trang này, nên bỏ: câu nối thành "Mô hình sai: O luôn đánh ô nhỏ nhất." Đặt câu nối lên trước dòng lập kế hoạch, đúng quy ước câu nối mở trang.

**(i) `L01-2-11`, `L01-5-01`: Mạch dẫn dắt (nối mạch 4 → 5).**
- `L01-2-11`: "mô hình chấm" → "bộ chấm".
- `L01-5-01`: câu nối → "Bộ chấm thuộc môi trường, không phải mô hình trong tác tử." (12 âm tiết; trang lên khoảng 24/30).
- Thêm nhãn "chọn câu trả lời" dưới "mô hình ngôn ngữ" ở `-l1`.

**(j) `L01-6-01`: Liên kết ví dụ–toán.** Viết $\mathbb E_{\pi}$ và đổi chú giải (1) thành "kỳ vọng dưới π". Phát biểu khi đó khớp với `L01-6-07` và `L01-7-02`, và nói rõ đại lượng được chọn để làm lớn nhất là chính sách.

**(k) `L01-2-08`: Trực quan hóa.** Đổi nhãn ba khối thành dạng song song "có nhãn → đoán đầu ra", "không nhãn → tìm cấu trúc", "có thưởng → chọn hành động", như đề xuất trước. Chỉ phải sửa nhãn trong tệp.

### 4.3 Ưu tiên 3: tinh chỉnh

- **`L01-4-15`.** Đổi thứ tự hai câu: câu "một nước tốt bị đánh giá thấp…" lên trước, câu "tốt hơn hay kém hơn" sau. Giữ đúng đề 01.14, nhưng sinh viên đi từ nguyên nhân tới kết luận.
- **`L01-7-03` câu 3.** "Ở p′, mục tiêu chỉ là thắng nhiều nhất. Phạt thua ngang thưởng thắng có giữ đúng nước?" Câu này có một kết luận xác định và không dùng số.
- **`L01-6-03`.** Dòng "Sau nước đầu, X và O chọn đều." → "Sau nước đầu, X theo $\pi_u$, O chọn đều." Dùng lại tên chính sách đã học, công thức nội dòng lên 3.
- **`L01-5-02`.** Thêm "0 → 0" vào khối cắt thưởng.
- **`storyboard-chung.md`.**
  - §1.1: thay câu "lợi tức phân biệt được nước thắng" bằng ý "hai ván cùng thưởng đầu khác lợi tức; cùng một nước cho nhiều lợi tức, nên đánh giá trước khi chơi phải xét các diễn biến".
  - §1.3: tách cột "tính mẫu / kiểm khái niệm / tự tính".
  - §1.6: đồng bộ "không gắn chuyển" và "robot trượt" với mặt trang.

---

## 5. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo chỉ sửa được bằng cách trái luật cố định. Còn một câu hỏi về ký hiệu, không tính điểm:

- Theo ghi chú, $O_t$ là quan sát, còn "O" là người chơi. Ở `L01-2-04`/`-05`, "O 1" (O đánh ô 1) và $O_1$ đứng sát nhau. Tác giả có muốn đổi cách ghi nước của O trên hình, ví dụ vẽ quân O trong ô 1 thay cho chữ "O 1", hoặc thêm một dòng "**Lưu ý:** $O_t$: quan sát; O: người chơi" ở `L01-2-06` hay không?

---

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9: mục đích từng mạch và lý do chuyển mạch kể lại được từ mặt trang; còn phải đoán chỗ H2, H3, H5 khác nhau ở `L01-6-07` và ý nối bộ chấm với mô hình ở `L01-5-01`. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9: bảy khái niệm kể lại trọn định nghĩa, ví dụ, phi ví dụ (đã sửa `L01-3-03`, `L01-4-11`); hai hàng của `L01-6-06` ("ngưỡng", "nhạy rủi ro") vẫn không rút ra được từ trang chiếu. |
| Mạch dẫn dắt | 8,5 | Mốc 8–9: thứ tự bảy mạch và trình tự cụm đúng GC-RL-23; còn lệch trình tự nhỏ ($T$ ở `L01-2-05`) và chỗ nối mạch 4 → 5 thiếu lý do. |
| Trực quan hóa | 8,5 | Mốc 8–9: hình mang lập luận ở hầu hết các trang; quan hệ "trộn đảo thứ tự" ở `L01-6-06` và ba nhãn không song song ở `L01-2-08` vẫn chỉ có chữ. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8–9: mọi công thức chính có nhãn số hạng và dòng thay số; còn $X$ trùng tên ở `L01-1-02`, $\mathbb E$ thiếu π ở `L01-6-01`, "chiết khấu" chưa có nghĩa ở `L01-7-02`, và nguồn của số 5 ở `L01-3-08`. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: truy hồi, cận, kỳ vọng và mô hình sai có trực giác kèm dòng lý do; kết quả "giả thuyết gặp khó" ở `L01-6-06` vẫn thiếu ý tưởng lý do cho hàng ràng buộc ngưỡng. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8–9: cột "vì" và nhánh H3 nối hệ quả với bài toán con, bandit làm rõ nhu cầu thăm dò; H2 và H5 ở `L01-6-07` còn nhãn chưa nói được bài toán con khác H3 ở đâu. |
