# Nhận xét của Codex: mạch 6 "Tổng kết", Bài 08 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `ea05aec`; 7 trang (L08-6-00, L08-6-01, L08-6-02, L08-6-03, L08-6-04, L08-6-05, L08-6-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-31-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 9,0; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng -0,21).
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
# Nhận xét bản sửa mạch 6 — Tổng kết, Bài 08

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Khi quan sát quá lớn để tự thiết kế đặc trưng, em có thể dùng mạng nơ-ron để học giá trị hành động, nhưng việc học trực tuyến có thể bất ổn. Phần tổng kết cho em thấy DQN xử lý hai nguồn bất ổn như thế nào, vì sao cần cải tiến thêm bộ tối ưu và cách biểu diễn quan sát, rồi quay lại câu hỏi liệu những cách làm này có bảo đảm hội tụ hay không (L08-6-00 đến L08-6-03).

### 2. Các phương pháp và thuật toán

#### Q-learning trực tuyến với mạng — L08-6-01, L08-6-02

**Ý tưởng.** Học ngay từ chuyển vừa quan sát được, dùng chính mạng đang học để tính mục tiêu.

Em kể được các bước sau.

1. Thu một chuyển mới.
2. Dùng mạng hiện tại để tính mục tiêu, trong đó có phép lấy cực đại.
3. Cập nhật mạng rồi tiếp tục với chuyển kế tiếp.

Vì mạng tự học đặc trưng, cách này có thể áp dụng khi quan sát lớn. Tuy nhiên, hai chuyển liền nhau có thể kéo mạng theo cùng một hướng. Khi sửa mạng, mục tiêu cũng có thể thay đổi.

**Mạng được sửa dựa trên chênh lệch nào, và sửa theo hướng nào:** không rút ra được từ trang chiếu (L08-6-01). Cột *Cập nhật* chỉ cho biết mạng nào tạo mục tiêu.

#### DQN — L08-6-01 đến L08-6-03

**Ý tưởng.** Trộn lại các chuyển đã thu và dùng một bản sao của mạng để tạo mục tiêu ổn định trong từng chu kỳ.

1. Lưu các chuyển vào bộ nhớ phát lại.
2. Rút đều một lô từ bộ nhớ.
3. Dùng mạng mục tiêu để tính mục tiêu cho lô.
4. Cập nhật mạng đang học.
5. Định kỳ đồng bộ mạng mục tiêu với mạng đang học.

Hai mũi tên màu cam trên L08-6-01 giúp em hiểu ngay vì sao DQN cần hai cơ chế. Rút lô giúp giảm tương quan giữa các mẫu. Bản sao giữ mục tiêu của cùng một mẫu đứng yên trong chu kỳ.

Em cũng biết cách trở về Q-learning trực tuyến bằng cách chỉ giữ một chuyển, dùng lô một mẫu, cập nhật và đồng bộ mỗi bước.

**Chu kỳ đồng bộ đếm theo bước môi trường hay bước tối ưu:** không rút ra được từ trang chiếu (L08-6-01, L08-6-02). Em phải nhớ lại mạch 3.

#### SGD, RMSProp và Adam — L08-6-01, L08-6-04

**Ý tưởng.** Thay cách xác định độ dài bước cập nhật để mỗi tọa độ có thể được điều chỉnh phù hợp với độ lớn gradient của nó.

Em hiểu rằng vấn đề của cách cập nhật cũ là gradient lớn dẫn tới bước lớn. RMSProp và Adam thay đổi bước theo từng tọa độ, vẫn dùng dữ liệu của DQN và vẫn còn bộ ba bất ổn.

Tuy nhiên, có ba điều em chưa kể được khi chỉ nhìn phần tổng kết.

- SGD cập nhật thế nào và vì sao bước của nó phụ thuộc thang gradient.
- RMSProp lưu đại lượng gì rồi dùng đại lượng đó để điều chỉnh bước.
- Adam khác RMSProp ở đâu.

Cả ba đều **không rút ra được từ trang chiếu** (L08-6-01, L08-6-04). Em chỉ biết tên hai bộ tối ưu được đặt chung một hàng.

#### Tiền xử lý quan sát Atari — L08-6-01, L08-6-03, L08-6-04

**Ý tưởng của chồng khung.** Cho mạng xem nhiều khung liên tiếp để nhận biết chuyển động mà một khung riêng lẻ không thể hiện được.

Em có thể kể rằng mạng nhận một chồng khung thay cho một ảnh, rồi DQN vẫn học như trước. Cách này giúp phân biệt hướng bay của bóng, nhưng có thể vẫn thiếu lịch sử để quan sát có tính Markov.

**Ý tưởng của cắt phần thưởng.** Giảm sự khác biệt về thang phần thưởng giữa các trò để việc chọn bước học dễ hơn.

Lần này em hiểu được động cơ nhờ nhãn “thưởng khác thang” trên hình L08-6-01. Em cũng thấy nguy cơ hai phần thưởng khác nhau có thể trở nên giống nhau sau khi cắt, làm thay đổi lựa chọn tối ưu.

**Quy tắc cắt cụ thể và thứ tự đưa các khung vào mạng:** không rút ra được từ trang chiếu (L08-6-01, L08-6-04).

#### Các trường hợp riêng — L08-6-02

Đây là phần em dễ kể lại nhất.

- DQN trở về Q-learning trực tuyến khi chỉ dùng chuyển mới nhất và đồng bộ mỗi bước.
- Q-learning trực tuyến với mạng trở về Q-learning bán gradient tuyến tính khi bỏ tầng ẩn và dùng đặc trưng cố định.
- Khi mỗi quan sát được biểu diễn bằng một đặc trưng chỉ thị riêng, cách học tuyến tính trở về Q-learning bảng.

Mũi tên chéo ghi “bậc dưới: trường hợp riêng” giúp em đọc đúng chiều. Điều kiện đặc trưng cố định ở bước giữa phải nhớ lại từ Bài 07 và mạch 2.

### 3. Công thức và ký hiệu

Phần này không có công thức hiển thị độc lập. Các ký hiệu quan trọng nằm trong bảng, sơ đồ và câu hỏi.

- **\(Q,\theta,\theta^-\) — L08-6-01 đến L08-6-03.** \(Q\) biểu diễn giá trị hành động. \(\theta\) là tham số đang học, còn \(\theta^-\) là bản sao dùng để tạo mục tiêu. Em hiểu sự khác biệt giữa hai bộ tham số. Cách dùng sai số giữa mục tiêu và dự đoán để sửa \(\theta\) không rút ra được từ trang chiếu.
- **\(x(o)=e_o\) — L08-6-02.** \(o\) là quan sát. \(x(o)\) là đặc trưng của quan sát đó. \(e_o\) là đặc trưng chỉ thị để chọn riêng ô tương ứng trong bảng. Nhãn dưới công thức giúp em nhận ra trường hợp này.
- **\(C\) — L08-6-02.** Em suy ra đây là độ dài chu kỳ đồng bộ. Đơn vị của chu kỳ không rút ra được từ trang chiếu.
- **\(\gamma>\tfrac12,\ \alpha\in(0;1)\) — L08-6-02.** Em nhận ra hệ số chiết khấu và bước học đã học trước đó. Trang cho biết hai điều kiện này cùng với trọng số đầu khác không dẫn tới phản ví dụ phân kỳ.
- **\(2\gamma>1\) — L08-6-02.** Em hiểu rằng bất đẳng thức này dẫn tới việc trọng số bị nhân với một hệ số lớn hơn một sau mỗi chu kỳ. Vì sao xuất hiện số \(2\), và vì sao mục tiêu cố định vẫn đẩy trọng số ra xa không, **không rút ra được từ trang chiếu**.
- **\(p\) — L08-6-04.** Đây là động lực môi trường. Nếu động lực thay đổi, mẫu cũ có thể phản ánh một phân phối kết quả khác với phân phối hiện tại.
- **\(+1,+100\) — L08-6-04.** Hai mức thưởng dùng để hỏi về việc mất thông tin độ lớn sau khi cắt. Em cần nhớ lại quy tắc cắt ở mạch 5 để trả lời.

### Những chỗ sinh viên cần được giúp trước hết

1. **L08-6-01:** nhìn vào bảng phải kể được mạng thực sự cập nhật như thế nào.
2. **L08-6-02:** nhìn vào phản ví dụ phải hiểu vì sao một mục tiêu đứng yên vẫn có thể gây phân kỳ khi đồng bộ.
3. **L08-6-04:** biết chính xác giả thiết của từng câu hỏi để tránh suy rộng kết quả.
4. **L08-6-06:** hiểu vì sao phép cực đại có thể gây chệch dương.

---

## Đánh giá chung về bản sửa

**Bản này tiến bộ rõ nhất ở sơ đồ L08-6-01 và câu trả lời trung tâm L08-6-03.** Hai thiếu sót lớn của vòng trước là động cơ cắt thưởng và kết luận chỉ nói về giới hạn đã được xử lý. Bậc thang L08-6-02 tiếp tục là hình trực quan tốt nhất của mạch.

Điểm cần cải thiện nhất hiện nay là **khả năng tự ôn lại bằng bảng**. Bảng có đủ tên phương pháp, nhưng sinh viên nhìn vào cột *Cập nhật* vẫn khó tái hiện thao tác học. Một số câu bị rút gọn đến mức làm mất điều kiện của kết quả.

Tôi ưu tiên bảy ảnh hiện tại và `mach.md`, dùng `cac-mach-khac.md` để kiểm tra kiến thức đã học, đồng thời đối chiếu trực tiếp với báo cáo trong `nhan-xet-truoc.md`. Trang web học phần không truy cập được qua công cụ duyệt web trong lần kiểm tra này. Các nhận xét dưới đây dựa trên bản đính kèm mà tác giả xác định là bản hiện hành.

## Đối chiếu với đề xuất lần trước

### Đã thực hiện tốt

- **L08-6-01 — Bổ sung động cơ cắt thưởng.** Đã có đường dẫn từ vấn đề thang gradient sang tiền xử lý, kèm nhãn “thưởng khác thang”. Hàng DQN cũng đã nhắc đến thưởng. Sinh viên có thể nối mạch 4 với mạch 5.
- **L08-6-01 — Đưa chệch dương thành giới hạn chung.** Ngoặc “cả bốn lấy cực đại” đã khắc phục cách nối dễ gây hiểu nhầm rằng chệch dương thuộc riêng tiền xử lý.
- **L08-6-01 — Tách đường vào và đường ra của DQN.** Hai nguồn bất ổn đi thẳng vào hai cơ chế tương ứng bằng mũi tên màu cam. Hai giới hạn tiếp theo xuất phát từ đáy khối DQN. Hình dễ đọc hơn đáng kể.
- **L08-6-02 — Sửa nhãn điều kiện trường hợp riêng.** “Cập nhật mỗi bước” và “đồng bộ mỗi bước” đã được tách thành hai dòng rõ nghĩa.
- **L08-6-03 — Khôi phục vế khẳng định của kết luận.** Phép thử loại bỏ đã trở lại. Trang cũng nêu trực tiếp giới hạn của mạng mục tiêu đối với phân kỳ.
- **L08-6-01, L08-6-02 — Cập nhật chữ thay thế của hình.** Mô tả trong `mach.md` hiện đã phản ánh đúng phần lớn cấu trúc trên ảnh. Lỗi lệch phiên bản giữa hình và chữ thay thế của vòng trước đã được xử lý.

### Đã thực hiện một phần

- **L08-6-02 — Giải thích ngưỡng phân kỳ.** Đã thêm \(2\gamma>1\), đúng với phương án ngắn của vòng trước. Tuy vậy, đây mới là cách viết tương đương của \(\gamma>\tfrac12\). Sinh viên vẫn phải nhớ nguồn gốc hệ số \(2\).
- **L08-6-03 — Làm rõ hai cơ chế được phép thử loại bỏ ủng hộ.** Cụm “hai cơ chế” dễ hiểu hơn “cả hai”, vì hai gạch ngay trước đã gọi tên chúng. Có thể làm rõ thêm bằng bố cục.
- **L08-6-04 — Sửa câu 3.** Đã bỏ hàm ý rằng bộ nhớ mặc định lưu sẵn hành động kế. Vẫn thiếu giả thiết bổ sung hành động này vào mẫu và thiếu đối tượng của cụm “đúng kỳ vọng”.
- **L08-6-06 — Giải thích chệch dương.** Đã xác định phép cực đại được lấy trên các ước lượng. Chưa cho thấy vì sao sai số ước lượng dễ bị khuếch đại khi lấy cực đại.

### Chưa thực hiện hoặc cần cân nhắc lại

- **L08-6-01:** cột *Cập nhật* chưa nêu phép cập nhật TD. Các nhãn vai trò của từng khối chưa được thêm.
- **L08-6-03:** chưa dùng màu liên kết hai vế của câu hỏi với từng phần trả lời. Đây là tinh chỉnh hữu ích, không phải thiếu sót bắt buộc.
- **L08-6-04:** câu 1 vẫn giữ nguyên. Tôi đề nghị sửa giả thiết của câu này, nhưng **không áp dụng nguyên văn** đề xuất ghép Adam với chu kỳ đồng bộ lớn của vòng trước. Lý do được giải thích ở phần nhận xét từng trang.
- **L08-6-06:** ba môi trường trong sổ tay mã vẫn chỉ được nêu tên.
- **L08-6-01:** việc giữ chữ “tập” trong “tập chính sách tối ưu” là hợp lý về chuyên môn. Nên tiết kiệm chữ ở chỗ khác.

---

## Nhận xét từng trang và cách sửa

### L08-6-00 — Tổng kết

**Đạt yêu cầu NT-RL-18.** Năm cụm từ khóa đều mô tả kiến thức thu được sau mạch. Các cụm có nội dung tương ứng ở những trang sau. Không cần thêm câu dẫn.

**Tinh chỉnh về chiều đọc.** Dòng thứ hai ghi “từ bảng Q đến DQN”, trong khi hình L08-6-02 đi từ DQN xuống bảng Q. Hai chiều đều đúng, nhưng nên thống nhất để sinh viên nhận lại ngay sơ đồ khi chuyển trang.

Đề xuất thay bằng:

> chuỗi trường hợp riêng từ DQN đến bảng Q

Không trừ điểm riêng cho sự khác chiều hiện tại.

### L08-6-01 — Tổng kết: bốn phương pháp

Đây là trang cần dành nhiều công sửa nhất trong vòng tiếp theo.

#### 1. Cột cập nhật chưa cho biết cách học

**Tiêu chí bị trừ — Ý đồ của mạch, Bảng phương pháp và giới hạn.**

Hai ô “mục tiêu theo \(\theta\)” và “mục tiêu theo bản sao \(\theta^-\)” trả lời được câu hỏi *ai tạo mục tiêu*. Sinh viên vẫn chưa biết phải làm gì sau khi có mục tiêu.

Hàng RMSProp, Adam cũng chỉ nêu kết quả mong muốn là “bước riêng mỗi tọa độ”.

**Đề xuất sửa các ô ngay trên L08-6-01.**

- Q-learning trực tuyến: “Bước TD với mục tiêu theo \(\theta\)”.
- DQN: “Bước TD với mục tiêu theo \(\theta^-\)”.
- RMSProp, Adam: “Chuẩn hóa bước từng tọa độ”.
- Tiền xử lý: “Như DQN”.

Để có chỗ, đổi tiêu đề cột *Bảo đảm* thành *Bảo đảm hội tụ* và gộp bốn ô giống nhau thành một ô chung ghi “Không có bảo đảm tổng quát”.

Có thể đặt chú thích ngắn dưới hai ô con DQN trong hình, bằng cách thay phần nhãn đang lặp tên cơ chế:

- Bộ nhớ phát lại — “trộn mẫu”.
- Mạng mục tiêu — “giữ mục tiêu”.

Nếu cần nhắc sự khác nhau giữa RMSProp và Adam, dùng hai nhãn ngắn trong khối bộ tối ưu, “RMSProp: bình phương gradient” và “Adam: thêm trung bình gradient”. Phần hiệu chỉnh độ chệch đã được học ở L08-4-03 nên không cần đưa lại công thức.

#### 2. Giới hạn của SGD đang được gán quá rộng cho DQN

**Tiêu chí bị trừ — Bảng phương pháp và giới hạn, Liên kết ví dụ–toán.**

Cụm “bước tỉ lệ thang gradient và thưởng” dễ làm sinh viên hiểu rằng mọi phiên bản DQN đều có tính chất này và rằng nhân phần thưởng với một hệ số luôn làm bước cập nhật tăng đúng hệ số ấy.

L08-4-01 minh họa điều này trong một cấu hình cụ thể với SGD, khi các tham số ban đầu bằng không. Trong trường hợp tổng quát, sai số TD còn có phần dự đoán và phần bootstrap.

**Sửa L08-6-01** bằng cách tách hai ý:

- “SGD nhạy với thang gradient”.
- “Thưởng các trò khác thang”.

Giữ “một khung thiếu hướng bay” như giới hạn thứ ba.

Cách viết này cũng giúp phân biệt chức năng của hai cải tiến. Bộ tối ưu điều chỉnh bước theo tọa độ. Cắt thưởng thay đổi tín hiệu học và có thể thay đổi mục tiêu điều khiển.

#### 3. Hai giới hạn của tiền xử lý đang viết như kết quả tất yếu

**Tiêu chí bị trừ — Bảng phương pháp và giới hạn.**

“Chưa Markov; đổi tập chính sách tối ưu” mạnh hơn kết quả đã học.

- L08-5-02 nói chồng khung **chưa chắc** tạo quan sát Markov.
- L08-5-05 đưa ra trường hợp cắt thưởng **có thể** thay đổi tập chính sách tối ưu.

Đề xuất thay ô giới hạn bằng:

> Chưa chắc Markov. Có thể đổi tập chính sách tối ưu.

Hai từ chỉ mức độ này đáng giữ hơn một số nhãn lặp trên sơ đồ.

#### 4. Hình đã đúng quan hệ nhưng vẫn quá nhỏ khi trình chiếu

**Tiêu chí bị trừ — Mạch dẫn dắt.**

Trong ảnh 1600 × 900, sơ đồ chỉ chiếm một dải cao khoảng 180 điểm ảnh. Chữ trong hình nhỏ bằng khoảng một nửa chữ bảng. Nút “cực đại chệch lên” nằm bên trái, còn ngoặc dẫn tới nó chạy gần hết chiều rộng hình và sát đầu bảng.

Một sinh viên ngồi xa phải theo mũi tên vòng từ phải về trái đúng lúc bắt đầu đọc bảng từ trái sang phải.

**Đề xuất hình thay thế trên L08-6-01, giữ nguyên diện tích trang.**

- Hàng trên gồm ba khối lớn là quan sát lớn, Q-learning trực tuyến và DQN.
- Giữa Q-learning trực tuyến với DQN có hai đường song song. Đường trên nối mẫu liền nhau với bộ nhớ phát lại, đường dưới nối mục tiêu di động với mạng mục tiêu.
- Bên phải DQN tách thành hai nhánh cùng cấp. Nhánh thứ nhất dẫn tới bộ tối ưu thích nghi. Nhánh thứ hai dẫn tới tiền xử lý, với hai đầu vào là thiếu hướng bay và chênh lệch thang thưởng.
- Dưới toàn bộ hình đặt một ngoặc ngang, ở giữa ghi “Cực đại có thể chệch lên”. Bỏ đường vòng về ô phía trái và nhãn “giới hạn mở” đang đứng riêng.

Cho hiện lần lượt hai cơ chế DQN, hai cải tiến rồi giới hạn chung. `mach.md` hiện không ghi lượt bấm nào ở trang này.

Bố cục đó còn giúp sinh viên hiểu rằng bộ tối ưu thích nghi và tiền xử lý là hai cải tiến có thể kết hợp, mỗi cải tiến giải quyết một vấn đề khác nhau.

### L08-6-02 — Tổng kết: kết quả chính

**Điểm mạnh.** Bậc thang được thiết kế tốt. Các khối đều là phương pháp học, ba điều kiện thu hẹp nằm ngay trên đường nối, chiều quan hệ được giải thích bằng chữ “trường hợp riêng”. Nên giữ hình này.

#### 1. Phân biệt kỳ vọng có điều kiện với phân phối dữ liệu

**Tiêu chí bị trừ — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh.**

Cụm “mẫu cũ: kỳ vọng mục tiêu không tùy hành vi” dễ được nhớ thành hành vi thu thập dữ liệu không ảnh hưởng đến việc học.

Kết quả ở L08-3-06 hẹp hơn. Khi đã cố định cặp quan sát–hành động và mạng mục tiêu, với những giả thiết trên trang, kỳ vọng mục tiêu không phụ thuộc hành vi cũ. Hành vi vẫn ảnh hưởng đến tần suất xuất hiện của từng cặp trong bộ nhớ.

L08-3-07 còn chỉ ra trường hợp mẫu từng góp vào mạng mục tiêu khiến kết luận chỉ gần đúng. Đây là giới hạn hữu ích khi dùng kết quả lý thuyết để giải thích DQN thực tế.

**Sửa L08-6-02:**

- Ô kết quả: “Với cùng cặp quan sát–hành động, kỳ vọng mục tiêu không tùy hành vi cũ.”
- Ô giả thiết: đổi “cặp xác suất dương” thành “cặp có xác suất dương”.
- Ô lý do: “Môi trường sinh phần tiếp nối. Cực đại không dùng hành động kế.”

Có thể dùng hình nhỏ thay một phần chữ trong hai ô cuối. Sao lại cấu trúc của L08-3-07 với một đường từ hành vi tới cặp quan sát–hành động, một đường từ môi trường tới phần tiếp nối và dấu gạch chéo trên hành động kế. Hình không cần số liệu.

#### 2. Ngưỡng phân kỳ đã có nhưng trực giác vẫn thiếu

**Tiêu chí bị trừ — Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán.**

Bản sửa đã ghi đủ điều kiện \(\gamma>\tfrac12\), \(\alpha\in(0;1)\), trọng số đầu khác không và kết luận với mọi \(C\). Đây là cải thiện thực chất.

Tuy nhiên, “vì \(2\gamma>1\)” chưa giải thích nguồn gốc của hệ số hai.

**Đề xuất trực quan trên L08-6-02.** Thay một phần ô *Lý do* bằng hình hai trạng thái thu gọn, lấy lại từ L08-3-18:

- Nút trái ghi \(w\), nút phải ghi \(2w\).
- Mũi tên chuyển sang phải ghi thưởng bằng không.
- Mũi tên mục tiêu quay lại ghi \(2\gamma w^-\).
- Chú thích “Đồng bộ đẩy mục tiêu xa 0”.

Có thể dùng lời thay hình nếu không đủ diện tích:

> Giá trị trạng thái kế gấp đôi. Sau mỗi chu kỳ, trọng số xa 0 hơn.

Điều kiện \(\gamma>\tfrac12\) vẫn giữ ở cột giả thiết. Cách này giải thích được cả trường hợp trọng số đầu âm. Không cần đưa lại công thức đầy đủ của hệ số chu kỳ hoặc số liệu chạy tay.

#### 3. Bậc thang cần thêm một điều kiện ngắn

**Tiêu chí bị trừ — Liên kết ví dụ–toán.**

Ở mũi tên từ mạng sang tuyến tính, “không tầng ẩn” nên được bổ sung bằng “đặc trưng cố định”, nhất quán với L08-2-04.

Ở mũi tên đầu, có thể thay “đồng bộ mỗi bước” bằng “đồng bộ sau cập nhật”. Việc cập nhật mỗi bước đã có ngay phía trên. Nhờ vậy sinh viên biết thứ tự thực hiện.

Với \(C\), nên dùng nhãn “chu kỳ đồng bộ” ở ô kết quả hoặc trên hình, giúp ký hiệu có nghĩa ngay tại nơi xuất hiện.

### L08-6-03 — Tổng kết: vấn đề trung tâm

**Đây là trang sửa thành công nhất về nội dung.**

Câu hỏi khớp về nghĩa với L08-1-10. Ba dòng trả lời bao quát việc học đặc trưng, bộ nhớ phát lại và mạng mục tiêu. Kết luận đã chứa cả bằng chứng thực nghiệm lẫn giới hạn lý thuyết.

Trang đạt các yêu cầu quan trọng của TB32:

- Trả lời định tính.
- Có điều kiện dùng mẫu cũ.
- Chỉ khẳng định giảm tương quan.
- Giới hạn thời gian cố định mục tiêu trong một chu kỳ.
- Không hứa hẹn hội tụ tổng quát.

**Tinh chỉnh L08-6-03 — Trả lời câu hỏi trung tâm.**

Nên diễn đạt rõ hơn quan hệ giữa phép thử loại bỏ và tính ổn định. Phép thử ở L08-3-16 cho thấy lợi ích đối với điểm kiểm định trong các trò được thử. Nó không trực tiếp chứng minh rằng thuật toán hội tụ.

Bản đề xuất dưới đây giữ ba gạch đầu dòng và câu kết luận, không thêm trang:

> **Câu hỏi:** Khi quan sát quá lớn để thiết kế đặc trưng, học hàm Q bằng mạng nơ-ron thế nào cho ổn định?
>
> - Mạng học đặc trưng. Chồng khung chưa chắc bảo đảm tính Markov.
> - Phát lại giảm tương quan. Mẫu cũ cần quan sát Markov và động lực cố định.
> - Mạng mục tiêu giữ mục tiêu từng mẫu cố định trong một chu kỳ.
>
> **Kết luận:** Thử nghiệm Atari ủng hộ hai cơ chế của DQN. Bộ ba bất ổn vẫn còn, nên không có bảo đảm hội tụ tổng quát.

Nếu dùng bản này, giữ kết quả “không ngăn phân kỳ” nổi bật ở L08-6-02. Một phương án khác là giữ nguyên câu chữ hiện tại và chỉ đổi “phép thử loại bỏ” thành “phép thử loại bỏ trên Atari” sau khi tiết kiệm chữ ở câu hỏi.

Về hình thức, tô cùng một màu cho “quan sát quá lớn” và “Mạng học đặc trưng”. Dùng màu thứ hai cho “ổn định” cùng hai cơ chế của DQN. Không cần thêm hộp hay biểu tượng.

### L08-6-04 — Tổng kết: câu hỏi tự kiểm tra

Bộ câu hỏi đã có cả nhận biết khái niệm và vận dụng sang tình huống khác. Câu 2 và câu 4 đặc biệt phù hợp với mục đích tổng kết.

#### Câu 1 — Cần giữ đúng phạm vi của kết quả về Adam

**Tiêu chí bị trừ — Câu hỏi tự kiểm tra.**

Câu hiện hành hỏi trọng số có thôi tăng khi thay SGD bằng Adam hay không. L08-4-05 chứng minh trọng số tiếp tục tăng với đồng bộ mỗi bước, hệ số chiết khấu lớn hơn một nửa trong cấu hình đã xét và trọng số đầu dương.

L08-3-18 chứng minh phân kỳ với mọi chu kỳ đồng bộ cho quy tắc cập nhật tuyến tính dùng bước học cố định. Không thể dùng ngay hệ số chu kỳ đó để kết luận cho Adam.

Vì vậy, tôi điều chỉnh khuyến nghị của vòng trước về việc tăng \(C\) trong câu hỏi Adam.

**Sửa L08-6-04:**

> Trong phản ví dụ đã xét, đồng bộ mỗi bước và trọng số đầu dương. Thay SGD bằng Adam có làm trọng số thôi tăng không?

Đáp án mong đợi là không. Gradient vẫn có dấu khiến bước cập nhật tiếp tục làm trọng số tăng.

Nếu muốn tăng mức vận dụng và tiết kiệm chữ, có thể thay hẳn câu này bằng:

> Rút đều từ bộ nhớ lớn có bảo đảm các mẫu độc lập cùng phân phối không?

Phương án sau kiểm tra một phân biệt quan trọng mà ba câu còn lại chưa kiểm tra.

#### Câu 2 — Đạt

**L08-6-04.** Câu này thay đổi đúng một giả thiết của mệnh đề dùng mẫu cũ. Đáp án cần là “không còn bảo đảm”, vì kỳ vọng dưới động lực cũ và động lực mới vẫn có thể tình cờ trùng nhau.

Nên đổi “còn cho đúng” thành “còn bảo đảm đúng” để tránh dẫn sinh viên đến kết luận tuyệt đối.

#### Câu 3 — Chưa rõ kỳ vọng được so với cái gì

**Tiêu chí bị trừ — Câu hỏi tự kiểm tra.**

Nếu dùng hành động kế của hành vi cũ, mẫu có thể vẫn cho đúng kỳ vọng của mục tiêu gắn với chính hành vi cũ ấy. Điều bị mất là sự tương ứng với mục tiêu cực đại đang xét.

Đề xuất sửa L08-6-04:

> Nếu lưu thêm hành động kế của hành vi cũ rồi dùng nó thay cực đại, kỳ vọng mục tiêu có còn như DQN không?

Đáp án mong đợi là không nhất thiết. Hai kỳ vọng có thể trùng nếu hành động kế luôn đạt cực đại.

#### Câu 4 — Đạt, có thể tăng khả năng tự giải thích

**L08-6-04.** Hai mức thưởng tạo ra tình huống vận dụng mới và không phải số liệu lặp lại của ví dụ xe đua. Câu hỏi phù hợp với TB32.

Có thể sửa ngắn hơn:

> Hai hành động cho thưởng +1 và +100 rồi kết thúc. Cắt thưởng có thể làm cả hai cùng tối ưu không?

Sinh viên thấy ngay cơ chế mất thứ tự ưu tiên. Không cần tính tay thêm một ví dụ đầy đủ.

### L08-6-05 — Bài tập về nhà

**Đạt.** Bảng phân biệt rõ bài trong ghi chú với bài trong tệp bài tập. Bốn hàng tương ứng bốn mạch nội dung, các số bài khớp với các trang bài tập đã học.

Đây là trang có mật độ và khoảng trắng tốt. Không cần thêm bài tập tổng hợp vì L08-5-07 và L08-5-08 đã đảm nhiệm đúng vai trò đó.

### L08-6-06 — Tài liệu tham khảo

#### 1. Giới hạn mở cần một lý do dễ nhớ

**Tiêu chí bị trừ — Cân bằng trực giác–chứng minh, Mạch dẫn dắt.**

Câu hiện tại đã dùng “có thể chệch lên”, đúng hơn cách khẳng định tuyệt đối. Tuy vậy, nó vẫn gần như lặp lại ô giới hạn mở trên L08-6-01.

Đề xuất sửa L08-6-06 bằng một câu giải thích cơ chế:

> **Lưu ý:** Khi các ước lượng có nhiễu, phép cực đại dễ chọn giá trị bị ước lượng quá cao. Mục tiêu DQN vì thế có thể chệch lên.

Có thể chuyển câu này lên L08-6-03 nếu còn chỗ sau khi rút gọn, hoặc giữ tại L08-6-06 như lời giải thích cho giới hạn đã nêu trước trong sơ đồ.

Không cần giới thiệu phương pháp giải quyết của bài sau.

#### 2. Ba tên môi trường chưa được giải thích

**L08-6-06 — Mạch dẫn dắt, mức tinh chỉnh.**

Đề xuất rút gọn thành:

> Sổ tay mã (notebook) thực hành DQN trên ba môi trường mô phỏng CartPole, Lunar Lander và Flappy Bird.

Nếu các tên môi trường chưa từng xuất hiện trong học phần, có thể dùng tên mô tả tiếng Việt kèm tên riêng trong ngoặc và rút gọn phần thư mục khác để bù mật độ.

Dòng “Bài tiếp theo” không ghi tên hay số hiệu bài sau, đúng ranh giới đã chốt.

---

## Kiểm tra trình tự NT-RL-14 theo mười bước

Tôi đếm được 65 trang trong `cac-mach-khac.md` và 7 trang trong mạch Tổng kết. **Toàn bài có đúng 72 trang, gồm 6 mạch.** Mọi đề xuất ở trên đều dùng lại trang hiện có.

Dưới đây là kiểm tra theo thứ tự thực tế trong tệp, kể cả khi số hiệu trang không tăng liên tục. Tôi chỉ tính điểm cho mạch 6.

1. **Bài toán — Đạt.** L08-1-02 nhắc lại bộ ba bất ổn. L08-1-05 chỉ ra giới hạn của bảng và đặc trưng chọn tay. L08-1-06 đặt bài toán điều khiển từ quan sát lớn bằng mạng Q. Bìa L08-1-01 không có câu luận điểm.

2. **Ví dụ chung — Đạt.** L08-1-07 có đầy đủ xe đua, ba trạng thái, hai hành động, mức nóng, \(\gamma=\tfrac12\), \(\alpha=\tfrac14\) và mạng không tầng ẩn. Quan hệ với Bài 07 đã được nêu.

3. **Ứng dụng thực tế có nguồn — Đạt.** L08-1-09 trình bày Atari và nguồn Mnih cùng cộng sự (2015), đứng ngay sau ví dụ chung trong thứ tự trình chiếu.

4. **Tính chất — Đạt về cấu trúc.** L08-1-08 cho thấy giới hạn biểu diễn của mức nóng. L08-2-01 đến L08-2-07 chuẩn bị mạng Q và mất mát TD. Sau cách làm thô, L08-2-11 đến L08-2-13 đo bằng số hai nguồn bất ổn. Cách tổ chức này khớp yêu cầu riêng của Bài 08.

5. **Ý tưởng kèm cập nhật tính tay — Đạt.** L08-2-08 cho cách làm thô, L08-3-08 cho DQN. Cả hai đều có cập nhật cụ thể trên dữ liệu xe đua.

6. **Thuật toán có listing và hàm con — Đạt về nội dung.** L08-2-09 và L08-3-09, L08-3-10 có thủ tục, hàm con và vị trí các thao tác cần thay đổi.

7. **Chạy tay hiện dần ngay sau listing — Đạt.** L08-2-10 và L08-3-11 đều đứng ngay sau listing tương ứng, mỗi trang có năm lượt hiện. Dữ liệu và cách tham số hóa được giữ nhất quán.

8. **Cài đặt — Có một chỗ chuyển cần cân nhắc.** L08-3-13 có đúng các lưu ý cài đặt, L08-3-14 cho cấu hình. L08-3-12 về trường hợp riêng nằm giữa chạy tay và cài đặt. Trang này có vai trò giải thích kết quả chạy tay nên không phải một đứt gãy lớn. Nếu muốn thứ tự sát khung hơn, có thể đặt L08-3-12 ở đầu phần đánh giá. Đây là ghi nhận về **Mạch dẫn dắt** ngoài phạm vi điểm mạch 6.

9. **Đánh giá — Đủ nhiều thành phần, còn một số khoảng trống.** L08-3-15 có chi phí, L08-3-16 có phép thử loại bỏ, L08-3-06 và L08-3-07 có mệnh đề về kỳ vọng, L08-3-18 và L08-3-19 có phản ví dụ phân kỳ, L08-3-17 tổng hợp giới hạn. Chưa thấy phần điểm bất động và đánh giá phương sai được trình bày rõ như yêu cầu chung. Câu “bảng không cho độ phân tán” là một cảnh báo đúng về bằng chứng thực nghiệm. Tôi không coi thứ tự chi phí trước mệnh đề là lỗi bắt buộc, vì NT-RL-14 quy định các nội dung cần có trong bước đánh giá nhưng không ấn định rõ thứ tự con của chúng. Ghi nhận về **Mạch dẫn dắt**, không trừ sang mạch 6.

10. **Hai cải tiến theo vòng rút gọn — Cơ bản đạt.** L08-4-01 đến L08-4-05 có giới hạn bằng số, ý tưởng, vị trí thay đổi, chạy tay trên cùng lô và kết quả. L08-5-01 đến L08-5-05 có ví dụ về hai hướng bay, chồng khung, listing thay đổi, chạy tay và hệ quả cắt thưởng. Riêng L08-5-01 có tọa độ bóng cụ thể nhưng chưa lượng hóa trực tiếp mức mất thông tin của một khung. Đây là chỗ có thể làm rõ thêm nếu áp dụng chặt yêu cầu “giới hạn bằng một con số”.

### Các yêu cầu xuyên suốt

- **Câu hỏi và bài tập:** có L08-1-08, L08-2-14/15, L08-3-20/21, L08-4-06/07, L08-5-06/07/08. Bài tập tổng hợp và lời giải ở đúng cuối mạch nội dung cuối.
- **Khung khái niệm:** mạng Q ở L08-2-01 đến L08-2-04 và bộ nhớ phát lại ở L08-3-01/02 có ví dụ, phi ví dụ và quan hệ rõ. Mạng mục tiêu có phi ví dụ ở L08-3-04. Mạch 6 không đưa thêm thuật toán mới nên không cần lặp lại toàn bộ khung định nghĩa.
- **Ranh giới Bài 06–07:** L08-6-02 dùng quan hệ trường hợp riêng để ôn lại. Không định nghĩa lại kiến thức cũ.
- **Ranh giới Bài 09:** L08-6-01 và L08-6-06 chỉ nêu chệch dương như giới hạn mở. Không giới thiệu các phương pháp dành cho bài sau.
- **Điều kiện thực nghiệm Atari:** L08-3-16 ghi đúng bản chất của phép thử loại bỏ, gồm năm trò, \(10^7\) khung, ba bước học và điểm lượt trung bình cao nhất qua các lần kiểm định. Bảng 3 trong phần dữ liệu mở rộng của [Mnih và cộng sự, 2015](https://storage.googleapis.com/deepmind-media/dqn/DQNNaturePaper.pdf#page=12) còn nêu kiểm định sau mỗi 250.000 khung huấn luyện trên 135.000 khung kiểm định, không cắt lượt ở năm phút. Mạch 6 không lặp các số liệu này, phù hợp với tổng kết định tính.
- **TB32:** L08-6-01 đến L08-6-04 có đủ sơ đồ neo, bảng phương pháp, kết quả có giả thiết, trả lời câu hỏi trung tâm và câu hỏi tự kiểm tra.

Trong phạm vi mạch 6, điểm trừ về **Mạch dẫn dắt** tập trung ở sơ đồ quá nhỏ của L08-6-01 và việc L08-6-06 chưa bổ sung lý do cho giới hạn đã nêu trước đó. Tôi không chuyển các thiếu sót của mạch 1–5 sang điểm của phần Tổng kết.

---

## Kiểm tra mật độ và khả năng trình chiếu

Tôi đếm sơ bộ từ `mach.md` theo đơn vị cách trắng, quy mỗi công thức nội dòng thành một đơn vị và chưa cộng các nhãn hình dài. Đây là phép kiểm tra thủ công, chưa phải kết quả của `deck_lint.py`.

- **L08-6-00:** đúng năm cụm từ khóa theo ngoại lệ trang tiêu đề mạch.
- **L08-6-01:** khoảng 82 đơn vị từ bảng, chưa kể nhãn hình dài. Có nguy cơ vượt trần 80. Ngoài ra, chữ trong hình quá nhỏ so với chữ bảng.
- **L08-6-02:** khoảng 83 đơn vị từ bảng, có năm công thức nội dòng trong phần chữ của bảng. Nguy cơ vượt cả trần chữ lẫn trần bốn ký hiệu nội dòng.
- **L08-6-03:** khoảng 79 đơn vị, gần sát trần 80.
- **L08-6-04:** khoảng 74 đơn vị, đúng bốn câu hỏi.
- **L08-6-05:** khoảng 36 đơn vị sau khi bỏ số bài trong bảng, còn khoảng trắng tốt.
- **L08-6-06:** khoảng 80 đơn vị theo cách đếm sơ bộ, cần tiết kiệm chữ trước khi bổ sung lời giải thích.

**Cách bù chữ nên ưu tiên:**

1. **L08-6-01:** gộp các ô bảo đảm giống nhau, bỏ nhãn “giới hạn mở” độc lập, không lặp đầy đủ các giới hạn trong cả hình lẫn bảng.
2. **L08-6-02:** thay bất đẳng thức \(2\gamma>1\) đang lặp lại điều kiện chiết khấu bằng trực giác “giá trị trạng thái kế gấp đôi”. Như vậy phần bảng còn bốn công thức nội dòng.
3. **L08-6-03:** rút gọn câu hỏi trước khi bổ sung điều kiện hoặc nguồn thực nghiệm.
4. **L08-6-06:** rút gọn thư mục bằng cách dùng thống nhất “Mnih và cộng sự” và “Sutton và Barto”, vẫn giữ tên công trình, năm và vị trí tham chiếu.

Không nên thu nhỏ chữ ở hai trang đầu. Mật độ hình hiện tại đã gây khó khăn khi đọc từ xa.

## Thứ tự ưu tiên cho vòng sửa tiếp theo

**Ưu tiên 1 — L08-6-01.** Hoàn thiện cột cập nhật, giới hạn đúng phạm vi của SGD, sửa hai khẳng định quá mạnh về tiền xử lý và đơn giản hóa đường nối. Đây là thay đổi đem lại lợi ích lớn nhất cho sinh viên tự ôn.

**Ưu tiên 2 — L08-6-02.** Làm rõ kỳ vọng với cùng cặp quan sát–hành động, nguồn gốc hệ số hai và trực giác đồng bộ đẩy mục tiêu ra xa không.

**Ưu tiên 3 — L08-6-04.** Chốt điều kiện của câu Adam và đối tượng so sánh của câu dùng hành động kế. Giữ câu về thay đổi động lực và câu vận dụng cắt thưởng.

**Ưu tiên 4 — L08-6-06.** Thêm lý do của chệch dương bằng một câu trực quan.

**Nên giữ:** cấu trúc bảy trang, năm cụm từ khóa L08-6-00, bậc thang L08-6-02, cách trả lời có điều kiện ở L08-6-03 và bảng phân công bài tập L08-6-05.

## Câu hỏi cho tác giả

Không có điểm trừ nào mà cách khắc phục bắt buộc phải vi phạm luật cố định của học phần.

Có một vấn đề kỹ thuật cần xác nhận riêng khi chạy kiểm tra mật độ. Với L08-6-01 và L08-6-02, `deck_lint.py` tính các nhãn hình nhiều dòng theo từng dòng hay theo toàn bộ nhãn có cùng ý nghĩa? Kết quả sẽ quyết định lượng chữ cần bù trong bảng. Tôi không trừ điểm vì phần vượt trần chưa được xác nhận bằng công cụ này.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9. L08-6-00 và L08-6-03 cho thấy mục đích và lý do, nhưng sinh viên vẫn cần kiến thức ở mạch trước để kể lại thao tác cập nhật và sự khác nhau giữa hai bộ tối ưu tại L08-6-01. |
| Trả lời câu hỏi trung tâm | 9 | Mốc 9. L08-6-03 trả lời định tính, có điều kiện dùng mẫu cũ, bằng chứng thực nghiệm và giới hạn hội tụ, khớp với câu hỏi L08-1-10. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9. L08-6-01 đã nối đúng động cơ của hai cải tiến và giới hạn chung, nhưng hình còn khó đọc từ xa và L08-6-06 chưa giải thích thêm cho giới hạn mở. |
| Bảng phương pháp và giới hạn | 8 | Mốc 8. L08-6-01 đủ bốn hàng và năm cột, nhưng quy tắc cập nhật chưa rõ, giới hạn của SGD và hệ quả tiền xử lý còn được diễn đạt quá rộng. |
| Liên kết ví dụ–toán | 8 | Mốc 8. L08-6-02 đã nối được các trường hợp riêng và điều kiện phân kỳ, nhưng nguồn gốc hệ số hai, đơn vị của chu kỳ và phạm vi kỳ vọng có điều kiện vẫn cần nhớ từ mạch trước. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9. L08-6-02 có giả thiết và lý do cho cả hai kết quả, nhưng trực giác về mục tiêu đẩy trọng số ra xa không và cơ chế chệch dương ở L08-6-06 chưa đủ rõ. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9. L08-6-04 có cả câu khái niệm và vận dụng, nhưng câu 1 thiếu điều kiện của phản ví dụ với Adam và câu 3 chưa xác định rõ kỳ vọng cần so sánh. |
