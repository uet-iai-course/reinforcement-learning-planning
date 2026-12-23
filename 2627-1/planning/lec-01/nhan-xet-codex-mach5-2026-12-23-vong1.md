# Nhận xét của Claude CLI (thay Codex): mạch 5 "Học giá trị thế cờ bằng sai phân thời gian", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01.html` tại `d91b2a0` cộng thay đổi chưa commit; 12 trang (L01-5-00, L01-5-01, L01-5-02, L01-5-03, L01-5-04, L01-5-05, L01-5-05b, L01-5-06, L01-5-07, L01-5-08, L01-5-10, L01-5-11).
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học giá trị thế cờ bằng sai phân thời gian" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01.html#/5

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 12 trang của phần này, đúng thứ tự trình chiếu (L01-5-00, L01-5-01, L01-5-02, L01-5-03, L01-5-04, L01-5-05, L01-5-05b, L01-5-06, L01-5-07, L01-5-08, L01-5-10, L01-5-11), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý: Mạch 5, "Học giá trị thế cờ bằng sai phân thời gian" (L01-5-00 … L01-5-11)

## Kể lại như sinh viên

Tôi đóng vai sinh viên đã học Mạch 1–4 và chỉ đọc mặt 12 trang chiếu.

### 1. Ý đồ của phần này

Mạch 4 kết thúc ở chỗ phân tích một bước (4.1) cho xác suất thắng sau một nước, nhưng phải biết cách chơi σ của O, mà X không biết. Mạch này giữ một bảng V, mỗi ô là một thế cờ sau nước đi. Bảng được học từ chính các ván đã chơi: sau mỗi ván, giá trị của thế cờ trước được dời về phía giá trị của thế cờ thật sự tới tiếp. Mạch đi qua các bước: bảng và khởi tạo → ý tưởng "dời về" → một lần cập nhật tính tay → công thức (5.1) → thuật toán → chạy tay ván thứ hai → cài đặt → đánh giá → câu hỏi. Câu hỏi cuối cho thấy X luôn tham lam thì không bao giờ thử ô 9.

- Chỗ hụt: trang L01-5-01 chỉ nói "cần σ của O", không nói X không biết σ. Ý này nằm ở dòng dẫn của L01-5-00 (theo NT-RL-18 trang này không được có dòng dẫn) và ở L01-4-12. Ý đồ vẫn kể được, nhưng phải dựa vào một dòng sắp bị bỏ hoặc vào mạch trước.

### 2. Thuật toán: học giá trị thế cờ (TD, luôn tham lam)

**Ý tưởng trong một câu:** thay kỳ vọng theo mô hình của O bằng thế cờ thật sự tới tiếp trong ván, rồi dời giá trị cũ một phần α về phía đó.

**Các bước, kể bằng lời:**
- Mở một bảng rỗng rồi chơi N ván.
- Đến lượt X: thử từng ô trống. Thế cờ sau nước đi nào chưa có trong bảng thì ghi giá trị ban đầu: X thắng ghi 1, bàn đầy ghi 0, còn lại 0,5. Sau đó chọn ô có giá trị lớn nhất; bằng nhau thì lấy ô số nhỏ nhất.
- Nếu đã có thế cờ trước của X trong ván này: tính sai số (giá trị của thế cờ vừa chọn trừ giá trị của thế cờ trước), rồi cộng α lần sai số vào giá trị của thế cờ trước.
- Nước của X kết thúc ván thì dừng; giá trị 1 hay 0 giữ nguyên.
- Đến lượt O. Nếu nước của O kết thúc ván (O thắng hoặc bàn đầy) thì dời giá trị của thế cờ X vừa chọn về 0 và dừng. Nếu không, thế cờ vừa chọn trở thành thế cờ trước và lặp lại.

**Vì sao giải được vấn đề:** không lúc nào cần σ, vì nước của O được lấy từ ván thật (hình L01-5-02 ghi "O 6: ? O 9: ? không cần biết O"). Thua thì giá trị giảm (0,5 → 0,25), thắng thì tăng (0,5 → 0,75).

**Khác phương pháp trước:** phân tích một bước tính trung bình trên mọi nước của O, theo mô hình. TD chỉ dùng một nước thật mỗi ván và dời một phần của khoảng cách.

**Chỗ không kể lại được:**
- **Vì sao mục tiêu là giá trị của thế cờ X chọn ở lượt sau, không phải giá trị của thế cờ q do O để lại.** Không rút ra được từ trang chiếu (L01-5-04, L01-5-02). Trang không nói rằng X chọn tham lam, nên V của thế cờ vừa chọn là giá trị lớn nhất ở q, và chính nó thay cho "(2) giá trị sau" của (4.1). Ý này chỉ xuất hiện ở L01-6-04, mạch sau.
- **Vì sao lặp nhiều ván thì V tiến tới con số của (4.1).** Không rút ra được từ trang chiếu (L01-5-08). Trang có "V đứng yên khi trung bình mục tiêu bằng V" nhưng không nói điểm đứng yên ấy chính là (4.1) với σ thật, cũng không có dòng lý do.
- **"Mỗi ván, kết quả lùi thêm một nước".** Không rút ra được từ trang chiếu (L01-5-02). Hình chỉ có hai lần dời một bước ở hai ván khác nhau; không ván nào cho thấy giá trị lùi tiếp thêm một nước.
- **Vì sao khởi tạo 0,5, và đổi số khác thì sao.** Không rút ra được từ trang chiếu (L01-5-01).
- **Kiểm thử "O cố định, hai ván từ p: 0,25 rồi 0,75".** Không rút ra được từ trang chiếu (L01-5-07). O cố định nhưng vẫn ngẫu nhiên thì hai ván không lặp lại đúng O 9 rồi O 1.

### 3. Các công thức chính

**L01-5-01, V = (1) 1 + (2) 0 = 1.**
- (1) là thưởng của nước X vừa đánh.
- (2) là giá trị sau đó; ván đã hết nên bằng 0.
- Kết quả: thế cờ X vừa thắng được ghi sẵn 1 trong bảng.
- Kể được. Nhưng trang không nói vì sao bảng không cần thêm số hạng thưởng ở chỗ khác. Ý này cần cho (5.1), xem dưới.

**L01-5-04, (5.1).**
- (1) V(s̃): ước lượng cũ của thế cờ trước.
- (2) α: phần quãng đường được dời. L01-5-03 có "dời nửa đường".
- (3) V(s̃′): mục tiêu, là giá trị của thế cờ X vừa chọn.
- (4) Sai số TD: mục tiêu trừ ước lượng cũ. Dấu của nó cho biết dời lên hay dời xuống.
- Kết quả: V(s̃) mới nằm giữa giá trị cũ và mục tiêu, cách giá trị cũ α lần sai số.

Chỗ hụt:
- (5.1) không có số hạng thưởng, còn mục tiêu ở L01-5-03 lại viết "0 + 0" (thưởng + giá trị sau). Thưởng đã nằm trong giá trị 1 của thế cờ thắng (L01-5-01) thì không rút ra được từ trang chiếu (L01-5-04).
- Khi O kết thúc ván, không có s̃′, mục tiêu là 0. Trang (5.1) không nói; điều này chỉ có ở L01-5-03, trong listing L01-5-05 và ở L01-5-07.
- Dòng thay số "s̃′ sau X 6: 0,5+0,5(1−0,5)=0,75" không nêu thế cờ nào được cập nhật (s̃₄) và không tô màu theo số hạng. Sinh viên phải đối lại với hình ở L01-5-02 mới biết.

**L01-5-08, "V đứng yên khi trung bình mục tiêu bằng V".** Câu này không có công thức. Không rút ra được từ trang chiếu vì sao đúng (thay đổi trung bình bằng α lần trung bình sai số) và nó nghĩa là gì (chính là (4.1)).

## Kiểm trình tự theo NT-RL-14

| Bước theo luật | Trang | Nhận xét |
|---|---|---|
| Mở đầu bài: bài toán, ví dụ chung, ứng dụng có nguồn | L01-1-05…1-09 | Có (TD-Gammon, Tesauro 1995). Không chấm ở đây. |
| Vấn đề | L01-5-01 | Mỏng: chỉ có "cần σ của O", lại chung trang với bảng V và khởi tạo. |
| Trực giác (ý tưởng) | L01-5-02 | Đúng chỗ. Hình tốt, nhưng câu "lùi thêm một nước" không có hình đỡ. |
| Ví dụ, một cập nhật tính tay | L01-5-03 | Đúng chỗ, hiện dần, màu khớp. |
| Phát biểu | L01-5-04 | Đúng chỗ, nhưng dòng thay số lấy trước kết quả của lượt chạy tay (0,75). |
| Listing đủ bước, chia hàm con | L01-5-05, L01-5-05b | Đủ, ba hàm con có tên. |
| Chạy tay hiện dần ngay sau listing | L01-5-06 | Đúng chỗ, có hình. |
| Cài đặt (bài khái niệm) | L01-5-07 | Có, nhưng quá gọn. |
| Đánh giá | L01-5-08 | Thiếu nghĩa của điểm dừng, thiếu chi phí bộ nhớ (L01-7-02 lại nêu giới hạn "bảng quá lớn"), "Chệch" không có số. |
| "Câu hỏi:" | L01-5-10 | Có, và nối sang Mạch 6. |
| "Bài tập: …" cuối mạch | L01-5-11 | Có (01.16), không có lời giải trên trang. |
| Trang tiêu đề mạch (NT-RL-18) | L01-5-00 | Lệch: có dòng dẫn. Từ khóa "thế cờ sau nước đi" đã học ở Mạch 3, không phải kiến thức mới của mạch này. |

Trình tự lớn khớp luật. Các chỗ lệch tính vào **Mạch dẫn dắt**:
- L01-5-01: bước "vấn đề" mỏng và dồn hơn một phần tử mới (bảng V, giá trị thế cờ kết thúc, khởi tạo 0,5).
- L01-5-04: lấy trước con số của lượt chạy tay, nên L01-5-06 không còn là lần vận dụng đầu.
- L01-5-08: phần đánh giá thiếu hai ý luật đòi.
- L01-5-00: trang tiêu đề còn dòng dẫn.

## Góp ý theo trang (xếp theo mức ưu tiên)

### Ưu tiên 1: sửa những chỗ sinh viên không kể lại được

**L01-5-04, nghĩa của mục tiêu.** Tiêu chí: Hiểu trực quan thuật toán; Liên kết ví dụ–toán; Từ lý thuyết đến thuật toán.
- Đổi nhãn (3) thành "(3) mục tiêu: giá trị sau, lấy từ ván; 0 nếu O kết thúc ván".
- Thay dòng "Trực quan." bằng dòng "Diễn giải:" nối với (4.1) và nước tham lam (L01-4-09): *"X chọn tham lam nên V(s̃′) là giá trị lớn nhất ở thế cờ tới tiếp; thưởng đã nằm trong V = 1 của thế cờ thắng."* Câu "hiệu hai ước lượng liên tiếp" có thể chuyển vào nhãn (4): "(4) sai số TD: hiệu hai ước lượng liên tiếp".
- Ghi rõ dòng thay số và tô màu theo (1)–(3): V(s̃₄) ← 0,5 + 0,5·(1 − 0,5) = 0,75. Hay hơn nữa là dùng hình trục số (xem Ưu tiên 2) để khỏi lấy trước con số của L01-5-06.

**L01-5-02, câu "Mỗi ván, kết quả lùi thêm một nước".** Tiêu chí: Hiểu trực quan thuật toán; Trực quan hóa.
- Cách 1: đổi câu cho khớp với hình: "Mỗi cập nhật, kết quả lùi một nước."
- Cách 2: giữ câu và thêm một hàng thứ ba vào hình: "ván sau, bắt đầu trước p". Hàng này có ô "thế cờ đầu" (0,5), một mũi tên nét đứt "dời về" từ ô sau X 4 (0,75), và kết quả 0,625. Đây chính là thế cờ đầu và con số 0,625 của Bài tập 01.9 (L01-6-10, L01-6-11), nên vẫn là một ví dụ chung (TB25) và không thêm trang.

**L01-5-08, điểm dừng và chi phí.** Tiêu chí: Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. Trang "Hội tụ:" có trần 50 âm tiết, đủ chỗ.
- "Nhận xét. V đứng yên khi trung bình sai số TD bằng 0, tức V thỏa (4.1) với σ thật."
- Đổi "Chệch" thành câu có số: "mục tiêu là ước lượng: thế cờ trước p nhận 0,75 từ s̃₄, thật ⅓". Con số ⅓ lấy từ L01-1-07.
- Phương sai: thêm "(O chọn đều)" sau "thật ⅔".
- Chi phí: "mỗi cập nhật O(1); bảng một ô cho mỗi thế cờ sau nước đi gặp được". Câu này chuẩn bị cho giới hạn "bảng quá lớn" ở L01-7-02 và cho Bài tập 01.16 ở L01-5-11.
- Đổi "Lưu ý: luôn tham lam, không chắc hội tụ" thành "Lưu ý: luôn tham lam, V có thể đứng yên ở giá trị sai: ô chưa thử không đổi". Câu cũ không chính xác: V(s̃₉) đứng yên, nhưng đứng ở giá trị sai.

**L01-5-01, vấn đề và khởi tạo có lý do.** Tiêu chí: Ý đồ của mạch; Mạch dẫn dắt.
- Câu đầu: "Nhắc lại: (4.1) cần σ của O, X không biết σ."
- Gộp phần khởi tạo thành một phần tử: "Thế cờ kết thúc biết chắc: thắng 1 (= 1 + 0), bàn đầy 0. Chưa biết: 0,5." Khi đó 0,5 được đọc là "chưa biết", không còn là một con số rơi xuống.
- Nếu vượt 40 âm tiết thì bỏ dòng chữ "X vừa thắng:", vì công thức hiển thị đã nói điều đó.

### Ưu tiên 2: trực quan hóa

**L01-5-04, hình trục số cho (5.1)**, thay dòng thay số chữ. Tiêu chí: Trực quan hóa; Liên kết ví dụ–toán.
- Trục ngang từ 0 đến 1, có vạch 0; 0,25; 0,5; 0,75; 1.
- Hàng "ván 1, sau X 1": chấm tím ở 0,5 (V cũ), chấm xanh dương ở 0 (mục tiêu), ngoặc dưới "sai số −0,5", mũi tên xanh lá đi nửa đường tới 0,25 với nhãn "α = 0,5".
- Hàng "ván 2, sau X 4": tím 0,5, xanh dương 1, mũi tên tới 0,75.
- Màu theo (5.1): tím = (1), xanh lá = (2), xanh dương = (3), ngoặc = (4).
- Nhãn trên hình ≤ 5 âm tiết, để trang giữ dưới trần 30 của trang có hình.

**L01-5-08, hình phương sai và bước học**, thay hai dòng chữ "Phương sai…" và "Bước học dưới 1…".
- Trục ngang: lần thứ 1–6 X đi ô 1, với nước O giả định 9, 4, 6, 9, 4, 6; mục tiêu tương ứng 0, 1, 1, 0, 1, 1.
- Trục dọc: V(s̃₁).
- Hai đường:
  - α = 0,5: 0,5 → 0,25 → 0,625 → 0,8125 → 0,406 → 0,703 → 0,852.
  - α = 0,1: 0,5 → 0,45 → 0,505 → 0,555 → 0,499 → 0,549 → 0,594.
- Một vạch ngang nét đứt ở ⅔ với nhãn "thật (O chọn đều)".
- Chú thích: "giả sử X đi ô 1 mỗi lần".

**L01-5-06, hàng 1 của bảng chạy tay.** Ghi lý do chọn: "0,25; 0,5; 0,5; 0,5 → bằng nhau: ô nhỏ nhất → s̃₄". Hiện giờ sinh viên phải tự suy ra từ chú thích của listing.

### Ưu tiên 3: tinh chỉnh

- **L01-5-07.** Ba ý:
  - "Kiểm: O cố định" sửa thành "O theo kịch bản O 9, rồi O 1"; cố định σ không làm hai ván lặp lại được.
  - Thêm "khóa là thế cờ sau nước X, không phải thế cờ trước nước" và "đặt lại thế cờ trước ở đầu mỗi ván".
  - "Khóa:", "Kiểm:" không có trong danh sách nhãn được phép; viết thành câu thường.
- **L01-5-05.** Ba ý:
  - Chú thích "▷ chưa có thế cờ trước" đang đặt ở dòng "lặp N lần"; chuyển xuống dòng lời gọi CHƠI-MỘT-VÁN.
  - Có thể bỏ tham số s̃trước, thay bằng "s̃trước ← không có" ở đầu hàm; số dòng không đổi.
  - Đầu ra "ước lượng xác suất thắng … khi O cố định" chưa đúng với X luôn tham lam (xem L01-5-08); nên thêm "của X khi chơi theo V".
- **L01-5-10.** Lời giải nên nói đủ hai ý: "(B): 0,75 lớn nhất; ô 9 chưa thử nên vẫn 0,5 và sẽ không được thử." Ý sau mới là cầu nối sang L01-6-01.
- **L01-5-00.** Bỏ dòng dẫn (NT-RL-18). Đổi từ khóa thành kiến thức mới của mạch, ví dụ: "bảng giá trị · cập nhật sai phân thời gian · sai số TD · bước học · khởi tạo".

## Câu hỏi cho tác giả

1. **L01-5-08 và luật "≤ 1 phần tử mới mỗi trang".** NT-RL-14 đòi phần đánh giá gồm điểm bất động, độ chệch–phương sai và chi phí. Ở bài khái niệm, ba khái niệm này dồn vào một trang. Deck đang đúng trần 72 trang: Mạch 1–7 lần lượt có 10, 9, 9, 13, 12, 12, 7 trang. Vì vậy không tách được nếu không bỏ một trang khác. Trang "Hội tụ:" có được miễn luật một phần tử mới không? Tôi không trừ điểm cho chỗ này.
2. **Listing ở L01-5-05 và L01-5-05b.** Hai trang cộng lại có 29 dòng mã giả, vượt sức chứa một trang (2 cột × 14 dòng). Gộp về một trang để lấy chỗ thì phải ép dòng, trái luật. Tôi giữ hai trang và không tính vào điểm.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể được từ L01-5-01/5-02, nhưng "X không biết σ" chỉ nằm ở dòng dẫn L01-5-00 và câu "lùi thêm một nước" ở L01-5-02 không có hình đỡ. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: các bước kể được bằng lời và khớp với lượt chạy tay, nhưng bước then chốt (vì sao mục tiêu là V của thế cờ X chọn tiếp và vì sao lặp lại thì tới (4.1)) chỉ có công thức (L01-5-04, L01-5-08). |
| Mạch dẫn dắt | 8 | Mốc 8: trình tự khớp NT-RL-14, nhưng L01-5-01 vấn đề mỏng và dồn phần tử, L01-5-04 lấy trước kết quả chạy tay, L01-5-08 thiếu ý đánh giá, L01-5-00 còn dòng dẫn. |
| Trực quan hóa | 8 | Mốc 8: hình ở L01-5-02, 5-03, 5-06 mang ý chính, nhưng phép "dời α phần đường" (L01-5-04) và độ chệch, phương sai (L01-5-08) vẫn viết bằng chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: (5.1) có nhãn và dòng thay số, màu khớp L01-5-03, nhưng mục tiêu khi O kết thúc ván và chỗ của thưởng chưa có nghĩa trên trang L01-5-04. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: phép cập nhật có trực giác trên ví dụ, nhưng nhận xét điểm dừng (L01-5-08) không có dòng lý do và không nói nó là (4.1); "Chệch" không có số. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: các dòng của listing gắn với (5.1), khởi tạo và nước tham lam, nhưng dòng lấy V(s̃) làm mục tiêu chưa được gắn với "giá trị sau" của (4.1) trên trang. |
