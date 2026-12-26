# Nhận xét của Codex: storyboard mạch 5 "Ứng dụng của Học tăng cường", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 4 trang (L01-5-01, L01-5-02, L01-5-03, L01-5-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach5-2026-12-26-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 9,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,64).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 5 "Ứng dụng của Học tăng cường", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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

*Bài 01 · Bản sau chỉnh sửa · 4 trang, 6 phút*

## 1. Kể lại như sinh viên

Phần này chỉ dựa vào mục **Mặt trang** và hình dự kiến của `L01-5-00` đến `L01-5-03`.

### 1.1. Ý đồ của phần này

Em học cách nhận ra các thành phần của một bài toán Học tăng cường trong những hệ thống thực tế. Việc xác định phần thưởng quan trọng vì người thiết kế có thể chọn những con số khác nhau cho cùng một kết quả, thậm chí làm mất thông tin về kết quả đó. Em theo dõi một lượt của InstructGPT, so sánh cách cho điểm của năm hệ thống, rồi tự phân tích DQN chơi Atari.

### 1.2. Các phương pháp và hệ thống xuất hiện

Mạch này không giới thiệu thuật toán mới. Em kể lại cách phân tích một ứng dụng và những hoạt động của từng hệ thống mà em quan sát được trên trang.

#### InstructGPT — `L01-5-01`

**Ý tưởng.** Xem việc trả lời một câu lệnh là một lượt tương tác có đúng một hành động.

Em lần theo các mũi tên trên hình.

1. Môi trường đưa ra một câu lệnh.
2. Mô hình ngôn ngữ nhận câu lệnh và chọn câu trả lời.
3. Bộ chấm trong môi trường nhận câu trả lời và chấm điểm.
4. Điểm được trả về cho mô hình ngôn ngữ. Lượt kết thúc.

Em xác định được bốn thành phần.

- **Tác tử** là mô hình ngôn ngữ, vì nó quyết định câu trả lời.
- **Môi trường** gồm nơi cung cấp câu lệnh và bộ chấm, vì tác tử không điều khiển được cách chấm điểm.
- **Hành động** là câu trả lời mà tác tử đưa ra.
- **Phần thưởng** là điểm của câu trả lời.

Bộ chấm là một phi ví dụ của thành phần do tác tử điều khiển. Câu lệnh cũng không phải hành động của tác tử, vì mũi tên đưa câu lệnh đi từ môi trường đến tác tử.

Em biết từ `L01-5-00` và `L01-5-02` rằng phần thưởng được học từ sở thích con người. Tuy nhiên, con người cung cấp thông tin gì để bộ chấm học được cách cho điểm thì **không rút ra được từ trang chiếu** `L01-5-01`, `L01-5-02`.

#### TD-Gammon và AlphaGo — `L01-5-02`

**Ý tưởng.** Dùng kết quả của ván chơi để đánh giá tác tử.

Cả hai hệ thống đều nhận một điểm khi thắng. Khi thua, TD-Gammon nhận không điểm, còn AlphaGo nhận âm một điểm.

Em thấy cùng một loại kết quả có thể được người thiết kế chuyển thành hai con số khác nhau. Khác với InstructGPT, việc đánh giá ở đây dựa vào kết quả ván chơi.

Từng hệ thống chọn hành động cụ thể nào, môi trường gồm những gì và cách chúng chọn nước đi thì **không rút ra được từ trang chiếu** `L01-5-02`.

#### Quảng cáo — `L01-5-02`

**Ý tưởng.** Dùng hành vi của khách hàng làm tín hiệu đánh giá.

Nếu khách hàng bấm vào quảng cáo thì hệ thống nhận một điểm, nếu không bấm thì nhận không điểm. Khác với hai hệ thống chơi cờ, phản hồi đến từ hành vi người dùng.

Hệ thống cần đạt mục tiêu gì qua nhiều lần khách hàng ghé trang thì **không rút ra được từ trang chiếu** `L01-5-02`.

#### DQN trên Atari — `L01-5-02`, `L01-5-03`

**Ý tưởng.** Dùng những ảnh màn hình gần nhất để chọn lệnh chơi và nhận phản hồi từ sự thay đổi điểm số.

Em kể lại được quá trình sau.

1. Trình giả lập gửi ảnh màn hình.
2. DQN ghép bốn ảnh liên tiếp.
3. DQN chọn một lệnh mà không mô phỏng trước diễn biến.
4. Trình giả lập trả về ảnh và mức thay đổi điểm số.
5. Khi học, hai mức tăng điểm minh họa trên trang đều được chuyển thành cùng một phần thưởng. Khi đánh giá, hệ thống giữ điểm gốc.

Từ dải hình, em thấy một ảnh cho biết vị trí quả bóng nhưng chưa đủ để xác định hướng chuyển động. Nhìn các vị trí liên tiếp giúp em suy ra hướng bóng đang đi.

Trình giả lập là môi trường. Việc có trình giả lập chưa đủ để kết luận DQN dùng mô hình dự báo, vì DQN không dùng nó để xét trước diễn biến khi chọn lệnh.

Em còn hai điều chưa giải thích đầy đủ.

- Quy tắc cắt thưởng cho mọi trường hợp tăng điểm, giảm điểm và không đổi điểm **không rút ra được từ trang chiếu** `L01-5-02`.
- Vì sao phản hồi sau một lệnh khiến tác tử cần thử những lệnh khác **không rút ra được từ trang chiếu** `L01-5-03` nếu em không nhớ tính chất của tín hiệu học ở mạch trước.

### 1.3. Công thức và các con số

#### `L01-5-01` — \(G_0=R_1\)

Em đọc công thức nhờ hai vị trí được đánh dấu trên hình.

- \(R_1\) là điểm mà bộ chấm trả về sau hành động đầu tiên.
- \(G_0\) là lợi tức tính từ đầu lượt, gồm tất cả các phần thưởng từ đó đến khi kết thúc.
- Dấu kết thúc nằm ngay sau lần chấm duy nhất, nên không còn phần thưởng nào khác để cộng.

Vì vậy, em có thể dùng chính điểm chấm làm lợi tức của lượt này.

Em cũng hiểu vì sao phần thưởng và lợi tức trùng nhau trong trường hợp này. Nếu lượt còn tiếp diễn và còn phần thưởng khác, lý do trên sẽ không còn đủ.

Một phép thay số cụ thể cho InstructGPT **không rút ra được từ trang chiếu** `L01-5-01`.

#### `L01-5-02` — Hai mức tăng điểm cùng cho một phần thưởng

Sau khi hiện đầy đủ hình, em đọc được hai kết quả.

\[
+10\longrightarrow +1,\qquad +200\longrightarrow +1.
\]

Hai số bên trái là mức tăng điểm gốc. Hai số bên phải là phần thưởng dùng khi học.

Nếu chỉ nhìn phần thưởng sau khi cắt, em không thể biết lần nào tăng nhiều điểm hơn. Vì vậy, khi đánh giá, cần phân biệt điểm gốc với phần thưởng đã cắt.

Tuy nhiên, trước khi hiện kết quả, em chỉ thấy thao tác mang tên “cắt thưởng khi học”. Căn cứ để tự tính ra hai số bên phải **không rút ra được từ trang chiếu** `L01-5-02` ở thời điểm đặt câu hỏi.

---

## 2. Đánh giá chung sau chỉnh sửa

**Bản sửa đã giải quyết phần lớn những vấn đề quan trọng của lần nhận xét trước.** Cả tám đề xuất đánh số đều đã được tiếp thu ở mức độ đáng kể. Đặc biệt, hai hình mới về cắt thưởng và ghép khung hình giúp sinh viên tự quan sát được những phân biệt trước đây chủ yếu phải nghe giảng.

Ba cải thiện có giá trị nhất là:

- `L01-5-01` đã cho sinh viên căn cứ để xác định ranh giới tác tử–môi trường.
- `L01-5-02` đã biến việc lựa chọn phần thưởng thành một vấn đề có thể quan sát bằng số liệu.
- `L01-5-03` đã cung cấp đủ dữ kiện chính để bài tập phân loại DQN trở thành bài suy luận.

Điểm còn thiếu tập trung ở **khả năng tự suy ra kết quả trước khi đáp án xuất hiện** và **khả năng giải thích vì sao từ một khái niệm lại nảy sinh một bài toán cần giải**.

Tôi đề xuất giữ nguyên bốn trang, sáu phút và vị trí của mạch. Deck đã đạt trần 72 trang.

## 3. Đối chiếu từng đề xuất của lần trước

### `L01-5-00` — Các cụm từ khóa

**Đã thực hiện đầy đủ.**

Bốn cụm từ khóa hiện tại đúng với phương án tinh chỉnh lần trước. Chúng cho thấy hai nội dung chính là cách mô tả ứng dụng và ba nhóm nguồn phần thưởng.

Trang tuân thủ NT-RL-18. Không cần thêm câu dẫn.

### `L01-5-01` — Đề xuất 1, 2, 3

**Đề xuất 1 — Nêu căn cứ phân loại bộ chấm. Đã thực hiện tốt.**

Câu “Tác tử không điều khiển được cách chấm điểm” đã khắc phục vấn đề sinh viên chỉ nhớ vị trí của bộ chấm trên sơ đồ.

Sinh viên có thể dùng cùng một tiêu chí khi gặp hệ thống khác. Đây là cải thiện về khả năng vận dụng khái niệm.

**Đề xuất 2 — Thể hiện trọn vẹn một lượt tương tác. Đã thực hiện đầy đủ.**

Hình đã có đường đi của câu lệnh, câu trả lời, điểm chấm và dấu kết thúc. Bốn lớp hiện dần cho phép sinh viên theo dõi từng thành phần.

Đây là trang được sửa thành công nhất trong mạch.

**Đề xuất 3 — Gắn công thức lợi tức với hình. Đã thực hiện rất tốt.**

Việc đặt \(R_1\) trên mũi tên, dùng ngoặc đánh dấu \(G_0\) dưới cả lượt và đặt công thức cạnh điểm chấm giúp phân biệt phạm vi của hai đại lượng.

Dòng thay số từ ví dụ chung được đề xuất có điều kiện ở lần trước chưa xuất hiện. Phần ý nghĩa của công thức đã được giải quyết.

### `L01-5-02` — Đề xuất 4, 5, 6

**Đề xuất 4 — Tách TD-Gammon và AlphaGo. Đã thực hiện tốt.**

Hai hàng riêng với điểm thua \(0\) và \(-1\) tạo ra một đối chiếu có giá trị. Cột nguồn đứng trước cột phần thưởng cũng phù hợp với cách sinh viên đọc từ sự kiện đến con số.

Storyboard chưa ghi rõ cách tô hai ô điểm thua để làm nổi bật đối chiếu này.

**Đề xuất 5 — Vẽ phép cắt thưởng và phân biệt học với đánh giá. Đã thực hiện tốt về hình, còn thiếu một dữ kiện cho câu hỏi.**

Hai đầu vào khác nhau, cùng một thao tác và hai đầu ra bằng nhau tạo thành một lập luận trực quan thuyết phục.

Lời giải đã tránh được cách diễn đạt quá rộng rằng DQN hoàn toàn không phân biệt được hai tình huống.

Điểm còn thiếu là quy tắc cắt thưởng trước thời điểm sinh viên phải trả lời.

**Đề xuất 6 — Nêu vai trò của người thiết kế. Đã thực hiện đầy đủ.**

Tiêu đề mới phát biểu trực tiếp điều sinh viên cần nhận ra. Hai cách mã hóa kết quả thua và ví dụ DQN cung cấp bằng chứng ngay bên dưới.

Đây là một thay đổi nhỏ về chữ nhưng cải thiện đáng kể ý đồ của mạch.

### `L01-5-03` — Đề xuất 7, 8

**Đề xuất 7 — Khôi phục dữ kiện của bài tập. Đã thực hiện gần đầy đủ.**

Ba dữ kiện quan trọng đều đã có.

- Trình giả lập gửi ảnh và mức đổi điểm.
- DQN thực hiện việc ghép bốn ảnh.
- DQN không mô phỏng trước.

Sinh viên đã có căn cứ để phân loại DQN. Câu hỏi về sự cần thiết phải thử lệnh khác vẫn cần liên kết rõ hơn với đặc điểm chỉ nhận phản hồi của hành động đã chọn.

**Đề xuất 8 — Thêm hình bốn khung liên tiếp. Đã thực hiện đầy đủ.**

Cách hiện khung cuối trước rồi bổ sung lịch sử quan sát rất phù hợp với sinh viên lần đầu học.

Việc không vẽ mũi tên hướng chuyển động cũng đúng. Sinh viên phải tự suy luận từ dữ liệu quan sát.

### Liên kết giữa các mạch và bài toán con

**Đã thực hiện một phần.**

`L01-5-03` đã đưa yêu cầu xác định phần thưởng khi học xuống cuối, đúng với đề xuất nối sang mạch 6. Tuy nhiên, mối liên hệ giữa sở thích con người và việc học bộ chấm vẫn còn gián tiếp. Lý do cần thử các hành động khác nhau cũng chưa hiện rõ trong dữ kiện của đề.

---

## 4. Những điểm còn cần sửa

### 4.1. `L01-5-02` — Sinh viên phải đoán quy tắc trước khi trả lời

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Mạch dẫn dắt, Liên kết ví dụ–toán.**

Đây là điểm nên sửa trước tiên.

Theo thứ tự hiện dần hiện tại, sinh viên nhìn thấy hai mức tăng \(+10\), \(+200\) và khối “cắt thưởng khi học”, sau đó được hỏi:

> Sau khi cắt, phần thưởng còn phân biệt hai mức tăng?

Từ tên thao tác, sinh viên chưa biết ngưỡng cắt. Chẳng hạn, nếu cắt ở mức 100 thì hai kết quả vẫn khác nhau.

Do đó, sinh viên trả lời đúng trước khi hiện kết quả có thể chỉ vì đoán được ý người giảng.

#### Đề xuất

Giữ nguyên bảng và hình hai hàng. Bổ sung quy tắc ngắn ngay trong khối ở giữa.

**Hình dự kiến**

- Bên trái gồm hai hàng \(+10\) và \(+200\), mang nhãn “Mức đổi điểm”.
- Ở giữa là khối “Cắt thưởng khi học”, bên trong có ba dòng ngắn “Dương → +1”, “Âm → −1”, “Không đổi → 0”.
- Bên phải là hai ô kết quả, ban đầu để trống.
- Khi hiện đáp án, cùng xuất hiện hai số \(+1\) và một vòng khoanh chung.

Các dòng trong khối dùng nhãn ngắn, giữ kích thước chữ theo chuẩn của deck.

Có thể giữ nguyên câu hỏi hiện tại. Khi đã thấy quy tắc, sinh viên thực sự có thể tự suy ra câu trả lời.

Một phương án khác là hiện luôn hai kết quả rồi hỏi theo chiều ngược lại:

> **Câu hỏi:** Chỉ biết phần thưởng là \(+1\), có suy ra mức tăng điểm không?

> **Lời giải:** Không. Khi đánh giá, giữ điểm gốc.

Tôi ưu tiên phương án hỏi ngược nếu thời lượng dành cho trang ngắn. Nó kiểm tra trực tiếp việc hiểu thông tin nào đã mất.

Cả hai phương án đều chỉ cần một hộp “Câu hỏi:”.

### 4.2. `L01-5-01`, `L01-5-02` — Chưa thấy sở thích con người trở thành điểm chấm như thế nào

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.**

`L01-5-00` giới thiệu phần thưởng học từ sở thích con người. `L01-5-01` có bộ chấm. `L01-5-02` có hàng InstructGPT với nguồn “sở thích người”.

Sinh viên phải tự nối ba thông tin này.

Một cách hiểu sai có thể xảy ra là mỗi lần mô hình ngôn ngữ trả lời, một người trực tiếp đọc và cho điểm.

Tình huống 01.5 trong `ghi-chu.md` đã cung cấp đúng chi tiết cần thiết để tránh nhầm lẫn này. Bộ chấm học từ những so sánh câu trả lời của con người.

#### Đề xuất sửa `L01-5-01`

Giữ nguyên bố cục hình. Thay phần chữ ngoài hình bằng ba câu sau, hiện ở các thời điểm tương ứng.

> Tác tử không điều khiển cách chấm.
>
> Bộ chấm học từ cách con người so sánh câu trả lời.
>
> Lượt kết thúc, lợi tức bằng phần thưởng duy nhất.

Phương án này khoảng 29 âm tiết, trong trần 30 của trang có hình theo cách đếm sơ bộ.

Trong hình, giữ hai đường thông tin phân biệt.

- Đường tương tác chính gồm câu lệnh, câu trả lời, điểm chấm.
- Nếu cần minh họa nguồn của bộ chấm, dùng một mũi tên nét đứt ngắn từ ô “So sánh của người” tới bộ chấm, ghi “học từ”.

Đường nét đứt giúp sinh viên phân biệt dữ liệu dùng để học bộ chấm với phản hồi mà tác tử nhận trong một lượt.

Từ hình này, sinh viên có thể tự nêu bài toán con phù hợp với H7 trong §6.4 của ghi chú. Khi khó viết trực tiếp một tiêu chí đánh giá thành số, làm thế nào học cách cho điểm từ lựa chọn của con người?

Không cần đưa quy trình huấn luyện InstructGPT lên trang.

### 4.3. `L01-5-02` — Một số ô trong bảng chưa cùng mức diễn đạt

**Tiêu chí bị trừ — Trực quan hóa, Hiểu trực quan thuật toán.**

Bảng đang có ba kiểu diễn đạt trong cột nguồn.

- “Kết quả ván” và “điểm trò chơi” là thông tin quan sát được.
- “Khách hàng” là chủ thể cung cấp phản hồi.
- “Sở thích người” là căn cứ để học cách đánh giá.

Riêng hàng quảng cáo dễ khiến sinh viên nhầm giữa môi trường và nguồn phần thưởng. Khách hàng thuộc môi trường, còn việc bấm hay không bấm mới là sự kiện được dùng để cho điểm.

Ngoài ra, hàng DQN ghi “đổi điểm” trong cột phần thưởng, trong khi hình bên dưới lại cho thấy phần thưởng khi học đã qua xử lý.

#### Đề xuất

Giữ bảng ba cột, năm hàng, sửa một số ô.

- `L01-5-02`, tiêu đề cột thứ hai đổi thành **Nguồn** để tiết kiệm chữ.
- Hàng quảng cáo dùng “lượt bấm” và “bấm 1, không bấm 0”.
- Hàng InstructGPT dùng “sở thích con người” và “điểm chấm”.
- Hàng DQN dùng “điểm trò chơi” và “theo dấu” nếu hình đã nêu đủ quy tắc cắt.

Về hình thức, dùng chung nền nhạt cho hai ô “kết quả ván”, đồng thời làm nổi hai kết quả thua \(0\) và \(-1\) bằng đường viền hoặc đánh dấu dưới số.

Như vậy, sinh viên nhìn ra hai phép so sánh khác nhau ngay trên cùng một trang.

- Cùng kết quả thực tế nhưng có thể chọn phần thưởng khác nhau.
- Kết quả thực tế khác nhau nhưng có thể nhận cùng phần thưởng.

Hai chiều đối chiếu này là phần có giá trị nhất của bảng.

### 4.4. `L01-5-03` — Dữ kiện chưa giải thích đầy đủ nhu cầu thử lệnh khác

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán.**

Câu “không mô phỏng trước” đủ để sinh viên vận dụng phân loại có mô hình và phi mô hình đã học.

Tuy nhiên, câu tiếp theo hỏi vì sao cần thử lệnh khác. Sinh viên cần nhận ra rằng phản hồi sau khi thực hiện một lệnh chỉ đánh giá lệnh vừa chọn. Nó chưa cho biết kết quả của các lệnh còn lại.

Đó chính là lý do dẫn đến nhu cầu thăm dò trong H3 của ghi chú.

#### Đề xuất sửa mặt trang

> Trình giả lập trả ảnh và mức đổi điểm cho lệnh đã chọn. DQN ghép bốn ảnh, chọn lệnh, không mô phỏng trước.
>
> (a) Một ảnh thiếu gì so với trạng thái? Ghép ảnh giúp gì?
>
> (b) Có mô hình hay phi mô hình? Vì sao cần thử lệnh khác?
>
> (c) Đâu là quan sát? Nêu bốn thành phần khi học.

Phương án này khoảng 58 âm tiết theo cách đếm sơ bộ, nằm trong trần 60 của trang bài tập không có lời giải.

Cụm “cho lệnh đã chọn” là thay đổi quan trọng nhất. Nó cung cấp dữ kiện để sinh viên suy luận mà vẫn giữ nguyên nhiệm vụ giải bài tập.

### 4.5. `L01-5-01` → `L01-5-03` — Bốn thành phần cần được nhận diện nhất quán

**Tiêu chí bị trừ — Ý đồ của mạch, Mạch dẫn dắt.**

Mục tiêu M7 yêu cầu mô tả một ứng dụng bằng bốn thành phần gồm tác tử, môi trường, hành động và phần thưởng.

`L01-5-01` làm mẫu theo bốn thành phần. Đến `L01-5-03`, câu (c) yêu cầu xác định năm đối tượng, trong đó có thêm quan sát.

Yêu cầu xác định quan sát hoàn toàn phù hợp với Bài tập 01.12. Tuy nhiên, sinh viên mới học có thể thắc mắc vì sao vừa học bốn thành phần mà khi làm bài lại phải tìm năm.

#### Đề xuất

Ở `L01-5-01`, bảo đảm các nhãn vai trò xuất hiện trực tiếp trên hình.

- Khối “Tác tử” chứa mô hình ngôn ngữ.
- Khối “Môi trường” chứa câu lệnh và bộ chấm.
- Mũi tên hành động mang nhãn “Câu trả lời”.
- Mũi tên phần thưởng mang nhãn “Điểm chấm \(R_1\)”.
- Mũi tên câu lệnh ghi thêm vai trò “Quan sát”.

Có thể dùng cùng kiểu đường viền hoặc cùng cách đặt tên cho bốn thành phần mà sinh viên cần nhận diện.

Ở `L01-5-03`, dùng câu (c) đã đề xuất ở trên để tách yêu cầu nhận diện quan sát khỏi yêu cầu nêu bốn thành phần.

Cách này giữ nguyên nội dung bài tập, đồng thời làm rõ tiêu chí hoàn thành M7.

### 4.6. `L01-5-01` — Còn thiếu một dòng kiểm tra bằng số

**Tiêu chí bị trừ — Liên kết ví dụ–toán.**

Bản sửa hiện tại đã đủ để hiểu từng thành phần trong \(G_0=R_1\). Điểm còn thiếu so với mốc 9 là một kết quả thay số có căn cứ từ ví dụ.

Không nên tự đặt InstructGPT nhận một điểm cụ thể vì Tình huống 01.5 không cung cấp con số đó.

#### Đề xuất

Nếu cần hoàn thiện tiêu chí này, sau khi hình InstructGPT đã hiện đủ, cho hiện một dòng kết quả nhỏ từ chính ví dụ chung ở mạch 3.

> **Nhắc lại:** Ván thua một bước.

\[
G_0=R_1=0.
\]

Ghi chú §3 đã có ván X 1, O 9 với đúng kết quả này. Đây là một lần dùng lại ví dụ chung, không phải một ví dụ tính tay mới.

Nếu dùng đồng thời phương án bổ sung nguồn học của bộ chấm ở mục 4.2, nên chuyển thông tin về so sánh của con người thành nhãn ngắn trên hình để dành dung lượng cho dòng nhắc lại.

Đây là tinh chỉnh có mức ưu tiên thấp hơn các mục 4.1, 4.2 và 4.4.

---

## 5. Mạch dẫn dắt và trình tự

### 5.1. Trình tự chung đã phù hợp

Chuỗi trang hiện tại phù hợp với vai trò của mạch ứng dụng trong một bài khái niệm.

- `L01-5-00` xác định phạm vi kiến thức.
- `L01-5-01` làm mẫu việc phân tích một ứng dụng.
- `L01-5-02` mở rộng sang năm hệ thống và đặt vấn đề lựa chọn phần thưởng.
- `L01-5-03` yêu cầu vận dụng độc lập.

So với bản trước, không còn chỗ chuyển đột ngột lớn giữa các trang.

Mạch đã có một hộp “Câu hỏi:” ở `L01-5-02` và một trang bài tập cuối mạch. Không có căn cứ để yêu cầu thêm vòng thuật toán, trang cài đặt hay chứng minh hội tụ.

### 5.2. Hai chỗ chuyển còn có thể làm tốt hơn

**`L01-5-02` — Mạch dẫn dắt.** Trình tự đặt câu hỏi trước khi cho biết quy tắc cắt khiến sinh viên chưa đủ dữ kiện để thực hiện yêu cầu. Cách sửa ở mục 4.1 giải quyết trực tiếp vấn đề này.

**`L01-5-03` → `L01-6-01` — Mạch dẫn dắt.** Bản sửa đã đưa phần thưởng xuống cuối bài tập, nhưng sinh viên vẫn có thể kết thúc mạch bằng việc liệt kê thành phần mà chưa quay lại vấn đề người thiết kế lựa chọn con số nào để học.

Có thể dùng một phương án khác cho câu (c) của `L01-5-03` nếu muốn ưu tiên liên kết sang mạch 6.

> (c) Nêu bốn thành phần. Phân biệt phần thưởng khi học với điểm đánh giá.

Khi đó, chuyển yêu cầu về quan sát vào câu (a).

> (a) Quan sát là gì? Một ảnh thiếu gì? Ghép ảnh giúp gì?

Giữ phần dữ kiện và câu (b) như mục 4.4, đồng thời rút gọn một vài từ khi dựng để bảo đảm trần 60.

Phương án này giúp sinh viên mang theo đúng vấn đề mà `L01-6-01` mở ra bằng câu “Mục tiêu bằng lời; tác tử nhận số.”

Không cần đưa phát biểu giả thuyết phần thưởng sang mạch 5.

## 6. Từ khái niệm đến bài toán con

Đối chiếu với §6.4 của `ghi-chu.md`, mạch 5 hiện có năm cơ hội dẫn sinh viên đến các câu hỏi của học phần.

1. **`L01-5-01` — Ranh giới tác tử và môi trường.** Thành phần nào tác tử quyết định được, thành phần nào thuộc quy luật phản hồi bên ngoài? Bản sửa đã thể hiện tốt căn cứ này.

2. **`L01-5-01` — Học phần thưởng từ sở thích.** Khi khó viết tiêu chí đánh giá câu trả lời thành số, có thể dùng so sánh của con người để học cách chấm như thế nào? Đây là liên hệ với H7, hiện còn thiếu một mắt xích.

3. **`L01-5-02` — Lựa chọn phần thưởng.** Khi hai mức tăng điểm khác nhau cho cùng một phần thưởng, tối ưu phần thưởng đó có còn phục vụ mục tiêu ban đầu không? Hình mới đã tạo được nhu cầu đặt câu hỏi này.

4. **`L01-5-03` — Quan sát và lịch sử.** Khi một ảnh chưa đủ thông tin, tác tử cần giữ lại những gì từ các quan sát trước? Dải bốn khung hình đã tạo điều kiện rất tốt để sinh viên tự phát hiện vấn đề.

5. **`L01-5-03` — Học từ kinh nghiệm.** Nếu mỗi lần chỉ nhận được phản hồi của một lệnh đã thực hiện, làm thế nào biết các lệnh chưa thử có tốt hơn không? Đây là liên hệ với H3, cần bổ sung căn cứ ngắn trong đề bài.

Các liên hệ trên dùng để đánh giá mức độ chuẩn bị của mạch 5. Việc hệ thống hóa các hệ quả và các phần của học phần vẫn thuộc mạch 6.

## 7. Thứ tự ưu tiên khi dựng trang chiếu

### Nên sửa trước khi dựng

1. **`L01-5-02`** — Cho sinh viên biết quy tắc cắt thưởng trước khi yêu cầu suy ra kết quả, hoặc chuyển sang câu hỏi suy ngược.
2. **`L01-5-01`** — Làm rõ bộ chấm học từ so sánh câu trả lời của con người.
3. **`L01-5-03`** — Bổ sung cụm “cho lệnh đã chọn” và phân biệt yêu cầu nhận diện quan sát với bốn thành phần của M7.

### Nên tinh chỉnh khi dựng hình

4. **`L01-5-02`** — Làm nổi hai cách mã hóa kết quả thua, chuẩn hóa cột nguồn và liên kết hàng DQN với hình cắt thưởng.
5. **`L01-5-01`** — Bảo đảm hình có tên vai trò của bốn thành phần và cân nhắc dùng lại kết quả ván thua một bước.
6. **`L01-5-03`** — Giữ khung cuối ở nguyên vị trí bên phải khi ba khung trước xuất hiện. Như vậy, sinh viên luôn có một vị trí cố định để đối chiếu. Không vẽ mũi tên hướng bóng.

Có thể phân bổ sáu phút như sau.

- `L01-5-00` — 15 giây.
- `L01-5-01` — 1 phút 45 giây.
- `L01-5-02` — 2 phút, gồm thời gian suy nghĩ trước khi hiện đáp án.
- `L01-5-03` — 2 phút.

Đánh giá trên dựa vào đặc tả storyboard. Tôi chưa có bản SVG và HTML đã dựng để kiểm tra trực tiếp độ dễ đọc, thứ tự hiện dần và mật độ bằng `deck_lint.py`. Các số đếm của phương án thay chữ là ước tính.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào chỉ có thể khắc phục bằng cách vi phạm luật cố định của học phần.

Việc ba hệ thống trong bảng `L01-5-02` chưa được mô tả đủ bốn thành phần cũng không bị trừ điểm riêng. Mục tiêu M7 yêu cầu sinh viên mô tả được một ứng dụng thực tế. Một trường hợp làm mẫu và một trường hợp vận dụng độc lập đã phù hợp với phạm vi sáu phút của mạch.

## 9. Bảng điểm

Điểm dành cho **bản storyboard sau chỉnh sửa hiện tại**, trước khi áp dụng các đề xuất mới. Cả bảy tiêu chí đều tiến bộ so với lần trước. Mạch chưa đạt điều kiện tất cả tiêu chí từ 9 trở lên.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. Sinh viên kể được mục đích và lý do cần xem xét cách chọn phần thưởng, còn phải tự nối bốn thành phần ở `L01-5-01` với năm đối tượng được hỏi ở `L01-5-03`. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9. Đã giải thích được ranh giới tác tử–môi trường và tác dụng của ghép ảnh, còn thiếu cách bộ chấm học từ sở thích và quy tắc cắt thưởng ở `L01-5-01`, `L01-5-02`. |
| Mạch dẫn dắt | 8,5 | Mốc 8–9. Chuỗi làm mẫu, so sánh, vận dụng đã liền mạch hơn, còn một chỗ hỏi trước khi cung cấp đủ dữ kiện ở `L01-5-02` và điểm nối sang mạch 6 có thể rõ hơn. |
| Trực quan hóa | 9 | Mốc 9. Vòng tương tác, phép cắt thưởng và lịch sử quan sát đều được thể hiện bằng hình mang ý chính ở `L01-5-01` đến `L01-5-03`, các góp ý còn lại chủ yếu về nhãn và điểm nhấn. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8–9. Hai đại lượng của công thức lợi tức đã gắn đúng với hình, còn thiếu dòng thay số ở `L01-5-01` và căn cứ tự tính kết quả cắt thưởng ở `L01-5-02`. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8–9. Dấu kết thúc lượt, hai đầu ra bằng nhau và dải ảnh đều cung cấp lý do trực quan, còn thiếu căn cứ trực tiếp cho nhu cầu thử lệnh khác ở `L01-5-03`. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. Đã mở được vấn đề thiết kế phần thưởng và sử dụng lịch sử quan sát, nhưng nhu cầu học bộ chấm từ sở thích và thử hành động khác còn phải suy thêm ở `L01-5-01`, `L01-5-03`. |
