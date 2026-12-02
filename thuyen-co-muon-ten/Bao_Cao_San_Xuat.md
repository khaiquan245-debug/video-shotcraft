# Gia Cát Lượng mượn 10 vạn mũi tên

Lời dẫn lấy nguyên văn kịch bản được gửi. Đây là giai thoại thuộc truyền thống Tam Quốc diễn nghĩa. Giọng đọc VieNeu-TTS v3 Turbo ONNX chạy cục bộ, dùng preset Hải Đăng. Nhân vật dùng rig 2D của RicksClips V1.1 trong không gian Three.js.

## Những thay đổi trong mã nguồn

- `sets/detail.js` tạo lều bằng lưới vải có nếp và UV, dây căng bằng ống cong, thân thuyền bằng các hàng ván cong có UV, bó rơm bằng lõi nén và sợi instanced, thùng bằng lathe có đai và đinh tán.
- `sets/landscape.js` dùng ba dải heightfield liên tục cho các sườn đồi, thêm dải cây và cỏ ven bờ. Mặt sông có shader gợn và phản quang xấp xỉ, suy giảm theo khoảng cách, với gợn tiếp xúc quanh thuyền.
- `sets/world.js` bố trí bàn ghế theo tỷ lệ người, thêm cọc, bản đồ, quân lệnh, giá giáo, chòi canh, cầu bến và đoàn thuyền. Giữ bóng nắng và ánh lửa, tăng ánh viền mặt theo nguồn sáng tại chỗ. Các vệt tối dưới vật dụng là occlusion giả lập bằng texture cục bộ.
- `tools/asset_quality.py` kiểm tra cấp hoàn thiện và trường bằng chứng sản xuất của các tài sản khai báo. Bộ dựng có chế độ kiểm tra ba cỡ khung và dùng raycast qua tâm đầu nhân vật. Chế độ chụp canvas giữ khung ở độ phân giải gốc.
- Cảnh phát hiện chuyển cảnh sai được render lại ở cấp khung hình. Khung hình đã có được lưu làm checkpoint.

## Kết quả kiểm tra trước khi xuất

- 8 tài sản chủ chốt khai báo PRODUCTION vượt qua kiểm tra manifest. Kiểm tra manifest không đánh giá tính thẩm mỹ.
- Đã xem 18 hình thử ở sáu môi trường, mỗi nơi có ba cỡ khung. Phép thử tia nhìn ghi nhận 0 vật cản môi trường tại tâm đầu của các nhân vật đang hiện diện trong các hình thử. Kiểm tra không tính các nhân vật che nhau, không đo toàn bộ mặt và không thay cho kiểm tra từng khớp.
- Bộ film planner gốc báo còn mục trượt về camera, bố cục và nhịp diễn. Hệ thống dùng phản quang nước bằng shader, bóng đổ Three.js và occlusion cục bộ. Chưa có phản chiếu bằng một lượt render riêng, volumetric fog hoặc SSAO toàn cảnh.
- Âm thanh gồm nhịp trống, tiếng tên, rơm, chuyển đoạn tổng hợp cục bộ. Hai âm thanh bổ sung từ Wyzowl, theo giấy phép CC0, là foley-wood-touch và props-splash. Không dùng nhạc nền.
- Hình và rig dùng RicksClips Animation Skill V1.1 của Nur Mohammad Duari (Viral Shorts by CB), CC BY 4.0. Môi trường, mô hình và dàn cảnh được tạo cho tập này.

Nguồn skill <https://github.com/NurMohammadDuari/ricksclips-animation-skill>
Giấy phép <https://creativecommons.org/licenses/by/4.0/>

## Kiểm tra MP4 sau khi ghép

H.264, 1.580 khung native, 1080 × 1920, 30 FPS, 52,667 giây. Âm thanh AAC stereo 48 kHz, -13,9 LUFS. Giải mã đầy đủ không báo lỗi. Công cụ không phát hiện khung đen hoặc đoạn đông cứng từ 12 khung trở lên. Phép đo sai khác khung hình đánh dấu 25 mốc, gồm điểm cắt và thay đổi hình. 41 mục film planner trên kế hoạch đã sửa có 26 đạt, 7 cảnh báo và 8 chưa đạt.
