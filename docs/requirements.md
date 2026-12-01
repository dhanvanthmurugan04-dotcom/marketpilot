# MarketPilot – Initial Requirements

These requirements are a starting point. They must be reviewed after speaking with potential users.

## 1. User Roles
For the first prototype:
- **Owner / marketer:** manages clients, campaigns, content, leads, and reports.

More roles can be added if research shows they are necessary.

## 2. Functional Requirements

### Client Management
- Add a client with a name and basic contact details.
- View a list of clients.
- View and edit a client's details.
- Associate campaigns and leads with a client.

### Campaign Management
- Create a campaign for a client.
- Enter campaign name, objective, channel, start date, end date, budget, and status.
- View and update campaign details.
- Record basic results such as reach, clicks, enquiries, and spend.

### Content Planning
- Add a planned content item.
- Record its client, platform, content type, caption or topic, planned date, and status.
- View content items in a list or calendar-style view.
- Update the status when content is drafted, approved, or published.

### Lead Management
- Record a lead with name, contact information, source, related client, and enquiry details.
- Track lead status, for example New, Contacted, Follow-up, Converted, or Lost.
- Add notes and update the lead status.

### Marketing Analytics
- Display summary metrics using entered data.
- Show campaign-level results.
- Calculate basic measures where the required inputs exist, such as cost per click and cost per lead.
- Clearly label sample or manually entered data.

### Reports
- Show a simple performance summary for a selected client or campaign.
- Present key metrics in readable tables or charts.
- Allow the user to review the reporting period and data used.

## 3. Non-Functional Requirements
- **Usability:** navigation and forms should be understandable to a beginner user.
- **Performance:** normal pages should load without unnecessary delay.
- **Reliability:** entered information should be saved consistently.
- **Security:** users should only access data they are authorised to view.
- **Maintainability:** code should be organised into understandable modules.
- **Responsive design:** core screens should work on desktop and mobile-sized screens.

## 4. Initial Data Fields
The exact fields may change after research.

- Client: client name, contact person, email or phone, business type, notes.
- Campaign: client, name, objective, channel, budget, dates, status, results.
- Content: client, platform, format, topic, scheduled date, status.
- Lead: client, name, contact, source, enquiry, status, notes.

## 5. Out of Scope for the First Prototype
- Live integrations with Meta, Google, Instagram, or WhatsApp.
- Automatic collection of platform analytics.
- Automated posting or messaging.
- AI-generated campaign recommendations.
- Billing, payment, and subscription management.

## 6. Open Questions
- Which workflow causes the most difficulty for target users?
- Do users need client management, lead tracking, campaign reporting, or content planning most urgently?
- Which metrics do they actually use?
- What information do they currently record manually?
- Would they use one shared platform, or do they prefer their existing tools?

## 7. Requirement Status
All requirements are provisional until validated through user research.
