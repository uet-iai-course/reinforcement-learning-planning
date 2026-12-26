# Nhận xét của Codex: storyboard mạch 5 "Ứng dụng của Học tăng cường", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 4 trang (L01-5-01, L01-5-02, L01-5-03, L01-5-00).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 5 "Ứng dụng của Học tăng cường", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-5-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 5 — Ứng dụng của Học tăng cường

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng mục “Mặt trang” và mô tả hình dự kiến của `L01-5-00` đến `L01-5-03`.*

### 1.1. Ý đồ của phần này

Em học cách nhận ra tác tử, môi trường, hành động và phần thưởng trong những hệ thống thực tế. Việc xác định phần thưởng quan trọng vì cách biểu diễn nó có thể làm mất thông tin về kết quả mà tác tử đạt được. Phần này đi từ việc phân tích InstructGPT, qua so sánh năm hệ thống, đến việc tự phân tích DQN chơi Atari.

Có một điều em chưa giải thích được. Ai quyết định dùng con số nào làm phần thưởng, và làm sao biết con số ấy phản ánh đúng điều mình muốn? **Không rút ra được từ trang chiếu** `L01-5-02`.

### 1.2. Các phương pháp và hệ thống xuất hiện

Mạch này không trình bày thuật toán. Em kể lại cách phân tích hệ thống và những hoạt động nhìn thấy được của từng hệ thống.

#### InstructGPT — `L01-5-01`

**Ý tưởng.** Xem việc trả lời một câu lệnh là một lượt tương tác có đúng một hành động.

Em có thể kể lại như sau.

1. Môi trường có một câu lệnh và một mô hình chấm điểm.
2. Tác tử là mô hình ngôn ngữ, đưa ra một câu trả lời.
3. Bộ chấm trong môi trường nhận câu trả lời và trả về một điểm.
4. Vì cả lượt chỉ có một hành động, điểm vừa nhận cũng là lợi tức của lượt.

Cách mô tả này giúp em nhận ra bốn thành phần của bài toán Học tăng cường trong một ứng dụng ngôn ngữ.

Em cũng thấy hai thứ cùng được gọi là mô hình nhưng đảm nhiệm những vai trò khác nhau. Tuy nhiên, vì sao bộ chấm thuộc môi trường, và nó thiếu thuộc tính nào để được coi là mô hình dự báo của tác tử thì **không rút ra được từ trang chiếu** `L01-5-01`.

#### TD-Gammon và AlphaGo — `L01-5-02`

Cả hai hệ thống nhận phần thưởng dựa vào kết quả thắng, thua của ván chơi. Khác với InstructGPT, nguồn đánh giá ở đây là kết quả ván.

Hai hệ thống có cho cùng một số điểm khi thua hay không, ai chọn hành động và hành động cụ thể là gì thì **không rút ra được từ trang chiếu** `L01-5-02`.

#### Quảng cáo — `L01-5-02`

Hệ thống nhận một điểm nếu khách bấm vào quảng cáo. Tín hiệu đánh giá đến từ hành vi người dùng.

Nếu khách không bấm thì nhận bao nhiêu, và hệ thống cần đạt điều gì qua nhiều lần hiển thị quảng cáo thì **không rút ra được từ trang chiếu** `L01-5-02`.

#### DQN — `L01-5-02`, `L01-5-03`

**Ý tưởng em nhìn thấy.** Dùng các ảnh màn hình để chọn lệnh chơi và nhận phản hồi từ sự thay đổi điểm số.

Em kể được quá trình sau.

1. DQN nhận ảnh màn hình.
2. Ghép bốn khung hình.
3. Chọn một lệnh.
4. Nhận phần thưởng dựa vào mức thay đổi điểm số.
5. Nếu mọi mức thưởng dương đều bị cắt về một, hai lần tăng 10 và 200 điểm sẽ cho cùng một phần thưởng.

Em hiểu vì sao việc cắt thưởng làm mất thông tin về độ lớn. Em chưa giải thích được vì sao cần bốn khung hình, thông tin nào của trạng thái bị thiếu trong một ảnh và DQN có dùng mô hình dự báo hay không. Những điều này **không rút ra được từ trang chiếu** `L01-5-03`.

### 1.3. Công thức và các con số

**`L01-5-01` — \(G_0=R_1\)**

Em hiểu rằng sau câu trả lời duy nhất, tác tử nhận một điểm. Vì lượt chỉ có một hành động nên không còn phần thưởng nào khác để cộng.

Từ hình, em có thể đoán \(R_1\) là điểm được chấm. Tên gọi của \(G_0\), ý nghĩa chính xác của hai chỉ số và một phép thay số cụ thể **không rút ra được từ trang chiếu** `L01-5-01` nếu em không nhớ ký hiệu của mạch trước.

**`L01-5-02` — cắt thưởng về \(+1\)**

Em tự suy ra được hai kết quả.

- Tăng 10 điểm thì nhận \(+1\).
- Tăng 200 điểm cũng nhận \(+1\).

Nhìn vào hai phần thưởng này, em không biết lần nào tăng nhiều điểm hơn. Việc đánh giá kết quả chơi sau khi học có còn dùng điểm gốc hay không thì **không rút ra được từ trang chiếu** `L01-5-02`.

**`L01-5-03` — \(210\times160\) và bốn khung hình**

Em hiểu số thứ nhất mô tả kích thước ảnh đầu vào và số thứ hai cho biết số ảnh được ghép. Đây là dữ liệu mô tả ứng dụng. Lợi ích của phép ghép ảnh **không rút ra được từ trang chiếu** `L01-5-03`.

---

## 2. Nhận xét chung sau khi đối chiếu nguồn

Mạch có **cấu trúc sư phạm hợp lý**. Trong sáu phút, sinh viên được xem một trường hợp phân tích mẫu, so sánh nhiều ứng dụng rồi tự phân tích một trường hợp khác. Việc dùng InstructGPT làm ví dụ chính và DQN làm bài tập chuyển giao kiến thức là lựa chọn tốt.

Điểm cần cải thiện nhất là chuyển từ **nhận diện tên thành phần sang giải thích được căn cứ phân loại**.

Chẳng hạn, sinh viên có thể nhớ bộ chấm thuộc môi trường vì nó được vẽ trong khối môi trường. Nhưng khi gặp một hệ thống khác, sinh viên cần biết dựa vào quyền điều khiển của tác tử để tự xác định ranh giới ấy.

Đối chiếu `storyboard-chung.md` và `ghi-chu.md`, mục tiêu M7 là mô tả một ứng dụng bằng bốn thành phần. Đầu ra của mạch còn bao gồm nhận thức rằng người thiết kế chọn phần thưởng. Vế thứ nhất được triển khai khá rõ, vế thứ hai mới xuất hiện gián tiếp.

Tôi đề xuất **giữ nguyên bốn trang, sáu phút và vị trí của mạch**. Deck đã đạt trần 72 trang.

## 3. Góp ý từng trang

### `L01-5-00` — Ứng dụng của Học tăng cường

**Điểm tốt.** Bốn cụm từ khóa phản ánh đúng những kiến thức cần mang đi sau mạch. Trang tuân thủ NT-RL-18.

**Tinh chỉnh, không trừ điểm.** Cụm đầu tiên dài hơn đáng kể so với ba cụm còn lại. Có thể rút gọn để sinh viên nhìn ra cấu trúc phân loại nhanh hơn.

- Bốn thành phần của một ứng dụng
- Phần thưởng từ kết quả và điểm số
- Phần thưởng từ hành vi người dùng
- Phần thưởng học từ sở thích con người

Giữ nguyên cấu trúc trang tiêu đề mạch, không thêm câu dẫn.

### `L01-5-01` — Ví dụ InstructGPT bằng bốn thành phần

Đây là trang quan trọng nhất của mạch vì nó làm mẫu cho thao tác mà sinh viên phải tự thực hiện ở trang cuối.

#### Điểm trừ 1 — Hình cho biết vị trí nhưng chưa cho biết căn cứ phân loại

**Tiêu chí bị trừ: Hiểu trực quan thuật toán; Cân bằng trực giác–chứng minh.**

Câu “Mô hình dự báo của tác tử khác bộ chấm của môi trường” đưa ra kết luận đúng. Tuy nhiên, sinh viên lần đầu học có thể hiểu rằng cứ mang tên mô hình ngôn ngữ thì thuộc tác tử, mang tên mô hình chấm thì thuộc môi trường.

Ghi chú §5, Tình huống 01.5 và câu tự kiểm tra ngay sau đó đã có căn cứ cần thiết. Mô hình ngôn ngữ không điều khiển được quy tắc chấm trong lúc học.

**Đề xuất thay câu nối bằng:**

> Tác tử không điều khiển được cách chấm điểm.

Trên hình, giữ bộ chấm trong khối môi trường và thêm nhãn ngắn “chấm câu trả lời”. Nếu sơ đồ thể hiện ô mô hình dự báo của tác tử, giữ nhãn “dự báo phản hồi” để người học phân biệt bằng chức năng.

Như vậy, chính bộ chấm trở thành một **phi ví dụ của mô hình dự báo trong tác tử**. Sinh viên có căn cứ để bác bỏ cách phân loại sai.

#### Điểm trừ 2 — Chưa thấy trọn vẹn một lượt tương tác

**Tiêu chí bị trừ: Trực quan hóa; Hiểu trực quan thuật toán.**

Mô tả hình hiện tại nêu rõ mũi tên hành động và phần thưởng, nhưng chưa nêu rõ đường đi của câu lệnh và thời điểm kết thúc lượt.

Với người mới học, hai chi tiết này quyết định cách hiểu công thức cuối trang.

**Hình đề xuất**

Giữ bố cục hai khối của sơ đồ neo và bốn lớp hiện dần.

- **Lớp tác tử.** Khối trái chứa “Mô hình ngôn ngữ”.
- **Lớp môi trường.** Khối phải chứa “Câu lệnh” và một ô riêng “Bộ chấm”. Mũi tên “Câu lệnh” đi từ môi trường sang tác tử.
- **Lớp hành động.** Mũi tên “Câu trả lời” đi từ tác tử đến bộ chấm.
- **Lớp phần thưởng.** Mũi tên “Điểm chấm \(R_1\)” quay về tác tử. Cuối lượt có dấu dừng và nhãn “Kết thúc”.

Khi hình hoàn chỉnh, sinh viên có thể lần ngón tay theo một lượt từ lúc nhận câu lệnh tới lúc nhận điểm.

#### Điểm trừ 3 — Công thức đúng nhưng chưa gắn trực tiếp với hình

**Tiêu chí bị trừ: Liên kết ví dụ–toán.**

Dòng “Một hành động mỗi lượt” mới nêu điều kiện. Hình chưa giúp sinh viên nhìn thấy tại sao tổng các phần thưởng chỉ còn một số hạng.

**Đề xuất phần chữ cuối trang:**

> Lượt kết thúc sau khi chấm. Lợi tức bằng phần thưởng duy nhất.

\[
G_0=R_1
\]

Đặt một dấu ngoặc dưới toàn bộ lượt, ghi “Lợi tức \(G_0\)”. Giữ màu \(G\) và \(R\) theo quy ước chung.

Nếu cần một dòng kiểm tra bằng số, có thể hiện lại kết quả của ván thua một bước đã có trong `L01-3-06`, \(G_0=R_1=0\). Không cần tự đặt một điểm chấm cho InstructGPT vì ghi chú không cung cấp giá trị cụ thể.

Hai câu đề xuất cho trang này có tổng khoảng 23 âm tiết ngoài công thức và các nhãn ngắn, phù hợp trần 30.

### `L01-5-02` — So sánh phần thưởng của năm hệ thống

Trang này có tiềm năng tạo ra khoảnh khắc sinh viên tự nhận thấy vấn đề của việc thiết kế phần thưởng. Hiện tại, bảng và câu hỏi chưa khai thác hết tiềm năng đó.

#### Điểm trừ 4 — Gộp hai hệ thống làm mất một so sánh có giá trị

**Tiêu chí bị trừ: Hiểu trực quan thuật toán; Liên kết ví dụ–toán.**

Theo `ghi-chu.md`, Tình huống 01.1 và 01.2:

- TD-Gammon nhận \(1\) khi thắng, \(0\) ở các bước khác.
- AlphaGo nhận \(+1\) khi thắng, \(-1\) khi thua, \(0\) ở các bước khác.

Cùng một kết quả thua ván có thể được mã hóa thành hai con số khác nhau. Đây chính là minh họa ngắn nhất cho ý người thiết kế lựa chọn phần thưởng.

Bảng hiện tại ghi chung “thắng, thua”, khiến sinh viên bỏ lỡ điều này.

**Đề xuất sửa bảng hiện có**, giữ ba cột, tách riêng hai hệ thống chơi cờ. Nội dung các hàng có thể viết gọn như sau.

- **TD-Gammon** — Kết quả ván — Thắng \(1\), thua \(0\).
- **AlphaGo** — Kết quả ván — Thắng \(1\), thua \(-1\).
- **DQN** — Điểm trò chơi — Mức đổi điểm.
- **Quảng cáo** — Khách hàng — Bấm \(1\), không bấm \(0\).
- **InstructGPT** — Sở thích con người — Điểm bộ chấm.

Đặt cột nguồn trước cột phần thưởng để mắt người đọc đi từ sự kiện thực tế đến con số được chọn. Hai hàng đầu dùng chung nền nhạt ở cột nguồn, tô khác nhau hai ô điểm thua.

Đây vẫn là một bảng so sánh năm hệ thống, không phải năm mục danh sách trên mặt trang.

#### Điểm trừ 5 — Câu hỏi DQN chưa phân biệt điểm gốc với phần thưởng khi học

**Tiêu chí bị trừ: Trực quan hóa; Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán.**

Câu hỏi hiện tại có đáp án đúng theo ý định của tác giả. Tuy nhiên, mệnh đề “DQN không còn phân biệt” dễ khiến sinh viên hiểu rộng thành hệ thống hoàn toàn không thể phân biệt hai tình huống.

Điều chứng minh được ở đây là **kênh phần thưởng sau khi cắt đã mất thông tin về độ lớn**. Ghi chú Tình huống 01.3 còn phân biệt rõ điểm dùng khi huấn luyện với điểm dùng khi đánh giá.

**Đề xuất thay hộp hỏi đáp bằng một hình nhỏ hiện dần dưới bảng.**

- Bên trái là hai mức tăng điểm gốc, \(+10\) và \(+200\), đặt trên hai hàng.
- Ở giữa là hai mũi tên qua cùng một thao tác “Cắt thưởng khi học”.
- Bên phải để trống lúc đầu, sau đó cùng hiện \(+1\).
- Hai kết quả bên phải được khoanh chung để thể hiện chúng bằng nhau.

Đặt câu hỏi trước khi hiện kết quả.

> **Câu hỏi:** Phần thưởng sau khi cắt còn phân biệt hai mức tăng?

Sau khi sinh viên trả lời, hiện hai kết quả và dòng:

> **Lời giải:** Cùng được \(+1\). Khi đánh giá, giữ điểm gốc.

Có thể bỏ các từ trùng giữa tiêu đề cột, nhãn hình và lời giải khi dựng để giữ trần 60 âm tiết. Hình chỉ cần hai hàng số và mũi tên.

Đây cũng là một lập luận trực quan hoàn chỉnh. Hai đầu vào khác nhau cho cùng một đầu ra, nên chỉ từ đầu ra không thể phục hồi độ lớn ban đầu.

#### Điểm trừ 6 — Ý nghĩa của phép so sánh chưa được phát biểu

**Tiêu chí bị trừ: Ý đồ của mạch; Mạch dẫn dắt; Từ lý thuyết đến thuật toán.**

Trong phần “Câu chuyện” của storyboard, tác giả muốn sinh viên nhận ra người thiết kế chọn con số phần thưởng. Mặt trang hiện tại mới cho thấy các hệ thống có nguồn phần thưởng khác nhau.

**Đề xuất đổi tiêu đề thành:**

> So sánh cách người thiết kế chọn phần thưởng

Cách sửa này không làm tăng mật độ chữ tính theo lint. Kết hợp với hai điểm thua khác nhau và phép cắt thưởng của DQN, tiêu đề có đủ bằng chứng ngay trên trang.

Sinh viên có thể tự đi tới vấn đề của mạch kế tiếp. Một con số thuận tiện cho việc học có còn phản ánh đúng mục tiêu ban đầu hay không?

### `L01-5-03` — Bài tập học chơi Atari từ ảnh màn hình

#### Điểm trừ 7 — Đề bài đã lược mất dữ kiện cần để suy luận

**Tiêu chí bị trừ: Hiểu trực quan thuật toán; Mạch dẫn dắt; Từ lý thuyết đến thuật toán.**

Đây là điểm nên sửa trước nhất.

So với Bài tập 01.12 trong `ghi-chu.md`, mặt trang đã lược mất ba chi tiết quan trọng.

- Trình giả lập gửi ảnh và sự thay đổi điểm số.
- Việc ghép bốn ảnh do chương trình của tác tử thực hiện.
- Tác tử có dùng trình giả lập để xét trước diễn biến hay không.

Hai chi tiết đầu giúp xác định ranh giới tác tử–môi trường. Chi tiết cuối giúp phân loại có mô hình hoặc phi mô hình.

`L01-4-13` đã giới thiệu DQN là phương pháp phi mô hình, nên sinh viên có thể nhớ đáp án. Tuy nhiên, chỉ từ việc nhận ảnh và chọn lệnh, sinh viên không thể suy ra cách phân loại đó.

**Đề xuất viết lại mặt trang:**

> Trình giả lập gửi ảnh và mức đổi điểm. DQN ghép bốn ảnh, chọn lệnh, không mô phỏng trước.
>
> (a) Xác định tác tử, môi trường, quan sát, hành động, phần thưởng khi học.
>
> (b) Quan sát thiếu gì so với trạng thái? Ghép ảnh giúp gì?
>
> (c) Có mô hình hay phi mô hình? Vì sao cần thử lệnh khác?

Bản này khoảng 58 âm tiết theo cách đếm thông thường, còn trong trần 60 của trang bài tập. Dữ kiện “không mô phỏng trước” mô tả hành vi để sinh viên áp dụng định nghĩa. Đáp án phân loại và lời giải vẫn dành cho người học.

Kích thước \(210\times160\) có thể chuyển về ghi chú diễn giả vì không cần cho ba yêu cầu của bài tập.

#### Điểm trừ 8 — Thiếu hình ở đúng nơi hình có thể thay lời giải thích

**Tiêu chí bị trừ: Trực quan hóa; Cân bằng trực giác–chứng minh.**

Bốn khung hình là cơ hội rất tốt để sinh viên tự phát hiện sự khác nhau giữa quan sát và trạng thái.

**Hình đề xuất cho `L01-5-03`:**

- Một dải bốn khung hình liên tiếp của cùng một tình huống Atari.
- Trong mỗi khung có một vật chuyển động, chẳng hạn quả bóng, ở vị trí khác nhau.
- Ban đầu chỉ hiện khung cuối. Sinh viên thử xác định hướng chuyển động.
- Sau đó hiện ba khung trước theo đúng thứ tự thời gian.
- Không vẽ mũi tên chỉ hướng và không ghi đáp án.

Dải hình cho phép sinh viên tự nhận thấy một ảnh có thể cho biết vị trí nhưng chưa cho biết hướng chuyển động. Bốn ảnh cung cấp thêm thông tin từ lịch sử, dù chưa bảo đảm khôi phục toàn bộ trạng thái.

Hình sử dụng chính ứng dụng DQN của đề bài, không phát sinh ví dụ tính tay mới.

## 4. Mạch dẫn dắt và trình tự

### Những điểm đã đúng trình tự

Chuỗi `L01-5-00` → `L01-5-01` → `L01-5-02` → `L01-5-03` phù hợp với vai trò ứng dụng của bài khái niệm.

- `L01-5-00` xác định phạm vi kiến thức.
- `L01-5-01` làm mẫu trên một hệ thống thực tế.
- `L01-5-02` khái quát bằng so sánh và có câu hỏi nhanh.
- `L01-5-03` yêu cầu vận dụng độc lập.

Không có căn cứ để trừ điểm vì thiếu vòng thuật toán, trang cài đặt hay chứng minh hội tụ. Mạch này cũng không cần lặp lại tám cụm định nghĩa đã triển khai ở mạch 2–4.

### Chỗ chuyển còn đột ngột — `L01-5-02` → `L01-5-03` → `L01-6-01`

**Tiêu chí bị trừ: Mạch dẫn dắt.**

Câu hỏi ở `L01-5-02` vừa mở ra vấn đề mất thông tin do cách chọn phần thưởng. Sang `L01-5-03`, sự chú ý chuyển sang trạng thái, quan sát và mô hình. Đến `L01-6-01`, bài giảng quay lại việc chọn phần thưởng.

Trình tự trang vẫn hợp lệ, nhưng vấn đề đang được theo đuổi bị ngắt quãng.

Có thể sửa bằng cách **giữ phần thưởng làm điểm nối trong chính bài tập**, không đổi thứ tự trang. Ở câu (a), giữ cụm “phần thưởng khi học”. Khi chữa miệng, sinh viên phải dùng lại kết quả cắt thưởng ở trang trước để hoàn thành việc mô tả DQN.

Nếu ưu tiên nối sang mạch 6 mạnh hơn, có thể chuyển câu (a) xuống cuối danh sách và kết thúc bằng yêu cầu phân biệt phần thưởng khi học với điểm dùng để đánh giá. Không cần thêm hộp “Câu hỏi:” thứ hai.

## 5. Từ khái niệm đến bài toán con

Đối chiếu §6.4 của `ghi-chu.md`, mạch 5 có thể chuẩn bị rất tự nhiên cho một số bài toán con của học phần.

- **`L01-5-01` — Ranh giới tác tử và môi trường.** Thành phần nào tác tử quyết định được, thành phần nào chỉ cung cấp phản hồi? Đây là bài toán đặc tả giao diện tác tử–môi trường.
- **`L01-5-01` — Phần thưởng học từ sở thích.** Khi khó viết trực tiếp tiêu chí “câu trả lời hữu ích” thành số, làm thế nào học cách chấm từ những so sánh của con người? Đây là liên hệ với H7.
- **`L01-5-02` — Cách mã hóa phần thưởng.** Hai cách thưởng khác nhau có giữ nguyên thứ tự tốt xấu của các chính sách theo mục tiêu thật không? Đây là vấn đề dẫn vào giả thuyết phần thưởng.
- **`L01-5-03` — Học phi mô hình.** Nếu chỉ biết kết quả sau khi thực hiện lệnh, tác tử phải thử các lệnh và học từ kinh nghiệm thế nào? Đây là liên hệ với H3.
- **`L01-5-03` — Quan sát và lịch sử.** Khi một ảnh không đủ thông tin để quyết định, tác tử cần lưu lại những gì từ các lần quan sát trước? Đây là bài toán lựa chọn thông tin dùng để ra quyết định.

**Điểm trừ — Từ lý thuyết đến thuật toán:** `L01-5-01` và `L01-5-03` hiện chủ yếu yêu cầu nhận diện thành phần hoặc gọi tên loại phương pháp. Chưa thấy rõ nhu cầu phải học cách chấm hay phải thử những hành động khác nhau.

Các sửa đổi ở hình bộ chấm, câu hỏi cắt thưởng và câu (c) của bài tập đủ để gợi ra những nhu cầu này. Việc hệ thống hóa H1–H7 vẫn dành cho mạch 6. Không đưa tên hay số hiệu bài sau lên mặt trang.

## 6. Thứ tự ưu tiên khi dựng trang chiếu

1. **`L01-5-03` — Bổ sung dữ kiện cho bài tập.** Bảo đảm sinh viên có thể suy luận từ đề, đặc biệt ở câu phân loại mô hình.
2. **`L01-5-02` — Tách hai cách mã hóa thắng thua và vẽ phép cắt thưởng.** Làm rõ vấn đề thiết kế phần thưởng bằng chính các số liệu đã có.
3. **`L01-5-01` — Hoàn chỉnh hình một lượt.** Thể hiện câu lệnh đi vào, quyền điều khiển bộ chấm, điểm trả về và thời điểm kết thúc.
4. **`L01-5-03` — Thêm dải bốn khung hình.** Tạo cơ hội cho sinh viên tự phát hiện giới hạn của quan sát.

Có thể giữ ngân sách sáu phút với khoảng 15 giây cho tiêu đề, hai phút cho InstructGPT, một phút 45 giây cho bảng so sánh và hai phút cho bài tập.

Các nhận xét về hình dựa trên đặc tả trong storyboard. Tôi chưa kiểm tra trực tiếp bố cục SVG hay kết quả dựng HTML. Số âm tiết của các phương án thay thế là ước tính, cần đối chiếu bằng `deck_lint.py` khi dựng.

## 7. Câu hỏi cho tác giả

Không có điểm trừ nào bắt buộc phải sửa bằng cách vi phạm luật cố định của học phần. Các đề xuất trên đều có thể thực hiện trong bốn trang hiện tại.

## 8. Bảng điểm

Điểm dưới đây dành cho **storyboard hiện tại**, trước khi áp dụng các đề xuất.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8 — Nhận ra mục tiêu ứng dụng và lý do cần phân biệt phần thưởng, nhưng vai trò người thiết kế còn phải suy ra ở `L01-5-02`. |
| Hiểu trực quan thuật toán | 7,5 | Mốc 7–8 — Kể được vòng tương tác mẫu, nhưng chưa tự giải thích đầy đủ căn cứ phân loại bộ chấm và DQN ở `L01-5-01`, `L01-5-03`. |
| Mạch dẫn dắt | 8 | Mốc 8 — Trình tự làm mẫu, so sánh, vận dụng hợp lý, còn một chỗ ngắt vấn đề thiết kế phần thưởng từ `L01-5-02` sang `L01-5-03`. |
| Trực quan hóa | 8 | Mốc 8 — Sơ đồ InstructGPT mang ý chính, nhưng phép cắt thưởng và quá trình ghép khung hình vẫn chủ yếu được mô tả bằng chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8 — Hiểu được quan hệ giữa một hành động và một phần thưởng, nhưng `L01-5-01` chưa gắn đầy đủ hai ký hiệu với hình và dữ liệu cụ thể. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8 — Phép cắt thưởng có lý do dễ hiểu, còn việc phân loại bộ chấm và phân biệt quan sát với trạng thái thiếu căn cứ trực quan ngay trên trang. |
| Từ lý thuyết đến thuật toán | 7,5 | Mốc 7–8 — Đã mở vấn đề lựa chọn phần thưởng ở `L01-5-02`, nhưng nhu cầu học từ sở thích và thử hành động khi thiếu mô hình chưa hiện rõ. |
