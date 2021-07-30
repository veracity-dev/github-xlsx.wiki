# What is GitHub REST API?

GitHub API allows users to interact with GitHub by creating and managing repositories, branches, issues, pull requests, and etc. And also by using the Authenticating Tokens user can do some more advanced actions.

## Preparation

Before Starting You must have proper authentications. The easiest and basic way is to create a Personal access token. You can do that by following the below steps.

First Navigate to the personal access tokens page and generate a new token (Settings > Developer Settings > Personal access tokens > Generate new Token)
Enter the Required Details and You will have a Personal Token as shown in the image below.
(Tip - Remember to give Expiration Date)

<img src = "https://github.com/mathee00/hello-world/blob/main/Images/Pictures%20for%20GitHub%20wiki%20(Starting%20Guide)/Personal%20Access%20Token.jpeg" width = "700">

Now you are Ready to Explore Core REST API concepts.

## Basic GitHub API Commands

1. Getting Your own GitHub User Profile.
```
curl -i -u your_username:your_token https://api.github.com/user
```
Eg:

<img src = "https://github.com/mathee00/hello-world/blob/main/Images/Pictures%20for%20GitHub%20wiki%20(Starting%20Guide)/Own%20User%20Profile.jpeg"
width = "700">

2. View Repositories of an authenticated user
```
curl -i -H "Authorization: token <your_token>" https://api.github.com/user/repos
```
Eg:

<img src = "https://github.com/mathee00/hello-world/blob/main/Images/Pictures%20for%20GitHub%20wiki%20(Starting%20Guide)/All%20Repos.jpeg"
width = "700">

(All your Repositories will be Displayed)

you can also list Repositories of another user
```
curl -i https://api.github.com/users/<user_name>/repos
```

3. Get Issues assigned to you
```
curl -H "Authorization: token <your_token>" https://api.github.com/issues
```
Eg:

<img src = "https://github.com/mathee00/hello-world/blob/main/Images/Pictures%20for%20GitHub%20wiki%20(Starting%20Guide)/Issues%20assigned%20to%20you.jpeg"
width = "700">

4. Create a Repository
```
curl -H "Authorization: token <your_token>" -d '{"name":"Github API Testing"}' https://api.github.com/user/repos
```
Eg:

<img src = "https://github.com/mathee00/hello-world/blob/main/Images/Pictures%20for%20GitHub%20wiki%20(Starting%20Guide)/Create%20Repo.jpeg"
width = "700">

## References 

* [GitHub REST API](https://docs.github.com/en/rest)

## Some useful Links on REST APIs and APIs

* [What is REST API ?](https://www.youtube.com/watch?v=SLwpqD8n3d0)

* [API tutorial for Beginners](https://www.youtube.com/watch?v=GZvSYJDk-us)




