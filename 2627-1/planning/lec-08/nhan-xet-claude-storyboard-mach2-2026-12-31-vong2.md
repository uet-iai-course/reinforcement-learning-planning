# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-08/storyboard.md` tại `4813a34` cộng thay đổi chưa commit; 17 trang (L08-2-00, L08-2-15, L08-1-08, L08-2-01, L08-2-02, L08-2-03, L08-2-04, L08-2-05, L08-2-06, L08-2-07, L08-2-08, L08-2-09, L08-2-10, L08-2-11, L08-2-12, L08-2-13, L08-2-14).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach2-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,43).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến", Bài 08: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-1-08). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc xong bốn tệp: storyboard mạch 2, nhận xét lần trước, phần chung và ghi chú §1–§2 cùng Bài tập 08.3. Tôi đã tính lại các số trong bảng chạy tay và ở hai phép đo. Báo cáo đầy đủ ở dưới.

---

# Rà soát storyboard Bài 08, mạch 2 (bản sau chỉnh sửa): "Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến"

Phạm vi: `L08-2-00`–`L08-2-15`, 16 trang, 27 phút. Các số của `L08-2-07`, `L08-2-10`, `L08-2-11`, `L08-2-12` đều đúng. Tôi đã tính lại: bốn hàng chạy tay; dãy mục tiêu của $\tau_0$ sau mỗi bước là $\tfrac52,\tfrac{21}8,\tfrac{97}{32},\tfrac{21}8$; dãy $\theta_{\mathrm{nh}}$ là $-5;-3{,}17;\dots;1{,}01$; các giá trị ở Nóng là $1{,}15$ và $2{,}02$.

## 1. Kể lại như sinh viên

Tôi chỉ dựa vào mục "Mặt trang" và mô tả hình. Kiến thức tiên quyết lấy từ Bài 06–07 và từ mạch 1.

### 1.1 Ý đồ của phần này

Ở mạch trước, hàm tuyến tính trên mức nóng chỉ cho "luôn chậm" hoặc "luôn nhanh". Mạch này thay nó bằng mạng Q tự học đặc trưng từ mức nóng: hai nơ-ron ẩn đã đủ biểu diễn đúng $q_*$. Để học mạng từ các mẫu chuyển, mạch viết mục tiêu Q-learning thành hàm mất mát TD có dừng gradient. Sau đó mạch chạy Q-learning trực tuyến, mỗi chuyển một bước gradient, và thấy nó cho lại đúng số của Bài 07. Cuối cùng mạch đo hai lý do việc học này bất ổn: mục tiêu chạy theo dự đoán, và một chuỗi mẫu ở Mát làm đổi quyết định ở Nóng. Từ đó cần hai việc: trộn mẫu cũ với mẫu mới, và giữ mục tiêu cố định.

- Vì sao phải viết cập nhật bán gradient thành một hàm mất mát (để lan truyền ngược, để tính trên lô nhiều mẫu): **không rút ra được từ trang chiếu**, `L08-2-05`. Trang này không có câu nối; câu cũ "Cập nhật bán gradient thành hàm mất mát" bị bỏ mà không có câu thay.
- Vì sao hai nguồn bất ổn đo trên mạng không tầng ẩn cũng là nguồn bất ổn của mạng có tầng ẩn: **không rút ra được từ trang chiếu**, `L08-2-04`. Trang chỉ ghi "để đối chiếu Bài 07".
- "Giữ nhãn cố định một chu kỳ": chu kỳ gì, dài bao lâu, **không rút ra được từ trang chiếu**, `L08-2-13`.

### 1.2 Các phương pháp

**Mạng Q (`L08-2-01`–`L08-2-04`).**
- *Ý tưởng:* mạng nhận quan sát và trả giá trị của từng hành động, mọi quan sát dùng chung một bộ tham số.
- *Cách làm:* mức nóng vào tầng ẩn. Hai nơ-ron biến Mát thành $(1;0)$ và Nóng thành $(0;1)$. Tầng ra nhân với hàng trọng số của chậm và của nhanh, rồi so hai giá trị để chọn hành động tham lam.
- *Vì sao giải được vấn đề:* tầng ẩn tách hai trạng thái thành hai chỉ thị, nên thứ tự giữa hai hành động đảo được giữa Mát và Nóng, điều mà $o\,(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$ không làm được.
- *Khác hàm tuyến tính trước:* đặc trưng học được, không chọn tay. Mạng nhận cặp vẫn là mạng Q, chỉ tốn $\lvert\mathcal A\rvert$ lần tính. Mạng giá trị trạng thái thì không, vì không có giá trị từng hành động. Bản sửa định nghĩa đã cho em tự suy ra điều này.

Chỗ chưa rõ:
- `L08-2-02`: "Tám tham số" gồm những số nào? Hình chỉ ghi bốn trọng số tầng ra. Bốn tham số tầng ẩn ($-1$, $2$, $1$, $-1$) phải tự gỡ ra từ $\max(0;2-o)$ và $\max(0;o-1)$. ReLU là gì cũng phải đoán từ công thức.
- `L08-2-01` và `L08-2-04` mâu thuẫn nhau. Định nghĩa đòi "nhận thẳng quan sát", còn Hệ quả nói "hàm tuyến tính trên đặc trưng $x$ cố định là mạng Q". Đặc trưng chọn tay của Bài 07 có phải là "nhận thẳng" không? **Không rút ra được từ trang chiếu.**

**Hàm mất mát TD với dừng gradient (`L08-2-05`–`L08-2-07`).**
- *Ý tưởng:* coi mục tiêu Q-learning là nhãn đứng yên khi lấy đạo hàm, rồi hạ bình phương sai số qua dự đoán.
- *Cách làm:* lấy một lô mẫu. Mỗi mẫu tính mục tiêu bằng thưởng cộng chiết khấu nhân giá trị lớn nhất ở quan sát kế; nếu kết thúc thì chỉ lấy thưởng. Đọc dự đoán ở đầu ra của hành động đã làm. Lấy hiệu, bình phương, trung bình. Khi lấy đạo hàm, mục tiêu được coi là hằng, nên hướng cập nhật là sai số TD nhân gradient của dự đoán.
- *Phi ví dụ:* bỏ dừng gradient thì hướng còn kéo cả tham số chậm, dù mẫu chỉ ghi "nhanh ở Mát".

Chỗ chưa rõ:
- Thành phần $-\tfrac{17}8$ theo $\theta_{\mathrm{ch}}$ đến từ đâu: **không rút ra được từ trang chiếu**, `L08-2-07`. Trang viết $\tC y=\tA2+\tB{\tfrac12}\cdot\tfrac54$ bằng số nên che mất việc $\tfrac54=2\theta_{\mathrm{ch}}$, tức $\nabla y=(1;0)$.
- $\theta=(\tfrac58;\tfrac12)$ ở `L08-2-07` từ đâu ra: phải đợi bảng `L08-2-10` mới biết.

**Q-learning trực tuyến với mạng (`L08-2-08`–`L08-2-10`).**
- *Ý tưởng:* như Q-learning bán gradient, nhưng mỗi chuyển vừa thu là một lô một mẫu và cập nhật là một bước gradient của hàm mất mát.
- *Các bước:* khởi tạo tham số. Mỗi lượt: chọn hành động ε-tham lam theo vector giá trị, thực hiện, nhận thưởng, quan sát kế và hai cờ. Tính mục tiêu bằng chính mạng đang học, làm một bước gradient. Nếu kết thúc hay bị cắt ngắn thì sang lượt mới; nếu không, đi tiếp.
- *Vì sao cho lại số của Bài 07:* với mạng không tầng ẩn, bước gradient chỉ cộng bước học nhân sai số nhân mức nóng vào đúng tham số của hành động đã làm. Bảng `L08-2-10` kiểm được từng ô.
- *Khác Bài 07:* phép cực đại đọc trên vector đầu ra, cập nhật là bước gradient.

Chỗ chưa rõ (`L08-2-08`, `L08-2-09`):
- $K$ là gì.
- Vì sao cờ cắt ngắn chỉ dừng lượt mà không đổi mục tiêu.
- "Hai lần tính xuôi" là tại đâu.

**Hai phép đo (`L08-2-11`–`L08-2-13`).**
- *Mục tiêu đi theo dự đoán:* kể lại được trọn vẹn. Dùng lại $\tau_0$ từ tham số 0. Mỗi bước dự đoán tăng $\tfrac12$, mục tiêu cũng tăng $\tfrac12$, vì hệ số $\tfrac12\cdot2$ trong mục tiêu bằng hệ số 1 trong dự đoán. Sai số giữ 2, tham số tăng không chặn.
- *Mẫu liền nhau:* sáu mẫu nhanh–ở lại Mát kéo tham số nhanh từ $-5$ lên $1{,}01$. Đến bước thứ sáu, giá trị nhanh ở Nóng vượt $\tfrac54$ và xe chọn nhanh ở Nóng. Bảng Q thì chỉ đổi một ô.
  - Cơ chế "tham số nhanh dùng chung cho Mát và Nóng, vì $Q_\theta(2,\mathrm{nh})=2\theta_{\mathrm{nh}}$" phải tự nối với `L08-2-04`. Trang `L08-2-12` không ghi.
  - Chữ "tương quan" không xuất hiện ở mặt trang nào của mạch.

### 1.3 Các công thức chính

| Công thức (trang) | Em kể lại được | Không rút ra được từ trang chiếu |
|---|---|---|
| $h(o)$, $Q_\theta=u_a^\top h(o)$ (`L08-2-02`) | tầng ẩn biến $o$ thành chỉ thị; $u_a$ là hàng trọng số của hành động $a$ | bốn tham số tầng ẩn và phép đếm "tám"; ReLU là $\max(0;\cdot)$ |
| $\mathbf q_\theta(o)=o\,(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$ (`L08-2-04`) | giá trị bằng mức nóng nhân tham số của hành động | $e_o$ là gì; vì sao Hệ quả đúng (không có dòng "vì" trên trang, dù mục Lý do và §1.7 của phần chung ghi là có) |
| $y_i$, $q_i$ (`L08-2-05`) | thưởng; $\gamma$ giảm phần tương lai; $1-Z_i$ tắt phần tương lai khi kết thúc; cực đại lấy giá trị tốt nhất ở quan sát kế; $q_i$ là đầu ra của hành động đã làm | — |
| $L_B$, $\operatorname{sg}$ (`L08-2-05`) | mục tiêu giữ giá trị nhưng đạo hàm 0; trung bình bình phương sai số trên lô | vai trò của hệ số $\tfrac12$ (chỉ suy được nếu tự làm quy tắc dây chuyền ở `L08-2-06`) |
| $-\nabla L_B=\tfrac1{\lvert B\rvert}\sum\delta_i\nabla q_i$ (`L08-2-06`) | sai số cho chiều và độ lớn, $\nabla q_i$ cho tham số nào đổi, lấy trung bình trên lô | bước từ dòng hai sang dòng ba thiếu "$(y_i-q_i)(0-\nabla q_i)$" |
| Gradient đầy đủ (`L08-2-07`) | có thêm thành phần theo $\theta_{\mathrm{ch}}$ | phép tính $\nabla y=(1;0)$ |
| $\theta_{A_t}\leftarrow\theta_{A_t}+\alpha\delta_t o_t$ (`L08-2-10`) | đủ để tự tính bốn hàng, kể cả hệ số 2 ở Nóng | — |
| $y=2+\theta_{\mathrm{nh}}$, $q=\theta_{\mathrm{nh}}$, $\delta=2$ (`L08-2-11`) | đủ, có điều kiện $\theta_{\mathrm{ch}}=0\le\theta_{\mathrm{nh}}$ | — |
| $\theta_{\mathrm{nh}}\leftarrow\theta_{\mathrm{nh}}+\tfrac14(\tfrac{37}{16}-\theta_{\mathrm{nh}})$ (`L08-2-12`) | cực đại ở Mát lấy $\tfrac58$ khi $\theta_{\mathrm{nh}}\le\tfrac58$; mỗi bước đi một phần tư quãng tới $\tfrac{37}{16}$ | — |

## 2. Đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất lần trước (mục) | Trang | Trạng thái | Nhận xét |
|---|---|---|---|
| Dòng khóa đầu không gắn "một lần tính" (3.1) | `L08-2-00` | Đã làm tốt | |
| Định nghĩa ba thuộc tính, bỏ ràng buộc một lần tính (3.1) | `L08-2-01` | Đã làm tốt | Mâu thuẫn cũ với mạng nhận cặp đã hết. |
| Hình mạng nhận cặp hai đường tính có số, gặp nhau ở phép cực đại (3.1) | `L08-2-03` | Một phần | Có sơ đồ, chưa có số $\tfrac{11}4$, $\tfrac72$ và nút cực đại. |
| "Mạng học đặc trưng từ mức nóng" (3.2) | `L08-2-01` | Đã làm | |
| "biểu diễn đúng $q_*$" (3.2) | `L08-2-02` | Đã làm | Còn cụm "tham lam là $\pi_*$". |
| Hình tách hai nhóm tham số, hiện dần đường truyền Mát/Nóng (3.2) | `L08-2-02` | Chưa làm | "Tám tham số" vẫn phải đoán. |
| Dòng quy ước chạy tay và công thức nổi bật (3.2) | `L08-2-04` | Đã làm | Lý do mới chỉ là "đối chiếu Bài 07". |
| Đổi nhãn ba khung lồng nhau, minh họa $(1;0)$, $(0;1)$ ở khung trong (3.3) | `L08-2-04` | Một phần | Khung ngoài vẫn ghi "mạng Q, có tầng ẩn"; khung trong chưa có vector chỉ thị; $e_o$ chưa giải nghĩa. |
| Hình hai nhánh tính toán cho hàm mất mát (3.4) | `L08-2-05` | Chưa làm | Đây là chỗ thiếu lớn nhất còn lại. |
| Câu "Trực quan." (3.4) | `L08-2-05` | Đã làm tốt | |
| Ví dụ $\tau_0$ trước mệnh đề; đạo hàm một số hạng trong khối hiển thị (3.4) | `L08-2-06` | Đã làm, gần đủ | Thiếu thừa số "$0-\nabla q_i$". |
| Câu "trường hợp riêng" đủ nghĩa (3.4) | `L08-2-06` | Một phần | Vẫn là cụm và dùng nhãn "Trường hợp riêng:" ngoài danh sách. |
| Mũi tên nét đứt $(-\tfrac{17}8;0)$, nhãn "giảm nhánh chậm", câu kết (3.4) | `L08-2-07` | Đã làm | Nhưng $\nabla y=(1;0)$ chưa lên trang nên mũi tên chưa kiểm được. |
| Bảng chạy tay: cột $o$, $q$, phép tính trong ô, cột mục tiêu $\tau_0$ *sau* cập nhật, công thức chung (3.5) | `L08-2-10` | Đã làm rất tốt | Số đúng; hệ số 2 ở Nóng thấy được. |
| Câu mở "để tách ảnh hưởng của mục tiêu", điều kiện trong khối hiển thị (3.6) | `L08-2-11` | Đã làm tốt | Chưa nối với cột cuối bảng chạy tay. |
| Công thức một bước, "6/6 mẫu", giá trị ở Nóng $1{,}15\to2{,}02$ (3.7) | `L08-2-12` | Đã làm tốt | Cơ chế tham số chung chưa ghi. |
| Bảng hai nguồn: dữ liệu trước, mục tiêu sau; chuyển "đã có ở Bài 07" vào dòng khóa (3.8) | `L08-2-13` | Đã làm | Phát sinh "một chu kỳ" chưa có nghĩa và chữ "nhãn" thay "mục tiêu". |
| Liên hệ thực tế của mạng Q và của hàm mất mát lên mặt trang (5.1, 5.2) | `L08-2-03`, `L08-2-07` | Chưa làm | Cả hai vẫn chỉ ở ghi chú diễn giả. |
| Phân biệt hai nguồn với bộ ba bất ổn (5.3) | `L08-2-13` | Chưa làm | |
| Giảm ký hiệu nội dòng (6.1) | 05, 06, 07, 11, 14, 15 | Một phần | `06` đạt; `05`, `07`, `11`, `14`, `15` còn vượt; `12` mới vượt. |
| Giải nghĩa ReLU, $K$, $\varepsilon_k$, cờ (6.2) | `L08-2-02`, `L08-2-09` | Một phần | Cờ $Z$, $U$ đã có; ReLU, $K$ chưa. |
| Viết lại câu cụt (6.3) | 05–08, 13 | Một phần | `06`, `07`, `13` đã sửa; `05` bị xóa thay vì viết lại; `08` giữ nguyên. |
| Bỏ nhãn "Phi ví dụ:" (6.3) | `L08-2-07` | Chưa làm | |
| Sửa lời giải câu hỏi nhanh (6.4) | `L08-2-14` | Chưa làm | "A nhãn yên" vẫn sai lý do và gần trùng B. |

**Tóm lại:** những sửa về số và bảng (3.5–3.7) làm tốt nhất, và các trang chạy tay giờ tự kiểm được. Hai đề xuất về hình cho phần khó nhất (hai nhánh của hàm mất mát; nguồn gốc $\nabla y$) và các sửa về văn phong, mật độ phần lớn chưa làm.

## 3. Những điểm cần sửa (theo thứ tự ưu tiên)

### 3.1 `L08-2-05`: chưa có lý do cần hàm mất mát, chưa có hình đường gradient
**Tiêu chí:** Ý đồ của mạch, Hiểu trực quan thuật toán, Trực quan hóa, Mạch dẫn dắt.

Trang mở bằng công thức, không có câu nối. Mục "Cụm khái niệm" ghi "nhu cầu ở câu nối `L08-2-05`", nhưng câu đó không có trên mặt trang. Trang còn có 5 ký hiệu nội dòng ($Z_i=1$, $O'_i$, $B$, $\lvert B\rvert$, $\operatorname{sg}$), vượt trần 4.

**Sửa (không thêm trang):**
- Dòng đầu: "Viết bán gradient thành hàm mất mát để lan truyền ngược trên cả lô." Nếu cần giữ trần thì dùng bản ngắn hơn: "Hàm mất mát cho phép lan truyền ngược trên cả lô."
- Thay dòng chú giải "(1) mục tiêu · (2) dự đoán · $Z_i=1$: …" bằng **hình hai nhánh**, mọi nhãn ≤ 5 âm tiết:
  - Ở giữa, một khối "mạng Q, $\theta$".
  - Nhánh trên (tím): $O'_i$ → $\mathbf q_\theta(O'_i)$ → "cực đại" → "$\times\gamma(1-Z_i)$" → "$+R_i$" → $y_i$, rồi một vạch chặn đỏ ghi "dừng gradient".
  - Nhánh dưới (xanh lục): $O_i$ → $\mathbf q_\theta(O_i)$ → "chọn $A_i$" → $q_i$.
  - Hai nhánh gặp nhau ở "$\tfrac12(\cdot-\cdot)^2$" → $L_B$.
  - Mũi tên ngược nét đứt từ $L_B$ chỉ đi theo nhánh dưới về $\theta$; ở nhánh trên nó dừng tại vạch chặn.
  - Fragment thay số $\tau_0$, $\theta=0$: nhánh trên $2\to(0;0)\to0\to0\to2$; nhánh dưới $1\to(0;0)\to q=0$; $L_B=2$.
- Viết lại dòng lô thành câu: "Lô (minibatch) $B$ gồm $\lvert B\rvert$ mẫu; phép dừng gradient $\operatorname{sg}$ (stop-gradient) giữ giá trị, đạo hàm bằng 0."

Hình này cũng là hình cho `L08-2-08`: hai nhánh chính là "hai lần tính xuôi", mũi tên ngược là "một lần lan truyền ngược".

### 3.2 `L08-2-07`: thành phần qua mục tiêu chưa có đường tính; nhãn và mật độ
**Tiêu chí:** Liên kết ví dụ–toán, Hiểu trực quan thuật toán.

- Thêm khối hiển thị thứ hai (trang mới có một):
  $$\tD{\nabla q}=(0;1),\quad \tC y=\tA2+\tB{\tfrac12}\cdot2\theta_{\mathrm{ch}}\ \Rightarrow\ \nabla\tC y=(1;0),\quad \delta(\nabla\tD q-\nabla\tC y)=(-\tfrac{17}8;\tfrac{17}8).$$
  Như vậy hai tọa độ của mũi tên chéo, cùng mũi tên nét đứt $(-\tfrac{17}8;0)$, đều kiểm được. Chuyển $\nabla_\theta q=(0;1)$ ra khỏi dòng chữ thì số ký hiệu nội dòng giảm từ 5 xuống 4.
- Đổi "Phi ví dụ:" (nhãn ngoài danh sách) thành "**Nhận xét.** Bỏ phép dừng gradient, giữ mọi thứ khác: gradient đầy đủ còn đổi $Q_\theta(2,\mathrm{ch})$, dù mẫu chỉ ghi nhanh ở Mát." Câu này cũng nói rõ phi ví dụ vi phạm đúng một thuộc tính.
- Câu dẫn: "Lấy $\theta=(\tfrac58;\tfrac12)$, tham số sau hai chuyển đầu của lượt 1." Sinh viên sẽ không phải đoán số này từ đâu ra.

### 3.3 `L08-2-04`: kết quả chính thiếu dòng "vì"; $e_o$ chưa giải nghĩa; hình lồng nhau còn ghi sai
**Tiêu chí:** Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán, Trực quan hóa.

- Thêm khối hiển thị thứ hai làm dòng chứng minh:
  $$\theta_a^\top x(o)\ \overset{w=\theta,\ o=s}{=}\ w_a^\top x(s),\qquad x(o)=e_o:\ Q_\theta(o,a)=\theta_{(o,a)}.$$
- Viết lại hộp: "**Hệ quả.** Hàm tuyến tính của Bài 07 là trường hợp riêng: mạng Q không tầng ẩn nhận đầu vào $x(o)$ cố định. Bảng $Q$ là trường hợp riêng với $e_o$, vector chỉ thị của $o$."
  - Chữ "trường hợp riêng" giờ nằm trong kết quả, không chỉ ở tiêu đề.
  - Cụm "nhận đầu vào $x(o)$" gỡ mâu thuẫn với thuộc tính "nhận thẳng quan sát" ở `L08-2-01`. Xem thêm mục 7.
- Hình: khung ngoài chỉ ghi "Mạng Q" và đặt "hai nơ-ron ẩn" ở vành ngoài. Khung giữa ghi "không tầng ẩn" và đặt $o\,(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$ ở vành giữa. Khung trong ghi "bảng Q" và có $(1;0)$, $(0;1)$. Hai mũi tên ngắn "trường hợp riêng" (4 âm tiết) thay nhãn 7 âm tiết "Ghi khung trong là trường hợp riêng".
- Lý do chạy tay bằng mạng không tầng ẩn: đổi câu đầu thành "Chạy tay dùng mạng không tầng ẩn: số trùng Bài 07, hai nguồn bất ổn đã có ở đây." Nhận xét 08.7 của ghi chú nói hai nguồn "đã có … mạng sâu không tạo ra chúng". Câu này trả lời thắc mắc vì sao bỏ mạng hai nơ-ron vừa dựng.

### 3.4 `L08-2-02`, `L08-2-03`: khung khái niệm mạng Q chưa đủ trên mặt trang
**Tiêu chí:** Hiểu trực quan thuật toán, Trực quan hóa.

- `L08-2-02`:
  - Ghi hai trọng số $-1$, $1$ và hai độ lệch $2$, $-1$ của tầng ẩn lên hình. Bao bốn số này thành một nhóm và bốn trọng số tầng ra thành nhóm thứ hai, để thấy 4 + 4 = 8.
  - Ghi nhãn nơ-ron "ReLU: $\max(0,\cdot)$" để giải nghĩa ReLU ở lần dùng đầu mà không thêm ký hiệu nội dòng.
  - Viết đủ câu "chính sách tham lam là $\pi_*$".
- `L08-2-03`:
  - Vẽ mạng nhận cặp hai lần với cùng $o=1$: $(1,\mathrm{ch})\to\tfrac{11}4$, $(1,\mathrm{nh})\to\tfrac72$, gặp nhau ở nút "cực đại". Bên phải, $\hat v$ nhận $o=1$ và trả một số, không có gì để so.
  - Thêm **liên hệ thực tế**: "Mạng tích chập của DQN trên Atari là mạng Q một lần tính, một đầu ra mỗi hành động." Trang đang ở 25 âm tiết nên còn chỗ, nếu rút các nhãn hình dài (mục 6).

### 3.5 `L08-2-13`, `L08-2-12`: câu dẫn sang mạch 3 còn chỗ mơ hồ; chưa ghi cơ chế tham số chung
**Tiêu chí:** Ý đồ của mạch, Mạch dẫn dắt, Từ lý thuyết đến thuật toán.

- `L08-2-13`:
  - "giữ nhãn cố định một chu kỳ" → "giữ mục tiêu cố định trong nhiều bước". Chu kỳ đồng bộ thuộc mạch 3; "nhãn" nên gọi đúng tên đã định nghĩa là "mục tiêu".
  - Đổi tên hàng một thành "mẫu liền nhau tương quan: cùng vùng Mát". Như vậy tính chất "tương quan" mà phần lõi đòi có tên trên mặt trang, và vẫn không gọi 6/6 là hệ số tương quan.
  - Thêm cột cơ chế hoặc ghi vào ô: "$\theta_{\mathrm{nh}}$ chung cho Mát và Nóng".
  - Thêm câu nối đầu trang (hiện trang chỉ có bảng): "**Nhận xét.** Hai đo lường cho hai điều cần thêm."
- `L08-2-12`: chuyển "$1{,}15<\tfrac54$ … $2{,}02>\tfrac54$" vào khối hiển thị thứ hai:
  $$\tD{Q_\theta(2,\mathrm{nh})}=2\theta_{\mathrm{nh}}:\quad1{,}15<\tfrac54\ (n=5),\qquad2{,}02>\tfrac54\ (n=6)$$
  Khối này nêu ngay cơ chế tham số chung và đưa số ký hiệu nội dòng từ 5 xuống 3.

### 3.6 `L08-2-11`: chưa nối với cột cuối bảng chạy tay
**Tiêu chí:** Mạch dẫn dắt.

Lượt chạy thật đã cho thấy mục tiêu của $\tau_0$ đổi sau mọi bước ($\tfrac52,\tfrac{21}8,\tfrac{97}{32},\tfrac{21}8$), nhưng `L08-2-11` không nhắc lại. Sửa như sau:
- Câu đầu: "Cột cuối bảng chạy tay: mục tiêu của $\tau_0$ đổi sau mọi bước. Để tách ảnh hưởng ấy, dùng lại $\tau_0$ từ $\theta=0$."
- Đưa "$\theta_{\mathrm{nh}}$ tăng $\tfrac12$ mỗi bước, không chặn, dù $q_*=\tfrac72$ ở đây" vào hình: một vạch ngang nét đứt "$q_*=\tfrac72$" và nhãn "không chặn". Việc này đổi được số ký hiệu nội dòng từ 7 xuống 4. Câu "Bước tăng $q$ bao nhiêu…" viết bằng chữ "dự đoán", "mục tiêu".

### 3.7 `L08-2-14`: lời giải chưa phân biệt phương án A với B; quá nhiều ký hiệu
**Tiêu chí:** Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.

- Đặt bốn phương án trong một khối hiển thị "A. $0$  B. $\tfrac74$  C. $2$  D. $\tfrac94$".
- Lời giải trong khối thứ hai: $q'=\tfrac14,\ y'=\tfrac94,\ \delta'=2$.
- Chữ: "**Lời giải:** C. Bước nhỏ hơn vẫn tăng mục tiêu và dự đoán bằng nhau. A coi một bước đưa dự đoán tới mục tiêu; B giữ mục tiêu cũ; D lấy mục tiêu mới làm sai số."

Số ký hiệu nội dòng giảm từ khoảng 12 xuống 4.

### 3.8 Văn phong và tên gọi (sửa nhỏ, nhưng thuộc yêu cầu của tác giả)
**Tiêu chí:** Mạch dẫn dắt, Hiểu trực quan thuật toán.

- `L08-2-06`: "(b) Trường hợp riêng: …" (nhãn ngoài danh sách, câu cụt) → "(b) Với lô một mẫu và mạng không tầng ẩn, Q-learning bán gradient của Bài 07 là trường hợp riêng của bước này." Thêm "$(y_i-q_i)(0-\nabla_\theta q_i)$" làm dòng giữa của khối `aligned` để thấy $\tfrac12$ và $\operatorname{sg}$ biến đi đâu.
- `L08-2-08`: "Mỗi chuyển: hai lần tính xuôi, một lần lan truyền ngược." → "Mỗi chuyển cần hai lần tính xuôi, là hai nhánh của hàm mất mát, và một lần lan truyền ngược (backpropagation)."
- `L08-2-09`:
  - Ghi chú dòng đầu listing: "▷ $K$: số lượt; $\theta_0$, $\varepsilon_k$, $\alpha$ cho trước".
  - Câu cờ: "$Z$: cờ kết thúc, tắt phần bootstrap; $U$: cờ cắt ngắn, chỉ dừng lượt."
  - Bảo đảm dấu `[đổi]` chỉ thành `span.line-changed`, không in chữ lên trang.
- `L08-2-00`: dòng khóa 4 "học từng chuyển với mạng cho lại số của Bài 07" chỉ đúng với mạng không tầng ẩn → "học từng chuyển với mạng không tầng ẩn cho lại số của Bài 07".

## 4. Trình tự NT-RL-14 theo mười bước

| Bước | Vị trí | Kết luận |
|---|---|---|
| 1 Bài toán | `L08-1-05`, `L08-1-06` | Đúng vị trí (theo bảng 1.10 của phần chung). |
| 2 Ví dụ | `L08-1-07`, câu hỏi `L08-1-08` | Đúng. |
| 3 Ứng dụng có nguồn | `L08-1-09` | Đúng vị trí. Phần chung ghi "Ghi chú diễn giả của `L08-1-09` có năm và Nguồn". Nếu tên Mnih và cộng sự (2015) vẫn chưa lên mặt trang thì điểm trừ lần trước còn nguyên (ngoài phạm vi chấm mạch 2). |
| 4 Tính chất | `L08-2-01`–`L08-2-07` | Đúng. Trong khung khái niệm của hàm mất mát, phi ví dụ (`07`) đứng sau tính chất (`06`). Đây là lệch có lý do, vì phi ví dụ cần công thức gradient; không trừ, nhưng nên ghi rõ "dùng công thức của Mệnh đề" ở `07`. |
| 5 Ý tưởng và một cập nhật tính tay | `L08-2-08` | Đạt; có câu "tương tự … nhưng …". |
| 6 Listing và chạy tay ngay sau, hiện dần | `L08-2-09` → `L08-2-10` | Đạt; hàm con có tên; bảng hiện từng hàng. |
| 7 Cài đặt | ghi chú diễn giả `L08-2-09` | Vòng rút gọn không bắt buộc. Một dòng liên hệ thực tế về dừng gradient (mục 3.1) sẽ lấp chỗ này trên mặt trang. |
| 8 Đánh giá | `L08-2-11`–`L08-2-13`; chi phí ở `L08-2-08` | Đạt, vượt mức "một dòng" của vòng rút gọn. |
| 9 Giới hạn mở cải tiến | `L08-2-13` | Đạt; cần sửa "một chu kỳ" (mục 3.5). |
| 10 Câu hỏi, bài tập | `L08-2-14`, `L08-2-15` | Đạt. Bài tập 08.3 khớp ghi chú, có thêm $\alpha=\tfrac14$ mà lời giải ngầm dùng. |

**Lệch trình tự:** mạch 2 không có chỗ lệch NT-RL-14 nào. Các điểm trừ của "Mạch dẫn dắt" là chỗ chuyển thiếu lý do: `L08-2-05`, `L08-2-11` và `L08-2-13`.

**Ghi sổ lệch giữa hai tệp storyboard** (sửa để người dựng deck không làm theo bản cũ):
- Phần chung §1.5, hàng "9 giới hạn có số", cột cách làm thô ghi `L08-2-08`. Nội dung đó ở `L08-1-08`; `L08-2-08` nay là trang ý tưởng.
- §1.3 và §1.7 ghi dòng thay số $L_B$ trên $\tau_0$ ở `L08-2-05`. Nay dòng đó ở `L08-2-06`, trừ khi làm fragment số trong hình hai nhánh (mục 3.1).
- §1.7 ghi Hệ quả 08.3 có dòng "vì" ở `L08-2-04`, nhưng mặt trang không có.
- §1.8 ghi tên tiếng Anh của tầng ẩn và tầng ra ở `L08-2-01`, ghi $e_a$ ở `L08-2-04`. Mặt trang đặt tên tiếng Anh ở `L08-2-02` và dùng $e_o$.

## 5. Khung khái niệm, yêu cầu tác giả, ranh giới, giả thiết

- **Mạng Q:** định nghĩa ✓, ví dụ ✓, phi ví dụ vi phạm đúng một thuộc tính ✓, tính chất (trường hợp riêng) ✓. **Liên hệ thực tế chưa có trên mặt trang**, sửa ở mục 3.4.
- **Hàm mất mát TD:** định nghĩa ✓, ví dụ ✓, tính chất ✓, phi ví dụ ✓ (phi ví dụ cần nói "chỉ bỏ $\operatorname{sg}$"). **Liên hệ thực tế chưa có trên mặt trang**: `F.mse_loss`, `torch.no_grad()` chỉ ở ghi chú diễn giả. Có thể ghi một dòng ở `L08-2-05` sau khi hình thay dòng chú giải: "Khi cài đặt, mục tiêu được tính ngoài đồ thị đạo hàm."
- **"Trường hợp riêng":** `L08-2-04` có ở tiêu đề, cần có trong hộp. `L08-2-06` có nhưng dưới nhãn không được phép. Trường hợp riêng của DQN thuộc `L08-3-12`.
- **Ranh giới:** không định nghĩa lại Q-learning hay bán gradient ✓; không nêu nội dung Bài 09 ✓. "Hai nguồn bất ổn" chưa được tách khỏi "bộ ba bất ổn" trên mặt trang. Nếu `L08-2-13` không còn chỗ, nên nói ở `L08-3-17`.
- **Giả thiết:** không có câu nào nói bộ nhớ hay việc trộn mẫu tạo dữ liệu độc lập ✓. Quỹ đạo sáu chuyển được ghi "giả sử" ✓; có thể thêm "có xác suất dương" theo Ví dụ 08.7.

## 6. Mật độ

**Ký hiệu nội dòng (trần 4):**

| Trang | Số ký hiệu | Cách sửa |
|---|---|---|
| `L08-2-05` | 5 | mục 3.1 |
| `L08-2-07` | 5 | mục 3.2 |
| `L08-2-11` | 7 | mục 3.6 |
| `L08-2-12` | 5 | mục 3.5 |
| `L08-2-14` | ≈ 12 | mục 3.7 |
| `L08-2-15` | ≈ 10 | đưa dữ kiện $\tau_1$, $\theta=(0;0)$, $\alpha=\tfrac14$ vào một khối hiển thị; các câu (a)–(c) gọi "tham số chậm" bằng chữ |

**Nhãn hình dài hơn 5 âm tiết.** Số "đo" của storyboard chưa cộng các nhãn này, nhưng nhiều alt có nhãn dài: "một lần tính cho mọi hành động" (`01`); "phép cực đại cần |A| lần tính", "không so được hành động khi không có mô hình" (`03`); "đầu vào chỉ thị, mỗi cặp một tham số", "Ghi khung trong là trường hợp riêng" (`04`); "từ đó ở Nóng chọn nhanh", "Theta chậm giữ 5/8, không đổi" (`12`). Ước lượng `01` lên khoảng 46, `03` khoảng 42, `12` khoảng 47, đều vượt trần 40. Cần rút mọi nhãn về ≤ 5 âm tiết hoặc bỏ chữ trùng với dòng trên trang. Việc này cũng tạo chỗ cho câu liên hệ thực tế ở `03`.

## 7. Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Có một câu hỏi về tính nhất quán với ghi chú, không tính vào điểm:

- Định nghĩa 08.2 của ghi chú viết thuộc tính "đầu vào là quan sát: không qua một hàm đặc trưng chọn tay". Hệ quả 08.3 lại gọi $\theta_a^\top x(o)$, với $x$ cố định, là mạng Q không tầng ẩn. Mục 3.3 đề xuất viết trên trang "mạng không tầng ẩn nhận đầu vào $x(o)$". Tác giả có đồng ý sửa ghi chú theo cùng cách hiểu (coi $x(o)$ là quan sát đưa vào mạng) để mặt trang và ghi chú khớp nhau không?

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: thấy rõ vì sao cần mạng và vì sao cần hai cơ chế, nhưng lý do viết bán gradient thành hàm mất mát (`L08-2-05`) và nghĩa của "một chu kỳ" (`L08-2-13`) không rút ra được từ trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: listing, ý tưởng và bảng chạy tay khớp nhau, nhưng bước then chốt (dừng gradient chặn đường đạo hàm qua mục tiêu) vẫn chỉ có công thức ở `L08-2-05` và thiếu $\nabla y$ ở `L08-2-07`. |
| Mạch dẫn dắt | 8 | Mốc 8: không lệch NT-RL-14 và mỗi trang đẩy câu hỏi thêm một bước, còn chỗ chuyển thiếu lý do ở `L08-2-05` (không câu nối) và `L08-2-11` (không nối với cột cuối bảng chạy tay). |
| Trực quan hóa | 8 | Mốc 8: các hình mục tiêu di động, trôi tham số và hai mũi tên gradient mang ý chính, nhưng quá trình tạo hàm mất mát ở `L08-2-05` chưa được vẽ và hình `L08-2-03` chưa có số. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8: bảng chạy tay và hai phép đo cho đường tính đầy đủ, còn $e_o$ (`L08-2-04`), $\nabla y$ (`L08-2-07`) và tám tham số (`L08-2-02`) chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: Mệnh đề gradient có dòng chứng minh, mục tiêu di động có lý do hệ số, nhưng Hệ quả "hàm tuyến tính và bảng là trường hợp riêng" (`L08-2-04`) chưa có dòng "vì" trên mặt trang. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8: hai hàm con gắn với định nghĩa mục tiêu và Mệnh đề gradient, hai phép đo dẫn tới hai cơ chế, còn vai trò cờ cắt ngắn và tham số $K$ ở `L08-2-09` chưa gắn với tính chất nào trên trang. |
