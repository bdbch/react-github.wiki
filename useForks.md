```js
import { useForks } from "@d2k/react-github";

function MyComponent() {
  const { forks, loading, error } = useForks("facebook", "react");

  // your component
}
```