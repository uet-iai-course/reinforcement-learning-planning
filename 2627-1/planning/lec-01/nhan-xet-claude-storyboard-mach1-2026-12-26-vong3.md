# Nhận xét của Claude CLI (thay Codex): storyboard mạch 1 "Mở đầu", Bài 01 (2026-12-26)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 10 trang (L01-1-01, L01-1-02, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-07, L01-1-08, L01-1-09, L01-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach1-2026-12-26-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,12).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Nhận xét storyboard mạch 1 "Mở đầu", Bài 01 (bản sửa vòng 3)

Phạm vi: 7 trang, từ `L01-1-01` đến `L01-1-07`, 9 phút. Tôi đối chiếu với `nhan-xet-truoc.md`, `storyboard-chung.md` và `ghi-chu.md` (§1, §1.1, §1.2). Mục 1 chỉ dùng phần "Mặt trang" và hình dự kiến.

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Ở thế cờ $p$, X có bốn nước. Nước 9 vừa chặn O vừa mở hai đường thắng, mà O chỉ chặn được một đường, nên X thắng. Nước 4 thì khác: O đáp ô 9 thì O thắng, O đáp ô 1 thì X thắng. Vì vậy cùng một nước có thể thắng hoặc thua, tùy O, mà X không biết trước O sẽ đáp thế nào. Bài toán có ba đặc điểm (chọn nhiều lần, mỗi nước đổi lựa chọn sau, cuối ván mới biết kết quả) gọi là bài toán quyết định tuần tự. Phần mở đầu đi từ ôn kỳ vọng, qua mục tiêu và bản đồ sáu mạch, tới thế cờ $p$, rồi đặt câu hỏi: bài toán của Học tăng cường được mô tả bằng những thành phần nào?

- Học tăng cường liên quan thế nào tới "bài toán quyết định tuần tự". Trang `L01-1-06` gọi tên bài toán, còn trang `L01-1-07` đột ngột hỏi về "bài toán của Học tăng cường". Dòng "Mỗi ván cho thấy một cách O đáp." mô tả một sự việc, không nói rằng Học tăng cường học từ chính các ván đã chơi: **không rút ra được từ trang chiếu `L01-1-06`–`L01-1-07`**.

### 1.2. Khái niệm (bài không có thuật toán)

**Bài toán quyết định tuần tự (`L01-1-06`)**
- *Định nghĩa:* ba dòng "X phải chọn nhiều lần", "Mỗi nước đổi lựa chọn sau", "Cuối ván mới biết kết quả".
- *Ví dụ:* trên thế cờ $p$, X đi 9. O chặn ô 1 thì X đi 6, O chặn ô 6 thì X đi 1. X chọn hai lần, và nước 9 đã đổi các lựa chọn của O.
- *Phi ví dụ:* đếm bốn ô trống trên cùng bàn cờ. Việc này không phải bài toán quyết định tuần tự vì "không cần chọn nước" (nhãn của lớp `-l0`).
- *Tính chất:* kết quả của một nước có thể phụ thuộc vào nước đáp. Ở lớp `-l4`, cùng nước 4 dẫn tới "O thắng" hoặc "X thắng".

Những chỗ em phải đoán:
- Mỗi dòng đặc điểm đi với lớp hình nào. Trang có 3 dòng nhưng 5 lớp (`-l0`…`-l4`). Dòng đầu "X phải chọn nhiều lần" hiện cùng lớp `-l1`, mà lớp này chỉ vẽ mối đe dọa của O: **không rút ra được từ trang chiếu `L01-1-06`**.
- "Cuối ván mới biết kết quả" mâu thuẫn bề ngoài với lớp `-l2`/`-l3`: sau nước 9 em đã biết X thắng chắc, trước khi ván kết thúc. Em không phân biệt được "đoán trước được kết quả" với "tín hiệu kết quả chỉ đến lúc hết ván": **không rút ra được từ trang chiếu `L01-1-06`**.
- Nhãn "O chỉ chặn một đường" không đúng trong trường hợp O đi ô 4 (không chặn đường nào). Hình cũng không nói vì sao O không chặn được cả hai: thiếu luật "mỗi nước một quân".

**Nhãn của học có giám sát (`L01-1-02`):** em chỉ nhắc được "nhãn là đầu ra đúng". Phần phân biệt với phần thưởng thuộc mạch 2, nên chỗ này không tính là thiếu.

**Quy ước thời gian (`L01-1-02`):** X chọn ở $t=0,1,\dots$, còn nước của O nằm trong phản hồi ở $t+1$. Vòng trước em chưa kể được ý này, nay đã kể được.

### 1.3. Công thức

**$\mathbb E[X]=\sum_x x\,\Pr(X=x)$.** Mỗi giá trị $x$ là một mức điểm có thể, $\Pr(X=x)$ là khả năng đạt mức đó, tích là phần đóng góp, tổng là trung bình.

**$\mathbb E[X\mid Y=y]=\sum_x x\,\Pr(X=x\mid Y=y)$.** Với $X$ là "điểm cuối ván" và $Y$ là "thế cờ hiện tại", công thức là điểm trung bình khi đã biết mình đang ở thế cờ $y$. Hai chỗ gạch dưới cho thấy điều kiện phải có mặt cả trong xác suất.

Những chỗ em phải đoán:
- "Điểm cuối ván" là bao nhiêu: thắng 1? thua −1? hòa? Tic-tac-toe vốn không có điểm, nên em không biết $x$ nhận những giá trị nào: **không rút ra được từ trang chiếu `L01-1-02`**.
- $\Pr(X=x\mid Y=y)$ do cái gì quyết định. Lớp `-l4` gợi ý là nước đáp của O, nhưng lớp này đến sau 4 trang và không nhắc lại ký hiệu: **không rút ra được từ trang chiếu `L01-1-02`**.
- Ký hiệu trùng: cùng một trang có $X$ nghiêng (điểm) và "X chọn tại $t$" đứng (người chơi). Em dễ đọc $\mathbb E[X]$ thành "kỳ vọng của người chơi X".

---

## 2. Đối chiếu với nhận xét lần trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| 3.1 `L01-1-06`: lớp X 4 với hai nhánh O 9 / O 1–X 6 | **Đã làm, tốt** | Lớp `-l4` có nhãn "chưa biết nước đáp" ở điểm phân nhánh, quân X ở ô 4 cùng vị trí trên hai nhánh, câu kết "X chưa biết O sẽ đáp thế nào.". Đây là thay đổi đáng giá nhất. Chưa làm phần "khoanh ô 6 X cần, ô 9 O cần" trên bàn gốc. |
| 3.2 `L01-1-02`: gắn kỳ vọng với ván cờ | **Đã làm một phần** | Có dòng "$X$: điểm cuối ván; $Y$: thế cờ hiện tại.". Chưa nêu giá trị của điểm. Chưa xử lý việc phân biệt $X$ nghiêng với X đứng, và dòng "Ký hiệu:" mới còn làm trùng ký hiệu nặng hơn. |
| Kể lại trước: nước O có phải một bước riêng | **Đã làm, tốt** | "nước O thuộc phản hồi tại $t+1$". |
| 3.3 `L01-1-06`–`L01-1-07`: nêu nhu cầu học từ các ván đã chơi | **Đã làm một phần** | Nhãn "chưa biết nước đáp" đã có. Câu kết đề xuất ("X học cách chọn nước từ các ván đã chơi") được thay bằng "Mỗi ván cho thấy một cách O đáp." đặt ở `L01-1-07`. Câu này không chứa chữ "học", nên chưa khớp với chính mục "Lý do" của trang ("nói vì sao phải học từ các ván đã chơi"). |
| 4.1 `L01-1-06`: "O chặn nhiều nhất một", nhãn "mỗi nước một quân" | **Chưa làm** | Nhãn vẫn là "O chỉ chặn một đường"; nền mới có "ba quân thẳng hàng thắng". |
| 4.2 `L01-1-06`: bố cục 340 px, xóa quân O mờ | **Chưa làm** | Vẫn có "hình nhỏ bên cạnh" ở `-l3`. Lớp `-l4` thêm ba bàn cờ vào cùng 340 px, nên rủi ro tăng lên. |
| 4.3 `L01-1-03`: chữ "ngược" | **Chưa làm** | |
| 4.4 `L01-1-03`: "dưới một chính sách" | **Chưa làm** | |
| 4.5 `L01-1-05`: nhãn mạch 6 | **Chưa làm** | |

Các đề xuất mục 4 bị bỏ qua mà không có dòng "Quyết định" nào ghi lý do. Nên ghi lại là giữ hay bỏ, kèm lý do, để vòng sau khỏi nêu lại.

---

## 3. Những chỗ cần sửa trước hết

### 3.1. `L01-1-06` → `L01-1-07`: nói rõ Học tăng cường làm gì với bài toán vừa thấy
**Tiêu chí:** Ý đồ của mạch, Mạch dẫn dắt.

Sinh viên rời `L01-1-06` với khái niệm "bài toán quyết định tuần tự" và gặp ngay câu hỏi về "bài toán của Học tăng cường". Ghi chú §1 có đúng câu nối cần dùng: "Học tăng cường giải bài toán quyết định tuần tự từ dữ liệu do các quyết định sinh ra."

**Đề xuất:** ở `L01-1-07`, thay dòng trên hộp bằng:
> "Học tăng cường học cách chọn từ chính các ván đã chơi." (12 âm tiết)

Trang khi đó có 12 + 16 (hộp) = 28 âm tiết, dưới trần 30. Hình, hộp và câu hỏi giữ nguyên. Sinh viên sẽ kể được: "X không biết O đáp thế nào (`-l4`), nên Học tăng cường học từ các ván đã chơi, mà mỗi ván chỉ cho thấy một nhánh. Vậy cần những thành phần nào để mô tả bài toán ấy?"

Nếu điều phối viên đọc NT11 là trang vấn đề trung tâm chỉ được có hộp, thì đặt câu này làm câu kết của `L01-1-06`, thay "X chưa biết O sẽ đáp thế nào." (ý "chưa biết" đã có ở nhãn "chưa biết nước đáp"). Trang khi đó có 5 + 6 + 6 + 12 = 29 âm tiết.

### 3.2. `L01-1-06`: ghép từng đặc điểm với đúng lớp hình
**Tiêu chí:** Hiểu trực quan thuật toán (khái niệm), Cân bằng trực giác–chứng minh.

Storyboard chỉ ghi "mỗi mục hiện cùng lớp hình tương ứng" mà không ghép cụ thể. Theo thứ tự hiện tại, "Cuối ván mới biết kết quả" rơi vào lúc hình đang cho thấy X thắng chắc. Đề xuất ghép và đổi thứ tự như sau:

| Lớp | Hình | Chữ hiện cùng |
|---|---|---|
| nền + `-l0` | bàn $p$; phi ví dụ đếm ô trống | (không) |
| `-l1` | O đe dọa 7–8–9 | (không; giảng viên hỏi "X đi đâu") |
| `-l2` (thay `-l1`, quân O mờ biến mất) | X ở ô 9, hai vòng rỗng ở ô 1, ô 6, nhãn **"O chặn nhiều nhất một"** | "Mỗi nước đổi lựa chọn sau." |
| `-l3` | hai bàn cùng cỡ: O 1 → X 6; O 6 → X 1 | "X phải chọn nhiều lần." |
| `-l4` | X 4 và hai nhánh | "Cuối ván mới biết kết quả." + câu kết |

Thêm nhãn "mỗi nước một quân" (4 âm tiết, không tính) trên nền, cạnh "ba quân thẳng hàng thắng". Nhãn này là dòng lý do cho kết quả "nước 9 thắng chắc". Số âm tiết giữ nguyên (24). Thứ tự ba đặc điểm lệch với ghi chú, nhưng không có luật nào bắt giữ thứ tự đó. Đổi như vậy thì đặc điểm "cuối ván mới biết" đi cùng đúng hình mà kết quả thật sự còn treo.

### 3.3. `L01-1-02`: cho "điểm cuối ván" một giá trị và tránh trùng chữ X
**Tiêu chí:** Liên kết ví dụ–toán.

**Đề xuất mặt trang** (khoảng 40 âm tiết, 4 ký hiệu nội dòng, 2 công thức hiển thị):
- "Kỳ vọng là trung bình theo xác suất." (8)
- hiển thị $\mathbb E[X]$
- "$X$: 1 nếu thắng ván, 0 nếu không; $Y$: thế cờ." (11, hiện dần)
- hiển thị $\mathbb E[X\mid Y=y]$ (giữ hai chỗ gạch dưới)
- "Nhãn của học có giám sát là đầu ra đúng." (10)
- "**Ký hiệu:** X chọn tại $t=0,1,\dots$; nước O tính vào $t+1$." (11)

Khi $X$ chỉ nhận 0 hoặc 1, sinh viên tự kể được: "$\mathbb E[X\mid Y=y]$ là khả năng thắng khi đang ở thế cờ $y$." Câu này nối thẳng sang lớp `-l4` (X 4 có nhánh thắng, có nhánh thua) và sang tính chất "giá trị là xác suất thắng" ở `L01-4-08`. Bỏ "hiện tại" cũng không mất nghĩa, vì $Y=y$ đã nói "thế cờ đang đứng". Dòng "$X$: …" không nhắc người chơi X, nên chỉ còn dòng "Ký hiệu:" có X đứng. Khi dựng, X đứng (người chơi) phải viết chữ thường của trang, không bao giờ để trong KaTeX. Số đếm là ước tính; cần đo lại bằng `deck_lint.py`.

### 3.4. `L01-1-06`: bố cục cột 340 px không chứa nổi `-l3` và `-l4`
**Tiêu chí:** Trực quan hóa.

Lớp `-l4` có ba bàn cờ (gốc và hai nhánh), còn lớp `-l3` có một "hình nhỏ bên cạnh". Cả hai đều nằm trong 340 px. Đề xuất:
- `-l3` và `-l4` vẽ trên nền trắng đục, thay hẳn bàn lớn, không chồng lên nó (trong `trace-stack` các lớp cộng dồn).
- `-l3`: hai bàn cùng cỡ, mỗi bàn khoảng 160 px, đặt cạnh nhau. Nước đáp của O khoanh nét đứt, đường X hoàn thành vẽ nét liền đậm.
- `-l4`: bàn gốc khoảng 120 px ở trên, có X 4 và nhãn "chưa biết nước đáp" ở điểm rẽ. Hai bàn kết cục khoảng 160 px ở dưới, nối bằng hai cạnh, nhãn "O thắng" và "X thắng" dưới mỗi bàn. Trên bàn gốc khoanh rỗng ô 6 (X cần) và ô 9 (O cần), cùng ký hiệu vòng rỗng như `-l2`.
- Ghi rõ `-l2` thay `-l1`: quân O mờ ở ô 9 phải biến mất trước khi quân X đặt vào ô đó.
- Nếu cột chữ cần ít chỗ (các dòng chỉ 5–7 âm tiết), nới cột hình lên khoảng 420 px.

---

## 4. Tinh chỉnh

### 4.1. `L01-1-03`, `L01-1-05`: chữ "lượt" xuất hiện trước khi được định nghĩa
**Tiêu chí:** Từ lý thuyết đến thuật toán, Mạch dẫn dắt.

Trong ván cờ, sinh viên quen đọc "lượt" là "đến lượt X", tức một nước đi. Storyboard đã tránh chữ này ở `L01-1-06`, nhưng M3 ("Tính lợi tức ngược trên một lượt.") và nhãn mạch 3 ("đánh giá cả lượt") vẫn dùng. Đọc theo nghĩa thường, "lợi tức trên một lượt" thành lợi tức của một nước, trái với ý định. Sửa:
- M3: "Tính lợi tức của một ván, từ cuối về đầu." (10 âm tiết). Sửa này giải quyết luôn chữ "ngược" (đề xuất 4.3 cũ).
- `L01-1-05`, mạch 3: "đánh giá cả ván".

### 4.2. `L01-1-03`, M5: gắn giá trị với chính sách
"Tính giá trị dưới một chính sách bằng liệt kê." (11 âm tiết). Trang tăng lên khoảng 53 âm tiết, dưới trần 60.

### 4.3. `L01-1-05`: nhãn nhu cầu nên dùng lại lời của `L01-1-06`
**Tiêu chí:** Từ lý thuyết đến thuật toán.

Trang nội dung đến trước ví dụ, nên nhãn chỉ nối được với ví dụ nếu dùng cùng từ ngữ. Đề xuất:
- Mạch 2 "ai chọn, ai đáp" (hợp với nhãn "nước đáp").
- Mạch 4 "chọn, đánh giá, dự báo O" (6 âm tiết, tính vào đếm).
- Mạch 6 "mục tiêu thành phần thưởng" (6).
- Mạch 7 "trả lời có điều kiện" (5).

Trang khi đó khoảng 12 âm tiết, dưới trần 60. Sau `L01-1-06`, sinh viên tự ghép được: "chưa biết O" dẫn tới "dự báo O" (mô hình, mạch 4); "cuối ván mới biết" dẫn tới "đánh giá cả ván" (lợi tức, mạch 3).

### 4.4. `L01-1-03`, M4: "Kiểm chính sách" chưa rõ nghĩa
Sinh viên chưa biết đọc là "kiểm tra một chính sách" hay "kiểm một quy tắc có phải chính sách không". Muốn rõ thì cần khoảng 14 âm tiết, vượt quy ước riêng ≤ 12 âm tiết mỗi dòng của storyboard, nhưng trang vẫn dưới 60. Tác giả cân nhắc.

### 4.5. `L01-1-06`: một phi ví dụ gần (tùy chọn)
"Đếm ô trống" là phi ví dụ xa: nó không phải quyết định. Ở lớp `-l3`, nước thắng cuối cùng (X 6 sau O 1) là một quyết định đơn, biết kết quả ngay. Gắn nhãn ngắn "một lần chọn, biết ngay" (5 âm tiết) thì sinh viên thấy ranh giới giữa quyết định một bước và quyết định tuần tự. Nhãn này không tốn âm tiết. Bỏ qua nếu hình đã quá dày.

---

## 5. Khung khái niệm và trình tự

- **Bài toán quyết định tuần tự (`L01-1-06`):** định nghĩa đạt; ví dụ tốt; phi ví dụ đạt, có lý do trên hình; tính chất "tùy nước đáp" nay tốt nhờ `-l4`. Không có phân loại; ghi chú cũng không có phân loại ở đây, nên không trừ.
- **Câu hỏi:** `L01-1-07` có hộp câu hỏi trung tâm, đạt.
- **Trình tự:** bìa → tiên quyết → mục tiêu (2 trang) → nội dung → bài toán + ví dụ → vấn đề trung tâm. Trình tự này khớp khung mạch mở đầu và bảng 1.5 của `storyboard-chung.md`, không lệch.
- **Chỗ chuyển yếu nhất:** `L01-1-06` → `L01-1-07` (mục 3.1). Chỗ tiếp theo là `L01-1-05` → `L01-1-06`, nơi nhãn nhu cầu chưa dùng lời của ví dụ (mục 4.3).
- **Mật độ (ước tính):** `L01-1-02` khoảng 40/40, đúng trần; `L01-1-06` khoảng 24/30; `L01-1-07` khoảng 24/30. Không trang nào vượt trần.

---

## 6. Câu hỏi cho tác giả

1. **Dòng thay số ở mạch 1 (Liên kết ví dụ–toán).** Mốc 9 đòi một dòng thay số từ ví dụ. Ở mạch 1, dòng này chỉ đặt được nếu (a) thêm công thức hiển thị thứ ba ở `L01-1-02`, trái trần 2 công thức mỗi trang; hoặc (b) đưa cách chơi $\sigma$ của O vào `L01-1-06`, thêm phần tử mới thứ hai và kéo cây trò chơi về lại mạch 1, trái quyết định G1. Điểm trừ này vì vậy không tính. Đề nghị xác nhận: ở mạch mở đầu, có chấm Liên kết ví dụ–toán mà không đòi dòng thay số không, vì dòng đó nằm ở `L01-4-07`?
2. Ngoài luật cố định (chỉ hỏi ý kiến, không trừ điểm): để hết hẳn chuyện trùng chữ X, có thể đổi biến ngẫu nhiên ở tiên quyết thành $Z$, nhưng phải sửa ghi chú tương ứng vì P1 chỉ có một nguồn. Tác giả có muốn đổi không?

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: nhờ `-l4`, sinh viên thấy vì sao bài toán khó (kết quả tùy O), nhưng mối nối "Học tăng cường học từ các ván đã chơi" ở `L01-1-06`–`L01-1-07` không rút ra được từ mặt trang. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8: khái niệm có đủ định nghĩa, ví dụ, phi ví dụ có lý do và tính chất; còn phải đoán cách ghép dòng với lớp hình và chỗ "cuối ván mới biết" đặt cạnh "thắng chắc" ở `L01-1-06`. |
| Mạch dẫn dắt | 8,5 | Mốc 8: trình tự đúng khung, mỗi trang đẩy câu hỏi thêm một bước; còn một chỗ chuyển thiếu lý do từ bài toán quyết định tuần tự sang "bài toán của Học tăng cường" (`L01-1-07`). |
| Trực quan hóa | 8,5 | Mốc 8: các lớp hình mang ý chính, kể cả hai nhánh của nước 4; còn rủi ro đọc được khi ba bàn cờ chen trong 340 px và quân O mờ chồng lên quân X ở `L01-1-06`. |
| Liên kết ví dụ–toán | 8 | Mốc 8: $X$ và $Y$ ở `L01-1-02` đã gắn với ván cờ; giá trị $x$ của "điểm cuối ván" và nguồn gốc của $\Pr(X=x\mid Y=y)$ vẫn chưa có nghĩa trên mặt trang, và chữ X bị trùng nghĩa. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8: các lớp hình cho trực giác tốt về nước 9 và nước 4; dòng lý do "mỗi nước một quân, O chặn nhiều nhất một" vẫn chưa có ở `L01-1-06`. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8: sự bất định về nước đáp ở `-l4` đã mở ra nhu cầu dự báo và đánh giá; nhãn `L01-1-05` chưa dùng lời của ví dụ, và chữ "lượt" chưa định nghĩa ở `L01-1-03`/`-05` dễ bị đọc sai. |
