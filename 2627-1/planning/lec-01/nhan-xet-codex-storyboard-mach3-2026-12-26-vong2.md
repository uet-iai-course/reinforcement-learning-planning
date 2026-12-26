# Nhận xét của Codex: storyboard mạch 3 "Phần thưởng và lợi tức", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 14 trang (L01-2-07, L01-4-09, L01-3-01, L01-3-00, L01-2-08, L01-3-02, L01-3-03, L01-3-04, L01-3-05, L01-3-06, L01-3-09, L01-3-07, L01-3-08, L01-3-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach3-2026-12-26-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,79).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Phần thưởng và lợi tức", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Nhận xét storyboard mạch 3 — Phần thưởng và lợi tức

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng nội dung mục “Mặt trang” và mô tả hình dự kiến của `L01-3-00` đến `L01-3-10`.*

### 1.1. Ý đồ của mạch

Em thấy hai nước đi có thể nhận cùng phần thưởng ngay sau khi đi, dù một ván thắng và một ván thua. Vì vậy, để biết những gì xảy ra sau một nước đi, em cần tính cả những phần thưởng nhận được về sau. Phần này đi từ cách chấm điểm từng chuyển đến lợi tức, cách tính lợi tức ngược từ cuối lượt, giới hạn của lợi tức và lý do một ván chưa đủ để đánh giá một nước đi.

### 1.2. Các khái niệm và cách tính

#### Phần thưởng — `L01-3-01` đến `L01-3-03`

Phần thưởng là một số thực môi trường trả sau hành động của tác tử. Mỗi chuyển có một số, cách cho số do bài toán quy định và độ lớn của số đó có giới hạn.

- **Ví dụ.** Trong ván thắng, chuyển đầu nhận 0, chuyển sau nhận 1. Robot có thể nhận −0,1 mỗi lần di chuyển.
- **Phi ví dụ.** Câu “ô 9 đúng” là lời chỉ dẫn nước đi, không phải một số thực đánh giá chuyển vừa xảy ra.
- **Điều em hiểu thêm.** Phần thưởng có thể âm, bằng 0 hoặc dương. Trong Tic-tac-toe, thắng được 1, hòa và thua đều được 0.

Em còn phân vân về phi ví dụ “điểm cả ván”. Nếu điểm thắng ván được trả ở chuyển cuối thì em thấy nó vẫn là phần thưởng. Điều kiện khiến “điểm cả ván” trong bảng trở thành phi ví dụ **không rút ra được từ trang chiếu `L01-3-03`**.

#### Phần thưởng trễ và lượt — `L01-3-03`, `L01-3-04`

Em thấy từ cùng thế cờ \(p\) có hai diễn biến.

- X đánh ô 4, O đánh ô 1. X nhận 0, sau đó đánh ô 6 và thắng, nhận 1.
- X đánh ô 1, O đánh ô 9. X thua ngay và nhận 0.

Nước 4 đã góp phần tạo thành hàng thắng 4–5–6, dù ngay sau khi đánh nước ấy X chỉ nhận 0. Đó là điều em hiểu về phần thưởng trễ.

Một lượt gồm các chuyển cho tới khi kết thúc. Trong hình, ván thắng có hai chuyển, ván thua có một chuyển. Em đếm theo hành động của X và tính cả phản hồi của O trong cùng chuyển nếu có.

Đứng sau chuyển đầu của ván thắng, em mới nhìn thấy một phần của lượt vì vẫn còn chuyển tiếp theo. Ở ván thua, một chuyển đã tạo thành cả lượt.

#### Lợi tức — `L01-3-05`, `L01-3-06`, `L01-3-09`

Lợi tức tại một thời điểm là tổng tất cả phần thưởng còn nhận được sau thời điểm đó cho tới hết lượt.

- **Ví dụ.** Trong ván thắng, lúc bắt đầu em còn nhận 0 và 1 nên lợi tức bằng 1. Sau chuyển đầu, em còn nhận 1 nên lợi tức vẫn bằng 1. Khi ván kết thúc, lợi tức bằng 0.
- **Phi ví dụ.** Nếu đứng ở đầu ván thắng mà chỉ lấy số 0 đầu tiên thì em bỏ sót phần thưởng thắng ván. Nếu đứng ở cuối ván mà cộng hai phần thưởng đã nhận thì em tính nhầm phần quá khứ.
- **Trường hợp đặc biệt.** Khi chỉ còn một chuyển, phần thưởng của chuyển đó bằng lợi tức tại thời điểm ngay trước chuyển.
- **Điều em hiểu thêm.** Cùng chọn ô 4, X có thể thắng nếu O đi ô 1 và cũng có thể thua nếu O đi ô 9. Lợi tức phụ thuộc vào diễn biến thực tế của ván.

Em đã hiểu vì sao lợi tức phân biệt được hai ván ở `L01-3-04`, đồng thời hiểu vì sao chưa thể lấy lợi tức của một ván để kết luận nước 4 tốt đến đâu.

#### Cộng trực tiếp và tính ngược — `L01-3-05` đến `L01-3-07`

**Cộng trực tiếp.** Em chọn thời điểm cần xét, lấy tất cả phần thưởng từ chuyển kế tiếp tới cuối lượt rồi cộng lại.

Cách này giải quyết được vấn đề ban đầu vì nó tính cả những hậu quả xuất hiện muộn.

**Tính ngược.** Em tận dụng tổng phần thưởng đã tính ở thời điểm sau để tìm tổng tại thời điểm ngay trước đó.

Em thực hiện như sau.

1. Đặt lợi tức ở cuối lượt bằng 0 vì không còn phần thưởng nào.
2. Lùi về chuyển cuối, cộng phần thưởng của chuyển này với kết quả vừa có.
3. Tiếp tục lùi từng chuyển, mỗi lần cộng phần thưởng tương ứng với kết quả đã tính.
4. Dừng khi đã có lợi tức ở đầu lượt.

Trong ván thắng, em bắt đầu với 0, cộng 1 được 1, rồi cộng 0 vẫn được 1.

So với cộng trực tiếp cho từng thời điểm, tính ngược cho phép em dùng lại phần tổng đã biết. Cách này đúng vì toàn bộ phần thưởng còn lại gồm phần thưởng kế tiếp và những phần thưởng sau nữa.

Đây là cách tính trên một lượt đã biết diễn biến. Mạch chưa giới thiệu thuật toán học.

### 1.3. Kể lại các công thức chính

#### Mã hóa kết quả và phần thưởng — `L01-3-01`, `L01-3-02`

Ba số \((1,0,0)\) lần lượt ứng với thắng, hòa và thua. Mọi chuyển chưa kết thúc ván nhận 0.

Trong ký hiệu \(R_{t+1}\), em hiểu \(t\) là lúc chọn hành động \(A_t\), còn \(t+1\) là lúc nhận phần thưởng sau hành động đó. \(R_{\max}\) giới hạn độ lớn của phần thưởng, kể cả khi phần thưởng âm.

Cách mã hóa này cho biết X có thắng hay không, nhưng không phân biệt hòa với thua.

#### Định nghĩa lợi tức — `L01-3-05`, `L01-3-06`

\[
G_t=R_{t+1}+R_{t+2}+\dots+R_T,\qquad G_T=0.
\]

- \(t\) là thời điểm em đang đứng để xét phần còn lại của lượt.
- \(R_{t+1}\) là phần thưởng nhận ngay sau đó.
- Các số hạng tiếp theo là phần thưởng của mọi chuyển còn lại.
- \(T\) là thời điểm lượt kết thúc.
- \(G_t\) là tổng các phần thưởng kể trên.

Ở đầu ván thắng, em tính \(G_0=0+1=1\). Ở đầu ván thua, em tính \(G_0=0\). Hai tổng giúp em phân biệt được hai diễn biến mà phần thưởng đầu tiên chưa phân biệt được.

Tại thời điểm kết thúc, em không còn số nào để cộng nên lợi tức bằng 0.

#### Hệ thức truy hồi — `L01-3-07`

\[
G_t=R_{t+1}+G_{t+1},\qquad 0\le t<T,\qquad G_T=0.
\]

Số hạng đầu là phần thưởng của chuyển kế tiếp. Số hạng sau là tổng tất cả phần thưởng còn lại kể từ mốc kế tiếp, đã được tính sẵn.

Em nhìn thấy trực tiếp phần tổng được thay bằng \(G_{t+1}\) nhờ dấu ngoặc dưới công thức.

Bảng cho em kiểm tra lần lượt \(G_2=0\), \(G_1=1+0=1\) và \(G_0=0+1=1\).

#### Cận của lợi tức — `L01-3-08`

\[
|G_t|\le (T-t)R_{\max}\le LR_{\max}.
\]

- \(|G_t|\) là độ lớn của lợi tức.
- \(T-t\) là số chuyển còn lại trên lượt đang xét.
- \(R_{\max}\) giới hạn độ lớn phần thưởng của mỗi chuyển.
- \(L\) giới hạn số chuyển của cả lượt.

Em có thể lấy số chuyển còn lại nhân với độ lớn tối đa của mỗi phần thưởng để tìm một cận. Nếu chưa biết lượt sẽ dài bao nhiêu, em dùng giới hạn chung của độ dài lượt.

Trên hình, ván thắng có hai chuyển, mỗi phần thưởng có độ lớn không quá 1, nên em kiểm tra được:

\[
|G_0|=1\le 2\cdot1\le5\cdot1.
\]

Em hiểu số 5 là giới hạn chung được cho trên hình. Tuy nhiên, vì sao Tic-tac-toe có giới hạn bằng 5 và vì sao hình dành tới năm ô cho ván xuất phát từ \(p\) **không rút ra được từ trang chiếu `L01-3-08`**.

#### Các kết quả ứng dụng — `L01-3-09`

- Với Atari khi đánh giá, cộng các thay đổi điểm liên tiếp cho ra điểm cuối trừ điểm đầu.
- Với quảng cáo, cộng những lần nhận 1 cho ra số lần khách bấm.
- Với TD-Gammon, lợi tức cho biết ván có thắng hay không.
- Với robot, em hiểu \(1-3\cdot0{,}1=0{,}7\) là phần thưởng hút rác trừ chi phí của ba lần di chuyển.

Em suy được số lần di chuyển từ hệ số 3 trong biểu thức. Tuy nhiên, dữ kiện cho biết robot thực sự đã đi ba lần rồi hút được rác **không rút ra được từ trang chiếu `L01-3-09`** nếu chưa nhìn vào kết quả cần giải thích.

---

## 2. Đánh giá chung sau chỉnh sửa

**Bản sửa đã giải quyết tốt cả ba vấn đề lớn nhất của vòng nhận xét trước.** Sinh viên có thể theo dõi quá trình hình thành khái niệm lợi tức bằng chính hai ván cờ, tự thực hiện phép tính ngược và hiểu lập luận về cận.

Cải thiện đáng giá nhất nằm ở chuỗi `L01-3-04` → `L01-3-05` → `L01-3-06` → `L01-3-07`. Mỗi trang trả lời một thắc mắc tự nhiên của người mới học.

1. Hai nước cùng nhận 0 nhưng hai ván kết thúc khác nhau.
2. Cộng cả những phần thưởng về sau thì phân biệt được hai ván.
3. Thời điểm bắt đầu quyết định những phần thưởng nào được cộng.
4. Các tổng ở hai thời điểm liên tiếp có quan hệ với nhau, nên có thể tính ngược.

Đặc biệt, hình hai nhánh ở `L01-3-09` giúp tránh một kết luận sai rất dễ xuất hiện sau `L01-3-05`, rằng cứ chọn nước 4 thì lợi tức sẽ bằng 1.

Những vấn đề còn lại chủ yếu liên quan đến độ chính xác của phi ví dụ, nguồn gốc của một vài con số và thứ tự hiện nội dung. Có thể xử lý trong **11 trang, 18 phút hiện có**, giữ nguyên 72 trang của toàn bài.

## 3. Đối chiếu từng nhóm đề xuất của vòng trước

### 3.1. Những đề xuất đã thực hiện tốt

- **`L01-3-01` — Câu nối và bảng mã hóa.** Đã lấy lại hai số 0 từ mạch trước, tô đúng mũi tên phần thưởng và đặt ba kết quả thẳng hàng với ba số tương ứng. Sinh viên thấy ngay cách chấm điểm là một quy định của bài toán.

- **`L01-3-03` — Tách phần thưởng từng chuyển.** Đã thay cặp số dễ gây hiểu nhầm bằng \(R_1=0\), \(R_2=1\), đổi cột thành “Thuộc tính thiếu”, giữ phần thưởng âm của robot và chuyển nhận xét về phần thưởng trễ về cuối trang. Cách làm này đạt phần lớn mục đích của đề xuất cũ.

- **`L01-3-04` — Hai ván trên cùng trục thời gian.** Đã thực hiện gần như đầy đủ đề xuất về hình. Hai ván cùng xuất phát từ \(p\), hai số 0 được căn thẳng, có ngoặc chỉ một chuyển, có hai mốc kết thúc khác nhau, phần sau ván thua được để trống. Việc đánh dấu quân X ở ô 4 trên hàng thắng đặc biệt có ích cho trực giác gán công.

- **`L01-3-05` — Giữ cả hai ván khi hình thành lợi tức.** Đây là đề xuất được thực hiện tốt nhất. Hai tổng xuất hiện trước định nghĩa và câu kết trả lời đúng vấn đề vừa đặt ra. Sinh viên có thể tự giải thích vì sao cần thêm đại lượng \(G_t\).

- **`L01-3-06` — Trục thời gian và hai cách lấy sai.** Đã thay bảng chữ bằng ba ngoặc trên cùng một trục, giữ trường hợp đặc biệt ở chuyển cuối và chuyển câu hỏi tự kiểm tra về đúng nơi dễ nhầm nhất. Tốt hơn rõ rệt về mặt trực quan.

- **`L01-3-07` — Thứ tự tính ngược và chứng minh.** Đã có hàng kết thúc, hiện các hàng theo thứ tự \(2,1,0\), tô số lấy từ hàng trước, dùng dấu ngoặc nhận diện phần tổng còn lại và ghi miền áp dụng. Lỗi đảo thứ tự phụ thuộc của vòng trước đã được sửa hoàn toàn.

- **`L01-3-08` — Tách cận thành trang riêng.** Đã có hình, dòng thay số, lập luận về độ lớn và điều kiện cần giới hạn số chuyển. Trang này giải quyết được vấn đề quá tải ở `L01-3-07` cũ.

- **`L01-3-09` — Điều kiện của ứng dụng và tính ngẫu nhiên của lợi tức.** Đã ghi đúng “Atari khi đánh giá”, chênh lệch điểm cuối và đầu, đủ hai trường hợp nhận thưởng của quảng cáo và TD-Gammon. Hình hai nhánh cùng nước 4 thực hiện đúng đề xuất cũ và tạo đầu ra tốt cho mạch 4.

- **`L01-3-10` — Miền xét của câu (b).** Đã bổ sung các bước \(0,1,2,3\), khớp Bài tập 01.3 trong ghi chú. Không còn sự mơ hồ về việc có xét thời điểm kết thúc hay không.

### 3.2. Những đề xuất mới thực hiện một phần

- **`L01-3-03` — Hiểu trực quan thuật toán.** Phi ví dụ về điểm cả ván vẫn thiếu điều kiện quyết định. Đây là chỗ có thể khiến sinh viên hiểu sai chính cách mã hóa vừa học.

- **`L01-3-08` — Liên kết ví dụ–toán.** Đã có đủ hai tầng cận và dòng thay số, nhưng hình chưa phân biệt rõ giới hạn chung của trò chơi với số chuyển có thể thực hiện từ thế cờ đang xét.

- **`L01-3-09` — Liên kết ví dụ–toán.** Đã đưa chi phí di chuyển và phần thưởng hút rác về cùng một hàng. Số lần di chuyển vẫn chỉ xuất hiện trong biểu thức kết quả.

- **`L01-3-04`, `L01-3-08`, `L01-3-09` — Từ lý thuyết đến thuật toán.** Ba hướng mở sang bài toán gán công, đặc tả lượt không giới hạn và đánh giá nước đi đều đã có căn cứ trên mặt trang. Hướng đánh giá nước đi rõ nhất. Hướng gán công vẫn phụ thuộc nhiều vào việc sinh viên tự diễn giải quân X được đánh dấu.

## 4. Những điểm cần sửa trước khi dựng

### 4.1. Làm rõ tại sao điểm cả ván có thể là phi ví dụ

**`L01-3-03` — Hiểu trực quan thuật toán; Liên kết ví dụ–toán**

Đây là điểm cần sửa trước hết.

Sinh viên vừa thấy ở `L01-3-01` rằng thắng ván được 1 và số này được trả ở chuyển cuối. Hai trang sau, sinh viên lại đọc thấy “điểm cả ván” nằm trong cột phi ví dụ.

Hai cách trình bày hiện tại dễ tạo cảm giác mâu thuẫn.

Định nghĩa 01.7 trong `ghi-chu.md` đã phân biệt rất rõ trường hợp này. Điểm tổng kết vi phạm định nghĩa khi nó được ghi riêng, không gắn với chuyển nào. Nếu môi trường gán kết quả ấy cho chuyển cuối và các chuyển còn lại nhận 0 thì cách chấm hoàn toàn hợp lệ.

**Đề xuất sửa trực tiếp ô phi ví dụ ở `L01-3-03`:**

> Điểm tổng không gắn chuyển

Giữ ô “Thuộc tính thiếu” là “mỗi chuyển một số”.

Ngoài ra, có thể rút gọn ô “ô 9 đúng” thành:

> “Ô 9 đúng” — chỉ dẫn

Cụm này vừa tiết kiệm chỗ vừa giữ được liên hệ với sự phân biệt phần thưởng và nhãn ở mạch 2.

Với hai phi ví dụ đã chỉnh, sinh viên có thể tự kiểm bằng hai câu hỏi khác nhau trong đầu. Tín hiệu có phải một con số hay không và con số ấy được trả cho chuyển nào.

### 4.2. Phân biệt giới hạn chung với số chuyển còn có thể xảy ra

**`L01-3-08` — Liên kết ví dụ–toán; Trực quan hóa**

Công thức cận và dòng thay số đều đúng. Vấn đề nằm ở ý nghĩa của dải năm ô.

Theo Định nghĩa 01.10, X đi nhiều nhất năm nước trong một ván Tic-tac-toe. Đây là giới hạn chung của trò chơi. Trong khi đó, thế cờ \(p\) chỉ còn bốn ô trống và hai người luân phiên đặt quân. Từ \(p\), X còn có thể đi nhiều nhất hai nước.

Do đó, ba ô mờ phía sau hai ô đầu dễ khiến sinh viên tưởng rằng ván đang xét còn có thể kéo dài thêm ba chuyển.

**Đề xuất hình tại `L01-3-08`:**

- Dải trên gồm hai ô ghi 0 và 1, có ngoặc \(T=2\), nhãn “Ván từ \(p\)”.
- Dải dưới gồm năm ô viền mảnh, có ngoặc \(L=5\), nhãn “Toàn trò chơi”.
- Căn hai dải từ cùng một mép trái để so sánh độ dài.
- Không nối ba ô còn lại vào diễn biến của ván thắng.

Có thể thay câu đầu bằng:

> X đi tối đa 5 nước mỗi ván. Mỗi phần thưởng có độ lớn tối đa 1.

Giữ hai công thức và câu giải thích về độ lớn của tổng. Nếu cần giảm mật độ, rút câu kết thành:

> Cận cần giới hạn độ dài.

Ở phiên bản này, sinh viên biết nguồn gốc của cả hai số 2 và 5, đồng thời thấy một cận chung có thể rộng hơn nhiều so với điều xảy ra trong một lượt cụ thể.

### 4.3. Cho sinh viên thấy dữ kiện tạo ra hệ số 3

**`L01-3-09` — Liên kết ví dụ–toán**

So với vòng trước, hàng robot đã tiến bộ đáng kể. Sinh viên nhìn được phép cộng có chi phí âm và có phần thưởng dương bù lại.

Tuy nhiên, hàng hiện tại cho biết cách chấm điểm mỗi hành động rồi đưa ngay kết quả \(1-3\cdot0{,}1\). Sinh viên phải đọc ngược kết quả để đoán xem robot đã làm gì.

Đề xuất sửa ba ô của hàng robot như sau.

- **Hệ thống:** Robot đi 3 lần rồi hút rác.
- **Phần thưởng:** Đi −0,1, hút rác +1.
- **Lợi tức:** \(1-3\cdot0{,}1=0{,}7\).

Cần ghi “hút rác” thay cho “hút” vì theo Ví dụ 01.5, hút ở ô sạch nhận 0.

Đây vẫn là một dòng kết quả của ví dụ phụ, phù hợp TB25. Không cần thêm bảng tính ngược cho robot.

### 4.4. Điều chỉnh thứ tự hiện để câu hỏi thực sự kiểm tra sinh viên

**`L01-3-06` — Mạch dẫn dắt; Trực quan hóa**

Trục thời gian mới rất tốt, nhưng lớp nền hiện đã ghi sẵn cả ba kết quả, trong đó có số 0 ở mốc 2. Sau đó mới xuất hiện câu hỏi liệu tổng hai phần thưởng có phải \(G_2\) hay không.

Sinh viên có thể trả lời bằng cách nhìn số 0 đã được cho sẵn. Cơ hội tự xác định phạm vi lấy tổng bị giảm đi.

**Đề xuất thứ tự hiện tại `L01-3-06`:**

1. Hiện trục thời gian, hai phần thưởng và hai ngoặc xuất phát từ mốc 0, mốc 1.
2. Hiện phi ví dụ chỉ khoanh phần thưởng đầu, kèm nhãn “thiếu thưởng cuối”.
3. Hiện câu hỏi hiện có, để vị trí kết quả ở mốc 2 trống.
4. Sau khi sinh viên trả lời, hiện vạch đứng tại mốc 2, làm mờ phần quá khứ, hiện kết quả 0 cùng lời giải.

Ngoài ra, nên thay nhãn “chuyển cuối: R = G” bằng cặp chỉ số cụ thể \(G_1=R_2\) trên hình. Sinh viên sẽ thấy rõ hai đại lượng bằng nhau về giá trị nhưng mang chỉ số khác nhau.

Thay đổi này không tăng lượng kiến thức và vẫn giữ đúng một hộp “Câu hỏi:” trong mạch.

### 4.5. Để ví dụ dẫn tới hệ thức truy hồi

**`L01-3-06` → `L01-3-07` — Mạch dẫn dắt**

Storyboard đầu mạch dự kiến đi từ các đẳng thức số cụ thể đến hệ thức tổng quát. Mặt trang `L01-3-07` hiện lại đưa mệnh đề và hai công thức trước, sau đó mới hiện bảng tính tay.

Đây là một điểm lệch nhỏ giữa trình tự dự kiến và trình tự sinh viên thực sự tiếp nhận.

Sinh viên vừa có đủ ba lợi tức trên trục thời gian của `L01-3-06`. Có thể tận dụng chính kết quả ấy để cho sinh viên phát hiện quan hệ giữa hai tổng liên tiếp.

**Đề xuất tại `L01-3-07`:**

- Khi chuyển trang, giữ lại ba mốc thời gian và các kết quả vừa có, dưới dạng phần bảng đã biết.
- Tô số 1 ở mốc cuối có hành động và số 0 tại mốc kết thúc, cho thấy phép cộng \(1+0=1\).
- Hiện công thức tổng có dấu ngoặc dưới phần còn lại, rồi hiện hệ thức tổng quát.
- Hoàn tất bảng tính ngược theo đúng thứ tự hiện tại.

Có thể tận dụng các ô của chính bảng tính tay để thực hiện hiệu ứng này, không thêm công thức hiển thị thứ ba.

Điều cần giữ là thứ tự phụ thuộc \(G_2\) → \(G_1\) → \(G_0\). Bản sửa đã làm đúng điều đó.

### 4.6. Làm rõ hai kiểu đặt phần thưởng bằng bảng ứng dụng

**`L01-3-03`, `L01-3-09` — Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán**

Hai khái niệm chính hiện đã có định nghĩa, ví dụ, phi ví dụ, tính chất và liên hệ thực tế. Phần phân loại còn thiên về việc để sinh viên tự nhận ra.

Bảng `L01-3-09` đã có sẵn dữ liệu để làm nổi bật hai trường hợp.

- Phần thưởng có thể khác 0 ở nhiều chuyển, như thay đổi điểm trên Atari, các lần bấm quảng cáo và chi phí di chuyển của robot.
- Phần thưởng khác 0 chỉ có thể xuất hiện ở chuyển cuối, như Tic-tac-toe trong ví dụ chung và TD-Gammon.

Đề xuất xếp ba hàng Atari, quảng cáo, robot cạnh nhau, đặt TD-Gammon ở cuối và dùng một đường phân nhóm mảnh. Khi hiện bảng, tô lần lượt các ô phần thưởng của từng nhóm.

Có thể thêm hai nhãn hình ngắn “Nhiều chuyển” và “Chỉ chuyển cuối” nếu bố cục cho phép.

Cách phân nhóm này giúp sinh viên nhận ra lợi tức vận dụng cùng một định nghĩa cho cả hai kiểu tín hiệu. Nó cũng làm rõ lý do phần thưởng trễ tạo ra khó khăn riêng.

## 5. Từ khái niệm đến bài toán con

Đối chiếu với `storyboard-chung.md` và mục 6.4 của `ghi-chu.md`, mạch 3 đã chuẩn bị khá tốt cho các phần sau của học phần. Có thể làm rõ hơn một số quan hệ mà không đưa thêm thuật toán hay tên bài sau lên mặt trang.

### 5.1. Phần thưởng do bài toán quy định dẫn tới bài toán chọn cách chấm

**`L01-3-01`, `L01-3-02` — Từ lý thuyết đến thuật toán**

Mã hóa \((1,0,0)\) thể hiện một quyết định quan trọng. Với cách chấm này, X thắng được phân biệt với hai kết quả còn lại, còn hòa và thua được đối xử giống nhau.

Đây là cơ sở để sau này đặt vấn đề liệu cách chọn phần thưởng có phản ánh đúng mục tiêu bằng lời hay không.

Có thể đặt một đường bao mảnh quanh hai ô 0 ứng với hòa và thua khi bảng `L01-3-01` hiện đầy đủ. Sinh viên sẽ nhận ra thông tin nào đã bị cách chấm điểm bỏ qua.

### 5.2. Phần thưởng trễ dẫn tới bài toán gán công

**`L01-3-04` — Từ lý thuyết đến thuật toán**

Việc đánh dấu quân X ở ô 4 đã thực hiện đúng hướng của nhận xét trước. Có thể tăng sức giải thích của hình bằng cách nối trực tiếp nước đi nhận 0 với hàng thắng.

Đề xuất giữ cùng một đường viền quanh ô 4 khi quân này xuất hiện ở bàn \(q\) và khi nó nằm trong hàng thắng 4–5–6. Khi hiện bàn thắng, làm sáng lại nhãn phần thưởng 0 của chuyển đầu.

Sinh viên sẽ thấy một nước có đóng góp vào kết quả cuối dù chưa nhận được phần thưởng dương ngay lúc thực hiện. Đây là trực giác cần thiết cho bài toán gán công trong hệ quả H3.

### 5.3. Lợi tức thay đổi dẫn tới bài toán đánh giá

**`L01-3-09` — Từ lý thuyết đến thuật toán**

Phần này đã đạt yêu cầu rất tốt.

Có một sự đối chiếu quan trọng giữa hai hình của mạch.

- `L01-3-04` giữ nguyên thế cờ xuất phát, thay đổi nước đầu của X.
- `L01-3-09` giữ nguyên cả thế cờ xuất phát lẫn nước đầu của X, thay đổi phản hồi của O.

Nhờ đó, sinh viên hiểu được hai vấn đề khác nhau. Phần thưởng tức thời chưa phản ánh hết hậu quả, còn lợi tức của một ván chưa đủ để đánh giá một quyết định trước khi biết diễn biến.

Nên giữ nguyên câu kết:

> Một ván chưa đủ để đánh giá nước 4.

Câu này nối rất tốt với câu mở `L01-4-01` về việc phải chọn nước trước khi biết lợi tức.

### 5.4. Cận hữu hạn dẫn tới bài toán đặc tả lượt không giới hạn

**`L01-3-08` — Từ lý thuyết đến thuật toán; Cân bằng trực giác–chứng minh**

Câu cuối về điều kiện giới hạn số chuyển đã thực hiện đúng đề xuất cũ và tạo căn cứ cho hệ quả H1.

Khi dựng, nên cho ngoặc \(L=5\) và vế \(LR_{\max}\) sáng lên cùng lúc với câu kết. Sinh viên sẽ nhận ra chính giả thiết nào được dùng để có cận chung.

Cần giữ cách diễn đạt giới hạn của **cận này**. Nếu bỏ giới hạn độ dài, lập luận hiện tại không còn bảo đảm một cận hữu hạn chung. Điều đó chưa có nghĩa mọi lượt không giới hạn đều có lợi tức vô hạn.

## 6. Kiểm tra tính nhất quán và mật độ trước khi dựng

### 6.1. Đồng bộ phần mô tả đầu mạch

**Mục “Cụm khái niệm” của `storyboard-mach.md` — Mạch dẫn dắt**

Phần mô tả đầu mạch vẫn còn một số vị trí của phiên bản trước.

- Lợi tức thay đổi theo phản hồi của O hiện được minh họa ở `L01-3-09`, không còn ở `L01-3-06`.
- Cận đã chuyển sang `L01-3-08`.
- Liên hệ thực tế đã chuyển sang `L01-3-09`.
- Câu hỏi đã chuyển sang `L01-3-06`.

Nên cập nhật mục này theo đúng mặt trang và bảng khái niệm 1.6 trong `storyboard-chung.md`.

Đây là lỗi đồng bộ của kịch bản. Tôi không trừ thêm điểm cho trải nghiệm của sinh viên vì thứ tự các trang chi tiết đã được mô tả đúng.

### 6.2. Những trang cần đo lại khi dựng

- **`L01-3-03` — Hiểu trực quan thuật toán.** Bảng ba cột cùng câu kết có mật độ khá sát trần. Ưu tiên giữ điều kiện làm nên phi ví dụ, rút các cụm lặp trong bảng.
- **`L01-3-04` — Trực quan hóa.** Hình rộng 900 px có nhiều bàn cờ, mũi tên và lớp tô. Cần kiểm tra độ đọc được của các ô số và mốc kết thúc ở kích thước trình chiếu thật.
- **`L01-3-07` — Liên kết ví dụ–toán.** Kiểm tra số ký hiệu nội dòng trong tiêu đề cột, câu mệnh đề và câu chứng minh. Có thể đổi câu đầu thành “**Mệnh đề.** Với một lượt hữu hạn.” để tránh lặp ký hiệu \(T\) đã có trong công thức.
- **`L01-3-09` — Trực quan hóa.** Bảng bốn hàng và hình phân nhánh cần hai nhịp hiện rõ ràng. Sau khi đọc bảng, có thể làm mờ bảng để tập trung vào hình cùng nước 4. Đo lại cả số âm tiết và số ký hiệu nội dòng sau khi chỉnh hàng robot.

Các tệp được cung cấp chưa có kết quả lint chi tiết hoặc bản SVG đã dựng. Tôi không tính lỗi vượt trần cụ thể khi chưa có số đo xác nhận.

## 7. Thứ tự ưu tiên chỉnh sửa

**Ưu tiên cao — sửa để sinh viên tự kể lại đúng.**

1. `L01-3-03` — Làm rõ điểm tổng không gắn với chuyển nào.
2. `L01-3-08` — Tách giới hạn chung năm nước khỏi diễn biến thực tế từ \(p\).
3. `L01-3-09` — Ghi rõ ba lần di chuyển và một lần hút được rác.

**Ưu tiên tiếp theo — cải thiện trình tự tiếp nhận.**

4. `L01-3-06` — Giấu kết quả tại mốc 2 cho tới khi hiện lời giải.
5. `L01-3-07` — Dùng quan hệ giữa các kết quả cụ thể để dẫn vào hệ thức tổng quát.
6. `L01-3-04`, `L01-3-09` — Làm rõ đóng góp của nước nhận 0 và hai kiểu xuất hiện phần thưởng.

Không cần thêm trang, thêm ví dụ tính tay đầy đủ hoặc mở rộng phạm vi kiến thức của Bài 01.

## 8. Câu hỏi cho tác giả

Không có vấn đề nào trong lần nhận xét này chỉ có thể giải quyết bằng cách vi phạm luật cố định của học phần.

## 9. Bảng điểm

Điểm dành cho **storyboard sau chỉnh sửa hiện tại**, trước khi áp dụng các đề xuất mới. Việc đánh giá trực quan dựa trên mô tả hình và thứ tự hiện dự kiến.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. `L01-3-01`, `L01-3-05` và `L01-3-09` đã khép được vấn đề từ phần thưởng tức thời tới nhu cầu đánh giá, còn một số chi tiết trong lời kể cần suy đoán. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9. Sinh viên kể được cách tính và lý do tính ngược, nhưng phi ví dụ về điểm cả ván ở `L01-3-03` còn thiếu điều kiện quyết định. |
| Mạch dẫn dắt | 8,5 | Mốc 8–9. Đã sửa đúng hai bước chuyển lớn của vòng trước, còn thứ tự tiết lộ đáp án ở `L01-3-06` và bước dẫn từ số cụ thể tới truy hồi ở `L01-3-07`. |
| Trực quan hóa | 8,5 | Mốc 8–9. Hình đã mang phần lớn lập luận của mạch, nhưng dải năm ô ở `L01-3-08` và nhãn bằng nhau ở `L01-3-06` còn có thể gây hiểu nhầm. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8–9. Các tổng và hệ thức truy hồi đã có đường thay số đầy đủ, còn nguồn gốc của số 5 ở `L01-3-08` và hệ số 3 ở `L01-3-09` chưa hiện rõ. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9. `L01-3-07` cho thấy trực tiếp phép tách tổng và `L01-3-08` có cả minh họa, bất đẳng thức lẫn lý do áp dụng được với phần thưởng âm. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8–9. `L01-3-08` và `L01-3-09` đã mở rõ bài toán đặc tả và đánh giá, còn bài toán gán công ở `L01-3-04` chủ yếu được gợi qua hình. |
