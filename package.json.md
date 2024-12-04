```.json
{
	"private": true,
	"scripts": {
		"start": "webpack serve --mode development",
		"build": "npx webpack --mode production; cd ../../../; gulp contrib; cd contrib/widgets/openVizWrapper"
	},
	"devDependencies": {
		"@babel/core": "^7.6.4",
		"@babel/preset-env": "^7.6.3",
		"@babel/preset-react": "^7.6.3",
		"babel-loader": "^8.0.6",
		"core-js": "^3.8.3",
		"css-loader": "^6.8.1",
		"eslint": "^7.16.0",
		"eslint-config-airbnb-typescript": "12.0.0",
		"eslint-config-react-app": "^6.0.0",
		"eslint-plugin-flowtype": "^5.2.0",
		"eslint-plugin-import": "^2.22.1",
		"eslint-plugin-jsx-a11y": "^6.4.1",
		"eslint-plugin-react": "^7.21.5",
		"eslint-plugin-react-hooks": "^4.2.0",
		"file-loader": "^6.1.0",
		"html-webpack-plugin": "^5.3.1",
		"husky": "^8.0.3",
		"lint-staged": "^13.2.1",
		"mini-svg-data-uri": "^1.2.3",
		"papaparse": "^5.3.0",
		"react": "^18.2.0",
		"react-dom": "^18.2.0",
		"@types/react": "^18.0.26",
		"@types/react-dom": "^18.0.9",
		"sass": "^1.32.8",
		"sass-loader": "^11.0.1",
		"style-loader": "^1.3.0",
		"terser-webpack-plugin": "^5.1.1",
		"url-loader": "^4.1.1",
		"webpack": "^5.94.0",
		"webpack-cli": "^4.6.0",
		"webpack-dev-server": "^5.0.4",
		"whatwg-fetch": "^3.6.2"
	},
	"husky": {
		"hooks": {
			"pre-commit": "lint-staged"
		}
	},
	"lint-staged": {
		"./packages/*/src/**/*.{js,jsx,ts,tsx}": [
			"eslint --config .eslintrc.js"
		]
	}
}
```