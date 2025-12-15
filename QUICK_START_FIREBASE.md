# ⚡ Quick Start - Firebase Authentication

**Time Required:** 5 minutes  
**Last Updated:** 2025-10-23

---

## 🎯 What to Do Now

Firebase Authentication is **fully implemented** and ready to use!

You just need to:
1. Deploy security rules (2 minutes)
2. Test the app (3 minutes)

That's it! 🎉

---

## 📋 Step-by-Step

### **STEP 1: Deploy Security Rules** ⚡

**Why?** Without this, Firestore won't work (permission denied errors).

#### **Option A: Firebase Console (Easiest)**

1. Open browser: https://console.firebase.google.com/
2. Select project: **CaloCam** (`calocam-a385d`)

3. **Deploy Firestore Rules:**
   - Click **Firestore Database** (left sidebar)
   - Click **Rules** tab
   - Copy ALL text from file: `firestore.rules`
   - Paste into editor (replace everything)
   - Click **Publish** button
   - ✅ Done!

4. **Deploy Storage Rules:**
   - Click **Storage** (left sidebar)
   - Click **Rules** tab
   - Copy ALL text from file: `storage.rules`
   - Paste into editor (replace everything)
   - Click **Publish** button
   - ✅ Done!

⏱️ **Time:** 2 minutes

#### **Option B: Command Line (Faster if you have CLI)**

```bash
firebase deploy --only firestore:rules,storage:rules
```

⏱️ **Time:** 10 seconds

---

### **STEP 2: Test the App** 🧪

#### **Run the app:**

```bash
flutter run
```

#### **Test scenarios:**

1. **Sign Up:**
   - Tap "Đăng ký ngay"
   - Enter name, email, password
   - Tap "Đăng ký"
   - ✅ Should see success message and navigate to home

2. **Sign Out & Sign In:**
   - (Need to add sign-out button to profile screen)
   - For now, uninstall app or clear data
   - Reopen app
   - Enter same email/password
   - Tap "Đăng nhập"
   - ✅ Should sign in successfully

3. **Google Sign-In:**
   - Tap "Tiếp tục với Google"
   - Select Google account
   - ✅ Should sign in with Google account

4. **Forgot Password:**
   - Tap "Quên mật khẩu?"
   - Enter email
   - Tap "Gửi email"
   - Check email for reset link
   - ✅ Should receive password reset email

5. **Data Sync:**
   - Sign in
   - Create a meal
   - Go to Firebase Console → Firestore Database
   - Navigate to: `users/{your-user-id}/meals`
   - ✅ Should see your meal data there!

⏱️ **Time:** 3-5 minutes

---

## ✅ Done!

If all tests passed, you're ready to go! 🎉

---

## 🐛 If Something Goes Wrong

### **Error: "Permission Denied" in Firestore**
→ You forgot to deploy security rules (go back to Step 1)

### **Error: "Google Sign-In Failed"**
→ Ensure Google Sign-In is enabled in Firebase Console → Authentication → Sign-in method

### **Error: "Email Already in Use"**
→ That email is already registered, use a different email or sign in instead

### **Error: "Weak Password"**
→ Password must be at least 6 characters

### **App Crashes**
→ Run `flutter clean && flutter pub get && flutter run`

---

## 📖 More Info

For detailed documentation, see:
- `FIREBASE_IMPLEMENTATION_SUMMARY.md` - Overview
- `FIREBASE_AUTH_COMPLETE_GUIDE.md` - Complete guide
- `FIREBASE_SECURITY_RULES_SETUP.md` - Rules guide

---

## 🎯 Next Steps (Optional)

After testing works:

1. **Add Sign-Out Button:**
   - Add to profile/settings screen
   - Call `authProvider.signOut()`

2. **Add Sync Status UI:**
   - Show last sync time
   - Add manual sync button

3. **Add Google Icon:**
   - Download from Google brand guidelines
   - Save to `assets/icons/google.png`

4. **Add Profile Screen:**
   - Edit user name
   - Change password
   - Delete account

---

**Quick Start Complete!** ⚡

Need help? Check the detailed guides mentioned above! 📖

