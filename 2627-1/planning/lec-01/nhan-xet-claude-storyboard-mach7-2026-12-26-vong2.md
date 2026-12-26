# Nhận xét của Claude CLI (thay Codex): storyboard mạch 7 "Tổng kết", Bài 01 (2026-12-26)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 11 trang (L01-7-00, L01-6-13, L01-7-01, L01-1-07, L01-7-02, L01-7-03, L01-6-10, L01-7-05, L01-7-04, L01-7-06, L01-7-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach7-2026-12-26-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 9,0; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 7 "Tổng kết", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
Phần chung của storyboard (câu hỏi trung tâm, bảng mạch, danh sách trang) ở `storyboard-chung.md`. Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-7-01). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
Phần này là mạch "Tổng kết"; ba tiêu chí riêng của mạch: "Trả lời câu hỏi trung tâm" (kết luận định tính kèm điều kiện cho câu hỏi trung tâm của bài); "Bảng phương pháp và giới hạn" (bảng các phương pháp của bài, có cột "Giới hạn" nêu giới hạn đã mở cải tiến kế tiếp); "Câu hỏi tự kiểm tra" (câu hỏi khái niệm và câu hỏi vận dụng, trả lời được từ những gì đã học).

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
Tôi đã đọc xong storyboard, nhận xét trước, phần chung và ghi chú bài giảng. Báo cáo đầy đủ ở dưới.

---

# Nhận xét storyboard Bài 01, mạch 7 "Tổng kết" (bản sửa vòng 2)

## 1. Kể lại như sinh viên

*Chỉ dựa vào mục "Mặt trang" và hình dự kiến của `L01-7-00` … `L01-7-05`.*

### 1.1. Ý đồ của phần này

Phần này gom mọi thành phần của bài vào một sơ đồ. Tác tử nhận quan sát và chọn hành động theo chính sách. Môi trường giữ trạng thái, trả về phần thưởng và quan sát mới. Hai ván có cùng phần thưởng đầu mà vẫn có thể ván thắng ván thua, nên phải nhìn tổng phần thưởng còn lại (lợi tức) và kỳ vọng của nó. Kỳ vọng ấy chỉ dùng làm mục tiêu được khi nó xếp các chính sách đúng như mục tiêu thật, và khi lượt có độ dài bị chặn. Mạch đi từ sơ đồ đủ, qua bảng kết quả kèm giả thiết không được bỏ, tới ba câu tự kiểm tra, bảng bài tập, rồi kết bằng câu mở cho lượt dài tùy ý.

Một chỗ phải đoán: trang `L01-7-01` có tên "vấn đề trung tâm" nhưng không nhắc lại câu hỏi. Em phải nhớ từ mạch 1 rằng câu hỏi là "bài toán được mô tả bằng những thành phần nào". Ý này **không rút ra được từ trang chiếu** `L01-7-01`.

### 1.2. Các khái niệm (bài không có thuật toán)

| Khái niệm | Em kể lại được | Chỗ không rút ra được |
|---|---|---|
| Tác tử | Bên nhận quan sát, chọn hành động theo chính sách (dòng 1, `L01-7-01`). Ví dụ: X, vì câu 1 `L01-7-03` ghi "X giữ $\pi_w$". | Phi ví dụ (O, hay "cả robot") không có trên mạch. Chấp nhận được vì mạch 2 đã có. |
| Môi trường, trạng thái, quan sát | Môi trường giữ $S_t$ và gửi $O_t$ về tác tử (hình). | Bảng dùng $\pi(a\mid s)$, $v_\pi(s)$ theo trạng thái, trong khi hình cho thấy tác tử chỉ nhận $O_t$. Vì sao viết được theo $s$ (ở cờ thì $O_t=S_t$) **không rút ra được từ trang chiếu** `L01-7-01`–`L01-7-02`. |
| Tín hiệu học | Mũi tên phần thưởng ghi "đánh giá hành động". | Khác nhãn ở chỗ nào ("không chỉ ra hành động đúng") thì **không rút ra được từ trang chiếu** `L01-7-01`. |
| Phần thưởng và lợi tức | Phi ví dụ rõ: phần thưởng đầu đứng riêng không phân biệt được ván thắng với ván thua (câu nối và dải hai nhánh). Lợi tức là ngoặc ôm các phần thưởng còn lại. | Không có. |
| Chính sách, tất định | Chính sách chọn hành động. Tất định là trường hợp con, tức chọn chắc một hành động. | Ô giả thiết "chọn chắc một hành động" không ghi "ở mọi trạng thái". Em sẽ cho rằng $\pi_w$ ở $q$ (chắc chắn chọn ô 6) là tất định, mà mạch 4 nói ngược lại. Ý này **không rút ra được từ trang chiếu** `L01-7-02`. |
| Hàm giá trị | Lợi tức kỳ vọng từ $s$ khi theo $\pi$, với luật cố định. Phi ví dụ ở câu 2: thế kết thúc không có giá trị dương chỉ vì vừa nhận thưởng. | Không có. |
| Mô hình | Tùy chọn, "dự báo bước tới", dùng để lập kế hoạch cho chính sách. Phải đúng thì kỳ vọng sau một nước mới đúng. | "Bước tới" gồm những gì, tức đầu vào và đầu ra của mô hình, **không rút ra được từ trang chiếu** `L01-7-01`. |
| Giả thuyết phần thưởng | Nếu lợi tức kỳ vọng xếp chính sách đúng như mục tiêu thì tối đa hóa nó. | Hai kiểu thất bại (phần thưởng đặt sai, và mục tiêu không có phần thưởng nào biểu diễn được) **không rút ra được từ trang chiếu** `L01-7-01`–`L01-7-03`. |
| Hệ quả → phần sau | Lượt bị chặn → lượt dài tùy ý thì tổng có thể vô hạn (`L01-7-05`). | Các hệ quả khác không có trên mạch 7. Hợp lý, vì mạch 6 đã làm. |

### 1.3. Các công thức chính

- **(1) $G_t=R_{t+1}+G_{t+1}$, $G_T=0$.** $G_t$ là tổng phần thưởng từ sau bước $t$. Công thức tách phần thưởng kế tiếp khỏi lợi tức còn lại. Ở cuối lượt không còn gì để cộng, nên có thể cộng ngược từ cuối. Giả thiết là lượt hữu hạn, không chiết khấu. Em kể lại được đầy đủ.
- **(2) $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$.** Là lợi tức trung bình khi bắt đầu từ $s$ và đi theo $\pi$. Nhờ ô giả thiết "chính sách, luật cố định", em đoán được kỳ vọng lấy trên các diễn biến do chính sách và luật sinh ra. Đây là đoán từ cột giả thiết, không phải đọc từ công thức.
- **$\pi(a\mid s)=1$ khi $a=\pi(s)$.** Vế trái là xác suất chọn $a$ ở $s$, còn $\pi(s)$ là hành động được chọn chắc. Các hành động khác có xác suất 0, nhưng em chỉ suy ra được điều đó nếu nhớ "tổng bằng 1". Ý "ở mọi $s$" thiếu, như đã nêu ở trên.
- **"luật và $\sigma$ của O".** Em đoán $\sigma$ là một thứ gì đó thuộc O. "Cách chơi" thì phải nhớ từ mạch 4: **không rút ra được trọn vẹn từ trang chiếu** `L01-7-02`. Ô kết quả "kỳ vọng sau một nước" không cho biết kết quả là *tính được trước khi đánh*.
- **$\mathbb E_\pi[G_0]$.** Lợi tức kỳ vọng từ đầu lượt, dùng để xếp chính sách khi phần thưởng biểu diễn đúng mục tiêu. Em kể lại được.

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| Cụm khóa mới cho `L01-7-00` | Đã làm đủ | Tốt. Cụm thứ tư nêu đúng điều kiện của mục tiêu. |
| Dải hai nhánh cùng thưởng đầu, thắng và thua (`L01-7-01`) | Đã làm, có câu nối | Tốt. Đây là chỗ gỡ được lỗi "vì sao cần lợi tức" của vòng trước. Cần nói rõ cách vẽ "cùng thưởng đầu" (mục 3.2). |
| Chức năng ghi trên ba ô, viền đứt "tùy chọn", mũi tên "lập kế hoạch" | Đã làm | Tốt. |
| Mũi tên phần thưởng ghi "đánh giá hành động" | Đã làm | Còn thiếu vế đối lập với nhãn. |
| Ngoặc lợi tức dưới dòng thời gian | Đã làm | Chưa ghi màu `\tB`, và mới có một ngoặc nên chưa cho thấy cấu trúc truy hồi. |
| Điều kiện thành dấu hiệu kiểm được ("xếp chính sách") | Đã làm | Tốt. |
| Ô mô hình cho thấy đầu vào (trạng thái, hành động) và đầu ra (trạng thái, phần thưởng kế tiếp) | **Chưa làm** | "Dự báo bước tới" vẫn mơ hồ. |
| Hàng truy hồi "không chiết khấu", $G_T=0$ chung khối | Đã làm | Tốt. |
| Hàng tất định "mỗi trạng thái chọn chắc chắn một hành động" | **Làm một nửa** | Đã bỏ cách nói "mỗi hàng một ô", nhưng rơi mất "mỗi trạng thái". Đây là lượt sửa làm mất đúng điều kiện then chốt. |
| Chú thích dưới $\mathbb E$ và dưới điều kiện $S_t=s$ | **Chưa làm** | |
| Hàng mô hình "Tính trước kỳ vọng / Mô hình đúng / Luật và cách chơi $\sigma$ của O" | **Làm một nửa** | Đã có "mô hình đúng" và "của O". Còn thiếu "tính trước" và "cách chơi". |
| Hàng mục tiêu "Xếp chính sách / Thưởng biểu diễn đúng mục tiêu" | Đã làm | Tốt. |
| Ký hiệu nội dòng ≤ 4 | Đã làm (đúng 4, cùng 2 công thức hiển thị) | Tốt, nhưng bảng không còn chỗ cho thêm ký hiệu nội dòng. |
| Câu 1 khôi phục $p$ và $\pi_w$ | Đã làm | Tốt. Bỏ "còn lại chọn đều" không ảnh hưởng đáp án. |
| Câu 2 dạng định tính | Đã làm | Tốt. |
| Câu 3 cố định mục tiêu | Đã làm | Đã có kết luận xác định, nhưng vẫn phải nhớ $p'$ (mục 3.4). |
| `L01-7-04`: hai dòng trong ô có hai nguồn | Đã làm | Tốt. Chưa có liên kết theo từng số bài, đây chỉ là đề xuất tùy chọn. |
| `L01-7-05`: câu kết làm văn bản liên kết | Đã làm | Tốt. Còn một tinh chỉnh thuật ngữ. |

Tóm lại, vòng sửa đã gỡ được lỗi lớn nhất (lý do xét lợi tức) và đưa câu hỏi tự kiểm tra về dạng có đáp án xác định. Ba đề xuất làm chưa đủ (mô hình dự báo gì, $\sigma$, chú thích kỳ vọng) chính là ba chỗ sinh viên còn phải đoán. Lượt sửa hàng tất định còn làm mất một điều kiện.

---

## 3. Góp ý theo trang

### 3.1. `L01-7-00`: không cần sửa

Trang đúng NT-RL-18.

### 3.2. `L01-7-01` Tổng kết: vấn đề trung tâm

**Tiêu chí: Trả lời câu hỏi trung tâm, Ý đồ của mạch.**

1. **Nhắc lại câu hỏi trung tâm bằng tiêu đề.** Có thể đổi tiêu đề thành "Tổng kết: các thành phần mô tả bài toán". Tiêu đề không tính âm tiết và vẫn khớp mẫu "Tổng kết …", nên trần vẫn là 60. Sinh viên sẽ thấy ngay trang này trả lời câu hỏi của `L01-1-07`, và hình là danh sách các thành phần.

**Tiêu chí: Liên kết ví dụ–toán, Trực quan hóa (phục vụ Kể lại).** Các thay đổi sau chỉ thêm nhãn hình ≤ 5 âm tiết, nên không tính vào số đếm:

2. **Ô mô hình:** thêm hai mũi tên vào, nhãn "trạng thái" và "hành động", và một mũi tên ra, nhãn "trạng thái, thưởng". Đây là đề xuất của vòng trước, còn treo. Có nó, sinh viên phân biệt được mô hình (dự báo phản hồi) với giá trị (lợi tức kỳ vọng) chỉ bằng cách nhìn hình.
3. **Mũi tên phần thưởng:** đổi nhãn thành "đánh giá, không chỉ dẫn" (5 âm tiết). Một nhãn này giữ được phân biệt phần thưởng với nhãn, tức khái niệm tín hiệu học, trên trang tổng kết.
4. **Mũi tên quan sát:** thêm nhãn nhỏ "cờ: $O_t=S_t$", như sơ đồ neo đã ghi ở mục 1.4 của phần chung. Nhãn này giải thích vì sao bảng ở trang sau viết $\pi(a\mid s)$, $v_\pi(s)$ theo trạng thái.
5. **Dòng thời gian:** thay một ngoặc bằng hai ngoặc lồng nhau cùng màu `\tB`. Ngoặc ngoài là $G_t$, ôm từ $R_{t+1}$. Ngoặc trong là $G_{t+1}$, ôm từ $R_{t+2}$. Ô $R_{t+1}$ màu `\tA` nằm giữa hai đầu ngoặc. Hình khi đó chính là dòng chứng minh của (1) ở `L01-7-02`, và màu nối hai trang với nhau.
6. **Dải hai nhánh:** vẽ hai ô phần thưởng đầu giống hệt nhau (cùng màu `\tA`, cùng kích thước, không ghi số, theo TB32), hai đầu cuối khác nhau ("thắng", "thua"), và mỗi nhánh có một ngoặc lợi tức riêng. Mắt sẽ thấy ngay: phần thưởng đầu giống nhau, lợi tức khác nhau.
7. **Ghi rõ cặp hiện dần.** "Mỗi vùng hiện cùng một dòng" chưa nói vùng nào đi với dòng nào, và ô mô hình chưa gắn với dòng nào. Đề xuất: dòng 1 hiện cùng khối tác tử, ô chính sách, ô mô hình và mũi tên lập kế hoạch. Dòng 2 hiện cùng khối môi trường, mũi tên quan sát và mũi tên phần thưởng. Câu nối hiện cùng dải hai nhánh. Dòng 3 hiện cùng ô giá trị và ngoặc lợi tức. Dòng 4 hiện cùng mốc $T$ ở cuối dòng thời gian.

Số âm tiết hiện tại, theo cách đếm của tôi: câu nối 11, bốn dòng 11 + 9 + 15 + 8, tổng khoảng 54 trên trần 60. Các đề xuất trên không cộng thêm âm tiết.

### 3.3. `L01-7-02` Tổng kết: bảng kết quả (ưu tiên 1)

**Tiêu chí: Bảng phương pháp và giới hạn, Liên kết ví dụ–toán.**

1. **Hàng tất định.** Đổi ô giả thiết thành "chọn chắc ở mọi trạng thái". Bản hiện tại mời hiểu sai rằng $\pi_w$ là tất định vì nó chọn chắc ô 6 ở $q$, trong khi đây đúng là phi ví dụ của `L01-4-04`. Đổi như vậy chỉ thêm khoảng 1 âm tiết.
2. **Hàng mô hình.** Đổi ô kết quả thành "tính trước kỳ vọng" để gắn với mũi tên "lập kế hoạch" ở trang trước. Đổi ô công thức thành "luật, cách chơi $\sigma$ của O", thêm 1 âm tiết. Khi đó $\sigma$ có nghĩa ngay trên trang.
3. **Chú thích cho (2).** Dùng `\underbrace` ngắn trong công thức hiển thị: dưới $\mathbb E_\pi$ ghi "trung bình các diễn biến", dưới $S_t=s$ ghi "bắt đầu từ $s$". Làm tương tự cho (1): dưới $R_{t+1}$ ghi "thưởng kế tiếp", dưới $G_{t+1}$ ghi "phần còn lại". Đây là đề xuất của vòng trước. Đặt chú thích trong công thức thì không tốn ký hiệu nội dòng, mà bảng đã ở trần 4.
4. **Kiểm lại trần âm tiết.** Mục 4 của storyboard (số đếm) không có trong bộ tệp gửi chấm. Tôi đếm được khoảng 52 âm tiết trong các hàng, cộng 12 âm tiết ở dòng tiêu đề cột. Nếu `deck_lint.py` tính cả dòng tiêu đề cột thì bảng khoảng 64, vượt trần 60. Cách gỡ nằm trong luật: đổi tiêu đề cột thứ ba thành "Công thức", đúng tên ba cột trong quyết định của điều phối viên, bớt được 3 âm tiết. Cộng thêm các sửa ở ý 1 và 2, bảng khoảng 62. Cần bớt thêm khoảng 2 âm tiết ở các ô chữ, ví dụ "thưởng biểu diễn đúng mục tiêu" → "thưởng xếp như mục tiêu", rồi đo lại bằng lint.

### 3.4. `L01-7-03` Tổng kết: câu hỏi tự kiểm tra

**Tiêu chí: Câu hỏi tự kiểm tra.**

- Câu 2 tốt, giữ nguyên.
- **Câu 3.** Đổi thành "Ở $p'$, mục tiêu chỉ là thắng. Phạt khi thua: đặt sai hay gặp khó?", khoảng 17 âm tiết so với 16 hiện nay. Câu mới kiểm cùng lúc hai điều: phần thưởng có xếp chính sách như mục tiêu không (hàng 5 của bảng), và phân biệt hai kiểu thất bại của M8. Phân biệt này hiện vắng mặt khỏi toàn mạch 7. Đáp án là đặt sai: phần thưởng $(1,0,0)$ biểu diễn đúng mục tiêu vẫn tồn tại, còn phần phạt làm kỳ vọng thành "thắng trừ thua" và đổi nước đứng đầu ở $p'$.
- **Câu 1.** Có thể đổi vế cuối thành "Mô hình cũ còn đúng không? Giá trị ở $p$ tăng hay giảm?" Câu khi đó kiểm thẳng giả thiết "mô hình đúng" của bảng, và câu trả lời vẫn định tính. Đây chỉ là tinh chỉnh. Cách viết "Mô hình… đổi thế nào?" hiện vẫn chấp nhận được.

Tổng âm tiết sau sửa khoảng 59 trên trần 60. Nên đo lại.

### 3.5. `L01-7-04` Bài tập về nhà

**Cần kiểm trần.** Tiêu đề "Bài tập về nhà" không khớp mẫu "Bài tập: …" hay danh sách `CAP60_TITLE` mà phần chung mô tả. Tôi đếm được khoảng 57 âm tiết. Storyboard ghi "trần 60", nên cần xác nhận `deck_lint.py` có xử lý riêng trang này không. Nếu trang chịu trần 40 thì phải bớt chữ trong cột "Mục", ví dụ chỉ giữ số mục kèm tên ngắn. Không thấy lệch trình tự. Cách xếp mỗi bài vào mạch của kiến thức cuối cùng mà bài cần là nhất quán.

### 3.6. `L01-7-05` Tài liệu tham khảo

**Tiêu chí: Mạch dẫn dắt (tinh chỉnh).** Trong câu liên kết, đổi "tổng phần thưởng" thành "lợi tức", là thuật ngữ đã định nghĩa: "Khi lượt dài tùy ý, lợi tức có thể không hữu hạn." Câu khi đó nối thẳng với hàng (1) và dòng 4 của `L01-7-01`.

### 3.7. Mạch dẫn dắt

Trình tự sơ đồ → bảng → câu hỏi → bài tập → tài liệu đúng TB32. Mỗi chỗ chuyển đều có lý do: cột "Giả thiết" nối với các điều kiện ở `L01-7-01`, hộp "nêu kết quả đã dùng" nối với bảng, câu kết `L01-7-05` nối với "lượt bị chặn". Không thấy trang thừa. Việc còn lại chỉ là ghi rõ cặp hiện dần (mục 3.2, ý 7).

### 3.8. Thứ tự ưu tiên khi sửa

1. `L01-7-02`: hàng tất định thêm "ở mọi trạng thái", hàng mô hình thêm "tính trước" và "cách chơi $\sigma$", rồi đo lại trần.
2. `L01-7-01`: đầu vào và đầu ra của ô mô hình, nhãn "đánh giá, không chỉ dẫn", nhãn "$O_t=S_t$", hai ngoặc lồng nhau, tiêu đề nhắc câu hỏi.
3. `L01-7-03`: câu 3 về đặt sai hay gặp khó.
4. `L01-7-02`: các `\underbrace` cho (1) và (2).
5. `L01-7-04`: xác nhận trần. `L01-7-05`: dùng chữ "lợi tức".

---

## 4. Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Ghi chú:

- Mốc 9 của tiêu chí "Bảng phương pháp và giới hạn" đòi các cột quy tắc cập nhật, dữ liệu dùng, bảo đảm và giới hạn. Quyết định của điều phối viên giữ ba cột `Kết quả | Giả thiết không được bỏ | Công thức` và cho đặt giới hạn ở trang trả lời câu hỏi trung tâm. Tôi chấm theo quyết định đó, không trừ điểm vì thiếu các cột này.
- Hai câu cần xác nhận số đo, không phải xin ngoại lệ: trang `L01-7-04` chịu trần 40 hay 60, và `deck_lint.py` có tính dòng tiêu đề cột của bảng `L01-7-02` không.

---

## 5. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8–9: câu nối và dải hai nhánh làm rõ vì sao cần lợi tức, nhưng câu hỏi trung tâm không được nhắc lại ở `L01-7-01`, và việc mô hình dự báo gì phải nhớ từ mạch 4. |
| Trả lời câu hỏi trung tâm | 8,5 | 8–9: `L01-7-01` trả lời định tính, có hai điều kiện kiểm được (xếp chính sách, lượt bị chặn); còn phải tự nối trang với câu hỏi "những thành phần nào", và vai trò giá trị, mô hình chỉ nằm ở nhãn hình. |
| Mạch dẫn dắt | 9 | 9: sáu trang đúng trình tự TB32, mỗi chỗ chuyển có lý do, câu kết `L01-7-05` nối với "lượt bị chặn"; chỉ còn ghi rõ cặp hiện dần. |
| Bảng phương pháp và giới hạn | 8,5 | 8–9: đủ năm hàng kèm giả thiết, và giới hạn lượt bị chặn mở đúng bài sau; hàng tất định thiếu "ở mọi trạng thái", hàng mô hình chưa nói kết quả là tính trước. |
| Liên kết ví dụ–toán | 8,5 | 8–9: (1), (2) và $\mathbb E_\pi[G_0]$ đọc được từng số hạng; $\sigma$ mới có nghĩa một nửa ("của O"), và các hành động khác có xác suất 0 phải tự suy ra. |
| Cân bằng trực giác–chứng minh | 8,5 | 8–9: hai nhánh cùng thưởng đầu cho trực giác của lợi tức, và hệ thức có dòng chứng minh; cấu trúc truy hồi chưa được vẽ (một ngoặc), mô hình chưa có trực giác về đầu vào và đầu ra. |
| Câu hỏi tự kiểm tra | 8,5 | 8–9: ba câu, mỗi câu kiểm một giả thiết (mô hình đúng, $G_T=0$, thưởng xếp đúng mục tiêu), có câu vận dụng; câu 3 dựa vào việc nhớ $p'$, và phân biệt đặt sai với gặp khó chưa được kiểm. |
