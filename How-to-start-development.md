I am so lazy I created this script so I can easily start up and breakdown my local dev environments from scratch to test:

echo "what branch are you trying to modify?"
read branch
git clone https://github.com/vigeeking/homeAutomation.git
cd homeAutomation
git checkout remotes/origin/$branch
chmod a+x koan.sh