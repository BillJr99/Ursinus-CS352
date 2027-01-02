---
layout: textbook
permalink: /Tutorials/A11yAudit
title: "CS352: A Worked Accessibility Audit"

info:
  coursenum: CS352
  eyebrow: "Tutorial"
  numbering: false

tags:
  - accessibility
  - wcag
  - wave
---

An audit is only useful if you can repeat it. This tutorial audits one small page from top to bottom: keyboard access, headings, form labels, image text, and color contrast. Every finding gets a fix, and the fixed page is checked again. The page is a made-up club flyer, so nothing here is graded work.

Three files live in [`files/a11y-audit/`](https://github.com/BillJr99/Ursinus-CS352/tree/gh-pages/files/a11y-audit): the page before the fixes, the page after, and the audit script.

## The Page We Audit

Open the [before page](https://www.billmongan.com/Ursinus-CS352/files/a11y-audit/before.html) in a browser. Apart from the poster, which is not included, it looks fine at a glance. Here is the markup:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Robotics Club Fall Showcase</title>
</head>
<body style="background-color: #ffffff; color: #1a1a1a">
  <h1>Robotics Club Fall Showcase</h1>
  <h3>Friday, November 14, 2026 at 6:00 PM</h3>
  <img src="poster.png">
  <p style="color: #999999; background-color: #ffffff">Join us in the science atrium for an evening of student robots, demos, and snacks.</p>
  <div class="ticket" onclick="reserve()">Reserve a seat</div>
  <h2>Bring a guest</h2>
  <form>
    <label>Email address</label>
    <input id="email" name="email" type="email">
    <button type="submit">Send</button>
  </form>
  <p>Questions? <a href="mailto:robotics@example.edu" style="color: #777777; background-color: #ffffff">Email the club</a>.</p>
</body>
</html>
```

## The Audit Script

[`audit.py`](https://github.com/BillJr99/Ursinus-CS352/blob/gh-pages/files/a11y-audit/audit.py) reads one HTML file and prints one line per finding, with the line number and the WCAG rule. It uses only the Python standard library. It checks:

- `lang` and `title`: the page declares its language and has a title.
- `img-alt`: every image has an `alt` attribute.
- `link-text`: every link and button has text, an `aria-label`, or an image `alt`.
- `heading`: one `h1`, and no skipped heading levels.
- `label`: every form field has a label, an `aria-label`, or a `title`.
- `keyboard`: a click handler sits on an element that can receive focus, and no `tabindex` is greater than zero.
- `contrast`: every element that declares a `color` and a `background-color` in its `style` reaches at least 4.5:1.

The contrast check is the part worth reading. It linearizes each channel, weights the three channels, and compares the two luminances:

```python
def luminance(color):
    color = color.lstrip("#")
    if len(color) == 3:
        color = "".join(channel * 2 for channel in color)
    channels = (int(color[i:i + 2], 16) / 255 for i in (0, 2, 4))
    linear = lambda c: c / 12.92 if c <= 0.03928 else ((c + 0.055) / 1.055) ** 2.4
    r, g, b = (linear(channel) for channel in channels)
    return 0.2126 * r + 0.7152 * g + 0.0722 * b

def ratio(foreground, background):
    a, b = luminance(foreground), luminance(background)
    return (max(a, b) + 0.05) / (min(a, b) + 0.05)
```

The keyboard check asks whether the element can receive focus at all. A `div` with an `onclick` is not in the tab order and has no keyboard handler, so the script flags it. A `button` is focusable and fires on Enter and Space, so it passes.

## Run the Audit

Run the script on the before page. The exit status is 1 because the page has findings:

```bash
$ python3 audit.py before.html
before.html:9: [heading] heading level jumps from h1 to h3
before.html:10: [img-alt] image has no alt attribute
before.html:11: [contrast] #999999 on #ffffff is 2.85:1, below 4.5:1
before.html:12: [keyboard] <div> has a click handler but cannot receive focus
before.html:16: [label] input#email has no label
before.html:19: [contrast] #777777 on #ffffff is 4.48:1, below 4.5:1
before.html: 6 finding(s)
$ echo $?
1
```

## What It Found

| Line | Finding | Rule | Fix |
|---|---|---|---|
| 9 | heading jumps from `h1` to `h3` | WCAG 1.3.1 | make the date line an `h2` |
| 10 | image has no alt attribute | WCAG 1.1.1 | add `alt` text that describes the poster |
| 11 | `#999999` on `#ffffff` is 2.85:1 | WCAG 1.4.3 | darken the body text to `#595959` (7.00:1) |
| 12 | `div` with `onclick` cannot receive focus | WCAG 2.1.1 | use a `button`, which is focusable and fires on Enter and Space |
| 16 | `input#email` has no label | WCAG 1.3.1, 3.3.2 | add `for="email"` to the label |
| 19 | `#777777` on `#ffffff` is 4.48:1 | WCAG 1.4.3 | darken the link to `#0e70c2` (5.10:1) |

The label finding is easy to miss by eye. The label and the input are next to each other, but the label has no `for` and does not wrap the input, so a screen reader never announces it.

## The Fixes

Only six lines change. The date becomes an `h2`, the image gets `alt` text, the two colors darken, the `div` becomes a `button`, and the label gets a `for`:

```diff
-  <h3>Friday, November 14, 2026 at 6:00 PM</h3>
-  <img src="poster.png">
-  <p style="color: #999999; background-color: #ffffff">Join us in the science atrium for an evening of student robots, demos, and snacks.</p>
-  <div class="ticket" onclick="reserve()">Reserve a seat</div>
+  <h2>Friday, November 14, 2026 at 6:00 PM</h2>
+  <img src="poster.png" alt="Poster for the Robotics Club Fall Showcase">
+  <p style="color: #595959; background-color: #ffffff">Join us in the science atrium for an evening of student robots, demos, and snacks.</p>
+  <button type="button" onclick="reserve()">Reserve a seat</button>
...
-    <label>Email address</label>
+    <label for="email">Email address</label>
...
-  <p>Questions? <a href="mailto:robotics@example.edu" style="color: #777777; background-color: #ffffff">Email the club</a>.</p>
+  <p>Questions? <a href="mailto:robotics@example.edu" style="color: #0e70c2; background-color: #ffffff">Email the club</a>.</p>
```

Open the [after page](https://www.billmongan.com/Ursinus-CS352/files/a11y-audit/after.html) and tab through it. The `button` is in the tab order, the date reads as a section heading, and the email field announces its label.

## Recheck the Fixed Page

```bash
$ python3 audit.py after.html
after.html: 0 finding(s)
$ echo $?
0
```

The script finds nothing, and the exit status is 0. That is the whole loop: run, read, fix, run again.

## What the Tool Cannot See

The script checks the markup it can parse. It cannot tell whether the `alt` text actually describes the poster, whether the heading order makes sense to a reader, or whether the tab order feels right. It only checks elements that declare both colors inline, so a color set in an external stylesheet is invisible to it. WAVE catches more, and a human still tabs the page and reads the headings. The tool starts the audit; it does not finish it.

## Try It on a Page You Built

1. Pick a page from your service learning lesson and save an unchanged copy as `before.html`.
2. Run `python3 audit.py before.html` and write down every finding with its line number.
3. Fix each finding and save the result as `after.html`.
4. Run `python3 audit.py after.html` and confirm it exits 0.
5. Note one thing the script missed, and say how a person would catch it.
