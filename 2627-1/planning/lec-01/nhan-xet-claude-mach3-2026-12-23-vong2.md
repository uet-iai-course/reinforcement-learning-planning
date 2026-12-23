# Nhận xét của Claude CLI (thay Codex): mạch 3 "Phần thưởng và lợi tức", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01-b.html` tại `d91b2a0` cộng thay đổi chưa commit; 9 trang (L01-3-00, L01-3-01, L01-3-02, L01-3-03, L01-3-04, L01-3-05, L01-3-06, L01-3-07, L01-3-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach3-2026-12-23-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Phần thưởng và lợi tức" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01-b.html#/3

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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
# Nhận xét bản sửa: Mạch 3 "Phần thưởng và lợi tức" (L01-3-00 → L01-3-08)

Mạch 3 là mạch khái niệm. Thuật toán của bài nằm ở Mạch 5, nên mạch này không cần listing, chạy tay hay trang "Bài tập: …". Mạch được kiểm theo trình tự vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra. Theo `cac-mach-khac.md`, cả bài có 10 + 9 + 9 + 13 + 12 + 12 + 7 = 72 trang, tức đã ở trần. Vì vậy mọi đề xuất dưới đây sửa ngay trên trang hiện có. Số âm tiết ghi kèm là ước lượng theo cách đếm của luật.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Từ thế cờ $p$, ván "X 4, O 1, X 6" thắng còn ván "X 1, O 9" thua, nhưng cả hai đều nhận thưởng 0 ngay sau nước đầu ($R_1=0$). Thưởng tức thời vì thế không phân biệt được nước tốt với nước xấu, nên cần một con số gom mọi thưởng tới hết ván: đó là lợi tức $G_t$. Mạch đi theo các bước sau:
- định nghĩa lợi tức (3-02);
- tách nó thành "thưởng kế tiếp + lợi tức từ bước sau" để tính ngược (3-03, 3-04);
- dùng giả thuyết phần thưởng để biến "thắng nhiều nhất" thành "làm lớn kỳ vọng của $G_0$" (3-05);
- cắt mỗi bước tại thế cờ sau nước đi, chỗ phần X chọn chắc chắn tách khỏi phần O đáp ngẫu nhiên (3-06);
- ghép thành bài toán đầy đủ (3-07) và kiểm tra (3-08).

Không rút ra được từ trang chiếu hoặc còn phải đoán:
- **Vì sao mục tiêu là kỳ vọng chứ không phải $G_0$ của một ván (L01-3-05).** Chỉ có nhãn hình "một nước, nhiều ván" gợi ý. Không câu nào nói rằng một nước cho $G_0$ là 1 hay 0 tùy nước của O. Chỗ chuyển từ 3-04 (tính $G_t$ của một ván đã chơi) sang 3-05 vẫn còn đột ngột.
- **Vì sao "kỳ vọng của $G_0$ là xác suất thắng" (L01-3-05).** Sinh viên phải tự nhớ ra $W$ ở cây trò chơi (Mạch 1). Trang không nối $G_0$ với $W$.

### 2. Các phương pháp, thủ tục

Mạch không có thuật toán. Bốn thủ tục và khái niệm vận hành như sau.

**(a) Lợi tức (3-02)**
- Ý tưởng: chấm một nước bằng tổng mọi thưởng từ sau nước đó tới hết lượt, thưởng sớm hay muộn tính như nhau.
- Cách làm: đứng ở bước $t$ của một ván đã chơi, lấy thưởng kế tiếp rồi cộng mọi thưởng về sau tới bước $T$.
- Vì sao giải được vấn đề: thưởng thắng đến muộn vẫn được cộng vào nước đầu, nên ván thắng được 1, ván thua được 0.
- Khác với trước: Mạch 2 chỉ có $R_1$, mà $R_1$ như nhau ở cả hai ván.
- Kể lại được đầy đủ.

**(b) Tính lợi tức ngược (3-03, 3-04)**
- Ý tưởng: lợi tức từ một bước bằng thưởng kế tiếp cộng lợi tức từ bước sau.
- Cách làm:
  - bắt đầu ở cuối ván với giá trị 0;
  - lùi một bước, cộng thưởng của bước đó vào số vừa có;
  - lặp lại tới đầu ván (bảng hiện dần hàng $t=2,1,0$).
- Vì sao đúng: tách số hạng đầu khỏi tổng, phần còn lại chính là lợi tức từ bước sau (dòng Chứng minh). Hình ở 3-03 cho thấy đúng điều đó: "từ q: 1", "từ p: 0 + 1 = 1".
- Khác (a): dùng lại kết quả của bước sau thay vì cộng lại cả dãy.
- Còn phải đoán: số 0,7 ở dòng "robot ba bước −0,1 rồi +1" không có đường tính (L01-3-04).
  - "Ba bước −0,1 rồi +1" có thể đọc thành bốn thưởng (−0,1; −0,1; −0,1; +1) hoặc ba thưởng. Chỉ cách đọc thứ nhất cho 0,7.
  - $G_1=0{,}8$ không ghi ra.
  - "Robot" ở Mạch 2 là tác tử chỉ thấy một ô, không phải tác tử đi ba bước. Sinh viên có thể hiểu nhầm đây là cùng một ví dụ.

**(c) Giả thuyết phần thưởng (3-05)**
- Ý tưởng: đặt thưởng sao cho làm lớn kỳ vọng tổng thưởng trùng với mục tiêu thật.
- Cách làm (theo hình):
  - X 1 từ $p$;
  - O có ba nước (O 4, O 6, O 9): hai nhánh X 9 thắng (1), một nhánh O thắng (0);
  - lấy trung bình được 2/3.
- Vì sao giải được vấn đề: "xác suất thắng cao nhất" (Đầu ra ở L01-1-05) thành "làm lớn một con số".
- Không rút ra được từ trang chiếu (L01-3-05):
  - vì sao kỳ vọng của một biến chỉ nhận 1 hoặc 0 lại là xác suất;
  - vì sao hòa được 0 chứ không phải 0,5 (vì mục tiêu đếm ván thắng).

**(d) Thế cờ sau nước đi và luật một bước (3-06, 3-07)**
- Ý tưởng: cắt mỗi bước tại thế cờ ngay sau nước X. Trước điểm cắt mọi thứ chắc chắn, sau điểm cắt là O ngẫu nhiên.
- Cách làm (theo lưu đồ 3-07):
  - X đặt quân; X thắng thì thưởng 1 và hết ván (X 6 ở q);
  - bàn đầy thì hòa, thưởng 0;
  - nếu chưa, ván tới "sau nước đi" và O đi;
  - O thắng hoặc bàn đầy thì thưởng 0 và hết ván (X 1, O 9);
  - nếu không, thưởng 0 và quay lại phiên X (X 4, O 1).
- Vì sao cần: "Chọn nước là chọn $\tilde s$". X quyết định trọn $\tilde s$, còn phần ngẫu nhiên $\sigma(\cdot\mid\tilde s)$ chỉ dựa vào $\tilde s$. Ý này nay rút ra được từ 3-06 và 3-07, tiến bộ rõ so với bản trước.
- Còn phải đoán: trong cả hai hình, ký hiệu $\tilde s$ và $\sigma$ không gắn vào khung hay mũi tên nào. Sinh viên phải tự ghép "sau nước đi" với $\tilde s$, và "O đi / môi trường" với $\sigma$.

### 3. Các công thức chính

**$G_t=R_{t+1}+(R_{t+2}+\dots+R_T)$ (3-02)**
- (1), màu cam, là thưởng ngay sau nước thứ $t$.
- (2), màu xanh, là mọi thưởng về sau tới hết lượt.
- Dòng thay số "Cùng $R_1=0$: ván thắng $0+1=1$, ván thua $0$" đóng lại vấn đề của 3-01.
- Kể lại được đầy đủ. Một nhỏ: ở ván thua, khối (2) biến mất mà không có lời nào nói "(2) rỗng vì $T=1$".

**$G_t=R_{t+1}+G_{t+1}$, $G_T=0$ (3-03)**
- (1) như trên.
- (2), cùng màu xanh với khối "về sau" ở 3-02, là cả phần ván còn lại gói vào một số.
- $G_T=0$ nghĩa là hết ván thì hết thưởng (nhãn "hết thưởng: 0").
- Kết quả dùng để điền bảng ngược ở 3-04, mỗi hàng một phép cộng.
- Kể lại được đầy đủ.

**"Kỳ vọng của $G_0$ là xác suất thắng", với thưởng $(1,0,0)$ (3-05)**
- Kỳ vọng lấy trung bình theo nước của O (nhãn "O chọn đều"); kết quả "trung bình: 2/3".
- Còn thiếu dòng $\tfrac13\cdot1+\tfrac13\cdot1+\tfrac13\cdot0$ (dù ở L01-1-07 sinh viên đã thấy đúng dòng này).
- Lá cây ghi "thắng: 1" chứ không ghi $G_0$.
- Lý do "kỳ vọng = xác suất": **không rút ra được từ trang chiếu (L01-3-05)**.

**$\sigma(\cdot\mid\tilde s)$ (3-07)**
- Đo xác suất O chọn từng ô trống của $\tilde s$. "Cố định" là không đổi giữa các ván; X không biết.
- Ví dụ duy nhất là nhãn "ví dụ: chọn đều", không có số.
- $\sigma$ là trọng số của trung bình ở 3-05: **không rút ra được từ trang chiếu (L01-3-07)**, sinh viên phải ghép hai trang.

**"Làm lớn kỳ vọng của $G_0$" (3-07)**
- $G_0$ tính từ thế cờ xuất phát nào ($p$ như mọi ví dụ trong mạch, hay bàn trống như L01-1-05) thì trang không nói.

---

## Đối chiếu với nhận xét lần trước

| # | Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|---|
| 1 | 3-00: bỏ dòng dẫn, thêm "thế cờ sau nước đi" | Đã làm | Tốt. "Phần thưởng trễ" được giữ thay cho "bài toán Tic-tac-toe". Chấp nhận được, vì đây cũng là một khái niệm có tên. |
| 2 | 3-02: trực giác lên trước, tô khối (2), dòng ví dụ "Cùng $R_1=0$ …" | Đã làm cả ba | Tốt. Màu cam/xanh nay chạy xuyên 3-02 → 3-03 → 3-04. Câu Trực quan bỏ "trọng số 1", hết chỗ khó hiểu. |
| 3 | 3-03: chứng minh đủ hai nửa; trực quan "$G_{t+1}$ tóm phần còn lại" | Làm một nửa | Dòng Chứng minh đã đủ. Dòng Trực quan bỏ mất cụm "tóm cả phần ván còn lại", nên lý do cần dạng đệ quy vẫn yếu (ở Tic-tac-toe cộng trực tiếp cũng là một phép cộng). |
| 4 | 3-04: dòng "mỗi $G_t$ = kết quả cuối ván", dòng thưởng giữa ván, ô "$G_T=0$", mũi tên cong, rút câu | 4/5 | Tốt. Dòng ⟨bấm 6⟩ trả lời đúng thắc mắc "đệ quy có thừa không". Chưa có mũi tên cong, nhưng màu xanh đã làm thay phần lớn việc này. Dòng robot còn mơ hồ (xem điểm trừ 2). |
| 5 | 3-05: thêm câu vấn đề "$G_0$ là 0 hay 1 tùy O" | Chưa làm | Chỉ có nhãn hình "một nước, nhiều ván". Chỗ chuyển 3-04 → 3-05 vẫn là chỗ hở lớn nhất của mạch. |
| 6 | 3-05: nhãn lá $G_0$, cạnh $\tfrac13$, dòng thay số | Chưa làm | Hình vẫn như cũ. |
| 7 | 3-06: đảo thứ tự lý do/định nghĩa; $\tilde s$, $\sigma$ trên hình | Làm một nửa | Đã đảo dòng và thêm "Chọn nước là chọn $\tilde s$". Câu này rất đáng giá vì nó nêu lý do của khái niệm. Hình chưa gắn $\tilde s$ và $\sigma$. |
| 8 | 3-07: $\sigma$ trên mũi tên, "$R_{t+1}$" trên hộp, "theo $\sigma$" trong mục tiêu | Chưa làm (có thêm điểm tốt khác) | Lưu đồ có thêm nhãn ván mẫu dưới hộp ("X 6 ở q", "X 1, O 9", "X 4, O 1"), nối luật với hai ván của 3-01, rất tốt. $\sigma$ vẫn chưa đi vào hình hay câu mục tiêu. |
| 9 | 3-08: nối câu kiểm tra với nửa sau của mạch | Chưa làm | Câu hỏi vẫn chỉ kiểm hệ thức đệ quy. |
| 10 | 3-01: $R_1$, $R_2$ trên mũi tên; giải nghĩa "lượt" | Làm một nửa | Dòng "Mỗi ván là một lượt (episode), dừng sau $T$ nước của X" vừa giải nghĩa "lượt" vừa định nghĩa $T$, tốt. Mũi tên vẫn ghi "thưởng 0", chưa ghi $R_1$. |

Tóm lại, nửa đầu (3-00 → 3-04) đã sửa gần hết và sửa tốt. Nửa sau (3-05 → 3-08) gần như giữ nguyên. Các điểm còn lại tập trung ở đó.

---

## Kiểm trình tự (NT-RL-14, mạch khái niệm)

| Khái niệm | Vấn đề | Trực giác | Ví dụ | Phát biểu | Vận dụng | Nhận xét |
|---|---|---|---|---|---|---|
| Lợi tức | 3-01 ✓ | 3-02 ✓ | 3-02 ✓ | 3-02 ✓ | 3-04 ✓ | Đạt. Phát biểu đứng trước dòng thay số trên cùng trang, nhưng ví dụ hai ván đã có ở 3-01. |
| Hệ thức đệ quy | **thiếu** | 3-03 ✓ | hình 3-03 ✓ | 3-03 ✓ | 3-04 ✓ | Không có câu nêu vì sao cần dạng này. Dòng ⟨bấm 7⟩ ở 3-04 bù phần nào, nhưng đến sau. |
| Giả thuyết phần thưởng | **thiếu** (chỉ nhãn hình) | — | hình 3-05 ✓ | 3-05 ✓ | 3-07 ✓ | Chỗ chuyển từ một ván (3-04) sang kỳ vọng nhiều ván (3-05) thiếu lý do. |
| Thế cờ sau nước đi | 3-06 ✓ | hình ✓ | hình ✓ | 3-06 ✓ | 3-07 ✓ | Đạt (đã sửa). |
| Kiểm tra | | | | | | 3-08 chỉ phủ hệ thức đệ quy, và kéo sinh viên lùi về nửa đầu ngay sau trang phát biểu bài toán. |

---

## Điểm trừ và cách sửa

### 1. L01-3-04 → L01-3-05: chỗ chuyển thiếu lý do; kỳ vọng thiếu dòng thay số và lý do
Tiêu chí: Mạch dẫn dắt, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.

Trang có hình, trần 30 âm tiết; hiện khoảng 28. Phải thay chữ chứ không thêm.

**Hình:**
- ba cạnh "O chọn đều" → "$\tfrac13$" (bớt khoảng 9 âm tiết);
- lá cây → "X 9: $G_0=1$", "X 9: $G_0=1$", "O thắng: $G_0=0$";
- dòng dưới cây "trung bình: 2/3" → $\mathbb E[G_0]=\tfrac13\cdot1+\tfrac13\cdot1+\tfrac13\cdot0=\tfrac23$. $\mathbb E$ đã nhắc ở L01-1-02, nên không thành phần tử mới.

**Chữ:**
- "Thưởng $(1,0,0)$: mỗi ván $G_0$ là 1 hay 0, như $W$ ở cây trò chơi, nên kỳ vọng là xác suất thắng." (khoảng 18)
- "Giả thiết: mọi mục tiêu là làm lớn kỳ vọng tổng thưởng." (khoảng 10)

Tổng khoảng 28–29, vừa trần.

Kết quả: dòng đầu vừa nêu vấn đề (một nước cho $G_0$ khác nhau giữa các ván), vừa nêu lý do (biến chỉ nhận 1 hoặc 0 thì kỳ vọng là xác suất, đúng như $W$ đã học). Hình mang dòng thay số.

### 2. L01-3-04: con số 0,7 không có đường tính; "robot" trùng tên tác tử ở Mạch 2
Tiêu chí: Liên kết ví dụ–toán, Hiểu trực quan thuật toán.

Sửa dòng ⟨bấm 7⟩ thành một dòng kết quả rõ dãy thưởng, đúng TB25:

"Thưởng giữa ván khác 0, chẳng hạn $-0{,}1$ ba lần rồi $+1$: tính ngược được $1;\ 0{,}9;\ 0{,}8;\ 0{,}7$."

Dòng này không còn chữ "robot", khỏi lẫn với tác tử chỉ thấy một ô ở L01-2-05. Dãy bốn số cho thấy chính phép "cộng một lần mỗi hàng" mà ở Tic-tac-toe khó thấy. Trang khoảng 38 âm tiết, dưới trần 40.

### 3. L01-3-03: lý do cần dạng đệ quy chưa có
Tiêu chí: Ý đồ của mạch, Mạch dẫn dắt.

Khôi phục nửa câu đã bị cắt:

"Trực quan. $G_{t+1}$ gói cả phần ván còn lại: biết nó, $G_t$ chỉ cần một phép cộng."

Câu này thêm khoảng 5 âm tiết; trang lên khoảng 27, dưới trần 30. Cụm "gói vào một số" chính là ý mà L01-4-08 và L01-5-01 dùng lại (thay số đó bằng giá trị), nên nó cũng nối được sang Mạch 4–5.

### 4. L01-3-06, L01-3-07: ký hiệu không gắn vào hình
Tiêu chí: Trực quan hóa, Liên kết ví dụ–toán.

Các nhãn mới đều ≤ 5 âm tiết, không tính vào trần.
- 3-06: khung giữa ghi "sau nước đi $\tilde s$". Mũi tên "O 1" ghi thêm "$\sigma$", ví dụ nhãn "môi trường, $\sigma$".
- 3-07: hộp "sau nước đi" → "sau nước đi $\tilde s$". Nhãn "O đi · ví dụ: chọn đều" → "O đi theo $\sigma$: $\tfrac13$ mỗi ô". Từ ô trống của $\tilde s_1$ đúng là ba ô, khớp hình 3-05.
- 3-07, câu mục tiêu: "Mục tiêu của X: làm lớn kỳ vọng theo $\sigma$ của $G_0$ từ thế cờ xuất phát, tức xác suất thắng." Câu này thêm khoảng 6 âm tiết; trang khoảng 33, vẫn dưới trần 40, vì nhãn lưu đồ đều ≤ 5 âm tiết. Nếu tính 3-07 là trang có hình thì bỏ "với xác suất" ở dòng trên: $\sigma(\cdot\mid\tilde s)$ đã tự nói điều đó.

### 5. L01-3-08: câu kiểm tra chỉ phủ nửa đầu và kéo mạch lùi lại
Tiêu chí: Mạch dẫn dắt.

Giữ câu hỏi vì câu tự kiểm tra 1 ở L01-7-04 dựa vào nó, nhưng đổi phương án (C) để nó kiểm cả lưu đồ 3-07. Số âm tiết gần như không đổi:
- **Câu hỏi:** "nước thắng nhận $R_{t+1}=1$, vậy $G_{t+1}$ bằng (A) 1, (B) 0 hay (C) tùy nước của O?"
- **Lời giải:** "(B): X thắng thì hết ván trước phiên O, $T=t+1$, nên $G_{t+1}=G_T=0$; số 1 nằm trong $G_t$."

Phương án (C) là chỗ sinh viên hay nhầm khi vừa học "O đáp ngẫu nhiên". Lời giải buộc họ nhìn lại nhánh "X thắng? → có" của lưu đồ.

### 6. L01-3-01, L01-3-02: tinh chỉnh ký hiệu
Tiêu chí: Trực quan hóa.

- 3-01: hai mũi tên đầu ghi "$R_1=0$", mũi tên X 6 ghi "$R_2=1$". Nhãn ≤ 5 âm tiết. Câu "Ở cả hai ván, $R_1=0$" khi đó chỉ thẳng vào hình.
- 3-02: vế ván thua ghi "$G_0=0$, (2) rỗng" để sinh viên không tìm khối xanh bị mất.

---

## Câu hỏi cho tác giả

1. **Trần 72 trang.** Nửa sau của mạch (kỳ vọng, $\sigma$, mục tiêu) vẫn không có câu kiểm tra riêng. Điểm trừ 5 là cách gộp vào trang có sẵn. Nếu muốn một câu riêng (ví dụ: "O đổi sang chọn ô nhỏ nhất, kỳ vọng $G_0$ sau X 1 bằng mấy?") thì phải thêm trang và vượt trần. Tác giả có muốn đổi lấy một trang ở mạch khác không? Báo cáo không trừ điểm vì chỗ này.
2. **Nhãn "Giả thiết:" trên trang "Giả thuyết phần thưởng" (L01-3-05).** Danh sách nhãn không có "Giả thuyết:", nên trang dùng "Giả thiết:". Hai từ khác nghĩa trong tiếng Việt học thuật: "giả thuyết" là điều đề xuất cần kiểm, "giả thiết" là điều kiện đặt ra. Tác giả muốn giữ nhãn "Giả thiết:" hay viết câu này không nhãn? Không trừ điểm.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa 8 và 9: vấn đề (3-01), lợi tức và vai trò của $\tilde s$ ("Chọn nước là chọn $\tilde s$") nay kể lại được từ trang, nhưng lý do chuyển sang kỳ vọng ở 3-05 và lý do cần dạng đệ quy ở 3-03 vẫn phải đoán. |
| Hiểu trực quan thuật toán | 8,5 | Giữa 8 và 9: thủ tục tính ngược kể lại được bằng lời và khớp bảng hiện dần 3-04 cùng hình 3-03, còn số 0,7 của ví dụ thưởng giữa ván không có đường tính và $\sigma$ chưa thấy là trọng số của trung bình. |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự ở 3-02, 3-06 và trang tiêu đề 3-00 đã đúng, còn chỗ chuyển 3-04 → 3-05 thiếu câu vấn đề và 3-08 chỉ kiểm nửa đầu. |
| Trực quan hóa | 8,5 | Giữa 8 và 9: hình 3-03 (ngoặc "từ q", "từ p" đúng màu công thức) và lưu đồ 3-07 có nhãn ván mẫu đều mang ý chính, còn $\tilde s$, $\sigma$, $G_0$, $R_1$ chưa gắn vào hình nên phải đọc kèm chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa 8 và 9: $G_t$ và hệ thức đệ quy có màu xuyên trang và dòng thay số đầy đủ, còn kỳ vọng của $G_0$ (3-05) và $\sigma$ (3-07) chưa có dòng thay số trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa 8 và 9: hệ thức đệ quy có hình, trực quan và dòng chứng minh đủ hai nửa, còn "kỳ vọng của $G_0$ là xác suất thắng" có ví dụ nhưng thiếu lý do ("chỉ nhận 1 hoặc 0"). |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa 8 và 9: mỗi hàng bảng tính ngược gắn với hệ thức đệ quy, và $\tilde s$ được nối với việc chọn nước, nhưng ý "$G_{t+1}$ gói phần còn lại thành một số", nền của (4.1) và (5.1), chưa nêu trên trang. |
