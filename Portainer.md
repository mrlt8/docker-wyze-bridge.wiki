# Add docker-wzye-bridge as a Portainer stack

1. Go to the **Stacks** page
2. Select the **+ Add Stack** button
3. Give your stack a name (e.g. "wyze-bridge")
4. Select **git Repository** under **Build method**
5. Set **Repository URL** as: 
```
https://github.com/mrlt8/docker-wyze-bridge
```
6. Set **Repository reference**
```
refs/heads/main
```
7. Set **Compose path** as:
```
docker-compose.sample.yml
```
8.  Select **Add an environment variable** and set the **name** as `WYZE_EMAIL` and set the **value** as your wyze email
9.  Select **Add an environment variable** again and set the **name** as `WYZE_PASSWORD` and set the **value** as your wyze password
10. Select **Deploy the stack** 

See Portainer documentation for additional info: https://docs.portainer.io/v/ce-2.11/user/docker/stacks/add#option-3-git-repository

# Two-Factor Authentication

If you have Two-Factor Authentication enabled on your wyze account ("Two-Step Verification" in the wyze app), you'll need to enter your verification code when you login.


**Starting with v1.8.7, visiting the WebUI should give you a form where you can submit your 2FA code.**

***


1. Find the _console icon_ in **Quick Actions** for your container (can also be found on the **Container Details** page):

    <img width="108" alt="quick" src="https://user-images.githubusercontent.com/67088095/163510300-dc7736e7-528f-4a17-9a0c-c319ab1c72ff.png">

1. Use the default setting and **Connect**.

1. Add you verification code to the container using:

```bash
echo "123456" > /tokens/mfa_token
```