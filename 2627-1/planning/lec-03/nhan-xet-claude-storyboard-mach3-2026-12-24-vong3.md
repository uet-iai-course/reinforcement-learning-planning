# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Dạng ma trận và nghiệm duy nhất", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `81b77c9` cộng thay đổi chưa commit; 13 trang (L03-3-00, L03-3-01, L03-3-08, L03-3-02, L03-3-03, L03-3-04, L03-3-05, L03-3-06, L03-3-07, L03-4-01, L03-2-10, L03-1-05, L03-2-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach3-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Dạng ma trận và nghiệm duy nhất", Bài 03: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-3-08). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 3 "Dạng ma trận và nghiệm duy nhất" (Bài 03), bản sau chỉnh sửa

Tôi đã đọc `storyboard-mach.md` (L03-3-00 … L03-3-08), `storyboard-chung.md`, `nhan-xet-truoc.md` và các mục §1, §3 của `ghi-chu.md`. Các tệp không có mục từng trang của mạch 1, 4 và 6. Vì vậy các bước NT-RL-14 nằm ngoài mạch 3 tôi chỉ kiểm được theo bảng ánh xạ của `storyboard-chung.md`. Mọi phép tính trên mặt trang tôi đã tính lại và đều đúng: hệ của $\pi_1$, $(\tfrac34;\tfrac14)$ và $1{,}5$ của chọn đều, phép thay số $(3{,}5;2{,}5)$, $P_{\pi_1}^2=P_{\pi_1}$, $I-P_{\pi_{\mathrm{ch}}}$, $\det(I-P_{\pi_{\mathrm{nh}}})=\tfrac12$ và $(-6;-10)$.

---

## Kể lại như sinh viên

*(Tôi chỉ dùng mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ

"Mạch trước cho mỗi trạng thái một phương trình Bellman. Dưới $\pi_1$, hai phương trình ở Mát và Nóng có ẩn ở cả hai vế. Chọn đều, chính sách còn ô '?' ở mở đầu, cũng cho một hệ như vậy. Mạch này viết hệ của mọi chính sách thành một phương trình ma trận $v=r_\pi+\gamma P_\pi v$. Nó chứng minh rằng khi $\gamma<1$ hệ có đúng một nghiệm, và nghiệm đó là $v_\pi$. Với $\gamma=1$, luôn chậm làm hệ hỏng. Mạch dừng ở chỗ còn thiếu cách giải hệ $n$ ẩn."

**Không rút ra được từ trang chiếu:**
- **`L03-3-01`: vì sao "chưa giải được".** Hai phương trình bậc nhất hai ẩn thì sinh viên giải được bằng phép thế. Trang không nói chỗ thiếu thật sự: cách tính của Bài 02 không dùng được cho chọn đều, và chưa biết hệ có đúng một nghiệm hay không. Dòng sau ("điều kiện để hệ có đúng một nghiệm") lấp được một nửa.
- **`L03-3-01`: ½ nào là $\gamma$.** Số ½ ngoài ngoặc chỉ khác số ½ trong ngoặc ở màu. Storyboard đã chủ động để việc gọi tên $\gamma$ cho ghi chú diễn giả, nên trên mặt trang vẫn chỉ có màu (trái NT25).

### 2. Các phương pháp

**(a) Lập $P_\pi$, $r_\pi$ (`L03-3-02`, `L03-3-03`)**
- Ý tưởng: chính sách đã cố định thì lấy trung bình theo hành động trước. Kết quả là một ma trận chuyển và một vector thưởng, không còn lựa chọn nào.
- Bằng lời: mỗi cạnh của đồ thị dưới chính sách thành một ô cùng màu trong lưới. Mỗi hàng là phân phối của trạng thái kế. Tổng hàng bằng 1 trừ xác suất kết thúc: dưới $\pi_1$ không cạnh nào vào Q, nên tổng hàng bằng 1; luôn nhanh có hàng Nóng $(0;0)$. Với chính sách ngẫu nhiên, mỗi hàng là trung bình của các hàng theo từng hành động: chọn đều ở Mát cho ½ hàng "chậm" cộng ½ hàng "nhanh", ra $(\tfrac34;\tfrac14)$, thưởng $1{,}5$.
- Vì sao giải được vấn đề: $n$ phương trình gom thành một phương trình vector, dùng chung cho mọi chính sách.
- Khác Bài 02: không cần cấu trúc riêng của từng chính sách.
- Kể lại được đủ. Chỉ còn hai số thưởng 1 và 2 ở dòng "Ví dụ." chưa có nhãn hành động, nhưng sinh viên đoán được nhờ nhãn ch, nh của hai vector.

**(b) Dạng ma trận (`L03-3-04`)**
- Kể lại được trọn: thưởng một bước cộng giá trị bước sau đã chiết khấu. Hàng $i$ là phương trình Bellman tại $s_i$, và trang có dòng thay số với $(3{,}5;2{,}5)$.
- Còn một chỗ nhỏ: dòng "Chứng minh. Đổi thứ tự hai tổng hữu hạn." không nói đó là hai tổng nào.

**(c) Định lý nghiệm duy nhất và chuỗi Neumann (`L03-3-05`)**
- Ý tưởng: khi $\gamma<1$, ma trận $I-\gamma P_\pi$ khả nghịch. Thế phương trình vào chính nó nhiều lần thì giá trị thành tổng của các thưởng theo từng bước, mỗi bước chiết khấu thêm một lần.
- Bằng lời: mỗi lần thế, thêm một số hạng và nhân thêm $\gamma P_\pi$. Với $\pi_1$, bình phương ma trận bằng chính nó, nên từ bước 1 trở đi số hạng nào cũng là $(1{,}5;1{,}5)$. Cộng $2$ với $1{,}5$ lần $(\tfrac12+\tfrac14+\cdots)$ ra $3{,}5$.
- Vì sao giải được vấn đề: định lý bảo đảm giải hệ thì ra đúng $v_\pi$.
- **Không rút ra được từ trang chiếu (`L03-3-05`):**
  - Vì sao phần còn lại sau mỗi lần thế biến mất, tức là $\gamma<1$ đi vào chuỗi ở đâu.
  - Nhãn "(2) chuyển nhiều bước" không nói rõ là đúng $k$ bước. Vì vậy ý "$P_\pi^k r_\pi$ là thưởng kỳ vọng ở bước $k$" sinh viên vẫn phải đoán một phần.

**(d) Chứng minh nghiệm duy nhất (`L03-3-06`)**
- Bằng lời: hàng không âm và tổng không quá 1, nên nhân với $P_\pi$ không làm tăng chuẩn cực đại. Nếu $x=\gamma P_\pi x$ thì chuẩn của $x$ không quá $\gamma$ lần chính nó, nên $x=0$. Hiệu hai nghiệm thỏa hệ thuần nhất nên bằng 0. $v_\pi$ thỏa hệ, nên là nghiệm duy nhất.
- Kể lại được đủ. "Lời giải:" chỉ ghi "dòng (2)", không có lý do; nhưng ghép với câu nối và vector $\mathbf 1$ ở `L03-3-07` thì sinh viên tự kể được.

**(e) Phản ví dụ $\gamma=1$ (`L03-3-07`)**
- Bằng lời: dưới luôn chậm, hàng Mát của $I-P$ toàn 0. Vector $\mathbf 1\ne0$ bị đưa về 0, nên dòng (2) hỏng. Hàng Mát thành $v(\mathrm M)=1+v(\mathrm M)$, vô nghiệm. Nếu lượt chắc chắn kết thúc từ mọi trạng thái thì hệ vẫn có nghiệm duy nhất.
- **Không rút ra được từ trang chiếu (`L03-3-07`):**
  - Đường tính của $(-6;-10)$. Định thức $\tfrac12$ chỉ cho biết ma trận khả nghịch; vector $r_{\pi_{\mathrm{nh}}}=(2;-10)$ không có trên trang, nên sinh viên không tính lại được nghiệm.
  - Luôn nhanh có thỏa điều kiện của dòng "Lưu ý:" không: phải tự ghép với dòng "xe chắc chắn sang Q" ở `L03-3-02`.
  - "Vô nghiệm" có nghĩa gì với $v_\pi$: lợi tức $1+1+\cdots$ không hữu hạn. Ý này không có trên trang.

**(f) Câu hỏi về dấu (`L03-3-08`)**
- Kể lại được: $r_\pi\ge0$ thì mọi số hạng của chuỗi Neumann không âm, nên $v_\pi\ge0$.

### 3. Các công thức chính

| Công thức (trang) | Kể bằng lời | Chỗ không rút ra được |
|---|---|---|
| Hai phương trình của $\pi_1$ (`L03-3-01`) | 2 hoặc 1 là thưởng; ½ trong ngoặc là xác suất sang M, N; ½ ngoài ngoặc nhân vào trung bình giá trị kế | **`L03-3-01`:** ½ ngoài ngoặc là $\gamma$ chỉ thấy qua màu |
| $(P_\pi)_{ij}$, $(r_\pi)_i$ (`L03-3-03`) | (1) trọng số chính sách; mỗi ô là xác suất một bước; có dòng thay số trên chọn đều, nhãn ch, nh | Đủ |
| $v_\pi=r_\pi+\gamma P_\pi v_\pi$ (`L03-3-04`) | (1) thưởng một bước; (2) giá trị bước sau; thay số đủ | Đủ |
| $v_\pi=(I-\gamma P_\pi)^{-1}r_\pi=\sum\gamma^kP_\pi^kr_\pi$ (`L03-3-05`) | (1) chiết khấu; (2) chuyển nhiều bước; mỗi lần thế nhân thêm $\gamma P_\pi$; thay số cho $\pi_1$ | **`L03-3-05`:** "nhiều bước" chưa phải "$k$ bước"; vì sao phần còn lại biến mất |
| Dòng (1)–(3) (`L03-3-06`) | (1) chuẩn không tăng; (2) hệ thuần nhất chỉ có nghiệm 0; (3) $v_\pi$ thỏa hệ | Đủ |
| $I-P_{\pi_{\mathrm{ch}}}$, $(I-P)\mathbf 1=\mathbf 0$, $\det(I-P_{\pi_{\mathrm{nh}}})$ (`L03-3-07`) | hàng Mát toàn 0; $\mathbf 1$ là $x\ne0$ làm dòng (2) hỏng; định thức $\tfrac12\ne0$ nên khả nghịch | **`L03-3-07`:** thiếu $r_{\pi_{\mathrm{nh}}}$ nên không có đường tính tới $(-6;-10)$ |

---

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Đề xuất | Trạng thái | Đánh giá |
|---|---|---|
| `3-00`: thêm từ khóa "hệ suy biến khi $\gamma=1$" | **Đã làm** | Đủ 5 cụm, khớp mục tiêu 2 |
| `3-01`: câu nối gọi tên $\gamma=\tfrac12$ | **Chưa làm** (chuyển xuống ghi chú diễn giả) | Mặt trang vẫn phân biệt hai số ½ chỉ bằng màu |
| `3-01`: dòng "chọn đều cho hệ cùng dạng" | **Đã làm** | Nối được với ô "?". Riêng chữ "chưa giải được" chưa nói đúng chỗ thiếu |
| `3-01`: câu "điều kiện" khỏi hai nghĩa | **Đã làm** | Tốt |
| `3-02`: mô tả hình vào storyboard | **Đã làm** | Tốt: có đồ thị, lưới, mũi tên cùng màu, cột $r$, cột tổng hàng, nhãn thứ tự, Q xám. Lưới nhỏ của luôn nhanh không làm, dòng chữ vẫn giữ; trang ở 28/30, xa đích 20 |
| `3-03`: nhãn ch, nh cho hai vector | **Đã làm** | Tốt |
| `3-05`: đưa $\gamma<1$ lên dòng định lý | **Đã làm** | Tốt; lấp được hở ở "Từ lý thuyết đến thuật toán" |
| `3-05`: thêm $P_{\pi_1}^2=P_{\pi_1}$ | **Đã làm** | Tốt; hết bước nhảy |
| `3-05`: dòng "Trực quan." thế phương trình vào chính nó | **Đã làm** | Tốt; nay là ý tưởng chứng minh của chuỗi Neumann. Còn thiếu ý "phần còn lại co về 0" |
| `3-05`: hình F4 | Không làm | Hợp lý: trang 36/40, có hình thì trần 30, không vừa (xem phương án ở dưới) |
| `3-06`: "tổng không quá 1" bằng chữ; "hiệu hai nghiệm" | **Đã làm** | Tốt; bước then chốt (2) ⇒ (3) đã có lời |
| `3-06`: "Lời giải:" kèm lý do | Chưa làm | Storyboard giữ trang ở 40 theo lint, trong khi luật cố định cho 50 |
| `3-07`: câu nối trỏ về dòng (2) | **Đã làm** | Tốt; chỗ chuyển `3-06` → `3-07` đã có lý do |
| `3-07`: đường tính cho $(-6;-10)$ | **Làm một phần** | Có định thức $\tfrac12$ nhưng thiếu $r_{\pi_{\mathrm{nh}}}$ |
| `3-07`: hình F3; "lợi tức không hữu hạn" | Chưa làm | Trang vẫn không có hình; "vô nghiệm" chưa có nghĩa |
| Storyboard: trường "Liên kết" của `3-02`, `3-03`; "Dòng dẫn", "Câu chuyện" | **Đã làm** | Tốt. Còn sót: "Liên kết" của `3-04` vẫn ghi "← ví dụ ma trận"; dòng "Thời lượng" liệt kê định nghĩa trước ví dụ ma trận |

Ngoài tệp mạch còn hai chỗ cũ trong `storyboard-chung.md`:
- Bảng "Công thức trung tâm", hàng `L03-3-05`, vẫn ghi "một nhãn" và dòng "Trực quan." "$\gamma=0$: chỉ còn thưởng một bước". Cả hai không khớp bản mạch mới.
- Tiêu đề bảng "Chu trình TB27" ghi thứ tự "… → kết quả → ví dụ", trái thứ tự đã chốt (ví dụ có số đứng trước phát biểu).

---

## Kiểm trình tự NT-RL-14 và ranh giới với Bài 02

| Bước | Nơi trên deck | Kết quả |
|---|---|---|
| 1 Bài toán; giới hạn của Bài 02 (giá trị chính sách tổng quát chưa tính tay được) | `L03-1-05` (bảng cách tính của Bài 02, chọn đều "?") | Đạt; `L03-3-01` nhắc lại ô "?" |
| 2 Ví dụ chung xe đua | `L03-1-06` | Đạt |
| 3 Ứng dụng có nguồn | `L03-1-08` (Szepesvári 2010; Bertsekas 2020) | Đạt; `L03-1-07` chen giữa nhưng thuộc khung mở đầu |
| 4 Tính chất (TB27 trong mạch 3) | vấn đề `3-01` → trực giác và ví dụ có số `3-02` → phát biểu `3-03`, `3-04`, `3-05` → ý tưởng chứng minh `3-06` → vận dụng `3-07` → kiểm tra `3-06`, `3-08` | Đạt ở cấp mạch; hai chỗ lệch nhẹ trong trang, ghi ở "Mạch dẫn dắt" |
| 5 Ý tưởng, một bước tính tay | `L03-4-01` | Đạt theo bảng ánh xạ |
| 6 Listing, chạy tay hiện dần | `L03-4-02`, `L03-4-03`; `L03-4-04` … `L03-4-06` | Đạt theo bảng ánh xạ |
| 7 Cài đặt | `L03-4-07` | Đạt theo bảng ánh xạ |
| 8 Hội tụ | `L03-4-08` | Đạt theo bảng ánh xạ |
| 9 Cải tiến | mạch 5, 6 | Bài khái niệm không đòi |
| 10 Câu hỏi, bài tập | mạch 3: "Câu hỏi:" ở `3-06`, `3-08`; bài tổng hợp có lời giải ở `L03-6-12`, `L03-6-13`, cuối mạch nội dung cuối | Đạt |

**Ranh giới với Bài 02.**
- Mạch 3 không định nghĩa lại MDP, lợi tức, $v_\pi$, $q_\pi$: đạt.
- Giả thiết: "giả thiết chung" gồm các tập hữu hạn và $0\le\gamma<1$; nay $\gamma<1$ còn hiện ngay trên dòng định lý `3-05`: đạt.
- $\gamma=1$ chỉ xuất hiện ở phản ví dụ, và dòng "Lưu ý:" đúng phạm vi của Định lý 03.10.
- Phương trình tối ưu không thuộc mạch này.

---

## Điểm trừ theo tiêu chí

**Ý đồ của mạch**
1. `L03-3-01`: chữ "chưa giải được" không nói đúng chỗ thiếu. Sinh viên có thể tự giải được hai phương trình hai ẩn. Chỗ thiếu thật sự là cách tính của Bài 02 không dùng được cho chọn đều, và chưa biết hệ có đúng một nghiệm.
2. `L03-3-01`: $\gamma=\tfrac12$ chỉ phân biệt bằng màu (NT25).

**Hiểu trực quan thuật toán** (mạch khái niệm; chấm theo các phương pháp lập hệ, nghiệm duy nhất, chuỗi Neumann)
3. `L03-3-05`: bước "phần còn lại sau $K$ lần thế co về 0", chỗ $\gamma<1$ đi vào chuỗi Neumann, không có trên trang.
4. `L03-3-07`: $(-6;-10)$ thiếu $r_{\pi_{\mathrm{nh}}}$ nên không tính lại được.

**Mạch dẫn dắt**
5. `L03-3-07`: từ dòng "Lưu ý:" sang định thức của luôn nhanh thiếu lý do. Trang không nói luôn nhanh là chính sách chắc chắn kết thúc từ mọi trạng thái.
6. Lệch thứ tự nhẹ trong trang `L03-3-03`: "Ví dụ." (chọn đều, ngẫu nhiên) đứng trước "Trực quan." (trường hợp tất định). Thứ tự đã chốt là trực giác rồi mới tới ví dụ có số, và trường hợp tất định chính là cầu nối từ `3-02`.
7. `L03-3-08`: câu nối ra "Còn cần cách giải hệ $n$ ẩn" nói nhỏ hơn giới hạn thật. Sinh viên đã biết khử Gauss; cái mạch 4 cung cấp là một thủ tục cho MDP bất kỳ, kèm chi phí.
8. Storyboard, không lên mặt trang: trường "Liên kết" của `3-04`, dòng "Thời lượng", và hai bảng của `storyboard-chung.md` đã nêu ở trên.

**Trực quan hóa**
9. Cả mạch chỉ có một hình (`3-02`). Cấu trúc của phản ví dụ (vòng tự thân xác suất 1 ở Mát, Q không tới được, đối chiếu với luôn nhanh) ở `3-07` vẫn chỉ là ma trận và chữ. Quá trình cộng dồn của chuỗi Neumann (`3-05`) và phép co (`3-06`) cũng chỉ là chữ và công thức.

**Liên kết ví dụ–toán**
10. `L03-3-01`: hệ số $\gamma$ chưa có nhãn.
11. `L03-3-05`: nhãn (2) "chuyển nhiều bước" chưa gắn với đúng $k$ bước.
12. `L03-3-07`: thiếu $r_{\pi_{\mathrm{nh}}}$ (trùng điểm 4).

**Cân bằng trực giác–chứng minh**
13. `L03-3-05`: phần (c) đã có trực giác và ví dụ, nhưng ý tưởng chứng minh dừng ở phép thế, chưa nói vì sao phần còn lại biến mất.

**Từ lý thuyết đến thuật toán**
- Không còn điểm trừ trong phạm vi tôi kiểm được: `LẬP-HỆ` dựa vào `3-03` (và tổng hàng ở `3-02`), `GIẢI-TUYẾN-TÍNH` dựa vào `3-05` (nay có $\gamma<1$), `KIỂM-PHẦN-DƯ` dựa vào `3-04` và chuẩn cực đại ở `3-06`. Tôi không đọc được listing ở `L03-4-02`, `L03-4-03`.

---

## Đề xuất sửa theo trang

Mạch vẫn 9 trang. Số âm tiết dưới đây là ước lượng; cần đo lại bằng `deck_lint.py`.

**`L03-3-01`** (≈ 35/40; 1 ký hiệu nội dòng)
- Trong công thức hiển thị, gắn nhãn cho hệ số ngoài ngoặc: `\underbrace{\tB{\tfrac12}}_{\gamma}` ở cả hai dòng. Nhãn này không tốn âm tiết và hết lỗi "chỉ bằng màu".
- Dòng hiện dần thứ nhất: "Chọn đều cho hệ cùng dạng; cách tính của Bài 02 không dùng được."
- Giữ dòng "Cần dạng chung, và điều kiện để hệ có đúng một nghiệm."

**`L03-3-02`** (tinh chỉnh, để xuống gần đích 20)
- Thêm vào hình một lưới nhỏ hiện dần cho luôn nhanh: hàng Mát "½ ½", hàng Nóng "0 0" được tô; mũi tên từ N sang Q, nhãn "sang Q"; cột tổng hàng "1; 0".
- Bỏ dòng chữ "Luôn nhanh có hàng Nóng …". Trang còn khoảng 18/30.

**`L03-3-03`.** Đổi thứ tự hai dòng: "**Trực quan.** $\pi$ tất định: hàng $i$ là phân phối kế." đứng ngay sau chú giải, rồi mới đến "**Ví dụ.** Chọn đều ở Mát:". Việc đổi chỗ không đổi số đếm. Trang đi từ trường hợp tất định của `3-02` sang trường hợp trộn.

**`L03-3-04`** (tinh chỉnh). Viết rõ hai tổng: "**Chứng minh.** Đổi thứ tự tổng theo $a$ và tổng theo $s_j$." (≈ 37/40; 4 ký hiệu nội dòng).

**`L03-3-05`** (≈ 39/40; 4 ký hiệu nội dòng)
- Chú giải: "(1) chiết khấu · (2) chuyển $k$ bước". Cùng số âm tiết với bản hiện tại. Sinh viên đọc được rằng hàng $i$ của $P_\pi^k$ là phân phối sau $k$ bước, nên $P_\pi^kr_\pi$ là thưởng kỳ vọng ở bước $k$.
- "**Trực quan.** Thế phương trình vào chính nó: mỗi lần nhân thêm $\tB\gamma P_\pi$, phần còn lại co về 0." Câu này là dòng ý tưởng chứng minh đầy đủ cho (c): phần còn lại có chuẩn không quá $\gamma^K\lVert v_\pi\rVert_\infty$, theo dòng (1) của `3-06`.
- Dòng "**Ý nghĩa:** với $\pi_1$:" rút thành "**Ý nghĩa:**". Chỉ số $\pi_1$ đã có trong công thức hiển thị, và bỏ nó thì còn chỗ cho ký hiệu $k$.
- Phương án nếu muốn có hình F4 (biểu đồ cột từ Mát: thưởng đã chiết khấu 2; 0,75; 0,375; 0,19; 0,09, tổng dồn 2; 2,75; 3,13; 3,31; 3,41 tiến tới đường đứt 3,5): trang có hình chỉ được trần 30, không vừa với định lý, chú giải và dòng "Trực quan.". Chỉ làm được bằng cách tách thành một trang "Ví dụ: chuỗi Neumann của $\pi_1$" ngay sau `3-05`. Deck lên 70/72 trang; lấy 1,5 phút từ `3-04` (2 → 1,5) và `3-06` (2,5 → 1,5). Đây là phương án tùy tác giả.

**`L03-3-06`** (≈ 46/50; 4 ký hiệu nội dòng; trang "Ý tưởng chứng minh" không hình được 50 theo quyết định đã chốt)
- "**Lời giải:** dòng (2): $\lVert x\rVert_\infty\le\lVert x\rVert_\infty$ không ép $x$ về 0."

**`L03-3-07`.** Hai phương án.

*Phương án có hình F3* (≈ 27–30/30; 3 ký hiệu nội dòng). Đây là phương án nên chọn, vì nó nâng Trực quan hóa.
- Hình hai ô cùng khuôn với `matrix-graph-pi1.svg`, rộng ≥ 900 px:
  - Ô trái, nhãn "luôn chậm": Mát có vòng tự thân nét đậm, nhãn "1"; dưới Mát ghi "1+1+⋯". Nóng có hai cạnh ½, về Mát và ở lại Nóng. Q xám, không cạnh nào vào. Dưới ô trái là hàng Mát của $I-P$ "0 0" được tô.
  - Ô phải, nhãn "luôn nhanh": Mát có hai cạnh ½; Nóng có cạnh xác suất 1 sang Q, nhãn "chắc chắn tới Q". Dưới ô phải ghi "det ½".
  - Mọi nhãn ≤ 5 âm tiết.
- Câu nối giữ nguyên.
- Công thức hiển thị thứ nhất giữ nguyên.
- "$\tD v(\mathrm M)=\tA1+\tD v(\mathrm M)$: vô nghiệm." (bỏ chữ "Hàng Mát:", hình đã tô hàng đó).
- "**Lưu ý:** lượt chắc chắn kết thúc từ mọi trạng thái: hệ vẫn có một nghiệm."
- Công thức hiển thị thứ hai, có $r_{\pi_{\mathrm{nh}}}$ để có đường tính:
  $$\begin{pmatrix}\tfrac12&-\tfrac12\\0&1\end{pmatrix}\tD v=\tA{\begin{pmatrix}2\\-10\end{pmatrix}},\quad\det=\tfrac12\ \Rightarrow\ \tD{v_{\pi_{\mathrm{nh}}}}=(-6;\,-10)$$
  Hàng Nóng cho $-10$; hàng Mát cho $\tfrac12v(\mathrm M)+5=2$, tức $v(\mathrm M)=-6$.

*Phương án không hình* (≈ 37–40/40)
- Thêm "lợi tức không hữu hạn" vào dòng "vô nghiệm".
- Thêm "như luôn nhanh" vào dòng "Lưu ý:".
- Dùng công thức hiển thị thứ hai như trên.

**`L03-3-08`** (≈ 40/40; 3 ký hiệu nội dòng). Câu nối ra: "Chưa có thủ tục cho MDP bất kỳ."

**Storyboard**
- Sửa trường "Liên kết" của `3-04` thành "← định nghĩa `L03-3-03`".
- Sửa dòng "Thời lượng" theo thứ tự trang.
- Trong `storyboard-chung.md`: sửa hàng `L03-3-05` của bảng "Công thức trung tâm" (hai nhãn; dòng "Trực quan." mới) và tiêu đề bảng "Chu trình TB27" (ví dụ có số đứng trước phát biểu).

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn một câu hỏi về công cụ: theo quyết định đã chốt, trang "Ý tưởng chứng minh: …" không hình được trần 50, nhưng storyboard ghi rằng `deck_lint.py` chỉ cho 40. Lint có được chỉnh cho khớp không? Nếu được, đề xuất ở `L03-3-06` (≈ 46/50) đưa được lý do của "Lời giải:" lên ngay trang đó.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa 8 và 9: `3-01` và `3-08` nay cho kể lại được mục đích và lý do (chọn đều "?", điều kiện một nghiệm, giới hạn ra mạch 4), còn chữ "chưa giải được" chưa nói đúng chỗ thiếu và $\gamma$ ở `3-01` chỉ có màu. |
| Hiểu trực quan thuật toán | 8,5 | Giữa 8 và 9: lập $P_\pi$, dạng ma trận và chứng minh nghiệm duy nhất kể được đủ bằng lời, còn bước "phần còn lại co về 0" của chuỗi Neumann (`3-05`) và đường tính $(-6;-10)$ (`3-07`) chưa có trên trang. |
| Mạch dẫn dắt | 8,5 | Giữa 8 và 9: thứ tự vấn đề → ví dụ → phát biểu → vận dụng → kiểm tra đã đúng và `3-06` → `3-07` có lý do, còn bước "Lưu ý:" sang luôn nhanh ở `3-07` thiếu lý do, `3-03` đặt ví dụ trước trực giác và câu nối ra `3-08` nói nhỏ hơn giới hạn thật. |
| Trực quan hóa | 8 | Mốc 8: hình `3-02` nay được mô tả đủ và mang ý cạnh → ô, tổng hàng, Q không tới được, nhưng cấu trúc phản ví dụ ở `3-07` và quá trình cộng dồn của chuỗi Neumann vẫn chỉ là chữ và công thức. |
| Liên kết ví dụ–toán | 8,5 | Giữa 8 và 9: `3-03`, `3-04`, `3-05` có nhãn và dòng thay số trên xe đua, còn $\gamma$ ở `3-01` chưa có nhãn, nhãn "chuyển nhiều bước" chưa nói $k$ bước, và `3-07` thiếu $r_{\pi_{\mathrm{nh}}}$. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa 8 và 9: dạng ma trận có dòng chứng minh, nghiệm duy nhất có ý tưởng chứng minh kèm phản ví dụ, chuỗi Neumann có trực giác và ví dụ, chỉ còn thiếu ý vì sao phần còn lại biến mất. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: theo bảng ánh xạ, mỗi hàm con `LẬP-HỆ`, `GIẢI-TUYẾN-TÍNH`, `KIỂM-PHẦN-DƯ` gắn với `3-03`, `3-05` (nay có $\gamma<1$ trên dòng định lý) và `3-04`, `3-06`; tôi không đọc được listing của mạch 4 để kiểm từng dòng. |
