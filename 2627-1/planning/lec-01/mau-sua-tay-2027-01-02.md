# Bài 01: các trang mẫu để thầy sửa tay (2027-01-02)

Mục đích: thầy sửa tay một số trang của `lecture-01-gioi-thieu-hoc-tang-cuong.html`. Các trang đã sửa thành mẫu viết cho mọi bản giao việc dựng hay sửa deck: người viết, biên tập viên, lượt rút chữ, lượt người đọc và storyboard (yêu cầu của tác giả 2027-01-02, nhật ký yêu cầu hàng 100).

Cách làm:

- Mỗi trang có ba phần. **Hiện tại** là chữ trên mặt trang, in nguyên văn; `[HÌNH]` là một hình. **Gợi ý** là bản nháp của điều phối viên theo NT17 mới. Thầy có thể bỏ qua gợi ý. **Bản của thầy** để trống cho thầy viết.
- Thầy viết bản của mình vào tệp này, hoặc sửa thẳng trong tệp HTML, hoặc gửi trong cuộc trò chuyện.
- Điều phối viên chép nguyên văn bản của thầy vào deck và chỉ thêm thẻ HTML, KaTeX và màu. Sau đó điều phối viên chụp trang ở 1600 và 390 px rồi chạy kiểm máy. Chỗ nào có vẻ sai toán thì hỏi lại thầy, không tự đổi chữ.
- Thầy có thể chọn trang khác, bỏ bớt hay thêm trang.

Sáu trang đề xuất, mỗi trang một loại:

| Trang | Loại | Lỗi thấy ở bản hiện tại |
|---|---|---|
| L01-1-06 | bài toán mở đầu, có hình | câu cụt ("Mỗi nước đổi lựa chọn về sau."), phi ví dụ nén thành một mệnh đề |
| L01-2-02 | định nghĩa và hai tính chất | mục danh sách dạng "nhãn : ví dụ;", thiếu chủ ngữ |
| L01-2-05 | ví dụ tính tay | "$q$: thế cờ sau X 4, O 1." là mẩu danh ngữ |
| L01-2-12 | câu hỏi và lời giải | "Lời giải: c: …; …" ghép ba ý bằng dấu hai chấm và dấu chấm phẩy |
| L01-3-08 | kết quả, giả thiết, chứng minh | giả thiết nối bằng ";", "Chứng minh." chỉ có danh ngữ |
| L01-4-06 | định nghĩa có công thức và chú giải | "luật cố định" treo cuối câu, "Trực quan." là danh ngữ |

---

## L01-1-06 — Bài toán quyết định tuần tự: một ván Tic-tac-toe

**Hiện tại**

```
[HÌNH] × 5
Trong một ván, X chọn nhiều nước, xen với nước của O.
Mỗi nước đổi lựa chọn về sau.
Hết ván mới biết thắng thua.
Phi ví dụ: phân loại ảnh, nơi mỗi ảnh chỉ được chọn nhãn một lần.
```

**Gợi ý**

```
[HÌNH] × 5
Trong một ván, X đi nhiều nước, xen kẽ với các nước của O.
Mỗi nước X đi làm thay đổi các ô X còn chọn được ở những nước sau.
X chỉ biết mình thắng hay thua khi ván kết thúc.
```

Phi ví dụ phân loại ảnh chuyển sang ghi chú diễn giả, để trang chỉ mang một ý: ván cờ là một chuỗi quyết định.

**Bản của thầy**

```

```

## L01-2-02 — Tác tử

**Hiện tại**

```
Định nghĩa. Tác tử (agent): bên nhận quan sát và chọn hành động (action) hợp lệ.
• ra quyết định : X cần quy tắc chọn ô trống;
• chỉ gồm phần điều khiển được : O nằm ngoài X.
```

**Gợi ý**

```
Định nghĩa. Tác tử (agent) là bên nhận quan sát rồi chọn một hành động (action) hợp lệ.
• Tác tử ra quyết định: X cần một quy tắc để chọn ô trống.
• Tác tử chỉ gồm phần nó điều khiển được, nên O không thuộc tác tử X.
```

**Bản của thầy**

```

```

## L01-2-05 — Ví dụ: dãy tương tác của ván X 4, O 1, X 6

**Hiện tại**

```
[HÌNH] × 3
Phần thưởng: $1$ khi X vừa thắng, $0$ nếu không.
$$O_0=p,\ A_0=4,\ R_1=0   (t=0)$$
$$O_1=q,\ A_1=6,\ R_2=1   (t=1)$$
$q$: thế cờ sau X 4, O 1.
Kết luận: dãy dừng sau $R_2$ vì ván kết thúc.
```

**Gợi ý**

```
[HÌNH] × 3
X nhận phần thưởng $1$ ở nước vừa thắng, và $0$ ở mọi nước khác.
$$O_0=p,\ A_0=4,\ R_1=0   (t=0)$$
$$O_1=q,\ A_1=6,\ R_2=1   (t=1)$$
Thế cờ $q$ có được sau khi X đi ô 4 và O đáp ô 1.
Dãy dừng sau $R_2$, vì X thắng ở ô 6 và ván kết thúc.
```

**Bản của thầy**

```

```

## L01-2-12 — Câu hỏi: tác tử hay môi trường

**Hiện tại**

```
Câu hỏi: với robot, câu nào đúng?
(a) Cảm biến thuộc tác tử.
(b) Luật thuộc tác tử vì tác tử biết luật.
(c) Cả hai thuộc môi trường.
Lời giải: c: tác tử chỉ chọn lệnh; biết luật không đổi được luật.
```

**Gợi ý**

```
Câu hỏi: với robot, câu nào đúng?
(a) Cảm biến thuộc tác tử.
(b) Luật thuộc tác tử, vì tác tử biết luật.
(c) Cả cảm biến và luật thuộc môi trường.
Lời giải: (c). Tác tử chỉ chọn lệnh. Nó biết luật nhưng không đổi được luật, nên luật thuộc môi trường.
```

Lý do cảm biến thuộc môi trường giữ ở ghi chú diễn giả, như bản hiện tại.

**Bản của thầy**

```

```

## L01-3-08 — Cận của lợi tức khi độ dài lượt bị chặn

**Hiện tại**

```
[HÌNH] × 2
Giả thiết: mọi lượt $T\le L$; $|R_k|\le R_{\max}$.
$$|G_t|\le\sum_{k=t+1}^{T}|R_k|\le (T-t)R_{\max}\le L\,R_{\max}$$
$$|G_0|=|0+1|\le|0|+|1|\le 2\cdot 1\ (=(T-t)R_{\max})\le 5\cdot 1\ (=L R_{\max})$$
Chứng minh. Bất đẳng thức tam giác, rồi đếm $T-t$ số hạng.
Lưu ý: lượt vô hạn có thể làm tổng thưởng vô hạn.
```

**Gợi ý**

```
[HÌNH] × 2
Giả thiết:
  1. Mọi lượt kết thúc sau nhiều nhất $L$ bước: $T\le L$.
  2. Mọi phần thưởng bị chặn: $|R_k|\le R_{\max}$.
$$|G_t|\le\sum_{k=t+1}^{T}|R_k|\le (T-t)R_{\max}\le L\,R_{\max}$$
$$|G_0|=|0+1|\le|0|+|1|\le 2\cdot 1\le 5\cdot 1$$
Chứng minh. Bất đẳng thức tam giác cho bất đẳng thức đầu. Tổng có $T-t$ số hạng, mỗi số hạng không quá $R_{\max}$, nên được bất đẳng thức thứ hai.
```

"Lưu ý" về lượt vô hạn chuyển sang ghi chú diễn giả, vì trang đã có một ý chính là cận.

**Bản của thầy**

```

```

## L01-4-06 — Hàm giá trị

**Hiện tại**

```
Định nghĩa. Giá trị (value) của $s$ dưới $\pi$, luật cố định:
$$v_\pi(s)=\underbrace{\mathbb E_\pi}_{(1)}\big[\underbrace{G_t}_{(2)}\mid\underbrace{S_t=s}_{(3)}\big].$$
(1) kỳ vọng · (2) lợi tức · (3) trạng thái hiện tại
Trực quan. Lợi tức trung bình theo cách X chọn và cách O đáp.
```

**Gợi ý**

```
Định nghĩa. Khi luật chơi cố định, giá trị (value) của trạng thái $s$ dưới chính sách $\pi$ là
$$v_\pi(s)=\underbrace{\mathbb E_\pi}_{(1)}\big[\underbrace{G_t}_{(2)}\mid\underbrace{S_t=s}_{(3)}\big].$$
(1) kỳ vọng · (2) lợi tức · (3) trạng thái hiện tại
Trực quan. Chơi nhiều ván từ $s$, X theo $\pi$ và O đáp theo luật; $v_\pi(s)$ là lợi tức X nhận được, tính trung bình trên các ván đó.
```

**Bản của thầy**

```

```
