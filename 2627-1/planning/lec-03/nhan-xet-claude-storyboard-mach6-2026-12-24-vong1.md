# Nhận xét của Claude CLI (thay Codex): storyboard mạch 6 "Phương trình Bellman tối ưu", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `8fe9873` cộng thay đổi chưa commit; 14 trang (L03-6-00, L03-6-01, L03-6-11, L03-6-02, L03-6-03, L03-6-04, L03-6-05, L03-6-06, L03-6-07, L03-6-08, L03-6-10, L03-5-06, L03-4-05, L03-6-09).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 6 "Phương trình Bellman tối ưu", Bài 03: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-6-11). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc xong mạch 6 trong `storyboard-mach.md`, phần chung và mục 5–6 của `ghi-chu.md`. Tôi kiểm lại mọi số của xe đua và gửi toàn bộ báo cáo dưới đây.

# Báo cáo storyboard Mạch 6 "Phương trình Bellman tối ưu" (Bài 03)

**Tóm lại:** mọi con số đều đúng và ranh giới với Bài 02 được giữ đúng. Hai lỗi lớn nằm ở trình tự:
- ví dụ có số (`L03-6-07`) nằm sau định lý, không đứng trước;
- bài tập tổng hợp 03.14 bị đặt ở mạch 7, không ở cuối mạch 6.

Ngoài ra, ba chỗ then chốt chưa có trên mặt trang. Sinh viên không tự kể lại được chúng:
- vì sao tầng phản hồi vẫn lấy trung bình (`L03-6-02`);
- đại lượng $u$ và lý do dòng (4) giữ được dấu (`L03-6-05`);
- công thức $q_*=\sum p[r+\gamma v_*]$, mà bảng ở `L03-6-08` cần đến (`L03-6-06`).

## Kể lại như sinh viên

*(Chỉ dùng mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ

Mạch trước cho thấy $\pi_1$ hơn ba chính sách tất định khác ở cả Mát và Nóng. Nhưng chính sách ngẫu nhiên lấp kín cả hình vuông. Mỗi điểm của hình vuông muốn biết giá trị thì phải giải một hệ, nên phép liệt kê chỉ chạm được bốn góc (`L03-6-01`).

Mạch này đổi tầng hành động của phương trình Bellman từ trung bình sang cực đại. Nó định nghĩa chính sách tham lam và phát biểu một định lý: nếu một vector thỏa phương trình tối ưu thì chính sách tham lam theo vector đó là tối ưu. Mạch dùng định lý để chứng nhận $\pi_1$ trên xe đua, đọc chính sách từ $q_*$, rồi nêu vì sao phương trình này không giải trực tiếp được.

- **Không rút ra được từ trang chiếu (`L03-6-01` → `L03-6-02`):** sinh viên không thấy vì sao giả sử "từ bước sau hành động tối ưu" lại giúp chứng nhận được trên cả hình vuông. Mặt trang không nói phương trình mới không còn chứa $\pi$, nên không cần liệt kê nữa. Phải đến câu nối "Kiểm thay cho liệt kê" ở `L03-6-04` mới thấy nối lại.

### 2. Các phương pháp

**(A) Phương trình Bellman tối ưu (`L03-6-02`)**
- *Ý tưởng:* nếu từ bước sau tác tử luôn đi tốt nhất, thì ở bước đầu chỉ cần chọn hành động cho số lớn nhất.
- *Cách làm:* ở mỗi trạng thái, xét từng hành động. Lấy trung bình theo các phản hồi của "thưởng một bước cộng giá trị chiết khấu của trạng thái kế". Rồi chọn số lớn nhất.
- *Vì sao giải được vấn đề:* phương trình không còn chứa chính sách, nên không phải liệt kê.
- *Khác phương pháp trước:* hình hai sơ đồ cho thấy phương trình kỳ vọng lấy trung bình theo $\pi$ ở tầng hành động, còn ở đây là cực đại.
- **Không rút ra được từ trang chiếu (`L03-6-02`):** vế sau của lập luận ("thì bước đầu chọn số lớn nhất") không có trên mặt trang, chỉ có tiền đề. Mặt trang cũng không giải thích vì sao tầng phản hồi vẫn lấy trung bình (do môi trường chọn, tác tử không chọn được).

**(B) Chính sách tham lam (`L03-6-03`)**
- Chỉ chọn các hành động đạt cực đại. Nếu có sẵn $q$ thì chỉ cần so các số $q(s,\cdot)$, không cần $p$. Sinh viên kể lại được.

**(C) Chứng nhận tối ưu (`L03-6-04`, `L03-6-05`, `L03-6-07`, `L03-6-08`)**
- *Các bước:*
  1. Lấy một ứng viên $v$.
  2. Với mỗi cặp trạng thái–hành động, tính số trong dấu cực đại.
  3. Ở mỗi trạng thái, lấy số lớn nhất và so với $v$.
  4. Nếu bằng ở mọi trạng thái, chính sách chọn hành động đạt cực đại là tối ưu.
- *Vì sao đúng:*
  - chính sách tham lam biến phương trình tối ưu thành phương trình kỳ vọng của chính nó, mà phương trình này có nghiệm duy nhất;
  - chính sách bất kỳ chỉ lấy trung bình, nên sau một bước không vượt cực đại;
  - chuỗi Neumann giữ phần thua ấy qua mọi bước.
- *Khác phép giải hệ:* không giải hệ nào cho từng chính sách. Đây là "kiểm thay cho liệt kê" (`L03-6-04`), và chỉ kiểm được một nghiệm cho trước (`L03-6-09`).
- **Không rút ra được từ trang chiếu (`L03-6-05`):**
  - vì sao hàng $s$ của $r_{\pi'}+\gamma P_{\pi'}v$ là trung bình theo $\pi'$ của các số trong dấu cực đại (dòng (2) cần ý này);
  - $u$ đo gì;
  - vì sao dòng (4) giữ được dấu. Chú giải chỉ ghi "Neumann", còn "Lời giải: không." không nêu lý do.
- **Không rút ra được từ trang chiếu (`L03-6-07`):** ứng viên $(3{,}5;2{,}5)$ lấy từ đâu (đó là nghiệm hệ của $\pi_1$). Mặt trang cũng không viết bước so cực đại với $v(\mathrm M)$, trong khi đó chính là phép kiểm.

**(D) Đọc chính sách từ $q_*$ (`L03-6-06`, `L03-6-08`)**
- Ở mỗi hàng của bảng $q_*$, chọn ô lớn nhất.
- **Không rút ra được từ trang chiếu (`L03-6-06` → `L03-6-08`):** vì sao các số ở `L03-6-07` lại chính là $q_*$. Mặt trang thiếu $q_*(s,a)=\sum p[r+\gamma v_*(s')]$.

**(E) Giải trực tiếp, nêu như giới hạn (`L03-6-09`)**
- Liệt kê $\lvert\mathcal A\rvert^n$ chính sách tất định, mỗi lần giải tốn khoảng $\tfrac23n^3$ phép tính và cần $p$. Backgammon có khoảng $10^{20}$ trạng thái.
- **Không rút ra được từ trang chiếu (`L03-6-09`):** vì sao cực đại phá tính tuyến tính. Ý này chỉ có một cụm chữ trong ô bảng.

### 3. Các công thức chính

- **Phương trình tối ưu (`L03-6-02`):**
  - $v_*(s)$ là giá trị tối ưu ở $s$;
  - (1) $\max_a$ chọn hành động tốt nhất;
  - (2) $p(s',r\mid s,a)$ lấy trung bình theo phản hồi;
  - $r$ và $\gamma v_*(s')$ chỉ phân biệt được bằng màu và nhờ mạch 2, trang này không ghi nhãn. Chấp nhận được nếu trang có phương trình kỳ vọng để đặt cạnh.
- **arg max (`L03-6-03`):** tập các hành động đạt cực đại. Kể lại được.
- **Định lý (`L03-6-04`):**
  - (a) giá trị của chính sách tham lam bằng $v$;
  - (b) không chính sách nào vượt $v$ ở trạng thái nào;
  - (c) $v$ chính là $v_*$.
  - Mặt trang không nhắc $\Pi$ gồm cả chính sách ngẫu nhiên, trong khi bài toán ở `L03-6-01` hỏi đúng điều đó.
- **Bốn dòng chứng minh (`L03-6-05`):** dòng (1) và (2) kể lại được một phần. Dòng (3): không rút ra được ý nghĩa của $u$. Dòng (4): không rút ra được vì sao giữ dấu. Mặt trang cũng không nói dòng (1) cho (a) và dòng (4) cho (b).
- **Phương trình cho $q_*$ (`L03-6-06`):**
  - $\max_{a'}q_*(s',a')$ đóng vai $v_*(s')$;
  - $v_*=\max_a q_*$.
  - Không rút ra được vì sao hệ quả đúng (không có dòng lý do nào) và nối với bảng ra sao.
- **Bảng (`L03-6-07`):** mỗi hàng là một số trong dấu cực đại tại ứng viên. Không rút ra được số $\tfrac12$ nào là $\gamma$, số nào là $p$: cả hai đều bằng $\tfrac12$ và $\gamma$ không được tô màu $\tB$.
- **Câu hỏi chi phí 13 (`L03-6-10`):** $-12$ là thưởng sau khi trừ chi phí, $\tfrac12$ ngoài ngoặc là $\gamma$, trong ngoặc là trung bình hai trạng thái kế. Kể lại được.

## Kiểm trình tự NT-RL-14 (mười bước) và các yêu cầu

| Bước | Nơi trên deck | Nhận xét |
|---|---|---|
| 1 Bài toán và giới hạn Bài 02 | `L03-1-05` (chọn đều "?") | Đạt |
| 2 Ví dụ chung xe đua | `L03-1-06` | Đạt |
| 3 Ứng dụng có nguồn | `L03-1-08` (Szepesvári 2010; Bertsekas 2020) | Đạt |
| 4 Tính chất | mạch 2, 3 | Đạt |
| 5 Ý tưởng và một bước tính tay | `L03-3-08` | Đạt (nằm cuối mạch 3, ngay trước mạch 4) |
| 6 Listing và chạy tay hiện dần | `L03-4-01`, `-02` → `L03-4-03` … `-05` | Đạt |
| 7 Trang "Cài đặt" | `L03-4-06` | Đạt |
| 8 Trang "Hội tụ" | `L03-4-07` | Đạt |
| 9 Cải tiến | mạch 5, mạch 6 | Đạt về vị trí. **Lệch bên trong mạch 6:** ví dụ có số đứng sau phát biểu |
| 10 Câu hỏi, bài tập | `L03-6-05`, `L03-6-10`, `L03-6-11` | "Câu hỏi:" và "Bài tập: …" đều có. **Lệch:** bài tổng hợp 03.14 kèm lời giải đặt ở `L03-7-05`, `L03-7-06` (mạch Tổng kết), không ở cuối mạch nội dung cuối là mạch 6 |

**Trình tự khái niệm của mạch 6** (vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra):
- Hiện tại: 01 vấn đề → 02 trực giác → **03, 04, 05, 06 phát biểu** → **07, 08 vừa là ví dụ có số vừa là vận dụng** → 09 giới hạn → 10, 11 kiểm tra.
- Như vậy ví dụ có số đi sau phát biểu.

**Ranh giới với Bài 02:**
- Mạch không định nghĩa lại MDP, lợi tức, $v_\pi$, $q_\pi$. Đạt.
- Mọi khối kết quả ghi "Giả thiết chung" ($\gamma<1$, MDP hữu hạn). Đạt.
- Sự tồn tại nghiệm chỉ dẫn nguồn (Szepesvári 2010) ở `L03-6-04`. Đạt.
- **Một chỗ lệch mức chắc chắn:** hệ quả ở `L03-6-06` ghi "Giả thiết chung; với mọi cặp $(s,a)$". Câu này bỏ mất giả thiết "$v_*$ là nghiệm của (6.1)" mà Hệ quả 03.18 trong ghi chú có. Chính giả thiết này dựa vào phần chỉ dẫn nguồn.

**Số liệu:** tôi kiểm lại toàn bộ và đều đúng.
- Bốn số trong bảng: $2{,}75$; $3{,}5$; $2{,}5$; $-10$.
- Với $\gamma=0{,}9$: $(15{,}5;14{,}5)$.
- Với chi phí 13: $v=(-\tfrac{67}3;-23)$ và $q_*(\mathrm N,\mathrm{ch})=-\tfrac{70}3$.

## Đề xuất theo trang

**Trình tự mới của mạch** (không thêm hay bớt trang nội dung): 01 → 02 → **07** → 03 → 04 → 05 → 06 → **08** → 09 → 10 → 11 → **03.14 đề → 03.14 lời giải** (chuyển từ mạch 7).
- Mạch 6 thành 14 trang, khoảng 27 phút. Mạch 7 còn 8 trang, khoảng 9 phút. Tổng vẫn 69 trang, 120 phút.
- Cách xếp này khớp cả trình tự khái niệm lẫn vòng cải tiến rút gọn: ý tưởng → dòng đổi được tô → một bước tính tay → lý thuyết → đánh giá.

**`L03-6-01` (bài toán):**
- Đưa "liệt kê: 4 góc" thành nhãn hình (≤ 5 âm tiết), bỏ dòng chữ 12 âm tiết.
- Hình giữ giá trị ở bốn góc để sinh viên tự thấy $\pi_1$ là ứng viên.

**`L03-6-02` (trực giác):**
- Câu nối mới: "Từ bước sau tối ưu, bước đầu chọn hành động lớn nhất." (12 âm tiết).
- Thêm một công thức hiển thị nhạt ở trên: phương trình kỳ vọng, với $\sum_a\pi(a\mid s)$ được tô làm "dòng đổi". Trang vẫn có 2 công thức hiển thị.
- Chú giải: "(1) cực đại theo $a$: không còn $\tC\pi$ · (2) môi trường chọn: vẫn trung bình".
- Hình ghi nhãn "trung bình theo $\pi$" và "cực đại theo $a$".
- Số đếm khoảng 27, dưới trần 30.

**`L03-6-07` (chuyển lên vị trí thứ 3, làm ví dụ có số):**
- Câu nối: "Ứng viên $\tD{v_{\pi_1}}=(3{,}5;2{,}5)$: tính bốn số trong cực đại."
- Đầu cột "phép tính" đổi thành "thưởng + $\gamma$ · trung bình kế".
- Bọc $\tB{\tfrac12}$ cho $\gamma$ ở mọi hàng để phân biệt với $p$.
- Hai dòng cực đại ghi rõ "$=3{,}5=\tD v(\mathrm M)$" và "$=2{,}5=\tD v(\mathrm N)$".
- Thêm dòng hiện dần: "Chọn đều ở Mát: $\tfrac12\cdot2{,}75+\tfrac12\cdot3{,}5=3{,}125\le3{,}5$". Đây là dòng thay số cho bước (2) của chứng minh.
- Số đếm khoảng 32, dưới trần 40.

**`L03-6-03`:** thêm dòng hiện dần "Tham lam theo $\tD{v_{\pi_1}}$: chính $\tC{\pi_1}$." (khoảng 34 âm tiết).

**`L03-6-04`:** đổi "Vậy $\pi$ tối ưu." thành "Vậy $\pi$ tối ưu, kể cả trước chính sách ngẫu nhiên." (khoảng 38–40, ở trần). Câu này nối định lý về đúng bài toán của `L03-6-01`.

**`L03-6-05`:**
- Ở cuối dòng (1) và dòng (4) của khối `aligned`, ghi $\Rightarrow\text{(a)}$ và $\Rightarrow\text{(b)}$ (không tính âm tiết).
- Chú giải: "(1) tham lam: trung bình bằng cực đại; nghiệm duy nhất · (2) trung bình ≤ cực đại · (3) $u$: phần thua sau một bước · (4) Neumann".
- Câu hỏi đổi thành "Dòng (4) dùng tính chất nào của $P_{\pi'}$?". Lời giải: "phần tử không âm, giữ dấu ≥ 0."
- Số đếm khoảng 46, dưới trần 50.

**`L03-6-06`:**
- Bỏ câu nối.
- Giả thiết ghi: "Giả thiết chung; $\tD{v_*}$ thỏa phương trình tối ưu".
- Công thức hiển thị thứ nhất: $q_*(s,a)=\sum p[r+\gamma v_*(s')]$, $v_*=\max_a q_*$. Công thức thứ hai là dạng đệ quy.
- Thêm dòng "**Ý tưởng chứng minh.** thế $v_*(s')=\max_{a'}q_*(s',a')$ vào dòng đầu."
- Viết "với mọi trạng thái, hành động" bằng chữ để giữ ≤ 4 ký hiệu nội dòng. Số đếm khoảng 37.

**`L03-6-08` (vận dụng):**
- Tiêu đề: "Ví dụ: $\pi_1$ tối ưu trên cả hình vuông; đọc chính sách từ $q_*$".
- Câu nối: "Theo định lý: $\pi_1$ tối ưu; đọc chính sách từ $q_*$."
- Thêm hình `policy-square` thu nhỏ: cả miền tô một màu, góc $(1,0)$ đánh dấu sao, nhãn "$\pi_1$ trội cả miền". Hình khép lại câu hỏi của `L03-6-01`.
- Bỏ dòng "Kết luận" vì hình thay cho nó. Số đếm khoảng 27, dưới trần 30.

**`L03-6-09`:**
- Thay hàng "Phi tuyến" bằng hình `bellman-max-kink.svg`:
  - trục ngang là $v(\mathrm M)$ từ 0 đến 8, giữ $v(\mathrm N)=2{,}5$;
  - đường "chậm" $1+\tfrac12x$ và đường "nhanh" $2{,}625+\tfrac14x$;
  - đường bao trên tô đậm, gãy tại $x=6{,}5$;
  - đường chéo $y=x$ cắt đường bao tại $x=3{,}5$;
  - tại $x=3{,}5$ hai đường có độ cao $2{,}75$ và $3{,}5$, đúng hai ô của bảng.
- Nhãn hình: "chậm", "nhanh", "nghiệm 3,5".
- Hình cho thấy nhánh đạt cực đại đổi theo chính $v$, nên không viết được thành một hệ tuyến tính. Số đếm khoảng 28.

**`L03-6-10`:**
- Câu nối dùng chữ "ứng viên $v$" thay cho "$v_*$".
- Có thể thêm: "**Diễn giải:** lái chậm mất 12 ngay và hơn 11 về sau; dừng ngay chỉ mất 23." Số đếm khoảng 40, người viết đo lại.

**`L03-6-11` và 03.14:** chuyển nguyên `L03-7-05`, `L03-7-06` ra sau `L03-6-11`. Chuyển câu nối ra của mạch sang trang lời giải của 03.14.

## Điểm trừ

1. **Mạch dẫn dắt – lệch trình tự (`L03-6-03` … `L03-6-07`):** ví dụ có số đứng sau phát biểu. Sửa bằng trình tự mới ở trên.
2. **Mạch dẫn dắt – lệch bước 10 (`L03-7-05`, `L03-7-06`):** bài tổng hợp có lời giải không nằm ở cuối mạch 6. Sửa bằng cách chuyển hai trang này.
3. **Mạch dẫn dắt (`L03-6-01` → `L03-6-02`):** chỗ chuyển thiếu lý do ("không còn $\pi$").
4. **Hiểu trực quan (`L03-6-02`):** thiếu vế "chọn số lớn nhất" và lý do tầng phản hồi vẫn lấy trung bình.
5. **Hiểu trực quan, Cân bằng trực giác–chứng minh (`L03-6-05`):** $u$ và dòng (4) chỉ có công thức, lời giải "không." không nêu lý do.
6. **Liên kết ví dụ–toán (`L03-6-07`):** $\gamma$ và $p$ không phân biệt được, thiếu bước so với $v(\mathrm M)$, $v(\mathrm N)$, không nói ứng viên lấy từ đâu.
7. **Liên kết ví dụ–toán (`L03-6-06`, `L03-6-08`):** thiếu $q_*=\sum p[r+\gamma v_*]$, nên cột $q_*$ phải đoán.
8. **Cân bằng trực giác–chứng minh (`L03-6-06`):** hệ quả không có dòng lý do và bỏ giả thiết "$v_*$ thỏa phương trình tối ưu".
9. **Trực quan hóa (`L03-6-08`, `L03-6-09`):** sinh viên không thấy được trên hình rằng chứng nhận phủ cả hình vuông và rằng cực đại làm mất tính tuyến tính.
10. **Từ lý thuyết đến thuật toán (`L03-6-09`):** hàng "Phi tuyến" không nói được vì sao `GIẢI-TUYẾN-TÍNH` không giải được phương trình.

## Câu hỏi cho tác giả

- Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định.
- Cần tác giả xác nhận một chỗ. Storyboard ghi "tin của điều phối viên" đặt 03.14 ở mạch 7, nhưng tin này không có trong danh sách quyết định đã chốt (NT-RL-17). Vì vậy tôi theo luật "bài tổng hợp ở cuối mạch nội dung cuối" và tính thành điểm trừ 2.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: vì sao cần thì thấy rõ từ `L03-6-01`, nhưng cách mạch giải vấn đề (phương trình không còn chứa $\pi$) phải đoán ở `L03-6-02`. |
| Hiểu trực quan thuật toán | 7,5 | Giữa 7 và 8: nói được vì sao chứng nhận đúng, nhưng bước then chốt ở `L03-6-05` và lý do tầng phản hồi ở `L03-6-02` chỉ có công thức hoặc thiếu hẳn. |
| Mạch dẫn dắt | 7 | Mốc 7: các trang đúng, nhưng ví dụ có số đứng sau phát biểu, bài tổng hợp nằm ngoài mạch, và chỗ chuyển `L03-6-01` → `L03-6-02` đột ngột. |
| Trực quan hóa | 8 | Mốc 8: hai hình mang ý chính, nhưng phần chứng nhận trên cả miền và tính phi tuyến vẫn chỉ có chữ (`L03-6-08`, `L03-6-09`). |
| Liên kết ví dụ–toán | 7,5 | Giữa 7 và 8: bảng ở `L03-6-07` là dòng thay số, nhưng $\gamma$ không phân biệt được với $p$ và cột $q_*$ ở `L03-6-08` không có công thức trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: định lý có cả trực giác và ý tưởng chứng minh, còn hệ quả ở `L03-6-06` thiếu dòng lý do và thiếu một giả thiết. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: định lý sinh ra cách chứng nhận và cách đọc chính sách, nhưng giới hạn "phi tuyến" chưa gắn với `GIẢI-TUYẾN-TÍNH`. |
