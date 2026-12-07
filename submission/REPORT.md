# LAB 21 · LoRA SFT và GGUF

**Bùi Quang Huy · 2A202603469 · L3A**

Đường LogiX · Model `Qwen/Qwen3-0.6B` · Repo `K5-L3A-Track3-Day21-BuiQuangHuy-2A202603469-LoRASFT`

Công cụ AI đã dùng — OpenAI Codex hỗ trợ chạy kiểm tra, chuẩn bị notebook và soạn bản nháp nhận xét.

## 1 · Mask audit

Trên A-0002, quyết định 3/4, mask `decision` tính loss trên 37/1.194 token (3,1%), gồm lời gọi `assign_vehicle` và token kết thúc. Tool result cung cấp dữ kiện để chọn xe và được giữ làm context. Kiểm tra tiền tố của prompt suy luận trên dòng này đạt. Xem `results/mask_audit.json` và `submission/mask_audit.md`.

## 2 · Dữ liệu và huấn luyện

Pool N19 tổng hợp có 1.058 trajectory, còn 782 sau khi lọc `verdict.ok` và 727 sau khử trùng. Tách mỗi lượt assistant của hợp đồng tool-call thành một dòng thu được 1.040 dòng từ 360 `task_id` train. Giao với 120 `task_id` dev của hai hợp đồng bằng 0. Dòng dài nhất có 1.428 token, trong giới hạn 1.536 token. Xem `results/data_check.json`.

Lần chạy live trên Colab Tesla T4 dùng fp16, LoRA r=16, α=32, all-linear, learning rate 2×10⁻⁴, một epoch, seed 21 và batch hiệu dụng 8 (batch 1, tích lũy 8). Smoke test 32 dòng mất 28,3 giây. Lần train đầy đủ mất 613,0 giây qua 130 bước, cập nhật 10.092.544 tham số. Loss train tại bước 5 và 130 lần lượt là 0,6450 và 0,0042. Chất lượng trên dev được xác định qua checker ở bước 3. Xem `results/train_smoke_meta.json` và `results/train_meta.json`.

## 3 · Base, adapted và regression

Dùng cùng 20 task dev đầu tiên của mỗi hợp đồng, k=3 và nhiệt độ 0,7. Contract A chấm trạng thái cuối của SQLite. Chỉ số pass^3 tính tỷ lệ task có cả ba lượt đều PASS. Token mỗi lượt PASS tính tổng token của cả lượt thành công lẫn thất bại, chia cho số lượt PASS. Contract B so kết quả thực thi SQL với đáp án và dùng cùng prompt few-shot cho hai model.

| Hợp đồng | Model | Prompt | pass^1 | pass^3 | Token/lượt PASS |
|---|---|---|---:|---:|---:|
| A · Tool-call | Base | Zero-shot | 0.18 | 0.15 | 9.573 |
| A · Tool-call | Base | Few-shot | 0.37 | 0.35 | 11.072 |
| A · Tool-call | Adapted | Zero-shot | 0.95 | 0.95 | 3.213 |
| B · SQL | Base | Few-shot | 0.30 | 0.20 | 1.682 |
| B · SQL | Adapted | Few-shot | 0.23 | 0.20 | 2.174 |

Với Contract A, baseline mạnh nhất là base few-shot. Adapter nâng pass^3 từ 0.35 lên 0.95 (7 lên 19 task), đồng thời giảm token mỗi lượt PASS khoảng 71%. Với Contract B, pass^3 giữ ở 0.20, nhưng pass^1 giảm 7 điểm phần trăm và token mỗi lượt PASS tăng 29%. Vì vậy kết quả regression phụ thuộc chỉ số được xem xét. Cả năm run đều chạy live trên Colab. Chi tiết nằm trong `results/summary.md`, `results/compare.json` và các JSON theo run.

## 4 · Export

Adapter được gộp vào base trước khi xuất GGUF f16 và lượng tử hóa sang Q8_0, Q4_K_M. Ba tệp được chấm live trên Colab bằng llama-server, dùng chat template nhúng trong GGUF và cùng 20 task ID, k=3, nhiệt độ 0,7 như run Hugging Face trước export. Xem `results/export.json`.

| Bản chạy | Dung lượng (MB) | pass^1 | pass^3 |
|---|---:|---:|---:|
| Adapted HF trước export | — | 0.9500 | 0.95 |
| GGUF f16 | 1.198,2 | 0.9833 | 0.95 |
| GGUF Q8_0 | 639,4 | 0.9833 | 0.95 |
| GGUF Q4_K_M | 396,7 | 0.8000 | 0.75 |

F16 và Q8_0 đều giữ pass^3 ở 0.95. Q8_0 nhỏ hơn f16 khoảng 47% và giữ nguyên cả hai chỉ số trên dev slice này. Q4_K_M nhỏ hơn f16 khoảng 67%, nhưng pass^3 giảm 20 điểm phần trăm. So sánh giữa ba bản GGUF dùng chung runtime. Phép đối chiếu với bản HF đồng thời thay runtime và cách lấy mẫu, nên chênh lệch giữa HF và GGUF không cô lập được tác động của định dạng.

Tệp adapter và ba bản GGUF được lưu trong thư mục Google Drive. [LAB21-2A202603469-LoRASFT](https://drive.google.com/drive/folders/19QgcZqpTM5rxX3Q10sPjW3Lo0XgOeUWx)

## 5 · Giới hạn

CP1 được đối chiếu bằng tokenizer Qwen3 chính thức trên cả máy cục bộ lẫn Colab. Mỗi hợp đồng chỉ được chấm trên 20/60 task dev, huấn luyện dùng một seed. Checker tool-call đo trạng thái cuối nên các chuỗi thao tác khác nhau có thể cùng đạt. So sánh kết quả thực thi SQL trên một bộ dữ liệu có thể bỏ sót truy vấn chỉ tình cờ trả về đúng kết quả.
