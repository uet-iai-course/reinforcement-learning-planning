# Nhận xét của Claude CLI (thay Codex): mạch 5 "Ứng dụng của Học tăng cường", Bài 01 (2026-12-26)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` tại `2645f0d` cộng thay đổi chưa commit; 4 trang (L01-5-00, L01-5-01, L01-5-02, L01-5-03).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 7,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Ứng dụng của Học tăng cường" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html#/5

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
Ảnh đính kèm là 4 trang của phần này, đúng thứ tự trình chiếu (L01-5-00, L01-5-01, L01-5-02, L01-5-03), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý: Mạch 5 "Ứng dụng của Học tăng cường" (L01-5-00 → L01-5-03)

## Kể lại như sinh viên

*(Chỉ dựa trên ảnh và chữ của 4 trang, cộng với những gì các mạch 1–4 đã dạy.)*

### 1. Ý đồ của phần này

Mạch này đưa các thành phần đã học (tác tử, môi trường, tín hiệu học, phần thưởng, lợi tức) vào hệ thống thật. Mạch mở bằng InstructGPT (L01-5-01): mô hình ngôn ngữ là tác tử, còn bộ chấm thuộc môi trường. Sau đó mạch so sánh năm hệ thống theo nguồn phần thưởng mà người thiết kế chọn (L01-5-02) và dừng ở một bài tập Atari (L01-5-03).

- **Vì sao cần đọc mạch này** (cách chọn phần thưởng thì ảnh hưởng gì, mạch dẫn tới câu hỏi nào): **không rút ra được từ trang chiếu (L01-5-00, L01-5-02).** Trang chỉ cho thấy "mỗi hệ thống chọn một kiểu thưởng". Không câu nào nói rằng chọn khác đi thì có thể học ra chính sách khác.
- **"Bốn thành phần của một ứng dụng"** (từ khóa L01-5-00, tiêu đề L01-5-01) là bốn thứ nào: **không rút ra được từ trang chiếu (L01-5-00, L01-5-01, L01-5-03).** Hình L01-5-01 có bốn nhãn ký hiệu S₀, A₀, R₁, G₀, nhưng có tới sáu khối và nhãn chữ. Bài tập L01-5-03(c) lại liệt kê năm mục: tác tử, môi trường, quan sát, hành động, phần thưởng.

### 2. Các khái niệm xuất hiện (bài không có thuật toán, nên kể theo khung định nghĩa – ví dụ – phi ví dụ – tính chất)

**a. Mô tả một ứng dụng bằng các thành phần**
- *Định nghĩa:* không rút ra được từ trang chiếu (L01-5-01). Trang không nói "mô tả" nghĩa là phải chỉ ra những gì.
- *Ví dụ:* InstructGPT. Môi trường đưa câu lệnh, mô hình ngôn ngữ chọn một câu trả lời, bộ chấm cho điểm R₁, rồi lượt kết thúc.
- *Phi ví dụ:* không có cho chính khái niệm "ứng dụng Học tăng cường". Câu "bộ chấm thuộc môi trường" chỉ là phi ví dụ của *tác tử*, đã học ở mạch 2.
- *Khác ví dụ cờ caro:* chỉ một chuyển, không có phần thưởng trễ, phần thưởng do một bộ chấm học được trả về chứ không do luật chơi. Ý này tự suy được từ hình và câu "Lượt kết thúc sau khi chấm".

**b. Phần thưởng học từ sở thích con người (bộ chấm)**
- *Định nghĩa:* chỉ có nhãn "học từ người so sánh". Người so sánh cái gì với cái gì, bộ chấm học điều gì từ đó: **không rút ra được từ trang chiếu (L01-5-01).**

**c. Phân loại theo nguồn phần thưởng (L01-5-02)**
- *Ví dụ:* kết quả ván (TD-Gammon, AlphaGo), điểm trò chơi (DQN), khách hàng (quảng cáo), sở thích người (InstructGPT). Bốn nhóm này khớp với ba từ khóa còn lại của L01-5-00, dù tên gọi khác ("khách hàng" so với "hành vi người dùng").
- *Phi ví dụ:* không có.
- *Tính chất:* TD-Gammon cho thua 0, AlphaGo cho thua −1. Sự khác biệt này có làm đổi chính sách tốt nhất hay không: **không rút ra được từ trang chiếu (L01-5-02).**

**d. Cắt phần thưởng của DQN**
- *Định nghĩa (từ hình):* khi học, điểm tăng dương thành +1, âm thành −1. Ví dụ +10 và +200 cùng thành +1.
- *Vì sao phải cắt:* **không rút ra được từ trang chiếu (L01-5-02).**
- *Hệ quả lên lợi tức và lên chính sách học được:* **không rút ra được từ trang chiếu (L01-5-02).** Lời giải chỉ nói "khi đánh giá, giữ điểm gốc". Sinh viên thấy hai con số khác nhau (thưởng khi học và điểm khi đánh giá) nhưng không biết điều đó có vấn đề gì.

**e. Ghép bốn ảnh (L01-5-03)**
- Một khung hình không cho biết bóng đang bay hướng nào. Bốn khung t−3 … t cho thấy bóng đi lên sang phải. Sinh viên tự nối được với "trạng thái khác quan sát" của L01-2-06. Hình làm tốt việc này.

### 3. Công thức chính: G₀ = R₁ (L01-5-01)

- **G₀** là lợi tức tính từ bước 0. **R₁** là điểm bộ chấm trả về sau câu trả lời A₀. Hai vế bằng nhau vì lượt dừng sau một chuyển: theo hệ thức truy hồi L01-3-07, G₀ = R₁ + G₁ với G₁ = 0. Trang không ghi bước này, nhưng câu "Lượt kết thúc sau khi chấm: lợi tức là phần thưởng duy nhất" đủ để suy ra.
- **S₀** gắn trên mũi tên "câu lệnh". Ở L01-2-04, mũi tên từ môi trường về tác tử mang nhãn O_t, còn S_t nằm trong môi trường. Vì sao ở đây là S₀ (có phải vì câu lệnh được thấy đầy đủ): **không rút ra được từ trang chiếu (L01-5-01).**
- Hình vẽ ngoặc "lợi tức G₀" dưới cả sơ đồ không gian (từ khối tác tử sang khối môi trường), trong khi ở mạch 3 lợi tức là ngoặc trên trục thời gian. Đọc như vậy dễ hiểu nhầm G₀ là "cả hệ thống".
- Không có dòng thay số nào: chưa có R₁ cụ thể, cũng chưa có lợi tức nào tính từ thưởng đã cắt.

---

## Nhận xét theo trang

### L01-5-00 (trang tiêu đề mạch)
Có bốn từ khóa, đúng NT-RL-18. Từ khóa đầu, "bốn thành phần của một ứng dụng", hứa một kiến thức mà các trang sau không giao (xem L01-5-01).

### L01-5-01: Ví dụ InstructGPT
**Điểm tốt:** sơ đồ cùng bố cục với vòng tương tác của bài. Bộ chấm được đặt rõ trong môi trường, có dấu kết thúc. Đây là trang mang ý chính tốt nhất của mạch.

**Vấn đề:**
1. *(Hiểu trực quan thuật toán, Ý đồ của mạch)* Trang không nêu bốn thành phần, nên tiêu đề "bằng bốn thành phần" treo. Bài tập L01-5-03(c) lại liệt kê năm mục.
2. *(Mạch dẫn dắt: lệch trình tự GC-RL-23)* Trang vào thẳng ví dụ mà không có định nghĩa "mô tả một ứng dụng". Cả mạch không có phi ví dụ.
3. *(Liên kết ví dụ–toán)* Nhãn S₀ lệch quy ước O_t của L01-2-04. Ngoặc G₀ đặt trên sơ đồ không gian chứ không trên trục thời gian.
4. *(Trực quan hóa)* "học từ người so sánh" chỉ là một dòng chữ. Quá trình học từ so sánh không được vẽ.

**Đề xuất** (giữ trần 30 âm tiết, không thêm trang):
- **Đánh số ①–④ ngay trên hình**, mỗi số gắn vào đúng khối hoặc mũi tên ứng với một thành phần. Nhãn chỉ một hai âm tiết nên không tính vào số đếm. Sửa L01-5-03(c) theo đúng danh sách đó. Danh sách cụ thể do tác giả chốt (xem Câu hỏi cho tác giả).
- **Đổi S₀ thành O₀**, kèm nhãn ngắn "thấy đủ câu lệnh" (4 âm tiết).
- **Thay ngoặc G₀ bằng một trục thời gian nhỏ dưới sơ đồ**, dùng lại kiểu hình L01-3-05: mốc 0, một mũi tên R₁, mốc 1 có dấu dừng và nhãn "G₁ = 0", ngoặc dưới ghi "G₀ = R₁ + G₁ = R₁". Khi đó câu ⟨bấm 4⟩ "Lượt kết thúc sau khi chấm…" (13 âm tiết) do hình đảm nhận và có thể bỏ.
- **Dùng 13 âm tiết vừa giải phóng cho một phi ví dụ:** "Câu trả lời mẫu do người viết: nhãn, không là phần thưởng." (12 âm tiết). Câu này nối thẳng với bảng ví dụ và phi ví dụ ở L01-2-09 và cho sinh viên thấy InstructGPT có cả một bước học có giám sát.
- **Thêm hình nhỏ trong ô bộ chấm:** hai câu trả lời a, b; một biểu tượng người chọn b; mũi tên tới "điểm b > điểm a". Mọi nhãn ≤ 5 âm tiết. Hình này làm cho từ khóa "phần thưởng học từ sở thích con người" có nội dung.

### L01-5-02: So sánh cách người thiết kế chọn phần thưởng
**Điểm tốt:** bảng làm đúng việc phân loại. Hình cắt thưởng gọn, ô vàng khoanh hai giá trị +1 cho thấy ngay chỗ mất thông tin. "Câu hỏi:" có mặt đúng luật.

**Vấn đề:**
1. *(Từ lý thuyết đến thuật toán, Ý đồ của mạch)* Câu hỏi dừng ở "không phân biệt được hai mức tăng". Trang không đi tiếp tới điều quan trọng: thưởng đã cắt có thể **xếp chính sách khác** với điểm gốc. Đây đúng là câu hỏi mà L01-6-02 ("tìm thưởng xếp chính sách như mục tiêu") sẽ giải, nhưng mạch 5 không gieo nó.
2. *(Liên kết ví dụ–toán)* Không có dòng thay số nối việc cắt thưởng với lợi tức.
3. *(Cân bằng trực giác–chứng minh)* Không có lý do vì sao DQN cắt thưởng, cũng không có lý do vì sao đánh giá theo điểm gốc.
4. *(Liên kết ví dụ–toán)* Hai dòng TD-Gammon (thua 0) và AlphaGo (thua −1) đặt cạnh nhau mà không có nhận xét. Sinh viên dễ tưởng chúng khác nhau về bản chất. Thực ra khi không có hòa, lợi tức kỳ vọng lần lượt là p và 2p − 1, với p là xác suất thắng, nên hai cách xếp chính sách như nhau. Ý này là cầu nối tự nhiên sang L01-6-03/04, nơi có hòa thì cách mã hóa mới làm đổi nước đi.
5. *(nhỏ)* Chữ ở cột nguồn không khớp từ khóa L01-5-00: "khách hàng" so với "hành vi người dùng", "sở thích người" so với "sở thích con người". Bảng cũng không ghi nguồn (Tesauro 1995; Silver và cộng sự 2016; Mnih và cộng sự 2015) dù NT-RL-14 đòi "ứng dụng thực tế có nguồn".

**Đề xuất** (trang "So sánh", trần 60; ước lượng hiện ở khoảng 58–60, nên mỗi chỗ thêm đều đi kèm chỗ bớt):
- **Vẽ lại hình cắt thưởng thành hai lượt chơi** thay cho hai ô điểm rời:
  - Hàng A: một lần +200, sau khi cắt còn +1, cuối hàng "G = 1".
  - Hàng B: ba lần +10, sau khi cắt thành +1 +1 +1, cuối hàng "G = 3".
  - Cột phải ghi điểm gốc: "200" và "30".
  - Nhãn khối cắt thêm "cùng thang mọi trò" (5 âm tiết, không tính) để trả lời vì sao cắt.
- **Đổi Câu hỏi và Lời giải:**
  - Câu hỏi: "sau khi cắt, lượt nào có lợi tức lớn hơn?" (9 âm tiết, bằng câu hiện tại).
  - Lời giải: "B: 3 > 1, nhưng điểm gốc A hơn: thưởng cắt có thể đổi thứ tự." (khoảng 14 âm tiết, nhiều hơn hiện tại khoảng 6).

  Đây là dòng thay số còn thiếu, và nó đặt sẵn câu hỏi cho mạch 6 mà không cần nêu tên mạch sau.
- **Bớt chữ để bù:** "Nguồn phần thưởng" thành "Nguồn" (−3), "kết quả ván" thành "kết quả" ở hai dòng (−2), "điểm trò chơi" thành "điểm số" (−1).
- **Đặt một ngoặc đứng bên phải hai dòng TD-Gammon/AlphaGo**, nhãn "không hòa: xếp như nhau" (5 âm tiết, không tính).
- **Tô ba dải màu nền cho các dòng** theo đúng chữ của từ khóa: "kết quả, điểm số" / "hành vi người dùng" / "sở thích con người" (mỗi nhãn ≤ 5 âm tiết). Cột "Nguồn" khi đó chỉ cần chữ ngắn. Bảng và trang tiêu đề mạch sẽ khớp nhau từng chữ.

### L01-5-03: Bài tập Atari
**Điểm tốt:** bốn khung t−3 … t với quả bóng đổi chỗ là hình tốt nhất của mạch. Hình gợi đúng câu (a) mà không trả lời hộ. Ba câu hỏi gom lại được mạch 2 (quan sát và trạng thái), mạch 4 (có hay phi mô hình) và bài tập L01-4-15 (thử lệnh khác).

**Vấn đề:**
- *(Hiểu trực quan thuật toán)* Câu (c) liệt kê năm mục, mâu thuẫn với "bốn thành phần".
- *(nhỏ)* Trang không ghi nguồn Mnih và cộng sự (2015). Trang đang ở khoảng 59/60 âm tiết.

**Đề xuất:**
- Sửa (c) theo danh sách bốn thành phần đã chốt ở L01-5-01, giữ chữ "khi học" để nối với hình cắt thưởng của L01-5-02.
- Rút "DQN ghép bốn ảnh, không mô phỏng trước." thành "DQN không mô phỏng trước." (vì hình đã ghi "ghép bốn ảnh"), lấy chỗ cho "Mnih và cộng sự (2015)".

---

## Điểm trừ theo tiêu chí (tóm tắt)

| Mã trang | Tiêu chí | Điểm trừ | Cách sửa trong luật |
|---|---|---|---|
| L01-5-00, L01-5-01, L01-5-03 | Hiểu trực quan thuật toán; Ý đồ của mạch | "Bốn thành phần" không được nêu; bài tập (c) có năm mục | Đánh số ①–④ trên hình, sửa (c) |
| L01-5-01 | Mạch dẫn dắt | Lệch trình tự GC-RL-23: vào ví dụ trước khi định nghĩa; cả mạch không có phi ví dụ | Phi ví dụ "câu trả lời mẫu: nhãn", lấy chỗ từ câu ⟨bấm 4⟩ đã chuyển vào hình |
| L01-5-01 | Liên kết ví dụ–toán | S₀ lệch quy ước O_t; ngoặc G₀ không trên trục thời gian | O₀ kèm "thấy đủ câu lệnh"; trục thời gian G₀ = R₁ + G₁ |
| L01-5-01 | Trực quan hóa | Học từ so sánh chỉ là chữ | Hình nhỏ a/b, người chọn, điểm b > a |
| L01-5-02 | Từ lý thuyết đến thuật toán; Ý đồ của mạch | Cắt thưởng không dẫn tới câu hỏi "thưởng có xếp chính sách đúng mục tiêu" | Hình hai lượt A/B, Câu hỏi về lợi tức |
| L01-5-02 | Liên kết ví dụ–toán | Không có dòng thay số; mã hóa 1/0 và 1/−1 không được nối với lợi tức kỳ vọng | "B: 3 > 1, nhưng điểm gốc A hơn"; nhãn "không hòa: xếp như nhau" |
| L01-5-02 | Cân bằng trực giác–chứng minh | Không có lý do vì sao cắt, vì sao đánh giá theo điểm gốc | Nhãn "cùng thang mọi trò" |
| L01-5-02 | Mạch dẫn dắt (nhỏ) | Từ InstructGPT chuyển sang bảng mà không có câu nối "phần thưởng là lựa chọn thiết kế" | Dải màu theo từ khóa L01-5-00 cho bảng khớp với tiêu đề mạch |

---

## Câu hỏi cho tác giả

1. **Bốn thành phần là những gì?** Hình L01-5-01 gợi ý (quan sát, hành động, phần thưởng, lợi tức) trong khung tác tử–môi trường. Bài tập L01-5-03(c) gợi ý năm mục. Mục tiêu L01-1-04 ghi "bốn". Cần chốt một danh sách để đánh số trên hình và sửa (c). Đây là quyết định nội dung, không phải chuyện luật.
2. **Một trang định nghĩa riêng?** Nếu muốn có trang riêng "Định nghĩa + phi ví dụ" cho "mô tả một ứng dụng", đặt trước L01-5-01, thì deck đang ở đúng trần 72 trang (7 + 14 + 11 + 16 + 4 + 14 + 6). Phải gộp hay bỏ một trang khác, chẳng hạn gộp L01-2-11 (ba hệ thống trong vòng tương tác) với L01-5-02. Việc này đổi vai trò "liên hệ thực tế" của mạch 2, nên cần tác giả quyết. Các đề xuất ở trên giữ nguyên 4 trang.
3. **Móc tới các phần sau.** Luật cấm nêu tên hay số hiệu bài sau, nên mạch 5 chỉ nêu được *khó khăn* ("thưởng cắt có thể đổi thứ tự", "mục tiêu khó viết thành số"). Mối nối tường minh tới H7 hay phần VII vẫn để ở L01-6-07/09. Nếu tác giả muốn một cột "khó khăn chính" trong bảng L01-5-02, trang sẽ vượt trần 60 âm tiết trừ khi bỏ cột "Nguồn". Điểm này không tính vào điểm.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa mốc 7 và 8: thấy được việc của mạch (mô tả hệ thống thật, phần thưởng là lựa chọn thiết kế), nhưng vì sao cần và mạch dẫn tới câu hỏi nào thì không rút ra được từ L01-5-00…02. "Bốn thành phần" không được nêu. |
| Hiểu trực quan thuật toán | 7 | Mốc 7: có ví dụ InstructGPT và bảng phân loại, nhưng khái niệm trung tâm "mô tả bằng bốn thành phần" không có định nghĩa, không có phi ví dụ, và L01-5-03(c) mâu thuẫn số lượng. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: các trang đúng và bài tập tổng hợp tốt, nhưng lệch trình tự (ví dụ trước định nghĩa, thiếu phi ví dụ) và chuyển từ L01-5-01 sang L01-5-02 thiếu lý do. |
| Trực quan hóa | 8 | Mốc 8: sơ đồ InstructGPT, hình cắt thưởng và bốn khung Atari mang ý chính; còn quá trình học từ so sánh viết bằng chữ, và ngoặc G₀ đặt trên sơ đồ không gian thay vì trục thời gian. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: G₀ = R₁ có nghĩa trên trang, nhưng nhãn S₀ lệch quy ước O_t, không có dòng thay số, và thưởng cắt không được nối với lợi tức. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: G₀ = R₁ có lý do ("lượt kết thúc sau khi chấm"), cắt thưởng có hình trực giác; còn "khi đánh giá, giữ điểm gốc" và lý do cắt thưởng thiếu căn cứ. |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa mốc 7 và 8: bài tập Atari nối được tới quan sát/trạng thái, có/phi mô hình và thử lệnh khác; nhưng cắt thưởng và phần thưởng học từ sở thích chưa dẫn tới câu hỏi "thưởng có xếp chính sách đúng mục tiêu", là câu hỏi mạch 6 sẽ giải. |
