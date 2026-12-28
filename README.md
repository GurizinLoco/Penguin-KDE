# Penguins (KDE Plasma 6 Aurorae Theme)

A custom window decoration theme for **KDE Plasma 6** (Aurorae) featuring the *Penguins of Madagascar* as window buttons, paired with the window background and shadow style from the **Monochrome** theme.

## Requirements
- **KDE Plasma 6** (KWin / Aurorae engine)

## Installation
1. Clone or download this repository.
2. Move the `Pinguins` theme folder into your Aurorae themes directory:
   ```bash
   mkdir -p ~/.local/share/aurorae/themes
   cp -r Pinguins ~/.local/share/aurorae/themes/

Open System Settings > Colors & Themes > Window Decorations.

Select Pinguins and click Apply. (Tip: if KWin caches the previous theme, switch briefly to another theme > Apply and back to Pinguins).

How It Works

    close.svg, maximize.svg, minimize.svg: Custom penguin button graphics.

    decoration.svg: Window frame, rounded corners, and shadow (adapted from Monochrome).

    metadata.desktop: Theme metadata so KDE lists and identifies the decoration.

    Pinguinsrc: Layout and appearance settings (button size/spacing, padding, title alignment, and colors).
