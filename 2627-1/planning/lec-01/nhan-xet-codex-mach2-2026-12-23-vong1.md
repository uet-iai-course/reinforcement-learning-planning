# Nhận xét của Claude CLI (thay Codex): mạch 2 "Tác tử, môi trường và tín hiệu học", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01.html` tại `d91b2a0` cộng thay đổi chưa commit; 9 trang (L01-2-00, L01-2-01, L01-2-02, L01-2-03, L01-2-04, L01-2-05, L01-2-06, L01-2-07, L01-2-08).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Tác tử, môi trường và tín hiệu học" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01.html#/2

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
# Báo cáo góp ý — Mạch 2 «Tác tử, môi trường và tín hiệu học» (L01-2-00 … L01-2-08)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 1 kết thúc ở chỗ: cây trò chơi cần biết O chơi thế nào, mà X không biết. Mạch này cho thấy X vẫn ghi được một ván đã chơi thành dữ liệu, mà không cần biết O (L01-2-01). Lý do: O được gộp vào môi trường. Mỗi bước X thấy thế cờ, chọn ô, rồi môi trường (bàn cờ và O) trả lại một con số thưởng và thế cờ mới (L01-2-02, L01-2-03).

Phần này đi từ một ván cụ thể từ p, sang vòng tương tác tổng quát, rồi tách trạng thái khỏi quan sát, gom mọi thứ đã thấy thành lịch sử, và kết thúc bằng việc chỉ ra tín hiệu học là phần thưởng. Phần thưởng khác nhãn của học có giám sát ở bốn điểm: nó chỉ là con số đánh giá, đến trễ, các bước nối tiếp nhau, và do chính nước X chọn sinh ra (L01-2-07, L01-2-08).

Có hai điều tôi **không rút ra được từ trang chiếu**:
- Vì sao cần phân biệt trạng thái với quan sát khi ở Tic-tac-toe hai thứ bằng nhau (L01-2-05).
- Bốn đặc điểm của tín hiệu học dẫn tới việc gì ở các mạch sau. Mạch dừng ở bảng, không có dòng nối tới đó (L01-2-08).

### 2. Các phương pháp xuất hiện

Mạch này không có thuật toán. Có hai cách làm mà sinh viên cần kể lại được.

**(a) Vòng tương tác (ghi ván thành dãy)**
- *Ý tưởng:* một ván là vòng lặp. X thấy, X chọn, môi trường đáp lại bằng thưởng và thế cờ mới.
- *Các bước:*
  - X nhìn thế cờ hiện tại và chọn một ô.
  - Môi trường, gồm bàn cờ và người chơi O, đặt quân của X. O đánh một nước. Môi trường trả cho X một con số: 1 nếu X thắng, 0 trong mọi trường hợp khác. Kèm theo đó là thế cờ mới.
  - Lặp lại cho tới khi ván dừng. Ván dừng thì không còn quan sát kế tiếp.
- *Vì sao giải được vấn đề:* nước của O nằm trong phần phản hồi (L01-2-03, L01-2-04), nên X chỉ cần ghi lại điều đã xảy ra, không cần mô hình của O.
- *Khác cây trò chơi ở Mạch 1:* cây cần biết O chọn mỗi ô với xác suất nào. Vòng tương tác chỉ cần ghi một ván đã chơi (L01-2-01).
- *Chỗ phải đoán:* vì sao phần thưởng của nước ở bước t lại mang chỉ số t+1. Tôi đoán là vì nó đến cùng lúc với quan sát kế tiếp, nhưng điều này **không rút ra được từ trang chiếu** (L01-2-02). Hình vòng tương tác cũng không ghi chỉ số thời gian trên các mũi tên.

**(b) Học tăng cường như một cách học (so với học có giám sát)**
- *Ý tưởng:* học từ con số đánh giá hành động mà tác tử tự chọn (L01-2-07).
- *Các bước bằng lời:* X tự chọn nước và nhận về 0 hoặc 1. Con số này thường là 0 cho tới cuối ván. Nước đầu (X 1 hay X 4) đều nhận 0, chỉ phần sau của ván mới phân biệt được.
- *Khác học có giám sát:* xem bảng L01-2-08.
  - Có giám sát: có nhãn «ô 9», nhãn đến ngay, các mẫu độc lập, dữ liệu cho trước.
  - Học tăng cường: chỉ có số 0 hoặc 1, đến trễ, có X 4 mới gặp q, đánh X 1 thì không bao giờ gặp q.
- *Vì sao cách này hợp với vấn đề «không biết O»:* nhãn «ô 9» chỉ có được khi ai đó biết O chơi thế nào (như cây trò chơi ở Mạch 1), còn phần thưởng thì không cần. Ý này **không rút ra được từ trang chiếu** (L01-2-07).
- *Chỗ phải đoán:*
  - Cụm «không chỉ ô 9» trong hình L01-2-07 phải đoán nghĩa. Tôi hiểu là phần thưởng không nói ô nào đúng.
  - Ô «không giám sát» (đám chấm, «không nhãn»): học cái gì từ đó, và nó liên quan gì đến ván cờ, **không rút ra được từ trang chiếu** (L01-2-07).

### 3. Các công thức chính

**Dãy tương tác O₀, A₀, R₁, O₁, A₁, R₂ (L01-2-03)**
- O₀ = p: thế cờ X thấy.
- A₀ = 4: ô X chọn.
- R₁ = 0: điểm môi trường chấm ngay sau nước đó. Ván chưa thắng nên là 0.
- O₁ = q: thế cờ mới, đã gồm cả nước O 1.
- A₁ = 6: ô X chọn tiếp.
- R₂ = 1: X thắng.
- Ván dừng nên không có O₂.

Kể lại đủ được. Riêng câu hỏi «dãy này dùng để làm gì» chỉ được trả lời gián tiếp ở L01-2-06.

**Lịch sử Hₜ = (O₀, A₀, R₁, …, Aₜ₋₁, Rₜ, Oₜ) (L01-2-06)**
- Hₜ là toàn bộ những gì X đã thấy, đã chọn và đã nhận, tính tới quan sát hiện tại.
- Hₜ không chứa Aₜ, vì Aₜ là thứ đang cần chọn.
- Thay số từ ván thắng: H₁ = (p, 4, 0, q).
- Hình hai robot cho thấy cùng quan sát «sạch» nhưng lịch sử khác nhau. Khác lịch sử thì dẫn tới điều gì (biết còn mấy bước, hay chọn khác đi) **không rút ra được từ trang chiếu** (L01-2-06).

**Sₜ và Oₜ = Sₜ (L01-2-05)**
- Oₜ: phần tác tử thấy.
- Sₜ: «cùng Aₜ quyết định phản hồi». Phản hồi gồm những gì (thưởng kế tiếp, trạng thái kế tiếp) **không rút ra được từ trang chiếu** (L01-2-05).
- Với robot, trạng thái cụ thể là gì (vị trí robot cộng chỗ có bụi) và quan sát cụ thể là gì («sạch» hay «bẩn» ở ô đang đứng): **không rút ra được từ trang chiếu**. Phải đoán từ hình (L01-2-05).
- Ở Tic-tac-toe Oₜ = Sₜ là đúng khi O chỉ dựa vào bàn cờ. Giả thiết này không có trên trang, chỉ xuất hiện về sau ở L01-4-04. Nếu thiếu nó, sinh viên dễ tin rằng «thấy cả bàn» luôn là đủ (L01-2-05).

## Đối chiếu trình tự (NT-RL-14, mạch khái niệm)

Mạch không có thuật toán, nên không đòi trang «Thuật toán.», chạy tay hay «Bài tập: …». Trình tự cần có là: vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra.

| Khối | Vấn đề | Trực giác | Ví dụ | Phát biểu | Vận dụng | Kiểm tra |
|---|---|---|---|---|---|---|
| Vòng tương tác (2-01…2-04) | 2-01 ✓ | 2-01, 2-02 ✓ | 2-03 ✓ | 2-02 ✓ | 2-03 ✓ | 2-04 ✓ (nằm giữa mạch) |
| Trạng thái và quan sát (2-05) | **thiếu**: không nêu vì sao cần tách | hình robot ✓ | robot, nhưng không ghi Sₜ, Oₜ cụ thể | ✓ | một dòng «Oₜ = Sₜ» | **thiếu** |
| Lịch sử (2-06) | hình đặt **sau** định nghĩa | hình ✓ | H₁ ✓ | ✓ | ✓ | **thiếu** |
| Tín hiệu học (2-07, 2-08) | ngầm («R₁ = 0» cả hai nước) | hình ba ô ✓ | ✓ | định nghĩa Học tăng cường ✓ | bảng 2-08 ✓ | **thiếu** |

Chỗ lệch trình tự, tính là điểm trừ của tiêu chí **Mạch dẫn dắt**:
1. **L01-2-04 → L01-2-05:** chuyển đột ngột. Trạng thái và quan sát xuất hiện mà không có vấn đề mở đầu. Ở Tic-tac-toe hai thứ bằng nhau nên sinh viên không thấy vì sao cần tách.
2. **L01-2-06:** phát biểu đi trước vấn đề. Hình «cùng quan sát, khác lịch sử» là vấn đề nhưng nằm sau định nghĩa, và không nói hệ quả.
3. **Kiểm tra:** câu hỏi duy nhất ở L01-2-04, giữa mạch. Ý chính của mạch (phần thưởng khác nhãn) không được kiểm tra.
4. **L01-2-07:** gộp hai chủ đề («phần thưởng trong lịch sử» và «ba dạng tín hiệu học»). Phần «phần thưởng trong lịch sử» trong tiêu đề không có gì trên trang tương ứng.
5. **Cuối mạch (L01-2-08):** không có chỗ chốt ý nối bốn đặc điểm của tín hiệu học sang các mạch sau (lợi tức, sai phân thời gian, thăm dò).

Thêm một điểm về hình thức trang tiêu đề (theo NT-RL-18, không tính điểm): **L01-2-00** còn dòng dẫn «Không biết O, ván vẫn viết được thành dãy…», cần bỏ. Dòng từ khóa còn thiếu «lịch sử» và «tín hiệu học».

## Góp ý theo trang

Cả bài hiện có 72 trang (10 + 9 + 9 + 13 + 12 + 12 + 7), tức đã chạm trần. Mọi đề xuất dưới đây đều không làm tăng số trang.

**L01-2-00**
- Bỏ dòng dẫn.
- Đổi từ khóa thành 5 cụm: «vòng tương tác · trạng thái và quan sát · lịch sử · phần thưởng · tín hiệu học».

**L01-2-01**
- Trang tốt. Câu «Cây trò chơi cần biết O, ghi một ván đã chơi thì không.» nêu đúng vấn đề.
- Tinh chỉnh: trong hình, gắn nhãn ngắn «tác tử» dưới chữ «X chọn» và «môi trường» dưới chữ «bàn cờ và O đáp» (nhãn ≤ 5 âm tiết không tính vào trần). Khi đó L01-2-02 chỉ còn phải gắn ký hiệu, bớt dồn thuật ngữ mới vào một trang.

**L01-2-02**
- Ghi ký hiệu thời gian lên ba mũi tên của hình: «Aₜ: nước đi» (cam), «Oₜ₊₁: thế cờ» (xanh lá), «Rₜ₊₁: thưởng» (xanh lá).
- Dưới hộp «Môi trường», thêm vạch nhỏ «bước t → t+1».
- Như vậy sinh viên tự thấy thưởng và quan sát mới cùng mang chỉ số t+1 vì cùng đến sau nước đi, không phải đọc chữ để ghép ký hiệu với mũi tên.

**L01-2-03** (dãy là một quá trình nhưng đang viết bằng chữ)
- Thay dòng underbrace bằng một hình dòng thời gian, đặt trên công thức hiển thị:
  - Bốn bàn cờ của L01-2-01 xếp ngang: p, sau X 4, q, sau X 6.
  - Dưới mỗi bàn và mỗi mũi tên, ghi ký hiệu kèm giá trị: O₀ = p; A₀ = 4 (mũi tên cam); R₁ = 0 và O₁ = q (mũi tên xanh, có chú thích nhỏ «O 1 ở đây»); A₁ = 6; R₂ = 1.
  - Cuối dòng là dấu chặn «dừng: không có O₂».
- Bỏ dòng «(1) thấy · (2) chọn · (3) đánh giá», vì màu và nhãn của hình đã mang ý đó. Như vậy giữ được trần 30 âm tiết của trang có hình.

**L01-2-04**
- Thêm vào lời giải: «ván dừng: không có O₁». Hiện sinh viên có thể viết thêm O₁ là bàn sau O 9.
- Đề xuất dời trang này về cuối mạch (sau L01-2-08) và mở rộng để kiểm tra cả ý chính:
  - Câu hỏi: «từ p, X 1, O 9 thắng: viết dãy tương tác; nhãn của học có giám sát cho p là gì?»
  - Lời giải: dòng hiển thị O₀ = p, A₀ = 1, R₁ = 0; tiếp theo là «ván dừng, không có O₁. Nhãn: ô 9; phần thưởng 0 chỉ báo thua.»
  - Ước tính khoảng 38 âm tiết, dưới trần 40. Số trang không đổi.

**L01-2-05**
- Đưa vấn đề vào hình:
  - Trên ô 1, 2, 3, đặt bong bóng «sạch» như ở L01-2-06.
  - Dưới mỗi ô, thay «còn 3 bước» bằng hai dòng: «Oₜ: sạch» và «Sₜ: robot ô 1, bụi ô 4», tương tự cho ô 2 và ô 3.
  - Thêm nhãn chung «cùng Oₜ, khác Sₜ».
  - Dưới bàn cờ, ghi «Oₜ = Sₜ = thế cờ».
- Sửa định nghĩa thành «Trạng thái Sₜ: cùng Aₜ quyết định thưởng và trạng thái kế tiếp». Viết bằng chữ để không vượt 4 ký hiệu nội dòng.
- Sửa dòng cuối thành «Ở Tic-tac-toe, O chỉ nhìn bàn cờ: Oₜ = Sₜ». Câu này khớp với giả thiết của Mệnh đề 01.14 ở L01-4-04.

**L01-2-06**
- Đặt hình bên trái, trước định nghĩa, để vấn đề đi trước phát biểu.
- Dưới mỗi robot thêm «còn 3 bước» và «còn 1 bước».
- Ghi lịch sử của từng robot ngay trong hình: «(sạch)» và «(sạch, phải, …, sạch)».
- Thêm một dòng «Kết luận: lịch sử cho biết đã đi mấy bước, quan sát thì không». Có thể đưa ý «Ý nghĩa:» vào nhãn hình để giữ trần.

**L01-2-07**
- Đổi tiêu đề thành «Phần thưởng đánh giá, không chỉ nước đúng».
- Bỏ ô «không giám sát»:
  - nó là phần tử mới thứ hai trên trang;
  - không được dùng ở L01-2-08 hay ở mạch nào khác;
  - phần Tiên quyết chỉ nhắc học có giám sát.
- Hình còn hai ô cạnh nhau, cùng xuất phát từ thế cờ p:
  - *Có giám sát:* p → «nhãn: ô 9», kèm chú thích nhỏ «cần biết O» (gợi lại cây trò chơi ở Mạch 1).
  - *Tăng cường:* p tách thành hai nhánh. Nhánh X 1: «R₁ = 0 → thua». Nhánh X 4: «R₁ = 0 → … → 1». Chân hình ghi «không nói ô 9 tốt nhất».
- Bỏ câu «Ở p, X 1 và X 4 cùng nhận R₁ = 0», vì nhãn hình đã mang ý này. Như vậy trang về dưới trần 30; hiện ước tính đang sát hoặc vượt trần.

**L01-2-08**
- Đổi tiêu đề cột thứ ba thành «Học tăng cường (ván từ p)».
- Mỗi ô của cột này ghi đặc điểm chung trước, ví dụ sau:
  - «đánh giá: 0 hoặc 1»
  - «trễ: thưởng của X 4 đến sau X 6»
  - «phụ thuộc: có X 4 mới có q»
  - «tác tử sinh: X 1 thì không gặp q»
- Để bảng làm luôn chỗ chốt ý của mạch, mỗi hàng của cột học tăng cường hiện dần, kèm mũi tên ngắn chỉ công cụ ở mạch sau:
  - trễ → «lợi tức»
  - phụ thuộc → «sai phân thời gian»
  - tác tử sinh → «thăm dò»
- Ô trên đã có khoảng 55/60 âm tiết. Nếu nhãn mũi tên làm trang vượt 60 thì bỏ cụm tiếng Anh ở tiêu đề cột, chuyển lần nhắc đầu «(supervised learning)» sang L01-2-07.

## Câu hỏi cho tác giả

Các điểm dưới đây không tính vào điểm.
1. **Ví dụ robot (L01-2-05, L01-2-06) và luật «một ví dụ chung» (TB25).** Ở Tic-tac-toe, Oₜ = Sₜ nên không thể minh họa trạng thái khác quan sát. Robot hiện xuất hiện trên hai trang bằng hình (không có tính tay), và trở lại ở L01-3-04. Tác giả có coi đây là ngoại lệ được phép không?
2. **L01-2-02 và trần «≤ 1 phần tử mới».** Trang đưa ra cùng lúc tác tử, môi trường, hành động, phần thưởng và quan sát. Tác giả có tính «vòng tương tác» là một phần tử không? Nếu không, cách sửa trong luật là chuyển tên «tác tử», «môi trường» vào nhãn hình ở L01-2-01 (đã đề xuất ở trên).
3. **Bài đã ở trần 72 trang.** Đề xuất dời L01-2-04 về cuối mạch giữ nguyên số trang. Nếu tác giả muốn có thêm trang kiểm tra riêng cho «trạng thái và lịch sử», thì phải gộp hoặc bỏ một trang ở mạch khác.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: L01-2-01 cho thấy vì sao cần ghi ván thành dãy, nhưng không rút ra được vì sao cần tách trạng thái khỏi quan sát (L01-2-05) và mạch dẫn tới đâu (L01-2-08). |
| Hiểu trực quan thuật toán | 8 | Mốc 8: vòng tương tác kể lại được bằng lời kèm lý do (O nằm trong môi trường), nhưng chỉ số t+1 của phần thưởng không có trên hình (L01-2-02) và «không chỉ ô 9» phải đoán (L01-2-07). |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: 2-04→2-05 chuyển đột ngột, ở L01-2-06 phát biểu đi trước vấn đề, kiểm tra nằm giữa mạch và không có chỗ chốt ý cuối mạch. |
| Trực quan hóa | 8 | Mốc 8: hình 2-01, 2-02, 2-06 mang ý chính, nhưng dãy tương tác (L01-2-03) là quá trình viết bằng chữ và ô «không giám sát» cần chữ ở chỗ khác mới hiểu. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: dãy tương tác và H₁ được thay số đầy đủ, nhưng Sₜ không có giá trị cụ thể nào trên trang (L01-2-05). |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: các khẳng định đều có trực giác trên ví dụ, nhưng «Oₜ = Sₜ ở Tic-tac-toe» thiếu lý do (O chỉ nhìn bàn cờ). |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa mốc 7 và 8: các đặc điểm của tín hiệu học (trễ, tác tử tự sinh dữ liệu) có nêu, nhưng trên trang không thấy chúng sinh ra lợi tức, sai phân thời gian và thăm dò ở các mạch sau. |
