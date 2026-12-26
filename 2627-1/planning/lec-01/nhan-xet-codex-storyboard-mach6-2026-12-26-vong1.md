# Nhận xét của Codex: storyboard mạch 6 "Giả thuyết phần thưởng và các phần của học phần", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 16 trang (L01-6-01, L01-6-00, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-7-03, L01-6-11, L01-7-04, L01-6-12, L01-6-13).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,0; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 6 "Giả thuyết phần thưởng và các phần của học phần", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-6-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo đánh giá storyboard mạch 6
## Giả thuyết phần thưởng và các phần của học phần

**Bài 01 – Giới thiệu Học tăng cường**

Phạm vi đánh giá gồm 14 trang từ `L01-6-00` đến `L01-6-13`, dự kiến giảng trong 26 phút. Tôi đánh giá khả năng tự đọc từ mặt trang và hình dự kiến trước, sau đó đối chiếu với `storyboard-chung.md` và mục 6 của `ghi-chu.md`.

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Người thiết kế chọn phần thưởng, nhưng cách chọn con số có thể làm tác tử thực hiện những hành động khác nhau, ngay cả khi mục tiêu bằng lời nghe giống nhau. Vì vậy, em cần biết khi nào việc làm lớn nhất kỳ vọng của tổng phần thưởng thực sự dẫn tới điều mình muốn. Phần này đi từ giả thuyết phần thưởng, qua ví dụ đổi cách tính điểm trong Tic-tac-toe và hai loại thất bại, rồi dẫn tới những bài toán mà học phần sẽ giải quyết.

### 1.2. Các khái niệm và cách vận dụng

Mạch này không giới thiệu thuật toán. Em kể lại các khái niệm và cách sử dụng chúng để phân tích bài toán.

#### Giả thuyết phần thưởng — `L01-6-01`, `L01-6-02`

- **Ý tưởng.** Mọi mục tiêu đều có thể được hiểu là làm lớn nhất kỳ vọng của tổng phần thưởng.
- **Cách kiểm tra.** Xác định mục tiêu, chọn cách cho thưởng, rồi xem cách cho thưởng ấy có xếp các chính sách theo đúng thứ tự mình mong muốn không.
- **Ví dụ.** Muốn robot thoát mê cung nhanh thì trừ một điểm mỗi bước. Robot càng mất nhiều bước thì tổng điểm càng thấp.
- **Phi ví dụ.** Mục tiêu luôn đi cùng một hướng có thể gặp khó nếu trạng thái không ghi nhận hướng đã đi. Em hiểu rằng tác tử thiếu thông tin để biết mình vừa đổi hướng hay chưa.

Em chưa giải thích được vì sao một số mục tiêu khác, đặc biệt là ràng buộc xác suất va chạm, không thể biểu diễn bằng phần thưởng trên chuyển. **Không rút ra được từ trang chiếu `L01-6-06`.**

#### Mã hóa kết quả — `L01-6-03`, `L01-6-04`

**Ý tưởng.** Cách đánh giá thắng, hòa, thua xác định nước đi nào được xem là tốt nhất.

Em sẽ làm như sau.

1. Chọn một nước của X và xem O có thể trả lời thế nào.
2. Theo từng nhánh của cây đến kết quả cuối ván.
3. Cộng xác suất những nhánh X thắng, rồi làm tương tự với những nhánh X thua.
4. Dùng cách tính điểm đã chọn để đánh giá nước đi.
5. So sánh các nước và chọn nước có kỳ vọng lớn nhất.

Khi hòa và thua đều được không điểm, em chỉ quan tâm đến xác suất thắng nên chọn ô 6. Khi thua bị trừ một điểm, ô 6 trở nên kém hấp dẫn vì xác suất thua bằng xác suất thắng. Ô 4 có xác suất thắng thấp hơn nhưng không thua, nên em chọn ô 4.

Hai cách mã hóa tương ứng với hai cách hiểu khác nhau về chơi tốt. Đây là ví dụ rõ nhất giúp em hiểu tại sao phần thưởng lại là một phần của việc đặc tả bài toán.

Tuy nhiên, em chưa thấy trực tiếp trên cây vì sao sau O 8 thì X chắc thắng, và sau O 9, X 8 thì O thắng. **Không rút ra được từ trang chiếu `L01-6-03` nếu chỉ đọc các nhánh đã vẽ.**

#### Phần thưởng đặt sai và khai thác kẽ hở — `L01-6-05`

- **Định nghĩa.** Có thể chọn một phần thưởng đúng với mục tiêu, nhưng người thiết kế lại chọn một phần thưởng khác.
- **Ví dụ.** Trong cờ vua, thưởng cho việc ăn quân có thể khiến tác tử ăn được nhiều quân nhưng thua ván.
- **Khai thác kẽ hở.** Tác tử tìm được cách tăng điểm thay thế dù kết quả thực tế kém đi, như chạy vòng tròn trong CoastRunners.
- **Phi ví dụ.** Hai cách mã hóa Tic-tac-toe ở trang trước đều có thể hợp lệ nếu người thiết kế thực sự muốn hai mục tiêu tương ứng.

Em chưa thấy cách cho thưởng đúng trong chính ví dụ cờ vua và chưa biết chạy vòng tròn giúp tăng điểm CoastRunners bằng cách nào. **Không rút ra được từ trang chiếu `L01-6-05`.**

#### Khi giả thuyết gặp khó — `L01-6-06`

Em hiểu rằng với cách mô tả trạng thái hiện tại, phần thưởng trên chuyển có thể không đủ để diễn tả mục tiêu.

Em nhận ra hai hướng xử lý.

- Ghi thêm thông tin vào trạng thái, chẳng hạn hướng vừa đi hoặc phần thưởng đã nhận.
- Thay đổi cách đặc tả bài toán, chẳng hạn đặt ràng buộc an toàn.

Điểm phân biệt với phần thưởng đặt sai là trong trường hợp này, chỉ đổi số thưởng có thể vẫn không giải quyết được vấn đề.

Nhưng em chưa giải thích được ba cụm “phạt nào cũng đổi được”, “theo thưởng đã nhận” và “trộn đảo thứ tự”. Em cũng chưa biết tại sao có trường hợp thêm thông tin vào trạng thái là đủ, có trường hợp lại cần đổi khung. **Không rút ra được từ trang chiếu `L01-6-06`.**

#### Bảy hệ quả và bảy phần của học phần — `L01-6-07`, `L01-6-09`

Em hiểu rằng sau khi chấp nhận giả thuyết phần thưởng, học phần phải giải quyết nhiều bài toán khác nhau.

- H2 và H6 sử dụng mô hình.
- H3 học từ kinh nghiệm khi không có mô hình.
- H4 liên quan đến việc dùng mạng thay bảng giá trị, theo đáp án ở `L01-6-10`.
- Các phần của học phần lần lượt thay đổi những giả thiết về mô hình và bảng giá trị.

Em chưa phân biệt được H2 với H6, chưa kể lại được nguyên nhân và câu hỏi tương ứng của H1, H5, H7, cũng chưa nối chắc chắn từng hệ quả với tên phần tương ứng.

**Không rút ra được đầy đủ từ trang chiếu `L01-6-07`, `L01-6-09`.** Storyboard mô tả cấu trúc hình và dẫn tới Nhận xét 01.18, nhưng chưa ghi nội dung cụ thể của từng hàng trong hình dự kiến.

#### Bài toán chọn lặp lại một bước — `L01-6-08`

- **Ý tưởng.** Mỗi lượt chỉ cần chọn một hành động trong cùng một tình huống, rồi nhận phần thưởng.
- **Ví dụ.** Chọn một trong ba mẫu quảng cáo cho mỗi khách, nhận một điểm nếu khách nhấp.
- **Phi ví dụ.** InstructGPT có câu lệnh thay đổi giữa các lượt nên vi phạm điều kiện cùng tình huống.
- **Tính chất.** Vì mỗi lượt chỉ có một hành động nên không phải xác định hành động nào trong một chuỗi đã tạo ra phần thưởng. Vẫn cần thử các lựa chọn.

Em chưa hiểu “thưởng cố định, chưa biết” là mỗi quảng cáo luôn mang lại cùng một số điểm, hay mỗi quảng cáo có một xác suất được nhấp cố định. Em cũng chưa hiểu vì sao phải tiếp tục thăm dò khi đã tìm được một mẫu có kết quả tốt.

**Không rút ra được từ trang chiếu `L01-6-08`.**

### 1.3. Các công thức chính

#### Kỳ vọng của tổng phần thưởng — `L01-6-01`

\[
\mathbb E[R_1+R_2+\dots+R_T]
\]

- \(R_1,R_2,\ldots,R_T\) là các phần thưởng nhận được lần lượt trong một lượt.
- Cộng các phần thưởng lại được lợi tức của lượt đó.
- Lấy kỳ vọng để đánh giá kết quả khi diễn biến có thể khác nhau.
- Dùng kết quả để tìm cách hành động cho kỳ vọng lớn nhất.

Em hiểu ba tầng của công thức nhờ dấu ngoặc và chú giải. Tuy nhiên, ý nghĩa của \(T\) và việc kỳ vọng phụ thuộc vào chính sách nào **không rút ra được từ riêng trang `L01-6-01`**.

#### Kỳ vọng khi thay đổi cách mã hóa — `L01-6-03`, `L01-6-04`

\[
P_w+r_lP_l
\]

Em hiểu \(P_w\) là xác suất thắng, \(P_l\) là xác suất thua và \(r_l\) là số điểm nhận khi thua. Mỗi ván thắng đóng góp một điểm, mỗi ván thua đóng góp số điểm được quy định cho kết quả thua. Hòa không đóng góp điểm.

Dùng kỳ vọng này để so sánh các nước đi.

Tuy nhiên, thứ tự thắng–hòa–thua trong bộ ba và ý nghĩa của \(P_d\) phải suy đoán từ bảng. **Không rút ra được một cách tường minh từ `L01-6-03`, `L01-6-04`.**

#### Xác suất thắng và thua sau X 6 — `L01-6-03`

\[
P_w=\frac13+\frac13\cdot\frac12=\frac12
\]

Em thắng khi O chọn ô 8, hoặc khi O chọn ô 9 rồi em chọn ô 4. Trong trường hợp thứ hai phải nhân xác suất của hai lựa chọn liên tiếp. Sau đó cộng hai khả năng thắng.

\[
P_l=\frac13+\frac13\cdot\frac12=\frac12
\]

Em thua khi O chọn ô 4, hoặc khi O chọn ô 9 rồi em chọn ô 8.

Từ hai kết quả trên, em tự tính được điểm kỳ vọng của ô 6.

- Chỉ tính thắng thì kỳ vọng bằng một nửa.
- Phạt thua một điểm thì phần đóng góp của thắng và thua triệt tiêu nhau, kỳ vọng bằng không.

Dòng thay số nối hai công thức này với hai cột của bảng **không có trên `L01-6-04`**, dù em có thể tự suy ra.

#### Tập hành động và giá trị khi kết thúc — `L01-6-12`, `L01-6-13`

\[
\mathcal A(p'')=\{2,6,8\}
\]

Đây là ba ô còn trống mà X có thể chọn. Ô 5 đã có O nên không thuộc tập hành động hợp lệ.

Khi X đánh ô 6, ba ô 3–6–9 tạo thành một cột thắng. X nhận phần thưởng bằng 1 và thế cờ kết thúc có giá trị bằng 0.

Em đọc được hai kết quả nhưng lý do tại sao vừa nhận thưởng 1 mà giá trị lại bằng 0 **không rút ra được từ riêng `L01-6-13`**.

---

## 2. Nhận xét tổng thể

Mạch 6 có một lựa chọn sư phạm rất tốt là **dùng cùng một thế cờ, giữ nguyên diễn biến ngẫu nhiên, chỉ thay cách đánh giá kết quả**. Sinh viên nhìn thấy ngay rằng một quyết định tưởng như thuần túy kỹ thuật về số thưởng có thể thay đổi hành vi.

Mạch cũng đặt đúng hai mục tiêu M8 và M9 trong storyboard chung.

- M8 yêu cầu phát biểu giả thuyết và phân biệt hai loại thất bại.
- M9 yêu cầu nối mỗi hệ quả với một phần của học phần.

Hiện tại, phần đầu của M8 được thể hiện tốt hơn phần sau của M8 và M9. Sinh viên có thể tự tính được vì sao ô 6 nhường chỗ cho ô 4, nhưng khó tự giải thích vì sao không thể khắc phục một ràng buộc an toàn bằng cách tăng mức phạt, hoặc vì sao từng hệ quả dẫn tới một phần riêng.

**Ba ưu tiên sửa trước khi dựng deck** là `L01-6-06`, `L01-6-08` và cặp `L01-6-07`–`L01-6-09`.

Tôi đã kiểm tra độc lập bằng cách liệt kê toàn bộ diễn biến hợp lệ của bốn nước ở \(p'\), với O chọn đều và X chọn đều sau nước đầu. Các xác suất và cả tám giá trị kỳ vọng trong `L01-6-04` đều đúng.

## 3. Phân tích và đề xuất theo từng cụm trang

### 3.1. Làm rõ nhu cầu kiểm tra giả thuyết ngay khi mở mạch

**`L01-6-00`, `L01-6-01`, `L01-6-02` — Ý đồ của mạch; Mạch dẫn dắt**

Trang tiêu đề đúng cấu trúc yêu cầu. Công thức ở `L01-6-01` có cách phân tầng tốt, liên hệ được phần thưởng, lợi tức và giá trị đã học.

Điểm còn thiếu nằm ở câu nối “Người thiết kế chọn số thưởng.” Câu này nhắc lại kết quả mạch 5 nhưng chưa cho sinh viên thấy ngay điều đáng lo khi chọn số thưởng.

Trong `ghi-chu.md`, phần mở đầu mục 6 nêu rất rõ khoảng cách giữa mục tiêu bằng lời và con số được tối ưu. Nên đưa khoảng cách này lên mặt trang.

**Đề xuất cho `L01-6-01`**

Thay câu nối hiện tại bằng:

> Mục tiêu bằng lời, tác tử nhận số thưởng.

Giữ công thức và ba chú giải. Có thể thay chú giải “kỳ vọng: giá trị” bằng “kỳ vọng theo chính sách” nếu cần nhấn mạnh cách so sánh ở trang kế tiếp. Giữ liên hệ với giá trị bằng màu đại lượng đã quy ước.

**Đề xuất cho `L01-6-02`**

Giữ câu kiểm tra thứ tự chính sách. Sửa các ô mục tiêu để có thể đọc được ngay chiều tối ưu.

- “robot học đi” → “đi được xa nhất”
- “thoát mê cung” → “thoát nhanh nhất”
- “nhặt lon rỗng” → “nhặt nhiều lon nhất”
- “Tic-tac-toe” → “thắng nhiều nhất”

Tên Tic-tac-toe có thể giữ trong ô phần thưởng hoặc tiêu đề của ví dụ kế tiếp.

Khi đó sinh viên có thể giải thích tại sao từng phần thưởng phù hợp với mục tiêu. Đặc biệt, thưởng âm mỗi bước khuyến khích thoát **nhanh**, trong khi mục tiêu “thoát mê cung” tự nó chưa nói đến thời gian.

### 3.2. Hoàn thiện ví dụ tốt nhất của mạch

**`L01-6-03`, `L01-6-04` — Hiểu trực quan thuật toán; Trực quan hóa; Liên kết ví dụ–toán**

Cặp trang này nên giữ nguyên vị trí. Cây diễn biến, phép tính xác suất và bảng so sánh tạo thành một chuỗi rất phù hợp với sinh viên mới học.

Có bốn chỗ nên sửa.

#### a. Đặt tên cho mục tiêu bằng lời

`L01-6-03` viết “Cùng mục tiêu bằng lời, hai cách đặt số” nhưng chưa nói mục tiêu ấy là gì.

Nên thay bằng:

> “Chơi tốt” có hai cách hiểu.

Ở `L01-6-04`, giữ hai tiêu đề cột “chỉ tính thắng” và “phạt thua”. Sinh viên sẽ thấy rõ hai cách cụ thể hóa một phát biểu còn mơ hồ.

#### b. Vẽ đủ các nước quyết định kết quả

Cây hiện tại nén hai đoạn diễn biến có ý nghĩa.

- Sau O 8, X chưa thắng ngay. X phải đánh ô 4 hoặc ô 9.
- Sau O 9, X 8, O phải đánh ô 4 mới thắng.

Nhãn kết quả hiện tại đúng về xác suất cuối cùng, nhưng dễ khiến sinh viên tưởng rằng ván đã kết thúc ở chính nước được ghi trên cạnh.

**Hình đề xuất cho `L01-6-03`**

Giữ bàn cờ sau X 6 làm gốc. Tô ô 4 và vẽ nét đứt qua đường 1–4–7.

- Nhánh O 4, xác suất \(1/3\), kết thúc tại “O thắng”.
- Nhánh O 8, xác suất \(1/3\), nối đến nhãn “X 4 hoặc 9”, sau đó “X thắng”.
- Nhánh O 9, xác suất \(1/3\), tách hai cạnh có xác suất \(1/2\). X 4 dẫn tới “X thắng”. X 8 nối tiếp O 4 rồi đến “O thắng”.

Cho hiện dần các đường thắng trước, sau đó các đường thua. Khi hiện một đường thì nhấn đồng thời số hạng tương ứng trong công thức.

Cách này vẫn giữ một cây và một ví dụ tính tay.

#### c. Nêu điều kiện xác suất trước khi hiện cây

Thay dòng “X theo \(\pi_u\)” bằng:

> Sau nước đầu, X và O chọn đều.

Điều này đặc biệt hữu ích vì bài đã sử dụng nhiều chính sách khác nhau của X. Sinh viên cần biết vì sao con số trong cây này khác một số phép tính trước đó.

#### d. Nối trực tiếp các xác suất với hai kỳ vọng

Ở `L01-6-04`, khi hàng ô 6 xuất hiện, cho hiện một dòng công thức hiển thị:

\[
\underbrace{\tfrac12+0\cdot\tfrac12}_{\text{chỉ tính thắng}}
=\tfrac12,\qquad
\underbrace{\tfrac12-\tfrac12}_{\text{phạt thua}}
=0.
\]

Đây là phép tính tiếp theo của chính hàng làm mẫu ở `L01-6-03`.

Trong đầu bảng, nên ghi thứ tự “thắng, hòa, thua” để giải nghĩa bộ ba xác suất. Có thể thay hẳn bộ ba ký hiệu ở tiêu đề cột bằng ba từ này, giữ công thức tổng quát ở trang trước.

**Hiệu quả mong đợi:** sinh viên nhìn thấy đường đi trọn vẹn từ một nhánh trên cây, sang xác suất, sang điểm kỳ vọng, rồi tới quyết định chọn nước.

### 3.3. Làm cho hai loại thất bại có thể phân biệt bằng một phép kiểm

**`L01-6-05`, `L01-6-06`, `L01-6-10` — Hiểu trực quan thuật toán; Cân bằng trực giác–chứng minh; Mạch dẫn dắt**

Đây là điểm yếu lớn nhất liên quan đến M8.

`L01-6-05` khẳng định “Có số đúng, nhưng chọn số khác.” Tuy nhiên, bảng chỉ đưa cách thưởng sai. Sang `L01-6-06`, sinh viên gặp ngay bốn trường hợp khó với những lý do bị nén thành vài từ.

Sinh viên cần một tiêu chuẩn có thể áp dụng lại.

> Giữ nguyên mục tiêu và trạng thái. Có thể sửa bằng cách đổi cách cho thưởng trên chuyển hay không?

Đây là phép kiểm dùng để thiết kế nội dung hai trang, không cần thêm một trang “Câu hỏi:”.

#### `L01-6-05` — Cho thấy cách sửa được

Nên đặt cùng lúc mục tiêu, cách thưởng và hành vi hệ quả vào bảng hoặc sơ đồ đối chiếu.

**Hình đề xuất**

Hai hàng, mỗi hàng gồm ba khối nối bằng mũi tên.

- Cờ vua — thưởng ăn quân → ăn quân, thua ván.
- CoastRunners — thưởng điểm số → chạy vòng, bỏ đích.

Dưới hàng cờ vua, hiện thêm một nhánh sửa, dùng nhãn “thưởng theo kết quả” và ba kết quả thắng \(+1\), hòa \(0\), thua \(-1\).

Trong phần CoastRunners, một biểu tượng mục tiêu xuất hiện lại trên đường vòng giúp giải thích vì sao chạy vòng vẫn tích lũy được điểm.

Giữ dòng định nghĩa khai thác kẽ hở, rút gọn nếu cần:

> Khai thác kẽ hở (reward hacking): điểm tăng, kết quả thật kém.

Như vậy, chính hình đã cung cấp ví dụ, hậu quả và một cách khắc phục.

#### `L01-6-06` — Chứng minh trực quan ít nhất một trường hợp

Trang hiện tại có đủ bốn trường hợp theo ghi chú nguồn, nhưng cột “Vì sao” chưa đủ để sinh viên tự lập luận.

Cụm “phạt nào cũng đổi được” còn có thể bị hiểu thành người thiết kế có quyền thay mức phạt.

Đề nghị thay bằng các cụm có đối tượng rõ hơn.

- **An toàn trước, nhanh sau:** rủi ro đủ nhỏ vẫn đổi lấy tốc độ.
- **Nhạy rủi ro:** quyết định cần biết tổng thưởng trước đó.
- **Va chạm dưới ngưỡng:** cùng phép trộn có thể đảo thứ tự.
- **Luôn đi một hướng:** trạng thái thiếu hướng vừa đi.

Hai hàng cần mở rộng trạng thái nên ghi rõ “ghi tổng thưởng” và “ghi hướng trước” trong cột cách xử lý.

**Hình đề xuất ngay trong `L01-6-06`**

Dùng hai lịch sử ngắn cho trường hợp đi cùng hướng.

- Lịch sử trên đi từ trái vào một ô, rồi đi sang phải.
- Lịch sử dưới đi từ phải vào chính ô đó, rồi cũng đi sang phải.
- Tô cùng màu ô hiện tại, hành động sang phải và ô kế tiếp.
- Gắn nhãn kết quả lần lượt “giữ hướng” và “đổi hướng”.

Cả hai trường hợp có cùng chuyển hiện tại nhưng cần được đánh giá khác nhau theo mục tiêu. Sinh viên nhìn thấy ngay thông tin bị thiếu.

Cho hiện thêm mũi tên nhỏ biểu diễn hướng trước trong mỗi trạng thái. Hai tình huống lúc này phân biệt được.

Hình này có thể đặt cạnh bảng đã rút gọn, dùng nhãn ngắn và giữ tiêu đề “So sánh…” để tuân thủ trần 60 âm tiết. Đây là minh họa định tính cho trường hợp đã có trong ghi chú, không phát sinh ví dụ tính tay thứ hai.

#### `L01-6-10` — Kiểm tra lý do phân loại

Câu hỏi hiện tại đặt đúng vị trí sau bản đồ học phần, vì câu (c) cần kiến thức về H4. Tuy nhiên, đáp án mới cho nhãn phân loại.

Có thể rút gọn đề và dùng phần diện tích còn lại cho lời giải.

> **Câu hỏi:** Phân loại và giải thích.
> (a) Cờ vua thưởng chiếu tướng.
> (b) Về nhanh, giới hạn va chạm.
> (c) DQN thay bảng bằng mạng.

Cho hiện lần lượt:

> **Lời giải:**
> (a) Đặt sai, có thể thưởng thắng.
> (b) Cần ràng buộc.
> (c) H4, tổng quát hóa.

Cách này kiểm tra được lập luận, đồng thời giữ một trang câu hỏi duy nhất của mạch.

### 3.4. Biến bản đồ hệ quả thành một chuỗi câu hỏi có nguyên nhân

**`L01-6-07`, `L01-6-09` — Ý đồ của mạch; Trực quan hóa; Từ lý thuyết đến thuật toán**

Đây là phần quan trọng nhất đối với M9.

Ý tưởng dùng lại cùng một hình nền rồi thêm cột phần học là hợp lý. Nhược điểm của storyboard hiện tại là chưa đặc tả chính xác các nhãn của bảy hàng. Chỉ dẫn “mỗi hàng một quan hệ nguyên nhân–câu hỏi của Nhận xét 01.18” chưa bảo đảm hình sau khi dựng sẽ thể hiện đủ quan hệ ấy.

Tôi đề nghị chốt nội dung từng hàng ngay trong storyboard.

#### `L01-6-07` — Nội dung cần đọc được từ hình

Mỗi hàng nên cho sinh viên đọc được một câu hoàn chỉnh theo quan hệ nguyên nhân và bài toán con.

1. **H1.** Lượt có thể kéo dài vô hạn → cần xác định lợi tức và chính sách tối ưu thế nào?
2. **H2.** Đã biết mô hình → tính chính sách tốt nhất thế nào?
3. **H3.** Chỉ quan sát hành động đã chọn, thưởng có thể đến trễ → học từ kinh nghiệm thế nào?
4. **H4.** Có quá nhiều trạng thái → dự đoán giá trị ở trạng thái chưa gặp thế nào?
5. **H5.** Kỳ vọng phụ thuộc chính sách → điều chỉnh trực tiếp chính sách thế nào?
6. **H6.** Có thể học luật môi trường từ dữ liệu → kết hợp học mô hình và lập kế hoạch thế nào?
7. **H7.** Có nhiều tác tử hoặc chưa biết phần thưởng → học khi các giả thiết ban đầu thay đổi thế nào?

Đây là nội dung ngữ nghĩa cần bảo toàn khi thiết kế hình. Không cần đưa nguyên bảy câu dài lên mặt trang.

**Hình đề xuất**

Giữ ba cột với nhãn ngắn. Chẳng hạn, ba hàng dễ nhầm nhất có thể dùng:

- “Biết mô hình” → H2 → “Tính cách chơi”
- “Chỉ có kinh nghiệm” → H3 → “Học cách chơi”
- “Học được mô hình” → H6 → “Học rồi lập kế hoạch”

Với H3, thêm hai nhánh nhỏ mang nhãn “gán công” và “thăm dò, khai thác”. H7 dùng hai biểu tượng riêng cho nhiều tác tử và phản hồi con người.

Nên cho hiện theo nhóm quan hệ, giữ nguyên vị trí bảy hàng.

- H1 xác định bài toán.
- H2, H3, H6 phân biệt nguồn thông tin về môi trường.
- H4, H5 phân biệt cách biểu diễn và đối tượng điều chỉnh.
- H7 mở rộng giả thiết.

Mỗi lần chỉ nhấn nhóm đang được xét. Đặc biệt, H2 và H6 cùng màu nhưng cần nhãn phân biệt **mô hình cho sẵn** và **mô hình học được**.

#### `L01-6-09` — Giữ bản đồ ở cấp phần

Dòng “biết mô hình, bỏ mô hình, bỏ bảng giá trị” hiện mới giải thích được sự chuyển tiếp giữa các phần II, III và IV.

Lớp hình thứ hai cần cho thấy đầy đủ quan hệ sau theo mục 6.4 của ghi chú.

- H1 → I. Mô hình hóa bài toán.
- H2 → II. Lập kế hoạch khi biết mô hình.
- H3 → III. Học phi mô hình dạng bảng.
- H4 → IV. Xấp xỉ hàm.
- H5 → V. Gradient chính sách.
- H6 → VI. Lập kế hoạch dựa trên mô hình học được.
- H7 → VII. Nhiều tác tử và học phần thưởng.

Có thể rút gọn nhãn trên SVG, miễn là sinh viên phân biệt được nội dung từng phần.

**Cần bỏ cột bài khỏi lớp hình `L01-6-09`.** Storyboard hiện dự kiến thêm cả cột phần và cột bài. Luật cố định không cho nêu tên hoặc số hiệu bài sau trên mặt trang. Việc bỏ cột này đồng thời tạo thêm không gian đọc cho bảy quan hệ cần học.

Không cần bổ sung kiến thức thuật toán của các phần đó.

### 3.5. Sửa định nghĩa bài toán chọn lặp lại một bước

**`L01-6-08` — Hiểu trực quan thuật toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán**

Đây là chỗ cần sửa về độ chính xác khái niệm trước khi dựng trang.

Cụm **“thưởng cố định, chưa biết”** dễ làm sinh viên hiểu rằng mỗi hành động luôn trả về một số cố định. Định nghĩa 01.19 trong ghi chú quy định phân phối phần thưởng của mỗi hành động cố định và chưa biết.

Trong ví dụ quảng cáo, cùng một mẫu có thể được người này nhấp và người khác bỏ qua.

Đề xuất mặt trang dùng phần chữ sau:

> **Định nghĩa.** Mỗi lượt chọn một lần từ cùng tập hữu hạn, trong cùng tình huống. Mỗi hành động có phân phối thưởng cố định, chưa biết.

Phần còn lại chuyển thành hình khái niệm có nhãn ngắn.

**Hình đề xuất**

- Ba thẻ quảng cáo A, B, C đặt cạnh nhau.
- Một con trỏ chọn thẻ B.
- Hai nhánh từ B tới “nhấp: 1” và “không nhấp: 0”.
- Nhãn “bỏ qua hồ sơ” để xác định cùng tình huống.
- Nhãn “các lượt độc lập” đặt cạnh các lượt lặp lại.
- Một nhánh đối chiếu nhỏ “InstructGPT” → “câu lệnh thay đổi”.

Cho hiện lần lượt hai kết luận bằng nhãn ngắn:

- “Thưởng ngay” → “không cần gán công”.
- “Chưa biết mẫu tốt” → “vẫn cần thăm dò”.

Bố cục này cho thấy định nghĩa, ví dụ, phi ví dụ và tính chất mà không phải tách thêm trang. Các nhãn hình cần giữ ngắn và được kiểm đếm khi dựng.

Điểm quan trọng với H3 là sinh viên hiểu được vì sao bài toán chỉ còn một quyết định mỗi lượt mà vẫn có nhu cầu học.

### 3.6. Tăng khả năng vận dụng ở cuối mạch

**`L01-6-11`, `L01-6-12`, `L01-6-13` — Từ lý thuyết đến thuật toán; Liên kết ví dụ–toán**

#### `L01-6-11`

Câu (a) yêu cầu nêu hệ quả và phần tương ứng với từng cải tiến, phù hợp với M9. Tuy nhiên, sinh viên mới học dễ liệt kê tùy ý nếu chưa thấy cách tìm một cải tiến từ giới hạn hiện tại.

Có thể bổ sung một gợi ý định hướng, không đưa lời giải:

> **Gợi ý:** X đang thiếu thông tin gì, hoặc không thể lưu hết điều gì?

Gợi ý giúp sinh viên xuất phát từ giới hạn để tìm bài toán con. Vẫn giữ nguyên đề bài tập, không yêu cầu học thuật toán trước.

#### `L01-6-12`

Đề bài nguồn nói rõ phần thưởng theo quy ước Tic-tac-toe của chương. Mặt trang hiện bỏ điều kiện này ngay sau khi sinh viên vừa học hai cách mã hóa.

Dù cả hai mã hóa đều thưởng 1 khi thắng, nên nhắc lại để việc đặc tả bài toán nhất quán:

> Ván này X đi trước, dùng mã hóa \((1,0,0)\).

#### `L01-6-13`

Lời giải cần thêm quan hệ giữa phần thưởng vừa nhận và giá trị còn lại.

Đề xuất thay dòng cuối bằng:

> (c) X thắng cột 3–6–9, nhận \(R_{t+1}=1\). Hết ván, không còn thưởng tương lai nên giá trị bằng \(0\).

Có thể thu gọn các dòng đầu để giữ trần 40 âm tiết.

Nếu dựng lại bàn cờ ở trang lời giải, nên sử dụng chính hình của `L01-6-12`, hiện thêm X ở ô 6 và nét nối cột thắng. Khi đó rút phần chữ theo trần trang có hình.

Đây là cơ hội tốt để khép lại một nhầm lẫn quan trọng của Bài 01 giữa phần thưởng của chuyển vừa xảy ra và giá trị của trạng thái sau chuyển.

---

## 4. Đánh giá trình tự và mật độ

### Mạch dẫn dắt

Trình tự tổng thể hiện tại phù hợp với một mạch khái niệm.

> Phát biểu giả thuyết → áp dụng được → đổi mã hóa → đặt sai → gặp khó → hệ quả → trường hợp đơn giản của H3 → các phần → câu hỏi → bài tập → bài tập tổng hợp.

Không cần đảo vị trí `L01-6-08`. Việc tạm dừng ở H3 trước khi hoàn thiện bản đồ là một lựa chọn tốt, vì sinh viên có cơ hội nhìn thấy ít nhất một bài toán cụ thể sinh ra từ hệ quả.

Có hai chỗ chuyển cần cải thiện, tính vào **Mạch dẫn dắt**.

- **`L01-6-04` → `L01-6-05`.** Cần khẳng định hai cách mã hóa trước đó đều hợp lệ với mục tiêu tương ứng, rồi mới chuyển sang trường hợp chọn sai phần thưởng cho một mục tiêu đã xác định.
- **`L01-6-06` → `L01-6-07`.** Vừa trình bày bốn trường hợp gặp khó, mạch chuyển ngay sang “Chấp nhận giả thuyết”. Nên thay câu nối bằng “Với mục tiêu biểu diễn được, cần tối đa hóa lợi tức kỳ vọng.” Câu này xác định phạm vi của bảy hệ quả.

Tôi không coi việc thiếu vòng thuật toán, chạy tay thuật toán hay trang cài đặt là điểm trừ.

### Mật độ và tính khả thi

Theo `storyboard-chung.md`, toàn bài đã đủ 72 trang. Các đề xuất trên giữ nguyên 14 trang của mạch 6 và không yêu cầu gộp hay bỏ trang ở mạch khác.

Ba trang cần ưu tiên kiểm tra mật độ khi dựng là:

- `L01-6-06` vì phải giữ cả bốn trường hợp và một minh họa đủ sức giải thích.
- `L01-6-08` vì định nghĩa hiện tại đã bị rút gọn đến mức dễ hiểu sai.
- `L01-6-09` vì bảy hàng nguyên nhân, câu hỏi và phần học phải cùng đọc được.

Các câu thay thế và nhãn hình trong báo cáo là đề xuất biên tập. Chưa có SVG và HTML hoàn chỉnh để xác nhận số đếm cuối cùng bằng `deck_lint.py`, nên tôi không kết luận các trang này đã vi phạm trần mật độ.

## 5. Thứ tự ưu tiên chỉnh sửa

1. **`L01-6-08`** — Sửa “thưởng cố định” thành “phân phối thưởng cố định”, làm rõ điều kiện cùng tình huống.
2. **`L01-6-06`** — Minh họa vì sao thông tin của chuyển hiện tại có thể không đủ để biểu diễn mục tiêu.
3. **`L01-6-07`, `L01-6-09`** — Chốt nội dung bảy hàng, phân biệt H2 với H6, bỏ cột bài.
4. **`L01-6-03`, `L01-6-04`** — Hoàn thiện các nhánh bị nén và bổ sung phép thay số cho hàng ô 6.
5. **`L01-6-05`, `L01-6-10`** — Cho sinh viên thấy một cách thưởng đúng và lý do phân loại.
6. **`L01-6-01`, `L01-6-02`, `L01-6-11`–`L01-6-13`** — Làm rõ nhu cầu mở mạch, gợi ý vận dụng và lý do giá trị kết thúc bằng 0.

## 6. Câu hỏi cho tác giả

Không có điểm trừ nào cần thay đổi luật cố định mới khắc phục được.

Các vấn đề chính đều có thể xử lý bằng cách biên tập lại mặt trang, hoàn thiện nhãn và cấu trúc hình, hoặc điều chỉnh trình tự hiện dần trong số trang hiện có.

## 7. Bảng điểm

Điểm dưới đây phản ánh storyboard hiện tại, trước khi áp dụng các đề xuất. Với những hình mới chỉ được mô tả cấu trúc, tôi chấm theo thông tin đã đặc tả được và không giả định rằng bản dựng sau này sẽ tự bổ sung những nội dung còn thiếu.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8. Thấy được vì sao phải kiểm tra cách mã hóa, nhưng mục đích của từng nhánh trên bản đồ `L01-6-07`–`L01-6-09` còn phải dựa vào nguồn ngoài trang. |
| Hiểu trực quan thuật toán | 7 | Mốc 7. Kể lại được cách đổi mã hóa, nhưng `L01-6-06` thiếu lý do của các phản ví dụ và `L01-6-08` dễ gây hiểu sai về phân phối thưởng. |
| Mạch dẫn dắt | 8 | Mốc 8. Trình tự khái niệm hợp lý, còn thiếu cầu nối giữa hai mã hóa hợp lệ và đặt sai ở `L01-6-04`–`L01-6-05`, cùng điều kiện chuyển sang hệ quả ở `L01-6-07`. |
| Trực quan hóa | 8 | Mốc 8. Cây xác suất và bản đồ nhiều lớp mang ý chính, nhưng `L01-6-06` còn dựa vào chữ và cây `L01-6-03` nén hai đoạn diễn biến quan trọng. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Các xác suất và kỳ vọng đều đúng, còn thiếu nghĩa tường minh của \(P_d\) và dòng thay số nối hàng ô 6 với hai kỳ vọng ở `L01-6-04`. |
| Cân bằng trực giác–chứng minh | 7 | Mốc 7. Ví dụ đổi mã hóa có lập luận rõ, nhưng kết luận về khả năng biểu diễn mục tiêu ở `L01-6-06` chưa có một minh họa đủ để tự giải thích. |
| Từ lý thuyết đến thuật toán | 7,5 | Mốc 7–8. Hướng từ giả thuyết đến bài toán con đã rõ về cấu trúc, nhưng `L01-6-07`–`L01-6-09` chưa cho phép tự nối đầy đủ bảy nguyên nhân, câu hỏi và phần học. |
