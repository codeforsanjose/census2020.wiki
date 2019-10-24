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
/>
```