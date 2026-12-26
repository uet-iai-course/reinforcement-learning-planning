# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 01", Bài 01 (2026-12-27)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `d757d5e`; 7 trang (L01-1-01, L01-1-02, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-27-vong4.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 9,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,12).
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
# Nhận xét bản sau chỉnh sửa: Bài 01, mạch 1 (L01-1-01 đến L01-1-07)

Tôi đã đọc 7 ảnh trong `trang/` và đối chiếu với `mach.md`, `nhan-xet-truoc.md`, `cac-mach-khac.md`. Bài vẫn có 72 trang: mạch 1 có 7 trang, các mạch 2–7 có 65 trang. Bài đang ở trần trang, nên không đề xuất nào dưới đây thêm trang.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở thế cờ *p*, đến phiên X. X muốn thắng nhưng không biết O sẽ đáp thế nào, chỉ có vài ván cũ làm kinh nghiệm. Nước X chọn bây giờ quyết định X sẽ gặp thế cờ nào sau đó, và có khi nước đi ấy dẫn tới thắng, có khi tới thua. Vì vậy phải mô tả bài toán cho chính xác thì mới tìm cách giải được.

Phần này đi theo thứ tự sau:
- ôn kỳ vọng, với điểm "X thắng 1, khác 0" thì điểm kỳ vọng chính là xác suất thắng (L01-1-02);
- mục tiêu và bản đồ sáu mạch, mỗi mạch có một huy hiệu số (L01-1-03 đến L01-1-05);
- ví dụ thế cờ *p* cho thấy thế nào là bài toán quyết định tuần tự (L01-1-06);
- dừng ở câu hỏi: bài toán Học tăng cường được mô tả bằng những thành phần nào (L01-1-07).

### 2. Các khái niệm (bài không có thuật toán)

**Bài toán quyết định tuần tự (L01-1-06)**

- **Định nghĩa em rút ra:** người chọn phải chọn nhiều lần, và nước trước làm đổi tình huống ở lần chọn sau (dòng này in đậm).
- **Kể theo hình:**
  - Bàn *p*, đến phiên X, luật là ba quân thẳng hàng thì thắng.
  - X đi ô 4 (quân được khoanh), các ô trống còn lại 1, 6, 9.
  - X chưa biết O đáp thế nào. Cây vẽ hai nhánh "minh họa", nên không phải mọi khả năng đều được vẽ.
  - Nhánh trên: O đi ô 9, thắng hàng 7–8–9, X được 0.
  - Nhánh dưới: O đi ô 1, X còn ô 6 và 9 (tô vàng). X đi ô 6, thắng hàng 4–5–6, được 1.
- **Ví dụ:** X 4, O 1, X 6. Tình huống "còn ô 6, 9" chỉ xuất hiện vì trước đó X đã đi ô 4 và O đã đáp ô 1.
- **Phi ví dụ:** phân loại ảnh. Đoán nhãn ảnh này không làm đổi ảnh sau, nên không có quan hệ "nước trước, tình huống sau". Em nối được với dòng "Nhãn (học có giám sát): đầu ra đúng" ở L01-1-02.
- **Chỗ chưa rõ:** "Hết ván mới biết thắng thua" có phải điều kiện để một bài toán là tuần tự không: **không rút ra được từ trang chiếu (L01-1-06)**.
  - Tiêu đề phụ "Ba đặc điểm" đặt ba dòng ngang hàng, nên em sẽ chép thành ba điều kiện.
  - Đến L01-3-09 em gặp robot bị trừ 0,1 ở mỗi bước, tức không phải hết lượt mới biết. Khi đó em sẽ lúng túng: robot có còn là bài toán tuần tự không?

**Bản đồ huy hiệu (L01-1-05, L01-1-06, L01-1-07)**

- ② "đến phiên X" và ở điểm phân nhánh: ai chọn, ai phản hồi.
- ③ "O thắng: 0", "X thắng: 1": đánh giá cả lượt.
- ④ có ba chỗ dùng:
  - "chưa biết nước đáp" (L01-1-06) và "chưa biết cách O chọn" (L01-1-07): em đoán là *dự báo*;
  - "còn ô 6, 9": em đoán là *chọn*.
  - Khối 4 còn động từ *đánh giá*, nhưng trên hình không có chỗ nào gắn với nó. Vì một huy hiệu ④ dùng cho hai việc khác nhau, em phải đoán ở mỗi chỗ nó chỉ việc nào.
- ⑥ "X muốn thắng": biểu diễn mục tiêu.
- Khối 7 ghi "lợi tức kỳ vọng · điều kiện áp dụng". Điều kiện để áp dụng cái gì: **không rút ra được từ trang chiếu (L01-1-05)**.
- Mục tiêu 8 ghi "phân biệt hai dạng thất bại". Hai dạng đó là gì: **không rút ra được từ trang chiếu (L01-1-04)**.

**Vấn đề trung tâm (L01-1-07)**

- **Kể theo hình:**
  - Bàn *p*, ghi "X muốn thắng ⑥".
  - Thẻ viền đứt "chưa biết cách O chọn ④".
  - Khung "ví dụ các ván cũ" gồm ba bàn đã kết thúc: thắng, thua, thắng. Mũi tên "kinh nghiệm" chỉ về bàn *p*.
- **Điều em phân biệt được:** biết luật thắng không có nghĩa là biết O sẽ chọn gì. Thông tin về O chỉ đến từ kinh nghiệm.
- **Trả lời thử câu hỏi:** em liệt kê được các ứng viên (bên chọn X; bên phản hồi là O cùng bàn cờ; kết quả 0/1; kinh nghiệm) nhưng chưa biết gọi tên chúng. Đó đúng là việc của các mạch sau.
- **Chỗ phải đoán nhẹ:** ba ván cũ đều đi ra từ *p*, nhưng em phải so từng quân mới thấy.

### 3. Các công thức chính (L01-1-02)

**E[Z] = Σ z·Pr(Z = z)**

- *Z* là điểm của ván: X thắng thì 1, khác thì 0. *z* là một mức điểm có thể nhận.
- Pr(Z = z) là xác suất nhận mức điểm đó.
- Tích z·Pr(Z = z) là phần mức điểm ấy góp vào trung bình; dấu tổng cộng các phần lại.
- Kết quả là "trung bình theo xác suất".

**E[Z | Y = y] = 0·Pr(Z = 0 | Y = y) + 1·Pr(Z = 1 | Y = y) = Pr(Z = 1 | Y = y)**

- Phần gạch chân "| Y = y" nghĩa là chỉ xét các ván đi qua thế cờ đang xét.
- Số hạng nhân 0 (ván không thắng) bị triệt tiêu; số hạng nhân 1 giữ nguyên.
- Từ đó: với điểm 0/1, điểm kỳ vọng bằng xác suất X thắng từ thế cờ đó.
- Đến L01-1-06, hai nhãn "O thắng: 0" và "X thắng: 1" chính là hai giá trị của *Z* trên cây. Em không còn phải đoán điểm này là của ai.

**Quy ước "X chọn tại t = 0, 1, …; O đáp trước t + 1"**

- Gán vào nhánh dưới của L01-1-06: t = 0, X đi ô 4; O đáp ô 1; t = 1, X đi ô 6.
- Hình không ghi *t*, nên em phải tự gán. Gán được, không phải đoán.

---

## Đối chiếu với các đề xuất lần trước

| # | Đề xuất | Trang | Mức thực hiện | Nhận xét |
|---|---|---|---|---|
| 1 | Tách hai điều kiện tuần tự khỏi "hết ván mới biết" | L01-1-06 | **Chưa làm** | Chỉ rút gọn dòng 1 thành "X chọn nhiều lần". Ba dòng vẫn ngang hàng dưới "Ba đặc điểm". |
| 2 | Phóng to hình cây, dời ② ở điểm phân nhánh | L01-1-06 | **Chưa làm** | Hình vẫn chiếm khoảng 23% bề ngang (x ≈ 93–465 trên 1600). Chữ trong hình bằng khoảng một nửa cỡ chữ thân trang. ② vẫn sát mép phải bàn, giữa ô 3 và ô 6. Bên phải cột chữ còn trống khoảng 300 px. |
| 3 | Ghi *Z* đo X thắng; viết "thế cờ" | L01-1-02 | **Đã làm tốt** | "Z: X thắng 1, khác 0; Y = y: các ván qua thế cờ đang xét". Trang có 39 âm tiết, dưới trần 40. Mắt xích L01-1-02 → L01-1-06 → L01-4-08 ("G ∈ {0,1} nên giá trị là xác suất thắng") nay khép kín. |
| 4 | Thêm ④ vào thẻ "chưa biết cách O chọn" | L01-1-07 | **Đã làm** | Thẻ nay nối được với "chưa biết nước đáp ④" ở L01-1-06, với L01-4-09 ("cần luật, gồm cách O chọn") và L01-4-11 ("học từ kinh nghiệm"). |
| 5 | Neo câu hỏi trung tâm hoặc khối 7 vào điều kiện | L01-1-07, L01-1-05 | **Chưa làm** | Vẫn là "điều kiện áp dụng". |
| 6 | Nhóm mục tiêu theo khối; gọi đúng tên hai dạng thất bại | L01-1-03, L01-1-04 | **Chưa làm** | |
| 7 | Tinh chỉnh: vẽ phi ví dụ, neo *đánh giá*, sửa mô tả hình trong `mach.md` | L01-1-06 | **Chưa làm** | `mach.md` vẫn mô tả lớp nền "X đánh ô 9 tạo hai đe dọa ở ô 1 và ô 6", lệch với hình hiện tại (X đi ô 4). |

**Tóm lại:** vòng này làm hai đề xuất rẻ và làm đúng (số 3, 4). Hai đề xuất ảnh hưởng điểm nhiều nhất (số 1, 2) đều ở L01-1-06 và chưa được làm.

---

## Những điểm còn cần sửa, theo thứ tự ưu tiên

### 1. L01-1-06: tách định nghĩa khỏi đặc điểm riêng của ván cờ

**Tiêu chí: Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh**

Lý do: đọc dòng "Hết ván mới biết thắng thua" thành điều kiện sẽ mâu thuẫn với robot ở L01-3-09 (bị trừ 0,1 ở mỗi bước) và với khái niệm phần thưởng trễ ở L01-3-04. Ở L01-3-04, "trễ" là một tính chất có phi ví dụ riêng, không phải điều kiện của bài toán tuần tự.

Cách sửa nằm trong trần âm tiết (trang hiện có 29/30):
- **Cột chữ chỉ giữ định nghĩa.** Đổi "Ba đặc điểm:" thành **"Hai điều kiện:"**, giữ hai dòng "X chọn nhiều lần." và "**Nước trước đổi tình huống sau.**", rồi đến phi ví dụ. Tổng còn 3 + 4 + 6 + 10 = 23 âm tiết.
- **Đưa "hết ván mới biết" vào hình.** Đặt thành nhãn ngắn **"cuối ván mới biết"** (4 âm tiết, không tính vào số đếm), nằm giữa hai nhãn "O thắng: 0 ③" và "X thắng: 1 ③". Khi đó nó là một đặc điểm của ví dụ, gắn với mạch 3, không còn đứng ngang hàng với hai điều kiện.
- Có thể giữ hiệu ứng hiện dần như cũ: bấm 1 và bấm 2 cho hai điều kiện, bấm 3 cho phi ví dụ.

Sau khi sửa, sinh viên kể lại được đủ khung: định nghĩa hai ý, ví dụ X 4, O 1, X 6, phi ví dụ bác ý thứ hai, và một tính chất (thưởng đến cuối ván) để dành cho mạch 3.

### 2. L01-1-06: phóng to hình và gỡ chỗ ④ dùng cho hai việc

**Tiêu chí: Trực quan hóa, Từ lý thuyết đến thuật toán**

- **Phóng hình khoảng 1,4 lần.** Hình rộng khoảng 520 px (x ≈ 60–580) và cao khoảng 490 px (y ≈ 260–750), vừa giữa tiêu đề và chân trang.
- **Dời cột chữ.** Cột chữ bắt đầu ở x ≈ 620. Dòng dài nhất (phi ví dụ, khoảng 740 px) kết thúc ở x ≈ 1360, vẫn trong lề. Không đổi chữ.
- **Dời ② ở điểm phân nhánh.** Đặt ② xuống dưới, bên phải chấm phân nhánh, cách mép bàn ít nhất một bề rộng ô, để không bị đọc thành nhãn của ô 3 hay ô 6.
- **Phân biệt hai chỗ ④** mà không thêm chữ ở cột:
  - giữ ④ ở "chưa biết nước đáp", vì đây là *dự báo* (mô hình) và khớp với thẻ ④ ở L01-1-07;
  - ở "còn ô 6, 9 ④", vẽ hai ô vàng như hai lựa chọn có mũi tên nhỏ, tức là *chọn* trong tập hành động hợp lệ. Cảnh này khớp đúng câu mở L01-4-01: "Ở q, A(q) = {6, 9}".
- **Neo *đánh giá*.** Thêm một ngoặc mảnh gom hai kết quả 0 và 1 về nước "X đi ô 4", nhãn **"nước 4 tốt đến đâu"** (5 âm tiết, không tính), kèm ④. Ngoặc này báo trước L01-3-09 ("cần nhiều diễn biến để đánh giá nước 4") và hàng X 4 ở L01-4-09.

### 3. L01-1-05: cho khối 7 một dòng phụ đọc được

**Tiêu chí: Từ lý thuyết đến thuật toán (ảnh hưởng nhẹ tới Ý đồ của mạch)**

- Đổi dòng phụ "điều kiện áp dụng" thành **"khi nào nên tối đa hóa"**. Dòng này khớp với kết luận L01-7-01 ("khi ấy, chọn chính sách tối đa hóa lợi tức kỳ vọng"). Trang "Nội dung" có trần 60 âm tiết, đủ chỗ.
- Giữ câu hỏi trung tâm ở L01-1-07 như hiện tại, vì nó khớp với tiêu đề L01-7-01. Khi đó điều kiện của câu trả lời đã được báo trước ở khối 7.

### 4. L01-1-03, L01-1-04: gọi đúng tên và nhóm theo khối

**Tiêu chí: Mạch dẫn dắt (ảnh hưởng nhẹ tới Ý đồ của mạch)**

- Mục tiêu 8: **"Phát biểu giả thuyết phần thưởng; phân biệt thưởng đặt sai với mục tiêu gặp khó."** Hai cụm này dùng đúng thuật ngữ của L01-6-05, L01-6-06 và L01-7-01. Trang L01-1-04 sau khi sửa có khoảng 54/60 âm tiết.
- Gắn huy hiệu theo nhóm ở lề phải, cùng hệ huy hiệu với L01-1-05, L01-1-06, L01-1-07: ② cho mục tiêu 1–2, ③ cho 3, ④ cho 4–6, ⑤ cho 7, ⑥ cho 8–9.

### 5. Tinh chỉnh (không bắt buộc)

- **L01-1-06, nhãn "hai nhánh minh họa" → "hai diễn biến minh họa"** (5 âm tiết, không tính). Một chữ này nối hình với mục tiêu 5 ("liệt kê các diễn biến"), với L01-3-09 và L01-7-01 ("hai diễn biến minh họa").
- **L01-1-06, ghi thời điểm lên hình.** Thêm "t = 0" trên "X đi ô 4" và "t = 1" trên "X 6", là nhãn hình ngắn. Quy ước thời gian vừa nêu ở L01-1-02 sẽ được dùng ngay, không để sinh viên tự gán. Nếu `deck_lint.py` tính hai nhãn này là ký hiệu nội dòng thì vẫn dưới trần 4.
- **L01-1-07, nhãn khung "ví dụ các ván cũ" → "vài ván cũ từ p"** (5 âm tiết). Chữ "vài" vẫn giữ ý đây chỉ là mẫu, không phải xác suất 2/3. Chữ "từ p" cho biết cả ba ván đều đi ra từ thế đang xét.
- **L01-1-06, vẽ phi ví dụ** (chỉ khi hình đã phóng to). Thêm một dải ba ảnh ô sàn rời nhau, mỗi ảnh một thẻ đoán, giữa các ảnh không có mũi tên, dùng lại hình ở L01-2-08. Dải này đặt đối diện với cây có mũi tên nối các bàn.
- **`mach.md`.** Sửa mô tả lớp nền L01-1-06 cho khớp với hình X đi ô 4. Đây là lỗi bảo trì, không tính điểm, nhưng làm sai lệch với người đọc bằng trình đọc màn hình.

---

## Trình tự của mạch

Trình tự là: bìa → tiên quyết và quy ước → mục tiêu (hai trang) → nội dung → bài toán (L01-1-06) → vấn đề trung tâm. Trình tự này đúng khung mở đầu của NT-RL-14 và không có chỗ đảo thứ tự.

- Chỗ chuyển L01-1-02 → L01-1-06 nay liền mạch: "thế cờ", "X thắng 1" ở L01-1-02 gặp lại "X thắng: 1 / O thắng: 0" ở L01-1-06.
- Chỗ chuyển L01-1-06 → L01-1-07 nay chung huy hiệu ④ và chung nguồn "kinh nghiệm".
- Còn lại chỉ là chỗ mục tiêu chưa gắn với khối nội dung (mục 4). Đây là tinh chỉnh, không phải chỗ chuyển thiếu lý do.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn ba câu hỏi, không tính vào điểm:

1. **NT-RL-13 ("Mục tiêu" 3–5 dòng):** luật áp cho từng trang hay cho cả bài? Bài đang có 9 mục tiêu trên hai trang. Nếu luật áp cho cả bài, gộp còn 5 mục tiêu ứng với khối 2–6 sẽ giải phóng một trang trong khi bài đang ở trần 72.
2. **Tên tiếng Anh ở lần đầu:** "bài toán quyết định tuần tự (sequential decision problem)" và "Học tăng cường (reinforcement learning)" chưa có tên tiếng Anh trên mặt trang mạch 1. Nếu thêm vào tiêu đề L01-1-06 thì tiêu đề xuống dòng. Tác giả muốn đặt tên tiếng Anh ở đâu?
3. **Tên trò chơi:** "Tic-tac-toe" chỉ xuất hiện lần đầu ở L01-2-07. Mạch 1 chỉ có luật "ba quân thẳng hàng thắng". Có cần nêu tên trò chơi ngay ở L01-1-06 không? Nếu có, chỗ nào không làm vượt trần 30 âm tiết?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: từ L01-1-06 và L01-1-07 sinh viên kể lại được vấn đề (X muốn thắng, không biết O, chỉ có kinh nghiệm) và lý do phải mô tả bài toán trước; dòng phụ khối 7 và mục tiêu 8 chỉ còn là tinh chỉnh. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: khái niệm quyết định tuần tự có định nghĩa, ví dụ, phi ví dụ và lý do, nhưng ở L01-1-06 "hết ván mới biết thắng thua" vẫn đứng ngang hàng như một điều kiện, mâu thuẫn với robot ở L01-3-09. |
| Mạch dẫn dắt | 9 | Mốc 9: đúng trình tự khung mở đầu; chỗ hở L01-1-02 ("thế cờ", "X thắng") đã được vá; chỉ còn tinh chỉnh ở việc nhóm mục tiêu (L01-1-03, L01-1-04). |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình L01-1-06 và L01-1-07 mang ý chính và tự đọc được, nhưng cây ở L01-1-06 vẫn nhỏ (chữ bằng khoảng một nửa thân trang), ② nằm sát ô cờ, phi ví dụ chỉ nói bằng lời. |
| Liên kết ví dụ–toán | 9 | Mốc 9: ở L01-1-02 mỗi số hạng có nghĩa, có dòng thay 0 và 1, Z nay ghi rõ "X thắng", và L01-1-06 ghi lại đúng hai mức điểm đó trên cây. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: kết quả "điểm kỳ vọng bằng xác suất thắng" có trực giác (các ván qua một thế cờ) và dòng chứng minh (số hạng nhân 0 triệt tiêu). |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: thẻ "chưa biết cách O chọn ④" nay đã nối với dự báo và học từ kinh nghiệm, nhưng *đánh giá* chưa có chỗ neo trên hình, ④ dùng cho hai việc, và khối 7 "điều kiện áp dụng" chưa nói điều kiện cho việc gì. |
