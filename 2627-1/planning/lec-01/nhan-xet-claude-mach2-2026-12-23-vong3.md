# Nhận xét của Claude CLI (thay Codex): mạch 2 "Tác tử, môi trường và tín hiệu học", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01-d.html` tại `d91b2a0` cộng thay đổi chưa commit; 9 trang (L01-2-00, L01-2-01, L01-2-02, L01-2-03, L01-2-04, L01-2-05, L01-2-06, L01-2-07, L01-2-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-23-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Tác tử, môi trường và tín hiệu học" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01-d.html#/2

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
# Nhận xét bản sửa: Mạch 2 "Tác tử, môi trường và tín hiệu học" (L01-2-00 … L01-2-08)

## Kể lại như sinh viên

*Chỉ dựa vào ảnh và chữ trên 9 trang, cộng những gì Mạch 1 đã dạy: thế cờ p, cây trò chơi, "không biết O".*

### 1. Ý đồ của phần này

Mạch 1 dừng ở chỗ: muốn cây trò chơi cho mỗi nước một con số thì phải biết O chơi thế nào, mà X không biết. Mạch này cho thấy một ván đã chơi vẫn ghi lại được mà không cần biết O (L01-2-01). Cách ghi:
- tách thế giới thành tác tử (X) và môi trường (bàn cờ và O);
- mỗi bước, X chọn ô, môi trường trả thế cờ mới cùng một số thưởng (L01-2-02);
- nhờ vậy cả ván viết được thành dãy O₀, A₀, R₁, O₁, … (L01-2-03, L01-2-04).

Sau đó mạch phân biệt điều tác tử thấy với điều quyết định tương lai (trạng thái, quan sát; L01-2-05) và gom mọi dữ liệu đã có thành lịch sử (L01-2-06). Cuối cùng mạch nói phần thưởng là loại tín hiệu gì: một con số, đến trễ, phụ thuộc thứ tự và phụ thuộc nước X chọn. Vì vậy nó khác nhãn, và mỗi khác biệt dẫn tới một công cụ: giả thuyết phần thưởng, lợi tức, sai phân thời gian, thăm dò (L01-2-07, L01-2-08).

**Không rút ra được từ trang chiếu (L01-2-05, L01-2-06):** trạng thái, quan sát và lịch sử phục vụ câu hỏi của mạch ra sao. Ở Tic-tac-toe Oₜ = Sₜ, nên hai trang robot vẫn trông như một đoạn rẽ ngang. Trang không nói lịch sử hay trạng thái sẽ được dùng vào việc gì. Thật ra Mạch 4 chọn nước theo h và Mệnh đề 01.14 cần "X thấy cả bàn", nhưng trên trang chưa có lời gọi tới.

### 2. Các phương pháp xuất hiện

Mạch không có thuật toán. Có ba cách làm hay khái niệm đóng vai cách làm.

**(a) Vòng tương tác: ghi một ván thành dãy**
- *Ý tưởng:* X thấy thế cờ rồi chọn ô. Môi trường (bàn cờ và O) đáp lại bằng thế cờ mới và một số thưởng.
- *Các bước:*
  - X nhìn thế cờ và chọn ô.
  - Môi trường đặt quân X, người chơi O đánh, rồi môi trường trả thế cờ mới (đã gồm nước O) và thưởng: 1 nếu X thắng, còn lại 0.
  - Lặp lại tới khi ván dừng. Khi ván dừng thì không còn quan sát kế.
- *Vì sao giải được vấn đề:* nước của O nằm trong phản hồi (ô "q, đã gồm O 1" ở L01-2-03; câu cuối L01-2-04). X chỉ ghi điều đã xảy ra, không cần xác suất của O.
- *Khác cây trò chơi:* cây tính trước mọi nước O, còn vòng tương tác chỉ ghi một ván thật.
- *Chỗ phải đoán (L01-2-02):* ba mũi tên của hình chưa ghi ký hiệu. Danh sách bên phải ghi Oₜ₊₁, trong khi định nghĩa ghi "chọn Aₜ từ Oₜ". Sinh viên phải tự ghép, và chỉ ghép được khi sang bảng L01-2-03. Bảng mới này giúp ghép dễ hơn nhiều so với bản trước.

**(b) Trạng thái và quan sát (L01-2-05)**
- *Ý tưởng:* điều tác tử thấy có thể ít hơn điều quyết định bước kế.
- *Bằng lời:* ba ô sạch cho cùng quan sát "sạch". Nhưng đi "phải" từ ô 1 thì tới ô sạch, còn từ ô 3 thì tới ô bẩn. Nay định nghĩa có vế "trạng thái kế", nên "còn 3 bước" và "còn 2 bước" khác trạng thái đúng theo định nghĩa. Chỗ mâu thuẫn của vòng trước đã hết.
- *Chỗ còn vướng:*
  - Nhiệm vụ và phần thưởng của robot không có trên trang. Định nghĩa nói "phân phối thưởng", nhưng sinh viên chỉ kiểm được vế "trạng thái kế".
  - Câu "Tic-tac-toe: O chọn theo bàn, Oₜ = Sₜ" dùng chữ O cho cả người chơi lẫn quan sát. Đọc nhanh thì thành "Oₜ chọn theo bàn".
  - Oₜ = Sₜ dùng để làm gì thì **không rút ra được từ trang chiếu (L01-2-05)**.

**(c) Lịch sử (L01-2-06)**
- *Ý tưởng:* gom mọi dữ liệu đã có lại thì tách được hai tình huống có cùng quan sát: robot "chưa đi phải" và robot "phải, phải".
- *Vì sao cần:* **không rút ra được từ trang chiếu (L01-2-06).** Trang nói hai robot "tách được" nhưng không nói tách được để làm gì. Trong hình, cả hai robot vẫn nên đi "phải", nên sinh viên không thấy lịch sử đổi được điều gì. Ý đúng ("từ lịch sử suy ra còn 1 bước, tức suy ra trạng thái") phải đoán. Trang cũng không ghi robot dưới xuất phát từ ô 1.

**(d) Học tăng cường so với học có giám sát (L01-2-07, L01-2-08)**
- *Ý tưởng:* học từ phần thưởng của hành động tác tử tự chọn.
- *Bằng lời:* ở p, X 1 và X 4 đều nhận 0 ngay sau nước đi. Phần sau của ván mới tách được hai nước ("0, thua" và "0, rồi 1"). Không nhánh nào chỉ ra ô 9. Học có giám sát thì được nhãn "ô 9" ngay.
- *Bốn khác biệt (L01-2-08):*
  - tín hiệu là số 0, 1, không phải nhãn đúng;
  - tín hiệu đến trễ, sau X 6;
  - dữ liệu phụ thuộc nhau: có X 4 mới có q;
  - dữ liệu do X sinh ra: đánh X 1 thì không gặp q.
- *Không rút ra được từ trang chiếu:*
  - Ai cho nhãn "ô 9", và vì sao ở đây không có nhãn (L01-2-07).
  - Vì sao "có X 4 mới có q" dẫn tới "sai phân thời gian theo q", và vì sao "số 0, 1" dẫn tới "giả thuyết phần thưởng" (L01-2-08). Trang chỉ ghi tên.
- Tiêu đề và nhãn "không chỉ ra" nay đọc đúng nghĩa, không còn nhầm thành "không những".

### 3. Các công thức chính

**Bảng dãy tương tác (L01-2-03): O₀, A₀, R₁, O₁, A₁, R₂ = p, 4, 0, q, 6, 1.** Kể lại được đầy đủ:
- Cột t = 0: X thấy p, chọn 4, nhận 0 vì chưa thắng.
- Cột t = 1: X thấy q (đã gồm nước O 1), chọn 6, nhận 1 vì thắng.
- Ván dừng nên không có O₂.
- t đếm nước của X.

Chỉ một chỗ lệch tên: hàng thưởng ghi "đánh giá Rₜ₊₁", trong khi thuật ngữ đã định nghĩa ở L01-2-02 là "phần thưởng".

**Dãy ván thua (L01-2-04): O₀ = p, A₀ = 1, R₁ = 0.** Kể lại được: nước O 9 nằm trong phản hồi chứ không phải A₁, và ván dừng nên không có O₁.

**Hₜ = (O₀, A₀, R₁, …, Aₜ₋₁, Rₜ, Oₜ) (L01-2-06).**
- Hₜ gồm mọi thứ đã thấy, đã chọn, đã nhận tới quan sát hiện tại. Nó dừng trước Aₜ vì Aₜ là thứ đang chọn.
- Thay số: H₁ = (p, 4, 0, q).
- Lịch sử khác nhau thì dẫn tới điều gì: **không rút ra được từ trang chiếu (L01-2-06)**.
- Có một chỗ vênh: L01-2-02 định nghĩa tác tử "chọn Aₜ **từ Oₜ**", còn L01-2-06 nói khi chọn Aₜ tác tử có cả Hₜ. Sinh viên sẽ hỏi tác tử chọn theo Oₜ hay theo Hₜ.

**Định nghĩa Sₜ và Oₜ = Sₜ (L01-2-05).**
- Sₜ cùng Aₜ cho phân phối thưởng và trạng thái kế. Oₜ là phần tác tử thấy.
- Ở Tic-tac-toe, X thấy cả bàn (nhãn hình) và người chơi O chọn theo bàn, nên quan sát đủ làm trạng thái.
- Kể lại được, trừ hai chỗ đã nêu ở (b): chữ O hai nghĩa, và vế "thưởng" của robot.

**R₁ = 0 cho cả X 1 và X 4 (L01-2-07).** Kể lại được: thưởng ngay sau nước đi không phân biệt được hai nước.

---

## Đề xuất lần trước đã được thực hiện thế nào

| Trang | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| L01-2-01 | Nhãn "tác tử", "môi trường" trên hình | Chưa làm | L01-2-02 vẫn đưa ra cùng lúc năm phần tử mới (xem Câu hỏi cho tác giả). |
| L01-2-02 | Ghi Aₜ, Oₜ₊₁, Rₜ₊₁ lên mũi tên; "nhận Oₜ" trong hộp tác tử | Chưa làm | Ký hiệu vẫn nằm ở danh sách bên phải, tách khỏi hình. |
| L01-2-03 | Thay underbrace bằng hình dòng thời gian, hoặc tô màu | Làm theo cách khác | **Tốt.** Bảng ba hàng (thấy, chọn, thưởng) theo cột t, kèm câu "đọc từng cột, trên xuống", sắp dãy theo thời gian rõ hơn underbrace. Ô "q, đã gồm O 1" giải đúng chỗ khó nhất. Chưa có bàn cờ thu nhỏ, chưa tô màu. |
| L01-2-04 | Dời về cuối mạch, thêm ý "thưởng không phải nhãn" | Chưa làm | Ý chính của mạch vẫn không có câu kiểm tra. |
| L01-2-05 | Định nghĩa Sₜ có "trạng thái kế" | Đã làm | **Tốt**, hết mâu thuẫn giữa định nghĩa và hình. |
| L01-2-05 | Nhãn "→ sạch / → bẩn"; nhãn bàn cờ đổi thành "Oₜ = Sₜ" | Chưa làm | Nhãn "sạch/bẩn" ở đầu ô đủ để suy ra, nên chỉ còn là tinh chỉnh. Dòng lý do đã rút gọn nhưng sinh ra lẫn chữ O. |
| L01-2-06 | Định nghĩa không kèm ví dụ | Đã làm | Tốt. "Hai robot tách được" thành dòng riêng. |
| L01-2-06 | Nhãn "suy ra: còn 1 bước", "từ ô 1", dòng "Ý nghĩa:" | Chưa làm | Lịch sử dùng để làm gì vẫn chưa có trên trang. |
| L01-2-07 | "không chỉ" → "không chỉ ra" | Đã làm | Tốt, ở cả tiêu đề và nhãn hình. |
| L01-2-07 | Câu nối từ L01-2-06 | Đã làm | Tốt: "Trong H₁ của ván thắng, R₁ = 0; X 1 thua cũng nhận 0." |
| L01-2-07 | Nhãn "tìm cụm" | Đã làm | Ô không giám sát nay có nội dung. |
| L01-2-07 | Chú thích dưới nhãn "ô 9" | Chưa làm | Xem góp ý: nên ghi "người dạy cho", không ghi "cần biết O" như vòng trước đề xuất. |
| L01-2-08 | "phần thưởng" → "giả thuyết phần thưởng" | Đã làm | Hết vòng tròn định nghĩa. |
| L01-2-08 | "ngay với mỗi mẫu" → "ngay" | Đã làm | Tốt. |
| L01-2-08 | Tiêu đề cột "Học tăng cường: ván từ p"; ô ghi đặc điểm chung trước | Chưa làm | Cột 3 vẫn chưa nói là học tăng cường. |

Nhìn chung, bản sửa đã giải hết các lỗi làm hiểu sai: định nghĩa Sₜ, chữ "không chỉ", vòng tròn "phần thưởng → phần thưởng". Bảng dãy tương tác ở L01-2-03 là cải thiện thật về trực quan. Ba việc còn lại: ký hiệu trên hình L01-2-02, câu kiểm tra cuối mạch, và lý do của trạng thái và lịch sử.

---

## Đối chiếu trình tự (NT-RL-14, mạch khái niệm)

Mạch không có thuật toán, nên không đòi trang "Thuật toán.", chạy tay hay "Bài tập: …". Trình tự cần có là vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra.

| Khối | Vấn đề | Trực giác | Ví dụ | Phát biểu | Vận dụng | Kiểm tra |
|---|---|---|---|---|---|---|
| Vòng tương tác (2-01…2-04) | 2-01 ✓ | 2-01, 2-02 ✓ | 2-01 ✓ | 2-02 ✓ | 2-03 ✓ | 2-04 ✓ |
| Trạng thái, quan sát (2-05) | hình ✓, chưa nói dùng vào đâu | hình ✓ | robot ✓ | ✓ | Oₜ = Sₜ ✓ | **thiếu** |
| Lịch sử (2-06) | hình ✓ | hình ✓ | H₁ ✓ | ✓ | (chưa thấy dùng) | **thiếu** |
| Tín hiệu học (2-07, 2-08) | R₁ = 0 cho cả hai nước ✓ | hình ✓ | ✓ | định nghĩa học tăng cường ✓ | bảng ✓ | **thiếu** |

Chỗ lệch trình tự, tính vào **Mạch dẫn dắt**:
1. **Kiểm tra (L01-2-04):** câu hỏi duy nhất của mạch chỉ kiểm cách viết dãy. Ý chính của mạch (phần thưởng không chỉ ra nước đúng, L01-2-07 và L01-2-08) không có câu kiểm tra.
2. **L01-2-04 → L01-2-05:** mạch chuyển sang robot. Hình đặt bàn cờ "X thấy cả bàn" cạnh "robot thấy một ô", nên sự đối lập đã thấy được. Nhưng lý do vì sao cần khái niệm này cho bài toán của X vẫn thiếu.
3. **L01-2-06 → L01-2-07:** chỗ chuyển này đã được sửa bằng câu nối, không còn trừ.

---

## Góp ý theo trang

Cả bài có 72 trang (10 + 9 + 9 + 13 + 12 + 12 + 7), đã ở trần. Mọi đề xuất dưới đây giữ nguyên số trang. Số âm tiết là ước tính; cần chạy lại `deck_lint.py`.

**L01-2-04 (ưu tiên 1: câu kiểm tra cuối mạch)**
- Dời trang ra sau L01-2-08 và thêm ý (b):
  - "Câu hỏi: từ p, X 1, rồi người chơi O 9 và thắng. (a) Viết dãy tương tác. (b) Dãy này có chỉ ra nước đúng?"
  - "Lời giải:" giữ dòng hiển thị O₀ = p, A₀ = 1, R₁ = 0, rồi "ván dừng, không có O₁. (b) Không: X 4 cũng nhận R₁ = 0; không nhánh nào chỉ ra ô 9."
- Câu "Nước của người chơi O nằm trong phản hồi, không là A₁" rút thành "O 9 nằm trong phản hồi". Ô "q, đã gồm O 1" ở L01-2-03 đã nói ý này.
- Một trang khi đó kiểm cả dãy tương tác lẫn ý "thưởng khác nhãn", và mở thẳng sang L01-3-01 (hai ván từ p).

**L01-2-06 (ưu tiên 2: lịch sử dùng để làm gì)**
- Dưới robot trên thêm nhãn "suy ra: còn 3 bước". Dưới robot dưới thêm "suy ra: còn 1 bước". Nhãn "phải, phải" đổi thành "từ ô 1: phải, phải". Mỗi nhãn ≤ 5 âm tiết.
- Thay dòng "Cùng quan sát, khác lịch sử: hai robot tách được", vốn trùng hai ngoặc trên hình, bằng "Ý nghĩa: quan sát thiếu thì lịch sử suy ra được trạng thái." Số âm tiết gần bằng dòng cũ.
- Như vậy sinh viên kể được lý do của trang. Nó cũng nối sang π(a | h) và v_π(h) ở Mạch 4.

**L01-2-02 (ưu tiên 2: ký hiệu lên hình)**
- Mũi tên cam ghi "nước đi Aₜ". Hai mũi tên xanh ghi "quan sát Oₜ₊₁" và "thưởng Rₜ₊₁". Trong hộp tác tử thêm dòng nhỏ "thấy Oₜ".
- Thêm "(observation)" cho "quan sát" ngay tại đây, vì đây là lần đầu. "hành động (action)" và "phần thưởng (reward)" đã có tên tiếng Anh ngay tại chỗ. Ở L01-2-05 thì bỏ "(observation)" để bù âm tiết.
- Sửa định nghĩa thành "Tác tử (agent): bên chọn Aₜ sau khi thấy Oₜ". Như vậy không vênh với L01-2-06, nơi tác tử có cả Hₜ khi chọn.

**L01-2-05 (ưu tiên 3)**
- Đổi dòng cuối thành "Tic-tac-toe: X thấy cả bàn, người chơi O chọn theo bàn." để không lẫn người chơi O với Oₜ. Đưa "Oₜ = Sₜ" xuống làm nhãn dưới bàn cờ, thay cho "X thấy cả bàn". Cách này còn giảm một ký hiệu nội dòng.
- Dưới ngoặc "khác trạng thái" thêm nhãn nhỏ "cùng 'phải', khác ô kế". Nhãn này trỏ thẳng vào vế "trạng thái kế" của định nghĩa.

**L01-2-07**
- Dưới "nhãn: ô 9" thêm "người dạy cho". **Không** ghi "cần biết O" như vòng trước đề xuất: theo L01-1-08, ô 9 thắng với cả ba cách chơi của O, nên chú thích đó sai.
- Trong ô "tăng cường", thêm nhánh thứ ba vẽ mờ "X 9: chưa thử". Hình khi đó tự nói "phần thưởng không chỉ ra ô 9" và chuẩn bị cho hàng "Ai sinh dữ liệu" ở L01-2-08.

**L01-2-08**
- Tiêu đề cột 3 đổi thành "Học tăng cường: ván từ p".
- Ô "Dẫn tới" của hàng thứ tự dữ liệu đổi thành "sai phân thời gian: X 4 học từ q". Cách viết này cho thấy lý do, khớp L01-5-02 "dời giá trị về thế cờ sau". "theo q" thì chỉ là tên.
- Bù âm tiết bằng cách bỏ "(supervised learning)" ở tiêu đề cột. Đúng ra tên tiếng Anh thuộc lần đầu học có giám sát xuất hiện (L01-1-02).

**L01-2-03 (tinh chỉnh)**
- Hàng "đánh giá Rₜ₊₁" đổi thành "thưởng Rₜ₊₁" cho đúng thuật ngữ đã định nghĩa.
- "Trực quan. t đếm nước của X" là một quy ước ký hiệu. Nên ghi vào ô tiêu đề hàng, "Nước X thứ t", hoặc dùng nhãn "Ký hiệu:".
- Nếu muốn trực quan hơn: ở hàng "thấy Oₜ", thay p và q bằng hai bàn cờ thu nhỏ như L01-2-01, ô O 1 của q tô viền. Thêm cột mờ "t = 2: dừng" thay cho dòng "X 6 thắng, ván dừng: không có O₂". Trang có hình chỉ được 30 âm tiết, nên phải bỏ đúng dòng đó và dòng "Trực quan".

---

## Câu hỏi cho tác giả

Các điểm dưới đây không tính vào điểm.
1. **Robot và luật một ví dụ chung (TB25).** Robot là ví dụ thứ hai. Nó chiếm hình ở L01-2-05 và L01-2-06, rồi trở lại ở L01-3-04. Ở Tic-tac-toe Oₜ = Sₜ, nên không có cách trong luật để minh họa trạng thái khác quan sát. Tác giả có coi đây là ngoại lệ được phép không?
2. **L01-2-02 và trần "≤ 1 phần tử mới".** Trang này đưa ra cùng lúc tác tử, môi trường, Aₜ, Oₜ₊₁, Rₜ₊₁. Muốn tách cho đúng trần thì phải thêm trang, mà deck đã ở trần 72. Đưa nhãn "tác tử", "môi trường" sang hình L01-2-01 chỉ giảm bớt, không hết. Tác giả có tính "vòng tương tác" là một phần tử không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: L01-2-01 và cột "Dẫn tới" ở L01-2-08 cho thấy mạch cần gì và đi tới đâu, nhưng trạng thái và lịch sử dùng vào việc gì vẫn không có trên trang (L01-2-05, L01-2-06). |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: vòng tương tác kể lại được bằng lời kèm lý do, và "không chỉ ra ô 9" nay đọc đúng; nhưng hình L01-2-02 chưa ghi ký hiệu, còn lịch sử tách hai robot để làm gì phải đoán (L01-2-06). |
| Mạch dẫn dắt | 8 | Mốc 8: câu nối L01-2-06 → L01-2-07 đã có, nhưng ý chính "thưởng không phải nhãn" không có câu kiểm tra (L01-2-04 chỉ kiểm cách viết dãy), và lý do cần trạng thái, lịch sử còn thiếu. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: bảng L01-2-03 sắp dãy theo thời gian và các hình 2-01, 2-05, 2-06, 2-07 mang ý chính, nhưng hình L01-2-02 vẫn phải đọc kèm danh sách ký hiệu bên cạnh. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: dãy, H₁ và định nghĩa Sₜ nay khớp ví dụ, nhưng còn "đánh giá" thay cho "phần thưởng" (L01-2-03), chữ O hai nghĩa (L01-2-05), và vênh "từ Oₜ" với Hₜ (L01-2-02, L01-2-06). |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: Oₜ = Sₜ có lý do và mỗi khác biệt ở L01-2-08 có ví dụ, nhưng "thứ tự dữ liệu → sai phân thời gian" và "số 0, 1 → giả thuyết phần thưởng" chỉ là tên. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: vòng tròn ở hàng "Tín hiệu" đã hết và cột "Dẫn tới" nối từng đặc điểm với công cụ của các mạch sau, nhưng hàng "thứ tự dữ liệu" chưa cho thấy vì sao sinh ra sai phân thời gian (L01-2-08). |
