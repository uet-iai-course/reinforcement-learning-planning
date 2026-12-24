# Nhận xét của Claude CLI (thay Codex): storyboard mạch 6 "Phương trình Bellman tối ưu", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `81b77c9` cộng thay đổi chưa commit; 17 trang (L03-6-00, L03-6-01, L03-6-13, L03-6-02, L03-6-03, L03-6-04, L03-6-05, L03-6-06, L03-6-07, L03-6-08, L03-6-10, L03-6-11, L03-6-12, L03-5-06, L03-4-06, L03-4-03, L03-6-09).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach6-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 6 "Phương trình Bellman tối ưu", Bài 03: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, với các yêu cầu sau.

Mạch mở đầu nêu:
- giới hạn mà Bài 02 để lại: giá trị của một chính sách tổng quát chưa tính tay được;
- ví dụ chung xe đua;
- ứng dụng thực tế có nguồn.

Phần lõi:
- Các mạch khái niệm đi theo trình tự: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra.
- Thuật toán chính là giải hệ Bellman, đi vòng rút gọn: một bước tính tay, listing, chạy tay hiện dần, trang cài đặt, trang hội tụ.
- Mỗi mạch nội dung có một "Câu hỏi:".
- Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Ranh giới với Bài 02:
- Bài 03 chỉ nhắc lại MDP, lợi tức, $v_\pi$, $q_\pi$ đã có ở Bài 02; không định nghĩa lại.
- Giả thiết phải đúng như ghi chú: $\gamma<1$, MDP hữu hạn. Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn, không chứng minh.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-6-13). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sửa (vòng 3): storyboard mạch 6 "Phương trình Bellman tối ưu", Bài 03

**Tóm lại.** Bản này đã làm phần lớn đề xuất của lần trước.
- `L03-6-01` đã báo trước cách giải: một phép kiểm thay cho việc giải từng hệ.
- `L03-6-03` có dòng chốt "Vậy ứng viên thỏa phương trình."
- `L03-6-06` đã nói rõ $u$ là phần dư, nối các dòng với (a), (b), (c), và có dòng thay số $3{,}125\le3{,}5$.
- `L03-6-08` có "Kết luận:" đứng đầu và hình vuông được chứng nhận.
- `L03-6-09` có hình đường bao gãy và câu nối với `GIẢI-TUYẾN-TÍNH`.
- `L03-6-12` đã mô tả hình đề bài.

Tôi đã tính lại mọi số trên trang và không thấy số nào sai: bốn ô của bảng; $3{,}125$; $(15{,}5;14{,}5)$; nhánh nhanh $2{,}625+\tfrac14x$, điểm gãy $6{,}5$, nghiệm $3{,}5$; $-\tfrac{70}3<-23$; $\tfrac1{1-\gamma^2}$, $\tfrac{2\gamma}{1-\gamma^2}$, $\approx5{,}26$, $\approx9{,}47$, $\tfrac43$; hiệu $1-2\gamma$.

Còn bốn chỗ sinh viên chưa tự kể lại được. Chỗ nào cũng sửa được trong trần của trang:
- `L03-6-07`: vì sao giá trị hành động của chính sách tham lam theo $v_*$ là lớn nhất;
- `L03-6-09`: trục đứng của hình đo gì, vì sao giao điểm với đường $y=x$ là nghiệm, và vì sao mỗi nhánh ứng với một chính sách tất định;
- `L03-6-10`: trang không kết luận "luôn nhanh tối ưu";
- `L03-6-06`: dòng (1) chưa nêu lý do, và dòng thay số không nói $\pi'$ là chính sách nào.

## Kể lại như sinh viên

*(Chỉ dùng mục "Mặt trang" và hình dự kiến. Storyboard mạch chỉ ghi tên tệp `policy-square.svg` cho `L03-6-01`, nên với hình này tôi dùng mô tả hình ở ghi chú §6: trục là xác suất lái nhanh ở Mát và ở Nóng, bốn góc ghi tên và giá trị.)*

### 1. Ý đồ

Mạch trước so được bốn chính sách tất định. Nhưng mỗi điểm của hình vuông là một chính sách, nên có vô số chính sách, và phép liệt kê chỉ chạm bốn góc. Vì vậy cần một phép kiểm chứng nhận $\pi_1$ không kém mọi điểm mà không phải giải từng hệ (`L03-6-01`).

Mạch đổi tầng hành động của phương trình Bellman từ trung bình sang cực đại, rồi thử ứng viên $v_{\pi_1}$ và thấy nó thỏa phương trình. Sau đó mạch định nghĩa chính sách tham lam, phát biểu định lý chứng nhận và kết luận $\pi_1$ tối ưu trên cả hình vuông. Tiếp theo, mạch đọc chính sách từ $q_*$ và nêu giới hạn: định lý chỉ kiểm, không giải được phương trình có cực đại. Mạch kết bằng bài tổng hợp trên một MDP khác, với câu nối ra "Chưa có cách giải phương trình tối ưu."

Ý 1 kể lại được đầy đủ từ mặt trang.

### 2. Các phương pháp

**(A) Phương trình Bellman tối ưu (`L03-6-02`)**
- *Ý tưởng:* nếu từ bước sau tác tử đã hành động tối ưu, thì ở bước đầu chỉ cần chọn hành động cho số lớn nhất (dòng "Trực quan.").
- *Làm gì:* với mỗi hành động, lấy trung bình theo phản hồi của môi trường của "thưởng cộng giá trị kế đã chiết khấu" (nhãn lá $r+\gamma v(s')$), rồi lấy số lớn nhất.
- *Vì sao giải được vấn đề:* chú giải (1) ghi "thay $\pi$", nên phương trình không còn chính sách nào để liệt kê.
- *Khác trước:* hai sơ đồ chỉ khác nhau ở tầng hành động. Chú giải (2) "môi trường: vẫn trung bình" cho biết tầng dưới do môi trường chọn. Kể lại được.

**(B) Phép kiểm ứng viên và định lý chứng nhận (`L03-6-03` → `L03-6-06`)**
- *Các bước:*
  1. Lấy ứng viên $v_{\pi_1}$.
  2. Dùng `TÍNH-Q` cho bốn cặp trạng thái–hành động.
  3. Ở mỗi trạng thái, lấy số lớn nhất và so với ứng viên: ở cả hai trạng thái, cực đại bằng thành phần tương ứng của ứng viên, nên ứng viên thỏa phương trình.
  4. Ghi lại hành động đạt cực đại.
  5. Chính sách chỉ chọn các hành động đó là chính sách tham lam. Theo định lý, nó có giá trị bằng ứng viên, không chính sách nào vượt nó, và ứng viên là $v_*$.
- *Vì sao giải được vấn đề:* một phép kiểm phủ mọi chính sách, kể cả chính sách ngẫu nhiên (`L03-6-05`).
- *Khác trước:* `ĐÁNH-GIÁ-GIẢI-HỆ` cho giá trị của một chính sách cho trước, còn phép kiểm cho biết một chính sách có tối ưu không. Liệt kê ở mạch 5 chỉ so được bốn góc.
- *Vì sao định lý đúng, theo những gì trang có:*
  - dòng (1): tham lam, nên ứng viên thỏa hệ của $\pi$;
  - dòng (2): trung bình không vượt cực đại; trên ví dụ, $\tfrac12\cdot2{,}75+\tfrac12\cdot3{,}5=3{,}125\le3{,}5$;
  - dòng (3): $u$ là phần dư của ứng viên trong hệ của $\pi'$, và nó không âm;
  - dòng (4): chuỗi Neumann giữ dấu vì mọi $P_{\pi'}^k$ không âm.
- **Không rút ra được từ trang chiếu (`L03-6-06`):**
  - vì sao tham lam kéo theo "ứng viên = thưởng + chiết khấu × trung bình theo $\pi$". Chú giải chỉ ghi "(1) tham lam" mà không nói ý then chốt: $\pi$ chỉ lấy trung bình của các số đã bằng cực đại;
  - dòng thay số "Dòng (2) ở Mát" không nói $\pi'$ là chọn đều. Sinh viên chỉ đoán được qua màu của hai hệ số $\tfrac12$.

**(C) Đọc chính sách từ $q_*$ (`L03-6-04`, `L03-6-07`, `L03-6-08`)**
- *Các bước:* ở mỗi hàng của bảng $q_*$, chọn ô in đậm: nhanh ở Mát, chậm ở Nóng, đúng là $\pi_1$.
- *Khác trước:* tham lam theo $v$ cần hàm động lực; theo $q$ thì không cần (`L03-6-04`).
- **Không rút ra được (`L03-6-07`):** vì sao dòng đầu của hệ quả đúng, tức vì sao giá trị hành động của chính sách tham lam theo $v_*$ lớn nhất trong $\Pi$. Lý do (bước sau, mọi chính sách đều cho giá trị không vượt $v_*$) không có trên trang.
- **Còn phải đoán (`L03-6-08`):** hình tô nhạt cả hình vuông nhưng không có chú thích cho màu tô, nên sinh viên phải đọc dòng "Kết luận:" mới hiểu.

**(D) Giải trực tiếp, nêu như giới hạn (`L03-6-09`)**
- Kể lại được: `GIẢI-TUYẾN-TÍNH` không áp được, định lý chỉ kiểm; có $\lvert\mathcal A\rvert^n$ chính sách tất định, mỗi lần giải tốn khoảng $\tfrac23n^3$ phép tính và cần $p$; backgammon có khoảng $10^{20}$ trạng thái.
- **Không rút ra được (`L03-6-09`):**
  - trục đứng của hình đo gì (vế phải của phương trình ở Mát);
  - vì sao giao điểm với đường $y=x$ là nghiệm (đường $y=x$ là vế trái);
  - vì sao chỉ cần liệt kê chính sách *tất định*: mỗi nhánh của đường bao là một hệ tuyến tính của một chính sách tất định. Ý này có ở mục "Số đếm" nhưng không có trên mặt trang.

**(E) Câu hỏi chi phí 13 (`L03-6-10`)**
- Kể lại được: ứng viên là giá trị của luôn nhanh khi trừ 13 mỗi bước; ở Nóng, $-\tfrac{70}3<-23$, nên nhanh đạt cực đại; ở Mát cũng vậy.
- **Không rút ra được (`L03-6-10`):** kết luận "luôn nhanh tối ưu", và lý do "đạt cực đại tại nhanh" là đủ (ứng viên là giá trị của luôn nhanh, nên $q(s,\mathrm{nh})=v(s)$). Tiêu đề nói "đổi chính sách tối ưu", nhưng trang không chốt chính sách mới là gì.

**(F) Bài tổng hợp (`L03-6-12`, `L03-6-13`)**
- *Các bước:*
  1. Viết phương trình Bellman qua hai bước cho từng chính sách (nên có $\gamma^2$).
  2. Lập bảng theo ba giá trị của $\gamma$.
  3. Kiểm phương trình tối ưu tại gốc: hiệu hai giá trị hành động bằng $1-2\gamma$, và hai số hạng $\gamma^2v(\mathrm g)$ triệt tiêu.
  4. Kết luận: chính sách tối ưu đổi tại $\gamma=\tfrac12$.
- Kể lại được, vì hình đã ghi phần thưởng trên từng cạnh.

### 3. Các công thức chính

- **Phương trình tối ưu (`L03-6-02`):**
  - $v_*(s)$ ở vế trái là giá trị tối ưu;
  - (1) cực đại theo $a$, thay cho trung bình theo $\pi$;
  - (2) $p$: trung bình theo phản hồi của môi trường;
  - $r$ và $\gamma v_*(s')$ đọc được nhờ nhãn lá $r+\gamma v(s')$;
  - dòng thay số tại Nóng cho thấy cực đại chọn $2{,}5$ trong hai số $2{,}5$ và $-10$.
  - Kể lại được.
- **arg max (`L03-6-04`):** tập hành động đạt cực đại; khớp với "đạt tại nhanh/chậm" ở `L03-6-03`. Kể lại được.
- **Định lý (`L03-6-05`):** (a) giá trị của chính sách tham lam bằng ứng viên, (b) không chính sách nào vượt ứng viên, (c) ứng viên là $v_*$. Kể lại được.
- **Bốn dòng chứng minh (`L03-6-06`):**
  - (2), (3), (4) kể lại được;
  - (1) chỉ có nhãn "tham lam", lý do không rút ra được (xem (B)).
- **Hệ quả cho $q_*$ (`L03-6-07`):**
  - dòng đầu là đúng biểu thức trong dấu cực đại, tức bảng của `L03-6-03`;
  - $v_*=\max_aq_*$ đọc được;
  - ở dòng đệ quy, $\max_{a'}q_*$ đóng vai $v_*(s')$;
  - lý do của dòng đầu không rút ra được (xem (C)).
- **Hình đường bao (`L03-6-09`):** hai đường "chậm", "nhanh" là hai giá trị hành động ở Mát khi giữ $v(\mathrm N)=2{,}5$. **Không rút ra được** trục đứng là gì và vì sao giao với $y=x$ cho nghiệm.
- **Chi phí 13 (`L03-6-10`):**
  - $-12$ là thưởng $1$ trừ $13$;
  - $\tB{\tfrac12}$ là $\gamma$;
  - biểu thức trong ngoặc là trung bình giá trị kế;
  - $-23$ là thưởng $-10$ trừ $13$, khi xe vào trạng thái kết thúc.
  - Kể lại được.
- **Lời giải 03.14 (`L03-6-13`):** $\tA1$, $\tA2$ là thưởng; $\tB\gamma$, $\tB{\gamma^2}$ là chiết khấu sau một và hai bước; $\gamma^2v(\mathrm g)$ triệt tiêu. Kể lại được.

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Đề xuất lần trước | Hiện trạng | Đánh giá |
|---|---|---|
| `L03-6-01`: báo trước "phép kiểm" | Dòng hiện dần đúng như đề xuất | **Đã làm, tốt** |
| `L03-6-02`: chú giải (2) nói ai chọn ở tầng dưới | "(2) môi trường: vẫn trung bình" | **Đã làm, đủ** |
| `L03-6-02`: nhãn lá $r+\gamma v(s')$; ứng viên gọi tên | Có cả hai | **Đã làm, tốt**: $r$ và $\gamma v$ có nhãn chữ (NT25) |
| `L03-6-03`: đổi đầu cột "phép tính" | Giữ nguyên, lý do là số âm tiết | **Chưa làm.** Ở bảng này, $\gamma$ và $p$ vẫn chỉ phân biệt bằng màu. Có cách sửa không tốn âm tiết (xem dưới) |
| `L03-6-03`: dòng chốt "ứng viên thỏa phương trình" | Có | **Đã làm, tốt** |
| `L03-6-06`: nghĩa của $u$; $\Rightarrow$(a), $\Rightarrow$(b); (a),(b)$\Rightarrow v_*$ | Có đủ trong khối `aligned` | **Đã làm, tốt** |
| `L03-6-06`: chú giải đầy đủ | "(1) tham lam · (2) trung bình ≤ cực đại · (3) $u$: phần dư · (4) Neumann" | **Làm một phần.** (1) thiếu lý do |
| `L03-6-06`: dòng thay số cho dòng (2) | Có, nhưng lời dẫn bỏ chữ "chọn đều" | **Làm gần đủ.** $\pi'$ chưa được gọi tên |
| `L03-6-06`: phương án dự phòng "Lưu ý:" | Có; trang còn 29/40 | **Đã làm.** Trang còn chỗ cho hai sửa nhỏ ở trên |
| `L03-6-07`: lý do của dòng đầu; bỏ hai dòng | Đã bỏ hai dòng; dòng lý do nay là "$q$ của tham lam theo $v_*$, lớn nhất trong $\Pi$" | **Làm một phần.** Trang mới khẳng định, chưa nêu lý do ($v_{\pi'}\le v_*$ ở bước sau) |
| `L03-6-08`: thứ tự mới, hình vuông được chứng nhận, $v_*$ thành nhãn hình | Đủ cả ba | **Đã làm, tốt.** Màu tô của hình còn thiếu chú thích |
| `L03-6-09`: hình đường bao gãy; câu nối với `GIẢI-TUYẾN-TÍNH` | Đủ cả hai; số trên hình đúng | **Đã làm, tốt.** Còn thiếu nhãn trục đứng, nhãn đường $y=x$, và ý "mỗi nhánh một chính sách tất định" |
| `L03-6-10`: nguồn của ứng viên, phép kiểm ở Mát, tô $\gamma$, ghi $q$ thay $q_*$ | Câu nối "ứng viên: luôn nhanh"; "ở Mát cũng vậy"; $\tB{\tfrac12}$; $\tD q$ | **Làm gần đủ.** Thiếu dòng kết luận "luôn nhanh tối ưu" |
| `L03-6-11`: mục 1 trùng `L03-6-07` | Không đổi, không ghi lý do | **Chưa làm** |
| `L03-6-12`: đặc tả hình; liên kết `#/6/13`, `#/6/14` | Hình đã đặc tả; liên kết giữ nguyên | **Hình: đã làm. Liên kết: chưa sửa** |
| `L03-6-13`: viết đủ hai bước; mục "Lý do" khớp mặt trang | Đủ cả hai | **Đã làm, tốt.** "Kết luận:" chưa nói phía nào của $\tfrac12$ chọn trái, phía nào chọn phải (nhỏ) |

## Kiểm trình tự NT-RL-14 và các yêu cầu

| Yêu cầu | Nơi | Nhận xét |
|---|---|---|
| Mở đầu: giới hạn của Bài 02 | `L03-1-05` (chọn đều "?") | Đạt (theo phần chung) |
| Mở đầu: ví dụ chung xe đua | `L03-1-06` | Đạt |
| Mở đầu: ứng dụng có nguồn | `L03-1-08` (Szepesvári 2010; Bertsekas 2020) | Đạt; đúng thứ tự bài toán → ví dụ → ứng dụng |
| Thuật toán chính, vòng rút gọn | `L03-4-01` → `-02`, `-03` → `-04` … `-06` → `-07` (Cài đặt) → `-08` (Hội tụ) | Đạt theo bảng ánh xạ ở phần chung; tôi không đọc từng trang của mạch 4 |
| Cải tiến (mạch 6) | ý tưởng `L03-6-02`, một bước tính tay `L03-6-03`, đánh giá `L03-6-09` | Đạt vòng rút gọn |
| Trình tự khái niệm ở mạch 6 | 01 vấn đề → 02 trực giác → 03 ví dụ có số → 04–07 phát biểu → 08 vận dụng → 09 giới hạn → 10–13 kiểm tra | **Đạt**, không còn chỗ lệch |
| "Câu hỏi:" của mạch | `L03-6-10` | Đạt. `L03-6-06` không còn hộp câu hỏi, nhưng dòng 11 của storyboard mạch và hàng 10 của bảng ánh xạ ở phần chung vẫn ghi `L03-6-06` là "kiểm tra" hay "câu hỏi của bước then chốt". Cần sửa cho khớp |
| "Bài tập: …" không có lời giải | `L03-6-11` | Đạt về hình thức, yếu về nội dung (xem dưới) |
| Bài tổng hợp có lời giải, ở cuối mạch nội dung cuối | `L03-6-12`, `L03-6-13` | **Đạt** |
| Ranh giới với Bài 02 | — | Đạt: không định nghĩa lại MDP, lợi tức, $v_\pi$, $q_\pi$; "Giả thiết chung" ở `L03-6-05`, `-07`, `-11`; sự tồn tại nghiệm chỉ dẫn nguồn ("Lưu ý: … (Szepesvári, 2010)") |

## Đề xuất theo trang

Số âm tiết là ước lượng; người viết đo lại bằng `deck_lint.py`.

**`L03-6-01`.**
- "Tối ưu: hơn vô số chính sách khác." Chữ "hơn" lệch với định nghĩa "tốt hơn hoặc bằng" của mạch 5. Đề xuất: "Tối ưu: không kém vô số chính sách." (8 chữ, cùng số âm tiết).
- Đặc tả hình `policy-square.svg` ngay trong mục này, vì `L03-6-08` dựa vào nó:
  - trục ngang "nhanh ở Mát", trục đứng "nhanh ở Nóng", từ 0 tới 1;
  - bốn góc ghi tên và giá trị: luôn chậm $(2;2)$, $\pi_1$ $(3{,}5;2{,}5)$, $\pi_2$ $(2;-10)$, luôn nhanh $(-\tfrac23;-10)$;
  - tâm ghi "chọn đều";
  - nhãn "mỗi điểm một chính sách".

**`L03-6-03`.** Đổi đầu cột "phép tính" thành công thức $\tA r+\tB\gamma\sum p\,\tD v(s')$. Đầu cột này không tốn âm tiết; nếu lint tính nó, đó là ký hiệu nội dòng thứ tư, vẫn trong trần. Mỗi số hạng trong ô khi đó có tên ngay trên trang (NT25), không phải nhớ lại nhãn lá ở trang trước.

**`L03-6-06`** (trang đang ở 29/40):
- Chú giải (1): "(1) tham lam: chỉ lấy số bằng cực đại" (thêm khoảng 6 âm tiết).
- Lời dẫn: "Dòng (2), $\tC{\pi'}$ chọn đều, ở Mát:" (thêm 2 âm tiết và 1 ký hiệu, tổng 4).
- Trang khoảng 37/40.

**`L03-6-07`.**
- Thay dòng lý do bằng: "**Ý tưởng chứng minh.** Bước sau không vượt $\tD{v_*}$; tham lam theo $\tD{v_*}$ đạt đúng, nên $\tD q$ lớn nhất." Dòng này dùng 3 ký hiệu nội dòng, cộng 1 ở dòng "Hệ quả." là đủ 4, nhờ bỏ $\Pi$. Trang khoảng 39/40.
- Sửa lỗi chép "(hiện dần) (hiện dần)".

**`L03-6-08`.** Thêm chú thích màu tô vào hình: "mọi điểm ≤ $\pi_1$" (≤ 5 âm tiết, không tính vào số đếm). Hình khi đó tự đọc được mà không cần dòng "Kết luận:".

**`L03-6-09`.** Bổ sung đặc tả hình `bellman-max-kink.svg`, mỗi nhãn ≤ 5 âm tiết:
- trục đứng ghi "vế phải ở Mát";
- đường $y=x$ ghi "vế trái";
- thêm một nhãn chỉ vào hai nhánh: "mỗi nhánh một hệ".

Với ba nhãn này, sinh viên thấy cả ba ý: nghiệm là chỗ hai vế bằng nhau; cực đại làm đường bao gãy, nên không còn là một hệ tuyến tính; liệt kê nhánh chính là liệt kê chính sách tất định, nối thẳng sang hàng $\lvert\mathcal A\rvert^n$ của bảng. Ngoài ra, kiểm lại số đếm "0 ký hiệu nội dòng": các ô bảng có $\lvert\mathcal A\rvert^n$, $\tfrac23n^3$, $p$.

**`L03-6-10`.**
- Câu nối: "Trừ $13$ mỗi bước; ứng viên: giá trị luôn nhanh." Ứng viên là một vector, không phải một chính sách.
- Lời giải: "**Lời giải:** nhanh; ở Mát cũng vậy, nên luôn nhanh tối ưu."
- Trang khoảng 36/40. Dòng này đóng câu hỏi của tiêu đề ("đổi chính sách tối ưu").

**`L03-6-11`.** Giữ Bài tập 03.8, nhưng đổi mục 1 thành "Viết $\tD{q_*}$ theo $r(s,a)$ và $p(s'\mid s,a)$, rồi $\tD{v_*}$ theo $\tD{q_*}$." Mục này dùng 4 ký hiệu nội dòng và cần một phép biến đổi (dạng khác của `L03-2-04`), nên không còn là chép lại `L03-6-07`. Giữ mục 2.

**`L03-6-12`.** Sửa liên kết "Trùng trang chiếu". Nếu `L03-6-00` là `#/6`, tức `#/6/0`, thì đề ở `#/6/12` và lời giải ở `#/6/13`.

**`L03-6-13`** (tùy chọn, trang ở 39/40). "**Kết luận:** trái khi $\tB\gamma<\tfrac12$, phải khi $\tB\gamma>\tfrac12$." Câu này khoảng 40/40, 3 ký hiệu nội dòng.

**Vệ sinh storyboard.**
- Danh sách thời lượng còn theo thứ tự cũ: không có mục cho ví dụ `L03-6-03`, còn "chứng nhận" và "đọc $q_*$" thì tách hai mục dù nay cùng ở `L03-6-08`. Sắp lại theo thứ tự trang (tổng vẫn 28 phút).
- Bảng "Công thức trung tâm" ở phần chung ghi chú giải "(1) cực đại theo hành động, không còn $\pi$"; mặt trang ghi "(1) cực đại theo $a$, thay $\pi$". Cho hai chỗ khớp nhau.

## Điểm trừ

1. **Cân bằng trực giác–chứng minh (`L03-6-07`):** "Ý tưởng chứng minh." mới khẳng định giá trị hành động của chính sách tham lam là lớn nhất, chưa nêu lý do ($v_{\pi'}\le v_*$ ở bước sau). Sửa bằng dòng đề xuất ở trên.
2. **Hiểu trực quan thuật toán (`L03-6-06`):** dòng (1) chỉ có nhãn "tham lam", lý do không có trên trang; $\pi'$ ở dòng thay số không được gọi tên.
3. **Trực quan hóa, Từ lý thuyết đến thuật toán (`L03-6-09`):** hình đường bao chưa ghi trục đứng và đường $y=x$, nên phải đọc kèm chữ ở chỗ khác. Ý "mỗi nhánh là hệ của một chính sách tất định", vốn nối giới hạn phi tuyến với hàng $\lvert\mathcal A\rvert^n$, chỉ có ở mục "Số đếm".
4. **Liên kết ví dụ–toán, Mạch dẫn dắt (`L03-6-10`):** trang không chốt "luôn nhanh tối ưu", nên câu hỏi về việc chính sách tối ưu đổi không được đóng trên mặt trang.
5. **Liên kết ví dụ–toán (`L03-6-03`):** ở bảng, $\gamma$ và $p$ chỉ phân biệt bằng màu (NT25).
6. **Mạch dẫn dắt (`L03-6-11`):** mục 1 của bài tập trùng nguyên văn `L03-6-07`, nên trang không thêm được bước nào.
7. **Trực quan hóa (`L03-6-08`, `L03-6-01`):** màu tô của hình vuông được chứng nhận chưa có chú thích; hình `policy-square.svg` chưa được đặc tả trong storyboard mạch.
8. **Nhỏ:** liên kết `#/6/13`, `#/6/14`; danh sách thời lượng cũ; `L03-6-06` vẫn được ghi là trang "kiểm tra" hay "câu hỏi" ở dòng 11 và ở phần chung; lỗi chép "(hiện dần)" ở `L03-6-07`.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn hai câu cần tác giả trả lời; cả hai đã nêu ở lần trước và chưa có trả lời:
- **Trần của `L03-6-12`.** Trang "Bài tập: …" có hình nhưng không có lời giải trên mặt trang: trần là 60 (trang bài tập) hay 30 (trang có hình)? Quyết định đã chốt chỉ giữ trần 60 khi có hình cho trang "So sánh …", "Tổng kết: …", "Bảng …". Trang đang ở 41.
- **Bài của `L03-6-11`.** Storyboard dẫn "tin của điều phối viên" để đặt 03.8 ở mạch 6, nhưng tin này không có trong danh sách NT-RL-17. Giữ 03.8 và đổi mục 1 như đề xuất, hay đổi sang một bài khác của `exercises.md`?

## Bảng điểm

Tôi đọc điều kiện ≥ 9 cho "Ý đồ của mạch" và "Hiểu trực quan thuật toán" theo toàn bộ mục Kể lại. Mục này còn bốn chỗ "không rút ra được" (ở `L03-6-06`, `-07`, `-09`, `-10`), nên cả hai tiêu chí dừng ở 8,5, dù riêng ý 1 đã kể lại được đầy đủ.

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: ý 1 kể lại được đủ từ `L03-6-01`, `L03-6-03`, `L03-6-13`, nhưng mục Kể lại còn chỗ không rút ra được, nên chưa đạt điều kiện của mốc 9. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: phép kiểm ứng viên kể được bằng lời từng bước, kèm lý do; còn dòng (1) ở `L03-6-06` và lý do của dòng đầu ở `L03-6-07` chỉ có khẳng định. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: trình tự vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra nay đúng hoàn toàn; còn `L03-6-10` thiếu dòng kết luận và `L03-6-11` trùng nội dung `L03-6-07`. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: mọi cấu trúc chính đều đã có hình (hình vuông, hai sơ đồ, đường bao, MDP trái–phải); còn hình `L03-6-09` thiếu nhãn trục và hình `L03-6-08` thiếu chú thích màu tô. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mỗi công thức chính có dòng thay số, và nhãn lá cho $r$, $\gamma v$; còn bảng `L03-6-03` phân biệt $\gamma$ với $p$ chỉ bằng màu, và trục của hình `L03-6-09` chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: định lý có trực giác, ví dụ, bốn dòng chứng minh và dòng thay số; còn hệ quả `L03-6-07` thiếu lý do then chốt. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi bước của phép kiểm gắn với một giả thiết của định lý, và giới hạn đã gắn với `GIẢI-TUYẾN-TÍNH`; còn thiếu ý "mỗi nhánh một chính sách tất định" để nối sang việc liệt kê $\lvert\mathcal A\rvert^n$ chính sách. |
