# Obtain files
This github repository needs to end up on the RPi...
## Create a directory to keep these files.
I recommend:
`mkdir /home/AlecRPi/PurgeJig`

## naviagtre to that directory:
`cd /home/AlecRPi/PurgeJig`

## Then clone the repo:
`git clone https://github.com/AlecRobinGould/purgeJigPii`
This will download the repo to the directory you created

# Install dependencies
`pip3 install -r List_of_dependencies.txt`
This will automatically install all python modules required for this project.

# Cron
## Use contab to automatically run the python program at boot:
### Step 1
type the follow command:
`crontab -e`
### Step 2
select nano editor (its easier)
### Step 3
add the following at the end of the file:
`@reboot python /home/AlecRPi/PurgeJig/purgeJigPii/appHandle.sh`
NOTE: Remember your username may be different to "AlecRPi"
### Step 4
Save, exit, and reboot:
`Control+x` then `y` then `Enter` then `sudo reboot`

