# Nhận xét của Claude CLI (thay Codex): mạch 3 "DQN: bộ nhớ phát lại và mạng mục tiêu", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `556c5e4`; 22 trang (L08-3-00, L08-3-01, L08-3-02, L08-3-03, L08-3-05, L08-3-04, L08-3-08, L08-3-09, L08-3-10, L08-3-11, L08-3-12, L08-3-13, L08-3-14, L08-3-15, L08-3-16, L08-3-06, L08-3-07, L08-3-18, L08-3-19, L08-3-17, L08-3-20, L08-3-21).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-31-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "DQN: bộ nhớ phát lại và mạng mục tiêu" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-08-deep-q-learning.html#/3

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

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 22 trang của phần này, đúng thứ tự trình chiếu (L08-3-00, L08-3-01, L08-3-02, L08-3-03, L08-3-05, L08-3-04, L08-3-08, L08-3-09, L08-3-10, L08-3-11, L08-3-12, L08-3-13, L08-3-14, L08-3-15, L08-3-16, L08-3-06, L08-3-07, L08-3-18, L08-3-19, L08-3-17, L08-3-20, L08-3-21), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-3-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản chỉnh sửa lần 3: mạch 3 "DQN: bộ nhớ phát lại và mạng mục tiêu" (L08-3-00 … L08-3-21)

Tôi đã đọc đủ 22 ảnh theo thứ tự trình chiếu, rồi đối chiếu với `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Mọi con số trên mặt trang đều được tính lại và đều đúng:
- L08-3-02: $97/32$, $-193/16$, $-111/64$ và $(177/256;\,41/32)$.
- L08-3-04: $2,\ 3/2,\ 9/8$ và $7/8$.
- L08-3-08: bước $(1/4;1/4)$.
- L08-3-11: cả bảng chạy tay đến $(3/8;-129/64)$.
- L08-3-14: $|B|/F=8$.
- L08-3-16: các tỉ số đều khớp bảng.
- L08-3-18 và L08-3-19: $\kappa_2=39/32$; đồ thị có các điểm $1{,}60$, $1{,}49$ và $117/64$.
- L08-3-20: $\kappa_4=687/512$.
- L08-3-21: $\theta^-=(1/4;11/16)$, mục tiêu $43/16$, và cách dùng $1-\max(Z,U)$ cho 2.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch trước đo được hai nguồn bất ổn của Q-learning trực tuyến với mạng. Nguồn thứ nhất là mẫu liền nhau: sáu chuyển ở Mát làm trạng thái Nóng đổi sang chọn nhanh, và phụ đề L08-3-01 nhắc lại điều này. Nguồn thứ hai là mục tiêu di động: mục tiêu tính bằng chính $Q_\theta$ nên đổi sau mỗi bước, như phụ đề L08-3-03 nói.

Mạch này thêm hai cơ chế, mỗi cơ chế chữa một nguồn. Bộ nhớ phát lại rút đều một lô. Mạng mục tiêu $\theta^-$ giữ mục tiêu đứng yên trong $C$ bước. Ghép hai cơ chế được DQN. Mạch chạy tay DQN trên lượt 1 và chỉ ra Q-learning trực tuyến là trường hợp riêng của nó.

Phần đánh giá đi qua cài đặt, cấu hình và chi phí trên Atari, phép thử loại bỏ, rồi điều kiện để mẫu cũ dùng được. Sau đó là giới hạn: trên mảnh hai trạng thái, mạng mục tiêu không ngăn phân kỳ với mọi $C$. Mạch khép lại bằng trang "phần đã xử lý và phần còn mở" (L08-3-17).

Tôi kể được ý đồ từ L08-3-00, từ phụ đề L08-3-01 và L08-3-03, và từ trạm dừng L08-3-17. **Không rút ra được từ trang chiếu (L08-3-17):**
- Bảng không có tiêu đề cột, nên phải tự đoán dòng nào "đã xử lý", dòng nào "còn mở".
- Dòng "bước học | chung mọi tọa độ" không nói vì sao bước chung là một vấn đề.

### 2. Từng phương pháp

**Bộ nhớ phát lại và lô rút đều (L08-3-01, L08-3-02)**
- *Ý tưởng:* giữ $N$ chuyển gần nhất. Mỗi lần học, rút đều $|B|$ mẫu thay vì chỉ học chuyển vừa thu.
- *Các bước:* chuyển mới ghi vào bộ đệm vòng, và khi bộ đệm đầy thì ghi đè lên mẫu cũ nhất. Khi học, chọn $|B|$ vị trí khác nhau sao cho mọi tổ hợp có cùng khả năng; với bốn ô và lô hai mẫu, mỗi lô có xác suất 1/6.
- *Vì sao giải được:*
  - Học trực tuyến thì lô luôn gồm các chuyển kề nhau (tỉ lệ 1); rút đều hạ tỉ lệ này xuống 3/6.
  - Lô rút đều lấy lại được chuyển Quá nhiệt cũ, nên Nóng quay về chậm ($\theta_{\mathrm{nh}}=-111/64$).
  - Phi ví dụ là lô hai chuyển mới nhất: nó vi phạm đúng thuộc tính "rút đều" và giữ Nóng ở nhanh.
- *Khác học trực tuyến:* dùng lại mẫu cũ, và lấy trung bình trên lô với hệ số $1/|B|$, hệ số này có chú thích trên trang.
- Kể lại được. Một chỗ nhỏ: $97/32$ ở L08-3-02 không có đường tính trên trang, phải lần lại cột cuối của L08-2-10.

**Mạng mục tiêu (L08-3-03, L08-3-05, L08-3-04)**
- *Ý tưởng:* tính mục tiêu bằng một bản sao $\theta^-$ được giữ yên, và chép $\theta$ sang $\theta^-$ mỗi $C$ bước gradient.
- *Các bước:* đường bậc thang ở L08-3-03 cho thấy $\theta$ đổi ở mọi bước, còn $\theta^-$ đứng yên rồi nhảy lên bằng $\theta$ ở mỗi mốc đồng bộ.
- *Vì sao giải được:* mục tiêu đứng yên thì mỗi bước nhân khoảng cách tới mục tiêu với $3/4$. Trên $\tau_0$, sai số giảm $2\to3/2\to9/8$, còn học trực tuyến giữ nguyên 2. Hai ô đồ thị đặt cạnh nhau ở L08-3-04 cho thấy điều này ngay.
- *Khác học trực tuyến:* "$C=1$ là không có mạng mục tiêu". Phi ví dụ "mạng nhỏ hơn" vi phạm đúng thuộc tính "cùng kiến trúc".
- Kể lại được.

**DQN (L08-3-08 … L08-3-11)**
- *Ý tưởng:* hai vòng chạy với hai bộ đếm. Vòng thu thập chọn hành động ε-tham lam theo $\theta$, lưu mẫu, và tăng $t$. Vòng tối ưu rút lô, tính mục tiêu bằng $\theta^-$, đi một bước gradient trên $\theta$, tăng $k_{\mathrm{opt}}$, và chép sang $\theta^-$ mỗi $C$ bước.
- *Các bước bằng lời:*
  1. Chọn hành động, thực hiện, rồi lưu mẫu.
  2. Nếu lượt kết thúc hay bị cắt ngắn thì bắt đầu lượt mới.
  3. Khi bộ nhớ có đủ $N_{\mathrm{start}}$ mẫu và đến lượt học: rút lô, tính mục tiêu theo $\theta^-$, cập nhật $\theta$, tăng $k_{\mathrm{opt}}$, rồi mới kiểm tra đồng bộ (L08-3-10 nói rõ thứ tự này).
- *Vì sao giải được:* các dòng được tô khớp với hai nguồn bất ổn. Dòng 2.2 và 2.4.1 xử lý mẫu liền nhau; dòng 2.4.2 và 2.4.4 xử lý mục tiêu di động. Chú thích ở dòng 2.4 giải thích $N_{\mathrm{start}}$.
- **Không rút ra được từ trang chiếu (L08-3-09, L08-3-14):** vì sao chỉ học mỗi $F$ bước môi trường. L08-3-14 cho hệ quả của $F$ ("rút trung bình 8 mẫu, mỗi mẫu rút khoảng 8 lần") nhưng không cho lý do.
- **Không rút ra được từ trang chiếu (L08-3-11):** hai câu kết nghĩa là gì.
  - "$\theta_{\mathrm{nh}}$ dừng ở $-129/64$, không về $-5$": đây là ưu điểm hay nhược điểm? Học trực tuyến cho $Q(\mathrm N,\mathrm{nh})=-10$, đúng bằng $q_*$; DQN chỉ cho khoảng $-4$.
  - "Cả hai cách": hai cách nào?
  - "khác $\pi_*$": do DQN, hay do mạng không tầng ẩn không biểu diễn được $\pi_*$ (L08-1-08)? Sinh viên dễ hiểu sai thành "DQN thất bại".
- Chỗ phải đoán nhỏ (L08-3-11): ở bước $t$ thì chuyển $\tau_{t-1}$ được lưu. Ý này chỉ suy ra được từ hàng $t=1$.

**Trường hợp riêng (L08-3-12):** $N=1$ thì lô chính là chuyển vừa thu; $C=1$ thì mục tiêu tính bằng $\theta$ hiện hành. Khi đó DQN cho lại $(5/8;-5)$. Kể lại được. Trang không nói vì sao cần thêm $N_{\mathrm{start}}=F=1$, nhưng ý này dễ đoán.

**Mẫu cũ dùng được (L08-3-06, L08-3-07)**
- Một mẫu có hai phần. Cặp $(o,a)$ do hành vi cũ chọn, và hành vi cũ chỉ quyết định tần suất của cặp đó trong bộ nhớ. Phần tiếp nối do $p(\cdot\mid o,a)$ sinh ra.
- Đã biết $\theta^-$ thì mục tiêu chỉ là hàm của phần tiếp nối, nên không cần tỉ số lấy mẫu quan trọng.
- Hình mới có số của $\tau_0$: (M, nhanh), (2, N, 0), $\theta^-=(3/8;15/32)$, $y=79/32$. Điểm này tốt.
- **Không rút ra được từ trang chiếu (L08-3-07):**
  - "$\tau_0$ đã góp vào $\theta^-$ của $t=4$, nên kết luận gần đúng" không nói giả thiết nào bị vi phạm. Đó là giả thiết thứ ba, "$\theta^-$ không phụ thuộc phần tiếp nối".
  - Hình vẽ ô $A'_i$ "không dùng", nhưng listing (L08-3-09) không lưu $A'$. Sinh viên sẽ thắc mắc mẫu có chứa $A'$ hay không.

**Đánh giá (L08-3-13 … L08-3-19)**
- Cài đặt và cấu hình: kể lại được.
- Phép thử loại bỏ: bỏ bộ nhớ hại hơn bỏ mạng mục tiêu ở bốn trò, Seaquest thì ngược lại. Kể lại được, nhưng phải tự đảo nghĩa "Chỉ mạng mục tiêu" thành "bỏ bộ nhớ".
- **Không rút ra được từ trang chiếu (L08-3-15):** vì sao con số 0 điểm ở Montezuma's Revenge đáng nêu.
- **Không rút ra được từ trang chiếu (L08-3-16):** "Mỗi tổ hợp thử ba bước học", vậy ô bảng ứng với bước học nào.
- **Không rút ra được từ trang chiếu (L08-3-14 và L08-3-16):** L08-3-14 ghi $T=5\cdot10^7$ *bước*, mỗi bước 4 khung thô; L08-3-16 ghi $10^7$ *khung*. Sinh viên không biết phép thử loại bỏ dài bằng 1/5 hay 1/20 thời gian huấn luyện chính.
- Phản ví dụ: trong một chu kỳ, $w$ đuổi theo một mục tiêu đứng yên; mỗi lần đồng bộ đẩy mục tiêu ra xa 0, nên mỗi chu kỳ $w$ bị nhân với $\kappa_C>1$. Đồ thị mới ở L08-3-19 cho thấy rõ quá trình này. Kể lại được.

### 3. Từng công thức chính

- **Mục tiêu DQN (L08-3-05).**
  - (1) $R_i$ là thưởng; $\gamma$ chiết khấu phần tương lai.
  - (2) $1-Z_i$ tắt phần tương lai khi lượt kết thúc; cờ cắt ngắn không tắt phần này.
  - (3) là giá trị tốt nhất ở quan sát kế, đọc từ $\theta^-$.
  - Có hai dòng thay số: $\tau_0$ cho $y=2$, $\tau_3$ cho $y=-10$. Phụ đề nói chỗ khác duy nhất so với học trực tuyến là thay $\theta$ bằng $\theta^-$. **Đủ.**
- **Cập nhật trên lô (L08-3-02, L08-3-08).** $\delta$ là mục tiêu trừ dự đoán; $1/|B|$ lấy trung bình trên lô; $o$ là gradient theo tọa độ của hành động đã chọn. Mỗi thành phần có ngoặc chú thích và dòng thay số. **Đủ.** Ngoặc "M, nh" ở L08-3-08 nằm dưới $(0;1)$, nhưng trang không gọi $(0;1)$ là gradient của dự đoán.
- **Phép co (L08-3-04).** Vế trái là khoảng cách tới mục tiêu 2 sau một bước. $1-\tfrac14$ là phần còn lại sau bước học $\alpha$. $1\cdot\theta_{\mathrm{nh}}$ có ngoặc "$q(\tau_0)$". **Đủ.**
- **Kỳ vọng của mục tiêu (L08-3-06).** Vế trái giờ đã lấy điều kiện theo $\theta^-$. Vế phải là trung bình theo động lực của thưởng cộng giá trị tốt nhất ở quan sát kế. Trường hợp $\tau_0$ nằm trong hình L08-3-07. **Đủ.**
- **Hệ số chu kỳ $\kappa_C$ (L08-3-18, L08-3-19).** (1) $2\gamma$ là hệ số của mục tiêu; (2) là phần chưa khớp sau $C$ bước. Có dòng thay số $\kappa_2=39/32$, có đồ thị, và có phép hồi quy đọc được như phép co ở L08-3-04. **Đủ.**

---

## Đối chiếu với nhận xét lần trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| Đ1. L08-3-11: nói rõ lô chọn sẵn, đổi câu kết, dải bộ đệm | **Một phần** | Cột đã đổi thành "Lô cho trước", tốt. Hai câu kết giữ nguyên: "Cả hai cách" vẫn mơ hồ, và trang chưa nói lý do biểu diễn của việc "khác $\pi_*$". Chưa có dải bộ đệm |
| Đ2. Trạm dừng cuối mạch | **Đã làm, cần tinh chỉnh** | L08-3-17 đã sang cuối mạch và thành trang "đã xử lý / còn mở", câu nối "bước học chung" đã về đây. Còn thiếu: tiêu đề cột, cách tách hai nhóm, đúng thuật ngữ ("mục tiêu đổi" thay cho "mục tiêu di động"), và cầu nối sang mạch 5 |
| Đ3. Mệnh đề mẫu cũ | **Phần lớn đã làm, làm tốt** | Có điều kiện $\theta^-$ ở vế trái. Giả thiết 2 viết lại thành "không nhìn phần tiếp nối". Hình có số $\tau_0$. Câu "Phép rút đều không nhìn nội dung mẫu" đã đủ nghĩa. Chưa chỉ ra giả thiết bị vi phạm |
| Đ4. Lý do của $F$ | **Một phần** | L08-3-14 có $|B|/F=8$ và "mỗi mẫu rút khoảng 8 lần" (có đường tính). Chưa nói vì sao $F>1$ |
| Đ5. Cài đặt: $\theta^-$ là bản sao | **Chưa làm** | |
| Đ6. Chi phí, phương sai, Montezuma | **Chưa làm** | |
| Đ7. Ô phép thử loại bỏ ứng với bước học nào | **Chưa làm** | |
| Đ8. Lý do chọn $\gamma=\tfrac34$ | **Một phần** | L08-3-19 có "với $\gamma=\tfrac12$ thì $\kappa_C=1$" nhưng chưa nối với $\gamma$ của xe đua |
| Đ9. Các chỉnh nhỏ | **Phần lớn đã làm** | L08-3-01 và L08-3-02 sửa đúng như đề xuất; L08-3-04 có ngoặc $q(\tau_0)$. Còn hai việc chưa làm: tiếng Anh của "tỉ số lấy mẫu quan trọng" (L08-3-07) và câu mở trang L08-3-14 |
| Hình L08-3-19 | **Đã làm, rất tốt** | Đồ thị đúng số liệu, có bậc thang mục tiêu $3/2\to117/64$ và vòng tròn đánh dấu lần đồng bộ |
| Hình L08-3-11, L08-3-12, L08-3-16 | **Chưa làm** | |

Tóm lại, ba việc lớn của vòng trước đã làm: trạm dừng, ví dụ cho mệnh đề, và hình phân kỳ. Phần còn lại tập trung ở bốn chỗ: câu kết của chạy tay, các trang thực nghiệm (L08-3-14 … L08-3-16), trang cài đặt, và cách trình bày trạm dừng.

---

## Kiểm trình tự NT-RL-14 (mười bước, cho cả bài)

| Bước | Trang | Trạng thái |
|---|---|---|
| 1. Bài toán | L08-1-05, L08-1-06 | Có |
| 2. Ví dụ chung | L08-1-07 ($\gamma=\tfrac12$, $\alpha=\tfrac14$, mạng không tầng ẩn là trường hợp riêng trùng Bài 07) | Có |
| 3. Ứng dụng có nguồn | L08-1-09 | Có |
| 4. Tính chất đo bằng số | Cách làm thô ở L08-2-08 … L08-2-10; hai tính chất ở L08-2-11 … L08-2-13 | Có |
| 5. Ý tưởng kèm một cập nhật tính tay | Hai thành phần theo khung khái niệm ở L08-3-01 … L08-3-04; ý tưởng ghép ở L08-3-08 | Có |
| 6. Listing chia hàm con có tên | L08-3-09, L08-3-10 | Có |
| 7. Chạy tay hiện dần, ngay sau listing | L08-3-11, 5 lượt bấm | Có |
| 8. Cài đặt, không có đoạn mã | L08-3-13, L08-3-14 | Có. Thiếu điểm lưu ý riêng của DQN |
| 9. Đánh giá | Chi phí: L08-3-15. Thực nghiệm: L08-3-16. Mẫu cũ: L08-3-06, L08-3-07. Không hội tụ: L08-3-18, L08-3-19. Chệch lên: L08-3-17 | **Thiếu phương sai.** Chưa có câu nêu mỗi chu kỳ hồi quy về đâu (vai trò của điểm bất động) |
| 10. Cải tiến, rồi bài tập | Mạch 4, 5 đi vòng rút gọn; câu hỏi L08-3-20; bài tập L08-3-21; bài tổng hợp có lời giải ở L08-5-08 | Có |

**Điểm trừ "Mạch dẫn dắt":**
- **Bước 9 (L08-3-15, L08-3-17):** không có dòng nào về phương sai. Không có câu nói mục tiêu mà mỗi chu kỳ hồi quy về là gì, dù mệnh đề L08-3-06 đã đủ để nói.
- **L08-3-16 → L08-3-06:** từ bảng thực nghiệm nhảy sang mệnh đề lý thuyết mà không có câu chuyển.
- **L08-3-17 → mạch 4, mạch 5:** trạm dừng chỉ mở mạch 4 (dòng "bước học"). Không dòng nào mở mạch 5, dù chính mệnh đề L08-3-06 cần "quan sát Markov" và L08-5-01 viện dẫn giả thiết này.
- **L08-3-13 → L08-3-14:** trang cấu hình chưa có lý do để xem, ví dụ để thấy thang thời gian thực của $F$, $C$, $N$.

---

## Kiểm các yêu cầu khác của tác giả

| Yêu cầu | Kết quả |
|---|---|
| Dòng khóa của trang tiêu đề là kiến thức thu được | Đạt: L08-3-00 có 5 cụm |
| Khung khái niệm cho bộ nhớ phát lại | Đủ: định nghĩa ở L08-3-01; ví dụ và phi ví dụ (vi phạm đúng thuộc tính "rút đều") ở L08-3-02; tính chất 3/6 ở L08-3-01 và mẫu cũ ở L08-3-06; thực tế $N=10^6$ ở L08-3-14 |
| Khung khái niệm cho mạng mục tiêu | Đủ: định nghĩa ở L08-3-03; ví dụ, phép co và phi ví dụ "mạng nhỏ hơn" ở L08-3-04; tính chất ở L08-3-18; thực tế $C=10^4$ |
| Chữ "trường hợp riêng" | Đạt: L08-3-00, L08-3-12 |
| Giả thiết đúng như ghi chú | Đạt: "không độc lập cùng phân phối" (L08-3-01); "đứng yên một chu kỳ" (L08-3-00, L08-3-17); "không bảo đảm hội tụ tổng quát"; "điểm lượt trung bình cao nhất qua các lần kiểm định" (L08-3-16). Cần đối chiếu đơn vị khung hay bước giữa L08-3-14 và L08-3-16 |
| Ranh giới với Bài 07 và Bài 09 | Đạt: "phép cực đại có thể chệch lên", không nêu tên phương pháp của Bài 09 |
| Thuật ngữ gọi đúng tên | Chưa đạt ở L08-3-17: "mục tiêu đổi" phải là "mục tiêu di động" (đã định nghĩa ở L08-2-11, L08-2-13) |
| Câu đủ nghĩa | Còn chưa đạt: "Cả hai cách" (L08-3-11); dòng Montezuma (L08-3-15); các ô L08-3-17 là cụm không có tiêu đề cột |
| Tên giải thích ở lần đầu | "tỉ số lấy mẫu quan trọng" (L08-3-07) chưa có tiếng Anh hay "Nhắc lại:" |

---

## Điểm mạnh

- Số liệu xuyên suốt và ăn khớp giữa các trang. $\theta=(5/8;33/32)$ ở L08-3-02 lấy đúng hàng $\tau_2$ của L08-2-10. $\theta^-=(3/8;15/32)$ và $79/32$ của L08-3-11 được dùng lại ở L08-3-07 và L08-5-04.
- Đồ thị mới ở L08-3-19 biến chứng minh thành hình nhìn được. Bậc thang tím là mục tiêu, đường xanh đuổi theo nó, vòng tròn đánh dấu lần đồng bộ. Đặt cạnh đường không có mạng mục tiêu, hình cho thấy ngay "chậm hơn nhưng vẫn tăng".
- L08-3-07 nay có trường hợp $\tau_0$ với đủ số. Mệnh đề trừu tượng trở thành một mẫu cụ thể: ô nào do hành vi cũ chọn, ô nào do môi trường sinh, và ô nào ($\theta^-$) cho ra $79/32$.
- Hai ô đồ thị ở L08-3-04 và đường bậc thang ở L08-3-03 vẫn là hai hình mang ý chính của mạng mục tiêu.

---

## Vấn đề còn lại và đề xuất, theo thứ tự ưu tiên

**Đ1. Câu kết của chạy tay không nói kết quả nghĩa là gì (L08-3-11).** Tiêu chí: Hiểu trực quan thuật toán, Liên kết ví dụ–toán. Trang đang ở khoảng 34 âm tiết, nên đề xuất thay chữ chứ không thêm chữ:
- Câu 1 thay bằng một câu nối bảng với hai cơ chế: "Ở $t=3$ mục tiêu vẫn theo $\theta^-=0$ dù $\theta$ đã đổi; ở $t=4$ lô học lại $\tau_0$ cũ cùng $\tau_3$."
- Câu 2 thay bằng: "Mạng không tầng ẩn không biểu diễn được $\pi_*$, nên DQN và học trực tuyến đều chọn chậm."
- Hai câu mới dài khoảng 28 âm tiết, tương đương hai câu cũ. Ý "mẫu Quá nhiệt chỉ góp nửa lô" đã có ở công thức L08-3-02.

**Đ2. Trạm dừng cần tách rõ hai nhóm và mở được cả hai mạch cải tiến (L08-3-17).** Tiêu chí: Ý đồ của mạch, Mạch dẫn dắt, Trực quan hóa. Thay bảng bằng hình (mô tả ở mục sau). Nhãn hình đến 5 âm tiết không tính vào số đếm, nên trang còn chỗ cho một câu:
- Đổi "mục tiêu đổi" thành "mục tiêu di động".
- Đổi "bước học | chung mọi tọa độ" thành "bước tỉ lệ thang gradient", đúng cụm ở sơ đồ L08-1-04 và L08-6-01.
- Thêm ô "quan sát phải Markov", ghi là giả thiết của mệnh đề mẫu cũ; ô này mở mạch 5.
- Thêm một câu nêu điểm cập nhật, để đủ bước 9: "Mỗi chu kỳ, $\theta$ hồi quy về mục tiêu theo $\theta^-$, trung bình theo tần suất $(o,a)$ trong bộ nhớ."

**Đ3. $F$ chưa có lý do, và đơn vị thời gian chưa thống nhất (L08-3-14, L08-3-16).** Tiêu chí: Từ lý thuyết đến thuật toán, Liên kết ví dụ–toán.
- Thay gạch đầu dòng ở L08-3-14 bằng: "$F=4$: bốn bước môi trường mới có một bước tối ưu, nên mỗi bước môi trường tốn trung bình $|B|/F=8$ lần xuôi–ngược thay vì 32; mỗi mẫu được rút khoảng 8 lần." Câu này nêu lý do chi phí, và trang vẫn dưới 40 âm tiết.
- Đặt cùng đơn vị cho L08-3-14 và L08-3-16, bước hoặc khung, theo đúng cách ghi chú đọc chữ "frames" của Mnih và cộng sự (2015). Nếu là bước thì L08-3-16 ghi "$10^7$ bước, 1/5 của $T$".

**Đ4. Trang chi phí thiếu phương sai và dòng Montezuma cụt (L08-3-15).** Tiêu chí: Mạch dẫn dắt (bước 9).
- Bỏ dòng "DQN hơn … ở 43 trò", vì L08-1-09 đã có đúng câu này. Chỗ trống dành cho hai câu:
  - "Lô $|B|$ mẫu tốn gấp $|B|$ lần một mẫu; đổi lại, gradient trung bình trên lô ít dao động hơn."
  - "DQN được 0 điểm ở Montezuma's Revenge, trò cần một chuỗi dài hành động mới gặp thưởng đầu tiên."
- Câu thứ hai nêu một giới hạn mà không nêu tên bài sau. Có thể thêm một hàng so sánh "học trực tuyến | 2 xuôi, 1 ngược trên 1 mẫu", lấy từ L08-2-08, nếu còn chỗ.

**Đ5. Phép thử loại bỏ (L08-3-16).** Trang "So sánh …" có trần 80, hiện khoảng 45 âm tiết, nên còn chỗ.
- Đổi tiêu đề cột thành "bỏ mạng mục tiêu" và "bỏ bộ nhớ", cho khớp tiêu đề trang và câu kết. Sinh viên không phải tự đảo nghĩa "Chỉ …".
- Viết rõ ô lấy giá trị nào. Chú thích của bài báo nói mỗi tổ hợp thử ba bước học và báo điểm trung bình cao nhất. Nếu ghi chú đọc cùng cách thì ghi "ô: cao nhất qua ba bước học và các lần kiểm định".
- Thêm câu chuyển sang L08-3-06: "Hai thành phần có ích trên năm trò; bằng chứng thực nghiệm này không thay được bảo đảm lý thuyết."

**Đ6. Trang cài đặt chưa có điểm riêng của DQN (L08-3-13).** Trang chỉ khoảng 25 âm tiết. Thêm hàng: "chép $\theta$ thành bản sao riêng $\theta^-$ | $\theta^-$ đổi cùng $\theta$, thành $C=1$". Có thể thêm hàng "chưa học khi $|\mathcal D|<N_{\mathrm{start}}$ | lô đầu chỉ gồm vài mẫu đầu".

**Đ7. L08-3-07: gọi tên giả thiết bị vi phạm và ô $A'_i$.**
- Câu cuối thay bằng: "$\theta^-$ của $t=4$ đã học phần tiếp nối của $\tau_0$ ở $t=2$: giả thiết cuối chỉ đúng gần đúng." Độ dài tương đương câu cũ.
- Nhãn ô gạch chéo đổi thành "$A'$: không lưu, không dùng", cho khớp với bộ sáu $(O,A,R,O',Z,U)$ ở LƯU-MẪU.
- Thêm "(importance sampling ratio)" vào tiêu đề. Tiêu đề không tính âm tiết.

**Đ8. Các chỉnh nhỏ.**
- L08-3-02: thêm ngoặc dưới $97/32$ trong công thức hiển thị, ghi "$2+\tfrac12\cdot2\cdot\tfrac{33}{32}$". Công thức hiển thị không tính âm tiết.
- L08-3-08: viết "$\theta\leftarrow0+\tfrac14\cdot\tfrac12[\dots]$". Đổi ngoặc "M, nh" thành "$\nabla q$ ở (M, nh)", cho khớp dạng cập nhật $\theta+\alpha/|B|\sum\delta\nabla q$ ở L08-2-09.
- L08-3-19: "với $\gamma=\tfrac12$ **của xe đua** thì $\kappa_C=1$", để nối phản ví dụ với ví dụ chung và giải thích vì sao phải dùng $\gamma=\tfrac34$.

---

## Đề xuất hình (mô tả bằng lời)

- **L08-3-17, trạm dừng dạng hình.**
  - Trái là hai ô xanh, thu nhỏ từ hình L08-2-13. Ô "mẫu liền nhau" ghi "lô kề: $1\to3/6$" và dấu "giảm, chưa xóa". Ô "mục tiêu di động" ghi "$\delta$: $2,2,2\to2,\tfrac32,\tfrac98$" và dấu "đứng yên một chu kỳ".
  - Phải là bốn ô xám nét đứt: "bộ ba bất ổn: còn đủ", "cực đại: chệch lên", "bước tỉ lệ thang gradient", "quan sát phải Markov". Hai ô cuối có mũi tên ra mép phải, ghi "bộ tối ưu thích nghi" và "tiền xử lý ảnh", cùng kiểu với sơ đồ L08-1-04.
  - Dưới hình là câu về điểm cập nhật ở Đ2.
- **L08-3-11:** đầu mỗi hàng có một dải bốn ô nhỏ như L08-3-01. Ô đã có mẫu tô nhạt; hai ô của lô viền đậm.
  - $t=1$: tô một ô, không viền.
  - $t=2$: tô hai ô, viền $\tau_0,\tau_1$.
  - $t=3$: tô ba ô, viền $\tau_1,\tau_2$, có dấu đồng bộ.
  - $t=4$: tô bốn ô, viền $\tau_0,\tau_3$.
  - Sinh viên thấy ngay "bước $t$ lưu $\tau_{t-1}$" và vì sao $t=1$ chưa học.
- **L08-3-14, thước thời gian lồng nhau** đặt vào khoảng trống bên phải. Một trục log, từ trái sang phải:
  - 4 khung thô = 1 bước môi trường;
  - $F=4$ bước = 1 bước tối ưu;
  - $C=10^4$ bước tối ưu = 1 lần đồng bộ ($4\cdot10^4$ bước);
  - $N=10^6$ bước = bộ nhớ, bằng 1/50 của $T$;
  - $T=5\cdot10^7$.
  - Dưới trục, một hàng nhỏ ghi giá trị của xe đua: $F=1$, $C=2$, $N=4$.
- **L08-3-16:** biểu đồ cột nhóm, chuẩn hóa cột "Cả hai" = 100 %. Mỗi trò có ba cột theo thứ tự bỏ mạng mục tiêu, bỏ bộ nhớ, không cả hai:
  - Breakout: 76, 3, 1;
  - Enduro: 83, 14, 3;
  - River Raid: 55, 39, 20;
  - Seaquest: 28, 35, 10;
  - Space Invaders: 76, 34, 28.
  - Trên biểu đồ, ngoại lệ Seaquest hiện ngay. Bảng số gốc có thể chuyển sang ghi chú bài giảng.
- **L08-3-12:** sơ đồ hai vòng của L08-3-08 thu nhỏ. Bộ nhớ chỉ còn một ô, ghi "chuyển vừa thu". Hộp $\theta^-$ vẽ nét đứt chồng lên hộp $\theta$, ghi "$C=1$: $\theta^-=\theta$".

## Cân đối số trang

Không đề xuất nào thêm trang; mạch vẫn 22 trang và bài vẫn ở trần 72 trang.
- Đ2 dùng lại L08-3-17.
- Đ3, Đ4, Đ5, Đ6 thay hoặc bớt chữ trên cùng trang. Đ4 bỏ một câu trùng với L08-1-09.
- Các hình mới thay bảng hoặc lấp khoảng trống trên cùng trang.

## Câu hỏi cho tác giả

1. Mảnh hai trạng thái dùng $\gamma=\tfrac34$, khác cách tham số hóa của ví dụ chung, và có cả câu hỏi tính tay (L08-3-20). Phần lõi tác giả mô tả đòi đúng giới hạn này, nên tôi không trừ điểm. Có ghi nó thành ngoại lệ chính thức của TB25 không?
2. Bài tách "tính chất" (mạch 2) và "thuật toán chính" (mạch 3) thành hai mạch, trong khi NT-RL-14 viết "một mạch tính chất + thuật toán chính". Cách tách khớp phần lõi tác giả mô tả, nên tôi không trừ điểm.
3. Trang "Bài tập: …" (L08-3-21) nêu bài 08.4 của ghi chú, trong khi NT-RL-14 viết "một bài của tệp bài tập", và L08-6-05 xếp bài 08.10 cho mạch 3. Cả bài dùng thống nhất bài của ghi chú, nên tôi không trừ điểm. Cách này có được tính là đúng luật không?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích đọc được từ L08-3-00, phụ đề L08-3-01, L08-3-03 và trạm dừng mới L08-3-17, nhưng trạm dừng không có tiêu đề cột và không nói vì sao "bước học chung" là vấn đề. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: sơ đồ hai vòng, listing và chạy tay kể lại được bằng lời, nhưng còn hai chỗ phải đoán: lý do của $F$, và ý nghĩa hai câu kết ở L08-3-11 ("Cả hai cách", "khác $\pi_*$"). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: trạm dừng đã đóng mạch, nhưng bước 9 thiếu phương sai và điểm cập nhật, chỗ chuyển L08-3-16 → L08-3-06 thiếu lý do, và trạm dừng chưa mở mạch 5. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: mọi quá trình chính đã được vẽ, kể cả phân kỳ ở L08-3-19, nhưng phép so sánh ở L08-3-16, trạm dừng L08-3-17 và cấu trúc trường hợp riêng L08-3-12 vẫn là bảng hoặc chữ. |
| Liên kết ví dụ–toán | 9 | Mốc 9: mỗi số hạng của mục tiêu, cập nhật trên lô, phép co, kỳ vọng (nay có trường hợp $\tau_0$ ở L08-3-07) và $\kappa_C$ đều có nghĩa trên trang và có dòng thay số; chỉ còn tinh chỉnh ở $97/32$ (L08-3-02) và ngoặc "M, nh" (L08-3-08). |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: mỗi kết quả chính (3/6, phép co, trường hợp riêng, mệnh đề mẫu cũ, $\kappa_C>1$) có trực giác trên ví dụ và dòng hoặc ý tưởng chứng minh; chỉ còn tinh chỉnh là gọi tên giả thiết bị vi phạm ở L08-3-07. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: các dòng tô 2.2, 2.4.1, 2.4.2, 2.4.4 và chú thích $N_{\mathrm{start}}$ gắn với hai nguồn bất ổn, chỉ chu kỳ $F$ ở dòng 2.4 chưa gắn với mục tiêu con nào. |
