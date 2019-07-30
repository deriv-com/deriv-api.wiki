# Table of contents

  - [Deriv API](#deriv-api)
    - [API instantiation](#api-instantiation)
      - [Examples](#examples)
        - [Passing a `connection`](#passing-a-connection)
        - [With endpoint and app_id](#with-endpoint-and-app-id)
    - [Asynchronous Requests](#asynchronous-requests)
      - [High-level API](#high-level-api)
      - [Low-level API](#low-level-api)
    - [API Methods](#api-methods)
        - [ticks](#ticks)
        - [candles](#candles)
        - [contract](#contract)
        - [underlying](#underlying)
        - [account](#account)
        - [assets](#assets)
        - [websiteStatus](#websitestatus)
  - [Usage examples](#usage-examples)
    - [Short examples](#short-examples)
      - [Authenticate to an account using token](#authenticate-to-an-account-using-token)
      - [Get all the assets info](#get-all-the-assets-info)
      - [Ask for an specific underlying](#ask-for-an-specific-underlying)
      - [Get a contract group by its name](#get-a-contract-group-by-its-name)
      - [Get supported durations for a contract group](#get-supported-durations-for-a-contract-group)
      - [Create a datepicker for forward starting sessions](#create-a-datepicker-for-forward-starting-sessions)
    - [Examples with more details](#examples-with-more-details)
      - [An account object](#an-account-object)
      - [Create an underlying and get all the ticks history for showing on a chart](#create-an-underlying-and-get-all-the-ticks-history-for-showing-on-a-chart)
      - [Create a contract if trading is allowed for an underlying](#create-a-contract-if-trading-is-allowed-for-an-underlying)
  - [Draft for ContractOptions](#draft-for-contractoptions)
    - [Example of accessing the contract options](#Example-of-accessing-the-contract-options)
    - [React render example](#react-render-example)
  - [UML diagram of classes](#uml-diagram-of-classes)

# Deriv API

## API instantiation

You can either create an instance of `WebSocket` and pass it as `connection` or
pass the `endpoint` and `app_id` to the constructor to create the connection for
you.

If you pass the `connection` it's up to you to reconnect in case the connection
drops (cause API doesn't know how to create the same connection).

### Examples

#### Passing a `connection`

```js
const connection = new WebSocket('wss://frontend.binaryws.com/websockets/v3?l=EN&app_id=1234');
const api = new DerivAPI({ connection });
```

#### With endpoint and app_id

```js
const api = new DerivAPI({ endpoint: 'frontend.binaryws.com', lang: 'EN', app_id: 1234 });
```

## Asynchronous Requests

### High-level API

This level of API provides abstract objects that are populated using the data received from one or more calls to the WebSocket API. The advantage of using these objects is that they're not expected to change after the underlying API calls are changed.

They're also designed to be usable by the Front-end applications and hide many complexities of dealing with data and call handling.

There are two types of abstract objects you can request from the API, `Immutable` and `Stream`, the main difference is that `Streams` provide `onUpdate` to subscribe to changes: 

```javascript
// Request the balance stream from the API
const balance = await account.balance();

el_balance_view.setBalance(`${balance.currency} ${balance.format}`);

// onUpdate accepts an optional callback and returns an RxJS Observable
balance.onUpdate(updateBalanceView).subscribe(console.log);

// Updates are reflected to the balance object automatically
console.log(`New balance: ${balance.currency} ${balance.format}`);
```

`Stream` objects subscribe to the related calls and keep their data up-to-date at any given time, making it easier to use with `MobX observables` or any other library that can listen on variable changes.

`onUpdate` accepts an optional callback, which if passed will be called with the updated abstract object (not the API response). It also always returns an `RxJS Observable` which is a stream of updates to the abstract object (again, note that this is not the response from the API).

`Immutable` objects don't have `onUpdate` and they're not expected to change during a normal session of the API usage:

```javascript
// Account is an Immutable object, therefore won't change
const account = await api.acccount(token);

const { loginid, email } = account;

// Account also provides a balance stream
const balance_stream = await account.balance();
```

### Low-level API

You'd create a low-level API instance with the same arguments as the high-level API:

```js
const api = new DerivAPIBasic({ endpoint: 'frontend.binaryws.com', lang: 'EN', app_id: 1234 });
```

To interact with the API through the API calls, this is tightly coupled with the WebSocket API and will change with every change to the API, therefore is not preferred to be used directly in Front-end applications.

There are two async operations available, `subscription` and `request`. A `request` is a one-off async request sent and the result is a `Promise` that resolves to the response of that request:

```javascript
// balance is the API response for current balance
const { balance } = await api.balance();
```

On the other hand, a `subscription` is handled through two different calls: `subscribe` and `subscribeWithCallback`. The subscribe call returns an `RxJS Observable` which returns subscriptions responses or errors, as defined by the `RxJS` API. As suggested by the name, `subscribeWithCallback` calls the callback passed to it with the responses received from the API:

```javascript
// With RxJS: store the last two balance responses in an Array
const last_two_balances = api.subscribe({ balance: 1 }).pipe(take(2), toArray()).toPromise();

// Callback: print the balance responses
api.subscribeWithCallback({ balance: 1 }, console.log);
```

## API Methods

All API methods are asynchronous, they return a `Promise` that will resolve to
an abstract object with the requested data and `onUpdate()` which receives the
updated instance on every update of that object either through a callback
passed to `onUpdate()` or as an observer listening on the observable returned
by `onUpdate()` (if no callback is specified).

#### ticks

```js
const range = { start: await api.time - 10, end: await api.time };

// a ticks object you can get the ticks from or listen to updates
const ticks = await api.ticks('R_100');

// By default the last 1000 ticks
const list_of_ticks = ticks.list;
const list_of_old_ticks = await ticks.history(range);

// Get the tick updates with a callback
ticks.onUpdate(tick => /* updates for the ticks */);


// Get the tick updates with an observable
ticks.onUpdate().subscribe(tick => /* updates for the ticks */);
```

#### candles

```js
// Same as ticks, default is the last 1000 1min candle
// either 'R_100' or { symbol: 'R_100', granularity: ... }
const candles = await api.candles('R_100');

const candle = candles.list.slice(-1)[0] // current

candles.onUpdate(candle => {
    chart.add(candle);
})
```

#### contract

```js
const contract = await api.contract({
    contract_type: 'call',
    symbol: 'R_100',
    duration: 1,
    duration_unit: 't',
    ...contract_options
});

contract.onUpdate().subscribe(contract => {
    if (contract.is_sold) {
        sell_pop_up.set(contract);
    }
});
```

#### underlying

```js
const underlying = await api.underlying('R_100');

// You can also call ticks and candles related calls on an underlying instance
const ticks = await underlying.ticks();

// You can create a contract from an underlying
const contract = await underlying.contract(contract_options);
```

#### account

```js
const account = await api.account('AccountToken');
const balance = account.balance;

// You can create a contract from an account instance
const contract = await account.contract(contract_options);

const transactions = await account.transactions();

transactions.onUpdate(console.log)
```

#### assets

```js
const assets = await api.assets();
if (!assets.underlyings.find(u => u.symbol === 'R_100').is_trading_suspended) {
    const contract = await api.contract(contract_options);
    // The rest
}
```

#### websiteStatus

```js
const website_status = await api.websiteStatus();

website_status.onUpdate(({ status, is_website_up, limits }) => {
    console.log(`Website is ${status}`);

    console.log('limits: %s', limits);
})
```

# Usage examples

## Short examples

```js
const api = new DerivAPI(/* options here */);
```

### Authenticate to an account using token

```js
const accout = await api.account('YourToken');
```

### Get all the assets info

```js
const assets = await api.assets();

assets.open_markets.forEach(market => {
    console.log('Market %s is open', market.name.full);
});
```

### Ask for an specific underlying

```js
const underlying = await api.underlying('R_100');
```

### Get a contract group by its name

```js
const { callput } = underlying.contract_groups;
```

### Get supported durations for a contract group

```js
const { min: duration, unit: duration_unit } = callput.duration.tick;
```

### Create a datepicker for forward starting sessions

```js
const { forward_sessions } = callput;

const [ first_session ] = forwardSessions;

const $el = <input type="date" value={await api.time} min={first_session.open.value} max={first_session.close.value}>
```

## Examples with more details

### An account object

```js
const account = await api.account('YourToken');

// Loop through all associated accounts and print whether they're virtual
account.siblings.forEach(u => {
    console.log('Is %s virtual? %s', u.loginid, u.is_virtual);
});

const sibling = await account.siblings[0].switch();

// account.balance is not available anymore.

const balance = sibling.balance;

console.log('%s has %s %s', sibling.loginid, balance.currency, balance.format);

balance.onUpdate(({ account: { loginid }, currency, format }) => {
    console.log('%s has now %s %s', loginid, currency, format);
});
```

### Create an underlying and get all the ticks history for showing on a chart

```js
const underlying = await api.underlying('R_100');

const ticks = await underlying.ticks();

ticks.onUpdate(tick => {
    // Update chart info with the new ticks
    chart.show(tick);
});

// Initialize the chart with the list of ticks available
chart.init(ticks.list);
```

### Create a contract if trading is allowed for an underlying

```js
const underlying = await api.underlying('R_100');

if (underlying.is_trading_suspended) {
    console.log('Trading is suspended for %s', underlying.name.full);
} else {
    // Get the contract group for Rise/Fall
    const callput = underlying.contract_groups.callput;

    // Get the duration allowed for tick contracts
    const { value: duration, unit: duration_unit } = callput.durations.tick.min;

    const [contract_type] = callput.contract_types;

    const contract = await api.contract({
        symbol: underlying.symbol,
        contract_type,
        duration,
        duration_unit,
    });
}
```

# Draft for ContractOptions

Every contract option, has a few objects of available options, which can be used to
select a different configuration of a trade.

The keys in those objects are ordered in a way that are suitable to show in UI.

For example:

```javascript
const option = contract_options.categories.higher_lower;
// category === 'higher_lower'
const { category } = option;
```

This syntax makes it easier for both UI and bots to access different categories
and set their desired values.

### Bot example

```javascript
const option = contract_options
                  .categories.higher_lower
                  .bases.stake
                  .durations.seconds
                  .currencies.usd;
option.amount.value = 10;
await api.buy(option);
```

### UI example (React)

Each option has its field set to the value related to that option key, overriding
the current `contract_options` in the state should switch to the new option.

Handling the change in a field (e.g. `amount.value` of an option could be handled
by making a two-way binding with the field and the store, or by calling `forceUpdate()`
to let React know it needs to re-render. 

```javascript
  // in the component class
  updateOptions(contract_options) {
    this.setState({ contract_options });
  }  

  // Render function
  const { contract_options } = this.state;

  Object.values(options.categories).map(option => {
    const { category } = option;

    return <input
             type="radio"
             name="contract_category"
             value={contractCategoryToName(category)}
             checked={ category === contract_options.category }
             onChange={this.updateOptions(option)}
	   />
  });
```

## Example of accessing the contract options

```javascript
const { contract_options } = R_100;

// To populate UI dropdowns, checkboxes, etc.
// All contain an object containing the name of the option to the option object mapping
const {
  categories,
  expiry_types,
  start_sessions,
  duration_units,
  currencies,
  bases,
} = contract_options;

// These are the fields that can be selected to differentiate between contract options
const {
  contract_type,
  start_type,
  is_forward_starting,
  start_session,
  start_time, // accepts setting start time
  expiry_type,
  is_date_expiry,
  expiry_time, // accepts setting expiry time
  duration, // accepts setting duration value
  basis,
  currency,
  amount, // accepts setting amount values
} = contract_options;
```

## React render example

```javascript
// in the render function

const { contract_options } = this.props;

<form onSubmit={ this.buy() }>
  Object.values(contract_options.categories).map(option => {
    const { category } = option;

    return <input
             type="radio"
             name="contract_category"
             value={contractCategoryToName(category)}
             checked={category contract_options.category}
             onChange={this.updateOptions(option)}
		   />
  });

  <dropdown>
    {t('Start date:')}
    Object.values(contract_options.start_sessions).map(option => {
      const { start_session } = option;

      return <option
               selected={ start_session === contract_options.start_session }
               onChange={this.updateOptions(option)}
             >
               {translateStartSession(name)}
  		   </option>
    });
  </dropdown>

  if (contract_options.is_forward_starting) {
    {t('Start time:')}
    <Datepicker
	  min={contract_options.start_time.min}
	  max={contract_options.start_time.max}
	  value={contract_options.start_time.epoch}
      onUpdate(this.updateStartTime())
    />
  }

  Object.values(contract_options.expiry_types).map(option => {
    const { expiry_type } = option;

    return <input
             type="radio"
             name="expiry_type"
             value={expiry_type === 'duration' ? t('Duration') : t('End time')}
             checked={ expiry_type === contract_options.expiry_type }
             onChange={this.updateOptions(option)}
		   />
  });

  if (contract_options.is_date_expiry) {
    {t('End Time:')}
    <Datepicker
	  min={contract_options.expiry_time.min}
	  max={contract_options.expiry_time.max}
	  value={contract_options.expiry_time.epoch}
      onUpdate(this.updateEndTime())
    />
  } else {
    {t('Duration')}
    <dropdown>
      Object.values(contract_options.duration_units).map(option => {
        const { duration: { unit } } = option;
        return <option
                 selected={  }
                 value={ unit === contract_options.duration.unit }
                 onChange={this.updateOptions(option)}
               >
                 {translateUnit(unit)}
			   </option>
      });
    </dropdown>

    <input
      type="range"
      min={ contract_options.duration.min }
      max={ contract_options.duration.max }
      value={ contract_options.duration.value }
      onUpdate={this.updateDuration()}
      class="slider"
    />
  }

  {t('Basis:')}
  Object.values(contract_options.bases).map(option => {
    const { basis } = option;
    <input
      type="radio"
      name="basis"
      value={basis === 'stake' ? t('Stake') : t('Payout')}
      checked={ basis === contract_options.basis }
      onChange={this.updateOptions(option)}
    />
  });

  {t('Amount')}
  <dropdown>
    Object.values(contract_options.currencies).map(option => {
      const { amount: { currency } } = option;

      return <option
               selected={ currency === contract_options.amount.currency }
               value={ currency }
               onChange={this.updateOptions(option)}
             >
               {translateCurrency(currency)}
  		   </option>
    });
  </dropdown>
  <input type="number" min={amount.min} step="0.01" max={amount.max} value={amount.value} />

  Object.values(contract_options.contract_types).map(option => {
    const { contract_type } = option;
    return <button
             type="submit"
             onClick={ this.updateOptions(option) }
           >
             {translateContractType(contract_type)}
           </button>
  });
</form>
```

# UML diagram of classes

Each font face indicates a different type of field:

**Bold**: a link to another class object(s)

endingWithParenthesis(): A method name, usually doing some action on the object

normal_properties: The snake case name of a property accessible from the object

![Deriv API UML Diagram](https://github.com/binary-com/deriv-api/wiki/files/Deriv%20API%20UML.png)
