# Nhận xét của Codex: storyboard mạch 7 "Tổng kết", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 12 trang (L01-7-00, L01-6-13, L01-7-01, L01-2-04, L01-1-07, L01-7-02, L01-7-03, L01-6-10, L01-7-05, L01-7-04, L01-7-06, L01-7-07).
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 7 "Tổng kết", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn.

Bài 01 là bài mở đầu học phần "Học tăng cường và lập kế hoạch". Theo GC-RL-22, bài chỉ làm rõ bối cảnh: tác tử, môi trường và tín hiệu học; phần thưởng và lợi tức; chính sách (tất định là trường hợp con của ngẫu nhiên), hàm giá trị và mô hình; các ứng dụng; giả thuyết phần thưởng và các hệ quả của nó, từ đó dẫn tới các phần của học phần. Bài không có thuật toán, không có sai phân thời gian, không có ε-tham lam; thiếu những thứ đó không phải điểm trừ.

Vì bài không có thuật toán, chấm hai tiêu chí theo nghĩa khái niệm:
- "hiểu trực quan thuật toán" là hiểu trực quan khái niệm. Từ mặt trang, kể lại được với mỗi khái niệm: định nghĩa, một ví dụ, một phi ví dụ và vì sao nó không phải.
- "từ lý thuyết đến thuật toán" là từ khái niệm đến bài toán con. Mỗi khái niệm hay hệ quả dẫn tới câu hỏi nào mà một phần sau của học phần giải.

Mỗi khái niệm được trình bày theo khung GC-RL-23 và NT-RL-19: định nghĩa, ví dụ, phi ví dụ, tính chất hoặc liên hệ thực tế, phân loại. Mỗi mạch nội dung có một "Câu hỏi:". Bìa không có dòng luận điểm (NT-RL-8 sửa 2026-12-26); thiếu dòng đó không phải điểm trừ.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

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
- Trang tiêu đề mạch (NT-RL-18, 2026-12-23): chỉ số và tên mạch cùng dòng từ khóa (≤ 5 cụm, là kiến thức nắm được sau mạch); không có dòng dẫn. Không trừ điểm vì trang này thiếu câu dẫn: ý cốt lõi của mạch nằm ở ghi chú diễn giả, mà ghi chú diễn giả không được gửi chấm.
- Quyết định đã chốt của điều phối viên (thay tác giả, NT-RL-17), có hiệu lực như luật; không hỏi lại, không trừ điểm vì chúng:
  - Bài 01–03 là bài khái niệm. Mạch khái niệm (vd. phân tích một bước của Bài 01) không phải thuật toán chính, nên không đòi đủ vòng thuật toán. Bảng ở mạch Tổng kết vẫn được xếp nó thành một hàng phương pháp.
  - Một cặp khái niệm đối lập (có/phi mô hình) và "vòng tương tác" (tác tử, môi trường, các tín hiệu) mỗi thứ tính là một phần tử mới.
  - Ví dụ phụ để minh họa một khái niệm mà ví dụ chung không thể hiện được (vd. robot dãy bốn ô ở Bài 01 cho trạng thái khác quan sát) được phép như một hình kết quả, không tính tay.
  - Trang đánh giá của bài khái niệm được gộp điểm dừng, chệch–phương sai, chi phí vào một trang "Hội tụ: …". Trang "Hội tụ: …" hay "Ý tưởng chứng minh: …" có hình thì trần 40, không hình thì trần 50.
  - Tên trò chơi giữ đúng như ghi chú (Tic-tac-toe, backgammon là tên riêng).
  - Một mệnh đề có nhiều câu (a), (b) tính là một phần tử mới.
  - Bài khái niệm không có thuật toán (vd. Bài 02): ở mạch mở đầu, "Hiểu trực quan thuật toán" chấm theo cách đặc tả bài toán. Bảng tổng kết giữ ba cột `Kết quả | Giả thiết không được bỏ | Công thức` (CLAUDE.md của học phần). Giới hạn của bài nêu ở trang trả lời câu hỏi trung tâm, không bắt buộc thành cột riêng.
  - Trang có tiêu đề "So sánh …", "Tổng kết: …", "Bảng …" vẫn được trần 60 khi có hình; nhãn hình dài hơn 5 âm tiết vẫn tính vào số đếm.
  - Mặt trang được nêu một giới hạn cụ thể của công cụ vừa học (vd. "chính sách tổng quát: chưa tính tay được"). Không được nêu tên hay số hiệu bài sau.
  - Ví dụ phản chứng dựng trên chính ví dụ chung (vd. cửa sổ quan sát trên đèn báo) là một lần dùng lại ví dụ chung (TB25).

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
# Báo cáo góp ý storyboard Bài 01 — Mạch 7. Tổng kết

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng nội dung “Mặt trang” và mô tả hình dự kiến của sáu trang `L01-7-00` đến `L01-7-05`.*

### 1.1. Ý đồ của phần này

Em cần ghép các khái niệm đã học thành một bức tranh chung để biết bài toán Học tăng cường gồm những thành phần nào và tác tử cần đạt điều gì. Phần này đi từ vòng tương tác giữa tác tử và môi trường đến mục tiêu làm lớn nhất lợi tức kỳ vọng, sau đó tập hợp các kết quả cùng điều kiện áp dụng và kiểm tra lại bằng các tình huống chơi cờ. Bài hiện xét lượt hữu hạn, còn trường hợp lượt không giới hạn độ dài là vấn đề tiếp theo.

Vì sao phải chuyển từ phần thưởng từng bước sang lợi tức kỳ vọng để lựa chọn hành động thì **không rút ra được từ trang chiếu** `L01-7-00`–`L01-7-01`.

### 1.2. Các khái niệm và cách chúng phối hợp

Mạch không có thuật toán. Em kể lại cách các thành phần phối hợp với nhau như sau.

- **Tác tử** nhận quan sát và chọn hành động theo chính sách. Trong câu hỏi chơi cờ, X có vẻ là tác tử.
- **Môi trường** nhận hành động rồi trả phần thưởng và quan sát mới. Trạng thái nằm bên trong môi trường, còn quan sát được gửi về tác tử.
- **Tín hiệu học** có liên quan đến phần thưởng mà môi trường gửi về. Vì sao phần thưởng là tín hiệu đánh giá và khác nhãn chỉ dẫn hành động đúng thì **không rút ra được từ trang chiếu** `L01-7-01`.
- **Phần thưởng** là kết quả tác tử nhận sau hành động. **Lợi tức** gồm phần thưởng tiếp theo và phần lợi tức còn lại. Khi lượt kết thúc thì không còn lợi tức.
- **Chính sách** quyết định cách chọn hành động. Chính sách tất định là trường hợp con, khi mỗi hàng của bảng có một ô bằng một. Hàng và ô tương ứng với những đối tượng nào thì **không rút ra được từ trang chiếu** `L01-7-02` nếu chưa nhớ bảng chính sách trước đó.
- **Hàm giá trị** cho biết lợi tức kỳ vọng khi đang ở một trạng thái và làm theo một chính sách. Nếu đổi chính sách hoặc luật môi trường, giá trị có thể thay đổi.
- **Mô hình** là thành phần tùy chọn giúp lập kế hoạch. Nó phải dự báo những gì, dùng thông tin nào và khác hàm giá trị ở đâu thì **không rút ra được từ trang chiếu** `L01-7-01`–`L01-7-02`.
- **Giả thuyết phần thưởng** cho phép lấy việc làm lớn nhất lợi tức kỳ vọng làm mục tiêu khi phần thưởng biểu diễn đúng mục tiêu. Cách kiểm tra thế nào là biểu diễn đúng thì **không rút ra được từ trang chiếu** `L01-7-01`–`L01-7-03`.

Em nhận ra một phi ví dụ đáng chú ý ở `L01-7-03`. Lấy phần thưởng vừa nhận làm giá trị của trạng thái kết thúc là sai, vì từ trạng thái đó không còn phần thưởng nào về sau.

Với các khái niệm còn lại, em chưa tự dựng lại được đầy đủ một ví dụ và một phi ví dụ kèm lý do chỉ từ sáu trang tổng kết. Đặc biệt, em chưa phân biệt chắc chắn chính sách, hàm giá trị và mô hình khi cùng nhìn vào một thế cờ.

### 1.3. Các công thức chính

Tất cả năm hàng dưới đây đều nằm trên `L01-7-02`.

**Hệ thức truy hồi**

\[
G_t=R_{t+1}+G_{t+1},\qquad G_T=0.
\]

Em hiểu \(G_t\) là lợi tức từ thời điểm đang xét, \(R_{t+1}\) là phần thưởng nhận tiếp theo, \(G_{t+1}\) là lợi tức còn lại sau đó. Khi đã kết thúc lượt tại \(T\), không còn gì để cộng. Vì vậy có thể bắt đầu từ cuối lượt rồi lần lượt cộng ngược các phần thưởng.

**Chính sách tất định**

\[
\pi(a\mid s)=1\quad\text{khi }a=\pi(s).
\]

Em đoán \(s\) là trạng thái, \(a\) là hành động, vế trái là xác suất chọn hành động ấy, còn \(\pi(s)\) là hành động được chọn chắc chắn. Hai cách viết của \(\pi\) khác nhau về kiểu đầu ra và vì sao các hành động khác phải có xác suất bằng không thì **không rút ra được từ trang chiếu** `L01-7-02` một cách độc lập.

**Hàm giá trị**

\[
v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s].
\]

Em hiểu đây là lợi tức trung bình có thể nhận được từ trạng thái \(s\) khi tiếp tục theo chính sách \(\pi\). Kết quả dùng để đánh giá trạng thái dưới chính sách đó. Cách xác định trọng số của từng diễn biến từ chính sách và luật môi trường thì **không rút ra được từ trang chiếu** `L01-7-02`.

**Mô hình và việc tính trước kỳ vọng**

Ô công thức chỉ ghi “luật và \(\sigma\)”. Đại lượng \(\sigma\) chỉ điều gì, kết hợp với luật thế nào để tính kỳ vọng và vì sao mô hình sai có thể khiến X chọn sai nước đều **không rút ra được từ trang chiếu** `L01-7-02`.

**Mục tiêu**

\[
\mathbb E_\pi[G_0].
\]

Em hiểu \(G_0\) là lợi tức tính từ đầu lượt. Lấy kỳ vọng dưới một chính sách rồi so sánh các chính sách để chọn chính sách có kết quả lớn nhất, với điều kiện phần thưởng biểu diễn đúng mục tiêu.

Riêng ở `L01-7-03`, ý nghĩa và thứ tự các thành phần trong hai bộ \((1,0,0)\), \((1,0,-1)\), đặc điểm của thế cờ \(p'\) và mục tiêu đang được giữ cố định đều **không rút ra được từ trang chiếu**. Vì thế em chưa thể kết luận việc đổi thưởng có sai hay không.

---

## 2. Nhận xét chung sau khi đối chiếu nguồn

Mạch có cấu trúc phù hợp với vai trò tổng kết. Sáu trang đi từ sơ đồ chung, kết luận có điều kiện, bảng kết quả đến tự kiểm tra, bài tập và tài liệu. Thời lượng 10 phút hợp lý.

**Điểm cần cải thiện nhất là khả năng dùng kiến thức sau khi nhận ra tên và công thức.** Sinh viên có thể nhớ chính sách, giá trị và mô hình cùng xuất hiện trong tác tử, nhưng vẫn chưa chắc thành phần nào trả lời câu hỏi nào.

Đối chiếu `storyboard-chung.md` mục 1.4, 1.6 và `ghi-chu.md` mục 4, 6, tôi thấy nguồn đã có đủ những phân biệt cần thiết. Có thể đưa chúng trở lại bằng nhãn hình, cách tổ chức bảng và câu hỏi ngắn.

Không cần thêm trang. Deck đã đủ 72 trang. Cũng không cần lặp lại toàn bộ tám cụm định nghĩa, ví dụ, phi ví dụ của các mạch trước.

## 3. Góp ý theo trang

### 3.1. `L01-7-00` — Tổng kết

**Tiêu chí: Ý đồ của mạch.**

Bốn cụm khóa hiện tại xác định đúng nội dung. Tuy nhiên, cụm “các thành phần của bài toán Học tăng cường” còn rộng, trong khi lý do phải quan tâm đến lợi tức thay vì chỉ nhìn phần thưởng trước mắt chưa nổi bật.

Có thể đổi thành bốn cụm khóa sau.

- Vòng tương tác và tín hiệu học
- Phần thưởng từng bước và lợi tức cả lượt
- Chính sách, hàm giá trị và mô hình
- Điều kiện để lợi tức kỳ vọng biểu diễn mục tiêu

Giữ nguyên kiểu trang tiêu đề mạch, không thêm câu dẫn. Lý do cần nối các khái niệm nên được thể hiện trên `L01-7-01`.

### 3.2. `L01-7-01` — Tổng kết: vấn đề trung tâm

**Tiêu chí: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Cân bằng trực giác–chứng minh.**

Đây là trang quan trọng nhất của mạch. Bản hiện tại đã trả lời đúng phần lớn câu hỏi ở `L01-1-07`, đặc biệt là việc tác tử nhận **quan sát**, điều kiện của mục tiêu và phạm vi lượt hữu hạn.

Ba ý cần làm rõ hơn:

- Phần thưởng đánh giá hành động đã chọn. Hai hành động có thể cho cùng phần thưởng trước mắt nhưng dẫn tới kết quả khác nhau.
- Hàm giá trị xuất hiện trong hình nhưng chưa có vai trò rõ ràng trong lời kết luận.
- “Biểu diễn đúng mục tiêu” cần một dấu hiệu có thể kiểm tra được. Theo `ghi-chu.md` mục 6.1, lợi tức kỳ vọng phải xếp các chính sách đúng theo thứ tự mà mục tiêu mong muốn.

**Đề xuất hình**

Giữ sơ đồ `vong-tuong-tac-deck.svg`, vị trí trạng thái trong môi trường và quan sát trên mũi tên về tác tử. Bổ sung các chú thích ngắn ngay trong hình.

- Ô chính sách ghi “chọn hành động”.
- Ô hàm giá trị ghi “lợi tức kỳ vọng”.
- Ô mô hình ghi “dự báo bước tới”, dùng viền đứt và chú thích “tùy chọn”.
- Mũi tên phần thưởng ghi “đánh giá hành động”.
- Dưới dòng thời gian, dùng ngoặc ôm các phần thưởng còn lại để chỉ lợi tức.
- Từ cùng một tình huống ban đầu, minh họa hai nhánh có cùng phần thưởng đầu nhưng một nhánh thắng, một nhánh thua. Dùng lại hai ván ở `L01-3-04`, chỉ ghi kết quả định tính.

Hình nên hiện rõ từng vùng theo bốn ý bên phải. Khi hiện hết, sinh viên nhìn thấy toàn bộ vòng tương tác.

**Mặt trang đề xuất**

Giữ ba mục đầu và mục cuối dưới đây trong danh sách bốn mục, đặt câu mở trên danh sách.

> Hai ván cùng thưởng đầu vẫn có thể khác kết quả.
>
> - Tác tử nhận quan sát, chọn hành động theo chính sách.
> - Môi trường trả phần thưởng và quan sát mới.
> - Nếu lợi tức kỳ vọng xếp chính sách đúng theo mục tiêu, hãy tối đa hóa nó.
> - Chỉ xét lượt có độ dài bị chặn.

Phần chữ khoảng 56 âm tiết. Các nhãn hình đề xuất đều ngắn. Vai trò lập kế hoạch cần được thể hiện bằng mũi tên từ ô mô hình tới thao tác chọn hành động, ghi “lập kế hoạch”.

Cách trình bày này cho sinh viên một lý do cụ thể để đọc tiếp bảng công thức.

### 3.3. `L01-7-02` — Tổng kết: bảng kết quả

**Tiêu chí: Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh.**

Đây là trang cần ưu tiên sửa nhất.

#### Hàng hệ thức truy hồi

Điều kiện “lượt hữu hạn” chưa nhắc lại quy ước cộng các phần thưởng với trọng số bằng nhau trong bài này.

**Sửa:** ghi “lượt hữu hạn, không chiết khấu”. Đặt \(G_T=0\) cùng một khối công thức với hệ thức truy hồi. Dùng màu nhất quán với ngoặc chỉ lợi tức trên `L01-7-01`.

Điều sinh viên cần nhìn ra là tách phần thưởng đầu khỏi tổng phần thưởng còn lại. Đây cũng là trực giác chứng minh hệ thức.

#### Hàng chính sách tất định

“Mỗi hàng một ô bằng 1” mô tả hình thức một bảng đã học. Sinh viên chưa nhớ trục hàng và cột sẽ khó giải thích được ý nghĩa toán học.

**Sửa:** giữ kết quả “tất định là trường hợp con”, đổi điều kiện thành “mỗi trạng thái chọn chắc chắn một hành động”.

Có thể dùng dấu nhấn dưới \(a\) và \(s\) với hai chú thích ngắn “hành động”, “trạng thái”. Như vậy sinh viên hiểu một chính sách tất định vẫn là một phân phối xác suất hợp lệ.

#### Hàng giá trị

Điều kiện cố định chính sách và luật là đúng. Điểm còn thiếu là sự khác nhau giữa lợi tức của một lượt cụ thể và giá trị trước khi biết diễn biến của lượt đó.

**Sửa:** ở công thức giá trị, dùng cùng màu cho \(G_t\) và đoạn thời gian còn lại trên `L01-7-01`. Đặt chú thích “các diễn biến từ \(s\)” dưới phần điều kiện và “trung bình theo xác suất” dưới dấu kỳ vọng.

Sinh viên có thể tự giải thích rằng một thế cờ có nhiều diễn biến tương lai, mỗi diễn biến có một lợi tức và xác suất riêng.

#### Hàng mô hình

Đây là hàng yếu nhất. “Tính đúng kỳ vọng | mô hình đúng luật | luật và \(\sigma\)” chưa thể hiện rõ vì sao biết luật chơi vẫn có thể dự báo sai.

Trong `ghi-chu.md` mục 4.3, cùng luật Tic-tac-toe nhưng giả thiết sai về cách O trả lời đã làm X đánh giá sai các nước đi. Đây là trực giác rất đáng giữ lại.

**Sửa:** đổi ba ô thành:

- Kết quả — “Tính trước kỳ vọng”.
- Giả thiết — “Mô hình đúng”.
- Công thức hoặc định nghĩa — “Luật và cách chơi \(\sigma\) của O”.

Trên `L01-7-01`, ô mô hình nên cho thấy đầu vào là trạng thái và hành động, đầu ra là dự báo trạng thái và phần thưởng kế tiếp.

Như vậy hai trang cùng giải thích được vì sao mô hình giúp lập kế hoạch và vì sao mô hình sai có thể dẫn đến hành động sai.

#### Hàng mục tiêu

“Mục tiêu là kỳ vọng” dễ bị đọc thành một quy ước luôn đúng. Cột giả thiết hiện có tên giả thuyết, nhưng thiếu cách nhận biết giả thuyết áp dụng được.

**Sửa:** dùng kết quả “Xếp chính sách”, điều kiện “Thưởng biểu diễn đúng mục tiêu”, giữ biểu thức kỳ vọng. Điều kiện cụ thể về thứ tự chính sách đã được thể hiện ở `L01-7-01`.

#### Bố cục và mật độ

Bảng hiện có sáu cụm công thức nội dòng nếu đếm riêng từng cặp dấu `$…$`, vượt trần bốn. Đây là vấn đề cần xử lý khi dựng trang.

Giữ đúng ba cột theo quyết định dành cho bài khái niệm. Đưa hệ thức truy hồi và điều kiện cuối vào một khối hiển thị, công thức giá trị vào khối hiển thị thứ hai. Những biểu thức còn lại để nội dòng.

Nên hiện lần lượt năm hàng, giữ nguyên hàng đã hiện. Dùng thứ tự màu của phần thưởng, lợi tức, chính sách và giá trị như storyboard chung. Các chú thích phải được cân đối lại với phần chữ trong bảng để giữ trần 60 âm tiết.

### 3.4. `L01-7-03` — Tổng kết: câu hỏi tự kiểm tra

**Tiêu chí: Câu hỏi tự kiểm tra; Liên kết ví dụ–toán.**

Ba câu hiện tại chọn đúng ba nhầm lẫn quan trọng. Tuy nhiên, câu 1 và câu 3 có thể nhận những câu trả lời khác nhau tùy giả thiết sinh viên tự bổ sung.

#### Câu 1 — Khi O đổi cách chơi

Câu hỏi “Chính sách, giá trị hay mô hình của X phải đổi?” dễ khiến sinh viên hiểu rằng chỉ một trong ba thành phần thay đổi, hoặc giá trị ở mọi trạng thái đều phải đổi.

Nguồn ở `ghi-chu.md`, mục Câu hỏi ôn cuối chương, có cả thế cờ \(p\) và chính sách \(\pi_w\) của X. Hai dữ kiện này cần được khôi phục nếu muốn có kết luận xác định.

#### Câu 2 — Phần thưởng cuối và giá trị trạng thái kết thúc

Đây là câu tốt nhất trong ba câu. Nó kiểm tra đồng thời mốc thời gian nhận thưởng, điều kiện cuối và định nghĩa giá trị.

Nên giữ ý tưởng, chuyển phát biểu sai sang dạng định tính theo TB32.

#### Câu 3 — Đổi mã hóa phần thưởng

Đổi mã hóa chưa đủ để kết luận phần thưởng đặt sai. Nếu mục tiêu cũng đổi từ ưu tiên thắng sang vừa muốn thắng vừa muốn tránh thua, cách mã hóa mới có thể hoàn toàn phù hợp.

Muốn kiểm tra sinh viên hiểu điều này, cần chỉ rõ mục tiêu được giữ nguyên hoặc yêu cầu sinh viên xác định thông tin còn thiếu.

**Mặt trang đề xuất cho cả ba câu**

> **Câu hỏi:** Nêu kết quả đã dùng.
>
> 1. O thắng ngay nếu được, còn lại chọn đều. X giữ \(\pi_w\). Mô hình và giá trị tại \(p\) đổi thế nào?
> 2. “X vừa thắng nên thế kết thúc có giá trị dương.” Sai ở đâu?
> 3. Ở \(p'\), chỉ cần thắng nhiều nhất. Phạt thêm khi thua có phù hợp?

Khoảng 57 âm tiết, ba ký hiệu nội dòng, ba mục danh sách. Không dùng số liệu của ví dụ.

**Đáp án để kiểm tra chất lượng câu hỏi**, không đưa lên mặt trang:

- Câu 1. Mô hình dự báo đúng phải phản ánh cách O chơi mới. Giá trị tại \(p\) dưới chính sách đã giữ giảm vì O tận dụng cơ hội thắng. Chính sách của X vẫn có thể giữ nguyên.
- Câu 2. Phần thưởng thắng thuộc chuyển cuối. Sau chuyển đó không còn phần thưởng tương lai, nên lợi tức và giá trị tại trạng thái kết thúc đều bằng không.
- Câu 3. Với mục tiêu chỉ tối đa hóa xác suất thắng, phạt thêm khi thua có thể làm thay đổi thứ tự ưu tiên. Tại \(p'\), ví dụ đã học cho thấy nước được ưu tiên thực sự thay đổi. Nếu mục tiêu cũng thay đổi thì cần đánh giá lại.

Bộ câu hỏi này gồm một câu vận dụng khi môi trường đổi, một câu phân biệt khái niệm và một câu vận dụng điều kiện của giả thuyết phần thưởng.

### 3.5. `L01-7-04` — Bài tập về nhà

**Tiêu chí: Mạch dẫn dắt.**

Bảng phân công bài tập theo mạch rõ ràng và thuận tiện cho việc ôn tập. Không phát hiện lệch trình tự.

Có một tinh chỉnh hữu ích. Hiện các bài thuộc tệp bài tập và các bài trong ghi chú nằm chung một ô, nhưng chỉ nhóm thứ hai có tiền tố chỉ nguồn. Sinh viên có thể mất thời gian tìm bài.

Nên giữ hai cột hiện tại, dùng hai dòng trong các ô có cả hai nguồn. Cho từng số bài liên kết trực tiếp tới đúng tài liệu nếu hệ thống xem tài liệu hỗ trợ.

### 3.6. `L01-7-05` — Tài liệu tham khảo

**Tiêu chí: Mạch dẫn dắt; Bảng phương pháp và giới hạn.**

Dòng cuối mở đúng vấn đề về lượt không giới hạn độ dài. Tuy nhiên, sinh viên cần tự nối nó với điều kiện hữu hạn ở `L01-7-02`.

Có thể dùng câu kết làm chính văn bản liên kết:

> Khi lượt dài tùy ý, tổng phần thưởng có thể không hữu hạn.

Câu này giải thích vì sao cần xem xét lại định nghĩa lợi tức. Nó cũng tránh dùng “Tiếp theo:” như một nhãn ngoài danh sách được phép.

Tên tài liệu và vị trí trang cuối giữ nguyên.

---

## 4. Mạch dẫn dắt từ khái niệm đến bài toán con

**Tiêu chí: Mạch dẫn dắt; Ý đồ của mạch.**

Trình tự hiện tại đúng với mạch Tổng kết. Không có lý do chuyển bảng kết quả ra sau câu hỏi hoặc đưa bài tập tổng hợp từ mạch 6 sang đây.

Điểm chuyển còn yếu nằm ở `L01-7-01` → `L01-7-02` và `L01-7-02` → `L01-7-05`. Sinh viên thấy một danh sách kết quả, nhưng chưa dễ dàng nhận ra các giả thiết trong bảng chính là nơi phát sinh những bài toán tiếp theo.

Đối chiếu `L01-6-07`–`L01-6-09` và `ghi-chu.md` mục 6.4, có thể dùng các liên hệ sau để kiểm tra việc dựng hình và lựa chọn từ ngữ.

- **Lượt hữu hạn** ở `L01-7-01`–`L01-7-02` dẫn tới việc định nghĩa lợi tức và chính sách tốt nhất khi lượt dài tùy ý.
- **Mô hình đúng** ở `L01-7-02` dẫn tới việc tính trước giá trị và lựa chọn hành động khi biết mô hình.
- **Phần thưởng trễ, chỉ đánh giá hành động đã chọn** ở `L01-7-01` dẫn tới việc gán công cho hành động trước đó và học từ kinh nghiệm khi chưa có mô hình.
- **Giá trị gắn với trạng thái** ở `L01-7-02` dẫn tới việc dự đoán giá trị cho trạng thái chưa gặp khi số trạng thái quá lớn.
- **Mục tiêu phụ thuộc chính sách** ở `L01-7-02` dẫn tới việc điều chỉnh trực tiếp chính sách để tăng lợi tức kỳ vọng.
- **Mô hình có thể sai** ở `L01-7-02`–`L01-7-03` dẫn tới việc học mô hình từ dữ liệu rồi dùng nó để lập kế hoạch.
- **Luật môi trường và phần thưởng được cho trước** ở `L01-7-02`–`L01-7-03` dẫn tới việc học khi tác tử khác cũng thay đổi hoặc khi cần suy ra phần thưởng từ sở thích con người.

Không cần đưa lại cả bảy dòng này lên mặt trang. Mạch 6 đã đảm nhiệm phần bản đồ học phần. Trong mạch 7, nên làm nổi bật ba liên hệ được sử dụng trực tiếp trong câu hỏi và câu kết, gồm mô hình thay đổi, phần thưởng có phù hợp mục tiêu và lượt dài tùy ý.

## 5. Thứ tự ưu tiên khi sửa

1. **`L01-7-02` — Bảng phương pháp và giới hạn, Liên kết ví dụ–toán.** Giải nghĩa \(\sigma\), làm rõ mô hình dự báo gì, thay cách mô tả “mỗi hàng một ô” và xử lý số công thức nội dòng.
2. **`L01-7-03` — Câu hỏi tự kiểm tra.** Khôi phục giả thiết ở câu 1, cố định mục tiêu ở câu 3 và đưa cả ba câu về dạng định tính.
3. **`L01-7-01` — Ý đồ của mạch, Cân bằng trực giác–chứng minh.** Dùng hai diễn biến cùng phần thưởng đầu nhưng khác kết quả để giải thích nhu cầu xét lợi tức. Gắn chức năng trực tiếp vào ba ô trong tác tử.
4. **`L01-7-05` — Mạch dẫn dắt.** Nối điều kiện hữu hạn với vấn đề còn bỏ ngỏ.
5. **`L01-7-00`, `L01-7-04` — Ý đồ của mạch, Mạch dẫn dắt.** Tinh chỉnh cụm khóa và cách tra cứu bài tập.

Các đề xuất giữ nguyên sáu trang và thời lượng 10 phút. Số âm tiết của các bản chữ thay thế là ước tính ở mức storyboard, cần kiểm tra lại khi có SVG và HTML hoàn chỉnh.

## 6. Câu hỏi cho tác giả

Không có điểm nào cần xin ngoại lệ đối với luật cố định.

Việc bảng `L01-7-02` không có cột “Giới hạn” riêng không bị trừ điểm, theo quyết định dành cho bài khái niệm không có thuật toán. Giới hạn được đánh giá qua điều kiện của kết quả và trang kết luận.

Tương tự, không trừ điểm vì thiếu thuật toán, chứng minh hội tụ, ví dụ tính tay trong Tổng kết, câu dẫn ở trang tiêu đề mạch hoặc việc không trình bày lại đầy đủ tám cụm khái niệm đã học.

## 7. Bảng điểm

Điểm dưới đây dành cho storyboard hiện tại, trước khi áp dụng các đề xuất.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | 8 — `L01-7-00`–`L01-7-01` cho thấy mục tiêu tổng hợp, nhưng cần nhớ ví dụ trước để giải thích vì sao phải xét lợi tức kỳ vọng. |
| Trả lời câu hỏi trung tâm | 8,5 | 8–9 — `L01-7-01` trả lời định tính, có điều kiện và phạm vi áp dụng, còn vai trò hàm giá trị và dấu hiệu phần thưởng phù hợp chưa rõ. |
| Mạch dẫn dắt | 8,5 | 8–9 — Trình tự sáu trang hợp lý, còn thiếu lý do nối giả thiết lượt hữu hạn ở `L01-7-02` với vấn đề mở ở `L01-7-05`. |
| Bảng phương pháp và giới hạn | 8 | 8 — `L01-7-02` có đủ năm kết quả và đúng cấu trúc ba cột, nhưng hàng mô hình chưa chỉ rõ giới hạn dẫn tới nhu cầu học hoặc sửa mô hình. |
| Liên kết ví dụ–toán | 7,5 | 7–8 — `L01-7-02` nối được phần thưởng, lợi tức và giá trị, nhưng ý nghĩa của \(\sigma\), hai cách viết chính sách và các bộ thưởng ở `L01-7-03` còn phải đoán. |
| Cân bằng trực giác–chứng minh | 8 | 8 — `L01-7-01`–`L01-7-03` có sơ đồ, hệ thức và phản ví dụ về trạng thái kết thúc, còn thiếu trực giác giải thích việc tính kỳ vọng bằng mô hình. |
| Câu hỏi tự kiểm tra | 8 | 8 — `L01-7-03` có cả phân biệt khái niệm và vận dụng, nhưng câu 1 thiếu phạm vi xét giá trị và câu 3 thiếu mục tiêu để kết luận. |
