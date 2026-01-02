# Karem Arabic Presentation

> A Claude Code skill for generating stunning, animated HTML presentations with full Arabic (RTL) support and bilingual capabilities.

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/karem/karem-arabic-presentation)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Plugin-purple.svg)](https://claude.ai/code)

## Overview

Transform any content (markdown, text, documents, research) into beautiful, professional single-file HTML presentations. Perfect for Arabic-speaking professionals, educators, and businesses who need stunning visual presentations with:

- **Full RTL (Right-to-Left) Support** - Native Arabic text rendering
- **Bilingual Handling** - Seamlessly mix Arabic and English technical terms
- **Zero Dependencies** - Single HTML file output, works offline
- **Professional Animations** - Smooth transitions, floating elements, animated counters

## Features

### Language Support
- **Arabic-First Design**: RTL layout with `lang="ar"` and `dir="rtl"`
- **Inline English Terms**: Technical terms like AI, API, ChatGPT wrapped in `<span class="en">`
- **Mixed Typography**: Tajawal font for Arabic, Outfit for English (Google Fonts)
- **Western Numerals**: Uses 1, 2, 3 for universal readability

### Visual Design
- **Dark Professional Theme**: Deep navy background with gradient accents
- **Color Palette**:
  - Primary: Deep Navy `#0a0e1a`
  - Cyan Accent: `#06b6d4`
  - Violet Accent: `#8b5cf6`
  - Amber: `#f59e0b`
  - Rose: `#f43f5e`
  - Emerald: `#10b981`
- **Glassmorphism Effects**: Frosted glass cards with backdrop blur
- **Floating Orbs**: Animated background elements with blur effects
- **SVG Icon Library**: 15+ inline SVG icons for all presentation needs

### Layout Components
- **Timeline Layout**: Problem/Solution slides with horizontal flow
- **Carousel Component**: Interactive slider for courses/products with auto-advance
- **Card Grids**: Responsive glassmorphism cards
- **SWOT Analysis**: Four-quadrant analysis template
- **Statistics Displays**: Animated number counters

### Navigation & Interaction
- **Keyboard Navigation**:
  | Key | Action |
  |-----|--------|
  | Arrow Down/Space/PageDown | Next slide |
  | Arrow Up/PageUp | Previous slide |
  | Home | First slide |
  | End | Last slide |
  | 1-9 | Jump to slide |
  | F | Toggle fullscreen |
- **Navigation Dots**: Left-side dots (RTL) with Arabic labels on hover
- **Progress Bar**: Top progress indicator
- **Scroll Snap**: Smooth slide-to-slide transitions

### Responsive Design
- **CSS `clamp()` Scaling**: Dynamic sizing with vh/vw units
- **Height-Based Media Queries**: Adapts to screen height
- **Mobile Friendly**: Works on all screen sizes

## Installation

### From Claude Code CLI

```bash
claude plugin install karem-arabic-presentation@karem-plugins
```

### Manual Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/karem-arabic-presentation.git
   ```

2. Add to Claude Code:
   ```bash
   claude plugin add ./karem-arabic-presentation
   ```

## Usage

### Basic Command

```
/presentation [your content or file path]
```

### Examples

**Convert a Markdown file:**
```
/presentation D:\projects\business-plan.md
```

**Create from inline content:**
```
/presentation

# My Project

## Vision
To become the leading platform...

## Products
- Product 1
- Product 2
```

**Include images:**
```
/presentation business-plan.md logo.png background.jpg
```

The skill generates an `embed_images.py` script to convert images to base64 for single-file output.

## Slide Templates

The skill includes Arabic templates for common presentation slides:

| Slide Type | Arabic Name | Description |
|------------|-------------|-------------|
| Title | العنوان | Hero slide with logo, title, and key statistic |
| Vision & Mission | الرؤية والرسالة | Two-card layout for company vision and mission |
| Problem & Solution | المشكلة والحل | Timeline layout with problem-arrow-solution flow |
| Key Metrics | الأرقام الرئيسية | Animated counter statistics grid |
| Products/Courses | المنتجات/الدورات | Interactive carousel component |
| SWOT Analysis | تحليل SWOT | Four-quadrant strengths/weaknesses/opportunities/threats |
| Conclusion | الختام | Summary slide with logo and final message |

## Content Guidelines

### Auto-Split Rules
The skill automatically splits content when it exceeds optimal limits:
- **Cards**: Maximum 6 per slide (creates continuation slides)
- **Statistics**: Maximum 5 items per row
- **List Items**: Maximum 6 per slide
- **Tables**: Maximum 6 rows (converts to cards or splits)

### Image Handling
- **Logo**: Displayed on title and conclusion slides only
- **Placeholders**: Use `{{IMAGE_logo}}` syntax
- **Embedding**: Generated Python script converts to base64

## File Structure

```
karem-arabic-presentation/
├── .claude-plugin/
│   ├── plugin.json          # Plugin metadata
│   └── marketplace.json     # Marketplace listing info
├── skills/
│   └── presentation/
│       └── SKILL.md         # Complete skill definition
├── README.md                # This file
└── LICENSE                  # MIT License
```

## Technical Details

### CSS Architecture
- CSS Custom Properties for theming
- `clamp()` functions for responsive sizing
- Height-based media queries for screen adaptation
- Scroll-snap for slide transitions

### JavaScript Features
- Intersection Observer for scroll-triggered animations
- Counter animation function for statistics
- Carousel with auto-advance
- Full keyboard event handling
- Navigation state management

### Performance
- Single file output (no external dependencies except Google Fonts CDN)
- Optimized animations using CSS transforms
- Lazy animation triggering via Intersection Observer

## Examples

### Generated Output

The skill generates presentations like this:

```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>اسم العرض التقديمي</title>
    <!-- Embedded CSS -->
</head>
<body>
    <!-- Slides with full RTL support -->
    <!-- Embedded JavaScript for interactivity -->
</body>
</html>
```

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Author

**Karem** - Creator and maintainer

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Claude Code team for the plugin architecture
- Google Fonts for Tajawal and Outfit fonts
- The RTL web development community

---

Made with love for the Arabic-speaking community
