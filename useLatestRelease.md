```js
import { useLatestRelease } from "@d2k/react-github";

function MyComponent() {
  const { release, loading, error } = useLatestRelease("facebook", "react");

  // your component
}
```