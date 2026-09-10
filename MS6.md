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

⚠️ Final value proposition

### 1.4 Differentiation from Existing Solutions

⚠️ Final differentiation statement
# 1. Value Proposition

## 1.1 Problem Context

During the previous micro-sprints, the team identified that university students
have difficulty quickly identifying which food option best fits their available
time, budget, location, dietary preferences and current needs because the
relevant information is fragmented or difficult to access.

Research from previous sprints also showed that students often rely on familiar
places, recommendations from friends and social media, and may avoid exploring
other options because of distance, price uncertainty, waiting times or lack of
information.


## 1.2 Selected Solution

The selected solution is a mobile application focused on food options available
on and around the university campus.

The application centralizes these alternatives in an interactive map and allows
students to explore them using information such as:

- Price
- Location
- Distance
- Dietary preferences
- Availability
- Waiting time
- Reviews and ratings

Students can also interact with restaurants through QR codes located at the
establishments in order to access the review functionality.


## 1.3 Value Proposition

⚠️ Final value proposition


## 1.4 Differentiation from Existing Solutions

⚠️ Final differentiation statement

---

## 2. UI/UX Design

### 2.1 Colour Palette

⚠️ Colour palette

⚠️ Visual palette / colour swatches

#### Rationale

⚠️ Colour rationale


---

### 2.2 Fonts

⚠️ Primary font

⚠️ Secondary font if needed

⚠️ Typography hierarchy:
- Titles
- Subtitles
- Body text
- Labels / buttons

#### Rationale

⚠️ Font rationale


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