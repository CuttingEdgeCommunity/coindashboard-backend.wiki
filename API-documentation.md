# Swagger
[Swagger](https://app.swaggerhub.com/apis-docs/JOACHIMSZEWIOR/SIP-Blockchain/1.0.0#/CoinInfo)

# EndPoints
## GET
### api/coins/{name}/marketdata
	query params:	
		vs_currency:
			type: string 
			description: currency for comparison
			required: false
			default: “usd”
	return: 
		200: coinMarketData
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
	return: 
		200: List<Price>
		404: {error: error message}
			example: {error: “Could not find coin: sadf”}
### api/coins/{name}
	return: 
		200: CoinDetails
		404: {error: error message}
			example: {error: “Could not find coin: sadf”}

### api/coins 
	query params: 
		take: 
			type: int 
		page: 
			type: int
	return: 
		200: List<CoinInfo>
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



	
