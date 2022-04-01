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

https://documentation.portainer.io/v2.0/stacks/create/#deploy-from-github-repository