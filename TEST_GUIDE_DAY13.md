# 🧪 HƯỚNG DẪN TEST NGÀY 13

## 📋 7 CHỨC NĂNG CẦN TEST

### **1. ✨ ANIMATIONS (Hiệu ứng)**

**Test List Animations:**
```
Bước 1: Mở app → Vào Home Screen
Bước 2: Scroll xuống phần "Gần đây"
Bước 3: Quan sát meals xuất hiện

Kết quả: ✅ Mỗi item fade-in từ trên xuống (stagger)
```

**Test Page Transitions:**
```
Bước 1: Home → Bấm "Xem tất cả"
Bước 2: Quan sát hiệu ứng chuyển trang

Kết quả: ✅ Slide từ phải sang trái mượt mà
```

---

### **2. 💫 SKELETON LOADING**

**Test Home Loading:**
```
Bước 1: Kill app hoàn toàn
Bước 2: Mở lại app
Bước 3: Quan sát 1-2 giây đầu

Kết quả: ✅ Thấy skeleton với shimmer effect (không phải vòng tròn loading)
```

**Test History Loading:**
```
Bước 1: Vào "Lịch sử bữa ăn"
Bước 2: Pull-to-refresh

Kết quả: ✅ 8 meal card skeletons với shimmer
```

---

### **3. 🎨 EMPTY STATES**

**Test No Meals:**
```
Bước 1: Xóa hết meals (hoặc fresh install)
Bước 2: Home → Scroll xuống "Gần đây"

Kết quả: 
✅ Icon restaurant lớn
✅ Text "Chưa có bữa ăn nào"
✅ Button "Chụp món ăn"
✅ Icon có animation phóng to
```

**Test Search Empty:**
```
Bước 1: Lịch sử → Tìm kiếm "asdfghjkl123"

Kết quả:
✅ Icon search_off màu đỏ
✅ Text "Không tìm thấy kết quả"
```

---

### **4. ⚠️ ERROR MESSAGES**

**Test Success SnackBar:**
```
Bước 1: Thêm món ăn mới
Bước 2: Save thành công

Kết quả:
✅ SnackBar màu xanh lá
✅ Icon check_circle
✅ Tự động đóng sau 2s
```

**Test Confirmation Dialog:**
```
Bước 1: Meal detail → Bấm Delete
Bước 2: Quan sát dialog

Kết quả:
✅ Icon delete_forever màu đỏ
✅ "Xóa món ăn?"
✅ 2 buttons: "Hủy" và "Xóa"
```

---

### **5. 🔄 PULL-TO-REFRESH**

**Test Refresh:**
```
Bước 1: Home Screen
Bước 2: Kéo xuống từ đầu màn hình
Bước 3: Thả ra

Kết quả:
✅ Loading indicator
✅ Data refresh
✅ Smooth animation
```

---

### **6. ♿ ACCESSIBILITY**

**Test Large Text:**
```
Bước 1: Settings → Display → Font size → Largest
Bước 2: Quay lại app

Kết quả:
✅ Text tự động phóng to
✅ Layout không bị vỡ
```

**Test Touch Targets:**
```
Bước 1: Tìm buttons nhỏ
Bước 2: Dùng ngón tay to để tap

Kết quả:
✅ Tap dễ dàng, không nhầm
✅ Min size 44x44
```

---

### **7. 🌙 DARK MODE**

**Test Enable Dark Mode:**
```
Cách 1 - System Theme:
Bước 1: Phone Settings → Display → Dark theme
Bước 2: Quay lại app

Kết quả:
✅ Background đen (#121212)
✅ Cards xám đậm (#1E1E1E)
✅ Text trắng
```

**Test Theme Persistence:**
```
Bước 1: Bật Dark Mode
Bước 2: Kill app
Bước 3: Mở lại app

Kết quả:
✅ Vẫn ở Dark Mode
```

**Test All Screens:**
```
Check từng màn hình:
✅ Home
✅ Camera
✅ AI Result
✅ Meal History
✅ Weekly Progress
✅ Profile
✅ Settings
```

---

## 📊 QUICK CHECKLIST

```
[ ] 1. Animations smooth
[ ] 2. Skeleton loading có shimmer
[ ] 3. Empty states đẹp
[ ] 4. SnackBars hiện đúng
[ ] 5. Pull-to-refresh works
[ ] 6. Large text OK
[ ] 7. Dark mode perfect
```

---

## 🐛 TROUBLESHOOTING

**Lỗi thường gặp:**

1. **Skeleton không có shimmer:**
   - Restart app
   - Check AnimationController

2. **Dark mode không lưu:**
   - Check SharedPreferences
   - Xem console logs

3. **Animations bị giật:**
   - Test trên release build
   - `flutter run --release`

---

## 🎬 VIDEO DEMO

**Scenarios nên record:**
- App launch → Skeleton → Data
- Scroll → Stagger animations
- Pull-to-refresh
- Empty states
- Toggle Dark Mode
- Large text

**Duration:** 2-3 phút  
**Quality:** 1080p, 30fps

---

## ✅ DONE!

Sau khi test xong → Ready for Day 14! 🚀

