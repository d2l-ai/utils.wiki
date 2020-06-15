A quick note to install CI.

# Package to build a CI server from scratch

1. Ubuntu 16.04, `sudo apt-get update && sudo apt-get install build-enssential` 
1. CUDA 10.0 (if upgrade the cuda version, need to update `build/env.yml` in every d2l-* project
1. (doesn't work always) add `export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:/usr/local/cuda/lib64` into `/etc/profile.d/cuda.sh` to enable cuda for all accounts
1. Miniconda 3
1. Latex for PDF
   `sudo apt-get install texlive-full librsvg2-bin`
1. Fonts for PDF
   ```
   wget https://raw.githubusercontent.com/d2l-ai/utils/master/install_fonts.sh
   sudo bash install_fonts.sh
   ```
1. Install pandoc, `sudo apt-get install pandoc`

# Install Jenkins

1. Install JRE `sudo apt-get install default-jre`, check jenkins's requirement (https://jenkins.io/doc/administration/requirements/java/)
1. Install and Start Jenkins by following https://www.digitalocean.com/community/tutorials/how-to-install-jenkins-on-ubuntu-16-04
1. Use forward 80 port to 8080 (jenkins in default use 8080)
 
   run `ifconfig` to check the interface
   ```
   sudo iptables -A PREROUTING -t nat -i ens3 -p tcp --dport 80 -j REDIRECT --to-port 8080
   sudo sh -c "iptables-save > /etc/iptables.rules"
   sudo apt-get install iptables-persistent
   ```

   or refer to https://wiki.jenkins.io/display/JENKINS/Running+Jenkins+on+Port+80+or+443+using+iptables
# Configure Jenkins

1. Install suggested plugins, create an admin account
1. You may need to restart jenkins to make it work (`sudo systemctl status jenkins`)
1. Configure -> Configure Global Security: check "Allow anonymous read access"
1. Install the following plugins: Blue Ocean, Embeddable Build Status, Environment Injector, Pipeline: GitHub
1. Install Miniconda3 for user `jenkins`, you can switch user by `sudo su - jenkins`
1. Add environment in Jenkins -> configure system -> Environment variables, with Name `BASH_ENV` and value `/var/lib/jenkins/miniconda3/etc/profile.d/conda.sh`, and Name `PAHT` with value `/var/lib/jenkins/miniconda3/bin:/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games:/snap/bin`
1. Configure -> Shell executable: /bin/bash
1. `pip install awscli` to setup credential by `aws configure` for user jenkins

# Create a project

1. use multi-branch pipeline, add your github username/password in the credential. or simply create a job under the blue ocean interface.  