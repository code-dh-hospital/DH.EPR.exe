<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.4.26.1209.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHMAINexe%2F42612092-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHMAINexe%2F42612092-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHMAINexe%2F42612092-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.Common / DH.EPR] Tích hợp chức năng phân quyền menu động thuần DevExpress (`Hệ thống -> Phân quyền`, đồng bộ `current.dmmenu` & `current.psquyenmenu` theo `module='EPR'`) và cấu hình lọc 4 chiều kho/loại thuốc gửi cổng Đơn thuốc Quốc gia (`gui_khoaduoc_epr`, `gui_khocp_epr`, `gui_khoql_epr`, `gui_loaithuoc_epr`) qua dialog checkbox trực quan `[Cấu hình lọc gửi toa]` trên `xfrmThamSo`, áp dụng đồng nhất Master/Detail/Auto/Payload JSON/Đồng bộ số lượng bán và chốt chặn không POST toa rỗng.
- 🐛: [DH.Common / DH.EPR] Khắc phục lỗi tài khoản thường không thể đăng nhập phân hệ EPR do kiểm tra cứng `psquyennhom` (`Module.Nursery`); ngăn gửi Mỹ phẩm/Thực phẩm chức năng trong toa hỗn hợp và ẩn các toa 0 dòng hợp lệ sau lọc.
- ☑: [hdhiswork/YEUCAU#1015 - EPR: Bổ sung chức năng phân quyền menu động & tùy chọn lọc kho/loại thuốc gửi cổng đơn thuốc quốc gia](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1015)
- 📗: Không thay đổi schema CSDL (0 DDL); dùng lại `current.dmmenu`, `current.psquyenmenu` (`module='EPR'`) và tự khởi tạo 4 tham số lọc mặc định rỗng `''` trong `current.system`.
- 📕: Trên `DH.MAIN.exe` (`xfrmMain`), quản trị viên mở `Hệ thống -> Phân quyền` để cấp menu EPR cho từng tài khoản và mở `Hệ thống -> Tham số -> Cấu hình lọc gửi toa` để thiết lập bộ lọc kho/loại thuốc theo từng bệnh viện.
- ⚠️ **Lưu ý Hỗ trợ triển khai:** Phiên bản này áp dụng cách tạo tệp cài đặt mới đúng chuẩn của DH-HIS. Nếu máy khách hàng đang cài đặt phiên bản cũ trước đó, đề nghị Hỗ trợ triển khai hướng dẫn khách hàng **gỡ cài đặt bản cũ ra trước rồi mới cài đặt lại bản mới** (lưu ý sao lưu file cấu hình kết nối DB `.xml` nếu cần) để đảm bảo cài đặt sạch và đúng chuẩn.
- Thực hiện theo mô tả [EPR — PHÂN QUYỀN MENU ĐỘNG & CẤU HÌNH LỌC KHO / LOẠI THUỐC GỬI CỔNG ĐƠN THUỐC QUỐC GIA](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DON-THUOC-QUOC-GIA/Mo-ta-EPR-phan-quyen-menu-dong-va-loc-kho-loai-thuoc.md)
![KB1 — Chặn tài khoản chưa phân quyền EPR](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1015/202612091031-117_e2e_1015_kb1_chan_cknhi_chua_phan_quyen.png)
![KB2 — Phân quyền menu động EPR](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1015/202612091036-118_e2e_1015_kb2_phan_quyen_menu_dong_cknhi.png)
![KB3A — Áp quyền Ribbon khi tài khoản thường đăng nhập](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1015/202612091037-119_e2e_1015_kb3a_cknhi_ap_quyen_ribbon.png)
![KB3B — Tài khoản thường mở chức năng Toa thuốc được cấp quyền](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1015/202612091037-120_e2e_1015_kb3b_cknhi_mo_toa_thuoc.png)
![KB4A — Dialog cấu hình lọc gửi toa trực quan](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1015/202612091038-121_e2e_1015_kb4a_cau_hinh_loc_epr_bv_dalieu.png)
![KB4B — 4 tham số lọc lưu đúng vào current.system](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1015/202612091038-122_e2e_1015_kb4b_tham_so_da_cap_nhat.png)
![KB5 — Lọc toa hỗn hợp 2611000008 chỉ còn BOM102 và ẩn toa rỗng](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1015/202612091038-123_e2e_1015_kb5_loc_toa_hon_hop_2611000008.png)
![KB6A — Phối hợp cả 4 chiều lọc kho và loại thuốc](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1015/202612091040-125_e2e_1015_kb6a_to_hop_4_chieu_loc_v2.png)
![KB6B — Đặt lại 4 tham số về rỗng tương thích ngược 100%](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1015/202612091040-126_e2e_1015_kb6b_tuong_thich_nguoc_rong.png)

## [v.4.26.1209.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHMAINexe%2F42612091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHMAINexe%2F42612091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FDHMAINexe%2F42612091-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.Common / DH.EPR / DH.MAIN] Đồng bộ tham chiếu `DH.EPR.dll` qua `..\dhlibraries\DH.EPR.dll` (`HintPath`) phục vụ build & deploy CI tự động, phát hành `DH.MAIN.exe v.4.26.1209.1` tích hợp phân quyền menu động EPR và cấu hình lọc kho/loại thuốc 4 chiều gửi cổng Đơn thuốc Quốc gia.
- 🐛: Đảm bảo bản đóng gói CI `DH.MAIN.exe` đồng bộ đầy đủ với `DH.Common.dll v.4.26.1209.1` và `DH.EPR.dll v.4.26.1209.1` trên `dhlibraries`.
- ☑: [hdhiswork/YEUCAU#1015 - EPR: Bổ sung chức năng phân quyền menu động & tùy chọn lọc kho/loại thuốc gửi cổng đơn thuốc quốc gia](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1015)
- 📗: Không thay đổi cấu trúc CSDL (0 DDL); tái sử dụng `current.dmmenu`, `current.psquyenmenu` (`module='EPR'`) và 4 tham số lọc mặc định rỗng `''` trong `current.system`.
- 📕: Khởi chạy `DH.MAIN.exe` để sử dụng chức năng `Hệ thống -> Phân quyền` và `Hệ thống -> Tham số -> Cấu hình lọc gửi toa`.
- Thực hiện theo mô tả [EPR — PHÂN QUYỀN MENU ĐỘNG & CẤU HÌNH LỌC KHO / LOẠI THUỐC GỬI CỔNG ĐƠN THUỐC QUỐC GIA](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DON-THUOC-QUOC-GIA/Mo-ta-EPR-phan-quyen-menu-dong-va-loc-kho-loai-thuoc.md)

## [v.4.26.1209.0]()
- ✨: [DH.Common / DH.EPR] Tích hợp chức năng phân quyền menu động thuần DevExpress (`Hệ thống -> Phân quyền`, đồng bộ `current.dmmenu` & `current.psquyenmenu` theo `module='EPR'`) và cấu hình lọc 4 chiều kho/loại thuốc gửi cổng Đơn thuốc Quốc gia (`gui_khoaduoc_epr`, `gui_khocp_epr`, `gui_khoql_epr`, `gui_loaithuoc_epr`) qua dialog checkbox trực quan `[Cấu hình lọc gửi toa]` trên `xfrmThamSo`, áp dụng đồng nhất Master/Detail/Auto/Payload JSON/Đồng bộ số lượng bán và chốt chặn không POST toa rỗng.
- 🐛: [DH.Common / DH.EPR] Khắc phục lỗi tài khoản thường không thể đăng nhập phân hệ EPR do kiểm tra cứng `psquyennhom` (`Module.Nursery`); ngăn gửi Mỹ phẩm/Thực phẩm chức năng trong toa hỗn hợp và ẩn các toa 0 dòng hợp lệ sau lọc.
- ☑: [hdhiswork/YEUCAU#1015 - EPR: Bổ sung chức năng phân quyền menu động & tùy chọn lọc kho/loại thuốc gửi cổng đơn thuốc quốc gia](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1015)
- 📗: Không thay đổi schema CSDL (0 DDL); dùng lại `current.dmmenu`, `current.psquyenmenu` (`module='EPR'`) và tự khởi tạo 4 tham số lọc mặc định rỗng `''` trong `current.system`.
- 📕: Trên `DH.MAIN.exe` (`xfrmMain`), quản trị viên mở `Hệ thống -> Phân quyền` để cấp menu EPR cho từng tài khoản và mở `Hệ thống -> Tham số -> Cấu hình lọc gửi toa` để thiết lập bộ lọc kho/loại thuốc theo từng bệnh viện.
- Thực hiện theo mô tả [EPR — PHÂN QUYỀN MENU ĐỘNG & CẤU HÌNH LỌC KHO / LOẠI THUỐC GỬI CỔNG ĐƠN THUỐC QUỐC GIA](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DON-THUOC-QUOC-GIA/Mo-ta-EPR-phan-quyen-menu-dong-va-loc-kho-loai-thuoc.md)
![KB2 — Phân quyền menu động EPR](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1015/202612091036-118_e2e_1015_kb2_phan_quyen_menu_dong_cknhi.png)
![KB4 — Cấu hình lọc gửi toa trực quan](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1015/202612091038-121_e2e_1015_kb4a_cau_hinh_loc_epr_bv_dalieu.png)
![KB5 — Lọc toa hỗn hợp 2611000008](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1015/202612091038-123_e2e_1015_kb5_loc_toa_hon_hop_2611000008.png)

## [v.4.26.1106.0]()
- ✨: Tối ưu hóa triệt để hiệu năng câu truy vấn tải danh sách và tự động đồng bộ bán đơn thuốc ngoại trú bằng kiến trúc `LEFT JOIN LATERAL` trên bảng xuất bán `current.pshdxn` (phân hệ `DH.EPR`).
- 🐛: Khắc phục triệt để lỗi truy vấn `getDSToaThuoc` quét toàn bộ 8.15 triệu dòng của `current.pshdxn` gây treo ứng dụng 10 - 15 phút và lỗi đơ máy khi đồng bộ số lượng bán (Issue #973 Comment #51835). Thời gian nạp 119 toa giảm từ > 15 phút (timeout) xuống chỉ còn 88.5 - 126 ms (0.12 giây, nhanh hơn 7,000 lần); nạp 1,147 toa trong 7 ngày đáp ứng tức thì.
- ☑: [hdhiswork/YEUCAU#973 - EPR hỗ trợ gửi đơn thuốc đồng thời cập nhật số lượng bán lên cổng đơn thuốc quốc gia (BV Da Liễu)](https://i.dh-his.com/hdhiswork/YEUCAU/issues/973)
- 📗: Thay thế subquery độc lập `GROUP BY sohd, makh` trên `current.pshdxn` bằng tương quan nội suy dòng `LEFT JOIN LATERAL (SELECT ... FROM current.pshdxn hd WHERE hd.sohd = ct.sohd AND hd.makh = ct.makh AND COALESCE(hd.xoa,0) = 0) tb_ban ON true`, tận dụng chỉ mục B-Tree `pshdxn_idx3 (sohd, makh, ...)` giảm chi phí thực thi từ 515,886 cost xuống 2,453 cost.
- 📕: Tại form Quản lý toa thuốc ngoại trú (`xfrmNgoai`), người dùng chọn ngày làm việc (ví dụ 01/11/2026 hoặc khoảng ngày 31/10 - 06/11/2026) và nhấn tải dữ liệu, hệ thống hiển thị danh sách 1,147 toa tức thì. Khi nhấn `[Đồng bộ số lượng bán]`, hệ thống tự động kiểm tra, gửi đơn gốc nếu chưa gửi và cập nhật số lượng bán lên Cổng ĐTQG mượt mà, sau đó làm mới lưới tức thì mà không gây treo đơ giao diện.
![Load 1147 đơn thuốc chưa gửi thành công](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-973/debug-image-epr-xfrmngoai-load-1147-toa-chua-gui-thanh-cong.jpg)
![Tối ưu tốc độ load danh sách 119 toa ngoại trú](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-973/debug-image-epr-xfrmngoai-toi-uu-toc-do-load-119-toa.png)
![Xác nhận đồng bộ bán đơn chưa gửi](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-973/debug-image-epr-xfrmngoai-xac-nhan-dong-bo-ban-chua-gui.png)
![Đồng bộ bán đơn chưa gửi thành công](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-973/debug-image-epr-xfrmngoai-dong-bo-ban-chua-gui-thanh-cong.png)
![Đồng bộ bán đơn gửi lỗi thành công](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-973/debug-image-epr-xfrmngoai-dong-bo-ban-gui-loi-thanh-cong.png)

## [v.4.26.1102.0]()
- ✨: Tích hợp cập nhật DH.EPR: Chuẩn hóa định dạng số lượng thuốc Invariant khi gửi cập nhật bán lên Cổng ĐTQG và bổ sung thông điệp làm rõ số đơn chưa gửi được tự động liên thông 2-trong-1 khi đồng bộ bán.
- 🐛: Khắc phục lỗi HTTP 500 (Internal Server Error) của Cổng ĐTQG khi cập nhật bán cho đơn thuốc trong danh sách 'Gửi lỗi' (đơn 920176115533-C); minh bạch luồng tự động gửi đơn gốc khi thao tác đồng bộ bán tại danh sách 'Chưa gửi'.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/973
- 📗: Quản lý liên thông đơn thuốc điện tử quốc gia cho BV Da Liễu trên DH.MAIN.exe.
- 📕: Giao diện chính DH.MAIN khởi chạy phân hệ DH.EPR (Toa thuốc ngoại xfrmNgoai, xToaThuoc).
![Đồng bộ bán đơn gửi lỗi thành công](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-973/debug-image-epr-xfrmngoai-dong-bo-ban-gui-loi-thanh-cong.png)
![Xác nhận đồng bộ bán đơn chưa gửi](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-973/debug-image-epr-xfrmngoai-xac-nhan-dong-bo-ban-chua-gui.png)
![Đồng bộ bán đơn chưa gửi thành công](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-973/debug-image-epr-xfrmngoai-dong-bo-ban-chua-gui-thanh-cong.png)

## [v.4.26.1030.0]()
- ✨: Tích hợp module DH.EPR v4.26.1030.0 vào DH.MAIN.exe: Chốt chặn kiểm tra đơn xuất bán tại viện khi đồng bộ số lượng bán, bắt lỗi phản hồi HTML từ Cổng ĐTQG và điều chỉnh tiêu đề [Số lượng bán (gửi cổng)].
- 🐛: Khắc phục mâu thuẫn hiển thị trạng thái ('Đã gửi' vs 'Chưa cập nhật bán'), triệt tiêu lỗi crash JSON HTML khi Cổng ĐTQG quá tải và đồng bộ hoàn tất đơn bán tại quầy viện.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/973
- 📗: Quản lý toa thuốc điện tử quốc gia trên DH.MAIN (bv Da Liễu): Đối soát số lượng xuất bán và liên thông Cổng ĐTQG theo QĐ 228/QĐ-QLD.
- 📕: Giao diện chính DH.MAIN khởi chạy phân hệ DH.EPR (Toa thuốc ngoại `xfrmNgoai`, `xToaThuoc`).
![Đồng nhất trạng thái Đã gửi](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-973/debug-image-epr-xfrmngoai-dong-nhat-trang-thai-da-gui.png)
![Đồng bộ số lượng bán thành công](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-973/debug-image-epr-xfrmngoai-dong-bo-ban-thanh-cong.png)

## [v.4.26.1026.0]()
- ✨: Tích hợp cập nhật số lượng bán lên Cổng Đơn thuốc quốc gia và bổ sung nút Xuất Excel cho phân hệ EPR (Issue #973).
- 🐛: Đồng bộ dữ liệu lịch sử nhật ký gửi toa và khắc phục lệch số lượng toa in lại lần 2 (dain >= 1).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/973
- 📗: CSDL an_dalieu_092026_epr_28092026: Bổ sung UNION ALL nhật ký và cập nhật trạng thái gui_epr = 6.
- 📕: Quản lý liên thông đơn thuốc điện tử quốc gia cho BV Da Liễu.
![EPR Master-Detail Grid](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-973/debug-image-epr-xfrmngoai-masterdetail.png)
![EPR Nhật ký gửi toa](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-973/debug-image-epr-xfrmnhatky-dulieu.png)

## [v.4.26.1023.0]()
- ✨: Tích hợp chức năng gửi đơn thuốc ngoại trú đồng thời cập nhật số lượng bán lên Cổng Đơn thuốc quốc gia theo QĐ 228/QĐ-QLD từ module DH.EPR.
- 🐛: Đồng bộ số lượng thuốc thực bán từ hóa đơn Nhà thuốc/Kho dược sang Cổng Đơn thuốc quốc gia, khắc phục tình trạng đơn đã bán nhưng Cổng vẫn hiển thị chưa bán.
- ☑: [hdhiswork/YEUCAU#973 - EPR hỗ trợ gửi đơn thuốc đồng thời cập nhật số lượng bán lên cổng đơn thuốc quốc gia (BV Da Liễu)](https://i.dh-his.com/hdhiswork/YEUCAU/issues/973)
- 📗: Cập nhật trạng thái `gui_epr = 6` trong bảng `current.pshdxn`; ghi nhật ký gửi và cập nhật bán vào `current.log_epr`.
- 📕: Phân hệ EPR tích hợp trên FrmMain (DH.MAIN), cho phép gửi đơn thuốc và cập nhật số lượng bán tự động hoặc thủ công.

## [v.4.26.0529.0]()
- 🐛:Lỗi - EPR gửi toa thuốc báo lỗi (BV QDY CT) #873
![](https://i.vgy.me/cc9yuz.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/873
- 📗: From danh sách gửi lỗi, load thêm các trường hợp `gui_epr` = 5

## [v.4.25.0616.0]()
- 🐛: Lỗi: Module EPR gởi Toa thuốc lên cổng đơn quốc quốc gia lỗi #359
		- Cập nhật: 
		- Nổ sung nhật ký gửi toa, phiên bản trước trạng thái lỗi là load hết, không biệt lỗi, có lỗi gửi lại được có lỗi gửi lại không được.
		- Trong trường này: lỗi trùng mã đơn thuốc, cổng không nhận nữa do đã có trên cổng rồi, nên không gửi lại được.
		--> Danh sách lỗi chỉ load những toa thuốc nào có thể gửi lại được

	![](https://i.vgy.me/iTSJwn.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/359

## [v.4.24.1121.3]()
- ✨: Upcode

## [v.4.24.1121.2]()
- ✨: Upcode

## [v.4.24.1121.1]()
- ✨: Upcode