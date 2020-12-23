This lambda is written in python and is responsible for detecting if a user on the front end successfully signed into a gmail account they are trying to confirm.

The basic flow of the lambda is:
1. Assume user will not be confirmed (since this lambda is ALWAYS triggered on sign up regardless of whether the user used gmail to sign in).
2. Grab the email from the sign up request.
3. Check if the request has 'validationData' (a reserved key for sign up requests precisely for workflows like this).
4. If the validation data is there then check if the id token from Google is there. This id token is what Google would return from a successful sign in on the frontend.
5.If the id token is there, go check and validate it using Google's API. For security's sake I also check to make sure the email in that id token matches the email that the user is trying to sign up with.
6. If the id token is valid and the emails are equal, then auto confirm the user.

Really pretty simple and slick. The only weird thing I had to do was to check if that email has already been used before. I do this by using the Cognito api call [ListUsers](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_ListUsers.html) to see if any user already has this email. If so I throw an exception.

I built a simple batch file that will run on Windows to build the lambda package. The only requirement is to install 7zip for the command line and of course python/pip.