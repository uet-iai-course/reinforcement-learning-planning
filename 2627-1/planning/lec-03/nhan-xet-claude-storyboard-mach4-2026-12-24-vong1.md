# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Đánh giá chính sách bằng giải hệ", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `8fe9873` cộng thay đổi chưa commit; 13 trang (L03-3-08, L03-4-00, L03-4-01, L03-4-09, L03-4-02, L03-4-03, L03-4-05, L03-4-06, L03-4-07, L03-4-08, L03-3-09, L03-4-04, L03-1-05).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 7,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Đánh giá chính sách bằng giải hệ", Bài 03: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-4-01). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo rà soát storyboard mạch 4 "Đánh giá chính sách bằng giải hệ" (Bài 03)

Tôi đã đọc `storyboard-mach.md`, `storyboard-chung.md` (trình tự NT-RL-14, bản đồ mạch) và các mục 1, 3, 4 của `ghi-chu.md`. Mọi số trên mặt trang tôi đã tính lại bằng phân số và đều đúng: $v_{\pi_{\mathrm{nh}}}=(-\tfrac23;-10)$, phần dư bằng 0, bốn giá trị $q$, và $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$.

---

## Kể lại như sinh viên

*(Chỉ dựa trên mục "Mặt trang" và hình dự kiến của `L03-4-00` … `L03-4-09`.)*

### 1. Ý đồ của mạch

Mạch này lấy "ba việc của mạch trước" (`L03-4-01`) và đóng thành một thuật toán có bốn hàm con. Thuật toán nhận hàm động lực và chính sách, trả về giá trị trạng thái và giá trị hành động. Mạch chạy thử thuật toán trên chính sách luôn nhanh, nêu điểm cần lưu ý khi cài đặt và chi phí. Mạch kết thúc ở câu "Đánh giá được từng chính sách; cần so sánh để chọn" (`L03-4-09`).

- **Không rút ra được từ trang chiếu (`L03-4-00`, `L03-4-01`):** vì sao cần một thủ tục chung. Mặt trang không nói rằng mạch trước chỉ giải tay một hệ $2\times2$, còn ở đây cần cho MDP hữu hạn bất kỳ, với $n$ lớn. Câu "Ba việc của mạch trước" cũng không nêu ba việc đó là gì.
- Kết quả quan trọng nhất là chọn đều có giá trị, điền vào ô "?" của bảng đầu bài. Kết quả này nằm ở dòng hiện dần cuối trang Cài đặt (`L03-4-06`), nên sinh viên dễ bỏ qua rằng câu hỏi mở đầu của bài đã được trả lời ở đây.

### 2. Thuật toán `ĐÁNH-GIÁ-GIẢI-HỆ`

**Ý tưởng trong một câu.** Từ hàm động lực và chính sách, lập một hệ tuyến tính, giải hệ một lần, kiểm lại nghiệm, rồi suy ra giá trị hành động.

**Các bước kể bằng lời** (kể được từ listing `L03-4-01`, `L03-4-02` và vết chạy `L03-4-03` … `L03-4-05`):
- **`LẬP-HỆ`.** Bắt đầu với ma trận và vector toàn số 0. Với mỗi trạng thái, mỗi hành động chính sách có thể chọn và mỗi phản hồi có thể xảy ra, lấy trọng số = xác suất chọn hành động × xác suất phản hồi. Cộng trọng số × phần thưởng vào phần thưởng của trạng thái đó. Nếu trạng thái kế không phải trạng thái kết thúc, cộng trọng số vào ô (trạng thái này, trạng thái kế). Cuối cùng, nếu có hàng nào tổng lớn hơn 1 thì báo lỗi.
- **`GIẢI-TUYẾN-TÍNH`.** Lấy ma trận đơn vị trừ $\gamma$ lần ma trận chuyển, rồi giải hệ bằng khử Gauss, không tính nghịch đảo.
- **`KIỂM-PHẦN-DƯ`.** Thế nghiệm ngược vào phương trình và đo độ lệch lớn nhất. Nếu độ lệch vượt dung sai thì báo sai số làm tròn lớn.
- **`TÍNH-Q`.** Với mỗi cặp (trạng thái, hành động), lấy trung bình theo các phản hồi của phần thưởng cộng $\gamma$ lần giá trị trạng thái kế. Trạng thái kết thúc có giá trị 0.

**Vì sao thuật toán giải được bài toán.** Chỉ có một dòng: "Bảo đảm: với $\gamma<1$, nghiệm là $v_\pi$ trừ sai số làm tròn" (`L03-4-07`), cùng việc kết quả khớp phép liệt kê của Bài 02 (`L03-4-04`). Những chỗ sau **không rút ra được từ trang chiếu**:
- `L03-4-01`: vì sao phải kiểm "tổng hàng > 1 + η", và điều kiện này phục vụ tính chất nào.
- `L03-4-01`: vì sao trọng số là *tích* của xác suất chọn và xác suất phản hồi. Vết chạy dùng chính sách tất định, nên trọng số luôn bằng xác suất phản hồi và phép nhân với $\pi(a\mid s)$ không bao giờ hiện ra.
- `L03-4-02`: vì sao giải bằng khử Gauss mà không lập nghịch đảo. Trang ý tưởng ở mạch 3 (`L03-3-08`) lại giải bằng nghịch đảo $2\times2$, nên sinh viên thấy hai trang mâu thuẫn mà không có lý do.
- `L03-4-02`: vì sao dung sai nhân với $\max(1,\lVert r\rVert_\infty)$.
- `L03-4-01`, `L03-4-02`: `TÍNH-Q` dùng để làm gì. Sinh viên chỉ đoán được khi đọc tới dòng diễn giải ở `L03-4-05`.

**Khác phương pháp trước ở đâu.** Phép liệt kê của Bài 02 là một mẹo riêng cho từng chính sách. Phép giải tay ở `L03-3-08` dùng nghịch đảo. **Không rút ra được từ trang chiếu (`L03-4-01`, `L03-4-02`)**: trang chỉ ghi "khớp phép liệt kê của Bài 02", không nói thủ tục mới dùng được cho mọi chính sách, và không nói vì sao bỏ nghịch đảo.

### 3. Các công thức chính

Mạch 4 không có công thức hiển thị. Các công thức chính nằm trong listing.

| Công thức | Thành phần, kể bằng lời | Chỗ thiếu |
|---|---|---|
| $w\leftarrow\pi(a\mid s_i)\,p(s',\rho\mid s_i,a)$ | Xác suất để từ $s_i$ vừa chọn $a$ vừa nhận phản hồi $(s',\rho)$. $w\rho$ được cộng vào $r_i$; $w$ được cộng vào $P_{ij}$. | Vết `L03-4-03` chỉ có $\pi=1$, nên vai trò của $\pi(a\mid s_i)$ **không rút ra được từ trang chiếu**. |
| $A=I-\gamma P$, giải $Av=r$ | $r$ là thưởng một bước, $\gamma P v$ là giá trị bước sau đã chiết khấu. Chuyển vế thì ra hệ. | Vì sao $A$ khả nghịch: chỉ có "Bảo đảm" ở `L03-4-07`, không dẫn tới định lý ở mạch 3. |
| $e=\lVert v-r-\gamma Pv\rVert_\infty$ | Độ lệch lớn nhất giữa hai vế của phương trình, đo sai số làm tròn. | Ký hiệu $\lVert\cdot\rVert_\infty$ không được nhắc lại trong mạch 4. Hạng tử $\max(1,\lVert r\rVert_\infty)$ **không rút ra được từ trang chiếu** (`L03-4-02`). |
| $q(s,a)=\sum p\,[\rho+\gamma v(s')]$ | Ấn định hành động đầu, rồi lấy trung bình của thưởng cộng giá trị kế đã chiết khấu. | Ở `L03-4-04` và `L03-4-05`, số $-\tfrac13-5$ không có đường tính: thiếu bước $\tfrac12\cdot(-\tfrac23)+\tfrac12\cdot(-10)$. |
| $\tfrac23n^3$ phép tính, $n^2$ ô nhớ | Thời gian và bộ nhớ của khử Gauss. | Đọc được; nguồn của hằng số $\tfrac23$ không cần cho sinh viên. |

---

## Kiểm trình tự NT-RL-14 cho Bài 03 (mười bước)

| Bước | Nơi trên deck | Nhận xét |
|---|---|---|
| 1. Bài toán, giới hạn của Bài 02 | `L03-1-05` (bảng cách tính của Bài 02, ô "?" của chọn đều) | Đạt. Ô "?" được đóng ở `L03-4-06`. |
| 2. Ví dụ chung | `L03-1-06` (xe đua, năm chính sách) | Đạt. Chỉ một ví dụ chung, một cách tham số hóa ($\gamma=\tfrac12$). |
| 3. Ứng dụng có nguồn | `L03-1-08` (tồn kho, Szepesvári 2010; backgammon và AlphaZero, Bertsekas 2020) | Đạt. |
| 4. Tính chất | Mạch 2, 3 | Đạt. Không định nghĩa lại $v_\pi$, $q_\pi$. Bảng TB27 ở `storyboard-chung.md` ghi thứ tự "định nghĩa → kết quả → ví dụ", khác thứ tự đã yêu cầu ("ví dụ có số → phát biểu"). Mạch 2, 3, 5 có ví dụ đặt trước kết quả. Ở mạch 6, ví dụ có số (`L03-6-07`, `L03-6-08`) nằm sau phát biểu; cần kiểm ở storyboard mạch 6 (không chấm ở đây). |
| 5. Ý tưởng, một cập nhật tính tay | `L03-3-08` (mạch 3, nghịch đảo $2\times2$) | Có, nhưng nằm ngoài mạch thuật toán và dùng nghịch đảo, trái với listing ngay sau. |
| 6. Listing và chạy tay hiện dần | `L03-4-01`, `L03-4-02`; `L03-4-03` … `L03-4-05` | Đạt về vị trí. Listing chia hàm con có tên; vết chạy hiện từng dòng. |
| 7. Cài đặt (không mã) | `L03-4-06` | Đạt. |
| 8. Đánh giá | `L03-4-07` "Hội tụ: …" | Có điểm dừng và chi phí. **Thiếu chệch–phương sai**, phần mà luật chốt yêu cầu gộp vào trang này. |
| 9. Cải tiến | Mạch 5, 6 | Bài khái niệm không đòi vòng đầy đủ. |
| 10. Câu hỏi, bài tập | `L03-4-08`, `L03-4-09`; bài tổng hợp `L03-7-05`, `L03-7-06` | Mạch 4 có đủ "Câu hỏi:" và "Bài tập: …". **Bài tổng hợp nằm ở mạch Tổng kết**, không ở cuối mạch nội dung cuối (sau `L03-6-11`), như storyboard tự ghi là lệch 1. |

**Ranh giới với Bài 02 và giả thiết:**
- Mạch 4 chỉ dùng lại $v_\pi$, $q_\pi$ và "giá trị hành động", không định nghĩa lại. Đạt.
- Mặt trang có $\gamma\in[0,1)$ (`L03-4-01`) và "với $\gamma<1$" (`L03-4-07`), nhưng **không chỗ nào trong mạch 4 ghi "MDP hữu hạn"**. Ghi chú (Thuật toán 03.11, Giả thiết "Như Định lý 03.10") đòi cả hai giả thiết.
- Sự tồn tại nghiệm của phương trình tối ưu không xuất hiện trong mạch 4. Đạt.

---

## Điểm trừ và đề xuất theo trang

Xếp theo thứ tự ưu tiên: trước hết là các chỗ "không rút ra được".

### A. Ý đồ và chỗ vào mạch

**1. `L03-4-01` — Ý đồ của mạch, Mạch dẫn dắt.** Câu nối "Ba việc của mạch trước thành ba hàm con" không nêu vấn đề và không nêu giả thiết.
- Sửa câu nối: "Việc tay trên hệ $2\times2$, viết cho MDP hữu hạn bất kỳ." (≈ 13 âm tiết, 1 công thức). Câu này vừa nêu vì sao cần thủ tục, vừa đưa giả thiết "MDP hữu hạn" lên mặt trang.
- Dòng Đầu vào/Đầu ra hiện có **6 ký hiệu nội dòng, vượt trần 4**. Storyboard để việc sửa cho "nếu người rà nêu"; tôi nêu ở đây: phải sửa. Viết: "**Đầu vào:** hàm động lực, chính sách, $\gamma<1$, dung sai. **Đầu ra:** $v$, $q$." Cả trang còn 4 ký hiệu, khoảng 29 âm tiết.

**2. `L03-4-02` — Mạch dẫn dắt, Hiểu trực quan thuật toán.** Từ `L03-3-08` (giải bằng nghịch đảo) sang "không tính $A^{-1}$" là một chỗ chuyển không có lý do. `TÍNH-Q` cũng chưa có vai trò.
- Câu nối mới: "Giải hệ, kiểm nghiệm, rồi suy ra giá trị hành động." (12 âm tiết). Bỏ ý "không có vòng lặp theo sai số", vì ý này đã có ở `L03-4-07`.
- Dòng thứ hai: "**Khử Gauss** (Gaussian elimination) rẻ gấp ba lần lập nghịch đảo; **phần dư** (residual) đo sai số làm tròn." Ghi chú §4.3 cho số: khoảng $2n^3$ so với $\tfrac23n^3$. Cả trang khoảng 32 âm tiết.

### B. Từ lý thuyết đến thuật toán

**3. `L03-4-01`, `L03-4-02` — Từ lý thuyết đến thuật toán.** Không bước nào của listing ghi nó đến từ tính chất nào. Chữ trong `<pre>` không tính âm tiết, và chú thích cuối dòng không thêm dòng, nên có thể gắn mỗi bước với tính chất của nó mà không tốn trần:
- dòng $r_i$: `// thưởng kỳ vọng một bước từ sᵢ`
- dòng $P_{ij}$: `// xác suất sᵢ → sⱼ dưới π`
- dòng kiểm tổng hàng: `// tổng hàng ≤ 1: cần cho nghiệm duy nhất`
- dòng $A$: `// khả nghịch khi γ < 1`
- dòng $e$: `// ‖·‖∞: trị tuyệt đối lớn nhất` (nhắc lại chuẩn cực đại)
- dòng dung sai: `// dung sai theo cỡ của r`
- dòng $q$: `// hệ thức q theo v`

Tách "trả (P, r)" thành một dòng riêng. Hiện câu này đọc như chỉ trả kết quả khi báo lỗi. Cột phải lên 9 dòng, vẫn dưới 14.

### C. Vết chạy và liên kết ví dụ–toán

**4. `L03-4-03` — Trực quan hóa, Liên kết ví dụ–toán.** `LẬP-HỆ` biến một đồ thị thành ma trận, nhưng trang chỉ có bảng chữ.
- **Hình đề xuất** (cùng kiểu `matrix-graph-pi1.svg` của mạch 3, đặt tên ví dụ `matrix-graph-pinh.svg`):
  - Bên trái: đồ thị xe đua dưới luôn nhanh. Mát có cạnh tự lặp "½, +2" và cạnh sang Nóng "½, +2"; Nóng có cạnh sang Quá nhiệt "1, −10". Quá nhiệt là ô xám có nhãn "kết thúc". Các cạnh "chậm" vẽ mờ, vì chính sách không chọn.
  - Bên phải: lưới $2\times2$ của $P$ (hàng, cột M và N) ghi $\tfrac12,\tfrac12$ / $0,0$, và cột $r$ ghi $2$ / $-10$.
  - Mỗi cạnh có mũi tên sang ô của nó. Cạnh N→Q chỉ có mũi tên sang ô $r_{\mathrm N}$, kèm nhãn "không cột Q".
- Hình đã nói được ý "hàng Nóng toàn 0", nên thay dòng đó bằng: "π chọn chắc chắn: $w$ bằng xác suất phản hồi." Trang còn khoảng 25 âm tiết, dưới trần 30 của trang có hình.

**5. `L03-4-04` — Liên kết ví dụ–toán.**
- Dòng "hàng Mát: $\tfrac34v(\mathrm M)=2-\tfrac52$" bỏ qua bước thế $v(\mathrm N)$. Sửa thành "thế vào hàng Mát: $\tfrac34v(\mathrm M)-\tfrac14(-10)=2$".
- Dòng phần dư hàng Mát viết đủ $\tfrac12\bigl(\tfrac12(-\tfrac23)+\tfrac12(-10)\bigr)$, như ghi chú, để sinh viên thấy $Pv$.
- Gộp ô tên hàm bằng `rowspan`: hai ô thay cho sáu. Trang giảm khoảng 12 âm tiết và đọc rõ hơn hàm nào tạo ra dòng nào.

**6. `L03-4-05` — Liên kết ví dụ–toán, Trực quan hóa.**
- Viết đủ ngoặc $\tfrac12(-\tfrac23)+\tfrac12(-10)$ ở hai cặp $(\mathrm M,\mathrm{nh})$ và $(\mathrm N,\mathrm{ch})$.
- Thêm cột $q-v$ ghi $\tfrac43$, $0$, $\tfrac{25}3$, $0$. Như vậy so sánh $q>v$ không chỉ dựa vào màu ô (NT25), và số trong ô bảng không tính âm tiết.
- Diễn giải mới: "cặp luôn nhanh chọn có $q=v$; lái chậm một bước rồi luôn nhanh được nhiều hơn." Câu này thêm phép kiểm của mệnh đề $v$ theo $q$. Trang khoảng 33 âm tiết.

### D. Cài đặt, đánh giá, câu hỏi

**7. `L03-4-07` — Mạch dẫn dắt (bước 8), Cân bằng trực giác–chứng minh.**
- Thiếu chệch–phương sai. Thay hàng "Mô hình | cần biết $p$" bằng "Sai số | chỉ làm tròn, nếu đúng mô hình". Hàng này nói gọn hai ý: không chệch khi mô hình đúng, và không có phương sai vì không lấy mẫu.
- Sửa "Bảo đảm:" thành "**Bảo đảm:** dưới giả thiết chung, nghiệm là $v_\pi$ trừ sai số làm tròn." Câu này đưa cả "MDP hữu hạn" vào.
- Kết quả: 4 ký hiệu, khoảng 48 âm tiết, dưới trần 50 (không có hình).

**8. `L03-4-08` — Hiểu trực quan thuật toán, Liên kết ví dụ–toán.** Câu hỏi $n=1000$ chỉ là thay số vào $\tfrac23n^3$, không kiểm hiểu thuật toán. Nên đổi sang câu kiểm bước $w=\pi\cdot p$, bước duy nhất mà vết chạy không thể hiện:
- Tiêu đề: "Câu hỏi: LẬP-HỆ cho chính sách chọn đều".
- Hộp: "**Câu hỏi:** Với chọn đều, LẬP-HỆ cho hàng Mát nào của ma trận chuyển và thưởng kỳ vọng nào ở Mát?"
- "**Lời giải:** $w=(\tfrac12,\tfrac14,\tfrac14)$ cho hàng $(\tfrac34,\tfrac14)$ và $r_{\mathrm M}=1{,}5$." (hiện dần)
- Chuyển dòng "Chọn đều cho $v\approx(1{,}41;-4{,}94)$, điền ô "?"" từ `L03-4-06` xuống làm dòng hiện dần cuối của trang này. Đỉnh của mạch đóng đúng câu hỏi của mạch 1. `L03-4-06` còn khoảng 30 âm tiết; `L03-4-08` khoảng 36 âm tiết, 4 ký hiệu.
- Số liệu $n=1000$ và $n=10^6$ chuyển xuống ghi chú diễn giả của `L03-4-07`.

Tôi đã kiểm đáp án: $r_{\mathrm M}=\tfrac12\cdot1+\tfrac14\cdot2+\tfrac14\cdot2=1{,}5$. Hàng Mát này khớp câu "từ Mát, xe sang Nóng với xác suất $\tfrac14$" ở ghi chú §1.

### E. Bài tập

**9. `L03-4-09` — Từ lý thuyết đến thuật toán, Mạch dẫn dắt.** Đề hỏi viết phương trình Bellman tại ô giữa, tức kiến thức của mạch 2, không dùng tới thuật toán của mạch này.
- Giữ nguyên bài 03.11 và thêm: "**Gợi ý:** trong LẬP-HỆ, hàng của ô giữa có bốn số $\tfrac14$; hàng của A có một số 1 ở cột A′."
- Để bù số âm tiết, bỏ gạch đầu dòng "Từ A, mọi hành động sang A′…" nếu hình (a) đã vẽ mũi tên này.
- Hình (a) phải ghi đủ phần thưởng: +10 ở A, +5 ở B, −1 khi ra khỏi lưới, 0 với nước đi còn lại. Thiếu các nhãn này thì sinh viên không viết được phương trình.
- Đề bài nên viết thành câu thường, bỏ nhãn "Câu hỏi:". Hiện mạch có hai hộp "Câu hỏi:" (`L03-4-08` và `L03-4-09`), dễ lẫn câu hỏi nhanh với bài tập.

**10. Toàn bài — Mạch dẫn dắt (lệch trình tự).** Bài tổng hợp 03.14 (`L03-7-05`, `L03-7-06`) nằm ở mạch Tổng kết. Sửa trong luật: dời nguyên hai trang sang sau `L03-6-11`, như storyboard đã ghi. Lệch này ở cấp bài, nên tôi chỉ trừ nhẹ trong điểm của mạch 4.

---

## Câu hỏi cho tác giả

1. **`L03-4-09`:** trang "Bài tập: …" không có lời giải được trần 60, nhưng trang này có hình. Luật chốt chỉ cho trang "So sánh …", "Tổng kết: …", "Bảng …" giữ trần 60 khi có hình. Nếu áp trần 30 của trang có hình, trang hiện có khoảng 56 âm tiết thì không sửa được trong luật nếu không bỏ hình hoặc tách trang. Xin chốt trần cho trang bài tập có hình.
2. **`L03-4-07`:** theo luật chốt, trang "Hội tụ: …" không hình có trần 50, nhưng `deck_lint.py` đặt trần 40 theo tiêu đề và sẽ báo `SYLL40`. Đây là chỗ công cụ lệch với luật, không phải lỗi của storyboard. Tôi không trừ điểm.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | 7: trang thấy việc của mạch, nhưng vì sao cần thủ tục chung (MDP hữu hạn bất kỳ, $n$ lớn) không có ở `L03-4-00`, `L03-4-01`; thêm 0,5 vì câu nối ra ở `L03-4-09` và ô "?" ở `L03-4-06` cho thấy đích. |
| Hiểu trực quan thuật toán | 7,5 | 7: các bước kể lại được từ listing và vết chạy, nhưng lý do của kiểm tổng hàng, trọng số $\pi\cdot p$, khử Gauss thay nghịch đảo và `TÍNH-Q` không có trên mặt trang; thêm 0,5 vì "Bảo đảm:" ở `L03-4-07` giải thích được `GIẢI-TUYẾN-TÍNH`. |
| Mạch dẫn dắt | 7,5 | 7: thứ tự listing → chạy tay → cài đặt → hội tụ → câu hỏi → bài tập đúng NT-RL-14, nhưng chỗ vào mạch thiếu vấn đề, bước nghịch đảo → khử Gauss thiếu lý do, `L03-4-07` thiếu chệch–phương sai và bài tổng hợp lệch sang mạch Tổng kết. |
| Trực quan hóa | 7 | 7: hình duy nhất là hình bài tập; cấu trúc đồ thị → ma trận của `LẬP-HỆ` và chi phí chỉ viết bằng bảng chữ. |
| Liên kết ví dụ–toán | 8 | 8: mỗi hàm con có dòng thay số trên luôn nhanh, nhưng $-\tfrac13-5$ không có đường tính, $\lVert\cdot\rVert_\infty$ không được nhắc lại và $\pi(a\mid s)$ trong $w$ chưa có nghĩa trên ví dụ. |
| Cân bằng trực giác–chứng minh | 8 | 8: có trực giác (khớp Bài 02, $q>v$) và "Bảo đảm:", nhưng bảo đảm không dẫn tới định lý nghiệm duy nhất và không nêu giả thiết MDP hữu hạn. |
| Từ lý thuyết đến thuật toán | 7,5 | 7: listing không gắn bước nào với tính chất đã nêu (định nghĩa $P_\pi$, $r_\pi$, tổng hàng ≤ 1, khả nghịch khi $\gamma<1$, hệ thức $q$ theo $v$); thêm 0,5 vì câu nối "ba việc của mạch trước" và "Bảo đảm:" cho thấy nguồn chung. |
