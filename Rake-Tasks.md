# Rake Tasks

## Install

### install

For installing migrations:
```
rake simple_translation_engine:install
```

## Load/Update

### load_locales

Creates Locale objects for each of the I18n.available_locales:
```
rake simple_translation_engine:load_locales
```

### update

Loads all locale yml files as translation keys and values (first runs load_locales):
```
rake simple_translation_engine:update
```

## Translate

### translate

Translates all translation keys into the passed locale. Additional optional params are source locale (defaults to en), Google API key (defaults to using a dummy translator), and overwrite flag (defaults to false--skipping already translated keys).
```
rake "simple_translation_engine:translate[fr]"
rake "simple_translation_engine:translate[fr,en,APIKEY,true]"
```

### translate_everything

Translates all translation keys from the source locale to all other available locales. By default, source locale is en. Also accepts optional Google API key and overwrite flag params, which will be passed to the translate task.
```
rake simple_translation_engine:translate_everything
rake "simple_translation_engine:translate_everything[es,APIKEY,true]"
```

