# Nhận xét của Claude CLI (thay Codex): mạch 2 "Phương trình Bellman kỳ vọng", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `764dc98` cộng thay đổi chưa commit; 11 trang (L03-2-00, L03-2-01, L03-2-02, L03-2-03, L03-2-04, L03-2-05, L03-2-06, L03-2-07, L03-2-08, L03-2-09, L03-2-10).
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Phương trình Bellman kỳ vọng" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html#/2

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, với các yêu cầu sau.

Mạch mở đầu nêu:
- giới hạn mà Bài 02 để lại: giá trị của một chính sách tổng quát chưa tính tay được;
- ví dụ chung xe đua;
- ứng dụng thực tế có nguồn.

Phần lõi:
- Các mạch khái niệm đi theo trình tự: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra.
- Thuật toán chính là giải hệ Bellman, đi vòng rút gọn: một bước tính tay, listing, chạy tay hiện dần, trang cài đặt, trang hội tụ.
- Mỗi mạch nội dung có một "Câu hỏi:".
- Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Ranh giới với Bài 02:
- Bài 03 chỉ nhắc lại MDP, lợi tức, $v_\pi$, $q_\pi$ đã có ở Bài 02; không định nghĩa lại.
- Giả thiết phải đúng như ghi chú: $\gamma<1$, MDP hữu hạn. Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn, không chứng minh.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 11 trang của phần này, đúng thứ tự trình chiếu (L03-2-00, L03-2-01, L03-2-02, L03-2-03, L03-2-04, L03-2-05, L03-2-06, L03-2-07, L03-2-08, L03-2-09, L03-2-10), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-2-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo mạch 2: Phương trình Bellman kỳ vọng (L03-2-00 … L03-2-10)

## Kể lại như sinh viên

*(Mình đóng vai sinh viên, chỉ dựa vào ảnh và chữ trên 11 trang, cùng những gì mạch 1 đã dạy.)*

### 1. Ý đồ của phần này

Ở mạch mở đầu, bảng giá trị còn ô "?" cho chính sách chọn đều. Lý do: cách cộng chuỗi hình học của Bài 02 cần thưởng kỳ vọng không đổi theo bước, mà chọn đều thì thưởng kỳ vọng đổi. Phần này tìm một hệ thức đúng cho mọi chính sách. Lợi tức được tách thành thưởng bước đầu cộng γ lần lợi tức từ bước sau. Phần sau lại được thay bằng giá trị của trạng thái kế, và tính Markov cho phép làm vậy.

Mạch đi theo thứ tự sau:
- hình tách lợi tức (L03-2-01);
- kiểm trên π₁ tại Mát (L03-2-02);
- bổ đề "tương lai không nhớ lịch sử" (L03-2-03);
- $q_\pi$ theo $v_\pi$, rồi $v_\pi$ theo $q_\pi$ (L03-2-04 … 2-06);
- ghép thành phương trình Bellman kỳ vọng, kèm ý tưởng chứng minh (L03-2-07, 2-08);
- bản của phương trình cho $q_\pi$ (L03-2-09);
- nhận xét cuối: với chọn đều, giá trị chưa biết nằm ở cả hai vế, thành hai phương trình hai ẩn (L03-2-10).

### 2. Phương pháp: phân tích một bước (sơ đồ cập nhật)

**Ý tưởng trong một câu.** Giá trị một trạng thái là trung bình (theo chính sách, rồi theo môi trường) của "thưởng một bước cộng γ lần giá trị trạng thái kế".

**Nó làm gì, kể bằng lời:**
- Đứng ở một trạng thái, vẽ các hành động. Mỗi nhánh mang xác suất chính sách chọn hành động đó. Ở Mát dưới π₁: nhánh nhanh xác suất 1, nhánh chậm xác suất 0.
- Từ mỗi hành động, vẽ các phản hồi của môi trường: trạng thái kế, thưởng, xác suất.
- Ở mỗi lá, không cộng cả chuỗi tương lai nữa. Phần tương lai được thay bằng giá trị của trạng thái kế, nhân với γ, rồi cộng thưởng.
- Lấy trung bình các lá theo xác suất phản hồi, được giá trị của hành động.
- Lấy trung bình các hành động theo xác suất chính sách, được giá trị của trạng thái.
- Với $q_\pi$ (L03-2-09) thì cùng cây nhưng hai tầng đổi chỗ: hành động đầu đã ấn định, tầng phản hồi lên trên, tầng chính sách ở bước sau xuống dưới.

**Vì sao nó giải được vấn đề.** Phương pháp không cần thưởng kỳ vọng mỗi bước phải như nhau, tức không cần điều làm chuỗi hình học hỏng với chọn đều. Nó chỉ cần tương lai từ trạng thái kế không phụ thuộc đường đã đi. Hình hai lịch sử dồn về Mát ở L03-2-03 cho thấy điều đó: "cùng p, cùng π₁, cả hai kỳ vọng 3,5".

**Khác cách của Bài 02 ở đâu.** Bài 02 cộng hoặc liệt kê cả chuỗi phần thưởng theo thời gian. Ở đây chỉ nhìn một bước. Đổi lại, giá trị xuất hiện ở cả hai vế.

**Chỗ không kể lại được:**
- Vì sao từng mệnh đề đúng: *không rút ra được từ trang chiếu* L03-2-04 và L03-2-06. Hai trang chỉ có phát biểu, cộng trực quan "γ = 0" hoặc "chính sách tất định". Lý do chỉ nằm ngầm trong các dòng ②a, ②b, ③ của L03-2-08, và không có chữ nào nối chúng với hai mệnh đề.
- Cách lấy ra con số khi ẩn ở hai vế: không có ở mạch này, đúng với ý đồ. Nhưng Kết luận ở L03-2-02 ("không cần chuỗi hình học") làm mình tưởng phương trình đã *tính* được giá trị. Thật ra vế phải dùng lại chính 3,5 và 2,5 đã biết. Mình chỉ nhận ra điều này ở dòng cuối L03-2-10.

### 3. Các công thức chính, từng thành phần

- **Tách lợi tức (hình ở L03-2-01).** $G_t$ là mọi phần thưởng từ $R_{t+1}$. Nó bằng $R_{t+1}$ cộng γ nhân $G_{t+1}$ (mọi phần thưởng từ $R_{t+2}$). Ô "kỳ vọng = v(S_{t+1})?" là điều cần chứng minh. Đoạn xám "lịch sử $H_t$" là quá khứ trước $S_t$.
- **Bổ đề (L03-2-03).** Vế trái là lợi tức kỳ vọng khi biết toàn bộ lịch sử đến lúc đang ở $s$. Vế phải là giá trị của riêng $s$. Ý nghĩa: lịch sử không đổi kỳ vọng. Dòng thứ hai giống vậy, nhưng hành động đầu đã ấn định nên ra $q_\pi$. Mình đoán $H_t$ = (trạng thái, hành động, thưởng, …, $S_t$) từ hai ô "(M, nh, 2, M)" và "(N, ch, 1, M)". Ký hiệu này *không được viết ra trên trang* (L03-2-01, L03-2-03).
- **$q_\pi$ theo $v_\pi$ (L03-2-04).** (2) là xác suất môi trường trả về trạng thái kế $s'$ cùng thưởng $r$. (3) là thưởng nhận ngay. (4) là giá trị của $s'$, nhân γ để chiết khấu. Tổng theo $(s',r)$ là lấy trung bình mọi phản hồi. Ở "Dạng khác", $r(s,a)$ chính là (3) đã lấy trung bình. Mình phải tự đọc nó là "thưởng kỳ vọng một bước" từ công thức, vì *trên trang không có chữ nào gọi tên* nó. Dạng này cũng *không có dòng thay số nào* (L03-2-04).
- **$v_\pi$ theo $q_\pi$ (L03-2-06).** (1) là xác suất chính sách chọn $a$. Giá trị trạng thái là trung bình có trọng số của các giá trị hành động. Trong dòng thay số, 2,75 lấy từ L03-2-05. Còn 3,5 = $q(\mathrm M,\mathrm{nh})$ thì *không có đường tính trên trang* này: mình phải tự nhận ra rằng vế phải ở L03-2-02 chính là $q(\mathrm M,\mathrm{nh})$.
- **Phương trình Bellman kỳ vọng (L03-2-07).** Bốn thành phần (1) chọn, (2) phản hồi, (3) thưởng, (4) giá trị kế chiết khấu. Dòng thay số tại Nóng gắn đúng bốn nhãn, kể cả nhánh nhanh có trọng số 0 và $v(\mathrm Q) = 0$. Mình kể lại được đầy đủ.
- **Ý tưởng chứng minh (L03-2-08).**
  - ① tách lợi tức.
  - ②a lấy trung bình theo hành động đầu.
  - ②b lấy trung bình theo phản hồi đầu. Ở dòng này, $H_1$ gồm những gì (có phải $(s,a,r,s')$ không) thì *không rút ra được từ trang chiếu*.
  - ③ dùng bổ đề.
  - Việc đổi từ chỉ số $t$ (ở bổ đề) sang chỉ số 0 (ở chứng minh) dựa vào tính dừng, *nhưng trên trang không nói* điều này.
- **Bellman cho $q_\pi$ (L03-2-09).** Ngoặc "$= v_\pi(s')$" cho thấy đây là hệ thức ở L03-2-04, trong đó $v_\pi(s')$ được viết lại bằng L03-2-06. Công thức này *không có dòng thay số*.

---

## Kiểm trình tự NT-RL-14 của Bài 03

| Bước NT-RL-14 | Vị trí | Nhận xét |
|---|---|---|
| Mở đầu: giới hạn của Bài 02 | L03-1-05 (ô "?", "chưa tính được"), L03-1-09 (kết luận: chuỗi hình học cần thưởng kỳ vọng không đổi) | Đạt. L03-2-01 nhắc lại đúng ô "?". |
| Mở đầu: ví dụ chung xe đua | L03-1-06 | Đạt. Mạch 2 dùng lại π₁, γ = ½, Mát, Nóng, Quá nhiệt, không thêm ví dụ thứ hai. |
| Mở đầu: ứng dụng có nguồn | L03-1-08 (Szepesvári 2010, Bertsekas 2020) | Đạt. Trang "Vấn đề trung tâm" chen giữa ví dụ và ứng dụng là một phần của khung mở đầu, chấp nhận được. |
| Tính chất của bài toán | Mạch 2 (Bellman kỳ vọng), mạch 3 (dạng ma trận, nghiệm duy nhất) | Đạt. |
| Ý tưởng thuật toán, một lần tính tay | L03-4-01 (khử Gauss trên π₁) | Đạt. |
| Trang "Thuật toán." có listing, hàm con có tên | L03-4-02, L03-4-03 | Đạt. |
| Chạy tay hiện dần | L03-4-04 … 4-06 | Đạt. |
| Cài đặt (không mã) | L03-4-07 | Đạt. "np.linalg.solve" chỉ là tên hàm. |
| Hội tụ / đánh giá | L03-4-08 | Đạt, gộp dừng, chi phí, sai số đúng như quyết định đã chốt. |
| Câu hỏi, bài tập, bài tập tổng hợp có lời giải ở cuối | L03-4-09, 4-10; tổng hợp: L03-6-12 và 6-13 (có "Lời giải:") ở cuối mạch nội dung cuối | Đạt. |

**Ranh giới với Bài 02.** Mạch 2 không định nghĩa lại MDP, $G_t$, $v_\pi$, $q_\pi$: chúng đã có ở L03-1-02 dưới nhãn "Nhắc lại:", và L03-2-02 cũng dùng "Nhắc lại:". Riêng "Dạng khác" ở L03-2-04 đưa vào $r(s,a)$ và $p(s'\mid s,a)$ mà không có nhãn "Nhắc lại:" (xem câu hỏi cho tác giả).

**Giả thiết.** "Giả thiết chung" (MDP hữu hạn, chính sách dừng, $\gamma\in[0,1)$) khớp với ghi chú. Sự tồn tại nghiệm của phương trình tối ưu chỉ được dẫn nguồn ở L03-6-05 và L03-7-03, nằm ngoài mạch này.

**Ngoài phạm vi chấm.** L03-7-07 ghi "Bài 04: giải MDP bằng quy hoạch động.", tức nêu số hiệu một bài sau, trái quyết định đã chốt.

**Trình tự riêng của mạch 2** (vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra). Khung lớn đạt:
- vấn đề và trực giác: L03-2-01;
- ví dụ có số: L03-2-02;
- phát biểu và vận dụng: L03-2-03 … 2-09;
- kiểm tra: L03-2-08, L03-2-10.

Có ba chỗ lệch, ghi thành điểm trừ ở "Mạch dẫn dắt" bên dưới.

---

## Phân tích theo trang và đề xuất

Deck hiện có 69/72 trang. Các đề xuất dưới đây không thêm trang.

**L03-2-01.** Hình tách lợi tức rất tốt: hai ngoặc $G_t$ và γ$G_{t+1}$, cùng ô "kỳ vọng = v(S_{t+1})?" đặt đúng câu hỏi của mạch. Giữ nguyên.

**L03-2-02.** Hình ba lớp ①②③ là sợi chỉ xuyên suốt mạch: các nhãn này trùng với nhãn dòng ở L03-2-08. Có hai điểm cần sửa:
- *Công thức không mang nhãn ①②③.* Nhãn ② trên hình là "trung bình π, p", nhưng dưới số ½ chỉ ghi $p$, còn thừa số π = 1 vắng mặt. Đề xuất: ghi "π·p" dưới số ½ (hoặc viết thêm "1·(…) + 0·(…)" như L03-2-07 đã làm). Ghi ③ dưới $3{,}5$ và $2{,}5$.
- *Kết luận dễ gây hiểu sai.* "không cần chuỗi hình học" khiến sinh viên tưởng đã tính được giá trị. Đề xuất: "Kết luận: vế phải khớp $v_{\pi_1}(\mathrm M)$; bước ③ còn cần lý do." Câu này vẫn khoảng 12 âm tiết, đồng thời dẫn sang bổ đề.

**L03-2-03.** Hình "hai lịch sử, một tương lai" mang được ý của bổ đề. Đề xuất ghi trên hình, phía trên hai ô: "$h_t = (S_0, A_0, R_1, S_1)$" (một công thức, tính 1 âm tiết). Như vậy ký hiệu $H_t$ có nghĩa ngay trên trang, mà trang vẫn trong trần 30.

**L03-2-04.**
- Trang có hai phần tử mới: mệnh đề, cùng hai ký hiệu $r(s,a)$ và $p(s'\mid s,a)$. Đề xuất chuyển "Dạng khác" sang L03-2-05.
- Thay dòng "Trực quan. γ = 0: chỉ còn thưởng một bước." bằng "Trực quan. Ấn định $a$, rồi theo π: tương lai là $v_\pi(s')$ (bổ đề)." Câu mới vừa là trực giác vừa là dòng chứng minh của mệnh đề. Trang khoảng 36/40 âm tiết.

**L03-2-05.** Bỏ dòng "Bài 02 cộng cả một chuỗi để ra cùng số." (sinh viên không kiểm được). Thay bằng "Dạng khác:" có thay số:

$q_{\pi_1}(\mathrm M,\mathrm{nh}) = r(\mathrm M,\mathrm{nh}) + \gamma\sum_{s'}p\,v = 2 + \tfrac12(\tfrac12\cdot3{,}5+\tfrac12\cdot2{,}5) = 3{,}5$

Dòng này cho $r(s,a)$ một con số, và cung cấp đường tính cho số 3,5 mà L03-2-06 dùng. Trang vẫn có 2 công thức hiển thị.

**L03-2-06.** Cấu trúc "trung bình theo π của các q" đang chỉ viết bằng chữ. Đề xuất thêm một hình nhỏ bên phải: tầng trên của cây ở L03-2-02.
- Gốc là Mát. Hai cạnh mang trọng số π₁: chậm 0 (nét liền, mờ), nhanh 1 (nét đứt, đậm).
- Hai chấm hành động ghi $q$ = 2,75 và $q$ = 3,5. Tầng phản hồi thu gọn vào hai con số này.
- Nhãn dưới gốc: "$v = 0\cdot2{,}75 + 1\cdot3{,}5$".
- Không vẽ phương án chọn đều, để câu hỏi ở L03-2-10 còn kiểm được khả năng chuyển sang tình huống mới.

Chữ trên trang khoảng 25/30 âm tiết.

**L03-2-07.** Thêm ngoặc dưới tổng bên trong: "$= q_\pi(s,a)$", đối xứng với ngoặc "$= v_\pi(s')$" ở L03-2-09. Câu "Thế hệ thức $q_\pi$ vào hệ thức $v_\pi$" khi đó nhìn thấy được ngay trên công thức.

**L03-2-08.**
- Viết rõ $\mathbb E[G_1\mid H_1=(s,a,r,s')]$ ở dòng ②b.
- Ghi ngoặc "$= q_\pi(s,a)$" dưới kỳ vọng ở dòng ②a.
- Đổi chú giải thành "②a: $v$ theo $q$ · ②b–③: $q$ theo $v$". Như vậy hai mệnh đề ở L03-2-04 và L03-2-06 có chứng minh được gọi tên.
- Thay "Quy tắc lái" bằng "Chính sách" (văn phong: gọi đúng thuật ngữ đã định nghĩa).

**L03-2-09.**
- Thêm dòng thay số: $q_{\pi_1}(\mathrm M,\mathrm{ch}) = 1\cdot[1 + \tfrac12(0\cdot2{,}75 + 1\cdot3{,}5)] = 2{,}75$. Dòng này cho thấy $q$ xuất hiện ở hai vế.
- Nếu trang chật, đưa câu "tầng trên, tầng dưới đổi chỗ" vào làm tiêu đề trong hình.
- Ghi bên mũi tên "cập nhật" thêm chữ "lá → gốc".

**L03-2-10.** Đổi dòng cuối thành "Bellman tại Mát và tại Nóng: hai phương trình, hai ẩn." Câu này nói rõ hai phương trình nào, và nối thẳng sang L03-3-01.

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Vấn đề | Cách sửa |
|---|---|---|---|
| L03-2-02 | Ý đồ của mạch | "không cần chuỗi hình học" ngầm nói phương trình đã tính được giá trị, trong khi vế phải dùng lại chính $v_{\pi_1}$. | Sửa Kết luận như ở trên. |
| L03-2-02 → 2-03 | Mạch dẫn dắt | Chuyển sang bổ đề không có lý do trên trang: không chữ nào nói bổ đề là để biện minh bước ③. | Như trên: "bước ③ còn cần lý do". |
| L03-2-04 | Mạch dẫn dắt | Mệnh đề được phát biểu trước trực giác thật ("ấn định bước đầu rồi theo π"). Trực giác ấy chỉ xuất hiện ở L03-2-05. | Đổi dòng Trực quan như ở trên. |
| L03-2-08 → 2-09 | Mạch dẫn dắt (nhẹ) | Một phát biểu mới (Hệ quả) đến sau câu kiểm tra. | Chấp nhận được nếu L03-2-09 có dòng thay số và L03-2-10 kiểm cả hai hệ thức. Không bắt buộc đổi chỗ. |
| L03-2-04 | Trần mật độ (một phần tử mới mỗi trang) | Trang có mệnh đề cộng ký hiệu $r(s,a)$ và $p(s'\mid s,a)$. | Chuyển "Dạng khác" sang L03-2-05. |
| L03-2-04, 2-06, 2-08 | Cân bằng trực giác–chứng minh | Hai mệnh đề không có lý do trên trang của chúng; chứng minh ở L03-2-08 không gọi tên hai mệnh đề. Bổ đề chỉ có lý do qua hình ("cùng p, cùng π₁") và chú giải ③. | Ngoặc và chú giải ②a, ②b–③; dòng Trực quan mới ở L03-2-04. |
| L03-2-08 | Hiểu trực quan thuật toán | Bước ②b chỉ có công thức; $H_1$ không được giải thích. | Viết $H_1=(s,a,r,s')$. |
| L03-2-06 | Liên kết ví dụ–toán | Số 3,5 = $q(\mathrm M,\mathrm{nh})$ không có đường tính trên trang. | Thêm dòng $q(\mathrm M,\mathrm{nh})$ ở L03-2-05. |
| L03-2-04, 2-09 | Liên kết ví dụ–toán | "Dạng khác" và Hệ quả không có dòng thay số. | Như đề xuất cho L03-2-05 và L03-2-09. |
| L03-2-06 | Trực quan hóa | Cấu trúc "trung bình theo π" chỉ viết bằng chữ. | Thêm hình tầng trên của cây. |
| L03-2-08 | Văn phong | "Quy tắc lái" là khẩu ngữ thay cho "chính sách". | Đổi thành "Chính sách". |
| L03-2-10 | Từ lý thuyết đến thuật toán (nhẹ) | "hai phương trình" chưa nói là phương trình Bellman tại từng trạng thái, nên cầu nối sang LẬP-HỆ ("mỗi trạng thái, một phương trình") còn ngầm. | Sửa dòng cuối như ở trên. |

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Có hai câu hỏi về dữ kiện:

1. $r(s,a)$ và $p(s'\mid s,a)$ đã được định nghĩa ở Bài 02 chưa?
   - Nếu rồi, "Dạng khác" ở L03-2-04 nên mang nhãn "Nhắc lại:" và không tính là phần tử mới.
   - Nếu chưa, nên chuyển sang L03-2-05 như đề xuất.
2. Bài 02 có tính $q_{\pi_1}(\mathrm M,\mathrm{ch}) = 2{,}75$ bằng chuỗi không? Câu "Bài 02 cộng cả một chuỗi để ra cùng số" ở L03-2-05 chỉ có nghĩa nếu có. Nếu không, nên bỏ câu này như đề xuất.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: từ L03-2-01 và L03-2-10 kể lại được mục đích và lý do, nhưng Kết luận ở L03-2-02 dễ khiến sinh viên tưởng phương trình đã tính được giá trị. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: cây ①②③ cho kể được các bước và lý do (bổ đề), nhưng bước then chốt ②b ở L03-2-08 chỉ có công thức, $H_1$ không giải thích. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước, còn chỗ chuyển L03-2-02 → 2-03 thiếu lý do, và mệnh đề ở L03-2-04 đứng trước trực giác của nó. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: các hình ở L03-2-01, 2-02, 2-03, 2-05, 2-09 mang ý chính, chỉ còn cấu trúc "trung bình theo π" ở L03-2-06 viết bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: phương trình chính ở L03-2-07 có đủ nhãn và dòng thay số, còn thiếu đường tính cho 3,5 ở L03-2-06 và dòng thay số cho "Dạng khác" và Hệ quả. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: định lý có cả trực giác lẫn ý tưởng chứng minh, nhưng hai mệnh đề và bổ đề thiếu dòng lý do có gọi tên trên trang. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: các tầng π·p, thưởng, giá trị kế khớp với LẬP-HỆ và TÍNH-Q, còn L03-2-10 chưa nói rõ "mỗi trạng thái một phương trình Bellman". |
