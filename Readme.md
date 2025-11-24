# UX Case Study: Hospital Appointment & Supporting Flows

This project documents multiple UX activities around two example problems:

1. **Booking an appointment in a hospital app**  
2. **Ordering food in a delivery app**  
3. **Information architecture for a university website**

It includes:

- Solution ideation (Crazy 8s / Brainwriting)
- User stories based on personas
- Narrative scenarios
- Flow diagrams (Mermaid)
- Information Architecture + card sorting + sitemap

---

## 1. Solution Ideation  
### Problem: Booking an Appointment in a Hospital App

**Design challenge:**  
Users struggle to quickly find the right doctor and book an appointment without confusion or anxiety.

### Method: Crazy 8s / Brainwriting

> **Crazy 8s:** Generate 8 different ideas in a short time, focusing on breadth, not detail.  
> **Brainwriting:** Write ideas instead of sketching; others can build on them.

Below are **8 low-fidelity idea concepts** (as if they were sketches):

#### Idea 1 – Symptom-based Quick Triage
- **Home screen** shows a big “What’s bothering you?” button.
- User selects from common symptoms (fever, headache, chest pain, etc.).
- App suggests relevant departments and top-rated doctors.
- Shows earliest available time directly on the first result list.

#### Idea 2 – One-Tap Rebook
- For returning users: “Book same doctor again” card on the home screen.
- Shows last 3 doctors and last 3 appointment types.
- One tap → confirm time → payment (if needed).

#### Idea 3 – Smart Department Wizard
- Step 1: “Adult / Child / Senior / Other”
- Step 2: “General concern / Skin / Heart / Eye / etc.”
- Step 3: Shows list of doctors + filters (gender, language, rating).
- Progress indicator reduces anxiety (“Step 2 of 3”).

#### Idea 4 – Calendar-First Flow
- User picks a date first on a monthly calendar.
- App then shows which doctors are available on that date, sorted by earliest slot.
- Color-coded availability (green = many slots, red = few).

#### Idea 5 – Voice-Assisted Booking
- Microphone button: “Book an appointment with a skin doctor tomorrow evening.”
- NLP parses specialty, preferred time.
- Shows suggested doctor + slots to confirm.

#### Idea 6 – Priority & Urgency Slider
- Slider: “How urgent is this?” (Routine / Soon / Urgent).
- Based on urgency, the app suggests:
  - Routine → Regular OP appointments.
  - Soon → Earliest available doctor regardless of rating.
  - Urgent → Directs to emergency info or teleconsultation.

#### Idea 7 – Family Profile Dashboard
- Tab with profiles: “You, Mom, Dad, Child.”
- Quick actions: “Book for Mom” → shows Mom’s usual doctors and conditions.
- Past medical history tags help suggest relevant departments.

#### Idea 8 – Contextual Reminders & Follow-ups
- After each appointment, the app sets a “Follow-up in X days” reminder.
- From reminder notification, user taps “Book Follow-Up” → auto-selects same doctor, same concern, recommended date.

---

## 2. Creating User Stories

### Personas (Summary)

1. **Priya (25, Software Engineer)**  
   - Tech-savvy, busy schedule, prefers evening appointments.  
   - Goal: Book quick appointments for herself with minimal steps.

2. **Ravi (45, Small Business Owner)**  
   - Manages his own and his parents’ health.  
   - Goal: Manage family appointments in one place with clarity.

3. **Anita (60, Retired Teacher)**  
   - Not very tech-savvy, may need larger fonts and clear guidance.  
   - Goal: Confidently book and understand appointment details.

### User Stories

**US1**  
> As **Priya (a busy working professional)**, I want to **find the earliest available doctor for my symptoms**, so that **I can get treated quickly without searching through multiple pages**.

**US2**  
> As **Ravi (a caregiver for my parents)**, I want to **manage multiple family profiles in a single app**, so that **I can easily book and track appointments for each family member**.

**US3**  
> As **Anita (a senior user)**, I want to **see a simple step-by-step booking flow**, so that **I don’t feel confused or overwhelmed while booking appointments**.

**US4**  
> As **a returning patient**, I want to **rebook a previous doctor in one tap**, so that **I can quickly schedule follow-ups without searching again**.

**US5**  
> As **a new user**, I want to **search for a doctor by symptom or specialty**, so that **I can find the right doctor even if I don’t know the exact department name**.

**US6 (extra)**  
> As **any user**, I want to **receive appointment reminders and follow-up suggestions**, so that **I don’t miss important check-ups**.

---

## 3. Creating Scenarios

### Selected User Story: US2  
> As Ravi, I want to manage multiple family profiles in a single app, so that I can easily book and track appointments for each family member.

### Scenario: “Ravi Books an Appointment for His Mother”

**Context & Environment**

- **User:** Ravi, 45, runs a small shop.
- **Device:** Android phone, 4G connection, using the hospital app in the evening after closing his shop.
- **Environment:** At home, somewhat tired, sitting with his mother who complains of joint pain.

**Narrative Scenario**

Ravi closes his shop at 9 PM and comes home. His mother has been complaining about increasing knee pain for a week. She is worried it might get serious. Ravi remembers that the hospital app has a feature to book appointments online.

He opens the app and lands on the **Home screen**. He sees a clear **“Family Profiles”** section with cards: “Ravi”, “Mother”, “Father”. He taps on **“Mother”**. The app shows her basic details and a button: **“Book Appointment for Mother”**.

Ravi taps it. The app asks, **“What is the primary concern?”** with options like “Joint pain”, “Fever”, “Skin issue”, etc. He selects **“Joint pain”**. The app suggests **“Orthopedics”** and lists a few doctors with ratings, distance, and earliest available slots.

Ravi feels relieved that he doesn’t have to guess which department. He picks a doctor with a good rating and an available slot **tomorrow at 6:30 PM**, which fits his schedule. He confirms the appointment. A summary screen appears with:

- Patient: Mother  
- Doctor: Dr. X (Orthopedic)  
- Date & Time: Tomorrow, 6:30 PM  
- Location: Main Hospital, Block B  

Ravi shows the confirmation to his mother. She feels reassured seeing the appointment details clearly written, and Ravi gets an **SMS + in-app reminder** confirmation as well.

**Emotional States**

- **Before:** Worried, slightly stressed, tired.
- **During:** Curious (will this be easy?), relieved by clear family profiles and suggestions.
- **After:** Confident, reassured, sense of control over mother’s health.

---

## 4. Flow Diagrams / Flow Mapping

### Task: Ordering Food via a Delivery App

We’ll create a **task flow** for the primary task:  
> “User orders food from a restaurant and checks out.”

Below is a **Mermaid flowchart** you can render on GitHub.

```mermaid
flowchart TD
    A([Start]) --> B[Open Food Delivery App]
    B --> C[User Logs In / Is Already Logged In]
    C --> D[Browse Restaurants or Search]
    D --> E{Restaurant Selected?}
    E -- No --> D
    E -- Yes --> F[View Restaurant Menu]
    F --> G[Select Items and Add to Cart]
    G --> H{View Cart?}
    H -- No --> F
    H -- Yes --> I[Review Cart Items]
    I --> J{Apply Promo Code?}
    J -- Yes --> K[Enter Promo Code and Validate]
    K --> L{Promo Valid?}
    L -- No --> I
    L -- Yes --> M[Updated Cart Total]
    J -- No --> M[Proceed with Current Total]
    M --> N[Select Delivery Address]
    N --> O[Choose Payment Method]
    O --> P[Confirm Order]
    P --> Q[Order Placed - Show Confirmation Screen]
    Q --> R([End])
