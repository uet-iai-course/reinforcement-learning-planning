# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Dạng ma trận và nghiệm duy nhất", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `81b77c9`; 13 trang (L03-3-00, L03-3-01, L03-3-08, L03-3-02, L03-3-03, L03-3-04, L03-3-05, L03-3-06, L03-3-07, L03-4-01, L03-2-10, L03-1-05, L03-2-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach3-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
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

Tôi đã đọc `storyboard-mach.md` (9 trang, từ `L03-3-00` đến `L03-3-08`), `storyboard-chung.md`, `nhan-xet-truoc.md`, và §1, §3, phần mở §4 của `ghi-chu.md`. Trang ý tưởng "giải một lần" đã chuyển sang `L03-4-01`. Tệp này không có mục từng trang của mạch 1 và mạch 4, nên các bước NT-RL-14 nằm ngoài mạch 3 tôi chỉ kiểm theo bảng ánh xạ của `storyboard-chung.md`.

Mục "Hình" ở `L03-3-02` chỉ ghi tên tệp `matrix-graph-pi1.svg`. Vì vậy tôi lấy hình dự kiến theo mô tả hình trong ghi chú §3.1: bên trái là đồ thị $\pi_1$, bên phải là lưới $2\times2$ toàn ½ và cột $r$ ghi 2, 1.

---

## Kể lại như sinh viên

*(Tôi chỉ dùng mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ

"Mạch trước cho mỗi trạng thái một phương trình Bellman. Dưới $\pi_1$, hai phương trình ở Mát và Nóng có ẩn ở cả hai vế. Mạch này viết chúng thành một phương trình ma trận $v=r_\pi+\gamma P_\pi v$, rồi chứng minh hệ có đúng một nghiệm và nghiệm đó là $v_\pi$. Mạch cũng cho một chính sách làm hệ hỏng khi $\gamma=1$, và kết thúc bằng câu: còn cần cách giải hệ $n$ ẩn."

**Không rút ra được từ trang chiếu:**
- **`L03-3-01`: vì sao cần dạng chung.** Cả mạch chỉ thay số cho $\pi_1$, mà $(3{,}5;2{,}5)$ sinh viên đã biết. Không trang nào nối với hai ô "?" của chọn đều ở mở đầu. Dòng "Ví dụ." ở `L03-3-03` có tính hàng Mát của chọn đều, nhưng không nói đó chính là chính sách chưa tính được.
- **`L03-3-01`: $\gamma=\tfrac12$ không được gọi tên.** Số ½ ngoài ngoặc chỉ khác số ½ trong ngoặc ở màu. Trang không có chú giải nào cho biết ½ nào là $\gamma$, ½ nào là xác suất.
- **`L03-3-01`: câu cuối đọc được hai nghĩa.** "Cần dạng chung, và điều kiện để nghiệm duy nhất là $v_\pi$" có thể hiểu là "điều kiện để nghiệm duy nhất" hoặc "điều kiện để nghiệm (duy nhất) bằng $v_\pi$".

### 2. Các phương pháp

**(a) Lập $P_\pi$, $r_\pi$ (`L03-3-02`, `L03-3-03`)**
- Ý tưởng: chính sách đã cố định thì lấy trung bình theo hành động trước. Kết quả là một ma trận chuyển và một vector thưởng, không còn lựa chọn nào.
- Bằng lời:
  - Mỗi cạnh của đồ thị dưới chính sách thành một ô của ma trận.
  - Mỗi hàng của ma trận là phân phối của trạng thái kế.
  - Tổng hàng bằng 1 trừ xác suất kết thúc. Ví dụ, luôn nhanh có hàng Nóng $(0;0)$ vì xe chắc chắn sang Q.
  - Với chính sách ngẫu nhiên, mỗi hàng là trung bình có trọng số của các hàng ứng với từng hành động. Chọn đều ở Mát cho hàng $(\tfrac34;\tfrac14)$ và thưởng 1,5.
- Vì sao giải được vấn đề: $n$ phương trình gom thành một phương trình vector, nên dùng được đại số tuyến tính.
- Khác Bài 02: dùng cho mọi chính sách, kể cả chính sách ngẫu nhiên.
- **Không rút ra được từ trang chiếu (`L03-3-03`):** trong dòng "Ví dụ.", hai vector $(1;0)$ và $(\tfrac12;\tfrac12)$ không có nhãn. Sinh viên phải tự đoán đó là hàng Mát của "chậm" và của "nhanh", và hai số 1, 2 là thưởng của hai hành động đó.

**(b) Dạng ma trận (`L03-3-04`)**
- Kể lại được trọn vẹn: thưởng một bước cộng giá trị bước sau đã chiết khấu. Hàng $i$ là phương trình Bellman tại $s_i$, có dòng thay số và dòng chứng minh. Đây là trang tốt nhất của mạch.

**(c) Định lý nghiệm duy nhất và chuỗi Neumann (`L03-3-05`)**
- Ý tưởng: $I-\gamma P_\pi$ khả nghịch. Nghiệm duy nhất là $v_\pi$, và nó bằng tổng thưởng kỳ vọng đã chiết khấu của từng bước.
- Vì sao cần: nó bảo đảm rằng giải hệ thì ra đúng $v_\pi$.
- **Không rút ra được từ trang chiếu (`L03-3-05`):**
  - Vì sao $P_\pi^k$ cho "thưởng kỳ vọng ở bước $k$". Trang không nói hàng $i$ của $P_\pi^k$ là phân phối sau $k$ bước.
  - Vì sao mọi bước từ bước 1 trở đi đều có thưởng 1,5. Dòng "Ý nghĩa:" cho $P_{\pi_1}r_{\pi_1}=(1{,}5;1{,}5)$ rồi nhảy thẳng sang $1{,}5(\tfrac12+\tfrac14+\cdots)$. Bước $P_{\pi_1}^2=P_{\pi_1}$ ở giữa không có trên trang.
  - Giả thiết then chốt $\gamma<1$ không hiện trên trang. Sinh viên phải nhớ nó nằm trong "giả thiết chung" của mạch 1.

**(d) Ý tưởng chứng minh (`L03-3-06`)**
- Bằng lời: hàng của $P_\pi$ không âm và tổng không quá 1, nên nhân với $P_\pi$ không làm tăng chuẩn cực đại. Nếu $x=\gamma P_\pi x$ thì chuẩn của $x$ không quá $\gamma$ lần chính nó, nên $x=0$. $v_\pi$ thỏa hệ, nên là nghiệm duy nhất.
- **Không rút ra được từ trang chiếu (`L03-3-06`):**
  - Vì sao "hệ thuần nhất chỉ có nghiệm 0" kéo theo "nghiệm duy nhất". Trang thiếu ý nối: hiệu của hai nghiệm thỏa hệ thuần nhất.
  - Vì sao dòng (2) là dòng hỏng khi $\gamma=1$. "Lời giải:" chỉ ghi "dòng (2)", không ghi lý do.
  - Phần chuỗi Neumann của định lý không có ý tưởng chứng minh.

**(e) Phản ví dụ $\gamma=1$ (`L03-3-07`)**
- Bằng lời: dưới luôn chậm, xe ở Mát mãi và nhận thưởng 1 mỗi bước. Hàng Mát cho $v=1+v$, nên hệ vô nghiệm và lợi tức không hữu hạn. Nếu lượt chắc chắn kết thúc thì hệ vẫn có nghiệm duy nhất.
- **Không rút ra được từ trang chiếu (`L03-3-07`):**
  - Đẳng thức $(I-P)\mathbf 1=\mathbf 0$ dùng để làm gì. Trang không nói vector $\mathbf 1$ chính là một $x\neq0$ làm dòng (2) của trang trước hỏng, và cũng không nói ma trận vì thế không khả nghịch.
  - Số $(-6;-10)$ của luôn nhanh không có đường tính.

**(f) Câu hỏi về dấu (`L03-3-08`)**
- Kể lại được: $r_\pi\ge0$ thì $v_\pi\ge0$, vì mọi số hạng của chuỗi Neumann không âm. Phương án (B) đã chứa lý do.

### 3. Các công thức chính

| Công thức (trang) | Kể bằng lời | Chỗ không rút ra được |
|---|---|---|
| Hai phương trình của $\pi_1$ (`L03-3-01`) | 2 hoặc 1 là thưởng; ½ ngoài ngoặc nhân vào trung bình giá trị kế; ½ trong ngoặc là xác suất sang M, N | **`L03-3-01`:** ½ nào là $\gamma$ chỉ phân biệt bằng màu |
| $(P_\pi)_{ij}$, $(r_\pi)_i$ (`L03-3-03`) | (1) là trọng số chính sách; mỗi ô là xác suất một bước; có dòng thay số trên chọn đều | **`L03-3-03`:** hai vector của dòng "Ví dụ." chưa có nhãn hành động |
| $v_\pi=r_\pi+\gamma P_\pi v_\pi$ (`L03-3-04`) | (1) là thưởng một bước, (2) là giá trị bước sau; thay số đủ | Đủ |
| $v_\pi=(I-\gamma P_\pi)^{-1}r_\pi=\sum\gamma^kP_\pi^kr_\pi$ (`L03-3-05`) | Số hạng $k$ là thưởng kỳ vọng ở bước $k$, đã chiết khấu; cộng các số hạng ra giá trị | **`L03-3-05`:** vai trò của $P_\pi^k$; vì sao mọi $P_{\pi_1}^kr_{\pi_1}$ bằng $(1{,}5;1{,}5)$ |
| Các dòng (1)–(3) (`L03-3-06`) | (1) chuẩn không tăng; (2) hệ thuần nhất chỉ có nghiệm 0; (3) $v_\pi$ thỏa hệ | **`L03-3-06`:** ý "hiệu hai nghiệm" nối (2) với (3) |
| $P_{\pi_{\mathrm{ch}}}$, $I-P_{\pi_{\mathrm{ch}}}$, $(I-P)\mathbf 1=\mathbf 0$ (`L03-3-07`) | Hàng Mát của $I-P$ toàn 0; vector $\mathbf 1$ bị đưa về 0 | **`L03-3-07`:** ý "suy biến" và mối nối với dòng (2) chưa viết ra; đường tính của $(-6;-10)$ |

---

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Đề xuất (mã cũ → mã mới) | Trạng thái | Đánh giá |
|---|---|---|
| Đặt ví dụ ma trận trước định nghĩa | **Đã làm** (`3-02` ví dụ, `3-03` định nghĩa) | Tốt: đúng trình tự vấn đề → ví dụ → phát biểu. Riêng trường "Liên kết" của `3-02` ("← định nghĩa") và `3-03` ("→ ma trận của $\pi_1$") vẫn ghi theo thứ tự cũ |
| `3-01`: ghi $\pi_1$, lộ cấu trúc $\gamma\cdot p$ | **Đã làm** | Tốt: hàng của `3-04` khớp từng số hạng với hai phương trình này. $\gamma=\tfrac12$ vẫn chưa được gọi tên |
| `3-01`: "chọn đều cũng cho một hệ như vậy" | **Chưa làm** | Đây là chỗ hở lớn nhất của "Ý đồ" |
| `3-01`: "điều kiện để nghiệm duy nhất là $v_\pi$" | Đã làm | Câu đọc được hai nghĩa |
| Định nghĩa: thêm dòng "Ví dụ." trên chọn đều | **Đã làm** | Tốt: nhãn "trung bình theo chính sách" có số. Hai vector chưa có nhãn |
| Chú giải "mỗi ô: xác suất…" | Đã làm | Đủ |
| Hình F1 (cột tổng hàng, mũi tên cùng màu, lưới nhỏ luôn nhanh) | **Làm một phần** | Ý được chuyển thành hai dòng chữ. Hàng $(0;0)$ nay có trên trang, nên lỗi "nói về ma trận không có trên trang" đã hết. Hình vẫn chưa được mô tả trong storyboard |
| `3-05`: ghi rõ "MDP hữu hạn, $\gamma<1$" | **Chưa làm** | Vẫn chỉ ghi "Giả thiết chung" |
| `3-05`: hình F4 cho chuỗi Neumann | Chưa làm | Đã thay bằng dòng $P_{\pi_1}r_{\pi_1}=(1{,}5;1{,}5)$: số 1,5 có đường tính, nhưng còn bước nhảy $P^k$ |
| `3-06`: định nghĩa chuẩn cực đại; lý do của dòng (1) | **Đã làm** | Tốt |
| `3-06`: thêm "khả nghịch" vào mục 2 | Chưa làm | Ý thực sự còn thiếu là "hiệu hai nghiệm" |
| `3-07`: thêm $P_{\pi_{\mathrm{ch}}}$, định nghĩa $\mathbf 1$, sửa câu "Lưu ý:" | **Đã làm** | Tốt; câu "Lưu ý:" nay đúng phạm vi (a), (b) của ghi chú |
| `3-07`: bỏ $(-6;-10)$, thêm hình F3 | Chưa làm | Số vẫn không có đường tính; trang vẫn không có hình |
| Trang cũ "giải một lần" (bước kiểm, "không lặp") | **Giải quyết khác**: chuyển sang `L03-4-01` | Đúng chỗ theo NT-RL-14 bước 5. Hết lỗi $(3{,}5;2{,}5)$ lặp ba lần. Tôi không kiểm được nội dung `L03-4-01` |
| Câu hỏi về dấu: phương án (C) | Đã làm | Tốt |
| Đưa mọi trang về ≤ 4 ký hiệu nội dòng | **Đã làm** | Theo số đo của storyboard, mọi trang ≤ 4 |
| Bài tổng hợp về cuối mạch nội dung cuối | **Đã làm** (`L03-6-12`, `L03-6-13`) | Hết lệch cấp bài |
| `3-00`: từ khóa "hệ suy biến khi $\gamma=1$" | Làm nửa | Đã bỏ "$\gamma=1$" nhưng chưa thêm cụm mới, trong khi mục tiêu 2 có vế "khi nào hệ suy biến" |

Ngoài mặt trang, phần đầu storyboard của mạch còn chép từ bản trước. "Dòng dẫn" ("và giải tay hệ của $\pi_1$") và "Câu chuyện" ("một phép nghịch đảo cho lại $(3{,}5;2{,}5)$") vẫn tả trang "giải một lần" đã sang mạch 4.

---

## Kiểm trình tự NT-RL-14 và ranh giới với Bài 02

| Bước | Nơi trên deck | Kết quả |
|---|---|---|
| 1 Bài toán, giới hạn của Bài 02 | `L03-1-05` (chọn đều "?") | Đạt |
| 2 Ví dụ chung xe đua | `L03-1-06` | Đạt |
| 3 Ứng dụng có nguồn | `L03-1-08` (Szepesvári 2010; Bertsekas 2020) | Đạt. `L03-1-07` chen giữa nhưng thuộc khung mở đầu |
| 4 Tính chất (TB27 trong mạch 3) | `3-01` vấn đề → `3-02` trực giác và ví dụ có số → `3-03`, `3-04`, `3-05` phát biểu → `3-07` vận dụng → `3-06`, `3-08` kiểm tra | **Đạt ở cấp mạch.** Còn hai chỗ lệch nhẹ, ghi ở mục "Mạch dẫn dắt" bên dưới |
| 5 Ý tưởng và một bước tính tay | `L03-4-01` | Đạt theo bảng ánh xạ |
| 6 Listing và chạy tay hiện dần | `L03-4-02`, `L03-4-03`; `L03-4-04` … `L03-4-06` | Đạt theo bảng ánh xạ |
| 7 Cài đặt | `L03-4-07` | Đạt theo bảng ánh xạ |
| 8 Hội tụ | `L03-4-08` | Đạt theo bảng ánh xạ |
| 9 Cải tiến | mạch 5, 6 | Bài khái niệm không đòi |
| 10 Câu hỏi, bài tập | Mạch 3 có "Câu hỏi:" ở `3-06` và `3-08`; "Bài tập: …" `L03-4-10`, `L03-6-11`; bài tổng hợp có lời giải ở `L03-6-12`, `L03-6-13` | Đạt |

**Ranh giới với Bài 02.**
- Mạch 3 không định nghĩa lại MDP, lợi tức, $v_\pi$, $q_\pi$: đạt.
- Giả thiết đúng như ghi chú, vì "giả thiết chung" gồm các tập hữu hạn và $0\le\gamma<1$. Nhưng trên `3-05` và `3-06`, $\gamma<1$ không hiện ra, trong khi đó là giả thiết mà cả mạch xoay quanh.
- Câu "Lưu ý:" ở `3-07` đúng phạm vi của ghi chú.
- Sự tồn tại nghiệm của phương trình tối ưu không thuộc mạch 3.

---

## Điểm trừ theo tiêu chí

**Ý đồ của mạch**
1. `L03-3-01`: mạch không nối với chọn đều "?" của mở đầu. Sinh viên thấy "cần dạng chung" mà không thấy vì sao, vì ví dụ duy nhất là một giá trị đã biết.
2. `L03-3-01`: $\gamma=\tfrac12$ chỉ phân biệt bằng màu, và câu cuối đọc được hai nghĩa.

**Hiểu trực quan thuật toán** (ở mạch này, chấm theo các phương pháp lập hệ và chứng minh nghiệm duy nhất)
3. `L03-3-06`: thiếu ý "hiệu hai nghiệm thỏa hệ thuần nhất". Bước then chốt (2) ⇒ (3) chỉ có công thức.
4. `L03-3-05`: bước $P_{\pi_1}^k r_{\pi_1}=(1{,}5;1{,}5)$ với mọi $k\ge1$ không có trên trang.

**Mạch dẫn dắt**
5. `L03-3-06` → `L03-3-07`: phản ví dụ không trỏ ngược lại dòng (2). Mặt trang không nói $\mathbf 1$ chính là $x\ne0$ thỏa $x=P_{\pi_{\mathrm{ch}}}x$, nên chỗ chuyển thiếu lý do.
6. Lệch trình tự nhẹ ở `L03-3-05`: định lý được phát biểu trước mọi trực giác về vai trò của $\gamma<1$. Dòng "Trực quan." duy nhất là trường hợp suy biến $\gamma=0$, không cho thấy vì sao nghiệm duy nhất.
7. Lỗi của storyboard, không lên mặt trang: trường "Liên kết" của `3-02`, `3-03` và phần "Dòng dẫn", "Câu chuyện" vẫn tả bản cũ.

**Trực quan hóa**
8. Cả mạch chỉ có một hình (`3-02`), và storyboard chưa mô tả hình đó. Ba quá trình vẫn chỉ viết bằng chữ: thưởng cộng dồn theo bước của chuỗi Neumann (`3-05`), xe ở Mát mãi dưới luôn chậm (`3-07`), phép co theo chuẩn cực đại (`3-06`).

**Liên kết ví dụ–toán**
9. `L03-3-03`: hai vector của dòng "Ví dụ." chưa có nhãn hành động.
10. `L03-3-05`: $P_\pi^k$ chưa có nghĩa trên trang.
11. `L03-3-07`: $(-6;-10)$ không có đường tính.

**Cân bằng trực giác–chứng minh**
12. `L03-3-05`/`L03-3-06`: phần chuỗi Neumann của định lý không có ý tưởng chứng minh. Phép thế phương trình vào chính nó là trực giác đồng thời là dòng chứng minh, và chưa có trên trang.

**Từ lý thuyết đến thuật toán**
13. Mỗi hàm con trong listing của mạch 4 có một tính chất ở mạch 3 làm nền:
    - `LẬP-HỆ` dựa vào `3-03`, và dòng kiểm tổng hàng dựa vào `3-02`.
    - `GIẢI-TUYẾN-TÍNH` dựa vào `3-05`.
    - `KIỂM-PHẦN-DƯ` dùng chuẩn cực đại của `3-06` và đẳng thức của `3-04`.

    Chỗ còn hở: điều kiện $\gamma<1$, thứ làm cho `GIẢI-TUYẾN-TÍNH` luôn chạy được, không hiện trên trang định lý.

---

## Đề xuất sửa theo trang

Mạch vẫn 9 trang, không thêm trang. Số âm tiết dưới đây là ước lượng; người viết deck đo lại bằng `deck_lint.py`.

**`L03-3-00`.** Từ khóa (5 cụm):
- "ma trận chuyển $P_\pi$, vector $r_\pi$"
- "dạng ma trận"
- "nghiệm duy nhất khi $\gamma<1$"
- "chuỗi Neumann"
- "hệ suy biến khi $\gamma=1$"

**`L03-3-01`** (≈ 38/40; 3 ký hiệu nội dòng)
- Câu nối: "Dưới $\tC{\pi_1}$, $\tB\gamma=\tfrac12$: mỗi trạng thái một phương trình."
- Hiện dần, mới: "Ẩn ở cả hai vế; chọn đều cho một hệ cùng dạng, chưa giải được." Dòng này nối mạch với ô "?" của mở đầu và trả lời câu "vì sao cần".
- Hiện dần: "Cần dạng chung của hệ, và điều kiện để hệ có đúng một nghiệm, chính là $\tD{v_\pi}$."

**`L03-3-02`.** Ghi mô tả hình vào storyboard:
- Đồ thị $\pi_1$: bốn cạnh ½; nút Q màu xám, không có cạnh nào đi vào.
- Lưới $P_{\pi_1}$ toàn ½; cạnh từ $s_i$ sang $s_j$ nối bằng mũi tên cùng màu tới ô $(i,j)$.
- Cột $r$ ghi 2, 1.
- Cột "tổng hàng" ghi 1, 1.

Nếu đưa hàng $(0;0)$ của luôn nhanh vào hình (một lưới nhỏ hiện dần, nhãn "sang Q"), có thể bỏ dòng chữ thứ ba để trang xuống dưới khoảng 22/30.

**`L03-3-03`.** Gắn nhãn hai vector bằng chỉ số chữ đứng, không dùng `\text`:
$$\tfrac12\underbrace{(1;\,0)}_{\mathrm{ch}}+\tfrac12\underbrace{(\tfrac12;\,\tfrac12)}_{\mathrm{nh}}=(\tfrac34;\,\tfrac14)$$
Công thức hiển thị không tính vào số âm tiết.

**`L03-3-05`** (≈ 37/40; 4 ký hiệu nội dòng)
- "**Định lý.** Giả thiết chung, $\tB\gamma<1$: $I-\tB\gamma P_\pi$ khả nghịch, nghiệm duy nhất:" (giữ công thức hiển thị thứ nhất).
- Hiển thị thứ hai (hiện dần), lấp bước nhảy của $P^k$:
$$P_{\pi_1}^2=P_{\pi_1}\ \Rightarrow\ P_{\pi_1}^k\tA{r_{\pi_1}}=\tA{(1{,}5;\,1{,}5)}\ (k\ge1),\qquad \tD{v_{\pi_1}}(\mathrm M)=\tA2+\tA{1{,}5}\,\tB{(\tfrac12+\tfrac14+\cdots)}=\tD{3{,}5}$$
- Thay dòng "Trực quan." bằng: "**Trực quan.** Thế phương trình vào chính nó: mỗi lần thêm một bước, nhân thêm $\tB\gamma P_\pi$." Dòng này cho trực giác của số hạng $\gamma^kP^k$ (đi $k$ bước rồi chiết khấu $k$ lần), đồng thời là ý tưởng chứng minh của chuỗi Neumann. Nó lấp điểm trừ 4, 6, 10 và 12.
- Phương án có hình F4, nếu muốn nâng điểm Trực quan hóa: biểu đồ cột theo bước $k=0..4$ từ Mát.
  - Cột đậm: thưởng đã chiết khấu 2; 0,75; 0,375; 0,19; 0,09.
  - Chấm nối: tổng dồn 2; 2,75; 3,13; 3,31; 3,41, tiến tới đường đứt 3,5.

  Có hình thì trần 30, nên phải đưa dòng "Trực quan." vào công thức hiển thị thứ hai (dạng thế $v=r+\gamma Pr+\gamma^2P^2v=\cdots$) và để hình mang dòng thay số.

**`L03-3-06`**
- Mục 1 bỏ $P_\pi$, vì dòng (1) đã có, và viết "tổng không quá 1" thay cho "≤ 1". Luật cố định không cho thay chữ bằng ký hiệu.
- Mục 2 thay bằng: "Hiệu hai nghiệm thỏa hệ thuần nhất, nên bằng 0."
- "**Lời giải:** dòng (2): bất đẳng thức thành hiển nhiên, không ép vector về 0." Câu này cần khoảng 46 âm tiết. Luật cố định cho trang "Ý tưởng chứng minh" không hình được 50, nhưng lint chỉ cho 40 (xem câu hỏi cho tác giả). Nếu giữ trần 40, đưa lý do sang `3-07`.

**`L03-3-07`** (≈ 28–30/30 khi có hình; 2 ký hiệu nội dòng)
- Hình F3, theo khuôn của `3-02`:
  - Mát có vòng tự thân "1 · thưởng 1".
  - Nóng có hai cạnh ½: một về Mát, một ở lại Nóng.
  - Q xám, không có cạnh nào đi vào.
  - Dưới Mát ghi "1+1+1+⋯".
  - Nhãn "luôn chậm" (≤ 5 âm tiết, không tính).
- Hiển thị (`aligned`, hai dòng):
  - Dòng một: $\mathbf 1=P_{\pi_{\mathrm{ch}}}\mathbf 1$, tức $(I-P_{\pi_{\mathrm{ch}}})\mathbf 1=\mathbf 0$, nên $\det=0$.
  - Dòng hai: luôn nhanh, $\det(I-P_{\pi_{\mathrm{nh}}})=\tfrac12$, nghiệm $v=(-6;-10)$.

  Dòng một cho thấy vector $\mathbf 1$ là $x\ne0$ làm dòng (2) hỏng; dòng hai cho $(-6;-10)$ đường tính.
- "$\tD v(\mathrm M)=\tA1+\tD v(\mathrm M)$: vô nghiệm, lợi tức không hữu hạn."
- "**Lưu ý:** hệ vẫn có nghiệm duy nhất khi từ mọi trạng thái lượt chắc chắn kết thúc." Bỏ dòng "Luôn nhanh vẫn có…", vì số đã ở dòng hai của công thức hiển thị.

**`L03-3-08`.** Giữ nguyên.

**Storyboard.** Sửa trường "Liên kết" của `3-02` (← bài toán; → định nghĩa) và `3-03` (← ví dụ ma trận; → dạng ma trận). Viết lại "Dòng dẫn" và "Câu chuyện": bỏ phép nghịch đảo, thêm câu nối ra mạch 4.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn một câu hỏi về công cụ: luật cố định cho trang "Ý tưởng chứng minh: …" không hình được 50 âm tiết, nhưng `deck_lint.py` chỉ cho 40, nên storyboard tự giữ `L03-3-06` ở 38/40. Lint có được chỉnh cho khớp luật không? Nếu được, `L03-3-06` có chỗ ghi lý do của "Lời giải:" ngay trên trang.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: `L03-3-01` nêu được cần dạng chung và nghiệm duy nhất, nhưng lý do (chọn đều chưa giải được) phải nhớ từ mạch 1, và $\gamma=\tfrac12$ chỉ phân biệt bằng màu. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: lập $P_\pi$, $r_\pi$ nay có số cho chính sách ngẫu nhiên, nhưng bước "nghiệm duy nhất" ở `3-06` (hiệu hai nghiệm) và bước $P^k$ ở `3-05` chỉ có công thức. |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự ví dụ → định nghĩa đã đúng và hết số lặp, còn chỗ chuyển `3-06` → `3-07` chưa nói vector $\mathbf 1$ làm dòng (2) hỏng, và `3-05` thiếu trực giác trước định lý. |
| Trực quan hóa | 7,5 | Giữa 7 và 8: hình `3-02` mang ý cạnh → ô nhưng storyboard chưa mô tả hình, còn chuỗi Neumann, xe ở Mát mãi và phép co vẫn chỉ bằng chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: `3-03`, `3-04` nối đủ số với số hạng, còn $P_\pi^k$ (`3-05`), nhãn hai vector (`3-03`) và $(-6;-10)$ (`3-07`) chưa có nghĩa hay đường tính trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: dạng ma trận có dòng chứng minh, nghiệm duy nhất có ý tưởng chứng minh và phản ví dụ, nhưng phần chuỗi Neumann chưa có trực giác hay ý tưởng chứng minh. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa 8 và 9: mỗi hàm con của listing có tính chất làm nền ở mạch 3, chỉ còn điều kiện $\gamma<1$ (cái làm `GIẢI-TUYẾN-TÍNH` luôn chạy được) chưa hiện trên trang định lý. |
