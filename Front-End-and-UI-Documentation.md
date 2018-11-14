### Data Flow Diagrams for User Stories
https://docs.google.com/presentation/d/1uxOe8rdTY7ACyKw26M1bMXwRdXvOvcxyzIcafWVgWXQ/edit#slide=id.p

### Video on how to Integrate Django to React
https://www.youtube.com/watch?v=08Oulp3OpJA

### S3 Integration
https://medium.com/@omgwtfmarc/deploying-create-react-app-to-s3-or-cloudfront-48dae4ce0af

https://www.fullstackreact.com/articles/deploying-a-react-app-to-s3/

### React Style Guide
https://github.com/airbnb/javascript/tree/master/react

## Component Definitions
`<Index/>` - has store and routes defined in it

- `<HomePage/>` - Go button, advanced, ads, header

- - `<Header/>` - Tabs, Nano banner (name, about nano, etc)

- `<Results/>` - Map, table of results

- - `<Header/>` - Tabs, Nano banner (name, about nano, etc)

- - `<Table/>` - all data about results

- `<NotFoundPage/>` - Map, table of results

## State
- `Active Page`
- `Request / Response state`
- `All result table data (array of objects)`
- - `Hash`
- - `Timing`
- - `Origin and Destination`
- - `Amount sent`

## Reducers

## Actions

## Selectors

## Styles

## Tests

## Visuals
- Spinner: https://codepen.io/anon/pen/YJRvjJ

## Endpoints

Two endpoints - generate and request

`transactions/send`
All request to this endpoint are a JSON with one key.
{
        transactions: [
		{
			originNodeId: 1,
			destinationNodeId: 2
		},
                {
			originNodeId: 56,
			destinationNodeId: 82
		}
	]
}

1. No params {originNodeId: null, distinationnodeid: null} = random
2. {originNodeId: 123, destinationNodeId: 234} two selected
3. [{}., {}, …. {}] number specified by user

We are given back a single ID and an array of all the transactions that will happen
{id, [{to, from, amount}...{}]}

Both are still posts



