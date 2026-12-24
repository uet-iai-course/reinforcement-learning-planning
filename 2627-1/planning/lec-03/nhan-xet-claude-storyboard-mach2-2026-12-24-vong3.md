# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Phương trình Bellman kỳ vọng", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `81b77c9` cộng thay đổi chưa commit; 14 trang (L03-2-00, L03-2-01, L03-2-10, L03-2-02, L03-2-03, L03-2-04, L03-2-06, L03-2-07, L03-2-09, L03-2-05, L03-2-08, L03-1-09, L03-1-02, L03-6-02).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach2-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Phương trình Bellman kỳ vọng", Bài 03: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, với các yêu cầu sau.

Mạch mở đầu nêu:
- giới hạn mà Bài 02 để lại: giá trị của một chính sách tổng quát chưa tính tay được;
- ví dụ chung xe đua;
- ứng dụng thực tế có nguồn.

Phần lõi:
- Các mạch khái niệm đi theo trình tự: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra.
- Thuật toán chính là giải hệ Bellman, đi vòng rút gọn: một bước tính tay, listing, chạy tay hiện dần, trang cài đặt, trang hội tụ.
- Mỗi mạch nội dung có một "Câu hỏi:".
- Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Ranh giới với Bài 02:
- Bài 03 chỉ nhắc lại MDP, lợi tức, $v_\pi$, $q_\pi$ đã có ở Bài 02; không định nghĩa lại.
- Giả thiết phải đúng như ghi chú: $\gamma<1$, MDP hữu hạn. Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn, không chứng minh.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-2-10). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc `storyboard-mach.md`, `nhan-xet-truoc.md`, `storyboard-chung.md` và `ghi-chu.md` (§1–2, Bài tập 03.1). Báo cáo ở dưới.

# Nhận xét storyboard mạch 2 "Phương trình Bellman kỳ vọng", Bài 03 (bản sau chỉnh sửa vòng 2)

Bản được xem có 11 trang, từ `L03-2-00` đến `L03-2-10`. Phần lớn đề xuất của vòng trước đã được làm, và làm khéo; riêng việc chuyển tên "sơ đồ cập nhật" lên `2-02` sửa được lỗi hai phần tử mới mà không thêm trang. Còn bốn việc chính:
- Một lỗi đánh số: nhãn ③ trên cây `2-02` khác nghĩa với dòng ③ ở `2-08`. Lỗi này một phần do chính nhận xét vòng trước gây ra.
- Câu nối ra "hai ẩn" ở `2-10` chưa có phương trình nào làm chỗ dựa.
- Hình `backup-diagrams.svg` ở `2-09` chưa được đặc tả.
- Ký hiệu $a'$ ở `2-09` chưa có nghĩa trên mặt trang.

---

## Kể lại như sinh viên

*Tôi học phần này lần đầu. Tôi chỉ đọc mục "Mặt trang" và hình dự kiến của `L03-2-00` … `L03-2-10`.*

### 1. Ý đồ

Mạch đi tìm một hệ thức chung cho giá trị, dùng được cho chính sách chọn đều (`2-01`). Ý chính nằm trên hình dòng thời gian: lợi tức là thưởng đầu cộng $\gamma$ lần lợi tức từ bước sau. Nếu kỳ vọng của phần sau chỉ phụ thuộc trạng thái kế, giá trị cũng tách được như vậy. Mạch đi theo thứ tự sau:
- kiểm số $3{,}5$ ở Mát bằng một bước (`2-02`);
- giải thích vì sao phần sau chỉ phụ thuộc trạng thái kế, bằng hình "hai lịch sử, một tương lai" (`2-03`);
- dựng hai hệ thức giữa $v$ và $q$ (`2-04` … `2-06`);
- ghép thành phương trình Bellman kỳ vọng, kèm chứng minh bốn dòng (`2-07`, `2-08`);
- viết bản cho $q$ (`2-09`);
- khép bằng câu "Hai trạng thái: hai phương trình, hai ẩn" (`2-10`).

Hai chỗ tôi chưa tự kể được:
- **Vì sao chọn đều cần hệ thức mới.** `2-01` chỉ gọi tên chọn đều. Lý do (giá trị của chọn đều còn là ô "?") tôi phải nhớ từ `L03-1-05`. Kể được, nhưng nhờ trang của mạch khác.
- **"Hai ẩn" là ẩn nào, của chính sách nào.** Không rút ra được từ trang chiếu (`L03-2-10`). Mọi dòng thay số trong mạch đều dùng $\pi_1$, chính sách đã biết giá trị. Không trang nào cho thấy một giá trị chưa biết nằm ở vế phải.

### 2. Phương pháp: nhìn trước một bước trên sơ đồ cập nhật

- **Ý tưởng.** Giá trị ở gốc cây là trung bình có trọng số của các lá. Mỗi lá là thưởng cộng $\gamma$ lần giá trị nơi đến.
- **Các bước, kể bằng lời** (theo các nhãn trên cây `2-02`):
  - tách lợi tức thành thưởng đầu và phần sau;
  - lấy trung bình theo lựa chọn của chính sách, rồi theo phản hồi của môi trường;
  - thay phần sau bằng giá trị của trạng thái kế.
- **Vì sao bước thay thế đúng.** Hình `2-03` trả lời được. Hai lịch sử khác nhau cùng tới Mát; từ đó trở đi vẫn cùng $p$, cùng $\pi_1$, nên tương lai như nhau và kỳ vọng đều là $3{,}5$. Chữ "ở mọi bước sau" (chỗ tính dừng vào cuộc) chỉ hiện ở chú giải ④ của `2-08`.
- **Khác Bài 02 ở đâu.** Bài 02 cộng cả một chuỗi; ở đây một bước là đủ (`2-02` "Kết luận:", `2-05`).
- **Chỗ tôi bị dẫn sai** (`2-02` ↔ `2-08`). Trên cây, ③ là "thay bằng $v(s')$". Ở chứng minh, ③ là tầng phản hồi, còn ④ mới là phép thay bằng $v$. Gặp câu hỏi ở `2-08` ("dòng nào hỏng"), tôi tra lại cây và định trả lời "dòng ③", trong khi lời giải là ④.
- **Bản cho $q$** (`2-09`). Câu "tầng trên, tầng dưới đổi chỗ" thì kể được. Hai chỗ không rút ra được từ trang chiếu (`L03-2-09`):
  - nút tròn rỗng, chấm đặc trên `backup-diagrams.svg` nghĩa là gì. Storyboard không đặc tả hình, và không nói nó được vẽ cùng kiểu với cây ở `2-02`, cây cũng mang tên "sơ đồ cập nhật";
  - vì sao trọng số là $\pi(a'\mid s')$, tức $a'$ là gì.

### 3. Công thức chính

- **`2-01`, hình tách lợi tức.** Kể được $G_t$ = thưởng đầu + $\gamma G_{t+1}$. Có một chỗ vấp: ngoặc dưới ghi $\gamma G_{t+1}$, mũi tên trỏ tới "kỳ vọng $=v(S_{t+1})$?". Tôi đọc thành "kỳ vọng của $\gamma G_{t+1}$ bằng $v$", tức thiếu mất $\gamma$. Ngoài ra $S_{t+1}$ không có trên dòng thời gian.
- **`2-02`.** Kể được: $2$ là thưởng, $3{,}5$ và $2{,}5$ là giá trị nơi đến. Số $\tfrac12$ xuất hiện với hai nghĩa: xác suất phản hồi và $\gamma$. Tôi phân biệt được chỉ nhờ màu và vị trí, nên phải đoán.
- **`2-03`.** Kể được. Vế trái là kỳ vọng lợi tức khi biết cả lịch sử; vế phải là giá trị của trạng thái cuối lịch sử. Đẳng thức thứ hai là trường hợp ấn định hành động đầu.
- **`2-04`.**
  - Kể được (2) phản hồi, (3) thưởng, (4) giá trị kế đã chiết khấu, và dòng $\gamma=0$.
  - Phải đoán vì sao không có (1). Tới `2-07` tôi mới hiểu (1) là tầng chọn, đã bị ấn định.
  - Dòng "Dạng khác:": nhãn (3), (4) giúp tôi đọc $r(s,a)$ là thưởng đã lấy trung bình.
- **`2-05`.** Kể được $1+\tfrac12\cdot3{,}5$. Ở dòng Nóng, tôi phải tự suy $v(\mathrm Q)=0$ từ kết quả $-10$.
- **`2-06`.** Kể được trọng số $\pi(a\mid s)$. Hai chỗ chưa trọn:
  - trọng số là $0$ và $1$, nên tôi chưa thấy một phép trung bình thật bằng số;
  - $3{,}5=q(\mathrm M,\mathrm{nh})$: tôi phải đoán đó là nhánh nhanh của cây `2-02`.
- **`2-07`, công thức trung tâm.** Kể đủ bốn thành phần, nhờ chú giải và các nhãn trên ngoặc đầu của dòng thay số. Hai chỗ nhỏ: số $0$ cuối dòng là $v(\mathrm Q)$, mà `2-05` lại viết $v(\mathrm Q)$; nhánh nhanh không có thừa số $p=1$.
- **`2-08`.** Kể được bốn dòng: ① đúng trên từng quỹ đạo; ②, ③ cần Markov một bước; ④ cần Markov mọi bước sau và tính dừng. Chú giải ④ chưa gọi tên bổ đề ở `2-03`.
- **`2-09`.** Kể được rằng tổng trong ngoặc bằng $v_\pi(s')$. Ký hiệu $a'$ và con số trên xe đua thì không rút ra được từ trang chiếu (`L03-2-09`).
- **`2-10`.** Đáp án (B) kể được nhờ `2-06`.

---

## Đối chiếu với nhận xét trước

| Đề xuất vòng 2 | Trạng thái | Đánh giá |
|---|---|---|
| 1. Vấn đề và trực giác trước ví dụ; ba việc thành nhãn trên cây | **Làm tốt, còn một lỗi** | Đúng trình tự, có câu nối gọi chọn đều, $H_t$ có nhãn trên hình. **Lỗi:** cây có ba nhãn ①–③, còn mục 6 của vòng trước dùng ①–④ ("②, ③ hai tầng, ④ thay bằng $v$"). Hai đề xuất của vòng trước mâu thuẫn nhau, và storyboard làm theo cả hai. Hình `return-split.svg` còn lệch thừa số $\gamma$. |
| 2. Hình "hai lịch sử, một tương lai"; "Từ bước này" | **Làm tốt** | Đây là cải thiện lớn nhất: bước then chốt nay có trực giác và có số $3{,}5$. |
| 3. `2-07`: câu nối, nhãn trên dòng thay số, bỏ "Trực quan." | **Làm, nhưng còn một chỗ chưa khớp** | Câu nối và các nhãn trên dòng thay số đã lên mặt trang. Vòng trước đề xuất chuyển dòng "Trực quan." sang trang `2-09a`, nhưng trang này không được dựng, nên ý đó mất hẳn. Bảng "Công thức trung tâm theo mạch" ở storyboard chung và mục "Lý do" của `2-07` vẫn ghi dòng "Trực quan.". |
| 4. Tách `2-09`, đặc tả sơ đồ | **Làm khác, tốt hơn một nửa** | Chuyển tên "sơ đồ cập nhật" lên `2-02`, nên `2-09` chỉ còn một phần tử mới mà không thêm trang. Hình vẫn chưa được đặc tả; $a'$ chưa được giải thích. |
| 5. Trang vận dụng chọn đều ở Nóng | **Không làm, không ghi lý do** | Lý do có thể chính đáng: trang đó trùng câu hỏi `L03-4-09` (hàng Nóng của chọn đều) và Bài tập 03.1(a). Mục 2 dưới đây đề xuất một cách rẻ hơn, không trùng. |
| 6. Nhãn dòng ①–④ ở `2-08` | **Làm** | Đã tách khỏi nhãn số hạng (1)–(4), nhưng lệch với cây (xem dòng 1). Mục "Số đếm" của `2-08` ghi "trùng ba nhãn của cây". Câu đó sai: cây có ba nhãn, chứng minh có bốn dòng. |
| 7. Tinh chỉnh | **Làm một phần** | `2-04` "Dạng khác:" có nhãn: đã làm. `2-05` viết $v(\mathrm Q)$: làm nửa chừng, chưa có "$=0$". `2-04` "không có (1)", `2-06` "nhánh nhanh của cây ở Mát", và vector có ghi thứ tự ở "Nhắc lại:" của `2-02`: chưa làm. |
| Toàn bài: đổi chỗ `L03-1-07` với `L03-1-08` | **Chưa làm** | Thuộc mạch 1; nhắc lại ở mục kiểm trình tự. |

---

## Kiểm trình tự NT-RL-14 (mười bước)

| Bước | Nơi trên deck | Nhận xét |
|---|---|---|
| 1. Bài toán; giới hạn Bài 02 để lại | `L03-1-05` (ô "?" của chọn đều) | Đạt |
| 2. Ví dụ chung | `L03-1-06` (xe đua, năm chính sách) | Đạt |
| 3. Ứng dụng có nguồn | `L03-1-08` (tồn kho, Szepesvári 2010; backgammon và AlphaZero, Bertsekas 2020) | Đạt về nội dung. `L03-1-07` vẫn chen giữa bước 2 và bước 3; đổi chỗ không trái luật. |
| 4. Tính chất | mạch 2, mạch 3 | Đạt |
| 5. Ý tưởng kèm một bước tính tay | `L03-4-01` | Đạt |
| 6. Listing, rồi chạy tay hiện dần | `L03-4-02`, `L03-4-03` → `L03-4-04` … `L03-4-06` | Đạt |
| 7. Cài đặt | `L03-4-07` | Đạt |
| 8. Đánh giá | `L03-4-08` "Hội tụ: phép giải trực tiếp" | Đạt |
| 9. Cải tiến | mạch 5, mạch 6 | Đạt với bài khái niệm |
| 10. Câu hỏi, bài tập | "Câu hỏi:" ở mọi mạch; `L03-4-10`, `L03-6-11`; bài tổng hợp có lời giải ở `L03-6-12`, `L03-6-13` | Đạt |

**Yêu cầu riêng của đề**
- **Ranh giới với Bài 02.** Đạt. Mạch 2 chỉ "Nhắc lại:" $v_{\pi_1}$ và $\gamma$, không định nghĩa lại MDP, lợi tức, $v_\pi$, $q_\pi$.
- **Giả thiết.** Đạt. Mọi khối kết quả ghi "Giả thiết chung" (hữu hạn, dừng, thưởng bị chặn, $\gamma<1$), khớp ghi chú. Mạch 2 không đụng tới sự tồn tại nghiệm của phương trình tối ưu.
- **"Câu hỏi:" của mạch.** Có ở `2-08` và `2-10`. Đạt.

**Trình tự trong mạch 2.** Hiện mạch đi như sau:
- vấn đề và trực giác (`2-01`);
- ví dụ có số (`2-02`);
- phát biểu (`2-03`, `2-04`);
- vận dụng (`2-05`);
- phát biểu kèm dòng thay số (`2-06`, `2-07`);
- chứng minh có câu hỏi (`2-08`);
- phát biểu (`2-09`);
- kiểm tra (`2-10`).

Thứ tự vấn đề → trực giác → ví dụ nay đã đúng. Còn **một chỗ lệch** (điểm trừ của "Mạch dẫn dắt"): mọi trang vận dụng chỉ kiểm lại số đã biết của $\pi_1$. Đích mà `2-01` nêu ("dùng được cho chọn đều") không được vận dụng lần nào bằng một phương trình, nên câu nối ra ở `2-10` thiếu chỗ dựa.

---

## Góp ý theo trang (xếp theo mức ưu tiên)

Deck đang có 69/72 trang. Các đề xuất dưới đây không thêm trang. Số âm tiết là ước lượng; người viết deck đo lại bằng `deck_lint.py`.

### 1. Thống nhất bộ nhãn ①–④ giữa cây và chứng minh (`L03-2-02`, `L03-2-08`)

- **Cây `one-step-tree.svg` dùng bốn nhãn**, mỗi nhãn ≤ 5 âm tiết nên không tính vào số đếm:
  - ① "tách lợi tức", đặt trên đường từ gốc tới lá;
  - ② "trung bình $\pi$", đặt cạnh tầng hành động;
  - ③ "trung bình $p$", đặt cạnh tầng phản hồi;
  - ④ "thay bằng $v(s')$", đặt dưới mỗi lá, kèm tam giác xám "tương lai".
- **Kết quả.** Bốn dòng ①–④ của `2-08` khớp đúng bốn nhãn trên cây. Chú giải "②, ③ … Markov một bước" và "④ … tính dừng" đọc thẳng được trên hình.
- **Sửa mục "Số đếm" của `2-08`** cho đúng (bốn nhãn, không phải ba).
- **Chú giải ④ ở `2-08`** viết "④ bổ đề: Markov mọi bước sau, tính dừng" (+2 âm tiết, khoảng 38/40), để dòng ④ gắn tên với `2-03`.

### 2. Neo câu "hai ẩn" bằng một dòng hiển thị (`L03-2-10`, thay cho trang vận dụng riêng)

- **Sau "Lời giải:" (hiện dần)**, thêm công thức hiển thị thứ hai:
  $$x=\tD{q}(\mathrm M,\mathrm{ch})=\tA1+\tB{\tfrac12}\,\tD{v(\mathrm M)}$$
- **Câu nối ra** đổi thành "$v(\mathrm M)$ ở hai vế: hai phương trình, hai ẩn." (khoảng 36/40; 3 ký hiệu nội dòng).
- **Lợi ích.** Đích của `2-01` được dùng lần đầu trên chọn đều, và mạch 3 nhận một hệ có ẩn ở hai vế mà sinh viên đã thấy. Dòng này không trùng `L03-4-09` (hàng Nóng). Với Bài tập 03.1(a) nó chỉ trùng một số hạng (nhánh chậm ở Mát), nên đóng vai một gợi ý.

### 3. Đặc tả sơ đồ cập nhật và thêm dòng thay số (`L03-2-09`; đồng bộ `L03-2-02`, `L03-2-05`)

- **Hình `backup-diagrams.svg`** dùng nhãn ≤ 5 âm tiết, không đổi số đếm 30/30:
  - chú giải "○ trạng thái", "● cặp $(s,a)$";
  - cây $v$: tầng trên tô tím, nhãn (1); tầng dưới nhãn (2);
  - cây $q$: gốc ● ghi "$a$ ấn định"; tầng dưới tô tím ghi "$a'$ ở bước sau";
  - mũi tên nhạt từ lá lên gốc.
- **Cùng kiểu vẽ ○/●** cho `one-step-tree.svg` (`2-02`) và `one-step-tree-slow.svg` (`2-05`). Ba hình cùng tên "sơ đồ cập nhật" thì phải trông như một họ.
- **Dòng thay số** (công thức hiển thị thứ hai, hiện dần):
  $$\tD{q_{\pi_1}}(\mathrm M,\mathrm{ch})=\tA1+\tB{\tfrac12}\underbrace{\bigl(\tC0\cdot\tD{2{,}75}+\tC1\cdot\tD{3{,}5}\bigr)}_{=\,\tD{v_{\pi_1}}(\mathrm M)}=2{,}75$$
  Dòng này khớp số của `2-05`, cho thấy tầng $a'$ bằng số, và cho thấy $q$ đứng ở hai vế, một bước chuẩn bị cho câu nối ra ở `2-10`.

### 4. Sửa hình tách lợi tức (`L03-2-01`)

- Ngoặc dưới ghi $G_{t+1}$; thừa số "$\times\gamma$" đặt cạnh ngoặc.
- Đặt các nút $S_t$, $S_{t+1}$ xen giữa các phần thưởng. Mũi tên đi từ $S_{t+1}$ tới ô "kỳ vọng $=v(S_{t+1})$?".
- Như vậy hình không còn nói "kỳ vọng của $\gamma G_{t+1}$ bằng $v$", và $S_{t+1}$ có mặt trên hình trước khi được dùng.
- Có thể đổi câu nối thành "Chọn đều còn ô '?': cần hệ thức chung." (8 âm tiết, như bản hiện tại), để lý do của mạch có ngay trên trang mở mạch.

### 5. Trực giác cho định lý (`L03-2-07`)

- Thêm lại "**Trực quan.** Gốc là trung bình các lá." (+8 âm tiết, khoảng 37/40). Hoặc, nếu bỏ hẳn, sửa bảng NT31 ở storyboard chung và mục "Lý do" của `2-07` cho khớp. Tôi đề nghị thêm lại, vì dòng thay số tại Nóng dài và lồng nhiều tầng.
- Trong dòng thay số, viết $\underbrace{0}_{v(\mathrm Q)}$ thay cho $0$ trơn, khớp cách viết ở `2-05`.

### 6. Tinh chỉnh

- **`2-02`.** Dòng tính thứ nhất đặt $\underbrace{\tfrac12}_{p}$ và $\underbrace{\tB{\tfrac12}}_{\gamma}$ ở ngoặc đầu, để hai số $\tfrac12$ khác nghĩa có nhãn chữ, không chỉ có màu (NT25). "Nhắc lại:" viết $v_{\pi_1}(\mathrm M)=3{,}5$, $v_{\pi_1}(\mathrm N)=2{,}5$ (4 ký hiệu nội dòng).
- **`2-03`.** Trên hình đặt nhãn ④ cạnh hình nón, dùng cùng tam giác xám "tương lai" như `2-02`. Lát hình nón bằng dãy ô nhỏ "$\pi_1\cdot p\cdot\pi_1\cdot p\cdots$" để thấy ý tưởng chứng minh (cùng các thừa số ở mọi bước) mà không thêm chữ.
- **`2-04`.** Chú giải thêm "hành động đầu ấn định, chưa có (1)" (khoảng 38/40).
- **`2-05`.** Trên `one-step-tree-slow.svg`, cạnh hành động ghi "ấn định", không mang trọng số $\pi$; dòng Nóng viết $\tfrac12\cdot\underbrace{0}_{v(\mathrm Q)}$.
- **`2-06`.** Dòng "Trực quan." viết "Chính sách tất định chọn đúng một $q$: nhánh nhanh của cây ở Mát." (khoảng 31/40).
- **Vệ sinh storyboard.** Sửa mục "Thời lượng mạch 2": thứ tự đang ghi "ví dụ 3; trực quan 2", cần đổi theo deck. Ngoài mạch 2, nên kiểm lại hai liên kết "Trùng trang chiếu" `#/6/13`, `#/6/14` ở storyboard chung: nếu `L03-6-00` là `#/6`, thì `L03-6-12` là `#/6/12`, và hai liên kết đó lệch một trang.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch.** `L03-2-10`: "hai ẩn" không có phương trình làm chỗ dựa. `L03-2-01`: lý do "chọn đều còn '?'" phải lấy từ mạch 1.
- **Hiểu trực quan thuật toán.** `L03-2-02` ↔ `L03-2-08`: nhãn ③ khác nghĩa, có thể dẫn sinh viên trả lời sai câu hỏi ở `2-08`. `L03-2-09`: sơ đồ chưa đặc tả, $a'$ chưa có nghĩa.
- **Mạch dẫn dắt.**
  - Bước vận dụng chỉ kiểm lại số đã biết của $\pi_1$; đích "chọn đều" của `2-01` không được dùng trước câu nối ra `2-10`.
  - Bảng NT31 của storyboard chung không khớp mặt trang `2-07`.
  - Toàn bài: `L03-1-07` chen giữa ví dụ và ứng dụng.
- **Trực quan hóa.** `L03-2-09`, `L03-2-05`: hình chưa đặc tả. `L03-2-01`: hình lệch thừa số $\gamma$, thiếu $S_{t+1}$. `L03-2-07`: công thức trung tâm không còn dòng trực giác hay hình nào.
- **Liên kết ví dụ–toán.**
  - `L03-2-09`: không có dòng thay số, $a'$ chưa có nghĩa.
  - `L03-2-02`: hai số $\tfrac12$ chỉ phân biệt bằng màu.
  - `L03-2-04`: thiếu (1) mà không có lý do.
- **Cân bằng trực giác–chứng minh.** Ý tưởng chứng minh của bổ đề `L03-2-03` chỉ có ở nhãn "cùng $p$, cùng $\pi_1$". Lộ trình chứng minh `2-02` → `2-08` lệch nhãn.
- **Từ lý thuyết đến thuật toán.** Tính chất "mỗi trạng thái một phương trình, ẩn ở hai vế", thứ sinh ra `LẬP-HỆ`, chưa hiện thành phương trình trên mặt trang mạch 2.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn một chỗ cần tác giả chọn, không tính điểm: trang vận dụng ở Nóng của vòng trước được bỏ vì trùng `L03-4-09` và Bài tập 03.1(a), hay chỉ là sót? Nếu cố ý bỏ, cách ở mục 2 (một dòng $x=1+\tfrac12v(\mathrm M)$ ở `2-10`) giữ được bước vận dụng mà không trùng.

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: `2-01` nêu đích và gọi tên chọn đều, nhưng trạm dừng `2-10` ("hai ẩn") chưa có phương trình nào làm chỗ dựa. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: bước then chốt nay có hình "hai lịch sử, một tương lai", nhưng nhãn ③ của cây và của chứng minh khác nghĩa, và sơ đồ `2-09` chưa đặc tả. |
| Mạch dẫn dắt | 8 | Mốc 8: đã đi đúng vấn đề → trực giác → ví dụ, còn bước vận dụng chỉ kiểm lại $\pi_1$ nên chỗ chuyển ra `2-10` thiếu lý do. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: ba hình mới mang ý chính, còn hình `2-09`, `2-05` chưa đặc tả và hình `2-01` lệch thừa số $\gamma$. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: công thức trung tâm `2-07` nối đủ bốn số hạng với dòng thay số, còn `2-09` không có số và $a'$ chưa có nghĩa. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: mỗi kết quả có trực giác và lộ trình chứng minh, nhưng ý tưởng chứng minh của bổ đề chỉ ở một nhãn hình, và lộ trình `2-02` → `2-08` lệch nhãn. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: `2-07` sinh `LẬP-HỆ`, `2-04` sinh `TÍNH-Q`, nhưng "ẩn ở hai vế" chưa hiện thành một phương trình trên mặt trang. |
