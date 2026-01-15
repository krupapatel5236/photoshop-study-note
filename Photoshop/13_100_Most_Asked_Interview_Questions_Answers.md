# 🎯 100 Most Asked Photoshop Interview Questions & Answers
## Complete Guide for Fresher Graphics + UI/UX Designer Interviews

---

## 📚 SECTION 1: BASICS & FUNDAMENTALS (Questions 1-15)

### Q1. What is Photoshop and what is it used for?
**Answer:** Adobe Photoshop is a raster graphics editor used for image editing, digital art, photo retouching, web design, and graphic design. It's the industry standard for pixel-based image manipulation, allowing designers to edit photos, create graphics, design UI elements, and composite multiple images.

---

### Q2. What is the difference between Raster and Vector graphics?
**Answer:** 
- **Raster (Bitmap)**: Made of pixels, resolution-dependent, loses quality when enlarged. Used in Photoshop for photos and complex images.
- **Vector**: Made of mathematical equations, resolution-independent, can scale infinitely without quality loss. Used in Illustrator for logos and scalable graphics.

**Photoshop is primarily a raster editor**, though it has some vector capabilities.

---

### Q3. What is DPI and PPI? What's the difference?
**Answer:**
- **DPI (Dots Per Inch)**: Used for print, refers to dots of ink per inch. Standard is 300 DPI for quality print.
- **PPI (Pixels Per Inch)**: Used for screens, refers to pixels per inch on display. Standard is 72-96 PPI for web.

**Key difference**: DPI is for physical printing, PPI is for digital displays. For print, use 300 DPI minimum. For web, pixel dimensions matter more than PPI.

---

### Q4. What is the difference between RGB and CMYK color modes?
**Answer:**
- **RGB (Red, Green, Blue)**: Additive color model for screens/displays. Use for web, digital, social media. Wider color gamut, brighter colors.
- **CMYK (Cyan, Magenta, Yellow, Black)**: Subtractive color model for printing. Use for physical prints, brochures, business cards. Printers use CMYK ink.

**Rule**: Always use RGB for digital/web work, CMYK for print work. Convert to CMYK before printing to avoid color shifts.

---

### Q5. What resolution should I use for web vs print?
**Answer:**
- **Web/Digital**: 72-96 PPI (though PPI doesn't affect web quality - pixel dimensions matter more)
- **Print**: 300 DPI minimum for quality print
- **Large Format Print**: 150-200 DPI (viewed from distance)

**Best Practice**: Work at full resolution, resize at end. For web, use pixel dimensions (e.g., 1920px width). For print, calculate: pixels ÷ 300 = inches.

---

### Q6. What are the most common file formats in Photoshop and when to use each?
**Answer:**
- **PSD**: Native format, saves all layers. Use for working files.
- **JPEG/JPG**: Compressed, lossy. Use for web photos, small file size.
- **PNG**: Lossless, supports transparency. Use for web graphics with transparency, logos.
- **TIFF**: High quality, supports layers. Use for print, archiving.
- **PDF**: Universal format. Use for print-ready files, sharing.
- **GIF**: Limited colors, supports animation. Use for simple graphics, animations.

---

### Q7. What is the difference between Image Size and Canvas Size?
**Answer:**
- **Image Size**: Changes actual pixel dimensions of image. Resamples (adds/removes pixels). Can reduce quality if enlarging.
- **Canvas Size**: Changes working area without changing image. Adds/removes space around image. Doesn't affect image quality.

**Use Image Size** to resize image. **Use Canvas Size** to add borders or space around image.

---

### Q8. What is a Smart Object in Photoshop?
**Answer:** A Smart Object is a container that preserves original image data, allowing non-destructive editing. Benefits:
- Can resize without quality loss
- Filters become Smart Filters (editable)
- Can edit original and update all instances
- Maintains image quality

**Best Practice**: Convert images to Smart Objects before scaling or applying filters.

---

### Q9. What is the difference between Opacity and Fill?
**Answer:**
- **Opacity**: Affects entire layer including all effects (shadows, glows, etc.)
- **Fill**: Affects only layer content, effects stay at full strength

**Example**: Text with drop shadow at 50% Opacity = text and shadow both fade. At 50% Fill = text fades, shadow stays strong.

---

### Q10. What are Artboards and when would you use them?
**Answer:** Artboards are separate design areas in one document, like multiple canvases. Use for:
- Multiple page designs
- Different screen sizes (mobile, tablet, desktop)
- Multiple variations
- Web design projects

**Benefit**: Design multiple layouts in one file, export individually or all at once.

---

### Q11. What is the History Panel and how does it work?
**Answer:** The History Panel shows undo history (default 20-50 states). You can:
- Step backward/forward through history
- Create snapshots (save specific state)
- Delete history states
- Create new document from history state

**Note**: History is lost when file is closed. Use for temporary undo, not permanent backup.

---

### Q12. What is the Navigator Panel used for?
**Answer:** The Navigator Panel provides quick navigation in large images:
- Shows thumbnail of entire image
- Red box shows visible area
- Click to jump to area
- Zoom slider for quick zoom
- Shows zoom percentage

**Useful for**: Large images, precise navigation, quick zooming.

---

### Q13. What is the difference between Save and Save As?
**Answer:**
- **Save (Ctrl+S)**: Saves to current file, overwrites existing. First save opens Save As dialog.
- **Save As (Ctrl+Shift+S)**: Saves copy with new name/location, preserves original.

**Best Practice**: Use Save As to create versions, keep originals safe.

---

### Q14. What is the difference between Flatten Image and Merge Layers?
**Answer:**
- **Merge Layers**: Combines selected layers into one, other layers remain separate.
- **Flatten Image**: Merges ALL layers into single Background layer, loses all layers permanently.

**Warning**: Both are destructive. Only flatten when absolutely necessary (final export). Keep layered PSD files.

---

### Q15. What is the difference between Rasterize and Convert to Smart Object?
**Answer:**
- **Rasterize**: Converts vector (text, shapes) to pixels permanently. Loses editability.
- **Convert to Smart Object**: Makes layer non-destructive, preserves quality, allows editing.

**Best Practice**: Convert to Smart Object before scaling/editing. Only rasterize when necessary for pixel-based effects.

---

## 🛠️ SECTION 2: TOOLS & TECHNIQUES (Questions 16-30)

### Q16. Explain the difference between Clone Stamp and Healing Brush tools.
**Answer:**
- **Clone Stamp Tool**: Copies pixels exactly (color, texture, lighting). Good for duplicating elements exactly.
- **Healing Brush Tool**: Samples texture but blends color/lighting with surrounding area. Good for removing blemishes, seamless repair.

**Use Clone Stamp** for exact duplication. **Use Healing Brush** for natural removal/repair.

---

### Q17. What is the difference between Spot Healing Brush and Healing Brush?
**Answer:**
- **Spot Healing Brush**: Automatic, no sampling needed. Just click/drag over blemish. Best for small spots, quick fixes.
- **Healing Brush**: Manual sampling (Alt+Click), more control. Best for larger areas, when you need control over source.

**Use Spot Healing** for quick blemish removal. **Use Healing Brush** when you need control.

---

### Q18. What is the Quick Selection Tool and how does it work?
**Answer:** Quick Selection Tool is AI-powered selection tool that automatically selects similar-colored areas as you paint:
- Click and drag to select
- Automatically expands to similar areas
- Use Shift to add, Alt to subtract
- Best for objects with distinct colors

**Best for**: Quick subject selection, objects with clear edges, fast workflow.

---

### Q19. What is the Magic Wand Tool and when would you use it?
**Answer:** Magic Wand selects pixels of similar color with one click:
- Click to select similar colors
- Tolerance setting (0-255) controls color range
- Contiguous option (connected vs. all similar)
- Best for solid color backgrounds, simple selections

**Use for**: Solid color backgrounds, sky selection, simple color-based selections.

---

### Q20. Explain the Pen Tool and when to use it.
**Answer:** Pen Tool creates precise paths using anchor points:
- Click to place points (straight lines)
- Click and drag for curves
- Most accurate selection method
- Convert path to selection (Ctrl+Enter)

**Use for**: Precise selections, product photography, complex shapes, when accuracy is critical.

---

### Q21. What is the difference between Brush Tool and Pencil Tool?
**Answer:**
- **Brush Tool**: Soft, anti-aliased edges. Smooth painting. Most common.
- **Pencil Tool**: Hard edges, no anti-aliasing. Pixel-perfect, sharp edges.

**Use Brush** for most painting. **Use Pencil** for pixel art, hard edges.

---

### Q22. What is the Crop Tool and what are its options?
**Answer:** Crop Tool crops image to selected area:
- **Aspect Ratio**: Constrain to specific ratio (16:9, 1:1, etc.)
- **Straighten**: Straighten crooked images
- **Delete Cropped Pixels**: Permanently delete or keep
- **Content-Aware**: Fill edges intelligently

**Options**: Free crop, fixed ratio, fixed size. Can straighten and fill edges.

---

### Q23. What is Free Transform and what can you do with it?
**Answer:** Free Transform (Ctrl+T) transforms selected layer:
- **Scale**: Resize (hold Shift for proportions)
- **Rotate**: Turn (cursor outside handles)
- **Skew**: Ctrl+Shift drag side handle
- **Distort**: Ctrl drag corner
- **Perspective**: Ctrl+Shift+Alt drag corner

**Use for**: Resizing, rotating, correcting perspective, transforming elements.

---

### Q24. What is the Eraser Tool and when should you use it?
**Answer:** Eraser Tool removes pixels:
- Makes transparent on regular layers
- Paints background color on Background layer
- Has brush, pencil, block modes

**Best Practice**: Don't use Eraser on important layers. Use Layer Masks instead (non-destructive).

---

### Q25. What is the Gradient Tool and how do you use it?
**Answer:** Gradient Tool creates smooth color transitions:
- **Linear**: Straight gradient
- **Radial**: Circular gradient
- **Angle**: Angular gradient
- **Reflected**: Mirrored gradient
- **Diamond**: Diamond-shaped gradient

**Use for**: Backgrounds, effects, masks (gradient masks), smooth transitions.

---

### Q26. What is the Type Tool and what are its options?
**Answer:** Type Tool creates editable text:
- **Horizontal/Vertical**: Text direction
- **Point Text**: Single line (click)
- **Area Text**: Paragraph in box (drag)
- **Type on Path**: Text along path
- **Character/Paragraph Panels**: Formatting

**Key**: Text stays editable until rasterized. Don't rasterize unless necessary.

---

### Q27. What is the Eyedropper Tool used for?
**Answer:** Eyedropper Tool samples colors from image:
- Click to sample color
- Sets foreground color
- Sample Size options (point, 3x3, 5x5 average, etc.)
- Alt+Click while painting = temporary eyedropper

**Use for**: Matching colors, color picking, setting foreground/background colors.

---

### Q28. What is the Hand Tool and how do you use it?
**Answer:** Hand Tool pans (moves) around canvas:
- Click and drag to move view
- **Spacebar** = temporary Hand tool (while using other tools)
- Double-click tool = fit to screen

**Essential**: Use Spacebar for quick panning while working with other tools.

---

### Q29. What is the Zoom Tool and what are the shortcuts?
**Answer:** Zoom Tool zooms in/out:
- Click to zoom in
- Alt+Click to zoom out
- Click and drag to zoom to area
- **Shortcuts**: Ctrl++ (zoom in), Ctrl+- (zoom out), Ctrl+0 (fit screen), Ctrl+1 (100%)

**Essential shortcuts**: Learn these for efficient navigation.

---

### Q30. What is Content-Aware Fill and when would you use it?
**Answer:** Content-Aware Fill intelligently fills selected areas:
- Analyzes surrounding pixels
- Fills with matching texture/pattern
- **Access**: Edit > Content-Aware Fill (new workspace) or Edit > Fill > Content-Aware

**Use for**: Removing objects, extending backgrounds, filling gaps, removing watermarks.

---

## 📋 SECTION 3: LAYERS & MASKS (Questions 31-45)

### Q31. What is a Layer and why is it important?
**Answer:** A Layer is like a transparent sheet that holds image content:
- Layers stack on top of each other
- Top layers cover bottom layers
- Empty areas are transparent
- Each layer can be edited separately
- Foundation of non-destructive editing

**Importance**: Allows non-destructive editing, organization, flexibility, professional workflow.

---

### Q32. What is the difference between a Layer and a Layer Group?
**Answer:**
- **Layer**: Individual element (image, text, shape)
- **Layer Group**: Folder containing multiple layers

**Groups** help organize, apply effects to multiple layers, show/hide sections together, move multiple layers.

---

### Q33. What is a Layer Mask and how does it work?
**Answer:** Layer Mask is grayscale image controlling layer visibility:
- **White** = visible (shows layer)
- **Black** = hidden (hides layer)
- **Gray** = partially visible (transparency)

**Key**: Non-destructive - can edit, disable, or delete mask without affecting original layer.

---

### Q34. What is the difference between a Layer Mask and Erasing?
**Answer:**
- **Layer Mask**: Hides pixels, can reveal later, non-destructive, editable
- **Erasing**: Deletes pixels permanently, destructive, cannot undo after closing file

**Best Practice**: Always use Layer Masks, never erase important pixels.

---

### Q35. What is a Clipping Mask and how does it work?
**Answer:** Clipping Mask uses shape of layer below to hide/show content above:
- Bottom layer defines mask shape
- Top layer content only visible within shape
- Non-destructive, editable

**Use for**: Photo in shape, image in text, constraining content to shapes.

---

### Q36. What is the difference between Layer Mask and Clipping Mask?
**Answer:**
- **Layer Mask**: Separate grayscale mask, one per layer, paint to edit
- **Clipping Mask**: Uses layer below as mask, can clip multiple layers, edit base layer

**Both are non-destructive**. Use Layer Mask for photos, Clipping Mask for shapes.

---

### Q37. What are Adjustment Layers and why use them?
**Answer:** Adjustment Layers apply color/tonal adjustments non-destructively:
- Can edit or remove anytime
- Has built-in mask (selective application)
- Doesn't change original pixels
- Can stack multiple adjustments

**Best Practice**: Always use Adjustment Layers, never Image > Adjustments (destructive).

---

### Q38. Name 5 common Adjustment Layers and their uses.
**Answer:**
1. **Levels**: Set black/white points, adjust brightness/contrast
2. **Curves**: Precise tonal control, color grading
3. **Hue/Saturation**: Change colors, adjust saturation
4. **Color Balance**: Remove color casts, color correction
5. **Vibrance**: Smart saturation (protects skin tones)

---

### Q39. What is a Smart Filter and how is it different from regular filters?
**Answer:** Smart Filter is filter applied to Smart Object:
- Remains editable (double-click to adjust)
- Can remove anytime
- Has built-in mask
- Non-destructive

**Regular filter**: Permanently applied, cannot edit after applying, destructive.

**Best Practice**: Convert to Smart Object before applying filters.

---

### Q40. What is the Background Layer and how is it different from regular layers?
**Answer:** Background Layer is special locked layer:
- Always at bottom, cannot move below others
- Locked (cannot move, delete, change opacity)
- No transparency (always opaque)
- Can convert to regular layer (double-click)

**Convert when**: Need to move in stack, change opacity, add transparency, apply blending modes.

---

### Q41. What are Blending Modes and name 5 common ones?
**Answer:** Blending Modes control how layer blends with layers below:
1. **Normal**: No blending (default)
2. **Multiply**: Darkens (good for shadows)
3. **Screen**: Lightens (good for glows)
4. **Overlay**: Increases contrast
5. **Soft Light**: Gentle contrast increase

**27 total modes** organized in groups: Normal, Darken, Lighten, Contrast, Comparative, Component.

---

### Q42. What is the difference between Multiply and Screen blending modes?
**Answer:**
- **Multiply**: Darkens image, multiplies colors. White becomes transparent, black stays black. Good for shadows, darkening.
- **Screen**: Lightens image, inverts and multiplies. Black becomes transparent, white stays white. Good for glows, lightening.

**Opposite effects**: Multiply darkens, Screen lightens.

---

### Q43. How do you organize layers in a complex project?
**Answer:**
- **Name all layers**: Descriptive names
- **Use groups**: Organize related layers
- **Color labels**: Visual organization
- **Logical structure**: By section, type, or function
- **Lock finished layers**: Protect completed work

**Example**: Header Group, Content Group, Footer Group with named layers inside.

---

### Q44. What is the difference between Merge Down and Merge Visible?
**Answer:**
- **Merge Down (Ctrl+E)**: Merges layer with layer directly below
- **Merge Visible (Ctrl+Shift+E)**: Merges all visible layers into one

**Both are destructive**. Hidden layers remain separate with Merge Visible.

---

### Q45. What are Layer Styles and name 5 common ones?
**Answer:** Layer Styles are non-destructive effects applied to layers:
1. **Drop Shadow**: Shadow behind layer
2. **Inner Shadow**: Shadow inside edges
3. **Outer Glow**: Glow around layer
4. **Bevel & Emboss**: 3D raised effect
5. **Stroke**: Outline around layer

**Can combine multiple styles**, edit anytime, copy between layers.

---

## 🎨 SECTION 4: SELECTION & MASKING (Questions 46-55)

### Q46. What is the Select and Mask workspace and when would you use it?
**Answer:** Select and Mask is advanced workspace for refining selections:
- **Refine Edge Brush**: Perfects hair, fur, complex edges
- **Global Refinements**: Smooth, feather, contrast, shift edge
- **Decontaminate Colors**: Removes color fringing
- **Multiple view modes**: See selection clearly

**Use for**: Complex selections, hair/fur, perfect edges, professional masking.

---

### Q47. What is the difference between Quick Selection and Magic Wand?
**Answer:**
- **Quick Selection**: AI-powered, paints to select, automatically expands, better for objects
- **Magic Wand**: Color-based, one click, tolerance setting, better for solid colors

**Use Quick Selection** for objects/subjects. **Use Magic Wand** for solid color backgrounds.

---

### Q48. How do you make a selection from a path created with Pen Tool?
**Answer:**
1. Create path with Pen Tool
2. **Right-click path** > Make Selection
3. Or **Ctrl+Enter / Cmd+Return**
4. Or **Paths panel** > Load Path as Selection

**Result**: Precise selection from path.

---

### Q49. What is the difference between Feather and Anti-alias?
**Answer:**
- **Feather**: Softens selection edges (blurs transition), adjustable amount (0-250px)
- **Anti-alias**: Smooths jagged edges (removes stair-stepping), on/off option

**Feather** = soft, blurred edges. **Anti-alias** = smooth, sharp edges.

---

### Q50. How do you save and load selections?
**Answer:**
- **Save**: Select > Save Selection (saves as alpha channel)
- **Load**: Select > Load Selection (choose saved selection)
- **Or**: Channels panel > Ctrl+Click channel thumbnail

**Use for**: Reusing complex selections, workflow efficiency.

---

### Q51. What is Channel-based selection and when would you use it?
**Answer:** Using color channels to create selections:
1. Open Channels panel
2. Find channel with best contrast
3. Duplicate channel
4. Enhance with Levels/Curves
5. Load as selection

**Use for**: Complex selections, hair on dark backgrounds, when other methods fail.

---

### Q52. What is the Select Subject feature and how does it work?
**Answer:** Select Subject is AI-powered automatic subject selection:
- **Access**: Select > Subject
- Automatically detects and selects main subject
- Very accurate in recent Photoshop versions
- Can refine in Select and Mask

**Use for**: Quick subject selection, starting point for complex selections.

---

### Q53. How do you refine a selection edge?
**Answer:**
- **Select and Mask workspace**: Best method
- **Refine Edge Brush**: Paint along edges
- **Global Refinements**: Smooth, feather, contrast
- **Decontaminate**: Remove color fringing
- **Modify Selection**: Expand, contract, smooth (Select > Modify)

**Best Practice**: Use Select and Mask for professional results.

---

### Q54. What is the difference between Add to Selection and Intersect Selection?
**Answer:**
- **Add to Selection (Shift)**: Adds new selection to existing
- **Intersect Selection (Shift+Alt)**: Keeps only overlapping area

**Use Add** to build selection. **Use Intersect** to keep only overlap.

---

### Q55. How do you invert a selection?
**Answer:**
- **Keyboard**: Ctrl+Shift+I / Cmd+Shift+I
- **Menu**: Select > Inverse
- **Use for**: Selecting opposite (e.g., select background, inverse for subject)

**Common workflow**: Select background (easier), inverse to get subject.

---

## 🎨 SECTION 5: COLOR & ADJUSTMENTS (Questions 56-70)

### Q56. What is the difference between Levels and Curves?
**Answer:**
- **Levels**: 3-point control (shadows, midtones, highlights), simpler, good for quick fixes
- **Curves**: Unlimited points, precise control, curve graph, more powerful

**Use Levels** for quick fixes. **Use Curves** for precise control, creative color grading.

---

### Q57. What is Color Balance and when would you use it?
**Answer:** Color Balance adjusts color in shadows, midtones, highlights separately:
- Remove color casts
- Creative color grading
- Warm/cool adjustments
- Tonal color correction

**Use for**: Color cast correction, split toning, creative color work.

---

### Q58. What is the difference between Saturation and Vibrance?
**Answer:**
- **Saturation**: Affects all colors equally, can oversaturate skin tones, more aggressive
- **Vibrance**: Affects less-saturated colors more, protects skin tones, more natural

**Use Vibrance** for portraits (protects skin). **Use Saturation** when you need to affect all colors.

---

### Q59. What is Hue/Saturation and what can you do with it?
**Answer:** Hue/Saturation adjusts:
- **Hue**: Changes colors (color shift)
- **Saturation**: Color intensity (0-100%)
- **Lightness**: Brightness
- **Individual color ranges**: Adjust specific colors only
- **Colorize**: Convert to single color

**Use for**: Color correction, selective color adjustment, colorizing, saturation control.

---

### Q60. What is the Black & White adjustment and why use it instead of Grayscale mode?
**Answer:** Black & White adjustment:
- Controls how each color converts to grayscale
- Can adjust individual color sliders
- Can add tint
- Non-destructive (adjustment layer)
- More control

**Grayscale mode**: Simple conversion, less control, destructive.

**Best Practice**: Use Black & White adjustment layer for professional results.

---

### Q61. What is Color Lookup and when would you use it?
**Answer:** Color Lookup applies color grading presets (LUTs):
- Film looks, color grades, creative effects
- Quick color grading
- Consistent looks across images
- Adjust opacity if too strong

**Use for**: Quick color grading, film looks, creative color effects, batch consistency.

---

### Q62. What is the Histogram and how do you read it?
**Answer:** Histogram shows tonal distribution:
- **Left side**: Shadows (dark areas)
- **Middle**: Midtones
- **Right side**: Highlights (bright areas)
- **Gaps**: Missing tones (may cause posterization)
- **Peaks**: Most common tones

**Use for**: Analyzing image, identifying exposure problems, guiding adjustments.

---

### Q63. What is White Balance and how do you correct it?
**Answer:** White Balance corrects color temperature:
- **Too warm (yellow/orange)**: Add blue/cyan
- **Too cool (blue)**: Add yellow/orange
- **Use**: Color Balance, Photo Filter, or Camera Raw

**Goal**: Neutral whites, accurate colors.

---

### Q64. What is the difference between Brightness/Contrast and Levels?
**Answer:**
- **Brightness/Contrast**: Simple, two sliders, less control, can clip highlights/shadows
- **Levels**: 3-point control, histogram, more control, better results

**Best Practice**: Use Levels for better control and quality.

---

### Q65. What is Exposure adjustment and when would you use it?
**Answer:** Exposure adjustment mimics camera exposure:
- Adjusts exposure in stops (-20 to +20)
- Offset for shadows/midtones
- Gamma correction
- HDR-like adjustments

**Use for**: Exposure correction, HDR effects, brightness control in exposure terms.

---

### Q66. What is Shadows/Highlights and what does it do?
**Answer:** Shadows/Highlights recovers detail:
- **Shadows**: Lightens dark areas, recovers shadow detail
- **Highlights**: Darkens bright areas, recovers highlight detail
- Separate controls for each
- Advanced options available

**Use for**: High-contrast scenes, recovering detail, HDR-like effects, balancing exposure.

---

### Q67. What is Selective Color and when would you use it?
**Answer:** Selective Color adjusts specific color ranges precisely:
- Choose color (Reds, Blues, etc.)
- Adjust Cyan, Magenta, Yellow, Black
- Very precise control
- Professional color work

**Use for**: Precise color correction, fine color tuning, professional color work, print color correction.

---

### Q68. What is Gradient Map and how does it work?
**Answer:** Gradient Map maps image tones to gradient:
- Each tone mapped to gradient color
- Creates color effects
- Can use any gradient
- Creative color effects

**Use for**: Creative color effects, tonal mapping, artistic effects, dramatic color shifts.

---

### Q69. What is the difference between Color and Luminosity blending modes?
**Answer:**
- **Color**: Applies hue and saturation, keeps lightness. Colors image, preserves detail.
- **Luminosity**: Applies lightness only, keeps hue and saturation. Changes brightness, preserves color.

**Use Color** for colorizing/tinting. **Use Luminosity** for brightness without color change.

---

### Q70. What is Soft Proofing and why is it important for print?
**Answer:** Soft Proofing previews how image will look when printed:
- **View > Proof Setup**: Choose printer/paper
- **View > Proof Colors**: Toggle preview
- Shows color gamut limitations
- Helps adjust before printing

**Critical for print**: Prevents color surprises, allows adjustment before printing.

---

## 📝 SECTION 6: TEXT & TYPOGRAPHY (Questions 71-75)

### Q71. What is the difference between Point Text and Area Text?
**Answer:**
- **Point Text**: Single line, created by clicking, expands as you type
- **Area Text**: Paragraph in box, created by dragging, text flows within box, wraps automatically

**Use Point Text** for headlines. **Use Area Text** for paragraphs, body text.

---

### Q72. What is the Character Panel and what can you adjust?
**Answer:** Character Panel controls text formatting:
- Font family and style
- Font size
- Leading (line spacing)
- Kerning (letter spacing)
- Tracking (word spacing)
- Vertical/Horizontal scale
- Baseline shift
- Color, styling (bold, italic)
- Anti-aliasing

**Essential for**: Professional typography, precise text control.

---

### Q73. What is the Paragraph Panel used for?
**Answer:** Paragraph Panel controls paragraph formatting:
- Alignment (left, center, right, justify)
- Indentation (left, right, first line)
- Space before/after paragraph
- Hyphenation
- Justification options

**Use for**: Paragraph formatting, text layout, professional typography.

---

### Q74. How do you create text on a path?
**Answer:**
1. Create path (Pen Tool or Shape Tool)
2. Select Type Tool
3. Click on path (cursor changes)
4. Type text (follows path)
5. Adjust position along path

**Use for**: Curved text, text around shapes, creative typography.

---

### Q75. When should you rasterize text and when should you keep it editable?
**Answer:**
- **Keep editable**: Always, unless you need pixel-based effects
- **Rasterize only when**: Need pixel-based filters, specific effects requiring pixels, final export

**Best Practice**: Keep text editable as long as possible. Only rasterize when absolutely necessary.

---

## 🎭 SECTION 7: FILTERS & EFFECTS (Questions 76-80)

### Q76. What is the difference between Smart Filters and regular filters?
**Answer:**
- **Smart Filters**: Applied to Smart Objects, editable, removable, has mask, non-destructive
- **Regular Filters**: Permanently applied, cannot edit, destructive

**Best Practice**: Convert to Smart Object before applying filters for non-destructive workflow.

---

### Q77. Name 5 common blur filters and their uses.
**Answer:**
1. **Gaussian Blur**: General blur, smooth blur
2. **Motion Blur**: Movement effect, direction blur
3. **Radial Blur**: Circular blur, zoom effect
4. **Lens Blur**: Depth of field, realistic blur
5. **Field Blur**: Advanced depth control, multiple focus points

---

### Q78. What is Unsharp Mask and how do you use it?
**Answer:** Unsharp Mask sharpens images:
- **Amount**: Sharpening strength (0-500%)
- **Radius**: Edge detection area (0.1-250px)
- **Threshold**: Contrast required (0-255)

**Use for**: General sharpening, enhancing details, final sharpening.

---

### Q79. What is the Filter Gallery and what can you do with it?
**Answer:** Filter Gallery allows:
- Apply multiple filters in one interface
- Preview effects
- Combine filters
- Adjust settings
- Reorder filters

**Use for**: Combining filters, experimenting, artistic effects, previewing before applying.

---

### Q80. What is Liquify and when would you use it?
**Answer:** Liquify is advanced distortion tool:
- Push, pull, warp pixels
- Face adjustments
- Body retouching
- Creative distortion
- Advanced retouching

**Use for**: Body retouching, face adjustments, creative distortion, advanced retouching.

**Warning**: Can be destructive, use carefully.

---

## 💾 SECTION 8: FILE FORMATS & EXPORT (Questions 81-85)

### Q81. How do you prepare a file for web use?
**Answer:**
1. **Color mode**: RGB
2. **Resolution**: 72-96 PPI (pixel dimensions matter more)
3. **Resize**: To web dimensions
4. **Export**: File > Export > Save for Web (Legacy) or Export As
5. **Format**: JPG (photos), PNG (transparency), GIF (animations)
6. **Optimize**: File size for fast loading

---

### Q82. How do you prepare a file for print?
**Answer:**
1. **Color mode**: CMYK
2. **Resolution**: 300 DPI minimum
3. **Bleeds**: Add 3mm bleed
4. **Margins**: Set safe margins
5. **Soft proof**: Preview print colors
6. **Export**: PDF/X-1a or TIFF
7. **Fonts**: Outline or include

---

### Q83. What is the difference between Save for Web and Export As?
**Answer:**
- **Save for Web (Legacy)**: Older interface, preview multiple formats, optimization controls, file size preview
- **Export As**: Modern interface, simpler, multiple formats, newer feature

**Both work**: Save for Web has more controls, Export As is simpler.

---

### Q84. What file format should you use for logos with transparency?
**Answer:** **PNG-24**:
- Supports full transparency (alpha channel)
- Lossless quality
- Web-compatible
- Sharp edges

**Alternative**: SVG for vector logos (Illustrator), but PNG for raster logos in Photoshop.

---

### Q85. What is the difference between PNG-8 and PNG-24?
**Answer:**
- **PNG-8**: 256 colors max, smaller file, 1-bit transparency (on/off), good for simple graphics
- **PNG-24**: Full color (16.7 million), larger file, smooth transparency, good for photos with transparency

**Use PNG-8** for simple graphics. **Use PNG-24** for photos, complex graphics with transparency.

---

## 🔧 SECTION 9: WORKFLOW & BEST PRACTICES (Questions 86-95)

### Q86. What is a non-destructive workflow and why is it important?
**Answer:** Non-destructive workflow preserves original data:
- Use Adjustment Layers (not Image > Adjustments)
- Use Layer Masks (not Eraser)
- Use Smart Objects (not rasterize)
- Keep original layers
- Can change anything anytime

**Importance**: Flexibility, professional standard, can revise, no quality loss.

---

### Q87. How do you organize layers in a complex project?
**Answer:**
- **Name all layers**: Descriptive names
- **Use groups**: Organize related layers
- **Color labels**: Visual organization
- **Logical structure**: By section, type, function
- **Lock finished layers**: Protect work

**Example**: Header Group > Logo, Navigation, Search. Content Group > Images, Text, etc.

---

### Q88. What are Actions and how would you use them?
**Answer:** Actions are recorded sequences of commands:
- Record steps once, play back anytime
- Batch processing multiple files
- Consistency across projects
- Time-saving automation

**Use for**: Repetitive tasks, batch processing, consistent workflows, standardization.

---

### Q89. What is Batch Processing and when would you use it?
**Answer:** Batch Processing applies action to multiple files:
- **File > Automate > Batch**: Choose action and folder
- Processes all files automatically
- Saves hours of work
- Consistent results

**Use for**: Processing many files, applying same adjustments, resizing, format conversion.

---

### Q90. What keyboard shortcuts are essential for efficiency?
**Answer:** Essential shortcuts:
- **Ctrl+S / Cmd+S**: Save
- **Ctrl+Z / Cmd+Z**: Undo
- **Ctrl+J / Cmd+J**: Duplicate layer
- **Ctrl+T / Cmd+T**: Free Transform
- **Ctrl+D / Cmd+D**: Deselect
- **Ctrl+Shift+N / Cmd+Shift+N**: New layer
- **Ctrl+G / Cmd+G**: Group layers
- **B**: Brush, **V**: Move, **M**: Marquee, **L**: Lasso, **T**: Type
- **Spacebar**: Hand tool (temporary)
- **[ ]**: Brush size, **Ctrl+0**: Fit screen

**Learn these**: Dramatically increases speed.

---

### Q91. How do you optimize Photoshop performance?
**Answer:**
- **Memory**: Allocate 70-80% RAM (Preferences > Performance)
- **History States**: 20-50 (balance undo vs. performance)
- **Cache Levels**: 6-8 for large images
- **Scratch Disk**: Use fastest drive (SSD preferred)
- **GPU**: Enable if available
- **Close unused documents**: Free memory
- **Reduce file size**: Remove unused layers/channels

---

### Q92. What is the 3-2-1 backup rule?
**Answer:** Backup strategy:
- **3 copies**: Of important files
- **2 different media**: Different storage types (hard drive + cloud)
- **1 offsite**: Cloud or remote backup

**Ensures**: Files safe even if one backup fails.

---

### Q93. How do you prepare files for client delivery?
**Answer:**
1. **Check requirements**: All deliverables included
2. **File formats**: Correct formats (PSD for working, PNG/JPG for final)
3. **Organization**: Clean layer structure, named layers
4. **Optimization**: Appropriate file sizes
5. **Documentation**: Brief notes if needed
6. **Quality check**: Review everything
7. **Package**: Include fonts, linked files if needed

---

### Q94. What is the difference between working files and final files?
**Answer:**
- **Working Files (PSD)**: Layered, editable, large, for editing
- **Final Files (PNG/JPG)**: Flattened or optimized, for delivery, smaller, specific format

**Keep both**: Working files for future edits, final files for delivery.

---

### Q95. How do you handle fonts when sharing files?
**Answer:**
- **Option 1**: Outline fonts (Type > Create Outlines) - text becomes shapes, no font needed
- **Option 2**: Include fonts - package fonts with file
- **Option 3**: Use system fonts - common fonts only
- **Option 4**: Document fonts - note which fonts used

**Best Practice**: Outline for final delivery, include fonts for working files.

---

## 🎨 SECTION 10: UI/UX SPECIFIC (Questions 96-100)

### Q96. What are the standard dimensions for common UI elements?
**Answer:**
- **Mobile Screen**: 375 × 812px (iPhone), 360 × 640px (Android)
- **Tablet**: 768 × 1024px (iPad)
- **Desktop**: 1920 × 1080px, 1440 × 900px
- **Web Banner**: 1920 × 600px
- **Social Media**: Instagram 1080 × 1080px, Facebook 1200 × 630px
- **Icons**: 16×16, 24×24, 32×32, 48×48, 64×64, 128×128px

---

### Q97. What is a design system and why is it important?
**Answer:** Design system is collection of reusable components:
- Consistent colors, fonts, spacing
- Reusable UI elements
- Standards and guidelines
- Efficiency and consistency

**Importance**: Consistency, efficiency, scalability, professional appearance, team collaboration.

---

### Q98. How do you design for different screen sizes (responsive design)?
**Answer:**
- **Use Artboards**: Different sizes in one file
- **Design breakpoints**: Mobile, tablet, desktop
- **Consistent design**: Same design, different sizes
- **Test sizes**: Verify at different dimensions
- **Consider constraints**: Touch targets, readability

**Best Practice**: Design mobile-first, then scale up.

---

### Q99. What is the 8px grid system and why use it?
**Answer:** 8px grid system uses 8-pixel increments:
- Consistent spacing (8, 16, 24, 32px, etc.)
- Professional alignment
- Easy calculations
- Industry standard
- Clean appearance

**Use for**: UI design, web design, consistent spacing, professional layouts.

---

### Q100. How do you export assets for development (web/app)?
**Answer:**
1. **Generator**: File > Generate > Image Assets (auto-export)
2. **Or Export As**: File > Export > Export As
3. **Multiple formats**: PNG, JPG, SVG
4. **Multiple sizes**: @1x, @2x, @3x for retina
5. **Naming**: Descriptive, consistent
6. **Organization**: Clear folder structure

**Best Practice**: Use Generator for automatic export, name layers with file extension.

---

## 🎯 FINAL TIPS FOR INTERVIEW

### Before the Interview
- ✅ Review these questions
- ✅ Practice explaining concepts
- ✅ Know keyboard shortcuts
- ✅ Understand workflows
- ✅ Be ready to demonstrate

### During the Interview
- ✅ Listen carefully to questions
- ✅ Think before answering
- ✅ Give complete answers
- ✅ Use examples if possible
- ✅ Be honest if you don't know

### Key Points to Remember
- **Non-destructive workflow** is always preferred
- **Adjustment Layers** over direct adjustments
- **Layer Masks** over erasing
- **Smart Objects** for quality
- **Organization** shows professionalism
- **Best practices** matter

---

**Good luck with your interview! You've got this! 🚀**

*Practice explaining these answers out loud. Understanding is more important than memorization.*

