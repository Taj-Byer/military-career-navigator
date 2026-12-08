# Education & Career Preferences and Skills Translation

These two pages complete the Page 3 and Page 4 modules in the eight-page Military-to-Civilian Career Navigator.

## Pages
- `education-preferences.html` — collects education level, education goals, current certifications/training, career interests, preferred work setting, employment type, transition timeline, location, salary range, and career priorities. Saves the form in browser localStorage.
- `skills-translation.html` — loads the saved military profile when available, accepts military duties and skills, and displays civilian skill categories with example job titles. Users can download the results as JSON.

## Existing project integration
Both pages use the repository's existing `assets/site.css`, `assets/site.js`, logo, navigation, and footer conventions. The education page stores preferences under `careerNav.educationPreferences.v1`. The skills page stores results under `careerNav.skillsTranslation.v1`.

## Run
Open the repository in VS Code and use the Live Server extension, or open `index.html` in a browser. Navigate to Education & Preferences and then Skills Translation.

## Prototype limitations
- Data is stored locally in the current browser; it is not sent to a backend or shared across devices.
- Skill translation uses keyword matching for demonstration. It is not connected to a live AI model or validated occupational database.
- Example roles are informational suggestions, not guarantees of qualification or employment.
- Use fictional test profiles only. Never enter classified or sensitive military information.
