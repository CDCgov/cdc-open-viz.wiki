- When running a package, you should see the problems panel (next to the terminal) populate with potential fixes. You’ll want to filter this down so that the `./dist` and `./node_modules` folders aren’t showing issues using `​!**/node_modules, !**/dist`​ in the filter panel

- Use `​// eslint-disable-line`​ and `​// eslint-disable-next-line​ sparingly`. You might also want to consider ignoring a single instead of everything ​ie. // `eslint-disable-next-line [rule name here]​`

- Additionally, you can run a dry run to see the same output using:

`npx eslint --fix-dry-run [file_pattern]`

- If you don’t see any errors you should be able to commit without any issues. The husky checks for prettier and eslint should turn green, your code will be formatted and pushed to Github.
