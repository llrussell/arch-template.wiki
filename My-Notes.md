My Tech Notes
DOCKER ——————————————— docker push localhost:5000/test-img
docker services typically located at: /usr/lib/systemd/system/docker.service or /etc/systemd/system/docker.service.d
command to see docker deamon status: systemctl status docker.service
show environment paths:
systemctl show --property=FragmentPath docker
command to start docker registry
docker run -d -p 5000:5000 --restart=always --name registry -v /opt/docker-data/ registry:/var/lib/registry registry:2
Add to allow local access to docker engine by non-privileged users : -H tcp:// 0.0.0.0:4243 Enable Docker Remote API
All the docker configurations are resent in /etc/init/docker.conf file. In that file, there is a DOCKER_OPTS parameter.
Open the docker.conf file, search for DOCKER_OPTS and add values as shown below.
DOCKER_OPTS='-H tcp://0.0.0.0:4243 -H unix:///var/run/docker.sock'
The above command will bind the docker engine server to the Unix socket as well on TCP port 4243. “0.0.0.0” means, docker engine accepts connections from all IP addresses.
Now for all the changes to take place, you need to restart the docker service. Execute the following command to do that.
sudo service docker restart
Test using curl
Get the IP address of your docker host where you enabled remote API
and execute the following command from any terminal which
supports curl.
Note: replace the IP with your Docker host IP
curl -X GET http://192.168.5.5:4243/images/json
The above command will output all the images in your docker host in JSON format.
insecure registry settings --insecure-registry [IP]:5000
//ss is the replacement for netstat ss -ltn
ssh-keygen -t dsa netstat -tupln | grep 5000
To open a port using firewalld.
firewall-cmd --zone=public --add-port=5000/tcp --permanent
To open a port using iptables
-A INPUT -m state --state NEW -m tcp -p tcp --dport 8080 -j ACCEPT service iptables restart
Don’t do Docker in Docker
By having either the Jenkins master or slave in a container, one might assume that I’d need to run the container in privileged mode and doing the whole “Docker-in-Docker” thing. I’m not. Jérôme Petazzoni published very informative post titled “Using Docker-in- Docker for your CI or testing environment? Think twice.” You should read it. The rest of this post assumes that you did.
If you’re still using a copy of the wrapdocker script, you should ask yourself “why?”. It’s much simpler to do something like so:
docker run -v ${JENKINS_HOME}:/var/jenkins_home \ -v /var/run/docker.sock:/var/run/docker.sock \
-v $(which docker):/bin/docker -p 8080:8080 \
-p 50000:50000 damnhandy/jenkins
This will bring up Jenkins and it will be able to call the docker command and do everything a “Docker-in-Docker” set can do. There’s no need for privileged mode or the wrapdocker script.
set volume to: /var/run/docker.sock:/var/run/docker.sock
SCRIPT TO CLEAN UP CONTAINERS
docker ps -a | grep 'weeks ago' | awk '{print $1}' | xargs --no-run-if-empty docker rm
docker rm `docker ps --no-trunc -aq`
will remove all containers in an elegant way. docker system prune
The official way is: docker rm `docker ps -aq` The docker maintainers have indicated there will be no command for this - and you compose the commands like that:
JENKINS ——————————
sudo service jenkins stop sudo service jenkins start sudo service jenkins restart
/etc/sysconfig/jenkins
JENKINS_JAVA_OPTIONS="-Djava.awt.headless=true -Xmx2048m - Dhttp.proxyHost=‘SOME PROXY IP ADDRESS’ -Dhttp.proxyPort='8080' - Dhttp.nonProxyHosts=‘IP TO IGNORE | IP REGEX to IGNORE’ - Dhttps.proxyHost=‘PROXY IP’ -Dhttps.proxyPort='8080' - Dhudson.model.ParametersAction.safeParameters=GITHUB_PR_HEAD_SHA,GITHUB _PR_SOURCE_REPO_OWNER,GITHUB_PR_COND_REF,GITHUB_PR_CAUSE_SKI P,GITHUB_PR_NUMBER,GITHUB_PR_STATE,GITHUB_PR_TRIGGER_SENDER_AU THOR,GITHUB_PR_TRIGGER_SENDER_EMAIL,GITHUB_PR_COMMIT_AUTHOR_N AME,GITHUB_PR_COMMIT_AUTHOR_EMAIL,GITHUB_PR_TARGET_BRANCH,GIT HUB_PR_SOURCE_BRANCH,GITHUB_PR_AUTHOR_EMAIL,GITHUB_PR_AUTHOR _EMAIL,GITHUB_PR_TITLE,GITHUB_PR_URL,GITHUB_PR_SOURCE_REPO_OWN ER,GITHUB_PR_HEAD_SHA"
UPDATING NEXUS JAVA CERTS
—————————————————— export java_certificate_host=host.com export java_certificate_port=443
export java_certificate_alias=host.com
echo -n | openssl s_client -connect host.com:443 | sed -ne '/-BEGIN CERTIFICATE-/,/- END CERTIFICATE-/p' > /tmp/host.com.crt
updating keytool:
keytool -import -noprompt -trustcacerts -alias host.com -file /tmp/host.com.crt - keystore /usr/java/latest/jre/bin/lib/security/cacerts -storepass changeit
GIT
—————————————
git cleanup script :
look it up first
git branch -r --merged | grep -v master | grep -v develop | grep -v release | grep -v hotfix | grep origin | sed 's/origin\//:/' | xargs -n 1 echo
git branch -r --merged | grep -v master | grep -v develop | grep -v release | grep -v hotfix | grep origin | sed 's/origin\//:/' | xargs -n 1 git push --delete origin
GENERAL
—————————————
find running process PID by CMD
ps -ef | grep -i nass-messenger | grep -v grep | awk {'print $2'}
Finding Your Device Mounts in Linux
fdisk
The fdisk utility is a well-known tool for partitioning your disks. But it can be useful to find the device files for your disks. The command "fdisk -l" will list all the detected hard- disks in the system and their partitions. Here is an example of the output you will get with the fdisk -l command.
This information can then be used to mount the relevant partitions in Linux by typing the mount command like: "mount /dev/sda1 /mnt/win_disk" where win_disk is a folder you created in the /mnt folder. You can then access the partition's files in the /mnt/ win_disk folder
Formate drives in linux:
mkfs.ext3 /dev/xvdb
df -h — to view disk info
Converting maven to grade.
grade init —type pom
SHELL SCRIPT ———————————————— start a micro service
cat <<'EOF' >> ./id_rsa
-----BEGIN RSA PRIVATE KEY----- XXXXXX
XXXXXX
-----END RSA PRIVATE KEY----- EOF
chmod 600 ./id_rsa
USERNAME=tomcat
#SCRIPT="nohup java -jar /usr/local/microservices/${ARTIFACT_ID}/$ {ARTIFACT_ID}.war --spring.config.location=application.properties"
SCRIPT="\
nohup java -jar /usr/local/microservices/${ARTIFACT_ID}/${ARTIFACT_ID}.war 1>/dev/ null 2>&1 & \
echo '${ARTIFACT_ID} started with PID:' \$!
"
ssh -o StrictHostKeyChecking=no -i id_rsa ${USERNAME}@${HOST} "${SCRIPT}"
stop a micro service
cat <<'EOF' > ./id_rsa
-----BEGIN RSA PRIVATE KEY----- XXXXXXX
XXXXXXX
-----END RSA PRIVATE KEY----- EOF
chmod 600 ./id_rsa
USERNAME=tomcat
SCRIPT="\
set z = \$(ps -ef | grep -i ${ARTIFACT_ID} | grep -v grep | awk '{print \$2}') && \
echo \$3 ; \ retval=\$3; \
if [[ -n \$retval ]]; then\
kill -s 15 \$retval &&\
echo 'Stopped ${ARTIFACT_ID} process ' \$retval; \
else \
echo \"Nothing to Kill\"; \
fi\ "
ssh -o StrictHostKeyChecking=no -i id_rsa ${USERNAME}@${HOST} "${SCRIPT}"
————— $? = exit code $@ = args
$! = Pid
