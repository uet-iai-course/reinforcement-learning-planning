# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Mẫu chuyển và ranh giới tác tử–môi trường", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 13 trang (L02-2-01, L02-2-02, L02-2-03, L02-2-04, L02-2-05, L02-2-06, L02-2-07, L02-2-00, L02-02-00, L02-02-02, L02-02-03, L02-03-09, L02-02-01).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,0; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Mẫu chuyển và ranh giới tác tử–môi trường", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-2-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo rà soát storyboard mạch 2: "Mẫu chuyển và ranh giới tác tử–môi trường" (Bài 02)

Tôi đã đọc `storyboard-mach.md`, `storyboard-chung.md` và các mục 1–2 của `ghi-chu.md`. Mục "Mặt trang" của storyboard chỉ ghi tên tệp của ba hình. Vì vậy tôi đọc nội dung hình theo lời mô tả hình (alt) trong ghi chú.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

"Mạch này ghi một bước của xe đua thành bộ bốn đại lượng (trạng thái, hành động, phần thưởng, trạng thái kế). Phần thưởng mang chỉ số $t+1$ vì nó đến sau hành động. Nối nhiều bước thì được một quỹ đạo, và quỹ đạo mẫu dừng ở $T=4$ với xác suất $\tfrac18$. Sau đó mạch chốt cái gì thuộc tác tử, cái gì thuộc môi trường. Cuối cùng mạch phân biệt nhiệm vụ theo lượt với nhiệm vụ tiếp diễn, và kết thúc với cắt lượt."

Những chỗ sinh viên không kể lại được:
- **Vì sao phải ghi thống nhất:** không rút ra được từ trang chiếu (L02-2-01). Câu "cần ghi thống nhất" không nói ghi thống nhất để làm gì. Ở đây cần nói là để nối các bước, cộng phần thưởng và tính xác suất của một chuỗi bước. Trang cũng không nối về câu hỏi trung tâm ở mạch 1: mỗi cách lái phải có một giá trị.
- **Vì sao phải chốt ranh giới:** không rút ra được từ trang chiếu (L02-2-04). Trang không nói chuyện gì xảy ra nếu luật thưởng nằm phía tác tử.
- **Vì sao phải tách kết thúc khỏi cắt lượt:** không rút ra được từ trang chiếu (L02-2-06). Hệ quả chính bị thiếu: coi bước 100 là kết thúc tức là đặt mọi phần thưởng sau bước đó bằng 0.

### 2. Phương pháp hoặc thuật toán

Bài không có thuật toán. Mạch có bốn thao tác khái niệm, sinh viên kể lại như sau.

**a) Ghi một bước và nối thành quỹ đạo (L02-2-01 → L02-2-03).**
- Ý tưởng: mỗi bước là một bộ bốn. Trạng thái kế của bước này là trạng thái đầu của bước sau.
- Từng bước: xe ở Mát, người lái chọn nhanh, môi trường trả thưởng 2 và đưa xe sang Nóng. Dòng sau của bảng bắt đầu từ Nóng. Xác suất của chuỗi là tích các xác suất ở từng dòng.
- Hai chỗ phải đoán:
  - Cột "xác suất" lấy từ luật ở L02-1-06, cách đó khoảng 8 trang, và trên trang không có lời nhắc lại. Vì sao được nhân các xác suất: không rút ra được từ trang chiếu (L02-2-03).
  - "Xác suất của dãy trạng thái" không nói rằng dãy hành động đã được cho trước. Sinh viên dễ hiểu $\tfrac18$ là xác suất của cả quỹ đạo. Hiểu như vậy sẽ va chạm với mạch 5, nơi phải nhân thêm xác suất của chính sách.

**b) Phép thử ranh giới (L02-2-04).**
- Ý tưởng: thứ gì tác tử không đổi tùy ý được thì thuộc môi trường.
- Từng bước: với mỗi thành phần (động cơ, đồng hồ nhiệt, đường đua, luật thưởng), hỏi người lái có đổi tùy ý được không. Không đổi được thì đặt nó ngoài đường ranh giới.
- Vì sao giải được vấn đề, và khác gì so với ranh giới thân thể: không rút ra được từ trang chiếu (L02-2-04). Trang không có lý do "luật thưởng định nghĩa nhiệm vụ". Trang cũng không phân biệt "biết luật" với "sửa được luật", mà L02-2-07 lại kiểm đúng chỗ này.

**c) Phân loại nhiệm vụ (L02-2-05).**
- Ý tưởng: nhiệm vụ là theo lượt nếu dưới mọi chính sách quỹ đạo đều dừng chắc chắn.
- Chỗ không kể được: quỹ đạo mẫu ở L02-2-03 dừng ở $T=4$, vậy mà xe đua lại là nhiệm vụ tiếp diễn. Sinh viên phải tự nối câu "lái chậm mãi" với cụm "mọi chính sách". Phần lý do: không rút ra được từ trang chiếu (L02-2-05).
- Chữ "dừng" ở đây chưa phân biệt kết thúc với cắt lượt. Trang L02-2-06 lại đến sau, nên sinh viên có thể nghĩ một nhiệm vụ có giới hạn 100 bước là nhiệm vụ theo lượt.

**d) Kết thúc hay cắt lượt (L02-2-06).**
- Ý tưởng: cắt lượt là chương trình dừng khi xe chưa vào trạng thái kết thúc.
- Chỗ không kể được: trang không nêu "kết thúc" là gì, không nêu hệ quả với phần thưởng, và không nhắc rằng **Bài 01 (Định nghĩa 01.7) tính cắt lượt là một cách kết thúc**. Đây là chỗ đảo quy ước so với bài trước nhưng không được báo. Tất cả: không rút ra được từ trang chiếu (L02-2-06).

### 3. Các công thức chính

**$(S_t, A_t, R_{t+1}, S_{t+1})$ (L02-2-02):**
- (1) nơi xe đang ở; (2) cách lái tác tử chọn; (3) phần thưởng môi trường trả sau khi đã lái, nên mang chỉ số $t+1$; (4) nơi xe tới. Dòng thay số là $(\mathrm M,\mathrm{nh},2,\mathrm N)$.
- Kết quả được dùng làm gì: $S_{t+1}$ là trạng thái đầu của dòng sau. Ý này chỉ thấy được khi tự so các dòng của bảng ở L02-2-03, không có câu nào nói ra.
- $R_{t+1}$ dùng vào việc gì (cộng thành lợi tức) và thành phần nào do bên nào sinh ra: không rút ra được từ trang chiếu (L02-2-02).

**$\tfrac12\cdot\tfrac12\cdot\tfrac12\cdot1=\tfrac18$ (L02-2-03):**
- Mỗi thừa số là xác suất của một chuyển trong bảng.
- Vì sao được nhân, và đây là xác suất có điều kiện theo dãy hành động: không rút ra được từ trang chiếu.

**$T=4$:** sinh viên đọc ra được "dừng ở bước 4". Lý do $S_4=\mathrm Q$ là trạng thái kết thúc nằm trong bảng nhưng không được gọi tên.

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt. Không có listing hay chạy tay, mạch mang `data-mach="khai-niem"`. |
| Mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng có nguồn | Đạt: L02-1-05, L02-1-06, L02-1-08 (Szepesvári 2010), L02-1-09 (Gymnasium). Tuy vậy, mạch 2 không gọi lại hai cờ `terminated` và `truncated` của Gymnasium, trong khi L02-2-06 là chỗ đúng nhất để gọi lại. |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Lệch**, xem các điểm M1–M5 dưới đây. |
| Mỗi mạch có một "Câu hỏi:" | Đạt (L02-2-07). Câu hỏi chỉ kiểm hai phân biệt cuối, không kiểm mẫu chuyển hay quỹ đạo. |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt ở mạch 6 (L02-6-11, L02-6-12). Mạch 2 không cần trang "Bài tập: …". |
| $v_\pi$, $q_\pi$ không tính qua phương trình Bellman | Mạch 2 không chạm tới. Xác suất $\tfrac18$ là hạt giống của cách tính ở mạch 5, nên phải ghi rõ "với dãy hành động đã cho" (xem L02-2-03). |

### Các điểm trừ "Mạch dẫn dắt" do lệch trình tự

- **M1 (L02-2-05):** trang đi phát biểu → ví dụ, không có trực giác và không có ví dụ có số. Định nghĩa đứng trước. Bảng chỉ ghi "theo lượt | tiếp diễn" mà không có lý do. Cụm "dưới mọi chính sách" là điểm then chốt nhưng không được minh họa.
- **M2 (L02-2-05 đặt trước L02-2-06):** định nghĩa nhiệm vụ theo lượt dùng chữ "dừng" khi chưa tách kết thúc khỏi cắt lượt. Ghi chú viết "kết thúc với xác suất 1", nên phải tách hai cách dừng trước rồi mới phân loại nhiệm vụ.
- **M3 (L02-2-04 xen giữa quỹ đạo và chuyện dừng):** câu nối "Quỹ đạo ghi tương tác, cần chốt bên nào là tác tử" không cho lý do. Ranh giới mọc ra từ mẫu chuyển (ai sinh ra thành phần nào), không mọc ra từ quỹ đạo. Đặt nó ở đây còn cắt đôi chuỗi "quỹ đạo dừng ở $T=4$ → vì sao dừng".
- **M4 (L02-2-04):** thiếu bước vận dụng. Ghi chú có ví dụ về chỗ đặt ranh giới (hành động là lực đạp hay là lệnh chậm/nhanh) nhưng không lên trang. Câu hỏi L02-2-07 vì thế chỉ kiểm nhắc lại ("kể cả luật thưởng").
- **M5 (L02-2-07):** phần kiểm tra không kiểm mẫu chuyển hay quỹ đạo, dù mục tiêu 1 là "Đặc tả bằng mẫu chuyển". Lời giải "cắt lượt, môi trường." không kèm lý do.
- **M6 (L02-2-01 / L02-2-02):** ý "phần thưởng đến sau hành động" lặp hai lần. Ở L02-2-02 nên thay bằng lý do thật của chỉ số $t+1$.
- **M7 (L02-2-06):** đảo quy ước so với Bài 01 (cắt lượt từng được tính là kết thúc) mà không có dòng "Lưu ý:". Đây là chỗ dễ làm sinh viên hiểu sai.

---

## Đề xuất theo trang (ưu tiên trước: các chỗ "không rút ra được")

### Trình tự mới (giữ 8 trang)

| Vị trí | Trang | Lý do chuyển |
|---|---|---|
| 0 | L02-2-00 | Thêm cụm khóa thứ năm: "mẫu chuyển · quỹ đạo · ranh giới · kết thúc và cắt lượt · theo lượt và tiếp diễn". Hiện cụm khóa bỏ sót khái niệm của L02-2-05. |
| 1 | L02-2-01 | Một bước |
| 2 | L02-2-02 | Mẫu chuyển |
| 3 | **L02-2-04** | Ranh giới, ngay sau khi mẫu chuyển chỉ ra thành phần nào do ai sinh ra |
| 4 | **L02-2-03** | Quỹ đạo, dừng ở $T=4$ |
| 5 | **L02-2-06** | Hai cách dừng: kết thúc và cắt lượt |
| 6 | **L02-2-05** | Theo lượt và tiếp diễn, định nghĩa bằng "kết thúc" |
| 7 | L02-2-07 | Câu hỏi |

### L02-2-01: nêu mục đích và vẽ trục thời gian
- **Câu nối:** thay bằng "Chỉ số thống nhất để nối các bước, cộng phần thưởng." (khoảng 11 âm tiết). Câu này trả lời "vì sao cần" và nối về mạch 1.
- **Hình `agent-environment-loop.svg`:**
  - Giữ vòng tương tác: hộp "Tác tử: người lái" có $S_t=$ Mát; mũi tên "$A_t$ = nhanh" sang hộp "Môi trường: xe, đường"; mũi tên về ghi "$R_{t+1}=2$, $S_{t+1}=$ Nóng".
  - Thêm nhãn ngắn "xác suất ½" trên mũi tên về.
  - Thêm **dải thời gian** dưới vòng: hai vạch $t$ và $t+1$. Trên vạch $t$ ghi $S_t, A_t$; trên vạch $t+1$ ghi $R_{t+1}, S_{t+1}$.
  - Mọi nhãn ≤ 5 âm tiết. Nhờ dải thời gian, chỉ số $t+1$ hiện thành vị trí trên trục, không còn chỉ là một câu chữ.
- **Số đếm:** khoảng 22–24, dưới trần 30.

### L02-2-02: dòng "Trực quan." mang lý do
- Thay "Phần thưởng đến sau hành động." bằng "**Trực quan.** Chọn $A_t$ khi chưa biết $R_{t+1}$." Số âm tiết không đổi, trang có 3 ký hiệu nội dòng.
- Storyboard nên ghi rõ: hình ở L02-2-01 phải có nhãn "tác tử chọn" cạnh mũi tên (2) và "môi trường trả" cạnh mũi tên (3), (4). Nhờ vậy sinh viên kể được thành phần nào do bên nào sinh ra mà không cần thêm chữ vào L02-2-02, vốn đã ở trần 40.

### L02-2-04 (chuyển lên vị trí 3): có lý do và có "biết khác sửa"
- **Câu nối:** "Tác tử chọn $A_t$, môi trường trả phần còn lại." (khoảng 11).
- **Nhận xét:** "**Nhận xét.** Thứ tác tử không sửa tùy ý được thuộc môi trường, kể cả luật thưởng đã biết." (khoảng 19).
- **Hình `agent-boundary.svg`:** giữ ba vòng (người lái; xe gồm động cơ và đồng hồ nhiệt; đường đua) và ô "luật thưởng" bên ngoài đường ranh giới. Thêm hai mũi tên từ người lái tới ô đó: mũi tên liền ghi "biết: được", mũi tên gạch chéo ghi "sửa: không".
- **Số đếm:** khoảng 30, đúng trần.
- Phần vận dụng (lực đạp hay lệnh) đưa vào câu hỏi L02-2-07 hoặc Bài tập 02.18. Không cần thêm trang.

### L02-2-03 (vị trí 4): làm rõ xác suất và chỗ nối
- **Bảng:**
  - Đổi tiêu đề cột thành "xác suất theo luật".
  - Thêm mũi tên chéo nối ô $S_{t+1}$ của dòng $t$ với ô $S_t$ của dòng $t+1$, hiện dần cùng từng dòng. Đây là phép "nối" vẽ ra, không tốn âm tiết.
- **Câu quỹ đạo:** "…dừng khi vào $\mathrm Q$, $T=4$."
- **Câu xác suất:** "Với dãy hành động này, xác suất của dãy trạng thái: …". Câu này tránh hiểu sai ở mạch 5.
- **Công thức hiển thị (một):** $S_0,A_0,R_1,S_1,A_1,R_2,\dots,S_T$. Đây là phần phát biểu của quỹ đạo, và là dạng mạch 3 (lịch sử) và mạch 4 (chỉ số của $R$) sẽ dùng.
- **Số đếm:** khoảng 35, dưới trần 40.
- **Phương án thay thế** nếu muốn dưới 30 để thêm hình: đặt đồ thị xe đua thu nhỏ, tô bốn cạnh đã đi và đánh số 0–3. Hình này vừa nhắc lại luật vừa cho thấy mỗi thừa số $\tfrac12$ đến từ đâu.

### L02-2-06 (vị trí 5): nêu đủ hai cách dừng và hệ quả
- **Câu nối:** "Quỹ đạo mẫu dừng vì xe vào $\mathrm Q$." (khoảng 7).
- **Hình `termination-truncation.svg`:** chuyển 14 âm tiết nhãn dài thành các nhãn ≤ 5 âm tiết.
  - Dòng trên: "bước 4: vào Q", "kết thúc", "hết phần thưởng", và nhãn "cờ terminated" để gọi lại L02-1-09.
  - Dòng dưới: "bước 100: ở N", "chương trình dừng", nhãn "cờ truncated"; đoạn nét đứt ghi "thưởng vẫn có".
  - Một mũi tên "coi là kết thúc ⇒ thưởng bằng 0" chỉ vào đoạn nét đứt, tách thành hai nhãn ngắn.
- **Định nghĩa:** "**Định nghĩa.** Cắt lượt (truncation): chương trình dừng khi chưa kết thúc." (khoảng 13).
- **Lưu ý:** "**Lưu ý:** Bài 01 tính cắt lượt là kết thúc." (khoảng 10).
- **Số đếm:** khoảng 30.

### L02-2-05 (vị trí 6): ví dụ có số trước, định nghĩa sau
- **Câu nối:** "Lái chậm mãi thì xe không vào $\mathrm Q$."
- **Bảng đặt trước định nghĩa:**

  | | Kết thúc chắc chắn |
  |---|---|
  | Tic-tac-toe, mọi cách đi | có, ≤ 5 nước |
  | Xe đua, luôn nhanh | có |
  | Xe đua, luôn chậm | không |

- **Định nghĩa:** "**Định nghĩa.** Nhiệm vụ theo lượt (episodic task): mọi chính sách kết thúc với xác suất 1. Nếu không: nhiệm vụ tiếp diễn (continuing task)." Câu này bỏ chữ "Còn lại:", vì chữ đó trông như một nhãn không nằm trong danh sách được phép.
- Bảng cho thấy cụm "mọi chính sách" bằng một chính sách phản ví dụ, và giải tỏa chỗ vướng "quỹ đạo mẫu dừng mà sao lại tiếp diễn".
- **Số đếm:** cần đo lại cho ≤ 40. Nếu vượt, rút gọn nội dung các ô chữ của bảng.

### L02-2-07: kiểm cả quỹ đạo và lý do
- **Câu hỏi:** "**Câu hỏi:** Chương trình dừng quỹ đạo mẫu ở bước 3. Kết thúc hay cắt lượt?" Đây là câu 3 của ghi chú: sinh viên phải đọc $S_3=\mathrm N$ từ bảng.
- **Ý hai:** giữ "Luật thưởng thuộc tác tử hay môi trường?". Hoặc dùng tình huống "tác tử tự chỉnh hệ số thưởng" (câu 2 của ghi chú) để kiểm phân biệt biết với sửa.
- **Lời giải:** "**Lời giải:** cắt lượt, vì $S_3=\mathrm N$ chưa kết thúc; môi trường."
- **Câu nối sang mạch 3:** "Chưa rõ tác tử cần giữ gì." chuyển sang câu nối của L02-3-01 để giữ ≤ 40.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn một câu hỏi làm rõ, không tính vào điểm:

1. Ghi chú có ví dụ robot dãy bốn ô: khi đưa số hành động còn lại vào trạng thái, cắt lượt trở thành kết thúc. Có nên đặt ý này thành một dòng kết quả ở L02-2-06 không? Quyết định chốt cho phép dùng ví dụ phụ dưới dạng kết quả, nhưng trang đã ở trần 30, nên ý này phải thế chỗ dòng "Lưu ý:" hoặc chuyển sang mạch 4.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa mốc 7 và 8: kể được việc của mạch, nhưng lý do cần ghi thống nhất (L02-2-01), cần chốt ranh giới (L02-2-04) và cần tách cắt lượt (L02-2-06) không có trên trang. |
| Hiểu trực quan thuật toán | 7,5 | Giữa mốc 7 và 8: không có thuật toán. Kể được các bước ghi và nối quỹ đạo, nhưng không nói được vì sao được nhân xác suất, vì sao luật thưởng thuộc môi trường, và vì sao xe đua là nhiệm vụ tiếp diễn. |
| Mạch dẫn dắt | 7 | Mốc 7: các trang đúng nhưng lệch trình tự (M1–M7): định nghĩa đi trước ví dụ ở L02-2-05, "dừng" dùng trước khi tách cắt lượt, L02-2-04 chuyển vào thiếu lý do, đảo quy ước Bài 01 không báo. |
| Trực quan hóa | 7,5 | Giữa mốc 7 và 8: ba hình mang ý, nhưng chỉ số $t+1$ chưa có trục thời gian, phép nối quỹ đạo và phân loại nhiệm vụ còn viết bằng chữ, hình cắt lượt thiếu hệ quả về phần thưởng. |
| Liên kết ví dụ–toán | 8 | Mốc 8: bộ bốn có nhãn và dòng thay số, $\tfrac18$ có đường tính; còn cột xác suất không rõ nguồn và không nói $R_{t+1}$, $S_{t+1}$ dùng vào đâu. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: có trực giác cho $t+1$ và hình cho ranh giới, nhưng Nhận xét ranh giới, phép nhân xác suất và kết luận "xe đua tiếp diễn" thiếu lý do trên trang. |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa mốc 7 và 8: không có thuật toán. Mẫu chuyển và quỹ đạo dẫn rõ sang mạch 3–5, nhưng cắt lượt và ranh giới chưa cho thấy chúng phục vụ phép tính lợi tức hay thiết kế phần thưởng ở đâu. |
