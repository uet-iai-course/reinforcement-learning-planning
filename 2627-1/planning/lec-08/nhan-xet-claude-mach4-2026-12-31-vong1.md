# Nhận xét của Claude CLI (thay Codex): mạch 4 "Bộ tối ưu thích nghi", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `18e5493` cộng thay đổi chưa commit; 8 trang (L08-4-00, L08-4-01, L08-4-02, L08-4-03, L08-4-04, L08-4-05, L08-4-06, L08-4-07).
- Điểm: Ý đồ của mạch 6,5; Hiểu trực quan thuật toán 7,0; Mạch dẫn dắt 7,0; Trực quan hóa 7,5; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 7,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Bộ tối ưu thích nghi" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-08-deep-q-learning.html#/4

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, theo các yêu cầu dưới đây.

Mạch mở đầu nêu:
- giới hạn mà Bài 07 để lại: hàm tuyến tính trên đặc trưng do người thiết kế chọn trước không đủ khi quan sát lớn (ảnh, nhiều biến); với hàm phi tuyến, bộ ba bất ổn (xấp xỉ hàm, bootstrap, dữ liệu khác chính sách) vẫn còn;
- bài toán: điều khiển từ quan sát lớn, học giá trị hành động bằng một mạng nơ-ron $Q_\theta(o,a)$;
- ví dụ chung là xe đua (Mát, Nóng, Quá nhiệt; chậm, nhanh), $\gamma=\tfrac12$, $\alpha=\tfrac14$, quan sát là mức nóng, chạy tay bằng mạng không tầng ẩn (trùng Q-learning bán gradient tuyến tính của Bài 07);
- ứng dụng thực tế có nguồn (Atari, Mnih và cộng sự 2015).

Phần lõi:
- **Cách làm thô:** Q-learning trực tuyến với mạng đi vòng rút gọn, rồi hai tính chất được đo bằng số trên ví dụ: các mẫu liền nhau tương quan, và mục tiêu di động khi cùng một tham số vừa dự đoán vừa tạo mục tiêu.
- **Thuật toán chính:** DQN (bộ nhớ phát lại, lô rút đều, mạng mục tiêu đồng bộ mỗi $C$ bước) đi vòng đầy đủ các bước 5–8: ý tưởng với một cập nhật tính tay → listing → chạy tay hiện dần → cài đặt → đánh giá. Phần đánh giá gồm phép thử loại bỏ thành phần, và giới hạn: mạng mục tiêu không cứu phản ví dụ hai trạng thái.
- **Hai cải tiến** đi vòng rút gọn: bộ tối ưu thích nghi (RMSProp, Adam) và tiền xử lý quan sát ảnh (chồng khung). Mỗi cải tiến nêu giới hạn bằng một con số → ý tưởng → chỗ thay đổi → chạy tay trên cùng dữ liệu → kết quả.

Mỗi mạch nội dung có một "Câu hỏi:". Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Yêu cầu chung của tác giả:
- bìa không có câu luận điểm;
- dòng khóa của trang tiêu đề mạch nêu kiến thức thu được sau mạch;
- mỗi khái niệm mới đi theo khung: định nghĩa → ví dụ → phi ví dụ (vi phạm đúng một thuộc tính của định nghĩa) → tính chất → liên hệ thực tế;
- nói rõ quan hệ tổng quát–riêng, dùng chữ "trường hợp riêng": Q-learning bán gradient tuyến tính là trường hợp riêng của mạng Q không tầng ẩn; DQN với bộ nhớ dung lượng 1, lô một mẫu, $C=1$ trở về Q-learning trực tuyến;
- mọi câu trên mặt trang đủ nghĩa và có bối cảnh, không có cụm cụt;
- không có mã nội bộ hay huy hiệu số;
- mọi tên được giải thích ở lần dùng đầu.

Ranh giới:
- Với Bài 06–07: chỉ nhắc lại Q-learning, bán gradient, đặc trưng cặp, bộ ba bất ổn; không định nghĩa lại.
- Với Bài 09: DQN kép, dueling, phát lại ưu tiên thuộc Bài 09; Bài 08 chỉ nêu chệch dương của phép cực đại như một giới hạn mở.
- Giả thiết phải đúng như ghi chú: DQN không có bảo đảm hội tụ tổng quát; bộ nhớ phát lại không tạo dữ liệu độc lập cùng phân phối; mạng mục tiêu chỉ giữ mục tiêu cố định trong một chu kỳ; số liệu Atari là điểm kiểm định cao nhất theo đúng điều kiện của Mnih và cộng sự (2015).

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 8 trang của phần này, đúng thứ tự trình chiếu (L08-4-00, L08-4-01, L08-4-02, L08-4-03, L08-4-04, L08-4-05, L08-4-06, L08-4-07), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
Tệp `cac-mach-khac.md` chứa chữ trên mặt trang của các mạch khác trong bài, đúng thứ tự. Sinh viên đã học các mạch trước trước khi đến phần này; dùng tệp này để biết những gì đã được dạy (ký hiệu, ví dụ, số liệu, thuật toán) và vai trò của phần này trong cả bài. Chỉ nhận xét và chấm điểm phần này.

**Luật cố định của học phần (không đề xuất trái các luật này; điểm trừ chỉ sửa được bằng cách trái luật thì không tính, ghi riêng thành câu hỏi cho tác giả)**

Học phần Học tăng cường (rl-plan) có các luật cố định sau (tác giả đã duyệt; `rl-plan/NGUYEN-TAC-HOC-PHAN.md`). Không đề xuất trái các luật này. Một điểm trừ chỉ sửa được bằng cách trái một luật dưới đây thì không tính vào điểm, chỉ ghi ở mục riêng "Câu hỏi cho tác giả".

Trần và mật độ
- Phần giảng tối đa 72 trang cho 120 phút; mạch "Phụ lục" (chứng minh dài) sau trang "Tài liệu tham khảo" không tính; tối đa 8 mạch kể cả mở đầu và "Tổng kết". Không đề xuất thêm trang khi deck đã ở trần; đề xuất thêm thì kèm trang được gộp hay bỏ.
- Số âm tiết mỗi trang (chữ ngoài KaTeX, mỗi công thức nội dòng tính 1, nhãn hình dài hơn 5 âm tiết tính đủ; tiêu đề, công thức hiển thị, ghi chú diễn giả không tính): trang nội dung nhắm 30, trần 40; trang có hình nhắm 20–30, trần 40 (NT-RL-20, tác giả nới trần 2026-12-27); trang "Tính đúng: …", "Hội tụ: …", "Ý tưởng chứng minh: …" trần 50; trang "Mục tiêu", "Nội dung", "So sánh …", "Bảng tổng kết", "Tổng kết …", "Tài liệu tham khảo" và trang "Bài tập: …" không có lời giải trên mặt trang trần 80 (NT-RL-20, theo `deck_lint.py`); trung vị deck ≤ 35; số trong ô bảng không tính. Chữ trong khối mã giả `<pre>` không tính, giới hạn theo dòng: mỗi thủ tục ≤ 20 dòng, một trang ≤ 2 cột, mỗi cột ≤ 14 dòng.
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
  - Trang có tiêu đề "So sánh …", "Tổng kết: …", "Bảng …" vẫn được trần 80 khi có hình (NT-RL-20); nhãn hình dài hơn 5 âm tiết vẫn tính vào số đếm.
  - Mặt trang được nêu một giới hạn cụ thể của công cụ vừa học (vd. "chính sách tổng quát: chưa tính tay được"). Không được nêu tên hay số hiệu bài sau.
  - Ví dụ phản chứng dựng trên chính ví dụ chung (vd. cửa sổ quan sát trên đèn báo) là một lần dùng lại ví dụ chung (TB25).

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý: Bài 08, mạch 4 "Bộ tối ưu thích nghi" (L08-4-00 → L08-4-07)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

DQN cập nhật mọi tham số bằng một bước học α chung. Trên lô {τ₁, τ₃} ở Nóng, gradient là g = (−1; 10): hai tọa độ lệch nhau mười lần, nên bước SGD gần như chỉ đi theo trục θ_nh (L08-4-01). Mạch đưa ra RMSProp, chia bước của từng tọa độ cho độ lớn gradient của tọa độ đó, rồi Adam, thêm m và phần hiệu chỉnh độ chệch. Sau đó mạch chạy tay ba bộ tối ưu trên cùng một lô và chỉ ra rằng bộ tối ưu không sửa được bộ ba bất ổn (L08-4-05).

**Không rút ra được từ trang chiếu (L08-4-01):** vì sao bước lệch mười lần là xấu. Trang chỉ viết "tăng α cho tọa độ chậm thì tọa độ nhanh cũng đi xa gấp mười", không nói điều đó hại gì. Khi tự tính, mình còn thấy ngược lại. Ngay dòng đầu trang có δ = (1; −10), nên g chỉ chép lại việc sai số ở Nóng–nhanh lớn gấp mười. Với mục tiêu giữ cố định, L_B = ¼[(1 − 2θ_ch)² + (−10 − 2θ_nh)²] có cực tiểu tại (½; −5). Bước SGD (¼; −5/2) chỉ thẳng vào điểm đó và đi đúng nửa đường:
- Q(N, chậm) đi từ 0 lên ½, mục tiêu là 1;
- Q(N, nhanh) đi từ 0 xuống −5, mục tiêu là −10.

Vậy trên ví dụ này, mình không thấy SGD sai ở đâu.

### 2. Từng phương pháp

**SGD (L08-4-01)**
- Ý tưởng: nhân gradient của lô với một α chung.
- Cách chạy: tính sai số TD từng mẫu, lấy trung bình "sai số × hướng tăng dự đoán" để được g, rồi đi ngược g một khoảng α.
- Liên hệ: đây chính là BƯỚC-GRADIENT ở mạch 2 và 3, nhưng trang không nói ra; mình phải tự nối.

**RMSProp (L08-4-02)**
- Ý tưởng: chia bước của mỗi tọa độ cho độ lớn gradient thường gặp ở tọa độ đó.
- Cách chạy: mỗi tọa độ giữ một trung bình trượt của bình phương gradient. Mỗi bước, trung bình này giữ lại một phần giá trị cũ (theo ρ) và thêm phần mới. Bước của tọa độ là α nhân gradient, chia cho căn của trung bình trượt.
- Vì sao giải được vấn đề: sau khi chia, hai tọa độ đi bằng nhau: (½; −½).
- Khác SGD: bước riêng cho từng tọa độ, không tỉ lệ với độ lớn gradient.

**Không rút ra được từ trang chiếu (L08-4-02):**
- ε_opt là gì (trang chỉ ghi "ε_opt ≈ 0").
- Vì sao "bước bằng nhau" thì tốt hơn. Sau bước RMSProp, Q(N, nhanh) chỉ còn −1 trong khi mục tiêu là −10.

**Adam (L08-4-03, L08-4-04)**
- Ý tưởng: RMSProp thêm trung bình trượt m của gradient, rồi hiệu chỉnh độ chệch vì m và ν bắt đầu từ 0.
- Cách chạy:
  1. Cập nhật m (trung bình trượt của g).
  2. Cập nhật ν (trung bình trượt của g²).
  3. Chia m cho 1 − β₁ᵏ và ν cho 1 − β₂ᵏ để bỏ phần lệch về 0.
  4. Bước bằng α nhân m̂ chia √ν̂.
- Khác RMSProp: có m và có hiệu chỉnh. Ở bước đầu, bước của Adam bằng nửa bước của RMSProp.

**Không rút ra được từ trang chiếu (L08-4-03):**
- m dùng để làm gì. Trang chỉ ghi "Adam thêm m", và ở k = 1 thì m̂ = g nên phần chạy tay không cho thấy tác dụng của m.
- Adam sửa giới hạn nào của RMSProp. Con số "bước gấp đôi" chỉ xuất hiện sau, ở L08-4-04, và trang không nói nó đến từ 1/√(1 − ρ) = 2.

**Không rút ra được từ trang chiếu (L08-4-04):**
- Bước nào tốt hơn. Trang chỉ nói các bước "khác nhau cả hướng lẫn độ dài".
- Vì sao bảng không cần giá trị β₁, β₂.

**Lập luận "bộ tối ưu không đổi bài toán" (L08-4-05)**
- Trên mảnh hai trạng thái, khi w > 0 thì mục tiêu luôn lớn hơn dự đoán, nên gradient luôn âm. Trung bình trượt m của gradient cũng âm, nên cả ba bộ tối ưu đều đẩy w lên.

**Không rút ra được từ trang chiếu (L08-4-05):**
- Vì sao hệ số là ¾. Ví dụ chung có γ = ½; trang không ghi γ = ¾.
- "Tăng" có nghĩa là phân kỳ hay không. Trang không nói w tăng không chặn.

### 3. Từng công thức chính

**g (L08-4-01).** Với mỗi mẫu, lấy sai số δᵢ (mục tiêu trừ dự đoán) nhân với hướng làm dự đoán của mẫu đó tăng (∇qᵢ). Lấy trung bình qua lô rồi đổi dấu để được hướng làm mất mát tăng. Số δ = (1; −10) không có dòng tính, nhưng suy được từ θ = θ⁻ = 0: y₁ = 1 + ½·0, còn y₃ = −10 vì Quá nhiệt là trạng thái kết thúc.

**RMSProp (L08-4-02).**
- ν_j: trung bình trượt của g_j², đo độ lớn thường gặp của gradient ở tọa độ j; ρ là phần giữ lại từ giá trị cũ.
- √ν_j ở mẫu số: đưa bước về thang "khoảng α" cho mọi tọa độ.
- ε_opt: **không rút ra được từ trang chiếu**.
- Dòng thay số đủ, từ ν = (¼; 25) đến bước (½; −½).

**adam_step (L08-4-03).**
- Dòng 1, 2: hai trung bình trượt (có chú thích trên trang).
- Dòng 3: chia cho 1 − βᵏ vì m, ν bắt đầu từ 0 (có chú thích).
- Dòng 4: bước.
- Dòng thay số ở L08-4-04 có m̂ = g và √ν̂ = (1; 10). Dòng ν̂ = ν/(1 − β₂) = g² thì phải tự tính.

**Chuỗi suy ra ở L08-4-05.**
- δ = ¾·2w − w: mục tiêu (tính bằng chính w, vì C = 1) trừ dự đoán.
- g = −δ: gradient theo w.
- m_k < 0: trung bình của các số âm, bắt đầu từ 0.
- Kết luận: bước dương.

Chú thích "y, C = 1" dựa vào chuyện "C = 1 là không có mạng mục tiêu" ở L08-3-04. Sinh viên phải nhớ lại điều này, trang không nhắc.

---

## Kiểm trình tự NT-RL-14 (mười bước) cho Bài 08

| Bước | Vị trí trong bài | Nhận xét |
|---|---|---|
| 1. Bài toán | L08-1-06 | đúng chỗ |
| 2. Ví dụ | L08-1-07, L08-1-08 | đúng chỗ |
| 3. Ứng dụng có nguồn | L08-1-09 | đúng chỗ |
| 4. Tính chất của bài toán | mạch 2 (L08-2-11…2-13) | đúng chỗ |
| 5. Ý tưởng kèm một cập nhật tính tay | L08-3-08 | đúng chỗ |
| 6. "Thuật toán." với listing | L08-3-09, 3-10 | đúng chỗ |
| 7. Chạy tay hiện dần | L08-3-11 | đúng chỗ |
| 8. Cài đặt | L08-3-13 | đúng chỗ |
| 9. Đánh giá | L08-3-12, 3-14…3-19 | đúng chỗ |
| 10. Cải tiến, rồi bài tập | **mạch 4**, mạch 5 | xem bảng dưới |

Vòng rút gọn của mạch 4:

| Bước của vòng rút gọn | Trang | Tình trạng |
|---|---|---|
| Giới hạn bằng một con số | L08-4-01 | Có con số, nhưng con số không chứng minh giới hạn (xem G1) |
| Ý tưởng và chạy tay một bước (RMSProp) | L08-4-02 | Có |
| Giới hạn và ý tưởng cho Adam | — | **Thiếu trước listing.** Ý tưởng hiệu chỉnh nằm *sau* listing (L08-4-03); con số "bước gấp đôi" mãi đến L08-4-04 mới có |
| Chỗ thay đổi được tô | L08-4-03 | Có (dòng 2–3) |
| Chạy tay trên cùng dữ liệu | L08-4-04 | Có, hiện dần |
| Kết quả, đánh giá một dòng | L08-4-05 | Có giới hạn; **thiếu dòng lợi ích và chi phí** (thêm hai vectơ m, ν cùng cỡ θ) |
| Câu hỏi | L08-4-06 | Có, nhưng trùng bài tập (d) |
| Bài tập | L08-4-07 | Có. Trang dẫn "Bài tập 08.5 của ghi chú", trong khi luật nói "một bài của tệp bài tập" (L08-6-05 ghi 08.9) |

Các chỗ lệch trên được tính vào tiêu chí "Mạch dẫn dắt".

**Đối chiếu yêu cầu của tác giả**
- **Khung khái niệm (định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế):** RMSProp và Adam có định nghĩa (công thức, listing) và ví dụ.
  - Không có phi ví dụ. Có thể dùng: lịch giảm bước α_k = α/√k đổi bước theo thời gian nhưng chung cho mọi tọa độ, nên vi phạm đúng thuộc tính "riêng từng tọa độ".
  - Tính chất "bất biến khi nhân g với hằng dương" chỉ nằm trong lời giải câu hỏi (L08-4-06).
  - Không có liên hệ thực tế: Mnih và cộng sự (2015) huấn luyện DQN bằng RMSProp.
- **"Trường hợp riêng":** câu "RMSProp là trường hợp riêng của Adam" ở L08-4-00 thiếu điều kiện. Ở L08-4-03 điều kiện là "β₁ = 0, bỏ hiệu chỉnh", tức phải bỏ một dòng của thuật toán chứ không chỉ chọn tham số. Bảng L08-4-04 lại cho hai bước khác nhau.
- **Tên ở lần dùng đầu:** RMSProp không có tên đầy đủ trong ngoặc; ε_opt, "Notebook" (L08-4-06) và `adam_step` (tên tiếng Anh viết thường, trong khi các hàm con khác viết hoa tiếng Việt) chưa được giải thích.
- **Ranh giới và giả thiết:** không lấn sang Bài 09. Câu "bộ ba bất ổn còn nguyên" đúng với ghi chú.

---

## Góp ý theo trang

**G1. L08-4-01: giới hạn bị chính ví dụ bác bỏ (lỗi nặng nhất).** Lô {τ₁, τ₃} chỉ có mẫu ở Nóng (o = 2), nên hai tọa độ có cùng độ cong (Hessian của L_B là diag(2; 2)). Gradient vì vậy chỉ thẳng vào cực tiểu (½; −5), và SGD đi đúng nửa đường. Mức "lệch mười lần" chỉ là δ = (1; −10) chép sang. Sinh viên sẽ hiểu sai rằng "bước lớn ở tọa độ có sai số lớn là xấu".

Sửa trong khuôn khổ luật, không thêm trang:
- **Đổi giới hạn thành "độ dài bước SGD tỉ lệ với thang của gradient".** Con số trên cùng lô: nếu bỏ hệ số ½ của L_B thì g = (−2; 20) và bước SGD thành (½; −5), gấp đôi; bước Adam vẫn là (¼; −¼).
- **Thêm một dòng liên hệ thực tế:** mỗi trò Atari có thang điểm và đầu vào khác nhau, nên α hợp với trò này chưa chắc hợp với trò khác. Mnih và cộng sự dùng một bộ siêu tham số cho 49 trò (đã có ở L08-1-09) và huấn luyện bằng RMSProp.
- **Sửa hình:** vẽ thêm điểm cực tiểu (½; −5) và vài đường mức tròn của L_B. Mũi tên SGD dừng ở giữa đoạn từ gốc tới điểm cực tiểu. Ghi chú: "mục tiêu giữ cố định trong lô".
- Thay câu "Tăng α cho tọa độ chậm…". Chữ "tọa độ chậm" vừa có nghĩa "θ_ch" vừa có nghĩa "tọa độ đi chậm", dễ đọc nhầm.
- Sửa dòng khóa thứ nhất ở L08-4-00 theo cùng ý. Cụm "một bước học chung" ở L08-1-04 và L08-6-01 cũng nên sửa theo (ngoài phạm vi chấm).

**G2. L08-4-02: thiếu chú thích ε_opt và thiếu con số mở ra Adam.**
- Thêm vào chú thích: "ε_opt: số nhỏ tránh chia cho 0, khác ε của ε-tham lam".
- Thay "Trực quan." bằng một hình nhỏ hai cặp cột cho θ_ch và θ_nh: |g| = 1 và 10, |bước| = ½ và ½.
- Thêm một dòng: "Bước đầu: ν = (1 − ρ)g², nên bước dài 1/√(1 − ρ) = 2 lần α". Đây là giới hạn bằng con số để vào Adam.
- Với số âm tiết hiện tại (khoảng 25), trang vẫn dưới trần 40.

**G3. L08-4-03: ý tưởng của Adam đặt sau listing; vai trò của m không có.**
- Thay "Adam (adaptive moment estimation) thêm m." bằng: "Adam (adaptive moment estimation) thêm trung bình trượt m của g, làm mượt hướng qua các lô, và chia m, ν cho 1 − βᵏ để bỏ phần lệch về 0 của RMSProp."
- Đổi tên `adam_step` thành BƯỚC-ADAM cho cùng quy ước với các hàm con khác.
- Đổi gạch đầu dòng cuối thành: "Bỏ dòng 3 và đặt β₁ = 0, β₂ = ρ thì BƯỚC-ADAM là RMSProp: RMSProp là trường hợp riêng của Adam không hiệu chỉnh."
- Tùy chọn: dùng một ký hiệu (v hoặc ν) thống nhất giữa listing và công thức.

**G4. L08-4-04: nhãn hình sai nghĩa; thiếu kết quả để so sánh.**
- Nhãn "cùng độ dài" đứng ngay dưới "RMSProp (1/2; −1/2)" đọc như thể RMSProp và Adam dài bằng nhau, trái với "bước gấp đôi". Đổi thành "hai tọa độ bằng nhau", và thêm nhãn "Adam = nửa RMSProp".
- Thêm cột "Q ở Nóng sau bước (mục tiêu 1; −10)": SGD (½; −5), RMSProp (1; −1), Adam (½; −½). Cột này cho thấy cái giá của bước thích nghi: bước không còn tỉ lệ với sai số.
- Thêm một dòng: "Ở k = 1, m̂ = g và ν̂ = g² với mọi β₁, β₂, nên bước đầu của Adam bằng α nhân dấu của g." Dòng này trả lời câu "β bằng bao nhiêu" và chuẩn bị cho tính chất bất biến thang.

**G5. L08-4-05: thiếu nhắc lại γ; "tăng" yếu hơn "phân kỳ"; trang không có hình.**
- Mở trang bằng "Nhắc lại: mảnh hai trạng thái, γ = ¾".
- Thay phần chữ bằng một hình: hai nút s₁, s₂ như L08-3-18. Bên cạnh là đường w theo bước, từ w₀ = 1:
  - SGD (C = 1): 1; 1,125; 1,27; 1,42, nhân 9/8 mỗi bước, khớp κ₁ = 9/8 ở L08-3-19;
  - Adam (β₁ = 0,9, β₂ = 0,999): 1; 1,25; 1,5, thêm khoảng α mỗi bước.
- Đổi kết luận thành: "cả ba bộ tối ưu làm w tăng không chặn; Adam đổi tốc độ phân kỳ, không đổi chiều".
- Thêm một dòng chi phí: "thêm hai vectơ m, ν cùng cỡ θ".

**G6. L08-4-06 và L08-4-07: câu hỏi trùng bài tập; bài tập lặp số trên trang.**
- Câu hỏi đã trả lời luôn bài tập (d). Các câu (a), (b) cho lại đúng số của L08-4-01 và L08-4-04. Chỉ câu (c) là mới: bỏ hiệu chỉnh cho bước khoảng 3,16α, tức khoảng (0,79; −0,79).
- Nếu chuyển tính chất bất biến thang lên L08-4-01 (theo G1), đổi câu hỏi thành: "Sau bước Adam, Q(N, nhanh) bằng bao nhiêu?" (mục tiêu −10, đáp án −½).
- Đổi bài tập (d) thành: "Với ε_opt = 0,1, bước đầu của Adam có còn giữ nguyên khi g gấp đôi không?" Đáp án: (0,227; −0,248) so với (0,238; −0,249), tức không còn bất biến đúng.
- Gộp (a) với (b).
- Dẫn bài trong tệp bài tập (08.9) theo luật.

**G7. Mật độ.** L08-4-02 đưa vào cùng lúc ν, ρ, ε_opt và chỉ số j. L08-4-03 đưa vào m, β₁, β₂, m̂, ν̂ và hiệu chỉnh độ chệch. Cả hai trang vượt luật "≤ 1 phần tử mới". Theo G2 và G3, phần hiệu chỉnh đã có giới hạn đi trước, nên trên L08-4-03 chỉ còn m là phần tử thật sự mới.

**Bố cục đề xuất, vẫn 8 trang (deck đang ở trần 72):** tiêu đề → giới hạn thang (G1) → RMSProp kèm con số "gấp đôi" (G2) → "Thuật toán." BƯỚC-ADAM (G3) → chạy tay kèm cột Q (G4) → bộ tối ưu không đổi bài toán, có hình (G5) → câu hỏi → bài tập (G6).

---

## Câu hỏi cho tác giả

1. Muốn thấy tác dụng của m, cần chạy tay Adam hai bước, ví dụ bước thứ hai trên lô {τ₀, τ₁}. Việc này cần thêm một trang, mà deck đã ở trần 72. Tác giả có muốn đổi một trang ở mạch khác lấy trang này, hay chấp nhận nói bằng một dòng rằng "ở k = 1, chạy tay không thấy tác dụng của m"?
2. Lợi ích thật của bước theo tọa độ là khi độ cong hay thang gradient khác nhau giữa các tham số, ví dụ giữa các tầng của mạng. Mạng không tầng ẩn trên xe đua không có điều này: mỗi lô chỉ ở Nóng thì mọi tọa độ cùng độ cong. Luật chỉ cho một ví dụ chung với một cách tham số hóa, nên không đổi được thang của o. Tác giả có chấp nhận một dòng kết quả từ ví dụ khác (được phép theo TB25), kèm nguồn Kingma và Ba (2015) ở trang tài liệu tham khảo không?

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 6,5 | Mốc 6–7: việc của mạch nêu rõ, nhưng lý do "gradient lệch mười lần nên một α chung không hợp" bị chính lô {τ₁, τ₃} bác bỏ, vì SGD đi đúng nửa đường tới cực tiểu (L08-4-01). |
| Hiểu trực quan thuật toán | 7 | Mốc 7: kể được các bước của RMSProp và Adam, nhưng không nói được vì sao chúng tốt hơn SGD; vai trò của m không rút ra được từ trang (L08-4-03, L08-4-04). |
| Mạch dẫn dắt | 7 | Mốc 7: thứ tự vòng rút gọn đúng, nhưng Adam vào mà không có giới hạn đi trước, ý tưởng hiệu chỉnh nằm sau listing, thiếu dòng lợi ích và chi phí, và câu hỏi trùng bài tập (d). |
| Trực quan hóa | 7,5 | Mốc 7–8: hình mũi tên ở L08-4-01 và L08-4-04 mang ý so sánh, nhưng thiếu điểm cực tiểu, nhãn "cùng độ dài" sai nghĩa, và L08-4-02, L08-4-05 chỉ có chữ và công thức. |
| Liên kết ví dụ–toán | 7,5 | Mốc 7–8: có dòng thay số cho SGD, RMSProp và Adam, nhưng ε_opt và γ = ¾ (L08-4-05) chưa có nghĩa trên trang, và số của SGD không được đọc ra thành "nửa đường tới cực tiểu". |
| Cân bằng trực giác–chứng minh | 7,5 | Mốc 7–8: L08-4-05 có chuỗi suy ra theo dấu, nhưng tính chất bất biến thang và câu "RMSProp là trường hợp riêng của Adam" không có dòng lý do; "tăng" chưa được nối với "phân kỳ". |
| Từ lý thuyết đến thuật toán | 7 | Mốc 7: tính chất sinh ra bước theo tọa độ không đứng được trên ví dụ, và dòng m của BƯỚC-ADAM không gắn với tính chất nào đã nêu. |
