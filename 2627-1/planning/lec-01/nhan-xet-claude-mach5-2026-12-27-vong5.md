# Nhận xét của Claude CLI (thay Codex): mạch 5 "Ứng dụng của Học tăng cường", Bài 01 (2026-12-27)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `d757d5e`; 4 trang (L01-5-00, L01-5-01, L01-5-02, L01-5-03).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-27-vong4.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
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
# Nhận xét sau chỉnh sửa: mạch 5 "Ứng dụng của Học tăng cường" (L01-5-00 đến L01-5-03)

Tôi đã đọc bốn ảnh trong `trang/` rồi đối chiếu với `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`.

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Em đã học vòng tương tác, phần thưởng, lợi tức, chính sách và mô hình trên Tic-tac-toe. Mạch này cho em thử khung đó trên các hệ thống thật. Nó cũng cho thấy phần thưởng do người thiết kế chọn, và một cách chọn hợp lý (cắt thưởng) vẫn có thể đảo thứ tự giữa các lượt. Thứ tự của mạch là: điền bốn thành phần cho InstructGPT (L01-5-01), xếp năm hệ thống theo nguồn thưởng, xem phép cắt thưởng của DQN đảo thứ tự hai lượt (L01-5-02), rồi tự phân tích DQN trên Atari (L01-5-03).

Vì sao cần học phần này: bìa (dòng "cắt thưởng có thể đảo thứ tự hai lượt") và lời giải ở L01-5-02 cho em thấy cách chọn thưởng có hệ quả, nên phải kiểm lại. Em rút ra được ý này từ mặt trang.

### 1.2. Các khái niệm

**a. Mô tả một ứng dụng bằng bốn thành phần (L01-5-01)**
- *Ý tưởng:* điền bốn ô có huy hiệu: ai chọn (1), ai phản hồi (2), chọn gì (3), nhận đánh giá gì (4).
- *Từng bước:* môi trường đưa câu lệnh cho mô hình ngôn ngữ. Mô hình chọn một câu trả lời. Bộ chấm đọc câu lệnh (mũi tên lục ngắn) và câu trả lời, rồi trả điểm. Lượt kết thúc.
- *Ví dụ:* tác tử là mô hình ngôn ngữ. Môi trường gồm câu lệnh và bộ chấm đã học. Hành động là câu trả lời A₀. Phần thưởng là điểm chấm R₁.
- *Vì sao bộ chấm thuộc môi trường:* bộ chấm "được giữ cố định", nên tác tử không đổi được nó. Em nối được với quy tắc "ranh giới theo quyền điều khiển" ở L01-2-01 và L01-2-12.
- *Phi ví dụ:* câu trả lời mẫu là nhãn, vì nó chỉ ra cách trả lời chứ không chấm câu trả lời đã chọn. Phi ví dụ này khớp L01-2-09.
- *Chỗ phải đoán:* hai mũi tên kia đều có tên tổng quát (hành động, phần thưởng), riêng mũi tên "câu lệnh O₀" thì không. Em không chắc quan sát có phải thành phần thứ năm không. Đây là chỗ nhỏ.

**b. Phần thưởng học từ sở thích con người (L01-5-01)**
- *Ý tưởng:* người chọn câu trả lời tốt hơn trong hai câu. Bộ chấm học để cho câu được chọn điểm cao hơn, rồi bị đóng băng.
- *Rút ra được:* câu trên trang "Bộ chấm học từ so sánh, rồi được giữ cố định".
- *Chỗ không đọc được:* ở trạng thái cuối, hình người, thẻ a, b, dấu chọn và dòng "điểm b > / điểm a" nhạt gần như trắng. Dòng này còn bị ngắt làm hai. So sánh cái gì với cái gì, và hai câu a, b có trả lời cùng một câu lệnh không: **không rút ra được từ trang chiếu (L01-5-01)** nếu xem trên máy chiếu hay bản PDF.

**c. Nguồn và cách mã hóa phần thưởng (L01-5-02)**
- *Ý tưởng:* người thiết kế chọn nguồn thông tin (kết quả, thay đổi điểm, hành vi người dùng, sở thích con người), rồi chọn cách đổi nguồn đó thành số.
- *Ví dụ:* ô "kết quả" gộp hai hàng TD-Gammon và AlphaGo. Cùng một nguồn có hai cách mã hóa: 1/0 và 1/−1.
- *Chỗ phải đoán:* vì sao các hàng xếp theo thứ tự này? Em đoán là đi từ thưởng đo được trực tiếp tới thưởng phải học, nhưng trang không chỉ ra. Từ InstructGPT ở trang trước sang hàng đầu TD-Gammon cũng không có dấu nối. Em chỉ nhận ra bảng đang khái quát trang trước khi đọc tới hàng cuối.

**d. Cắt phần thưởng (L01-5-02)**
- *Ý tưởng:* đưa mọi mức thay đổi điểm về cùng một thang ("cùng thang mọi trò").
- *Từng bước:* lấy từng lần đổi điểm. Dương thành +1, bằng 0 giữ 0, âm thành −1. Cộng trong lượt để được lợi tức khi học, rồi so với tổng điểm khi đánh giá.
- *Ví dụ:* A có một lần +200, B có ba lần +10. Theo điểm thì A hơn (vòng vàng ở 200). Sau khi cắt thì B hơn (vòng vàng ở G₀ = 3). Thứ tự đảo.
- *Vì sao quan trọng:* lời giải mới nói "cần kiểm thưởng đã cắt có xếp chính sách như điểm". Em đã thấy vế so sánh: thưởng đã cắt đặt cạnh điểm khi đánh giá. Đây là bài toán con mà mạch 6 giải (L01-6-02).
- *Còn phải đoán:*
  - "mọi trò" là những trò nào? Trang này không nói DQN là một tác tử học nhiều trò Atari. Em chỉ đoán ra khi sang L01-5-03.
  - Hình nói về hai **lượt**, lời giải nói về **chính sách**. Em phải tự nối: chính sách được xếp theo lợi tức kỳ vọng (L01-4-06), nên lượt đảo thứ tự thì chính sách cũng có thể đảo. Đây là bước nhảy nhỏ.
  - Không có dấu nào trên trang nối hàng DQN với hình. Em ghép được nhờ chữ "thưởng đã cắt".

**e. Ghép ảnh, phi mô hình, thăm dò (L01-5-03, bài tập)**
- *Ghép ảnh:* một khung cho biết bóng ở đâu, nhưng không cho biết bóng đi hướng nào. Bốn khung cho thấy bóng đi lên và sang phải. Quan sát một khung thiếu hướng đi so với trạng thái, đúng như "lịch sử có thể giúp" ở L01-2-07.
- *Phi mô hình:* câu (b) không còn bị lộ đáp án. Em phải phân biệt trình giả lập (thuộc môi trường) với mô hình (thuộc tác tử, dùng để xét trước, L01-4-10, L01-4-12). Câu hỏi giờ kiểm đúng một phân biệt.
- *Thăm dò:* luôn chọn lệnh đang được ước lượng cao nhất thì có thể không bao giờ biết lệnh khác tốt hơn (L01-4-15).
- *Bốn thành phần:* trả lời được ở mức trừu tượng (hành động là "lệnh", phần thưởng khi học là thưởng đã cắt). Còn lệnh điều khiển vật nào (thanh đỡ hay bóng): **không rút ra được từ trang chiếu (L01-5-03)**.

### 1.3. Công thức

**L01-5-01: G₁ = 0, G₀ = R₁ + G₁ = R₁.**
- R₁ (màu gạch) là điểm bộ chấm trả sau A₀, phần thưởng duy nhất của lượt.
- G₁ = 0 vì sau dấu dừng "kết thúc" không còn thưởng (L01-3-06).
- G₀ dùng hệ thức truy hồi ở L01-3-07: thưởng ngay sau cộng phần còn lại. Phần còn lại bằng 0, nên lợi tức đúng bằng điểm chấm.
- Còn một chỗ đoán nhỏ: dấu dừng không ghi mốc "1".

**L01-5-02: phép cắt và G₀.**
- Lượt A: 200 thành +1, G₀ = 1.
- Lượt B: 30 = 10 + 10 + 10 thành +1 +1 +1, G₀ = 3.
- Chỉ số 0 đã thống nhất với L01-5-01 và L01-3-05. Em kể lại được đủ.

**L01-5-03: t−3, …, t** là bốn mốc liên tiếp. Thứ tự này cho em suy ra hướng chuyển động.

---

## 2. Đối chiếu các đề xuất của lần trước

| Trang | Đề xuất vòng trước | Trạng thái | Đánh giá |
|---|---|---|---|
| L01-5-02 | Lời giải nêu vế so sánh | **Đã làm tốt** | "cần kiểm thưởng đã cắt có xếp chính sách như điểm" nêu đúng bài toán con của L01-6-02. Còn bước nhảy nhỏ từ lượt sang chính sách (3.3). |
| L01-5-02 | G₀ = 1, G₀ = 3 | **Đã làm** | Thống nhất với L01-5-01. |
| L01-5-03 | Bỏ "DQN không mô phỏng trước", viết lại (b) | **Đã làm, tốt hơn đề xuất** | Đề xuất cũ "sao DQN vẫn phi mô hình" gợi sẵn đáp án. Bản của tác giả trung tính hơn mà vẫn đặt cạnh nhau hai thứ "trình giả lập" và "mô hình". |
| L01-5-00 | Thêm từ khóa cắt thưởng; "thay đổi điểm" | **Đã làm** | Năm cụm, khớp bảng. Ý đồ của mạch giờ đọc được ngay từ bìa. |
| L01-5-02 | Tô hàng InstructGPT, nối hàng DQN với hình | **Chưa làm** | Vẫn là chỗ chuyển thiếu dấu nối chính của mạch (3.1). |
| L01-5-02 | Phóng to hình; "dương → +1" chạm viền | **Chưa làm** | Chữ trong hình chỉ cao khoảng một nửa chữ thân trang. Chữ "+1" vẫn chạm cạnh phải khối cắt. |
| L01-5-01 | Phần so sánh a/b đủ tương phản ở trạng thái cuối | **Chưa làm** | Đây là điểm trừ trực quan lớn nhất còn lại (3.2). |
| L01-5-01 | "điểm b > điểm a" một dòng; "cùng câu lệnh"; tên "quan sát" cho mũi tên; mốc "1" | **Chưa làm** | Đều là nhãn ≤ 5 âm tiết, không tốn số đếm. |
| L01-5-03 | Mũi tên điều khiển cạnh thanh đỡ | **Chưa làm** | Câu (c) chỉ trả lời được ở mức "lệnh" (3.4). |

Phần câu chữ đã sửa hết và sửa tốt: lời giải, câu (b), chỉ số và từ khóa. Phần hình và bố cục (dấu nối, tương phản, cỡ hình, mũi tên điều khiển) gần như còn nguyên.

---

## 3. Những điểm còn cần sửa, theo thứ tự ưu tiên

### 3.1. L01-5-01 sang L01-5-02, và trong L01-5-02: dấu nối bằng hình
**Tiêu chí:** Mạch dẫn dắt; Trực quan hóa.

Đề xuất gồm bốn nhãn hình (mỗi nhãn ≤ 5 âm tiết nên không tính vào số đếm) và hai hiệu ứng tô:
- **Mở trang:** tô nền vàng nhạt hàng InstructGPT, cùng màu các ô nội dung ở L01-5-01. Sinh viên thấy ngay bảng đang khái quát ví dụ vừa học.
- **Lượt bấm 1:** bỏ tô hàng InstructGPT. Viền đứt màu gạch quanh ô "thưởng đã cắt" của hàng DQN, cùng kiểu viền với các ô ở cột "lợi tức khi học".
- **Nhãn đầu hình:** đặt "DQN trên Atari" (4 âm tiết) ở góc trên trái hình. Nhãn này vừa nối hình với hàng DQN, vừa cho biết "mọi trò" là những trò nào.
- **Nhãn hàng:** đổi "A", "B" thành "lượt A", "lượt B" để khớp chữ "hai lượt" trong câu hỏi.
- **Tùy chọn:** một mũi tên dọc mảnh bên trái bảng, từ TD-Gammon xuống InstructGPT, nhãn "đo sẵn → phải học" (4 âm tiết). Thứ tự hàng thành một trình tự có lý, và hàng InstructGPT nằm ở đích của mũi tên.

### 3.2. L01-5-01: phần so sánh a/b phải đọc được ở trạng thái cuối
**Tiêu chí:** Trực quan hóa; Hiểu trực quan thuật toán.
- Chỉ làm mờ nền và viền của cụm "người so sánh". Giữ chữ "học từ so sánh", "a", "b", dấu chọn và "điểm b > điểm a" ở xám đậm vừa phải. Ý "chuyện này xảy ra trước lượt" vẫn được thể hiện qua mũi tên nét đứt.
- Đặt "điểm b > điểm a" thành một dòng, dưới hai thẻ.
- Thêm ngoặc nhỏ trên hai thẻ, nhãn "cùng câu lệnh".
- Ghi "quan sát" (không huy hiệu) trên mũi tên, "câu lệnh O₀" dưới, giống hai mũi tên kia. Sinh viên thấy quan sát là tín hiệu của vòng tương tác (L01-2-04), còn bốn huy hiệu là bốn thành phần.
- Ghi "1" dưới dấu dừng của trục thời gian.
- Trang đang khoảng 28/30 âm tiết. Mọi nhãn trên đều ≤ 5 âm tiết nên không đổi số đếm.

### 3.3. L01-5-02: làm rõ "đảo thứ tự", nối lượt với chính sách; sửa chi tiết hiển thị
**Tiêu chí:** Hiểu trực quan thuật toán; Trực quan hóa.
- Cạnh vòng vàng ở "= 200", ghi "A hơn". Cạnh vòng ở "G₀ = 3", ghi "B hơn". Hình tự nói "đảo thứ tự" mà không phải đoán ý của vòng khoanh.
- Bước nhảy từ lượt sang chính sách: trang đang sát trần 60 (ước tính khoảng 58–61, xem dưới), nên không thêm chữ vào lời giải. Nếu chạy `deck_lint.py` thấy còn dư, đổi "như điểm" thành "như điểm khi đánh giá" để khớp nhãn cột trong hình.
- Phóng to hình: giảm đệm hàng của bảng (không giảm cỡ chữ) và cho hình chiếm khoảng 60% chiều ngang. Nới khối "phép cắt" để "+1" không chạm viền.
- Số âm tiết tôi đếm tay (khoảng 58–61) sát trần 60. Chạy lại `deck_lint.py`.

### 3.4. L01-5-03: chỉ vật được điều khiển
**Tiêu chí:** Trực quan hóa; Hiểu trực quan thuật toán.
- Thêm hai mũi tên ngắn ← → màu xanh đậm của tác tử cạnh thanh đỡ ở khung t, nhãn "lệnh".
- Sinh viên phân biệt được bóng (diễn biến của môi trường) với thanh đỡ (thứ lệnh điều khiển), và làm được trọn câu (c). Đáp án vẫn không lên trang.
- Trang này cũng sát trần 60 (ước tính khoảng 60). Nhãn 1 âm tiết không tính, nhưng nên kiểm lại bằng lint.

---

## 4. Đối chiếu khung GC-RL-23 và dẫn tới bài toán con

| Khái niệm | Định nghĩa | Ví dụ | Phi ví dụ | Tính chất / liên hệ | Phân loại | Bài toán con |
|---|---|---|---|---|---|---|
| Bốn thành phần | bốn huy hiệu (L01-5-01) | InstructGPT | câu trả lời mẫu là nhãn | lượt một chuyển, G₀ = R₁ | bảng L01-5-02 | biểu diễn bài toán (H1) |
| Thưởng học từ sở thích | câu đầu L01-5-01 cùng hình so sánh (đang mờ) | bộ chấm | dùng chung | cố định nên thuộc môi trường | hàng "sở thích con người" | học phần thưởng (H7) |
| Nguồn, mã hóa thưởng | cột Nguồn, Thưởng | năm hệ thống | không có riêng, chấp nhận được | cùng nguồn, khác mã hóa | chính là bảng | thưởng có xếp đúng mục tiêu (mạch 6) |
| Cắt thưởng | quy tắc ba trường hợp | lượt A/B | dựng được (dùng thẳng +200) | đảo thứ tự; cần kiểm so với điểm | hàng DQN | xếp chính sách đúng mục tiêu: **giờ đã rõ** |
| Ghép ảnh, phi mô hình | bài tập (a), (b) | Atari | trình giả lập không phải mô hình | lịch sử bù quan sát thiếu | — | biểu diễn trạng thái; học từ tương tác, thăm dò (H3) |

Mỗi khái niệm của mạch giờ đều dẫn tới một câu hỏi mà phần sau của học phần giải. Đây là thay đổi chính của vòng này.

---

## 5. Câu hỏi cho tác giả

- **Nhãn "Phi ví dụ:"** (L01-5-01 và nhiều trang khác) không có trong danh sách nhãn được phép, trong khi khung GC-RL-23 lại đòi phi ví dụ. Tác giả có đưa nhãn này vào danh sách chính thức không? Tôi không trừ điểm.
- **Nguồn trên trang ứng dụng:** NT-RL-14 đòi "ứng dụng thực tế có nguồn". L01-5-01 và L01-5-02 không ghi nguồn; các nguồn này nằm ở L01-2-11, L01-3-09, L01-4-13 và L01-7-05. L01-5-01 đã khoảng 28/30 âm tiết, nên thêm "Ouyang và cộng sự (2022)" có thể vượt trần nếu dòng nguồn được tính. Tác giả có coi nguồn ở các trang trước là đủ không? Tôi không trừ điểm.

---

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: bìa đủ năm cụm (có cắt thưởng), và từ L01-5-01 đến L01-5-03 sinh viên kể lại được việc của mạch cùng lý do (thưởng là lựa chọn có hệ quả, phải kiểm). |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: bốn thành phần, phép cắt và ghép ảnh kể lại được; vẫn phải đoán phần so sánh a/b đang mờ ở L01-5-01, "mọi trò" ở L01-5-02 và vật được điều khiển ở L01-5-03. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: L01-5-02 sang L01-5-03 nối tốt qua DQN và "khi học", nhưng từ InstructGPT sang bảng, và từ hàng DQN sang hình, vẫn thiếu dấu nối. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình mang ý chính (vòng tương tác, đảo thứ tự, ghép ảnh), nhưng phần so sánh ở L01-5-01 gần như không đọc được, hình L01-5-02 còn nhỏ, và L01-5-03 chưa chỉ vật được điều khiển. |
| Liên kết ví dụ–toán | 9 | Mốc 9: G₀ = R₁ + G₁ = R₁ có trục thời gian cho từng số hạng, phép cắt có dòng thay số 200 sang 1 và 30 sang 3, chỉ số G₀ đã thống nhất; thiếu mốc "1" chỉ là tinh chỉnh. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: dấu kết thúc giải thích G₁ = 0, và cặp lượt A/B là phản ví dụ đầy đủ cho việc cắt thưởng giữ thứ tự. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: lời giải L01-5-02 nêu đúng bài toán con "thưởng đã cắt có xếp chính sách như điểm", câu (b) L01-5-03 kiểm phân biệt trình giả lập với mô hình, và mỗi khái niệm dẫn tới một phần của học phần. |
