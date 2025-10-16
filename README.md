# Elevation Fitness Gym Management System

A comprehensive gym management system built with HTML, CSS, and JavaScript. This system provides complete functionality for managing gym members, tracking attendance, and handling membership renewals.

## Features

### 🏋️ Dashboard
- Real-time statistics overview
- Quick access to all system modules
- Member status tracking
- Today's check-ins counter

### 👥 Members Management
- Complete member directory with search functionality
- Add, edit, and delete member records
- Membership plan management
- Photo and contact information storage
- Member status tracking (Active/Expired)

### 🔄 Membership Renewals
- Dedicated renewal interface for expired members
- Easy plan selection and date management
- Payment status tracking
- Automated expiry date calculation

### 📊 Attendance Tracking
- Real-time check-in system
- Today vs. History filtering
- Detailed timestamp tracking
- Member search and verification
- Attendance history with search functionality

### 👨‍💼 Trainers Management
- Trainer directory (placeholder for future implementation)
- Clean interface ready for expansion

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Bootstrap 5, Custom CSS with CSS Variables
- **Icons**: Font Awesome 6
- **Fonts**: Google Fonts (Inter)
- **Storage**: LocalStorage for data persistence
- **Responsive Design**: Mobile-first approach

## File Structure

```
elevation-gym/
├── index.html          # Main dashboard
├── members.html        # Members management page
├── attendance.html     # Attendance tracking page
├── trainers.html       # Trainers management page
└── README.md          # Project documentation
```

## Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No server setup required - runs entirely in the browser

### Installation

1. Clone or download the repository
2. Open `index.html` in your web browser
3. Start managing your gym!

### GitHub Pages Deployment

This project is ready for GitHub Pages hosting:

1. Push the code to your GitHub repository
2. Go to repository Settings → Pages
3. Select "Deploy from a branch" → "main"
4. Your gym management system will be live at: `https://yourusername.github.io/Elevation-Gym-Management-System`

## Usage

### Adding Members
1. Navigate to Members page
2. Click "Add New Member"
3. Fill in member details
4. Select membership plan (expiry date auto-calculates)
5. Save member

### Checking In Members
1. Go to Attendance page
2. Search for member by name, ID, or contact
3. Click "CHECK IN NOW" for active members
4. View check-in history with timestamps

### Renewing Memberships
1. On Members page, click "Renew Membership"
2. Select an expired member from the list
3. Choose new plan and dates
4. Process renewal

### Searching and Filtering
- Use search bars to find members or check-ins quickly
- Filter members by status (All/Active/Expired)
- Filter attendance by time period (Today/History)

## Data Storage

All data is stored locally in the browser using localStorage:
- `gymMembers`: Member records and information
- `gymCheckins`: Attendance history and check-in records
- `gymTrainers`: Trainer information (future implementation)

## Features in Detail

### Member Management
- **Complete Profiles**: Name, contact, email, emergency contact, photo
- **Membership Plans**: Daily, Weekly, Monthly, 3 Months, 6 Months, Annual
- **Status Tracking**: Active, Expiring Soon, Expired
- **Search & Filter**: Real-time search across all member fields

### Attendance System
- **Real-time Check-ins**: Instant member verification and check-in
- **Duplicate Prevention**: Cannot check in twice on the same day
- **Status Validation**: Expired members cannot check in
- **History Tracking**: Complete attendance history with timestamps

### Renewal Process
- **Expired Member List**: Shows all members with expired memberships
- **One-click Selection**: Click member to auto-fill renewal form
- **Plan Selection**: Easy membership plan selection with auto-calculated dates
- **Payment Tracking**: Track payment status (Paid/Pending/Partial)

## Browser Compatibility

- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## Contributing

This is a standalone gym management system. Feel free to:
- Fork the repository
- Add new features
- Improve existing functionality
- Report issues

## License

This project is open source and available under the MIT License.

## Contact

For questions or support, please contact the development team.

---

**Elevation Fitness Gym Management System** - Streamlining gym operations with modern web technology.
