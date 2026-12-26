# Nhận xét của Codex: storyboard toàn bài "toàn bài", Bài 01 (2026-12-26)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `c2a24a2` cộng thay đổi chưa commit; 47 trang (L01-1-07, L01-2-01, L01-2-07, L01-2-11, L01-2-12, L01-6-12, L01-6-13, L01-2-08, L01-2-10, L01-3-01, L01-3-03, L01-2-13, L01-3-04, L01-3-08, L01-3-09, L01-3-10, L01-4-01, L01-4-04, L01-4-14, L01-4-15, L01-4-05, L01-4-08, L01-7-03, L01-4-09, L01-4-13, L01-5-01, L01-5-02, L01-5-03, L01-6-01, L01-6-06, L01-6-04, L01-6-10, L01-6-07, L01-6-09, L01-6-11, L01-7-01, L01-1-06, L01-2-04, L01-1-01, L01-2-00, L01-3-00, L01-4-00, L01-5-00, L01-6-00, L01-7-00, L01-2-05, L01-2-09).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 01, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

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
Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.
Mặt trang và hình dự kiến của mọi mạch (không có ghi chú diễn giả) ở `storyboard-cac-mach.md`; dùng tệp này để kể lại và chấm cả bài.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-2-07). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Bài 01 – Giới thiệu Học tăng cường

## 1. Kể lại như sinh viên

*Phần này chỉ dựa vào mục “Mặt trang” và mô tả hình dự kiến trong `storyboard-cac-mach.md`. Những gì có thể bổ sung từ ghi chú bài giảng được để dành cho phần nhận xét.*

### 1.1. Ý đồ của bài

Em phải chọn một nước cờ ngay bây giờ, nhưng kết quả còn phụ thuộc vào những nước tiếp theo và cách đối thủ chơi. Muốn học cách chọn nước tốt, em cần phân biệt phần mình điều khiển được, phản hồi mình nhận được và kết quả lâu dài của các quyết định. Bài đi từ việc mô tả một ván cờ đến cách đánh giá quy tắc chơi, rồi xét liệu cách mô tả mục tiêu bằng phần thưởng có dùng được cho những bài toán khác hay không.

### 1.2. Em hiểu từng khái niệm như thế nào?

**Mạch 1 – Mở đầu (`L01-1-06`–`L01-1-07`)**

Một bài toán quyết định tuần tự có nhiều lựa chọn liên tiếp. Lựa chọn hiện tại thay đổi những lựa chọn sau, còn kết quả có thể chỉ xuất hiện cuối chuỗi.

Trong thế cờ \(p\), X có thể đánh ô 1, 4, 6 hoặc 9. Trang nói ô 9 thắng chắc. Em nhìn thấy ô 9 chặn hàng 7–8–9 của O, nhưng phải tự phát hiện hai đường thắng tiếp theo của X.

Vì sao O không thể chặn hết và vì sao cả ba nước còn lại đều phụ thuộc vào O, **không rút ra được từ trang chiếu** một cách trực tiếp ở `L01-1-06`.

**Mạch 2 – Tác tử, môi trường và tín hiệu học**

- **Tác tử** nhận quan sát và chọn hành động. Trong bài toán đang xét, X là tác tử vì X chọn ô. O không thuộc tác tử của X vì X không điều khiển nước đi của O. Tương tự, chương trình điều khiển robot là tác tử, còn cảm biến nằm ngoài ranh giới đó (`L01-2-01`–`L01-2-03`).
- **Môi trường** là phần tác tử không thể tùy ý thay đổi. Môi trường nhận hành động rồi trả quan sát mới và phần thưởng. Bàn cờ, luật và O thuộc môi trường. Sổ ghi của X thuộc tác tử nên không phải môi trường (`L01-2-04`–`L01-2-07`).
- **Trạng thái và quan sát** có thể khác nhau. Trạng thái là cấu hình mà luật môi trường sử dụng, còn quan sát là phần tác tử nhận được. X thấy cả bàn cờ. Robot thấy “sạch” ở nhiều vị trí nhưng số bước còn lại để đến chỗ có rác khác nhau. Vì vậy, nhìn thấy “sạch” chưa xác định được trạng thái (`L01-2-06`).
- **Tín hiệu học** cho biết điều gì đó về đầu ra hoặc hành động. Nhãn “ô 9 đúng” chỉ rõ đáp án. Phần thưởng 0 sau nước 1 hay nước 4 chỉ đánh giá nước đã đánh. Ván của kiện tướng có thể cung cấp nhãn nhưng không phải phản hồi cho hành động X vừa chọn (`L01-2-08`–`L01-2-10`).

Em kể lại được vòng tương tác cụ thể. X nhìn thấy \(p\), đánh ô 4, O trả lời ô 1, X nhận 0 và thấy \(q\). X đánh ô 6, thắng và nhận 1. Có ba nước cờ nhưng chỉ hai lần X ra quyết định.

Điều em chưa giải thích được rõ là từ việc phần thưởng không cho đáp án, vì sao người học phải thử những hành động chưa biết. Mối nối này **không rút ra được từ trang chiếu** ở `L01-2-09`–`L01-2-10` một cách đầy đủ.

**Mạch 3 – Phần thưởng và lợi tức**

- **Phần thưởng** là một số thực do môi trường trả cho mỗi chuyển. Trong ván thắng, hai phần thưởng là 0 và 1. Câu “nước đúng là ô 9” không phải phần thưởng vì đó là lời chỉ dẫn, không phải số đánh giá chuyển (`L01-3-01`–`L01-3-03`).
- **Lợi tức** là tổng mọi phần thưởng còn nhận được sau thời điểm đang xét đến hết lượt. Trong ván thắng, đứng trước nước đầu tiên, em tính cả 0 và 1. Nếu chỉ lấy 0, em bỏ mất kết quả về sau. Nếu đứng ở cuối ván mà cộng lại những phần thưởng đã nhận, em đang nhìn về quá khứ (`L01-3-04`–`L01-3-06`).

Em hiểu tại sao cần lợi tức. Hai nước có thể cùng nhận 0 ngay lập tức nhưng nằm trong hai ván có kết quả khác nhau.

Tuy nhiên, vì sao “điểm cả ván, ghi một lần” bị xếp là phi ví dụ trong khi chính ví dụ cờ cũng chỉ thưởng khi thắng, **không rút ra được từ trang chiếu** ở `L01-3-03`.

**Mạch 4 – Chính sách, hàm giá trị và mô hình**

- **Chính sách** cho biết xác suất chọn từng hành động hợp lệ ở mỗi trạng thái chưa kết thúc. Ở \(q\), chọn đều giữa ô 6 và ô 9 là hợp lệ. Đánh ô 5 không hợp lệ vì ô này đã có quân. Gán xác suất 0,6 cho cả hai ô cũng sai vì tổng vượt 1 (`L01-4-01`–`L01-4-03`).
- **Chính sách tất định** chọn chắc chắn một hành động ở mỗi trạng thái. Nó thuộc lớp chính sách ngẫu nhiên vì có thể biểu diễn bằng cách dồn toàn bộ xác suất vào hành động ấy. Chọn chắc chắn ô 6 ở \(q\) nhưng chọn đều ở \(p\) chưa phải chính sách tất định (`L01-4-04`, `L01-4-14`).
- **Hàm giá trị** cho biết lợi tức trung bình khi bắt đầu ở một trạng thái và tiếp tục theo một chính sách xác định. Ở \(q\), chọn đều có giá trị một nửa, còn luôn tận dụng nước thắng có giá trị 1. Nói riêng “giá trị của \(q\) là một nửa” còn thiếu chính sách. Phần thưởng 0 của nước vừa đánh cũng không cho biết lợi tức trung bình về sau (`L01-4-05`–`L01-4-08`).
- **Mô hình** dự báo trạng thái và phần thưởng tiếp theo khi biết trạng thái hiện tại và hành động. Luật chơi cùng cách O trả lời là một mô hình. Chính sách chỉ cho biết X chọn gì, còn hàm giá trị cho biết kết quả trung bình lâu dài. Cả hai đều không thay thế được dự báo phản hồi một bước (`L01-4-09`–`L01-4-11`).

Em hiểu ba câu hỏi khác nhau mà ba thành phần trả lời được. Em chưa biết đầy đủ quy tắc \(\pi_w\) khi không có nước thắng ngay và khi có nhiều nước thắng. Vì sao nó nằm ngoài tập tất định trong hình, **không rút ra được từ trang chiếu** ở `L01-4-01` và `L01-4-04` nếu chỉ dựa vào hàng xác suất ở \(q\).

**Mạch 5 – Ứng dụng**

Trong InstructGPT, mô hình ngôn ngữ là tác tử, câu lệnh và bộ chấm thuộc môi trường, câu trả lời là hành động, điểm được chấm là phần thưởng. Một lượt chỉ có một hành động nên lợi tức chính là phần thưởng ấy (`L01-5-01`).

Các hệ thống khác có thể lấy phần thưởng từ kết quả ván cờ, thay đổi điểm trò chơi hoặc hành vi người dùng. Cắt hai mức tăng điểm khác nhau về cùng một phần thưởng làm mất thông tin về độ lớn (`L01-5-02`).

Em còn băn khoăn vì sao “mô hình chấm” ở đây thuộc môi trường, trong khi “mô hình” ở mạch trước lại thuộc tác tử. Sự khác biệt về chức năng của hai mô hình **không rút ra được từ trang chiếu** ở `L01-5-01`.

**Mạch 6 – Giả thuyết phần thưởng và các phần của học phần**

Giả thuyết phần thưởng nói rằng có thể diễn đạt mọi mục tiêu bằng cách làm lớn nhất kỳ vọng của tổng phần thưởng. Muốn kiểm tra một mục tiêu, cần tìm cách cho điểm sao cho thứ tự các chính sách theo điểm phù hợp với thứ tự mình mong muốn (`L01-6-01`–`L01-6-02`).

Em phân biệt được ba tình huống.

- Ở \(p'\), nếu chỉ quan tâm đến thắng thì chọn ô 6. Nếu còn phạt thua thì chọn ô 4. Hai cách cho điểm diễn đạt hai mục tiêu khác nhau (`L01-6-03`–`L01-6-04`).
- Thưởng cho việc ăn quân có thể khiến người chơi ăn nhiều quân nhưng thua ván. Đây là đặt sai phần thưởng vì vẫn có thể thưởng trực tiếp cho kết quả thắng (`L01-6-05`).
- Một số mục tiêu gặp khó ngay cả khi cố tìm phần thưởng phù hợp. Chẳng hạn, nếu trạng thái chỉ ghi vị trí, em không biết hành động hiện tại có cùng hướng với hành động trước hay không (`L01-6-06`).

Vì sao ưu tiên an toàn vi phạm tiên đề liên tục, vì sao ràng buộc xác suất va chạm vi phạm tiên đề độc lập và vì sao mục tiêu nhạy rủi ro gặp vấn đề về thời gian, **không rút ra được từ trang chiếu** ở `L01-6-06`, `L01-6-10`.

Em thấy học phần có bảy phần và có sự khác nhau giữa biết mô hình, không biết mô hình và học mô hình. Tuy nhiên, nội dung cụ thể của cả bảy phép nối từ nguyên nhân tới bài toán con **không rút ra được từ trang chiếu** trong mô tả hiện có của `L01-6-07`–`L01-6-08`. Cột hệ quả chỉ được mô tả là giữ nhãn hiện có.

Bài toán chọn lặp lại một bước có cùng tình huống, mỗi lượt chọn một hành động và chưa biết phân phối phần thưởng. Quảng cáo qua nhiều lần ghé không thuộc dạng này nếu các lần chọn ảnh hưởng nhau. Vì sao bài toán ba mẫu quảng cáo xuất hiện ngay sau bản đồ học phần, **không rút ra được từ trang chiếu** ở `L01-6-09`.

**Mạch 7 – Tổng kết**

Em có thể trả lời rằng tác tử tương tác với môi trường, hành động tạo ra phản hồi, chính sách quyết định cách chọn hành động, giá trị đánh giá kết quả lâu dài và mô hình giúp tính trước. Cách diễn đạt mục tiêu bằng lợi tức kỳ vọng cần một phần thưởng phù hợp.

Em vẫn chưa biết tại sao trang kết luận lại nói môi trường trả trạng thái trong khi robot ở đầu bài chỉ nhận được quan sát (`L01-2-06`, `L01-7-01`).

### 1.3. Các cách làm em kể lại được bằng lời

Bài không giới thiệu thuật toán học. Có ba cách tính hoặc suy luận chính mà em cần tự làm lại được.

#### Tính lợi tức ngược – `L01-3-05`–`L01-3-07`

**Ý tưởng.** Muốn biết từ một thời điểm còn nhận được bao nhiêu, lấy phần thưởng sắp nhận cộng với toàn bộ phần còn lại.

Em bắt đầu ở cuối lượt, lúc không còn phần thưởng nào. Sau đó em đi ngược từng chuyển, cộng phần thưởng của chuyển ấy vào kết quả vừa có. Với robot, em nhận được lần lượt 0, 1, 0,9, 0,8 và 0,7.

Cách này đúng vì mỗi phần thưởng tương lai đều được cộng đúng một lần. So với việc cộng lại toàn bộ đoạn còn lại ở từng thời điểm, em dùng được kết quả vừa tính.

#### Tính giá trị bằng liệt kê – `L01-4-05`–`L01-4-07`

**Ý tưởng.** Khi chưa biết ván nào sẽ xảy ra, xét mọi diễn biến có thể rồi lấy trung bình theo khả năng xảy ra.

Em chọn một chính sách và giữ nguyên cách môi trường phản hồi. Từ \(q\), em xét hai nước hợp lệ, xác định kết quả của mỗi nước, lấy lợi tức của từng nhánh nhân với xác suất đi vào nhánh đó rồi cộng lại.

Cách này cho phép đánh giá trước khi chơi. Điểm khác với tính lợi tức ngược là em đang xét nhiều diễn biến có thể xảy ra, thay vì một lượt đã ghi nhận.

#### Lập kế hoạch bằng mô hình – `L01-4-09`–`L01-4-13`

**Ý tưởng.** Dùng dự báo về phản hồi của môi trường để so sánh các hành động trước khi thực hiện.

Em thử từng nước trong tưởng tượng, xét cách O có thể trả lời, đánh giá kết quả về sau rồi chọn nước có kỳ vọng lớn nhất. Nếu dự báo O sai, em có thể chọn nhầm nước.

Em chưa tự dựng được bốn kỳ vọng ở \(p\) từ hình dự kiến. Khi mô hình cho cả bốn nước giá trị 1, vì sao X chọn riêng ô 1 cũng **không rút ra được từ trang chiếu** ở `L01-4-09`, `L01-4-12`.

AlphaGo và DQN giúp em phân biệt việc có dùng mô hình để lập kế hoạch hay không. Các hệ thống này xuất hiện với vai trò minh họa, không có quy trình thuật toán cần kể lại trong bài.

### 1.4. Các công thức chính em đọc được

**Kỳ vọng và kỳ vọng có điều kiện – `L01-1-02`**

Mỗi giá trị có thể xảy ra được nhân với xác suất của nó rồi cộng lại. Khi đã biết một điều kiện, em dùng xác suất trong những trường hợp thỏa điều kiện ấy. Phép tính này sẽ được dùng để gộp kết quả của các nhánh trong một ván cờ.

**Dãy tương tác – `L01-2-04`–`L01-2-06`**

\[
O_0,A_0,R_1,O_1,A_1,R_2,O_2,\ldots
\]

\(O_t\) là thông tin tác tử nhận tại thời điểm hiện tại, \(A_t\) là lựa chọn của tác tử và \(R_{t+1}\) là số đánh giá sau lựa chọn ấy. Quan sát kế tiếp cho biết tình huống mà tác tử sẽ quyết định tiếp.

Ở ván mẫu, em ghép được \(p,4,0,q,6,1\) và tình huống kết thúc. Khi quan sát đầy đủ, \(O_t=S_t\).

**Lợi tức và hệ thức truy hồi – `L01-3-05`–`L01-3-07`**

\[
G_t=R_{t+1}+\cdots+R_T
    =R_{t+1}+G_{t+1},\qquad G_T=0.
\]

\(T\) là lúc lượt dừng. Số hạng đầu là phần thưởng ngay sau hành động. Những số còn lại là phần thưởng từ các chuyển về sau. Ở ván thắng, lợi tức ban đầu bằng \(0+1=1\). Khi đã hết ván, tổng còn lại bằng 0.

Em thấy cận \(\lvert G_t\rvert\le LR_{\max}\). Em đoán \(L\) giới hạn số chuyển và \(R_{\max}\) giới hạn độ lớn của mỗi phần thưởng. Ý nghĩa cụ thể của hai cận trong ví dụ, cùng lý do suy ra bất đẳng thức, **không rút ra được từ trang chiếu** một cách đầy đủ ở `L01-3-02`, `L01-3-04`, `L01-3-07`.

**Phân phối của chính sách – `L01-4-01`–`L01-4-04`**

\[
\pi(a\mid s)\geq 0,\qquad
\sum_{a\in\mathcal A(s)}\pi(a\mid s)=1.
\]

\(s\) là trạng thái đang xét, \(\mathcal A(s)\) là các hành động hợp lệ và \(\pi(a\mid s)\) là khả năng chọn hành động \(a\). Em dùng hai điều kiện này để kiểm tra một hàng xác suất.

Ở \(q\), hai xác suất một nửa cộng lại bằng 1. Với quy tắc tất định, hành động được chọn có xác suất 1, mọi hành động còn lại có xác suất 0. Vì thế, nó vẫn thỏa điều kiện của phân phối.

**Giá trị – `L01-4-06`–`L01-4-08`**

\[
v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s].
\]

Em giữ cố định trạng thái xuất phát, chính sách và luật của môi trường. Đại lượng được lấy trung bình là lợi tức từ thời điểm ấy đến hết lượt.

Ở \(q\), nếu chọn đều, một nửa khả năng nhận lợi tức 1 và một nửa nhận 0, nên giá trị bằng một nửa. Với cách mã hóa chỉ thưởng khi thắng, giá trị chính là xác suất thắng.

**Mô hình – `L01-4-10`–`L01-4-12`**

Mô hình nhận cặp trạng thái và hành động để dự báo cặp trạng thái kế tiếp và phần thưởng kế tiếp, hoặc xác suất của các kết quả đó.

Em chưa biết \(\hat p=0{,}9\) ở ví dụ robot là xác suất trượt hay xác suất đi thành công, được ước lượng từ dữ liệu nào. Điều này **không rút ra được từ trang chiếu** ở `L01-4-11`.

**Kỳ vọng khi đổi mã hóa – `L01-6-03`–`L01-6-04`**

\[
P_w+r_lP_l.
\]

\(P_w\) là xác suất thắng, \(P_l\) là xác suất thua, còn \(r_l\) là số điểm nhận khi thua. Thắng được 1 và hòa được 0 nên xác suất hòa không đóng góp vào tổng.

Sau nước 6, em đọc được xác suất thắng và thua cùng bằng một nửa. Khi thua nhận 0, kỳ vọng là một nửa. Khi thua nhận \(-1\), kỳ vọng còn 0. Nước 4 giữ nguyên kỳ vọng một phần ba vì không có khả năng thua.

Em chưa nhìn thấy trên hình vì sao riêng nhánh O đánh ô 9 lại chia đôi khả năng thắng và thua. Diễn biến sinh ra hệ số \(\tfrac12\) **không rút ra được từ trang chiếu** trực tiếp ở `L01-6-03`.

**Mục tiêu chung – `L01-5-01`, `L01-6-01`, `L01-7-02`**

\(\mathbb E_\pi[G_0]\) đo lợi tức trung bình từ đầu lượt khi dùng chính sách \(\pi\). Em muốn chọn chính sách làm đại lượng này lớn nhất nếu phần thưởng phản ánh đúng mục tiêu. Khi mỗi lượt chỉ có một hành động, \(G_0=R_1\).

---

## 2. Nhận xét chung về mạch truyện

**Nên giữ nguyên thứ tự bảy mạch.** Cấu trúc hiện tại có một đường dẫn hợp lý từ trải nghiệm ra quyết định đến câu hỏi nền tảng của học phần.

> Phải chọn trước khi biết kết quả → xác định ai chọn và nhận được gì → đo hậu quả lâu dài → đánh giá cách chọn → áp dụng vào hệ thống thật → kiểm tra cách biểu diễn mục tiêu → xác định những bài toán còn phải giải.

Đoạn thuyết phục nhất là **mạch 2 → 3 → 4**. Cùng một phần thưởng tức thời nhưng hai kết quả khác nhau tạo nhu cầu về lợi tức. Lợi tức chỉ biết sau ván tạo nhu cầu về giá trị. Muốn tính trước các diễn biến tạo nhu cầu về mô hình.

Đoạn yếu nhất là **nửa sau mạch 6**. Sinh viên vừa phải tiếp nhận giới hạn biểu diễn mục tiêu, vừa phải hiểu bảy hệ quả và bản đồ học phần, rồi lại chuyển sang một bài toán mới. Hiện các trang cho biết tên những điều cần học nhiều hơn mức chúng giải thích vì sao phải học những điều ấy.

Tôi đã đối chiếu với `ghi-chu.md` và kiểm tra độc lập các nhánh của hai thế cờ \(p\), \(p'\). Các xác suất chính ở `L01-4-09`, `L01-4-12`, `L01-6-03`, `L01-6-04` đều khớp với nguồn. Vấn đề nằm ở khả năng tự dựng lại phép tính từ mặt trang.

Bản hiện tại có đúng **72 trang, 7 mạch, 120 phút**. Các đề xuất dưới đây đều dùng lại trang hiện có, thay nội dung hoặc đổi vị trí. Việc đánh giá hình dựa trên mô tả dự kiến, chưa bao gồm kiểm tra khả năng đọc của SVG sau khi dựng.

## 3. Câu hỏi, đầu ra và liên kết của từng mạch

### Mạch 1 – Mở đầu

**Câu hỏi dẫn dắt.** Một quyết định phải đưa ra trước khi biết kết quả cần được mô tả bằng những thành phần nào?

**Đầu ra cần giữ.** Sinh viên nhận ra lựa chọn hiện tại thay đổi diễn biến tương lai và kết quả còn phụ thuộc vào phần nằm ngoài quyền điều khiển.

`L01-1-07` đặt đúng câu hỏi trung tâm của nguồn. Nên giữ nguyên trang này và giữ trọn khung mở đầu.

**Điểm trừ – Ý đồ của mạch, Trực quan hóa (`L01-1-06`).** Kết luận thú vị nhất của phần mở đầu đang được thông báo bằng chữ. Sinh viên chưa có dịp tự nhìn ra lý do ô 9 thắng chắc dù ván chưa kết thúc.

Đề xuất dùng chính bàn \(p\), hiện dần ba lớp.

- Đánh dấu đường 7–8–9 mà O đang đe dọa.
- Đặt X vào ô 9, đánh dấu hai đường 1–5–9 và 3–6–9.
- Tô hai ô trống 1 và 6, kèm chú thích ngắn “O chỉ chặn một ô”.

Thay câu kết hiện tại bằng “X thắng ở lượt sau nếu tận dụng nước thắng”. Cách diễn đạt này cũng tránh khiến sinh viên hiểu rằng X tiếp tục chơi tùy ý vẫn chắc chắn thắng.

**Điểm trừ – Ý đồ của mạch (`storyboard-chung.md`, mục 1.2, `L01-1-03`–`L01-1-04`).** Một số mục tiêu đã mất thao tác quan trọng khi rút ngắn từ ghi chú. Chẳng hạn, M3 chỉ còn giải thích lợi tức, M5 chỉ còn phân biệt giá trị với phần thưởng, trong khi sinh viên thực sự phải tính được cả hai.

Nên thay một số dòng hiện có bằng những kết quả quan sát được.

- “Tính lợi tức ngược trên một lượt hữu hạn.”
- “Kiểm tra một chính sách có tất định không.”
- “Tính giá trị bằng liệt kê diễn biến.”
- “Giải thích hậu quả của mô hình sai.”

Không cần thêm trang mục tiêu.

### Mạch 2 – Tác tử, môi trường và tín hiệu học

**Câu hỏi dẫn dắt.** Trong một lượt tương tác, phần nào X điều khiển được và phản hồi cho X biết điều gì?

**Đầu ra cần giữ.** Sinh viên phân ranh giới tác tử–môi trường, đọc được một chuyển, phân biệt quan sát với trạng thái và phần thưởng với nhãn.

`L01-2-05` là một trong những trang quan trọng nhất toàn bài. Việc đặt nước O trong phản hồi giúp sinh viên hiểu vì sao một bước của tác tử không nhất thiết tương ứng với một nước cờ.

**Điểm trừ – Trực quan hóa, Liên kết ví dụ–toán (`L01-2-04`–`L01-2-06`, `L01-7-01`).** Sơ đồ neo được mô tả ở mục 1.4 của kế hoạch chung có mũi tên trạng thái, trong khi định nghĩa vòng tương tác sử dụng quan sát. Trang tổng kết tiếp tục chỉ nói trạng thái. Điều này làm yếu chính phân biệt mà hình robot vừa dạy.

Nên thống nhất sơ đồ neo như sau.

- Trong khối môi trường đặt \(S_t\).
- Mũi tên đi về tác tử mang \(O_t\).
- Khi hiện ví dụ cờ, ghi quan hệ \(O_t=S_t\).
- Khi hiện robot, dùng ba vị trí nối vào cùng một nhãn “sạch”.

Ở `L01-2-05`, dùng hai hình bàn cờ nhỏ \(p\) và \(q\) ngay trong cột quan sát, hoặc thay phần chữ mô tả phản hồi bằng chuỗi bàn cờ. Đặt dấu ngoặc bao quanh X 4 và O 1 để biểu diễn một chuyển.

**Điểm trừ – Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán (`L01-2-08`–`L01-2-10`).** Bảng so sánh mô tả khác biệt nhưng chưa kết thúc bằng hệ quả quan trọng nhất cho người học. Nếu chỉ biết điểm của hành động đã chọn, tác tử lấy thông tin về hành động khác ở đâu?

Nên thay một hàng của `L01-2-10` bằng sự đối chiếu trực tiếp giữa “biết đáp án” và “phải thử để biết”. Trong hàng phản hồi, dùng “có thể trễ” để tránh biến đặc điểm của ví dụ thành điều kiện bắt buộc của mọi bài toán Học tăng cường.

`L01-2-12` kiểm tốt ranh giới tác tử. `L01-2-13` kiểm tiếp tín hiệu học. Hai trang này đủ làm trạm dừng của mạch.

### Mạch 3 – Phần thưởng và lợi tức

**Câu hỏi dẫn dắt.** Nếu hai nước cùng nhận 0, đại lượng nào ghi nhận được hậu quả khác nhau của chúng?

**Đầu ra cần giữ.** Sinh viên biết xác định phần thưởng của từng chuyển, tính lợi tức của một lượt và nhận ra một lượt cụ thể chưa đủ để đánh giá quy tắc chơi.

`L01-3-04`–`L01-3-06` là cụm có động cơ tự nhiên nhất bài. Nên giữ cặp ván thắng và thua ở đây.

**Điểm trừ – Hiểu trực quan thuật toán (`L01-3-03`–`L01-3-04`).** Phi ví dụ “điểm cả ván, ghi một lần” thiếu thuộc tính quyết định. Điểm cuối ván hoàn toàn có thể là phần thưởng hợp lệ nếu được gắn vào chuyển cuối và các chuyển trước nhận 0.

Thay ô đó bằng “điểm không gắn với chuyển nào”. Ở `L01-3-04`, giới hạn phát biểu phần thưởng trễ vào ví dụ Tic-tac-toe. Phản hồi trễ nói chung vẫn có thể đi kèm những phần thưởng trung gian khác 0.

**Điểm trừ – Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán (`L01-3-02`, `L01-3-04`, `L01-3-07`).** Cận lợi tức xuất hiện ở cuối bảng tính nhưng chưa có đường suy luận, trong khi đây lại là tiền đề trực tiếp của H1.

Đề xuất chỉnh ba trang.

- `L01-3-02` giải nghĩa \(R_{\max}\) bằng cụm “độ lớn tối đa”.
- `L01-3-04` giải nghĩa \(L\) bằng cụm “số chuyển tối đa”.
- `L01-3-07` thay dòng kiểm tra cuối bằng một dòng chứng minh ngắn.

\[
|G_t|\leq (T-t)R_{\max}\leq LR_{\max}.
\]

Phần chú thích bằng lời chỉ cần “Còn tối đa \(L\) số hạng, mỗi số có độ lớn không quá \(R_{\max}\).” Có thể rút chữ ở phần mô tả robot để giữ mật độ.

**Điểm trừ – Mạch dẫn dắt (`L01-3-07`, `storyboard-chung.md`, mục 2).** Robot đang trở thành một ví dụ tính tay hoàn chỉnh thứ hai. Việc chuyển trọng tâm sang robot làm gián đoạn hành trình từ ván thắng tới câu hỏi chọn nước trước khi ván diễn ra.

Nên dùng chính ván X 4, O 1, X 6 để hiện dần bảng tính ngược.

\[
G_2=0,\qquad G_1=1+0=1,\qquad G_0=0+1=1.
\]

Robot được giữ ở một dòng kết quả cho thấy lợi tức có thể gồm cả phần thưởng âm. Bài tập `L01-3-10` vẫn cho sinh viên tự thực hành trên dãy có nhiều phần thưởng khác 0. Cách này giữ đúng TB25.

### Mạch 4 – Chính sách, hàm giá trị và mô hình

**Câu hỏi dẫn dắt.** Khi phải chọn trước khi biết lợi tức, tác tử cần quy tắc nào để chọn, đại lượng nào để đánh giá và thông tin nào để tính trước?

**Đầu ra cần giữ.** Sinh viên phân biệt được ba chức năng chọn hành động, đánh giá hậu quả và dự báo phản hồi.

Câu nối ở `L01-4-01` rất tốt. Nên giữ nguyên “Lợi tức biết sau ván; nước phải chọn trước.”

Đây là mạch dài nhất, chiếm 28 phút. Mạch xứng đáng với thời lượng đó, nhưng cần làm rõ hơn ba chuyển tiếp bên trong.

#### Chính sách

**Điểm trừ – Hiểu trực quan thuật toán, Trực quan hóa (`L01-4-01`, `L01-4-04`, `L01-4-14`).** Hai chính sách \(\pi_w\) và \(\pi_d\) cho cùng một hàng xác suất tại \(q\), nhưng hình lại xếp chúng vào hai vùng khác nhau. Sinh viên cần thấy dữ kiện ở một trạng thái nữa để tự kết luận.

Giữ tập lồng nhau ở `L01-4-04`, thay phần minh họa bằng hai cặp hàng nhỏ.

- Ở \(q\), cả hai quy tắc đều chọn ô 6 chắc chắn.
- Ở \(p\), \(\pi_w\) chọn đều bốn ô, còn \(\pi_d\) chọn ô 9 chắc chắn.

Sửa mô tả \(\pi_w\) tại `L01-4-01` thành “chọn đều nước thắng, nếu không thì chọn đều”. Với \(\pi_d\), làm rõ khi có nhiều lựa chọn cùng mức ưu tiên thì chọn ô nhỏ nhất.

Khi đó, hình lồng nhau tự giải thích được vì sao tính tất định phải kiểm ở **mọi trạng thái**. `L01-4-14` trở thành câu củng cố thay vì lần đầu tiên sinh viên nhận được dữ kiện còn thiếu.

#### Hàm giá trị

**Điểm trừ – Mạch dẫn dắt (`L01-4-05`–`L01-4-08`, `storyboard-chung.md`, mục 1.6).** Bảng khái niệm ghi `L01-4-06` là định nghĩa và `L01-4-07` là ví dụ. Mặt trang thực tế đảo thứ tự. Mục 7.9 của `storyboard-cac-mach.md` cũng xác nhận sự lệch này.

Đề xuất giữ `L01-4-05` làm trang nêu nhu cầu, sau đó đổi chỗ nội dung hai trang kế tiếp để trở về trình tự đã chốt.

- `L01-4-06` định nghĩa giá trị và chú giải các thành phần.
- `L01-4-07` hiện cây ở \(q\), xác suất từng nhánh rồi phép tính.
- `L01-4-08` kiểm ví dụ và phi ví dụ.

Định nghĩa vẫn có trực giác vì sinh viên vừa thấy hai kết quả có thể xảy ra ở `L01-4-05`.

**Điểm trừ – Hiểu trực quan thuật toán (`L01-4-08`).** Hàng robot được đánh dấu là ví dụ đúng của hàm giá trị nhưng thiếu chính sách. Ngay dưới đó, một hàng khác bị đánh dấu sai vì thiếu chính sách.

Nên thay hàng robot bằng hai giá trị tại cùng \(q\) dưới hai chính sách khác nhau. Chúng vừa làm rõ điều kiện phải giữ chính sách, vừa củng cố ví dụ chung. Nếu giữ robot, phải ghi quy tắc “sạch thì phải, bẩn thì hút”.

#### Mô hình và lập kế hoạch

**Điểm trừ – Liên kết ví dụ–toán, Trực quan hóa (`L01-4-09`, `L01-4-12`).** Đây là khoảng trống lớn nhất về phép tính trong bài. Bốn kỳ vọng xuất hiện trước khi sinh viên thấy chúng được sinh ra từ những nhánh nào.

Tôi đề nghị thay hình tô ô mô hình ở `L01-4-09` bằng một hình có bốn hàng, mỗi hàng biểu diễn ba phản hồi đồng khả năng của O. Hình giữ cách mã hóa thắng 1, hòa hoặc thua 0 và quy tắc X tiếp tục theo \(\pi_w\).

- X 1 → O 4, 6, 9 → kết quả \(1,1,0\) → kỳ vọng \(2/3\).
- X 4 → O 1, 6, 9 → kết quả \(1,0,0\) → kỳ vọng \(1/3\).
- X 6 → O 1, 4, 9 → kết quả \(1,1,0\) → kỳ vọng \(2/3\).
- X 9 → O 1, 4, 6 → kết quả \(1,1,1\) → kỳ vọng \(1\).

Chỉ cần hiện chi tiết hàng X 4 trước. Trên nhánh O 6, dùng chú thích “X hết đường thắng”. Ba hàng còn lại hiện như kết quả.

Điều quan trọng là phân biệt kỳ vọng **sau khi đã ấn định nước đầu tiên** với giá trị của trạng thái dưới chính sách. Đây là khác biệt mà cách trình bày hiện nay dễ làm sinh viên bỏ qua.

**Điểm trừ – Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh (`L01-4-11`, `L01-4-12`, `L01-7-02`).**

- Ở `L01-4-11`, thay “robot trượt: \(\hat p=0{,}9\)” bằng “9/10 lần sang phải thành công”. Sinh viên sẽ hiểu con số dự báo điều gì và biết nó đến từ dữ liệu.
- Ở `L01-4-12`, ghi quy tắc chọn ô nhỏ nhất khi đồng điểm. So sánh cùng dòng X 1 giữa hai mô hình và làm nổi nhánh O 9 bị bỏ sót.
- Thay kết luận tuyệt đối “chỉ tốt khi dự báo khớp môi trường” bằng “Mô hình sai có thể làm đổi nước tốt nhất”.

Mô hình sai vẫn có thể tình cờ xếp đúng nước tốt nhất. Chính ví dụ đang chứng minh khả năng chọn sai, chưa chứng minh tính cần thiết của việc mọi dự báo phải hoàn toàn chính xác.

### Mạch 5 – Ứng dụng

**Câu hỏi dẫn dắt.** Khung vừa học mô tả được một hệ thống thật như thế nào và ai quyết định con số dùng làm phần thưởng?

**Đầu ra cần giữ.** Sinh viên mô tả được một hệ thống bằng bốn thành phần, đồng thời nhận ra phần thưởng là một lựa chọn thiết kế.

Việc dùng InstructGPT là lựa chọn tốt. Đây là ví dụ đủ khác Tic-tac-toe để sinh viên thấy khả năng khái quát, đồng thời đủ đơn giản để giữ lợi tức một bước.

**Điểm trừ – Mạch dẫn dắt, Ý đồ của mạch (`L01-4-13`–`L01-5-01`).** Câu “Bốn thành phần, một hệ thống thật” không cho biết vì sao vừa học ba thành phần trong tác tử lại chuyển sang bốn thành phần của bài toán.

Thay câu nối bằng:

> Mô hình dự báo của tác tử khác bộ chấm của môi trường.

Trong hình `L01-5-01`, cho khối chấm điểm nằm rõ bên trong môi trường. Giữ mũi tên câu trả lời đi ra và điểm số đi về. Qua đó, sinh viên thấy ngay rằng “mô hình ngôn ngữ”, “mô hình chấm” và “mô hình môi trường” có chức năng khác nhau.

**Điểm trừ – Từ lý thuyết đến thuật toán (`L01-5-02`–`L01-6-01`).** Câu hỏi về cắt thưởng hiện chỉ kiểm tra phép biến đổi 10 và 200 thành 1. Đây là cơ hội tốt để tạo động cơ cho toàn bộ mạch 6.

Nên thay hộp hỏi và lời giải bằng:

> **Câu hỏi:** Sau khi cắt thưởng, tác tử còn phân biệt được hai mức tăng điểm không?
>
> **Lời giải:** Không. Điểm dùng để học đã mất thông tin về độ lớn.

Trong bảng, rút gọn các ô lặp từ để giữ trần 60. Đưa ý “người thiết kế chọn số thưởng” vào câu nối mở `L01-6-01`.

Như vậy, câu hỏi kiểm tra ở mạch 5 đồng thời tạo ra vấn đề cho mạch sau.

### Mạch 6 – Giả thuyết phần thưởng và các phần của học phần

**Câu hỏi dẫn dắt.** Khi nào tối đa hóa lợi tức kỳ vọng thực sự đạt mục tiêu mong muốn, và từ cách mô tả ấy nảy sinh những bài toán nào?

**Đầu ra cần giữ.** Sinh viên phân biệt đổi mục tiêu, đặt sai phần thưởng và giới hạn biểu diễn mục tiêu. Sau đó, sinh viên giải thích được lý do tồn tại của từng phần trong học phần.

Đây là mạch quyết định chất lượng của một bài nhập môn. Nó phải làm cho sinh viên hiểu vì sao học phần được tổ chức như vậy.

#### Từ ứng dụng tới giả thuyết

**Điểm trừ – Ý đồ của mạch, Mạch dẫn dắt (`L01-5-02`, `L01-6-01`–`L01-6-02`).** Trang phát biểu giả thuyết đang đi thẳng đến khẳng định tổng quát. Sinh viên cần nhận ra đây là giả thuyết về khả năng mô hình hóa mục tiêu, không phải kết quả đã chứng minh được bằng các định nghĩa trước.

Có thể rút lời phát biểu thành:

> **Giả thuyết phần thưởng** (reward hypothesis). Mọi mục tiêu đều có thể biểu diễn bằng việc tối đa hóa lợi tức kỳ vọng.

Giữ bảng ba thành phần. Dùng phần chữ tiết kiệm được để nhấn mạnh rằng con số phần thưởng do người thiết kế chọn. `L01-6-02` tiếp tục bằng tiêu chuẩn kiểm tra thứ tự ưu tiên giữa các chính sách.

#### Vì sao đổi mã hóa lại đổi quyết định?

**Điểm trừ – Trực quan hóa, Liên kết ví dụ–toán (`L01-6-03`–`L01-6-04`).** Đây là ví dụ rất đáng giữ, nhưng sinh viên phải tự giải một cây trò chơi nhỏ để hiểu hai dòng xác suất.

Nên bổ sung vào chính hình `L01-6-03` ba nhánh đi ra sau X 6.

- O 4, O thắng ngay.
- O 8, X thắng dù chọn ô 4 hay 9.
- O 9, X chọn đều giữa ô 4 và 8. Ô 4 thắng, ô 8 dẫn tới thua.

Mỗi nhánh của O mang xác suất \(1/3\), hai nhánh cuối của X mang xác suất \(1/2\). Giữ nguyên phép tính bên cạnh để sinh viên nhìn từ nhánh sang số hạng.

`L01-6-04` nên tô riêng hai hàng 4 và 6, sau đó chuyển dấu nhấn từ ô lớn nhất của cột đầu sang ô lớn nhất của cột sau. Thay tiêu đề hai cột số bằng cách ghép mức phạt với ý nghĩa “chỉ tính thắng” và “phạt thêm khi thua”.

Hình này còn giúp sinh viên hiểu rằng hai mã hóa đều có thể hợp lệ nếu mục tiêu mong muốn khác nhau. Không nên đồng nhất việc đổi thứ tự với việc đặt sai phần thưởng.

#### Đặt sai phần thưởng và giới hạn biểu diễn

**Điểm trừ – Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh (`L01-6-05`–`L01-6-06`, `L01-6-10`).** Tên tiên đề đang thay cho lời giải thích. Một sinh viên chưa học lý thuyết sở thích chưa thể dùng cụm “tiên đề độc lập” để giải thích trường hợp giới hạn xác suất va chạm.

Đây là chỗ nên ưu tiên sửa trước khi dựng trang.

Ở `L01-6-06`, giữ bốn hàng nhưng thay nội dung cột “Vì sao” bằng các nguyên nhân đọc được trực tiếp.

- An toàn trước, nhanh sau — phạt hữu hạn vẫn cho phép đánh đổi.
- Nhạy rủi ro — quyết định có thể cần phần thưởng đã nhận.
- Va chạm dưới ngưỡng — trộn chính sách có thể đảo ưu tiên.
- Luôn đi một hướng — vị trí chưa ghi hướng trước.

Rút cột “Cách vượt” thành những cụm ngắn như “đổi khung”, “thêm trạng thái”, “đặt ràng buộc”. Các tên tiên đề có thể để trong ghi chú bài giảng vì bài này cần trực giác về giới hạn của khung.

Đồng thời, đổi câu mở thành “Với trạng thái đã chọn, phần thưởng trên chuyển chưa đủ”. Điều kiện này đặc biệt quan trọng vì hai trường hợp trong bảng có thể xử lý bằng mở rộng trạng thái.

Ở `L01-6-10`, lời giải cần nêu sự phân biệt trực tiếp. Cờ vua có thể thưởng kết quả thắng. Giới hạn va chạm đòi hỏi giữ một ràng buộc riêng.

#### Từ bảy hệ quả tới bảy phần học phần

**Điểm trừ – Từ lý thuyết đến thuật toán, Trực quan hóa (`L01-6-07`–`L01-6-09`, `storyboard-chung.md`, mục 2).** Bản đồ dự kiến đã có cấu trúc đúng, nhưng các nhãn “vì” còn quá ngắn để sinh viên tự suy ra bài toán con. Phần đặc tả hình cũng chưa ghi đầy đủ nhãn của cột hệ quả.

Đề nghị lấy trực tiếp nội dung mục 6.4 của `ghi-chu.md` làm cơ sở cho hai lớp hình. Mỗi hàng cần diễn đạt được một quan hệ nguyên nhân–vấn đề cụ thể.

1. **H1 → Phần I. Mô hình hóa bài toán.** Cận lợi tức cần lượt hữu hạn. Khi không còn giới hạn độ dài, phải định nghĩa mục tiêu và lời giải tối ưu thế nào?
2. **H2 → Phần II. Lập kế hoạch khi biết mô hình.** Đã biết luật và xác suất phản hồi, làm sao tính cách chọn tốt nhất trước khi hành động?
3. **H3 → Phần III. Học phi mô hình dạng bảng.** Chỉ thấy kết quả của hành động đã chọn, đôi khi rất muộn, làm sao biết nước nào có công và khi nào cần thử nước khác?
4. **H4 → Phần IV. Xấp xỉ hàm.** Không thể lưu riêng giá trị của mọi trạng thái, làm sao đánh giá trạng thái chưa gặp?
5. **H5 → Phần V. Gradient chính sách.** Mục tiêu phụ thuộc chính sách, làm sao điều chỉnh trực tiếp chính sách để mục tiêu tăng?
6. **H6 → Phần VI. Lập kế hoạch dựa trên mô hình.** Luật chưa biết nhưng có thể ước lượng từ dữ liệu, làm sao vừa học luật vừa dùng nó để lập kế hoạch?
7. **H7 → Phần VII. Mở rộng khung bài toán.** Nếu O cũng học hoặc con người chưa cung cấp được phần thưởng, phải thay đổi cách mô tả và cách học thế nào?

Đây là nội dung cần truyền đạt qua hình, không phải bảy câu dài để chép nguyên lên trang.

**Hình đề xuất cho `L01-6-07`–`L01-6-08`.** Giữ bảy hàng, ba cột và cùng tọa độ giữa hai trang.

- Cột đầu dùng biểu tượng hoặc nhãn ngắn gợi lại một chi tiết đã học. Chẳng hạn “lượt không giới hạn”, “biết luật”, “chỉ thấy thưởng”, “quá nhiều trạng thái”.
- Cột giữa biểu diễn bài toán cần giải bằng động từ như “định nghĩa lợi tức”, “tính trước”, “học từ trải nghiệm”, “ước lượng trạng thái mới”.
- Cột cuối hiện dần tên phần I–VII.

Bỏ cột số hiệu các bài sau ở `L01-6-08`. Phần này vừa tiết kiệm diện tích vừa phù hợp luật cố định. Không cần bỏ tên các phần của học phần.

Đặc biệt, tô chung H2 và H6 rồi hiện sự khác nhau giữa mô hình được cho sẵn và mô hình học được. H3 nằm ở nhánh không dùng mô hình. Đây là một phân biệt có giá trị định hướng toàn học phần.

#### Vị trí của bài toán chọn lặp lại một bước

**Điểm trừ – Mạch dẫn dắt, Từ lý thuyết đến thuật toán (`L01-6-08`–`L01-6-11`).** Sau khi bản đồ bảy phần đã khép lại, sinh viên lại gặp một định nghĩa mới, sau đó quay về câu hỏi phân biệt đặt sai với gặp khó. Trình tự này khiến mạch 6 có ba lần kết thúc.

Tôi đề nghị đổi thứ tự sử dụng các trang hiện có:

- `L01-6-01`–`L01-6-06` trình bày giả thuyết, mã hóa, đặt sai và gặp khó.
- `L01-6-10` kiểm tra ngay hai loại thất bại.
- `L01-6-07` rút ra bảy hệ quả.
- `L01-6-09` minh họa riêng hệ quả H3.
- `L01-6-08` khép lại bằng bản đồ bảy phần.
- `L01-6-11`–`L01-6-13` giữ bài tập và bài tập tổng hợp.

Tại `L01-6-09`, thay phần định nghĩa liệt kê hiện tại bằng một ví dụ đủ dữ kiện về ba mẫu quảng cáo. Mỗi khách mới nhận một mẫu, không dùng đặc điểm khách, bấm được 1 và không bấm được 0. Xác suất bấm của mỗi mẫu cố định nhưng chưa biết.

Đưa ra kết luận ngắn “Không còn gán công, vẫn phải thăm dò”. Nhờ vậy sinh viên hiểu đây là trường hợp đơn giản của H3.

#### Bài tập tổng hợp

**Điểm trừ – Liên kết ví dụ–toán (`L01-6-12`–`L01-6-13`).** Lời giải suy ra X đến phiên vì mỗi bên có ba quân, trong khi ở thế cờ mở đầu \(p\), O là người đi trước. Số quân bằng nhau chỉ xác định rằng đến phiên người mở ván.

Bổ sung dữ kiện “Ván này X đi trước” vào đề `L01-6-12`. Khi đó câu (a) có đủ căn cứ để giải.

Nên giữ câu (c). Phân biệt phần thưởng vừa nhận bằng 1 với giá trị của trạng thái kết thúc bằng 0 là một trong những phép kiểm tra hiểu bài có chất lượng nhất toàn storyboard.

### Mạch 7 – Tổng kết

**Câu hỏi dẫn dắt.** Sau toàn bộ bài, sinh viên có thể tự mô tả một bài toán Học tăng cường và nêu điều kiện áp dụng cách mô tả ấy hay chưa?

**Đầu ra cần giữ.** Câu trả lời định tính cho vấn đề trung tâm, bảng kết quả có giả thiết và khả năng vận dụng vào tình huống mới.

`L01-7-03` có cả câu hỏi khái niệm và vận dụng. Câu hỏi O đổi cách chơi đặc biệt tốt vì buộc sinh viên phân biệt chính sách, giá trị và mô hình.

**Điểm trừ – Ý đồ của mạch, Mạch dẫn dắt (`L01-1-07`, `L01-7-01`).** Trang cuối đã có điều kiện về phần thưởng, nhưng chưa thống nhất với quan sát một phần, chưa nói rõ việc làm lớn nhất kỳ vọng và chưa khép lại giới hạn lượt hữu hạn đã dùng để mở H1.

Đề xuất thay phần chữ ở `L01-7-01` bằng bốn dòng sau, giữ hình vòng tương tác đầy đủ.

> - Tác tử nhận quan sát và chọn hành động theo chính sách.
> - Môi trường trả phần thưởng và quan sát mới.
> - Khi phần thưởng biểu diễn đúng mục tiêu, tối đa hóa lợi tức kỳ vọng.
> - Mô hình giúp lập kế hoạch. Bài này xét lượt hữu hạn.

Hình vẫn mang nhiệm vụ biểu diễn vị trí của hàm giá trị và mô hình. Phần chữ trả lời trực tiếp câu hỏi trung tâm và nêu phạm vi áp dụng.

**Điểm trừ – Cân bằng trực giác–chứng minh (`L01-7-02`).** Bảng tổng kết hiện dùng “lập kế hoạch đúng” với điều kiện “mô hình khớp môi trường”. Nên đổi hàng này thành kết quả hẹp và chính xác hơn, chẳng hạn “Tính đúng kỳ vọng” với giả thiết “đúng luật, đúng chính sách”. Ở hàng truy hồi, nên ghi kèm điều kiện cuối \(G_T=0\).

Giữ cấu trúc ba cột của bảng theo quy định cho bài khái niệm. Không cần thêm cột thuật toán hay số liệu của ví dụ.

---

## 4. Những điều chỉnh ưu tiên trước khi dựng trang chiếu

### Ưu tiên cao nhất – Làm cho sinh viên tự giải thích được

1. **`L01-4-09`, `L01-4-12`** — Vẽ nguồn gốc của bốn kỳ vọng và quy tắc xử lý đồng điểm.
2. **`L01-6-06`, `L01-6-10`** — Thay tên tiên đề đứng riêng bằng lý do trực quan cho từng giới hạn biểu diễn.
3. **`L01-6-07`–`L01-6-09`** — Đặc tả đầy đủ bảy bài toán con và đưa bài toán chọn một bước vào đúng nhánh H3.
4. **`L01-2-04`, `L01-7-01`** — Thống nhất trạng thái, quan sát và câu trả lời trung tâm.
5. **`L01-4-01`, `L01-4-04`** — Cho thấy cùng một quy tắc chọn ở hai trạng thái để giải thích tính tất định.

### Ưu tiên tiếp theo – Làm liền mạch câu chuyện

6. **`L01-1-06`** — Cho sinh viên nhìn ra hai đe dọa sau nước 9.
7. **`L01-3-07`** — Dùng ván cờ chung để tính ngược và giải thích cận.
8. **`L01-4-06`–`L01-4-07`** — Đồng bộ thứ tự định nghĩa và ví dụ với bảng khái niệm.
9. **`L01-5-01`–`L01-6-01`** — Dùng sự khác nhau giữa điểm được chấm và mục tiêu thật làm cầu nối.
10. **`L01-6-03`–`L01-6-04`** — Vẽ nhánh sinh ra xác suất một nửa và làm nổi sự đổi thứ tự hai nước.

### Bốn điểm tựa trực quan nên xuyên suốt bài

Thay vì tăng số lượng hình độc lập, nên tập trung chất lượng vào bốn hình có thể đọc lại nhiều lần.

- **Bàn cờ \(p\) và \(q\)** ở `L01-1-06`, `L01-2-05`, `L01-4-01`, `L01-4-09`. Giữ hướng bàn, vị trí số ô và cách đánh dấu quân nhất quán.
- **Hai đường diễn biến thắng và thua** ở `L01-3-04`–`L01-3-07`. Dùng ngoặc dưới dãy phần thưởng để biểu diễn đoạn được cộng vào lợi tức.
- **Cây diễn biến và xác suất** ở `L01-4-06`, `L01-4-09`, `L01-6-03`. Xác suất đặt trên cạnh, kết quả đặt ở lá, kỳ vọng đặt tại nút gốc.
- **Vòng tương tác** ở `L01-2-01`–`L01-4-09`, `L01-5-01`, `L01-7-01`. Giữ vị trí các khối, mũi tên và màu của đại lượng. Khi thay ứng dụng, chỉ thay đối tượng và nhãn tương ứng.

Các hình này có thể giúp sinh viên nhớ lại cả bài bằng việc lần theo một quyết định và hậu quả của nó.

## 5. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo chỉ có thể khắc phục bằng cách vi phạm luật cố định.

Các đề xuất giữ nguyên phạm vi bài khái niệm, bảy mạch và trần 72 trang. Tôi không tính điểm trừ cho việc không có thuật toán, không có dòng luận điểm trên bìa, không có câu dẫn ở trang tiêu đề mạch hoặc không có câu trả lời ngay tại trang vấn đề trung tâm.

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8. Hiểu được động cơ toàn bài, nhưng chuyển từ ứng dụng sang giả thuyết và từ giả thuyết sang bản đồ học phần còn cần suy diễn ở `L01-5-02`–`L01-6-08`. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. Kể lại được tám khái niệm chính, còn thiếu căn cứ giải thích một số phi ví dụ, tính ngẫu nhiên của chính sách và giới hạn biểu diễn tại `L01-3-03`, `L01-4-04`, `L01-6-06`. |
| Mạch dẫn dắt | 7,5 | Mốc 7–8. Chuỗi mạch 2–4 có động cơ tốt, nhưng còn lệch trình tự định nghĩa–ví dụ ở `L01-4-06`–`L01-4-07` và chuyển đột ngột ở `L01-6-08`–`L01-6-10`. |
| Trực quan hóa | 8 | Mốc 8. Sơ đồ neo, hai ván đối chiếu và cây tại \(q\) mang ý chính, nhưng hình tại `L01-4-09`, `L01-6-03` chưa cho thấy đầy đủ quá trình sinh ra kết quả. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Lợi tức và giá trị có chú giải, phép thế số rõ, còn thiếu đường tính bốn kỳ vọng, ý nghĩa xác suất mô hình và một số hệ số ở `L01-4-09`, `L01-4-11`, `L01-6-03`. |
| Cân bằng trực giác–chứng minh | 7,5 | Mốc 7–8. Truy hồi và kỳ vọng có trực giác tốt, nhưng cận lợi tức, điều kiện về mô hình và giới hạn của giả thuyết còn thiếu lý do hoặc phát biểu quá mạnh tại `L01-3-07`, `L01-4-12`, `L01-6-06`. |
| Từ lý thuyết đến thuật toán | 7,5 | Mốc 7–8. Đã có bảy hệ quả và hướng mở sang các phần học phần, nhưng sinh viên chưa tự nối đủ từng giả thiết với bài toán con, đặc biệt tại `L01-6-07`–`L01-6-09`. |
