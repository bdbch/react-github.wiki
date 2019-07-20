```js
import { useBranch } from "@d2k/react-github";

function MyComponent() {
  const { branch, loading, error } = useBranch("facebook", "react", "master");

  // your component
}
```