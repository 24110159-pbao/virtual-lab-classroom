
# ☁️ HỆ THỐNG PHÒNG LAB ẢO TRÊN AWS
### Tự động tạo và quản lý phòng thực hành bằng CloudFormation

## 1. Thông tin đề tài

- **Môn học:** Cloud Computing – Đợt 2, HK1 2026–2027
- **Nhóm:** Networking & Compute
- **Giảng viên hướng dẫn:** Huỳnh Xuân Phụng
- **Thời gian thực hiện:** 4 tuần
- **Trạng thái:** Đang thực hiện

## 2. Giới thiệu đề tài

Đề tài xây dựng hệ thống tự động tạo phòng thực hành ảo cho sinh viên bằng các dịch vụ AWS.

Hệ thống sử dụng CloudFormation để tạo nhiều máy chủ EC2 cùng lúc. Các công cụ thực hành được tự động cài đặt thông qua User Data.

Thông tin đăng nhập được lưu trong Secrets Manager. Khi phòng thực hành hết hạn, Lambda kết hợp EventBridge sẽ tự động xóa tài nguyên để tiết kiệm chi phí.

## 3. Mục tiêu

- Tự động tạo nhiều máy EC2 cho sinh viên.
- Tự động cài đặt công cụ thực hành.
- Bảo mật thông tin đăng nhập.
- Tự động xóa tài nguyên khi hết hạn.
- Theo dõi hoạt động và chi phí AWS.
- Hạn chế việc tạo tài nguyên thủ công.

## 4. Các dịch vụ AWS sử dụng

| Dịch vụ | Chức năng |
|---|---|
| CloudFormation | Tự động tạo tài nguyên |
| EC2 | Cung cấp máy chủ thực hành |
| Secrets Manager | Lưu mật khẩu và thông tin bí mật |
| Lambda | Kiểm tra và xóa tài nguyên hết hạn |
| EventBridge | Kích hoạt Lambda theo lịch |
| CloudWatch | Theo dõi và xem nhật ký hoạt động |

## 5. Sơ đồ kiến trúc

<img width="1142" height="642" alt="image" src="https://github.com/user-attachments/assets/beff8d33-9a96-4951-80a7-eaa7c8c357b5" />


## 6. Quy trình hoạt động

1. Giảng viên chọn số lượng máy cần tạo.
2. CloudFormation tự động tạo các máy EC2.
3. User Data cài đặt các công cụ cần thiết.
4. Thông tin đăng nhập được lưu trong Secrets Manager.
5. EventBridge kích hoạt Lambda theo lịch.
6. Lambda kiểm tra thời hạn sử dụng.
7. Nếu hết hạn, hệ thống tự động xóa CloudFormation Stack.
8. CloudWatch lưu nhật ký hoạt động.

## 7. Cấu trúc thư mục

```text
virtual-lab-classroom/
│
├── README.md
│
├── cloudformation/
│   └── vlab-classroom.yaml
│
├── demo/
│   └── note_để_giữ_thư_mục_khi_push_lên_git
├── docs/
│   └── AWS Virtual Lab Classroom Architecture.drawio
│
├── evidence/
│   ├── week1/
│   │   ├── NguyenHoangLong/
│   │   │   └── image.jpg
│   │   └── NguyenLePhiBao/
│   │       └── image.jpg
│   │
│   ├── week2/
│   │   ├── NguyenHoangLong/
│   │   │   └── image.jpg
│   │   └── NguyenLePhiBao/
│   │       └── image.jpg
│   │
│   ├── week3/
│   │   ├── NguyenHoangLong/
│   │   │   └── image.jpg
│   │   └── NguyenLePhiBao/
│   │       └── image.jpg
│   │
│   └── week4/
│       ├── NguyenHoangLong/
│       │   └── image.jpg
│       └── NguyenLePhiBao/
│           └── image.jpg
│
├── lambda/
│   └── note_để_giữ_thư_mục_khi_push_lên_git
│
└── user-data/
    └── note_để_giữ_thư_mục_khi_push_lên_git
```

## 8. Yêu cầu triển khai

- Sử dụng AWS Learner Lab.
- **Region:** `us-east-1` hoặc `us-west-2`.
- **Loại EC2:** `t3.micro`.
- Tối đa 5 EC2 cho một phòng lab theo thiết kế.
- Không vượt quá 9 EC2 trong mỗi region.
- Tối đa 32 vCPU chạy đồng thời mỗi region.
- EBS không vượt quá 100 GB.
- Sử dụng `LabRole` / `LabInstanceProfile`.
- Gắn tag `Project` và `Owner` cho tài nguyên.

## 9. Kết quả mong đợi

- Tạo EC2 tự động bằng CloudFormation.
- Cài đặt công cụ tự động bằng User Data.
- Lưu thông tin đăng nhập bằng Secrets Manager.
- Tự động xóa phòng lab hết hạn bằng Lambda và EventBridge.
- Theo dõi hoạt động bằng CloudWatch.
- Giảm chi phí nhờ tự động thu hồi tài nguyên.
