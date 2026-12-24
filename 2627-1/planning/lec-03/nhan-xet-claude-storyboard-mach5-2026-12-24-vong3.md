# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Thứ tự giữa các chính sách và giá trị tối ưu", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `81b77c9` cộng thay đổi chưa commit; 9 trang (L03-5-00, L03-5-01, L03-5-06, L03-5-02, L03-5-03, L03-5-04, L03-5-05, L03-4-10, L03-2-04).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach5-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 5 "Thứ tự giữa các chính sách và giá trị tối ưu", Bài 03: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-5-06). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 5 "Thứ tự giữa các chính sách và giá trị tối ưu" (Bài 03, bản sau chỉnh sửa lần 2)

## Kể lại như sinh viên

*Chỉ dựa trên mục "Mặt trang" và hai hình dự kiến (`gamma0-values.svg`, `value-plane-gamma0.svg`) của L03-5-00 … L03-5-06.*

### 1. Ý đồ của phần này

Mạch 4 cho cách tính giá trị của một chính sách: giải một hệ. Mạch này hỏi chính sách nào tốt nhất. Cái khó là giá trị của mỗi chính sách gồm hai số, một ở Mát và một ở Nóng, nên phải nói rõ "tốt hơn" nghĩa là gì. Mạch đi qua các bước sau:
- bảng bốn chính sách ở $\gamma=\tfrac12$: $\pi_1$ lớn nhất trong bốn;
- trường hợp $\gamma=0$: luôn nhanh và luôn chậm mỗi bên hơn ở một trạng thái;
- định nghĩa thứ tự theo từng trạng thái, rồi $v_*$ là cận trên đúng lấy riêng ở từng trạng thái;
- chính sách tối ưu là chính sách đạt $v_*$ ở mọi trạng thái.

Mạch dừng ở câu "vô số chính sách, không liệt kê hết".

- Vì sao cần, và vì sao chuyển sang $\gamma=0$: kể lại được. Lý do chọn $\gamma=0$ nay nằm trên L03-5-02.
- "Mọi cặp trên so sánh được" (L03-5-02): sinh viên phải tự kiểm sáu cặp trên bảng L03-5-01, khi chưa biết "so sánh được" nghĩa là gì. Làm được, vì các hàng của bảng đã xếp giảm dần ở cả hai cột giá trị. Nhưng trang không chỉ ra điều đó, nên còn phải đoán một chút.
- Lối ra: ở L03-5-04, sinh viên vừa chặn được *mọi* chính sách, kể cả vô số chính sách ngẫu nhiên, bằng một bất đẳng thức, mà không liệt kê. Vậy vì sao "vô số chính sách" lại là trở ngại? Chặn ở $\gamma=0$ dùng được chỉ vì không còn bước sau. Ý này **không rút ra được từ trang chiếu (L03-5-04, L03-5-06)**.

### 2. Các phương pháp

**Liệt kê rồi giải hệ (L03-5-01).**
- Ý tưởng: chạy `ĐÁNH-GIÁ-GIẢI-HỆ` cho từng chính sách tất định rồi đọc bảng.
- Hai hàng mới có đường tính. Hai hàng còn lại là $\pi_1$ và luôn nhanh, đã giải ở mạch 4. Kể lại được.
- Giới hạn của cách này hiện ra ở L03-5-06.

**So sánh theo từng trạng thái (L03-5-03).**
- Ý tưởng: $\pi$ tốt hơn hoặc bằng $\pi'$ khi không thua ở trạng thái nào.
- Cách làm: đặt hai vector giá trị cạnh nhau và so từng ô.
  - Không thua ô nào: "tốt hơn hoặc bằng".
  - Mỗi bên thắng một ô: không so sánh được. Hai mũi tên "hơn" ngược chiều ở L03-5-02 vẽ đúng trường hợp này.
- Khác trước: mạch 4 cho một vector; ở đây phải so hai vector.
- Vì sao không so bằng tổng, hay chỉ ở trạng thái xuất phát: **không rút ra được (L03-5-03)**. "Lời giải:" ở L03-5-06 nói vì sao (C) đúng. Nó không nói vì sao tiêu chí của (A) và (B) bị loại: mỗi tiêu chí cho một thứ tự khác.

**Giá trị tối ưu và cách chặn ở $\gamma=0$ (L03-5-04).**
- Ý tưởng: ở mỗi trạng thái, lấy cận trên đúng của giá trị trên mọi chính sách, kể cả ngẫu nhiên.
- Cách làm:
  - giá trị của một chính sách bất kỳ là trung bình có trọng số của các phần thưởng một bước;
  - trung bình không vượt phần thưởng lớn nhất;
  - $\pi_1$ chọn đúng hành động có phần thưởng lớn nhất ở mỗi trạng thái, nên đạt cận;
  - vậy $v_*=(2;1)$.
- Kể lại được cả hai vế, cận trên và có chính sách đạt cận.
- Khác trước: không liệt kê, một bất đẳng thức phủ mọi chính sách.
- Vì sao viết "cận trên đúng" mà không viết "lớn nhất": chỉ đoán được sau khi thấy hình chữ nhật ở L03-5-05. Ngay tại L03-5-04 thì chưa thấy.

**Chính sách tối ưu, đọc trên mặt phẳng giá trị (L03-5-05).**
- Cách đọc hình:
  - mỗi chính sách là một điểm;
  - mọi chính sách lấp một hình chữ nhật;
  - vạch dọc ở giá trị cao nhất tại Mát, vạch ngang ở giá trị cao nhất tại Nóng;
  - hai vạch gặp nhau ở ngôi sao $v_*$;
  - chính sách tối ưu là chính sách nằm đúng ngôi sao, và $\pi_1$ nằm ở đó.
- Kể lại được.
- Fragment 2 tô "góc dưới–trái của ngôi sao". Sinh viên không biết đọc vùng tô này thành "$\pi_1\ge$ mọi chính sách". Lý do: L03-5-03 chưa cho cách đọc hình học của $\ge$ (điểm $\pi'$ nằm ở góc dưới–trái của điểm $\pi$). **Không rút ra được từ trang chiếu (L03-5-05).**
- Nhãn "chính sách ngẫu nhiên" trên hình chữ nhật làm sinh viên tưởng bốn góc, tức bốn chính sách tất định, nằm ngoài tập. Phải đoán.
- Dòng "Lưu ý:": trên hình, vạch dọc qua luôn nhanh, vạch ngang qua luôn chậm, nên đọc được ví dụ "hai chính sách khác nhau". Còn hệ quả (chính sách tối ưu phải nằm ở giao điểm) thì trang không nói.

### 3. Các công thức

- **Bảng L03-5-01.** Mỗi hàng là một chính sách, với hai cột hành động và hai cột giá trị; số lớn nhất mỗi cột in đậm. Kể lại được.
- **$v_{\pi_{\mathrm{ch}}}=\sum_k(\tfrac12)^k\cdot1=(2;2)$.** Mỗi bước được thưởng 1, chiết khấu $(\tfrac12)^k$, tổng là 2.
  - Vì sao cả hai trạng thái cùng là 2 (luôn chậm luôn được 1, ở trạng thái nào cũng vậy): phải nhớ ví dụ.
  - Vế trái là một vector, vế giữa là một số.
  - Dòng này tính bằng chuỗi hình học, trong khi câu nối nói bảng là kết quả của giải hệ.
- **$v_{\pi_2}(\mathrm M)=1+\tfrac12v_{\pi_2}(\mathrm M)=2$.** Đây là một hàng của hệ Bellman. Kể lại được.
- **Khối $v_\pi=(r(\mathrm M,\cdot);r(\mathrm N,\cdot))$ (L03-5-02).** Mỗi thành phần là thưởng một bước của hành động được chọn, có dòng "$\gamma=0$: chỉ còn thưởng một bước". Kể lại được. Dòng lý do này lại đứng *sau* khối tính.
- **$v_\pi(s)\ge v_{\pi'}(s)$ ở mọi trạng thái (L03-5-03).** Kể lại được.
- **$v_*(s)=\sup_\pi v_\pi(s)$, $q_*(s,a)=\sup_\pi q_\pi(s,a)$ (L03-5-04).** Nhãn (1) "cận trên đúng, lấy riêng ở từng trạng thái" và nhãn (2) "hành động đầu ấn định" cho nghĩa từng thành phần. Kể lại được.
- **$v_\pi(s)=\sum_a\pi(a\mid s)\,\underbrace{r(s,a)}_{=q_*(s,a)}\le\max_ar(s,a)$.**
  - $\pi(a\mid s)$ là trọng số chọn hành động, $r$ là thưởng một bước, $\max$ là thưởng tốt nhất. Kể lại được.
  - Vì sao $r(s,a)=q_*(s,a)$: phải tự suy ra rằng ở $\gamma=0$, $q_\pi(s,a)=r(s,a)$ cho mọi $\pi$, nên cận trên đúng cũng bằng $r$. **Không rút ra được trọn vẹn (L03-5-04).**
  - Nhãn "$=q_*$" đặt ngay trong $\sum_a\pi(a\mid s)(\cdot)$ dễ làm sinh viên nhớ thành "$v_\pi=\sum_a\pi\,q_*$" cho mọi $\gamma$. Công thức đúng ở Bài 03 là $v_\pi=\sum_a\pi\,q_\pi$ (L03-2-06).
- **$v_{\pi_*}=v_*$ (L03-5-05).** Kể lại được, có hình.
- **$v_\pi=(3;0)$, $v_{\pi'}=(2;2)$ và $v_*\ge(3;2)$ (L03-5-06).** Rút ra được từ nhãn (1).

**Cần sửa trước hết:**
1. Cho $\ge$ một cách đọc trên hình ở L03-5-03, để vùng tô ở L03-5-05 có nghĩa.
2. Câu ra ở L03-5-06 phải nói chặn ở $\gamma=0$ không dùng được khi $\gamma>0$.
3. Nhãn $q_*$ ở L03-5-04 đổi thành $=q_\pi(s,a)=q_*(s,a)$.
4. Đưa lý do "so theo từng trạng thái" lên trang (L03-5-02), và đặt dòng "$\gamma=0$: chỉ còn thưởng một bước" trước khối tính.
5. L03-5-05: sửa nhãn hình chữ nhật; dòng "Lưu ý:" trỏ vào hai vạch; sắp lại thứ tự fragment.

---

## Các đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| Hình cho $v_*$, chính sách tối ưu và dòng "Lưu ý:" (L03-5-05) | **Đã làm** (`value-plane-gamma0.svg`) | Tốt nhất của vòng này: ngôi sao là giao của hai vạch, đúng nghĩa "sup riêng từng trạng thái". Còn ba chỗ: nhãn "chính sách ngẫu nhiên" chưa chính xác; vùng tô dưới–trái chưa được giải mã ở trang trước; thứ tự fragment chưa khớp thứ tự lập luận. |
| "$\pi_1$ đạt cận này" (L03-5-04) | **Đã làm** | Đúng chữ đề xuất; đường tính đủ hai vế. |
| Lý do chọn $\gamma=0$ (L03-5-02) | **Đã làm** | Đúng dòng của L03-2-04, sinh viên nhận ra ngay. Nhưng dòng này đặt sau khối tính; lý do nên đi trước. |
| "Lời giải:" có lý do (L03-5-06) | **Đã làm** | Tốt; tổng 40, đúng trần. |
| "Trong bốn chính sách" (L03-5-01) | **Đã làm** | Chặn được cách hiểu "$\pi_1$ tối ưu". |
| Cho $q_*$ một con số (L03-5-04) | **Đã làm** (nhãn dưới $r(s,a)$) | Có số; nhưng thiếu khâu $q_\pi$ và gây rủi ro hiểu nhầm (xem trên). |
| "cận trên đúng" (L03-5-04) | **Đã làm** | Đúng thuật ngữ. `storyboard-chung.md`, bảng "Công thức trung tâm", vẫn ghi "(1) cận trên" và "nên $v_*=(2;1)$": cần cập nhật. |
| Mâu thuẫn câu nối ở L03-5-01 | **Đã làm** (câu nối gọi đích danh `ĐÁNH-GIÁ-GIẢI-HỆ`) | Tốt. Không dùng câu "giá trị gồm hai số" đề xuất trước; chấp nhận được vì bảng có hai cột giá trị. |
| Hàng $\pi_2$ trong khối `aligned` (L03-5-02) | **Đã làm** | Đủ bốn điểm cho hình L03-5-05. Hình cột vẫn chỉ ba cột mỗi nhóm (thiếu $\pi_2$); lệch nhẹ, xem góp ý. |
| Vạch "cao nhất" trên hình cột, nhãn kèm ký hiệu (L03-5-02) | **Đã làm** | Sửa được chỗ lệch "trực giác sau phát biểu" của $v_*$. |
| Hình mặt phẳng cho thứ tự ở L03-5-03 (tùy chọn) | Chưa làm | Nay thành cần thiết, vì L03-5-05 dùng "góc dưới–trái" mà chưa trang nào dạy cách đọc này. |
| Vế "$\pi_*\ge\pi$ với mọi $\pi$" (L03-5-05) | **Làm bằng hình** (fragment 2) | Đúng hướng; chỉ đọc được khi L03-5-03 có cách đọc hình học. |
| "Lưu ý:" bỏ chữ "cực đại", trỏ vào hình | Làm một phần | Đã rút gọn, nhưng vẫn "hai cực đại", trong khi định nghĩa dùng "cận trên đúng", và chưa trỏ vào hai vạch. |
| Dòng "Lý do" của L03-5-05 ("giới hạn mở mạch 6") | Chưa sửa | Ý giới hạn đã ở câu ra L03-5-06; dòng "Lưu ý:" nay là ý thứ nhất của Nhận xét 03.15. |
| Dòng "Lý do" của L03-5-06 | **Đã sửa** | Khớp mô tả hình mới. |
| Gộp đầu cột "hành động / giá trị" (L03-5-01) | Chưa làm | Tinh chỉnh, không bắt buộc. |
| Câu hỏi cho tác giả về $v_*$, $q_*$ trên một trang | Chưa thấy trả lời trong storyboard | Hỏi lại ở cuối báo cáo. |

Kết luận: các điểm cần sửa trước hết của vòng trước đều đã làm. Phần còn lại phần lớn là hệ quả của chính phần mới thêm: hình mặt phẳng cần một trang dạy cách đọc, và chặn ở $\gamma=0$ làm câu ra "vô số chính sách" yếu đi.

---

## Kiểm trình tự NT-RL-14 cho cả bài

Kiểm theo bảng ánh xạ trong `storyboard-chung.md`. Mặt trang của các mạch khác không có trong tệp gửi, nên chỉ kiểm vị trí, chưa kiểm câu chữ.

| Bước | Trang | Nhận xét |
|---|---|---|
| 1 bài toán | L03-1-05 | Đạt: bảng cách tính của Bài 02, ô chọn đều để "?", đúng giới hạn "giá trị của một chính sách tổng quát chưa tính tay được". |
| 2 ví dụ chung | L03-1-06 | Đạt: xe đua, năm chính sách, một cách tham số hóa. |
| 3 ứng dụng có nguồn | L03-1-08 | Đạt: tồn kho (Szepesvári 2010), backgammon và AlphaZero (Bertsekas 2020). Trang đứng sau "Vấn đề trung tâm" (L03-1-07), vẫn trong khung mở đầu; không trừ. |
| 4 tính chất | mạch 2, mạch 3 | Đạt. |
| 5 ý tưởng và một bước tính tay | L03-4-01 | Đạt. |
| 6 listing, rồi chạy tay hiện dần | L03-4-02, 03 → L03-4-04 … 06 | Đạt: hàm con có tên, chạy tay ngay sau listing. |
| 7 cài đặt | L03-4-07 | Đạt, không mã trên trang. |
| 8 đánh giá | L03-4-08 "Hội tụ: …" | Đạt (quyết định đã chốt). |
| 9 cải tiến | mạch 5 (khái niệm), mạch 6 (`cai-tien`) | Đạt về bố cục. Giới hạn "một chính sách mỗi lần" của bước 8 nối vào mạch 5 qua câu nối L03-5-01 và câu ra L03-5-06. Chỗ yếu ở câu ra, xem L03-5-06. |
| 10 câu hỏi, bài tập | "Câu hỏi:" ở mọi mạch; L03-4-10, L03-6-11; bài tổng hợp có lời giải L03-6-12, 13 ở cuối mạch 6 | Đạt. Liên kết `#/6/13`, `#/6/14` khớp L03-6-12, 13 nếu deck dùng hash đánh số từ 1 (`#/1` cho bìa gợi ý vậy). Vòng trước nghi lệch một; nhiều khả năng không lệch, chỉ cần xác nhận cấu hình. |

**Trình tự trong mạch 5** (vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra):
- vấn đề: L03-5-01;
- trực giác và ví dụ có số: L03-5-02 (vạch "cao nhất" là trực giác cho $\sup$);
- phát biểu: L03-5-03, 04, 05;
- vận dụng: dòng $\gamma=0$ trên từng trang;
- kiểm tra: L03-5-06.

Trình tự đúng. Còn hai chỗ lệch nhỏ trong trang, tính vào "Mạch dẫn dắt":
- L03-5-02: lý do ("chỉ còn thưởng một bước") đi sau phép tính dùng nó.
- L03-5-05: dòng "Lưu ý:" (hai vạch có thể qua hai chính sách) hiện sau "$\pi_1$ tối ưu". Lập luận cần chiều ngược lại: thấy hai vạch qua hai chính sách khác nhau, rồi mới thấy $\pi_1$ đạt cả hai.

Một chỗ chuyển thiếu lý do: câu ra L03-5-06 (xem dưới).

**Ranh giới với Bài 02:** đạt. Mạch 5 không định nghĩa lại MDP, lợi tức, $v_\pi$, $q_\pi$. "Mọi chính sách trên trạng thái" là nhắc lại.

**Giả thiết:**
- Mạch không khẳng định chính sách tối ưu tồn tại; dòng "Lưu ý:" còn cho thấy định nghĩa chưa bảo đảm điều đó. Đúng chốt "chỉ dẫn nguồn".
- Việc $\sup$ hữu hạn dựa vào $\gamma<1$ trong "giả thiết chung" (L03-1-02) nhưng không được nhắc ở L03-5-04. Có thể thêm, xem góp ý.

---

## Góp ý theo trang

### L03-5-01 Bài toán
- Dòng tính của $\pi_{\mathrm{ch}}$ đang là chuỗi hình học. Dòng này viết "$=(2;2)$" cho một tổng vô hướng, và không khớp câu nối "kết quả của `ĐÁNH-GIÁ-GIẢI-HỆ`". Đề xuất thay bằng phép kiểm một hàng của hệ, cùng kiểu với `KIỂM-PHẦN-DƯ`: $$\tD{v_{\pi_{\mathrm{ch}}}}(\mathrm M)=\tD{v_{\pi_{\mathrm{ch}}}}(\mathrm N)=\tA1+\tB{\tfrac12}\cdot2=2.$$ Dòng này đúng ở cả hai trạng thái, vì giá trị kế bằng 2 dù xe về Mát hay ở lại Nóng. Đây là công thức hiển thị, không tốn âm tiết.
- Tinh chỉnh: thêm một mũi tên dọc nhỏ cạnh hai cột giá trị, nhãn "giảm dần" (3 âm tiết, không tính). Câu "Mọi cặp trên so sánh được" ở L03-5-02 khi đó đọc được ngay trên bảng.

### L03-5-02 Ví dụ $\gamma=0$
- Đổi thứ tự: câu nối, rồi "$\gamma=0$: chỉ còn thưởng một bước.", rồi khối `aligned`. Lý do đi trước phép tính dùng nó.
- Dòng cuối thêm ba chữ: **"$\pi_{\mathrm{nh}}$ lớn hơn $\pi_{\mathrm{ch}}$ ở Mát, nhỏ hơn ở Nóng và theo tổng."** Số đếm lên khoảng 27 ≤ 30.
  - Theo tổng, $-8<2$. Vậy chỉ xét Mát thì luôn nhanh hơn, xét tổng thì luôn chậm hơn: hai cách so cho hai kết quả ngược nhau.
  - Đó là lý do định nghĩa ở L03-5-03 đòi bất đẳng thức ở *mọi* trạng thái (ghi chú §5.2). Phương án (A), (B) ở L03-5-06 khi đó có gốc trên trang.
- Hình `gamma0-values.svg`: thêm cột $\pi_2$ (Mát 1, Nóng $-10$ có gãy trục), cho khớp bốn dòng tính và bốn điểm ở L03-5-05. Ghi "$\gamma=0$" ở góc hình để hình đọc được độc lập.
- Rủi ro khi dựng: khối `aligned` bốn dòng, hình rộng ≥ 900 px và ba dòng chữ có thể tràn chiều cao. Kiểm bằng ảnh chụp. Nếu tràn, cho khối tính và dòng lý do hiện trước, rồi hình hiện sau thay chỗ, bằng fragment chỉ thêm, đặt dưới.

### L03-5-03 Định nghĩa thứ tự (sửa nhiều nhất trong vòng này)
- Dùng giai đoạn đầu của `value-plane-gamma0.svg`: chỉ bốn điểm, chưa có hình chữ nhật và ngôi sao.
  - Fragment A: tô nhạt góc dưới–trái của điểm luôn chậm $(1;1)$, nhãn "$\le\pi_{\mathrm{ch}}$". Điểm $\pi_2$ $(1;-10)$ nằm trong vùng tô. Điểm $\pi_1$ $(2;1)$ nằm ở góc trên–phải. Điểm luôn nhanh $(2;-10)$ nằm ngoài cả hai góc.
  - Fragment B: đoạn nét đứt nối luôn chậm và luôn nhanh, nhãn "không so sánh được" (5 âm tiết, không tính).
- Bỏ dòng chữ thứ ba (11 âm tiết), vì fragment B mang ý đó. Số đếm còn khoảng 25 ≤ 30 (trang có hình); 3 ký hiệu nội dòng.
- Hiệu quả:
  - "$\pi\ge\pi'$" đọc thành "điểm $\pi'$ nằm ở góc dưới–trái của điểm $\pi$";
  - "thứ tự bộ phận" thành "có cặp điểm không nằm trong góc của nhau";
  - fragment 2 ở L03-5-05 ("góc dưới–trái của ngôi sao") có nghĩa ngay.
- Cùng một tệp hình dùng ở hai trang; không thêm trang.

### L03-5-04 Hàm giá trị tối ưu
- Đổi nhãn dưới $r(s,a)$ thành $\underbrace{\tA{r(s,a)}}_{=\,\tD{q_\pi}(s,a)\,=\,\tD{q_*}(s,a)}$. Đây là công thức hiển thị, không tốn âm tiết. Nhãn này làm ba việc:
  - sinh viên nhận ra đây là $v_\pi=\sum_a\pi\,q_\pi$ của L03-2-06 ở $\gamma=0$;
  - thấy $q_\pi(s,a)=r(s,a)$ không chứa $\pi$, nên cận trên đúng của nó vẫn là $r(s,a)$;
  - tránh cách nhớ sai "$v_\pi=\sum_a\pi\,q_*$".
- Tùy chọn, cho yêu cầu "giả thiết như ghi chú": viết dòng định nghĩa thành "**Định nghĩa.** $\Pi$: mọi chính sách trên trạng thái, kể cả ngẫu nhiên; giả thiết chung." Câu này dài hơn 1 âm tiết, lên khoảng 40, đúng trần. "Giả thiết chung" chứa $\gamma<1$, là điều làm $\sup$ hữu hạn (ghi chú, đoạn sau Định nghĩa 03.14).

### L03-5-05 Chính sách tối ưu
- Nhãn hình chữ nhật: "chính sách ngẫu nhiên" → **"mọi chính sách"**. Hình chữ nhật $[1;2]\times[-10;1]$ là ảnh của cả $\Pi$ ở $\gamma=0$, bốn góc là bốn chính sách tất định. Nhãn cũ làm sinh viên tưởng các góc nằm ngoài tập.
- Ghi "$\gamma=0$" ở góc hình.
- Thứ tự hiện:
  - định nghĩa;
  - fragment 1: hai vạch và ngôi sao $v_*$;
  - dòng "Lưu ý:";
  - fragment 2: $\pi_1$ trùng ngôi sao, vùng tô, nhãn "$\pi_1$ tối ưu".
- Dòng "Lưu ý:" viết lại theo hình và bỏ chữ "cực đại": **"Lưu ý: hai vạch có thể qua hai chính sách; $\pi_*$ phải ở giao điểm."**
  - Bỏ dòng "Với $\gamma=0$, $\pi_1$ tối ưu.", vì nhãn "$\pi_1$ tối ưu" trên hình (≤ 5 âm tiết) đã mang đúng ý vận dụng đó.
  - Số đếm: 30 − 5 − 11 + 15 ≈ 29 ≤ 30; ký hiệu nội dòng còn 3.
  - Vế "$\pi_*$ phải ở giao điểm" là hệ quả của Nhận xét 03.15 mà dòng cũ thiếu.
- Sửa dòng "Lý do": dòng "Lưu ý:" là ý "Từng trạng thái" của Nhận xét 03.15; ý "Lớp chính sách" (giới hạn mở mạch 6) nằm ở câu ra L03-5-06.

### L03-5-06 Câu hỏi
- Câu ra "Vô số chính sách, không liệt kê hết." mâu thuẫn ngầm với L03-5-04. Ở đó sinh viên vừa phủ được vô số chính sách bằng một bất đẳng thức, không liệt kê. Câu ra phải nói chỗ cách chặn ấy hỏng. Đề xuất: **"Ngoài $\gamma=0$, chưa chặn được vô số chính sách."**
  - Dài hơn 1 âm tiết. Bù lại, rút phương án A thành "$\pi$: hơn ở trạng thái đầu". Tổng vẫn 40; ký hiệu nội dòng lên 4, đúng trần.
  - Câu này giữ cụm "vô số chính sách" cho câu nối vào L03-6-01, và cho mạch 6 một việc cụ thể: thay "trung bình ≤ cực đại một bước" bằng cực đại có giá trị bước sau.
  - Cập nhật dòng 5 → 6 trong mục "Liên kết giữa các mạch" của `storyboard-chung.md`.

---

## Tóm tắt điểm trừ theo tiêu chí

- **Ý đồ của mạch:** câu ra không giải thích vì sao "vô số chính sách" là trở ngại sau khi L03-5-04 đã chặn được mọi chính sách ở $\gamma=0$ (L03-5-04, L03-5-06).
- **Hiểu trực quan thuật toán** (phép so sánh, $\sup$, chính sách tối ưu):
  - lý do so theo mọi trạng thái, không so bằng tổng, không có trên trang (L03-5-03, L03-5-02);
  - vùng tô "góc dưới–trái" ở L03-5-05 chưa được giải mã.
- **Mạch dẫn dắt:**
  - câu ra L03-5-06 thiếu lý do chuyển sang mạch 6;
  - thứ tự trong trang: lý do sau phép tính (L03-5-02), "Lưu ý:" sau "$\pi_1$ tối ưu" (L03-5-05).
- **Trực quan hóa:**
  - định nghĩa thứ tự (L03-5-03) vẫn chỉ bằng chữ, trong khi hình ở L03-5-05 cần cách đọc hình học của nó;
  - nhãn "chính sách ngẫu nhiên" chưa chính xác;
  - hình cột thiếu $\pi_2$.
- **Liên kết ví dụ–toán:**
  - $q_*=r$ ở $\gamma=0$ có số nhưng thiếu khâu $q_\pi$, và nhãn hiện tại dễ gây nhớ sai (L03-5-04);
  - dòng tính $\pi_{\mathrm{ch}}$ ghép một số với một vector (L03-5-01).
- **Cân bằng trực giác–chứng minh:** mỗi kết quả chính đã có trực giác trên ví dụ và dòng lý do; chỉ còn tinh chỉnh.
- **Từ lý thuyết đến thuật toán:** cách chặn "trung bình ≤ cực đại" (L03-5-04) là mầm của phương trình tối ưu ở mạch 6, nhưng mạch 5 không chỉ ra nó hỏng ở đâu khi $\gamma>0$ (L03-5-06).
- **Nhất quán storyboard (không chấm riêng):**
  - dòng "Lý do" của L03-5-05;
  - bảng "Công thức trung tâm" của `storyboard-chung.md` còn ghi "cận trên" và "nên $v_*=(2;1)$".

## Câu hỏi cho tác giả

1. L03-5-04 đặt cùng lúc $v_*$ và $q_*$, một Định nghĩa 03.14. Có tính chúng là một phần tử mới, theo cách tính "một mệnh đề có nhiều câu (a), (b)" không? Vòng trước đã hỏi, storyboard chưa ghi câu trả lời. Báo cáo này tạm tính theo cách đó và không trừ điểm.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: kể lại được bài toán, vì sao cần và đường đi từ trang chiếu, nhưng lý do của câu ra "vô số chính sách" phải đoán sau khi L03-5-04 đã chặn được mọi chính sách ở $\gamma=0$. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: kể bằng lời được phép so từng trạng thái, cách chặn $v_*$ và cách đọc ngôi sao; còn thiếu lý do không so bằng tổng (L03-5-03), và vùng tô ở L03-5-05 chưa đọc được. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: trình tự vấn đề → trực giác → phát biểu → kiểm tra đã đúng; còn câu ra L03-5-06 thiếu lý do và hai chỗ lệch thứ tự trong trang (L03-5-02, L03-5-05). |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình mặt phẳng mang được $v_*$, chính sách tối ưu và Nhận xét 03.15; định nghĩa thứ tự ở L03-5-03 vẫn chỉ bằng chữ, nên vùng tô ở L03-5-05 phải đọc kèm kiến thức ngoài hình. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi số hạng của $v_*$ có dòng thay số; $q_*=r$ có số nhưng thiếu khâu $q_\pi$ trên trang (L03-5-04). |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: thứ tự bộ phận có phản ví dụ vẽ được, $v_*=(2;1)$ có bất đẳng thức và chính sách đạt cận, Nhận xét 03.15 có hai vạch trên hình; góp ý còn lại là tinh chỉnh. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: thấy bảng là kết quả của `ĐÁNH-GIÁ-GIẢI-HỆ` và giới hạn dẫn sang mạch 6, nhưng chưa thấy vì sao cách chặn ở $\gamma=0$ không đủ khi $\gamma>0$ (L03-5-06). |
