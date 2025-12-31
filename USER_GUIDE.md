# TÀI LIỆU HƯỚNG DẪN SỬ DỤNG VEOFORGE

**Phiên bản 2.0.0**

---

## 1. GIỚI THIỆU CHUNG

VeoForge là ứng dụng desktop tự động tạo video quảng cáo sản phẩm sử dụng AI. Ứng dụng tích hợp với Google Veo 3 để tạo video affiliate hoàn chỉnh với nhiều template và tùy chọn nâng cao.

### Yêu Cầu Hệ Thống

#### Hệ Điều Hành
- **macOS**: 10.12 trở lên (hỗ trợ Apple Silicon M1/M2/M3)
- **Windows**: Windows 10 64-bit trở lên

#### Phần Cứng
- **RAM**: Tối thiểu 4GB (khuyến nghị 8GB+)
- **Ổ cứng**: 1GB cho ứng dụng + dung lượng cho video
- **Kết nối**: Internet ổn định

---

## 2. KÍCH HOẠT VÀ CẤU HÌNH

### 2.1. Kích hoạt License

Khi mở ứng dụng lần đầu, bạn sẽ cần nhập License Key.

**Bước 1**: Mở ứng dụng VeoForge, màn hình sẽ hiển thị giao diện kích hoạt

**Bước 2**: Liên hệ support để được cấp License Key

**Bước 3**: Nhập License Key được cấp (định dạng: `XXXX-XXXX-XXXX-XXXX`)

**Bước 4**: Nhấn **Activate** và sử dụng

> **Lưu ý**: License có 2 loại:
> - **Credit Account**: Sử dụng credit của hệ thống, không cần config API
> - **Self-Provided Account**: Tự cung cấp API key và cookie

### 2.2. Đổi thiết bị

Nếu cần đổi qua thiết bị khác:

**Bước 1**: Vào **Settings** → Nhấn nút **Đổi License Key**

**Bước 2**: Liên hệ support để reset license

**Bước 3**: Kích hoạt lại trên thiết bị mới

### 2.3. Cấu hình API (Self-Provided Account)

> **Bỏ qua phần này nếu bạn dùng Credit Account**

#### 2.3.1. Lấy API Token

**Bước 1**: Truy cập https://aistudio.google.com/apikey

**Bước 2**: Tạo API Key mới (nếu chưa có)

**Bước 3**: Sao chép API Key (định dạng: `AIza...`)

**Bước 4**: Vào **Settings** → **API Configuration** → Dán vào ô **Gemini API Key**

**Bước 5**: Nhấn **Save Settings**

#### 2.3.2. Lấy Google Cookie (Veo3)

**Bước 1**: Truy cập https://labs.google/fx/tools/flow/

**Bước 2**: Đăng nhập tài khoản Google

**Bước 3**: Cài Extension **Cookie Editor** trên Chrome/Edge

**Bước 4**: Click icon Cookie Editor → Chọn **Export** → **Header String**

**Bước 5**: Vào **Settings** → **API Configuration** → Dán vào ô **Google Cookie (Veo3)**

**Bước 6**: Nhấn **Refresh** để kiểm tra Veo3 Credits

**Bước 7**: Nhấn **Save Settings**

#### 2.3.3. Cấu hình Captcha Service

**Bước 1**: Chọn nhà cung cấp captcha:
- **YesCaptcha** (khuyến nghị)
- **OMOCaptcha**
- **CapSolver**

**Bước 2**: Đăng ký tài khoản tại nhà cung cấp đã chọn

**Bước 3**: Lấy API Key từ dashboard

**Bước 4**: Vào **Settings** → **Captcha Service** → Nhập API Key

**Bước 5**: Nhấn **Save Settings**

---

## 3. CÁC CHỨC NĂNG CHÍNH

### 3.1. Dashboard

Màn hình tổng quan hiển thị:
- **Tổng video đã tạo**
- **Video tuần này**
- **Tổng thời lượng**
- **Veo3 Credits** (chỉ hiện với Self-Provided Account)
- **Video gần đây**
- **Quick Actions**: Truy cập nhanh các chức năng

### 3.2. Tạo Video Cơ Bản (Create)

Video cơ bản là video mẫu sử dụng sản phẩm với template có sẵn.

#### Bước 1: Chọn Template (Motip)

Scroll ngang để xem các template:
- **Người mẫu giới thiệu**: Model presenting sản phẩm (full-body shots)
- **Hand Showcase**: Tay cầm/giới thiệu sản phẩm
- **Custom Motips**: Template tự tạo (nếu có)

> **Mẹo**: Hover vào motip để xem preview video

#### Bước 2: Chọn Ảnh Đầu Vào

1. **Product Image**: Nhấn vùng **Ảnh Sản Phẩm** để chọn
   - Ảnh nên rõ ràng, nền đơn giản (nền trắng tốt nhất)
   - Định dạng: JPG, PNG
   - Kích thước khuyến nghị: 1024x1024 trở lên

2. **Person Image**: Nhấn vùng **Ảnh Mẫu** để chọn
   - Ảnh người chụp toàn thân, rõ mặt và dáng
   - Tư thế đứng thẳng, tay để tự nhiên
   - Nền đơn giản sẽ cho kết quả tốt hơn

> **Lưu ý**: Với template "Hand Showcase", cần thêm **Back Product Image**

#### Bước 3: Chọn Chế Độ

- **Auto Mode**: Tự động chạy hết các bước
- **Manual Mode**: Dừng sau mỗi bước để review

#### Bước 4: Bắt Đầu Tạo Video

**Bước 4.1**: Kiểm tra credit (Credit Account) hoặc Veo3 Credits (Self-Provided)

**Bước 4.2**: Nhấn nút **Start** để bắt đầu

**Bước 4.3**: Theo dõi tiến trình:
1. ✅ Master Image (ảnh blend product + model)
2. ✅ Angle Images (4 góc nhìn khác nhau)
3. ✅ Video Generation (6-8 videos)
4. ✅ Post-Processing (cắt, shuffle, ghép nhạc)

> **Mẹo**: Nhấn **Stop** bất kỳ lúc nào để dừng workflow

#### Bước 5: Xem Kết Quả

- Video hoàn chỉnh hiển thị trong preview player
- Nhấn **Save Video** để lưu về máy
- Video tự động được lưu vào **Library**
- Có thể **Download** hoặc **Open in Finder**

### 3.3. Custom Motip (Template Tùy Chỉnh)

Tạo template riêng với các góc quay và prompt tùy chỉnh.

#### 3.3.1. Tạo Motip Mới

**Bước 1**: Trong tab **Create**, nhấn nút **+** (Tạo mới) ở motip selector

**Bước 2**: Điền thông tin:
- **Tên Motip**: Tên template (VD: "Quay 360 độ")
- **Mô tả**: Mô tả ngắn gọn
- **Icon**: Chọn emoji đại diện
- **Thời lượng**: 8 giây (mặc định)
- **Yêu cầu người mẫu**: Tích nếu cần ảnh model

**Bước 3**: Thêm Shot (góc quay):
- Nhấn **Add Shot**
- Nhập **Camera Angle**: VD: "Front view", "Side view"
- Nhập **Prompt**: Mô tả chi tiết cảnh quay
- Thêm tối đa 4 shots

**Bước 4**: Cấu hình bổ sung:
- **Random Concat**: Tích để shuffle các đoạn video

**Bước 5**: Nhấn **Save** để lưu

#### 3.3.2. Chỉnh Sửa Motip

**Bước 1**: Hover vào custom motip

**Bước 2**: Nhấn icon **Edit** (✏️)

**Bước 3**: Chỉnh sửa và nhấn **Save**

#### 3.3.3. Export/Import Motip

**Export**:
- Nhấn icon **Download** (⬇️) trên custom motip
- Chọn vị trí lưu file JSON

**Import**:
- Nhấn nút **Import** ở header motip selector
- Chọn file JSON đã export
- Motip sẽ tự động thêm vào danh sách

#### 3.3.4. Xóa Motip

**Bước 1**: Hover vào custom motip

**Bước 2**: Nhấn icon **Delete** (🗑️)

**Bước 3**: Xác nhận xóa

### 3.4. AI Movie Maker (Story Mode)

Tạo phim ngắn từ ý tưởng sử dụng AI.

**Bước 1**: Nhập **Story Idea** (ý tưởng câu chuyện)

**Bước 2**: Chọn **Style** (phong cách phim)

**Bước 3**: Chọn **Duration** (thời lượng)

**Bước 4**: Nhấn **Generate** để tạo

> **Tính năng mới trong v2.0**

### 3.5. Review Sản Phẩm (AI Voice)

Tạo video review với AI voice tự động viết kịch bản.

#### Bước 1: Chọn Ảnh

Tương tự như **Create**, chọn **Product Image** và **Person Image**

#### Bước 2: Chọn Giọng Nói

Hệ thống hỗ trợ nhiều giọng AI:
- **Nữ Miền Bắc**: Giọng trẻ trung, năng động
- **Nam Miền Nam**: Giọng trầm, tin cậy
- **Nữ Miền Trung**: Giọng dịu dàng
- Và nhiều lựa chọn khác

#### Bước 3: Mô Tả Sản Phẩm (Tùy Chọn)

Nhập thêm thông tin về sản phẩm để AI viết kịch bản tốt hơn:
- Tính năng nổi bật
- Ưu điểm
- Đối tượng sử dụng

> **Ví dụ**: "Túi xách da cao cấp, chống nước, nhiều ngăn"

#### Bước 4: Bắt Đầu

Nhấn **Start** để tạo video review với voice

**Quy trình**:
1. ✅ Master Image
2. ✅ Video Generation
3. ✅ AI Script Generation (viết kịch bản)
4. ✅ Voice Synthesis (tạo giọng nói)
5. ✅ Final Composition (ghép video + voice + nhạc)

### 3.6. Tạo Số Lượng Lớn (Batch)

Xử lý nhiều sản phẩm cùng lúc với cùng template.

#### Bước 1: Chọn Chế Độ

- **Video Cơ Bản**: Video với template (motip) và nhạc
- **Review Sản Phẩm**: Video review với AI voice

#### Bước 2: (Chỉ với Video Cơ Bản) Chọn Cấu Hình

**Thời lượng video**:
- 15 giây (100 credits/video)
- 30 giây (200 credits/video)
- 45 giây (300 credits/video)

**Template (Motip)**:
- Scroll ngang để chọn template như ở tab Create

#### Bước 3: Chọn Thư Mục Sản Phẩm

**Bước 3.1**: Nhấn vùng **Thư mục sản phẩm**

**Bước 3.2**: Chọn folder chứa ảnh sản phẩm
- Tất cả ảnh JPG/PNG trong folder sẽ được xử lý
- Số lượng ảnh hiển thị ngay

#### Bước 4: Chọn Ảnh Mẫu

**Bước 4.1**: Nhấn vùng **Ảnh Mẫu**

**Bước 4.2**: Chọn 1 ảnh người mẫu
- Ảnh này sẽ được dùng cho TẤT CẢ sản phẩm

#### Bước 5: (Chỉ với Review) Chọn Giọng Nói

Chọn giọng AI và nhập mô tả chung cho tất cả sản phẩm

#### Bước 6: Bắt Đầu Batch

**Bước 6.1**: Kiểm tra credit:
- Total credits = (số ảnh) × (credit per video)
- VD: 10 ảnh × 200 credits = 2000 credits

**Bước 6.2**: Nhấn **Bắt đầu**

**Bước 6.3**: Theo dõi tiến trình:
- Hàng đợi hiển thị tất cả ảnh
- Ảnh đang xử lý có viền xanh
- Ảnh hoàn thành có tick xanh ✓
- Ảnh lỗi có dấu X đỏ

**Bước 6.4**: Nhấn **Dừng** bất kỳ lúc nào để stop batch

#### Bước 7: Xem Video Hoàn Thành

- Video hoàn thành hiển thị ở phần **Video hoàn thành**
- Click vào video để xem/mở
- Video tự động lưu vào output folder và Library

### 3.7. Library (Thư Viện)

Quản lý tất cả video đã tạo.

#### Chức năng:

1. **Xem video**: Click vào thumbnail để preview
2. **Open in Finder**: Mở folder chứa video
3. **Delete**: Xóa video khỏi library
4. **Filter**: Lọc theo ngày tạo
5. **Search**: Tìm kiếm theo tên

#### Thông tin video:

- Thumbnail preview
- Tên file
- Ngày tạo
- Kích thước file
- Thời lượng

---

## 4. TIPS & TRICKS

### 4.1. Chọn Ảnh Tốt

**Product Image**:
- ✅ Nền trắng hoặc trong suốt
- ✅ Sản phẩm chiếm 70-80% khung hình
- ✅ Ánh sáng đều, không quá tối/sáng
- ❌ Tránh ảnh mờ, bị cắt xén

**Person Image**:
- ✅ Chụp toàn thân, đứng thẳng
- ✅ Tay để tự nhiên, không che khuất
- ✅ Mặc trang phục phù hợp với sản phẩm
- ❌ Tránh ảnh góc quá nghiêng, tư thế lạ

### 4.2. Tối Ưu Hiệu Suất

1. **Chế độ Auto**: Nhanh hơn Manual mode
2. **Batch nhỏ**: Nên batch 10-20 sản phẩm/lần
3. **Network**: Đảm bảo internet ổn định
4. **Close apps**: Tắt app khác khi render

### 4.3. Xử Lý Lỗi

**Lỗi "Không đủ credit"**:
- Kiểm tra số dư trong Settings
- Liên hệ support để nạp thêm

**Lỗi "Token expired"**:
- Vào Settings → Lấy lại token/cookie mới

**Lỗi "Generation failed"**:
- Kiểm tra ảnh đầu vào
- Thử lại với ảnh khác
- Liên hệ support nếu lỗi lặp lại

**Video bị dừng giữa chừng**:
- Nhấn Stop và Start lại
- Kiểm tra internet connection

### 4.4. Quản Lý Credit

**Credit Account**:
- Credit tự động trừ khi tạo video thành công
- 1 video cơ bản = 100-300 credits (tùy thời lượng)
- 1 video review = 120 credits
- Xem số dư tại Dashboard

**Self-Provided Account**:
- Sử dụng Veo3 Credits của Google
- Xem số dư tại Settings → Refresh
- Không tốn credit của hệ thống

---

## 5. PHỤ LỤC

### 5.1. Phím Tắt

| Phím tắt | Chức năng |
|----------|-----------|
| `Cmd/Ctrl + ,` | Mở Settings |
| `Cmd/Ctrl + L` | Đi tới Library |
| `Cmd/Ctrl + N` | Tab Create |
| `Cmd/Ctrl + R` | Refresh Dashboard |
| `Space` | Play/Pause video preview |

### 5.2. Định Dạng Hỗ Trợ

**Input**:
- Ảnh: JPG, JPEG, PNG
- Kích thước: 512x512 đến 4096x4096

**Output**:
- Video: MP4 (H.264)
- Resolution: 1080x1920 (9:16 portrait)
- Framerate: 24fps
- Audio: AAC 128kbps

### 5.3. Credit Pricing

| Loại Video | Thời lượng | Credit |
|------------|------------|--------|
| Video Cơ Bản | 15 giây | 100 |
| Video Cơ Bản | 30 giây | 200 |
| Video Cơ Bản | 45 giây | 300 |
| Review Sản Phẩm | ~30 giây | 120 |

### 5.4. Hỗ Trợ

**Email**: support@veoforge.com  
**Website**: https://veoforge.com  
**Documentation**: https://docs.veoforge.com

---

**© 2024 VeoForge. All rights reserved.**  
*Version 2.0.0 - Updated December 26, 2024*
