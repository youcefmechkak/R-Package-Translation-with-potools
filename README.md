# R Package Translation with potools

## Overview

This project demonstrates how to use the **potools** R package to prepare an R package for **internationalization (i18n)**. The workflow includes:

* Extracting translatable messages from a package.
* Checking for untranslated or “cracked” messages.
* Generating translation files (`.po` and `.mo`).

This is a minimal but practical example of using `potools` for package localization.


## Installing `potools`

Before running the script, install the required package:

```r
install.packages("potools")
```

Also make sure system utilities for translations are available:

```r
check_potools_sys_reqs()
```

---

## Explanation of the Code

1. **Copy package to a temporary directory**

   * Prevents modifying the original `potools` package while running diagnostics and translations.

2. **Extract messages**

   ```r
   message_data <- get_message_data(tmp_pkg)
   ```

   Collects all messages that can be translated.

3. **Run diagnostics**

   * `check_untranslated_cat(message_data)` → Finds untranslated strings in `cat()`.
   * `check_untranslated_src(message_data)` → Finds untranslated strings in C/C++ sources.
   * `check_cracked_messages(message_data)` → Detects malformed (“cracked”) messages.

4. **Translate package**

   ```r
   translate_package("path/to/pkg", "ar", diagnostics = NULL)
   ```

   Generates `.po` and `.mo` files for Arabic (`"ar"`) translations after fixing issues.

5. **Cleanup**
   Removes temporary package copy to keep the environment clean.



## Why This Project Matters

Localization is crucial if you want your R package to be usable in multiple languages. `potools` provides a structured workflow for:

* Extracting translatable messages.
* Validating message quality.
* Producing standard translation files for integration into the package.

This example project shows a **practical, end-to-end workflow** for translation setup.
