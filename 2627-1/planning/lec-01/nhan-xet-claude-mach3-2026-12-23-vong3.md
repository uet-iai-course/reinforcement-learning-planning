# Nhận xét của Claude CLI (thay Codex): mạch 3 "Phần thưởng và lợi tức", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01-f.html` tại `6725f8a` cộng thay đổi chưa commit; 9 trang (L01-3-00, L01-3-01, L01-3-02, L01-3-03, L01-3-04, L01-3-05, L01-3-06, L01-3-07, L01-3-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-23-vong2.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 9,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Phần thưởng và lợi tức" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01-f.html#/3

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
- Quyết định đã chốt của điều phối viên (thay tác giả, NT-RL-17), có hiệu lực như luật; không hỏi lại, không trừ điểm vì chúng:
  - Bài 01–03 là bài khái niệm. Mạch khái niệm (vd. phân tích một bước của Bài 01) không phải thuật toán chính, nên không đòi đủ vòng thuật toán. Bảng ở mạch Tổng kết vẫn được xếp nó thành một hàng phương pháp.
  - Một cặp khái niệm đối lập (có/phi mô hình) và "vòng tương tác" (tác tử, môi trường, các tín hiệu) mỗi thứ tính là một phần tử mới.
  - Ví dụ phụ để minh họa một khái niệm mà ví dụ chung không thể hiện được (vd. robot dãy bốn ô ở Bài 01 cho trạng thái khác quan sát) được phép như một hình kết quả, không tính tay.
  - Trang đánh giá của bài khái niệm được gộp điểm dừng, chệch–phương sai, chi phí vào một trang "Hội tụ: …". Trang "Hội tụ: …" hay "Ý tưởng chứng minh: …" có hình thì trần 40, không hình thì trần 50.
  - Tên trò chơi giữ đúng như ghi chú (Tic-tac-toe, backgammon là tên riêng).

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
# Nhận xét bản sửa (vòng 3): Mạch 3 "Phần thưởng và lợi tức" (L01-3-00 → L01-3-08)

Mạch 3 là mạch khái niệm. Thuật toán của bài nằm ở Mạch 5, nên mạch này không cần listing, chạy tay hay trang "Bài tập: …". Mạch được kiểm theo trình tự vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra.

Theo `cac-mach-khac.md`, bài đã ở trần 72 trang, nên mọi đề xuất dưới đây sửa ngay trên trang hiện có. Số âm tiết ghi kèm là ước lượng theo cách đếm của luật; cần chạy `deck_lint.py` lại sau khi sửa.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Từ thế cờ $p$ có hai ván: "X 4, O 1, X 6" thắng, còn "X 1, O 9" thua. Cả hai ván nhận thưởng 0 ngay sau nước đầu ($R_1=0$), nên thưởng tức thời không phân biệt được nước tốt với nước xấu (3-01). Vì vậy cần một con số cộng mọi thưởng tới hết lượt: lợi tức $G_t$ (3-02). Con số này tính được ngược từ cuối ván, mỗi bước một phép cộng (3-03, 3-04).

Nhưng cùng một nước X 1, ván có thể cho $G_0$ là 1 hay 0 tùy O đáp. Vì vậy lấy kỳ vọng, mà kỳ vọng ấy chính là xác suất thắng; giả thuyết phần thưởng nói mọi mục tiêu đều viết được theo cách này (3-05). Tiếp theo, mạch cắt một bước tại thế cờ ngay sau nước X: trước điểm cắt X biết chắc, sau điểm cắt O ngẫu nhiên (3-06). Mạch ghép tất cả thành bài toán "O theo $\sigma$ cố định, X không biết; X làm lớn kỳ vọng của $G_0$" (3-07) và kết thúc bằng câu kiểm tra (3-08).

Phần ý đồ kể lại được trọn từ trang. Còn một chỗ nối phải tự đoán: vì sao sau trang kỳ vọng (3-05) lại sang thế cờ sau nước đi (3-06). Xem điểm trừ 1.

### 2. Các thủ tục và khái niệm vận hành

Mạch không có thuật toán. Có bốn thủ tục và khái niệm vận hành.

**(a) Lợi tức (3-02)**
- Ý tưởng: chấm một nước bằng tổng mọi thưởng từ sau nước đó tới hết lượt.
- Cách làm: đứng ở bước $t$ của một ván đã chơi, lấy thưởng kế tiếp rồi cộng mọi thưởng còn lại tới bước $T$. $T$ là số nước của X trong ván (3-01).
- Vì sao giải được vấn đề: thưởng 1 đến muộn vẫn được cộng vào nước đầu. Ván thắng ($T=2$) được 1, ván thua ($T=1$) được 0.
- Khác với trước: Mạch 2 chỉ có $R_1$, mà $R_1$ như nhau ở cả hai ván.
- Kể lại được đầy đủ. Còn một chỗ nhỏ: câu "Mọi thưởng tới hết ván đều tính như nhau" không nói "như nhau" là so với cái gì (điểm trừ 5).

**(b) Tính lợi tức ngược (3-03, 3-04)**
- Ý tưởng: lợi tức từ một bước bằng thưởng kế tiếp cộng lợi tức từ bước sau, đã gói sẵn thành một số.
- Cách làm:
  - đặt 0 ở cuối ván;
  - lùi một bước, cộng thưởng của bước đó (màu cam) vào số vừa có (màu xanh);
  - lặp tới đầu ván.
- Bảng hiện dần đúng thứ tự $t=2,1,0$ của ván thắng rồi $t=1,0$ của ván thua. Hình 3-03 cho cùng kết quả: "từ q: 1", "từ p: 0 + 1 = 1".
- Vì sao đúng: tách số hạng đầu khỏi tổng, phần còn lại là $G_{t+1}$ (dòng Chứng minh).
- Vì sao cần: "$G_{t+1}$ gói phần còn lại: $G_t$ cần một phép cộng" (3-03).
- Dòng ⟨bấm 6⟩ cho biết ở Tic-tac-toe mọi $G_t$ bằng kết quả cuối ván. Dòng ⟨bấm 7⟩ cho thấy phép cộng từng bước có ích khi có thưởng giữa ván: $-0{,}1$ ba lần rồi $+1$ cho $1;\ 0{,}9;\ 0{,}8;\ 0{,}7$. Dãy này nay có đường tính.
- Còn phải đoán nhẹ (L01-3-04):
  - bốn số ứng với $G_3,\dots,G_0$, nhưng trang không ghi chỉ số;
  - "robot" là robot dãy bốn ô ở L01-2-05 hay một robot khác? Nếu là robot dãy bốn ô thì bốn lần thưởng không khớp ngay với ba lần dời ô.

**(c) Kỳ vọng của lợi tức và giả thuyết phần thưởng (3-05)**
- Ý tưởng: một nước không cho một $G_0$ cố định, nên chấm nước bằng trung bình của $G_0$ theo nước của O.
- Cách làm (theo hình):
  - X 1 từ $p$;
  - O có ba nước, mỗi nước xác suất $\tfrac13$;
  - hai nhánh X 9 thắng (1), một nhánh O thắng (0);
  - lấy trung bình được $\tfrac23$.
- Vì sao kỳ vọng là xác suất thắng: "$G_0$ chỉ là 1 hay 0, như $W$". Sinh viên nhớ lại được L01-1-07. Chỗ hở lớn nhất của bản trước đã được lấp.
- Còn hai chỗ chưa rõ:
  - **Không rút ra được từ trang chiếu (L01-3-05): vì sao hòa được 0 chứ không phải 0,5.** Câu trả lời: mục tiêu là đếm ván thắng, và giả thuyết phần thưởng nói chọn thưởng là chọn mục tiêu. Đây chính là ý nối ví dụ với câu Nhận xét.
  - Câu "Nhận xét. Mọi mục tiêu viết được thành…" đọc như một sự thật đã chứng minh, trong khi tiêu đề gọi nó là giả thuyết (điểm trừ 3).

**(d) Thế cờ sau nước đi và luật một bước (3-06, 3-07)**
- Ý tưởng: cắt mỗi bước ngay sau nước X. Phần trước điểm cắt do X quyết định trọn; phần sau là O ngẫu nhiên.
- Hình 3-06 nay có hai nhánh nét đứt "O 6 …", "O 9 …" tỏa ra từ khung "sau nước đi". Tính ngẫu nhiên được vẽ chứ không chỉ viết.
- Cách làm (theo lưu đồ 3-07):
  - X đặt quân; X thắng thì thưởng 1, hết ván (X 6 ở q);
  - bàn đầy thì thưởng 0, hòa;
  - nếu chưa, tới "sau nước đi", O đi;
  - O thắng hoặc bàn đầy thì thưởng 0, hết ván (X 1, O 9);
  - nếu không, thưởng 0 và lại đến phiên X (X 4, O 1).
- Vì sao cần: "Chọn nước là chọn $\tilde s$", và O chỉ nhìn $\tilde s$ để đáp.
- Ký hiệu $\tilde s$, $\sigma$ vẫn chưa gắn vào hình. Nhưng nhãn "sau nước đi" trùng tên khái niệm, nên việc ghép không khó.

### 3. Các công thức chính

**$G_t=R_{t+1}+(R_{t+2}+\dots+R_T)$ (3-02)**
- (1), cam: thưởng ngay sau nước thứ $t$.
- (2), xanh: mọi thưởng về sau tới hết lượt.
- Dòng thay số có $T$ của từng ván: $0+1=1$ và $0+0=0$.
- Kể lại được. Còn một chỗ nhỏ: ở ván thua ($T=1$), khối (2) là tổng rỗng nhưng vẫn ghi "0" xanh, không có lời giải thích.

**$G_t=R_{t+1}+G_{t+1}$, $G_T=0$ (3-03)**
- (1) như trên.
- (2): cả phần ván còn lại gói thành một số (cùng màu xanh với khối "về sau" ở 3-02).
- $G_T=0$: hết ván thì hết thưởng (nhãn "hết thưởng: 0").
- Kết quả dùng để điền bảng 3-04, mỗi hàng một phép cộng.
- Kể lại được đầy đủ.

**$\mathbb E[G_0]=\tfrac13\cdot1+\tfrac13\cdot1+\tfrac13\cdot0=\tfrac23$ (3-05)**
- Mỗi $\tfrac13$ là xác suất một nước của O (khớp nhãn cạnh "1/3").
- Mỗi 1, 1, 0 là $G_0$ của một ván (khớp lá "thắng: 1", "O thắng: 0").
- Tổng là xác suất thắng khi X đi ô 1.
- Kể lại được. Còn hai chỗ chưa khớp:
  - công thức ghi $\mathbb E[G_0]$ mà không ghi điều kiện "X đi ô 1". Trong khi đó, $\mathbb E[G_0]$ ở 3-07 lấy cả theo cách X chọn nước. Hai đại lượng cùng tên nhưng khác nghĩa;
  - lá cây ghi "thắng: 1" chứ không ghi "$G_0=1$", và màu các số hạng không trùng màu lá.

**$\sigma(\cdot\mid\tilde s)$ (3-07)**
- Đo xác suất O chọn từng ô trống của $\tilde s$. "Cố định" là không đổi giữa các ván; X không biết.
- **Không rút ra được từ trang chiếu (L01-3-07):** giá trị cụ thể của $\sigma$ tại một $\tilde s$. Ví dụ là các số $\tfrac13$ ở cây 3-05, nhưng 3-05 đứng trước khi $\sigma$ được định nghĩa. 3-07 chỉ ghi "ví dụ: chọn đều", không chỉ ra $\tilde s$ nào, không có số. Sinh viên phải tự ghép hai trang.
- Ý "O chỉ nhìn $\tilde s$" chỉ nằm trong ký hiệu điều kiện. Đây là ý mà L01-4-04 và L01-5-01 dựa vào.

**"Mục tiêu của X: làm lớn kỳ vọng của $G_0$, tức xác suất thắng" (3-07)**
- Rút ra được nhờ 3-05.
- Trang không nói $G_0$ tính từ thế cờ nào ($p$ hay bàn trống).
- Trang không nói kỳ vọng ở đây lấy theo cả nước của O lẫn cách X chọn, khác với 3-05.

---

## Đối chiếu với nhận xét lần trước

| # | Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|---|
| 1 | 3-05: câu nối "$G_0$ là 1 hay 0", nối với $W$ | Đã làm | Tốt. "$G_0$ chỉ là 1 hay 0, như $W$: kỳ vọng là xác suất thắng" vừa nêu lý do vừa nối với Mạch 1. Câu vấn đề ("cùng một nước, $G_0$ khác nhau tùy O") vẫn chỉ nằm ở nhãn hình "một nước, nhiều ván", nhưng hình đủ rõ. |
| 1b | 3-05: cạnh $\tfrac13$, dòng thay số $\mathbb E[G_0]$ | Đã làm | Tốt. Ba cạnh ghi "O 4 · 1/3" và có công thức hiển thị đầy đủ. Lá chưa ghi $G_0$; "trung bình: 2/3" nay trùng với công thức. |
| 1c | Nhãn "Giả thiết:" | Đổi thành "Nhận xét." | Hết lỗi dùng sai từ "giả thiết", nhưng giả thuyết lại bị trình bày như một sự thật (điểm trừ 3). |
| 2 | 3-04: dòng thưởng giữa ván rõ dãy thưởng, bỏ "robot" | Làm một nửa | "−0,1 ba lần rồi +1" nay rõ bốn thưởng và có đường tính tới 0,7. Chữ "robot" vẫn còn, chưa ghi chỉ số $G_3,\dots,G_0$. |
| 3 | 3-03: khôi phục "$G_{t+1}$ gói phần còn lại" | Đã làm | Tốt, gọn hơn đề xuất mà vẫn đủ ý. Cụm "gói phần còn lại" là nền cho L01-4-08 và L01-5-01. |
| 4 | 3-06, 3-07: gắn $\tilde s$, $\sigma$ vào hình; "theo $\sigma$" trong câu mục tiêu | Chưa làm (3-06 có thêm nhánh nét đứt) | Nhánh "O 6 …", "O 9 …" ở 3-06 là cải tiến tốt. Lưu đồ 3-07 và câu mục tiêu giữ nguyên. |
| 5 | 3-08: phương án (C) "tùy nước của O" | Đã làm đúng như đề xuất | Tốt. Câu hỏi nay chạm cả lưu đồ 3-07 (nhánh "X thắng? → có"). |
| 6 | 3-01: $R_1$, $R_2$ trên mũi tên; 3-02: "(2) rỗng" | Làm một phần | 3-02 thêm "$T=2$", "$T=1$", đủ để sinh viên tự suy ra (2) rỗng. 3-01 vẫn ghi "thưởng 0", "thưởng 1"; câu "Ở cả hai ván, $R_1=0$" đã nối được, nên chỉ còn là tinh chỉnh. |

Tóm lại, ba chỗ hở lớn của vòng trước đã được lấp: lý do "kỳ vọng = xác suất thắng", dòng thay số của kỳ vọng, và câu trực quan của hệ thức đệ quy. Phần còn lại tập trung ở 3-07 ($\sigma$ chưa có số và chưa lên hình) và ở chỗ nối 3-05 → 3-06.

---

## Kiểm trình tự (NT-RL-14, mạch khái niệm)

| Khái niệm | Vấn đề | Trực giác | Ví dụ | Phát biểu | Vận dụng | Nhận xét |
|---|---|---|---|---|---|---|
| Lợi tức | 3-01 ✓ | 3-02 ✓ | 3-01, 3-02 ✓ | 3-02 ✓ | 3-04 ✓ | Đạt. |
| Hệ thức đệ quy | trong câu Trực quan | 3-03, **sau** Chứng minh | hình 3-03 ✓ | 3-03 ✓ | 3-04 ✓ | Lệch nhẹ: phát biểu → chứng minh → trực quan. Câu Trực quan đang làm cả việc nêu vấn đề nhưng đứng cuối trang. |
| Kỳ vọng, giả thuyết phần thưởng | nhãn hình "một nước, nhiều ván" | "như $W$" ✓ | hình + dòng thay số ✓ | Nhận xét ✓ | 3-07 ✓ | Đạt. Vấn đề chỉ ở dạng nhãn. |
| Thế cờ sau nước đi | 3-06 ✓ | hình ✓ | hình ✓ | 3-06 ✓ | 3-07 ✓ | Bản thân trang đạt, nhưng chỗ chuyển từ 3-05 sang 3-06 không có lý do. |
| Kiểm tra | | | | | | 3-08 kiểm hệ thức đệ quy và luật kết thúc; kỳ vọng và $\sigma$ không có câu kiểm tra (xem Câu hỏi cho tác giả). |

Mạch không phải mạch thuật toán, nên không đòi listing, chạy tay hay trang "Bài tập: …". Mạch vẫn có một "Câu hỏi:" ở cuối.

---

## Điểm trừ và cách sửa

### 1. L01-3-05 → L01-3-06: chỗ chuyển thiếu lý do
Tiêu chí: Mạch dẫn dắt, Từ lý thuyết đến thuật toán.

3-05 kết bằng câu Nhận xét về kỳ vọng tổng thưởng; 3-06 mở bằng "X biết chắc bàn sau nước". Không câu nào nói cây ở 3-05 tách nhánh đúng ở thế cờ sau nước X. Cây ở 3-05 lại là ví dụ đẹp nhất cho $\tilde s$: mọi nhánh ngẫu nhiên mọc ra từ bàn "X 1 từ $p$".

**Cách sửa đề xuất: đổi chỗ 3-05 và 3-06.** Không thêm trang. Chuỗi mới đọc như sau:
- 3-04: tính $G$ của một ván đã chơi;
- 3-06: một bước gồm phần X biết chắc và phần O ngẫu nhiên;
- 3-05: vậy một nước cho $G_0$ ngẫu nhiên, nên lấy kỳ vọng; giả thuyết phần thưởng;
- 3-07: $\sigma$ và mục tiêu "làm lớn kỳ vọng của $G_0$" đứng ngay sau câu giả thuyết.

Sau khi đổi:
- Ở hình 3-05, nhãn gốc "X 1 từ p" thành "sau nước đi, X 1 từ p" (≤ 5 âm tiết, không tính). Câu "O đáp ngẫu nhiên" ở 3-06 trở thành câu vấn đề của 3-05.
- Ở 3-00, đổi thứ tự từ khóa: "… hệ thức đệ quy · thế cờ sau nước đi · giả thuyết phần thưởng".

Nếu giữ thứ tự cũ thì phải thay chữ ở 3-06 (đang khoảng 31 âm tiết, ở trần 30 của trang có hình). Ví dụ, thay "X biết chắc bàn sau nước, O đáp ngẫu nhiên." bằng "Cây trước tách nhánh sau nước X: X biết chắc, O ngẫu nhiên." (khoảng 13 âm tiết, tăng 3). Khi đó phải bớt 3 âm tiết ở dòng định nghĩa. Vì vậy đổi chỗ trang là cách rẻ hơn.

### 2. L01-3-07: $\sigma$ không có số và không lên hình; "O chỉ nhìn $\tilde s$" chỉ nằm trong ký hiệu
Tiêu chí: Liên kết ví dụ–toán, Trực quan hóa, Từ lý thuyết đến thuật toán.

Trang đang khoảng 29 âm tiết, sát trần 30 của trang có hình. Vì vậy chỉ sửa nhãn hình (mỗi nhãn ≤ 5 âm tiết):
- Hộp "sau nước đi" → "sau nước đi $\tilde s$".
- Mũi tên "O đi" → "O đi theo $\sigma(\cdot\mid\tilde s)$". Mũi tên của O mọc ra chỉ từ hộp $\tilde s$, nên hình tự cho thấy "O chỉ nhìn $\tilde s$", là ý mà L01-4-04 và L01-5-01 dựa vào.
- Nhãn "ví dụ: chọn đều" → "ví dụ: $\tfrac13$ mỗi ô, như cây X 1". Câu này dài hơn 5 âm tiết nên sẽ bị tính. Nếu trần không cho phép, giữ "chọn đều: $\tfrac13$ mỗi ô" (khoảng 5 âm tiết).

Nếu làm điểm trừ 1 (đổi chỗ trang), các số $\tfrac13$ của 3-05 đứng ngay trước 3-07. Khi đó nhãn "$\tfrac13$ mỗi ô" đủ để sinh viên thấy ngay đó là $\sigma$.

### 3. L01-3-05: giả thuyết bị trình bày như sự thật; lá cây và công thức chưa khớp hẳn
Tiêu chí: Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán, Trực quan hóa.

- **Câu Nhận xét.** Thay "Nhận xét. Mọi mục tiêu viết được thành làm lớn kỳ vọng tổng phần thưởng." (khoảng 15 âm tiết) bằng "Nhận xét. Giả thuyết cho rằng mọi mục tiêu đều là làm lớn kỳ vọng tổng thưởng." (khoảng 17 âm tiết). Bù lại, bỏ chữ "chỉ" ở dòng trên và rút "kỳ vọng là xác suất thắng" thành "kỳ vọng: xác suất thắng". Trang vẫn khoảng 29 âm tiết.
- **Công thức.** Ghi $\mathbb E[G_0\mid A_0=1]$ thay cho $\mathbb E[G_0]$. $A_t$ đã có ở L01-2-02, kỳ vọng có điều kiện đã có ở L01-1-02, nên không thêm phần tử mới. Như vậy $\mathbb E[G_0]$ của 3-07, lấy theo cả cách X chọn, không bị đọc lẫn với kỳ vọng của một nước cố định. Dạng này cũng khớp với $\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$ ở L01-4-06.
- **Hình.** Ba lá ghi "X 9 thắng: $G_0=1$", "X 9 thắng: $G_0=1$", "O thắng: $G_0=0$". Tô ba số hạng trong công thức cùng màu viền với lá tương ứng: cam, cam, xanh lá. Bỏ dòng "trung bình: 2/3" vì công thức hiển thị đã nói điều đó.

### 4. L01-3-04: dòng thưởng giữa ván còn chữ "robot" và chưa có chỉ số
Tiêu chí: Liên kết ví dụ–toán, Hiểu trực quan thuật toán.

Trang sát trần 40. Gói dãy số vào hai công thức nội dòng (mỗi công thức tính 1 âm tiết), vừa bớt âm tiết vừa hết mơ hồ:

"Thưởng giữa ván khác 0, chẳng hạn $(-0{,}1;\,-0{,}1;\,-0{,}1;\,1)$: tính ngược $G_3,\dots,G_0=1;\ 0{,}9;\ 0{,}8;\ 0{,}7$."

Nếu tác giả cố ý dùng lại robot dãy bốn ô của L01-2-05, thì ghi "robot dãy bốn ô" và cho số lần thưởng khớp với số lần dời ô trên hình 2-05. Nếu không, bỏ chữ "robot".

### 5. L01-3-03 và L01-3-02: thứ tự trực giác và câu trực quan mơ hồ
Tiêu chí: Mạch dẫn dắt.

- **3-03.** Đưa dòng "Trực quan. $G_{t+1}$ gói phần còn lại: $G_t$ cần một phép cộng." lên trước "Mệnh đề." Không tốn âm tiết. Thứ tự khi đó thành trực giác → phát biểu → chứng minh, đúng NT-RL-14. Nhãn hình "từ q: 1" thành "từ q: 1 + 0 = 1" (cam 1, xanh 0) để hai tầng của hình cùng cho thấy phép cộng của hệ thức, khớp hàng $t=1$ của bảng 3-04.
- **3-02.** "Mọi thưởng tới hết ván đều tính như nhau" chưa nói câu này dùng làm gì. Đề xuất: "Trực quan. Chấm nước bằng tổng thưởng tới hết ván, sớm hay muộn như nhau." Tăng khoảng 4 âm tiết; trang khoảng 38, dưới trần 40. Cụm "sớm hay muộn như nhau" cũng mở đường cho chiết khấu ở Bài 02.

### 6. L01-3-07: $G_0$ tính từ đâu (tinh chỉnh)
Tiêu chí: Liên kết ví dụ–toán.

Mọi ví dụ của mạch xuất phát từ $p$, còn L01-1-05 xuất phát từ bàn trống. Nếu điểm trừ 2 giải phóng được chữ (ví dụ, bớt "với xác suất" khi $\sigma$ đã nằm trên hình), thì thêm "từ thế cờ xuất phát" vào câu mục tiêu (khoảng 5 âm tiết). Nếu không còn chỗ thì để ở ghi chú diễn giả.

---

## Câu hỏi cho tác giả

1. **Câu kiểm tra cho nửa sau của mạch** (kỳ vọng, $\sigma$). 3-08 nay chạm được lưu đồ qua phương án (C), nhưng vẫn không kiểm kỳ vọng hay $\sigma$. Trang 3-08 đã khoảng 40 âm tiết, nên không thêm được ý. Một câu riêng cần thêm một trang, trong khi bài đã ở trần 72. Câu "O đánh ô nhỏ nhất" cũng đã có ở L01-1-08, nên đổi câu hỏi hiện tại sang nó sẽ bị trùng. Tác giả có muốn đổi một trang ở mạch khác lấy câu này không? Không trừ điểm.
2. **Nhãn cho giả thuyết.** Danh sách nhãn không có "Giả thuyết:". Cách sửa ở điểm trừ 3 dùng "Nhận xét." kèm chữ "Giả thuyết cho rằng…". Nếu tác giả muốn một nhãn riêng cho các giả thuyết (giả thuyết phần thưởng, sau này có thể là giả thuyết Markov) thì cần sửa danh sách nhãn trong `NGUYEN-TAC-HOC-PHAN.md`. Không trừ điểm.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: vấn đề (3-01), lý do cần lợi tức, lý do lấy kỳ vọng ("như $W$", 3-05) và vai trò của $\tilde s$ ("Chọn nước là chọn $\tilde s$") đều kể lại được từ mặt trang; chỗ còn góp ý là thứ tự trang. |
| Hiểu trực quan thuật toán | 9 | Mốc 9: thủ tục tính ngược kể lại được bằng lời, có lý do (dòng Chứng minh, câu Trực quan) và khớp bảng hiện dần 3-04 cùng hình 3-03; dãy thưởng giữa ván nay có đường tính, chỉ còn tinh chỉnh tên "robot" và chỉ số $G_3,\dots,G_0$. |
| Mạch dẫn dắt | 8,5 | Giữa 8 và 9: mỗi trang đẩy câu hỏi thêm một bước và 3-08 nay chạm lưu đồ, nhưng chỗ chuyển 3-05 → 3-06 thiếu lý do và 3-03 đặt trực quan sau chứng minh. |
| Trực quan hóa | 8,5 | Giữa 8 và 9: cây 3-05 (cạnh $\tfrac13$), hình 3-03 (ngoặc màu) và nhánh nét đứt ở 3-06 mang ý chính, còn lưu đồ 3-07 chưa ghi $\tilde s$, $\sigma$ và lá 3-05 chưa ghi $G_0$, nên phải đọc kèm chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa 8 và 9: $G_t$, hệ thức đệ quy và $\mathbb E[G_0]$ đều có dòng thay số và màu xuyên trang, còn $\sigma(\cdot\mid\tilde s)$ ở 3-07 không có giá trị cụ thể trên trang (L01-3-07) và $\mathbb E[G_0]$ ở 3-05 với 3-07 khác nghĩa mà cùng ký hiệu. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: hệ thức đệ quy có hình, trực quan và dòng chứng minh; "kỳ vọng của $G_0$ là xác suất thắng" có ví dụ và lý do (biến chỉ nhận 1 hay 0, như $W$); còn lại là tinh chỉnh cách gọi giả thuyết ở câu Nhận xét. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa 8 và 9: cụm "$G_{t+1}$ gói phần còn lại" (nền của (4.1), (5.1)) và "Chọn nước là chọn $\tilde s$" đã có trên trang, nhưng ý "O chỉ nhìn $\tilde s$", mà bảng $V(\tilde s)$ ở L01-5-01 dựa vào, chỉ nằm trong ký hiệu $\sigma(\cdot\mid\tilde s)$, chưa có lời hay hình. |
