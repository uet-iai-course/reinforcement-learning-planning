# Nhận xét của Codex: storyboard mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 16 trang (L01-4-01, L01-4-00, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-4-11, L01-4-12, L01-4-13, L01-4-14, L01-4-15).
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo phản biện storyboard Bài 01 — Mạch 4

**Chính sách, hàm giá trị và mô hình** · 16 trang · 28 phút

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng nội dung “Mặt trang” và mô tả hình dự kiến của mạch 4. Những thông tin đọc được từ ghi chú bài giảng được dành cho phần đối chiếu phía sau.*

### 1.1. Ý đồ của phần này

X phải chọn nước trước khi biết kết quả ván cờ, nên cần một quy tắc chọn nước và một cách đánh giá triển vọng thắng từ thế cờ hiện tại. Phần này đi từ quy tắc chọn nước, qua cách tính lợi tức kỳ vọng khi đã chọn quy tắc, đến cách dự báo phản ứng của O để so sánh các nước trước khi đánh. Cuối cùng, em thấy một dự báo sai về O có thể khiến X chọn nước kém hơn.

### 1.2. Kể lại từng khái niệm và cách sử dụng

Bài không có thuật toán. Em kể lại các khái niệm và những thao tác có thể thực hiện với chúng.

#### Chính sách — `L01-4-01` đến `L01-4-04`

**Ý tưởng.** Chính sách cho biết ở mỗi trạng thái chưa kết thúc, tác tử chọn từng hành động hợp lệ với xác suất bao nhiêu.

Khi đến lượt X, em xác định các ô còn trống, xem quy tắc chọn nước, rồi chọn theo các xác suất mà quy tắc đó quy định.

Ở thế cờ \(q\), có hai nước hợp lệ.

- \(\pi_u\) chọn đều ô 6 và ô 9.
- \(\pi_w\) chọn ô 6 vì thắng ngay.
- \(\pi_d\) cũng chọn ô 6 vì ưu tiên thắng.

Quy tắc đánh ô 5 không hợp lệ vì ô đó không thuộc hai ô được phép chọn. Quy tắc cho mỗi ô xác suất \(0{,}6\) cũng sai vì tổng xác suất vượt quá 1. Quy tắc đánh ô O định đánh đòi biết thông tin không có trong trạng thái hiện tại.

Để kiểm tra một chính sách có tất định hay không, em phải xem mọi trạng thái. Ở \(q\), hai chính sách \(\pi_w\) và \(\pi_d\) đều chọn chắc chắn ô 6. Sang \(p\), chính sách thứ nhất chia đều xác suất cho bốn ô, còn chính sách thứ hai chọn chắc chắn ô 9. Vì vậy, chỉ nhìn \(q\) chưa đủ để kết luận.

Hình hai tập lồng nhau giúp em hiểu chính sách tất định là trường hợp con của chính sách ngẫu nhiên.

**Chưa kể lại được:**

- Khi có nhiều nước cùng thắng ngay, \(\pi_w\) và \(\pi_d\) chọn giữa chúng như thế nào — **không rút ra được từ trang chiếu** `L01-4-01`, `L01-4-04`.
- Vì sao cần cho phép chính sách ngẫu nhiên nếu đã có thể chọn chắc chắn một nước — **không rút ra được từ trang chiếu** `L01-4-04`.

#### Hàm giá trị — `L01-4-05` đến `L01-4-08`

**Ý tưởng.** Giá trị cho biết lợi tức trung bình có thể kỳ vọng từ một trạng thái khi tiếp tục chơi theo một chính sách xác định.

Để tính giá trị của \(q\), em làm như sau.

- Giữ nguyên chính sách muốn đánh giá.
- Liệt kê các diễn biến có thể xảy ra đến hết ván.
- Xác định xác suất và lợi tức của mỗi diễn biến.
- Nhân lợi tức với xác suất tương ứng rồi cộng lại.

Ở \(q\), đánh ô 6 thì thắng và được 1. Đánh ô 9 thì O đánh ô 6, ván hòa và được 0.

Vì thế, chính sách chọn đều có giá trị \(1/2\). Hai chính sách luôn chọn nước thắng tại \(q\) có giá trị 1.

Em hiểu vì sao một ván chỉ cho 0 hoặc 1 mà giá trị có thể bằng \(1/2\). Giá trị tính đến nhiều diễn biến có thể xảy ra.

Câu “giá trị của \(q\) là \(1/2\)” thiếu chính sách đang xét. Phần thưởng bằng 0 ngay sau nước 4 cũng chưa cho biết tổng phần thưởng về sau.

Với cách mã hóa thắng được 1, các kết quả khác được 0, giá trị chính là xác suất thắng.

**Chưa kể lại được:**

- Chính sách \(\pi_r\) của robot làm gì và vì sao các ô có giá trị từ \(0{,}7\) đến 1 — **không rút ra được từ trang chiếu** `L01-4-08`.
- Khi chuyển từ \(q\) sang \(p\), vì sao một trạng thái đang có một giá trị dưới một chính sách lại xuất hiện bốn kỳ vọng khác nhau — **không rút ra được từ trang chiếu** `L01-4-08`, `L01-4-09`.

#### Mô hình và lập kế hoạch — `L01-4-09` đến `L01-4-13`

**Ý tưởng.** Mô hình giúp tác tử dự báo môi trường sẽ phản hồi thế nào sau một hành động. Lập kế hoạch dùng các dự báo đó để lựa chọn trước khi hành động thật.

Ở \(p\), em thử xét từng nước đầu của X.

- Với mỗi nước đầu, O còn ba nước trả lời.
- Nếu O chọn đều, mỗi câu trả lời có xác suất một phần ba.
- Sau đó X chơi theo \(\pi_w\).
- Em xem những diễn biến nào dẫn tới thắng rồi tính kỳ vọng cho từng nước đầu.

Sau nước 4, có một trường hợp thắng và hai trường hợp không thắng, nên kỳ vọng bằng \(1/3\). Bốn nước 1, 4, 6, 9 lần lượt có kỳ vọng \(2/3,\ 1/3,\ 2/3,\ 1\). X nên chọn ô 9.

Nếu X tưởng O luôn chọn ô nhỏ nhất, cả bốn nước đều được dự báo có kỳ vọng bằng 1. X chọn ô 1 theo quy tắc phá hòa, trong khi trước O thật nước này chỉ có kỳ vọng \(2/3\).

Luật chơi cùng cách chơi của O là ví dụ về mô hình cho sẵn. Robot có thể học cách dự báo từ những lần thực hiện lệnh sang phải.

Chính sách và hàm giá trị không phải mô hình. Một cái cho biết X chọn gì, một cái cho biết triển vọng của cả phần ván còn lại. Mô hình dự báo phản hồi kế tiếp của môi trường.

AlphaGo dùng luật cờ vây để lập kế hoạch. DQN chọn lệnh theo mạng và được xếp vào nhóm phi mô hình.

**Chưa kể lại được:**

- Ở nhánh X 4, O 1, trạng thái kế tiếp và phần thưởng kế tiếp cụ thể là gì, rồi từ đó làm sao tới lợi tức 1 — **không rút ra được từ trang chiếu** `L01-4-09`, `L01-4-10`.
- Vì sao sau X 4, O 6 thì X hết đường thắng — **không rút ra được từ trang chiếu** `L01-4-09`.
- Bốn diễn biến cụ thể nào khiến mô hình sai dự báo cả bốn nước đều thắng — **không rút ra được từ trang chiếu** `L01-4-12`.
- DQN lấy thông tin nào để học khi không dùng mô hình — **không rút ra được từ trang chiếu** `L01-4-13`.

#### Câu hỏi và bài tập — `L01-4-14`, `L01-4-15`

Em chọn B ở câu hỏi nhanh vì bảng xác suất thắng có vẻ đánh giá triển vọng của ván cờ.

Tuy nhiên, bảng này ghi theo thế cờ hay theo từng nước, được tạo dưới chính sách nào, và vì sao loại được cả phương án C — **không rút ra được từ trang chiếu** `L01-4-14`.

Ở bài tập, em hiểu người chơi tham lam luôn chọn nước đang có ước lượng cao nhất. Người chơi có thăm dò hành động khác ở điểm nào và vì sao điều đó ảnh hưởng đến dữ liệu học — **không rút ra được từ trang chiếu** `L01-4-15`.

### 1.3. Kể lại các công thức chính bằng lời

#### Điều kiện của chính sách — `L01-4-02`

\[
\pi(a\mid s)\geq 0,\qquad
\sum_{a\in\mathcal A(s)}\pi(a\mid s)=1.
\]

- \(s\) là trạng thái đang xét.
- \(\mathcal A(s)\) là tập những hành động được phép ở trạng thái đó.
- \(a\) là một hành động trong tập.
- \(\pi(a\mid s)\) là xác suất chọn hành động ấy khi đang ở trạng thái đó.

Em kiểm tra từng xác suất không âm, rồi cộng xác suất của tất cả hành động hợp lệ. Tổng phải bằng 1.

Ở \(q\), hai xác suất \(1/2\) và \(1/2\) đạt yêu cầu. Hai xác suất \(0{,}6\) và \(0{,}6\) không đạt.

#### Chính sách tất định dưới dạng phân phối — `L01-4-04`

\[
\pi(a\mid s)=
\begin{cases}
1,&a=\pi(s),\\
0,&a\ne\pi(s).
\end{cases}
\]

\(\pi(s)\) là hành động mà quy tắc tất định lựa chọn. Hành động đó nhận toàn bộ xác suất, mọi hành động khác nhận xác suất 0.

Ở \(q\), \(\pi_d\) chọn ô 6. Ở \(p\), nó chọn ô 9. Cả hai hàng đều có đúng một ô bằng 1.

#### Giá trị của trạng thái — `L01-4-06`, `L01-4-07`

\[
v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s].
\]

- \(S_t=s\) cho biết điểm bắt đầu của phép đánh giá.
- \(G_t\) là lợi tức từ thời điểm đó.
- Chỉ số \(\pi\) cho biết cách X tiếp tục chọn hành động.
- Kỳ vọng tổng hợp lợi tức của các diễn biến theo xác suất xảy ra.
- \(v_\pi(s)\) là con số dùng để đánh giá trạng thái dưới chính sách đang xét.

Ở \(q\), chính sách chọn đều cho:

\[
\tfrac12\cdot1+\tfrac12\cdot0=\tfrac12.
\]

Hai thừa số đầu của mỗi tích là xác suất đi từng nhánh. Hai thừa số sau là lợi tức tại các nhánh đó. Khi đổi sang \(\pi_w\) hoặc \(\pi_d\), xác suất chuyển thành 1 và 0, nên giá trị bằng 1.

Em kể lại được phép tính này. Điều chưa rõ là trong trường hợp O cũng có nhiều lựa chọn, xác suất của O tham gia vào kỳ vọng ở đâu — **không rút ra được từ trang chiếu** `L01-4-06`, `L01-4-07`.

#### Đầu vào và đầu ra của mô hình — `L01-4-09`, `L01-4-10`

\[
(S_t,A_t)\longrightarrow(S_{t+1},R_{t+1}).
\]

Em đưa vào trạng thái hiện tại và hành động dự định thực hiện. Mô hình dự báo trạng thái tiếp theo cùng phần thưởng nhận được, hoặc xác suất của các kết quả đó.

Em hiểu ý nghĩa ký hiệu nhưng chưa chỉ được đầy đủ bốn thành phần trên một nhánh của hình ở \(p\) — **không rút ra được từ trang chiếu** `L01-4-09`, `L01-4-10`.

---

## 2. Nhận xét tổng thể sau khi đối chiếu nguồn

**Mạch có câu chuyện tốt và một ví dụ chung đủ sức mang cả ba khái niệm. Điểm cần sửa nhất là làm rõ sự khác nhau giữa chọn nước, đánh giá và dự báo.**

Ba khái niệm có thể được ghi nhớ bằng ba câu rất ngắn.

- Chính sách cho biết X sẽ chọn gì.
- Hàm giá trị cho biết X có thể kỳ vọng lợi tức bao nhiêu.
- Mô hình cho biết môi trường có thể trả về gì sau khi X chọn.

Storyboard đã có đủ nguyên liệu để sinh viên tự phân biệt ba câu này. Tuy nhiên, ở đoạn chuyển từ `L01-4-08` sang `L01-4-09`, đối tượng được đánh giá thay đổi mà mặt trang chưa nói rõ. Sang `L01-4-10`, định nghĩa mô hình lại tách khỏi hình vừa chứa ví dụ của nó.

Tôi đã đối chiếu với `ghi-chu.md` mục 4.1–4.3 và kiểm tra lại 12 nhánh trả lời của O ở \(p\). Các kỳ vọng trong `L01-4-07`, `L01-4-09` và `L01-4-12` đều đúng.

### Những điểm nên giữ nguyên

- **`L01-4-01`** có câu mở rất tốt. “Lợi tức biết sau ván; nước phải chọn trước” nêu được nhu cầu của cả mạch bằng một tình huống cụ thể.
- **`L01-4-04`** dùng hai trạng thái để kiểm tra tính tất định. Đây là hình có giá trị sư phạm cao nhất của cụm chính sách.
- **`L01-4-06` → `L01-4-07`** đặt định nghĩa trước phép tính tay, có chú giải công thức và dùng cùng một thế cờ để so sánh ba chính sách.
- **`L01-4-12`** có phản ví dụ định lượng và nêu rõ quy tắc phá hòa. Từ “có thể” trong kết luận là cần thiết.
- **`L01-4-13`** đưa ba khái niệm vào cùng một bảng ứng dụng, tạo điều kiện chuyển sang mạch 5.

Toàn bài đã đạt 72 trang. Các đề xuất dưới đây giữ nguyên 16 trang của mạch và không bổ sung thuật toán.

## 3. Những chỗ cần sửa trước hết

### 3.1. Làm rõ một giá trị ở \(q\) và bốn kỳ vọng ở \(p\)

**Trang:** `L01-4-08`, `L01-4-09`
**Tiêu chí bị trừ:** Mạch dẫn dắt; Hiểu trực quan thuật toán; Liên kết ví dụ–toán.

Đây là bước nhảy quan trọng nhất của mạch.

Ở `L01-4-07`, sinh viên vừa học rằng cố định chính sách thì mỗi trạng thái có một giá trị. Sang `L01-4-09`, cùng một trạng thái \(p\), cùng nhắc đến \(\pi_w\), lại có bốn con số.

Sinh viên dễ hiểu nhầm rằng đó là bốn giá trị của \(p\) dưới cùng một chính sách.

Theo Định nghĩa 01.13 và Ví dụ 01.9 của ghi chú, sự khác biệt nằm ở việc **ấn định nước đầu**, sau đó mới tiếp tục theo chính sách.

**Đề xuất sửa `L01-4-09`.**

Thay câu mở và dòng mô tả chính sách bằng hai câu:

> Ở \(p\), xét riêng từng nước đầu của X.
> O chọn đều. Sau đó X theo \(\pi_w\).

Dòng kết giữ ý cần biết luật và cách chơi của O.

**Hình đề xuất:**

- Bên trái là bàn cờ \(p\), hiện bốn ô trống 1, 4, 6, 9.
- Hàng đầu hiện riêng nước X 4, tiếp theo ba nhánh O 1, O 6, O 9.
- Mỗi nhánh mang xác suất \(1/3\), cuối nhánh mang lợi tức tương ứng 1, 0, 0.
- Đầu hàng ghi “Kỳ vọng sau X 4”, kết quả \(1/3\).
- Ba hàng còn lại hiện dần, cùng cấu trúc và cùng thứ tự cột.
- Dùng một đường phân cách trực quan giữa nước đầu được ấn định và phần diễn biến tiếp tục theo chính sách.

Không cần giới thiệu thêm ký hiệu hàm giá trị hành động. Sinh viên chỉ cần nhận ra điều kiện của phép đánh giá đã thay đổi.

### 3.2. Cho sinh viên nhìn thấy mô hình trả về gì trên chính ván cờ đã học

**Trang:** `L01-4-09`, `L01-4-10`, `L01-4-11`
**Tiêu chí bị trừ:** Trực quan hóa; Liên kết ví dụ–toán; Hiểu trực quan thuật toán.

Hình `L01-4-09` đi thẳng từ nước trả lời của O đến lợi tức cuối ván. Định nghĩa `L01-4-10` lại nói đến trạng thái và phần thưởng kế tiếp.

Đây là hai khoảng thời gian khác nhau. Đặc biệt, ở nhánh X 4, O 1, phần thưởng kế tiếp bằng 0 nhưng lợi tức bằng 1. Nếu không vẽ rõ, sinh viên rất dễ đồng nhất mô hình với hàm giá trị.

**Đề xuất sửa `L01-4-10`.**

Dùng lại đúng diễn biến đã có ở `L01-2-05`.

**Hình đề xuất:**

- Bên trái là bàn cờ \(p\), tô ô 4 sắp được X chọn.
- Mũi tên qua khối “Mô hình”, ghi nhánh O 1 và xác suất \(1/3\).
- Bên phải là bàn cờ \(q\), kèm \(R_1=0\).
- Từ \(q\), một mũi tên nét đứt riêng dẫn tới X 6 thắng, \(G_0=1\).
- Một khung bao quanh đúng đoạn từ \(p\) tới \(q\), chú thích “Một bước”.

Dùng màu phần thưởng và lợi tức theo quy ước chung của deck.

Có thể rút phần chữ xuống:

> **Định nghĩa.** Mô hình (model) dự báo trạng thái và phần thưởng kế tiếp từ trạng thái và hành động.
> Mô hình thuộc tác tử, có thể sai.

Chuyển câu định nghĩa lập kế hoạch sang `L01-4-12`, nơi sinh viên trực tiếp thấy X sử dụng dự báo để chọn nước. Cách bố trí này cũng giúp `L01-4-10` tập trung vào một khái niệm mới.

### 3.3. Cho thấy mô hình sai đã loại bỏ những nhánh nào

**Trang:** `L01-4-12`
**Tiêu chí bị trừ:** Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh.

Bảng hiện tại cho kết quả đúng nhưng cột bốn số 1 xuất hiện gần như hoàn chỉnh. Sinh viên phải tự dựng lại cây hoặc nhớ hình cách đó ba trang.

Nhãn “bỏ sót O 9” giải thích được một phần nguyên nhân. Hình có thể làm rõ toàn bộ phép suy luận mà không cần thêm trang.

**Hình đề xuất:**

Giữ bốn hàng X 1, X 4, X 6, X 9 và hai cột kỳ vọng như hiện tại. Trong cột mô hình sai, hiện thêm nước O được dự báo bằng các nhãn ngắn.

- X 1 → O 4 → X 9 thắng.
- X 4 → O 1 → X 6 thắng.
- X 6 → O 1 → X 4 hoặc X 9 thắng.
- X 9 → O 1 → X 6 thắng.

Ở lần hiện tiếp theo, làm nổi bật hai hàng:

- Hàng X 1 có dự báo 1, thực tế \(2/3\). Vẽ lại nhánh bị bỏ sót O 9 thắng.
- Hàng X 9 có dự báo 1, thực tế 1. Đánh dấu nước tốt nhất trước O thật.

Giữ quy tắc phá hòa trên mặt trang.

Nên sửa câu kết thành:

> Mô hình sai có thể khiến X chọn nước kém hơn.

Câu này chính xác hơn “làm đổi nước tốt nhất”. Nước tốt nhất trước O thật vẫn là ô 9. Điều thay đổi là đánh giá của X và nước được X lựa chọn.

### 3.4. Làm cho câu hỏi nhanh có một đáp án xác định

**Trang:** `L01-4-14`
**Tiêu chí bị trừ:** Hiểu trực quan thuật toán; Mạch dẫn dắt; Cân bằng trực giác–chứng minh.

Câu hỏi hiện tại chỉ nói “bảng xác suất thắng của X”. Có ba thông tin sinh viên vừa được dạy nhưng chưa thấy trong đề:

- Bảng ghi theo trạng thái nào.
- Chính sách nào được dùng để chơi tiếp.
- Các con số là ước lượng từ dữ liệu hay kết quả tính chính xác.

Điều này còn tạo ra sự thiếu nhất quán với `L01-4-08`, nơi phát biểu thiếu chính sách bị loại khỏi ví dụ về giá trị.

Lời giải “B: không dự báo phản hồi” cũng mới loại được A. Chính sách cũng không dự báo phản hồi.

**Đề xuất mặt trang:**

> **Câu hỏi:** Bảng ghi tỉ lệ thắng từ mỗi thế cờ khi X theo \(\pi_w\) là gì?
>
> A. Mô hình.
> B. Ước lượng giá trị.
> C. Chính sách.
>
> **Lời giải:** B. Bảng ước lượng lợi tức kỳ vọng.

Có thể dùng nhấn mạnh trực quan khi hiện đáp án:

- Gạch dưới “tỉ lệ thắng” và nối với B.
- Làm mờ A vì bảng không chứa trạng thái kế tiếp.
- Làm mờ C vì bảng không chứa xác suất chọn nước.

Câu hỏi vẫn kiểm đúng phân biệt ban đầu, đồng thời củng cố điều kiện của hàm giá trị.

## 4. Góp ý theo từng cụm khái niệm

### 4.1. Chính sách

#### `L01-4-01` — Giúp sinh viên tự dựng từng hàng xác suất

**Tiêu chí bị trừ:** Hiểu trực quan thuật toán; Trực quan hóa.

Bảng quy tắc đang gánh hai nhiệm vụ, vừa giới thiệu cách chơi vừa cho kết quả. Tuy nhiên, mô tả \(\pi_w\) và \(\pi_d\) chưa đủ để xử lý trường hợp nhiều nước cùng được ưu tiên.

Ví dụ 01.6 của ghi chú quy định rõ \(\pi_w\) chọn đều giữa các nước thắng, còn \(\pi_d\) phá hòa bằng ô nhỏ nhất.

Đề xuất dùng các mô tả ngắn trong bảng:

- \(\pi_u\) — chọn đều.
- \(\pi_w\) — đều giữa các nước thắng, nếu có.
- \(\pi_d\) — ưu tiên thắng, chặn, rồi ô nhỏ nhất.

Đưa quy ước phá hòa của \(\pi_d\) vào hình `L01-4-04` bằng nhãn “Ưu tiên ô nhỏ”.

Ở `L01-4-01`, nên hiện bàn cờ \(q\) thu gọn cùng bảng. Tô hàng 4–5–6 và đường 7–8–9 bằng hai kiểu nét. Sinh viên sẽ tự thấy vì sao ô 6 thắng còn ô 9 chỉ chặn.

Có thể giản lược sơ đồ vòng tương tác thành phần đang được tô để dành diện tích cho bàn cờ, giữ nguyên kích thước chữ.

#### `L01-4-03` — Phân biệt kiểm tra một hàng và kiểm tra cả chính sách

**Tiêu chí bị trừ:** Hiểu trực quan thuật toán; Mạch dẫn dắt.

Tiêu đề cột “Chính sách?” trong bảng các quy tắc ở \(q\) dễ tạo ấn tượng rằng chỉ cần kiểm tra một trạng thái là đủ xác nhận một chính sách.

Nên đổi thành **“Hợp lệ ở \(q\)?”**.

Cột “Vi phạm” nên ghi nguyên nhân cụ thể:

- “Ô 5 đã có quân”.
- “Tổng bằng 1,2”.
- “Chưa biết ý định O”.

Việc này tạo bước chuyển tự nhiên sang `L01-4-04`, nơi sinh viên kiểm tra trên nhiều trạng thái.

#### `L01-4-04` — Giữ hình lồng nhau, sửa câu kết

**Tiêu chí bị trừ:** Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán.

Câu “\(\pi_w\) chỉ tất định ở \(q\)” có thể bị hiểu là trong toàn bộ trò chơi, \(q\) là trạng thái duy nhất mà \(\pi_w\) chọn chắc chắn.

Đổi thành:

> \(\pi_w\) tất định ở \(q\), nhưng không ở \(p\).

Hình nên hiện theo thứ tự:

1. Hai hàng ở \(q\) giống nhau.
2. Hai hàng ở \(p\) khác nhau.
3. Vị trí của ba chính sách trong hai tập lồng nhau.

Như vậy sinh viên được quan sát bằng chứng trước khi nhận kết luận phân loại.

Cụm này cũng chưa cho thấy ích lợi của chính sách ngẫu nhiên. Có thể giải quyết ở `L01-4-15` bằng cách giải thích trực tiếp thăm dò trong đề bài, tránh tăng mật độ `L01-4-04`.

### 4.2. Hàm giá trị

#### `L01-4-05` — Nêu đúng lý do cần lấy kỳ vọng

**Tiêu chí bị trừ:** Ý đồ của mạch; Mạch dẫn dắt.

Câu “Chính sách cố định thì liệt kê được mọi diễn biến từ \(q\)” thiên về cách tính. Điều sinh viên cần thấy trước tiên là vì sao phải tổng hợp nhiều diễn biến.

Có thể thay bằng:

> Cùng thế cờ \(q\), các chính sách cho xác suất thắng khác nhau.

Cùng lúc, tô ô giá trị trong sơ đồ neo và hiện hai kết quả 1, 0 của ván cờ.

Như vậy `L01-4-05` nêu nhu cầu đánh giá, `L01-4-06` định nghĩa đại lượng, `L01-4-07` mới thực hiện phép tính.

#### `L01-4-06` — Chú giải phép lấy kỳ vọng

**Tiêu chí bị trừ:** Liên kết ví dụ–toán.

Chú giải “(1) theo chính sách” giải thích chỉ số \(\pi\), nhưng chưa giải thích thao tác của \(\mathbb E\).

Có thể sửa ba chú giải thành:

> (1) trung bình theo xác suất · (2) lợi tức · (3) trạng thái đầu

Dòng trực quan giữ ý chính sách, đồng thời làm rõ nguồn xác suất:

> **Trực quan.** Lợi tức kỳ vọng khi X theo \(\pi\), môi trường giữ nguyên luật.

Ngoài ra, thay nhãn “Thế số:” bằng nhãn được phép “Ví dụ.”.

Nên giữ dòng \(v_{\pi_w}(q)=1\), vì đây là trường hợp đơn giản để sinh viên gắn nghĩa cho vế trái trước khi gặp phép tính tổng quát hơn ở trang kế tiếp.

#### `L01-4-07` — Đồng bộ xác suất trên cây và trong phép tính

**Tiêu chí bị trừ:** Trực quan hóa; Liên kết ví dụ–toán.

Hình dự kiến chỉ hiện \(1/2\) trên hai nhánh, nhưng phần công thức có ba chính sách.

Nếu các nhãn \(1/2\) vẫn nằm trên cây khi hiện dòng của \(\pi_w\) và \(\pi_d\), sinh viên sẽ phải tự tách hai bộ xác suất.

Đề xuất giữ một cây và thay nhãn theo từng lần hiện:

- Hiện \(\pi_u\), hai nhánh mang \(1/2,\ 1/2\).
- Hiện \(\pi_w\), hai nhánh chuyển thành \(1,\ 0\), nhánh hòa được làm mờ.
- Hiện \(\pi_d\), giữ nguyên hai nhánh, hiện kết quả bằng 1.

Mỗi lần hiện tô đúng dòng phép tính tương ứng. Các lợi tức 1 và 0 ở lá luôn giữ nguyên.

Đây là cách trực quan nhất để thấy **chính sách thay đổi xác suất của diễn biến**, trong khi kết quả của từng diễn biến cụ thể vẫn giữ nguyên.

#### `L01-4-08` — Làm rõ ví dụ robot và lý do giá trị bằng xác suất thắng

**Tiêu chí bị trừ:** Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh.

Dòng “robot theo \(\pi_r\), ô 1–4: \(0{,}7\) … 1” đưa ra kết quả nhưng thiếu thông tin để hiểu nó.

Theo Ví dụ 01.8 của ghi chú, có thể dùng một hàng hình kết quả gồm bốn ô:

- Ô 1, 2, 3, 4 lần lượt ghi 0,7; 0,8; 0,9; 1.
- Ngay phía dưới có nhãn ngắn “Sang phải rồi hút”.
- Dùng lại nhãn chi phí di chuyển 0,1 của ví dụ trước.

Không cần tính tay thêm cho robot.

Câu kết về xác suất thắng nên có lý do trực quan:

> Thắng được 1, còn lại 0. Kỳ vọng bằng xác suất thắng.

Câu này cũng giúp sinh viên hiểu tại sao các kỳ vọng ở trang kế tiếp có thể được tính bằng cách đếm những nhánh thắng khi O chọn đều.

### 4.3. Mô hình và liên hệ thực tế

#### `L01-4-11` — Phân biệt ba loại đầu ra

**Tiêu chí bị trừ:** Hiểu trực quan thuật toán; Trực quan hóa.

Dòng gộp “\(v_\pi\) hay \(\pi\)” chỉ cho biết cả hai đều không phải mô hình. Đây là cơ hội tốt để sinh viên luyện phân biệt ba đối tượng.

Nên tách thành hai dòng, đưa bảng lên đúng bốn hàng:

- Luật chơi và \(\sigma\) — dự báo phản hồi, cho sẵn.
- Robot ở ô 2 sang phải — tới ô 3 với xác suất 0,9, học được.
- Hàm giá trị — trả về lợi tức kỳ vọng.
- Chính sách — trả về phân phối hành động.

Với robot, có thể dùng hình mũi tên từ ô 2 tới ô 3 ghi 0,9, mũi tên quay lại ô 2 ghi 0,1. Chú thích đây là dự báo vị trí, các thành phần khác theo luật đã biết.

Cần thay nội dung trong bảng để dành chỗ cho hình, giữ trần của trang có hình.

#### `L01-4-13` — Cho sinh viên biết hai hệ thống làm gì với mô hình

**Tiêu chí bị trừ:** Trực quan hóa; Từ lý thuyết đến thuật toán.

Bảng hiện tại có đủ ba cột nhưng một số ô chỉ ghi tên bộ phận. Sinh viên đọc “mạng chính sách”, “mạng giá trị” có thể nhớ tên mà chưa hiểu vai trò.

Nên ưu tiên mô tả chức năng:

- AlphaGo — mạng đề xuất nước, mạng đánh giá thế cờ, luật cờ vây để mô phỏng.
- DQN — chọn lệnh theo mạng, ước lượng lợi tức từng lệnh, học từ tương tác.

Hai dòng phân loại phía dưới nên làm rõ nguồn thông tin:

> Có mô hình (model-based) dùng mô hình để lập kế hoạch.
> Phi mô hình (model-free) học trực tiếp từ tương tác.

Đồng thời, nên giữ cụm “từng lệnh” ở hàng DQN để sinh viên nhận ra đối tượng được đánh giá có thể gắn với hành động. Chưa cần định nghĩa thêm hàm giá trị hành động.

### 4.4. Bài tập cuối mạch

#### `L01-4-15` — Đưa điều kiện thăm dò lên mặt trang

**Tiêu chí bị trừ:** Mạch dẫn dắt; Từ lý thuyết đến thuật toán.

Bài tập đưa vào hành vi thăm dò mà mặt trang trước đó chưa giải thích. Theo mục 4.1 của ghi chú, đây chính là một lý do cần chính sách ngẫu nhiên.

Ngoài ra, câu “học tốt hơn hay kém hơn” dễ khiến sinh viên tìm một kết luận tuyệt đối dù chưa biết ước lượng ban đầu và lịch sử trải nghiệm.

Đề xuất mặt trang:

> X ước lượng xác suất thắng của từng nước. O chơi cố định.
> X tham lam luôn chọn nước có ước lượng cao nhất. X thăm dò đôi khi thử nước khác.
>
> a. Hai cách chơi thu được dữ liệu khác nhau thế nào?
> b. Khi nào X tham lam có thể học kém hơn?

Giữ nguyên chủ đề bài tập 01.14, không đưa lời giải lên trang, không cần công thức hay quy tắc thăm dò định lượng.

Đây cũng là một kết thúc hữu ích cho mạch. Sinh viên nhận ra chính sách quyết định cả hành động lẫn những gì tác tử có cơ hội quan sát để học.

## 5. Kiểm tra trình tự và khung khái niệm

### 5.1. Trình tự của ba cụm

Theo `storyboard-chung.md` mục 1.5–1.6, cả ba cụm đều đã có cấu trúc cơ bản phù hợp với một bài khái niệm.

- **Chính sách, `L01-4-01`–`L01-4-04`:** mở nhu cầu, định nghĩa, ví dụ và phi ví dụ, phân loại. Đúng trình tự.
- **Hàm giá trị, `L01-4-05`–`L01-4-08`:** mở nhu cầu, định nghĩa, ví dụ tính tay, phi ví dụ và tính chất. Đúng trình tự.
- **Mô hình, `L01-4-09`–`L01-4-12`:** mở bằng nhu cầu tính trước, định nghĩa, ví dụ và phi ví dụ, hệ quả của mô hình sai. Đúng trình tự tổng thể.
- **`L01-4-13`–`L01-4-15`:** liên hệ thực tế, câu hỏi, bài tập. Phù hợp với cấu trúc chung.

Có hai điểm trừ riêng về **Mạch dẫn dắt**.

1. **`L01-4-08` → `L01-4-09`.** Chuyển từ đánh giá trạng thái sang đánh giá sau một nước đầu cụ thể trước khi nói rõ điều kiện mới. Cần sửa câu mở như mục 3.1.
2. **`L01-4-14` → `L01-4-15`.** Đặt bài tập so sánh thăm dò với tham lam trước khi sinh viên nhận được mô tả của thăm dò. Cần bổ sung điều kiện ngay trong đề bài.

Không cần đảo `L01-4-06` và `L01-4-07`. Định nghĩa đã có nhu cầu dẫn vào, phép tính ngay sau đó giúp kiểm tra nghĩa của định nghĩa.

### 5.2. Mỗi khái niệm dẫn tới bài toán con nào

**Tiêu chí bị trừ: Từ lý thuyết đến thuật toán.**

Đối chiếu các hệ quả ở `ghi-chu.md` mục 6.4, mạch 4 có thể chuẩn bị rất tốt cho những câu hỏi sau.

- **Chính sách — `L01-4-04`, `L01-4-15`.** Nếu thay đổi xác suất chọn nước, tác tử sẽ thu được kinh nghiệm khác thế nào? Có thể điều chỉnh chính sách để tăng lợi tức kỳ vọng bằng cách nào? Đây là cơ sở của H3 và H5.
- **Hàm giá trị — `L01-4-07`, `L01-4-08`.** Khi không thể liệt kê mọi diễn biến, có thể ước lượng giá trị từ các ván đã chơi thế nào? Khi có quá nhiều trạng thái, làm sao đánh giá cả trạng thái chưa gặp? Đây là cơ sở của H3 và H4.
- **Mô hình cho sẵn — `L01-4-09`, `L01-4-10`.** Khi biết luật và xác suất phản hồi, làm sao lựa chọn hành động tốt bằng phép tính trước? Đây là cơ sở của H2.
- **Mô hình học được — `L01-4-11`, `L01-4-12`.** Làm sao ước lượng phản hồi từ dữ liệu rồi sử dụng dự báo đó để lập kế hoạch? Sai số dự báo ảnh hưởng tới lựa chọn thế nào? Đây là cơ sở của H6.

Trong bốn hướng trên, hướng lập kế hoạch khi biết mô hình đã rõ nhất. Hai hướng còn yếu là học giá trị khi không thể liệt kê và quan hệ giữa chính sách với dữ liệu thu được.

Không cần đặt thêm hộp “Câu hỏi:” hoặc ghi tên bài sau. Chỉ cần sửa câu kết hay chú thích ở những trang hiện có, chẳng hạn:

- `L01-4-07`: “Phép tính cần liệt kê mọi diễn biến.”
- `L01-4-11`: “Dự báo học từ những lần đã thử.”
- `L01-4-13`: “Phi mô hình học trực tiếp từ tương tác.”

Các dòng này nên thay chữ đang lặp, giữ phần trình bày đầy đủ về hệ quả cho mạch 6.

## 6. Lưu ý khi dựng trang

### Mật độ và ký hiệu

**Trang:** `L01-4-01`, `L01-4-03`, `L01-4-08`
**Tiêu chí bị trừ:** Trực quan hóa.

Các trang này có nhiều biểu thức KaTeX nội dòng trong ô bảng. Riêng `L01-4-08` còn có nhiều ký hiệu riêng lẻ ngoài các ô số. Storyboard chưa cung cấp kết quả đo chi tiết ngay trong tệp mạch, nên chưa thể xác nhận tất cả đều đạt trần sau khi dựng.

Nên ưu tiên:

- Viết số thuần trong ô bảng bằng văn bản thông thường khi phù hợp.
- Tránh lặp tên chính sách và trạng thái trong từng ô nếu đã có tiêu đề hàng, cột.
- Ở `L01-4-08`, dùng một hàng kết quả robot và diễn đạt tính chất xác suất thắng bằng lời.
- Kiểm tra lại trần bốn ký hiệu nội dòng và trần âm tiết bằng `deck_lint.py` trên bản dựng.

Các đề xuất hình phía trên là phương án **thay thế** nội dung hiện có, không cộng toàn bộ chú thích mới vào trang cũ.

### Phân bố thời gian

Với 28 phút, tôi đề xuất giữ 16 trang và dành thời gian như sau:

- `L01-4-00`–`L01-4-04`: 7 phút.
- `L01-4-05`–`L01-4-08`: 7 phút.
- `L01-4-09`–`L01-4-12`: 9 phút.
- `L01-4-13`–`L01-4-15`: 5 phút.

Hai nơi nên cho sinh viên thời gian tự quan sát trước khi hiện kết quả là hai bảng chính sách ở `L01-4-04` và cột mô hình sai ở `L01-4-12`.

## 7. Thứ tự ưu tiên chỉnh sửa

Nếu chỉ có thời gian sửa năm chỗ trước khi dựng deck, tôi sẽ chọn theo thứ tự sau.

1. **`L01-4-09`** — nói rõ ấn định nước đầu rồi mới theo chính sách.
2. **`L01-4-10`** — vẽ một phản hồi cụ thể từ \(p\) tới \(q\), phân biệt phần thưởng kế tiếp với lợi tức.
3. **`L01-4-12`** — hiện những nước O mà mô hình sai thực sự dự báo.
4. **`L01-4-14`** — bổ sung điều kiện chính sách và giải thích đúng căn cứ chọn B.
5. **`L01-4-15`** — mô tả hành vi thăm dò ngay trong đề bài.

Năm sửa đổi này trực tiếp giải quyết những chỗ sinh viên chưa tự kể lại được, đồng thời giữ nguyên quy mô và phạm vi kiến thức của Bài 01.

## 8. Câu hỏi cho tác giả

Không có vướng mắc nào cần xin ngoại lệ đối với luật cố định của học phần.

Báo cáo không trừ điểm vì thiếu thuật toán, chứng minh hội tụ, mã giả, trang cài đặt, dòng dẫn trên trang tiêu đề mạch hay ví dụ tính tay thứ hai. Các hạn chế đã nêu đều có thể xử lý trong số trang hiện tại.

## 9. Bảng điểm

Điểm dưới đây dành cho storyboard hiện tại, trước khi áp dụng các đề xuất chỉnh sửa.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. `L01-4-01` nêu rõ nhu cầu chọn trước khi biết lợi tức, nhưng `L01-4-09` còn thiếu lý do chuyển từ một giá trị sang bốn kỳ vọng. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Kể lại được ba khái niệm và phần lớn phi ví dụ, nhưng `L01-4-10`–`L01-4-12` chưa cho theo dõi đầy đủ một dự báo cụ thể và hệ quả của nó. |
| Mạch dẫn dắt | 8 | Mốc 8. Ba cụm đi đúng trình tự khái niệm, còn bước chuyển ở `L01-4-08`–`L01-4-09` và kiến thức thăm dò xuất hiện muộn ở `L01-4-15`. |
| Trực quan hóa | 8 | Mốc 8. Hình lồng nhau và cây diễn biến mang ý chính, nhưng `L01-4-10` thiếu hình phản hồi một bước, `L01-4-12` chưa hiện đường sinh các dự báo sai. |
| Liên kết ví dụ–toán | 8 | Mốc 8. `L01-4-06`–`L01-4-07` nối công thức với phép tính tốt, còn `L01-4-09`–`L01-4-10` chưa gắn đủ trạng thái và phần thưởng kế tiếp với một nhánh cụ thể. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Có bằng chứng trực quan cho tính tất định và phép tính kỳ vọng, nhưng `L01-4-08` và `L01-4-12` còn kết luận chưa hiện đầy đủ lý do. |
| Từ lý thuyết đến thuật toán | 7,5 | Mốc 7–8. `L01-4-09`–`L01-4-12` dẫn rõ tới lập kế hoạch, còn `L01-4-13`–`L01-4-15` cần người giảng nối chính sách, dữ liệu và bài toán học khi thiếu mô hình. |
