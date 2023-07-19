sudo apt-get update -y 
sudo apt-get upgrade -y


sudo apt-get install git -y

//python 3.10+
sudo apt-get install python3-dev python3.10-dev python3-setuptools python3-pip python3-distutils
sudo apt-get install python3.10-venv
sudo apt-get install software-properties-common



sudo apt-get install redis-server

sudo apt-get install xvfb libfontconfig wkhtmltopdf
sudo apt-get install libmysqlclient-dev



----------------------------

sudo apt install curl
curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash
source ~/.profile


nvm install 16.15.0

sudo apt-get install npm
sudo npm install -g yarn


---------------------------------------


sudo pip3 install frappe-bench


PYENV_VERSION=3.10.5
bench init --frappe-branch version-14 --frappe-path https://github.com/xAirInformatics/frappe.git xAirInformatics-bench

cd frappe-bench


bench new-site erp-site 

//db
docker run --name xinfo-postgres -e POSTGRES_PASSWORD=509578 -d postgres


docker run -it --rm --network some-network postgres 14.3 -h some-postgres -U postgres



bench new-site erp-site-xinfo --db-type postgres



bench start


ref:
https://codewithkarani.com/2022/08/18/install-erpnext-version-14/
https://discuss.erpnext.com/t/guide-how-to-install-erpnext-v14-on-linux-ubuntu-step-by-step-instructions/92960
