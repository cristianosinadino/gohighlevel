# GoHighLevel Calendars — Implementation Guide

**Source:** [GoHighLevel Calendars Tutorial](https://www.youtube.com/watch?v=2WmrNMpGR6U)  
**Feature:** `calendars`  
**Related:** Framework outcome — Appointments Booked (KPI-MAPPING.md)

---

## 1. Step-by-Step Implementation Instructions

### Phase 1: Access Calendar Settings

**UI Path:** Sub-account Dashboard > **Calendars** (sidebar) > **Calendar Settings**

- The main "Calendars" view shows appointments only. Building happens in **Calendar Settings**.
- Calendar Settings has multiple tabs: New Calendar, Groups, Service Menu, Rooms, Equipment, Preferences, Availability, Connections.

---

### Phase 2: Add Team Member (Required First)

**UI Path:** Sub-account > **Settings** > **My Staff** > **Add User**

1. Enter first name, last name, email (phone optional)
2. Click **Next** — set permissions if needed
3. Click **Save**
4. **Note:** GHL auto-creates a default personal calendar for new users. You will create your own calendars separately.
5. Return to Calendar Settings and refresh; the new user appears in team member dropdown.

---

### Phase 3: Create a Calendar

**UI Path:** Calendar Settings > **New Calendar** tab > **Create Calendar**

#### Step 3a: Choose Calendar Type

| Type | Use Case |
|------|----------|
| **Personal booking** | One-on-one with one team member (consultations, client meetings) |
| **Round-robin** | Distributes appointments across team (sales calls, onboarding) |
| **Class booking** | One host, many participants (webinars, trainings) |
| **Collective bookings** | Many hosts, one participant (panel interviews) |
| **Event calendar** | Physical events, no host (conferences, seminars) |
| **Service booking** | Service businesses (spa, salon, repair, consultations) |

**UI Path for Personal:** Create Calendar > **Personal Booking Calendar**

#### Step 3b: Basic Setup

- **Name:** e.g., "Greg's Booking Calendar"
- **Team member:** Select from dropdown (must exist in My Staff)
- **URL:** Leave default or customize
- **Duration:** Meeting length (minutes/hours)
- Click **Advanced Settings** (skip "Save and finish" to configure first)

---

### Phase 4: Advanced Settings

**UI Path:** Calendar Settings > [Calendar] > **Advanced Settings**

#### 4a: Branding & Description
- **Logo/Image:** Upload from computer or Media Storage — use face for 1:1 calendars
- **Description:** Optional
- **Groups:** Assign later (see Phase 8)

#### 4b: Meeting Location
- **UI Path:** Advanced Settings > **Meeting Location**
- Options: Zoom, Google Meet, Phone call, Physical address, Microsoft Teams, Custom
- **Connect first:** Go to **Connections** (Phase 10) to connect Zoom/Google per staff
- Select the desired option once connected

#### 4c: Booking Availability
- **UI Path:** Advanced Settings > **Booking Availability** > **Edit** > **Edit this schedule**
- Toggle days on/off; set open times per day
- Click **Save**

#### 4d: Meeting Timing
- **Look busy:** Toggle on to block % of slots (reduces overbooking)
- **Recurring meeting:** Set frequency and repeat rules
- **Meeting interval:** Time between slots
- **Meeting duration:** Length of appointment
- **Minimum scheduling notice:** How soon they can book (e.g., 24h, 3 days)
- **Date range:** How far in advance they can book
- **Maximum bookings per day**
- **Maximum bookings per slot** (per user)
- **Pre-buffer time / Post-buffer time:** Cushion around meetings

#### Labs (if UI differs)
**UI Path:** Agency View > **Settings** > **Labs** > Sub-account > search "calendars" > **Activate features** if updates not visible

---

### Phase 5: Forms, Payments & Notifications

**UI Path:** Advanced Settings > (next step after timing) **Forms & Payments**

#### Forms
- **Select form:** Pick from Forms or leave default
- **Prepopulate sticky fields:** ON — fills returning contact info
- **Consent checkbox:** ON (compliance)
- **Adding guests:** Toggle if allowing additional attendees
- **Confirmation page:** Default or redirect to custom URL
- **Facebook Pixel ID:** For ad tracking

#### Payments
- **Connect provider:** Settings > Payment processor (Stripe, Square, etc.) if not connected
- **Payment options:** Toggle on > set amount or percentage, deposit/partial options
- **Autoconfirm new meetings:** Toggle as desired

#### Notifications
**UI Path:** **Notifications and additional options**

- **Appointment booked, Status confirmed, Cancellation, Rescheduled, Reminder, Follow-up**
- For each: Click **pencil** > **Enable** for In-app, Email, SMS, WhatsApp
- **Assign contact to team member:** Toggle if desired
- **Allow cancellation:** Toggle (consider off if payments involved)
- **Cancellation links:** Configure as needed
- **Google/Outlook send emails:** Leave ON (better deliverability)

---

### Phase 6: Customizations

**UI Path:** Advanced Settings > **Customizations** tab

- **Calendar cover image:** Upload for top of widget
- **Widget style:** Neo (recommended)
- **Colors, button text:** Edit and use **Preview widget** to verify
- **Reset to default** if needed

---

### Phase 7: Edit, Share, Troubleshoot

**UI Path:** Calendar Settings > [Calendar row] > Actions

- **Edit:** Modify calendar
- **Share:** Copy link, get one-time link, or embed code
- **Delete:** Remove calendar
- **Troubleshoot:** Test and debug calendar

**Embed:** Copy code block — works on any website, not just GHL.

---

### Phase 8: Groups

**UI Path:** Calendar Settings > **Groups** tab > **Add new** (or Create)

- Name the group (e.g., "G1")
- Pick template widget (e.g., "15 widget")
- **Edit group** > Add calendars to the group
- Use to organize multiple calendars

---

### Phase 9: Service Menu

**UI Path:** Calendar Settings > **Service Menu** tab > **Add new service menu**

- Name (e.g., "Hair Salon Services")
- Click **Services** > **Add service** — link service booking calendars
- Arrange order
- **Note:** Requires **Service booking** calendars; displays services with prices

---

### Phase 10: Rooms & Equipment

**UI Path:** Calendar Settings > **Rooms** tab > **Add new room**

- Name, description, total capacity
- Assign to calendar

**UI Path:** Calendar Settings > **Equipment** tab > **Add new equipment**

- For salons (chairs), massage tables, etc.
- Assign tools to calendars/users

---

### Phase 11: Preferences

**UI Path:** Calendar Settings > **Preferences** tab

- **Week start:** Day of week
- **Services / Rooms / Equipment:** Toggle visibility (hide if unused)
- **Language, Timezone**
- **Save preferences**

---

### Phase 12: Availability & Schedules

**UI Path:** Calendar Settings > **Availability** tab

- **Schedules:** Fixed availability applied across calendars
- **Create schedule:** Select user > **New schedule** > Set hours
- Apply one schedule to multiple calendars (no per-calendar edits)

---

### Phase 13: Connections

**UI Path:** Calendar Settings > **Connections** tab

- **Select staff** at top
- **Connections:** Google Calendar, Outlook, iCloud, Calendly — **Connect** per staff
- **Video conferencing:** Zoom — **Connect** per staff
- Each staff member connects their own accounts

---

### Phase 14: Calendar View & Appointment List

**UI Path:** Sub-account > **Calendars** (main view)

- **Calendar view:** See appointments; **New** to add manually (name, title, team member, time)
- **Appointment list view:** List of all appointments

---

### Phase 15: Mobile App

**App:** Lead Connect (iOS/Android) — log in with GHL credentials

**UI Path:** App > **Calendar**

- **+** button > **Schedule appointment** — add on the go
- **Monthly view / Weekly view / List view** — switch as needed
- **Sub-account selector** (top) — switch locations

---

## 2. Feature List Used

| Feature | Location (GHL Path) | Purpose |
|---------|---------------------|---------|
| Calendars | Sub-account > Calendars | Main calendar view |
| Calendar Settings | Calendars > Calendar Settings | Build and configure calendars |
| Create Calendar | Calendar Settings > New Calendar > Create Calendar | Start new calendar |
| My Staff | Settings > My Staff | Add team members for calendars |
| Add User | My Staff > Add User | Create staff/team member |
| Advanced Settings | [Calendar] > Advanced Settings | Logo, location, availability, timing |
| Meeting Location | Advanced Settings | Zoom, Meet, phone, address |
| Booking Availability | Advanced Settings > Edit schedule | Set open hours per day |
| Forms & Payments | Advanced Settings (step) | Form, prepopulate, consent, payments |
| Notifications | Advanced Settings > Notifications | Email, SMS, WhatsApp, in-app |
| Customizations | Advanced Settings > Customizations | Widget style, colors |
| Groups | Calendar Settings > Groups | Group multiple calendars |
| Service Menu | Calendar Settings > Service Menu | List services with prices |
| Rooms | Calendar Settings > Rooms | Assign rooms to calendars |
| Equipment | Calendar Settings > Equipment | Assign equipment |
| Preferences | Calendar Settings > Preferences | Week start, visibility, language |
| Availability / Schedules | Calendar Settings > Availability | Reusable schedules per user |
| Connections | Calendar Settings > Connections | Google, Outlook, Zoom per staff |
| Labs | Agency > Settings > Labs | Enable calendar updates |
| Lead Connect App | Mobile | Calendar on mobile |

---

## 3. Workflow Logic (Trigger → Action)

| Workflow | Trigger | Action(s) |
|----------|---------|-----------|
| **Appointment booked** | Contact books via calendar | Notifications (email, SMS, WhatsApp, in-app); optional contact assignment |
| **Reminder** | Before appointment | Notification sent (if enabled) |
| **Cancellation** | Contact cancels | Cancellation notification |
| **Reschedule** | Contact reschedules | Rescheduled notification |
| **Follow-up** | After appointment | Follow-up notification |
| **Manual appointment** | User adds via Calendar view > New | Appointment created; syncs to external calendars if connected |

*Built-in notifications are configured per calendar in Notifications. For custom logic, use Automations (AUTOMATION-STANDARDS.md).*

---

## 4. Tags, Custom Values, and Pipelines

**Tags:** None explicitly defined in tutorial. Recommended: `appt__status__booked`, `appt__status__confirmed` (if using workflows).  
**Custom values:** Prepopulate sticky fields use existing contact data.  
**Pipelines:** Not covered. Calendar bookings can trigger pipeline/opportunity creation via workflows.

---

## 5. Business Outcomes Promised

| Outcome | Description |
|---------|-------------|
| **Calendar system runs perfectly** | All calendar types, reminders, and integrations work |
| **Appointments booked** | Clients can self-schedule |
| **Reduced no-shows** | Reminders via email, SMS, WhatsApp |
| **Repeat bookings** | Recurring meeting option |
| **Mobile management** | Book and view on Lead Connect app |
| **Payment at booking** | Collect deposit/full payment during scheduling |
| **External calendar sync** | Google, Outlook, iCloud avoid double-booking |
| **Video meetings** | Zoom/Meet auto-create links per booking |

---

## 6. Reusable Snapshot Opportunity

| Snapshot | Contents | Use Case |
|----------|----------|----------|
| **Personal Booking Calendar** | Basic personal calendar config (duration, availability, notifications) | Consultations, 1:1 meetings |
| **Service Booking Calendar** | Service calendar + service menu | Salons, spas, repair services |
| **Round-Robin Calendar** | Round-robin config for team | Sales, onboarding |
| **Calendar + Payment** | Calendar with Stripe/Square payment settings | Paid appointments |
| **Calendar Group** | Group of calendars with shared widget | Multi-service or multi-staff |

**Customization:** Logo, team members, availability, meeting location, form, payment amount, notification templates.
