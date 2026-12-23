# Nhận xét của Claude CLI (thay Codex): mạch 4 "Lợi tức chiết khấu", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `7b542db` cộng thay đổi chưa commit; 9 trang (L02-4-00, L02-4-01, L02-4-02, L02-4-03, L02-4-04, L02-4-05, L02-4-06, L02-4-07, L02-4-08).
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Lợi tức chiết khấu" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/4

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài khái niệm này, theo các điểm sau:
- Bài không có thuật toán chính.
- Mạch mở đầu nêu bài toán, ví dụ chung (xe đua) và ứng dụng thực tế có nguồn.
- Các mạch khái niệm đi theo vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra.
- Mỗi mạch nội dung có một "Câu hỏi:".
- Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối.
- $v_\pi$, $q_\pi$ tính không qua phương trình Bellman, vì phương trình này thuộc Bài 03.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 9 trang của phần này, đúng thứ tự trình chiếu (L02-4-00, L02-4-01, L02-4-02, L02-4-03, L02-4-04, L02-4-05, L02-4-06, L02-4-07, L02-4-08), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo rà soát mạch 4 "Lợi tức chiết khấu" (L02-4-00 → L02-4-08)

## Kể lại như sinh viên

*(Chỉ dựa vào chữ và hình trên 9 trang chiếu, cùng những gì các mạch 1–3 đã dạy.)*

**1. Ý đồ của mạch.**
Nếu xe đua lái chậm mãi thì không bao giờ vào Q, nên tổng phần thưởng là 1+1+1+… và lớn vô hạn. Cách lái "nhanh ở Mát, chậm ở Nóng" cũng cho tổng vô hạn, nên không so được hai cách lái. Mạch 1 đã nói giá trị cần tổng hữu hạn (L02-1-05). Mạch này nhân phần thưởng ở bước k với trọng số γ^k giảm dần để tổng hữu hạn. Nó thêm trạng thái hấp thụ để một công thức dùng được cho cả lượt dừng lẫn lượt không dừng. Sau đó nó rút ra hệ thức truy hồi để tính ngược lợi tức từng bước, và một chặn trên cho mọi lợi tức. Mạch dừng ở chỗ: mỗi quỹ đạo có một lợi tức hữu hạn, tính được, nhưng cùng cách lái thì lợi tức vẫn ngẫu nhiên.

**2. Các phương pháp xuất hiện** (mạch không có thuật toán chính)

*a. Chiết khấu (L02-4-01, 4-02, 4-04)*
- **Ý tưởng:** phần thưởng càng xa càng được tính nhẹ đi, mỗi bước chờ thêm thì trọng số nhân thêm γ.
- **Làm gì:** lấy dãy phần thưởng, nhân phần thưởng đầu với 1, phần thưởng sau với γ, phần thưởng sau nữa với γ², rồi cộng hết.
- **Vì sao giải được vấn đề:** tổng các trọng số là một số hữu hạn (2 khi γ=½). Thưởng mỗi bước bị chặn thì tổng cũng hữu hạn, nên hai cách lái chạy mãi cũng có hai con số để so.
- **Khác cách trước:** lợi tức ở Bài 01 cộng đều các phần thưởng tới T, nên chỉ dùng được khi lượt dừng.
- **Chỗ hụt:** vì sao trọng số phải là lũy thừa γ^k, chứ không phải một dãy giảm khác (như 1/k² hay cắt ở bước 10): *không rút ra được từ trang chiếu (L02-4-02)*. Trang 4-05 có thể trả lời câu này nhưng hiện không nói ra.

*b. Trạng thái hấp thụ (L02-4-03)*
- **Ý tưởng:** sau khi lượt kết thúc, coi như xe đứng mãi ở Q, mỗi bước nhận thưởng 0.
- **Làm gì:** kéo dài dãy thưởng của quỹ đạo dừng ở T=4 bằng các số 0. Khi đó cả hai loại lượt đều là dãy vô hạn.
- **Vì sao giải được vấn đề:** công thức cộng tới ∞ áp được cho mọi lượt, và lợi tức tại thời điểm kết thúc bằng 0.
- **Khác cách trước:** ở mạch 2, lượt dừng là hết dãy.
- **Chỗ hụt:** mạch 3 ghi Q ∉ S (L02-3-09). Giờ Q "tự về chính nó" thì Q có thành trạng thái của MDP không? *Không rút ra được từ trang chiếu (L02-4-03).*

*c. Diễn giải "xác suất còn chạy" (L02-4-05)*
- **Ý tưởng:** γ^k giống xác suất lượt còn chạy tới bước k.
- **Làm gì:** sau mỗi bước, lượt dừng với xác suất 1−γ và rơi vào ô "dừng, thưởng 0". Thưởng ở bước k chỉ nhận được nếu lượt còn chạy.
- **Chỗ hụt:**
  - Đây là cơ chế giả định hay xe đua thật sự dừng ngẫu nhiên: *không rút ra được từ trang chiếu (L02-4-05)*.
  - Vì sao "trung bình tổng thưởng nhận được bằng lợi tức chiết khấu": trang chỉ khẳng định, không có bước "mỗi thưởng góp R·γ^k, kỳ vọng của tổng là tổng kỳ vọng". *Không rút ra được từ trang chiếu (L02-4-05).*
  - Nhãn "số bước trung bình = tổng cột" nói gì và liên quan gì tới lợi tức: *không rút ra được từ trang chiếu (L02-4-05)*.

*d. Tính ngược lợi tức (L02-4-06, 4-07)*
- **Ý tưởng:** lợi tức hôm nay bằng thưởng kế cộng γ lần lợi tức từ bước sau.
- **Làm gì:**
  1. Bắt đầu ở cuối quỹ đạo, lợi tức tại T bằng 0.
  2. Lùi một bước: nhân lợi tức vừa có với ½, rồi cộng phần thưởng của bước đó.
  3. Lặp lại tới t=0.

  Kết quả là −10, −3, −0,5, 1,75.
- **Vì sao đúng:** trong tổng dài, phần sau thưởng kế chính là lợi tức từ bước sau nhân với γ. Ngoặc (2) trên trang chỉ ra điều này.
- **Khác cách trước:** cộng chuỗi trực tiếp ("Cách khác") cho cùng 1,75, nhưng mỗi G_t phải cộng lại từ đầu. Lợi ích "một lượt lùi cho mọi G_t" chỉ thấy ngầm qua bảng.
- **Chỗ hụt:** ở dòng Trực quan, vì sao G_1 = 2: *không rút ra được từ trang chiếu (L02-4-06)*. Phải tự nhận ra dãy từ bước 1 giống dãy từ bước 0.

**3. Các công thức chính**
- **Lợi tức chiết khấu** G_t = Σ γ^k R_{t+k+1} (L02-4-02):
  - G_t là tổng có trọng số của mọi phần thưởng nhận từ sau thời điểm t.
  - γ^k là trọng số, nói phần thưởng cách k bước được tính bao nhiêu phần.
  - R_{t+k+1} là phần thưởng đến sau hành động thứ k kể từ t.
  - Dòng "γ∈[0,1], T=∞ ⇒ γ<1" nói: lượt không dừng thì bắt buộc γ<1.
  - Thay số: lái chậm mãi cho 2. Kể lại đủ.
- **R_k=0 (k>T) ⇒ G_T=0** (L02-4-03): sau khi kết thúc chỉ còn thưởng 0, nên lợi tức tính từ lúc kết thúc bằng 0. Kể lại đủ.
- **Truy hồi** G_t = R_{t+1} + γ·G_{t+1}, G_T=0 (L02-4-06):
  - (1) là thưởng kế, nhận nguyên.
  - (2) là lợi tức từ bước sau, bị nhân γ một lần.
  - G_T=0 là điểm khởi đầu khi tính ngược.
  - Thay số ở L02-4-07. Kể lại đủ.
- **Chặn** |G_t| ≤ R_max/(1−γ) (L02-4-06):
  - R_max chặn độ lớn mọi phần thưởng. Trang không ghi "R_max = 10" mà ngầm lấy |−10|.
  - (3) là tổng các trọng số, bằng 1/(1−γ).
  - Kết quả là một khoảng chứa mọi lợi tức, với xe đua là [−20, 20].
  - Nhãn "(3) tổng cột" chỉ tới các cột ở trang khác (4-04 hay 4-05): *phải đoán (L02-4-06)*.

## Kiểm trình tự học phần (NT-RL-14)

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt: mạch không có trang "Thuật toán." hay listing. Tính ngược ở 4-07 là phép tính, không thành listing. |
| Mạch mở đầu nêu bài toán, ví dụ xe đua, ứng dụng có nguồn | Đạt (ngoài phạm vi chấm): L02-1-05, 1-06, 1-07 (Szepesvári 2010), 1-08 (Gymnasium 1.4.0). |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Lệch một chỗ.** Vấn đề (4-01), trực giác và số (4-01 bấm 1), phát biểu (4-02), vận dụng (4-07), kiểm tra (4-08) đều đúng chỗ. Nhưng hai trang trực giác về γ (4-04 cận thị/nhìn xa, 4-05 xác suất còn chạy) bị trang hấp thụ 4-03 chen vào giữa. Mạch đi γ → kết thúc → quay lại γ, không có câu nối. Trừ ở "Mạch dẫn dắt". |
| Mỗi mạch nội dung có "Câu hỏi:" | Đạt: L02-4-08. |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt (ngoài phạm vi): L02-6-12, 6-13. Mạch 4 là mạch khái niệm, không bắt buộc trang "Bài tập: …"; bài 02.11–02.14 được xếp ở L02-7-05. |
| v_π, q_π không qua phương trình Bellman | Đạt: mạch này chỉ có truy hồi trên G_t của một quỹ đạo cho sẵn, không có v_π. Đề xuất ở dưới cũng chỉ kiểm tra số, không giải phương trình điểm bất động cho giá trị. |

## Nhận xét và đề xuất theo trang

**L02-4-01: vấn đề**
- **Điểm mạnh:** bảng hai tầng hiện dần (tổng 1, 2, 3, 4 → ∞, rồi trọng số và tổng có trọng số 1; 1,5; 1,75; 1,875 → 2) cho thấy ý chính trước khi có định nghĩa.
- **Mật độ:** ước đếm khoảng 42 âm tiết (hai câu 8+12, nhãn hàng bảng khoảng 12, dòng cuối khoảng 10), có thể vượt trần 40; nên kiểm bằng `deck_lint.py`. Cách rút: dòng 2 còn "Nhanh ở Mát, chậm ở Nóng: cũng vô hạn." Bỏ "không so được", vì ý này sẽ được trả lời ở 4-02 (xem dưới).
- **Lời hứa chưa được giữ trong mạch:** "không so được" chỉ được giải ở L02-5-01, sang mạch sau.

**L02-4-02: định nghĩa**
- Dòng cuối "Lái chậm mãi, γ=½: … = 2" lặp lại kết quả của bảng 4-01. Nên thay bằng dòng giữ lời hứa "so được", ví dụ: "So được: nhanh ở Mát, xe ở lại Mát: 2·2 = 4 > 2." Số này khớp L02-5-01. Để bù âm tiết, rút câu dẫn thành "Trọng số giảm, tổng hữu hạn."
- "T=∞ ⇒ γ<1" dễ hiểu thành "T là một hằng số". Với xe đua, T tùy cách lái. Chỉ cần hiểu T=∞ là "lượt có thể không dừng"; ghi chú diễn giả có thể nói rõ, mặt trang giữ nguyên được.

**L02-4-03: trạng thái hấp thụ**
- Câu dẫn "công thức tổng tới ∞ cần sửa" dễ làm hiểu sai. Thực ra trang giữ nguyên công thức và chỉ kéo dài dãy thưởng bằng số 0, đúng như ngoặc "cả hai: dãy vô hạn" vẽ. Đề xuất: "Quỹ đạo mẫu dừng ở T=4: kéo dài dãy thưởng bằng 0."
- **Lỗi bố cục hình:** nhãn "Q hấp thụ" nằm ở lề trái, dưới "dừng ở T=4", cách xa ô Q. Nên bỏ nhãn này, vì ô Q đã có "tự về, thưởng 0". Hoặc chuyển nó xuống ngay dưới ô Q.
- Chưa giải đáp Q ∉ S (L02-3-09). Nếu còn chỗ, thêm "Lưu ý: Q vẫn ngoài S, vòng tự về chỉ để viết một công thức." Trang có hình, ước khoảng 31 âm tiết, đã sát trần 30, nên phải bù bằng việc rút câu dẫn như trên.

**L02-4-04: trọng số theo γ**
- Ba biểu đồ cột tốt, tổng 1/2/10 ghi ngay trên hình.
- Hình chưa nối với ví dụ chung. Đề xuất tô viền cam cột k=3 ở cả ba biểu đồ, kèm nhãn ngắn về phần −10 của quỹ đạo mẫu góp vào:
  - γ=0: "−10 góp 0"
  - γ=½: "−10 góp −1,25"
  - γ=0,9: "−10 góp −7,29"

  Khi đó câu "quyết định phần thưởng xa nặng bao nhiêu" có số của xe đua, và nhãn −1,25 ở 4-07 được báo trước. Các nhãn đều ≤ 5 âm tiết nên không tính vào số đếm.

**L02-4-05: xác suất còn chạy** (trang yếu nhất của mạch)
- **Thiếu giả thiết:** câu "Thưởng ở bước k nhận được với xác suất γ^k" đọc như sự thật về xe đua. Nên thay bằng "Giả thiết: sau mỗi bước, lượt dừng với xác suất 1−γ." Câu này cũng trả lời luôn vì sao trọng số có dạng lũy thừa: xác suất dừng mỗi bước không đổi.
- **Thiếu lý do:** "Trung bình tổng thưởng … bằng lợi tức chiết khấu" chưa có lý do. Đề xuất thêm vào hình một hàng thứ ba dưới các ô "thưởng nhận" (1, 1, 1, 1):
  - nhãn hàng "góp vào trung bình";
  - các ô 1·1, 1·½, 1·¼, 1·⅛;
  - ngoặc cuối hàng ghi "cộng = 2 = G_0".

  Hàng này vẽ ra tính chất E[X+Y]=E[X]+E[Y] đã nhắc ở L02-1-02.
- **Nhãn thừa và vượt trần:** "số bước trung bình = tổng cột" (7 âm tiết, có tính vào số đếm) đưa thêm một ý không được giải thích. Trang ước khoảng 35 âm tiết, vượt trần 30 của trang có hình. Bỏ nhãn này là về trần.

**L02-4-06: truy hồi và chặn**
- Dòng Trực quan chưa có đường tính cho "G_1 = 2". Đề xuất: "Trực quan. Lái chậm mãi: G_0 = 1+½G_1, G_1 = G_0 (dãy như cũ)." Bù âm tiết bằng cách bỏ "xe đua:" ở dòng Ý nghĩa; tổng khoảng 40.
- Nhãn "(3) tổng cột" chỉ tới hình ở trang khác. Nên đổi thành "(3) tổng trọng số".
- Có thể ghi R_max = 10 ngay trong dòng Ý nghĩa: "|G_t| ≤ 10/(1−½) = 20".
- "Truy hồi" chưa có tên tiếng Anh ở lần đầu, ví dụ "(recursion)". Đây là chi tiết nhỏ.

**L02-4-07: tính ngược** (trang tốt nhất)
- Chuỗi ô G_4=0 → G_0 với nhãn "×½ rồi +R" khớp từng dòng bảng; dòng "Cách khác" cho cùng 1,75.
- Vòng nét đứt "ở lại M, ½" ở t=0 không có lời giải thích trên trang. Nên ghi "nhánh khác, ½" để nối với câu cuối của 4-08, hoặc bỏ.
- Nên đổi "Tính ngược từ cuối quỹ đạo." thành "Một lượt lùi cho mọi G_t." để lợi ích so với cộng chuỗi hiện ra. Số âm tiết không đổi đáng kể; trang ước khoảng 26.

**L02-4-08: câu hỏi**
- Câu hỏi tốt: phương án (C) "không xác định" đúng là chỗ hay hiểu sai về γ=1.
- Câu cuối "Cùng cách lái, lợi tức là ngẫu nhiên." chưa có chứng cứ trên mạch này. Quỹ đạo mẫu không gắn với một cách lái đã nêu, vì ở Nóng tại t=1 nó lái chậm nhưng ở Nóng tại t=3 lại lái nhanh. Đề xuất: "Xe có thể ở lại M: lợi tức ngẫu nhiên." Câu này nối với vòng "ở lại M, ½" ở 4-07 và chỉ thêm 1 âm tiết.

## Thứ tự trang đề xuất (không thêm trang)

**4-00 → 4-01 → 4-02 → 4-04 → 4-03 → 4-05 → 4-06 → 4-07 → 4-08**

- **4-02 → 4-04:** định nghĩa γ đi liền với cách γ đổi hình dạng trọng số. 4-04 chỉ dùng dãy thưởng vô hạn nên chưa cần trạng thái hấp thụ.
- **4-04 → 4-03:** chuyển sang lượt dừng có lý do sẵn trên mặt trang. 4-02 vừa nói "T=∞ ⇒ γ<1", nên tự nhiên đến câu "còn quỹ đạo mẫu dừng ở T=4 thì sao".
- **4-03 → 4-05:** 4-05 vẽ ô "dừng, thưởng 0" có vòng tự về, đúng là trạng thái hấp thụ vừa học. Trang này thành chỗ nối chiết khấu với kết thúc: chiết khấu như dừng ngẫu nhiên vào trạng thái hấp thụ.
- **4-05 → 4-06:** G_T=0 và tổng trọng số vừa xuất hiện, đủ để phát biểu truy hồi và chặn.

Deck hiện có 71/72 trang; đề xuất này không làm thay đổi số trang.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Hai điểm cần tác giả xác nhận, không ảnh hưởng điểm:
1. `deck_lint.py` có tính chữ ở nhãn hàng của bảng (L02-4-01: "phần thưởng", "tổng có trọng số", …) vào số âm tiết không? Nếu có, L02-4-01 khoảng 42/40.
2. Có muốn thêm "Lưu ý: Q vẫn ngoài S" ở L02-4-03 không? Câu này làm khớp với L02-3-09 nhưng buộc phải rút chữ ở chỗ khác.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: vấn đề "tổng vô hạn, không so được" (4-01) và trạm dừng (4-08) kể lại được, nhưng lời hứa "so được" chỉ được giữ ở mạch 5 và vai trò của 4-05 không rút ra được từ trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: chiết khấu, trạng thái hấp thụ và tính ngược kể được bằng lời, nhưng 4-05 chỉ khẳng định "trung bình = lợi tức", không có giả thiết hay lý do; vì sao trọng số là lũy thừa phải đoán. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: mỗi trang đẩy câu hỏi thêm một bước, nhưng 4-03 chen giữa định nghĩa γ (4-02) và hai trang trực giác về γ (4-04, 4-05); chỗ quay lại γ ở 4-04 và chỗ vào 4-05 thiếu lý do (lệch trình tự vấn đề → trực giác → … ). |
| Trực quan hóa | 8,5 | Mốc 8: bảng hiện dần (4-01), dòng thời gian thưởng 0 (4-03), ba biểu đồ γ (4-04), chuỗi tính ngược (4-07) đều mang ý chính; hình 4-05 chưa vẽ được vì sao trung bình bằng lợi tức, nhãn "Q hấp thụ" ở 4-03 đặt sai chỗ. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8: mọi công thức có dòng thay số xe đua (2; G_T=0; 20; −10, −3, −0,5, 1,75; −5), còn "(3) tổng cột" ở 4-06 chỉ tới hình ở trang khác và G_1=2 thiếu đường tính. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8: định nghĩa và mệnh đề (a)(b) có cả trực giác lẫn dòng chứng minh nằm sẵn trong ngoặc, riêng khẳng định ở 4-05 thiếu bước tuyến tính của kỳ vọng. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi bước tính ngược ở 4-07 gắn với một tính chất đã nêu (G_T=0 từ 4-03, ×γ rồi + R từ truy hồi 4-06, kiểm [−20, 20] từ chặn 4-06); chỉ còn tinh chỉnh là nói rõ lợi ích "một lượt lùi cho mọi G_t". |
