# Nhận xét của Codex: storyboard mạch 1 "Mở đầu", Bài 08 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-08/storyboard.md` tại `4813a34` cộng thay đổi chưa commit; 15 trang (L08-1-01, L08-1-10, L07-1-05, L07-1-07, L08-1-08, L08-1-06, L08-1-07, L08-2-01, L08-1-02, L08-3-17, L08-1-03, L08-1-04, L08-1-05, L08-3-15, L08-1-09).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,0; Mạch dẫn dắt 7,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 7,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 08: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mục "Mặt trang" và hình dự kiến, và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mục "Mặt trang" và hình dự kiến.
Chỗ nào mục "Mặt trang" và hình dự kiến không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Phần chung của storyboard (câu hỏi trung tâm, bảng mạch, danh sách trang) ở `storyboard-chung.md`. Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L07-1-05). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo rà soát storyboard Bài 08 — Mạch 1. Mở đầu

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng nội dung dự kiến xuất hiện trên mặt trang và hình minh họa. Với `L08-1-03`, tôi đọc sáu dòng được chỉ định tại mục 1.3 của `storyboard-chung.md`.*

### 1.1. Ý đồ của phần này

Ở bài trước, em đã biết cách học giá trị hành động. Với ảnh Atari, số quan sát có thể có quá lớn để lưu thành bảng, còn trên xe đua, cách biểu diễn bằng mức nóng khiến em không chọn được hành động tối ưu ở cả hai trạng thái.

Bài này chuyển sang dùng mạng nơ-ron để học giá trị của từng hành động và tìm cách làm cho quá trình học ổn định hơn.

Em còn chưa giải thích được hai điều sau.

- Vì sao cách chọn đặc trưng của Bài 07 cũng gặp khó khăn trên Atari, dù đã bỏ bảng — **không rút ra được từ trang chiếu** `L08-1-05`.
- Vì sao thay hàm tuyến tính bằng mạng nơ-ron vẫn để lại nguy cơ bất ổn — **không rút ra được từ trang chiếu** `L08-1-02`, `L08-1-10`.

### 1.2. Các phương pháp và thuật toán em nhận ra

#### Q-learning bán gradient của Bài 07 — `L08-1-02`, `L08-1-06`, `L08-1-07`

**Ý tưởng.** Sau mỗi lần hành động, em sửa tham số để giá trị dự đoán tiến gần giá trị mục tiêu.

Em hiểu cách làm như sau.

1. Thực hiện một hành động và nhận phần thưởng.
2. Xem hành động nào được dự đoán tốt nhất ở trạng thái kế.
3. Cộng phần thưởng vừa nhận với phần giá trị tương lai đã chiết khấu.
4. So sánh kết quả với dự đoán cho hành động vừa thực hiện.
5. Dùng sai số và hướng tăng dự đoán để điều chỉnh tham số.

Trên xe đua, em lấy mức nóng nhân với trọng số của từng hành động. Ở trạng thái Nóng, cả hai giá trị đều gấp đôi lúc Mát. Vì thế, hành động nào đang hơn thì vẫn hơn.

Em hiểu tại sao cách biểu diễn này không đạt được chính sách tối ưu. Tuy nhiên, em chưa tự tính lại được hai trọng số cuối lượt vì thiếu bước học và giá trị khởi tạo — **không rút ra được từ trang chiếu** `L08-1-06`.

#### Mạng Q — `L08-1-02`, `L08-1-05`, `L08-1-08`

**Ý tưởng.** Dùng chung một mạng để tính giá trị hành động cho nhiều quan sát.

Em đưa quan sát vào mạng, đọc giá trị của từng hành động rồi chọn hành động có giá trị cao nhất. Khi tham số thay đổi, dự đoán ở những quan sát khác cũng có thể thay đổi.

Cách này giúp em không phải dành một ô riêng cho từng quan sát như khi dùng bảng.

Nhưng em chưa biết mạng có thêm khả năng gì so với hàm tuyến tính cũng dùng chung trọng số ở Bài 07. Em cũng chưa biết mạng nào sẽ được dùng để tính tay — **không rút ra được từ trang chiếu** `L08-1-05`–`L08-1-08`.

#### Q-learning trực tuyến với mạng — `L08-1-03`, `L08-1-04`

**Ý tưởng.** Học mạng từ từng chuyển vừa thu được.

Em đoán rằng sau mỗi lần xe chạy, em sẽ dùng chuyển vừa xảy ra để sửa mạng theo quy tắc đã nhắc lại.

Hai nguồn bất ổn là gì, xuất hiện ở bước nào và khác với cách học trước ra sao — **không rút ra được từ trang chiếu** `L08-1-04`.

#### DQN — `L08-1-01`–`L08-1-04`, `L08-1-09`

**Ý tưởng.** DQN dùng mạng Q sâu, bộ nhớ phát lại và mạng mục tiêu.

Em biết DQN có thể dùng lại những mẫu cũ và rút một lô từ bộ nhớ. Trong ứng dụng Atari, mạng nhận điểm ảnh.

Bộ nhớ được cập nhật thế nào, mạng mục tiêu làm gì, hai cơ chế phối hợp theo thứ tự nào và vì sao chúng giúp việc học ổn định hơn — **không rút ra được từ trang chiếu** `L08-1-02`–`L08-1-04`.

Em cũng chưa phân biệt rõ mạng Q là hàm dùng để dự đoán, còn DQN là cách huấn luyện hàm đó.

#### Bộ tối ưu thích nghi và Adam — `L08-1-03`, `L08-1-04`

Em hiểu rằng thay vì dùng một bước học chung, có thể điều chỉnh bước theo từng tọa độ của tham số.

Adam tính bước bằng cách nào, vì sao các tọa độ cần bước khác nhau — **không rút ra được từ trang chiếu** `L08-1-03`, `L08-1-04`.

#### Chồng khung và cắt phần thưởng — `L08-1-03`–`L08-1-05`

Em hiểu rằng một khung ảnh không cho biết vận tốc, nên người ta giữ bốn khung để mạng nhận được thêm thông tin.

Cách cắt phần thưởng, lý do cần cắt và ảnh hưởng của nó đến bài toán — **không rút ra được từ trang chiếu** `L08-1-03`.

#### TD-Gammon — `L08-1-09`

Em biết hệ thống này nhận thế cờ và dùng mạng một tầng ẩn để học giá trị.

Nó chơi trò gì, học giá trị nào và có liên hệ gì với DQN ngoài việc cùng dùng mạng nơ-ron — **không rút ra được từ trang chiếu** `L08-1-09`.

### 1.3. Các công thức chính em đọc được

#### Quy tắc cập nhật bán gradient — `L08-1-02`

\[
w\leftarrow w+\alpha
[Y_t-\hat q(S_t,A_t,w)]
\nabla_w\hat q(S_t,A_t,w).
\]

- \(w\) là các tham số đang được sửa.
- \(\hat q(S_t,A_t,w)\) là giá trị đang dự đoán cho hành động vừa chọn.
- \(Y_t\) là giá trị mục tiêu.
- Hiệu giữa mục tiêu và dự đoán là sai số TD.
- Gradient cho biết hướng làm dự đoán tăng.
- \(\alpha\) điều chỉnh độ lớn của bước sửa.

Nếu sai số dương, em đi theo hướng tăng dự đoán. Nếu sai số âm, em đi theo hướng ngược lại.

Em chưa thấy trên trang vì sao khi lấy gradient chỉ xét phần dự đoán dù mục tiêu cũng chứa cùng tham số — **không rút ra được từ trang chiếu** `L08-1-02`.

#### Mục tiêu Q-learning — `L08-1-02`

\[
Y_t=R_{t+1}+\gamma\max_a\hat q(S_{t+1},a,w).
\]

Em lấy phần thưởng vừa nhận, cộng với giá trị dự đoán tốt nhất ở trạng thái kế sau khi chiết khấu. Kết quả được đưa vào phép tính sai số ở trên.

Hình xe đua cho biết Quá nhiệt có giá trị bằng không, nên khi xe quá nhiệt, phần tương lai không còn đóng góp.

Em chưa biết giá trị cụ thể của dự đoán ban đầu để thay số trên chuyển đầu tiên — **không rút ra được từ trang chiếu** `L08-1-06`.

#### Kích thước quan sát Atari — `L08-1-05`

\[
84\cdot84\cdot4=28\,224,
\qquad 2^{28\,224}\approx10^{8\,496}.
\]

Em hiểu phép nhân đầu tiên đếm số phần tử trong bốn khung ảnh. Kết quả của phép tính thứ hai cho thấy có quá nhiều quan sát để lập bảng.

Nhưng tại sao lại lấy cơ số hai, và con số này đang đếm ảnh thực tế hay ảnh giả định — **không rút ra được từ trang chiếu** `L08-1-05`.

#### Giá trị hành động của mạng — `L08-1-02`, `L08-1-05`, `L08-1-08`

\[
Q_\theta(o,a).
\]

Em hiểu \(o\) là quan sát, \(a\) là hành động và \(\theta\) là tham số dùng chung. Mỗi đầu ra cho biết giá trị của một hành động. Em so sánh các đầu ra để chọn hành động có giá trị cao nhất.

Cách chuyển từ \(w\) sang \(\theta\), từ trạng thái sang quan sát và từ hàm tuyến tính sang mạng — **không rút ra được từ trang chiếu** `L08-1-02`, `L08-1-06`.

#### Hàm tuyến tính và hiệu hai hành động — `L08-1-06`, `L08-1-07`

\[
\hat q(s,a,w)=o(s)w_a,
\qquad
\hat q(s,\mathrm{nh},w)-\hat q(s,\mathrm{ch},w)
=o(s)(w_{\mathrm{nh}}-w_{\mathrm{ch}}).
\]

Em lấy mức nóng của xe nhân với trọng số của từng hành động. Nếu hiệu dương thì chọn nhanh, nếu hiệu âm thì chọn chậm.

Vì mức nóng là 1 hoặc 2, phép nhân không đổi dấu. Do đó, em không thể làm cho nhanh thắng ở Mát và chậm thắng ở Nóng bằng cách tạo hai chênh lệch trái dấu.

Em đọc được từ bảng giá trị tối ưu rằng ở Mát, nhanh tốt hơn chậm, còn ở Nóng thì ngược lại.

Tuy nhiên, em chưa biết xử lý thế nào khi hai trọng số bằng nhau. Em cũng chưa biết bốn giá trị tối ưu trong bảng được tính từ đâu khi xác suất chuyển đều bị che — **không rút ra được từ trang chiếu** `L08-1-06`, `L08-1-07`.

---

## 2. Nhận định chung

**Điểm mạnh nhất của mạch là ví dụ xe đua có thể cho sinh viên tự phát hiện giới hạn của cách biểu diễn.** Chỉ cần so sánh hai hàng giá trị là thấy một đặc trưng chọn chưa phù hợp có thể loại mất chính sách tối ưu, bất kể thuật toán học được chạy bao lâu.

Điểm yếu lớn nhất nằm ở ba mối nối còn thiếu trên mặt trang.

- `L08-1-05` chưa nối giới hạn của bảng với giới hạn của hàm tuyến tính trên đặc trưng chọn tay.
- `L08-1-06`–`L08-1-07` chưa nối hàm tuyến tính với mạng không tầng ẩn sẽ được dùng xuyên suốt các lượt tính tay.
- `L08-1-08`–`L08-1-10` chưa nối nhu cầu học đặc trưng với nguy cơ bất ổn của Q-learning.

Bởi vậy, sinh viên có thể hiểu rằng ảnh rất lớn và xe đua có một hạn chế, nhưng vẫn phải đợi người giảng giải thích vì sao hai sự kiện ấy dẫn đến DQN.

Tôi chỉ tính điểm trừ cho phần mở đầu cần tự truyền đạt. Việc sinh viên chưa kể được toàn bộ thủ tục DQN, Adam hay tiền xử lý ở mục 1 là kết quả đọc thử, không phải yêu cầu đưa những thuật toán ấy lên mạch 1.

## 3. Những điểm cần sửa trước

### 3.1. `L08-1-05` — Phân biệt ba cách biểu diễn giá trị hành động

**Tiêu chí bị trừ — Ý đồ của mạch, Trực quan hóa, Từ lý thuyết đến thuật toán.**

Hình hiện tại đặt bảng cạnh mạng Q. Sinh viên vừa học xong Bài 07 dễ thắc mắc tại sao bài giảng quay lại so sánh với bảng, trong khi mình đã biết dùng hàm tuyến tính.

Đặc biệt, dùng chung tham số vốn cũng là tính chất của hàm tuyến tính. Chỉ nêu tính chất này chưa giải thích được vì sao cần mạng có tầng ẩn.

**Đề xuất hình thay thế**

Dùng ba cột cùng nhận một quan sát, mỗi cột thể hiện nơi lưu hoặc tạo ra thông tin dùng để dự đoán.

- **Bảng Q.** Vẽ các hàng quan sát và các cột hành động. Một ô vừa được cập nhật tô đậm, các hàng chưa gặp để trắng.
- **Hàm tuyến tính.** Ảnh đi qua một khối có biểu tượng khóa, ghi “Đặc trưng chọn trước”, rồi đến các trọng số học được.
- **Mạng có tầng ẩn.** Ảnh đi qua khối “Đặc trưng học được”, rồi đến đầu ra giá trị hành động. Đánh dấu cả hai khối có tham số được học.

Ba cột dùng cùng màu cho giá trị hành động. Khối đặc trưng cố định và khối đặc trưng học được phân biệt bằng cả biểu tượng và đường viền.

**Mặt trang đề xuất**

> Bốn khung Atari chứa 28 224 số. Ngay cả khi mỗi số chỉ nhận hai giá trị, bảng Q cũng quá lớn.
>
> Đặc trưng chọn tay còn phụ thuộc từng trò chơi.

Giữ phép tính hiển thị, có thể trình bày chính xác hơn bằng

\[
84\cdot84\cdot4=28\,224,\qquad
2^{28\,224}\approx1{,}86\cdot10^{8\,496}.
\]

Hình đảm nhiệm việc giải thích mạng học đặc trưng. Không cần thêm một đoạn văn song song.

Ngoài ra, nếu giữ câu hiện tại về tham số dùng chung, cần sửa thành “Một cập nhật **có thể** đổi dự đoán ở quan sát chưa gặp”. Dùng chung tham số không bảo đảm mọi dự đoán khác đều thay đổi.

### 3.2. `L08-1-06` — Làm cho xe đua trở thành dữ liệu mà sinh viên có thể sử dụng

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Trực quan hóa, Liên kết ví dụ–toán.**

Trang đang yêu cầu sinh viên đọc đồng thời đồ thị chuyển, bảng giá trị tối ưu, bốn mẫu chuyển và tham số cuối lượt. Trong hai phút, sinh viên dễ đọc được từng thành phần nhưng không biết trình tự sử dụng.

Còn thiếu ba thông tin quan trọng trên mặt trang.

- Bước học \(\alpha=\tfrac14\) và tham số khởi tạo.
- Thứ tự hai trọng số là chậm rồi nhanh.
- Bảng \(q_*\) là kết quả đã biết dùng để đối chiếu. Tác tử không được cung cấp bảng này khi học.

**Đề xuất bố cục hiện dần ngay trên trang hiện có**

- Ban đầu hiện đồ thị. Dưới hai nút ghi rõ “Mát, mức nóng 1” và “Nóng, mức nóng 2”. Tại đầu cạnh ghi đầy đủ “chậm (ch)” và “nhanh (nh)”.
- Sau đó hiện bảng có tiêu đề “Giá trị tối ưu đã biết”. Viền ô \(7/2\) ở Mát và \(5/2\) ở Nóng. Dùng biểu tượng đánh dấu hành động được chọn.
- Cuối cùng hiện đường đi của lượt 1 bên dưới đồ thị. Các cạnh tương ứng với bốn chuyển sáng lần lượt, giữ nguyên các nhãn \(\tau_0,\ldots,\tau_3\) để dùng lại ở những mạch sau.

Có thể thay hàng bốn bộ số viết trong ngoặc bằng một dải đường đi.

\[
\mathrm M
\xrightarrow{\mathrm{nh},+2}\mathrm N
\xrightarrow{\mathrm{ch},+1}\mathrm M
\xrightarrow{\mathrm{nh},+2}\mathrm N
\xrightarrow{\mathrm{nh},-10}\mathrm Q.
\]

Dưới mỗi mũi tên là mã mẫu chuyển tương ứng.

**Mặt trang đề xuất**

> Tác tử thấy mức nóng và không biết xác suất chuyển.
>
> Mạng không tầng ẩn dùng lại đặc trưng của Bài 07.

\[
\gamma=\tfrac12,\quad \alpha=\tfrac14,\quad
w_0=(0;0),\quad w=(w_{\mathrm{ch}};w_{\mathrm{nh}}).
\]

\[
\hat q(s,a,w)=o(s)w_a.
\]

Chuyển mốc cuối lượt sang phần hiện lời giải của `L08-1-07` hoặc giữ ở `L08-2-10`, nơi sinh viên thực sự theo dõi cách tính ra nó.

Tôi đã kiểm lại bốn cập nhật trên dữ liệu của `ghi-chu.md`. Dãy tham số đúng là

\[
(0;0)\to(0;\tfrac12)\to
(\tfrac58;\tfrac12)\to
(\tfrac58;\tfrac{33}{32})\to
(\tfrac58;-5).
\]

Dãy này dành cho bảng chạy tay `L08-2-10`. Không cần đưa cả dãy lên mạch mở đầu.

### 3.3. `L08-1-07` — Sửa điều kiện của câu hỏi và vẽ trực tiếp lý do chọn B

**Tiêu chí bị trừ — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh, Trực quan hóa.**

Đây là trang có tiềm năng sư phạm tốt nhất của mạch, nhưng đáp án hiện tại chưa có đủ điều kiện về mặt toán học.

Nếu \(w_{\mathrm{ch}}=w_{\mathrm{nh}}\), cả hai hành động cùng cực đại ở cả hai trạng thái. Khi cho phép chọn một hành động cực đại khác nhau tùy trạng thái, cả bốn chính sách tất định đều có thể là chính sách tham lam.

Ghi chú cũng sử dụng tập hành động cực đại và có thủ tục chọn ngẫu nhiên khi hòa. Vì thế, chỉ thêm chữ “tất định” vẫn chưa giải quyết hết vấn đề.

**Sửa câu hỏi**

> **Câu hỏi:** Khi hai trọng số khác nhau, những chính sách tham lam nào có thể đạt được?

Giữ bốn phương án, sửa phương án B thành “Luôn chậm hoặc luôn nhanh”.

**Hình lời giải hiện dần**

Vẽ hai hàng Mát và Nóng, cùng một trục chênh lệch giữa giá trị nhanh và chậm. Đường đứng ở giữa biểu thị hòa.

- Hàng Mát đặt một điểm biểu thị hiệu hai trọng số.
- Hàng Nóng đặt điểm cùng phía và cách gốc xa gấp đôi.
- Đặt cạnh đó hai điểm của chính sách tối ưu. Điểm ở Mát nằm bên phải tại \(3/4\), điểm ở Nóng nằm bên trái tại \(-25/2\).

Hai cặp điểm cho sinh viên thấy ngay điều cần chứng minh. Hàm tuyến tính buộc hai hiệu cùng phía, còn chính sách tối ưu cần hai phía đối nhau.

Có thể dùng hai dòng thay số trong phần hiện lời giải.

\[
\Delta_*(\mathrm M)=\tfrac72-\tfrac{11}4=\tfrac34,
\qquad
\Delta_*(\mathrm N)=-10-\tfrac52=-\tfrac{25}2.
\]

\[
\Delta(\mathrm M)=w_{\mathrm{nh}}-w_{\mathrm{ch}},
\qquad
\Delta(\mathrm N)=2\Delta(\mathrm M).
\]

Trên hình ghi rõ “Nhanh trừ chậm” để giải thích đại lượng \(\Delta\). Nếu cần tránh thêm ký hiệu, có thể ghi trực tiếp hai phép trừ trên trục.

**Lời giải đề xuất**

> **Lời giải:** B. Mức nóng gấp đôi làm chênh lệch gấp đôi và giữ nguyên dấu. Chính sách tối ưu cần hai dấu trái nhau.

Phần hình có thể hiện thêm một cặp trọng số cho mỗi phía để bác bỏ phương án D. Không cần viết riêng các câu “A, C sai” khi hình đã cho thấy lý do.

Cần sửa đồng bộ nhận định tương ứng ở `storyboard-chung.md` mục 1.9 và các trang sau dùng lại kết luận này.

### 3.4. `L08-1-02`, `L08-1-10` — Đưa nguy cơ bất ổn trở lại câu chuyện mở đầu

**Tiêu chí bị trừ — Ý đồ của mạch, Mạch dẫn dắt, Từ lý thuyết đến thuật toán.**

`L08-1-02` chuyển bộ ba bất ổn sang ghi chú diễn giả. Quyết định đó khiến từ “ổn định” ở câu hỏi trung tâm xuất hiện khi sinh viên chưa được nhắc vì sao đây là một vấn đề.

Trong `ghi-chu.md` phần mở đầu §1, giới hạn biểu diễn và nguy cơ phân kỳ được nêu cạnh nhau. Đây chính là cấu trúc nên giữ.

**Đề xuất sửa `L08-1-02`**

Giữ công thức cập nhật. Đặt nhãn “Sai số TD” và “Hướng tăng dự đoán” trực tiếp dưới hai ngoặc của công thức thay cho chú giải đánh số.

Dùng phần chữ còn lại để nhắc hai ý.

> **Nhắc lại:** Xấp xỉ hàm, bootstrap và học khác chính sách vẫn cùng xuất hiện khi dùng mạng.
>
> **Ký hiệu:** Mạng Q sâu (Deep Q-Network, DQN) có tham số \(\theta\).

Đưa hình một đầu vào, nhiều giá trị hành động sang `L08-1-05`. Giữ diễn giải TD ở lần xuất hiện đầu trong chú giải công thức.

`L08-1-10` giữ nguyên một hộp câu hỏi theo NT11. Không đưa lời giải hay danh sách cơ chế ổn định vào trang này.

### 3.5. `L08-1-08` — Làm rõ bài toán, giả thiết và vai trò của xe đua

**Tiêu chí bị trừ — Ý đồ của mạch, Mạch dẫn dắt, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.**

Cụm “Markov | bước kế theo \((O_t,A_t)\)” chưa cho sinh viên biết thông tin hiện tại phải đủ để dự đoán những gì. Đây lại là giả thiết được dùng khi giải thích mẫu cũ trong DQN và khi chuyển sang chồng khung.

Cụm “Không còn đặc trưng chọn trước” cũng dễ khiến sinh viên hiểu rằng không được tiền xử lý ảnh.

Quan trọng hơn, xe đua chỉ có hai quan sát. Nếu không nêu rõ vai trò của ví dụ, sinh viên có thể tưởng đó là một trường hợp thỏa trọn định nghĩa quan sát lớn.

**Đề xuất phân bổ lại nội dung**

- `L08-1-05` giải thích độ lớn bằng hiện tượng quan sát hiếm khi lặp lại.
- `L08-1-06` ghi rõ xe đua chỉ có hai mức nóng để tính tay.
- `L08-1-08` tập trung vào điều tác tử được biết, giả thiết Markov và mục tiêu cần học.

Có thể dùng một sơ đồ với ba ô đầu ra từ cặp quan sát và hành động hiện tại.

- Phần thưởng.
- Quan sát kế.
- Cờ kết thúc.

Nối bằng một đường nét đứt từ lịch sử đến cụm đầu ra, kèm nhãn “Không cần thêm lịch sử”. Đặt chữ “Phân phối” trên cụm ba đầu ra để tránh hiểu thành môi trường tất định.

**Mặt trang đề xuất**

> Tác tử không biết động lực cố định của môi trường. Tập hành động hữu hạn.
>
> **Định nghĩa.** Học \(Q_\theta(o,a)\) từ tương tác để chính sách tham lam đạt lợi tức kỳ vọng cao.

Trong hình hoặc phần bảng giả thiết giữ điều kiện có trạng thái kết thúc, giới hạn phần thưởng và hệ số chiết khấu của Định nghĩa 08.1. Có thể dùng một dòng công thức hiển thị riêng cho các điều kiện số.

`L08-1-06` là vị trí phù hợp để công khai phi ví dụ của định nghĩa.

> Xe đua thỏa các giả thiết, trừ độ lớn của tập quan sát.

Câu này chỉ dùng sau khi đổi thứ tự trang như đề xuất ở mục 5.

Với Atari, cần giữ cách diễn đạt có điều kiện. Bốn khung giúp cung cấp thông tin chuyển động nhưng không bảo đảm quan sát Markov.

### 3.6. `L08-1-09` — Biến trang ứng dụng thành một tình huống có nguồn

**Tiêu chí bị trừ — Mạch dẫn dắt, Trực quan hóa, Từ lý thuyết đến thuật toán.**

Bảng hiện tại giới thiệu ba kiến trúc nhưng chưa cho thấy một tác tử cụ thể dùng giá trị dự đoán để làm gì. Nguồn và năm công bố chỉ có trong ghi chú diễn giả. TD-Gammon, ReLU và Notebook cũng chưa được giải thích khi xuất hiện.

Nên dành trọng tâm cho Atari vì ứng dụng này được sử dụng xuyên suốt bài.

**Hình đề xuất**

Vẽ từ trái sang phải bốn khung màn hình đã xử lý, mạng tích chập, các đầu ra ứng với hành động hợp lệ và hành động được chọn. Dùng một đường viền đậm để chỉ đầu ra lớn nhất.

Ghi dưới các khối lần lượt “Bốn khung ảnh”, “Học đặc trưng”, “Giá trị hành động” và “Chọn hành động”.

**Mặt trang đề xuất**

> DQN học riêng từng trò Atari từ điểm ảnh. Cùng một kiến trúc mạng và bộ siêu tham số được dùng cho 49 trò chơi.
>
> Mnih và cộng sự (2015).

Thông tin này phù hợp với [bài báo gốc của Mnih và cộng sự trên Nature](https://www.nature.com/articles/nature14236).

Chuyển TD-Gammon và các môi trường của notebook về phần liên hệ thực tế nơi kiến trúc mạng đã được giải thích. Nếu không còn chỗ, có thể giữ chúng trong ghi chú bài giảng.

Tôi đồng ý với quyết định hiện tại là để kết quả thực nghiệm chi tiết đến `L08-3-15`–`L08-3-16`.

## 4. Các chỉnh sửa còn lại theo trang

### `L08-1-01` — Bìa

**Đạt.** Tên bài ngắn, đúng nội dung, không có câu luận điểm. Không cần thêm sơ đồ hay lời hứa về kết quả học tập.

### `L08-1-03` — Mục tiêu học tập

**Tiêu chí bị trừ — Mạch dẫn dắt.**

Sáu dòng hiện tại vượt yêu cầu 3–5 dòng của NT-RL-13, dù tổng âm tiết vẫn dưới trần 80. Ngoài ra, Adam xuất hiện khi chưa được giải thích.

Có thể gộp hai mục tiêu liên quan đến DQN, giữ đủ sáu năng lực của ghi chú trong năm dòng.

1. Tính hàm mất mát TD trên một lô mẫu.
2. Chạy tay Q-learning trực tuyến và đo hai nguồn bất ổn.
3. Chạy tay DQN và giải thích việc dùng lại mẫu cũ.
4. Chứng tỏ mạng mục tiêu vẫn có thể để xảy ra phân kỳ.
5. Tính bước tối ưu thích nghi và tác động của cắt phần thưởng.

Giới thiệu tên Adam khi trình bày bộ tối ưu ở `L08-4-01`.

### `L08-1-04` — Nội dung

**Tiêu chí bị trừ — Hiểu trực quan thuật toán, Trực quan hóa.**

Danh sách sáu mạch và sơ đồ sáu khối đang truyền đạt khá nhiều nội dung giống nhau. Phần đáng giá nhất của sơ đồ là các giới hạn làm phát sinh phương pháp tiếp theo.

Giữ danh sách đúng một dòng mỗi mạch, dùng hình để diễn đạt quan hệ nguyên nhân và cách xử lý.

- Từ Q-learning trực tuyến đến DQN, tách thành hai đường nối tương ứng giữa “Mẫu liền nhau” với “Trộn mẫu đã lưu”, giữa “Mục tiêu thay đổi” với “Giữ mục tiêu tạm thời”.
- Từ DQN đến bộ tối ưu, dùng hai mũi tên dài ngắn khác nhau để minh họa độ lớn bước theo tọa độ.
- Từ một khung đến chồng khung, vẽ cùng một quả bóng ở hai vị trí liên tiếp.

Đây là sơ đồ định hướng, chưa cần thủ tục hay công thức. Khi đọc, sinh viên đã có thể dự đoán mỗi kỹ thuật sinh ra để giải quyết điều gì.

Cần sửa cả nhãn “Tổng kết: kết quả, bài tập” trong mô tả hình nếu “bài tập” ở đây chỉ bài tổng hợp. Theo bản đồ chung, bài tổng hợp kết thúc ở mạch 5.

### `L08-1-10` — Vấn đề trung tâm

**Đạt về hình thức và chức năng.** Câu hỏi đúng trọng tâm. Nên thống nhất nguyên văn với mục 1.1 của `storyboard-chung.md` và `L08-6-03`.

> **Câu hỏi:** Khi quan sát quá lớn để thiết kế đặc trưng, học giá trị hành động bằng mạng nơ-ron thế nào để quá trình học ổn định?

Không trừ điểm vì thiếu câu trả lời trên trang này.

## 5. Kiểm trình tự NT-RL-14 theo mười bước

Phần này đối chiếu `storyboard-mach.md` với mục 1.5, 1.10 và bản đồ mạch trong `storyboard-chung.md`. Với các mạch sau, có thể kiểm tra vị trí, mục đích và nội dung đã cam kết. Chưa đủ dữ liệu để xác nhận từng mặt trang, từng dòng listing hay hiệu ứng hiện dần khi dựng.

### 1. Bài toán — `L08-1-05`, `L08-1-08`

**Chưa đạt trọn vẹn. Tiêu chí bị trừ — Mạch dẫn dắt.**

`L08-1-05` cho thấy một hiện tượng và giới hạn của việc lưu bảng. Đến `L08-1-08`, sau ví dụ và câu hỏi, sinh viên mới đọc được mục tiêu điều khiển và các giả thiết.

Thứ tự xuất hiện đầu tiên của mã loại trang có thể qua kiểm tra tự động. Tuy nhiên, thứ tự nhận thức vẫn là hiện tượng → ví dụ → câu hỏi → phát biểu bài toán.

Đề nghị đưa `L08-1-08` lên trước `L08-1-06`.

### 2. Ví dụ — `L08-1-06`, `L08-1-07`

**Đúng lựa chọn, cần bổ sung dữ kiện.**

Xe đua là ví dụ chung phù hợp. Giữ nguyên một mức nóng đầu vào, hai hành động, cùng tham số hóa và cùng lượt chuyển.

Nêu rõ mạng không tầng ẩn cho phép tái hiện Bài 07, còn xe đua chỉ thiếu thuộc tính quan sát lớn so với Định nghĩa 08.1.

### 3. Ứng dụng thực tế có nguồn — `L08-1-09`

**Chưa đạt trên mặt trang. Tiêu chí bị trừ — Mạch dẫn dắt.**

Vị trí đúng, nhưng người đọc không thấy nguồn. Bổ sung Mnih và cộng sự (2015) trực tiếp trên trang như đề xuất tại mục 3.6.

### 4. Tính chất của bài toán — `L08-2-01`–`L08-2-07`

**Đúng vị trí theo bản đồ.**

Chuỗi mạng Q, trường hợp riêng tuyến tính, hàm mất mát TD và bán gradient có quan hệ hợp lý.

Cần bảo đảm `L08-2-01` kế thừa trực tiếp kết quả của `L08-1-07`. `L08-2-02` nên cho sinh viên thấy hai đầu ra đổi thứ tự khi mạng có tầng ẩn biểu diễn được hai trạng thái khác nhau.

Đây là lúc thích hợp để làm rõ sự khác nhau giữa khả năng biểu diễn của mạng có tầng ẩn và mạng không tầng ẩn dùng để chạy tay.

### 5. Ý tưởng và một cập nhật tính tay — `L08-2-08`, `L08-3-01`–`L08-3-08`

**Đúng theo bản đồ.**

Cách làm thô cho tham số \((0;\tfrac12)\) sau mẫu đầu. DQN dùng lô hai mẫu cho \((\tfrac14;\tfrac14)\).

Hai phép tính có ích vì cùng xuất phát từ tham số bằng không và cùng dữ liệu xe đua. Khi dựng, nên tô rõ mẫu nào đóng góp vào tọa độ nào.

Giữ riêng hai hiện tượng ở `L08-2-11`–`L08-2-13` với hai cơ chế tương ứng của DQN.

### 6. Listing và chạy tay ngay sau — `L08-2-09`–`L08-2-10`, `L08-3-09`–`L08-3-12`

**Đúng theo bản đồ.**

Cấu trúc DQN gồm thân chính, hàm con, chạy tay hiện dần và so sánh trường hợp riêng. Không có trang lý thuyết chen giữa listing và lượt chạy tay.

Khi dựng `L08-3-11`, cần nhìn được hai bộ đếm khác nhau. Đồng bộ mạng mục tiêu xảy ra sau mỗi \(C\) bước tối ưu. Trong cấu hình chạy tay, bước môi trường thứ ba mới là lần tối ưu thứ hai và lần đồng bộ đầu tiên.

### 7. Cài đặt — `L08-3-13`, `L08-3-14`

**Đúng theo bản đồ.**

Cài đặt và cấu hình Atari sau chạy tay là hợp lý. Giữ các lưu ý về cờ kết thúc, cắt ngắn lượt, cách lấy trung bình hàm mất mát và thời điểm đồng bộ. Không đưa đoạn mã lên mặt trang.

Không yêu cầu mở thêm trang cài đặt riêng cho từng thuật toán phụ hoặc cải tiến.

### 8. Đánh giá — `L08-2-11`–`L08-2-13`, `L08-3-15`–`L08-3-19`

**Đúng vị trí. Nội dung cam kết còn một khoảng trống cần kiểm khi dựng.**

Bản đồ đã có chi phí, thực nghiệm, phép thử loại bỏ và phản ví dụ hai trạng thái. Chưa thấy ghi rõ phần đánh giá chệch–phương sai và cách diễn đạt về điểm bất động của DQN.

Đề nghị dùng ngay các trang hiện có.

- `L08-3-15`–`L08-3-16` phân biệt kết quả trên 49 trò với phép thử loại bỏ trên năm trò.
- `L08-3-16` ghi rõ bộ nhớ giúp giảm mức độ liền nhau của mẫu, không tạo dữ liệu độc lập cùng phân phối. Điểm tốt nhất qua kiểm định cũng không cung cấp phương sai giữa các lần chạy.
- `L08-3-17` phân biệt điểm bất động mong muốn của cập nhật Bellman với điều DQN thực sự bảo đảm. Không có bảo đảm hội tụ tổng quát. Phép cực đại có thể gây chệch dương.
- `L08-3-18`–`L08-3-19` giữ kết luận mạng mục tiêu chỉ cố định phần tạo mục tiêu trong một chu kỳ. Phản ví dụ vẫn phân kỳ với mọi chu kỳ hữu hạn thỏa giả thiết.

Tôi đã đối chiếu điều kiện phép thử loại bỏ với [Extended Data Table 3 của Mnih và cộng sự (2015)](https://web.stanford.edu/class/psych209/Readings/MnihEtAlHassibis15NatureControlDeepRL.pdf#page=12). Mỗi cấu hình được huấn luyện trên \(10^7\) khung, thử ba bước học, kiểm định sau mỗi 250 000 khung huấn luyện với 135 000 khung kiểm định. Con số báo cáo là **điểm lượt trung bình cao nhất qua các lần kiểm định**. Cần giữ đúng cách gọi này, tránh lẫn với kết quả chính trên 49 trò.

### 9. Cải tiến — `L08-4-01`–`L08-4-05`, `L08-5-01`–`L08-5-05`

**Mạch 4 đúng trình tự. Mạch 5 cần chỉnh một mối nối.**

Bộ tối ưu thích nghi đã có giới hạn định lượng, ý tưởng, dòng đổi, chạy tay và kết quả.

**Điểm trừ về Mạch dẫn dắt ở cấp toàn bài — `L08-5-01`–`L08-5-05`.** Giới hạn mở mạch là một khung thiếu hướng chuyển động, nhưng trang chạy tay `L08-5-04` lại tính tác động của cắt phần thưởng. Sinh viên có thể hiểu cơ chế vừa học mà chưa được theo dõi nó chạy.

Đề nghị ở `L08-5-02` cho hiện dần hai chuỗi khung của cùng tình huống quả bóng đã nêu ở `L08-5-01`. Sau khi ghép theo thứ tự thời gian, hai đầu vào trở nên khác nhau. Đây là một lần minh họa kết quả của phép chồng khung, không mở thêm ví dụ tính tay đầy đủ.

Giữ `L08-5-04` cho phép cắt phần thưởng trên xe đua.

### 10. Câu hỏi và bài tập — `L08-1-07`, `L08-2-14`–`L08-5-08`

**Đúng theo bản đồ.**

- Mạch mở đầu có câu hỏi nhanh tại `L08-1-07`.
- Mạch 2–4 có câu hỏi nhanh và bài tập cuối mạch.
- Mạch 5 có câu hỏi tại `L08-5-06`, bài tổng hợp và lời giải tại `L08-5-07`–`L08-5-08`.

Không chuyển bài tổng hợp sang Tổng kết. Không cần thêm bài tập riêng cho mạch mở đầu.

## 6. Trình tự mạch mở đầu đề xuất

Giữ nguyên **10 trang, 12 phút**. Toàn bài đã đủ 72 trang và 120 phút.

Thứ tự dưới đây dùng mã hiện tại để dễ đối chiếu trước khi đánh lại mã.

1. `L08-1-01` — Bìa.
2. `L08-1-02` — Q-learning bán gradient và nguy cơ bất ổn còn lại.
3. `L08-1-03` — Năm dòng mục tiêu học tập.
4. `L08-1-04` — Sơ đồ các giới hạn và phương pháp xử lý.
5. `L08-1-05` — Kích thước ảnh và giới hạn của đặc trưng chọn tay.
6. `L08-1-08` — Phát biểu bài toán điều khiển từ quan sát lớn.
7. `L08-1-06` — Xe đua, dữ liệu chung và cách biểu diễn dùng để tính tay.
8. `L08-1-07` — Sinh viên tự phát hiện giới hạn biểu diễn.
9. `L08-1-09` — Ứng dụng học giá trị từ ảnh Atari có nguồn.
10. `L08-1-10` — Vấn đề trung tâm.

Trình tự này giúp sinh viên đi qua ba kết luận có thể tự kiểm tra.

- Số quan sát quá lớn làm cách lưu bảng không khả thi.
- Cách biểu diễn được chọn trước quyết định những chính sách có thể học.
- Mạng có thể học đặc trưng, nhưng nguy cơ bất ổn của quá trình học vẫn còn.

Kết luận cuối đặt đúng nhu cầu cho mạch 2.

## 7. Kiểm các yêu cầu xuyên suốt

### Quan hệ tổng quát và trường hợp riêng

`storyboard-chung.md` mục 1.5 đã dành đúng vị trí cho hai quan hệ quan trọng.

- `L08-2-04`, `L08-2-06` cần dùng đúng chữ **trường hợp riêng** khi nối Q-learning bán gradient tuyến tính với mạng không tầng ẩn và cập nhật trên lô một mẫu.
- `L08-3-12` cần dùng đúng chữ **trường hợp riêng** khi đưa DQN trở về Q-learning trực tuyến. Ngoài bộ nhớ một ô, lô một mẫu và \(C=1\), cần bắt đầu tối ưu ngay và cập nhật ở mỗi bước môi trường. Khi khẳng định trùng từng bước, phải giữ cùng khởi tạo, lịch khám phá và nguồn ngẫu nhiên tương ứng.

Không cần chứng minh trước hai quan hệ này trong mạch mở đầu.

### Khung khái niệm mới

`L08-1-08` hiện được gọi là định nghĩa nhưng phi ví dụ chỉ có ở ghi chú diễn giả. Đây là điểm trừ về **Liên kết ví dụ–toán**.

Sau khi đổi thứ tự, có thể dùng xe đua ở `L08-1-06` làm phi ví dụ vi phạm đúng thuộc tính về độ lớn. Atari ở `L08-1-09` là ứng dụng thực tế có điều kiện, tránh khẳng định rằng việc chồng bốn khung tự động thỏa Markov.

Các khái niệm mạng Q, bộ nhớ phát lại và mạng mục tiêu để mạch 2–3 triển khai đầy đủ theo khung đã định.

### Thuật ngữ và mật độ

- `L08-1-02` cần giải thích \(O_t\) là quan sát khi chuyển từ \(S_t\), đồng thời tránh đồng nhất mạng Q bất kỳ với DQN.
- `L08-1-03` giảm từ sáu xuống năm mục tiêu.
- `L08-1-06` cần giải thích ch, nh và thứ tự các thành phần của mẫu chuyển. Sử dụng hình đường đi giúp giảm số công thức nội dòng.
- `L08-1-07` nên thay cụm “Hai trạng thái cùng dấu” bằng “Chênh lệch giá trị có cùng dấu ở hai trạng thái”.
- `L08-1-08` cần thay các cụm cụt trong bảng bằng mô tả đủ nghĩa hoặc hình có nhãn rõ.
- `L08-1-09` nếu giữ ReLU và TD-Gammon thì phải giải thích tại lần dùng đầu.

Các hình đề xuất đều thay thế thành phần có sẵn. Khi dựng cần đếm lại phần nhãn hình dài hơn năm âm tiết và số biểu thức nội dòng. Chưa thể xác nhận trung vị mật độ của toàn bộ deck từ ba tệp được cung cấp.

### Ranh giới bài học

`L08-1-02` chỉ nhắc kiến thức đã học, không mở lại định nghĩa Q-learning, bán gradient hay bộ ba bất ổn.

`L08-3-17` hoặc `L08-6-03` có thể nêu giới hạn mở về chệch dương của phép cực đại. Bản đồ hiện để nội dung này ở ghi chú diễn giả, nên cần đưa một câu ngắn lên mặt trang nếu muốn sinh viên tự nhận ra giới hạn. Không nêu tên phương pháp hay số hiệu bài tiếp theo.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào bắt buộc phải sửa bằng cách vi phạm luật cố định của học phần.

Hai lựa chọn sau có thể giữ nguyên và không tính điểm trừ.

- `L08-1-01` đảm nhiệm vai trò bìa của mạch mở đầu, không cần thêm một trang tiêu đề mạch riêng.
- `L08-1-10` chỉ chứa câu hỏi trung tâm theo NT11, không cần bổ sung câu trả lời hoặc sơ đồ.

## 9. Bảng điểm

Điểm dưới đây dành cho **storyboard mạch 1 hiện tại**, trước khi áp dụng đề xuất. Các nhận xét về mạch sau chỉ dùng để kiểm trình tự và sự nhất quán của toàn bài.

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8. Sinh viên thấy nhu cầu học từ quan sát lớn nhưng phải tự nối giới hạn đặc trưng và nguy cơ bất ổn ở `L08-1-05`, `L08-1-10`. |
| Hiểu trực quan thuật toán | 7 | Mốc 7. Kể được quy tắc học cũ và cách đọc đầu ra mạng, nhưng chưa giải thích được vì sao mạng và hai cơ chế của DQN giải quyết các khó khăn đã nêu ở `L08-1-02`–`L08-1-05`. |
| Mạch dẫn dắt | 7 | Mốc 7. Phát biểu bài toán đến sau ví dụ, ứng dụng thiếu nguồn trên mặt trang và câu hỏi ổn định chưa có đủ tiền đề ở `L08-1-05`–`L08-1-10`. |
| Trực quan hóa | 8 | Mốc 8. Hai hình chính đã mang thông tin cần thiết, còn phép so sánh quyết định ở `L08-1-07` và quá trình chọn hành động ở `L08-1-09` phải đọc qua chữ. |
| Liên kết ví dụ–toán | 7,5 | Mốc 7–8. Sinh viên nối được mức nóng với dấu của chênh lệch, nhưng thiếu giả thiết đếm ảnh, dữ kiện cập nhật và điều kiện xử lý hòa ở `L08-1-05`–`L08-1-07`. |
| Cân bằng trực giác–chứng minh | 7,5 | Mốc 7–8. Lập luận về dấu ngắn và có giá trị, nhưng `L08-1-07` thiếu trường hợp bằng nhau và chưa cho thấy trực quan hai dấu mà chính sách tối ưu cần. |
| Từ lý thuyết đến thuật toán | 7 | Mốc 7. Có mục tiêu học giá trị và công thức cập nhật, nhưng `L08-1-02`, `L08-1-05`, `L08-1-08` chưa chỉ ra đầy đủ tính chất nào dẫn tới học đặc trưng và tính chất nào đòi ổn định quá trình học. |
