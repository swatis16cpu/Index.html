Sales Insights Dashboard

A responsive, interactive sales dashboard built with plain HTML, CSS, and JavaScript. Filter the data by region and category, search for products, and explore revenue trends through charts and a sortable table. No frameworks or chart libraries are used.


Dashboard screenshot

Add a screenshot of the dashboard to the repository and name it screenshot.png.

Features
Filters: narrow the data by region and category, search products by name, and reset everything with one click.
Key figures: total revenue, units sold, average price, and top product, updated live as filters change.
Monthly revenue chart: a line chart drawn with SVG, with a hover readout for each month.
Revenue by category: bars showing each category's share of the current selection.
Top 5 products: the best sellers by revenue, scaled against the top product.
Sortable product table: click any column heading to sort, with revenue share and half-year (H2 vs H1) growth for each product.
Responsive design: works on phones, tablets, and desktops.
Accessibility: keyboard focus styles, ARIA sort labels, and reduced-motion support.
Dark mode: follows the device's colour scheme automatically.
Tech Stack
Area	Technology
Structure	HTML5 (semantic elements)
Styling	CSS3 (Grid, Flexbox, CSS variables, media queries)
Logic	JavaScript (ES6+, vanilla)
Charts	SVG generated with JavaScript
Fonts	Google Fonts (Bricolage Grotesque, Source Sans 3)
How to Run

No installation is needed.

Clone or download this repository.
Open index.html in any modern browser.

For a better workflow, open the folder in VS Code and use the Live Server extension to refresh the page automatically as you edit.

bash
git clone https://github.com/<your-username>/sales-insights-dashboard.git
cd sales-insights-dashboard
Project Structure
sales-insights-dashboard/
├── index.html      # HTML, CSS, and JavaScript in a single file
├── screenshot.png  # Dashboard preview
└── README.md
How It Works
Data: 12 products across 4 categories, 4 regions, and 12 months create 576 sample records. A seeded random number generator makes the data identical on every visit.
Filtering: the app uses filter() to select the records that match the chosen region, category, and search text.
Aggregation: reduce() calculates totals for revenue and units, and groups records by month, category, and product.
Rendering: a single render() function redraws the key figures, charts, and table every time a filter changes.
Charts: the line chart is built as an SVG string from calculated coordinates, and the bar charts use styled div elements with percentage widths.
About the Data

The data is randomly generated sample data created for demonstration. It does not come from a real company.

What I Learned
Filtering, grouping, and sorting data with JavaScript array methods.
Updating the DOM efficiently when the user interacts with the page.
Drawing charts from scratch with SVG instead of a library.
Building responsive, accessible layouts with CSS Grid and media queries.
Future Improvements
[ ] Load real sales data from a CSV file
[ ] Add a Node.js and Express API with a MySQL database
[ ] Export the filtered table to CSV
[ ] Add a date-range filter
[ ] Add a toggle to rank Top 5 by revenue or units sold
Author

Swati Shinde

GitHub: https://github.com/swatis16cpu
LinkedIn: https://www.linkedin.com/in/swatishinde1622/
