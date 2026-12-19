# Lead time calculator

A single-page calculator for lead times in weeks.

- **Order By**: order date + N weeks = delivery date
- **Deliver By**: delivery date − N weeks = latest order date
- Lists national public holidays (US, China, Vietnam, Spain, 2025–2032) in the covered dates
- Save named results (stored in this browser) and export them to PDF or Excel

Open `index.html` in a browser, or use the GitHub Pages site. No build step.

Holiday data was generated from the [date-holidays](https://github.com/commenthol/date-holidays) package. It does not include China's make-up workdays, Vietnam's extended Lunar New Year break, or Spain's regional holidays.
