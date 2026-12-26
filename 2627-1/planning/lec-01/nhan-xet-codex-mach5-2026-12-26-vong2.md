# Nhận xét của Codex: mạch 5 "Ứng dụng của Học tăng cường", Bài 01 (2026-12-27)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `2645f0d` cộng thay đổi chưa commit; 4 trang (L01-5-00, L01-5-01, L01-5-02, L01-5-03).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-26-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +1,00).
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
# Nhận xét sau chỉnh sửa — Mạch 5. Ứng dụng của Học tăng cường

*Phạm vi chấm gồm L01-5-00 đến L01-5-03. Tôi dùng bốn ảnh hiện tại, đối chiếu `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Trang web không truy cập được khi kiểm tra. Các nhận xét về lượt bấm dựa trên `mach.md`.*

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Em đã biết mô tả một ván cờ bằng các thành phần của bài toán Học tăng cường. Bây giờ em cần nhận ra những thành phần ấy trong các hệ thống thực tế và hiểu tại sao việc chọn phần thưởng lại quan trọng, vì thay đổi cách tính thưởng có thể làm đảo thứ tự đánh giá hai lượt chơi. Phần này đi từ InstructGPT, qua so sánh năm hệ thống, đến việc tự phân tích một trò chơi Atari.

### 1.2. Các khái niệm và cách làm xuất hiện

#### a. Mô tả một ứng dụng bằng bốn thành phần — L01-5-01

**Ý tưởng.** Muốn hiểu một ứng dụng Học tăng cường, em tìm xem ai quyết định, ai phản hồi, quyết định điều gì và nhận phần thưởng gì.

Với InstructGPT, em kể lại được như sau:

- Môi trường đưa ra câu lệnh.
- Mô hình ngôn ngữ nhận câu lệnh và chọn câu trả lời.
- Bộ chấm đánh giá câu trả lời vừa chọn.
- Mô hình ngôn ngữ nhận điểm chấm và lượt kết thúc.

Bốn thành phần là tác tử, môi trường, hành động và phần thưởng. Câu lệnh là quan sát. Lợi tức là đại lượng tính từ phần thưởng.

So với ví dụ Tic-tac-toe ở các mạch trước, ở đây chỉ có một lần quyết định trong một lượt. Bộ chấm đóng vai trò phản hồi mà trước đây luật chơi đảm nhiệm.

**Phi ví dụ.** Nếu người viết sẵn câu trả lời mẫu để mô hình bắt chước, đó là nhãn vì nó chỉ ra đầu ra mong muốn. Em giải thích được điều này nhờ L01-2-08 và L01-2-09.

#### b. Học phần thưởng từ sở thích con người — L01-5-01

**Ý tưởng.** Có thể dùng sự lựa chọn của con người giữa các câu trả lời để xây dựng bộ chấm.

Em thấy một người thích câu b hơn câu a. Hình cho biết điểm của b cao hơn điểm của a. Khi mô hình ngôn ngữ trả lời, bộ chấm trả về một con số để đánh giá câu trả lời đó.

Điểm khác với thưởng trong cờ là cách chấm ở đây xuất phát từ sở thích con người.

Tuy nhiên, **không rút ra được từ trang chiếu (L01-5-01)** một cách chắc chắn rằng người so sánh cung cấp dữ liệu để huấn luyện bộ chấm từ trước, còn trong lượt tương tác đang vẽ thì bộ chấm đã học xong và tự cho điểm. Em phải nhớ lại chữ «bộ chấm cố định» ở L01-2-11 và tự nối hai ý.

#### c. Phân loại phần thưởng theo nguồn — L01-5-02

**Ý tưởng.** Người thiết kế phải chọn thông tin nào của môi trường sẽ được chuyển thành phần thưởng.

Em nhận ra bốn nguồn:

- **Kết quả ván.** TD-Gammon thưởng 1 khi thắng, 0 khi thua. AlphaGo thưởng 1 khi thắng, −1 khi thua.
- **Điểm số.** DQN dùng mức thay đổi điểm trò chơi sau khi cắt thưởng.
- **Hành vi người dùng.** Quảng cáo nhận 1 khi người dùng bấm, 0 khi không bấm.
- **Sở thích con người.** InstructGPT nhận điểm do bộ chấm trả về.

Hai hệ thống cùng dùng kết quả ván vẫn có thể mã hóa kết quả thua khác nhau.

Việc hai cách mã hóa thắng–thua ấy có thay đổi thứ tự các chính sách hay không thì **không rút ra được từ trang chiếu (L01-5-02)**. Em cũng chưa thấy trang phân biệt rõ trường hợp đổi cách mã hóa mà vẫn giữ thứ tự với trường hợp làm đảo thứ tự.

#### d. Cắt phần thưởng khi học — L01-5-02

**Ý tưởng.** Đưa những mức thay đổi điểm có độ lớn rất khác nhau về cùng một thang để học trên nhiều trò chơi.

Em đọc hình từ trái sang phải:

- Ghi lại từng lần thay đổi điểm.
- Mỗi lần tăng điểm được đổi thành một đơn vị thưởng dương, mỗi lần giảm điểm thành một đơn vị thưởng âm.
- Cộng các phần thưởng đã đổi của từng lượt.
- So sánh kết quả với điểm trò chơi ban đầu.

Lượt A chỉ tăng điểm một lần nhưng tăng rất nhiều. Lượt B tăng ít hơn mỗi lần nhưng tăng ba lần. Vì phép cắt bỏ thông tin về độ lớn, B có lợi tức sau cắt lớn hơn dù A đạt nhiều điểm gốc hơn.

Em hiểu được cả lợi ích và cái giá của phép cắt.

Còn hai điều **không rút ra được từ trang chiếu (L01-5-02)**:

- Khi điểm không thay đổi thì nhận thưởng bao nhiêu.
- Từ kết quả của hai lượt chơi, có thể kết luận đến đâu về chính sách nên học.

#### e. Ghép bốn ảnh và học phi mô hình — L01-5-03

**Ý tưởng.** Dùng lịch sử quan sát ngắn để nhận ra chuyển động mà một ảnh riêng lẻ không thể hiện được.

Nếu chỉ nhìn ảnh cuối, em biết vị trí bóng nhưng chưa biết hướng bóng đang bay. Nhìn lần lượt bốn ảnh, em thấy bóng dịch sang phải và lên trên.

Từ L01-4-13, em biết DQN đánh giá các lệnh dựa trên kinh nghiệm tương tác. Trình giả lập thực hiện lệnh đã chọn rồi trả lại ảnh và thay đổi điểm. DQN không dùng mô hình để xét trước kết quả của từng lệnh như trường hợp lập kế hoạch đã học.

Em cũng giải thích được vì sao phải thử lệnh khác. Nếu chỉ thực hiện một lệnh, em không thu được phản hồi trực tiếp về những lệnh còn lại.

Em có thể nhận diện bốn thành phần trong bài tập:

- Tác tử là chương trình chơi dùng DQN.
- Môi trường là trò chơi trong trình giả lập.
- Hành động là lệnh điều khiển trò chơi.
- Phần thưởng khi học là thay đổi điểm đã qua phép cắt ở trang trước.

Các lệnh hợp lệ cụ thể của trò chơi **không rút ra được từ trang chiếu (L01-5-03)**. Em có thể đoán lệnh di chuyển thanh đỡ từ hình, nhưng không biết danh sách đầy đủ.

### 1.3. Các công thức và quan hệ định lượng

#### L01-5-01 — Lợi tức của một lượt InstructGPT

\[
G_1=0,\qquad G_0=R_1+G_1=R_1.
\]

- \(O_0\) là câu lệnh mô hình nhận được lúc đầu.
- \(A_0\) là câu trả lời mô hình chọn.
- \(R_1\) là điểm bộ chấm trả sau câu trả lời ấy.
- \(G_1\) là tổng phần thưởng còn nhận được sau khi lượt đã kết thúc, nên bằng 0.
- \(G_0\) là tổng phần thưởng từ đầu lượt, bằng đúng điểm chấm duy nhất.

Em có thể tự giải thích phép cộng này bằng trục thời gian và hệ thức truy hồi đã học ở L01-3-07.

Quan hệ «điểm b > a» cho em biết bộ chấm xếp b cao hơn a. Tuy nhiên, giá trị cụ thể của \(R_1\) trong lượt đang vẽ **không rút ra được từ trang chiếu (L01-5-01)**. Hình chỉ cho thứ tự, chưa cho một điểm số cụ thể.

#### L01-5-02 — Lợi tức trước và sau cắt thưởng

Từ các số trên hình, em tự tính lại được:

\[
\begin{aligned}
\text{Lượt A:}\quad &200 \longrightarrow G=1,\\
\text{Lượt B:}\quad &10+10+10=30 \longrightarrow G=1+1+1=3.
\end{aligned}
\]

Điểm gốc của A lớn hơn B vì 200 lớn hơn 30. Lợi tức sau cắt của B lớn hơn A vì 3 lớn hơn 1.

Ở đây \(G\) là lợi tức từ đầu lượt, tức \(G_0\) theo ký hiệu đã học. Em suy ra được điều này từ hình.

Điều quan trọng em học được là **tổng phần thưởng dùng để học có thể xếp hai lượt chơi khác với tổng điểm mà trò chơi ghi nhận**.

---

## 2. Đánh giá chung sau chỉnh sửa

**Bản sửa đã giải quyết phần lớn vấn đề quan trọng của lần nhận xét trước.** Đặc biệt, L01-5-01 đã trở thành một ví dụ có thể dùng để tự học, còn L01-5-02 đã có một kết quả định lượng đáng nhớ.

Ba cải thiện có giá trị nhất là:

1. Sinh viên biết chính xác bốn thành phần cần nhận diện.
2. Sinh viên giải thích được vì sao lợi tức của InstructGPT bằng phần thưởng duy nhất.
3. Sinh viên thấy bằng số rằng thay đổi phần thưởng có thể đảo thứ tự đánh giá hai lượt chơi.

Điểm còn hạn chế nhất là **từ hai lượt chơi có thứ tự đảo ngược đến bài toán lựa chọn phần thưởng cho chính sách**. Đây chính là chỗ có thể làm cho mạch 5 dẫn sang mạch 6 tự nhiên hơn.

## 3. Đối chiếu từng đề xuất lần trước

### L01-5-00 — Trang tiêu đề mạch

- **Giữ bốn cụm từ khóa — Đã thực hiện tốt.** Nội dung phía sau hiện đã đáp ứng được lời hứa «bốn thành phần của một ứng dụng».
- **Thống nhất từ khóa với bảng phân loại — Đã thực hiện một phần.** L01-5-02 đã đổi «khách hàng» thành «người dùng», nhưng vẫn còn khoảng cách giữa «hành vi người dùng» với «người dùng», giữa «sở thích con người» với «sở thích người».

Trang bìa đúng vai trò theo NT-RL-18. Không cần thêm dòng dẫn.

### L01-5-01 — InstructGPT

- **Đánh số bốn thành phần — Đã thực hiện tốt.** Huy hiệu ① đến ④ gắn đúng hai khối và hai mũi tên. Quan sát và lợi tức không còn dễ bị đếm nhầm vào danh sách.
- **Đổi \(S_0\) thành \(O_0\) — Đã thực hiện tốt.** Ký hiệu nhất quán với vòng tương tác ở L01-2-04. Không cần thêm «thấy đủ câu lệnh», vì nhận được câu lệnh chưa tự nó chứng minh quan sát đầy đủ trạng thái môi trường.
- **Đặt lợi tức trên trục thời gian — Đã thực hiện rất tốt.** Đây là thay đổi trực quan có giá trị nhất của trang. Dấu dừng và \(G_1=0\) khiến phép rút gọn có lý do ngay trên hình.
- **Thay câu giải thích dài bằng phi ví dụ — Đã thực hiện khá tốt.** Câu trả lời mẫu được xác định là nhãn. Sinh viên đã học mạch 2 có thể giải thích vì sao, dù trang này vẫn có thể làm rõ hơn.
- **Minh họa người chọn giữa a và b — Đã thực hiện một phần.** Hình có người, hai phương án, dấu chọn và thứ tự điểm. Quá trình từ dữ liệu so sánh đến bộ chấm học được vẫn bị gộp trong một ô.

### L01-5-02 — So sánh phần thưởng

- **Thay hai mức điểm rời bằng hai lượt A/B — Đã thực hiện rất tốt.** Ví dụ một lần tăng 200 và ba lần tăng 10 tạo được phản chứng trực quan, dễ nhớ.
- **Hiện lợi tức sau cắt — Đã thực hiện tốt.** Hai kết quả 1 và 3 đã gắn với các phần thưởng thành phần.
- **Hiện tổng điểm gốc 200 và 30 — Đã thực hiện một phần.** Có đủ dữ liệu để tính, nhưng số 30 vẫn do sinh viên tự cộng. Hai thứ tự chưa được trình bày song song.
- **Giải thích lý do cắt — Đã thực hiện khá tốt.** Nhãn «cùng thang mọi trò» trả lời được câu hỏi cơ bản. Quan hệ giữa điểm dùng để đánh giá và thưởng dùng để học chưa hiện rõ bằng hai nhãn đối xứng.
- **Đổi câu hỏi và lời giải — Đã thực hiện tốt.** Câu hỏi hiện kiểm tra lợi tức và dẫn đến hệ quả đảo thứ tự, sâu hơn câu hỏi cũ về hai mức thưởng bằng nhau.
- **Rút gọn bảng — Đã thực hiện tốt.** Các tiêu đề và ô nguồn ngắn hơn, tạo chỗ cho hình.
- **Ngoặc so sánh TD-Gammon và AlphaGo — Chưa thực hiện.** Ý tưởng của lần trước có ích nếu diễn đạt chặt điều kiện. Không nên khiến sinh viên tưởng đang so sánh trực tiếp chính sách của hai trò chơi khác nhau.
- **Tô nhóm theo nguồn phần thưởng — Chưa thực hiện.** Có thể cải thiện khả năng đọc bảng, nhưng đây là tinh chỉnh phụ.
- **Bổ sung nguồn — Đã thực hiện một phần trong toàn mạch.** Trang Atari đã có nguồn. Bảng vẫn dựa vào các nguồn đã xuất hiện ở L01-2-11, L01-3-09 và L01-4-13.

### L01-5-03 — Bài tập Atari

- **Sửa câu (c) về đúng bốn thành phần — Đã thực hiện hoàn toàn.** Quan sát được kiểm tra riêng ở câu (a), hợp lý hơn cách liệt kê năm mục trước đây.
- **Giữ chữ «khi học» — Đã thực hiện tốt.** Cụm từ này buộc sinh viên nhớ lại phép cắt thưởng.
- **Rút câu mô tả DQN và thêm nguồn Mnih cùng cộng sự (2015) — Đã thực hiện hoàn toàn.** Hình đảm nhiệm việc giải thích ghép ảnh, phần chữ dành cho dữ kiện của bài tập.

**Kết luận đối chiếu.** Hai vấn đề lớn nhất của lần trước, danh sách bốn thành phần và thiếu liên kết số giữa thưởng với lợi tức, đã được xử lý. Những đề xuất còn lại chủ yếu liên quan đến phân biệt các giai đoạn, điều kiện áp dụng và cách dẫn tới bài toán tiếp theo.

---

## 4. Những điểm còn cần sửa, theo thứ tự ưu tiên

### 4.1. L01-5-01 — Tách việc học bộ chấm khỏi lượt nhận thưởng

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán.**

Khi nhìn sơ đồ lần đầu, em có thể kể thành một câu chuyện sai:

> Mô hình trả lời, con người chọn câu hay hơn, rồi bộ chấm trả điểm cho mô hình trong mỗi lượt.

Nguyên nhân là biểu tượng người đang chọn a/b nằm ngay trong bộ chấm nhận mũi tên câu trả lời. Dòng «Bộ chấm thuộc môi trường» xác định đúng ranh giới, nhưng chưa giải thích bộ chấm đến từ đâu.

Trong mô tả của [Ouyang và cộng sự (2022), mục 3.1–3.2](https://arxiv.org/pdf/2203.02155), dữ liệu so sánh của con người được dùng để huấn luyện mô hình phần thưởng. Sau đó mô hình phần thưởng cung cấp điểm cho quá trình học chính sách. Đây là phân biệt cần thể hiện ở mức khái niệm.

**Đề xuất hình**

Giữ nguyên sơ đồ neo, bốn huy hiệu và trục thời gian. Chỉ sửa phần bên trong khối môi trường:

- Phía trên bộ chấm là hai thẻ câu trả lời a, b cho cùng một câu lệnh, người chọn b.
- Mũi tên nét đứt từ hai thẻ tới bộ chấm, nhãn «học từ so sánh».
- Ô bộ chấm mang nhãn «bộ chấm đã học».
- Mũi tên liền từ \(A_0\) đi vào bộ chấm và từ \(R_1\) đi ra như hiện tại.
- Khi hiện lượt tương tác, làm mờ phần người so sánh, giữ đậm bộ chấm.

Như vậy, hình tự phân biệt được nguồn gốc của bộ chấm với cách sử dụng nó.

Có thể thay câu đầu trang bằng:

> Bộ chấm học từ so sánh, rồi được giữ cố định.

Vị trí của bộ chấm trong khung xanh đã cho biết nó thuộc môi trường. Câu mới dùng phần chữ để truyền đạt điều hình hiện tại còn thiếu.

### 4.2. L01-5-01 — Làm rõ khung nhận diện trước khi điền ví dụ

**Tiêu chí bị trừ — Mạch dẫn dắt, Hiểu trực quan thuật toán.**

Việc đánh số đã giải quyết phần lớn vấn đề định nghĩa ở lần trước. Tuy nhiên, số ③ và ④ hiện gắn với «câu trả lời» và «điểm chấm», còn tên khái niệm tương ứng phải suy từ \(A_0\) và \(R_1\).

Sinh viên đã học các ký hiệu nên có thể suy ra. Nhưng nếu muốn dùng hình này làm khuôn để phân tích một hệ thống mới, nên cho khuôn xuất hiện trước nội dung cụ thể. Đây là phần còn lệch nhẹ trình tự định nghĩa → ví dụ của GC-RL-23.

**Đề xuất theo lượt bấm**

- Lớp nền hiện bốn tên tổng quát ① tác tử, ② môi trường, ③ hành động, ④ phần thưởng.
- Các lượt tiếp theo lần lượt điền mô hình ngôn ngữ, câu lệnh và bộ chấm, câu trả lời, điểm chấm.
- Giữ trục thời gian và phi ví dụ ở cuối.

Tên tổng quát có thể chuyển thành tên cụ thể tại cùng vị trí khi bấm. Không cần đặt hai dòng chữ chồng lên nhau hoặc mở thêm trang định nghĩa.

Đồng thời, có thể thay câu phi ví dụ bằng:

> Câu trả lời mẫu là nhãn vì chỉ cách trả lời.

Cách viết này đưa cả đối tượng và lý do lên mặt trang, đồng thời tránh dùng thêm nhãn ngoài danh sách văn phong cho phép.

### 4.3. L01-5-02 — Cho thấy ngay hai thứ tự bị đảo

**Tiêu chí bị trừ — Trực quan hóa, Liên kết ví dụ–toán.**

Đây là trang có nội dung cải thiện nhiều nhất nhưng bố cục vẫn còn khả năng nâng cấp.

Ở ảnh hiện tại, bảng phía trên tương đối lớn. Hình quyết định ý nghĩa của cả trang lại nằm trong một vùng nhỏ dưới bên trái. Sinh viên phải đọc các ô điểm, cộng nhẩm 30, nhìn sang lợi tức 1 và 3, rồi nhìn sang phải đọc lời giải.

Trong khi đó, chính **hai thứ tự ngược nhau** mới là điều cần nhìn thấy tức thì.

**Đề xuất hình**

Dành toàn bộ chiều ngang phía dưới bảng cho hai hàng A và B với ba vùng:

- **Bên trái, điểm gốc khi đánh giá.** A có một ô +200 và tổng 200. B có ba ô +10 và tổng 30. Khoanh nổi tổng 200.
- **Ở giữa, phép cắt khi học.** Giữ «cùng thang mọi trò». Thể hiện đủ ba trường hợp dương thành +1, không đổi thành 0, âm thành −1.
- **Bên phải, lợi tức khi học.** A có một ô +1 và \(G_0=1\). B có ba ô +1 và \(G_0=3\). Khoanh nổi tổng 3.

Hai vòng khoanh ở hai hàng khác nhau sẽ tự kể được kết luận. Không cần thêm một phép tính tay đầy đủ.

Nên đổi ô «điểm cắt» trong bảng thành «thưởng đã cắt». «Điểm cắt» dễ được hiểu thành một ngưỡng điểm.

**Về lượt bấm**, nên bảo đảm trình tự sau:

1. Hiện hai lượt gốc và quy tắc cắt, để trống kết quả.
2. Hiện câu hỏi cho sinh viên dự đoán.
3. Điền kết quả, khoanh hai lượt đứng đầu và hiện lời giải.

`mach.md` có mô tả cả lớp ô trống và lớp kết quả, nhưng chưa xác định rõ lượt hiện riêng của lớp kết quả. Cần kiểm tra để tránh lộ đáp án trước khi sinh viên có thời gian suy nghĩ.

### 4.4. L01-5-02 — Phân biệt thứ tự hai lượt với thứ tự chính sách

**Tiêu chí bị trừ — Ý đồ của mạch, Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán.**

Lời giải hiện tại đúng với ví dụ. Tuy nhiên, khi đọc đến «thứ tự đổi», sinh viên có thể đi đến một kết luận quá mạnh rằng chính sách DQN học được chắc chắn sẽ kém hơn theo điểm gốc.

Hai lượt chỉ chứng minh được phép cắt **có thể** đảo thứ tự các kết quả quan sát được. Muốn so sánh chính sách, còn phải xét lợi tức kỳ vọng, như đã học ở L01-4-06.

Đây là cơ hội rất tốt để nối mạch 4, 5 và 6:

- Mạch 4 đã chỉ ra rằng một lượt chưa đủ để đánh giá cách chơi.
- Mạch 5 cho thấy ngay cả cách cộng thưởng cũng có thể thay đổi thứ tự.
- Mạch 6 sẽ xét điều kiện để phần thưởng biểu diễn đúng mục tiêu.

Đề xuất thay hai dòng hỏi–đáp, không thêm đoạn diễn giải:

> **Câu hỏi:** Cắt thưởng có giữ thứ tự hai lượt?
>
> **Lời giải:** Không. Cần kiểm tra cả thứ tự chính sách.

Phần hình cải tiến ở mục 4.3 đã đảm nhiệm việc cho biết A hay B lớn hơn theo từng thước đo.

Nếu muốn giữ câu hỏi tính lợi tức hiện tại, có thể chỉ thay lời giải bằng:

> **Lời giải:** B. Điểm gốc A cao hơn. Chưa đủ để xếp chính sách.

Cách thứ hai gần với bản hiện hành hơn. Cả hai đều nêu được giới hạn của kết quả mà không gọi tên bài sau.

### 4.5. L01-5-02 — Làm rõ phân loại và điều kiện của cách mã hóa thắng–thua

**Tiêu chí bị trừ — Mạch dẫn dắt, Cân bằng trực giác–chứng minh.**

Bảng đang chứa hai ý khác nhau:

- Nguồn của tín hiệu thưởng.
- Cách người thiết kế chuyển tín hiệu ấy thành số.

Đây là một phân biệt có giá trị, vì hai hàng đầu dùng chung nguồn nhưng khác cách mã hóa, còn DQN thay đổi ngay giá trị số lấy từ trò chơi.

**Đề xuất**

- Đổi tiêu đề cột «Nguồn» thành «Nguồn» như hiện tại và giữ cột cuối cho quy tắc thưởng.
- Dùng chung một ô «kết quả» cho TD-Gammon và AlphaGo.
- Đổi «người dùng» thành «hành vi người dùng», «sở thích người» thành «sở thích con người» nếu còn chỗ sau khi gộp.
- Khi chuyển từ InstructGPT sang bảng, làm nổi hàng InstructGPT trước, rồi hiện các hàng còn lại. Cuối cùng chỉ làm nổi hàng DQN để chuyển sang hình cắt thưởng.

Cách hiện dần này tạo được câu nối giữa hai trang mà không tốn thêm câu chữ.

Với đề xuất cũ «không hòa: xếp như nhau», cần phát biểu có điều kiện. Nếu xét **cùng một bài toán chỉ có thắng hoặc thua**, với thưởng duy nhất ở cuối ván, hai cách mã hóa cho lợi tức kỳ vọng lần lượt là \(p\) và \(2p-1\), trong đó \(p\) là xác suất thắng. Cả hai đều tăng theo \(p\).

Đây là lý do hai cách mã hóa giữ thứ tự trong trường hợp ấy. Không thể suy ra sự tương đương giữa hai hệ thống TD-Gammon và AlphaGo chỉ vì chúng đứng cạnh nhau trong bảng.

Tôi **không coi việc chưa thêm phép so sánh này là một lỗi độc lập**. Nếu phải chọn vì mật độ, ưu tiên hoàn thiện hình DQN. Mạch 6 đã có ví dụ chung thích hợp hơn để nghiên cứu thay đổi mã hóa khi có hòa.

### 4.6. L01-5-03 — Tận dụng bốn ảnh để sinh viên tự phát hiện thiếu thông tin

**Tiêu chí bị trừ — Trực quan hóa, Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.**

Hình hiện tại tốt. Bóng dịch chuyển đều qua bốn khung và thanh đỡ giữ nguyên vị trí, giúp tách chuyển động của bóng khỏi các yếu tố khác.

Tuy nhiên, hiệu quả sư phạm sẽ cao hơn nếu sinh viên thực sự được trải nghiệm việc thiếu thông tin.

**Đề xuất trình chiếu**

- Ban đầu chỉ hiện khung \(t\) cùng câu (a).
- Cho sinh viên tự đoán hướng bóng.
- Hiện ba khung trước theo thứ tự thời gian, cuối cùng mới hiện ngoặc «ghép bốn ảnh».
- Giữ nguyên câu (b), (c) và không đưa lời giải lên mặt trang.

`mach.md` đã mô tả khung cuối trước các khung quá khứ. Nếu bản trình chiếu thực tế đã hiện theo cách này thì nên giữ nguyên, không cần sửa hình.

Phần chữ có thể tự nhiên hơn. Câu «Trình giả lập gửi ảnh và đổi điểm của lệnh vừa chọn» hơi khó đọc, vì «đổi điểm» có thể được hiểu là một hành động của trình giả lập.

Có thể thay bằng:

> Sau mỗi lệnh, trình giả lập trả ảnh và mức thay đổi điểm.

Để câu (c) xác định hành động cụ thể hơn, có thể vẽ hai mũi tên điều khiển trái và phải bên dưới thanh đỡ, với nhãn «lệnh điều khiển». Không cần liệt kê toàn bộ tập lệnh Atari hay cho sẵn lời giải.

---

## 5. Đánh giá mạch dẫn dắt trong toàn bài

Trình tự hiện tại nhìn chung hợp lý:

**Khung tương tác đã học → nhận diện trong InstructGPT → so sánh nguồn thưởng → phát hiện hệ quả của cắt thưởng → vận dụng vào Atari.**

Mạch này đã dùng lại được khá nhiều kiến thức trước đó:

- L01-5-01 vận dụng vòng tương tác của L01-2-04, phân biệt nhãn với thưởng của L01-2-08 và hệ thức truy hồi của L01-3-07.
- L01-5-02 bổ sung góc nhìn khi học cho dòng DQN đã được giới thiệu dưới góc nhìn đánh giá ở L01-3-09.
- L01-5-03 kiểm tra lại quan sát một phần ở L01-2-06, phi mô hình ở L01-4-13 và nhu cầu thăm dò ở L01-4-15.

Điều này giúp mạch 5 có vai trò vận dụng thực sự, tránh trở thành một danh sách thành tựu của Học tăng cường.

Còn hai chỗ chuyển cần gia cố.

**L01-5-01 → L01-5-02 — Mạch dẫn dắt.** Từ bộ chấm của InstructGPT sang năm hệ thống hơi đột ngột. Hiện hàng InstructGPT trước trong bảng sẽ giúp sinh viên nhận ra bộ chấm vừa học là một trong nhiều cách tạo phần thưởng.

**L01-5-02 → L01-5-03 và mạch 6 — Từ lý thuyết đến thuật toán.** Bài tập đã nối tốt sang quan sát và thăm dò, nhưng hệ quả quan trọng nhất của hình A/B chưa được khai thác hết. Chỉ cần lời giải ở L01-5-02 nêu giới hạn «chưa đủ để xếp chính sách», sinh viên sẽ có lý do để tiếp tục tìm hiểu cách biểu diễn mục tiêu.

### Những bài toán con sinh viên nên nhận ra

Theo cách chấm dành cho bài khái niệm, mạch này cần giúp sinh viên hình thành các câu hỏi sau:

- **L01-5-01, sở thích con người.** Khi chưa có quy tắc chấm bằng số, làm sao học được cách chấm từ các lựa chọn của con người? Bản hiện tại mới gợi được một phần.
- **L01-5-02, thiết kế phần thưởng.** Làm sao kiểm tra việc tối đa hóa lợi tức có dẫn tới kết quả mong muốn? Bản hiện tại đã có phản chứng trên hai lượt, còn thiếu liên hệ tới kỳ vọng.
- **L01-5-03, quan sát thiếu.** Cần giữ lại thông tin nào từ quá khứ để quyết định tốt hơn? Hình đã gợi rất tốt.
- **L01-5-03, phi mô hình.** Khi không xét trước được kết quả, làm sao biết một lệnh chưa thử có tốt hơn? Câu (b) đã đặt đúng vấn đề.

Không cần dạy thuật toán giải những bài toán con này trong Bài 01.

## 6. Phương án sửa tối thiểu

Theo số trang trong các tệp được cung cấp, toàn bài hiện có **72 trang, 7 mạch**. Tôi đề nghị giữ nguyên bốn trang của mạch 5.

Nếu chỉ thực hiện một vòng chỉnh sửa ngắn, nên ưu tiên bốn việc:

1. **L01-5-01:** dùng nét đứt cho dữ liệu so sánh của người và nét liền cho hoạt động chấm điểm, làm rõ hai thời điểm.
2. **L01-5-02:** đặt hai tổng điểm gốc 200, 30 đối diện hai lợi tức 1, 3, đồng thời bổ sung trường hợp điểm không đổi.
3. **L01-5-02:** sửa lời giải để nêu giới hạn của việc suy từ hai lượt sang chính sách.
4. **L01-5-03:** bảo đảm khung cuối được quan sát riêng trước khi hiện lịch sử ba khung.

Các sửa đổi này chủ yếu thay thế nội dung, điều chỉnh nhãn và lượt bấm. Không cần thu nhỏ chữ, thêm trang, thêm ví dụ tính tay hay thêm công thức lý thuyết.

Các phương án câu chữ ở trên là phương án thay thế cho từng vị trí, không nên cộng dồn tất cả. Cần chạy lại `deck_lint.py` trên bản nguồn sau chỉnh sửa để xác nhận mật độ chính xác.

## 7. Câu hỏi cho tác giả

Không còn câu hỏi bắt buộc phải giải quyết bằng cách thay đổi luật học phần.

Ba vấn đề được đặt ra lần trước đã có hướng xử lý rõ:

- Danh sách bốn thành phần đã được chốt qua L01-5-01 và L01-5-03(c).
- Không cần thêm trang định nghĩa riêng khi bài đã ở trần 72 trang.
- Có thể dẫn tới bài toán con bằng cách nêu giới hạn ngay trên hình và lời giải, không cần gọi tên hoặc số hiệu bài sau.

Tôi không trừ điểm vì thiếu thuật toán, thiếu chứng minh thuật toán, thiếu dòng dẫn ở bìa mạch hay thiếu lời giải trên trang bài tập.

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9. L01-5-01 và L01-5-02 đã cho thấy việc cần làm và lý do cần làm, nhưng liên hệ từ thứ tự hai lượt đến mục tiêu của chính sách còn phải tự nối. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9. Bốn thành phần, phi ví dụ, cắt thưởng và ghép ảnh đều kể lại được, còn L01-5-01 chưa tách rõ việc học bộ chấm với việc dùng bộ chấm. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9. Trình tự vận dụng hợp lý, còn thiếu lớp khái niệm trước khi điền ví dụ ở L01-5-01 và điểm nối trực tiếp sang bảng L01-5-02. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9. Trục thời gian và bốn khung Atari rất hiệu quả, nhưng hai giai đoạn của bộ chấm và hai thứ tự của hình cắt thưởng chưa đọc được tức thì. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9. L01-5-01 giải thích được từng số hạng, L01-5-02 có kết quả thay số rõ, còn điểm chấm cụ thể và tổng điểm gốc của lượt B chưa hiện trực tiếp. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9. Dấu dừng giải thích đẳng thức lợi tức ở L01-5-01, còn hai lượt A/B ở L01-5-02 là phản chứng đủ sức thuyết phục cho kết luận đảo thứ tự hai lượt. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9. L01-5-03 dẫn tốt tới bài toán sử dụng lịch sử và thăm dò, còn L01-5-01 và L01-5-02 chưa đặt thật rõ bài toán học phần thưởng và kiểm tra thứ tự chính sách. |
