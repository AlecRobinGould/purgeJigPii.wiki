# Screen
To see the ssh command history of the purge jig software that is running:

### Step 1
log into the Pi via SSH

### Step 2
type:
`screen -r purge`

### Step 3
type:
`control+a` then `esc`
To be able to scroll and copy etc.

# Logs
Logs can be found in:
`/home/AlecRPi/PurgeJig/purgeJigPii/loggingdebug/logfiles/<current date>`

# Notifications
Notifications are sent by the purge jig (via email) to the antcalsync@emss.co.za account. This is converted to a teams message via Powerflow Automate. See [Purge jig notification system](https://github.com/AlecRobinGould/purgeJigPii/tree/master/PurgeJigNotificationSystem)
The teams message is sent to a group chat.

The powerflow automate happenings can be edited and maintained by visiting the powerflow website editor and signing into antcalsync. The flow is stored there, or can be imported from this repo.

![image](https://github.com/AlecRobinGould/purgeJigPii/assets/95220293/0fa83719-646b-45c4-ac7e-c8db844c541c)


