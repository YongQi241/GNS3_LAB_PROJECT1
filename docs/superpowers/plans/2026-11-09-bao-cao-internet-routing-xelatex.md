# Báo cáo Internet Routing XeLaTeX Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Tạo báo cáo mẫu tiếng Việt bằng XeLaTeX cho nhóm K=7434, có bảng địa chỉ đã thay số và chỗ điền bằng chứng thực nghiệm.

**Architecture:** Một tệp `report.tex` tự chứa phần trình bày, dữ liệu nhóm và toàn bộ nội dung theo rubric. Thư mục `figures/` dành cho ảnh bằng chứng; các vị trí chưa có dữ liệu dùng khung giữ chỗ rõ ràng để không giả mạo kết quả.

**Tech Stack:** XeLaTeX, `fontspec`, `polyglossia`, `geometry`, `booktabs`, `longtable`, `tabularx`, `tcolorbox`, `listings`, `hyperref`.

**Spec:** `Do-an-Internet-Routing-CSC11004_2026.pdf`

## Global Constraints

- Báo cáo bằng tiếng Việt và biên dịch bằng XeLaTeX.
- Nhóm gồm Trần Thiên Phú (24127490) và Đỗ Vĩnh Kỳ (24127434).
- MSSV nhỏ nhất là 24127434: K=7434, X=74, Y=34.
- Không tạo output, ảnh chụp hoặc số liệu đo giả; mọi bằng chứng chưa có phải là chỗ giữ chỗ.
- Bao phủ Phần 0, A–F, ba nhiệm vụ nâng cao mẫu N1, N3, N6, và bảng phân công.

## Review Focus

- Mọi hostname, địa chỉ IP và số AS phải suy ra đúng từ K=7434.
- Bảng 11 liên kết phải dùng subnet /30 liên tiếp từ `.0` đến `.40`.
- Bốn LAN phải là các subnet /26 của `10.174.134.0/24`.
- Không được trình bày dữ liệu thực nghiệm giả như kết quả đã đo.
- Tệp phải có thể biên dịch trong môi trường XeLaTeX thông dụng và xử lý đúng tiếng Việt.

---

### Task 1: Tạo nguồn báo cáo

**Files:**
- Create: `report.tex`
- Create: `figures/.gitkeep`

**Interfaces:**
- Consumes: yêu cầu trong PDF đề bài và thông tin hai thành viên.
- Produces: tài liệu XeLaTeX hoàn chỉnh về cấu trúc, sẵn sàng chèn output và ảnh thật.

- [ ] Viết phần tiền tố, trang bìa, mục lục và quy ước khung bằng chứng.
- [ ] Điền bảng thành viên, K/X/Y, AS, 11 liên kết, loopback và LAN.
- [ ] Viết Phần 0 và A–F, giải thích ngắn cấu hình và lệnh kiểm chứng.
- [ ] Viết ba nhiệm vụ mẫu N1, N3, N6 cùng chỗ giữ bằng chứng.
- [ ] Viết kết luận, checklist hoàn thiện và bảng phân công có dòng xác nhận.

### Task 2: Kiểm tra tài liệu

**Files:**
- Test: `report.tex`

**Interfaces:**
- Consumes: `report.tex` từ Task 1.
- Produces: kết quả biên dịch và kiểm tra tĩnh.

- [ ] Chạy `xelatex -interaction=nonstopmode -halt-on-error report.tex` hai lần nếu XeLaTeX khả dụng.
- [ ] Kiểm tra log không có lỗi và PDF được tạo.
- [ ] Tìm lại các giá trị K, IP, AS và nhãn giữ chỗ để xác nhận tính nhất quán.
