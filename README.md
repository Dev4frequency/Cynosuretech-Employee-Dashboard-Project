# Cynosure Employee Dashboard

A responsive employee self-service dashboard, built as a front-end task from a Figma design using HTML, CSS, Bootstrap 5 and jQuery.

**Live demo:** https://cynosuretech-employee-dashboard.vercel.app

The dashboard gives an employee a one-screen view of their workday: today's meetings and tasks, pending and overdue work, ongoing projects, tasks in review, upcoming events and an activity feed.

## What's on the page

- **Sidebar and top bar.** A fixed, compact icon sidebar and a top navigation bar
- **Greeting and stat cards.** Today's Meeting, Today's Task, Total Pending Tasks, Overdue Tasks
- **To Do list.** Tasks with daily, weekly, monthly and yearly frequency badges, plus star-to-favourite
- **Ongoing projects.** Project cards with progress bars
- **Meeting.** Today's meeting details
- **Tasks in review.** Items with Submitted, In Review and Pending status badges
- **Upcoming events.** Event cards with navigation buttons
- **Feed.** Notifications with View All and Unread tabs and an unread counter

## Interactions (`script.js`)

- Star and unstar to-do items
- Switch feed tabs
- **Mark all as read** removes the unread badges and resets the counters
- Active states for event navigation and the filter button, plus click feedback on the Create button and year selector

## Responsive behaviour

The layout uses the Bootstrap grid. Custom breakpoints narrow the sidebar below 992px and tighten spacing and type below 768px.

## Built with

HTML5, CSS3, Bootstrap 5.3, jQuery 3.7 and Font Awesome 6, all loaded from a CDN

## Run locally

No build step. Clone the repo and open `index.html` in a browser:

```bash
git clone https://github.com/Dev4frequency/Cynosuretech-Employee-Dashboard-Project.git
cd Cynosuretech-Employee-Dashboard-Project
```

## Files

```
index.html   Dashboard markup
styles.css   Custom styles and breakpoints
script.js    jQuery interactions
```

## Author

Yash Bisht
