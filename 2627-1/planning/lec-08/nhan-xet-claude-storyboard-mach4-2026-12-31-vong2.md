# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Bộ tối ưu thích nghi", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-08/storyboard.md` tại `4813a34` cộng thay đổi chưa commit; 10 trang (L08-4-00, L08-4-07, L08-4-01, L08-4-02, L08-4-03, L08-4-04, L07-3-04, L07-5-02, L08-4-05, L08-4-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach4-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Bộ tối ưu thích nghi", Bài 08: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-4-01). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 4 "Bộ tối ưu thích nghi", Bài 08 (bản sau chỉnh sửa)

## 1. Kể lại như sinh viên

*Phần này chỉ dựa vào mục "Mặt trang" và hình dự kiến của `L08-4-00`–`L08-4-07`.*

### 1.1. Ý đồ của mạch

Ở mạch trước, DQN cập nhật tham số bằng một bước học $\alpha$ dùng chung cho mọi tọa độ. Trên lô hai mẫu ở Nóng, gradient của tọa độ nhanh lớn gấp mười tọa độ chậm, nên bước theo tọa độ nhanh cũng dài gấp mười. Tăng $\alpha$ để tọa độ chậm đi xa hơn thì tọa độ nhanh vẫn đi xa gấp mười. Mạch giới thiệu RMSProp và Adam, hai cách chia bước của từng tọa độ cho độ lớn gradient của chính nó. Sau đó mạch so ba bước trên cùng lô và cho thấy cả ba bộ tối ưu vẫn làm $w$ tăng mãi trên mảnh hai trạng thái.

Có ba chỗ không rút ra được từ trang chiếu:
- Vì sao bước dài gấp mười ở tọa độ nhanh là có hại (`L08-4-00`, `L08-4-01`). Trang tiêu đề khẳng định một bước học chung "không hợp", nhưng không trang nào cho thấy SGD làm sai điều gì trên lô này.
- "SGD" và "bộ tối ưu" là gì (`L08-4-01`). SGD chỉ xuất hiện trong `\text{SGD}` của công thức hiển thị.
- Tên RMSProp nghĩa là gì (`L08-4-02`).

### 1.2. Các phương pháp

**SGD** (`L08-4-01`, dòng 2 của listing `L08-4-03`)
- **Ý tưởng:** nhân gradient với một bước học chung rồi đi ngược chiều gradient.
- **Các bước:** lấy gradient của lô, nhân với $\alpha$, trừ vào tham số.
- **Kết quả trên ví dụ:** tọa độ nhanh đi $\tfrac52$, tọa độ chậm đi $\tfrac14$.
- Em đoán đây là dòng cập nhật của DQN ở mạch trước nhờ chữ "[đổi]" trong listing, nhưng trang không viết lại dòng cũ.

**RMSProp** (`L08-4-02`)
- **Ý tưởng:** mỗi tọa độ giữ một trung bình trượt của bình phương gradient và chia bước của mình cho căn của trung bình đó.
- **Các bước:**
  1. Bắt đầu từ 0.
  2. Trộn phần cũ (hệ số $\rho$) với bình phương gradient mới (hệ số $1-\rho$).
  3. Lấy căn.
  4. Chia gradient của tọa độ cho số vừa lấy căn.
  5. Nhân với $\alpha$, trừ vào tham số.
- **Vì sao giải được vấn đề:** gradient lớn gấp mười thì số chia cũng lớn gấp mười, nên hai tọa độ có bước bằng nhau, cùng $\tfrac12$.
- **Khác SGD:** mỗi tọa độ có số chia riêng.
- **Không rút ra được từ trang chiếu:**
  - Vì sao phải lấy trung bình trượt mà không dùng bình phương gradient hiện tại (`L08-4-02`). Trang chỉ có một bước, nên lịch sử chưa có vai trò gì.
  - $\epsilon_{\mathrm{opt}}$ dùng để làm gì (`L08-4-02`).
  - Câu "Tọa độ có gradient lớn nhận bước ngắn" trái với dòng thay số ngay phía trên, nơi hai bước dài bằng nhau (`L08-4-02`).

**Adam** (`L08-4-03`, `L08-4-04`)
- **Ý tưởng:** như RMSProp, có thêm trung bình trượt $m$ của chính gradient, rồi hiệu chỉnh cả hai trung bình.
- **Các bước:**
  1. Tính gradient của lô.
  2. Cập nhật hai trung bình trượt, một của gradient, một của bình phương gradient.
  3. Chia mỗi trung bình cho một hệ số phụ thuộc số lần đã tối ưu.
  4. Chia trung bình gradient cho căn trung bình bình phương, riêng từng tọa độ.
  5. Nhân với $\alpha$ rồi trừ vào tham số.
  6. Giữ hai trung bình cho lần gọi sau.
- **Rút ra được:**
  - Lý do hiệu chỉnh: hai trung bình bắt đầu từ 0 nên các bước đầu bị kéo về 0.
  - Ở lần đầu, $\hat m=g$ và $\hat\nu=g^2$, nên bước chỉ còn phụ thuộc dấu của gradient.
- **Không rút ra được từ trang chiếu:**
  - Vì sao cần trung bình $m$ của gradient (`L08-4-03`).
  - Vì sao trên cùng lô bước RMSProp dài gấp đôi bước Adam (`L08-4-04`). Hai mũi tên cùng hướng, một dài gấp đôi mũi kia, mà trang không giải thích.
  - "Dòng 2" ở `L08-4-03` là dòng 2 của thủ tục nào, vì cả hai thủ tục đều có dòng 2.
  - Bỏ hiệu chỉnh thì bước "đổi" thế nào (`L08-4-04`). Chỗ này để dành cho bài tập là chấp nhận được.

**Bộ tối ưu trong DQN** (`L08-4-05`)
- Bộ tối ưu không đổi mục tiêu, dữ liệu hay hành vi.
- Trên mảnh hai trạng thái, $\delta=\tfrac34\cdot2w-w=\tfrac12w>0$ nên gradient âm, và bằng quy nạp cả ba bộ tối ưu đều tăng $w$.
- **Không rút ra được từ trang chiếu:**
  - Kết luận này nói gì về bộ ba bất ổn (`L08-4-05`). Trang không nhắc tên bộ ba và bỏ "lớp hàm" khỏi danh sách những gì được giữ nguyên.
  - $w$ và $2w$ là giá trị của trạng thái nào (`L08-4-05`).
  - Ai dùng các bộ tối ưu này trong thực tế (cả mạch). Liên hệ thực tế đã chuyển hết vào ghi chú diễn giả.

### 1.3. Các công thức chính

**Gradient trên lô** (`L08-4-01`): $g=-\tfrac12[1\cdot(2;0)+(-10)\cdot(0;2)]$
- Rút ra được: hai số hạng ứng với $\tau_1$ và $\tau_3$ (nhãn underbrace), $1$ và $-10$ là sai số TD $\delta$ của hai mẫu.
- Không rút ra được từ trang chiếu `L08-4-01`:
  - Vì sao $\delta=(1;-10)$: thưởng 1 cộng $\tfrac12\cdot0$, và thưởng $-10$ ở chuyển kết thúc.
  - Vì sao vector đi kèm là $(2;0)$ và $(0;2)$: ở Nóng, $o=2$ tại hành động đã chọn.
  - Dấu trừ và hệ số $\tfrac12$ chỉ hiểu được sau khi đọc dòng 2 của listing ở `L08-4-03`, tức hai trang sau.

**Bước SGD** $-\alpha g=(\tfrac14;-\tfrac52)$: đủ nghĩa.

**RMSProp**: $\nu_j\leftarrow\rho\nu_j+(1-\rho)g_j^2$, $\theta_j\leftarrow\theta_j-\alpha\,g_j/(\sqrt{\nu_j}+\epsilon_{\mathrm{opt}})$
- (1) là gradient của tọa độ, (2) là "độ lớn trung bình"; $\rho$ là phần giữ lại của giá trị cũ.
- Dòng thay số $\nu=\tfrac14(1;100)$ cho thấy $1-\rho=\tfrac14$ và $\nu$ bắt đầu từ 0.
- Không rút ra được từ trang chiếu `L08-4-02`: $\epsilon_{\mathrm{opt}}$ dùng để làm gì.

**Hiệu chỉnh của Adam**: $\hat m=m/(1-\beta_1^k)$
- Ô Adam ở `L08-4-04` cho thấy phép chia triệt tiêu đúng hệ số $1-\beta_1$, nên ở lần đầu "bù phần bị kéo về 0" có nghĩa cụ thể.
- Với $\hat\nu$, ô bảng chỉ cho kết quả $g^2$, không có bước trung gian.

**Lời giải câu hỏi**: $\hat m/\sqrt{\hat\nu}=g/\lvert g\rvert$: đủ nghĩa.

**Mảnh hai trạng thái**: $\delta=\tfrac34\cdot2w-w$
- Màu xanh cho biết $\tfrac34$ là $\gamma$.
- Không rút ra được từ trang chiếu `L08-4-05`: $2w$ là giá trị của $s_2$ và $w$ là giá trị của $s_1$.

---

## 2. Các đề xuất lần trước: đã làm gì, làm tốt đến đâu

Bản mới tách trang "giới hạn SGD" (`L08-4-01`) khỏi RMSProp (`L08-4-02`). Trang "Cài đặt" cũ được gộp vào listing và ghi chú diễn giả. Đây là thay đổi cấu trúc đúng: trang cũ `L08-4-01` quá tải, nay mỗi trang mang một phần tử mới.

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| 3.1 Phân biệt "bước lệch nhau" với "bước học không phù hợp" | Làm một phần | `L08-4-01` dùng câu gần với đề xuất. Cụm khóa đầu ở `L08-4-00` vẫn là "không hợp"; mục "Câu chuyện" vẫn viết "bước quá dài ở $\theta_{\mathrm{nh}}$". Vấn đề gốc còn nguyên (mục 3.1). |
| 3.2 Sửa dòng "Trực quan." của RMSProp và chú giải (2) | Chưa làm | Câu "Tọa độ có gradient lớn nhận bước ngắn" vẫn trái với dòng thay số trên cùng trang. |
| 3.3 Nguồn gốc các số trên lô | Làm một phần | Đã thêm "ở Nóng" và nhãn $\tau_1$, $\tau_3$ dưới hai số hạng. Chưa có hành động, phần thưởng, lý do của $(2;0)$ và $(0;2)$; chưa có hình hai hàng. |
| 3.4 Lý do của hiệu chỉnh độ chệch | Làm tốt | `L08-4-03` có câu nguyên nhân, `L08-4-04` cho thấy $(1-\beta_1)g/(1-\beta_1)=g$. Còn chữ "dòng 2" mơ hồ. |
| 3.5 Phi ví dụ | Làm một phần | RMSProp có phi ví dụ đúng thuộc tính bị vi phạm ("chia mọi tọa độ cho cùng một số"), nhưng là cụm cụt, không nói hệ quả. Adam có câu "bỏ hiệu chỉnh thì bước Adam đổi", chưa có nhánh hình. |
| 3.6 Trạng thái lưu qua các lần gọi | Làm tốt | Có chú thích "m, ν lưu qua các lần gọi; m = ν = 0 lúc đầu"; dùng $k_{\mathrm{opt}}+1$ nên không tăng bộ đếm hai lần. Chữ ký `BƯỚC-GRADIENT(θ, B, y, α)` chưa cho thấy $m$, $\nu$, $k_{\mathrm{opt}}$ nằm ở đâu (lỗi nhỏ). |
| 4.1 Hình ba mũi tên | Làm một phần | Đã bỏ "vẽ lệch nhau", hiện dần đồng bộ với từng hàng bảng. Chưa ghi cùng tỉ lệ trục, chưa có đường chiếu về trục. Hai mũi tên RMSProp và Adam trùng đường chéo nên đè lên nhau. Chữ "ghi cùng độ dài" trong mô tả hình dễ bị hiểu sai (mục 4). |
| 4.2 Sơ đồ luồng Adam | Chưa làm | Cột phải của `L08-4-03` vẫn là hai dòng chữ. |
| 4.3 Phân biệt RMSProp giản lược với cấu hình Atari | Bỏ trang, chuyển vào ghi chú diễn giả | Sai sót cũ ("Ghi chú:", "Hai cấu hình công bố.") hết, nhưng mặt trang **mất phần liên hệ thực tế** của khung khái niệm và mất lưu ý rằng RMSProp của bài là bản giản lược. Đây là điểm lùi. |
| 4.4 Điều kiện của phản ví dụ, chuỗi dấu | Làm một phần | Có "mục tiêu theo $w$ hiện hành", có $\tfrac34\cdot2w$ nên thấy nguồn gốc của $\tfrac12$, có câu quy nạp. Chưa có chuỗi dấu cho $m$ của Adam. **Mặt trang không còn nhắc bộ ba bất ổn**, một điểm lùi so với bản trước. |
| 4.5 Câu hỏi nhanh | Làm một phần | Đã thêm "bỏ qua $\epsilon_{\mathrm{opt}}$". Lời giải giải thích A, C, D nhưng **không giải thích B**, trái quy ước 1.9 của phần chung. Chưa nối với hàm mất mát của notebook. |
| 4.6 Câu (d) của bài tập | Giữ theo đề nguồn | Chấp nhận được, nhưng (d) vẫn trùng câu hỏi `L08-4-06`. |
| 6.1 Khung khái niệm | Còn thiếu | Chưa có định nghĩa chung "bộ tối ưu thích nghi" (ghi chú §4.1 có sẵn câu này). Tính chất "bước không đổi khi nhân gradient với hằng dương" chỉ nằm trong lời giải câu hỏi. Liên hệ thực tế không còn trên mặt trang. |
| 6.2 Trường hợp riêng đủ ba điều kiện | Làm đúng nội dung | Đủ $\beta_1=0$, bỏ hiệu chỉnh, $\rho=\beta_2$. Câu được viết dạng nhãn "Trường hợp riêng: …", chưa thành câu "RMSProp … là trường hợp riêng của Adam …" như yêu cầu tác giả. |
| 6.3 Tên ở lần dùng đầu | Làm một phần | Các cụm "Giữ nguyên: …" đã thành câu. Chưa có: SGD "hạ gradient ngẫu nhiên (stochastic gradient descent, SGD)" mà phần chung §1.8 hẹn ở `L08-4-01`; nghĩa tiếng Việt của Adam; nghĩa tên RMSProp. Bản mới thêm ba nhãn ngoài danh sách được phép: "Phi ví dụ:", "Trường hợp riêng:", "Quy nạp:". |
| 6.4 Mật độ | Làm một phần | Tách `L08-4-01` là đúng. Số công thức nội dòng ở `L08-4-01` (khoảng 8), `L08-4-06` (khoảng 9) và `L08-4-07` vẫn vượt 4. |
| Mục 8 (sáu hay năm mục tiêu) | Đã giải quyết | Trang mục tiêu có năm dòng (phần chung §1.3). |

---

## 3. Những điểm cần sửa trước khi dựng trang, theo thứ tự ưu tiên

### 3.1. Lý do của mạch chưa đúng với chính ví dụ (`L08-4-00`, `L08-4-01`, `L08-4-04`; Ý đồ của mạch, Cân bằng trực giác–chứng minh)

Lần trước đã nêu vấn đề này, và nó vẫn là chỗ yếu nhất. Ở đây có thể kiểm bằng số. Trên lô $\{\tau_1,\tau_3\}$, cả hai mẫu ở Nóng và có cùng thang đặc trưng ($o=2$). Giữ mục tiêu $(1;-10)$ cố định:

| Sau một bước | Sai số $(\tau_1;\tau_3)$ | $L_B$ |
|---|---|---:|
| Ban đầu | $(1;-10)$ | $25{,}25$ |
| SGD | $(\tfrac12;-5)$ | $6{,}31$ |
| RMSProp | $(0;-9)$ | $20{,}25$ |
| Adam | $(\tfrac12;-9{,}5)$ | $22{,}63$ |

SGD giảm một nửa sai số của cả hai mẫu, còn hai bộ tối ưu thích nghi gần như không học được mẫu $-10$. Một sinh viên chịu tính sẽ thấy cụm khóa "một bước học chung không hợp…" bị chính ví dụ bác bỏ. Gradient lệch mười lần ở đây vì **phần thưởng** lệch mười lần, không phải vì tọa độ nhanh khó học hơn.

Ghi chú có sẵn tính chất đúng để làm lý do: bước của RMSProp và Adam **không đổi khi gradient nhân với một hằng dương**, còn bước SGD đổi theo (§4.1 "Trong thực hành"; bảng ở mục Đọc thêm, cột 3). Lý do này nối được với ba chỗ đã có trên deck: câu hỏi `L08-4-06`, việc DQN dùng cùng siêu tham số cho 49 trò (`L08-3-15`) và việc cắt phần thưởng ở mạch 5 ("cho một bước học chung", bản đồ mạch).

**Đề xuất sửa (thay chữ, không thêm trang):**
- `L08-4-00`: đổi cụm khóa đầu thành "bước SGD tỉ lệ với thang của gradient".
- `L08-4-01`: thay hai câu cuối bằng:
  > "Bộ tối ưu biến $g$ thành bước; hạ gradient ngẫu nhiên (stochastic gradient descent, SGD) nhân $g$ với một $\alpha$ chung."
  > "Gradient gấp đôi thì bước SGD gấp đôi; $\alpha$ phải chỉnh lại theo thang của gradient."

  Hai câu này nêu tên SGD và "bộ tối ưu" ở lần dùng đầu, như phần chung §1.8 đã hẹn.
- `L08-4-04`: giữ "Bước thích nghi khác SGD cả hướng lẫn độ dài". Ở ghi chú diễn giả, nói rõ trên lô này bước thích nghi không giảm $L_B$ nhiều hơn SGD.
- `L08-4-05`: nói rõ lợi ích của bộ tối ưu thích nghi trong DQN được đo bằng thực nghiệm (xem 3.5).
- Mục "Câu chuyện": bỏ "bước quá dài ở $\theta_{\mathrm{nh}}$".

Câu về $L_B$ sau một bước chưa có trong ghi chú. Cần thêm vào ghi chú §4 trước, theo NT3 (xem Câu hỏi cho tác giả).

### 3.2. Hàng RMSProp đã có sẵn lời giải thích cho hiệu chỉnh độ chệch (`L08-4-04`; Hiểu trực quan thuật toán, Liên kết ví dụ–toán)

Sinh viên thấy bước RMSProp $(\tfrac12;-\tfrac12)$ dài gấp đôi bước Adam $(\tfrac14;-\tfrac14)$ mà không biết vì sao. Thực ra hàng RMSProp **chính là Adam với $\beta_1=0$, $\beta_2=\tfrac34$, bỏ hiệu chỉnh**, đúng trường hợp riêng nêu ở `L08-4-03`. Ở đó $\nu=\tfrac14g^2$ bị kéo về 0, nên $\sqrt\nu=\tfrac12\lvert g\rvert$ và bước dài gấp đôi. Hiệu chỉnh chia $\nu$ cho $1-\tfrac34$, trả lại $g^2$ và bước $(\tfrac14;-\tfrac14)$.

Một nhịp hiện dần như vậy gom được ba thứ trên số đã có sẵn: trường hợp riêng, phi ví dụ "bỏ hiệu chỉnh", và tác dụng của hiệu chỉnh. Nó không làm lộ đáp án Bài tập 08.5(c), vì bài tập dùng $\beta_1=0{,}9$ và $\beta_2=0{,}999$.

**Đề xuất:** thay nhịp 4 hiện có bằng:
> "Hàng RMSProp là Adam với $\beta_1=0$, $\beta_2=\tfrac34$, bỏ hiệu chỉnh: $\nu=\tfrac14g^2$ bị kéo về 0 nên bước dài gấp đôi."

Ý "khác SGD cả hướng lẫn độ dài" chuyển thành nhãn ngắn trên hình (cung góc giữa mũi tên SGD và đường chéo, nhãn "khác hướng"), để trang vẫn dưới trần 40.

### 3.3. Dòng "Trực quan." và chú giải của RMSProp (`L08-4-02`; Hiểu trực quan thuật toán, Liên kết ví dụ–toán)

Trang đang ở trần 40, nên các thay đổi dưới đây đều là thay chữ cũ:
- Thay dòng "Trực quan." bằng một câu khớp dòng thay số:
  > "**Trực quan.** Tọa độ nhanh có gradient gấp mười nhưng nhận bước bằng tọa độ chậm."
- Chú giải: "(1) gradient · (2) căn trung bình trượt của $g_j^2$; $\epsilon_{\mathrm{opt}}$ nhỏ, tránh chia cho 0".
- Phi ví dụ: viết thành câu đủ nghĩa, không dùng nhãn ngoài danh sách:
  > "Chia mọi tọa độ cho cùng một số chỉ đổi $\alpha$: bước vẫn cùng hướng SGD."
- Dòng đầu: dùng câu định nghĩa của ghi chú §4.1, kèm nghĩa tên RMSProp ("căn trung bình bình phương", root mean square). Câu này làm luôn định nghĩa chung của khái niệm "bộ tối ưu thích nghi" mà khung NT-RL-19 đòi.

### 3.4. Listing Adam (`L08-4-03`; Từ lý thuyết đến thuật toán, Mạch dẫn dắt)

- Dòng 1 của `adam_step` (trung bình $m$) là bước duy nhất của listing không gắn với tính chất nào đã nêu. Ghi chú cũng không có lý do cho $m$, nên muốn sửa thì phải bổ sung ghi chú trước (xem Câu hỏi cho tác giả). Tối thiểu, câu mở trang nên nói $m$ làm gì: "Adam (adaptive moment estimation, ước lượng mômen thích nghi) thêm trung bình trượt $m$ của $g$ ở tử số."
- "dòng 2 bù phần đó": đổi thành "phép hiệu chỉnh độ chệch (bias correction) bù phần đó". Câu này vừa hết mơ hồ, vừa đưa tên tiếng Anh lên đúng chỗ phần chung §1.8 hẹn.
- "Trường hợp riêng: β1=0, bỏ dòng 2, ρ=β2 cho RMSProp." đổi thành câu như yêu cầu tác giả:
  > "RMSProp với $\rho=\beta_2$ là trường hợp riêng của Adam với $\beta_1=0$, bỏ hiệu chỉnh độ chệch."
- Thêm chú thích ▷ ở `BƯỚC-GRADIENT`: "▷ m, ν, kopt là trạng thái của DQN". Chữ trong `<pre>` không tính vào số đếm.

### 3.5. Trang đánh giá mất liên hệ với bộ ba bất ổn và với thực tế (`L08-4-05`; Mạch dẫn dắt, Cân bằng trực giác–chứng minh)

- Câu đầu bỏ "lớp hàm", trong khi lớp hàm chính là yếu tố xấp xỉ hàm của bộ ba. Trang cũng không kết luận về bộ ba. Đề xuất câu kết:
  > "Bộ tối ưu chỉ đổi bước, nên bộ ba bất ổn còn nguyên."
- Thay câu "Quy nạp: …" (nhãn ngoài danh sách) bằng công thức hiển thị thứ hai (trang mới có một), ghi chuỗi dấu cho cả $m$ của Adam:

  $$w>0\ \Rightarrow\ g<0\ \Rightarrow\ m<0,\ \sqrt\nu>0\ \Rightarrow\ \text{bước}>0\ \Rightarrow\ w_{k+1}>w_k>0$$

  Khi dựng KaTeX, thay "bước" bằng ký hiệu theo NT26.
- Đưa nghĩa của $w$ và $2w$ vào công thức thứ nhất: $\delta=\tB{\tfrac34}\,\hat v(s_2)-\hat v(s_1)=\tfrac34\cdot2w-w$.
- Chỗ trống có được khi bỏ câu quy nạp dùng cho liên hệ thực tế, phần đang chỉ có ở ghi chú diễn giả:
  > "DQN trên Atari dùng một bản RMSProp có thêm trung bình gradient (Mnih và cộng sự 2015); notebook dùng Adam."

  Câu này cũng giữ lưu ý "bản giản lược" của đề xuất 4.3 lần trước.

### 3.6. Lời giải câu hỏi thiếu phương án B (`L08-4-06`; Liên kết ví dụ–toán)

- Thêm vào lời giải: "B: chia cho độ lớn gradient hai lần."
- Nên đổi dữ kiện thành "Hàm mất mát của notebook bỏ hệ số $\tfrac12$, nên $g=(-2;20)$." Như vậy câu hỏi kiểm đúng tính chất "bước không đổi khi gradient nhân hằng dương", là lý do mới của mạch ở mục 3.1.
- Gom bốn phương án vào một khối hiển thị để giảm số công thức nội dòng.

### 3.7. Nguồn gốc các số ở `L08-4-01` (Liên kết ví dụ–toán)

- Dòng dữ kiện: "Ví dụ. Lô $\{\tau_1,\tau_3\}$ ở Nóng: chậm được thưởng 1, nhanh bị $-10$ và kết thúc."
- Đưa $\theta=\theta^-=0$ vào đầu công thức hiển thị thứ nhất. Đổi nhãn underbrace từ $\tau_1$, $\tau_3$ thành $\delta_1\nabla q_1$, $\delta_3\nabla q_3$, để thấy cấu trúc "sai số TD × gradient của dự đoán" trước khi gặp listing.

### 3.8. Sổ sách của storyboard

- Mục "Cụm khái niệm" có đoạn vỡ: "(số ở Bài tập 08.5(c)); , ghi chú diễn giả `L08-4-04`".
- Dòng "Thời lượng" vẫn tính "cài đặt 2" phút, dù trang cài đặt đã bỏ.
- Phần chung §1.7, hàng mạch 4, vẫn ghi công thức trung tâm ở `L08-4-01`; nay nó ở `L08-4-02`.
- Phần chung §1.8 hẹn tên SGD, "bộ tối ưu thích nghi" ở `L08-4-01` và "(bias correction)" ở `L08-4-03`, nhưng mặt trang hai trang đó chưa có.

---

## 4. Góp ý về hình

**`optimizer-steps-deck.svg` ở `L08-4-01`**
- Mô tả "hiện dần từng mũi tên" nhưng trang chỉ có một mũi tên.
- Đề xuất ba nhịp: mũi tên SGD từ gốc tới $(\tfrac14;-\tfrac52)$, rồi đường chiếu ngang nhãn "chậm: 1/4", rồi đường chiếu dọc nhãn "nhanh: −5/2". Hai trục cùng tỉ lệ để thấy chênh mười lần bằng mắt.

**Cùng hình ở `L08-4-04`**
- Mũi tên Adam nằm trọn trong mũi tên RMSProp, nên hai mũi đè lên nhau.
- Đề xuất: Adam nét liền tới $(\tfrac14;-\tfrac14)$. RMSProp vẽ phần nối dài nét đứt từ $(\tfrac14;-\tfrac14)$ tới $(\tfrac12;-\tfrac12)$, nhãn "×2: chệch về 0", hiện cùng nhịp với câu ở mục 3.2.
- Mỗi mũi thích nghi có hai đường chiếu bằng nhau về hai trục.
- Bỏ chữ "ghi cùng độ dài" trong mô tả hình. Hai vector RMSProp và Adam không cùng độ dài; cái bằng nhau là hai tọa độ của mỗi vector.

**Sơ đồ luồng Adam ở `L08-4-03`** (thay cột chữ bên phải, nhãn ≤ 5 âm tiết để không tính vào số đếm)
- $g$ tách hai nhánh.
- Nhánh trên: "trung bình" → ô $m$.
- Nhánh dưới: "bình phương" → "trung bình" → ô $\nu$.
- Cả hai qua "hiệu chỉnh"; nhánh dưới thêm "lấy căn"; hai nhánh gặp nhau ở "chia" → "bước".
- Hai mũi tên vòng từ $m$ và $\nu$ quay lại, nhãn "lần sau".
- Ô "trung bình" của nhánh trên viền mờ, chú thích "RMSProp: bỏ". Như vậy trường hợp riêng được vẽ ra, không chỉ viết bằng chữ.

**Sơ đồ ở `L08-4-05`** (nếu còn chỗ, thay câu đầu)
- Dòng xử lý: $\mathcal D$ → lô → mục tiêu $y$ → $L_B$ → $g$ → **[bộ tối ưu]** → $\theta$.
- Ba thẻ của bộ ba gắn vào các ô không đổi: "khác chính sách" ở $\mathcal D$, "bootstrap" ở $y$, "xấp xỉ hàm" ở $Q_\theta$.
- Chỉ ô bộ tối ưu tô nền đổi (#FFE9A8).

---

## 5. Kiểm trình tự NT-RL-14 theo mười bước

Các bước ngoài mạch 4 được kiểm theo ánh xạ §1.5 và bản đồ mạch của phần chung. Mặt trang các mạch khác không có trong đầu vào.

| Bước | Trang | Đánh giá |
|---|---|---|
| 1 Bài toán | `L08-1-05`, `L08-1-06` | Đạt: quan sát Atari quá lớn cho bảng; Định nghĩa 08.1. |
| 2 Ví dụ chung | `L08-1-07`; dùng lại ở `L08-2-10`, `L08-3-11`, `L08-4-01` | Đạt: xe đua, $\gamma=\tfrac12$, $\alpha=\tfrac14$, mạng không tầng ẩn. Mạch 4 đổi lô nhưng không đổi ví dụ. Mảnh hai trạng thái ở `L08-4-05` là phản ví dụ của Bài 07, dùng lại hợp lệ. |
| 3 Ứng dụng có nguồn | `L08-1-09` | Không kiểm được: phần chung chỉ nói nguồn nằm ở ghi chú diễn giả. Cần bảo đảm "Mnih và cộng sự (2015)" có trên mặt trang. Ở mạch 4, liên hệ thực tế không còn trên mặt trang (**điểm trừ Mạch dẫn dắt**, `L08-4-03`/`L08-4-05`). |
| 4 Tính chất | `L08-2-01`–`L08-2-07` | Đạt. |
| 5 Ý tưởng + một cập nhật tính tay | `L08-4-01`, `L08-4-02` | Đạt với RMSProp. Listing lại là Adam, chỉ có một câu ý tưởng ở đầu `L08-4-03`; phần riêng của Adam ($m$) không có lý do (**điểm trừ Mạch dẫn dắt**: chuyển từ RMSProp sang Adam thiếu lý do). |
| 6 Listing, ngay sau là chạy tay hiện dần | `L08-4-03` → `L08-4-04` | Đạt: dòng đổi được tô, mỗi hàng bảng một nhịp kèm mũi tên của nó, cột SGD để so. |
| 7 Cài đặt | chú thích ▷ và ghi chú diễn giả `L08-4-03` | Đạt với vòng rút gọn (luật không đòi trang cài đặt cho cải tiến). |
| 8 Đánh giá | `L08-4-05` | Đạt về vị trí, có số. Mất kết luận về bộ ba bất ổn (**điểm trừ Mạch dẫn dắt**). Ở cấp bài: chệch dương của phép cực đại đã có dòng "Lưu ý:" ở `L08-6-06` theo phần chung §1.4, đúng ranh giới với Bài 09. |
| 9 Cải tiến | mạch 4, mạch 5 | Đạt vòng rút gọn: giới hạn có số → ý tưởng → chỗ đổi → chạy tay trên cùng dữ liệu → kết quả. Giới hạn có số của mạch 4 chưa thật sự là giới hạn (mục 3.1). Lời chuyển 4 → 5 không có trên `L08-4-05`, phải đặt ở `L08-5-01`. |
| 10 Câu hỏi, bài tập | `L08-4-06`, `L08-4-07`; bài tổng hợp có lời giải ở `L08-5-07`, `L08-5-08` | Đạt về vị trí. Lời giải câu hỏi thiếu phương án B; câu (d) của bài tập trùng câu hỏi. |

**Ranh giới và giả thiết:**
- Mạch 4 chỉ nhắc lại phản ví dụ của Bài 07, không định nghĩa lại.
- Không lấn sang DQN kép, dueling hay phát lại ưu tiên.
- Không khẳng định bộ tối ưu đem lại bảo đảm hội tụ.
- Chỉ cần thêm câu "lợi ích là thực nghiệm" (mục 3.5) để giả thiết "DQN không có bảo đảm hội tụ tổng quát" hiện rõ cả ở mạch này.

**Mật độ:**
- `L08-4-02`, `L08-4-03`, `L08-4-06` đều ở trần 40. Mọi đề xuất trên là thay chữ, và người dựng cần đo lại bằng `deck_lint.py`.
- Số công thức nội dòng ở `L08-4-01`, `L08-4-06`, `L08-4-07` còn vượt 4. Có thể gom dữ kiện vào khối hiển thị.

---

## 6. Câu hỏi cho tác giả

Không điểm trừ nào ở trên cần trái luật cố định mới sửa được. Có ba điểm cần tác giả quyết định:

1. **Ghi chú là nguồn duy nhất (NT3).**
   - Lý do mới của mạch ở mục 3.1 cần thêm vào ghi chú §4 một câu: trên lô $\{\tau_1,\tau_3\}$, bước thích nghi không giảm $L_B$ nhiều hơn SGD; lợi ích của nó là bất biến theo thang gradient và được đo bằng thực nghiệm.
   - Lý do của trung bình $m$ trong Adam (mục 3.4) hiện ghi chú chưa có.

   Tác giả có muốn bổ sung ghi chú trước khi sửa storyboard không?
2. **Nhãn "Phi ví dụ".** Khung khái niệm của tác giả đòi phi ví dụ, nhưng "Phi ví dụ:" không có trong danh sách nhãn được phép. Có thêm nhãn này vào danh sách, hay phi ví dụ luôn viết thành câu không nhãn như đề xuất ở mục 3.3?
3. **Số mạch cải tiến.** Luật viết "tiếp theo một mạch 'cải tiến'", còn storyboard có hai mạch cải tiến (mạch 4, 5). Tác giả đọc luật là "ít nhất một mạch" phải không? Tôi không trừ điểm vì chỗ này.

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: `L08-4-01` cho thấy một $\alpha$ chung không chỉnh riêng được từng tọa độ, nhưng điều đó có hại chỉ được khẳng định ở `L08-4-00`; chính lô ví dụ cho SGD giảm $L_B$ nhiều nhất, nên Kể lại chưa đầy đủ. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: nay đã có lý do của hiệu chỉnh độ chệch, nhưng trung bình $m$ của Adam chỉ có công thức và bước RMSProp dài gấp đôi Adam ở `L08-4-04` chưa được giải thích. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: thứ tự vòng rút gọn đúng, nhưng còn hai chỗ chuyển thiếu lý do (RMSProp sang Adam ở `L08-4-03`; `L08-4-05` không nối về bộ ba bất ổn) và liên hệ thực tế đã rời mặt trang. |
| Trực quan hóa | 8 | Mốc 8: hình ba mũi tên mang ý chính và hiện dần cùng bảng, nhưng luồng Adam (`L08-4-03`) và chuỗi dấu (`L08-4-05`) vẫn viết bằng chữ, hai mũi tên thích nghi đè lên nhau. |
| Liên kết ví dụ–toán | 8 | Mốc 8: công thức RMSProp có nhãn và dòng thay số, $\tfrac12$ ở `L08-4-05` đã có nguồn gốc, còn $\epsilon_{\mathrm{opt}}$ và nguồn gốc của $\delta$, $(2;0)$, $(0;2)$ ở `L08-4-01` chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: mỗi kết quả có dòng tính hoặc câu quy nạp, nhưng dòng "Trực quan." của RMSProp trái với số trên cùng trang và tính chất bất biến theo thang chỉ nằm trong lời giải câu hỏi. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: dòng đổi của `BƯỚC-GRADIENT`, dòng hiệu chỉnh và trạng thái lưu qua các lần gọi đều gắn với một tính chất đã nêu; riêng dòng trung bình $m$ của `adam_step` không gắn với tính chất nào. |
