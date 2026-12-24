# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Thứ tự giữa các chính sách và giá trị tối ưu", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `81b77c9`; 8 trang (L03-5-00, L03-5-01, L03-5-06, L03-5-02, L03-5-03, L03-5-04, L03-5-05, L03-4-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach5-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,64).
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
# Nhận xét storyboard mạch 5 "Thứ tự giữa các chính sách và giá trị tối ưu" (Bài 03, bản sau chỉnh sửa)

## Kể lại như sinh viên

*Chỉ dựa trên mục "Mặt trang" và hình dự kiến (`gamma0-values.svg`, nay đã được mô tả) của L03-5-00 … L03-5-06.*

### 1. Ý đồ của phần này

Mạch trước giải được hệ cho từng chính sách. Bảng ở L03-5-01 cho bốn chính sách tất định, mỗi chính sách có hai số (Mát, Nóng). Mạch này hỏi chính sách nào tốt nhất. Ở $\gamma=\tfrac12$, $\pi_1$ lớn nhất ở cả hai cột. Ở $\gamma=0$, luôn nhanh hơn luôn chậm ở Mát nhưng thua ở Nóng. Vì vậy phép so "ở mọi trạng thái" chỉ là thứ tự bộ phận. Từ đó mạch định nghĩa $v_*$ là cận trên lấy riêng ở từng trạng thái, và định nghĩa chính sách tối ưu là chính sách đạt $v_*$ ở mọi trạng thái. Mạch dừng ở câu "vô số chính sách, không liệt kê hết".

- Vì sao cần: tiêu đề L03-5-01 nêu bài toán. Hai cột giá trị in đậm cho thấy phải so hai số cùng lúc. Kể lại được.
- Vì sao chuyển sang $\gamma=0$: câu "thử $\gamma=0$" chỉ cho thấy tác giả muốn tìm một trường hợp khác. Còn vì sao chọn đúng $\gamma=0$ (ở đó giá trị chỉ là thưởng một bước, không cần giải hệ) thì **không rút ra được từ trang chiếu (L03-5-02)**.
- Lối ra: "Vô số chính sách, không liệt kê hết" (L03-5-06) kể lại được. Hệ quả của nó thì **không rút ra được (L03-5-01, L03-5-06)**: ở $\gamma=\tfrac12$, $\pi_1$ mới chỉ lớn nhất *trong bốn* chính sách, chưa biết có tối ưu không. Dòng "$\pi_1$ lớn nhất ở cả hai trạng thái" có thể bị đọc thành "$\pi_1$ tối ưu".

### 2. Các phương pháp

**So sánh theo từng trạng thái (L03-5-03).**
- Ý tưởng: $\pi$ tốt hơn hoặc bằng $\pi'$ khi không thua ở trạng thái nào.
- Cách làm: đặt hai vector giá trị cạnh nhau và so từng ô. Nếu không thua ô nào thì "tốt hơn hoặc bằng". Nếu mỗi bên thắng một ô thì không so sánh được.
- Vì sao giải được bài toán: chính sách "tốt nhất" phải tốt ở mọi nơi xuất phát.
- Khác trước: mạch 4 cho một vector, ở đây phải so hai vector.
- Vì sao không so bằng tổng hay so ở trạng thái xuất phát: **không rút ra được (L03-5-03)**. Hai cách này chỉ xuất hiện làm phương án nhiễu ở L03-5-06, và "Lời giải: (C)." không nêu lý do.

**Liệt kê rồi giải hệ (L03-5-01).**
- Ý tưởng: giải một hệ cho mỗi chính sách tất định, rồi đọc bảng.
- Câu nối "Kết quả giải hệ cho bốn chính sách:" nối với mạch 4. Kể lại được.
- Giới hạn "vô số chính sách" chỉ lộ ra ở L03-5-06. Kể lại được, nhưng muộn.

**Giá trị tối ưu (L03-5-04).**
- Ý tưởng: ở mỗi trạng thái, lấy cận trên của giá trị trên mọi chính sách, kể cả ngẫu nhiên. Mỗi trạng thái lấy riêng.
- Cách làm ở $\gamma=0$:
  - giá trị của mọi chính sách là trung bình có trọng số của các phần thưởng một bước;
  - trung bình không vượt quá phần thưởng lớn nhất;
  - nên cận trên ở Mát là 2, ở Nóng là 1.
- Khác trước: không cần liệt kê chính sách, chỉ cần một bất đẳng thức đúng cho mọi chính sách.
- Từ "$\le(2;1)$" sang "$=(2;1)$" cần một chính sách đạt đúng cận. $\pi_1$ đạt $(2;1)$ ở L03-5-02, nhưng L03-5-04 không nói. Sinh viên phải tự ghép hai trang. **Không rút ra được trên chính trang L03-5-04.**
- Vì sao viết $\sup$ ("cận trên") mà không viết "lớn nhất": **không rút ra được (L03-5-04)**.

**Chính sách tối ưu (L03-5-05).**
- Định nghĩa: đạt $v_*$ ở mọi trạng thái. Ở $\gamma=0$, $\pi_1$ tối ưu. Kể lại được.
- Nối với thứ tự ở L03-5-03 (chính sách tối ưu là chính sách không thua chính sách nào): phải tự suy ra, **không có trên trang (L03-5-05)**.
- Dòng "Lưu ý:" (cực đại ở hai trạng thái có thể đạt bởi hai chính sách khác nhau) không có ví dụ trên trang. Thật ra hình ở L03-5-02 có sẵn ví dụ: luôn nhanh cao nhất ở Mát, luôn chậm cao nhất ở Nóng. Nhưng L03-5-05 không trỏ tới hình đó. **Không rút ra được (L03-5-05).**

### 3. Các công thức

- **Bảng L03-5-01.** Mỗi hàng là một chính sách: hai cột hành động và hai cột giá trị; số lớn nhất mỗi cột in đậm. Kể lại được.
- **Ba dòng $v_\pi=(r(\mathrm M,\cdot);r(\mathrm N,\cdot))$ (L03-5-02).** Mỗi thành phần là thưởng một bước của hành động được chọn, và mỗi số khớp một cột của hình. Vì sao ở $\gamma=0$ giá trị bằng thưởng một bước thì phải nhớ lại từ mạch 2, **trang này không nói (L03-5-02)**.
- **$v_\pi(s)\ge v_{\pi'}(s)$ ở mọi trạng thái (L03-5-03).** Hai vế là giá trị xuất phát từ $s$. Chữ "mọi" là chỗ sinh ra thứ tự bộ phận. Kể lại được.
- **$v_*(s)=\sup_\pi v_\pi(s)$ (L03-5-04).**
  - $\Pi$ là mọi chính sách, kể cả ngẫu nhiên.
  - Nhãn (1) "cận trên, lấy riêng ở từng trạng thái".
  - Kết quả là một vector chặn trên mọi $v_\pi$.
  - Kể lại được. "Cận trên" chưa đúng thuật ngữ: phải là "cận trên đúng".
- **$q_*(s,a)$ (L03-5-04).** Nhãn (2) "hành động đầu ấn định" cho biết nghĩa. Nhưng không có con số nào trên ví dụ, và không trang nào của mạch dùng $q_*$. **Không có dòng thay số (L03-5-04).**
- **$v_\pi(s)=\sum_a\pi(a\mid s)\,r(s,a)\le\max_a r(s,a)$ (L03-5-04).**
  - $\pi(a\mid s)$ là trọng số chọn hành động.
  - $r(s,a)$ là thưởng một bước.
  - $\max$ là thưởng tốt nhất.
  - Kể lại được, trừ bước "có chính sách đạt cận" đã nêu ở mục 2.
- **$v_{\pi_*}=v_*$ (L03-5-05).** Kể lại được.
- **$v_*\ge(3;2)$ ở L03-5-06.** Rút ra được từ nhãn (1): lấy số lớn hơn ở từng ô.

**Cần sửa trước hết** (theo thứ tự ưu tiên):
1. Vẽ được "cận trên lấy riêng ở từng trạng thái" và dòng "Lưu ý:" (L03-5-05).
2. Thêm bước "$\pi_1$ đạt cận" (L03-5-04).
3. Nêu lý do chọn $\gamma=0$ (L03-5-02).
4. Cho "Lời giải:" một lý do (L03-5-06).
5. Nói rõ $\pi_1$ chỉ lớn nhất *trong bốn* chính sách (L03-5-01).
6. Cho $q_*$ một con số trên ví dụ (L03-5-04).

---

## Các đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| Đưa giới hạn ra khỏi mạch lên mặt trang | **Đã làm** (L03-5-06, câu nối ra) | Tốt, nhưng câu quá gọn. Chưa nói hệ quả: ở $\gamma=\tfrac12$ chưa biết $\pi_1$ có tối ưu không. |
| Đường tính cho $v_*=(2;1)$ | **Đã làm** (bất đẳng thức hiển thị ở L03-5-04) | Tốt: phủ cả chính sách ngẫu nhiên. Còn thiếu vế "$\pi_1$ đạt cận". |
| $q_*$ phải có nghĩa trên trang | **Làm một phần** (nhãn (2)) | Có nghĩa bằng lời, chưa có số. |
| Lý do đổi sang $\gamma=0$ | **Làm một phần** ("Mọi cặp trên so sánh được; thử $\gamma=0$.") | Có lý do tìm trường hợp khác, chưa có lý do chọn $\gamma=0$. |
| Trực giác cho $\sup$ riêng từng trạng thái; hình "mặt phẳng giá trị" | **In đậm số lớn nhất mỗi cột đã làm; hình chưa làm** | Chữ in đậm báo trước được ý này, nhưng không có hình nào cho $v_*$ hay chính sách tối ưu. |
| L03-5-01: số đếm vượt trần; bỏ dòng tính $\pi_2$ | **Đã làm** (28) | Tốt. Còn một mâu thuẫn trong storyboard: "Số đếm" ghi "Câu nối bỏ", trong khi "Mặt trang" vẫn có câu nối. |
| L03-5-01: gộp đầu cột thành nhóm "hành động / giá trị" | Chưa làm | Tinh chỉnh, không bắt buộc. |
| L03-5-02: viết lại "$\pi_{\mathrm{nh}}$ lớn hơn $\pi_{\mathrm{ch}}$ ở Mát, nhỏ hơn ở Nóng" | **Đã làm** | Tốt. |
| L03-5-02: mô tả hình (gãy trục, mẫu tô, mũi tên ngược chiều) | **Đã làm đủ** | Tốt; hai mũi tên ngược chiều mang được ý chính. |
| L03-5-03: vượt trần ký hiệu nội dòng; "như ở trang trước"; "trên vector giá trị" | **Đã làm** (4 ký hiệu; gọi tên cặp; sửa độ chính xác) | Tốt. |
| L03-5-04: nhãn (1) "cận trên đúng" | **Làm một phần** ("cận trên") | Thiếu chữ "đúng"; sai thuật ngữ đã định nghĩa. |
| L03-5-05: vế "$\iff\pi_*\ge\pi$ với mọi $\pi$" | Chưa làm | Còn chỗ phải đoán (xem trên). |
| L03-5-05: dòng vận dụng; dời dòng vận dụng ra khỏi L03-5-04 | **Đã làm** | Tốt: vận dụng không còn đứng trước định nghĩa. |
| L03-5-05: sửa dòng "Lưu ý:" | Chưa làm | Vẫn không có ví dụ, và dùng "cực đại" trong khi định nghĩa dùng $\sup$. |
| L03-5-06: dữ kiện lên công thức hiển thị | **Đã làm** | Tốt. |
| L03-5-06: "Lời giải:" có lý do | Chưa làm | Vẫn chỉ "(C)." |
| Mức bài: bài tổng hợp 03.14 về cuối mạch 6 | **Đã làm** (L03-6-12, L03-6-13) | Đúng luật. |
| Mức bài: ý tưởng và một bước tính tay sát listing | **Đã làm** (L03-4-01) | Đúng. |
| Câu hỏi cho tác giả về vai trò mạch 5 | Đã trả lời qua bảng ánh xạ chung (bước 9 = mạch 5 + mạch 6) | Nhất quán. |

Kết luận: phần mật độ và độ chính xác được sửa gần hết. Phần trực quan (hình cho $v_*$ và chính sách tối ưu) và các "lý do" (vì sao $\gamma=0$, vì sao (C)) mới sửa một nửa.

---

## Kiểm trình tự NT-RL-14 cho cả bài

| Bước | Trang | Nhận xét |
|---|---|---|
| 1 bài toán | L03-1-05 | Đạt theo bảng ánh xạ: bảng cách tính của Bài 02, ô chọn đều để "?", tức giới hạn "chính sách tổng quát chưa tính tay được". Mặt trang L03-1-05 không có trong tệp được gửi, nên chưa kiểm câu chữ. |
| 2 ví dụ chung | L03-1-06 | Đạt: xe đua, năm chính sách. |
| 3 ứng dụng có nguồn | L03-1-08 | Đạt: tồn kho (Szepesvári 2010), backgammon và AlphaZero (Bertsekas 2020). Trang đứng sau "Vấn đề trung tâm", vẫn trong khung mở đầu. |
| 4 tính chất | mạch 2, 3 | Đạt. |
| 5 ý tưởng và một bước tính tay | L03-4-01 | Đạt (đã sửa so với lần trước). |
| 6 listing và chạy tay | L03-4-02, 03 → L03-4-04 … 06 | Đạt: hàm con có tên, chạy tay hiện dần ngay sau listing. |
| 7 cài đặt | L03-4-07 | Đạt. |
| 8 đánh giá | L03-4-08 "Hội tụ: …" | Đạt (quyết định đã chốt). |
| 9 cải tiến | mạch 5 (khái niệm), mạch 6 (`cai-tien`) | Đạt về bố cục. Chỗ nối với giới hạn của bước 8 ("một chính sách mỗi lần") chỉ ngầm qua câu "Kết quả giải hệ cho bốn chính sách". Trừ nhẹ "Mạch dẫn dắt" (xem L03-5-01). |
| 10 câu hỏi, bài tập | "Câu hỏi:" ở mọi mạch; L03-4-10, L03-6-11; bài tổng hợp L03-6-12, 13 | Đạt. Nhỏ: dòng "Trùng trang chiếu" ghi `#/6/13`, `#/6/14` cho L03-6-12, L03-6-13, có vẻ lệch một so với mã trang. Nên kiểm lại. |

**Trình tự trong mạch 5** (vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra):
- vấn đề: L03-5-01;
- trực giác và ví dụ có số: L03-5-02;
- phát biểu: L03-5-03, 04, 05, mỗi trang có dòng vận dụng ở $\gamma=0$;
- kiểm tra: L03-5-06.

Còn một chỗ lệch: công thức trung tâm $v_*$ không có trực giác *trước* phát biểu. Dòng "Trực quan." ở L03-5-04 đứng sau định nghĩa, và hình ở L03-5-02 không đánh dấu "cột cao nhất mỗi nhóm", dù phần "Từ ví dụ sang công thức" của storyboard nói đó là cầu nối. Đây là điểm trừ "Mạch dẫn dắt".

**Ranh giới với Bài 02:** đạt. Mạch 5 không định nghĩa lại MDP, lợi tức, $v_\pi$, $q_\pi$. "Mọi chính sách trên trạng thái" là nhắc lại.

**Giả thiết:** không trang nào khẳng định chính sách tối ưu tồn tại. Dòng "Lưu ý:" còn nhắc rằng định nghĩa chưa bảo đảm điều đó, đúng chốt "chỉ dẫn nguồn". Việc $\sup$ hữu hạn nhờ $\gamma<1$ dựa vào "giả thiết chung" ở L03-1-02 và không được nhắc ở L03-5-04. Chấp nhận được, vì trang đã ở sát trần.

---

## Góp ý theo trang

### L03-5-01 Bài toán
- **Mâu thuẫn trong storyboard:** "Số đếm" ghi "Câu nối bỏ: tiêu đề nêu bài toán", nhưng "Mặt trang" vẫn có câu nối. Nên giữ câu nối, vì nó là chỗ nối duy nhất với mạch 4, và sửa dòng "Số đếm".
- Đề xuất câu nối mới ≤ 8 chữ: **"Giải bốn hệ; giá trị gồm hai số:"**. Câu này nói cùng lúc rằng bảng là kết quả của giải hệ (giới hạn của bước 8: mỗi lần một hệ) và rằng giá trị là một vector, đúng câu mở §5 của ghi chú.
- Dòng hiện dần đổi thành **"Trong bốn chính sách, $\pi_1$ lớn nhất ở cả hai trạng thái."** (+4 âm tiết, khoảng 32 ≤ 40). Chữ "trong bốn" chặn cách hiểu "$\pi_1$ tối ưu" và chuẩn bị lối ra ở L03-5-06.

### L03-5-02 Ví dụ $\gamma=0$
- Thêm dòng chú giải dưới công thức: **"$\gamma=0$: chỉ còn thưởng một bước."** Đây là đúng dòng "Trực quan." của L03-2-04, nên sinh viên nhận ra ngay. Trang lên khoảng 24 ≤ 30, có 4 ký hiệu nội dòng, đúng trần. Như vậy câu "thử $\gamma=0$" có lý do: ở $\gamma=0$ đọc được giá trị ngay, không cần giải hệ.
- Thêm dòng thứ tư $v_{\pi_2}=(r(\mathrm M,\mathrm{ch});r(\mathrm N,\mathrm{nh}))=(1;-10)$ vào khối `aligned`. Không tốn âm tiết, và đủ bốn điểm cho hình đề xuất ở L03-5-05.
- Hình `gamma0-values.svg`:
  - thêm một fragment cuối: vạch ngang đứt trên mỗi nhóm, đặt ở chiều cao cột cao nhất (Mát: 2, Nóng: 1), nhãn "cao nhất" (3 âm tiết, không tính). Vạch này là trực giác cho nhãn (1) ở L03-5-04, đặt *trước* định nghĩa, nên sửa luôn chỗ lệch trình tự nêu trên;
  - nhãn cột ghi kèm ký hiệu, ví dụ "luôn chậm $\pi_{\mathrm{ch}}$", để nối chữ trên hình với ký hiệu trong dòng tính và dòng kết luận.

### L03-5-03 Định nghĩa thứ tự
- Trang đúng và gọn. Tùy chọn để vẽ được "thứ tự bộ phận": dùng hình mới **"mặt phẳng giá trị, $\gamma=0$"** (mô tả ở L03-5-05) với hai fragment:
  - tô góc phần tư trên–phải của luôn chậm: $\pi_1$ nằm trong, luôn nhanh nằm ngoài;
  - tô góc phần tư trên–phải của luôn nhanh: luôn chậm nằm ngoài;
  - nhãn nối hai điểm: "không so sánh được" (5 âm tiết, không tính).
- Khi đó bỏ dòng chữ thứ ba. Trang còn khoảng 25 ≤ 30 (trang có hình).
- Với hình này, "$\pi\ge\pi'$" đọc thành "điểm $\pi$ nằm trong góc trên–phải của điểm $\pi'$".

### L03-5-04 Hàm giá trị tối ưu
- Nhãn (1) đổi "cận trên" thành **"cận trên đúng"** (+1 âm tiết). Ghi chú dùng thuật ngữ này, và "cận trên" không có chữ "đúng" là một khái niệm khác.
- Dòng cuối đổi "nên ở xe đua $v_*=(2;1)$." thành **"$\pi_1$ đạt cận này: $v_*=(2;1)$."** Số âm tiết như cũ, ký hiệu nội dòng lên 4. Như vậy đường tính đủ hai vế: cận trên (bất đẳng thức) và có chính sách đạt cận.
- Cho $q_*$ một con số mà không tốn âm tiết: trong bất đẳng thức hiển thị thứ hai, gắn nhãn dưới thừa số phần thưởng, $\underbrace{\tA{r(s,a)}}_{=\,\tD{q_*}(s,a)}$. Ở $\gamma=0$, mọi chính sách cho cùng $q_\pi(s,a)=r(s,a)$, nên $q_*=r$, ví dụ $q_*(\mathrm N,\mathrm{nh})=-10$. Nhãn này cũng gieo trước ý "giá trị bằng cực đại của $q_*$" ở mạch 6.
- Ước lượng sau sửa: khoảng 39 ≤ 40; 2 công thức hiển thị; 4 ký hiệu nội dòng.

### L03-5-05 Chính sách tối ưu (chỗ cần sửa nhiều nhất)
- **Thêm hình "mặt phẳng giá trị, $\gamma=0$"** (tệp mới, rộng ≥ 900 px). Đây là hình còn thiếu cho $v_*$ và cho dòng "Lưu ý:".
  - Trục ngang $v(\mathrm M)$ từ 0 đến 2,5. Trục đứng $v(\mathrm N)$ từ $-10$ đến 1,5, gãy trục giữa $-9$ và $0$.
  - Bốn điểm màu chính sách `#7B5EA7`, mỗi điểm một hình dạng, nhãn kèm ký hiệu: luôn chậm $(1;1)$, luôn nhanh $(2;-10)$, $\pi_2$ $(1;-10)$, $\pi_1$ $(2;1)$.
  - Một hình chữ nhật tô nhạt $[1;2]\times[-10;1]$, nhãn "chính sách ngẫu nhiên" (4 âm tiết). Ở $\gamma=0$, đó đúng là tập giá trị của mọi chính sách trong $\Pi$. Hình chữ nhật cho thấy $\Pi$ vô số, tức lối ra ở L03-5-06.
  - Fragment 1: vạch dọc đứt tại $v(\mathrm M)=2$, đi qua luôn nhanh, nhãn "cao nhất ở Mát". Vạch ngang đứt tại $v(\mathrm N)=1$, đi qua luôn chậm, nhãn "cao nhất ở Nóng". Hai vạch gặp nhau ở một ngôi sao rỗng màu giá trị `#00796B`, nhãn "$v_*$". Fragment này là dòng "Lưu ý:" vẽ thành hình: hai cực đại do hai chính sách khác nhau đạt.
  - Fragment 2: $\pi_1$ trùng ngôi sao. Tô góc dưới–trái của ngôi sao, vùng này chứa mọi điểm. Nhãn "$\pi_1$ tối ưu". Fragment này vẽ luôn vế "$\pi_*\ge\pi$ với mọi $\pi$" còn thiếu.
- Mặt trang sau sửa, trần 30:
  - định nghĩa giữ nguyên (khoảng 14 âm tiết);
  - "Với $\gamma=0$, $\pi_1$ tối ưu." (5);
  - dòng "Lưu ý:" rút thành **"Lưu ý: phải chạm cả hai vạch cùng lúc."** (9).
  - Tổng khoảng 28; 4 ký hiệu nội dòng.
- Dòng "Lý do" của trang còn ghi "dòng 'Lưu ý:' … giới hạn mở mạch 6", trong khi ý giới hạn đã dời sang L03-5-06. Cần sửa cho khớp.

### L03-5-06 Câu hỏi
- "Lời giải:" thêm lý do: **"(C); mỗi bên hơn một trạng thái."** (+5). Bù lại, rút phương án A thành "$\pi$, vì hơn ở trạng thái đầu" (−1). Tổng khoảng 39 ≤ 40.
- Câu hỏi tốt: kiểm cả thứ tự bộ phận và $\sup$ lấy riêng ở từng ô, với số mới.
- Dòng "Lý do" còn nói nhãn của `gamma0-values.svg` "đã kết luận 'không so sánh được'". Mô tả hình mới không còn nhãn đó (thay bằng mũi tên "hơn"). Cần sửa cho khớp.

---

## Tóm tắt điểm trừ theo tiêu chí

- **Ý đồ của mạch:**
  - lý do chọn $\gamma=0$ không có trên trang (L03-5-02);
  - "$\pi_1$ lớn nhất" chưa giới hạn "trong bốn", nên hệ quả của lối ra không kể lại được (L03-5-01, L03-5-06).
- **Hiểu trực quan thuật toán** (ở đây là các phép so sánh, $\sup$, chính sách tối ưu):
  - bước "có chính sách đạt cận" bị bỏ qua (L03-5-04);
  - lý do so theo từng trạng thái thay cho so bằng tổng không có trên trang (L03-5-03, L03-5-06).
- **Mạch dẫn dắt:**
  - $v_*$ không có trực giác trước phát biểu (L03-5-02 → L03-5-04);
  - "Số đếm" và "Mặt trang" của L03-5-01 mâu thuẫn về câu nối;
  - chỗ nối với giới hạn của bước 8 chỉ ngầm (L03-5-01).
- **Trực quan hóa:** chỉ có một hình. $v_*$, dòng "Lưu ý:" và chính sách tối ưu đều viết bằng chữ (L03-5-04, L03-5-05).
- **Liên kết ví dụ–toán:**
  - $q_*$ có nghĩa nhưng không có số (L03-5-04);
  - "$v=r$ ở $\gamma=0$" không nói trên trang (L03-5-02).
- **Cân bằng trực giác–chứng minh:** dòng "Lưu ý:" (Nhận xét 03.15) không có ví dụ, dù ví dụ có sẵn trên hình (L03-5-05).
- **Từ lý thuyết đến thuật toán:**
  - dòng $\gamma=0$ ("trung bình ≤ cực đại") là mầm của ý ở mạch 6, nhưng trang không gắn nó với lối ra;
  - lối ra chưa nói chính xác: chưa biết $v_*$ ở $\gamma=\tfrac12$ (L03-5-06).
- **Thuật ngữ (không chấm riêng):** "cận trên" thay cho "cận trên đúng" (L03-5-04); "cực đại" ở dòng "Lưu ý:" trong khi định nghĩa dùng $\sup$ (L03-5-05).

## Câu hỏi cho tác giả

1. L03-5-04 đặt cùng lúc hai ký hiệu mới $v_*$ và $q_*$ (một Định nghĩa 03.14). Theo luật "≤ 1 phần tử mới", cặp này có được tính là một phần tử, như một mệnh đề có nhiều câu (a), (b), không? Nếu không, $q_*$ phải dời sang trang mạch 6 dùng nó. Câu hỏi này chỉ để làm rõ, không tính điểm.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy việc cần làm và lối ra "vô số chính sách" ngay trên trang, nhưng vì sao chọn $\gamma=0$ và vì sao $\pi_1$ mới chỉ lớn nhất "trong bốn" phải dựa vào kiến thức ngoài trang (L03-5-01, L03-5-02). |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được cách so từng trạng thái và cách chặn $v_*$ ở $\gamma=0$, nhưng bước "$\pi_1$ đạt cận" và lý do không so bằng tổng chưa có trên trang (L03-5-04, L03-5-06). |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước và vận dụng đã về đúng chỗ; còn $v_*$ thiếu trực giác trước định nghĩa và câu nối ở L03-5-01 mâu thuẫn. |
| Trực quan hóa | 8 | Mốc 8: hình cột có gãy trục và mũi tên ngược chiều mang được ý "không so sánh được", nhưng $v_*$ và chính sách tối ưu còn chỉ viết bằng chữ (L03-5-04, L03-5-05). |
| Liên kết ví dụ–toán | 8,5 | Giữa 8 và 9: $v_*$ có đường tính đủ số hạng, nhưng $q_*$ chưa có số trên ví dụ và "$v=r$ ở $\gamma=0$" chưa nói (L03-5-02, L03-5-04). |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: thứ tự bộ phận có phản ví dụ, $v_*$ có bất đẳng thức; Nhận xét 03.15 ở dòng "Lưu ý:" chưa có trực giác trên ví dụ (L03-5-05). |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: thấy bảng là kết quả giải hệ và giới hạn "không liệt kê hết" dẫn sang mạch 6, nhưng chưa nói ở $\gamma=\tfrac12$ còn chưa biết $v_*$ (L03-5-01, L03-5-06). |
