# ShopCalc 50

Attash Ul Wahab · SP22-BSE-050

The server maps port 8050 to container port 8080. Jenkins uses host port 8080.
For integer inputs, GET /score?x=5 returns 46 because the formula is 7x + 11.
Missing and non-integer inputs return HTTP 400.

## Local build

Use Maven 3.9 and JDK 17.

    mvn clean package
    docker build -t shopcalc-50:local .
    docker run --rm -p 8050:8080 -e REG_NO=SP22-BSE-050 --name shopcalc-50 shopcalc-50:local

## Deployment

On a dedicated lab host, configure Jenkins Pipeline script from SCM with this repository,
branch */main and script path Jenkinsfile. The lab Jenkins controller runs on Java 21,
while Maven targets Java 17 and the application image uses a Java 17 JRE.
The agent needs Git, Maven, Docker access and curl. Run the job once to register
its one-minute SCM poll. Approval expires after ten minutes.
A failed smoke check marks the build failed and requires investigation before another deployment.

## Monitoring

On the x86_64 Amazon Linux host with Ansible installed, run from the repository root.

    sudo ansible-playbook monitoring/site.yml
    sudo ansible-playbook monitoring/site.yml
    curl -fsS http://localhost:9090/api/v1/targets

The second run should report zero changes. Check both jobs after a 20-second scrape interval.
AppDown requires a minute of failed scrapes. HighCPU uses a two-minute average above 70%
for one minute. Keep port 9100 local. Restrict 8050, 8080 and 9090 to your own IP and
22 to the regional EC2 Instance Connect managed prefix list.
