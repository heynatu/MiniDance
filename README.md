# MiniLive

**Tô màu, quét tranh và xem nhân vật sống dậy.** MiniLive là web miễn phí: in tranh tô màu khổ A4, để bé tô, rồi quét bằng camera. Nhân vật bước ra khỏi trang giấy thành bạn 3D biết nhảy, xoay và làm trò khi bé chạm vào.

- Không quảng cáo, không công cụ thống kê, không gọi tới máy chủ bên ngoài.
- Ảnh quét, nhân vật 3D, ảnh chụp và video đều được xử lý ngay trên thiết bị.
- Camera và thư viện ảnh chỉ mở sau khi chủ thiết bị bấm đồng ý (ít nhất một lần, thu hồi được trong mục Quyền riêng tư), sau đó trình duyệt hỏi thêm một lần nữa.
- Web bắt buộc đăng nhập. Toàn bộ ứng dụng được **mã hoá**: không có tài khoản thì không mở được, kể cả khi ai đó có đường dẫn.
- Chạy mượt trên laptop, điện thoại và máy tính bảng. Đăng lên **Vercel** hoặc **GitHub Pages** miễn phí.

## Tính năng

| Mục | Nội dung |
|---|---|
| Thư viện tranh | 7 nhân vật gốc (cá voi, khủng long, bướm, bạch tuộc, tên lửa, mèo, gà con) và trang "Bé tự sáng tạo". Lọc theo chủ đề, xem mẫu đã tô, tải SVG. |
| In A4 | In một hoặc nhiều trang, nhiều bản cho cả lớp, ghi chú tên lớp ở đầu trang, in kèm bản mẫu đã tô. Lưu PDF bằng hộp thoại in của trình duyệt. |
| Quét tranh | Camera tự nhận bốn ô vuông đen và tự chụp khi giữ yên. Nhận ra trang nào nhờ dãy mã ở cuối trang. Nắn phối cảnh, cân bằng trắng cục bộ. Có chế độ kéo bốn góc bằng tay. |
| Nhân vật 3D | Tranh của bé được "thổi phồng" thành thú bông 3D có xương, chuyển động riêng cho từng nhân vật, đứng trên chính trang giấy. Chạm để làm trò, kéo để xoay, chụm hai ngón để phóng to. |
| Bé tự sáng tạo | Bé vẽ nhân vật bất kỳ, MiniLive tự tách hình vẽ và cho nó nhảy múa. |
| Thực tế (AR) | Dùng camera làm nền để đặt nhân vật vào khung cảnh thật. |
| Chụp ảnh, quay video | Lưu thẳng vào máy (hoặc mở bảng chia sẻ trên điện thoại). |
| Bộ sưu tập | Lưu tranh đã quét trên chính thiết bị đó (IndexedDB), chơi lại sau. |
| Quản trị | Chỉ chủ sở hữu. Thêm, xoá, đặt lại mật khẩu thành viên, tạo hàng loạt tài khoản cho lớp, in phiếu đăng nhập, đổi khoá bảo mật. |

### Có gì mới ở bản 2

| Mục | Nội dung |
|---|---|
| Hai chế độ quét | **Tranh trong thư viện**: camera tự nhận trang; sau khoảng 2,5 giây chưa thấy đủ bốn góc thì nút **Chụp ngay** nhấp nháy, không bao giờ bắt chờ. **Bé tự sáng tạo hoặc ảnh bất kỳ**: hai nút **Chụp ảnh ngay** và **Tải ảnh từ thiết bị**, bỏ qua bước đối chiếu thư viện, đi thẳng tới cắt bốn góc và tách nền. |
| Ảnh đúng chiều | Đọc cờ EXIF Orientation trước khi vẽ lên canvas (tự kiểm tra trình duyệt đã xoay hay chưa để không xoay hai lần). Có nút **Xoay 90°** ở bước cắt góc và bước chỉnh. |
| Cắt bốn góc | Bốn đỉnh luôn được sắp lại theo chiều kim đồng hồ (trên trái, trên phải, dưới phải, dưới trái). Kích thước ảnh ra tính theo độ dài cạnh thật, không ép tỷ lệ. Tự tìm mép tờ giấy (kể cả khi có bóng đổ) hoặc bốn ô vuông đen. |
| Cân bằng trắng cục bộ | Ước lượng màu giấy theo từng vùng (hai mức chi tiết), chỉ làm trắng phần giấy sáng, ít màu; màu vẽ tay giữ nguyên, bóng đổ không bị biến thành mảng đen. |
| Tách nền sạch | Co biên 2,5 %, xoá đường khung thẳng và mảnh vụn dính mép trước khi giữ khối liên thông lớn nhất; đóng lỗ bằng morphological closing; giữ các chi tiết rời đủ lớn. |
| Chống khuyết hình | Tự thêm vùng đệm 4 % quanh khung cắt nếu ảnh còn dữ liệu. Khi nhân vật chạm mép (mép ảnh hoặc mép giấy), tự mở rộng khung 12 % phía đó và vẽ bù: màu soi gương từ chính bức vẽ, viền cùng màu mực, khép tròn. Vùng tranh gốc được khoá nguyên vẹn. Có nút **Bỏ vẽ bù**. |
| Bộ chỉnh lớp tách nền | Cọ **Xoá**, cọ **Giữ**, **Chạm chọn** (bật hoặc tắt cả một mảng màu hay chi tiết rời), **Kéo ảnh**, cỡ cọ, phóng to hoặc thu nhỏ (lăn chuột, chụm hai ngón), **Hoàn tác** và **Làm lại** (Ctrl+Z, Ctrl+Y), **Đặt lại**, **Xem lớp tách nền** trên nền caro. Mặt nạ đã chỉnh được lưu cùng tranh trong bộ sưu tập. |
| Lời thoại và nhạc | Mỗi nhân vật có lời chào và màn trình diễn riêng dài 10 đến 20 giây: lời thoại, hiệu ứng, động tác và nhạc nền riêng (bé tự sáng tạo có nhạc cổ vũ). Nút **Trò chuyện** đổi lần lượt các lời chào. Một bộ điều phối đảm bảo không bao giờ phát chồng tiếng, nhạc tự nhỏ lại khi nhân vật nói, phụ đề hiện trong bong bóng. |
| Giọng đọc | Dùng giọng tiếng Việt cài sẵn trong máy (không gửi dữ liệu đi), cao độ trong trẻo. Máy chưa có giọng tiếng Việt thì nhân vật nói bằng giọng "líu lo" theo đúng dấu thanh và hiện phụ đề. Giọng trực tuyến của trình duyệt chỉ dùng khi bật trong mục Quyền riêng tư (mặc định tắt). |

> Muốn giọng đọc thật: Windows vào **Cài đặt, Thời gian và ngôn ngữ, Giọng nói, Thêm giọng nói, Tiếng Việt**. Android: **Cài đặt, Ngôn ngữ, Chuyển văn bản thành giọng nói**, tải dữ liệu Tiếng Việt. iPhone/iPad: **Cài đặt, Trợ năng, Nội dung được đọc, Giọng nói, Tiếng Việt**.

## Bảo mật hoạt động thế nào

```
public/access.json  (công khai, an toàn)      MINILIVE_SECRET  (bí mật, chỉ nằm trong cài đặt Vercel/GitHub)
  mỗi tài khoản = khoá K được "gói" bằng            = khoá K (AES-256)
  PBKDF2-SHA256 600.000 vòng từ tên + mật khẩu                │
                │                                             ▼
                ▼                                 lúc build: ứng dụng được mã hoá AES-GCM thành dist/app.bin
  đăng nhập đúng → mở được K → giải mã app.bin → chạy ứng dụng
```

- `access.json` **không chứa tên đăng nhập hay mật khẩu** ở dạng đọc được, nên đưa lên GitHub an toàn.
- Danh sách tài khoản chỉ quản trị viên giải mã được (kho riêng mã hoá bằng khoá của quản trị).
- Nếu thiếu `MINILIVE_SECRET`, bản build **không bao giờ** chứa mã ứng dụng ở dạng thường: web chỉ hiện trang đăng nhập hoặc trang thiết lập.
- `npm run check` (tự chạy trước mỗi build) chặn mọi file có dạng khoá bí mật trước khi lên GitHub.
- Trên Vercel có thêm các header bảo mật (CSP, chặn nhúng iframe, Permissions-Policy chỉ cho camera của chính trang).
- Muốn chặn hẳn một người đã bị xoá tài khoản: vào Quản trị, bấm **Đổi khoá bảo mật**.

## Đưa lên web

> Dự án đã có sẵn tài khoản quản trị riêng của chủ sở hữu trong `public/access.json` (đã mã hoá, không đọc ra được tên hay mật khẩu). Thông tin đăng nhập quản trị **không** được ghi ở bất kỳ đâu trong repo này.

### Vercel (khuyến nghị, repo riêng tư)

1. vercel.com, **Add New**, **Project**, chọn repo `MiniLive`, bấm **Deploy**. Không cần chỉnh gì: cấu hình đã có trong `vercel.json`.
2. Lần build đầu chưa có khoá nên web hiện trang **"Web đang chờ khoá bảo mật"**. Đây là đúng thiết kế: mã ứng dụng không bao giờ bị lộ khi thiếu khoá.
3. Lấy khoá `MINILIVE_SECRET` theo một trong hai cách:
   - mở file `.env.local` trong thư mục dự án trên máy của chủ sở hữu (file này không bao giờ được đưa lên GitHub), hoặc
   - trên trang "Web đang chờ khoá bảo mật", đăng nhập bằng tài khoản quản trị, khoá sẽ hiện ra kèm nút **Chép**.
4. Vercel, **Settings**, **Environment Variables**: thêm `MINILIVE_SECRET` = khoá vừa chép, chọn **Production**, **Save**.
5. **Deployments**, bấm **⋯** ở bản mới nhất, **Redeploy**. Khoảng một phút sau là đăng nhập được.

### GitHub Pages (chỉ với repo công khai)

1. Repo, **Settings**, **Pages**, **Source**: **GitHub Actions**.
2. **Settings**, **Secrets and variables**, **Actions**, **New repository secret**: `MINILIVE_SECRET` = khoá ở trên.
3. Tab **Actions**, workflow **Deploy MiniLive**, **Run workflow**.

> Nếu chỉ dùng Vercel, workflow GitHub vẫn chạy để kiểm tra build nhưng tự bỏ qua bước đăng lên Pages, không báo lỗi.

### Đưa mã nguồn lên một repo khác (khi cần)

Dùng git (chắc chắn nhất) hoặc **kéo thả cả thư mục** vào trang GitHub. Đừng dùng nút "choose your files" vì nó không chọn được thư mục, khi đó Vercel sẽ báo `Cannot find module scripts/build.mjs`.

```bash
git remote add origin https://github.com/<tên-bạn>/<tên-repo>.git
git push -u origin main
```

## Quản lý tài khoản

1. Đăng nhập bằng tài khoản quản trị, mở menu **Tài khoản** (góc phải), chọn **Quản trị tài khoản**, nhập lại tên và mật khẩu quản trị.
2. Thêm tài khoản lẻ hoặc **Tạo tài khoản cho cả lớp** (ví dụ `lop2a-01` đến `lop2a-30`, mỗi bạn một mật khẩu dễ gõ). In **phiếu đăng nhập** A4 để phát.
3. Mọi tài khoản thêm mới đều là **Thành viên**: dùng được mọi tính năng nhưng không vào được trang Quản trị, không xem được danh sách tài khoản hay khoá bảo mật. Chỉ chủ sở hữu là quản trị viên.
4. Bấm **Tải access.json**, đưa lên thư mục `public` của repo (hoặc nhờ người làm kỹ thuật `git push`). Bấm **Kiểm tra web đã cập nhật** để chắc chắn.

Mật khẩu chỉ hiện ngay lúc tạo, MiniLive không lưu ở đâu. Thành viên quên mật khẩu thì quản trị viên đặt lại. Tên tài khoản không hiện trên thanh điều hướng, chỉ hiện khi chính người đó mở menu.

**Đổi khoá bảo mật**: cập nhật `MINILIVE_SECRET` trên Vercel **trước**, rồi mới tải `access.json` mới lên. Nếu làm ngược thứ tự, build sẽ dừng với thông báo "không khớp" và web cũ vẫn chạy bình thường cho tới khi bạn sửa.

**Quên khoá MINILIVE_SECRET**: đăng nhập quản trị, vào Quản trị, bấm **Xem khoá hiện tại**.

## Chạy trên máy (tuỳ chọn, cho người làm kỹ thuật)

Cần Node.js 20.19 trở lên.

```bash
npm install
npm run dev        # http://localhost:5173  (chế độ phát triển, không mã hoá)
npm run check      # quét khoá bí mật trước khi đưa lên GitHub
npm run build      # build như trên Vercel/GitHub
npm run preview    # build rồi chạy thử bản mã hoá ở http://localhost:4173
```

Để `npm run preview` có ứng dụng đầy đủ: chép `.env.example` thành `.env.local` và dán `MINILIVE_SECRET` vào. File `.env.local` đã bị git bỏ qua; **đừng** tải nó lên GitHub.

## In tranh cho học sinh

- Thư viện tranh, chọn tranh, **In A4** (hoặc tick nhiều tranh rồi in một lần).
- Hộp thoại in: khổ **A4**, hướng **dọc**, tỉ lệ **100% / Thực tế**, tắt **Đầu trang và chân trang**.
- Máy in đen trắng dùng tốt. Đừng cắt hay tô lên bốn ô vuông đen và dãy ô nhỏ ở cuối trang.

## Cấu trúc thư mục

```
index.html                 trang công khai (đăng nhập, thiết lập)
public/access.json         danh sách tài khoản đã mã hoá
src/shell/                 đăng nhập, thiết lập lần đầu, giải mã app.bin
src/shared/                mã hoá, giao diện chung, phông chữ, biểu tượng
src/app/                   ứng dụng (được mã hoá khi build)
  templates/characters.js  nhân vật: nét vẽ, xương, chuyển động
  print/                   trang A4 và in ấn
  scan/                    nhận góc, nắn ảnh, cân màu, tách hình tự vẽ
  three/                   dựng nhân vật 3D, sân khấu, âm thanh
  pages/                   các trang
scripts/build.mjs          build và mã hoá
scripts/check-secrets.mjs  chặn lộ khoá
.github/workflows/         GitHub Pages
vercel.json                cấu hình Vercel và header bảo mật
```

## Thêm nhân vật mới

Mở `src/app/templates/characters.js`, sao chép một nhân vật có sẵn, đặt `id` mới (từ 8 đến 29, không trùng), vẽ các phần (`parts`) bằng các hàm `blob`, `ellipse`, `tube`... trong khung 1000 x 1250, khai báo xương (`bones`) và hàm chuyển động `idle`. Thêm vào mảng `CHARACTERS`. Dãy mã cuối trang được tạo tự động từ `id`.

## Xử lý sự cố

| Hiện tượng | Cách xử lý |
|---|---|
| Web hiện "đang chờ khoá bảo mật" | Chưa thêm `MINILIVE_SECRET`. Thêm rồi build lại. |
| Build báo "MINILIVE_SECRET không khớp" | Khoá trong cài đặt khác với access.json. Đăng nhập quản trị, xem khoá hiện tại, dán lại. |
| Vercel báo `Cannot find module .../scripts/build.mjs` | Repo thiếu thư mục (đã dùng nút chọn file thay vì kéo thả). Tải lại bằng cách kéo thả cả thư mục, hoặc dùng lệnh git ở Bước 1. |
| Nhân vật không nói tiếng Việt mà "líu lo" | Máy chưa cài giọng đọc tiếng Việt. Cài theo hướng dẫn ở mục "Có gì mới ở bản 2", rồi tải lại trang. |
| GitHub Actions báo lỗi ở bước deploy | Chưa bật Settings, Pages, Source: GitHub Actions. |
| Camera không mở | Web phải chạy bằng https. Kiểm tra quyền camera ở biểu tượng ổ khoá cạnh địa chỉ web. |
| Không nhận ra tranh | Đủ sáng, thấy đủ bốn ô vuông đen, giữ yên máy. Hoặc dùng "Chỉnh bốn góc". |

## Giấy phép

Mã nguồn: MIT (xem `LICENSE`). Tranh và nhân vật trong MiniLive là thiết kế gốc. Thành phần bên thứ ba: xem `THIRD_PARTY_NOTICES.md`.

