This page is to collect links of errors and questions that have been solved or answered.

# Errors

## aws-amplify

## aws-amplify-react

## aws-amplify-react-native
#### React Native Error: evaluating 'global.TYPED_ARRAY_SUPPORT'
https://github.com/aws/aws-amplify/issues/803

# Questions

## aws-amplify

### Auth

#### Will Amplify automatically refresh the session?
Yes. When you call `Auth.currentSession()`, Amplify will try to get a session from local storage. If the session is not valid or expired, Amplify will refresh the Cognito session automatically with a valid refresh token. The refresh token itself is not refreshed automatically.

https://github.com/aws/aws-amplify/issues/446

#### Will Amplify automatically refresh the AWS credentials?
Yes, when you call `Auth.currentCredentials()`, it will go through those steps:

For Cognito:
1. Amplify will first look into the memory to find the credentials
2. If the credentials exists in the memory and not expired, directly return it.
3. If not, Amplify will try to get a valid jwt token from current session.
4. With the valid jwt token Amplify will get a new Credentials for you from Cognito federated identity pool.

For Facebook/Google:
1. Amplify will first look into the memory to find the credentials
2. If the credentials exists in the memory and not expired, directly return it.
3. If not, Amplify will try to get a valid jwt token from Facebook/Google SDK. (only in web)
4. With the valid jwt token Amplify will get a new Credentials for you from Cognito federated identity pool.

#### How to persist Auth state if not using aws-amplify-react?
https://github.com/aws/aws-amplify/issues/812

#### Is there a way to listen on auth events like `signIn`, `signOut`, `signUp`?
Yes. https://aws.github.io/aws-amplify/media/hub_guide#listening-authentication-events

#### How to get user info created by social login(federarted provider) in user pool?
https://github.com/aws/aws-amplify/issues/1022

## aws-amplify-react

### Auth

#### Why do Authenticator and withAuthenticator behave inconstently?
https://github.com/aws/aws-amplify/issues/819

#### I'm using Authenticator from aws-amplify-react , however I don't want to force user to login first, some content should be available to user without login. So I only want to show the login screen once user click some action/link.

https://github.com/aws/aws-amplify/issues/924

## aws-amplify-react-native