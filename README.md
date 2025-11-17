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

2. Open `index.html` in your browser

3. Configure PostHog:
   - Enter your PostHog API key
   - Enter your API host (default: https://app.posthog.com)
   - Click "Initialize PostHog"
   - The demo will auto-detect your surveys and populate the Survey ID field

## 📋 Steps to Reproduce

### Demonstrating the Bug:

1. Click **"Show Survey (Buggy)"** - the survey appears
2. Close the survey using the X button
3. Click **"Show Survey (Buggy)"** again - ❌ **The survey doesn't appear!**

### Demonstrating the Workaround:

1. Click **"Show Survey (With Workaround)"** - the survey appears
2. Close the survey
3. Click **"Show Survey (With Workaround)"** again - ✅ **The survey appears correctly!**
