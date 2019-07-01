### Running tests

#### Run tests with:
```sh
yarn test
```

#### Run tests in watch mode with:
```sh
yarn test:watch
```

#### Run single test in watch mode with:
```sh
yarn test:watch --testFilePattern=FILE_PATTERN --testNamePattern=NAME_PATTERN
```
or

```sh
yarn test:watch -F FILE_PATTERN -t NAME_PATTERN
```

Example:
```sh
yarn test:watch -F Menu -t "passes arbitrary props"
```

### Debugging tests

1. Open `Chrome DevTools` and drag & drop the whole `react/` repo directory there, then click allow

![screen shot 2018-09-03 at 17 19 15](https://user-images.githubusercontent.com/5442794/44995195-37c4b080-afa2-11e8-8795-b32bc342dc30.png)

2. Go to console and run:
```bash
node --inspect-brk node_modules/.bin/jest --runInBand [PATTERN_FOR_TEST_FILENAME]
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; e.g.:
```bash
node --inspect-brk node_modules/.bin/jest --runInBand ChatList*
```

3. Go to `Chrome DevTools` and click on the green button to open `Dedicated DevTools for Node.js`

![screen shot 2018-09-03 at 17 20 20](https://user-images.githubusercontent.com/5442794/44995200-3c896480-afa2-11e8-9ce6-cc6509362f72.png)

4. Press `Ctrl+P` to navigate to your test files, add breakpoints and resume execution