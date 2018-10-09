# Tools

# Authorized API access
When you are a SCOAP3 partner it is much easier to harvest the API. When you register as a partner to Tools & unlimited API you will be able to [[generate a token|Tools-&-authorized-API-access#token_generation]] which will allow you to run your API queries as logged-in user. The benefit of this is unlimited* number of records returned by API in one query. Without the token, number of records returned by single query is limited to 10 what forces the user to "scroll through the result pages", generate links to the next page, watchout for the errors and server ban for too many requests.

## Token generation
* Login to the user profile using [the login page](https://beta.scoap3.org/login).
* Go to user profile page by following this [link](https://beta.scoap3.org/account) or click on the link in the top right corner of the repository website.
* Select **Applications** from the menu on the left side of the website.
* Click on the **+ New Token** button in the **Personal access tokens** panel.
* In the form please put the name of the new key and press **Save**
* The newly generated access token will be displayed at the top of the page. [IMPORTANT] Please save it securely, there is no way to retrieve this access token. If you lose it, you will need to create a new one.


_*In practice the number of records is limited to ~10000 due to performance reasons, but this should be more than enough for 99% of users._