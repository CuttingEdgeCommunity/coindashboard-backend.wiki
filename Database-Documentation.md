For the database we use MongoDB

# Schemas
```
Coins: {
	- ObjectId
	- name
	- symbol
	- image_url
	- genesis_date
	- is_token
	- contract_address
	- links: [{
		- title
		- url
	}]	
	- description
	- quotes: {
		- vs_currency
		- currentQuote: {
			- price
			- deltas: [{
				- interval
				- pct
				- nominal
			}]
			- market_cap
			- 24h_vol
			- last_update
		}
		- chart: [{
			- price
			- timestamp
		}]
	}
}

order: {
	order: [name] : ie. ["bitcoin", "ethereum"]
}
```