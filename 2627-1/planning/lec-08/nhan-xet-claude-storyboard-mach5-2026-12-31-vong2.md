# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Tiền xử lý quan sát Atari", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-08/storyboard.md` tại `4813a34` cộng thay đổi chưa commit; 9 trang (L08-5-00, L08-5-08, L08-5-01, L08-5-02, L08-5-04, L08-5-03, L08-5-05, L08-5-06, L08-5-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach5-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 5 "Tiền xử lý quan sát Atari", Bài 08: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-5-01). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 5 "Tiền xử lý quan sát Atari", Bài 08 (bản sau chỉnh sửa)

## 1. Kể lại như sinh viên

*Phần này chỉ dựa vào mục "Mặt trang" và mô tả hình dự kiến của `L08-5-00`–`L08-5-08`.*

### 1.1. Ý đồ của mạch

Ở Atari, mạng Q chỉ nhìn một khung ảnh. Hai trạng thái có quả bóng ở cùng một ô nhưng bay theo hai hướng thì cho cùng một khung, nên mạng trả cùng một vector giá trị cho cả hai. Mạch này chồng bốn khung gần nhất theo thứ tự để mạng thấy được hướng bay, đưa phép chồng đó vào DQN, rồi chỉ ra rằng phép cắt phần thưởng đi kèm có thể đổi chính sách tối ưu.

Em biết hai trạng thái nhận cùng một vector, nhưng **không rút ra được từ trang chiếu** vì sao điều đó gây hại: trang không nói hai trạng thái cần hai hành động khác nhau (`L08-5-01`). Câu "Kỳ vọng mục tiêu có thể phụ thuộc hành vi đã ghi mẫu" thì em không nối được với bộ nhớ phát lại hay với mẫu cũ (`L08-5-01`). Vì sao DQN phải cắt phần thưởng thì em chỉ biết ở `L08-5-05`, tức là sau khi đã gặp `clip_reward` trong listing và trong lượt chạy tay.

### 1.2. Các phương pháp

**Chồng khung hình (`L08-5-02`, `L08-5-04`)**
- **Ý tưởng:** đưa vào mạng một dãy khung gần nhất xếp theo thời gian, thay cho một khung.
- **Cách làm:**
  - giữ bốn khung mới nhất, khung cũ nhất đứng đầu;
  - khi có khung mới thì bỏ khung cũ nhất và thêm khung mới vào cuối;
  - đưa cả chồng vào mạng.
- **Ví dụ:** chồng có bóng ở hàng 2, 3, 4, 5. Khung mới có bóng ở hàng 6, nên chồng mới là 3, 4, 5, 6.
- **Vì sao giải được vấn đề:** thứ tự vị trí của bóng cho biết hướng bay. Hai hướng bay cho hai chồng khác nhau, nên mạng có thể trả hai vector khác nhau.
- **Khác cách trước:** cách trước là một khung, tức chồng có $L=1$. Ảnh trung bình của bốn khung thì không dùng được, vì hai dãy ngược thứ tự cho cùng một ảnh.

Hai chỗ **không rút ra được từ trang chiếu** (`L08-5-02`): $x_t$ là khung thô hay khung đã xử lý, và $L$ là gì ngoài con số 4. Câu "Chồng khung không bảo đảm Markov" chỉ được khẳng định mà không có lý do, nên em không tự giải thích được.

**DQN với tiền xử lý Atari (`L08-5-03`)**
- **Ý tưởng:** giữ nguyên DQN, chỉ đổi đầu vào thành chồng khung và lưu phần thưởng đã cắt.
- **Các bước em đọc được:**
  1. đầu lượt, lấy khung đầu và tạo chồng khung;
  2. chọn hành động ε-tham lam theo chồng;
  3. giữ hành động trong bốn khung thô;
  4. lấy cực đại hai khung thô cuối, vì có vật chỉ hiện ở khung chẵn hay khung lẻ;
  5. giữ độ sáng, thu về 84×84 để bớt số đầu vào;
  6. dịch chồng khung;
  7. lưu mẫu với phần thưởng đã qua `clip_reward`;
  8. khi lượt kết thúc thì tạo chồng mới, còn không thì đi tiếp với chồng mới.

Những chỗ **không rút ra được từ trang chiếu** (`L08-5-03`):
- "Chồng khung của lượt mới" là gì khi mới có một khung (bốn bản của khung đầu hay gì khác).
- `clip_reward` làm gì. Quy tắc cắt không có trên trang nào; em chỉ đoán được từ ví dụ 2, 1, 2, −10 thành 1, 1, 1, −1 ở `L08-5-04`.
- Dòng nào mới, dòng nào giữ nguyên. Dòng `2.1b` và dòng "giữ A trong 4 khung thô" không có nhãn [đổi].
- Ba mũi tên của $[32,4,84,84]\to[32,\lvert\mathcal A\rvert]\to[32]$ nghĩa là gì.
- Bước mặc định "$Z=1$ khi mất mạng chơi" ở `L08-5-05` nằm ở dòng nào của listing.

**Cắt phần thưởng (`L08-5-04`, `L08-5-05`)**
- **Ý tưởng:** đưa phần thưởng của mọi trò về cùng thang để dùng chung một bước học.
- **Cách làm (theo ví dụ):** thưởng dương thành 1, thưởng âm thành −1.
- **Hệ quả trên xe đua:** ở Mát, chậm và nhanh cùng có giá trị 2, nên "luôn chậm" cũng tối ưu cho bài toán đã cắt. Theo phần thưởng gốc, "luôn chậm" kém $\tfrac32$ ở Mát.
- **Khác cách trước:** bài toán được học đã đổi, còn khi đánh giá vẫn dùng điểm gốc.

Hai chỗ **không rút ra được từ trang chiếu**:
- Thưởng bằng 0 được xử lý thế nào, và chỉ phần thưởng bị cắt hay cả mục tiêu bị cắt. Phi ví dụ không có trên mặt trang (`L08-5-03`–`L08-5-05`).
- Đặt $Z=1$ khi mất mạng chơi làm gì với mục tiêu (`L08-5-05`). Em còn đọc "mạng" thành mạng nơ-ron.

**Bài tổng hợp (`L08-5-07`, `L08-5-08`):** một bước DQN trên lô hai mẫu với thưởng đã cắt, so với khi không cắt, rồi kiểm mạng mục tiêu trên mảnh hai trạng thái. Em đi theo được dòng cập nhật $\theta_{\mathrm{nh}}$. Nguồn gốc của $\tfrac{33}{16}$, $\tfrac{177}{64}$, $\tfrac32$, $\tfrac9{16}$ và của $w$ thì **không rút ra được từ trang chiếu** (`L08-5-08`). Vì sao một bài về tiền xử lý lại kiểm phân kỳ cũng không rõ (`L08-5-07`).

### 1.3. Các công thức chính

- **$\varphi_t=(x_{t-L+1},\dots,x_t)$ (`L08-5-02`):** (1) là khung cũ nhất, (2) là khung hiện tại, và giữa hai đầu là các khung theo thứ tự. Với $L=4$ và ảnh 84×84, mạng nhận 28 224 số. Em kể lại được. Chỉ thiếu nghĩa của $L$ và của chữ "khung đã xử lý".
- **Phép thử Bellman (`L08-5-05`):**
  - Em đọc được: $1$ là thưởng đã cắt, $\tfrac12$ là $\gamma$, $2$ là giá trị thử ở trạng thái kế, và phép cực đại theo từng trạng thái lại cho $(2;2)$.
  - **Không rút ra được từ trang chiếu:** ký hiệu $q(\cdot,\mathrm{ch})$ nghĩa là gì. Vì sao Nóng–chậm, vốn có hai trạng thái kế, chỉ viết $\tfrac12\cdot2$. Vì sao "thử lại ra chính nó" thì được ghi thành $q_*$.
- **$v_*(\mathrm M)-v_{\pi_{\mathrm{ch}}}(\mathrm M)=\tfrac72-\tfrac1{1-1/2}$:** $\tfrac72$ lấy ở bảng (hàng thưởng gốc). Số hạng $\tfrac1{1-1/2}$ là giá trị của "luôn chậm", tức thưởng 1 mỗi bước và ở lại Mát, nhưng em phải nhớ lại luật chuyển của xe đua từ mạch 1. Trang không ghi luật này. Hiệu $\tfrac34$ thì em tự tính được từ bảng.
- **Lời giải (`L08-5-08`):** $y$ là mục tiêu, $q$ là dự đoán, $\delta$ là hiệu của chúng. (1) là bước học chia cho cỡ lô. Hai số 1, 2 là mức nóng nhân với sai số. **Không rút ra được:** $\tfrac{33}{16}=\max(\tfrac54;\tfrac{33}{16})$, và các số $\tfrac32=2\gamma$, $\tfrac12=2\gamma-1$, $\tfrac9{16}=(1-\alpha)^2$ trong $\kappa_2$.

---

## 2. Đối chiếu với nhận xét trước

| Đề xuất trước | Trạng thái | Nhận xét |
|---|---|---|
| `L08-5-00`: bốn khóa là kiến thức thu được | **Đã làm, tốt** | Đúng nguyên văn và đúng NT-RL-18. |
| `L08-5-01`: hình hai khung giống nhau, mũi tên ẩn, khung kế, ngoặc nối cùng $\mathbf q_\theta(x)$ | **Đã làm, tốt** | Hình mang đúng ý chính. Hình còn thiếu nhãn "cùng hành động". |
| `L08-5-01`: ba câu ngắn | **Đã làm, chưa đủ** | Câu 2 lặp điều hình đã vẽ. Câu 3 mất bối cảnh "mẫu cũ trong bộ nhớ phát lại". Hệ quả về giá trị ("vợt chỉ đỡ được bóng bay xuống", ghi chú Ví dụ 08.14) vẫn chưa có trên trang. |
| `L08-5-02`: hàng phi ví dụ (dãy ngược, ảnh trung bình) | **Đã làm, tốt** | Hình đúng câu tự kiểm tra 1 của §5.2. |
| `L08-5-02`: ghi rõ $L$, $x_t$; lưu ý "bốn khung không luôn đủ" | **Chưa làm** | "Chồng khung không bảo đảm Markov" chỉ là câu khẳng định. Thêm nữa, nhãn "Phi ví dụ:" không có trong danh sách nhãn được phép. |
| `L08-5-03`: chú thích ▷ cho lý do từng thao tác | **Đã làm, khá** | Có ba lý do. "▷ giảm số bước môi trường" dễ hiểu nhầm, vì môi trường vẫn chạy đủ bốn khung thô; điều giảm là số lần chọn hành động. |
| `L08-5-03`: xử lý chồng kế tiếp và đầu lượt | **Đã làm một phần** | Có dòng 1 và dòng 2.3. "Chồng khung của lượt mới" chưa định nghĩa, và storyboard tự ghi rằng ghi chú cũng chưa có. |
| `L08-5-03`: hình quá trình (khung thô → cực đại → độ sáng 84×84 → dịch chồng) | **Đã làm một phần** | Phép dịch chồng đã sang `L08-5-04`, rất tốt. Chuỗi cực đại, độ sáng, thu nhỏ thì không được vẽ ở đâu; hình `atari-pipeline.svg` cũ đã bỏ. Hai con số "4" vẫn chưa tách bằng hình. |
| `L08-5-03`: chuyển định nghĩa cắt thưởng sang trang chạy tay, có tên tiếng Anh | **Chưa làm** | Định nghĩa không còn trên trang nào, và "(reward clipping)" cũng không xuất hiện, dù mục 1.8 của storyboard chung ghi ở `L08-5-03`. |
| `L08-5-03`: chú thích hai mũi tên của dòng "Một lô" | **Chưa làm** | |
| `L08-5-04`/`-05`: động cơ cắt thưởng đặt trước khi dùng | **Làm sai chỗ** | Câu động cơ có rồi, nhưng nằm ở `L08-5-05`, sau listing và lượt chạy tay. |
| `L08-5-05`: phép kiểm $(\max(2;2);\max(2;-1))=(2;2)$ | **Đã làm** | Còn thiếu câu kết luận "là nghiệm, nên là $v_*$ của bài toán đã cắt". |
| `L08-5-05`: phân biệt $\tfrac34$ với $\tfrac32$ | **Đã làm, tốt** | Có câu riêng và công thức hiển thị cho $\tfrac32$. Hình ba thanh chưa vẽ. |
| `L08-5-05`: tác động của $Z=1$ khi mất mạng | **Chưa làm** | |
| Phi ví dụ của cắt thưởng (lấy dấu cả mục tiêu) | **Chỉ ở ghi chú diễn giả** | Không tính cho mặt trang. |
| `L08-5-06`: đáp án C phải có cơ sở duy nhất | **Chưa làm** | Mục "Quyết định" ghi "thêm dữ liệu bốn ô", nhưng mặt trang không có dữ liệu nào. |
| `L08-5-07`: nhắc lại $o$, $Q_\theta=o\theta_a$; câu (c), (d) đủ nghĩa | **Đã làm, tốt** | Ý (d) vẫn chưa có lời nối với mạch. |
| `L08-5-08`: dòng cập nhật chưa rút gọn, có nhãn | **Đã làm, tốt** | |
| `L08-5-08`: hiện dần theo đúng thứ tự đề | **Chưa làm** | Dòng $\kappa_2$ hiện ở lượt 3, trước kết luận (b), (c) ở lượt 4. |
| `L08-5-08`: đường tính của trường hợp không cắt | **Chưa làm** | $\tfrac{177}{64}$ vẫn không có đường tính. |

**Tóm lại:** phần chồng khung đã đi gần đủ vòng rút gọn và có hình tốt. Phần cắt phần thưởng thì yếu hơn bản trước ở một điểm: định nghĩa đã rời khỏi mặt trang.

---

## 3. Trình tự NT-RL-14 theo mười bước

Ở các mạch 1–4, bảng dưới chỉ kiểm được theo bảng ánh xạ 1.5 và bản đồ mạch của `storyboard-chung.md`. Mạch 5 kiểm được đến từng trang.

| Bước | Vị trí | Kết quả |
|---|---|---|
| 1 Bài toán | `L08-1-05`, `L08-1-06` | Đạt (theo ánh xạ). |
| 2 Ví dụ | `L08-1-07` | Đạt. Mạch 5 dùng lại xe đua ở `L08-5-04`, `-05`, `-07`. Quả bóng là ví dụ phụ dạng hình, được phép theo quyết định đã chốt. |
| 3 Ứng dụng có nguồn | `L08-1-09` | Đạt (theo ánh xạ). Ở mạch 5, cấu hình $84\times84\times4$ không ghi nguồn trên mặt trang. |
| 4 Tính chất | `L08-2-01`–`L08-2-07` | Đạt (theo ánh xạ). |
| 9 → 5 Giới hạn có số, ý tưởng kèm tính tay (cải tiến 2) | `L08-5-01`, `L08-5-02` | Đạt với chồng khung. **Lệch với cắt thưởng:** giới hạn "điểm thưởng khác thang" xuất hiện ở `L08-5-05`, sau listing và lượt chạy tay. |
| 6 Listing, rồi chạy tay hiện dần | `L08-5-03` → `L08-5-04` | Đạt về vị trí. Listing dùng `clip_reward` khi khái niệm chưa được nêu. |
| 7 Cài đặt | các chú thích ▷ ở `L08-5-03` | Đạt theo vòng rút gọn. |
| 8 Đánh giá | `L08-5-05` | **Lệch:** bảng 1.5 ghi `L08-5-05` gồm cả "chồng khung không bảo đảm Markov", nhưng mặt trang `L08-5-05` chỉ nói về cắt thưởng. Chồng khung không có dòng đánh giá nào sau lượt chạy tay, mà câu "không bảo đảm Markov" lại đứng trước listing (`L08-5-02`). |
| 10 Câu hỏi, bài tập | `L08-5-06`, `L08-5-07`, `L08-5-08` | Đạt về vị trí. Bài tổng hợp có lời giải ở cuối mạch nội dung cuối. Lời giải hiện dần sai thứ tự. |

**Điểm trừ của Mạch dẫn dắt:**
1. **`L08-5-03`–`L08-5-05`:** cắt phần thưởng đi theo thứ tự dùng → ví dụ → động cơ, ngược với giới hạn → ý tưởng → dòng đổi → chạy tay → kết quả.
2. **`L08-5-04`:** sau lượt chạy tay chồng khung không có dòng kết quả hay đánh giá.
3. **`L08-5-08`:** lượt 3 hiện dòng $\kappa_2$ của ý (d) trước kết luận của (b), (c).

---

## 4. Góp ý theo trang

Mọi số âm tiết dưới đây là ước lượng bằng tay; cần đo lại bằng `deck_lint.py`.

### `L08-5-00`: giữ nguyên

### `L08-5-01`: nêu hệ quả về giá trị và nối với mẫu cũ
**Tiêu chí:** Ý đồ của mạch, Từ lý thuyết đến thuật toán.
- **Hình:** thêm trên mũi tên từ khung giữa sang khung kế của cả hai hàng một nhãn ngắn "cùng hành động" (4 âm tiết). Khi hình đã nói ý này thì bỏ được câu 2.
- **Câu 1:** chuyển thành nhãn của ngoặc trong hình, "cùng $\mathbf q_\theta(x)$".
- **Hai câu mới, lấy từ ghi chú Ví dụ 08.14 và Tình huống 08.2** (khoảng 39 âm tiết, dưới trần 40):
  - "Nếu vợt chỉ đỡ được bóng bay xuống, không một $\mathbf q_\theta(x)$ nào đúng cho cả hai trạng thái."
  - "Với mẫu cũ trong bộ nhớ phát lại, kỳ vọng mục tiêu tùy tỉ lệ hai trạng thái sau khung $x$, tức tùy hành vi đã ghi mẫu."

### `L08-5-02`: định nghĩa bằng lời, phi ví dụ đúng nhãn
**Tiêu chí:** Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh; văn phong (nhãn).
- **Thêm định nghĩa:** "**Định nghĩa.** Chồng khung gồm $L$ khung đã xử lý gần nhất, xếp theo thứ tự thời gian." Thuộc tính "theo thứ tự" là chính thuộc tính mà phi ví dụ vi phạm.
- **Sửa phi ví dụ:** thay "Phi ví dụ: …" bằng câu không có nhãn, theo §5.1 của ghi chú: "Ảnh trung bình của bốn khung không là chồng khung: nó bỏ thứ tự." Có thể để phần này hẳn cho hình, với nhãn "ảnh trung bình" và các dấu "≠", "=".
- **Nhãn góc hình:** "trường hợp riêng $L=1$: một khung", đúng chữ mà tác giả yêu cầu.
- **Câu "Chồng khung không bảo đảm Markov":** chuyển sang dòng đánh giá sau lượt chạy tay (xem `L08-5-04`) và thêm lý do.

### `L08-5-03`: định nghĩa cắt thưởng trước khi dùng, tô đủ dòng mới
**Tiêu chí:** Từ lý thuyết đến thuật toán, Hiểu trực quan thuật toán, Mạch dẫn dắt.
- **Thay dòng "Một lô: …" bằng động cơ và định nghĩa cắt thưởng:** "Điểm thưởng giữa các trò khác thang, nên DQN cắt phần thưởng (reward clipping): chỉ giữ dấu, thưởng 0 giữ nguyên." Cộng với câu mở đầu, trang vào khoảng 36 âm tiết. Dòng kích thước lô chuyển sang nhãn cuối của hình ở `L08-5-04` hoặc ghi chú diễn giả, vì phép tính $84\cdot84\cdot4$ đã có ở `L08-5-02`.
- **Tô đủ dòng mới:** tô cả "giữ A trong 4 khung thô" và cả khối `2.1b`. Hiện chỉ bốn dòng có nhãn [đổi], nên sinh viên không phân biệt được dòng mới với dòng cũ.
- **Thêm vào dòng "quan sát R, Z, U":** chú thích "▷ $Z=1$ cả khi mất một mạng sống". Cờ này là một phép đổi bài toán được nêu ở `L08-5-05`, nên phải thấy được trong listing.
- **Sửa hai chú thích:**
  - "▷ vật chỉ hiện ở khung chẵn hay lẻ" thành "▷ giữ vật chỉ hiện ở khung chẵn hay khung lẻ";
  - "▷ giảm số bước môi trường" thành "▷ giảm số lần chọn hành động".
- **Dòng 1:** cần ghi rõ cách tạo chồng đầu lượt. Ghi chú chưa có điều này, nên phải bổ sung vào ghi chú trước (xem mục 7).

### `L08-5-04`: vẽ cả quá trình xử lý khung, thêm dòng kết quả
**Tiêu chí:** Trực quan hóa, Mạch dẫn dắt.
- **Thêm vào hình `stack-shift-deck.svg` một dải trên cùng, hiện ở lượt bấm 1:**
  - bốn khung thô màu, tô hai khung cuối;
  - mũi tên "cực đại" tới một khung;
  - mũi tên "độ sáng, 84×84" tới khung xám $x'$ có bóng ở hàng 6;
  - một ngoặc dưới bốn khung thô ghi "một hành động".
- Hai lượt bấm sau giữ nguyên: gạch khung cũ nhất, rồi hiện chồng 3, 4, 5, 6. Dải trên cùng tách được hai con số "4": bốn khung thô cho một khung đã xử lý, còn bốn khung đã xử lý tạo thành một chồng.
- **Ghi dòng listing cạnh mỗi lượt bấm:** "2.1b", "`stack_frames`".
- **Bỏ câu "Ví dụ. Bóng bay xuống … hàng 2, 3, 4, 5":** hình lượt 1 đã cho đúng thông tin này.
- **Thêm câu kết quả và đánh giá một dòng:** "Chồng mới khác chồng của bóng bay lên. Thông tin cũ hơn bốn khung vẫn có thể ẩn, nên chồng khung không bảo đảm quan sát Markov." Lý do lấy từ câu tự kiểm tra 2 của §5.2.
- **Lượt 4 (cắt thưởng), thêm phi ví dụ:** "… thành 1, 1, 1, −1; mục tiêu vẫn cộng nguyên phần bootstrap, không lấy dấu cả mục tiêu."

### `L08-5-05`: kết luận phép thử, giải thích $Z=1$
**Tiêu chí:** Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán; mật độ.
- **Câu mở đầu:** câu động cơ đã chuyển sang `L08-5-03`, nên câu mở chỉ còn "Thưởng đã cắt, $\gamma=\tfrac12$, thử $v=(2;2)$:".
- **Trong công thức hiển thị:** viết đủ $q(\mathrm M,\mathrm{nh})=1+\tfrac12(\tfrac12\cdot2+\tfrac12\cdot2)$, và thêm chú giải "mọi trạng thái kế có giá trị thử 2". Bỏ ký hiệu $q(\cdot,\mathrm{ch})$, hoặc giải thích nó trong chú giải.
- **Thêm kết luận:** "**Kết luận:** $(2;2)$ là nghiệm của phương trình Bellman tối ưu, nên là $v_*$ của bài toán đã cắt."
- **Hình đề xuất (trang "So sánh" vẫn trần 80 khi có hình):** ba thanh ngang cùng gốc, giá trị ở Mát theo thưởng gốc:
  - "tối ưu" $\tfrac72$;
  - "chậm một lần" $\tfrac{11}4$;
  - "luôn chậm" $2$, chú giải "thưởng 1 mỗi bước, ở lại Mát";
  - hai ngoặc ghi $\tfrac34$ và $\tfrac32$.
  Hình này thay câu ở lượt hiện dần 2.
- **Câu về $Z=1$:** "Khi huấn luyện, $Z=1$ cả lúc mất một mạng sống: mục tiêu dừng bootstrap ở đó, nên bài toán được học cũng đổi."
- **Mật độ:** hiện có khoảng 6 ký hiệu nội dòng ($v$, $\gamma$, $\tfrac34$, $\tfrac32$, $\pi_{\mathrm{ch}}$, $Z=1$), vượt trần 4. Đưa $\tfrac34$, $\tfrac32$ vào hình và $v=(2;2)$ vào công thức hiển thị thì trang về dưới trần.

### `L08-5-06`: dữ liệu cho đáp án duy nhất
**Tiêu chí:** Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh.
- **Vấn đề:**
  - Ở tình huống của `L08-5-01`, bóng bay lên và bay xuống đi qua những ô khác nhau, nên ảnh trung bình cũng phân biệt được hai hướng. Lời giải "B bỏ thứ tự" vì thế không đủ lý do.
  - Với dữ liệu 2, 3, 4, 5 và 5, 4, 3, 2 của `L08-5-02` thì khung cuối khác nhau, nên một khung cũng đủ phân biệt.
- **Đề xuất:** đặt cạnh câu hỏi một hình nhỏ với hai dãy hàng cùng cột 3, là 4, 5, 6, 5 (cuối cùng bay lên) và 6, 5, 4, 5 (cuối cùng bay xuống). Hai dãy có cùng khung cuối, cùng ảnh trung bình, và thưởng bằng 0.
- **Lời giải:** "C. Khung cuối, ảnh trung bình và phần thưởng của hai dãy đều trùng nhau."
- Đổi "khung nét hơn" thành "một khung nét hơn".
- Trang hiện đã ở trần 40, nên khi thêm hình cần rút câu hỏi xuống còn "Đầu vào nào phân biệt hai dãy ở hình?".

### `L08-5-07`: gom dữ kiện, nối ý (d) với mạch
**Tiêu chí:** Mạch dẫn dắt; mật độ.
- **Mật độ:** đưa $\gamma=\tfrac34$, $\alpha=\tfrac14$, $C=2$ của ý (d) vào công thức hiển thị thứ hai, ghi là dữ kiện của mảnh hai trạng thái. Hiện trang có khoảng 6 ký hiệu nội dòng, vượt trần 4.
- **Mở ý (d):** "Cắt thưởng không bỏ yếu tố nào của bộ ba bất ổn. Trên mảnh hai trạng thái, …". Câu này cũng là cầu nối 5 → 6 của bản đồ mạch.

### `L08-5-08`: thứ tự hiện dần và đường tính
**Tiêu chí:** Liên kết ví dụ–toán, Mạch dẫn dắt.
- **Thứ tự hiện dần:**
  - lượt 1: $y, q, \delta$;
  - lượt 2: $\theta_{\mathrm{nh}}$;
  - lượt 3: (b), (c);
  - lượt 4: dòng $\kappa_2$ cùng (d).
- **Trong công thức hiển thị:**
  - viết $\tC y_1=1+\tfrac12\max(\tfrac54;\tfrac{33}{16})$;
  - viết $\kappa_2=2\gamma-(2\gamma-1)(1-\alpha)^2=\tfrac32-\tfrac12\cdot\tfrac9{16}$;
  - thêm công thức hiển thị thứ hai cho trường hợp không cắt: $\tfrac18(2\cdot1-\tfrac{193}{16}\cdot2)=-\tfrac{177}{64}$, số liệu theo Ví dụ 08.8 của ghi chú.
- **Mật độ:** hiện có khoảng 5 ký hiệu nội dòng. Đưa $\tfrac{177}{64}$ vào công thức hiển thị thì trang về đúng trần.
- **Ý (d):** "(d) Trên mảnh hai trạng thái, $\kappa_2>1$: mạng mục tiêu làm $w$ tăng chậm hơn nhưng vẫn phân kỳ."

---

## 5. Các yêu cầu chung

- **Khung khái niệm:**
  - *Chồng khung:* đủ năm phần sau khi sửa `L08-5-02` và `L08-5-04`. Liên hệ thực tế ($84\times84\times4$) chưa ghi Mnih và cộng sự (2015) trên mặt trang. Nên có thêm một dòng "Kết quả gần như không đổi với $L=3$ hay $L=5$" (ghi chú §5.1); dòng này cũng trả lời câu hỏi "vì sao bốn".
  - *Cắt phần thưởng:* thiếu định nghĩa, tên tiếng Anh và phi ví dụ trên mặt trang. Đây là lỗ hổng lớn nhất của bản này.
- **Trường hợp riêng:** cần thêm chữ "trường hợp riêng" vào nhãn $L=1$. Hai quan hệ bắt buộc nằm ở mạch 2 và mạch 3, ngoài phạm vi mạch này.
- **Tên ở lần dùng đầu:**
  - `clip_reward` chưa được giải thích.
  - "mạng chơi" trùng chữ với mạng nơ-ron; nên viết "mạng sống (life)".
  - "khung thô" chỉ hiểu được qua đối chiếu với "khung đã xử lý". Dải hình đề xuất cho `L08-5-04` làm rõ được nghĩa này.
- **Nhãn:** "Phi ví dụ:" ở `L08-5-02` không có trong danh sách được phép.
- **Giả thiết:**
  - "Chồng khung không bảo đảm Markov" đúng như ghi chú, nhưng cần lý do.
  - Câu thứ ba của `L08-5-01` đúng như Tình huống 08.2 và phải giữ dạng có điều kiện ("có thể").
  - Không có chỗ nào nói chồng khung khôi phục được trạng thái. Không nêu tên bài sau.
- **Mật độ:** vượt trần 4 ký hiệu nội dòng ở `L08-5-05`, `L08-5-07`, `L08-5-08`. `L08-5-03` có nhiều phép biến đổi mới (xem mục 7).

## 6. Thứ tự ưu tiên sửa
1. `L08-5-03`: định nghĩa và động cơ cắt thưởng đặt trước khi dùng; tô đủ dòng mới; chú thích ▷ cho $Z=1$ khi mất mạng sống.
2. `L08-5-06`: dữ liệu 4, 5, 6, 5 và 6, 5, 4, 5 để đáp án C là duy nhất.
3. `L08-5-04`: dải "khung thô → cực đại → 84×84", dòng kết quả và đánh giá chồng khung, phi ví dụ của cắt thưởng.
4. `L08-5-01`, `L08-5-02`: hệ quả về giá trị, định nghĩa bằng lời, sửa nhãn.
5. `L08-5-05`, `L08-5-08`: kết luận của phép thử Bellman, hình ba thanh, đường tính của $\tfrac{177}{64}$ và $\kappa_2$, thứ tự hiện dần.

## 7. Câu hỏi cho tác giả
1. **Mật độ ở `L08-5-03`:** cực đại hai khung, kênh độ sáng, thu nhỏ và lặp hành động có được coi là điểm lưu ý cài đặt (chú thích ▷), không tính là phần tử mới, hay không? Nếu tính, trang vượt luật "≤ 1 phần tử mới", và chỉ sửa được bằng cách thêm trang, trong khi deck đã ở trần 72. Điểm này không tính vào bảng điểm.
2. **Chồng khung đầu lượt:** ghi chú chưa nói cách tạo chồng khi mới có một khung, mà dòng 1 của listing cần điều này. Tác giả có đồng ý bổ sung vào ghi chú §5.1 (chẳng hạn lặp khung đầu $L$ lần) trước khi dựng trang không?
3. **Dữ liệu cho `L08-5-06`:** dãy 4, 5, 6, 5 và 6, 5, 4, 5 là dữ liệu mới. Theo NT3 cần thêm nó vào câu tự kiểm tra của ghi chú §5.2.
4. **Thuật ngữ:** ghi chú viết "mất một lượt chơi", trong khi deck dùng "lượt" cho cả một episode. Tác giả muốn chốt "mạng sống (life)" hay một từ khác cho cả ghi chú và deck?

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy rõ vì sao cần chồng khung, nhưng hệ quả "không một $\mathbf q_\theta(x)$ đúng cho cả hai" ở `L08-5-01` và lý do cắt thưởng chỉ đến sau khi phép cắt đã được dùng. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: chồng khung kể lại được qua lượt dịch chồng, còn quy tắc `clip_reward`, chồng đầu lượt và tác động của $Z=1$ khi mất mạng không có trên mặt trang (`L08-5-03`, `L08-5-05`). |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và mốc 8: cắt thưởng đi theo thứ tự dùng → ví dụ → động cơ, chồng khung thiếu dòng đánh giá sau lượt chạy tay, và `L08-5-08` hiện dần sai thứ tự. |
| Trực quan hóa | 8 | Mốc 8: ba hình mang ý chính, nhưng chuỗi cực đại, độ sáng, thu nhỏ và phép so sánh $\tfrac34$ với $\tfrac32$ vẫn chỉ viết bằng chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: $\varphi_t$ và dòng cập nhật $\theta_{\mathrm{nh}}$ có nghĩa từng số hạng, còn $q(\cdot,\mathrm{ch})$, các số trong $\kappa_2$ và $\tfrac{177}{64}$ không có đường tính trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: phép thử Bellman đã có, nhưng còn thiếu bước "nghiệm nên là $v_*$", và "không bảo đảm Markov" chưa có lý do. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: các chú thích ▷ gắn dòng tiền xử lý với lý do, nhưng `clip_reward` vào listing khi chưa có động cơ, và cờ $Z=1$ khi mất mạng không có dòng tương ứng. |
