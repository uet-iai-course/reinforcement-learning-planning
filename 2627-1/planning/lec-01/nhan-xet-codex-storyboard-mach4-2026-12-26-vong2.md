# Nhận xét của Codex: storyboard mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 18 trang (L01-4-01, L01-4-00, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-1-02, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-2-05, L01-4-12, L01-4-11, L01-4-13, L01-4-14, L01-4-15).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach4-2026-12-26-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,43).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Nhận xét storyboard sau chỉnh sửa — Bài 01, mạch 4

**Chính sách, hàm giá trị và mô hình**

## 1. Kể lại như sinh viên

Phần này chỉ dựa vào nội dung “Mặt trang” và mô tả hình dự kiến của 16 trang trong `storyboard-mach.md`.

### 1.1. Ý đồ của phần này

Em biết lợi tức của một ván sau khi chơi xong, nhưng lại phải chọn nước trước khi biết kết quả. Vì vậy, em cần một quy tắc chọn nước, một cách đánh giá triển vọng của thế cờ dưới quy tắc đó và một cách dự báo đối thủ sẽ phản ứng thế nào. Phần này đi từ ba quy tắc chơi Tic-tac-toe đến việc tính trước nước tốt nhất, rồi cho thấy dự báo sai về đối thủ có thể khiến em chọn nước kém hơn.

### 1.2. Kể lại từng khái niệm và cách sử dụng

Bài này không có thuật toán. Em kể lại các khái niệm, cách sử dụng chúng và lý do cần từng khái niệm.

#### Chính sách — `L01-4-01` đến `L01-4-04`

**Ý tưởng.** Chính sách cho biết ở mỗi trạng thái chưa kết thúc, tác tử chọn từng hành động hợp lệ với xác suất bao nhiêu.

Khi đến lượt X, em xác định các ô trống, xem quy tắc đang dùng, rồi chọn nước theo các xác suất mà quy tắc quy định.

Ở thế cờ \(q\), ô 6 giúp X thắng ngay, còn ô 9 chặn đường thắng của O.

- \(\pi_u\) chọn đều hai ô.
- \(\pi_w\) chọn ô 6 vì đây là nước thắng duy nhất. Nếu có nhiều nước thắng thì chọn đều giữa chúng.
- \(\pi_d\) ưu tiên thắng, tiếp đến là chặn, rồi chọn ô nhỏ.

Ba quy tắc này giúp X quyết định trước khi biết lợi tức của ván.

Em kiểm tra một quy tắc bằng cách xem nó có xác định được từ trạng thái hiện tại không, có chọn đúng hành động hợp lệ không, các xác suất có không âm và cộng thành 1 không.

Các phi ví dụ ở `L01-4-03` vi phạm những điều kiện khác nhau.

- Đánh ô 5 sai vì ô đó đã có quân.
- Cho cả hai ô xác suất 0,6 sai vì tổng bằng 1,2.
- Đánh ô mà O định đánh đòi hỏi thông tin chưa biết về ý định của O.

Chính sách tất định luôn chọn chắc chắn một hành động ở mỗi trạng thái. Nó vẫn biểu diễn được bằng phân phối xác suất, nên thuộc tập chính sách ngẫu nhiên.

Ở \(q\), cả \(\pi_w\) và \(\pi_d\) đều chọn chắc chắn ô 6. Sang \(p\), \(\pi_w\) chia đều xác suất cho bốn ô, còn \(\pi_d\) chọn chắc chắn ô 9. Chỉ cần gặp \(p\) là em biết \(\pi_w\) không phải chính sách tất định.

**Chỗ em còn vướng**

- Vì sao ở \(p\), \(\pi_d\) chọn ô 9 trong khi hình lại ghi “ưu tiên ô nhỏ” — **không rút ra được từ trang chiếu** `L01-4-04` nếu chỉ nhìn hai bảng xác suất và nhãn dự kiến.
- Quy tắc chọn ô nhỏ được áp dụng thế nào khi có nhiều nước cùng thắng hoặc cùng chặn — **không rút ra được từ trang chiếu** `L01-4-01`, `L01-4-04` một cách chắc chắn.

#### Hàm giá trị — `L01-4-05` đến `L01-4-08`

**Ý tưởng.** Giá trị cho biết từ một trạng thái, tác tử có thể kỳ vọng nhận được bao nhiêu lợi tức nếu tiếp tục theo một chính sách xác định.

Cùng một thế cờ có thể cho những kết quả khác nhau. Để đánh giá nó trước khi chơi, em làm như sau.

- Cố định chính sách và luật của môi trường.
- Liệt kê những diễn biến có thể xảy ra từ thế cờ đang xét.
- Xác định xác suất và lợi tức của từng diễn biến.
- Nhân mỗi lợi tức với xác suất tương ứng rồi cộng lại.

Ở \(q\), X đánh ô 6 thì thắng và nhận lợi tức 1. X đánh ô 9 thì O đánh ô 6, ván hòa và lợi tức bằng 0.

Chính sách chọn đều cho giá trị một nửa. Hai chính sách chọn chắc chắn ô 6 cho giá trị bằng 1.

Em hiểu vì sao không ván nào có lợi tức bằng một nửa mà giá trị vẫn có thể bằng một nửa. Giá trị tổng hợp nhiều diễn biến theo xác suất của chúng.

Hai phi ví dụ ở `L01-4-08` giúp kiểm tra định nghĩa.

- Nói “giá trị của \(q\) là một nửa” còn thiếu chính sách đang xét.
- Phần thưởng bằng 0 ngay sau nước 4 chỉ đánh giá một bước. Ván đó vẫn có thể kết thúc với lợi tức bằng 1.

Ở ví dụ robot, robot gặp ô sạch thì đi sang phải, gặp ô bẩn thì hút. Mỗi lần đi mất 0,1 nên càng gần ô có rác thì giá trị càng cao. Bốn ô có giá trị lần lượt là 0,7, 0,8, 0,9 và 1.

**Chỗ em còn vướng**

- Khoản thưởng nào tạo ra giá trị 1 ở ô cuối và các con số trên hình đang xét robot bắt đầu ở điều kiện nào — **không rút ra được từ trang chiếu** `L01-4-08` nếu không nhớ ví dụ robot ở mạch trước.
- Vì sao việc liệt kê mọi diễn biến trở thành một giới hạn, và khi không liệt kê được thì lấy giá trị từ đâu — **không rút ra được từ trang chiếu** `L01-4-07`, `L01-4-08`.

#### Mô hình và lập kế hoạch — `L01-4-09` đến `L01-4-12`

**Ý tưởng.** Mô hình dự báo môi trường sẽ phản hồi thế nào sau một hành động. Lập kế hoạch sử dụng dự báo đó để so sánh các lựa chọn trước khi hành động thật.

Ở \(p\), em ấn định riêng từng nước đầu của X. Sau nước đó, O chọn đều giữa ba ô còn trống, rồi X tiếp tục theo \(\pi_w\).

Em đang đánh giá bốn lựa chọn đầu tiên khác nhau. Vì thế, cùng một thế cờ \(p\) có bốn kỳ vọng cần so sánh.

Với nước X 4:

- O đánh ô 1 thì X có thể thắng.
- O đánh ô 6 thì X không thắng.
- O đánh ô 9 thì O thắng.

Ba trường hợp có xác suất bằng nhau. Chỉ một trường hợp cho lợi tức 1, nên kỳ vọng sau nước 4 bằng một phần ba.

Làm tương tự với các nước còn lại, em có bốn kết quả.

- X 1 cho \(2/3\).
- X 4 cho \(1/3\).
- X 6 cho \(2/3\).
- X 9 cho \(1\).

X nên chọn ô 9 nếu muốn có kỳ vọng cao nhất theo những giả thiết đang dùng.

Em hiểu cụ thể mô hình làm gì qua hình `L01-4-10`. Từ bàn \(p\), em thử cho X đánh ô 4. Một khả năng là O đánh ô 1, đưa bàn cờ tới \(q\), phần thưởng bằng 0. Từ đó X đánh ô 6 và thắng, nên lợi tức từ đầu ván bằng 1.

Đoạn từ \(p\) tới \(q\) là phản hồi một bước. Phần đi tiếp tới khi thắng giải thích vì sao lợi tức khác phần thưởng vừa nhận.

Luật chơi cùng cách chơi của O là ví dụ về mô hình cho sẵn. Robot cũng có thể học dự báo từ những lần đã thử di chuyển.

Hàm giá trị và chính sách đều là phi ví dụ của mô hình. Hàm giá trị trả về lợi tức kỳ vọng, chính sách trả về phân phối hành động, còn mô hình phải dự báo phản hồi của môi trường.

Nếu X tưởng O luôn đánh ô nhỏ nhất, cả bốn nước đều có vẻ dẫn tới thắng. Khi các kỳ vọng bằng nhau, X chọn ô 1. Nhưng O thật có thể đánh ô 9 và thắng, nên kỳ vọng thật sau nước 1 chỉ bằng hai phần ba, thấp hơn kỳ vọng sau nước 9.

Em hiểu vì sao mô hình sai **có thể** dẫn tới lựa chọn kém hơn.

**Chỗ em còn vướng**

- Tại sao sau X 4, O 6 thì mọi cách chơi tiếp của X đều không thắng — **không rút ra được từ trang chiếu** `L01-4-09` ngay khi đọc cây. Hình cho kết quả “X không thắng” nhưng chưa cho đường đi tới kết quả đó.
- Sau X 6, O 1, liệu X 4 có phải nước thắng duy nhất hay còn lựa chọn khác theo quy tắc chọn đều giữa các nước thắng — **không rút ra được từ trang chiếu** `L01-4-12` qua hàng dự báo hiện tại.
- Xác suất 0,9 của robot được học từ dữ liệu nào, và phần xác suất còn lại ứng với điều gì — **không rút ra được từ trang chiếu** `L01-4-11`.

#### Có mô hình và phi mô hình — `L01-4-13`

**Ý tưởng.** Có thể dùng dự báo về môi trường để xét trước các hành động, hoặc học trực tiếp từ những lần tương tác.

AlphaGo có mạng đề xuất nước, mạng đánh giá thế cờ và luật cờ vây để mô phỏng. DQN dùng mạng để đánh giá từng lệnh và chọn lệnh, học trực tiếp từ tương tác.

Em phân biệt hai cách qua việc có sử dụng mô hình để lập kế hoạch hay không.

#### Câu hỏi và bài tập — `L01-4-14`, `L01-4-15`

Em chọn B ở câu hỏi nhanh. Bảng ghi tỉ lệ thắng từ từng thế cờ dưới một chính sách xác định nên ước lượng giá trị. Bảng không cho biết trạng thái tiếp theo sau một hành động và cũng không cho biết xác suất chọn từng nước.

Ở bài tập, người chơi tham lam luôn chọn nước đang được đánh giá cao nhất. Người chơi thăm dò đôi khi thử nước khác nên có cơ hội quan sát kết quả của những nước ban đầu bị đánh giá thấp.

Em thấy vì sao người chơi tham lam có thể bỏ sót một nước tốt.

Tuy nhiên:

- Cách chuyển từ ước lượng cho từng thế cờ sang việc so sánh từng nước đi — **không rút ra được từ trang chiếu** `L01-4-15`.
- Có thể kết luận chung rằng người chơi tham lam luôn học tốt hơn hay luôn học kém hơn hay không — **không rút ra được từ trang chiếu** `L01-4-15` với những dữ kiện hiện có.

### 1.3. Kể lại các công thức chính bằng lời

#### Điều kiện của chính sách — `L01-4-02`, `L01-4-03`

\[
\pi(a\mid s)\geq 0\quad \forall a\in\mathcal A(s),
\qquad
\sum_{a\in\mathcal A(s)}\pi(a\mid s)=1.
\]

- \(s\) là trạng thái đang xét.
- \(\mathcal A(s)\) là tập hành động hợp lệ tại trạng thái đó.
- \(a\) là một hành động trong tập.
- \(\pi(a\mid s)\) là xác suất chọn hành động ấy khi đang ở trạng thái đó.

Em kiểm tra từng xác suất có không âm không, rồi cộng tất cả xác suất của các hành động hợp lệ. Tổng phải bằng 1.

Ở \(q\), hai xác suất một nửa đạt yêu cầu. Hai xác suất 0,6 không đạt vì cộng thành 1,2.

#### Chính sách tất định dưới dạng phân phối — `L01-4-04`

\[
\pi(a\mid s)=
\begin{cases}
1,&a=\pi(s),\\
0,&a\ne\pi(s).
\end{cases}
\]

\(\pi(s)\) là hành động mà quy tắc tất định chọn ở trạng thái \(s\).

Hành động đó nhận toàn bộ xác suất. Các hành động khác nhận xác suất 0.

Với \(\pi_d\), ở \(q\) ô 6 nhận xác suất 1, còn ở \(p\) ô 9 nhận xác suất 1. Với \(\pi_w\), hàng ở \(p\) có bốn xác suất một phần tư, nên không thỏa điều kiện tất định trên mọi trạng thái.

#### Giá trị của trạng thái — `L01-4-06`, `L01-4-07`

\[
v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s].
\]

- \(S_t=s\) xác định trạng thái bắt đầu đánh giá.
- \(G_t\) là lợi tức từ thời điểm đó tới cuối lượt.
- \(\pi\) cho biết X tiếp tục chọn hành động theo quy tắc nào.
- Phép kỳ vọng lấy trung bình lợi tức theo xác suất của các diễn biến.
- \(v_\pi(s)\) là kết quả dùng để đánh giá trạng thái dưới chính sách đang xét.

Với chính sách chọn đều ở \(q\):

\[
\tfrac12\cdot1+\tfrac12\cdot0=\tfrac12.
\]

Trong mỗi tích, thừa số thứ nhất là xác suất đi theo nhánh, thừa số thứ hai là lợi tức ở cuối nhánh.

Đổi sang \(\pi_w\) hoặc \(\pi_d\), xác suất hai nhánh thành 1 và 0. Lợi tức ở hai lá vẫn giữ nguyên.

\[
1\cdot1+0\cdot0=1.
\]

Em dùng kết quả để so sánh các chính sách ở cùng một thế cờ.

#### Bốn kỳ vọng sau từng nước — `L01-4-09`

Trang này trình bày phép tính bằng cây.

Em giữ cố định nước đầu của X, lấy lợi tức ứng với từng nước trả lời của O, nhân với xác suất O chọn nước đó rồi cộng lại.

Ở hàng X 4, ba nhánh có cùng xác suất một phần ba và lợi tức lần lượt là 1, 0, 0. Kết quả bằng một phần ba.

Em hiểu xác suất của O tham gia vào phép lấy kỳ vọng ở đâu. Em vẫn phải chấp nhận kết quả của nhánh O 6 trước khi biết vì sao nó bằng 0.

#### Đầu vào và đầu ra của mô hình — `L01-4-10`

\[
(S_t,A_t)\longrightarrow(S_{t+1},R_{t+1}).
\]

- \(S_t\) là trạng thái hiện tại, ở ví dụ này là \(p\).
- \(A_t\) là hành động dự định thực hiện, ở đây là X đánh ô 4.
- \(S_{t+1}\) là trạng thái kế tiếp, ở nhánh O đánh ô 1 là \(q\).
- \(R_{t+1}\) là phần thưởng của chuyển đó, bằng 0.

Nhánh này có xác suất một phần ba. Sau khi tới \(q\), X còn có thể đánh ô 6 và thắng.

Em dùng các dự báo một bước để xét những diễn biến có thể xảy ra và so sánh các lựa chọn ban đầu.

---

## 2. Nhận xét tổng thể sau khi đối chiếu nguồn

**Bản chỉnh sửa đã tiến bộ rõ rệt, đặc biệt ở đoạn từ hàm giá trị sang mô hình.** Ba chỗ khó nhất của bản trước đã được xử lý khá tốt bằng hình và điều kiện của ví dụ.

- `L01-4-09` giải thích được vì sao có bốn kỳ vọng ở cùng một thế cờ.
- `L01-4-10` cho thấy đầy đủ một phản hồi của môi trường và phân biệt được phần thưởng với lợi tức.
- `L01-4-12` cho thấy mô hình sai tạo ra lựa chọn kém hơn bằng cách nào.

Sau khi đối chiếu `ghi-chu.md` mục 4.1–4.3, tôi cũng kiểm tra độc lập cả 12 nhánh trả lời của O ở \(p\). Các kỳ vọng tại `L01-4-07`, `L01-4-09` và `L01-4-12` đều đúng.

Điểm còn thiếu chủ yếu nằm ở **khả năng tự giải thích các kết quả trung gian**. Sinh viên đã đi được từ định nghĩa tới phần lớn các con số, nhưng một số nhánh trên cây vẫn kết thúc bằng kết luận mà hình chưa giải thích.

Toàn bài đã ở trần 72 trang. Những đề xuất dưới đây giữ nguyên 16 trang và 28 phút của mạch 4.

## 3. Đối chiếu với nhận xét lần trước

### 3.1. Năm đề xuất ưu tiên cao nhất

#### `L01-4-09` — Phân biệt giá trị trạng thái và kỳ vọng sau một nước

**Đã thực hiện tốt.**

Câu “Ở \(p\), cố định riêng từng nước đầu của X”, vạch phân cách và hai nhãn “nước đã chọn”, “kỳ vọng sau nước” giải quyết đúng nhầm lẫn mà nhận xét trước nêu.

Dòng “O chọn đều, X chơi tiếp theo \(\pi_w\)” cũng xác định được phần diễn biến nào còn ngẫu nhiên.

Đây là một trong những sửa đổi có tác dụng lớn nhất. Không cần thêm ký hiệu hàm giá trị hành động.

Điểm còn lại là hình chưa giải thích hết các lá của cây, đặc biệt nhánh X 4, O 6.

#### `L01-4-10` — Vẽ phản hồi một bước trên ván cờ đã học

**Đã thực hiện rất tốt.**

Bản sửa có đủ bàn \(p\), nước X 4, nhánh O 1 với xác suất \(1/3\), bàn \(q\), phần thưởng \(R_1=0\), và phần đi tiếp tới \(G_0=1\) nằm ngoài khung.

Khung “một bước” có giá trị sư phạm đặc biệt. Sinh viên nhìn thấy ranh giới giữa đối tượng mà mô hình dự báo và đối tượng mà hàm giá trị đánh giá.

Việc chuyển định nghĩa lập kế hoạch sang `L01-4-12` cũng hợp lý. Trang này được tập trung vào đúng một khái niệm.

**Nên giữ nguyên thiết kế về nội dung.**

#### `L01-4-12` — Hiện các nước trả lời mà mô hình sai dự báo

**Đã thực hiện tốt, còn một chi tiết cần sửa.**

Bốn hàng đã có diễn biến cụ thể, nhánh O 9 bị bỏ sót được vẽ lại, nước X 1 được tô và nước X 9 được đánh dấu là tốt nhất trước O thật.

Câu kết “Mô hình sai có thể khiến X chọn kém hơn” chính xác hơn cách nói ở bản trước.

Tuy nhiên, hàng X 6, O 1 đã bỏ mất khả năng X 9 cũng thắng. Chi tiết này liên quan trực tiếp tới định nghĩa \(\pi_w\).

#### `L01-4-14` — Làm cho câu hỏi nhanh có một đáp án xác định

**Đã thực hiện rất tốt.**

Đề đã xác định bảng ghi theo từng thế cờ và X chơi theo \(\pi_w\). Từ “tỉ lệ thắng” cùng đáp án “ước lượng giá trị” cũng phù hợp hơn với cách hiểu bảng thu được từ dữ liệu.

Lời giải nêu căn cứ chọn B. Hiệu ứng làm mờ A và C phân biệt đúng ba loại đầu ra.

Có thể tinh chỉnh bằng cách đổi “tỉ lệ thắng” thành “tỉ lệ thắng qua các ván đã chơi” nếu còn chỗ, nhưng đây không còn là thiếu sót đáng kể.

#### `L01-4-15` — Đưa hành vi thăm dò lên mặt trang

**Đã thực hiện một phần.**

Sinh viên đã biết người chơi thăm dò đôi khi thử nước khác. Câu (b) cũng đưa ra một tình huống cụ thể hơn bản cũ.

Hai vấn đề của nhận xét trước vẫn còn.

- Đề cho ước lượng của từng thế cờ nhưng lại yêu cầu chọn nước có ước lượng cao nhất.
- Câu (a) vẫn hỏi chung “học tốt hơn hay kém hơn”, dễ dẫn đến tìm một kết luận tuyệt đối.

Đây là trang cần sửa nhiều nhất trong năm trang ưu tiên của vòng trước.

### 3.2. Những đề xuất chi tiết khác

**`L01-4-01`, `L01-4-03` — Đã thực hiện tốt.** Bàn \(q\) với đường thắng và đường chặn giúp tự dựng bảng. Cột “Hợp lệ ở \(q\)?” đã phân biệt kiểm tra một hàng với kiểm tra toàn bộ chính sách. Ba lý do loại phi ví dụ đều cụ thể.

**`L01-4-04` — Đã thực hiện phần lớn.** Thứ tự hiện hai bảng rồi mới đến hai tập lồng nhau rất tốt. Câu kết đã tránh được cách hiểu rằng \(q\) là trạng thái duy nhất mà \(\pi_w\) chọn chắc chắn. Nhãn “ưu tiên ô nhỏ” vẫn có thể gây hiểu nhầm khi đứng cạnh ô 9.

**`L01-4-05`, `L01-4-06` — Đã thực hiện tốt.** Câu mở nêu nhu cầu đánh giá trước khi đưa định nghĩa. Chú giải “trung bình theo xác suất” đã giải thích thao tác của kỳ vọng. Nhãn “Ví dụ.” cũng đúng quy định.

**`L01-4-07` — Đã thực hiện rất tốt.** Ba lớp xác suất thay nhau, mỗi lớp đi cùng một dòng tính, các lá giữ nguyên. Đây là cải thiện trực quan quan trọng so với bản trước.

**`L01-4-08` — Đã thực hiện phần lớn.** Dải bốn ô robot, chính sách và chi phí di chuyển đã có. Câu kết về xác suất thắng vẫn thiên về thông báo kết quả. Phi ví dụ còn có thể viết rõ nguyên nhân hơn.

**`L01-4-11` — Đã thực hiện phần lớn.** Hai phi ví dụ đã tách thành hai hàng theo loại đầu ra. Ví dụ robot học được vẫn thiếu dữ liệu sinh ra xác suất 0,9 và khả năng trượt.

**`L01-4-13` — Đã thực hiện tốt.** Các ô mô tả chức năng của từng thành phần. Hai dòng phân loại đã giúp nhận biết nguồn thông tin của phương pháp phi mô hình.

**`L01-4-07`, `L01-4-11`, `L01-4-15` — Đã cải thiện một phần liên kết với bài toán con.** Mạch đã nêu phép liệt kê, nguồn gốc của dự báo học được và hành vi thăm dò. Quan hệ giữa những điều này với khó khăn cần giải quyết tiếp theo vẫn còn khá ngầm.

## 4. Những chỗ cần sửa trước hết

### 4.1. Giải thích vì sao nhánh X 4, O 6 có lợi tức bằng 0

**Trang:** `L01-4-09`
**Tiêu chí bị trừ:** Trực quan hóa, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.

Đây là khoảng trống quan trọng nhất còn lại trong phép tính tay.

Hàng X 4 có ba nhánh:

- O 1 dẫn tới lợi tức 1.
- O 6 dẫn tới lợi tức 0, với nhãn “X không thắng”.
- O 9 dẫn tới lợi tức 0, với nhãn “O thắng”.

Nhánh giữa khó hiểu nhất vì ván chưa kết thúc ngay sau O 6.

Theo Ví dụ 01.9 của `ghi-chu.md`, khi đó còn hai khả năng:

- X đánh ô 1, O đánh ô 9 và thắng.
- X đánh ô 9, O đánh ô 1 và ván hòa.

Cả hai đều cho lợi tức 0. Vì thế không cần phân biệt xác suất giữa hai diễn biến này khi tính kỳ vọng ở hàng X 4.

**Đề xuất hình**

Giữ hàng X 4 là hàng đầu tiên hiện ra. Khi tới nhánh O 6, hiện thêm một lớp phóng riêng nhánh đó.

- Bên trái là bàn cờ sau X 4, O 6, chỉ còn ô 1 và ô 9.
- Nhánh trên ghi “X 1 → O 9 thắng”.
- Nhánh dưới ghi “X 9 → hòa”.
- Hai lá cùng ghi 0 và được gom về con số 0 đã có trên cây chính.

Sau đó thu lại lớp phóng và hiện ba hàng còn lại.

Có thể dùng chính vùng dành cho ba hàng chưa hiện để chứa hình giải thích. Không cần thêm trang hoặc thêm một phép tính tay.

Lợi ích của sửa đổi này vượt ra ngoài việc giải thích một con số. Sinh viên thấy rằng một nhánh của cây rút gọn có thể đại diện cho nhiều diễn biến cùng lợi tức.

### 4.2. Làm rõ thứ tự ưu tiên của chính sách tất định

**Trang:** `L01-4-01`, `L01-4-04`
**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Trực quan hóa.

Quy tắc của \(\pi_d\) trong ghi chú gồm hai ý riêng:

- Ưu tiên thắng, sau đó chặn, sau đó chọn ô nhỏ nhất.
- Khi nhiều ô cùng thỏa một mức ưu tiên thì chọn ô nhỏ nhất trong số đó.

Dòng “thắng, chặn, rồi ô nhỏ” mới truyền đạt tốt ý thứ nhất.

Đặc biệt, hình `L01-4-04` đặt nhãn “ưu tiên ô nhỏ” cạnh lựa chọn ô 9 ở \(p\). Trong khi đó bốn ô hợp lệ là 1, 4, 6, 9. Sinh viên có thể thấy hình tự mâu thuẫn.

**Đề xuất sửa hình `L01-4-04`**

Ở hàng \(\pi_d\) tại \(p\):

- Đánh dấu đường 7–8–9 của O bằng nét đứt trên bàn cờ nhỏ.
- Nối ô 9 với xác suất 1.
- Dùng nhãn “chặn O ở ô 9”.

Đưa quy tắc phá hòa lên phần mô tả chung của \(\pi_d\) bằng nhãn ngắn:

> Cùng ưu tiên, chọn ô nhỏ nhất.

Nhãn hiện tại nên được thay thế. Không cần cộng thêm cả hai câu vào phần văn bản của trang.

Khi đó sinh viên tự giải thích được cả hai hàng của \(\pi_d\): ở \(q\) chọn 6 vì thắng, ở \(p\) chọn 9 vì chặn.

### 4.3. Giữ đầy đủ hành vi của \(\pi_w\) trong mô hình sai

**Trang:** `L01-4-12`
**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.

Hàng X 6 hiện ghi:

> O 1, X 4 thắng.

Diễn biến này đúng. Tuy nhiên, sau X 6, O 1, X có **hai nước thắng ngay**.

- Ô 4 hoàn thành hàng 4–5–6.
- Ô 9 hoàn thành cột 3–6–9.

Theo \(\pi_w\), hai nước này phải được chọn đều.

Việc chỉ hiện X 4 có thể khiến sinh viên hiểu rằng mô hình sai đã làm cho mọi diễn biến trở thành tất định. Thực tế, giả thiết sai chỉ làm cho nước trả lời của O trở thành tất định. Chính sách của X vẫn có thể ngẫu nhiên.

**Đề xuất sửa hình**

Thay nội dung hàng X 6 bằng:

> O 1 → X 4 hoặc 9 thắng.

Nếu dùng hình nhánh, cho hai cạnh cùng dẫn tới lá 1, rồi gom về kỳ vọng 1.

Giữ nguyên bốn kết quả và quy tắc phá hòa.

Đồng thời, nên đặt hai nhãn cột ngắn, đủ để đọc hình độc lập:

- “O chọn ô nhỏ nhất”.
- “O chọn đều”.

Cách trình bày này còn giúp phân biệt hai quy tắc dễ lẫn: giả thiết về cách O chơi và quy tắc X dùng để phá hòa giữa các nước có cùng kỳ vọng.

### 4.4. Sửa bài tập để sinh viên suy luận từ dữ liệu có thể thu được

**Trang:** `L01-4-14` → `L01-4-15`
**Tiêu chí bị trừ:** Mạch dẫn dắt, Từ lý thuyết đến thuật toán.

Ở `L01-4-14`, sinh viên vừa xác định bảng tỉ lệ thắng theo từng thế cờ dưới một chính sách là ước lượng giá trị.

Sang `L01-4-15`, đề tiếp tục nói “X ước lượng xác suất thắng của từng thế cờ”, sau đó lại dùng “nước ước lượng cao nhất”.

Hai đối tượng này cần được nối với nhau. Đặc biệt, theo định nghĩa bài toán trong ghi chú, trạng thái kế tiếp của X còn phụ thuộc nước trả lời của O.

Ngoài ra, câu hỏi “học tốt hơn hay kém hơn” chưa xác định điều kiện so sánh. Người chơi tham lam có thể đã đánh giá đúng ngay từ đầu, hoặc tình cờ thu được đủ thông tin để thay đổi lựa chọn.

**Đề xuất thay mặt trang `L01-4-15`**

> X ước lượng xác suất thắng sau từng nước. O chơi cố định.
> X tham lam chọn nước có ước lượng cao nhất. X thăm dò đôi khi thử nước khác.
>
> a. Hai cách chơi thu được dữ liệu khác nhau thế nào?
> b. Khi nào X tham lam có thể bỏ sót nước tốt?

Đề này giữ chủ đề bài tập 01.14, không đưa lời giải lên mặt trang, không cần thêm thuật toán.

Quan trọng hơn, sinh viên có thể đi từ điều đã học đến một bài toán con thực sự: chính sách quyết định những kinh nghiệm mà tác tử có cơ hội thu được.

### 4.5. Cho thấy mô hình học được có nguồn gốc từ đâu

**Trang:** `L01-4-11`
**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán.

Dòng robot hiện cho biết từ ô 2, đi sang phải thì tới ô 3 với xác suất 0,9. Dòng kết cho biết dự báo được học từ những lần đã thử.

Hai thông tin này đã gần đủ. Phần thiếu là quan hệ cụ thể giữa chúng.

Theo Ví dụ 01.11 của ghi chú, robot có bánh xe đôi khi trượt. Trong 10 lần đi sang phải từ ô 2, robot tới ô 3 chín lần và ở lại ô 2 một lần.

**Đề xuất hình**

Thay hàng robot trong bảng bằng một hình kết quả nhỏ:

- Ô 2 có mũi tên sang ô 3, ghi “9/10”.
- Một mũi tên vòng về ô 2, ghi “1/10”.
- Nhãn chung “10 lần thử sang phải”.
- Nhãn “robot có thể trượt”.

Giữ hai hàng phi ví dụ phân biệt giá trị và chính sách. Rút các phần chữ lặp để trang có hình vẫn nằm trong trần 30 âm tiết.

Không cần viết thêm công thức hoặc trình bày một phép tính tay thứ hai.

Hình này giải quyết được ba việc cùng lúc: nguồn gốc của xác suất, khả năng môi trường phản hồi khác nhau và sự khác biệt giữa mô hình cho sẵn với mô hình học được.

## 5. Các tinh chỉnh theo từng cụm khái niệm

### 5.1. Chính sách — `L01-4-01` đến `L01-4-04`

**Tiêu chí:** Hiểu trực quan thuật toán, Liên kết ví dụ–toán.

Cụm này đã có định nghĩa, ba quy tắc, ba phi ví dụ và phân loại. Khung khái niệm được thực hiện đầy đủ.

Có hai tinh chỉnh hữu ích.

**`L01-4-02` — Nối ký hiệu với cách đọc bảng.**

Công thức có \(\pi(a\mid s)\), nhưng phần văn bản chủ yếu mô tả các điều kiện của phân phối. Có thể thay một phần lời lặp bằng câu:

> \(\pi(a\mid s)\) là xác suất chọn \(a\) ở \(s\).

Nếu cần dành chỗ, rút gọn phần định nghĩa và danh sách thuộc tính, đồng thời kiểm tra trần ký hiệu nội dòng.

**`L01-4-04` — Tận dụng hình để sinh viên tự kết luận.**

Giữ đúng thứ tự:

1. Hiện hai hàng bằng nhau ở \(q\).
2. Hiện hai hàng khác nhau ở \(p\).
3. Hiện hai tập lồng nhau.

Nên có một khoảng dừng trước lần hiện cuối. Khi ấy sinh viên có thể tự suy ra vị trí của \(\pi_w\) trong hai tập.

Đây là một cách kiểm tra hiểu ngay trên hình, không cần thêm hộp “Câu hỏi:”.

### 5.2. Hàm giá trị — `L01-4-05` đến `L01-4-08`

#### `L01-4-06` — Làm rõ nguồn xác suất

**Tiêu chí bị trừ:** Liên kết ví dụ–toán.

Dòng “Lợi tức kỳ vọng khi X theo \(\pi\), luật cố định” đúng về nội dung, nhưng chữ “luật” có thể được hiểu riêng là luật bàn cờ.

Trong ví dụ này, cách chơi của O là một phần quan trọng của môi trường. Đến `L01-4-09`, nó quyết định trực tiếp các trọng số một phần ba.

Có thể sửa dòng trực quan thành:

> **Trực quan.** X theo \(\pi\), môi trường phản hồi theo luật cố định.

Hoặc giữ câu hiện tại và đổi chú giải (1) thành:

> Trung bình theo xác suất các diễn biến.

Cách thứ hai nhấn mạnh đối tượng được lấy trung bình, đồng thời chuẩn bị cho cây có nhiều lượt của cả X và O.

#### `L01-4-07` — Làm rõ giới hạn của phép liệt kê

**Tiêu chí bị trừ:** Từ lý thuyết đến thuật toán.

Câu hiện tại:

> Phép tính liệt kê mọi diễn biến.

Sinh viên đã nhìn thấy điều này trên cây. Giá trị bổ sung của câu kết còn thấp.

Nên thay bằng:

> Nhiều diễn biến thì khó liệt kê hết.

Câu mới biến thao tác vừa thực hiện thành một giới hạn cụ thể. Từ đó sinh viên dễ hiểu vì sao cần học giá trị từ các ván đã chơi khi gặp bài toán lớn hơn.

#### `L01-4-08` — Viết rõ phi ví dụ và lý do giá trị bằng xác suất thắng

**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh.

Cột “Vi phạm” hiện ghi “gắn với chính sách” và “đo lợi tức”. Đây là tên thuộc tính cần có, trong khi sinh viên phải tự suy ra phần thiếu.

Nên đổi hai ô thành:

- “Thiếu chính sách”.
- “Chỉ đo một bước”.

Ở hình robot, giữ dải bốn giá trị và chi phí di chuyển, thêm nhãn ngắn “hút rác được 1”. Nhãn này giải thích được điểm bắt đầu của cả dãy giá trị.

Câu kết hiện tại:

> Thưởng \((1,0,0)\): giá trị là xác suất thắng.

Nên chuyển thành một lập luận ngắn:

> Thắng được 1, còn lại 0. Kỳ vọng bằng xác suất thắng.

Câu này làm rõ tính chất phụ thuộc cách mã hóa phần thưởng. Nó cũng chuẩn bị tốt cho việc thay đổi cách mã hóa ở mạch 6.

### 5.3. Mô hình và liên hệ thực tế — `L01-4-09` đến `L01-4-13`

#### `L01-4-09` — Cho thấy ranh giới giữa hai nguồn bất định

**Tiêu chí bị trừ:** Trực quan hóa.

Vạch phân cách sau nước đầu đã là một sửa đổi tốt. Khi dựng, nên dùng ba vùng có chức năng rõ:

- Vùng đầu ghi nước X được ấn định.
- Vùng giữa ghi nước trả lời và xác suất của O.
- Vùng cuối ghi kết quả khi X tiếp tục theo \(\pi_w\).

Ở hàng X 4, nên để người học nhìn thấy \(1/3\) ở đầu hàng chỉ sau khi đã thấy ba lá.

Nhờ vậy, sinh viên có thể tự dựng lại một hàng trước khi xem ba hàng còn lại.

#### `L01-4-13` — Hoàn thiện đối tượng mà DQN đánh giá

**Tiêu chí bị trừ:** Từ lý thuyết đến thuật toán.

Ô “lợi tức từng lệnh” đã tốt hơn việc chỉ ghi tên mạng. Tuy vậy, cụm này vẫn có thể bị hiểu là lợi tức thực tế đã nhận được sau từng lệnh.

Nên sửa thành:

> Ước lượng lợi tức từng lệnh.

Dòng phi mô hình có thể viết:

> Phi mô hình (model-free): học từ tương tác, không dùng mô hình.

Sự bổ sung này đáng giá vì mô hình cũng có thể được học từ tương tác, như chính ví dụ robot ở `L01-4-11`. Nguồn dữ liệu riêng nó chưa đủ để phân biệt hai nhóm phương pháp.

Không cần đưa thêm định nghĩa hay công thức giá trị hành động.

## 6. Kiểm tra trình tự và tính đầy đủ của khung khái niệm

### 6.1. Trình tự của mạch

Đối chiếu `storyboard-chung.md` mục 1.5–1.6, bản sửa đi đúng trình tự tổng thể.

- **`L01-4-01`–`L01-4-04`** mở nhu cầu chọn nước, định nghĩa chính sách, kiểm tra ví dụ và phi ví dụ, rồi phân loại tất định.
- **`L01-4-05`–`L01-4-08`** mở nhu cầu đánh giá, định nghĩa giá trị, tính trên ví dụ, kiểm tra phi ví dụ và nêu tính chất.
- **`L01-4-09`–`L01-4-12`** mở nhu cầu dự báo, định nghĩa mô hình, phân biệt ví dụ và phi ví dụ, rồi dùng mô hình để lập kế hoạch và xét hậu quả của sai số.
- **`L01-4-13`–`L01-4-15`** liên hệ thực tế, câu hỏi nhanh và bài tập.

Hai điểm chuyển bị trừ ở vòng trước đã được cải thiện rõ rệt.

- `L01-4-08` → `L01-4-09` đã nói rõ điều kiện mới về nước đầu.
- `L01-4-14` → `L01-4-15` đã mô tả hành vi thăm dò trước khi yêu cầu so sánh.

**Điểm trừ còn lại của Mạch dẫn dắt** nằm ở `L01-4-14` → `L01-4-15`. Đối tượng được ước lượng chuyển từ thế cờ sang nước đi mà chưa có lời nối phù hợp. Cách sửa đã nêu ở mục 4.4.

Không cần đổi vị trí `L01-4-06` và `L01-4-07`. Cũng nên giữ định nghĩa lập kế hoạch tại `L01-4-12`.

### 6.2. Mỗi khái niệm dẫn tới bài toán con nào?

Đối chiếu các hệ quả trong `ghi-chu.md` mục 6.4, mạch này có năm hướng phát triển.

**Chính sách — `L01-4-04`, `L01-4-07`, `L01-4-15`.**

Các chính sách khác nhau tạo ra các giá trị và kinh nghiệm khác nhau. Điều đó dẫn tới hai câu hỏi: thay đổi chính sách thế nào để tăng lợi tức kỳ vọng, và làm sao thu được kinh nghiệm về những hành động chưa được đánh giá đúng?

Mối liên hệ với hệ quả H3 và H5 đã có chất liệu. Câu hỏi về dữ liệu trong bài tập sẽ giúp nó rõ hơn.

**Hàm giá trị — `L01-4-07`, `L01-4-08`, `L01-4-14`.**

Khi không thể liệt kê mọi diễn biến, tác tử có thể ước lượng giá trị từ kinh nghiệm như thế nào? Khi số trạng thái quá lớn, tác tử đánh giá trạng thái chưa gặp bằng cách nào?

Bảng tỉ lệ thắng ở `L01-4-14` đã cho một ví dụ về ước lượng. Điểm còn thiếu là nêu nhu cầu phải ước lượng thay cho việc liệt kê đầy đủ. Đây là hướng dẫn tới H3 và H4.

**Mô hình cho sẵn — `L01-4-09`, `L01-4-10`, `L01-4-12`.**

Khi biết luật và xác suất phản hồi, tác tử có thể tính trước và chọn hành động tốt bằng cách nào?

Đây là hướng được trình bày rõ nhất, tương ứng với H2. Sinh viên đã có thể kể lại một trường hợp lập kế hoạch hoàn chỉnh bằng lời.

**Mô hình học được — `L01-4-11`, `L01-4-12`.**

Tác tử học dự báo từ dữ liệu như thế nào và dùng dự báo đó để lập kế hoạch ra sao? Sai số của dự báo ảnh hưởng tới lựa chọn như thế nào?

Phần hậu quả của sai số đã tốt. Phần bắt đầu từ dữ liệu sẽ thuyết phục hơn với hình 9/10 lần di chuyển thành công. Đây là hướng dẫn tới H6.

**Có mô hình và phi mô hình — `L01-4-13`.**

Nếu không có dự báo đủ tin cậy để tính trước, tác tử có thể học trực tiếp giá trị hoặc chính sách từ tương tác như thế nào?

Bảng AlphaGo và DQN đã tạo được đối chiếu cần thiết. Chỉ cần nói rõ hơn tiêu chí sử dụng mô hình.

Những liên hệ trên để người soạn kiểm tra tính xuyên suốt của bài. Không cần đưa tên phần, số bài sau hoặc thêm các hộp câu hỏi lên mặt trang.

## 7. Lưu ý trước khi dựng trang chiếu

### 7.1. Trần mật độ cần kiểm tra lại

**Trang:** `L01-4-01`, `L01-4-03`, `L01-4-08`, `L01-4-10`
**Tiêu chí bị trừ:** Trực quan hóa.

Có hai điểm cụ thể trong storyboard.

- `L01-4-08` đã có hình robot nhưng mục “Số đếm” vẫn ghi trần 40.
- `L01-4-10` đã có hình mô hình một bước nhưng mục “Số đếm” cũng vẫn ghi trần 40.

Hai trang này áp dụng trần **30 âm tiết** của trang có hình.

Ngoài ra, nếu giữ nguyên cách đánh dấu KaTeX trong bảng của storyboard, riêng bảng `L01-4-01` có 9 biểu thức nội dòng, bảng `L01-4-03` có 10 biểu thức nội dòng. Cần kiểm tra cách công cụ đếm khi chuyển sang HTML.

Nên dùng số thuần trong ô bảng khi phù hợp, tránh đánh dấu KaTeX cho từng số nguyên và tránh lặp ký hiệu đã có ở tiêu đề cột.

Tệp được cung cấp chưa có kết quả đo chi tiết của từng mặt trang sau khi dựng. Vì vậy, tôi chưa kết luận các trang này thực tế vượt trần hay chữ sẽ không vừa. Điểm cần xử lý ngay là sửa thông tin trần và kiểm tra lại cách biểu diễn.

### 7.2. Đồng bộ hình hiện dần

**Trang:** `L01-4-04`, `L01-4-07`, `L01-4-09`, `L01-4-12`.

Đây là bốn trang mà thứ tự hiện hình quyết định phần lớn hiệu quả giảng dạy.

- `L01-4-04` cần hiện bằng chứng trước kết luận phân loại.
- `L01-4-07` cần thay nhãn xác suất cũ khi đổi chính sách, giữ nguyên các lá.
- `L01-4-09` cần hiện kết quả kỳ vọng sau khi người học đã nhìn thấy các nhánh.
- `L01-4-12` cần cho người học thấy vì sao bốn dự báo đều bằng 1 trước khi chỉ ra nhánh bị bỏ sót.

Nên kiểm tra từng trạng thái trung gian của hình khi dựng, vì một hình cuối cùng chính xác vẫn có thể gây hiểu nhầm trong lúc hiện dần.

### 7.3. Phân bố thời gian

Giữ 28 phút là hợp lý.

- `L01-4-00`–`L01-4-04` dành 7 phút.
- `L01-4-05`–`L01-4-08` dành 7 phút.
- `L01-4-09`–`L01-4-12` dành 10 phút.
- `L01-4-13`–`L01-4-15` dành 4 phút.

Tôi ưu tiên thêm thời gian cho cụm mô hình vì sinh viên phải đồng thời theo dõi nước đầu được ấn định, xác suất của O, chính sách chơi tiếp và sự khác nhau giữa phản hồi một bước với lợi tức.

## 8. Thứ tự ưu tiên chỉnh sửa vòng tới

Nếu chỉ sửa năm chỗ trước khi dựng, tôi đề nghị:

1. **`L01-4-09`** — Giải thích nhánh X 4, O 6 bằng hai diễn biến cùng cho lợi tức 0.
2. **`L01-4-15`** — Thống nhất đối tượng được ước lượng và chuyển câu hỏi sang dữ liệu thu được, điều kiện bỏ sót nước tốt.
3. **`L01-4-04`** — Thay nhãn cạnh ô 9 bằng lý do chặn O, làm rõ quy tắc phá hòa của \(\pi_d\).
4. **`L01-4-12`** — Bổ sung cả hai nước thắng sau X 6, O 1 và giữ rõ điều kiện so sánh hai mô hình.
5. **`L01-4-11`** — Cho thấy 9 lần thành công và 1 lần trượt làm cơ sở của dự báo học được.

Sau năm sửa đổi này, phần lớn khoảng trống trong mục “Kể lại như sinh viên” có thể được giải quyết ngay trên hình.

## 9. Câu hỏi cho tác giả

Không có điểm nào cần xin ngoại lệ đối với luật cố định của học phần.

Tất cả đề xuất trên đều có thể thực hiện trong số trang hiện tại, giữ nguyên ví dụ chung, phạm vi khái niệm và trình tự đã chốt. Báo cáo không trừ điểm vì thiếu thuật toán, chứng minh hội tụ, trang cài đặt, dòng dẫn trên trang tiêu đề mạch hoặc ví dụ tính tay thứ hai.

## 10. Bảng điểm

Điểm dành cho **bản storyboard sau chỉnh sửa hiện tại**, trước khi áp dụng các đề xuất của báo cáo này.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. `L01-4-01`, `L01-4-05`, `L01-4-09` đã làm rõ ba nhu cầu, còn lý do phải chuyển từ liệt kê sang học từ kinh nghiệm ở `L01-4-07` chưa đủ rõ. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9. Kể lại được cả ba khái niệm, ví dụ và phi ví dụ, nhưng còn phải đoán quy tắc ưu tiên ở `L01-4-04` và một số diễn biến ở `L01-4-09`, `L01-4-12`. |
| Mạch dẫn dắt | 8,5 | Mốc 8–9. Ba cụm đúng trình tự và hai chỗ chuyển của vòng trước đã được cải thiện, còn bước chuyển từ ước lượng thế cờ sang so sánh nước đi ở `L01-4-14`–`L01-4-15`. |
| Trực quan hóa | 8,5 | Mốc 8–9. Cây đổi xác suất và hình phản hồi một bước mang ý chính rất tốt, nhưng `L01-4-09` và `L01-4-11` chưa cho thấy đầy đủ nguồn gốc một số kết quả. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8–9. Các thành phần công thức chính đã nối được với ví dụ, còn lá 0 sau X 4, O 6 ở `L01-4-09` và xác suất 0,9 ở `L01-4-11` thiếu đường suy ra trực tiếp. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8–9. `L01-4-04`, `L01-4-07`, `L01-4-12` đã có bằng chứng trực quan tốt, còn tính chất xác suất thắng ở `L01-4-08` và một nhánh của `L01-4-09` cần thêm lý do. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. Hướng lập kế hoạch đã rõ, nhưng `L01-4-07`, `L01-4-11`, `L01-4-15` chưa nối đầy đủ giới hạn của phép liệt kê, nguồn dữ liệu và chính sách với các bài toán học tiếp theo. |
