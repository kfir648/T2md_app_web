# T2MD App - Type 2 Diabetes Management

A comprehensive Flutter application for managing Type 2 Diabetes, featuring glucose monitoring, medication tracking, A1C test tracking, smart reminders, meal logging, and personalized genetic marker (SNP) insights.

## Quick Overview

**📊 Health Monitoring**: Track glucose levels, A1C tests, and visualize trends with interactive charts

**💊 Medication Management**: Log medications with adherence tracking and daily schedules

**🔔 Smart Reminders**: Customizable reminders for glucose tests, medications, appointments, and more

**🍽️ Nutrition Tracking**: Record meals with USDA database integration and personalized guidelines

**🧬 Genetic Insights**: SNP-based recommendations tailored to your genetic profile

**📱 Offline-First**: All data stored locally with no internet required for core features

## ⚕️ Clinical Disclaimer

**Important**: This app is designed for educational and personal health tracking purposes only. It is NOT a substitute for professional medical advice, diagnosis, or treatment.

- Always consult your healthcare provider before making changes to your diabetes management plan
- Do not adjust medications based solely on app data without medical supervision
- In case of emergency or severe symptoms, seek immediate medical attention
- The genetic insights are informational and should be discussed with a genetic counselor or physician
- eAG calculations are estimates based on population averages and may not reflect individual variation

**Emergency**: If you experience severe hypoglycemia (glucose < 50 mg/dL) or hyperglycemia (glucose > 400 mg/dL) with symptoms, seek emergency medical care immediately.

## App Sections

### Main Dashboard (Home)
Central hub displaying health summary and quick access to all features

### Health Tracking
- **Glucose Tracker**: Interactive charts, add readings, view history
- **A1C Tests**: Track A1C history, view trends, get reminders
- **Medications**: Adherence dashboard, daily schedule, medication list
- **Reminders**: Today's reminders, upcoming view, completion tracking

### Nutrition & Lifestyle
- **Add Meal**: USDA food database search, nutritional breakdown
- **Nutrition Guidelines**: Personalized recommendations based on profile

### Genetic Insights
- **SNP Insights**: Personalized tips based on genetic markers
- **SNP Badge Settings**: Configure thresholds and display preferences

### Profile
- **Edit User Info**: Update personal information, height, weight, SNPs

## Features

### Health Monitoring
- **Glucose Tracking**: Log blood glucose readings with timestamps and notes
- **Visual Analytics**: Interactive charts showing glucose trends over time
- **A1C Test Tracking**: Record A1C tests with automatic eAG (estimated Average Glucose) calculations
- **A1C Trends**: Visualize A1C history with color-coded risk levels and target lines

### Medication Management
- **Medication Tracking**: Manage multiple medications with dosage, frequency, and timing
- **Adherence Dashboard**: 7-day adherence rate with visual progress indicators
- **Daily Medication Schedule**: Quick-view of today's medications with one-tap logging
- **Medication History**: Track when medications were taken with detailed logs

### Smart Reminders
- **7 Reminder Types**: Glucose testing, medications, doctor appointments, lab work, A1C tests, exercise, and custom reminders
- **Flexible Scheduling**: Daily, weekly, monthly, custom intervals, or one-time reminders
- **Today's View**: See all reminders due today with overdue highlighting
- **Quick Completion**: One-tap completion tracking with history logs
- **7-Day Preview**: Upcoming reminders organized by type

### Nutrition & Lifestyle
- **Meal Tracking**: Record meals with detailed nutritional information
- **Food Database**: Search the USDA FoodData Central database for nutritional data
- **Nutrition Guidelines**: Recommended ranges for carbs, proteins, fats, and fiber

### Personalized Insights
- **Genetic Markers**: Track relevant SNPs (Single Nucleotide Polymorphisms) related to diabetes
- **SNP Insights**: Personalized recommendations based on genetic markers
- **User Profile**: Manage personal health information including height, weight, and date of birth

### Data & Storage
- **Persistent Storage**: Local data storage using Hive and SharedPreferences
- **Offline First**: All features work without internet connection

## Setup

### Prerequisites

- Flutter SDK (3.10.8 or higher)
- Dart SDK

### Installation

1. Clone the repository and navigate to the project directory

2. Install dependencies:
```bash
flutter pub get
```

3. Run the app:
```bash
flutter run
```

## Key Dependencies

### Core Framework
- **flutter**: UI framework
- **provider**: ^6.0.0 - State management

### Local Storage
- **hive**: ^2.2.3 - NoSQL local database
- **hive_flutter**: ^1.1.0 - Flutter integration for Hive
- **shared_preferences**: ^2.2.0 - Key-value storage

### UI & Visualization
- **fl_chart**: ^0.63.0 - Interactive charts and graphs
- **intl**: ^0.18.1 - Internationalization and date formatting

### Networking
- **http**: ^1.1.0 - HTTP client for USDA API

See [pubspec.yaml](pubspec.yaml) for complete dependency list.

### Running on Different Platforms

**Android/iOS:**
```bash
flutter run
```

**Web:**
```bash
flutter run -d chrome
```

**Windows:**
```bash
flutter run -d windows
```

### Building for Release

**Android APK:**
```bash
flutter build apk
```

**iOS:**
```bash
flutter build ios
```

## Usage

### First Launch

On first launch, you'll be prompted to enter your user information:
- Name
- Height (cm)
- Weight (kg)
- Date of Birth
- Relevant genetic markers (SNPs)

### Recommended Setup Workflow

For best results, follow this setup sequence:

1. **Complete Your Profile**: Enter accurate personal information including height, weight, and age
2. **Add Current Medications**: Input all diabetes medications you're currently taking
3. **Record Recent A1C**: Add your most recent A1C test result
4. **Set Up Daily Reminders**: 
   - Glucose testing times (e.g., fasting, post-meal)
   - Medication reminders for each scheduled dose
   - Next doctor appointment
5. **Start Daily Logging**:
   - Log glucose readings at consistent times
   - Record all meals with portion sizes
   - Check off medication reminders as you take them
6. **Review Weekly**: Check adherence dashboard and glucose trends every 7 days

### Tracking Glucose

1. From the home screen, expand "Glucose Tracking"
2. Tap "Glucose Tracker"
3. Enter your glucose reading in mg/dL
4. Optionally add a note
5. Tap "Save Reading"
6. View your readings on the interactive chart

### Adding Meals

1. From the home screen, expand "Meal Tracking"
2. Tap "Add Meal"
3. Search for food items using the USDA database
4. Select a food or manually enter nutritional information
5. Adjust the quantity (default is 100g)
6. Tap "Save Meal"

### Managing Medications

1. Open the menu drawer and select "Medications"
2. Tap the "+" button to add a new medication
3. Enter medication details:
   - Name and dosage
   - Type (Metformin, Insulin, Sulfonylurea, etc.)
   - Frequency (Daily, Twice Daily, etc.)
   - Specific times for each dose
4. Enable reminders if desired
5. View adherence dashboard to track compliance
6. Log doses directly from the daily schedule

### Tracking A1C Tests

1. Open the menu drawer and select "A1C Tests"
2. Tap "Add New Test"
3. Enter your A1C percentage
4. View automatic eAG (estimated Average Glucose) calculation
5. See color-coded risk level (Normal, Prediabetes, Diabetes)
6. Track trends over time with interactive charts
7. Receive reminders for next test (every 90 days)

### Setting Up Reminders

1. Open the menu drawer and select "Reminders"
2. Tap the "+" button to create a new reminder
3. Choose reminder type (Glucose Test, Medication, Doctor Appointment, etc.)
4. Set frequency:
   - **Daily**: Specific time each day
   - **Weekly**: Select days of the week
   - **Monthly**: Specific date each month
   - **Custom**: Every N days
   - **Once**: One-time reminder
5. Configure notification settings
6. Complete reminders from the "Today's Reminders" view

## Supported Genetic Markers (SNPs)

The app tracks the following diabetes-related genetic markers:
- **TCF7L2**: Associated with T2D risk
- **PPARG**: Involved in insulin sensitivity
- **IRS1**: Insulin receptor substrate
- **SLC30A8 (ZnT8)**: Zinc transporter, beta-cell function
- **TNF-α**: Inflammatory response
- **FTO**: Fat mass and obesity
- **ADIPOQ**: Adiponectin regulation
- **APOA2**: Lipid metabolism
- **TLR4**: Immune response

## Architecture

### State Management
- **Provider**: Used for global state management
- **ChangeNotifier**: UserProvider manages user data and notifies listeners

### Data Persistence
- **Hive**: Local NoSQL database for glucose readings, meals, medications, A1C tests, and reminders
- **TypeAdapters**: Custom serialization for complex data models (7 adapters registered)
- **SharedPreferences**: User profile data storage

### Data Models
- **GlucoseReading**: Timestamp, value (mg/dL), notes
- **Meal**: Food items, nutritional breakdown, timestamp
- **Medication**: Name, dosage, frequency, times, type, active status
- **MedicationLog**: Adherence tracking with scheduled and actual times
- **A1cTest**: A1C percentage, eAG calculation, risk level, date
- **Reminder**: Type, frequency, custom scheduling, notification settings
- **ReminderLog**: Completion tracking with timestamps

### External APIs
- **USDA FoodData Central**: Nutritional information lookup

## Key Calculations & Algorithms

### A1C to eAG Conversion
The app uses the ADAG (A1C-Derived Average Glucose) study formula:
```
eAG (mg/dL) = 28.7 × A1C - 46.7
```

### A1C Risk Levels
- **Normal**: < 5.7%
- **Prediabetes**: 5.7% - 6.4%
- **Diabetes**: ≥ 6.5%
- **Target for T2D**: < 7.0% (individualized based on patient factors)

### Medication Adherence Rate
```
Adherence Rate = (Doses Taken / Doses Scheduled) × 100%
```
Calculated over a 7-day rolling window with color-coded visualization:
- Green (≥80%): Good adherence
- Yellow (60-79%): Moderate adherence
- Red (<60%): Poor adherence

### Reminder Scheduling
- **Daily**: Repeat at specified time(s) every day
- **Weekly**: Custom day selection (e.g., Mon/Wed/Fri)
- **Monthly**: Specific date each month
- **Custom Interval**: Every N days from start date
- **Overdue Detection**: Reminders not completed by end of scheduled day

## Project Structure

```
lib/
├── main.dart                      # App entry point & navigation
├── user.dart                      # User model
├── user_provider.dart             # State management (ChangeNotifier)
├── user_info_form.dart            # User profile form
├── home_page.dart                 # Home dashboard
│
├── glucose_reading.dart           # Glucose reading model
├── glucose_page.dart              # Glucose tracker UI
├── glucose_entry_form.dart        # Add glucose reading
├── glucose_chart_page.dart        # Chart visualization
│
├── meal.dart                      # Meal model
├── meal_entry_form.dart           # Add meal UI
├── food_service.dart              # USDA API integration
│
├── medication.dart                # Medication & MedicationLog models
├── medication_page.dart           # Medication tracking UI
├── medication_form.dart           # Add/edit medication
│
├── a1c_test.dart                  # A1C test model with eAG calculation
├── a1c_page.dart                  # A1C tracking UI with charts
│
├── reminder.dart                  # Reminder & ReminderLog models
├── reminders_page.dart            # Reminders dashboard
├── reminder_form.dart             # Add/edit reminder
│
├── nutrition_guidelines_page.dart # Nutrition recommendations
├── nutrition_recommendations.dart # Nutrition calculation logic
├── nutrition_settings.dart        # Nutrition preferences
│
├── snp_insights_page.dart         # Genetic insights UI
├── snp_insights.dart              # SNP-based recommendations
├── snp_settings_page.dart         # SNP configuration
└── snp_settings.dart              # SNP thresholds & filters
```

## Troubleshooting

### Rate Limiting

The USDA API has rate limits. If you encounter rate limit errors:
- Wait 5 minutes before searching again
- The app caches search results to minimize API calls
- Consider using more specific search terms

### Data Loss Prevention

- All data is stored locally on your device using Hive database
- Data persists across app restarts
- **Important**: Uninstalling the app will delete all data
- Currently, there's no cloud backup (feature planned)
- Consider periodic screenshots of important data

### Reminders Not Showing

If reminders aren't appearing:
1. Check that the reminder is marked as "Active"
2. Verify notification permissions are enabled in device settings
3. Ensure the reminder frequency is set correctly
4. Check if the reminder has an end date that has passed

### Medication Adherence Issues

- Adherence is calculated over the last 7 days
- Logging doses retroactively is not currently supported
- Mark medications as "Inactive" when you stop taking them (preserves history)
- Edit medication times if your schedule changes

### A1C Chart Not Displaying

- Ensure you have at least 2 A1C test entries for trend visualization
- Check that test dates are different
- The target line is set at 7.0% (ADA recommendation for most adults with T2D)

## Recent Updates

### ✅ Completed Features (2026)
- [x] Medication tracking with adherence monitoring
- [x] A1C test tracking with eAG calculations and trend visualization
- [x] Smart reminders system (7 types, 5 frequency options)
- [x] Daily medication schedule with quick logging
- [x] SNP-based personalized insights
- [x] Nutrition guidelines and recommendations

## Future Enhancements

### High Priority
- [ ] Physical Activity Tracking
  - [ ] Exercise type, duration, and intensity logging
  - [ ] Glucose-exercise correlation analysis
  - [ ] Weekly activity summaries
- [ ] Meal-Glucose Correlation Analysis
  - [ ] Link meals to post-meal glucose readings
  - [ ] Identify spike-causing foods
  - [ ] Personalized meal recommendations
- [ ] Hypoglycemia Detection & Alerts
  - [ ] Automatic alerts for glucose < 70 mg/dL
  - [ ] Emergency contact notifications
  - [ ] Hypoglycemia episode tracking
- [ ] Time-in-Range (TIR) Metrics
  - [ ] % time in range (70-180 mg/dL)
  - [ ] Daily and weekly TIR trends
  - [ ] Target range customization

### Medium Priority
- [ ] Data export (CSV/PDF)
- [ ] Cloud backup and sync
- [ ] Carb counting and insulin calculator
- [ ] Blood pressure and weight tracking
- [ ] Doctor visit notes and test results
- [ ] Medication interaction warnings

### Lower Priority
- [ ] Dark mode support
- [ ] Multi-language support
- [ ] Meal photo attachments
- [ ] Integration with glucose monitors (CGM/BGM)
- [ ] Family sharing and caregiver access

## Changelog

### Version 2.0.0 (February 2026)
**Major Features Added:**
- ✨ Medication tracking with adherence monitoring
- ✨ A1C test tracking with eAG calculations and trend charts
- ✨ Smart reminders system (7 types, 5 frequency options)
- ✨ Daily medication schedule dashboard
- 📊 Enhanced data models with Hive TypeAdapters
- 🎨 Improved UI with color-coded risk indicators
- 📱 Comprehensive state management updates

**Improvements:**
- Added 7-day adherence rate calculation
- Implemented automatic A1C test reminders (90-day intervals)
- Created flexible reminder scheduling system
- Enhanced navigation drawer with new sections
- Improved data persistence architecture

**Technical:**
- Registered 7 Hive TypeAdapters for data serialization
- Updated UserProvider with 15+ new methods
- Added 9 new data models
- Zero Flutter analyzer warnings
- Comprehensive form validation across all features

### Version 1.0.0 (Initial Release)
- Glucose tracking with charts
- Meal logging with USDA database
- SNP insights and recommendations
- User profile management
- Nutrition guidelines

## License

This project is for educational and personal use.

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

