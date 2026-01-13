# NBB Shopify Theme

A custom Shopify theme built with maximum client editability and a component playground for testing designs.

## Features

- **Client-Friendly Editing**: Everything editable through Shopify admin
- **Component Playground**: Test UI components in isolation
- **Schema-Driven Sections**: Flexible page building with blocks
- **Theme Customizer**: Visual editor for colors, fonts, and layout
- **Modern Architecture**: Built on Shopify 2.0 theme standards

## Prerequisites

Before you begin, ensure you have:

1. **Node.js** (v16 or higher) - [Download here](https://nodejs.org/)
2. **Shopify CLI** - Install with: `npm install -g @shopify/cli @shopify/theme`
3. **Shopify Partner Account** - [Sign up here](https://www.shopify.com/partners)
4. **Development Store** - Create one in your Partner dashboard

## Getting Started

### 1. Install Shopify CLI

```bash
npm install -g @shopify/cli @shopify/theme
```

Verify installation:
```bash
shopify version
```

### 2. Connect to Your Store

```bash
shopify theme dev --store=your-store-name.myshopify.com
```

This will:
- Prompt you to log in to your Shopify Partner account
- Upload your theme to a development theme slot
- Start a local development server with hot reload
- Provide a preview URL

### 3. Access Your Theme

After running `shopify theme dev`, you'll see:
- **Local URL**: Preview your theme locally
- **Shopify Admin URL**: Edit in the theme customizer

## Development Workflow

### Running the Development Server

```bash
npm run dev
# or
shopify theme dev
```

This enables:
- Hot reload for instant updates
- Live preview in your browser
- Automatic theme syncing

### Component Playground

The component playground helps you test and preview UI components:

1. Create a page in Shopify admin
2. Select "Component Playground" as the template
3. View the playground at: `your-store.myshopify.com/pages/playground`

The playground includes:
- Button components and states
- Typography samples
- Card layouts
- Form elements
- Spacing and grid examples

### Pushing Changes to Shopify

```bash
npm run push
# or
shopify theme push
```

**Options:**
- `--unpublished` - Push as unpublished theme
- `--theme=THEME_ID` - Push to specific theme

### Pulling Changes from Shopify

If changes are made in the theme editor:

```bash
npm run pull
# or
shopify theme pull
```

## Project Structure

```
NBB Shopify MCP/
├── assets/              # CSS, JS, and static assets
│   ├── base.css        # Base styles and utilities
│   ├── global.js       # JavaScript utilities
│   └── playground.css  # Component playground styles
│
├── config/             # Theme configuration
│   ├── settings_schema.json  # Theme customizer settings
│   └── settings_data.json    # Current theme settings
│
├── layout/
│   └── theme.liquid    # Main layout template
│
├── locales/
│   └── en.default.json # Translation strings
│
├── sections/           # Reusable sections (client can add/remove)
│   ├── header.liquid
│   ├── footer.liquid
│   ├── hero-banner.liquid
│   └── playground-*.liquid  # Playground components
│
├── snippets/           # Reusable code blocks
│   ├── meta-tags.liquid
│   └── icon-*.liquid   # Icon components
│
├── templates/          # Page templates
│   ├── index.json      # Homepage
│   └── page.playground.json  # Component playground
│
└── package.json        # NPM scripts
```

## Client Editing Guide

### Theme Customizer (Visual Editor)

Clients can customize without code:

1. **Colors** - Brand colors, backgrounds, text colors
2. **Typography** - Fonts and sizes for headings and body text
3. **Layout** - Page width and section spacing
4. **Logo** - Upload and adjust logo size

Access: Shopify Admin → Online Store → Themes → Customize

### Sections and Blocks

Sections are drag-and-drop page building blocks:

**Available Sections:**
- Header (with logo and menu)
- Footer (with text, menus, newsletter)
- Hero Banner (title, text, button)
- Component Playground sections

**How to Use:**
1. Click "Add section" in theme editor
2. Choose a section type
3. Configure settings
4. Drag to reorder

### Content Management

**What Clients Can Edit:**
- All text content
- Images and logos
- Navigation menus
- Colors and fonts
- Spacing and layout
- Section visibility and order

**What Requires Developer:**
- Adding new section types
- Custom functionality
- Theme structure changes
- Advanced styling

## Customization

### Adding New Sections

Create a new file in `sections/`:

```liquid
<div class="my-section">
  <h2>{{ section.settings.title }}</h2>
</div>

{% schema %}
{
  "name": "My Section",
  "settings": [
    {
      "type": "text",
      "id": "title",
      "label": "Title"
    }
  ],
  "presets": [
    {
      "name": "My Section"
    }
  ]
}
{% endschema %}
```

### Modifying Theme Settings

Edit `config/settings_schema.json` to add new theme-wide settings.

### Adding Custom Styles

Add CSS to `assets/base.css` or create new CSS files and link them in sections.

## Best Practices

### For Developers

1. **Use Sections**: Always create sections instead of hardcoding content
2. **Schema Settings**: Make everything configurable through settings
3. **Mobile-First**: Design for mobile, enhance for desktop
4. **Performance**: Optimize images, minimize JavaScript
5. **Accessibility**: Use semantic HTML and ARIA labels

### For Clients

1. **Test Changes**: Use theme preview before publishing
2. **Backup Themes**: Duplicate theme before major changes
3. **Use Playground**: Test components before adding to live pages
4. **Image Sizes**: Upload appropriately sized images
5. **Ask Before Coding**: Most changes don't need custom code

## Troubleshooting

### Theme CLI Not Working

```bash
# Reinstall Shopify CLI
npm uninstall -g @shopify/cli @shopify/theme
npm install -g @shopify/cli @shopify/theme

# Clear cache
shopify theme logout
shopify theme dev
```

### Changes Not Showing

1. Hard refresh browser (Ctrl+Shift+R / Cmd+Shift+R)
2. Check if development server is running
3. Verify you're viewing the correct theme

### Hot Reload Not Working

- Restart development server
- Check file syntax for errors
- Ensure files are in correct directories

## Resources

- [Shopify Theme Documentation](https://shopify.dev/themes)
- [Liquid Reference](https://shopify.dev/api/liquid)
- [Theme Architecture](https://shopify.dev/themes/architecture)
- [Shopify CLI Reference](https://shopify.dev/themes/tools/cli)

## Support

For questions or issues:
1. Check Shopify's official documentation
2. Review the component playground for examples
3. Contact your developer for custom modifications

## License

MIT License - Customize and use as needed for your projects.
