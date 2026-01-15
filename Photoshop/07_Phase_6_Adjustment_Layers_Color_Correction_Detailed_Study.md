# 📖 Phase 6: Adjustment Layers & Color Correction - Detailed Study Guide
## Master Professional Color Correction and Non-Destructive Image Adjustments

---

## 🎯 INTRODUCTION

Adjustment layers are the foundation of professional color correction and image editing in Photoshop. They allow you to make color and tonal adjustments non-destructively, giving you complete control and flexibility.

**Why Master Adjustment Layers:**
- 🛡️ **Non-Destructive**: Edit or remove adjustments anytime
- 🎨 **Professional Quality**: Industry-standard color correction
- ⚡ **Flexibility**: Adjust settings anytime
- 🔧 **Selective**: Apply to specific areas with masks
- 💡 **Reusable**: Copy and reuse adjustments

**What You'll Learn:**
- All adjustment layer types
- Color correction workflows
- Tonal adjustments (Levels, Curves)
- Color adjustments (Hue/Saturation, Color Balance)
- Professional techniques
- Real-world workflows

---

## 📚 SECTION 1: UNDERSTANDING ADJUSTMENT LAYERS

### What Are Adjustment Layers?

#### Concept
**Adjustment layers** are special layers that apply color and tonal adjustments to layers below them without permanently changing the original image data.

#### Key Characteristics
- **Non-destructive**: Can edit or delete anytime
- **Affects layers below**: Adjusts visible result
- **Has built-in mask**: Can apply selectively
- **Reusable**: Can copy, duplicate, reuse
- **Stackable**: Can use multiple adjustments

---

### Why Use Adjustment Layers?

#### Advantages Over Direct Adjustments

**Direct Adjustments** (Image > Adjustments):
- ❌ **Destructive**: Permanently changes pixels
- ❌ **Cannot undo**: After closing file
- ❌ **No flexibility**: Hard to change later
- ❌ **No selective application**: Affects entire layer

**Adjustment Layers**:
- ✅ **Non-destructive**: Original pixels unchanged
- ✅ **Always editable**: Can modify anytime
- ✅ **Flexible**: Can remove or adjust
- ✅ **Selective**: Use masks for specific areas
- ✅ **Professional**: Industry standard

**Best Practice**: Always use Adjustment Layers, never Image > Adjustments

---

### How Adjustment Layers Work

#### Visual Example
```
Adjustment Layer (Levels)
  ↓ (affects layers below)
Image Layer (Photo)
```

**Result**: Adjustment affects image, but image pixels unchanged

#### Stacking Adjustments
```
Adjustment Layer 3 (Vibrance)
Adjustment Layer 2 (Curves)
Adjustment Layer 1 (Levels)
Image Layer
```

**Result**: All adjustments combine to create final look

---

## 🎨 SECTION 2: CREATING ADJUSTMENT LAYERS

### Method 1: Layers Panel

#### Steps
1. **Open Layers Panel**: Window > Layers (F7)
2. **Click Adjustment Icon**: Half-filled circle at bottom
3. **Choose Adjustment**: From menu
4. **Adjustment Created**: Above selected layer

**Quick Access**: Most common method

---

### Method 2: Adjustments Panel

#### Steps
1. **Open Adjustments Panel**: Window > Adjustments
2. **Click Adjustment Icon**: Choose adjustment
3. **Adjustment Created**: With preset options

**Benefits**: Shows presets, quick access

---

### Method 3: Menu

#### Steps
1. **Layer Menu**: Layer > New Adjustment Layer
2. **Choose Adjustment**: From submenu
3. **Dialog Opens**: Name and options
4. **OK**: Creates adjustment

**Use**: When you need dialog options

---

### Adjustment Layer Properties

#### Properties Panel
When adjustment layer is selected, **Properties Panel** shows:
- **Adjustment Controls**: Sliders, options
- **Mask Controls**: Mask properties
- **Presets**: Saved settings (some adjustments)

#### Accessing Properties
- **Select adjustment layer**: Click layer
- **Properties Panel**: Automatically shows controls
- **Or**: Window > Properties

---

## 📊 SECTION 3: TONAL ADJUSTMENT LAYERS

### Levels Adjustment

#### What It Does
Adjusts shadows, midtones, and highlights using three sliders.

#### Controls

**Input Levels**:
- **Black Slider (Left)**: Sets black point (shadows)
- **Gray Slider (Middle)**: Sets midtone point
- **White Slider (Right)**: Sets white point (highlights)

**Output Levels**:
- **Black Slider**: Sets minimum output (brightens shadows)
- **White Slider**: Sets maximum output (darkens highlights)

**Channel Dropdown**:
- **RGB**: Adjusts all channels together
- **Red, Green, Blue**: Adjust individual channels

#### How to Use

**Basic Correction**:
1. **Create Levels adjustment**
2. **Drag black slider**: To first data in histogram (darkest shadows)
3. **Drag white slider**: To last data in histogram (brightest highlights)
4. **Drag gray slider**: Adjust midtones (left = darker, right = lighter)

**Reading Histogram**:
- **Left side**: Shadows
- **Middle**: Midtones
- **Right side**: Highlights
- **Gaps**: Missing tones (may cause posterization)

#### Use Cases
✅ Basic contrast adjustment  
✅ Setting black and white points  
✅ Brightness/contrast control  
✅ Quick tonal correction  
✅ First step in color correction  

#### Best Practices
✅ Always set black and white points first  
✅ Use histogram as guide  
✅ Adjust midtones for brightness  
✅ Check individual channels for color cast  
✅ Use with masks for selective adjustment  

---

### Curves Adjustment

#### What It Does
Provides precise control over entire tonal range using a curve graph.

#### Controls

**Curve Graph**:
- **X-axis**: Input (original tones)
- **Y-axis**: Output (adjusted tones)
- **Diagonal Line**: Default (no change)
- **Points on Curve**: Control specific tones

**Channel Dropdown**:
- **RGB**: Adjusts all channels
- **Red, Green, Blue**: Adjust individual channels

**Presets**: Common curve shapes

**Auto**: Automatic adjustment

**Options**: Curve display options

#### How to Use

**Basic S-Curve** (Increase Contrast):
1. **Create Curves adjustment**
2. **Add point in shadows**: Drag down slightly
3. **Add point in highlights**: Drag up slightly
4. **Result**: S-curve increases contrast

**Brightening**:
- **Add point in midtones**: Drag up
- **Result**: Brightens image

**Darkening**:
- **Add point in midtones**: Drag down
- **Result**: Darkens image

**Targeted Adjustment Tool**:
- **Click and drag on image**: Adjusts curve at that tone
- **Very intuitive**: See effect as you drag

#### Advanced Techniques

**Point Curve**:
- **Click on curve**: Add control point
- **Drag point**: Adjust that tone
- **Multiple points**: Precise control

**Channel Curves**:
- **Select Red channel**: Adjust red tones
- **Select Green channel**: Adjust green tones
- **Select Blue channel**: Adjust blue tones
- **Use for**: Color correction, creative color grading

**Curve Presets**:
- **Strong Contrast**: High contrast look
- **Increase Contrast**: Moderate contrast
- **Lighter**: Brightens image
- **Darker**: Darkens image
- **And more...**

#### Use Cases
✅ Precise tonal control  
✅ Creative color grading  
✅ Advanced contrast control  
✅ Professional color correction  
✅ Fine-tuning adjustments  

#### Curves vs Levels

| Feature | Levels | Curves |
|---------|--------|--------|
| **Control** | 3 points (shadows, midtones, highlights) | Unlimited points |
| **Precision** | Good | Excellent |
| **Ease of Use** | Easier | More complex |
| **Flexibility** | Limited | Very flexible |
| **Best For** | Quick fixes | Precise control |

**Best Practice**: Use Levels for quick fixes, Curves for precision

---

### Brightness/Contrast Adjustment

#### What It Does
Simple brightness and contrast adjustment.

#### Controls
- **Brightness Slider**: -150 to +150
- **Contrast Slider**: -50 to +100
- **Use Legacy**: Old algorithm (not recommended)

#### How to Use
1. **Create adjustment**
2. **Adjust Brightness**: Lighten or darken
3. **Adjust Contrast**: Increase or decrease contrast
4. **Simple and quick**

#### Use Cases
✅ Quick brightness fixes  
✅ Simple contrast adjustment  
✅ When you need simple control  
✅ Beginners  

#### Limitations
❌ Less control than Levels/Curves  
❌ Can clip highlights/shadows  
❌ Not as professional  

**Best Practice**: Use Levels or Curves for better control

---

### Exposure Adjustment

#### What It Does
Adjusts exposure (brightness) similar to camera exposure.

#### Controls
- **Exposure**: -20.00 to +20.00 (stops)
- **Offset**: Shadows and midtones (-0.5000 to +0.5000)
- **Gamma Correction**: Midtone brightness (9.99 to 0.01)

#### How to Use
1. **Create adjustment**
2. **Adjust Exposure**: Main brightness control
3. **Adjust Offset**: Fine-tune shadows/midtones
4. **Adjust Gamma**: Midtone brightness

#### Use Cases
✅ HDR-like adjustments  
✅ Exposure correction  
✅ Brightness control  
✅ When thinking in exposure stops  

**Note**: More advanced than Brightness/Contrast

---

### Shadows/Highlights Adjustment

#### What It Does
Recovers detail in shadows and highlights separately.

#### Controls

**Shadows**:
- **Amount**: 0-100% (how much to lighten shadows)
- **Tonal Width**: Which shadows to affect
- **Radius**: Size of adjustment area

**Highlights**:
- **Amount**: 0-100% (how much to darken highlights)
- **Tonal Width**: Which highlights to affect
- **Radius**: Size of adjustment area

**Adjustments** (Show More Options):
- **Color Correction**: Saturation in adjusted areas
- **Midtone Contrast**: Contrast in midtones
- **Black Clip / White Clip**: Clipping limits

#### How to Use
1. **Create adjustment**
2. **Adjust Shadows Amount**: Lighten dark areas
3. **Adjust Highlights Amount**: Darken bright areas
4. **Fine-tune**: Use other controls as needed

#### Use Cases
✅ Recover shadow detail  
✅ Recover highlight detail  
✅ HDR-like effects  
✅ Balancing exposure  
✅ High-contrast scenes  

**Best Practice**: Use Show More Options for better control

---

## 🎨 SECTION 4: COLOR ADJUSTMENT LAYERS

### Hue/Saturation Adjustment

#### What It Does
Adjusts hue (color), saturation (intensity), and lightness of colors.

#### Controls

**Master** (All Colors):
- **Hue Slider**: -180 to +180 (shifts all colors)
- **Saturation Slider**: -100 to +100 (intensity)
- **Lightness Slider**: -100 to +100 (brightness)

**Individual Color Ranges**:
- **Reds, Yellows, Greens, Cyans, Blues, Magentas**
- **Each has**: Hue, Saturation, Lightness sliders
- **Range Controls**: Which colors are affected

#### How to Use

**Overall Adjustment**:
1. **Create adjustment**
2. **Master selected**: Adjusts all colors
3. **Adjust Saturation**: Increase/decrease color intensity
4. **Adjust Hue**: Shift all colors
5. **Adjust Lightness**: Brighten/darken

**Selective Color Adjustment**:
1. **Select color range**: Reds, Blues, etc.
2. **Adjust that color only**: Hue, Saturation, Lightness
3. **Fine-tune range**: Drag range sliders

**Colorize**:
- **Check Colorize**: Converts to single color
- **Adjust Hue**: Choose color
- **Adjust Saturation**: Intensity
- **Use for**: Tinting, color effects

#### Use Cases
✅ Color correction  
✅ Selective color adjustment  
✅ Desaturate specific colors  
✅ Colorize images  
✅ Creative color effects  
✅ Saturation control  

#### Best Practices
✅ Use selective ranges for precision  
✅ Adjust saturation carefully (can look unnatural)  
✅ Use masks for selective application  
✅ Check Colorize for tinting effects  

---

### Color Balance Adjustment

#### What It Does
Adjusts color balance in shadows, midtones, and highlights separately.

#### Controls

**Tone Balance**:
- **Shadows**: Adjust colors in dark areas
- **Midtones**: Adjust colors in middle tones
- **Highlights**: Adjust colors in bright areas

**Color Sliders** (for each tone):
- **Cyan ↔ Red**
- **Magenta ↔ Green**
- **Yellow ↔ Blue**

**Preserve Luminosity**:
- **Checked**: Maintains brightness
- **Unchecked**: Can change brightness

#### How to Use

**Color Cast Correction**:
1. **Create adjustment**
2. **Identify cast**: What color is too strong?
3. **Select tone**: Shadows, Midtones, or Highlights
4. **Adjust sliders**: Remove cast (move away from problem color)
5. **Repeat**: For other tones if needed

**Example - Remove Blue Cast**:
- **Select Midtones**
- **Move Yellow/Blue slider**: Toward Yellow
- **Result**: Removes blue cast

#### Use Cases
✅ Color cast correction  
✅ Creative color grading  
✅ Tonal color adjustment  
✅ Balancing colors  
✅ Warm/cool adjustments  

#### Best Practices
✅ Work on each tone separately  
✅ Use Preserve Luminosity (usually)  
✅ Identify cast first, then correct  
✅ Use with masks for selective correction  

---

### Vibrance Adjustment

#### What It Does
Smart saturation that protects skin tones.

#### Controls
- **Vibrance Slider**: -100 to +100
- **Saturation Slider**: -100 to +100

#### Difference from Saturation

**Saturation** (Hue/Saturation):
- Affects all colors equally
- Can oversaturate skin tones
- More aggressive

**Vibrance**:
- Affects less-saturated colors more
- Protects skin tones
- More natural

#### How to Use
1. **Create adjustment**
2. **Adjust Vibrance**: Increase color intensity (smart)
3. **Adjust Saturation**: If needed (affects all colors)

#### Use Cases
✅ Portrait photography  
✅ Natural saturation increase  
✅ When skin tones present  
✅ Landscape photography  
✅ General color enhancement  

**Best Practice**: Use Vibrance instead of Saturation for portraits

---

### Photo Filter Adjustment

#### What It Does
Applies color filter effects (like camera filters).

#### Controls
- **Filter**: Preset filters (Warming, Cooling, etc.)
- **Color**: Custom color
- **Density**: Filter strength (1-100%)
- **Preserve Luminosity**: Maintains brightness

#### Filter Options
- **Warming Filter (85)**: Warm orange
- **Warming Filter (81)**: Warm yellow
- **Cooling Filter (80)**: Cool blue
- **Cooling Filter (82)**: Cool cyan
- **And more...**

#### How to Use
1. **Create adjustment**
2. **Choose filter**: Or custom color
3. **Adjust density**: Strength of effect
4. **Check Preserve Luminosity**: Usually yes

#### Use Cases
✅ Color temperature adjustment  
✅ Creative color effects  
✅ Warming/cooling images  
✅ Tinting effects  
✅ Film look  

---

### Channel Mixer Adjustment

#### What It Does
Mixes color channels to create custom color effects.

#### Controls

**Output Channel**: Which channel to affect (Red, Green, Blue)

**Source Channels**: How much of each channel to use
- **Red, Green, Blue sliders**: -200% to +200%
- **Constant**: Brightness offset (-200 to +200)
- **Monochrome**: Converts to grayscale

#### How to Use

**Color Adjustment**:
1. **Create adjustment**
2. **Select output channel**: Red, Green, or Blue
3. **Adjust source channels**: Mix channels
4. **Result**: Custom color effect

**Black & White Conversion**:
1. **Check Monochrome**
2. **Adjust sliders**: Control how colors convert to grayscale
3. **Result**: Custom black & white

#### Use Cases
✅ Creative color effects  
✅ Custom black & white  
✅ Color channel manipulation  
✅ Advanced color work  
✅ Film emulation  

**Advanced Technique**: Requires understanding of color channels

---

### Color Lookup Adjustment

#### What It Does
Applies color grading presets (LUTs - Look-Up Tables).

#### Controls
- **3DLUT File**: Load custom LUT
- **Abstract**: Abstract color effects
- **Device Link**: Device-specific
- **Layers**: Built-in presets

#### Built-in Presets
- **Film looks**: Various film emulations
- **Color grades**: Creative color effects
- **Tones**: Different tonal looks

#### How to Use
1. **Create adjustment**
2. **Choose preset**: From dropdown
3. **Adjust opacity**: If too strong
4. **Use mask**: For selective application

#### Use Cases
✅ Quick color grading  
✅ Film looks  
✅ Creative color effects  
✅ Consistent color across images  
✅ Professional color grading  

**Best Practice**: Adjust opacity and use masks for subtle effects

---

### Gradient Map Adjustment

#### What It Does
Maps image tones to a gradient.

#### Controls
- **Gradient**: Choose or create gradient
- **Dither**: Smooths gradient
- **Reverse**: Reverses gradient

#### How to Use
1. **Create adjustment**
2. **Choose gradient**: From presets or create custom
3. **Result**: Tones mapped to gradient colors

#### Use Cases
✅ Creative color effects  
✅ Tonal mapping  
✅ Artistic effects  
✅ Dramatic color shifts  
✅ Special effects  

**Common Use**: With blending modes for creative effects

---

### Selective Color Adjustment

#### What It Does
Adjusts specific color ranges precisely.

#### Controls

**Colors**: Choose color to adjust
- **Reds, Yellows, Greens, Cyans, Blues, Magentas**
- **Whites, Neutrals, Blacks**

**For Each Color**:
- **Cyan, Magenta, Yellow, Black sliders**: -100% to +100%

#### How to Use
1. **Create adjustment**
2. **Select color**: Which color to adjust
3. **Adjust sliders**: Cyan, Magenta, Yellow, Black
4. **Result**: Precise color adjustment

#### Use Cases
✅ Precise color correction  
✅ Selective color adjustment  
✅ Professional color work  
✅ Fine color tuning  
✅ Print color correction  

**Best Practice**: Very precise tool, use for fine adjustments

---

## 🖼️ SECTION 5: SPECIAL ADJUSTMENT LAYERS

### Black & White Adjustment

#### What It Does
Converts to grayscale with control over how colors convert.

#### Controls

**Color Sliders**: How each color converts to grayscale
- **Reds, Yellows, Greens, Cyans, Blues, Magentas**
- **Each slider**: -200% to +300%

**Tint**: Adds color tint to grayscale
- **Check Tint**: Enable
- **Hue/Saturation**: Choose tint color

#### How to Use

**Custom Black & White**:
1. **Create adjustment**
2. **Adjust color sliders**: Control conversion
3. **Example**: Increase reds for lighter skin tones
4. **Result**: Custom grayscale conversion

**Tinted Black & White**:
1. **Check Tint**
2. **Adjust Hue**: Choose tint color
3. **Adjust Saturation**: Tint intensity
4. **Result**: Sepia, blue tone, etc.

#### Use Cases
✅ Professional black & white conversion  
✅ Custom grayscale looks  
✅ Tinted black & white  
✅ Portrait black & white  
✅ Artistic effects  

**Best Practice**: Much better than Image > Mode > Grayscale

---

### Threshold Adjustment

#### What It Does
Creates high-contrast black and white (posterized effect).

#### Controls
- **Threshold Level**: 1-255
  - **Lower**: More white
  - **Higher**: More black

#### How to Use
1. **Create adjustment**
2. **Adjust threshold level**: Find balance
3. **Result**: Pure black and white

#### Use Cases
✅ High-contrast effects  
✅ Posterized looks  
✅ Special effects  
✅ Artistic effects  

**Rarely used**: Special effect only

---

### Posterize Adjustment

#### What It Does
Reduces number of color levels (posterization).

#### Controls
- **Levels**: 2-255
  - **Lower**: Fewer colors (more posterized)
  - **Higher**: More colors (less posterized)

#### How to Use
1. **Create adjustment**
2. **Adjust levels**: Number of color levels
3. **Result**: Reduced color palette

#### Use Cases
✅ Artistic effects  
✅ Posterized looks  
✅ Special effects  
✅ Retro looks  

**Rarely used**: Special effect only

---

### Invert Adjustment

#### What It Does
Reverses colors (creates negative).

#### Controls
- **No controls**: Just inverts

#### How to Use
1. **Create adjustment**
2. **Result**: Colors reversed

#### Use Cases
✅ Negative effects  
✅ Special effects  
✅ Inversion effects  

**Rarely used**: Special effect only

---

## 🎯 SECTION 6: ADJUSTMENT LAYER MASKS

### Using Masks with Adjustments

#### Why Mask Adjustments
✅ Apply to specific areas  
✅ Selective color correction  
✅ Local adjustments  
✅ Professional control  

#### How to Mask Adjustments

**Method 1: Paint on Mask**:
1. **Create adjustment**
2. **Select mask**: Click mask thumbnail
3. **Paint black**: Hide adjustment in those areas
4. **Paint white**: Show adjustment in those areas
5. **Paint gray**: Partial adjustment

**Method 2: Load Selection**:
1. **Make selection**: Any method
2. **Create adjustment**: Automatically masked
3. **Refine mask**: Paint if needed

#### Mask Techniques

**Soft Edges**:
- **Soft brush**: For natural blends
- **Feather mask**: In mask properties

**Gradient Masks**:
- **Gradient tool**: On mask
- **Smooth transitions**: Between adjusted/unadjusted areas

**Refine Mask**:
- **Select and Mask**: For complex edges
- **Properties panel**: Feather, density

---

## 🔄 SECTION 7: COLOR CORRECTION WORKFLOW

### Professional Color Correction Process

#### Step 1: Analyze Image
- **Check histogram**: Identify problems
- **Identify issues**: Too dark, too light, color cast, etc.
- **Plan corrections**: What needs fixing?

#### Step 2: Set Black and White Points
- **Use Levels**: Set proper black and white points
- **Check histogram**: Should span full range
- **Result**: Proper contrast foundation

#### Step 3: Adjust Midtones
- **Use Levels or Curves**: Adjust midtones
- **Goal**: Proper brightness
- **Result**: Balanced exposure

#### Step 4: Color Correction
- **Identify color cast**: What color is too strong?
- **Use Color Balance**: Remove cast
- **Or use Curves**: Adjust individual channels
- **Result**: Neutral colors

#### Step 5: Fine-Tune
- **Saturation**: Adjust if needed (use Vibrance)
- **Selective adjustments**: Use masks
- **Final tweaks**: Any remaining issues

#### Step 6: Creative Adjustments (Optional)
- **Color grading**: Creative color effects
- **Tone**: Warm/cool adjustments
- **Style**: Apply look

---

### Common Correction Scenarios

#### Too Dark Image
1. **Levels**: Adjust midtones (gray slider right)
2. **Or Curves**: Lift midtones
3. **Shadows/Highlights**: Recover shadow detail
4. **Result**: Brighter image

#### Too Light Image
1. **Levels**: Adjust midtones (gray slider left)
2. **Or Curves**: Lower midtones
3. **Result**: Darker image

#### Color Cast
1. **Identify cast**: What color is too strong?
2. **Color Balance**: Remove cast
3. **Or Curves**: Adjust problem channel
4. **Result**: Neutral colors

#### Low Contrast
1. **Levels**: Set black and white points
2. **Or Curves**: S-curve for contrast
3. **Result**: Increased contrast

#### Oversaturated
1. **Hue/Saturation**: Reduce saturation
2. **Or Vibrance**: More natural reduction
3. **Result**: Natural colors

#### Undersaturated
1. **Vibrance**: Increase (protects skin)
2. **Or Hue/Saturation**: Increase saturation
3. **Result**: More vibrant colors

---

## 🎨 SECTION 8: CREATIVE COLOR GRADING

### What Is Color Grading?

#### Concept
**Color grading** is the creative process of enhancing or altering color for aesthetic purposes (beyond correction).

#### Difference from Correction
- **Color Correction**: Fixing problems (neutral, accurate)
- **Color Grading**: Creative enhancement (stylized, artistic)

---

### Color Grading Techniques

#### Warm/Cool Grading
**Warm Look**:
- **Color Balance**: Add red/yellow to midtones
- **Photo Filter**: Warming filter
- **Result**: Warm, inviting feel

**Cool Look**:
- **Color Balance**: Add blue/cyan to midtones
- **Photo Filter**: Cooling filter
- **Result**: Cool, calm feel

#### Split Toning
**Technique**:
1. **Highlights**: Warm tone (yellow/orange)
2. **Shadows**: Cool tone (blue/cyan)
3. **Use**: Color Balance or Curves
4. **Result**: Cinematic look

#### Film Looks
**Technique**:
1. **Color Lookup**: Apply film preset
2. **Adjust opacity**: If too strong
3. **Fine-tune**: With other adjustments
4. **Result**: Film emulation

#### High Contrast
**Technique**:
1. **Curves**: Strong S-curve
2. **Or Levels**: Extreme black/white points
3. **Result**: Dramatic contrast

---

## 📝 SECTION 9: BEST PRACTICES

### Adjustment Layer Best Practices

#### ✅ DO:
- Always use Adjustment Layers (not Image > Adjustments)
- Name adjustment layers descriptively
- Use masks for selective application
- Stack multiple adjustments
- Start with Levels/Curves for foundation
- Use appropriate adjustment for task
- Check histogram regularly
- Use Vibrance instead of Saturation for portraits
- Preserve original with Smart Objects
- Group related adjustments

#### ❌ DON'T:
- Don't use direct adjustments (Image > Adjustments)
- Don't over-adjust (subtle is better)
- Don't ignore masks (use for control)
- Don't skip black/white point setting
- Don't oversaturate (looks unnatural)
- Don't forget to check individual channels
- Don't apply adjustments globally always
- Don't ignore color casts
- Don't flatten adjustment layers
- Don't work without histogram

---

### Workflow Best Practices

#### Organization
✅ Name all adjustment layers  
✅ Group related adjustments  
✅ Use color labels  
✅ Organize by correction type  

#### Non-Destructive
✅ Always use Adjustment Layers  
✅ Use masks for selective application  
✅ Keep adjustments editable  
✅ Don't apply/flatten unnecessarily  

#### Quality
✅ Check histogram  
✅ Verify on calibrated monitor  
✅ Use appropriate adjustments  
✅ Don't over-process  

---

## 🎓 SECTION 10: PRACTICE EXERCISES

### Exercise 1: Basic Levels
1. Open image with exposure issues
2. Create Levels adjustment
3. Set black point (drag black slider)
4. Set white point (drag white slider)
5. Adjust midtones (gray slider)
6. Compare before/after

### Exercise 2: Curves Mastery
1. Open image
2. Create Curves adjustment
3. Create S-curve (increase contrast)
4. Try brightening (lift midtones)
5. Try darkening (lower midtones)
6. Use targeted adjustment tool

### Exercise 3: Color Cast Correction
1. Open image with color cast
2. Identify the cast (what color is too strong?)
3. Create Color Balance adjustment
4. Remove cast (move sliders away from problem color)
5. Try Curves method (adjust problem channel)
6. Compare methods

### Exercise 4: Selective Color Adjustment
1. Open image with multiple colors
2. Create Hue/Saturation adjustment
3. Select specific color range (e.g., Blues)
4. Adjust that color only
5. Try different color ranges
6. Use masks for local adjustment

### Exercise 5: Black & White Conversion
1. Open color photo
2. Create Black & White adjustment
3. Adjust color sliders (custom conversion)
4. Try Tint option
5. Compare with Image > Mode > Grayscale
6. See the difference

### Exercise 6: Shadows/Highlights
1. Open high-contrast image
2. Create Shadows/Highlights adjustment
3. Recover shadow detail
4. Recover highlight detail
5. Fine-tune with Show More Options
6. Compare before/after

### Exercise 7: Masked Adjustments
1. Open image
2. Make selection (e.g., sky)
3. Create adjustment (automatically masked)
4. Paint on mask to refine
5. Try soft brush for smooth edges
6. Try gradient mask

### Exercise 8: Color Grading
1. Open image
2. Create Color Balance adjustment
3. Apply warm look (add red/yellow to midtones)
4. Create Color Lookup adjustment
5. Apply film preset
6. Adjust opacity for subtle effect

### Exercise 9: Stacking Adjustments
1. Open image needing multiple corrections
2. Create Levels (set black/white points)
3. Create Color Balance (remove cast)
4. Create Vibrance (enhance colors)
5. Create Curves (fine-tune)
6. See how they work together

### Exercise 10: Professional Workflow
1. Open raw/unprocessed image
2. Analyze histogram and issues
3. Follow professional workflow:
   - Set black/white points (Levels)
   - Adjust midtones (Curves)
   - Remove color cast (Color Balance)
   - Enhance colors (Vibrance)
   - Fine-tune (Curves)
4. Use masks for selective adjustments
5. Compare final result

---

## 🎯 PHASE 6 SUMMARY

### Key Takeaways

1. **Always Use Adjustment Layers**: Never use Image > Adjustments
2. **Start with Foundation**: Levels/Curves for tonal correction
3. **Use Masks**: For selective application
4. **Stack Adjustments**: Multiple adjustments work together
5. **Professional Workflow**: Follow systematic process
6. **Non-Destructive**: Keep everything editable

### Essential Skills Mastered

✅ All adjustment layer types  
✅ Tonal adjustments (Levels, Curves)  
✅ Color adjustments (Hue/Saturation, Color Balance)  
✅ Professional color correction workflow  
✅ Creative color grading  
✅ Masked adjustments  
✅ Stacking adjustments  

### Adjustment Mastery Checklist

- [ ] Create adjustment layers (all methods)
- [ ] Use Levels for tonal correction
- [ ] Use Curves for precise control
- [ ] Remove color casts
- [ ] Adjust saturation (Vibrance vs Saturation)
- [ ] Use Shadows/Highlights
- [ ] Create custom black & white
- [ ] Use masks with adjustments
- [ ] Stack multiple adjustments
- [ ] Follow professional workflow

### Next Steps

Now that you've mastered adjustment layers and color correction, you're ready for:
- **Phase 7**: Essential Tools & Techniques
- **Phase 8**: Advanced Techniques & Workflows
- **Phase 9**: Workflow & Best Practices

---

**Congratulations! You've mastered adjustment layers and professional color correction. This is essential knowledge for any Photoshop professional.**

*Ready for the next phase? Let me know what you'd like to study next!*

