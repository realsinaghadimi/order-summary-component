# 🎨 Frontend Mentor - Order summary card

**A responsive order summary card built with HTML5 and CSS3 as part of the Frontend Mentor newbie challenges.**

---

## 📸 Preview

![Project screenshot](./docs/assets/order-summary-card.png)

## 💡 About

This project is a solution to the [Order summary card challenge](https://www.frontendmentor.io) on Frontend Mentor.

The component presents a checkout-style card with a hero illustration, a heading and short description, the selected plan with a link to change it, and two actions: proceed to payment or cancel the order. A decorative wave background sits behind the card and changes between mobile and desktop.

The goal was to recreate the supplied design while practicing spacing systems, CSS nesting, fluid sizing, and accessible interactive states.

## ✨ Features

- 📱 **Responsive layout:** The card, padding, and background adapt between mobile and desktop screen sizes.
- 🌊 **Responsive background:** Swaps the wave pattern for mobile and desktop using a media query.
- 🧩 **Reusable spacing utility:** A `grid-flow` class with a `data-spacing` attribute controls the gap between stacked elements.
- 🎯 **Interactive states:** Hover and focus styles for the **Change** link, **Proceed to Payment** button, and **Cancel Order** button.
- ⌨️ **Keyboard friendly:** Uses `:focus-visible` alongside `:hover` so keyboard users get the same feedback as mouse users.
- 🧱 **Modern CSS organization:** Uses custom properties, cascade layers, and native CSS nesting to keep styles organized.
- 🔤 **Typography:** Uses Red Hat Display with different weights to separate headings, labels, and body text.

## 🛠️ Built With

- HTML5
- CSS3
- CSS Custom Properties
- CSS Grid
- CSS Nesting
- CSS Media Queries
- CSS Cascade Layers (`@layer`)
- CSS `clamp()`
- Google Fonts — Red Hat Display

## 🚀 Links

- **Live Site:** [Add your live deployment URL](#)
- **Repository:** [Add your repository URL](#)

## 📚 What I Learned

While building this project, I practiced:

- Using `gap` with CSS Grid and a `data-spacing` attribute to create reusable spacing variants.
- Understanding that `gap` applies to every direct child, so one-off spacing (like the 24px before the main button) needs a different approach, such as a margin-based flow with a custom property override.
- Writing native CSS nesting, including `&:hover` and `&:focus-visible`, and remembering that native CSS can't build class names with Sass-style `&--suffix`.
- Using `clamp()` to scale padding and heading size smoothly instead of adding extra media queries.
- Noticing that `line-height` changes the visual gap between elements, so spacing should be compared against the design by eye.
- Organizing CSS with cascade layers (`@layer`) for reset and layout styles.
- Defining reusable design tokens with CSS custom properties for colors, fonts, and weights.
- Pairing hover styles with `:focus-visible` for better keyboard accessibility.

## 🔧 Continued Development

I want to continue improving my frontend development skills by focusing on:

- Adding `prefers-reduced-motion` support for button transitions.
- Improving semantic HTML and accessibility, including color contrast checks and screen reader testing.
- Making CSS more maintainable and easier to scale.
- Adding simple JavaScript behavior, such as a confirmation step for **Cancel Order**.

## 🤝 Feedback

I'm still learning, so feedback is always welcome!

If you notice anything that could be improved in my HTML or CSS, feel free to share your suggestions.

## 🙏 Acknowledgements

- [Frontend Mentor](https://www.frontendmentor.io) for providing the challenge and design resources.
- [MDN Web Docs](https://developer.mozilla.org) for documentation and learning resources.

---

<div align="center">

**Thanks for checking out my solution!** 🚀

Built with ❤️ by [Sina Ghadimi](https://github.com/realsinaghadimi)

</div>
