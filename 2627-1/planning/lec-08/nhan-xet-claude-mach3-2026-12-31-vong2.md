# Nhận xét của Claude CLI (thay Codex): mạch 3 "DQN: bộ nhớ phát lại và mạng mục tiêu", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `fe37b43`; 22 trang (L08-3-00, L08-3-01, L08-3-02, L08-3-03, L08-3-05, L08-3-04, L08-3-08, L08-3-09, L08-3-10, L08-3-11, L08-3-12, L08-3-13, L08-3-14, L08-3-15, L08-3-16, L08-3-06, L08-3-07, L08-3-17, L08-3-18, L08-3-19, L08-3-20, L08-3-21).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,36).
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
Ảnh đính kèm là 22 trang của phần này, đúng thứ tự trình chiếu (L08-3-00, L08-3-01, L08-3-02, L08-3-03, L08-3-05, L08-3-04, L08-3-08, L08-3-09, L08-3-10, L08-3-11, L08-3-12, L08-3-13, L08-3-14, L08-3-15, L08-3-16, L08-3-06, L08-3-07, L08-3-17, L08-3-18, L08-3-19, L08-3-20, L08-3-21), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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
# Nhận xét bản chỉnh sửa, mạch 3 "DQN: bộ nhớ phát lại và mạng mục tiêu" (L08-3-00 … L08-3-21)

Tôi đã đọc đủ 22 ảnh theo thứ tự trình chiếu và đối chiếu với `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Tôi tính lại mọi con số ở L08-3-02, L08-3-04, L08-3-05, L08-3-08, L08-3-11, L08-3-14, L08-3-18, L08-3-19, L08-3-20 và đáp số trung gian của bài tập L08-3-21. Tất cả đều đúng, cụ thể:
- $-111/64$ và $177/256$ ở L08-3-02;
- $2,\ 3/2,\ 9/8$ ở L08-3-04;
- bảng chạy tay L08-3-11 đến $(3/8;-129/64)$;
- $T/F=1{,}25\cdot10^7$, 1 250 lần đồng bộ và $|B|/F=8$ ở L08-3-14;
- $\kappa_1=9/8$, $\kappa_2=39/32$, $\kappa_4=687/512$, $\kappa_{10}\approx1{,}47$ ở L08-3-19;
- $\theta^-=(1/4;11/16)$ ở L08-3-21, cho mục tiêu $43/16$, còn cách dùng $1-\max(Z,U)$ cho 2.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch trước đo được hai nguồn bất ổn khi chạy Q-learning trực tuyến với mạng trên xe đua:
- sáu chuyển liền nhau ở Mát làm trạng thái Nóng đổi sang chọn nhanh, và L08-3-01 nhắc lại điều này ở phụ đề;
- mục tiêu tính bằng chính $\theta$ đang học nên đổi theo mỗi bước, và L08-3-03 nhắc lại điều này.

Mạch này thêm hai cơ chế, mỗi cơ chế chữa một nguồn. Bộ nhớ phát lại rút đều một lô, trộn mẫu cũ với mẫu mới. Mạng mục tiêu $\theta^-$ giữ mục tiêu đứng yên trong $C$ bước. Ghép hai cơ chế lại được DQN, thuật toán được chạy tay trên lượt 1 và được chỉ ra là tổng quát hơn Q-learning trực tuyến.

Phần đánh giá đi theo thứ tự: chi phí và kết quả Atari, phép thử loại bỏ, điều kiện để mẫu cũ dùng được, rồi giới hạn. Giới hạn gồm hai điều: bộ ba bất ổn vẫn đủ, và trên mảnh hai trạng thái mạng mục tiêu chỉ làm phân kỳ chậm lại.

Tôi kể được ý đồ từ L08-3-00, từ phụ đề của L08-3-01 và L08-3-03, và từ L08-3-16, L08-3-17, L08-3-19. Riêng câu "sau mạch này, DQN đã chữa được gì và còn mở gì" thì phải tự ghép từ ba trang rời. **Không rút ra được từ trang chiếu (cuối mạch, sau L08-3-19):** mạch không có trạm dừng nào nói gọn hai điều này.

### 2. Từng phương pháp

**Bộ nhớ phát lại và lô rút đều (L08-3-01, L08-3-02)**
- *Ý tưởng:* giữ $N$ chuyển gần nhất, mỗi lần học rút đều một lô $|B|$ mẫu thay vì chỉ học chuyển vừa thu.
- *Các bước:*
  - Mỗi chuyển mới được ghi vào bộ đệm vòng. Khi bộ đệm đầy, chuyển mới ghi đè lên mẫu cũ nhất.
  - Khi học, chọn $|B|$ vị trí khác nhau, mọi tổ hợp có cùng khả năng. Với bốn ô và lô hai mẫu, mỗi lô có xác suất 1/6.
- *Vì sao giải được:*
  - Học trực tuyến thì lô luôn gồm các chuyển kề nhau (tỉ lệ 1); rút đều hạ tỉ lệ này xuống 3/6.
  - Lô rút đều còn lấy lại được mẫu Quá nhiệt cũ, nên Nóng quay về chậm ($\theta_{\mathrm{nh}}=-111/64$). Lô gồm hai chuyển mới nhất thì giữ Nóng ở nhanh.
- *Khác Q-learning trực tuyến:* dùng lại mẫu cũ, và học trên lô nhiều mẫu với hệ số $1/|B|$, hệ số này đã được chú thích trên trang.
- *Chỗ phải đoán (L08-3-02):* hình ghi chuyển Quá nhiệt là của "lượt trước", trong khi $\theta$ lấy từ lượt 1, lượt đầu tiên. Tôi đoán đây là một giả định dựng ra để minh họa, nhưng trang không viết "giả sử".

**Mạng mục tiêu (L08-3-03, L08-3-05, L08-3-04)**
- *Ý tưởng:* tính mục tiêu bằng một bản sao $\theta^-$ được giữ yên, và chép $\theta$ sang $\theta^-$ mỗi $C$ bước gradient.
- *Các bước:* khởi tạo $\theta^-$ bằng $\theta$. Trong $C$ bước tối ưu, $\theta$ đổi còn $\theta^-$ đứng yên, nên hình có dạng bậc thang. Đến mốc đồng bộ, $\theta^-$ nhảy lên bằng $\theta$.
- *Vì sao giải được:* mục tiêu đứng yên thì mỗi bước học nhân khoảng cách tới mục tiêu với $3/4$. Trên $\tau_0$, sai số giảm $2\to3/2\to9/8$, còn học trực tuyến giữ nguyên 2. Hai ô đồ thị đặt cạnh nhau cho thấy điều này ngay.
- *Khác Q-learning trực tuyến:* $C=1$ nghĩa là không có mạng mục tiêu.
- Kể lại được.

**DQN (L08-3-08 … L08-3-11)**
- *Ý tưởng:* gồm hai vòng với hai bộ đếm. Vòng thu thập chạy ε-tham lam theo $\theta$ và lưu mẫu, mỗi bước tăng $t$. Vòng tối ưu rút lô, tính mục tiêu bằng $\theta^-$, đi một bước gradient trên $\theta$, mỗi bước tăng $k_{\mathrm{opt}}$, và chép sang $\theta^-$ mỗi $C$ bước.
- *Các bước bằng lời:*
  1. Chọn hành động ε-tham lam, thực hiện, rồi lưu mẫu.
  2. Nếu lượt kết thúc hay bị cắt ngắn thì sang lượt mới.
  3. Khi bộ nhớ có đủ $N_{\mathrm{start}}$ mẫu và đến lượt (mỗi $F$ bước môi trường): rút lô, tính mục tiêu theo $\theta^-$, cập nhật $\theta$, tăng $k_{\mathrm{opt}}$, rồi mới kiểm tra đồng bộ (L08-3-10 nói rõ thứ tự này).
- *Vì sao giải được:* các dòng được tô khớp với hai nguồn bất ổn. Dòng 2.2 và 2.4.1 xử lý mẫu liền nhau; dòng 2.4.2 và 2.4.4 xử lý mục tiêu di động. Chú thích ở dòng 2.4 nói lý do của $N_{\mathrm{start}}$: lô đầu không chỉ gồm vài mẫu đầu.
- **Không rút ra được từ trang chiếu (L08-3-09, L08-3-14):** vì sao chỉ học mỗi $F$ bước môi trường thay vì mọi bước. L08-3-14 chỉ cho con số "mỗi mẫu được rút trung bình 8 lần", không có đường tính.
- **Không rút ra được từ trang chiếu (L08-3-11):** các lô $\{\tau_1,\tau_2\}$, $\{\tau_0,\tau_3\}$ là được chọn sẵn hay là kết quả của một lần rút ngẫu nhiên.
- **Không rút ra được từ trang chiếu (L08-3-11):** kết quả "cả hai cách chọn chậm ở hai trạng thái" là thành công hay thất bại. Bảng $q_*$ ở L08-1-07 cho thấy $\pi_*$ chọn nhanh ở Mát, và L08-1-08 cho thấy mạng không tầng ẩn không biểu diễn được $\pi_*$, nhưng trang này không nhắc lại.

**Trường hợp riêng (L08-3-12):** bộ nhớ một ô thì lô chính là chuyển vừa thu. $C=1$ thì mục tiêu tính bằng $\theta$ hiện hành. Khi đó DQN cho lại $(5/8;-5)$ của Q-learning trực tuyến. Kể lại được, và câu dẫn mới thêm giải thích đúng lý do.

**Mẫu cũ dùng được (L08-3-06, L08-3-07)**
- *Điều kể lại được:* một mẫu gồm hai phần.
  - Cặp $(o,a)$ do hành vi cũ chọn. Hành vi cũ chỉ quyết định cặp nào có mặt trong bộ nhớ và với tần suất nào, tức là phần khác chính sách.
  - Phần tiếp nối do $p(\cdot\mid o,a)$ sinh ra.
- Mục tiêu chỉ dùng phần tiếp nối và $\theta^-$. Hành động kế đã ghi bị gạch chéo trong hình, ghi "không dùng". Vì vậy không cần tỉ số lấy mẫu quan trọng.
- Kết luận chỉ gần đúng, vì $\theta^-$ có thể đã học từ chính mẫu đó.
- **Không rút ra được từ trang chiếu (L08-3-06):** giả thiết "$A_i$ chọn từ lịch sử và nguồn ngẫu nhiên riêng" muốn loại trừ điều gì. Ý cần nói là hành động không được chọn sau khi đã nhìn thấy kết quả, nhưng trang không nói thẳng như vậy.
- **Không rút ra được từ trang chiếu (L08-3-06):** kỳ vọng ở vế trái có lấy với $\theta^-$ cố định hay không. Phải đọc đến lượt bấm 3 ở L08-3-07 ("Biết $\theta^-$") mới đoán được.
- **Không rút ra được từ trang chiếu (L08-3-06, L08-3-07):** mệnh đề và ý tưởng chứng minh không có một trường hợp nào trên xe đua.

**Đánh giá (L08-3-13 … L08-3-19)**
- Cài đặt: bốn lỗi thường gặp kèm hậu quả. Kể lại được.
- Phép thử loại bỏ: bỏ bộ nhớ hại hơn bỏ mạng mục tiêu ở bốn trò, Seaquest thì ngược lại. Kể lại được.
- **Không rút ra được từ trang chiếu (L08-3-15):** vì sao con số 0 điểm ở Montezuma's Revenge đáng nêu.
- **Không rút ra được từ trang chiếu (L08-3-16):** "Mỗi tổ hợp thử ba bước học", vậy ô trong bảng là kết quả của bước học nào.
- Phản ví dụ: trong một chu kỳ, $w$ đuổi theo một mục tiêu đứng yên. Đồng bộ đẩy mục tiêu ra xa 0, nên mỗi chu kỳ $w$ bị nhân với $\kappa_C>1$. Kể lại được.
- **Không rút ra được từ trang chiếu (L08-3-18):** vì sao phản ví dụ dùng $\gamma=\tfrac34$ chứ không dùng $\gamma=\tfrac12$ của xe đua.

### 3. Từng công thức chính

**Mục tiêu DQN (L08-3-05).**
- (1) $R_i$: thưởng của chuyển.
- $\gamma$: chiết khấu phần tương lai.
- (2) $(1-Z_i)$: tắt phần tương lai khi lượt kết thúc. Cờ cắt ngắn $U$ không tắt phần này.
- (3) $\max_{a'}Q_{\theta^-}(O'_i,a')$: giá trị tốt nhất ở quan sát kế, đọc từ mạng mục tiêu.
- Có hai dòng thay số: $\tau_0$ cho $y=2$, $\tau_3$ cho $y=-10$.
- Phụ đề nói rõ chỗ duy nhất khác Q-learning trực tuyến là thay $\theta$ bằng $\theta^-$. Kể lại đủ.

**Cập nhật trên lô (L08-3-02, L08-3-08).** $\delta$ là mục tiêu trừ dự đoán; $1/|B|$ lấy trung bình trên lô; $o$ là gradient theo tọa độ của hành động đã chọn. Mỗi thành phần đều có ngoặc chú thích và dòng thay số. Kể lại đủ.

**Phép co (L08-3-04).** $2-\theta'_{\mathrm{nh}}=(1-\tfrac14)(2-\theta_{\mathrm{nh}})$.
- 2 là mục tiêu đứng yên, $\tfrac14$ là $\alpha$, vế trái là khoảng cách tới mục tiêu sau một bước.
- Trang không nói vì sao dự đoán bằng chính $\theta_{\mathrm{nh}}$. Lý do là $o=1$ ở Mát; sinh viên phải tự suy ra.

**Kỳ vọng của mục tiêu (L08-3-06).**
- Vế phải: trung bình theo môi trường của thưởng cộng giá trị tốt nhất ở quan sát kế. Kể lại được.
- Vế trái: không nói rõ điều kiện theo $\theta^-$, và không có dòng thay số. **Kể lại chưa đủ.**

**Hệ số chu kỳ $\kappa_C$ (L08-3-18, L08-3-19).**
- (1) $2\gamma$: hệ số của mục tiêu.
- (2) $(2\gamma-1)(1-\alpha)^C$: phần chưa khớp sau $C$ bước.
- Có dòng thay số $\kappa_2=39/32$, và bảng so sánh có hay không có mạng mục tiêu.
- Phép hồi quy $w_{n+1}-2\gamma w^-=(1-\alpha)(w_n-2\gamma w^-)$ đọc được như phép co ở L08-3-04. Kể lại đủ.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| V1. Mệnh đề mẫu cũ: viết lại giả thiết, giải thích "gần đúng", nêu vai trò của phép cực đại, thêm hình hai ô, gỡ chỗ vênh với L08-3-17, chuyển sang phần đánh giá | **Phần lớn đã làm** | Tốt: hình hai ô ở L08-3-07 có "không dùng" và "khác chính sách → tần suất trong $\mathcal D$"; câu "gần đúng" đã có lý do; L08-3-06 và L08-3-17 cùng dùng "tần suất $(o,a)$ theo hành vi cũ"; nhóm mệnh đề đã sang phần đánh giá. Còn thiếu: giả thiết thứ hai vẫn mơ hồ, chưa có điều kiện $\theta^-$ ở vế trái, chưa có trường hợp $\tau_0$ ở $t=4$ làm ví dụ |
| V2. Chạy tay: nói rõ lô chọn sẵn, thêm cột $\lvert\mathcal D\rvert$, đổi câu kết | **Một phần** | Hàng $t=1$ ghi $\lvert\mathcal D\rvert<N_{\mathrm{start}}$ và các ô mới được tô, tốt. Chưa nói lô chọn sẵn; câu kết chưa nối với việc $\pi_*$ không đạt được |
| V3. Gắn $N_{\mathrm{start}}$ và $F$ với một lý do | **Một phần** | $N_{\mathrm{start}}$ có chú thích ở dòng 2.4. $F$ chưa có lý do |
| V4. L08-3-02: nói rõ tình huống, chú thích $1/\lvert B\rvert$, viết phi ví dụ thành câu thường | **Đã làm, còn sót một nhãn** | Phụ đề và ngoặc $1/\lvert B\rvert$ tốt, phi ví dụ đã thành câu thường. Nhãn "lượt trước" trong hình vẫn mâu thuẫn với lượt 1 |
| V5. Đổi tên trục và nhãn ở L08-3-03 | **Đã làm** | "số bước gradient $k_{\mathrm{opt}}$" và "$\theta$: mạng đang học" |
| V6. Công thức mục tiêu đứng sau chỗ đã dùng nó | **Đã làm theo cách khác** | Đưa L08-3-05 lên trước L08-3-04 và thêm phụ đề "θ thay bằng $\theta^-$". Cách này hợp lý, không cần gộp trang |
| V7. Nối phản ví dụ với bộ ba bất ổn | **Đã làm** | Hình L08-3-18 ghi "khác chính sách". Tiêu đề L08-3-17 nêu "định lý hội tụ Bài 06–07" |
| V8. Đưa độ chệch vào đánh giá | **Một nửa** | Đã có "phép cực đại có thể làm mục tiêu chệch lên", đúng ranh giới với Bài 09. Chưa nói gì về phương sai |
| V9. Thuật ngữ và cụm cụt | **Phần lớn đã làm** | Bỏ "nhãn", `gather`, `torch.no_grad()`, "hết giờ". Còn thiếu dòng cài đặt riêng của DQN ($\theta^-$ là bản sao), câu giải thích Montezuma's Revenge, và cách hiểu "ba bước học" |
| V10. Ghi nguồn số liệu Atari | **Đã làm** | Tên nguồn có ở tiêu đề hoặc dòng đầu của L08-3-14, L08-3-15, L08-3-16 |
| V11. Lời giải câu hỏi đủ câu | **Đã làm** | |
| V12. Trạm dừng và câu nối sang cải tiến | **Một phần** | Câu "BƯỚC-GRADIENT dùng một bước học α chung" có ở L08-3-10, nhưng đặt sớm nên không đóng vai câu nối. Chưa có trạm dừng |
| Hình đề xuất: L08-3-01 so với học trực tuyến | **Đã làm** | Thêm dải "trực tuyến: luôn kề, tỉ lệ 1" |
| Hình đề xuất: L08-3-11, L08-3-12, L08-3-16, L08-3-19 | **Chưa làm** | Các trang này vẫn là bảng hoặc chữ |

Tóm lại: các lỗi trình tự lớn của bản trước đều đã sửa, cụ thể là mệnh đề đứng trước ý tưởng, công thức đứng sau chỗ dùng, và chỗ vênh giữa L08-3-06 với L08-3-17. Phần còn lại nằm ở ba chỗ: chạy tay, phần cuối mạch, và các trang so sánh hay quá trình chưa được vẽ.

---

## Kiểm trình tự NT-RL-14 (mười bước, cho cả bài)

| Bước | Trang | Trạng thái |
|---|---|---|
| 1. Bài toán | L08-1-05, L08-1-06 | Có |
| 2. Ví dụ chung | L08-1-07 (có $\gamma=\tfrac12$, $\alpha=\tfrac14$, mạng không tầng ẩn) | Có |
| 3. Ứng dụng có nguồn | L08-1-09 | Có |
| 4. Tính chất của bài toán đo bằng số | L08-2-11 … L08-2-13 | Có |
| 5. Ý tưởng kèm một cập nhật tính tay | Khái niệm thành phần ở L08-3-01 … L08-3-04; ý tưởng ở L08-3-08 | Có. Các trang khái niệm đứng trước ý tưởng là hợp lý vì mỗi trang là một thành phần của ý tưởng |
| 6. Listing chia hàm con có tên | L08-3-09, L08-3-10 | Có |
| 7. Chạy tay hiện dần, ngay sau listing | L08-3-11, 5 lượt bấm | Có |
| 8. Cài đặt, không có đoạn mã | L08-3-13, L08-3-14 | Có. Thiếu điểm lưu ý riêng của DQN |
| 9. Đánh giá | Chi phí: L08-3-15. Thực nghiệm: L08-3-16. Điều kiện của điểm cập nhật: L08-3-06, L08-3-07. Không bảo đảm hội tụ: L08-3-17 … L08-3-19. Chệch: L08-3-17 | Gần đủ. Thiếu phương sai. Chưa nói một chu kỳ DQN hồi quy về đâu (gần với điểm bất động) |
| 10. Cải tiến, rồi bài tập | Mạch 4, 5 đi vòng rút gọn; câu hỏi L08-3-20; bài tập L08-3-21; bài tổng hợp có lời giải ở L08-5-08 | Có |

**Điểm trừ "Mạch dẫn dắt":**
- **Cuối mạch (sau L08-3-19):** không có trạm dừng nói DQN đã chữa gì và còn mở gì. Câu nối sang mạch 4 ("một bước học chung") nằm lẻ ở L08-3-10, xa chỗ cần.
- **Bước 9:** thiếu một dòng về phương sai. Chưa có câu nói mỗi chu kỳ là hồi quy về phép cập nhật Bellman tối ưu trên $Q_{\theta^-}$, theo tần suất của bộ nhớ.
- **L08-3-13 → L08-3-14:** trang cấu hình Atari chưa có câu nói vì sao xem nó, chẳng hạn để thấy $N$, $C$, $F$ thực tế lớn cỡ nào.

---

## Kiểm các yêu cầu khác của tác giả

| Yêu cầu | Kết quả |
|---|---|
| Dòng khóa ở trang tiêu đề mạch là kiến thức thu được | Đạt: L08-3-00 có 5 cụm, đã bỏ "nhãn" |
| Khung khái niệm cho bộ nhớ phát lại | Định nghĩa (L08-3-01) → ví dụ và phi ví dụ (L08-3-02; phi ví dụ vi phạm đúng thuộc tính "rút đều") → tính chất (3/6 ở L08-3-01; mẫu cũ dùng được ở L08-3-06) → thực tế ($N=10^6$ ở L08-3-14). Đủ |
| Khung khái niệm cho mạng mục tiêu | Định nghĩa (L08-3-03) → ví dụ và phép co (L08-3-04) → phi ví dụ "mạng nhỏ hơn" (vi phạm thuộc tính "cùng kiến trúc") → thực tế ($C=10^4$). Đủ |
| Chữ "trường hợp riêng" | Đạt: L08-3-00 và L08-3-12 |
| Giả thiết đúng như ghi chú | Không bảo đảm hội tụ: đúng. Chỉ giữ mục tiêu trong một chu kỳ: đúng. Điểm kiểm định cao nhất: đúng (L08-3-16). L08-3-01 viết "mẫu không độc lập" nhưng thiếu vế "cùng phân phối" so với ghi chú |
| Ranh giới với Bài 07 và Bài 09 | Đạt |
| Câu đủ nghĩa | Còn: "Ba lô kề nhau: mẫu không độc lập." (L08-3-01); "Phép rút không nhìn nội dung." (L08-3-07); dòng Montezuma (L08-3-15); "Cả hai cách" (L08-3-11), chưa nói hai cách nào |
| Tên giải thích ở lần đầu | "tỉ số lấy mẫu quan trọng" (L08-3-07) xuất hiện không có "Nhắc lại:" hay tên tiếng Anh |

---

## Điểm mạnh

- Số liệu xuyên suốt, đúng, và ăn khớp giữa các trang. Ví dụ: $79/32$ ở L08-3-11 được dùng lại ở L08-5-04; $\theta=(5/8;33/32)$ lấy đúng hàng $\tau_2$ của L08-2-10.
- Hình hai ô "trực tuyến / mạng mục tiêu" ở L08-3-04 và đường bậc thang ở L08-3-03 là hai hình đắt nhất của mạch: nhìn là thấy mục tiêu đứng yên thì sai số giảm.
- Hình hai ô ở L08-3-07 biến mệnh đề trừu tượng thành câu nhìn được: phần nào do hành vi, phần nào do môi trường, và cái gì bị gạch.
- L08-3-12 có câu dẫn đúng lý do ("Vì $N=1$… vì $C=1$…") và có số kiểm $(5/8;-5)$.

---

## Vấn đề còn lại và đề xuất, theo thứ tự ưu tiên

**Đ1. Chạy tay chưa nói lô chọn thế nào và kết quả nghĩa là gì (L08-3-11).** Trang đang ở khoảng trần 40 âm tiết, nên đề xuất dưới đây đổi chữ chứ không thêm chữ.
- Thay cột "Lô rút" bằng một dải bốn ô nhỏ ở mỗi hàng, giống hình L08-3-01. Ô đã có mẫu tô nhạt, hai ô của lô viền đậm. Hàng $t=1$ chỉ có một ô tô, nên thấy ngay vì sao chưa học. Tiêu đề cột ghi "Lô (chọn sẵn)".
- Thay câu đầu bằng: "Mẫu Quá nhiệt chỉ góp nửa lô: bước của $\theta_{\mathrm{nh}}$ là $-\tfrac{159}{64}$, so với $-\tfrac{193}{32}$ khi học riêng."
- Thay câu sau bằng: "Mạng không tầng ẩn không biểu diễn được $\pi_*$, nên DQN và Q-learning trực tuyến cùng chọn chậm ở hai trạng thái."

**Đ2. Thiếu trạm dừng cuối mạch (L08-3-17).** Đổi bảng bộ ba bất ổn thành bảng hai cột "DQN xử lý | còn mở", giữ tiêu đề hiện tại. Mỗi ô ngắn để giữ dưới 40 âm tiết:
- mẫu liền nhau | lô rút đều: giảm, không xóa;
- mục tiêu di động | $\theta^-$: đứng yên trong một chu kỳ;
- bộ ba bất ổn | còn đủ: mạng Q, bootstrap theo $\theta^-$, tần suất theo hành vi cũ;
- phép cực đại | mục tiêu có thể chệch lên.

Câu "BƯỚC-GRADIENT dùng một bước học α chung cho mọi tọa độ" có thể chuyển từ L08-3-10 xuống đây, thay câu "Ổn định chỉ có bằng chứng thực nghiệm", để làm câu nối sang mạch 4. Ý "chỉ có bằng chứng thực nghiệm" đã có ở dòng khóa L08-3-00 và ở L08-3-16.

**Đ3. Mệnh đề mẫu cũ chưa có trường hợp trên ví dụ (L08-3-06, L08-3-07).** Không cần thêm trang.
- L08-3-06: viết vế trái thành $\mathbb E[y_i\mid O_i=o,A_i=a,\theta^-]$. Thay giả thiết thứ hai bằng "$A_i$ chọn trước khi môi trường sinh phần tiếp nối", độ dài tương đương.
- L08-3-07: điền số của $\tau_0$ vào hai ô của hình. Ô trái ghi "(Mát, nhanh), ε-tham lam theo $\theta=(0;0)$". Ô phải ghi "$(2,\mathrm N,0)$ do $p(\cdot\mid\mathrm M,\mathrm{nh})$". Ô $\theta^-$ ghi $(3/8;15/32)$. Ô $y_i$ ghi $79/32$.
- L08-3-07: thay câu cuối bằng một trường hợp có thật: "$\theta^-$ ở $t=4$ đã học từ chính $\tau_0$ ở $t=2,3$: $\tau_0$ vi phạm giả thiết cuối, nên kết luận chỉ gần đúng." Câu này vừa giải thích chữ "gần đúng" vừa chỉ đúng giả thiết bị vi phạm.
- L08-3-07: viết đủ câu "Phép rút đều chọn vị trí, không nhìn nội dung mẫu."

**Đ4. Tham số $F$ chưa có lý do (L08-3-09, L08-3-14).** Ở L08-3-14, thay gạch đầu dòng thứ ba bằng: "$F=4$: một bước tối ưu mỗi bốn bước môi trường; mỗi mẫu ở trong bộ nhớ $N/F$ bước tối ưu, mỗi bước được rút với xác suất $|B|/N$, nên được dùng trung bình $|B|/F=8$ lần." Câu này vừa nêu lý do vừa cho đường tính của số 8. Nếu cần giữ trần, bỏ dòng "Khoảng 1 250 lần đồng bộ".

**Đ5. Trang cài đặt chưa có điểm riêng của DQN (L08-3-13).** Thêm một hàng: "chép $\theta$ thành bản sao $\theta^-$ | $\theta^-$ đổi cùng $\theta$, thành $C=1$". Trang hiện chỉ khoảng 25 âm tiết nên còn chỗ. Nếu muốn giữ bốn hàng, có thể bỏ hàng "chọn đầu ra $A_i$", ý này đã có ở L08-2-06.

**Đ6. Chi phí và kết quả (L08-3-15).**
- Thêm vào bảng chi phí một hàng so sánh "Q-learning trực tuyến: 2 xuôi, 1 ngược mỗi bước", lấy từ L08-2-08. Thêm một hàng "bộ nhớ: $N=10^6$ mẫu".
- Thêm một dòng về phương sai để đủ bước 9: "Lô $32$ mẫu: tính gấp $32$ lần, phương sai gradient nhỏ hơn."
- Viết dòng Montezuma's Revenge thành câu đủ nghĩa: "…, trò phải đi một chuỗi dài hành động mới gặp thưởng đầu tiên." Câu này nêu giới hạn mà không nêu tên bài sau.

**Đ7. Phép thử loại bỏ (L08-3-16).** Viết rõ ô bảng ứng với bước học nào, theo đúng bài báo, chẳng hạn "Mỗi tổ hợp thử ba bước học; ô ghi …". Xem thêm hình đề xuất ở mục sau.

**Đ8. Lý do chọn $\gamma=\tfrac34$ (L08-3-19).** Thêm một dòng: "Với $\gamma=\tfrac12$ của xe đua, $\kappa_C=1$: $w$ đứng yên." Trang hiện khoảng 36 âm tiết, trần 50, nên còn chỗ. Dòng này cũng nối phản ví dụ với ví dụ chung.

**Đ9. Các chỉnh nhỏ.**
- L08-3-01: thay "Ba lô kề nhau: mẫu không độc lập." bằng "Nửa số lô vẫn gồm hai chuyển liền nhau: dữ liệu không độc lập cùng phân phối."
- L08-3-02: đổi nhãn hình "lượt trước" thành "giả sử còn từ trước", hoặc mở phụ đề bằng "Giả sử bộ nhớ còn…".
- L08-3-04: thêm "(dự đoán bằng $\theta_{\mathrm{nh}}$ vì $o=1$)" cạnh phép co.
- L08-3-07: ghi tiếng Anh cho "tỉ số lấy mẫu quan trọng (importance sampling ratio)", hoặc thêm "Nhắc lại:".
- L08-3-14: thêm một câu mở trang: "Cấu hình thực tế: $N$, $C$ lớn hơn ví dụ hàng nghìn lần."

---

## Đề xuất hình (mô tả bằng lời)

- **L08-3-11:** dải bộ đệm bốn ô ở mỗi hàng, như Đ1. Hàng $t=1$: một ô tô ($\tau_0$), không viền. Hàng $t=2$: hai ô tô, viền $\tau_0,\tau_1$. Hàng $t=3$: ba ô tô, viền $\tau_1,\tau_2$, cạnh ô $k_{\mathrm{opt}}$ có dấu đồng bộ. Hàng $t=4$: đủ bốn ô, viền $\tau_0,\tau_3$.
- **L08-3-12:** vẽ lại sơ đồ hai vòng của L08-3-08 ở dạng thu nhỏ. Bộ nhớ chỉ còn một ô, ghi "chuyển vừa thu". Hộp $\theta^-$ vẽ nét đứt chồng lên hộp $\theta$, ghi "$C=1$: $\theta^-=\theta$". Trang sẽ có hình thay vì chỉ có chữ.
- **L08-3-16:** biểu đồ cột nhóm, chuẩn hóa theo cột "Cả hai" bằng 100 %. Năm nhóm trò, mỗi nhóm ba cột: chỉ bộ nhớ, chỉ mạng mục tiêu, không cả hai. Số liệu:
  - Breakout: 76, 3, 1;
  - Enduro: 83, 14, 3;
  - River Raid: 55, 39, 20;
  - Seaquest: 28, 35, 10;
  - Space Invaders: 76, 34, 28.

  Trên biểu đồ, ngoại lệ Seaquest hiện ngay ra. Bảng số gốc có thể giữ ở ghi chú bài giảng.
- **L08-3-19:** đồ thị $w$ theo số cập nhật $n=0\ldots4$, với $\gamma=\tfrac34$, $\alpha=\tfrac14$, $w_0=1$. Đặt cạnh bảng hoặc thay dòng "Sau $j$ chu kỳ".
  - Đường không có mạng mục tiêu: $1;\ 1{,}13;\ 1{,}27;\ 1{,}42;\ 1{,}60$.
  - Đường $C=2$: $1;\ 1{,}13;\ 1{,}22;\ 1{,}37;\ 1{,}49$.
  - Bậc thang tím là mục tiêu $2\gamma w^-$: $1{,}5$ ở hai bước đầu, $1{,}83$ ở hai bước sau.

  Hình này cho thấy quá trình "đuổi rồi bị đẩy xa", và cũng hỗ trợ câu hỏi L08-3-20.

## Cân đối số trang

Không đề xuất nào thêm trang; mạch vẫn 22 trang và bài vẫn ở trần 72 trang.
- Trạm dừng (Đ2) dùng lại L08-3-17.
- Ví dụ cho mệnh đề (Đ3) nằm trong hình L08-3-07.
- Các hình mới thay bảng hoặc chữ trên cùng trang.

## Câu hỏi cho tác giả

1. Mảnh hai trạng thái dùng $\gamma=\tfrac34$, khác cách tham số hóa của ví dụ chung ($\gamma=\tfrac12$), và có bảng $\kappa_C$ cùng một câu hỏi tính tay. Theo TB25, ví dụ phụ chỉ nên còn một dòng kết quả, nhưng phần lõi tác giả mô tả lại đòi giới hạn này. Có ghi nó thành ngoại lệ chính thức của TB25 không? Tôi không trừ điểm ở mục này.
2. Bài tách "tính chất" (mạch 2) và "thuật toán chính" (mạch 3) thành hai mạch, trong khi NT-RL-14 viết "một mạch tính chất + thuật toán chính". Cách tách khớp với phần lõi tác giả mô tả, nên tôi không trừ điểm. Có ghi cách tách này thành ngoại lệ không?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: lý do của hai cơ chế đọc được ngay từ phụ đề L08-3-01 và L08-3-03, nhưng cuối mạch không có trạm dừng nói DQN đã chữa gì và còn mở gì. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: sơ đồ hai vòng, listing và hình mẫu cũ ở L08-3-07 kể được bằng lời, nhưng còn hai chỗ phải đoán: lý do của $F$, và lô ở L08-3-11 chọn sẵn hay rút ngẫu nhiên, kết quả nghĩa là gì. |
| Mạch dẫn dắt | 8 | Mốc 8: các lỗi trình tự lớn đã sửa, nhưng cuối mạch thiếu trạm dừng, câu nối sang mạch 4 nằm lẻ ở L08-3-10, và bước 9 thiếu phương sai. |
| Trực quan hóa | 8 | Mốc 8: hình ở L08-3-01 … L08-3-04, L08-3-07, L08-3-08 mang ý chính, nhưng trường hợp riêng (L08-3-12), phép thử loại bỏ (L08-3-16) và quá trình $w$ đuổi mục tiêu (L08-3-19) vẫn là chữ hoặc bảng. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mục tiêu, cập nhật trên lô, phép co và $\kappa_C$ đều có nghĩa từng số hạng kèm dòng thay số, riêng kỳ vọng ở L08-3-06 chưa có điều kiện $\theta^-$ và chưa có trường hợp trên xe đua. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: $\kappa_C$ và trường hợp riêng có đủ trực giác lẫn dòng chứng minh, mệnh đề mẫu cũ đã có hình và lý do "gần đúng" nhưng còn thiếu trực giác trên ví dụ. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: các dòng tô 2.2, 2.4.1, 2.4.2, 2.4.4 và chú thích $N_{\mathrm{start}}$ gắn với tính chất đã nêu, chỉ chu kỳ $F$ ở dòng 2.4 chưa gắn với mục tiêu con nào. |
