```js
import { useBranches } from "@d2k/react-github";

function MyComponent() {
  const { branches, loading, error } = useBranches("facebook", "react");

  // your component
}