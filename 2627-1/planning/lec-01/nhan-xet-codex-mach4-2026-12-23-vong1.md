# Nhận xét của Claude CLI (thay Codex): mạch 4 "Chính sách, hàm giá trị và mô hình", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01.html` tại `d91b2a0` cộng thay đổi chưa commit; 13 trang (L01-4-00, L01-4-01, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-4-11, L01-4-12).
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Chính sách, hàm giá trị và mô hình" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01.html#/4

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 13 trang của phần này, đúng thứ tự trình chiếu (L01-4-00, L01-4-01, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-4-11, L01-4-12), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý: Mạch 4, "Chính sách, hàm giá trị và mô hình" (L01-4-00 → L01-4-12)

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên 13 trang, cùng những gì mạch 1–3 đã dạy.)*

### 1. Ý đồ của phần này

Ở mạch 3, lợi tức $G$ chỉ tính được khi ván đã xong. X phải chọn nước trước khi biết kết quả, nên cần một con số cho mỗi thế cờ và mỗi nước để so sánh (dòng dẫn L01-4-00). Phần này làm bốn việc:
- đặt tên cho cách chọn nước (chính sách) và cho con số đó (giá trị: lợi tức trung bình nếu đi tiếp theo chính sách);
- chỉ ra rằng chỉ cần ghi con số theo thế cờ;
- tính giá trị một nước bằng cách "nhìn trước một nước rồi tra giá trị", sau đó chọn nước lớn nhất;
- cho thấy phép tính này cần biết O (mô hình), mà X không biết O (L01-4-12). Câu trả lời "không tính được" mở đường cho mạch 5.

Trình tự đi từ thế cờ $q$ (đi một nước là hết ván) sang thế cờ $p$ (hai nước, dùng lại giá trị của $q$), rồi sang một giả thiết sai về O.

### 2. Các phương pháp

**a) Ghi giá trị theo thế cờ (Mệnh đề 01.14, L01-4-04)**
- *Ý tưởng:* nếu cả X lẫn O chỉ nhìn bàn cờ hiện tại thì đường đi tới bàn cờ đó không ảnh hưởng tương lai. Vì vậy mỗi bàn cờ chỉ cần một con số.
- *Cách làm:* ghi $v_\pi(s)$ một lần cho mỗi thế cờ. Gặp lại thế cờ đó qua đường khác thì tra.
- *Vì sao giải được vấn đề:* tránh tính lại cùng một phần cây.
- *Khác trước ở đâu:* mạch 2 nhấn mạnh rằng các lịch sử khác nhau; ở đây các lịch sử tới cùng thế cờ được gộp lại.
- **Không rút ra được từ trang chiếu (L01-4-04):** không có ví dụ hai lịch sử khác nhau cùng tới $q$. Dòng ví dụ chỉ ghi lại hai giá trị đã có ở L01-4-03. Trang cũng không nói điều gì xảy ra khi giả thiết bị vi phạm.

**b) Phân tích một bước (4.1) (L01-4-05, L01-4-06)**
- *Ý tưởng:* giá trị của nước $a$ bằng thưởng ngay cộng trung bình giá trị của các thế cờ sau nước đáp của O.
- *Cách làm:* X thử đánh $a$ và ghi thưởng ngay (0 nếu chưa thắng). Liệt kê các nước đáp của O, mỗi nước có một xác suất (ở đây là 1/3). Với mỗi thế cờ kết quả, tra giá trị (0 nếu ván đã hết). Cuối cùng cộng thưởng với trung bình các giá trị tra được.
- *Vì sao giải được vấn đề:* cây không phải mở tới cuối ván.
- *Khác trước ở đâu:* cây ở L01-1-07 đi tới khi biết thắng thua; ở đây cây dừng sau nước O rồi tra.
- **Không rút ra được từ trang chiếu (L01-4-05):** tra giá trị bớt được bao nhiêu việc so với L01-1-07.
  - Cây ở L01-4-05 trông giống hệt cây hai mức ở mạch 1.
  - Chỉ một lá được ghi "đã tính: 1", là lá $q$, vốn chỉ còn một nước nữa.
  - Lá "X 4, O 6: X không thắng, 0" mới thật sự cần thêm hai nước để tính, nhưng không được đánh dấu là tra.

**c) Giá trị thế cờ (4.2) và cách tính ngược (L01-4-07)**
- *Ý tưởng:* giá trị thế cờ bằng trung bình của (4.1) theo xác suất mà $\pi$ chọn từng nước.
- *Cách làm:* tính (4.1) cho từng nước, nhân với xác suất chọn rồi cộng lại.
- *Vì sao giải được vấn đề:* đây chính là con số cần ghi cho thế cờ trước đó.
- **Không rút ra được từ trang chiếu (L01-4-07):**
  - Thứ tự tính cả bảng chỉ có một câu: "ít ô trống hơn, tính ngược từ thế cờ kết thúc". Trang không có hình nào cho thấy lớp nào được tính trước và vì sao khi tới một lớp thì lớp sau đã có giá trị.
  - Lý do $\pi_w$ cho xác suất 1/4 ở $p$ không có trên trang này. Sinh viên phải tự ghép hai điều: "π_w: không thì chọn đều" ở L01-4-01 và "Không nước nào thắng ngay" ở L01-4-05.

**d) Nước tham lam (L01-4-09)**
- *Ý tưởng:* chọn nước có giá trị (4.1) lớn nhất; nếu bằng nhau thì chọn ô số nhỏ nhất.
- *Cách làm:* tính (4.1) cho mọi nước theo hàm $v$, rồi lấy nước lớn nhất.
- *Khác trước ở đâu:* $\pi_w$ chỉ nhìn nước thắng ngay, còn nước tham lam nhìn trước một nước và dùng giá trị.
- **Không rút ra được từ trang chiếu (L01-4-09): vì sao chọn nước tham lam là tốt.**
  - Trang chỉ cho thấy ô 9 có số 1 lớn nhất.
  - Trang không nói rằng đánh ô 9 rồi theo $\pi_w$ được 1, cao hơn $v_{\pi_w}(p)=\tfrac23$. Nói cách khác, nước tham lam cải thiện chính sách đã dùng để tính giá trị.
  - Trang cũng không nêu lý do chung: giá trị lớn nhất không nhỏ hơn trung bình (4.2).

**e) Có mô hình và phi mô hình (L01-4-10 → L01-4-12)**
- *Cách có mô hình:* cộng luật cờ với một giả định về O, rồi tính (4.1). Nếu giả định sai, như $\hat\sigma$, thì cả bốn nước đều cho 1, phá hòa chọn ô 1, nhưng nước này chỉ thắng 2/3.
- *Cách phi mô hình:* học giá trị từ các ván đã chơi; mạch 5 mới trình bày.
- **Không rút ra được từ trang chiếu (L01-4-10):** "thật ra chỉ thắng 2/3" ngầm coi O thật sự chọn đều, nhưng trang không nói O thật là gì.

### 3. Các công thức chính

| Công thức | Mỗi thành phần đo gì, làm gì | Chỗ không rút ra được |
|---|---|---|
| $\pi(a\mid h)\ge0,\ \sum_a\pi(a\mid h)=1$ (L01-4-02) | Xác suất chọn nước $a$ khi đã thấy lịch sử $h$; tổng bằng 1 nên đây là một cách bốc thăm nước đi. | Không có. |
| $v_\pi(h)=\mathbb E_\pi[G_t\mid H_t=h]$ (L01-4-03) | $G_t$ là tổng thưởng tới hết ván. Điều kiện là những gì đã xảy ra. $\mathbb E_\pi$ là trung bình nếu đi tiếp theo $\pi$. | L01-4-03 không nói phép trung bình còn chạy trên nước của O. Trong ví dụ $\tfrac12\cdot1+\tfrac12\cdot0$, trang không ghi "½ là chọn ô 6 hoặc ô 9; 1 là thắng, 0 là hòa", nên phải ghép với bảng ở L01-4-01. |
| $v_\pi(s)$ (L01-4-04) | Cùng con số cho mọi lịch sử tới $s$. | Xem mục 2a. |
| (4.1) (L01-4-06) | Vế trái là lợi tức trung bình nếu ở $s$ đánh $a$ rồi theo $\pi$. $R_{t+1}$ là thưởng ngay sau nước X. $v_\pi(S_{t+1})$ là giá trị thế cờ kế tiếp, bằng 0 khi ván hết. $\mathbb E$ ngoài là trung bình theo nước đáp của O. | Số $\tfrac13$ trong dòng thay số không được gắn với cách O chọn. "Giá trị sau" dễ lẫn với thế cờ sau nước đi $\tilde s$ của mạch 3: trang không nói $S_{t+1}$ là thế cờ đến lượt X, sau nước của O. Dòng "$a=9$" không ghi $s=p,\ \pi=\pi_w$. |
| (4.2) (L01-4-07) | (1) là xác suất $\pi$ chọn $a$; (2) là giá trị (4.1) của nước đó; tổng là trung bình có trọng số. | Lý do có số $\tfrac14$ (xem mục 2c). |
| $G_t=R_{t+1}+G_{t+1}$ (L01-4-08) | Nhắc lại từ mạch 3. | Không có. |
| $a^*\in\arg\max_a\mathbb E[R_{t+1}+v(S_{t+1})\mid\cdot]$ (L01-4-09) | Lấy nước có giá trị một bước lớn nhất; $v$ có thể chỉ là ước lượng. | Không có ý nghĩa "cải thiện" (mục 2d). |

---

## Phân tích từ góc nhìn sinh viên

**Điểm mạnh**
- Cả mạch theo đúng một ví dụ chung ($q$ rồi $p$), đúng luật TB25. Đi từ $q$ (một nước) sang $p$ (dùng lại $q$) là một bậc thang tự nhiên.
- Màu được dùng nhất quán: cam cho thưởng, xanh cho giá trị sau. Màu xuất hiện ở L01-4-05 trước khi có công thức ở L01-4-06, rồi được giữ ở L01-4-07 và L01-4-09. Sinh viên thấy số trước, gặp công thức sau.
- Mọi công thức đều có một dòng thay số.
- Trang về giả thiết sai $\hat\sigma$ (L01-4-10) là điểm sáng. Nó nối nước tham lam, quy tắc phá hòa và mô hình trong một ví dụ có hậu quả cụ thể: được 2/3 thay vì 1.
- Câu hỏi ở L01-4-12 đóng mạch đúng chỗ và dẫn sang mạch 5.

**Chỗ sinh viên vấp**
1. **L01-4-09:** nước tham lam xuất hiện thẳng bằng định nghĩa. Trang không nêu vấn đề ("đã có giá trị từng nước, chọn nước nào?"), không có trực giác, và không nói vì sao chọn như vậy tốt hơn. Đây là chỗ hụt lớn nhất của câu hỏi "vì sao thuật toán làm được".
2. **L01-4-05:** tiêu đề hứa "tra giá trị thay vì đi hết cây", nhưng hình gần như là cây ở L01-1-07. Lá duy nhất được ghi "đã tính" lại là lá tầm thường nhất.
3. **L01-4-06:** số $\tfrac13$ và ký hiệu $S_{t+1}$ chưa có nghĩa trên trang. Riêng $S_{t+1}$ dễ lẫn với $\tilde s$ của mạch 3, trong khi mạch 5 lại dùng $V(\tilde s)$.
4. **L01-4-04:** đây là một mệnh đề về cấu trúc (nhiều lịch sử dẫn tới một thế cờ), nhưng trang chỉ có chữ và không có ví dụ.
5. **L01-4-07, L01-4-08:** cách tính ngược và chuỗi chứng minh là quá trình, nhưng đều viết bằng chữ.
6. **L01-4-11:** hình chỉ có tên các hộp. Định nghĩa "dự báo phần thưởng, trạng thái kế tiếp" không nói dự báo từ cái gì (thế cờ và nước đi). Mục tiêu "Phân biệt chính sách, hàm giá trị và mô hình" (L01-1-03) cũng không có chỗ nào trong mạch đặt ba khái niệm cạnh nhau.
7. **L01-4-10:** trang không nói O thật chọn đều, nên "thật ra" là một giả định ngầm.
8. **Nhỏ:**
   - Cùng một lá được ghi "X không thắng" ở L01-4-05 nhưng "O chặn ô 6: 0" ở L01-4-10.
   - Đánh số không đều: "Mệnh đề 01.14" có số, còn mệnh đề ở L01-4-06 và L01-4-07 thì không.

---

## Kiểm trình tự (NT-RL-14)

Đây là mạch khái niệm của bài khái niệm (Bài 01). Thuật toán chính của bài (TD) nằm ở mạch 5, nên mạch này đi theo trình tự **vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra**. Mạch này không có listing, không có chạy tay, và không đòi trang "Bài tập:".

| Khái niệm | Vấn đề | Trực giác | Ví dụ | Phát biểu | Vận dụng | Kiểm tra |
|---|---|---|---|---|---|---|
| Chính sách | L01-4-00, L01-4-01 | L01-4-01 | L01-4-01 | L01-4-02 | L01-4-02 | không có |
| Hàm giá trị | L01-4-00 | L01-4-03, đặt *sau* phát biểu | L01-4-01, cột "X thắng" | L01-4-03 | L01-4-03 | không có |
| Mệnh đề 01.14 | chỉ ở tiêu đề ("để tra lại") | một dòng ý tưởng chứng minh | **thiếu** | L01-4-04 | L01-4-05 | không có |
| (4.1) | tiêu đề L01-4-05 | L01-4-06 | L01-4-05 | L01-4-06 | L01-4-06 | không có |
| (4.2) | **thiếu** | L01-4-07, đặt sau | không có ví dụ trước | L01-4-07 | L01-4-07 | không có |
| Nước tham lam | **thiếu** | **thiếu** | không có | L01-4-09 | L01-4-09 | gián tiếp ở L01-4-10 |
| Mô hình | L01-4-10 | L01-4-10 | L01-4-10 | L01-4-11 | L01-4-11 | L01-4-12 |

**Điểm trừ cho "Mạch dẫn dắt":**
- **L01-4-09:** nước tham lam thiếu cả vấn đề lẫn trực giác. Đây là chỗ lệch rõ nhất.
- **L01-4-04:** Mệnh đề 01.14 thiếu ví dụ, nên trang đi thẳng từ định nghĩa trên lịch sử sang kết luận trên thế cờ.
- **L01-4-07:** (4.2) không nêu vì sao cần giá trị của cả thế cờ $p$ (để thế cờ đứng trước tra lại).
- **L01-4-00:** trang có dòng dẫn, trái NT-RL-18. Khi bỏ dòng này, lý do của mạch phải chuyển sang L01-4-01, nhưng hiện L01-4-01 chưa có câu nêu vấn đề.
- **Không trừ:**
  - Chỉ có một "Câu hỏi:" (L01-4-12) và câu này kiểm tra mô hình; luật chỉ đòi một câu hỏi mỗi mạch.
  - Không có trang "Bài tập:", vì đây không phải mạch thuật toán.

---

## Đề xuất (theo thứ tự ưu tiên, không thêm trang)

Deck hiện có 72 trang, đúng trần (mạch 1: 10, mạch 2: 9, mạch 3: 9, mạch 4: 13, mạch 5: 12, mạch 6: 12, mạch 7: 7). Vì vậy mọi đề xuất dưới đây đều sửa ngay trên trang hiện có.

1. **L01-4-09: cho thấy vì sao chọn nước tham lam là tốt** (cho tiêu chí Hiểu trực quan thuật toán và Từ lý thuyết đến thuật toán).
   - Thay dòng "Ở $p$, theo $v_{\pi_w}$:" bằng một hình cột: bốn cột cho bốn nước ở $p$, cao $\tfrac23,\tfrac13,\tfrac23,1$, tô màu xanh như ở L01-4-05.
   - Kẻ một đường ngang nét đứt ở $\tfrac23$, nhãn "$v_{\pi_w}(p)$: trung bình".
   - Tô đậm cột ô 9, nhãn "$a^*$".
   - Thêm một dòng: "Nhận xét. Lớn nhất không nhỏ hơn trung bình (4.2): đánh $a^*$ rồi theo $\pi$ không kém $\pi$."
   - Giữ dòng "Hàm $v$ có thể là ước lượng" để nối sang mạch 5.
   - Trang có hình thì trần là 30 âm tiết; bỏ dòng "Ở $p$…" thì trang còn khoảng 30.

2. **L01-4-05: làm cho việc tra giá trị nhìn thấy được.**
   - Chuyển nhãn "tra" từ lá $q$ sang lá **X 4, O 6**. Vẽ thế cờ nhỏ (ô 1 và ô 9 trống, đến lượt X), dưới đó là cây con màu xám có nhãn "không đi tiếp", và ghi "tra: 0".
   - Đặt tên cột giá trị lá màu xanh là "$v_{\pi_w}$ sau nước O", để thấy mọi lá đều là một lần tra.
   - Dưới cây, thêm trục ngang "4 ô trống → 2 ô trống" với mũi tên "tính ngược". Như vậy trang mang sẵn trực giác của L01-4-07.
   - Mọi nhãn trong hình giữ ≤ 5 âm tiết. Trang hiện ở khoảng 28 trên trần 30.

3. **L01-4-06: cho mọi số hạng có nghĩa.**
   - Sửa chú thích (2) thành "giá trị thế cờ đến lượt X, sau nước O; 0 khi hết".
   - Thêm vào dòng chú thích: "$\mathbb E$: trung bình theo nước đáp của O, ở đây mỗi nước $\tfrac13$".
   - Viết dòng thay số thành "$s=p,\ \pi=\pi_w,\ a=9:\ \dots$" (công thức hiển thị nên không tốn ký hiệu nội dòng).

4. **L01-4-07: thêm lý do của $\tfrac14$ và vẽ cách tính ngược.**
   - Sửa chú thích (1) thành "ở $p$ không có nước thắng ngay, $\pi_w$ chọn đều: $\tfrac14$".
   - Tô bốn số $\tfrac23,\tfrac13,\tfrac23,1$ trong dòng thay số bằng màu của (4.1), cho thấy chúng lấy từ L01-4-05.
   - Thay câu "Trực quan…" bằng hình ba lớp: "0 ô trống: kết thúc" → "$q$: 2 ô" → "$p$: 4 ô", với mũi tên ngược chiều ghi "tính trước".

5. **L01-4-04: vẽ ví dụ cho mệnh đề.**
   - Dùng lại hình "Cùng quan sát nhưng khác lịch sử" của mạch 2: hai dãy nước khác nhau cùng dẫn tới bàn $q$, hội về một ô ghi "$v_\pi(q)$".
   - Viết dòng ý tưởng chứng minh thành nhãn trên mũi tên đi ra từ $q$: "tương lai chỉ từ $q$".
   - Trang hiện khoảng 28 âm tiết, vừa trần 30 khi có hình.

6. **L01-4-03:**
   - Đặt nhãn dưới ví dụ: "chọn 6" dưới $\tfrac12\cdot1$ và "chọn 9, hòa" dưới $\tfrac12\cdot0$, giống cách làm ở L01-1-07.
   - Sửa câu Trực quan thành "Lợi tức trung bình theo nước của X (theo $\pi$) và của O."

7. **L01-4-10:**
   - Đổi tiêu đề cột thành "O thật: chọn đều".
   - Thay "nên không đi ô 9" bằng "ô 9 thật được 1" để thấy cái giá của mô hình sai.
   - Dùng cùng nhãn lá như ở L01-4-05.

8. **L01-4-11: dùng hình để phân biệt ba khái niệm.**
   - Hàng trên: $p$ → (chính sách chọn) X 9 → (mô hình: luật + O) ba thế cờ, mỗi thế cờ $\tfrac13$, thưởng 0 → (giá trị: tra) 1, 1, 1 → (4.1) = 1.
   - Hàng dưới giữ nguyên: "ván đã chơi → học giá trị từ ván", nhãn *model-free*.
   - Sửa định nghĩa thành: "từ thế cờ và nước đi, dự báo phần thưởng và thế cờ kế tiếp".
   - Hình này phục vụ trực tiếp mục tiêu "Phân biệt…" mà không cần thêm trang "So sánh".

9. **L01-4-01** (để tuân NT-RL-18, chuyển dòng dẫn khỏi L01-4-00):
   - Thêm một câu nêu vấn đề, khoảng 7 âm tiết: "Thắng hay không tùy quy tắc chọn."
   - Để giữ trang ≤ 30 âm tiết, rút tiêu đề cột "chọn ô 6 / chọn ô 9" thành "ô 6 / ô 9" và bỏ tiêu đề "Quy tắc".

10. **L01-4-08:** thay ba dòng chữ ở lượt bấm 2–4 bằng một chuỗi đẳng thức hiển thị, hiện dần từng phần, mỗi bước có nhãn dưới: "đệ quy", "kỳ vọng toàn phần theo $s'$", "Mệnh đề 01.14: quá khứ không còn ảnh hưởng". Trang vẫn đủ ≤ 2 công thức hiển thị.

11. **L01-4-12:** rút gọn lời giải để giải thích cả phương án sai (A): "(C): luật thiếu $\sigma$; coi O chọn đều là đoán, có thể sai như $\hat\sigma$." Trang vẫn ≤ 40 âm tiết.

12. **Đồng nhất:** đánh số mệnh đề theo một kiểu: hoặc mọi mệnh đề đều có số ghi chú (01.14, 01.15, …), hoặc tất cả chỉ ghi số phương trình.

---

## Câu hỏi cho tác giả

1. **Mạch 4 là mạch khái niệm hay mạch thuật toán?** L01-7-02 xếp "phân tích một bước" thành một hàng phương pháp, có quy tắc cập nhật, bảo đảm và giới hạn. Nếu tính là mạch thuật toán thì cần thêm trang "Bài tập: …" ở cuối mạch. Deck đang đúng 72 trang, nên muốn thêm phải bỏ hoặc gộp một trang khác. Tôi đã chấm theo cách hiểu đây là mạch khái niệm và không trừ điểm.
2. **Dòng dẫn ở L01-4-00:** NT-RL-18 (2026-12-23) bỏ dòng dẫn ở trang tiêu đề mạch. Các mạch 2, 3, 5, 6, 7 cũng còn dòng dẫn. Tác giả có muốn sửa đồng loạt không? Nếu sửa, câu nêu vấn đề ở L01-4-01 (đề xuất 9) cần có trước.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8: dòng dẫn L01-4-00 và câu hỏi L01-4-12 cho thấy vì sao cần mạch, nhưng mục Kể lại còn chỗ hở (lý do chọn nước tham lam ở L01-4-09, việc tra giá trị bớt được gì ở L01-4-05), và dòng dẫn phải bỏ theo NT-RL-18. |
| Hiểu trực quan thuật toán | 8 | 8: kể được các bước của phân tích một bước bằng lời, nhưng bước then chốt "chọn nước tham lam" chỉ có công thức argmax, không có lý do cải thiện (1 > 2/3). |
| Mạch dẫn dắt | 8 | 8: mỗi trang đẩy câu hỏi thêm một bước từ $q$ sang $p$ rồi sang mô hình; còn lệch trình tự ở L01-4-09 (thiếu vấn đề và trực giác), L01-4-04 (thiếu ví dụ), và dòng dẫn ở L01-4-00. |
| Trực quan hóa | 8 | 8: cây ở L01-4-05 và L01-4-10 mang ý chính, nhưng cấu trúc ở L01-4-04, cách tính ngược ở L01-4-07 và chuỗi chứng minh ở L01-4-08 vẫn viết bằng chữ, còn hình ở L01-4-11 chỉ có tên hộp. |
| Liên kết ví dụ–toán | 8,5 | 8: mọi công thức có dòng thay số và màu nhất quán, nhưng $\tfrac13$ và $S_{t+1}$ ở L01-4-06 cùng lý do có $\tfrac14$ ở L01-4-07 chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | 8: (4.1) và (4.2) có cả ví dụ lẫn trang ý tưởng chứng minh, nhưng Mệnh đề 01.14 thiếu trực giác trên ví dụ (L01-4-04). |
| Từ lý thuyết đến thuật toán | 8 | 8: (4.1) sinh ra từ hệ thức đệ quy và Mệnh đề 01.14 rồi dẫn tới nước tham lam, nhưng nước tham lam không được gắn với tính chất "lớn nhất ≥ trung bình (4.2)" ở L01-4-09. |
