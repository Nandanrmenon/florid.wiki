# Contributing Translations
For translation, I am using [Crowdin](https://crowdin.com/project/florid) which allows translators to see, edit and proof read translations easily. 

## Adding a New Language

1. Head over to [Crowdin](https://crowdin.com/project/florid) and create an account
2. Translate the language of your choice
3. [Fork Florid](https://github.com/Nandanrmenon/florid/fork) and create a new branch `<lang-name>`
4. After translation, download the `<lang-name>.arb` file and move it inside `/florid/lib/l10n/`.
5. Modify `/florid/lib/l10n/app_localizations.dart`
```dart
static const List<Locale> supportedLocales = <Locale>[
    Locale('cs'),
    Locale('de'),
    Locale('en'),
    Locale('zh'),
    Locale('zh', 'CN'),
    // Add your language. Replace <lang-name> with your language code
    Locale('<lang-name>'),
  ];
```
6. Commit, push and pull request.
7. Wait for approval

#### Translation Guidelines

- **Keep keys unchanged** - Only modify the values, never the keys
- **Maintain consistency** - Use the same terms throughout for repeated concepts
- **Consider context** - Some words have different meanings in different contexts
- **Test thoroughly** - Verify translations in the actual UI
- **Be concise** - Mobile UIs have limited space
- **Use native conventions** - Follow target language conventions for dates, numbers, etc.