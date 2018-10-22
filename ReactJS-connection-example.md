```bash
yarn add lokka lokka-transport-http
```

```javascript
import Lokka from 'lokka';
import Transport from "lokka-transport-http";

const client = new Lokka({
  transport: new Transport("http://localhost:7000/graphql")
});

client
  .query(
    `
query {
  allTests(last:1) {
    edges {
      node {
        name
      }
      cursor
    }
  }
}
`
  )
  .then(result => {
    console.log(result);
  });
```
