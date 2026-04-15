
# Cài Flutter và Tạo Project với Flutter
## Cài Flutter
<img width="1140" height="466" alt="Ảnh màn hình 2026-04-08 lúc 10 36 34" src="https://github.com/user-attachments/assets/95911e47-a2d3-4bf8-809b-d1f2bab93967" />

## 1. Khởi tạo Project Flutter
<img width="633" height="127" alt="Ảnh màn hình 2026-04-08 lúc 10 39 28" src="https://github.com/user-attachments/assets/0edba2ee-f723-4fea-8eb5-6f7a8acd3cea" />

## 2. Download SDK
<img width="603" height="336" alt="Ảnh màn hình 2026-04-08 lúc 10 39 48" src="https://github.com/user-attachments/assets/82e0dabe-3365-4cd4-ad77-5c43846c9e77" />

## 3. Clone Flutter
<img width="1439" height="557" alt="Ảnh màn hình 2026-04-08 lúc 10 40 05" src="https://github.com/user-attachments/assets/42ecb7d5-c2e9-4f9e-b9eb-43b127d73a4c" />

## 4. Chờ cho đến khi chạy xong
<img width="811" height="305" alt="Ảnh màn hình 2026-04-08 lúc 10 40 23" src="https://github.com/user-attachments/assets/c1cef518-3180-4ffb-96a2-02e27bc288c6" />

## 5. Chờ caì đặt
<img width="508" height="166" alt="Ảnh màn hình 2026-04-08 lúc 10 42 25" src="https://github.com/user-attachments/assets/f258d75d-34d5-44eb-99f2-0ca2da7b7619" />

## 6. Sau khi cài xong chọn " Add SDK to PATH"
<img width="557" height="199" alt="Ảnh màn hình 2026-04-08 lúc 10 43 51" src="https://github.com/user-attachments/assets/12e94cb6-304f-46d6-b5b4-829c445236a9" />

## 7. Xong và khởi động lại nhé
<img width="669" height="293" alt="Ảnh màn hình 2026-04-08 lúc 10 44 22" src="https://github.com/user-attachments/assets/aae0227e-f320-4537-b749-9dd5c49e652a" />

## 8. KHởi tạo lại Project
<img width="1086" height="807" alt="Ảnh màn hình 2026-04-08 lúc 10 45 27" src="https://github.com/user-attachments/assets/2cb86693-438d-412e-88d0-bb618389dab5" />


## TREE Kiến trúc
```
lib/
│
├── main.dart                  # Entry point (chạy app từ đây)
├── app.dart                   # Cấu hình MaterialApp, theme, router
│
├── core/                      # 🔥 Dùng chung toàn app (KHÔNG chứa business logic)
│   │
│   ├── constants/             
│   │   ├── app_colors.dart    # Define màu (primary, background...)
│   │   ├── app_texts.dart     # Text cố định (title, label...)
│   │
│   ├── theme/
│   │   ├── app_theme.dart     # ThemeData (light/dark mode)
│   │
│   ├── router/
│   │   ├── app_router.dart    # Điều hướng (go_router / Navigator)
│   │
│   ├── utils/
│       ├── helpers.dart       # Hàm tiện ích (format date, validate...)
│
├── data/                      # 🔥 Tầng DATA (không liên quan UI)
│   │
│   ├── models/                # Object data (structure)
│   │   ├── user_model.dart    # User: level, exp, gold...
│   │   ├── task_model.dart    # Task: title, done, exp reward
│   │   ├── quest_model.dart   # Quest: nhiệm vụ lớn
│   │
│   ├── datasources/           
│   │   ├── remote/            
│   │   │   ├── firebase_service.dart  
│   │   │   # Gọi Firebase (Auth, Firestore)
│   │   │
│   │   ├── local/             
│   │       ├── local_storage.dart    
│   │       # Lưu local (SharedPreferences, Hive)
│   │
│   ├── repositories/          # 🧠 Lớp trung gian (RẤT QUAN TRỌNG)
│       ├── auth_repository.dart   
│       # xử lý login/logout (gọi service bên dưới)
│
│       ├── task_repository.dart   
│       # xử lý logic task (add, update, delete)
│
│       ├── quest_repository.dart  
│       # xử lý quest
│
├── features/                  # 🔥 Chia theo chức năng (BEST PRACTICE)
│   │
│   ├── auth/                  # 👉 Feature đăng nhập
│   │   │
│   │   ├── screens/           
│   │   │   ├── login_screen.dart     # UI login
│   │   │   ├── register_screen.dart  # UI đăng ký
│   │   │
│   │   ├── providers/         
│   │   │   ├── auth_provider.dart    
│   │   │   # State login (user, loading...)
│   │   │
│   │   ├── widgets/           
│   │       ├── auth_form.dart # Form nhập email/password
│
│   ├── home/                  # 👉 Màn chính
│   │   ├── screens/
│   │   │   ├── home_screen.dart   # Dashboard
│   │   │
│   │   ├── providers/
│   │       ├── home_provider.dart # State tổng (user info...)
│
│   ├── task/                  # 👉 Feature TASK (core của app bạn)
│   │   │
│   │   ├── screens/
│   │   │   ├── task_list_screen.dart   # Danh sách task
│   │   │   ├── add_task_screen.dart    # Thêm task
│   │   │
│   │   ├── providers/
│   │   │   ├── task_provider.dart      
│   │   │   # quản lý state list task
│   │   │
│   │   ├── widgets/
│   │       ├── task_item.dart          # UI từng task
│
│   ├── quest/                 # 👉 Nhiệm vụ lớn (RPG)
│   │   ├── screens/
│   │   │   ├── quest_screen.dart
│   │   │
│   │   ├── providers/
│   │       ├── quest_provider.dart
│
│   ├── profile/               # 👉 Hồ sơ người dùng
│       ├── screens/
│       │   ├── profile_screen.dart
│       │
│       ├── providers/
│           ├── profile_provider.dart
│
├── shared/                    # 🔁 Dùng lại nhiều nơi (UI chung)
│   ├── widgets/
│       ├── custom_button.dart     # Button custom
│       ├── custom_textfield.dart  # Input custom
│       ├── loading_widget.dart    # Loading spinner
```