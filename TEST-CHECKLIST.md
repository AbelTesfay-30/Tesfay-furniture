# Website Testing Checklist

Use this checklist to verify everything works correctly.

## ✅ File Structure Test

- [ ] All HTML files are in root folder
- [ ] style.css is in root folder
- [ ] main.js is in root folder
- [ ] No broken file references

## ✅ Navigation Test

Open index.html and test:

- [ ] Click "Home" - should stay on index.html
- [ ] Click "About" - should open about.html
- [ ] Click "Products" - should open products.html
- [ ] Click "Services" - should open services.html
- [ ] Click "Contact" - should open contact.html
- [ ] All pages load correctly

## ✅ Visual Test

### Home Page (index.html)
- [ ] Hero section shows living room background image
- [ ] 4 category cards show furniture images (Sofas, Beds, Dining, Office)
- [ ] Testimonials section visible
- [ ] Footer displays correctly

### About Page (about.html)
- [ ] Page header shows background image
- [ ] Workshop image displays on right side
- [ ] Mission & Vision cards visible
- [ ] Stats section shows numbers

### Products Page (products.html)
- [ ] All 15 product images load correctly
- [ ] Filter buttons work (All, Living Room, Bedroom, Office, Custom)
- [ ] Products filter when clicking buttons
- [ ] Hover effects work on product cards

### Services Page (services.html)
- [ ] Page header shows background
- [ ] 4 service cards display with icons
- [ ] Process steps show numbered circles
- [ ] CTA section at bottom

### Contact Page (contact.html)
- [ ] Contact form displays
- [ ] Map section shows image
- [ ] Contact information visible
- [ ] Social media buttons present

## ✅ Responsive Test

Resize browser window to test:

- [ ] Desktop view (1200px+) - Full layout
- [ ] Tablet view (768px-1200px) - Adjusted layout
- [ ] Mobile view (<768px) - Hamburger menu appears
- [ ] Hamburger menu opens/closes on mobile
- [ ] All content readable on small screens

## ✅ Interactive Features Test

### Mobile Menu
- [ ] Hamburger icon appears on mobile
- [ ] Menu opens when clicked
- [ ] Menu closes when link clicked
- [ ] Menu closes when hamburger clicked again

### Testimonial Slider (Home page)
- [ ] First testimonial shows on load
- [ ] Previous button works
- [ ] Next button works
- [ ] Auto-slides every 5 seconds

### Product Filter (Products page)
- [ ] "All" shows all products
- [ ] "Living Room" shows only living room products
- [ ] "Bedroom" shows only bedroom products
- [ ] "Office" shows only office products
- [ ] "Custom" shows only custom products
- [ ] Active button highlighted in gold

### Contact Form (Contact page)
- [ ] Name field required
- [ ] Email field required and validates format
- [ ] Message field required
- [ ] Error messages show for invalid input
- [ ] Success modal appears on valid submission
- [ ] Form clears after submission
- [ ] Modal closes when X clicked

### Scroll Features
- [ ] Scroll-to-top button appears after scrolling down
- [ ] Scroll-to-top button works when clicked
- [ ] Smooth scroll animations work
- [ ] Elements fade in as you scroll down

## ✅ Links Test

Test all footer links on every page:

- [ ] Footer "Home" link works
- [ ] Footer "About Us" link works
- [ ] Footer "Products" link works
- [ ] Footer "Services" link works
- [ ] Phone number is clickable (tel: link)
- [ ] Email is clickable (mailto: link)

## ✅ Image Loading Test

- [ ] All images load (requires internet connection)
- [ ] No broken image icons
- [ ] Images scale properly on different screen sizes
- [ ] Hover effects work on images

## ✅ Performance Test

- [ ] Pages load quickly
- [ ] No console errors (press F12 to check)
- [ ] Smooth animations
- [ ] No layout shifts

## ✅ Browser Compatibility Test

Test in different browsers:

- [ ] Google Chrome
- [ ] Mozilla Firefox
- [ ] Microsoft Edge
- [ ] Safari (if on Mac)
- [ ] Mobile browser (if available)

## 🎯 Final Verification

- [ ] Website looks professional
- [ ] All features work as expected
- [ ] No broken links or images
- [ ] Responsive on all devices
- [ ] Ready to deploy/use

---

## If You Find Issues:

1. **Images not loading**: Check internet connection
2. **Styles not working**: Verify style.css is in root folder
3. **JavaScript not working**: Verify main.js is in root folder
4. **Links broken**: Check file names match exactly (case-sensitive)

---

**Testing Complete!** ✅

If all items are checked, your website is fully functional and professional!
