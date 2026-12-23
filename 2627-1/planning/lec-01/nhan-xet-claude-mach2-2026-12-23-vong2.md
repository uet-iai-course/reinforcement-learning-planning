# Nhận xét của Claude CLI (thay Codex): mạch 2 "Tác tử, môi trường và tín hiệu học", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01-b.html` tại `d91b2a0` cộng thay đổi chưa commit; 9 trang (L01-2-00, L01-2-01, L01-2-02, L01-2-03, L01-2-04, L01-2-05, L01-2-06, L01-2-07, L01-2-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-mach2-2026-12-23-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Tác tử, môi trường và tín hiệu học" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01-b.html#/2

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 9 trang của phần này, đúng thứ tự trình chiếu (L01-2-00, L01-2-01, L01-2-02, L01-2-03, L01-2-04, L01-2-05, L01-2-06, L01-2-07, L01-2-08), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-2-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sửa: Mạch 2, "Tác tử, môi trường và tín hiệu học" (L01-2-00 … L01-2-08)

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên 9 trang, cộng những gì Mạch 1 đã dạy.)*

### 1. Ý đồ của phần này

Mạch 1 kết thúc ở chỗ: cây trò chơi cho mỗi nước một con số, nhưng phải biết O chơi thế nào, mà X không biết. Mạch này cho thấy một ván đã chơi vẫn ghi lại được mà không cần biết O (L01-2-01). Cách làm là coi bàn cờ cùng O là "môi trường". Mỗi bước, môi trường trả cho X một phản hồi gồm thế cờ mới và một số thưởng (L01-2-02, L01-2-03).

Mạch đi theo thứ tự sau:
- một ván cụ thể (X 4, O 1, X 6);
- vòng tương tác và dãy ký hiệu O₀, A₀, R₁, …;
- tách trạng thái khỏi quan sát, rồi gom mọi thứ đã có thành lịch sử;
- chỉ ra phần thưởng là loại tín hiệu học gì. Nó khác nhãn ở bốn điểm, mỗi điểm dẫn tới một công cụ của các mạch sau: lợi tức, sai phân thời gian, thăm dò (L01-2-08).

**Không rút ra được từ trang chiếu (L01-2-05, L01-2-06):** vì sao câu hỏi của mạch cần đến trạng thái, quan sát và lịch sử. Ở Tic-tac-toe, Oₜ = Sₜ, nên hai trang robot trông như một đoạn rẽ ngang. Trang không nói các khái niệm này dùng vào việc gì ở phần sau.

### 2. Các phương pháp xuất hiện

Mạch không có thuật toán. Có hai cách làm, và một khái niệm đóng vai cách làm (lịch sử).

**(a) Vòng tương tác: ghi một ván thành dãy**
- *Ý tưởng:* X thấy thế cờ rồi chọn ô. Môi trường (bàn cờ và O) đáp lại bằng thế cờ mới và một số thưởng.
- *Các bước bằng lời:*
  - X nhìn thế cờ và chọn một ô.
  - Môi trường đặt quân X, O đánh một nước, rồi môi trường trả về thế cờ mới và thưởng: 1 nếu X thắng, 0 trong mọi trường hợp khác.
  - Lặp lại cho tới khi ván dừng. Ván dừng thì không còn quan sát kế tiếp.
- *Vì sao giải được vấn đề:* nước của O nằm trong phản hồi (L01-2-03 "Trực quan.", L01-2-04). X chỉ ghi điều đã xảy ra, không cần biết O chọn với xác suất nào.
- *Khác cây trò chơi:* cây tính trước mọi nước của O; vòng tương tác chỉ ghi lại một ván đã chơi.
- *Chỗ phải đoán (L01-2-02):* phần thưởng mang chỉ số t+1 đã đoán được nhờ nhãn "thưởng sau nước đi" và thứ tự A₀, R₁ ở L01-2-03. Nhưng mũi tên "quan sát: thế cờ" vừa là Oₜ tác tử nhận, vừa là Oₜ₊₁ môi trường trả, và hình không ghi ký hiệu nào. Sinh viên phải tự ghép chữ với mũi tên.

**(b) Lịch sử như cách phân biệt hai tình huống có cùng quan sát (L01-2-06)**
- *Ý tưởng:* hai robot cùng thấy "sạch". Robot "chưa đi phải" và robot "phải, phải" khác nhau ở lịch sử.
- *Vì sao cần:* robot đã đi "phải, phải" có thể suy ra mình còn một bước tới bụi. Ý này **không rút ra được từ trang chiếu (L01-2-06)**: trang chỉ nói lịch sử "phân biệt hai robot", không nói phân biệt để làm gì. Trang cũng không nói hai robot cùng xuất phát ở ô 1.

**(c) Học tăng cường, so với học có giám sát (L01-2-07, L01-2-08)**
- *Ý tưởng:* học từ phần thưởng của hành động mà tác tử tự chọn.
- *Bằng lời:* ở p, X 1 và X 4 đều nhận 0 ngay sau nước đi. Chỉ phần sau của ván mới phân biệt hai nước (X 1 thua, X 4 "0, rồi 1"). Học có giám sát thì được nhãn "ô 9" ngay.
- *Khác học có giám sát (bảng L01-2-08):*
  - tín hiệu là số 0 hoặc 1, không phải nhãn đúng;
  - tín hiệu đến trễ;
  - dữ liệu phụ thuộc nhau (có X 4 mới có q);
  - dữ liệu do nước X chọn sinh ra (đánh X 1 thì không gặp q).
- *Chỗ không rút ra được:*
  - Nhãn chân hình "không chỉ ô 9" và tiêu đề "phần thưởng không chỉ nước đúng" (L01-2-07). Tiếng Việt đọc "không chỉ" tự nhiên là "không những". Phải đoán đây là "không chỉ ra".
  - Vì sao nhãn "ô 9" lại cần người biết O, tức vì sao học có giám sát không dùng được ở đây (L01-2-07).
  - Ô "không giám sát" (đám chấm, "không nhãn") học cái gì, và nó dính gì tới ván cờ (L01-2-07).
  - Vì sao "có X 4 mới có q" lại dẫn tới "sai phân thời gian". Trang chỉ có tên (L01-2-08).

### 3. Các công thức chính

**Dãy tương tác O₀, A₀, R₁, O₁, A₁, R₂ = p, 4, 0, q, 6, 1 (L01-2-03)**
- O₀ = p: thế cờ X thấy.
- A₀ = 4: ô X chọn.
- R₁ = 0: điểm môi trường chấm sau nước đó; chưa thắng nên là 0.
- O₁ = q: thế cờ mới, đã gồm nước O 1, vì t đếm nước của X.
- A₁ = 6: ô X chọn tiếp.
- R₂ = 1: X thắng.
- Ván dừng nên không có O₂.

Kể lại được đầy đủ.

**Lịch sử Hₜ = (O₀, A₀, R₁, …, Aₜ₋₁, Rₜ, Oₜ) (L01-2-06)**
- Hₜ là mọi thứ tác tử đã thấy, đã chọn và đã nhận, tới quan sát hiện tại. Nó dừng trước Aₜ vì Aₜ là thứ đang chọn.
- Thay số: H₁ = (p, 4, 0, q).
- Lịch sử của hai robot không viết được: thưởng của robot chưa được nêu. Lịch sử khác nhau thì dẫn tới điều gì cũng **không rút ra được từ trang chiếu (L01-2-06)**.

**Sₜ, Oₜ và Oₜ = Sₜ (L01-2-05)**
- Oₜ: phần tác tử thấy. Robot thấy "sạch" hoặc "bẩn" ở ô mình đứng.
- Sₜ: cùng Aₜ quyết định phân phối phản hồi. "Phản hồi" đã được gắn nhãn ở hình L01-2-02 là quan sát cộng thưởng.
- Ở Tic-tac-toe, Oₜ = Sₜ vì O chỉ dựa vào bàn cờ. Lý do này nay đã có trên trang.
- **Chỗ mâu thuẫn ví dụ–định nghĩa (L01-2-05):** hình ghi "còn 3 bước" và "còn 2 bước" là "khác trạng thái". Nhưng theo định nghĩa trên trang, hai ô này cho cùng phản hồi một bước: đi "phải" đều thấy "sạch", thưởng như nhau. Theo định nghĩa đó thì chúng phải cùng trạng thái. Vì sao chúng khác **không rút ra được từ trang chiếu**. Định nghĩa thiếu vế "trạng thái kế tiếp".

**R₁ = 0 cho cả X 1 và X 4 (L01-2-07)**
- Thưởng ngay sau nước đi như nhau, nên không phân biệt được hai nước.

Kể lại được.

---

## Đề xuất lần trước đã được thực hiện thế nào

| Trang | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| L01-2-00 | Bỏ dòng dẫn; từ khóa thêm "lịch sử", "tín hiệu học" | Đã làm | Tốt. Năm cụm từ khóa khớp nội dung mạch. |
| L01-2-01 | Gắn nhãn "tác tử", "môi trường" vào hình | Chưa làm | L01-2-02 vẫn đưa ra cùng lúc năm thuật ngữ mới. |
| L01-2-02 | Ghi Aₜ, Oₜ₊₁, Rₜ₊₁ lên mũi tên | Làm một phần | Đã có nhãn "thưởng sau nước đi" và ngoặc "phản hồi", nên chỉ số t+1 suy ra được. Ký hiệu vẫn chưa lên hình. |
| L01-2-03 | Hình dòng thời gian thay underbrace | Chưa làm | Có thêm "Trực quan. t đếm nước của X, nước người chơi O nằm trong O₁". Câu này giải quyết đúng chỗ khó nhất. Tiêu đề nêu tên ván cũng tốt. |
| L01-2-04 | Thêm "không có O₁" | Đã làm | Tốt. |
| L01-2-04 | Dời về cuối mạch, kiểm cả ý "thưởng khác nhãn" | Chưa làm | Ý chính của mạch vẫn không có câu kiểm tra. |
| L01-2-05 | Đưa vấn đề "cùng quan sát, khác trạng thái" vào hình | Đã làm | Tốt: ngoặc xanh "cùng quan sát", ngoặc cam "khác trạng thái". |
| L01-2-05 | Định nghĩa Sₜ: "quyết định thưởng và trạng thái kế tiếp" | Làm một phần | Thêm "phân phối" nhưng vẫn là "phản hồi". Phần thiếu chính là chỗ mâu thuẫn ở mục 3. |
| L01-2-05 | "O chỉ nhìn bàn cờ: Oₜ = Sₜ" | Đã làm | Tốt. Khớp giả thiết Mệnh đề 01.14. |
| L01-2-06 | Hình trước định nghĩa | Đã làm | Tốt. Thêm "chưa đi phải" và "phải, phải" là đúng tinh thần lịch sử. |
| L01-2-06 | "Kết luận: lịch sử cho biết …" | Chưa làm | Vẫn chưa thấy lịch sử dùng để làm gì. |
| L01-2-07 | Đổi tiêu đề, bỏ phần "phần thưởng trong lịch sử" | Đã làm | Có lỗi chữ: "không chỉ" đọc thành "không những". |
| L01-2-07 | Ô tăng cường hai nhánh từ p | Đã làm | Tốt: "X 1: 0, thua" và "X 4: 0, rồi 1". |
| L01-2-07 | Bỏ ô "không giám sát", thêm chú thích "cần biết O" | Chưa làm | Tác giả giữ "ba dạng"; xem Câu hỏi cho tác giả. |
| L01-2-08 | Cột "Dẫn tới" và hiện dần | Đã làm | Tốt: mạch đã có chỗ chốt ý, nối sang lợi tức, sai phân thời gian, thăm dò. |
| L01-2-08 | Tiêu đề cột "Học tăng cường (ván từ p)"; ô ghi đặc điểm chung trước | Làm một phần | Cột ghi "Ván từ p", không nói là học tăng cường. Chỉ hàng "trễ, đến sau X 6" có đặc điểm chung đứng trước. |

Nhìn chung, bản sửa xử lý tốt các chỗ thuộc về cấu trúc: trang tiêu đề, thứ tự hình rồi định nghĩa ở L01-2-06, chốt ý ở cuối mạch, lý do của Oₜ = Sₜ. Các chỗ về ký hiệu trên hình (L01-2-02, L01-2-03) và câu kiểm tra cuối mạch chưa được làm.

---

## Đối chiếu trình tự (NT-RL-14, mạch khái niệm)

Mạch 2 không có thuật toán, nên không đòi "Thuật toán.", chạy tay hay "Bài tập: …". Trình tự cần có là vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra.

| Khối | Vấn đề | Trực giác | Ví dụ | Phát biểu | Vận dụng | Kiểm tra |
|---|---|---|---|---|---|---|
| Vòng tương tác (2-01…2-04) | 2-01 ✓ | 2-01 ✓ | 2-03 ✓ | 2-02 ✓ | 2-03 ✓ | 2-04 ✓ |
| Trạng thái, quan sát (2-05) | hình ✓, nhưng hệ quả chưa thấy | hình ✓ | robot ✓ | ✓ (thiếu vế trạng thái kế tiếp) | Oₜ = Sₜ ✓ | **thiếu** |
| Lịch sử (2-06) | hình ✓ | hình ✓ | H₁ ✓ | ✓ | ✓ | **thiếu** |
| Tín hiệu học (2-07, 2-08) | "R₁ = 0 cả hai nước" ✓ | hình ✓ | ✓ | định nghĩa Học tăng cường ✓ | bảng ✓ | **thiếu** |

Chỗ lệch trình tự, tính vào tiêu chí **Mạch dẫn dắt**:
1. **L01-2-04 → L01-2-05:** đang ở Tic-tac-toe thì chuyển sang robot. Lý do chuyển (Tic-tac-toe có Oₜ = Sₜ nên không minh họa được) nằm ở dòng cuối L01-2-05, sau hình và định nghĩa.
2. **L01-2-06 → L01-2-07:** từ lịch sử sang "ba dạng tín hiệu học" không có câu nối. Cầu nối tự nhiên là "trong H₁, R₁ = 0", nhưng trang 2-07 không gọi lại.
3. **Kiểm tra:** câu hỏi duy nhất nằm ở 2-04. Ba khối sau, trong đó có ý chính "phần thưởng không phải nhãn", không có câu kiểm tra.

---

## Góp ý theo trang

Cả bài có 72 trang (10 + 9 + 9 + 13 + 12 + 12 + 7), đã ở trần. Mọi đề xuất dưới đây giữ nguyên số trang.

**L01-2-01** (tinh chỉnh)
- Dưới chữ "X chọn" thêm nhãn nhỏ "tác tử". Dưới "bàn cờ và O đáp" thêm "môi trường". Mỗi nhãn ≤ 5 âm tiết nên không tính vào trần.
- Khi đó L01-2-02 chỉ còn gắn ký hiệu, không phải đưa ra năm thuật ngữ cùng lúc. Trần "≤ 1 phần tử mới" của 2-02 cũng nhẹ đi.

**L01-2-02** (ưu tiên)
- Ghi ký hiệu lên mũi tên:
  - mũi tên cam: "nước đi Aₜ";
  - hai mũi tên xanh: "quan sát Oₜ₊₁" và "thưởng Rₜ₊₁".
- Trong hộp Tác tử thêm một dòng nhỏ "nhận Oₜ".
- Thêm một vạch mảnh dưới hình "bước t → t+1".
- Như vậy sinh viên thấy ngay mũi tên trả về Oₜ₊₁ và Oₜ₊₁ trở thành Oₜ của bước sau. Không phải đọc câu định nghĩa để ghép.

**L01-2-03**
- Cách rẻ nhất: tô màu trong công thức theo đúng màu mũi tên ở 2-02, Aₜ màu cam, Oₜ và Rₜ₊₁ màu xanh lá. Dùng các macro tô màu (\tA, \tB, …) mà deck đã dùng ở mạch sau. Màu đã mang nghĩa "chọn / phản hồi", nên có thể bỏ dòng "(1) thấy · (2) chọn · (3) đánh giá".
- Cách đầy đủ hơn, nếu tác giả muốn:
  - đặt trên công thức một dải bốn bàn cờ thu nhỏ của 2-01: p, sau X 4, q, sau X 6;
  - dưới mỗi bàn ghi ký hiệu O₀, O₁; trên mỗi mũi tên ghi A₀ = 4, R₁ = 0, A₁ = 6, R₂ = 1;
  - cuối dải đặt dấu chặn "dừng".
- Khi đó trang thành trang có hình (trần 30). Phải bỏ dòng chú thích (1)(2)(3) và rút câu "X thắng cho phần thưởng 1, còn lại 0" vào nhãn hình.

**L01-2-04** (ưu tiên: thành câu kiểm tra cuối mạch)
- Dời trang ra sau L01-2-08 và đổi câu hỏi để kiểm cả ý chính:
  - "Câu hỏi: từ p, X 1 rồi O 9 thắng. (a) Viết dãy tương tác. (b) Dãy này có cho X biết ô 9 là nước tốt nhất?"
  - "Lời giải:" giữ dòng hiển thị O₀ = p, A₀ = 1, R₁ = 0, rồi "không có O₁. (b) Không: R₁ = 0 chỉ báo thua, không chỉ ra ô 9."
- Câu "nước của người chơi O nằm trong phản hồi" đã có ở "Trực quan." của 2-03 nên bỏ được.
- Ước tính khoảng 40 âm tiết, nằm trong trần.
- Như vậy câu kiểm tra cuối mạch gói cả dãy tương tác lẫn "thưởng không phải nhãn". Nó cũng mở thẳng sang 3-01 (hai ván từ p).

**L01-2-05** (ưu tiên: sửa định nghĩa)
- Sửa định nghĩa thành "Trạng thái Sₜ: cùng Aₜ quyết định phân phối của thưởng và trạng thái kế tiếp". Dùng chữ, không thêm ký hiệu nội dòng, vì trang đã đủ 4.
  - Như vậy "còn 3 bước" và "còn 2 bước" khác nhau đúng theo định nghĩa: đi "phải" thì tới "còn 2 bước" và "còn 1 bước".
  - Định nghĩa cũng khớp "Mô hình dự báo phần thưởng, trạng thái kế tiếp" ở L01-4-11.
- Trên hình, cạnh mũi tên "phải" ở ô 1 và ô 3, ghi hai nhãn ngắn kết quả quan sát: "→ sạch" và "→ bẩn". Sinh viên thấy cùng quan sát, cùng hành động mà phản hồi khác. Đó là lý do phải tách trạng thái khỏi quan sát.
- Trang đang sát trần 30. Phần chữ thêm vào định nghĩa (khoảng 3 âm tiết) bù bằng cách rút dòng cuối thành "Tic-tac-toe: O chỉ dựa vào bàn, Oₜ = Sₜ". Chạy lại `deck_lint.py` để kiểm.
- Đưa lý do chuyển sang robot lên trước: đổi nhãn dưới bàn cờ "X thấy cả bàn" thành "Oₜ = Sₜ". Người đọc thấy ngay bên trái là trường hợp trùng, bên phải là trường hợp tách.

**L01-2-06**
- Sửa lỗi dàn trang: dấu phẩy đang rơi xuống đầu dòng (", phân biệt hai robot:").
- Định nghĩa không nên kèm ví dụ. Viết thành "Định nghĩa. Lịch sử (history) Hₜ: mọi dữ liệu tác tử có khi chọn Aₜ." Đưa "phân biệt hai robot" vào hình.
- Dưới ngoặc "khác lịch sử" thêm nhãn "suy ra: còn 1 bước". Ghi rõ nhãn đầu là "từ ô 1".
- Trang còn khoảng 5 âm tiết trống. Thêm một dòng "Ý nghĩa: chính sách ở Mạch 4 chọn theo Hₜ". Dòng này nói lịch sử dùng vào đâu, và lấp chỗ "Ý đồ" ở mục 1.

**L01-2-07** (ưu tiên: sửa chữ)
- Đổi "không chỉ" thành "không chỉ ra":
  - tiêu đề: "Ba dạng tín hiệu học: phần thưởng không chỉ ra nước đúng";
  - nhãn chân hình: "không chỉ ra ô 9".
- Dưới "nhãn: ô 9" thêm chú thích nhỏ "cần biết O". Chú thích này nối với 2-01 và cho thấy vì sao không dùng được nhãn.
- Nếu giữ ô "không giám sát", thêm nhãn "tìm cụm" dưới đám chấm để ô này có nội dung.
- Biến câu "Ở p, X 1 và X 4 cùng nhận R₁ = 0" thành cầu nối từ 2-06, đặt lên đầu trang: "Trong H₁, R₁ = 0; X 1 cũng nhận R₁ = 0".

**L01-2-08**
- Tiêu đề cột thứ ba: "Học tăng cường: ván từ p".
- Sửa chữ hoa "Học tăng cường" giữa tiêu đề thành chữ thường cho thống nhất.
- Ô cột học tăng cường: ghi đặc điểm chung trước, như hàng "trễ" đã làm:
  - "phụ thuộc: có X 4 mới có q";
  - "X tự sinh: X 1 thì không gặp q".
- Cột "Dẫn tới", hàng Tín hiệu: "phần thưởng" là vòng tròn, vì phần thưởng đã định nghĩa ở 2-02. Đổi thành "giả thuyết phần thưởng", đúng trang L01-3-05.
- Trang đang sát trần 60. Bù số âm tiết bằng cách:
  - chuyển "(supervised learning)" sang L01-2-07, nơi có học có giám sát lần đầu trên hình;
  - rút "ngay với mỗi mẫu" thành "ngay".

---

## Câu hỏi cho tác giả

Các điểm dưới đây không tính vào điểm.
1. **Ví dụ robot và luật một ví dụ chung (TB25).** Robot là ví dụ thứ hai, chiếm hình của hai trang (L01-2-05, L01-2-06) và quay lại ở L01-3-04. Ở Tic-tac-toe, Oₜ = Sₜ nên không có cách nào trong luật để minh họa trạng thái khác quan sát. Tác giả có coi đây là ngoại lệ được phép?
2. **L01-2-02 và trần "≤ 1 phần tử mới".** Tác giả có tính "vòng tương tác" là một phần tử? Nếu không, cách sửa trong luật là đưa "tác tử", "môi trường" vào nhãn hình ở L01-2-01 (đã đề xuất ở trên).
3. **Ô "không giám sát" ở L01-2-07.** Tác giả giữ "ba dạng" (theo Sutton–Barto §1.1) dù ô này không được dùng ở 2-08 hay mạch nào khác. Nếu chủ ý giữ, đề xuất chỉ thêm nhãn "tìm cụm". Nếu không, bỏ ô này để trang tập trung vào so sánh nhãn với thưởng.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: L01-2-01 và cột "Dẫn tới" ở L01-2-08 cho thấy mạch cần gì và đi tới đâu, nhưng vai trò của trạng thái và lịch sử với câu hỏi của mạch không có trên trang (L01-2-05, L01-2-06). |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: vòng tương tác kể lại được bằng lời kèm lý do, nhưng "không chỉ ô 9" phải đoán nghĩa và vì sao nhãn cần biết O chưa có (L01-2-07). |
| Mạch dẫn dắt | 8 | Mốc 8: đã có chốt ý cuối mạch và L01-2-06 đi hình trước, nhưng 2-06→2-07 thiếu câu nối, lý do chuyển sang robot đặt cuối 2-05, và ba khối sau không có câu kiểm tra. |
| Trực quan hóa | 8 | Mốc 8: hình 2-01, 2-05, 2-06, 2-07 mang ý chính, nhưng dãy tương tác (L01-2-03) vẫn chỉ là công thức và hình vòng tương tác (L01-2-02) chưa ghi ký hiệu. |
| Liên kết ví dụ–toán | 8 | Mốc 8: dãy và H₁ được thay số đủ, nhưng định nghĩa Sₜ ("phân phối phản hồi") không phân biệt được "còn 3 bước" với "còn 2 bước" mà hình gọi là khác trạng thái (L01-2-05). |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: Oₜ = Sₜ nay có lý do và mỗi khác biệt ở L01-2-08 có ví dụ, nhưng "thứ tự dữ liệu → sai phân thời gian" chỉ là tên, không có lý do. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: cột "Dẫn tới" nối đặc điểm của tín hiệu học với lợi tức, sai phân thời gian và thăm dò, nhưng hàng "Tín hiệu → phần thưởng" lặp vòng và hàng "thứ tự dữ liệu" chưa thấy vì sao sinh ra sai phân thời gian. |
