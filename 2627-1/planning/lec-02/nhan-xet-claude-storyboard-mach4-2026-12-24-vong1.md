# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Lợi tức chiết khấu", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 17 trang (L02-4-01, L02-4-02, L02-4-03, L02-4-04, L02-4-05, L02-4-06, L02-4-07, L02-4-08, L02-4-00, L02-05-00, L02-1-02, L02-05-10, L02-05-12, L02-05-03, L02-3-08, L02-05-16, L02-2-03).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,0; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Lợi tức chiết khấu", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài khái niệm này, theo các điểm sau:
- Bài không có thuật toán chính.
- Mạch mở đầu nêu bài toán, ví dụ chung (xe đua) và ứng dụng thực tế có nguồn.
- Các mạch khái niệm đi theo vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra.
- Mỗi mạch nội dung có một "Câu hỏi:".
- Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối.
- $v_\pi$, $q_\pi$ tính không qua phương trình Bellman, vì phương trình này thuộc Bài 03.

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

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-4-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Rà soát storyboard mạch 4 "Lợi tức chiết khấu" (Bài 02, `L02-4-00` … `L02-4-08`)

Cách đọc: phần kể lại chỉ dùng mục "Mặt trang" và hình dự kiến. Storyboard mạch chỉ ghi tên tệp hình (`discount-weights.svg`, `absorbing-state.svg`), không tả nội dung hình. Vì vậy tôi lấy mô tả hình từ chú thích ảnh tương ứng trong `ghi-chu.md`:
- ba biểu đồ cột với γ = 0; 0,5; 0,9, mỗi biểu đồ có k = 0…7;
- ba nút M, N, Q, với vòng tự về ở Q ghi phần thưởng 0.

---

## Kể lại như sinh viên

### 1. Ý đồ của mạch

Nếu xe lái chậm mãi thì mỗi bước nhận 1, nên tổng phần thưởng là 1, 2, 3, … và không dừng ở số nào. Mạch này nhân phần thưởng đến muộn với một trọng số giảm dần (hệ số γ) để tổng thành một số hữu hạn. Mạch đi theo thứ tự:
- bảng tổng riêng;
- định nghĩa lợi tức G_t;
- vai trò của γ (hình cột);
- cách tính G_t từng bước và chặn của nó;
- tính ngược trên quỹ đạo mẫu;
- trạng thái hấp thụ;
- ba cách hiểu trọng số;
- câu hỏi với γ = 0.

**Không rút ra được từ trang chiếu (`L02-4-01`):** vì sao tổng vô hạn là vấn đề. Mặt trang chỉ nói "tổng có thể vô hạn", không nói rằng hai cách lái cùng cho ∞ thì không so được. Sinh viên thấy được việc mạch làm, nhưng không thấy mạch cần làm việc đó để làm gì.

### 2. Các phương pháp (bài không có thuật toán; đây là hai phép tính và một quy ước của mạch)

**a) Chiết khấu.**
- **Ý tưởng:** phần thưởng càng đến muộn thì nhân với trọng số càng nhỏ.
- **Các bước:** lấy phần thưởng kế tiếp với trọng số 1; phần thưởng sau đó nhân γ; phần thưởng sau nữa nhân γ²; … rồi cộng tất cả.
- **Vì sao giải được vấn đề:** bảng `L02-4-01` cho thấy tổng dừng ở 2. Lý do tổng quát (tổng bị chặn) ở `L02-4-04`.
- **Khác lợi tức của Bài 01:** Bài 01 cộng đều mọi phần thưởng; ở trang chiếu chỉ thấy điều này qua hàng "không chiết khấu".
- **Không rút ra được (`L02-4-01`):** hàng bảng ghi "trọng số (½)^k" trong khi các cột đánh số n. Chữ k chưa có nghĩa, sinh viên phải tự đoán phần thưởng thứ n mang (½)^(n−1).
- **Không rút ra được (`L02-4-02`):** k là "số bước chờ" chỉ đọc được từ chỉ số trong công thức, không có lời nào nói ra.

**b) Tính ngược lợi tức.**
- **Ý tưởng:** lợi tức từ bước t bằng phần thưởng kế tiếp cộng γ nhân lợi tức từ bước sau.
- **Các bước:** đặt lợi tức ở bước cuối bằng 0, rồi đi lùi từng bước: nhân kết quả vừa có với ½ và cộng phần thưởng của bước đó (bảng `L02-4-05`).
- **Khác cách trước:** không phải cộng chuỗi, mỗi bước chỉ một phép nhân và một phép cộng.
- **Không rút ra được (`L02-4-04`):** vì sao đẳng thức đúng. Dòng "Tách số hạng đầu, so với chuỗi hình học" không cho thấy phần còn lại sau R_{t+1}, khi rút γ ra, chính là G_{t+1}.
- **Không rút ra được (`L02-4-04`, `L02-4-05`):** vì sao được khởi đầu từ G_T = 0. Công thức ở `L02-4-02` là tổng tới ∞, mà quỹ đạo dừng ở T = 4. Câu trả lời "sau T phần thưởng bằng 0" chỉ đến ở `L02-4-06`, sau khi đã dùng.

**c) Trạng thái hấp thụ.**
- **Ý tưởng:** sau khi kết thúc, trạng thái tự quay về chính nó với phần thưởng 0, nên một công thức tổng vô hạn dùng được cho cả lượt dừng lẫn lượt không dừng.
- **Không rút ra được (`L02-4-06`):** câu nối "Hai loại nhiệm vụ cần một công thức chung" nêu một nhu cầu mà sinh viên không còn cảm thấy, vì đã dùng công thức đó ba trang liền. "Hai loại nhiệm vụ" cũng không được nhắc lại; khái niệm này có ở `L02-2-05`, cách hơn 15 trang.

**d) Ba cách hiểu trọng số (`L02-4-07`).**
- **Không rút ra được (`L02-4-07`):** vì sao "dừng với xác suất 1−γ mỗi bước" lại tương đương trọng số γ^k. Mắt xích "còn chạy sau k bước với xác suất γ^k" không có trên trang.
- Mục "Tổng hữu hạn" lặp `L02-4-04`(b). Mục "Lãi suất" kể lại được nhưng không có số.

### 3. Các công thức chính

**$G_t=\sum_k\gamma^kR_{t+k+1}$ (`L02-4-02`).**
- (1) trọng số, (2) phần thưởng: có chú giải.
- t: bước bắt đầu tính. Trang không nói, nhưng đoán được.
- Kết quả dùng để làm gì (so sánh quỹ đạo, cách lái): **không rút ra được** từ trang chiếu (`L02-4-02`).
- Dòng "Ví dụ." không chỉ ra γ = ½ và R = 1, nên sinh viên phải tự ghép với công thức.

**$\gamma\in[0,1],\ T=\infty\Rightarrow\gamma<1$ (`L02-4-02`).**
- **Không rút ra được:** T là gì. Ký hiệu này đặt ở mạch 2 và không được nhắc lại.
- Vì sao cần γ < 1 thì suy được từ hàng "không chiết khấu → ∞" ở `L02-4-01`, nếu sinh viên tự nối.

**$G_t=R_{t+1}+\gamma G_{t+1}$ (`L02-4-04`).**
- R_{t+1} là phần thưởng kế tiếp; γG_{t+1} là lợi tức từ bước sau, bị giảm một lần γ vì phải chờ một bước.
- **Không rút ra được:** ý "vì chờ một bước" không có lời nào nói ra.

**$\lvert G_t\rvert\le R_{\max}/(1-\gamma)$ (`L02-4-04`).**
- R_max là chặn của phần thưởng; 1/(1−γ) là tổng mọi trọng số.
- **Không rút ra được:** cả nghĩa "tổng trọng số" của 1/(1−γ) lẫn đường tính ra số 20 (R_max = 10, γ = ½). Storyboard để đường tính này ở ghi chú diễn giả.

**$R_k=0\ (k>T)$ (`L02-4-06`):** đo được, kể lại được.

---

## Kiểm trình tự NT-RL-14 (bài khái niệm)

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt: không listing, không chạy tay, `data-mach="khai-niem"`. |
| Mở đầu: bài toán, ví dụ chung xe đua, ứng dụng có nguồn | Đạt (theo `storyboard-chung.md`): `L02-1-05`, `L02-1-06`, `L02-1-08` (Szepesvári 2010), `L02-1-09` (Gymnasium). |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Lệch ở ba chỗ, xem bên dưới.** |
| Có "Câu hỏi:" | Đạt: `L02-4-08`. |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt, ngoài mạch này: `L02-6-11`, `L02-6-12`. |
| $v_\pi$, $q_\pi$ không qua Bellman | Đạt trong mạch 4. Hệ thức `L02-4-04`(a) nói về lợi tức của một quỹ đạo, không phải kỳ vọng. Lưu ý cho mạch 5: không lấy kỳ vọng hai vế của (a) để tính $v_\pi$. Câu nối "cần lấy kỳ vọng" ở `L02-4-08` không được dẫn tới việc đó. |

**Ba chỗ lệch trình tự (trừ vào "Mạch dẫn dắt"):**

1. **`L02-4-06` đặt sau phần đã dùng nó.** `L02-4-02` viết tổng tới ∞ cho cả lượt hữu hạn. `L02-4-04` và `L02-4-05` khởi đầu từ G_T = 0. Định nghĩa phụ giải thích hai việc này chỉ đến sau phần vận dụng của nó.
2. **`L02-4-04` phát biểu mà không có trực giác hay ví dụ có số đi trước.** Trang đi thẳng từ câu nối sang Mệnh đề.
3. **`L02-4-07` có kết quả nhưng không có ví dụ có số hay vận dụng**, và một trong ba mục lặp lại `L02-4-04`(b).

Ngoài ra có một chỗ chuyển thiếu lý do: câu nối ở `L02-4-08` ("Lợi tức còn ngẫu nhiên") nêu một ý mà không trang nào của mạch cho thấy. Cả mạch chỉ có một quỹ đạo và một chuỗi tất định.

---

## Góp ý theo trang (ưu tiên trước: những chỗ "không rút ra được")

### Thứ tự đề xuất (giữ 9 trang)

`L02-4-00` → `-01` → `-02` → **`-06` (trạng thái hấp thụ)** → `-03` → `-04` → `-05` → `-07` → `-08`

Lý do:
- Định nghĩa G_t được hoàn tất ngay: tổng tới ∞ có nghĩa cho cả quỹ đạo mẫu.
- Hình trọng số (`-03`) đi liền trước Mệnh đề, nên tổng chiều cao cột dẫn thẳng sang chặn (b).
- Tính ngược (`-05`) đến sau khi G_T = 0 đã có lý do.

### `L02-4-01`: thêm lý do và làm rõ chữ k
- Câu nối mới: "Lượt không dừng ($T=\infty$) thì tổng có thể vô hạn." Câu này nhắc lại T đúng nơi cần, để display ở `-02` đọc ngược về được.
- Thêm một dòng: "Tổng vô hạn không so được hai cách lái." Đây là ý đồ đang thiếu.
- Bảng thành bốn hàng: phần thưởng (1 1 1 1); trọng số (1, ½, ¼, ⅛); tổng không chiết khấu; tổng có chiết khấu. Như vậy không còn ký hiệu (½)^k lệch với cột n. Số trong ô không tính vào số đếm.
- Rút fragment còn "Hệ số chiết khấu (discount factor) ½: tổng về $\frac1{1-1/2}=2$."
- Ước tính khoảng 38 trên trần 40.

### `L02-4-02`: nối dòng ví dụ với các số hạng
- Dòng ví dụ mới: "**Ví dụ.** $\gamma=\tfrac12$, $R=1$ mọi bước: $1+\tfrac12+\tfrac14+\cdots=2$." Trang có 3 ký hiệu nội dòng, không thêm âm tiết.
- Dòng trực quan mới: "**Trực quan.** Mỗi bước chờ nhân trọng số thêm $\gamma$." Dòng này giải thích chữ k (k là số bước chờ) với số âm tiết gần như cũ (≈ 40).

### `L02-4-06` (chuyển lên sau `-02`): đặt vấn đề bằng chính ví dụ chung
- Câu nối mới: "Quỹ đạo mẫu dừng ở bước 4."
- Thay `absorbing-state.svg` (hoặc vẽ thêm) bằng hình **hai dòng thời gian** cùng khung với `termination-truncation.svg` của mạch 2:
  - dòng trên: "lượt không dừng", các ô phần thưởng 1, 1, 1, …;
  - dòng dưới: "dừng ở T=4", các ô 2, 1, 2, −10, rồi các ô 0, 0, 0, … tô xám, cạnh nút Q có vòng tự về.
- Hai dòng cùng thành chuỗi vô hạn, nên công thức tổng tới ∞ áp được cho cả hai. Nhãn hình đều ≤ 5 âm tiết, nên không tính vào số đếm.
- Ước tính ≈ 25 trên trần 30.

### `L02-4-03`: sửa chỗ lệch số và cho hình mang chặn
- Hình có k = 0…7 nhưng chữ trên trang dẫn $0{,}9^{10}$. Cần vẽ tới k = 10 và đánh dấu cột k = 10 cao ≈ 0,35, hoặc đổi chữ thành $0{,}9^{7}\approx0{,}48$.
- Ghi ở góc mỗi biểu đồ con "tổng = 1", "tổng = 2", "tổng = 10" (nhãn ngắn). Biểu đồ γ = ½ khi đó trùng hàng trọng số ở `-01`. Con số 1/(1−γ) có nghĩa "tổng chiều cao cột" trước khi xuất hiện trong chặn.

### `L02-4-04`: cho thấy lý do ngay trong công thức
Display (a) dùng `\underbrace`, kèm điều kiện cuối:

$$G_t=\tA{R_{t+1}}+\tB\gamma\,\underbrace{\bigl(\tA{R_{t+2}}+\tB\gamma\tA{R_{t+3}}+\cdots\bigr)}_{G_{t+1}},\qquad G_T=0$$

- Display này vừa phát biểu vừa chứng minh (a). Nó cũng đưa G_T = 0 ra khỏi dòng chữ, nên bớt một ký hiệu nội dòng.

Display (b) cũng chứa luôn dòng chứng minh:

$$\lvert G_t\rvert\le R_{\max}\,(1+\tB\gamma+\tB{\gamma^2}+\cdots)=\frac{R_{\max}}{1-\tB\gamma}$$

- "1+γ+γ²+…" chính là "tổng cột" của `-03`.

Các dòng chữ:
- Thêm **Trực quan** trên số của bảng `-01`, đặt trước Mệnh đề hoặc ngay dưới (a): "**Trực quan.** Bảng lái chậm mãi: $1{,}875=1+\tfrac12\cdot1{,}75$." Dòng này là một tổng riêng hữu hạn, không phải kỳ vọng, nên không vượt sang Bellman.
- "**Ý nghĩa:** xe đua $\lvert G_t\rvert\le10/(1-\tfrac12)=20$." Dòng này cho đường tính ra số 20 trên mặt trang.
- Có thể bỏ dòng "Chứng minh." vì hai display đã là đường tính, hoặc rút còn "**Chứng minh.** Nhóm phần sau $R_{t+1}$; chặn mỗi số hạng."

Ước tính khoảng 28 âm tiết và 4 ký hiệu nội dòng.

### `L02-4-05`: vẽ chiều đi ngược và kiểm lại bằng định nghĩa
- Thay dòng "Quỹ đạo mẫu: …" bằng một dải hình.
  - Hàng trên: M –nh, 2→ N –ch, 1→ M –nh, 2→ N –nh, −10→ Q. Dải này nhắc lại quỹ đạo của `L02-2-03`, cách hơn 20 trang.
  - Hàng dưới: ô G_4 = 0, G_3, …, G_0 hiện dần từ phải sang trái, khớp với fragment của bảng; mỗi mũi tên lùi ghi "×½, +R".
  - Nhãn γ = ½ và T = 4 đặt trong hình.
- Giữ bảng: công thức ở đầu cột, mỗi dòng một bước.
- Thêm "**Cách khác:** cộng trực tiếp $2+\tfrac12\cdot1+\tfrac14\cdot2+\tfrac18\cdot(-10)=1{,}75$." Dòng này nối hệ thức truy hồi với định nghĩa và cho thấy số ⅛ đến từ đâu.
- Rút "Diễn giải:" còn "−10 đến muộn nên chỉ góp $-1{,}25$."
- Nếu còn chỗ, thêm "Mọi $G_t$ trong $[-20,20]$." Mục "Câu chuyện" của storyboard nói `-05` kiểm lại chặn 20, nhưng mặt trang chưa có dòng này.
- Ước tính ≤ 30, có hình, 4 ký hiệu nội dòng.

### `L02-4-07`: bỏ phần lặp, vẽ cách hiểu xác suất dừng
- Bỏ mục "Tổng hữu hạn", vì `-04`(b) đã có.
- Vẽ **hình quá trình dừng:** một dãy ô bước 0, 1, 2, 3. Mỗi mũi tên sang phải ghi "còn chạy γ", mỗi mũi tên thoát xuống ghi "dừng 1−γ". Trên mỗi ô ghi xác suất còn chạy: 1, γ, γ², γ³. Các ô này có cùng chiều cao với cột trọng số của `-03`.
- Mặt trang còn ba dòng:
  - câu nối;
  - "Xác suất dừng: mỗi bước dừng với xác suất $1-\gamma$.";
  - "**Ví dụ.** $\gamma=\tfrac12$, lái chậm mãi: tổng trung bình đến lúc dừng là 2." Con số này bằng G_0 ở `-01`, nên nối được với ví dụ chung.
- Đổi tiêu đề thành "Trọng số $\gamma^k$ như xác suất còn chạy".
- Mục "Lãi suất" không còn chỗ trong trần 30. Có thể để lại ở ghi chú bài giảng (Nhận xét 02.11). Nếu tác giả muốn giữ trên deck, trang phải bỏ hình và dùng trần 40.

### `L02-4-08`: cho lý do của câu nối
- Đổi câu nối thành "Cùng cách lái, quỹ đạo khác cho lợi tức khác." Có thể thêm một dòng kết quả: "nhanh ở Mát, xe có thể ở lại Mát". Như vậy "lấy kỳ vọng" ở mạch 5 có lý do ngay trên mặt trang.
- Câu hỏi và các phương án giữ nguyên. Câu hỏi tốt: kiểm đúng hiểu nhầm "γ = 0 xóa cả R_1".

### Nhỏ
- `L02-4-04` đặt hai thứ mới trên một trang: phép truy hồi, và chặn cùng ký hiệu R_max. Theo luật "≤ 1 phần tử mới" thì đây là chỗ cần cân nhắc (xem câu hỏi 1 bên dưới).
- `L02-4-07` ghi "Lãi suất: thưởng sau một bước bằng γ lần thưởng ngay". Nên viết "đáng giá bằng γ lần" để khỏi hiểu là số tiền thưởng thật bị đổi.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn hai điểm cần tác giả quyết:

1. **Mệnh đề 02.10 có tính là một phần tử mới không?** Nếu tính (a) và (b) là hai phần tử mới, `L02-4-04` vượt luật "≤ 1 phần tử mới". Muốn tách thì phải thêm một trang (deck có 70/72 trang, nhưng luật đòi kèm trang được gộp). Ứng viên gộp là bỏ hẳn `L02-4-07` và đưa "xác suất dừng" vào trang chặn.
2. **Nên ghi nội dung hình dự kiến vào storyboard.** Storyboard mạch chỉ ghi tên tệp hình. Nên ghi thành phần và số của hình (dải k, nhãn) vào mục "Mặt trang", để người dựng và người chấm thấy chỗ lệch như $0{,}9^{10}$ với k ≤ 7.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa mốc 7 và 8: thấy rõ việc của mạch (tổng vô hạn thành hữu hạn), nhưng lý do cần (so sánh hai cách lái) không có ở `L02-4-01`. |
| Hiểu trực quan thuật toán | 7,5 | Giữa mốc 7 và 8: tính ngược kể lại được từng bước; lý do tách được G_{t+1} chỉ có ở công thức, và G_T = 0 dựa vào trang `-06` đến sau. |
| Mạch dẫn dắt | 7 | Mốc 7: các trang đúng, nhưng `-06` đến sau phần đã dùng nó, `-04` thiếu trực giác đi trước, `-07` thiếu ví dụ, và câu nối ở `-08` thiếu lý do. |
| Trực quan hóa | 7,5 | Giữa mốc 7 và 8: hình cột mang ý chính về γ nhưng lệch số ($0{,}9^{10}$ với k ≤ 7); quá trình tính ngược và cách hiểu xác suất dừng chỉ có chữ và bảng. |
| Liên kết ví dụ–toán | 8 | Mốc 8: bảng `-05` nối từng số hạng của hệ thức truy hồi; còn k, T, 1/(1−γ) và đường tính ra 20 chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: Mệnh đề có dòng chứng minh nhưng thiếu trực giác trên ví dụ; cách hiểu xác suất dừng ở `-07` thiếu cả trực giác lẫn lý do. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: mỗi dòng bảng tính ngược gắn với hệ thức (a); dòng khởi đầu G_4 = 0 gắn với trạng thái hấp thụ đặt sau, và chặn 20 không được dùng để kiểm lại. |
