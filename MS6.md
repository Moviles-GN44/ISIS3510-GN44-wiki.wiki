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

⚠️ Icon style

⚠️ Main icons

⚠️ Image style

⚠️ Examples / visual evidence

#### Rationale

⚠️ Icons and images rationale


---

### 2.4 UI Prototype

⚠️ Home screen

⚠️ Map / exploration screen

⚠️ Restaurant detail screen

⚠️ Filters screen

⚠️ Review / QR flow

⚠️ Any additional core screens

⚠️ Prototype images

⚠️ Prototype link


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

#### Rationale

⚠️ Navigation rationale