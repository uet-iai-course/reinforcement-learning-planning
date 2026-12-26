# Nhận xét của Claude CLI (thay Codex): storyboard mạch 6 "Giả thuyết phần thưởng và các phần của học phần", Bài 01 (2026-12-26)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 16 trang (L01-6-01, L01-6-00, L01-6-02, L01-6-03, L01-6-04, L01-6-05, L01-6-06, L01-6-07, L01-6-08, L01-6-09, L01-6-10, L01-7-03, L01-6-11, L01-7-04, L01-6-12, L01-6-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach6-2026-12-26-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 9,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 6 "Giả thuyết phần thưởng và các phần của học phần", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-6-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 6 "Giả thuyết phần thưởng và các phần của học phần" (Bài 01), sau chỉnh sửa

## 1. Kể lại như sinh viên

*Phần này chỉ dựa vào mục "Mặt trang" và hình dự kiến. Những gì nằm ở mục "Lý do" hay ở ghi chú, tôi không dùng.*

### 1.1. Ý đồ của phần này

Người thiết kế nói mục tiêu bằng lời, còn tác tử chỉ nhận số. Vì vậy cần biết lúc nào một mục tiêu bằng lời đổi được thành "làm lớn nhất kỳ vọng của tổng phần thưởng". Cách đổi phải xếp các chính sách đúng như mục tiêu xếp chúng, và mỗi mục tiêu phải kiểm riêng (L01-6-01).

Phần này đi qua bốn chặng:
- trường hợp áp dụng được (L01-6-02);
- một ví dụ cho thấy cách mã hóa thắng, hòa, thua là một phần của bài toán (L01-6-03, -04);
- hai kiểu thất bại: đặt sai thì sửa được bằng cách đổi thưởng, còn gặp khó thì giữ trạng thái đã chọn sẽ không có thưởng nào đủ (L01-6-05, -06);
- chấp nhận giả thuyết thì việc còn lại là tối đa lợi tức kỳ vọng, và mỗi khó khăn của việc ấy mở một phần của học phần (L01-6-07 → -09).

Em kể lại được ý đồ này từ mặt trang.

### 1.2. Các khái niệm (mạch không có thuật toán)

**Giả thuyết phần thưởng và phép kiểm (L01-6-01, -02).**
- **Định nghĩa.** Mọi mục tiêu có thể hiểu là làm lớn nhất $\mathbb E[R_1+\dots+R_T]$.
- **Cách kiểm.** Tìm một cách thưởng xếp chính sách như mục tiêu.
- **Ví dụ.** Thoát mê cung nhanh nhất thì thưởng $-1$ mỗi bước: đi càng nhiều bước, tổng càng âm. Thắng nhiều nhất thì dùng $(1,0,0)$.
- **Phi ví dụ.** Bốn mục tiêu ở L01-6-06.
- Chỗ chưa rõ: phép kiểm nói "xếp chính sách", nhưng L01-6-04 lại xếp "nước". Em tự đoán mỗi hàng là chính sách "nước đầu này, sau đó chọn đều". **Mối nối giữa "nước" và "chính sách" không rút ra được từ trang chiếu (L01-6-02, L01-6-04).**

**Mã hóa là một phần của bài toán (L01-6-03, -04).**
- **Ý tưởng.** "Chơi tốt" có hai cách hiểu. Mỗi mã hóa là một mục tiêu, và đổi mã hóa có thể đổi nước tốt nhất.
- **Các bước.**
  1. Lấy một nước đầu của X.
  2. Theo cây, với O và X chọn đều.
  3. Cộng xác suất các nhánh thắng và các nhánh thua.
  4. Tính kỳ vọng theo mã hóa.
  5. So sánh bốn nước.
- **Kết quả.** Chỉ tính thắng thì chọn ô 6, nước liều. Phạt thua thì chọn ô 4, nước chặn. Cả hai mã hóa đều hợp lệ.
- **Khác mạch 4 ở đâu.** Mạch 4 đổi chính sách; ở đây đổi phần thưởng.
- **Phi ví dụ của "đặt sai".** Hai mã hóa này không phải đặt sai, vì mỗi mã hóa phục vụ một mục tiêu khác nhau. Em suy ra được điều này từ dòng cuối L01-6-04 và câu nối L01-6-05.

**Phần thưởng đặt sai (L01-6-05).**
- **Định nghĩa.** Mục tiêu đã rõ nhưng số thưởng chọn sai.
- **Ví dụ.** Cờ vua thưởng ăn quân, nên tác tử ăn quân mà thua ván. CoastRunners thưởng điểm số, nên tác tử chạy vòng và bỏ đích (khai thác kẽ hở).
- **Phép phân biệt.** Giữ trạng thái, đổi thưởng là sửa được. Nhánh "thắng $+1$, hòa $0$, thua $-1$" là cách sửa cho cờ vua.
- Chỗ phải đoán: mục tiêu thật ("thắng ván", "về đích") em phải suy ra từ hành vi hỏng.

**Giả thuyết gặp khó (L01-6-06).**
- **Định nghĩa.** Giữ trạng thái thì không thưởng nào đủ.
- **Hàng "luôn đi một hướng".** Em kể lại được trọn từ hình hai lịch sử: cùng ô, cùng hành động, cùng ô kế tiếp, mà một lần giữ hướng, một lần đổi hướng. Ghi thêm hướng trước vào trạng thái thì hai tình huống khác nhau.
- **Ba hàng còn lại em không kể lại được:**
  - "phạt lớn mấy vẫn đổi được": đổi cái gì lấy cái gì?
  - "nhạy rủi ro": mục tiêu này là gì?
  - "trộn chính sách đảo thứ tự": trộn thế nào, đảo thứ tự của ai?

  **Ba lý do này không rút ra được từ trang chiếu (L01-6-06).**
- "thêm tổng thưởng" em đọc thành "cộng thêm một khoản thưởng". Nghĩa "ghi tổng thưởng đã nhận vào trạng thái" **không rút ra được từ trang chiếu (L01-6-06)**: màu tô hai nhóm không có chú giải trên mặt trang.
- "Giữ trạng thái" cũng có thể đọc là "đứng yên ở một trạng thái".

**Bảy hệ quả → bảy phần (L01-6-07, -09).** Mỗi hàng đọc thành "vì … nên hỏi …":
- H1: cận cần $L$ hữu hạn mà lượt có thể vô hạn, nên phải định lại lợi tức.
- H3: không có mô hình, thưởng đến trễ thì phải gán công; chỉ thấy nước đã chọn thì phải cân bằng thăm dò với khai thác.
- H5: $\mathbb E_\pi[G_0]$ đổi theo $\pi$, nên chỉnh trực tiếp chính sách.
- H2 và H6 cùng màu: mô hình cho sẵn hay học được.

Chỗ chưa kể lại được:
- H2 "tính cách chơi": tính giá trị hay tính chính sách?
- H4 "đánh giá chỗ mới": vì sao nhiều trạng thái lại cần đánh giá chỗ mới? Em chỉ đoán ra nhờ "dạng bảng" ở phần III (L01-6-09).
- H7 "nên hỏi: đối thủ học, sở thích": cụm này nhắc lại nguyên nhân, không nêu câu hỏi.

**Các mắt xích H2, H4, H7 không rút ra được đầy đủ từ trang chiếu (L01-6-07).**

**Bài toán chọn lặp lại một bước (L01-6-08).**
- **Định nghĩa.** Mỗi lượt chọn một lần từ cùng một tập, trong cùng một tình huống. Phân phối thưởng cố định, chưa biết.
- **Ví dụ.** Ba mẫu quảng cáo. B cho nhấp được 1, không nhấp được 0. Giá trị của B là xác suất nhấp.
- **Phi ví dụ.** InstructGPT, vì câu lệnh thay đổi giữa các lượt.
- **Hai tính chất.** Thưởng đến ngay nên không cần gán công. Chưa biết mẫu nào tốt nên vẫn cần thăm dò: thử mẫu khác hay dùng mẫu tốt.
- **Khác H3 tổng quát ở đâu.** Bỏ được gán công, chỉ còn thăm dò và khai thác.
- Chỗ phải đoán: "lợi tức của lượt chính là phần thưởng" không có trên trang; em tự suy ra.

### 1.3. Các công thức chính

**$\mathbb E[R_1+\dots+R_T]$ (L01-6-01).**
- (3) $R_i$ là phần thưởng từng bước.
- (2) Tổng của chúng là lợi tức.
- (1) Kỳ vọng gộp các diễn biến.

Chỗ còn thiếu:
- Kỳ vọng lấy theo chính sách nào: đến H5 (L01-6-07) mới thấy $\mathbb E_\pi[G_0]$.
- "Phần thưởng là một số trên mỗi chuyển" (tín hiệu vô hướng): mục "Lý do" nói đã giữ cụm này nhưng mặt trang không có. Thiếu nó thì "thưởng trên chuyển" ở L01-6-00 và hàng "an toàn trước" ở L01-6-06 không có chỗ bám.

**Không rút ra được từ trang chiếu (L01-6-01).**

**$P_w$ và $P_l$ (L01-6-03).** Em đọc được từng số hạng nhờ việc tô nhánh trên cây cùng lúc với số hạng trong công thức.
- $P_w=\tfrac13$ (O đánh 8, X đánh 4 hay 9 đều thắng) $+\tfrac13\cdot\tfrac12$ (O đánh 9 rồi X đánh 4). Đi qua hai lựa chọn liên tiếp thì nhân xác suất; các nhánh khác nhau thì cộng.
- $P_l=\tfrac13$ (O đánh 4) $+\tfrac16$ (O đánh 9, X đánh 8, O đánh 4).
- Em đã kiểm lại: cả bốn bộ (thắng, hòa, thua) và tám kỳ vọng ở L01-6-04 đều đúng.

**$P_w+r_lP_l$ (L01-6-03, -04).**
- Thay số ô 6: $\tfrac12+0\cdot\tfrac12=\tfrac12$ và $\tfrac12-\tfrac12=0$. Ô 4 giữ $\tfrac13$, nên thứ tự 4 và 6 đảo khi chuyển cột.
- Hai mắt xích bị thiếu:
  - Vì sao $\mathbb E[R_1+\dots+R_T]$ của L01-6-01 lại thành $P_w+r_lP_l$: lợi tức của một ván chỉ là thưởng ở chuyển cuối, bằng 1, 0 hoặc $r_l$, và hòa nhân 0 nên biến mất.
  - $r_l$ nghĩa là gì: chỉ đến tiêu đề cột L01-6-04 em mới biết.

**Không rút ra được từ trang chiếu (L01-6-03).**

**Các hàng 4, 8, 9 (L01-6-04).** Không có cây. Em chấp nhận chúng như dòng kết quả, nhưng không tự kiểm được "ô 4 không thua".

**$\mathcal A(p'')=\{2,6,8\}$ và $R_{t+1}=1$, giá trị $0$ (L01-6-13).** Em kể lại được. Nhưng câu (b) "không hợp lệ" không nối được với định nghĩa chính sách.

---

## 2. Đối chiếu đề xuất lần trước

| Đề xuất (nhận xét trước) | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Điều kiện "với trạng thái đã chọn" lên mặt trang | 6-06 | Một phần | Câu nối "Giữ trạng thái: không thưởng nào đủ." có điều kiện và song song đẹp với dòng cuối 6-05. Nhưng câu này bỏ mất "trên chuyển", và "giữ trạng thái" đọc được hai nghĩa. |
| Làm rõ ba lý do ở bảng | 6-06 | Một phần | Hàng 3 đã có đối tượng ("chính sách"). Hàng 1 vẫn thiếu vế "đổi gì lấy gì". "Nhạy rủi ro" vẫn chưa được cụ thể hóa. "Thêm tổng thưởng" dễ hiểu sai. |
| Mũi tên hướng trước làm hai trạng thái khác nhau | 6-06 | Đã làm, tốt | Lớp `-l1` chứng minh trực quan đúng hàng 4. |
| Lớp hình trộn chính sách cho hàng ngưỡng va chạm | 6-06 | Chưa làm | Đây là chỗ hổng lớn nhất còn lại, vì 6-10 (b) kiểm đúng hàng này. |
| Nhãn nguyên nhân H3, H5, H7 | 6-07 | Phần lớn | H1, H3, H5 tốt. H7 có nguyên nhân nhưng cột "nên hỏi" không phải câu hỏi. |
| H2 "tính giá trị, tìm chính sách", H4 "dự đoán giá trị mới" | 6-07 | Chưa làm | Vẫn là "tính cách chơi", "đánh giá chỗ mới". |
| Thăm dò và khai thác cạnh nhau, "lợi tức bằng thưởng" | 6-08 | Một phần | Đã có cặp "thử mẫu khác ↔ dùng mẫu tốt". Chưa có nhãn "thăm dò", "khai thác" cho từng vế, chưa có "lợi tức bằng thưởng". |
| Lời giải 6-10 có lý do | 6-10 | Chưa làm | (b) "ràng buộc" và (c) "H4, phần IV" vẫn chỉ là nhãn. |
| (b) "quy tắc chọn ô 5 không phải chính sách" | 6-13 | Chưa làm | Vẫn là "không hợp lệ". Bảng 1.3 lại gán câu (b) cho M4. |
| Câu nối 6-02 "lợi tức kỳ vọng phải xếp…", rút ô mục tiêu | 6-02 | Chưa làm | Mật độ vẫn khoảng 41–43, quá trần 40. |
| Chú giải 6-01 "kỳ vọng theo chính sách" | 6-01 | Chưa làm | |
| Bàn $p'$ hiện trước, X 6 hiện sau; hàng ô 6 hiện trước | 6-03, 6-04 | Chưa làm | Tinh chỉnh. |
| Nhãn mục tiêu "thắng ván", "về đích" ở 6-05 | 6-05 | Chưa làm | Tinh chỉnh, nhãn ngắn nên không tốn âm tiết. |
| Giữ H3 tô ở nhịp đầu 6-09; rút nhãn phần | 6-09 | Chưa làm | Mật độ có thể quá trần 30 (mục 4). |
| Sửa "trần 40" thành "trần 30" ở 6-05, 6-08 (có hình) | 6-05, 6-08 | Chưa làm | Lỗi dữ liệu của storyboard. Số đếm hiện vẫn vừa 30. |

Nhận xét chung: vòng này sửa đúng trọng tâm là 6-06, 6-07 và 6-08, và cột "vì" ở 6-07 là bước tiến thật. Các tinh chỉnh ở 6-01 đến 6-05, 6-10 và 6-13 thì gần như bị bỏ qua.

---

## 3. Điểm còn cần sửa (theo thứ tự ưu tiên)

### 3.1. L01-6-06: ba hàng chưa kể lại được

Tiêu chí: Hiểu trực quan thuật toán; Cân bằng trực giác–chứng minh; Trực quan hóa.

Theo ước lượng của tôi, trang đang ở khoảng 60/60 âm tiết. Vì vậy không thể thêm chữ; phải chuyển ý vào tiêu đề và hình.

**(a) Đưa điều kiện vào tiêu đề**, vì tiêu đề không tính âm tiết: "So sánh: bốn mục tiêu gặp khó trên trạng thái đã chọn". Bỏ câu nối "Giữ trạng thái: …". Thế là gỡ được cả chỗ hai nghĩa lẫn chỗ thiếu "trên chuyển": cụm "thưởng trên chuyển" đã có ở L01-6-00, và sau sửa 3.4(a) sẽ có cả ở 6-01.

**(b) Xếp lại hàng cho hai nhóm liền nhau**, để màu tô không cần chú giải. Mỗi ô ghi rõ việc cần làm:

| Mục tiêu | Vì sao | Cách vượt |
|---|---|---|
| luôn đi một hướng | cùng ô, khác hướng trước | ghi hướng trước |
| trừ phương sai lợi tức | cần biết thưởng đã nhận | ghi thưởng đã nhận |
| va chạm dưới ngưỡng | trộn chính sách đảo thứ tự | ràng buộc riêng |
| an toàn trước, nhanh sau | rủi ro nhỏ vẫn đổi lấy nhanh | đổi mục tiêu |

Ước lượng khoảng 58–60 âm tiết khi đã bỏ câu nối; cần đo lại bằng `deck_lint.py`. Đặt hai hàng "ghi … vào trạng thái" lên đầu thì đi từ hàng có hình sẵn, dễ hiểu, sang hàng khó.

**(c) Lớp hình thứ hai `-l2`**, thay phiên với hai lịch sử trong vùng 420 px; mô tả ở mục 4. Không cần tiên đề, không thêm ví dụ tính tay.

### 3.2. L01-6-07: ba hàng còn ghép nhãn thay vì lý do

Tiêu chí: Từ lý thuyết đến thuật toán; Hiểu trực quan thuật toán.

Giữ cấu trúc hình, mỗi nhãn ≤ 5 âm tiết để không tính vào số đếm:

- **H2.** "nên hỏi": đổi "tính cách chơi" thành "tính giá trị, chính sách". "Cách chơi" là khẩu ngữ thay cho thuật ngữ đã định nghĩa, nên trái luật văn phong. Áp dụng tương tự cho H3: "học cách chơi" đổi thành "học từ kinh nghiệm".
- **H4.** "nên hỏi": đổi "đánh giá chỗ mới" thành "tổng quát hóa giá trị". Có thể thêm vì phụ "bảng quá lớn", để câu (c) ở 6-10 ("DQN thay bảng bằng mạng") có chỗ bám trên chính hình này.
- **H7.** Tách thành hai nhánh, mỗi nhánh có câu hỏi riêng:
  - "O cũng học" → "môi trường đổi dần" → "học khi $\sigma$ đổi";
  - "khó viết thành số" → "học thưởng từ sở thích".
- **Nhãn nhóm.** Nếu in nhãn bốn nhóm, rút xuống ≤ 5 âm tiết: "xác định bài toán", "nguồn mô hình", "biểu diễn, tối ưu", "nới giả thiết". Hai nhãn hiện tại "nguồn thông tin về môi trường" và "biểu diễn và đối tượng điều chỉnh" sẽ bị tính đủ.
- **Bỏ dòng thừa.** Bỏ dòng "H2, H6 dùng mô hình; H3 học khi không có mô hình." vì nó trùng chú giải màu "cho sẵn / học được". Ước lượng: câu nối 13 + dòng này 12 + nhãn "chỉnh trực tiếp chính sách" 6 = 31, quá trần 30. Bỏ dòng thì còn khoảng 19.

### 3.3. L01-6-03: thiếu dòng nối công thức của giả thuyết với ví dụ

Tiêu chí: Liên kết ví dụ–toán.

Thay dòng "Mã hóa $(1,0,r_l)$ cho kỳ vọng $P_w+r_lP_l$." bằng:
- một dòng chữ: "Mã hóa (thắng, hòa, thua) $=(1,0,r_l)$:";
- và công thức hiển thị thứ hai:

$$\mathbb E[G_0]=\underbrace{1\cdot P_w}_{\text{thắng}}+\underbrace{0\cdot P_d}_{\text{hòa}}+\underbrace{r_l\,P_l}_{\text{thua}}$$

Trang có đúng 2 công thức hiển thị, còn khoảng 24/30 âm tiết. Sinh viên khi đó thấy tổng phần thưởng của L01-6-01 trở thành ba số hạng có nghĩa, biết $r_l$ là thưởng khi thua ngay trên trang này, và hiểu vì sao hòa biến mất. Kèm theo, ở L01-6-04 đổi tiêu đề cột "Nước" thành "Nước đầu của X", để nối với "xếp chính sách" ở 6-02.

### 3.4. L01-6-01 và L01-6-02: chỗ bám cho "trên chuyển", "theo chính sách", và mật độ

Tiêu chí: Liên kết ví dụ–toán; Ý đồ của mạch.

**(a) L01-6-01.**
- Viết $\mathbb E_\pi$ trong công thức hiển thị và đặt nhãn "(2) $=G_0$" dưới ngoặc, phần này không tính âm tiết.
- Chú giải thành "(1) kỳ vọng · (2) lợi tức · (3) phần thưởng, một số mỗi chuyển".
- Rút "Phải kiểm riêng từng mục tiêu." thành "Kiểm riêng từng mục tiêu."

Ước lượng khoảng 40. Có cụm "một số mỗi chuyển" thì hàng "an toàn trước" ở 6-06 có lý do để bám (một con số phải quy đổi rủi ro ra tốc độ), và $\mathbb E_\pi[G_0]$ ở H5 không còn là ký hiệu lạ.

**(b) L01-6-02.**
- Câu nối thành "Lợi tức kỳ vọng phải xếp chính sách như mục tiêu." Cách này cũng bỏ được "Kiểm:", một nhãn không có trong danh sách nhãn được phép.
- Rút ô thành "đi xa nhất", "thoát nhanh nhất". Ước lượng từ khoảng 42 xuống khoảng 39.

### 3.5. L01-6-10: lời giải chưa làm mẫu thao tác "giải thích"

Tiêu chí: Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán.

Sau khi có hình trộn ở 3.1(c), sửa thành:
- câu (a): "Thắng cờ, thưởng chiếu tướng."
- lời giải: "**Lời giải:** (a) đặt sai; (b) gặp khó: trộn đảo thứ tự; (c) H4: bảng quá lớn, phần IV."

Ước lượng khoảng 40. Cách sửa của (a) đã có ở lớp `-l1` của 6-05.

### 3.6. L01-6-08: nhãn hóa đủ hai vế, thêm phi ví dụ thứ hai

Tiêu chí: Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán. Mọi nhãn dưới đây ≤ 5 âm tiết.

- Dưới hai kết quả của B ghi "lợi tức bằng thưởng".
- Ở `-l2` gắn "thăm dò" dưới "thử mẫu khác", "khai thác" dưới "dùng mẫu tốt". Đổi "chưa biết mẫu tốt" thành "chỉ chấm mẫu chọn", lặp đúng nhãn "chỉ chấm nước chọn" của H3, để sinh viên thấy đây là cùng một nhánh.
- Thêm phi ví dụ thứ hai cạnh InstructGPT: "Tic-tac-toe: nhiều nước", tô vế "chọn một lần". Hai phi ví dụ khi đó vi phạm đúng hai vế của dòng định nghĩa, và "thưởng ngay → không cần gán công" có đối chứng.

### 3.7. L01-6-13 (b): nối với định nghĩa chính sách

Tiêu chí: Hiểu trực quan thuật toán.

- Đổi (b) thành "Ô 5 có O: quy tắc chọn ô 5 không phải chính sách."
- Rút dòng cuối thành "Trạng thái kết thúc: giá trị $0$."

Ước lượng giữ khoảng 39–40.

### 3.8. Tinh chỉnh (không trừ điểm riêng)

- **6-03.** Bàn $p'$ hiện trước, X 6 hiện sau với viền riêng. Chỉnh này gỡ mâu thuẫn giữa tiêu đề "thế cờ $p'$" và bàn cờ đã có X ở ô 6.
- **6-05.** Thêm nhãn mục tiêu "thắng ván", "về đích" dưới tên môi trường, và cho nhánh sửa xuất phát từ khối mục tiêu. Dòng "Đặt sai: giữ trạng thái, …" nên viết thành câu ("Đặt sai thì giữ trạng thái, đổi thưởng là sửa được.") để không đọc như một nhãn.
- **6-09.** Rút tên phần xuống ≤ 5 âm tiết: "I. Mô hình hóa", "II. Lập kế hoạch", "III. Phi mô hình, bảng", "IV. Xấp xỉ hàm", "V. Gradient chính sách", "VI. Mô hình học", "VII. Nới giả thiết". Ước lượng hiện tại: nhãn phần dài khoảng 27 + câu nối 9 + nhãn nền 6, khoảng 42, quá trần 30. Giữ H3 tô ở nhịp đầu khi quay lại từ 6-08.
- **6-05, 6-08.** Sửa "trần 40" thành "trần 30" trong mục "Số đếm".

---

## 4. Hình đề xuất

**L01-6-06 `-l2`: "trộn chính sách đảo thứ tự".** Thay phiên với hai lịch sử trong cùng vùng 420 px; mọi vị trí là định tính, không có số.
- **Trục.** Một trục ngang "xác suất va chạm" có vạch đứng "ngưỡng". Trục dọc ngắn "nhanh", để biết điểm nào nhanh hơn.
- **Ba điểm.**
  - A: nhanh, nằm ngay ngoài ngưỡng, nhãn "vượt ngưỡng".
  - B: chậm, nằm trong ngưỡng.
  - C: rất an toàn, sát gốc trục.

  Nhịp đầu: "B hơn A".
- **Nhịp hai.** Một đồng xu với nhãn "nửa theo C". Hai mũi tên kéo A và B về phía C, thành A′ và B′. Cả hai giờ đều trong ngưỡng, A′ nhanh hơn, nhãn "A′ hơn B′".
- **Nhịp ba.** Một hộp nhỏ ghi "tổng thưởng: giữ thứ tự". Ý của nó: kỳ vọng của một tổng cố định với chính sách trộn bằng trung bình của hai kỳ vọng, nên phép trộn không thể đảo thứ tự.

Sinh viên đã học chính sách ngẫu nhiên ở mạch 4, nên "tung đồng xu chọn chính sách đầu lượt" là thao tác quen. Hình này cho câu (b) ở 6-10 một lý do có thể kể lại.

**Tùy chọn cho hàng "trừ phương sai lợi tức".** Dùng lại khung hai lịch sử: cùng ô, một lịch sử gắn thẻ "đã nhận nhiều", một gắn "đã nhận ít", và nước tốt kế tiếp khác nhau ("chọn chắc" / "chọn liều"). Hàng 2 và hàng 4 khi đó có cùng một hình dạng chứng minh: "cùng ô, khác quá khứ, phải ghi quá khứ vào trạng thái".

---

## 5. Mạch dẫn dắt

Trình tự là giả thuyết → kiểm → ví dụ tính tay → đặt sai → gặp khó → hệ quả → dạng đơn giản của H3 → các phần → câu hỏi → bài tập → bài tổng hợp. Trình tự này khớp khung định nghĩa, ví dụ, phi ví dụ, phân loại, liên hệ của GC-RL-23 và không lệch NT-RL-14 cho bài khái niệm.

Chỗ chuyển 6-05 → 6-06 ("giữ trạng thái" ở cả hai trang) là cải tiến tốt của vòng này. Tôi không thấy trang thừa hay chỗ chuyển thiếu lý do. Chỗ cần sửa ở 6-06 là câu chữ dễ đọc sai, không phải trình tự.

---

## 6. Câu hỏi cho tác giả

1. **L01-6-04, các hàng 4, 8, 9** (Liên kết ví dụ–toán; không tính vào điểm). Chỉ hàng 6 có cây. Kết luận "ô 4 là nước chặn, không thua" dựa vào hàng 4. Cây đầy đủ cho hàng 4 cần thêm trang, mà deck đã ở trần 72. Tác giả có chấp nhận thêm một nhãn trong ô bảng hay trong hình, dạng "chặn 1–4–7: O hết đường thắng", hay giữ ba hàng này ở dạng dòng kết quả theo TB25?

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: kể lại được mục đích và lý do từ 6-00, 6-01, 6-07, nhưng mục Kể lại còn chỗ không rút ra được (6-01, 6-06), nên chưa đủ điều kiện mốc 9. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: đổi mã hóa, đặt sai, bài toán một bước và hàng "luôn đi một hướng" kể lại được; ba hàng còn lại của 6-06 chỉ còn cụm chữ nén, không kể được vì sao. |
| Mạch dẫn dắt | 9 | Mốc 9: mỗi trang đẩy câu hỏi thêm một bước, chỗ nối "giữ trạng thái" giữa 6-05 và 6-06 có lý do, không có trang thừa hay lệch trình tự. |
| Trực quan hóa | 8,5 | Mốc 8: cây xác suất, hai lịch sử, bản đồ hệ quả nhiều lớp đều mang ý chính, nhưng hàng ngưỡng va chạm và an toàn trước ở 6-06 vẫn chỉ có chữ, và 6-07, 6-09 có nguy cơ quá trần 30. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8: có dòng thay số và từng số hạng của $P_w$, $P_l$ gắn nhánh cây, nhưng chưa có dòng nối $\mathbb E[R_1+\dots+R_T]$ với $P_w+r_lP_l$, và $r_l$ chưa có nghĩa ngay trên 6-03. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: kết quả đổi mã hóa có tính tay, hàng hướng đi có chứng minh bằng hình, còn hai kết quả "không thưởng nào đủ" (ngưỡng, thứ tự ưu tiên) và lời giải 6-10 thiếu lý do. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8: cột "vì" làm H1, H3, H5 dẫn rõ tới câu hỏi của từng phần và 6-08 minh họa nhánh H3, còn H2, H4 dùng nhãn mơ hồ và H7 thiếu câu hỏi thật. |
