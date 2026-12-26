# Nhận xét của Claude CLI (thay Codex): mạch 5 "Ứng dụng của Học tăng cường", Bài 01 (2026-12-27)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `ea55c5a` cộng thay đổi chưa commit; 4 trang (L01-5-00, L01-5-01, L01-5-02, L01-5-03).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach5-2026-12-27-vong3.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Ứng dụng của Học tăng cường" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/5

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
Ảnh đính kèm là 4 trang của phần này, đúng thứ tự trình chiếu (L01-5-00, L01-5-01, L01-5-02, L01-5-03), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét sau chỉnh sửa: Mạch 5 "Ứng dụng của Học tăng cường" (L01-5-00 đến L01-5-03)

Tôi đọc bốn ảnh trong `trang/` trước, rồi đối chiếu với `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Mạng không được truy cập.

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Em đã có khung tác tử, môi trường, hành động, phần thưởng trên Tic-tac-toe. Mạch này cho em thử khung ấy trên các hệ thống thật. Nó cũng cho thấy phần thưởng là thứ người thiết kế phải chọn, và chọn cách đổi kết quả thành số có thể đảo thứ tự đánh giá. Phần này đi từ InstructGPT (điền bốn thành phần, bộ chấm học từ so sánh), qua bảng năm hệ thống xếp theo nguồn thưởng, tới phép cắt thưởng của DQN làm đảo thứ tự hai lượt, rồi kết thúc bằng bài tự phân tích trò chơi Atari.

Về "vì sao cần quan tâm": em rút ra được từ L01-5-02 rằng cách đổi kết quả thành số có hệ quả. Còn hệ quả ấy xấu so với cái gì thì em phải tự nối (xem 1.2d).

### 1.2. Các khái niệm, mỗi khái niệm có định nghĩa, ví dụ, phi ví dụ

**a. Mô tả một ứng dụng bằng bốn thành phần (L01-5-01)**

- *Ý tưởng:* điền vào bốn ô cố định: ai chọn (1), ai phản hồi (2), chọn cái gì (3), nhận đánh giá gì (4).
- *Kể từng bước:* môi trường đưa câu lệnh cho mô hình ngôn ngữ. Mô hình chọn một câu trả lời. Bộ chấm đọc câu lệnh và câu trả lời, trả lại điểm. Lượt kết thúc.
- *Ví dụ:* tác tử là mô hình ngôn ngữ. Môi trường gồm câu lệnh và bộ chấm đã học. Hành động là câu trả lời A₀. Phần thưởng là điểm chấm R₁.
- *Phi ví dụ:* câu trả lời mẫu là nhãn vì nó chỉ ra cách trả lời, không đánh giá câu trả lời mô hình đã chọn. Phi ví dụ này khớp với L01-2-09.
- *Khác Tic-tac-toe ở đâu:* chỉ một lần chọn, phản hồi đến ngay, nên lượt dài một chuyển.
- *Chỗ phải đoán:* hai mũi tên hành động và phần thưởng có tên tổng quát kèm tên cụ thể, còn mũi tên câu lệnh chỉ ghi "câu lệnh, O₀", không ghi "quan sát". Em đoán quan sát là tín hiệu nhưng không phải "thành phần" thứ năm. Đây là chỗ nhỏ, nhưng đọc từ trang thì em không chắc được.

**b. Phần thưởng học từ sở thích con người (L01-5-01)**

- *Ý tưởng:* người dễ so sánh hai câu trả lời hơn là tự viết quy tắc chấm, nên cho bộ chấm học từ các lần so sánh.
- *Hai giai đoạn:* trước hết, người chọn b thay vì a và bộ chấm học để cho điểm b cao hơn điểm a. Sau đó bộ chấm được giữ cố định và nằm trong môi trường. Mô hình ngôn ngữ chỉ nhận điểm từ nó.
- *Đã rút ra được (mới so với vòng trước):* bộ chấm nhận cả câu lệnh, nhờ mũi tên xanh lục ngắn từ ô "câu lệnh" xuống "bộ chấm đã học".
- *Khác TD-Gammon:* ở TD-Gammon, luật thắng thua cho sẵn cách đánh giá. Ở đây cách đánh giá phải học.
- *Chỗ khó đọc:* trên ảnh cuối, cụm "học từ so sánh", hai thẻ a, b và dòng "điểm b > điểm a" nhạt gần như trắng. Xem lại bằng PDF thì em dễ bỏ sót chính phần giải thích bộ chấm từ đâu ra. Hai câu a và b có trả lời cùng một câu lệnh không: **không rút ra được từ trang chiếu (L01-5-01)**.

**c. Nguồn và cách mã hóa phần thưởng (L01-5-02)**

- *Ý tưởng:* người thiết kế chọn nguồn thông tin, rồi chọn cách đổi thông tin đó thành số.
- *Ví dụ:* có bốn nguồn: kết quả ván (TD-Gammon, AlphaGo), thay đổi điểm (DQN), hành vi người dùng (quảng cáo), sở thích con người (InstructGPT). Ô "kết quả" gộp hai hàng cho em thấy cùng một nguồn có thể mã hóa theo hai cách: 1/0 và 1/−1.
- *Phi ví dụ:* trang này không có. Em dùng lại phi ví dụ ở L01-5-01: câu trả lời mẫu là nhãn, không phải nguồn thưởng.
- Hai cách mã hóa 1/0 và 1/−1 có làm khác lựa chọn không thì không rút ra được ở đây. Điều này chấp nhận được vì mạch 6 xử lý.

**d. Cắt phần thưởng (L01-5-02)**

- *Ý tưởng:* đưa mọi mức thay đổi điểm về cùng một thang ("cùng thang mọi trò") để học trên nhiều trò.
- *Kể từng bước:* ghi từng lần đổi điểm. Mỗi lần dương thành +1, bằng 0 giữ 0, âm thành −1. Cộng lại trong lượt thành lợi tức khi học. So với tổng điểm khi đánh giá.
- *Ví dụ:* lượt A có một lần +200, lượt B có ba lần +10. Theo điểm thì A hơn (vòng vàng ở 200). Sau cắt thì B hơn (vòng vàng ở G = 3). Hai vòng nằm ở hai hàng khác nhau nên em thấy ngay thứ tự bị đảo.
- *Phi ví dụ (em tự dựng được):* dùng thẳng +200 làm thưởng khi học thì chưa phải phép cắt.
- *Vì sao quan trọng:* lời giải nói hai lượt chưa đủ, xếp chính sách phải xét lợi tức kỳ vọng. Nhưng lợi tức kỳ vọng tính bằng thưởng đã cắt hay bằng điểm, và phải kiểm điều gì với nó: **không rút ra được từ trang chiếu (L01-5-02)**. Em đoán ý là "phải kiểm xem thưởng đã cắt có xếp chính sách giống điểm khi đánh giá không", nhưng trang không nói vế so sánh.
- *Nối bảng với hình:* hình nói về hàng DQN, nhưng trên trang không có dấu nào nối hàng ấy với hình. Em tự ghép nhờ chữ "thưởng đã cắt".

**e. Ghép ảnh, phi mô hình, thăm dò (L01-5-03, bài tập)**

- *Ghép ảnh:* một khung t cho em biết bóng ở đâu, không cho biết bóng đi hướng nào. Bốn khung t−3 đến t cho thấy bóng đi lên và sang phải. Quan sát một khung thiếu vận tốc so với trạng thái, giống L01-2-07 ("lịch sử có thể giúp").
- *Phi mô hình:* em trả lời ngay từ dòng "DQN không mô phỏng trước". Em không phải suy nghĩ, và cũng không phải đối mặt với chỗ dễ nhầm là đã có trình giả lập.
- *Thăm dò:* nếu luôn chọn lệnh đang được ước lượng cao nhất thì có thể không bao giờ biết lệnh khác tốt hơn, giống L01-4-15.
- *Bốn thành phần:* tác tử là chương trình DQN, môi trường là trò chơi trong trình giả lập, phần thưởng khi học là thay đổi điểm đã cắt. Hành động cụ thể (đẩy thanh đỡ sang trái, sang phải?): **không rút ra được từ trang chiếu (L01-5-03)**, vì hình không chỉ vật nào được điều khiển.

### 1.3. Công thức và quan hệ định lượng

**L01-5-01: G₁ = 0, G₀ = R₁ + G₁ = R₁**
- R₁ (màu gạch): điểm bộ chấm trả sau câu trả lời A₀, là phần thưởng duy nhất của lượt.
- G₁ = 0: sau mốc kết thúc (biển dừng) không còn thưởng, đúng như L01-3-06.
- G₀: lợi tức từ đầu lượt, theo hệ thức truy hồi ở L01-3-07, bằng thưởng ngay sau cộng phần còn lại. Phần còn lại bằng 0 nên lợi tức đúng bằng điểm chấm.
- Mốc thứ hai trên trục không ghi số "1". Em suy ra từ chỉ số của G₁. Đây là chỗ đoán nhỏ.

**L01-5-02: phép cắt và G**
- Quy tắc: dương → +1, 0 → 0, âm → −1.
- Lượt A: 200 thành một ô +1, G = 1. Lượt B: 10 + 10 + 10 = 30 thành +1 +1 +1, G = 3.
- G ở đây là G₀ (lợi tức từ đầu lượt). Trang ghi "G" không chỉ số, khác L01-5-01 ngay trước đó. Em vẫn hiểu được.

**L01-5-03: t−3, t−2, t−1, t** là ba mốc trước và mốc hiện tại. Thứ tự thời gian cho em suy ra hướng chuyển động.

---

## 2. Đối chiếu các đề xuất của lần nhận xét trước

| Trang | Đề xuất vòng trước | Trạng thái | Đánh giá |
|---|---|---|---|
| L01-5-02 | Thay lời giải bằng "Không. Xếp chính sách cần xét lợi tức kỳ vọng." | **Đã làm** | Đúng hướng: sinh viên không còn dừng ở việc so hai con số. Nhưng câu vẫn thiếu vế so sánh (kỳ vọng của thưởng nào, so với gì), xem 3.1. |
| L01-5-02 | Hai vòng khoanh riêng ở 200 và G = 3, bỏ khung chung | **Đã làm tốt** | Hình tự nói "đảo thứ tự" mà không cần đọc lời giải. Đây là cải thiện trực quan lớn nhất của vòng này. |
| L01-5-02 | "điểm cắt" thành "thưởng đã cắt", nguồn "thay đổi điểm" | **Đã làm** | Hết nghĩa "ngưỡng điểm". |
| L01-5-02 | Nhãn cột "điểm khi đánh giá" đối xứng với "lợi tức khi học" | **Đã làm** | Cặp nhãn khớp với "DQN khi đánh giá" ở L01-3-09. |
| L01-5-02 | Kết quả hiện sau câu hỏi | **Có vẻ đã đúng** | Theo cách đánh dấu trong `mach.md`, lớp kết quả hiện ở lượt bấm 2, sau khi câu hỏi đã có trên trang. Không trừ điểm. |
| L01-5-02 | Phóng to hình | **Chưa làm** | Hình vẫn chiếm khoảng 580 px chiều ngang ở góc dưới trái, chữ trong hình nhỏ hơn nhiều so với chữ thân trang. "+1" của dòng "dương → +1" chạm viền khối. |
| L01-5-02 | Làm nổi hàng InstructGPT rồi chuyển sang DQN | **Chưa làm** | Chỗ chuyển từ L01-5-01 sang bảng, và từ hàng DQN sang hình, vẫn thiếu dấu nối. |
| L01-5-01 | Mũi tên từ câu lệnh xuống bộ chấm | **Đã làm tốt** | Hết chỗ đoán "bộ chấm chỉ đọc câu trả lời". |
| L01-5-01 | "điểm b > a" thành "điểm b > điểm a" | **Đã làm** | Dòng này bị ngắt thành hai dòng ("điểm b >" / "điểm a"), đọc hơi gãy. |
| L01-5-01 | Nhãn "cùng câu lệnh" cho hai thẻ a, b | **Chưa làm** | Tinh chỉnh. |
| L01-5-01 | Giữ phần so sánh đủ tương phản ở trạng thái cuối | **Chưa làm** | Vẫn nhạt gần như trắng, đây là điểm trừ chính của trang. |
| L01-5-01 | Bỏ nhãn "Phi ví dụ:" | Không làm | Không trừ điểm, chuyển thành câu hỏi cho tác giả (mục 5). |
| L01-5-03 | Mũi tên điều khiển cạnh thanh đỡ | **Chưa làm** | Sinh viên chưa chơi trò này vẫn không biết hành động là gì. |
| L01-5-00 | Thống nhất thuật ngữ với bảng | Đã làm vòng trước | Còn lệch nhỏ: bìa ghi "điểm số", bảng ghi "thay đổi điểm" (xem 3.6). |

Tóm lại, 6 trong 11 đề xuất có nội dung đã được làm, và các thay đổi về câu chữ, đường nối đều làm tốt. Những việc còn lại đều thuộc bố cục và tương phản của hình (phóng to, làm nổi hàng, độ nhạt, mũi tên điều khiển).

---

## 3. Những điểm còn cần sửa, theo thứ tự ưu tiên

### 3.1. L01-5-02: lời giải phải nêu vế so sánh

**Tiêu chí:** Từ lý thuyết đến thuật toán; Hiểu trực quan thuật toán.

Lời giải hiện tại là "không; xếp chính sách cần xét lợi tức kỳ vọng". Sinh viên hiểu hai lượt chưa đủ, nhưng không biết phải kiểm điều gì. Bài toán con cần gợi ra là: *lợi tức kỳ vọng tính bằng thưởng đã cắt có xếp chính sách giống điểm khi đánh giá không?* Đó chính là điều kiện ở L01-6-02 ("có thưởng làm lợi tức kỳ vọng xếp chính sách đúng mục tiêu").

**Cách sửa (không thêm phần tử mới, không nêu tên bài sau):**
> Lời giải: không; phải kiểm thưởng đã cắt có xếp chính sách như điểm.

Câu này dài hơn câu cũ khoảng một âm tiết. Trang đã gần trần 60 (ước tính khoảng 57), nên có thể rút câu hỏi thành "Câu hỏi: cắt có giữ thứ tự hai lượt?" để bù. Chạy lại `deck_lint.py` sau khi sửa.

### 3.2. L01-5-01 sang L01-5-02: nối ví dụ vừa học với bảng, nối hàng DQN với hình

**Tiêu chí:** Mạch dẫn dắt; Trực quan hóa.

Sinh viên vừa học xong InstructGPT thì gặp TD-Gammon ở hàng đầu bảng. Sau đó hình xuất hiện mà không có gì chỉ ra nó minh họa hàng DQN. Đề xuất bằng hình, không thêm chữ:
- Khi mở trang, tô nền vàng nhạt hàng InstructGPT, đúng màu các ô nội dung ở L01-5-01. Sinh viên nhận ra bảng đang khái quát điều vừa học.
- Ở lượt bấm 1 (khi hình hiện), viền đứt màu gạch quanh ô "thưởng đã cắt" của hàng DQN, cùng kiểu viền với hai ô trống ở cột "lợi tức khi học", và bỏ tô hàng InstructGPT. Sinh viên đọc được hình là hàng DQN được phóng to.
- Giữ nguyên thứ tự hàng. Thứ tự "kết quả → thay đổi điểm → hành vi → sở thích" đi từ thưởng cho sẵn tới thưởng phải học, là một trình tự có lý.

### 3.3. L01-5-01: phần so sánh a/b đọc được ở trạng thái cuối; hoàn tất nhãn

**Tiêu chí:** Trực quan hóa; Hiểu trực quan thuật toán.

- **Độ tương phản:** chỉ làm mờ nền và viền của phần "người so sánh". Giữ chữ "học từ so sánh", "a", "b", dấu chọn và "điểm b > điểm a" ở xám đậm vừa phải. Ý "đã xảy ra trước lượt này" vẫn thể hiện qua mũi tên nét đứt và tông nhạt hơn sơ đồ chính.
- **Bố cục dòng:** đặt "điểm b > điểm a" thành một dòng (dời biểu tượng người sang trái hoặc rút "điểm b > điểm a" xuống dưới hai thẻ).
- **"cùng câu lệnh":** đặt ngoặc nhỏ trên hai thẻ a, b. Nhãn 3 âm tiết nên không tính vào số đếm.
- **Tên tổng quát cho mũi tên câu lệnh:** ghi "quan sát" (không huy hiệu) trên mũi tên, "câu lệnh O₀" dưới, giống hai mũi tên kia. Sinh viên thấy quan sát là tín hiệu của vòng tương tác đã học ở L01-2-04, còn bốn huy hiệu là bốn thành phần.
- **Trục thời gian:** ghi số "1" dưới biển dừng để khớp với G₁.
- Mọi nhãn trên đều ≤ 5 âm tiết, nên không làm tăng số đếm của trang (đang khoảng 28/30).

### 3.4. L01-5-02: phóng to hình, sửa chi tiết hiển thị

**Tiêu chí:** Trực quan hóa; Liên kết ví dụ–toán (tinh chỉnh).

- Bảng đang rộng khoảng 900 px với nhiều khoảng trắng ở cột "Nguồn". Giảm đệm hàng của bảng (không giảm cỡ chữ) để lấy thêm chừng 60 px chiều cao. Phóng hình A/B lên khoảng 1,4 lần, chiếm khoảng 60% chiều ngang. Câu hỏi và lời giải thu vào cột phải còn lại, có thể là hai dòng không khung.
- Nới khối "phép cắt" để "dương → +1" không chạm viền.
- Ghi "G₀ = 1", "G₀ = 3" thay cho "G = 1", "G = 3", cho thống nhất với G₀ ở L01-5-01 và L01-3-05.

### 3.5. L01-5-03: câu (b) đang bị lộ đáp án; thêm dấu hiệu điều khiển

**Tiêu chí:** Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán.

- Dòng "DQN không mô phỏng trước." trả lời luôn nửa đầu câu (b). Chỗ đáng kiểm hơn là phân biệt *có trình giả lập* (môi trường) với *có mô hình* (thứ thuộc tác tử, dùng để xét trước, như L01-4-10, L01-4-12). Đề xuất bỏ dòng ấy và viết lại (b):
  > b. Có trình giả lập, sao DQN vẫn phi mô hình? Vì sao cần thử lệnh khác?

  Cách viết này bớt khoảng 2 âm tiết, có ích vì trang đang sát trần 60. Câu hỏi kiểm đúng một phân biệt và dẫn tới bài toán con "học từ tương tác khi không xét trước".
- Thêm hai mũi tên ngắn ← → màu tác tử (xanh đậm) cạnh thanh đỡ ở khung t, kèm nhãn "lệnh" (1 âm tiết). Sinh viên phân biệt được bóng (diễn biến của môi trường) với thanh đỡ (thứ tác tử điều khiển), và làm được câu (c). Đáp án vẫn không lên trang.

### 3.6. L01-5-00: từ khóa phản ánh đủ kiến thức của mạch

**Tiêu chí:** Ý đồ của mạch (tinh chỉnh).

- Bìa đang có 4 cụm, nên còn chỗ cho cụm thứ năm (NT-RL-18 cho tối đa 5). Phép biến đổi mới duy nhất của mạch (cắt thưởng và việc nó đảo thứ tự) chưa có trong từ khóa. Đề xuất thêm: "cắt thưởng: cùng thang, có thể đảo thứ tự".
- Đổi "phần thưởng từ kết quả và điểm số" thành "phần thưởng từ kết quả và thay đổi điểm" cho khớp cột "Nguồn" ở L01-5-02.

---

## 4. Đối chiếu khung GC-RL-23 / NT-RL-19

| Khái niệm | Định nghĩa | Ví dụ | Phi ví dụ | Tính chất / liên hệ thực tế | Phân loại |
|---|---|---|---|---|---|
| Bốn thành phần của ứng dụng | nhắc lại bằng bốn huy hiệu (L01-5-01) | InstructGPT | câu trả lời mẫu là nhãn | lượt một chuyển: G₀ = R₁ | bảng L01-5-02 |
| Thưởng học từ sở thích | câu đầu L01-5-01 cùng hình người so sánh | bộ chấm InstructGPT | (dùng chung với trên) | bộ chấm cố định nên thuộc môi trường | hàng "sở thích con người" |
| Nguồn và mã hóa thưởng | cột "Nguồn" và "Thưởng" | năm hệ thống | không có riêng, chấp nhận được | cùng nguồn, khác mã hóa (ô gộp) | chính là bảng |
| Cắt thưởng | quy tắc ba trường hợp trong hình | lượt A/B | (dựng được: dùng thẳng +200) | đảo thứ tự; cần xét kỳ vọng | hàng DQN |

Trình tự trên L01-5-02 là phân loại (bảng) trước, tính chất (phép cắt) sau, ngược với khung "tính chất → phân loại". Vì phép cắt là chi tiết của một hàng trong bảng nên trình tự này hợp lý; tôi không trừ điểm. Chỗ lệch trình tự thật sự là thiếu dấu nối (3.2), đã tính vào Mạch dẫn dắt.

Mỗi khái niệm dẫn tới một bài toán con:

| Trang | Khái niệm | Bài toán con | Mức thể hiện |
|---|---|---|---|
| L01-5-01 | bộ chấm học từ sở thích | học phần thưởng (H7) | rõ |
| L01-5-02 | cắt thưởng | thưởng có xếp chính sách đúng mục tiêu không | còn mờ, xem 3.1 |
| L01-5-03 (a) | ghép ảnh | biểu diễn trạng thái từ lịch sử | rõ |
| L01-5-03 (b) | phi mô hình, thăm dò | học từ tương tác, thăm dò (H3) | rõ, sẽ rõ hơn sau khi sửa theo 3.5 |

---

## 5. Câu hỏi cho tác giả

- **Nhãn "Phi ví dụ:"** (L01-5-01, và nhiều trang khác của bài) không có trong danh sách nhãn được phép. Khung GC-RL-23 / NT-RL-19 lại đòi mỗi khái niệm có phi ví dụ, và cả bài dùng nhãn này nhất quán. Tác giả có muốn đưa "Phi ví dụ:" vào danh sách nhãn chính thức không? Tôi không trừ điểm vì chỗ này.

Ngoài điểm trên, không có điểm trừ nào chỉ sửa được bằng cách trái luật.

---

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: từ L01-5-01 đến L01-5-03, sinh viên kể lại được việc của mạch (tìm bốn thành phần, thấy phần thưởng là lựa chọn có hệ quả, vận dụng sang Atari); còn lại chỉ là tinh chỉnh từ khóa ở L01-5-00. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: bộ chấm, phép cắt và ghép ảnh đều kể lại được, nhưng vẫn phải đoán vế so sánh của lời giải ở L01-5-02 và hành động cụ thể ở L01-5-03. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: L01-5-02 sang L01-5-03 nối tốt qua DQN, nhưng từ InstructGPT sang bảng, và từ hàng DQN sang hình ở L01-5-02, vẫn thiếu dấu nối. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hai vòng khoanh riêng đã làm hình tự nói "đảo thứ tự", nhưng phần so sánh ở L01-5-01 nhạt gần như không đọc được, hình L01-5-02 còn nhỏ, và L01-5-03 chưa chỉ vật được điều khiển. |
| Liên kết ví dụ–toán | 9 | Mốc 9: G₀ = R₁ + G₁ = R₁ có trục thời gian cho từng số hạng, phép cắt có đủ dòng thay số 200 sang 1 và 30 sang 3; thiếu số "1" trên trục và chỉ số của G chỉ là tinh chỉnh. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: dấu kết thúc giải thích vì sao G₁ = 0, và cặp lượt A/B là phản chứng đầy đủ cho việc phép cắt giữ thứ tự hai lượt. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: lời giải mới ở L01-5-02 đã hướng sang xếp chính sách nhưng chưa nêu phải kiểm thưởng đã cắt so với điểm, và câu (b) ở L01-5-03 bị lộ đáp án nên chưa dẫn tới phân biệt "trình giả lập so với mô hình". |
