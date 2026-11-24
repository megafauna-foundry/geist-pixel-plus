# Geist Pixel Plus

![Geist Pixel Plus specimen](images/specimen.png)

Geist Pixel Plus extends [Geist Pixel](https://github.com/vercel/geist-font) with a matching italic. The Regular carries the upstream Geist Pixel design; the Italic is new.

## Styles

| Style   | File                                | Weight | Italic angle |
|---------|-------------------------------------|--------|--------------|
| Regular | `fonts/otf/GeistPixelPlus-Regular.otf` | 400    | 0°           |
| Italic  | `fonts/otf/GeistPixelPlus-Italic.otf`  | 400    | −12°         |

Both fonts share one family name, **Geist Pixel Plus**, so apps pair them as Regular and Italic automatically.

## Install

Download the `.otf` files from `fonts/otf/` and open them to install, or use them on the web:

```css
@font-face {
  font-family: "Geist Pixel Plus";
  src: url("GeistPixelPlus-Regular.otf") format("opentype");
  font-weight: 400;
  font-style: normal;
}
@font-face {
  font-family: "Geist Pixel Plus";
  src: url("GeistPixelPlus-Italic.otf") format("opentype");
  font-weight: 400;
  font-style: italic;
}
```

## Credits

- **Geist Pixel**: Vercel, Basement Studio and Andrés Briganti, from the [Geist font project](https://github.com/vercel/geist-font).
- **Italic**: Emily Iles, [Megafauna Foundry](https://megafaunafoundry.com).

Geist Pixel Plus is an independent derivative. It is not made, endorsed or supported by Vercel or the Geist Project Authors.

## License

Licensed under the [SIL Open Font License, Version 1.1](OFL.txt), the same license as the upstream Geist fonts. You can use, modify and redistribute it, including commercially, but you can't sell the font files on their own. Any derivative has to stay under the OFL.
