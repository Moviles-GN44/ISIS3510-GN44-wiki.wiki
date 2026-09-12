# MS6 – UI/UX Design

## 1. Value Proposition

### 1.1 Problem Context

During the previous micro-sprints, the team identified that university
students have difficulty quickly identifying which food option best fits
their available time, budget, location, dietary preferences and current
needs because the relevant information is fragmented or difficult to access.

Research from previous sprints also showed that students often rely on
familiar places, recommendations from friends and social media, and may
avoid exploring other options because of distance, price uncertainty,
waiting times or lack of information.

### 1.2 Selected Solution

The selected solution is a mobile application focused on food options
available on and around the university campus.

The application centralizes these alternatives in an interactive map and
allows students to explore them using information such as:

- Price
- Location
- Distance
- Dietary preferences
- Availability
- Waiting time
- Reviews and ratings

Students can also interact with restaurants through QR codes located at
the establishments in order to access the review functionality.

### 1.3 Value Proposition

**Uniandes Food** is a context-aware campus dining platform designed for university students with limited break times and tight budgets. 

Unlike generic maps and delivery services, our application provides a centralized, student-verified food directory that organizes dining options by walking time from specific campus buildings, real dish prices, verified student ratings, and dietary restrictions. 

By eliminating distance uncertainty, price opacity, and fear of unsafe routes, Uniandes Food empowers students to make fast, reliable, and healthy food decisions within their daily academic schedule, while democratizing digital visibility for local campus food businesses without charging predatory commissions.

---

### 1.4 Differentiation from Existing Solutions

| Dimension | Google Maps / Apple Maps | Delivery Apps (Rappi, Didi Food) | Social Media / Word-of-Mouth (Instagram, WhatsApp) | **Uniandes Food (Our Solution)** |
|---|---|---|---|---|
| **Campus-Specific Context** | Generic city-wide search; does not understand university building boundaries. | Focuses on city delivery; not designed for quick walking breaks between classes. | Highly fragmented across individual accounts and group chats. | **Tailored specifically to the campus perimeter and reference buildings (e.g., RGD, ML, Mario Laserna).** |
| **Pricing & Menu Transparency** | Menus are often outdated, crowd-sourced from years ago, or completely missing. | Inflated dish prices with high delivery fees and service charges. | Photos often lack explicit price tags and portion sizes. | **Real-time, student-reported menus and verified dish pricing with no added fees.** |
| **Time & Proximity Optimization** | Calculates driving/walking to street addresses, not indoor class transitions. | Takes 35–60 minutes for delivery; impossible for 15-minute class breaks. | Requires manual chatting and waiting for friends to reply. | **Filters options by walking duration (<5 min, <10 min) and estimated queue waiting times.** |
| **Social Validation & Safety** | Generic global reviews; vulnerable to fake reviews. | Reviews focused strictly on delivery speed, not student dining experience. | High trust, but very slow and limited to close friends. | **Verified student peer reviews unlocked via physical in-store QR scans and route safety ratings.** |
| **Dietary & Allergen Filtering** | Very limited dietary filters; no cross-contamination or ingredient warnings. | Focuses on commercial combos rather than specific student allergen safety. | Relies on asking restaurant staff directly upon arrival. | **Granular filters for vegetarian, vegan, lactose-free, and specific allergen warnings.** |

---

## 2. UI/UX Design

### 2.1 Colour Palette

<p align="center">
  <img src="https://github.com/user-attachments/assets/aa57b5ce-e6cd-4f5b-856f-d5b0378e4270" alt="Uniandes Food - Colour Palette" width="100%">
</p>

Our colour system was designed using a high-contrast, accessible palette (WCAG AA/AAA compliant) tailored for outdoor mobile visibility across campus:

| Role | Colour Name | HEX Code | Usage in the Interface |
|---|---|---|---|
| **Primary Brand (Hero)** | Uniandes Amber | `#FFAA00` | Main CTA buttons, featured restaurant map pins, active navigation states, and promotion badges. |
| **Primary Dark** | Shadow Grey | `#1E232A` | Top app bar, screen headings, secondary action buttons, and primary high-contrast typography. |
| **Accent / Fresh** | Light Sea Green | `#2EC4B6` | Healthy and vegan filters, QR scan success confirmations, "Open Now" badges, and route lines. |
| **Surface / Light Tint** | Lavender Blush | `#FCEFEF` | Soft card backgrounds, highlight badges, and modal container tints. |
| **Background** | Pure Off-White | `#F8F9FA` | Main screen background to minimize glare under bright outdoor sunlight. |
| **Card Surface** | Pure White | `#FFFFFF` | Restaurant cards, pop-ups, bottom sheets, and form inputs. |

#### Semantic Status & Wait Times (Traffic Light Logic)
To help students with 10–20 minute breaks make split-second decisions:
* 🟢 **Fast (< 5 min wait):** `#22C55E` *(Instant grab-and-go before entering class)*
* 🟡 **Moderate (5–15 min wait):** `#F59E0B` *(Standard meal preparation time)*
* 🔴 **Long Queue (> 15 min wait):** `#EF4444` *(Warning tag to prevent students from being late to class)*

#### Rationale

* **Gastronomic & University Identity:** Warm amber (`#FFAA00`) stimulates appetite and energy while paying subtle homage to the university's institutional colors, creating immediate familiarity.
* **Balanced Contrast:** Pairing `#1E232A` with `#FFFFFF` and `#F8F9FA` guarantees a contrast ratio well above the 4.5:1 WCAG AA threshold for outdoor campus navigation.
* **Instant Cognitive Scanning:** The green accent (`#2EC4B6`) and traffic-light time indicators allow students walking between buildings to assess wait times and opening status in under 2 seconds.

---

### 2.2 Fonts

* **Primary Font (Headings & Titles):** **Plus Jakarta Sans**
* **Secondary Font (Body Text, Menus & Prices):** **Inter**
* **Android Fallback Font:** `Roboto, sans-serif`

#### Typography Hierarchy

| Level | Font | Size (sp) | Weight | Line Height | Usage in UI |
|---|---|---|---|---|---|
| **Display / Screen Title (H1)** | Plus Jakarta Sans | `26 sp` | ExtraBold (800) | `32 sp` | Main screen titles (*"What to eat today?"*). |
| **Section Header (H2)** | Plus Jakarta Sans | `18 sp` | Bold (700) | `24 sp` | List titles (*"3 min away from ML"*). |
| **Card / Restaurant Title (H3)** | Plus Jakarta Sans | `15 sp` | SemiBold (600) | `20 sp` | Restaurant names on cards, dish titles. |
| **Body Text** | Inter | `14 sp` | Regular (400) | `21 sp` | Restaurant descriptions, student reviews. |
| **Price Badges** | Inter | `16–18 sp` | Bold (700) | `20 sp` | Dish prices (`$14,500 COP`) for quick reading. |
| **Caption / Metadata** | Inter | `12 sp` | Regular (400) | `16 sp` | Opening hours, distance in meters, payment tags. |
| **Status Tags** | Inter | `11 sp` | Bold (700) | `14 sp` | Badges: `< 5 MIN`, `VEGAN`, `PROMO`. |
| **Buttons / CTAs** | Plus Jakarta Sans | `14 sp` | SemiBold (600) | `16 sp` | "Apply Filters", "Scan QR Review", "View Menu". |

#### Rationale

* **Exclusion of Serif Fonts:** Serif fonts have small decorative lines at the ends of letters. On mobile screens and under outdoor campus sunlight, these lines blur together, making letters look cramped and causing students to misread characters (such as confusing a `u` with an `a`, or `rn` with `m`). Using pure Sans-Serif guarantees clear and error-free reading.
* **Why Plus Jakarta Sans for Headings?:** It is modern and clean, giving the application a fresh and friendly identity for university students.
* **Why Inter for Body & Prices:** Inter was created specifically for mobile user interfaces. Its open shapes and aligned numbers ensure that prices and distances can be read in a few seconds while walking between classes.

---

### 2.3 Icons and Images

* **Icon Family:** Custom outline set built on a 24 × 24 dp grid.
* **Variants:** **Outline** (default) and **Filled** (active navigation and status tags).
* **Image Formats:** `16:9` hero, `4:3` card thumbnail, `1:1` dish and student review.

#### Icon Style

| Attribute | Specification |
|---|---|
| **Grid** | `24 × 24 dp` with a `20 × 20 dp` live area (2 dp margin on every side). |
| **Stroke** | `2 dp`, uniform. No tapering and no variable weight. |
| **Terminals** | Round caps and round joins. |
| **Corner Radius** | `2 dp` on rectangular forms; `1 dp` on forms below 16 dp. |
| **Optical Balance** | Circular glyphs drawn 1 dp larger than square ones so they read at the same size. |
| **Minimum Touch Target** | `48 × 48 dp`, independent of the drawn size. |

##### Icon Size Scale

Icon size is derived from the type it sits beside, so optical weight stays matched across the interface.

| Icon Size | Paired Type | Usage in UI |
|---|---|---|
| **12 dp** | Inter `11 sp` Bold | Status tags: `< 5 MIN`, `VEGAN`, `PROMO`. |
| **16 dp** | Inter `12 sp` Regular | Caption and metadata rows. |
| **20 dp** | Plus Jakarta Sans `14 sp` SemiBold | Buttons and CTAs. |
| **24 dp** | Inter `12 sp` / Plus Jakarta Sans `15 sp` | Bottom navigation and filters screen. |
| **32 dp** | No label | QR contextual action (floating button). |

##### Colour Rules

Icon contrast is measured against **WCAG 1.4.11**, which requires a minimum of `3:1` for non-text interface components.

| Combination | Ratio | Verdict |
|---|---|---|
| Shadow Grey `#1E232A` glyph on White / Off-White | `15.8:1` | Default for all outline icons. |
| Shadow Grey `#1E232A` glyph on Amber `#FFAA00` fill | `8.3:1` | CTA buttons, active map pins. |
| White glyph on darkened Teal `#12897E` fill | `4.3:1` | Vegan and "Open Now" badges. |

* **Rule:** Amber and Teal are **surface colours, never stroke colours**. When an accent colour must carry an icon, it becomes the container and the glyph is drawn in Shadow Grey or white on top of it.
* **Colour is never the sole carrier of meaning.** The three wait-time states use three distinct silhouettes, so the information survives greyscale, colour-vision deficiency and the screen-reader flow committed to in Quality Scenario 6.
* Every icon ships with a semantic label for the screen reader; decorative marks are excluded from the accessibility tree.

---

#### Main Icons

##### Primary Navigation

The active tab uses the filled variant in Amber over Shadow Grey; the remaining tabs use the outline variant.

| Icon | Name | Purpose |
|---|---|---|
| Folded map | **Map** | Food options on and around campus. |
| Compass | **Explore** | Browsing and comparing with filters. |
| Heart | **Favorites** | Saved restaurants. |
| Person | **Profile** | Preferences and account. |

##### Contextual Action — QR

The navigation structure in §2.5 gives the scanner **two destinations**: Restaurant Detail and Write Review. A single glyph would leave the student unable to predict where they will land, so the two entry points use two glyphs built on the same frame.

| Icon | Name | Purpose | Scenario |
|---|---|---|---|
| QR frame with scan line | **Scan to view** | Opens the restaurant profile. | FS 9 |
| QR frame with star | **Scan to review** | Opens the verified review form. | FS 2, FS 9 |
| QR frame with cross | **Unreadable code** | Explicit failure state. | QS 7 |
| Rosette with check | **Verified review** | Marks a review confirmed by an on-site scan. | FS 9 |

##### Filters and Decision Criteria

The filters screen presents these together as one dense grid, so they are drawn as a single coherent subsystem with constant stroke weight and optical size.

| Icon | Name | Purpose | Scenario |
|---|---|---|---|
| Clock | **Time available** | Time before the next class. | FS 1, FS 3 |
| Walking figure | **Walking distance** | Walking duration to the option. | FS 1, FS 3 |
| Building | **Campus building** | Reference building (RGD, ML) instead of a GPS radius. | FS 3, QS 3 |
| Price tag | **Price range** | Budget filter. | FS 1, FS 3 |
| Bowl | **Food type** | Category of food. | FS 1 |
| Leaf | **Dietary option** | Vegetarian, vegan, gluten-free, lactose-free. | FS 5 |
| Shield with alert | **Allergen warning** | Allergen presence or missing allergen data. | FS 5 |
| Storefront | **Open now** | Current opening status. | FS 6 |
| Card | **Payment method** | Cash, cards, digital wallets. | FS 10 |

##### Wait-Time Status

| Icon | State | Colour | Scenario |
|---|---|---|---|
| Bolt | **Under 5 min** | `#22C55E` | FS 1, FS 7 |
| Hourglass | **5–15 min** | `#F59E0B` | FS 1, FS 7 |
| Two queuing figures | **Over 15 min** | `#EF4444` | FS 7 |

##### Restaurant Detail

| Icon | Name | Purpose | Scenario |
|---|---|---|---|
| List | **Menu** | Dishes and prices. | FS 4 |
| Camera | **Dish photos** | Student and restaurant photography. | FS 4 |
| Speech bubble | **Reviews** | Peer reviews. | FS 4 |
| Star | **Rating** | Aggregate score. | FS 4 |
| Share nodes | **Share** | Native share sheet. | FS 8 |
| Bookmark | **Save** | Add to Favorites. | — |
| Flag | **Report outdated** | Report an incorrect price or opening hour. | FS 10, QS 9 |

##### System States

| Icon | Name | Purpose | Scenario |
|---|---|---|---|
| Cloud with slash | **Cached / offline** | Data shown is cached and may not be current. | QS 1 |
| Crosshair with slash | **GPS unavailable** | Triggers manual building selection. | QS 3 |

---

#### Image Style

Photography is the one visual element the team does not fully control, because part of it is produced by students through the QR review flow. The system therefore constrains images at the point of capture rather than correcting them afterwards.

##### Image Formats

Corner radius always matches the card the image sits in, so photography never introduces a competing shape language.

| Ratio | Usage in UI | Minimum Resolution | Radius |
|---|---|---|---|
| **16:9** | Restaurant hero on the profile screen. | `1600 × 900` | `16 dp` |
| **4:3** | Card thumbnails on Map and Explore. | `800 × 600` | `12 dp` |
| **1:1** | Menu dishes and student review photos. | `1080 × 1080` | `12 dp` |

##### Treatment

* **Natural light.** No filters, no colour grading, no heavy saturation — the photograph must represent the portion the student will actually receive.
* **Framing.** The dish occupies at least 70% of the frame. Wide interior shots are reserved for the hero image.
* **No text burned into images.** Prices, wait times and dietary status live in tags, which keeps them translatable, legible to a screen reader, and updatable without re-shooting a photograph.
* **Scrim.** When text must overlay a photo, a `rgba(30, 35, 42, 0.55)` scrim keeps contrast against white type above `4.5:1`.

##### Student Photography Through the QR Flow

| Step | Rule |
|---|---|
| **Scan** | The QR code confirms the student is physically at the restaurant, tying the photo to a real visit. |
| **Capture** | A `1:1` frame guide is shown in the camera, so the crop is decided before the shot rather than corrected after. |
| **Compress** | Resized to `1080 px` and compressed on device, then queued for background upload (QS 4). |
| **Publish** | Approved photos carry the verified mark. A student photo never replaces the restaurant's hero image; it appears in the review gallery. |

##### When There Is No Image

A missing photograph is a normal state on a campus directory, not an error. Each fallback still carries the information the student came for.

| State | Treatment |
|---|---|
| **No photo yet** | Lavender Blush `#FCEFEF` tint with the food-type glyph. The card keeps its price, distance and wait tag. |
| **Loading from cache** | Neutral grey tint with the offline glyph and the timestamp of the cached data (QS 1). |
| **Allergen data missing** | Flagged explicitly in red rather than left blank. For a student with allergies, the absence of information is itself information (FS 5). |

---

#### Examples / Visual Evidence

**Sheet A — Icon construction, variants, scale and colour rules**

<p align="center">
  <img src="https://github.com/user-attachments/assets/f4fc27fd-7a53-480e-82b2-1fd7bedf2555" alt="Uniandes Food - Icon Construction, Variants, Scale and Colour Rules" width="100%">
</p>

**Sheet B — The complete icon set, grouped by task**

<p align="center">
  <img src="https://github.com/user-attachments/assets/97a7bb15-5b1b-4fd0-973c-6b3ce4124bd0" alt="Uniandes Food - Complete Icon Set" width="100%">
</p>

**Sheet C — Icons in context and the image system**

<p align="center">
  <img src="https://github.com/user-attachments/assets/fdfb24cc-ac4a-4db7-90bb-c681665810fc" alt="Uniandes Food - Icons in Context and Image System" width="100%">
</p>


---

#### Rationale

* **Icons Follow the Typography, Not a Generic Library:** Plus Jakarta Sans is a geometric typeface with open counters and softened terminals. Sharp-cornered, hairline icons would visibly disagree with it. Matching a `2 dp` uniform stroke and round terminals to the weight and geometry of the headings keeps the interface reading as one designed object rather than a UI with a stock icon pack dropped into it.
* **Why Two Variants?:** This corrects a measurable failure, not a stylistic preference. §2.2 sets status tags in Inter `11 sp` Bold, which places the accompanying icon at `12–14 dp`; at that scale a `2 dp` outline stroke closes the interior of the glyph and it degrades into an indistinct mark. The set was tested at 13, 20 and 32 dp, and the filled variant was adopted for every badge-sized use.
* **Why Shape Carries the Wait-Time States:** The three states are the fastest-read element of the product. Distinguishing them only by green, amber and red would fail WCAG 1.4.1 and exclude students with colour-vision deficiency. Giving each state its own silhouette means the tag still works in greyscale, under bright sunlight, and when read aloud by the screen reader committed to in QS 6.


---

### 2.4 UI Prototype

##### Home screen
<img width="300" height="550" alt="image" src="https://github.com/user-attachments/assets/2db88fd8-7e35-4cb9-88b6-71986e039a68" />

##### Exploration screen
<img width="300" height="550" alt="image" src="https://github.com/user-attachments/assets/1f542f1b-0605-404e-a682-7cec7419ed23" />

##### Restaurant detail screen
<img width="300" height="550" alt="image" src="https://github.com/user-attachments/assets/6ffb74d5-117c-47cf-9a59-18705a8622c6" />
<img width="300" height="550" alt="image" src="https://github.com/user-attachments/assets/d603a7e3-dffe-408f-a01c-0f1ddeb0456b" />
<img width="300" height="550" alt="image" src="https://github.com/user-attachments/assets/5eb8cfed-00a1-487e-a4cb-391f592eb804" />

##### Filters screen
<img width="300" height="550" alt="image" src="https://github.com/user-attachments/assets/c0304bb9-11d4-4ded-9b31-3a8d61df54af" />

##### Review / QR flow
<img width="300" height="550" alt="image" src="https://github.com/user-attachments/assets/a3eb2248-405a-4cdb-910c-d8e82de87be3" />

##### Any additional core screens
<img width="270" height="550" alt="image" src="https://github.com/user-attachments/assets/a76d1e66-8ce1-4874-a727-8e4af51a86c0" />
<img width="270" height="550" alt="image" src="https://github.com/user-attachments/assets/d6e36654-5e5d-44c5-abe2-d802658216fa" />
<img width="270" height="550" alt="image" src="https://github.com/user-attachments/assets/f405a1eb-0bb3-40bb-969c-d1414b10ad60" />

##### Prototype link
https://www.figma.com/design/u74H4fcAS1I4EeT1suFhDO/Uniandes-food?node-id=0-1&t=Ifx4RyigyPcT9J2n-1

---

### 2.5 Navigational Patterns

## 2.5 Navigational Patterns

The navigation of the application follows a **hybrid structure that combines flat and hierarchical navigation**.

Flat navigation is used for the main sections of the application, allowing users to move directly between the most important destinations. Hierarchical navigation is used when users select a restaurant or access more detailed information.

### Main Navigation

The main sections of the application are accessible through a bottom navigation bar:

- **Map:** Shows the food options available on and around campus.
- **Explore:** Allows users to discover restaurants and compare alternatives using filters.
- **Favorites:** Gives users quick access to restaurants they have previously saved.
- **Profile:** Contains the user's preferences and account-related information.

The **QR Scanner** is treated as a contextual action rather than a permanent section of the bottom navigation. It allows users to scan a QR code at a restaurant and directly access its information or review flow.

### Navigation Structure
<img width="1448" height="764" alt="flow" src="https://github.com/user-attachments/assets/2f0c4b24-e321-4463-ab96-ed05f818f685" />

The general navigation structure is:

**Map → Filters / Restaurant Detail → Menu & Information / Reviews → Write Review**

**Explore → Filters / Restaurant Detail → Menu & Information / Reviews → Write Review**

**Favorites → Restaurant Detail**

**Profile → Preferences**

**QR Scanner → Restaurant Detail → Write Review**

### Navigation Directions

The application uses three main navigation directions:

**Lateral navigation:**  
Users move between the main sections of the application through the bottom navigation bar:

**Map ↔ Explore ↔ Favorites ↔ Profile**

**Forward navigation:**  
Users move deeper into the application when they select content or perform an action. For example:

**Map → Restaurant Detail → Reviews → Write Review**

or

**Explore → Restaurant Detail → Menu / Information**

**Reverse navigation:**  
Users can return to the previous screen using the standard back navigation of the platform.

For example:

**Write Review → Restaurant Detail → Map**

### Rationale

This navigation structure was selected to keep the most important parts of the application easily accessible while maintaining a clear hierarchy for more detailed information.

The flat navigation allows users to quickly move between the main sections without having to return to a home screen. The hierarchical navigation helps organize restaurant-specific information in progressively deeper screens.

The QR scanner is kept as a contextual action because it supports a specific task rather than representing a main section of the application.

Overall, the structure is intended to keep common tasks short and simple, which is especially important for university students who may have limited time between classes.

