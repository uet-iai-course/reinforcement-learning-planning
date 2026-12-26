# Nhận xét của Claude CLI (thay Codex): mạch 3 "Phần thưởng và lợi tức", Bài 01 (2026-12-26)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `2645f0d` cộng thay đổi chưa commit; 11 trang (L01-3-00, L01-3-01, L01-3-02, L01-3-03, L01-3-04, L01-3-05, L01-3-06, L01-3-07, L01-3-08, L01-3-09, L01-3-10).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Phần thưởng và lợi tức" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/3

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn.

Bài 01 là bài mở đầu học phần "Học tăng cường và lập kế hoạch". Theo GC-RL-22, bài chỉ làm rõ bối cảnh: tác tử, môi trường và tín hiệu học; phần thưởng và lợi tức; chính sách (tất định là trường hợp con của ngẫu nhiên), hàm giá trị và mô hình; các ứng dụng; giả thuyết phần thưởng và các hệ quả của nó, từ đó dẫn tới các phần của học phần. Bài không có thuật toán, không có sai phân thời gian, không có ε-tham lam; thiếu những thứ đó không phải điểm trừ.

Vì bài không có thuật toán, chấm hai tiêu chí theo nghĩa khái niệm:
- "hiểu trực quan thuật toán" là hiểu trực quan khái niệm. Từ mặt trang, kể lại được với mỗi khái niệm: định nghĩa, một ví dụ, một phi ví dụ và vì sao nó không phải.
- "từ lý thuyết đến thuật toán" là từ khái niệm đến bài toán con. Mỗi khái niệm hay hệ quả dẫn tới câu hỏi nào mà một phần sau của học phần giải.

Mỗi khái niệm được trình bày theo khung GC-RL-23 và NT-RL-19: định nghĩa, ví dụ, phi ví dụ, tính chất hoặc liên hệ thực tế, phân loại. Mỗi mạch nội dung có một "Câu hỏi:". Bìa không có dòng luận điểm (NT-RL-8 sửa 2026-12-26); thiếu dòng đó không phải điểm trừ.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 11 trang của phần này, đúng thứ tự trình chiếu (L01-3-00, L01-3-01, L01-3-02, L01-3-03, L01-3-04, L01-3-05, L01-3-06, L01-3-07, L01-3-08, L01-3-09, L01-3-10), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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
  - Một mệnh đề có nhiều câu (a), (b) tính là một phần tử mới.
  - Bài khái niệm không có thuật toán (vd. Bài 02): ở mạch mở đầu, "Hiểu trực quan thuật toán" chấm theo cách đặc tả bài toán. Bảng tổng kết giữ ba cột `Kết quả | Giả thiết không được bỏ | Công thức` (CLAUDE.md của học phần). Giới hạn của bài nêu ở trang trả lời câu hỏi trung tâm, không bắt buộc thành cột riêng.
  - Trang có tiêu đề "So sánh …", "Tổng kết: …", "Bảng …" vẫn được trần 60 khi có hình; nhãn hình dài hơn 5 âm tiết vẫn tính vào số đếm.
  - Mặt trang được nêu một giới hạn cụ thể của công cụ vừa học (vd. "chính sách tổng quát: chưa tính tay được"). Không được nêu tên hay số hiệu bài sau.
  - Ví dụ phản chứng dựng trên chính ví dụ chung (vd. cửa sổ quan sát trên đèn báo) là một lần dùng lại ví dụ chung (TB25).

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
# Báo cáo góp ý: Mạch 3, "Phần thưởng và lợi tức" (L01-3-00 → L01-3-10)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 2 cho biết tác tử học từ phần thưởng: phần thưởng chấm hành động đã chọn và có thể đến trễ. Mạch này hỏi kết quả thắng, hòa, thua được ghi thành số thế nào trên từng chuyển. Nó cũng chỉ ra vì sao một phần thưởng lẻ không đánh giá được nước đi: nước 1 và nước 4 cùng nhận 0 (L01-3-04). Mạch đi từ phần thưởng của một chuyển (3-01 → 3-03) tới lợi tức, tức tổng phần thưởng tới hết lượt (3-05, 3-06). Sau đó mạch cho cách tính lợi tức ngược từ cuối (3-07) và một cận khi lượt hữu hạn (3-08), rồi dừng ở nhận xét "một ván chưa đủ để đánh giá nước 4" (3-09).

Có hai chỗ tôi không kể lại được:
- Trước 3-04, trang không cho biết "chuyển" là gì. Các trang 3-01, 3-02, 3-03 đều dùng từ này: **không rút ra được từ trang chiếu (L01-3-01 → L01-3-03)**.
- Trang không cho biết cái cận ở 3-08 dùng để làm gì: **không rút ra được từ trang chiếu (L01-3-08)**.

### 2. Từng khái niệm

Bài không có thuật toán, nên tôi kể theo từng khái niệm: định nghĩa, ví dụ, phi ví dụ, vì sao nó giải được vấn đề, và nó khác khái niệm trước ở đâu.

**Phần thưởng (3-02, 3-03)**
- Ý tưởng: sau mỗi hành động, môi trường trả một số thực. Số đó do bài toán quy định.
- Ví dụ: ván thắng có R₁ = 0, R₂ = 1. Robot nhận −0,1 mỗi lần đi.
- Phi ví dụ:
  - "ô 9 đúng" không phải một số thực, nó là nhãn chỉ nước cần chọn.
  - "điểm cả ván" không gắn với chuyển nào.
- Hai thuộc tính còn lại không có phi ví dụ: "do bài toán quy định" và "độ lớn tối đa R_max". **Không rút ra được từ trang chiếu (L01-3-03).**
- "Chuyển" là gì: đến 3-04 tôi mới đoán được, nhờ cái ngoặc "một chuyển" dưới mũi tên "X 1, O 9". Một chuyển gồm nước của X và nước đáp của O.

**Phần thưởng trễ (3-03, 3-04)**
- Ý tưởng: mã hóa (1, 0, 0) ghi kết quả vào chuyển cuối. Tôi đoán (1, 0, 0) là bộ (thắng, hòa, thua), dựa vào thứ tự cột của bảng ở 3-01.
- Hệ quả: nước sớm (X 4) góp phần thắng nhưng nhận 0. Tôi kể được ý này nhờ tiêu đề 3-04.
- Quân X ở ô 4 trên bàn thắng được khoanh tròn nhưng không có nhãn. Tôi phải tự đoán vì sao nó được khoanh (L01-3-04).
- Phi ví dụ của phần thưởng trễ (một nơi thưởng đến ngay) và câu hỏi mà phần thưởng trễ đặt ra: **không rút ra được từ trang chiếu (L01-3-03, L01-3-04).**

**Lượt (3-04)**
- Định nghĩa: lượt kéo dài tới khi kết thúc ở thời điểm T, tối đa L chuyển.
- Ví dụ: hai thẻ T = 2 (ván thắng) và T = 1 (ván thua).
- Ở 3-04, L không có ví dụ nào. Phi ví dụ (một nhiệm vụ không có giới hạn số chuyển): **không rút ra được từ trang chiếu (L01-3-04, L01-3-08).**

**Lợi tức (3-05, 3-06)**
- Ý tưởng: thay vì nhìn một phần thưởng, cộng mọi phần thưởng từ sau bước t tới hết lượt.
- Vì sao giải được vấn đề của 3-04: hai ván cùng có R₁ = 0 nhưng lợi tức khác nhau, G₀ = 1 so với G₀ = 0.
- Khác phần thưởng ở đâu: phần thưởng chấm một chuyển, còn lợi tức chấm phần còn lại của lượt.
- Ví dụ: G₀ = 0 + 1 = 1.
- Phi ví dụ:
  - Lấy riêng R₁ làm G₀ thì thiếu thưởng cuối.
  - Lấy R₁ + R₂ làm G₂ thì sai, vì đó là phần đã nhận trước mốc 2.
- Ở 3-06, ba con số 1, 1, 0 dưới các ngoặc không ghi là G₀, G₁, G₂. Nhãn "chuyển cuối: R = G" không có chỉ số, nên đọc như thể R luôn bằng G.
- Với mã hóa (1, 0, 0), lợi tức luôn bằng phần thưởng cuối. Vậy vì sao phải lấy tổng? Tới 3-09 mới có câu trả lời, ở dòng robot "1 − 3·0,1".

**Tính ngược bằng hệ thức truy hồi (3-07)**
- Ý tưởng: lợi tức từ bước t bằng phần thưởng ngay sau t cộng với lợi tức từ bước sau.
- Cách làm, kể bằng lời: bắt đầu ở cuối lượt với lợi tức 0. Lùi từng bước; ở mỗi bước, lấy phần thưởng của chuyển đó cộng với lợi tức vừa tính ở bước sau. Ở ván thắng: t = 2 cho 0, t = 1 cho 1 + 0 = 1, t = 0 cho 0 + 1 = 1. Các ô tô vàng chỉ đúng giá trị được dùng lại.
- Vì sao đúng: "phần sau số hạng đầu là G_{t+1}".
- Khác định nghĩa ở chỗ nào, lợi ích là gì (mỗi bước chỉ một phép cộng, dùng lại kết quả của bước sau) và nó cần gì (ván đã kết thúc): **không rút ra được từ trang chiếu (L01-3-07).** Trang chỉ nói "ván đi xuôi, lợi tức tính ngược từ cuối".

**Cận của lợi tức (3-08)**
- Ý tưởng: lợi tức là tổng của không quá L số hạng, mỗi số hạng có độ lớn tối đa R_max, nên độ lớn của lợi tức bị chặn.
- Thay số: |G₀| = 1 ≤ 2 ≤ 5.
- Số 5 lấy từ đâu thì không rõ. Hình ghi "ván từ p" và "X đi tối đa 5", nhưng từ thế cờ p chỉ còn bốn ô trống, nên X đi tối đa 2 lần. **Không rút ra được từ trang chiếu (L01-3-08).**
- Phi ví dụ (lượt không có giới hạn) và mục đích của cận: **không rút ra được từ trang chiếu (L01-3-08).**

**So sánh (3-09)**
- Bảng nêu phần thưởng và lợi tức trong bốn hệ thống.
- Hình cho thấy cùng nước X 4 có thể cho G₀ = 1 hoặc G₀ = 0, tùy O đáp. Vì vậy một ván chưa đủ để đánh giá nước.
- Hai dòng có chỗ phải đoán: "Quảng cáo: số lần bấm" (một lượt ở đây là gì?) và "DQN: điểm cuối trừ điểm đầu" (vì sao tổng các thay đổi điểm lại bằng hiệu đó?).

### 3. Từng công thức chính

**Định nghĩa lợi tức: G_t = R_{t+1} + (R_{t+2} + … + R_T), với G_T = 0 (3-05)**
- G_t đo tổng điểm nhận từ sau bước t tới hết lượt.
- (1) R_{t+1} là phần thưởng ngay sau hành động ở bước t.
- (2) Nhóm còn lại là phần thưởng của mọi chuyển sau đó, tới chuyển cuối có chỉ số T.
- G_T = 0 nghĩa là tại thời điểm kết thúc không còn chuyển nào.
- Kết quả dùng để phân biệt hai ván cùng thưởng đầu (1 so với 0). Kể được từ mặt trang.

**Hệ thức truy hồi: G_t = R_{t+1} + G_{t+1}, với 0 ≤ t < T, và G_T = 0 (3-07)**
- G_{t+1} là lợi tức từ bước sau, đã tính trước khi lùi.
- G_T = 0 là điểm xuất phát của việc tính ngược.
- Điều kiện t < T: chỉ áp dụng khi còn chuyển phía sau.
- Có dòng thay số. Kể được.

**Cận: |G_t| ≤ (T − t)·R_max ≤ L·R_max (3-08)**
- |G_t| là độ lớn của lợi tức.
- R_max là độ lớn tối đa của mỗi phần thưởng (3-02).
- L là số chuyển tối đa (3-04).
- T − t là số số hạng còn lại. Trang không ghi điều này, tôi phải tự đếm từ công thức ở 3-05.
- Số 5 trong dòng thay số và việc kết quả này dùng để làm gì: **không rút ra được từ trang chiếu (L01-3-08).**

---

## Phân tích theo trang và đề xuất

Tôi đếm được 72 trang ở phần giảng (mạch 1 có 7, mạch 2 có 14, mạch 3 có 11, mạch 4 có 16, mạch 5 có 4, mạch 6 có 14, mạch 7 có 6). Deck đã chạm trần, nên mọi đề xuất dưới đây chỉ sửa trong trang, không thêm trang.

### L01-3-01: Kết quả của ván ghi bằng con số nào

- **Vấn đề 1.** Câu dẫn "Hai nước cùng nhận 0; cần biết cách chấm mỗi chuyển" là động cơ của *lợi tức* (3-04), không phải của *phần thưởng*. Câu này còn dùng giá trị 0 trước khi bảng mã hóa hiện ra. Sinh viên gặp cùng một ý ở 3-01, ở 3-04 và ở 2-08.
  - **Sửa:** viết câu dẫn theo đúng việc của trang: "Mục tiêu 'thắng ván' phải ghi thành một số sau mỗi chuyển." Câu này nối với mạch 2: tác tử chỉ nhận số.
- **Vấn đề 2.** Từ "chuyển" xuất hiện ở đây lần đầu mà không được giải thích. Hình vòng tương tác có sẵn ba mũi tên A_t, O_t, R_{t+1}, nhưng không có gì gom chúng thành "một chuyển".
  - **Sửa:** thêm một ngoặc trên hình, ôm mũi tên hành động và mũi tên phần thưởng, nhãn "một chuyển". Nếu muốn rõ hơn, thay hình bằng dải nhỏ lấy lại từ 2-05: bàn p → mũi tên "X 4, O 1" → bàn q, ngoặc dưới ghi "một chuyển (transition)". "Chuyển" là phần tử mới duy nhất của trang.
- **Vấn đề 3.** Dòng "Chuyển khác nhận 0" nằm tách khỏi bảng.
  - **Sửa:** đưa nó thành cột thứ tư của bảng: "chưa hết ván → 0". Như vậy (1, 0, 0) cùng giá trị 0 giữa ván nằm chung một chỗ, và thứ tự (thắng, hòa, thua) được ghi rõ để dùng lại ở 3-03.

### L01-3-02: Phần thưởng

- "Độ lớn tối đa R_max" đang được trình bày như một thuộc tính sẵn có của mọi phần thưởng. Thực ra đó là giả thiết, và cận ở 3-08 dựa vào nó.
  - **Sửa:** tách ra một dòng riêng "Giả thiết: độ lớn ≤ R_max", tận dụng nhãn "Giả thiết:" có trong danh sách được phép. Sinh viên sẽ thấy cận ở 3-08 phụ thuộc vào giả thiết nào.
- Trang chỉ có chữ. Có thể thêm một hình tượng trưng rất nhỏ: một mũi tên S_t → S_{t+1}, gắn thẻ vàng R_{t+1}, dùng cùng màu với mũi tên phần thưởng ở 3-01.

### L01-3-03: Phần thưởng, ví dụ và phi ví dụ

- **Vấn đề 1.** Định nghĩa ở 3-02 có ba thuộc tính, nhưng bảng chỉ kiểm hai: "một số thực" và "mỗi chuyển một số". Thuộc tính "do bài toán quy định" không có phi ví dụ.
  - **Sửa:** dùng lại phi ví dụ sinh viên đã gặp ở 2-05 ("X tự sửa sổ ghi"). Có thể thêm hàng "X tự cộng 1 khi chiếm ô giữa | do bài toán quy định". Nếu trang đã sát trần thì thay hàng robot bằng hàng này, vì robot còn xuất hiện ở 3-09.
- **Vấn đề 2.** "Phần thưởng trễ" là một từ khóa ở trang tiêu đề mạch, nhưng chỉ có một dòng. Dòng đó không có phi ví dụ, không có phân loại, và không nói nó đặt ra câu hỏi gì.
  - **Sửa:** viết lại dòng này thành dạng định nghĩa kèm đối chiếu, không thêm ký hiệu: "Phần thưởng trễ: (1, 0, 0) chỉ ghi kết quả ở chuyển cuối; quảng cáo trả thưởng ngay sau lần hiện." Đây cũng là một cách phân loại (thưởng cuối lượt so với thưởng ngay), và khớp với 6-08 ("thưởng ngay → không cần gán công").
- **Lưu ý về mật độ.** Theo cách đếm của tôi, trang có khoảng 44 âm tiết nếu tính cả tiêu đề cột bảng, tức sát hoặc vượt trần 40. Trang cũng đã có 4 ký hiệu nội dòng. Nên kiểm bằng `deck_lint.py`. Nếu vượt, bỏ cụm "mỗi lần đi" ở hàng robot hoặc rút gọn tiêu đề cột.

### L01-3-04: Một phần thưởng không phân biệt nước 1 với nước 4

- Hình rất tốt: hai hàng dùng chung trục thời gian, hai thẻ R₁ = 0 được căn thẳng, có thẻ T. Có ba chỗ thiếu:
  1. **Quân X ở ô 4 được khoanh nhưng không có nhãn.** Đây chính là thông điệp phần thưởng trễ.
     - **Sửa:** kẻ một mũi tên đứt từ thẻ R₂ = 1 ngược về quân X ở ô 4, nhãn "góp vào thắng, nhận R₁ = 0". Dòng dưới trang ghi: "Phần thưởng trễ: R₁ không cho biết nước 4 góp vào thắng." Như vậy khái niệm ở 3-03 có hình, và câu hỏi gán công được đặt ra trên ví dụ chung.
  2. **L xuất hiện ở đây nhưng không có ví dụ nào, và tới 3-08 mới được dùng.** Trang đang có hai phần tử mới: lượt (với T) và L.
     - **Sửa:** chỉ giữ "Lượt (episode): tới khi kết thúc ở T." Chuyển L sang 3-08, đúng chỗ nó được dùng.
  3. Ngoặc "một chuyển" là nơi duy nhất định nghĩa "chuyển", nhưng nó đến sau ba trang đã dùng từ này. Phần này đã xử lý ở góp ý cho 3-01.

### L01-3-05: Lợi tức

- **Thứ tự đọc bị đứt.** Câu "Định nghĩa. Lợi tức (return) từ bước t:" kết thúc bằng dấu hai chấm, nhưng ngay sau nó là đoạn "Trực quan. …", còn công thức nằm tận cuối trang.
  - **Sửa:** đặt công thức ngay dưới dòng định nghĩa, rồi mới tới dòng Trực quan. Hoặc đưa dòng Trực quan xuống dưới chú thích (1), (2).
- Với mã hóa (1, 0, 0), lợi tức luôn bằng phần thưởng cuối, nên sinh viên dễ hỏi "cộng để làm gì".
  - **Sửa:** trên hình, ghi thêm dưới hai ngoặc G₀: "giữa ván thưởng 0, nên G₀ = thưởng cuối". Dòng robot ở 3-09 sẽ cho thấy lúc nào tổng thật sự khác thưởng cuối.

### L01-3-06: Lợi tức, ví dụ và phi ví dụ

- **Vấn đề 1: hình không đọc được nếu không có chữ ở nơi khác.**
  - Ba con số 1, 1, 0 dưới các ngoặc không ghi là G₀, G₁, G₂.
  - Nhãn "chuyển cuối: R = G" thiếu chỉ số, nên đọc như một khẳng định chung, mà khẳng định chung đó sai.
  - Vòng tròn "thiếu thưởng cuối" và vạch "đã nhận trước" chồng lên cùng hai mũi tên đã tô mờ, nên khó biết đâu là ví dụ, đâu là phi ví dụ.
  - **Sửa:** chia hình thành hai dải chung trục thời gian 0, 1, 2:
    - Dải **Ví dụ** có ba ngoặc ghi "G₀ = 0 + 1 = 1", "G₁ = R₂ = 1 (chuyển cuối)", "G₂ = 0".
    - Dải **Phi ví dụ** có hai ngoặc gạch chéo đỏ: "R₁ = 0 ≠ G₀: thiếu R₂" và "R₁ + R₂ ≠ G₂: đã nhận trước mốc 2".
- **Vấn đề 2: "Câu hỏi:" đã có lời đáp trên hình trước khi được hỏi.** Vạch đứng ở mốc 2, nhãn "đã nhận trước" và ngoặc "0" hiện trước hộp câu hỏi.
  - **Sửa:** cho phi ví dụ thứ hai (vạch đứng và G₂ = 0) hiện cùng lượt bấm với "Lời giải:". Câu hỏi khi đó buộc sinh viên tự áp dụng quy ước G_T = 0.

### L01-3-07: Ví dụ, tính lợi tức ngược bằng hệ thức truy hồi

- Tiêu đề bắt đầu bằng "Ví dụ:", nhưng trang mở đầu bằng "Mệnh đề." và chứa kết quả chính của mạch.
  - **Sửa:** đổi tiêu đề thành "Hệ thức truy hồi của lợi tức". Mạch 7 cũng gọi kết quả này đúng tên ở bảng 7-02.
- Bảng chạy tay có các ô tô vàng là tốt, nhưng không có gì cho thấy giá trị trong ô vàng đến từ hàng trên.
  - **Sửa:** vẽ mũi tên cong từ ô G_t của hàng trên xuống ô vàng của hàng dưới, hiện cùng lượt bấm. Cách khác tốt hơn: đặt bảng thành ba cột t = 0, 1, 2 trên cùng trục với hình ở 3-06 và cho mũi tên chạy từ phải sang trái. Hình ảnh "ván đi xuôi, lợi tức tính ngược" khi đó hiện ra trực tiếp.
- Trang không nói tính ngược hơn cộng trực tiếp ở đâu, và cần điều kiện gì.
  - **Sửa:** thêm một dòng "Nhận xét. Mỗi bước một phép cộng, dùng lại G_{t+1}; cần ván đã kết thúc." Trang còn chỗ, trần là 40. Nửa sau của dòng là giới hạn cụ thể của công cụ vừa học. Nó dẫn sang câu mở 4-01 ("Lợi tức biết sau ván; nước phải chọn trước").

### L01-3-08: Cận của lợi tức trên lượt hữu hạn

- **Vấn đề 1: số L = 5 không có đường tính.** Hình ghi "ván từ p" và "X đi tối đa 5", nhưng từ p X chỉ đi tối đa 2 lần.
  - **Sửa:** đổi nhãn thành "L = 5: từ bàn trống". Ván từ bàn trống có 9 ô, X đi tối đa 5 nước. Hai ô đầu ghi thêm "R₁", "R₂" để sinh viên biết số 0 và 1 là phần thưởng, không phải số nước.
- **Vấn đề 2: chứng minh thiếu bước đếm số hạng.** Câu "độ lớn của tổng không vượt tổng các độ lớn" chưa nói vì sao lại ra (T − t)·R_max.
  - **Sửa:** "Chứng minh. G_t có T − t số hạng, mỗi số hạng có độ lớn ≤ R_max."
- **Vấn đề 3: không có phi ví dụ, không có mục đích.**
  - **Sửa:** thay câu "Cận này cần số chuyển có giới hạn" bằng "Lưu ý: robot không giới hạn lệnh, kẹt ở mép thì lợi tức giảm không chặn." Dòng này nêu giới hạn cụ thể của công cụ, không nhắc bài sau. Nó khớp với H1 ở 6-07 ("cận cần L hữu hạn, lượt có thể vô hạn → định lại lợi tức").
- **Mật độ.** Theo cách đếm của tôi, trang hiện có khoảng 35 âm tiết, vượt trần 30 của trang có hình. Để vừa trần sau khi sửa: rút dòng đầu thành "Ở cờ R_max = 1", vì R_max đã định nghĩa ở 3-02 và dòng Chứng minh đã nói lại cận cho từng số hạng. Tổng còn khoảng 28 âm tiết và 4 ký hiệu nội dòng.

### L01-3-09: So sánh phần thưởng và lợi tức

- **Dòng DQN mâu thuẫn với 5-02.** Ở 5-02, phần thưởng của DQN là "điểm đã cắt" (+1/−1). Khi đó lợi tức không còn là "điểm cuối trừ điểm đầu".
  - **Sửa:** ghi "Atari: thay đổi điểm, trước khi cắt" và thêm chú thích nhỏ "tổng các thay đổi = điểm cuối − điểm đầu".
- **Dòng quảng cáo thiếu định nghĩa lượt và thiếu nguồn.** "Số lần bấm" ngầm hiểu một lượt có nhiều lần hiện. Nhưng 6-08 dùng quảng cáo như bài toán mỗi lượt một lần chọn, nên lợi tức chỉ là 0 hoặc 1.
  - **Sửa:** chọn một trong hai cách và giữ nhất quán. Một là ghi "một phiên nhiều lần hiện: số lần bấm" kèm nguồn. Hai là ghi "một lần hiện: 1 nếu bấm".
- **Hình nhánh X 4 mang một ý khác với bảng.** Ý đó là lợi tức phụ thuộc nước đáp của O. Đây là cầu nối sang mạch 4, nên đáng được làm rõ.
  - **Sửa:** vẽ đủ ba nhánh O 1, O 6, O 9 như ở 4-09, ghi G₀ ∈ {1, 0, 0}, và đặt nhãn ở điểm phân nhánh "O chọn, X không điều khiển". Dòng kết "Một ván chưa đủ để đánh giá nước 4" khi đó có đủ cơ sở trên hình.

### L01-3-10: Bài tập

- Đề tốt: câu (b) kiểm đúng chỗ dễ nhầm, rằng G_t tính cả các khoản phạt còn ở phía trước.
- Có thể thêm một hình nhỏ: dãy bốn ô, ghế nằm giữa ô 2 và ô 3, dưới mỗi chuyển ghi phần thưởng (0, −1, 0, 1). Trang còn chỗ dưới trần 30.

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Điểm trừ | Cách sửa (trong luật) |
|---|---|---|---|
| 3-01 → 3-03 | Hiểu trực quan; Mạch dẫn dắt | "Chuyển" được dùng trước khi định nghĩa, chỉ ngầm rõ ở 3-04 | Ngoặc "một chuyển" trên hình 3-01 |
| 3-01 | Ý đồ; Mạch dẫn dắt | Câu dẫn là động cơ của lợi tức, lặp lại ở 3-04 và 2-08; không nói vì sao cần số trên từng chuyển | Câu dẫn "Mục tiêu thắng ván phải ghi thành số sau mỗi chuyển" |
| 3-03, 3-04 | Hiểu trực quan; Từ lý thuyết đến bài toán con | Phần thưởng trễ không có phi ví dụ và không dẫn tới câu hỏi gán công; vòng khoanh quân X ở ô 4 không có nhãn | Dòng định nghĩa kèm đối chiếu "quảng cáo: thưởng ngay"; mũi tên và nhãn trên hình 3-04 |
| 3-03 | Hiểu trực quan | Thuộc tính "do bài toán quy định" không có phi ví dụ | Hàng "X tự cộng 1 khi chiếm ô giữa" |
| 3-04 | Mạch dẫn dắt | L đến sớm, không có ví dụ; trang có hai phần tử mới | Chuyển L sang 3-08 |
| 3-05 | Trực quan hóa | Định nghĩa và công thức bị tách nhau bởi dòng Trực quan | Đặt lại thứ tự |
| 3-06 | Trực quan hóa; Liên kết ví dụ–toán | Ngoặc không ghi G₀, G₁, G₂; nhãn "R = G" thiếu chỉ số; ví dụ và phi ví dụ chồng lên nhau; câu hỏi bị lộ đáp án | Hai dải Ví dụ / Phi ví dụ; phi ví dụ thứ hai hiện cùng Lời giải |
| 3-07 | Từ lý thuyết đến bài toán con; Trực quan hóa | Không nói lợi ích và giới hạn (cần ván kết thúc); không có mũi tên tính ngược; tiêu đề "Ví dụ:" không khớp nội dung | Thêm dòng Nhận xét, mũi tên phải → trái, đổi tiêu đề |
| 3-08 | Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Mạch dẫn dắt | L = 5 không có đường tính; thiếu bước "T − t số hạng"; không có phi ví dụ, không có mục đích; có thể vượt trần âm tiết | Nhãn "từ bàn trống", dòng Chứng minh, dòng Lưu ý về robot không giới hạn lệnh |
| 3-09 | Mạch dẫn dắt (nhất quán) | DQN mâu thuẫn với 5-02; "lượt" của quảng cáo không rõ, mâu thuẫn với 6-08, thiếu nguồn | Sửa hai dòng; vẽ đủ ba nhánh O |

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật: mọi đề xuất ở trên đều sửa trong trang. Còn hai câu hỏi về nội dung, không tính vào điểm:

1. Deck đang có đúng 72 trang. Nếu tác giả muốn "phần thưởng trễ" có đủ khung GC-RL-23 trên một trang riêng (định nghĩa, ví dụ, phi ví dụ, phân loại), sẽ phải gộp hoặc bỏ một trang khác. Tôi đề xuất phương án trong trang (3-03 và 3-04). Tác giả có coi như vậy là đủ không?
2. Ở 3-08, L = 5 được hiểu là giới hạn của cả ván từ bàn trống, hay tác giả muốn dùng ván từ p (khi đó L = 2)? Hình hiện ghi cả hai ý cùng lúc.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: từ 3-04 và 3-05 thấy vì sao cần lợi tức, nhưng vì sao phải ghi số trên từng chuyển (3-01) và vì sao cần cận (3-08) thì phải dựa vào kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: phần thưởng và lợi tức có đủ định nghĩa, ví dụ, phi ví dụ; còn phải đoán "chuyển" (3-01 → 3-03), phần thưởng trễ (không có phi ví dụ, vòng khoanh ở 3-04 không nhãn) và lượt (không có phi ví dụ). |
| Mạch dẫn dắt | 7,5 | Giữa 7 và 8: mỗi trang đẩy câu hỏi thêm một bước, nhưng hơn một chỗ chuyển thiếu lý do: câu dẫn 3-01 trùng 3-04, L đến sớm ở 3-04, 3-08 không có động cơ, 3-09 mâu thuẫn với 5-02 và 6-08. |
| Trực quan hóa | 8 | Mốc 8: hình 3-04, 3-05, 3-09 mang ý chính; hình 3-06 và 3-08 không đọc được nếu không có chữ ở nơi khác, và bảng 3-07 thiếu mũi tên tính ngược. |
| Liên kết ví dụ–toán | 8 | Mốc 8: mọi công thức có dòng thay số, nhưng ý nghĩa của T − t không ghi trên trang và số 5 ở 3-08 không có đường tính. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa 8 và 9: hệ thức truy hồi có đủ chứng minh, trực quan và bảng; cận có ý tưởng chứng minh nhưng thiếu bước đếm số hạng và có ví dụ lệch số. |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa 7 và 8: cận ngầm dẫn tới lượt vô hạn, và nhánh X 4 dẫn tới kỳ vọng; nhưng phần thưởng trễ (gán công) và hệ thức truy hồi (cần ván kết thúc, dùng lại phần còn lại) không được nối với câu hỏi nào của học phần. |
