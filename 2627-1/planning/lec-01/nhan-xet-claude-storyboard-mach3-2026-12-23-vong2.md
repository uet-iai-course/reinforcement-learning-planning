# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Phần thưởng và lợi tức", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 12 trang (L01-3-01, L01-3-02, L01-3-03, L01-3-04, L01-3-05, L01-3-06, L01-3-07, L01-3-08, L01-3-00, L01-2-08, L01-1-09, L01-4-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach3-2026-12-23-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,93).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Phần thưởng và lợi tức", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-3-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sửa 2: storyboard mạch 3 "Phần thưởng và lợi tức" (Bài 01)

**Phạm vi.** Mạch 3 là mạch khái niệm (`khai-niem`), nên các yêu cầu của mạch thuật toán không áp vào đây: listing, chạy tay, cài đặt, đánh giá, "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Trình tự được kiểm theo chu trình vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra.

---

## Kể lại như sinh viên

*(Chỉ dựa trên mục "Mặt trang" và hình dự kiến của L01-3-00 … L01-3-08.)*

### 1. Ý đồ của phần này

Từ thế cờ $p$, nước X 4 dẫn tới ván thắng, còn nước X 1 dẫn tới ván thua. Ở cả hai ván, phần thưởng của nước đầu đều bằng 0, nên phần thưởng một bước không cho biết nước nào tốt hơn (L01-3-01). Phần này cộng mọi phần thưởng đến sau một nước thành lợi tức. Lợi tức bằng thưởng kế tiếp cộng lợi tức từ bước sau, nên tính ngược được từ cuối ván. Tính ngược cho hai ván thì được 1 và 0, và hai nước được phân biệt (L01-3-04). Sau đó phần này lấy kỳ vọng của lợi tức làm mục tiêu. Với mã hóa (1, 0, 0), kỳ vọng đó là xác suất thắng. Cuối cùng phần này phát biểu bài toán: thế cờ sau nước đi, quy tắc $\sigma$ của O, luật một bước và mục tiêu của X.

Chỗ em chưa kể lại trọn:
- **Vì sao chuyển từ lợi tức của một ván sang kỳ vọng.** Em chỉ đoán được từ hình ở L01-3-06: một nước mở ra ba nhánh, rồi lấy trung bình. Không dòng hay nhãn nào nói "một nước dẫn tới nhiều ván". Hình cũng không cho biết vì sao ba nhánh được lấy trung bình đều: **không rút ra được từ trang chiếu (L01-3-06)**.
- **Thế cờ sau nước đi dùng để làm gì.** Em kể được nó là gì: X quyết định nó, còn phần ngẫu nhiên nằm ở O. Nhưng em không nói được vì sao cần đặt tên riêng cho nó: **không rút ra được từ trang chiếu (L01-3-07)**.

### 2. Các thủ tục xuất hiện trong mạch

Mạch không có thuật toán. Có ba thủ tục mà em phải tự làm lại được.

**(a) Tính lợi tức ngược (L01-3-03, L01-3-04)**
- *Ý tưởng:* một số đã tóm được phần ván còn lại, nên lợi tức của bước này chỉ cần cộng thêm một phần thưởng.
- *Cách làm:* ở cuối ván, lợi tức bằng 0. Lùi một bước thì cộng phần thưởng của chuyển đó vào số ở hàng trên. Lặp lại tới đầu ván. Ván thắng cho 0, rồi 1, rồi 1. Ván thua cho 0, rồi 0.
- *Vì sao giải được vấn đề:* lợi tức đầu ván gom cả phần thưởng 1 đến muộn. Dòng đóng ở L01-3-04 nói thẳng: "1 và 0, dù $R_1$ như nhau". Phần này kể lại được.
- *Hơn cộng thẳng ở đâu:* em kể được "mỗi hàng một phép cộng". Nhưng ở Tic-tac-toe mọi $G_t$ trước chuyển cuối đều bằng nhau. Dòng robot chỉ cho $G_0=0{,}7$, nên em không thấy các lợi tức giữa chừng khác nhau. Em hiểu được một phần.

**(b) Lấy kỳ vọng theo nước của O (L01-3-06)**
- Từ "X 1 ở $p$", O có ba cách đi. Hai nhánh X thắng (1), một nhánh O thắng (0). Trung bình là 2/3.
- Em không biết vì sao sau "O 4" thì X thắng. Hình không ghi nước X 9.
- Em không biết vì sao lấy trung bình đều: **không rút ra được từ trang chiếu (L01-3-06)**. Chỉ hình ở L01-3-08 mới ghi "O chọn đều".

**(c) Luật một bước (L01-3-07, L01-3-08)**
- *Ý tưởng:* X đặt quân. Nếu ván chưa hết thì O đi. Nếu ván vẫn chưa hết thì lại đến phiên X.
- *Cách làm:* em ghép được từ ba nhãn ví dụ. Nhánh "X 6 ở $q$": X thắng và hết ván. Nhánh "X 1, O 9": O đi rồi thắng. Nhánh "X 4, O 1": O đi, chưa ai thắng, đến phiên X.
- *Chỗ em không kể lại được:* hình dự kiến chỉ ghi "sơ đồ rẽ nhánh của một bước". Em không biết các nút hỏi gì và được xét theo thứ tự nào. Em không biết mỗi lá được thưởng bao nhiêu. Em không biết có nhánh hòa (bàn đầy) hay không: **không rút ra được từ trang chiếu (L01-3-08)**.
- *Mâu thuẫn:* mũi tên trên hình ghi "O chọn đều", còn câu bên dưới ghi "$\sigma$ … mà X không biết". Em không hiểu vì sao X lại không biết (L01-3-08).

### 3. Công thức chính

- **$G_t=R_{t+1}+(R_{t+2}+\dots+R_T)$ (L01-3-02).**
  - (1) là thưởng của chuyển ngay sau bước $t$. (2) là mọi thưởng về sau, tới cuối lượt.
  - Thay số: ván thắng cho $0+1=1$, ván thua cho $0$.
  - $T$ đếm gì? Em phải tự suy từ "(T=2)" và "(T=1)" ghép với số mũi tên trên hình ở L01-3-01. Mặt trang không nói $T$ là số nước X đã đi. Đây là chỗ phải đoán.
- **$G_t=R_{t+1}+G_{t+1}$ (L01-3-03).**
  - (1) là thưởng kế tiếp, màu gạch. (2) là lợi tức từ bước sau, màu xanh, ứng với ngoặc trong "từ q: 1".
  - Nhãn "hết thưởng: 0" giải thích $G_T=0$. Nhưng mặt trang viết "Với $t<T$ **và** $G_T=0$", nên em đọc nó như một giả thiết phải thêm vào. Thực ra đó là hệ quả của định nghĩa.
  - Trên trang không có phép cộng $0+1=1$. Em phải tự cộng hai nhãn của hình.
- **"Kỳ vọng của $G_0$ là xác suất thắng" (L01-3-06).**
  - Hình cho thấy $G_0$ chỉ nhận 1 hoặc 0, và trung bình 2/3 bằng tỉ lệ nhánh thắng. Phần này kể lại được.
  - "Kỳ vọng theo nước của O, với trọng số bằng nhau" thì không có trên trang này.
- **$\sigma(\cdot\mid\tilde s)$ (L01-3-08).** Dấu "$\cdot$" là gì, và $\sigma$ cho ra cái gì (xác suất của từng ô trống): **không rút ra được từ trang chiếu (L01-3-08)**.
- **"Mục tiêu của X: làm lớn kỳ vọng của $G_0$" (L01-3-08).** Trang không nói X làm lớn nó bằng cách nào (bằng cách chọn nước). Chỗ nối sang chính sách ở mạch 4 vì thế còn ngầm.

---

## Đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất (nhận xét trước) | Trạng thái | Đánh giá |
|---|---|---|
| L01-3-08: thay bảng bằng sơ đồ rẽ nhánh, gắn ba nhãn ví dụ | Làm một phần | Đã có tên hình, ba nhãn ví dụ và mũi tên "O chọn đều". **Chưa mô tả nút và lá**, nên người dựng không có đặc tả, sinh viên không kể lại được luật. |
| L01-3-08: chuyển $\sigma$ sang đây, thêm dòng mục tiêu, sửa ý chính | Làm đủ | Tốt. Mỗi trang L01-3-07, L01-3-08 còn một phần tử mới. |
| L01-3-08: giải nghĩa "$\cdot$" ("phân phối trên ô trống"); gỡ mâu thuẫn "chọn đều / không biết" | Chưa làm | Hai lỗi lần trước vẫn còn. |
| Đổi chỗ ví dụ tính ngược và câu hỏi | Làm đủ | Bảng đứng trước. Câu hỏi về $G_{t+1}$ là trường hợp mới, bảng không trả lời sẵn. Tốt. |
| L01-3-04: dòng đầu nêu ý chính, dòng đóng "1 và 0" | Làm đủ | Câu hỏi của mạch đã đóng trên mặt trang. |
| L01-3-04: màu $\tA$, $\tB$; thứ tự fragment | Làm đủ | Fragment hiện theo thứ tự tính, khớp hàng bảng. Hết mâu thuẫn. |
| L01-3-04: mũi tên từ ô $G$ hàng trên xuống số hạng xanh hàng dưới | Chưa làm | Vẫn còn ích (xem bên dưới). |
| L01-3-04: dòng robot có đường tính | Làm một phần | Đã có "ba bước, mỗi bước −0,1, rồi +1". Nhưng "bước" ở đây trùng nghĩa với bước thời gian $t$, mà robot có 4 bước. Dòng này cũng chưa cho thấy các $G_t$ giữa chừng khác nhau. |
| L01-3-06: nhãn "Giả thiết:", dòng mã hóa, hình nhánh X 1 | Làm đủ | Tốt nhất trong các sửa đổi: "kỳ vọng" đã có dòng thay số. Còn thiếu "O chọn đều" và nước X 9 trên hình. |
| L01-3-01: vẽ cả hai ván, đặt lượt ở đây | Làm đủ | Tốt. Riêng nhãn $T$ đã bỏ theo NT25 mà chưa có chữ thay, nên nghĩa của $T$ còn phải đoán. |
| L01-3-02: đổi tiêu đề, thay số hai ván, bỏ $G_T=0$ | Làm đủ | Tốt. |
| L01-3-03: hình ngoặc lồng nhau, bỏ "(Mệnh đề 01.9)" | Làm đủ | Hình tốt. Dòng thay số $G_0=0+1=1$ bị bỏ thay vì đưa vào hình. Câu "và $G_T=0$" đọc như giả thiết. |
| L01-3-07: tiêu đề, dòng lý do, ngoặc "một bước", sửa "năm bàn" | Làm gần đủ | Dòng lý do mới nói được "là gì", chưa nói "dùng để làm gì". Nhãn "S0", "S1" còn ghi "cần sửa". |
| L01-3-00: dòng khóa đủ năm khái niệm | Làm đủ | Tốt. |
| L01-3-02: "Trực quan." nói đúng điều định nghĩa khẳng định | Làm đủ | Tốt. |
| Cụm 2 thiếu kiểm tra | Chưa làm | Trang trống cuối cùng đã dùng cho L01-3-05, deck ở 72/72. Có cách sửa không thêm trang (xem bên dưới). |

Nhìn chung, bản sửa xử lý tốt cụm lợi tức (L01-3-01 … L01-3-05). Cụm này giờ kể lại được trọn. Chỗ còn yếu dồn vào ba trang cuối, nhất là L01-3-08.

---

## Đối chiếu trình tự (chu trình khái niệm)

| Bước | Cụm 1: lợi tức | Cụm 2: mục tiêu và bài toán |
|---|---|---|
| Vấn đề | L01-3-01 (có) | **thiếu**: L01-3-06 mở thẳng bằng "Giả thiết:" |
| Trực giác | L01-3-01 dòng cuối; "Trực quan." ở L01-3-02, L01-3-03 | hình L01-3-06; L01-3-07 dòng 2 (một nửa) |
| Ví dụ | hai ván ở L01-3-01, thay số ở L01-3-02 | hình L01-3-06, L01-3-07 |
| Phát biểu | L01-3-02, L01-3-03 | L01-3-06, L01-3-07, L01-3-08 |
| Vận dụng | L01-3-04 | nhãn ví dụ trên hình L01-3-08 |
| Kiểm tra | L01-3-05 | **thiếu** |

Các điểm trừ của **Mạch dẫn dắt**:
1. **L01-3-05 → L01-3-06: kiểm tra nằm giữa mạch.** Sau trang kiểm tra còn ba trang có khái niệm mới ($\tilde s$, $\sigma$, mục tiêu), và không trang nào kiểm chúng.
2. **L01-3-06: thiếu vấn đề mở.** Chỗ chuyển từ "một con số của một ván" sang "kỳ vọng" không có lý do trên mặt trang.
3. **L01-3-07: lý do còn một nửa.** Trang nói $\tilde s$ là gì, chưa nói vì sao cần nó.

---

## Góp ý theo trang

Mọi đề xuất dưới đây giữ nguyên 72 trang. Số âm tiết là ước tính, cần đo lại bằng `dem_mat_do.py`.

### Ưu tiên 1: chỗ sinh viên không kể lại được

**L01-3-08 (Hiểu trực quan thuật toán, Trực quan hóa, Liên kết ví dụ–toán)**
- **Ghi đặc tả hình `luat-mot-buoc.svg` vào mục 10.1.** Mọi nhãn ≤ 5 âm tiết nên không tính vào số đếm.
  - Gốc: bàn "đến phiên X". Mũi tên "X đặt quân" dẫn tới nút "X thắng?".
  - "X thắng?" có → lá "thưởng 1, hết ván", nhãn ví dụ "X 6 ở q".
  - "X thắng?" không → nút "bàn đầy?". Có → lá "thưởng 0, hòa".
  - "bàn đầy?" không → bàn viền đậm "sau nước đi", cùng kiểu với L01-3-07.
  - Từ bàn viền đậm: mũi tên "O đi", nhãn phụ "ví dụ: chọn đều", dẫn tới nút "O thắng hay đầy?".
  - "O thắng hay đầy?" có → lá "thưởng 0, hết ván", nhãn ví dụ "X 1, O 9".
  - "O thắng hay đầy?" không → lá "thưởng 0, đến phiên X", nhãn ví dụ "X 4, O 1". Mũi tên cong quay về gốc.
  - Hình này cho thấy thứ tự xét, phần thưởng ở mỗi lá và nhánh hòa. Nó cũng cho thấy hai nhánh cuối đều đi qua nước của O.
- **Giải nghĩa $\sigma$ và gỡ mâu thuẫn.** Thay dòng 1 bằng: "O chọn ô trống của $\tilde s$ với xác suất $\sigma(\cdot\mid\tilde s)$ cố định, X không biết." Nhãn "ví dụ: chọn đều" trên hình cho thấy chọn đều chỉ là cách của ví dụ, nên hết mâu thuẫn.
- **Nối sang mạch 4.** Đổi dòng 2 thành "Mục tiêu của X: chọn nước để làm lớn kỳ vọng của $G_0$." Chữ "chọn nước" chuẩn bị cho khái niệm chính sách ở mạch 4.
- Tổng khoảng 29/30 âm tiết, 3 ký hiệu nội dòng.

**Thứ tự cuối mạch (Mạch dẫn dắt): chuyển "Câu hỏi:" (L01-3-05) ra sau L01-3-08.**
- Thứ tự mới: L01-3-04 → giả thuyết → thế cờ sau nước đi → bài toán → câu hỏi.
- Giữ nguyên đề, đổi lời giải thành: "(B): nhánh X thắng kết thúc ván ngay, nên $T=t+1$; số 1 nằm trong $G_t$." (khoảng 35/40)
- Như vậy một câu hỏi kiểm cả hai cụm: hệ thức đệ quy và nhánh đầu của luật một bước. Trang kiểm tra cũng về đúng cuối chu trình mà không thêm trang.
- Câu hỏi đứng ngay trước mạch 4, sát chỗ hiểu nhầm về $G_T$ gây lỗi mục tiêu ở mạch 5.

**L01-3-06 (Ý đồ của mạch, Mạch dẫn dắt)**
- Đặt nhãn tiêu đề hình trên gốc: "một nước, nhiều ván". Đây là vấn đề mở của cụm 2, nằm trong nhãn ≤ 5 âm tiết nên không tốn âm tiết.
- Ghi "O chọn đều" trên ba nhánh, để thấy vì sao trung bình lấy trọng số bằng nhau.
- Đổi lá thành "X 9, thắng: 1", "X 9, thắng: 1", "O thắng: 0", để thấy vì sao sau O 4 và O 6 thì X thắng.
- Có thể đổi thêm lá thành "lợi tức 1" và "lợi tức 0", nối thẳng với "$G_0$" trên dòng chữ.

### Ưu tiên 2: chỗ phải đoán

**L01-3-07 (Từ lý thuyết đến thuật toán, Mạch dẫn dắt)**
- Đổi dòng 2 thành "Chọn nước là chọn $\tilde s$; phần ngẫu nhiên chỉ nằm ở nước của O." (khoảng 29/30)
- Câu này nói được công dụng: so sánh các nước là so sánh các $\tilde s$. Đó đúng là điều mạch 5 cần khi đặt bảng $V$ trên $\tilde s$.
- Nhãn ngoặc dưới ba bàn đầu viết thành "một bước, thưởng 0", khớp nhãn của L01-3-01.
- Chuyển việc sửa nhãn "S0", "S1" từ "cần sửa" thành yêu cầu dựng chính thức ở mục 10.2.

**L01-3-03 (Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh)**
- Đưa $G_T=0$ vào công thức hiển thị: $G_t=\underbrace{\tA{R_{t+1}}}_{(1)}+\underbrace{\tB{G_{t+1}}}_{(2)},\qquad G_T=0$. Dòng chữ còn "**Mệnh đề.** Với $t<T$:". Nhãn "hết thưởng: 0" trên hình giải thích vì sao $G_T=0$, nên không còn đọc nó như giả thiết.
- Đổi nhãn ngoặc ngoài thành "từ p: 0 + 1 = 1". Nhãn có 5 token, không tính âm tiết. Phép thay số trở lại trên trang mà không cần công thức hiển thị thứ hai.
- Tùy chọn: "**Chứng minh.** Tách $R_{t+1}$ khỏi tổng; còn lại là $G_{t+1}$." kèm "**Trực quan.** Một số tóm phần ván còn lại." Khoảng 30/30, 4 ký hiệu nội dòng.

**L01-3-01 (Liên kết ví dụ–toán)**
- Đổi dòng 1 thành "Mỗi ván là một lượt (episode); lượt dừng sau $T$ nước của X." (khoảng 29/30)
- Ở L01-3-02, "(T=2)" và "(T=1)" khi đó đọc được ngay: $T$ là số mũi tên của mỗi hàng. Cách này không cần ký hiệu trong hình (NT25).

**L01-3-04 (Trực quan hóa, Hiểu trực quan thuật toán)**
- Thêm mũi tên mảnh màu `term-b` từ ô $G_t$ của mỗi hàng xuống số hạng xanh của hàng ngay dưới. Mũi tên hiện cùng fragment của hàng dưới. Nó vẽ ra câu "mỗi hàng cộng một phần thưởng vào lợi tức hàng trên".
- Đổi dòng robot thành "Robot di chuyển ba lần (−0,1 mỗi lần) rồi hút rác (+1): $G_3,\dots,G_0=1;\ 0{,}9;\ 0{,}8;\ 0{,}7$." (khoảng 39/40)
  - Vẫn là một dòng kết quả, đúng TB25.
  - Bỏ được chữ "bước" bị trùng nghĩa.
  - Cho thấy điều Tic-tac-toe không cho thấy: khi phần thưởng khác 0 ở nhiều bước, các $G_t$ khác nhau, và mỗi số chỉ cách số sau một phép cộng.

### Ưu tiên 3: tinh chỉnh

- **L01-3-06:** "mục tiêu nào cũng là làm lớn…" mạnh hơn nguồn. Ghi chú viết "mô tả được bằng việc làm lớn…". Đề xuất "**Giả thiết:** mọi mục tiêu đều viết được thành làm lớn kỳ vọng tổng phần thưởng." Để vừa trần, rút dòng 2 thành "Với $(1,0,0)$ cho (thắng, hòa, thua), kỳ vọng của $G_0$ là xác suất thắng." (khoảng 29/30)
- **Sổ sách (`storyboard-chung.md`, bảng ký hiệu):** hai dòng chưa theo bản sửa 2.
  - Dòng "lượt, $T$" vẫn ghi trang đặt và tên tiếng Anh ở `L01-3-02`. Nay là `L01-3-01`.
  - Dòng "$\sigma$" vẫn ghi `L01-3-07`. Nay là `L01-3-08`.
  - Cần sửa để kiểm NT9 và NT21 không lệch.
- **Mục "Câu chuyện":** viết "Giả thiết phần thưởng" trong khi thuật ngữ là "giả thuyết phần thưởng". Nên thống nhất.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Có hai chỗ cần tác giả xác nhận, không tính vào điểm:
1. Tác giả có đồng ý chuyển "Câu hỏi:" ra cuối mạch không? Nếu muốn giữ câu hỏi ngay sau bảng, cụm 2 sẽ không có bước kiểm tra trong khi deck ở trần 72 trang.
2. NT25 có cho phép nhãn số thuần như "từ p: 0 + 1 = 1" trong hình (L01-3-03) không, hay chỉ cấm ký hiệu như $S_0$, $R_1$?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa 8 và 9: cụm lợi tức kể lại trọn mục đích và lý do, nhưng vì sao cần kỳ vọng (L01-3-06) và vì sao cần $\tilde s$ (L01-3-07) chưa rút ra được từ mặt trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: tính ngược kể lại đủ bước và lý do, nhưng luật một bước ở L01-3-08 không kể lại được vì hình dự kiến thiếu nút, nhánh hòa và phần thưởng ở lá. |
| Mạch dẫn dắt | 8 | Mốc 8: các trang cụm 1 nối chặt, nhưng kiểm tra nằm giữa mạch (L01-3-05) và L01-3-06 mở mà không có vấn đề. |
| Trực quan hóa | 8,5 | Giữa 8 và 9: hai ván, ngoặc lồng nhau, nhánh X 1 và một bước đều được vẽ; còn thiếu đặc tả sơ đồ L01-3-08 và mũi tên nối hàng ở bảng L01-3-04. |
| Liên kết ví dụ–toán | 8,5 | Giữa 8 và 9: $R_{t+1}$, $G_{t+1}$ và kỳ vọng đều có dòng hay hình thay số, nhưng $\sigma(\cdot\mid\tilde s)$ chưa có nghĩa trên trang (L01-3-08) và $T$ phải đoán (L01-3-01). |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa 8 và 9: định nghĩa và mệnh đề có trực giác, hình và dòng chứng minh; $G_T=0$ còn đọc như giả thiết (L01-3-03). |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa 8 và 9: bảng tính ngược là hệ thức đệ quy viết thành hàng; $\tilde s$ chưa gắn với việc chọn nước, mục tiêu chưa nói "chọn nước" (L01-3-07, L01-3-08). |
