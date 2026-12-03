# Stunnel HTTPS Appliance

### Easy way to add SSL to your webapps

The first thing you need to do is to load all of your certs into an environment variable which we'll call CERTS. Since the PEM format contains spaces and carriage returns, it is necessary base64 encode the certs.  All of this is very simple, here is and example:

```bash
cat server.key > combined.pem
cat ca.cert >> combined.pem
cat ca.cert2 >> combined.pem
cat server.cert >> combined.pem
export CERTS=$(cat combined.pem |base64)

```
Now you can use the env variable $CERTS in the docker commands like examples below:

##### Environment Variables in the container.  All optional when used to link to a different container.
```bash	
DESTINATION_PORT="" #You can be used to help determine the correct port when linked container exposes multiple ports. 
DESTINATION= "tcp://xxxx.xxx.xxx.xxx:PORT"
```

##### Using variable:
```bash
#In this example we are listening on port 443, and then connect to the locally running docker host on port 8080.
docker run -it -d -p 443:443 --name ssltunnel -e "DESTINATION_PORT=8080" -e "CERTS=$CERTS" melaraj/stunnel
#Here we are listening on port 443 encrypted and then out to myserver.mydomain.com on port 8080
docker run -it -d -p 443:443 --name sslForRemote -e "DESTINATION=tcp://myserver.mydomain.com:8080" melaraj/stunnel
```

##### Linking to other containers:
```bash
docker run -d -it --name webapp tomcat:8-jre8
docker run --link webapp:dest -d -it --name ssltunnel -p 443:443 -e "CERTS=$CERTS" melaraj/stunnel
```
Stunnel is now listening on port 443 and forwarding to port 8080 on tomcat.

Enjoy! 

<!-- code-compliance-agent:start -->
## Code compliance

_Last reviewed by CodeComplianceBatchAgent on 2026-12-03 17:22:45 UTC._

**Reliability score: 82/100 (High)**
- **Breaking risk:** Low. The base moves within Alpine 3.22 (3.22.2 running, now pinned to 3.22.7) and every package stays on its Alpine 3.22 branch version; stunnel stays at 5.75 and bash at 5.2.37. The image was assembled without Docker, so the real `docker build` first runs in the ecs-stunnel pipeline.
- **Likely bugs:** None expected. A candidate image on the new base ran `stunnel -version` and passed TLS 1.2 and TLS 1.3 traffic through a test tunnel. The arm64 image was not assembled here; its Alpine 3.22 package versions are the same.
- **Reliability:** The repository has no tests and no CI. The ecs-stunnel pipeline builds the image but deploys no ECS service, so the agent cannot verify a deployment of this change.

**Recommendations**

- Add an ECS deploy action to the ecs-stunnel pipeline (or a deploy workflow) so a merge to Development can be verified on the running services.
- Keep the base pinned to a specific Alpine version instead of `alpine:3`, so each rebuild is reproducible and reviewable.
- Consider removing the `edge/testing` repository line from the Dockerfile; none of the installed packages come from it.
<!-- code-compliance-agent:end -->
