# 🖼️ How to Change the Logo - Step by Step Guide

## Method 1: Replace the Existing Logo File (Easiest)

### Step 1: Prepare Your Logo
- **Format**: SVG (recommended), PNG, or JPG
- **Size**: At least 200x200px for best quality
- **Location**: Save your logo file somewhere accessible

### Step 2: Replace the Logo File
1. Navigate to: `Frontend/public/` folder
2. Find the file: `logo.svg`
3. **Delete or rename** the old `logo.svg` file
4. **Copy your new logo** into the `public/` folder
5. **Rename your logo file** to: `logo.svg`

**Important**: Keep the filename as `logo.svg` (or update the import in Header.jsx if you use a different name)

### Step 3: Check Your Browser
- The logo should update automatically
- If not, refresh the page (Ctrl+R or F5)

---

## Method 2: Use a Different Filename

### Step 1: Add Your Logo
1. Copy your logo file to: `Frontend/public/`
2. Name it anything you want (e.g., `my-logo.png`, `company-logo.svg`)

### Step 2: Update the Import
Edit `Frontend/src/components/custom/Header.jsx`:

**Find this line (line 2):**
```jsx
import logo from "/logo.svg";
```

**Change it to:**
```jsx
import logo from "/my-logo.png";  // Use your actual filename
```

### Step 3: Save and Refresh
- Save the file
- Refresh your browser

---

## Method 3: Adjust Logo Size

If your logo is too big or too small, edit `Header.jsx`:

**Find this line (line 39):**
```jsx
<img src={logo} alt="logo" width={100} height={100} />
```

**Change the width and height values:**
```jsx
<img src={logo} alt="logo" width={150} height={150} />  // Larger logo
// or
<img src={logo} alt="logo" width={80} height={80} />    // Smaller logo
```

**For responsive sizing (maintains aspect ratio):**
```jsx
<img src={logo} alt="logo" className="h-20 w-auto" />  // Height 80px, auto width
```

---

## 📝 Quick Summary

**Easiest Method:**
1. Replace `Frontend/public/logo.svg` with your logo
2. Keep the filename as `logo.svg`
3. Refresh browser

**If using different filename:**
1. Add logo to `Frontend/public/`
2. Update import in `Header.jsx` (line 2)
3. Refresh browser

---

## 💡 Tips

- **SVG format is best** - scales perfectly, small file size
- **PNG works great** - supports transparency
- **JPG works** - but no transparency support
- **Keep aspect ratio** - if your logo is rectangular, adjust width/height proportionally
- **Test different sizes** - try 80px, 100px, 120px, 150px to see what looks best

---

## 🎨 Example: Using a PNG Logo

1. Save your logo as `my-logo.png` in `Frontend/public/`
2. Update `Header.jsx` line 2:
   ```jsx
   import logo from "/my-logo.png";
   ```
3. Adjust size if needed (line 39):
   ```jsx
   <img src={logo} alt="logo" width={120} height={120} />
   ```

---

## ✅ Current Logo Location

- **File**: `Frontend/public/logo.svg`
- **Used in**: `Frontend/src/components/custom/Header.jsx` (line 2 & 39)
- **Current size**: 100x100 pixels

