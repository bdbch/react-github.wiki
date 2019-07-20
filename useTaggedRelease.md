```js
import { useTaggedRelease } from "@d2k/react-github";

function MyComponent() {
  const { release, loading, error } = useTaggedRelease(
    "facebook",
    "react",
    "v16.8.4"
  );

  // your component
}
```