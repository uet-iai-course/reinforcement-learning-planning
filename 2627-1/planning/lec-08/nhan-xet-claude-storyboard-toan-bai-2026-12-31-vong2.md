# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-08/storyboard.md` tại `4813a34` cộng thay đổi chưa commit; 71 trang (L08-2-15, L08-3-21, L08-4-07, L08-5-07, L08-5-08, L08-1-10, L08-6-03, L08-1-03, L08-4-03, L08-2-01, L08-2-07, L08-3-07, L08-3-08, L08-2-08, L08-3-01, L08-3-16, L08-5-01, L08-5-03, L08-5-06, L08-3-17, L08-3-20, L08-4-01, L08-5-04, L08-5-05, L08-2-05, L08-2-10, L08-2-11, L08-2-12, L08-2-14, L08-3-11, L08-3-12, L08-3-03, L08-3-04, L08-5-02, L08-3-18, L08-3-19, L08-4-04, L08-4-06, L08-6-06, L08-1-05, L08-1-06, L08-1-07, L08-1-09, L08-2-13, L08-2-09, L08-3-09, L08-3-10, L08-3-13, L08-3-14, L08-3-15, L08-4-05, L08-2-04, L08-2-06, L08-3-06, L08-1-02, L08-2-02, L08-2-03, L08-3-05, L08-4-02, L08-1-08, L07-1-08, L08-3-02, L08-1-01, L08-1-04, L08-6-02, L08-2-00, L08-3-00, L08-4-00, L08-5-00, L08-6-00, L08-6-01).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-toan-bai-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 08, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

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
Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.
Mặt trang và hình dự kiến của mọi mạch (không có ghi chú diễn giả) ở `storyboard-cac-mach.md`; dùng tệp này để kể lại và chấm cả bài.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-4-07). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Bài 08 (bản sau chỉnh sửa): kế hoạch chung và mạch truyện cả bài

Tôi đã đọc `storyboard-chung.md`, toàn bộ `storyboard-cac-mach.md` (mục "Mặt trang", hình dự kiến, mục 4–9, "Hình cần vẫn"), `nhan-xet-truoc.md`, và đối chiếu `ghi-chu.md` ở các mục 1–5, Đọc thêm, Tóm tắt. Tôi tính lại các bảng chạy tay: `L08-2-10`, `L08-3-02`, `L08-3-11`, `L08-4-04`, `L08-5-05`, `L08-5-08` và bảng $\kappa_C$ ở `L08-3-19` đều đúng.

---

## 1. Kể lại như sinh viên

*Chỉ dựa trên mục "Mặt trang" và hình dự kiến.*

### 1.1 Ý đồ của bài

Ở Bài 07 em học Q-learning bán gradient với hàm tuyến tính trên đặc trưng chọn trước. Trên Atari, mỗi quan sát có 28 224 số nên không bảng nào lưu được, còn đặc trưng chọn tay thì phụ thuộc từng trò. Ngay trên xe đua, đặc trưng mức nóng chỉ cho "luôn chậm" hoặc "luôn nhanh", không cho được $\pi_*$. Bài này thay hàm tuyến tính bằng mạng Q tự học đặc trưng và viết mục tiêu Q-learning thành hàm mất mát. Cách học từng chuyển cho lại đúng số của Bài 07 nhưng có hai nguồn bất ổn. DQN thêm bộ nhớ phát lại và mạng mục tiêu, có bằng chứng thực nghiệm trên Atari, nhưng vẫn không bảo đảm hội tụ. Hai cải tiến cuối đổi cách tính bước và đổi đầu vào.

- Vì sao ngay ở mở đầu phải lo "ổn định": trang `L08-1-02` chỉ ghi "Cách học này có đủ bộ ba bất ổn". Trang không nêu ba yếu tố, cũng không nói mạng phi tuyến vẫn giữ cả ba. Một sinh viên đã quên Bài 07 thì **không rút ra được từ trang chiếu** (`L08-1-02`, `L08-1-10`). Ý này chỉ lên mặt trang ở `L08-3-17`.
- Trang định nghĩa bài toán không nói "không có đặc trưng chọn trước" và không nhắc mạng nơ-ron. Vì vậy em không thấy bài toán khác Bài 07 ở đâu, ngoài chữ "lớn" (**không rút ra được từ trang chiếu**, `L08-1-06`).

### 1.2 Các phương pháp

**Mạng Q (`L08-2-01`–`L08-2-04`).**
- *Ý tưởng:* để các tầng ẩn tự học đặc trưng từ quan sát, rồi cho một giá trị với mỗi hành động.
- *Các bước:* đưa mức nóng vào mạng. Hai nơ-ron ẩn biến nó thành chỉ thị "đang Mát" hay "đang Nóng". Tầng ra đọc chỉ thị và cho giá trị của chậm và của nhanh. Chọn hành động có giá trị lớn hơn.
- *Vì sao giải được:* hàm tuyến tính buộc hiệu nhanh − chậm cùng dấu ở hai trạng thái. Tầng ẩn tách hai trạng thái, nên thứ tự hai hành động đảo được.
- *Khác Bài 07:* đặc trưng được học cùng tầng ra. Bỏ tầng ẩn thì được đúng hàm tuyến tính của Bài 07, và các lượt chạy tay dùng mạng này để đối chiếu.
- Định nghĩa đòi "nhận thẳng quan sát $o$", nhưng Hệ quả nói hàm tuyến tính trên đặc trưng $x$ cố định cũng là mạng Q không tầng ẩn. Hàm trên đặc trưng chọn tay có "nhận thẳng quan sát" không? **Không rút ra được từ trang chiếu** (`L08-2-01`, `L08-2-04`).

**Hàm mất mát TD với dừng gradient (`L08-2-05`–`L08-2-07`).**
- Với mỗi mẫu: lấy phần thưởng, cộng giá trị tốt nhất ở quan sát kế đã chiết khấu (bỏ phần này nếu quan sát kế kết thúc), được mục tiêu. Lấy đầu ra của hành động đã làm, được dự đoán. Bình phương hiệu, lấy trung bình trên lô.
- Khi lấy đạo hàm, coi mục tiêu là hằng. Vì vậy chỉ đầu ra của hành động đã làm bị sửa. Gradient đầy đủ thì còn kéo cả giá trị "chậm ở Nóng" xuống, dù mẫu nói về "nhanh ở Mát".

**Q-learning trực tuyến với mạng (`L08-2-08`–`L08-2-15`).**
- *Ý tưởng:* như Bài 07, nhưng mỗi bước là một bước gradient trên lô chỉ gồm chuyển vừa thu.
- *Các bước:* chọn hành động ε-tham lam, thực hiện, tính mục tiêu, so với dự đoán, đi một bước gradient. Nếu kết thúc hoặc hết giờ thì sang lượt mới.
- Lượt 1 cho $(\tfrac58;-5)$, đúng như Bài 07.
- Phép đo thứ nhất: dùng lại một chuyển ba lần, dự đoán tăng bao nhiêu thì mục tiêu tăng bấy nhiêu, sai số giữ 2.
- Phép đo thứ hai: sáu chuyển liền ở Mát làm hành động tham lam ở Nóng đổi sang nhanh, trong khi bảng Q chỉ đổi một ô.
- Mạch 2 đo "mẫu liền nhau" bằng "6/6 mẫu ở Mát", còn mạch 3 đo bằng "3/6 lô có hai chuyển liền nhau". Hai số đo hai thứ khác nhau, nên em không so được bộ nhớ đã giảm tương quan bao nhiêu (**không rút ra được từ trang chiếu**, `L08-2-12`, `L08-3-01`).

**Bộ nhớ phát lại (`L08-3-01`–`L08-3-04`).**
- *Ý tưởng:* giữ $N$ chuyển gần nhất và rút đều một lô, nên lô trộn được mẫu cũ (ví dụ mẫu Quá nhiệt của lượt trước) với mẫu mới.
- Quy tắc "luôn lấy hai mẫu mới nhất" thì không rút đều, và Nóng vẫn chọn nhanh.
- Mệnh đề: dưới bốn giả thiết, kỳ vọng mục tiêu trên mẫu cũ không phụ thuộc hành vi đã ghi mẫu, nên không cần tỉ số lấy mẫu quan trọng.
- Rút đều có làm mẫu trở nên độc lập cùng phân phối không? **Không rút ra được từ trang chiếu** (`L08-3-01`–`L08-3-04`). Ghi chú nói rõ là không (dòng 543).
- Vì sao mẫu ghi trước lần đồng bộ gần nhất chỉ cho kết luận gần đúng? Trang nêu kết luận nhưng không nêu lý do "$\theta^-$ đã học trên chính mẫu đó" (**không rút ra được từ trang chiếu**, `L08-3-04`).
- Ở `L08-3-02`, số $\tfrac{193}{16}$ biến thành $\tfrac{193}{8}$ mà không ghi thừa số mức nóng 2. Em phải đoán.

**Mạng mục tiêu (`L08-3-05`–`L08-3-07`).**
- *Ý tưởng:* một bản sao của mạng tạo mục tiêu, đứng yên $C$ bước tối ưu rồi mới chép lại.
- Hình hai ô ở `L08-3-06` cho thấy sai số $2,\tfrac32,\tfrac98$ khi giữ nhãn, so với $2,2,2$ khi học trực tuyến.
- $C=1$ là trường hợp không có mạng mục tiêu. Cờ kết thúc tắt bootstrap, cờ cắt ngắn thì không.

**DQN (`L08-3-08`–`L08-3-14`).**
- *Vòng thu thập:* mạng chọn hành động, môi trường trả kết quả, mẫu sáu thành phần được lưu vào bộ nhớ, đặt lại lượt nếu cần.
- *Vòng tối ưu:* khi bộ nhớ đủ $N_{\mathrm{start}}$ mẫu và $t$ chia hết cho $F$, rút lô, tính mục tiêu bằng $\theta^-$, đi một bước gradient, tăng $k_{\mathrm{opt}}$, kiểm tra đồng bộ.
- Bảng chạy tay có cột $\theta^-$, nên em thấy vì sao mục tiêu của $\tau_0$ đổi từ 2 sang $\tfrac{79}{32}$ sau lần đồng bộ.
- Với bộ nhớ một ô, lô một mẫu, đồng bộ mỗi bước, DQN trở về Q-learning trực tuyến.
- Vì sao phải chờ $N_{\mathrm{start}}$ mẫu, vì sao chỉ tối ưu mỗi $F$ bước: **không rút ra được từ trang chiếu** (`L08-3-09`, `L08-3-14`). Ghi chú có lý do ở Nhận xét 08.14.
- DQN cho $\theta_{\mathrm{nh}}=-\tfrac{129}{64}$ chứ không phải $-5$. Điều đó nói gì? Và vì sao cả hai cách vẫn không đạt $\pi_*$: do thuật toán hay do mạng không tầng ẩn? **Không rút ra được từ trang chiếu** (`L08-3-11`).

**Đánh giá DQN (`L08-3-15`–`L08-3-19`).**
- Chi phí: hai lần tính xuôi trên lô, một lần lan truyền ngược.
- 43/49 trò, Montezuma's Revenge 0 điểm.
- Phép thử loại bỏ: bỏ bộ nhớ hại hơn bỏ mạng mục tiêu ở bốn trò, và bảng không cho độ phân tán.
- DQN có đủ ba yếu tố bất ổn. Trên mảnh hai trạng thái, mỗi chu kỳ nhân $w$ với $\kappa_C>1$, nên mạng mục tiêu chỉ làm chậm sự phân kỳ.
- "Hơn phương pháp tốt nhất trước": các phương pháp đó là gì? Nếu là hàm tuyến tính trên đặc trưng chọn tay thì đây chính là bằng chứng cho mạch 1, nhưng trang không nói (`L08-3-15`).
- Việc định lý hội tụ của Bài 06–07 không áp dụng được, và bằng chứng ổn định chỉ là thực nghiệm, chỉ có ở khóa `L08-3-00` và ở `L08-6-03`. Không trang nội dung nào của mạch 3 nói ý này.

**SGD, RMSProp, Adam (`L08-4-01`–`L08-4-05`).**
- SGD nhân gradient với một bước học chung, nên tọa độ có gradient lớn gấp mười đi xa gấp mười.
- RMSProp giữ trung bình trượt của bình phương gradient từng tọa độ, chia bước cho căn của nó, nên hai tọa độ đi cùng độ dài.
- Adam giữ thêm trung bình trượt của gradient và hiệu chỉnh vì cả hai trung bình bắt đầu từ 0.
- Bộ tối ưu không đổi mục tiêu hay dữ liệu, nên trên mảnh hai trạng thái cả ba vẫn làm $w$ tăng.
- Tên SGD và RMSProp chưa được giải nghĩa trên trang (`L08-4-01`, `L08-4-02`).
- Vì sao Adam cần thêm $m$: **không rút ra được từ trang chiếu** (`L08-4-03`). Ở bước đầu $\hat m=g$, nên ví dụ không cho thấy tác dụng của $m$.
- $\rho$ nghĩa là gì, $\epsilon_{\mathrm{opt}}$ dùng để làm gì: chỉ thấy số, không thấy vai trò (`L08-4-02`).

**Chồng khung (`L08-5-01`–`L08-5-04`).**
- Một khung cho cùng vector giá trị khi bóng bay lên hay bay xuống. Bốn khung theo thứ tự thì phân biệt được, còn ảnh trung bình thì bỏ mất thứ tự.
- Mỗi bước, bỏ khung cũ nhất và nối khung mới vào cuối: $[2,3,4,5]\to[3,4,5,6]$.
- Vì sao một khung làm kỳ vọng mục tiêu phụ thuộc hành vi: thiếu câu "tỉ lệ bay lên/bay xuống sau cùng một khung do hành vi quyết định" (`L08-5-01`).
- Vì sao bốn khung vẫn chưa bảo đảm Markov: **không rút ra được từ trang chiếu** (`L08-5-02`).

**Cắt phần thưởng (`L08-5-03`–`L08-5-05`).**
- Em gặp `clip_reward(R)` trong listing ở `L08-5-03` mà chưa biết nó làm gì và vì sao cần. Đến `L08-5-04` em mới đoán được qua ví dụ $2,1,2,-10\to1,1,1,-1$, và đến `L08-5-05` mới biết lý do (thưởng các trò khác thang). Thứ tự **giới hạn → ý tưởng → listing** bị đảo (`L08-5-03`–`L08-5-05`).
- Sau cắt, hai hành động ở Mát ngang giá trị. "Luôn chậm" trở thành tối ưu nhưng mất $\tfrac32$ theo thưởng gốc.
- Dòng "Thử $v=(2;2)$" kết thúc ở $(2;2)$ mà không nói "nên $(2;2)$ là nghiệm của phương trình Bellman tối ưu" (`L08-5-05`).

### 1.3 Các công thức chính

| Công thức (trang) | Kể lại được | Chỗ thiếu |
|---|---|---|
| $y_i$, $q_i$, $L_B$ (`L08-2-05`) | phần thưởng; $\gamma$ giảm trọng số tương lai; $1-Z_i$ tắt tương lai khi kết thúc; cực đại ở quan sát kế; $q_i$ chọn đầu ra của $A_i$; $\operatorname{sg}$ giữ giá trị, đạo hàm 0; thay số $L_B=2$ ở `L08-2-06` | đủ |
| $-\nabla L_B=\frac1{\lvert B\rvert}\sum\delta_i\nabla q_i$ (`L08-2-06`) | sai số nói nâng hay hạ; $\nabla q_i$ nói tham số nào đổi; thay số $(0;\tfrac{17}8)$ | (b) "trường hợp riêng" không có dòng "vì" |
| $\theta_{A_t}\leftarrow\theta_{A_t}+\alpha\delta_t o_t$ (`L08-2-10`) | chỉ tọa độ của hành động đã làm đổi, tỉ lệ với mức nóng | đủ |
| $\mathbb E[y_i\mid o,a]$ (`L08-3-03`) | kỳ vọng theo động lực, không chứa hành vi | không nói vì sao giả thiết về $\theta^-$ hỏng với mẫu cũ (`L08-3-04`) |
| $y_i$ của DQN (`L08-3-07`) | ba nhãn; thay số $\tau_0$, $\tau_3$ | đủ |
| $\kappa_C$ (`L08-3-18`) | $2\gamma$: nhãn gấp bao nhiêu lần $w^-$; $(2\gamma-1)(1-\alpha)^C$: phần còn chưa khớp; thay số $\tfrac{39}{32}$ | $w=0$ là điểm bất động: chưa nêu |
| RMSProp (`L08-4-02`) | $g_j$; $\sqrt{\nu_j}$ là thang của tọa độ; thay số $(\tfrac12;-\tfrac12)$ | vai trò của $\rho$, $\epsilon_{\mathrm{opt}}$ |
| $\hat m$, $\hat\nu$ (`L08-4-03`, `L08-4-04`) | hiệu chỉnh bù việc bắt đầu từ 0; thay số $\hat m=g$ | vai trò của $m$ |
| $\varphi_t$ (`L08-5-02`) | khung cũ nhất đến khung hiện tại; $28\,224$ nối về `L08-1-05` | đủ |
| phép thử $v=(2;2)$ (`L08-5-05`) | từng $q$ sau cắt | thiếu câu kết luận "là nghiệm" |

---

## 2. Các đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| Đổi thứ tự mạch 1 thành bài toán → ví dụ (2.1, bước 1) | Đã làm | Atari → Định nghĩa → xe đua là phi ví dụ → câu hỏi → ứng dụng. Thứ tự tốt hơn bản trước. |
| `L08-1-02` nhắc bộ ba bất ổn, nói mạng phi tuyến vẫn còn | Làm một phần | Có "đủ bộ ba bất ổn" nhưng không nêu ba yếu tố, không có vế "mạng phi tuyến vẫn còn". |
| Câu hỏi trung tâm bớt hứa hẹn | Chưa làm | Vẫn "để việc học ổn định". Câu trả lời có điều kiện ở `L08-6-03` bù được phần nào. |
| `L08-2-04`: "lượt chạy tay dùng mạng không tầng ẩn" | Đã làm | Câu đầu trang và hình ba khung đã đổi nhãn (H3). Còn thiếu câu kết ở `L08-3-11`, xem mục 6. |
| `L08-1-08`: điều kiện hòa | Đã làm | "Với $w_{\mathrm{ch}}\ne w_{\mathrm{nh}}$". |
| `L08-1-09`: nguồn Mnih và cộng sự (2015) trên mặt trang | Chưa làm | Nguồn vẫn chỉ ở ghi chú diễn giả. TD-Gammon đã bỏ. |
| Đổi thứ tự hai hàng ở `L08-2-13` | Đã làm | Nay khớp thứ tự mạch 3. Thứ tự trang `L08-2-11`/`L08-2-12` vẫn ngược, chỉ là tinh chỉnh. |
| Cặp hình mục tiêu di động / cố định (`L08-2-11`, `L08-3-06`) | Đã làm tốt | H7 cùng trục, cùng màu, mỗi lần cập nhật hiện dần. |
| `L08-3-01`: "3/6 lô liền nhau" | Làm một phần | Có số, nhưng thiếu mốc so sánh "trực tuyến: luôn kề nhau" và thiếu câu "dữ liệu vẫn phụ thuộc nhau". |
| `L08-3-11`: cột $\theta^-$, phép tính $\tfrac{79}{32}$ | Đã làm tốt | Đây là sửa đổi giá trị nhất của bản này. |
| `L08-3-11`: câu "mẫu Quá nhiệt chỉ nửa lô" | Chưa làm | |
| `L08-3-00`: bỏ "chỉ làm phân kỳ chậm lại" | Đã làm | Khóa cuối nay là "DQN không có bảo đảm hội tụ tổng quát". |
| `L08-3-02`: ô đầu ghi "lượt trước"; phi ví dụ là quy tắc chứ không phải lô | Đã làm | |
| `L08-3-04`: giới hạn của mẫu cũ | Làm một phần | Có câu "chỉ còn gần đúng" nhưng thiếu lý do. Hình đã bỏ (lệch 16), lý do bỏ hợp lý. |
| `L08-3-06`: phi ví dụ "bản sao cập nhật giữa chu kỳ" | Đã làm | |
| `L08-3-13`: tách `gather` và `torch.no_grad()` | Đã làm | |
| `L08-3-14`: "khoảng" cho số bước tối ưu | Đã làm | |
| `L08-3-16`: điều kiện đo | Đã làm | Nhịp kiểm định bị bác vì ghi chú không có. Lý do đúng. |
| Bước 8: chệch–phương sai, điểm bất động | Bị bác (lệch 16, mục 8.9) | Lý do "ghi chú không có" chỉ đúng một phần. Ghi chú có câu "không tạo mẫu độc lập cùng phân phối" (dòng 543), "nguồn khác chính sách thứ hai: dữ liệu của $\theta$ cũ" (dòng 576), và ở Đọc thêm có "Cỡ mẫu hiệu dụng", "Độ trễ của mạng mục tiêu", xác suất lô kề nhau $2/N$ (dòng 1307–1319). Xem mục 6. |
| Mạch 4: $\nu=0$, bỏ qua $\epsilon_{\mathrm{opt}}$, câu khởi tạo kéo về 0, điều kiện "mục tiêu theo $w$ hiện hành" ở `L08-4-05` | Đã làm | Vai trò của $\rho$ và của $m$ vẫn thiếu. |
| Mạch 5: chạy tay chồng khung (H8) | Đã làm tốt | Lệch lớn nhất của bản trước đã được sửa. |
| Mạch 5: lý do cắt thưởng trước phép tính | Làm một phần | Lý do lên trang nhưng đứng ở `L08-5-05`, sau listing và sau chạy tay. |
| Mạch 5: giản lược phép thử Bellman; dòng $\tfrac32$ | Đã làm | |
| Mạch 5: phi ví dụ đảo thứ tự khung | Đã làm | Hàng dưới của H3. |
| `L08-5-01`: câu nối 4 → 5 | Chưa làm | |
| Sơ đồ neo ghi vai trò từng cải tiến | Chưa làm | |
| Mục tiêu năm dòng | Đã làm | Dòng 4 "không ngăn phân kỳ" thiếu phạm vi, dòng 5 thiếu chữ "của". |
| Giải thích tên ReLU, SGD, RMSProp | Chưa làm | Mục 1.8 của kế hoạch còn hứa giải nghĩa SGD ở `L08-4-01`. |
| Lời giải viết tắt ("A nhãn yên, B giữ…") | Chưa làm | `L08-2-14` vẫn vậy. |
| `L08-6-00`: khóa là kiến thức | Đã làm | |
| `L08-6-01`: thêm cột Bảo đảm | Đã làm | Nhưng nay thiếu cột "Quy tắc cập nhật" (TB32). |
| `L08-6-03`: nhắc hai cải tiến | Chưa làm | |
| `L08-6-04`: câu vận dụng | Đã làm tốt | Ba câu kiểm ba phân biệt khác nhau. |
| `L08-6-06`: "Lưu ý:" chệch dương, không nêu bài sau | Đã làm | |
| Bố cục bốn mạch theo NT-RL-14 | Không trả lời | Mục 7 của storyboard không ghi lý do giữ sáu mạch. |

**Tóm lại:** bản này sửa được ba lỗi lớn nhất của lần trước: lượt chạy tay chồng khung, mạng mục tiêu hiện trong bảng chạy tay DQN, và các phi ví dụ vi phạm đúng một thuộc tính. Phần còn yếu là các điều kiện mà tác giả muốn có trên mặt trang (bộ nhớ không tạo mẫu độc lập cùng phân phối; mạng phi tuyến vẫn đủ bộ ba bất ổn), thứ tự của cắt phần thưởng, và mạch Tổng kết.

---

## 3. Mạch truyện của cả bài

### 3.1 Thứ tự các mạch

Chuỗi mở đầu → mạng Q và cách làm thô → DQN → bộ tối ưu → tiền xử lý → tổng kết là hợp lý. Mỗi mạch giữa mở bằng giới hạn có số của mạch trước:
- mức nóng cùng dấu ở hai trạng thái;
- $\delta(\tau_0)$ giữ 2, sáu mẫu ở Mát;
- gradient lệch mười lần;
- một khung không cho hướng bay.

Điểm mạnh nhất vẫn là xe đua đi xuyên bài với cùng một mạng không tầng ẩn. Nhờ đó mọi con số so được với nhau: $(\tfrac58;-5)$ của cách làm thô, $(\tfrac38;-\tfrac{129}{64})$ của DQN, $\tfrac{25}{64}$ của bài tổng hợp.

### 3.2 Câu hỏi và đầu ra từng mạch

| Mạch | Câu hỏi ngầm | Đầu ra trên mặt trang | Nhận xét |
|---|---|---|---|
| 1 | Vì sao cần mạng Q? | 28 224 số; mức nóng chỉ cho hai chính sách | Thiếu vế "phi tuyến vẫn đủ bộ ba bất ổn" (`L08-1-02`), nên chữ "ổn định" ở `L08-1-10` chưa có lý do trên trang. |
| 2 | Học mạng Q từ từng chuyển được không? | trùng Bài 07; hai nguồn bất ổn có số | Tốt. "Tương quan" được đo bằng hậu quả, không bằng một tỉ lệ so được với mạch 3. |
| 3 | DQN đổi hai việc gì, bảo đảm đến đâu? | hai cơ chế, chạy tay, trường hợp riêng, 43/49, phép thử loại bỏ, $\kappa_C>1$ | Bảng mạch hứa "trường hợp riêng cho lại $(\tfrac58;-5)$", nhưng `L08-3-12` không có số này. Thiếu câu "không tạo mẫu độc lập cùng phân phối". |
| 4 | Các tọa độ gradient khác thang thì bước thế nào? | ba mũi tên trên cùng lô; bộ tối ưu không đổi bài toán | Tốt. Vai trò của $m$ không có trên trang. |
| 5 | Mạng thiếu thông tin gì; thưởng khác thang thì làm gì? | chồng khung dịch một ô; $q_*$ sau cắt | Câu hỏi con thứ hai (cắt thưởng) không có trang mở giới hạn, xem 4.2. |
| 6 | DQN giải quyết đến đâu? | bảng phương pháp, kết quả chính, câu trả lời | Bảng thiếu cột quy tắc cập nhật; giới hạn không nối sang cải tiến kế tiếp; câu trả lời không nhắc hai cải tiến. |

### 3.3 Liên kết giữa các mạch

- **1 → 2:** tốt. `L08-1-08` có số, câu nối `L08-2-01` ngắn gọn.
- **2 → 3:** tốt. Bảng `L08-2-13` có cột "Điều cần thêm" khớp hai cơ chế. `L08-3-01` không có câu nối; người đọc dựa vào trang tiêu đề mạch. Tinh chỉnh: gắn biểu tượng "6/6 ở Mát" của `L08-2-12` vào hình bộ đệm.
- **3 → 4:** chấp nhận được, nhờ tiêu đề `L08-4-01`. Mạch 3 kết bằng phân kỳ, nên sinh viên vẫn có thể tưởng Adam được đưa vào để chữa phân kỳ. Câu kết `L08-4-05` gỡ hiểu nhầm này, nhưng đến muộn.
- **4 → 5: thiếu lý do.** Kế hoạch chung (`storyboard-chung.md`, mục 2, "Liên kết") ghi liên kết này nằm ở mặt trang `L08-4-05`, `L08-5-01`. Thực tế không trang nào có câu ấy: `L08-4-05` chỉ nói về bộ tối ưu, `L08-5-01` mở thẳng bằng hình.
- **5 → 6:** sơ đồ neo `L08-6-01` chưa cho thấy bộ tối ưu đổi **bước**, chồng khung đổi **đầu vào**, cắt thưởng đổi **phần thưởng**. Sinh viên dễ đọc thành ba phiên bản thay nhau.

---

## 4. Trình tự NT-RL-14 (mười bước)

### 4.1 Bảng kiểm

| Bước | Trang | Kết quả |
|---|---|---|
| 1. Bài toán | `L08-1-05`, `L08-1-06` | Đạt về vị trí. Định nghĩa trên mặt trang thiếu "không có đặc trưng chọn trước" (Định nghĩa 08.1). |
| 2. Ví dụ | `L08-1-07` | Đạt. $\alpha=\tfrac14$ đến `L08-2-08`, mạng không tầng ẩn đến `L08-2-04`. Chấp nhận được vì đều trước lượt chạy tay đầu tiên. |
| 3. Ứng dụng có nguồn | `L08-1-09` | **Thiếu nguồn trên mặt trang.** Yêu cầu nêu rõ "Atari, Mnih và cộng sự 2015". |
| 4. Tính chất | `L08-2-01`–`L08-2-07`; `L08-2-11`–`L08-2-13` | Đạt theo thiết kế của tác giả: hai tính chất được đo sau cách làm thô. |
| 5. Ý tưởng + một cập nhật tính tay | `L08-2-08`, `L08-3-08`, `L08-4-02`, `L08-5-02` | Đạt. |
| 6. Listing + chạy tay hiện dần | `L08-2-09`/`L08-2-10`, `L08-3-09`/`L08-3-10`/`L08-3-11`, `L08-4-03`/`L08-4-04`, `L08-5-03`/`L08-5-04` | Đạt. Mạch 5 nay chạy đúng thao tác chồng khung. |
| 7. Cài đặt | `L08-3-13`, `L08-3-14` | Đạt. |
| 8. Đánh giá | `L08-3-15`–`L08-3-19` | **Chưa đủ.** Có chi phí, thực nghiệm, phép thử loại bỏ, phạm vi bảo đảm. Thiếu chệch–phương sai, và thiếu câu "định lý hội tụ không áp, bằng chứng là thực nghiệm" trong mạch 3. |
| 9. Cải tiến | mạch 4, mạch 5 | Mạch 4 đạt. Mạch 5 đạt với chồng khung; **cắt thưởng đi ngược thứ tự** (listing → chạy tay → lý do). |
| 10. Câu hỏi, bài tập | `L08-2-14`/`L08-2-15`, `L08-3-20`/`L08-3-21`, `L08-4-06`/`L08-4-07`, `L08-5-06`–`L08-5-08` | Đạt về vị trí. Bài tổng hợp có lời giải, đặt cuối mạch nội dung cuối. |

### 4.2 Điểm trừ "Mạch dẫn dắt" do lệch trình tự

1. **`L08-5-03`–`L08-5-05`, cắt phần thưởng.** `clip_reward` có trong listing trước khi có giới hạn và định nghĩa, và lý do chỉ xuất hiện ở trang đánh giá.
   - *Sửa, không tốn âm tiết:* chuyển câu "Điểm thưởng giữa các trò Atari khác thang nên khó dùng chung một bước học." từ `L08-5-05` lên `L08-5-03`. Trang này đang ở 16, nên lên khoảng 33.
   - Thêm chú thích ▷ cho dòng 2.2: "▷ cắt phần thưởng (reward clipping): dương về 1, âm về −1". Chữ trong `<pre>` không tính âm tiết.
   - `L08-5-05` bớt được khoảng 17 âm tiết, dùng cho câu kết luận Bellman (mục 6).
2. **`L08-5-01`, chuyển 4 → 5 không có lý do.**
   - Thêm câu nối "Đổi bước không thêm thông tin: đầu vào vẫn là một khung."
   - Bỏ gạch đầu dòng 2 ("Cùng hành động vẫn dẫn tới hai khung kế khác nhau."), vì hình đã vẽ cột khung kế.
   - Viết lại gạch đầu dòng 3 thành "Giả thiết Markov của mệnh đề mẫu cũ không còn: tỉ lệ bay lên, bay xuống do hành vi quyết định." Câu này nối về `L08-3-03`, đúng như ghi chú §5 (dòng 966).
3. **`L08-1-09`, ứng dụng thiếu nguồn.** Viết dòng cuối thành "Mnih và cộng sự (2015): cùng kiến trúc, cùng siêu tham số cho 49 trò." Trang đang ở 22, còn nhiều chỗ.
4. **Bố cục mạch** (`storyboard-chung.md`, mục 1.10 và mục 2). NT-RL-14 quy định mỗi bài toán một mạch "tính chất + thuật toán chính", tiếp theo một mạch "cải tiến". Kế hoạch hiện có hai mạch `chinh` và hai mạch `cai-tien`, và không ghi lý do.
   - *Cách sửa trong luật:* gộp mạch 4 và 5 thành "Hai cải tiến của DQN". Gộp thêm mạch 2 và 3 nếu tác giả chấp nhận một mạch dài.
   - Mỗi lần gộp bỏ một trang tiêu đề mạch (`L08-5-00`, `L08-3-00`). Hai trang được giải phóng có thể dành cho trang "Đánh giá DQN: cái giá của hai cơ chế" (điểm 5 dưới đây) và trang giới hạn của cắt thưởng.
   - Nếu giữ sáu mạch, cần ghi lý do vào mục 7 của storyboard.
5. **Bước 8, đánh giá DQN.** Cần thêm một dòng định tính về chệch–phương sai, lấy từ phần chính của ghi chú:
   - bộ nhớ: lô ít liền nhau hơn nhưng mẫu không độc lập, và có thêm dữ liệu của $\theta$ cũ (dòng 543, 576);
   - mạng mục tiêu: nhãn đứng yên trong chu kỳ, nhưng là nhãn của $\theta^-$ cũ, và tại mốc đồng bộ mọi nhãn đổi cùng lúc (dòng 615).
   - Chỗ đặt dòng này: xem mục 6, đề xuất cho `L08-3-17`.

---

## 5. Yêu cầu chung của tác giả, ranh giới, giả thiết

| Yêu cầu | Kết quả | Trang |
|---|---|---|
| Bìa không có câu luận điểm | Đạt | `L08-1-01` |
| Khóa của trang tiêu đề mạch là kiến thức thu được | Đạt | `L08-2-00`–`L08-6-00` |
| Khung khái niệm: định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế | Đạt với mạng Q, hàm mất mát, bộ nhớ, mạng mục tiêu, RMSProp, chồng khung. Cắt thưởng có phi ví dụ chỉ ở ghi chú diễn giả. Cắt thưởng là khái niệm bổ sung, nên chỉ là tinh chỉnh. | — |
| "Trường hợp riêng" | Đạt ở `L08-2-04`, `L08-2-06`, `L08-3-06`, `L08-3-12`, `L08-4-03`. Có mâu thuẫn giữa Định nghĩa (thuộc tính 1) và Hệ quả, xem mục 6. | `L08-2-01`, `L08-2-04` |
| Câu đủ nghĩa, không cụm cụt | Còn sót, xem danh sách dưới bảng. | |
| Không mã nội bộ, không huy hiệu số | Đạt | |
| Tên được giải thích ở lần dùng đầu | Chưa đạt, xem danh sách dưới bảng. | |
| Ranh giới với Bài 06–07 | Đạt: chỉ "Nhắc lại", không định nghĩa lại. | |
| Ranh giới với Bài 09 | Đạt: chỉ có "Lưu ý:" về chệch dương ở `L08-6-06`. "Độ chệch dương" là tên mới chưa giải nghĩa; có thể thêm vế "cực đại trên các ước lượng có nhiễu thường lớn hơn cực đại thật" nếu ghi chú bổ sung. | `L08-6-06` |
| DQN không có bảo đảm hội tụ tổng quát | Đạt ở `L08-3-00`, `L08-6-01`, `L08-6-03`. Thiếu trong trang nội dung mạch 3. | |
| Bộ nhớ phát lại không tạo dữ liệu độc lập cùng phân phối | **Không có trên mặt trang** (ghi chú dòng 543 có). | `L08-3-01` |
| Mạng mục tiêu chỉ giữ mục tiêu cố định trong một chu kỳ | Đạt | `L08-3-00`, `L08-3-06`, `L08-6-03` |
| Số liệu Atari theo đúng điều kiện | Đạt ở `L08-3-16`. Trang `L08-3-15` không nêu nguồn. | |

**Cụm cụt còn sót:**
- "Markov, $p$ cố định;" (`L08-3-03`);
- "**Dấu:**" đứng trơ trước công thức (`L08-3-19`);
- "cả bốn", "không có" trong phương án (`L08-1-08`), nên viết "cả bốn chính sách", "không chính sách nào";
- "Ví dụ. $\tau_0$ ba lần" (`L08-3-06`);
- "A nhãn yên, B giữ $y=2$" (`L08-2-14`);
- "1, 2: mức nóng" (`L08-5-08`);
- mục tiêu 5 "Tính bước tối ưu thích nghi, tác động cắt phần thưởng" thiếu "của" (`L08-1-03`).

**Tên chưa được giải thích ở lần dùng đầu:**
- "mạng Q" ở `L08-1-03`, `L08-1-04`, `L08-1-05`. Mục 1.8 hứa giải nghĩa ở dòng "Ký hiệu:" của `L08-1-02`, nhưng mặt trang không có.
- ReLU (`L08-2-02`).
- SGD (`L08-4-01`; mục 1.8 hứa giải nghĩa ở đây).
- RMSProp (`L08-4-02`; chỉ có ở ghi chú diễn giả).
- "lan truyền ngược" (`L08-2-08`).

---

## 6. Góp ý theo trang (giữ 72 trang; mỗi đề xuất kèm chỗ bớt chữ)

### Ưu tiên 1: điều kiện và giả thiết

- **`L08-3-01` (bộ nhớ không tạo mẫu độc lập cùng phân phối; mốc so sánh tương quan).**
  - Đổi dòng cuối thành "Ba trong sáu lô vẫn có hai chuyển liền nhau: mẫu không độc lập." Thêm khoảng 3 âm tiết, trang lên khoảng 38.
  - *Hình:* trong `replay-ring-deck.svg`, cạnh nhóm "3/6", vẽ một dải nhỏ "trực tuyến: luôn kề" với tỉ lệ 1. Như vậy "1 → ½" so được với "6/6 ở Mát".
  - Ở `L08-3-14`, thêm vào hiển thị (không tính âm tiết) xác suất lô hai mẫu kề nhau $2/N=2\cdot10^{-6}$ với $N=10^6$ (ghi chú dòng 1317). Sinh viên thấy được tác dụng trộn tăng theo dung lượng.
- **`L08-1-02` (bộ ba bất ổn).**
  - Đưa "Q-learning bán gradient" vào tiêu đề ("Tiên quyết: Q-learning bán gradient"). Tiêu đề không tính âm tiết, bớt được khoảng 7.
  - Viết "Cách học này đủ bộ ba bất ổn (deadly triad): xấp xỉ hàm, bootstrap, khác chính sách." Trang khoảng 39.
  - Ở `L08-1-09` (đang ở 22), thêm "Mạng Q phi tuyến vẫn đủ ba yếu tố đó." Câu này cho câu hỏi trung tâm ngay sau một lý do trên mặt trang.
- **`L08-1-06` (định nghĩa bài toán).** Viết hộp thành "**Định nghĩa.** Từ quan sát $O_t$ lớn, không qua đặc trưng chọn trước, học $Q_\theta(o,a)$ để chính sách tham lam có lợi tức kỳ vọng cao." Bỏ "từ tương tác" để bù chữ; dòng giả thiết rút còn "$p$ cố định, không đọc được; $\mathcal A$ hữu hạn."
- **`L08-2-01`/`L08-2-04` (mâu thuẫn định nghĩa – hệ quả).** Thuộc tính 1 "nhận thẳng quan sát $o$" trái với "hàm tuyến tính trên $x$ cố định là mạng Q". Đề nghị viết Hệ quả trên mặt trang thành "Hàm tuyến tính của Bài 07 là mạng không tầng ẩn với đầu vào $x(o)$; trên xe đua $x(o)=o$, nên nó là mạng Q; bảng $Q$ dùng $x(o)=e_o$." Ghi chú cũng mang mâu thuẫn này (Định nghĩa 08.2 so với Hệ quả 08.3), xem mục 8.
- **`L08-3-04` (vì sao mẫu cũ chỉ gần đúng).**
  - Chuyển "Không cần tỉ số lấy mẫu quan trọng" vào tiêu đề: "Ý tưởng chứng minh: mẫu cũ không cần tỉ số lấy mẫu quan trọng".
  - Bước 3 viết "**Kỳ vọng:** khi $\theta^-$ cố định, $y_i$ là hàm của phần tiếp nối."
  - Mảnh hiện dần 5 viết "Mẫu ghi trước lần đồng bộ gần nhất đã góp vào $\theta^-$, nên kết luận chỉ gần đúng."
  - Phần chữ bớt ở tiêu đề bù phần thêm, nhưng trang vẫn sát trần 50, người dựng đo lại.
  - *Hình, không thêm trang:* trên `target-network-timeline.svg` ở `L08-3-05`, đặt hai chấm "mẫu cũ" (trước mốc $C$) và "mẫu mới" (sau mốc), với mũi tên nét đứt "đã học" từ mẫu cũ vào bậc $\theta^-$. Mọi nhãn ≤ 5 âm tiết.
- **`L08-3-17` (phạm vi bảo đảm và cái giá).**
  - Đưa câu dẫn vào tiêu đề: "Bộ ba bất ổn (deadly triad) trong DQN: đủ ba yếu tố".
  - Thân trang dùng chỗ trống cho "Định lý hội tụ của Bài 06–07 không áp; ổn định chỉ có bằng chứng thực nghiệm."
  - Dòng chệch–phương sai đặt ở ô bảng: hàng "khác chính sách" ghi "ε-tham lam; mẫu của $\theta$ cũ, không độc lập"; hàng "bootstrap" ghi "cực đại theo $\theta^-$ trễ tới $C$ bước".

### Ưu tiên 2: hiểu trực quan thuật toán

- **`L08-3-09`.** Hàng $N_{\mathrm{start}}$ của bảng ký hiệu ghi "số mẫu trước bước tối ưu đầu, để lô đầu không toàn mẫu đầu lượt" (Nhận xét 08.14). Rút dòng cuối thành "Dòng tô: khác Q-learning trực tuyến; $\lvert B\rvert\le N_{\mathrm{start}}\le N$." để bù chữ.
- **`L08-3-11`.**
  - Đưa phép tính $y(\tau_0)=\tfrac{79}{32}$ vào khối hiển thị.
  - Thay câu cuối bằng "Mẫu Quá nhiệt chỉ chiếm nửa lô, nên $\theta_{\mathrm{nh}}$ dừng ở $-\tfrac{129}{64}$, không về $-5$." (ghi chú Ví dụ 08.11).
  - Ở hàng $t=1$, ô "Lô" ghi "$\lvert\mathcal D\rvert=1<N_{\mathrm{start}}$".
- **`L08-3-12`.**
  - Thêm khối hiển thị (không tính âm tiết) "$N=\lvert B\rvert=N_{\mathrm{start}}=F=C=1$, lượt 1: $\theta=(\tfrac58;-5)$", tức đúng con số mà bảng mạch hứa.
  - Câu đầu trang viết thành dòng "vì": "Vì lô luôn là chuyển vừa thu và $\theta^-=\theta$ trước mỗi bước."
  - Thêm "Cả hai vẫn không đạt $\pi_*$: mạng không tầng ẩn giới hạn chính sách." Câu này khép vấn đề biểu diễn của mạch 1 và tránh hiểu nhầm "DQN sửa được giới hạn biểu diễn".
- **`L08-4-01`, `L08-4-02`.**
  - Dòng đầu `L08-4-01`: "Ví dụ. Hạ gradient ngẫu nhiên (SGD) trên lô $\{\tau_1,\tau_3\}$…". Trang lên khoảng 34.
  - Hiển thị `L08-4-01` ghi "$g=\nabla_\theta L_B=\dots$".
  - Tiêu đề `L08-4-02`: "RMSProp: chia bước cho căn trung bình bình phương gradient". Tiêu đề không tính âm tiết.
  - Chú giải thêm "$\rho$: phần giữ của trung bình cũ".
- **`L08-4-03`, vai trò của $m$.** Ghi chú không nêu lý do. Nếu tác giả không bổ sung, nên viết "Adam thêm $m$; với một bước, $\hat m=g$" để sinh viên không tìm một tác dụng mà trang không chứng minh.
- **`L08-2-02`.** "Tầng ẩn (hidden layer) ReLU, tức $\max(0;\cdot)$, biến mức nóng thành chỉ thị."
- **`L08-1-03`.**
  - Dòng 1: "Tính hàm mất mát TD của mạng Q (mạng nơ-ron cho mỗi hành động một giá trị) trên một lô." Trang mục tiêu đang ở 65, trần 80.
  - Dòng 4: "…không ngăn phân kỳ trên mảnh hai trạng thái."
  - Dòng 5: "…và tác động của cắt phần thưởng."

### Ưu tiên 3: liên kết ví dụ–toán và lời giải

- **`L08-3-02`.** Dòng thứ ba của hiển thị viết $\tfrac18\bigl(2\cdot1-\tfrac{193}{16}\cdot2\bigr)$, để thừa số mức nóng hiện ra như ở `L08-5-08`.
- **`L08-5-05`.** Sau khi chuyển câu lý do lên `L08-5-03`, thêm "$(2;2)$ thỏa phương trình Bellman tối ưu, nên là $v_*$ của bài toán đã cắt."
- **`L08-3-19`.** Mảnh hiện dần 4 viết "$C=1$: không có mạng mục tiêu. $w=0$ là điểm bất động, nhưng mỗi chu kỳ nhân $w\ne0$ với $\kappa_C>1$." Câu này thêm phần "điểm bất động" của bước 8 mà gần như không tốn chữ.
- **`L08-2-14`.**
  - Đưa dữ kiện vào hiển thị "$\alpha=\tfrac18$, $\tau_0$, $\theta=(0;0)$", câu hỏi còn "Sau một bước, $\delta(\tau_0)$ bằng bao nhiêu?".
  - Lời giải: "C. Dự đoán và mục tiêu cùng tăng $\tfrac14$, nên $\delta$ giữ 2. A: coi bước đưa dự đoán tới nhãn. B: giữ nhãn bằng 2. D: quên trừ dự đoán mới."
  - Lời giải hiện tại gán cả A lẫn B cho "nhãn đứng yên", nên không phân biệt được hai phương án.
- **`L08-4-06`.** Lời giải chưa nói B: "B: chia cho độ lớn gradient hai lần." (NT33: phân biệt từng phương án.) Để giữ trần 40, rút "$\hat m/\sqrt{\hat\nu}=g/\lvert g\rvert$" vào hiển thị.
- **`L08-3-15`.**
  - Thêm "(Mnih và cộng sự, 2015)" và vế "các phương pháp đó dùng đặc trưng chọn tay" (ghi chú dòng 83). Vế này khép vòng với mạch 1.
  - Bỏ câu "Cần hai bộ tham số và một bộ nhớ.", thay bằng hàng bảng "bộ nhớ | 2 bộ tham số, $N$ mẫu".

### Ưu tiên 4: mạch Tổng kết

- **`L08-6-01`.**
  - Thêm cột "Quy tắc cập nhật" (TB32). Nội dung định tính: "bước gradient, nhãn theo $\theta$" / "bước gradient trên lô, nhãn theo $\theta^-$" / "chia bước theo từng tọa độ" / "DQN trên $\varphi$, thưởng cắt".
  - Sửa cột Giới hạn để mở cải tiến kế tiếp: hàng DQN "một bước học chung"; hàng RMSProp/Adam "đầu vào vẫn một khung". Chuyển "không bảo đảm hội tụ" sang cột Bảo đảm.
  - Bù chữ bằng cách rút ô "không tầng ẩn: cho lại Bài 07" thành "cho lại Bài 07", "chồng bốn khung, thưởng đã cắt" thành "chồng khung, thưởng cắt".
  - *Hình neo:* tô ba khối cải tiến theo ba màu nhạt, mỗi khối một nhãn ≤ 5 âm tiết "đổi bước", "đổi đầu vào", "đổi phần thưởng". Thêm dưới khối cuối giới hạn "chưa Markov".
- **`L08-6-03`** (đang ở 79).
  - Rút gạch đầu dòng 1 thành "Mạng có tầng ẩn tự học đặc trưng."
  - Gộp gạch đầu dòng 2 và 3 thành "Rút đều trộn mẫu cũ; mạng mục tiêu giữ nhãn trong một chu kỳ."
  - Thêm "Bộ tối ưu và chồng khung đổi bước, đổi đầu vào; không thêm bảo đảm."

### Nhất quán trong kế hoạch chung (không trừ điểm, nhưng dễ làm người dựng nhầm)

- Mục 1.8 hứa dòng "Ký hiệu:" ở `L08-1-02` giải nghĩa mạng Q, TD, $O_t$, $Q_\theta$, $\mathbf q_\theta$, và hứa giải nghĩa SGD ở `L08-4-01`. Mặt trang không có các giải nghĩa này.
- Mục 1.11 đặt `anchor-chain-l6.svg` ở `L08-6-02`, trong khi danh sách trang đặt ở `L08-6-01`. Các trường "Lý do" và "Liên kết" của `L08-6-01` và `L08-6-02` bị tráo cho nhau.
- Mục 1.5, hàng "9 giới hạn có số", cột cách làm thô dẫn `L08-2-08`. Giới hạn của mức nóng thực ra nằm ở `L08-1-08`. Nhận xét trước đã nêu, chưa sửa.
- Bảng mạch, hàng 3, ghi đầu ra "trường hợp riêng cho lại $(\tfrac58;-5)$", nhưng mặt trang `L08-3-12` không có số này.
- Liên kết 4 → 5 dẫn `L08-4-05`, `L08-5-01`, nhưng cả hai trang đều không có câu nối.
- Cụm khái niệm mạch 4 có chỗ sót "; , ghi chú diễn giả". Thời lượng mạch 4 ghi "cài đặt 2" dù không có trang cài đặt.

---

## 7. Câu hỏi cho tác giả

1. **Kết quả học của mạng có tầng ẩn.** Sinh viên thấy mạng hai nơ-ron *biểu diễn* được $\pi_*$, nhưng không lần nào thấy nó được *học*. Đưa một dòng kết quả kiểu "DQN với mạng hai nơ-ron ẩn đạt $\pi_*$ sau … lượt" sẽ thêm một cách tham số hóa thứ hai của ví dụ chung (TB25), và ghi chú cũng chưa có số này. Tác giả có muốn giữ khoảng trống này, hay bổ sung vào ghi chú như một dòng kết quả? Tôi không trừ điểm vì thiếu lượt chạy này.
2. **Nội dung "Đọc thêm" có dùng được trên mặt trang không?** Phần định lượng của chệch–phương sai (cỡ mẫu hiệu dụng ≈ 1,13 cho bốn mẫu liền nhau; $\theta^-$ trễ $CF=4\cdot10^4$ bước) chỉ có ở Đọc thêm. Nếu P1 chỉ cho dùng phần chính của ghi chú, bước 8 chỉ đạt được ở mức định tính như mục 6 đề xuất. Tôi chỉ trừ điểm phần định tính, vì phần đó có trong phần chính.
3. **"Tệp bài tập" ở NT-RL-14.** `L08-2-15`, `L08-3-21`, `L08-4-07` nêu bài 08.3–08.5 của ghi chú, không phải của `exercises.md` (08.7–08.10, đang viết). Nếu luật hiểu "tệp bài tập" là `exercises.md`, ba trang này cần đổi đề. Tôi không trừ điểm vì chưa rõ cách hiểu.
4. **Mâu thuẫn trong ghi chú.** Định nghĩa 08.2 đòi "không qua một hàm đặc trưng chọn tay", còn Hệ quả 08.3 coi $\theta_a^\top x(o)$ với $x$ cố định là mạng Q. Nên sửa một trong hai câu trong ghi chú, để mặt trang `L08-2-01`, `L08-2-04` không phải chọn bên.

---

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8 → 9: lý do của từng mạch và chuỗi giới hạn → cải tiến kể lại được từ mặt trang, nhưng chữ "ổn định" ở mở đầu còn thiếu lý do (bộ ba bất ổn với mạng phi tuyến, `L08-1-02`) và định nghĩa bài toán thiếu "không có đặc trưng chọn trước" (`L08-1-06`). |
| Hiểu trực quan thuật toán | 8 | Mốc 8: DQN kể lại được bằng lời và khớp lượt chạy tay có cột $\theta^-$, nhưng lý do của $N_{\mathrm{start}}$, $F$ (`L08-3-09`), của $m$ trong Adam (`L08-4-03`), và nghĩa của `clip_reward` trước khi dùng (`L08-5-03`) chưa có trên trang. |
| Mạch dẫn dắt | 7,5 | Mốc 7 → 8: các mạch nối bằng giới hạn có số, nhưng chuyển 4 → 5 thiếu lý do (`L08-5-01`), cắt thưởng đi ngược trình tự (`L08-5-03`–`L08-5-05`), bước 8 thiếu chệch–phương sai, `L08-1-09` thiếu nguồn và bố cục sáu mạch lệch NT-RL-14. |
| Trực quan hóa | 8,5 | Mốc 8 → 9: H7, H8 và bảng có cột $\theta^-$ mang ý chính, nhưng quá trình "mẫu cũ trước mốc đồng bộ" (`L08-3-04`) và vai trò của ba cải tiến trên sơ đồ neo (`L08-6-01`) vẫn chỉ viết bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8 → 9: mọi công thức chính có dòng thay số đúng, nhưng thừa số mức nóng ở `L08-3-02`, vai trò của $\rho$, $\epsilon_{\mathrm{opt}}$ (`L08-4-02`) và kết luận Bellman ở `L08-5-05` còn phải đoán, nên ý 3 của mục Kể lại chưa đầy đủ. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: Mệnh đề 08.9 và 08.16 có trực giác và ý tưởng chứng minh, nhưng câu "mẫu cũ chỉ gần đúng" thiếu lý do (`L08-3-04`), Hệ quả 08.13 và Mệnh đề 08.5(b) thiếu dòng "vì" trên mặt trang (`L08-3-12`, `L08-2-06`). |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: hai nguồn bất ổn sinh ra hai cơ chế và các dòng tô của listing, nhưng điều kiện $\lvert\mathcal D\rvert\ge N_{\mathrm{start}}$, $t\bmod F=0$ (`L08-3-09`) và dòng `clip_reward` (`L08-5-03`) chưa gắn với một tính chất đã nêu. |
