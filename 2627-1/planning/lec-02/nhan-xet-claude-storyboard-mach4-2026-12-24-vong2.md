# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Lợi tức chiết khấu", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-02/storyboard.md` tại `b3a850d` cộng thay đổi chưa commit; 14 trang (L02-4-01, L02-4-02, L02-4-03, L02-4-04, L02-4-05, L02-4-06, L02-4-07, L02-4-08, L02-4-00, L02-05-00, L02-05-10, L02-05-12, L02-05-03, L02-05-16).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach4-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,86).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Lợi tức chiết khấu", Bài 02: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài khái niệm này, theo các điểm sau:
- Bài không có thuật toán chính.
- Mạch mở đầu nêu bài toán, ví dụ chung (xe đua) và ứng dụng thực tế có nguồn.
- Các mạch khái niệm đi theo vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra.
- Mỗi mạch nội dung có một "Câu hỏi:".
- Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối.
- $v_\pi$, $q_\pi$ tính không qua phương trình Bellman, vì phương trình này thuộc Bài 03.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-4-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Rà soát storyboard mạch 4 "Lợi tức chiết khấu", bản sau chỉnh sửa (Bài 02, `L02-4-00` … `L02-4-08`)

Mục kể lại dưới đây chỉ dùng mục "Mặt trang" và mô tả hình dự kiến trong `storyboard-mach.md`. Bản này đã ghi thành phần, số và nhãn của từng hình, nên không phải lấy mô tả hình từ ghi chú bài giảng như lần trước.

---

## Kể lại như sinh viên

### 1. Ý đồ của mạch

Lượt không dừng thì tổng phần thưởng tăng mãi. Ví dụ xe lái chậm mãi nhận 1 mỗi bước, nên tổng là 1, 2, 3, … mà không dừng ở số nào. Hai cách lái cùng cho ∞ thì không so được với nhau. Mạch nhân phần thưởng đến sau $k$ bước chờ với $\gamma^k$, nên tổng hữu hạn: lái chậm mãi với $\gamma=\tfrac12$ cho tổng 2. Mạch đi tiếp theo thứ tự sau:
- dùng trạng thái hấp thụ để viết một công thức chung cho cả lượt có dừng;
- xem $\gamma$ quyết định nhìn xa đến đâu;
- rút ra hệ thức truy hồi và chặn;
- tính ngược $G_0=1{,}75$ trên quỹ đạo mẫu;
- đọc $\gamma^k$ như xác suất còn chạy;
- kết bằng câu hỏi với $\gamma=0$ và ý "quỹ đạo khác cho lợi tức khác".

**Không rút ra được từ trang chiếu (`L02-4-01`):** cách lái thứ hai cũng cho tổng vô hạn. Trang nói "không so được hai cách lái" nhưng bảng chỉ có một cách lái. Sinh viên phải tự nhớ câu hỏi ở mạch mở đầu, nơi có hai cách lái không dừng.

### 2. Các phương pháp

Bài không có thuật toán. Mạch có bốn cách làm: chiết khấu, trạng thái hấp thụ, tính ngược, và cách đọc xác suất.

**a) Chiết khấu (`L02-4-01`, `-02`, `-04`)**
- **Ý tưởng:** phần thưởng càng đến muộn thì trọng số càng nhỏ; mỗi bước chờ, trọng số nhân thêm $\gamma$.
- **Các bước:**
  - lấy phần thưởng kế tiếp với trọng số 1;
  - phần thưởng sau một bước nhân $\gamma$, sau hai bước nhân $\gamma^2$, …;
  - cộng tất cả.
- **Vì sao giải được vấn đề:**
  - Bảng `-01` cho thấy tổng có trọng số dừng ở 2.
  - Hình `-04` cho thấy tổng các cột hữu hạn (1, 2, 10) khi $\gamma<1$.
- **Khác cách cộng đều:** cộng đều cho tổng tiến tới ∞ (hàng "tổng" của bảng `-01`).
- **Chỗ phải đoán:**
  - **Không rút ra được (`L02-4-02`):** $T$ là gì. Display thứ hai dùng $T=\infty$, nhưng $T$ đặt ở mạch 2 và chỉ được nhắc lại ở hình `-03`, tức là sau khi đã dùng.
  - **Không rút ra được (`L02-4-04`):** vì sao "tổng = 10". Hình chỉ vẽ $k=0\dots7$, và tám cột của $\gamma=0{,}9$ cộng lại chỉ khoảng 5,7. Ngược lại, với $\gamma=\tfrac12$ thì tám cột cộng được ≈ 1,99, nên nhãn "tổng = 2" vẫn khớp.
  - Chữ $t$ ("tính từ bước $t$") không được nói, nhưng đoán được.

**b) Trạng thái hấp thụ (`L02-4-03`)**
- **Ý tưởng:** coi trạng thái kết thúc là ô tự quay về chính nó với phần thưởng 0. Khi đó lượt có dừng cũng thành một dãy vô hạn.
- **Các bước:** sau bước $T$, dãy phần thưởng nối thêm 0, 0, 0, …, còn công thức tổng tới ∞ giữ nguyên.
- **Vì sao giải được vấn đề:** thêm các số 0 không đổi tổng, nên một công thức dùng được cho cả hai dòng thời gian của hình.
- **Khác cách trước:** không cần một công thức riêng cộng tới $T$.
- **Chỗ phải đoán:**
  - $G_T=0$ chỉ xuất hiện ở `-05`. Sinh viên phải tự suy ra rằng từ $T$ trở đi mọi phần thưởng bằng 0.
  - Mặt trang không nói vì sao hình có dòng "lượt không dừng" đặt cạnh dòng "dừng ở T = 4".

**c) Tính ngược (`L02-4-05`, `-06`)**
- **Ý tưởng:** lợi tức từ một bước bằng phần thưởng kế cộng $\gamma$ lần lợi tức từ bước sau.
- **Các bước:**
  - đặt lợi tức ở bước cuối bằng 0;
  - lùi một bước: nhân kết quả vừa có với ½, cộng phần thưởng của bước đó;
  - lặp lại tới bước 0, được dãy −10, −3, −0,5, 1,75.
- **Vì sao đúng:** trong display (a), rút $\gamma$ ra khỏi phần sau phần thưởng kế thì phần trong ngoặc chính là lợi tức từ bước sau.
- **Khác cách cộng chuỗi:** mỗi bước chỉ một phép nhân và một phép cộng. Dòng "Cách khác:" cộng trực tiếp ra cùng 1,75.
- **Chỗ phải đoán (`L02-4-05`):** dòng "Trực quan. $1{,}875=1+\tfrac12\cdot1{,}75$".
  - Trong bảng `-01`, số 1,75 là tổng ba số hạng tính từ bước 0, không phải lợi tức tính từ bước 1.
  - Đẳng thức khớp với hệ thức truy hồi chỉ vì phần thưởng không đổi.
  - Sinh viên dễ đọc nhầm thành "tổng mới tính từ tổng cũ", tức là cộng xuôi.

**d) Trọng số $\gamma^k$ như xác suất còn chạy (`L02-4-07`)**
- **Ý tưởng:** mỗi bước, quá trình dừng với xác suất $1-\gamma$, nên còn chạy tới bước $k$ với xác suất $\gamma^k$. Hình có ghi 1, γ, γ², γ³.
- **Không rút ra được (`L02-4-07`):** vì sao "tổng trung bình đến lúc dừng là 2". Hai mắt xích không có trên trang:
  - phần thưởng ở bước $k$ chỉ được nhận nếu còn chạy, nên trung bình của tổng bằng tổng của (xác suất × phần thưởng), tức là $1+\tfrac12+\tfrac14+\cdots$;
  - "tổng" ở đây là tổng không chiết khấu.
- **Không rút ra được (`L02-4-07`):** cách đọc này phục vụ việc gì trong mạch. Sau trang này không trang nào dùng tới nó.

### 3. Các công thức chính

**$G_t=\sum_k\gamma^kR_{t+k+1}$ (`L02-4-02`)**
- (1) $\gamma^k$ là trọng số: mỗi bước chờ nhân thêm $\gamma$ (dòng "Trực quan.").
- (2) $R_{t+k+1}$ là phần thưởng đến sau $k$ bước chờ.
- Tổng gộp cả quỹ đạo thành một số, để so được các cách lái (câu nối `-01`).
- Dòng thay số: $1+\tfrac12+\tfrac14+\cdots=2$.
- $t$ không được giải thích, nhưng đoán được.

**$\gamma\in[0,1]$, $T=\infty\Rightarrow\gamma<1$ (`L02-4-02`)**
- Lý do của $\gamma<1$ đọc được từ hàng "tổng → ∞" ở `-01`.
- **$T$: không rút ra được** ở trang này.

**$R_k=0\ (k>T)$ (`L02-4-03`):** phần thưởng sau khi kết thúc bằng 0, ứng với các ô xám trong hình. Đủ để kể lại.

**$G_t=R_{t+1}+\gamma G_{t+1}$, $G_T=0$ (`L02-4-05`)**
- (1) là thưởng kế; (2) là lợi tức sau, nhân $\gamma$ vì phải chờ một bước.
- $G_T=0$ là điểm xuất phát của tính ngược.
- Dòng thay số: bảng `-06`. Đủ để kể lại.

**$\lvert G_t\rvert\le R_{\max}(1+\gamma+\cdots)=R_{\max}/(1-\gamma)$ (`L02-4-05`)**
- $R_{\max}$: phải đoán là chặn của $\lvert R\rvert$, vì trang chỉ ghi "phần thưởng bị chặn".
- $(1+\gamma+\gamma^2+\cdots)$ là "tổng cột" của hình `-04`, nhưng trang không nói ra.
- Con số 10 đến từ phần thưởng −10 (thấy ở hình `-03`). Phép $10/(1-\tfrac12)=20$ không được viết ra.

---

## Đề xuất lần trước: đã thực hiện đến đâu

| Đề xuất v1 | Trạng thái | Đánh giá |
|---|---|---|
| Chuyển trạng thái hấp thụ lên ngay sau định nghĩa | Đã làm (`-03`) | Tốt: trang này nay đến trước lần đầu dùng $G_T=0$. Còn thiếu dòng nói thẳng $G_T=0$ (xem góp ý `-03`). |
| `-01`: câu nối nhắc $T=\infty$ | **Chưa làm** | $T$ vẫn chưa được nhắc lại ở `-02`. |
| `-01`: "Tổng vô hạn không so được hai cách lái" | Đã làm | Ý đồ đã lên mặt trang, nhưng bảng chỉ có một cách lái. |
| `-01`: bảng nhiều hàng, đặt $k$ | Đã làm | Tốt: hàng "bước $k$" bỏ chỗ lệch giữa $n$ và $k$. |
| `-02`: dòng thay số và "Trực quan." bước chờ | Đã làm | Tốt. "Trực quan." còn đứng sau công thức. |
| `-04`: số khớp hình ($0{,}9^7\approx0{,}48$) | Đã làm | Tốt. |
| `-04`: nhãn "tổng = 1, 2, 10" | Đã làm, **sinh lỗi mới** | Hình vẽ $k\le7$, nên "tổng = 10" không khớp tổng các cột đã vẽ (≈ 5,7). |
| `-05`: display (a) có `\underbrace` và $G_T=0$; display (b) chứa chuỗi trọng số | Đã làm | Tốt: phát biểu và dòng chứng minh nằm trong cùng display. Chưa nói chuỗi trong (b) là "tổng cột". |
| `-05`: "Trực quan." trên số của bảng `-01` | Đã làm, chưa tốt | Dòng là fragment đặt sau mệnh đề, và dùng tổng riêng (chỗ phải đoán ở mục 2c). |
| `-05`: đường tính ra số 20 | Một phần | Có $R_{\max}=10$ và 20, thiếu phép $10/(1-\tfrac12)$. |
| `-06`: dải hình đi ngược, "Cách khác:", rút "Diễn giải:", dòng $[-20,20]$ | Đã làm | Tốt. Hàng $G$ của hình và cột cuối của bảng lặp nhau (xem góp ý `-06`). |
| `-07`: bỏ mục lặp, vẽ quá trình dừng, đổi tiêu đề, đưa "Lãi suất" về ghi chú | Đã làm | Tốt. Dòng "tổng trung bình … là 2" còn thiếu mắt xích. |
| `-08`: đổi câu nối | Đã làm | Chưa thêm lý do "Mát–nhanh có thể ở lại Mát". |
| Ghi nội dung hình dự kiến vào storyboard | Đã làm | Rất tốt. Nhờ đó thấy ngay chỗ lệch "tổng = 10". |
| Mệnh đề (a), (b) là một phần tử mới | Điều phối viên đã chốt | Không còn là điểm trừ. |

---

## Kiểm trình tự NT-RL-14 (bài khái niệm)

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt: không listing, không chạy tay; `data-mach="khai-niem"`. |
| Mở đầu: bài toán, ví dụ xe đua, ứng dụng có nguồn | Đạt theo `storyboard-chung.md`: `L02-1-05`, `L02-1-06`, `L02-1-07` (Szepesvári 2010), `L02-1-08` (Gymnasium). |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Lệch ở ba chỗ, nhẹ hơn v1 (xem bên dưới). |
| Có "Câu hỏi:" | Đạt: `L02-4-08`. |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt ngoài mạch này (cuối mạch 6). `storyboard-chung.md` tự mâu thuẫn về mã trang: dòng "Số bài tập" ghi đề `L02-6-11`, lời giải `L02-6-12`; bảng ánh xạ ghi `L02-6-12`, `L02-6-13`. |
| $v_\pi$, $q_\pi$ không qua Bellman | Đạt: (a) nói về một quỹ đạo tất định. Lưu ý cho `-07`: con số 2 phải đến từ cộng $\sum\gamma^k\cdot1$, không giảng bằng "$G=1+\tfrac12G$ theo kỳ vọng". |

**Chỗ lệch trình tự (điểm trừ "Mạch dẫn dắt"):**

1. **`L02-4-02`:** trực giác của định nghĩa ("Trực quan. Chờ thêm một bước, nhân thêm $\gamma$") đặt sau công thức.
2. **`L02-4-05`:** trực giác cho (a) là fragment đặt sau phát biểu.
3. **`L02-4-07`:** một khái niệm mới (đọc trọng số như xác suất) xuất hiện sau phần vận dụng `-06`. Nó mở một chu trình con chỉ có phát biểu và dòng thay số, không có vận dụng hay kiểm tra. Nó cũng chen giữa quỹ đạo mẫu (`-06`) và câu hỏi về chính quỹ đạo đó (`-08`).

**Chỗ chuyển thiếu lý do:**
- `-08`: câu nối "quỹ đạo khác cho lợi tức khác" nói về một quỹ đạo khác mà không trang nào vẽ.
- `-03`: câu nối "Quỹ đạo mẫu dừng ở bước 4" nêu một sự kiện mà không nói nó gây vấn đề gì.

---

## Góp ý theo trang (trước hết là những chỗ "không rút ra được")

### Thứ tự đề xuất (giữ 9 trang)

`-00` → `-01` → `-02` → `-03` → `-04` → **`-07`** → `-05` → `-06` → `-08`

- Hình `-07` có chiều cao ô bằng chiều cao cột của hình `-04`. Đặt liền nhau thì sinh viên thấy ngay cùng một dãy trọng số được đọc theo hai cách.
- `-07` trở thành trực giác thứ hai cho phần (b), đứng trước phát biểu.
- `-06` → `-08` liền nhau trên cùng quỹ đạo mẫu, nên câu hỏi $\gamma=0$ hỏi đúng quỹ đạo vừa tính.
- Mã trang và các bảng của `storyboard-chung.md` đổi theo.

### `L02-4-01`: nhắc $T$ và cho "hai cách lái" có cơ sở
- Câu nối mới: "Lượt không dừng ($T=\infty$): mọi cách lái đều cho tổng vô hạn." Trên xe đua, mọi phần thưởng trước Quá nhiệt đều ≥ 1, nên câu này đúng.
- Giữ một dòng ngắn: "Không so được hai cách lái."
- Ước tính số đếm ≈ 38/40, 3 ký hiệu nội dòng. Câu nối này nhắc $T$ ngay trước display ở `-02`, nên bỏ được chỗ "không rút ra được" ở `-02`.

### `L02-4-02`: đổi chỗ, không tốn chữ
- Đưa dòng "**Trực quan.** Chờ thêm một bước, trọng số nhân thêm $\tB\gamma$." lên trước "**Định nghĩa.**" để sửa lệch trình tự 1.
- Tùy chọn: dòng thay số ghi "Lái chậm mãi từ $t=0$, $\tB\gamma=\tfrac12$: …". Dòng này cho $t$ một nghĩa; ≈ 38/40, 4 ký hiệu nội dòng.

### `L02-4-03`: nói thẳng $G_T=0$ và lý do có hai dòng thời gian
- Display: $$\tA{R_k}=0\ \ (k>T)\ \Rightarrow\ G_T=0$$ Có thể giữ display tổng ở trên, vì trần là 2 công thức hiển thị.
- Câu nối: "Quỹ đạo mẫu dừng ở $T=4$." Câu này nhắc $T$ và tránh cụm "bước 4" mà quy ước markup của `storyboard-chung.md` không cho.
- Hình: thêm nhãn bên phải hai dòng "cả hai: dãy vô hạn" (5 âm tiết, không tính).

### `L02-4-04`: sửa chỗ lệch giữa hình và nhãn "tổng"
- Thêm "⋯ →∞" ở cuối trục, có thể vẽ vài cột mờ $k=8,9,\dots$.
- Đổi nhãn thành "tổng tới ∞ = 1 / 2 / 10".
- Nếu muốn nhãn khớp đúng các cột đã vẽ, ghi thêm "8 cột: 5,7" cho $\gamma=0{,}9$.
- Tùy chọn: ghi "0,008" trên cột $k=7$ của $\gamma=\tfrac12$, đối diện "0,48". Cặp số này cho thấy cùng một bước nhưng hai trọng số chênh 60 lần.

### `L02-4-05`: trực giác đặt trước, tránh tổng riêng, nối với tổng cột
- **Đổi dòng trực quan** và đặt nó trước "**Mệnh đề.**" (không fragment): "**Trực quan.** Lái chậm mãi: $G_0=1+\tfrac12G_1=1+\tfrac12\cdot2$."
  - Từ bước 1, dãy phần thưởng vẫn là 1, 1, …, nên $G_1=G_0=2$.
  - Đây là lợi tức thật của một quỹ đạo tất định, không phải tổng riêng, và không phải kỳ vọng.
- **Đưa giả thiết vào display (b):** $$\lvert\tA{R_k}\rvert\le R_{\max}\ \Rightarrow\ \lvert G_t\rvert\le R_{\max}\underbrace{(1+\tB\gamma+\tB{\gamma^2}+\cdots)}_{(3)}=\frac{R_{\max}}{1-\tB\gamma}$$
  - Dòng chữ còn "(b) Nếu $\tB\gamma<1$:", bỏ được cụm "phần thưởng bị chặn".
  - Chú giải thêm "(3) tổng cột", nối thẳng sang hình `-04`.
- **"Ý nghĩa:"** đổi thành "xe đua: $R_{\max}=10$, $\lvert G_t\rvert\le10/(1-\tfrac12)=20$". Dòng này cho đường tính ra số 20.
- Ước tính ≈ 38/40, 4 ký hiệu nội dòng.

### `L02-4-06`: gộp hình với bảng, chuẩn bị cho câu nối `-08`
- Hình và bảng đang lặp nhau: hàng $G$ của hình và cột cuối của bảng cùng ghi $G_t$. Một trang có hình, bảng năm dòng và ba dòng chữ là quá chật.
- Đề xuất xoay bảng thành bảng ngang, các cột $t=4,3,\dots,0$ đặt thẳng dưới các trạng thái của dải quỹ đạo:
  - mỗi cột ghi $R_{t+1}$ và phép tính, hiện dần từ phải sang trái;
  - mũi tên lùi đổi nhãn thành "×½ rồi +R" để rõ thứ tự phép tính.
- Thêm ở bước đầu một nhánh nét đứt mờ "ở lại M, ½". Nhánh này vẽ ra "quỹ đạo khác" mà `-08` nhắc tới, không tốn âm tiết.

### `L02-4-07`: thêm mắt xích "trung bình = lợi tức"
Mặt trang đề xuất (≈ 28/30, 2 ký hiệu nội dòng):
- "Thưởng được nhận với xác suất bằng trọng số của nó."
- "Trung bình tổng thưởng đến lúc dừng bằng lợi tức chiết khấu."
- "Lái chậm mãi, $\tB\gamma=\tfrac12$: $1+\tfrac12+\tfrac14+\cdots=2$."

Hình:
- Thêm dưới mỗi ô một hàng "thưởng nhận: 1, 1, 1, 1", để thấy trung bình = Σ xác suất × thưởng.
- Cho các mũi tên "dừng 1−γ" đổ vào một ô xám "Q, thưởng 0" như hình `-03`, để "dừng" gắn với trạng thái hấp thụ.
- Nhãn "dừng 1−γ" đã có trong hình, nên dòng chữ "Mỗi bước dừng với xác suất $1-\gamma$" bỏ được.

### `L02-4-08`: lời giải chặn đúng hiểu nhầm (A)
- Lời giải đổi thành "(B): $G_0=\gamma^0\tA{R_1}=2$, các thưởng sau nhân 0." Dòng này nói lý do vì sao không phải 0; ≈ 38/40, 4 ký hiệu nội dòng.
- Câu nối giữ nguyên. Nó có cơ sở khi `-06` có nhánh nét đứt.

### Nhỏ (nhất quán với `storyboard-chung.md`)
- Bảng mạch, cột "Chức năng" của mạch 4, còn xếp "trạng thái hấp thụ" ở cuối.
- Bảng màu ghi "$\gamma$ không màu ở `L02-4-04`", nhưng `-04` và `-07` dùng `\tB`.
- Bảng ký hiệu thiếu dòng nhắc lại $T$ ở mạch 4.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn hai điểm để tác giả quyết:

1. **Vị trí `L02-4-07`.** Đặt ở cuối mạch, trang này là cầu sang "trung bình" của mạch 5. Chuyển lên sau `-04` thì hết lệch trình tự, và `-06` đi liền `-08`. Người rà đề xuất chuyển lên.
2. **Câu hỏi `-08` (tùy chọn).** Đáp án $\gamma=0$ đã được nói thẳng ở `-04` ("chỉ tính phần thưởng kế"). Câu hỏi với $\gamma=1$ trên quỹ đạo mẫu, đáp án $G_0=2+1+2-10=-5$, sẽ kiểm một phân biệt khác: lượt hữu hạn thì $\gamma=1$ vẫn dùng được. Câu này có các phương án (A) −5, (B) 1,75, (C) không xác định.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: lý do "không so được" đã có ở `-01` và trạm dừng `-08` có cầu sang mạch sau, nhưng "hai cách lái" dựa vào mạch mở đầu và $T$ ở `-02` chưa được nhắc. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: tính ngược kể lại được từng bước và lý do; còn phải đoán $G_T=0$ ở `-03` và mắt xích "trung bình = lợi tức" ở `-07`. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy mạch thêm một bước; còn ba chỗ lệch trình tự (`-02`, `-05` trực giác sau phát biểu; `-07` sau vận dụng) và câu nối `-08` thiếu lý do. |
| Trực quan hóa | 8 | Mốc 8: bốn hình mang ý chính, nhưng nhãn "tổng = 10" ở `-04` không khớp các cột đã vẽ, và hình với bảng ở `-06` lặp nhau. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức có dòng thay số; $T$, $R_{\max}$ và "tổng cột" trong (b) chưa có nghĩa trên trang, phép $10/(1-\tfrac12)$ chưa viết. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: (a), (b) có dòng chứng minh trong display và có trực giác; trực giác của (a) dùng tổng riêng dễ đọc nhầm, cách đọc xác suất ở `-07` thiếu lý do. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng của bảng tính ngược gắn với (a), dòng khởi đầu gắn với $G_T=0$, phần kiểm lại gắn với định nghĩa và (b); góp ý còn lại chỉ là tinh chỉnh. |
