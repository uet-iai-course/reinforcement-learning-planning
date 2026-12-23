# Nhận xét của Claude CLI (thay Codex): mạch 7 "Tổng kết", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01-f.html` tại `b732d86` cộng thay đổi chưa commit; 7 trang (L01-7-00, L01-7-01, L01-7-03, L01-7-02, L01-7-04, L01-7-05, L01-7-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach7-2026-12-23-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 7) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01-f.html#/7

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 7 trang của phần này, đúng thứ tự trình chiếu (L01-7-00, L01-7-01, L01-7-03, L01-7-02, L01-7-04, L01-7-05, L01-7-06), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-7-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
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
# Nhận xét mạch 7 "Tổng kết", bản sau chỉnh sửa (L01-7-00 … L01-7-06)

Bản này sửa được phần lớn các lỗi về trình tự và cách đặt tên. Những chỗ còn lại chủ yếu là vài ô hay ký hiệu chưa tự đủ nghĩa: ε, "có thể sót", hàng 3 cột "Cập nhật", và câu nối từ "V đúng" sang "chọn nước tốt".

## Kể lại như sinh viên

*Vai: sinh viên lần đầu học, đã qua mạch 1–6, chỉ đọc mặt trang của mạch này.*

### 1. Ý đồ của phần này

- **Câu hỏi của bài (L01-7-01):** X không biết O, thắng thua chỉ biết khi hết ván, vậy X học chọn nước tốt thế nào?
- **Sơ đồ (L01-7-01):** sáu khối nối thành chuỗi. Mỗi mũi tên là một giới hạn đẩy sang khối sau: "không biết O", "có thể bỏ sót", "cờ lớn: bảng quá lớn".
- **Đi từ đâu tới đâu:** từ câu hỏi, sang câu trả lời kèm bốn điều kiện (L01-7-03), sang bảng so sánh ba cách chọn nước giải thích vì sao hai cách đầu chưa đủ (L01-7-02), rồi tới câu hỏi tự kiểm tra (L01-7-04).

### 2. Các phương pháp

**a) Phân tích một bước** (hàng 1, L01-7-02)
- *Ý tưởng:* biết luật và cách chơi của O thì lấy kỳ vọng theo nước đáp của O cho mỗi nước, rồi chọn nước tốt nhất.
- *Các bước:* với mỗi nước của X, xét các nước O có thể đáp, lấy trung bình, chọn nước có số lớn nhất.
- *Chỗ không rút ra được từ trang chiếu:*
  - Kỳ vọng của **đại lượng nào** (thưởng cộng giá trị thế cờ sau): không rút ra được (L01-7-02). Ô chỉ ghi "kỳ vọng theo O".
  - "Tốt nhất một bước" đúng **trong điều kiện nào** (mô hình O đúng): không rút ra được (L01-7-02).
  - Tên "phân tích một bước" không có trên sơ đồ. Tôi phải tự ghép hàng 1 với khối 4 "Chính sách, giá trị, mô hình" (L01-7-01 ↔ L01-7-02).
- *Vì sao chưa đủ:* nó cần biết O, mà câu hỏi nói không biết O. Mũi tên "không biết O" ở L01-7-01 nói đúng điều này.

**b) Học giá trị, tham lam** (khối 5; hàng 2)
- *Ý tưởng:* giữ một bảng V. Sau mỗi nước, dời V của thế cờ trước về V của thế cờ sau.
- *Các bước:*
  - chọn nước có V lớn nhất;
  - tới thế cờ mới thì kéo V cũ về phía V mới;
  - qua nhiều ván, thắng thua lùi dần, mỗi ván một nước (caption khối 5, L01-7-03).
- *Vì sao giải được:* chỉ dùng các ván đã chơi nên không cần O. Kết quả cuối ván truyền ngược về các nước đầu.
- *Khác cách trước:* dùng thế cờ thật sự tới, thay cho kỳ vọng theo O.
- *Chỗ không rút ra được từ trang chiếu:* giới hạn "có thể sót" (L01-7-02) và "có thể bỏ sót" (L01-7-01) không nói **sót cái gì**. Tôi đoán là "sót nước tốt chưa thử" nhờ nhớ ô 9 ở mạch 6.

**c) Học giá trị, ε-tham lam** (khối 6; hàng 3)
- *Ý tưởng:* thường chọn nước có V lớn nhất, đôi khi thử nước khác, để nước nào cũng được thử.
- *Các bước:* như (b), nhưng "bỏ sau thăm dò".
- *Vì sao giải được:* thử mọi nước nên không sót nước tốt. Bỏ cập nhật quanh nước thăm dò để đích vẫn là nước tham lam.
- *Chỗ không rút ra được từ trang chiếu:*
  - **ε đo gì** (xác suất chọn đều mọi nước): không rút ra được (L01-7-01, L01-7-02, L01-7-03). Trang chỉ có "ε>0: thử mọi nước". Câu 4 ở L01-7-04 cho đoán được ε=0 là tham lam.
  - Ô "Cập nhật" của hàng 3 chỉ ghi "bỏ sau thăm dò". Nó **còn dời V về V sau không** thì phải suy (L01-7-02).
  - Bỏ cập nhật của thế cờ nào: phải nhớ L01-6-04.
- *Bảo đảm:* V tới xác suất thắng tối ưu khi đủ bốn giả thiết, mỗi giả thiết có vai trò (L01-7-03).
- *Câu nối còn thiếu:* từ "V tối ưu" sang "nước có V lớn nhất là nước tốt nhất", tức là trả lời đúng vế "học chọn nước tốt". Câu này phải tự suy (L01-7-03).
- *Giới hạn:* bảng quá lớn khi cờ lớn, dẫn tới mạng nơ-ron. Bài nào xử lý thì không rút ra được (L01-7-01). L01-7-06 lại hướng sang "Bài 02: mọi môi trường".

### 3. Ký hiệu và quy tắc trên trang

Mạch không có công thức hiển thị.

| Ký hiệu / quy tắc | Đọc được từ trang | Không rút ra được từ trang chiếu |
|---|---|---|
| V | "giá trị: xác suất thắng" (L01-7-01), "bảng V" (L01-7-04) | — |
| "dời V về V sau" | V cũ của thế cờ trước được kéo về V của thế cờ sau | Mức dời (bước học) chỉ hiện ở L01-7-03 dưới dạng điều kiện. Chấp nhận được ở Tổng kết. |
| "kỳ vọng theo O" | trung bình theo nước đáp của O | kỳ vọng của đại lượng nào (L01-7-02) |
| ε | ε>0 thì thử mọi nước; ε=0 thì quay về tham lam (suy từ L01-7-04) | ε là xác suất thử đều (L01-7-01, L01-7-03) |
| "bỏ sau thăm dò" | bỏ một cập nhật liên quan nước thăm dò | bỏ cập nhật nào; hàng 3 có còn dời V không (L01-7-02) |

**Cần sửa trước hết:**
- nghĩa của ε;
- tân ngữ của "sót";
- ô "Cập nhật" của hàng 3;
- điều kiện của "tốt nhất một bước";
- câu nối từ "V tối ưu" sang "nước tham lam tốt nhất".

---

## Đối chiếu với nhận xét trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| Bỏ dòng dẫn ở L01-7-00 (NT-RL-18) | Đã làm | Tốt. Dòng từ khóa là các khái niệm của cả bài, chấp nhận được với Tổng kết. |
| Đổi thứ tự thành 7-01 → 7-03 → 7-02 | Đã làm | Tốt. Câu trả lời đứng ngay sau câu hỏi; "giả thiết trên" ở bảng thành tham chiếu lùi. |
| Tô màu ba cụm của câu hỏi ở L01-7-01 | Đã làm | Khá. Cam ("không biết O") và lục ("học chọn nước tốt") trỏ tới khối trả lời. Lam lại trỏ về khối 1 "Bài toán", tức chỗ nêu vấn đề, không phải chỗ giải. Nghĩa của màu chưa nhất quán. |
| Nhãn vai trò "thuật toán chính", "cải tiến" trên khối 5, 6 | Chưa làm | Chú giải vẫn chỉ có "viền đậm: chuỗi chính". |
| Thống nhất nhãn mũi tên với cột "Giới hạn" | Làm phần lớn | "bảng quá lớn" đã khớp. "có thể bỏ sót" (sơ đồ) và "có thể sót" (bảng) gần khớp nhưng cả hai **mất tân ngữ**. Đề xuất trước là "bỏ sót nước chưa thử". |
| Một phương pháp, ba tên | Đã giải quyết | Bảng dùng "học giá trị, tham lam" và "học giá trị, ε-tham lam", khớp khối 5 và tiêu đề mạch 5. |
| Ghi số bài lên hộp "mạng nơ-ron" | Chưa làm | Cần tác giả cho biết số bài (xem mục Câu hỏi cho tác giả). |
| Câu nối "V đúng thì nước V lớn nhất tốt nhất" ở L01-7-03 | Chưa làm | Vẫn là chỗ hụt chính của tiêu chí "Trả lời câu hỏi trung tâm". |
| Hình "lùi dần" ở L01-7-03 | Chưa làm | Chấp nhận: trang đã ở trần, và caption khối 5 "lùi mỗi ván một nước" đã mang ý này. |
| Mỗi giả thiết nêu vai trò | Đã làm | Tốt: "đích đứng yên", "thử mọi nước", "lấy trung bình", "mục tiêu tham lam". Riêng ε vẫn chưa có nghĩa. |
| Bỏ "tính (4.1)" ở bảng | Đã làm | Tốt: "kỳ vọng theo O" có nghĩa ngay trên trang. |
| "tốt nhất nếu O đúng"; nhãn mô hình/phi mô hình; hàng 3 "như ⑤" | Chưa làm | Hàng 3 cột "Cập nhật" vẫn chỉ ghi phần khác. |
| Huy hiệu ④⑤⑥ và mũi tên giới hạn trong bảng | Chưa làm | Hàng 1 vẫn khó ghép với khối 4. |
| Thay câu 2 ở L01-7-04 bằng câu mô hình/phi mô hình | Đã làm | Tốt: "Biết cách chơi của O: dùng hàng nào…" kiểm đúng giả thiết gốc của bài. |
| Rút câu 1 ở L01-7-04 | Đã làm | Tốt. |
| Nhãn loại câu (khái niệm/vận dụng) | Chưa làm | Không bắt buộc. |
| Giải nghĩa "ghi chú", "(trên lớp)" ở L01-7-05 | Đã làm | Tốt. |

---

## Kiểm trình tự (NT-RL-14, TB32, NT-RL-18)

"Tổng kết" không phải mạch thuật toán, nên không đòi "Câu hỏi:" hay trang "Bài tập: …".

| Thành phần TB32 | Trang | Nhận xét |
|---|---|---|
| Sơ đồ neo: bài toán → thuật toán chính → cải tiến | L01-7-01 | Có. Chuỗi 1 → 5 → 6 viền đậm, nhưng vai trò "thuật toán chính"/"cải tiến" không ghi. |
| Kết luận định tính kèm điều kiện | L01-7-03 | Có, đặt ngay sau câu hỏi. |
| Bảng phương pháp đủ bốn cột | L01-7-02 | Đủ cột. Ba ô chưa tự đủ nghĩa (xem L01-7-02 bên dưới). |
| Câu hỏi tự kiểm tra | L01-7-04 | Có cả câu khái niệm và câu vận dụng. |
| Định tính, không dùng số của ví dụ | L01-7-02 … 04 | Đạt. |
| Trang tiêu đề không có dòng dẫn | L01-7-00 | Đạt. |

**Điểm trừ "Mạch dẫn dắt"** (nhẹ hơn bản trước):
1. **Khối 4 và hàng 1 mang hai tên khác nhau (L01-7-01, L01-7-02).** Hàng "phân tích một bước" không có chỗ tương ứng trên sơ đồ.
2. **Hai lời hẹn về sau không nối nhau (L01-7-01, L01-7-06).** Sơ đồ trỏ "bảng quá lớn → mạng nơ-ron", còn trang cuối hẹn "Bài 02: mọi môi trường". Sinh viên dễ hiểu là Bài 02 giải chuyện bảng quá lớn.
3. **Màu lam ở L01-7-01 không theo cùng quy ước** với cam và lục (đã nêu ở bảng đối chiếu).

---

## Đề xuất theo trang

Deck ở trần 72 trang, nên mọi đề xuất dưới đây **không thêm trang**, chỉ đổi chữ lấy chữ hoặc thêm phần đồ họa không tính âm tiết.

### L01-7-01: sơ đồ của bài
- **Làm màu nhất quán: mỗi màu trỏ tới chỗ giải vế đó của câu hỏi.**
  - lam: tô caption "lùi mỗi ván một nước" dưới khối 5;
  - cam: khối 5, như hiện nay;
  - lục: caption dưới khối 6.

  Màu viền khối 1 giữ nguyên. Khi đó hình đọc thành câu trả lời: vế lam và vế cam được khối 5 giải, vế lục được khối 6 giải.
- **Cho ε một nghĩa.** Đổi caption khối 6 "thử mọi nước" thành "ε: xác suất thử đều" (5 âm tiết, nhãn ≤ 5 âm tiết không tính).
- **Ghi vai trò.** Thêm dòng nhỏ trong khối 5 "thuật toán chính", trong khối 6 "cải tiến" (mỗi nhãn ≤ 5 âm tiết). Thêm số "④" vào đầu caption khối 4 để ghép với hàng 1 của bảng.
- **Thêm tân ngữ cho mũi tên.** "có thể bỏ sót" thành "sót nước tốt".

### L01-7-03: vấn đề trung tâm
Trang đang khoảng 60/60 âm tiết, có 4 ký hiệu nội dòng và 4 mục danh sách. Đề xuất sau giữ nguyên các trần đó (ước khoảng 59 âm tiết, vẫn 4 ký hiệu), và thêm được câu nối:

- Kết luận: X chọn nước V lớn nhất, **đôi khi thử nước khác** (tô lục).
- **Thắng thua lùi qua V** (tô lam), **không cần O** (tô cam).
- Bảo đảm: V tới tối ưu, **nước tham lam tốt nhất**, nếu:
  - O cố định: đích đứng yên
  - ε>0: thử mọi nước
  - bước học giảm thích hợp: lấy trung bình
  - bỏ sau thăm dò: đích tham lam

Lý do từng chỗ đổi:
- "Thắng thua" dùng đúng chữ của câu hỏi, và ngắn hơn "Kết quả cuối ván".
- Bỏ "xác suất thắng" ở dòng Bảo đảm vì L01-7-01 đã ghi "giá trị: xác suất thắng". Phần âm tiết dôi ra dành cho câu nối "nước tham lam tốt nhất" (thuật ngữ đã định nghĩa ở L01-4-09).
- "đích tham lam" khớp chữ ở bảng L01-6-07 và với "đích đứng yên" ngay trên.
- Ba màu nối thẳng ba vế của câu hỏi ở L01-7-01.

### L01-7-02: so sánh các cách chọn nước
Đổi ô để mỗi ô tự đủ nghĩa; tổng âm tiết tăng khoảng +1:

| | Phương pháp | Cập nhật | Dữ liệu | Bảo đảm | Giới hạn |
|---|---|---|---|---|---|
| ④ | phân tích một bước | kỳ vọng theo O | luật, O | **tốt nhất nếu O đúng** | cần biết O |
| ⑤ | học giá trị, tham lam | dời V về V sau | **các ván** (gộp hai hàng) | không | **sót nước tốt** |
| ⑥ | học giá trị, ε-tham lam | **như trên, bỏ sau thăm dò** | ↑ | hội tụ, giả thiết trên | bảng quá lớn |

- **"tốt nhất nếu O đúng":** gắn Bảo đảm với Giới hạn của cùng hàng, và nhắc lại bài học mô hình sai ở L01-4-10.
- **Gộp ô "các ván":** ô gộp hai hàng cho thấy bằng hình rằng hai phương pháp dùng cùng dữ liệu. Nó cũng bù âm tiết cho "như trên".
- **Huy hiệu ④⑤⑥:** cùng màu với khối trên sơ đồ. Số không tính âm tiết.
- **Mũi tên giới hạn:** thêm mũi tên mảnh, cùng màu cam, từ ô Giới hạn của mỗi hàng xuống ô Phương pháp của hàng dưới. Ô cuối trỏ ra ngoài bảng, tới hộp "mạng nơ-ron". Cột Giới hạn khi đó được vẽ thành chuỗi, giống sơ đồ L01-7-01. Phần dưới bảng đang trống nên đủ chỗ.

### L01-7-04: câu hỏi tự kiểm tra
- **Đánh số 1–4** cho bốn câu (không phải "Bước"). Hiện chỉ câu đầu có nhãn "Câu hỏi:", ba câu sau trông như lời dẫn.
- Bộ câu đã cân: câu 1 phân biệt V với lợi tức; câu 2 phân biệt mô hình với phi mô hình; câu 3 vận dụng khi O đổi, kiểm giả thiết "O cố định"; câu 4 kiểm giả thiết ε>0.
- Trang còn khoảng 3 âm tiết, nên không mở rộng câu 2.

### L01-7-05, L01-7-06
- L01-7-05 đạt.
- L01-7-06: nếu bài xử lý "bảng quá lớn" không phải Bài 02, nên ghi số bài lên hộp "mạng nơ-ron" ở L01-7-01. Như vậy hai lời hẹn không lẫn nhau.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật. Hai câu sau để làm rõ:
1. Giới hạn "bảng quá lớn → mạng nơ-ron" được giải ở bài số mấy? Cần biết để ghi lên hộp nét đứt ở L01-7-01 và tách nó khỏi lời hẹn "Bài 02" ở L01-7-06.
2. Trang L01-7-03 có hình thì áp trần 60 (trang "Tổng kết …") hay trần 30 (trang có hình)? Câu trả lời quyết định có nên thay dòng "Thắng thua lùi qua V" bằng một dải hình nhỏ hay không.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại được từ L01-7-01 và L01-7-03, nhưng phần Kể lại còn hụt nghĩa của ε, tân ngữ của "sót" và ô "Cập nhật" hàng 3 (L01-7-01, L01-7-02). |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: kết luận định tính, đủ bốn điều kiện có vai trò, đứng ngay sau câu hỏi, nhưng thiếu câu nối "V tối ưu nên nước tham lam tốt nhất" để trả lời vế "chọn nước tốt" (L01-7-03). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: thứ tự đã đúng và câu hỏi nối ngay câu trả lời; còn hàng "phân tích một bước" không ghép được với khối 4, hai lời hẹn về sau không nối nhau, và màu lam không cùng quy ước (L01-7-01, L01-7-02, L01-7-06). |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: đủ cột và ba hàng, giới hạn nối thành chuỗi, nhưng "có thể sót" thiếu tân ngữ, "tốt nhất một bước" thiếu điều kiện, và hàng 3 cột "Cập nhật" chỉ ghi phần khác (L01-7-02). |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: V, "dời V về V sau", "kỳ vọng theo O" đều có nghĩa trên trang; chỉ còn ε chưa được nói là xác suất thử đều (L01-7-01, L01-7-03). |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: kết quả chính (bảo đảm hội tụ) có trực giác "lùi mỗi ván một nước" và vai trò của từng giả thiết làm ý tưởng chứng minh; góp ý còn lại chỉ là chữ ("đích tham lam"). |
| Câu hỏi tự kiểm tra | 9 | Mốc 9: có câu khái niệm (V và lợi tức; mô hình và phi mô hình) và câu vận dụng (O đổi cách chơi; ε=0), mỗi câu kiểm một giả thiết hay một phân biệt; chỉ còn tinh chỉnh đánh số (L01-7-04). |
