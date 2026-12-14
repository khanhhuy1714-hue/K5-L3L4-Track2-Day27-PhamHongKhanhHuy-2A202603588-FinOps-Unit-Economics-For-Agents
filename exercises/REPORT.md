# Lab 27 · FinOps cho AI agent

**Sinh viên** Phạm Hồng Khánh Huy · 2A202603588

**Ngày thực hiện** 14/12/2026

Cascade Haiku → Sonnet ở ngưỡng **0.6** đạt resolution **90.5%** và giảm **75.64%** cost per resolved ticket so với Sonnet-only trên tập eval giả lập khi chỉ tính chi phí model. Đây là ứng viên duy nhất qua cut-validation gate trên các fixture của Lab. Khi cộng $1.50 cho mỗi lần chuyển ticket chưa giải quyết sang người, Sonnet-only có cost per resolved thấp hơn mọi ngưỡng cascade trong grid đã chạy.

## 1. Cost ledger theo ticket giải quyết

Mỗi cấu hình chạy trên 100 ticket giả lập, với tool cost $0.002/ticket và human escalation cost $1.50 cho mỗi ticket agent chưa giải quyết. Request RAG mẫu có 8,200 input token và 500 output token, tốn **$0.0214** theo bảng giá của Lab.

| Cấu hình | Model calls | Model cost | Tool cost | Human escalation | Tổng cost | Agent resolved | Cost/resolved |
|---|---:|---:|---:|---:|---:|---:|---:|
| A · Sonnet | 300 | $3.00 | $0.20 | 8 × $1.50 = $12.00 | $15.20 | 92 | $0.1652 |
| B · Haiku | 400 | $0.20 | $0.20 | 30 × $1.50 = $45.00 | $45.40 | 70 | $0.6486 |

Chi phí chuyển cho người hòa vốn ở **$0.08509/ticket escalated** giữa hai cấu hình. [cost_ledger.txt](cost_ledger.txt)

## 2. Showback theo tenant và feature

Spend prod trong fixture là **$0.32375** trước khi làm tròn. `acme` dẫn đầu trong nhóm đã gán tenant với **$0.1320 (40.8%)**. Feature `summary` đứng đầu với **$0.1290 (39.8%)**. **8.3%** spend prod chưa xác định tenant. **5.8%** spend prod thiếu ít nhất một tag bắt buộc trong `user_id`, `feature`, `model`. [showback.md](showback.md)

## 3. Router Pareto

Sweep dùng 1,000 ticket giả lập (`seed=42`) và 11 ngưỡng từ 0.0 đến 1.0, bước 0.1. Gate của sweep yêu cầu resolution ít nhất **90%**.

| Chi phí human escalation | Sonnet-only | Cascade tốt nhất qua gate | Kết quả của cascade so với Sonnet-only |
|---|---|---|---|
| $0 | 98.3%, $0.008186/resolved | Ngưỡng 0.6, 90.5%, $0.001994/resolved | Giảm 75.64% cost/resolved |
| $1.50 | 98.3%, $0.034127/resolved | Ngưỡng 1.0, 98.3%, $0.034536/resolved | Tăng 1.20% cost/resolved |

Ở ngưỡng 1.0, mọi ticket chạy cả hai model. Các ngưỡng 0.0 đến 0.3 trùng nhau về cost và resolution vì không có ticket nào bị route sang Sonnet ở các ngưỡng đó. CSV chứa một dòng cho mỗi ngưỡng của lần chạy chỉ tính chi phí model. [pareto.csv](pareto.csv)

## 4. Cache và log sampling

| Thử nghiệm | Kết quả |
|---|---|
| Prompt caching, Sonnet, 100.000 request/ngày | Hit rate 80% với TTL 5 phút giảm từ $64,200 xuống $30,120/tháng 30 ngày. Ngưỡng hòa vốn là 20.83% (5 phút) và 51.28% (1 giờ). |
| Thứ tự prefix, 10 request | Prefix ổn định đứng trước đạt 9/10 hit. Layout order ID đứng đầu đạt 2/10 hit. Mô phỏng bỏ qua TTL. |
| Semantic cache, 16 cặp, ngưỡng 0.85 | 7/8 hit là false hit. Entity guard giữ lại 1 true hit, với 0 false hit. Ngưỡng 0.95 cho 0 hit. |
| Log sampling, 5.000 trace | Giữ 8,538/50,000 log (giảm 5.86×) và 98/98 ERROR. Ở 1 triệu log/ngày, 4 KB/log, chi phí ước tính từ $2.10 xuống $0.36/ngày. |

## 5. Cut-validation gate

Gate dùng baseline của Bài 7 với eval **92.0%** và **$0.00819/resolved**. Mô phỏng router ở Bài 3 có baseline resolution **98.3%**. Các số liệu dưới đây lấy trực tiếp từ các fixture và kết quả chạy CLI của Bài 7.

| Ứng viên | Eval | p95 Latency | p95 TTFT | Cost/resolved | Kết quả | Exit |
|---|---:|---:|---:|---:|---|---:|
| Cascade 0.6 | 90.5% | 3,900 ms | 700 ms | $0.00199 | PASS | 0 |
| Haiku-only | 81.8% | 1,900 ms | 300 ms | $0.00049 | FAIL · `eval_below_min`, `eval_regression` | 1 |
| Scale-to-zero | 92.0% | 9,400 ms | 8,900 ms | $0.00680 | FAIL · `latency_p95`, `ttft_p95` | 1 |
| Prompt cache, order ID đứng đầu | 92.0% | 3,350 ms | 560 ms | $0.00910 | FAIL · `no_savings` | 1 |

Điều kiện PASS gồm eval ≥ 90%, mức giảm eval ≤ 2 điểm phần trăm so với baseline, p95 latency ≤ 4,000 ms, p95 TTFT ≤ 800 ms và cost/resolved giảm. [cut_gate_results.txt](cut_gate_results.txt)

## 6. Tái lập kết quả

Đã chạy đủ bảy CLI và **55/55 test pass** với Python 3.12. Các kịch bản dùng fixtures và bảng giá trong repo. Hai phép đo tùy chọn với llama.cpp và Gemini chưa được thực hiện. [ANSWERS.md](ANSWERS.md)

Từ thư mục gốc repo, chạy các lệnh PowerShell sau với Python đã cài dependency trong `exercises/requirements.txt`.

```powershell
$env:PYTHONUTF8 = '1'
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
Set-Location exercises
python -m pytest -q
python ex01_unit_economics/cost_calculator.py | Set-Content -Encoding utf8 cost_ledger.txt
python ex02_attribution/attribution.py | Set-Content -Encoding utf8 showback.md
python ex03_cascade_pareto/cascade.py
python ex04_prompt_caching/caching.py
python ex05_semantic_cache_trap/trap.py
python ex06_log_sampling/sampler.py
$gateOutput = foreach ($candidate in (Get-ChildItem ex07_cut_gate/data/cut_*.json | Sort-Object Name)) {
    python ex07_cut_gate/gate.py ex07_cut_gate/data/baseline.json $candidate.FullName
    "exit=$LASTEXITCODE"
    ""
}
($gateOutput -join "`n").TrimEnd() | Set-Content -Encoding utf8 cut_gate_results.txt
```
