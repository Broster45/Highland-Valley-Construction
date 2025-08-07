# Gallery Image Management Guide

## How to Update Gallery Images

You can easily update the images in your gallery by following these simple steps:

### Step 1: Upload Your New Images
1. Upload your new project photos to the `attached_assets` folder
2. Use common image formats: `.jpg`, `.jpeg`, `.png`, `.JPG`, `.JPEG`, `.PNG`
3. Give your images descriptive names (e.g., `kitchen-renovation-2024.jpg`)

### Step 2: Update the Gallery Code
Open the file `client/src/pages/Gallery.tsx` and:

1. **Add import for your new image** (around line 12-20):
   ```javascript
   import myNewImage from "@assets/your-image-name.jpg?url";
   ```

2. **Update the gallery items array** (around line 28-70):
   - Change the `image:` property to use your new import
   - Update the `title:` to describe your project
   - Update the `description:` to explain the work done

### Example: Replacing Gallery Item #1

**Before:**
```javascript
{
  id: 1,
  title: "New Home Construction",
  description: "Custom home built from the ground up with premium materials and craftsmanship",
  image: gallery1
}
```

**After (with your new image):**
```javascript
{
  id: 1,
  title: "Modern Kitchen Remodel 2024",
  description: "Complete kitchen transformation with quartz countertops and custom cabinetry",
  image: myNewKitchenImage
}
```

### Step 3: Add New Gallery Items
To add more gallery items:

1. Import your image at the top
2. Add a new object to the `galleryItems` array:
   ```javascript
   {
     id: 10, // use next available number
     title: "Your Project Title",
     description: "Description of the work completed",
     image: yourNewImageImport
   }
   ```

### Quick Reference: Current Gallery Images
- gallery1: IMG_3886.jpg (New Home Construction)
- gallery2: IMG_0548.jpeg (Kitchen Renovation)
- gallery3: IMG_3887.JPG (Custom Construction Project)
- gallery4: IMG_3889.JPG (Quality Craftsmanship)
- gallery5: IMG_3883.JPG (Professional Construction)
- gallery6: IMG_3273.JPEG (Home Improvement Project)
- gallery7: IMG_9218.JPEG (Construction Excellence)
- gallery8: website photo dad_1751588144361.jpg (Highland Valley Team)
- gallery9: wood-1853403_1751588818138.jpg (Quality Materials)

### Tips
- Always add `?url` at the end of the import path
- Use descriptive variable names for your imports
- Keep titles and descriptions professional and engaging
- The gallery displays 3 columns on desktop, 2 on tablet, 1 on mobile
- Images are automatically cropped to fit the grid layout

### Need Help?
If you need assistance updating the gallery, just ask and I can help you add or replace specific images!