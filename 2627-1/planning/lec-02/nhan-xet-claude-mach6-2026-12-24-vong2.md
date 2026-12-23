# Nhận xét của Claude CLI (thay Codex): mạch 6 "Thiết kế phần thưởng", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `7b542db` cộng thay đổi chưa commit; 14 trang (L02-6-00, L02-6-01, L02-6-02, L02-6-03, L02-6-04, L02-6-05, L02-6-06, L02-6-07, L02-6-08, L02-6-09, L02-6-10, L02-6-11, L02-6-12, L02-6-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Thiết kế phần thưởng" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/6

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
Ảnh đính kèm là 14 trang của phần này, đúng thứ tự trình chiếu (L02-6-00, L02-6-01, L02-6-02, L02-6-03, L02-6-04, L02-6-05, L02-6-06, L02-6-07, L02-6-08, L02-6-09, L02-6-10, L02-6-11, L02-6-12, L02-6-13), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-6-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo nhận xét mạch 6 "Thiết kế phần thưởng" (L02-6-00 … L02-6-13), bản sau chỉnh sửa

## Kể lại như sinh viên

*(Chỉ dựa trên ảnh và chữ của 14 trang, cùng những gì mạch 1–5 đã dạy.)*

### 1. Ý đồ của phần này

Ở mạch 5 em đã tính được $v_{\pi_1}(\mathrm M)=3{,}5$. Mạch này nhắc rằng con số đó chỉ đo phần thưởng do người thiết kế đặt. Thưởng đặt lệch thì tác tử tối ưu sai thứ, như thuyền CoastRunners quay vòng ăn điểm mà không về đích (L02-6-01). Thưởng đúng ý, như thưởng khi thắng ván, thì thưa: 40 nước chỉ có một ô +1 nên học chậm. Thưởng dày, như thưởng ăn quân, thì dễ lệch và có thể dẫn tới thua (L02-6-02). Câu hỏi của mạch là: thêm thưởng thế nào để học nhanh hơn mà chính sách tốt hơn vẫn tốt hơn.

Mạch thử lần lượt ba cách thêm thưởng: cộng hằng số, thưởng mục tiêu phụ, định hình theo thế năng. Chỉ cách cuối giữ thứ tự với mọi chính sách. Mạch kết bằng giới hạn: định hình không cứu được thưởng gốc sai, khi đó phải sửa đặc tả (bài mê cung).

- **Phải đoán (L02-6-02):** vì sao thưa thì học chậm. Em tự suy từ hình (39 ô bằng 0, không biết nước nào góp vào thắng), nhưng trang chỉ khẳng định.
- **Phải đoán (L02-6-07, L02-6-08):** "học nhanh hơn" được minh họa ở hình xe đạp ("mỗi bước tới gần: +"). Trên xe đua, trang không chỉ ra thưởng thêm báo sớm cho tác tử điều gì.

### 2. Các phương pháp

**(a) Cộng hằng số (L02-6-03 → L02-6-05)**
- *Ý tưởng:* cộng cùng một số $b$ vào mọi phần thưởng, như chi phí thời gian.
- *Cách làm:* mỗi bước nhận thêm $b$, nên lợi tức tăng thêm $b$ nhân tổng trọng số của các bước còn chạy.
  - Lượt không dừng: tổng trọng số là $1/(1-\gamma)=2$ với mọi chính sách. Mọi giá trị dịch cùng lượng, thứ tự giữ ($\pi_1$: 3,5 thành 1,5; luôn chậm: 2 thành 0).
  - Lượt dừng được: chính sách dừng sớm cộng ít lần hơn (hình cột: chậm ở Nóng tổng 2, nhanh ở Nóng tổng 1). Với chi phí $c>12{,}5$, lái nhanh ở Nóng, tức lao vào Quá nhiệt để thôi trả phí, lại có giá trị lớn hơn (L02-6-04).
- *Vì sao trả lời được câu hỏi:* cách này cho biết khi nào thứ tự giữ và khi nào đổi. Nó không giúp học nhanh: "Hằng số không chỉ hướng" (L02-6-06).
- *Khác cách khác:* lượng thêm không phụ thuộc trạng thái.
- **Phải đoán (L02-6-03):** "lượt không kết thúc" ở đây nghĩa là $\pi_1$ và luôn chậm không vào Q. Em phải nhớ lại L02-1-10 mới biết.

**(b) Thưởng mục tiêu phụ (L02-6-06)**
- *Ý tưởng:* thưởng khi tới gần mục tiêu phụ, không trừ khi đi ra xa.
- *Cách làm:* xe đạp đi vòng quanh điểm xuất phát. Nửa vòng tới gần được "+", nửa vòng ra xa được 0, nên mỗi vòng lãi +1. Tác tử học cách đi vòng thay vì tới cờ (Randløv, Alstrøm, 1998).
- *Vì sao:* thưởng có hướng nên dày hơn hằng số, nhưng tạo ra vòng thưởng dương nên lệch.
- *Khác (a):* phụ thuộc trạng thái nên chỉ được hướng đi.

**(c) Định hình theo thế năng (L02-6-07 → L02-6-10)**
- *Ý tưởng:* mỗi trạng thái có một thế năng $\Phi$, bằng 0 khi kết thúc. Thưởng thêm là thế năng sau (chiết khấu) trừ thế năng trước.
- *Cách làm:* lên thế năng thì được cộng, xuống thì bị trừ, nên vòng kín không lãi (hình L02-6-07, "$\gamma=1$: tổng 0").
  - Cộng dọc quỹ đạo, phần "sau" của bước này khử phần "trước" của bước kế (các ô gạch chéo ở L02-6-08). Chỉ còn lại $-\Phi$ của trạng thái xuất phát.
  - Luôn chậm và quỹ đạo mẫu cùng xuất phát từ Mát nên cùng bị trừ 1.
- *Vì sao giải được:* lượng trừ chỉ phụ thuộc trạng thái đầu, như nhau cho mọi chính sách. Chênh lệch giữ, nên thứ tự giữ (bảng L02-6-10).
- *Khác (b):* có trừ khi đi xuống, nên không lãi khi đi vòng.
- **Phải đoán (L02-6-07 ↔ L02-6-08):** hình xe đạp ghi "$\Phi$ tăng dần về đích, đích $\Phi=0$", tức trạng thái kết thúc có thế năng cao nhất. Ở xe đua, trạng thái kết thúc Q lại thấp nhất ($\Phi(\mathrm M)=1>\Phi(\mathrm Q)=0$). Chữ "an toàn" giúp đoán ra quy tắc "$\Phi$ cao ở trạng thái tốt", nhưng định nghĩa không nói.
- **Phải đoán (L02-6-07 ↔ L02-6-09):** hình dùng $\gamma=1$, còn mệnh đề đòi $\gamma<1$. Em không biết định hình có còn đúng khi $\gamma=1$ hay không.

**(d) Sửa đặc tả (L02-6-10 → L02-6-13).** Định hình giữ thứ tự, nên ở CoastRunners vòng ăn điểm vẫn tốt nhất. Bài mê cung: với $\gamma=1$, mọi đường đều có lợi tức 1, nên phải đổi thưởng gốc (chi phí mỗi bước, hoặc $\gamma<1$).
- **Không rút ra được từ trang chiếu (L02-6-11):** vì sao câu hỏi về *thưởng thêm* (từ Nóng về Mát) lại kết luận "Thưởng gốc sai thì sửa đặc tả". Trong câu hỏi, thưởng gốc không sai; cái sai là phần thưởng thêm không có dạng thế năng.
- **Phải đoán (L02-6-13):** cách sửa (c) "chi phí 1 mỗi bước" chính là cộng hằng số khi lượt kết thúc được (L02-6-05), lần này cố ý để đổi thứ tự. Trang không nói ra điều đó.

### 3. Các công thức chính

| Trang | Công thức | Kể lại |
|---|---|---|
| L02-6-03 | $R'_k=R_k+b\Rightarrow G'=G+b\sum\gamma^k=G+\frac b{1-\gamma}$ | $b$: lượng cộng mỗi bước. (1): tổng trọng số các bước, bằng 2 khi $\gamma=\tfrac12$. Kết quả: mọi lợi tức dịch cùng lượng. Kể được. |
| L02-6-04 | $q'_{\pi_1}(\mathrm N,\mathrm{ch})=2{,}5-2c$, $q'_{\pi_1}(\mathrm N,\mathrm{nh})=-10-c$ | 2,5 là giá trị cũ ($\pi_1$ chậm ở Nóng). $-c/(1-\tfrac12)$ là phí trả mãi, $-c$ là phí trả một lần. Hai đường cắt nhau ở $c=12{,}5$. Kể được. |
| L02-6-05 | $v'_\pi=v_\pi+b\,\mathbb E_\pi[\sum_0^{T-1}\gamma^k\mid S_0=s]$ | (1) là tổng trọng số tới lúc dừng, phụ thuộc chính sách qua $T$; hình cho 2 và 1. **Phải đoán:** (1) không có dòng chú giải như ở L02-6-03. Cột phải ghi "cộng thêm 2b, b" nhưng không nối với $-2c$, $-c$ của trang trước. |
| L02-6-07 | $F=\gamma\Phi(s')-\Phi(s)$ | (1) thế năng sau, có chiết khấu; (2) thế năng trước; hiệu dương khi đi lên. Kể được. Dấu của $\Phi$: phải đoán (xem trên). |
| L02-6-08 | $F(\mathrm M,\mathrm{ch},\mathrm M)=\tfrac12\cdot1-1=-\tfrac12$ | Mỗi ô là $\gamma^kF$; số trùng ở hai ô kề khử nhau; tổng tiến về $-\Phi(\mathrm M)=-1$, nên lợi tức 2 thành 1. Kể được. |
| L02-6-09 | $v'_\pi=v_\pi-\Phi(s)$, $q'_\pi=q_\pi-\Phi(s)$ | (1) chung cho mọi chính sách, nên hiệu giữa hai chính sách không đổi. Kể được. $q'$ không có dòng thay số. |
| L02-6-13 | $G_0=1$; $-k$; $\gamma^{k-1}$ | Thưởng +1 ở bước $k$ có trọng số $\gamma^{k-1}$. Kể được. |

Tôi đã kiểm lại mọi số của mạch: cạnh $F$ ($-\tfrac12,-1,+\tfrac12,0,0$), các tổng tích lũy $-\tfrac12,-\tfrac34,\dots$ và $-1,-\tfrac34,-1,-1$, giao điểm $c=12{,}5$, bảng L02-6-10, lời giải 02.21. Tất cả đều đúng.

---

## Đối chiếu với nhận xét lần trước

| # | Đề xuất trước | Đã làm? | Mức độ, phần còn lại |
|---|---|---|---|
| 1 | L02-6-02: hình hai dải 40 nước; nói rõ hai yêu cầu | Có | Hình làm tốt, đọc được không cần chữ. Dòng cuối "Sửa để học nhanh: chính sách hơn vẫn hơn." vẫn nén hai yêu cầu vào một câu. Chưa có lý do "thưa thì chậm". |
| 2 | L02-6-03: câu mở "chi phí thời gian", sửa điều kiện | Phần lớn | Câu mở đã sửa. Điều kiện thành "lượt không kết thúc", nhưng chưa nêu rằng $\pi_1$ và luôn chậm không vào Q. |
| 3 | L02-6-04: $b=-c$; nhãn "lao vào Q" | Có, đầy đủ | Tốt. |
| 4 | L02-6-05: hình cột trọng số thay câu chữ | Có | Hình tốt, đã bỏ dòng mở. Chưa có chú giải (1), chưa nối với $-c$, chưa nói trường hợp $T=\infty$ trùng L02-6-03. |
| 5 | L02-6-06: câu chuyển, nguồn xe đạp | Có | Nguồn nằm trên hình. Câu chuyển đã có. Randløv, Alstrøm (1998) chưa có trong "Tài liệu tham khảo" (L02-7-06, ngoài phạm vi chấm). |
| 6 | L02-6-07: hình $\Phi$ và vòng không lãi, trực quan trước định nghĩa | Có, tốt | Đây là cải thiện lớn nhất của bản này. Còn lẫn dấu của $\Phi$ giữa hình xe đạp và xe đua. |
| 7 | L02-6-08: lý do chọn $\Phi$, nhãn "quỹ đạo mẫu" | Có | Đã thêm "an toàn" và "quỹ đạo mẫu". Dòng cuối được đổi thành nối với lợi tức ($2-1=1$), tốt hơn đề xuất cũ. |
| 8 | L02-6-10: cột chênh lệch, câu mở, lý do CoastRunners | Một phần | Câu mở đã sửa. Chênh lệch chỉ nói bằng chữ, chưa vẽ hay ghi số. |
| 9 | L02-6-11: nối lời giải với dạng thế năng; sửa lượt bấm 2 | **Chưa** | Lượt bấm 2 vẫn lạc ý (xem đề xuất 1 bên dưới). |
| 10 | L02-6-13: nối (c) với cộng hằng số | **Chưa** | |
| 11 | Hai tiêu đề song song L02-6-03/05 | Có | |

Kết luận: 8/11 đề xuất đã làm, hầu hết làm tốt; ba đề xuất có ích nhất (4, 6, 7) được làm bằng hình. Còn hai đề xuất chưa làm (9, 10), và cả hai nằm ở khâu *vận dụng* cuối mạch.

---

## Kiểm trình tự (NT-RL-14) cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Không có thuật toán chính | Đạt. |
| Mạch mở đầu nêu bài toán, ví dụ chung, ứng dụng có nguồn | Đạt ở mạch 1. Trong mạch 6, CoastRunners và xe đạp đều có nguồn trên mặt trang. |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Cụm cộng hằng số (L02-6-03 → L02-6-05) và cụm thế năng (L02-6-07 → L02-6-11) đi đúng thứ tự. **Lệch (Mạch dẫn dắt):** (i) cụm mục tiêu phụ (L02-6-06) không có ví dụ có số trên xe đua; số chỉ xuất hiện ở câu hỏi L02-6-11. (ii) Khâu vận dụng ở L02-6-11 và L02-6-13 chưa dùng hai mệnh đề vừa học (đề xuất 1 và 4 bên dưới). |
| Mỗi mạch nội dung có một "Câu hỏi:" | Đạt (L02-6-11). |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt (L02-6-12, L02-6-13). |
| $v_\pi$, $q_\pi$ không qua phương trình Bellman | Đạt. L02-6-04 dùng $q_{\pi_1}(\mathrm N,\mathrm{ch})=v_{\pi_1}(\mathrm N)$ cùng phép dịch tổng trọng số; L02-6-08 cộng theo quỹ đạo; L02-6-10 trừ $\Phi$. |

---

## Nhận xét theo trang

**Điểm mạnh**
- **L02-6-07.** Hình mới (nền tô theo $\Phi$, vòng có "+" bên tới gần và "−" bên ra xa, "$\gamma=1$: tổng 0") đặt cạnh hình xe đạp ở L02-6-06 tạo thành một cặp so sánh trực quan: cùng một vòng, thưởng mục tiêu phụ thì lãi, thế năng thì không.
- **L02-6-05.** Hai hàng cột trọng số biến "dừng sớm, cộng ít lần" thành điều thấy bằng mắt. Hình dùng cùng kiểu cột xanh với L02-4-04 và L02-4-05.
- **L02-6-08.** Hình khử nhau vẫn là trang mạnh nhất. Dòng cuối "lợi tức 2 thành $2-1=1$" nối mệnh đề với một con số sinh viên đã biết.
- **L02-6-02.** Hai dải 40 nước cho thấy ngay "thưa" và "dày, lệch", khớp với tiêu đề "đặc tả điều cần đạt, không đặc tả cách đạt".

**Vấn đề và đề xuất** (không thêm trang)

1. **L02-6-11, lượt bấm 2 — Mạch dẫn dắt, Từ lý thuyết đến thuật toán.**
   - *Vấn đề:* câu hỏi nói về một thưởng thêm không có dạng thế năng, nhưng kết luận lại là "Thưởng gốc sai thì sửa đặc tả". Hai ý không nối nhau. Lời giải cũng chưa đặt thưởng thêm này cạnh dạng thế năng vừa học.
   - *Đề xuất:* thay lượt bấm 2 bằng "Dạng thế năng, $\Phi(\mathrm M)=1$: về $+\tfrac12$, đi $-1$, vòng không lãi." Các số này trùng nhãn cạnh ở L02-6-08.
   - Có thể thêm một hình nhỏ: vòng Mát ⇄ Nóng, hai nhãn trên mỗi cạnh. Lớp câu hỏi ghi "Nóng→Mát +1, Mát→Nóng 0", màu cam. Lớp lời giải (lượt bấm 2) ghi "+½, −1", màu xanh.
   - Chuyển câu "Thưởng gốc sai thì sửa đặc tả" sang L02-6-10, nối vào dòng CoastRunners: "Định hình CoastRunners: vòng ăn điểm vẫn tốt nhất; thưởng gốc sai thì sửa đặc tả."

2. **L02-6-08 — Ý đồ, Hiểu trực quan (học nhanh trên ví dụ chung).**
   - *Vấn đề:* mạch hứa "học nhanh" ở L02-6-02, nhưng trên xe đua chỉ chứng minh phần "giữ thứ tự". Trang có thể đã vượt trần 30 của trang có hình (chữ dẫn khoảng 29 âm tiết, cộng các nhãn dài).
   - *Đề xuất:* thay dòng mở "Ở lại Mát vẫn bị trừ, do chiết khấu." bằng "Mát sang Nóng: $-1$ ngay, trước khi gặp $-10$." Ý về chiết khấu đã có ở nhãn cạnh "−½: chiết khấu".
   - Dòng mới cho thấy thưởng thêm báo sớm rằng Nóng kém an toàn, tức phần "dày" của định hình, ngay trên ví dụ chung.
   - Đổi tiêu đề thành "Thưởng thêm co lại trên hai quỹ đạo từ Mát", cho khớp với hình có hai hàng.

3. **L02-6-07 — Liên kết ví dụ–toán (nghĩa và dấu của $\Phi$).**
   - *Đề xuất:* sửa định nghĩa thành "$\Phi(s)$: thế năng, cao ở trạng thái tốt, 0 khi kết thúc." Như vậy xe đạp (đích tốt) và xe đua (Q xấu, Mát an toàn) cùng một quy tắc.
   - Để giữ trần, bỏ dòng mở "Tổng thêm chỉ tùy trạng thái đầu." Ý này là nội dung mệnh đề L02-6-09 và đã có ở dòng mở "Mọi quỹ đạo đều co lại" của trang đó.

4. **L02-6-13 — Từ lý thuyết đến thuật toán.**
   - *Đề xuất:* sửa (c) thành "Chi phí 1 mỗi bước, như cộng hằng số khi lượt kết thúc được: $G_0=-k$." Bỏ "Bỏ +1" để bù âm tiết.
   - Thay dòng cuối bằng "Định hình theo thế năng giữ thứ tự: không sửa được; thưởng không nói thoát nhanh."
   - Như vậy bài tổng hợp dùng lại cả hai mệnh đề của mạch: một để đổi thứ tự có chủ ý, một để thấy vì sao định hình không đủ. Giữ trang ≤ 40 âm tiết.

5. **L02-6-05 và L02-6-09 — Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán.**
   - *Vấn đề:* hai mệnh đề đòi $\gamma<1$, trong khi hình L02-6-07 và bài mê cung dùng $\gamma=1$.
   - *Đề xuất:* đổi giả thiết ở cả hai trang thành "$\gamma<1$ hoặc luôn kết thúc", trùng điều kiện định nghĩa $v_\pi$ ở L02-5-05. Dòng chứng minh vẫn đúng: tổng co lại còn $\Phi(S_T)-\Phi(S_0)$, và cộng $b$ đúng $T$ lần.
   - Ở L02-6-05, đổi tiêu đề hình thành "(1): $\gamma^k$ tới lúc dừng" để chú giải (1). Ở cột phải ghi "$b=-c$: $-2c$" và "$-c$" để nối với hai đường thẳng của L02-6-04.

6. **L02-6-10 — Trực quan hóa.**
   - *Vấn đề:* "chênh lệch giữ nguyên" chỉ nói bằng chữ.
   - *Đề xuất:* thay bảng bằng hai trục số dọc (gốc | sau định hình) cho mỗi trạng thái. Ở Mát, $\pi_1$ đi 3,5 → 2,5 và luôn chậm đi 2 → 1, hai mũi tên cùng dài $-1$, ngoặc chênh 1,5 ở cả hai bên. Ở Nóng, cả hai mũi tên dài 0, chênh 0,5.
   - Nếu giữ bảng: thêm một hàng $q'_{\pi_1}(\mathrm M,\mathrm{ch})=2{,}75-1=1{,}75<2{,}5$. Hàng này cho công thức $q'$ ở L02-6-09 một dòng thay số và nối với phép so $3{,}5>2{,}75$ của mạch 5.

7. **L02-6-02 — Ý đồ.**
   - *Đề xuất:* thay "Sửa để học nhanh: chính sách hơn vẫn hơn." bằng "Thêm thưởng để học nhanh; chính sách hơn vẫn phải hơn." để tách rõ hai yêu cầu mà cả mạch sẽ kiểm.
   - Trên dải trên, ghi nhãn ngắn "39 nước: 0" dưới chuỗi ô xám để thấy vì sao thưa thì chậm. Bỏ "Tác tử học điều được thưởng." (tiêu đề đã nói) để giữ trần.

8. **L02-6-03 — Mạch dẫn dắt (nhỏ).**
   - *Đề xuất:* đổi câu điều kiện thành "$\gamma<1$, $\pi_1$ và luôn chậm không vào Q: giá trị dịch cùng lượng, thứ tự giữ." Câu này nói rõ "lượt không kết thúc" áp cho những chính sách nào.

9. **L02-6-06 — Mạch dẫn dắt (trình tự, nhỏ).**
   - *Đề xuất:* đổi câu mở thành "Hằng số không chỉ hướng; thưởng theo trạng thái chỉ hướng nhưng có thể lệch." để nêu đủ bước lập luận.
   - Ví dụ có số trên xe đua của cụm này nằm ở L02-6-11. Khi làm đề xuất 1, trang đó sẽ vừa là ví dụ có số vừa là phép so với dạng thế năng, nên chấp nhận được.

**Thứ tự ưu tiên:** đề xuất 1 và 4 trước (lấp chỗ "không rút ra được" và hai bước vận dụng chưa gắn mệnh đề), rồi 2, 3, 5. Các đề xuất còn lại là tinh chỉnh.

---

## Câu hỏi cho tác giả

1. **Bằng chứng "học nhanh".** Lần trước đã nêu: một đường cong học trên xe đua cần thuật toán chưa dạy, hoặc một ví dụ thứ hai tính tay đầy đủ, mà TB25 không cho. Bản này chọn mức trực giác (hình L02-6-07; đề xuất 2 bổ sung trên xe đua). Điểm này không tính vào điểm số. Nếu tác giả muốn có một dòng kết quả có nguồn (ví dụ "Randløv, Alstrøm 1998: có định hình, tới đích sau ít lượt hơn"), cần thêm tài liệu này vào L02-7-06. Hiện tài liệu chỉ được trích trên hình L02-6-06, chưa có trong danh mục.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và hai yêu cầu kể lại được từ L02-6-01, L02-6-02, nhưng phần "học nhanh" chưa hiện trên xe đua, và L02-6-11 kết bằng một câu không rút ra được từ trang. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: ba cách thêm thưởng đều kể được bằng lời kèm lý do nhờ các hình mới, còn phải đoán dấu và nghĩa của $\Phi$ (L02-6-07 ↔ L02-6-08) và trường hợp $\gamma=1$. |
| Mạch dẫn dắt | 8 | Mốc 8: các chỗ chuyển L02-6-03 và L02-6-06 đã có lý do, còn lượt bấm 2 ở L02-6-11 lạc ý, và cụm mục tiêu phụ thiếu ví dụ có số đúng chỗ trong trình tự. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: các so sánh chính (thưa/dày, dừng sớm, vòng không lãi, khử nhau) đã được vẽ, còn "chênh lệch giữ" (L02-6-10) và vòng Mát–Nóng (L02-6-11) chỉ bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức có dòng thay số đúng từ xe đua, còn (1) ở L02-6-05 chưa chú giải và chưa nối với $-c$, và dấu của $\Phi$ lẫn giữa hai hình. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: cả hai mệnh đề đều có trực giác bằng hình, ví dụ số và dòng chứng minh; giả thiết $\gamma<1$ so với hình $\gamma=1$ chỉ còn là tinh chỉnh. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: mệnh đề giữ thứ tự sinh ra quy tắc "trừ $\Phi$, không cần cộng $F$", nhưng hai bước vận dụng (L02-6-11, lời giải (c) của L02-6-13) chưa gắn với mệnh đề nào của mạch. |
