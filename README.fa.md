<div dir="rtl" align="right">

[English](README.md) | [فارسی](README.fa.md)

# اپلیکیشن مدیریت مالی (Financial)

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-%3E%3D3.0.5%20%3C4.0.0-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

یک اپلیکیشن سبک و آفلاین مدیریت مالی شخصی با Flutter برای ثبت دریافتی‌ها و پرداختی‌های روزانه به تومان، همراه با تقویم شمسی (جلالی) و ذخیره‌سازی محلی روی دستگاه با `Hive`.

<p align="center">
  <img src="assets/screenshots/App_Presentation_Mockup.png" alt="پیش‌نمایش صفحات اپلیکیشن مدیریت مالی" width="800"/>
</p>

## تصاویر اپلیکیشن

| صفحه اسپلش | حالت خالی لیست | لیست تراکنش‌ها | جستجو در تراکنش‌ها |
| :---: | :---: | :---: | :---: |
| <img src="assets/screenshots/splash-screen.png" width="200" alt="صفحه اسپلش"/> | <img src="assets/screenshots/home-screen.png" width="200" alt="حالت خالی صفحه خانه"/> | <img src="assets/screenshots/home-screen(1).png" width="200" alt="لیست تراکنش‌ها"/> | <img src="assets/screenshots/searching_on_the_home_screen.png" width="200" alt="جستجو در تراکنش‌ها"/> |

| ثبت تراکنش جدید | ویرایش تراکنش | تایید حذف تراکنش | گزارش مالی و نمودار سالانه |
| :---: | :---: | :---: | :---: |
| <img src="assets/screenshots/add_transaction_screen(1).png" width="200" alt="ثبت تراکنش جدید"/> | <img src="assets/screenshots/transaction_edit_screen.png" width="200" alt="ویرایش تراکنش"/> | <img src="assets/screenshots/delete_transaction_screen.png" width="200" alt="دیالوگ حذف تراکنش"/> | <img src="assets/screenshots/information_screen(1).png" width="200" alt="گزارش مالی و نمودار میله‌ای"/> |

## دموی اپلیکیشن

<p align="center">
  <img src="assets/screenshots/app_demo.gif" width="260" alt="دموی کارکرد اپلیکیشن مدیریت مالی"/>
</p>

<p align="center">
  <a href="assets/screenshots/A_short_video_of_the_application.mp4">دانلود فایل ویدیویی MP4 (۰.۹ مگابایت)</a>
</p>

## امکانات اصلی

- **مدیریت کامل تراکنش‌ها (CRUD):** ثبت تراکنش‌های دریافتی و پرداختی با عنوان، مبلغ به تومان، نوع تراکنش و تاریخ. با لمس هر ردیف می‌توان آن را ویرایش کرد و با نگه داشتن طولانی روی آن (Long Press)، دیالوگ تایید حذف باز می‌شود.
- **انتخابگر تاریخ شمسی (جلالی):** انتخاب تاریخ تراکنش از تقویم فارسی (سال `1400` تا `1499`) و ذخیره با فرمت `YYYY/MM/DD`.
- **جستجوی سریع و انیمیشنی:** نوار جستجوی بازشونده در بالای صفحه خانه برای فیلتر کردن تراکنش‌ها بر اساس عنوان یا تاریخ، با بازگردانی خودکار لیست پس از بستن جستجو.
- **ذخیره‌سازی آفلاین با Hive:** تمام داده‌ها به‌صورت محلی در باکس `moneyBox` با مدل تایپ‌شده `Money` و آداپتر تولیدشده `MoneyAdapter` ذخیره می‌شوند.
- **گزارش مالی روزانه، ماهانه و سالانه:** نمایش مجموع دریافتی‌ها و پرداختی‌های امروز، ماه جاری و سال جاری به تومان در تب اطلاعات.
- **نمودار مقایسه سالانه:** نمایش نمودار میله‌ای دریافتی سالانه در برابر پرداختی سالانه با استفاده از `fl_chart`.
- **رابط کاربری فارسی و واکنش‌گرا:** استفاده از فونت `Iransans`، تصویر برداری SVG برای حالت خالی لیست، نوار ناوبری پایین انیمیشنی و تنظیم اندازه فونت بر اساس عرض صفحه با اکستنشن `ScreenSize`.

## ساختار و فناوری‌های استفاده‌شده

پروژه از یک ساختار لایه‌ای ساده بر اساس نوع فایل در پوشه `lib/` استفاده می‌کند. مدیریت وضعیت (State Management) با `StatefulWidget` و `setState` استاندارد فلاتر انجام می‌شود و خواندن و نوشتن داده‌ها مستقیماً از طریق باکس `moneyBox` در `Hive` صورت می‌گیرد.

### ساختار پوشه `lib/`

<div dir="ltr" align="left">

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

</div>

### پکیج‌های اصلی

| پکیج | کاربرد در پروژه |
| :--- | :--- |
| `hive` و `hive_flutter` | پایگاه داده محلی سبک و سریع برای ذخیره آفلاین تراکنش‌ها |
| `hive_generator` و `build_runner` | تولید خودکار کد `MoneyAdapter` (`money.g.dart`) از روی انوتیشن‌های `@HiveType` |
| `persian_datetime_picker` | دیالوگ انتخاب تاریخ شمسی و کار با کلاس `Jalali` |
| `fl_chart` | رسم نمودار میله‌ای مقایسه دریافتی و پرداختی سالانه |
| `animated_bottom_navigation_bar` | نوار ناوبری پایین برای جابه‌جایی بین صفحه خانه و صفحه گزارش‌ها |
| `searchbar_animation` | نوار جستجوی انیمیشنی در بالای لیست تراکنش‌ها |
| `flutter_svg` | نمایش تصویر برداری `assets/images/empty.svg` در حالت خالی بودن لیست |

## راه‌اندازی و اجرا

### پیش‌نیازها

- نصب بودن Flutter SDK (تست‌شده با نسخه 3.50.0)
- Dart SDK در بازه `>=3.0.5 <4.0.0`
- امولاتور اندروید، شبیه‌ساز iOS یا دستگاه فیزیکی (تنظیمات اندروید روی Gradle 9.5.0 و JDK 17+ پیکربندی شده است)

### مراحل نصب

۱. **کلون کردن مخزن:**

<div dir="ltr" align="left">

```bash
git clone https://github.com/mehrshadkhv/Financial.git
cd Financial
```

</div>

۲. **نصب پکیج‌ها:**

<div dir="ltr" align="left">

```bash
flutter pub get
```

</div>

۳. **تولید مجدد آداپترهای Hive (اختیاری):**

فایل `lib/models/money.g.dart` از قبل در مخزن قرار دارد؛ اما هر زمان که فیلدهای مدل `lib/models/money.dart` را تغییر دادید، دستور زیر را اجرا کنید:

<div dir="ltr" align="left">

```bash
dart run build_runner build --delete-conflicting-outputs
```

</div>

۴. **اجرای پروژه:**

<div dir="ltr" align="left">

```bash
flutter run
```

</div>

## مجوز (License)

این پروژه تحت مجوز MIT منتشر شده است. برای جزئیات بیشتر فایل [LICENSE](LICENSE) را ببینید.

</div>
