# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Học giá trị thế cờ bằng sai phân thời gian", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 13 trang (L01-5-01, L01-5-02, L01-5-03, L01-5-04, L01-5-05, L01-5-06, L01-5-07, L01-5-08, L01-5-09, L01-5-10, L01-5-00, L01-4-12, L01-6-00).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 7,5; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 5 "Học giá trị thế cờ bằng sai phân thời gian", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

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
- Mỗi trang: ≤ 2 công thức hiển thị, ≤ 4 ký hiệu nội dòng, ≤ 4 mục danh sách, ≤ 1 phần tử mới (ký hiệu, khái niệm hoặc phép biến đổi). Không thu nhỏ chữ, không thay chữ bằng ký hiệu để vừa trần.
- Ghi chú bài giảng: phần chính ≤ 16 000 từ; mục "Đọc thêm" thu gọn ≤ khoảng 4 000; khối mã không tính.

Trình tự và bố cục (NT-RL-14)
- Mỗi bài toán theo thứ tự: bài toán → ví dụ → ứng dụng thực tế có nguồn → tính chất của bài toán → ý tưởng thuật toán (kèm một cập nhật tính tay) → trang "Thuật toán." với listing đủ bước, chia hàm con có tên → ngay sau là chạy tay hiện dần (fragment) → điểm cần lưu ý khi cài đặt (không đoạn mã trên trang) → đánh giá (điểm bất động và điều kiện hội tụ, độ chệch–phương sai, chi phí) → cải tiến (vòng mới từ ý tưởng) → bài tập.
- Mạch 1 giới thiệu các bài toán trong khung mở đầu (bìa một dòng ≤ 22 âm tiết, tiên quyết và quy ước, mục tiêu, nội dung, vấn đề trung tâm). Mỗi bài toán một mạch "tính chất + thuật toán chính", tiếp theo một mạch "cải tiến"; rồi "Tổng kết"; "Phụ lục" nếu có. Thuật toán chính đi vòng đầy đủ; cải tiến và thuật toán phụ đi vòng rút gọn (ý tưởng, listing hoặc dòng đổi được tô, một bước chạy tay, đánh giá một dòng). Không đòi vòng đầy đủ cho cải tiến.
- Mỗi mạch thuật toán có một "Câu hỏi:" nhanh và, cuối mạch, một trang "Bài tập: …" nêu đề một bài của tệp bài tập (lời giải không trên mặt trang). Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối.
- Một ví dụ chung cho cả bài, một cách tham số hóa (TB25). Không đề xuất thêm ví dụ thứ hai có tính tay đầy đủ; ví dụ khác chỉ còn một dòng kết quả.
- Tổng kết định tính (TB32): không dùng số của ví dụ; sơ đồ neo là chuỗi bài toán → thuật toán chính → cải tiến; bảng phương pháp (quy tắc cập nhật, dữ liệu dùng, bảo đảm, giới hạn); câu hỏi tự kiểm tra khái niệm và vận dụng.
- Không ghi "Bước 1", "Bước 2" trên mặt trang. Mã trang (`data-slide-id`) và mã nội bộ không lên mặt trang.

Văn phong
- Tiếng Việt chủ đạo; tên tiếng Anh trong ngoặc ở lần đầu; giữ tiếng Anh cho: Monte Carlo, Q-learning, Sarsa, TD, REINFORCE, DQN, TRPO, PPO, GAE, MCTS, UCT, UCB, Dyna-Q, MDP, actor–critic, actor, critic, bootstrap, và chữ viết tắt chuẩn.
- Thuật ngữ học thuật đã định nghĩa được gọi đúng tên, không thay bằng khẩu ngữ; không "chúng ta" trên mặt trang; không câu hỏi tu từ; nhãn chỉ trong danh sách được phép (Định nghĩa., Định lý., Mệnh đề., Bổ đề., Hệ quả., Nhận xét., Thuật toán., Chứng minh., Trực quan., Ví dụ., Ý tưởng chứng minh.; Ý nghĩa:, Diễn giải:, Lưu ý:, Nhắc lại:, Ký hiệu:, Giả thiết:, Kết luận:, Bảo đảm:, Đầu vào:, Đầu ra:, Câu hỏi:, Gợi ý:, Lời giải:, Cách khác:, Dạng khác:).
- Ghi chú diễn giả không chứa ý mà mặt trang thiếu, nhưng người chấm không đọc ghi chú diễn giả.
- Ngoại lệ (NT11): trang "Vấn đề trung tâm" ở mạch mở đầu chỉ có một hộp "Câu hỏi:"; câu trả lời có điều kiện của từng mạch nằm ở ghi chú diễn giả của trang đó và ở trang kết luận của "Tổng kết". Không trừ điểm vì trang này thiếu câu trả lời.
- Trang "Hội tụ: …", "Tính đúng: …", "Ý tưởng chứng minh: …" được trần 50 âm tiết.

Cách ghi điểm trừ
- Mỗi điểm trừ dẫn mã trang (hoặc mục) và tên tiêu chí; nêu cách sửa nằm trong các luật trên.

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-5-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Mạch 5: "Học giá trị thế cờ bằng sai phân thời gian" (Bài 01)

Tôi đã đọc `storyboard-mach.md` (mạch 5), `storyboard-chung.md` và các mục 4.3–5.4 của `ghi-chu.md`. Có ba hình trong storyboard chỉ có tên tệp mà không có nội dung: `so-do-neo-5.svg` (L01-5-00), `y-tuong-cap-nhat.svg` (L01-5-02) và phần lớn `dai-ban-chay-tay.svg` (L01-5-06). Ở mục Kể lại, tôi coi chúng là chưa có.

---

## Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của mạch

X muốn biết mỗi nước ở thế cờ $p$ tốt đến đâu mà không biết O chơi thế nào (dòng dẫn L01-5-00: "không cần biết O"). Mạch lập một bảng $V$ trên các thế cờ ngay sau nước của X. Sau mỗi nước, X sửa bảng bằng cách dời giá trị của thế cờ trước về giá trị của thế cờ tới tiếp trong ván. Mạch làm thử hai ván ($V(\tilde s_1)$: 0,5 → 0,25; $V(\tilde s_4)$: 0,5 → 0,75), viết thành thuật toán có ba hàm con, rồi đánh giá: bảng dừng ở đâu, bị chệch, chi phí rẻ, còn luôn tham lam thì không có bảo đảm hội tụ.

Những chỗ tôi không kể lại được:
- Vì sao X không tự tính được (4.1), tức vì (4.1) cần $\sigma$ của O: **không rút ra được từ trang chiếu** của mạch 5 (L01-5-00, L01-5-01). Tôi phải nhớ lại từ mạch 4.
- (4.1) là gì: **không rút ra được từ trang chiếu** (L01-5-01 chỉ ghi "(4.1)", không nhắc lại bằng lời).
- $V$ đo "xác suất thắng" thì đến L01-5-05 ("Đầu ra:") tôi mới biết, chậm bốn trang.

### 2. Thuật toán: học giá trị thế cờ bằng sai phân thời gian

**Ý tưởng một câu.** Sau mỗi nước của X, giá trị của thế cờ X để lại ở nước trước được kéo một phần về giá trị của thế cờ X vừa tạo ra.

**Các bước bằng lời** (theo L01-5-05 và L01-5-06):
1. Bảng ban đầu rỗng. Mỗi ván bắt đầu từ thế cờ đầu, lúc đó chưa có "thế cờ trước".
2. Đến lượt X: với mỗi ô trống, X lập thế cờ sau khi đánh ô đó. Thế cờ nào chưa có trong bảng thì được ghi giá trị ban đầu: 1 nếu X đã thắng, 0 nếu bàn đầy, còn lại 0,5. X chọn thế cờ có giá trị lớn nhất; nếu bằng nhau thì chọn ô số nhỏ nhất.
3. Nếu có thế cờ trước, giá trị của nó được dời về giá trị của thế cờ vừa chọn.
4. Thế cờ vừa chọn kết thúc ván (X thắng hoặc bàn đầy) thì dừng.
5. O đi. Nếu O kết thúc ván, giá trị của thế cờ X vừa chọn được dời về 0, rồi dừng.
6. Nếu chưa kết thúc, thế cờ vừa chọn trở thành "thế cờ trước" và lặp lại.

**Vì sao giải được vấn đề.**
- Không cần $\sigma$, vì thuật toán dùng nước O thực sự đã đánh. Điều này kể được từ dòng dẫn và L01-5-02.
- Vì sao làm nhiều ván thì bảng tiến về (4.1): **không rút ra được từ trang chiếu** (L01-5-02, L01-5-07). L01-5-07 chỉ ghi "đứng yên khi trung bình mục tiêu bằng nó, tức (4.1)". Không trang nào nói rằng qua nhiều ván, các nước của O xuất hiện đúng theo tần suất của $\sigma$, nên trung bình của các mục tiêu chính là kỳ vọng trong (4.1).
- Vì sao chỉ dời một phần ($\alpha<1$) mà không thay hẳn bằng mục tiêu: **không rút ra được từ trang chiếu** (L01-5-03, L01-5-04).
- Vì sao mục tiêu bằng 0 khi O kết thúc ván, và số 0 đó ứng với "$V(\tilde s')$" nào: **không rút ra được từ trang chiếu** (L01-5-03 chỉ ghi "vì O kết thúc ván").
- Vì sao kết quả ván thắng chảy ngược về nước đầu (qua giá trị 1 của thế cờ thắng): phải tự suy ra từ bảng vết L01-5-06; trang không nói ra.

**Khác phương pháp trước ở đâu.** Phân tích một bước (mạch 4) lấy kỳ vọng theo mô hình của O. Phương pháp này thay kỳ vọng bằng thế cờ thực sự tới tiếp (L01-5-02). Kể được, nhưng chỉ bằng một câu chữ: hình `y-tuong-cap-nhat.svg` không được mô tả, nên tôi không hình dung được "hai hàng" so sánh cái gì.

### 3. Công thức chính

**(5.1)** $V(\tilde s)\leftarrow V(\tilde s)+\alpha[V(\tilde s')-V(\tilde s)]$ (L01-5-04):
- $V(\tilde s)$ (1), "giá trị cũ": giá trị đang ghi của thế cờ trước, bị sửa. Kể được.
- $\alpha$ (2), "bước học": trang không nói nó là phần đường dời về mục tiêu. Trên L01-5-03, $\alpha$ xuất hiện như một con số trần ("$\alpha=0{,}5$"), không tên, không nghĩa. Nghĩa của $\alpha$: **không rút ra được từ trang chiếu** (L01-5-03). Từ "Trực quan. Trung bình có trọng số" tôi phải tự đổi dạng mới thấy $\alpha$ là trọng số của mục tiêu.
- $V(\tilde s')$ (3), "mục tiêu, gồm phần thưởng": $\tilde s'$ là thế cờ nào thì L01-5-04 không nói. Chỉ chú thích ▷ của listing (L01-5-05) mới nối "$\tilde s'$ là $\tilde s$ vừa chọn". "Gồm phần thưởng" thế nào thì phải tự nối với dòng khởi tạo "$1+0=1$" ở L01-5-01, mà dòng đó cũng không nói 1 là phần thưởng và 0 là giá trị thế cờ kết thúc. **Không rút ra được từ trang chiếu** (L01-5-01, L01-5-04).
- Ngoặc $[V(\tilde s')-V(\tilde s)]$: không có nhãn. Tôi đoán đó là "sai số" nhờ L01-5-03. Ký hiệu $\delta$ lần đầu hiện ở listing (L01-5-05) mà chưa được định nghĩa. Tên "sai phân thời gian" (hiệu hai ước lượng ở hai thời điểm liên tiếp): **không rút ra được từ trang chiếu** (L01-5-04).
- Dòng thay số "$0{,}5+0{,}5(0-0{,}5)=0{,}25$": có ba số 0,5 khác nghĩa nhau (giá trị cũ, $\alpha$, độ lớn sai số), chỉ số 0,5 thứ hai được tô màu. Trường hợp này cũng là trường hợp đặc biệt (ván hết, không có $\tilde s'$), nên không minh họa dạng tổng quát của (5.1).

**Điểm dừng** (L01-5-07): "$V$ đứng yên khi trung bình mục tiêu bằng nó". Trung bình theo cái gì (theo các nước của O qua nhiều ván) thì **không rút ra được từ trang chiếu** (L01-5-07).

**Ba chỗ cần sửa trước hết:**
1. Mô tả hình `y-tuong-cap-nhat.svg` (L01-5-02) sao cho hình giải thích được vì sao mẫu thay được kỳ vọng.
2. Đặt nghĩa cho $\alpha$, $\tilde s'$ và $\delta$ ngay trên L01-5-03 và L01-5-04.
3. Nói đúng nghĩa của mục tiêu 0 và của "chệch" (L01-5-03, L01-5-07).

---

## Kiểm trình tự NT-RL-14

| Bước theo luật | Trang | Nhận xét |
|---|---|---|
| Vấn đề (giới hạn của mạch 4) | L01-5-00 (dòng dẫn) | Chỉ ngầm qua "không cần biết O"; không trang nào của mạch nói (4.1) cần $\sigma$ |
| Tính chất của bài toán | L01-5-01 | Có (giá trị chỉ phụ thuộc thế cờ sau nước đi), nhưng (4.1) không được nhắc bằng lời |
| Ý tưởng + một cập nhật tính tay | L01-5-02, L01-5-03 | Có; hình ý tưởng chưa được mô tả |
| Phát biểu | L01-5-04 | Có; thiếu nhãn sai số và nghĩa của $\tilde s'$ |
| Listing đủ bước, chia hàm con | L01-5-05 | Đạt: ba hàm con có tên, cột 14 và 13 dòng |
| Chạy tay hiện dần ngay sau listing | L01-5-06 | Đạt về vị trí; hình hiện cả ván một lúc trong khi bảng hiện dần |
| **Điểm cài đặt** | **không có** | **Lệch.** Đây là mạch thuật toán chính (`data-vai="chinh"`); luật cố định đòi vòng đầy đủ. Lý do bỏ (GC-RL-20, "vòng rút gọn cho Bài 01") không nằm trong luật cố định |
| Đánh giá (điểm bất động, chệch–phương sai, chi phí) | L01-5-07, L01-5-08 | Có điểm dừng và chi phí; ví dụ "chệch" minh họa sai khái niệm; không nhắc phương sai |
| "Câu hỏi:" | L01-5-09 | Đạt |
| "Bài tập: …" cuối mạch | L01-5-10 | Đạt |

**Điểm trừ "Mạch dẫn dắt":**
- Thiếu bước cài đặt (đi thẳng L01-5-06 → L01-5-07).
- Mạch mở mà không nêu lại giới hạn của mạch 4 trên trang nội dung đầu tiên.

---

## Góp ý theo trang

Số âm tiết nêu dưới đây là ước lượng; cần đo lại bằng `dem_mat_do.py`.

### L01-5-00: trang tiêu đề mạch
- **Trực quan hóa.** `so-do-neo-5.svg (bản chữ)` chưa có nội dung. Đề xuất một chuỗi bốn hộp, hộp đang học tô đậm: "không biết $\sigma$" → "bảng $V$ trên thế cờ sau nước đi" → "dời về thế cờ tới tiếp" → "giới hạn: luôn tham lam". Hộp đầu là câu trả lời cho câu "vì sao cần" mà dòng dẫn chỉ nói ngầm.

### L01-5-01: Bảng giá trị trên thế cờ sau nước đi
- **Ý đồ của mạch / Liên kết ví dụ–toán.** Phần chung hứa có lời nhắc (4.1) bằng lời ở trang này ("dòng 'Nhắc lại' bằng lời trong câu dẫn"), nhưng mục Mặt trang không có. Từ "xác suất thắng" cũng chưa xuất hiện. Dòng "$1+0=1$" không nói 1 là phần thưởng.
- **Đề xuất** (trang có hình, trần 30, ≤ 4 ký hiệu nội dòng):
  - "Nhắc lại: (4.1) là xác suất thắng sau một nước, cần $\sigma$." (≈ 13)
  - "O đi theo thế cờ sau nước đi, nên (4.1) ghi thành bảng $V$." (≈ 14)
  - Chuyển dòng khởi tạo sang L01-5-02 (xem dưới). Trang còn khoảng 27 âm tiết.

### L01-5-02: Ý tưởng: dời giá trị về thế cờ sau (sửa trước hết)
- **Trực quan hóa / Hiểu trực quan thuật toán.** Đây là trang ý tưởng của cả mạch, nhưng hình chỉ được ghi "mới, H4". Câu duy nhất trên trang nói *làm gì*, không nói *vì sao làm được*.
- **Đề xuất nội dung `y-tuong-cap-nhat.svg`:** hai hàng, cùng một bàn $\tilde s_1$ ở đầu mỗi hàng.
  - **Hàng trên**, nhãn "Phân tích một bước": từ $\tilde s_1$ ra ba mũi tên "O 4", "O 6", "O 9", mỗi mũi tên ghi "⅓, cần $\sigma$". Ba đích ghi 1, 1, 0 (đúng bảng Ví dụ 01.7, $a=1$). Một ngoặc gom ba đích, ghi "trung bình ⅔".
  - **Hàng dưới**, nhãn "Sai phân thời gian": chỉ nhánh "O 9" đậm, nhãn "nhánh đã xảy ra"; hai nhánh kia xám, ghi "?". Dưới $\tilde s_1$ vẽ một trục số 0–1: chấm tím "giá trị cũ", chấm xanh dương "mục tiêu", khoảng giữa hai chấm ghi "sai số", mũi tên cong "dời một phần". Không ghi số kết quả, để L01-5-03 tính.
  - Ở mép phải hàng dưới, một bàn X thắng nhỏ ghi "$V=1$: thưởng 1 + 0".
  - Mỗi nhãn ≤ 5 âm tiết, nên nhãn không tính vào số đếm.
- **Đề xuất chữ:** giữ câu hiện có (19 âm tiết), thêm "Khởi tạo: X thắng 1, bàn đầy 0, còn lại 0,5." (≈ 12). Tổng khoảng 30, cần đo lại.
- **Tác dụng:** hình đưa "sai số" lên trước L01-5-03, nên L01-5-03 chỉ còn một phần tử mới là $\alpha$ (hiện L01-5-03 đưa cả $\alpha$ lẫn "sai số"). Hàng dưới cũng cho thấy kết quả ván đi vào bảng qua thế cờ cuối rồi được dời ngược về trước.

### L01-5-03: Ví dụ: cập nhật sau ván thua
- **Liên kết ví dụ–toán.**
  - "$\alpha=0{,}5$" không có tên và nghĩa.
  - "phá hòa" dễ đọc thành "phá thế hòa" trong một ván cờ có kết quả hòa; thuật ngữ này cũng không có trong bảng ký hiệu của `storyboard-chung.md`.
  - "mục tiêu 0, vì O kết thúc ván" không cho thấy 0 = phần thưởng 0 + giá trị 0.
  - Ba số 0,5 trong công thức hiển thị không phân biệt được.
- **Đề xuất:**
  - "Bước học $\tD{\alpha}=0{,}5$ (step size): dời nửa đường." Đưa tên tiếng Anh về đây, nơi $\alpha$ xuất hiện lần đầu, và bỏ "(step size)" khỏi L01-5-04 để lấy chỗ.
  - "Bốn nước bằng nhau: X đánh ô 1, O đánh 9 thắng."
  - Bỏ dòng "Tính lại $V(\tilde s_1)$:", vì công thức hiển thị đã nói điều đó; bớt được một ký hiệu nội dòng.
  - "mục tiêu: $\tB{0+0}$: phần thưởng 0, ván hết."
  - Công thức hiển thị: tô $\tC{0{,}5}$ cho giá trị cũ, thêm `\underbrace` "cũ", "$\alpha$", "sai số" dưới ba số. Công thức hiển thị không tính âm tiết.
  - Hình: thay bốn bàn nhỏ bằng dải $p$ → $\tilde s_1$ → bàn O thắng (đường 7–8–9 tô). Dưới $\tilde s_1$ đặt trục số 0–1 có mũi tên từ 0,5 đi nửa đường về 0, dừng ở 0,25. Có thể thêm một mũi tên mảnh, xám, nhãn "$\alpha=1$: về 0" để thấy vì sao $\alpha<1$. Câu trả lời đầy đủ cho câu này nằm ở L01-5-08.

### L01-5-04: Phép cập nhật sai phân thời gian
- **Liên kết ví dụ–toán.** Ngoặc vuông không có nhãn; $\delta$ và tên "sai phân thời gian" không được giải thích; $\tilde s'$ không được định nghĩa trên trang.
- **Đề xuất:**
  - Câu dẫn: "Sau mỗi nước của X, với $\tilde s'$ là thế cờ X vừa chọn:" (≈ 14).
  - Thêm nhãn (4) dưới ngoặc: "sai số TD $\delta$". Vẫn trong giới hạn 4 nhãn.
  - Chú giải: "(1) giá trị cũ · (2) bước học · (3) mục tiêu, gồm phần thưởng · (4) sai số TD (TD error)".
  - "**Trực quan.** Sai số là hiệu giá trị ở hai thời điểm liên tiếp; giá trị mới nằm giữa giá trị cũ và mục tiêu." Câu này thay cho "Trung bình có trọng số …", vì trục số ở L01-5-02 và L01-5-03 đã cho thấy phép lấy trung bình.
  - Nếu vượt 40 âm tiết: bỏ dòng "Ván thua: …" và gắn số trực tiếp vào nhãn của công thức (ví dụ $\underbrace{\cdot}_{(3)\,=\,0}$). Lưu ý luật cố định đòi có một dòng thay số, nên chỉ bỏ nếu nhãn đã mang số.
- **Liên kết ví dụ–toán (tiếp).** Dòng thay số là trường hợp ván hết. Nên viết rõ "$\tB{V(\tilde s')}$ thay bằng 0 khi O kết thúc ván", để sinh viên không nghĩ $\tilde s'$ là "thế cờ O vừa tạo ra".

### L01-5-05: Thuật toán
- **Từ lý thuyết đến thuật toán.** Mỗi dòng gắn được với một trang trước, trừ dòng "nếu $\tilde s$ kết thúc: dừng". Không trang nào nói thế cờ kết thúc giữ nguyên giá trị khởi tạo và không được cập nhật. Đề xuất chú thích ▷ "giữ 1 hoặc 0, không sửa".
- Phương án dự phòng "tách hai trang" sẽ dùng mất trang thứ 72, đụng với trang cài đặt đề xuất dưới đây. Đề xuất thay bằng cách rút ngắn chú thích dài nhất: "▷ (5.1), $\tilde s'$ = $\tilde s$ vừa chọn".
- **Tinh chỉnh.** Tham số $\tilde s_{\text{trước}}$ của CHƠI-MỘT-VÁN chỉ cần cho Bài tập 01.8(b) và không dùng trên trang nào. Nếu giữ, chú thích ▷ ở dòng gọi nên ghi "▷ ván mới: chưa có thế cờ trước".

### L01-5-06: Chạy tay ván thứ hai
- **Trực quan hóa.** Hình dải bàn cờ hiện cả ván ngay từ đầu, trong khi bảng hiện dần, nên hình làm lộ trước kết quả. Đề xuất mỗi bàn của `dai-ban-chay-tay.svg` là một fragment cùng `data-fragment-index` với hàng tương ứng (fragment chỉ thêm, không ẩn). Thêm một mũi tên cong từ bàn X thắng ("$V=1$") về $\tilde s_4$, nhãn "mục tiêu 1".
- **Hiểu trực quan thuật toán.**
  - Hàng "CHỌN-NƯỚC-THAM-LAM($q$) | X 6: 1 · X 9: 0,5" không nói hai giá trị đến từ khởi tạo vì cả hai thế cờ đều mới gặp. Đề xuất "mới gặp: X 6 thắng 1, X 9 0,5".
  - Hàng cập nhật không có đường tính. Đề xuất "sai số 0,5; 0,5 → 0,75, đổi", cùng ba bước như L01-5-03.
  - Nếu thêm được một cột "thế cờ trước" ("không có" → $\tilde s_4$ → $\tilde s_4$) thì biến nhớ của thuật toán hiện ra trên bảng. Trang đang ở 29/30, nên cần cắt "phá hòa" ở hàng 1 cho đủ chỗ.

### Trang mới (đề xuất L01-5-06b): Điểm cài đặt
- **Mạch dẫn dắt (NT-RL-14).** Thêm giữa L01-5-06 và L01-5-07. Không có mã, ≤ 4 mục, trần 40:
  - "Khóa của bảng: chuỗi chín ô; thế cờ mới chỉ được ghi khi được xét."
  - "Nhớ thế cờ trước qua nước của O; sửa nó ngay khi X chọn nước mới."
  - "Thế cờ kết thúc không sửa; O kết thúc ván thì mục tiêu là 0."
  - "Kiểm: hai ván từ $p$ cho $V(\tilde s_1)=0{,}25$ và $V(\tilde s_4)=0{,}75$."
- Deck đi từ 71 lên 72 trang, đúng trần. Xem mục ngân sách trang.

### L01-5-07: Đánh giá: điểm dừng và độ chệch
- **Lỗi làm hiểu sai (Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán).** Dòng "Sau một ván thua, $V(\tilde s_1)=0{,}25$ dù X thắng ⅔" được đặt dưới "mục tiêu là ước lượng, nên bị chệch". Nhưng mục tiêu ở ván đó là số 0 chính xác của ván hết. Khoảng cách 0,25 so với ⅔ đến từ việc chỉ có một mẫu, tức là phương sai, không phải độ chệch. Sinh viên sẽ hiểu sai "chệch".
- **Nhãn "Bảo đảm:"** cho một mô tả điểm dừng, đặt cạnh "không bảo đảm hội tụ" ở L01-5-08, đọc như mâu thuẫn. Đổi thành "Nhận xét.".
- **Đề xuất** (trang có hình, trần 30):
  - Hình: bản thu nhỏ hàng trên của `y-tuong-cap-nhat.svg`, ba nhánh ghi "≈ ⅓ số ván" thay cho "cần $\sigma$", đích 1, 1, 0; trục số có các chấm 0,25, 0,75 … dao động quanh vạch ⅔.
  - "**Nhận xét.** Qua nhiều ván, $V$ đứng yên khi bằng trung bình mục tiêu, tức (4.1)." (≈ 14)
  - "**Lưu ý:** mục tiêu có thể còn là 0,5 khởi tạo, nên chệch." (≈ 12)
- Như vậy kết quả chính có trực giác trên ví dụ ($\tilde s_1$ đứng yên ở ⅔, đúng số của mạch 4) và một ý chứng minh bằng lời (phép dời trung bình bằng 0 khi $V$ bằng trung bình mục tiêu).

### L01-5-08: Đánh giá: chi phí và hội tụ
- **Đề xuất:**
  - Thêm dòng phương sai lấy từ L01-5-07: "Một ván thua kéo ô 1 về 0,25 dù điểm dừng là ⅔: phương sai; $\alpha<1$ giữ lại phần cũ." (≈ 18)
  - Rút dòng chi phí thành "Mỗi cập nhật $O(1)$; bảng ≤ $3^9$ ô." (≈ 7). Bỏ con số 2 738 hoặc đưa nó sang trang cài đặt.
  - Giữ dòng hội tụ. Tổng khoảng 38–40, giữ ≤ 4 ký hiệu nội dòng.

### L01-5-09: Câu hỏi về nước đầu tiên của ván thứ ba
- **Mạch dẫn dắt (cầu sang mạch 6).** Đáp án nhiễu (C) 9 chính là nước thắng chắc, nhưng lời giải không nói vì sao không chọn nó.
- **Đề xuất lời giải:** "(B): $V$ lớn nhất; ô 9 chưa được thử nên vẫn 0,5." (≈ 35/40 cho cả trang). Đây chính là giới hạn mà mạch 6 mở đầu.

### L01-5-10: Bài tập
- **Tinh chỉnh.** Câu (b) "Nêu những điểm thay đổi đó cải thiện." bị trúc trắc; sửa thành "(b) Nêu điều mà các thay đổi ở (a) cải thiện." "Tám phép đối xứng" nên có ngoặc "(bốn phép quay, bốn phép lật)" nếu cắt được chữ ở (c) hoặc (d) cho ≤ 60.

---

## Ngân sách trang
- Hiện tại 71/72. Thêm trang cài đặt → 72/72, vừa đúng trần.
- Phương án dự phòng tách listing của L01-5-05 phải bỏ, thay bằng rút ngắn chú thích ▷.
- Nếu listing vẫn tràn: gộp L01-5-07 và L01-5-08 thành một trang "Đánh giá" có hình (điểm dừng, chệch, hội tụ), chuyển dòng chi phí sang trang cài đặt, và tách listing như phương án cũ.

---

## Câu hỏi cho tác giả
1. **GC-RL-20 và vòng đầy đủ.** Storyboard bỏ trang cài đặt theo GC-RL-20 ("Bài 01 vòng rút gọn"). Luật cố định ghi "Thuật toán chính đi vòng đầy đủ". Nếu GC-RL-20 là ngoại lệ đã duyệt cho Bài 01, xin ghi nó vào luật cố định; khi đó điểm trừ về bước cài đặt không còn. Báo cáo này đang tính đó là điểm trừ.
2. **Tham số hóa của ví dụ chung.** $\alpha=0{,}5$ trùng giá trị khởi tạo 0,5 và trùng độ lớn sai số, nên dòng tính của L01-5-03 có ba số 0,5. Đổi $\alpha$ (chẳng hạn 0,2) sẽ trái TB25 (một cách tham số hóa cho cả bài) và kéo theo mạch 6. Tôi chỉ đề xuất tô màu và gắn nhãn; tác giả có muốn xét lại tham số không?
3. **Mục tiêu là một ước lượng.** Cả hai lượt tính tay đều có mục tiêu đến từ thế cờ kết thúc (0, rồi 1). Chưa trang nào có số cho trường hợp mục tiêu là một ước lượng chưa kết thúc (ví dụ 0,5 của một thế cờ mới gặp), nét làm TD khác Monte Carlo. Trường hợp đó nằm ở Bài tập 01.8(a) (ván ba, O đánh 6). Tác giả có cho phép một dòng kết quả từ đó ở L01-5-07, hay giữ dòng định tính "mục tiêu có thể còn là 0,5 khởi tạo" như đề xuất?

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần qua dòng dẫn "không cần biết O", nhưng (4.1) và việc nó cần $\sigma$ phải nhớ từ mạch 4 (L01-5-01 thiếu lời nhắc). |
| Hiểu trực quan thuật toán | 7,5 | Giữa 7 và 8: kể được các bước khớp listing và vết, nhưng vì sao mẫu thay được kỳ vọng và vì sao $\alpha<1$ không có trên trang (hình L01-5-02 chưa mô tả). |
| Mạch dẫn dắt | 7,5 | Giữa 7 và 8: thiếu bước cài đặt của NT-RL-14 cho thuật toán chính, mạch mở không nêu lại giới hạn của mạch 4, và L01-5-07 → L01-5-08 đặt "Bảo đảm" cạnh "không bảo đảm". |
| Trực quan hóa | 7,5 | Giữa 7 và 8: hình chính của ý tưởng và sơ đồ neo chưa có nội dung, công thức và đánh giá viết toàn bằng chữ, hình chạy tay hiện trước bảng. |
| Liên kết ví dụ–toán | 7,5 | Giữa 7 và 8: có thay số và màu, nhưng $\alpha$, $\tilde s'$ và ngoặc sai số chưa có nghĩa trên trang, và ví dụ là trường hợp ván hết. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa 7 và 8: điểm dừng không có trực giác trên ví dụ và không có ý chứng minh, ví dụ "chệch" ở L01-5-07 minh họa nhầm phương sai. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: các hàm con gắn với L01-5-01 và (5.1), còn dòng "thế cờ kết thúc: dừng, không sửa" chưa gắn với tính chất nào trên trang. |
