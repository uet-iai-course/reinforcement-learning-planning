# Nhận xét của Codex: storyboard mạch 2 "Tác tử, môi trường và tín hiệu học", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 15 trang (L01-2-01, L01-2-00, L01-2-05, L01-2-02, L01-2-04, L01-2-03, L01-3-04, L01-2-06, L01-2-07, L01-2-08, L01-2-09, L01-2-10, L01-2-11, L01-2-12, L01-2-13).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Tác tử, môi trường và tín hiệu học", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-2-05). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Bài 01 – Mạch 2. Tác tử, môi trường và tín hiệu học

## 1. Kể lại như sinh viên

*Phần này chỉ dựa vào mục “Mặt trang” và các hình dự kiến, kể cả những ký hiệu thực sự xuất hiện trong hình SVG.*

### 1.1. Ý đồ của phần này

Khi chơi Tic-tac-toe, em quyết định được nước đi của X, còn đối thủ sẽ trả lời thế nào thì em chỉ biết sau khi đi. Em cần phân biệt phần mình điều khiển được với phần tạo ra phản hồi, rồi xem phản hồi ấy cho biết điều gì về cách mình chơi. Mạch đi từ việc xác định ai quyết định, qua một ván cờ cụ thể, tới sự khác nhau giữa nhận phần thưởng và được chỉ cho nước đúng.

### 1.2. Các khái niệm và cách chúng hoạt động

Mạch này không có thuật toán. Hoạt động gần nhất với một quy trình là phân tích vòng tương tác của một ván cờ.

#### Tác tử — `L01-2-01` đến `L01-2-03`

- **Định nghĩa.** Tác tử là bộ phận nhận quan sát rồi chọn hành động.
- **Ví dụ.** Người chơi X chọn ô trống. Chương trình điều khiển robot cũng là tác tử.
- **Phi ví dụ.** Người chơi O nằm ngoài quyền điều khiển của X. Bánh xe và cảm biến cũng nằm ngoài chương trình robot.
- **Tính chất.** Ranh giới tác tử có thể nằm ngay bên trong thân robot.

Em hiểu vì sao O thuộc môi trường của X mặc dù O cũng ra quyết định. Tuy nhiên, chương trình robot điều khiển bánh xe theo nghĩa nào mà bánh xe vẫn thuộc môi trường thì **không rút ra được từ trang chiếu** `L01-2-03`.

#### Môi trường và vòng tương tác — `L01-2-04`, `L01-2-05`, `L01-2-07`

Môi trường gồm phần nằm ngoài tác tử, nhận hành động và trả phản hồi theo luật.

Em có thể kể lại ván cờ theo trình tự sau, không cần công thức.

1. X nhìn thấy thế cờ ban đầu và chọn ô 4.
2. O đánh ô 1. X nhận phần thưởng bằng không và nhìn thấy thế cờ mới.
3. X chọn ô 6, hoàn thành hàng ngang 4–5–6.
4. X nhận phần thưởng bằng một và ván kết thúc.

Ván có ba nước cờ nhưng chỉ có hai lần X ra quyết định. Nước của O nằm trong phản hồi của môi trường.

- **Ví dụ.** Bàn cờ và đối thủ tạo nên môi trường của X. Dãy bốn ô là môi trường của robot.
- **Phi ví dụ.** Sổ ghi của X thuộc tác tử.
- **Phân loại.** Môi trường cờ có luật ngẫu nhiên và quan sát đầy đủ. Môi trường robot có luật tất định và quan sát một phần.

Vì sao sổ ghi thuộc tác tử, luật cờ ngẫu nhiên ở khâu nào và ký hiệu \(\sigma\) biểu thị điều gì thì **không rút ra được từ trang chiếu** `L01-2-07`.

#### Trạng thái và quan sát — `L01-2-06`, `L01-2-07`

Trạng thái là cấu hình mà luật môi trường sử dụng. Quan sát là thông tin tác tử nhận được.

X thấy toàn bộ bàn cờ. Robot chỉ thấy ô đang đứng sạch hay bẩn. Khi đứng ở ba ô đầu, robot đều thấy sạch, dù khoảng cách tới rác lần lượt là ba, hai và một bước.

Vì thế, thông tin “sạch” là một quan sát nhưng chưa đủ để xác định trạng thái. Em cũng hiểu rằng một môi trường có luật tất định vẫn có thể chỉ cho tác tử quan sát một phần.

Vì sao trạng thái robot phải chứa cả số bước đã đi, và việc thiếu thông tin vị trí hạn chế cách robot ra quyết định thế nào thì **không rút ra được từ trang chiếu** `L01-2-06`.

#### Tín hiệu học — `L01-2-08` đến `L01-2-10`

Tín hiệu học là thông tin người học nhận về đầu ra hoặc hành động của mình.

- **Học có giám sát.** Mỗi mẫu có nhãn đúng. Chẳng hạn, người dạy cho biết ở thế cờ ban đầu nên đánh ô 9.
- **Học không giám sát.** Dữ liệu không có nhãn. Ví dụ là chia nhóm các ảnh ô sàn trong bài tập.
- **Học tăng cường.** Tác tử chọn hành động và nhận phần thưởng đánh giá hành động đã chọn.

Phần thưởng bằng không vẫn là tín hiệu học. Câu “ô 9 đúng” là nhãn vì nó chỉ ra đáp án. Ván của kiện tướng không phải phần thưởng dành cho X vì X không thực hiện những nước đó.

Em hiểu tại sao X phải thử những hành động khác khi chỉ có phản hồi từ hành động đã chọn. Em cũng hiểu rằng nếu X luôn đánh ô 1 thì có những thế cờ X sẽ không gặp.

Tuy nhiên, còn ba điều **không rút ra được từ trang chiếu**:

- `L01-2-08`, `L01-2-09` — Ván bắt đầu bằng nước 1 đã kết thúc thế nào, để thấy cùng một phần thưởng đầu tiên có thể đi cùng hai kết quả trái ngược.
- `L01-2-09` — Ván kiện tướng thuộc loại tín hiệu nào nếu dùng để dạy X bắt chước.
- `L01-2-10` — X có thể dùng cách nào để đánh giá đóng góp của nước 4 khi phần thưởng thắng chỉ xuất hiện sau nước 6. Em thấy hiện tượng trễ, nhưng chưa thấy rõ bài toán mà nó đặt ra.

#### Liên hệ thực tế — `L01-2-11` đến `L01-2-13`

Em nhận ra mô hình ngôn ngữ, chương trình backgammon và chương trình cờ vây đều có thể là tác tử. AlphaGo còn có thể học lần lượt từ nhãn và phần thưởng.

Em chọn C ở câu hỏi về robot vì chương trình không quyết định luật môi trường. Với bài tập cuối, em phân loại được ba tình huống đầu. Riêng việc sinh viên chỉ biết điểm tổng kết cuối kỳ có đủ để kết luận là học tăng cường hay không thì **không rút ra được từ trang chiếu** `L01-2-13`, vì đề chưa nói sinh viên đã lựa chọn hành động gì.

### 1.3. Các công thức và ký hiệu chính

#### Dãy tương tác — `L01-2-02`, `L01-2-04`, `L01-2-05`

\[
O_0,\ A_0,\ R_1,\ O_1,\ A_1,\ R_2,\ldots
\]

Em đọc dãy này như một bản ghi theo thời gian.

- \(O_t\) là thông tin X thấy trước khi chọn nước.
- \(A_t\) là nước X chọn dựa trên thông tin đó.
- \(R_{t+1}\) là phần thưởng nhận sau khi thực hiện nước vừa chọn.
- \(O_{t+1}\) là thông tin mới dùng cho lần quyết định tiếp theo.

Ghép hai hàng của bảng ở `L01-2-05`, em viết được:

\[
(O_0,A_0,R_1,O_1,A_1,R_2)=(p,4,0,q,6,1).
\]

\(p\) là thế cờ ban đầu, \(q\) là thế cờ sau khi X đánh ô 4 và O trả lời ô 1. \(T=2\) vì X đã ra quyết định hai lần trước khi ván kết thúc.

Em tự ghép được dãy này, dù trên trang chưa có dòng thay số hoàn chỉnh.

#### Trạng thái robot — `L01-2-06`

\[
S_t=(\text{vị trí},\text{rác ô 4},\text{bước}).
\]

Vị trí cho biết robot đang ở đâu. Thành phần thứ hai cho biết tình trạng rác tại ô 4. Thành phần cuối là số bước đã đi.

Tác dụng của thành phần cuối đối với luật môi trường **không rút ra được từ trang chiếu** `L01-2-06`.

#### Các ký hiệu đã xuất hiện trong hình nền — `L01-2-01`, `L01-2-04`

Hình nền thực tế còn chứa:

\[
\pi(a\mid s),\qquad v_\pi(s),\qquad G_0=R_1+\cdots+R_T.
\]

Em nhìn thấy tên chính sách, giá trị, mô hình và lợi tức. Em đoán được lợi tức là tổng các phần thưởng. Ý nghĩa từng đối số của chính sách, giá trị, mối quan hệ giữa chúng và việc sử dụng tổng phần thưởng để quyết định thì **không rút ra được từ trang chiếu** `L01-2-01`, `L01-2-04`.

---

## 2. Đánh giá chung

**Điểm mạnh nhất của mạch là ván X 4, O 1, X 6.** Đây là một ví dụ đủ nhỏ để sinh viên tự kiểm tra từng quyết định, đồng thời làm rõ được ba phân biệt quan trọng:

- Một nước của đối thủ khác một hành động của tác tử.
- Một bước tương tác có thể chứa nhiều nước cờ.
- Phần thưởng của một bước có thể chưa phản ánh kết quả cuối ván.

Storyboard khai thác tốt hai phân biệt đầu. Phân biệt thứ ba còn thiếu một đối chiếu ngắn để sinh viên tự phát hiện vấn đề.

Điểm mạnh thứ hai là hình robot ở `L01-2-06`. Ba ô cùng sạch nhưng cách rác những khoảng khác nhau là một phản ví dụ trực quan, dễ nhớ và phù hợp với vai trò của ví dụ phụ.

**Ưu tiên biên tập nên là làm rõ quan hệ nhân quả giữa các khái niệm.** Giữ nguyên 14 trang, 23 phút. Toàn bài đã đạt trần 72 trang.

## 3. Những chỗ cần sửa trước khi dựng trang chiếu

### 3.1. Cho sinh viên nhìn thấy đúng phần đang học trong sơ đồ neo

**Trang:** `L01-2-01`, `L01-2-04`
**Tiêu chí bị trừ:** Trực quan hóa, Mạch dẫn dắt, Liên kết ví dụ–toán.

Tôi đã kiểm tra hình `vong-tuong-tac-deck-base.svg`. Ngay lần xuất hiện đầu tiên, hình đã chứa ba thành phần bên trong tác tử, công thức chính sách, giá trị và cả dòng thời gian lợi tức. Hai lớp tô chỉ làm nổi vùng tương ứng, toàn bộ nội dung còn lại vẫn hiện diện.

Ở `L01-2-04`, hình còn được thu từ 700 xuống 560 px. Nhãn nhỏ nhất từ khoảng 16,1 px xuống khoảng 12,9 px theo tỷ lệ hình.

Sinh viên lần đầu học dễ dành sự chú ý cho các ký hiệu chưa được giải thích, trong khi việc cần làm lúc này chỉ là xác định ai quyết định và ai trả phản hồi.

**Đề xuất hình theo lớp**

- `L01-2-01` — Giữ hai khối lớn. Khối trái ghi “Tác tử · X”, khối phải chứa bàn cờ và O. Hiện mũi tên hành động từ X sang môi trường. Tô khối X.
- `L01-2-04` — Giữ nguyên vị trí hai khối. Thêm quan sát và phần thưởng theo chiều ngược lại. Tô môi trường, đặt \(S_t\) bên trong.
- Chỉ hiện ba ô chính sách, giá trị, mô hình và dòng lợi tức khi đến cụm kiến thức tương ứng, giữ nguyên hệ màu và bố cục sơ đồ neo.

Cách này cũng cho phép tăng kích thước nhãn mà không tăng diện tích hình.

### 3.2. Làm cho khái niệm quyền điều khiển đủ chính xác

**Trang:** `L01-2-02`, `L01-2-03`, `L01-2-07`, `L01-2-12`
**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh.

Cụm “không điều khiển” trong bảng `L01-2-03` dễ gây thắc mắc. Robot rõ ràng có thể điều khiển bánh xe. Điều cần phân biệt là quyền **chọn lệnh** và khả năng **quyết định tùy ý kết quả vật lý của lệnh**.

Ghi chú §2.1 giải thích được điều này, nhưng mặt trang chưa chuyển tải đủ.

**Đề xuất sửa**

- `L01-2-02` — Bổ sung tính hợp lệ ngay trong định nghĩa.

  > **Định nghĩa.** Tác tử (agent) nhận quan sát \(O_t\), chọn hành động (action) hợp lệ \(A_t\).

- `L01-2-03` — Đổi hai đầu cột thành “Tác tử quyết định” và “Ngoài quyền quyết định”. Hai hàng lần lượt là “X chọn ô” đối với “O chọn nước”, “Chương trình chọn lệnh” đối với “Bánh xe quay, cảm biến báo”. Giữ kết luận về ranh giới trong thân robot.
- `L01-2-07` — Thay câu về sổ ghi bằng “X tự sửa sổ ghi. Sổ thuộc tác tử.” Thuộc tính quyết định trở nên kiểm chứng được.
- `L01-2-12` — Giữ nguyên ba phương án sai và đúng theo thiết kế, thay lời giải ngắn hiện nay bằng:

  > **Lời giải:** C. Chương trình chọn lệnh, không chọn số đo hay sửa luật.

Lời giải mới vẫn nằm trong trần 40 âm tiết của trang và giải thích được cả hai phương án sai.

### 3.3. Đồng bộ thời điểm trên sơ đồ và bảng ván cờ

**Trang:** `L01-2-04`, `L01-2-05`
**Tiêu chí bị trừ:** Trực quan hóa, Liên kết ví dụ–toán.

Ở `L01-2-04`, mũi tên quan sát ghi \(O_t\), mũi tên phần thưởng ghi \(R_{t+1}\), còn định nghĩa liệt kê phản hồi là \(R_{t+1},O_{t+1}\).

Các ký hiệu có thể cùng đúng khi xét vòng lặp liên tục. Tuy nhiên, sinh viên chưa quen chỉ số thời gian sẽ dễ đọc hai mũi tên trở về như hai đại lượng luôn thuộc cùng một thời điểm.

**Đề xuất hình tại `L01-2-04`**

Cho sơ đồ hiện theo ba nhịp:

1. Quan sát \(O_t\) đi từ môi trường sang tác tử.
2. Hành động \(A_t\) đi từ tác tử sang môi trường.
3. Phần thưởng \(R_{t+1}\) và quan sát kế tiếp \(O_{t+1}\) cùng đi về.

Tại nhịp cuối, đổi nhãn trên mũi tên quan sát. Giữ màu phần thưởng xuyên suốt. Dưới hình vẫn là dãy tương tác hiện có.

**Đề xuất tại `L01-2-05`**

Giữ bảng, hai hàng hiện dần. Cuối trang hiện một công thức hiển thị duy nhất:

\[
\underbrace{p,\ 4,\ \color{#B15A2B}{0}}_{\text{lần chọn đầu}}
\quad
\underbrace{q,\ 6,\ \color{#B15A2B}{1}}_{\text{lần chọn sau}}.
\]

Tô đồng thời từng bộ ba trong bảng và trong dãy. Ô “O đánh ô 1” nằm giữa hai lần lựa chọn, nối bằng một nét mảnh tới \(q\).

Dòng kết luận có thể thay bằng:

> **Kết luận:** Hai lần X chọn nên \(T=2\). Nước O thuộc phản hồi.

Sinh viên sẽ nhìn thấy trực tiếp quy tắc ghi một ván thành dãy, kể cả lý do không có hành động riêng cho O.

### 3.4. Giải thích tại sao trạng thái robot chứa số bước

**Trang:** `L01-2-06`
**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.

Theo Ví dụ 01.2 và Định nghĩa 01.3 trong ghi chú, lượt robot bị cắt sau bốn hành động. Vì thế, luật kết thúc cần biết thời gian đã trôi qua.

Trên hình, “còn 3 bước”, “còn 2 bước”, “còn 1 bước” lại chỉ khoảng cách tới ô rác. Hai đại lượng này rất dễ bị đồng nhất.

**Đề xuất hình**

Giữ hình hiện tại, sửa các nhãn dưới ô 1, 2, 3 lần lượt thành:

- “3 lần sang phải”
- “2 lần sang phải”
- “1 lần sang phải”

Đặt một chú thích ngắn tại mép hình “Tối đa 4 lệnh”. Dùng ngoặc gom ba chữ “sạch” vào cùng một nhãn quan sát.

Đưa bộ ba trạng thái xuống công thức hiển thị:

\[
S_t=(\text{vị trí},\ \text{tình trạng ô 4},\ \text{số bước đã đi}).
\]

Phần chữ có thể dùng:

> **Định nghĩa.** Trạng thái (state) \(S_t\) là cấu hình luật dùng. Quan sát (observation) \(O_t\) là thông tin tác tử nhận.
> Robot dừng sau tối đa bốn lệnh.

Phần chữ này khoảng 28 âm tiết theo quy tắc đếm. Khi dựng, chỉ giữ một trong hai cách ghi giới hạn bốn lệnh để tránh lặp.

Kết quả mong muốn là sinh viên tự giải thích được cả ba thành phần của trạng thái và biết vì sao một chữ “sạch” chưa đủ.

### 3.5. Biến hai phần thưởng bằng không thành một phát hiện

**Trang:** `L01-2-08`, `L01-2-09`, `L01-2-10`
**Tiêu chí bị trừ:** Ý đồ của mạch, Trực quan hóa, Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán.

Đây là thay đổi có giá trị sư phạm lớn nhất.

Trang hiện tại cho biết nước 1 và nước 4 cùng nhận phần thưởng bằng không. Sinh viên chưa được thấy ngay điều khiến sự trùng nhau ấy đáng chú ý. Một ván thua, một ván thắng.

Ghi chú §2.3 đã có đúng đối chiếu cần thiết.

**Đề xuất tại `L01-2-08`**

Giữ hình ba dạng tín hiệu học. Thay câu nối hiện tại bằng hai dòng ngắn đặt song song, xuất hiện trước hình:

\[
\begin{aligned}
\text{X 1, O 9}\quad & R_1=0 &&\text{X thua}\\
\text{X 4, O 1, X 6}\quad & R_1=0 &&\text{X thắng}
\end{aligned}
\]

Có thể dựng bằng hai dải kết quả trong hình, căn thẳng hai ô phần thưởng bằng không và tô cùng màu. Không cần thêm diễn biến hay phép tính của ván thua.

Sau đó mới hiện hình ba loại tín hiệu và định nghĩa.

Đây vẫn là ví dụ chung của bài. Phần tính lợi tức và hình diễn biến đầy đủ tiếp tục dành cho mạch 3.

Lúc này, sinh viên có thể tự phát biểu một nhận xét quan trọng:

> Hai nước cùng nhận phần thưởng đầu tiên bằng không, nhưng hai ván có kết quả khác nhau.

Nhận xét ấy tạo nhu cầu tìm một đại lượng phản ánh cả phần ván còn lại.

### 3.6. Phân biệt phi ví dụ của tín hiệu học với phi ví dụ của phần thưởng

**Trang:** `L01-2-08`, `L01-2-09`, `L01-2-10`
**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Mạch dẫn dắt.

Tiêu đề `L01-2-09` là “Tín hiệu học: ví dụ và phi ví dụ”, trong khi bảng lại kiểm tra “Phần thưởng?”.

Nhãn “ô 9 đúng” rõ ràng vẫn là tín hiệu học. Sinh viên có thể hiểu nhầm rằng cứ thuộc cột “không” thì dữ liệu đó không dùng để học được.

**Đề xuất sửa `L01-2-09`**

Đổi tiêu đề thành **“Phần thưởng và nhãn ở thế cờ \(p\)”**. Dùng ba cột “Dữ kiện”, “Vai trò với X”, “Vì sao”.

- \(R_1=0\) sau nước X chọn → phần thưởng → đánh giá hành động đã chọn.
- “Ô 9 đúng” → nhãn → chỉ nước cần chọn.
- Nước đi của kiện tướng → nhãn khi bắt chước → do kiện tướng chọn.

Nếu cần giữ một phi ví dụ rõ ràng của tín hiệu đánh giá hành động của X, dùng **kết quả ván riêng của kiện tướng**. Kết quả đó đánh giá cách chơi của kiện tướng.

Tại `L01-2-08`, hình ba khối hiện có nên bổ sung mục đích cho khối không giám sát bằng cụm “tìm cấu trúc”. Sinh viên sẽ có căn cứ tích cực để phân biệt học không giám sát với học tăng cường khi cả hai cùng thiếu nhãn.

### 3.7. Làm chính xác hơn bảng so sánh hai dạng học

**Trang:** `L01-2-10`
**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán.

Bảng bốn hàng và cột ví dụ tại \(p\) là thiết kế tốt. Có ba cách diễn đạt cần thu hẹp để tránh tạo quy tắc sai khi sinh viên vận dụng sang bài toán khác.

- **“Phản hồi ngay”** dễ khiến sinh viên nghĩ mọi nhãn giám sát đều xuất hiện tức thời. Dùng “nhãn có sẵn” trong phạm vi tập dữ liệu của bài.
- **“Biết đáp án” ở hàng hành động khác** dễ bị hiểu thành biết kết quả của mọi hành động. Nhãn chỉ cung cấp đầu ra đích. Có thể thay bằng “biết đầu ra đúng”.
- **“Phải thử để biết”** cần điều kiện. Khi có luật hoặc mô hình phù hợp, tác tử có thể tính trước. Dùng “chưa thử, thiếu dữ liệu” hoặc “cần thử khi chưa biết luật”.

Cột cuối nên giữ nguyên ví dụ luôn đánh ô 1 thì không gặp \(q\). Đây là bằng chứng ngắn và tốt cho việc hành động quyết định dữ liệu tương lai.

Trang hiện đã khoảng 59/60 âm tiết theo công cụ đếm của storyboard. Các sửa đổi nên thực hiện bằng thay chữ và rút gọn các ô còn lại.

## 4. Mạch dẫn dắt và trình tự khái niệm

### 4.1. Cụm tác tử có trình tự tốt

`L01-2-01` → `L01-2-02` → `L01-2-03` đi từ tình huống đến định nghĩa, ví dụ, phi ví dụ và tính chất ranh giới. Đây là cụm có cấu trúc rõ nhất.

Có thể cải thiện câu mở đầu `L01-2-01` bằng chính cách diễn đạt đã được dự kiến trong `storyboard-chung.md`:

> Ở \(p\), X chọn nước, rồi mới thấy O trả lời.

Từ “mới” làm rõ giới hạn thông tin khi X quyết định.

### 4.2. Cụm môi trường chuyển sang phân loại hơi sớm

**Trang:** `L01-2-04` đến `L01-2-07`
**Tiêu chí bị trừ:** Mạch dẫn dắt.

Theo khung GC-RL-23, cụm môi trường cần đi qua ví dụ và phi ví dụ rồi mới khái quát tính chất, phân loại.

Hiện tại, sinh viên học sự phân biệt trạng thái–quan sát ở `L01-2-06`, sang bảng phân loại ở `L01-2-07` rồi cuối cùng mới gặp phi ví dụ là sổ ghi.

Ngoài ra, bảng đưa ra hai loại luật nhưng chưa có căn cứ để tự xác định tính ngẫu nhiên và tất định.

**Đề xuất giữ thứ tự trang, thay thứ tự xuất hiện nội dung:**

- `L01-2-04` — Định nghĩa môi trường và vòng tương tác.
- `L01-2-05` — Ván cờ làm ví dụ, cuối trang hiện phi ví dụ “X tự sửa sổ ghi. Sổ thuộc tác tử.”
- `L01-2-06` — Trạng thái và quan sát, dùng robot để bác bỏ suy nghĩ rằng tác tử luôn thấy đầy đủ trạng thái.
- `L01-2-07` — Hoàn tất phân loại hai môi trường.

Ở `L01-2-07`, thay hàng “luật” bằng hai mô tả có nguyên nhân đi kèm. Chẳng hạn:

- Tic-tac-toe — “O chọn đều, luật ngẫu nhiên”.
- Robot — “Mỗi lệnh cho kết quả xác định”.

Có thể ghi “O chọn đều (\(\sigma\))” nếu cần giữ ký hiệu chuyển sang mạch 4.

Hai trục phân loại sau đó có thể được đọc độc lập. Tính ngẫu nhiên nói về phản hồi của môi trường, còn mức quan sát nói về thông tin tác tử nhận được.

### 4.3. Cụm tín hiệu học đang đưa phân loại lên trước khi sinh viên thấy nhu cầu

**Trang:** `L01-2-08` đến `L01-2-10`
**Tiêu chí bị trừ:** Mạch dẫn dắt, Ý đồ của mạch.

`L01-2-08` vừa mở cụm, vừa đưa định nghĩa, vừa trình bày ba dạng học. Trong khi đó, ví dụ và phi ví dụ của tín hiệu cụ thể nằm ở trang sau.

Dùng thứ tự hiện dần để giải quyết trong ba trang đã có:

- `L01-2-08` — Hai ván, hai kết cục, cùng phần thưởng đầu → định nghĩa tín hiệu học → hình ba dạng.
- `L01-2-09` — Nhận dạng phần thưởng, nhãn và dữ liệu của người khác bằng thuộc tính quyết định.
- `L01-2-10` — Khái quát các hệ quả của việc chỉ nhận đánh giá cho hành động đã chọn.

Như vậy, sinh viên gặp vấn đề cụ thể trước khi phải nhớ tên ba loại học.

### 4.4. Liên hệ thực tế và kiểm tra cuối mạch

**Trang:** `L01-2-11` đến `L01-2-13`
**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Mạch dẫn dắt.

- `L01-2-11` — Ô môi trường của InstructGPT nên ghi “câu lệnh, mô hình chấm”. Ghi chú §5, Tình huống 01.5, xác nhận bộ chấm nằm ngoài quyền điều khiển của tác tử. “Điểm số” là tín hiệu mà bộ chấm trả về. Điều chỉnh này còn chuẩn bị tốt cho phân biệt mô hình của tác tử với mô hình phần thưởng.
- `L01-2-12` — Giữ câu hỏi tại vị trí hiện tại. Đây là dịp tốt để kiểm tra hai ngộ nhận về thân robot và luật đã biết. Cần lời giải có căn cứ như đề xuất ở mục 3.2.
- `L01-2-13` — Khôi phục lựa chọn của sinh viên trong câu (d) theo Bài tập 01.2 của ghi chú.

  > Sinh viên tự chọn cách học, cuối kỳ mới biết điểm tổng kết.

  Sau thay đổi này, trang khoảng 57/60 âm tiết, vẫn giữ bốn tình huống và không đưa lời giải lên trang.

Việc dùng Bài tập 01.2 của ghi chú có nội dung phù hợp trực tiếp với mục tiêu M2. Tôi không trừ điểm vì bài này nằm trong ghi chú.

## 5. Từ khái niệm đến bài toán con

**Tiêu chí bị trừ:** Từ lý thuyết đến thuật toán.

Mạch hiện giúp sinh viên gọi đúng tên các thành phần, nhưng mới làm rõ một phần những vấn đề cần giải quyết tiếp theo.

Dựa vào các hệ quả trong §6.4 của `ghi-chu.md`, có thể gợi mở các bài toán sau ngay trên những ví dụ đang có.

### `L01-2-02`, `L01-2-03` — Tác tử

X có quyền chọn giữa nhiều ô hợp lệ. Vấn đề tiếp theo là xác định quy tắc chọn hành động tại mỗi tình huống.

**Bài toán con:** Biểu diễn và tìm chính sách.

Có thể gợi bằng một câu khẳng định ngắn ngay dưới ví dụ:

> X còn cần quy tắc chọn ô.

### `L01-2-04`, `L01-2-07` — Môi trường

Nước trả lời của O quyết định thế cờ tiếp theo. Biết luật phản hồi sẽ cho phép dự đoán trước các khả năng. Khi chưa biết luật, tác tử cần dữ liệu tương tác.

**Bài toán con:** Mô hình hóa môi trường, lập kế hoạch khi biết luật và học luật từ dữ liệu.

Chỉ cần sửa hàng “luật” ở `L01-2-07` để sinh viên thấy rõ nguồn bất định.

### `L01-2-06` — Trạng thái và quan sát

Cùng thấy “sạch”, robot có thể đang ở ba vị trí. Một quy tắc phụ thuộc vào vị trí chưa chắc thực hiện được từ quan sát hiện tại.

**Bài toán con:** Xác định thông tin đủ cho việc ra quyết định khi tác tử chỉ quan sát một phần.

Có thể hiện một nhãn ngắn trên hình, cạnh ngoặc gom ba ô sạch:

> Chưa biết vị trí.

### `L01-2-05`, `L01-2-08` — Phần thưởng đến trễ

Nước 4 có vai trò tạo hàng thắng, nhưng phần thưởng tại lần chọn ấy bằng không.

**Bài toán con:** Đánh giá cả phần diễn biến còn lại và xác định đóng góp của những hành động trước đó.

Đối chiếu hai ván ở `L01-2-08` là đủ để mở vấn đề này. Chưa cần định nghĩa lợi tức hoặc đưa công thức tính vào mạch 2.

### `L01-2-09`, `L01-2-10` — Phần thưởng chỉ đánh giá hành động đã chọn

X chưa thu được phản hồi cho những nước mình chưa thử. Nếu cứ lặp lại một lựa chọn, X còn không gặp những thế cờ khác.

**Bài toán con:** Lựa chọn giữa thử hành động chưa biết và tiếp tục dùng hành động đang có kết quả tốt.

Cột ví dụ hiện tại của `L01-2-10` đã cung cấp gần đủ dữ kiện. Cần làm rõ hệ quả của dữ liệu bị giới hạn bởi hành động đã chọn.

Các bài toán con trên là căn cứ biên tập cho tác giả. Khi dựng trang, chỉ dùng các phát biểu ngắn về giới hạn của kiến thức hiện tại, không đưa tên hay số hiệu bài sau lên mặt trang và giữ duy nhất một hộp “Câu hỏi:” ở `L01-2-12`.

## 6. Thứ tự ưu tiên chỉnh sửa

Nếu chỉ có một lượt chỉnh sửa trước khi dựng, tôi sẽ ưu tiên theo thứ tự sau:

1. **`L01-2-08`** — Đặt hai kết cục thắng và thua cạnh hai phần thưởng đầu bằng không.
2. **`L01-2-01`, `L01-2-04`** — Ẩn ký hiệu chưa học, đồng bộ thời điểm của các mũi tên.
3. **`L01-2-05`** — Hiện dãy thay số và nối trực tiếp với hai hàng của bảng.
4. **`L01-2-06`, `L01-2-07`** — Bổ sung giới hạn bốn lệnh, nguồn ngẫu nhiên của O và lý do sổ ghi thuộc tác tử.
5. **`L01-2-09`, `L01-2-10`** — Phân biệt nhãn với phần thưởng và giới hạn phát biểu về việc phải thử.
6. **`L01-2-11` đến `L01-2-13`** — Chỉnh bộ chấm InstructGPT, lời giải câu hỏi và dữ kiện bài tập.

Tất cả đều thực hiện được bằng thay nội dung, thay lớp hình hoặc thay trình tự hiện dần. Không cần thêm trang, thêm thuật toán hay thêm ví dụ tính tay.

## 7. Câu hỏi cho tác giả

Không có điểm vướng sư phạm nào chỉ sửa được bằng cách vi phạm luật cố định của học phần.

Có một vấn đề quản lý nguồn bài tập cần tác giả cân nhắc, không tính vào điểm.

- **`L01-2-13`** — Có nên đồng bộ Bài tập 01.2 từ ghi chú sang `exercises.md` để việc truy xuất đề bài nhất quán với NT-RL-14 b10 không? Nội dung bài tập hiện tại phù hợp với mạch và nên được giữ.

## 8. Bảng điểm

Điểm dưới đây đánh giá storyboard hiện tại, trước khi áp dụng các đề xuất chỉnh sửa.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8. Kể lại được mục đích và lý do phân ranh giới, nhưng `L01-2-08` chưa cho thấy hai kết cục khiến tín hiệu tức thời trở thành vấn đề. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Tự kể được vòng tương tác và ba dạng học, còn phải suy đoán lý do của một số phi ví dụ tại `L01-2-03`, `L01-2-07`, `L01-2-09`. |
| Mạch dẫn dắt | 7,5 | Mốc 7–8. Chuỗi khái niệm hợp lý, nhưng `L01-2-06`–`L01-2-09` có chỗ phân loại trước khi hoàn tất ví dụ và phi ví dụ, thiếu cầu nối từ môi trường sang tín hiệu. |
| Trực quan hóa | 8 | Mốc 8. Hình robot và vòng tương tác mang ý chính, nhưng sơ đồ neo hiện quá nhiều ký hiệu và hai kết cục ở `L01-2-08` chưa được đặt cạnh nhau. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Ghép được dãy tương tác từ `L01-2-05`, còn thiếu ý nghĩa của thành phần thời gian ở `L01-2-06`, ký hiệu \(\sigma\) và một số ký hiệu trong hình nền. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Ván cờ và robot cho căn cứ trực quan tốt, nhưng lý do phân loại luật môi trường và giới hạn của phần thưởng một bước chưa được chứng minh đủ bằng ví dụ. |
| Từ lý thuyết đến thuật toán | 7,5 | Mốc 7–8. `L01-2-10` đã gợi nhu cầu thử hành động, còn bài toán ra quyết định khi thiếu thông tin và đánh giá đóng góp của nước đi trước vẫn cần người giảng nối. |
