# Techery proxy service

## Core principles:
QA team define all necessary services that should be proxied in the Proxy service. After that all .env configs should be changed with new proxy urls. In this state our environment will work as is without changes.
If one of external services works incorrectly, we can stub it without reloading our main application or its microservices.
In future will be possible to create checks for endpoints that will notify about incorrect contract form third party services.


## API description: 


### **/services (or /rules ?)**

**GET**

Return all existing services in the proxy.

**POST**

Create a proxy rule for new service.
{
name: "merchant-service-preprod",
proxyHost:  "merchant-service-preprod.proxy.io:5050",
targetUrl: "http://techery-dt-preprod.techery.io:3020"
}


### /services/{id}


**GET**
Return detailed information about proxy rule with provided {id}.

**PUT**
Update proxy rule

**DELETE**
Remove rule


### /services/{id}/stubs

**GET**
Return all existing stubs for service with {id}

**POST**
Create stub for service


`{ `
  	`request: {`
                `path: “/memberVideos”,`
  		`method : “POST”`
	`},`
  	`response: {`
                `body: “{test: ‘test’}”,`
                `status: 200,`
		`headers:  []`
	`}`
`}`

**DELETE**
Delete stub