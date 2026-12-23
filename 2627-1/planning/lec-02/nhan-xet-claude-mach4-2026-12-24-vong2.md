# Nhận xét của Claude CLI (thay Codex): mạch 4 "Lợi tức chiết khấu", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `7b542db` cộng thay đổi chưa commit; 9 trang (L02-4-00, L02-4-01, L02-4-02, L02-4-04, L02-4-03, L02-4-05, L02-4-06, L02-4-07, L02-4-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,29).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Lợi tức chiết khấu" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/4

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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
Ảnh đính kèm là 9 trang của phần này, đúng thứ tự trình chiếu (L02-4-00, L02-4-01, L02-4-02, L02-4-04, L02-4-03, L02-4-05, L02-4-06, L02-4-07, L02-4-08), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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
# Nhận xét bản sửa: mạch 4 "Lợi tức chiết khấu" (L02-4-00 → L02-4-08)

## Kể lại như sinh viên

*Tôi chỉ dựa vào chữ và hình của 9 trang, cùng những gì các mạch 1–3 đã dạy.*

**1. Ý đồ của phần này**

Nếu xe luôn lái chậm thì không bao giờ vào Q. Tổng thưởng 1+1+1+… khi đó vô hạn. Cách lái "nhanh ở Mát, chậm ở Nóng" cũng cho tổng vô hạn, nên không so được hai cách lái (L02-4-01). Mạch này nhân thưởng ở bước k với trọng số γ^k giảm dần để tổng hữu hạn (4-02). Sau đó nó xem γ quyết định tầm nhìn xa hay gần (4-04), và kéo dài lượt dừng bằng trạng thái hấp thụ để một công thức dùng cho cả hai loại lượt (4-03). Tiếp theo nó đọc γ^k như xác suất lượt còn chạy (4-05), rồi rút ra hệ thức truy hồi để tính ngược và một chặn cho mọi lợi tức (4-06, 4-07). Mạch dừng ở chỗ: lợi tức của mỗi quỹ đạo hữu hạn và tính được, nhưng xe có thể ở lại Mát nên lợi tức ngẫu nhiên (4-08).

- Sau khi chiết khấu, hai cách lái ở 4-01 đã so được chưa? Lời hứa "không so được" có được giữ trong mạch không? *Không rút ra được từ trang chiếu (L02-4-01 → L02-4-08).* Cách lái thứ hai không có con số nào sau chiết khấu. Câu cuối 4-08 có nhắc tới tính ngẫu nhiên, nhưng không nói đó là trở ngại còn lại cho việc so.

**2. Các phương pháp xuất hiện** (mạch khái niệm, không có thuật toán chính)

*a. Chiết khấu (4-01, 4-02, 4-04)*
- **Ý tưởng:** phần thưởng càng xa thì tính càng nhẹ. Chờ thêm một bước thì trọng số nhân thêm γ.
- **Làm gì:** nhân thưởng đầu với 1, thưởng sau với γ, thưởng sau nữa với γ², rồi cộng hết.
- **Vì sao giải được vấn đề:** tổng các trọng số hữu hạn (1, 2, 10 với γ = 0; ½; 0,9). Thưởng bị chặn thì tổng có trọng số cũng hữu hạn.
- **Khác cách trước:** lợi tức ở Bài 01 cộng đều các thưởng tới T, nên chỉ dùng được khi lượt dừng.
- 4-04 nối với ví dụ: ô cam ở k = 3 cho thấy cùng một −10 góp 0; −1,25; −7,29 tùy γ.
  - Ở 4-04, "−10" là thưởng của quỹ đạo nào thì phải nhớ lại từ L02-2-04. Trang chưa nhắc tên quỹ đạo mẫu (quỹ đạo mẫu chỉ xuất hiện lại ở trang sau, 4-03).

*b. Trạng thái hấp thụ (4-03)*
- **Ý tưởng:** sau khi kết thúc, coi như xe đứng mãi ở Q và nhận thưởng 0 mỗi bước.
- **Làm gì:** dãy thưởng 2, 1, 2, −10 được nối thêm 0, 0, 0, … Ngoặc "cả hai: dãy vô hạn" cho thấy lượt dừng và lượt không dừng giờ cùng một dạng.
- **Vì sao giải được vấn đề:** công thức cộng tới ∞ ở 4-02 áp được cho mọi lượt, và lợi tức tại lúc kết thúc bằng 0.
- **Chỗ hụt:** mạch 3 ghi Q ∉ S (L02-3-09). Giờ Q "tự về chính nó" thì Q có vào S không? *Không rút ra được từ trang chiếu (L02-4-03).*

*c. Trọng số như xác suất còn chạy (4-05)*
- **Ý tưởng:** giả sử sau mỗi bước, lượt dừng độc lập với xác suất 1−γ. Khi đó γ^k là xác suất còn chạy tới bước k.
- **Làm gì:**
  1. Mỗi bước, lượt hoặc đi tiếp (mũi tên γ), hoặc rơi vào ô "dừng, thưởng 0".
  2. Thưởng ở bước k chỉ nhận được nếu lượt còn chạy, nên nó góp "thưởng × xác suất còn chạy" vào trung bình.
  3. Cộng các phần góp được 2, đúng bằng lợi tức chiết khấu.
- **Vì sao trọng số là lũy thừa:** xác suất dừng mỗi bước không đổi. Giả thiết đã nói điều này.
- **Chỗ hụt:**
  - Trong ô "1·½", thừa số nào là thưởng, thừa số nào là xác suất? Vì mọi thưởng đều bằng 1 nên không phân biệt được (L02-4-05).
  - Ô xám "dừng, thưởng 0" có vòng tự về. Đó có phải trạng thái hấp thụ vừa học không? Chỉ đoán được nhờ hình giống nhau.
  - Mạch dùng diễn giải này để làm gì sau đó? *Không rút ra được từ trang chiếu (L02-4-05).* Không trang nào sau dùng lại nó.

*d. Tính ngược lợi tức (4-06, 4-07)*
- **Ý tưởng:** lợi tức hôm nay bằng thưởng kế cộng γ lần lợi tức từ bước sau.
- **Làm gì:**
  1. Bắt đầu từ G₄ = 0 ở cuối quỹ đạo.
  2. Lùi một bước: nhân lợi tức vừa có với ½, rồi cộng thưởng của bước đó.
  3. Lặp tới t = 0, được −10; −3; −0,5; 1,75.
- **Vì sao đúng:** ngoặc (2) ở 4-06 chỉ ra phần sau thưởng kế chính là G_{t+1}.
- **Khác cách trước:** cộng chuỗi ("Cách khác") cho cùng 1,75. Cách lùi cho mọi G_t trong một lượt, như trang đã ghi.
- **Chỗ hụt:**
  - Ở dòng Trực quan, vì sao G₁ = G₀? *Không rút ra được từ trang chiếu (L02-4-06).* Phải tự nhận ra dãy thưởng từ bước 1 vẫn là 1, 1, ….
  - Dòng này cũng không đi tới G₀ = 2, sinh viên phải tự giải.

*e. Chặn của lợi tức (4-06)*
- **Ý tưởng:** thưởng bị chặn bởi R_max thì lợi tức bị chặn bởi R_max nhân tổng trọng số.
- **Với xe đua:** chặn là 20. Bảng ở 4-07 kiểm lại: mọi G_t nằm trong [−20, 20].
- **Chỗ hụt:** chặn này trả lời vấn đề của 4-01 cho *mọi* cách lái, kể cả lượt không dừng. Trang không nói điều đó; dòng Ý nghĩa chỉ ra số 20.

**3. Các công thức chính**

- **G_t = Σ γ^k R_{t+k+1}** (4-02):
  - (1) γ^k là trọng số, cho biết thưởng cách k bước được tính bao nhiêu phần.
  - (2) R_{t+k+1} là thưởng nhận sau k bước kể từ t.
  - Dòng "γ ∈ [0,1], T = ∞ ⇒ γ < 1" nói: lượt không dừng thì bắt buộc γ < 1.
  - Thay số: 1 + ½ + ¼ + … = 2. Kể lại được.
- **R_k = 0 (k > T) ⇒ G_T = 0** (4-03): sau khi kết thúc chỉ còn thưởng 0, nên lợi tức tính từ lúc kết thúc bằng 0. Kể lại được.
- **Truy hồi G_t = R_{t+1} + γ·G_{t+1}, G_T = 0** (4-06):
  - (1) là thưởng kế, nhận nguyên.
  - (2) là lợi tức từ bước sau, bị nhân γ.
  - G_T = 0 là điểm bắt đầu khi lùi.
  - Thay số ở 4-07. Kể lại được.
- **|G_t| ≤ R_max/(1−γ)** (4-06):
  - R_max chặn độ lớn mọi thưởng. Với xe đua là |−10|; trang ngầm cho điều này qua "|−10|".
  - (3) là tổng các trọng số, bằng 1/(1−γ).
  - Kết quả là 20. Kể lại được.
- **"Trung bình tổng thưởng là lợi tức chiết khấu"** (4-05): kể được nhờ hàng "góp vào trung bình". Chỉ còn chỗ nhập nhằng giữa thưởng và xác suất nêu ở 2c.

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| Đảo thứ tự thành 4-02 → 4-04 → 4-03 → 4-05 | Đã làm | Tốt. Định nghĩa γ đi liền ba biểu đồ γ. Ô xám "dừng, thưởng 0" ở 4-05 nối với trạng thái hấp thụ vừa học. Chỗ nối 4-03 → 4-05 vẫn chỉ dựa vào hình giống nhau (xem dưới). |
| 4-03: câu dẫn "Quỹ đạo mẫu dừng ở T=4: kéo dài dãy thưởng bằng 0." | Đã làm, đúng nguyên văn | Tốt. Hết ý sai "công thức cần sửa". |
| 4-03: chuyển nhãn "Q hấp thụ" | Đã làm | Tốt. Nhãn nằm ngay dưới ô Q. |
| 4-03: giải đáp Q ∉ S | Chưa làm | Vẫn là chỗ sinh viên vấp. Có cách sửa không tốn âm tiết (xem dưới). |
| 4-04: tô cột k = 3, nhãn "−10 góp 0 / −1,25 / −7,29" | Đã làm đủ | Tốt. Hình nay có số của xe đua và báo trước "Diễn giải" ở 4-07. Còn thiếu chỉ rõ −10 là R₄ của quỹ đạo mẫu. |
| 4-05: thêm "Giả thiết: …" | Đã làm, thêm cả "độc lập" | Tốt. Trả lời luôn câu "vì sao lũy thừa". |
| 4-05: hàng "góp vào trung bình", "cộng = 2 = G₀" | Đã làm phần lớn | Hàng góp có, ngoặc ghi "cộng = 2", thiếu "= G₀". Thưởng toàn bằng 1 làm ô "1·½" không phân biệt được thưởng với xác suất. |
| 4-05: bỏ nhãn "số bước trung bình = tổng cột" | Đã làm | Tốt. Trang về khoảng 30 âm tiết, đúng trần. |
| 4-06: Trực quan có đường tính cho G₁ | Làm một nửa | Dòng đổi thành "G₁ = G₀" nhưng không có lý do (cùng dãy 1, 1, …) và không ra G₀ = 2. |
| 4-06: "(3) tổng cột" → "(3) tổng trọng số" | Đã làm | Tốt. |
| 4-06: ghi rõ R_max = 10 | Làm một phần | "|−10|" đủ để hiểu, nhưng dòng thành "Ý nghĩa: xe đua: …" với hai dấu hai chấm. |
| 4-06: thêm tên tiếng Anh cho "truy hồi" | Chưa làm | Nhỏ. |
| 4-07: vòng nét đứt → "nhánh khác, ½" | Đã làm | Tốt. Nối với câu cuối 4-08. |
| 4-07: "Một lượt lùi cho mọi G_t." | Đã làm | Tốt. Lợi ích so với cộng chuỗi đã hiện ra. |
| 4-08: "Xe có thể ở lại Mát: lợi tức ngẫu nhiên." | Đã làm | Tốt. Trạm dừng có chứng cứ (vòng "nhánh khác" ở 4-07). |
| 4-01/4-02: giữ lời hứa "so được"; 4-02 bỏ dòng lặp "= 2" | Chưa làm | Đây là chỗ hụt lớn nhất còn lại của ý đồ. Con số 2 nay xuất hiện ba lần (4-01, 4-02, 4-05). |
| 4-01: rút âm tiết (khoảng 42/40 nếu tính nhãn hàng bảng) | Chưa làm | Vẫn chờ `deck_lint.py` xác nhận (xem Câu hỏi cho tác giả). |

Tóm lại, 13 trên 17 đề xuất đã được làm hoặc làm một phần. Các sửa về hình (4-03, 4-04, 4-05, 4-07) làm tốt. Còn hở ba chỗ:
- lời hứa "so được" ở 4-01;
- dòng Trực quan ở 4-06;
- phép nhân "thưởng × xác suất" ở 4-05 chưa nhìn ra được.

## Kiểm trình tự học phần (NT-RL-14)

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt. Không có trang "Thuật toán." hay listing. Tính ngược ở 4-07 là phép tính tay. |
| Mở đầu: bài toán, ví dụ xe đua, ứng dụng có nguồn | Đạt (ngoài phạm vi chấm): L02-1-05, 1-06, 1-07 (Szepesvári 2010), 1-08 (Gymnasium 1.4.0). |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Đạt về khung, còn hai chỗ lệch nhỏ.** Khung là: vấn đề và số (4-01), trực giác và phát biểu (4-02), trực giác γ (4-04), khái niệm phụ hấp thụ (4-03), diễn giải (4-05), trực giác và phát biểu mệnh đề (4-06), vận dụng (4-07), kiểm tra (4-08). Lệch 1: ví dụ "luôn chậm = 2" được lặp ở 4-02 và 4-05 thay vì đẩy thêm một bước (4-02 có thể cho số của cách lái thứ hai, 4-05 có thể dùng quỹ đạo mẫu). Lệch 2: 4-05 không được dùng lại ở trang sau, nên vai trò của nó trong chuỗi chưa rõ. Trừ ở "Mạch dẫn dắt". |
| Mỗi mạch nội dung có "Câu hỏi:" | Đạt: L02-4-08. Câu hỏi kiểm đúng giả thiết "T = ∞ ⇒ γ < 1". |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt (ngoài phạm vi): L02-6-12, 6-13. Bài 02.11–02.14 xếp cho mạch 4 ở L02-7-05. |
| v_π, q_π không qua phương trình Bellman | Đạt: mạch chỉ có truy hồi trên G_t của một dãy thưởng cho sẵn. Một lưu ý: dòng Trực quan 4-06 "G₀ = 1 + ½G₁, G₁ = G₀" mời sinh viên giải G₀ = 1 + ½G₀. Với luôn chậm (tất định), đây trùng phương trình Bellman của v(M) ở Bài 03. Đề xuất bên dưới thay bằng phép kiểm số, không giải phương trình điểm bất động. |

## Nhận xét và đề xuất theo trang

**L02-4-01: vấn đề**
- Bảng hai tầng hiện dần vẫn là trang mở mạch tốt.
- **Tên gọi không thống nhất:** "Lái chậm mãi" (4-01, 4-02, 4-06) và "Luôn chậm" (4-05, cũng là tên ở L02-1-10, 2-01, 2-06, 5-01) cùng chỉ một cách lái. Đề xuất dùng một tên "luôn chậm" cho cả mạch, kể cả tiêu đề: "Luôn chậm: tổng phần thưởng không hữu hạn". Số âm tiết không đổi.
- **Lời hứa "không so được":** giữ câu này vì đó là động cơ của mạch, nhưng phải đóng nó ở 4-06 và 4-08 (xem dưới).

**L02-4-02: định nghĩa**
- Dòng cuối "Lái chậm mãi, γ = ½: … = 2" lặp nguyên kết quả bảng 4-01. Đề xuất thay bằng cách lái thứ hai của 4-01: **"Nhanh, ở lại Mát mãi: 2 + ½·2 + ¼·2 + ⋯ = 4."** Dòng này cho thấy cách lái thứ hai giờ cũng ra một số hữu hạn, và khớp "Mát lâu ≈ 4" ở L02-5-01.
- Để bù khoảng 1 âm tiết, rút câu dẫn thành "Trọng số giảm, tổng hữu hạn."

**L02-4-04: trọng số theo γ**
- Ba biểu đồ và ô cam k = 3 làm tốt.
- Đề xuất đổi nhãn "−10 góp …" thành **"R₄ = −10 góp −1,25"** (và tương tự cho hai biểu đồ kia). Khi đó:
  - chú thích "trọng số γ^k của R_{t+k+1}" với t = 0, k = 3 trỏ đúng R₄;
  - sinh viên nhận ra đây là thưởng cuối của quỹ đạo mẫu (L02-2-04).
- Nhãn vẫn ≤ 5 âm tiết nên không tính vào số đếm.

**L02-4-03: trạng thái hấp thụ**
- Câu dẫn và vị trí nhãn đã sửa tốt.
- Đề xuất đổi nhãn dưới ô Q thành **"Q hấp thụ, ngoài S"** (5 âm tiết, không tính vào số đếm). Nhãn này giải đáp xung đột với L02-3-09 mà không tốn chữ trên trang, vốn đã khoảng 31 âm tiết.

**L02-4-05: xác suất còn chạy** (sửa tốt nhất so với lần trước, còn một bước để thành hình tự đọc được)
- **Phân biệt hai thừa số bằng màu:** trong hàng "góp vào trung bình", tô thừa số thưởng màu cam và thừa số xác suất màu xanh. Đây đúng là quy ước màu của R và γ ở các công thức.
- **Dùng quỹ đạo mẫu thay cho dãy toàn 1** (đề xuất chính):
  - hàng "thưởng nhận": 2, 1, 2, −10;
  - hàng "góp vào trung bình": 2·1, 1·½, 2·¼, −10·⅛;
  - ngoặc cuối hàng: "cộng = 1,75 = G₀".

  Lợi ích:
  1. Thừa số thưởng khác thừa số xác suất, nên phép nhân hiện ra.
  2. Ô xám "dừng, thưởng 0" sau bước 3 trùng với Q của quỹ đạo mẫu, nên nối thẳng với 4-03.
  3. Số 1,75 được báo trước để 4-07 kiểm lại bằng cách lùi, và "Cách khác" ở 4-07 thành phép đối chiếu.
  4. Bỏ được lần thứ ba của con số 2.
- Khi đó **bỏ dòng cuối "Luôn chậm, γ = ½: … = 2"**. Hình đã ghi kết quả, và trang về khoảng 26 âm tiết, dưới trần 30.
- Đổi nhãn ô xám thành **"dừng: hấp thụ, thưởng 0"** (≤ 5 âm tiết) để chỗ nối 4-03 → 4-05 có chữ, không chỉ dựa vào hình giống nhau.

**L02-4-06: truy hồi và chặn**
- **Dòng Trực quan:** thay "G₀ = 1 + ½G₁, G₁ = G₀" bằng **"Trực quan. Luôn chậm: G₁ = 2 (cùng dãy 1, 1, …), G₀ = 1 + ½·2 = 2."** Dòng mới:
  - có lý do cho G₁;
  - kết thúc bằng một phép kiểm số;
  - tránh giải phương trình điểm bất động, vốn là dạng của Bài 03.
- **Dòng Ý nghĩa:** đổi thành **"Ý nghĩa: mọi cách lái: |G_t| ≤ |−10|/(1−½) = 20."** Dòng mới:
  - bỏ dấu hai chấm kép;
  - nói rõ chặn đóng vấn đề 4-01 cho mọi cách lái, kể cả lượt không dừng.

  Số âm tiết gần như không đổi.
- Nếu còn chỗ (trang khoảng 38/40), thêm tên tiếng Anh ở tiêu đề: "Hệ thức truy hồi (recursive relation) …". Tiêu đề không tính âm tiết.

**L02-4-07: tính ngược**
- Trang tốt nhất của mạch. Hình, bảng hiện dần và ba dòng bên phải khớp nhau.
- Tinh chỉnh: "Mọi G_t nằm trong [−20, 20]: khớp chặn (b)." Câu này cho thấy dòng đó là phép kiểm của mệnh đề 4-06.

**L02-4-08: câu hỏi**
- Câu hỏi kiểm đúng giả thiết γ = 1 chỉ dùng được khi lượt dừng.
- Đề xuất nối dòng cuối với lời hứa của 4-01: **"Xe có thể ở lại Mát: lợi tức ngẫu nhiên, chưa đủ để so."** Mạch khép đúng vòng: vô hạn → hữu hạn → còn ngẫu nhiên. Trang không nêu tên bài sau.
- Tinh chỉnh cho Lời giải: thêm "(C) khi luôn chậm". Cùng γ = 1, cách lái không dừng mới cho "không xác định", nên phân biệt hiện rõ.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn hai điểm cần tác giả xác nhận, không ảnh hưởng điểm:
1. `deck_lint.py` có tính nhãn hàng của bảng ở L02-4-01 ("phần thưởng", "tổng có trọng số", …) vào số âm tiết không? Nếu có, trang khoảng 42/40. Khi đó có thể bỏ "tổng 1+1+1+⋯" ở dòng đầu, vì bảng đã cho dãy.
2. Một dòng Trực quan dạng "G₀ = 1 + ½G₀" (truy hồi trên lợi tức của một dãy tất định) có bị xem là lấn sang phương trình Bellman của Bài 03 không? Đề xuất ở 4-06 tránh được câu hỏi này, nhưng nên chốt thành quyết định.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: vấn đề (4-01) và trạm dừng (4-08) kể lại được, nhưng lời hứa "không so được" không được đóng trong mạch, vì 4-02 lặp số 2 thay vì cho số của cách lái thứ hai và 4-08 không nói "chưa đủ để so". |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8: chiết khấu, hấp thụ, xác suất còn chạy và tính ngược đều kể được bằng lời; còn G₁ = G₀ ở 4-06 không có lý do, ô "1·½" ở 4-05 không tách được thưởng với xác suất, Q ∉ S ở 4-03 chưa giải đáp. |
| Mạch dẫn dắt | 8,5 | Mốc 8: thứ tự mới hợp lý và mỗi trang đẩy câu hỏi thêm một bước; còn số 2 lặp ba lần (4-01, 4-02, 4-05), chỗ nối 4-03 → 4-05 chỉ dựa vào hình giống nhau, và 4-04 dùng −10 trước khi quỹ đạo mẫu được nhắc lại. |
| Trực quan hóa | 8,5 | Mốc 8: bảng hiện dần, dòng thời gian thưởng 0, ba biểu đồ có ô k = 3, sơ đồ còn chạy và chuỗi lùi đều mang ý chính; còn hình 4-05 không phân biệt được hai thừa số, và nhãn "−10" ở 4-04 phải đọc kèm L02-2-04. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8: mọi công thức chính có dòng thay số xe đua (2; G_T = 0; −10, −3, −0,5, 1,75; 20; −5); còn G₁ = G₀ ở 4-06 là chỗ phải đoán, R_max = 10 chỉ ngầm qua "|−10|". |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: định nghĩa, hấp thụ, diễn giải xác suất (nay có giả thiết và hàng góp) và mệnh đề (a)(b) đều có trực giác trên ví dụ cùng dòng chứng minh nằm trong ngoặc; phần còn lại chỉ là tinh chỉnh. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi bước tính ngược ở 4-07 gắn với một tính chất đã nêu (G_T = 0 ở 4-03, ×γ rồi +R ở 4-06, kiểm [−20, 20] bằng chặn), lợi ích "một lượt lùi cho mọi G_t" đã ghi trên trang. |
