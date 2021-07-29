### First install API connector.
![99](https://user-images.githubusercontent.com/79473294/127426005-7f4784b0-3ec0-4e23-b4be-5d3c5955af62.JPG)

## Connect to the GitHub API
1)Open up Google Sheet and click Add-ons>API connector>Manage Connections.

2)Find GitHub and click 'connect' in the list of available connections.

![123](https://user-images.githubusercontent.com/79473294/127555149-854a4e23-59e3-4eb5-9997-a4baf6bca391.JPG)

3)Then you have to approve the connection by clicking Authorize
![Capture](https://user-images.githubusercontent.com/79473294/127426957-730dc25b-1c7e-49a9-aebf-a02f997db287.JPG)

4)Then you'll be returned to your Google Sheet, and you can verify that your GitHub connection is active.

![1234](https://user-images.githubusercontent.com/79473294/127426445-02dce79e-0c3d-44dd-85a1-b757c0eb70a8.JPG)

## Create your API Request URL; (API root+ Endpoint+ Parameter)
`https://api.github.com/search/repositories?q=google tag manager`

### Pull GitHub API data into sheets
#### * Open up Google sheets and click Add-ons>API connector>Open & Enter URL into API Connector as below.
![8](https://user-images.githubusercontent.com/79473294/127559290-8a2b07f6-899c-497e-9a6f-d2bcb5a1ed89.JPG)

#### * Select GitHub for OAuth2 Authentication and click Set current to use current tab as destination.
#### * Name your request and Run, then GitHub data populate your Google sheet.
![679](https://user-images.githubusercontent.com/79473294/127560742-5917b686-e090-470d-b88b-bd47177616d3.JPG)

