```.js
import 'core-js/stable';
import 'regenerator-runtime/runtime';
import React, { StrictMode } from 'react';
import { render, unmountComponentAtNode } from 'react-dom';

import Wrapper from './Wrapper';


const loadViz = () => {
	const vizContainers = Array.from(document.querySelectorAll('.wcms-viz-container'));

	vizContainers.forEach((container) => {
		// Remove existing if there is one so you can start fresh
		unmountComponentAtNode(container);

		// Grab data attributes from the container we're going to be rendering inside of and set defaults.
		let {
			configUrl: relativePath = null,
			host: hostName = null,
			standalone = false,
			language = 'en',
			config = null,
			editor: isEditor = false,
		} = container.dataset;
		let constructedURL = null;
		let sharePath = container.getAttribute('data-sharepath');

		//If we are not in the context of syndication, use the current host, not the data-host attribute value
		if (!document.body.classList.contains('syndicated-content')) {
			hostName = location.host;
		}

		// Transform values to type boolean
		standalone = standalone === 'true';

		// Only allow URL properties if we're running this in standalone mode (widget loader or development environment.)
		if (true === standalone) {
			const params = new URLSearchParams(window.location.search);

			// Set Editor Flag
			if ('true' === params.get('editor')) {
				isEditor = true;
			}

			let queryStringRelativePath = params.get('configUrl');
			let queryStringHostName = params.get('host');
			let queryStringSharePath = params.get('sharePath');

			let queryStringConfigURL = `https://` + queryStringHostName + queryStringRelativePath;

			// Config file load method: URL parameter
			if (queryStringHostName && queryStringRelativePath) {
				const configURLObject = new URL(queryStringConfigURL);

				// We can load URLs this way from either cdc.gov or localhost for local development.
				if (true === configURLObject.hostname.endsWith('cdc.gov') || 'localhost' === configURLObject.hostname) {
					constructedURL = queryStringConfigURL;
				} else {
					const errorMsg = new Error(
						'Invalid JSON file provided to URL query. Must be from cdc.gov or localhost.'
					);
					throw errorMsg;
				}
			}
		}

		// If we received a config instead of the URL
		if ('string' === typeof config) {
			config = JSON.parse(config);
		}

		if (null === config && null !== relativePath) {
			constructedURL = `https://` + hostName + relativePath;

			try {
				const configURLObject = new URL(constructedURL);

				configURLObject.protocol = window.location.protocol;
				constructedURL = configURLObject.toString();
			} catch (err) {
				new Error(err);
			}
		}

		if (constructedURL && window.hasOwnProperty('CDC') && standalone) {
			initMetrics(constructedURL);
		}

		render(
			<StrictMode>
				<Wrapper
					language={language}
					configURL={constructedURL}
					config={config}
					isEditor={isEditor}
					sharePath={sharePath}
				/>
			</StrictMode>,
			container
		);
	});
};

// Assign to CDC object for external use
window.CDC_Load_Viz = loadViz;
// Call on load
if (document.readyState !== 'loading') {
	loadViz();
} else {
	document.addEventListener('DOMContentLoaded', function () {
		loadViz();
	});
}
```