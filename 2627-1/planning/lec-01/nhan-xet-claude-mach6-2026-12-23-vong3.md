# Nhận xét của Claude CLI (thay Codex): mạch 6 "Thăm dò bằng nước $\varepsilon$-tham lam", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01-i.html` tại `b732d86` cộng thay đổi chưa commit; 12 trang (L01-6-00, L01-6-01, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-6-11).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-23-vong2.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Thăm dò bằng nước $\varepsilon$-tham lam" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01-i.html#/6

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 12 trang của phần này, đúng thứ tự trình chiếu (L01-6-00, L01-6-01, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-6-11), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-6-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sau chỉnh sửa (vòng 3): mạch 6 «Thăm dò bằng nước ε-tham lam», L01-6-00 → L01-6-11

Tôi đã đọc lần lượt 12 ảnh trong `trang/`. Công thức lấy từ `mach.md`. Tôi đối chiếu bản này với `nhan-xet-truoc.md` và dùng `cac-mach-khac.md` để biết sinh viên đã học gì ở mạch 1–5. Bài vẫn ở trần 72 trang, nên mọi đề xuất dưới đây chỉ sửa trên trang đang có, không thêm trang.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở mạch 5, X học bảng V bằng sai phân thời gian và luôn đi nước tham lam. Biểu đồ L01-6-01 cho thấy hậu quả sau hai ván. Ô 4 có V lớn nhất (0,75) nên được chọn lại, dù khi chơi tốt nhất ô này chỉ thắng 1/3. Ô 9 thắng chắc (vạch xanh ở 1) nhưng chưa được đi ván nào. Ô 9 lại hòa với ô 6, và luật phá hòa chọn ô 6, nên ô 9 có thể không bao giờ được thử. Trong khi đó V(s̃₉) chỉ đổi khi X đi ô 9. Vì vậy cần thăm dò, tức thỉnh thoảng đi một nước không tham lam.

Mạch đi theo thứ tự: giới hạn (6-01) → khai thác và thăm dò (6-02) → nước ε-tham lam (6-03) → quy tắc "nước thăm dò không làm mục tiêu" (6-04) → listing (6-05) → chạy tay, ô 9 lên 0,75 (6-06) → bốn giả thiết hội tụ (6-07) → câu hỏi và bài tập.

Ý 1 kể lại được trọn vẹn từ trang mở mạch L01-6-01. Chỉ còn một chỗ diễn đạt gọn quá: "Hòa ô 6" không có chủ ngữ, sinh viên phải tự hiểu là "ô 9 hòa ô 6".

### 2. Phương pháp và thuật toán

**a) Nước ε-tham lam (L01-6-03)**
- **Ý tưởng:** phần lớn thời gian X đi nước tham lam; với xác suất ε, X rút đều một ô trống.
- **Các bước:** tìm nước có V lớn nhất. Với xác suất 1 − ε thì đi nước đó. Còn lại thì rút đều trong các ô trống, kể cả chính nước tham lam.
- **Vì sao giải được vấn đề:** nước nào cũng có xác suất dương, nên ô 9 sớm muộn cũng được đi.
- **Khác cách chọn cũ:** cách cũ tất định, cách mới ngẫu nhiên; ε = 0 cho lại cách cũ.
- Hình đọc được không cần chữ: nhánh tham lam 0,8, mỗi ô 0,05, ô 4 tổng 0,85, phần thăm dò 0,15.

**b) Học giá trị với nước ε-tham lam (L01-6-04, 6-05, 6-06)**
- **Ý tưởng:** giữ thuật toán mạch 5. Thay cách chọn nước, và không dời V của thế cờ trước khi nước vừa đi là nước thăm dò.
- **Các bước, kể bằng lời:**
  1. Chọn nước theo ε-tham lam. Đánh dấu "thăm dò" nếu V của nước đó thấp hơn hẳn mức lớn nhất; nếu bằng nhau thì không tính là thăm dò.
  2. Nếu có thế cờ trước và nước vừa đi không phải thăm dò, dời V của thế cờ trước về V của thế cờ vừa chọn.
  3. Nếu nước của X kết thúc ván thì dừng.
  4. O đi. Nếu O kết thúc ván, dời V của thế cờ vừa chọn về 0 rồi dừng.
  5. Nhớ thế cờ vừa chọn làm thế cờ trước, kể cả khi nó đến từ nước thăm dò.
- **Vì sao bỏ cập nhật:** hình L01-6-04 nay có số. Ở q, X 6 thắng ngay (1), X 9 chỉ được 0,5. Mục tiêu phải ước lượng xác suất thắng khi X chơi tốt nhất, nên 0,5 không được làm mục tiêu cho s̃₄: "không dời: giữ 0,75". Kể lại được.
- **Khớp listing và chạy tay:**
  - Lượt chạy tay đi đúng các dòng tô: nhánh ε chọn ô 9; nhớ s̃₉ dù thăm dò; nước tham lam X 6 thắng; s̃₉ từ 0,5 lên 0,75.
  - Nhánh bỏ cập nhật không xuất hiện trong lượt chạy, vì ở lần gọi đầu chưa có thế cờ trước. Nhánh này đã được vẽ ở L01-6-04, mà vòng rút gọn chỉ đòi một bước chạy tay, nên chấp nhận được.
- **Khác mạch 5:** hai dòng tô và một hàm con mới; ε = 0 cho lại thuật toán cũ.
- **Chỗ phải đoán (chưa đến mức không rút ra được):**
  - **L01-6-04:** vì sao vẫn học sau nước thăm dò. Hình có mũi tên "vẫn học" và có câu "Sau X 9 vẫn học từ O 6", nhưng cả hai chỉ nêu sự việc. Lý do ("thăm dò để học giá trị của chính nước đó") nằm ở bảng L01-6-02 ("Về sau: học ô 9"), cách hai trang. Sinh viên phải tự nối hai chỗ này.
  - **L01-6-06:** "Diễn giải: ô 9 ngang ô 4." Trang dừng ở đây. Theo luật phá hòa (chính L01-6-01 vừa nhắc), lần sau X vẫn chọn ô 4. Trang không nói ô 9 còn dưới 1, ô 4 còn trên 1/3, và cần thêm lần thử để hai giá trị tách ra. Sinh viên đoán được nhưng phải tự suy.

### 3. Các công thức chính

- **Pr(a\*) = (1) 1 − ε + (2) ε/|𝒜(s)|; Pr(a) = ε/|𝒜(s)| với a ≠ a\*** (L01-6-03)
  - (1) là xác suất rơi vào nhánh tham lam; khi đó X chắc chắn đi a\*.
  - (2) là phần ε chia đều cho mọi ô trống, kể cả a\*.
  - Thay số trên hình: 0,8 + 0,05 = 0,85 cho ô 4; mỗi ô khác 0,05. L01-6-08 có thêm dòng 0,2/4 = 0,05.
  - Kể đủ.
- **Dấu thăm dò V(s̃) < V(s̃\*)** (L01-6-05): nước có V thấp hơn hẳn mức lớn nhất; hòa thì không. Thay số ở L01-6-06: 0,5 < 0,75. Kể đủ.
- **Phép cập nhật (5.1) có điều kiện** (L01-6-06): cũ + bước học × (mục tiêu − cũ).
  - Màu khớp L01-5-04: tím là V cũ, xanh lục là α, xanh dương là mục tiêu.
  - Thay số: 0,5 + 0,5 (1 − 0,5) = 0,75.
  - Trường hợp bị bỏ có số trên hình L01-6-04: "giữ 0,75".
  - Kể đủ.
- **1/0,05 = 20** (L01-6-08): số lần qua p trung bình trước khi thử ô 9. Kể được; ký hiệu lạ "(1 : 0,025)" của bản trước đã hết.

**Kết luận mục Kể lại:** cả ba ý làm được chỉ từ mặt trang. Không còn chỗ nào "không rút ra được từ trang chiếu"; còn hai chỗ phải tự suy, ở L01-6-04 và L01-6-06.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Ba dòng chữ mới, nói thẳng "ô 9 có thể không được thử" | 6-01 | **Đã làm** | Đúng như đề xuất, 29/30 âm tiết. Đã gỡ chỗ phải đoán về Ý đồ. |
| Hình so sánh khai thác và thăm dò | 6-02 | **Làm một phần** | Thay dòng "Trực quan." bằng bảng hai hàng "Ván này · Về sau", hiện dần. Đã có cấu trúc so sánh, nhưng chưa có số và chưa là hình. |
| Tinh chỉnh a\* (ô 4), nối với π | 6-03 | Không làm | Tùy chọn, hình đã có "nhánh tham lam → ô 4". Không trừ điểm. |
| Ghi V lên hình | 6-04 | **Đã làm, tốt** | Hình có "sau X 9: 0,5", "thắng ngay: 1", "không dời: giữ 0,75". Ý tưởng bỏ cập nhật nay có số. |
| Câu lý do của "vẫn học" | 6-04 | Chưa làm | Vẫn là "Sau X 9 vẫn học từ O 6." |
| Đổi câu (c) của bài tổng hợp | 6-10, 6-11 | Không làm, **hợp lý** | Tác giả không đưa 0,625 lên 6-04, nên (c) vẫn là câu hỏi mở. Giữ (c) là nhất quán. |
| Một dòng "Lưu ý:" cài đặt | 6-05 | Không làm | Không bắt buộc với mạch cải tiến. |
| Sửa "Diễn giải" khi hòa | 6-06 | Chưa làm | Còn chỗ phải tự suy (xem mục 2b). |
| Nghĩa cụ thể của "giảm thích hợp"; nối với α = 0,5 | 6-07 | **Đã làm** | "α giảm theo số lần sửa"; "chạy tay α = 0,5: dao động". |
| Thống nhất "đích" và "mục tiêu" | 6-07 | **Làm một phần** | Hàng 4 nay là "mục tiêu tham lam". Hàng 1 còn "đích đứng yên · đích đổi", mà "đích" chưa được định nghĩa. |
| "(1 : 0,025)" → 1/x | 6-08 | **Đã làm** | Đổi luôn ε = 0,2 cho khớp 6-03 và 6-06. Hệ quả phụ: đáp án nay đã có sẵn trên 6-03 và 6-06 (xem dưới). |
| Bỏ "Thuật toán 01.23" | 6-10 | **Đã làm** | Thay bằng "nước ε-tham lam, α = 0,5, ván như hình, bảng". |

Tóm lại, các chỗ phải đoán ở 6-01 và 6-04 (thiếu số), 6-07 (bước học) và 6-08 đã được gỡ. Còn lại: lý do "vẫn học" (6-04), đoạn sau khi hòa (6-06), chữ "đích" (6-07). Có thêm một vấn đề mới sinh ra từ lần sửa: câu hỏi 6-08 nay hỏi lại đúng con số đã cho.

---

## Góp ý theo trang (những gì còn cần sửa)

### L01-6-01: tinh chỉnh chủ ngữ, giữ 29 âm tiết
Đổi "Hòa ô 6, phá hòa chọn ô 6: ô 9 có thể không được thử." thành "Ô 9 hòa ô 6, phá hòa chọn ô 6: có thể không được thử." Số âm tiết không đổi (15), và người đọc không phải đoán vế nào hòa với vế nào.

### L01-6-02: đặt ví dụ trước phát biểu, thêm số vào ô bảng
- **Thứ tự.** Theo NT-RL-14, mạch khái niệm đi trực giác → ví dụ → phát biểu. Đưa bảng lên trên, hai dòng "Định nghĩa." xuống dưới. Không tốn âm tiết.
- **Số trong ô** (số trong ô bảng không tính âm tiết):
  - hàng khai thác: "X 4 | V lớn nhất (0,75) | ô 9 vẫn 0,5, chưa học";
  - hàng thăm dò: "X 9 | V kém hơn (0,5 < 0,75) | học ô 9".
- Sinh viên thấy ngay cái giá ở cột "Ván này" và cái được ở cột "Về sau", bằng đúng số của biểu đồ 6-01.
- (Tùy chọn) Nếu muốn đạt "mọi so sánh được vẽ": thay bảng bằng hình hai mũi tên từ p, "X 4 · khai thác" và "X 9 · thăm dò", mỗi đầu mũi tên có một cột V nhỏ cùng kiểu biểu đồ 6-01. Hai dòng định nghĩa khoảng 18 âm tiết, vẫn dưới trần 30 của trang có hình.

### L01-6-03: đảo "Trực quan." lên trước, lưu ý ký hiệu mới
- Đưa dòng "Trực quan. Nước nào cũng có xác suất dương; ở p, ε = 0,2:" cùng hình thanh xác suất lên trước "Định nghĩa.". Như vậy trang đi ví dụ → phát biểu.
- Trang mang hai phần tử mới: khái niệm ε-tham lam và ký hiệu 𝒜(s), mà luật cho tối đa một. Có thể viết mẫu số bằng chữ trong KaTeX, ví dụ `\text{số ô trống}`, rồi bỏ "𝒜(s) là tập ô trống". Đây chỉ là tinh chỉnh, nên đối chiếu với `deck_lint.py`.

### L01-6-04: nói lý do của "vẫn học" ngay trên trang
Trang có hình, trần 30, hiện khoảng 29 âm tiết. Đề xuất đổi như sau, còn khoảng 25:
- **Bỏ dòng "Ở q, X 9 thăm dò: V(s̃₄) không dời."** (9 âm tiết). Hình đã ghi đủ ý này qua "X 9, thăm dò" và "không dời: giữ 0,75".
- **Nhãn mũi tên bị gạch:** "không về 0,5: giữ 0,75" (5 âm tiết, không tính). Số 0,5 nằm ngay cạnh "thắng ngay: 1", nên lý do bỏ (0,5 < 1) đọc được từ hình.
- **Thay "Sau X 9 vẫn học từ O 6."** bằng "Sau X 9 vẫn học, vì thăm dò để học nước đó." (12 âm tiết). Câu này là chỗ dựa trực tiếp cho dòng `s̃trước ← s̃ ▷ cả sau nước thăm dò` của L01-6-05.
- Không ghi "0,5 → 0,25" lên mũi tên "vẫn học": con số đó là đáp án hàng 3 của L01-6-11.

### L01-6-05 (khuyến nghị, không bắt buộc)
Trang còn chỗ (khoảng 21 âm tiết). Có thể thêm một dòng: "**Lưu ý:** chọn nước tham lam trước để mọi ô trống đã có V; so sánh < chặt, hòa không là thăm dò." Câu này nêu đúng hai điểm dễ cài sai của hàm mới:
- hàm phải khởi tạo V trước khi rút ngẫu nhiên;
- phép so sánh phải chặt.

### L01-6-06: cho thấy lượt chạy chưa xong việc, nối sang 6-07
- **Thêm một hàng vào bảng trên cùng**, hiện ở bấm 5: "chơi tốt nhất | 2/3 | 1/3 | 2/3 | 1", lấy từ các vạch xanh của 6-01. Số trong ô không tính âm tiết, nhãn 3 âm tiết. Đặt cạnh nhau, sinh viên tự thấy ô 9 (0,75) còn dưới 1, còn ô 4 (0,75) còn trên 1/3.
- **Đổi "Diễn giải: ô 9 ngang ô 4."** thành "Diễn giải: ô 9 ngang ô 4, còn dưới 1; cần thử thêm."
- Hai thay đổi này cũng là cầu sang L01-6-07: một lần thử chưa đủ, nên câu hỏi tiếp theo là cần bao nhiêu lần thử và với điều kiện gì.
- Nếu `deck_lint.py` báo vượt trần 40, chuyển "α = 0,5, ε = 0,2" vào tiêu đề (tiêu đề không tính âm tiết).

### L01-6-07: bỏ chữ "đích", nói rõ "lấy trung bình"
- **Hàng 1:** "O cố định | giá trị thật đứng yên | V phải đuổi theo". "Đích" là từ chưa được định nghĩa, dễ lẫn với "mục tiêu" (số hạng (3) của (5.1)).
- **Hàng 3, cột Vai trò:** "V thành trung bình các mục tiêu". Câu này trả lời việc "lấy trung bình" là trung bình của cái gì, và khớp với dòng "α < 1: bớt dao động" ở L01-5-08.
- Trang "Hội tụ:" không hình có trần 50, nên còn dư chỗ.

### L01-6-08: câu hỏi đang hỏi lại số đã cho
Sau khi đổi sang ε = 0,2, đáp án 0,05 đã ghi sẵn trên hình 6-03 ("mỗi ô 0,05") và ở 6-06 ("ô 9 (0,05)"). Câu hỏi thành câu nhắc lại. Đề xuất chuyển sang thế cờ q, nơi chính 6-04 vừa cho X 9 là nước thăm dò:
- "Ở q, ô 6 tham lam, ε = 0,2."
- "Câu hỏi: xác suất đánh ô 9: (A) 0,2, (B) 0,1, (C) 0,05?"
- "Lời giải: (B), chia đều hai ô trống: 0,2/2 = 0,1."
- "Trung bình 1/0,1 = 10 lần qua q mới thử ô 9; ở p là 20."

Phương án (C) bắt đúng lỗi chép số của p, nên câu hỏi kiểm được rằng |𝒜(s)| đổi theo thế cờ. Dòng cuối giữ được ý về chi phí của thăm dò: ε nhỏ thì thử chậm.

### L01-6-09
"bước học giảm dần thích hợp" → "bước học giảm theo số lần sửa", cho khớp L01-6-07.

### L01-6-10, 6-11
Đúng. Tôi đã kiểm lại các số: 0,625, "giữ 0,75", 0,25; câu (c) là 0,625. Chỉ cần biết rằng ván của bài tổng hợp trùng với ván vẽ ở 6-04, nên hàng "X 9 · bỏ qua, giữ 0,75" đã có sẵn trên trang ý tưởng. Phần thật sự mới của bài là cặp "đầu → s̃₄" và câu (c). Tôi không trừ điểm vì việc này (xem Câu hỏi cho tác giả).

---

## Kiểm trình tự (NT-RL-14): mạch cải tiến của bài khái niệm

| Bước | Trang | Đánh giá |
|---|---|---|
| Trang tiêu đề: từ khóa, không dòng dẫn (NT-RL-18) | 6-00 | Đạt |
| Mở bằng giới hạn cụ thể của thuật toán trước | 6-01 | Đạt, có số và hậu quả nói thẳng |
| Khái niệm: vấn đề → trực giác → ví dụ → phát biểu | 6-02, 6-03 | **Lệch nhẹ:** cả hai trang đặt "Định nghĩa." trước ví dụ và trực giác. Sửa bằng cách đảo thứ tự trên cùng trang. |
| Ý tưởng | 6-04 | Đạt. Hình có số; phép tính bằng số của cải tiến nằm ở lượt chạy tay 6-06, đủ cho vòng rút gọn. |
| Listing đủ bước, hàm con có tên, tô dòng đổi | 6-05 | Đạt |
| Chạy tay hiện dần ngay sau listing | 6-06 | Đạt (5 lượt bấm). **Chỗ chuyển thiếu lý do 6-06 → 6-07:** lượt chạy dừng ở "ngang ô 4", trang không nói vì sao cần thêm điều kiện hội tụ. |
| Điểm cài đặt | — | Không bắt buộc với cải tiến; khuyến nghị một dòng "Lưu ý:" |
| Đánh giá | 6-07 | Đạt: bốn giả thiết, vai trò, hậu quả khi thiếu |
| "Câu hỏi:" | 6-08 | Có, nhưng hỏi lại số đã cho sẵn |
| "Bài tập: …" cuối mạch; bài tổng hợp có lời giải ở mạch nội dung cuối | 6-09, 6-10, 6-11 | Đạt |

Các chỗ lệch tính vào **Mạch dẫn dắt**: 6-02 và 6-03 (phát biểu trước ví dụ), và chỗ chuyển 6-06 → 6-07.

---

## Các điểm trừ

- **Hiểu trực quan thuật toán**
  - L01-6-04: lý do của bước "vẫn học sau nước thăm dò" không có trên trang dùng nó. Sửa: câu "vì thăm dò để học nước đó".
  - L01-6-06: lượt chạy dừng ở "ngang ô 4", không cho thấy vì sao còn phải thử thêm. Sửa: thêm hàng "chơi tốt nhất" và đổi "Diễn giải".
- **Mạch dẫn dắt**
  - L01-6-02, 6-03: định nghĩa đứng trước ví dụ và trực giác. Sửa: đảo thứ tự trên trang.
  - L01-6-06 → 6-07: chuyển sang điều kiện hội tụ mà chưa nêu lý do. Sửa: như trên.
  - L01-6-08: "Câu hỏi:" hỏi lại số đã có. Sửa: chuyển sang q.
- **Trực quan hóa**
  - L01-6-02: so sánh khai thác và thăm dò là bảng chữ, không có số. Sửa: số trong ô bảng, hoặc hình hai mũi tên.
- **Cân bằng trực giác–chứng minh**
  - L01-6-07: "đích" chưa định nghĩa; vai trò "lấy trung bình" chưa nói trung bình của cái gì. Sửa: đổi chữ ở hàng 1 và hàng 3.
- **Từ lý thuyết đến thuật toán**
  - L01-6-05: dòng `s̃trước ← s̃ ▷ cả sau nước thăm dò` chỉ dựa được vào bảng 6-02, cách hai trang, chưa có câu lý do trên trang ý tưởng 6-04. Sửa: như mục 6-04.
- **Ý đồ của mạch, Liên kết ví dụ–toán:** chỉ còn tinh chỉnh (chủ ngữ ở 6-01; 𝒜(s) ở 6-03).

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Ba câu cần thầy/cô quyết:

1. **Chữ "đích" ở Tổng kết.** L01-7-03 cũng ghi "O cố định: đích đứng yên". Nếu đổi hàng 1 của L01-6-07 thành "giá trị thật đứng yên", thầy/cô có muốn sửa đồng bộ trang Tổng kết không? Trang đó ngoài phạm vi chấm của mạch này.
2. **Ván của bài tổng hợp trùng ván ở trang ý tưởng.** L01-6-04 đã cho "bỏ qua, giữ 0,75", tức một hàng lời giải của Bài tập 01.9 (b). Thầy/cô có chủ ý dùng lại ván này để sinh viên tự kiểm, hay muốn đổi ván ở 6-10?
3. **Một dòng "Lưu ý:" cài đặt ở L01-6-05** cho mạch cải tiến của bài khái niệm. Câu này đã hỏi ở vòng trước và chưa có trả lời. Tôi tiếp tục coi là không bắt buộc và không trừ điểm.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: L01-6-01 nêu giới hạn bằng số và nói thẳng "ô 9 có thể không được thử", nên mục đích và lý do kể lại được từ trang mở mạch; chỉ còn tinh chỉnh chủ ngữ. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: ý tưởng, các bước và lượt chạy tay khớp listing, kể được từ trang; còn lý do "vẫn học sau thăm dò" không có ở 6-04 và đoạn sau khi hòa ở 6-06 phải tự suy. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: đã hết tham chiếu mã thuật toán, thứ tự giới hạn → khái niệm → listing → chạy tay → hội tụ → câu hỏi → bài tập đúng; còn phát biểu đứng trước ví dụ ở 6-02, 6-03, chỗ chuyển 6-06 → 6-07 thiếu lý do và câu hỏi 6-08 hỏi lại số đã cho. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình 6-01, 6-03, 6-04 mang ý chính và nay có số; so sánh khai thác và thăm dò ở 6-02 vẫn là bảng chữ không số. |
| Liên kết ví dụ–toán | 9 | Mốc 9: mỗi số hạng của công thức ε-tham lam, dấu thăm dò và (5.1) có nghĩa và có dòng thay số từ thế cờ p, q (0,8 + 0,05; 0,5 < 0,75; 0,5 + 0,5 (1 − 0,5); giữ 0,75). |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: ε-tham lam và quy tắc bỏ cập nhật có trực giác trên ví dụ và lý do; bảng hội tụ có cột vai trò, nhưng "đích" chưa định nghĩa và "lấy trung bình" chưa nói trung bình của cái gì. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: các dòng tô gắn với 6-02, 6-03, 6-04; riêng dòng nhớ thế cờ sau nước thăm dò mới có sự việc làm chỗ dựa ở 6-04, lý do nằm ở bảng 6-02 cách hai trang. |
