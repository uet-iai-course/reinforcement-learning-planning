# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01 (2026-12-26)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 18 trang (L01-4-01, L01-4-00, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-1-02, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-2-05, L01-4-12, L01-4-11, L01-4-13, L01-4-14, L01-4-15).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach4-2026-12-26-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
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
Tôi đã đọc xong storyboard, nhận xét trước và mục 4 của ghi chú. Dưới đây là báo cáo.

# Nhận xét storyboard mạch 4 "Chính sách, hàm giá trị và mô hình", Bài 01 (vòng 3)

## 1. Kể lại như sinh viên

Phần này chỉ dựa vào mục "Mặt trang" và hình dự kiến của 16 trang.

### 1.1. Ý đồ của phần này

Ở mạch trước, em đã biết lợi tức của một ván, nhưng con số đó chỉ có sau khi ván kết thúc. X thì phải chọn nước trước (`L01-4-01`). Vì vậy em cần ba thứ:
- một quy tắc chọn nước ở mọi thế cờ, gọi là chính sách;
- một con số cho biết thế cờ tốt đến đâu khi quy tắc chọn đã cố định, gọi là giá trị;
- một bản dự báo đối thủ sẽ trả lời thế nào để tính trước được, gọi là mô hình.

Mạch đi từ ba quy tắc chơi ở thế cờ $q$, qua giá trị của $q$, tới bốn kỳ vọng ở $p$. Cuối mạch, em thấy dự báo sai về O có thể làm X chọn nước kém hơn.

### 1.2. Từng khái niệm

**Chính sách (`L01-4-01` → `-04`).**
- *Ý tưởng:* chính sách cho xác suất chọn từng nước hợp lệ ở mỗi thế cờ chưa kết thúc.
- *Ví dụ:* ở $q$, ô 6 thắng ngay (hàng 4–5–6), còn ô 9 chặn đường 7–8–9. $\pi_u$ chọn mỗi ô với xác suất ½. $\pi_w$ và $\pi_d$ chọn ô 6 với xác suất 1.
- *Cách kiểm:* quy tắc phải xác định được từ thế cờ, chỉ đặt xác suất lên ô trống, mọi xác suất không âm và cộng lại bằng 1.
- *Phi ví dụ:* "đánh ô 5" sai vì ô 5 đã có quân. Gán 0,6 cho cả hai ô sai vì tổng là 1,2. "Đánh ô O định đánh" sai vì X không biết ý định của O.
- *Phân loại:* chính sách tất định đặt xác suất 1 cho đúng một nước ở mỗi trạng thái. Hình cho thấy $\pi_w$ và $\pi_d$ giống nhau ở $q$. Ở $p$, $\pi_w$ chia ¼ cho bốn ô vì không có nước thắng, còn $\pi_d$ chặn ô 9 với xác suất 1. Vậy $\pi_d$ tất định, còn $\pi_w$ thì không, vì tính tất định phải đúng ở mọi trạng thái. Dòng "thắng, chặn; ô nhỏ trước" giúp em tự dựng được hàng của $\pi_d$.
- **Không rút ra được từ trang chiếu `L01-4-04`:** tập tất định nằm gọn trong tập ngẫu nhiên, vậy tại sao còn cần chính sách ngẫu nhiên? Mặt trang không nói. Phần "Cụm khái niệm" ghi `-04` có ý "vì sao cần dạng ngẫu nhiên", nhưng ý đó chỉ nằm ở ghi chú diễn giả.

**Hàm giá trị (`L01-4-05` → `-08`).**
- *Ý tưởng:* giá trị của một trạng thái dưới một chính sách là lợi tức trung bình theo xác suất, khi X chơi theo chính sách đó.
- *Ví dụ:* một ván từ $q$ cho lợi tức 1 hoặc 0, còn em cần một con số duy nhất cho $q$. Em liệt kê các diễn biến: X đánh 6 thì thắng, $G=1$; X đánh 9 thì O đánh 6 và hòa, $G=0$. Sau đó em nhân mỗi lợi tức với xác suất của nhánh rồi cộng lại. Kết quả là ½ cho $\pi_u$ và 1 cho $\pi_w$, $\pi_d$. Lá giữ nguyên, chỉ xác suất trên nhánh đổi theo chính sách. Cây nhỏ thì liệt kê được, cây lớn thì phải ước lượng. Robot theo $\pi_r$ có các giá trị 0,7 / 0,8 / 0,9 / 1: em tính được từ "hút +1" và "mỗi lần đi −0,1".
- *Phi ví dụ:* "giá trị của $q$ là ½" và "$R_1=0$ của nước 4".
- **Không rút ra được từ trang chiếu `L01-4-08`:** cột "Vi phạm" ghi "gắn với chính sách". Em dễ đọc thành "câu này gắn với chính sách nên sai", trong khi thật ra nó sai vì *thiếu* chính sách. Ở bảng `-03`, cột này ghi lỗi cụ thể; ở đây lại ghi tên thuộc tính.
- **Không rút ra được từ trang chiếu `L01-4-08`:** trang chỉ có "Thưởng (1,0,0): giá trị là xác suất thắng". Muốn thấy vì sao, em phải tự nhớ lại thứ tự thắng–hòa–thua của mã hóa và tự lập luận rằng trung bình của một đại lượng chỉ nhận 0 hoặc 1 là xác suất nó bằng 1.

**Mô hình và lập kế hoạch (`L01-4-09` → `-12`).**
- *Ý tưởng:* mô hình nhận trạng thái và hành động, rồi dự báo trạng thái kế tiếp và phần thưởng kế tiếp. Lập kế hoạch là dùng dự báo đó để so sánh các lựa chọn trước khi đánh thật.
- *Lập kế hoạch kể bằng lời:* ở $p$, em ấn định nước đầu của X, ví dụ X 4. Em liệt kê ba nước trả lời của O, mỗi nước xác suất ⅓, rồi cho X đi tiếp theo $\pi_w$ và đọc kết quả ở lá. Em lấy trung bình ba lá thì được ⅓. Làm như vậy cho X 1, X 6, X 9, em được ⅔, ⅔, 1, nên chọn ô 9. Muốn làm được việc này, X cần luật một bước và cách chọn nước của O.
- *Vì sao giải được vấn đề:* nó cho X con số để so sánh các nước trước khi ván diễn ra.
- *Một bước của mô hình (`-10`):* từ $p$, X đánh 4, O đánh 1 với xác suất ⅓, bàn thành $q$ và $R_1=0$. Phần X đánh 6 rồi thắng, cho $G_0=1$, nằm ngoài khung "một bước". Nhờ khung này em phân biệt được thứ mô hình dự báo với thứ giá trị đo.
- *Ví dụ và phi ví dụ (`-11`):* luật cùng $\sigma$ là mô hình cho sẵn; robot trượt là mô hình học được; $v_\pi$ và $\pi$ không phải mô hình vì chúng không trả về phản hồi của môi trường.
- *Mô hình sai (`-12`):* nếu X tin "O luôn đánh ô nhỏ nhất", cả bốn nước đều dẫn tới thắng. Khi bằng nhau, X chọn ô 1, trong khi trước O thật thì ô 9 tốt nhất.
- **Không rút ra được từ trang chiếu `L01-4-09`:** sau X 4, O 6, vì sao X không còn cách thắng nào? Nhãn "O chặn 4–5–6" chỉ giải thích một đường. Em không biết đường 1–5–9 có còn cơ hội không, vì trang không có bàn $p$ để em kiểm. Hàng nào cũng có lá "O thắng" khi O đánh 9, cũng vì không thấy bàn $p$ nên em phải nhớ lại đe dọa 7–8–9 từ mạch 1.
- **Không rút ra được từ trang chiếu `L01-4-10`:** định nghĩa nói mô hình cho "hay phân phối của chúng", nhưng hình chỉ vẽ một nhánh O 1. Em không thấy phân phối là ba nhánh ⅓ như ở `-09`.
- **Không rút ra được từ trang chiếu `L01-4-11`:** đếm 10 lần thì 9 lần tới ô 3. Một lần còn lại robot đi đâu? Tại sao gọi là "trượt"?
- **Không rút ra được từ trang chiếu `L01-4-12`:** $\hat\sigma$ đọc là gì và quan hệ thế nào với $\sigma$? Trong hình, cột nào là "theo giả thiết sai", cột nào là "theo O thật"? Em chỉ biết được nhờ câu nối, hình không tự ghi.

**Có mô hình, phi mô hình (`L01-4-13`).** AlphaGo dùng luật cờ vây để mô phỏng trước, nên có mô hình. DQN không có mô hình.
- **Không rút ra được từ trang chiếu `L01-4-13`:** dòng phi mô hình ghi "học trực tiếp từ tương tác", nhưng robot ở `-11` cũng học mô hình từ tương tác. Vậy chỗ khác nhau thật sự là gì?

**Câu hỏi và bài tập (`-14`, `-15`).** Em chọn B: bảng tỉ lệ thắng theo thế cờ là ước lượng của $v_{\pi_w}$.
- **Không rút ra được từ trang chiếu `L01-4-15`:** đề nói X ước lượng "từng thế cờ", nhưng X tham lam lại chọn "nước" có ước lượng cao nhất. Từ ước lượng của thế cờ, em không biết suy ra ước lượng của một nước bằng cách nào. Em cũng không thấy bài tập liên quan gì tới chính sách ngẫu nhiên vừa học.

### 1.3. Các công thức chính, kể bằng lời

- **Điều kiện chính sách (`-02`):**
  - $\pi(a\mid s)$ là xác suất chọn $a$ ở $s$. Em tự hiểu được điều này từ bảng `-01`, mặt trang không viết ra.
  - Vế đầu kiểm từng xác suất không âm.
  - Vế sau cộng các xác suất trên những nước hợp lệ, tổng phải bằng 1.
  - Thay số: ½ + ½ = 1 thì đạt; 0,6 + 0,6 = 1,2 thì không đạt (`-03`).
- **Chính sách tất định dưới dạng phân phối (`-04`):** nước được chọn nhận xác suất 1, các nước khác nhận 0. Thay số: $\pi_d$ ở $q$ có ô 6 bằng 1; ở $p$ có ô 9 bằng 1.
- **(4.1) ở `-06`, `-07`:**
  - (3) $S_t=s$ là điểm bắt đầu.
  - (2) $G_t$ là lợi tức đo từ điểm đó tới cuối lượt.
  - (1) $\mathbb E_\pi$ lấy trung bình theo xác suất của các diễn biến khi X theo $\pi$.
  - Thay số: $\tfrac12\cdot1+\tfrac12\cdot0$, trong đó thừa số đầu là xác suất của nhánh, thừa số sau là lợi tức ở lá. Kể lại được đầy đủ.
  - Chỗ còn mơ hồ: dòng "Trực quan" ghi "luật cố định". Em không chắc cách chơi của O có nằm trong "luật" không. Đến `-09`, chính cách chơi của O sinh ra các trọng số ⅓.
- **Mô hình $(S_t,A_t)\to(S_{t+1},R_{t+1})$ ở `-10`:** em ghép được $S_t$ với $p$, $A_t$ với X 4, $S_{t+1}$ với $q$, $R_{t+1}$ với $R_1=0$. Tuy vậy em phải tự đổi chỉ số $t$ sang 0, vì hình chỉ ghi $R_1$ và $G_0$.
- **Kỳ vọng sau một nước (`-09`):** trung bình của ba lá, mỗi lá trọng số ⅓, ví dụ ⅓(1+0+0) = ⅓. Kể lại được, trừ lá giữa của hàng X 4 như đã nêu ở 1.2.

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất (nhận xét trước) | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Giải thích lá 0 của nhánh X 4, O 6 | `-09` | Một phần | Có nhãn "O chặn 4–5–6". Chưa có lý do X hết đường thắng, chưa có bàn $p$ để kiểm |
| Thay nhãn "ưu tiên ô nhỏ" cạnh ô 9 | `-04` | Làm tốt | "không thắng: chặn ô 9" và "không có nước thắng" giải thích được cả hai hàng ở $p$; "ô nhỏ trước" ở `-01` bao được cả quy tắc phá hòa |
| Hàng X 6 trong mô hình sai có hai nước thắng | `-12` | Làm tốt | "O 1, X 4 hay 9 thắng" đúng với $\pi_w$. Tôi đã kiểm lại cả bốn hàng $\hat\sigma$ và cột O thật ⅔, ⅓, ⅔, 1 |
| Nhãn cột "O chọn ô nhỏ nhất" / "O chọn đều" | `-12` | Chưa làm | Hình vẫn phải đọc kèm câu nối |
| Sửa đề bài tập (thế cờ hay nước; câu a quá chung) | `-15` | Chưa làm | Mặt trang giữ nguyên chữ của bản trước |
| Nguồn gốc 0,9 của robot | `-11` | Một phần | Có "Đếm từ 10 lần: 9 lần tới ô 3". Thiếu lần trượt còn lại |
| Câu kết về giới hạn của phép liệt kê | `-07` | Làm tốt | "Cây nhỏ nên liệt kê được; cây lớn phải ước lượng." biến thao tác vừa làm thành một giới hạn |
| Vi phạm cụ thể và lý do "xác suất thắng" | `-08` | Chưa làm | Ô vẫn ghi tên thuộc tính, câu kết vẫn chỉ thông báo kết quả |
| Nguồn xác suất trong dòng "Trực quan" | `-06` | Chưa làm | Vẫn ghi "luật cố định" |
| "π(a∣s) là xác suất chọn a ở s" | `-02` | Chưa làm | Tinh chỉnh nhỏ |
| DQN "ước lượng…", phi mô hình "không dùng mô hình" | `-13` | Chưa làm | Mâu thuẫn với robot học mô hình ở `-11` vẫn còn |
| Ghi đúng trần 30 cho trang có hình | `-08`, `-10` | Chưa làm | Cả hai trang có hình mà mục "Số đếm" vẫn ghi trần 40 |

Tóm lại: ba đề xuất ưu tiên được làm tốt (`-04`, `-12` hàng X 6, `-07`), hai đề xuất làm một phần (`-09`, `-11`), và đề xuất `-15` chưa được động tới. Các tinh chỉnh ở `-06`, `-08`, `-13` cũng chưa làm, trong đó `-08` có nguy cơ làm sinh viên đọc ngược nghĩa.

## 3. Những chỗ cần sửa trước hết

### 3.1. `L01-4-15`: sửa đối tượng được ước lượng và nối bài tập với chính sách ngẫu nhiên
**Tiêu chí:** Mạch dẫn dắt, Từ lý thuyết đến thuật toán, Hiểu trực quan thuật toán.

Hai vấn đề:
- Đề nói X ước lượng "từng thế cờ" nhưng lại chọn "nước" có ước lượng cao nhất. Đây là lần thứ hai chỗ này bị nêu.
- Câu hỏi "vì sao cần dạng ngẫu nhiên" bị bỏ lửng ở `-04`, trong khi bài tập này chính là chỗ trả lời câu hỏi đó.

Đề xuất mặt trang (trang "Bài tập:", trần 60, còn chỗ):
- "X ước lượng xác suất thắng sau từng nước, từ các ván đã chơi; O chơi cố định."
- "X tham lam luôn chọn nước có ước lượng cao nhất. X thăm dò theo một chính sách ngẫu nhiên: đôi khi thử nước khác."
- (a) "Sau nhiều ván, X tham lam chơi tốt hơn hay kém hơn X thăm dò?"
- (b) giữ nguyên.

Lý do chọn cách viết này:
- "sau từng nước" dùng lại đúng khái niệm "kỳ vọng sau nước" của `-09`, nên không thêm phần tử mới.
- "từ các ván đã chơi" nối với "cây lớn phải ước lượng" (`-07`) và với "tỉ lệ thắng" (`-14`).
- "chính sách ngẫu nhiên" trả lời câu hỏi để ngỏ ở `-04` mà không cần thêm chữ vào trang đã sát trần đó.

Nếu muốn giữ "từng thế cờ" để sát đề gốc (Sutton và Barto, Bài tập 1.3), thì viết "chọn nước dẫn tới thế cờ có ước lượng cao nhất". Cách đó cũng hết lệch, nhưng không nối được với `-09`.

Đồng thời, sửa mục "Cụm khái niệm" ở đầu mạch: bỏ "vì sao cần dạng ngẫu nhiên" khỏi `-04` và ghi rằng ý này lên mặt trang ở `-15`. Như vậy người dựng deck không đi tìm một dòng không có trên trang.

### 3.2. `L01-4-09`: cho sinh viên tự kiểm được mọi lá
**Tiêu chí:** Trực quan hóa, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.

Đề xuất hình, không thêm chữ vào thân trang:
- **Bàn $p$ thu nhỏ** (khoảng 160 px) ở góc trái, cùng kiểu với bàn $q$ ở `-01`. Vẽ đường 7–8–9 nét đứt với nhãn "O chờ ô 9". Chỉ một nhãn này đã giải thích được mọi lá "O thắng" và vì sao hàng X 9 toàn lá 1.
- Ở lá giữa của hàng X 4, đổi "X không thắng" thành **"X hết đường thắng"**, đúng cụm của ghi chú. Giữ "O chặn 4–5–6" ngay dưới. Thêm một chấm nhỏ trên bàn thu nhỏ khi lớp này hiện: chỉ còn ô 1 và ô 9, X đặt được một quân, nên không hoàn thành được 1–5–9. Cả hai cách đi tiếp đều cho 0, nên lá vẫn là 0 dù $\pi_w$ chọn đều giữa chúng.
- Đổi câu nối thành **"Ở p, so từng nước đầu của X trước khi đánh."** (khoảng 11 âm tiết, xấp xỉ câu cũ). Câu này nêu nhu cầu chọn trước khi đánh, tức lý do phải dùng mô hình. Nhãn "nước đã chọn" trên hình vẫn giữ được ý "ấn định nước đầu" mà vòng 2 đã thêm.

### 3.3. `L01-4-08`: phi ví dụ ghi lỗi cụ thể, tính chất có dòng lý do
**Tiêu chí:** Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh.

- Đổi cột "Vi phạm" cho cùng kiểu với `-03` (ghi lỗi cụ thể):
  - "thiếu chính sách: $\pi_w$ cho 1"
  - "chỉ một bước; $G$ có thể là 1"
- Đổi câu kết thành dòng lý do: **"Thắng: $G=1$; không thắng: $G=0$. Kỳ vọng là xác suất thắng."** Câu này thay câu "Thưởng (1,0,0)…". Sinh viên không cần nhớ thứ tự mã hóa, và có đúng một dòng chứng minh cho tính chất.
- Xóa dòng "- bảng:" để trống ngay trước hình robot. Đó là dòng sót khi sửa.
- Mục "Số đếm" ghi trần 30, vì trang có hình. Nếu đo lại vượt 30, rút "xuất phát, còn rác" thành "còn rác".

### 3.4. `L01-4-12`: hiện dần theo đúng trình tự lập kế hoạch, hình tự ghi cột
**Tiêu chí:** Trực quan hóa, Mạch dẫn dắt, Hiểu trực quan thuật toán.

Hiện nay cột O thật nằm ngay trong lớp nền. Sinh viên thấy ⅔, ⅓, ⅔, 1 trước khi thấy X ra quyết định theo mô hình sai, nên mất chỗ "bất ngờ". Đề xuất thứ tự lớp:
1. Nền: bốn hàng, chỉ có cột **"theo giả thiết: O đánh ô nhỏ nhất"**, các nước O được dự báo và bốn kỳ vọng 1.
2. `-l1`: nhãn **"bằng nhau: chọn ô nhỏ nhất, ô 1"**, ghi rõ quy tắc thay vì chỉ ghi kết quả.
3. `-l2`: hiện cột **"O thật: chọn đều"** với ⅔, ⅓, ⅔, 1; tô hàng X 1 và vẽ lại nhánh bị bỏ sót "O 9 thắng".
4. `-l3`: đánh dấu X 9 "tốt nhất trước O thật", rồi hiện câu kết.

Thêm hai chỉnh sửa nhỏ:
- Câu nối: thay $\hat\sigma$ bằng chữ: **"Giả thiết sai: O luôn đánh ô nhỏ nhất."** Trang này đã có một phần tử mới là "lập kế hoạch". Ký hiệu $\hat\sigma$ thành phần tử thứ hai mà mặt trang không đọc nó ra.
- Tiêu đề: "… có thể dẫn tới nước **kém hơn**", cho khớp câu kết.

### 3.5. `L01-4-11`: mô hình học được phải thấy cả phân phối, và bảng tách hai câu hỏi
**Tiêu chí:** Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.

Cột "Mô hình?" đang trộn "có/không" với "học được", còn ô "Trả về" của hàng đầu lại ghi nguồn ("cho sẵn"). Đề xuất bảng:

| Đối tượng | Trả về | Nguồn | Mô hình? |
|---|---|---|---|
| luật và $\sigma$ | trạng thái, phần thưởng kế tiếp | cho sẵn | có |
| robot, ô 2, phải | ô 3: 0,9; ô 2: 0,1 | đếm | có |
| $\tD{v_\pi}$ | lợi tức kỳ vọng | — | không |
| $\tC{\pi}$ | xác suất chọn | — | không |

Đổi dòng hiện dần thành: "Đếm 10 lần: 9 lần tới ô 3, 1 lần trượt, đứng yên." Như vậy 0,1 có đường tính, và sinh viên thấy mô hình dự báo một phân phối chứ không chỉ một kết quả.

### 3.6. `L01-4-10`: vẽ phần "phân phối" và gắn chỉ số
**Tiêu chí:** Liên kết ví dụ–toán, Trực quan hóa.

Trong khung "một bước", vẽ ba mũi tên từ khối "mô hình": O 1, O 6, O 9, mỗi mũi tên ⅓. Tô mũi tên O 1, hai mũi tên còn lại mờ. Chỉ nhánh O 1 đi tiếp tới bàn $q$, $R_1=0$, rồi ra ngoài khung tới $G_0=1$.

Ghi nhãn ngắn trên hình: "$S_0=p$", "$A_0$: X 4", "$S_1=q$". Khi đó mỗi số hạng của $(S_t,A_t)\to(S_{t+1},R_{t+1})$ có chỗ trên hình. Cụm "hay phân phối của chúng" cũng được vẽ, và hình nối thẳng với ba nhánh của `-09`. Mục "Số đếm" ghi trần 30, không phải 40.

### 3.7. `L01-4-13`: phân biệt có mô hình và phi mô hình cho đúng
**Tiêu chí:** Từ lý thuyết đến thuật toán.

- "Phi mô hình (model-free): học chính sách hay giá trị từ tương tác, không dùng mô hình." Cách viết này theo Định nghĩa 01.15 và hết mâu thuẫn với robot ở `-11`.
- Ô giá trị của DQN: "kỳ vọng sau từng lệnh". Cụm này dùng lại "kỳ vọng sau nước" của `-09`, không cần ký hiệu giá trị hành động.

## 4. Tinh chỉnh khác

- **`L01-4-05`** (Mạch dẫn dắt): câu nối "các chính sách cho xác suất thắng khác nhau" dùng "xác suất thắng" trước khi `-08` cho lý do, và báo trước kết quả của `-07`. Đề xuất: **"Một ván từ q cho 1 hay 0; cần một con số cho q."** Câu này khớp đúng hình hai kết quả 1, 0.
- **`L01-4-06`** (Liên kết ví dụ–toán): "**Trực quan.** Lợi tức kỳ vọng khi X theo $\pi$, môi trường (cả O) cố định." Như vậy trọng số ⅓ ở `-09` có nguồn đã nêu trước.
- **`L01-4-02`**: nếu còn chỗ dưới trần 40, thêm "**Ký hiệu:** $\pi(a\mid s)$: xác suất chọn $a$ ở $s$."
- **`L01-4-14`**: chỉ phương án B có chữ "Ước lượng", thành dấu hiệu lộ đáp án. Viết ba phương án song song: "Mô hình." / "Hàm giá trị." / "Chính sách.", và để "ước lượng $v_{\pi_w}$" ở lời giải.
- **`L01-4-01`, `-03`**: dùng số thuần trong ô bảng (½, 1, 0) thay vì KaTeX cho từng số, để không tính nhầm vào trần ký hiệu nội dòng.

## 5. Trình tự và bài toán con

**Trình tự.** Ba cụm đều đi đúng khung NT-RL-19: mở cụm, định nghĩa, ví dụ tính tay hoặc ví dụ và phi ví dụ, phân loại hoặc tính chất. Sau đó là liên hệ thực tế, "Câu hỏi:", "Bài tập:". Còn hai chỗ chuyển thiếu lý do:
- `-08` → `-09`: câu nối nêu cách làm (cố định nước đầu) nhưng không nêu nhu cầu (so sánh các nước trước khi đánh). Sửa theo mục 3.2.
- `-14` → `-15`: lệch giữa thế cờ và nước. Sửa theo mục 3.1.

**Khái niệm dẫn tới bài toán con nào.**

| Khái niệm hay hệ quả trên mặt trang | Câu hỏi mở ra | Hệ quả |
|---|---|---|
| Liệt kê được trên cây nhỏ, cây lớn phải ước lượng (`-07`); bảng tỉ lệ thắng (`-14`) | Ước lượng giá trị từ kinh nghiệm thế nào? | H3, H4 |
| Biết luật và $\sigma$ thì tính trước được (`-09`) | Biết mô hình thì chọn nước tốt thế nào? | H2 |
| Đếm 9/10 (`-11`); mô hình sai thì chọn kém hơn (`-12`) | Học mô hình từ dữ liệu, và sai số ảnh hưởng ra sao? | H6 |
| Tham lam hay thăm dò (`-15`) | Thu kinh nghiệm về nước bị đánh giá thấp thế nào? | H3 (thăm dò) |

Hướng "chỉnh chính sách trực tiếp" (H5) chỉ ngầm có, qua việc $\pi_u$ cho ½ còn $\pi_w$ cho 1 ở `-07`. Mạch 6 nêu đủ H1–H7, nên đây không phải điểm trừ lớn.

## 6. Lưu ý khi dựng

- Mục "Số đếm" của `-08` và `-10` ghi trần 40 trong khi hai trang có hình. Lint sẽ áp trần 30, nên các đề xuất ở mục 3.3 và 3.6 đã viết theo hướng thay chữ, không cộng thêm.
- Các trang mà hiện dần quyết định cách hiểu là `-04`, `-07`, `-09`, `-12`. Cần kiểm từng trạng thái trung gian, nhất là thứ tự lớp mới đề xuất cho `-12`.

## 7. Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Mọi đề xuất trên đều giữ 16 trang, một ví dụ chung, và không thêm phép tính tay thứ hai.

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9: ba nhu cầu (chọn trước, đánh giá trước, tính trước) kể lại được từ `-01`, `-05`, `-09`, nhưng lý do cần chính sách ngẫu nhiên (`-04`) và nhu cầu so sánh nước ở `-09` chưa có trên mặt trang. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9: mỗi khái niệm đủ định nghĩa, ví dụ, phi ví dụ và lập kế hoạch kể được từng bước, nhưng ô "Vi phạm" ở `-08` dễ đọc ngược và phần 0,1 ở `-11` chưa có. |
| Mạch dẫn dắt | 8,5 | Mốc 8–9: trình tự đúng khung, chỗ chuyển vòng trước đã tốt hơn, còn lệch thế cờ/nước ở `-14`→`-15` và câu nối `-09` thiếu nhu cầu. |
| Trực quan hóa | 8,5 | Mốc 8–9: cây đổi xác suất (`-07`) và khung một bước (`-10`) mang ý chính, nhưng `-09` thiếu bàn $p$, `-10` thiếu phần phân phối, `-12` phải đọc kèm câu nối mới biết cột nào là gì. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8–9: (4.1) có nhãn số hạng và hai dòng thay số, còn lá X 4, O 6 ở `-09` chưa có đường suy ra và chỉ số $t$ của mô hình chưa ghép lên hình `-10`. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8–9: tất định ⊂ ngẫu nhiên và "mô hình sai có thể" đều có bằng chứng trên ví dụ, còn "giá trị là xác suất thắng" (`-08`) thiếu dòng lý do. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8–9: `-07`, `-09`, `-11`, `-12` đã mở H2, H3, H6, nhưng `-13` chưa phân biệt đúng phi mô hình và `-15` chưa nối thăm dò với chính sách ngẫu nhiên. |
