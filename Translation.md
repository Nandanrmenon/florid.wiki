### Contributing Translations

We use `easy_localization` for internationalization. Contributing translations is easy and highly appreciated!

#### Adding a New Language

1. **Create a translation file:**
   - Navigate to `assets/translations/`
   - Create a new JSON file named with the language code (e.g., `fr.json` for French, `de.json` for German)
   - Copy the structure from `en.json`

2. **Translate all keys:**

   ```json
   {
     "app_name": "Florid",
     "welcome": "Your translation here",
     "search": "Your translation here",
     ...
   }
   ```

3. **Update main.dart:**
   Add your locale to the supported locales list:

   ```dart
   EasyLocalization(
     supportedLocales: const [
       Locale('en'),
       Locale('es'),
       Locale('fr'),  // Your new language
     ],
     // ...
   )
   ```

4. **Test your translations:**
   - Change your device language to the new language
   - Launch the app and verify all strings appear correctly
   - Check that text fits in UI elements (some languages use longer words)

#### Improving Existing Translations

1. Open the relevant JSON file in `assets/translations/`
2. Update the translation values
3. Ensure translations are:
   - **Accurate** and contextually appropriate
   - **Natural** in the target language
   - **Consistent** with app terminology
4. Test the changes in the app

#### Translation Guidelines

- **Keep keys unchanged** - Only modify the values, never the keys
- **Maintain consistency** - Use the same terms throughout for repeated concepts
- **Consider context** - Some words have different meanings in different contexts
- **Test thoroughly** - Verify translations in the actual UI
- **Be concise** - Mobile UIs have limited space
- **Use native conventions** - Follow target language conventions for dates, numbers, etc.

See [LOCALIZATION.md](LOCALIZATION.md) for detailed localization documentation.