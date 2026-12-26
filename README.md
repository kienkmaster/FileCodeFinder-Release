# FileCodeFinder

Ứng dụng Windows giúp gom mã file từ nhiều ổ đĩa, tìm file, phát hiện file trùng và xóa các bản dư.

"Mã file" là cụm chữ và số trong tên file, ví dụ `ABC-123`. Phần chữ `ABC` là mã, phần `123` là số.

**Tải bản mới nhất:** [github.com/kienkmaster/FileCodeFinder-Release/releases/latest](https://github.com/kienkmaster/FileCodeFinder-Release/releases/latest)

> **English:** FileCodeFinder is a portable Windows app (Vietnamese interface) that collects file codes across drives, finds files through [Everything](https://www.voidtools.com/), detects duplicates and removes the extra copies. Free for noncommercial use; see [LICENSE](LICENSE).

## Mục lục

- [Tính năng](#tính-năng)
- [Yêu cầu hệ thống](#yêu-cầu-hệ-thống)
- [Tải về và chạy](#tải-về-và-chạy)
- [Kiểm tra file tải về](#kiểm-tra-file-tải-về)
- [Cách dùng](#cách-dùng)
- [Everything đi kèm hoạt động thế nào](#everything-đi-kèm-hoạt-động-thế-nào)
- [An toàn khi xóa](#an-toàn-khi-xóa)
- [Dữ liệu được lưu ở đâu](#dữ-liệu-được-lưu-ở-đâu)
- [Thành phần bên thứ ba](#thành-phần-bên-thứ-ba)
- [Giấy phép](#giấy-phép)

## Tính năng

- **Gom mã từ nhiều nguồn:** kéo-thả thư mục, hoặc chọn ổ trong máy, ổ mạng và thư mục UNC. Mã trùng được gộp lại một lần. Mỗi ổ đang quét hiện phần trăm và vòng tròn tiến trình.
- **Tìm theo mã:** chọn một hoặc nhiều mã để tìm mọi file mang mã đó.
- **Tìm gần đúng theo câu chữ:** gõ đại khái, sai chính tả, đảo thứ tự, có dấu hoặc không dấu đều được.
- **Lọc loại file:** phim, ảnh và các loại khác.
- **Tìm file trùng:** các bản trùng nằm cạnh nhau, độ trùng hiện bằng thanh màu. Lọc bảng theo độ trùng từ 10% tới 100%, thu hẹp phạm vi bằng các tag.
- **Tìm trùng tự do:** chọn ổ rồi bấm tìm trùng ngay để so mọi phim và ảnh trong các ổ đó, không cần chọn mã hay gõ chữ.
- **Xóa bản dư:** đánh dấu nhanh các file trùng theo mức độ trùng bạn chọn và giữ lại file có tên gốc, thay vì bản có hậu tố như `(1)`, `_1` hoặc `- Copy`. Luôn có bước xác nhận, và nội dung được đối chiếu kỹ trước khi xóa.
- **Nhanh trên ổ cứng và NAS:** chỉ đọc phần cần thiết của mỗi file, nhớ kết quả để lần sau gần như không phải đọc lại.
- Giao diện sáng và tối theo cài đặt của Windows.

## Yêu cầu hệ thống

| Hạng mục | Yêu cầu |
| --- | --- |
| Hệ điều hành | Windows 11 64 bit. Chưa kiểm tra trên Windows 10 |
| .NET | Không cần cài, đã đóng gói sẵn |
| Everything | Không cần cài, đã có bản portable đi kèm |
| Quyền quản trị | Không cần |

## Tải về và chạy

1. Tải `FileCodeFinder_v<phiên bản>.zip` ở [trang phát hành](https://github.com/kienkmaster/FileCodeFinder-Release/releases/latest).
2. Giải nén **toàn bộ** vào một thư mục cho phép ghi, ví dụ `D:\Tools\FileCodeFinder`. Không đặt trong `C:\Program Files`.
3. Chạy `FileCodeFinder.exe`.

```text
FileCodeFinder/
├── FileCodeFinder.exe
├── LICENSE
├── THIRD-PARTY-NOTICES.txt
└── Everything/
    ├── Everything.exe
    ├── Everything.lng
    └── License.txt
```

Lần đầu chạy, Windows SmartScreen có thể cảnh báo vì file chưa có chữ ký số. Nếu đã đối chiếu mã SHA-256 ở bước dưới, bấm **More info** rồi **Run anyway**.

Nâng cấp: đóng ứng dụng rồi giải nén bản mới đè lên thư mục cũ.

## Kiểm tra file tải về

Mỗi bản phát hành có file `.sha256` đi kèm. Mở PowerShell tại thư mục chứa file ZIP và chạy:

```powershell
Get-FileHash -Algorithm SHA256 .\FileCodeFinder_v*.zip
```

So kết quả với nội dung file `.sha256`, không phân biệt chữ hoa và chữ thường. Nếu hai chuỗi khác nhau, đừng chạy file đó mà hãy tải lại.

## Cách dùng

Cách nhanh nhất để dọn file trùng: chọn ổ, bấm **Tìm file trùng**, bấm **Đánh dấu trùng**, xem lại rồi xóa. Số trong ảnh ứng với số trong danh sách bên dưới ảnh. Ảnh dùng file mẫu trên ổ `P:`.

- [Bước 1: Chọn ổ và tìm file trùng](#bước-1-chọn-ổ-và-tìm-file-trùng)
- [Bước 2: Đọc kết quả](#bước-2-đọc-kết-quả)
- [Bước 3: Đánh dấu bản dư](#bước-3-đánh-dấu-bản-dư)
- [Bước 4: Xác nhận xóa](#bước-4-xác-nhận-xóa)
- [Chỉ tìm trùng theo từ khóa hoặc mã](#chỉ-tìm-trùng-theo-từ-khóa-hoặc-mã)
- [Xem cả file gần giống](#xem-cả-file-gần-giống)

### Bước 1: Chọn ổ và tìm file trùng

![Cửa sổ ứng dụng với bốn vị trí: nút Toàn hệ thống, ổ đã nạp, tag tự do và nút Tìm file trùng](docs/images/1-chon-o.png)

1. Bấm **Toàn hệ thống**, tick các ổ cần tìm rồi bấm **Nạp**. Cũng có thể kéo cả ổ thả vào khung phía trên.
2. Ổ đã nạp hiện ở đây. Ứng dụng chỉ tìm trong các ổ này.
3. Tag `tự do` cho biết sẽ so mọi file trong ổ đã chọn, không cần chọn mã hay gõ chữ.
4. Bấm **Tìm file trùng**. Không cần chờ quét xong ổ.

Chân cửa sổ hiện bước đang làm và phần trăm. Có thể dừng bất cứ lúc nào, lần tìm sau sẽ chạy tiếp từ chỗ dở. Mặc định ứng dụng chỉ tìm phim; muốn tìm cả ảnh, bấm nút lọc **Phim** ở góc trên khung **Nguồn** để bật thêm.

### Bước 2: Đọc kết quả

![Bảng kết quả với bốn vị trí: dòng tóm tắt, ô Độ trùng cạnh nút Tìm file trùng, một nhóm trùng và thanh độ trùng](docs/images/2-doc-ket-qua.png)

1. Tóm tắt số nhóm, số file trùng và số file đang bị ẩn.
2. Ô **Độ trùng** này lọc bảng. Mặc định là 100%, tức chỉ hiện file có nội dung giống hệt.
3. Các bản trùng của cùng một file nằm liền nhau thành một nhóm. File có tên gốc đứng đầu nhóm.
4. Độ trùng của từng file. Rê chuột vào thanh màu để xem lý do và file được đối chiếu.

### Bước 3: Đánh dấu bản dư

![Bảng kết quả sau khi đánh dấu với năm vị trí: nút Đánh dấu trùng, ô Độ trùng bên phải nút, dòng được giữ, dòng sẽ xóa và nút Xóa vĩnh viễn](docs/images/3-danh-dau.png)

1. Bấm **Đánh dấu trùng** để chọn nhanh các bản dư. Bước này chưa xóa gì.
2. Ô **Độ trùng** này là mức thấp nhất để một file bị chọn. Nên giữ ở 100%.
3. Dòng in đậm, không tick là file được giữ lại.
4. Dòng nền hồng, có tick là file sẽ bị xóa. Bấm vào ô tick để đổi ý.
5. Xem lại xong thì bấm **Xóa vĩnh viễn**. Nút hiện sẵn số file và dung lượng sẽ giải phóng.

**Chọn bản dư 100%** chỉ chọn file có nội dung giống hệt, không phụ thuộc ô **Độ trùng**. **Bỏ chọn** xóa mọi dấu tick.

#### File nào được giữ lại

| Tên trong nhóm | File được giữ | Lý do |
| --- | --- | --- |
| `a (1).avi`, `a.avi` | `a.avi` | `(1)`, `- Copy`, `Copy of` luôn là dấu hiệu bản sao |
| `b_1.avi`, `b.avi` | `b.avi` | `_1`, `-1`, `[1]`, `b1` là bản sao khi nhóm có file `b` |
| `c_10.avi`, `c_2.avi` | `c_2.avi` | Không còn file `c`, số nhỏ hơn được tạo trước |

Tên không cho biết bản nào là gốc thì ứng dụng giữ file có độ trùng cao hơn, rồi tới thứ tự đường dẫn. Muốn giữ file khác, bấm chuột phải vào file đó và chọn **Giữ file này, chọn các bản còn lại trong nhóm**.

### Bước 4: Xác nhận xóa

<img src="docs/images/4-xac-nhan-xoa.png" width="620" alt="Hộp xác nhận với ba vị trí: danh sách file sẽ xóa, nút Xóa vĩnh viễn và nút Hủy">

1. Kiểm tra lại danh sách file sẽ bị xóa.
2. Bấm **Xóa vĩnh viễn** để xóa. File không vào Thùng rác.
3. Bấm **Hủy** nếu chưa chắc chắn. Không file nào bị xóa.

### Chỉ tìm trùng theo từ khóa hoặc mã

![Tìm trùng theo từ khóa với ba vị trí: ô tìm theo câu chữ, các tag từ khóa và nút Tìm file trùng](docs/images/6-tim-theo-tu-khoa.png)

1. Gõ từ khóa vào ô tìm, có dấu hoặc không dấu, sai chính tả vẫn tìm được. Ví dụ `da lat` tìm ra `Du lịch Đà Lạt`.
2. Mỗi từ thành một tag. Bấm vào tag để bỏ từ đó, bấm lần nữa để thêm lại.
3. Bấm **Tìm file trùng** để chỉ so các file khớp.

Tìm theo mã: tick mã ở khung **Mã file** bên trái, bấm **Tìm file**, rồi bấm **Tìm file trùng**.

### Xem cả file gần giống

![Bảng kết quả ở mức 80% với hai vị trí: ô Độ trùng và nhóm file gần giống](docs/images/5-do-trung-thap.png)

1. Chọn mức thấp hơn ở ô **Độ trùng** cạnh nút **Tìm file trùng**. Bảng lọc lại ngay, không phải tìm lại.
2. File gần giống hiện thêm với thanh màu vàng hoặc cam, ví dụ cùng một phim ở hai độ phân giải.

- File dưới 100% **chưa được xác nhận là giống nhau**. Mở xem trước khi xóa.
- File đang bị ẩn không bao giờ bị chọn xóa.
- Cả hai ô **Độ trùng** có mức từ 10% tới 100% và luôn trở về 100% khi mở lại ứng dụng. Dưới 50% có thể gồm cả các phần khác nhau của một bộ như `CD1` và `CD2`.

### Cần biết thêm

- Tìm tự do không so nhóm **File khác**, vì nhiều file của chương trình giống hệt nhau nhưng không được xóa.
- Ảnh chỉ được coi là trùng khi nội dung giống hệt.
- Phím tắt trong bảng kết quả: `Space` chọn xóa, `Enter` mở file, `Ctrl+C` sao chép đường dẫn.

## Everything đi kèm hoạt động thế nào

- Máy đã cài Everything thì ứng dụng dùng bản đó. Bản đi kèm chỉ chạy khi máy chưa có, và tự tắt khi đóng ứng dụng.
- Lần đầu cần chờ lập chỉ mục mọi ổ trong máy, có thể mất vài phút. Các lần sau nhanh hơn nhiều.
- Ổ mạng, ổ USB và thư mục UNC được tự thêm vào chỉ mục khi bạn chọn chúng.
- Nếu dùng Everything đã cài, ổ mạng phải được thêm trước tại *Everything > Tools > Options > Indexes > Folders*.

## An toàn khi xóa

> **File đã xóa không vào Thùng rác và không khôi phục được từ đó.** Hãy sao lưu dữ liệu quan trọng và xem lại danh sách trước khi xác nhận.

- Nút xóa bị khóa khi một nhóm sẽ không còn bản nào, cho tới khi bạn xác nhận riêng.
- Không xóa file chỉ đọc, hoặc file đã thay đổi sau khi so trùng.
- Không đưa file trong thư mục cài Windows vào kết quả tìm.
- Độ trùng dưới 100% nghĩa là nội dung chưa được xác nhận giống nhau. Luôn mở xem các file này trước khi xóa.
- Lượt tìm chỉ đối chiếu nhanh đoạn đầu và đoạn cuối của file. Trước khi xóa, mỗi file 100% được đối chiếu kỹ 16 đoạn với file được giữ; khác hoặc không đọc được thì không bị xóa.
- Bật **So toàn bộ nội dung** khi cần chính xác tuyệt đối, ví dụ khi có file tải dở.

## Dữ liệu được lưu ở đâu

- Ứng dụng không kết nối Internet và không thu thập dữ liệu. Khi chọn ổ mạng, ứng dụng chỉ truy cập máy chủ file trong mạng của bạn.
- Nếu ứng dụng bị lỗi và đóng đột ngột, Windows có thể gửi báo cáo lỗi cho Microsoft theo cài đặt quyền riêng tư của máy.
- Kết quả đối chiếu được nhớ trong file `FileCodeFinder.cache` cạnh ứng dụng, gồm đường dẫn, dung lượng, ngày sửa và dấu vân tay của các file đã so. File này không được gửi đi đâu và có thể xóa bất cứ lúc nào.
- Bản Everything đi kèm lưu cấu hình và chỉ mục trong thư mục `Everything` cạnh ứng dụng.
- Khi chạy, .NET giải nén các file cần thiết vào `%TEMP%\.net\FileCodeFinder`.

Để gỡ bỏ, đóng ứng dụng rồi xóa thư mục đã giải nén và thư mục tạm ở trên.

## Thành phần bên thứ ba

| Thành phần | Chủ sở hữu | Giấy phép |
| --- | --- | --- |
| [Everything](https://www.voidtools.com/) 1.4.1.1032 | David Carpenter / voidtools | Kiểu MIT, kèm thông báo của PCRE |
| .NET 11 runtime và WPF | .NET Foundation and Contributors, Microsoft | MIT; một số file theo .NET Library License và Windows SDK License |

Các thành phần này được phân phối nguyên bản, không sửa đổi. Nguyên văn giấy phép nằm trong [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) và trong gói tải về.

FileCodeFinder là dự án độc lập, không liên kết với và không được chứng thực bởi voidtools hay Microsoft. Các tên và nhãn hiệu thuộc về chủ sở hữu tương ứng.

## Giấy phép

© 2026 Kmaster Kien Nguyen. Bảo lưu mọi quyền.

| Được phép | Không được phép khi chưa có văn bản đồng ý |
| --- | --- |
| Dùng miễn phí ngoài mục đích thương mại | Bán, cho thuê hoặc dùng cho mục đích thương mại |
| Chia sẻ miễn phí nguyên vẹn gói phát hành | Sửa đổi, dịch ngược hoặc tạo sản phẩm phái sinh |

Các giới hạn này không áp dụng cho Everything và .NET, vốn theo giấy phép riêng. Khi dùng hoặc chia sẻ ứng dụng, bạn cũng đồng ý với các điều khoản đó. Phần mềm được cung cấp "nguyên trạng", không kèm bảo đảm. Nội dung đầy đủ nằm trong [LICENSE](LICENSE).

Repository này chỉ chứa bản phát hành, không chứa mã nguồn. Góp ý và báo lỗi tại [Issues](https://github.com/kienkmaster/FileCodeFinder-Release/issues).
