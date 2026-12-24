# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường · Bài 03", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `764dc98` cộng thay đổi chưa commit; 9 trang (L03-1-01, L03-1-02, L03-1-03, L03-1-04, L03-1-05, L03-1-06, L03-1-07, L03-1-08, L03-1-09).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường · Bài 03" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html#/1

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
Ảnh đính kèm là 9 trang của phần này, đúng thứ tự trình chiếu (L03-1-01, L03-1-02, L03-1-03, L03-1-04, L03-1-05, L03-1-06, L03-1-07, L03-1-08, L03-1-09), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Mình đã đọc xong 9 trang chiếu, `mach.md` và `cac-mach-khac.md`. Dưới đây là báo cáo.

---

# Rà soát mạch 1 (Mở đầu) — Học tăng cường · Bài 03: Phương trình Bellman

## Kể lại như sinh viên

*(Kể bằng giọng một sinh viên chỉ đọc 9 trang chiếu và đã học Bài 02.)*

**1. Ý đồ của phần này.**
Ở Bài 02 em tính được giá trị của π₁ bằng chuỗi hình học. Em cũng tính được giá trị của "luôn nhanh" bằng cách liệt kê. Riêng chính sách "chọn đều" thì còn hai ô "?" (L03-1-05). Bài này cần một cách tính $v_\pi$ cho *mọi* chính sách khi đã biết $p$, $\pi$, $\gamma$; bài toán này gọi là đánh giá chính sách. Phần mở đầu đi theo thứ tự sau:
- nêu bài toán và bảng còn ô trống;
- nhắc lại ví dụ xe đua;
- nêu câu hỏi trung tâm "phương trình nào xác định giá trị";
- nêu hai ứng dụng (tồn kho, backgammon);
- cuối cùng chỉ ra chỗ hỏng: dưới "chọn đều", thưởng kỳ vọng của từng bước trôi đi (1,5 rồi 0 rồi −3/16), nên chuỗi hình học không còn dùng được (L03-1-09).

Phần này còn ba chỗ em không kể lại được:
- Vì sao *liệt kê* cũng không dùng được cho "chọn đều": **không rút ra được từ trang chiếu** (L03-1-05, L03-1-09). Trang 09 chỉ bác bỏ chuỗi hình học.
- Cạnh "chậm: quay lại Mát" được tô vàng để làm gì: **không rút ra được từ trang chiếu** (L03-1-06).
- Trong hai ứng dụng, người ta cần giá trị của một chính sách *cố định* để làm gì; "chọn nước theo mạng" là mạng gì: **không rút ra được từ trang chiếu** (L03-1-08).

**2. Các phương pháp xuất hiện.**
- **Chuỗi hình học (Bài 02).**
  - Ý tưởng: nếu từ một bước nào đó trở đi thưởng kỳ vọng mỗi bước không đổi, thì giá trị là tổng của một cấp số nhân.
  - Cách làm: theo dõi xe đang ở Mát hay Nóng với xác suất bao nhiêu ở từng bước, tính thưởng kỳ vọng của bước đó, rồi cộng có chiết khấu.
  - Với π₁, phân phối dừng ở (½, ½) từ bước 1 nên thưởng kỳ vọng luôn là 1,5 (hình ở L03-1-09).
  - Còn thiếu: con số 3,5 ở L03-1-05 không có dòng cộng chuỗi nào trên trang. Em phải tự cộng 2 + 1,5·(½ + ¼ + …).
- **Liệt kê (Bài 02).** Ý tưởng, cách chạy và lý do nó hỏng ở "chọn đều": **không rút ra được từ trang chiếu** (L03-1-05).
- **Kỳ vọng toàn phần (L03-1-02, dùng ở L03-1-09).**
  - Ý tưởng: muốn tính trung bình của thưởng ở bước 2, em chia theo trạng thái ở bước 1, rồi lấy trung bình của các trung bình đó theo trọng số là xác suất.
  - Nó giúp thấy ngay vì sao thưởng kỳ vọng thay đổi: các trọng số (phân phối trạng thái) đổi theo từng bước.
  - Còn phải đoán một chút: trang 09 không ghi rằng đây chính là công thức ở trang 02 với $Y = S_1$.
- **Giải hệ tuyến tính (chỉ có trong sơ đồ L03-1-04).**
  - Từ các nhãn mũi tên, em kể được lộ trình: "tách một bước", rồi "mỗi trạng thái một phương trình", rồi giải hệ.
  - Còn thiếu: công thức trong khối 3, $(I-\gamma P_\pi)v = r_\pi$, có $P_\pi$, $r_\pi$, $I$ là những ký hiệu chưa ai nói tới. Nghĩa của khối 3 **không rút ra được từ trang chiếu** (L03-1-04).

**3. Các công thức chính.**
- $G_t = R_{t+1} + \gamma G_{t+1}$ (L03-1-02): lợi tức từ bước $t$ bằng thưởng ngay (màu cam, "thưởng") cộng lợi tức từ bước sau nhân hệ số chiết khấu $\gamma$ (màu xanh, "chiết khấu"). Màu chữ giúp em kể được.
- $v_\pi(s)$, $q_\pi(s,a)$ (L03-1-02): trung bình lợi tức khi xuất phát ở $s$ rồi đi theo π. Với $q$ thì hành động đầu được ấn định là $a$. Điểm khác nhau "ấn định hành động đầu" không có chữ nào trên trang; em nhớ được là nhờ Bài 02.
- Kỳ vọng toàn phần (L03-1-02): $\Pr(Y=y)$ là trọng số, $\mathbb E[X\mid Y=y]$ là trung bình trong từng trường hợp, còn tổng là trung bình chung. Trang 02 chỉ có công thức, không chú thích các thành phần; em hiểu được là nhờ các ngoặc dưới ở L03-1-09.
- $\mathbb E[R_2] = \tfrac34\cdot 1{,}5 + \tfrac14\cdot(-4{,}5) = 0$ (L03-1-09): mỗi số hạng đều có ngoặc ghi nghĩa.
  - ¾ và ¼ đọc được trên thanh $S_1$ (chậm ½ về M; nhanh ½ rồi chia đôi).
  - 1,5 và −4,5 có dòng tính ở chú thích hình.
  - Chỗ phải đoán: vì sao $\mathbb E[R_2]$ nằm dưới thanh $S_1$. Trang không nói thưởng $R_{t+1}$ là thưởng của bước rời khỏi $S_t$.
- $\gamma\in[0,1)$ (L03-1-02): giả thiết chung của bài.
- $(I-\gamma P_\pi)v = r_\pi$ (L03-1-04): **không rút ra được từ trang chiếu**.

---

## Đối chiếu với yêu cầu

### Ba yêu cầu của mạch mở đầu

| Yêu cầu | Trang | Kết quả |
|---|---|---|
| Giới hạn Bài 02 để lại: chưa tính tay được chính sách tổng quát | L03-1-05 (ô "?") và L03-1-09 (vì sao) | Có. Mới giải thích được chỗ hỏng của chuỗi hình học, chưa giải thích chỗ hỏng của liệt kê |
| Ví dụ chung xe đua | L03-1-06 | Có, kèm nguồn CS188 và đủ năm chính sách |
| Ứng dụng thực tế có nguồn | L03-1-08 | Có (Szepesvári 2010; Bertsekas 2020) |
| Ranh giới với Bài 02 | L03-1-02 | Đạt. $G_t$, $v_\pi$, $q_\pi$ chỉ ghi "Nhắc lại: (Bài 02)", không định nghĩa lại. Giả thiết ghi đúng: MDP hữu hạn, chính sách dừng, $\gamma\in[0,1)$ |

### Trình tự NT-RL-14 trong mạch 1

Thứ tự hiện tại: bìa (01), tiên quyết (02), mục tiêu (03), nội dung (04), **bài toán (05), ví dụ (06), vấn đề trung tâm (07), ứng dụng (08)**, câu hỏi (09).

- Trang 07 chen vào giữa ví dụ và ứng dụng, nên chuỗi "bài toán → ví dụ → ứng dụng" bị ngắt.
- Trang 07 cũng hỏi "phương trình nào" *trước khi* trang 09 cho thấy vì sao cách cũ hỏng. Câu hỏi trung tâm vì thế chưa có lý do.

→ Đây là điểm trừ của **Mạch dẫn dắt** (xem phần đề xuất).

### Các bước NT-RL-14 cho toàn bài (để tham khảo, không chấm)

| Bước | Trang | Ghi chú |
|---|---|---|
| Bài toán | L03-1-05 | ✓ |
| Ví dụ | L03-1-06 | ✓ |
| Ứng dụng có nguồn | L03-1-08 | ✓, nhưng bị tách khỏi ví dụ bởi L03-1-07 |
| Tính chất | Mạch 2–3 (phương trình Bellman, nghiệm duy nhất, hệ suy biến khi γ = 1) | ✓. Các mạch khái niệm đi đúng thứ tự vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra |
| Ý tưởng kèm một bước tính tay | L03-4-01 (khử Gauss trên π₁) | ✓ |
| Listing chia hàm con | L03-4-02, L03-4-03 | ✓ |
| Chạy tay hiện dần ngay sau listing | L03-4-04 → L03-4-06 | ✓ |
| Cài đặt (không có mã) | L03-4-07 | ✓ |
| Hội tụ | L03-4-08 | ✓ |
| Cải tiến | — | Bài khái niệm nên không bắt buộc; mạch 5–6 (giá trị tối ưu) đóng vai mở rộng |
| Bài tập | L03-4-10; bài tổng hợp có lời giải ở L03-6-12/13, cuối mạch nội dung cuối | ✓ |

Ngoài phạm vi chấm:
- L03-7-07 ghi "Bài 04: giải MDP bằng quy hoạch động", trái quyết định đã chốt là không nêu tên hay số hiệu bài sau.
- L03-6-05 chỉ dẫn nguồn cho sự tồn tại nghiệm (Szepesvári, 2010), không chứng minh. Đúng ranh giới.
- Toàn bài khoảng 69 trang, dưới trần 72. Vì vậy mọi đề xuất dưới đây không thêm trang.

---

## Nhận xét và đề xuất theo trang

**L03-1-02 — Tiên quyết.**
- Trang 05 ("biết $p$") và trang 07 ("hàm động lực") dùng $p$, nhưng trang tiên quyết không nhắc lại $p$. Đề xuất đưa vào dòng giả thiết: "MDP hữu hạn với hàm động lực $p(s',r\mid s,a)$, …". Trang có thêm 1 ký hiệu nội dòng, vẫn dưới 4.
- Nhỏ: "Giả thiết: giả thiết chung là …" lặp chữ. Nên viết "Giả thiết: (giả thiết chung) MDP hữu hạn, …".

**L03-1-04 — Nội dung.**
- Khối 3 ghi $(I-\gamma P_\pi)v=r_\pi$ với những ký hiệu chưa được giới thiệu. Đề xuất thay bằng chữ: "n phương trình, n ẩn".
- Nên thêm thẻ vai trò vào mỗi khối (bài toán · tính chất · **thuật toán chính** · mở rộng), giống hệt sơ đồ L03-7-01. Như vậy sơ đồ neo ở đầu bài và cuối bài trùng nhau, và sinh viên biết ngay thuật toán chính nằm ở mạch 4.

**L03-1-05 — Bài toán.**
- Bảng nói Bài 02 dùng hai cách ("chuỗi hình học", "liệt kê"), nhưng không trang nào nói vì sao liệt kê hỏng. Đề xuất sửa chữ trong ô:
  - "liệt kê" thành "liệt kê: Nóng kết thúc";
  - "chưa tính được" thành "đường đi quay lại Mát".
- Trang tăng khoảng 4 âm tiết, lên khoảng 39, vẫn dưới trần 40. Hai ô này cũng cho cạnh tô vàng ở trang 06 một lý do.

**L03-1-06 — Ví dụ.**
- Cạnh "chậm: quay lại Mát" được tô vàng nhưng trên trang không có lý do. Đề xuất đổi nhãn thành "chậm ở Nóng: quay lại Mát" (6 âm tiết, tính vào số đếm) để khớp với ô vừa sửa ở 05. Cạnh này chính là cái vòng làm hỏng cả hai cách của Bài 02.
- Nếu `deck_lint` tính ký hiệu trong ô bảng, trang có 5 ký hiệu chính sách, vượt trần 4. Cách sửa: chỉ giữ ba hàng mạch 1 dùng (π₁, luôn nhanh, chọn đều). π_ch và π₂ đã có tên đầy đủ ở L03-3-07 và L03-5-01. Ví dụ vẫn giữ một cách tham số hóa.

**L03-1-07 — Vấn đề trung tâm.** Chuyển trang này về cuối mạch, xem phần trình tự bên dưới.

**L03-1-08 — Ứng dụng.**
- Bảng đã chạm trần (khoảng 40 âm tiết) mà vẫn chưa nói người ta cần giá trị để làm gì. Đề xuất đưa mục đích lên tiêu đề, vì tiêu đề không tính âm tiết: "Ứng dụng: đánh giá quy tắc đặt hàng và nước đi backgammon".
- Đổi "chọn nước theo mạng" thành "nước đi theo mạng nơ-ron".
- Phương án trực quan hơn: thay bảng bằng hai cây nhìn trước một bước, kèm nguồn ở chú thích, trang có hình trần 30.
  - Tồn kho: hàng tồn hôm nay → đặt theo quy tắc → nhu cầu ngẫu nhiên → hàng tồn mai; lá ghi "lãi + giá trị mai".
  - Backgammon: thế cờ → nước theo mạng → xúc xắc → thế kế; lá ghi "giá trị thế kế".
  - Hai cây này chỉ minh họa, không tính số. Chúng có cùng dạng với sơ đồ cập nhật sẽ gặp ở L03-2-02, nên vừa là ứng dụng vừa báo trước ý của mạch 2.

**L03-1-09 — Câu hỏi.**
- Thêm một lượt bấm hiện công thức hiển thị thứ hai, đặt hai chuỗi cạnh nhau:
  $v_{\pi_1}(\mathrm M)=2+\tfrac12\cdot1{,}5+\tfrac14\cdot1{,}5+\cdots=3{,}5$ và $v_{\pi_{\mathrm{deu}}}(\mathrm M)=1{,}5+\tfrac12\cdot0+\tfrac14\cdot(-\tfrac3{16})+\cdots$.
  - Con số 3,5 ở trang 05 có được đường tính.
  - Chữ "trôi" trở thành một hình ảnh: mỗi số hạng cần một phân phối mới.
  - Trang có 2 công thức hiển thị, đúng trần.
- Thêm nhãn ngắn "kỳ vọng toàn phần, $Y=S_1$" cạnh "Lời giải:" (dưới 5 âm tiết) để nối với L03-1-02.
- Trong hình, thêm tiêu đề cột "dưới $S_t$: $\mathbb E[R_{t+1}]$" để sinh viên khỏi đoán vì sao $\mathbb E[R_2]$ nằm dưới $S_1$.

**Trình tự đề xuất (không thêm, không bớt trang):**
05 bài toán → 06 ví dụ → 08 ứng dụng → 09 vì sao cách cũ hỏng → 07 vấn đề trung tâm.
- Câu hỏi trung tâm có lý do ngay trước nó: chuỗi cộng hỏng, nên cần một phương trình.
- Câu hỏi đó nối thẳng vào L03-2-01 ("Chọn đều còn ô '?': cần hệ thức chung").

---

## Điểm trừ

| Tiêu chí | Trang | Điểm trừ | Cách sửa |
|---|---|---|---|
| Mạch dẫn dắt | L03-1-07 | Trang vấn đề trung tâm chen giữa ví dụ (06) và ứng dụng (08), lệch trình tự NT-RL-14. Câu hỏi đặt trước khi có lý do (09) | Thứ tự 05 → 06 → 08 → 09 → 07 |
| Mạch dẫn dắt | L03-1-06 | Cạnh tô vàng không có lý do; chỗ chuyển 06 → 07 đột ngột | Đổi nhãn cạnh và sửa ô ở L03-1-05 như trên |
| Ý đồ của mạch | L03-1-05, L03-1-09 | Không thấy vì sao liệt kê hỏng; ý đồ chỉ kể lại được một nửa | Sửa ô bảng ở L03-1-05 |
| Hiểu trực quan thuật toán | L03-1-04 | Bước then chốt của lộ trình (giải hệ) chỉ có công thức, với ký hiệu chưa định nghĩa | Chữ "n phương trình, n ẩn" và thẻ vai trò |
| Liên kết ví dụ–toán | L03-1-05, L03-1-09 | 3,5 và 2,5 không có đường tính; kỳ vọng toàn phần không được nối rõ với $Y = S_1$ | Thêm hai chuỗi so sánh và nhãn ở L03-1-09 |
| Trực quan hóa | L03-1-08 | Quá trình "nhìn trước" chỉ viết bằng chữ trong bảng | Thay bằng hai cây một bước |
| Từ lý thuyết đến thuật toán | L03-1-02, L03-1-04 | $p$ chưa được nhắc lại; nối từ đặc tả bài toán (biết $p$, π, γ) sang lộ trình giải hệ còn qua một công thức chưa đọc được | Nhắc lại $p$ ở L03-1-02; dùng chữ ở khối 3 của L03-1-04 |

---

## Câu hỏi cho tác giả

1. **Vị trí trang "Vấn đề trung tâm".** Khung mở đầu liệt kê "bìa, tiên quyết, mục tiêu, nội dung, vấn đề trung tâm", còn NT-RL-14 yêu cầu "bài toán → ví dụ → ứng dụng" liền nhau. Khung có bắt buộc đặt trang vấn đề trung tâm ngay sau Nội dung không?
   - Nếu có, thứ tự hợp lệ là 07 → 05 → 06 → 08 → 09.
   - Nếu không, đề xuất đặt ở cuối mạch như trên.
   - Cả hai cách đều sửa được điểm trừ; vị trí hiện tại thì không.
2. **Dòng phụ đề ở bìa (L03-1-01)** đã nói bằng lời đúng câu trả lời của câu hỏi trung tâm, tức phương trình Bellman. NT11 lại để câu trả lời ở ghi chú diễn giả và ở mạch Tổng kết. Tác giả có chủ ý dùng bìa như một lời hứa của bài không? Dòng này không bị trừ điểm (22 âm tiết, đúng trần).

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: sinh viên thấy vì sao cần (ô "?" ở 05, thưởng kỳ vọng trôi ở 09), nhưng không rút ra được vì sao liệt kê hỏng (L03-1-05). |
| Hiểu trực quan thuật toán | 8 | Mốc 8: đặc tả bài toán rõ và lộ trình đọc được từ nhãn mũi tên ở L03-1-04, nhưng khối "giải hệ" chỉ là công thức chưa định nghĩa. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: đủ ba yêu cầu mở đầu, nhưng L03-1-07 lệch trình tự NT-RL-14 và đặt trước lý do ở 09; cạnh tô vàng ở 06 không có lý do. |
| Trực quan hóa | 8 | Mốc 8: đồ thị xe đua và hình phân phối theo bước mang ý chính, nhưng "nhìn trước" ở L03-1-08 vẫn viết bằng chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: lời giải ở L03-1-09 gắn nghĩa cho từng số hạng, nhưng 3,5 và 2,5 ở L03-1-05 không có đường tính và $Y=S_1$ phải đoán. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: kết luận "chuỗi hình học cần thưởng không đổi" có cả hình lẫn dòng tính, nhưng nhận định "liệt kê chưa tính được" không có lý do. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: đầu vào ($p$, π, γ) khớp listing của mạch 4 và lộ trình nhìn thấy được, nhưng $p$ chưa được nhắc lại và khối 3 ở L03-1-04 chưa đọc được. |
