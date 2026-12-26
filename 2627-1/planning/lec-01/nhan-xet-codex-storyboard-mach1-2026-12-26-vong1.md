# Nhận xét của Codex: storyboard mạch 1 "Mở đầu", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a05aea1` cộng thay đổi chưa commit; 10 trang (L01-1-01, L01-1-02, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-07, L01-1-08, L01-1-09, L01-1-10).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo đánh giá storyboard Bài 01 — Mạch 1. Mở đầu

**Phạm vi:** `L01-1-01` đến `L01-1-07`, gồm 7 trang, dự kiến 9 phút.

## 1. Kể lại như sinh viên

*Phần này chỉ dựa trên mục “Mặt trang” và mô tả hình dự kiến, chưa dùng nội dung giải thích trong ghi chú bài giảng.*

### 1.1. Ý đồ của phần này

Em phải chọn một nước cờ khi chưa biết kết quả cuối cùng. Việc lựa chọn khó ở chỗ mỗi nước làm thay đổi những lựa chọn sau đó, còn kết quả chỉ xuất hiện khi cả chuỗi kết thúc. Từ thế cờ này, bài học đặt ra câu hỏi cần những thành phần nào để mô tả một bài toán Học tăng cường.

### 1.2. Ý tưởng và cách giải quyết vấn đề

Mạch này chưa giới thiệu phương pháp hay thuật toán. Em có thể kể lại cách phân tích bài toán quyết định tuần tự như sau.

**Bài toán quyết định tuần tự — `L01-1-06`**

- **Định nghĩa.** Phải đưa ra nhiều quyết định liên tiếp, mỗi quyết định ảnh hưởng đến lựa chọn tiếp theo và kết quả được biết sau cả chuỗi.
- **Ví dụ.** Trong ván cờ, X phải chọn nước đi, chờ O đáp lại rồi mới có thể chọn nước tiếp theo.
- **Phi ví dụ và lý do loại trừ.** Không rút ra được từ trang chiếu `L01-1-06`.
- **Tính chất.** Muốn đánh giá một nước đi, phải xem những khả năng xảy ra sau nước đó.

Em hiểu diễn biến trên hình theo thứ tự sau.

1. O đang đe dọa thắng theo đường 7–8–9.
2. X đánh ô 9 để chặn O.
3. Quân X vừa đặt đồng thời tạo hai đường có thể thắng, một đường còn thiếu ô 1 và một đường còn thiếu ô 6.
4. O chỉ chặn được một đường. X có thể hoàn thành đường còn lại.

Em hiểu vì sao ô 9 tốt nếu đã biết luật chơi ba quân thẳng hàng. Tuy nhiên, một số điều vẫn phải tự bổ sung.

| Điều em muốn giải thích | Khả năng kể lại |
|---|---|
| Vì sao ba quân trên một đường là thắng? | Không rút ra được từ trang chiếu `L01-1-06`. |
| Nếu X chọn một trong ba ô khác thì điều gì có thể xảy ra? | Có thể suy luận từ đường 7–8–9 nếu biết luật chơi, nhưng chưa thấy đối chiếu trực tiếp trên `L01-1-06`. |
| Vì sao một bài toán chơi cờ lại dẫn đến nhu cầu học từ tương tác? | Không rút ra được từ trang chiếu `L01-1-06`–`L01-1-07`. |
| Điều gì X tự quyết định và điều gì X phải chờ nhận? | Có thể đoán từ hình, nhưng chưa được phân biệt rõ trên `L01-1-06`. |

**Nhãn trong học có giám sát — `L01-1-02`**

Em biết nhãn là đầu ra đúng. Ví dụ cụ thể về nhãn trong bài toán cờ và một tín hiệu không phải nhãn, cùng lý do phân biệt, **không rút ra được từ trang chiếu `L01-1-02`**.

Các khái niệm tác tử, môi trường, phần thưởng, lợi tức, chính sách, giá trị, mô hình và giả thuyết phần thưởng mới xuất hiện dưới dạng mục tiêu học tập ở `L01-1-03`–`L01-1-05`. Em biết mình sẽ phải làm được những gì với chúng, nhưng chưa thể định nghĩa hay đưa ra ví dụ. Đây là giới hạn phù hợp với chức năng của các trang mục tiêu.

### 1.3. Kể lại các công thức

**Kỳ vọng — `L01-1-02`**

\[
\mathbb E[X]=\sum_x x\,\Pr(X=x).
\]

Em lấy từng giá trị mà biến ngẫu nhiên có thể nhận, nhân với xác suất xuất hiện của giá trị đó rồi cộng lại.

- \(X\) là đại lượng ngẫu nhiên đang xét.
- \(x\) là một giá trị có thể xảy ra.
- \(\Pr(X=x)\) cho biết khả năng xảy ra giá trị ấy.
- Kết quả là trung bình có tính đến khả năng xảy ra của từng giá trị.

**Kỳ vọng có điều kiện — `L01-1-02`**

\[
\mathbb E[X\mid Y=y]
=\sum_x x\,\Pr(X=x\mid Y=y).
\]

Em vẫn lấy trung bình như trên, nhưng chỉ xét những trường hợp đã biết \(Y\) nhận giá trị \(y\). Xác suất dùng để nhân với từng giá trị cũng thay đổi theo điều kiện ấy.

**Quy ước thời gian — `L01-1-02`**

Em thực hiện hành động ở thời điểm \(t\), sau đó nhận phản hồi mang chỉ số \(t+1\). Chẳng hạn, hành động đầu tiên ở thời điểm 0 nhận phản hồi mang chỉ số 1.

**Những điều em chưa kể lại được**

- Đại lượng nào trong ván cờ sẽ đóng vai trò \(X\), điều kiện nào đóng vai trò \(Y=y\) và kết quả kỳ vọng dùng để làm gì — **không rút ra được từ trang chiếu `L01-1-02`–`L01-1-06`**.
- Trong một bước quyết định của X, nước đi của O nằm ở đâu — **không rút ra được từ trang chiếu `L01-1-02`–`L01-1-06`**.

---

## 2. Nhận xét tổng thể

**Điểm mạnh nhất của mạch là chọn được một thế cờ mà sinh viên có thể tự suy luận bằng mắt.** Nước 9 vừa ngăn đối thủ thắng vừa tạo hai cơ hội thắng cho X. Hình hiện dần phù hợp với việc để sinh viên phát hiện quan hệ nhân quả.

Điểm yếu nhất nằm ở khoảng cách giữa hai điều sinh viên có thể nghĩ sau khi xem hình:

> “Em hiểu vì sao nên đánh ô 9.”

và điều bài giảng cần sinh viên nhận ra:

> “Em cần mô tả những gì mình điều khiển được, những gì đối thủ quyết định và kết quả mình nhận được sau đó.”

Hiện tại, `L01-1-06` làm khá tốt việc đầu tiên. Việc thứ hai còn phụ thuộc nhiều vào lời giảng.

Đối chiếu với `ghi-chu.md` §1.1–1.2 và bản đồ mạch trong `storyboard-chung.md`, đây cũng chính là chỗ đầu ra dự kiến của mạch 1 chưa xuất hiện đầy đủ trên mặt trang.

Bài đã đạt trần 72 trang. Các đề xuất dưới đây giữ nguyên 7 trang mở đầu, hai trang mục tiêu và một ví dụ chung.

## 3. Những chỗ cần sửa trước hết

### 3.1. `L01-1-06` — Cho sinh viên thấy vì sao phải xét cả nước đáp của O

**Tiêu chí bị trừ:** Ý đồ của mạch; Hiểu trực quan thuật toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán.

Hình hiện tại giải thích nước 9, nhưng chưa khai thác sự khác biệt giữa nước 9 và ba nước còn lại. Trong khi đó, chính sự khác biệt này giúp sinh viên nhận ra vai trò của môi trường.

Câu kết hiện tại:

> Sau ô 9, X thắng ở lượt sau nếu đánh nước thắng.

Cụm “thắng nếu đánh nước thắng” gần như lặp lại kết luận. Sinh viên cần biết **nước thắng nào còn lại sau mỗi cách chặn của O**.

Ngoài ra, từ “lượt” dễ lẫn với thuật ngữ “lượt” dùng cho toàn bộ episode trong bài. Nên dùng “nước tiếp theo của X” hoặc “phiên X tiếp theo”.

#### Đề xuất hình thay thế

Giữ nguyên bàn cờ \(p\), kích thước dự kiến và ba lớp hiện dần.

- **Nền.** X ở ô 3, 5; O ở ô 2, 7, 8. Bốn ô trống ghi rõ 1, 4, 6, 9. Đặt nhãn ngắn “Đến phiên X” và “Ba quân thẳng hàng thắng”.
- **Lớp đầu.** Tô đường 7–8–9 bằng nét đứt, đặt quân O mờ vào ô 9 để thể hiện nguy cơ. Nhãn “O có thể thắng”. Chưa đặt quân X.
- **Lớp tiếp.** Thay quân O mờ bằng X ở ô 9. Xóa đường đe dọa cũ, vẽ hai đường 1–5–9 và 3–6–9. Khoanh hai ô còn thiếu bằng nét rỗng.
- **Lớp cuối.** Minh họa O chặn ô 1, X đi ô 6 và hoàn thành cột 3–6–9. Dùng một hình thu nhỏ bên cạnh cho trường hợp O chặn ô 6, X đi ô 1. Nếu O đi ô 4, cả hai cơ hội vẫn còn, có thể thể hiện bằng cách giữ hai vòng tròn rỗng trên hình nền.

Dùng hình dạng đường và quân cờ để phân biệt nguy cơ, nước đã đi và nước có thể đi. Tránh chỉ dựa vào màu sắc.

Đây là hai diễn biến của cùng một thế cờ, không phát sinh ví dụ tính tay thứ hai.

#### Đề xuất mặt trang

Giữ tiêu đề hiện tại. Có thể sử dụng phần chữ sau bên cạnh hình:

> - X phải chọn nhiều lần.
> - Mỗi nước đổi lựa chọn sau.
> - Cuối ván mới biết kết quả.
>
> X đi 9. O chỉ chặn được một đường.

Khoảng 26 âm tiết ngoài các nhãn hình ngắn, phù hợp trần 30 của trang có hình.

Khi dựng, đồng bộ từng dòng với lớp hình tương ứng. Dòng kết chỉ xuất hiện sau khi sinh viên đã nhìn thấy cả hai đường đe dọa.

**Lợi ích:** sinh viên có thể tự giải thích kết luận bằng lập luận hai trường hợp. Hình cũng cho thấy nước đi của X và phản hồi của O có vai trò khác nhau.

### 3.2. `L01-1-06` — Bổ sung một phi ví dụ ngay trên bàn cờ chung

**Tiêu chí bị trừ:** Hiểu trực quan thuật toán.

Ba đặc điểm của bài toán quyết định tuần tự đã có, nhưng sinh viên chưa được thử nhận diện trường hợp vi phạm một đặc điểm.

Một phi ví dụ đơn giản là nhiệm vụ đếm số ô trống trên bàn \(p\). Cùng một đầu vào, nhưng nhiệm vụ này không cần chọn hành động làm thay đổi tình huống tiếp theo.

Có thể dùng một trạng thái hiện dần ngắn của chính hình nền, trước khi tô đe dọa:

- Khoanh đồng thời bốn ô 1, 4, 6, 9.
- Hiện nhãn “Đếm bốn ô trống”.
- Bên cạnh hiện nhãn “Không cần chọn nước”.
- Khi chuyển sang phân tích nước đi, bỏ hai nhãn và các vòng khoanh.

Hai nhãn đều không quá 5 âm tiết. Không cần thêm một đoạn văn hoặc một trang định nghĩa riêng.

Sinh viên nhờ đó có thể tự phát biểu sự phân biệt:

> Cùng nhìn một bàn cờ, đếm ô trống chỉ cần đọc trạng thái hiện tại. Chơi tiếp đòi hỏi lựa chọn làm thay đổi những gì xảy ra sau đó.

### 3.3. `L01-1-02` — Cho hai công thức kỳ vọng một công dụng nhìn thấy được

**Tiêu chí bị trừ:** Liên kết ví dụ–toán; Trực quan hóa; Từ lý thuyết đến thuật toán.

Hai công thức đúng về toán học và thuộc kiến thức tiên quyết. Tuy nhiên, sinh viên mới học rất dễ xem chúng như hai công thức phải nhớ thêm.

Có ba khó khăn cụ thể:

- Hai biểu thức dài đặt cùng một dòng khiến phần khác biệt quan trọng nhất là điều kiện bị chìm.
- Chữ \(X\) vừa là biến ngẫu nhiên của công thức vừa sắp là tên người chơi.
- Sinh viên chưa biết tại sao bài học về quyết định cần đến kỳ vọng có điều kiện.

#### Đề xuất bố cục

Tách thành hai dòng công thức hiển thị, căn thẳng dấu bằng và vị trí của xác suất.

\[
\mathbb E[X]
=\sum_x x\,\Pr(X=x)
\]

\[
\mathbb E[X\mid Y=y]
=\sum_x x\,\Pr(X=x\mid Y=y)
\]

Đặt dấu gạch dưới hoặc khung mảnh ở hai vị trí xuất hiện điều kiện \(Y=y\). Khi hiện công thức thứ hai, giữ nguyên phần chung và chỉ nhấn mạnh phần thay đổi.

Có thể viết lại phần chữ như sau:

> **Nhắc lại:** Kỳ vọng là trung bình theo xác suất.
> Khi biết \(Y=y\), dùng xác suất có điều kiện.
> Nhãn của học có giám sát là đầu ra đúng.
> **Ký hiệu:** Hành động tại \(t\), phản hồi tại \(t+1\).

Phần chữ khoảng 38 âm tiết, ba ký hiệu nội dòng và hai công thức hiển thị. Có thể ghi \(t=0,1,\ldots\) thay cho \(t\) ở dòng cuối để giữ đầy đủ quy ước mà không đổi số ký hiệu nội dòng.

#### Nối lại với ví dụ

Ở `L01-1-06`, nên để sinh viên thấy cùng một nước X có thể dẫn đến các diễn biến khác nhau tùy O. Đây là cơ sở trực quan để sau này hiểu vì sao phải lấy trung bình theo xác suất.

Đến `L01-4-06`–`L01-4-07`, dùng lại đúng cách đánh dấu điều kiện ở `L01-1-02` khi chuyển từ kỳ vọng tổng quát sang kỳ vọng của lợi tức tại một trạng thái.

Không cần đưa phép tính xác suất thắng của bốn nước vào mạch mở đầu. Phép tính đó đã có vị trí thích hợp trong mạch 4.

### 3.4. `L01-1-05`–`L01-1-07` — Làm rõ đường đi từ ván cờ đến các bài toán con

**Tiêu chí bị trừ:** Mạch dẫn dắt; Trực quan hóa; Từ lý thuyết đến thuật toán.

Trình tự bìa → tiên quyết → mục tiêu → nội dung → bài toán → vấn đề trung tâm đúng khung mở đầu. Không có lý do đảo thứ tự các trang này.

Điểm chuyển còn yếu nằm ở nội dung của sơ đồ và những gì sinh viên mang theo từ ví dụ. Sáu khối ở `L01-1-05` cho biết bài có những phần nào, nhưng chưa cho thấy nhu cầu nào sinh ra từng phần.

#### Đề xuất hình cho `L01-1-05`

Giữ sáu khối, tên mạch, thứ tự và liên kết điều hướng. Bổ sung một dòng ngắn dưới mỗi tên mạch.

| Khối | Dòng bổ sung đề xuất | Nhu cầu mà sinh viên nhận ra |
|---|---|---|
| 2. Tác tử, môi trường và tín hiệu học | Ai chọn, ai phản hồi | Tách phần điều khiển được khỏi phần phải quan sát. |
| 3. Phần thưởng và lợi tức | Đánh giá cả lượt | Kết quả cuối ván liên quan đến các nước trước. |
| 4. Chính sách, hàm giá trị và mô hình | Chọn, đánh giá, dự báo | Phải quyết định khi chưa biết kết quả. |
| 5. Ứng dụng của Học tăng cường | Nhận diện trong thực tế | Dùng cùng khung để mô tả hệ thống khác. |
| 6. Giả thuyết phần thưởng và các phần của học phần | Biểu diễn mục tiêu | Kiểm tra liệu phần thưởng có diễn đạt đúng điều cần đạt. |
| 7. Tổng kết | Điều kiện áp dụng | Ghép các thành phần thành câu trả lời chung. |

Các dòng bổ sung đều ngắn, có thể đặt như chú thích hình. Không đưa cột giải thích cuối cùng lên trang chiếu.

Nên nối các khối theo chiều đọc bằng đường liên tục, tránh bố trí sáu ô giống sáu lựa chọn độc lập.

#### Giữ nguyên `L01-1-07`

Câu hỏi trung tâm hiện tại phù hợp với toàn bộ Bài 01.

> **Câu hỏi:** Bài toán của Học tăng cường được mô tả bằng những thành phần nào?

Giữ một hộp câu hỏi và bàn cờ bên cạnh theo NT11. Hình bàn cờ quay về trạng thái ban đầu với bốn ô trống sẽ tạo cảm giác quay lại vấn đề xuất phát.

Phần cần làm rõ nằm ở `L01-1-06`. Khi sinh viên vừa thấy X chọn nước nhưng không lựa chọn được phản ứng của O, câu mở đầu của `L01-2-01` sẽ có lý do xuất hiện tự nhiên.

---

## 4. Góp ý cho các trang mục tiêu

### `L01-1-03` — Phân biệt tính hợp lệ của chính sách và trường hợp tất định

**Tiêu chí bị trừ:** Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán.

Dòng hiện tại:

> Kiểm một quy tắc có là chính sách, tất định không.

Sinh viên có thể hiểu rằng một quy tắc phải tất định mới là chính sách hợp lệ. Cách đặt hai yêu cầu cạnh nhau cũng chưa thể hiện quan hệ trường hợp con đã chốt trong GC-RL-22.

Đề xuất:

> Kiểm chính sách, viết dạng phân phối khi tất định.

Dòng này giữ được hai thao tác của mục tiêu 4 trong `ghi-chu.md`, đồng thời chuẩn bị cho việc biểu diễn chính sách tất định dưới dạng phân phối ở `L01-4-04`.

Dòng về giá trị cũng nên chỉ rõ đối tượng được đánh giá.

- Hiện tại: “Tính giá trị bằng liệt kê diễn biến.”
- Đề xuất: “Tính giá trị trạng thái bằng liệt kê diễn biến.”

Hai thay đổi vẫn giữ trang trong giới hạn 5 mục tiêu và 60 âm tiết.

### `L01-1-04` — Tránh biến một khả năng thành hệ quả tất yếu

**Tiêu chí bị trừ:** Hiểu trực quan thuật toán; Cân bằng trực giác–chứng minh.

Dòng hiện tại:

> Giải thích vì sao mô hình sai dẫn tới nước sai.

Câu này có thể khiến sinh viên hiểu rằng mọi mô hình sai đều dẫn tới lựa chọn sai.

Đối chiếu `ghi-chu.md`, Ví dụ 01.10 và Bài tập 01.8, cùng một mô hình sai vẫn có thể chọn đúng ô 9 nếu thay quy tắc phá hòa. Đây là một điều kiện có ý nghĩa khái niệm.

Đề xuất:

> Giải thích vì sao mô hình sai có thể gây chọn sai.

Ngoài ra, hai mục tiêu cuối đang khá trừu tượng đối với sinh viên lần đầu tiếp xúc với học phần.

| Mục tiêu | Đề xuất câu trên mặt trang |
|---|---|
| M8 | Phát biểu giả thuyết phần thưởng, phân biệt hai dạng thất bại. |
| M9 | Nối từng hệ quả với một bài toán của học phần. |

M9 được sửa để sinh viên thấy mỗi phần của học phần giải quyết một nhu cầu cụ thể. Việc chỉ ra từng hệ quả thuộc phần nào vẫn được bảo toàn về ý nghĩa.

### `L01-1-03`–`L01-1-04` — Giúp sinh viên đọc được cấu trúc của chín mục tiêu

**Tiêu chí bị trừ:** Trực quan hóa.

Chín mục tiêu đều bắt đầu bằng động từ có thể kiểm tra được. Đây là ưu điểm nên giữ.

Tuy nhiên, hai trang danh sách liên tiếp dễ tạo cảm giác chín yêu cầu có trọng số và chức năng giống nhau.

Đề xuất giữ danh sách đánh số liên tục, dùng khoảng trắng và đường kẻ mảnh để nhóm:

- `L01-1-03`: mục 1–2 về tương tác, mục 3 về kết quả, mục 4–5 về lựa chọn và đánh giá.
- `L01-1-04`: mục 6 về dự báo, mục 7 về vận dụng, mục 8–9 về giả thuyết và cấu trúc học phần.

Không cần thêm tiêu đề nhóm hoặc nhãn mới. Cách phân nhóm này cũng tạo sự tương ứng với sơ đồ ở `L01-1-05`.

---

## 5. Kiểm tra khung trình bày khái niệm

Trong phạm vi mạch mở đầu, khái niệm thực sự được triển khai là **bài toán quyết định tuần tự**. Tám khái niệm cốt lõi của Học tăng cường được dành cho các mạch 2–4 theo storyboard chung.

| Thành phần của khung | Hiện trạng tại `L01-1-06` | Đánh giá |
|---|---|---|
| Định nghĩa | Ba đặc điểm của bài toán | Đủ ý chính, có thể gắn chặt hơn với hình. |
| Ví dụ | Thế cờ \(p\), nước 9 | Tốt, có khả năng tự khám phá. |
| Phi ví dụ | Chưa có | Nên bổ sung nhiệm vụ đếm ô trống trên chính bàn \(p\). |
| Tính chất | Nước hiện tại ảnh hưởng lựa chọn sau, kết quả đến cuối chuỗi | Có, nhưng cần thể hiện rõ vai trò của O. |
| Phân loại, phân biệt | Chưa có ranh giới giữa nhận diện tĩnh và quyết định tuần tự | Có thể thể hiện cùng phi ví dụ, không cần tạo thêm hệ phân loại. |
| Câu hỏi | `L01-1-07` đặt câu hỏi trung tâm | Đúng vị trí và đúng phạm vi. |

Không cần triển khai thêm vòng thuật toán, trang cài đặt, chứng minh hội tụ hoặc bài tập thuật toán trong mạch này.

---

## 6. Kiểm tra trình tự dẫn dắt

| Chuyển trang | Nhận xét |
|---|---|
| `L01-1-01` → `L01-1-02` | Đúng khung. Bìa không cần dòng luận điểm. |
| `L01-1-02` → `L01-1-03` | Đúng thứ tự, nhưng chưa thấy công dụng của kỳ vọng trong các mục tiêu. |
| `L01-1-03` → `L01-1-04` | Hợp lý. Đánh số tiếp từ 6 giúp nhận ra đây là cùng một danh sách. |
| `L01-1-04` → `L01-1-05` | Đúng chức năng. Nên làm rõ sự tương ứng giữa nhóm mục tiêu và mạch. |
| `L01-1-05` → `L01-1-06` | Chuyển từ bản đồ nội dung sang bài toán cụ thể còn hơi đột ngột. |
| `L01-1-06` → `L01-1-07` | Khoảng chuyển cần sửa nhất. Vừa giải xong một thế cờ nhưng chưa thấy rõ vì sao cần mô tả bài toán học. |
| `L01-1-07` → `L01-2-01` | Hợp lý nếu trang thế cờ trước đó đã cho thấy X không quyết định được nước đáp của O. |

**Không phát hiện trang đặt sai thứ tự bắt buộc trong mạch 1.** Điểm trừ của tiêu chí Mạch dẫn dắt đến từ các chỗ chuyển chưa đủ lý do, đặc biệt là chuyển từ ví dụ sang vấn đề trung tâm.

Việc ứng dụng có nguồn được triển khai ở các mạch sau phù hợp với cách tổ chức Bài 01 trong storyboard chung. Không tính đây là thiếu một bước của mạch mở đầu.

## 7. Phân bổ thời gian đề xuất

Giữ tổng thời lượng 9 phút. Nên dành phần lớn thời gian cho việc sinh viên tự đọc và dự đoán trên bàn cờ.

| Trang | Thời gian | Hoạt động chính |
|---|---:|---|
| `L01-1-01` | 15 giây | Giới thiệu bài. |
| `L01-1-02` | 1 phút 30 giây | Phân biệt hai kỳ vọng và nhắc quy ước thời gian. |
| `L01-1-03` | 45 giây | Nhận diện nhóm mục tiêu đầu. |
| `L01-1-04` | 45 giây | Nhận diện nhóm mục tiêu tiếp theo. |
| `L01-1-05` | 45 giây | Đọc bản đồ nội dung. |
| `L01-1-06` | 4 phút | Nhận diện bài toán, đối chiếu phi ví dụ, dự đoán và kiểm tra nước đi. |
| `L01-1-07` | 1 phút | Chuyển từ ván cờ sang câu hỏi trung tâm. |
| **Tổng** | **9 phút** | |

Ở `L01-1-06`, nên dừng ngắn trước mỗi lớp hình để sinh viên tự tìm ô cần chặn và hai đường thắng. Tác dụng của hình hiện dần sẽ giảm đáng kể nếu các lớp được mở liên tiếp mà không có thời gian suy luận.

## 8. Thứ tự ưu tiên chỉnh sửa

1. **`L01-1-06`** — Làm rõ luật thắng, nguy cơ khi bỏ ô 9, hai nước đáp của O và nước thắng tương ứng của X.
2. **`L01-1-06`–`L01-1-07`** — Làm nổi bật ranh giới giữa nước X chọn và phản ứng X phải chờ nhận.
3. **`L01-1-02`** — Tách hai kỳ vọng, nhấn điều kiện và chuẩn bị liên kết với phép đánh giá trạng thái.
4. **`L01-1-03`–`L01-1-04`** — Sửa cách diễn đạt về chính sách tất định và khả năng mô hình sai dẫn đến lựa chọn sai.
5. **`L01-1-05`** — Bổ sung công dụng của từng nhóm khái niệm vào sơ đồ nội dung.

Các đề xuất trên không làm tăng số trang. Số âm tiết của các câu thay thế được ước tính theo quy tắc đã cung cấp, chưa được kiểm tra bằng `deck_lint.py` trên deck đã dựng. Đánh giá hình dựa trên mô tả storyboard, chưa thể kiểm tra độ đọc được của SVG thực tế.

## 9. Câu hỏi cho tác giả

Không có điểm trừ nào bắt buộc phải sửa bằng cách phá vỡ luật cố định của học phần.

Không trừ điểm vì bìa thiếu luận điểm, mạch mở đầu không có trang tiêu đề riêng, trang vấn đề trung tâm chưa đưa câu trả lời hoặc bài không có thuật toán.

## 10. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8. Sinh viên thấy khó khăn của quyết định tuần tự nhưng phải tự bổ sung lý do cần học từ tương tác ở `L01-1-06`–`L01-1-07`. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Kể được bài toán và lập luận chọn ô 9, còn thiếu phi ví dụ và một số điều kiện để tự giải thích hình ở `L01-1-06`. |
| Mạch dẫn dắt | 8 | Mốc 8. Trình tự đúng khung, nhưng chuyển từ giải thế cờ sang nhu cầu mô tả bài toán Học tăng cường ở `L01-1-06`–`L01-1-07` còn thiếu lý do. |
| Trực quan hóa | 8 | Mốc 8. Hình hiện dần ở `L01-1-06` mang ý chính, trong khi so sánh hai kỳ vọng và quan hệ giữa các mạch ở `L01-1-02`, `L01-1-05` còn thiên về chữ. |
| Liên kết ví dụ–toán | 7 | Mốc 7. Hai công thức tại `L01-1-02` đúng nhưng chưa nối được đại lượng, điều kiện và công dụng của kết quả với ví dụ tại `L01-1-06`. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Hai đường đe dọa cung cấp trực giác và ý tưởng chứng minh tốt, nhưng `L01-1-06` chưa hiện rõ diễn biến sau từng cách chặn, còn `L01-1-04` diễn đạt hệ quả của mô hình sai quá mạnh. |
| Từ lý thuyết đến thuật toán | 7 | Mốc 7. Các bài toán con đã xuất hiện trong mục tiêu và sơ đồ `L01-1-03`–`L01-1-05`, nhưng sinh viên vẫn cần người giảng nối từng nhu cầu từ thế cờ với chúng. |
