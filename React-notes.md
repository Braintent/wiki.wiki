# React notes

Полезное:
*  [Find your perfect React starter project](http://andrewhfarmer.com/starter-project/)
*  [No API? No Problem! Rapid Development via Mock APIs](https://medium.freecodecamp.org/rapid-development-via-mock-apis-e559087be066) - реализация Mock API.
*  [Using a React 16 Portal to do something cool](https://hackernoon.com/using-a-react-16-portal-to-do-something-cool-2a2d627b0202) - создание нового окна в "пределах" одного приложения.

Прочитать:
*  https://iamakulov.com/
*  [Five Tips for Working with Redux in Large Applications](https://techblog.appnexus.com/five-tips-for-working-with-redux-in-large-applications-89452af4fdcb)
*  [REACT COMPONENTS LIVING STYLE GUIDES OVERVIEW](https://www.nearform.com/blog/react-living-style-guides/)

## React constructor ES6 vs ES7
[Источник Stackoverflow](https://stackoverflow.com/questions/35662932/react-constructor-es6-vs-es7)

### ES6
```js
export class Counter extends React.Component {
  constructor(props) {
    super(props);
    this.state = {count: props.initialCount};
  }
  tick() {
    this.setState({count: this.state.count + 1});
  }
  render() {
    return (
      <div onClick={this.tick.bind(this)}>
        Clicks: {this.state.count}
      </div>
    );
  }
}
Counter.propTypes = { initialCount: React.PropTypes.number };
Counter.defaultProps = { initialCount: 0 };
```
### ES7
```js
export class Counter extends React.Component {
  static propTypes = { initialCount: React.PropTypes.number };
  static defaultProps = { initialCount: 0 };
  state = { count: this.props.initialCount };
  tick() {
    this.setState({ count: this.state.count + 1 });
  }
  render() {
    return (
      <div onClick={this.tick.bind(this)}>
        Clicks: {this.state.count}
      </div>
    );
  }
}
```
Лучше использовать ES7: 
*  Where declarative interpretation of expectations are useful. Some examples include editors so that they can make use of this info for typeaheads/inference, TypeScript/Flow can make use of this to allow their users to express intentions about the shapes of their classes
*  Allowing general users to use this for just human-readable documentation about properties separate from potentially complex initialization logic
*  Possibly allow VMs to pre-emptively optimize objects created from a class with some of these hints on them.

## Детализация React propTypes
[Источник](https://iamakulov.com/notes/deep-proptypes)  
Из двух вариантов:
```js
class Header extends React.Component {
  static propTypes = {
    items: PropTypes.array,
    counters: PropTypes.object,
  };
  
  // ...
}
```
или
```js
class Header extends React.Component {
  static propTypes = {
    items: PropTypes.arrayOf(PropTypes.shape({
      id: PropTypes.string.isRequired,
      name: PropTypes.string.isRequired,
      link: PropTypes.string.isRequired,
    })).isRequired,
    counters: PropTypes.objectOf(PropTypes.number).isRequired,
  };

  // ...
}
```
предпочтительнее второй, по двум причинам:

1.  React определит где ошибка.
2.  Интерфейс компонента нагляднее.

Детализация необязательна, если компонент только передает props дочернему компоненту и не заботится об их структуре.

## Структура компонентов

*  Принимая решение о структуре компонентов, главное это [максимально простая навигация по коду](https://hackernoon.com/the-100-correct-way-to-structure-a-react-app-or-why-theres-no-such-thing-3ede534ef1ed). Поэтому следует принимать во внимание наиболее частые действия. По статистике - это открытие известного файла и смена вкладки. Менее частые: переход к источнику, создание нового компонента, импорт, поиск "неизвестного" файла. 
*  Плохо держать state, view, data loading в одном компоненте.
*  Состояние должен хранить контроллер (loading, error, data).
*  Если файл содержит JSX, то в его имени следует использовать расширение .jsx.
*  В папке utils следует размещать файлы типа formatDate.js, toNumber.js, toString.js...
*  Используя redux, **[следует попытаться actions/reducer/constants написать в одном файле](https://medium.com/@zachdahl_98642/i-feel-strongly-regarding-two-things-cee6ee90813a)**, к примеру, <component>-module.js. Обновление 4-х файлов слишком затратно. И если файл увеличится, то его всегда можно осмысленно разделить. 
*  [Именование файлов](https://github.com/sindresorhus/eslint-plugin-unicorn/issues/23#issuecomment-305911597) лучше делать в зависимости от содержания. 

  | Содержание | Наименование |
  | ------------- | ------------- |
  | Class | PascalCase |
  | function | camelCase |
  | ?? | kebab-case |

## React Router

*  [Protected routes and authentication with React Router v4](https://tylermcginnis.com/react-router-protected-routes-authentication/)
```js
// Как работать с history.
const AuthButton = withRouter(({ history }) => (
  fakeAuth.isAuthenticated ? (
    <p>
      Welcome! <button onClick={() => {
        fakeAuth.signout(() => history.push('/'))
      }}>Sign out</button>
    </p>
  ) : (
    <p>You are not logged in.</p>
  )
))
```

## Downshift

### [Introducing downshift 🏎️ for React](https://blog.kentcdodds.com/introducing-downshift-for-react-b1de3fca0817)

1. Существующие решения (react-select, react-autocomplete, react-autosaggest) рендерят input. Каждый из них позволяет задать определенный (как правило большой набор свойств). При всей их гибкости, иногда бывает достаточно сложно заставить их отображать и делать что нужно. Все их трудности обусловлены именно тем, что они делают рендеринг.
2. Downshift использует иной подход. В нем нет JSX или React.createElement. Вместо этого применяются два шаблона, которые дают невероятную гибкость. А также значительно упрощают код самой библиотеки (React-router 4, привет!)
  1. The "Render Prop" pattern.
  2. The "Controlled Props" pattern.
  По сути во всех autocomplete-компонентах так или иначе отслеживается состояние с точки зрения open-closed, выбранного элемента, введенного значения, подсвеченного элемента списка. Downshift отвечает только за состояние. 
3. Downshift использует render callback, что позволяет рендерить все, что угодно внутри `<Downshift />`. Это позволяет ограничиться минимальным API, потому что рендеринг не конфигурируется. В минимальном виде достаточно передать два свойства: `onChange` и `render`, чтобы получить работающий autocomplete. `render`-функция передает не только state, но и другие свойства, для соответствующих элементов (items, input, label...).
4. А чтобы контролировать `input` (или что угодно другое), можно непосредственно в `downshift` компонент передать нужное свойство (например, `<Downshift isOpen={true} />`), чтобы компонент стал `controlled`.
5. Accessibility ?
6. Размер 15 Кб (в несжатом виде). Использует Paypal.

## Forms

[Design Better Forms](https://uxdesign.cc/design-better-forms-96fadca0f49c)