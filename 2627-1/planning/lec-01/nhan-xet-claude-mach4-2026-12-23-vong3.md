# Nhận xét của Claude CLI (thay Codex): mạch 4 "Chính sách, hàm giá trị và mô hình", Bài xx (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/zz-dong-bang-lecture-01-e.html` tại `d91b2a0` cộng thay đổi chưa commit; 13 trang (L01-4-00, L01-4-01, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-4-11, L01-4-12).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-23-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Chính sách, hàm giá trị và mô hình" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/zz-dong-bang-lecture-01-e.html#/4

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 13 trang của phần này, đúng thứ tự trình chiếu (L01-4-00, L01-4-01, L01-4-02, L01-4-03, L01-4-04, L01-4-05, L01-4-06, L01-4-07, L01-4-08, L01-4-09, L01-4-10, L01-4-11, L01-4-12), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
Tệp `cac-mach-khac.md` chứa chữ trên mặt trang của các mạch khác trong bài, đúng thứ tự. Sinh viên đã học các mạch trước trước khi đến phần này; dùng tệp này để biết những gì đã được dạy (ký hiệu, ví dụ, số liệu, thuật toán) và vai trò của phần này trong cả bài. Chỉ nhận xét và chấm điểm phần này.

**Luật cố định của học phần (không đề xuất trái các luật này; điểm trừ chỉ sửa được bằng cách trái luật thì không tính, ghi riêng thành câu hỏi cho tác giả)**

Học phần Học tăng cường (rl-plan) có các luật cố định sau (tác giả đã duyệt; `rl-plan/NGUYEN-TAC-HOC-PHAN.md`). Không đề xuất trái các luật này. Một điểm trừ chỉ sửa được bằng cách trái một luật dưới đây thì không tính vào điểm, chỉ ghi ở mục riêng "Câu hỏi cho tác giả".

Trần và mật độ
- Phần giảng tối đa 72 trang cho 120 phút; mạch "Phụ lục" (chứng minh dài) sau trang "Tài liệu tham khảo" không tính; tối đa 8 mạch kể cả mở đầu và "Tổng kết". Không đề xuất thêm trang khi deck đã ở trần; đề xuất thêm thì kèm trang được gộp hay bỏ.
- Số âm tiết mỗi trang (chữ ngoài KaTeX, mỗi công thức nội dòng tính 1, nhãn hình dài hơn 5 âm tiết tính đủ; tiêu đề, công thức hiển thị, ghi chú diễn giả không tính): trang nội dung nhắm 30, trần 40; trang có hình nhắm 20, trần 30; trang "Tính đúng: …", "Hội tụ: …", "Ý tưởng chứng minh: …" trần 50; trang "Mục tiêu", "Nội dung", "So sánh …", "Bảng tổng kết", "Tổng kết …", "Tài liệu tham khảo" và trang "Bài tập: …" không có lời giải trên mặt trang trần 60 (theo `deck_lint.py`); số trong ô bảng không tính. Chữ trong khối mã giả `<pre>` không tính, giới hạn theo dòng: mỗi thủ tục ≤ 20 dòng, một trang ≤ 2 cột, mỗi cột ≤ 14 dòng.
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

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý lần 3: Mạch 4, "Chính sách, hàm giá trị và mô hình" (L01-4-00 → L01-4-12)

## Kể lại như sinh viên

*Chỉ dựa vào 13 ảnh trang và những gì mạch 1–3 đã dạy.*

### 1. Ý đồ của phần này

Mạch 3 cho thấy lợi tức chỉ biết khi hết ván. Ở L01-4-01, trên cùng thế cờ $q$, quy tắc $\pi_w$ thắng chắc còn $\pi_u$ chỉ thắng ½. Vì vậy cần đặt tên cho quy tắc chọn nước (chính sách) và cho con số đánh giá quy tắc đó (giá trị, tức lợi tức trung bình).

Mạch đi theo thứ tự sau:
- Giá trị ghi theo thế cờ để tra lại (L01-4-04).
- Ở $p$, mỗi nước được tính bằng cách nhìn trước một nước rồi tra giá trị: (4.1).
- Lấy trung bình các nước được giá trị của thế cờ: (4.2).
- Chọn nước có số lớn nhất: nước tham lam (L01-4-09).
- Mọi phép tính trên cần một giả thiết về O, tức một mô hình. Giả thiết sai ($\hat\sigma$) thì chọn sai (L01-4-10). X không biết $\sigma$ nên không tính được (4.1) (L01-4-12). Đây là chỗ mở sang mạch 5.

Ý đồ kể lại được trọn từ mặt trang.

### 2. Các phương pháp

**a) Ghi giá trị theo thế cờ (Mệnh đề 01.14, L01-4-04)**
- *Ý tưởng:* X và O chỉ nhìn bàn cờ, nên đường đi tới bàn cờ không đổi được tương lai. Mỗi bàn chỉ cần một số.
- *Cách làm:* hình cho thấy hai lịch sử ("O 2 trước O 7", "O 7 trước O 2") cùng tới $p$, rồi cùng đi X 4, O 1 tới $q$. Mũi tên "chỉ dựa vào bàn" dẫn tới một ô "bảng giá trị q: 1".
- *Vì sao giải được vấn đề:* tính một lần, gặp lại thì tra, không phải đi lại cây.
- *Khác trước ở đâu:* mạch 2 phân biệt các lịch sử; ở đây những lịch sử tới cùng một bàn được gộp lại.
- Rút ra được từ trang chiếu. Chỉ có một chỗ nhỏ: số "1" trong ô là giá trị theo $\pi_w$, nhưng hình không ghi tên chính sách.

**b) Phân tích một bước (4.1) (L01-4-05, L01-4-06)**
- *Ý tưởng:* giá trị của một nước bằng thưởng ngay cộng trung bình giá trị các thế cờ sau nước đáp của O.
- *Cách làm:*
  - X thử nước $a$. Chưa thắng thì thưởng 0.
  - O đáp, mỗi ô trống có xác suất ⅓.
  - Tra giá trị thế cờ sau nước O; ván đã hết thì lấy 0.
  - Cộng thưởng với trung bình các giá trị tra được.
- *Vì sao giải được vấn đề:* cây dừng sau nước O. Ở lá $q$ có nhãn "đã tính: 1", nét đứt nối sang ô cờ nhỏ $q$ và tam giác "không đi tiếp" ngay dưới ô cờ đó. Lá này đọc rõ hơn bản trước.
- *Khác trước ở đâu:* cây ở L01-1-07 đi tới hết ván; ở đây số ở lá là giá trị tra được.
- **Không rút ra được từ trang chiếu (L01-4-05):** cột số xanh bên phải các lá không có tiêu đề. Phải sang L01-4-06, đối chiếu màu xanh với nhãn "(2) giá trị sau nước O", mới biết đó là gì.

**c) Giá trị thế cờ (4.2) và cách tính ngược (L01-4-07)**
- *Ý tưởng:* giá trị thế cờ là trung bình của (4.1) theo xác suất chính sách chọn từng nước.
- *Lý do cần:* "Nước đi tới $p$ cần $v_\pi(p)$ trong (4.1)", tức thế cờ trước $p$ phải tra được giá trị của $p$.
- *Cách làm:* bốn số đã gắn nhãn X 1…X 9, nhân ¼ ("$\pi_w$ chọn đều"), rồi cộng được ⅔. Dải ba hộp "hết ván 0 → tra → q 1 → tra → p ⅔" cho thấy thứ tự tính.
- **Không rút ra được từ trang chiếu (L01-4-07):**
  - Dải hộp đi từ "hết ván: 0" sang "q: 1" mà không có thưởng 1 của X 6. Sinh viên không thấy 0 thành 1 bằng cách nào.
  - Dải hộp gợi ý $p$ chỉ tra $q$, trong khi $p$ tra 12 thế cờ sau nước O.

**d) Nước tham lam (L01-4-09)**
- *Vấn đề:* "X cần quy tắc chọn từ bốn số (4.1)."
- *Ý tưởng:* chọn nước có (4.1) lớn nhất; bằng nhau thì chọn ô nhỏ nhất.
- *Cách làm:* hình quạt bốn nhánh, nhãn "chọn đều: ¼", "trung bình (4.2): 2/3", X 9 tô cam "lớn nhất: tham lam", kèm dòng $\max(\dots)=1>\tfrac23$.
- *Khác trước ở đâu:* $\pi_w$ chỉ xét nước thắng ngay; nước tham lam nhìn thêm một nước và dùng giá trị.
- **Không rút ra được từ trang chiếu (L01-4-09):**
  - Dòng $1>\tfrac23$ so sánh hai thứ gì: "đánh ô 9 rồi theo $\pi_w$" với "theo $\pi_w$ ngay từ $p$". Trang không nói bằng lời.
  - Vì sao nước tham lam *luôn* không kém chính sách cũ: lớn nhất không nhỏ hơn trung bình có trọng số. L01-7-02 ghi "Bảo đảm: tốt nhất một bước", nhưng mạch này chưa phát biểu điều đó.

**e) Có mô hình và phi mô hình (L01-4-10 → L01-4-12)**
- *Có mô hình:* luật cộng một giả thiết về O cho thưởng và thế cờ sau, từ đó tính (4.1).
  - Với $\hat\sigma$, cả bốn nước đều thành 1. Phá hòa chọn ô 1, nhưng thật ra ô 1 chỉ thắng ⅔.
  - Chú giải ba kiểu đường ở L01-4-10 giúp đọc hình không cần người giảng.
- *Phi mô hình:* học giá trị từ các ván đã chơi (mạch 5).
- **Không rút ra được từ trang chiếu (L01-4-11):**
  - Mô hình cho *một* thế cờ sau hay *phân phối* (ba nhánh ⅓)? Hình chỉ ghi "thưởng, thế cờ sau".
  - Không chỗ nào đặt chính sách, giá trị và mô hình cạnh nhau, dù mục tiêu ở L01-1-03 là phân biệt ba khái niệm này.
- **Mâu thuẫn giữa L01-4-11 và L01-4-12:** L01-4-11 viết "Luật cộng O chọn đều: mô hình đúng", còn L01-4-12 viết "O chọn đều là đoán". Sinh viên sẽ hỏi: đã đúng thì sao (B) sai?
  - Thêm vào đó, cụm "luật cộng" dễ đọc thành *quy tắc cộng xác suất*.

### 3. Các công thức chính

| Công thức | Mỗi thành phần đo gì, làm gì (từ mặt trang) | Chỗ không rút ra được |
|---|---|---|
| $\pi(a\mid h)\ge0,\ \sum_a\pi(a\mid h)=1$ (L01-4-02) | Xác suất chọn $a$ khi đã thấy lịch sử $h$; tổng bằng 1. Thay số: $\pi_w(6\mid h)=1$, $\pi_u(6\mid h)=\tfrac12$. | Không có. |
| $v_\pi(h)=\mathbb E_\pi[G_t\mid H_t=h]$ (L01-4-03) | (1) lợi tức; (2) điều đã xảy ra; $\mathbb E_\pi$ lấy trung bình theo nước X và nước O. Thay số: ½·1 (X 6) + ½·0 (X 9). | Không có. |
| $v_\pi(s)$ (L01-4-04) | Một số chung cho mọi lịch sử tới $s$. Hình hai lịch sử hội về $q$. | Không ghi $\pi_w$ cạnh "q: 1" (nhỏ). |
| (4.1) (L01-4-06) | Vế trái: lợi tức trung bình khi ở $s$ đánh $a$ rồi theo $\pi$. (1) thưởng, màu cam; (2) giá trị sau nước O, bằng 0 khi hết, màu xanh; $\mathbb E$ lấy trung bình theo nước đáp của O. Thay số với $s=p,\pi=\pi_w,a=9$: $0+\tfrac13(1+1+1)$, ngoặc dưới ghi O 1, O 4, O 6. | ⅓ chưa có nhãn "O chọn đều" (nhỏ). |
| (4.2) (L01-4-07) | (1) xác suất chọn, ở $p$ là ¼; (2) vế phải (4.1). Thay số $\tfrac14(\tfrac23+\tfrac13+\tfrac23+1)$, bốn số có nhãn nước. | Dải hộp thiếu thưởng 1 (mục 2c). |
| $G_t=R_{t+1}+G_{t+1}$ và sơ đồ chứng minh (L01-4-08) | Đệ quy tách thưởng kế → Mệnh đề 01.14, kỳ vọng theo O → (4.1) → xác suất chọn, trung bình theo X → (4.2). | Bước "kỳ vọng theo O" gộp hai việc: kỳ vọng toàn phần (L01-1-02) và tra $v_\pi(s')$. Sơ đồ chỉ nêu tên bước, không có dấu bằng. |
| $a^*\in\arg\max_a\mathbb E[R_{t+1}+v(S_{t+1})\mid\cdot]$ (L01-4-09) | Lấy nước có giá trị một bước lớn nhất; $v$ có thể chỉ là ước lượng. | Thiếu "không kém $\pi$" ở dạng chung (mục 2d). Các tổng (4.1) trong hình tô xanh, mà màu xanh đang dành cho $v(S_{t+1})$. |

---

## Đối chiếu với nhận xét trước

| # | Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|---|
| 1 | L01-4-09: nêu vấn đề, lý do chung, hình trước định nghĩa, đổi màu | **Làm một phần** | Đã làm: có câu vấn đề "X cần quy tắc chọn từ bốn số (4.1)"; hình đứng trước định nghĩa nên trang đã đi đúng trình tự; dòng lặp "trung bình ⅔" đã bỏ. Chưa làm: Nhận xét dạng chung, đổi màu xanh, vạch mức trung bình, đưa "Phá hòa" vào hình. |
| 2 | L01-4-05: tiêu đề cột xanh, nối tam giác vào lá $q$ | **Làm một phần** | Nét đứt "1 ‥" nối lá sang ô cờ nhỏ $q$; tam giác "không đi tiếp" giờ đứng ngay dưới ô cờ. Cột xanh vẫn chưa có tiêu đề. |
| 3 | L01-4-04: hình hai lịch sử cùng tới $q$ | **Đã làm, tốt** | Hình hai dãy "O 2 trước O 7 / O 7 trước O 2" → $p$ → X 4, O 1 → $q$ → "chỉ dựa vào bàn" → bảng giá trị. Dòng lặp số đã bỏ. Trang này giờ là trực giác của mệnh đề. |
| 4 | L01-4-07: nhãn bốn số, hình tính ngược, lý do cần (4.2) | **Đã làm phần lớn** | Có ngoặc dưới X 1…X 9, dải ba hộp và câu "Nước đi tới $p$ cần $v_\pi(p)$". Còn hai việc: dải hộp thiếu thưởng 1 ở bước hết ván → $q$; dải hộp nằm sát chân trang, đè lên nút điều hướng. |
| 5 | L01-4-06: nhãn cho ⅓ | **Chưa làm** | Chỉ có nhãn O 1, O 4, O 6 dưới $(1+1+1)$. |
| 6 | L01-4-08: chuỗi đẳng thức hiện dần | **Làm một phần** | Thay bằng sơ đồ bốn hộp nêu tên bước, hiện dần. Đọc được thứ tự, nhưng chưa thấy dấu bằng nào đến từ đâu. |
| 7 | L01-4-11: mô hình cho xác suất, đặt ba khái niệm cạnh nhau | **Chưa làm** | Trang giữ nguyên. |
| 8 | L01-4-10: tiêu đề nối với (4.1) | **Đã làm** | "Ví dụ: (4.1) ở $p$ với giả thiết sai về O." Chỗ chuyển từ L01-4-09 sang L01-4-10 đã có lý do. |
| 9 | L01-4-01: kiểm âm tiết | **Không thấy thay đổi** | Tôi đếm khoảng 33 âm tiết, có thể vượt trần 30 của trang có hình. |
| 10 | Nhỏ: số 01.15, nhãn *model-free* | **Chưa làm** | Không đổi. |

Kết quả: 3 đề xuất làm đủ, 4 làm một phần hoặc phần lớn, 3 chưa làm hoặc không đổi. Bản này giải xong hai trang toàn chữ của lần trước (L01-4-04, L01-4-07) và sắp lại L01-4-09 cho đúng trình tự. Chỗ còn hở dồn vào ba việc:
- bảo đảm chung của nước tham lam (L01-4-09);
- trang mô hình (L01-4-11) và mâu thuẫn với L01-4-12;
- hai nhãn nhỏ trên dải hộp ở L01-4-07 và cột xanh ở L01-4-05.

---

## Phân tích từ góc nhìn sinh viên

**Điểm mạnh**
- Mỗi trang giờ đều có hình hoặc dòng thay số. Từ L01-4-03 tới L01-4-09, sinh viên luôn thấy số trước, công thức sau.
- L01-4-04 biến một mệnh đề trừu tượng thành hình hai đường hội về một ô bảng. Hình này cũng chuẩn bị trước cho "bảng $V$" ở L01-5-01.
- Dải hộp ở L01-4-07 nối được ba trang trước: $q$ ở L01-4-03, $p$ ở L01-4-05, và (4.2).
- L01-4-09 và L01-4-10 thành một cặp: dưới mô hình đúng nước tham lam chọn ô 9, thắng 1; dưới mô hình sai nó chọn ô 1, chỉ thắng ⅔. Cặp này dẫn thẳng tới L01-4-12 và mạch 5.

**Chỗ sinh viên còn vấp** (theo mức ảnh hưởng)
1. **L01-4-09:** sinh viên thấy $1>\tfrac23$ nhưng không biết đó là quy luật chung hay chỉ đúng ở $p$. Đây là mắt xích nối mạch này với "Bảo đảm: tốt nhất một bước" ở L01-7-02. Màu xanh trên các tổng (4.1) cũng mâu thuẫn với quy ước màu của L01-4-06.
2. **L01-4-11 → L01-4-12:**
   - "mô hình đúng" rồi ngay sau là "là đoán": hai trang nói ngược nhau.
   - Hình mô hình không cho thấy mô hình trả về *xác suất* các thế cờ sau. Đây đúng là chỗ mạch 5 thay bằng "thế cờ thật sự tới tiếp" (L01-5-02).
   - Chưa có hình đặt ba khái niệm cạnh nhau.
3. **L01-4-07:**
   - "hết ván 0 → q 1" không có thưởng 1, nên sinh viên dễ nghĩ giá trị tự tăng khi tra.
   - Dải hộp chạm nút điều hướng ở chân trang.
4. **L01-4-05:** cột xanh không có tiêu đề.
5. **L01-4-08:** hộp "Mệnh đề 01.14, kỳ vọng theo O" gộp hai bước. Sinh viên không thấy kỳ vọng toàn phần (L01-1-02) được dùng ở đâu. Dòng "Nước 9: …" lặp dòng thay số ở L01-4-06 mà không minh họa bước nào của chứng minh.
6. **Nhỏ:**
   - L01-4-04: "q: 1" không ghi $\pi_w$.
   - L01-4-06: ⅓ chưa có nhãn.
   - L01-4-03: "Trực quan" đứng sau định nghĩa và ví dụ.

---

## Kiểm trình tự (NT-RL-14)

Bài 01 là bài khái niệm, và thuật toán chính (TD) nằm ở mạch 5, mạch này có đủ listing, chạy tay, cài đặt, hội tụ, "Câu hỏi:" và "Bài tập:". Vì vậy mạch 4 được kiểm theo trình tự vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra.

| Khái niệm | Vấn đề | Trực giác | Ví dụ | Phát biểu | Vận dụng | Kiểm tra |
|---|---|---|---|---|---|---|
| Chính sách | 4-01 | 4-01 | 4-01 | 4-02 | 4-02 | — |
| Hàm giá trị | 4-01 (cột "X thắng") | 4-03, **đặt sau phát biểu** | 4-03 | 4-03 | 4-03 | — |
| Mệnh đề 01.14 | tiêu đề "để tra lại" | hình 4-04 | hình 4-04 | 4-04 | 4-05 (lá $q$) | — |
| (4.1) | tiêu đề 4-05 | 4-06 | 4-05 | 4-06 | 4-06 | 4-12 |
| (4.2) | 4-07 ("cần $v_\pi(p)$") | dải hộp 4-07 | 4-07 | 4-07 | 4-09 (mốc ⅔) | — |
| Nước tham lam | 4-09 | hình 4-09 | 4-09 | 4-09 | 4-10 | **chỉ gián tiếp** |
| Mô hình | 4-10 | 4-10 | 4-10 | 4-11 | 4-11 | 4-12 |

**Điểm trừ cho "Mạch dẫn dắt":**
- **L01-4-11 → L01-4-12:** hai trang nói ngược nhau về "O chọn đều". Đây là chỗ chuyển gây vấp rõ nhất còn lại.
- **L01-4-12:** câu kiểm tra chỉ hỏi về (4.1), không chạm tới nước tham lam, là khái niệm mà mạch 5 và 6 dùng nhiều nhất.
- **L01-4-03:** trực giác đứng sau phát biểu (nhẹ).

**Đã khắc phục so với lần trước:**
- L01-4-09 có bước vấn đề, và hình đứng trước định nghĩa.
- L01-4-07 nêu lý do cần (4.2).
- L01-4-04 có ví dụ bằng hình.
- Tiêu đề L01-4-10 nối với L01-4-09.

---

## Đề xuất

Các đề xuất xếp theo ưu tiên, không thêm trang; mạch vẫn 13 trang.

1. **L01-4-09: phát biểu bảo đảm chung mà không vượt trần.** Phục vụ các tiêu chí Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh và Từ lý thuyết đến thuật toán.
   - Thay công thức hiển thị $\max(\dots)=1>\tfrac23$ bằng dạng chung, có ngoặc dưới:
     $\underbrace{\max_a\,(4.1)_a}_{\text{đánh }a^*\text{ rồi theo }\pi}\ \ge\ \underbrace{\textstyle\sum_a\pi(a\mid s)\,(4.1)_a}_{(4.2):\ \text{theo }\pi\text{ ngay}}$.
     Trang vẫn có 2 công thức hiển thị.
   - Đưa phần số vào hình, cạnh X 9: nhãn "lớn nhất: 1 > 2/3" (≤ 5 âm tiết). Kẻ một vạch đứt dọc cột số tại mức ⅔, nhãn "trung bình", để thấy chỉ X 9 nằm trên vạch.
   - Chuyển "Phá hòa: chọn ô số nhỏ nhất" thành nhãn trong hình "bằng nhau: ô nhỏ nhất", đặt cạnh X 1/X 6. Trang còn khoảng 24 âm tiết, dưới trần 30.
   - Đổi màu bốn số ⅔, ⅓, ⅔, 1 trong hình từ xanh sang đen, giống cột "X thắng" ở L01-4-05. Như vậy màu xanh chỉ còn dành cho $v(S_{t+1})$.

2. **L01-4-11 và L01-4-12: gỡ mâu thuẫn, cho thấy mô hình trả về xác suất, đặt ba khái niệm cạnh nhau.**
   - Sửa hai dòng ví dụ thành "Luật và $\sigma$: mô hình đúng · luật và $\hat\sigma$: mô hình sai". Bỏ chữ "cộng" để khỏi đọc thành quy tắc cộng xác suất. Dùng $\sigma$ (O thật, X không biết) thay "O chọn đều".
   - Sửa lời giải ở L01-4-12 thành: "(C): luật thiếu $\sigma$; O chọn đều đúng ở ví dụ nhưng X chỉ đoán được, có thể sai như $\hat\sigma$." Trang chỉ có chữ, còn dưới trần 40.
   - Trong hình ở L01-4-11:
     - Thay nhãn ra "thưởng, thế cờ sau" bằng một quạt nhỏ ba thế cờ, mỗi nhánh "⅓", kèm "thưởng 0", giống quạt ở L01-4-05.
     - Thêm hộp "giá trị: tra $v$" đổ vào hộp "(4.1)".
     - Từ "(4.1)" thêm mũi tên "lớn nhất" sang hộp "chính sách: nước tham lam".

     Mỗi nhãn ≤ 5 âm tiết. Hàng trên khi đó chứa đủ mô hình → giá trị → chính sách, phục vụ trực tiếp mục tiêu "Phân biệt chính sách, hàm giá trị và mô hình".

3. **L01-4-12: đổi câu hỏi để kiểm cả nước tham lam.** Đổi thành "Câu hỏi: chưa biết $\sigma$, X chọn được nước tham lam ở $p$ không?" Giữ ba phương án. Lời giải thêm vế "nước tham lam cần (4.1)". Số âm tiết gần như không đổi.

4. **L01-4-07: sửa dải hộp tính ngược.**
   - Nhãn mũi tên thứ nhất đổi từ "tra" thành "thưởng 1 + 0".
   - Nhãn mũi tên thứ hai đổi thành "tra 12 thế cờ", để không gợi ý $p$ chỉ tra $q$.
   - Dời dải hộp lên cho khỏi chạm nút điều hướng. Có thể rút khoảng trống giữa hai công thức hiển thị, không thu nhỏ chữ.

5. **L01-4-05: đặt tiêu đề cột xanh** là "giá trị sau O" (4 âm tiết), khớp nhãn (2) ở L01-4-06.

6. **L01-4-08: thêm một công thức hiển thị cho bước giữa.** Trang đang có 1 công thức hiển thị:
   - Viết $\mathbb E_\pi[G_t\mid s,a]=\mathbb E\big[R_{t+1}+\underbrace{\mathbb E_\pi[G_{t+1}\mid S_{t+1}]}_{v_\pi(S_{t+1}),\ \text{MĐ 01.14}}\mid s,a\big]$, ngoặc trên toàn vế phải ghi "kỳ vọng toàn phần".
   - Bỏ dòng "Biết $s'$: …" vì nó đã thành nhãn ngoặc dưới.
   - Đổi dòng "Nước 9: …" thành một ván cụ thể theo đúng bước tách: "Nước 9, O 4, X 6: $G_t=0+1$".

7. **L01-4-06:** đặt ngoặc dưới ⅓ với nhãn "O chọn đều". Nhãn nằm trong công thức hiển thị nên không tính âm tiết.

8. **Nhỏ:**
   - L01-4-04: đổi "q: 1" thành "$v_{\pi_w}(q)=1$".
   - L01-4-03: đưa dòng "Trực quan." lên ngay sau định nghĩa, trước dòng thay số.
   - L01-4-01: chạy `deck_lint.py`. Nếu vượt trần 30, rút tiêu đề bảng thành "ô 6 / ô 9" và bỏ "Quy tắc".
   - Mặt trang đi từ 01.14 sang 01.16. Nếu 01.15 chỉ có trong ghi chú bài giảng thì giữ nguyên; nếu không, đánh số lại.

---

## Câu hỏi cho tác giả

1. **Mạch 4 là mạch khái niệm hay mạch thuật toán?** L01-7-02 xếp "phân tích một bước" thành một hàng phương pháp, có quy tắc cập nhật, bảo đảm và giới hạn. Nếu là mạch thuật toán thì mạch cần listing rút gọn và trang "Bài tập: …". Deck có khoảng 72 trang, tức đã ở trần, nên muốn thêm phải gộp hoặc bỏ trang khác. Tôi chấm theo cách hiểu đây là mạch khái niệm và không trừ điểm cho phần này.
2. **"Có mô hình / phi mô hình" ở L01-4-11 tính là một hay hai phần tử mới?** Nếu tính là hai, có thể chỉ giữ hàng "ván đã chơi → học giá trị từ ván" và đặt tên *model-free* ở L01-5-02.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8: L01-4-01 nêu vấn đề và L01-4-12 đóng mạch, đủ để kể lại mục đích; chưa lên 9 vì phần Kể lại còn chỗ không rút ra được (L01-4-09, L01-4-11). |
| Hiểu trực quan thuật toán | 8,5 | 8: mọi bước của phân tích một bước và nước tham lam kể được bằng lời, nhưng lý do nước tham lam không kém chính sách cũ chỉ có ở dạng số (L01-4-09), và dải hộp ở L01-4-07 thiếu thưởng 1. |
| Mạch dẫn dắt | 8,5 | 8: L01-4-09 và L01-4-07 đã đi đúng vấn đề → trực giác → phát biểu; còn mâu thuẫn "mô hình đúng / là đoán" giữa L01-4-11 và L01-4-12, và câu kiểm tra không chạm nước tham lam. |
| Trực quan hóa | 8,5 | 8: L01-4-04, L01-4-07 và L01-4-08 đã có hình mang ý chính; còn L01-4-11 chưa vẽ phân phối của mô hình và chưa đặt ba khái niệm cạnh nhau, và màu xanh ở L01-4-09 trái quy ước. |
| Liên kết ví dụ–toán | 8,5 | 8: mọi công thức có dòng thay số và nhãn nước; còn cột xanh ở L01-4-05 và ⅓ ở L01-4-06 chưa có nhãn, và các số ở L01-4-09 tô sai màu. |
| Cân bằng trực giác–chứng minh | 8,5 | 8: Mệnh đề 01.14 có hình trực giác, (4.1) và (4.2) có sơ đồ ý tưởng chứng minh; còn tính chất "không kém $\pi$" của nước tham lam thiếu cả phát biểu lẫn lý do, và sơ đồ ở L01-4-08 chưa có dấu bằng. |
| Từ lý thuyết đến thuật toán | 8,5 | 8: nước tham lam được dựng rõ từ bốn số (4.1) và mốc (4.2); còn "lớn nhất không dưới trung bình", mà L01-7-02 dùng làm "Bảo đảm", chưa được phát biểu ở L01-4-09. |
