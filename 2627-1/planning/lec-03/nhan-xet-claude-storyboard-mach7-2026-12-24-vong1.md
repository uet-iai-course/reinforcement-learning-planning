# Nhận xét của Claude CLI (thay Codex): storyboard mạch 7 "Tổng kết", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `8fe9873` cộng thay đổi chưa commit; 12 trang (L03-7-00, L03-7-01, L03-7-09, L03-7-05, L03-7-06, L03-6-11, L03-1-04, L03-7-02, L03-7-03, L03-7-04, L03-7-07, L03-7-08).
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 7,5; Mạch dẫn dắt 7,5; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 7 "Tổng kết", Bài 03: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-7-09). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
Phần này là mạch "Tổng kết"; ba tiêu chí riêng của mạch: "Trả lời câu hỏi trung tâm" (kết luận định tính kèm điều kiện cho câu hỏi trung tâm của bài); "Bảng phương pháp và giới hạn" (bảng các phương pháp của bài, có cột "Giới hạn" nêu giới hạn đã mở cải tiến kế tiếp); "Câu hỏi tự kiểm tra" (câu hỏi khái niệm và câu hỏi vận dụng, trả lời được từ những gì đã học).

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
# Báo cáo storyboard Bài 03, mạch 7 "Tổng kết" (`L03-7-00` … `L03-7-09`)

Báo cáo chỉ dựa trên ba tệp `storyboard-mach.md`, `storyboard-chung.md` và `ghi-chu.md`.

## Kể lại như sinh viên

*Chỉ dựa vào mục "Mặt trang" và hình dự kiến của mạch 7.*

### 1. Ý đồ của phần này

Bài toán là tính giá trị của một chính sách khi đã biết hàm động lực $p$. Mẹo của Bài 02 (chuỗi, liệt kê riêng) chỉ "đúng từng trường hợp", "không tổng quát" (`L03-7-04`), nên cần một phương trình chung. Phương trình đó là phương trình Bellman kỳ vọng, có được nhờ tính Markov. Gom các phương trình lại thì được một hệ tuyến tính, có đúng một nghiệm khi $\gamma<1$; giải hệ tốn khoảng $\tfrac23n^3$ phép tính và cần $p$. Cuối cùng, chính sách tốt nhất được đặc trưng bằng một phương trình tối ưu phi tuyến (`L03-7-02`). Mạch đi theo thứ tự: sơ đồ bốn khối → câu trả lời → bảng kết quả → bảng phương pháp → bài tổng hợp → câu hỏi.

Những chỗ trang chiếu không cho kể lại:
- Vì sao câu hỏi về giá trị của **một** chính sách lại dẫn sang chính sách **tốt nhất**: không rút ra được từ trang chiếu (`L03-7-02`, dòng 4 xuất hiện không có lý do).
- "Mỗi khối dùng kết quả của khối trước" cụ thể là dùng kết quả gì: không rút ra được từ trang chiếu (`L03-7-01`, hình chỉ có tên khối).

### 2. Các phương pháp

**Mẹo của Bài 02.**
- Ý tưởng: tính riêng giá trị của từng chính sách bằng một mẹo.
- Từng bước: "chuỗi" là chuỗi gì, "liệt kê" là liệt kê cái gì: không rút ra được từ trang chiếu (`L03-7-04`).
- Vì sao không đủ: "không tổng quát", nhưng không nói chính sách nào không tính được (chọn đều không được nhắc): không rút ra được từ trang chiếu (`L03-7-04`).

**Giải hệ.**
- Ý tưởng: viết phương trình Bellman tại mọi trạng thái thành một hệ tuyến tính rồi giải một lần.
- Từng bước: từ $p$ và $\pi$ lập $P_\pi$, $r_\pi$, rồi giải $(I-\gamma P_\pi)v=r_\pi$. $P_\pi$ và $r_\pi$ chứa gì và lập ra sao; thuật toán có kiểm phần dư, có tính $q$ hay không: không rút ra được từ trang chiếu (`L03-7-03`, `L03-7-04`).
- Vì sao giải được bài toán: phương trình đúng nhờ tính Markov; với $\gamma<1$ hệ có đúng một nghiệm, nên nghiệm chính là $v_\pi$ (`L03-7-02`, `L03-7-03`).
- Khác mẹo của Bài 02: dùng được cho mọi chính sách, nhưng tốn cỡ $n^3$. $n$ là gì: không rút ra được từ trang chiếu (`L03-7-02`).

**Chứng nhận.**
- Ý tưởng: có sẵn một $v$, kiểm xem $v$ có thỏa phương trình tối ưu không; nếu thỏa thì chính sách "tham lam theo $v$" là tối ưu.
- Từng bước: phương trình tối ưu không xuất hiện thành công thức ở trang nào; "tham lam" không được nhắc nghĩa; dòng "Kiểm phương trình tối ưu tại gốc" không có phép kiểm nào: không rút ra được từ trang chiếu (`L03-7-03`, `L03-7-04`, `L03-7-06`).
- Vì sao kết luận được "tối ưu trên mọi chính sách": không rút ra được từ trang chiếu (`L03-7-04`).
- Khác giải hệ: phủ mọi chính sách cùng lúc nhưng "không tìm ra nghiệm". Cụm này đọc được hai nghĩa ("không có nghiệm" hay "không tự tìm được nghiệm"), và mạch không nói nghiệm có tồn tại hay không (`L03-7-04`).
- Đọc chính sách tối ưu từ $q_*$ (mục tiêu 5 của bài) không xuất hiện ở trang nào trong mạch.

**Bài tổng hợp** (`L03-7-05`, `L03-7-06`).
- Việc làm: tính giá trị tại gốc của hai chính sách trái và phải, rồi so theo $\gamma$.
- $v_{\mathrm{trai}}=\frac1{1-\gamma^2}$ đến từ đâu: không rút ra được từ trang chiếu (`L03-7-06`). Hình `left-right-mdp.svg` không được mô tả, nên sinh viên không biết phần thưởng trên mỗi cạnh, cũng không biết mỗi vòng dài hai bước.

### 3. Các công thức chính

**Phương trình Bellman kỳ vọng** (`L03-7-03`).
- $\pi$ là trọng số của hành động, $p$ là trọng số của phản hồi, $r$ là thưởng một bước, $\gamma$ chiết khấu giá trị phía sau.
- $v_\pi$ ở vế phải là giá trị tại trạng thái nào: không rút ra được từ trang chiếu. Công thức bỏ hết $(s)$, $(s')$, $(a\mid s)$, nên trông như $v_\pi=\dots v_\pi$.
- Bốn màu không có nhãn chữ đi kèm.

**$v_\pi=(I-\gamma P_\pi)^{-1}r_\pi$** (`L03-7-03`).
- Điều kiện để nghịch đảo được là $\gamma<1$ và MDP hữu hạn.
- $I$, $P_\pi$, $r_\pi$ đo gì: không rút ra được từ trang chiếu.

**$v_*(s)=\sup_\pi v_\pi(s)$** (`L03-7-03`).
- Công thức lấy giá trị lớn nhất trên các chính sách. Cột giả thiết ghi "so ở mọi trạng thái", nên không rõ $\sup$ lấy riêng ở từng trạng thái hay không.
- $\sup$ có tính cả chính sách ngẫu nhiên không: không rút ra được từ trang chiếu.

**$\tfrac23n^3$** (`L03-7-02`): $n$ là gì, không rút ra được từ trang chiếu.

**Ba công thức của lời giải** (`L03-7-06`).
- Tử số $1$ so với $2\gamma$ có nghĩa nhờ dòng Kết luận: thưởng 1 nhận ngay, thưởng 2 nhận chậm một bước.
- Mẫu số $1-\gamma^2$ (vòng hai bước): không rút ra được từ trang chiếu.

**Phương trình Bellman tối ưu và $q_*$**: không có trên mặt trang nào của mạch 7.

---

## Góp ý theo trang (xếp theo mức ưu tiên)

### Ưu tiên 1: các chỗ sinh viên không kể lại được

**`L03-7-03` (bảng kết quả).**
- **Bỏ câu nối, thay bằng dòng ký hiệu.** Câu nối "Mỗi kết quả kèm giả thiết không được bỏ." lặp đúng tên cột. Thay bằng: "**Ký hiệu:** $P_\pi$, $r_\pi$: xác suất chuyển, thưởng kỳ vọng một bước dưới $\pi$; $n$: số trạng thái." Dòng này cũng gắn nhãn chữ cho các màu (NT25).
- **Hàng 1:** viết công thức đủ đối số, ít nhất phải có $v_\pi(s)$ ở vế trái và $v_\pi(s')$ ở vế phải: $v_\pi(s)=\sum_a\pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)[r+\gamma v_\pi(s')]$. Thêm $\gamma<1$ vào cột giả thiết, vì Định lý 03.5 của ghi chú cần nó.
- **Hàng 3:** đổi tên kết quả thành "Thứ tự và giá trị tối ưu". Đổi giả thiết "so ở mọi trạng thái" thành "mọi chính sách, kể cả ngẫu nhiên" (Định nghĩa 03.14); có thể ghi thêm "$\sup$ riêng từng trạng thái".
- **Hàng 4:**
  - Giả thiết: "hữu hạn, $\gamma<1$, $v$ thỏa **đúng**" (Định lý 03.17 dùng chuỗi Neumann nên cần $\gamma<1$).
  - Cột Công thức: $v(s)=\max_a\sum_{s',r}p\,[r+\gamma v(s')]$ ⇒ tham lam theo $v$ là tối ưu.
  - Như vậy phương trình tối ưu xuất hiện một lần trong Tổng kết.
- Ước lượng sau khi sửa: khoảng 57/60. Cần đo lại bằng `deck_lint`.

**`L03-7-06` (lời giải).**
- **Hiển thị 1, đường tính bằng chính công cụ của bài:** $v(g)=1+\gamma v(T),\ v(T)=\gamma v(g)\Rightarrow v_{\mathrm{trai}}=\frac1{1-\gamma^2}$, và tương tự $v_{\mathrm{phai}}=\frac{2\gamma}{1-\gamma^2}$.
- **Hiển thị 2, phép kiểm tối ưu:** thay dòng "Kiểm phương trình tối ưu tại gốc cho từng $\gamma$" bằng $q(g,\mathrm{trai})-q(g,\mathrm{phai})=(1+\gamma^2v(g))-(2\gamma+\gamma^2v(g))=1-2\gamma$. Hiệu này không phụ thuộc $v$, nên dấu của $1-2\gamma$ quyết định hành động tham lam.
- **Thêm một dòng chữ:** "Trạng thái khác chỉ có một hành động." Dòng này giải thích vì sao chỉ cần kiểm phương trình tối ưu tại gốc.
- Hiển thị không tính vào số đếm. Bỏ dòng chỉ dẫn 10 âm tiết, thêm dòng 8 âm tiết → khoảng 37/40.

**`L03-7-05` (đề bài tổng hợp).**
- **Mô tả hình `left-right-mdp.svg`:**
  - nút "gốc" ở trên, nút trái và nút phải ở dưới;
  - cạnh gốc → trái ghi "trái, +1", cạnh trái → gốc ghi "0";
  - cạnh gốc → phải ghi "phải, 0", cạnh phải → gốc ghi "+2";
  - chú thích: "mọi chuyển tất định; không có trạng thái kết thúc".
- **Thêm "không kết thúc"** vào dòng mô tả (khoảng +3 âm tiết). Cụm này nối với câu hỏi về $\gamma=1$ ở `L03-7-07`.
- **Thống nhất thứ tự $\gamma$:** câu hỏi hỏi $0$; $0{,}5$; $0{,}9$, còn bảng lời giải xếp $0$; $0{,}9$; $0{,}5$. Đổi câu hỏi theo thứ tự gốc của Sutton và Barto ($0$; $0{,}9$; $0{,}5$) để khớp `exercises.md`.
- **Bỏ chữ đậm** ở "Bài tập 03.14": "Bài tập" không thuộc danh sách nhãn được phép.

**`L03-7-04` (bảng phương pháp).**
- **Sửa câu nối.** "Ba cách tính giá trị" sai với hàng Chứng nhận, vì Chứng nhận không tính giá trị. Thay bằng câu nói lên chuỗi giới hạn: "Giới hạn mỗi hàng mở hàng sau."
- **Viết lại ô Quy tắc và Giới hạn** sao cho mỗi giới hạn mở đúng hàng kế:

  | Phương pháp | Quy tắc | Giới hạn |
  |---|---|---|
  | Mẹo của Bài 02 | chuỗi hình học; đếm số bước | cần cấu trúc riêng (chọn đều chưa tính được) |
  | Giải hệ | $(I-\gamma P_\pi)v=r_\pi$ | $n^3$; từng chính sách một (không phủ chính sách ngẫu nhiên) |
  | Chứng nhận | kiểm phương trình tối ưu | cần sẵn ứng viên; phi tuyến, chưa có cách tìm |

  Giới hạn cuối là giới hạn cụ thể được phép nêu; không nêu tên bài sau.
- **Thêm vào ô Bảo đảm của Chứng nhận:** "theo $q_*$ chọn không cần $p$". Đây là chỗ duy nhất của mạch chạm tới mục tiêu 5.
- **Trực quan:** vẽ một mũi tên từ ô Giới hạn của mỗi hàng xuống hàng sau. Chuỗi bài toán → thuật toán chính → cải tiến khi đó hiện ngay trên bảng.

### Ưu tiên 2: trực quan và độ chính xác

**`L03-7-01` (sơ đồ bài).** Dùng một bản có chú giải của `chapter-structure.svg`; `L03-1-04` giữ bản gốc.
- **Nhãn vai trò dưới bốn khối:** "bài toán", "tính chất", "thuật toán chính", "cải tiến". Sơ đồ neo khi đó khớp luật chuỗi bài toán → thuật toán chính → cải tiến.
- **Nhãn công cụ trên ba mũi tên:** "tính Markov"; "gom thành $(I-\gamma P_\pi)v=r_\pi$"; "giá trị mọi chính sách, nghịch đảo không âm".
- **Khối 4:** ghi thêm "thứ tự, $v_*$", vì nội dung mạch 5 hiện không có trong sơ đồ.
- Trang hiện khoảng 10/60 âm tiết, còn nhiều chỗ.

**`L03-7-02` (vấn đề trung tâm).** Thêm điều kiện "MDP hữu hạn" (bắt buộc theo ghi chú), và nói rõ dòng 4 vừa cho kết quả gì vừa giới hạn ở đâu. Đề xuất:

| Dòng | Đề xuất | Âm tiết (ước lượng) |
|---|---|---|
| 1 | "Phương trình Bellman kỳ vọng, nhờ tính Markov." (giữ nguyên) | 8 |
| 2 | "MDP hữu hạn, $\gamma<1$: hệ tuyến tính, đúng một nghiệm." | ≈ 10 |
| 3 | "Giải hệ: cần $p$, khoảng $\tfrac23n^3$ phép tính." | ≈ 7 |
| 4 | "Tối ưu: kiểm bằng phương trình tối ưu; phi tuyến, giải hệ không dùng được." | ≈ 16 |

Cộng với câu hỏi 19 âm tiết được khoảng 60/60. Nếu lint báo vượt trần, rút dòng 4 thành "…; phi tuyến." Có thể gắn huy hiệu số ①–④, cùng màu với các khối của `L03-7-01`, trước mỗi dòng để nối câu trả lời với sơ đồ.

**Sự tồn tại nghiệm của phương trình tối ưu.** Mặt trang của mạch 7 không cho biết điều này chỉ được dẫn nguồn. Thêm vào ô Bảo đảm của hàng Chứng nhận (`L03-7-04`), hoặc vào giả thiết hàng 4 (`L03-7-03`), cụm "nghiệm có và duy nhất (Szepesvári 2010)". Cụm này cũng khử nghĩa thứ hai của "không tìm ra nghiệm".

**`L03-7-06`, tùy chọn trực quan.** Thay bảng ba hàng bằng đồ thị:
- hai đường $v_{\mathrm{trai}}(\gamma)$ và $v_{\mathrm{phai}}(\gamma)$ trên đoạn $\gamma\in[0;0{,}95]$, có nhãn "trái", "phải";
- giao nhau tại $\gamma=0{,}5$, giá trị $\tfrac43$;
- ba vạch đứng ở $\gamma=0$; $0{,}5$; $0{,}9$, ghi kèm các số $1/0$, $\tfrac43/\tfrac43$, $5{,}26/9{,}47$.

Đồ thị cho thấy ngay "chính sách tối ưu đổi theo $\gamma$". Trang có hình thì trần là 30; bỏ bảng thì trang còn khoảng 22 âm tiết.

### Ưu tiên 3: câu hỏi tự kiểm tra (`L03-7-07`)

- **Câu 1 gần như lặp câu hỏi của `L03-2-08`** (dòng (4), quy tắc đổi theo bước chẵn, lẻ). Đề xuất đổi thành câu vận dụng: "Chính sách đổi hành động theo bước chẵn, lẻ: thêm gì vào trạng thái để phương trình Bellman lại dùng được?" Câu này vẫn kiểm tính dừng, nhưng trên tình huống mới.
- **Câu 2** ($\gamma=1$) và **câu 3** (chỉ thỏa gần đúng) tốt: mỗi câu kiểm một giả thiết.
- **Mạch 5 và mạch 6 chưa có câu nào.** Có thể thay một câu bằng câu ôn cuối chương 3 của ghi chú: "$q_*(s,\cdot)=(4;4;1)$: bao nhiêu chính sách tất định tham lam tại $s$, có cùng giá trị không?" Câu này kiểm phân biệt "tham lam theo $q_*$" và phá hòa, không dùng số của xe đua. Hoặc dùng câu ôn 1: vì sao so bốn chính sách tất định chưa đủ để kết luận tối ưu. Số đếm giữ quanh 55/60.

### Các trang không cần sửa

`L03-7-00`, `L03-7-08`, `L03-7-09` đúng khung.
- `L03-7-08`: nếu dời bài tổng hợp, sửa hàng "7. Tổng kết | 03.14" thành "6. Phương trình Bellman tối ưu".
- `L03-7-09`: mục CS188 thiếu năm.

---

## Kiểm trình tự NT-RL-14 cho Bài 03

| Bước | Nơi trên deck | Nhận xét |
|---|---|---|
| Mở đầu: giới hạn của Bài 02 | `L03-1-05` (bảng cách tính, chọn đều "?") | Đạt. |
| Ví dụ chung xe đua | `L03-1-06` | Đạt. Vấn đề trung tâm `L03-1-07` nằm giữa ví dụ và ứng dụng; đây là trang khung nên không trừ. |
| Ứng dụng có nguồn | `L03-1-08` (tồn kho của Szepesvári; Tesauro và AlphaZero qua Bertsekas) | Đạt. |
| Tính chất (vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra) | mạch 2, 3, 5 | Đạt theo bảng TB27. Mạch 5 không có trang vận dụng riêng ngoài câu hỏi; không trừ ở mạch 7. |
| Ý tưởng kèm một bước tính tay | `L03-3-08` | Đạt. Trang nằm cuối mạch 3, ngay trước listing. |
| Listing, rồi chạy tay hiện dần | `L03-4-01`, `-02`; `L03-4-03` … `-05` | Đạt. |
| Cài đặt (không mã) | `L03-4-06` | Đạt. |
| Hội tụ | `L03-4-07` | Đạt. |
| Cải tiến | mạch 5, 6 | Đạt (bài khái niệm). |
| "Câu hỏi:" mỗi mạch | `L03-1-09`, `-2-10`, `-3-09`, `-4-08`, `-5-06`, `-6-10`, `-7-07` | Đạt. |
| Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối | đang ở `L03-7-05`, `L03-7-06` | **Lệch.** Phải nằm sau `L03-6-11`. Đây là điểm trừ "Mạch dẫn dắt". |
| Ranh giới với Bài 02 | — | Đạt. Không định nghĩa lại $v_\pi$, $q_\pi$, MDP. |
| Giả thiết $\gamma<1$, MDP hữu hạn | `L03-7-02`, `L03-7-03` | **Thiếu** ở mạch 7: dòng 2 của `L03-7-02` không có "MDP hữu hạn"; hàng 1 và hàng 4 của `L03-7-03` không có $\gamma<1$. |
| Sự tồn tại nghiệm chỉ dẫn nguồn | — | Mặt trang của mạch 7 không nói gì. |

Dời `L03-7-05`, `L03-7-06` nguyên khối ra sau `L03-6-11` làm được trong luật: mạch 6 lên 14 trang, mạch 7 còn 8, tổng vẫn 69 trang. Mạch 7 khi đó cũng thuần định tính hơn, đúng TB32. Cần cập nhật liên kết "Trùng trang chiếu" của `exercises.md` (`#/7/6`, `#/7/7` → `#/6/12`, `#/6/13`).

## Điểm trừ

1. **Mạch dẫn dắt.**
   - Bài tổng hợp có lời giải đặt ở mạch 7, không ở cuối mạch nội dung cuối (`L03-7-05`, `L03-7-06`). Sửa: dời ra sau `L03-6-11`.
   - Thứ tự $\gamma$ của câu hỏi (`L03-7-05`) khác thứ tự trong bảng lời giải (`L03-7-06`).
   - Câu nối của `L03-7-04` gọi Chứng nhận là "cách tính giá trị".
2. **Trả lời câu hỏi trung tâm.**
   - `L03-7-02` thiếu điều kiện "MDP hữu hạn".
   - Dòng 4 không nói phương trình tối ưu cho gì và giới hạn ở đâu.
   - $n$ chưa được nhắc nghĩa.
3. **Bảng phương pháp và giới hạn.**
   - Ở `L03-7-04`, giới hạn "$n^3$" không mở hàng Chứng nhận; "không tổng quát" không chỉ ra chính sách nào không tính được.
   - "Không tìm ra nghiệm" đọc được hai nghĩa.
   - $q_*$ vắng mặt.
4. **Liên kết ví dụ–toán.**
   - Ở `L03-7-03`: công thức Bellman bỏ đối số, nên không thấy $v_\pi$ ở vế phải là giá trị ở trạng thái kế; $P_\pi$, $r_\pi$, $I$ chưa được nhắc nghĩa; màu không có nhãn; phương trình tối ưu không xuất hiện.
   - Ở `L03-7-06`: không có đường tính cho $\frac1{1-\gamma^2}$ và không có dòng kiểm tối ưu.
5. **Cân bằng trực giác–chứng minh.**
   - `L03-7-03`, `L03-7-04` không có lý do cho "tối ưu trên mọi chính sách" (cực đại ≥ trung bình, nghịch đảo không âm). Thêm vào ô Bảo đảm cụm "vì cực đại ≥ trung bình" là đủ cho trang tổng kết.
   - Cột giả thiết của hàng 3 ở `L03-7-03` ghi một cách đọc ("so ở mọi trạng thái"), không ghi giả thiết.
6. **Câu hỏi tự kiểm tra.**
   - Câu 1 của `L03-7-07` gần như nhắc lại `L03-2-08`.
   - Không câu nào kiểm phân biệt của mạch 5 và mạch 6 (thứ tự bộ phận, $\sup$ trên cả chính sách ngẫu nhiên, đọc chính sách từ $q_*$).
7. **Ý đồ của mạch.**
   - `L03-7-01` không cho biết khối sau dùng kết quả gì của khối trước.
   - `L03-7-02` không cho biết vì sao bài đi từ giá trị của một chính sách sang chính sách tốt nhất.

## Câu hỏi cho tác giả

1. **Vị trí bài tổng hợp.** Storyboard ghi rằng việc đặt 03.14 ở mạch 7 theo tin của điều phối viên và `exercises.md`, trong khi luật cố định và NT-RL-14 đặt nó ở cuối mạch nội dung cuối. Báo cáo tính đây là điểm trừ, vì sửa được trong luật. Đề nghị tác giả hoặc điều phối viên chốt để cập nhật `exercises.md`.
2. **Dòng "Bài 04: giải MDP bằng quy hoạch động." ở `L03-7-09`.** NT-RL-9 cho phép một dòng tới bài sau ở trang tài liệu. Quyết định đã chốt ("không được nêu tên hay số hiệu bài sau") có áp cho trang "Tài liệu tham khảo" không? Báo cáo không trừ điểm chỗ này.
3. **Ký hiệu nội dòng trong ô bảng.** Bảng tổng kết bắt buộc có cột "Công thức", nên `L03-7-03` và `L03-7-04` vượt "≤ 4 ký hiệu nội dòng" nếu ô bảng bị tính. Ô bảng có được miễn không? Báo cáo không trừ điểm chỗ này.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần (giới hạn của mẹo Bài 02 ở `L03-7-04`), nhưng chuyển sang chính sách tối ưu và nội dung các mũi tên ở `L03-7-01` phải dựa vào kiến thức ngoài trang. |
| Trả lời câu hỏi trung tâm | 7,5 | Giữa mốc 7 và 8: câu trả lời định tính, có điều kiện Markov và $\gamma<1$, nhưng thiếu "MDP hữu hạn", và dòng tối ưu chưa nói kết quả lẫn giới hạn (`L03-7-02`). |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: các trang đẩy câu hỏi tiến lên, nhưng bài tổng hợp lệch vị trí NT-RL-14 và thứ tự $\gamma$ ở `L03-7-05`/`L03-7-06` vênh nhau. |
| Bảng phương pháp và giới hạn | 8 | Mốc 8: đủ cột và đủ ba phương pháp, còn giới hạn "$n^3$" của hàng Giải hệ không dẫn tới Chứng nhận và "không tìm ra nghiệm" mơ hồ (`L03-7-04`). |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: phần lớn số hạng có nghĩa, nhưng $v_\pi(s')$, $P_\pi$, $r_\pi$ ở `L03-7-03` và đường tính ở `L03-7-06` không đọc được từ trang. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: bài tổng hợp có trực giác (1 nhận ngay so với 2 chậm một bước), nhưng định lý chứng nhận không có lý do nào trên `L03-7-03`/`L03-7-04`. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: cả ba câu kiểm giả thiết và có một câu vận dụng mới, còn câu 1 nhắc lại `L03-2-08` và chưa có câu nào cho mạch 5–6 (`L03-7-07`). |
