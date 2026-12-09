# Panel Glass Generator

A lightweight, zero-dependency browser tool for generating transparent PNG glass-style panels for desktop presets, wallpapers, and UI mockups.

## Live Demo

Once GitHub Pages is enabled on the `main` branch (`/ (root)`), the generator is available at:

- `https://afh21-21.github.io/Panel_Glass_Generator_The_Flynner-s/`

## Features

- **Custom Dimensions:** Set exact width and height in pixels.
- **Adjustable Styling:** Control corner radius, panel color and opacity, and border color, opacity, and width.
- **Checkerboard Preview:** Inspect transparency clearly before exporting.
- **One-Click PNG Export:** Download a clean, transparent `.png` asset with no build step or external dependencies required.

## Usage

1. Open the GitHub Pages link above `https://afh21-21.github.io/Panel_Glass_Generator_The_Flynner-s/` directly in your browser.
2. Adjust the panel dimensions, colors, opacity, and corner radius using the controls on the left.
3. Click **Download Transparent PNG** to save the generated image.

## Note on Backdrop Blur

Standard `.png` files preserve alpha transparency and borders, while live backdrop blur (`backdrop-filter`) is rendered dynamically by the target application, compositor, or CSS layer where the panel is placed.

## License

This project is licensed under the [MIT License](LICENSE).
