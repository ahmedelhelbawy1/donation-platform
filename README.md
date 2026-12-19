# Doni — NGO Non-Monetary Donation Platform

A web front end for a charity platform that connects **donors** with organizations and people who need **non-monetary donations**: clothes, food, medical supplies, school supplies, toys and blood donations. The full requirements also cover a mobile app.

Software Engineering course project at the German University in Cairo (GUC), Spring 2024, built as a team project. The work covers **requirements engineering** (user stories for donors, organizations and admins) and a static web prototype.

## Pages

| Area | Pages |
|---|---|
| Public | `index.html` (home), `about.html`, `mission.html`, `news.html`, `contact.html` |
| Accounts | `login.html`, `Donor_Registeration.html`, `html/RegOrg.html` (organization sign-up) |
| Donors | `donate.html`, `donor_contributions.html`, `fulfilled.html`, `view_donation_details.html` |
| Organizations | `html/createDonationPost.html`, `html/viewDonationPosts.html`, `html/NotificationsOrg.html` |
| Admin | `admin_dashboard.html` |

Requirements: [`docs/REQUIREMENTS.md`](docs/REQUIREMENTS.md) lists the functional user stories as *As a … I want to … so that …*.

## Tech

HTML5 · CSS3 · Bootstrap · JavaScript. It is a static prototype with sample data and no backend.

## Running

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## My contributions (Ahmed Amr)

- **Donor contributions page:** lists the donations a donor has made.
- **Fulfilled donation posts:** a page plus `fulfilled.js` that render completed donation posts dynamically.
- **Donation details view:** opens the full details of a single post (`view_donation_details.html`, `script.js`, `scrip.js`).
- Styling for the donation pages (`donation_styles.css`, `fulffiled.css`, `styles.css`).

---

*Portfolio copy of a university team project. A spreadsheet containing student data and some stray files were removed from the history. All remaining commits and authors are preserved.*
