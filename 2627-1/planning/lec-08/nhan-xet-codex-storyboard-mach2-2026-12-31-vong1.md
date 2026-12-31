# Nhận xét của Codex: storyboard mạch 2 "Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến", Bài 08 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-08/storyboard.md` tại `4813a34` cộng thay đổi chưa commit; 17 trang (L08-2-00, L08-2-15, L08-1-07, L08-2-01, L08-2-02, L08-2-03, L08-2-04, L08-2-05, L08-2-06, L08-2-07, L08-2-08, L08-2-09, L08-2-10, L08-2-11, L08-2-12, L08-2-13, L08-2-14).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến", Bài 08: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-1-07). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo rà soát storyboard Bài 08 — Mạch 2

**Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến**
Phạm vi chấm điểm: `L08-2-00`–`L08-2-15`, 16 trang, 27 phút.

## 1. Kể lại như sinh viên

Phần này chỉ dựa vào mục **Mặt trang** và mô tả hình dự kiến. Tôi coi các kiến thức đã học ở Bài 06–07 là kiến thức tiên quyết, nhưng không dùng ghi chú bài giảng để điền vào những chỗ trang chiếu chưa giải thích.

### 1.1. Ý đồ của phần này

Ở Bài 07, cách biểu diễn giá trị hành động bằng mức nóng khiến xe không thể chọn nhanh khi Mát và chậm khi Nóng như mong muốn. Mạng Q có thể tự học đặc trưng để phân biệt hai trường hợp đó, rồi học giá trị hành động từ từng chuyển bằng Q-learning. Tuy nhiên, khi chạy thử, mục tiêu có thể chạy theo dự đoán và một chuỗi mẫu ở Mát có thể làm xe chọn sai ở Nóng, nên cần tìm cách hạn chế hai hiện tượng này.

**Chỗ chưa kể được đầy đủ:** `L08-2-01`, `L08-2-02`, `L08-2-04`. Vì sao vừa giới thiệu mạng có tầng ẩn biểu diễn được chính sách tối ưu, phần còn lại lại bỏ tầng ẩn và trở về đúng lớp hàm có hạn chế của Bài 07 là điều **không rút ra được từ trang chiếu**.

### 1.2. Các phương pháp và thuật toán

#### Mạng Q có tầng ẩn — `L08-2-01`–`L08-2-02`

**Ý tưởng.** Cho mạng tự biến quan sát thành đặc trưng hữu ích để đánh giá từng hành động.

Em hiểu mạng thực hiện những việc sau:

1. Nhận mức nóng của xe.
2. Hai nơ-ron ẩn biến mức nóng thành hai tín hiệu, một tín hiệu nhận biết Mát và một tín hiệu nhận biết Nóng.
3. Mỗi đầu ra kết hợp hai tín hiệu bằng các trọng số riêng của hành động chậm hoặc nhanh.
4. So sánh hai giá trị đầu ra để chọn hành động tham lam.

Ở Mát, mạng cho giá trị của nhanh cao hơn chậm. Ở Nóng, thứ tự đảo lại. Như vậy, tầng ẩn giúp mạng biểu diễn được điều mà hàm tuyến tính theo mức nóng trước đây không biểu diễn được.

**Chỗ chưa rõ:** `L08-2-02`. Hình cho sẵn các trọng số tạo ra kết quả tối ưu. Mạng tìm được những trọng số ấy bằng cách nào, và tám tham số gồm những số nào, **không rút ra được từ trang chiếu**.

#### Mạng nhận cặp và mạng giá trị trạng thái — `L08-2-03`

**Ý tưởng.** Có thể thay đổi cách đưa hành động vào mạng khi vẫn muốn tính giá trị của từng hành động.

Với mạng nhận cặp, em đưa lần lượt quan sát cùng hành động chậm, rồi quan sát cùng hành động nhanh vào mạng. Mỗi lần nhận một số, sau đó so sánh hai số. Cách này cần nhiều lần tính hơn mạng có nhiều đầu ra.

Mạng giá trị trạng thái chỉ nhận quan sát và trả một số. Khi không có mô hình môi trường, em không thể dùng trực tiếp số ấy để so sánh hai hành động.

**Chỗ mâu thuẫn:** `L08-2-00`, `L08-2-01`, `L08-2-03`. Theo định nghĩa vừa đọc, mạng Q phải trả vector giá trị trong một lần tính. Vì sao mạng nhận cặp chỉ trả một số vẫn thỏa định nghĩa là điều **không rút ra được từ trang chiếu**.

#### Mạng Q không tầng ẩn và bảng Q — `L08-2-04`

**Ý tưởng.** Bỏ tầng ẩn để thu được những dạng biểu diễn đã học.

Trên xe đua, em lấy mức nóng nhân với tham số của từng hành động. Cùng một tham số được dùng ở Mát và Nóng, nên thay đổi tham số có thể làm thay đổi giá trị tại cả hai nơi.

Nếu đầu vào là chỉ thị của từng quan sát thì mỗi cặp quan sát và hành động có một tham số riêng. Khi đó mạng hoạt động như bảng Q.

Điểm khác biệt quan trọng là bảng cập nhật riêng từng ô, trong khi mạng tuyến tính theo mức nóng có thể làm nhiều giá trị đổi cùng lúc.

**Chỗ chưa rõ:** `L08-2-04`. Điều kiện để thay quan sát bằng trạng thái trong hai công thức, và quy ước dùng mạng nào cho tất cả lượt chạy tay tiếp theo, **không rút ra được từ trang chiếu**.

#### Học bằng hàm mất mát TD có dừng gradient — `L08-2-05`–`L08-2-07`

**Ý tưởng.** Dùng mục tiêu Q-learning làm nhãn để điều chỉnh dự đoán của mạng cho hành động vừa thực hiện.

Em hiểu cách học như sau:

1. Lấy một nhóm mẫu chuyển.
2. Với từng mẫu, tính mục tiêu từ phần thưởng và giá trị tốt nhất ở quan sát kế. Nếu lượt đã kết thúc thì chỉ lấy phần thưởng.
3. Đọc dự đoán ứng với hành động đã thực hiện ở quan sát hiện tại.
4. Đo khoảng cách giữa mục tiêu và dự đoán bằng bình phương sai số.
5. Giữ mục tiêu đứng yên khi tính đạo hàm, rồi điều chỉnh tham số qua đầu ra đã chọn.
6. Nếu có nhiều mẫu thì lấy trung bình các hướng điều chỉnh.

Cách này cho phép dùng bước gradient của mạng để thực hiện cập nhật bán gradient đã học.

Nếu lấy gradient đầy đủ, mạng còn có thể thay đổi cả phần tạo mục tiêu. Trên hình, hướng cập nhật khi ấy có thêm một thành phần theo tham số của hành động chậm.

**Chỗ chưa rõ:**

- `L08-2-05`–`L08-2-06`. Vì sao cần chuyển cập nhật bán gradient thành hàm mất mát để học mạng nhiều tầng, **không rút ra được từ trang chiếu**.
- `L08-2-07`. Vì sao thành phần bổ sung của hướng gradient đầy đủ bằng âm \(17/8\), và tại sao thay đổi giá trị của hành động chậm ở Nóng lại không phù hợp với chuyển đang học, **không rút ra được từ trang chiếu**.

#### Q-learning trực tuyến với mạng — `L08-2-08`–`L08-2-10`

**Ý tưởng.** Sau mỗi lần tương tác, dùng ngay chuyển vừa thu để thực hiện một cập nhật mạng.

Em có thể kể lại thuật toán:

1. Khởi tạo các tham số mạng.
2. Bắt đầu một lượt và nhận quan sát ban đầu.
3. Tính giá trị các hành động, rồi chọn hành động theo chính sách có khám phá.
4. Thực hiện hành động, nhận thưởng, quan sát kế và thông tin dừng lượt.
5. Tính mục tiêu bằng chính mạng đang học.
6. Dùng chuyển vừa thu làm lô một mẫu, tính sai số và cập nhật tham số.
7. Nếu lượt kết thúc hoặc bị cắt ngắn thì bắt đầu lượt mới. Nếu còn tiếp tục, chọn hành động tiếp theo bằng mạng vừa cập nhật.
8. Sau số lượt quy định, trả lại tham số đã học.

So với Bài 07, phép cực đại được đọc trên vector đầu ra và phép cập nhật được viết thành bước gradient của mạng. Với mạng không tầng ẩn, kết quả sau lượt đầu vẫn là \((5/8;-5)\), xe chọn chậm ở cả hai trạng thái.

**Chỗ chưa rõ:**

- `L08-2-09`. Vì sao cờ cắt ngắn chỉ dừng lượt mà vẫn giữ phần bootstrap, **không rút ra được từ trang chiếu**.
- `L08-2-10`. Từ sai số của từng hàng, đặc biệt hai hàng ở Nóng, làm sao tính ngay ra tham số mới nếu không tự khôi phục công thức đặc trưng cặp của Bài 07, **không rút ra được từ trang chiếu**.
- `L08-2-10`. Cột mục tiêu của chuyển đầu tiên được tính trước hay sau cập nhật của hàng hiện tại, **không rút ra được từ trang chiếu**.

#### Hai phép thử về bất ổn — `L08-2-11`–`L08-2-15`

**Ý tưởng của phép thử thứ nhất.** Học đi học lại cùng một chuyển để xem việc cải thiện dự đoán có thực sự làm sai số giảm hay không.

Em xuất phát từ mạng cho giá trị bằng không, liên tục dùng chuyển từ Mát sang Nóng khi chạy nhanh. Mỗi lần, dự đoán tăng một nửa, nhưng mục tiêu cũng tăng một nửa. Khoảng cách vẫn là hai. Giảm bước học cũng không loại bỏ hiện tượng này.

**Ý tưởng của phép thử thứ hai.** Chỉ học các chuyển ở Mát để xem quyết định tại Nóng có bị ảnh hưởng hay không.

Em lấy mạng sau lượt đầu, cho xe chạy nhanh sáu lần liên tiếp mà vẫn ở Mát. Tham số của nhanh tăng dần, trong khi tham số của chậm đứng yên. Sau lần thứ sáu, hành động tham lam ở Nóng đổi từ chậm sang nhanh dù chưa học thêm một mẫu nào ở Nóng.

Hai phép thử gợi ra hai việc cần làm tiếp theo, gồm giữ mục tiêu cố định và trộn các mẫu cũ với mẫu mới.

**Chỗ chưa rõ:**

- `L08-2-11`. Việc dùng lại cùng một chuyển là một phép thử riêng hay chính là cách thuật toán trực tuyến thu dữ liệu, **không rút ra được từ trang chiếu**.
- `L08-2-12`. Con số nào đo mức tương quan của các mẫu, và phần nào của hiện tượng do dùng chung tham số, **không rút ra được từ trang chiếu**.
- `L08-2-13`. Việc giữ mục tiêu cố định kéo dài bao lâu và trộn mẫu có bảo đảm các mẫu độc lập hay không, **không rút ra được từ trang chiếu**. Đây là hai câu hỏi có thể chuyển tiếp sang mạch 3.

### 1.3. Các công thức chính

#### Biểu diễn của mạng — `L08-2-01`–`L08-2-04`

- \(Q_\theta(o,a)\) là giá trị mạng dự đoán cho hành động \(a\) khi thấy quan sát \(o\). Bộ tham số \(\theta\) quyết định cách mạng đưa ra dự đoán.
- \(\mathbf q_\theta(o)\) tập hợp các giá trị hành động để so sánh và chọn hành động có giá trị lớn nhất.
- \(h(o)=(\max(0;2-o);\max(0;o-1))\) biến mức nóng thành hai tín hiệu. Mức nóng 1 cho \((1;0)\), mức nóng 2 cho \((0;1)\).
- \(u_a^\top h(o)\) kết hợp hai tín hiệu theo trọng số của hành động đang xét. Ở Mát, tín hiệu thứ nhất quyết định kết quả. Ở Nóng, tín hiệu thứ hai quyết định kết quả.
- \(\theta_a^\top x(o)\) là giá trị hành động khi bỏ tầng ẩn. Với đặc trưng chỉ thị \(e_o\), phép nhân chỉ lấy ra tham số ứng với quan sát đó.

**Không rút ra được từ trang chiếu — `L08-2-02`, `L08-2-04`:** cách đếm tám tham số, ý nghĩa chính xác của \(e_o\) và điều kiện đồng nhất hai biểu thức viết theo \(o\) và \(s\).

#### Mục tiêu, dự đoán và hàm mất mát — `L08-2-05`

Trong công thức

\[
y_i=R_i+\gamma(1-Z_i)\max_{a'}Q_\theta(O'_i,a'),
\]

em hiểu:

- \(R_i\) là phần thưởng nhận ngay.
- \(\gamma\) làm giảm đóng góp của phần tương lai.
- \(1-Z_i\) loại phần tương lai khi chuyển kết thúc.
- Phép cực đại tìm giá trị tốt nhất có thể dự đoán tại quan sát kế.
- Tổng các phần đó tạo thành mục tiêu cần dùng cho mẫu hiện tại.

Biểu thức \(q_i=[\mathbf q_\theta(O_i)]_{A_i}\) lấy đúng đầu ra của hành động đã thực hiện, để so với mục tiêu.

Trong công thức

\[
L_B(\theta)=\frac1{2|B|}\sum_{i\in B}
\bigl(\operatorname{sg}(y_i)-q_i\bigr)^2,
\]

phép dừng gradient giữ nguyên con số của mục tiêu nhưng chặn đạo hàm qua nó. Bình phương làm sai số lớn đóng góp nhiều hơn. Tổng được chia theo cỡ lô rồi nhân một nửa.

Ở chuyển đầu tiên, mục tiêu là 2, dự đoán là 0 và hàm mất mát bằng 2.

**Không rút ra được từ trang chiếu — `L08-2-05`–`L08-2-06`:** tác dụng của hệ số một nửa khi lấy đạo hàm và sự khác nhau giữa giữ mục tiêu khi lấy đạo hàm với giữ mục tiêu qua nhiều lần cập nhật.

#### Hướng cập nhật — `L08-2-06`–`L08-2-08`

\[
-\nabla_\theta L_B
=\frac1{|B|}\sum_{i\in B}\delta_i\nabla_\theta q_i.
\]

Sai số TD cho biết dự đoán còn thiếu hay đã vượt mục tiêu. Gradient của dự đoán cho biết tham số nào có thể làm dự đoán tăng. Nhân hai đại lượng cho hướng điều chỉnh của mẫu, rồi lấy trung bình trên lô.

Bước học quyết định độ dài bước đi theo hướng điều chỉnh đó. Ở chuyển đầu, chỉ tham số nhanh thay đổi, từ 0 lên \(1/2\).

Ở chuyển thứ ba, dự đoán tốt nhất tại Nóng là \(5/4\), dẫn tới mục tiêu \(21/8\). Dự đoán cho hành động vừa làm là \(1/2\), nên sai số còn \(17/8\).

**Không rút ra được từ trang chiếu — `L08-2-07`:** phép tính đạo hàm của nhánh mục tiêu tạo ra tọa độ còn lại trên mũi tên gradient đầy đủ.

#### Mục tiêu di động — `L08-2-11`

\[
y=2+\theta_{\mathrm{nh}},\qquad
q=\theta_{\mathrm{nh}},\qquad \delta=2.
\]

Cả mục tiêu và dự đoán đều chứa cùng một lượng phụ thuộc tham số nhanh. Khi trừ hai số, phần phụ thuộc tham số bị triệt tiêu, nên sai số luôn bằng phần thưởng 2.

**Không rút ra được từ trang chiếu — `L08-2-11`:** điều kiện để phép cực đại ở Nóng chọn nhanh, dẫn tới đúng biểu thức mục tiêu trên. Hình giúp em thấy kết quả nhưng chưa chỉ ra vì sao hai hệ số bằng nhau.

#### Sáu chuyển liên tiếp — `L08-2-12`

\[
y=\frac{37}{16},\qquad
\theta_{\mathrm{nh}}^{(n)}
=\frac{37}{16}-\frac{117}{16}\left(\frac34\right)^n.
\]

Khi tham số nhanh chưa vượt tham số chậm, giá trị tốt nhất ở Mát vẫn là \(5/8\). Cộng phần thưởng 2 với nửa giá trị ấy cho mục tiêu \(37/16\).

Biểu thức thứ hai cho biết tham số nhanh tiến dần tới mục tiêu. Sau sáu lần cập nhật, tham số nhanh đã vượt ngưỡng \(5/8\), làm giá trị nhanh ở Nóng vượt giá trị chậm.

**Không rút ra được từ trang chiếu — `L08-2-12`:** nguồn gốc của \(117/16\), hệ số \(3/4\), lý do công thức còn dùng được cho lần cập nhật thứ sáu và lý do không được tiếp tục dùng nguyên công thức ấy sau đó.

---

## 2. Nhận định chung

Điểm mạnh nhất của mạch là **dùng cùng một chiếc xe để làm rõ hai mặt của việc chia sẻ tham số**. Mạng có thể dùng thông tin ở một quan sát để thay đổi giá trị tại quan sát khác. Chính đặc điểm đó cũng có thể làm hỏng một quyết định đã học.

Ba hình đáng giữ nhất là `L08-2-02`, `L08-2-11` và `L08-2-12`. Chúng lần lượt cho sinh viên thấy khả năng biểu diễn, sự dịch chuyển của mục tiêu và sự thay đổi hành động ở trạng thái không có mẫu mới.

Điểm yếu lớn nhất nằm ở ba đoạn nối:

- `L08-2-02` → `L08-2-04`: từ khả năng biểu diễn của mạng có tầng ẩn sang thực nghiệm với mạng không tầng ẩn.
- `L08-2-05` → `L08-2-10`: từ đạo hàm của hàm mất mát sang phép tính thực sự trong từng hàng chạy tay.
- `L08-2-11` → `L08-2-13`: từ hai hiện tượng quan sát được sang hai nguyên nhân và hai yêu cầu thiết kế của DQN.

**Khuyến nghị giữ nguyên 16 trang và 27 phút.** Toàn bài đã đủ 72 trang. Các sửa đổi bên dưới chủ yếu thay câu, đổi nhãn, thay bố cục hình và sắp xếp lại nội dung hiện có.

## 3. Những điểm cần sửa trước khi dựng trang chiếu

### 3.1. Sửa định nghĩa mạng Q để mạng nhận cặp thực sự là ví dụ hợp lệ

**Trang:** `L08-2-00`, `L08-2-01`, `L08-2-03`.
**Tiêu chí bị trừ:** Ý đồ của mạch, Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh.

Dòng khóa đầu tiên của `L08-2-00` khẳng định mạng Q cho giá trị mọi hành động sau một lần tính. Định nghĩa ở `L08-2-01` tiếp tục yêu cầu mạng trả vector. Đến `L08-2-03`, mạng nhận cặp chỉ cho một số lại được gọi là mạng Q.

Một sinh viên tuân thủ đúng định nghĩa trên trang hoàn toàn có thể bác bỏ ví dụ tiếp theo.

Theo Định nghĩa 08.2 và Ví dụ 08.3 của `ghi-chu.md`, điều kiện bản chất là có giá trị cho mọi hành động. Số lần tính xuôi phụ thuộc kiến trúc.

**Đề xuất sửa `L08-2-00`:** thay dòng khóa đầu bằng:

> Mạng Q ước lượng giá trị của từng hành động từ quan sát.

**Đề xuất sửa `L08-2-01`:** giữ hình kiến trúc nhiều đầu ra, thay phần định nghĩa bằng ba thuộc tính gần với nguồn hơn:

> **Định nghĩa.** Mạng Q:
>
> - nhận quan sát trực tiếp;
> - cho giá trị từng hành động;
> - dùng chung tham số, khả vi hầu khắp nơi.

Trong hình, đặt nhãn “Một lần tính” riêng trên kiến trúc nhiều đầu ra. Bỏ hàm ý mọi mạng Q đều phải có kiến trúc đó.

**Đề xuất hình `L08-2-03`:** vẽ hai đường tính của mạng nhận cặp với cùng một quan sát Mát:

- Mát cùng chậm đi qua mạng, cho \(11/4\).
- Mát cùng nhanh đi qua chính mạng ấy, cho \(7/2\).
- Hai kết quả gặp nhau ở phép cực đại.

Bên cạnh, mạng giá trị trạng thái nhận Mát, trả một số duy nhất. Không có hai giá trị hành động để đưa vào phép so sánh.

Như vậy, sinh viên nhìn được sự khác biệt giữa **hai lần tính để có đủ giá trị** và **thiếu hẳn giá trị từng hành động**. Phi ví dụ chỉ vi phạm đúng một thuộc tính.

### 3.2. Tách rõ khả năng biểu diễn và khả năng học

**Trang:** `L08-2-01`, `L08-2-02`, `L08-2-04`, `L08-2-08`.
**Tiêu chí bị trừ:** Ý đồ của mạch, Mạch dẫn dắt, Từ lý thuyết đến thuật toán.

Câu “Mạng tự học đặc trưng thay mức nóng” dễ khiến sinh viên nghĩ mạng không còn nhận mức nóng. Trong ví dụ, mức nóng vẫn là đầu vào. Thứ thay đổi là biểu diễn được tạo ra từ đầu vào đó.

Ngoài ra, hình `L08-2-02` đã có sẵn một bộ tham số cho đúng \(q_*\). Nó chứng minh mạng **biểu diễn được** nghiệm tối ưu. Sinh viên có thể hiểu thành thuật toán vừa học đã tìm được nghiệm này.

**Sửa câu nối `L08-2-01`:**

> Mạng học đặc trưng từ mức nóng.

**Sửa câu kết `L08-2-02`:**

> Bộ tham số này biểu diễn đúng \(q_*\).

Trong hình, phân biệt hai nhóm tham số bằng đường bao:

- Hai trọng số đầu vào và hai độ lệch của tầng ẩn.
- Bốn trọng số nối tới hai đầu ra.

Cho hiện từng đường truyền ứng với Mát và Nóng. Làm mờ nhánh có tín hiệu bằng 0. Sinh viên sẽ nhìn thấy vì sao mỗi trạng thái sử dụng một cột trọng số khác nhau và tám tham số được đếm ra sao.

**Sửa `L08-2-04`:** đặt một dòng kết luận để chốt quy ước chạy tay:

> Các lượt chạy tay dùng mạng không tầng ẩn để đối chiếu Bài 07.

Dành vị trí nổi bật trong hình cho công thức được dùng xuyên suốt:

\[
\mathbf q_\theta(o)=o(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}}).
\]

Có thể bỏ câu “Bỏ tầng ẩn, được các lớp hàm đã học” và rút phần diễn giải trùng với hình để giữ trần.

Đây là thay đổi có ích nhất đối với ý đồ của mạch. Sinh viên sẽ hiểu vì sao một ví dụ về mạng sâu lại được khảo sát bằng mạng tuyến tính, đồng thời hiểu rằng hai bất ổn đã có ngay trong trường hợp đơn giản nhất.

### 3.3. Sửa hình các lớp hàm lồng nhau

**Trang:** `L08-2-04`.
**Tiêu chí bị trừ:** Trực quan hóa, Cân bằng trực giác–chứng minh.

Khung ngoài hiện được mô tả là “mạng Q, có tầng ẩn”, nhưng lại chứa khung mạng không tầng ẩn. Cách ghi này làm quan hệ bao hàm tự mâu thuẫn.

Đề xuất giữ ba khung và đổi nhãn:

- Khung ngoài: **Mạng Q**.
- Khung giữa: **Mạng không tầng ẩn**.
- Khung trong: **Bảng Q**.

Đặt mạng hai nơ-ron của `L08-2-02` ở vùng ngoài khung giữa. Đặt mạng mức nóng của xe đua ở vùng giữa, bên ngoài khung bảng.

Ở khung trong, minh họa trực tiếp đầu vào chỉ thị bằng \((1;0)\) và \((0;1)\). Nhờ đó, sinh viên nhìn thấy vì sao bảng có thể lưu riêng từng ô, còn mạng mức nóng thì không.

Câu kết luận nên tách rõ hai quan hệ:

> **Hệ quả.** Hàm tuyến tính là trường hợp riêng của mạng Q không tầng ẩn. Bảng Q dùng đầu vào chỉ thị.

Cần ghi rõ đặc trưng \(x\) cố định và trường hợp quan sát là trạng thái khi đối chiếu với công thức Bài 07.

### 3.4. Làm cho sinh viên nhìn thấy đường đi của gradient

**Trang:** `L08-2-05`–`L08-2-07`.
**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Trực quan hóa, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.

Đây là đoạn khó nhất của mạch. Trong ba trang liên tiếp, sinh viên phải giữ đồng thời lô mẫu, hai quan sát, hành động đã chọn, phép cực đại, cờ kết thúc, hàm mất mát, dừng gradient và hai hướng cập nhật.

Hình đầu tiên trực quan hóa gradient lại chỉ xuất hiện sau khi công thức đạo hàm đã được trình bày.

#### `L08-2-05` — Dùng hình hai nhánh tính toán

Thay phần chú giải rời rạc bằng một sơ đồ có hai nhánh cùng xuất phát từ mạng dùng chung tham số:

- Nhánh trên nhận quan sát kế, lấy cực đại, nhân chiết khấu, cộng phần thưởng rồi tạo mục tiêu màu tím.
- Nhánh dưới nhận quan sát hiện tại, chọn đúng đầu ra của hành động đã làm rồi tạo dự đoán màu xanh lục.
- Hai nhánh gặp nhau ở phép trừ và bình phương.
- Mũi tên ngược từ hàm mất mát đi về nhánh dự đoán. Nhánh mục tiêu mang một vạch chặn có nhãn “Dừng gradient”.

Giữ công thức hàm mất mát. Các phép toán tạo mục tiêu có thể nằm trong sơ đồ thay cho công thức hiển thị đầu tiên.

Dòng **Trực quan.** nên viết:

> Mục tiêu đứng yên khi lấy đạo hàm, nhưng có thể đổi sau cập nhật.

Câu này phân biệt ngay hai ý mà sinh viên rất dễ đánh đồng ở `L08-2-11` và `L08-3-05`.

#### `L08-2-06` — Để ví dụ dẫn tới mệnh đề

Đưa phép tính trên \(\tau_0\) lên trước mệnh đề. Cho sinh viên thấy mục tiêu 2, dự đoán 0 và mất mát 2, sau đó mới hiện công thức hướng cập nhật.

Thay dòng “vì \(\nabla_\theta\operatorname{sg}(y_i)=0\)” đang đứng riêng bằng một phép tính ngắn trên cùng dòng công thức:

\[
-\nabla_\theta\tfrac12(\operatorname{sg}(y_i)-q_i)^2
=\delta_i\nabla_\theta q_i.
\]

Có thể dùng chung khối hiển thị với biểu thức trung bình trên lô. Hệ số một nửa và vai trò của dừng gradient khi đó đều có lý do cụ thể.

Sửa câu trường hợp riêng thành:

> Q-learning bán gradient tuyến tính là trường hợp riêng với lô một mẫu và mạng không tầng ẩn.

#### `L08-2-07` — Giải thích nguồn gốc của mũi tên chéo

Hình hai mũi tên hiện có rất đáng giữ. Tuy nhiên, cần thêm một mũi tên nét đứt nằm ngang thể hiện phần đóng góp của đạo hàm qua mục tiêu:

\[
\nabla_\theta y=\tfrac12\cdot2(1;0)=(1;0).
\]

Mũi tên nét đứt từ đầu hướng bán gradient sang đầu hướng gradient đầy đủ có độ dịch \((-17/8;0)\).

Khi đó, sinh viên có thể kiểm tra được cả hai tọa độ bằng mắt.

Câu kết nên diễn đạt:

> Gradient đầy đủ còn điều chỉnh giá trị chậm ở Nóng dù mẫu chỉ ghi hành động nhanh ở Mát.

**Lưu ý tính chính xác.** Nhãn “hạ cả mục tiêu” trên hình chỉ mô tả ảnh hưởng cục bộ qua nhánh đang đạt cực đại. Sau một bước hữu hạn, hành động đạt cực đại có thể đổi. Với chính \(\alpha=1/4\) của bài, hướng gradient đầy đủ đưa tham số tới \((3/32;33/32)\), khiến mục tiêu tính lại thành \(97/32\), cao hơn \(21/8\).

Vì vậy, nên ghi “Giảm nhánh chậm” trên mũi tên thay cho một khẳng định rằng mục tiêu sau bước chắc chắn giảm. Không cần đưa phép tính bổ sung này lên trang.

### 3.5. Làm cho bảng chạy tay có thể tự kiểm tra

**Trang:** `L08-2-08`–`L08-2-10`.
**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.

Tôi đã tính lại toàn bộ lượt đầu. Các mục tiêu, sai số và tham số mới trong storyboard đều đúng.

Điểm cần sửa là **đường đi từ một cột sang cột tiếp theo**.

Ở `L08-2-08`, sinh viên chỉ được xem cập nhật tại Mát, nơi gradient theo tham số nhanh bằng 1. Đến `L08-2-10`, hàng tại Nóng đột nhiên có hệ số 2 trong phép cập nhật mà bảng không biểu thị.

Ví dụ ở hàng cuối:

\[
q=2\cdot\tfrac{33}{32}=\tfrac{33}{16},\qquad
\delta=-10-\tfrac{33}{16}=-\tfrac{193}{16}.
\]

\[
\theta_{\mathrm{nh}}'
=\tfrac{33}{32}+\tfrac14
\left(-\tfrac{193}{16}\right)2=-5.
\]

Nếu chỉ nhìn hai cột sai số và tham số mới, sinh viên khó phát hiện mình đã quên hệ số 2.

**Đề xuất bố cục `L08-2-10`:**

- Gộp cột thời gian và mã chuyển thành một cột.
- Thay cột cực đại riêng bằng phép tính ngay trong ô mục tiêu.
- Dùng chỗ trống để thêm cột dự đoán và cột độ thay đổi của tham số.
- Đánh dấu tọa độ được cập nhật bằng chữ đậm, giữ nhất quán với bản hiện tại.
- Trong hàng đầu tiên ở Nóng, cho hiện rõ phép nhân \(\tfrac14\cdot\tfrac54\cdot2=\tfrac58\).

Có thể dùng một dòng công thức chung trên bảng:

\[
\theta_{A_t}\leftarrow\theta_{A_t}+\alpha\,\delta_t\,o_t.
\]

Đây là công thức rút ra từ trường hợp riêng đã học, không cần định nghĩa lại đặc trưng cặp.

#### Sửa cột cuối của bảng

Cột “Mục tiêu của \(\tau_0\)” hiện được tính bằng tham số **trước** cập nhật của hàng đó, trong khi cột ngay bên cạnh ghi tham số **sau** cập nhật.

Ví dụ, hàng cuối ghi tham số mới \((5/8;-5)\) cạnh mục tiêu \(97/32\). Nếu sinh viên thay tham số mới vào công thức, kết quả là \(21/8\).

Hai cách sửa đều hợp lệ:

- Giữ toàn bộ số hiện tại và đổi tiêu đề thành “Mục tiêu \(\tau_0\) trước cập nhật”.
- Tốt hơn về trực giác, đưa cột này sang sau tham số mới, đổi tiêu đề thành “Mục tiêu \(\tau_0\) sau cập nhật” và dùng dãy \(5/2,\ 21/8,\ 97/32,\ 21/8\).

Tôi ưu tiên cách thứ hai vì mỗi hàng cho thấy trực tiếp cập nhật vừa thực hiện đã làm nhãn của cùng một mẫu thay đổi ra sao.

### 3.6. Phân biệt phép thử lặp mẫu với một quỹ đạo tương tác

**Trang:** `L08-2-10`, `L08-2-11`.
**Tiêu chí bị trừ:** Mạch dẫn dắt, Hiểu trực quan thuật toán.

Sau khi vừa chạy một lượt theo đúng thuật toán trực tuyến, sinh viên được yêu cầu dùng lại \(\tau_0\) ba lần liên tiếp từ tham số bằng không.

Đây là phép thử có chủ đích. Chuyển \(\tau_0\) đưa xe từ Mát tới Nóng, nên ba lần lặp nguyên chuyển đó không thể là ba chuyển môi trường liên tiếp của cùng một lượt.

Sửa câu mở đầu `L08-2-11` thành:

> Để tách ảnh hưởng của mục tiêu, dùng lại cùng một mẫu từ mạng khởi tạo bằng không.

Hình nên giữ ba cột hiện tại, thêm một đoạn nối từ mạng tới cả dự đoán lẫn mục tiêu. Ghi điều kiện của phép tính ngay trong khối hiển thị:

\[
\theta_{\mathrm{ch}}=0\leq\theta_{\mathrm{nh}}
\quad\Longrightarrow\quad
y=2+\tfrac12\cdot2\theta_{\mathrm{nh}}
=2+\theta_{\mathrm{nh}}.
\]

Đặt cạnh đó:

\[
q=\theta_{\mathrm{nh}},\qquad y-q=2.
\]

So với hình hiện tại, sinh viên sẽ thấy thêm nguyên nhân hai đường cùng tăng: hệ số chiết khấu \(1/2\) vừa đúng bằng nghịch đảo mức nóng 2 của quan sát kế.

### 3.7. Làm rõ phép đo thứ hai thực sự đo điều gì

**Trang:** `L08-2-12`, `L08-2-13`.
**Tiêu chí bị trừ:** Ý đồ của mạch, Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.

Đây là điểm cần thận trọng nhất về diễn giải kết quả.

Sáu chuyển giống nhau rồi hành động ở Nóng đổi là bằng chứng rất tốt cho hiện tượng **các cập nhật tập trung ở một vùng quan sát làm thay đổi dự đoán ở vùng khác qua tham số chung**.

Nhưng con số sáu chưa phải là một phép đo hệ số tương quan thống kê. Trong một chuỗi mà mọi quan sát đều giống nhau, phương sai thực nghiệm của chính quan sát bằng không.

Cần phân biệt:

- Dữ liệu có tính tập trung theo thời gian, cả sáu mẫu đều đến từ Mát.
- Mạng dùng chung tham số nhanh cho Mát và Nóng.
- Hậu quả đo được là sau sáu cập nhật, quyết định ở Nóng bị đảo.

**Đề xuất thay công thức đóng bằng công thức một bước ở `L08-2-12`:**

\[
y=2+\tfrac12\cdot\tfrac58=\tfrac{37}{16},
\qquad
\theta_{\mathrm{nh}}'
=\theta_{\mathrm{nh}}+\tfrac14
\left(\tfrac{37}{16}-\theta_{\mathrm{nh}}\right).
\]

Nếu giữ công thức đóng, cần cho thấy mỗi bước còn lại \(3/4\) khoảng cách tới mục tiêu và khoảng cách ban đầu là \(37/16-(-5)=117/16\). Với mục tiêu trực quan của trang, công thức một bước đã đủ.

**Đề xuất hình:**

- Phía trên là sáu ô liên tiếp mang cùng ký hiệu Mát, nhanh, thưởng 2, trở về Mát.
- Phía dưới là đường tham số nhanh đi từ \(-5\) qua \(-3{,}17\), \(-1{,}80\), \(-0{,}77\), \(-0{,}001\), \(0{,}58\), \(1{,}01\).
- Đường ngang biểu diễn tham số chậm \(5/8\).
- Tại lần thứ năm và thứ sáu, đặt hai dấu chỉ xuống quyết định ở Nóng.

Hai điểm cuối nên ghi giá trị hành động thực sự:

\[
1{,}15<1{,}25
\quad\longrightarrow\quad
2{,}02>1{,}25.
\]

Dưới hai điểm tương ứng là “Chọn chậm” và “Chọn nhanh”.

Cách vẽ này giúp sinh viên thấy một quyết định sai xuất hiện dù cả sáu mẫu mới đều không chứa Nóng. Đồng thời, nó làm rõ công thức với mục tiêu \(37/16\) còn đúng cho lần cập nhật thứ sáu vì tham số **trước lần đó** mới chỉ bằng khoảng \(0{,}577\).

Nếu tác giả muốn một chỉ báo định lượng về sự tập trung của dữ liệu, có thể ghi “6/6 mẫu ở Mát” ngay trên dải sáu ô. Không nên gọi tỷ lệ này là hệ số tương quan.

### 3.8. Để bảng kết thúc mạch thực sự dẫn sang DQN

**Trang:** `L08-2-13`, `L08-3-01`, `L08-3-05`.
**Tiêu chí bị trừ:** Ý đồ của mạch, Mạch dẫn dắt, Từ lý thuyết đến thuật toán.

Bảng hiện tại có đúng cấu trúc cần thiết, nhưng hai cụm “mẫu liền nhau” và “sáu mẫu ở Mát đổi Nóng” chưa nói đủ cơ chế. Cụm “giữ mục tiêu cố định” cũng thiếu giới hạn thời gian.

Nên giữ hai hàng và thay nội dung theo hướng sau:

- **Mục tiêu di động.** Cùng tham số tạo nhãn và dự đoán. Sai số giữ 2. Cần giữ nhãn trong một chu kỳ.
- **Mẫu liên tiếp tập trung ở Mát.** Sáu cập nhật làm xe chọn nhanh ở Nóng. Cần trộn mẫu cũ và mới.

Có thể bỏ câu đầu “Hai nguồn đã có ở Bài 07” và chuyển ý này vào dòng khóa thứ năm của `L08-2-00` để lấy chỗ cho hai quan hệ nhân quả.

Nên đặt hàng về dữ liệu trước, hàng về mục tiêu sau nếu muốn thứ tự đọc trùng với thứ tự giới thiệu hai cơ chế của DQN tại `L08-3-01` và `L08-3-05`.

Không cần đưa định nghĩa bộ nhớ phát lại hay mạng mục tiêu vào mạch 2.

---

## 4. Kiểm tra trình tự NT-RL-14 theo mười bước

Tôi đối chiếu `storyboard-chung.md`, `ghi-chu.md` và bản storyboard toàn bài có nội dung mạch 2 trùng với tệp được giao. Các nhận xét ngoài mạch 2 dưới đây phục vụ kiểm tra trình tự và ranh giới của bài, không dùng để hạ điểm riêng của mạch 2, trừ những điểm nối trực tiếp với mạch này.

### Bước 1. Bài toán

**Đạt về trình tự, còn thiếu động cơ trên mặt trang.**

`L08-1-05` nêu kích thước quan sát Atari, `L08-1-08` phát biểu bài toán điều khiển, `L08-1-10` đặt câu hỏi trung tâm.

**Điểm trừ — Mạch dẫn dắt, `L08-1-02`, `L08-1-05`, `L08-1-08`.** Mặt trang cho thấy giới hạn của bảng và việc chuyển sang mạng, nhưng chưa nối đầy đủ giới hạn của đặc trưng chọn tay với bộ ba bất ổn còn tồn tại khi dùng mạng.

Nên thay một phần câu dẫn của `L08-1-02` bằng lời nhắc ngắn:

> Xấp xỉ hàm, bootstrap và học khác chính sách vẫn đi cùng nhau.

Không định nghĩa lại bộ ba bất ổn.

`L08-1-10` chỉ có một hộp câu hỏi là đúng ngoại lệ NT11.

### Bước 2. Ví dụ chung

**Đạt.**

`L08-1-06` cho đủ môi trường, hai mức nóng, giá trị tối ưu, bốn chuyển của lượt đầu và kết quả Bài 07. `L08-1-07` chỉ ra giới hạn của đặc trưng bằng dấu của hiệu hai giá trị hành động.

**Điểm trừ — Mạch dẫn dắt, `L08-1-06`, `L08-2-04`.** Quy ước bước học và mạng dùng cho toàn bộ lượt chạy tay xuất hiện rải rác. Nên chốt \(\alpha=1/4\) ngay tại ví dụ chung và nhắc quy ước mạng không tầng ẩn tại `L08-2-04`.

Ở `L08-1-07`, nên làm rõ quy ước phá hòa khi hai trọng số bằng nhau. Kết luận chỉ có hai chính sách tham lam tất định cần cùng một cách phá hòa ở hai trạng thái.

### Bước 3. Ứng dụng thực tế có nguồn

**Đúng vị trí, nguồn chưa hiện đủ trên mặt trang.**

`L08-1-09` có Atari, TD-Gammon và notebook. Tài liệu tham khảo có Mnih và cộng sự (2015), nhưng ngay trên trang ứng dụng sinh viên chưa biết nguồn nào hỗ trợ hàng Atari.

**Điểm trừ — Mạch dẫn dắt, `L08-1-09`.** Thay câu dẫn chung bằng một câu có nguồn, chẳng hạn:

> Mnih và cộng sự (2015) học giá trị hành động từ điểm ảnh Atari.

Nếu cần giữ trần, rút hàng notebook hoặc phần chữ trùng tiêu đề.

### Bước 4. Tính chất của bài toán và lớp hàm

**Đúng vị trí, cần hoàn thiện quan hệ khái niệm.**

`L08-2-01`–`L08-2-07` đi từ mạng Q tới các trường hợp riêng, hàm mất mát và gradient. Nội dung phù hợp để chuẩn bị cho thuật toán.

**Điểm trừ — Mạch dẫn dắt, `L08-2-02`–`L08-2-06`.**

- Chưa chốt vì sao đổi từ mạng có tầng ẩn sang mạng không tầng ẩn.
- Mệnh đề gradient xuất hiện trước ví dụ tính mất mát trên `L08-2-06`.
- Hai khái niệm cốt lõi chưa hoàn tất liên hệ thực tế trên mặt trang.

Có thể sửa ngay bằng các thay đổi tại mục 3.1–3.4.

### Bước 5. Ý tưởng thuật toán và một cập nhật tính tay

**Đạt.**

- Cách làm thô ở `L08-2-08` có một cập nhật cụ thể từ \((0;0)\) đến \((0;1/2)\).
- DQN ở `L08-3-01`–`L08-3-08` giới thiệu hai cơ chế, giải thích điều kiện dùng mẫu cũ và tính một cập nhật trên lô hai mẫu.
- Các cải tiến ở `L08-4-01`, `L08-5-01`–`L08-5-02` đều xuất phát từ một giới hạn cụ thể.

`L08-2-08` nên nói thẳng lý do dùng hàm mất mát:

> Một bước lan truyền ngược cập nhật mạng từ chuyển vừa thu.

Câu này có thể thay phần diễn giải lặp lại tiêu đề.

### Bước 6. Thuật toán và chạy tay hiện dần

**Vòng rút gọn của mạch 2 và vòng đầy đủ của DQN đều đúng thứ tự.**

- `L08-2-09` có thân chính và hai hàm con có tên. `L08-2-10` đứng ngay sau, hiện từng hàng.
- `L08-3-09`–`L08-3-10` là hai trang listing liên tiếp. `L08-3-11`–`L08-3-12` chạy tay và đối chiếu trường hợp riêng.
- `L08-4-02` tô dòng thay đổi, `L08-4-03` so ba bộ tối ưu trên cùng một gradient.

**Điểm trừ — Mạch dẫn dắt, `L08-5-03`–`L08-5-04`.** Cải tiến được giới thiệu là chồng khung, nhưng trang chạy tay chỉ thực hiện cắt phần thưởng. Sinh viên không chạy thử dòng tạo quan sát mới vừa học.

Đề xuất dùng một dải hình nhỏ ở đầu `L08-5-04`, hiện dần thao tác bỏ khung cũ nhất và thêm khung mới vào ba khung còn lại. Giữ ví dụ cắt thưởng của xe đua bên dưới. Dải hình dùng lại chính các khung của `L08-5-02`, không tạo ví dụ tính tay thứ hai.

Đây là chỗ lệch trình tự rõ nhất trong hai vòng cải tiến.

### Bước 7. Cài đặt

**Đạt đối với thuật toán chính.**

`L08-3-13`, `L08-3-14` nằm sau chạy tay, nêu các vấn đề cài đặt và cấu hình. `L08-4-04` có cấu hình bộ tối ưu.

Mạch 2 là vòng rút gọn nên không cần thêm trang cài đặt.

**Điểm trừ — Từ lý thuyết đến thuật toán, `L08-2-09`, `L08-3-13`.** Nên làm rõ sự khác nhau giữa phép chọn đầu ra và phép dừng gradient. `gather` thực hiện việc chọn đầu ra, còn `torch.no_grad()` ngăn tạo đường đạo hàm qua mục tiêu. Đặt cả hai dưới nhãn “dừng gradient ở mục tiêu” dễ gây hiểu sai.

Ở `L08-2-09`, có thể thay câu chú giải hai cờ bằng:

> Kết thúc loại phần bootstrap. Cắt ngắn chỉ dừng lượt.

### Bước 8. Đánh giá

**Mạch 2 đạt yêu cầu của vòng rút gọn. Vòng đầy đủ của DQN còn thiếu một phần đánh giá.**

`L08-2-11`–`L08-2-13` có hai kết quả định lượng và hệ quả đối với thiết kế thuật toán.

`L08-3-15`–`L08-3-19` có chi phí, bằng chứng thực nghiệm, phép thử loại bỏ, bộ ba bất ổn và phản ví dụ hai trạng thái.

**Điểm trừ — Mạch dẫn dắt, `L08-3-15`–`L08-3-19`.** Phần đánh giá chưa tách rõ ba vấn đề:

- Điểm bất động mong muốn và khả năng lớp hàm biểu diễn nghiệm.
- Độ chệch của mục tiêu có phép cực đại.
- Phương sai của cập nhật khi dùng mẫu gần nhau và lô trộn.

Không cần mở thêm một trang lý thuyết. Có thể chỉnh:

- `L08-3-15` dành một dòng cho việc dùng lô để giảm dao động của gradient, với hiệu quả phụ thuộc tương quan mẫu.
- `L08-3-17` nêu rõ DQN không có bảo đảm hội tụ tổng quát tới \(q_*\).
- `L08-6-06` giữ độ chệch dương của phép cực đại như giới hạn mở.

Không đưa các thuật toán của Bài 09 vào.

#### Kiểm tra điều kiện số liệu Atari

`L08-3-16` ghi đúng hai yếu tố quan trọng là \(10^7\) khung huấn luyện và ba bước học, đồng thời xác định đây là điểm lượt trung bình cao nhất qua các lần kiểm định.

Theo [Mnih và cộng sự (2015), Extended Data Table 3](https://web.stanford.edu/class/psych209/Readings/MnihEtAlHassibis15NatureControlDeepRL.pdf#page=12), kiểm định được thực hiện sau mỗi 250.000 khung huấn luyện với 135.000 khung kiểm định. Các lượt của phép thử này không bị giới hạn ở năm phút.

**Điểm trừ — Cân bằng trực giác–chứng minh, `L08-3-16`.** Nên hiện nguồn và điều kiện đo ngắn gọn ngay trên trang. Giữ câu “Bảng không cho độ phân tán”. Không diễn giải điểm cao nhất thành trung bình nhiều lần chạy độc lập hoặc coi hai thiết lập thí nghiệm Atari là đồng nhất.

### Bước 9. Cải tiến

**Cấu trúc chung đạt, có hai điểm nối cần sửa.**

`L08-2-13` mở nhu cầu cho bộ nhớ phát lại và mạng mục tiêu. `L08-4-01` cho thấy gradient lệch mười lần. `L08-5-01` cho thấy hai hướng chuyển động bị đồng nhất trong một khung.

**Điểm trừ — Mạch dẫn dắt, `L08-2-13`, `L08-3-01`, `L08-3-05`.** Cần ghi đầy đủ hai giới hạn và phạm vi tác dụng của biện pháp sửa:

- Rút đều giúp giảm sự tập trung của các mẫu gần nhau. Dữ liệu trong bộ nhớ vẫn do chuỗi tương tác sinh ra, không được bảo đảm độc lập cùng phân phối.
- Mạng mục tiêu giữ nhãn của cùng một mẫu cố định trong một chu kỳ giữa hai lần đồng bộ.

**Điểm trừ — Mạch dẫn dắt, `L08-4-05`, `L08-5-01`.** Trang cuối về bộ tối ưu chưa trực tiếp mở ra vấn đề thiếu thông tin của quan sát. Có thể thay câu cuối bằng:

> Đổi bộ tối ưu vẫn cần quan sát đủ thông tin cho bootstrap.

Trang tiếp theo minh họa quả bóng sẽ trả lời được ngay nhu cầu này.

### Bước 10. Câu hỏi và bài tập

**Đạt.**

- `L08-2-14`, `L08-2-15`: câu hỏi nhanh, bài tập 08.3 không có lời giải trên mặt trang.
- `L08-3-20`, `L08-3-21`: câu hỏi và bài tập DQN.
- `L08-4-06`, `L08-4-07`: câu hỏi và bài tập bộ tối ưu.
- `L08-5-06`, `L08-5-07`, `L08-5-08`: câu hỏi, đề và lời giải bài tổng hợp ở cuối mạch nội dung cuối.

Đặc biệt, `L08-2-15` là một lựa chọn tốt. Nó buộc sinh viên phân biệt giữa mục tiêu di động và phân kỳ. Hai hiện tượng không đồng nghĩa.

**Kết luận về NT-RL-14:** vòng rút gọn trực tuyến và vòng đầy đủ DQN không cần đảo thứ tự listing, chạy tay và cài đặt. Phần cần chỉnh nhiều hơn là quan hệ giữa các bước, phạm vi đánh giá và sự đồng nhất giữa cải tiến được giới thiệu với thao tác được chạy tay.

---

## 5. Kiểm tra khung trình bày khái niệm và các giả thiết

### 5.1. Khái niệm mạng Q

**Trang:** `L08-2-01`–`L08-2-04`.
**Tiêu chí bị trừ:** Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.

- **Định nghĩa:** có, nhưng đang ràng buộc quá chặt vào kiến trúc nhiều đầu ra.
- **Ví dụ:** tốt, có số và hình kiểm tra được.
- **Phi ví dụ:** mạng giá trị trạng thái phù hợp sau khi sửa định nghĩa.
- **Tính chất:** quan hệ trường hợp riêng được nêu rõ, cần sửa nhãn khung ngoài.
- **Liên hệ thực tế:** mới nằm ở phần dành cho người viết.

Có thể thay câu “Ba thuộc tính tách mạng Q khỏi dạng khác” ở `L08-2-03` bằng:

> DQN trên Atari tính giá trị mọi hành động trong một lần.

Câu này có thể tận dụng không gian từ phần diễn giải trùng với hình.

### 5.2. Hàm mất mát TD có dừng gradient

**Trang:** `L08-2-05`–`L08-2-07`.
**Tiêu chí bị trừ:** Mạch dẫn dắt, Cân bằng trực giác–chứng minh.

- Định nghĩa, ví dụ số và phi ví dụ đều có.
- Thứ tự hiện tại đưa tính chất gradient lên trước dòng tính ví dụ.
- Liên hệ thực tế chưa hiện trên mặt trang.
- Phi ví dụ cần nói rõ chỉ bỏ phép dừng gradient và giữ nguyên mọi thành phần còn lại.

Nên cho hiện ví dụ số trước mệnh đề, sau đó đối chiếu hai đường đạo hàm trên cùng một chuyển. Cuối `L08-2-07`, có thể dùng một dòng:

> Khi cài đặt, chỉ lan truyền ngược qua dự đoán.

Tên hàm thư viện cụ thể dành cho `L08-3-13`.

### 5.3. Hai nguồn bất ổn và bộ ba bất ổn

**Trang:** `L08-2-13`, `L08-3-17`.
**Tiêu chí bị trừ:** Ý đồ của mạch, Cân bằng trực giác–chứng minh.

Sinh viên có thể nhầm hai nguồn bất ổn đang được đo với bộ ba bất ổn của Bài 07.

Hai nguồn trong mạch 2 là hai hiện tượng cụ thể có thể quan sát khi học trực tuyến. Bộ ba là tổ hợp các yếu tố làm mất bảo đảm ổn định trong học xấp xỉ khác chính sách.

Nên dùng `L08-2-13` để nêu nhu cầu thiết kế, và `L08-3-17` để đánh giá giới hạn của hai cơ chế DQN. Không cần định nghĩa lại bộ ba.

### 5.4. Các quan hệ trường hợp riêng

**Trang:** `L08-2-04`, `L08-2-06`, `L08-3-12`.

Đây là phần nhìn chung làm tốt.

- `L08-2-04` nối lớp hàm tuyến tính với mạng không tầng ẩn.
- `L08-2-06` nối cập nhật bán gradient tuyến tính với bước gradient trên lô một mẫu.
- `L08-3-12` nêu đủ \(N=|B|=N_{\mathrm{start}}=F=C=1\), cùng lịch khám phá và nguồn ngẫu nhiên.

Nên giữ các điều kiện bổ sung tại `L08-3-12`. Dung lượng bộ nhớ, cỡ lô và chu kỳ đồng bộ cùng bằng 1 chưa đủ để tái hiện từng cập nhật trực tuyến nếu thuật toán vẫn trì hoãn hoặc bỏ qua bước tối ưu.

---

## 6. Mật độ, thuật ngữ và cách diễn đạt trên mặt trang

### 6.1. Mật độ công thức nội dòng

**Trang:** `L08-2-05`, `L08-2-06`, `L08-2-07`, `L08-2-11`, `L08-2-14`, `L08-2-15`.
**Tiêu chí bị trừ:** Trực quan hóa, Liên kết ví dụ–toán.

Số âm tiết ước tính của storyboard đều nằm trong trần tương ứng. Tuy nhiên, số biểu thức nội dòng là một ràng buộc riêng.

Đếm trực tiếp các đoạn KaTeX nội dòng trong phần chữ, loại công thức hiển thị và bảng, cho thấy:

- `L08-2-05` có 6 đoạn.
- `L08-2-06` có 5 đoạn.
- `L08-2-07` có 6 đoạn.
- `L08-2-11` có 7 đoạn.
- `L08-2-14` có 12 đoạn nếu tính cả phương án và lời giải.
- `L08-2-15` có 9 đoạn.

Đây là kiểm tra ở cấp storyboard, chưa phải kết quả chạy `deck_lint.py` trên HTML hoàn chỉnh.

Có thể giảm mà không thu nhỏ chữ:

- `L08-2-05`: bỏ các ký hiệu lặp lại trong câu trực quan, đưa ý nghĩa cờ kết thúc vào nhánh mục tiêu của hình.
- `L08-2-06`: đưa điều kiện trường hợp riêng vào cùng khối công thức với mệnh đề.
- `L08-2-07`: ghi trực tiếp giá trị gradient trên mũi tên, bỏ câu diễn giải trùng hình.
- `L08-2-11`: dùng “dự đoán”, “mục tiêu”, “tham số nhanh” trong phần văn xuôi sau khi đã ghi rõ trên hình.
- `L08-2-14`: trình bày bốn phương án trong một khối toán hiển thị, giữ chữ A–D, rồi dùng khối thứ hai cho lời giải số.
- `L08-2-15`: đặt dữ kiện chung trong một công thức hiển thị và dùng tên tham số bằng lời ở các yêu cầu lặp lại.

Trung vị hiện tại của toàn bộ 66 trang nội dung là 35 theo số đếm storyboard. Vì vậy nên thay câu cũ khi bổ sung giải thích, nhất là các trang gần trần.

### 6.2. Thuật ngữ ở lần dùng đầu

**Trang:** `L08-1-09`, `L08-2-01`, `L08-2-02`, `L08-2-05`, `L08-2-09`.
**Tiêu chí bị trừ:** Hiểu trực quan thuật toán.

- ReLU xuất hiện từ `L08-1-09`, nhưng đến `L08-2-02` sinh viên vẫn chưa được chỉ rõ đây là phép thay giá trị âm bằng 0. Có thể đặt nhãn ngắn cạnh nơ-ron trong hình.
- Tầng ẩn và tầng ra xuất hiện trong hình `L08-2-01`, còn tên tiếng Anh đặt tại `L08-2-02`. Nên thống nhất lần giới thiệu.
- `L08-2-05` dùng chỉ số \(i\) cho mẫu trong lô. Một nhãn “Mẫu thứ \(i\)” ở sơ đồ sẽ giúp phân biệt chỉ số mẫu với thời gian.
- `L08-2-09` nên nói rõ \(K\) là số lượt và \(\varepsilon_k\) là mức khám phá của lượt. Có thể ghi tại dòng chú thích đầu listing.

Các kiến thức Q-learning, bán gradient và đặc trưng cặp chỉ cần nhắc lại đúng chức năng đang dùng.

### 6.3. Những câu nên viết lại

**Trang:** `L08-2-05`, `L08-2-06`, `L08-2-07`, `L08-2-08`, `L08-2-13`, `L08-2-14`.
**Tiêu chí bị trừ:** Mạch dẫn dắt, Hiểu trực quan thuật toán.

Một số câu hiện có dạng cụm ghi nhớ của người soạn. Có thể thay bằng câu tự đủ nghĩa:

- `L08-2-05` — “Cập nhật bán gradient thành hàm mất mát.”
  → “Hàm mất mát TD cho phép học mạng bằng lan truyền ngược.”

- `L08-2-06` — “Đạo hàm \(L_B\), mục tiêu đứng yên.”
  → “Khi lấy đạo hàm, mục tiêu được giữ cố định.”

- `L08-2-07` — “Phi ví dụ: gradient đầy đủ còn hạ \(y\)…”
  → “Bỏ dừng gradient làm thay đổi cả nhánh tạo mục tiêu.”

- `L08-2-08` — “Mỗi chuyển: hai lần tính xuôi, một lần lan truyền ngược.”
  → “Mỗi chuyển thường cần hai lần tính xuôi và một lần lan truyền ngược.”

- `L08-2-13` — “sáu mẫu ở Mát đổi Nóng”
  → “Sáu mẫu ở Mát làm xe chọn nhanh ở Nóng.”

Ngoài ra, `L08-2-07` nên tránh dùng “Phi ví dụ:” như một nhãn khối mới vì nhãn này không thuộc danh sách đã duyệt. Có thể dùng **Nhận xét.** rồi giải thích thuộc tính bị vi phạm.

`L08-2-09` nên dùng tiêu đề “Thuật toán. Q-learning trực tuyến với mạng” để khớp quy ước. Các dấu `[đổi]` chỉ dùng khi biên soạn, khi dựng thì tô dòng thay đổi, không in chữ `[đổi]` lên trang.

### 6.4. Sửa lời giải câu hỏi nhanh

**Trang:** `L08-2-14`.
**Tiêu chí bị trừ:** Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.

Đáp án C và hai con số trong lời giải đều đúng. Tuy nhiên, phần “A nhãn yên” chưa giải thích đúng lỗi dẫn tới đáp án 0. Giữ nhãn bằng 2 sau một bước chỉ cho sai số \(7/4\), tức phương án B.

Đề xuất sau khi sinh viên chọn đáp án, hiện:

\[
q'=\tfrac14,\qquad y'=\tfrac94,\qquad
\delta'=\tfrac94-\tfrac14=2.
\]

> **Lời giải:** C. Giảm bước học vẫn làm mục tiêu và dự đoán tăng bằng nhau.

Có thể chú thích ngắn ngay cạnh phương án sai:

- A giả sử dự đoán đã khớp mục tiêu.
- B giữ mục tiêu cũ.
- D lấy mục tiêu làm sai số.

`L08-2-15` tiếp tục giữ nguyên đề bài, không đưa lời giải lên mặt trang.

---

## 7. Thứ tự ưu tiên chỉnh sửa

Nếu chỉ có một lượt sửa trước khi dựng, nên thực hiện theo thứ tự sau:

1. **`L08-2-00`–`L08-2-04` — Sửa định nghĩa và chốt mạng chạy tay.** Giải quyết mâu thuẫn về đầu ra, tách khả năng biểu diễn khỏi kết quả học.
2. **`L08-2-05`–`L08-2-07` — Vẽ hai nhánh của hàm mất mát.** Làm rõ dừng gradient và nguồn gốc của hai hướng cập nhật.
3. **`L08-2-10` — Sửa bảng chạy tay.** Hiện dự đoán, hệ số mức nóng và thời điểm tính cột cuối.
4. **`L08-2-11`–`L08-2-13` — Tách hai phép thử và nguyên nhân.** Nêu điều kiện của công thức, chỉ ra sự tập trung của dữ liệu và tác động của tham số chung.
5. **`L08-2-14`–`L08-2-15` — Rút gọn lời giải, chỉnh mật độ ký hiệu.** Giữ nguyên mục tiêu kiểm tra của cả hai trang.

Các thay đổi này không yêu cầu thêm trang, ví dụ tính tay hay thuật toán mới.

## 8. Câu hỏi cho tác giả

Không có điểm trừ nào của riêng mạch 2 buộc phải vi phạm một luật cố định mới sửa được.

Có hai điểm ở phạm vi toàn bài cần phân biệt với lỗi nội dung của mạch 2, nên tôi không tính vào điểm:

- **`L08-1-03` — Mục tiêu học tập.** Storyboard chung giữ sáu mục tiêu của ghi chú, trong khi quy định được cung cấp yêu cầu 3–5 dòng. Có thể gộp mục tiêu chạy tay DQN và giải thích việc dùng mẫu cũ thành một dòng trên trang, vẫn giữ đủ sáu năng lực trong ghi chú hay không?
- **`L08-6-02` — Bảng phương pháp.** Bảng đang ở trần 80 âm tiết và chưa có cột bảo đảm riêng. Có thể dùng một dòng bảo đảm chung cho bốn phương pháp rồi rút phần diễn giải lặp trong từng hàng hay không?

Tôi không đề nghị thêm trang cài đặt riêng cho Q-learning trực tuyến, thêm câu dẫn vào trang tiêu đề mạch hoặc đưa lời giải bài 08.3 lên mặt trang.

## 9. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8 — Thấy nhu cầu học đặc trưng và hai nguồn bất ổn, nhưng phải tự đoán lý do trở về mạng không tầng ẩn ở `L08-2-04`. |
| Hiểu trực quan thuật toán | 7,5 | Mốc 7–8 — Kể được thuật toán trực tuyến, còn cần người giảng nối hai nhánh gradient và giải thích hệ số cập nhật ở Nóng tại `L08-2-07`, `L08-2-10`. |
| Mạch dẫn dắt | 7,5 | Mốc 7–8 — Vòng rút gọn đúng thứ tự, nhưng đoạn chuyển từ biểu diễn sang học và từ lượt thực sang phép thử lặp mẫu còn đột ngột ở `L08-2-04`, `L08-2-11`. |
| Trực quan hóa | 8 | Mốc 8 — Các hình mạng, mục tiêu di động và đổi hành động mang ý chính, còn quá trình tạo hàm mất mát ở `L08-2-05` chủ yếu phải đọc bằng công thức. |
| Liên kết ví dụ–toán | 7,5 | Mốc 7–8 — Các số chạy tay đúng, nhưng thiếu đường tính một số thành phần gradient, thời điểm tính mục tiêu và nguồn gốc công thức đóng ở `L08-2-07`, `L08-2-10`, `L08-2-12`. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8 — Có hình và lý do cho phần lớn kết quả chính, còn thiếu điều kiện của phép cực đại và giải thích giới hạn của phép đo sáu mẫu ở `L08-2-11`–`L08-2-12`. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8 — Hàm mất mát dẫn được tới listing và hai phép thử dẫn tới DQN, nhưng quan hệ giữa dừng gradient, chọn đầu ra và thao tác cập nhật ở `L08-2-05`–`L08-2-09` chưa đủ tường minh. |
