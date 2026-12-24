# Nhận xét của Claude CLI (thay Codex): storyboard mạch 1 "Mở đầu", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `8fe9873` cộng thay đổi chưa commit; 13 trang (L03-1-01, L03-1-02, L03-1-03, L03-1-04, L03-1-05, L03-1-06, L03-1-07, L03-1-08, L03-1-09, L03-2-08, L03-3-08, L03-7-09, L03-2-07).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,0; Trực quan hóa 7,5; Liên kết ví dụ–toán 7,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 03: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo rà soát storyboard Mạch 1 "Mở đầu" (Bài 03, `L03-1-01` … `L03-1-09`)

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến của chín trang.)*

### 1. Ý đồ của phần này

"Ở Bài 02, trên xe đua với $\gamma=\tfrac12$, mỗi giá trị được tính bằng một cách riêng. $\pi_1$ dùng chuỗi hình học, được $3{,}5$ ở Mát. Luôn nhanh dùng cách đếm số bước ở Mát, được $-\tfrac23$. Ô của chọn đều còn dấu "?". Bài này đặt bài toán *đánh giá chính sách*: biết $p$ và $\pi$, tính $v_\pi$ ở mọi trạng thái. Câu hỏi là khi biết hàm động lực thì phương trình nào xác định giá trị đó. Bài toán này cũng có ở quản lý tồn kho và ở backgammon. Mạch đi từ bảng còn ô trống, qua xe đua với năm chính sách và hai ứng dụng, tới câu hỏi trung tâm. Trang Nội dung cho biết phần sau gồm: phương trình Bellman, dạng ma trận, giải hệ, rồi giá trị tối ưu."

Những chỗ tôi không kể được:
- **Vì sao chọn đều không tính được bằng hai cách của Bài 02:** không rút ra được từ trang chiếu (`L03-1-05` chỉ ghi "chưa có"). `L03-1-09` nói về luôn nhanh, mà luôn nhanh đã có giá trị. Tôi không hiểu vì sao từ đó lại suy ra "cần hệ thức đúng cho mọi chính sách".
- **"Chọn đều" là gì khi gặp ở `L03-1-05`:** không rút ra được từ trang chiếu (`L03-1-05`). Sang `L03-1-06`, ô ghi "đều", tôi đoán là mỗi hành động $\tfrac12$.
- **Mỗi ứng dụng đánh giá chính sách nào:** không rút ra được từ trang chiếu (`L03-1-08`). Bảng có hành động nhưng không có quy tắc cố định. Hàng backgammon "nước tới thế cờ tốt nhất" là việc chọn nước, không phải việc tính giá trị của một chính sách cho trước.
- **Nguồn của hai ứng dụng:** không rút ra được từ trang chiếu (`L03-1-08`).

### 2. Phương pháp xuất hiện trong mạch

**(a) Đặc tả bài toán đánh giá chính sách (`L03-1-05`).**
- Kể được: đầu vào là $p$ và $\pi$, đầu ra là $v_\pi$ ở mọi trạng thái.
- Còn phải đoán:
  - $\gamma$ có phải là đầu vào không? Bảng ghi $\gamma=\tfrac12$ nhưng định nghĩa không nhắc tới.
  - Định nghĩa đòi "mọi trạng thái" nhưng bảng chỉ có cột $v(\mathrm M)$.

**(b) Chuỗi hình học của Bài 02.**
- Ý tưởng, các bước, vì sao ra $3{,}5$: không rút ra được từ trang chiếu (`L03-1-05`).
- Chỉ đoán ngược được từ lời giải ở `L03-1-09`: cách này cần phân phối của trạng thái kế không phụ thuộc trạng thái hiện tại.

**(c) Đếm số bước ở Mát của Bài 02.**
- Ý tưởng, các bước, vì sao không dùng được cho chọn đều: không rút ra được từ trang chiếu (`L03-1-05`).

**(d) Nhìn trước một bước (`L03-1-08`).**
- Kể được: ở mỗi trạng thái, so "lãi hôm nay cộng giá trị ngày mai"; ở backgammon, chọn nước dẫn tới thế cờ tốt nhất.
- Khác các cách cũ: dùng giá trị của trạng thái kế thay vì cộng cả quỹ đạo. Tôi đoán được điều này nhờ luận điểm ở bìa.
- Vì sao nó giúp tính giá trị của một chính sách *cố định*: không rút ra được từ trang chiếu (`L03-1-08`).

**(e) Giải hệ Bellman (thuật toán chính).**
- Mạch 1 chỉ nêu tên, ở mục tiêu 3 và ở khối "Giải hệ tuyến tính" của sơ đồ neo. Từ sơ đồ, tôi kể được thứ tự: phương trình → hệ → giải.
- Vì sao lại là một "hệ": không rút ra được từ trang chiếu (`L03-1-04`). Ở mạch mở đầu, điều này chấp nhận được.

### 3. Công thức xuất hiện trong mạch

| Công thức (trang) | Kể lại | Chỗ thiếu |
|---|---|---|
| $G_t=R_{t+1}+\gamma G_{t+1}$ (`L03-1-02`) | Lợi tức từ $t$ bằng thưởng của bước kế cộng $\gamma$ nhân lợi tức từ bước sau. Tôi kể được nhờ nhớ Bài 02. | Trên trang không có nhãn, chỉ có màu, và không có dòng thay số. Nghĩa của từng số hạng không rút ra được từ trang chiếu (`L03-1-02`). |
| $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ (`L03-1-02`) | Kỳ vọng của lợi tức khi xuất phát ở $s$ và hành động theo $\pi$. | $\mathbb E_\pi$ lấy trên những gì (hành động theo $\pi$, phản hồi theo $p$): không rút ra được từ trang chiếu (`L03-1-02`). |
| $\mathbb E[X]=\sum_y\Pr(Y=y)\,\mathbb E[X\mid Y=y]$ (`L03-1-02`) | Nghĩa toán học kể được. | Trong bài này $X$, $Y$ là gì và công thức dùng để làm gì: không rút ra được từ trang chiếu (`L03-1-02`). |
| $v(\mathrm Q)=0$, thứ tự $(\mathrm M;\mathrm N)$ (`L03-1-02`) | — | $\mathrm Q$ là gì: không rút ra được từ trang chiếu tại `L03-1-02`. Phải đến hình ở `L03-1-06` mới rõ. |
| Luận điểm bìa (công thức viết bằng lời) | "Giá trị bằng kỳ vọng của thưởng một bước cộng giá trị chiết khấu của trạng thái kế." | Kỳ vọng theo những gì: để các mạch sau. |
| Số $3{,}5$; $-\tfrac23$ (`L03-1-05`) | Là kết quả nhắc lại từ Bài 02. | Không có đường tính trên trang, sinh viên phải tin. |

**Những chỗ cần sửa trước hết:**
1. Lý do chọn đều chưa tính được (`L03-1-05`, `L03-1-09`).
2. Chính sách cố định trong mỗi ứng dụng, và nguồn của ứng dụng (`L03-1-08`).
3. Nhãn cho các công thức nhắc lại (`L03-1-02`).

---

## Góp ý theo trang

### `L03-1-01` Bìa
- Đạt yêu cầu: luận điểm 22 âm tiết, một câu, không nêu bài sau.
- Không có đề xuất.

### `L03-1-02` Tiên quyết và quy ước

**Thiếu nhãn (Liên kết ví dụ–toán).** Ba đại lượng của $G_t$ chỉ phân biệt bằng màu, trái NT25 (màu luôn kèm nhãn) mà chính storyboard-chung đặt ra.
- Đề xuất viết hiển thị 1 thành $$G_t=\underbrace{R_{t+1}}_{(1)}+\underbrace{\gamma}_{(2)}\,\underbrace{G_{t+1}}_{(3)},\qquad 3{,}5=2+\tfrac12\cdot3$$
- Thêm dòng chú giải: "(1) thưởng bước kế; (2) hệ số chiết khấu; (3) lợi tức từ bước sau", khoảng 12 âm tiết.
- Vế thay số là câu ôn nhanh 1 của ghi chú ($\gamma=\tfrac12$, $R_1=2$, $G_1=3$). Nó báo trước dòng "$3{,}5=2+\tfrac12\cdot3$" của mạch 2.

**Ranh giới với Bài 02.** Trang nhắc $v_\pi$ nhưng không nhắc $q_\pi$, trong khi $q_\pi$ dùng ngay ở `L03-2-04`, và Bài 03 không được định nghĩa lại $q_\pi$.
- Đề xuất đổi hiển thị 2 thành $v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ và $q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$.
- Chuyển kỳ vọng toàn phần thành dòng "Nhắc lại:" ở `L03-2-08`, nơi dùng nó. Đây đúng là cách storyboard đã làm với nghịch đảo $2\times2$ (TB19).

**Ký hiệu chưa có nghĩa tại chỗ.** $\mathrm Q$ chưa được giới thiệu ở trang này.
- Đưa "$v(\mathrm Q)=0$" thành nhãn trên hình `racing-mdp.svg`, ví dụ "Quá nhiệt (Q), v = 0" (≤ 5 âm tiết).
- Đưa thứ tự vector $(\mathrm M;\mathrm N)$ về `L03-3-02`, nơi vector xuất hiện lần đầu.

**Số đếm sau khi sửa:** 3 + 12 + 14 ≈ 29, đạt mức nhắm 30.

**Kiểm giả thiết.** Câu "MDP hữu hạn, chính sách trên trạng thái, $\gamma\in[0,1)$" khớp ghi chú. Phần thưởng bị chặn là hệ quả của tập phần thưởng hữu hạn. Đạt.

### `L03-1-03` Mục tiêu
- Nit: dòng 2 có thể ghi "… nghiệm duy nhất khi $\gamma<1$". Thêm 2, tổng thành 60, vẫn trong trần. Ranh giới giả thiết hiện ngay trên mục tiêu.

### `L03-1-04` Nội dung
- **Trực quan hóa:** sơ đồ neo có bốn khối, danh sách có bảy mạch, sinh viên phải tự ghép.
- Đề xuất ghi số mạch dưới mỗi khối: "1", "2", "3–4", "5–6" (nhãn ngắn, không tính).
- Đề xuất ghi nhãn mũi tên giữa khối 2 và khối 3: "mỗi trạng thái một phương trình" (7 âm tiết, tính vào số đếm, trang còn dư chỗ). Nhãn này lấp được chỗ "vì sao là hệ" ở ý 2(e).

### `L03-1-05` Bài toán
- **Mạch dẫn dắt:** trang dùng $\pi_1$, Mát, luôn nhanh, chọn đều trước khi hình xe đua xuất hiện. Đề xuất mở bảng bằng nhãn "**Nhắc lại** (Bài 02, xe đua, $\gamma=\tfrac12$):" để báo đây là kết quả cũ.
- **Hiểu trực quan, đặc tả bài toán:** định nghĩa thiếu $\gamma$, trong khi ghi chú có cho $p$, $\pi$, $\gamma$. Viết "biết $(p,\pi,\gamma)$" trong một công thức nội dòng.
- Thêm cột $v(\mathrm N)$: $2{,}5$ cho $\pi_1$, $-10$ cho luôn nhanh, "?" cho chọn đều. Số trong ô không tính, mà bảng khớp được với chữ "mọi trạng thái".
- Ghi hàng chọn đều là "chọn đều (½–½)". Đổi ô "chưa có" thành "chưa tính được", đúng cách nói đã được duyệt.
- Văn phong: "mẹo" là khẩu ngữ. Bỏ câu nối (8 âm tiết), vì nhãn "Nhắc lại" và cột "Ở Bài 02" đã mang ý đó.
- Số đếm sau khi sửa ≈ 36, dưới trần 40.

### `L03-1-06` Ví dụ
- **Liên kết ví dụ–toán:** cột ký hiệu $\pi_{\mathrm{ch}},\pi_{\mathrm{nh}},\pi_{\mathrm{deu}}$ không có tên bằng chữ. `L03-1-05` lại chỉ dùng tên bằng chữ, nên sinh viên phải tự ghép. Ghi "$\pi_{\mathrm{nh}}$ luôn nhanh", "$\pi_{\mathrm{ch}}$ luôn chậm", "$\pi_{\mathrm{deu}}$ chọn đều", như bảng của Ví dụ 03.1 trong ghi chú.
- Ô "đều" đổi thành "chậm ½, nhanh ½".
- Bỏ câu nối, vì tiêu đề đã nói điều đó.
- Số đếm ≈ 25, dưới trần 30.
- **Trực quan hóa:** đề xuất thêm lớp hiện dần (fragment chỉ thêm, không ẩn) tô các cạnh luôn nhanh dùng, gồm Mát tự quay về ½, Mát → Nóng ½, Nóng → Quá nhiệt 1. Mắt thấy ngay "đường một chiều, chỉ khác nhau ở số bước ở Mát", tức điều kiện của cách đếm. Lớp thứ hai tô cạnh chậm Nóng → Mát của chọn đều, thấy ngay có vòng quay lại, nên không đếm được như vậy.

### `L03-1-07` Vấn đề trung tâm
- Nội dung đạt NT11.
- Vị trí lệch trình tự, xem mục "Kiểm trình tự".

### `L03-1-08` Ứng dụng
- **Mạch dẫn dắt (lệch NT-RL-14 bước 3):** trên mặt trang không có nguồn. Riêng mục này của storyboard ghi nguồn chỉ ở ghi chú diễn giả, trong khi bảng ánh xạ ở storyboard-chung lại ghi "nguồn ở dòng nguồn", và `L03-1-06` có dòng nguồn. Hai chỗ mâu thuẫn nhau.
- **Liên kết với bài toán:** không có hàng nêu chính sách cố định. Hàng backgammon mô tả việc chọn nước tốt nhất, nên sinh viên dễ lẫn đánh giá chính sách với điều khiển. Ghi chú nói rõ: "với một quy tắc đặt hàng cố định…" và "đại lượng được so giữa các nước là phần thưởng một bước cộng giá trị của thế cờ kế".
- **Trực quan hóa:** bảng hoàn toàn bằng chữ, đã sát trần (39/40).
- Đề xuất thay bảng bằng Hình B (mô tả ở dưới). Mặt trang còn:
  - câu nối (8 âm tiết);
  - "**Diễn giải:** cả hai cần thưởng một bước và giá trị trạng thái kế." (khoảng 15 âm tiết).
- Nguồn đặt thành nhãn hình ngắn: "Szepesvári 2010", "Bertsekas 2020".
- Số đếm ≈ 23 cộng các nhãn dài, dưới trần 30.

### `L03-1-09` Câu hỏi
- **Cân bằng trực giác–chứng minh, Mạch dẫn dắt:**
  - Câu hỏi nhắm vào luôn nhanh, chính sách đã có giá trị. Ô trống thật là chọn đều.
  - Từ "(B)" nhảy sang "cần hệ thức đúng cho mọi chính sách" thiếu một bước: còn cách đếm số bước thì sao?
  - Câu hỏi nhắc lại bảng ở `L03-1-05`, cách đó ba trang.
- Đề xuất đổi thành câu tự kiểm tra 1 của ghi chú, kèm Hình A:
  - "**Câu hỏi:** Dưới chọn đều, từ Mát, phần thưởng kỳ vọng ở bước hai bằng bao nhiêu?" (15 âm tiết)
  - "**Lời giải:** $0$, khác $1{,}5$ của bước một; phân phối trạng thái đổi theo bước." (hiện dần, khoảng 12 âm tiết)
  - Số đếm ≈ 27 cộng các nhãn dài, dưới trần 30.
- Tiêu đề "vì sao … không đủ" mang dáng câu hỏi tu từ. Đổi thành "Câu hỏi: phần thưởng từng bước dưới chọn đều".

---

## Hình đề xuất

**Hình A — `L03-1-09`, "phân phối trạng thái theo bước" (hình mới).**
- Bố cục: hai hàng × ba cột (thời điểm 0, 1, 2). Mỗi ô là một thanh xếp chồng ngang, phần Mát, Nóng, Quá nhiệt dùng màu khác nhau và ghi xác suất.
- Hàng $\pi_1$:
  - thời điểm 0: (M 1); thời điểm 1: (M ½, N ½); thời điểm 2: (M ½, N ½);
  - dưới thanh ghi thưởng kỳ vọng: $2$, $1{,}5$, $1{,}5$;
  - nhãn hàng "giống nhau mọi bước";
  - dòng dưới hàng: "$2+\tfrac12\cdot1{,}5+\tfrac14\cdot1{,}5+\dots=3{,}5$", đúng số của `L03-1-05`.
- Hàng chọn đều:
  - thời điểm 0: (M 1); thời điểm 1: (M ¾, N ¼); thời điểm 2: (M ⅝, N ¼, Q ⅛);
  - dưới thanh ghi: $1{,}5$, "?" (hiện dần thành $0$), $-0{,}19$;
  - nhãn hàng "đổi theo bước";
  - chú thích góc: "thưởng một bước: ở M 1,5; ở N −4,5".
- Tác dụng: sinh viên tự kể được vì sao chuỗi hình học dùng được cho $\pi_1$ mà không dùng được cho chọn đều, và từ đâu ra $3{,}5$. Mọi số đã kiểm lại từ bảng hàm động lực: $\tfrac34\cdot1{,}5+\tfrac14\cdot(-4{,}5)=0$; $\tfrac58\cdot1{,}5+\tfrac14\cdot(-4{,}5)=-\tfrac3{16}$.

**Hình B — `L03-1-08`, "một bước trong ba hệ thống" (hình mới, cùng khuôn với cây một bước của mạch 2).** Ba cột:
- **Xe đua:** nút "Mát" → cạnh "nhanh" → nút cơ hội → "Mát ½ / Nóng ½", thưởng "+2".
- **Tồn kho**, nhãn nguồn "Szepesvári 2010": "kho tối nay" → "quy tắc cố định" → "nhu cầu" (cơ hội) → "kho tối mai", thưởng "lãi trong ngày".
- **Backgammon**, nhãn nguồn "Bertsekas 2020": "thế cờ" → "chọn nước" → "xúc xắc, đối thủ" → "thế cờ kế", thưởng "thắng / thua".
- Trong cả ba cột, ô "giá trị kế" được tô màu `\tD`.
- Tác dụng: ứng dụng nối thẳng vào ví dụ chung và chuẩn bị cho sơ đồ cập nhật ở `L03-2-09`, mà không cần dùng tên "phương trình Bellman".

**Hình C — `L03-1-06`:** hai lớp hiện dần trên `racing-mdp.svg`, đã mô tả ở trên. Thêm nhãn "v = 0" ở Quá nhiệt.

**Hình D — `L03-1-04`:** số mạch dưới mỗi khối và nhãn trên mũi tên của `chapter-structure.svg`.

---

## Kiểm trình tự NT-RL-14 của Bài 03

| Bước | Nơi trên deck | Kết luận |
|---|---|---|
| 1 Bài toán, giới hạn của Bài 02 | `L03-1-05` | Đạt; cần sửa như trên |
| 2 Ví dụ chung xe đua | `L03-1-06` | Đạt |
| 3 Ứng dụng có nguồn | `L03-1-08` | **Lệch:** `L03-1-07` chen giữa bước 2 và bước 3; nguồn không có trên mặt trang |
| 4 Tính chất | mạch 2, 3 | Đạt về vị trí. Xem dòng "Mạch khái niệm" ở dưới |
| 5 Ý tưởng kèm một bước tính tay | `L03-3-08` | Đạt. Giữa `L03-3-08` và listing có trang tiêu đề mạch, thứ tự không đổi |
| 6 Listing, chạy tay hiện dần ngay sau | `L03-4-01`, `-02`; `L03-4-03` … `-05` | Đạt |
| 7 Cài đặt, không mã | `L03-4-06` | Đạt |
| 8 Đánh giá ("Hội tụ: …") | `L03-4-07` | Đạt |
| 9 Cải tiến | mạch 5, 6 | Đạt (bài khái niệm, không đòi vòng đầy đủ) |
| 10 Câu hỏi, bài tập | mọi mạch có "Câu hỏi:"; "Bài tập: …" ở `L03-4-09`, `L03-6-11` | **Lệch:** bài tổng hợp 03.14 có lời giải nằm ở mạch 7 (`L03-7-05`, `-06`), không phải cuối mạch nội dung cuối. Sửa: dời nguyên hai trang ra sau `L03-6-11`. Tổng số trang không đổi |
| Mạch khái niệm: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | bảng TB27 của storyboard-chung | Chu trình TB27 của storyboard đặt "ví dụ" sau "kết quả", khác thứ tự yêu cầu. Theo bảng đó: **mạch 3** có định nghĩa (`L03-3-02`) trước ví dụ có số (`L03-3-03`) và trực quan (`L03-3-04`); **mạch 6** phát biểu phương trình tối ưu ở `L03-6-02`, còn ví dụ có số của phép cực đại chỉ có ở `L03-6-07`, `-08`. Mạch 2 và mạch 5 đúng thứ tự. Hai chỗ trên cần kiểm lại khi rà mạch 3 và mạch 6: đưa hệ hai ẩn của $\pi_1$ lên trước `L03-3-02`, đưa một dòng "cực đại thay trung bình" có số (ví dụ tại Nóng) lên trước `L03-6-02` |
| Ranh giới với Bài 02 | `L03-1-02`, mạch 2 | Không định nghĩa lại khái niệm nào: đạt. Thiếu dòng nhắc $q_\pi$: sửa ở `L03-1-02` |
| Giả thiết | `L03-1-02`; tồn tại nghiệm của phương trình tối ưu chỉ dẫn Szepesvári 2010 | Đạt |

**Trình tự mạch 1 đề xuất** (vẫn 9 trang, 13 phút): `L03-1-01` → `-02` → `-03` → `-04` → `-05` → `-06` → `-08` → `-09` → `-07`.
- Bài toán, ví dụ, ứng dụng đi liền nhau.
- Câu hỏi về chọn đều cho thấy cách của Bài 02 không đủ.
- Hộp câu hỏi trung tâm đóng mạch và mở thẳng sang mạch 2, "Phương trình Bellman kỳ vọng".
- Đặt `L03-1-07` ngay sau `L03-1-04`, như dàn ý, cũng giữ được ba bước liền nhau. Tôi đề xuất đặt ở cuối, vì đến lúc đó câu hỏi đã có lý do.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Có một chỗ cần tác giả xác nhận:
- **Nguồn của ứng dụng (`L03-1-08`).** Storyboard dẫn CLAUDE.md: "nguồn không đặt ở chân từng trang". Nhưng NT-RL-14 đòi "ứng dụng thực tế có nguồn", và `L03-1-06` có dòng nguồn. Nếu luật CLAUDE.md đúng như storyboard dẫn, cách đặt tên tác giả trong nhãn hình (Hình B) đáp ứng cả hai. Xin tác giả xác nhận dòng `.source-note` có được dùng cho trang ứng dụng hay không.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: ô "?" của chọn đều cho thấy vì sao cần bài toán, nhưng lý do chọn đều không tính được phải dựa vào kiến thức Bài 02 ngoài trang (`L03-1-05`, `L03-1-09`). |
| Hiểu trực quan thuật toán | 7,5 | Giữa mốc 7 và 8: đặc tả bài toán rõ, nhưng không kể được hai cách của Bài 02 làm gì và vì sao hỏng, và "nhìn trước" ở `L03-1-08` không nối với một chính sách cố định. |
| Mạch dẫn dắt | 7 | Mốc 7: `L03-1-07` cắt ngang ví dụ → ứng dụng, `L03-1-09` hỏi về luôn nhanh rồi nhảy sang "mọi chính sách", và bài tổng hợp nằm ở mạch 7 thay vì cuối mạch 6. |
| Trực quan hóa | 7,5 | Giữa mốc 7 và 8: hình xe đua và sơ đồ neo mang cấu trúc, nhưng ý chính của mạch (vì sao cách cũ hỏng) và ứng dụng vẫn viết bằng chữ và bảng. |
| Liên kết ví dụ–toán | 7 | Mốc 7: công thức nhắc lại ở `L03-1-02` không có nhãn, không có dòng thay số, $\mathrm Q$ chưa có nghĩa, còn $3{,}5$ và $-\tfrac23$ không có đường tính. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: kết quả chính của mạch ("cách của Bài 02 không đủ") chỉ có lý do cho luôn nhanh, không có cho chọn đều. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: luận điểm bìa và sơ đồ neo cho thấy đường từ hệ thức một bước tới giải hệ, nhưng khối "Giải hệ tuyến tính" chưa gắn với ý "mỗi trạng thái một phương trình" trên mặt trang. |
