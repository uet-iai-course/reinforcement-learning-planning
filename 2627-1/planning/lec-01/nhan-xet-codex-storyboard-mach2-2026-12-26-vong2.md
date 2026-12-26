# Nhận xét của Codex: storyboard mạch 2 "Tác tử, môi trường và tín hiệu học", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `dc37916` cộng thay đổi chưa commit; 15 trang (L01-2-01, L01-2-00, L01-2-05, L01-2-02, L01-2-04, L01-2-03, L01-3-04, L01-2-06, L01-2-07, L01-2-08, L01-2-09, L01-2-10, L01-2-11, L01-2-12, L01-2-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach2-2026-12-26-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,64).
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
# Nhận xét storyboard Bài 01 – Mạch 2. Tác tử, môi trường và tín hiệu học

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng mục “Mặt trang” và mô tả hình dự kiến trong `storyboard-mach.md`. Các hình SVG mới chưa có trong thư mục được gửi chấm, nên tôi đánh giá theo thiết kế đã mô tả.*

### 1.1. Ý đồ của phần này

Khi chơi Tic-tac-toe, em chọn được nước của X nhưng chỉ biết đối thủ trả lời thế nào sau khi đã đi. Em cần phân biệt phần mình quyết định được với phần tạo ra phản hồi, rồi hiểu phản hồi ấy cho biết điều gì về quyết định của mình. Mạch đi từ việc phân ranh giới tác tử và môi trường, qua cách ghi lại một ván cờ, tới phát hiện rằng hai nước cùng nhận phần thưởng bằng không vẫn có thể dẫn đến hai kết cục khác nhau.

### 1.2. Các khái niệm và cách chúng hoạt động

Mạch này không có thuật toán. Quy trình em có thể thực hiện là phân tích một tình huống thành các thành phần của vòng tương tác và nhận dạng tín hiệu học.

#### Tác tử — `L01-2-01` đến `L01-2-03`

- **Định nghĩa.** Tác tử là bộ phận nhận quan sát và chọn hành động hợp lệ.
- **Ví dụ.** X chọn một ô trống. Chương trình robot chọn một lệnh.
- **Phi ví dụ.** O cũng chọn nước, nhưng X không quyết định được nước của O. Bánh xe quay và cảm biến báo kết quả cũng nằm ngoài quyền quyết định của chương trình.
- **Tính chất.** Ranh giới tác tử có thể nằm bên trong thân robot.

Em hiểu rằng phải xác định ai đang ra quyết định trước khi phân chia hệ thống. Sau khi biết X được chọn những ô nào, em vẫn cần một quy tắc để chọn giữa các ô đó.

#### Môi trường và vòng tương tác — `L01-2-04`, `L01-2-05`, `L01-2-07`

Môi trường gồm những gì nằm ngoài tác tử và trả phản hồi theo luật.

Em kể lại được ván cờ như sau.

1. X nhìn thấy bàn cờ ban đầu, có bốn ô trống và chọn ô 4.
2. O trả lời ở ô 1. X nhận phần thưởng bằng không và thấy bàn cờ mới, còn hai ô trống.
3. X chọn ô 6, hoàn thành hàng ngang 4–5–6.
4. X nhận phần thưởng bằng một và ván kết thúc.

Có ba nước cờ nhưng chỉ có hai lần X ra quyết định. Vì thế em ghi hai bước tương tác. Nước của O đã được tính vào phản hồi sau quyết định đầu tiên.

- **Ví dụ.** Bàn cờ và đối thủ thuộc môi trường của X.
- **Phi ví dụ.** Sổ ghi mà X tự sửa thuộc tác tử vì X có quyền thay đổi nó.
- **Phân loại.** Trong ví dụ cờ, O chọn đều nên phản hồi có tính ngẫu nhiên. Robot có luật tất định. Hai hệ thống còn khác nhau về mức độ quan sát.

Em đọc được các phần thưởng trên hình. Quy tắc chung sinh ra những số đó tại thời điểm đọc `L01-2-05` thì **không rút ra được từ trang chiếu** `L01-2-04`, `L01-2-05`. Mãi đến tình huống (c) của `L01-2-13` em mới thấy quy tắc thắng nhận một, các trường hợp khác nhận không.

#### Trạng thái và quan sát — `L01-2-06`, `L01-2-07`

Trạng thái là cấu hình mà luật môi trường sử dụng. Quan sát là phần thông tin tác tử nhận được.

X thấy cả bàn cờ. Robot chỉ thấy một ô. Ở ba ô đầu, robot đều thấy sạch, mặc dù cần lần lượt ba, hai và một lần sang phải để đến ô rác.

Vì thế, chữ “sạch” là một quan sát nhưng chưa đủ để xác định trạng thái. Vị trí thực của robot là một phần trạng thái mà cảm biến chưa cho biết.

Em hiểu một môi trường có thể có luật tất định mà tác tử vẫn chỉ quan sát được một phần.

Tuy nhiên, có hai điều em chưa kể lại chắc chắn.

- `L01-2-06` — “Số bước” trong trạng thái đếm số lệnh đã thực hiện hay số bước còn lại, và luật sử dụng nó chính xác thế nào thì **không rút ra được từ trang chiếu**.
- `L01-2-06` — Một quy tắc chọn hành động cụ thể nào sẽ không thực hiện được khi chỉ thấy “sạch” thì **không rút ra được từ trang chiếu**. Em biết mình thiếu thông tin vị trí, nhưng chưa thấy hậu quả đối với việc chọn lệnh.

#### Tín hiệu học — `L01-2-08` đến `L01-2-10`

Tín hiệu học là thông tin người học nhận về đầu ra hay hành động của mình.

Em phân biệt được ba dạng học.

- **Học có giám sát.** Có đầu ra đúng để học theo. Chẳng hạn, ở thế cờ ban đầu, người dạy chỉ ô 9.
- **Học không giám sát.** Tìm cấu trúc trong dữ liệu không nhãn. Chẳng hạn, chia nhóm các ảnh ô sàn.
- **Học tăng cường.** Tác tử tự chọn hành động và nhận phần thưởng đánh giá hành động đã chọn.

Em thấy rõ sự khác nhau giữa hai ván.

- X đánh ô 1, O đánh ô 9, X thua.
- X đánh ô 4, O đánh ô 1, X đánh ô 6, X thắng.

Cả hai lần chọn đầu đều nhận phần thưởng bằng không. Chỉ nhìn phần thưởng đầu tiên thì em không phân biệt được kết cục hai ván, cũng không biết phải đánh ô 9.

Nước của kiện tướng có thể dùng làm nhãn khi em học bắt chước. Nó không phải phần thưởng cho quyết định của em vì người thực hiện nước đó là kiện tướng.

Khi chưa biết luật, em cần thử để thu được thông tin về hành động khác. Nếu cứ đánh ô 1, em còn không gặp được thế cờ sau khi X đánh ô 4 và O đánh ô 1.

Tuy nhiên, **một phi ví dụ của chính khái niệm tín hiệu học**, kèm lý do dữ kiện ấy không đánh giá đầu ra hoặc hành động của người đang học, thì **không rút ra được từ trang chiếu** `L01-2-08`, `L01-2-09`. Cả ba hàng trong bảng đều có thể dùng làm tín hiệu học.

#### Liên hệ thực tế và kiểm tra — `L01-2-11` đến `L01-2-13`

Em nhận ra cùng một cách phân tích có thể áp dụng cho mô hình ngôn ngữ, chương trình chơi backgammon và chương trình chơi cờ vây.

Trong InstructGPT, mô hình ngôn ngữ là tác tử, còn mô hình chấm thuộc môi trường. AlphaGo có thể học từ nhãn trước rồi học từ phần thưởng.

Em chọn C ở câu hỏi robot vì chương trình chỉ chọn lệnh, không quyết định được số đo của cảm biến hay luật môi trường.

Ở bài tập cuối, em có thể phân loại cả bốn tình huống. Trường hợp sinh viên tự chọn cách học rồi cuối kỳ mới nhận điểm giống trường hợp người chơi chỉ biết kết quả sau một chuỗi lựa chọn.

### 1.3. Các công thức và ký hiệu chính

#### Dãy tương tác — `L01-2-02`, `L01-2-04`, `L01-2-05`

\[
O_0,\ A_0,\ R_1,\ O_1,\ A_1,\ R_2,\ldots
\]

Em đọc được ý nghĩa từng thành phần.

- \(O_t\) là thông tin X nhận trước khi chọn nước.
- \(A_t\) là hành động hợp lệ mà X chọn.
- \(R_{t+1}\) là phần thưởng nhận sau hành động ấy.
- \(O_{t+1}\) là thông tin mới để X sử dụng cho quyết định tiếp theo.

Thay bằng dữ kiện của ván cờ, em được

\[
\underbrace{p,\ 4,\ 0}_{\text{lần chọn đầu}}
\qquad
\underbrace{q,\ 6,\ 1}_{\text{lần chọn sau}}.
\]

Thế cờ \(p\) là quan sát ban đầu. Thế cờ \(q\) là kết quả sau khi X đánh ô 4 và O trả lời ô 1. Số 6 là hành động tiếp theo của X.

\(T=2\) vì ván kết thúc sau hai lần X chọn. Em dùng dãy này để biết tác tử đã thấy gì, quyết định gì và nhận được gì sau mỗi quyết định.

#### Trạng thái robot — `L01-2-06`

\[
S_t=(\text{vị trí},\ \text{rác ô 4},\ \text{số bước}).
\]

Thành phần đầu cho biết robot đang ở đâu. Thành phần thứ hai cho biết tình trạng rác ở ô 4. Thành phần cuối liên quan đến giới hạn bốn lệnh ghi trên hình.

Hình đã giúp em phân biệt khoảng cách đến ô rác với giới hạn số lệnh. Tuy nhiên, cách xác định thành phần cuối tại một thời điểm cụ thể và sử dụng nó để quyết định khi nào phải dừng thì **không rút ra được từ trang chiếu** `L01-2-06`.

#### Luật của đối thủ — `L01-2-07`

Em hiểu \(\sigma\) là cách O chọn đều giữa các nước có thể đi. Đây là nguồn ngẫu nhiên trong ví dụ cờ. Em chưa cần tính xác suất cụ thể ở phần này.

---

## 2. Đánh giá chung sau chỉnh sửa

**Bản sửa đã giải quyết phần lớn những vướng mắc quan trọng của vòng trước.** Đặc biệt, ván cờ ở `L01-2-05` và hai kết cục ở `L01-2-08` hiện tạo thành một chuỗi minh họa có sức giải thích tốt.

Sinh viên có thể tự đi đến ba nhận xét quan trọng.

- Một bước tương tác được đếm theo quyết định của tác tử.
- Quan sát có thể không đủ để xác định trạng thái.
- Phần thưởng của một bước có thể chưa cho biết kết quả của cả chuỗi quyết định.

Điểm còn thiếu tập trung ở **ý nghĩa của một số dữ kiện và hệ quả của chúng đối với việc ra quyết định**. Phần lớn có thể sửa bằng cách thay vài chữ hoặc điều chỉnh thứ tự hiện dần.

Tôi đề nghị giữ nguyên 14 trang, 23 phút. Toàn bài đã đạt trần 72 trang.

## 3. Đối chiếu từng đề xuất của lần nhận xét trước

### 3.1. Rút gọn sơ đồ neo — Đã thực hiện tốt

**Trang `L01-2-01`, `L01-2-04`.**

Đề xuất trước yêu cầu ẩn chính sách, giá trị, mô hình và lợi tức trong lần đầu giới thiệu vòng tương tác.

Storyboard mới đã chuyển sang `vong-tuong-tac-don-deck-base.svg`, giữ bố cục hai khối và chỉ hiện các thành phần cần thiết. Chiều rộng hình ở `L01-2-04` cũng tăng từ 560 lên 620 px.

Đây là thay đổi đúng hướng. Sinh viên có thể tập trung vào quyền quyết định và chiều đi của thông tin.

Điểm trừ cũ về việc đưa quá nhiều công thức chưa học lên sơ đồ đã được giải quyết ở mức thiết kế.

### 3.2. Làm chính xác ranh giới quyền điều khiển — Đã thực hiện tốt

**Trang `L01-2-01`, `L01-2-02`, `L01-2-03`, `L01-2-05`, `L01-2-12`.**

Các sửa đổi chính đều đã có.

- Câu mở dùng “rồi mới thấy O trả lời”.
- Định nghĩa bổ sung hành động hợp lệ.
- Bảng phân biệt quyền chọn lệnh với kết quả vật lý.
- Phi ví dụ sổ ghi nêu rõ X tự sửa được.
- Lời giải trắc nghiệm đã có căn cứ.

Cụm tác tử hiện có thể dùng làm mẫu cho các cụm khái niệm khác trong bài. Ví dụ và phi ví dụ cùng kiểm tra một thuộc tính quyết định.

### 3.3. Đồng bộ thời điểm và dãy thay số — Đã thực hiện rất tốt

**Trang `L01-2-04`, `L01-2-05`.**

Ba nhịp quan sát, hành động, phản hồi đã được mô tả đúng theo đề xuất trước. Việc đổi nhãn quan sát ở nhịp cuối giải quyết được nguy cơ đọc sai chỉ số thời gian.

Ở `L01-2-05`, tác giả còn thay bảng bằng các bàn cờ nối trực tiếp với hai bộ ba dữ kiện. Tôi đánh giá phương án này tốt hơn phương án giữ bảng được đề xuất lần trước, vì sinh viên có thể nhìn thấy ngay nguyên nhân xuất hiện của \(q\).

Ngoặc chung cho X 4 và O 1 cũng giúp giải thích trực quan tại sao O không có một hành động riêng trong dãy của X.

### 3.4. Giải thích trạng thái robot — Đã thực hiện phần lớn

**Trang `L01-2-06`.**

Đã có đủ các thay đổi về hình.

- Ba nhãn khoảng cách được đổi thành số lần sang phải.
- Có giới hạn tối đa bốn lệnh.
- Ba quan sát sạch được gom bằng ngoặc.
- Có kết luận “chưa biết vị trí”.

Điểm còn thiếu là thành phần thời gian vẫn ghi “số bước”. Đề xuất trước ghi rõ “số bước đã đi” và đưa bộ ba xuống công thức hiển thị. Hai chi tiết này đáng được giữ lại.

### 3.5. Đặt hai kết cục cạnh hai phần thưởng bằng không — Đã thực hiện rất tốt

**Trang `L01-2-08`.**

Đây là thay đổi có giá trị sư phạm lớn nhất của bản sửa.

Hai dải diễn biến, hai số không căn thẳng và hai kết cục trái ngược đủ để sinh viên tự phát hiện giới hạn của phần thưởng tức thời.

Thiết kế còn tạo được đầu vào tự nhiên cho `L01-3-01`. Không cần đưa công thức lợi tức vào mạch này.

### 3.6. Phân biệt nhãn với phần thưởng — Đã thực hiện tốt, còn thiếu một trường hợp

**Trang `L01-2-08`, `L01-2-09`.**

Tiêu đề mới “Phần thưởng và nhãn ở thế cờ \(p\)” phù hợp với nội dung bảng. Ba cột “Dữ kiện”, “Vai trò”, “Vì sao” giúp sinh viên trả lời bằng thuộc tính.

Việc bổ sung “tìm cấu trúc” cũng giúp phân biệt học không giám sát với Học tăng cường.

Tuy nhiên, đề xuất dùng kết quả ván riêng của kiện tướng để kiểm tra giới hạn của khái niệm tín hiệu học chưa được thực hiện. Chi tiết này vẫn xuất hiện trong bảng khái niệm của `storyboard-chung.md`, mục 1.6.

### 3.7. Thu hẹp phát biểu trong bảng so sánh — Đã thực hiện tốt

**Trang `L01-2-10`.**

Cả ba sửa đổi về nội dung đều đã có.

- “Sẵn có” thay cho khẳng định mọi phản hồi giám sát đều đến ngay.
- “Biết đầu ra đúng” làm rõ vai trò của nhãn.
- “Thử khi chưa biết luật” bổ sung điều kiện cho nhu cầu thử.

Ví dụ luôn đánh ô 1 thì không gặp \(q\) được giữ lại. Đây vẫn là minh chứng tốt nhất trong mạch về việc hành động quyết định dữ liệu tương lai.

### 3.8. Trình tự khái niệm, liên hệ và kiểm tra — Đã thực hiện gần đầy đủ

**Trang `L01-2-04` đến `L01-2-13`.**

Phi ví dụ sổ ghi đã được chuyển lên `L01-2-05`, trước phần phân loại. Nguồn ngẫu nhiên của O được giải thích tại `L01-2-07`.

Hai ván ở `L01-2-08` đã xuất hiện trước hình ba dạng học. Đây là cải thiện rõ rệt về trình tự đặt vấn đề.

Bộ chấm InstructGPT, lời giải câu hỏi robot và hành động tự chọn cách học ở bài tập cuối đều đã được sửa.

Còn một điểm về thứ tự phân loại tín hiệu học, phân tích ở mục 4.3 dưới đây.

---

## 4. Những chỗ còn cần sửa trước khi dựng trang chiếu

### 4.1. Cho sinh viên tự giải thích được cả ba thành phần trạng thái robot

**Trang `L01-2-06`.**
**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Trực quan hóa, Cân bằng trực giác–chứng minh.**

Đây là ưu tiên chỉnh sửa cao nhất.

Hình hiện giải thích tốt sự khác nhau giữa vị trí và quan sát. Thành phần thời gian vẫn đòi sinh viên tự nối hai thông tin nằm ở hai nơi trên trang.

Theo Định nghĩa 01.3 và Ví dụ 01.2 của `ghi-chu.md`, luật cần số lệnh đã thực hiện để biết khi nào hết giới hạn bốn lệnh.

**Đề xuất sửa mặt trang**

Giữ hình hai môi trường hiện tại. Đưa bộ ba trạng thái thành công thức hiển thị.

\[
S_t=(\text{vị trí},\ \text{tình trạng ô 4},\ \text{số lệnh đã dùng}).
\]

Phần chữ có thể viết:

> **Định nghĩa.** Trạng thái (state) là cấu hình luật dùng. Quan sát (observation) là thông tin tác tử nhận.
> Robot dừng sau tối đa bốn lệnh.

**Đề xuất hình**

- Giữ ba nhãn “3 lần sang phải”, “2 lần sang phải”, “1 lần sang phải”.
- Giữ ngoặc nối ba ô sạch tới cùng một quan sát.
- Tại ô 1, đặt một hình nhỏ bộ đếm với nhãn “Đã dùng 0/4 lệnh”.
- Nối bộ đếm với thành phần cuối của bộ ba trạng thái.
- Giữ nhãn “Chưa biết vị trí”.

Có thể bỏ câu “Robot thấy một ô” nếu hình đã thể hiện rõ phạm vi cảm biến.

Cách này giúp sinh viên phân biệt được ba đại lượng dễ nhầm lẫn gồm vị trí hiện tại, khoảng cách tới rác và số lệnh đã sử dụng. Hình vẫn chỉ là một kết quả minh họa của ví dụ phụ.

Ngoài ra, cụm “cùng quan sát · khác trạng thái” có sáu âm tiết. Nếu được dựng thành một nhãn SVG duy nhất thì phải tính vào mật độ. Nên kiểm tra lại khi dựng hoặc rút thành “Cùng thấy sạch”.

### 4.2. Để sinh viên biết vì sao hai phần thưởng là 0 và 1

**Trang `L01-2-04`, `L01-2-05`.**
**Tiêu chí bị trừ — Liên kết ví dụ–toán, Mạch dẫn dắt.**

Ở bản mới, sinh viên đã biết mỗi số ứng với lần quyết định nào. Tuy nhiên, trước khi nhìn thấy các số, sinh viên chưa được cho quy ước chấm của ván cờ.

Đây là sự khác nhau giữa đọc được kết quả và tự xác định được kết quả từ ví dụ.

Tại `L01-2-04`, nên gắn trực tiếp tên “phần thưởng (reward)” lên mũi tên \(R_{t+1}\). Hiện định nghĩa chỉ gọi chung hai đại lượng là phản hồi.

Tại `L01-2-05`, có thể thay phần chữ bằng ba dòng ngắn, hiện theo diễn biến của hình.

> X thắng nhận 1, còn lại nhận 0.
> **Kết luận:** X chọn hai lần nên \(T=2\).
> X tự sửa sổ nên sổ thuộc tác tử.

Ý nước O thuộc phản hồi được thể hiện bằng ngoặc trên hình, kèm nhãn ngắn “Phản hồi của môi trường”.

Không cần mở rộng định nghĩa phần thưởng ở đây. Quy ước chấm chỉ là dữ kiện của ví dụ, giống như trong Ví dụ 01.3 của ghi chú.

**Một tinh chỉnh thêm cho hình:** thay hai nhãn dưới ngoặc \((1)\), \((2)\) bằng “lần chọn đầu”, “lần chọn sau”, hoặc đặt trực tiếp \(O_0,A_0,R_1\) và \(O_1,A_1,R_2\) tương ứng với hai bộ ba. Phương án sau làm rõ phép thay số và tránh nhầm lần chọn thứ nhất với chỉ số thời gian \(t=1\).

### 4.3. Hoàn thiện trình tự của cụm tín hiệu học

**Trang `L01-2-08`, `L01-2-09`, `L01-2-10`.**
**Tiêu chí bị trừ — Mạch dẫn dắt, Hiểu trực quan thuật toán.**

Bản sửa đã thực hiện đúng đề xuất trước là cho sinh viên gặp hai kết cục trước khi nhìn hình ba dạng học.

Tuy nhiên, nếu xét đầy đủ trình tự GC-RL-23 và NT-RL-19, vẫn còn hai vấn đề.

- `L01-2-08` đưa phân loại ba dạng học lên trước khi hoàn tất ví dụ và phi ví dụ ở `L01-2-09`.
- `L01-2-09` có phi ví dụ của phần thưởng nhưng chưa có phi ví dụ rõ ràng của tín hiệu học xét đối với X.

Điểm thứ hai cần phân biệt cẩn thận. Nhãn “ô 9 đúng” vẫn là tín hiệu học. Nước của kiện tướng dùng để bắt chước cũng vậy.

**Đề xuất giữ ba trang hiện có và điều chỉnh trình tự hiện dần.**

#### `L01-2-08` — Nhu cầu và định nghĩa

Giữ hai dải kết quả, căn thẳng hai số không. Sau đó hiện định nghĩa tín hiệu học.

Thay tiêu đề bằng **“Tín hiệu học từ hai ván cờ”** để phù hợp với việc đặt vấn đề.

#### `L01-2-09` — Ví dụ và phi ví dụ

Giữ bảng ba cột, bổ sung hàng thứ tư bằng cách rút gọn các ô hiện tại.

- \(R_1=0\) → phần thưởng → chấm nước X.
- “Ô 9 đúng” → nhãn → chỉ nước cần chọn.
- Nước kiện tướng → nhãn → làm mẫu cho X.
- Điểm ván riêng của kiện tướng → ngoài phản hồi của X → chấm kiện tướng.

Hàng cuối nên tô hai cụm “ván riêng” và “chấm kiện tướng”. Đây là thuộc tính khiến dữ kiện không trực tiếp đánh giá hành động của X trong tình huống đang xét.

#### `L01-2-10` — Tính chất và phân loại

Đưa hình ba dạng học sang đầu trang này. Cho hiện hình trước, sau đó chuyển sang bảng so sánh hai dạng cần phân biệt kỹ nhất.

Có thể dùng cùng một vùng trình chiếu, với bảng thay hình sau một nhịp hiện dần. Không cần đặt cả hình và bảng bốn hàng cùng lúc.

Giữ ba mục đích trong hình là “đầu ra đúng”, “tìm cấu trúc”, “chấm hành động”.

Trình tự mới sẽ là gặp vấn đề → định nghĩa → kiểm tra trên dữ kiện → phân loại và so sánh. Vẫn giữ quyết định G1 về ba trang của cụm tín hiệu học.

### 4.4. Làm rõ điều kiện của luật tất định và ngẫu nhiên

**Trang `L01-2-07`.**
**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh.**

Cụm “lệnh định kết quả” đã có ý giải thích, nhưng chưa thật chính xác. Cùng một lệnh sang phải có thể đưa robot đến những vị trí khác nhau tùy vị trí hiện tại.

Trong ghi chú, luật môi trường sử dụng cả trạng thái lẫn hành động.

Nên sửa hai ô của hàng “luật” như sau.

- **Tic-tac-toe:** “O chọn đều (\(\sigma\)), phản hồi ngẫu nhiên”.
- **Robot:** “Cùng trạng thái và lệnh, cùng kết quả”.

Có thể đặt “ngẫu nhiên” và “tất định” thành chữ đậm ở đầu hai ô.

Hàng quan sát nên giữ nguyên. Hai hàng của bảng lúc này cho sinh viên hai phép kiểm tra độc lập.

- Biết trạng thái và hành động thì kết quả có xác định duy nhất không?
- Từ quan sát hiện tại có biết đầy đủ trạng thái không?

Đây là hai câu hỏi để sinh viên sử dụng khi đọc bảng, không cần thêm hộp “Câu hỏi:” trên trang.

### 4.5. Khai thác tốt hơn hệ quả của phản hồi trễ

**Trang `L01-2-05`, `L01-2-08`, `L01-2-10`.**
**Tiêu chí bị trừ — Từ lý thuyết đến thuật toán, Mạch dẫn dắt.**

Hai kết cục ở `L01-2-08` đã chứng minh được rằng phần thưởng đầu chưa đủ để phân biệt cả hai ván. Nhưng còn một phát hiện gần với bài toán gán công hơn.

**Nước 4 tạo ra một phần của hàng thắng, dù chính nó nhận phần thưởng bằng không.**

Nếu chỉ đọc hai dải kết quả, sinh viên có thể nhớ hiện tượng trễ mà chưa nhận ra khó khăn trong việc đánh giá quyết định trước đó.

**Đề xuất hình tại `L01-2-05`**

Khi hiện bàn cờ cuối:

- Tô hàng thắng 4–5–6.
- Giữ đường viền riêng cho quân X tại ô 4, cùng kiểu với lúc X vừa đặt quân đầu tiên.
- Nối ô 4 với \(R_1=0\), ô 6 với \(R_2=1\).
- Dùng hai nhãn ngắn “Tạo hàng thắng” và “Hoàn tất hàng”.

Sinh viên sẽ nhìn thấy ngay một hành động trước có liên quan tới phần thưởng xuất hiện sau.

Ở `L01-2-10`, có thể thay ô “\(R_2=1\) ở chuyển hai” bằng “Nước 4 góp phần thắng”. Thời điểm nhận phần thưởng đã có trên hình trước.

Không cần giải bài toán gán công trong mạch này. Chỉ cần làm rõ vấn đề mà phần thưởng trễ đặt ra.

### 4.6. Chỉnh mật độ và văn phong trước khi dựng

**Trang `L01-2-05`, `L01-2-06`, `L01-2-10`.**
**Tiêu chí liên quan — Trực quan hóa, Mạch dẫn dắt.**

Có ba chi tiết biên tập đáng xử lý.

- `L01-2-05` — “Phi ví dụ:” không thuộc danh sách nhãn được phép. Giữ nguyên nội dung phản chứng và bỏ nhãn. Có thể tô cụm “X tự sửa” để thay cho lời giới thiệu.
- `L01-2-06` — Chuyển bộ ba trạng thái thành công thức hiển thị như đề xuất ở mục 4.1. Việc này cũng tạo thêm khoảng trống cho hình và định nghĩa.
- `L01-2-10` — Đếm sơ bộ theo chữ trong bảng cho kết quả khoảng 61 âm tiết, sát hoặc vượt trần 60. Có thể đổi “ai sinh dữ liệu” thành “nguồn dữ liệu”, “hành động tác tử” thành “tác tử”, “Ở thế cờ \(p\)” thành “Tại \(p\)”.

Số đếm này là ước lượng từ storyboard, chưa phải kết quả chạy `deck_lint.py` trên deck và SVG hoàn chỉnh. Tôi không tính thêm một lần trừ điểm riêng cho nguy cơ vượt trần chưa được xác nhận.

---

## 5. Từ khái niệm đến bài toán con

So với vòng trước, mạch này đã tiến bộ rõ ở tiêu chí chuyển từ khái niệm sang vấn đề cần giải. Tuy nhiên, mức độ gợi mở còn khác nhau giữa ba cụm.

### 5.1. Tác tử dẫn tới bài toán tìm quy tắc chọn hành động

**Trang `L01-2-02`, `L01-2-03`.**

Câu “X còn cần quy tắc chọn ô” đã được bổ sung đúng chỗ.

Sinh viên hiểu được rằng xác định tập hành động hợp lệ chưa đủ để quyết định hành động cụ thể.

**Bài toán con đã được mở tốt:** biểu diễn và tìm chính sách.

Nên giữ nguyên.

### 5.2. Môi trường dẫn tới dự báo phản hồi và lập kế hoạch

**Trang `L01-2-04`, `L01-2-07`.**
**Tiêu chí bị trừ — Từ lý thuyết đến thuật toán.**

Sinh viên đã thấy O chọn ngẫu nhiên. Tuy nhiên, việc biết luật của O giúp ích gì cho X vẫn phải suy luận thêm.

Có thể bổ sung một dòng sau bảng phân loại tại `L01-2-07`.

> Biết luật, X dự báo được các phản hồi.

Đây là kết luận trực tiếp từ thuộc tính vừa học. Nó mở ra hai bài toán con là lập kế hoạch khi biết luật và học luật từ dữ liệu khi chưa biết.

### 5.3. Quan sát một phần dẫn tới bài toán lựa chọn thông tin

**Trang `L01-2-06`.**
**Tiêu chí bị trừ — Từ lý thuyết đến thuật toán.**

Nhãn “chưa biết vị trí” đã làm rõ thiếu hụt thông tin. Cần thêm một minh họa ngắn về hậu quả của thiếu hụt ấy.

Có thể thay nhãn này bằng một cặp chú thích xuất hiện lần lượt ngay cạnh ngoặc gom ba ô sạch.

- “Chưa biết vị trí”.
- “Chưa nhận ra ô 3”.

Khi đó, người học nhìn thấy vì sao quy tắc dựa vào việc nhận ra ô 3 chưa thể thực hiện chỉ từ quan sát hiện tại.

**Bài toán con:** xác định thông tin nào đủ để lựa chọn hành động, kể cả khi phải sử dụng những gì đã quan sát và thực hiện trước đó.

### 5.4. Phần thưởng trễ dẫn tới đánh giá cả chuỗi và gán công

**Trang `L01-2-05`, `L01-2-08`.**

Đối chiếu hai ván hiện đã đủ sức mở bài toán đánh giá cả phần diễn biến còn lại. Đây là một trong những chỗ nối tốt nhất giữa mạch 2 và mạch 3.

Nếu bổ sung liên hệ giữa ô 4 và hàng thắng như mục 4.5, sinh viên còn tự nhận ra bài toán xác định đóng góp của những quyết định trước.

### 5.5. Phần thưởng chỉ đánh giá hành động đã chọn dẫn tới nhu cầu thăm dò

**Trang `L01-2-09`, `L01-2-10`.**

Ví dụ chưa thử ô 9 và luôn đánh ô 1 thì không gặp \(q\) đã cho thấy cả hai hạn chế.

- Thiếu thông tin về hành động chưa thử.
- Thiếu dữ liệu về những trạng thái mà cách chọn hiện tại không đưa tới.

Đây là nền tảng tốt để sau này đặt bài toán cân bằng giữa thu thập thông tin mới và tiếp tục sử dụng lựa chọn đang có kết quả tốt.

Nên giữ ví dụ này, kể cả khi phải rút chữ ở các ô khác của bảng.

---

## 6. Thứ tự ưu tiên chỉnh sửa

Nếu chỉ còn một lượt biên tập trước khi dựng trang chiếu, tôi đề nghị thực hiện theo thứ tự sau.

1. **`L01-2-06`** — Ghi rõ số lệnh đã dùng, vai trò của giới hạn bốn lệnh và hậu quả của việc chưa biết vị trí.
2. **`L01-2-04`, `L01-2-05`** — Đặt tên phần thưởng trên mũi tên, bổ sung quy ước chấm và đồng bộ từng bộ ba ký hiệu với dữ kiện.
3. **`L01-2-08` đến `L01-2-10`** — Hoàn tất phi ví dụ của tín hiệu học và đặt phân loại sau ví dụ, phi ví dụ.
4. **`L01-2-07`** — Nêu đủ điều kiện của luật tất định và lợi ích của việc biết luật.
5. **`L01-2-05`, `L01-2-10`** — Cho thấy nước 4 góp phần tạo hàng thắng dù nhận phần thưởng bằng không.
6. **`L01-2-05`, `L01-2-06`, `L01-2-10`** — Rà lại nhãn được phép và mật độ khi dựng.

Không cần thêm trang, thêm thuật toán, thêm ví dụ tính tay hay thay đổi cách tham số hóa ví dụ chung.

## 7. Câu hỏi cho tác giả

Không có điểm vướng sư phạm nào trong bản này chỉ sửa được bằng cách vi phạm luật cố định của học phần.

Có một việc quản lý nguồn từ vòng nhận xét trước chưa thể xác minh, không tính vào điểm.

- **`L01-2-13`** — Bài tập 01.2 đã được đồng bộ sang tệp bài tập của học phần chưa? Nội dung trên storyboard hiện khớp mục đích của bài tập trong `ghi-chu.md` và nên được giữ.

## 8. Bảng điểm

Điểm đánh giá bản storyboard hiện tại, trước khi áp dụng những đề xuất bổ sung trong báo cáo này. Các tiêu chí thuật toán được chấm theo nghĩa khái niệm của Bài 01. Tôi không trừ điểm vì thiếu thuật toán, chứng minh hội tụ hay nội dung ngoài phạm vi GC-RL-22.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. Hai kết cục ở `L01-2-08` đã làm rõ lý do cần phân tích tín hiệu học, nhưng lời kể còn thiếu một số căn cứ tại `L01-2-05`, `L01-2-06`. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8–9. Tự kể được vòng tương tác và phân biệt ba dạng học, còn thiếu hệ quả cụ thể của quan sát một phần ở `L01-2-06` và phi ví dụ của tín hiệu học ở `L01-2-09`. |
| Mạch dẫn dắt | 8,5 | Mốc 8–9. Trình tự cụm môi trường đã được sửa tốt, còn phân loại tín hiệu học tại `L01-2-08` đi trước khi hoàn tất ví dụ và phi ví dụ ở `L01-2-09`. |
| Trực quan hóa | 8,5 | Mốc 8–9. Sơ đồ ba nhịp, bàn cờ và hai dải kết quả mang được ý chính, còn thành phần thời gian tại `L01-2-06` chưa được gắn trực tiếp với hình. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8–9. Dãy thay số tại `L01-2-05` đã rất rõ, còn thiếu quy ước sinh phần thưởng tại chỗ và ý nghĩa đầy đủ của số bước ở `L01-2-06`. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8–9. Hai ván ở `L01-2-08` lập luận tốt về giới hạn của phần thưởng tức thời, còn căn cứ cho thành phần thời gian và luật tất định ở `L01-2-06`, `L01-2-07` cần chính xác hơn. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8–9. Nhu cầu tìm quy tắc chọn ô và thử hành động đã rõ, còn bài toán dự báo phản hồi, sử dụng thông tin thiếu và gán công tại `L01-2-05` đến `L01-2-08` cần thêm một liên hệ trực tiếp. |
