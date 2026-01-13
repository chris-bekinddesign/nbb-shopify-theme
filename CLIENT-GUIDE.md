# Client Editing Guide

This guide explains how to update and customize your Shopify theme without needing a developer.

## Table of Contents

1. [Accessing the Theme Editor](#accessing-the-theme-editor)
2. [Making Changes](#making-changes)
3. [Common Editing Tasks](#common-editing-tasks)
4. [Component Playground](#component-playground)
5. [Best Practices](#best-practices)

## Accessing the Theme Editor

### Step 1: Log in to Shopify Admin
1. Go to: `your-store.myshopify.com/admin`
2. Enter your login credentials

### Step 2: Open Theme Editor
1. In the left sidebar, click **Online Store**
2. Click **Themes**
3. Find your current theme
4. Click **Customize**

You're now in the visual theme editor!

## Making Changes

### Understanding the Interface

The theme editor has three main areas:

1. **Left Sidebar** - Sections, settings, and theme options
2. **Center Preview** - Live preview of your site
3. **Top Bar** - Save, publish, and preview options

### Saving Your Work

**IMPORTANT**: Always save your changes!

- Click **Save** in the top-right corner
- Changes are saved as draft until you publish
- Use **Preview** to see changes before publishing

## Common Editing Tasks

### 1. Changing Colors

**Path**: Theme Settings → Colors

Available color options:
- **Text** - Main text color
- **Background 1** - Primary background
- **Background 2** - Secondary background (sections)
- **Accent 1** - Primary brand color (buttons, links)
- **Accent 2** - Secondary accent color
- **Solid Button Labels** - Button text color

**How to change:**
1. Click on the color swatch
2. Use the color picker or enter hex code
3. See changes instantly in preview
4. Click **Save**

### 2. Updating Fonts

**Path**: Theme Settings → Typography

**Font Options:**
- **Heading Font** - Used for titles (H1, H2, H3, etc.)
- **Body Font** - Used for paragraphs and text
- **Heading Size** - Scale from 100% to 150%
- **Body Size** - Scale from 100% to 130%

**How to change:**
1. Click on font name
2. Browse font library
3. Select a font
4. Adjust size with slider
5. Click **Save**

### 3. Uploading Your Logo

**Path**: Sections → Header

**Steps:**
1. In left sidebar, click **Header** section
2. Find **Logo Image** setting
3. Click **Select image**
4. Upload your logo (PNG or SVG recommended)
5. Adjust **Logo Height** slider (30-100px)
6. Click **Save**

**Logo Tips:**
- Use transparent background (PNG)
- Recommended size: 200-300px wide
- Keep file size under 200KB

### 4. Editing Navigation Menus

**Path**: Online Store → Navigation (not in theme editor)

**Creating a Menu:**
1. Go to **Online Store → Navigation**
2. Click existing menu or **Add menu**
3. Add menu items:
   - **Name**: What visitors see
   - **Link**: Where it goes (page, collection, URL)
4. Drag to reorder
5. Click **Save**

**Connecting Menu to Header:**
1. In theme editor, click **Header** section
2. Find **Menu** setting
3. Select your menu from dropdown
4. Click **Save**

### 5. Adding/Removing Sections

**What are sections?**
Sections are building blocks you can add, remove, and rearrange.

**How to add:**
1. Click **Add section** in left sidebar
2. Choose section type:
   - Hero Banner
   - Text with Image
   - Featured Collection
   - Custom sections (if available)
3. Configure section settings
4. Click **Save**

**How to remove:**
1. Click on section in left sidebar
2. Scroll down
3. Click **Remove section**
4. Confirm removal
5. Click **Save**

**How to reorder:**
1. Hover over section in left sidebar
2. Click and drag the ⋮⋮ icon
3. Drop in new position
4. Click **Save**

### 6. Editing Homepage Content

**Path**: Theme Editor (viewing homepage)

**Common Homepage Sections:**

**Hero Banner:**
- Title - Main headline
- Text - Descriptive text
- Button Label - Button text
- Button Link - Where button goes

**Steps to edit:**
1. Click section in left sidebar
2. Update text fields
3. Change button link
4. Click **Save**

### 7. Managing Footer

**Path**: Sections → Footer

**Footer Blocks:**
The footer uses blocks (sub-sections you can add/remove):

**Available Blocks:**
- **Text Block** - Company info, description
- **Menu** - Links (About, Contact, Policies)
- **Newsletter** - Email signup form

**Adding a Footer Block:**
1. In left sidebar, click **Footer**
2. Click **Add block**
3. Choose block type
4. Fill in content
5. Click **Save**

**Removing a Footer Block:**
1. Click block in left sidebar
2. Click **Remove block**
3. Click **Save**

### 8. Adjusting Layout Settings

**Path**: Theme Settings → Layout

**Settings:**
- **Page Width** - How wide content displays (1200px, 1400px, 1600px)
- **Section Spacing** - Space between sections (0-100px)

**When to adjust:**
- Page Width: Match your design preference
- Section Spacing: Create tighter or airier layouts

### 9. Adding a Favicon

**Path**: Theme Settings → Favicon

**What is a favicon?**
The small icon that appears in browser tabs.

**Steps:**
1. Click **Favicon image**
2. Upload image (32x32px recommended)
3. Use PNG or ICO format
4. Click **Save**

### 10. Editing Product Pages

Product pages pull content from product settings:

1. Go to **Products** in admin
2. Click product to edit
3. Update:
   - Title
   - Description
   - Images
   - Price
   - Variants
4. Click **Save**

Changes appear automatically on product pages.

## Component Playground

### What is it?

The Component Playground is a testing page where you can:
- Preview all UI components
- Test different styles and colors
- See how changes affect design
- Reference component examples

### How to Access

**Option 1: Create Playground Page**
1. Go to **Online Store → Pages**
2. Click **Add page**
3. Title: "Playground" or "Design Testing"
4. In **Template** dropdown, select **page.playground**
5. Click **Save**
6. View page on your store

**Option 2: Direct URL**
Visit: `your-store.myshopify.com/pages/playground`

### How to Use

**Testing Colors:**
1. Open Component Playground page
2. Open Theme Editor
3. Go to Theme Settings → Colors
4. Change colors
5. See updates instantly in playground

**Testing Fonts:**
1. Open Component Playground
2. Go to Theme Settings → Typography
3. Change fonts and sizes
4. Preview all text styles

**Component Sections:**
- **Buttons** - All button styles and states
- **Typography** - Headings and text samples
- **Cards** - Product and content cards
- **Forms** - Input fields and form elements
- **Spacing** - Grid layouts and spacing

### When to Use Playground

- Before making major design changes
- Testing new color schemes
- Previewing font combinations
- Understanding component options
- Training team members

## Best Practices

### Before Making Changes

1. **Preview First** - Use preview mode before publishing
2. **Duplicate Theme** - Backup before major changes
3. **Test on Mobile** - Use mobile preview in editor
4. **Save Frequently** - Don't lose your work

### Image Guidelines

**Product Images:**
- Square format (1:1 ratio)
- At least 2048x2048px
- JPG or PNG format
- Keep file size under 1MB

**Banner Images:**
- Wide format (16:9 ratio)
- At least 1920x1080px
- Optimize before uploading
- Keep file size under 500KB

**Logos:**
- Transparent background (PNG)
- 200-300px wide
- Keep file size under 200KB

### Writing Content

**Headings:**
- Keep short and descriptive
- Use title case
- One H1 per page (automatically set)

**Body Text:**
- Short paragraphs (2-3 sentences)
- Use bullet points for lists
- Avoid jargon

**Buttons:**
- Use action words ("Shop Now", "Learn More")
- Keep labels short (2-3 words)
- Make purpose clear

### Testing Changes

**Before Publishing:**
1. Click **Preview** in top bar
2. Check on desktop view
3. Switch to mobile preview
4. Test all links
5. Review spelling and grammar

**After Publishing:**
1. Visit live site
2. Test on actual mobile device
3. Check all pages
4. Test checkout process

### When to Contact Developer

You can do most changes yourself, but contact developer for:

**Complex Changes:**
- Adding new section types
- Custom functionality
- Third-party integrations
- Advanced styling
- Theme structure changes

**Technical Issues:**
- Site performance problems
- Checkout issues
- App conflicts
- Code errors

## Quick Reference

### Most Common Tasks

| Task | Location | Time |
|------|----------|------|
| Change colors | Theme Settings → Colors | 5 min |
| Update logo | Header section | 2 min |
| Edit menu | Online Store → Navigation | 10 min |
| Add section | Add section button | 5 min |
| Change fonts | Theme Settings → Typography | 5 min |
| Edit footer | Footer section | 10 min |

### Keyboard Shortcuts

- **Ctrl/Cmd + S** - Save changes
- **Ctrl/Cmd + Z** - Undo
- **Ctrl/Cmd + Y** - Redo

### Getting Help

1. **Shopify Help Center**: help.shopify.com
2. **Theme Documentation**: See README.md
3. **Component Examples**: Use playground page
4. **Video Tutorials**: Shopify's YouTube channel
5. **Contact Developer**: For custom changes

## Troubleshooting

### Changes Not Showing

**Solutions:**
1. Click **Save** in theme editor
2. Hard refresh browser (Ctrl+Shift+R)
3. Clear browser cache
4. Check you're viewing correct theme
5. Ensure theme is published

### Theme Editor Slow

**Solutions:**
1. Close unused browser tabs
2. Try different browser
3. Clear browser cache
4. Disable browser extensions
5. Contact Shopify support

### Image Not Uploading

**Solutions:**
1. Check file size (under 20MB)
2. Use JPG or PNG format
3. Optimize image first
4. Try different browser
5. Check internet connection

### Mobile View Issues

**Solutions:**
1. Use actual mobile device to test
2. Check mobile preview in editor
3. Adjust section settings for mobile
4. Contact developer for custom fixes

## Conclusion

You have full control over your theme's design and content without needing to code. Use the Component Playground to test changes safely, and don't hesitate to experiment - you can always undo or restore from backups.

Remember: **Save often, preview before publishing, and test on mobile!**
