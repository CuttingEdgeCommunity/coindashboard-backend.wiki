# Swagger
[Swagger](http://52.149.99.13/api/swagger-ui/index.html#/)

# EndPoints
## GET
### api/coins/{name}/marketdata
	query params:	
		vs_currency:
			type: string 
			description: currency for comparison
			required: false
			default: “usd”
	parameter validation:
		name: not blank, max size: 50
		vs_currency: not blank, max size: 10	
	return: 
		200: coinMarketData
		400: example: "name has to be smaller or equal to 50 characters"
		404: {error: error message}
			example: {error: “Could not find coin: sadf”}

### api/coins/{name}/chart
	query params:
		chart_from:
			type: long 
			description: timestamp start for the chart 
			required: false
		chart_to:
			type: long
			description: timestamp end for the chart
			required: true
	parameter validation:
		name: not blank, max size: 50
		chart_from, chart_to: 0 <= timestamp <= current time in milliseconds from epoch
	return: 
		200: List<Price>
		400: example: "Timestamp must be in range from epoch to now"
		404: {error: error message}
			example: {error: “Could not find coin: sadf”}
### api/coins/{name}
	parameter validation:
		name: not blank, max size: 50
	return: 
		200: CoinDetails
		400: example: "name has to be smaller or equal to 50 characters"
		404: {error: error message}
			example: {error: “Could not find coin: sadf”}
### api/coins 
	query params: 
		take: 
			type: int 
		page: 
			type: int
	parameter validation:
		take: <= 0 <= 300
		page: >= 0
	return: 
		200: List<CoinInfo>
		400: "Take has to be bigger or equal to 0"
		404: {error: error message}

### api/coins/search/{regex}
	parameter validation:
		regex: not blank, max size: 50
	return: 
		200: List<CoinSearchResult>
		404: {error: error message}

# Data templates
### CoinMarketData
	name:
		type: String
		example: "Bitcoin"
		description: Unique name of the cryptocurrency
	symbol:
		type: String
		example: "btc"
	current_quote:
		type: Quote

### Quote
	price:
		type: double
	deltas:
		type: List<Delta>
	market_cap:
		type: double
	24h_volume:
		type: double
	last_update_timestamp:
		type: Long
### Price
	price: 
		type: double
	timestamp:
		type: long

### Delta
	interval:
		type: enum
		values: ONE_HOUR, FOUR_HOUR, ONE_DAY, SEVEN_DAY, THIRTY_DAY
	pct_change:
		type: double
	nominal_change:
		type: double

### CoinDetails
	name:
		type: String
	symbol:
		type: String
	image_url:
		type: String
	genesis_date:
		type: long
	is_token: 
		type: bool
	contract_address:
		type: String
	links:
		type: List<Link>
	description:
		type: String

### Link
	title:
		type: String
	url:
		type: String

### CoinInfo
	name:
		type: String
	symbol:
		type: String
	image_url:
		type: String
	current_quote:
		type: Quote

### CoinSearchResult
	name:
		type: String
	symbol:
		type: String
	image_url:
		type: String
	marketCapRank:
		type: int

	
