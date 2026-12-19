[English](README.md) | [فارسی](README.fa.md)

# Financial

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-%3E%3D3.0.5%20%3C4.0.0-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A lightweight personal finance tracker built with Flutter for recording daily income and expenses in Iranian Toman, using the Jalali (Persian) calendar and offline Hive storage.

<p align="center">
  <img src="assets/screenshots/App_Presentation_Mockup.png" alt="Financial App Overview Mockup" width="800"/>
</p>

## Screenshots

| Splash Screen | Empty State | Transactions List | Search Transactions |
| :---: | :---: | :---: | :---: |
| <img src="assets/screenshots/splash-screen.png" width="200" alt="Splash Screen"/> | <img src="assets/screenshots/home-screen.png" width="200" alt="Empty Home Screen"/> | <img src="assets/screenshots/home-screen(1).png" width="200" alt="Transactions List"/> | <img src="assets/screenshots/searching_on_the_home_screen.png" width="200" alt="Search Transactions"/> |

| Add Transaction | Edit Transaction | Delete Confirmation | Summary & Yearly Chart |
| :---: | :---: | :---: | :---: |
| <img src="assets/screenshots/add_transaction_screen(1).png" width="200" alt="Add Transaction"/> | <img src="assets/screenshots/transaction_edit_screen.png" width="200" alt="Edit Transaction"/> | <img src="assets/screenshots/delete_transaction_screen.png" width="200" alt="Delete Transaction Dialog"/> | <img src="assets/screenshots/information_screen(1).png" width="200" alt="Financial Summary and Bar Chart"/> |

## App Demo

<p align="center">
  <img src="assets/screenshots/app_demo.gif" width="260" alt="Financial App Walkthrough Demo"/>
</p>

<p align="center">
  <a href="assets/screenshots/A_short_video_of_the_application.mp4">Download MP4 demo (0.9 MB)</a>
</p>

## Key Features

- **Transaction management (CRUD):** Add income (`دریافتی`) and expense (`پرداختی`) entries with a title, Toman amount, type, and date. Tap any transaction to edit it, or long-press an item to remove it after confirming in a dialog.
- **Jalali calendar date picker:** Pick transaction dates from a Persian calendar (`1400` to `1499`) formatted as `YYYY/MM/DD`.
- **Search and filtering:** Expand the animated search bar on the home screen to filter saved transactions by title or date, and collapse it to reset the list.
- **Offline local persistence:** All transactions are stored on-device in a Hive box (`moneyBox`) using a typed `Money` model and generated `MoneyAdapter`.
- **Daily, monthly, and yearly summaries:** View income and expense totals for today, the current Jalali month, and the current Jalali year on the Info tab.
- **Yearly comparison chart:** Compare annual income against annual expenses with a gradient bar chart built using `fl_chart`.
- **Persian UI and responsive sizing:** Uses the bundled `Iransans` font, an SVG empty state when no transactions exist, an animated bottom navigation bar, and a `BuildContext` screen-width extension to scale text on wider viewports.

## Tech Stack & Architecture

The project uses a straightforward layer-by-type folder layout under `lib/` and relies on Flutter's built-in `StatefulWidget` (`setState`) for UI updates, reading and writing directly against the local Hive box (`moneyBox`).

### Project Structure

```text
lib/
├── constant.dart                       # App theme color constants (purple, red, green)
├── main.dart                           # App entry point, Hive initialization, and box loader
├── models/
│   ├── money.dart                      # @HiveType data model for a transaction
│   └── money.g.dart                    # Generated Hive TypeAdapter (MoneyAdapter)
├── screens/
│   ├── main_screen.dart                # Root scaffold with AnimatedBottomNavigationBar
│   ├── home_screen.dart                # Transaction list, search bar, edit/delete actions, FAB
│   ├── new_transactions_screen.dart    # Form for creating and editing transactions
│   └── info_screen.dart                # Daily, monthly, and yearly financial overview
├── utils/
│   ├── calculate.dart                  # Jalali date helpers and period income/expense totals
│   └── extension.dart                  # ScreenSize BuildContext extension for responsive text
└── widgets/
    └── chart_widget.dart               # Yearly income vs. expense BarChart widget (fl_chart)
```

### Main Packages

| Package | Purpose |
| :--- | :--- |
| `hive` & `hive_flutter` | Fast local key-value storage for persisting transactions offline |
| `hive_generator` & `build_runner` | Generates `MoneyAdapter` (`money.g.dart`) from `@HiveType` annotations |
| `persian_datetime_picker` | Jalali (`Shamsi`) date picker dialog and `Jalali` date utilities |
| `fl_chart` | Renders the annual income vs. expense bar chart |
| `animated_bottom_navigation_bar` | Bottom tab navigation between the Home and Info screens |
| `searchbar_animation` | Expandable animated search bar on the transactions screen |
| `flutter_svg` | Displays the vector illustration (`assets/images/empty.svg`) for the empty state |

## Getting Started

### Prerequisites

- Flutter SDK (tested with Flutter 3.50.0)
- Dart SDK `>=3.0.5 <4.0.0`
- An Android emulator, iOS simulator, or physical device (Android builds use Gradle 9.5.0 with JDK 17+)

### Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/mehrshadkhv/Financial.git
   cd Financial
   ```

2. **Install dependencies:**

   ```bash
   flutter pub get
   ```

3. **Generate Hive adapters (optional):**

   `lib/models/money.g.dart` is already included in the repository. Run `build_runner` whenever you modify `lib/models/money.dart`:

   ```bash
   dart run build_runner build --delete-conflicting-outputs
   ```

4. **Run the app:**

   ```bash
   flutter run
   ```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
