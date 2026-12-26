# Nhận xét của Codex: storyboard mạch 1 "Mở đầu", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 10 trang (L01-1-01, L01-1-02, L01-1-03, L01-1-04, L01-1-05, L01-1-06, L01-1-07, L01-1-08, L01-1-09, L01-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach1-2026-12-26-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard sau chỉnh sửa — Bài 01, mạch 1. Mở đầu

Phạm vi đánh giá gồm 7 trang từ `L01-1-01` đến `L01-1-07`, thời lượng dự kiến 9 phút.

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng nội dung “Mặt trang” và mô tả hình dự kiến trong `storyboard-mach.md`.*

### 1.1. Ý đồ của phần này

Em phải chọn nước đi khi chưa biết kết quả cuối ván, trong khi mỗi nước lại làm thay đổi những lựa chọn tiếp theo. Muốn chọn được nước tốt, em phải xét cả những gì có thể xảy ra sau khi mình đi. Từ một thế cờ cụ thể, bài học dẫn tới câu hỏi cần những thành phần nào để mô tả bài toán Học tăng cường.

### 1.2. Ý tưởng và cách giải quyết vấn đề

Mạch này chưa giới thiệu thuật toán. Em kể lại bài toán và cách suy luận trên ví dụ như sau.

#### Bài toán quyết định tuần tự — `L01-1-06`

- **Định nghĩa.** Người chơi phải lựa chọn nhiều lần, mỗi lựa chọn ảnh hưởng đến những lựa chọn sau và cuối ván mới biết kết quả.
- **Ví dụ.** X phải chọn một trong bốn ô trống, chờ O đi rồi tiếp tục chọn nước.
- **Phi ví dụ.** Đếm bốn ô trống trên chính bàn cờ đó.
- **Vì sao loại trừ.** Đếm ô trống chỉ cần quan sát bàn cờ hiện tại, không cần chọn nước làm thay đổi bàn cờ.
- **Tính chất.** Một nước đi có thể đồng thời ngăn đối thủ thắng và tạo cơ hội thắng cho mình.

Em đọc hình theo trình tự sau.

1. Ba quân thẳng hàng thì thắng. O có thể thắng bằng cách hoàn thành hàng 7–8–9.
2. X đi ô 9 để ngăn O hoàn thành hàng đó.
3. Nước 9 tạo hai đường thắng cho X. Đường chéo còn thiếu ô 1, cột bên phải còn thiếu ô 6.
4. Nếu O chặn ô 1, X đi ô 6 để thắng. Nếu O chặn ô 6, X đi ô 1 để thắng.

Em hiểu vì sao nước 9 có lợi. O không thể đồng thời chiếm cả hai ô mà X đang cần.

**Những điều em chưa kể lại đầy đủ**

- Nếu X đi ô 4, cùng nước đi ấy có thể dẫn đến hai kết quả trái ngược tùy cách O trả lời như thế nào — **không rút ra được từ trang chiếu `L01-1-06`**.
- Vì sao cần học từ những ván đã chơi khi chưa biết cách đối thủ lựa chọn — **không rút ra được từ trang chiếu `L01-1-06`–`L01-1-07`**.
- Nếu O không chặn đường nào mà đi ô 4 sau nước 9 của X, em có thể suy ra X vẫn còn cả hai cơ hội thắng, nhưng hình chưa minh họa trường hợp này.

#### Nhãn trong học có giám sát — `L01-1-02`

Em biết nhãn là đầu ra đúng. Ví dụ cụ thể về nhãn trong bài toán cờ, một tín hiệu không phải nhãn và lý do phân biệt **không rút ra được từ trang chiếu `L01-1-02`**.

Các khái niệm tác tử, môi trường, phần thưởng, lợi tức, chính sách, hàm giá trị, mô hình và giả thuyết phần thưởng xuất hiện trong mục tiêu và sơ đồ nội dung tại `L01-1-03`–`L01-1-05`. Em biết những việc mình sẽ phải làm được với chúng, nhưng chưa thể tự định nghĩa và cho ví dụ. Điều này phù hợp với chức năng của phần mở đầu.

### 1.3. Kể lại các công thức chính

#### Kỳ vọng — `L01-1-02`

\[
\mathbb E[X]=\sum_x x\,\Pr(X=x).
\]

Em tính trung bình bằng cách lấy từng giá trị có thể xảy ra, nhân với khả năng xảy ra của nó rồi cộng lại.

- \(X\) là đại lượng ngẫu nhiên cần xét.
- \(x\) là một giá trị mà đại lượng ấy có thể nhận.
- \(\Pr(X=x)\) là xác suất nhận giá trị đó.
- Tích của hai số cho biết phần đóng góp của giá trị ấy vào trung bình.
- Tổng các phần đóng góp cho em kỳ vọng.

#### Kỳ vọng có điều kiện — `L01-1-02`

\[
\mathbb E[X\mid Y=y]
=\sum_x x\,\Pr(X=x\mid Y=y).
\]

Em vẫn tính trung bình như trên, nhưng lần này em đã biết một thông tin là \(Y\) nhận giá trị \(y\). Em phải dùng xác suất của từng kết quả trong điều kiện đã biết ấy.

Hai chỗ gạch dưới giúp em thấy điều kiện ở đại lượng cần tính cũng phải xuất hiện trong xác suất dùng để tính.

#### Quy ước thời gian — `L01-1-02`

Em thực hiện hành động ở thời điểm \(t\), sau đó nhận phản hồi mang chỉ số \(t+1\). Hành động đầu tiên mang chỉ số 0, phản hồi đầu tiên mang chỉ số 1.

**Những điều em chưa kể lại được**

- Trong ván cờ, đại lượng nào đóng vai trò \(X\), thông tin nào đóng vai trò \(Y=y\), và lấy trung bình để đánh giá điều gì — **không rút ra được từ trang chiếu `L01-1-02`–`L01-1-06`**.
- Nước đi của O có được tính thành một bước thời gian riêng hay nằm trong phản hồi sau nước đi của X — **không rút ra được từ trang chiếu `L01-1-02`–`L01-1-06`**.

---

## 2. Đánh giá mức độ tiếp thu nhận xét lần trước

**Bản chỉnh sửa đã giải quyết phần lớn các đề xuất cụ thể của vòng trước.** Tiến bộ rõ nhất nằm ở khả năng tự suy luận từ hình bàn cờ. Sinh viên hiện có thể nhận diện phi ví dụ, giải thích nước 9 và kiểm tra lập luận bằng hai diễn biến cụ thể.

Khoảng trống quan trọng nhất còn lại là chuyển từ **giải một thế cờ** sang **nhận diện nhu cầu học từ tương tác**.

### 2.1. Những đề xuất đã thực hiện tốt

- **`L01-1-06` — Luật thắng và diễn biến sau nước 9.** Đã bổ sung luật thắng, quân O mờ, hai đường đe dọa, hai cách chặn và nước thắng tương ứng. Đây là thay đổi có giá trị nhất. Sinh viên có thể tự kiểm tra kết luận bằng mắt.
- **`L01-1-06` — Phi ví dụ.** Đã thực hiện đúng đề xuất đếm ô trống và nêu rõ lý do loại trừ. Cùng một bàn cờ được dùng để phân biệt hai nhiệm vụ có bản chất khác nhau. Cách làm này tiết kiệm và hiệu quả.
- **`L01-1-02` — So sánh hai kỳ vọng.** Hai công thức đã được tách dòng, căn dấu bằng và nhấn điều kiện ở cả hai vị trí. Sinh viên dễ nhận ra phần giữ nguyên và phần thay đổi.
- **`L01-1-03` — Chính sách và giá trị.** Đã sửa cả hai dòng theo đề xuất. Cách viết mới tránh gợi ý rằng chính sách hợp lệ bắt buộc phải tất định, đồng thời xác định rõ đối tượng được đánh giá là trạng thái.
- **`L01-1-04` — Mô hình sai.** Từ “có thể” khắc phục được phát biểu quá mạnh ở bản trước, phù hợp với Ví dụ 01.10 và Bài tập 01.8 trong `ghi-chu.md`.
- **`L01-1-03`–`L01-1-04` — Nhóm mục tiêu.** Đã giữ số thứ tự liên tục và bổ sung khoảng trắng, đường kẻ để thể hiện cấu trúc của chín mục tiêu.
- **`L01-1-05` — Sơ đồ nội dung.** Đã bổ sung đủ sáu dòng nhu cầu và đường nối liên tục. Sinh viên có thể đọc được chức năng của từng mạch.
- **`L01-1-07` — Vấn đề trung tâm.** Giữ đúng câu hỏi và hình bàn cờ ban đầu. Cách xử lý phù hợp với NT11.

### 2.2. Những đề xuất mới thực hiện một phần

**`L01-1-06` — Vai trò của nước đáp của O.**

Bản sửa đã cho thấy O có nhiều cách trả lời. Tuy nhiên, cả hai diễn biến được minh họa đều kết thúc bằng chiến thắng của X. Sinh viên thấy O ảnh hưởng đến *cách X thắng*, nhưng chưa thấy O có thể ảnh hưởng đến *việc X thắng hay thua*.

Đây là phần quan trọng trong đề xuất cũ chưa được thực hiện trọn vẹn.

**`L01-1-02`–`L01-1-06` — Công dụng của kỳ vọng.**

Phần trình bày toán học đã được sửa tốt. Phần nối đại lượng ngẫu nhiên với ví dụ cờ vẫn còn thiếu. Hai công thức dễ đọc hơn, nhưng sinh viên chưa biết vì sao cần sử dụng chúng.

**`L01-1-06`–`L01-1-07` — Chuyển từ chơi cờ sang học từ tương tác.**

Hình mới đã tạo tiền đề tốt hơn cho việc phân biệt X và O. Nhu cầu thu nhận dữ liệu từ những lần lựa chọn vẫn chưa xuất hiện rõ trên mặt trang.

### 2.3. Những đề xuất chưa thể kiểm chứng

- Việc dùng lại cách nhấn điều kiện tại `L01-4-06`–`L01-4-07` nằm ngoài storyboard mạch 1 được cung cấp.
- Tổng thời gian vẫn là 9 phút, nhưng chưa có phân bổ cho từng trang và từng lần hiện hình tại `L01-1-06`.
- Chưa thể kiểm tra độ đọc được của SVG và mật độ thực tế sau khi dựng HTML.

Không tính các nội dung chưa thể kiểm chứng thành điểm trừ.

---

## 3. Những chỗ cần sửa trước hết

### 3.1. `L01-1-06` — Cho thấy cùng một lựa chọn có thể dẫn tới thắng hoặc thua

**Tiêu chí bị trừ — Ý đồ của mạch, Hiểu trực quan thuật toán, Mạch dẫn dắt, Từ lý thuyết đến thuật toán.**

Đây là đề xuất ưu tiên cao nhất.

Trong `storyboard-chung.md`, mục 2 xác định đầu ra của mạch 1 gồm bốn nước ở \(p\), kết quả đến sau cả chuỗi và phụ thuộc vào O.

Trong `ghi-chu.md`, cuối mục 1.2, nhu cầu tách phần X điều khiển khỏi phần X chỉ nhận kết quả xuất phát từ việc chưa biết cách đối thủ chơi.

Mặt trang hiện tại thể hiện tốt hai ý đầu. Ý cuối chưa đủ rõ.

Một sinh viên có thể kết thúc trang này với suy nghĩ hợp lý:

> Em đã biết đi ô 9 thì có thể thắng. Vậy bài toán còn gì cần học?

Để trả lời, nên cho sinh viên quan sát một lựa chọn mà hệ quả của nó thực sự phụ thuộc vào O.

#### Đề xuất bổ sung một lớp hình trên chính bàn cờ hiện có

Giữ các lớp phân tích nước 9. Sau khi hoàn thành hai cách chặn, đưa bàn cờ trở về \(p\), rồi hiện một lớp đối chiếu.

- **Hình chung.** X vừa đi ô 4. Khoanh ô 6 mà X đang hướng tới và ô 9 mà O có thể dùng để thắng.
- **Nhánh trên.** O đi ô 9, hoàn thành hàng 7–8–9. Nhãn “O thắng”.
- **Nhánh dưới.** O đi ô 1, X đi ô 6, hoàn thành hàng 4–5–6. Nhãn “X thắng”.
- **Điểm nhấn.** Nước X đi ô 4 xuất hiện đúng cùng vị trí ở cả hai nhánh. Nước đáp của O được khoanh bằng nét khác.

Hai diễn biến này đều đúng với thế cờ chung. Nhánh thứ hai còn chuẩn bị trực tiếp cho ván X 4, O 1, X 6 tại `L01-2-05`.

Không cần tính xác suất và không cần dựng lại cây trò chơi đầy đủ.

#### Đề xuất phần chữ

Giữ ba dòng hiện có:

> - X phải chọn nhiều lần.
> - Mỗi nước đổi lựa chọn sau.
> - Cuối ván mới biết kết quả.

Trong hình phân tích nước 9, dùng nhãn ngắn “O chặn tối đa một”.

Sau khi chuyển sang hai nhánh của nước 4, hiện câu kết:

> X chưa biết O sẽ đáp thế nào.

Phần chữ ngoài nhãn hình khoảng 25 âm tiết, phù hợp trần 30.

**Lợi ích sư phạm.** Sinh viên tự nhận ra ba điều khác nhau.

- X kiểm soát nước mình đi.
- X phải chờ quan sát nước đối thủ.
- Đánh giá một lựa chọn cần xét các diễn biến có thể xảy ra sau đó.

Đây chính là điểm xuất phát tự nhiên cho tác tử, môi trường, mô hình và kỳ vọng.

### 3.2. `L01-1-02` — Gắn hai công thức với một đại lượng có nghĩa trong ván cờ

**Tiêu chí bị trừ — Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.**

Bản sửa đã giải quyết được khó khăn về bố cục. Khó khăn về ý nghĩa vẫn còn.

Hai câu sau diễn đạt hai mức hiểu rất khác nhau của sinh viên.

> Em biết cách tính một trung bình có điều kiện.

> Em biết vì sao cần tính điểm trung bình khi đã biết mình đang ở thế cờ nào.

Mạch mở đầu hiện mới giúp sinh viên chắc chắn đạt mức thứ nhất.

#### Đề xuất mặt trang

Giữ nguyên hai công thức và cách hiện dần. Thay dòng giải thích trước công thức thứ hai bằng một ví dụ cụ thể.

> **Nhắc lại:** Kỳ vọng là trung bình theo xác suất.
>
> \[
> \mathbb E[X]=\sum_x x\,\Pr(X=x).
> \]
>
> Lấy trung bình điểm \(X\) khi biết thế cờ \(Y=y\).
>
> \[
> \mathbb E[X\mid Y=y]=\sum_x x\,\Pr(X=x\mid Y=y).
> \]
>
> Nhãn của học có giám sát là đầu ra đúng.
>
> **Ký hiệu:** Hành động tại \(t=0,1,\dots\), phản hồi tại \(t+1\).

Phần chữ khoảng 40 âm tiết, bốn ký hiệu nội dòng và hai công thức hiển thị. Hai vị trí điều kiện vẫn được gạch dưới như bản hiện tại.

Khi dựng, cần phân biệt rõ biến ngẫu nhiên \(X\) viết nghiêng trong công thức với quân X viết đứng trong hình bàn cờ.

#### Nối lại ở `L01-4-06`–`L01-4-07`

Đến cụm hàm giá trị, nên dùng lại cách gạch dưới điều kiện để sinh viên nhận ra sự tương ứng:

- Đại lượng cần lấy trung bình là lợi tức.
- Thông tin đã biết là trạng thái hiện tại.
- Cách chơi của X và luật môi trường xác định xác suất các diễn biến.
- Kết quả dùng để đánh giá trạng thái dưới một chính sách.

Dòng thay số tại \(q\) trong Ví dụ 01.7 của `ghi-chu.md` đã cung cấp đúng phép tính cần thiết. Không cần chuyển phép tính này lên mạch mở đầu.

### 3.3. `L01-1-06`–`L01-1-07` — Làm rõ lý do cần học từ tương tác

**Tiêu chí bị trừ — Ý đồ của mạch, Mạch dẫn dắt, Từ lý thuyết đến thuật toán.**

Ba đặc điểm của quyết định tuần tự giúp sinh viên hiểu bài toán. Tuy nhiên, việc một bài toán có nhiều quyết định liên tiếp chưa tự giải thích vì sao cần Học tăng cường.

`ghi-chu.md`, mục 1, còn có một ý quan trọng là dữ liệu dùng để học được sinh ra từ chính những quyết định đã thực hiện.

Sau khi bổ sung đối chiếu hai diễn biến ở mục 3.1, có thể dùng câu kết sau tại `L01-1-06` thay cho câu kết đề xuất ở mục đó:

> X học cách chọn nước từ các ván đã chơi.

Trong hình, đặt nhãn “Chưa biết nước đáp” tại điểm phân nhánh của O.

Ba dòng đặc điểm và câu kết mới có tổng khoảng 27 âm tiết. Các nhãn ngắn nằm trong hình.

Khi đó, sinh viên có thể kể lại khá tự nhiên:

> Em chọn một nước, quan sát đối thủ trả lời và biết kết quả sau đó. Những lần chơi như vậy cho em dữ liệu để học cách lựa chọn.

Giữ nguyên `L01-1-07`. Trang này đã làm đúng nhiệm vụ đặt câu hỏi trung tâm. Phần chuẩn bị cho câu hỏi cần hoàn thành tại `L01-1-06`.

---

## 4. Những tinh chỉnh về trực quan hóa và độ chặt chẽ

### 4.1. `L01-1-06` — Hoàn thiện lập luận về nước 9

**Tiêu chí bị trừ — Cân bằng trực giác–chứng minh.**

Câu hiện tại:

> X đi 9: O chỉ chặn được một đường.

Về ý nghĩa thông thường, câu này dễ hiểu. Tuy nhiên, sau X đi 9, O có ba nước hợp lệ là 1, 4 và 6. Nếu O đi 4 thì không chặn được đường nào.

Nên diễn đạt rõ giới hạn:

> X đi 9, O chặn được nhiều nhất một đường.

Hoặc dùng nhãn ngắn trên hình như đề xuất ở mục 3.1.

Bổ sung nhãn “Mỗi nước một quân” trên hình nền. Luật này giải thích trực tiếp vì sao hai ô cần chặn khác nhau tạo thành lợi thế quyết định.

Không cần thêm một nhánh đầy đủ cho O đi 4. Hai vòng tròn rỗng tại ô 1 và ô 6 đã đủ để sinh viên suy luận trường hợp đó.

### 4.2. `L01-1-06` — Tránh để hình nhỏ làm mất khả năng so sánh

**Tiêu chí bị trừ — Trực quan hóa.**

Storyboard quy định bàn cờ rộng 340 px ở cột trái, đồng thời lớp cuối có thêm một hình nhỏ bên cạnh. Đây là điểm cần kiểm tra khi dựng.

Nếu cả hai bàn cờ bị ép vào cùng vùng rộng 340 px, sinh viên ngồi xa có thể khó nhận ra ô nào vừa được chặn và ô nào tạo đường thắng.

Đề xuất bố cục theo từng lần hiện:

- Khi giới thiệu thế cờ và phi ví dụ, dùng một bàn cờ lớn.
- Khi so sánh hai cách chặn, thay vùng chữ đã đọc bằng bàn cờ thứ hai có kích thước tương đương.
- Giữ vị trí các ô và hướng bàn cờ giống nhau.
- Dùng nét đứt cho nguy cơ, vòng rỗng cho cơ hội, nét liền cho đường đã thắng.
- Mỗi lần chuyển diễn biến, xóa các quân và đường dự báo không còn phù hợp.

Đặc biệt, quân O mờ ở ô 9 phải biến mất trước khi quân X thật xuất hiện tại chính ô đó.

Đây là rủi ro của phương án bố cục hiện tại. Độ đọc thực tế cần được kiểm tra khi có SVG.

### 4.3. `L01-1-03` — Làm rõ chữ “ngược”

**Tiêu chí bị trừ — Hiểu trực quan thuật toán.**

Dòng hiện tại:

> Tính lợi tức ngược trên một lượt.

Sinh viên chưa biết lợi tức có thể hiểu “lợi tức ngược” là tên một loại lợi tức.

Đề xuất:

> Tính lợi tức từ cuối lượt về đầu.

Cách viết này cho biết hướng tính và chuẩn bị cho trục thời gian tại `L01-3-07`. Vẫn nằm trong giới hạn độ dài một mục tiêu.

### 4.4. `L01-1-03` — Gắn giá trị với chính sách

**Tiêu chí bị trừ — Từ lý thuyết đến thuật toán.**

Dòng hiện tại đã tốt hơn bản trước:

> Tính giá trị trạng thái bằng liệt kê diễn biến.

Tuy nhiên, điều kiện quan trọng của khái niệm giá trị trong `ghi-chu.md`, Định nghĩa 01.13, là phải gắn với một chính sách.

Có thể làm rõ ngay trong mục tiêu:

> Tính giá trị trạng thái dưới một chính sách bằng liệt kê.

Dòng này có 12 âm tiết. Nó còn tạo quan hệ trực tiếp giữa mục tiêu 4 và mục tiêu 5.

### 4.5. `L01-1-05` — Làm rõ nhu cầu của mạch giả thuyết phần thưởng

**Tiêu chí bị trừ — Từ lý thuyết đến thuật toán.**

Dòng “biểu diễn mục tiêu” đã đúng hướng, nhưng thiên về tên công việc. Điểm đặc sắc của mạch 6 nằm ở việc kiểm tra liệu phần thưởng có diễn đạt được mục tiêu mong muốn hay không.

Có thể thay bằng:

> Kiểm khả năng biểu diễn

Nhãn này có năm âm tiết, giữ nguyên cấu trúc sơ đồ.

Khi đặt dưới tên mạch “Giả thuyết phần thưởng và các phần của học phần”, nó chuẩn bị tốt hơn cho mục tiêu phân biệt hai dạng thất bại tại `L01-1-04`.

---

## 5. Kiểm tra khung trình bày khái niệm

Trong mạch mở đầu, khái niệm được triển khai thực sự là bài toán quyết định tuần tự tại `L01-1-06`.

- **Định nghĩa — Đạt.** Ba đặc điểm đủ để sinh viên mô tả bài toán theo phạm vi của bài giảng.
- **Ví dụ — Tốt.** Thế cờ \(p\) cho phép nhận diện từng đặc điểm bằng quan sát trực tiếp.
- **Phi ví dụ — Tốt.** Nhiệm vụ đếm ô trống có cùng dữ kiện nhưng thiếu yêu cầu lựa chọn hành động. Lý do loại trừ đã có trên hình.
- **Tính chất — Khá tốt.** Hình nước 9 cho thấy một lựa chọn làm thay đổi các cơ hội về sau. Còn thiếu minh họa một lựa chọn có thể cho kết quả khác nhau tùy đối thủ.
- **Phân biệt — Đạt.** Sinh viên có thể phân biệt nhiệm vụ quan sát tĩnh với nhiệm vụ quyết định tuần tự.
- **Câu hỏi — Đạt.** `L01-1-07` có đúng một hộp câu hỏi trung tâm.

Không yêu cầu triển khai lại tám khái niệm tại các trang mục tiêu. Theo `storyboard-chung.md`, mục 1.6, các cụm định nghĩa, ví dụ, phi ví dụ và tính chất đã được dành cho mạch 2–4.

Tương tự, việc nhắc nhãn tại `L01-1-02` thuộc kiến thức tiên quyết. Phần phân biệt nhãn với phần thưởng có vị trí phù hợp tại `L01-2-08`–`L01-2-10`. Không trừ điểm vì chưa triển khai đầy đủ tại đây.

## 6. Kiểm tra mạch dẫn dắt và trình tự

**Không phát hiện trang nào đi sai trình tự bắt buộc của mạch mở đầu.**

- `L01-1-01` → `L01-1-02` đúng khung bìa và tiên quyết.
- `L01-1-02` → `L01-1-03` đúng thứ tự, còn thiếu liên hệ giữa kỳ vọng và mục tiêu tính giá trị.
- `L01-1-03` → `L01-1-04` hợp lý, danh sách liên tục và được phân nhóm.
- `L01-1-04` → `L01-1-05` tốt hơn rõ rệt nhờ sáu dòng nhu cầu.
- `L01-1-05` → `L01-1-06` phù hợp với việc chuyển từ bản đồ bài học sang bài toán cụ thể.
- `L01-1-06` → `L01-1-07` vẫn là chỗ chuyển yếu nhất, do nhu cầu học từ những lần tương tác chưa hiện rõ.
- `L01-1-07` → `L01-2-01` có liên hệ tốt theo câu mở đầu được ghi trong `storyboard-chung.md`, mục 2.

Điểm trừ của **Mạch dẫn dắt** nằm ở lý do chuyển giữa các nội dung tại `L01-1-02`–`L01-1-03` và `L01-1-06`–`L01-1-07`. Không cần đảo trang.

Ứng dụng thực tế có nguồn được dành cho các bảng liên hệ và mạch 5 theo cấu trúc riêng của Bài 01. Không tính đây là thiếu bước của mạch mở đầu.

## 7. Từ khái niệm đến bài toán con

Theo cách chấm dành cho Bài 01, cần xem sinh viên có nhận ra nhu cầu nào dẫn tới từng nhóm khái niệm hay không.

Sơ đồ `L01-1-05` đã tiến bộ đáng kể. Để đánh giá hiệu quả của nó, có thể thử nối từng quan sát tại `L01-1-06` với nội dung tiếp theo.

- **X chọn nước, O đáp lại** → Phần nào do người ra quyết định điều khiển, phần nào thuộc môi trường? `L01-2-01`–`L01-2-07`.
- **Kết quả xuất hiện sau chuỗi hành động** → Tín hiệu nhận được sau mỗi hành động khác với kết quả tích lũy thế nào? `L01-2-08`–`L01-3-07`.
- **X phải chọn trước khi biết kết quả** → Dùng quy tắc nào để lựa chọn và đánh giá tình huống trước khi chơi? `L01-4-01`–`L01-4-08`.
- **O có nhiều cách trả lời** → Muốn đánh giá trước các lựa chọn thì cần dự báo điều gì? `L01-4-09`–`L01-4-12`.
- **Một ván cờ có thể mô tả bằng các thành phần chung** → Có thể dùng cùng khung để mô tả hệ thống thực tế nào? `L01-5-01`–`L01-5-02`.
- **Mục tiêu thắng cần được biểu diễn bằng tín hiệu học** → Cách đặt phần thưởng có bảo toàn mục tiêu mong muốn không? `L01-6-01`–`L01-6-06`.

Bốn liên hệ đầu là phần sinh viên nên bắt đầu cảm nhận được ngay trong mạch mở đầu. Hai liên hệ cuối có thể dừng ở mức định hướng trên sơ đồ.

Không cần đưa toàn bộ các câu hỏi trên lên mặt trang. Việc bổ sung hai diễn biến sau nước 4 tại `L01-1-06` sẽ giúp sinh viên tự hình thành phần lớn những câu hỏi quan trọng nhất.

## 8. Ưu tiên chỉnh sửa trước khi dựng

1. **`L01-1-06`** — Thêm đối chiếu X 4, O 9 với X 4, O 1, X 6. Đây là thay đổi có lợi nhất cho nhiều tiêu chí cùng lúc.
2. **`L01-1-02`** — Gắn kỳ vọng có điều kiện với điểm số và thế cờ.
3. **`L01-1-06`** — Làm rõ mỗi nước chỉ đặt một quân, O chặn được nhiều nhất một đường và X có thể học từ những ván đã chơi.
4. **`L01-1-03`** — Làm rõ hướng tính lợi tức và điều kiện chính sách của giá trị.
5. **`L01-1-05`** — Tinh chỉnh nhãn nhu cầu của mạch 6.

Giữ nguyên 7 trang và 9 phút. Nên tiếp tục dành khoảng 4 phút cho `L01-1-06`, với những khoảng dừng trước khi mở đáp án trên hình.

Các đề xuất đều dùng lại ví dụ chung, không tăng tổng số trang của deck đang ở trần 72. Số âm tiết nêu trong báo cáo là ước tính theo quy tắc được cung cấp, chưa được xác nhận bằng `deck_lint.py` trên deck đã dựng.

## 9. Câu hỏi cho tác giả

Không có điểm trừ nào cần sửa bằng cách vi phạm luật cố định của học phần.

Không trừ điểm vì bìa thiếu dòng luận điểm, trang vấn đề trung tâm chưa có câu trả lời, hoặc Bài 01 không có thuật toán và các nội dung đi kèm thuật toán.

## 10. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. Sinh viên kể lại được vấn đề và khó khăn của quyết định tuần tự, còn phải tự nối với nhu cầu học từ tương tác ở `L01-1-06`–`L01-1-07`. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9. Đã kể được khái niệm, ví dụ, phi ví dụ và lý do chọn ô 9, còn thiếu đối chiếu kết quả phụ thuộc vào O tại `L01-1-06`. |
| Mạch dẫn dắt | 8,5 | Mốc 8–9. Trình tự đúng, sơ đồ nhu cầu đã cải thiện đáng kể, còn khoảng chuyển từ giải thế cờ sang bài toán học tại `L01-1-06`–`L01-1-07`. |
| Trực quan hóa | 8,5 | Mốc 8–9. Hai kỳ vọng, sơ đồ nội dung và diễn biến bàn cờ đều được trực quan hóa, còn cần làm rõ so sánh các kết cục và bố cục hai bàn cờ tại `L01-1-06`. |
| Liên kết ví dụ–toán | 7,5 | Mốc 7–8. Hai công thức tại `L01-1-02` đã dễ đối chiếu, nhưng đại lượng, điều kiện và công dụng của kỳ vọng chưa gắn với ván cờ. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8–9. Hai cách chặn tại `L01-1-06` tạo được lập luận trực quan thuyết phục, còn cần làm rõ giới hạn một quân mỗi nước và trường hợp O không chặn. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. Các nhu cầu đã xuất hiện tại `L01-1-03`–`L01-1-05`, còn thiếu liên hệ trực tiếp từ sự bất định của nước đáp tới nhu cầu đánh giá, dự báo và học tại `L01-1-06`. |
