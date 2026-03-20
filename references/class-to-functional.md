# Class Components to Functional Components Migration Reference

## Why Migrate

Functional components with hooks are the React team's recommended pattern since React 16.8 (2019). Class components still work but receive no new features. Hooks enable code reuse (custom hooks replace HOCs and render props), reduce boilerplate, and avoid `this` binding bugs.

## Automated Codemod

```bash
npx react-codemod React-Component-to-FC src/
```

This handles straightforward cases: `render()` extraction, `this.state` to `useState`, `this.props` to destructured props. Review every transformed file — the codemod does not handle all lifecycle methods.

## Manual Translation Table

### State

```tsx
// Before
class Counter extends React.Component {
  state = { count: 0 };
  increment = () => this.setState({ count: this.state.count + 1 });
  render() { return <button onClick={this.increment}>{this.state.count}</button>; }
}

// After
function Counter() {
  const [count, setCount] = useState(0);
  const increment = () => setCount(c => c + 1);
  return <button onClick={increment}>{count}</button>;
}
```

### Lifecycle Methods

| Class Lifecycle | Hook Equivalent |
|----------------|-----------------|
| `componentDidMount` | `useEffect(() => { ... }, [])` |
| `componentDidUpdate(prevProps)` | `useEffect(() => { ... }, [relevantProp])` |
| `componentWillUnmount` | `useEffect(() => { return () => cleanup(); }, [])` |
| `shouldComponentUpdate` | `React.memo(Component)` for props comparison |
| `componentDidCatch` / `getDerivedStateFromError` | No hook equivalent — keep as class component (Error Boundaries) |
| `getSnapshotBeforeUpdate` | No hook equivalent — rare, keep as class if needed |
| `getDerivedStateFromProps` | Compute during render or use `useMemo`/`useEffect` |

### Refs

```tsx
// Before
class Form extends React.Component {
  inputRef = React.createRef<HTMLInputElement>();
  focus = () => this.inputRef.current?.focus();
  render() { return <input ref={this.inputRef} />; }
}

// After
function Form() {
  const inputRef = useRef<HTMLInputElement>(null);
  const focus = () => inputRef.current?.focus();
  return <input ref={inputRef} />;
}
```

### Context

```tsx
// Before
class Themed extends React.Component {
  static contextType = ThemeContext;
  render() { return <div style={{ color: this.context.primary }}>...</div>; }
}

// After
function Themed() {
  const theme = useContext(ThemeContext);
  return <div style={{ color: theme.primary }}>...</div>;
}
```

### Instance Methods Called by Parent (via ref)

```tsx
// Before
class Child extends React.Component {
  doSomething = () => { /* logic */ };
  render() { return <div />; }
}
// Parent: <Child ref={this.childRef} /> then this.childRef.current.doSomething()

// After
const Child = forwardRef((props, ref) => {
  useImperativeHandle(ref, () => ({
    doSomething: () => { /* logic */ },
  }));
  return <div />;
});
```

## Patterns That Replace HOCs

Class-era code uses HOCs (`withRouter`, `withStyles`, `connect`) that wrap components. Functional equivalents use hooks directly:

| HOC | Hook Replacement |
|-----|-----------------|
| `withRouter(Component)` | `useRouter()` (Next.js) or `useNavigate()` / `useParams()` (React Router) |
| `connect(mapState, mapDispatch)(Component)` | `useSelector()` + `useDispatch()` |
| `withStyles(styles)(Component)` | `useStyles()` or inline Tailwind/CSS Modules |
| Custom `withAuth(Component)` | Custom `useAuth()` hook |

## Migration Order

1. **Leaf components first** — pure display components with no lifecycle methods. Simplest conversion.
2. **Components with state but no lifecycle** — convert `this.state` to `useState`.
3. **Components with `componentDidMount`/`componentWillUnmount`** — convert to `useEffect`.
4. **Components with `componentDidUpdate`** — convert to `useEffect` with dependency arrays. This is where most bugs occur. Test thoroughly.
5. **Components with refs exposed to parents** — convert to `forwardRef` + `useImperativeHandle`.
6. **Error Boundaries** — leave as class components. React does not provide a hook for error boundaries.

## Common Gotchas

- **`useEffect` is not `componentDidMount`.** Effects run after paint, not synchronously after mount. If the component needs synchronous DOM measurement before paint, use `useLayoutEffect`.
- **Stale closures.** When converting `componentDidUpdate` logic that reads `this.state`, the functional equivalent captures the state at render time. If a callback needs the latest state, use a ref: `const latestState = useRef(state); latestState.current = state;`.
- **Multiple `useEffect` calls replace one lifecycle.** A class component's `componentDidMount` might do three unrelated things (fetch data, set up event listener, start timer). Split these into three separate `useEffect` calls, each with its own cleanup.
- **Default props:** Class components use `static defaultProps`. Functional components use default parameter values: `function Button({ size = 'md' }: Props)`.
