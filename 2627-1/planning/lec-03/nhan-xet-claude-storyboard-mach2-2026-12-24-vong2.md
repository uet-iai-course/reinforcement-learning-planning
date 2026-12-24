# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Phương trình Bellman kỳ vọng", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `81b77c9`; 13 trang (L03-2-00, L03-2-01, L03-2-10, L03-2-02, L03-2-03, L03-2-04, L03-2-06, L03-2-07, L03-2-09, L03-2-05, L03-2-08, L03-1-09, L03-6-02).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach2-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,36).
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
# Nhận xét storyboard mạch 2 "Phương trình Bellman kỳ vọng", Bài 03 (bản sau chỉnh sửa)

Bản được xem có 11 trang, từ `L03-2-00` đến `L03-2-10`. Đối chiếu với `nhan-xet-truoc.md`, `storyboard-chung.md` và `ghi-chu.md` §2.

---

## Kể lại như sinh viên

*Tôi là sinh viên lần đầu học phần. Tôi chỉ đọc mục "Mặt trang" và hình dự kiến của `L03-2-00` … `L03-2-10`.*

### 1. Ý đồ của mạch

Mạch tìm một hệ thức đúng cho mọi chính sách, nối giá trị của một trạng thái với giá trị của các trạng thái kế (`L03-2-01`, câu nối "Tìm hệ thức đúng cho mọi chính sách"). Mạch làm việc này theo thứ tự sau:
- kiểm lại số $3{,}5$ ở Mát chỉ bằng một bước, "không cần chuỗi hình học";
- tách phép tính đó thành ba việc;
- phát biểu bổ đề tính Markov và hai hệ thức giữa $v_\pi$ và $q_\pi$;
- ghép hai hệ thức thành phương trình Bellman kỳ vọng, có ý tưởng chứng minh;
- viết bản cho $q_\pi$ kèm sơ đồ cập nhật;
- khép lại bằng câu "Hai vế cùng chứa giá trị chưa biết".

Hai chỗ tôi chưa tự kể được:
- **Vì sao cần một hệ thức "cho mọi chính sách".** Không rút ra được từ trang chiếu (`L03-2-01`). Chính sách chọn đều, thứ chưa có giá trị, chỉ xuất hiện ở trang cuối `L03-2-10`, trong một câu hỏi. Lý do của mạch phải lấy từ mạch 1.
- **Phương trình giúp gì cho một chính sách chưa biết giá trị.** Không rút ra được từ trang chiếu (`L03-2-10`). Câu "Hai vế cùng chứa giá trị chưa biết" không đi kèm phương trình nào có ẩn ở hai vế. Mọi dòng thay số trong mạch đều dùng $\pi_1$, chính sách đã biết giá trị.

### 2. Phương pháp: nhìn trước một bước, ghép thành phương trình Bellman

- **Ý tưởng.** Giá trị ở gốc của cây một bước là trung bình có trọng số của các lá. Mỗi lá là "thưởng bước đầu cộng $\gamma$ lần giá trị nơi đến".
- **Các bước, kể bằng lời** (`L03-2-02`):
  - tách lợi tức thành thưởng đầu và phần sau. Việc này đúng trên từng quỹ đạo, hình dòng thời gian cho thấy rõ;
  - lấy trung bình theo lựa chọn của chính sách, rồi theo phản hồi của môi trường;
  - thay kỳ vọng của phần sau bằng giá trị của trạng thái kế.
- **Vì sao bước thứ ba đúng.** Không rút ra được từ trang chiếu (`L03-2-03`). Trang chỉ phát biểu bổ đề, không có câu trực quan và không gắn với ví dụ. Tôi đọc được "kỳ vọng khi biết lịch sử bằng $v_\pi(s)$", nhưng không biết vì sao lịch sử không còn thông tin gì. Cụm "Từ đó theo $\pi$" đọc được hai cách: "từ thời điểm đó" hoặc "do đó".
- **Bước ghép hai hệ thức thành định lý** (`L03-2-04`, `L03-2-06` → `L03-2-07`). Phải đoán. Tôi thấy nhãn (1) của `2-06` và nhãn (2)–(4) của `2-04` gặp lại nhau ở `2-07`, nên đoán đây là phép thế. Trang không có câu nào nói điều đó.
- **Khác Bài 02 ở đâu.** Kể được: "Bài 02 cộng cả một chuỗi để ra cùng số" (`2-05`). Ở đây chỉ cần một bước.
- **Vì sao dòng (4) của chứng minh hỏng khi quy tắc đổi theo bước chẵn, lẻ.** Kể được nhờ chú giải hiện sau lời giải: dòng (4) cần "Markov mọi bước sau, tính dừng", mà quy tắc đổi theo bước thì không dừng.
- **Sơ đồ cập nhật** (`L03-2-09`). Tôi thấy hai cây. Ba chỗ không rút ra được từ trang chiếu (`L03-2-09`):
  - vòng tròn rỗng và chấm đặc nghĩa là gì;
  - vì sao gọi là "cập nhật";
  - vì sao hai tầng ở cây $q_\pi$ đổi thứ tự.

### 3. Các công thức chính

- **`L03-2-01`, phép tính ở Mát.** Mỗi ngoặc là "thưởng $2$ cộng $\tfrac12$ giá trị nơi đến". Số $\tfrac12$ đứng ngoài ngoặc là xác suất phản hồi. Nhánh chậm vẽ mờ, nghĩa là chính sách không chọn. Kể đủ.
- **`L03-2-03`, bổ đề.** Đẳng thức thứ nhất: kỳ vọng lợi tức khi biết cả lịch sử bằng giá trị trạng thái hiện tại. Đẳng thức thứ hai: ấn định hành động đầu thì được $q_\pi$. Kể được nghĩa, không kể được lý do (xem mục 2).
- **`L03-2-04`, $q_\pi$ theo $v_\pi$.**
  - Kể được: (2) phản hồi, (3) thưởng, (4) giá trị kế đã chiết khấu; dòng "$\gamma=0$" cũng rõ.
  - Phải đoán: vì sao chú giải bắt đầu từ (2), không có (1).
  - Không rút ra được từ trang chiếu (`L03-2-04`): $r(s,a)$ và $p(s'\mid s,a)$ ở dòng "Dạng khác:" là gì, vì trang không nhắc lại.
- **`L03-2-05`.** Kể được $1+\tfrac12\cdot3{,}5$: thưởng chậm cộng nửa giá trị Mát. Ở dòng "Nhanh ở Nóng", số $0$ là $v(\mathrm Q)$; tôi đoán được nhờ Bài 02, nhưng trang không ghi.
- **`L03-2-06`, $v_\pi$ theo $q_\pi$.** Kể được: hai `\underbrace` đã gỡ chỗ mơ hồ của bản trước. Còn phải đoán rằng $q(\mathrm M,\mathrm{nh})=3{,}5$ chính là nhánh nhanh của cây ở `2-01`.
- **`L03-2-07`, phương trình Bellman kỳ vọng.** Kể đủ bốn thành phần: (1) xác suất tác tử chọn, (2) xác suất môi trường phản hồi, (3) thưởng bước đầu, (4) giá trị kế đã chiết khấu. Dòng thay số tại Nóng đi qua đủ bốn thành phần:
  - trọng số chính sách $1$ và $0$;
  - hai phản hồi, mỗi cái $\tfrac12$;
  - thưởng $1$ và $-10$;
  - $\tfrac12\cdot3{,}5$, $\tfrac12\cdot2{,}5$ và $\tfrac12\cdot0$.

  Riêng dòng "Trực quan." nhắc tới một cây không có trên trang này; cây gần nhất là cây ở Mát, cách năm trang.
- **`L03-2-08`, chứng minh bốn dòng.** Kể được. Tuy vậy tôi bị lẫn hai bộ số:
  - nhãn dòng "(2), (3) hai tầng" ở trang này;
  - nhãn số hạng (1) chọn, (2) phản hồi ở `2-07`.

  Dòng (2) là tầng chọn, mà nhãn số hạng (2) lại là phản hồi.
- **`L03-2-09`, phương trình cho $q_\pi$.** Kể được: tổng trong ngoặc bằng $v_\pi(s')$ nhờ `\underbrace`. Không rút ra được từ trang chiếu (`L03-2-09`):
  - vì sao trọng số là $\pi(a'\mid s')$ chứ không phải $\pi(a\mid s)$;
  - công thức này cho số nào trên xe đua.
- **`L03-2-10`.** Đáp án (B) kể được bằng `2-06`.

---

## Đối chiếu với nhận xét trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| 1. `2-01`/`2-02`: đặt vấn đề chọn đều, đổi chỗ trực giác với ví dụ, vẽ ba việc lên cây | **Làm một phần** | Câu "lợi tức đã tách được" đứng trước hình đã bị bỏ; câu nối mới "Tìm hệ thức đúng cho mọi chính sách" có nêu đích. Còn thiếu ba việc: chọn đều chưa có mặt, ví dụ vẫn đứng trước trực giác, ba việc vẫn là danh sách chữ. |
| 2. `2-07`: dòng thay số qua đủ bốn nhãn; chú giải (4) có "chiết khấu" | **Làm tốt** | Dòng thay số tại Nóng là chỗ cải thiện lớn nhất. Còn hai chỗ: dòng thay số chỉ nối với nhãn qua màu (chưa có `\underbrace`), và câu "Trực quan." trỏ tới một cây ở xa. **Thụt lùi:** câu nối "ghép hai hệ thức" bị chuyển xuống ghi chú diễn giả. |
| 3. Thêm trang "Vận dụng: chọn đều" | **Chưa làm** | Chỉ thêm câu nối ra ở `2-10`; câu này chưa có phương trình nào làm chỗ dựa. |
| 4. `2-06`: gỡ chỗ mơ hồ của $3{,}5$; bỏ "Lưu ý:" | **Làm tốt** | `\underbrace` $q(\mathrm M,\mathrm{ch})$, $q(\mathrm M,\mathrm{nh})$ rõ. Câu hỏi `2-10` không còn bị trả lời trước. |
| 5. `2-04`: dùng chung bộ số nhãn, chuyển $r(s,a)$ xuống dòng "Dạng khác:" | **Làm tốt** | Còn thiếu lý do vì sao không có (1), và chưa nhắc lại $r(s,a)$. |
| 6. `2-03`: điều kiện lên mặt trang; hình hai lịch sử | **Làm một phần** | Điều kiện đã lên mặt trang. Hình chưa có. **Thụt lùi:** câu trực quan "quá trình bắt đầu lại" của bản trước đã mất, nên bổ đề không còn trực giác nào trên mặt trang. |
| 7. `2-08`: chú giải theo Nhận xét 03.7; lời giải có lý do | **Làm khá** | Chú giải "(2), (3) … Markov một bước" và dòng (4) hiện sau lời giải là cách làm tốt. Còn lẫn giữa nhãn dòng và nhãn số hạng. |
| 8. `2-09`: `\underbrace` $=v_\pi(s')$, câu nối, chú giải hình | **Làm một phần** | Có `\underbrace` và câu nối. Hình chưa được đặc tả (ký hiệu nút, nhãn tầng, chiều cập nhật). Trang vẫn có hai phần tử mới. |
| 9. `2-00`: từ khóa | **Làm tốt** | "tính Markov của phần tương lai" thay cho "nhìn trước một bước". |
| 10. Tinh chỉnh | **Làm một nửa** | `2-05` đã có dòng "Nhanh ở Nóng". `2-01` vẫn ghi vector không kèm thứ tự. |
| Toàn bài: dời bài tổng hợp ra cuối mạch 6 | **Làm tốt** | `L03-6-12`, `L03-6-13` (storyboard chung, dòng 13 và 65). |
| Toàn bài: đổi chỗ `L03-1-07` với `L03-1-08` | **Chưa làm** | Trang vấn đề trung tâm vẫn chen giữa ví dụ và ứng dụng. |

---

## Kiểm trình tự NT-RL-14 (mười bước)

| Bước | Nơi trên deck | Nhận xét |
|---|---|---|
| 1. Bài toán; giới hạn Bài 02 để lại | `L03-1-05` (bảng cách tính, ô "?" của chọn đều) | Đạt |
| 2. Ví dụ chung | `L03-1-06` (xe đua, năm chính sách) | Đạt |
| 3. Ứng dụng có nguồn | `L03-1-08` (tồn kho, Szepesvári 2010; backgammon, AlphaZero, Bertsekas 2020) | Đạt về nội dung. Lệch nhẹ: `L03-1-07` chen giữa bước 2 và bước 3. Đổi chỗ `1-07` với `1-08` được, không trái luật. |
| 4. Tính chất | mạch 2, mạch 3 | Đạt |
| 5. Ý tưởng kèm một bước tính tay | `L03-4-01` (nghịch đảo $2\times2$ cho $\pi_1$) | Đạt |
| 6. Listing, rồi chạy tay hiện dần | `L03-4-02`, `L03-4-03`; ngay sau là `L03-4-04` … `L03-4-06` | Đạt |
| 7. Cài đặt | `L03-4-07` | Đạt |
| 8. Đánh giá | `L03-4-08` "Hội tụ: phép giải trực tiếp" | Đạt |
| 9. Cải tiến | mạch 5, mạch 6 | Đạt với bài khái niệm |
| 10. Câu hỏi, bài tập | "Câu hỏi:" ở mọi mạch; "Bài tập: …" ở `L03-4-10`, `L03-6-11`; bài tổng hợp có lời giải ở `L03-6-12`, `L03-6-13` | **Đạt** (đã sửa) |

**Các yêu cầu riêng của đề**
- **Ranh giới với Bài 02.** Đạt. Mạch 2 chỉ dùng "Nhắc lại:" cho $v_{\pi_1}$ và $\gamma$, không định nghĩa lại MDP, lợi tức, $v_\pi$, $q_\pi$.
- **Giả thiết.** Đạt. Mọi khối kết quả ghi "Giả thiết chung" (hữu hạn, dừng, phần thưởng bị chặn, $\gamma<1$), khớp ghi chú. Mạch 2 không đụng tới sự tồn tại nghiệm của phương trình tối ưu.
- **Mỗi mạch nội dung có "Câu hỏi:".** Mạch 2 có ở `2-08` và `2-10`. Đạt.

**Trình tự bên trong mạch 2.** Đề yêu cầu vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra. Hiện mạch đi: ví dụ có số kèm câu nối (`2-01`) → trực giác (`2-02`) → phát biểu xen ví dụ (`2-03` … `2-09`) → kiểm tra (`2-08`, `2-10`). Còn ba chỗ lệch, giống bản trước:
- **(a) Vấn đề còn mờ.** Câu nối có đích ("cho mọi chính sách") nhưng không có lý do (chọn đều chưa tính được).
- **(b) Ví dụ đứng trước trực giác.**
- **(c) Không có bước vận dụng.** Phương trình chưa được dùng cho chính sách nào chưa biết giá trị.

---

## Góp ý theo trang (xếp theo mức ưu tiên)

Deck đang có 69 trang, trần là 72. Các đề xuất dưới đây đưa deck lên 71 trang và giữ mạch 2 ở 22 phút. Số âm tiết là ước lượng; người viết deck đo lại bằng `deck_lint.py`.

### 1. Đặt vấn đề và trực giác trước ví dụ (`L03-2-01`, `L03-2-02`, số trang không đổi)

- **`2-01` mới, "Vấn đề: giá trị qua một bước".**
  - Câu nối (8 chữ): "Hệ thức chung, dùng được cho chọn đều."
  - Hình `return-split.svg` mở rộng:
    - dòng thời gian $R_{t+1}, R_{t+2},\dots$;
    - ngoặc trên ghi $G_t$, ngoặc dưới ghi $\gamma G_{t+1}$;
    - đoạn bên trái ghi "lịch sử $H_t$";
    - mũi tên từ ngoặc dưới tới ô "kỳ vọng $=v(S_{t+1})$?".
  - Dòng trực giác: "**Trực quan.** Phần sau chỉ phụ thuộc trạng thái kế thì giá trị tách được như lợi tức."
  - Cỡ khoảng 26 âm tiết, trần 30. Ký hiệu $H_t$ có nhãn ngay trên hình, nên `2-03` không còn dùng "lịch sử" trước khi được vẽ.
- **`2-02` mới, "Ví dụ: một bước từ Mát dưới $\pi_1$".**
  - Giữ cây và ba dòng tính.
  - Thay danh sách "ba việc" bằng ba nhãn đánh số trên `one-step-tree.svg`, mỗi nhãn ≤ 5 âm tiết nên không tính vào số đếm:
    - ① "tách lợi tức", đặt trên đường từ gốc tới lá;
    - ② "trung bình $\pi$, $p$", đặt cạnh hai tầng cạnh;
    - ③ "thay bằng $v(s')$", đặt dưới mỗi lá, kèm tam giác xám "tương lai" thu về số $3{,}5$ hoặc $2{,}5$.
  - Dòng "Nhắc lại:" viết $v_{\pi_1}(\mathrm M)=3{,}5$, $v_{\pi_1}(\mathrm N)=2{,}5$, $\gamma=\tfrac12$ (3 ký hiệu nội dòng).
- **Lợi ích.** Ba việc trở thành một quá trình được vẽ. Lý do của mạch có trên mặt trang. Trình tự vấn đề → trực giác → ví dụ được sửa.

### 2. Trả lại trực giác cho bổ đề và gắn nó vào ví dụ (`L03-2-03`)

- **Hình mới "hai lịch sử, một tương lai":**
  - hai lịch sử $(\mathrm M,\mathrm{nh},2,\mathrm M)$ và $(\mathrm N,\mathrm{ch},1,\mathrm M)$ cùng dồn về một nút M;
  - từ M đi ra một hình nón tương lai dùng chung, nhãn "cùng $p$, cùng $\pi_1$";
  - bên phải ghi "kỳ vọng $3{,}5$" cho cả hai.
- **Sửa chữ.** Đổi "Từ đó theo $\pi$:" thành "Từ bước này, theo $\pi$:" để hết chỗ hiểu là "do đó". Cách viết này không thêm ký hiệu, vẫn giữ 4 ký hiệu nội dòng.
- **Số đếm.** Khoảng 29, trần 30 vì trang có hình.
- **Lợi ích.** Đây là chỗ thụt lùi so với bản trước, và là bước then chốt của mục tiêu 1. Hình trả lời "vì sao lịch sử không thêm thông tin" và có dòng thay số cho bổ đề.

### 3. Nối hai hệ thức với định lý trên mặt trang (`L03-2-07`)

- **Câu nối:** "Thế hệ thức $q_\pi$ vào hệ thức $v_\pi$." Thêm 2 ký hiệu nội dòng, tổng 3; khoảng 38 âm tiết, trần 40. Ý này đang chỉ có ở ghi chú diễn giả, trái luật "ghi chú diễn giả không chứa ý mà mặt trang thiếu".
- **Nhãn trên dòng thay số.** Thêm `\underbrace{}_{(1)}` … `_{(4)}` vào ngoặc đầu của dòng thay số tại Nóng, để mỗi số mang nhãn chữ chứ không chỉ mang màu (NT25).
- **Dòng "Trực quan.".** Bỏ dòng này. Ý "gốc là trung bình các lá" chuyển sang trang sơ đồ cập nhật ở mục 4, nơi có hình. Âm tiết dành ra được dùng cho câu nối.

### 4. Tách `L03-2-09` thành hai trang và đặc tả sơ đồ (+1 trang)

`2-09` hiện có hai phần tử mới, phương trình cho $q_\pi$ và tên "sơ đồ cập nhật", trái luật "≤ 1 phần tử mới". Ngoại lệ "TB11" mà storyboard tự ghi không có trong danh sách luật cố định.

- **`2-09a` "Sơ đồ cập nhật (backup diagram)", đặt ngay sau `2-08`.**
  - Hình `backup-diagrams.svg`, nửa trái:
    - chú giải "○ trạng thái, ● cặp $(s,a)$";
    - tầng cạnh trên tô tím, nhãn (1); tầng cạnh dưới nhãn (2);
    - mỗi lá ghi "(3)+(4)";
    - mũi tên nhạt từ lá lên gốc, nhãn "giá trị đi lên".
  - Bên cạnh, bản thu nhỏ của cây ở Mát (`2-02`), nhãn "một bản trên xe đua".
  - Một dòng: "Gốc là trung bình các lá, trọng số (1)·(2)."
  - Cỡ khoảng 15 âm tiết.
- **`2-09b` "Hệ quả: phương trình Bellman cho $q_\pi$".**
  - Giữ công thức và `\underbrace`.
  - Dùng nửa phải của hình, nhãn tầng ghi (2) ở trên, (1) ở dưới, để thứ tự đảo hiện ra trên hình.
  - Thêm nhãn hình "$a'$: chính sách chọn ở bước sau", giải thích trọng số $\pi(a'\mid s')$.

### 5. Thêm trang "Vận dụng: chọn đều ở Nóng" (+1 trang, trước `L03-2-10`)

- **Câu nối:** "Chọn đều: các lá chưa có số." (7 âm tiết)
- **Hình:** sơ đồ cập nhật dựng cho Nóng dưới $\pi_{\mathrm{deu}}$:
  - hai cạnh hành động, mỗi cạnh $\tfrac12$;
  - nhánh chậm đi tới hai lá (M, $r=1$) và (N, $r=1$), mỗi lá $\tfrac12$;
  - nhánh nhanh đi tới lá (Q, $-10$) với xác suất $1$, ghi $v(\mathrm Q)=0$;
  - hai lá ghi "$v(\mathrm M)=?$" và "$v(\mathrm N)=?$", tô nổi.
- **Hiển thị:**
  $$v(\mathrm N)=\tfrac12\Bigl(\tfrac12\bigl[1+\tfrac12v(\mathrm M)\bigr]+\tfrac12\bigl[1+\tfrac12v(\mathrm N)\bigr]\Bigr)+\tfrac12\bigl(-10+\tfrac12\cdot0\bigr)=-4{,}5+\tfrac18v(\mathrm M)+\tfrac18v(\mathrm N)$$
  Số khớp với lời giải Bài tập 03.1(a) và với hàng Nóng của $r_{\pi_{\mathrm{deu}}}$, $\gamma P_{\pi_{\mathrm{deu}}}$.
- **Kết luận:** "ẩn ở cả hai vế; mỗi trạng thái một phương trình." Cỡ trang khoảng 20 âm tiết.
- **Vì sao chọn Nóng.** Câu hỏi `2-10` hỏi ở Mát bằng ký hiệu $x$, $y$, nên vẫn là một câu chuyển giao chứ không bị trả lời trước. Trang này có sẵn $v(\mathrm Q)=0$ và bước vận dụng còn thiếu; câu "ẩn ở hai vế" lên mặt trang cùng một phương trình làm chỗ dựa.
- **`2-10`.** Đổi câu nối ra thành "Hai trạng thái, hai phương trình, hai ẩn.", khớp với câu mở của mạch 3.

### 6. Tách nhãn dòng khỏi nhãn số hạng (`L03-2-08`)

- Đổi nhãn dòng `\quad(1)` … `(4)` thành ①–④, dùng chung với ba nhãn của cây ở `2-02`:
  - ① tách lợi tức;
  - ②, ③ hai tầng;
  - ④ thay bằng $v$.
- Lời giải sửa thành "dòng ④".
- Chú giải: "① tách lợi tức · ②, ③ hai tầng, Markov một bước", rồi hiện dần "④ Markov mọi bước sau, tính dừng".
- Như vậy bốn dòng chứng minh khớp đúng với ba việc đã vẽ, và không còn đụng với nhãn (1)–(4) của các số hạng.

### 7. Tinh chỉnh

- **`2-04`.**
  - Chú giải thêm "hành động đầu đã ấn định, không có (1)". Khoảng 36 âm tiết, trần 40.
  - Ở dòng "Dạng khác:", đặt `\underbrace{r(s,a)}_{(3)}` và `\underbrace{\gamma\sum p\,v}_{(4)}`, để $r(s,a)$ hiện ra là "(3) sau khi lấy trung bình".
- **`2-05`.** Ghi rõ $v(\mathrm Q)=0$ trong dòng "Nhanh ở Nóng" (3 ký hiệu nội dòng).
- **`2-06`.** Dòng "Trực quan." viết đủ: "Chính sách tất định chọn đúng một $q$: nhánh nhanh của cây ở Mát." Khoảng 31 âm tiết, trần 40.

### Mạch sau khi sửa (13 trang, 22 phút)

| Trang | Nội dung | Phút |
|---|---|---|
| `2-00` | tiêu đề | 0,5 |
| `2-01` | vấn đề và trực giác | 2 |
| `2-02` | ví dụ, cây có ba nhãn | 2,5 |
| `2-03` | bổ đề có hình | 2 |
| `2-04` | $q$ theo $v$ | 2 |
| `2-05` | ví dụ hành động chậm | 1,5 |
| `2-06` | $v$ theo $q$ | 1,5 |
| `2-07` | định lý | 2,5 |
| `2-08` | ý tưởng chứng minh | 2 |
| `2-09a` | sơ đồ cập nhật | 1 |
| `2-09b` | hệ quả cho $q_\pi$ | 1,5 |
| vận dụng | chọn đều ở Nóng | 2 |
| `2-10` | câu hỏi | 1 |

Deck lên 71/72. Nếu tác giả muốn giữ chỗ trống cho mạch khác, có một cách ít trang hơn (deck 70): không tách `2-09`, đặt trang vận dụng trước hệ quả và đặt tên "sơ đồ cập nhật" ngay trên hình của trang vận dụng.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch.**
  - `L03-2-01`: không nêu chọn đều, nên lý do của mạch nằm ở mạch 1.
  - `L03-2-10`: câu "hai vế cùng chứa giá trị chưa biết" không có phương trình làm chỗ dựa.
- **Hiểu trực quan thuật toán.**
  - `L03-2-03`: bước then chốt (thay bằng $v(s')$) chỉ có công thức; câu trực quan của bản trước đã mất.
  - Tầng chính sách luôn có trọng số 0 hoặc 1, chưa trang nào cho thấy phép trung bình theo $\pi$ thật sự.
- **Mạch dẫn dắt.**
  - Trong mạch: vấn đề còn mờ, ví dụ đứng trước trực giác (`2-01`/`2-02`), thiếu vận dụng.
  - `2-06` → `2-07`: phép ghép không có câu nối trên mặt trang.
  - `2-09` có hai phần tử mới.
  - Toàn bài: `L03-1-07` vẫn chen giữa ví dụ và ứng dụng.
- **Trực quan hóa.**
  - `2-02`: ba việc là một quá trình nhưng viết bằng chữ.
  - `2-03`: cấu trúc "lịch sử → tương lai" không có hình.
  - `2-07`: câu "Trực quan." trỏ tới một hình ở xa.
  - `backup-diagrams.svg`: không đặc tả ký hiệu nút, nhãn tầng, chiều cập nhật.
- **Liên kết ví dụ–toán.**
  - Công thức trung tâm `2-07` đã nối đủ.
  - Còn lại: `2-03` không có số; `2-09` không có dòng thay số; `2-04` có $r(s,a)$ chưa được nhắc và thiếu (1) mà không có lý do.
- **Cân bằng trực giác–chứng minh.**
  - `2-03`: bổ đề không có trực giác, cũng không có ý tưởng chứng minh trên mặt trang.
  - `2-08`: nhãn dòng trùng nhãn số hạng.
- **Từ lý thuyết đến thuật toán.** Mặt trang mạch 2 chưa cho thấy "mỗi trạng thái một phương trình, ẩn ở hai vế" trên một chính sách chưa biết giá trị. Đây là tính chất sinh ra phép giải hệ ở mạch 3 và mạch 4.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn một chỗ cần tác giả chọn, không tính điểm: trang vận dụng ở mục 5 trùng nửa Nóng của Bài tập 03.1(a). Có hai cách:
- giữ Nóng trên deck và sửa đề 03.1(a) thành "viết phương trình tại Mát";
- giữ nguyên đề và coi trang vận dụng là một bước làm mẫu.

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: câu nối "hệ thức đúng cho mọi chính sách" cho thấy vì sao cần, nhưng lý do chọn đều phải lấy từ mạch 1, và đích "ẩn ở hai vế" ở `2-10` chưa có phương trình làm chỗ dựa. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: ba việc kể được bằng lời và khớp cây, nhưng bước then chốt ở `2-03` chỉ có công thức, không có trực giác hay hình. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: bài tổng hợp và câu hỏi `2-10` đã sửa, nhưng còn ba chỗ lệch trình tự (vấn đề, thứ tự trực giác–ví dụ, vận dụng) và phép ghép ở `2-07` thiếu câu nối. |
| Trực quan hóa | 8 | Mốc 8: cây một bước và dòng thời gian mang ý chính, nhưng ba việc ở `2-02` và cấu trúc lịch sử ở `2-03` vẫn bằng chữ, sơ đồ cập nhật chưa được đặc tả. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: công thức trung tâm `2-07` có dòng thay số qua đủ bốn nhãn và `2-06` đã rõ, còn `2-03`, `2-09` không có số và $r(s,a)$ ở `2-04` chưa được nhắc. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: định lý có cả trực giác lẫn ý tưởng chứng minh, nhưng bổ đề `2-03` mất trực giác và không có ý tưởng chứng minh trên mặt trang. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: `2-04` dẫn được tới `TÍNH-Q` và câu nối ra có nhắc ẩn ở hai vế, nhưng tính chất "mỗi trạng thái một phương trình" chưa được làm trên một chính sách chưa biết giá trị. |
