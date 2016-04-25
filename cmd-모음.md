 1  cd /etc
    2  ls -al
    3  sudo chmod 646 environment 
    4  ls -al
    5  drwxr-xr-x   
    6  cd
    7  pwd
    8  cd 다운로드
    9  sudo mv ./jdk1.8.0_65 /usr/local
   10  cd /usr/local
   11  ls -al
   12  cd
   13  cd /etc
   14  vi environment 
   15  source environment 
   16  java -version
   17  cd
   18  java -version
   19  cd /etc
   20  vi environment 
   21  source en
   22  source environment 
   23  java -version
   24  sudo nano environment 
   25  java -version
   26  cd
   27  cd 다운로드
   28  sudo mv ./eclipse /usr/local
   29  sudo mkdir javaStudy
   30  sudo chown sist javaStudy
   31  sudo apt-get install openssh-server
   32  cd .ssh
   33  ssh-keygen -t rsa
   34  cd .ssh
   35  ls -al
   36  cat id_rsa.pub>>authorized_keys
   37  more authorized_keys 
   38  cd
   39  cd 다운로드
   40  scp -rp cjw.txt sist@211.238.142.94:다운로드
   41  ls -al
   42  cd
   43  sudo apt-get update && sudo apt-get upgrade
