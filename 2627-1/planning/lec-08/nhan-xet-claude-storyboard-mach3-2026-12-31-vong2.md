# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "DQN: bộ nhớ phát lại và mạng mục tiêu", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-08/storyboard.md` tại `4813a34` cộng thay đổi chưa commit; 26 trang (L08-3-00, L08-3-21, L08-2-12, L08-2-13, L08-3-01, L08-3-02, L08-3-12, L08-3-14, L08-3-10, L08-2-11, L08-3-05, L08-3-06, L08-3-16, L08-3-07, L08-3-13, L08-3-03, L08-3-04, L08-3-08, L08-3-09, L08-3-11, L08-5-03, L08-3-15, L08-3-17, L08-3-18, L08-3-19, L08-3-20).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach3-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "DQN: bộ nhớ phát lại và mạng mục tiêu", Bài 08: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-2-12). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã kiểm lại các số chính bằng phân số: $-\tfrac{111}{64}$, dãy $2,\tfrac32,\tfrac98$, $(\tfrac14;\tfrac14)$, ba hàng chạy tay tới $(\tfrac38;-\tfrac{129}{64})$ và $\tfrac{79}{32}$, $\kappa_2=\tfrac{39}{32}$, $\kappa_4=\tfrac{687}{512}$, $\theta^-=(\tfrac14;\tfrac{11}{16})$ của Bài tập 08.4, và 20 ô của bảng phép thử loại bỏ. Mọi số đều khớp ghi chú. Dưới đây là báo cáo.

---

# Rà soát storyboard mạch 3 (bản sửa): DQN, bộ nhớ phát lại và mạng mục tiêu

Phạm vi: 22 trang `L08-3-00`–`L08-3-21`. Đối chiếu với `nhan-xet-truoc.md` (bản Codex, điểm 8 / 8 / 7,5 / 8 / 8 / 8 / 8), `storyboard-chung.md` và ghi chú §2.4–§3.4, Bài tập 08.4.

## 1. Kể lại như sinh viên

*Em chỉ đọc mục "Mặt trang" và mô tả hình.*

### 1.1 Ý đồ của mạch

Q-learning trực tuyến với mạng có hai chỗ bất ổn. Các chuyển liền nhau kéo tham số về một vùng, và mục tiêu đổi theo chính mạng đang học. Mạch này thêm hai cơ chế. Bộ nhớ phát lại rút đều một lô từ các chuyển cũ. Mạng mục tiêu giữ nhãn đứng yên trong một chu kỳ. Ghép hai cơ chế được DQN. Mạch chạy DQN trên lượt 1 của xe đua, rồi xem cấu hình và kết quả Atari. Cuối mạch chỉ ra DQN vẫn có thể phân kỳ.

Chỗ chưa kể được:
- Vì sao *ngay lúc này* cần bộ nhớ. `L08-3-01` không có câu nối, nên hiện tượng "sáu chuyển ở Mát đổi hành động ở Nóng" chỉ còn trong trí nhớ về mạch 2: **không rút ra được từ trang chiếu** `L08-3-01`.
- Vì sao phải hỏi "mẫu cũ có dùng được không" (mẫu do tham số cũ chọn hành động): **không rút ra được từ trang chiếu** `L08-3-03`.

### 1.2 Các phương pháp

**Bộ nhớ phát lại, rút đều (`L08-3-01`, `L08-3-02`).**
- *Ý tưởng:* giữ $N$ chuyển gần nhất, mỗi bước học rút đều một lô, để lô không chỉ gồm vài chuyển vừa xảy ra.
- *Các bước:* ghi chuyển mới vào bộ nhớ. Nếu đầy, ghi đè chuyển cũ nhất. Chọn ngẫu nhiên các vị trí khác nhau, mọi lô có xác suất như nhau (sáu lô, mỗi lô $\tfrac16$). Học trên lô đó.
- *Vì sao giải được:* ở `L08-3-02`, lô rút đều chứa mẫu Quá nhiệt của lượt trước, kéo $\theta_{\mathrm{nh}}$ xuống $-\tfrac{111}{64}$, và xe ở Nóng chọn lại chậm. Quy tắc luôn lấy hai chuyển mới nhất không làm được việc đó.
- *Khác trước:* trước đây mỗi chuyển được dùng một lần, đúng thứ tự thời gian.
- *Chưa kể được:*
  - Ba trong sáu lô vẫn có hai chuyển liền nhau, vậy lô có độc lập không. Trang có số $3/6$ nhưng không nói lô **không** độc lập cùng phân phối: **không rút ra được từ trang chiếu** `L08-3-01`.
  - $\theta=(\tfrac58;\tfrac{33}{32})$ lấy từ đâu: **không rút ra được từ trang chiếu** `L08-3-02`.

**Dùng lại mẫu cũ (`L08-3-03`, `L08-3-04`).**
- *Ý tưởng:* biết quan sát và hành động thì phần còn lại do môi trường sinh, nên kỳ vọng của mục tiêu không phụ thuộc mạng cũ nào đã chọn hành động.
- *Các bước của lập luận:* khi ghi, hành động có trước kết quả. Khi rút, chỉ nhìn vị trí. Nên mục tiêu chỉ là hàm của phần tiếp nối.
- *Khác trước:* không cần tỉ số lấy mẫu quan trọng như Q-learning khác chính sách dạng khác.
- *Chưa kể được:*
  - $\theta^-$ là gì ở `L08-3-03`: nó được định nghĩa hai trang sau. **Không rút ra được từ trang chiếu** `L08-3-03`.
  - Bước "Kỳ vọng" dùng giả thiết nào. Vì sao không cần tỉ số. Vì sao mẫu ghi trước lần **đồng bộ** gần nhất chỉ còn gần đúng, khi "đồng bộ" chưa được định nghĩa. **Không rút ra được từ trang chiếu** `L08-3-04`.

**Mạng mục tiêu (`L08-3-05`, `L08-3-06`).**
- *Ý tưởng:* tính phần bootstrap bằng một bản sao đứng yên, chép lại mỗi $C$ bước tối ưu.
- *Các bước:* chép $\theta$ sang $\theta^-$. Giữ $\theta^-$ khi $\theta$ học. Đủ $C$ bước thì chép lại.
- *Vì sao giải được:* hình hai ô ở `L08-3-06` cho thấy sai số giữ $2$ khi học trực tuyến, giảm $2,\tfrac32,\tfrac98$ khi giữ nhãn, mỗi bước còn $\tfrac34$ khoảng cách.
- *Khác trước:* với $C=1$ thì không có mạng mục tiêu.
- *Chưa kể được:* "bản sao cập nhật giữa chu kỳ" là gì và sai thuộc tính nào: **không rút ra được từ trang chiếu** `L08-3-06`.

**Mục tiêu DQN với hai cờ (`L08-3-07`).**
- Em kể được: thưởng, cộng giá trị tốt nhất ở quan sát kế theo mạng mục tiêu, nhân $\gamma$, và tắt phần đó khi lượt thật sự kết thúc. Hết giờ thì không tắt.
- *Chưa kể được:* cờ cắt ngắn làm đổi con số nào. Cả hai dòng thay số ($\theta^-=0$ và $Z=1$) cho cùng kết quả dù dùng mặt nạ nào: **không rút ra được từ trang chiếu** `L08-3-07`.

**DQN (`L08-3-08`–`L08-3-12`).**
- *Ý tưởng:* như Q-learning trực tuyến, nhưng lô rút từ bộ nhớ và mục tiêu tính bằng $\theta^-$.
- *Các bước:*
  1. Khởi tạo mạng, chép sang mạng mục tiêu, bộ nhớ rỗng.
  2. Chọn hành động ε-tham lam, nhận kết quả, lưu mẫu sáu thành phần.
  3. Lượt kết thúc hay hết giờ thì bắt đầu lượt mới.
  4. Đủ mẫu và đúng nhịp thì rút lô, tính mục tiêu bằng mạng mục tiêu, bước gradient, tăng bộ đếm tối ưu, kiểm đồng bộ.
- Bảng chạy tay giờ có cột $\theta^-$ trước bước, nên em thấy lần đồng bộ ở $t=3$ làm mục tiêu của $\tau_0$ đổi từ $2$ thành $\tfrac{79}{32}$ ở $t=4$. Đây là chỗ đã sửa tốt.
- Trường hợp riêng: bộ nhớ một ô, đồng bộ mỗi bước cho lại Q-learning trực tuyến.
- *Chưa kể được:*
  - Vì sao phải chờ $N_{\mathrm{start}}$ mẫu: **không rút ra được từ trang chiếu** `L08-3-09`.
  - Vì sao DQN chỉ đưa $\theta_{\mathrm{nh}}$ về $-\tfrac{129}{64}$ còn cách làm thô về $-5$. Vì sao cả hai vẫn chọn chậm ở hai trạng thái. **Không rút ra được từ trang chiếu** `L08-3-11`.
  - Vì sao hệ quả đúng (trước mỗi bước $\theta^-=\theta$): **không rút ra được từ trang chiếu** `L08-3-12`.

**Cài đặt và cấu hình Atari (`L08-3-13`, `L08-3-14`).**
- Em kể được bốn việc dễ sai và hai nhịp: khoảng $1{,}25\cdot10^7$ bước tối ưu, khoảng $1\,250$ lần đồng bộ, mỗi mẫu được rút trung bình 8 lần.
- *Chưa kể được:* làm sai mỗi việc thì hậu quả là gì: **không rút ra được từ trang chiếu** `L08-3-13`.

**Đánh giá thực nghiệm (`L08-3-15`, `L08-3-16`).**
- Em kể được chi phí, kết quả 43/49 trò, và việc bỏ bộ nhớ làm điểm giảm nhiều hơn bỏ mạng mục tiêu ở bốn trò, trừ Seaquest.
- *Chưa kể được:*
  - Số liệu của ai: **không rút ra được từ trang chiếu** `L08-3-15`, `L08-3-16`.
  - "Ba bước học" nghĩa là ba giá trị $\alpha$ hay ba lần cập nhật. "$10^7$ khung" là khung thô hay bước môi trường. **Không rút ra được từ trang chiếu** `L08-3-16`.

**Giới hạn (`L08-3-17`–`L08-3-20`).**
- Em kể được: DQN có đủ ba yếu tố. Trên mảnh hai trạng thái, trong chu kỳ $w$ tiến về nhãn $2\gamma w^-$. Đồng bộ đưa nhãn lên theo $w$, nên mỗi chu kỳ $w$ nhân hệ số lớn hơn 1.
- *Chưa kể được:*
  - Mảnh hai trạng thái từ đâu ra, và vì sao một bài toán *dự đoán* $\hat v$ nói được điều gì về DQN: **không rút ra được từ trang chiếu** `L08-3-18`.
  - Hàng $(\tfrac98)^C$ của bảng nghĩa là gì: **không rút ra được từ trang chiếu** `L08-3-19`.
  - Câu "DQN không có bảo đảm hội tụ tổng quát" chỉ có ở dòng khóa `L08-3-00`, không có trên trang nội dung nào.

### 1.3 Các công thức chính

- **Bước trên lô trộn (`L08-3-02`).** $\tfrac{97}{32}$ là mục tiêu, $\tfrac{33}{32}$ là dự đoán, hiệu $2$. $-10-\tfrac{33}{16}$ là sai số của mẫu Quá nhiệt.
  - Không giải thích được hệ số $\tfrac18$ ($=\alpha/\lvert B\rvert$).
  - Không giải thích được vì sao $\tfrac{193}{16}$ thành $\tfrac{193}{8}$: thừa số $o=2$ của gradient bị ẩn.
  - **Không rút ra được từ trang chiếu** `L08-3-02`.
- **Kỳ vọng trên mẫu cũ (`L08-3-03`).** Vế trái là mục tiêu trung bình khi biết $(o,a)$. Vế phải là trung bình theo môi trường: thưởng, cộng phần tương lai đã chiết khấu, bị tắt khi kết thúc. Em kể được, trừ nghĩa của $\theta^-$.
- **$2-\theta'_{\mathrm{nh}}=(1-\tfrac14)(2-\theta_{\mathrm{nh}})$ (`L08-3-06`).** Khoảng cách tới nhãn cố định còn ba phần tư sau mỗi bước. Em kể được.
- **$y_i$ của DQN (`L08-3-07`).** (1) thưởng, (2) mặt nạ kết thúc, (3) cực đại theo $\theta^-$. Em kể đủ, kèm hai dòng thay số.
- **Bước trên lô $\{\tau_0,\tau_1\}$ (`L08-3-08`).** $\tfrac14$ là $\alpha$, $\tfrac12$ là trung bình hai mẫu, $2$ và $1$ là hai sai số. Vì sao $(0;1)$ đi với $\tau_0$ và $(2;0)$ đi với $\tau_1$: **không rút ra được từ trang chiếu** `L08-3-08`.
- **Hai nhịp Atari (`L08-3-14`).** $T/F$ cho số bước tối ưu, chia tiếp cho $C$ ra số lần đồng bộ, $\lvert B\rvert/F$ là số lần rút mỗi mẫu. Em kể được.
- **$\kappa_C$ (`L08-3-18`, `L08-3-19`).** (1) $2\gamma$ là hệ số của nhãn. Nhãn (2) "phần chưa khớp" quá mơ hồ: chưa khớp cái gì, vì sao có thừa số $2\gamma-1$. Phải đọc dòng hồi quy ở `L08-3-19` mới hiểu là "phần khoảng cách tới nhãn còn lại sau $C$ bước". $\kappa_C-1>0$ thì em kể được.

## 2. Đề xuất của nhận xét trước đã làm đến đâu

| Đề xuất trước | Trang | Trạng thái | Nhận xét |
|---|---|---|---|
| Năm cụm khóa đúng phạm vi | 3-00 | Đã làm, tốt | Đúng nguyên văn, cụm cuối nêu giới hạn |
| Câu nối nêu nhu cầu bộ nhớ | 3-01 | **Chưa làm** | Trang không có câu nối; cụm khái niệm ghi "câu nối `L08-3-01`" nhưng mặt trang không có |
| Câu nối "trộn mẫu vẫn để mục tiêu đổi" | 3-05 | Đã làm, tốt | |
| Nhóm ba lô liền nhau trên hình | 3-01 | Làm một nửa | Có câu "Ba trong sáu lô…", hình chưa tách nhóm; thiếu câu "không độc lập cùng phân phối" |
| Phi ví dụ là *quy tắc* lấy hai mẫu mới nhất | 3-02 | Đã làm, tốt | |
| Giải thích thứ tự bộ nhớ ở 3-02 | 3-02 | Đã làm | Chú thích "xếp từ cũ nhất tới mới nhất" và "của lượt trước" |
| Mệnh đề có đủ giả thiết, phân biệt kỳ vọng với từng mẫu | 3-03 | Đã làm, tốt | "Kỳ vọng không chứa hành vi; từng $y_i$ vẫn ngẫu nhiên" |
| Giới thiệu $\theta^-$ trước khi dùng ở 3-03 | 3-03 | **Chưa làm** | Vẫn dùng trước định nghĩa, và 3-04 thêm "đồng bộ" chưa định nghĩa |
| Lưu ý "gần đúng với mẫu ghi trước đồng bộ" | 3-04 | Đã làm (đặt ở 3-04 thay vì 3-11) | Vị trí được, nhưng thiếu lý do |
| Sơ đồ ý tưởng chứng minh | 3-04 | Chưa làm | Vẫn là danh sách chữ |
| Hình hai ô trực tuyến và giữ nhãn | 3-06 | Đã làm, tốt | `fixed-vs-moving-deck.svg`, số đúng |
| Phi ví dụ của mạng mục tiêu | 3-06 | Đổi hướng | Thay "khác kiến trúc" bằng "bản sao cập nhật giữa chu kỳ": lệch ghi chú và lệch cụm khái niệm của chính storyboard |
| Nhãn hai vector gradient, hai đường vào trên hình vòng | 3-08 | Chưa làm | |
| $\lvert B\rvert\le N_{\mathrm{start}}\le N$, câu "các dòng tô" | 3-09 | Đã làm | |
| Cột $\theta^-$ trước bước, dòng $\tfrac{79}{32}$ | 3-11 | Đã làm, rất tốt | Đây là sửa đổi có giá trị nhất |
| Hệ quả đủ điều kiện | 3-12 | Đã làm | Nhưng dòng "vì" bị bỏ hẳn |
| Tách `gather` khỏi `torch.no_grad()` | 3-13 | Đã làm | |
| Cột hậu quả, hình hai cờ, phi ví dụ $1-\max(Z,U)$ | 3-13 | Chưa làm | |
| "Khoảng" cho số bước tối ưu, số lần đồng bộ | 3-14 | Đã làm | |
| Chủ ngữ, nhóm so sánh ở kết quả 43/49 | 3-15 | Chưa làm | |
| Nguồn, "ba mức tốc độ học", tô ô | 3-16 | Chưa làm | Điều kiện đo thì đã có |
| Điểm bất động, không bảo đảm hội tụ, chệch–phương sai | 3-15, 3-17 | **Chưa làm** | Bước 8 vẫn thiếu |
| Câu nối và nhãn hình mảnh hai trạng thái | 3-18 | Làm một nửa | Hình có nhãn $2\gamma w^-$, "Trực quan." đã sửa; câu nối và "$w^-=w_0$" chưa có |
| Đổi tên hàng bảng, câu kết chứng minh | 3-19 | Một nửa | Có câu kết; hàng $(\tfrac98)^C$ chưa có tên |
| Dữ kiện câu hỏi trong công thức hiển thị | 3-20 | Đã làm | |
| Chạy tay chồng khung ở mạch 5 | 5-04 | Đã làm (theo bảng §1.5) | |
| Tên tiếng Anh *importance sampling ratio* | 3-04 | Chưa làm | |
| Nhãn "Phi ví dụ:" không thuộc danh sách | 3-02, 3-06 | Chưa làm | |
| Trần 4 ký hiệu nội dòng | nhiều trang | Chưa làm | Xem mục 5.3 |

Tóm lại, khoảng một nửa đề xuất đã được làm. Các sửa ở cụm chạy tay (`L08-3-09`–`L08-3-12`) và hình `L08-3-06` là tốt nhất. Ba chỗ nặng nhất vẫn còn:
- $\theta^-$ và "đồng bộ" được dùng trước khi định nghĩa.
- Bước 8 thiếu đánh giá hội tụ.
- Nguồn Atari không có trên mặt trang.

## 3. Trình tự NT-RL-14 theo mười bước

| Bước | Vị trí | Đánh giá |
|---|---|---|
| 1 Bài toán | `L08-1-05`, `L08-1-06` | Đạt (theo bảng §1.5) |
| 2 Ví dụ | `L08-1-07` | Đạt; mạng không tầng ẩn là trường hợp riêng, nêu ở `L08-2-04`, `L08-2-06` |
| 3 Ứng dụng có nguồn | `L08-1-09` | Vị trí đạt; nguồn chỉ ở ghi chú diễn giả. Ở mạch 3, các trang số liệu Atari (`L08-3-14`–`L08-3-16`) không ghi Mnih và cộng sự (2015) |
| 4 Tính chất | `L08-2-01`–`L08-2-07`; cách làm thô `L08-2-08`–`L08-2-13` đo hai nguồn bất ổn bằng số | Đạt |
| 5 Ý tưởng + một cập nhật tính tay | `L08-3-01`–`L08-3-08` | Đạt về thứ tự (3-08 ngay trước listing). **Điểm trừ Mạch dẫn dắt:** tính chất 3-03/3-04 dùng $\theta^-$, $y_i$ theo $\theta^-$ và "đồng bộ" trước khi chúng được định nghĩa ở 3-05, 3-07 |
| 6 Listing → chạy tay hiện dần | `L08-3-09`, `L08-3-10` → `L08-3-11` | Đạt tốt; không trang nào chen giữa |
| 7 Cài đặt | `L08-3-13`, `L08-3-14` | Đạt; không có khối mã |
| 8 Đánh giá | `L08-3-15`–`L08-3-19` | **Thiếu, điểm trừ Mạch dẫn dắt:** có chi phí, kết quả, phép thử loại bỏ, phản ví dụ. Thiếu điểm bất động và điều kiện hội tụ (Nhận xét 08.17: định lý của Bài 06–07 không áp, đích $q_*$ không được bảo đảm). Thiếu chệch–phương sai (lô liền nhau ít thông tin hơn lô độc lập; nhãn theo $\theta^-$ trễ) |
| 9 Cải tiến | mạch 4 (4-01 có số $g=(-1;10)$), mạch 5 (5-04 nay chạy tay chồng khung) | Đạt theo vòng rút gọn |
| 10 Câu hỏi, bài tập | `L08-3-20`, `L08-3-21`; bài tổng hợp có lời giải ở `L08-5-07`, `L08-5-08` | Đạt |

## 4. Góp ý chi tiết

### 4.1 Đổi chỗ cụm "mẫu cũ" ra sau mục tiêu DQN, thêm câu nối cho 3-01

**Tiêu chí bị trừ: Mạch dẫn dắt, Ý đồ của mạch.** Trang `L08-3-01`, `L08-3-03`, `L08-3-04`, `L08-3-07`.

`L08-3-03` dùng $\theta^-$ và mục tiêu $y_i$ có $\theta^-$, nhưng $\theta^-$ được định nghĩa ở `L08-3-05` và $y_i$ ở `L08-3-07`. `L08-3-04` dùng "lần đồng bộ", định nghĩa ở `L08-3-05`. Cách sửa không tốn trang: xếp lại thành
`3-01 → 3-02 → 3-05 → 3-06 → 3-07 → 3-03 → 3-04 → 3-08`.

- Cả bảy trang vẫn đứng trước listing (`y-tuong`/`tinh-chat`), nên `order_check` không đổi kết quả.
- Câu nối của 3-05 ("Trộn mẫu vẫn để mục tiêu đổi theo mạng") vẫn đi ngay sau 3-02.
- Trang mẫu cũ có câu nối tự nhiên: "Mẫu trong bộ nhớ do tham số cũ chọn hành động." (≈ 11 âm tiết). Để vừa trần, rút giả thiết thứ hai thành "$A_i$ chỉ dựa vào lịch sử và ngẫu nhiên riêng" và bỏ "Markov" thừa (Markov đã có ở Định nghĩa 08.1, ghi "như bài toán").
- Đổi lại, khung khái niệm của bộ nhớ bị tách: tính chất đứng sau mạng mục tiêu. Điều này chấp nhận được, vì Mệnh đề 08.9 cần cả hai cơ chế.
- Mã trang đổi theo vị trí mới.

Câu nối cho `L08-3-01`, theo đề xuất trước: "Sáu chuyển ở Mát đã đổi hành động ở Nóng." (≈ 10 âm tiết). Bù bằng cách bỏ chữ "Định nghĩa." lặp với tiêu đề, hoặc rút nhãn hình.

### 4.2 `L08-3-01`: lô không độc lập cùng phân phối

**Tiêu chí bị trừ: Trực quan hóa, Ý đồ của mạch.** Ghi chú yêu cầu ghi rõ bộ nhớ không tạo dữ liệu độc lập cùng phân phối, nhưng trang chưa có câu này.
- **Hình:** sáu lô xếp hai hàng. Hàng trên là ba lô liền nhau $\{\tau_0,\tau_1\},\{\tau_1,\tau_2\},\{\tau_2,\tau_3\}$, viền đứt màu cam, nhãn "liền nhau". Hàng dưới là ba lô còn lại, viền liền. Bên phải hai hàng ghi "$\tfrac36$" và "$\tfrac36$". Mỗi lô vẫn ghi $\tfrac16$.
- **Câu kết thay câu hiện tại:** "Nửa số lô vẫn liền nhau: lô không độc lập cùng phân phối."
- Định nghĩa thêm "khác nhau": "chọn đều $\lvert B\rvert$ vị trí khác nhau", cho khớp `RÚT-LÔ` ở `L08-3-10`.

### 4.3 `L08-3-02`: hiện thừa số $o$ trong bước

**Tiêu chí bị trừ: Liên kết ví dụ–toán.** Dòng $\tfrac18(2-\tfrac{193}{8})$ ẩn cả $\alpha/\lvert B\rvert$ lẫn thừa số $o=2$.
- Viết dòng ba thành $\theta_{\mathrm{nh}}\leftarrow\tfrac{33}{32}+\tfrac14\cdot\tfrac12\bigl(2\cdot\underbrace{1}_{o}-\tfrac{193}{16}\cdot\underbrace{2}_{o}\bigr)$, cùng dạng với `L08-3-08`. Chữ trong công thức hiển thị không tính vào số đếm.
- Câu "Cùng $\theta=(\tfrac58;\tfrac{33}{32})$" thêm "sau bước $t=2$ của cách làm thô".
- Sửa cụm cụt: "Nóng về chậm" → "ở Nóng, mạng chọn lại chậm". "Nóng vẫn nhanh" → "ở Nóng, mạng vẫn chọn nhanh".
- Trang đã ≈ 40 trước khi cộng nhãn hình dài. Phải rút nhãn hình về ≤ 5 âm tiết ("lô rút đều", "hai mẫu mới nhất"), nếu không trang vượt trần.

### 4.4 `L08-3-04`: nói rõ giả thiết nào dùng ở bước nào, thêm một ví dụ

**Tiêu chí bị trừ: Cân bằng trực giác–chứng minh, Trực quan hóa.**
- Mục "Kỳ vọng" thêm "khi biết $\theta^-$": "Biết $\theta^-$, $y_i$ chỉ là hàm của phần tiếp nối."
- "Không cần tỉ số lấy mẫu quan trọng (importance sampling ratio): $A_i$ là đối số, phép cực đại tính phần sau."
- Dòng cuối thêm lý do: "Mẫu ghi trước lần đồng bộ gần nhất đã góp vào $\theta^-$: kết luận chỉ gần đúng."
- **Hình thay danh sách** (trần còn 40 khi có hình):
  - Trái: hai khối "θ cũ" và "θ mới" cùng trỏ vào ô "(Mát, nhanh)".
  - Giữa: một khối "môi trường $p(\cdot\mid o,a)$" sinh "(R, O′, Z)".
  - Phải: khối "nhãn theo θ⁻".
  - Ba mũi tên hiện dần, ứng ba bước "ghi", "rút", "kỳ vọng".
  - Chú thích dưới hình: "$\tau_2$ thu khi $\theta=(\tfrac58;\tfrac12)$; khi rút lại, nhãn tính theo $\theta^-$ hiện hành" (lấy từ ghi chú §3.1). Đây là trực giác trên ví dụ chung mà trang đang thiếu.

### 4.5 `L08-3-06`: phi ví dụ cho đúng ghi chú, bỏ nhãn "Phi ví dụ:"

**Tiêu chí bị trừ: Mạch dẫn dắt.** "Bản sao cập nhật giữa chu kỳ" mơ hồ: cập nhật bằng gradient, hay đồng bộ sớm? Nó cũng lệch Ví dụ 08.9 và lệch dòng cụm khái niệm của chính storyboard ("phi ví dụ (mạng khác kiến trúc)").
- Đề xuất: "Mạng nhỏ hơn dùng tính mục tiêu không là mạng mục tiêu: không gán được $\theta^-\leftarrow\theta$." Câu này vi phạm đúng thuộc tính "cùng kiến trúc".
- Câu mở "Ví dụ. $\tau_0$ ba lần, …" → "Ví dụ. Dùng $\tau_0$ ba lần liền, $\theta^-=(0;0)$ giữ yên."

### 4.6 `L08-3-07` và `L08-3-13`: cho cờ cắt ngắn một phi ví dụ trên mặt trang

**Tiêu chí bị trừ: Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán.** Khung khái niệm của "mục tiêu DQN với hai cờ" chưa có phi ví dụ trên mặt trang. Hai dòng thay số ở 3-07 không phân biệt được hai mặt nạ.
- `L08-3-13`, đổi cột "Trong mã" thành "Nếu sai", và đưa tên hàm vào ô "Việc" dạng `code`:
  - "mục tiêu nhân $1-Z$ (`terminated`)": nếu sai, "$1-\max(Z,U)$ đặt 0 cho quan sát chưa kết thúc";
  - "lưu $O'$ trước khi đặt lại": nếu sai, "nhãn dùng quan sát đầu lượt mới";
  - "`gather`": nếu sai, "gradient vào mọi hành động";
  - "`torch.no_grad()`": nếu sai, "gradient đi qua mục tiêu, không còn bán gradient".

  Mọi ý đều lấy từ Nhận xét 08.14, không lộ đáp số của Bài tập 08.4(b).
- **Hình tùy chọn** (nếu đổi bảng thành hình): một biểu tượng "lượt dừng" tách hai nhánh. Nhánh "Quá nhiệt, $Z=1$": giữ $-10$, phần tương lai gạch bỏ. Nhánh "hết giờ ở Nóng, $U=1$": mũi tên từ $O'=\mathrm N$ tới "θ⁻" vẫn còn. Cả hai nhánh nối về "đầu lượt mới".
- `L08-3-07`: đổi $Z$, $U$ trong dòng "Trực quan." thành chữ ("Cờ kết thúc tắt bootstrap, cờ cắt ngắn thì không"), và bỏ câu mở "Lượt dừng vì kết thúc hay hết giờ." để bù chữ. Cách này cũng giảm ký hiệu nội dòng (mục 5.3).

### 4.7 `L08-3-08`, `L08-3-09`: gắn vector với ô, gắn điều kiện chờ với lý do

**Tiêu chí bị trừ: Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán, Hiểu trực quan thuật toán.**
- Công thức 3-08: $2\,\underbrace{(0;1)}_{\mathrm M,\ \mathrm{nh}}+1\,\underbrace{(2;0)}_{\mathrm N,\ \mathrm{ch}}$. Gradient của mạng không tầng ẩn là "$o$ đặt vào ô của hành động đã làm", đã có ở `L08-2-06`, nên ghi thêm "(như mạch 2)" trong chú giải.
- Hình `dqn-training-loop.svg`: trong vòng tối ưu, tách hai đường từ lô:
  - "(O, A) → θ → dự đoán";
  - "(R, O′, Z) → θ⁻ → nhãn".

  Hai đường gặp nhau ở "δ", và chỉ mũi tên từ δ về θ mang chữ "gradient". Cửa vào vòng tối ưu ghi "đủ $N_{\mathrm{start}}$, mỗi $F$ bước".
- `L08-3-09`: câu dưới listing thêm lý do chờ, theo Nhận xét 08.14: "Chờ $N_{\mathrm{start}}$ mẫu để lô đầu không chỉ gồm vài bước đầu." Bù chữ bằng cách đưa $\lvert B\rvert\le N_{\mathrm{start}}\le N$ vào dòng chú thích ▷ của listing.
- Dấu `[đổi]` còn sót: dòng 1 ($\theta^-\leftarrow\theta$, $\mathcal D\leftarrow\varnothing$, $k_{\mathrm{opt}}\leftarrow0$) và phần "$k_{\mathrm{opt}}\leftarrow k_{\mathrm{opt}}+1$" của dòng 2.4.3 cũng là thay đổi so với Q-HỌC-TRỰC-TUYẾN, nên cũng phải tô.

### 4.8 `L08-3-11`, `L08-3-12`: một câu "vì" cho mỗi kết quả

**Tiêu chí bị trừ: Cân bằng trực giác–chứng minh, Hiểu trực quan thuật toán.**
- 3-11: thay "Mỗi hàng: một bước môi trường, lô đã rút." (cụm cụt) bằng "Mẫu kết thúc chỉ chiếm nửa lô, nên $\theta_{\mathrm{nh}}$ không về $-5$ trong một bước" (Ví dụ 08.11). Câu "Cả DQN và cách làm thô … chọn chậm ở hai trạng thái" thêm ": mạng không tầng ẩn vẫn không cho $\pi_*$". Câu này chặn ngộ nhận rằng DQN sửa được giới hạn biểu diễn.
- Có thể vẽ mũi tên cong "đồng bộ" từ ô $\theta$ sau bước của hàng $t=3$ sang ô $\theta^-$ của hàng $t=4$, hiện cùng fragment 3.
- 3-12: thay câu mở bằng dòng lý do của chứng minh: "Vì $N=1$, lô là chuyển vừa thu; vì $C=1$, trước mỗi bước $\theta^-=\theta$." Câu trong hộp nên mở bằng "Q-learning trực tuyến là trường hợp riêng của DQN khi …", đúng yêu cầu dùng chữ "trường hợp riêng" trong câu chứ không chỉ ở tiêu đề.

### 4.9 `L08-3-14`–`L08-3-17`: nguồn, điều kiện đo, và bước 8 còn thiếu

**Tiêu chí bị trừ: Mạch dẫn dắt (lệch bước 8), Cân bằng trực giác–chứng minh.**
- **Nguồn:** 3-14 thêm "(Mnih và cộng sự 2015)" vào câu mở. 3-15: "DQN, cùng kiến trúc và siêu tham số, hơn phương pháp học tăng cường tốt nhất trước đó ở 43/49 trò (Mnih và cộng sự 2015)". 3-16 mở bằng "Mnih và cộng sự (2015): năm trò, $10^7$ bước môi trường, mỗi cấu hình thử ba giá trị bước học". Đơn vị "khung" theo ghi chú Ví dụ 08.12 là bước môi trường. Nên viết rõ, vì 3-14 vừa nói "một bước gồm 4 khung thô". Trang 3-16 còn chỗ (64/80).
- 3-16: tô nền ô thấp hơn giữa "Chỉ bộ nhớ" và "Chỉ mạng mục tiêu" ở từng hàng, viền riêng hàng Seaquest. Đổi "hại hơn" thành "làm điểm giảm nhiều hơn". Thêm "lần kiểm định (chạy riêng, không cập nhật)" ở lần dùng đầu.
- **Điểm bất động, hội tụ:** đổi tiêu đề 3-17 thành "Hội tụ: bộ ba bất ổn trong DQN" (trần 50) và thêm: "Định lý hội tụ của bảng không áp; ổn định của DQN chỉ có bằng chứng thực nghiệm." (Nhận xét 08.17). Câu mở nên là "Nhắc lại: đủ ba yếu tố thì có thể phân kỳ (Bài 07)." Theo `storyboard-chung.md`, số hiệu bài trước chỉ được lên mặt trang trong dòng "Nhắc lại:".
- **Chệch–phương sai:** dùng một dòng kết quả có sẵn của ghi chú (Đọc thêm, "Cỡ mẫu hiệu dụng"): "Bốn mẫu liền nhau chỉ đáng khoảng một mẫu độc lập." Đặt ở 3-15 thay câu mở "Cần hai bộ tham số và một bộ nhớ." (ý này đã có trong bảng). Phía chệch thì đã có ở 3-04 (gần đúng với mẫu cũ) và 3-06 (nhãn trễ tới $C$ bước). Một cụm "nhãn theo $\theta^-$ trễ tối đa $C$ bước" ở chú thích hình 3-05 là đủ.

### 4.10 `L08-3-18`–`L08-3-19`: câu nối, nghĩa của (2), tên hàng bảng

**Tiêu chí bị trừ: Mạch dẫn dắt, Liên kết ví dụ–toán, Trực quan hóa.**
- 3-18 mở bằng "Nhắc lại: mảnh hai trạng thái của Bài 07 phân kỳ khi $\gamma>\tfrac12$." Câu này nói rõ đây là bài toán dự đoán, vì nguy cơ không do điều khiển gây ra.
- Để vừa trần, đưa "$0<\alpha<1$, $w_0\ne0$, $w^-=w_0$" vào công thức hiển thị thứ hai: trang được 2 công thức hiển thị, chữ trong đó không tính.
- Chú giải (2): "phần khoảng cách tới nhãn còn lại sau $C$ bước".
- "Trực quan.": "Trong chu kỳ, $w$ đuổi nhãn đứng yên; đồng bộ đẩy nhãn lên theo $w$." Câu này cụ thể hơn "vòng phản hồi", một cụm chưa được giải thích trên trang.
- **Hình đề xuất cho 3-18, thay hình nút hiện có hoặc đặt bên dưới nó:**
  - Trục ngang là cập nhật 0–2 của chu kỳ đầu.
  - Đường nhãn tím nằm ngang ở $\tfrac32$.
  - Đường $w$ xanh đi $1\to\tfrac98\to\tfrac{39}{32}$, tiến về $\tfrac32$.
  - Tại mốc đồng bộ, đường nhãn nhảy lên $2\gamma\cdot\tfrac{39}{32}=\tfrac{117}{64}$ (vạch đứt, không vẽ tiếp $w$ để giữ đáp án câu hỏi 3-20).
  - Đường xám mảnh "không mạng mục tiêu": $1\to\tfrac98\to\tfrac{81}{64}$.
- 3-19: hàng $(\tfrac98)^C$ đổi tên thành "không mạng mục tiêu" và hàng $\kappa_C$ thành "có mạng mục tiêu". Tiêu đề cột là "cùng $C$ cập nhật". Bỏ câu "$C=1$: không có mạng mục tiêu." vì hàng đã nói. Mục 3 "**Dấu:**" là cụm cụt, nên viết "**Dấu:** hai thừa số đều dương khi $\gamma>\tfrac12$."

### 4.11 `L08-3-21`: giữ chữ "Giả sử" của ghi chú

**Tiêu chí bị trừ: Mạch dẫn dắt (câu có bối cảnh).** Câu (b) "Lượt bị cắt ngắn ngay sau $\tau_2$" mâu thuẫn với lô $\{\tau_0,\tau_3\}$ ở câu (a): nếu lượt dừng sau $\tau_2$ thì không có $\tau_3$. Ghi chú viết "Giả sử …". Đề nghị viết "Giả sử, khác (a), lượt bị cắt ngắn ngay sau $\tau_2$: $U=1$, $Z=0$."

## 5. Khung khái niệm, văn phong, mật độ

### 5.1 Khung định nghĩa → ví dụ → phi ví dụ → tính chất → thực tế
- **Bộ nhớ phát lại:** đủ. Còn thiếu câu "không độc lập cùng phân phối" (4.2).
- **Mạng mục tiêu:** đủ, nhưng phi ví dụ phải sửa (4.5). Liên hệ thực tế $C=10^4$ ở 3-14 thiếu nguồn.
- **Mục tiêu DQN với hai cờ:** thiếu phi ví dụ trên mặt trang (4.6).
- **Trường hợp riêng:** mạng không tầng ẩn ↔ Bài 07 đã nêu ở mạch 2. $C=1$ có ở 3-06 và 3-19. Hệ quả 08.13 ở 3-12 cần chữ "trường hợp riêng" trong câu (4.8).

### 5.2 Văn phong
- **Nhãn ngoài danh sách cho phép:** "Phi ví dụ:" (3-02, 3-06). "Ví dụ:" có dấu hai chấm ở 3-02, trong khi nhãn được phép là "Ví dụ.". Viết lại thành câu hoàn chỉnh.
- **Cụm cụt:** 3-02 "Nóng về chậm", "Nóng vẫn nhanh". 3-04 "Khi rút: theo vị trí, không theo nội dung." 3-06 "$\tau_0$ ba lần". 3-11 "Mỗi hàng: …". 3-15 "49 trò: hơn … ở 43". 3-16 "ba bước học". 3-19 "Dấu:".
- **Tên chưa giải thích ở lần dùng đầu:** "đồng bộ" ở 3-04 (sửa bằng 4.1). "tỉ số lấy mẫu quan trọng" thiếu tên tiếng Anh. "mảnh hai trạng thái", "vòng phản hồi" ở 3-18. "lần kiểm định" ở 3-16. "khung thô" ở 3-14 (đề nghị "khung ảnh gốc của trò chơi").
- "(Bài 07)" ở 3-17 đứng ngoài dòng "Nhắc lại:", trái quy ước của chính `storyboard-chung.md`.

### 5.3 Mật độ

Đếm mỗi khối `$…$` ngoài bảng và `<pre>` là một ký hiệu, các trang sau vượt trần 4 ký hiệu nội dòng:

| Trang | Số ký hiệu | Cách sửa trong luật |
|---|---|---|
| 3-03 | 5 | đổi chỗ (4.1) làm $\theta^-$ không cần giải thích lại; "$p$ cố định" viết "động lực không đổi" |
| 3-05 | 6 | gộp ba quy tắc vào một công thức hiển thị (trang chưa có công thức hiển thị nào) |
| 3-07 | 6 | 4.6: $Z$, $U$ trong "Trực quan." và $\theta^-$ trong chú giải viết bằng chữ |
| 3-18 | 6 | 4.10: giả thiết vào công thức hiển thị thứ hai |
| 3-19 | ≥ 6 | gộp "$w=w^-$, $w_C=\kappa_C w^-$" vào công thức hiển thị của mục 2; trang đang có 2 công thức hiển thị nên phải gộp hai dòng hiện có thành một khối `aligned` |
| 3-20 | 5 | bốn phương án là danh sách đáp án; nếu bộ đếm tính chúng thì đưa $\kappa_2$ trong lời giải về chữ ("hệ số hai bước") |
| 3-21 | ≫ 4 | phần (a) viết "Lập bảng như trang chạy tay"; dữ kiện còn lại đã có trong công thức hiển thị |

Trang 3-02 (≈ 40 trước khi cộng nhãn hình), 3-04 (≈ 50/50), 3-20 (≈ 40/40) đã ở trần. Mọi đề xuất ở trên đều **thay** chữ hiện có, không thêm trang. Deck vẫn 72/72.

## 6. Thứ tự ưu tiên

1. **Sửa hiểu sai và trình tự:** đổi chỗ cụm mẫu cũ (4.1). Câu "không độc lập cùng phân phối" (4.2). Bước 8: không bảo đảm hội tụ, cỡ mẫu hiệu dụng (4.9). Nguồn Mnih và cộng sự (2015) trên 3-14–3-16. "Giả sử" ở 3-21.
2. **Giúp sinh viên tự chạy:** hiện thừa số $o$ (4.3, 4.7). Câu "vì" ở 3-11, 3-12 (4.8). Lý do chờ $N_{\mathrm{start}}$. Dấu `[đổi]` còn sót.
3. **Trực quan:** hình 3-01 nhóm lô, sơ đồ 3-04, hai đường vào ở 3-08, hình chu kỳ 3-18, tên hàng bảng 3-19.
4. **Văn phong và mật độ:** mục 5.2, 5.3.

## 7. Câu hỏi cho tác giả

Các điểm sau không tính vào điểm.

- **TB25 và mảnh hai trạng thái (`L08-3-18`–`L08-3-20`).** Phản ví dụ dùng $\gamma=\tfrac34$, một cách tham số hóa thứ hai, có tính tay đủ cả chu kỳ. Nó không dựng trên ví dụ chung nên không thuộc quyết định "phản chứng trên ví dụ chung". Báo cáo này xem nó là ngoại lệ do chính tác giả yêu cầu ("mạng mục tiêu không cứu phản ví dụ hai trạng thái"). Tác giả có muốn ghi ngoại lệ này vào quy ước để các vòng rà sau chấm thống nhất không?
- **Nhãn "Phi ví dụ".** Khung khái niệm NT-RL-19 bắt buộc có phi ví dụ, nhưng danh sách nhãn không có "Phi ví dụ.". Báo cáo đề xuất viết thành câu. Tác giả có muốn thêm nhãn này vào danh sách để phi ví dụ dễ nhận ra trên mọi deck không?
- **Chệch–phương sai của bước 8.** Ghi chú (nguồn duy nhất) không có phân tích chệch–phương sai riêng cho DQN, chỉ có "cỡ mẫu hiệu dụng" ở Đọc thêm và Nhận xét 08.17. Báo cáo đề xuất dùng hai chỗ đó. Nếu tác giả muốn một phân tích đủ hơn thì phải bổ sung ghi chú trước.

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: dòng khóa và câu nối 3-05 đã cho thấy vì sao cần từng cơ chế, nhưng 3-01 không có câu nối và 3-03 không nói vì sao mẫu cũ đáng ngờ, nên phải nhớ mạch 2. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8: các bước DQN khớp listing và bảng chạy tay có cột $\theta^-$, nhưng lý do chờ $N_{\mathrm{start}}$ và vì sao $\theta_{\mathrm{nh}}$ chỉ về $-\tfrac{129}{64}$ (3-09, 3-11) vẫn không có trên trang. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: 3-03/3-04 dùng $\theta^-$, $y_i$ và "đồng bộ" trước định nghĩa, 3-01 và 3-18 thiếu câu nối, bước 8 thiếu điểm bất động, hội tụ và chệch–phương sai. |
| Trực quan hóa | 8 | Mốc 8: hình 3-06 mới mang đúng ý chính, nhưng quá trình ở 3-04, đường dự đoán và nhãn ở 3-08, và sự tăng của $w$ qua chu kỳ ở 3-19 vẫn chỉ có chữ hoặc bảng. |
| Liên kết ví dụ–toán | 8 | Mốc 8: $y_i$, $\tfrac{79}{32}$, $\kappa_2$ có dòng thay số, nhưng thừa số $o$ ở 3-02 và 3-08, số hạng (2) "phần chưa khớp" của $\kappa_C$ và tác dụng của $U$ chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: Mệnh đề 08.16 có cả trực giác và chứng minh, nhưng Hệ quả 08.13 mất dòng "vì" và Mệnh đề 08.9 chưa có trực giác trên ví dụ xe đua. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: bộ nhớ, mục tiêu theo $\theta^-$, đồng bộ và đặt lại theo hai cờ đều gắn với một tính chất, còn điều kiện $\lvert\mathcal D\rvert\ge N_{\mathrm{start}}$, $t\bmod F=0$ thì chưa gắn với lý do nào. |
