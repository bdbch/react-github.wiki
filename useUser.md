```js
import { useUser } from "@d2k/react-github";

function MyComponent() {
  const { user, loading, error } = useUser("nat");

  // your component
}
```