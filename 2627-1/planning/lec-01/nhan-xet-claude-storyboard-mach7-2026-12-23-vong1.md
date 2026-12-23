# Nhận xét của Claude CLI (thay Codex): storyboard mạch 7 "Tổng kết", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 8 trang (L01-7-00, L01-6-11, L01-7-01, L01-7-02, L01-7-03, L01-7-04, L01-7-05, L01-7-06).
- Điểm: Ý đồ của mạch 7,5; Trả lời câu hỏi trung tâm 7,5; Mạch dẫn dắt 7,5; Bảng phương pháp và giới hạn 7,5; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 7 "Tổng kết", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-7-01). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý storyboard Bài 01, mạch 7 "Tổng kết" (`L01-7-00` … `L01-7-06`)

Báo cáo dựa trên `storyboard-mach.md`, `storyboard-chung.md` và `ghi-chu.md` (mục 5, 6, Tóm tắt chương). Phần kể lại chỉ dùng mục "Mặt trang" và hình dự kiến.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 7 khép bài. Bài hỏi người chơi X học chọn nước đi tốt thế nào khi thắng thua chỉ biết ở cuối ván. Mạch đặt lại sơ đồ của bài, trả lời câu hỏi đó: X không cần mô hình của O, chỉ cần dời $V$ của mỗi thế cờ về giá trị kế tiếp. Sau đó mạch so ba cách chọn nước trên một bảng, mỗi hàng có giới hạn, và kết thúc bằng câu hỏi tự kiểm tra, bài tập, tài liệu.

Những chỗ sinh viên không kể lại được:
- Sơ đồ sáu khối gồm những khối nào, nối nhau ra sao: **không rút ra được từ trang chiếu (`L01-7-01`)**. Mặt trang chỉ ghi "khối 1, 5, 6 viền đậm" và câu "Chuỗi chính: bài toán, học giá trị, thăm dò". Không có nhãn của từng khối, không có mũi tên, không biết ba khối còn lại là gì.
- Vì sao ba khối giữa không thuộc chuỗi chính: **không rút ra được (`L01-7-01`)**. Ý "ba khối giữa là khái niệm thuật toán cần" chỉ nằm ở trường "ý chính".
- Năm từ khóa ở `L01-7-00` ứng với "bốn khái niệm và một phép cập nhật" thế nào: sinh viên phải đoán rằng "sai phân thời gian" là phép cập nhật.

### 2. Các phương pháp

**Phân tích một bước** (`L01-7-03`, hàng 1)
- Ý tưởng: tính trung bình của phần thưởng cộng giá trị thế cờ kế tiếp, dùng cách chơi $\sigma$ của O.
- Các bước bằng lời: cột "Quy tắc" chỉ ghi một đại lượng $\mathbb E[R_{t+1}+v(S_{t+1})]$. Bảng không nói đại lượng này dùng để chọn nước (lấy nước có đại lượng lớn nhất). Cách nó chọn nước: **không rút ra được (`L01-7-03`)**.
- Vì sao giải được bài toán: "đúng nếu $\sigma$ đúng". Sinh viên không biết "đúng" ở đây là cái gì: giá trị đúng hay nước tốt nhất.
- Khác phương pháp trước: đây là hàng đầu, không có hàng trước.

**Cập nhật, tham lam** (hàng 2)
- Ý tưởng (lấy từ `L01-7-02`): X dời $V$ của thế cờ về giá trị kế tiếp, không cần mô hình của O.
- Các bước bằng lời: hai chỗ **không rút ra được (`L01-7-02`, `L01-7-03`)**: "giá trị kế tiếp" là giá trị của thế cờ nào (thế cờ sau nước kế tiếp của X trong cùng ván), và "tham lam" nghĩa là chọn nước gì. Trang không nhắc rằng tham lam nghĩa là chọn nước có $V$ lớn nhất.
- Vì sao giải được vấn đề "kết quả chỉ biết ở cuối ván": **không rút ra được (`L01-7-02`)**. Không trang nào nói kết quả cuối ván lùi dần về các nước đầu qua chuỗi $V$. Đây lại là ý trả lời đúng vào vế "chỉ biết ở cuối ván" của câu hỏi.
- Khác hàng trên: dùng "ván đã chơi" thay cho "$\sigma$ của O" (đọc được từ cột "Dữ liệu dùng").
- Vì sao "bỏ sót nước tốt": **không rút ra được (`L01-7-03`)**. Lý do là chỉ nước được chọn mới được sửa, nhưng trang không ghi.

**Cập nhật, ε-tham lam** (hàng 3)
- Ý tưởng: như hàng 2 nhưng "bỏ sau thăm dò". "Bỏ" cái gì, và $\varepsilon$ là gì (xác suất đi một nước ngẫu nhiên): **không rút ra được (`L01-7-03`)**.
- Vì sao giải được giới hạn của hàng 2: `L01-7-02` có "mọi nước còn được thử", nên sinh viên đoán được thăm dò sửa lỗi "bỏ sót nước tốt".
- Bảo đảm: bảng ghi "hội tụ, đủ giả thiết" mà không nói giả thiết nào. `L01-7-02` nêu hai điều kiện (đối thủ cố định, mọi nước được thử). Hai điều kiện còn lại (bước học giảm dần, nước thăm dò không tạo cập nhật) **không có trên mạch 7**, dù liên kết 6 → 7 của `storyboard-chung.md` ghi "bốn giả thiết".
- Giới hạn "bảng quá lớn": lớn so với cái gì, và bước sửa kế tiếp là gì: **không rút ra được (`L01-7-03`)**.

### 3. Các công thức chính

- **$\mathbb E[R_{t+1}+v(S_{t+1})]$** (`L01-7-03`): sinh viên nhớ $R_{t+1}$ là phần thưởng của chuyển vừa xảy ra và $v(S_{t+1})$ là giá trị thế cờ kế tiếp. $\mathbb E$ lấy trung bình theo nước của O, đoán được nhờ cột "luật, $\sigma$ của O". Kết quả dùng để làm gì (lấy cực đại theo nước của X): **không rút ra được (`L01-7-03`)**.
- **$V\leftarrow V+\alpha\delta$** (`L01-7-03`): $V$ là ước lượng của thế cờ. Hai ký hiệu không được nhắc lại: $\alpha$ là bước học, tức tỉ lệ dời về mục tiêu, và $\delta$ là sai số TD, tức hiệu giữa $V$ kế tiếp và $V$ hiện tại. Cả hai **không rút ra được (`L01-7-03`)**: chúng được đặt ở `L01-5-03`/`L01-5-04`, cách hơn 15 trang. Nếu không có $\delta$, sinh viên không thấy "dời về giá trị kế tiếp" của `L01-7-02` và công thức trong bảng là cùng một phép cập nhật.

**Chỗ cần sửa trước hết:** `L01-7-01` (nhãn và mũi tên của sơ đồ), `L01-7-02` (cơ chế lùi kết quả, cách chọn nước, đủ bốn điều kiện), `L01-7-03` (nhắc nghĩa $\alpha$, $\delta$, $\varepsilon$; quy tắc hàng 1 phải là quy tắc chọn nước; giới hạn hàng 3).

---

## Góp ý theo trang

### `L01-7-00` Trang tiêu đề
- Nên xếp `p.strand-keys` theo thứ tự các khối của sơ đồ ở trang kế: "chính sách · giá trị · mô hình · sai phân thời gian · thăm dò" đã khớp nếu khối 2–4 là ba khái niệm. Storyboard cần ghi rõ điều đó ở `L01-7-01`. Ngoài ra không có góp ý.

### `L01-7-01` Sơ đồ của bài (Liên kết ví dụ–toán, Mạch dẫn dắt)
Storyboard chưa đặc tả hình. Đề xuất hình `so-do-neo.svg` như sau (nhãn mỗi cái ≤ 5 âm tiết để không bị tính vào số đếm):
- **Sáu khối, trái sang phải.**
  - Khối 1 "Bài toán", viền đậm, nhãn phụ "kết quả cuối ván".
  - Khối 2–4 xếp chồng trong một khung nhạt có nhãn "khái niệm dùng": "chính sách" (nhãn phụ "quy tắc chọn nước"), "giá trị" ("xác suất thắng"), "mô hình" ("cách chơi của O").
  - Khối 5 "Học giá trị (TD)", viền đậm, nhãn phụ "kết quả lùi về trước".
  - Khối 6 "Thăm dò (ε-tham lam)", viền đậm, nhãn phụ "thử mọi nước".
- **Mũi tên của chuỗi chính** mang giới hạn đã mở bước sau:
  - từ khối "mô hình" sang khối 5: "không biết O";
  - từ khối 5 sang khối 6: "bỏ sót nước tốt";
  - một mũi tên nét đứt ra khỏi khối 6: "bảng quá lớn", trỏ tới một ô mờ "mạng nơ-ron".
- **Hiện dần** theo sáu fragment như storyboard đã định.
- **Thêm một câu trên mặt trang:** "Ba khối giữa: khái niệm mà thuật toán dùng." (9 âm tiết; tổng trang khoảng 18).

Với hình này, sơ đồ đúng là chuỗi bài toán → thuật toán chính → cải tiến (TB32). Mỗi mũi tên nói lý do có khối sau, và cột "Giới hạn" của bảng có hình đối chiếu.

### `L01-7-02` Vấn đề trung tâm (Trả lời câu hỏi trung tâm)
1. **Thiếu điều kiện.** "Bảo đảm" nêu hai trong bốn điều kiện hội tụ. Thiếu "bước học giảm dần" và "nước thăm dò không tạo cập nhật" (ghi chú §6.3, dòng "Hội tụ"). Liên kết 6 → 7 trong `storyboard-chung.md` hứa "bốn giả thiết".
2. **Thiếu vế "chọn nước".** Câu hỏi là "học chọn nước đi tốt thế nào". Kết luận chỉ nói cách học $V$, không nói X chọn nước có $V$ lớn nhất và đôi khi thử nước khác.
3. **"Giá trị kế tiếp" mơ hồ.** Nên viết "về $V$ của thế cờ kế tiếp trong ván". Vế "thắng thua chỉ biết ở cuối ván" cần một ý định tính: kết quả cuối ván lùi dần về các nước đầu.
4. **Theo NT11**, trang kết luận của Tổng kết mang câu trả lời có điều kiện của từng mạch. Hiện trang chỉ có phần của mạch 5–6. Phần của mạch 3–4 (thắng thua thành lợi tức, giá trị là xác suất thắng, chọn nước cần giá trị) vắng mặt. Hình đề xuất ở `L01-7-01` mang phần này bằng nhãn phụ, không tốn âm tiết.

Trang đang ở 59/60, nên không thể thêm chữ. Đề xuất, giữ nguyên 7 trang:
- Chuyển hộp "**Câu hỏi:**" lên `L01-7-01` (19 âm tiết; trang đó thành khoảng 37/60). Câu hỏi đứng ngay trên sơ đồ, và các nhãn phụ của sơ đồ là đường trả lời.
- `L01-7-02` (đổi tiêu đề thành "Tổng kết: kết luận có điều kiện") chỉ còn:
  - "**Kết luận:** X chọn nước có $V$ lớn nhất, học $V$ từ ván đã chơi, không cần mô hình của O." (khoảng 21)
  - "**Bảo đảm:** $V$ tới xác suất thắng khi X chơi tốt nhất, nếu:" (khoảng 13), kèm bốn mục: "O giữ một cách chơi" · "$\varepsilon>0$ giữ nguyên, mọi nước còn được thử" · "bước học giảm dần" · "nước thăm dò không tạo cập nhật" (khoảng 24).
  - Tổng khoảng 58/60; bốn mục danh sách, đúng trần. Cần đo lại bằng `dem_mat_do.py`.
- Cơ chế "kết quả lùi về trước" nằm ở nhãn phụ khối 5 của sơ đồ.

### `L01-7-03` Bảng phương pháp (Bảng phương pháp và giới hạn)
1. **Hàng 1, cột Quy tắc**, ghi một đại lượng chứ không phải một quy tắc. Đề xuất: $\max_a\mathbb E[R_{t+1}+v(S_{t+1})]$. Cột Bảo đảm: "tối ưu nếu $\sigma$ đúng" thay cho "đúng nếu $\sigma$ đúng".
2. **Hàng 2–3** dùng $\alpha$, $\delta$ mà không nhắc nghĩa (NT9: cách hơn 5 trang). Đề xuất viết bằng lời:
   - hàng 2: "dời $V$ về $V$ kế tiếp";
   - hàng 3: "bỏ cập nhật sau thăm dò".
   Cách này cũng bớt số ký hiệu nội dòng. Hiện trang có 6 công thức nội dòng ($\mathbb E[\cdot]$, $\sigma$ ba lần, $V\leftarrow V+\alpha\delta$ hai lần) và tám ký hiệu khác nhau, vượt "≤ 4 ký hiệu nội dòng". Xem câu hỏi 1 cho tác giả.
3. **Tên hàng.** "cập nhật, tham lam" không khớp tên mạch 5. Đề xuất "TD, nước tham lam" và "TD, nước ε-tham lam". Khi đó tên hàng cho thấy hai hàng cùng phép cập nhật, chỉ khác cách chọn nước.
4. **Bảo đảm hàng 3** "hội tụ, đủ giả thiết" không nói giả thiết nào. Đề xuất "hội tụ, 4 điều kiện" và đặt bảng **trước** trang kết luận, để trang kết luận liệt kê đúng bốn điều kiện đó (xem trình tự bên dưới).
5. **Giới hạn hàng 3** "bảng quá lớn" không mở cải tiến nào trên mặt trang. Storyboard đã bỏ câu TD-Gammon ra khỏi ghi chú diễn giả. Mũi tên nét đứt "bảng quá lớn → mạng nơ-ron" trên sơ đồ `L01-7-01` nối giới hạn này với bước kế tiếp mà không tốn âm tiết. Có thể thêm "(TD-Gammon, mạch 1)" vào nhãn nếu `L01-1-09` đã có TD-Gammon.
6. **Ngân sách.** Thay chữ cho công thức làm tăng số đếm (hiện 54/60). Có thể bù bằng cách đổi tiêu đề cột "Dữ liệu dùng" thành "Dữ liệu" và giữ ô ≤ 4 chữ. Cần đo lại.
7. **Hình.** Nên vẽ một mũi tên cong từ ô "Giới hạn" của hàng $k$ xuống tên phương pháp của hàng $k+1$, hiện cùng fragment của hàng $k+1$. Khi đó ý "mỗi hàng sửa giới hạn của hàng trên" được vẽ ra, thay vì chỉ có ở trường "ý chính".

### `L01-7-04` Câu hỏi tự kiểm tra (Câu hỏi tự kiểm tra)
- Q1 ("Vì sao thế cờ X vừa thắng có $V=1$?") và Q3 ("Vì sao bỏ cập nhật sau nước thăm dò?") là câu khái niệm tốt, mỗi câu kiểm một phân biệt.
- Q2 ("O đổi cách chơi thì giả thiết nào hỏng?") chỉ hỏi nhắc lại một giả thiết, và lời giải gần như có sẵn ở `L01-7-02`. Thiếu câu vận dụng sang tình huống mới.
- Đề xuất: đổi tiêu đề thành "Tổng kết: câu hỏi tự kiểm tra" (trần 60 theo danh sách) và dùng bốn câu:
  1. giữ Q1;
  2. giữ Q3;
  3. "O đổi sang luôn đánh nước thắng ngay: bảng $V$ đã học cần gì để theo kịp?" (kiểm giả thiết đối thủ cố định và vai trò của bước học; ghi chú, câu ôn cuối chương 1, viết không dùng số);
  4. "X học bằng cách tự chơi với chính mình: bảo đảm hội tụ còn dùng được không?" (tình huống mới, kiểm điều kiện "O giữ một cách chơi"). Phương án khác: "Với $\varepsilon=0$, thuật toán trùng hàng nào của bảng?"
- Tổng khoảng 50/60, bốn mục.

### `L01-7-05` Bài tập về nhà
- Đúng bảng ánh xạ. Mục "Câu chuyện" nói mọi trang trừ trang tiêu đề đều hiện dần, nhưng trường "Dữ liệu" của trang này không có fragment. Cần thống nhất (tương tự ở `L01-7-06`).

### `L01-7-06` Tài liệu tham khảo
- Trang có **6 mục `<li>`, vượt "≤ 4 mục danh sách"**. Đề xuất gom lại:
  - li 1: Sutton–Barto;
  - li 2: Tesauro (TD-Gammon);
  - li 3: "Các ứng dụng ở mạch 1: Mnih và cs. (2015); Silver và cs. (2016); Ouyang và cs. (2022)";
  - liên kết Bài 02 đưa ra một `<p>` riêng, kèm nửa câu "Bài 02: các khái niệm này cho mọi môi trường". Ghi chú có câu "Bài 02 phát biểu các khái niệm này cho mọi môi trường", nhưng mặt trang hiện chưa có.

---

## Kiểm trình tự (NT-RL-14, TB32)

Trong mạch 7:
- **Đạt:** tổng kết định tính, không có số của ví dụ; có sơ đồ neo; bảng có bốn cột theo TB32 (quy tắc, dữ liệu, bảo đảm, giới hạn); có câu hỏi khái niệm.
- **Lệch 1, tính vào "Mạch dẫn dắt":** trang kết luận (`L01-7-02`) đứng trước bảng (`L01-7-03`). Câu "Bảo đảm" dựa trên hàng ε-tham lam, mà hàng này lúc đó chưa hiện. Liên kết 6 → 7 trong `storyboard-chung.md` cũng dẫn thẳng vào bảng. Nên xếp lại: sơ đồ kèm câu hỏi (`-01`) → bảng (`-02`) → kết luận có điều kiện (`-03`) → câu hỏi tự kiểm tra → bài tập → tài liệu. Vẫn 7 trang.
- **Lệch 2, tính vào "Mạch dẫn dắt":** sơ đồ neo chưa thể hiện chuỗi bài toán → thuật toán chính → cải tiến bằng mũi tên có lý do. Giới hạn cuối ("bảng quá lớn") không dẫn tới đâu.
- Yêu cầu "Câu hỏi:" và trang "Bài tập: …" chỉ áp cho mạch thuật toán, nên không áp cho mạch 7. Bài tập tổng hợp có lời giải đã đặt ở `L01-6-10`, `L01-6-11`.

Ngoài mạch 7, theo bảng ánh xạ của `storyboard-chung.md` (không tính vào điểm của mạch này):
- Mạch 1: có bài toán (`L01-1-05`), ví dụ (`-06`…`-08`), ứng dụng có nguồn (`-09`). Đạt.
- Mạch 5: có ý tưởng kèm cập nhật tay → listing (`L01-5-05`) → chạy tay ngay sau (`-06`) → đánh giá → bài tập. Đạt. Riêng bước **"điểm cần lưu ý khi cài đặt" không có trang** (dẫn GC-RL-20, vòng rút gọn), trong khi luật cố định yêu cầu thuật toán chính đi vòng đầy đủ. Đây là lệch trình tự của mạch 5. Xem câu hỏi 3 cho tác giả.
- Mạch 6: mở bằng giới hạn có số (`L01-6-01`), vòng rút gọn, có câu hỏi và bài tập. Đạt.
- Chu trình vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra của mạch 2–4: không kiểm được từ hai tệp đã cho.

---

## Câu hỏi cho tác giả

1. **Công thức trong ô bảng** có tính vào trần "≤ 4 ký hiệu nội dòng" không? Bộ đếm của storyboard ghi 0 công thức nội dòng cho `L01-7-03`, nhưng bảng có 6 công thức. Đề xuất viết bằng lời ở trên tránh được câu hỏi này trong cả hai cách hiểu.
2. **Trần của trang "Tổng kết: …" có hình** là 60 hay 30? Storyboard dùng 60 cho `L01-7-01`. Đề xuất ở đây giữ các nhãn hình ≤ 5 âm tiết, nên chịu được cả hai cách hiểu nếu trang không vượt 30. Với câu hỏi chuyển lên trang này thì trang có khoảng 37, nên **cần biết trần là 60**. Nếu trần là 30, giữ hộp câu hỏi ở trang kết luận và rút "Kết luận" còn "X chọn nước có $V$ lớn nhất, học $V$ từ ván đã chơi." (bỏ vế mô hình, vế này đã có ở cột "Dữ liệu" của bảng).
3. **Mạch 5 không có trang "điểm cần lưu ý khi cài đặt"** (GC-RL-20). Luật cố định yêu cầu thuật toán chính đi vòng đầy đủ. Muốn thêm trang thì deck lên 72, đúng trần, và luật đòi kèm trang được gộp hay bỏ. Tác giả chọn cách nào?
4. **"Liên kết ví dụ–toán" ở mạch Tổng kết.** Mốc 9 đòi "dòng thay số từ ví dụ", nhưng TB32 cấm số của ví dụ ở Tổng kết. Báo cáo này không trừ điểm vì thiếu dòng thay số, chỉ trừ vì $\alpha$, $\delta$ chưa có nghĩa trên trang. Tác giả xác nhận cách chấm này?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa mốc 7 và 8: thấy mạch để trả lời câu hỏi của bài, nhưng nội dung sơ đồ sáu khối ở `L01-7-01` không đặc tả nên sinh viên không kể lại được phần này. |
| Trả lời câu hỏi trung tâm | 7,5 | Giữa mốc 7 và 8: `L01-7-02` có kết luận và điều kiện, nhưng thiếu hai trong bốn điều kiện, thiếu vế chọn nước và cơ chế lùi kết quả cuối ván. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: kết luận đứng trước bảng mà nó dựa vào, sơ đồ không có mũi tên mang lý do, giới hạn cuối không dẫn tới đâu. |
| Bảng phương pháp và giới hạn | 7,5 | Giữa mốc 7 và 8: đủ ba hàng và năm cột, nhưng hàng 1 ghi đại lượng thay cho quy tắc, $\alpha$, $\delta$, $\varepsilon$ chưa nhắc nghĩa, "bảng quá lớn" không mở cải tiến kế tiếp. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: các thành phần của $\mathbb E[R_{t+1}+v(S_{t+1})]$ đọc được một phần, còn $\alpha$, $\delta$ trong $V\leftarrow V+\alpha\delta$ chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: bảo đảm hội tụ được nêu mà không gắn mỗi điều kiện với vai trò của nó; hai điều kiện vắng mặt. |
| Câu hỏi tự kiểm tra | 8 | Mốc 8: có câu khái niệm kiểm đúng phân biệt (Q1, Q3), nhưng thiếu câu vận dụng sang tình huống mới. |
