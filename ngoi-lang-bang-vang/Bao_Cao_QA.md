# Ngôi Làng Bằng Vàng

Lời dẫn tiếng Việt được tạo cục bộ bằng VieNeu-TTS. Adapter nhận tên Minh Quân và dùng preset Hải Đăng đã cấu hình. 18 đoạn lời dẫn giữ nội dung kịch bản. Số 10 được viết thành chữ cho bộ đọc. Tốc độ sau khi căn nhịp là 5,50 tiếng/giây. Phụ đề dùng mốc câu đo từ giọng và ước lượng các cụm bên trong câu.

Một ngôi làng 3D dùng chung vị trí đường, giếng và các lô nhà. Nhà đất, mái ngói và cây khô đổi sang phiên bản ngôi làng giàu có. Màu sơn và độ nhám của nhà, xe và đạo cụ được nội suy khi trời mưa. Mô hình có những chi tiết nhận dạng gồm giếng xây, băng tải, vòi phun, bàn ghế, xe đạp và bồn cầu. Mưa, vũng nước, gợn tròn và sơn chảy có vận động riêng. Ánh sáng sử dụng đèn hướng có bóng đổ, ánh trời, đèn hiên và phản xạ từ bản đồ môi trường. Vũng nước và dòng sơn là hiệu ứng đồ họa 3D được thiết lập theo cảnh.

Quỹ đạo camera có 4 lần cắt có chủ ý. Kiểm tra số học trên từng khung cho vị trí, hướng và tính liên tục giữa các đường máy. Nhân vật giữ cách thể hiện 2D theo từng bộ phận trong không gian 3D, có vị trí tay nối theo đạo cụ ở các động tác đã dàn dựng. Các động tác không dùng mô phỏng vật lý toàn thân.

Nguồn âm thanh gồm lời kể local, foley tự tổng hợp và tài sản Wyzowl CC0. Bước QC Wyzowl kiểm tra bản phối theo mốc thiết lập, mức âm và file video. Sáu hiệu ứng tổng hợp được ghi riêng trong foley-provenance.json. Nhạc nền và mưa được tổng hợp cục bộ. Không dùng API trả phí. Bản này giữ các dự án cũ và xuất vào thư mục mới.
SPECS 1080x1920 30/1 fps, 1554 frames, 51.800 s; audio: aac 48000 Hz 2ch
LOUDNESS I:         -14.0 LUFS | LRA:         1.2 LU | Peak:       -2.0 dBFS
SILENCES none
FRAMES 1554; black []; unplanned white []; frozen spans >=12f []
POPS (unplanned frame-diff spikes > 3x local median): [56, 286, 403, 520, 775, 888, 1042, 1470, 1553]
MOTION mean diff 2.65; frames with diff<0.3 (held): 33 (2%)

PER SHOT  (luma mean / std / p2 / p98 / saturation mean, medians over the shot)
  shot  0 f0-78: 0.589 / 0.200 / 0.185 / 0.947 / 0.342
  shot  1 f79-173: 0.586 / 0.204 / 0.151 / 0.956 / 0.345
  shot  2 f174-287: 0.534 / 0.222 / 0.113 / 0.956 / 0.343
  shot  3 f288-338: 0.492 / 0.211 / 0.112 / 0.809 / 0.378
  shot  4 f339-404: 0.562 / 0.197 / 0.169 / 0.859 / 0.441
  shot  5 f405-521: 0.518 / 0.215 / 0.112 / 0.798 / 0.349
  shot  6 f522-633: 0.563 / 0.237 / 0.114 / 0.965 / 0.308
  shot  7 f634-776: 0.536 / 0.219 / 0.171 / 0.798 / 0.505
  shot  8 f777-889: 0.533 / 0.217 / 0.171 / 0.798 / 0.514
  shot  9 f890-960: 0.509 / 0.209 / 0.132 / 0.956 / 0.439
  shot 10 f961-1043: 0.449 / 0.185 / 0.130 / 0.958 / 0.400
  shot 11 f1044-1092: 0.419 / 0.177 / 0.131 / 0.956 / 0.433
  shot 12 f1093-1193: 0.438 / 0.194 / 0.130 / 0.960 / 0.380
  shot 13 f1194-1286: 0.437 / 0.195 / 0.130 / 0.958 / 0.272
  shot 14 f1287-1360: 0.408 / 0.210 / 0.070 / 0.806 / 0.297
  shot 15 f1361-1416: 0.542 / 0.221 / 0.142 / 0.946 / 0.355
  shot 16 f1417-1471: 0.437 / 0.204 / 0.129 / 0.958 / 0.266
  shot 17 f1472-1553: 0.428 / 0.182 / 0.133 / 0.955 / 0.275
# Audio Quality Report

Status: PASS
Events: 2; distinct Wyzowl assets: 2

## Measurements

- duration_seconds: 51.8
- clipped_samples: 0
- sample_peak: 0.7568331956863403
- channel_rms: [0.1475909799337387, 0.1475909799337387]
- channel_difference_db: 0.0
- integrated_lufs: -14.0
- true_peak_dbtp: -2.0
- max_sync_error_frames: 0.0
- max_effect_to_voice_db_in_voiced_100ms: -23.41492462158203
- end_edge_peak: 0.0002688169479370117
- video: {'width': 1080, 'height': 1920, 'fps': '30/1', 'duration': 51.8}

## Errors

- None.

## Warnings

- None.

## Scope

Against animation markers and sampled actual encoded frames; not automatic image contact detection.
Ducking plus a measured effect/voice proxy; not a human listening guarantee.

All selected library sources are CC0 with source URL, commit and SHA-256 retained in sfx-timeline.json. No paid API. Native approved voice files are read-only inputs.
