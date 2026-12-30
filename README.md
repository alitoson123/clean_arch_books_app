# Bookly: Clean Architecture

A book browsing app built to practise Clean Architecture in Flutter, with offline caching.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white) ![Bloc](https://img.shields.io/badge/State-Bloc%2FCubit-5A45FF) ![Hive](https://img.shields.io/badge/Local%20DB-Hive-FFB300)

Books come from the [Google Books API](https://developers.google.com/books). Once loaded, they are stored in Hive and shown from the cache on the next launch.

## Architecture

```text
lib/Features/home/
├── Domain/         entities, repository contracts, use cases
├── Data/           models, remote source (Dio), local source (Hive), repository
└── presentation/   cubits and views
```

The repository checks the local source first and calls the API only when the cache is empty. Errors are returned as `Either<Failure, T>`, so the UI handles success and failure explicitly.

## Tech stack

Flutter · Bloc/Cubit · Dio · Hive · get_it · go_router · dartz · cached_network_image

## Getting started

You need the Flutter SDK (Dart 3.9.2 or newer) and an Android or iOS device or emulator.

```bash
git clone https://github.com/alitoson123/clean_arch_books_app.git
cd clean_arch_books_app
flutter pub get
flutter run
```

## Status

A learning project. Featured books use live data. The newest-books list on the home screen, similar books and search results still show placeholder items.

Related: [my_books_app](https://github.com/alitoson123/my_books_app) is an earlier version using MVVM.

## Author

**Ali Toson**, Flutter developer · [Portfolio](https://ali-toson.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ali-toson/) · [GitHub](https://github.com/alitoson123)
