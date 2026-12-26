# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Phần thưởng và lợi tức", Bài 01 (2026-12-26)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 14 trang (L01-2-07, L01-4-09, L01-3-01, L01-3-00, L01-2-08, L01-3-02, L01-3-03, L01-3-04, L01-3-05, L01-3-06, L01-3-09, L01-3-07, L01-3-08, L01-3-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach3-2026-12-26-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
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
Đã đọc xong storyboard mạch 3, nhận xét vòng trước, phần chung và ghi chú mục 3 và 6.4. Báo cáo đầy đủ ở dưới.

# Nhận xét storyboard mạch 3 "Phần thưởng và lợi tức", Bài 01 (vòng 3)

## 1. Kể lại như sinh viên

*Chỉ dùng mục "Mặt trang" và mô tả hình của `L01-3-00` … `L01-3-10`.*

### 1.1. Ý đồ của mạch

Ở mạch trước em thấy nước 1 và nước 4 cùng nhận 0, dù một nước dẫn tới thua và một nước dẫn tới thắng. Vậy một phần thưởng không cho biết nước nào tốt, nên cần một con số gom cả phần ván sau mỗi nước. Mạch đi theo thứ tự: cách chấm mỗi chuyển (phần thưởng), rồi tổng phần thưởng tới hết lượt (lợi tức), cách tính lợi tức ngược từ cuối, cận của lợi tức khi lượt có giới hạn, và cuối cùng là chỗ còn thiếu: cùng nước 4 mà lợi tức có thể là 1 hoặc 0, nên một ván chưa đủ để đánh giá nước đi.

Phần ý đồ em kể lại được đủ, từ `L01-3-01`, `L01-3-04`, `L01-3-05` và `L01-3-09`.

### 1.2. Các khái niệm (định nghĩa, ví dụ, phi ví dụ, vì sao)

**Phần thưởng (`L01-3-01` … `L01-3-03`).**
- Định nghĩa: là số môi trường trả sau mỗi hành động. Đó là một số thực có độ lớn bị chặn, mỗi chuyển một số, và do bài toán quy định. Trong cờ: thắng được 1, hòa và thua được 0, các chuyển khác được 0.
- Ví dụ: ván thắng có R₁ = 0, R₂ = 1. Robot nhận −0,1 mỗi lần đi, tức phần thưởng có thể âm.
- Phi ví dụ: câu "ô 9 đúng" là lời chỉ dẫn, không phải con số. "Điểm cả ván, không gắn chuyển" vi phạm điều "mỗi chuyển một số".
- Tính chất: Tic-tac-toe chỉ thưởng ở chuyển cuối, nên phần thưởng bị trễ.
- Chỗ em còn vướng: thắng được 1 ở chuyển cuối thì chính là "điểm cả ván". Vậy khi nào điểm cả ván hợp lệ? Em đoán được là khi nó được gán vào một chuyển, nhưng trang không nói mã hóa (1,0,0) làm đúng việc đó. Câu nối chuyển cuối với điểm cả ván **không rút ra được từ trang chiếu `L01-3-03`**.
- "Một chuyển" của Tic-tac-toe gồm nước X cộng nước đáp của O. Em chỉ thấy điều này nhờ ngoặc "một chuyển" ở hình `L01-3-04`, tức là sau định nghĩa hai trang. Nếu mạch 2 chưa gọi tên "chuyển" thì nghĩa của từ này ở `L01-3-02`, `L01-3-03` phải đoán.

**Lượt (`L01-3-04`).** Lượt là dãy chuyển tới khi kết thúc ở T, tối đa L chuyển. Ván thắng có T = 2, ván thua có T = 1, nên T thay đổi theo ván. Giá trị của L chưa có ở trang này, phải tới `L01-3-08` mới có.

**Lợi tức (`L01-3-05`, `L01-3-06`).**
- Định nghĩa: lợi tức từ bước t là tổng các phần thưởng sau bước t tới hết lượt. Ván thắng cho G₀ = 0 + 1 = 1, ván thua cho G₀ = 0, nên lợi tức phân biệt được hai ván.
- Ví dụ: trên trục 0, 1, 2 của ván thắng có G₀ = 1, G₁ = 1 và G₂ = 0. Ở chuyển cuối, lợi tức bằng phần thưởng.
- Phi ví dụ: chỉ lấy số 0 đầu thì thiếu thưởng cuối. Cộng R₁ + R₂ ở mốc 2 là cộng thưởng đã nhận trước, không phải G₂.
- Chỗ trình bày làm hỏng câu hỏi: lớp nền của hình đã ghi sẵn **0** ở mốc 2 trước khi hộp "Câu hỏi:" hiện, nên em trả lời bằng cách nhìn hình chứ không phải bằng cách suy luận (`L01-3-06`).

**Tính ngược bằng hệ thức truy hồi (`L01-3-07`).** Ý tưởng: tổng còn lại tại t bằng phần thưởng kế tiếp cộng tổng còn lại tại t + 1. Em làm theo các bước sau:
1. Đặt lợi tức lúc hết lượt bằng 0.
2. Lùi một chuyển, cộng phần thưởng của chuyển đó vào số vừa có.
3. Lặp lại tới đầu lượt.

Cách này đúng vì phần sau số hạng đầu chính là lợi tức ở bước sau, như dấu ngoặc dưới công thức chỉ ra. So với cộng thẳng, mỗi hàng dùng lại số của hàng trên. Có một điều **không rút ra được từ trang chiếu `L01-3-07`**: tính ngược chỉ làm được khi đã có cả lượt. Đây lại là giới hạn mở ra các phần sau.

**Cận (`L01-3-08`).** Mỗi phần thưởng có độ lớn không quá R_max, nên độ lớn của lợi tức không vượt số chuyển còn lại nhân R_max, và cũng không vượt L·R_max. Lý do là độ lớn của tổng không vượt tổng các độ lớn. Cận cần số chuyển có giới hạn.
- Số 5 giờ em hiểu là "X đi tối đa 5" nhờ nhãn mới.
- Còn **không rút ra được từ trang chiếu `L01-3-08`**: (i) số 1 trong "2·1" là R_max = 1 của cờ, trang không ghi ra; (ii) vì sao dải của ván từ p lại nối thêm ba ô mờ. Em dễ tưởng ván còn có thể kéo dài thêm ba chuyển sau khi X thắng; (iii) cận dùng để làm gì.

**Liên hệ thực tế và lối ra (`L01-3-09`).**
- Atari: lợi tức là điểm cuối trừ điểm đầu. Quảng cáo: lợi tức là số lần bấm. TD-Gammon: lợi tức là 1 khi thắng. Robot: lợi tức là 1 − 3·0,1.
- Hình hai nhánh cùng nước 4: lợi tức là 1 hoặc 0 tùy O, nên một ván chưa đủ để đánh giá nước 4.
- Các chỗ **không rút ra được từ trang chiếu `L01-3-09`**:
  - Chữ "khi đánh giá" sau Atari để phân biệt với cái gì.
  - "1 khi hút": hút ở ô sạch có được 1 không.
  - Vì sao trang chuyển từ bảng hệ thống sang một hình ván cờ. Trang không có câu nối, tiêu đề cũng không nói tới hình.

**Bài tập (`L01-3-10`).** Đề cho dãy (0, −1, 0, 1). Em vừa thấy robot "−0,1 mỗi lần đi", vậy sao các lần đi ở đây được 0? Việc bài tập dùng cách chấm không có chi phí di chuyển **không rút ra được từ trang chiếu `L01-3-10`**.

### 1.3. Các công thức chính

- **(3.1) `L01-3-05`.** G_t là lợi tức đứng ở bước t. (1) R_{t+1} là phần thưởng ngay sau t. (2) R_{t+2} + … + R_T là các phần thưởng còn lại tới hết lượt, T là lúc lượt kết thúc. G_T = 0 vì không còn gì để cộng; em chỉ hiểu điều này nhờ trục ở `L01-3-06`. Dòng thay số: G₀ = 0 + 1 = 1 (ván thắng), G₀ = 0 (ván thua). Kể lại được đủ.
- **(3.2) `L01-3-07`.** R_{t+1} là thưởng kế tiếp, G_{t+1} là tổng còn lại đã tính ở hàng trên. Kết quả G_t dùng tiếp cho hàng dưới. Dòng thay số 0 → 1 + 0 = 1 → 0 + 1 = 1. Kể lại được đủ.
- **Cận `L01-3-08`.** |G_t| là độ lớn của lợi tức. T − t là số chuyển còn lại; em phải tự suy ra, vì hình chỉ ghi "T = 2". R_max chặn mỗi số hạng. L là giới hạn chung. Thay số được nhưng phải đoán R_max = 1.

---

## 2. Đối chiếu đề xuất của vòng trước

| Đề xuất vòng trước | Trạng thái | Đánh giá |
|---|---|---|
| 4.1 `L01-3-03`: phi ví dụ điểm cả ván cần điều kiện "không gắn chuyển" | Một phần, tốt | Ô đã ghi "điểm cả ván, không gắn chuyển", đúng ý chính của Định nghĩa 01.7. Còn thiếu vế "gán vào chuyển cuối thì hợp lệ" như mã hóa (1,0,0), nên vẫn có thể thấy mâu thuẫn với `L01-3-01`. |
| 4.2 `L01-3-08`: tách giới hạn chung khỏi diễn biến từ p | Một phần | Nhãn "X đi tối đa 5" đã cho biết số 5 từ đâu ra. Hình vẫn một dải, ba ô mờ nối liền sau ván thắng. Câu đầu chưa ghi R_max = 1. |
| 4.3 `L01-3-09`: dữ kiện ba lần đi | Một phần | Đã thêm "đi 3 lần, hút:", nhưng đặt trong cột kết quả. Vẫn ghi "hút" thay vì "hút được rác" (Ví dụ 01.5: hút ở ô sạch nhận 0). Chưa có "= 0,7". |
| 4.4 `L01-3-06`: giấu số 0 ở mốc 2, nhãn G₁ = R₂ | Chưa làm | Lớp nền vẫn có **0** ở mốc 2, nhãn vẫn là "chuyển cuối: R = G". |
| 4.5 `L01-3-07`: từ đẳng thức số sang hệ thức | Chưa làm | Mệnh đề và hai công thức vẫn đứng trước bảng. Mục "Từ ví dụ sang công thức" ở đầu mạch vẫn hứa thứ tự ngược lại. |
| 4.6 `L01-3-09`: nhóm "nhiều chuyển" và "chỉ chuyển cuối" | Chưa làm | |
| 5.1 `L01-3-01`: viền quanh hai ô 0 hòa và thua | Chưa làm | |
| 5.2 `L01-3-04`: nối nước 4 với hàng thắng | Giữ như cũ | Có đánh dấu X ở ô 4. Chưa có viền liên tục, chưa làm sáng lại nhãn R₁ = 0. |
| 5.3 Giữ câu "Một ván chưa đủ…" | Giữ | Tốt. |
| 5.4 `L01-3-08`: tô L = 5 và L·R_max cùng câu kết | Chưa ghi trong kịch bản | |
| 6.1 Đồng bộ mục "Cụm khái niệm" | Chưa làm | Xem mục 5 của báo cáo này. |
| 6.2 Đo lại mật độ | Không kiểm được | Mọi "Số đếm" đều ghi "xem mục 4", nhưng mục 4 không có trong tệp gửi chấm. |

Các mục "Quyết định" chưa ghi lại vòng sửa 3: `L01-3-08` chỉ có hai chữ "sửa nhãn", còn `L01-3-03`, `L01-3-09` không ghi gì. Nên ghi "Vòng sửa 3: …" để vòng sau đối chiếu được.

---

## 3. Những điểm cần sửa (theo thứ tự ưu tiên)

### 3.1. `L01-3-06`: câu hỏi bị lộ đáp án (Mạch dẫn dắt; Trực quan hóa)

Sinh viên đọc được G₂ = 0 trên hình trước khi được hỏi, nên hộp "Câu hỏi:" không còn kiểm tra gì. Đề xuất chia lại các lớp, không thêm chữ:
- **Nền:** trục 0, 1, 2; hai mũi tên mang 0 và 1; ngoặc từ mốc 0 ghi **1**; ngoặc từ mốc 1 ghi **1** kèm nhãn "G₁ = R₂" (thay "chuyển cuối: R = G", để thấy hai đại lượng bằng nhau về giá trị nhưng khác chỉ số). Tại mốc 2 đặt một ô viền đứt, ghi "?".
- **`-l1`:** khoanh 0 đầu, nhãn "thiếu thưởng cuối". Hộp "Câu hỏi:" hiện sau lớp này.
- **`-l2`, cùng lời giải:** vạch đứng tại mốc 2, hai phần thưởng tô mờ, nhãn "đã nhận trước". Ô "?" đổi thành **0** màu `\tB`.

### 3.2. `L01-3-08`: hình cận làm hiểu sai độ dài ván (Liên kết ví dụ–toán; Trực quan hóa)

Đề xuất hình hai dải, căn chung mép trái:
- **Dải trên:** hai ô viền đậm ghi 0 và 1, ngoặc "T − t = 2", nhãn "ván từ p".
- **Dải dưới:** năm ô viền mảnh, không ghi số, ngoặc "L = 5", nhãn "X đi tối đa 5". Không nối dải dưới vào diễn biến của ván.

Sửa chữ trên trang:
- Câu đầu: "Mỗi phần thưởng có độ lớn ≤ R_max; ở cờ R_max = 1." Như vậy có 2 ký hiệu nội dòng, vẫn dưới trần.
- Đưa câu "Độ lớn của tổng không vượt tổng các độ lớn." lên ngay sau công thức cận, trước dòng thay số, để lý do đứng trước con số.
- Khi hiện "Cận này cần số chuyển có giới hạn.", tô ngoặc L = 5 và vế L·R_max cùng lúc.

### 3.3. `L01-3-03`: nối phi ví dụ "điểm cả ván" với mã hóa (1,0,0) (Hiểu trực quan thuật toán)

Đổi dòng cuối thành: "Tic-tac-toe gán kết quả ván vào chuyển cuối: phần thưởng trễ." Câu này vẫn nêu phần thưởng trễ, đồng thời cho thấy điểm cả ván trở thành phần thưởng khi được gán vào một chuyển (Định nghĩa 01.7 của ghi chú). Số âm tiết gần như không đổi.

Để trực quan hơn, có thể thay bảng ba cột bằng **ma trận kiểm thuộc tính**:
- Bốn hàng: R₁ = 0, R₂ = 1 của ván thắng; −0,1 mỗi lần đi của robot; "ô 9 đúng"; điểm cả ván ghi riêng.
- Ba cột: một số thực · mỗi chuyển một số · do bài toán quy định.
- Ô ghi ✓ hoặc ✗; mỗi phi ví dụ có đúng một ✗ màu đỏ.

Bảng hiện xếp ví dụ và phi ví dụ cùng hàng, nên đọc theo hàng dễ hiểu nhầm rằng robot "thiếu mỗi chuyển một số". Ma trận bỏ được cách ghép hàng tùy ý đó và bỏ chữ trong cột "Thuộc tính thiếu". Tùy chọn: thêm hàng "điểm X tự ghi trong sổ" để thuộc tính thứ ba cũng có phi ví dụ. Hàng này dùng lại phi ví dụ "cuốn sổ X tự ghi" của mạch 2, không lấy ngoài ghi chú.

### 3.4. `L01-3-09`: chuyển đột ngột sang hình cùng nước 4; hàng robot (Mạch dẫn dắt; Liên kết ví dụ–toán; Trực quan hóa)

- **Câu nối trước hình**, vì trang đổi đối tượng từ hệ thống thật về ván cờ: "Ở cờ, lợi tức của một ván còn tùy O." (9 chữ). Nên tô hàng TD-Gammon khi hình hiện, vì ở đó lợi tức cũng là 1 hay 0 tùy diễn biến.
- **Hàng robot:** "−0,1 mỗi lần đi, +1 khi hút được rác" | "đi 3 lần rồi hút rác: 1 − 3·0,1 = 0,7".
- **"Atari khi đánh giá":** sinh viên chưa biết chuyện cắt thưởng (mạch 5), nên phải đoán chữ này đối lập với cái gì. Đề xuất ghi "Atari (DQN)", đúng câu của ghi chú mục 3.1. Điều kiện về cắt thưởng để mạch 5 nêu.
- **Trực quan hóa bảng:** thay chữ ở cột "Phần thưởng" bằng một **dải phần thưởng nhỏ** cho mỗi hàng, cùng kiểu ô với `L01-3-08`. Ô khác 0 màu `\tA`, ô bằng 0 để nhạt; tổng màu `\tB` ở bên phải. Dải không ghi dãy số tự đặt; chỉ hàng robot có số từ Ví dụ 01.5:
  - Atari: mọi ô ghi "Δ điểm";
  - quảng cáo: ô "0/1";
  - TD-Gammon: chỉ ô cuối khác 0;
  - robot: −0,1 · −0,1 · −0,1 · +1.

  Một đường mảnh chia hai nhóm "nhiều chuyển" (Atari, quảng cáo, robot) và "chỉ chuyển cuối" (TD-Gammon), nhãn ≤ 5 âm tiết. Như vậy cách phân loại phần thưởng (dày hay trễ) lên mặt trang mà không thêm khái niệm. Trang "So sánh …" có trần 60 nên còn chỗ.

### 3.5. `L01-3-10`: cách chấm của bài tập khác cách chấm vừa học (Liên kết ví dụ–toán)

Đổi câu đề thành: "Robot dãy bốn ô, đi không mất phí, va ghế nhận −1: dãy phần thưởng (0, −1, 0, 1); T = 4." Như vậy sinh viên không nghĩ mình quên khoản −0,1.

### 3.6. `L01-3-07`: đi từ số tới hệ thức, và nêu giới hạn của tính ngược (Mạch dẫn dắt; Từ lý thuyết đến thuật toán)

- Hiện bảng trước Mệnh đề. Ba giá trị G₂ = 0, G₁ = 1, G₀ = 1 đã có từ `L01-3-06`, nên cột G_t có thể ghi ngay "1 = 1 + 0", "1 = 0 + 1" như một điều quan sát được. Sau đó hiện hai công thức để khái quát. Vẫn giữ 2 công thức hiển thị và thứ tự 2 → 1 → 0.
- Đổi dòng Trực quan thành: "Ván đi xuôi; lợi tức tính ngược, cần cả lượt đã ghi." Ghi chú có cụm "một lượt đã ghi", và luật cho phép nêu giới hạn cụ thể của công cụ vừa học. Cụm này mở sẵn câu hỏi "học được trước khi lượt kết thúc không".
- Đổi tiêu đề thành "Hệ thức truy hồi của lợi tức", trùng cụm khóa ở `L01-3-00`, và đổi `data-buoc` thành `tinh-chat`. Tiêu đề hiện bắt đầu bằng "Ví dụ:" trong khi trang có Mệnh đề và Chứng minh.
- Đổi "**Mệnh đề.** Lượt kết thúc tại T:" thành "**Mệnh đề.** Với một lượt hữu hạn:" để bớt một ký hiệu nội dòng. Trang có T, G_{t+1} và ba tiêu đề cột, nên cần đo lại trần 4 ký hiệu.

### 3.7. Tinh chỉnh khác

- **`L01-3-02` (Hiểu trực quan thuật toán):** viết "mỗi chuyển (transition) một số, từ bước này sang bước sau", không thêm ký hiệu. Nếu mạch 2 chưa gọi tên "chuyển" thì đây là lần đầu của thuật ngữ.
- **`L01-3-04`:** trang này mở cụm lợi tức, nên `data-buoc` phải là `bai-toan` (quy ước ở `storyboard-chung.md`), không phải `tinh-chat`.

---

## 4. Từ khái niệm đến bài toán con

| Khái niệm hay hệ quả | Câu hỏi mở ra | Trên mặt trang | Đề xuất |
|---|---|---|---|
| Phần thưởng do bài toán quy định | Cách chấm có xếp chính sách đúng như mục tiêu không (mạch 6, giả thuyết phần thưởng) | Chỉ có câu "do bài toán quy định." | `L01-3-01`: khi bảng hiện đủ, viền mảnh quanh hai ô 0 của hòa và thua, nhãn "hòa như thua". Mạch 6 (đổi mã hóa ở p′) có chỗ tựa. |
| Phần thưởng trễ | Gán công cho nước trước phần thưởng (H3, phần III) | Quân X ở ô 4 được đánh dấu trên bàn thắng. | `L01-3-04` `-l1`: cung đứt nét từ nhãn R₂ = 1 ngược về mũi tên "X 4, O 1", làm sáng lại nhãn R₁ = 0. Ghi chú H3 dẫn đúng "nước 4 của ván thắng". |
| Hệ thức truy hồi | Tính hay học lợi tức khi chưa có cả lượt (phần II, III) | Không có. | Câu "cần cả lượt đã ghi" ở `L01-3-07` (mục 3.6). |
| Cận cần L hữu hạn | Lượt không giới hạn thì định nghĩa lại lợi tức (H1, phần I) | Có, rõ. | Tô L·R_max cùng câu kết (mục 3.2). |
| Lợi tức của một ván là số ngẫu nhiên | Đánh giá nước trước khi biết diễn biến: giá trị (mạch 4) | Có, rõ nhất trong mạch. | Câu nối ở `L01-3-09` (mục 3.4). |

---

## 5. Đồng bộ kịch bản (không trừ điểm trải nghiệm của sinh viên)

Mục "Cụm khái niệm" ở đầu mạch vẫn mô tả phiên bản trước:
- `-04` không còn "phần thưởng trễ"; dòng đó đã sang `-03`.
- `-06` không còn "lợi tức là số ngẫu nhiên"; nội dung đó nằm ở hình của `-09`.
- `-07` không còn "cận"; cận đã sang `-08`.
- Liên hệ thực tế là `-09`, không phải `-08`. Câu hỏi là `-06`, không phải `-09`.

Dòng "Từ ví dụ sang công thức: … 1 = 0 + 1, 1 = 1 + 0 thành (3.2)" đúng với đề xuất 3.6 nhưng chưa đúng với mặt trang `L01-3-07` hiện tại. Bảng 1.6 và bản đồ mạch trong `storyboard-chung.md` đã khớp các trang chi tiết.

---

## 6. Câu hỏi cho tác giả

- **Vị trí của "lợi tức là số ngẫu nhiên" (`L01-3-09`).** Theo NT-RL-19, đây là một tính chất của lợi tức và phải đứng trước bảng liên hệ thực tế. Hiện nó là lớp cuối của trang liên hệ thực tế. Muốn sửa triệt để phải có một trang riêng, mà deck đã ở trần 72. Ghép hình vào `L01-3-06` hay `L01-3-08` thì vượt mật độ trang có hình. Tôi không trừ điểm cho chỗ lệch thứ tự này, chỉ trừ cho chỗ chuyển thiếu câu nối, vì câu nối sửa được trong luật. Xin tác giả cho biết hình này được coi là "trạm dừng hay đầu ra của mạch", đặt sau liên hệ thực tế là hợp lệ, hay là tính chất phải đứng trước.

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9: vấn đề, lý do và lối ra kể lại được từ `L01-3-01`, `L01-3-04`, `L01-3-05`, `L01-3-09`, nhưng mục Kể lại còn chỗ không rút ra được ở `L01-3-08`, `L01-3-10`, nên chưa đủ điều kiện lên 9. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9: phần thưởng, lợi tức và tính ngược đều có định nghĩa, ví dụ, phi ví dụ kèm lý do; còn phải đoán quan hệ giữa "điểm cả ván" và chuyển cuối ở `L01-3-03`, và R_max = 1 ở `L01-3-08`. |
| Mạch dẫn dắt | 8,5 | Mốc 8–9: mỗi trang đẩy câu hỏi thêm một bước; còn đáp án lộ trước câu hỏi ở `L01-3-06`, thứ tự công thức trước số ở `L01-3-07` và chỗ chuyển thiếu câu nối ở `L01-3-09`. |
| Trực quan hóa | 8,5 | Mốc 8–9: hình hai ván, trục lợi tức và hình hai nhánh mang ý chính; dải năm ô ở `L01-3-08` còn gây hiểu sai, bảng `L01-3-03` và `L01-3-09` còn viết bằng chữ những thứ vẽ được. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8–9: (3.1) và (3.2) có dòng thay số đủ; còn R_max = 1 và T − t chưa có nghĩa trên trang `L01-3-08`, và cách chấm của `L01-3-10` lệch với robot vừa học. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: hệ thức truy hồi có chứng minh qua dấu ngoặc và trực quan "tính ngược", cận có bất đẳng thức tam giác bằng lời, hình và dòng thay số; góp ý còn lại chỉ là thứ tự hiện. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8–9: cận dẫn rõ tới H1, hình cùng nước 4 dẫn rõ tới giá trị; gán công chỉ được gợi qua dấu ở ô 4, còn cách chấm do bài toán quy định và giới hạn "cần cả lượt" của tính ngược chưa mở câu hỏi nào trên mặt trang. |
