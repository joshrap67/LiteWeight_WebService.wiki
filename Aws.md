AWS is used for hosting this web service. AWS has a free tier and given the low traffic of the application, this free tier should never actually be exceeded. A handful of AWS services are used. Below are a list of them and a brief overview of how they are used.

## Lambda
AWS Lambda is a serverless compute service that allows for code to be run on demand instead of always having a container running (like ECS for example). This is ideal for an app like this with low traffic as you will only be billed for how actual requests instead of idly waiting. All lambda needs is the source code and a reference to the entry point of the program (called the "handler").

The web service is compiled into a jar using maven, and then uploaded to lambda. This service utilizes a proxy endpoint, so there is only one lambda function for the actual webservice.

There is another lambda written in python that is responsible for being a pre-sign-up trigger for Cognito. It verifies a google id token if it is present and if the token is valid it auto confirms the user.

The on demand feature of Lambda comes at a price though through "cold starts" as there is an increase in latency when a request comes in that initializes a new lambda instance. To mitigate this, this webservice utilizes cloudwatch (see below) to have a fake request hit the endpoint once every five minutes, twice. It is done twice to ensure that two containers are always up and running. This is a very effective solution to dealing with cold starts, even though it is a little undesirable to waste requests. Still, the cold start requests only add up to about 1% of the free requests allowed by Lambda.