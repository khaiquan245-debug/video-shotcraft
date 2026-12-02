# Chiếc loa báo trước 10 phút

Bản phim dùng rig SVG và chu kỳ bước RicksClips Animation Skill V1.1. Tác giả Nur Mohammad Duari (Viral Shorts by CB), CC BY 4.0. Hai xe bánh mì giữ cùng thiết kế cơ khí và chuông, với hai màu và bảng hiệu khác nhau. Bối cảnh tái sử dụng bộ phố Việt đã có, dàn thêm cổng nhà, loa phường, dây điện và xe bánh mì. Áp dụng cách bố trí nhiều lớp và nguồn nắng có hướng từ các hướng dẫn MengTo Woodland Chapter Cameras và 3D Wood Lighting Scorecard. Camera và môi trường dùng Three.js thật, nhân vật được ghép bằng card SVG.

Lời dẫn Hải Đăng từ VieNeu-TTS v3 Turbo, ONNX CPU, dịch tốc độ giữ cao độ. 176 tiếng đếm theo khoảng trắng, 35,209 giây trên track lời dẫn, xấp xỉ 5 tiếng/giây tính cả khoảng nghỉ của lời kể. Phụ đề đo theo đoạn lời đã canh và neo nhịp hình vào các đoạn. Tiếng chuông, ly vỡ, bánh xe và nền phố được tổng hợp cục bộ. Tiếng cười cuối là một câu thu bằng giọng nữ TTS và lọc dải tần loa.

VoxCPM2 được cài trong /workspace/tts-runtime/venvs/voxcpm2. Mã nguồn commit 300e4260b509066151d623dc9c0aa922cf82232b, trọng số offline revision 7936080b41163874f38610f46f438e2c0757f9fd. Test CPU tạo WAV tiếng Việt 6,24 giây, 48 kHz. Không dùng tiếng của người kể trong video tham khảo làm mẫu giọng. Bản phim giữ VieNeu vì thời gian đọc và mốc phụ đề đã khóa theo track đó.

Chuyển động tay và xe được canh dựng trên hình. Không có kiểm chứng va chạm 3D cho tay của card SVG. Bóng kiến trúc dùng bản đồ bóng tĩnh và bóng nhân vật được ghép ở chân.

- https://github.com/NurMohammadDuari/ricksclips-animation-skill
- https://creativecommons.org/licenses/by/4.0/
- https://github.com/MengTo/Skills
- https://github.com/OpenBMB/VoxCPM
- https://github.com/pnnbao97/VieNeu-TTS
