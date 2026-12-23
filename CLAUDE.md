# Hướng dẫn cho Claude

Video Remotion giới thiệu Quy hoạch chung xã Diên Thọ đến năm 2050. Đọc `BRIEF.md` trước khi làm bất cứ việc gì.

## Cách trả lời
- Tiếng Việt, ngắn gọn, thẳng vào ý chính, phản biện khi thấy sai.
- Dùng "-", không dùng gạch ngang dài.

## Nguồn chuẩn
- Lời bình, chính tả, số liệu: `docs/kich-ban.md`.
- Mốc giờ, chữ trên hình, nguồn hình: `data/scenes.json`. `docs/storyboard.md` là bản cho người đọc. Sửa một file thì sửa cả hai.
- Mốc giờ từng từ: `data/voice-timing.json`. Chính tả trong file này sai, không dùng làm phụ đề.
- Chọn clip: `docs/footage.md`.

## Quy tắc
- Không tự đổi, làm tròn hoặc bịa số liệu, tên riêng, vị trí trên bản đồ. Thiếu thì hỏi.
- Khung có `needsConfirmation: true`: dùng số hiện có, lấy từ dữ liệu, không viết cứng trong component.
- Không dùng hình gần giống cho địa danh cụ thể. Không dùng ảnh phối cảnh trong PowerPoint.
- Làng Việt - Nga luôn ghi là dự án đề xuất. Không ghi tên đình chùa chưa xác minh.
- Hình, nhạc tải ngoài: ghi nguồn và giấy phép vào `docs/nguon-tu-lieu.md`.
- Không commit footage hoặc bản render.

## Remotion
- Composition `DienTho`: 1920x1080, 30 fps, 19.200 frame. Audio: `assets/audio/voice-cut.mp3`.
- Remotion chỉ đọc file tĩnh trong `public/`. Khi tạo project, chuyển `assets/` thành `public/` hoặc đặt `Config.setPublicDir("assets")`, rồi cập nhật đường dẫn trong tài liệu.
- Chuyển động dùng `useCurrentFrame()` và `interpolate()`. CSS transition, animation không render đúng.
- Mỗi cảnh một file `src/scenes/SceneNN.tsx`. Thành phần dùng chung ở `src/components/`, màu và font ở `src/theme.ts`.
- Kiểm tra bằng ảnh tĩnh ở vài mốc giờ trước, chỉ render cả video khi được yêu cầu.

## Làm việc nhóm
- Mỗi cảnh một nhánh `scene-NN`, gộp qua pull request. Không sửa cảnh của người khác.
- Quyết định mới phải ghi vào `BRIEF.md`.
