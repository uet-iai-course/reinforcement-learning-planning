# Nhận xét của Claude CLI (thay Codex): mạch 3 "Phần thưởng và lợi tức", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01.html` tại `d91b2a0` cộng thay đổi chưa commit; 9 trang (L01-3-00, L01-3-01, L01-3-02, L01-3-03, L01-3-04, L01-3-05, L01-3-06, L01-3-07, L01-3-08).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Phần thưởng và lợi tức" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01.html#/3

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 9 trang của phần này, đúng thứ tự trình chiếu (L01-3-00, L01-3-01, L01-3-02, L01-3-03, L01-3-04, L01-3-05, L01-3-06, L01-3-07, L01-3-08), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
Tệp `cac-mach-khac.md` chứa chữ trên mặt trang của các mạch khác trong bài, đúng thứ tự. Sinh viên đã học các mạch trước trước khi đến phần này; dùng tệp này để biết những gì đã được dạy (ký hiệu, ví dụ, số liệu, thuật toán) và vai trò của phần này trong cả bài. Chỉ nhận xét và chấm điểm phần này.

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

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-3-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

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
# Báo cáo góp ý: Mạch 3 "Phần thưởng và lợi tức" (L01-3-00 → L01-3-08)

Mạch 3 là mạch khái niệm. Thuật toán của bài nằm ở Mạch 5, nên mạch này không cần listing, chạy tay hay trang "Bài tập: …". Báo cáo kiểm mạch theo trình tự vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra. Theo `cac-mach-khac.md`, cả bài đang có đúng 72 trang, tức đã chạm trần. Vì vậy mọi đề xuất dưới đây sửa ngay trên trang hiện có, không thêm trang.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Từ thế cờ $p$, ván "X 4, O 1, X 6" thắng và ván "X 1, O 9" thua đều cho thưởng 0 ngay sau nước đầu. Vì thế phần thưởng tức thời không cho biết nước nào tốt, và cần một con số gom mọi phần thưởng tới hết ván: đó là lợi tức. Phần này đi qua các bước sau:
- nêu hiện tượng phần thưởng trễ (3-01);
- định nghĩa lợi tức, hệ thức đệ quy và cách tính ngược (3-02 → 3-04);
- dùng giả thuyết phần thưởng để viết mục tiêu "thắng nhiều nhất" thành "làm lớn kỳ vọng của $G_0$" (3-05);
- tách mỗi bước thành nước của X và nước đáp của O nhờ thế cờ sau nước đi (3-06);
- phát biểu đầy đủ bài toán (3-07), rồi kiểm tra (3-08).

Không rút ra được từ trang chiếu:
- **Vì sao cần dạng đệ quy** khi đã có tổng trực tiếp (L01-3-03). Ở Tic-tac-toe, cộng trực tiếp cũng chỉ là một phép cộng, nên dòng "mỗi hàng một phép cộng" ở 3-04 không cho thấy lợi ích. Trên trang không có câu nào nói rằng một số tóm được phần còn lại thì sau này có thể thay số đó bằng ước lượng.
- **Vì sao mạch này cần thế cờ sau nước đi** (L01-3-06). Sinh viên chỉ thấy $\tilde s$ được dùng lại trong $\sigma(\cdot\mid\tilde s)$ ở trang sau, còn lý do không nêu ngay trên trang.
- **Vì sao mục tiêu là kỳ vọng, không phải $G_0$ của một ván** (L01-3-05). Sinh viên chỉ đoán được từ nhãn "O chọn đều" trong hình; chữ trên trang không nói $G_0$ ngẫu nhiên vì nước của O.

### 2. Các phương pháp và thủ tục

Mạch không có thuật toán. Bốn thủ tục hoặc khái niệm vận hành như sau.

**(a) Lợi tức (3-02)**
- Ý tưởng: chấm một nước bằng tổng mọi phần thưởng từ sau nước đó tới hết ván.
- Cách làm: đứng ở bước $t$ của một ván đã chơi, lấy thưởng ngay sau nước thứ $t$, cộng thêm mọi thưởng về sau cho tới khi ván dừng.
- Vì sao giải được vấn đề: thưởng thắng đến muộn vẫn được cộng vào nước đầu, nên ván thắng được 1, ván thua được 0.
- Khác với trước: Mạch 2 chỉ có phần thưởng tức thời $R_1$, mà ở cả hai ván $R_1=0$.
- Chỗ không rút ra được: cụm "trọng số 1" ở dòng Trực quan. Sinh viên chưa gặp trọng số nào khác 1, nên không biết đang so với cái gì (L01-3-02).

**(b) Tính lợi tức ngược (3-03, 3-04)**
- Ý tưởng: lợi tức từ một bước bằng thưởng kế tiếp cộng lợi tức từ bước sau.
- Cách làm:
  - bắt đầu ở cuối ván với giá trị 0;
  - lùi một bước, cộng thưởng của bước đó vào số vừa có;
  - lặp lại tới đầu ván.
- Vì sao đúng: tách số hạng đầu khỏi tổng. Phần còn lại là lợi tức từ bước sau, nhưng ý này sinh viên phải tự nhận ra; dòng chứng minh chỉ ghi "Tách $R_{t+1}$ khỏi tổng".
- Khác (a): dùng lại kết quả của bước sau, không cộng lại cả dãy.
- Chỗ không rút ra được: vì sao cách này quan trọng hơn phép cộng trực tiếp (L01-3-03).

**(c) Giả thuyết phần thưởng (3-05)**
- Ý tưởng: chọn phần thưởng sao cho làm lớn kỳ vọng của tổng thưởng đúng bằng mục tiêu thật.
- Cách làm:
  - đặt thắng 1, hòa 0, thua 0;
  - khi đó $G_0$ của một ván bằng 1 nếu thắng, bằng 0 nếu không;
  - lấy trung bình trên các nước O có thể đi: hình cho 1, 1, 0, trung bình là 2/3.
- Vì sao giải được vấn đề: "xác suất thắng cao nhất" (đầu ra ở L01-1-05) trở thành bài toán làm lớn một con số.
- Khác với trước: cùng số 2/3 như cây trò chơi ở L01-1-07, nhưng viết qua $G_0$.
- Chỗ không rút ra được: vai trò của "hòa = 0". Nếu cho hòa 0,5 thì mục tiêu đổi, nhưng trang không nói (L01-3-05).

**(d) Thế cờ sau nước đi và luật một bước (3-06, 3-07)**
- Ý tưởng: cắt mỗi bước thành phần X chọn chắc chắn và phần O đáp ngẫu nhiên.
- Cách làm (theo lưu đồ):
  - X đặt quân; nếu X thắng thì thưởng 1 và hết ván;
  - nếu bàn đầy thì hòa, thưởng 0;
  - nếu chưa, O đi theo $\sigma$; O thắng hoặc bàn đầy thì hết ván với thưởng 0;
  - nếu không, quay lại phiên X với thưởng 0.
- Vì sao giải được vấn đề: tách phần X điều khiển khỏi phần X phải học.
- Chỗ không rút ra được: $\sigma$ đi vào kỳ vọng của $G_0$ như thế nào (L01-3-07), và $\tilde s$ dùng để làm gì về sau (L01-3-06).

### 3. Các công thức chính

- **$G_t=R_{t+1}+(R_{t+2}+\dots+R_T)$ (3-02):**
  - $G_t$ đo tổng thưởng từ sau nước thứ $t$ tới hết lượt.
  - (1) là thưởng ngay sau nước $t$; (2) là các thưởng về sau tới bước $T$.
  - Kết quả dùng để so nước đầu: ván thắng $0+1=1$, ván thua $0$.
  - Kể lại được đầy đủ.
- **$G_t=R_{t+1}+G_{t+1}$, $G_T=0$ (3-03):**
  - (1) như trên.
  - (2) $G_{t+1}$ là một số tóm cả phần ván còn lại.
  - $G_T=0$ nghĩa là hết ván thì không còn thưởng (nhãn "hết thưởng: 0" trong hình).
  - Kết quả dùng để điền bảng tính ngược ở 3-04.
  - Chỗ phải đoán: khối (2) "về sau" ở 3-02 và $G_{t+1}$ ở 3-03 là cùng một khối, nhưng 3-02 không tô xanh như ở 3-03.
- **"Kỳ vọng của $G_0$ là xác suất thắng" (3-05):**
  - Kỳ vọng lấy theo nước của O, theo nhãn "O chọn đều" trong hình.
  - Không có dòng thay số $\tfrac13\cdot1+\tfrac13\cdot1+\tfrac13\cdot0$.
  - Không có lý do "$G_0$ chỉ nhận 0 hoặc 1 nên kỳ vọng là xác suất nhận 1".
  - Sinh viên phải tự suy.
- **$\sigma(\cdot\mid\tilde s)$ (3-07):**
  - Đo xác suất O chọn từng ô trống của $\tilde s$; "cố định" nghĩa là không đổi giữa các ván; X không biết.
  - Không có số thay vào, chỉ có nhãn "ví dụ: chọn đều".
  - Vai trò của $\sigma$ trong kỳ vọng của $G_0$: **không rút ra được từ trang chiếu (L01-3-07)**.
- **"Làm lớn kỳ vọng của $G_0$" (3-07):**
  - $G_0$ tính từ $p$ hay từ bàn trống, và kỳ vọng lấy theo $\sigma$ cùng cách chọn của X: **không rút ra được từ trang chiếu (L01-3-07)**.

---

## Kiểm trình tự (NT-RL-14, mạch khái niệm)

| Bước | Trang | Nhận xét |
|---|---|---|
| Vấn đề | 3-01 | Tốt: hai ván, cùng $R_1=0$, kết quả khác nhau. |
| Trực giác | 3-02 (dòng cuối) | Lệch: dòng Trực quan đứng **sau** định nghĩa và dùng "trọng số 1" chưa có nghĩa. |
| Ví dụ → phát biểu | 3-02, 3-03 | Lợi tức: ví dụ đi cùng định nghĩa, đạt. Hệ thức đệ quy: **phát biểu trước, ví dụ sau** (3-04) và không có vấn đề mở. |
| Vận dụng | 3-04 | Đạt (bảng tính ngược hiện dần). |
| Giả thuyết phần thưởng | 3-05 | Lệch: không có câu vấn đề; chuyển từ 3-04 sang đột ngột. |
| Thế cờ sau nước đi | 3-06 | Lệch: định nghĩa đứng trước lý do. |
| Phát biểu bài toán | 3-07 | Đạt, nhưng không nối lại với "Đầu ra" ở L01-1-05. |
| Kiểm tra | 3-08 | Chỉ kiểm hệ thức đệ quy; nửa sau của mạch (giả thuyết, $\sigma$, mục tiêu) không được kiểm. |

---

## Điểm trừ và cách sửa

1. **L01-3-00 — Mạch dẫn dắt (NT-RL-18).**
   - Vấn đề: trang có dòng dẫn "Tổng phần thưởng sau một nước…", trái luật trang tiêu đề mạch. Bộ từ khóa không có "thế cờ sau nước đi", dù 3-06 định nghĩa nó. Mạch 5 lại ghi cụm này như từ khóa mới.
   - Sửa: bỏ dòng dẫn. Đổi từ khóa thành "lợi tức · hệ thức đệ quy · giả thuyết phần thưởng · thế cờ sau nước đi · bài toán Tic-tac-toe" (5 cụm; "phần thưởng trễ" là hiện tượng mở mạch, không phải kiến thức nắm được).

2. **L01-3-02 — Mạch dẫn dắt, Liên kết ví dụ–toán.**
   - Vấn đề: dòng Trực quan đứng sau định nghĩa; "trọng số 1" chưa có nghĩa với sinh viên. Khối (2) không có màu, nên sang 3-03 sinh viên không thấy ngay đó chính là $G_{t+1}$.
   - Sửa:
     - đưa dòng trực giác lên trước định nghĩa: "Trực quan. Chấm nước đầu bằng mọi thưởng tới hết ván, sớm hay muộn như nhau.";
     - tô khối $R_{t+2}+\dots+R_T$ màu xanh giống $G_{t+1}$ ở 3-03;
     - đổi dòng ví dụ thành "Cùng $R_1=0$: ván thắng ($T=2$), ván thua ($T=1$):" để khép lại vấn đề của 3-01.

3. **L01-3-03 — Ý đồ của mạch, Cân bằng trực giác–chứng minh.**
   - Vấn đề: không có lý do cần dạng đệ quy. Dòng chứng minh thiếu nửa sau.
   - Sửa:
     - "Chứng minh. Tách $R_{t+1}$; phần còn lại đúng là $G_{t+1}$.";
     - "Trực quan. $G_{t+1}$ tóm cả phần ván còn lại: biết nó, $G_t$ chỉ cần một phép cộng."
   - Hai câu thay chỗ hai dòng cũ, nên trang vẫn dưới trần 30 âm tiết.

4. **L01-3-04 — Liên kết ví dụ–toán, Trực quan hóa.**
   - Vấn đề:
     - Ở Tic-tac-toe, mọi thưởng giữa ván bằng 0, nên mọi $G_t$ của một ván bằng kết quả cuối ván. Sinh viên dễ nghĩ hệ thức đệ quy là thừa, và trang không nói điều này.
     - Dòng robot không nói vì sao có mặt, và liệt kê ngược ($G_3,\dots,G_0$).
     - Hàng $t=2$ ghi "0" nhưng không nói đó là $G_T$.
   - Sửa:
     - ⟨bấm 6⟩ "Ở Tic-tac-toe, mỗi $G_t$ bằng kết quả cuối ván."
     - ⟨bấm 7⟩ "Thưởng giữa ván khác 0: robot ba bước −0,1 rồi +1, $G_0=-0{,}1+G_1=0{,}7$." Dòng này vẫn là một dòng kết quả, đúng luật TB25.
     - Ô "0" ở các hàng cuối ván ghi thành "$G_T=0$".
     - Vẽ mũi tên cong từ kết quả cột $G_t$ của hàng trên sang số xanh $G_{t+1}$ ở hàng dưới, để thấy giá trị "lùi lên".
     - Để giữ dưới trần 40 âm tiết: bỏ dòng "Lợi tức đầu ván: 1 và 0, dù $R_1$ như nhau" (ý này đã chuyển lên 3-02) và rút câu đầu thành "Tính ngược từ $G_T=0$."

5. **L01-3-04 → L01-3-05 — Mạch dẫn dắt (chỗ chuyển thiếu lý do).**
   - Vấn đề: đang tính lợi tức một ván thì nhảy sang "giả thuyết". Câu vấn đề bị thiếu: một ván cho $G_0$ là 0 hay 1 tùy nước của O, vậy mục tiêu là gì.
   - Sửa trên 3-05, giữ ≤ 30 âm tiết:
     - dòng đầu: "Một ván, $G_0$ là 0 hay 1, tùy nước của O.";
     - "Giả thiết: mọi mục tiêu là làm lớn kỳ vọng tổng phần thưởng.";
     - "Thưởng $(1,0,0)$: kỳ vọng của $G_0$ là xác suất thắng."

6. **L01-3-05 — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**
   - Vấn đề: lá cây ghi "thắng: 1" chứ không ghi $G_0$. Không có dòng thay số. Không có lý do "chỉ nhận 0 hoặc 1".
   - Sửa hình:
     - nhãn ba lá thành "$G_0=1$", "$G_0=1$", "$G_0=0$";
     - mỗi cạnh ghi "$\tfrac13$" thay cho "O chọn đều";
     - dưới cây ghi "kỳ vọng $G_0=\tfrac13+\tfrac13+0=\tfrac23$ = tỉ lệ nhánh thắng".
   - Nhãn trong hình thay chữ, nên không cần thêm dòng nào ở phần chữ.

7. **L01-3-06 — Mạch dẫn dắt, Trực quan hóa.**
   - Vấn đề: định nghĩa đứng trước lý do. Trong hình, ký hiệu $\tilde s$ và $\sigma$ không gắn vào ô nào.
   - Sửa:
     - đảo hai dòng chữ: "Một bước: X chọn chắc chắn, O đáp ngẫu nhiên." rồi mới tới "Định nghĩa. …";
     - trong hình, ghi "$\tilde s$" dưới khung "sau nước đi";
     - mũi tên "O 1 / môi trường" ghi thêm "$\sigma$" để báo trước trang 3-07.

8. **L01-3-07 — Liên kết ví dụ–toán, Ý đồ của mạch.**
   - Vấn đề: $\sigma$ không có số thay vào. Không nói kỳ vọng lấy theo gì. Không nối với bài toán ở L01-1-05.
   - Sửa:
     - nhãn mũi tên "O đi" đổi thành "$\sigma(a\mid\tilde s)$, ví dụ $\tfrac13$ mỗi ô";
     - các hộp thưởng ghi "$R_{t+1}=1$", "$R_{t+1}=0$";
     - dòng mục tiêu: "Mục tiêu của X: làm lớn kỳ vọng của $G_0$ theo $\sigma$, tức xác suất thắng của bài toán mở đầu."
   - Cần rút dòng $\sigma$ cho vừa 30 âm tiết, ví dụ "O chọn theo $\sigma(\cdot\mid\tilde s)$ cố định, X không biết."

9. **L01-3-08 — Mạch dẫn dắt (bước kiểm tra).**
   - Vấn đề: chỉ kiểm hệ thức đệ quy, trong khi trang đứng ngay sau phần phát biểu bài toán.
   - Câu này nên giữ, vì câu tự kiểm tra 1 của Tổng kết dựa vào nó.
   - Đề xuất nhẹ: thêm vào lời giải nửa câu nối với mục tiêu, ví dụ "…số 1 nằm trong $G_t$, nên kỳ vọng của $G_0$ vẫn đếm ván thắng." Cách này nối câu kiểm tra với 3-05 và 3-07 mà không thêm trang.

10. **L01-3-01 — Trực quan hóa (tinh chỉnh).**
    - Hình hai ván rất tốt, nhưng ký hiệu $R_1$ ở phần chữ không gắn vào hình.
    - Sửa: ghi "$R_1$" trên hai mũi tên đầu và "$R_2$" trên mũi tên "X 6". Có thể nói thêm ở L01-3-02 rằng "lượt" là cả ván, không phải một phiên đi, vì ở trò chơi "lượt" dễ bị hiểu là "lượt đi".

---

## Câu hỏi cho tác giả

1. **Trần 72 trang.** Một trang "vấn đề" riêng cho nửa sau của mạch (từ "$G_0$ ngẫu nhiên" tới "mục tiêu là kỳ vọng") sẽ làm trình tự rõ hơn so với một dòng chèn vào 3-05. Tuy vậy, thêm trang thì vượt trần 72. Tác giả có muốn gộp hình của 3-03 vào bảng 3-04 (hai trang cùng tính ván thắng) để lấy chỗ không? Nếu không, các điểm 5–8 ở trên là cách sửa ngay trên trang.
2. **NT-RL-18 (ngày 2026-12-23).** Mọi trang tiêu đề mạch trong bài hiện đều có dòng dẫn. Luật này áp ngay cho bản này hay áp từ lần sửa tới? Báo cáo vẫn ghi điểm trừ ở L01-3-00.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: 3-01 cho thấy vì sao cần lợi tức, nhưng lý do cần hệ thức đệ quy (3-03), thế cờ sau nước đi (3-06) và kỳ vọng (3-05) phải dựa vào kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: thủ tục tính ngược kể lại được bằng lời và khớp bảng hiện dần ở 3-04, nhưng vai trò của dạng đệ quy và của $\sigma$ trong mục tiêu chưa rút ra được từ trang. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: hai chỗ chuyển đột ngột (3-04→3-05, 3-05→3-06), dòng Trực quan ở 3-02 đứng sau định nghĩa, 3-00 còn dòng dẫn và bước kiểm tra chỉ phủ nửa đầu. |
| Trực quan hóa | 8 | Mốc 8: các hình 3-01, 3-03, 3-05, 3-06, 3-07 mang ý chính, nhưng ký hiệu ($R_1$, $\tilde s$, $\sigma$, $G_0$) không gắn vào hình và quá trình tính ngược ở 3-04 chỉ là bảng. |
| Liên kết ví dụ–toán | 8 | Mốc 8: $G_t$ và hệ thức đệ quy có dòng thay số đầy đủ, còn $\sigma$ (3-07) và kỳ vọng của $G_0$ (3-05) chưa có số thay vào trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: hệ thức đệ quy có hình, trực quan và dòng chứng minh (còn thiếu nửa sau), còn "kỳ vọng của $G_0$ là xác suất thắng" có ví dụ nhưng thiếu lý do. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: mỗi hàng của bảng tính ngược gắn với hệ thức đệ quy, nhưng $\tilde s$ và dạng đệ quy chưa được gắn với việc chúng phục vụ thuật toán ở Mạch 4–5. |
