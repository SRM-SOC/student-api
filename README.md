# student-api

## Run locally

Install Node.js 22 with npm. From the repository root, run these commands to install the locked dependencies, compile TypeScript, and start the server.

```sh
npm ci
npm run build
npm start
```

Keep the server running and open [http://localhost:3000/](http://localhost:3000/) in a browser, or run the following command in a second terminal.

```sh
curl http://localhost:3000/
```

## Check the response

`GET http://localhost:3000/` should return HTTP 200 and this JSON body.

```json
{"message":"Student API v1.0","status":"running"}
```

Press Ctrl+C in the server terminal to stop the API.
