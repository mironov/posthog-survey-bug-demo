# PostHog Survey Display Bug Demo

This repository demonstrates a bug in PostHog where surveys fail to display properly when shown for the second time after being closed.

## 🐛 The Issue

When using `posthog.displaySurvey()` to programmatically show a survey:
1. The survey displays correctly the first time
2. User closes the survey (via X button or completion)
3. Attempting to show the same survey again fails - the survey doesn't appear

The root cause appears to be that PostHog doesn't properly clean up the survey's DOM element when it's closed, and attempting to display it again while the old DOM element exists causes the display to fail.

## 🔧 The Workaround

Before calling `displaySurvey()`, manually remove the existing survey DOM element:

```javascript
// Remove existing survey DOM element
document.querySelector(`.PostHogSurvey-${survey.id}`)?.remove();

// Then display the survey
posthog.displaySurvey(survey.id, {
    displayType: 'popover',
    ignoreConditions: true,
    ignoreDelay: true
});
```

## 🚀 Running the Demo

### Prerequisites
- A PostHog account with an API key
- At least one survey created in your PostHog project

### Setup

1. Clone this repository:
```bash
git clone https://github.com/yourusername/posthog-survey-bug-demo.git
cd posthog-survey-bug-demo
```

2. Start a local web server:

Using npm:
```bash
npm install
npm start
```

Or using Python:
```bash
python3 -m http.server 8080
```

3. Open http://localhost:8080 in your browser

4. Configure PostHog:
   - Enter your PostHog API key
   - Enter your API host (default: https://app.posthog.com)
   - Click "Initialize PostHog"
   - The demo will auto-detect your surveys and populate the Survey ID field

## 📋 Steps to Reproduce

### Demonstrating the Bug:

1. Click **"Show Survey (Buggy)"** - the survey appears
2. Close the survey using the X button
3. Click **"Show Survey (Buggy)"** again - ❌ **The survey doesn't appear!**
4. Check the logs - you'll see the DOM element exists but isn't visible

### Demonstrating the Workaround:

1. Click **"Show Survey (With Workaround)"** - the survey appears
2. Close the survey
3. Click **"Show Survey (With Workaround)"** again - ✅ **The survey appears correctly!**
4. This works because we manually remove the old DOM element before displaying

## 🔍 Debug Tools

The demo includes several debug tools:
- **Check Survey DOM Elements**: Shows all survey-related DOM elements on the page
- **Check PostHog State**: Displays active surveys and PostHog configuration
- **Clear Logs**: Clears all log displays

## 📁 Repository Structure

```
posthog-survey-bug-demo/
├── index.html       # Main demo page with bug reproduction
├── package.json     # NPM configuration
└── README.md        # This file
```

## 💡 Expected Behavior

`posthog.displaySurvey()` should:
1. Clean up any existing survey DOM elements from previous displays
2. Create fresh DOM elements for the new display
3. Show the survey reliably every time it's called

## 🐞 Actual Behavior

`posthog.displaySurvey()`:
1. Creates DOM elements on first display
2. Doesn't fully clean up when survey is closed
3. Fails silently when called again with existing DOM elements

## 📊 Affected Versions

- PostHog JS SDK: Latest (as of November 2024)
- Browsers tested: Chrome, Firefox, Safari
- Platforms: macOS, Windows, Linux

## 🔗 Related Issues

- [Link to PostHog GitHub issue when created]

## 📝 License

MIT

## 👤 Contact

If you have questions about this bug reproduction, please open an issue in this repository.