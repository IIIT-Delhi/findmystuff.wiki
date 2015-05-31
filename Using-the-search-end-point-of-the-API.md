> First, get a site_id and token by following the instructions [here](https://github.com/IIIT-Delhi/findmystuff/wiki/Adding-404-Easter-Egg-to-your-web-app#steps)

1. Call the endpoint `<site>/LnF404/search/` with the following params (GET/POST):
  -  `id`: Your site id for authorisation
  -  `token`: Your token for authorisation
  -  `query`: The search query
  -  `quantity`(optional): How many search results to return.

2. The JSON response is the same as given [here](https://github.com/IIIT-Delhi/findmystuff/wiki/Adding-404-Easter-Egg-to-your-web-app#sample-response)