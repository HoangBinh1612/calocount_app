# 🔒 Firebase Security Rules Setup Guide

This guide explains how to deploy Firestore and Storage security rules to your Firebase project.

---

## 📋 Overview

Security rules control access to your Firebase services:
- **Firestore Rules** (`firestore.rules`) - Control database read/write access
- **Storage Rules** (`storage.rules`) - Control file upload/download access

---

## 🚀 Deployment Options

### **Option 1: Firebase Console (GUI - Recommended for beginners)**

#### **Firestore Rules:**
1. Open [Firebase Console](https://console.firebase.google.com/)
2. Select your project: **CaloCam** (`calocam-a385d`)
3. Go to **Firestore Database** → **Rules** tab
4. Copy the content from `firestore.rules` file
5. Paste into the editor
6. Click **Publish**

#### **Storage Rules:**
1. In Firebase Console, go to **Storage** → **Rules** tab
2. Copy the content from `storage.rules` file
3. Paste into the editor
4. Click **Publish**

---

### **Option 2: Firebase CLI (Command Line - Faster)**

#### **Prerequisites:**
- Firebase CLI installed (`npm install -g firebase-tools`)
- Logged in (`firebase login`)
- Firebase project initialized (`firebase init`)

#### **Deploy Rules:**

```bash
# Deploy Firestore rules only
firebase deploy --only firestore:rules

# Deploy Storage rules only
firebase deploy --only storage:rules

# Deploy both at once
firebase deploy --only firestore:rules,storage:rules
```

---

## 📁 Files in This Project

| File | Purpose |
|------|---------|
| `firestore.rules` | Firestore Database security rules |
| `storage.rules` | Firebase Storage security rules |
| `firebase.json` | Firebase project configuration |

---

## 🔐 Security Rules Explained

### **Firestore Rules (`firestore.rules`):**

**What it protects:**
- User meals data (`users/{userId}/meals`)
- User custom foods (`users/{userId}/userFoods`)
- User favorites (`users/{userId}/favorites`)

**Key protections:**
- ✅ Users can only access **their own data**
- ✅ All operations require **authentication**
- ✅ Data is **validated** before saving
- ❌ No public access
- ❌ No cross-user data access

**Example rule:**
```javascript
match /users/{userId}/meals/{mealId} {
  // Only allow if:
  // 1. User is signed in
  // 2. User is accessing their own data (uid matches userId)
  allow read, write: if request.auth != null 
    && request.auth.uid == userId;
}
```

---

### **Storage Rules (`storage.rules`):**

**What it protects:**
- Food images (`users/{userId}/food_images`)
- Profile pictures (`users/{userId}/profile`)

**Key protections:**
- ✅ Users can only upload to **their own folder**
- ✅ Max file size: **5MB**
- ✅ Only **image files** allowed
- ✅ All operations require **authentication**
- ❌ No public uploads
- ❌ No cross-user file access

**Example rule:**
```javascript
match /users/{userId}/food_images/{imageId} {
  // Only allow if:
  // 1. User is signed in
  // 2. User owns this folder (uid matches userId)
  // 3. File is an image
  // 4. File size < 5MB
  allow write: if request.auth != null
    && request.auth.uid == userId
    && request.resource.contentType.matches('image/.*')
    && request.resource.size < 5 * 1024 * 1024;
}
```

---

## ✅ Verification

After deploying, verify rules are working:

### **Test Firestore Rules:**
1. Go to Firebase Console → Firestore Database → Rules
2. Click **Rules Playground**
3. Test scenarios:
   - ✅ Authenticated user reading their own meals
   - ❌ Unauthenticated user reading anything
   - ❌ User A reading User B's meals

### **Test Storage Rules:**
1. Go to Firebase Console → Storage → Rules
2. Similar testing process

---

## 🐛 Troubleshooting

### **Error: Permission Denied**
- **Cause:** User not authenticated or accessing wrong data
- **Fix:** Ensure user is signed in and accessing their own userId path

### **Error: Invalid Argument**
- **Cause:** Data doesn't match validation rules
- **Fix:** Check that data includes required fields and correct types

### **Error: Rules Syntax Error**
- **Cause:** Syntax error in rules file
- **Fix:** Validate syntax in Firebase Console editor

---

## 📝 Notes

- **Always deploy rules after Firebase setup**
- **Test rules before deploying to production**
- **Update rules if data structure changes**
- **Rules are applied immediately after deployment**

---

## 🔗 Resources

- [Firestore Security Rules Docs](https://firebase.google.com/docs/firestore/security/get-started)
- [Storage Security Rules Docs](https://firebase.google.com/docs/storage/security)
- [Firebase CLI Docs](https://firebase.google.com/docs/cli)

---

**Created:** 2025-10-23  
**Project:** CaloCam (`calocam-a385d`)  
**Author:** AI Assistant

