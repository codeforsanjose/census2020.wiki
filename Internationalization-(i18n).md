We use [react-intl](https://github.com/formatjs/react-intl) for our internationalization framework. The way it works is by creating a [Provider](https://reactjs.org/docs/context.html#contextprovider) that contains the translated messages, and exposes a HOC that injects methods to get the appropriate message.

# Rendering text

The main way to render text in a component is using the `FormattedMessage` component. There are also components for rendering dates, numbers, etc. in a localized way, but most of the time, FormattedMessage is what you'll use. It requires an `id` prop, which is a string that uniquely identifies the string within the app. It also needs a `defaultMessage` prop, which is the English text to display. The latter prop is not technically required by the component, but is required by the string extraction script (described below).

For example:

```jsx
const HomePage = () => (
  <div>
    <FormattedMessage
      id="this.is.homepage.text"
      defaultMessage="Welcome home!"
    />
  </div>
);
```

There is another way to get a translated string without using the `FormattedMessage` component. `react-intl` provides a HOC called `injectIntl()` which adds an `intl` prop, which is the object used by `react-intl` to get messages. It has a method `formatMessage()`, which takes as an argument object the same properties as the FormattedMessage props. It can be useful if you have something you need to pass a string (not a React component) to, but it should only be used if you cannot use the FormattedMessage component. Note that, in many situations, you can have a component take a React element instead of a string, e.g.

```jsx
const DialogBox = ({ title, message }) => (
  <div>
     <header>{title}</header>
     <p>{message}</p>
  </div>
);

const MyComponent = () => (
  <div>
    <DialogBox
      title={<FormattedMessage
        .../>}
      message={<FormattedMessage
        .../>}
    />
  </div>
);
```

*NOTE*: In both the component and the `intl.formatMessage()` method, `defaultMessage` **must be a string literal**, NOT a variable

Bad:
```jsx
const myDefaultMessage = 'hello world';
<FormattedMessage
  defaultMessage={myDefaultMessage}
/>
```

Good:
```jsx
<FormattedMessage
  defaultMessage="hello world"
/>
```

This allows the extraction script to pull the default message. The same goes for the `id` prop--that has to be a string literal too.

## Format placeholders

`react-intl` uses [FormatJS](https://formatjs.io/guides/message-syntax/) to format its messages, which allows for rendering variables in localized strings, including things like dealing with genders, number, etc. In a React component, variables can also be React components, allowing you to include components within a translated string.

```jsx
<FormattedMessage
  defaultValue="Click {link} to learn more!"
  values={{
    link: (
      <a href="http://www.shrugguy.com/">¯\_(ツ)_/¯</a>
    ),
  }}
/>`
```

# Extraction

In order to get the messages to translate, we use [a script](https://github.com/codeforsanjose/census2020/blob/master/i18n/extract-strings.js) that inspects each source file and pulls the `defaultMessage`s out, and dumps them into JSON files under [i18n/translations](https://github.com/codeforsanjose/census2020/tree/master/i18n/translations). The script uses the `react-intl` library to pull out the messages, so fortunately we don't have to worry about parsing the source files.

The extraction script creates or updates a translation file for each of the [supported locales](https://github.com/codeforsanjose/census2020/blob/master/i18n/supported-locales.js) and ensures that each of them contains an entry for each message extracted from the app's source files, and clears out existing messages if the English message has changed--so that we don't have a situation where the English text and the Spanish text (for example) are out of sync.

## Validation

There is also [a script](https://github.com/codeforsanjose/census2020/blob/master/i18n/check-translations.js) for validating translations; this will make sure that every message in the app is represented in the translation files, and exit with an error and some (hopefully) useful messages if there's anything amiss.

# Process

When you make a change to any message in the app, you should run `npm run i18n:extract`. This will update the translation files, which should then be passed to the translators to provide non-English translations.

The validation script (`npm run i18n:check`) is not used automatically yet; it probably should be used in some sort of pre-release process, but for now (like the extraction script) is only run manually when someone needs to/remembers to.