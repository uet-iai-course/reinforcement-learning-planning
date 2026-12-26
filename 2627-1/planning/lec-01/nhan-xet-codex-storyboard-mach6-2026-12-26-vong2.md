# Nhận xét của Codex: storyboard mạch 6 "Giả thuyết phần thưởng và các phần của học phần", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 16 trang (L01-6-01, L01-6-00, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-7-03, L01-6-11, L01-7-04, L01-6-12, L01-6-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach6-2026-12-26-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 9,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,79).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 6 "Giả thuyết phần thưởng và các phần của học phần", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Nhận xét storyboard mạch 6 sau chỉnh sửa

**Bài 01 — Giả thuyết phần thưởng và các phần của học phần**

## 1. Kể lại như sinh viên

*Phần này chỉ dựa vào mục “Mặt trang” và hình dự kiến trong `storyboard-mach.md`, chưa sử dụng phần giải thích của người viết storyboard hay ghi chú bài giảng.*

### 1.1. Ý đồ của phần này

Mục tiêu của người thiết kế được diễn đạt bằng lời, còn tác tử nhận những con số phần thưởng. Em cần biết cách chọn những con số ấy để khi tác tử tìm cách đạt điểm cao nhất, nó cũng thực hiện được điều người thiết kế mong muốn. Phần này đi từ giả thuyết phần thưởng, qua ví dụ thay đổi cách tính điểm và hai loại thất bại, rồi chỉ ra những bài toán mà bảy phần của học phần sẽ giải quyết.

### 1.2. Các khái niệm và cách vận dụng

Mạch này không giới thiệu thuật toán. Em kể lại cách sử dụng từng khái niệm để phân tích bài toán.

#### Giả thuyết phần thưởng — `L01-6-01`, `L01-6-02`

**Ý tưởng.** Mọi mục tiêu đều có thể được hiểu là làm lớn nhất kỳ vọng của tổng phần thưởng.

Để kiểm tra một mục tiêu, em làm như sau.

1. Xác định điều người thiết kế muốn đạt được.
2. Chọn cách cho thưởng.
3. Xem cách cho thưởng ấy có khiến các chính sách được xếp theo đúng thứ tự mà người thiết kế mong muốn hay không.

Ví dụ, muốn thoát mê cung nhanh nhất thì mỗi bước bị trừ một điểm. Đi càng nhiều bước, tổng điểm càng thấp. Muốn nhặt nhiều lon nhất thì mỗi lon nhặt được đem lại một điểm.

Một trường hợp gặp khó là yêu cầu luôn đi cùng một hướng. Nếu chỉ biết vị trí hiện tại, em có thể không biết một hành động đang tiếp tục hướng cũ hay đổi hướng.

Em hiểu vì sao cần kiểm tra từng mục tiêu riêng.

#### Mã hóa kết quả — `L01-6-03`, `L01-6-04`

**Ý tưởng.** Cách cho điểm thắng, hòa, thua quyết định nước đi nào được coi là tốt nhất.

Để so sánh các nước ở thế cờ \(p'\), em làm như sau.

1. Chọn một nước đầu tiên của X.
2. Xem các nước trả lời có thể xảy ra của O và các nước tiếp theo của X. Sau nước đầu, cả hai chọn đều.
3. Theo các nhánh đến khi ván kết thúc.
4. Cộng xác suất của các nhánh có cùng kết quả.
5. Dùng cách cho điểm đã chọn để tính điểm kỳ vọng của từng nước.
6. Chọn nước có điểm kỳ vọng cao nhất.

Nếu chỉ tính thắng, em chọn ô 6 vì có xác suất thắng cao nhất. Nếu thua bị trừ một điểm, em chọn ô 4 vì ô này chặn được đối thủ và không có khả năng thua.

Điều em rút ra là hai người cùng nói muốn “chơi tốt” có thể đang muốn hai điều khác nhau. Cả hai cách mã hóa đều hợp lệ với mục tiêu tương ứng.

#### Phần thưởng đặt sai và khai thác kẽ hở — `L01-6-05`

**Ý tưởng.** Mục tiêu đã xác định nhưng cách cho thưởng khiến tác tử có thể đạt điểm cao mà vẫn thực hiện mục tiêu kém.

- Trong cờ vua, thưởng cho việc ăn quân có thể khiến tác tử ăn quân dù phải thua ván. Có thể sửa bằng cách thưởng theo kết quả cuối ván.
- Trong CoastRunners, các mục tiêu xuất hiện lại giúp tác tử tích điểm bằng cách chạy vòng mà bỏ đích. Đây là khai thác kẽ hở của phần thưởng.
- Hai cách mã hóa ở thế cờ \(p'\) là phi ví dụ của việc đặt sai, vì mỗi cách phục vụ một mục tiêu khác nhau đã được chấp nhận.

Em có thể nhận diện trường hợp đặt sai bằng cách giữ nguyên trạng thái và tìm một cách thưởng khác phù hợp hơn với mục tiêu.

#### Khi giả thuyết gặp khó — `L01-6-06`

**Ý tưởng.** Có những mục tiêu mà chỉ thay cách cho thưởng trên chuyển hiện tại vẫn chưa đủ.

Em hiểu rõ nhất trường hợp luôn đi cùng một hướng.

- Lần thứ nhất, em đi từ trái vào một ô rồi tiếp tục sang phải.
- Lần thứ hai, em đi từ phải vào chính ô ấy rồi đi sang phải.
- Trong cả hai lần, vị trí hiện tại, hành động và vị trí tiếp theo giống nhau.
- Tuy nhiên, lần thứ nhất giữ hướng, lần thứ hai đổi hướng.

Nếu ghi thêm hướng vừa đi vào trạng thái, em phân biệt được hai tình huống.

Em cũng nhận ra hai nhóm cách xử lý trong bảng. Một nhóm cần ghi thêm thông tin vào trạng thái, nhóm kia cần thay đổi cách đặt mục tiêu hoặc đưa ra ràng buộc riêng.

Tuy nhiên, em chưa giải thích được ba điều sau.

- Vì sao phạt va chạm thật nặng vẫn có thể không diễn đạt được yêu cầu an toàn trước, nhanh sau.
- Vì sao mục tiêu nhạy rủi ro có thể cần biết phần thưởng đã nhận.
- Đang trộn cái gì với cái gì mà thứ tự ưu tiên lại đảo ngược.

**Những lý do này không rút ra được từ trang chiếu `L01-6-06`.**

Em cũng chưa chắc kết luận “không thưởng trên chuyển nào đủ” có còn đúng sau khi thay đổi cách mô tả trạng thái hay không, bởi hình lại cho thấy có thể khắc phục bằng cách thêm hướng trước.

#### Bảy hệ quả và bảy phần của học phần — `L01-6-07`, `L01-6-09`

Khi mục tiêu biểu diễn được bằng phần thưởng, việc tiếp theo là tìm cách làm lớn nhất lợi tức kỳ vọng. Tùy thông tin và điều kiện của bài toán, em gặp những câu hỏi khác nhau.

1. **H1 → Phần I.** Nếu một lượt có thể kéo dài vô hạn, cần xác định lại lợi tức.
2. **H2 → Phần II.** Nếu đã biết mô hình môi trường, cần tìm cách tính cách chơi.
3. **H3 → Phần III.** Nếu chỉ có kinh nghiệm, cần học cách chơi, giải quyết việc gán công và cân bằng thăm dò với khai thác.
4. **H4 → Phần IV.** Nếu có quá nhiều trạng thái, cần đánh giá được cả những trạng thái mới gặp.
5. **H5 → Phần V.** Có thể điều chỉnh trực tiếp chính sách để cải thiện kết quả.
6. **H6 → Phần VI.** Có thể học mô hình rồi sử dụng nó để lập kế hoạch.
7. **H7 → Phần VII.** Cần xét trường hợp đối thủ cũng học hoặc phải học phần thưởng từ sở thích của con người.

Em phân biệt được H2 với H6 vì một bên có mô hình cho sẵn, một bên phải học mô hình. H3 học từ kinh nghiệm khi không sử dụng mô hình.

Tuy nhiên, em chưa giải thích được đầy đủ những quan hệ sau.

- Vì sao cách tính lợi tức đã học gặp vấn đề khi lượt kéo dài vô hạn.
- Vì sao chỉ có kinh nghiệm lại sinh ra hai việc riêng là gán công và thăm dò.
- Đại lượng nào phụ thuộc vào chính sách trong H5.
- Vì sao đối thủ cũng học và người chấm lại làm thay đổi bài toán ban đầu.

**Các mắt xích này không rút ra được đầy đủ từ trang chiếu `L01-6-07`, `L01-6-09`.**

#### Bài toán chọn lặp lại một bước — `L01-6-08`

**Ý tưởng.** Trong cùng một tình huống, mỗi lượt chỉ chọn một hành động rồi nhận phần thưởng. Mỗi hành động có một phân phối phần thưởng cố định nhưng chưa biết.

Em hiểu ví dụ quảng cáo như sau.

1. Có ba mẫu quảng cáo A, B, C.
2. Mỗi lượt chọn một mẫu mà không sử dụng hồ sơ người dùng.
3. Nếu chọn B, người dùng có thể nhấp hoặc không nhấp. Hai kết quả đem lại một điểm hoặc không điểm.
4. Qua các lượt, cần tìm ra mẫu có kết quả tốt.

Cùng một mẫu B có thể cho các kết quả khác nhau. Điều cố định là phân phối phần thưởng của B.

InstructGPT là phi ví dụ vì mỗi lượt có thể bắt đầu từ một câu lệnh khác, vi phạm điều kiện cùng tình huống.

So với bài toán chơi cờ, em không cần xác định nước đi nào trước đó đã góp phần tạo ra kết quả, vì mỗi lượt chỉ có một hành động. Em vẫn phải thử các mẫu khác vì chưa biết mẫu nào tốt nhất.

Tuy nhiên, cách đánh giá một mẫu qua nhiều lượt và lý do phải cân bằng việc thử mẫu mới với việc dùng mẫu đang tốt nhất **không rút ra được đầy đủ từ trang chiếu `L01-6-08`**.

### 1.3. Các công thức chính

#### Kỳ vọng của tổng phần thưởng — `L01-6-01`

\[
\mathbb E[R_1+R_2+\dots+R_T]
\]

- \(R_1,R_2,\ldots,R_T\) là các phần thưởng nhận lần lượt.
- Cộng chúng lại được lợi tức của một lượt.
- Lấy kỳ vọng để gộp những diễn biến có thể khác nhau.
- Dùng kết quả để đánh giá cách hành động và tìm cách làm cho kết quả lớn nhất.

Em đọc được ba tầng của công thức nhờ các dấu ngoặc và chú giải.

Tuy nhiên, \(T\) chính xác là thời điểm nào và kỳ vọng đang xét theo chính sách nào **không rút ra được từ riêng trang chiếu `L01-6-01`**.

#### Xác suất thắng và thua sau X 6 — `L01-6-03`

\[
P_w=\frac13+\frac13\cdot\frac12=\frac12.
\]

Em thắng theo hai khả năng.

- O đánh ô 8. Khi ấy X đánh ô 4 hoặc ô 9 đều thắng.
- O đánh ô 9, sau đó X đánh ô 4.

Khả năng thứ hai cần hai lựa chọn liên tiếp nên nhân xác suất. Hai khả năng thắng khác nhau nên cộng lại.

\[
P_l=\frac13+\frac13\cdot\frac12=\frac12.
\]

Em thua theo hai khả năng.

- O đánh ô 4 và thắng ngay.
- O đánh ô 9, X đánh ô 8, rồi O đánh ô 4 và thắng.

Em theo được từng số hạng trên cây. Sau nước X 6, xác suất thắng và thua bằng nhau.

#### Kỳ vọng khi thay đổi mã hóa — `L01-6-03`, `L01-6-04`

\[
P_w+r_lP_l
\]

- \(P_w\) đo xác suất thắng. Mỗi lần thắng được một điểm.
- \(P_l\) đo xác suất thua.
- \(r_l\) là phần thưởng khi thua.
- Hòa được không điểm nên không đóng góp vào kỳ vọng.

Với ô 6, nếu thua được không điểm thì

\[
\frac12+0\cdot\frac12=\frac12.
\]

Nếu thua bị trừ một điểm thì

\[
\frac12-\frac12=0.
\]

Trong khi đó, ô 4 có xác suất thắng \(1/3\) và không thua, nên giữ nguyên kỳ vọng \(1/3\) dưới cả hai cách cho điểm.

Bởi vậy, ô 6 đứng đầu khi chỉ tính thắng, còn ô 4 đứng đầu khi phạt thua.

Em có thể kể lại trọn vẹn đường đi từ cây diễn biến đến quyết định chọn nước.

#### Tập hành động, phần thưởng và giá trị kết thúc — `L01-6-12`, `L01-6-13`

\[
\mathcal A(p'')=\{2,6,8\}.
\]

Đây là ba ô trống mà X có thể chọn. Ô 5 đã có O nên không hợp lệ.

Khi X đánh ô 6, cột 3–6–9 có đủ ba quân X. X thắng và nhận \(R_{t+1}=1\).

Giá trị của thế cờ sau đó bằng \(0\) vì ván đã kết thúc, không còn phần thưởng nào trong tương lai. Em phân biệt được phần thưởng vừa nhận với giá trị còn lại của trạng thái.

---

## 2. Đánh giá chung sau chỉnh sửa

**Bản sửa đã tiến bộ rõ rệt, đặc biệt ở khả năng tự đọc của sinh viên.** Hầu hết đề xuất lần trước đã được thực hiện. Ba thay đổi đạt hiệu quả cao nhất là hoàn thiện cây diễn biến ở `L01-6-03`, sửa định nghĩa ở `L01-6-08` và đặc tả đầy đủ bản đồ ở `L01-6-07`–`L01-6-09`.

Đối chiếu với hai mục tiêu của mạch trong `storyboard-chung.md`:

- **M8 — Phát biểu giả thuyết, phân biệt hai dạng thất bại.** Sinh viên đã có thể giải thích khá tốt sự khác nhau giữa hai cách mã hóa hợp lệ và phần thưởng đặt sai. Phần khó còn lại là giải thích vì sao có những mục tiêu mà mọi cách thưởng trên chuyển đều gặp giới hạn.
- **M9 — Nối từng hệ quả với một bài toán của học phần.** Sinh viên đã có thể ghép đủ bảy hệ quả với bảy phần. Một số hàng vẫn dễ được học thuộc theo nhãn vì chưa hiện rõ quan hệ nguyên nhân.

Tôi đã kiểm tra độc lập bằng cách liệt kê các diễn biến hợp lệ từ cả bốn nước ở \(p'\), với O chọn đều và X chọn đều sau nước đầu. **Cả bốn bộ xác suất và tám giá trị kỳ vọng ở `L01-6-04` đều đúng.**

Trọng tâm vòng sửa tiếp theo nên là `L01-6-06`, sau đó là quan hệ nhân quả trên bản đồ hệ quả và lời giải câu hỏi ở `L01-6-10`.

## 3. Đối chiếu từng nhóm đề xuất lần trước

### 3.1. Làm rõ nhu cầu kiểm tra giả thuyết — `L01-6-00` đến `L01-6-02`

**Mức thực hiện — Tốt.**

Các đề xuất đã được thực hiện:

- `L01-6-01` mở bằng “Mục tiêu bằng lời; tác tử nhận số.”
- `L01-6-02` đã ghi rõ chiều tối ưu của cả bốn mục tiêu.
- Công thức ba tầng và dòng nhắc phải kiểm riêng từng mục tiêu được giữ lại.

Cách mở này làm rõ nhu cầu của mạch ngay từ đầu. Đặc biệt, ví dụ mê cung hiện cho phép sinh viên tự giải thích vì sao phần thưởng âm mỗi bước lại phù hợp.

`L01-6-00` đúng cấu trúc trang tiêu đề mạch. Năm cụm từ khóa phản ánh đủ nội dung cần nắm.

**Điểm còn lại — `L01-6-01`, `L01-6-02` — Ý đồ của mạch; Liên kết ví dụ–toán.**

Câu “Kiểm: tìm thưởng xếp chính sách như mục tiêu” rút gọn hơi mạnh. Sinh viên có thể hiểu rằng bản thân một phần thưởng tức thời trực tiếp xếp hạng chính sách. Đại lượng thực hiện việc xếp hạng là kỳ vọng của lợi tức.

Đề nghị thay câu nối ở `L01-6-02` bằng:

> Lợi tức kỳ vọng phải xếp chính sách đúng theo mục tiêu.

Đồng thời rút các ô mục tiêu thành “đi xa nhất”, “thoát nhanh nhất”, “nhặt nhiều lon nhất”, “thắng nhiều nhất”. Tên môi trường có thể đặt ở ô phần thưởng tương ứng khi cần.

Ở `L01-6-01`, giữ công thức và sửa chú giải thành:

> (1) kỳ vọng theo chính sách · (2) lợi tức · (3) thưởng từng bước

Có thể ghi trực tiếp dưới \(T\) trong công thức một chú thích ngắn “kết thúc lượt”, sử dụng cùng cách chú giải đang có.

Đây là tinh chỉnh nhỏ nhưng giúp nối chính xác ba khái niệm đã học với phép kiểm của mạch.

### 3.2. Hoàn thiện ví dụ đổi mã hóa — `L01-6-03`, `L01-6-04`

**Mức thực hiện — Rất tốt. Đây là cụm thành công nhất của bản sửa.**

Cả bốn đề xuất chính lần trước đều đã được thực hiện.

- Đã đặt tên mục tiêu bằng lời là “chơi tốt”.
- Đã vẽ đủ các nước quyết định kết quả sau O 8 và sau O 9, X 8.
- Đã nêu rõ điều kiện X và O chọn đều sau nước đầu.
- Đã bổ sung thứ tự thắng, hòa, thua và dòng thay số của hàng ô 6.

Việc cho hiện đồng thời nhánh trên cây và số hạng tương ứng đặc biệt có ích. Sinh viên có thể phân biệt khi nào nhân xác suất, khi nào cộng xác suất ngay trong hình.

`L01-6-04` cũng đã bổ sung kết luận hai mã hóa đều hợp lệ với hai mục tiêu khác nhau. Chỗ chuyển sang `L01-6-05` nhờ vậy đã có lý do rõ ràng.

**Tinh chỉnh — `L01-6-03`, `L01-6-04` — Trực quan hóa.**

Gốc cây hiện là bàn cờ **sau X 6**, trong khi tiêu đề nói đến thế cờ \(p'\). Sinh viên lần đầu nhìn hình có thể thắc mắc vì sao ô 6 đã có quân mà bảng sau lại xem đó là một lựa chọn.

Đề nghị giữ nguyên một bàn cờ và cho hiện theo trình tự:

- Ban đầu hiện X ở ô 3, 5 và O ở ô 1, 2, 7.
- Tô ô 4 cùng đường đe dọa 1–4–7.
- Hiện thêm X ở ô 6 với nét viền riêng, sau đó mở cây trả lời của O.

Khi sang `L01-6-04`, nên hiện hàng ô 6 trước để kế thừa kết quả vừa tính, sau đó hiện hàng ô 4 và hai hàng còn lại. Vị trí cuối cùng của bốn hàng vẫn giữ thứ tự 4, 6, 8, 9.

Cách dựng này tạo liên tục giữa thế cờ ban đầu, nước đang xét và hàng kết quả, không tăng số trang hay số ví dụ tính tay.

### 3.3. Phân biệt hai loại thất bại — `L01-6-05`, `L01-6-06`, `L01-6-10`

**Mức thực hiện — Tốt ở trường hợp đặt sai, thực hiện một phần ở trường hợp gặp khó.**

#### `L01-6-05` — Phần thưởng đặt sai

Sơ đồ hai hàng, nhánh sửa thưởng cờ vua và mục tiêu xuất hiện lại trong CoastRunners đều thực hiện đúng đề xuất lần trước.

Sinh viên đã có thể thấy cả nguyên nhân, hành vi hệ quả và một cách sửa.

**Điểm còn lại — `L01-6-05` — Hiểu trực quan thuật toán; Trực quan hóa.**

Khối đầu hai hàng hiện ghi tên môi trường “cờ vua” và “CoastRunners”. Mục tiêu thật vẫn phải suy ra từ hành vi thất bại.

Nên ghi mục tiêu ngay dưới tên môi trường, bằng hai nhãn ngắn:

- Cờ vua — “Thắng ván”.
- CoastRunners — “Về đích”.

Ở hàng cờ vua, để nhánh “thưởng ăn quân” và “thưởng theo kết quả” cùng xuất phát từ một mục tiêu. Hình khi ấy cho thấy chính xác điều được giữ nguyên và điều được thay đổi khi sửa phần thưởng.

Cũng nên làm rõ mục tiêu của mã hóa \((1,0,-1)\) là ưu tiên thắng và hạn chế thua. Điều này giữ nhất quán với phân biệt hai mã hóa vừa học ở `L01-6-04`.

#### `L01-6-06` — Khi giả thuyết gặp khó

**Đây là trang cần sửa trước nhất.**

Đề xuất về hình hai lịch sử đã được thực hiện rất tốt. Hình làm rõ được sự thiếu hụt thông tin của trạng thái chỉ gồm vị trí. Việc phân màu hai nhóm cách xử lý cũng giúp sinh viên nhận ra cấu trúc chung của bốn trường hợp.

Tuy nhiên, còn ba vấn đề.

**Vấn đề 1 — `L01-6-06` — Hiểu trực quan thuật toán; Cân bằng trực giác–chứng minh.**

Câu mở hiện viết:

> Gặp khó: không thưởng trên chuyển nào đủ.

Trong mục “Lý do”, storyboard nói câu mở đã nêu điều kiện “với trạng thái đã chọn”. Điều kiện ấy thực tế chưa xuất hiện trên mặt trang.

Đây là giới hạn quan trọng của phát biểu. Hình ngay bên cạnh cho thấy thêm hướng trước vào trạng thái có thể giải quyết vấn đề. Nếu thiếu điều kiện, sinh viên có thể thấy hai ý trên trang mâu thuẫn nhau.

Đề nghị thay bằng:

> Với trạng thái đã chọn, thưởng trên chuyển không đủ.

Giữ nguyên hình hai lịch sử. Khi hiện mũi tên hướng trước, cho hai ô trạng thái đang giống nhau chuyển thành hai ô có nội dung khác nhau. Sinh viên nhìn thấy chính xác tại sao cách sửa có tác dụng.

**Vấn đề 2 — `L01-6-06` — Hiểu trực quan thuật toán; Cân bằng trực giác–chứng minh.**

Ba lý do đầu trong bảng vẫn bị nén quá mạnh.

- “Đổi rủi ro nhỏ” chưa nói đổi lấy điều gì.
- “Cần thưởng đã nhận” chưa cho biết mục tiêu nhạy rủi ro đang quan tâm đến điều gì.
- “Trộn đảo thứ tự” chưa cho biết đối tượng được trộn và ý nghĩa của việc đảo thứ tự.

Đề nghị sửa nội dung từng hàng theo hướng sau.

- **An toàn trước** — “Rủi ro nhỏ đổi lấy tốc độ” — “Đổi mục tiêu”.
- **Phạt biến động** — “Cần biết thưởng tích lũy” — “Ghi tổng thưởng”.
- **Ngưỡng va chạm** — “Cùng trộn, đảo hạng” — “Ràng buộc riêng”.
- **Giữ hướng** — “Thiếu hướng trước” — “Ghi hướng trước”.

Các cụm trên có thể đặt trong bảng ba cột hiện tại. Cùng câu mở đã sửa và các tiêu đề cột, phần chữ vào khoảng 59 âm tiết theo cách đếm sơ bộ.

Nếu giữ thuật ngữ “nhạy rủi ro”, nên cụ thể hóa ngay trong hình hoặc bảng rằng trường hợp đang xét có phạt biến động của lợi tức. Ghi chú nguồn không khẳng định mọi mục tiêu nhạy rủi ro đều gặp cùng một trở ngại.

**Vấn đề 3 — `L01-6-06`, `L01-6-10` — Trực quan hóa; Cân bằng trực giác–chứng minh.**

Trường hợp ngưỡng va chạm được dùng lại để kiểm tra sinh viên ở `L01-6-10`, nhưng chưa có trực giác đủ để giải thích đáp án.

Đề nghị dùng thêm một lớp hình hiện dần, thay phiên với hình hai lịch sử trong cùng vùng 420 px.

**Hình đề xuất cho hàng ngưỡng va chạm**

- Một trục ngang biểu diễn rủi ro va chạm, với vạch đứng là ngưỡng cho phép.
- Chính sách A nhanh nhưng nằm ngoài ngưỡng. Chính sách B chậm hơn và nằm trong ngưỡng.
- Ban đầu đánh dấu B được ưu tiên.
- Hiện một chính sách C rất an toàn. Minh họa việc trộn A và B với C theo cùng tỉ lệ bằng hai mũi tên dịch về phía C.
- Sau khi cả hai đều nằm trong ngưỡng, phương án xuất phát từ A có thể được ưu tiên vì nhanh hơn.

Nhãn ngắn trên hình có thể là “vượt ngưỡng”, “đạt ngưỡng”, “ưu tiên B”, “ưu tiên A”.

Điểm cần làm nổi bật là **cùng một phép trộn có thể đổi thứ tự ưu tiên khi mục tiêu có ràng buộc**, trong khi so sánh bằng kỳ vọng của một tổng thưởng cố định sẽ giữ thứ tự trong phép trộn đó.

Đây là minh họa định tính cho trường hợp trong `ghi-chu.md` mục 6.3, không cần đưa tiên đề, công thức hay thêm ví dụ tính tay.

Với sinh viên mới học, chỉ cần tự giải thích được một trường hợp thiếu thông tin và một trường hợp có ràng buộc đã tạo ra tiến bộ lớn.

### 3.4. Bản đồ hệ quả và các phần của học phần — `L01-6-07`, `L01-6-09`

**Mức thực hiện — Rất tốt về cấu trúc, khá tốt về nội dung.**

Các đề xuất quan trọng đã được thực hiện đầy đủ.

- Bảy hàng đã có nhãn cụ thể ngay trong storyboard.
- Đã phân biệt mô hình cho sẵn, không sử dụng mô hình và mô hình học được.
- Đã cho hiện theo bốn nhóm quan hệ.
- Đã giữ nguyên vị trí bảy hàng giữa hai trang.
- Đã bỏ cột bài, giữ ánh xạ tới bảy phần.
- Đã sửa câu nối để giới hạn phạm vi ở những mục tiêu biểu diễn được.

Bản đồ hiện có khả năng thực hiện đúng M9. Việc tách hình nền ở `L01-6-07` và chỉ bổ sung cột phần ở `L01-6-09` là một lựa chọn tốt.

**Điểm còn lại — `L01-6-07`, `L01-6-09` — Từ lý thuyết đến thuật toán; Ý đồ của mạch.**

Một số hàng hiện mới ghép điều kiện với tên công việc. Sinh viên có thể nhớ hàng nào ứng với phần nào mà chưa hiểu tại sao công việc ấy xuất hiện.

Đề nghị chỉnh các nhãn sau, giữ cấu trúc hình hiện có.

1. **H1.** “Lượt dài vô hạn” → “Tổng có thể vô hạn” → “Định lại lợi tức”.
   Nhắc lại trực tiếp giới hạn của phép cộng đã học ở mạch 3.

2. **H2.** “Mô hình cho sẵn” → “Tính giá trị” → “Tìm chính sách tốt nhất”.
   Cụm “tính cách chơi” còn mơ hồ đối với sinh viên đã học hai khái niệm riêng là giá trị và chính sách.

3. **H3.** Giữ “chỉ có kinh nghiệm”, thêm hai nhánh nguyên nhân nhỏ:
   - “Thưởng đến trễ” → “Gán công”.
   - “Chỉ thấy nước đã chọn” → “Thăm dò, khai thác”.

4. **H4.** “Quá nhiều trạng thái” → “Dự đoán giá trị mới”.
   Dùng hình bảng có nhiều ô trống và một ô mới được đánh dấu. Nghĩa của “đánh giá chỗ mới” khi ấy trở nên cụ thể.

5. **H5.** “Phụ thuộc chính sách” → “Kỳ vọng tùy chính sách”, nối tới “Chỉnh trực tiếp chính sách”.
   Chỉ cần nêu rõ chủ thể của quan hệ phụ thuộc.

6. **H6.** “Học mô hình” → “Dùng để lập kế hoạch”.
   Giữ cùng màu với H2 và phân biệt hai nguồn mô hình như bản sửa hiện tại.

7. **H7.** Tách thành hai nhánh có nguyên nhân rõ:
   - “Đối thủ cũng học” → “Môi trường thay đổi”.
   - “Chưa biết thưởng” → “Học từ sở thích”.

H7 hiện dùng “nhiều tác tử” và “người chấm” làm điểm xuất phát. Hai nhãn ấy nhận diện được bối cảnh nhưng chưa chỉ ra giả thiết nào của bài toán ban đầu đã thay đổi.

**Cách dựng hình.** Không cần thêm một cột chữ đầy đủ. Khi hiện mỗi nhóm, dùng các nhãn nguyên nhân ngắn cạnh mũi tên của nhóm đang được xét. Đến `L01-6-09`, chỉ giữ các nhãn cốt lõi và thêm cột phần học.

Ưu tiên sửa H3, H5 và H7 nếu không gian có hạn.

### 3.5. Bài toán chọn lặp lại một bước — `L01-6-08`

**Mức thực hiện — Rất tốt. Lỗi khái niệm quan trọng của vòng trước đã được khắc phục.**

Cụm “phân phối thưởng cố định, chưa biết” hiện phù hợp với Định nghĩa 01.19 trong ghi chú.

Hình quảng cáo cũng thực hiện đầy đủ các đề xuất trước:

- Cùng tập ba hành động.
- Không sử dụng hồ sơ người dùng.
- Hai kết quả khác nhau của cùng một hành động.
- Các lượt độc lập.
- Phi ví dụ InstructGPT có thuộc tính bị vi phạm được chỉ rõ.
- Hai kết luận về gán công và thăm dò.

Đây là một ví dụ tốt về cách trình bày khái niệm ở tầng gọn. Sinh viên có thể tự kể lại định nghĩa, ví dụ, phi ví dụ, tính chất và vị trí của bài toán trong H3.

**Điểm còn lại — `L01-6-08` — Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán.**

Hình hiện giải thích được vì sao cần thăm dò, nhưng chưa thể hiện nửa còn lại là khai thác. Định nghĩa nguồn cũng có một liên hệ rất hữu ích giữa phần thưởng, lợi tức và giá trị trong trường hợp một bước.

Đề nghị sửa phần hiện dần trong hình như sau.

- Dưới hai kết quả của B, ghi “Lợi tức bằng thưởng”.
- Thêm nhãn “Giá trị: xác suất nhấp” cho mỗi mẫu trong ví dụ thưởng 0–1.
- Ở lớp cuối, đặt hai lựa chọn cạnh nhau:
  - “Thử mẫu chưa rõ”.
  - “Dùng mẫu đang tốt”.

Giữ nhãn “thăm dò” và “khai thác” tương ứng với hai lựa chọn.

Một hình như vậy giúp sinh viên thấy ngay bài toán còn lại sau khi đã loại bỏ khó khăn về gán công. Không cần giới thiệu quy tắc chọn hành động hay thuật toán cụ thể.

### 3.6. Câu hỏi và bài tập cuối mạch — `L01-6-10` đến `L01-6-13`

#### `L01-6-10` — Câu hỏi phân loại

**Mức thực hiện — Một phần.**

Đề đã bổ sung yêu cầu “phân loại, giải thích”. Câu (a) có cách sửa cụ thể. Tuy nhiên, đáp án (b) và (c) chủ yếu vẫn là nhãn phân loại.

**Điểm trừ — `L01-6-10` — Hiểu trực quan thuật toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán.**

Sinh viên có thể trả lời đúng “H4, phần IV” chỉ bằng cách nhớ vị trí hàng trong hình. Đề đang yêu cầu giải thích nhưng đáp án chưa làm mẫu cho thao tác đó.

Đề nghị giữ ba câu, sửa mặt trang theo hướng:

> **Câu hỏi:** Phân loại, giải thích.
> (a) Muốn thắng, thưởng chiếu tướng.
> (b) Về nhanh, giới hạn va chạm.
> (c) DQN thay bảng bằng mạng.
>
> **Lời giải:**
> (a) Đặt sai, thưởng thắng.
> (b) Gặp khó, ngưỡng bắt buộc.
> (c) H4, IV, bảng quá lớn.

Bản này khoảng 38 âm tiết nếu không tính ký hiệu thứ tự danh sách. Nếu đã bổ sung hình ngưỡng va chạm ở `L01-6-06`, câu (b) có thể dùng “Gặp khó, trộn đảo hạng” để kiểm tra đúng lập luận vừa học.

Vị trí trang câu hỏi hiện hợp lý vì câu (c) cần bản đồ bảy phần. Giữ đúng một trang “Câu hỏi:” của mạch.

#### `L01-6-11` — Bài tập các cải tiến khác

**Mức thực hiện — Tốt.**

Gợi ý “X đang thiếu thông tin gì, hay không lưu hết được gì?” đưa sinh viên trở về giới hạn của bài toán trước khi đề xuất cải tiến.

Đây là một cách kiểm tra M9 phù hợp với bài mở đầu. Sinh viên có thể nghĩ tới nhu cầu học mô hình hoặc tổng quát hóa trước khi biết các thuật toán cụ thể.

Giữ nguyên trang này.

#### `L01-6-12`, `L01-6-13` — Bài tập tổng hợp

**Mức thực hiện — Tốt, còn một cơ hội củng cố khái niệm chính sách.**

Đã bổ sung quy ước mã hóa \((1,0,0)\) và giải thích vì sao phần thưởng vừa nhận bằng 1 trong khi giá trị kết thúc bằng 0. Cả hai đề xuất lần trước đều được thực hiện đúng.

**Điểm còn lại — `L01-6-13` — Hiểu trực quan thuật toán.**

Câu (b) hiện kết thúc ở “Ô 5 có quân O: không hợp lệ”. Trong ghi chú nguồn, câu này còn có chức năng kiểm tra định nghĩa chính sách. Bảng ánh xạ mục tiêu trong `storyboard-chung.md` cũng gắn câu (b) với M4.

Nên thay bằng:

> Ô 5 có O, quy tắc chọn ô 5 không phải chính sách.

Có thể rút phần (a) để dành chỗ. Ở câu (c), nên giữ nguyên lý do không còn thưởng nên giá trị bằng 0.

**Tinh chỉnh hình — `L01-6-12`, `L01-6-13` — Trực quan hóa.**

Nếu bố cục cho phép sau khi rút chữ, dùng lại bàn cờ của đề trong lời giải. Lần lượt tô ba ô trống, đánh dấu ô 5 đã có O, rồi hiện X ở ô 6 và đường thắng 3–6–9.

Đây là tùy chọn. Bản hiện tại đã đủ để giải thích kết quả bằng lời. Nếu thêm hình phải biên tập lại theo trần 30 âm tiết.

## 4. Mạch dẫn dắt và tính khả thi khi dựng trang

### 4.1. Trình tự nội dung

**`L01-6-01` đến `L01-6-13` — Mạch dẫn dắt.**

Hai điểm chuyển bị trừ ở vòng trước đều đã được xử lý tốt.

- `L01-6-04` → `L01-6-05` đã phân biệt hai mã hóa hợp lệ cho hai mục tiêu với trường hợp mục tiêu đã rõ nhưng chọn sai số thưởng.
- `L01-6-06` → `L01-6-07` đã giới hạn phạm vi của các hệ quả ở những mục tiêu biểu diễn được.

Trình tự hiện tại phù hợp với chức năng của mạch khái niệm:

> Giả thuyết → cách kiểm → ví dụ tính tay → đặt sai → giới hạn biểu diễn → hệ quả → trường hợp đơn giản của H3 → bản đồ học phần → câu hỏi → bài tập → bài tổng hợp.

Việc đặt `L01-6-08` giữa hai trang bản đồ là hợp lý. Sinh viên có dịp nhìn thấy một bài toán cụ thể trước khi quay lại bức tranh toàn học phần.

Khi trở lại `L01-6-09`, nên giữ H3 được tô ở nhịp đầu, sau đó mới hiện cột bảy phần. Đây là tinh chỉnh chuyển cảnh, không đòi đổi trình tự.

**Tôi không thấy điểm lệch trình tự nào cần trừ ở vòng này.** Không cần thêm vòng thuật toán, trang cài đặt hoặc nội dung thuật toán ngoài phạm vi Bài 01.

### 4.2. Mật độ và tính khả thi

Theo `storyboard-chung.md`, toàn bài đang ở trần 72 trang, mạch 6 gồm 14 trang trong 26 phút. Tất cả đề xuất trên đều thực hiện trong số trang hiện tại.

Có một số điểm cần kiểm tra trước khi dựng chính thức.

- **`L01-6-02` — Trực quan hóa.** Đếm sơ bộ phần chữ và các công thức nội dòng cho kết quả khoảng 41–43 âm tiết, tùy cách xử lý tên Tic-tac-toe. Nên rút các ô như đề xuất ở mục 3.1.
- **`L01-6-05`, `L01-6-08` — Trực quan hóa.** Mục “Số đếm” đang ghi trần 40, trong khi cả hai trang đều có hình nên trần áp dụng là 30. Phần chữ hiện tại lần lượt khoảng 30 và 27 âm tiết. Cần sửa thông tin trần trong storyboard để tránh phát sinh lỗi khi dựng.
- **`L01-6-06` — Trực quan hóa.** Phần chữ hiện đã khoảng 58 âm tiết. Các giải thích bổ sung nên đi vào hình, thay nhãn hiện có hoặc dùng lớp hình thay phiên.
- **`L01-6-09` — Trực quan hóa.** Một số nhãn có cả số La Mã và tên phần dài hơn 5 âm tiết. Nếu mỗi nhãn được tính nguyên cụm, tổng mật độ có thể vượt 30. Có thể để số phần làm nhãn cột riêng và rút tên phần, hoặc đổi tiêu đề thành “Bảng hệ quả và các phần của học phần” nếu đúng bố cục bảng so sánh.
- **`L01-6-13` — Trực quan hóa.** Phần chữ sát trần 40. Nên đo lại khi sửa câu (b), nhất là nếu thêm bàn cờ.

Đây là kiểm tra sơ bộ trên đặc tả Markdown. Chưa có HTML và các SVG hoàn chỉnh để chạy `deck_lint.py`, nên tôi không coi những trường hợp phụ thuộc cách dựng là lỗi vượt trần đã được xác nhận.

## 5. Thứ tự ưu tiên cho vòng sửa tiếp theo

1. **`L01-6-06`** — Đưa điều kiện “với trạng thái đã chọn” lên mặt trang. Làm rõ ba lý do còn quá ngắn, đặc biệt trường hợp ngưỡng va chạm.
2. **`L01-6-07`, `L01-6-09`** — Hoàn thiện quan hệ nguyên nhân với bài toán con, ưu tiên H3, H5, H7.
3. **`L01-6-10`** — Để lời giải thực sự trả lời yêu cầu giải thích, nhất là câu (b) và (c).
4. **`L01-6-08`** — Thể hiện cả thăm dò và khai thác, nối giá trị của mẫu quảng cáo với xác suất nhấp.
5. **`L01-6-01`, `L01-6-02`, `L01-6-13`** — Làm rõ chủ thể của kỳ vọng, đại lượng xếp hạng chính sách và lý do quy tắc chọn ô 5 vi phạm định nghĩa chính sách.
6. **`L01-6-03`, `L01-6-04`, `L01-6-05`** — Tinh chỉnh trình tự hiện hình và nhãn mục tiêu. Giữ nguyên nội dung toán học đã được kiểm tra.

Sau vòng này, phần có thể giữ gần như nguyên vẹn để dựng là `L01-6-03`–`L01-6-04`. Phần cần đầu tư công sức biên tập nhất là `L01-6-06`.

## 6. Câu hỏi cho tác giả

Không có điểm trừ nào chỉ khắc phục được bằng cách thay đổi luật cố định của học phần.

Các vấn đề còn lại đều có thể xử lý bằng biên tập mặt trang, thay nhãn, điều chỉnh lớp hình và trình tự hiện dần trong 14 trang hiện có.

## 7. Bảng điểm

Điểm chấm cho **bản sau chỉnh sửa hiện tại**, trước khi áp dụng các đề xuất mới, theo nghĩa khái niệm của hai tiêu chí liên quan đến thuật toán.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. Kể lại được mục đích, lý do và hành trình của mạch, còn phải suy ra một số động cơ của các bài toán con ở `L01-6-07`–`L01-6-09`. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Sinh viên tự giải thích được ví dụ đổi mã hóa, đặt sai và bài toán một bước, còn thiếu lý do của ba trường hợp ở `L01-6-06`. |
| Mạch dẫn dắt | 9 | Mốc 9. Hai chỗ chuyển thiếu lý do của vòng trước đã được sửa, trình tự từ giả thuyết đến bài tập tổng hợp hợp lý và không có trang thừa. |
| Trực quan hóa | 8,5 | Mốc 8–9. Cây xác suất, hai lịch sử và bản đồ nhiều lớp đều mang ý chính, còn trường hợp ngưỡng va chạm ở `L01-6-06` chưa có trực giác tương xứng. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8–9. `L01-6-03`–`L01-6-04` đã nối trọn vẹn nhánh cây, xác suất, thay số và quyết định, còn \(T\) và chính sách chi phối kỳ vọng ở `L01-6-01` chưa được nhắc rõ. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Ví dụ đổi mã hóa và hình hai lịch sử đã có lập luận trực quan, nhưng kết luận về ngưỡng an toàn ở `L01-6-06` và lời giải `L01-6-10` còn thiếu lý do. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8–9. Đã nối đủ bảy hệ quả với bảy phần và có bài toán minh họa H3, còn một số quan hệ nguyên nhân ở H3, H5, H7 cần được nói rõ trên hình. |
