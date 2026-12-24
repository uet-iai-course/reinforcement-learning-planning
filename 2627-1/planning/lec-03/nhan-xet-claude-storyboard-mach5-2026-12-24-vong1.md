# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Thứ tự giữa các chính sách và giá trị tối ưu", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `8fe9873` cộng thay đổi chưa commit; 9 trang (L03-5-00, L03-5-01, L03-5-06, L03-5-02, L03-5-03, L03-5-04, L03-5-05, L03-4-09, L03-6-01).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,0; Trực quan hóa 7,5; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 5 "Thứ tự giữa các chính sách và giá trị tối ưu", Bài 03: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Báo cáo góp ý storyboard mạch 5: Thứ tự giữa các chính sách và giá trị tối ưu (Bài 03)

## Kể lại như sinh viên

*Chỉ dựa trên mục "Mặt trang" và hình dự kiến. Storyboard mạch chỉ ghi tên tệp `gamma0-values.svg`, không mô tả thành phần hình. Ở đây tạm lấy mô tả "hai nhóm cột Mát/Nóng, mỗi nhóm ba cột" từ dòng TB27 và ghi chú.*

**1. Ý đồ.** Các mạch trước đã tính được giá trị của từng chính sách. Mạch này hỏi chính sách nào tốt nhất. Mạch đi từ bảng bốn chính sách tất định ở $\gamma=\tfrac12$, nơi $\pi_1$ lớn nhất ở cả hai trạng thái. Sau đó đổi sang $\gamma=0$ để có một cặp không so sánh được, rồi định nghĩa phép so sánh "ở mọi trạng thái", giá trị tối ưu $v_*$ và chính sách tối ưu.
- Vì sao việc so sánh khó: ở L03-5-01 bảng cho $\pi_1$ thắng hết, nên bài toán trông như đã giải xong. Cái khó là giá trị là một vector, mỗi trạng thái một số, và chỉ lộ ra ở L03-5-02. Lý do phải đổi $\gamma$ thì **không rút ra được từ trang chiếu (L03-5-02)**.
- Mạch dừng ở đâu, còn thiếu gì: **không rút ra được từ trang chiếu (L03-5-05, L03-5-06)**. Câu "vô số chính sách ngẫu nhiên, liệt kê không phủ được" chỉ nằm ở ghi chú diễn giả.

**2. Các phương pháp.**
- **So sánh theo từng trạng thái (L03-5-03).**
  - Ý tưởng: một chính sách tốt hơn hoặc bằng chính sách kia khi nó không thua ở trạng thái nào.
  - Cách làm: tính giá trị của hai chính sách ở từng trạng thái rồi so từng chỗ. Không thua ở đâu cả thì "tốt hơn hoặc bằng". Mỗi bên thắng một chỗ thì không so sánh được.
  - Vì sao chọn cách so này mà không so bằng tổng hay so ở trạng thái xuất phát: **không rút ra được từ trang chiếu (L03-5-03)**. Hai cách kia lại xuất hiện làm phương án nhiễu ở L03-5-06.
  - Khác trước: thuật toán giải hệ cho một vector của một chính sách; ở đây phải so hai vector.
- **Liệt kê rồi giải hệ (L03-5-01).**
  - Ý tưởng: giải hệ cho từng chính sách tất định rồi đọc bảng.
  - Mặt trang không nói các số của $\pi_1$, $\pi_{\mathrm{nh}}$ lấy từ thuật toán giải hệ. Chữ "kết quả của `ĐÁNH-GIÁ-GIẢI-HỆ`" nằm trong ngoặc của người viết, không rõ có lên trang hay không.
  - Giới hạn của cách này: **không rút ra được từ trang chiếu**.
- **Giá trị tối ưu (L03-5-04).**
  - Ý tưởng: ở mỗi trạng thái, lấy giá trị lớn nhất mà một chính sách bất kỳ đạt được, lấy riêng từng trạng thái.
  - Vì sao dùng $\sup$ mà không dùng $\max$: **không rút ra được (L03-5-04)**.
  - Vì sao ở $\gamma=0$ có $v_*=(2;1)$ khi $\Pi$ gồm cả chính sách ngẫu nhiên: **không rút ra được (L03-5-04)**. Trang chỉ khẳng định, không có đường tính.
- **Chính sách tối ưu (L03-5-05).** Là chính sách đạt $v_*$ ở mọi trạng thái cùng lúc. Dòng "Lưu ý:" nói hai cực đại có thể đạt bởi hai chính sách khác nhau, nhưng trang không có ví dụ nào cho thấy điều đó. Chính sách tối ưu có tồn tại không, và nó liên hệ thế nào với thứ tự ở L03-5-03: **không rút ra được (L03-5-05)**.

**3. Các công thức.**
- $v_{\pi_2}(\mathrm M)=1+\tfrac12v_{\pi_2}(\mathrm M)$ (L03-5-01): số $1$ là phần thưởng khi lái chậm. $\tfrac12 v(\mathrm M)$ là giá trị chiết khấu của trạng thái kế, vẫn là Mát. Kể lại được nhờ mạch 2.
- $v_\pi=(r(\mathrm M,\pi(\mathrm M));r(\mathrm N,\pi(\mathrm N)))$ ở $\gamma=0$ (L03-5-02): mỗi thành phần là phần thưởng một bước của hành động được chọn. Từng số khớp với một cột của hình. Kể lại được.
- $v_\pi(s)\ge v_{\pi'}(s)$ ở mọi trạng thái (L03-5-03): mỗi vế là lợi tức kỳ vọng xuất phát từ $s$. Chữ "mọi" làm phép so chỉ là bộ phận. Kể lại được.
- $v_*(s)=\sup_{\pi\in\Pi}v_\pi(s)$ (L03-5-04): $\Pi$ là mọi chính sách, kể cả ngẫu nhiên. Nhãn (1) gọi $\sup$ là "cực đại lấy riêng ở mỗi trạng thái". Kết quả là một vector chặn trên mọi $v_\pi$. Con số $(2;1)$ không có đường tính.
- $q_*(s,a)=\sup_\pi q_\pi(s,a)$: **không rút ra được (L03-5-04)**. Không có nhãn, không có số, và không được dùng ở trang nào của mạch.
- $v_{\pi_*}(s)=v_*(s)$ với mọi $s$ (L03-5-05): kể lại được. Mặt trang không nói đẳng thức này tương đương với "$\pi_*\ge\pi$ với mọi $\pi$".

**Cần sửa trước hết:**
1. Giới hạn ra khỏi mạch phải lên mặt trang.
2. Phải có đường tính cho $v_*=(2;1)$.
3. $q_*$ phải có nghĩa trên trang, hoặc dời đi.
4. Phải có lý do đổi sang $\gamma=0$.
5. Phải có trực giác cho $\sup$ lấy riêng ở từng trạng thái.

---

## Kiểm trình tự NT-RL-14 cho cả bài (mười bước)

| Bước | Trang | Nhận xét |
|---|---|---|
| 1 bài toán | L03-1-05 | Đạt: bảng cách tính của Bài 02, ô chọn đều để "?", nêu được giới hạn "chính sách tổng quát chưa tính tay được". |
| 2 ví dụ chung | L03-1-06 | Đạt: xe đua, năm chính sách. |
| 3 ứng dụng có nguồn | L03-1-08 | Đạt: tồn kho (Szepesvári 2010), backgammon và AlphaZero (Bertsekas 2020). Trang này đứng sau "Vấn đề trung tâm" L03-1-07, vẫn trong khung mở đầu nên chấp nhận được. |
| 4 tính chất | mạch 2, 3 | Đạt. |
| 5 ý tưởng và một bước tính tay | L03-3-08 | Đạt, nhưng trang này nằm cuối mạch 3, nên trang tiêu đề L03-4-00 chen giữa ý tưởng và listing. Không trừ điểm. |
| 6 listing và chạy tay | L03-4-01, 02 → L03-4-03 … 05 | Đạt: hàm con có tên, chạy tay hiện dần ngay sau listing. |
| 7 cài đặt | L03-4-06 | Đạt. |
| 8 đánh giá | L03-4-07 "Hội tụ: …" | Đạt (quyết định đã chốt). |
| 9 cải tiến | mạch 5, mạch 6 | **Lệch nhẹ.** Phần đầu storyboard mạch ghi "mở vòng cải tiến", nhưng `data-mach="khai-niem"`. Vòng mới phải mở từ giới hạn của bước 8 ("mỗi lần một chính sách; so $k$ chính sách thì giải $k$ hệ"), mà L03-5-01 không nhắc giới hạn đó, cũng không nhắc kết quả $q>v$ của L03-4-05. |
| 10 câu hỏi, bài tập | mỗi mạch có "Câu hỏi:"; L03-4-09, L03-6-11 | **Lệch:** bài tổng hợp 03.14 có lời giải (L03-7-05, 06) nằm ở mạch Tổng kết, không ở cuối mạch nội dung cuối. Sửa: dời nguyên hai trang ra sau L03-6-11, như storyboard chung tự nêu. |

**Ranh giới với Bài 02:** đạt. Mạch 5 không định nghĩa lại MDP, lợi tức, $v_\pi$ hay $q_\pi$. Cụm "mọi chính sách trên trạng thái" ở L03-5-04 là nhắc lại.

**Giả thiết:** mạch không khẳng định chính sách tối ưu tồn tại, đúng chốt "chỉ dẫn nguồn". Còn thiếu nhãn "giả thiết chung" ở L03-5-04, trong khi $\sup$ hữu hạn là nhờ $\gamma<1$.

**Trình tự trong mạch 5** (vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra):
- (a) $v_*$, công thức trung tâm, không có trực giác trước khi phát biểu. Câu nối ở L03-5-04 chỉ đọc lại công thức bằng lời.
- (b) Vận dụng của chính sách tối ưu đứng trước định nghĩa: L03-5-04 đã viết "đạt bởi $\pi_1$", còn L03-5-05 thì không có dòng vận dụng nào.
- (c) Mạch không có trang vận dụng nối tiếp cho thứ tự: L03-5-03 chỉ trỏ ngược "như ở trang trước".

---

## Góp ý theo trang

**L03-5-01 Bài toán**
- Số đếm tự ghi là "≈ 39", nhưng cộng các thành phần đã ghi (11 + 14 + 3 + 3 + 8 + 2) ra **41, vượt trần 40**. Nếu ký hiệu trong bảng cũng tính, trang còn vượt trần 4 ký hiệu nội dòng.
- Sửa:
  - Bỏ dòng tính $\pi_2$. Giá trị $(2;-10)$ đã có ở bảng của Bài 02 (Bài tập 02.7), dòng này không mang ý mới.
  - Đổi câu nối thành **"Nhắc lại:** cần chính sách lớn nhất ở mọi trạng thái." (≈ 13 âm tiết). Câu này nhắc bài toán điều khiển của Bài 02 và nói ngay rằng giá trị cần so ở nhiều trạng thái.
- Bảng:
  - Hai cột "Ở Mát / Ở Nóng" (hành động) dễ lẫn với hai cột giá trị. Gộp đầu cột thành hai nhóm "hành động" và "giá trị $\gamma=\tfrac12$".
  - In đậm số lớn nhất ở mỗi cột giá trị, để báo trước "$\sup$ lấy riêng từng cột".

**L03-5-02 Ví dụ $\gamma=0$**
- Chỗ chuyển đột ngột: trang không nói vì sao đổi $\gamma$. Câu nối nên là: "Ở $\gamma=\tfrac12$, mỗi cặp có một bên không thua ở đâu; ở $\gamma=0$, giá trị là phần thưởng một bước." (≈ 18; trang lên ≈ 27, dưới trần 30.)
- "Luôn nhanh hơn ở Mát, kém ở Nóng" đọc được thành "luôn *nhanh hơn*". Viết lại: "$\pi_{\mathrm{nh}}$ lớn hơn $\pi_{\mathrm{ch}}$ ở Mát, nhỏ hơn ở Nóng."
- Storyboard phải mô tả hình:
  - hai nhóm Mát/Nóng, mỗi nhóm ba cột (luôn chậm, luôn nhanh, $\pi_1$), ghi số trên đầu cột;
  - cột $-10$ cắt bằng dấu gãy trục, để còn thấy rõ cột $1$ và cột $2$;
  - phân biệt các cột bằng mẫu tô kèm nhãn, không chỉ bằng màu;
  - một fragment vẽ mũi tên "hơn" giữa luôn nhanh và luôn chậm ở mỗi nhóm; hai mũi tên ngược chiều nhau cho thấy thứ tự đảo.

**L03-5-03 Định nghĩa thứ tự**
- Có 5 ký hiệu nội dòng ($\pi$, $\pi'$, $(\pi\ge\pi')$, $v_\pi(s)\ge v_{\pi'}(s)$, $\ge$), vượt trần 4. Sửa: đưa định nghĩa thành công thức hiển thị $\pi\ge\pi'\iff v_\pi(s)\ge v_{\pi'}(s)\ \forall s\in\mathcal S$.
- "Như ở trang trước" thay bằng tên cặp: "như luôn nhanh và luôn chậm khi $\gamma=0$".
- Độ chính xác: ghi chú nói $\ge$ là thứ tự bộ phận *trên các vector giá trị*. Trên các chính sách, quan hệ này chỉ phản xạ và bắc cầu, vì hai chính sách khác nhau có thể cùng giá trị. Viết "Trên các vector giá trị, $\ge$ là thứ tự bộ phận (partial order)…".
- Có thể bỏ câu nối để giữ trang ≤ 40. Đo lại.

**L03-5-04 Hàm giá trị tối ưu.** Đây là chỗ cần sửa nhiều nhất.
- Thêm **hình mới "mặt phẳng giá trị, $\gamma=0$"**, đặt trước công thức để làm trực giác:
  - Trục ngang $v(\mathrm M)$ từ 0 đến 2,5; trục đứng $v(\mathrm N)$ từ $-10$ đến 1,5, gãy trục giữa $-9$ và $0$.
  - Fragment 1: hai điểm luôn chậm $(1;1)$ và luôn nhanh $(2;-10)$. Hai đường đứt: đường dọc tại $v(\mathrm M)=2$ (từ luôn nhanh) và đường ngang tại $v(\mathrm N)=1$ (từ luôn chậm). Chúng gặp nhau ở một ngôi sao rỗng $(2;1)$ nhãn "góc trên phải". Fragment này là hình của Nhận xét 03.15: hai cực đại do hai chính sách khác nhau đạt.
  - Fragment 2: thêm $\pi_2$ $(1;-10)$ và $\pi_1$ $(2;1)$. $\pi_1$ rơi đúng vào ngôi sao. Tô vùng góc dưới trái của $\pi_1$, vùng này chứa cả bốn điểm.
  - Nhãn: "luôn chậm", "luôn nhanh", "$\pi_1$", "$\pi_2$", "$v_*$", mỗi nhãn ≤ 5 âm tiết. Điểm tô màu chính sách (`#7B5EA7`), mỗi điểm một hình dạng; ngôi sao tô màu giá trị (`#00796B`).
- Thay dòng "Với $\gamma=0$: $v_*=(2;1)$, đạt bởi $\pi_1$" bằng công thức hiển thị thứ hai $\gamma=0:\ v_\pi(s)=\sum_a\pi(a\mid s)\,r(s,a)\le\max_a r(s,a)$, rồi chữ "nên $v_*=(2;1)$". Như vậy con số có đường tính, phủ cả chính sách ngẫu nhiên, và báo trước ý "trung bình không vượt cực đại" của mạch 6.
- Nhãn (1) đổi thành "cận trên đúng, lấy riêng ở mỗi trạng thái". "Cực đại" sai khi $\sup$ không đạt.
- $q_*$ không có nghĩa trên trang. Chọn một trong hai cách:
  - (a) Dời định nghĩa $q_*$ sang trang mạch 6 dùng nó (Hệ quả 03.18). Ở đó $q_*$ là cột giá trị của bảng chứng nhận. Từ khóa ở L03-5-00 đổi theo.
  - (b) Giữ $q_*$ với nhãn (2) "hành động đầu ấn định là $a$", và rút gọn nhãn (1).
- Ước lượng sau khi sửa: bỏ câu nối, định nghĩa $\Pi$ ≈ 15, nhãn ≈ 11, "nên $v_*$" ≈ 2, tổng ≈ 28. Dưới trần 30 của trang có hình; hai công thức hiển thị.

**L03-5-05 Chính sách tối ưu**
- Viết định nghĩa thành công thức hiển thị $v_{\pi_*}(s)=v_*(s)\ \forall s\iff\pi_*\ge\pi\ \forall\pi\in\Pi$. Vế "$\iff$" nối trang này với thứ tự ở L03-5-03: chính sách tối ưu là chính sách không thua chính sách nào.
- Vận dụng: "Với $\gamma=0$: $\pi_1$ tối ưu."
- Giới hạn ra khỏi mạch, đưa lên mặt trang: "Ngoài bốn chính sách tất định, $\Pi$ còn vô số chính sách ngẫu nhiên: liệt kê và giải hệ không phủ hết." Luật cho phép nêu giới hạn này, miễn không nêu tên mạch sau.
- Dòng "Lưu ý:" có thể bỏ, vì fragment 1 của hình mới đã thể hiện ý đó. Nếu giữ, viết "chỉ từ định nghĩa, chưa suy ra được có $\pi_*$", để sinh viên không hiểu thành "trong MDP hữu hạn có thể không có chính sách tối ưu".
- Ước lượng ≈ 37 âm tiết, 4 ký hiệu nội dòng.

**L03-5-06 Câu hỏi**
- Có 5 ký hiệu nội dòng. Đưa $v_\pi=(3;0),\ v_{\pi'}=(2;2)$ lên một công thức hiển thị.
- "Lời giải: (C)." không nêu lý do. Đổi thành "**Lời giải:** (C); mỗi bên hơn ở một trạng thái." (≈ +8, tổng ≈ 34.)
- Có thể thêm "**Gợi ý:** đặt hai điểm lên mặt phẳng giá trị", để câu hỏi dùng lại hình của L03-5-04.

---

## Tóm tắt điểm trừ theo tiêu chí
- **Ý đồ của mạch:** không nói vì sao so sánh khó (giá trị là vector), không có giới hạn ra khỏi mạch trên mặt trang (L03-5-01, L03-5-05).
- **Hiểu trực quan thuật toán:** thiếu lý do cho phép so theo từng trạng thái và cho $\sup$ thay $\max$; thiếu giới hạn của cách liệt kê và giải hệ (L03-5-01, 03, 04).
- **Mạch dẫn dắt:**
  - đổi $\gamma$ không có lý do (L03-5-02);
  - vận dụng chính sách tối ưu đứng trước định nghĩa (L03-5-04, 05);
  - không có trực giác trước $v_*$;
  - lối ra sang mạch 6 chỉ nằm ở ghi chú diễn giả (L03-5-06);
  - lệch ở mức bài: bước 9 không nối với giới hạn ở L03-4-07, bài tổng hợp nằm ở mạch 7.
- **Trực quan hóa:** chỉ có một hình. Thứ tự, $v_*$ và chính sách tối ưu đều viết bằng chữ. Storyboard không mô tả hình `gamma0-values.svg`.
- **Liên kết ví dụ–toán:** $q_*$ chưa có nghĩa trên trang; $v_*=(2;1)$ không có đường tính (L03-5-04).
- **Cân bằng trực giác–chứng minh:** kết quả $v_*$ ở $\gamma=0$ không có lý do; Nhận xét 03.15 không có ví dụ (L03-5-04, 05).
- **Từ lý thuyết đến thuật toán:** bảng ở L03-5-01 không ghi là kết quả của giải hệ, và không nêu giới hạn của việc liệt kê.
- **Mật độ (không chấm riêng):** L03-5-01 tự cộng ra 41 âm tiết, vượt trần 40; L03-5-03 và L03-5-06 có 5 ký hiệu nội dòng, vượt trần 4.

## Câu hỏi cho tác giả
1. Mạch 5 là phần mở của vòng cải tiến (bước 9) hay là mạch khái niệm của một bài toán thứ hai (điều khiển)?
   - Nếu là bước 9: phần đầu storyboard và `data-mach="khai-niem"` đang không khớp, và L03-5-01 nên mở từ giới hạn ở L03-4-07.
   - Nếu là bài toán thứ hai: NT-RL-14 đòi giới thiệu bài toán đó trong khung mở đầu, với `data-bai-toan="2"`.
   - Câu hỏi này chỉ để làm rõ, không tính điểm.
2. Định nghĩa $q_*$ đặt ở mạch 5 (cạnh $v_*$, theo Định nghĩa 03.14 của ghi chú) hay ở trang mạch 6 dùng nó? Đặt ở mạch 6 thì trang đó có thể chạm trần một phần tử mới.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | giữa 7 và 8: thấy việc phải so sánh, nhưng vì sao khó chỉ lộ ra ở L03-5-02, và giới hạn ra khỏi mạch không có trên mặt trang. |
| Hiểu trực quan thuật toán | 7,5 | giữa 7 và 8: kể được các bước so sánh và lấy $\sup$, nhưng không nói được vì sao so ở từng trạng thái, vì sao dùng $\sup$, và cách liệt kê hỏng ở đâu. |
| Mạch dẫn dắt | 7 | 7: các trang đúng, nhưng chuyển sang $\gamma=0$ đột ngột, vận dụng đứng trước định nghĩa, lối ra nằm ở ghi chú diễn giả, và ở mức bài có hai chỗ lệch NT-RL-14. |
| Trực quan hóa | 7,5 | giữa 7 và 8: hình cột mang được ý "không so sánh được", nhưng $v_*$ và chính sách tối ưu chỉ viết bằng chữ, và hình chưa được mô tả trong storyboard. |
| Liên kết ví dụ–toán | 7,5 | giữa 7 và 8: các dòng $r(s,a)$ ở $\gamma=0$ nối tốt với công thức, nhưng $q_*$ không có nghĩa và $v_*=(2;1)$ không có đường tính. |
| Cân bằng trực giác–chứng minh | 7,5 | giữa 7 và 8: thứ tự bộ phận có phản ví dụ, nhưng $v_*$ ở $\gamma=0$ không có lý do và Nhận xét 03.15 không có ví dụ. |
| Từ lý thuyết đến thuật toán | 7,5 | giữa 7 và 8: bảng là kết quả của giải hệ nhưng mặt trang không nói, và giới hạn "liệt kê không phủ được $\Pi$" là chỗ nối sang mạch 6 lại không có trên mặt trang. |
