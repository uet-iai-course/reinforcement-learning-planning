# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Ứng dụng của Học tăng cường", Bài 01 (2026-12-26)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 4 trang (L01-5-01, L01-5-02, L01-5-03, L01-5-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach5-2026-12-26-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 9,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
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
# Nhận xét storyboard mạch 5 "Ứng dụng của Học tăng cường", Bài 01 (bản sau chỉnh sửa, vòng 3)

*4 trang (`L01-5-00` … `L01-5-03`), 6 phút. Chỉ đọc mục "Mặt trang" và hình dự kiến; đối chiếu với `nhan-xet-truoc.md` (mục 4.1–4.6, 5.2, 7) và `ghi-chu.md` §5, §6.4, Bài tập 01.12.*

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Tám khái niệm em vừa học trên Tic-tac-toe và robot dãy bốn ô. Mạch này dùng chúng để mô tả hệ thống thật. Mạch làm mẫu một hệ thống trước: InstructGPT chỉ có một hành động mỗi lượt, nên lợi tức bằng điểm chấm. Sau đó mạch so năm hệ thống theo nguồn phần thưởng. Từ bảng so sánh, em thấy con số phần thưởng do người thiết kế chọn: cùng một trận thua có thể là 0 hoặc −1, còn DQN cắt hai mức tăng điểm thành cùng +1. Cuối cùng em tự phân tích DQN chơi Atari.

Em thấy được vì sao cần để ý đến cách chọn phần thưởng: con số dùng để học có thể làm mất thông tin. Hệ quả của việc mất thông tin đó lên việc học thì **không rút ra được từ trang chiếu** `L01-5-02`. Ví dụ, sau khi cắt, tác tử không còn ưu tiên lần tăng 200 điểm hơn lần tăng 10 điểm. Lời giải chỉ nói "khi đánh giá, giữ điểm gốc", không nói vì sao điểm gốc mới là mục tiêu.

### 1.2. Các khái niệm được vận dụng (mạch không có thuật toán)

**InstructGPT (`L01-5-01`).**
- **Ý tưởng:** xem việc trả lời một câu lệnh là một lượt chỉ có một hành động.
- **Lượt chạy theo các lớp hình:** môi trường đưa câu lệnh. Mô hình ngôn ngữ trả lời. Bộ chấm chấm câu trả lời và trả điểm $R_1$. Lượt kết thúc.
- **Ranh giới:** bộ chấm thuộc môi trường vì "tác tử không điều khiển được cách chấm điểm". Đây là phi ví dụ của thành phần nằm trong tác tử, và em dùng lại được tiêu chí này cho hệ thống khác.
- **Khác Tic-tac-toe:** chỉ có một hành động, nên lợi tức bằng phần thưởng.
- **"Bốn thành phần" là gì:** tác tử và môi trường em nhận ra từ hai khối, nếu khối có nhãn. Storyboard ghi "hai khối trống" nên em không chắc. Câu trả lời là hành động, điểm chấm là phần thưởng: em đoán được nhờ màu và ký hiệu $R_1$, vì mũi tên chỉ mang nhãn nội dung, không mang nhãn vai trò. Câu lệnh đóng vai gì (quan sát hay trạng thái) thì **không rút ra được từ trang chiếu** `L01-5-01`.
- **"Học từ người so sánh":** em hiểu bộ chấm được học từ việc con người so sánh. Nhãn này nằm ngay trong khối môi trường, cạnh đường tương tác. Vì vậy em không phân biệt được người so sánh *trước khi học*, hay mỗi lượt có một người ngồi chấm. Chỗ này **không rút ra được từ trang chiếu** `L01-5-01`.

**Năm hệ thống (`L01-5-02`).**
- **TD-Gammon và AlphaGo:** cùng nguồn là kết quả ván, nhưng trận thua là $0$ ở hệ thống này và $-1$ ở hệ thống kia. Người thiết kế chọn số.
- **Quảng cáo:** bấm là $1$, không bấm là $0$.
- **Ba nguồn và năm hàng:** trang tiêu đề nêu ba nguồn ("kết quả và điểm số", "hành vi người dùng", "học từ sở thích con người"). Cột nguồn lại có bốn cách ghi ("kết quả ván", "điểm trò chơi", "khách hàng", "sở thích người"). Em đoán được hàng nào thuộc nguồn nào, nhưng "khách hàng" là một chủ thể, mà khách hàng lại thuộc môi trường. Em phải đoán.
- **Cắt thưởng (DQN):** khối giữa giờ có quy tắc "dương → +1", "âm → −1". Em tự tính được $+10\to+1$ và $+200\to+1$ trước khi đáp án hiện. Câu hỏi giờ trả lời được thật. Mức đổi điểm bằng $0$ thì quy tắc không nói, nên **không rút ra được từ trang chiếu** `L01-5-02`. Mà câu (c) ở `L01-5-03` cần đúng chi tiết này.
- **Ô "đổi điểm" của DQN** trong cột "Phần thưởng" mâu thuẫn với hình ngay dưới: phần thưởng khi học là điểm đã cắt.

**Bài tập DQN (`L01-5-03`).**
- **Quan sát và trạng thái:** khung cuối hiện trước, ba khung trước hiện sau. Em thấy một ảnh cho vị trí bóng nhưng không cho hướng bóng đi. Ghép bốn ảnh cho thấy bóng dịch chuyển.
- **Phi mô hình:** "không mô phỏng trước" là đủ dữ kiện.
- **Vì sao cần thử lệnh khác:** cụm "đổi điểm *của lệnh vừa chọn*" cho em suy ra được rằng chỉ biết kết quả của lệnh đã chọn, nên phải thử lệnh khác mới biết lệnh khác có tốt hơn không. Bản trước thiếu chỗ này, giờ đã có.
- **"Phần thưởng khi học":** em trả lời được "cắt về +1 hoặc −1", nhưng thiếu trường hợp $0$ (xem trên).

### 1.3. Công thức và con số

**$\tB{G_0}=\tA{R_1}$ (`L01-5-01`).**
- $R_1$ là điểm bộ chấm trả về sau câu trả lời, đặt trên mũi tên.
- $G_0$ là tổng phần thưởng từ đầu lượt tới khi kết thúc, ngoặc dưới cả lượt.
- Dấu "kết thúc" ngay sau lần chấm, nên tổng chỉ có một số hạng.
- Dòng thay số **không rút ra được từ trang chiếu** `L01-5-01`.
- Phi ví dụ (một lượt nhiều bước, nơi $G_0\neq R_1$) không có trên trang. Em phải tự nhớ mạch 3.

**Cắt thưởng (`L01-5-02`).** $+10\to+1$, $+200\to+1$: số bên trái là mức tăng điểm gốc, số bên phải là phần thưởng khi học. Hai mức khác nhau cho cùng một phần thưởng, nên phần thưởng đã cắt không cho biết lần nào tăng nhiều hơn.

**Tóm lại, những chỗ cần sửa trước hết:**
- `L01-5-01`: vai trò của câu lệnh, câu trả lời, điểm chấm; cách bộ chấm được học; dòng thay số hoặc phi ví dụ của $G_0=R_1$.
- `L01-5-02`: trường hợp đổi điểm bằng $0$; hệ quả của việc mất thông tin; cách ba nguồn ứng với năm hàng.

---

## 2. Đối chiếu với đề xuất lần trước

| Đề xuất (`nhan-xet-truoc.md`) | Trạng thái | Nhận xét |
|---|---|---|
| 4.1 `L01-5-02`: quy tắc cắt trong khối giữa | **Đã làm, tốt** | Hai dòng "dương → +1", "âm → −1" làm câu hỏi thành bài tự suy được. Thiếu dòng "không đổi → 0" mà đề xuất có. Dòng này cần cho câu (c) của `L01-5-03` (ghi chú, Bài tập 01.12: "cắt về +1, −1 hoặc 0"). |
| 4.1 phương án hỏi ngược | Không chọn | Chấp nhận được. Câu hỏi hiện tại hợp lệ, nhưng giờ hơi dễ (đọc quy tắc là ra); xem 3.2. |
| 4.2 `L01-5-01`: bộ chấm học từ so sánh của người | **Đã làm một phần** | Có nhãn "học từ người so sánh" dưới bộ chấm. Không có đường nét đứt tách việc học bộ chấm khỏi lượt tương tác, nên người đọc vẫn có thể hiểu là mỗi lượt có người chấm. |
| 4.3 `L01-5-02`: chuẩn hóa cột nguồn, tô hai ô thua | **Chưa làm** | Vẫn "Nguồn phần thưởng", "khách hàng", "đổi điểm"; không ghi cách tô $0$ và $-1$. |
| 4.4 `L01-5-03`: "cho lệnh đã chọn" | **Đã làm, tốt** | "đổi điểm của lệnh vừa chọn": câu (b) giờ suy được từ đề. |
| 4.5 `L01-5-01`/`L01-5-03`: nhãn vai trò, bốn hay năm thành phần | **Chưa làm** | Mũi tên ở `L01-5-01` vẫn chỉ có nhãn nội dung; câu (c) vẫn liệt kê năm thứ cần xác định. |
| 4.6 `L01-5-01`: dòng thay số từ ví dụ chung | **Chưa làm** | Đề xuất trước để ở mức ưu tiên thấp, nhưng đây là điều kiện để "Liên kết ví dụ–toán" lên 9. |
| 5.2 nối `L01-5-03` → mạch 6 | **Đã làm một phần** | Câu (c) có "phần thưởng khi học", cùng lời giải "khi đánh giá, giữ điểm gốc" ở `L01-5-02`, tạo được cặp học/đánh giá. Chưa có chỗ nói số được tối ưu thay cho mục tiêu thật. |
| 7.6 giữ khung cuối cố định ở bên phải | Không ghi | Storyboard không nói vị trí khung cuối khi ba khung trước hiện ra. |

Nhận định chung: ba sửa đổi có tác dụng nhất của vòng này là quy tắc cắt trong hình, nhãn "học từ người so sánh" và cụm "của lệnh vừa chọn". Nhờ đó, ba chỗ trước đây phải nghe giảng giờ suy ra được từ mặt trang. Những gì còn lại chủ yếu là nhãn hình, ô bảng và một dòng chữ trên `L01-5-01`. Không cần thêm trang.

---

## 3. Những điểm còn cần sửa

### 3.1. `L01-5-01`: chưa thấy vai trò của từng mũi tên, chưa thấy bộ chấm được học khi nào
**Tiêu chí:** Hiểu trực quan thuật toán (khái niệm), Ý đồ của mạch, Từ lý thuyết đến thuật toán.

Tiêu đề là "InstructGPT bằng bốn thành phần", nhưng hình không gọi tên thành phần nào. Sinh viên phải tự ánh xạ "câu trả lời" sang hành động và "câu lệnh" sang quan sát. Đến `L01-5-03`, câu (c) đòi năm thứ, trong đó có "quan sát", mà mẫu ở `L01-5-01` chưa gọi tên.

**Sửa hình, không tốn âm tiết** (nhãn ≤ 5 âm tiết không tính):
- Đầu hai khối ghi "Tác tử" và "Môi trường", giống sơ đồ neo. Nếu nền đã có hai nhãn này thì ghi rõ vào storyboard.
- Mỗi mũi tên mang hai dòng, dòng trên là vai trò (màu xám), dòng dưới là nội dung:
  - "quan sát / câu lệnh";
  - "hành động / câu trả lời";
  - "phần thưởng / điểm chấm $\tA{R_1}$".

  Mạch 2 đã học cả ba vai trò, nên đây không phải phần tử mới. Khi đó "bốn thành phần" của M7 là hai khối cộng hai mũi tên được tô, và quan sát là tín hiệu đi kèm. Câu (c) ở `L01-5-03` không còn lạ.
- Tách nguồn của bộ chấm khỏi lượt:
  - đặt ô nhỏ "người so sánh" **ngoài** ngoặc "lợi tức $\tB{G_0}$", ở góc dưới bên phải;
  - nối ô đó với bộ chấm bằng mũi tên **nét đứt** ghi "học trước";
  - bỏ dòng "học từ người so sánh" trong khối môi trường.

  Nét liền là việc xảy ra trong lượt, nét đứt là việc xảy ra trước lượt. Từ hình này, sinh viên đặt được bài toán con của H7: khi mục tiêu khó viết thành số, phần thưởng phải học từ sở thích của con người.

### 3.2. `L01-5-02`: hệ quả của việc mất thông tin chưa lên mặt trang
**Tiêu chí:** Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán, Mạch dẫn dắt.

Có quy tắc cắt rồi thì câu hỏi "còn phân biệt hai mức tăng?" chỉ còn là việc đọc quy tắc. Điều dẫn sang mạch 6 nằm ở hệ quả: tác tử tối ưu một con số không còn ưu tiên lần tăng lớn. Ghi chú §5 viết: "tác tử không phân biệt được phần thưởng lớn với nhỏ". §6 viết: "con số được tối ưu chỉ thay cho mục tiêu thật". Lời giải hiện tại ("khi đánh giá, giữ điểm gốc") nêu cách làm nhưng không nêu lý do.

**Đề xuất đổi chữ, gần như không đổi số đếm:**
- **Câu hỏi:** "Khi học, lần tăng 200 điểm có được ưu tiên hơn lần tăng 10?" (khoảng 14 âm tiết, hiện tại 13).
- **Lời giải:** "Không: cả hai cùng $\tA{+1}$. Mục tiêu vẫn là điểm gốc, nên đánh giá bằng điểm gốc." (hiện dần)

  Nếu chật, rút còn: "Không, cùng $\tA{+1}$; điểm gốc chỉ dùng khi đánh giá."
- Thêm dòng thứ ba trong khối cắt: "không đổi → 0" (nhãn ngắn, không tính âm tiết). Câu (c) của `L01-5-03` cần dòng này.

Theo cách tôi ước lượng, trang đang ở khoảng 60–62 âm tiết (bảng khoảng 39, hộp câu hỏi khoảng 13, lời giải khoảng 10), sát hoặc vượt trần 60. Phần chênh lấy từ 3.3: đổi tiêu đề cột "Nguồn phần thưởng" thành "Nguồn" bớt được 3 âm tiết. Cần đo lại bằng `deck_lint.py --course rl-plan`.

### 3.3. `L01-5-02`: bảng chưa cho thấy ba nguồn, ô DQN lệch với hình
**Tiêu chí:** Hiểu trực quan thuật toán (khái niệm), Trực quan hóa.

- **Nhóm theo nguồn bằng hình thức, không thêm chữ:**
  - ba hàng TD-Gammon, AlphaGo, DQN cùng một nền nhạt;
  - hàng quảng cáo một nền khác;
  - hàng InstructGPT nền thứ ba.

  Như vậy, ba cụm khóa ở `L01-5-00` nhìn thấy được thành ba nhóm trong bảng.
- **Ô quảng cáo:** "khách hàng" đổi thành "lượt bấm" (cùng 2 âm tiết). Khách hàng thuộc môi trường; sự kiện "bấm" mới là thứ được chấm.
- **Ô phần thưởng của DQN:** "đổi điểm" đổi thành "đổi điểm, cắt" (thêm 1 âm tiết), tô cùng màu viền với khối "cắt thưởng khi học" ở hình dưới. Sinh viên thấy hàng bảng và hình nói về cùng một con số.
- **Hai ô thua:** khoanh $\tA{0}$ (TD-Gammon) và $\tA{-1}$ (AlphaGo) bằng cùng một kiểu viền. Bảng khi đó cho thấy cả hai chiều đối chiếu:
  - cùng kết cục nhưng phần thưởng khác (hai ô khoanh);
  - kết cục khác nhưng phần thưởng như nhau (hình cắt thưởng).

### 3.4. `L01-5-01`: $G_0=R_1$ chưa có dòng thay số và chưa có phi ví dụ
**Tiêu chí:** Liên kết ví dụ–toán, Hiểu trực quan thuật toán (khái niệm).

Ghi chú §5 không cho InstructGPT con số nào, nên không được tự đặt một con số. Cách sửa nằm trong luật là dùng lại ví dụ chung (TB25): ván X 4, O 1, X 6 có $(R_1,R_2)=(0,1)$ (ghi chú, Ví dụ 01.3 và §3). Đây vừa là dòng thay số, vừa là phi ví dụ cho "lợi tức bằng phần thưởng":

> "Chấm xong, lượt kết thúc: lợi tức bằng phần thưởng." (thay dòng hiện tại, khoảng 11 âm tiết, hiện tại 13)
> "Khác ván X 4, O 1, X 6: $\tB{G_0}=1\neq\tA{R_1}=0$." (hiện dần, khoảng 9)

Tổng ước lượng là 9 (câu nối) + 11 + 9 = 29, trong trần 30 của trang có hình. Nếu lint vượt trần thì bỏ chữ "Khác". Dòng này cho sinh viên thấy $G_0=R_1$ đúng *vì* chỉ có một bước, đủ khung "ví dụ – phi ví dụ – vì sao".

### 3.5. `L01-5-03`: đã chạm trần, chỉ còn tinh chỉnh hình
**Tiêu chí:** Trực quan hóa (tinh chỉnh).

Theo ước lượng của tôi, mặt chữ hiện khoảng 59/60 âm tiết. Không thêm chữ.
- Ghi vào storyboard: khung cuối **giữ nguyên vị trí** bên phải khi ba khung trước hiện ra bên trái (đề xuất 7.6 cũ). Sinh viên luôn có một điểm cố định để so vị trí bóng.
- Dưới khung cuối có thể ghi nhãn ngắn "khung cuối", để câu (a) "Quan sát thiếu gì…" chỉ vào đúng một ảnh. Không ghi "quan sát" lên dải bốn khung, vì như vậy là lộ lời giải câu (c): theo ghi chú, chồng bốn khung thuộc tác tử.

---

## 4. Mạch dẫn dắt và trình tự

Trình tự hợp với một mạch ứng dụng của bài khái niệm: tiêu đề, một hệ thống làm mẫu, so sánh năm hệ thống kèm "Câu hỏi:", rồi bài tập vận dụng. Mạch có đúng một hộp "Câu hỏi:" và một trang "Bài tập: …" với lời giải không nằm trên mặt trang. Không có trang thừa.

Còn hai chỗ chuyển:
- **`L01-5-02` → `L01-5-03` → `L01-6-01` (Mạch dẫn dắt):** mạch 6 mở bằng "Mục tiêu bằng lời; tác tử nhận số". Mạch 5 hiện kết thúc ở "khi đánh giá, giữ điểm gốc", chưa nói điểm gốc là mục tiêu và phần thưởng đã cắt chỉ thay cho nó. Lời giải đề xuất ở 3.2 nối thẳng sang câu mở của mạch 6 mà không nêu giả thuyết phần thưởng sớm.
- **`L01-5-01`, câu nối (Mạch dẫn dắt, nhẹ):** "Tác tử không điều khiển được cách chấm điểm" nêu được điều thừa hưởng (tiêu chí ranh giới của mạch 2), nhưng chưa nêu nhu cầu mới là đem khung ra ngoài trò chơi nhỏ. Với trần 30, tôi giữ câu này. Nhu cầu đó đã nằm trong tiêu đề trang ("InstructGPT bằng bốn thành phần") và trang tiêu đề mạch, nên chỉ tính là tinh chỉnh.

---

## 5. Từ khái niệm đến bài toán con

| Chỗ trên trang | Câu hỏi mở ra | Hệ quả (ghi chú §6.4) | Trạng thái |
|---|---|---|---|
| `L01-5-01`: bộ chấm "học từ người so sánh" | Mục tiêu khó viết thành số thì học phần thưởng từ đâu? | H7 | Có nhãn; cần nét đứt "học trước" (3.1) để không bị hiểu là có người chấm mỗi lượt |
| `L01-5-02`: hai mức tăng cùng $+1$ | Tối ưu con số đã chọn có còn phục vụ mục tiêu thật? | mạch 6 (giả thuyết phần thưởng) | Hình tốt; hệ quả chưa lên chữ (3.2) |
| `L01-5-02`: thua là $0$ hay $-1$ | Hai mã hóa là hai bài toán khác nhau? | mạch 6 ($p'$) | Có trong bảng; cần làm nổi (3.3) |
| `L01-5-03` (a): một ảnh thiếu hướng bóng | Quan sát thiếu thông tin thì tác tử giữ gì từ lịch sử? | quan sát một phần (mạch 2) | Tốt |
| `L01-5-03` (b): "của lệnh vừa chọn" | Lệnh chưa thử có tốt hơn không? | H3 (thăm dò) | **Đã đủ** sau vòng sửa |

---

## 6. Câu hỏi cho tác giả

1. **`L01-5-02`, giới hạn "≤ 4 ký hiệu nội dòng":** bảng có 6 số viết bằng KaTeX tô màu ($\tA{1}$, $\tA{0}$, $\tA{-1}$, …), lời giải có thêm $\tA{+1}$. Luật nói "số trong ô bảng không tính" cho số âm tiết. Luật chưa nói những số này có tính vào trần ký hiệu nội dòng hay không. Nếu có thì trang vượt trần, mà cách sửa duy nhất là bỏ màu $\tA$ (trái NT32). Xin tác giả xác nhận cách `deck_lint.py` đếm. Điểm này không tính vào điểm trừ.

Các điểm trừ khác đều sửa được trong luật bằng nhãn hình ≤ 5 âm tiết, đổi chữ cùng độ dài hoặc dùng lại ví dụ chung.

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9: kể lại được mục đích và lý do (người thiết kế chọn số, cắt thưởng mất thông tin), còn hệ quả của việc mất thông tin và cách năm hàng ứng với ba nguồn phải đoán ở `L01-5-02`. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9: ranh giới tác tử–môi trường, quan sát–trạng thái, phi mô hình và nhu cầu thử lệnh đều kể được, còn vai trò của từng mũi tên và thời điểm học bộ chấm ở `L01-5-01` chưa rút ra được. |
| Mạch dẫn dắt | 8,5 | Mốc 8–9: câu hỏi giờ có đủ dữ kiện trước khi trả lời, còn chỗ nối `L01-5-02` → mạch 6 chưa có lý do "điểm gốc là mục tiêu". |
| Trực quan hóa | 9 | Mốc 9: vòng tương tác, phép cắt thưởng và dải bốn khung đều mang ý chính; góp ý còn lại (nhãn vai trò, nhóm màu trong bảng, vị trí khung cuối) là tinh chỉnh. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8–9: mỗi số hạng của $G_0=R_1$ có nghĩa trên hình và phép cắt có số $+10$, $+200$, còn thiếu dòng thay số hoặc phi ví dụ từ ví dụ chung ở `L01-5-01`. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8–9: $G_0=R_1$ có lý do (dấu kết thúc) và phép cắt có trực giác (hai vào, một ra), còn kết luận "đánh giá bằng điểm gốc" ở `L01-5-02` chưa có lý do trên mặt trang. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8–9: H3 và lịch sử quan sát đã sinh ra từ đề `L01-5-03`, H7 có nhãn, còn câu hỏi "tối ưu số có đúng mục tiêu" chỉ ngầm định ở `L01-5-02`. |
