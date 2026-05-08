# We'R'Docs Patient Registration Portal

A complete patient registration form built with vanilla HTML, CSS, JavaScript, and JSON.

## Features

✅ **State Dropdown** - Loads all 50 US states from states.json  
✅ **Form Validation** - Comprehensive validation for all fields  
✅ **Medical Conditions** - Checkbox list loaded from medical-conditions.json  
✅ **Password Management** - Strong password requirements with visibility toggle  
✅ **Cookie Support** - User recognition with 48-hour persistence  
✅ **Local Storage** - Form data auto-save and recovery  
✅ **Medical Resources** - Embedded iframe with health information  
✅ **Review & Submit** - Preview all information before submission  
✅ **Responsive Design** - Works perfectly on mobile and desktop  

## Files Included

- `index.html` - Main form with embedded CSS and JavaScript
- `states.json` - List of all 50 US states
- `medical-conditions.json` - Medical conditions for checkboxes
- `iframe-content.html` - Medical resources content
- `README.md` - This file

## How to Run

### Option 1: Python HTTP Server (Recommended)
```bash
cd patient-portal-vanilla
python3 -m http.server 8000
```
Then open http://localhost:8000 in your browser.

### Option 2: Node.js HTTP Server
```bash
cd patient-portal-vanilla
npx http-server
```

### Option 3: Using Live Server (VS Code)
Install the Live Server extension and right-click index.html → "Open with Live Server"

## Important Notes

⚠️ **Do NOT open index.html directly in the browser** - The JSON files won't load due to CORS restrictions. You must use a local web server.

## Form Validation Rules

### Personal Identity
- **First Name**: Required, letters/hyphens/apostrophes only
- **Last Name**: Required, letters/hyphens/apostrophes only
- **Gender**: Required, select one option
- **User ID**: Required, 5-20 characters, starts with letter
- **Password**: Required, must contain uppercase, lowercase, number, special char, 8+ chars
- **Date of Birth**: Required
- **SSN**: Required, format XXX-XX-XXXX

### Contact Information
- **Address Line 1**: Required
- **City**: Required
- **State**: Required, select from dropdown
- **Zip Code**: Required, 5 digits

### Features

1. **Cookies**: User first name is saved for 48 hours. Returning users see "Welcome back" message.
2. **Local Storage**: Form data is automatically saved when "Remember me" is checked.
3. **Validation**: Real-time error messages for invalid fields.
4. **Review Section**: Shows all entered information before final submission.

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

© 2026 We'R'Docs Clinic Portal. All rights reserved.
