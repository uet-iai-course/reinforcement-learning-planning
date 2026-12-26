# Nhận xét của Codex: storyboard mạch 3 "Phần thưởng và lợi tức", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 13 trang (L01-2-07, L01-4-09, L01-3-01, L01-3-00, L01-3-02, L01-3-03, L01-3-04, L01-3-05, L01-3-06, L01-3-07, L01-3-08, L01-3-09, L01-3-10).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Phần thưởng và lợi tức", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-3-01). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Đánh giá storyboard mạch 3 — Phần thưởng và lợi tức

## 1. Kể lại như sinh viên

*Phần này chỉ dựa vào mục “Mặt trang” và mô tả hình dự kiến của `L01-3-00` đến `L01-3-10`. Tôi chưa dùng ghi chú bài giảng hay phần giải thích ý đồ của tác giả để bổ sung lời kể.*

### 1.1. Ý đồ của mạch

Em đã biết môi trường trả phần thưởng sau mỗi hành động, nhưng hai nước đi dẫn đến kết quả khác nhau vẫn có thể nhận cùng phần thưởng ngay lúc đó. Vì vậy, em cần một đại lượng tính đến cả những gì xảy ra về sau. Phần này đi từ cách quy định phần thưởng cho từng chuyển đến cách cộng các phần thưởng thành lợi tức, tính lợi tức ngược từ cuối lượt và xác định giới hạn của nó.

### 1.2. Các khái niệm và cách tính

#### Phần thưởng — `L01-3-01` đến `L01-3-03`

Phần thưởng là một số thực do môi trường trả sau hành động của tác tử. Bài toán quy định cách cho điểm, mỗi chuyển có một số và độ lớn của số đó bị chặn.

- **Ví dụ.** Trong ván X 4, O 1, X 6, X nhận lần lượt 0 và 1. Robot có thể nhận phần thưởng âm khi di chuyển.
- **Phi ví dụ.** Câu “nước đúng là ô 9” là một lời chỉ dẫn, không phải một số thực. Một điểm số không gắn với chuyển nào cũng không thỏa định nghĩa.
- **Điều em hiểu thêm.** Phần thưởng có thể âm, bằng không hoặc dương. Nhận 0 chưa đủ để kết luận một hành động là tốt hay xấu.

Vì sao ván có ba nước đi nhưng chỉ có hai phần thưởng, nếu chỉ nhìn riêng bảng ở `L01-3-03`, **không rút ra được từ trang chiếu**. Em phải nhớ lại cách đếm chuyển từ mạch trước hoặc chờ xem hình ở `L01-3-04`.

#### Phần thưởng trễ và lượt — `L01-3-04`

Em thấy hai ván có kết quả khác nhau. Một ván X đánh ô 4 rồi thắng, ván kia X đánh ô 1 rồi thua. Ngay sau nước đầu, cả hai đều nhận 0.

Trong cách cho điểm này, phần thưởng trước chuyển cuối đều bằng 0. Em phải chờ đến cuối ván mới biết kết quả.

Một lượt kéo dài đến thời điểm kết thúc, với một giới hạn về số chuyển. Em hiểu hai ván có thể kết thúc ở hai thời điểm khác nhau.

Tuy nhiên, cách phân biệt bằng số cụ thể giữa thời điểm kết thúc thực tế và giới hạn độ dài của lượt **không rút ra được từ trang chiếu** `L01-3-04`.

#### Lợi tức — `L01-3-05`, `L01-3-06`, `L01-3-09`

Lợi tức tại một bước là tổng tất cả phần thưởng còn nhận được từ sau bước đó đến hết lượt.

- **Ví dụ.** Trong ván thắng, lúc bắt đầu em còn nhận 0 và 1 nên lợi tức bằng 1. Sau chuyển đầu, em vẫn còn nhận 1. Khi ván đã kết thúc, lợi tức bằng 0.
- **Phi ví dụ.** Nếu chỉ lấy phần thưởng đầu tiên của ván thắng thì em bỏ sót phần thưởng thắng ván. Nếu cộng những phần thưởng đã nhận trước thời điểm đang xét thì em cộng nhầm phần quá khứ.
- **Điều em hiểu thêm.** Cùng chọn ô 4 vẫn có thể nhận lợi tức khác nhau tùy cách O trả lời.

Em chưa nhìn thấy một ván cụ thể trong đó X cũng chọn ô 4 nhưng nhận lợi tức 0. Diễn biến tạo ra kết quả thứ hai này **không rút ra được từ trang chiếu** `L01-3-06`.

#### Cách tính lợi tức ngược — `L01-3-07`

Đây là cách tính trên một lượt đã ghi lại. Mạch không giới thiệu thuật toán học.

**Ý tưởng trong một câu.** Khi đã biết tổng phần thưởng còn lại ở thời điểm sau, em chỉ việc cộng thêm phần thưởng của chuyển vừa đi qua để biết tổng ở thời điểm trước.

Em sẽ làm như sau:

1. Đặt lợi tức ở cuối lượt bằng không vì không còn phần thưởng nào.
2. Lùi về chuyển cuối, cộng phần thưởng của chuyển đó với kết quả vừa có.
3. Tiếp tục lùi từng chuyển, mỗi lần dùng lại kết quả đã tính.
4. Dừng khi đã tính được lợi tức ở đầu lượt.

Cách này đúng vì tổng cần tính gồm phần thưởng kế tiếp và toàn bộ những phần thưởng sau nữa. So với cộng trực tiếp từ từng thời điểm, cách tính ngược tận dụng phần tổng đã biết.

Em có thể suy ra cách làm từ công thức. Tuy nhiên, thứ tự hiện bảng được mô tả ở `L01-3-07` khiến em gặp phép cộng dùng kết quả trung gian trước khi thấy kết quả đó được tính.

### 1.3. Kể lại các công thức chính

#### Mã hóa kết quả \((1,0,0)\) — `L01-3-01`

Ba số lần lượt ứng với thắng, hòa và thua của X. Chuyển thắng nhận 1, các chuyển còn lại nhận 0.

Vì vậy, cách mã hóa này phân biệt thắng với hòa hoặc thua. Hai kết quả hòa và thua cùng được tính 0.

#### Định nghĩa lợi tức — `L01-3-05`

\[
G_t=R_{t+1}+R_{t+2}+\cdots+R_T,\qquad G_T=0.
\]

- \(t\) là thời điểm em đang đứng để nhìn về phần còn lại của lượt.
- \(R_{t+1}\) là phần thưởng nhận ngay sau hành động tại thời điểm ấy.
- Các số hạng tiếp theo là phần thưởng nhận được trong những chuyển còn lại.
- \(T\) là thời điểm lượt kết thúc.
- \(G_t\) là tổng em thu được khi cộng các phần thưởng ấy.

Trong ván thắng, đứng ở đầu ván em cộng 0 với 1. Đứng ở cuối ván em không còn gì để cộng.

#### Hệ thức truy hồi — `L01-3-07`

\[
G_t=R_{t+1}+G_{t+1},\qquad G_T=0.
\]

Số hạng đầu là phần thưởng của chuyển sắp xét. Số hạng sau là toàn bộ phần thưởng còn lại kể từ thời điểm kế tiếp, đã được cộng sẵn.

Trong ván thắng, em bắt đầu với 0 ở cuối ván, cộng 1 được 1, rồi cộng 0 vẫn được 1.

Riêng kết quả robot có \(G_0=0{,}7\), số lần di chuyển và phần thưởng nào bù lại chi phí di chuyển **không rút ra được từ trang chiếu** `L01-3-07`.

#### Cận của lợi tức — `L01-3-07`

\[
|G_t|\le (T-t)R_{\max}\le LR_{\max}.
\]

- \(|G_t|\) là độ lớn của lợi tức, kể cả khi lợi tức âm.
- \(T-t\) là số chuyển còn lại.
- \(R_{\max}\) giới hạn độ lớn phần thưởng của một chuyển.
- \(L\) giới hạn số chuyển của cả lượt.

Em hiểu rằng càng còn nhiều chuyển thì tổng có thể càng lớn về độ lớn. Tuy nhiên, một phép thay số cụ thể để kiểm tra cả hai bất đẳng thức trên ván cờ, và lý do tại sao phải xét độ lớn khi có phần thưởng âm, **không rút ra được đầy đủ từ trang chiếu** `L01-3-07`.

---

## 2. Nhận xét tổng thể

**Mạch có một tình huống mở khái niệm tốt, nhưng chưa khai thác hết sức giải thích của chính hai ván cờ đã chọn.**

Điểm mạnh nhất là sinh viên có lý do thực sự để học lợi tức. Hai nước đầu nhận cùng phần thưởng nhưng hai ván kết thúc khác nhau. Đây là một tình huống có thể khiến sinh viên tự nhận ra sự thiếu hụt của phần thưởng một bước, trước khi nhìn thấy công thức.

Điểm yếu nhất nằm ở khoảng `L01-3-04` đến `L01-3-07`. Hình hai ván xuất hiện đúng lúc, nhưng khi chuyển sang định nghĩa lợi tức thì một ván biến mất. Đến lúc tính ngược, sinh viên lại phải đọc một bảng khác, rồi chuyển sang robot và một bất đẳng thức tổng quát trên cùng trang.

Có ba việc đáng ưu tiên khi dựng:

1. Giữ hai ván cờ trên cùng một hình xuyên suốt quá trình hình thành khái niệm lợi tức.
2. Làm cho chiều tính ngược nhìn thấy được bằng thứ tự hiện và vị trí các kết quả.
3. Tách hệ thức truy hồi và cận lợi tức thành hai thời điểm tiếp nhận kiến thức.

Các đề xuất dưới đây giữ nguyên **11 trang, 18 phút của mạch và 72 trang của toàn bài**.

## 3. Phân tích và đề xuất theo từng cụm trang

### 3.1. Từ tín hiệu học đến phần thưởng

#### `L01-3-01` — Ý đồ của mạch; Mạch dẫn dắt

Câu nối hiện tại:

> Vòng tương tác có \(R_{t+1}\); còn phải nói nó là số gì.

Câu này nối đúng với mạch trước. Tuy nhiên, sinh viên vừa học rằng cả nước 1 và nước 4 đều nhận 0 ở `L01-2-09`. Việc tận dụng ngay điều đã biết sẽ tạo động lực rõ hơn cho cả mạch.

**Đề xuất thay câu nối:**

> Hai nước cùng nhận 0. Phần thưởng ghi nhận điều gì?

Vì luật không dùng câu hỏi tu từ, khi dựng nên dùng dạng khẳng định:

> Hai nước cùng nhận 0. Cần biết cách chấm mỗi chuyển.

Giữ hình vòng tương tác và hiệu ứng tô mũi tên phần thưởng. Khi hiện mã hóa, đặt ba kết quả thắng, hòa, thua thẳng hàng với ba số 1, 0, 0.

Sinh viên sẽ đọc được ngay rằng bộ ba là **quy định chấm điểm**. Điều này cũng chuẩn bị cho nội dung về lựa chọn phần thưởng ở mạch 6.

#### `L01-3-02` và `L01-3-03` — Hiểu trực quan thuật toán; Liên kết ví dụ–toán

Ba thuộc tính trong định nghĩa rõ và hai phi ví dụ được chọn hợp lý. Điểm còn vướng là bảng dùng một cặp số làm ví dụ ngay sau khi nhấn mạnh phần thưởng là một số thực.

Sinh viên mới học có thể hiểu nhầm rằng bản thân cặp \((0,1)\) là phần thưởng của một chuyển.

**Đề xuất tại `L01-3-03`:**

- Thay dòng ví dụ ván cờ bằng “X 4, O 1 nhận 0; X 6 nhận 1”, khi dựng tách thành hai dòng ngắn trong cùng ô.
- Đổi tên cột cuối từ “Vi phạm” thành “Thuộc tính thiếu”.
- Giữ ví dụ robot để thể hiện dấu âm.

Có thể thay câu cuối bằng:

> Phần thưởng có thể âm, bằng 0 hoặc dương.

Một tinh chỉnh có ích cho M2 là diễn đạt phi ví dụ “nước đúng là ô 9” bằng cụm **“chỉ dẫn nước đi”** trong cột giải thích, bên cạnh thuộc tính về số thực. Sinh viên sẽ hiểu sự khác nhau về chức năng giữa nhãn và phần thưởng, kể cả khi một nhãn được mã hóa bằng số.

### 3.2. Từ phần thưởng trễ đến nhu cầu có lợi tức

#### `L01-3-04` — Hiểu trực quan thuật toán; Trực quan hóa

Đây là trang có tiềm năng trực quan tốt nhất của mạch.

Hình dự kiến đã có hai ván và các phần thưởng trên mũi tên. Cần bảo đảm hình còn thể hiện được ba điều:

- Hai ván cùng bắt đầu từ thế cờ \(p\).
- Một chuyển được đếm theo hành động của X, bao gồm phản hồi của O nếu có.
- Hai lượt kết thúc ở các thời điểm khác nhau.

**Đề xuất hình `delayed-reward.svg`:**

Vẽ hai hàng có chung các cột thời gian \(0,1,2\).

- Hàng trên bắt đầu từ \(p\). Mũi tên đầu ghi “X 4, O 1”, mang \(R_1=0\), đến thế \(q\). Mũi tên tiếp ghi “X 6”, mang \(R_2=1\), đến bàn cờ thắng với hàng 4–5–6 được đánh dấu. Ghi \(T=2\) tại điểm dừng.
- Hàng dưới cũng bắt đầu từ \(p\). Mũi tên đầu ghi “X 1, O 9”, mang \(R_1=0\), đến bàn cờ thua với hàng 7–8–9 được đánh dấu. Ghi \(T=1\) tại điểm dừng.
- Căn thẳng hai nhãn \(R_1=0\) theo chiều dọc. Dùng một đường bao chung để nhấn mạnh chúng bằng nhau.
- Để trống phần bên phải của ván thua. Không vẽ thêm một chuyển nhận 0 sau khi ván đã kết thúc.

**Thứ tự hiện đề nghị:**

1. Hai chuyển đầu và hai số 0.
2. Kết quả của hai ván.
3. Các mốc kết thúc.
4. Nhận xét về phần thưởng trễ.

Hình này tự giải thích được vì sao ba nước đặt quân có thể tạo thành hai chuyển.

Về mật độ, `L01-3-04` hiện đồng thời giới thiệu lượt, thời điểm kết thúc, giới hạn độ dài và phần thưởng trễ. Nên đưa nhận xét về tính trễ sang cuối `L01-3-03`, thay cho câu nhận xét về dấu nếu cần. Dành `L01-3-04` để xác lập khái niệm lượt trên hình hai ván và làm hiện rõ nhu cầu cộng phần thưởng.

#### `L01-3-04` → `L01-3-05` — Mạch dẫn dắt; Ý đồ của mạch

**Đây là bước nhảy quan trọng nhất cần sửa.**

Trong `ghi-chu.md`, Ví dụ 01.4 cho sinh viên nhìn thấy tổng phần thưởng của **cả hai ván** trước khi phát biểu định nghĩa. Storyboard chuyển từ hai ván có cùng phần thưởng đầu sang công thức tổng quát, sau đó chỉ thay số cho ván thắng.

Sinh viên có thể học được cách cộng nhưng chưa trực tiếp nhìn thấy phép cộng giải quyết khó khăn vừa nêu.

**Đề xuất tại `L01-3-05`:** dùng lại hai hàng của hình `L01-3-04`, rút gọn bàn cờ thành các mốc và mũi tên.

- Ván thắng có hai phần thưởng 0 và 1. Một dấu ngoặc chạy bên dưới cả hai chuyển, ghi \(G_0=0+1=1\).
- Ván thua có một phần thưởng 0. Dấu ngoặc chỉ chạy dưới chuyển duy nhất, ghi \(G_0=0\).
- Dùng đúng màu phần thưởng và màu lợi tức đã quy định trong storyboard chung.
- Sau khi hai tổng hiện ra, mới hiện định nghĩa tổng quát.

Có thể thay câu “Lợi tức gom mọi hậu quả tới hết lượt” bằng câu cụ thể hơn:

> Hai ván cùng nhận 0 ban đầu nhưng có lợi tức khác nhau.

Câu này trả lời trực tiếp vấn đề đã đặt ở trang trước. Tiêu đề và công thức vẫn làm nhiệm vụ định nghĩa.

### 3.3. Làm rõ thời điểm đứng để tính lợi tức

#### `L01-3-05` và `L01-3-06` — Hiểu trực quan thuật toán; Trực quan hóa

Cách đặt dấu ngoặc dưới hai nhóm số hạng ở `L01-3-05` là một lựa chọn tốt. Nên giữ. Tuy nhiên, khó khăn thực tế của sinh viên là xác định **đứng ở đâu thì cộng từ đâu**.

Bảng ở `L01-3-06` giải thích bằng chữ “mọi số sau \(t\)” và “số trước \(t\)”. Cách diễn đạt này vẫn đòi hỏi sinh viên tự dựng một trục thời gian trong đầu.

**Đề xuất thay phần chính của bảng bằng một trục thời gian dùng chung.**

Vẽ ba mốc \(0,1,2\), hai mũi tên lần lượt mang phần thưởng 0 và 1. Phía dưới vẽ ba dấu ngoặc:

- Ngoặc bắt đầu từ mốc 0, bao cả hai mũi tên, kết quả 1.
- Ngoặc bắt đầu từ mốc 1, chỉ bao mũi tên cuối, kết quả 1.
- Tại mốc 2, không còn mũi tên, kết quả 0.

Sau đó hiện hai cách lấy sai ngay trên hình:

- Tại mốc 0, chỉ khoanh phần thưởng đầu. Ghi “thiếu phần thưởng cuối”.
- Tại mốc 2, khoanh cả hai phần thưởng phía trái. Ghi “đã nhận trước đó”.

Hình có thể thay cho các công thức nội dòng lặp lại trong bảng. Các nhãn ngắn, không cần thu nhỏ chữ.

Cách này cũng làm rõ một ngoại lệ quan trọng. Ở chuyển cuối, phần thưởng kế tiếp đứng riêng **vẫn bằng lợi tức** vì không còn phần thưởng nào khác. Sinh viên sẽ tránh được cách ghi nhớ sai rằng một phần thưởng riêng lẻ luôn là phi ví dụ của lợi tức.

#### `L01-3-06` — Từ lý thuyết đến thuật toán; Liên kết ví dụ–toán

Dòng cuối:

> Cùng nước 4: \(G_0\in\{0,1\}\), tùy O.

Đây là một nhận xét quan trọng để mở sang chính sách và hàm giá trị. Tuy nhiên, hai ván sinh viên vừa nhìn thấy lại bắt đầu bằng **hai nước khác nhau**.

Do đó, hai ván ấy chưa minh họa trực tiếp được nhận xét về cùng nước 4.

**Đề xuất:** bổ sung một hình kết quả rất nhỏ, dùng lại thế cờ chung, hiện sau phần phi ví dụ:

- X 4 → O 1 → X 6 → thắng, lợi tức 1.
- X 4 → O 9 → thua, lợi tức 0.

Chỉ cần hai nhánh và hai kết quả. Không cần tính tay thêm.

Có thể dùng một câu kết:

> Một ván chưa đủ để đánh giá nước 4.

Câu này tạo lý do để sinh viên tiếp nhận câu mở `L01-4-01` đã có trong storyboard chung: “Lợi tức biết sau ván; nước phải chọn trước.”

### 3.4. Tính ngược và cận của lợi tức

#### `L01-3-07` — Mạch dẫn dắt; Hiểu trực quan thuật toán

**Thứ tự fragment hiện tại bị đảo so với thứ tự phụ thuộc của phép tính.**

Bảng xếp hàng \(t=1\) ở trên và hàng \(t=0\) ở dưới. Storyboard lại yêu cầu hiện từng hàng từ dưới lên. Khi dựng đúng mô tả, sinh viên sẽ nhìn thấy:

\[
G_0=0+1=1
\]

trước khi thấy số 1 ở vế phải được tạo ra từ:

\[
G_1=1+0=1.
\]

Đây là điểm trừ về trình tự có thể sửa trực tiếp.

**Đề xuất hình và hiệu ứng:**

Giữ trục thời gian của `L01-3-06`. Phía trên là hai mũi tên phần thưởng theo chiều diễn biến ván. Phía dưới là các kết quả lợi tức hiện theo chiều ngược lại.

- Hiện \(G_2=0\) ở đầu bên phải.
- Tô phần thưởng 1 của chuyển cuối, nối với số 0 vừa có, hiện \(G_1=1+0=1\).
- Tô phần thưởng 0 của chuyển đầu, nối với kết quả 1 vừa tính, hiện \(G_0=0+1=1\).

Nếu giữ bảng, thêm hàng kết thúc ở trên cùng, tiếp theo là hàng 1 và hàng 0, rồi hiện **từ trên xuống**.

Như vậy, sinh viên sẽ nhìn thấy hai chiều khác nhau trên cùng một ví dụ. Ván cờ diễn ra theo chiều thời gian, còn lợi tức được tính từ cuối về đầu.

#### `L01-3-07` — Cân bằng trực giác–chứng minh

Dòng chứng minh “Tách số hạng đầu khỏi tổng (3.1)” đúng về toán học nhưng còn hai khó khăn nhỏ:

- Công thức ở `L01-3-05` chưa thể hiện số hiệu (3.1) trong mô tả mặt trang.
- Sinh viên phải tự nhận ra phần tổng còn lại chính là \(G_{t+1}\).

Nên dùng lại cách đặt dấu ngoặc đã có trong định nghĩa:

\[
G_t=
\underbrace{R_{t+1}}_{\text{chuyển kế tiếp}}
+
\underbrace{R_{t+2}+\cdots+R_T}_{G_{t+1}}.
\]

Sau đó hiện:

\[
G_t=R_{t+1}+G_{t+1},\quad 0\le t<T,
\qquad G_T=0.
\]

Đây là hai công thức hiển thị, đúng giới hạn. Phép biến đổi nhìn thấy được trực tiếp, đồng thời làm rõ miền áp dụng của hệ thức.

#### `L01-3-07` — Liên kết ví dụ–toán

Dòng robot hiện tại:

> Robot, mất 0,1 mỗi lần đi: \(G_0=0{,}7\).

Sinh viên không thể kiểm tra số 0,7 từ dữ kiện này. Theo Ví dụ 01.5 trong `ghi-chu.md`, robot đi ba lần rồi hút được rác, nhận 1.

**Đề xuất thay bằng đúng một dòng kết quả:**

> Ba lần đi mất 0,1 mỗi lần, hút rác được 1: \(G_0=0{,}7\).

Khi dựng có thể đặt dữ kiện và kết quả trong hai ô của một hàng ở `L01-3-08`. Không cần bảng tính ngược thứ hai, phù hợp TB25.

#### `L01-3-07` — Cân bằng trực giác–chứng minh; Trực quan hóa

Trang hiện chứa hệ thức, chứng minh, bảng tính tay, kết quả robot, cận và lý do của cận. Đây là quá nhiều mục tiêu nhận thức trong một lần dừng.

Ngoài ra, câu:

> Còn tối đa \(L\) số hạng, mỗi số không quá \(R_{\max}\).

chưa diễn đạt đủ lý do cho cận trị tuyệt đối khi phần thưởng có thể âm. Điều cần dùng là **độ lớn** của từng số hạng bị chặn.

Nên dành một trang hiện có cho cận. Ví dụ trên chính ván thắng:

\[
|G_t|\le (T-t)R_{\max}\le LR_{\max}.
\]

\[
|G_0|=1\le 2\cdot1\le5\cdot1.
\]

Ở đây, \(T=2\) là số chuyển của ván đang xét, \(L=5\) là giới hạn số nước của X trong một ván Tic-tac-toe theo Định nghĩa 01.10 của ghi chú.

**Đề xuất hình:** một dải năm ô biểu diễn giới hạn số chuyển. Hai ô đầu có viền đậm, ghi 0 và 1, ba ô còn lại để mờ và ghi chung “giới hạn”. Một ngoặc bao hai ô đầu, một ngoặc khác bao cả năm ô.

Dòng giải thích ngắn:

> Độ lớn của tổng không vượt tổng các độ lớn.

Sinh viên nhìn thấy ngay sự khác nhau giữa độ dài thực tế và giới hạn chung, đồng thời hiểu tại sao cận có thể lớn hơn nhiều so với lợi tức thực nhận.

### 3.5. Liên hệ thực tế, câu hỏi và bài tập

#### `L01-3-08` — Liên kết ví dụ–toán; Từ lý thuyết đến thuật toán

Bảng ba hệ thống có ích vì cho thấy cùng một phép cộng có thể:

- Cộng thay đổi điểm số.
- Đếm số lần khách hàng bấm quảng cáo.
- Ghi nhận kết quả thắng ván.

Tuy nhiên, hàng DQN trên Atari cần làm rõ điều kiện. Theo Tình huống 01.3 trong `ghi-chu.md`, phần thưởng khi huấn luyện được cắt theo dấu, còn khi đánh giá thì dùng điểm số gốc. Tổng các thay đổi điểm nguyên gốc bằng chênh lệch điểm cuối và điểm đầu.

**Đề xuất sửa trực tiếp các ô:**

- “DQN trên Atari” thành “Atari khi đánh giá”.
- “Điểm cả màn chơi” thành “Điểm cuối trừ điểm đầu”.
- Với quảng cáo, ghi đủ “Bấm nhận 1, còn lại 0”.
- Với TD-Gammon, ghi “Thắng nhận 1, còn lại 0”.

Nếu chuyển kết quả robot từ `L01-3-07` sang đây, đổi tiêu đề thành **“So sánh: phần thưởng và lợi tức”**, tránh phải nhấn mạnh số lượng hệ thống.

Bảng sẽ giúp sinh viên nhận ra một phân biệt có ích cho phần sau của học phần: có bài toán phần thưởng xuất hiện ở nhiều chuyển, có bài toán phải chờ đến cuối lượt.

#### `L01-3-09` — Hiểu trực quan thuật toán; Mạch dẫn dắt

Câu hỏi hiện tại kiểm tra đúng một nhầm lẫn quan trọng. Tôi đề nghị giữ nội dung câu hỏi này.

Có thể làm đáp án trực quan hơn bằng cách tái sử dụng trục thời gian của `L01-3-06`. Đặt một vạch đứng tại mốc 2, tô mờ hai phần thưởng nằm bên trái và để trống phía phải.

Lời giải có thể rút thành:

> **Lời giải:** Ván đã kết thúc. Sau mốc 2 không còn phần thưởng, nên \(G_2=0\).

Với cách bố trí lại ở mục 4 dưới đây, câu hỏi có thể trở thành phần kiểm tra cuối trang ví dụ và phi ví dụ, giải phóng một trang cho cận.

#### `L01-3-10` — Hiểu trực quan thuật toán; Liên kết ví dụ–toán

Bài tập có giá trị sư phạm tốt. Phần thưởng âm nằm giữa lượt khiến sinh viên phải thực sự quan tâm đến vị trí bắt đầu tính tổng.

Có một sai khác cần sửa so với Bài tập 01.3 trong `ghi-chu.md`. Đề nguồn giới hạn câu (b) ở các bước \(0,1,2,3\). Mặt trang hiện bỏ giới hạn này.

Nếu xét cả thời điểm 4, sinh viên hoàn toàn có lý khi trả lời thêm \(G_4=0<1\), trong khi đáp án nguồn chỉ xét bước 0 và 1. Đây là sự mơ hồ có thể ảnh hưởng đến việc chấm bài.

**Đề xuất mặt trang:**

> Robot va ghế, nhận dãy phần thưởng \((0,-1,0,1)\), kết thúc tại \(T=4\).
>
> a) Tính ngược các lợi tức. Kiểm tra lợi tức đầu lượt bằng tổng.
>
> b) Trong các bước \(0,1,2,3\), bước nào có lợi tức nhỏ hơn phần thưởng cuối? Vì sao?

Giữ nguyên yêu cầu không hiện lời giải.

## 4. Phương án bố trí lại trong 11 trang

Để xử lý mật độ của `L01-3-07` mà không tăng số trang, tôi đề xuất **gộp phần tự kiểm tra hiện tại của `L01-3-09` vào `L01-3-06`, dùng vị trí được giải phóng cho cận**.

Các mã dưới đây là mã sau khi sắp xếp lại.

- **`L01-3-00`** — Giữ trang tiêu đề và năm cụm từ khóa.
- **`L01-3-01`** — Vòng tương tác và cách mã hóa kết quả.
- **`L01-3-02`** — Định nghĩa phần thưởng.
- **`L01-3-03`** — Ví dụ, phi ví dụ và nhận xét về phần thưởng trễ.
- **`L01-3-04`** — Hai ván cùng phần thưởng đầu, hai thời điểm kết thúc. Làm rõ lượt trên hình.
- **`L01-3-05`** — Cộng phần thưởng của cả hai ván rồi phát biểu định nghĩa lợi tức.
- **`L01-3-06`** — Trục thời gian, ví dụ, phi ví dụ. Dùng câu hỏi hiện tại của `L01-3-09` thay cho hàng phi ví dụ về tổng quá khứ, hiện đáp án sau.
- **`L01-3-07`** — Hệ thức truy hồi, lý do và tính ngược trên ván thắng.
- **`L01-3-08`** — Cận lợi tức, hình độ dài thực tế và giới hạn chung.
- **`L01-3-09`** — Bảng liên hệ thực tế của `L01-3-08` cũ, thêm một dòng robot nếu đủ mật độ. Kết bằng nhận xét về tính ngẫu nhiên của lợi tức.
- **`L01-3-10`** — Bài tập robot, bổ sung miền xét của câu (b).

Để tránh quá tải ở `L01-3-06`, hình hai nhánh cùng chọn ô 4 có thể chuyển sang cuối `L01-3-09`, thay cho dòng kết bằng chữ, hoặc dùng làm hình mở `L01-4-01` nếu trang đó còn chỗ.

Phương án này giữ đúng một “Câu hỏi:” nhanh, một bài tập cuối mạch và một ví dụ tính tay đầy đủ.

Khi dựng cần đo lại số âm tiết và ký hiệu nội dòng, đặc biệt ở `L01-3-04`, `L01-3-06` và `L01-3-07`. Storyboard hiện dẫn tới mục số đếm nhưng các tệp được cung cấp chưa có kết quả lint chi tiết của từng trang. Tôi không tính một lỗi vượt trần âm tiết cụ thể khi chưa có kết quả đó.

## 5. Từ khái niệm đến bài toán con

Đối chiếu `storyboard-chung.md` và mục 6.4 trong `ghi-chu.md`, mạch này có thể chuẩn bị cho ba câu hỏi lớn của học phần mà chỉ cần những nhận xét ngắn trên mặt trang.

### `L01-3-04` — Phần thưởng trễ dẫn đến bài toán gán công

Nước 4 nhận 0 nhưng đã góp phần tạo ra hàng thắng 4–5–6. Nếu sinh viên chỉ nhìn số 0, họ không biết công của nước này được ghi nhận thế nào.

**Gợi ý thể hiện trên hình:** tại bàn cờ thắng, đánh dấu quân X ở ô 4 cùng hàng thắng 4–5–6. Người xem có thể lần ngược về nước đi đã nhận 0.

Đây là trực giác cho hệ quả H3 và bài toán học từ kinh nghiệm khi chưa biết mô hình.

### `L01-3-06` — Lợi tức thay đổi dẫn đến bài toán đánh giá

Cùng chọn ô 4 có thể thắng hoặc thua. Vậy khi phải chọn trước lúc biết O trả lời thế nào, dựa vào đại lượng nào để đánh giá?

Hình hai nhánh được đề xuất ở trên tạo nhu cầu tự nhiên cho chính sách và kỳ vọng của lợi tức ở mạch 4.

Hiện storyboard đã nêu được tính ngẫu nhiên, nhưng chưa cho sinh viên thấy đủ bằng chứng trực quan và ý nghĩa của nó đối với việc chọn nước.

### `L01-3-07` — Cận hữu hạn dẫn đến giới hạn của cách định nghĩa

Cận sử dụng giả thiết số chuyển có giới hạn. Nếu bỏ giới hạn ấy, lập luận vừa học không còn cho một cận hữu hạn chung.

Khi tách trang cận, có thể kết bằng một câu:

> Cận này cần giới hạn hữu hạn về số chuyển.

Đây là điểm xuất phát cho hệ quả H1 về việc đặc tả bài toán có lượt dài hoặc không giới hạn. Không cần đưa thêm công thức hay tên bài sau.

## 6. Những điểm nên giữ nguyên

- **`L01-3-00`** — Năm cụm từ khóa bao quát đúng kiến thức cần nắm. Không cần thêm câu dẫn.
- **`L01-3-01`** — Dùng lại sơ đồ vòng tương tác và tô riêng mũi tên phần thưởng.
- **`L01-3-02` đến `L01-3-03`** — Định nghĩa đi kèm phi ví dụ vi phạm thuộc tính cụ thể.
- **`L01-3-04`** — Hai ván chung thế xuất phát, cùng phần thưởng đầu nhưng khác kết quả.
- **`L01-3-05`** — Dấu ngoặc giải nghĩa hai nhóm số hạng của lợi tức.
- **`L01-3-07`** — Tính tay trên ván cờ chung của bài.
- **`L01-3-10`** — Bài tập có phần thưởng âm ở giữa lượt.

Mạch đang giữ đúng phạm vi khái niệm của Bài 01. Việc không có thuật toán học, trang cài đặt, chiết khấu hay phân tích hội tụ không tạo ra điểm trừ.

## 7. Câu hỏi cho tác giả

Không có điểm trừ nào cần sửa bằng cách vi phạm luật cố định của học phần. Các vấn đề nêu trên đều có thể xử lý bằng cách thay nội dung, thay hình, đổi thứ tự hiện hoặc phân bổ lại các trang hiện có.

## 8. Bảng điểm

Điểm dưới đây dành cho **storyboard hiện tại**, trước khi áp dụng các đề xuất. Việc đánh giá hình dựa trên mô tả dự kiến trong storyboard, chưa đánh giá bản SVG hoặc trang chiếu đã dựng.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8. Thấy nhu cầu cộng phần thưởng ở `L01-3-04`, nhưng `L01-3-05` chưa đối chiếu lợi tức của cả hai ván để khép lại vấn đề. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Kể được hai khái niệm và cách tính ngược, còn phải suy ra diễn biến cho lợi tức 0 của cùng nước 4 ở `L01-3-06` và chiều tính ở `L01-3-07`. |
| Mạch dẫn dắt | 7,5 | Mốc 7–8. Chuỗi khái niệm hợp lý, nhưng `L01-3-04` sang `L01-3-05` thiếu bước đối chiếu tổng và thứ tự hiện ở `L01-3-07` đảo quan hệ phụ thuộc. |
| Trực quan hóa | 8 | Mốc 8. Hình hai ván ở `L01-3-04` mang ý chính, nhưng phạm vi lấy tổng, chiều tính ngược và cận ở `L01-3-05` đến `L01-3-07` còn phụ thuộc nhiều vào chữ và công thức. |
| Liên kết ví dụ–toán | 7,5 | Mốc 7–8. Ván thắng nối được với định nghĩa và truy hồi, còn kết quả robot 0,7 và hai tầng cận ở `L01-3-07` thiếu đường thay số trên mặt trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Hệ thức có lý do tách tổng và ví dụ tính tay, nhưng `L01-3-07` chưa làm rõ phần tổng còn lại và lập luận về độ lớn khi phần thưởng âm. |
| Từ lý thuyết đến thuật toán | 7,5 | Mốc 7–8. `L01-3-06` đã mở nhu cầu đánh giá lợi tức ngẫu nhiên, còn bài toán gán công ở `L01-3-04` và giới hạn của cận ở `L01-3-07` chủ yếu phải nhờ người giảng nối tiếp. |
