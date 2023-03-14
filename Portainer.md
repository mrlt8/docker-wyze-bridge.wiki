# Add docker-wzye-bridge as a Portainer stack

1. Go to the **Stacks** page
2. Select the **+ Add Stack** button
3. Give your stack a name (e.g. "wyze-bridge")
4. Copy the contents from the [docker-compose sample](https://raw.githubusercontent.com/mrlt8/docker-wyze-bridge/main/docker-compose.sample.yml) and paste it into Web editor and update the required information.
5. Select **Deploy the stack** 

See Portainer documentation for additional info: https://docs.portainer.io/user/docker/stacks/add#option-1-web-editor

# Two-Factor Authentication

If you have Two-Factor Authentication enabled on your wyze account ("Two-Step Verification" in the wyze app), you'll need to enter your verification code when you login.


**Starting with v1.8.7, visiting the WebUI should give you a form where you can submit your 2FA code.**

***


1. Find the _console icon_ in **Quick Actions** for your container (can also be found on the **Container Details** page):

    <img width="108" alt="quick" src="https://user-images.githubusercontent.com/67088095/163510300-dc7736e7-528f-4a17-9a0c-c319ab1c72ff.png">

1. Use the default setting and **Connect**.

1. Add you verification code to the container using:

```bash
echo "123456" > /tokens/mfa_token.txt
```