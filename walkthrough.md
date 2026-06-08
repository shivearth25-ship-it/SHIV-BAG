# Shiv Enterprise - B2B Wholesale Catalog Walkthrough

This document guides you through the details of the single-page B2B Wholesale Catalog website created for **Shiv Enterprise**.

---

## Implemented Architecture & Features

1. **Obsidian Luxury Aesthetic & Dual Themes**:
   - Styled with an immersive dark theme matching signature glossy black bags, and a luxury light theme with warm white background and charcoal borders.
   - Features a toggle button on the top-right header allowing instant theme switching with state persistence in LocalStorage.
2. **Product Catalog Grid**:
   - Showcases different sizes and categories of eco-friendly and luxury bags: **Spunbond Non-Woven Bags**, **Heavy-Duty Canvas & Cotton Fabric Bags**, and **Premium Laminated Rope Handle Paper Bags**.
   - Displays clear wholesale details for each product (Material, Thickness, handle styles, gussets).
   - Strict `"Minimum Order Quantity: 500 pcs"` wholesale label displayed under each product card.
   - Prices are completely hidden as requested.
3. **Omnichannel Inquiry Integration (WhatsApp & Email)**:
   - Every product card features side-by-side **WhatsApp** and **Email** enquiry buttons.
   - WhatsApp clicks generate an automated, URL-encoded query targeting the owner's WhatsApp number. The raw phone number is **completely hidden** from public view and text display on the website to prevent spam and scraping, replaced with clean "Chat on WhatsApp" links.
   - Email clicks launch a `mailto:` composition pre-filled with subject headers, product details, sizes, and MOQ inquiries sent to `SHIVEARTH25@GMAIL.COM`.
4. **"About Us" Wholesale History Section**:
   - Explains their wholesale heritage, decade-long experience, custom screen-printing capacities, heavy-duty GSM polymers, and eco-friendly manufacturing metrics.
5. **Brand Logo & Text Integration**:
   - Integrated the user's custom gold tree-and-roots bag logo on a dark background (`logo.png`) into the header and footer, styled as an enlarged circular emblem.
   - Customized the accompanying "SHIV BAG" brand text next to the logo, making it larger (`1.8rem`) and styled in a premium metallic gold color matching the branding.
6. **Refined Centered Hero Layout**:
   - Removed the glossy bag mockup visual box containing the text "SHIV ENTERPRISE LUXURY PACKAGING" as requested.
   - Realigned the entire hero container into a single-column layout, centering the luxury badge, heading, description, and call-to-action buttons.
   - Centered the radial background gradients and ambient golden glow to provide a balanced, highly premium visual frame.
7. **Textured Fabric Collage Background**:
   - Cleaned the user-uploaded fabric collage image by removing the Gemini watermark/sparkle icon from the bottom-right corner.
   - Saved the clean asset as [fabric_collage.png](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/fabric_collage.png).
   - Set this collage as a subtle background texture overlay (`.hero-section::before`) behind the centered hero text, styled with low opacity (`15%` in dark theme, `8%` in light theme) for high text readability and a tactile luxury B2B feel.
8. **Product Photo for Loop Handle Bag**:
   - Cleaned the user-uploaded showroom photo showing a variety of colored loop-handle bags to remove the Gemini watermark/sparkle icon from the bottom-right corner.
   - Saved the clean asset as [loop_handle_bag.png](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/loop_handle_bag.png) inside the project folder.
   - Assigned this image to the *Premium Loop Handle Non-Woven Bag* product in the catalog.
   - Updated the product grid renderer in `app.js` and styling in `style.css` to gracefully support both actual image assets and vector SVG fallbacks with responsive bounding boxes and smooth hover scaling.
9. **Product Photo for Jute Shopping Bag**:
   - Cleaned the user-uploaded photo of the jute shopping bags to remove the Gemini watermark/sparkle icon from the bottom-right corner.
   - Saved the clean asset as [jute_bag.png](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/jute_bag.png) inside the project folder.
   - Assigned this image to the *Eco-Friendly Jute Shopping Bag* product in the catalog.
10. **Product Photo for D-Cut Non-Woven Bag**:
    - Cleaned the user-uploaded photo of the D-Cut non-woven bags to remove the Gemini watermark/sparkle icon from the bottom-right corner.
    - Saved the clean asset as [dcut_bag.png](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/dcut_bag.png) inside the project folder.
    - Assigned this image to the *Standard D-Cut Non-Woven Bag* product in the catalog.
11. **Product Photo for Heavy-Duty Canvas Tote Bag**:
    - Cleaned the user-uploaded photo of the canvas tote bags to remove the Gemini watermark/sparkle icon from the bottom-right corner.
    - Saved the clean asset as [canvas_bag.png](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/canvas_bag.png) inside the project folder.
    - Assigned this image to the *Heavy-Duty Canvas Tote Bag* product in the catalog.
12. **Product Photo for Boutique Cotton Drawstring Bag**:
    - Cleaned the user-uploaded photo of the cotton bags to remove the Gemini watermark/sparkle icon from the bottom-right corner.
    - Saved the clean asset as [cotton_bag.png](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/cotton_bag.png) inside the project folder.
    - Assigned this image to the *Boutique Cotton Drawstring Bag* product in the catalog.
13. **Product Photo for Luxury Rope Handle Paper Bag**:
    - Cropped and zoomed in on the user-uploaded photo of the glossy black paper bag and removed the Gemini watermark/sparkle icon from the bottom-right corner.
    - Saved the clean asset as [luxury_paper_bag.png](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/luxury_paper_bag.png) inside the project folder.
    - Assigned this image to the *Luxury Rope Handle Paper Bag* product in the catalog.
14. **Product Photo for Eco Brown Kraft Paper Bag**:
    - Replaced the initial single brown kraft bag photo with a premium studio shot showing a set of elegant brown and textured off-white paper bags with high-quality rope handles ([kraft_bag.png](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/kraft_bag.png)).
    - Cleaned the image by removing the four-pointed star sparkle watermark from the bottom-right corner before saving it.
    - Assigned this new image to the *Eco Brown Kraft Paper Bag* product in the catalog.
15. **Product Photo for Courier Paper Bag**:
    - Cleaned the user-uploaded photo of the padded brown courier envelopes to remove the Gemini watermark/sparkle icon from the bottom-right corner.
    - Saved the clean asset as [courier_bag.png](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/courier_bag.png) inside the project folder.
    - Assigned this image to the *Courier Paper Bag* product in the catalog.
16. **Hero Header Sizing Refinement**:
    - Swapped the roles and font-sizes of the hero badge and hero title.
    - Made the primary brand statement "👑 Luxury Packaging & Carry Bags" a giant golden headline (`3.8rem` on desktop, `2.6rem` on mobile/tablet).
    - Made the secondary text "Premium Non - Woven & Fabric bag & Paper bags..." a smaller, elegant white subheadline (`2.2rem` on desktop, `1.8rem` on mobile/tablet).
17. **Contact Section Background Collage**:
    - Cleaned the user-uploaded product collage image by removing the Gemini watermark/sparkle icon from the bottom-right corner.
    - Saved the clean asset as [contact_bg.png](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/contact_bg.png) inside the project folder.
    - Integrated this collage as a background texture overlay (`.main-footer::before`) behind the Contact & Footer section.
    - Styled with low opacity (`12%` in dark theme, `6%` in light theme) for high contrast readability while showcasing the complete collection of wholesale carry bags.
18. **Brand Logo Update & Sizing**:
    - Replaced the old logo with the premium red shopping bag vector logo ([logo.png](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/logo.png)).
    - Styled the logo images (`.logo-img` and `.logo-img-footer`) in `style.css` with a solid black circular background (`background-color: #000000; border-radius: 50%`), a thin gold border, and gold hover glow animations. This keeps the logo itself red, but removes the red color from the round container circle, ensuring it integrates cleanly with the site's gold accents and stands out in both dark and light modes.
    - Adjusted the logo size to enhance brand visibility: header logo is set to `68px x 68px` and footer logo to `56px x 56px`.
19. **Branding Theme & Logo Color Update**:
    - Replaced the brand logo with the bright red shopping bag logo featuring a white "S" icon inside ([logo.png](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/logo.png)).
    - Updated the text color of the branding name "SHIV ENTERPRISE" in both the header and footer to match the signature red theme color (`var(--color-red)`) instead of gold ([style.css](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/style.css)).
20. **Instagram Business Profile Link**:
    - Added the Instagram business account handle `@shiv_carry_bag` linked to `https://instagram.com/shiv_carry_bag` in the footer's B2B Wholesale Inquiries section ([index.html](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/index.html)).
21. **Product Photo & Item for Luxury Felt Carry Bag**:
    - Replaced the initial lifestyle street photo of the felt bag with a clean studio product photo ([felt_bag.png](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/felt_bag.png)) showing the grey felt tote bag with leather handles on a solid background.
    - Added the new product item `"Luxury Felt Carry Bag"` to the `"Fabric & Cotton Bags"` category inside the catalog dataset ([app.js](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/app.js)) with complete B2B manufacturing specs.
22. **Fully Visible (Uncropped) Product Photos**:
    - Changed the product card images display rule from `object-fit: cover` (which clips edges) to `object-fit: contain` ([style.css](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/style.css)). This ensures the entire bag photo is fully visible without any parts being cropped.
    - Increased the height of the product image container (`.product-card-illustration`) from `140px` to `180px` to give uncropped photos more space to display clearly.
23. **Product Photo & Item for Luxury Neoprene Tote Bag**:
    - Cleaned the user-uploaded photo of the pink neoprene tote bag to remove the Gemini watermark/sparkle icon from the bottom-right corner.
    - Saved the clean asset as [neoprene_bag.png](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/neoprene_bag.png) inside the project folder.
    - Added a new product item `"Luxury Neoprene Tote Bag"` to the `"Fabric & Cotton Bags"` category inside the catalog dataset ([app.js](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/app.js)) with complete B2B manufacturing specs.
24. **Visual Contact Details Icons**:
    - Converted the plain text contact details list in the footer into structured flex elements with gold circular icons.
    - Added custom SVG icons for WhatsApp, Email, Instagram, Office Location, and Production Capacity to make the B2B contact details section highly visual and premium ([index.html](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/index.html) and [style.css](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/style.css)).

---

## File Directory

The project code is written to: [shiv-bag-catalog](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/)
- [index.html](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/index.html) — Main website structure.
- [style.css](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/style.css) — Custom luxury stylesheet (linear gloss gradients, metallic gold accents, animations).
- [app.js](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/app.js) — Product dataset, configurable WhatsApp variable, and link formatting logic.
- [shiv-bag-catalog.zip](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog.zip) — Pre-packaged ZIP deployment folder containing all code files and clean product images, ready to upload.

---

## How to Verify & Launch

### Step 1: Open the website
Open Windows Explorer, navigate to `C:\Users\Admin\.gemini\antigravity\scratch\shiv-bag-catalog\`, and double-click [index.html](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/index.html) to open the luxury storefront directly in your browser.

### Step 2: Configure your WhatsApp number
1. Open [app.js](file:///C:/Users/Admin/.gemini/antigravity/scratch/shiv-bag-catalog/app.js) in your editor.
2. At the top of the file, the `WHATSAPP_NUMBER` variable is already preconfigured for you:
   ```javascript
   const WHATSAPP_NUMBER = "919429283629";
   ```
3. If you ever need to change your number in the future, just replace `"919429283629"` with your new number including the country code (no spaces, hyphens, or `+` sign) and save the file. All catalog cards and links will dynamically update to route enquiries to your new number.

### Step 3: Test the WhatsApp & Email buttons
1. Scroll down to the **Premium Catalog** section of the website.
2. Click the **WhatsApp** or **Email** button on any product card.
3. Verify that it launches the corresponding chat client or email application with pre-filled enquiry details reflecting that product's specific dimensions, categories, and MOQ info.
