# Russian-English Keyboard Transliterator

A simple web application that converts text between Russian (йцукен) and English (qwerty) keyboard layouts. This tool is particularly useful when you accidentally type text in the wrong keyboard layout or need to convert text between the two layouts.

# Features

- Bidirectional Conversion: Convert from Russian layout to English and vice versa
- Real-time Results: Instant conversion with clear output display
- User-Friendly Interface: Clean and intuitive design
- Complete Character Mapping: Supports all letters, including uppercase and special characters
- No Installation Required: Runs directly in your web browser

# How to Use

## Converting Russian Text to English Layout

1. Locate the "Russian Text" section at the top of the page
2. Enter or paste your text that was typed using Russian keyboard layout (йцукен)
   - Example: руддщ (which represents "hello" in Russian layout)
3. Click the "To English" button
4. View the result in the "Result" section at the bottom
   - Example result: hello

## Converting English Text to Russian Layout

1. Locate the "English Text" section in the middle of the page
2. Enter or paste your text that was typed using English keyboard layout (qwerty)
  - Example: ghbdtn (which represents "привет" in English layout)
3. Click the "To Russian" button
4. View the result in the " "Result" section at the bottom
   - Example result: привет

## Common Use Cases

- Accidental wrong layout typing: When you forget to switch keyboard layouts and type Russian text in English layout or vice versa
- Password recovery: When you set a password in one layout but try to enter it in another
- Text normalization: Converting text to the correct layout for processing or display
- Language learning: Understanding keyboard layout differences

# Examples

## Russian to English Conversion

- Input (Russian layout): `руддщ цукещкф`
- Output (English layout): `hello everyone`

## English to Russian Conversion

- Input (English layout): `ghbdtn rfr ltkf`
- Output (Russian layout): `привет как дела`

## Technical Details

- File Format: Single HTML file containing all HTML, CSS, and JavaScript
- Browser Compatibility: Works in all modern web browsers
- No Dependencies: Pure vanilla JavaScript - no libraries or frameworks required
- Character Mapping: Complete mapping between йцукен and qwerty layouts including:
  - Lowercase letters (a-z)
  - Uppercase letters (A-Z)
  - Special characters and symbols

# Keyboard Layout Reference

Russian (`йцукен`) Layout:

```text
й ц у к е н г ш щ з х ъ
ф ы в а п р о л д ж э
я ч с м и т ь б ю ё
```

English (`qwerty`) Layout:

```text
q w e r t y u i o p [ ]
a s d f g h j k l ; '
z x c v b n m , . `
```

# Installation

No installation required! Simply:

1. Save the HTML file to your computer
2. Open the file in any web browser
3. Start converting text

# Support

This tool handles:

✅ All Russian and English letters

✅ Uppercase and lowercase characters

✅ Basic punctuation and symbols

✅ Mixed content (preserves unconvertible characters)

The application will preserve any characters that don't have a direct mapping between layouts, such as numbers and most symbols.

# License

This is a free tool for personal use. Feel free to modify and distribute as needed.