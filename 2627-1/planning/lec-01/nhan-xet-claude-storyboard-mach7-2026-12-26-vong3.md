# Nhận xét của Claude CLI (thay Codex): storyboard mạch 7 "Tổng kết", Bài 01 (2026-12-26)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 11 trang (L01-7-00, L01-6-13, L01-7-01, L01-1-07, L01-7-02, L01-7-03, L01-6-10, L01-7-05, L01-7-04, L01-7-06, L01-7-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach7-2026-12-26-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng -0,07).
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
# Nhận xét storyboard Bài 01, mạch 7 "Tổng kết" (vòng 3)

## 0. Bản được gửi gần như chưa đổi

Tôi đối chiếu `storyboard-mach.md` với các câu `nhan-xet-truoc.md` trích lại. Ở hầu hết các chỗ, hai bản trùng nhau từng chữ:
- `L01-7-01`: tiêu đề vẫn là "vấn đề trung tâm", nhãn vẫn là "đánh giá hành động" và "dự báo bước tới", vẫn chỉ một "ngoặc lợi tức".
- `L01-7-02`: các hàng "chắc một hành động", "luật, $\sigma$ của O" và tiêu đề cột "Công thức hoặc định nghĩa" giữ nguyên.
- `L01-7-03`: câu 3 giữ nguyên, 16 âm tiết, đúng số bản nhận xét trước đã đếm.
- `L01-7-05`: vẫn viết "tổng phần thưởng".

Chỗ đổi duy nhất là danh sách lớp `-l1` … `-l4` ở hình `L01-7-01`, ghép mỗi lớp với một dòng. Mục "Lý do" không ghi vòng sửa 3. Nên kiểm lại xem tệp gửi chấm có đúng là bản đã sửa không.

---

## 1. Kể lại như sinh viên

*Chỉ đọc mục "Mặt trang" và hình dự kiến của `L01-7-00` … `L01-7-05`.*

### 1.1. Ý đồ của phần này

Bài hỏi bài toán Học tăng cường được mô tả bằng những thành phần nào. Em phải nhớ câu hỏi này từ mạch 1, vì `L01-7-01` không nhắc lại nó: **không rút ra được từ trang chiếu** `L01-7-01`.

Mạch 7 trả lời bằng một sơ đồ. Tác tử nhận quan sát và chọn hành động theo chính sách. Môi trường giữ trạng thái, trả phần thưởng và quan sát mới. Hai ván cùng phần thưởng đầu vẫn khác kết quả, nên phải xét lợi tức. Mục tiêu là làm lớn nhất lợi tức kỳ vọng, với hai điều kiện: lợi tức kỳ vọng xếp các chính sách đúng như mục tiêu, và lượt bị chặn.

Sau sơ đồ là bảng kết quả kèm giả thiết, ba câu tự kiểm tra, bài tập và tài liệu. Hai chỗ em không kể được từ trang:
- Vì sao phải chặn độ dài lượt. Lý do chỉ xuất hiện ở dòng liên kết cuối `L01-7-05`, sau mọi trang khác.
- Hình hai nhánh muốn nói gì: hai nước khác nhau cùng phần thưởng đầu (nên cần lợi tức), hay cùng một nước mà kết quả khác (nên cần kỳ vọng). Ý này **không rút ra được từ trang chiếu** `L01-7-01`.

### 1.2. Các khái niệm (bài không có thuật toán)

| Khái niệm | Em kể lại được | Không rút ra được từ trang chiếu |
|---|---|---|
| Tác tử | Nhận quan sát, chọn hành động theo chính sách (dòng 1). Ví dụ là X ("X giữ $\pi_w$", câu 1 `L01-7-03`). | Phi ví dụ O chỉ suy gián tiếp được từ "$\sigma$ của O" nằm trong mô hình. Chấp nhận được ở tổng kết. |
| Môi trường, trạng thái, quan sát | $S_t$ nằm trong khối môi trường, $O_t$ nằm trên mũi tên về tác tử. | Hình nói tác tử chỉ thấy $O_t$, nhưng bảng ở trang sau lại viết $\pi(a\mid s)$ và $v_\pi(s)$ theo trạng thái. Vì sao được viết như vậy thì em không hiểu (`L01-7-01`, `L01-7-02`). |
| Tín hiệu học | Phần thưởng "đánh giá hành động". | Phần thưởng khác nhãn ở chỗ nào (`L01-7-01`). |
| Phần thưởng và lợi tức | Phi ví dụ rõ: phần thưởng đầu không tách được ván thắng với ván thua. Lợi tức là ngoặc ôm các phần thưởng còn lại. | Thứ tự hiện dần mới lại đảo: ô giá trị "lợi tức kỳ vọng" và dòng 3 hiện ở `-l3`, trước khi ngoặc lợi tức xuất hiện ở `-l4` (`L01-7-01`). |
| Chính sách, tất định | Chính sách chọn hành động. Tất định nghĩa là chọn chắc một hành động. | Ô giả thiết thiếu "ở mọi trạng thái", nên em sẽ tưởng $\pi_w$ là tất định vì ở $q$ nó chắc chắn chọn ô 6. Ý "tất định là trường hợp con của ngẫu nhiên" cũng không được viết thành chữ, chỉ hàm trong công thức (`L01-7-02`). |
| Hàm giá trị | Lợi tức kỳ vọng từ $s$ khi theo $\pi$, với luật cố định. Phi ví dụ ở câu 2: thế kết thúc không có giá trị dương. | Không có. |
| Mô hình | Tùy chọn, "dự báo bước tới", dùng để lập kế hoạch. | Mô hình nhận gì và trả gì. Kết quả "kỳ vọng sau một nước" tính được *trước khi đánh* (`L01-7-01`, `L01-7-02`). |
| Giả thuyết phần thưởng | Lợi tức kỳ vọng xếp chính sách như mục tiêu thì làm lớn nhất nó. | Điều kiện này đặt lên việc *chọn phần thưởng*, nhưng dòng 3 không nhắc tới phần thưởng. Hai dạng thất bại cũng không có (`L01-7-01`, `L01-7-03`). |
| Hệ quả → phần sau | Lượt dài tùy ý thì tổng có thể vô hạn (`L01-7-05`). | Câu hỏi thứ hai của hệ quả H1, "chính sách tốt nhất chưa được định nghĩa", không có trên mạch 7. |

### 1.3. Các công thức chính

- **(1) $G_t=R_{t+1}+G_{t+1}$, $G_T=0$.** Lợi tức từ bước $t$ bằng phần thưởng kế tiếp cộng lợi tức từ bước sau. Ở cuối lượt không còn gì để cộng, nên tính ngược từ cuối về đầu được. Em kể được vế phải nhờ màu ($R$ là `\tA` trên hình). Riêng việc $G_{t+1}$ là "phần còn lại" thì phải nhớ, vì hình có một ngoặc duy nhất và storyboard không ghi màu của ngoặc.
- **(2) $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$.** Lợi tức trung bình khi bắt đầu từ $s$ và đi theo $\pi$. Chỉ số $\pi$ dưới $\mathbb E$ nghĩa là lấy trung bình trên các diễn biến do chính sách và luật tạo ra. Em đoán ý này từ ô giả thiết "chính sách, luật cố định".
- **$\pi(a\mid s)=1$ khi $a=\pi(s)$.** Hành động được chọn có xác suất 1. Còn lại phải tự suy: các hành động khác có xác suất 0, và điều kiện phải đúng ở mọi $s$.
- **"luật, $\sigma$ của O".** Em biết $\sigma$ là một thứ của O. Nghĩa "cách chơi" thì **không rút ra được từ trang chiếu** `L01-7-02`.
- **$\mathbb E_\pi[G_0]$.** Lợi tức kỳ vọng từ đầu lượt, dùng để xếp các chính sách. Em kể lại được.

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| `L01-7-01`: tiêu đề nhắc câu hỏi trung tâm | Chưa làm | Vẫn là chỗ phải đoán số 1 của Ý đồ. |
| Ô mô hình có đầu vào và đầu ra | Chưa làm | |
| Nhãn "đánh giá, không chỉ dẫn" | Chưa làm | |
| Nhãn "cờ: $O_t=S_t$" | Chưa làm | |
| Hai ngoặc lồng nhau màu `\tB` | Chưa làm | |
| Vẽ rõ dải hai nhánh | Chưa làm | Bản hiện tại còn không cho biết hai nhánh cùng nước hay khác nước (mục 1.1). |
| Ghép từng vùng hình với từng dòng | **Đã làm** | Ghép được, nhưng thứ tự lớp mới bị lệch (mục 3.2, ý 1). |
| `L01-7-02`: hàng tất định thêm "ở mọi trạng thái" | Chưa làm | Chỗ dễ gây hiểu sai nhất của mạch. |
| Hàng mô hình thêm "tính trước", "cách chơi" | Chưa làm | |
| `\underbrace` cho (1) và (2) | Chưa làm | Tôi rút lại đề xuất này. Chữ trong `\underbrace` hiện cỡ chỉ số, trái luật "không thu nhỏ chữ". Màu và hình thay được nó (mục 3.3, ý 4). |
| Đổi tiêu đề cột 3 thành "Công thức", đo lại trần | Chưa làm | Mục "Số đếm: xem mục 4" không có trong bộ tệp gửi chấm. |
| `L01-7-03`: câu 3 hỏi "đặt sai hay gặp khó" | Chưa làm | |
| `L01-7-04`: xác nhận trần | Chưa có ghi nhận | |
| `L01-7-05`: dùng chữ "lợi tức" | Chưa làm | |

Kết luận: thực hiện 1 trên 14 đề xuất, và chỗ duy nhất đã sửa lại sinh ra một lỗi trình tự mới.

---

## 3. Góp ý theo trang

### 3.1. `L01-7-00`

Trang đúng NT-RL-18, bốn cụm khóa, không cần sửa.

### 3.2. `L01-7-01` Tổng kết: vấn đề trung tâm (ưu tiên 1)

**1. Sửa thứ tự hiện dần.** Tiêu chí: Mạch dẫn dắt, lệch trình tự.

Thứ tự hiện tại có ba chỗ ngược với chuỗi khái niệm phần thưởng → lợi tức → giá trị:
- Câu nối "Hai ván cùng thưởng đầu…" là một `<p>` tĩnh, nên hiện ngay từ đầu, trong khi dải hai nhánh tới `-l3` mới hiện.
- Ô giá trị "lợi tức kỳ vọng" và dòng 3 hiện ở `-l3`, trước ngoặc lợi tức và dãy phần thưởng ở `-l4`.
- Ô mô hình "dự báo bước tới" hiện ở `-l1`, trước khi môi trường trả $S_t$ và $R_{t+1}$ ở `-l2`. Sinh viên chưa thấy thứ mà mô hình dự báo.

Đề xuất năm nhịp, nhịp nào chữ nấy:

| Nhịp | Hình | Chữ |
|---|---|---|
| `-l1` | ô chính sách "chọn hành động", mũi tên $A_t$, mũi tên $O_t$ kèm nhãn "cờ: $O_t=S_t$" | dòng 1 |
| `-l2` | $S_t$ trong khối môi trường, mũi tên $\tA{R_{t+1}}$ nhãn "đánh giá, không chỉ dẫn" (5 âm tiết, không tính) | dòng 2 |
| `-l3` | dãy $R_{t+1},\dots,R_T$; hai ngoặc lồng nhau màu `\tB`, ngoài ôm từ $R_{t+1}$ ($G_t$), trong ôm từ $R_{t+2}$ ($G_{t+1}$); dải hai nhánh | câu nối (đặt `fragment` cùng chỉ số) |
| `-l4` | ô giá trị `\tD` "lợi tức kỳ vọng"; ô mô hình viền đứt, mũi tên vào "trạng thái, hành động", mũi tên ra "trạng thái, phần thưởng", nhãn "tùy chọn"; mũi tên "lập kế hoạch" | dòng 3 |
| `-l5` | mốc "$T\le L$" ở cuối dòng thời gian | dòng 4 |

**2. Dải hai nhánh dùng *cùng một nước*.** Tiêu chí: Cân bằng trực giác–chứng minh.

Từ cùng một thế cờ, X đánh cùng một nước, rồi O trả lời theo hai cách. Hai ô phần thưởng đầu giống hệt nhau, màu `\tA`, không ghi số (TB32). Một nhánh kết thúc ở "thắng", nhánh kia ở "thua", mỗi nhánh có ngoặc `\tB` riêng.

Một hình như vậy mang hai ý: phần thưởng đầu không đủ để đánh giá (nên cần lợi tức), và cùng một nước vẫn cho hai lợi tức khác nhau (nên cần kỳ vọng). Ý thứ hai là đầu ra của mạch 3 ("một ván chưa đủ để đánh giá nước").

Câu nối mới: "Cùng nước, cùng phần thưởng đầu, hai ván vẫn khác kết quả." Câu này 12 âm tiết, và dùng "phần thưởng" là thuật ngữ đã định nghĩa, thay cho "thưởng".

**3. Tiêu đề nhắc câu hỏi trung tâm.** Tiêu chí: Trả lời câu hỏi trung tâm. Đổi thành "Tổng kết: các thành phần của bài toán". Tiêu đề không tính âm tiết và vẫn khớp `CAP60_TITLE`.

**4. Dòng 3 nêu chỗ người thiết kế chọn, dòng 4 nêu lý do.** Tiêu chí: Trả lời câu hỏi trung tâm, Bảng phương pháp và giới hạn.
- Dòng 3: "Nếu phần thưởng làm lợi tức kỳ vọng xếp chính sách như mục tiêu: tối đa hóa nó." (18 âm tiết). Điều kiện khi đó gắn đúng vào việc chọn phần thưởng, khớp hàng 5 của bảng.
- Dòng 4: "Chỉ xét lượt bị chặn, để lợi tức hữu hạn." (10 âm tiết). Lý do của giới hạn đi kèm ngay giới hạn, không phải đợi tới `L01-7-05`.

Số âm tiết sau sửa: 12 + 11 + 9 + 18 + 10 = 60, đúng trần 60, không còn dư. Nếu cần chừa chỗ, dòng 3 có thể giữ chữ "lợi tức kỳ vọng xếp chính sách như mục tiêu…" (15 âm tiết, tổng 57). Mọi nhãn hình đề xuất đều ≤ 5 âm tiết.

### 3.3. `L01-7-02` Tổng kết: bảng kết quả (ưu tiên 1)

Tiêu chí: Bảng phương pháp và giới hạn, Liên kết ví dụ–toán.

1. **Hàng tất định.** Kết quả: "tất định: trường hợp riêng". Giả thiết: "chắc chắn ở mọi trạng thái". Công thức giữ nguyên. Hàng này khi đó nêu thẳng ý chính sách tất định là trường hợp con mà GC-RL-22 yêu cầu, và chặn kiểu hiểu sai "$\pi_w$ ở $q$ là tất định".
2. **Hàng mô hình.** Kết quả: "tính trước kỳ vọng". Giả thiết: "mô hình đúng" (bỏ "X theo $\pi$"). Công thức: "luật, cách chơi của O". Ký hiệu $\sigma$ không có nghĩa trên trang, nên thay bằng chữ cho rõ. Trang còn 3 ký hiệu nội dòng.
3. **Số đếm.** Các hàng hiện có 51 âm tiết, dòng tiêu đề cột 12 âm tiết. Sau sửa ý 1 và 2, các hàng còn khoảng 51–52 âm tiết. Nếu đổi cột 3 thành "Công thức" (tên trong quyết định của điều phối viên), dòng tiêu đề còn 9. Nếu lint tính cả dòng tiêu đề thì tổng khoảng 60–61, phải đo lại. Nếu lint không tính dòng tiêu đề thì còn dư khoảng 8 âm tiết.
4. **Bỏ ý `\underbrace`.** Nghĩa từng số hạng của (1) đã nằm trên hình `L01-7-01` nếu ngoặc `\tB` và ô `\tA` cùng màu với (1). Ghi trong storyboard: "(1) dùng đúng màu của dòng thời gian ở trang trước".
5. *(Tùy chọn, chỉ khi lint còn chỗ)*. Dưới bảng thêm một dòng: "Nới từng giả thiết: một phần của học phần." Dòng này không nêu tên bài sau. Nó nối cột giả thiết với các phần đã giới thiệu ở mạch 6, đúng ý ghi chú: "các phần nới dần giả thiết".

### 3.4. `L01-7-03` Tổng kết: câu hỏi tự kiểm tra (ưu tiên 2)

Tiêu chí: Câu hỏi tự kiểm tra.

- **Câu 1 đang để lộ đáp án.** "Mô hình và giá trị ở $p$ đổi thế nào?" đã ngầm nói rằng cả hai đều đổi, và bỏ mất lựa chọn "chính sách" của câu ôn 1 trong ghi chú. Đáp án của ghi chú lại xoay đúng quanh chỗ này: $\pi_w$ không dùng $\sigma$ nên không đổi. Đề xuất: "O thắng ngay khi được; X giữ $\pi_w$. Chính sách, mô hình, giá trị: cái nào phải đổi?" (18 âm tiết, bằng câu cũ). Câu này kiểm phân biệt của M6 và giả thiết "mô hình đúng".
- **Câu 2** tốt, giữ nguyên.
- **Câu 3** bỏ $p'$, vì ký hiệu này không có nghĩa trên trang và đáp án cũng không cần nó: "Mục tiêu chỉ là thắng; thêm phạt khi thua: đặt sai hay gặp khó?" (14 âm tiết). Đáp án là đặt sai. Mã hóa $(1,0,0)$ đã biểu diễn đúng mục tiêu, còn phần phạt có thể đổi nước đứng đầu. Câu này kiểm phân biệt hai dạng thất bại của M8, thứ hiện vắng trên toàn mạch 7.

Tổng âm tiết khoảng 9 + 18 + 14 + 14 = 55, dưới trần 60.

### 3.5. `L01-7-04` Bài tập về nhà

Tôi đếm được khoảng 59 âm tiết: tiêu đề cột 3, cột "Mục" 40, năm chữ "ghi chú" 10, dòng liên kết 6. Tiêu đề "Bài tập về nhà" không khớp `CAP60_TITLE`. Nếu lint áp trần 40 thì phải rút cột "Mục" về số mạch kèm một chữ khóa. Cách xếp bài theo mạch của kiến thức cuối cùng mà bài cần là nhất quán.

### 3.6. `L01-7-05` Tài liệu tham khảo

Tiêu chí: Bảng phương pháp và giới hạn, Mạch dẫn dắt. Đổi dòng liên kết thành "Lượt dài tùy ý, chính sách tốt nhất: chưa định nghĩa." (11 âm tiết). Dòng mới nêu đủ hai câu hỏi của H1, đúng câu cuối mục 6.4 của ghi chú, dùng thuật ngữ đã có, và không nêu tên bài sau. Lý do "lợi tức hữu hạn" đã chuyển lên dòng 4 của `L01-7-01`.

### 3.7. Thứ tự ưu tiên

1. `L01-7-01`: năm nhịp hiện dần, dải hai nhánh cùng nước, tiêu đề, dòng 3 và dòng 4.
2. `L01-7-02`: hàng tất định, hàng mô hình, đo lại trần.
3. `L01-7-03`: câu 1 và câu 3.
4. `L01-7-05`: dòng liên kết.
5. `L01-7-04`: xác nhận trần.

---

## 4. Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật. Còn ba điểm cần tác giả xác nhận:
- Tệp gửi chấm có phải bản sau vòng sửa 3 không (mục 0)?
- `deck_lint.py` có tính dòng tiêu đề cột của bảng không? Trang "Bài tập về nhà" chịu trần 40 hay 60?
- Mốc 9 của "Bảng phương pháp và giới hạn" đòi mỗi hàng có giới hạn mở phần kế tiếp. Theo quyết định của điều phối viên, bảng chỉ có ba cột và giới hạn đặt ở `L01-7-01`. Tôi chấm theo quyết định đó, không trừ điểm vì thiếu cột.

---

## 5. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8–9: lý do xét lợi tức có trên trang, nhưng câu hỏi trung tâm không được nhắc lại ở `L01-7-01`, và dải hai nhánh không cho biết nó chứng minh nhu cầu lợi tức hay nhu cầu kỳ vọng. |
| Trả lời câu hỏi trung tâm | 8,5 | 8–9: có hai điều kiện kiểm được, nhưng dòng 3 không nói điều kiện đặt lên việc chọn phần thưởng, và câu hỏi "chính sách tốt nhất" của H1 vắng. |
| Mạch dẫn dắt | 8,5 | 8–9: thứ tự trang đúng TB32, nhưng thứ tự lớp mới của `L01-7-01` đưa giá trị lên trước lợi tức, đưa mô hình lên trước phản hồi, và đưa câu nối lên trước hình nó nói tới. |
| Bảng phương pháp và giới hạn | 8,5 | 8–9: đủ năm hàng kèm giả thiết, nhưng hàng tất định vẫn thiếu "ở mọi trạng thái" và hàng mô hình chưa nói kết quả tính được trước khi đánh. |
| Liên kết ví dụ–toán | 8,5 | 8–9: (1), (2) và $\mathbb E_\pi[G_0]$ đọc được, nhưng $\sigma$ mới có nghĩa một nửa và vì sao viết theo $s$ khi tác tử chỉ thấy $O_t$ thì không có trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | 8–9: dải hai nhánh cho trực giác của lợi tức, nhưng cấu trúc truy hồi của (1) chưa được vẽ (một ngoặc) và mô hình chưa có đầu vào, đầu ra. |
| Câu hỏi tự kiểm tra | 8,5 | 8–9: có câu khái niệm và câu vận dụng (O đổi cách chơi), nhưng câu 1 để lộ đáp án và bỏ mất phân biệt chính sách, câu 3 dựa vào việc nhớ $p'$. |
