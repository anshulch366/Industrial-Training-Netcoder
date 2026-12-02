HOW TO OPEN
Double-click index.html. Keep styles.css and script.js alongside it.
industrial-training.html (outside this folder) is the same page with CSS and JavaScript embedded.

CONVERSION
Original page sections, copy, responsive CSS, course filtering, modals, sliders, fee calculations and accessible tabs are retained. Blade directives are removed.
The inherited Laravel layout and two included partials were not supplied. The shared site navbar is intentionally omitted so it can be imported separately. A standalone newsletter/footer block is included at the bottom of the page.
Images use https://www.netcoder.in/images/... because original image files were not supplied. Fonts, icons and images need internet; remote image availability is not verified. Replace URLs with local assets for offline use.

LEAD FORM
The hero form collects a student's selected course and contact details, then opens a prefilled WhatsApp enquiry to the Netcoder number already used in this page. The student must press Send in WhatsApp; this static page does not store or automatically deliver submissions. Direct lead capture requires a configured backend endpoint or form service.
The hero form does not offer payment or seat booking. Fee information elsewhere on the page is informational only.
