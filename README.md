# Dithered Gradient Generator

A web-based tool for creating subtle dithered gradient patterns with wave effects. Perfect for creating textured backgrounds, shader-like effects, and artistic gradients.

## Features

- **Color Control**: Choose any two colors for your gradient
- **Gradient Angle**: Rotate the gradient direction (0-360°)
- **Dithering Options**:
  - Adjustable dither strength
  - Configurable dither size/density
  - Uses Bayer matrix ordered dithering for professional results
- **Wave Effects**:
  - Amplitude control for wave height
  - Frequency control for wave count
  - Animated waves with speed control
- **Canvas Size**: Adjustable output dimensions (400-2000px)
- **Export Options**:
  - SVG export (vector format)
  - PNG export (raster format)
- **Randomize**: Generate random combinations instantly

## How to Use

1. Open `index.html` in your web browser
2. Adjust the colors using the color pickers
3. Fine-tune dither settings for desired texture density
4. Add wave effects for dynamic patterns
5. Export your creation as SVG or PNG

## Technical Details

- Built with vanilla JavaScript (no dependencies required)
- Uses HTML5 Canvas for real-time rendering
- Implements 8x8 Bayer matrix for ordered dithering
- SVG export creates vector rectangles for each dithered pixel
- Responsive design with modern UI

## Browser Compatibility

Works in all modern browsers that support:
- HTML5 Canvas
- ES6 JavaScript
- CSS Grid

## Local Development

Simply open `index.html` in your browser. No build process or server required.

