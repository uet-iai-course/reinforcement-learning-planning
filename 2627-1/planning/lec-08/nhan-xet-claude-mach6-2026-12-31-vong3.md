# Nhận xét của Claude CLI (thay Codex): mạch 6 "Tổng kết", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `556c5e4` cộng thay đổi chưa commit; 7 trang (L08-6-00, L08-6-01, L08-6-02, L08-6-03, L08-6-04, L08-6-05, L08-6-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-31-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 8,5; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-08-deep-q-learning.html#/6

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
Ảnh đính kèm là 7 trang của phần này, đúng thứ tự trình chiếu (L08-6-00, L08-6-01, L08-6-02, L08-6-03, L08-6-04, L08-6-05, L08-6-06), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-6-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
Phần này là mạch "Tổng kết"; ba tiêu chí riêng của mạch: "Trả lời câu hỏi trung tâm" (kết luận định tính kèm điều kiện cho câu hỏi trung tâm của bài); "Bảng phương pháp và giới hạn" (bảng các phương pháp của bài, có cột "Giới hạn" nêu giới hạn đã mở cải tiến kế tiếp); "Câu hỏi tự kiểm tra" (câu hỏi khái niệm và câu hỏi vận dụng, trả lời được từ những gì đã học).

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
Tôi đã đọc xong 7 ảnh trang, `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Báo cáo đầy đủ ở dưới.

---

# Nhận xét bản sửa mạch 6 "Tổng kết", Bài 08 (Mạng Q sâu, DQN)

**Chữ thay thế của hình chưa theo kịp hình.** Lần trước, hình chậm hơn chữ thay thế; lần này ngược lại.
- Ở L08-6-01, chữ thay thế trong `mach.md` vẫn tả ba ô giới hạn nằm dưới ba mũi tên. Hình mới đã khác: khối DQN chia hai ô con, hai ô giới hạn treo từ DQN, và có thêm ô "cực đại chệch lên → giới hạn mở".
- Ở L08-6-02, chữ thay thế còn ghi "bộ nhớ một ô và đồng bộ mỗi bước", "hàm tuyến tính của Bài 07", "bảng Q". Hình đã ghi "lô một mẫu", "học", "Q-learning tuyến tính", "Q-learning bảng" và "bậc dưới: trường hợp riêng".

Tôi chấm theo ảnh. Cần cập nhật hai chữ thay thế này để người dùng trình đọc màn hình và bản in không đọc nhầm.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này
Câu hỏi của bài: khi quan sát quá lớn để tự thiết kế đặc trưng, học giá trị hành động bằng mạng nơ-ron thế nào cho ổn định (L08-6-03). Phần tổng kết đi theo thứ tự sau:
- chuỗi bốn phương pháp, phương pháp trước để lại giới hạn mở ra phương pháp sau, cuối chuỗi là một giới hạn còn mở (L08-6-01);
- bậc thang trường hợp riêng từ DQN xuống Q-learning bảng, cùng hai kết quả có giả thiết (L08-6-02);
- câu trả lời có điều kiện (L08-6-03);
- câu hỏi tự kiểm tra, bài tập, tài liệu (L08-6-04 đến L08-6-06).

Tôi kể được mạch đi từ đâu tới đâu và vì sao mỗi phương pháp sinh ra phương pháp sau. Riêng việc **cắt thưởng** thì không có giới hạn nào dẫn tới: mũi tên vào khối "Tiền xử lý" chỉ đến từ ô "một khung thiếu hướng bay". Vì sao phải cắt thưởng: không rút ra được từ trang chiếu (L08-6-01).

### 2. Các phương pháp

**Q-learning trực tuyến**
- *Ý tưởng:* học ngay từ chuyển vừa thu, mục tiêu tính bằng chính θ đang học.
- *Các bước:* nhận một chuyển, tính mục tiêu theo θ, rồi sửa θ. θ được sửa thế nào (một bước gradient trên sai số TD, không lấy gradient qua mục tiêu): không rút ra được từ trang chiếu (L08-6-01). Cột "Cập nhật" chỉ cho biết mục tiêu tính bằng tham số nào.
- *Vì sao chưa đủ:* ghép ô "mục tiêu theo θ" với "mục tiêu di động", và ô "chuyển vừa thu" với "mẫu liền nhau", tôi tự suy ra được nguyên nhân của từng giới hạn.

**DQN**
- *Ý tưởng:* hình L08-6-01 giờ gọi đủ tên hai cơ chế, **bộ nhớ phát lại** và **mạng mục tiêu**. Ô "mẫu liền nhau" chỉ vào bộ nhớ, ô "mục tiêu di động" chỉ vào mạng mục tiêu.
- *Các bước:* lưu chuyển vào bộ nhớ phát lại, rút đều một lô, tính mục tiêu bằng bản sao θ⁻, sửa θ.
- *Chép lại bản sao:* việc chép θ⁻ từ θ sau mỗi C bước phải ghép từ ba chỗ: "đồng bộ mỗi bước" (bậc thang), "mục tiêu trễ một chu kỳ" và "mọi C" (L08-6-02). Ghép được, nhưng phải tự ghép.
- *Vì sao giải được:* rút đều giảm tương quan; mạng mục tiêu đứng yên trong chu kỳ (L08-6-03).
- *Đọc hình:* bốn đường nét đứt chạy sát nhau ở mép trái khối DQN, khoảng 20 điểm ảnh. Hai đường đi vào (từ hai nguồn bất ổn), hai đường đi ra (tới hai giới hạn của DQN). Muốn biết ô nào vào ô nào, tôi phải dò bằng mắt và đoán.
- *Khác trước ở đâu:* bậc thang L08-6-02 cho thấy Q-learning trực tuyến là trường hợp riêng của DQN khi "bộ nhớ một ô, lô một mẫu, học, đồng bộ mỗi bước". Đọc được và đúng chiều, nhờ có nhãn "bậc dưới: trường hợp riêng".

**RMSProp, Adam**
- *Ý tưởng:* mỗi tọa độ có bước riêng.
- *Cách làm:* chia bước của từng tọa độ cho độ lớn gradient của tọa độ đó. Không rút ra được từ trang chiếu (L08-6-01).
- *Vì sao cần:* để chữa "bước tỉ lệ thang gradient" của DQN; trên hình có mũi tên từ ô này lên khối Bộ tối ưu.
- *Giới hạn:* "bộ ba còn nguyên". Câu 1 ở L08-6-04 kiểm lại ý này.

**Tiền xử lý (chồng khung, cắt thưởng)**
- *Chồng khung:* đưa nhiều khung vào để mạng thấy hướng bay. Đọc được.
- *Cắt thưởng:* không rút ra được từ trang chiếu vì sao cần (L08-6-01), như đã nêu ở mục 1.
- *Giới hạn:* "chưa Markov; đổi tập chính sách tối ưu". Rõ.

**Bậc thang trường hợp riêng (L08-6-02)**
- Bốn khối nay cùng là thuật toán.
- Điều kiện trên ba mũi tên đều bằng chữ, F đã biến mất.
- Chiều của quan hệ được ghi rõ. Kể lại được trọn vẹn.

**Kết quả về mẫu cũ (L08-6-02, hàng 1)**
- Lý do "mục tiêu lấy cực đại, không tùy hành động kế", ghép với giả thiết "Markov, động lực cố định", đủ để tôi kể lại: mục tiêu không dùng hành động mà hành vi cũ chọn ở bước sau; phần tiếp nối do môi trường sinh; vì vậy hành vi cũ không làm lệch kỳ vọng.

**Kết quả về mạng mục tiêu (L08-6-02, hàng 2)**
- Đọc được "mục tiêu trễ một chu kỳ; mỗi chu kỳ, trọng số nhân hệ số lớn hơn 1", nên phân kỳ.
- Vì sao ngưỡng là γ > ½ (trên mảnh hai trạng thái, mục tiêu 2γw vượt w khi γ > ½): không rút ra được từ trang chiếu (L08-6-02).

**Độ chệch dương (L08-6-01 hình, L08-6-06)**
- Đọc được: phép cực đại làm mục tiêu chệch lên, và đây là giới hạn còn mở.
- Vì sao chệch lên: không rút ra được từ trang chiếu (L08-6-06).
- Trên hình, ô "cực đại chệch lên" nối bằng nét đứt vào khối **Tiền xử lý**. Tôi dễ hiểu nhầm rằng đây là giới hạn của bước tiền xử lý, trong khi cả bốn phương pháp đều lấy cực đại.

### 3. Ký hiệu trên trang
Mạch không có công thức hiển thị nào. Theo TB32, tôi chấm theo việc mỗi ký hiệu có nghĩa trên trang hay không.

| Ký hiệu | Trang | Có nghĩa trên trang? |
|---|---|---|
| θ | 6-01 | Có: tham số đang học, dùng để tính mục tiêu. |
| θ⁻ | 6-01, 6-02 | Có: "bản sao" của θ, ở khối DQN. |
| C | 6-02 | Có, ghép từ "mọi C", "chu kỳ", "đồng bộ mỗi bước". |
| x(o) = e_o | 6-02 | Có: "đặc trưng chỉ thị". |
| γ, α | 6-02 | Có (đã học). Ngưỡng ½ không có lý do. |
| "hệ số" (hàng 2) | 6-02 | Có: nhân vào trọng số mỗi chu kỳ, lớn hơn 1. |
| p | 6-04 | Có: "động lực p". |

**Những chỗ cần sửa trước hết:**
- L08-6-01: lý do cắt thưởng; các đường nét đứt rối ở mép DQN; ô "cực đại chệch lên" nối nhầm vào Tiền xử lý.
- L08-6-03: câu kết luận chỉ có vế phủ định.
- L08-6-06: độ chệch dương chưa có lý do.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|
| 6-01 #1: hình lệch bảng; nhãn "thang", "hướng bay" | **Đã làm** | Hai ô giới hạn treo từ DQN, mũi tên tới đúng khối; nhãn khớp bảng. Còn rối đường ở mép trái DQN (xem đề xuất). |
| 6-01 #2: cột "Cập nhật" nêu bước trên sai số TD | **Chưa làm** | Chỉ đổi "bước theo tọa độ" thành "bước riêng mỗi tọa độ", vẫn chưa nói cách chia bước. |
| 6-01 #3: giới hạn mở lên sơ đồ | **Đã làm, đặt chưa đúng** | Có ô "cực đại chệch lên" kèm mũi tên "giới hạn mở". Nhưng ô nối vào khối Tiền xử lý, và bảng không có giới hạn này. |
| 6-01 #4: DQN chia hai ô con, tách hai nguồn, nhãn vai trò | **Phần lớn** | Có hai ô con và hai nguồn đã tách. Chưa có nhãn vai trò ("bài toán", "cách làm thô", "thuật toán chính", "cải tiến"). |
| 6-01 #5: "không thêm" ở cột Bảo đảm | Chưa làm | Nhỏ, không tính điểm. |
| 6-01 mật độ: bỏ "SGD", bỏ "tập" | **Một nửa** | Đã bỏ "SGD", còn giữ "tập". |
| 6-02 #1: F đổi thành chữ, thêm "lô một mẫu" | **Đã làm** | Nhãn ba dòng, mỗi dòng ≤ 5 âm tiết. |
| 6-02 #2: chiều mũi tên chéo, tên khối | **Đã làm** | "bậc dưới: trường hợp riêng"; bốn khối đều là thuật toán. |
| 6-02 #3: lý do hàng 1 | **Đã làm** (cách viết khác) | "mục tiêu lấy cực đại, không tùy hành động kế": kể lại được. |
| 6-02 #4: hệ số chu kỳ nhân vào gì; ngưỡng ½ | **Phần lớn** | "mỗi chu kỳ, trọng số nhân hệ số lớn hơn 1" đã có. Lý do của ngưỡng ½ chưa có. |
| 6-03 #1: lý do "không bảo đảm hội tụ"; ghi "Atari" | **Phần lớn** | "Kết luận: bộ ba còn đủ nên không bảo đảm hội tụ." Chưa ghi "Atari". Câu kết luận giờ lại thiếu vế khẳng định (xem dưới). |
| 6-03 #2: câu 1 không chỉ đúng cho ảnh | **Một nửa** | "Mạng học đặc trưng; chồng khung chưa chắc Markov": hai ý đặt cạnh nhau, không nói quan hệ giữa chúng. |
| 6-04: thay câu 3 và câu 4 | **Đã làm** | Đúng hai câu đã đề xuất. Câu 3 cần sửa lời (xem dưới). |
| 6-06 #1: "Lưu ý:" có mệnh đề lý do | **Chưa làm** | Nay lặp ý của ô trên hình L08-6-01 mà vẫn không có lý do. |
| 6-06 #2: "ba môi trường mô phỏng" | Chưa làm | Nhỏ. |
| Câu hỏi cho tác giả 1, 2 (lần trước) | **Tác giả đã chọn** | Treo hai ô từ DQN; tách nhãn thành nhiều dòng ≤ 5 âm tiết. Tôi coi cả hai là hợp lệ. |

**Tóm lại:** vòng này sửa tốt các lỗi nặng nhất của lần trước. Hình L08-6-01 đã khớp bảng, L08-6-02 không còn ký hiệu thiếu nghĩa, lý do của cả hai kết quả đọc được, bộ câu hỏi đã kiểm đúng các phân biệt. Phần còn lại là tinh chỉnh hình, vế khẳng định của câu kết luận và lý do của hai chỗ nhỏ.

---

## Nhận xét từng trang

### L08-6-00: trang tiêu đề mạch
Đạt: 5 cụm, mỗi cụm là kiến thức thu được sau mạch, và mỗi cụm có trang tương ứng. Một điểm nhỏ: cụm "bộ tối ưu và chồng khung không gỡ bộ ba bất ổn" khớp hàng RMSProp ở L08-6-01, nhưng hàng tiền xử lý không ghi "bộ ba còn nguyên". Có thể để như vậy, vì L08-6-03 có "bộ ba còn đủ".

### L08-6-01: Tổng kết: bốn phương pháp
Mặt tốt:
- sơ đồ đi đúng chuỗi bài toán → cách làm thô → thuật toán chính → cải tiến → giới hạn mở;
- hai cơ chế của DQN có tên và có ô nguồn bất ổn tương ứng;
- bảng đủ năm cột, cột "Giới hạn" đúng, không dùng số của ví dụ.

Điểm trừ:
1. **Mạch dẫn dắt, Bảng phương pháp và giới hạn: cắt thưởng không có giới hạn dẫn tới.** Ở mạch 4 (L08-4-01), "nhân mọi phần thưởng với 2: bước SGD gấp đôi"; ở mạch 5 (L08-5-03), "điểm các trò chênh nhiều bậc, nên DQN cắt phần thưởng". Vậy giới hạn "bước tỉ lệ thang gradient" sinh ra **cả hai** cải tiến.
   *Sửa:* thêm một mũi tên thứ hai từ ô "bước tỉ lệ thang gradient" tới khối Tiền xử lý. Ở hàng DQN của bảng, ghi "bước tỉ lệ thang thưởng, gradient" (+2 âm tiết, xem phần bù bên dưới).
2. **Bảng phương pháp và giới hạn: ô "cực đại chệch lên" nối vào Tiền xử lý,** nên dễ đọc thành giới hạn riêng của bước tiền xử lý.
   *Sửa:* kẻ một ngoặc nét đứt dưới bốn khối phương pháp, ghi "cả bốn lấy cực đại" (5 âm tiết, không tính). Từ ngoặc, mũi tên ra ô "cực đại chệch lên → giới hạn mở". Không cần thêm hàng vào bảng.
3. **Trực quan hóa, Mạch dẫn dắt: bốn đường nét đứt rối ở mép trái DQN.**
   *Sửa:*
   - "mẫu liền nhau" đi thẳng vào cạnh trái ô con "bộ nhớ phát lại", ở cùng độ cao; "mục tiêu di động" vào ô con "mạng mục tiêu" cũng vậy (có thể đưa hai ô này lên phía trên chuỗi).
   - Hai giới hạn của DQN treo từ **giữa đáy** khối DQN, không từ mép trái.
   - Đường vào dùng một màu, đường ra dùng màu khác.
4. **Bảng phương pháp và giới hạn (nhỏ): cột "Cập nhật" chưa nêu quy tắc cập nhật,** chỉ nêu mục tiêu tính bằng tham số nào. Nếu còn chỗ, ghi ở hai hàng đầu "bước TD, mục tiêu theo θ" và "bước TD, mục tiêu theo bản sao θ⁻"; ở hàng RMSProp, Adam ghi "chia bước từng tọa độ".
5. *Nhỏ:* thêm nhãn vai trò xám phía trên các khối ("bài toán", "cách làm thô", "thuật toán chính", "cải tiến"). Mỗi nhãn ≤ 5 âm tiết, không tốn số đếm.

**Mật độ:** đếm tay, bảng khoảng 82 âm tiết, sát trần 80. Đề xuất 1 thêm khoảng 2 âm tiết, đề xuất 4 thêm khoảng 4.
- Phần bù chắc chắn: bỏ "tập" trong "đổi tập chính sách tối ưu" (−1).
- Nếu `deck_lint.py` báo vượt, ưu tiên giữ đề xuất 1 và bỏ đề xuất 4: quy tắc cập nhật chung đã học ở mạch 2, còn lý do cắt thưởng thì cả mạch 6 chưa có chỗ nào nêu.

### L08-6-02: Tổng kết: kết quả chính
Mặt tốt: bậc thang nay là hình tốt nhất của mạch. Nó dùng đúng chữ "trường hợp riêng", ghi điều kiện bằng chữ, chiều rõ, đủ các điều kiện tác giả yêu cầu. Hai lý do trong bảng đều kể lại được.

Điểm trừ:
1. **Cân bằng trực giác–chứng minh: ngưỡng γ > ½ không có lý do.**
   *Sửa:* ở ô Giả thiết, đổi "mảnh hai trạng thái, γ > ½" thành "mảnh hai trạng thái, mục tiêu 2γw vượt w". Hoặc giữ γ > ½ và thêm vào ô Lý do "vì 2γ > 1". Số âm tiết gần như không đổi.
2. *Nhỏ, văn phong:* dòng nhãn "học, đồng bộ mỗi bước" có chữ "học" đứng một mình. Có thể tách thành hai dòng "cập nhật mỗi bước" và "đồng bộ mỗi bước", mỗi dòng 4 âm tiết.
3. *Nhỏ, mật độ:* trang có khoảng 4–5 ký hiệu nội dòng (θ⁻ ở hộp và ở bảng, x(o) = e_o, γ > ½, α ∈ (0;1), C). Nếu `deck_lint.py` tính cả nhãn hình, bỏ "x(o) = e_o" và giữ "đặc trưng chỉ thị". Bảng khoảng 84 âm tiết theo đếm tay, cần chạy lint lại.

### L08-6-03: Tổng kết: vấn đề trung tâm
Mặt tốt:
- câu hỏi khớp nguyên văn L08-1-10;
- có "Kết luận:" kèm lý do (bộ ba còn đủ);
- các điều kiện đúng như ghi chú: chưa chắc Markov; mẫu cũ cần Markov và động lực cố định; mạng mục tiêu chỉ đứng yên trong chu kỳ.

Điểm trừ (Trả lời câu hỏi trung tâm):
1. **Câu kết luận chỉ có vế phủ định.** Câu hỏi là "thế nào để việc học ổn định", nhưng dòng in đậm chỉ trả lời "không bảo đảm hội tụ". Đọc lướt, sinh viên dễ nhớ thành "không làm được". Cách làm (mạng Q, bộ nhớ phát lại, mạng mục tiêu) nằm rải trong các gạch đầu dòng.
2. **"không ngăn phân kỳ" vắng ở trang trả lời,** dù đây là điều kiện quan trọng nhất của mạng mục tiêu. Ngoài ra, "cả hai" ở gạch cuối không rõ chỉ hai cái gì, vì gạch ngay trước chỉ nói về mạng mục tiêu.

*Sửa, vẫn khoảng 80 âm tiết (gộp gạch thứ tư vào câu kết luận):*
- **Kết luận:** phép thử loại bỏ ủng hộ bộ nhớ phát lại và mạng mục tiêu, nhưng bộ ba còn đủ nên không bảo đảm hội tụ.
- Mạng học đặc trưng; chồng khung chưa chắc Markov.
- Rút đều giảm tương quan; mẫu cũ cần Markov, động lực cố định.
- Mạng mục tiêu đứng yên trong chu kỳ, không ngăn phân kỳ.

*Gợi ý trực quan, không tốn âm tiết:* tô hai cụm trong hộp Câu hỏi bằng hai màu, "quan sát quá lớn" một màu và "ổn định" màu kia. Gạch đầu dòng 1 dùng màu thứ nhất, gạch 2–3 dùng màu thứ hai. Sinh viên sẽ thấy ngay mỗi câu trả lời ứng với phần nào của câu hỏi.

### L08-6-04: Tổng kết: câu hỏi tự kiểm tra
Mặt tốt: cả bốn câu đều kiểm một giả thiết hay một phân biệt:
- câu 1: bộ tối ưu không đổi bài toán;
- câu 2: động lực cố định (vận dụng);
- câu 3: cực đại khác hành động kế;
- câu 4: cắt thưởng có thể đổi tập chính sách tối ưu (vận dụng).

Góp ý (tinh chỉnh):
1. **Câu 3 giả định một điều bộ nhớ không có.** Bộ nhớ DQN chỉ lưu (O, A, R, O′, Z, U), không lưu hành động kế. "Hành động kế đã ghi" có thể làm sinh viên lúng túng. Thêm nữa, câu 3 viết tắt "đúng kỳ vọng" trong khi câu 2 viết đủ.
   *Sửa:* "Nếu mẫu lưu thêm hành động kế của hành vi cũ và mục tiêu dùng nó thay phép cực đại, mẫu cũ còn cho đúng kỳ vọng của mục tiêu không?"
2. **Câu 1 có đáp án nguyên văn ở L08-4-05.** Có thể nâng thành câu vận dụng ghép hai kết quả: "Dùng Adam và mạng mục tiêu với C lớn, trọng số trên mảnh hai trạng thái có thôi tăng không?" Muốn trả lời, sinh viên phải dùng cả "bộ tối ưu không đổi dấu bước" lẫn "mọi C, hệ số lớn hơn 1".
3. *Tùy chọn:* chưa câu nào kiểm giả thiết "bộ nhớ phát lại không tạo dữ liệu độc lập cùng phân phối", mà trang 6-03 lại có "rút đều giảm tương quan". Nếu không nâng câu 1, có thể thay nó bằng: "Bộ nhớ đủ lớn, rút đều: các mẫu trong một lô có độc lập cùng phân phối không?"

### L08-6-05: Bài tập về nhà
Đạt.

### L08-6-06: Tài liệu tham khảo
1. **Mạch dẫn dắt: "Lưu ý:" về độ chệch dương nằm sau bài tập về nhà, lặp ý ô "cực đại chệch lên" ở L08-6-01, và vẫn không có lý do.**
   *Sửa:* giữ "Lưu ý:" nhưng thêm mệnh đề lý do: "Cực đại trên các ước lượng có nhiễu thường lớn hơn cực đại giá trị thật, nên mục tiêu DQN chệch lên (độ chệch dương)." Như vậy trang này bổ sung lý do cho ô trên hình, không chỉ lặp lại.
2. *Nhỏ:* giải thích ba tên môi trường ở lần dùng đầu, chẳng hạn "giữ thăng bằng cột (CartPole), hạ cánh tàu (Lunar Lander), chim vượt ống (Flappy Bird)", hoặc tối thiểu "ba môi trường mô phỏng".

---

## Kiểm trình tự NT-RL-14 cho cả bài

| Bước | Yêu cầu | Trang | Kết quả |
|---|---|---|---|
| 1 | Bài toán, có giới hạn của Bài 07 | 1-02 (bộ ba vẫn còn với mạng), 1-05 (bảng và đặc trưng chọn tay không đủ), 1-06 (định nghĩa) | Đạt |
| 2 | Ví dụ chung: xe đua, γ = ½, α = ¼, mạng không tầng ẩn trùng Bài 07 | 1-07 | Đạt |
| 3 | Ứng dụng có nguồn | 1-09 (Mnih và cộng sự 2015, 49 trò, hơn ở 43 trò) | Đạt, đúng chỗ |
| 4 | Tính chất | 1-08; 2-01 → 2-07; hai nguồn bất ổn đo bằng số 2-11 → 2-13; 3-01 → 3-04 | Đạt |
| 5 | Ý tưởng kèm một cập nhật tính tay | 2-08; 3-08 | Đạt |
| 6 | Listing có hàm con | 2-09; 3-09, 3-10 | Đạt |
| 7 | Chạy tay hiện dần ngay sau listing | 2-10; 3-11 | Đạt |
| 8 | Cài đặt, không mã | 3-13 (+ 3-14) | Lệch nhỏ, như lần trước: 3-12 (trường hợp riêng) chen giữa chạy tay và cài đặt |
| 9 | Đánh giá | chi phí 3-15, loại bỏ 3-16, tính đúng 3-06/3-07, phân kỳ 3-18/3-19, tổng hợp và chệch lên 3-17 | Đủ nội dung. Thứ tự trong khối ngược với luật (chi phí và loại bỏ đứng trước tính đúng) |
| 10 | Cải tiến, vòng rút gọn | mạch 4: 4-01 → 4-05; mạch 5: 5-01 → 5-05 | Mạch 4 đạt (giới hạn có số ở 4-01). 5-01 đã bỏ "Mệnh đề 08.9", nhưng giới hạn chồng khung vẫn chỉ có hình và công thức, chưa có con số. Cắt thưởng có số ở 5-03 |
| + | "Câu hỏi:" mỗi mạch; bài tập; bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối | 1-08, 2-14/15, 3-20/21, 4-06/07, 5-06/07/08 | Đạt |
| Tổng kết | Sơ đồ neo, bảng, kết luận, tự kiểm tra (TB32) | 6-01 → 6-04 | Đủ thành phần |

Các lệch ngoài mạch 6 (3-12, thứ tự khối đánh giá, 5-01) chỉ ghi nhận, không tính điểm. Hai lệch **tính vào "Mạch dẫn dắt"** của phần này:
- ở L08-6-01, cắt thưởng không có giới hạn nào dẫn tới trong chuỗi;
- ở L08-6-06, độ chệch dương vẫn nằm sau bài tập về nhà và không có lý do.

**Ranh giới và giả thiết:**
- Không định nghĩa lại Q-learning, bán gradient hay bộ ba; không nêu DQN kép, dueling, phát lại ưu tiên; "Bài tiếp theo" không ghi tên hay số bài.
- "Không bảo đảm hội tụ" có ở cột Bảo đảm (6-01) và ở câu kết luận (6-03).
- Bộ nhớ chỉ "giảm tương quan", không bị nói là tạo dữ liệu độc lập cùng phân phối.
- Mạng mục tiêu được nói đúng là chỉ đứng yên trong chu kỳ, và không ngăn phân kỳ với mọi C (6-02).
- Mạch không dùng số liệu Atari.
- Các yêu cầu chung đều đạt: bìa không có câu luận điểm, có chữ "trường hợp riêng", không có mã nội bộ hay huy hiệu số.

---

## Đề xuất trình bày lại (giữ 7 trang; cả bài đang ở trần 72 trang)

1. **L08-6-01, hình:**
   - mũi tên thứ hai từ "bước tỉ lệ thang gradient" sang Tiền xử lý;
   - ngoặc "cả bốn lấy cực đại" dưới chuỗi, dẫn ra ô "cực đại chệch lên → giới hạn mở";
   - nguồn bất ổn đi vào đúng ô con ở cùng độ cao; giới hạn của DQN treo từ giữa đáy khối; đường vào và đường ra khác màu;
   - nhãn vai trò xám trên các khối.
2. **L08-6-01, bảng:** hàng DQN ghi "bước tỉ lệ thang thưởng, gradient"; bỏ "tập". Nếu lint còn chỗ, thêm "bước TD" vào cột Cập nhật.
3. **L08-6-02:** lý do của ngưỡng ½ ("mục tiêu 2γw vượt w"); tách nhãn "cập nhật mỗi bước" và "đồng bộ mỗi bước".
4. **L08-6-03:** câu kết luận có cả hai vế; thêm "không ngăn phân kỳ" vào gạch mạng mục tiêu; tô màu theo hai phần của câu hỏi.
5. **L08-6-04:** sửa lời câu 3; nâng câu 1 thành câu ghép Adam với mạng mục tiêu.
6. **L08-6-06:** "Lưu ý:" có mệnh đề lý do; giải thích ba tên môi trường.
7. **Chữ thay thế** của hình L08-6-01 và L08-6-02: viết lại theo hình mới.

---

## Câu hỏi cho tác giả

1. Nhãn hình xuống dòng thành nhiều đoạn ≤ 5 âm tiết, như "bộ nhớ một ô, / lô một mẫu, / học, đồng bộ mỗi bước" ở L08-6-02. `deck_lint.py` tính từng đoạn hay gộp cả nhãn? Nếu gộp (khoảng 12 âm tiết), L08-6-02 vượt trần 80 và phải bù trong bảng. Tôi không trừ điểm cho chỗ này.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: kể lại được mục đích và chuỗi phương pháp từ L08-6-01 và L08-6-03, nhưng lý do cắt thưởng, cách sửa θ và cách RMSProp chia bước vẫn không rút ra được từ trang (L08-6-01), nên chưa đủ điều kiện lên 9. |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: trả lời định tính, có điều kiện và có lý do "bộ ba còn đủ", nhưng câu kết luận chỉ có vế phủ định, thiếu "không ngăn phân kỳ", và "cả hai" không rõ chỉ gì (L08-6-03). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: hình đã khớp bảng và giới hạn mở đã lên sơ đồ, nhưng cắt thưởng không có giới hạn dẫn tới, đường nét đứt rối ở mép DQN (L08-6-01), và độ chệch dương vẫn nằm sau bài tập về nhà (L08-6-06). |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: đủ hàng, đủ cột, giới hạn đúng, có giới hạn mở, nhưng ô "cực đại chệch lên" nối nhầm vào Tiền xử lý và hàng DQN không có giới hạn dẫn tới cắt thưởng (L08-6-01). |
| Liên kết ví dụ–toán | 9 | Mốc 9: mọi ký hiệu trên trang đều có nghĩa (θ⁻ là "bản sao", e_o là "đặc trưng chỉ thị", C ghép từ "chu kỳ" và "đồng bộ", hệ số nhân vào trọng số); F đã bỏ, góp ý còn lại chỉ là tinh chỉnh. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: hai kết quả ở L08-6-02 đều có lý do và trực giác, bậc thang có đủ điều kiện, nhưng ngưỡng γ > ½ (L08-6-02) và độ chệch dương (L08-6-06) chưa có lý do trên trang. |
| Câu hỏi tự kiểm tra | 9 | Mốc 9: có câu khái niệm (câu 3) và câu vận dụng (câu 2, câu 4), mỗi câu kiểm một giả thiết hay một phân biệt; chỉ còn sửa lời câu 3 và nâng câu 1 (L08-6-04). |
