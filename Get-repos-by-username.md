# Get repos by username

```js
import { useRepos } from "@d2k/react-github";

function MyComponent() {
  const { repos, loading, error } = useRepos("nat");

  // your component
}
```