# Nhận xét của Claude CLI (thay Codex): mạch 6 "Thiết kế phần thưởng", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `7b542db` cộng thay đổi chưa commit; 14 trang (L02-6-00, L02-6-01, L02-6-02, L02-6-03, L02-6-04, L02-6-05, L02-6-06, L02-6-07, L02-6-08, L02-6-09, L02-6-10, L02-6-11, L02-6-12, L02-6-13).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Thiết kế phần thưởng" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/6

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
# Báo cáo góp ý mạch 6 "Thiết kế phần thưởng" (L02-6-00 … L02-6-13)

## Kể lại như sinh viên

*(Chỉ dựa trên ảnh và chữ trên 14 trang, cùng những gì các mạch 1–5 đã dạy.)*

### 1. Ý đồ của phần này

Ở mạch 5 em đã tính được giá trị, ví dụ $v_{\pi_1}(\mathrm M)=3{,}5$. Mạch này nói rằng con số đó chỉ đo phần thưởng do người thiết kế đặt ra. Thưởng đặt lệch thì tác tử tối ưu sai thứ, như thuyền CoastRunners cứ quay vòng ăn điểm mà không về đích (L02-6-01). Còn thưởng chỉ khi thắng thì thưa, học chậm (L02-6-02). Vì vậy cần thêm thưởng để học nhanh hơn, nhưng chính sách nào hơn thì phải vẫn hơn.

Mạch đi từ "phần thưởng là đặc tả", qua ba cách thêm thưởng: cộng hằng số, thưởng mục tiêu phụ, định hình theo thế năng. Cách cuối giữ được thứ tự với mọi chính sách. Cuối mạch là giới hạn: định hình không sửa được thưởng gốc sai, nên khi đó phải sửa đặc tả, như bài mê cung.

- **Không rút ra được từ trang chiếu (L02-6-02):** vì sao thưởng thưa thì học chậm. Trang chỉ khẳng định điều này, em đoán là do "ít tín hiệu".
- **Không rút ra được từ trang chiếu (L02-6-07 → L02-6-10):** định hình theo thế năng giúp học nhanh hơn ở chỗ nào. Mạch chỉ chứng tỏ nó *giữ thứ tự*. Nửa còn lại của yêu cầu nêu ở L02-6-02 ("sửa cho học nhanh") không được cho thấy trên xe đua hay trên hình nào.

### 2. Các phương pháp

**(a) Cộng hằng số (L02-6-03 → L02-6-05)**
- *Ý tưởng:* cộng cùng một số $b$ vào mọi phần thưởng.
- *Cách làm, kể bằng lời:* mỗi bước nhận thêm $b$. Lợi tức tăng thêm $b$ nhân với tổng trọng số của các bước còn chạy.
  - Nếu lượt không bao giờ dừng, tổng trọng số này như nhau với mọi chính sách. Khi đó mọi giá trị dịch cùng một lượng và thứ tự giữ nguyên ($\pi_1$: 3,5 thành 1,5; luôn chậm: 2 thành 0).
  - Nếu lượt dừng được, chính sách dừng sớm bị cộng ít lần hơn, nên thứ tự có thể đổi. Ở xe đua, khi chi phí mỗi bước $c>12{,}5$ thì lái nhanh ở Nóng (lao vào Quá nhiệt) lại có giá trị lớn hơn lái chậm.
- *Vì sao giải được vấn đề:* **không rút ra được từ trang chiếu (L02-6-03).** Trang mở bằng "Thưởng thưa: cộng hằng số mỗi bước", nhưng cộng cùng một số cho mọi bước thì không cho thêm thông tin trạng thái nào tốt hơn. Em không thấy nó chữa thưởng thưa thế nào.
- *Khác các cách khác:* đây là cách đầu tiên được thử, không phụ thuộc trạng thái.

**(b) Thưởng mục tiêu phụ (L02-6-06)**
- *Ý tưởng:* thưởng khi tiến gần một mục tiêu phụ, không trừ khi đi ra xa.
- *Cách làm:* mỗi lần tới gần thì cộng, đi ra xa thì được 0. Đi vòng tròn quanh điểm xuất phát thì mỗi vòng lãi $+1$, nên tác tử học cách đi vòng thay vì tới đích, giống CoastRunners.
- *Vì sao (một phần) giải được vấn đề:* thưởng dày hơn, nên học nhanh hơn. Trang chỉ khẳng định điều này.
- *Khác (a):* thưởng phụ thuộc trạng thái nên chỉ được hướng đi. Lý do phải bỏ (a) để sang (b) không được nêu trên trang.
- **Không rút ra được từ trang chiếu (L02-6-06):** "xe đạp" là bài toán gì (tác tử làm gì, thưởng gốc là gì), có phải trường hợp thật không, nguồn ở đâu.

**(c) Định hình theo thế năng (L02-6-07 → L02-6-10)**
- *Ý tưởng:* cho mỗi trạng thái một điểm thế năng $\Phi$, bằng 0 ở trạng thái kết thúc. Thưởng thêm ở mỗi bước là thế năng sau (có chiết khấu) trừ thế năng trước.
- *Cách làm, kể bằng lời:* lên thế năng thì được cộng, xuống thì bị trừ. Ở yên một chỗ có thế năng dương thì vẫn bị trừ một chút, do chiết khấu (Mát về Mát: $-\tfrac12$).
  - Cộng dọc một quỹ đạo, phần "sau" của bước này khử phần "trước" của bước kế (hình L02-6-08, các ô gạch chéo). Cuối cùng chỉ còn $-\Phi$ của trạng thái xuất phát.
  - Quỹ đạo luôn chậm và quỹ đạo mẫu M, N, M, N, Q xuất phát cùng từ Mát nên cùng bị trừ 1.
- *Vì sao giải được vấn đề:* lượng bị trừ chỉ phụ thuộc trạng thái xuất phát, không phụ thuộc chính sách. Mọi chính sách bị trừ như nhau, nên thứ tự giữ (bảng L02-6-10: $\pi_1$ vẫn hơn luôn chậm).
- *Khác (b):* có trừ khi đi xuống, nên đi một vòng kín không lãi.
  - **Phải đoán (L02-6-07):** trang chỉ khẳng định "Dạng hiệu không tạo vòng thưởng dương". Em phải tự áp dòng chứng minh ở L02-6-09 vào vòng xe đạp mới thấy vì sao.
- **Không rút ra được từ trang chiếu (L02-6-07, L02-6-08):** chọn $\Phi$ theo tiêu chí nào. Vì sao Mát 1 còn Nóng 0? "Điểm của trạng thái" là điểm theo nghĩa gì?

**Giới hạn và bài tập (L02-6-10 → L02-6-13).** Định hình giữ thứ tự, nên nếu thưởng gốc sai (CoastRunners) thì vòng ăn điểm vẫn tốt nhất. Thưởng gốc sai thì phải sửa đặc tả. Bài mê cung là một ví dụ: với $\gamma=1$, mọi đường đều có lợi tức 1, nên phải dùng chi phí mỗi bước hoặc lấy $\gamma<1$.
- **Phải đoán (L02-6-13):** "chi phí 1 mỗi bước" chính là cộng hằng số khi lượt dừng được (L02-6-05), lần này cố ý đổi thứ tự. Trang không nói ra điều đó.

### 3. Các công thức chính

| Trang | Công thức | Kể lại các thành phần |
|---|---|---|
| L02-6-03 | $R'_k=R_k+b\Rightarrow G'=G+b\sum\gamma^k=G+\frac{b}{1-\gamma}$ | $b$: lượng cộng mỗi bước. (1) $\sum\gamma^k$: tổng trọng số các bước, với $\gamma=\tfrac12$ bằng 2. Kết quả: mọi lợi tức dịch cùng $b/(1-\gamma)$. Kể được. |
| L02-6-04 | $q'_{\pi_1}(\mathrm N,\mathrm{ch})=2{,}5-2c$, $q'_{\pi_1}(\mathrm N,\mathrm{nh})=-10-c$ | 2,5 là giá trị cũ; $-c/(1-\tfrac12)$ là chi phí trả mãi; $-10-c$ là chi phí trả một lần rồi dừng. Hai đường cắt nhau ở $c=12{,}5$. Kể được. **Phải đoán:** $c$ ứng với $b=-c$ (không ghi trên trang). |
| L02-6-05 | $v'_\pi(s)=v_\pi(s)+b\,\mathbb E_\pi[\sum_{0}^{T-1}\gamma^k\mid S_0=s]$ | (1) là tổng trọng số trung bình của các bước tới lúc dừng, phụ thuộc chính sách qua $T$. **Phải đoán:** "Ý nghĩa" tính (1) cho *hành động* đầu (chậm 2, nhanh 1), tức là cho $q'$, trong khi mệnh đề phát biểu cho $v'$. Trường hợp $T=\infty$ trùng với L02-6-03, nhưng trang không nói. |
| L02-6-07 | $F(s,a,s')=\gamma\Phi(s')-\Phi(s)$ | (1) thế năng sau, có chiết khấu; (2) thế năng trước; hiệu dương khi đi lên. Kể được. Nghĩa và cách chọn $\Phi$: không rút ra được (L02-6-07). |
| L02-6-08 | $F(\mathrm M,\mathrm{ch},\mathrm M)=\tfrac12\cdot1-1=-\tfrac12$ và hình khử nhau | Từng ô là $\gamma^kF$; các số trùng nhau ở hai ô kề khử nhau; tổng tích lũy tiến về $-\Phi(\mathrm M)$. Kể được. |
| L02-6-09 | $v'_\pi=v_\pi-\Phi(s)$, $q'_\pi=q_\pi-\Phi(s)$ | (1) là lượng trừ chung cho mọi chính sách, nên hiệu giữa hai chính sách không đổi. Kể được. |
| L02-6-13 | $G_0=1$; $G_0=-k$; $G_0=\gamma^{k-1}$ | Thưởng +1 đến ở bước $k$ với trọng số $\gamma^{k-1}$ (theo định nghĩa ở mạch 4). Kể được. |

---

## Kiểm trình tự (NT-RL-14) cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Không có thuật toán chính | Đạt: mạch chỉ có khái niệm và mệnh đề. |
| Mạch mở đầu nêu bài toán, ví dụ chung xe đua, ứng dụng có nguồn | Đạt ở mạch 1 (tồn kho, Szepesvári 2010; Gymnasium 1.4.0). Trong mạch 6, CoastRunners có nguồn (L02-6-01). **Lệch:** "xe đạp" ở L02-6-06 là một trường hợp thật nhưng không có nguồn, và cũng không có trong "Tài liệu tham khảo". |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Cụm định hình theo thế năng (L02-6-07 → L02-6-11) đi đúng thứ tự. **Ba chỗ lệch:** (i) L02-6-03 đặt công thức trước số, và *vấn đề* nêu ra ("thưởng thưa") không khớp với cách chữa. (ii) Cụm mục tiêu phụ (L02-6-06) không có ví dụ có số trên xe đua; ví dụ này chỉ xuất hiện như câu hỏi ở L02-6-11. (iii) L02-6-07 đặt định nghĩa trước trực giác, và lời khẳng định "không tạo vòng" chưa có hình hay số đi kèm. |
| Mỗi mạch nội dung có một "Câu hỏi:" | Đạt (L02-6-11). |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt (L02-6-12, L02-6-13). Bài này dùng lợi tức, $\gamma$, kết thúc và đặc tả thưởng, nhưng chưa dùng định hình theo thế năng (xem đề xuất cho L02-6-11). |
| $v_\pi$, $q_\pi$ không tính qua phương trình Bellman | Đạt. L02-6-04 dùng phép dịch tổng trọng số cộng với $q_{\pi_1}(\mathrm N,\mathrm{ch})=v_{\pi_1}(\mathrm N)$ đã học; L02-6-08 cộng theo quỹ đạo; L02-6-10 dùng $v-\Phi$. |

---

## Nhận xét theo trang

**Điểm mạnh**
- Hình khử nhau ở L02-6-08 là trang mạnh nhất của mạch. Hai quỹ đạo cùng xuất phát từ Mát, các ô gạch chéo cho thấy số khử nhau, và cả hai dừng ở cùng vạch $-\Phi(\mathrm M)$. Sinh viên tự kể lại được chứng minh của L02-6-09 từ hình này.
- Đồ thị hai đường ở L02-6-04 biến "thứ tự có thể đổi" thành một điểm cắt đọc được ($c=12{,}5$). Mọi số đều kiểm lại khớp: $2{,}5-2c=-10-c\Leftrightarrow c=12{,}5$.
- Ví dụ chung được dùng lại nhất quán: $\pi_1$, luôn chậm, quỹ đạo mẫu M, N, M, N, Q của mạch 2. Mọi số đều kiểm đúng: $F$ trên từng cạnh, các tổng tích lũy $-\tfrac12,-\tfrac34,\dots$, bảng ở L02-6-10.
- Mạch đóng lại tốt. Câu "Định hình CoastRunners: vòng ăn điểm vẫn có giá trị lớn nhất" cùng bài mê cung dẫn tới bài học "thưởng gốc sai thì sửa đặc tả".

**Vấn đề và đề xuất** (mọi đề xuất đều không thêm trang)

1. **L02-6-02 — Ý đồ của mạch, Trực quan hóa.**
   - *Vấn đề:* "thưa" và "dày" là trung tâm của mạch nhưng chỉ được nói bằng chữ. Câu "Sửa cho học nhanh: giữ thứ tự các chính sách" quá gọn: sinh viên khó thấy đây là *hai yêu cầu* mà cả mạch sẽ kiểm (dày hơn, và chính sách hơn vẫn hơn).
   - *Đề xuất:* thay bảng bằng một hình hai dải thời gian của một ván cờ khoảng 40 nước.
     - Dải trên, "thưởng thắng ván": toàn ô 0, chỉ ô cuối +1 (tô màu phần thưởng), nhãn "thưa".
     - Dải dưới, "thưởng ăn quân": vài ô +1 rải rác, ô cuối ghi "thua", nhãn "dày, lệch".
   - Viết lại dòng cuối thành "Lưu ý: thêm thưởng để học nhanh, chính sách hơn vẫn phải hơn, như $3{,}5>2$". Bỏ dòng "Tác tử học điều được thưởng." (tiêu đề đã nói ý này) để trang về trần 30 của trang có hình.

2. **L02-6-03 — Mạch dẫn dắt (lệch trình tự: vấn đề không khớp cách chữa), Ý đồ.**
   - *Vấn đề:* câu mở "Thưởng thưa: cộng hằng số mỗi bước" gợi ý rằng hằng số chữa được thưởng thưa, điều không đúng. Ngoài ra "Không trạng thái kết thúc" mâu thuẫn với xe đua, vốn có Q.
   - *Đề xuất:*
     - Đổi câu mở thành "Chi phí thời gian: cộng cùng $b$ mỗi bước." Đây là động cơ thật, và cũng là cách sửa (c) của bài mê cung.
     - Đổi câu điều kiện thành "$\pi_1$, luôn chậm không vào Q: mọi giá trị dịch cùng lượng, thứ tự giữ."

3. **L02-6-04 — Liên kết ví dụ–toán.**
   - *Vấn đề:* trang không ghi $c$ ứng với $b$ thế nào. Hệ quả hành vi (xe cố ý lao vào Quá nhiệt) chỉ ngầm hiểu qua nhãn "nhanh lớn hơn".
   - *Đề xuất:* sửa dòng "Mỗi chuyển … thêm $-c$" thành "… thêm $b=-c$". Đổi nhãn phải điểm cắt thành "c > 12,5: lao vào Q để thôi trả phí" (cùng số nhãn).

4. **L02-6-05 — Trực quan hóa, Liên kết ví dụ–toán.**
   - *Vấn đề:* "dừng sớm, cộng ít lần" là so sánh chính của trang nhưng viết bằng chữ. "Ý nghĩa:" tính (1) cho hành động đầu, trong khi mệnh đề phát biểu cho $v'$.
   - *Đề xuất:* thay câu "Ý nghĩa" bằng một hình hai hàng cột trọng số, cùng kiểu cột xanh với L02-4-05.
     - Hàng "chậm ở Nóng": cột 1, ½, ¼, …, nhãn "tổng 2".
     - Hàng "nhanh ở Nóng": cột 1, rồi ô xám Q thưởng 0, nhãn "tổng 1".
     - Bên phải ghi "$b=-c$: lệch $c$, đổi khi $c>12{,}5$".
   - Thêm một dòng dưới mệnh đề: "$q'$ cũng vậy, hành động đầu ấn định; $T=\infty$: (1) $=\frac1{1-\gamma}$." Dòng này nối lại với L02-6-03.
   - Bỏ dòng mở "Dừng sớm, cộng ít lần" vì hình đã nói, để giữ trần 30 của trang có hình.

5. **L02-6-06 — Mạch dẫn dắt (thiếu lý do chuyển từ hằng số sang mục tiêu phụ), Ý đồ (ví dụ thật thiếu nguồn).**
   - *Đề xuất:*
     - Đổi câu mở thành "Hằng số không chỉ hướng; thưởng theo trạng thái thì chỉ, nhưng có thể lệch."
     - Ghi trong hình "tác tử lái xe đạp tới cờ" kèm nguồn (Randløv, Alstrøm, 1998), và thêm tài liệu này vào L02-7-06.
     - Hình hiện tại đọc tốt, giữ nguyên.

6. **L02-6-07 — Cân bằng trực giác–chứng minh, Trực quan hóa, Mạch dẫn dắt (định nghĩa đứng trước trực giác).**
   - *Vấn đề:* trang khẳng định "Dạng hiệu không tạo vòng thưởng dương" nhưng không cho thấy vì sao. Nghĩa của $\Phi$ cũng mơ hồ ("điểm").
   - *Đề xuất:* thay dòng "Trực quan." bằng một hình vẽ lại vòng xe đạp của L02-6-06, lần này tô nền theo $\Phi$ tăng dần về phía cờ.
     - Nửa vòng tiến gần ghi "+", nửa vòng ra xa ghi "−", giữa vòng ghi "mỗi vòng: không lãi".
     - Đường thẳng tới cờ ghi "+ mỗi bước".
     - Chú thích: "Trực quan. Lên cộng, xuống trừ: vòng kín không lãi."
   - Hình này cho thấy *cả hai* yêu cầu đã nêu ở L02-6-02: thưởng dày (có tín hiệu mỗi bước) và không lãi khi đi vòng.
   - Trong định nghĩa, đổi "điểm của trạng thái" thành "độ tốt ước đoán của trạng thái".

7. **L02-6-08 — Liên kết ví dụ–toán.**
   - *Vấn đề:* trang không nói vì sao chọn Mát 1, Nóng 0.
   - *Đề xuất:* sửa thành "$\Phi$: Mát 1 (an toàn), Nóng, Quá nhiệt 0", và ghi nhãn "quỹ đạo mẫu" cho hàng thứ hai.
   - Trang đã ở khoảng trần 30, nên bỏ dòng "Tổng chiết khấu tiến về $-\Phi(\mathrm M)=-1$": hình đã có "$-\Phi(\mathrm M)$" và "cùng từ Mát: cùng −1".

8. **L02-6-10 — Trực quan hóa, Từ lý thuyết đến ứng dụng.**
   - *Vấn đề:* bảng cho thấy hai giá trị mới nhưng không cho thấy *vì sao* thứ tự giữ. Trang cũng không nói mệnh đề có ích ở đâu.
   - *Đề xuất:* thêm cột "chênh" ghi "1,5 → 1,5" (ở Mát) và "0,5 → 0,5" (ở Nóng): thứ tự giữ vì chênh lệch giữ.
   - Thay câu mở bằng "$\pi_1$ ngẫu nhiên: trừ $\Phi$, không cần cộng $F$ theo từng quỹ đạo."
   - Câu CoastRunners thêm lý do: "thứ tự giữ, nên vòng ăn điểm vẫn tốt nhất."

9. **L02-6-11 — Liên kết ví dụ–toán, Mạch dẫn dắt.**
   - *Vấn đề:* câu hỏi chính là phiên bản xe đua của thưởng mục tiêu phụ, nhưng lời giải không đặt nó cạnh dạng thế năng vừa học.
   - *Đề xuất:* nối lời giải thêm "Dạng thế năng, $\Phi(\mathrm M)=1$: về $+\tfrac12$, đi $-1$, vòng không lãi." Các số này khớp với nhãn cạnh ở L02-6-08.
   - Sửa lượt bấm 2 thành "Định hình giữ thứ tự, nên thưởng gốc sai thì sửa đặc tả."

10. **L02-6-13 — Từ lý thuyết đến ứng dụng.**
    - *Vấn đề:* lời giải (c) không gắn với kết quả nào của mạch.
    - *Đề xuất:* thêm vào (c) "như cộng hằng số khi lượt dừng: đường ngắn trừ ít lần". Như vậy bài tổng hợp dùng lại mệnh đề L02-6-05, lần này cố ý đổi thứ tự.

11. **L02-6-03, L02-6-05 — Mạch dẫn dắt (nhỏ).**
    - Hai tiêu đề không song song. Đề xuất đổi L02-6-05 thành "Cộng hằng số khi lượt kết thúc được", cho cặp với "… khi lượt không kết thúc".

**Thứ tự ưu tiên sửa:** 6 và 2 trước (chúng lấp hai chỗ "không rút ra được"), rồi 4, 7, 5, 9; các mục còn lại là tinh chỉnh.

---

## Câu hỏi cho tác giả

1. **Bằng chứng "học nhanh".** Muốn cho thấy định hình làm học nhanh hơn *trên xe đua* (một đường cong học) thì cần một thuật toán học chưa được dạy, hoặc một ví dụ thứ hai được tính tay đầy đủ, mà luật TB25 không cho. Điểm này không tính vào điểm số. Trong luật, tác giả có thể chọn một trong hai cách:
   - thêm một dòng kết quả có nguồn (ví dụ "Randløv, Alstrøm 1998: có định hình, xe đạp tới đích sau ít lượt hơn");
   - hoặc chấp nhận để lời khẳng định ở mức trực giác, như đề xuất 6.
2. **Ví dụ xe đạp ở L02-6-06.** Vòng thưởng dương có thể dựng ngay trên xe đua: thưởng khi đi từ Nóng về Mát, đúng như câu hỏi ở L02-6-11. Như vậy xe đạp có lẽ không thuộc diện "ví dụ phụ cho khái niệm mà ví dụ chung không thể hiện được". Tác giả muốn giữ xe đạp như một trường hợp thật có nguồn, hay chuyển vòng Mát–Nóng–Mát lên L02-6-06 và đổi câu hỏi ở L02-6-11?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: CoastRunners và "thưa, học chậm" cho thấy vì sao cần mạch này, nhưng lý do cộng hằng số (L02-6-03) và lợi ích học nhanh của định hình (L02-6-07 → L02-6-10) phải dựa vào kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được các bước và lý do giữ thứ tự của từng cách thêm thưởng, nhưng "vì sao dạng hiệu không tạo vòng" chỉ là lời khẳng định ở L02-6-07, và cách chọn $\Phi$ không rút ra được. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: phần lớn các trang đẩy câu hỏi thêm một bước, nhưng có hai chỗ chuyển thiếu lý do (động cơ cộng hằng số ở L02-6-03; chuyển L02-6-05 → L02-6-06) và L02-6-07 đặt định nghĩa trước trực giác. |
| Trực quan hóa | 8 | Mốc 8: hình ở L02-6-04 và L02-6-08 mang ý chính, nhưng các so sánh "dừng sớm cộng ít lần" (L02-6-05), "thưa/dày" (L02-6-02) và "vòng kín không lãi" (L02-6-07) còn viết bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức có dòng thay số đúng từ xe đua, nhưng còn hai chỗ phải đoán: $b=-c$ (L02-6-04, L02-6-05) và nghĩa của giá trị $\Phi$ (L02-6-08). |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: cả hai mệnh đề đều có ví dụ số và dòng chứng minh, riêng lời khẳng định "dạng hiệu không tạo vòng thưởng dương" thiếu minh họa ngay tại L02-6-07. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: mệnh đề giữ thứ tự sinh ra quy tắc thiết kế "định hình được, thưởng gốc sai thì sửa đặc tả", nhưng việc chọn $\Phi$ và lời giải (c) của bài mê cung chưa gắn với tính chất nào đã nêu. |
