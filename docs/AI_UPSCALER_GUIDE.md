# AI Upscaler Guide - Enhance Surveillance Image

## Overview
This guide will help you enhance the surveillance photo (`photos/surveillance_image.jpg`) to improve clarity and identify the person more clearly.

---

## Recommended AI Upscalers

### 1. **Upscayl** (Free & Open Source) ⭐ RECOMMENDED
**Best for:** Free, offline, no account needed

**Download:** https://www.upscayl.app/

**Steps:**
1. Download and install Upscayl for your operating system (Windows/Mac/Linux)
2. Open the application
3. Click "Select Image" and choose `surveillance_image.jpg`
4. Choose upscaling model:
   - **Real-ESRGAN x4** - Best for photos (4x enlargement)
   - **Real-ESRGAN x2** - For smaller enlargement
5. Click "Upscale"
6. Save the enhanced image
7. Upload back to the repository

---

### 2. **Let's Enhance** (Online, Free Trial)
**Website:** https://letsenhance.io/

**Steps:**
1. Visit the website
2. Click "Upload Image"
3. Select `surveillance_image.jpg`
4. Choose enhancement type: **"Upscale"**
5. Select upscaling factor (2x, 4x, or 16x)
6. Click "Enhance"
7. Download the result
8. Upload to repository

---

### 3. **Topaz Gigapixel AI** (Paid - Professional)
**Website:** https://www.topazlabs.com/gigapixel-ai

**Features:**
- Advanced AI model
- Batch processing
- Best quality results
- Free trial available

---

### 4. **Icons8 Upscaler** (Free Online)
**Website:** https://upscailer.icons8.com/

**Steps:**
1. Go to the website
2. Upload `surveillance_image.jpg`
3. Choose upscaling factor
4. Click "Upscale"
5. Download enhanced image

---

## Recommended Settings for Surveillance Photos

| Setting | Value | Reason |
|---------|-------|--------|
| **Upscaling Factor** | 2x or 4x | Balances quality vs file size |
| **Model** | Real-ESRGAN x4 | Best for night/low-light images |
| **Noise Reduction** | ON | Reduces grain from low-light footage |
| **Sharpening** | Medium-High | Enhances facial/person details |

---

## Step-by-Step Process

### Using Upscayl (Recommended Free Option):

```
1. Download Upscayl → https://www.upscayl.app/
2. Install on your computer
3. Open Upscayl
4. Click "Select Image"
5. Navigate to: photos/surveillance_image.jpg
6. Model: Select "Real-ESRGAN x4"
7. Click "Upscale"
8. Wait for processing (2-5 minutes)
9. Click "Save Output"
10. Choose location and save
11. Upload enhanced image to repo
```

---

## After Upscaling

Once you have the enhanced image:

### Upload Enhanced Version:
```bash
# If using GitHub web interface:
# 1. Go to: photos/
# 2. Click "Add file" → "Upload files"
# 3. Select enhanced image
# 4. Name it: surveillance_image_enhanced.jpg
# 5. Commit with message: "Upload AI-upscaled enhanced image"
```

---

## Expected Improvements

✅ **What You'll Get:**
- Clearer facial features of the person
- Better vehicle visibility
- Reduced grain/noise
- Enhanced details on clothing
- Better overall image sharpness

---

## Additional Enhancement Tips

### For Surveillance/Night Photos:
1. **Denoise First:** Use Upscayl's noise reduction
2. **Contrast Adjustment:** Increase contrast to separate person from background
3. **Brightness:** Adjust if image is too dark
4. **Sharpening:** Apply moderate sharpening for facial details

---

## Tools for Additional Enhancement (After Upscaling)

If you need further adjustments:

### **GIMP** (Free)
- Adjust brightness/contrast
- Increase sharpness
- Enhance details

### **Lightroom** (Paid/Free Trial)
- Professional color grading
- Shadow/highlight adjustment
- Noise reduction

### **Photoshop** (Paid)
- Advanced detail enhancement
- Professional tools

---

## Workflow Summary

```
Original Image
      ↓
AI Upscaler (2x-4x)
      ↓
Enhanced Image (Clearer person visible)
      ↓
Optional: Further enhancement (GIMP/Lightroom)
      ↓
Upload to Repository
      ↓
Analysis & Documentation
```

---

## Quality Comparison

| Version | Quality | File Size | Use Case |
|---------|---------|-----------|----------|
| Original | Low | ~500KB | Reference |
| 2x Upscaled | Medium | ~1.5MB | Quick view |
| 4x Upscaled | High | ~4MB | Detailed analysis |

---

## Next Steps

1. ✅ Download Upscayl
2. ✅ Upscale the surveillance image (4x recommended)
3. ✅ Save the enhanced version
4. ✅ Upload to repository as `surveillance_image_enhanced.jpg`
5. ✅ Create analysis document with enhanced image

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Slow processing | Close other applications, reduce upscale factor |
| Image too blurry | Try different model (Real-ESRGAN vs other options) |
| Grain still visible | Enable denoise + increase sharpening |
| File too large | Compress after upscaling |

---

**Last Updated:** 2026-06-13

For questions or issues with upscaling, refer to:
- Upscayl Support: https://github.com/upscayl/upscayl
- AI Enhancement Documentation: Check respective tool documentation
