# Storyboard Bài 01: Giới thiệu Học tăng cường (dựng lại theo GC-RL-22, GC-RL-23, NT-RL-19; G4, 2026-12-26)

Tệp này thay toàn bộ storyboard ngày 2026-12-23 (deck 72 trang có mạch sai phân thời gian và mạch ε-tham lam); bản cũ còn trong lịch sử git. Deck dựng lại toàn bộ, bỏ mọi `data-slide-id` cũ (NT-RL-15(g)); tên tệp giữ.

- **Deck:** `2627-1/lecture-01-gioi-thieu-hoc-tang-cuong.html` (viết lại), `<html lang="vi" data-lecture="01">`, tiêu đề "Giới thiệu Học tăng cường".
- **Nguồn nội dung (P1):** ghi chú `materials/lec-01/lecture-note.md` (commit 8762df5) là nguồn nội dung duy nhất; số hiệu khối, ký hiệu và tên thế cờ theo đúng ghi chú. Dàn ý `planning/lec-01/outline.md` (b6406a8, các dòng lỗi thời đã sửa trong lượt này, mục 7 dưới đây). Quyết định của điều phối viên `scratchpad/lec01/quyet-dinh-g1.md`. Số liệu `scratchpad/lec01/so-lieu.md`. Hình `img/lec-01/` theo `scratchpad/lec01/g2/hinh.md`. Deck cũ dùng để quyết định giữ, sửa, bỏ; mã trang cũ ghi "cũ `L01-k-mm`".
- **Quy tắc:** NT1–NT34, P1–P11, NT-RL-7 … NT-RL-19 (đặc biệt NT-RL-8 sửa 2026-12-26: bìa không luận điểm; NT-RL-18: cụm khóa là kiến thức thu được sau mạch, dạng `strand-keys-list`; NT-RL-19: khái niệm tầng đầy đủ 3–4 trang), GC-RL-22, GC-RL-23, TB1–TB33, VP1–VP25, VP-RL-11, `CLAUDE.md` mục "Deck structure and content", luật cố định `tools/courses/rl-plan/luat-co-dinh.md`. Mặt trang và ghi chú diễn giả viết theo `no-ai-slop` chế độ Edit.
- **Bài không có thuật toán** (GC-RL-22): không có sai phân thời gian, không có nước ε-tham lam, không có định lý hội tụ, không có chiết khấu. Tám khái niệm (tác tử, môi trường, tín hiệu học, phần thưởng, lợi tức, chính sách, hàm giá trị, mô hình) ở tầng đầy đủ (ngoại lệ của Bài 01 trong GC-RL-23). `order_check.py` miễn cho Bài 01 (quyết định G1); `data-buoc` vẫn lấy trong danh sách hợp lệ: trang mở cụm `bai-toan`, trang định nghĩa và tính chất `tinh-chat`, trang ví dụ và phi ví dụ `vi-du`, trang liên hệ thực tế và mạch 5 `ung-dung`, `cau-hoi`, `bai-tap`, `tong-ket`, `tai-lieu`.
- **Ghi chú diễn giả** chỉ giảng lại ý đã có trên mặt trang (TB9), cộng điều kiện kỹ thuật bị lược, số hiệu và nguồn. Người chấm không đọc ghi chú diễn giả, nên không ý chính nào chỉ nằm ở đó. Mục "Ghi chú diễn giả" dưới đây ghi ý chính (40–150 âm tiết khi viết thành lời); người viết deck viết thành câu.
- **Số đếm mật độ** là số đo bằng `scratchpad/lec01/g4/dem_mat_do.py` (bản chuyển từ công cụ của Bài 03, dùng thẳng `syll`, `n_inl`, `words`, `svg_labels`, `CAP60_TITLE` của `deck_lint.py`): âm tiết ngoài KaTeX, cộng 1 cho mỗi `$…$` nội dòng, chữ trong ô bảng trừ số, nhãn hình dài hơn 5 âm tiết; tiêu đề, công thức hiển thị, ghi chú diễn giả không tính. Trần theo lint: 40; trang có hình 30; 60 khi tiêu đề khớp `CAP60_TITLE` ("Mục tiêu học tập", "Nội dung", "So sánh …", "Tổng kết …", "Tài liệu tham khảo") hoặc trang "Bài tập: …" không có lời giải. Người viết deck đo lại bằng `deck_lint.py --course rl-plan`.
- **Quy ước viết mục "Mặt trang":** mỗi dòng `"…"` là một `<p>` hay `<li>`; `câu nối:` là câu nối ≤ 12 chữ nêu điều thừa hưởng và nhu cầu mới (tính vào mật độ), đặt ở trang mở cụm, trang đổi đối tượng và trang mở mạch; ở trang định nghĩa, ví dụ và phi ví dụ, tính chất, tiêu đề lặp tên khái niệm vừa mở và dòng đầu dùng ví dụ của trang trước, nên chỗ nối nằm ở đó (như storyboard Bài 03: câu nối chỉ đặt khi tiêu đề chưa nêu chỗ chuyển; mục 8, điểm chưa chắc 2); `hộp:` là khung câu hỏi; `hiển thị:` là công thức hiển thị; `chú giải:` là dòng `.formula-legend`; `bảng:` kèm các hàng; `hình:` nêu tệp SVG trong `img/lec-01/` và bề rộng; "(hiện dần)" là fragment. Hình có lớp dùng `figure.trace-stack`: `img` nền `<tên>-base.svg`, rồi lớp `<tên>-lk.svg`. Với sơ đồ neo, mỗi lớp là một vùng tô riêng đặt lên nền, không cộng dồn (`hinh.md`).
- **Màu đại lượng** (NT32; một đại lượng một màu trong cả deck, luôn kèm chữ hay ký hiệu, không chỉ dựa vào màu): `\tA` phần thưởng $R$; `\tB` lợi tức $G$; `\tC` chính sách $\pi$; `\tD` giá trị $v_\pi$. Mô hình $\hat p$, $\sigma$, $\hat\sigma$ không có màu riêng.
- **Số bài tập:** ghi chú 01.1–01.13; `exercises.md` đánh số theo thứ tự xuất hiện (điều phối viên 2026-12-26): 01.14 Chơi luôn tham lam (Sutton và Barto 1.3, mạch 4), 01.15 Tự chơi (1.1, mạch 4), 01.16 Đối xứng (1.2, mạch 4), 01.17 Các cải tiến khác (1.5, mạch 6).

## 1. Phần đầu: câu hỏi, mục tiêu, khung, trình tự, khái niệm

### 1.1 Câu hỏi trung tâm

**Câu hỏi trung tâm (trang `L01-1-07`, đúng câu của ghi chú):** Bài toán của Học tăng cường được mô tả bằng những thành phần nào?

**Bìa (NT-RL-8 sửa 2026-12-26):** không có dòng luận điểm. Bìa gồm "Học tăng cường và lập kế hoạch · Bài 01", "Giới thiệu Học tăng cường", "Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội", "Năm học 2026–2027, học kỳ 1". Ý trung tâm nằm ở trang "Vấn đề trung tâm" và ở ghi chú diễn giả của bìa.

**Câu chuyện của bài (5 câu).** Ở thế cờ Tic-tac-toe $p$, X có bốn nước, và thắng thua chỉ biết khi ván kết thúc. X là tác tử; bàn cờ, luật và O là môi trường; ván X 4, O 1, X 6 là một dãy quan sát, hành động, phần thưởng. Phần thưởng một bước không phân biệt nước thua với nước thắng, còn lợi tức thì phân biệt được. Chính sách chọn nước ở mọi thế cờ, giá trị là kỳ vọng của lợi tức dưới chính sách, và muốn tính trước giá trị thì cần mô hình của O. Các phép tính ấy đánh giá chính sách dưới một phần thưởng đã chọn; giả thuyết phần thưởng hỏi có chọn được phần thưởng để thứ tự các chính sách khớp với mục tiêu hay không: được với nhiều ứng dụng, gặp khó với vài loại mục tiêu, và mỗi hệ quả của nó mở một phần của học phần.

### 1.2 Mục tiêu học tập (NT-RL-13, hai trang)

Mở bằng "Sau bài này, sinh viên có thể:" (7 âm tiết). Chín dòng, giữ đủ nghĩa chín mục tiêu của ghi chú (NT11): mỗi mục tiêu của ghi chú một dòng, định tính, ≤ 12 âm tiết. Trang 1 gồm M1–M5 (mạch 2–4), trang 2 gồm M6–M9 (mạch 4–6).

| # | Dòng trên trang | Âm tiết | Mục tiêu ghi chú | Mạch |
|---|---|---:|---|---|
| M1 | Phân ranh giới tác tử và môi trường. | 9 | 1 | 2 |
| M2 | Phân biệt phần thưởng với nhãn. | 7 | 2 | 2, 3 |
| M3 | Tính lợi tức ngược trên một lượt. | 8 | 3 | 3 |
| M4 | Kiểm chính sách, viết dạng phân phối khi tất định. | 11 | 4 | 4 |
| M5 | Tính giá trị trạng thái bằng liệt kê diễn biến. | 11 | 5 | 4 |
| M6 | Giải thích vì sao mô hình sai có thể gây chọn sai. | 12 | 6 | 4 |
| M7 | Mô tả một ứng dụng bằng bốn thành phần. | 9 | 7 | 5 |
| M8 | Phát biểu giả thuyết phần thưởng, phân biệt hai dạng thất bại. | 12 | 8 | 6 |
| M9 | Nối từng hệ quả với một bài toán của học phần. | 11 | 9 | 6 |

Mỗi dòng giữ động từ có thể quan sát được của mục tiêu ghi chú (phân ranh giới, tính, kiểm, giải thích, phát biểu; cổng NT và nhận xét Codex vòng 1); phần còn lại của mục tiêu ghi chú (phân biệt mô hình với giá trị và chính sách, viết chính sách tất định dưới dạng phân phối) nằm ở ghi chú diễn giả của hai trang mục tiêu. Trang 1 có 5 dòng: luật cố định cho trang mục tiêu 3–5 dòng, không chịu trần 4 mục. Lệch dàn ý (tám dòng): ghi chú có chín mục tiêu, nên deck có chín dòng.

### 1.3 Mục tiêu → trang → bài tập (NT34)

| Mục tiêu | Trang chính | Câu hỏi hay bài tập trên deck | Bài tập (ghi chú; `exercises.md`) |
|---|---|---|---|
| M1 | `L01-2-01` … `L01-2-07`, `L01-2-11` | `L01-2-12`; `L01-6-12`, `L01-6-13` câu (a) | 01.1, 01.10; 01.15 |
| M2 | `L01-2-08` … `L01-2-10`, `L01-3-01` … `L01-3-03` | `L01-2-13` | 01.2 |
| M3 | `L01-3-04` … `L01-3-09` | `L01-3-06` (câu hỏi), `L01-3-10` | 01.3, 01.4, 01.11 |
| M4 | `L01-4-01` … `L01-4-04` | `L01-4-04` (viết $\pi_d$ dạng phân phối), `L01-4-15`; `L01-6-13` câu (b) | 01.5 (viết chính sách tất định dạng phân phối); 01.14 |
| M5 | `L01-4-05` … `L01-4-08` | `L01-4-14`, `L01-6-13` câu (c), `L01-7-03` câu 2 | 01.6; 01.16 |
| M6 | `L01-4-09` … `L01-4-13` | `L01-4-14`; `L01-7-03` câu 1 | 01.7, 01.8, 01.13 |
| M7 | `L01-5-01`, `L01-5-02`; các bảng liên hệ `L01-2-11`, `L01-3-09`, `L01-4-13` | `L01-5-02` (câu hỏi), `L01-5-03` | 01.12, 01.13 |
| M8 | `L01-6-01` … `L01-6-06` | `L01-6-04` (kết luận), `L01-6-10` câu (a), (b), `L01-7-03` câu 3 | 01.9 |
| M9 | `L01-6-07` … `L01-6-09` | `L01-6-10` câu (c), `L01-6-11` | 01.17 |

Trang không phục vụ mục tiêu nào: không có (trang khung của mạch 1 và mạch 7 phục vụ khung NT11, NT15).

### 1.4 Khung lý thuyết chung

- **Bài toán trung tâm:** câu hỏi mục 1.1.
- **Đối tượng và ký hiệu** (Bảng ký hiệu của ghi chú): bước $t=0,1,2,\dots$; thời điểm kết thúc $T\le L$; trạng thái $S_t\in\mathcal S$, quan sát $O_t$, lịch sử $H_t$; hành động $A_t\in\mathcal A(S_t)$; phần thưởng $\tA{R_{t+1}}$, $\lvert R_{t+1}\rvert\le R_{\max}$; lợi tức $\tB{G_t}=R_{t+1}+\dots+R_T$; chính sách $\tC{\pi}(a\mid s)$, chính sách tất định $\pi(s)$; giá trị $\tD{v_\pi}(s)=\mathbb E_\pi[G_t\mid S_t=s]$; mô hình dự báo $(S_{t+1},R_{t+1})$ từ $(S_t,A_t)$; $\sigma$, $\hat\sigma$; $\hat p$.
- **Giả thiết:** tập hữu hạn; lượt hữu hạn $T\le L$, không chiết khấu; luật của môi trường cố định trong một bài toán; Tic-tac-toe quan sát đầy đủ, robot dãy bốn ô quan sát một phần.
- **Chuỗi khái niệm:** tác tử, môi trường → vòng tương tác, trạng thái, quan sát → tín hiệu học → phần thưởng → lợi tức → chính sách → hàm giá trị → mô hình → giả thuyết phần thưởng → hệ quả H1–H7 → bảy phần của học phần.
- **Giới hạn của khung:** mọi diễn biến liệt kê được trên hai môi trường nhỏ; lượt dài hay vô hạn và "chính sách tốt nhất" chưa định nghĩa (hệ quả H1).
- **Sơ đồ neo** `vong-tuong-tac-deck.svg`: khối tác tử (ba ô chính sách, giá trị, mô hình), khối môi trường mang $S_t$ bên trong, mũi tên hành động, hai mũi tên quan sát $O_t$ và phần thưởng về tác tử, dòng thời gian lợi tức; trên ví dụ cờ ghi thêm $O_t=S_t$ (vòng sửa 1, nhận xét Codex điều chỉnh 4; sửa nhãn ở mục "Hình cần vẽ"). Bảy lớp tô: `-l1` tác tử, `-l2` môi trường, `-l3` phần thưởng, `-l4` lợi tức, `-l5` chính sách, `-l6` giá trị, `-l7` mô hình. Mỗi cụm khái niệm mở bằng lớp của mình (NT-RL-19), trừ cụm mô hình: `L01-4-09` mở bằng hình bốn kỳ vọng ở $p$ (lớp `-l7` không dùng trên deck); hình đủ ở `L01-7-01`. Lớp `-l4` (lợi tức) không dùng trên deck vì cụm lợi tức mở bằng `delayed-reward-deck-base.svg` (hai ván cùng $R_1$), hình mang đúng nhu cầu của cụm; lớp này giữ cho ghi chú hay cho người viết deck thay khi cần. **Vòng sửa 2 (nhận xét Codex mạch 2, mục 3.1):** khi mở cụm, sơ đồ neo đầy đủ làm sinh viên chú ý tới ký hiệu chưa học, nên các trang mở cụm dùng bản rút gọn `vong-tuong-tac-don-deck-*.svg` (cùng bố cục, cùng màu): hai khối và mũi tên đã học, chỉ hiện ô chính sách, giá trị, mô hình và dòng lợi tức khi tới cụm tương ứng (`-l1` tác tử, `-l2` môi trường, `-t1`…`-t3` ba nhịp thời gian, `-l3` phần thưởng, `-l5` chính sách, `-l6` giá trị). Sơ đồ đủ chỉ xuất hiện ở `L01-7-01` (bản `vong-tuong-tac-tong-ket-deck.svg`).

### 1.5 Ánh xạ trình tự của bài khái niệm (GC-RL-20, GC-RL-22, GC-RL-23)

| Bước | Nội dung | Trang |
|---|---|---|
| bài toán | bài toán quyết định tuần tự, ba đặc điểm | `L01-1-06` |
| ví dụ | thế cờ $p$ và bốn nước | `L01-1-06` (bàn cờ, hệ quả của nước 9) |
| vấn đề trung tâm | hộp "Câu hỏi:" | `L01-1-07` |
| tám khái niệm (GC-RL-23) | mỗi khái niệm: mở cụm → định nghĩa → ví dụ và phi ví dụ → tính chất hay phân loại | mạch 2–4 (bảng 1.6) |
| liên hệ thực tế từng mạch | một bảng chung mỗi mạch | `L01-2-11`, `L01-3-09`, `L01-4-13` |
| ứng dụng có nguồn | một hệ thống làm từng bước, năm hệ thống so theo nguồn phần thưởng | `L01-5-01`, `L01-5-02` |
| giả thuyết phần thưởng | phát biểu, áp dụng được, đặt sai, gặp khó | `L01-6-01` … `L01-6-06` |
| các phần | hệ quả H1–H7; bài toán chọn lặp lại một bước trên nhánh H3; bảy phần | `L01-6-07` … `L01-6-09` |
| tổng kết | câu trả lời có điều kiện, bảng, câu hỏi | mạch 7 |

### 1.6 Bảng khái niệm (NT-RL-19; cả tám ở tầng đầy đủ)

| Khái niệm | Tầng | Trang | Ví dụ (ví dụ thứ hai khác ở) | Phi ví dụ (thuộc tính vi phạm) | Quan hệ | Nguồn liên hệ thực tế |
|---|---|---|---|---|---|---|
| Tác tử | đầy đủ | `L01-2-01` mở, `-02` định nghĩa, `-03` ví dụ–phi ví dụ (kèm tính chất ranh giới) | người chơi X; chương trình robot với lệnh trái, phải, hút (loại hành động) | O chọn nước; bánh xe quay, cảm biến báo ("trong quyền quyết định") | cùng môi trường tạo vòng tương tác; chứa chính sách, giá trị, mô hình (sơ đồ neo) | InstructGPT: tác tử là mô hình ngôn ngữ (Ouyang và cộng sự 2022, §3.5), `L01-2-11` |
| Môi trường (kèm trạng thái, quan sát) | đầy đủ | `L01-2-04` mở và định nghĩa, `-05` ví dụ tính tay của mạch kèm phi ví dụ, `-06` trạng thái và quan sát, `-07` phân loại (luật ngẫu nhiên hay tất định; quan sát đầy đủ hay một phần) | bàn cờ, luật, O theo $\sigma$ (ngẫu nhiên, quan sát đầy đủ); dãy bốn ô (tất định, quan sát một phần) | cuốn sổ X tự ghi, tự sửa ("nằm ngoài tác tử"), `-05` | trả $R_{t+1}$, $O_{t+1}$; mô hình là bản dự báo của nó | TD-Gammon: bàn cờ, xúc xắc, đối thủ (Sutton và Barto 2018, §16.1), `L01-2-11` |
| Tín hiệu học | đầy đủ (3 trang) | `L01-2-08` mở và định nghĩa, `-09` ví dụ–phi ví dụ: phần thưởng và nhãn ở $p$, `-10` tính chất (so sánh với học có giám sát); `-08` mở bằng hai ván cùng $R_1=0$, khác kết cục | $R_1=0$ cho cả nước 1 và nước 4 (phần thưởng); nhãn "nước đúng ở $p$ là ô 9" (dạng tín hiệu khác) | nước của kiện tướng: nhãn khi bắt chước, không phải phần thưởng ("đánh giá hành động đã chọn"); kết quả ván riêng của kiện tướng không đánh giá X | phần thưởng là tín hiệu của Học tăng cường | AlphaGo: học có giám sát rồi tự chơi (Silver và cộng sự 2016), `L01-2-11` |
| Phần thưởng | đầy đủ | `L01-3-01` mở, `-02` định nghĩa, `-03` ví dụ–phi ví dụ (kèm tính chất phần thưởng trễ) | ván X 4, O 1, X 6: $R_1=0$, $R_2=1$, mỗi chuyển một số; robot $-0{,}1$ mỗi lần di chuyển, $+1$ khi hút rác (dấu) | "ô 9 đúng", chỉ dẫn nước ("một số thực"); điểm cả ván ("mỗi chuyển một số") | đầu vào của lợi tức; giả thuyết phần thưởng nói về tổng của nó | DQN: thay đổi điểm số (Mnih và cộng sự 2015, Methods); quảng cáo: $1$ nếu bấm (Sutton và Barto 2018, §16.7), `L01-3-09` |
| Lợi tức | đầy đủ | `L01-3-04` mở (lượt), `-05` hai tổng rồi định nghĩa, `-06` ví dụ–phi ví dụ trên trục thời gian kèm câu hỏi, `-07` tính chất (hệ thức truy hồi) và ví dụ tính tay của mạch, `-08` tính chất (cận) | ván thắng $G_0=G_1=1$, $G_2=0$, tính ngược ở `-07`; robot $c=0{,}1$, $G_0=0{,}7$, một hàng kết quả ở `-09` (phần thưởng âm) | $R_1$ đứng riêng; $R_1+R_2$ đọc như $G_2$ ("mọi phần thưởng sau bước $t$") | tổng của phần thưởng; giá trị là kỳ vọng của nó | TD-Gammon: lợi tức của một ván là $1$ khi thắng (Sutton và Barto 2018, §16.1), `L01-3-09` |
| Chính sách (ngẫu nhiên, tất định) | đầy đủ | `L01-4-01` mở, `-02` định nghĩa, `-03` ví dụ–phi ví dụ, `-04` phân loại (tất định là trường hợp con) | $\pi_u$, $\pi_w$ ở $q$; $\pi_d$ tất định (một xác suất bằng $1$ ở mọi trạng thái; $\pi_w$ và $\pi_d$ ở cả $p$ và $q$, hình `-04`) | "đánh ô 5" ("ô 5 đã có quân"); $0{,}6$ và $0{,}6$ ("tổng 1,2"); "ô O định đánh" ("chưa biết ý định O") | cùng luật của môi trường xác định xác suất mọi diễn biến; giá trị gắn với từng chính sách | mạng chính sách của AlphaGo (Silver và cộng sự 2016), `L01-4-13` |
| Hàm giá trị | đầy đủ | `L01-4-05` mở, `-06` định nghĩa, `-07` ví dụ tính tay của mạch, `-08` ví dụ–phi ví dụ (kèm tính chất xác suất thắng) | $v_{\pi_u}(q)=\tfrac12$, $v_{\pi_w}(q)=v_{\pi_d}(q)=1$; robot $\pi_r$: $0{,}7;\,0{,}8;\,0{,}9;\,1$ (môi trường tất định, phần thưởng ở nhiều bước) | "giá trị của $q$ là $\tfrac12$" ("gắn với một chính sách"); $R_1=0$ của nước 4 ("đo lợi tức") | kỳ vọng của lợi tức dưới chính sách; so sánh hai chính sách ở cùng trạng thái | mạng giá trị của AlphaGo (Silver và cộng sự 2016), `L01-4-13` |
| Mô hình | đầy đủ | `L01-4-09` mở, `-10` định nghĩa, `-11` ví dụ–phi ví dụ, `-12` tính chất (mô hình sai) | luật một bước và $\sigma$ (cho sẵn); robot sang phải tới nơi 9/10 lần (học được; nguồn gốc) | hàm giá trị trả về lợi tức kỳ vọng, chính sách trả về phân phối hành động ("dự báo phản hồi một bước") | bản dự báo của môi trường trong tác tử; lập kế hoạch dùng nó | AlphaGo dùng luật cờ vây trong tìm kiếm cây Monte Carlo (Sutton và Barto 2018, §16.6); DQN phi mô hình, `L01-4-13` |

Nhầm lẫn có nguồn dùng trên deck (NT-RL-19: làm phương án sai của "Câu hỏi:"): "tác tử là cả robot" và "môi trường là phần tác tử chưa biết" (Sutton và Barto 2018, §3.1, tr. 50); "không có nhãn thì là học không giám sát" (§1.1, tr. 2). Hai câu đầu là phương án sai A, B của `L01-2-12`; câu thứ ba ở ghi chú diễn giả `L01-2-10`. "Giá trị là phần thưởng" (§1.3, tr. 6) là phi ví dụ ở `L01-4-08`. Nhầm lẫn giá trị với mô hình và với chính sách (câu tự kiểm tra 3 của ghi chú §4) là hai phương án sai của `L01-4-14`. Nhầm lẫn không có nguồn không lên deck (quyết định G1).

## 2. Bản đồ mạch

| Mạch | `data-mach` | Trang tiêu đề | Chức năng | Đầu vào | Đầu ra | Đóng góp vào câu hỏi trung tâm | Trang | Phút |
|---|---|---|---|---|---|---|---|---|
| 1. Mở đầu | `mo-dau` | bìa `L01-1-01` (`#/1`) | khung NT11; bài toán quyết định tuần tự trên thế cờ $p$; vấn đề trung tâm | kỳ vọng, kỳ vọng có điều kiện, học có giám sát (tiên quyết) | bốn nước ở $p$, kết quả đến sau cả chuỗi và tùy O | đặt câu hỏi | 7 | 9 |
| 2. Tác tử, môi trường và tín hiệu học | `khai-niem` | `L01-2-00` (`#/2`) | ba cụm khái niệm: tác tử; môi trường, vòng tương tác, trạng thái và quan sát; tín hiệu học | thế cờ $p$, bốn nước | dãy $O_0,A_0,R_1,O_1,A_1,R_2$ của ván X 4, O 1, X 6; phần thưởng đánh giá, không chỉ dẫn | tác tử, môi trường, vòng tương tác, tín hiệu | 14 | 23 |
| 3. Phần thưởng và lợi tức | `khai-niem` | `L01-3-00` (`#/3`) | hai cụm: phần thưởng; lợi tức và hệ thức truy hồi | $R_{t+1}$ trong vòng tương tác; $R_1=0$ ở cả hai ván | $G_t=R_{t+1}+G_{t+1}$ tính ngược trên ván thắng; cận $LR_{\max}$ cần lượt hữu hạn; cùng nước 4 cho lợi tức $1$ hay $0$: một ván chưa đủ để đánh giá nước | phần thưởng và lợi tức | 11 | 18 |
| 4. Chính sách, hàm giá trị và mô hình | `khai-niem` | `L01-4-00` (`#/4`) | ba cụm: chính sách (ngẫu nhiên, tất định); hàm giá trị; mô hình và lập kế hoạch | lợi tức của một ván, $\sigma$ của O | $v_{\pi_u}(q)=\tfrac12$, $v_{\pi_w}(q)=v_{\pi_d}(q)=1$; bốn kỳ vọng ở $p$ theo $\sigma$ và theo $\hat\sigma$ | chính sách, giá trị, mô hình | 16 | 28 |
| 5. Ứng dụng của Học tăng cường | `khai-niem` | `L01-5-00` (`#/5`) | InstructGPT bằng bốn thành phần; năm hệ thống so theo nguồn phần thưởng | tám khái niệm | mọi hệ thống mô tả được bằng tác tử, môi trường, hành động, phần thưởng; phần thưởng do người thiết kế chọn | khung dùng được ngoài trò chơi nhỏ | 4 | 6 |
| 6. Giả thuyết phần thưởng và các phần của học phần | `khai-niem` | `L01-6-00` (`#/6`) | phát biểu; áp dụng được; đổi mã hóa ở $p'$; đặt sai; gặp khó; hệ quả H1–H7; bài toán chọn lặp lại một bước trên nhánh H3; bảy phần; bài tổng hợp | đại lượng tính được: lợi tức, giá trị dưới một phần thưởng đã chọn (mạch 3–4); lý do phải kiểm: người thiết kế chọn số, phép cắt thưởng mất thông tin (mạch 5) | điều kiện để phần thưởng xếp chính sách như mục tiêu; bảy phần của học phần | điều kiện để mô tả đứng vững | 14 | 26 |
| 7. Tổng kết | `tong-ket` | `L01-7-00` (`#/7`) | câu trả lời có điều kiện, bảng kết quả, câu hỏi tự kiểm tra, bài tập về nhà, tài liệu | mạch 1–6 | trả lời câu hỏi trung tâm kèm điều kiện | trả lời | 6 | 10 |
| **Cộng** | | | | | | | **72** | **120** |

72 = trần 72 (NT-RL-15(a)); bảy mạch; không còn trang dự phòng.

**Liên kết giữa các mạch (NT13).** Đầu ra của mỗi mạch được mạch sau dùng đích danh ở câu nối vào (in nghiêng là chữ trên mặt trang):

- **1 → 2.** Kết quả của bốn nước ở $p$ tùy cách chơi của O. `L01-2-01` mở bằng *"Ở $p$, X chọn nước, rồi mới thấy O trả lời."* để tách phần X điều khiển khỏi phần X chỉ nhận.
- **2 → 3.** `L01-2-05` cho dãy tương tác có $R_1=0$, $R_2=1$; `L01-2-08` cho $R_1=0$ ở cả ván thắng và ván thua. `L01-3-01` mở bằng *"Hai nước cùng nhận $0$; cần biết cách chấm mỗi chuyển."*
- **3 → 4.** Lợi tức là con số của một ván đã chơi; `L01-3-09` cho thấy cùng nước 4 có ván cho $1$, có ván cho $0$, còn X phải chọn trước. `L01-4-01` mở bằng *"Lợi tức biết sau ván; nước phải chọn trước."*
- **4 → 5.** Ba khái niệm chỉ được kiểm trên hai môi trường nhỏ; mô hình của mạch 4 là bản dự báo trong tác tử. `L01-5-01` mở bằng *"Tác tử không điều khiển được cách chấm điểm."*: bộ chấm thuộc môi trường, không phải mô hình trong tác tử.
- **5 → 6.** Câu hỏi của `L01-5-02` cho thấy điểm dùng để học có thể mất thông tin so với mục tiêu thật; ở cả năm hệ thống, người thiết kế chọn con số phần thưởng. `L01-6-01` mở bằng *"Mục tiêu bằng lời; tác tử nhận số."* rồi phát biểu giả thuyết; công thức có nhãn nối từng thành phần với khái niệm đã có.
- **6 → 7.** Hệ quả H1 để lại câu hỏi về lượt dài và chính sách tốt nhất; `L01-7-01` gom câu trả lời có điều kiện.

## 3. Mục từng trang

Mỗi mục ghi: dữ liệu markup; mặt trang; số đếm; ghi chú diễn giả (ý chính); lý do tồn tại, mục tiêu, liên kết; quyết định so với deck cũ (mã "cũ `L01-k-mm`").

### Mạch 1. Mở đầu

`#/1`, `data-mach="mo-dau"`, 7 trang, 9 phút. Không có trang tiêu đề mạch.

**Câu chuyện.** Người chơi X đứng ở thế cờ $p$ với bốn ô trống. Nước 9 chặn đường 7–8–9 và tạo hai đe dọa, O chỉ chặn được một, nên X thắng ở lượt sau nếu đánh nước thắng; sau ba nước kia, kết quả tùy nước của O. Đây là một bài toán quyết định tuần tự: chọn liên tiếp, mỗi lựa chọn đổi tình huống sau, đánh giá đến sau cả chuỗi. Câu hỏi của bài là mô tả bài toán như vậy bằng những thành phần nào.

#### `L01-1-01` Bìa
- **Dữ liệu:** `data-buoc="bia"`.
- **Mặt trang:**
  - h3 "Học tăng cường và lập kế hoạch · Bài 01"
  - h1 "Giới thiệu Học tăng cường"
  - "Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội"
  - "Năm học 2026–2027, học kỳ 1"
- **Số đếm:** không tính (bìa).
- **Ghi chú diễn giả:** bài này không có thuật toán. Bài trả lời một câu: bài toán của Học tăng cường gồm những thành phần nào. Câu trả lời dựng trên Tic-tac-toe và robot dọn dãy bốn ô: tác tử và môi trường trao đổi hành động, trạng thái, phần thưởng; mục tiêu là kỳ vọng của tổng phần thưởng dưới một chính sách; mô hình là tùy chọn. Câu trả lời đúng khi chấp nhận giả thuyết phần thưởng. (≈ 85 âm tiết)
- **Lý do:** khung NT11, NT-RL-8 sửa 2026-12-26. **Mục tiêu:** khung. **Liên kết:** → tiên quyết.
- **Quyết định:** sửa bìa cũ (không mã; bỏ dòng luận điểm theo NT-RL-8 sửa 2026-12-26; tên học phần ghi đủ).

#### `L01-1-02` Tiên quyết và quy ước
- **Dữ liệu:** `data-buoc="tien-quyet"`.
- **Mặt trang:**
  - "Kỳ vọng là trung bình theo xác suất."
  - hiển thị: $$\mathbb E[Z]=\sum_z z\,\Pr(Z=z)$$
  - "$Z$: điểm cuối ván, thắng 1, khác 0; $Y$: thế cờ." (hiện dần)
  - hiển thị (hiện dần; hai dòng căn thẳng dấu bằng, điều kiện $\mid Y=y$ gạch dưới ở cả hai chỗ, phần chung giữ nguyên): $$\mathbb E[Z\mid Y=y]=\sum_z z\,\Pr(Z=z\mid Y=y)$$
  - "Nhãn (học có giám sát): đầu ra đúng."
  - "**Ký hiệu:** X chọn tại $t=0,1,\dots$; nước O thuộc phản hồi tại $t+1$."
- **Số đếm:** xem mục 4.
- **Ghi chú diễn giả:** hai công thức kỳ vọng dùng ở mạch 4, khi giá trị của một thế cờ là kỳ vọng của lợi tức. Học có giám sát dùng ở mạch 2 để so với Học tăng cường: nhãn cho đầu ra đúng, phần thưởng thì không. Quy ước chỉ số $t+1$ cho biết phần thưởng và quan sát mới đến sau hành động ở bước $t$. Câu hỏi ôn nhanh của ghi chú: tung đồng xu, $\mathbb E[3X+1]=\tfrac52$. Biến ngẫu nhiên viết $Z$ để không trùng tên người chơi X; xác suất $\Pr(Z=z\mid Y=y)$ do cách chơi của hai bên quyết định. Ở mạch 4, điều kiện $S_t=s$ của giá trị được gạch dưới cùng cách. (≈ 115 âm tiết)
- **Lý do:** khung NT11; nhắc đúng công thức sắp dùng (TB); hai công thức tách hai dòng, điều kiện được nhấn (nhận xét Codex mạch 1, mục 3.3); dòng $X$, $Y$ gắn công thức với ván cờ, dòng ký hiệu đặt nước O vào phản hồi (vòng sửa 3, kể lại mạch 1). **Mục tiêu:** khung. **Liên kết:** ← bìa; → mục tiêu.
- **Quyết định:** sửa cũ `L01-1-02` (bỏ nhắc lại về trung bình động, bước học $\alpha$ của sai phân thời gian).

#### `L01-1-03` Mục tiêu học tập
- **Dữ liệu:** `data-buoc="muc-tieu"`.
- **Mặt trang:**
  - "Sau bài này, sinh viên có thể:"
  - `ol` (5 mục; khoảng trắng và đường kẻ mảnh nhóm mục 1–2 tương tác, 3 kết quả, 4–5 lựa chọn và đánh giá):
    - "Phân ranh giới tác tử và môi trường."
    - "Phân biệt phần thưởng với nhãn."
    - "Tính lợi tức ngược trên một lượt."
    - "Kiểm chính sách, viết dạng phân phối khi tất định."
    - "Tính giá trị trạng thái bằng liệt kê diễn biến."
- **Số đếm:** xem mục 4; trần 60 (NT-RL-13); mỗi dòng ≤ 12.
- **Ghi chú diễn giả:** năm năng lực đầu ứng với ba mạch khái niệm. Mạch 2 cho tác tử, môi trường, tín hiệu học; mạch 3 cho phần thưởng và lợi tức; mạch 4 cho chính sách và hàm giá trị. Bản đầy đủ có phép tính ở mục "Mục tiêu học tập" của ghi chú: tính lợi tức bằng hệ thức truy hồi, tính giá trị bằng liệt kê. (≈ 70 âm tiết)
- **Lý do:** NT-RL-13, quyết định G1 (hai trang). **Mục tiêu:** khung. **Liên kết:** ← tiên quyết; → trang tiếp.
- **Quyết định:** sửa cũ `L01-1-03` (mục tiêu mới theo ghi chú 8762df5; bỏ hai dòng về sai phân thời gian và ε-tham lam).

#### `L01-1-04` Mục tiêu học tập
- **Dữ liệu:** `data-buoc="muc-tieu"`.
- **Mặt trang:**
  - "Sau bài này, sinh viên có thể:"
  - `ol start="6"` (4 mục; đường kẻ mảnh nhóm mục 6 dự báo, 7 vận dụng, 8–9 giả thuyết và học phần):
    - "Giải thích vì sao mô hình sai có thể gây chọn sai."
    - "Mô tả một ứng dụng bằng bốn thành phần."
    - "Phát biểu giả thuyết phần thưởng, phân biệt hai dạng thất bại."
    - "Nối từng hệ quả với một bài toán của học phần."
- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả:** bốn năng lực sau ứng với cụm mô hình của mạch 4, mạch ứng dụng và mạch giả thuyết phần thưởng. Năng lực thứ tám phân biệt hai loại thất bại: con số chọn sai trong khi có con số đúng, và mục tiêu không con số nào trên chuyển biểu diễn được. Năng lực cuối nối mỗi hệ quả của giả thuyết với một phần của học phần. (≈ 75 âm tiết)
- **Lý do:** NT-RL-13. **Mục tiêu:** khung. **Liên kết:** ← trang trước; → nội dung.
- **Quyết định:** thêm (quyết định G1: mục tiêu hai trang).

#### `L01-1-05` Nội dung
- **Dữ liệu:** `data-buoc="noi-dung"`.
- **Mặt trang:**
  - hình: `noi-dung-deck.svg` (rộng 1000 px; sửa, mục "Hình cần vẽ"): sáu khối đánh số 2–7 nối bằng đường liên tục, tên mạch khớp trang tiêu đề mạch và `#/N`; dưới mỗi tên một dòng nhu cầu ≤ 5 âm tiết: "ai chọn, ai phản hồi", "đánh giá cả lượt", "chọn, đánh giá, dự báo", "nhận diện thực tế", "biểu diễn mục tiêu", "điều kiện áp dụng".
- **Số đếm:** xem mục 4 (chỉ nhãn hình dài hơn 5 âm tiết); trần 60.
- **Ghi chú diễn giả:** mạch 2–4 trình bày tám khái niệm, mỗi khái niệm theo cùng thứ tự: tình huống cần nó, định nghĩa, ví dụ và phi ví dụ, tính chất. Mạch 5 đặt các khái niệm vào năm hệ thống thật. Mạch 6 xét điều kiện để cách mô tả này đứng vững và nối với các phần của học phần. (≈ 70 âm tiết)
- **Lý do:** khung NT11; sơ đồ thay danh sách (NT30). **Mục tiêu:** khung. **Liên kết:** ← mục tiêu; → bài toán.
- **Quyết định:** sửa cũ `L01-1-04` (sáu mạch mới).

#### `L01-1-06` Bài toán quyết định tuần tự: thế cờ $p$
- **Dữ liệu:** `data-buoc="bai-toan"`.
- **Mặt trang:**
  - hình: `figure.trace-stack` `ban-co-p-de-doa-deck-base.svg` (bàn $p$, nhãn "đến phiên X", "ba quân thẳng hàng thắng") + `-l0` (hiện dần, phi ví dụ; khoanh bốn ô trống, nhãn "đếm bốn ô trống", "không cần chọn nước"; lớp bỏ đi ở bước sau) + `-l1` (đường 7–8–9 nét đứt, quân O mờ ở ô 9, nhãn "O có thể thắng") + `-l2` (X ở ô 9, hai đường 1–5–9 và 3–6–9, ô 1 và ô 6 khoanh rỗng, nhãn "O chỉ chặn một đường") + `-l3` (O chặn ô 1, X đi ô 6 hoàn thành 3–6–9; hình nhỏ bên cạnh: O chặn ô 6, X đi ô 1) + `-l4` (hiện dần, thay các lớp trước; bàn $p$ với X ở ô 4; điểm phân nhánh nhãn "chưa biết nước đáp"; nhánh trên O 9 hoàn thành 7–8–9, "O thắng"; nhánh dưới O 1 rồi X 6 hoàn thành 4–5–6, "X thắng"; quân X ở ô 4 cùng vị trí trên hai nhánh; lớp mới); cột trái, rộng 340 px (sửa lớp, mục "Hình cần vẽ"). Phân biệt nguy cơ, nước đã đi và nước có thể đi bằng nét và quân, không chỉ bằng màu.
  - `ul` (3 mục, hiện lần lượt cùng lớp `-l2`, `-l3`, `-l4`):
    - "X phải chọn nhiều lần."
    - "Mỗi nước đổi lựa chọn sau."
    - "Thắng thua chỉ được ghi khi hết ván."
  - "X chưa biết O sẽ đáp thế nào." (hiện dần, cùng lớp `-l4`)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Ví dụ 01.1. Dừng ngắn trước mỗi lớp hình để sinh viên tự tìm ô cần chặn và hai đường thắng. Đếm số ô trống trên bàn $p$ chỉ cần đọc thế cờ hiện tại, không cần chọn nước làm đổi điều xảy ra sau: đó không phải bài toán quyết định tuần tự. Ô trống 1, 4, 6, 9; O đe dọa đường 7–8–9 ở ô 9. Nước 9 chặn đường đó và tạo hai đe dọa 1–5–9, 3–6–9; O chặn ô 1 thì X đi ô 6, O chặn ô 6 thì X đi ô 1, O đi ô 4 thì cả hai cơ hội còn: ở phiên X tiếp theo, X thắng nếu đánh vào ô còn lại. Sau nước 1, 4 hoặc 6, ô 9 còn trống ở phiên O. Lớp cuối: cùng nước X 4, O đáp 9 thì O thắng, O đáp 1 thì X đi 6 thắng; X không điều khiển nước đáp. Bài toán có ba đặc điểm trên gọi là bài toán quyết định tuần tự (sequential decision problem). Nếu O chọn đều và X thắng ngay khi được, xác suất thắng sau bốn nước là $\tfrac23,\tfrac13,\tfrac23,1$; nếu O luôn thắng ngay khi được, ba số đầu thành $0$ (Nhận xét 01.1). Cây trò chơi từ bàn trống có $255\,168$ ván. (≈ 170 âm tiết)
- **Lý do:** bước bài toán và ví dụ của bài khái niệm (GC-RL-20); lớp hình cho sinh viên tự thấy hai đe dọa và hai cách chặn của O (nhận xét Codex vòng 1, điều chỉnh 6; mạch 1 vòng 1, mục 3.1); phi ví dụ "đếm ô trống" trên cùng bàn (mạch 1, mục 3.2); câu kết tránh chữ "lượt" (thuật ngữ episode); lớp `-l4` cho thấy cùng một nước dẫn tới thắng hay thua tùy O (vòng sửa 3, kể lại mạch 1). **Mục tiêu:** M1. **Liên kết:** ← nội dung; → vấn đề trung tâm.
- **Quyết định:** gộp cũ `L01-1-05`, `L01-1-06`; bỏ cũ `L01-1-07`, `L01-1-08` (cây trò chơi, vào ghi chú diễn giả) và cũ `L01-1-09` (ứng dụng, đã có mạch 5), theo quyết định G1.

#### `L01-1-07` Vấn đề trung tâm
- **Dữ liệu:** `data-buoc="van-de"`.
- **Mặt trang:**
  - hình: `ban-co-p.svg` (rộng 200 px, bên trái hộp; nhắc thế cờ $p$, TB20; bản có nhãn đe dọa chỉ 10 px ở bề rộng này).
  - "X biết O qua các ván đã chơi."
  - hộp: "**Câu hỏi:** Bài toán của Học tăng cường được mô tả bằng những thành phần nào?"
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả (câu trả lời từng mạch, NT11):** mạch 2: tác tử chọn hành động, môi trường trả phần thưởng và trạng thái; phần thưởng đánh giá, không chỉ dẫn. Mạch 3: mục tiêu đo bằng lợi tức, tổng phần thưởng tới hết lượt. Mạch 4: chính sách chọn hành động, giá trị là kỳ vọng của lợi tức dưới chính sách, mô hình dự báo môi trường. Mạch 5: năm hệ thống thật mô tả được như vậy. Mạch 6: cách mô tả đứng vững khi mục tiêu viết được thành phần thưởng. (≈ 110 âm tiết)
- **Lý do:** NT11, TB19–TB20 (sau ví dụ); dòng trên hộp nói vì sao phải học từ các ván đã chơi (vòng sửa 3, kể lại mạch 1). **Mục tiêu:** khung. **Liên kết:** ← thế cờ $p$; → tiêu đề mạch 2.
- **Quyết định:** sửa cũ `L01-1-10` (câu hỏi mới của ghi chú).

### Mạch 2. Tác tử, môi trường và tín hiệu học

`#/2`, `data-mach="khai-niem"`, 14 trang, 23 phút. Ghi chú `## 2.`

**Câu chuyện.** Ở thế cờ $p$, X chọn nước, còn nước trả lời của O thì X chỉ thấy sau khi đi; phần X điều khiển được là tác tử, phần còn lại là môi trường. Hai bên luân phiên tạo dãy quan sát, hành động, phần thưởng; ván X 4, O 1, X 6 cho dãy có $R_1=0$, $R_2=1$, và nước của O nằm trong phản hồi. Robot dọn dãy bốn ô cho thấy quan sát có thể khác trạng thái. Nước 1 và nước 4 ở $p$ cùng nhận $R_1=0$: phần thưởng đánh giá nước đã chọn, không chỉ ra nước đúng như nhãn, nên tác tử phải thử mới biết.

**Cụm khái niệm (NT-RL-19).** Tác tử: `L01-2-01` (mở cụm, lớp `-l1`) → `-02` (định nghĩa) → `-03` (ví dụ, phi ví dụ, ranh giới). Môi trường: `-04` (mở cụm và định nghĩa, lớp `-l2`) → `-05` (ví dụ tính tay của mạch, NT23) → `-06` (trạng thái và quan sát) → `-07` (ví dụ, phi ví dụ). Tín hiệu học (3 trang, quyết định G1): `-08` (mở cụm và định nghĩa) → `-09` (ví dụ, phi ví dụ) → `-10` (tính chất). Liên hệ thực tế: `-11`. Câu hỏi: `-12`. Bài tập: `-13`. Từ ví dụ sang công thức: hai hàng của bảng `-05` thành dãy $O_0,A_0,R_1,O_1,A_1,R_2$ của định nghĩa vòng tương tác ở `-04`.

#### `L01-2-00` Tác tử, môi trường và tín hiệu học (điểm vào mạch 2)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-2"`.
- **Mặt trang:** `span.strand-number` "2."; h2 "Tác tử, môi trường và tín hiệu học"; `p.strand-keys.strand-keys-list`: "ranh giới tác tử–môi trường theo quyền điều khiển" · "vòng tương tác giữa tác tử và môi trường" · "trạng thái khác quan sát khi quan sát một phần" · "phần thưởng như phản hồi đánh giá" · "khác biệt giữa Học tăng cường và học có giám sát".
- **Số đếm:** không tính (trang tiêu đề mạch).
- **Ghi chú diễn giả:** thừa hưởng: thế cờ $p$ và bốn nước, kết quả tùy O. Việc của mạch: tách phần X điều khiển được khỏi phần X chỉ nhận kết quả, ghi một ván thành dãy tương tác, và xác định loại tín hiệu X nhận. Đầu ra: dãy quan sát, hành động, phần thưởng; phần thưởng đánh giá nước đã chọn. (≈ 70 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← vấn đề trung tâm; → `L01-2-01`.
- **Quyết định:** sửa trang tiêu đề mạch 2 cũ (cụm khóa theo NT-RL-18 bản 2026-12-26).

#### `L01-2-01` Ai chọn nước ở thế cờ $p$
- **Dữ liệu:** `data-buoc="bai-toan"`.
- **Mặt trang:**
  - câu nối: "Ở $p$, X chọn nước, rồi mới thấy O trả lời."
  - hình: `vong-tuong-tac-don-deck-base.svg` + lớp `-l1` (hiện dần; khối trái "tác tử · X" tô, mũi tên hành động sang khối phải có bàn cờ và O), rộng 700 px (vẽ mới: sơ đồ neo rút gọn, chưa có ba ô trong tác tử và dòng lợi tức).
  - "**Trực quan.** Tác tử là phần ra quyết định, điều khiển được." (hiện dần)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** ở $p$, X chọn một ô trong $\{1,4,6,9\}$ và không ai quyết định thay. Nước trả lời của O thì X không chọn; X chỉ nhìn thấy nó sau khi đã đi. Sơ đồ là vòng tương tác của cả bài; lớp tô làm nổi khối tác tử, gồm ba ô chính sách, giá trị, mô hình mà các mạch sau định nghĩa. (≈ 75 âm tiết)
- **Lý do:** thành phần 1–2 của GC-RL-23 (nhu cầu, trực quan) cho tác tử; sơ đồ neo tô phần của khái niệm (NT-RL-19). **Mục tiêu:** M1. **Liên kết:** ← tiêu đề mạch; → định nghĩa tác tử.
- **Quyết định:** sửa cũ `L01-2-01` ("Một ván từ thế cờ $p$"; chuyển phần ván sang `L01-2-05`).

#### `L01-2-02` Tác tử
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định nghĩa.** Tác tử (agent): nhận quan sát $O_t$, chọn hành động (action) hợp lệ $A_t$."
  - `ul` (2 mục):
    - "**ra quyết định:** X chọn ô trống;"
    - "**chỉ phần điều khiển được:** nước O nằm ngoài."
  - "X còn cần quy tắc chọn ô." (hiện dần)
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Định nghĩa 01.2, phần tác tử; định nghĩa đầy đủ trong ghi chú gồm cả môi trường và vòng tương tác, trình bày ở trang môi trường. Hai thuộc tính là điều phải kiểm khi xếp một thành phần vào tác tử. Thuộc tính thứ hai quyết định ranh giới: thứ gì tác tử không thay đổi tùy ý được thì thuộc môi trường. Bàn cờ cũng thuộc môi trường, vì X chỉ đổi bàn cờ qua nước đi và theo luật. (≈ 95 âm tiết)
- **Lý do:** thành phần 3 (định nghĩa, thuộc tính thiết yếu có nhãn đậm; GC-RL-23). **Mục tiêu:** M1. **Liên kết:** ← nhu cầu `L01-2-01`; → ví dụ, phi ví dụ.
- **Quyết định:** thêm (deck cũ gộp tác tử vào trang "Vòng tương tác", cũ `L01-2-02`). Khối Định nghĩa 01.2 chung cho tác tử và môi trường (dàn ý rủi ro 3): trang này trích đoạn tác tử, `L01-2-04` trích đoạn môi trường.

#### `L01-2-03` Tác tử: ví dụ và phi ví dụ
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - bảng (cột phải tô thuộc tính bị vi phạm):

    | Tác tử quyết định | Ngoài quyền quyết định |
    |---|---|
    | X chọn ô | O chọn nước |
    | chương trình chọn lệnh | bánh xe quay, cảm biến báo |

  - "Ranh giới nằm trong thân robot." (hiện dần)
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** chương trình của robot hút bụi chọn một trong ba lệnh trái, phải, hút; nó khác người chơi X ở loại hành động, một đặc điểm không thiết yếu, và vẫn là tác tử. Người chơi O cũng chọn nước, nhưng X không điều khiển được nước đó. Bánh xe quay thế nào và cảm biến báo gì do vật lý quyết định; chương trình chỉ gửi lệnh. Vì vậy ranh giới tác tử–môi trường thường nằm bên trong thân robot (Sutton và Barto 2018, §3.1, tr. 50). (≈ 110 âm tiết)
- **Lý do:** thành phần 4–5 (hai ví dụ khác ở đặc điểm không thiết yếu; phi ví dụ vi phạm đúng một thuộc tính, NT-RL-19 dạng bảng); tính chất ranh giới một dòng. **Mục tiêu:** M1. **Liên kết:** ← định nghĩa; → môi trường.
- **Quyết định:** thêm.

#### `L01-2-04` Môi trường và vòng tương tác
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - câu nối: "Nước của O nằm ngoài X."
  - hình: `figure.trace-stack` `vong-tuong-tac-don-deck-base.svg` + `-l2` (khối môi trường tô, $S_t$ bên trong) + ba nhịp hiện dần `-t1` ($O_t$ từ môi trường sang tác tử), `-t2` ($A_t$ sang môi trường), `-t3` ($\tA{R_{t+1}}$ và $O_{t+1}$ cùng về; nhãn mũi tên quan sát đổi thành $O_{t+1}$); cột trái, rộng 620 px (vẽ mới).
  - "**Định nghĩa.** Môi trường (environment):"
  - `ul` (2 mục):
    - "**nằm ngoài tác tử**;"
    - "**trả theo luật** phần thưởng $\tA{R_{t+1}}$, quan sát $O_{t+1}$."
  - hiển thị: $$O_0,\ A_0,\ \tA{R_1},\ O_1,\ A_1,\ \tA{R_2},\ \dots$$
  - chú giải: "vòng tương tác (interaction loop)"
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Định nghĩa 01.2, phần môi trường và vòng tương tác; hai thuộc tính theo ghi chú mục 2.2. Ở $p$, môi trường gồm bàn cờ, luật chơi và người chơi O; sau nước của X, chúng cho thế cờ mới và kết quả. Hai thao tác lặp lại tạo dãy luân phiên quan sát, hành động, phần thưởng; dãy có thể dừng ở một bước $T$. Trong khối môi trường là trạng thái $S_t$; tác tử chỉ nhận quan sát $O_t$, và trang sau cho thấy hai đại lượng có thể khác nhau. (≈ 100 âm tiết)
- **Lý do:** thành phần 1–3 của cụm môi trường gộp một trang (ngoại lệ NT-RL-19 vì trần 72 trang, mục 7); câu nối mang nhu cầu; hai thuộc tính in đậm như ghi chú; sơ đồ rút gọn ẩn ký hiệu chưa học và ba nhịp đồng bộ chỉ số thời gian (nhận xét Codex mạch 2, mục 3.1, 3.3). "Vòng tương tác" tính là một phần tử mới (luật cố định). Sơ đồ neo đổi nhãn: $S_t$ trong môi trường, $O_t$ trên mũi tên (nhận xét Codex vòng 1, điều chỉnh 4). **Mục tiêu:** M1. **Liên kết:** ← tác tử; → ví dụ tính tay.
- **Quyết định:** sửa cũ `L01-2-02` ("Vòng tương tác").

#### `L01-2-05` Ví dụ: dãy tương tác của ván X 4, O 1, X 6
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - hình: `figure.trace-stack` `day-tuong-tac-p-q-deck-base.svg` (bàn $p$, bốn ô trống 1, 4, 6, 9) + `-l1` (hiện dần; mũi tên "X 4, O 1" có một ngoặc chung, gắn $\tA{R_1}=0$, nhãn "lần chọn đầu", nhãn "phản hồi" trên "O 1"; bàn $q$, trống ô 6, 9; nét mảnh từ "O 1" tới $q$) + `-l2` (hiện dần; mũi tên "X 6" gắn $\tA{R_2}=1$, nhãn "lần chọn sau"; bàn tô hàng 4–5–6), rộng 900 px (vẽ mới).
  - "X thắng nhận $\tA{1}$, còn lại nhận $\tA{0}$."
  - hiển thị (hiện dần; mỗi bộ ba tô cùng lúc với mũi tên của nó): $$\underbrace{p,\ 4,\ \tA{0}}_{t=0}\qquad \underbrace{q,\ 6,\ \tA{1}}_{t=1}$$
  - "**Kết luận:** X chọn hai lần; dãy dừng sau $\tA{R_2}$." (hiện dần)
  - "Phi ví dụ: X tự sửa sổ ghi, sổ thuộc tác tử." (hiện dần; cụm thuộc tác tử tô, là thuộc tính bị vi phạm)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Ví dụ 01.3. Phần thưởng: $1$ khi X thắng, $0$ nếu không. Thế cờ $q$ là $p$ sau X 4, O 1: X ở ô 3, 4, 5; O ở ô 1, 2, 7, 8; trống ô 6, 9. Dãy tương tác là $O_0=p$, $A_0=4$, $R_1=0$, $O_1=q$, $A_1=6$, $R_2=1$; (1) là lần chọn đầu, (2) là lần chọn sau. Nước O 1 không có chỉ số riêng: nó nằm trong phản hồi của môi trường, giữa bước 0 và bước 1. Lịch sử sau bước đầu là $H_1=(p,4,0,q)$, gồm mọi quan sát, hành động, phần thưởng từ đầu lượt (Định nghĩa 01.3). Cuốn sổ X ghi xác suất thắng không thuộc môi trường: X tự viết và tự sửa nó, nên nó không nằm ngoài tác tử. (≈ 160 âm tiết)
- **Lý do:** ví dụ tính tay duy nhất của mạch (NT23), thuộc cụm môi trường; hình hai bàn $p$, $q$ thay bảng chữ (nhận xét Codex toàn bài vòng 2, mục 4.2) và dãy thế số nối với hai mũi tên (mạch 2, mục 3.3); phi ví dụ sổ ghi đặt ngay sau ví dụ, trước phân loại (mạch 2, mục 4.2). **Mục tiêu:** M1. **Liên kết:** ← định nghĩa vòng tương tác; → trạng thái và quan sát.
- **Quyết định:** sửa cũ `L01-2-03`; bỏ cũ `L01-2-04` (dãy của ván thua, sang `L01-3-04` dưới dạng hình). Vòng sửa 2: bảng thành hình hai bàn, thêm phi ví dụ.

#### `L01-2-06` Trạng thái và quan sát
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - hình: `robot-four-cells-deck.svg` (rộng 900 px; vẽ mới từ `robot-four-cells-slide.svg`): bàn Tic-tac-toe "X thấy cả bàn" bên cạnh dãy bốn ô; dưới ô 1, 2, 3 nhãn "3 lần sang phải", "2 lần sang phải", "1 lần sang phải"; ngoặc gom ba chữ "sạch" vào một nhãn quan sát, cạnh ngoặc "chưa biết vị trí"; chú thích mép hình "tối đa 4 lệnh"; "cùng thấy sạch" (thay "cùng quan sát · khác trạng thái", 6 âm tiết); dưới ngoặc "không biết còn mấy ô".
  - "**Định nghĩa.** Trạng thái (state) $S_t$: cấu hình luật dùng; quan sát $O_t$: phần tác tử nhận."
  - "$S_t$ = (vị trí, rác ô 4, số lệnh đã dùng)." (hiện dần)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Định nghĩa 01.3; quan sát (observation). Robot chỉ thấy ô đang đứng. Biết $S_t$ và $A_t$ thì xác định được phân phối của $R_{t+1}$ và $S_{t+1}$, không cần phần còn lại của lịch sử. Robot (Ví dụ 01.2) bắt đầu ở ô 1, rác ở ô 4, cảm biến chỉ báo sạch hay bẩn cho ô đang đứng; lượt bị cắt sau $L=4$ hành động, nên luật dùng cả số bước $t$; $S_0=(1,\text{còn rác},0)$. Số bước nằm trong trạng thái vì luật kết thúc cần biết đã đi bao nhiêu lệnh, không phải vì khoảng cách tới rác. Khi $O_t=S_t$ ở mọi bước, tác tử quan sát đầy đủ (fully observable), như X trong Tic-tac-toe. Một quy tắc theo vị trí chưa chắc thực hiện được từ quan sát hiện tại. Ở ô 1, 2, 3 robot thấy cùng "sạch" dù còn cách rác ba, hai, một lần sang phải: cùng quan sát, khác trạng thái, nên robot quan sát một phần. X trong Tic-tac-toe thấy cả bàn cờ. (≈ 135 âm tiết)
- **Lý do:** phân loại trong cụm môi trường (quan sát đầy đủ hay một phần); ví dụ phụ cho điều ví dụ chung không thể hiện (luật cố định). **Mục tiêu:** M1. **Liên kết:** ← dãy tương tác; → ví dụ và phi ví dụ của môi trường.
- **Quyết định:** sửa cũ `L01-2-05`; gộp cũ `L01-2-06` ("Lịch sử", nay ở ghi chú diễn giả `L01-2-05`).

#### `L01-2-07` Môi trường: hai cách phân loại
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - bảng:

    | | Tic-tac-toe | Robot |
    |---|---|---|
    | luật | O chọn đều ($\sigma$): ngẫu nhiên | cùng trạng thái, lệnh: tất định |
    | quan sát đầy đủ | có | không |

- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** một thành phần thuộc môi trường khi nằm ngoài tác tử và trả phản hồi theo luật. Trong Tic-tac-toe, khi O chọn nước chỉ theo thế cờ hiện tại, trạng thái là thế cờ đến phiên X; luật ngẫu nhiên vì nước của O ngẫu nhiên. Ký hiệu $\sigma$ là quy tắc chọn nước của O: O chọn đều các ô trống theo $\sigma$. Robot là robot dãy bốn ô. Robot trái Tic-tac-toe ở cả hai điểm mà môi trường vẫn thỏa định nghĩa. Hai trục đọc độc lập: tính ngẫu nhiên nói về phản hồi của môi trường, mức quan sát nói về thông tin tác tử nhận. Biết luật phản hồi thì dự đoán trước được các khả năng; chưa biết luật thì cần dữ liệu tương tác. X biết luật mà luật vẫn thuộc môi trường: ranh giới là quyền điều khiển, không phải hiểu biết. (≈ 135 âm tiết)
- **Lý do:** phân loại của cụm môi trường, đặt sau ví dụ và phi ví dụ (`L01-2-05`) theo GC-RL-23 (nhận xét Codex mạch 2, mục 4.2); hàng luật nêu nguyên nhân, $\sigma$ có nghĩa "chọn đều" ngay khi xuất hiện (toàn bài vòng 2, mục 4.2). **Mục tiêu:** M1. **Liên kết:** ← trạng thái và quan sát; → tín hiệu học.
- **Quyết định:** thêm.

#### `L01-2-08` Ba dạng tín hiệu học
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - hình: `figure.trace-stack` `hai-van-r1-deck.svg` (vẽ mới; hai dải: "X 1, O 9" · $\tA{R_1}=0$ · "X thua"; "X 4, O 1, X 6" · $\tA{R_1}=0$ · "X thắng"; hai ô $0$ căn thẳng, cùng màu `\tA`) rồi (hiện dần) `learning-signals-deck.svg` (vẽ mới từ `learning-signals.svg`; dưới ba khối: "đầu ra đúng", "tìm cấu trúc", "chấm hành động"), rộng 860 px.
  - câu nối: "Cùng $\tA{R_1}=0$, hai kết cục khác nhau."
  - "**Định nghĩa.** Tín hiệu học: thông tin người học nhận về đầu ra hay hành động của mình."
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** nước 1 nhận $R_1=0$ trong ván thua X 1, O 9; nước 4 cũng nhận $R_1=0$ trong ván thắng. Một nhãn sẽ nói "nước đúng ở $p$ là ô 9". Định nghĩa 01.5: học có giám sát học từ các cặp (đầu vào, nhãn đúng); học không giám sát học từ dữ liệu không nhãn để tìm cấu trúc; Học tăng cường học từ dãy tương tác, tín hiệu là phần thưởng, mục tiêu là làm lớn kỳ vọng của tổng phần thưởng từ lúc chọn trở đi. (≈ 120 âm tiết)
- **Lý do:** hai ván cùng phần thưởng đầu mà khác kết cục hiện trước hình ba dạng học, để sinh viên gặp vấn đề trước khi nhớ tên (nhận xét Codex mạch 2, mục 3.5, 4.3); thành phần 1–3 của cụm tín hiệu học gộp một trang (quyết định G1: 3 trang). **Mục tiêu:** M2. **Liên kết:** ← môi trường; → ví dụ, phi ví dụ.
- **Quyết định:** sửa cũ `L01-2-07`.

#### `L01-2-09` Tín hiệu học ở thế cờ $p$: ví dụ và phi ví dụ
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - bảng:

    | Dữ kiện | Vai trò | Vì sao |
    |---|---|---|
    | $\tA{R_1}=0$ | phần thưởng | chấm nước đã chọn |
    | “ô 9 đúng” | nhãn | chỉ nước cần chọn |
    | nước kiện tướng | nhãn | mẫu bắt chước |
    | điểm ván của kiện tướng | không là tín hiệu của X | chấm người khác |

- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** câu "nước đúng ở $p$ là ô 9" cho đầu ra đúng ứng với $p$, bất kể X vừa đánh ô nào. Hai số $R_1=0$ gắn với nước X đã đánh, dù một nước thuộc ván thua, một nước thuộc ván thắng. Tập ván của kiện tướng ghi các cặp (thế cờ, nước đi) là tập nhãn khi X bắt chước, vì nước trong mỗi cặp không phải nước X đã chọn. Kết quả ván riêng của kiện tướng là phi ví dụ của tín hiệu đánh giá hành động của X: nó đánh giá cách chơi của kiện tướng. Nhãn vẫn là tín hiệu học, chỉ không phải phần thưởng. Hai dạng tín hiệu là hai dạng học khác nhau, một đặc điểm của tín hiệu, không phải của bài toán. (≈ 115 âm tiết)
- **Lý do:** thành phần 4–5 của cụm tín hiệu học, xét ở dạng tín hiệu của Học tăng cường: ví dụ và phi ví dụ của phần thưởng như tín hiệu học (cổng NT); cột "Vì sao" mang thuộc tính bị vi phạm; hàng cuối là phi ví dụ của tín hiệu học (vòng sửa 3, kể lại mạch 2). **Mục tiêu:** M2. **Liên kết:** ← định nghĩa; → so sánh.
- **Quyết định:** thêm.

#### `L01-2-10` So sánh: Học tăng cường và học có giám sát
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - bảng (mỗi hàng hiện dần):

    | | Học có giám sát | Học tăng cường | Ở thế cờ $p$ |
    |---|---|---|---|
    | tín hiệu | nhãn | phần thưởng | không ai chỉ “ô 9” |
    | phản hồi | sẵn có | có thể trễ | $\tA{R_2}=1$ khi hết ván |
    | hành động khác | biết đầu ra đúng | thử khi chưa biết luật | chưa thử ô 9 |
    | ai sinh dữ liệu | cho trước | hành động tác tử | luôn ô 1: không gặp $q$ |

- **Số đếm:** xem mục 4; trần 60 (tiêu đề "So sánh").
- **Ghi chú diễn giả:** Nhận xét 01.6, bốn khác biệt trên các ván từ $p$. Phần thưởng là phản hồi đánh giá (evaluative feedback), phụ thuộc hoàn toàn vào hành động đã chọn; nhãn là phản hồi chỉ dẫn (instructive feedback), không phụ thuộc (Sutton và Barto 2018, Ch. 2, tr. 25). Vì vậy, khi chưa biết luật, tác tử chỉ biết hành động khác có tốt hơn không sau khi thử nó: học bằng thử và sai (trial-and-error); khi có luật hay mô hình phù hợp, tác tử có thể tính trước. Nếu cứ lặp lại một lựa chọn, X không gặp các thế cờ khác. Dữ liệu của Học tăng cường phụ thuộc thứ tự: X phải đánh ô 4 rồi mới gặp $q$. Thiếu nhãn chưa làm một bài toán thành học không giám sát: học không giám sát tìm cấu trúc trong dữ liệu có sẵn, còn Học tăng cường làm lớn tổng phần thưởng trên dữ liệu do chính nó sinh ra. (≈ 140 âm tiết)
- **Lý do:** thành phần 7 (tính chất) của tín hiệu học, bảng so sánh (NT30 loại 3). **Mục tiêu:** M2. **Liên kết:** ← ví dụ, phi ví dụ; → hệ thống thật.
- **Quyết định:** sửa cũ `L01-2-08` (thêm cột ví dụ ở $p$); hàng "dữ liệu" (độc lập hay phụ thuộc thứ tự) thay bằng hàng "hành động khác" theo nhận xét Codex vòng 1, ý "dữ liệu phụ thuộc thứ tự" vào ghi chú diễn giả; "phản hồi: có thể trễ".

#### `L01-2-11` So sánh: tác tử, môi trường, tín hiệu học trong ba hệ thống
- **Dữ liệu:** `data-buoc="ung-dung"`.
- **Mặt trang:**
  - bảng:

    | Hệ thống | Tác tử | Môi trường | Tín hiệu học |
    |---|---|---|---|
    | InstructGPT | mô hình ngôn ngữ | câu lệnh, bộ chấm | điểm được chấm |
    | TD-Gammon | chương trình backgammon | bàn cờ, xúc xắc, đối thủ | phần thưởng khi thắng |
    | AlphaGo | chương trình cờ vây | bàn cờ, đối thủ | nhãn, rồi phần thưởng |

- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả:** liên hệ thực tế của ba cụm (GC-RL-23, thành phần 9). InstructGPT: tác tử là mô hình ngôn ngữ chọn câu trả lời cho mỗi câu lệnh (Ouyang và cộng sự 2022, §3.5). TD-Gammon: xúc xắc và đối thủ làm luật của môi trường ngẫu nhiên (Sutton và Barto 2018, §16.1). AlphaGo trước hết học có giám sát để bắt chước nước đi của người, rồi học tăng cường qua tự chơi với phần thưởng $\pm1$ ở cuối ván (Silver và cộng sự 2016): hai dạng tín hiệu dùng nối tiếp. (≈ 110 âm tiết)
- **Lý do:** bảng liên hệ thực tế chung của mạch (NT-RL-19); nguồn ở ghi chú diễn giả và trang tài liệu. **Mục tiêu:** M1, M2, M7. **Liên kết:** ← so sánh; → câu hỏi.
- **Quyết định:** thêm.

#### `L01-2-12` Câu hỏi: tác tử hay môi trường
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** với robot, câu nào đúng?"
  - `ol` (A, B, C):
    - "Cảm biến thuộc tác tử."
    - "Luật đã biết thuộc tác tử."
    - "Cảm biến, luật thuộc môi trường."
  - "**Lời giải:** C: chỉ chọn lệnh, không chọn số đo, luật." (hiện dần)
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** hai phương án sai là hai nhầm lẫn Sutton và Barto (2018, §3.1, tr. 50) nêu rõ: coi tác tử là cả thân robot, và coi môi trường là phần tác tử chưa biết. Chương trình của robot không đổi tùy ý được điều cảm biến báo, nên cảm biến thuộc môi trường; cái tác tử nhận là quan sát $O_t$. Robot biết luật dịch chuyển mà vẫn không đổi được luật, nên luật thuộc môi trường. Câu tự kiểm tra 2 của ghi chú §2. (≈ 105 âm tiết)
- **Lý do:** "Câu hỏi:" duy nhất của mạch (NT33), trắc nghiệm trên hai nhầm lẫn có nguồn (NT-RL-19), đặt sau ý chính cuối của mạch. **Mục tiêu:** M1. **Liên kết:** ← hệ thống thật; → bài tập.
- **Quyết định:** thêm (thay câu "ai thuộc môi trường" của dàn ý: câu đó đã được trả lời ở phi ví dụ `L01-2-03`).

#### `L01-2-13` Bài tập: nhận dạng tín hiệu học
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - "Xếp mỗi tình huống vào một dạng học; nêu tín hiệu học."
  - `ol` (a, b, c, d):
    - "Ảnh ô sàn có nhãn sạch, bẩn; đoán nhãn ảnh mới."
    - "Ảnh ô sàn không nhãn; chia nhóm."
    - "X chơi với đối thủ lạ; nhận $1$ khi vừa thắng, $0$ nếu không."
    - "Sinh viên tự chọn cách học, cuối kỳ mới biết điểm tổng kết."
- **Số đếm:** xem mục 4; trần 60 (bài tập không có lời giải trên mặt trang).
- **Ghi chú diễn giả (NT-RL-10):** Bài tập 01.2 của ghi chú, kiểm năng lực phân biệt ba dạng tín hiệu học. Mạch này không có bài nào của `exercises.md`. Gợi ý: hỏi dữ liệu có sẵn trước hay do người học sinh ra, và tín hiệu có cho biết đầu ra đúng không. Câu (d) là Học tăng cường: điểm tổng kết là một số đánh giá đến sau cả chuỗi lựa chọn. (≈ 75 âm tiết)
- **Lý do:** trang "Bài tập: …" của mạch (NT-RL-14 b10). **Mục tiêu:** M2. **Liên kết:** ← câu hỏi; → tiêu đề mạch 3.
- **Quyết định:** thêm. Lệch NT-RL-14 b10 (đề của `exercises.md`): mạch 2 không có bài nào trong `exercises.md`, nên dùng bài của ghi chú.

### Mạch 3. Phần thưởng và lợi tức

`#/3`, `data-mach="khai-niem"`, 11 trang, 18 phút. Ghi chú `## 3.`, mục 3.1–3.2 (mục 3.3, Định nghĩa 01.10, không có trang riêng: $\sigma$ ở `L01-2-07`, luật một bước ở `L01-4-09`).

**Câu chuyện.** Vòng tương tác đã có $R_{t+1}$; mạch này nói nó là số thế nào: một số thực cho mỗi chuyển, do bài toán quy định, như mã hóa $(1,0,0)$ của Tic-tac-toe. Hai ván từ $p$ cùng có $R_1=0$, một ván thua và một ván thắng, nên phần thưởng một bước không phân biệt nước 1 với nước 4. Lợi tức cộng mọi phần thưởng sau bước $t$ tới hết lượt và phân biệt được hai ván. Hệ thức $G_t=R_{t+1}+G_{t+1}$ tính mọi lợi tức của một lượt đã ghi bằng cách đi ngược trên ván thắng; robot có chi phí di chuyển cho một dòng kết quả với phần thưởng âm, và cận $\lvert G_t\rvert\le LR_{\max}$ có lý do một dòng. Cùng nước 4, lợi tức có thể là $1$ hoặc $0$ tùy O, nên một con số của một ván chưa đủ để chọn nước.

**Cụm khái niệm (NT-RL-19).** Phần thưởng: `L01-3-01` (mở cụm, lớp `-l3`) → `-02` (định nghĩa) → `-03` (ví dụ, phi ví dụ) → `-04` (tính chất: phần thưởng trễ; lượt và $T$). Lợi tức: `-04` (nhu cầu, hai ván cùng $R_1$) → `-05` (định nghĩa, công thức (3.1) có nhãn số hạng) → `-06` (ví dụ, phi ví dụ; lợi tức là số ngẫu nhiên) → `-07` (tính chất: hệ thức truy hồi; ví dụ tính tay của mạch, NT23; cận). Liên hệ thực tế: `-08`. Câu hỏi: `-09`. Bài tập: `-10`. Từ ví dụ sang công thức: bảng tổng phần thưởng của hai ván (Ví dụ 01.4) thành (3.1); các đẳng thức $1=0+1$, $1=1+0$ thành (3.2).

#### `L01-3-00` Phần thưởng và lợi tức (điểm vào mạch 3)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-3"`.
- **Mặt trang:** `span.strand-number` "3."; h2 "Phần thưởng và lợi tức"; `p.strand-keys.strand-keys-list`: "phần thưởng của một chuyển do bài toán quy định" · "phần thưởng trễ" · "lợi tức, tổng phần thưởng tới hết lượt" · "hệ thức truy hồi của lợi tức" · "cận của lợi tức trên lượt hữu hạn".
- **Số đếm:** không tính (trang tiêu đề mạch).
- **Ghi chú diễn giả:** thừa hưởng: vòng tương tác với $R_{t+1}$ và dãy của ván X 4, O 1, X 6. Việc của mạch: nói phần thưởng là số thế nào, rồi dựng một con số cho cả phần ván sau mỗi nước. Đầu ra: lợi tức và hệ thức truy hồi, cùng nhận xét rằng lợi tức của cùng một nước thay đổi giữa các ván. (≈ 70 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← bài tập mạch 2; → `L01-3-01`.
- **Quyết định:** sửa trang tiêu đề mạch 3 cũ (cụm khóa mới).

#### `L01-3-01` Kết quả của ván ghi bằng con số nào
- **Dữ liệu:** `data-buoc="bai-toan"`.
- **Mặt trang:**
  - câu nối: "Hai nước cùng nhận $\tA{0}$; cần biết cách chấm mỗi chuyển."
  - hình: `vong-tuong-tac-don-deck-base.svg` + lớp `-l3` (hiện dần; mũi tên phần thưởng tô), rộng 640 px.
  - bảng (hiện dần; ba kết quả thẳng hàng với ba số của mã hóa $(1,0,0)$):

    | Kết quả cuối | thắng | hòa | thua |
    |---|---:|---:|---:|
    | phần thưởng | $\tA{1}$ | $\tA{0}$ | $\tA{0}$ |

  - "Chuyển khác nhận $\tA{0}$." (hiện dần)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** sau mỗi nước của X và nước trả lời của O, môi trường chấm chuyển vừa xảy ra bằng một số. Mã hóa $(1,0,0)$ ghi lần lượt phần thưởng của thắng, hòa, thua ở chuyển cuối; mọi chuyển khác nhận $0$. Mũi tên được tô là đường duy nhất qua đó tác tử biết mình làm tốt hay không. (≈ 70 âm tiết)
- **Lý do:** thành phần 1–2 của cụm phần thưởng; sơ đồ neo tô mũi tên phần thưởng; câu nối dùng hai ván cùng nhận $0$ của `L01-2-08`, bảng cho thấy mã hóa là quy định chấm điểm (nhận xét Codex mạch 3, mục 3.1). **Mục tiêu:** M2. **Liên kết:** ← tiêu đề mạch; → định nghĩa.
- **Quyết định:** thêm (deck cũ mở mạch phần thưởng bằng hình ván thắng, cũ `L01-3-01`).

#### `L01-3-02` Phần thưởng
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định nghĩa.** Phần thưởng (reward) $\tA{R_{t+1}}$: số môi trường trả sau $A_t$."
  - `ul` (3 mục):
    - "**một số thực,** độ lớn tối đa $R_{\max}$;"
    - "**mỗi chuyển một số;**"
    - "**do bài toán quy định.**"
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Định nghĩa 01.7. Phần thưởng chấm chuyển vừa xảy ra: nó gắn với chuyển (transition) từ bước $t$ sang bước $t+1$, vì vậy mang chỉ số $t+1$. Hằng số $R_{\max}$ chặn mọi phần thưởng: $\lvert R_{t+1}\rvert\le R_{\max}$; với mã hóa $(1,0,0)$, $R_{\max}=1$. Thuộc tính thứ ba: tác tử không đổi được phần thưởng; nó nối với mạch 2: luật của môi trường tính phần thưởng, nên phần thưởng thuộc môi trường, kể cả khi người thiết kế là người chọn cách tính. (≈ 90 âm tiết)
- **Lý do:** thành phần 3 (định nghĩa, thuộc tính thiết yếu). **Mục tiêu:** M2. **Liên kết:** ← mã hóa $(1,0,0)$; → ví dụ, phi ví dụ.
- **Quyết định:** sửa cũ `L01-3-02` (định nghĩa theo 8762df5, ba thuộc tính).

#### `L01-3-03` Phần thưởng: ví dụ và phi ví dụ
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - bảng:

    | Ví dụ | Phi ví dụ | Thuộc tính thiếu |
    |---|---|---|
    | ván thắng: $\tA{R_1}=0$, $\tA{R_2}=1$ | “ô 9 đúng” | một số thực |
    | robot: $\tA{-0{,}1}$ mỗi lần đi | điểm cả ván, không gắn chuyển | mỗi chuyển một số |

  - "$(1,0,0)$ gán kết quả vào chuyển cuối: phần thưởng trễ." (hiện dần)
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** ván X 4, O 1, X 6 cho $R_1=0$ ở chuyển đầu và $R_2=1$ ở chuyển cuối: mỗi chuyển một số, không phải cặp số. Robot có thể nhận $-0{,}1$ cho mỗi lần di chuyển và $+1$ khi hút được rác: phần thưởng có thể âm, bằng $0$ hoặc dương. Câu "nước đúng là ô 9" là một nhãn: nó chỉ dẫn nước đi, không chấm nước đã chọn, kể cả khi được mã hóa bằng số. Điểm tổng kết cả ván không gắn với chuyển nào; muốn dùng nó, ta gán nó vào một chuyển, như mã hóa $(1,0,0)$ gán kết quả vào chuyển cuối. Ở Tic-tac-toe, hậu quả của một nước chỉ hiện ra ở chuyển cuối: đó là phần thưởng trễ. (≈ 150 âm tiết)
- **Lý do:** thành phần 4–5 (ví dụ thứ hai khác ở dấu; mỗi phi ví dụ vi phạm đúng một thuộc tính, cột "Thuộc tính thiếu" ≤ 6 âm tiết); ví dụ ván cờ ghi từng chuyển một số, nhận xét phần thưởng trễ chuyển từ `L01-3-04` về đây (nhận xét Codex mạch 3, mục 3.1, 3.2). **Mục tiêu:** M2. **Liên kết:** ← định nghĩa; → hai ván cùng $R_1$.
- **Quyết định:** thêm. Vòng sửa 2: đổi cột, thêm dòng phần thưởng trễ.

#### `L01-3-04` Một phần thưởng không phân biệt nước 1 với nước 4
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - hình: `figure.trace-stack` `delayed-reward-deck-base.svg` (vẽ mới; hai hàng chung cột thời gian $0,1,2$, cùng xuất phát từ bàn $p$; hàng trên: mũi tên "X 4, O 1" mang $\tA{R_1}=0$ tới $q$; hàng dưới: mũi tên "X 1, O 9" mang $\tA{R_1}=0$; hai nhãn $\tA{R_1}=0$ căn thẳng trong một đường bao chung; ngoặc "một chuyển" dưới mũi tên đầu) + `-l1` (hiện dần; hàng trên: mũi tên "X 6" mang $\tA{R_2}=1$ tới bàn thắng, tô hàng 4–5–6 và đánh dấu quân X ở ô 4; hàng dưới: bàn thua, tô hàng 7–8–9) + `-l2` (hiện dần; mốc "$T=2$" ở hàng trên, "$T=1$" ở hàng dưới, phần phải hàng dưới để trống), rộng 900 px.
  - câu nối: "Hai nước khác nhau, cùng $\tA{R_1}=0$."
  - "Lượt (episode): tới khi kết thúc ở $T$, tối đa $L$ chuyển." (hiện dần, cùng lớp `-l2`)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Định nghĩa 01.7, phần lượt và thời điểm kết thúc. Một chuyển được đếm theo hành động của X, gồm cả nước trả lời của O nếu có. Ván thắng có $T=2$, ván thua có $T=1$; trong Tic-tac-toe $L=5$, vì X đi nhiều nhất năm nước. Lượt dừng khi có sự kiện kết thúc do luật quy định, hoặc bị cắt sau $L$ hành động (truncation). Hai ván cùng có $R_1=0$, dù nước 4 đã mở hàng 4–5–6 còn nước 1 để O thắng. Quân X ở ô 4 nằm trong hàng thắng: lần ngược từ kết quả về nước đã nhận $0$ là câu hỏi ghi nhận công của một nước. Ở bài toán khác, phản hồi trễ vẫn có thể đi kèm phần thưởng trung gian khác $0$, như robot mất $0{,}1$ mỗi lần đi. (≈ 170 âm tiết)
- **Lý do:** khái niệm lượt trên hình hai ván, nhu cầu của cụm lợi tức trên cùng hình (NT30); hình làm rõ cùng thế xuất phát, cách đếm một chuyển, hai thời điểm kết thúc, quân X ở ô 4 trong hàng thắng (nhận xét Codex mạch 3, mục 3.2, 5); dòng "Lượt" giữ ở đây vì (3.1) cần $T$ ngay trang sau. **Mục tiêu:** M2, M3. **Liên kết:** ← ví dụ, phi ví dụ; → định nghĩa lợi tức.
- **Quyết định:** sửa cũ `L01-3-03` (hình phần thưởng trễ, nay có cả ván thua). Vòng sửa 2: hình vẽ lại theo ba lớp; dòng phần thưởng trễ sang `L01-3-03`.

#### `L01-3-05` Lợi tức
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - hình: `delayed-reward-deck-l3.svg` (hai hàng của `L01-3-04` thu gọn thành mốc và mũi tên; hàng trên: ngoặc dưới cả hai chuyển, "$\tB{G_0}=0+1=1$"; hàng dưới: ngoặc dưới chuyển duy nhất, "$\tB{G_0}=0$"; màu `\tA` cho phần thưởng, `\tB` cho lợi tức), rộng 760 px (vẽ mới).
  - "**Định nghĩa.** Lợi tức (return) từ bước $t$:" (hiện dần)
  - hiển thị (hiện dần): $$\tB{G_t}=\underbrace{\tA{R_{t+1}}}_{(1)}+\underbrace{\tA{R_{t+2}}+\dots+\tA{R_T}}_{(2)},\qquad \tB{G_T}=0.$$
  - chú giải: "(1) ngay sau · (2) tới hết lượt"
  - "**Trực quan.** Hai ván cùng nhận $\tA{0}$ đầu, khác lợi tức." (hiện dần)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Định nghĩa 01.8, công thức (3.1), với $t=0,1,\dots,T$; số hạng (1) là phần thưởng ngay sau hành động $A_t$. Tại $t=T$, tổng không có số hạng nào nên $G_T=0$. Hình là dòng thế số của định nghĩa: ở ván thắng, $G_0=0+1=1$; ở ván thua, $G_0=0$. Hai ván có cùng $R_1=0$ nhưng khác $G_0$, nên lợi tức phân biệt được nước 4 với nước 1 trên hai ván này. (≈ 95 âm tiết)
- **Lý do:** thành phần 3 của cụm lợi tức; tổng của cả hai ván hiện trước định nghĩa, khép lại vấn đề của `L01-3-04` (nhận xét Codex mạch 3, mục 3.2, ưu tiên 1); công thức có nhãn số hạng, chú giải, dòng thế số (trên hình) và "Trực quan." (NT31). **Mục tiêu:** M3. **Liên kết:** ← hai ván cùng $R_1$; → ví dụ, phi ví dụ.
- **Quyết định:** sửa cũ `L01-3-04` (bỏ chiết khấu, theo GC-RL-22). Vòng sửa 2: thêm hình hai tổng, đổi dòng trực quan.

#### `L01-3-06` Lợi tức: ví dụ và phi ví dụ
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - hình: `figure.trace-stack` `truc-loi-tuc-deck-base.svg` (vẽ mới; ván thắng trên trục ba mốc $0,1,2$, hai mũi tên mang $\tA{0}$ và $\tA{1}$; dưới trục ba ngoặc: từ mốc 0 bao hai mũi tên, "$\tB{1}$"; từ mốc 1 bao mũi tên cuối, "$\tB{1}$", nhãn "chuyển cuối: R = G"; tại mốc 2 không còn mũi tên, "$\tB{0}$") + `-l1` (hiện dần, phi ví dụ; tại mốc 0 chỉ khoanh $\tA{0}$ đầu, nhãn "thiếu thưởng cuối") + `-l2` (hiện cùng lời giải; vạch đứng tại mốc 2, hai phần thưởng bên trái tô mờ, nhãn "đã nhận trước"), rộng 820 px.
  - hộp (hiện sau lớp `-l1`): "**Câu hỏi:** ở ván thắng, $\tA{R_1}+\tA{R_2}$ có phải $\tB{G_2}$?"
  - "**Lời giải:** không. Sau mốc 2 không còn thưởng nên $\tB{G_2}=0$." (hiện dần)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** lợi tức có hai điều: gồm mọi phần thưởng sau bước $t$, mỗi phần thưởng trọng số $1$; và tính trên một lượt cụ thể. Đứng ở mốc nào thì cộng các mũi tên bên phải mốc đó. $R_1$ đứng riêng bỏ mất phần thưởng $R_2=1$ của ván thắng. Ở chuyển cuối, phần thưởng đứng riêng vẫn bằng lợi tức, $G_1=R_2$, vì không còn phần thưởng nào khác. Câu hỏi là câu tự kiểm tra 3 của ghi chú §3: lượt đã kết thúc ở bước 2, sau đó không còn phần thưởng nào. Tổng cộng dồn từ đầu lượt là $G_0-G_t$ (Bài tập 01.4), không phải $G_t$. (≈ 135 âm tiết)
- **Lý do:** thành phần 4–5 của cụm lợi tức trên một trục thời gian dùng chung thay bảng chữ (NT30); "Câu hỏi:" duy nhất của mạch (NT33) thay hàng phi ví dụ về tổng quá khứ, lời giải trên mặt trang (nhận xét Codex mạch 3, mục 3.3, 4). **Mục tiêu:** M3. **Liên kết:** ← định nghĩa; → hệ thức truy hồi.
- **Quyết định:** thêm. Vòng sửa 2: bảng thành trục thời gian; câu hỏi của cũ `L01-3-09` về đây.

#### `L01-3-07` Ví dụ: tính lợi tức ngược bằng hệ thức truy hồi
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - "**Mệnh đề.** Lượt kết thúc tại $T$:"
  - hiển thị: $$\tB{G_t}=\tA{R_{t+1}}+\underbrace{\tA{R_{t+2}}+\dots+\tA{R_T}}_{\tB{G_{t+1}}}$$
  - hiển thị (hiện dần): $$\tB{G_t}=\tA{R_{t+1}}+\tB{G_{t+1}},\quad 0\le t<T,\qquad \tB{G_T}=0.$$
  - "**Chứng minh.** Phần sau số hạng đầu là $\tB{G_{t+1}}$."
  - bảng, ván X 4, O 1, X 6 (mỗi hàng hiện dần, từ trên xuống; số $\tB{G_{t+1}}$ lấy từ hàng trên được tô):

    | $t$ | $\tA{R_{t+1}}$ | $\tB{G_t}$ |
    |---:|---:|---:|
    | $2$ | hết lượt | $0$ |
    | $1$ | $1$ | $1+0=1$ |
    | $0$ | $0$ | $0+1=1$ |

  - "**Trực quan.** Ván đi xuôi, lợi tức tính ngược từ cuối." (hiện dần)
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Mệnh đề 01.9, công thức (3.2): tách số hạng $R_{t+1}$ khỏi tổng (3.1), phần còn lại là $G_{t+1}$; hệ thức đúng trên từng lượt, với mọi phần thưởng và mọi luật. Trên ván thắng, đi từ cuối lượt về: $G_2=0$, rồi $G_1=R_2+G_2=1$, rồi $G_0=R_1+G_1=1$; cộng trực tiếp theo (3.1) cũng ra $0+1=1$. Mỗi hàng dùng kết quả của hàng ngay trên. (≈ 105 âm tiết)
- **Lý do:** tính chất của lợi tức (hệ thức truy hồi, chứng minh nhìn thấy qua dấu ngoặc, miền $0\le t<T$) có trang riêng (NT-RL-19); ví dụ tính tay duy nhất của mạch trên ván cờ chung (NT23, TB25); bảng hiện từ trên xuống, có hàng kết thúc, theo đúng thứ tự phụ thuộc (nhận xét Codex toàn bài vòng 2; mạch 3, mục 3.4); robot và cận sang `L01-3-09`, `L01-3-08`. **Mục tiêu:** M3. **Liên kết:** ← lợi tức của hai ván; → cận.
- **Quyết định:** sửa cũ `L01-3-05`, `L01-3-06`. Vòng sửa 1: bảng tính chuyển từ robot sang ván X 4, O 1, X 6. Vòng sửa 2: dấu ngoặc cho chứng minh, hàng kết thúc, thứ tự từ trên xuống; tách cận sang trang sau.

#### `L01-3-08` Cận của lợi tức trên lượt hữu hạn
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - hình: `can-loi-tuc-deck.svg` (vẽ mới; dải năm ô là giới hạn số chuyển; hai ô đầu viền đậm ghi $\tA{0}$, $\tA{1}$; ba ô sau tô mờ, nhãn chung "giới hạn"; một ngoặc bao hai ô đầu "$T=2$", nhãn "ván từ $p$"; một ngoặc bao cả năm ô "$L=5$", nhãn "X đi tối đa 5"; sửa nhãn), rộng 640 px.
  - "Mỗi phần thưởng có độ lớn $\le R_{\max}$; ở cờ $R_{\max}=1$."
  - hiển thị: $$\lvert \tB{G_t}\rvert\le (T-t)\,R_{\max}\le L\,R_{\max}$$
  - hiển thị (hiện dần): $$\lvert \tB{G_0}\rvert=1\le 2\cdot 1\le 5\cdot 1$$
  - "Độ lớn của tổng không vượt tổng các độ lớn." (hiện dần)
  - "Cận này cần số chuyển có giới hạn." (hiện dần)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** từ bước $t$ còn $T-t\le L$ phần thưởng, mỗi phần thưởng có độ lớn không quá $R_{\max}$; vì phần thưởng có thể âm, ta chặn độ lớn của tổng bằng tổng các độ lớn. Ván thắng có $T=2$; trong Tic-tac-toe X đi nhiều nhất năm nước nên $L=5$; mã hóa $(1,0,0)$ cho $R_{\max}=1$. Với robot, $\lvert G_0\rvert\le4\cdot1=4$, và $G_0=0{,}7$ nằm trong cận đó. Cận có thể lớn hơn nhiều so với lợi tức thực nhận. Nếu bỏ giới hạn số chuyển, lập luận này không cho một cận hữu hạn chung. (≈ 120 âm tiết)
- **Lý do:** cận có trang riêng để tách hai lần tiếp nhận kiến thức; dải ô phân biệt độ dài thực tế với giới hạn chung; dòng thế số trên ván thắng; câu cuối là căn cứ cho hệ quả H1 (nhận xét Codex mạch 3, mục 3.4, 4, 5). **Mục tiêu:** M3. **Liên kết:** ← hệ thức truy hồi; → hệ thống thật.
- **Quyết định:** vòng sửa 2: tách từ `L01-3-07`; vị trí giải phóng nhờ chuyển câu hỏi của cũ `L01-3-09` về `L01-3-06`.

#### `L01-3-09` So sánh: phần thưởng và lợi tức
- **Dữ liệu:** `data-buoc="ung-dung"`.
- **Mặt trang:**
  - bảng:

    | Hệ thống | Phần thưởng | Lợi tức của một lượt |
    |---|---|---|
    | Atari (DQN) | thay đổi điểm | điểm cuối trừ điểm đầu |
    | Quảng cáo | bấm nhận $\tA{1}$, còn lại $\tA{0}$ | số lần bấm |
    | TD-Gammon | thắng nhận $\tA{1}$, còn lại $\tA{0}$ | $\tB{1}$ khi thắng, $\tB{0}$ nếu không |
    | Robot | $\tA{-0{,}1}$ mỗi lần đi, $\tA{1}$ khi hút | đi 3 lần, hút: $\tB{1-3\cdot0{,}1}$ |

  - hình (hiện dần): `cung-nuoc-4-deck.svg` (vẽ mới; từ bàn $p$ hai nhánh cùng nước X 4: "O 1, X 6" tới bàn thắng, $\tB{G_0}=1$; "O 9" tới bàn thua, $\tB{G_0}=0$), rộng 520 px.
  - "Một ván chưa đủ để đánh giá nước 4." (hiện dần)
- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả:** liên hệ thực tế của hai cụm. DQN huấn luyện với phần thưởng cắt theo dấu, còn khi đánh giá dùng thay đổi điểm số gốc giữa hai bước (Mnih và cộng sự 2015, Methods); tổng các thay đổi bằng điểm cuối trừ điểm đầu. Quảng cáo cá nhân hóa: mục tiêu là tổng số lần bấm qua nhiều lần ghé, tức lợi tức, không phải tỉ lệ bấm ở một lần (Sutton và Barto 2018, §16.7). TD-Gammon dùng phần thưởng $1$ ở bước thắng, như mã hóa $(1,0,0)$ (§16.1). Robot của Ví dụ 01.5 đi ba lần, mỗi lần mất $0{,}1$, rồi hút được rác: $G_0=1-3\cdot0{,}1=0{,}7$. Có bài toán phần thưởng xuất hiện ở nhiều chuyển, có bài toán phải chờ đến cuối lượt. Vì nước của O ngẫu nhiên, cùng nước 4 ở $p$ có ván cho $G_0=1$ và có ván cho $G_0=0$: lợi tức là số ngẫu nhiên, chưa đủ để đánh giá một nước phải chọn trước. (≈ 190 âm tiết)
- **Lý do:** bảng liên hệ thực tế chung của mạch (NT-RL-19); ô Atari nêu điều kiện đánh giá, ô phần thưởng ghi đủ cả hai trường hợp, thêm hàng robot (nhận xét Codex mạch 3, mục 3.4, 3.5); hình hai nhánh cùng nước 4 là đầu ra cho mạch 4 (mục 3.3, 4). **Mục tiêu:** M3, M7. **Liên kết:** ← cận; → bài tập.
- **Quyết định:** thêm. Vòng sửa 2: chuyển từ `L01-3-08`; thêm hàng robot và hình hai nhánh.

#### `L01-3-10` Bài tập: lợi tức trên dãy bốn ô có ghế
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - "Đi không tốn; va ghế nhận $-1$: dãy $(0,-1,0,1)$, $T=4$."
  - `ol` (a, b):
    - "Tính ngược các lợi tức; kiểm tra lợi tức đầu lượt bằng tổng."
    - "Trong các bước $0,1,2,3$, bước nào có lợi tức nhỏ hơn phần thưởng cuối, vì sao?"
- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả (NT-RL-10):** Bài tập 01.3 của ghi chú, kiểm năng lực giải thích lợi tức của một lượt. Mạch này không có bài nào của `exercises.md`. Gợi ý: $G_t$ cộng các phần thưởng có chỉ số từ $t+1$ đến $T$. Kết quả: $G_0=G_1=0$ vì còn chứa $R_2=-1$; $G_2=G_3=1$. (≈ 60 âm tiết)
- **Lý do:** trang "Bài tập: …" của mạch (NT-RL-14 b10); câu (b) giữ miền xét $t=0,1,2,3$ của Bài tập 01.3 (nhận xét Codex mạch 3, mục 3.5). **Mục tiêu:** M3. **Liên kết:** ← hệ thống thật; → tiêu đề mạch 4.
- **Quyết định:** thêm. Lệch NT-RL-14 b10 như mạch 2.

### Mạch 4. Chính sách, hàm giá trị và mô hình

`#/4`, `data-mach="khai-niem"`, 16 trang, 28 phút. Ghi chú `## 4.`

**Câu chuyện.** Lợi tức chỉ biết sau ván, còn X phải chọn nước trước; một chính sách cho xác suất chọn mỗi nước hợp lệ ở mọi thế cờ, và chính sách tất định là trường hợp mỗi thế cờ có một xác suất bằng $1$; $\pi_w$ tất định ở $q$ nhưng chọn đều ở $p$, nên phải kiểm ở mọi trạng thái. Khi chính sách cố định, mọi diễn biến từ $q$ liệt kê được: $\pi_u$ cho kỳ vọng lợi tức $\tfrac12$, $\pi_w$ và $\pi_d$ cho $1$; con số đó là giá trị, gắn với chính sách và đo lợi tức. Muốn tính trước bốn kỳ vọng ở $p$, X liệt kê ba nước trả lời của O sau mỗi nước, nên cần luật chơi và cách chơi $\sigma$ của O, tức một mô hình; dùng mô hình để chọn nước là lập kế hoạch. Mô hình sai $\hat\sigma$ cho bốn kỳ vọng bằng nhau, và với quy tắc chọn ô nhỏ khi bằng nhau, đưa X tới ô 1, trong khi ô 9 tốt nhất: mô hình sai có thể đổi nước tốt nhất.

**Cụm khái niệm (NT-RL-19).** Chính sách: `L01-4-01` (mở cụm, lớp `-l5`) → `-02` (định nghĩa) → `-03` (ví dụ, phi ví dụ) → `-04` (phân loại: tất định là trường hợp con; vì sao cần dạng ngẫu nhiên). Hàm giá trị: `-05` (mở cụm, lớp `-l6`) → `-06` (định nghĩa, công thức (4.1) có nhãn số hạng) → `-07` (ví dụ tính tay của mạch, NT23) → `-08` (ví dụ, phi ví dụ; tính chất xác suất thắng). Mô hình: `-09` (mở cụm, hình bốn kỳ vọng ở $p$) → `-10` (định nghĩa, cùng lập kế hoạch) → `-11` (ví dụ, phi ví dụ) → `-12` (tính chất: mô hình sai). Liên hệ thực tế: `-13` (cả có mô hình và phi mô hình). Câu hỏi: `-14`. Bài tập: `-15`. Từ công thức sang ví dụ: (4.1) ở `-06` với dòng thế số $\tD{v_{\pi_w}}(q)=1$, rồi ba dòng kỳ vọng của `-07` áp (4.1) cho ba chính sách.

#### `L01-4-00` Chính sách, hàm giá trị và mô hình (điểm vào mạch 4)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-4"`.
- **Mặt trang:** `span.strand-number` "4."; h2 "Chính sách, hàm giá trị và mô hình"; `p.strand-keys.strand-keys-list`: "chính sách như phân phối trên hành động hợp lệ" · "chính sách tất định, trường hợp con của chính sách ngẫu nhiên" · "giá trị, kỳ vọng của lợi tức dưới một chính sách" · "mô hình dự báo phản hồi một bước" · "lập kế hoạch và hậu quả của mô hình sai".
- **Số đếm:** không tính (trang tiêu đề mạch).
- **Ghi chú diễn giả:** thừa hưởng: lợi tức của một ván, và nhận xét rằng cùng nước 4 cho lợi tức $1$ hoặc $0$ tùy O. Việc của mạch: dựng quy tắc chọn nước ở mọi thế cờ, con số đánh giá một thế cờ khi quy tắc đã cố định, và bản dự báo môi trường mà phép đánh giá cần. Đầu ra: ba thành phần trong khối tác tử của sơ đồ. (≈ 75 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← bài tập mạch 3; → `L01-4-01`.
- **Quyết định:** sửa trang tiêu đề mạch 4 cũ (cụm khóa mới; thêm chính sách tất định theo yêu cầu của tác giả).

#### `L01-4-01` Quy tắc chọn nước ở mọi thế cờ
- **Dữ liệu:** `data-buoc="bai-toan"`.
- **Mặt trang:**
  - câu nối: "Lợi tức biết sau ván; nước phải chọn trước."
  - hình: cột trái, `vong-tuong-tac-don-deck-l5.svg` (sơ đồ neo rút gọn, chỉ khối tác tử với ô chính sách tô; rộng 380 px) trên `ban-co-q-deck.svg` (vẽ mới; bàn $q$ thu gọn, hàng 4–5–6 nét liền "ô 6 thắng", đường 7–8–9 nét đứt "ô 9 chặn"; rộng 220 px).
  - bảng (cột phải; xác suất chọn ở $q$):

    | Quy tắc | Cách chọn | ô 6 | ô 9 |
    |---|---|---:|---:|
    | $\tC{\pi_u}$ | đều mọi ô trống | $\tfrac12$ | $\tfrac12$ |
    | $\tC{\pi_w}$ | đều nước thắng, không thì đều | $1$ | $0$ |
    | $\tC{\pi_d}$ | thắng, chặn; ô nhỏ trước | $1$ | $0$ |

- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Ví dụ 01.6. Thế cờ $q$ là $p$ sau X 4, O 1: X ở ô 3, 4, 5; O ở ô 1, 2, 7, 8; trống ô 6, 9. Ba quy tắc xác định ở mọi thế cờ đến phiên X: $\pi_u$ chọn đều trên ô trống; $\pi_w$ chọn đều giữa các nước thắng ngay nếu có, nếu không thì chọn đều; $\pi_d$ thắng ngay nếu được, nếu không thì chặn, nếu không nữa thì đánh ô số nhỏ nhất. Khi nhiều ô cùng thỏa một quy tắc, $\pi_d$ chọn ô số nhỏ nhất. Ở $p$, $\pi_u$ và $\pi_w$ chọn mỗi ô với xác suất $\tfrac14$, $\pi_d$ chặn ô 9. (≈ 145 âm tiết)
- **Lý do:** thành phần 1–2 của cụm chính sách; sơ đồ neo tô ô chính sách; bảng là ba ví dụ dẫn với số; mô tả $\pi_w$ và luật phá hòa của $\pi_d$ đủ để sinh viên tự lập hàng ở $p$ (nhận xét Codex vòng 1, điều chỉnh 5); bàn $q$ thu gọn cho thấy vì sao ô 6 thắng, ô 9 chặn; cột "Cách chọn" tách khỏi tên (toàn bài vòng 2; mạch 4, mục 4.1). **Mục tiêu:** M4. **Liên kết:** ← tiêu đề mạch; → định nghĩa.
- **Quyết định:** sửa cũ `L01-4-01` (bỏ chính sách ε-tham lam theo GC-RL-22).

#### `L01-4-02` Chính sách
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định nghĩa.** Chính sách (policy) $\tC{\pi}$: gán mỗi trạng thái chưa kết thúc $s$ một phân phối trên $\mathcal A(s)$."
  - hiển thị: $$\tC{\pi}(a\mid s)\ge 0\ \ \forall a\in\mathcal A(s),\qquad \sum_{a\in\mathcal A(s)}\tC{\pi}(a\mid s)=1.$$
  - `ul`:
    - "**xác định từ trạng thái**, ở mọi trạng thái;"
    - "**chỉ trên hành động hợp lệ;**"
    - "**không âm, tổng bằng 1.**"
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Định nghĩa 01.11. Tác tử theo $\pi$ nếu ở mỗi bước, khi $S_t=s$, nó chọn $A_t=a$ với xác suất $\pi(a\mid s)$. Dạng tổng quát này còn gọi là chính sách ngẫu nhiên (stochastic policy). Ở $q$, bảng của $\pi_u$ là $\tfrac12,\tfrac12$, của $\pi_w$ là $1,0$: cả hai chỉ dùng ô 6 và ô 9, không âm, tổng bằng $1$. (≈ 85 âm tiết)
- **Lý do:** thành phần 3 (định nghĩa, ba thuộc tính thiết yếu). **Mục tiêu:** M4. **Liên kết:** ← ba quy tắc ở $q$; → ví dụ, phi ví dụ.
- **Quyết định:** sửa cũ `L01-4-02`.

#### `L01-4-03` Chính sách: ví dụ và phi ví dụ
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - bảng:

    | Quy tắc ở $q$ | Hợp lệ ở $q$? | Vi phạm |
    |---|---|---|
    | $\tC{\pi_u}$: $\tfrac12$, $\tfrac12$; $\tC{\pi_w}$: $1$, $0$ | có | — |
    | “đánh ô 5” | không | ô 5 đã có quân |
    | ô 6: $0{,}6$; ô 9: $0{,}6$ | không | tổng 1,2 |
    | “ô O định đánh” | không | chưa biết ý định O |

- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** ô 5 đã có quân X nên nước đó không hợp lệ. Bảng $0{,}6$ và $0{,}6$ có tổng $1{,}2$; bảng $\tfrac12$ và $\tfrac13$ có tổng $\tfrac56$, cùng vi phạm. Nước O sẽ đánh không suy ra được từ thế cờ. $\pi_w$ dồn hết xác suất ở $q$ vào một nước mà vẫn là chính sách. Quy tắc của robot theo quan sát cũng là chính sách, vì quan sát là hàm của trạng thái; ví dụ thứ hai khác ở môi trường và ở chỗ chỉ dùng quan sát. (≈ 110 âm tiết)
- **Lý do:** thành phần 4–5 (NT-RL-19, bảng). **Mục tiêu:** M4. **Liên kết:** ← định nghĩa; → tất định.
- **Quyết định:** thêm.

#### `L01-4-04` Chính sách ngẫu nhiên và chính sách tất định
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định nghĩa.** Chính sách tất định (deterministic policy): mỗi trạng thái một hành động hợp lệ $\tC{\pi}(s)$, ứng với"
  - hiển thị: $$\tC{\pi}(a\mid s)=\begin{cases}1, & a=\tC{\pi}(s),\\ 0, & a\ne\tC{\pi}(s).\end{cases}$$
  - hình: `figure.trace-stack`, rộng 760 px (sửa thứ tự lớp): `chinh-sach-hai-the-co-deck-l2.svg` (vẽ mới; trước tiên chỉ hai hàng của $\tC{\pi_w}$ và $\tC{\pi_d}$ ở $q$, cùng $1$, $0$) → `-l1` (hiện dần; hai hàng ở $p$: $\tC{\pi_w}$ bốn ô $\tfrac14$, $\tC{\pi_d}$ ô 9 bằng $1$, nhãn "không thắng: chặn ô 9" ở hàng $\tC{\pi_d}$, "không có nước thắng" ở hàng $\tC{\pi_w}$; ô $\tfrac14$ tô; sửa nhãn) → `-base` (hiện dần; tập tất định trong tập ngẫu nhiên; $\tC{\pi_d}$ bên trong, $\tC{\pi_u}$, $\tC{\pi_w}$ bên ngoài).
  - "$\tC{\pi_w}$ tất định ở $q$, nhưng không ở $p$." (hiện dần)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Định nghĩa 01.12. Mọi chính sách tất định là chính sách ngẫu nhiên; một chính sách ngẫu nhiên là tất định khi và chỉ khi ở mỗi trạng thái nó có một xác suất bằng $1$. $\pi_d(q)=6$, $\pi_d(p)=9$. $\pi_w$ tất định ở $q$ nhưng chọn đều ở $p$, nên không tất định. Dạng ngẫu nhiên cần cho thăm dò và cho mô tả $\sigma$ của O. Thăm dò (exploration): chính sách luôn đánh ô 1 ở $p$ không bao giờ thấy $q$. Trong Tic-tac-toe với $\sigma$ cố định luôn có một chính sách tất định tốt nhất; ở oẳn tù tì, chọn đều cho kỳ vọng $0$ trước mọi đối thủ, còn chính sách tất định bị khắc chế và nhận $-1$. (≈ 145 âm tiết)
- **Lý do:** phân loại của cụm chính sách (NT-RL-19), theo yêu cầu của tác giả: chính sách tất định là trường hợp con của chính sách ngẫu nhiên. Cùng quy tắc ở hai trạng thái $p$, $q$ cho thấy tính tất định là điều kiện trên mọi trạng thái (nhận xét Codex vòng 1, điều chỉnh 5); bằng chứng hai bảng hiện trước, hình tập lồng nhau sau, câu kết không còn đọc thành "chỉ ở $q$" (mạch 4, mục 4.1; toàn bài vòng 2); "dạng ngẫu nhiên cần cho thăm dò và cho mô tả $\sigma$" vào ghi chú diễn giả. **Mục tiêu:** M4. **Liên kết:** ← ví dụ, phi ví dụ; → giá trị.
- **Quyết định:** thêm.

#### `L01-4-05` Thế cờ $q$ tốt đến đâu cho X
- **Dữ liệu:** `data-buoc="bai-toan"`.
- **Mặt trang:**
  - câu nối: "Cùng thế cờ $q$, các chính sách cho xác suất thắng khác nhau."
  - hình: `vong-tuong-tac-don-deck-l6.svg` (sơ đồ neo rút gọn, ô giá trị tô; cạnh khối tác tử hai kết quả của một ván từ $q$: $\tB{1}$, $\tB{0}$), rộng 640 px (vẽ mới).
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** trước khi X chọn ở $q$, ta muốn một con số cho biết $q$ tốt đến đâu, khi ván chưa diễn ra. Một ván cho một lợi tức, nhưng ván sau có thể khác. Khi chính sách của X đã cố định, mọi diễn biến từ $q$ có xác suất xác định, nên kỳ vọng của lợi tức là con số cần tìm. Ô được tô là ô giá trị trong khối tác tử. (≈ 80 âm tiết)
- **Lý do:** thành phần 1–2 của cụm hàm giá trị; câu nối nêu lý do cần tổng hợp nhiều diễn biến, không nêu cách tính (nhận xét Codex mạch 4, mục 4.2). **Mục tiêu:** M5. **Liên kết:** ← chính sách; → định nghĩa.
- **Quyết định:** thêm.

#### `L01-4-06` Hàm giá trị
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định nghĩa.** Giá trị (value) của $s$ dưới $\tC{\pi}$:"
  - hiển thị: $$\tD{v_\pi}(s)=\underbrace{\mathbb E_{\tC{\pi}}}_{(1)}\big[\,\underbrace{\tB{G_t}}_{(2)}\;\big|\;\underbrace{S_t=s}_{(3)}\,\big].$$
  - chú giải: "(1) trung bình theo xác suất · (2) lợi tức · (3) điểm đầu"
  - "**Ví dụ.** $\tD{v_{\pi_w}}(q)=1$: luôn thắng." (hiện dần)
  - "**Trực quan.** Lợi tức kỳ vọng khi X theo $\tC{\pi}$, luật cố định." (hiện dần)
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Định nghĩa 01.13, công thức (4.1); kỳ vọng lấy theo chính sách với luật của môi trường cố định. Hàm giá trị (value function) là ánh xạ $s\mapsto v_\pi(s)$. Vế phải chỉ phụ thuộc $s$, vì khi biết $S_t$ thì phân phối của diễn biến không phụ thuộc $t$ hay phần lịch sử trước đó. Trạng thái kết thúc có giá trị $0$. Hai thuộc tính: gắn với một chính sách, và đo lợi tức, không đo phần thưởng một bước. Trên lượt hữu hạn, liệt kê mọi diễn biến, nhân xác suất với lợi tức rồi cộng; kỳ vọng tồn tại vì $\lvert G_t\rvert\le LR_{\max}$. Lợi tức $G_t$ tính từ bước đang xét. Dưới $\pi_w$, X luôn đánh ô 6 và thắng: chỉ có một diễn biến từ $q$, nên kỳ vọng bằng lợi tức của diễn biến đó; trang sau tính trường hợp có hai diễn biến. (≈ 140 âm tiết)
- **Lý do:** thành phần 3 của cụm giá trị, đặt ngay sau nhu cầu; chú giải (1) nói thao tác của $\mathbb E$, dòng trực quan nêu nguồn xác suất là chính sách và luật của môi trường (nhận xét Codex mạch 4, mục 4.2, 1.3); nhãn "Thế số:" đổi thành nhãn được phép "Ví dụ."; điều kiện (3) gạch dưới như ở `L01-1-02`; theo bảng khái niệm 1.6 và NT-RL-19 (nhận xét Codex vòng 1, điều chỉnh 8); công thức chính có nhãn số hạng, chú giải, dòng thế số, "Trực quan." (NT31). Dòng thế số dùng $\pi_w$, có một diễn biến, để không lấy trước phép tính của trang ví dụ; "Trực quan" dùng "kỳ vọng" (cổng NT, quyết định G1). **Mục tiêu:** M5. **Liên kết:** ← nhu cầu; → ví dụ tính tay.
- **Quyết định:** sửa cũ `L01-4-03`; vòng sửa 1: đổi chỗ với trang ví dụ.

#### `L01-4-07` Ví dụ: giá trị của $q$ dưới ba chính sách
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - hình: `figure.trace-stack` `cay-mot-muc-q-deck-base.svg` (cây, $\tA{R}$, $\tB{G}$; lá $1$, $0$ giữ nguyên) + ba lớp thay nhau, mỗi lớp hiện cùng dòng tính của nó và tô dòng đó: `-l1` ($\tfrac12$, $\tfrac12$ trên hai nhánh, cho $\tC{\pi_u}$), `-l2` ($1$, $0$; nhánh hòa mờ; cho $\tC{\pi_w}$), `-l3` ($1$, $0$; cho $\tC{\pi_d}$), rộng 560 px (vẽ thêm `-l2`, `-l3`).
  - "X 6: thắng, $\tB{G}=1$. X 9: O đánh ô 6, hòa, $\tB{G}=0$."
  - "Cây nhỏ nên liệt kê được; cây lớn phải ước lượng." (hiện dần, sau dòng cuối)
  - hiển thị (hiện dần): $$\begin{aligned}\tC{\pi_u}:&\quad \tfrac12\cdot1+\tfrac12\cdot0=\tfrac12,\\ \tC{\pi_w}:&\quad 1\cdot1+0\cdot0=1,\\ \tC{\pi_d}:&\quad 1\cdot1+0\cdot0=1.\end{aligned}$$
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Ví dụ 01.7. Từ $q$, ván kết thúc ngay sau nước của X hoặc sau nước trả lời của O, nên cây có hai nhánh. Mỗi dòng nhân xác suất chọn nhánh với lợi tức của nhánh rồi cộng, đúng như (4.1). Cùng thế cờ $q$ cho ba con số, và hai con số khác nhau, vì $\pi_u$ bỏ lỡ nước thắng với xác suất $\tfrac12$. (≈ 90 âm tiết)
- **Lý do:** ví dụ tính tay duy nhất của mạch (NT23), sau định nghĩa theo bảng khái niệm 1.6 (nhận xét Codex vòng 1, điều chỉnh 8); một phép tính một dòng; nhãn xác suất trên cây đổi theo từng chính sách, lá giữ nguyên: chính sách đổi xác suất của diễn biến, không đổi kết quả của từng diễn biến (nhận xét Codex mạch 4, mục 4.2); câu kết là giới hạn dẫn tới H3, H4 (mục 5.2). **Mục tiêu:** M5. **Liên kết:** ← định nghĩa (4.1); → ví dụ, phi ví dụ.
- **Quyết định:** sửa cũ `L01-4-04` (cây một mức, ba chính sách); vòng sửa 1: đổi chỗ với trang định nghĩa.

#### `L01-4-08` Hàm giá trị: ví dụ và phi ví dụ
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - bảng:

  - hình (ví dụ): `gia-tri-robot-deck.svg` (vẽ mới; nhãn "robot theo $\tC{\pi_r}$"; bốn ô ghi $\tD{0{,}7}$, $\tD{0{,}8}$, $\tD{0{,}9}$, $\tD{1}$; dưới ô sạch "sạch: sang phải", dưới ô 4 "bẩn: hút", "hút $+1$"; trên dải "xuất phát, còn rác"; nhãn chi phí "mỗi lần đi $-0{,}1$"; sửa nhãn), rộng 620 px.
  - bảng (phi ví dụ):

    | Phi ví dụ | Vi phạm |
    |---|---|
    | “giá trị của $q$ là $\tfrac12$” | gắn với chính sách |
    | $\tA{R_1}=0$ của nước 4 | đo lợi tức |

  - "Thưởng $(1,0,0)$: giá trị là xác suất thắng." (hiện dần)
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Ví dụ 01.8: robot theo $\pi_r$ (thấy sạch thì sang phải, thấy bẩn thì hút) có đúng một diễn biến từ mỗi ô, nên giá trị bằng lợi tức, $1-0{,}1(4-k)$: $0{,}7$; $0{,}8$; $0{,}9$; $1$ ở ô 1 đến ô 4. Môi trường tất định, phần thưởng ở nhiều bước: khác Ví dụ 01.7 ở cả hai điểm. "$\tfrac12$" đúng dưới $\pi_u$, sai dưới $\pi_w$. Nhận xét 01.14: $p$ dưới $\pi_d$ có phần thưởng tức thời $0$ mà giá trị $1$. Ở $p$, $v_{\pi_u}(p)=\tfrac5{12}$, $v_{\pi_w}(p)=\tfrac23$, $v_{\pi_d}(p)=1$: giá trị đổi khi chính sách đổi, nên so sánh được hai chính sách. (≈ 140 âm tiết)
- **Lý do:** thành phần 4–5 và tính chất (xác suất thắng) của cụm giá trị; hàng robot nêu $\pi_r$, vì phi ví dụ ngay dưới bị loại do thiếu chính sách (cổng NT, N3); bốn giá trị robot vẽ thành dải ô thay chuỗi số, câu kết nêu lý do giá trị là xác suất thắng (toàn bài vòng 2; mạch 4, mục 4.2). **Mục tiêu:** M5. **Liên kết:** ← ví dụ tính tay; → mô hình.
- **Quyết định:** sửa cũ `L01-4-05` (bảng giá trị robot; bỏ ước lượng bảng của sai phân thời gian).

#### `L01-4-09` Tính trước bốn kỳ vọng cần biết gì về O
- **Dữ liệu:** `data-buoc="bai-toan"`.
- **Mặt trang:**
  - câu nối: "Ở $p$, cố định riêng từng nước đầu của X."
  - hình: `figure.trace-stack` `ky-vong-bon-nuoc-p-deck-base.svg` (hàng X 4 đầy đủ: ô "nước đã chọn" X 4, vạch phân cách, rồi ba nhánh O 1, O 6, O 9, mỗi cạnh $\tfrac13$; lá $1$, $0$ "X không thắng", $0$ "O thắng"; dưới lá O 6 nhãn "O chặn 4–5–6"; đầu hàng "kỳ vọng sau nước"; sửa nhãn) + `-l1` (hiện dần, sau ba lá; ngoặc và kỳ vọng $\tfrac13$ của hàng X 4) + `-l2` (hiện dần; ba hàng X 1, X 6, X 9 với lá và kỳ vọng $\tfrac23$, $\tfrac23$, $1$); rộng 760 px.
  - "O chọn đều, X chơi tiếp theo $\tC{\pi_w}$."
  - "Tính trước cần luật một bước và cách chọn của O." (hiện dần)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Ví dụ 01.9. Luật một bước của Định nghĩa 01.10: đặt quân X; nếu X có ba quân thẳng hàng thì phần thưởng $1$ và hết ván; nếu bàn đầy thì hòa; nếu không, O chọn ô trống theo $\sigma$. Hàng X 4: O 1 để X thắng ở ô 6; O 6 chặn, X không còn nước thắng ngay và ván cho $0$; O 9 thắng đường 7–8–9. Kỳ vọng $\tfrac13(1+0+0)=\tfrac13$. Ba hàng còn lại: X 1 cho $1,1,0$; X 6 cho $1,1,0$; X 9 cho $1,1,1$. Mỗi số là kỳ vọng sau khi đã ấn định nước đầu của X, chưa phải giá trị của $p$; giá trị $v_{\pi_w}(p)=\tfrac14\big(\tfrac23+\tfrac13+\tfrac23+1\big)=\tfrac23$ vì $\pi_w$ chọn đều bốn nước. Sơ đồ neo với ô mô hình tô (lớp `-l7`) không dùng ở trang này. (≈ 175 âm tiết)
- **Lý do:** thành phần 1–2 của cụm mô hình; hình sinh ra bốn kỳ vọng thay sơ đồ neo (nhận xét Codex vòng 1, điều chỉnh 1; điểm tựa "cây diễn biến và xác suất"): xác suất trên cạnh, kết quả ở lá, kỳ vọng ở gốc; câu nối không còn số chưa suy ra (cổng NT); vòng sửa 2: câu nối nói rõ nước đầu được ấn định, nhãn "nước đã chọn", "kỳ vọng sau nước" và vạch phân cách tránh đọc bốn số thành bốn giá trị của $p$ (toàn bài vòng 2; mạch 4, mục 3.1). **Mục tiêu:** M6. **Liên kết:** ← giá trị; → định nghĩa mô hình.
- **Quyết định:** thêm; vòng sửa 1: thay hình.

#### `L01-4-10` Mô hình
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định nghĩa.** Mô hình (model): từ $(S_t,A_t)$ dự báo $(S_{t+1},\tA{R_{t+1}})$ hay phân phối của chúng."
  - hình: `mo-hinh-mot-buoc-deck.svg` (vẽ mới; bàn $p$, ô 4 tô; mũi tên qua khối "mô hình", nhánh "O 1" mang $\tfrac13$, tới bàn $q$ kèm $\tA{R_1}=0$; khung bao đoạn $p$ tới $q$, nhãn "một bước"; từ $q$ mũi tên nét đứt ngoài khung tới "X 6 thắng", $\tB{G_0}=1$), rộng 760 px.
  - `ul` (2 mục):
    - "**dự báo phản hồi một bước;**"
    - "**thuộc tác tử,** có thể sai."
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Định nghĩa 01.15. Mô hình do người thiết kế cung cấp hoặc do tác tử học từ dữ liệu. Mô hình cho cả phân phối gọi là mô hình phân phối; mô hình chỉ cho một kết quả rút ngẫu nhiên gọi là mô hình mẫu. Luật chơi cùng $\sigma$ là một mô hình phân phối cho sẵn. Mô hình chỉ trả về bước kế tiếp: ở nhánh O 1, phần thưởng kế tiếp là $0$, còn lợi tức của ván là $1$. (≈ 100 âm tiết)
- **Lý do:** thành phần 3 của cụm mô hình; hình một bước trên đúng diễn biến của `L01-2-05` phân biệt phần thưởng kế tiếp $R_1=0$ với lợi tức $G_0=1$, tức mô hình với hàm giá trị; định nghĩa lập kế hoạch sang `L01-4-12`, nơi X dùng dự báo để chọn (nhận xét Codex mạch 4, mục 3.2; toàn bài vòng 2 đề xuất `L01-4-11`, chọn `L01-4-12` vì ở đó dự báo được dùng). **Mục tiêu:** M6. **Liên kết:** ← bốn kỳ vọng; → ví dụ, phi ví dụ.
- **Quyết định:** sửa cũ `L01-4-06` ("Mô hình và lập kế hoạch").

#### `L01-4-11` Mô hình: ví dụ và phi ví dụ
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - bảng:

    | Đối tượng | Trả về | Mô hình? |
    |---|---|---|
    | luật và $\sigma$ | phản hồi, cho sẵn | có |
    | robot trượt, ô 2, phải | ô 3: $0{,}9$ | học được |
    | $\tD{v_\pi}$ | lợi tức kỳ vọng | không |
    | $\tC{\pi}$ | xác suất chọn | không |

  - "Đếm từ 10 lần: 9 lần tới ô 3." (hiện dần)

- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Ví dụ 01.11: robot có bánh xe đôi khi trượt, nên lệnh sang phải có lúc để robot đứng yên; ở ô 2, trong $10$ lần sang phải, robot tới ô 3 chín lần, ở lại ô 2 một lần, nên $\hat p(\text{ô 3}\mid\text{ô 2},\text{phải})=0{,}9$; bảng tần suất này dự báo trạng thái kế tiếp từ trạng thái và hành động. Hàm giá trị dự báo lợi tức của cả phần lượt còn lại, không dự báo trạng thái kế tiếp; chính sách trả về hành động của X, không trả về phản hồi của môi trường. (≈ 100 âm tiết)
- **Lý do:** thành phần 4–5 của cụm mô hình; cột "Trả về" phân biệt ba loại đầu ra, giá trị và chính sách tách hai hàng (nhận xét Codex mạch 4, mục 4.3, 5.2); thuộc tính bị vi phạm của hai hàng cuối là "dự báo phản hồi", đọc ra từ cột "Trả về". **Mục tiêu:** M6. **Liên kết:** ← định nghĩa; → mô hình sai.
- **Quyết định:** thêm.

#### `L01-4-12` Mô hình sai có thể dẫn tới nước sai
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - câu nối: "Mô hình sai: O luôn đánh ô nhỏ nhất."
  - "Lập kế hoạch (planning): xét trước lựa chọn bằng mô hình."
  - hình: `figure.trace-stack` `mo-hinh-sai-deck-base.svg` (rộng 760 px; sửa nhãn): bốn hàng X 1, X 4, X 6, X 9; đầu cột "mô hình sai", "O thật" thay ký hiệu $\hat\sigma$, $\sigma$; cột mô hình sai ghi nước O được dự báo: "O 4, X 9 thắng", "O 1, X 6 thắng", "O 1, X 4 hay 9 thắng", "O 1, X 6 thắng", kỳ vọng đều $1$; cột O thật $\tfrac23,\tfrac13,\tfrac23,1$ + lớp `-l1` (hiện dần; tô hàng X 1, vẽ lại nhánh bị bỏ sót "O 9 thắng") + `-l2` (hiện dần; nhãn "bằng nhau: chọn ô 1" ở hàng X 1; đánh dấu hàng X 9 "tốt nhất trước O thật").
  - "Mô hình sai có thể khiến X chọn kém hơn." (hiện dần)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Ví dụ 01.10. Theo $\hat\sigma$, mỗi nước của X có đúng một nước trả lời, xác suất $1$, và cả bốn nhánh đều cho X thắng, nên bốn kỳ vọng bằng $1$; khi nhiều nước bằng nhau, X chọn ô số nhỏ nhất, tức ô 1, có kỳ vọng thật $\tfrac23$. Sau X 1, $\hat\sigma$ cho O đánh ô 4; O thật đánh ô 9 với xác suất $\tfrac13$ và thắng đường 7–8–9, nhánh mà $\hat\sigma$ bỏ sót. Sau X 6, $\hat\sigma$ cho O đánh ô 1, rồi X 4 hoặc X 9 đều thắng. Với quy tắc phá hòa khác, X có thể tình cờ chọn đúng ô 9 dù mô hình vẫn sai. Nhận xét 01.16: mô hình là tùy chọn; tác tử phi mô hình để trống ô mô hình. (≈ 150 âm tiết)
- **Lý do:** tính chất của cụm mô hình có trang riêng với kiểm tra số (NT-RL-19); quy tắc phá hòa trên mặt trang và kết luận "có thể" (nhận xét Codex vòng 1, điều chỉnh 1; cổng NT); vòng sửa 2: định nghĩa lập kế hoạch đặt ở trang X dùng dự báo để chọn; hình ghi nước O được dự báo ở từng hàng; câu kết nói X chọn kém hơn, vì nước tốt nhất trước O thật vẫn là ô 9 (mạch 4, mục 3.2, 3.3). **Mục tiêu:** M6. **Liên kết:** ← ví dụ, phi ví dụ; → hệ thống thật.
- **Quyết định:** thêm (dàn ý G1); vòng sửa 1: đổi tiêu đề, thêm lớp hình.

#### `L01-4-13` So sánh: chính sách, giá trị, mô hình trong AlphaGo và DQN
- **Dữ liệu:** `data-buoc="ung-dung"`.
- **Mặt trang:**
  - bảng:

    | Hệ thống | Chính sách | Giá trị | Mô hình |
    |---|---|---|---|
    | AlphaGo | mạng đề xuất nước | mạng đánh giá thế cờ | luật cờ vây, mô phỏng |
    | DQN | chọn lệnh theo mạng | lợi tức từng lệnh | không |

  - `ul` (2 mục, hiện dần):
    - "Có mô hình (model-based): lập kế hoạch bằng mô hình."
    - "Phi mô hình (model-free): học chính sách hay giá trị từ tương tác, không dùng mô hình."
- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả:** liên hệ thực tế của ba cụm. Mạng chính sách của AlphaGo trả về một phân phối trên các nước hợp lệ, tức một chính sách ngẫu nhiên; mạng giá trị ước lượng kết quả của ván khi các nước sau theo một chính sách cố định (Silver và cộng sự 2016). AlphaGo mô phỏng nhiều diễn biến theo luật cờ vây bằng tìm kiếm cây Monte Carlo (Monte Carlo tree search) (Sutton và Barto 2018, §16.6). DQN không mô phỏng trước (Mnih và cộng sự 2015). (≈ 105 âm tiết)
- **Lý do:** bảng liên hệ thực tế chung của mạch; phân loại có mô hình và phi mô hình của Định nghĩa 01.15 một dòng; ô ghi chức năng thay tên bộ phận, cụm "từng lệnh" giữ cho DQN, hai dòng phân loại nêu nguồn thông tin (nhận xét Codex mạch 4, mục 4.3). **Mục tiêu:** M6, M7. **Liên kết:** ← mô hình sai; → câu hỏi.
- **Quyết định:** thêm.

#### `L01-4-14` Câu hỏi: bảng xác suất thắng là gì
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** bảng tỉ lệ thắng từ mỗi thế cờ khi X theo $\tC{\pi_w}$ là gì?"
  - `ol` (A, B, C):
    - "Mô hình."
    - "Ước lượng giá trị."
    - "Chính sách."
  - "**Lời giải:** B: ước lượng $\tD{v_{\pi_w}}$." (hiện dần; gạch dưới cụm tỉ lệ thắng nối với B; A mờ vì bảng không chứa trạng thái kế tiếp, C mờ vì bảng không chứa xác suất chọn nước)
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** câu tự kiểm tra 3 của ghi chú §4: X ghi xác suất thắng ước lượng từ mỗi thế cờ. Bảng ước lượng kỳ vọng của lợi tức từ mỗi thế cờ, tức gần với giá trị; nó không dự báo trạng thái và phần thưởng kế tiếp sau một hành động, nên không phải mô hình (thuộc tính "dự báo phản hồi"). Nó cũng không chọn nước: chính sách tham lam theo bảng mới là chính sách. Phương án A là nhầm lẫn giữa giá trị và mô hình, phương án C là nhầm lẫn giữa giá trị và chính sách. Câu tự kiểm tra 1 (tất định ở $q$ chưa đủ) đã có trên mặt trang `L01-4-04` và trong Bài tập 01.5. (≈ 120 âm tiết)
- **Lý do:** "Câu hỏi:" duy nhất của mạch, trắc nghiệm trên nhầm lẫn giá trị với mô hình và chính sách (NT33, NT-RL-19); câu về tính tất định chuyển sang bài tập 01.5 (cổng NT). **Mục tiêu:** M5, M6. **Liên kết:** ← hệ thống thật; → bài tập.
- **Quyết định:** thêm; vòng sửa 1: thay câu tất định bằng câu giá trị hay mô hình.

#### `L01-4-15` Bài tập: chơi luôn tham lam
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - "X ước lượng xác suất thắng của từng thế cờ; O chơi cố định."
  - "X thăm dò đôi khi thử nước khác; X tham lam luôn chọn nước ước lượng cao nhất."
  - `ol` (a, b):
    - "X tham lam học tốt hơn hay kém hơn X thăm dò?"
    - "Một nước tốt bị đánh giá thấp ban đầu: X tham lam có phát hiện không?"
- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả (NT-RL-10):** Bài tập 01.14 của `exercises.md` (Sutton và Barto 2018, Bài tập 1.3), kiểm năng lực phân biệt chính sách tất định với chính sách ngẫu nhiên và nhu cầu thăm dò. Gợi ý: X tham lam theo một chính sách tất định đối với bảng hiện tại; một nước bị đánh giá thấp ngay từ đầu có thể không bao giờ được thử lại. Bài 01.15 (tự chơi) và 01.16 (đối xứng) cùng mạch. (≈ 85 âm tiết)
- **Lý do:** trang "Bài tập: …" của mạch, đề của `exercises.md` (NT-RL-14 b10); đề nêu hành vi thăm dò trên mặt trang, câu (b) cụ thể hóa "vấn đề có thể xảy ra" của đề nguồn (toàn bài vòng 2; mạch 4, mục 4.4). **Mục tiêu:** M4, M5. **Liên kết:** ← câu hỏi; → tiêu đề mạch 5.
- **Quyết định:** sửa cũ `L01-4-08` (đề theo `exercises.md` 01.14).

### Mạch 5. Ứng dụng của Học tăng cường

`#/5`, `data-mach="khai-niem"`, 4 trang, 6 phút. Ghi chú `## 5.`, Tình huống 01.1–01.5.

**Câu chuyện.** Tám khái niệm mới được kiểm trên hai môi trường nhỏ; mạch này dùng chúng cho năm hệ thống thật. InstructGPT là ví dụ làm từng bước: tác tử là mô hình ngôn ngữ, môi trường đưa câu lệnh và chấm điểm, mỗi lượt một hành động nên lợi tức bằng phần thưởng. Bảng năm hệ thống cho thấy phần thưởng đến từ ba nguồn: kết quả trò chơi và điểm số, hành vi người dùng, mô hình học theo sở thích con người. Ở cả năm hệ thống, người thiết kế chọn con số phần thưởng, và DQN cho thấy con số đó có thể khác mục tiêu thật.

**Cụm khái niệm.** Không có khái niệm mới (bước ứng dụng của bài khái niệm, GC-RL-20). Ví dụ tính tay của mạch (NT23): `L01-5-01`. Câu hỏi: hộp ở `L01-5-02` (hiện dần sau bảng). Bài tập: `L01-5-03`. Liên hệ thực tế đã nằm trong bảng `L01-5-02`.

#### `L01-5-00` Ứng dụng của Học tăng cường (điểm vào mạch 5)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-5"`.
- **Mặt trang:** `span.strand-number` "5."; h2 "Ứng dụng của Học tăng cường"; `p.strand-keys.strand-keys-list`: "bốn thành phần của một ứng dụng" · "phần thưởng từ kết quả và điểm số" · "phần thưởng từ hành vi người dùng" · "phần thưởng học từ sở thích con người".
- **Số đếm:** không tính (trang tiêu đề mạch).
- **Ghi chú diễn giả:** thừa hưởng: tám khái niệm, mỗi khái niệm đã có một dòng liên hệ thực tế. Việc của mạch: mô tả trọn một hệ thống bằng bốn thành phần tác tử, môi trường, hành động, phần thưởng, rồi so năm hệ thống theo nguồn của phần thưởng. Đầu ra: phần thưởng do người thiết kế chọn, chưa có tiêu chí kiểm nó đúng mục tiêu. (≈ 80 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← bài tập mạch 4; → `L01-5-01`.
- **Quyết định:** sửa trang tiêu đề mạch ứng dụng cũ (cụm khóa mới).

#### `L01-5-01` Ví dụ: InstructGPT bằng bốn thành phần
- **Dữ liệu:** `data-buoc="ung-dung"`.
- **Mặt trang:**
  - câu nối: "Tác tử không điều khiển bộ chấm: bộ chấm thuộc môi trường."
  - hình: `figure.trace-stack` `instructgpt-vong-tuong-tac-deck-base.svg` (vòng tương tác cùng bố cục với sơ đồ neo, hai khối trống) + bốn lớp `-l1` … `-l4` (sửa lớp; hiện dần): `-l1` tác tử "mô hình ngôn ngữ", dưới đó "chọn câu trả lời"; `-l2` môi trường chứa "câu lệnh" và ô riêng "bộ chấm", nhãn "chấm câu trả lời", dưới bộ chấm "học sẵn từ so sánh", mũi tên "câu lệnh" từ môi trường sang tác tử; `-l3` mũi tên "câu trả lời" từ tác tử tới bộ chấm; `-l4` mũi tên "điểm chấm $\tA{R_1}$" về tác tử, cạnh mũi tên $\tB{G_0}=\tA{R_1}$, dấu dừng "kết thúc", ngoặc dưới cả lượt "lợi tức $\tB{G_0}$"; rộng 760 px.
  - "Lượt kết thúc sau khi chấm: lợi tức là phần thưởng duy nhất." (hiện dần)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Tình huống 01.5 (Ouyang và cộng sự 2022, §3.5). Môi trường đưa ra một câu lệnh ngẫu nhiên, nhận câu trả lời, trả về điểm rồi kết thúc lượt. Mô hình phần thưởng (reward model) là mạng học từ so sánh câu trả lời của người gán nhãn; mô hình ngôn ngữ không đổi được cách nó chấm, nên nó thuộc môi trường, và nó không phải mô hình theo Định nghĩa 01.15 vì không dự báo trạng thái kế tiếp. Mục tiêu còn trừ một phạt khi câu trả lời lệch xa mô hình xuất phát. (≈ 125 âm tiết)
- **Lý do:** ví dụ làm từng bước duy nhất của mạch (NT23): mỗi lớp hình một thành phần, dòng cuối áp lợi tức của mạch 3; câu nối nêu căn cứ phân loại bằng quyền điều khiển, bộ chấm là phi ví dụ của mô hình trong tác tử; hình cho trọn một lượt từ câu lệnh tới điểm và dấu kết thúc; $G_0=R_1$ đặt cạnh mũi tên điểm (nhận xét Codex toàn bài vòng 2; mạch 5, điểm trừ 1–3); hình thay bảng bốn hàng (NT30) và cho mạch 5 một hình (NT29). **Mục tiêu:** M7. **Liên kết:** ← tiêu đề mạch; → năm hệ thống.
- **Quyết định:** sửa cũ `L01-5-01` (một hệ thống làm từng bước thay vì danh sách ứng dụng).

#### `L01-5-02` So sánh cách người thiết kế chọn phần thưởng
- **Dữ liệu:** `data-buoc="ung-dung"`.
- **Mặt trang:**
  - bảng:

    | Hệ thống | Nguồn phần thưởng | Phần thưởng |
    |---|---|---|
    | TD-Gammon | kết quả ván | thắng $\tA{1}$, thua $\tA{0}$ |
    | AlphaGo | kết quả ván | thắng $\tA{1}$, thua $\tA{-1}$ |
    | DQN | điểm trò chơi | điểm đã cắt |
    | Quảng cáo | khách hàng | bấm $\tA{1}$, không $\tA{0}$ |
    | InstructGPT | sở thích người | điểm chấm |

  - hình (hiện dần, dưới bảng): `figure.trace-stack` `cat-thuong-dqn-deck.svg` + `-l1` (đã vẽ; lớp `-l1` là hai ô $\tA{+1}$ khoanh chung; trái hai mức tăng điểm gốc $+10$, $+200$ trên hai hàng; giữa hai mũi tên qua cùng một khối "cắt thưởng khi học", trong khối ba dòng "dương → $+1$", "âm → $-1$", "0 → 0"; phải ban đầu trống, rồi cùng hiện $\tA{+1}$, khoanh chung), rộng 620 px.
  - hộp (hiện trước kết quả của hình): "**Câu hỏi:** sau khi cắt, còn phân biệt hai mức tăng?"
  - "**Lời giải:** cùng $\tA{+1}$; khi đánh giá, giữ điểm gốc." (hiện dần)
- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả:** Tình huống 01.1–01.4; DQN chơi trò Atari. Sau khi cắt, điểm dùng để học không còn phân biệt điểm tăng $10$ với điểm tăng $200$. TD-Gammon (Sutton và Barto 2018, §16.1; Tesauro 1995), AlphaGo (Silver và cộng sự 2016), DQN (Mnih và cộng sự 2015, Methods: giá trị dương cắt về $+1$, âm về $-1$; khi đánh giá, điểm không sửa), quảng cáo cá nhân hóa (Sutton và Barto 2018, §16.7). Ở cả năm hệ thống, người thiết kế chọn con số phần thưởng; ở DQN và InstructGPT con số được tối ưu chỉ thay cho mục tiêu thật, nhưng chưa có tiêu chí cho biết con số đó có đúng mục tiêu không. (≈ 120 âm tiết)
- **Lý do:** bảng so sánh năm hệ thống (NT30 loại 3); "Câu hỏi:" duy nhất của mạch, một kết quả cụ thể (NT33), hỏi về thông tin mất khi điểm chấm khác mục tiêu thật, tạo vấn đề cho mạch 6 (nhận xét Codex vòng 1, điều chỉnh 9); vòng sửa 2: tiêu đề nêu ý người thiết kế chọn số, TD-Gammon và AlphaGo tách hàng để thấy cùng kết quả thua có hai con số, cột nguồn đứng trước, phép cắt thưởng vẽ thành hình hai đầu vào một đầu ra, lời giải phân biệt điểm khi học với điểm khi đánh giá (toàn bài vòng 2; mạch 5, điểm trừ 4–6). **Mục tiêu:** M7. **Liên kết:** ← InstructGPT; → bài tập.
- **Quyết định:** sửa cũ `L01-5-02`, `L01-5-03` (gộp thành một bảng).

#### `L01-5-03` Bài tập: học chơi trò chơi Atari từ ảnh màn hình
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - hình: `figure.trace-stack` `bon-khung-atari-deck.svg` + `-l1` … `-l3` (đã vẽ; dải bốn khung liên tiếp, một quả bóng ở vị trí khác nhau, không mũi tên hướng; ban đầu chỉ hiện khung cuối, rồi hiện ba khung trước theo thứ tự thời gian), rộng 760 px.
  - "Trình giả lập gửi ảnh và đổi điểm của lệnh vừa chọn. DQN ghép bốn ảnh, không mô phỏng trước."
  - `ol` (a, b, c):
    - "Quan sát thiếu gì so với trạng thái? Ghép ảnh giúp gì?"
    - "Có mô hình hay phi mô hình? Vì sao cần thử lệnh khác?"
    - "Xác định tác tử, môi trường, quan sát, hành động, phần thưởng khi học."
- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả (NT-RL-10):** Bài tập 01.12 của ghi chú (Mnih và cộng sự 2015, Methods), kiểm năng lực mô tả một ứng dụng bằng bốn thành phần. Mạch này không có bài nào của `exercises.md`. Khung hình gốc $210\times160$, thu nhỏ thành ảnh độ sáng $84\times84$. Một ảnh cho vị trí quả bóng nhưng chưa cho hướng chuyển động; bốn ảnh thêm thông tin từ lịch sử, dù chưa bảo đảm khôi phục toàn bộ trạng thái. Câu (c) đặt cuối để dùng lại kết quả cắt thưởng của trang trước: phần thưởng khi học khác điểm dùng để đánh giá. Thứ tự câu trên trang khác đề của ghi chú; lời giải theo từng câu không đổi. Bài 01.13 (ba thành phần trong AlphaGo) cùng mạch. (≈ 75 âm tiết)
- **Lý do:** trang "Bài tập: …" của mạch; đề giữ ba dữ kiện cần để suy luận (ai gửi ảnh và điểm, ai ghép ảnh, có mô phỏng trước không), dải bốn khung cho sinh viên tự thấy giới hạn của một quan sát, câu về phần thưởng khi học đặt cuối để nối sang mạch 6 (nhận xét Codex mạch 5, điểm trừ 7–8, mục 4). **Mục tiêu:** M7. **Liên kết:** ← câu hỏi; → tiêu đề mạch 6.
- **Quyết định:** thêm. Lệch NT-RL-14 b10 như mạch 2.

### Mạch 6. Giả thuyết phần thưởng và các phần của học phần

`#/6`, `data-mach="khai-niem"`, 14 trang, 26 phút. Ghi chú `## 6.`

**Câu chuyện.** Mọi phép tính từ mạch 3 lấy mục tiêu là kỳ vọng của tổng phần thưởng; giả thuyết phần thưởng nói mọi mục tiêu đều viết được như vậy, và mỗi mục tiêu được kiểm riêng. Bốn mục tiêu của Sutton và Barto cùng Tic-tac-toe viết được thành phần thưởng; ở thế cờ $p'$, đổi mã hóa thua từ $0$ sang $-1$ đổi nước tốt nhất từ ô 6 sang ô 4, nên mã hóa là một phần của bài toán. Thất bại có hai loại: phần thưởng đặt sai, như cờ vua thưởng ăn quân, khi một phần thưởng đúng vẫn có; và giả thuyết gặp khó, như ràng buộc an toàn, khi không phần thưởng nào trên chuyển xếp chính sách như mục tiêu. Chấp nhận giả thuyết cho bảy hệ quả, mỗi hệ quả đọc thành "vì … nên câu hỏi …"; hệ quả H3 có dạng đơn giản nhất là bài toán chọn lặp lại một bước, rồi mỗi hệ quả mở một phần của học phần.

**Cụm khái niệm.** Giả thuyết phần thưởng là nhận xét, không thuộc tám khái niệm tầng đầy đủ: `L01-6-01` (phát biểu, công thức có nhãn ba thành phần) → `-02` (áp dụng được) → `-03`, `-04` (ví dụ tính tay của mạch, NT23: đổi mã hóa ở $p'$) → `-05` (đặt sai) → `-06` (gặp khó). Hệ quả: `-07` (vì → hệ quả → câu hỏi). Định nghĩa 01.19 trên nhánh H3: `-08` (định nghĩa, ví dụ, phi ví dụ một trang, tầng gọn). Các phần: `-09` (hệ quả → bảy phần). Câu hỏi: `-10` (đặt sai, gặp khó, hệ quả). Bài tập: `-11`. Bài tập tổng hợp (luật cố định): `-12` đề, `-13` lời giải.

#### `L01-6-00` Giả thuyết phần thưởng và các phần của học phần (điểm vào mạch 6)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-6"`.
- **Mặt trang:** `span.strand-number` "6."; h2 "Giả thuyết phần thưởng và các phần của học phần"; `p.strand-keys.strand-keys-list`: "giả thuyết phần thưởng: mục tiêu là kỳ vọng của tổng phần thưởng" · "mã hóa kết quả như một phần của bài toán" · "phần thưởng đặt sai và khai thác kẽ hở" · "mục tiêu không biểu diễn được bằng phần thưởng trên chuyển" · "các hệ quả của giả thuyết và các phần của học phần".
- **Số đếm:** không tính (trang tiêu đề mạch).
- **Ghi chú diễn giả:** thừa hưởng: mục tiêu là kỳ vọng của tổng phần thưởng, và ở năm hệ thống người thiết kế chọn con số phần thưởng. Việc của mạch: nêu khi nào một mục tiêu bằng lời quy được về con số đó, hai loại thất bại, và các câu hỏi còn lại khi chấp nhận giả thuyết. Đầu ra: điều kiện của câu trả lời và bảy phần của học phần. (≈ 80 âm tiết)
- **Lý do:** NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← bài tập mạch 5; → `L01-6-01`.
- **Quyết định:** thêm (mạch mới theo GC-RL-22 và yêu cầu của tác giả: giả thuyết, ví dụ áp dụng, ví dụ không đúng, hệ quả, dẫn tới các phần).

#### `L01-6-01` Giả thuyết phần thưởng
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - câu nối: "Mục tiêu bằng lời; tác tử nhận số."
  - "**Giả thuyết phần thưởng** (reward hypothesis): mọi mục tiêu có thể hiểu là làm lớn nhất"
  - hiển thị: $$\underbrace{\mathbb E_{\tC{\pi}}}_{(1)}\big[\,\underbrace{\underbrace{\tA{R_1}}_{(3)}+\tA{R_2}+\dots+\tA{R_T}}_{(2)}\,\big]$$
  - chú giải: "(1) kỳ vọng dưới $\tC{\pi}$ · (2) lợi tức · (3) phần thưởng"
  - "Kiểm riêng từng mục tiêu." (hiện dần)

- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Nhận xét 01.17. Sutton và Barto (2018, §3.2, tr. 53): "That all of what we mean by goals and purposes can be well thought of as the maximization of the expected value of the cumulative sum of a received scalar signal (called reward)." Mục tiêu của người thiết kế thường viết bằng lời: chơi giỏi, lái an toàn, trả lời hữu ích. Mỗi thành phần của phát biểu là một khái niệm của mạch 3 và mạch 4. (≈ 95 âm tiết)
- **Lý do:** phát biểu giữ "có thể hiểu", "tổng tích lũy", "tín hiệu vô hướng" của nguồn (cổng NT); bảng thành phần cũ thành công thức có nhãn số hạng và dòng chú giải (NT31) để giữ trần 40; câu nối mang ý "người thiết kế chọn số thưởng" từ mạch 5 (nhận xét Codex vòng 1, điều chỉnh 9). **Mục tiêu:** M8. **Liên kết:** ← tiêu đề mạch; → kiểm một mục tiêu.
- **Quyết định:** sửa cũ `L01-6-02` (giả thuyết phần thưởng, nay mở mạch riêng).

#### `L01-6-02` Khi giả thuyết áp dụng được
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - câu nối: "Kiểm: tìm thưởng xếp chính sách như mục tiêu."
  - bảng:

    | Mục tiêu | Phần thưởng |
    |---|---|
    | robot đi xa nhất | theo quãng tiến |
    | thoát mê cung nhanh nhất | $\tA{-1}$ mỗi bước |
    | nhặt nhiều lon nhất | $\tA{+1}$ mỗi lon |
    | thắng nhiều nhất | $(1,0,0)$ ở Tic-tac-toe |

- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** giả thuyết là một khẳng định về mô hình hóa, không suy ra được từ các định nghĩa. Ba hàng đầu là mục tiêu của Sutton và Barto (2018, §3.2); hàng thứ tư của họ là cờ vua, $+1$ thắng, $-1$ thua, $0$ ở mọi bước khác. Với mê cung, thoát càng nhanh thì lợi tức càng lớn. Với mã hóa $(1,0,0)$, kỳ vọng của lợi tức bằng xác suất thắng, nên "thắng nhiều nhất" viết được thành phần thưởng. Một mục tiêu bằng lời có thể ứng với nhiều cách đặt số. (≈ 125 âm tiết)
- **Lý do:** ví dụ giả thuyết áp dụng được (yêu cầu của tác giả). **Mục tiêu:** M8. **Liên kết:** ← phát biểu; → đổi mã hóa.
- **Quyết định:** thêm.

#### `L01-6-03` Ví dụ: đổi mã hóa kết quả ở thế cờ $p'$
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - câu nối: "“Chơi tốt” có hai cách hiểu."
  - "Sau nước đầu, X theo $\tC{\pi_u}$, O chọn đều."
  - hình: `figure.trace-stack` `cay-p-phay-x6-deck.svg` (cột trái, rộng 520 px; sửa): gốc là bàn $p'$ sau X 6 (X ở ô 3, 5, 6; O ở ô 1, 2, 7; ô 4 tô, đường 1–4–7 nét đứt); ba cạnh O 4, O 8, O 9, mỗi cạnh $\tfrac13$; O 4 tới "O thắng"; O 8 tới nút "X 4 hay 9" rồi "X thắng"; nút O 9 có hai cạnh, mỗi cạnh $\tfrac12$: X 4 tới "X thắng", X 8 tới "O 4" rồi "O thắng" + lớp `-l1` (hiện dần; tô các đường thắng, cùng lúc tô hai số hạng của $P_w$) + `-l2` (hiện dần; tô các đường thua, cùng lúc tô hai số hạng của $P_l$).
  - "Mã hóa $(1,0,r_l)$ cho kỳ vọng $P_w+r_lP_l$." (hiện dần)
  - hiển thị (hiện dần): $$\begin{aligned}P_w&=\underbrace{\tfrac13}_{\mathrm{O}\,8}+\underbrace{\tfrac13\cdot\tfrac12}_{\mathrm{O}\,9}=\tfrac12,\\ P_l&=\underbrace{\tfrac13}_{\mathrm{O}\,4}+\underbrace{\tfrac13\cdot\tfrac12}_{\mathrm{O}\,9}=\tfrac12.\end{aligned}$$
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Ví dụ 01.12, một hàng làm mẫu. Sau X 6, X đe dọa ô 4 và ô 9. O 4 thắng đường 1–4–7. O 8 để X thắng ở ô 4 hoặc ô 9. O 9 để lại ô 4 và ô 8: X theo $\pi_u$ đánh ô 4 thì thắng, đánh ô 8 thì O thắng ở ô 4, mỗi khả năng $\tfrac12$. Mã hóa $(1,0,r_l)$ ghi $1$ khi thắng, $0$ khi hòa, $r_l$ khi thua. (≈ 95 âm tiết)
- **Lý do:** ví dụ tính tay duy nhất của mạch (NT23), hàng làm mẫu trước bảng; cây cho từng số hạng của $P_w$, $P_l$ một nhánh (nhận xét Codex vòng 1, điều chỉnh 10; điểm tựa "cây diễn biến và xác suất"), thay bàn `ban-co-p-phay.svg` và dòng chữ tả nước của O. **Mục tiêu:** M8. **Liên kết:** ← áp dụng được; → bốn nước.
- **Quyết định:** thêm (dàn ý G1; ví dụ mới của ghi chú 8762df5).

#### `L01-6-04` Ví dụ: đổi mã hóa kết quả ở thế cờ $p'$, bốn nước
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - bảng (mỗi hàng hiện dần; hàng 4 và 6 tô; ô lớn nhất cột $r_l=0$ in đậm trước, rồi dấu nhấn chuyển sang ô lớn nhất cột $r_l=-1$):

    | Nước | Thắng, hòa, thua | $r_l=0$: chỉ tính thắng | $r_l=-1$: phạt thua |
    |---|---|---:|---:|
    | $4$ | $(\tfrac13,\tfrac23,0)$ | $\tfrac13$ | $\tfrac13$ |
    | $6$ | $(\tfrac12,0,\tfrac12)$ | $\tfrac12$ | $0$ |
    | $8$ | $(0,\tfrac13,\tfrac23)$ | $0$ | $-\tfrac23$ |
    | $9$ | $(\tfrac16,\tfrac13,\tfrac12)$ | $\tfrac16$ | $-\tfrac13$ |

  - hiển thị (hiện cùng hàng ô 6): $$\tfrac12+0\cdot\tfrac12=\tfrac12,\qquad \tfrac12-\tfrac12=0$$
  - "**Kết luận:** $(1,0,0)$ chọn ô 6, nước liều; $(1,0,-1)$ chọn ô 4, nước chặn." (hiện dần)
  - "Cả hai hợp lệ, cho hai mục tiêu khác nhau." (hiện dần)
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** ô 6 tạo hai đe dọa nhưng để O thắng ở ô 4 với xác suất $\tfrac12$; ô 4 chặn đường của O và hòa với xác suất $\tfrac23$. Mã hóa $(1,0,0)$ coi hòa như thua nên ưu tiên nước liều; mã hóa $(1,0,-1)$ phạt thua nên ưu tiên nước chặn. Ở $p$, nước 9 không bao giờ thua và có xác suất thắng lớn nhất, nên đứng đầu dưới cả hai mã hóa (Bài tập 01.9). (≈ 105 âm tiết)
- **Lý do:** bảng tiếp ví dụ tính tay; một hàng một nước, cùng bố cục với hàng làm mẫu (NT23); hai hàng 4, 6 tô và dấu nhấn chuyển cột cho thấy hai nước đổi thứ tự (nhận xét Codex vòng 1, điều chỉnh 10). Hai mã hóa là hai mục tiêu hợp lệ khác nhau, không phải đặt sai. **Mục tiêu:** M8. **Liên kết:** ← hàng làm mẫu; → đặt sai.
- **Quyết định:** thêm.

#### `L01-6-05` Phần thưởng đặt sai
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - câu nối: "Mục tiêu đã rõ, số thưởng chọn sai."
  - hình: `figure.trace-stack` `dat-sai-deck-base.svg` (vẽ mới; hai hàng, mỗi hàng ba khối nối bằng mũi tên: "cờ vua" → "thưởng ăn quân" → "ăn quân, thua ván"; "CoastRunners" → "thưởng điểm số" → "chạy vòng, bỏ đích", trên đường vòng biểu tượng mục tiêu xuất hiện lại) + `-l1` (hiện dần; dưới hàng cờ vua nhánh sửa "thưởng theo kết quả": thắng $+1$, hòa $0$, thua $-1$), rộng 860 px.
  - "Khai thác kẽ hở (reward hacking): điểm tăng, kết quả thật kém." (hiện dần)
  - "Đặt sai: giữ trạng thái, đổi thưởng là sửa được." (hiện dần)
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Ví dụ 01.13 (Sutton và Barto 2018, §3.2, tr. 54): mục tiêu "thắng ván" viết được bằng $+1$ thắng, $-1$ thua, nên giả thuyết không bị bác bỏ; phần thưởng nói điều cần đạt, không nói cách đạt. CoastRunners: tác tử chạy vòng tròn trong một vũng nước, đâm vào các mục tiêu xuất hiện lại (Clark và Amodei 2016). Định nghĩa khai thác kẽ hở theo Skalse và cộng sự (2022). Phần thưởng học từ so sánh của con người vẫn có thể bị khai thác. (≈ 110 âm tiết)
- **Lý do:** loại thất bại thứ nhất, một trang (yêu cầu của tác giả: ví dụ giả thuyết không đúng, tách đặt sai khỏi gặp khó); hình thay bảng, đặt mục tiêu, cách thưởng, hành vi và một cách sửa cạnh nhau; dòng cuối là phép kiểm phân biệt hai loại thất bại (nhận xét Codex mạch 6, mục 3.3). **Mục tiêu:** M8. **Liên kết:** ← đổi mã hóa; → gặp khó.
- **Quyết định:** sửa cũ `L01-6-03` (thêm CoastRunners, tách khỏi trường hợp gặp khó).

#### `L01-6-06` So sánh: bốn mục tiêu giả thuyết gặp khó
- **Dữ liệu:** `data-buoc="vi-du"`.
- **Mặt trang:**
  - câu nối: "Giữ trạng thái: không thưởng nào đủ."
  - bảng (hai hàng thêm vào trạng thái tô một kiểu, hai hàng đổi cách đặt mục tiêu tô kiểu khác):

    | Mục tiêu | Vì sao | Cách vượt |
    |---|---|---|
    | an toàn trước, nhanh sau | đủ nhanh bù được phạt | đổi mục tiêu |
    | phạt dao động | nhớ thưởng đã nhận | ghi vào trạng thái |
    | va chạm dưới ngưỡng | trộn chính sách đảo thứ tự | ràng buộc riêng |
    | luôn đi một hướng | thiếu hướng trước | thêm hướng trước |

  - hình (cạnh bảng): `hai-lich-su-huong-deck.svg` (vẽ mới; hai lịch sử ngắn: trên vào ô từ trái rồi sang phải, nhãn "giữ hướng"; dưới vào cùng ô từ phải rồi sang phải, nhãn "đổi hướng"; ô hiện tại, hành động và ô kế tiếp cùng màu) + `-l1` (hiện dần; mũi tên nhỏ hướng trước trong mỗi trạng thái), rộng 420 px.

- **Số đếm:** xem mục 4; trần 60 (tiêu đề "So sánh").
- **Ghi chú diễn giả:** Câu mở: với trạng thái đã chọn, không phần thưởng nào chỉ phụ thuộc chuyển vừa xảy ra làm kỳ vọng của tổng xếp chính sách như mục tiêu. Bowling và cộng sự (2023): dưới các giả thiết của bài báo, giả thuyết với phần thưởng trên chuyển đúng cho một mục tiêu khi và chỉ khi thứ tự ưu tiên thỏa bốn tiên đề von Neumann–Morgenstern cùng một tiên đề về thời gian. Hàng 1: thứ tự từ điển; phạt va chạm lớn đến đâu, tổng vẫn đổi một xác suất va chạm đủ nhỏ lấy thời gian, còn "an toàn trước" thì không (tiên đề liên tục; Vamplew và cộng sự 2022; Bowling §7.2). Hàng 2: lợi tức kỳ vọng trừ phạt phương sai; chính sách tốt nhất có thể phải chọn theo phần thưởng đã nhận (tiên đề thời gian); ghi phần thưởng đã nhận vào trạng thái. Hàng 3: ràng buộc an toàn; trộn hai chính sách với cùng một chính sách thứ ba đảo thứ tự giữa chúng (tiên đề độc lập; Altman 1999); chính sách tốt nhất có thể phải ngẫu nhiên hóa. Hàng 4: Abel và cộng sự (2021, Định lý 4.1); trạng thái chỉ là vị trí thì không phần thưởng nào đủ; trạng thái ghi thêm hướng vừa đi thì phần thưởng $1$ cho mỗi bước cùng hướng làm được. Hàng 2 và 4 vượt được bằng mở rộng trạng thái; hàng 1 và 3 phải đổi mục tiêu hoặc đổi khung. (≈ 230 âm tiết)
- **Lý do:** loại thất bại thứ hai, bảng so sánh bốn trường hợp cùng tiêu chí (NT30); cột "Vì sao" là hậu quả đọc được trực tiếp, tên tiên đề vào ghi chú diễn giả; câu mở nêu điều kiện "với trạng thái đã chọn" (nhận xét Codex vòng 1, điều chỉnh 2; cổng NT); vòng sửa 2: cột "Vì sao" có đối tượng rõ, cột cuối nêu hai cách vượt (ghi thêm vào trạng thái, đổi cách đặt mục tiêu); hình hai lịch sử chứng minh trực quan hàng 4: cùng chuyển hiện tại, cần đánh giá khác nhau (toàn bài vòng 2; mạch 6, mục 3.3). **Mục tiêu:** M8. **Liên kết:** ← đặt sai; → hệ quả.
- **Quyết định:** thêm (dàn ý G1, ghi chú mục 6.3).

#### `L01-6-07` Hệ quả của giả thuyết
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - câu nối: "Mục tiêu biểu diễn được thì cần tối đa lợi tức kỳ vọng."
  - hình: `figure.trace-stack` `he-qua-cac-phan-deck-g1.svg` … `-g4` (bốn nhóm chồng lên nhau bằng `-base`; rộng 1000 px; sửa nhãn cột "vì", mục "Hình cần vẽ"): ba cột "vì", "H", "nên hỏi", bảy hàng: H1 "cận cần $L$ hữu hạn", "lượt có thể vô hạn" → "định lại lợi tức"; H2 "biết mô hình, cho sẵn" → "tính giá trị, không thử"; H3 "không có mô hình" → "học từ kinh nghiệm", hai nhánh nhỏ "thưởng trễ" → "gán công", "chỉ chấm nước chọn" → "thăm dò, khai thác"; H4 "quá nhiều trạng thái" → "giá trị chỗ chưa gặp"; H5 "$\mathbb E_\pi[G_0]$ đổi theo $\pi$" → "chỉnh $\pi$ để tăng"; H6 "học được mô hình" → "học rồi lập kế hoạch"; H7 "nhiều tác tử", "$\sigma$ đổi dần" và "người chấm", "mục tiêu khó", "viết thành số" (hai biểu tượng) → "đối thủ học, sở thích". H2 và H6 cùng màu, nhãn "cho sẵn" và "học được"; H3 màu khác. Hiện theo nhóm, giữ vị trí bảy hàng: `-g1` tiêu đề, H1 (xác định bài toán); `-g2` H2, H3, H6, chú giải (nguồn thông tin về môi trường); `-g3` H4, H5 (biểu diễn và đối tượng điều chỉnh); `-g4` H7 (mở rộng giả thiết).
  - "H2, H6 dùng mô hình; H3 học khi không có mô hình." (hiện dần)
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** Nhận xét 01.18. Đọc mỗi hàng thành "vì …, nên câu hỏi …". H1: vì cận $\lvert G_t\rvert\le LR_{\max}$ cần $L$ hữu hạn, nên khi lượt không giới hạn độ dài, phải định nghĩa lại lợi tức và chính sách tốt nhất thế nào? H2: vì giá trị là kỳ vọng dưới luật của môi trường, nên đã biết luật thì tính cách chọn tốt nhất trước khi hành động thế nào, như bốn kỳ vọng ở $p$? H3: vì phần thưởng đến trễ và chỉ đánh giá hành động đã chọn, nên khi không có mô hình, làm sao biết nước nào có công (gán công, credit assignment) và khi nào thử nước khác (cân bằng thăm dò với khai thác, exploitation)? H4: vì mục tiêu đo qua giá trị từng trạng thái, nên khi có quá nhiều trạng thái, như $10^{20}$ thế cờ của backgammon, đánh giá trạng thái chưa gặp thế nào? H5: vì mục tiêu là một số phụ thuộc chính sách, nên chỉnh trực tiếp chính sách để số đó tăng thế nào? H6: vì một ước lượng của luật, học từ dữ liệu như robot sang phải 9/10 lần, đủ để lập kế hoạch, nên vừa học luật vừa dùng nó thế nào? H7: vì giả thuyết xét một tác tử với một phần thưởng cho sẵn, nên khi O cũng học hoặc phần thưởng phải học từ sở thích con người, cách mô tả và cách học đổi thế nào? (≈ 260 âm tiết)
- **Lý do:** vòng sửa 3: cột "vì" nêu lý do của H1, H3, H5, H7 trên mặt hình (kể lại toàn bài vòng 3, mạch 6 vòng 2);  hệ quả của giả thuyết (yêu cầu của tác giả), hình thay bảng bảy hàng (NT30); mỗi hàng đọc thành "vì … nên hỏi …" theo ghi chú mục 6.4 (nhận xét Codex vòng 1, điều chỉnh 3); vòng sửa 2: nhãn bảy hàng chốt trong storyboard, hiện theo bốn nhóm quan hệ, câu nối nêu phạm vi của bảy hệ quả (toàn bài vòng 2; mạch 6, mục 3.4, 4). **Mục tiêu:** M9. **Liên kết:** ← gặp khó; → dạng đơn giản nhất của H3.
- **Quyết định:** thêm.

#### `L01-6-08` Bài toán chọn lặp lại một bước (multi-armed bandit), dạng đơn giản nhất của H3
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - "**Định nghĩa.** Mỗi lượt chọn một lần từ cùng tập hữu hạn, trong cùng tình huống."
  - "Mỗi hành động có phân phối thưởng cố định, chưa biết."
  - hình: `figure.trace-stack` `bandit-quang-cao-deck-base.svg` (vẽ mới; ví dụ: ba thẻ quảng cáo A, B, C, con trỏ chọn B, hai nhánh từ B tới "nhấp: 1" và "không nhấp: 0", cạnh B "giá trị: xác suất nhấp"; nhãn "không dùng hồ sơ" và "các lượt độc lập"; phi ví dụ nhỏ bên phải: "InstructGPT" → "câu lệnh thay đổi", tô) + `-l1` (hiện dần; "thưởng ngay" → "không cần gán công") + `-l2` (hiện dần; "chưa biết mẫu tốt" → "vẫn cần thăm dò", dưới đó "thử mẫu khác" ↔ "dùng mẫu tốt"), rộng 860 px.
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** Định nghĩa 01.19, dạng đơn giản nhất của H3: mỗi lượt chỉ gồm một hành động, chọn trong một tập hữu hạn cố định; mọi lượt bắt đầu từ cùng một tình huống; phần thưởng của mỗi hành động có một phân phối cố định chưa biết, độc lập giữa các lượt. Lợi tức của một lượt bằng phần thưởng của hành động đó, và giá trị của hành động là kỳ vọng của phần thưởng. Ví dụ: hệ thống chọn một trong ba mẫu quảng cáo cho mỗi người dùng mới, không dùng thông tin về người dùng, xác suất nhấp của mỗi mẫu cố định nhưng chưa biết, nhận $1$ nếu nhấp, $0$ nếu không. Không có phần thưởng trễ, không cần gán công; chỉ còn cân bằng thăm dò với khai thác. InstructGPT bắt đầu mỗi lượt từ một câu lệnh mới, nên không thuộc dạng này. Quảng cáo của Tình huống 01.4 tác động tới các lần ghé sau, nên cũng không thuộc dạng này. (≈ 190 âm tiết)
- **Lý do:** Định nghĩa 01.19 của ghi chú, tầng gọn, một trang (định nghĩa, ví dụ đủ dữ kiện, phi ví dụ có thuộc tính bị vi phạm tô): một trang vì trần 72 trang và vì khái niệm chỉ minh họa một nhánh của hình hệ quả (mục 7). Đặt ngay sau hình hệ quả, trên nhánh H3, trước bản đồ các phần (nhận xét Codex vòng 1, điều chỉnh 3; cổng NT). Tên tiếng Anh ở tiêu đề để giữ trần. Vòng sửa 2: "phân phối thưởng cố định" thay "thưởng cố định" theo Định nghĩa 01.19; ví dụ, phi ví dụ và hai tính chất vào hình (toàn bài vòng 2; mạch 6, mục 3.5). **Mục tiêu:** M9. **Liên kết:** ← hệ quả; → bảy phần.
- **Quyết định:** thêm; vòng sửa 1: chuyển lên trước bản đồ các phần, thêm ví dụ đủ dữ kiện và phi ví dụ InstructGPT.


#### `L01-6-09` Từ hệ quả đến bảy phần của học phần
- **Dữ liệu:** `data-buoc="tinh-chat"`.
- **Mặt trang:**
  - hình: `figure.trace-stack` `he-qua-cac-phan-deck-base.svg` + lớp `he-qua-cac-phan-deck-l1.svg` (hiện dần; sửa: chỉ thêm cột phần, bỏ cột bài: H1 "I. Mô hình hóa bài toán", H2 "II. Lập kế hoạch, biết mô hình", H3 "III. Phi mô hình, dạng bảng", H4 "IV. Xấp xỉ hàm", H5 "V. Gradient chính sách", H6 "VI. Mô hình học được", H7 "VII. Nhiều tác tử, học phần thưởng"), rộng 1000 px.
  - câu nối: "Mỗi hệ quả mở một phần của học phần."
- **Số đếm:** xem mục 4; trần 30 (có hình).
- **Ghi chú diễn giả:** mỗi hệ quả mở một phần. Phần II biết mô hình; phần III bỏ mô hình nhưng giữ bảng giá trị; phần IV bỏ bảng; phần V tối ưu chính sách trực tiếp; phần VI học lại mô hình; phần VII bỏ khung một tác tử, một phần thưởng cho sẵn. Câu hỏi trung tâm của từng phần ở bảng của ghi chú mục 6.4. Bài 02 và 03 thuộc phần I, Bài 04 phần II, Bài 05 và 06 phần III, Bài 11 phần VI, Bài 12 và 13 phần VII. (≈ 115 âm tiết)
- **Lý do:** dẫn tới các phần của học phần (yêu cầu của tác giả); lớp thêm cột phần là phần thay đổi được tô (NT30); vòng sửa 2: lớp chỉ thêm cột phần, bỏ cột bài để đủ chỗ cho bảy quan hệ, số bài vào ghi chú diễn giả; bỏ dòng chỉ giải thích phần II–IV (nhận xét Codex mạch 6, mục 3.4). **Mục tiêu:** M9. **Liên kết:** ← dạng đơn giản nhất của H3; → câu hỏi.
- **Quyết định:** sửa cũ `L01-6-05` (bản đồ học phần, nay đi từ hệ quả).


#### `L01-6-10` Câu hỏi: đặt sai, gặp khó, hay hệ quả nào
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** phân loại, giải thích."
  - `ol` (a, b, c):
    - "Muốn thắng cờ, thưởng chiếu tướng."
    - "Về nhanh, giới hạn va chạm."
    - "DQN thay bảng bằng mạng."
  - "**Lời giải:** (a) đặt sai: thưởng thắng; (b) gặp khó: ràng buộc; (c) H4, phần IV." (hiện dần từng câu)
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** câu tự kiểm tra 1, 2 và 3 của ghi chú §6. Với (a) và (b), phân loại là đặt sai hay gặp khó; với (c), là hệ quả nào. Câu (a) giống Ví dụ 01.13: tác tử có thể thua nhiều ván; cờ vua viết được bằng $+1$ thắng, $-1$ thua, nên thưởng thắng ván là đủ; phần thưởng chiếu tướng thưởng một cách đạt, không thưởng điều cần đạt. Câu (b) là một ràng buộc an toàn trên xác suất va chạm: trộn hai chính sách với cùng một chính sách thứ ba làm đảo thứ tự ưu tiên giữa chúng (tiên đề độc lập; Bowling và cộng sự 2023, §7.2), nên phải giữ ràng buộc riêng. Câu (c): quá nhiều trạng thái để lưu riêng giá trị, mạng tổng quát hóa sang trạng thái chưa gặp: hệ quả H4, phần IV. Phân biệt (a) với (b): có hay không một phần thưởng trên chuyển xếp chính sách đúng như mục tiêu. (≈ 150 âm tiết)
- **Lý do:** "Câu hỏi:" duy nhất của mạch, ba kết quả cụ thể (NT33); lời giải nêu thẳng phân biệt (nhận xét Codex vòng 1, điều chỉnh 2), tên tiên đề vào ghi chú diễn giả; câu (c) chuyển từ `L01-7-03` (cổng NT). Câu hỏi giữ sau bản đồ các phần, vì câu (c) kiểm hệ quả. **Mục tiêu:** M8, M9. **Liên kết:** ← bảy phần; → bài tập.
- **Quyết định:** thêm; vòng sửa 1: thêm câu (c), lời giải không dùng tên tiên đề.

#### `L01-6-11` Bài tập: các cải tiến khác
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - "X học bảng xác suất thắng; O cố định, không hoàn hảo; hòa xấu như thua."
  - `ol` (a, b):
    - "Đề xuất cải tiến; nêu hệ quả và phần ứng với mỗi cách."
    - "Có cách tốt hơn để giải bài toán không?"
  - "**Gợi ý:** X đang thiếu thông tin gì, hay không lưu hết được gì?"
- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả (NT-RL-10):** Bài tập 01.17 của `exercises.md` (Sutton và Barto 2018, Bài tập 1.5), kiểm năng lực nối mỗi hệ quả với một phần. Gợi ý: biết $\sigma$ thì tính được giá trị bằng lập kế hoạch (H2); học $\sigma$ từ các ván rồi lập kế hoạch (H6); dùng đối xứng để giảm số thế cờ (H4). (≈ 70 âm tiết)
- **Lý do:** trang "Bài tập: …" của mạch, đề của `exercises.md`. **Mục tiêu:** M9. **Liên kết:** ← câu hỏi; → bài tập tổng hợp.
- **Quyết định:** sửa cũ `L01-7-04` (đề theo `exercises.md` 01.17).

#### `L01-6-12` Bài tập tổng hợp: thế cờ $p''$
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - hình: `ban-co-p-hai-phay.svg` (cột trái, rộng 260 px; vẽ mới, mục "Hình cần vẽ"): X ở ô 3, 4, 9; O ở ô 1, 5, 7; ô 2, 6, 8 trống.
  - "Ván này X đi trước, dùng mã hóa $(1,0,0)$."
  - `ol` (a, b, c):
    - "Tác tử, môi trường, ai đến phiên, $\mathcal A(p'')$."
    - "Chọn ô 5 sai ở đâu?"
    - "X đánh ô 6: phần thưởng, kết thúc, giá trị sau đó?"
- **Số đếm:** xem mục 4; trần 60 (bài tập, lời giải ở trang sau).
- **Ghi chú diễn giả:** Bài tập 01.10 của ghi chú, bài tổng hợp của bài; phần thưởng của X theo mã hóa $(1,0,0)$ (luật cố định: cuối mạch nội dung cuối). Câu (a) dùng mạch 2, câu (b) dùng định nghĩa chính sách, câu (c) dùng phần thưởng, lượt và giá trị. Gợi ý: kiểm tra cột 3–6–9 sau khi X đánh ô 6. (≈ 65 âm tiết)
- **Lý do:** bài tổng hợp có lời giải trên mặt trang (CLAUDE.md của học phần; luật cố định đặt ở cuối mạch 6). **Mục tiêu:** M1, M4, M5. **Liên kết:** ← bài tập 01.17; → lời giải.
- **Quyết định:** sửa cũ `L01-7-03` (bài tổng hợp mới, thế cờ $p''$; chuyển từ mạch tổng kết sang cuối mạch 6).

#### `L01-6-13` Bài tập tổng hợp: thế cờ $p''$, lời giải
- **Dữ liệu:** `data-buoc="bai-tap"`.
- **Mặt trang:**
  - "**Lời giải:**"
  - `ul` (mỗi dòng hiện dần):
    - "(a) Tác tử X; môi trường: bàn, luật, O; phiên X; $\mathcal A(p'')=\{2,6,8\}$."
    - "(b) Ô 5 có quân O: không hợp lệ."
    - "(c) X thắng cột 3–6–9, nhận $\tA{R_{t+1}}=1$."
    - "Hết ván, không còn thưởng nên giá trị là $0$."
- **Số đếm:** xem mục 4; trần 40.
- **Ghi chú diễn giả:** câu (a): chưa ai thắng, vì mỗi đường đã đầy (1–5–9, 3–5–7, 1–4–7) có cả X lẫn O. Câu (a): X đi trước và hai bên cùng ba quân, nên đến phiên X. Câu (b): quy tắc đặt xác suất lên một hành động ngoài $\mathcal A(p'')$ vi phạm Định nghĩa 01.11, nên không là chính sách. Câu (c): lượt kết thúc sau nước thắng. Câu (c): giá trị của trạng thái kết thúc bằng $0$ dưới mọi chính sách (Định nghĩa 01.13); phần thưởng $1$ đã nằm trong lợi tức của bước trước. (≈ 85 âm tiết)
- **Lý do:** lời giải một bước lập luận mỗi dòng, kết luận ngắn (CLAUDE.md của học phần). **Mục tiêu:** M1, M4, M5. **Liên kết:** ← đề; → tiêu đề mạch 7.
- **Quyết định:** thêm.

### Mạch 7. Tổng kết

`#/7`, `data-mach="tong-ket"`, 6 trang, 10 phút. Ghi chú: Tóm tắt chương, Câu hỏi ôn cuối chương, Hướng dẫn đọc thêm và tài liệu tham khảo. Không có khái niệm mới (NT15). Bài tổng hợp đã ở cuối mạch 6 (luật cố định).

**Câu chuyện.** Sơ đồ neo hiện đủ bảy phần tô, cùng câu trả lời có điều kiện cho câu hỏi trung tâm. Bảng kết quả ghi mỗi kết quả chính với giả thiết không được bỏ. Ba câu hỏi tự kiểm tra buộc sinh viên nêu kết quả đã dùng; trang bài tập về nhà xếp mỗi bài vào mạch cho kiến thức cuối cùng mà bài cần.

#### `L01-7-00` Tổng kết (điểm vào mạch 7)
- **Dữ liệu:** `data-buoc="tieu-de-mach"`, `section.strand-title`, `id="mach-7"`.
- **Mặt trang:** `span.strand-number` "7."; h2 "Tổng kết"; `p.strand-keys.strand-keys-list`: "vòng tương tác và tín hiệu học" · "phần thưởng từng bước và lợi tức cả lượt" · "chính sách, hàm giá trị và mô hình" · "điều kiện để lợi tức kỳ vọng biểu diễn mục tiêu".
- **Số đếm:** không tính (trang tiêu đề mạch).
- **Ghi chú diễn giả:** thừa hưởng: tám khái niệm, năm hệ thống, giả thuyết phần thưởng và bảy hệ quả. Việc của mạch: gom câu trả lời cho câu hỏi trung tâm, kèm điều kiện; ghi giả thiết không được bỏ của từng kết quả. Đầu ra: câu hỏi của hệ quả H1 về lượt dài và chính sách tốt nhất. (≈ 70 âm tiết)
- **Lý do:** NT15, NT-RL-18. **Mục tiêu:** khung. **Liên kết:** ← lời giải bài tổng hợp `L01-6-13`; → vấn đề trung tâm.
- **Quyết định:** sửa trang tiêu đề mạch tổng kết cũ.

#### `L01-7-01` Tổng kết: các thành phần mô tả bài toán
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - hình: `figure.trace-stack` `vong-tuong-tac-tong-ket-deck-base.svg` (hai khối trống) + `-l1` … `-l4` (hiện dần, mỗi lớp cùng một dòng bên phải: `-l1` chính sách, mô hình, lập kế hoạch, $A_t$, $O_t$; `-l2` $S_t$, $\tA{R_{t+1}}$ "đánh giá hành động"; `-l3` giá trị, hai nhánh cùng thưởng đầu; `-l4` dãy phần thưởng, mốc "$T\le L$", ngoặc lợi tức) (cột trái, rộng 560 px; đã vẽ từ sơ đồ neo đủ; $S_t$ trong khối môi trường, $O_t$ trên mũi tên về tác tử; ô chính sách "chọn hành động", ô giá trị "lợi tức kỳ vọng", ô mô hình viền đứt "dự báo bước tới", "tùy chọn", mũi tên "lập kế hoạch" từ ô mô hình tới ô chính sách; mũi tên phần thưởng "đánh giá hành động"; dưới dòng thời gian ngoặc ôm các phần thưởng còn lại, nhãn "lợi tức"; dải nhỏ hai nhánh từ cùng một thế cờ, cùng thưởng đầu, "thắng" và "thua"; mỗi vùng hiện cùng một dòng bên phải).
  - câu nối: "Cùng thưởng đầu, hai ván vẫn khác kết quả: cần lợi tức."
  - `ul` (4 mục, hiện dần):
    - "Tác tử nhận quan sát, chọn hành động theo chính sách."
    - "Môi trường trả phần thưởng và quan sát mới."
    - "Nếu lợi tức kỳ vọng xếp chính sách đúng theo mục tiêu: tối đa hóa nó."
    - "Chỉ xét lượt có độ dài bị chặn."
- **Số đếm:** xem mục 4; trần 60 (tiêu đề "Tổng kết: …").
- **Ghi chú diễn giả:** câu trả lời cho cả bài. Ranh giới tác tử–môi trường là quyền điều khiển; quan sát có thể khác trạng thái. Phần thưởng đánh giá hành động đã chọn, không chỉ ra hành động đúng. Giá trị gắn với chính sách: $v_{\pi_u}(q)=\tfrac12$, $v_{\pi_w}(q)=1$. Mô hình sai đưa X tới ô 1 thay vì ô 9. Điều kiện là giả thuyết phần thưởng (Sutton và Barto 2018, §3.2); ràng buộc an toàn là một trường hợp nó gặp khó (Bowling và cộng sự 2023). (≈ 120 âm tiết)
- **Lý do:** NT15 (vấn đề trung tâm có câu trả lời có điều kiện cho cả bài); sơ đồ neo đủ là quan hệ giữa các khái niệm (NT-RL-19, quan hệ đầy đủ ở Tổng kết). Bốn dòng trả lời thẳng câu hỏi trung tâm của `L01-1-07` bằng quan sát (không phải trạng thái), làm lớn nhất kỳ vọng và phạm vi lượt hữu hạn (nhận xét Codex vòng 1, điều chỉnh 4); vòng sửa 2: câu nối hai ván cùng thưởng đầu nêu lý do xét lợi tức; điều kiện của mục tiêu thành dấu hiệu kiểm được (xếp chính sách); chức năng của ba ô và vai trò lập kế hoạch ghi trên hình (nhận xét Codex mạch 7, mục 3.2). **Mục tiêu:** M1, M5, M6, M8. **Liên kết:** ← tiêu đề mạch; → bảng kết quả.
- **Quyết định:** sửa cũ `L01-7-01`.

#### `L01-7-02` Tổng kết: bảng kết quả
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - bảng:

    | Kết quả | Giả thiết không được bỏ | Công thức hoặc định nghĩa |
    |---|---|---|
    | hệ thức truy hồi | lượt kết thúc tại $T$ | (1) |
    | chính sách tất định | một hành động mỗi trạng thái | $\tC{\pi}(a\mid s)=1$ khi $a=\tC{\pi}(s)$ |
    | giá trị | chính sách, luật cố định | (2) |
    | kỳ vọng sau một nước | X theo $\tC{\pi}$, mô hình đúng | trung bình theo xác suất |
    | xếp chính sách | thưởng đúng mục tiêu | $\mathbb E_{\tC{\pi}}[\tB{G_0}]$ |

  - hiển thị (mỗi hàng hiện dần, hai khối hiện cùng hàng của nó): $$(1)\quad \tB{G_t}=\tA{R_{t+1}}+\tB{G_{t+1}},\qquad \tB{G_T}=0$$
  - hiển thị: $$(2)\quad \tD{v_\pi}(s)=\mathbb E_{\tC{\pi}}\big[\tB{G_t}\mid S_t=s\big]$$
- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả:** mỗi hàng một kết quả chính; vòng tương tác (ranh giới theo quyền điều khiển) đã ở trang trước. Hàng 1: bỏ giả thiết lượt hữu hạn thì tổng có thể không hội tụ, và cận $\lvert G_t\rvert\le LR_{\max}$ mất (hệ quả H1). Hàng 3: đổi chính sách thì giá trị đổi; đổi luật của O thì giá trị cũng đổi. Hàng 1: tách phần thưởng đầu khỏi tổng phần thưởng còn lại. Hàng 2: chính sách tất định vẫn là một phân phối hợp lệ. Hàng 3: một thế cờ có nhiều diễn biến, mỗi diễn biến một lợi tức và một xác suất; giá trị là trung bình theo xác suất. Hàng 4: lập kế hoạch tính đúng kỳ vọng sau mỗi nước khi mô hình đúng; cùng luật Tic-tac-toe, giả thiết sai về cách O trả lời làm X đánh giá sai các nước; với $\hat\sigma$, bốn kỳ vọng đều bằng $1$, và mô hình sai có thể làm đổi nước tốt nhất. Hàng 5: phần thưởng đặt sai không bác bỏ giả thuyết; mục tiêu thứ tự từ điển hay ràng buộc an toàn thì có. (≈ 100 âm tiết)
- **Lý do:** NT15, CLAUDE.md của học phần (bảng `Kết quả | Giả thiết không được bỏ | Công thức hoặc …`; bài không có thuật toán nên cột cuối ghi "định nghĩa"). **Mục tiêu:** M3, M4, M5, M6, M8. **Liên kết:** ← vấn đề trung tâm; → câu hỏi tự kiểm tra.
- **Quyết định:** sửa cũ `L01-7-02` (bỏ hàng sai phân thời gian và ε-tham lam). Vòng sửa 2: hai công thức chính ra hai khối hiển thị để còn bốn ký hiệu nội dòng; hàng truy hồi ghi "không chiết khấu"; hàng tất định nêu ý nghĩa thay hình thức bảng; hàng mô hình giải nghĩa $\sigma$ (toàn bài vòng 2; mạch 7, mục 3.3).

#### `L01-7-03` Tổng kết: câu hỏi tự kiểm tra
- **Dữ liệu:** `data-buoc="cau-hoi"`.
- **Mặt trang:**
  - hộp: "**Câu hỏi:** trả lời và nêu kết quả đã dùng."
  - `ol` (hiện dần từng câu):
    - "O thắng ngay khi được; X giữ $\tC{\pi_w}$. Mô hình và giá trị ở $p$ đổi thế nào?"
    - "“X vừa thắng nên thế kết thúc có giá trị dương.” Sai ở đâu?"
    - "Ở $p'$, mục tiêu chỉ là thắng nhiều nhất. Phạt thua ngang thưởng thắng có giữ đúng nước?"
- **Số đếm:** xem mục 4; trần 60 (tiêu đề "Tổng kết: …").
- **Ghi chú diễn giả (lời giải):** câu 1 (câu ôn 1 của ghi chú): sau nước 1, 4, 6, O đánh ô 9 và thắng, nên ba kỳ vọng thành $0$, nước 9 vẫn cho $1$; mô hình của X phải đổi, giá trị dưới $\pi_w$ đổi theo, $v_{\pi_w}(p)=\tfrac14(0+0+0+1)=\tfrac14$ thay cho $\tfrac23$; $\pi_w$ không dùng $\sigma$ nên có thể giữ nguyên (Định nghĩa 01.15). Sau X 9, O không thắng ngay được và X còn hai đường thắng, nên kết quả không phụ thuộc O chọn thế nào ở các ô còn lại. Câu 2 (câu ôn 2): phần thưởng $1$ nằm trong $G_t$ của thế cờ trước nước thắng; thế cờ sau nước thắng là trạng thái kết thúc, giá trị $0$ (Định nghĩa 01.13). Câu 3: không giữ. Với mục tiêu chỉ tối đa xác suất thắng, phạt thua ngang thưởng thắng làm đổi thứ tự ưu tiên: ở $p'$ nước được chọn đổi từ ô 6 sang ô 4. Nếu mục tiêu cũng đổi thành vừa thắng vừa tránh thua thì $(1,0,-1)$ lại là phần thưởng đúng cho mục tiêu đó: hai mã hóa là hai mục tiêu khác nhau. Đặt sai là khi có phần thưởng đúng cho mục tiêu mà người thiết kế chọn số khác, như thưởng ăn quân (Ví dụ 01.12, 01.13). (≈ 165 âm tiết)
- **Lý do:** câu hỏi tự kiểm tra của NT15 (ba câu khái niệm); câu nối hệ quả với phần chuyển sang `L01-6-10` (c), thay bằng câu phân biệt đổi mã hóa với đặt sai (cổng NT; nhận xét Codex vòng 1, mạch 6); vòng sửa 2: câu 1 khôi phục thế cờ $p$ và $\pi_w$ của câu ôn 1, câu 2 về dạng định tính (TB32), câu 3 cố định mục tiêu để có một kết luận (toàn bài vòng 2; mạch 7, mục 3.4). **Mục tiêu:** M5, M6, M8. **Liên kết:** ← bảng kết quả; → bài tập về nhà.
- **Quyết định:** sửa cũ `L01-7-05`.

#### `L01-7-04` Bài tập về nhà
- **Dữ liệu:** `data-buoc="tong-ket"`.
- **Mặt trang:**
  - bảng `Mục | Bài tập` (theo bảng mạch của `exercises.md`):

    | Mục | Bài tập |
    |---|---|
    | 2. Tác tử, môi trường và tín hiệu học | ghi chú 01.1, 01.2 |
    | 3. Phần thưởng và lợi tức | ghi chú 01.3, 01.4, 01.11 |
    | 4. Chính sách, hàm giá trị và mô hình | 01.14, 01.15, 01.16 <br> ghi chú 01.5–01.8, 01.10 |
    | 5. Ứng dụng của Học tăng cường | ghi chú 01.12, 01.13 |
    | 6. Giả thuyết phần thưởng và các phần của học phần | 01.17 <br> ghi chú 01.9 |

  - liên kết: "Ghi chú bài giảng · Bài tập" (`material-viewer.html?doc=materials/lec-01/lecture-note.md&deck=lecture-01-gioi-thieu-hoc-tang-cuong.html` và `…doc=materials/lec-01/exercises.md…`)
- **Số đếm:** xem mục 4; trần 60. `CELL6` không áp cho trang bài tập về nhà.
- **Ghi chú diễn giả:** mỗi bài xếp vào mạch cung cấp kiến thức cuối cùng mà bài cần, theo bảng mạch của `exercises.md`. Bài 01.14–01.17 lấy từ chương 1 của Sutton và Barto (Bài tập 1.3, 1.1, 1.2, 1.5); bài của ghi chú là bài tập củng cố có lời giải thu gọn. Bài 01.10 là bài tổng hợp đã giải trên lớp. (≈ 70 âm tiết)
- **Lý do:** CLAUDE.md của học phần (bảng `Mục | Bài tập`, liên kết xem tài liệu). **Mục tiêu:** khung. **Liên kết:** ← câu hỏi tự kiểm tra; → tài liệu.
- **Quyết định:** sửa cũ `L01-7-06` (số bài theo thứ tự xuất hiện của `exercises.md`, điều phối viên 2026-12-26).

#### `L01-7-05` Tài liệu tham khảo
- **Dữ liệu:** `data-buoc="tai-lieu"`.
- **Mặt trang:**
  - `ul`:
    - "Sutton và Barto (2018). *Reinforcement Learning: An Introduction*, §1.1–1.5, §3.1–3.2, Chương 16."
    - "Silver và cộng sự (2016); Mnih và cộng sự (2015); Ouyang và cộng sự (2022)."
    - "Bowling và cộng sự (2023). *Settling the reward hypothesis*."
    - "Skalse và cộng sự (2022); Abel và cộng sự (2021)."
  - "Khi lượt dài tùy ý, tổng phần thưởng có thể không hữu hạn." (cả câu là liên kết `lecture-02-…html`, tên tệp theo deck Bài 02 hiện có)
- **Số đếm:** xem mục 4; trần 60.
- **Ghi chú diễn giả:** tên đầy đủ theo danh mục của ghi chú: Sutton, R. S. và Barto, A. G., ấn bản 2, MIT Press; Tesauro (1995) cho TD-Gammon; Theocharous, Thomas và Ghavamzadeh (2015) cho quảng cáo; Clark và Amodei (2016) cho CoastRunners; Vamplew và cộng sự (2022) cho thứ tự từ điển; Altman (1999) cho ràng buộc; Reddy và cộng sự (2016) cho Tình huống 01.6. Dòng cuối nối hệ quả H1 với bài sau mà không nêu tên bài (luật cố định). (≈ 110 âm tiết)
- **Lý do:** CLAUDE.md của học phần (trang cuối; NT-RL-9). **Mục tiêu:** khung. **Liên kết:** ← bài tập về nhà; → Bài 02.
- **Quyết định:** sửa cũ `L01-7-07` (danh mục mới).

## 4. Mật độ đo từng trang

Đo bằng `scratchpad/lec01/g4/dem_mat_do.py` (hàm đếm của `deck_lint.py`) trên bản vòng sửa 4. Cột "Số" = âm tiết ngoài KaTeX + công thức nội dòng + chữ trong bảng + nhãn hình dài hơn 5 âm tiết. Trang tiêu đề mạch và bìa không đếm. Hình chưa vẽ hay chưa sửa nhãn (mục "Hình cần vẽ", 36–49) tính 0 nhãn dài; người vẽ giữ mọi nhãn ≤ 5 âm tiết.

| Trang | Số | Trần | Nội dòng | Hình |
|---|---:|---:|---:|---|
| `L01-1-01` | — | — | — | — |
| `L01-1-02` | 40 | 40 | 4 |  |
| `L01-1-03` | 48 | 60 | 0 |  |
| `L01-1-04` | 52 | 60 | 0 |  |
| `L01-1-05` | 0 | 60 | 0 | có |
| `L01-1-06` | 27 | 30 | 0 | có |
| `L01-1-07` | 30 | 30 | 0 | có |
| `L01-2-00` | — | — | — | — |
| `L01-2-01` | 23 | 30 | 1 | có |
| `L01-2-02` | 39 | 40 | 2 |  |
| `L01-2-03` | 30 | 40 | 0 |  |
| `L01-2-04` | 29 | 30 | 2 | có |
| `L01-2-05` | 30 | 30 | 3 | có |
| `L01-2-06` | 27 | 30 | 3 | có |
| `L01-2-07` | 20 | 40 | 0 |  |
| `L01-2-08` | 25 | 30 | 1 | có |
| `L01-2-09` | 40 | 40 | 0 |  |
| `L01-2-10` | 58 | 60 | 0 |  |
| `L01-2-11` | 48 | 60 | 0 |  |
| `L01-2-12` | 35 | 40 | 0 |  |
| `L01-2-13` | 57 | 60 | 2 |  |
| `L01-3-00` | — | — | — | — |
| `L01-3-01` | 23 | 30 | 2 | có |
| `L01-3-02` | 29 | 40 | 3 |  |
| `L01-3-03` | 39 | 40 | 1 |  |
| `L01-3-04` | 18 | 30 | 3 | có |
| `L01-3-05` | 26 | 30 | 2 | có |
| `L01-3-06` | 20 | 30 | 3 | có |
| `L01-3-07` | 29 | 40 | 2 |  |
| `L01-3-08` | 28 | 30 | 2 | có |
| `L01-3-09` | 55 | 60 | 0 | có |
| `L01-3-10` | 39 | 60 | 4 |  |
| `L01-4-00` | — | — | — | — |
| `L01-4-01` | 30 | 30 | 0 | có |
| `L01-4-02` | 39 | 40 | 3 |  |
| `L01-4-03` | 30 | 40 | 0 |  |
| `L01-4-04` | 28 | 30 | 4 | có |
| `L01-4-05` | 13 | 30 | 1 | có |
| `L01-4-06` | 39 | 40 | 4 |  |
| `L01-4-07` | 23 | 30 | 2 | có |
| `L01-4-08` | 26 | 30 | 1 | có |
| `L01-4-09` | 29 | 30 | 2 | có |
| `L01-4-10` | 27 | 30 | 2 | có |
| `L01-4-11` | 38 | 40 | 0 |  |
| `L01-4-12` | 30 | 30 | 0 | có |
| `L01-4-13` | 60 | 60 | 0 |  |
| `L01-4-14` | 30 | 40 | 2 |  |
| `L01-4-15` | 60 | 60 | 0 |  |
| `L01-5-00` | — | — | — | — |
| `L01-5-01` | 25 | 30 | 0 | có |
| `L01-5-02` | 59 | 60 | 1 | có |
| `L01-5-03` | 59 | 60 | 0 | có |
| `L01-6-00` | — | — | — | — |
| `L01-6-01` | 40 | 40 | 1 |  |
| `L01-6-02` | 38 | 40 | 0 |  |
| `L01-6-03` | 22 | 30 | 3 | có |
| `L01-6-04` | 33 | 40 | 2 |  |
| `L01-6-05` | 30 | 30 | 0 | có |
| `L01-6-06` | 60 | 60 | 0 | có |
| `L01-6-07` | 25 | 30 | 0 | có |
| `L01-6-08` | 27 | 30 | 0 | có |
| `L01-6-09` | 9 | 30 | 0 | có |
| `L01-6-10` | 39 | 40 | 0 |  |
| `L01-6-11` | 52 | 60 | 0 |  |
| `L01-6-12` | 35 | 60 | 2 | có |
| `L01-6-13` | 40 | 40 | 3 |  |
| `L01-7-00` | — | — | — | — |
| `L01-7-01` | 56 | 60 | 0 | có |
| `L01-7-02` | 60 | 60 | 0 |  |
| `L01-7-03` | 60 | 60 | 3 |  |
| `L01-7-04` | 58 | 60 | 0 |  |
| `L01-7-05` | 59 | 60 | 0 |  |

Trang đếm: 65; trung vị 30 (trần deck 30, NT17); trang ≤ 30: 33; trang trên 30: 32; không trang nào vượt trần lint. Trang có hình: 33, trung vị 27. Mọi trang ≤ 4 công thức nội dòng, ≤ 2 công thức hiển thị; mọi danh sách ≤ 4 mục, trừ trang mục tiêu thứ nhất `L01-1-03` (5 dòng; luật cố định cho trang mục tiêu 3–5 dòng, mục 8, điểm 4). `CELL6` còn báo ở trang bài tập về nhà (`L01-7-04`), nơi lint không áp quy tắc này. Trung vị đúng bằng trần: người viết deck không thêm chữ vào trang ≤ 30 mà không bớt ở trang khác.


## 5. Hình dùng trên từng trang

Mọi hình nằm trong `img/lec-01/`; bề rộng là bề rộng hiển thị trong khung 1280×720. Cỡ chữ đã đo ở G2 (`scratchpad/lec01/g2/hinh.md`). Cột "Tình trạng": "có" = tệp có sẵn, dùng nguyên; "đã vẽ" = tệp vẽ sau vòng sửa 1 hay 2 (bảng `g2/hinh.md`, `g2/hinh-loB.md`), dùng nguyên; "sửa" = tệp có sẵn cần sửa nhãn hay thêm lớp; "vẽ mới" = chưa có tệp. Đặc tả của mọi tệp "sửa" và "vẽ mới" ở mục "Hình cần vẽ"; việc còn lại sau vòng sửa 3 và 4 là mục 36–49.

| Trang | Hình | Bề rộng | Tình trạng | Ghi chú |
|---|---|---:|---|---|
| `L01-1-05` | `noi-dung-deck.svg` | 1000 | sửa | sáu khối nối bằng đường liên tục, dòng nhu cầu dưới mỗi tên mạch |
| `L01-1-06` | `ban-co-p-de-doa-deck-base.svg` + `-l0` … `-l4` | 340 | sửa | đã vẽ nền, `-l0` … `-l3`; vòng sửa 3: nhãn mới ở `-l2`, lớp mới `-l4` (hai nhánh sau X 4) |
| `L01-1-07` | `ban-co-p.svg` | 200 | có | nhắc thế cờ $p$; bản có nhãn đe dọa chỉ 10 px ở 200 px |
| `L01-2-01` | `vong-tuong-tac-don-deck-base.svg` + `-l1` | 700 | đã vẽ | sơ đồ neo rút gọn, lớp tác tử |
| `L01-2-04` | `vong-tuong-tac-don-deck-base.svg` + `-l2`, `-t1` … `-t3` | 620 | đã vẽ | lớp môi trường; ba nhịp thời gian |
| `L01-2-05` | `day-tuong-tac-p-q-deck-base.svg` + `-l1`, `-l2` | 900 | sửa | đã vẽ; vòng sửa 3: nhãn "phản hồi" trên "O 1" ở `-l1` |
| `L01-2-06` | `robot-four-cells-deck.svg` | 900 | sửa | đã vẽ; vòng sửa 3: "cùng thấy sạch", "không biết còn mấy ô" |
| `L01-2-08` | `hai-van-r1-deck.svg`, `learning-signals-deck.svg` | 860 | đã vẽ | hai ván cùng $R_1=0$; ba dạng học có mục đích |
| `L01-3-01` | `vong-tuong-tac-don-deck-base.svg` + `-l3` | 640 | đã vẽ | lớp phần thưởng |
| `L01-3-04` | `delayed-reward-deck-base.svg` + `-l1`, `-l2` | 900 | đã vẽ | thay `delayed-reward.svg`; hai hàng chung cột thời gian |
| `L01-3-05` | `delayed-reward-deck-l3.svg` | 760 | đã vẽ | hai tổng $G_0$ dưới hai hàng |
| `L01-3-06` | `truc-loi-tuc-deck-base.svg` + `-l1`, `-l2` | 820 | đã vẽ | trục ba mốc, ba ngoặc, hai cách lấy sai |
| `L01-3-08` | `can-loi-tuc-deck.svg` | 640 | sửa | đã vẽ; vòng sửa 3: nhãn "ván từ $p$", "X đi tối đa 5" |
| `L01-3-09` | `cung-nuoc-4-deck.svg` | 520 | đã vẽ | hai nhánh cùng nước X 4 |
| `L01-4-01` | `vong-tuong-tac-don-deck-l5.svg`, `ban-co-q-deck.svg` | 380, 220 | đã vẽ | lớp chính sách; bàn $q$ thu gọn |
| `L01-4-04` | `chinh-sach-hai-the-co-deck-l2.svg` → `-l1` → `-base` | 760 | sửa | đã vẽ; vòng sửa 3: ở `-l1` thay "ưu tiên ô nhỏ" bằng "không thắng: chặn ô 9", "không có nước thắng" |
| `L01-4-05` | `vong-tuong-tac-don-deck-l6.svg` | 640 | đã vẽ | lớp giá trị, hai kết quả $1$, $0$ |
| `L01-4-07` | `cay-mot-muc-q-deck-base.svg` + `-l1`, `-l2`, `-l3` | 560 | sửa | thêm `-l2`, `-l3`: nhãn cạnh theo từng chính sách |
| `L01-4-08` | `gia-tri-robot-deck.svg` | 620 | sửa | đã vẽ; vòng sửa 3: nhãn "xuất phát, còn rác" |
| `L01-4-09` | `ky-vong-bon-nuoc-p-deck-base.svg` + `-l1`, `-l2` | 760 | sửa | đã vẽ (`-l1` cũ nay là `-l2`); vòng sửa 3: nhãn "O chặn 4–5–6" ở nền |
| `L01-4-10` | `mo-hinh-mot-buoc-deck.svg` | 760 | đã vẽ | một bước $p$ → $q$ qua khối mô hình |
| `L01-4-12` | `mo-hinh-sai-deck-base.svg` + `-l1`, `-l2` | 760 | sửa | đã vẽ; tệp không hậu tố chỉ dùng cho ghi chú; vòng sửa 3: hàng X 6 "O 1, X 4 hay 9 thắng" |
| `L01-5-01` | `instructgpt-vong-tuong-tac-deck-base.svg` + `-l1` … `-l4` | 760 | sửa | đã vẽ; vòng sửa 3: nhãn "học từ người so sánh" ở `-l2` |
| `L01-5-02` | `cat-thuong-dqn-deck.svg` + `-l1` | 620 | sửa | đã vẽ; vòng sửa 3: hai dòng "dương → $+1$", "âm → $-1$" trong khối cắt |
| `L01-5-03` | `bon-khung-atari-deck.svg` + `-l1` … `-l3` | 760 | đã vẽ | bốn khung, quả bóng |
| `L01-6-03` | `cay-p-phay-x6-deck.svg` + `-l1`, `-l2` | 520 | sửa | nút "X 4 hay 9", nút "O 4"; lớp đường thắng, đường thua |
| `L01-6-05` | `dat-sai-deck-base.svg` + `-l1` | 860 | đã vẽ | hai hàng ba khối, nhánh sửa |
| `L01-6-06` | `hai-lich-su-huong-deck.svg` + `-l1` | 420 | đã vẽ | hai lịch sử cùng chuyển hiện tại |
| `L01-6-07` | `he-qua-cac-phan-deck-g1.svg` … `-g4` | 1000 | sửa | đã vẽ bốn nhóm; vòng sửa 3: cột "vì" của H1, H3, H5, H7 (sửa cả `-base`) |
| `L01-6-08` | `bandit-quang-cao-deck-base.svg` + `-l1`, `-l2` | 860 | sửa | đã vẽ; vòng sửa 3: "giá trị: xác suất nhấp" ở nền, "thử mẫu khác" ↔ "dùng mẫu tốt" ở `-l2` |
| `L01-6-09` | `he-qua-cac-phan-deck-base.svg` + `-l1` | 1000 | sửa | lớp chỉ thêm cột phần, bỏ cột bài |
| `L01-6-12` | `ban-co-p-hai-phay.svg` | 260 | đã vẽ | thế cờ $p''$ |
| `L01-7-01` | `vong-tuong-tac-tong-ket-deck-base.svg` + `-l1` … `-l4` | 560 | đã vẽ | tệp không hậu tố là hình đủ, không dùng trên trang |

Mạch nào cũng có ít nhất một hình (NT29): mạch 2 có 6, mạch 3 có 7, mạch 4 có 10, mạch 5 có 3, mạch 6 có 7. `deck_lint.py` chỉ coi `svg` hay `img` là hình (`slide_fig`). Lớp `vong-tuong-tac-deck-l1` … `-l7` của sơ đồ neo đủ không còn dùng trên deck (mục 1.4). Bốn điểm tựa trực quan dùng lại xuyên bài: bàn $p$, $q$ (`L01-1-06`, `L01-2-05`, `L01-4-01`, `L01-4-09`, `L01-4-10`, cùng hướng bàn và số ô); hai ván thắng, thua (`L01-2-08`, `L01-3-04`, `L01-3-05`, `L01-7-01`); cây diễn biến với xác suất trên cạnh, kết quả ở lá, kỳ vọng ở gốc (`L01-4-07`, `L01-4-09`, `L01-6-03`); vòng tương tác giữ vị trí khối, mũi tên và màu (`L01-2-01` … `L01-4-05`, `L01-5-01`, `L01-7-01`). Hình của deck cũ không còn dùng (`so-do-neo-*.svg`, `cay-tro-choi-p-slide.svg`, `tinh-nguoc-p.svg`, `thanh-xac-suat-epsilon.svg`, `explore-exploit.svg`, `cap-nhat-*.svg`, `y-tuong-cap-nhat.svg`, `chinh-sach-long-nhau-deck.svg`, `ban-co-p-phay.svg`, `delayed-reward.svg`, `learning-signals.svg`, `robot-four-cells-slide.svg` trên deck, và các tệp khác) chờ dọn ở G6; ghi chú vẫn có thể dùng một số tệp, nên không xóa trước khi đối chiếu với `lecture-note.md`.


## 6. Số trang và thời lượng

| Mạch | Trang tiêu đề | Trang nội dung | Cộng | Phút |
|---|---:|---:|---:|---:|
| 1. Mở đầu | 0 | 7 | 7 | 9 |
| 2. Tác tử, môi trường và tín hiệu học | 1 | 13 | 14 | 23 |
| 3. Phần thưởng và lợi tức | 1 | 10 | 11 | 18 |
| 4. Chính sách, hàm giá trị và mô hình | 1 | 15 | 16 | 28 |
| 5. Ứng dụng của Học tăng cường | 1 | 3 | 4 | 6 |
| 6. Giả thuyết phần thưởng và các phần của học phần | 1 | 13 | 14 | 26 |
| 7. Tổng kết | 1 | 5 | 6 | 10 |
| **Cộng** | **6** | **66** | **72** | **120** |

Thời lượng trong mạch: trang tiêu đề 0,5 phút; trang định nghĩa và trang ví dụ, phi ví dụ 1,5–2 phút; trang ví dụ tính tay 2,5–3 phút; trang câu hỏi 1,5 phút; trang bài tập 1 phút (bài làm thêm thuộc 30 phút luyện tập ngoài deck); bài tổng hợp hai trang 4 phút. Mạch 4 dài nhất vì có ba cụm khái niệm tầng đầy đủ; mạch 6 có hai trang ví dụ tính tay và hai trang bài tổng hợp.

## 7. Lệch so với dàn ý và bản giao việc

1. **72 trang** thay vì 70 của dàn ý (§2 của `outline.md`): mạch 6 thêm trang hệ quả (vì → hệ quả) và tách bài tổng hợp thành đề và lời giải để giữ trần 40; mạch 5 còn 4 trang. Không còn trang dự phòng.
2. **Số trang theo mạch** đổi so với các bảng trang ở §2 của dàn ý (bảng đó còn ghi kế hoạch trang cũ; không sửa trong lượt này vì brief chỉ cho sửa các dòng lỗi thời đã nêu). Storyboard này là kế hoạch trang hiện hành.
3. **Chín mục tiêu** trên hai trang thay vì tám dòng của dàn ý: ghi chú 8762df5 có chín mục tiêu (NT11 giữ đủ nghĩa từng mục tiêu).
4. **Định nghĩa 01.10 không có trang riêng:** $\sigma$ vào `L01-2-07`, luật một bước vào ghi chú diễn giả `L01-4-09`, $L=5$ vào hình và dòng thế số của `L01-3-08`.
5. **Liên hệ thực tế** là một bảng chung mỗi mạch (`L01-2-11`, `L01-3-09`, `L01-4-13`) theo NT-RL-19, không phải một dòng ở mỗi cụm như dàn ý.
6. **Trang bài tập của mạch 2, 3, 5** dùng bài của ghi chú (01.2, 01.3, 01.12), vì `exercises.md` không có bài nào ở ba mạch đó (NT-RL-14 b10 lệch).
7. **Bài tổng hợp** (ghi chú 01.10, thế cờ $p''$) ở cuối mạch 6 theo luật cố định, không ở mạch tổng kết như dàn ý và deck cũ.
8. **Ví dụ của mạch 5** là InstructGPT làm từng bước thay vì TD-Gammon và AlphaGo: InstructGPT nối được ranh giới tác tử–môi trường (mô hình phần thưởng thuộc môi trường) và lợi tức một bước; TD-Gammon và AlphaGo vào bảng `L01-5-02`. "Câu hỏi:" của mạch 5 là hộp hiện dần ở `L01-5-02`.
9. **Thứ tự cụm giá trị:** định nghĩa (`L01-4-06`) đứng trước ví dụ tính tay (`L01-4-07`), theo bảng 1.6 và NT-RL-19 (vòng sửa 1, nhận xét Codex điều chỉnh 8); ghi chú đặt Ví dụ 01.7 trước Định nghĩa 01.13. Dòng thế số của (4.1) dùng $v_{\pi_w}(q)=1$, có một diễn biến, để không lấy trước phép tính của trang ví dụ.
10. **Câu hỏi của mạch 3, 5, 6** là câu có một kết quả cụ thể, không phải trắc nghiệm; câu hỏi của mạch 3 nằm ở `L01-3-06` (vòng sửa 2). Mạch 2 có trắc nghiệm với hai nhầm lẫn của Sutton và Barto (2018, §3.1); mạch 4 có trắc nghiệm trên nhầm lẫn giá trị với mô hình và chính sách (câu tự kiểm tra 3 của ghi chú §4; cổng NT, vòng sửa 1), câu về tính tất định chuyển sang Bài tập 01.5 và mặt trang `L01-4-04`.
11. **Câu hỏi tự kiểm tra** (`L01-7-03`) đổi tiêu đề thành "Tổng kết: câu hỏi tự kiểm tra" để lint áp trần 60, như Bài 03.
12. **Hình:** `robot-four-cells-slide.svg` của deck cũ thay `robot-four-cells.svg` ở `L01-2-06` (nhãn của tệp sau dài hơn 5 âm tiết). Vòng sửa 1 thêm năm hình mới và hai lần sửa nhãn (mục 5, mục "Hình cần vẽ").
13. **Các dòng đã sửa trong `outline.md`** (lượt này): thế cờ $u$ đổi thành $p''$ ở các dòng G03, số liệu và bài 01.10, với $\mathcal A(p'')=\{2,6,8\}$; Bài tập 01.4 câu (b) và 01.11 câu (c) ghi là đã bỏ; Bài tập 01.8 câu (b) ghi là gộp vào đề; các dòng `exercises.md` theo thứ tự xuất hiện 01.14 (mạch 4), 01.15 (mạch 4), 01.16 (mạch 4), 01.17 (mạch 6); dòng tham chiếu của các mạch M1, M4, M5. Robot đã dùng $L=4$ trong dàn ý nên không cần sửa.
14. **Gộp trang mở cụm với trang định nghĩa** ở `L01-2-04` (môi trường) và `L01-2-08` (tín hiệu học), lệch NT-RL-19 (mở, định nghĩa, ví dụ và phi ví dụ, tính chất trên 3–4 trang): trần 72 trang không cho thêm trang; nhu cầu nằm ở câu nối và ở hình trên cùng trang.
15. **Lập kế hoạch** (Định nghĩa 01.15 định nghĩa cùng mô hình) lên mặt trang ở `L01-4-12`, nơi X dùng dự báo để chọn; `L01-4-10` chỉ còn một phần tử mới (vòng sửa 2).
16. **Bài toán chọn lặp lại một bước một trang** (`L01-6-08`, tầng gọn): khái niệm chỉ minh họa nhánh H3 của hình hệ quả; định nghĩa, ví dụ đủ dữ kiện và phi ví dụ trên cùng trang, tên tiếng Anh ở tiêu đề để giữ trần 40.
17. **Thứ tự cuối mạch 6:** hệ quả (`L01-6-07`) → bài toán chọn lặp lại một bước trên nhánh H3 (`L01-6-08`) → bảy phần (`L01-6-09`) → câu hỏi (`L01-6-10`). Nhận xét Codex vòng 1 đề nghị đặt câu hỏi "đặt sai hay gặp khó" trước hình hệ quả; câu hỏi giữ sau bản đồ vì câu (c) mới kiểm hệ quả H4 (cổng NT), và mạch 6 nay chỉ khép một lần, ở bản đồ.
18. **Mở cụm mô hình** (`L01-4-09`) bằng hình bốn kỳ vọng ở $p$ thay lớp `-l7` của sơ đồ neo (nhận xét Codex vòng 1, điều chỉnh 1).
19. **Ví dụ tính tay của mạch 3** (`L01-3-07`) tính ngược trên ván X 4, O 1, X 6 (TB25); robot còn một hàng kết quả ở `L01-3-09`, nên không còn ngoại lệ ví dụ trên môi trường phụ.
20. **Phát biểu giả thuyết** (`L01-6-01`) giữ "có thể hiểu" của nguồn; bảng thành phần đổi thành công thức có nhãn số hạng và dòng chú giải; vòng sửa 2 rút chú giải còn "kỳ vọng", "lợi tức", "phần thưởng" để giữ trần 40.
21. **Mạch 3 bố trí lại trong 11 trang** (vòng sửa 2, nhận xét Codex mạch 3, mục 4): câu hỏi của cũ `L01-3-09` về `L01-3-06` thay hàng phi ví dụ tổng quá khứ; cận tách khỏi `L01-3-07` thành `L01-3-08`; bảng liên hệ thực tế sang `L01-3-09`, thêm hàng robot và hình hai nhánh cùng nước 4. Mã trang giữ nguyên, nội dung đổi chỗ.
22. **Sơ đồ neo rút gọn** `vong-tuong-tac-don-deck-*` ở các trang mở cụm (mục 1.4): sơ đồ đủ chỉ ở `L01-7-01`.
23. **Trang ví dụ của cụm môi trường** (`L01-2-05`) mang thêm phi ví dụ sổ ghi; `L01-2-07` thành trang phân loại (GC-RL-23: ví dụ, phi ví dụ trước phân loại).
24. **Bài tập trên mặt trang diễn đạt lại đề nguồn** ở ba chỗ, lời giải không đổi: `L01-4-15` nêu hành vi thăm dò và cụ thể hóa câu (b) của Bài tập 01.14; `L01-5-03` thêm ba dữ kiện của Bài tập 01.12 và đổi thứ tự câu (câu phần thưởng khi học đặt cuối); `L01-3-10` giữ miền $t=0,1,2,3$ của Bài tập 01.3.
25. **Bỏ cột bài trên lớp `he-qua-cac-phan-deck-l1.svg`** (nhận xét Codex mạch 6, mục 3.4): luật cố định cho phép số bài trên hình các phần nhưng không bắt buộc; bỏ để đủ chỗ cho bảy quan hệ; số bài vào ghi chú diễn giả `L01-6-09`.
26. **Câu hỏi tự kiểm tra `L01-7-03`** theo phương án của nhận xét Codex mạch 7 (khôi phục $p$, $\pi_w$; cố định mục tiêu ở câu 3) thay phương án lời của nhận xét toàn bài vòng 2; hai phương án cùng ý, phương án mạch 7 có kết luận xác định.
27. **Hàng mô hình của bảng `L01-7-02`** gộp hai đề xuất: kết quả "kỳ vọng sau một nước" (toàn bài vòng 2), giả thiết "mô hình đúng" và "luật và $\sigma$ của O" (mạch 7).

## 8. Điểm chưa chắc cho điều phối viên

1. **Trung vị mật độ 30**, đúng bằng trần deck; 33 trang ≤ 30, đúng số cần. Người viết deck thêm chữ ở đâu thì phải bớt ở trang khác; trang sát 30 là `L01-1-07`, `L01-2-03`, `L01-4-01`, `L01-4-03`, `L01-4-14`, `L01-6-05`. Ở `L01-1-07`, nhãn "thế cờ p, đến phiên X" của `ban-co-p.svg` (6 âm tiết) được đếm 6; tách nhãn thành hai dòng thì trang còn 24.
2. **Câu nối** (cổng NT, N1): đặt ở trang mở cụm, trang đổi đối tượng và trang mở mạch (`L01-2-04`, `L01-2-06`, `L01-2-08`, `L01-3-01`, `L01-3-04`, `L01-4-09`, `L01-4-12`, `L01-5-01`, `L01-6-01`, `L01-6-03`, `L01-6-05`, `L01-6-06`, `L01-6-07`, `L01-6-09`, `L01-7-01`).
3. **Cột bài trên lớp `he-qua-cac-phan-deck-l1.svg`** bỏ theo nhận xét Codex mạch 6 (mục 7, điểm 25); vòng sửa 1 giữ theo quyết định của điều phối viên. Điều phối viên giữ lại cột bài thì `L01-6-09` vẫn dưới trần.
4. **Trang mục tiêu thứ nhất có 5 dòng**: luật cố định cho trang mục tiêu 3–5 dòng, không chịu trần 4 mục; trang mục tiêu có trần 60.
5. **Mười bảy hình mới và chín hình sửa** (mục "Hình cần vẽ", 10–35) phải có trước khi dựng deck. Số đếm hiện tính nhãn của chúng bằng 0; người vẽ giữ mọi nhãn ≤ 5 âm tiết. Nhãn dài hơn làm vượt trần ở các trang có hình gần 30.
6. **`L01-6-06` dùng tiêu đề "So sánh: …"** để có trần 60 cho bảng bốn trường hợp kèm hình.
7. **Bài tập 01.10 câu (a) của ghi chú** suy "X đi trước" từ việc hai bên cùng ba quân; ghi chú đã thêm "Ván này X đi trước."; mặt trang `L01-6-12` thêm "dùng mã hóa $(1,0,0)$" theo đề nguồn.
8. **Bài tập 01.14 và 01.17 của `exercises.md`** mô tả người chơi có thăm dò và cập nhật ước lượng (Sutton và Barto, §1.5); mặt trang chỉ giữ phần đề không cần thuật toán, không tả luật cập nhật.
9. **Hai đề xuất trái nhau giữa hai báo cáo** đã chọn một: vị trí của định nghĩa lập kế hoạch (`L01-4-12`, không `L01-4-11`), phương án câu hỏi `L01-7-03` (mạch 7); lý do ở mục 7 và bảng xử lý.

## 9. Bài học từ Bài 01–04 áp vào storyboard

- **Kể lại khái niệm từ mặt trang:** mỗi khái niệm tầng đầy đủ có trang định nghĩa (thuộc tính thiết yếu in đậm) và trang ví dụ và phi ví dụ dạng bảng, với cột hay dòng "vi phạm" ≤ 6 âm tiết (`L01-2-03`, `-2-07`, `-2-09`, `-3-03`, `-3-06`, `-4-03`, `-4-08`, `-4-11`).
- **Đọc số hạng của công thức chính:** (3.1) và (4.1) có nhãn số hạng, dòng chú giải, dòng thế số từ ví dụ của mạch và dòng "Trực quan." (`L01-3-05`, `L01-4-06`); (3.2) có dòng chứng minh, bảng tính ngược và cận có lý do (`L01-3-07`); giả thuyết phần thưởng có công thức với nhãn ba thành phần (`L01-6-01`).
- **Câu nối:** ở trang mở cụm, trang đổi đối tượng và trang mở mạch (mục 8, điểm 2).
- **Con số phải có nguồn trên mặt trang:** mọi kỳ vọng xuất hiện sau hình hay bảng sinh ra nó (`L01-4-09`, `L01-4-12`, `L01-6-03`); câu nối không mang số chưa suy ra.
- **Hình mang nội dung, chữ không lặp hình** (NT30): sơ đồ neo tô đúng phần của khái niệm đang mở; `L01-1-06`, `L01-2-06`, `L01-4-04`, `L01-4-09`, `L01-4-12`, `L01-6-03`, `L01-6-07` để hình mang so sánh hay quá trình, chữ chỉ nêu kết luận hay điều hình không có.

## Hình cần vẽ

Mọi tệp: `role="img"` với alt tiếng Việt, chữ ≥ 18 px ở bề rộng hiển thị, nhãn ≤ 5 âm tiết đặt trên phần tử, màu đại lượng theo `\tA` (phần thưởng), `\tB` (lợi tức), `\tC` (chính sách), `\tD` (giá trị), không dùng màu một mình. Số ô Tic-tac-toe đánh 1–9 theo hàng từ trên xuống, cùng hướng bàn với `ban-co-p.svg`. Thế cờ: $p$ (X ở 3, 5; O ở 2, 7, 8; trống 1, 4, 6, 9), $q$ (X ở 3, 4, 5; O ở 1, 2, 7, 8; trống 6, 9), $p'$ (X ở 3, 5; O ở 1, 2, 7; trống 4, 6, 8, 9).

**Đã vẽ sau vòng sửa 1** (bảng `g2/hinh.md`): 1 `ban-co-p-de-doa-deck-base` + `-l1` … `-l3`; 2 `chinh-sach-hai-the-co-deck-base` + `-l1`; 3 `ky-vong-bon-nuoc-p-deck-base` + `-l1`; 4 `mo-hinh-sai-deck-l1`; 5 `cay-p-phay-x6-deck`; 6 nhãn sơ đồ neo `vong-tuong-tac-deck*`; 7 nhãn `he-qua-cac-phan-deck-base`; 8 `instructgpt-vong-tuong-tac-deck-*`; 9 `ban-co-p-hai-phay`. Vòng sửa 2 sửa tiếp các tệp 1, 2, 3, 4, 5, 7, 8 (mục 27–35).

**Đã vẽ sau vòng sửa 2** (bảng `g2/hinh.md` đợt 3, `g2/hinh-loB.md`): mục 10–35, với tên lớp đã chốt: `ky-vong-bon-nuoc-p-deck-base` → `-l1` (kỳ vọng hàng X 4) → `-l2` (ba hàng; `-l1` cũ); `mo-hinh-sai-deck-base` + `-l1`, `-l2` (tệp không hậu tố giữ cho ghi chú); `he-qua-cac-phan-deck-g1` … `-g4` (`L01-6-07`) và `-base` + `-l1` (`L01-6-09`); `vong-tuong-tac-tong-ket-deck-base` + `-l1` … `-l4`; `cat-thuong-dqn-deck` + `-l1`; `bon-khung-atari-deck` + `-l1` … `-l3`; `L01-1-07` dùng `ban-co-p.svg`. Việc còn lại là mục 36–47 (vòng sửa 3).

**Vẽ mới (vòng sửa 2)**

10. **`vong-tuong-tac-don-deck-base.svg`** và các lớp (`L01-2-01`, `-2-04`, `-3-01`, `-4-01`, `-4-05`): cùng bố cục, màu, vị trí khối với `vong-tuong-tac-deck-base.svg`, bỏ ba ô trong tác tử và dòng lợi tức. `-l1`: khối trái "tác tử · X" tô, mũi tên hành động sang khối phải có bàn cờ và O. `-l2`: khối môi trường tô, $S_t$ bên trong. `-t1`: mũi tên $O_t$ về tác tử; `-t2`: mũi tên $A_t$ sang môi trường; `-t3`: $R_{t+1}$ và $O_{t+1}$ cùng về, nhãn mũi tên quan sát đổi thành $O_{t+1}$. `-l3`: mũi tên phần thưởng tô. `-l5`: chỉ khối tác tử với ô chính sách tô (380 px). `-l6`: ô giá trị tô, cạnh khối tác tử hai kết quả $1$, $0$ của một ván từ $q$.
11. **`day-tuong-tac-p-q-deck-base.svg` + `-l1`, `-l2`** (`L01-2-05`, 900 px): nền bàn $p$; `-l1` mũi tên "X 4, O 1" có một ngoặc chung, mang $R_1=0$, nhãn "lần chọn đầu", tới bàn $q$, nét mảnh từ "O 1" tới $q$; `-l2` mũi tên "X 6" mang $R_2=1$, nhãn "lần chọn sau", tới bàn thắng tô hàng 4–5–6.
12. **`robot-four-cells-deck.svg`** (`L01-2-06`, 900 px), từ `robot-four-cells-slide.svg`: nhãn dưới ô 1, 2, 3 "3 lần sang phải", "2 lần sang phải", "1 lần sang phải"; ngoặc gom ba chữ "sạch", cạnh ngoặc "chưa biết vị trí"; chú thích mép "tối đa 4 lệnh"; giữ "X thấy cả bàn", "cùng quan sát · khác trạng thái".
13. **`hai-van-r1-deck.svg`** (`L01-2-08`): hai dải "X 1, O 9" · $R_1=0$ · "X thua"; "X 4, O 1, X 6" · $R_1=0$ · "X thắng"; hai ô $0$ căn thẳng, cùng màu `\tA`. **`learning-signals-deck.svg`** (860 px), từ `learning-signals.svg`: dưới ba khối "đầu ra đúng", "tìm cấu trúc", "chấm hành động".
14. **`delayed-reward-deck-base.svg` + `-l1`, `-l2`, `-l3`** (`L01-3-04` 900 px, `L01-3-05` 760 px): hai hàng chung cột thời gian $0,1,2$, cùng xuất phát từ bàn $p$. Nền: hàng trên "X 4, O 1" mang $R_1=0$ tới $q$; hàng dưới "X 1, O 9" mang $R_1=0$; hai nhãn $R_1=0$ căn thẳng trong một đường bao chung; ngoặc "một chuyển" dưới mũi tên đầu. `-l1`: hàng trên "X 6" mang $R_2=1$ tới bàn thắng (hàng 4–5–6 tô, quân X ở ô 4 đánh dấu); hàng dưới bàn thua (hàng 7–8–9 tô). `-l2`: mốc "$T=2$", "$T=1$", phần phải hàng dưới trống. `-l3`: hai hàng thu gọn thành mốc và mũi tên; ngoặc dưới cả hai chuyển hàng trên "$G_0=0+1=1$", ngoặc dưới chuyển duy nhất hàng dưới "$G_0=0$".
15. **`truc-loi-tuc-deck-base.svg` + `-l1`, `-l2`** (`L01-3-06`, 820 px): trục ba mốc $0,1,2$ của ván thắng, mũi tên mang $0$ và $1$; dưới trục ba ngoặc: từ mốc 0 bao hai mũi tên "$1$"; từ mốc 1 bao mũi tên cuối "$1$", nhãn "chuyển cuối: R = G"; tại mốc 2 "$0$". `-l1`: tại mốc 0 chỉ khoanh $0$ đầu, nhãn "thiếu thưởng cuối". `-l2`: vạch đứng tại mốc 2, hai phần thưởng bên trái mờ, nhãn "đã nhận trước".
16. **`can-loi-tuc-deck.svg`** (`L01-3-08`, 640 px): dải năm ô; hai ô đầu viền đậm ghi $0$, $1$; ba ô sau mờ, nhãn chung "giới hạn"; ngoặc hai ô "$T=2$", ngoặc năm ô "$L=5$".
17. **`cung-nuoc-4-deck.svg`** (`L01-3-09`, 520 px): từ bàn $p$, nước X 4, hai nhánh: "O 1, X 6" tới bàn thắng, $G_0=1$; "O 9" tới bàn thua (hàng 7–8–9), $G_0=0$.
18. **`ban-co-q-deck.svg`** (`L01-4-01`, 220 px): bàn $q$; hàng 4–5–6 nét liền "ô 6 thắng", đường 7–8–9 nét đứt "ô 9 chặn".
19. **`gia-tri-robot-deck.svg`** (`L01-4-08`, 620 px): nhãn "robot theo $\pi_r$"; bốn ô ghi $0{,}7$, $0{,}8$, $0{,}9$, $1$ (màu `\tD`); dưới ô 1–3 "sạch: sang phải", dưới ô 4 "bẩn: hút"; nhãn "mỗi lần đi $-0{,}1$".
20. **`mo-hinh-mot-buoc-deck.svg`** (`L01-4-10`, 760 px): bàn $p$, ô 4 tô; mũi tên qua khối "mô hình", nhánh "O 1" mang $\tfrac13$, tới bàn $q$ kèm $R_1=0$; khung bao đoạn $p$ tới $q$, nhãn "một bước"; ngoài khung, mũi tên nét đứt từ $q$ tới "X 6 thắng", $G_0=1$.
21. **`cat-thuong-dqn-deck.svg`** (`L01-5-02`, 620 px): trái $+10$, $+200$ trên hai hàng; giữa hai mũi tên qua một khối "cắt thưởng khi học"; phải ban đầu trống, rồi cùng hiện $+1$, khoanh chung.
22. **`bon-khung-atari-deck.svg`** (`L01-5-03`, 760 px): dải bốn khung liên tiếp, một quả bóng ở vị trí khác nhau, không mũi tên hướng; lớp nền chỉ khung cuối, lớp sau hiện ba khung trước theo thứ tự thời gian. Hình vẽ lại bằng hình học đơn giản, không dùng ảnh trò chơi.
23. **`dat-sai-deck-base.svg` + `-l1`** (`L01-6-05`, 860 px): hàng "cờ vua" → "thưởng ăn quân" → "ăn quân, thua ván"; hàng "CoastRunners" → "thưởng điểm số" → "chạy vòng, bỏ đích", trên đường vòng biểu tượng mục tiêu xuất hiện lại. `-l1`: dưới hàng cờ vua nhánh "thưởng theo kết quả": thắng $+1$, hòa $0$, thua $-1$.
24. **`hai-lich-su-huong-deck.svg` + `-l1`** (`L01-6-06`, 420 px): hai lịch sử ngắn trên dãy ô: trên vào ô từ trái rồi sang phải, "giữ hướng"; dưới vào cùng ô từ phải rồi sang phải, "đổi hướng"; ô hiện tại, hành động, ô kế tiếp cùng màu. `-l1`: mũi tên nhỏ hướng trước trong mỗi trạng thái.
25. **`bandit-quang-cao-deck-base.svg` + `-l1`, `-l2`** (`L01-6-08`, 860 px): ba thẻ quảng cáo A, B, C, con trỏ chọn B, hai nhánh "nhấp: 1", "không nhấp: 0"; nhãn "không dùng hồ sơ", "các lượt độc lập"; phi ví dụ nhỏ bên phải "InstructGPT" → "câu lệnh thay đổi", tô. `-l1`: "thưởng ngay" → "không cần gán công". `-l2`: "chưa biết mẫu tốt" → "vẫn cần thăm dò".
26. **`vong-tuong-tac-tong-ket-deck.svg`** (`L01-7-01`, 560 px), từ sơ đồ neo đủ: ô chính sách "chọn hành động", ô giá trị "lợi tức kỳ vọng", ô mô hình viền đứt "dự báo bước tới", "tùy chọn", mũi tên "lập kế hoạch" từ ô mô hình tới ô chính sách; mũi tên phần thưởng "đánh giá hành động"; ngoặc dưới dòng thời gian "lợi tức"; dải nhỏ hai nhánh từ một thế cờ, cùng thưởng đầu, "thắng", "thua". Bốn vùng tách thành bốn lớp hiện dần cùng bốn dòng bên phải: `-base` hai khối trống, `-l1` … `-l4` (đã vẽ).

**Sửa tệp có sẵn (vòng sửa 2)**

27. **`noi-dung-deck.svg`** (`L01-1-05`): sáu khối nối bằng một đường liên tục; dưới tên mỗi mạch một dòng: "ai chọn, ai phản hồi", "đánh giá cả lượt", "chọn, đánh giá, dự báo", "nhận diện thực tế", "biểu diễn mục tiêu", "điều kiện áp dụng".
28. **`ban-co-p-de-doa-deck-*`** (`L01-1-06`): nền thêm nhãn "đến phiên X", "ba quân thẳng hàng thắng"; lớp mới `-l0` (phi ví dụ): khoanh bốn ô trống, "đếm bốn ô trống", "không cần chọn nước"; `-l1`: đường 7–8–9 nét đứt, quân O mờ ở ô 9, "O có thể thắng"; `-l2`: X ở ô 9, hai đường 1–5–9, 3–6–9, ô 1 và ô 6 khoanh rỗng; `-l3`: O chặn ô 1, X đi ô 6 hoàn thành 3–6–9, hình nhỏ bên cạnh: O chặn ô 6, X đi ô 1. Nguy cơ, nước đã đi, nước có thể đi phân biệt bằng nét và quân.
29. **`chinh-sach-hai-the-co-deck-l2.svg`** (`L01-4-04`, lớp mới): chỉ hai hàng của $\pi_w$, $\pi_d$ ở $q$, hiện trước; `-l1` thêm nhãn "ưu tiên ô nhỏ" cạnh hàng $\pi_d$ ở $p$; `-base` (tập lồng nhau) hiện sau cùng.
30. **`cay-mot-muc-q-deck-l2.svg`, `-l3`** (`L01-4-07`, lớp mới): `-l2` nhãn $1$, $0$ trên hai nhánh, nhánh hòa mờ ($\pi_w$); `-l3` nhãn $1$, $0$ ($\pi_d$). Lá $1$, $0$ giữ nguyên; ba lớp thay nhau.
31. **`ky-vong-bon-nuoc-p-deck-*`** (`L01-4-09`): mỗi hàng bắt đầu bằng ô "nước đã chọn", vạch phân cách trước ba nhánh của O; đầu hàng "kỳ vọng sau nước"; kỳ vọng hiện sau ba lá: nền hàng X 4 không có kỳ vọng, `-l1` ngoặc và $\tfrac13$, `-l2` ba hàng còn lại (đã vẽ).
32. **`mo-hinh-sai-deck-base.svg` + `-l1`, `-l2`** (`L01-4-12`; tệp không hậu tố cho ghi chú): cột mô hình sai ghi nước O được dự báo ở từng hàng: X 1 "O 4, X 9 thắng"; X 4 "O 1, X 6 thắng"; X 6 "O 1, X 4 thắng"; X 9 "O 1, X 6 thắng". `-l1`: tô hàng X 1, vẽ lại nhánh bị bỏ sót "O 9 thắng". `-l2`: nhãn "bằng nhau: chọn ô 1" ở hàng X 1; đánh dấu hàng X 9 "tốt nhất trước O thật".
33. **`instructgpt-vong-tuong-tac-deck-l1` … `-l4`** (`L01-5-01`): `-l2` môi trường chứa "câu lệnh" và ô riêng "bộ chấm", nhãn "chấm câu trả lời", mũi tên "câu lệnh" sang tác tử; `-l3` mũi tên "câu trả lời" tới bộ chấm; `-l4` mũi tên "điểm chấm $R_1$" về tác tử, cạnh mũi tên $G_0=R_1$, dấu dừng "kết thúc", ngoặc dưới cả lượt "lợi tức $G_0$".
34. **`cay-p-phay-x6-deck.svg` + `-l1`, `-l2`** (`L01-6-03`): ô 4 tô, đường 1–4–7 nét đứt; O 8 tới nút "X 4 hay 9" rồi "X thắng"; O 9 tách hai cạnh $\tfrac12$: X 4 "X thắng", X 8 tới "O 4" rồi "O thắng". `-l1` tô đường thắng, `-l2` tô đường thua. Đã kiểm: $P_w=\tfrac13+\tfrac13\cdot\tfrac12=\tfrac12$, $P_l=\tfrac13+\tfrac13\cdot\tfrac12=\tfrac12$.
35. **`he-qua-cac-phan-deck-base.svg` + `-l1`** (`L01-6-07`, `L01-6-09`): nhãn bảy hàng theo `L01-6-07` (H1 "lượt dài vô hạn" → "định lại lợi tức"; H2 "biết mô hình, cho sẵn" → "tính cách chơi"; H3 "chỉ có kinh nghiệm" → "học cách chơi", nhánh "gán công", "thăm dò, khai thác"; H4 "quá nhiều trạng thái" → "đánh giá chỗ mới"; H5 "phụ thuộc chính sách" → "chỉnh trực tiếp chính sách"; H6 "học được mô hình" → "học rồi lập kế hoạch"; H7 biểu tượng "nhiều tác tử", "người chấm" → "đối thủ học, sở thích"); H2, H6 cùng màu, nhãn "cho sẵn", "học được"; bốn nhóm hiện dần bằng `-g1` … `-g4` (H1; H2, H3, H6; H4, H5; H7), chồng lên nhau bằng `-base`. `-l1` chỉ thêm cột phần (tên ở `L01-6-09`), bỏ cột bài.

**Sửa nhãn và thêm lớp (vòng sửa 3)** — mỗi mục lấp một chỗ người rà kể lại sai hay thiếu (bảng `g4/xu-ly-bien-tap-sb-v3.md`). Nhãn mới ≤ 5 âm tiết; số đã kiểm bằng bộ giải Tic-tac-toe.

36. **`ban-co-p-de-doa-deck-l2.svg`** (sửa nhãn): thêm "O chỉ chặn một đường" cạnh hai ô 1, 6 khoanh rỗng. **`ban-co-p-de-doa-deck-l4.svg`** (lớp mới, `L01-1-06`, 340 px, cùng viewBox): thay các lớp trước; bàn $p$ với quân X mới ở ô 4; điểm phân nhánh nhãn "chưa biết nước đáp"; nhánh trên bàn nhỏ O 9 hoàn thành 7–8–9, "O thắng"; nhánh dưới bàn nhỏ O 1 rồi X 6 hoàn thành 4–5–6, "X thắng"; quân X ở ô 4 cùng vị trí trên hai bàn nhỏ, nước đáp của O khoanh nét khác. Đã kiểm: sau X 4, O 9 thắng 7–8–9; O 1 thì X 6 thắng 4–5–6.
37. **`day-tuong-tac-p-q-deck-l1.svg`** (`L01-2-05`): nhãn "phản hồi" trên đoạn "O 1" của mũi tên chung.
38. **`robot-four-cells-deck.svg`** (`L01-2-06`): "cùng quan sát · khác trạng thái" (6 âm tiết) đổi thành "cùng thấy sạch"; dưới ngoặc gom ba chữ "sạch" thêm "không biết còn mấy ô".
39. **`can-loi-tuc-deck.svg`** (`L01-3-08`): dưới ngoặc "$T=2$" thêm "ván từ $p$"; dưới ngoặc "$L=5$" thêm "X đi tối đa 5".
40. **`chinh-sach-hai-the-co-deck-l1.svg`** (`L01-4-04`): bỏ "ưu tiên ô nhỏ"; cạnh hàng $\pi_d$ ở $p$ ghi "không thắng: chặn ô 9", cạnh hàng $\pi_w$ ở $p$ ghi "không có nước thắng". Đã kiểm: ở $p$ không ô trống nào cho X thắng ngay; O đe dọa 7–8–9 ở ô 9.
41. **`gia-tri-robot-deck.svg`** (`L01-4-08`): trên dải bốn ô thêm "xuất phát, còn rác" (giá trị ở ô $k$ là giá trị của trạng thái $(k,\text{còn rác},0)$); giữ "hút $+1$".
42. **`ky-vong-bon-nuoc-p-deck-base.svg`** (`L01-4-09`): dưới lá O 6 của hàng X 4 thêm "O chặn 4–5–6". Đã kiểm: sau X 4, O 6, còn ô 1, 9; X không có nước thắng ngay; X 1 thì O 9 thắng, X 9 thì O 1 và hòa; lá bằng $0$.
43. **`mo-hinh-sai-deck-base.svg`** (`L01-4-12`): ô dự báo hàng X 6 đổi thành "O 1, X 4 hay 9 thắng" (tách hai dòng "O 1," và "X 4 hay 9 thắng" nếu cần). Đã kiểm: sau X 6, O 1, cả ô 4 (4–5–6) và ô 9 (3–6–9) cho X thắng; $\pi_w$ chọn đều giữa hai, kỳ vọng vẫn $1$. Các hàng khác chỉ có một nước thắng.
44. **`instructgpt-vong-tuong-tac-deck-l1.svg`, `-l2`** (`L01-5-01`): `-l1` dưới "mô hình ngôn ngữ" thêm "chọn câu trả lời"; `-l2` dưới ô "bộ chấm" thêm "học sẵn từ so sánh" (vòng 4 thay "học từ người so sánh", để không hiểu là có người chấm mỗi lượt).
45. **`cat-thuong-dqn-deck.svg`** (`L01-5-02`, nền): trong khối "cắt thưởng khi học" thêm ba dòng "dương → $+1$", "âm → $-1$", "0 → 0"; `-l1` giữ nguyên.
46. **`bandit-quang-cao-deck-base.svg`** (`L01-6-08`): cạnh thẻ B thêm "giá trị: xác suất nhấp". **`bandit-quang-cao-deck-l2.svg`**: dưới "vẫn cần thăm dò" thêm hai nhãn "thử mẫu khác" ↔ "dùng mẫu tốt".
47. **`he-qua-cac-phan-deck-base.svg`, `-g1` … `-g4`** (`L01-6-07`, `L01-6-09`; cùng tọa độ hàng): cột "vì" H1 hai dòng "cận cần $L$ hữu hạn", "lượt có thể vô hạn"; H3 "không có mô hình", hai nhánh "thưởng trễ" → "gán công", "chỉ chấm nước chọn" → "thăm dò, khai thác"; H5 "$\mathbb E_\pi[G_0]$ đổi theo $\pi$"; H7 cạnh biểu tượng "nhiều tác tử" dòng "$\sigma$ đổi dần", cạnh biểu tượng "người chấm" hai dòng "mục tiêu khó", "viết thành số". Cột "nên hỏi" (vòng 4): H2 "tính giá trị, không thử", H3 "học từ kinh nghiệm", H4 "giá trị chỗ chưa gặp", H5 "chỉnh $\pi$ để tăng". Cột "H", hàng H6, H7 và `-l1` giữ nguyên; tệp tĩnh của ghi chú không sửa.
48. **`learning-signals-deck.svg`** (`L01-2-08`, vòng 4): ba nhãn dưới khối đổi thành dạng song song "có nhãn → đoán đầu ra", "không nhãn → tìm cấu trúc", "có thưởng → chọn hành động"; mỗi vế ≤ 5 âm tiết, tách hai dòng tại mũi tên nếu cần.
49. **`mo-hinh-sai-deck-base.svg`** (`L01-4-12`, vòng 4): đầu hai cột "$\hat\sigma$", "$\sigma$" đổi thành "mô hình sai", "O thật", vì mặt trang không còn dùng ký hiệu $\hat\sigma$.
