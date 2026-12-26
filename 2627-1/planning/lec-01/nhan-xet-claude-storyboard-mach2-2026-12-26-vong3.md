# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Tác tử, môi trường và tín hiệu học", Bài 01 (2026-12-26)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 15 trang (L01-2-01, L01-2-00, L01-2-05, L01-2-02, L01-2-04, L01-2-03, L01-3-04, L01-2-06, L01-2-07, L01-2-08, L01-2-09, L01-2-10, L01-2-11, L01-2-12, L01-2-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach2-2026-12-26-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng -0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Tác tử, môi trường và tín hiệu học", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-2-05). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Bài 01, mạch 2 "Tác tử, môi trường và tín hiệu học" (bản sau chỉnh sửa, vòng 3)

## 1. Kể lại như sinh viên

*Mục này chỉ dựa vào mục "Mặt trang" và mô tả hình dự kiến trong `storyboard-mach.md`.*

### 1.1. Ý đồ của phần này

Ở thế cờ $p$, X chọn nước, nhưng chỉ thấy O trả lời sau khi đã đi. Vì thế em phải tách phần X quyết định được khỏi phần X chỉ nhận phản hồi, rồi ghi một ván thành một dãy quan sát, hành động và con số nhận về. Mạch đi từ tác tử, qua môi trường, vòng tương tác, trạng thái và quan sát, rồi tới tín hiệu học. Ở đó em thấy hai nước cùng nhận $0$ mà kết cục khác nhau. Con số này chỉ chấm nước đã chọn, không nói nước nào đúng, nên Học tăng cường khác học có giám sát.

Chỗ còn thiếu: ở `L01-2-08`, em thấy "cùng $R_1=0$, hai kết cục khác nhau", nhưng vì sao điều đó buộc em phải phân loại tín hiệu học thì **không rút ra được từ trang chiếu** `L01-2-08`. Thế đối lập "nhãn thì chỉ thẳng ô 9" chỉ xuất hiện ở trang sau (`L01-2-09`).

### 1.2. Các khái niệm (mạch không có thuật toán)

**Tác tử (`L01-2-01` đến `L01-2-03`).**
- Ý tưởng: tác tử là phần ra quyết định, và chỉ gồm những gì nó điều khiển được.
- Cách nhận ra:
  - hỏi ai chọn hành động;
  - hỏi thứ đang xét có do bên chọn thay đổi tùy ý được không.
- Ví dụ: X chọn ô trống; chương trình chọn lệnh.
- Phi ví dụ: O cũng chọn nước, nhưng X không quyết định nước của O. Bánh xe quay và cảm biến báo cũng nằm ngoài quyền của chương trình.
- Tính chất: ranh giới có thể nằm trong thân robot.
- Ý tiếp theo: X còn cần một quy tắc chọn ô.
- Chỗ phải đoán: "robot" và "chương trình chọn lệnh" xuất hiện ở `L01-2-03`, trước khi robot được giới thiệu ở `L01-2-06`. Em không biết lệnh là gì. Ví dụ thứ hai khác ví dụ cờ ở loại hành động (trái, phải, hút), nhưng điều đó **không rút ra được từ trang chiếu** `L01-2-03`.

**Môi trường và vòng tương tác (`L01-2-04`, `L01-2-05`).**
- Ý tưởng: môi trường là phần nằm ngoài tác tử và trả phản hồi theo luật. Hai bên luân phiên tạo dãy $O_0, A_0, R_1, O_1, \dots$
- Diễn biến theo ba nhịp của hình:
  1. Môi trường gửi quan sát cho X.
  2. X gửi hành động.
  3. Môi trường trả về một con số và quan sát mới.
- Ví dụ (ván X 4, O 1, X 6):
  1. X thấy $p$ và đánh ô 4.
  2. O đánh ô 1. Hai nước này chung một ngoặc, vì nước của O là phản hồi. X nhận $0$ và thấy $q$.
  3. X đánh ô 6, có hàng 4–5–6, nhận $1$.
  4. Quy ước "X thắng nhận 1, còn lại nhận 0" nằm ngay trên trang, nên em tự suy ra được hai con số.
- Phi ví dụ: sổ ghi X tự sửa thuộc tác tử.
- Chỗ phải đoán:
  - Cuốn sổ ghi gì thì em không biết.
  - Con số $R_{t+1}$ tên là gì thì **không rút ra được từ trang chiếu** `L01-2-04`, `L01-2-05`. Chữ "phần thưởng" chỉ xuất hiện lần đầu trong bảng `L01-2-09`, có thể cả trong hình `L01-2-08`.
  - "Luật" của môi trường gồm những gì (với cờ là luật chơi cộng cách O chọn) thì phải chờ tới `L01-2-07` mới đoán được.
  - Ký hiệu $S_t$ trong khối môi trường ở `L01-2-04`: **không rút ra được từ trang chiếu** `L01-2-04`; tới `L01-2-06` mới được định nghĩa.

**Trạng thái và quan sát (`L01-2-06`, `L01-2-07`).**
- Ý tưởng: trạng thái là cấu hình mà luật dùng; quan sát là phần tác tử nhận.
- Ví dụ trên hình:
  - X thấy cả bàn cờ.
  - Robot ở ô 1, 2, 3 đều thấy "sạch", dù còn cần 3, 2, 1 lần sang phải để tới rác.
  - Trạng thái là bộ ba (vị trí, rác ô 4, $t$), trong đó $t$ là số lệnh đã dùng, tối đa 4.
- Phân loại (`L01-2-07`): cờ có luật ngẫu nhiên vì O chọn đều; robot có luật tất định. Cờ quan sát đầy đủ, robot thì không.
- Chỗ chưa kể lại được:
  - Robot thiếu vị trí thì hậu quả với việc chọn lệnh là gì, quy tắc nào làm được và quy tắc nào không: **không rút ra được từ trang chiếu** `L01-2-06`.
  - "Lệnh định kết quả" làm em hiểu là cùng một lệnh thì luôn cùng kết quả. Nhưng lệnh "phải" từ ô 1 và từ ô 3 đưa robot tới hai ô khác nhau. Vì sao robot tất định thì **không rút ra được chính xác từ trang chiếu** `L01-2-07`: thiếu vế "cùng trạng thái".

**Tín hiệu học (`L01-2-08` đến `L01-2-10`).**
- Ý tưởng: tín hiệu học là thông tin người học nhận về đầu ra hay hành động của mình.
- Ví dụ (`L01-2-09`):
  - $R_1=0$ là phần thưởng, vì nó chấm nước đã chọn.
  - "Ô 9 đúng" là nhãn, vì nó chỉ nước cần chọn.
  - Nước của kiện tướng là nhãn, vì nó là mẫu để bắt chước.
- Phi ví dụ: điểm ván của kiện tướng không phải tín hiệu của X, vì nó chấm người khác. Đây là chỗ mới, làm tốt.
- Tính chất (`L01-2-10`): Học tăng cường chỉ có phần thưởng, phản hồi có thể trễ, phải thử khi chưa biết luật, và hành động quyết định dữ liệu (luôn đánh ô 1 thì không gặp $q$).
- Chỗ chưa kể lại được:
  - Học không giám sát nhận tín hiệu học gì thì **không rút ra được từ trang chiếu** `L01-2-08`. Nhãn "tìm cấu trúc" là mục tiêu, không phải tín hiệu, khác hẳn hai nhãn kia ("đầu ra đúng", "chấm hành động"). Vì vậy em không trả lời được câu (b) của `L01-2-13` ("nêu tín hiệu học").
  - "Chuyển hai" trong ô "$R_2=1$ ở chuyển hai" (`L01-2-10`): **không rút ra được từ trang chiếu**, vì chữ "chuyển" chưa xuất hiện ở đâu trong mạch.

**Liên hệ thực tế và kiểm tra (`L01-2-11` đến `L01-2-13`).**
- Em phân được tác tử, môi trường và tín hiệu học của InstructGPT, TD-Gammon và AlphaGo.
- Em chọn C ở câu hỏi robot.
- Ở bài tập, em xếp được (a), (c), (d); câu (b) vướng như đã nêu.

### 1.3. Các công thức

**Dãy tương tác (`L01-2-04`):** $O_0, A_0, R_1, O_1, A_1, R_2, \dots$
- $O_t$ là cái X thấy trước khi chọn.
- $A_t$ là ô X chọn.
- $R_{t+1}$ là con số nhận sau nước đó. Nó gắn với nước vừa chọn và dùng để chấm nước ấy.
- $O_{t+1}$ là thế cờ mới cho lần chọn sau.

Ba nhịp `-t1` đến `-t3` giúp em không nhầm chỉ số.

**Dãy thay số (`L01-2-05`):** $\underbrace{p,4,0}_{(1)}\ \underbrace{q,6,1}_{(2)}$
- Em hiểu (1) là lần chọn đầu và (2) là lần chọn sau, vì mỗi bộ ba được tô cùng mũi tên có nhãn tương ứng.
- Để biết $p=O_0$, $4=A_0$, $0=R_1$, em phải lật lại `L01-2-04`. Trên trang, nhãn (1) dễ đọc thành $t=1$.
- $T=2$: em đoán $T$ là số lần X chọn. Còn $T$ là bước dãy dừng thì **không rút ra được từ trang chiếu** `L01-2-04`, `L01-2-05`.

**Trạng thái robot (`L01-2-06`):** $S_t=(\text{vị trí},\ \text{rác ô 4},\ t)$
- Vị trí là ô robot đứng.
- "Rác ô 4" là ô 4 còn hay hết rác (em tự đoán ra các giá trị).
- $t$ là số lệnh đã dùng. Ghép với nhãn "tối đa 4 lệnh" trên hình, em hiểu luật cần $t$ để biết khi nào cắt lượt. Chỗ này đã khá hơn vòng trước.
- Vì sao cấu hình phải có đúng ba thành phần đó ("luật dùng" để làm gì) thì vẫn phải đoán.

**$\sigma$ (`L01-2-07`):** cách O chọn đều, là nguồn ngẫu nhiên của môi trường cờ.

---

## 2. Đối chiếu các đề xuất của lần nhận xét trước

| Mục cũ | Đề xuất | Trạng thái | Đánh giá |
|---|---|---|---|
| 4.1 | `L01-2-06`: ghi rõ số lệnh đã dùng; đưa bộ ba thành công thức hiển thị; bộ đếm nối vào hình; "cùng thấy sạch"; "chưa nhận ra ô 3" | **Một phần** | Đã có "$t$: số lệnh đã dùng", thay "số bước" bằng $t$, nhãn "cùng thấy sạch" và "không biết còn mấy ô". Chưa có công thức hiển thị: bộ ba vẫn nội dòng, nên trang có 5 ký hiệu nội dòng ($S_t, O_t, S_t, t, t$), vượt trần 4. Chưa có hậu quả với việc chọn lệnh. Hai nhãn "chưa biết vị trí" và "không biết còn mấy ô" nói cùng một ý. |
| 4.2 | `L01-2-04`, `-05`: gắn tên "phần thưởng" lên mũi tên; nêu quy ước chấm; đặt $O_0,A_0,R_1$ dưới ngoặc | **Một phần** | Quy ước "X thắng nhận 1, còn lại nhận 0" đã có, làm tốt. Nhãn "lần chọn đầu/sau" đặt trên mũi tên (thay vì dưới ngoặc) cũng tốt. Chưa có tên "phần thưởng" ở `-04`. Dưới ngoặc vẫn là (1), (2). |
| 4.3 | Cụm tín hiệu học: thêm phi ví dụ; đổi tiêu đề `-08`; đưa hình ba dạng học ra sau ví dụ | **Một phần** | Hàng "điểm ván của kiện tướng" đã thêm, cột "Vì sao" mang đúng thuộc tính. Tiêu đề `-08` vẫn là "Ba dạng tín hiệu học", hình ba dạng học vẫn ở `-08`, trước ví dụ (xem mục 3.3). |
| 4.4 | `L01-2-07`: "cùng trạng thái và lệnh, cùng kết quả" | **Chưa** | Vẫn là "lệnh định kết quả". |
| 4.5 | `L01-2-05`: nối ô 4 với $R_1=0$; `-10`: "nước 4 góp phần thắng" | **Rất ít** | Mới tô hàng 4–5–6; chưa có nối giữa ô 4 và $R_1=0$. |
| 4.6 | Bỏ nhãn "Phi ví dụ:"; bộ ba hiển thị; giảm chữ ở `-10` | **Chưa** | "Phi ví dụ:" vẫn ở `L01-2-05`, không thuộc danh sách nhãn được phép. `L01-2-10` đếm tay được khoảng 61 âm tiết (trần 60). |
| 5.2 | `L01-2-07`: "Biết luật, X dự báo được các phản hồi." | **Chưa** | |
| 5.3 | `L01-2-06`: hậu quả của quan sát một phần | **Chưa** | |

Nhìn chung, bản sửa làm tốt nhất ở hai chỗ: quy ước chấm ở `L01-2-05` và phi ví dụ của tín hiệu học ở `L01-2-09`. Những đề xuất về chữ trên trang (tên phần thưởng, nhãn dưới ngoặc, `-07`, nhãn "Phi ví dụ:") hầu như chưa làm, dù mỗi việc chỉ tốn vài âm tiết.

---

## 3. Những chỗ còn cần sửa (xếp theo mức ưu tiên)

### 3.1. `L01-2-04`, `L01-2-05`: đặt tên phần thưởng, nối ký hiệu với số, định nghĩa $T$
*Tiêu chí: Liên kết ví dụ–toán, Mạch dẫn dắt.*

- **`L01-2-04`**: sửa mục thứ hai thành "**trả phản hồi theo luật:** phần thưởng (reward) $\tA{R_{t+1}}$, $O_{t+1}$."
  - Thêm khoảng 3 âm tiết; trang lên khoảng 30, vẫn trong trần.
  - Luật cố định tính "vòng tương tác (tác tử, môi trường, các tín hiệu)" là một phần tử mới, nên tên tín hiệu không thêm phần tử nào.
  - Trên hình, mũi tên ở nhịp `-t3` cũng nên mang chữ "phần thưởng" cạnh $\tA{R_{t+1}}$.
- **`L01-2-05`**: thay nhãn dưới ngoặc (1), (2) bằng $O_0,A_0,\tA{R_1}$ và $O_1,A_1,\tA{R_2}$. Đây chính là dòng thay số, và nằm trong công thức hiển thị nên không tính vào mật độ.
- **`L01-2-05`**: sửa dòng kết luận thành "**Kết luận:** dãy dừng ở bước $T=2$." (7 âm tiết, ít hơn câu hiện tại). Việc X chọn hai lần đã có hai ngoặc thể hiện.

### 3.2. `L01-2-06`: nêu hậu quả của quan sát một phần và đưa trang về trần ký hiệu
*Tiêu chí: Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán, Trực quan hóa.*

Đề xuất hình (giữ `robot-four-cells-deck.svg`):
- Đưa bộ ba thành công thức hiển thị: $$S_t=(\text{vị trí},\ \text{rác ô 4},\ t)$$ Trang còn 2 ký hiệu nội dòng.
- Gộp "$t$: số lệnh đã dùng" với nhãn mép hình thành một nhãn: "$t$: lệnh đã dùng, ≤ 4". Đặt cạnh robot ở ô 1, có một mũi tên mảnh nối tới thành phần $t$ của công thức.
- Bỏ "chưa biết vị trí" vì trùng ý với "không biết còn mấy ô". Cạnh ngoặc "cùng thấy sạch", cho hiện dần hai thẻ quy tắc, mỗi thẻ ≤ 5 âm tiết nên không tính vào mật độ:
  - thẻ gạch đỏ "ở ô 3: sang phải";
  - thẻ đánh dấu xanh "thấy sạch: sang phải".

  Sinh viên nhìn ngoặc là hiểu vì sao thẻ đầu không thực hiện được: robot không biết mình ở ô 3. Đây là Nhận xét 01.4 của ghi chú. Từ đó mở câu hỏi: quy tắc chọn phải dựa vào thông tin nào (quan sát, các lệnh đã làm).
- Định nghĩa nên viết rõ vai trò của luật: "Trạng thái (state) $S_t$: cấu hình luật cần để trả phản hồi kế tiếp; quan sát $O_t$: phần tác tử nhận." Câu này giải thích luôn vì sao bộ ba phải có $t$.
- Muốn giải quyết chỗ $S_t$ xuất hiện quá sớm ở `L01-2-04`, có hai cách:
  - bỏ $S_t$ khỏi lớp `-l2` và đưa nó vào hình `L01-2-06`, với nhãn "$O_t=S_t$" dưới bàn cờ và "$O_t$: sạch" cạnh bộ ba của robot;
  - hoặc giữ $S_t$ ở `-04` kèm chữ "trạng thái".

  Cách đầu cho thấy tận mắt "quan sát đầy đủ" nghĩa là gì.

### 3.3. `L01-2-08`: cho thấy nhãn khác phần thưởng ngay từ chỗ mở cụm; làm nhất quán hình ba dạng học
*Tiêu chí: Mạch dẫn dắt, Hiểu trực quan thuật toán, Trực quan hóa.*

- **Vấn đề cần đặt ra.** Hai dải "cùng $R_1=0$, khác kết cục" mới cho thấy phần thưởng đến trễ, mà ý đó là đầu vào của lợi tức ở mạch 3 (hình `delayed-reward-deck-base.svg` sẽ lặp lại cùng hiện tượng). Ý mạch 2 cần là phần thưởng chấm nước đã chọn, còn nhãn chỉ ra nước đúng, bất kể X đánh gì.
  - Sửa hình: bên phải hai dải, thêm một khung xám nét đứt "nhãn: ô 9" kéo dài qua cả hai dải. Nhãn giống hệt nhau ở hai ván, còn mỗi ô $\tA{0}$ gắn vào nước của ván mình.
  - Sửa câu nối: "Cùng $\tA{R_1}=0$; nhãn thì chỉ thẳng ô 9." (7 âm tiết).
- **Hình ba dạng học.** Đổi nhãn sao cho cả ba khối cùng trả lời một câu hỏi: tín hiệu là gì.
  - "nhãn" kèm "đầu ra đúng";
  - "không phản hồi" kèm "tìm cấu trúc";
  - "phần thưởng" kèm "chấm hành động".

  Mỗi nhãn ≤ 5 âm tiết. Nhờ đó sinh viên làm được câu (b) của `L01-2-13` ("không có tín hiệu về đầu ra"), khớp lời giải của ghi chú ("không có nhãn").
- **Trình tự.** Ghi chú nêu ba dạng học trong chính Định nghĩa 01.5, và bảng `L01-2-09` cần sẵn hai chữ "nhãn", "phần thưởng". Vì vậy để hình ba dạng học ở `-08` là chấp nhận được, nếu hình được trình bày như một phần của định nghĩa chứ không như một bước phân loại. Đổi tiêu đề thành "Tín hiệu học: ba dạng học". Phần tính chất và phân loại ở `-10` giữ nguyên chức năng.
- **Mật độ.** Nếu SVG giữ các nhãn dài của `learning-signals.svg` gốc ("cặp đầu vào và nhãn đúng", "hành động và phần thưởng có thể đến trễ"), các nhãn đó tính đủ, và trang dễ vượt trần 30. Rút về các nhãn ≤ 5 âm tiết như trên.

### 3.4. `L01-2-07`: sửa điều kiện tất định; nối khái niệm luật với bài toán con
*Tiêu chí: Cân bằng trực giác–chứng minh, Từ lý thuyết đến thuật toán.*

- Ô robot của hàng "luật": "cùng ô, cùng lệnh: một kết quả" thay cho "lệnh định kết quả". Đặt chữ "tất định" và "ngẫu nhiên" đậm ở đầu ô.
- Tiêu đề hàng: "quan sát đầy đủ ($O_t=S_t$)", thêm 1 ký hiệu nội dòng.
- Thêm một dòng hiện dần dưới bảng: "Biết luật: tính trước được phản hồi." (7 âm tiết). Dòng này mở câu hỏi dùng luật đã biết thế nào và học luật thế nào khi chưa biết, mà không nêu tên bài sau.
- Tùy chọn trực quan: thay bảng bằng lưới 2×2.
  - Trục ngang là luật (tất định | ngẫu nhiên), trục dọc là quan sát (đầy đủ | một phần).
  - Biểu tượng bàn cờ đặt ở ô (ngẫu nhiên, đầy đủ), robot đặt ở ô (tất định, một phần).
  - Một mũi tên chéo mang nhãn "khác cả hai điểm".

  Lưới cho thấy hai cách phân loại độc lập với nhau, đúng ý "trái với Tic-tac-toe ở cả hai điểm" của ghi chú.

### 3.5. `L01-2-10`: thống nhất thuật ngữ, giảm chữ, vẽ ô "không gặp $q$"
*Tiêu chí: Mạch dẫn dắt, Trực quan hóa.*

- "$\tA{R_2}=1$ ở chuyển hai" → "$\tA{R_2}=1$ ở lần chọn sau", cùng chữ với nhãn hình ở `L01-2-05`. Chữ "chuyển" chưa có trong mạch.
- Hàng "hành động khác" → "hành động chưa chọn". Chữ "khác" dễ đọc thành "một loại hành động khác".
- Giảm chữ để về dưới 60: "ai sinh dữ liệu" → "nguồn dữ liệu"; "Ở thế cờ $p$" → "Tại $p$".
- Ô "luôn ô 1: không gặp $q$" → một cây nhỏ hai nhánh. Gốc là bàn $p$:
  - nhánh "4", rồi "O 1", dẫn tới $q$;
  - nhánh "1" dẫn tới một nút xám có chữ "không có $q$".

  Hình bớt chữ cho trang và cho thấy tận mắt rằng hành động quyết định dữ liệu về sau.
- (Từ mục 4.5 cũ.) Ở lớp `-l2` của `L01-2-05`, viền riêng quân X ở ô 4 và nối nó tới ô $\tA{R_1}=0$ bằng nét mảnh, kèm nhãn "góp hàng thắng, nhận 0" (≤ 5 âm tiết). Đây là mầm của bài toán gán công, chưa cần giải ở mạch này.

### 3.6. `L01-2-03`, `L01-2-05`: chỉnh từ ngữ và nhãn
*Tiêu chí: Mạch dẫn dắt, Trực quan hóa.*

- **`L01-2-05`**: bỏ nhãn "Phi ví dụ:", vì nó không thuộc danh sách nhãn được phép. Cho sinh viên biết cuốn sổ ghi gì: "Sổ X tự ghi, tự sửa: thuộc tác tử." (9 âm tiết). Tô cụm "tự sửa", là thuộc tính bị vi phạm.
- **`L01-2-03`**: tiêu đề cột "Ngoài quyền quyết định" dễ gây nhầm, vì O chính là người có quyền quyết định. Đổi thành "Ngoài quyền của tác tử". Ở hàng robot, ghi "chương trình robot chọn trái, phải, hút" để lộ ra chỗ khác biệt không thiết yếu (loại hành động).
- **`L01-2-03`**: câu "Ranh giới nằm trong thân robot." mô tả một cấu trúc bằng chữ. Thay bằng một hình nhỏ hiện dần:
  - mặt cắt thân robot, khung "chương trình" tô màu tác tử;
  - một đường nét đứt bao khung đó;
  - bánh xe và cảm biến nằm ngoài nét đứt;
  - mũi tên "lệnh" đi ra, mũi tên "số đo" đi vào.

  Bỏ câu chữ thì trang còn khoảng 26 âm tiết, trong trần 30 của trang có hình. Hình còn giới thiệu trước robot cho `L01-2-06`, sửa luôn chỗ robot xuất hiện quá sớm.

### 3.7. Ghi chép nội bộ của storyboard (không trừ điểm)

- Dòng "Cụm khái niệm" ghi `-07 (ví dụ, phi ví dụ)`, còn `L01-2-07` thực chất là trang phân loại (`data-buoc="vi-du"`). Phi ví dụ của môi trường đã chuyển sang `L01-2-05`. Nên sửa dòng mô tả cho khớp.
- Mục "Số đếm: xem mục 4" không có trong tệp gửi chấm. Những số đếm ở trên là ước lượng tay; cần đo lại bằng `deck_lint.py`, nhất là ở `L01-2-08` và `L01-2-10`.

---

## 4. Từ khái niệm đến bài toán con

| Khái niệm hay hệ quả | Câu hỏi mở ra | Trên mặt trang |
|---|---|---|
| Tác tử chọn trong tập hợp lệ | Quy tắc chọn hành động (chính sách) | Có: "X còn cần quy tắc chọn ô" (`L01-2-02`) |
| Môi trường có luật, ngẫu nhiên hay tất định | Dùng luật đã biết để tính trước (lập kế hoạch); học luật khi chưa biết | **Chưa có** (`L01-2-07`; đề xuất 3.4) |
| Quan sát một phần | Quy tắc phải dựa vào thông tin nào | **Chưa có** (`L01-2-06`; đề xuất 3.2) |
| Phần thưởng trễ | Đánh giá cả phần ván còn lại; đóng góp của nước trước | Ngầm qua hai dải ở `L01-2-08` và ô "có thể trễ" ở `L01-2-10`; chưa có liên kết giữa ô 4 và $R_1=0$ (đề xuất 3.5) |
| Phần thưởng không chỉ ra nước đúng; hành động quyết định dữ liệu | Phải thử hành động chưa chọn (thăm dò) | Có: "chưa thử ô 9", "không gặp $q$" (`L01-2-10`) |

---

## 5. Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Hai câu hỏi quản lý, không tính điểm:

- **`L01-2-13`**: NT-RL-14 đòi đề bài lấy từ tệp bài tập. Hiện `exercises.md` chưa có bài nào cho mạch 2, nên trang dùng Bài tập 01.2 của ghi chú. Tác giả có muốn chép bài này sang `exercises.md` để khớp luật không?
- **`L01-2-08`**: tác giả xem hình ba dạng học là một phần của định nghĩa (như Định nghĩa 01.5) hay là bước phân loại? Nếu là phân loại thì theo GC-RL-23 hình phải đứng sau `L01-2-09`. Khi đó phải đặt tên "nhãn" và "phần thưởng" ở chỗ khác trước `-09` (đề xuất 3.1 lo được chữ "phần thưởng").

---

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: lý do tách tác tử và môi trường đọc được từ `L01-2-01`, nhưng ở `L01-2-08` hai dải "cùng $R_1=0$" chưa cho thấy vì sao phải phân biệt nhãn với phần thưởng. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8: mỗi khái niệm đã đủ định nghĩa, ví dụ và phi ví dụ có lý do (phi ví dụ của tín hiệu học mới thêm ở `L01-2-09`), nhưng vẫn phải đoán hậu quả của quan sát một phần (`L01-2-06`), tín hiệu của học không giám sát (`L01-2-08`) và nghĩa "tất định" (`L01-2-07`). |
| Mạch dẫn dắt | 8,5 | Mốc 8: các cụm đi đúng nhịp, nhưng chữ "phần thưởng" chưa có tên trước `L01-2-09`, robot xuất hiện trước khi được giới thiệu (`L01-2-03`), và chữ "chuyển" ở `L01-2-10` chưa xuất hiện trong mạch. |
| Trực quan hóa | 8,5 | Mốc 8: hình ba nhịp, hai bàn cờ và hai dải mang được ý chính, nhưng ranh giới trong thân robot (`L01-2-03`) và việc hành động quyết định dữ liệu (`L01-2-10`) vẫn viết bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8: quy ước chấm đã có nên hai con số tự suy ra được, nhưng nhãn (1), (2) chưa nối với $O_0,A_0,R_1$ và $T$ chưa có nghĩa trên trang (`L01-2-05`). |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8: các kết luận đều có căn cứ trên ví dụ, riêng lý do robot tất định ở `L01-2-07` còn sai điều kiện (thiếu "cùng trạng thái"). |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: chính sách và nhu cầu thử đã nối tới bài toán con, nhưng luật của môi trường (`L01-2-07`) và quan sát một phần (`L01-2-06`) chưa dẫn tới câu hỏi nào trên mặt trang. |
