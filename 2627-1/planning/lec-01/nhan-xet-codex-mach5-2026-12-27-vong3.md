# Nhận xét của Codex: mạch 5 "Ứng dụng của Học tăng cường", Bài 01 (2026-12-27)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `ea55c5a` cộng thay đổi chưa commit; 4 trang (L01-5-00, L01-5-01, L01-5-02, L01-5-03).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach5-2026-12-26-vong2.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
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

*Phạm vi chấm gồm L01-5-00 đến L01-5-03. Tôi dùng bốn ảnh đính kèm làm căn cứ chính, đối chiếu với `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Trang web không truy cập được khi kiểm tra. Những nhận xét về trình tự xuất hiện dựa trên mô tả trong `mach.md`.*

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Em đã biết mô tả bài toán Học tăng cường trong trò chơi Tic-tac-toe. Bây giờ em cần nhận diện bốn thành phần ấy trong những ứng dụng thực tế và hiểu vì sao phải quan tâm đến cách chọn phần thưởng, bởi thay đổi cách tính thưởng có thể làm đảo thứ tự đánh giá hai lượt chơi. Phần này đi từ InstructGPT, qua so sánh năm hệ thống, đến việc tự phân tích trò chơi Atari.

### 1.2. Các khái niệm và cách làm

#### a. Mô tả một ứng dụng bằng bốn thành phần — L01-5-01

**Ý tưởng.** Để mô tả một ứng dụng Học tăng cường, em xác định ai ra quyết định, phần nào phản hồi, quyết định điều gì và nhận được phần thưởng gì.

Với InstructGPT, em kể lại được một lượt tương tác như sau.

1. Môi trường đưa ra câu lệnh.
2. Mô hình ngôn ngữ nhận câu lệnh và tạo câu trả lời.
3. Bộ chấm đã học đánh giá câu trả lời.
4. Mô hình ngôn ngữ nhận điểm chấm và lượt kết thúc.

Bốn thành phần tương ứng là:

- **Tác tử:** mô hình ngôn ngữ.
- **Môi trường:** phần cung cấp câu lệnh và bộ chấm cố định.
- **Hành động:** câu trả lời.
- **Phần thưởng:** điểm bộ chấm trả về.

Câu lệnh là quan sát ban đầu. Em không đếm nó thành thành phần thứ năm vì trên hình chỉ có bốn huy hiệu.

So với ván Tic-tac-toe đã học, lượt tương tác này chỉ có một lần quyết định. Phản hồi đến ngay sau câu trả lời.

**Phi ví dụ.** Một câu trả lời mẫu để mô hình bắt chước là nhãn, vì nó chỉ ra đầu ra mong muốn. Điểm chấm mới là phần thưởng vì nó đánh giá câu trả lời mà mô hình đã chọn.

#### b. Học phần thưởng từ sở thích con người — L01-5-01

**Ý tưởng.** Có thể học cách cho điểm từ những lựa chọn của con người giữa các câu trả lời.

Em phân biệt được hai thời điểm:

- Khi xây dựng bộ chấm, con người so sánh hai câu trả lời và chọn câu b. Bộ chấm học từ những so sánh như vậy để cho câu b điểm cao hơn câu a.
- Khi mô hình ngôn ngữ học từ phần thưởng, bộ chấm đã được giữ cố định. Mô hình tạo câu trả lời và bộ chấm trả điểm.

Nhờ đó, mỗi lượt tương tác không cần một người trực tiếp ngồi chấm câu trả lời.

Điểm khác với chơi cờ là luật thắng thua đã quy định sẵn cách đánh giá kết quả, còn ở đây cách đánh giá được học từ sở thích con người.

Tuy nhiên, **không rút ra được từ trang chiếu (L01-5-01)** một cách chắc chắn rằng bộ chấm xem cả câu lệnh lẫn câu trả lời. Trong hình, em chỉ thấy mũi tên câu trả lời đi vào bộ chấm.

#### c. Chọn nguồn và cách mã hóa phần thưởng — L01-5-02

**Ý tưởng.** Người thiết kế lựa chọn thông tin dùng để đánh giá hành động rồi quy định cách chuyển thông tin đó thành số.

Em nhận ra bốn nguồn phần thưởng trong năm hệ thống:

- **Kết quả ván:** TD-Gammon thưởng 1 khi thắng và 0 khi thua. AlphaGo thưởng 1 khi thắng và −1 khi thua.
- **Điểm số:** DQN biến đổi mức thay đổi điểm của trò chơi thành phần thưởng khi học.
- **Hành vi người dùng:** quảng cáo nhận 1 khi người dùng bấm và 0 khi không bấm.
- **Sở thích con người:** InstructGPT nhận điểm từ bộ chấm đã học.

Hai hàng đầu cho em thấy cùng một loại thông tin là kết quả thắng thua vẫn có thể được mã hóa theo những cách khác nhau.

Em cũng phân biệt được việc người dùng bấm quảng cáo với việc một người cung cấp câu trả lời mẫu. Trường hợp đầu đánh giá lựa chọn đã thực hiện, trường hợp sau chỉ ra đầu ra cần bắt chước.

Việc hai cách mã hóa thắng thua có giữ nguyên thứ tự các chính sách hay không thì **không rút ra được từ trang chiếu (L01-5-02)**.

#### d. Cắt phần thưởng khi học — L01-5-02

**Ý tưởng.** Đưa các mức thay đổi điểm có độ lớn khác nhau về cùng một thang phần thưởng để học trên nhiều trò chơi.

Em đọc hình từ trái sang phải:

1. Ghi lại từng lần thay đổi điểm của trò chơi.
2. Đổi mỗi lần tăng điểm thành một đơn vị thưởng dương, mỗi lần giảm điểm thành một đơn vị thưởng âm, giữ nguyên số không nếu điểm không đổi.
3. Cộng các phần thưởng đã biến đổi trong từng lượt.
4. So sánh thứ tự hai lượt theo lợi tức khi học với thứ tự theo tổng điểm gốc.

Lượt A chỉ tăng điểm một lần nhưng tăng rất nhiều. Lượt B tăng ít hơn mỗi lần nhưng tăng ba lần.

Sau khi cắt, mỗi lần tăng điểm đều đáng giá như nhau. Vì vậy, lượt B có lợi tức cao hơn dù tổng điểm gốc thấp hơn.

**Phi ví dụ.** Nếu giữ nguyên mức tăng 200 làm phần thưởng khi học thì chưa thực hiện phép cắt đang xét. Nếu cộng cả lượt rồi mới cắt một lần, em cũng không thu được kết quả của lượt B trên hình.

Em hiểu được lợi ích và cái giá của phép cắt. Nó đưa phần thưởng về cùng thang nhưng làm mất thông tin về độ lớn.

Từ hai lượt này, liệu có thể kết luận chính sách học bằng phần thưởng đã cắt sẽ chơi kém hơn theo điểm gốc hay không thì **không rút ra được từ trang chiếu (L01-5-02)**. Em nhớ ở L01-4-06 rằng đánh giá một chính sách còn phải xét lợi tức kỳ vọng.

#### e. Ghép ảnh, học phi mô hình và thăm dò — L01-5-03

**Ý tưởng.** Dùng lịch sử quan sát để nhận biết chuyển động, rồi học cách chọn lệnh thông qua phản hồi của trò chơi.

Em có thể kể lại cách chơi ở mức khái niệm:

1. Nhận ảnh màn hình gần nhất.
2. Ghép với ba ảnh trước để nhận biết bóng đang di chuyển như thế nào.
3. Chọn một lệnh điều khiển.
4. Trình giả lập thực hiện lệnh và trả ảnh mới cùng mức thay đổi điểm.
5. Dùng phần thưởng đã cắt để học từ kết quả của lệnh vừa chọn.

Một ảnh riêng lẻ cho em biết vị trí bóng nhưng chưa cho biết hướng chuyển động. Nhìn bốn ảnh liên tiếp, em thấy bóng đi sang phải và lên trên.

DQN thuộc loại phi mô hình vì nó học từ các lần tương tác mà không mô phỏng trước kết quả của các lệnh. Điều này khác với AlphaGo ở L01-4-13, nơi tác tử có thể dùng luật cờ vây để xét trước.

Việc có trình giả lập để thực hiện lệnh chưa đủ để kết luận rằng tác tử đang lập kế hoạch bằng mô hình.

Em cũng hiểu vì sao cần thử lệnh khác. Nếu luôn chọn lệnh hiện được đánh giá cao nhất, em có thể bỏ qua một lệnh tốt hơn mà mình chưa có đủ kinh nghiệm để đánh giá.

Bốn thành phần trong bài tập là:

- Tác tử là chương trình chơi dùng DQN.
- Môi trường là trò chơi trong trình giả lập.
- Hành động là lệnh điều khiển trò chơi.
- Phần thưởng khi học là mức thay đổi điểm đã qua phép cắt.

Các lệnh hợp lệ cụ thể **không rút ra được từ trang chiếu (L01-5-03)**. Em đoán có thể điều khiển thanh đỡ sang trái hoặc sang phải, nhưng hình chưa biểu diễn khả năng điều khiển ấy.

### 1.3. Các công thức và quan hệ định lượng

#### L01-5-01 — Lợi tức của một lượt InstructGPT

\[
G_1=0,\qquad G_0=R_1+G_1=R_1.
\]

- \(O_0\) là câu lệnh mô hình nhận lúc bắt đầu.
- \(A_0\) là câu trả lời mô hình lựa chọn.
- \(R_1\) là điểm chấm nhận được sau câu trả lời.
- \(G_1\) là tổng phần thưởng còn nhận được sau mốc kết thúc, nên bằng 0.
- \(G_0\) là tổng phần thưởng từ đầu lượt, bằng đúng điểm chấm duy nhất.

Em dùng hệ thức truy hồi đã học ở L01-3-07. Lợi tức ban đầu bằng phần thưởng vừa nhận cộng với phần còn lại. Vì lượt đã kết thúc nên phần còn lại bằng không.

Quan hệ «điểm b > a» cho em biết câu b được xếp cao hơn câu a. Giá trị cụ thể của điểm chấm **không rút ra được từ trang chiếu (L01-5-01)**. Tuy nhiên, em không cần biết giá trị ấy để giải thích vì sao lợi tức bằng phần thưởng trong lượt này.

#### L01-5-02 — Phép cắt và lợi tức khi học

Em hiểu quy tắc trên hình như sau:

- Mức thay đổi điểm dương được chuyển thành \(+1\).
- Mức thay đổi điểm bằng 0 được giữ bằng \(0\).
- Mức thay đổi điểm âm được chuyển thành \(-1\).

Với hai lượt minh họa, em tính lại được:

\[
\begin{aligned}
\text{Lượt A:}\quad &200 \longrightarrow G=1,\\
\text{Lượt B:}\quad &10+10+10=30
\longrightarrow G=1+1+1=3.
\end{aligned}
\]

Điểm gốc của A cao hơn B vì \(200>30\). Lợi tức khi học của B cao hơn A vì \(3>1\).

Ở đây \(G\) là lợi tức tính từ đầu lượt, tức \(G_0\) theo ký hiệu đã học.

Kết quả này cho em một phản ví dụ đối với nhận định rằng cắt thưởng luôn giữ nguyên thứ tự đánh giá các lượt chơi.

#### L01-5-03 — Các mốc thời gian của quan sát

Các nhãn \(t-3,t-2,t-1,t\) lần lượt chỉ ba thời điểm trước và thời điểm hiện tại.

Em dùng thứ tự thời gian để so sánh vị trí của cùng một quả bóng qua các ảnh. Chính sự thay đổi vị trí giúp em nhận ra hướng chuyển động.

Em chưa có căn cứ để kết luận rằng bốn ảnh luôn khôi phục đầy đủ trạng thái của mọi trò chơi. Hình chỉ cho thấy lịch sử giúp bổ sung thông tin trong tình huống đang xét.

---

## 2. Đánh giá chung sau chỉnh sửa

**Bản sửa đã giải quyết tốt phần lớn các vấn đề chính của vòng trước.** Ba thay đổi có giá trị sư phạm rõ nhất là:

1. **L01-5-01:** sinh viên phân biệt được việc học bộ chấm với việc sử dụng bộ chấm.
2. **L01-5-02:** sinh viên đọc được trực tiếp cả hai tổng điểm gốc, hai lợi tức và đầy đủ ba trường hợp của phép cắt.
3. **L01-5-03:** lịch sử quan sát được tổ chức thành các lớp hình, tạo điều kiện để sinh viên tự phát hiện thông tin bị thiếu.

Mạch đã thực hiện tốt vai trò vận dụng kiến thức của ba mạch trước. Sinh viên có thể dùng cùng một khung phân tích cho mô hình ngôn ngữ và trò chơi Atari.

**Điểm còn yếu nhất vẫn là L01-5-02.** Trang này đã chứng minh rất tốt rằng phép cắt có thể đảo thứ tự hai lượt chơi. Tuy nhiên, sinh viên vẫn phải tự nối kết quả ấy với câu hỏi quan trọng hơn về việc lựa chọn phần thưởng để đánh giá chính sách.

Đó cũng là chỗ đáng đầu tư nhất trong vòng sửa tiếp theo.

## 3. Đối chiếu các đề xuất của lần nhận xét trước

### L01-5-00 — Trang tiêu đề mạch

- **Giữ bốn cụm từ khóa — Đã thực hiện tốt.** Các cụm từ khóa phản ánh đúng nội dung được triển khai.
- **Thống nhất thuật ngữ với bảng phân loại — Đã thực hiện hoàn toàn.** «Hành vi người dùng» và «sở thích con người» hiện xuất hiện nhất quán ở L01-5-00 và L01-5-02.

Trang này đã đáp ứng đúng vai trò theo NT-RL-18. Không cần sửa bố cục hoặc thêm dòng dẫn.

### L01-5-01 — InstructGPT

- **Hiện khung nhận diện trước khi điền ví dụ — Đã thực hiện rất tốt.** Mô tả lớp nền trong `mach.md` cho thấy đủ bốn tên tổng quát. Trên ảnh cuối, các tên tổng quát vẫn được giữ bên cạnh nội dung cụ thể. Cách này giúp sinh viên đối chiếu trực tiếp khái niệm với ví dụ.
- **Tách dữ liệu so sánh khỏi bộ chấm — Đã thực hiện rất tốt.** Biểu tượng người chọn a/b được đưa ra ngoài khối bộ chấm. Mũi tên nét đứt và nhãn «học từ so sánh» thể hiện đúng quan hệ.
- **Làm mờ phần người so sánh khi bắt đầu tương tác — Đã thực hiện.** Hình cuối cho thấy hai hoạt động có vai trò riêng biệt. Mức độ làm mờ hiện hơi mạnh.
- **Nêu bộ chấm học từ trước và được giữ cố định — Đã thực hiện hoàn toàn.** Câu đầu trang giải quyết đúng chỗ sinh viên phải đoán ở vòng trước.
- **Giải thích vì sao câu trả lời mẫu là nhãn — Đã thực hiện tốt.** Phi ví dụ hiện có cả đối tượng lẫn lý do.
- **Giữ trục thời gian và hệ thức lợi tức — Đã thực hiện tốt.** Đây vẫn là phần trực quan hiệu quả nhất của trang.

Đây là trang tiến bộ rõ nhất của bản sửa.

### L01-5-02 — So sánh cách chọn phần thưởng

- **Hiện hai tổng điểm gốc 200 và 30 — Đã thực hiện hoàn toàn.** Sinh viên không còn phải tự cộng để xác định thứ tự ban đầu.
- **Bổ sung trường hợp điểm không đổi — Đã thực hiện hoàn toàn.** Quy tắc cắt hiện đủ ba trường hợp.
- **Gộp ô «kết quả» cho TD-Gammon và AlphaGo — Đã thực hiện tốt.** Sinh viên có thể nhận ra hai hệ thống dùng chung nguồn nhưng khác cách mã hóa.
- **Thống nhất tên các nguồn phần thưởng — Đã thực hiện hoàn toàn.**
- **Đổi câu hỏi sang kiểm tra thứ tự hai lượt — Đã thực hiện tốt.** Câu hỏi hiện tại đi đúng trọng tâm của phản ví dụ.
- **Đổi «điểm cắt» thành «thưởng đã cắt» — Chưa thực hiện.** Cụm «điểm cắt» vẫn có thể bị hiểu thành một ngưỡng điểm.
- **Khoanh riêng tổng 200 và lợi tức 3 — Chưa thực hiện.** Khung vàng hiện bao cả hai kết quả sau cắt, nên chưa biểu diễn trực tiếp việc đổi vị trí đứng đầu.
- **Dành thêm diện tích cho hình — Chưa thực hiện.** Hình vẫn nằm trong vùng nhỏ phía dưới bên trái.
- **Phân biệt thứ tự hai lượt với thứ tự chính sách — Chưa thực hiện.** Lời giải hiện chỉ nêu lại kết quả so sánh A/B.
- **Làm nổi lần lượt hàng InstructGPT và DQN — Chưa thấy trong mô tả trình chiếu.** Bảng chưa thể hiện rõ sự chuyển tiếp từ ví dụ trước sang phép cắt.
- **Bảo đảm câu hỏi xuất hiện trước kết quả — Chưa xác nhận được.** `mach.md` vẫn đặt mô tả lớp kết quả ngay sau lớp ô trống, trước dấu ⟨bấm 2⟩ của câu hỏi. Cần kiểm tra thứ tự thực tế của các lớp hình.

Không cần khôi phục đề xuất so sánh đại số hai cách mã hóa thắng thua. Việc này phù hợp hơn với nội dung đã có ở L01-6-03 và L01-6-04.

### L01-5-03 — Bài tập Atari

- **Cho xem khung cuối trước lịch sử — Đã thực hiện theo mô tả lớp hình.** Đây là cách tổ chức phù hợp để kiểm tra sự khác biệt giữa trạng thái với quan sát.
- **Hiện ngoặc ghép ảnh sau các khung — Đã thực hiện theo mô tả.**
- **Sửa câu mô tả trình giả lập — Đã thực hiện hoàn toàn.** Câu «Sau mỗi lệnh, trình giả lập trả ảnh và mức thay đổi điểm» chính xác và tự nhiên hơn.
- **Giữ câu hỏi nhận diện đúng bốn thành phần, giữ cụm «khi học» — Đã thực hiện tốt.**
- **Bổ sung dấu hiệu điều khiển thanh đỡ — Chưa thực hiện.** Đây là cải thiện nhỏ nhưng hữu ích cho sinh viên chưa từng chơi trò này.
- **Giữ nguồn Mnih và cộng sự (2015) — Đã thực hiện tốt.**

Trong bốn ưu tiên sửa tối thiểu của vòng trước, ba việc đã được xử lý về nội dung hoặc cấu trúc hình. Việc còn thiếu là nêu giới hạn của suy luận từ hai lượt chơi sang chính sách ở L01-5-02.

---

## 4. Những điểm còn cần sửa, theo thứ tự ưu tiên

### 4.1. L01-5-02 — Đưa kết luận từ hai lượt chơi đến bài toán đánh giá chính sách

**Tiêu chí bị trừ — Từ lý thuyết đến thuật toán.**

Hiện tại, trang kết thúc bằng:

> Lời giải: không: sau cắt B hơn, điểm gốc A hơn.

Câu này đúng. Nhưng sau khi đọc xong, sinh viên có thể dừng ở nhận xét rằng phép cắt làm thay đổi thứ tự hai con số.

Điều đáng học hơn là giới hạn của kết luận đó.

Hai lượt A và B đủ để bác bỏ phát biểu rằng phép cắt luôn giữ thứ tự mọi lượt chơi. Chúng chưa cung cấp phân phối các diễn biến của từng chính sách, nên chưa đủ để kết luận chính sách nào tốt hơn.

Sinh viên đã có đủ kiến thức để hiểu sự phân biệt này:

- L01-3-09 cho biết cần nhiều diễn biến để đánh giá một lựa chọn.
- L01-4-06 định nghĩa giá trị bằng lợi tức kỳ vọng.
- L01-5-02 cho thấy việc biến đổi phần thưởng có thể thay đổi thứ tự các lượt.
- L01-6-02 sẽ đặt điều kiện để lợi tức kỳ vọng xếp chính sách đúng theo mục tiêu.

Chỉ cần thay lời giải hiện tại bằng:

> **Câu hỏi:** Cắt thưởng có giữ thứ tự hai lượt?
>
> **Lời giải:** Không. Xếp chính sách cần xét lợi tức kỳ vọng.

Phần hình đảm nhiệm việc cho thấy A hay B lớn hơn theo từng thước đo.

Cách sửa này giúp sinh viên nhận ra một bài toán con cụ thể: **làm thế nào kiểm tra phần thưởng được chọn có khiến tác tử ưu tiên đúng chính sách mong muốn?**

Không cần đưa thêm công thức kỳ vọng hay gọi tên bài sau.

### 4.2. L01-5-02 — Làm cho hình tự biểu diễn sự đảo thứ tự

**Tiêu chí bị trừ — Trực quan hóa.**

Hình hiện tại đã đủ dữ liệu nhưng còn một nghịch lý về bố cục. Phần quan trọng nhất của trang lại là phần nhỏ nhất.

Ở ảnh 1600 × 900, toàn bộ hình A/B chỉ chiếm khoảng 580 pixel chiều ngang. Trong khi đó, hộp câu hỏi và lời giải chiếm gần hết phần còn lại phía dưới bảng.

Sinh viên phải đọc các số nhỏ, xác định hai thứ tự rồi nhìn sang phải để kiểm tra bằng lời giải.

#### Đề xuất hình

Giữ bảng phía trên. Bên dưới dành phần lớn chiều ngang cho hai hàng A và B, với ba vùng thẳng cột.

**Vùng bên trái — Điểm gốc khi đánh giá**

- Hàng A có một ô +200, tổng **200**.
- Hàng B có ba ô +10, tổng 30.
- Khoanh nổi tổng 200.

**Vùng giữa — Phép cắt**

- Một khối chung cho cả hai hàng.
- Giữ nhãn «cùng thang mọi trò».
- Giữ ba trường hợp dương thành +1, không thành 0, âm thành −1.

**Vùng bên phải — Lợi tức khi học**

- Hàng A có một ô +1, kết quả \(G_0=1\).
- Hàng B có ba ô +1, kết quả \(G_0=3\).
- Khoanh nổi kết quả 3.

Hai vòng khoanh nằm ở hai hàng khác nhau sẽ truyền đạt ngay kết luận đảo thứ tự. Có thể dùng cùng màu vàng và cùng kiểu viền để thể hiện cùng ý nghĩa «lớn hơn trong cột này».

Đặt câu hỏi và lời giải thành hai dòng ngắn dưới hình, hoặc cho lời giải thay thế vị trí câu hỏi ở lượt bấm cuối.

Việc quan trọng nhất là **bỏ khung vàng bao chung cả hai lợi tức**, vì khung đó hiện chỉ nhấn mạnh khu vực kết quả mà chưa nhấn mạnh kết quả so sánh.

#### Trình tự xuất hiện đề nghị

- ⟨bấm 1⟩ Hiện hai lượt gốc, quy tắc cắt và hai ô kết quả trống.
- ⟨bấm 2⟩ Hiện câu hỏi, để sinh viên dự đoán.
- ⟨bấm 3⟩ Điền kết quả, khoanh 200 và 3, hiện lời giải.

Nếu bản trình chiếu thực tế đã có thứ tự này thì giữ nguyên. Tôi không trừ điểm riêng vì chưa kiểm chứng được thời điểm xuất hiện của lớp kết quả.

### 4.3. L01-5-01 — Cho thấy bộ chấm đánh giá câu trả lời theo câu lệnh

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Trực quan hóa.**

Sau khi sửa, sinh viên đã phân biệt được lúc học bộ chấm và lúc dùng bộ chấm. Tuy nhiên, sơ đồ còn một chi tiết khiến em có thể hiểu chưa đầy đủ.

Mũi tên câu lệnh đi sang mô hình ngôn ngữ. Mũi tên câu trả lời đi vào bộ chấm. Không có đường nối từ câu lệnh tới bộ chấm.

Từ đó, em có thể kể rằng bộ chấm chỉ đọc câu trả lời rồi quyết định câu trả lời ấy hay hay dở.

Trong thực tế, một câu trả lời có thể phù hợp với câu lệnh này nhưng không phù hợp với câu lệnh khác. Mô hình phần thưởng trong InstructGPT nhận cả câu lệnh và câu trả lời, như mô tả tại [Ouyang và cộng sự (2022), mục 3.5](https://arxiv.org/pdf/2203.02155).

**Đề xuất hình:**

- Giữ nguyên hai khối tác tử và môi trường.
- Từ ô «câu lệnh» bên trong môi trường, thêm một mũi tên ngắn đi thẳng xuống ô «bộ chấm đã học».
- Giữ mũi tên câu trả lời từ tác tử đi vào bộ chấm.
- Giữ mũi tên điểm chấm đi ra.
- Ở hình người so sánh, đặt hai thẻ a và b dưới cùng một nhãn «cùng câu lệnh».
- Đổi «điểm b > a» thành «điểm b > điểm a».

Như vậy, chỉ bằng một đường nối, sinh viên có thể kể được bộ chấm nhận thông tin gì, đánh giá điều gì và trả về gì.

Đây là sự hoàn thiện của chính ví dụ hiện có, không đưa thêm khái niệm mới.

### 4.4. L01-5-01 — Giữ cho phần học từ so sánh đọc được ở trạng thái cuối

**Tiêu chí bị trừ — Trực quan hóa.**

Việc làm mờ hình người so sánh là một lựa chọn sư phạm tốt. Nó cho biết hoạt động này đã diễn ra trước lượt tương tác đang được minh họa.

Tuy nhiên, trên ảnh cuối, biểu tượng người, hai câu trả lời, dấu chọn và dòng «học từ so sánh» đều rất nhạt. Sinh viên xem lại ảnh hoặc bản xuất PDF có thể bỏ sót chính phần giải thích nguồn gốc của bộ chấm.

Nên giữ:

- Mũi tên nét đứt thể hiện dữ liệu đã dùng để học.
- Độ tương phản thấp hơn sơ đồ tương tác.
- Dấu chọn b và hai nhãn giải thích đủ đậm để đọc được từ cuối lớp.

Có thể làm mờ nền và đường viền nhưng giữ chữ ở mức xám đậm vừa phải.

Ngoài ra, câu đầu trang có thể viết tự nhiên hơn:

> Bộ chấm học từ so sánh, rồi được giữ cố định.

Khung màu xanh đã thể hiện nó thuộc môi trường. Nếu muốn tiếp tục nhấn mạnh ranh giới theo quyền điều khiển, giữ nguyên nội dung hiện tại cũng hợp lý.

Dòng cuối có thể bỏ nhãn «Phi ví dụ:» và giữ nguyên câu:

> Câu trả lời mẫu là nhãn vì chỉ cách trả lời.

Cách này giữ đủ chức năng phi ví dụ và phù hợp danh sách nhãn văn phong được phép.

### 4.5. L01-5-01 → L01-5-02 — Dẫn từ một ứng dụng sang phân loại các nguồn thưởng

**Tiêu chí bị trừ — Mạch dẫn dắt.**

Bản sửa đã khắc phục chỗ lệch trình tự giữa khung khái niệm và ví dụ ở L01-5-01. Tuy nhiên, khi chuyển sang L01-5-02, sinh viên vừa học xong InstructGPT lại gặp ngay TD-Gammon ở hàng đầu của bảng.

Em phải tự tìm InstructGPT ở hàng cuối để nhận ra bảng đang khái quát hóa điều vừa học.

Có thể giữ nguyên thứ tự các hàng và thay cách làm nổi:

1. Khi mở L01-5-02, làm nổi hàng InstructGPT.
2. Hiện hoặc làm đậm các hàng còn lại để sinh viên nhận ra những nguồn thưởng khác.
3. Làm nổi chung hai hàng TD-Gammon và AlphaGo trong thời gian ngắn để thấy cùng nguồn nhưng khác cách mã hóa.
4. Chuyển phần nhấn mạnh sang DQN khi hiện hình cắt thưởng.

Cách tổ chức này tạo ra một trình tự dễ theo dõi:

**Ví dụ vừa học → phân loại nguồn → khác biệt trong cách mã hóa → hệ quả của một phép biến đổi.**

Không cần thêm câu dẫn hoặc thêm trang.

### 4.6. L01-5-02 — Phân biệt điểm trò chơi với phần thưởng dùng để học

**Tiêu chí bị trừ — Hiểu trực quan thuật toán.**

Cụm «điểm cắt» trong hàng DQN vẫn còn mơ hồ. Một sinh viên chưa biết thuật ngữ có thể hiểu đây là mức điểm cần vượt qua.

Ngoài ra, «điểm số» có thể được hiểu là tổng điểm đang hiển thị trên màn hình, trong khi hình đang biến đổi từng mức thay đổi điểm.

Đề nghị thay ba ô của hàng DQN bằng:

> DQN | thay đổi điểm | thưởng đã cắt

Đồng thời, đổi nhãn cột trái của hình thành «điểm khi đánh giá» và giữ nhãn cột phải «lợi tức khi học».

Sự đối xứng này đặc biệt có ích vì L01-3-09 đã giới thiệu DQN khi đánh giá bằng điểm gốc. Sinh viên sẽ nhận ra cùng một hệ thống có thể dùng các đại lượng khác nhau khi học và khi đánh giá.

### 4.7. L01-5-03 — Cho sinh viên thấy điều khiển nào có thể được lựa chọn

**Tiêu chí liên quan — Hiểu trực quan thuật toán, Trực quan hóa. Đây là tinh chỉnh nhỏ.**

Bốn ảnh hiện tại thể hiện tốt chuyển động của bóng. Việc giữ nguyên vị trí thanh đỡ qua bốn khung cũng giúp sinh viên tập trung vào thông tin cần tìm.

Nhưng với sinh viên chưa từng chơi trò này, hình chưa cho biết vật nào được điều khiển.

Có thể thêm hai mũi tên nhỏ, hướng trái và phải, nằm ngang bên cạnh thanh đỡ ở khung cuối. Hai mũi tên mang màu của tác tử, khác màu quả bóng.

Nên để dấu hiệu điều khiển xuất hiện sau khi sinh viên đã quan sát riêng ảnh cuối và suy nghĩ về câu (a).

Cách này giúp sinh viên phân biệt:

- Chuyển động của bóng thuộc diễn biến môi trường.
- Lệnh điều khiển thanh đỡ là một lựa chọn của tác tử.

Không cần liệt kê đầy đủ tập hành động, cũng không cần đưa đáp án câu (c) lên trang.

---

## 5. Đánh giá theo khung trình bày khái niệm

### L01-5-01 — Bốn thành phần và phần thưởng học từ sở thích

Trang đã đáp ứng khá đầy đủ khung GC-RL-23 và NT-RL-19.

- **Định nghĩa:** khung bốn thành phần xuất hiện trước nội dung cụ thể, kế thừa các định nghĩa ở mạch 2.
- **Ví dụ:** InstructGPT được điền vào đúng các vị trí.
- **Phi ví dụ:** câu trả lời mẫu là nhãn, có lý do rõ ràng.
- **Tính chất:** một quyết định trong lượt dẫn tới lợi tức bằng phần thưởng duy nhất.
- **Liên hệ thực tế:** bộ chấm được học từ so sánh của con người.
- **Phân loại:** nguồn thưởng từ sở thích được đặt trong bảng ở trang tiếp theo.

Không cần thêm một trang định nghĩa riêng.

### L01-5-02 — Lựa chọn và biến đổi phần thưởng

Trang chứa hai mức kiến thức liên quan chặt chẽ:

- Phân loại các nguồn tín hiệu đã gặp.
- Phép cắt phần thưởng và hệ quả của nó.

Phân loại chủ yếu tổ chức lại kiến thức từ L01-2-11, L01-3-09 và L01-4-13. Phép cắt là phép biến đổi mới được giới thiệu trên trang này.

Quy tắc ba trường hợp đóng vai trò định nghĩa bằng hình. Hai lượt A/B vừa là ví dụ áp dụng vừa là phản ví dụ đối với tính chất bảo toàn thứ tự.

Về mặt khái niệm, đây là cách sử dụng rất hiệu quả một hình duy nhất.

Phần còn thiếu là nêu rõ phạm vi của kết luận và làm nổi quan hệ giữa nguồn tín hiệu với cách chuyển thành phần thưởng.

### L01-5-03 — Vận dụng các khái niệm đã biết

Trang bài tập huy động đồng thời:

- Trạng thái và quan sát ở L01-2-06.
- Vai trò của lịch sử khi quan sát thiếu ở L01-2-07.
- Có mô hình và phi mô hình ở L01-4-13.
- Thăm dò và khai thác ở L01-4-15.
- Phần thưởng khi học ở L01-5-02.

Thứ tự ba câu hợp lý. Sinh viên bắt đầu từ thứ mình nhìn thấy, suy ra thông tin còn thiếu, xác định cách học rồi quay về khung bốn thành phần.

Không cần bổ sung lời giải trên mặt trang.

## 6. Mạch dẫn dắt và các bài toán con

### 6.1. Vai trò của mạch 5 trong toàn bài

Sau chỉnh sửa, mạch có thể được kể lại bằng chuỗi sau:

**Nhận diện bốn thành phần → tìm nguồn phần thưởng → xem cách chuyển nguồn thành số → kiểm tra hệ quả của cách chuyển → vận dụng vào ứng dụng mới.**

Chuỗi này phù hợp với mục tiêu «Mô tả một ứng dụng bằng bốn thành phần» ở L01-1-04.

Điểm đáng ghi nhận là mạch đã sử dụng lại nhiều ứng dụng từng xuất hiện, nhưng mỗi lần sử dụng có nhiệm vụ mới:

- InstructGPT ở L01-2-11 giúp nhận diện tác tử và môi trường. Đến L01-5-01, sinh viên thấy thêm nguồn gốc của bộ chấm và lợi tức của cả lượt.
- DQN ở L01-3-09 giúp phân biệt phần thưởng và lợi tức khi đánh giá. Đến L01-5-02, sinh viên thấy hệ quả của việc biến đổi phần thưởng khi học.
- DQN ở L01-4-13 minh họa phi mô hình. Đến L01-5-03, sinh viên phải tự giải thích đặc điểm đó từ cách hệ thống tương tác.

Đây là sự lặp lại có mục đích, có lợi cho sinh viên mới học.

### 6.2. Từ khái niệm đến bài toán con

Theo cách chấm dành cho Bài 01, có bốn câu hỏi mà sinh viên nên nhận ra sau mạch này.

**L01-5-01 — Học phần thưởng.** Khi con người dễ so sánh hai kết quả hơn là tự viết quy tắc cho điểm, làm sao học được một bộ chấm?

Bản sửa đã gợi được câu hỏi này khá rõ qua hình người so sánh và bộ chấm đã học. Đây là tiền đề tốt cho nội dung học từ sở thích được nêu ở L01-6-09.

**L01-5-02 — Biểu diễn mục tiêu.** Làm sao biết việc tối đa hóa lợi tức kỳ vọng có khiến tác tử ưu tiên đúng kết quả mong muốn?

Đây là bài toán con còn thiếu liên kết trực tiếp nhất. Phản ví dụ A/B đã tạo đủ động cơ, nhưng lời giải chưa đưa sinh viên tới ranh giới giữa đánh giá lượt và đánh giá chính sách.

**L01-5-03(a) — Biểu diễn thông tin để ra quyết định.** Khi quan sát hiện tại thiếu thông tin, cần giữ lại phần nào của lịch sử?

Bốn khung hình trả lời rất tốt ở mức trực quan. Sinh viên thấy được một lý do cụ thể để sử dụng quá khứ.

**L01-5-03(b) — Học từ tương tác.** Khi không xét trước được kết quả và chỉ nhận phản hồi của lệnh đã chọn, làm sao phát hiện những lệnh tốt hơn?

Câu hỏi hiện tại đã gợi đúng nhu cầu thăm dò. Không cần đưa thêm một quy tắc chọn hành động cụ thể.

## 7. Phương án sửa tối thiểu

Theo các tệp được cung cấp, toàn bài có **72 trang, 7 mạch**. Nên giữ nguyên bốn trang của mạch 5.

Nếu chỉ thực hiện một vòng sửa ngắn, tôi đề nghị tập trung vào bốn thay đổi sau, theo thứ tự ưu tiên.

1. **L01-5-02:** thay lời giải bằng «Không. Xếp chính sách cần xét lợi tức kỳ vọng.»
2. **L01-5-02:** thay khung vàng chung bằng hai vòng khoanh riêng ở 200 và 3, đổi «điểm cắt» thành «thưởng đã cắt», bảo đảm kết quả xuất hiện sau câu hỏi.
3. **L01-5-01:** thêm đường nối từ câu lệnh xuống bộ chấm và giữ phần so sánh a/b đủ tương phản khi xem lại.
4. **L01-5-02:** làm nổi hàng InstructGPT trước, sau đó chuyển trọng tâm sang DQN.

Nếu còn thời gian, bổ sung hai mũi tên điều khiển ở L01-5-03.

Các thay đổi này chủ yếu sử dụng lại diện tích, đường nối, nhãn và lượt bấm hiện có. Không cần thêm ví dụ tính tay, công thức lý thuyết hoặc giảm cỡ chữ. Các phương án câu chữ là phương án thay thế, cần kiểm tra lại mật độ bằng `deck_lint.py` trên bản nguồn sau khi sửa.

## 8. Câu hỏi cho tác giả

Không có vấn đề nào bắt buộc phải thay đổi luật cố định của học phần để giải quyết.

Tôi không trừ điểm vì thiếu dòng dẫn ở L01-5-00, thiếu thuật toán, thiếu lời giải trên trang bài tập hay thiếu phép tính bằng một điểm chấm giả định của InstructGPT. Giá trị cụ thể của điểm chấm không cần thiết để giải thích đẳng thức lợi tức một bước, và L01-5-02 đã cung cấp đủ ví dụ định lượng cho phép biến đổi được giới thiệu trong mạch.

## 9. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 9 | Mốc 9. L01-5-00 đến L01-5-03 cho phép kể lại đầy đủ việc cần làm, lý do cần quan tâm tới cách chọn thưởng và đích vận dụng vào một ứng dụng mới. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9. Sinh viên đã giải thích được hai giai đoạn của bộ chấm, phép cắt và ghép ảnh, còn phải suy đoán đầu vào đầy đủ của bộ chấm ở L01-5-01. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9. L01-5-01 đã có khung khái niệm trước ví dụ, còn chỗ chuyển từ InstructGPT sang bảng phân loại ở L01-5-02 chưa được thể hiện trực tiếp. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9. Hình đã mang các ý chính, nhưng phần so sánh ở L01-5-01 quá nhạt và hình L01-5-02 chưa làm nổi trực tiếp hai kết quả đứng đầu ở hai hàng khác nhau. |
| Liên kết ví dụ–toán | 9 | Mốc 9. L01-5-01 giải thích được từng số hạng bằng trục thời gian, L01-5-02 đã hiện đủ dữ liệu, quy tắc biến đổi và hai cặp kết quả 200, 30 và 1, 3. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9. Dấu kết thúc ở L01-5-01 giải thích phép rút gọn lợi tức và hai lượt A/B ở L01-5-02 là phản chứng đầy đủ cho việc bảo toàn thứ tự hai lượt. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9. L01-5-01 và L01-5-03 đã dẫn tốt tới học phần thưởng, sử dụng lịch sử và thăm dò, còn L01-5-02 chưa nối rõ hệ quả cắt thưởng với bài toán xếp chính sách theo lợi tức kỳ vọng. |
