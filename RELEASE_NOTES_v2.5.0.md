# Release v2.5.0 — ghi chú đăng kèm (draft, chưa đăng)

## Tiêu đề release
`SignalTube Desktop Pro v2.5.0`

## Tag
`v2.5.0` (tạo lúc đăng release, trỏ về main)

## Mô tả release (paste vào ô description của GitHub Release)

SignalTube Desktop Pro 2.5.0 — bộ công cụ nghiên cứu xu hướng YouTube, phân tích đối thủ,
sáng tạo nội dung AI (Gemini Studio) và tự động hóa trình duyệt, dành cho Windows 10/11 (64-bit).

**Tải về:** file `SignalTube_Setup_2.5.0.exe` đính kèm bên dưới (bộ cài trực tiếp, không có file .zip).

**Kiểm tra file — SHA-256:**
```
2199580cbc6485dc2daeee67aefd4d1a0a18c2c63e32b5ddbdc9f8212c35365a
```
PowerShell (tùy chọn): `Get-FileHash .\SignalTube_Setup_2.5.0.exe -Algorithm SHA256`

**Cài đặt:** chạy file .exe và làm theo hướng dẫn. Nếu Windows / Edge hiện cảnh báo
SmartScreen ("isn't commonly downloaded" / "Windows protected your PC"): Edge → `...` →
Keep → Show more → Keep anyway; khi mở file cài đặt → More info → Run anyway.
Yêu cầu: Windows 10/11 x64, Microsoft Edge WebView2 Runtime (có sẵn mặc định).

**Tính năng chính:** Trend Explorer (chỉ số VPH, xuất CSV), 1-Click Trend → AI kịch bản,
Gemini Studio (prompt mẫu creator, kết quả Markdown), Channel Watch & Competitor Intelligence,
Creator Planner & Alerts, Video SEO Toolkit, Chrome Profiles & Browser Automation (gói Pro),
Local-First & Cloud Sync.

**Tài liệu:** 4 file PDF trong repo — Hướng dẫn nhanh + Hướng dẫn chi tiết (Tiếng Việt),
Quick Start + User Manual (English).

**Lưu ý:** repo này chỉ đăng bộ cài đặt và tài liệu hướng dẫn, không kèm mã nguồn.

---

## Checklist lúc đăng (cho Muse lúc làm qua trình duyệt của Toanh)
- [ ] Repo công khai, tên đề xuất `SignalTube` (hoặc `SignalTube-Desktop-Pro`)
- [ ] Commit lên repo: README.md + 4 PDF + file .sha256 (KHÔNG commit file .exe —
      GitHub web chỉ cho file repo ≤ 25 MB, .exe 50,6 MB phải đính kèm ở Release)
- [ ] Tạo Release v2.5.0, tag v2.5.0, paste mô tả trên
- [ ] Đính kèm `SignalTube_Setup_2.5.0.exe` làm Release asset (giới hạn asset 2 GB — OK)
- [ ] Kiểm tra lại SHA-256 của asset sau khi tải lên khớp mã trên
- [ ] Đặt Release làm "Latest release"

## Còn thiếu duy nhất
- Username GitHub của Toanh (tài khoản đăng ký bằng Google — không cần đặt mật khẩu,
  đăng nhập bằng "Sign in with Google" trên Chrome của Toanh; username xem ở
  github.com/settings/profile hoặc góc phải sau khi đăng nhập).
